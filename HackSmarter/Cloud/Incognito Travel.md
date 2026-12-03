# Incognito Travel — Writeup
## Objective
Incognito Travel rolled out a new authentication flow for its flagship travel application, backed by **Amazon Cognito** for identity and access management. The engagement goal: **take over the admin's account.**
**Target:**

| Lab Info                  | Target URL                                                                         |
| ------------------------- | ---------------------------------------------------------------------------------- |
| Incognito Travel Frontend | `http://incognito-travel-frontend-528081867510.s3-website-us-east-1.amazonaws.com` |

- No credentials or additional information were provided for initial access — only the URL.
---
## 1. Recon — Source Code Leak

Viewing the page source of the frontend revealed an "Our Visionary" / founder bio section containing a hardcoded contact email in the HTML:
```html
<p><strong>Direct Inquiries:</strong>
  <span style="color: var(--highlight); font-family: monospace; font-size: 1.2rem;">
    [REDACTED]
  </span>
</p>
```
- This leaked the founder/admin's email address: **`[REDACTED]`**
- Front-End Architecture Structure 
```js
const COGNITO_CONFIG = { userPoolId: '[REDACTED]', clientId: '[REDACTED]' };
const API_URL = '[REDACTED]'; 
let isLogin = true;

function openModal() { document.getElementById('login-modal').style.display = 'flex'; 
function closeModal() { document.getElementById('login-modal').style.display = 'none'; }
function logout() { localStorage.clear(); location.reload(); }
function toggleAuth() {
isLogin = !isLogin;
document.getElementById('modal-title').innerText = isLogin ? 'Authenticate' : 'Request Access';
document.getElementById('action-btn').innerText = isLogin ? 'Login' : 'Submit Request';
document.getElementById('toggle-link').innerText = isLogin ? 'Request Access' : 'Return to Authentication';
document.getElementById('message').innerText = '';
```
- It using `AWS-Cognito`
----
## Background — What is Amazon Cognito?

**Amazon Cognito** is AWS's managed identity service for web and mobile applications. It handles user sign-up, sign-in, and access control so that application developers don't have to build and secure their own authentication system. It has two main building blocks:

- **User Pools** — a managed user directory. This is what's in play in this lab (`[REDACTED]`). A user pool stores user records (`Username`/`sub`, email, custom attributes, password hashes) and issues **JSON Web Tokens (JWTs)** after a successful sign-in:
    - **`id_token`** — asserts the user's identity and attributes (email, name, etc.) to the application.
    - **`access_token`** — used to call Cognito APIs (and, if API Gateway is wired up with a Cognito authorizer, to call the app's own backend APIs) on behalf of the signed-in user.
    - **`refresh_token`** — used to silently obtain new tokens without re-entering credentials.
- **Identity Pools (Federated Identities)** — exchange a user-pool token (or a third-party login like Google/Facebook) for **temporary AWS IAM credentials**, letting authenticated users call AWS services directly. (Not directly exploited in this lab, but part of the same Cognito family.)

Relevant user-pool features for this engagement:

- **App Clients** — each application gets a `clientId` (here `[REDACTED]`) used to initiate auth flows (`USER_PASSWORD_AUTH`, `USER_SRP_AUTH`, etc.) against the pool.
- **Self-service APIs** — any authenticated user can call certain Cognito operations **against their own account** without needing admin/IAM privileges, via their own access token: `get-user`, `update-user-attributes`, `change-password`, `verify-user-attribute`, etc. This is distinct from the **admin-only** API family (`admin-get-user`, `admin-update-user-attributes`, `admin-create-user`, ...), which requires actual AWS IAM credentials with `cognito-idp:Admin*` permissions scoped to the pool — not just an end-user access token. The lab's first failed command (`admin-update-user-attributes`) failed for exactly this reason; the self-service equivalent (`update-user-attributes`) was the one that actually worked.
- **Email as an alias** — pools can be configured so users sign in with either their immutable internal `Username` (often an opaque `sub` UUID, as seen here) _or_ an email address, via an **alias**/**username-attributes** mechanism. This is the feature at the center of the vulnerability (see Section 4).

In short: Cognito itself is a legitimate, widely-used AWS managed auth service — the vulnerability here isn't a flaw in Cognito as a product, but in **how this application configured and relied on Cognito's email-alias feature**, combined with authenticating/authorizing by mutable email rather than by the pool's immutable user identifier.

---
## 2. Obtaining a Low-Privilege Account

- Using the application's self-service / guest request flow, a guest account was requested:
```
Email:    [REDACTED]
Password: [REDACTED]
```
After logging in as this guest user, inspecting **DevTools → Application → Local Storage** showed two Cognito tokens stored client-side:
- `id_token`
- `token` — this one is the actual AWS-usable **access token** for the `cognito-idp` service
--- 
## 3. Inspecting the Access Token

- With the guest's access token exported:
```bash
export TOKEN=[REDACTED]   # guest user's Cognito access token
```

- Querying Cognito confirmed the token belonged to the low-privileged guest account:
```bash
$ aws cognito-idp get-user --region us-east-1 --access-token $TOKEN
{
    "Username": "[REDACTED]",
    "UserAttributes": [
        { "Name": "email", "Value": "[REDACTED]" },
        { "Name": "sub",   "Value": "[REDACTED]" }
    ]
}
```

- The token's scope (`aws.cognito.signin.user.admin`) permits the authenticated user to **modify their own account attributes** — including their email — via the Cognito API.
## 3. Application Architecture (from frontend JS)

- The frontend's inline `<script>` block confirmed how the app wires into Cognito and revealed the backend API surface:
```js
const COGNITO_CONFIG = { userPoolId: '[REDACTED]', clientId: '[REDACTED]' };
const API_URL = '[REDACTED]';
```

The app does **not** talk to Cognito directly from the browser — it goes through a custom backend (API Gateway + Lambda, almost certainly) that wraps Cognito:

|Endpoint|Purpose|
|---|---|
|`POST /register`|Self-service sign-up — creates a new Cognito user (this is how the guest account was obtained)|
|`POST /login`|Calls Cognito's auth flow with `{ email, password }`, returns `{ tokens: { id_token, access_token } }`, which the frontend stores directly in `localStorage` as `id_token` / `token`|
|`GET /profile`|Reads the caller's profile (name, email, trips, and — for privileged accounts — a `flag` field) using the Bearer `id_token`/access token|
|`POST /update-profile`|Lets the authenticated user update their own `name`|

Two details matter for the exploit:

1. **Tokens live in `localStorage`**, in plaintext, readable via DevTools → Application → Local Storage (or simply `localStorage.getItem('token')` in the console) — this is how the guest's raw Cognito access token was recovered for direct `aws cognito-idp` CLI use, bypassing the app's UI entirely.
2. **`/login` authenticates by `email`, not by Cognito's internal `Username` (the `sub` UUID)**. The backend passes whatever email the client submits straight into Cognito's authentication flow, which resolves it via Cognito's **email-alias lookup** rather than the immutable `sub`. This is the hook the exploit relies on (see below).

## 4. The Vulnerability — Email Normalization Bypass

The first attempt to directly hijack the admin's email failed because the correct API/parameters weren't used yet:
```bash
$ aws cognito-idp admin-update-user-attributes --region us-east-1 \
    --access-token $TOKEN \
    --user-attributes Name=[REDACTED],Value=[REDACTED]

aws: [ERROR]: An error occurred (ParamValidation): the following arguments are required:
--user-pool-id, --username
```

(`admin-update-user-attributes` requires pool-level admin credentials, which the guest doesn't have — the correct self-service call is `update-user-attributes`.)

The actual vulnerability exploited is **Cognito's email case-normalization behavior**. Cognito treats email addresses as case-insensitive for sign-in/username-alias purposes, but the self-service `update-user-attributes` call lets a _regular, low-privileged, authenticated user_ set their own `email` attribute to **any value, including one that collides with another user's address differing only in case**:

```bash
$ aws cognito-idp update-user-attributes \
    --region us-east-1 \
    --access-token $TOKEN \
    --user-attributes Name=email,Value=[REDACTED]

{
    "CodeDeliveryDetailsList": [
        {
            "Destination": "[REDACTED]",
            "DeliveryMedium": "EMAIL",
            "AttributeName": "email"
        }
    ]
}
```

Because the pool's sign-in alias matching is case-insensitive, setting the guest account's email to a case-variant of the admin's address causes it to collide with the real admin's address at the authentication layer, **without actually needing to verify the attribute change** for sign-in purposes.

### Why this actually works

Amazon Cognito user pools support **email as a sign-in alias** in addition to the immutable internal `Username` (the `sub` UUID). When an alias is enabled:

- Cognito keeps an internal alias → `sub` mapping table, separate from the `UserAttributes.email` value shown in `get-user`.
- That alias table is **normalized case-insensitively** — differing only in letter case are all treated as the same lookup key.
- Calling `update-user-attributes` (a _self-service_, non-admin API that any authenticated user can call on their own account) lets a user change their own `email` attribute. Critically, **the alias mapping is claimed/updated at the time the attribute is set**, before any confirmation code sent to the new address is verified.

So the sequence of events is:

1. The admin already owns the alias for their address, mapped to their own `sub`.
2. The attacker's guest account calls `update-user-attributes` and sets its own email to a case-variant of the admin's address.
3. Because Cognito normalizes aliases case-insensitively, this _should_ collide with an alias Cognito already considers taken — but the pool's uniqueness/collision check either doesn't fire for this call path, or only checks exact byte-for-byte string equality rather than the case-folded value used for the lookup table itself. The update is accepted.
4. The app's `/login` endpoint authenticates by email (not by `sub`), so when a login request for the admin's address reaches Cognito, the **alias-resolution step is case-insensitive** and resolves to whichever user's alias record currently matches — in this case, now ambiguously/incorrectly resolving to the attacker-controlled account, which still has the attacker's own known password.
5. The backend never re-validates that the resolved identity is actually the intended admin `sub` before issuing tokens and handing back the `/profile` data (including the admin-only `flag` field).

In short: **Cognito's email-alias uniqueness enforcement is case-sensitive (or absent) at write-time, but alias _resolution_ at sign-in time is case-insensitive.** That mismatch is the entire bug — it lets a low-privileged, self-registered user "claim" an alias that collides with a privileged account's alias under case-folding, then sign in as themselves using that colliding alias to be treated by the application as the privileged account.
- Confirming the update:

```bash
$ aws cognito-idp get-user --region us-east-1 --access-token $TOKEN
{
    "Username": "[REDACTED]",
    "UserAttributes": [
        { "Name": "email", "Value": "[REDACTED]" },
        { "Name": "sub",   "Value": "[REDACTED]" }
    ]
}
```
---
## 5. Account Takeover
Since the guest account now carries an email that normalizes/matches to the admin's address, and the account's **password was never changed** (it remains the guest's original self-service password), logging in through the application's login modal — which POSTs straight to `/login` with `{ email, password }` — with:

```
Email:    [REDACTED]
Password: [REDACTED]
```

sends that body to the backend, which forwards it into Cognito's auth flow. Cognito resolves the admin's address via its case-insensitive alias table to the **guest's `sub`** (since that's the record that now holds the colliding alias) rather than the real admin's `sub`, and successfully authenticates with the attacker's known password. The returned `id_token`/`access_token` are then stored in `localStorage` by the frontend, and `GET /profile` is called with them — returning the account's profile data. Because the Cognito **alias**, not the backend's application-level role/owner check, decided whose record got treated as "the admin's user," the app ends up displaying the privileged profile (including the `flag` field) for an account the attacker fully controls.

In effect, the attacker never had to touch the admin's real credentials or `sub` at all — they hijacked the _alias_, not the _account_.

## 5. Related Research — This Is a Known Pattern

This lab reproduces a documented real-world AWS Cognito misconfiguration class, described by Cobalt.io in ["Full Account Takeover via AWS Cognito Misconfiguration"](https://www.cobalt.io/blog/full-account-takeover-via-aws-cognito-misconfiguration). The parallels are close enough to be worth citing directly:

- Cobalt's writeup describes the identical two-part root cause seen here: by default, **Cognito lets an authenticated user rewrite their own `email` attribute** via the API/CLI using nothing but their own access token, and separately, the vulnerable application **looked up users by email instead of the `sub` claim** — the only value Cognito actually guarantees is unique per user.
- Their exploitation path matches this lab step-for-step: the attacker logs in with their own low-privileged account, grabs the access token from the auth response, then uses the AWS CLI to change their own email to a case-variant of the victim's (e.g. `Admin@...` instead of `admin@...`), relying on the fact that **the lab environment did not require re-verification before the email change took effect.** Logging back in with the attacker's own password against the now-colliding email completes the takeover, because the backend normalizes/matches on the lowercased email rather than the immutable `sub`.
- Cobalt's recommended fixes map directly onto this lab's findings: **remove `email` from the app client's writable attributes**, **identify and look up users by `sub` instead of email everywhere**, **reject tokens whose `email_verified` claim is false**, **turn on the User Pool setting that requires verification before an email/phone change takes effect**, **enforce step-up/MFA checks for sensitive changes at the application layer** (since Cognito MFA does not block attribute changes made directly via a valid access token and the CLI), and **monitor/alert on `UpdateUserAttributes` events touching `email` via CloudTrail/CloudWatch**, notifying both the old and new address when a change occurs.

This confirms the lab isn't `modeling` a contrived bug — it's a real, previously-reported AWS Cognito misconfiguration pattern that shows up whenever an application trusts a mutable, user-writable attribute (email) as a unique identity key instead of Cognito's immutable `sub`.

---
## 6. Flag

```
SYSTEM NOTIFICATION: High-level access detected.
[REDACTED]
```

---
## Summary

|Step|Action|
|---|---|
|1|Found admin's email leaked in frontend HTML source|
|2|Registered a self-service guest account via the app's `/register` endpoint|
|3|Logged in via `/login`, and read the raw Cognito `id_token`/access token straight out of browser `localStorage`|
|4|Used `update-user-attributes` (self-service, no admin rights needed) to set the guest account's email to a case-variant of the admin's address|
|5|Cognito's alias table is written/claimed case-sensitively but **resolved** case-insensitively at sign-in — so the app's `/login` (which auths by email, not by `sub`) resolved the admin's email to the attacker's `sub`|
|6|Logged in as the admin's email with the guest's own known password and was served the admin's `/profile` response, flag included|
|7|Captured flag: `[REDACTED]`|

**Root cause:** The application authenticates and looks up users by **email**, deferring identity resolution entirely to Cognito's email-alias feature. Cognito enforces alias collisions inconsistently across its write path (`update-user-attributes`) and its read/auth path (sign-in alias lookup) — the former does not reliably block a case-variant of an alias that's already taken, while the latter folds case when resolving who a given email belongs to. A low-privileged, self-registered user can therefore "claim" an alias that collides with a privileged account's alias and get authenticated as that colliding identity using their own, already-known password — a full authentication-layer identity confusion, not a Cognito-attribute-permissions bug per se.

**Recommendation:**

- Authenticate/authorize by the immutable Cognito `sub`, never by a mutable `email` attribute.
- Enforce case-insensitive uniqueness checks on **every** attribute-update path (self-service and admin), not just at registration.
- Require re-verification (click-through on a confirmation code) before an email change takes effect for sign-in/alias purposes, so an unverified alias claim can never immediately satisfy a login.
- Avoid storing raw Cognito tokens in `localStorage`, where any guest-level XSS or local access trivially yields a replayable, CLI-usable credential — `httpOnly` cookies or an in-memory token store are safer options.

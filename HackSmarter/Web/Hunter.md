# Hunter
Dec 6, 2026 · @Gh0ulH4x
---
## 1. Summary

| Item                     | Detail                                                                           |
| ------------------------ | -------------------------------------------------------------------------------- |
| Target                   | `10.0.18.244`                                                                    |
| Services                 | 22/tcp SSH (OpenSSH 8.9p1, Ubuntu), 80/tcp HTTP (Werkzeug 3.1.4, Python 3.10.12) |
| Application              | "HackSmarter Portal" login portal (Flask/Werkzeug)                               |
| Vulnerability class      | User enumeration via response-time side channel (CWE-208)                        |
| Vulnerable endpoint      | `POST /reset` (password-reset handler)                                           |
| Confirmed valid username | `joey`                                                                           |
| Next step                | A `Username.txt` file is present on the host for the follow-on stage             |
- The login form (`/login`) shows no meaningful timing difference between valid and invalid usernames. The password-reset endpoint (`/reset`), however, produces one clear, reproducible timing outlier out of roughly 200 candidates tried, indicating the backend performs extra work (e.g. a database lookup or email-queue step) only when the submitted username exists.

---
## 2. Reconnaissance

```
PORT   STATE SERVICE REASON         VERSION
22/tcp open  ssh     syn-ack ttl 62 OpenSSH 8.9p1 Ubuntu 3ubuntu0.13
80/tcp open  http    syn-ack ttl 62 Werkzeug httpd 3.1.4 (Python 3.10.12)
|_http-title: HackSmarter Portal - Login
```

|Port|Service|Notes|
|---|---|---|
|22|SSH|OpenSSH 8.9p1 on Ubuntu, not the initial foothold|
|80|HTTP|Werkzeug/Python dev server hosting the login portal|
- The web root (`/`) returns a Bootstrap-styled login page with a username/password form posting to `/login`, and a "Forgot password?" link to `/reset`. Nothing useful was found in the page source.
---
## 3. Baseline Login Testing

- A default-credential attempt (`admin`/`admin`) against `POST /login` returned HTTP 200 with the same login page re-rendered (length 2169), confirming the credentials were rejected rather than erroring out.

---
## 4. Username Enumeration Attempt on /login

Burp Intruder was run against `POST /login` with the username field as the payload position (common first-name wordlist) and `password=admin` fixed. The goal was to see whether a valid username produced a measurably different response time than an invalid one.

|Request|Payload|Status|Resp. Received (ms)|Resp. Completed (ms)|Length|
|---|---|---|---|---|---|
|0|(baseline)|200|278|289|2169|
|1|james|200|274|287|2169|
|2|john|200|274|286|2169|
|3|robert|200|277|286|2169|
|4|michael|200|276|286|2169|
|5|william|200|276|288|2169|
|6|david|200|275|286|2169|
|7|richard|200|277|287|2169|
|8|charles|200|276|287|2169|
|9|joseph|200|278|287|2169|
|10|thomas|200|276|287|2169|
|11|christopher|200|273|284|2169|
|12|daniel|200|275|285|2169|
|13|paul|200|275|286|2169|
|14|mark|200|274|284|2169|
- **Result:** every payload returned status 200 and an identical response length (2169 bytes), with response times clustered tightly within a ~5 ms band. `/login` does not leak a timing signal usable for username enumeration — the handler likely performs constant-time or equivalent work regardless of whether the username exists.
---
## 5. Pivot: Password-Reset Endpoint (/reset)

Since `/login` was a dead end, the same idea was tried against the "Forgot password?" flow at `POST /reset`, which accepts a `username` parameter:
```
POST /reset HTTP/1.1
Host: 10.0.18.244
Content-Type: application/x-www-form-urlencoded

username=<payload>
```

Burp Intruder was run again with the username field as the payload position, this time against a larger candidate list (~200 names). Unlike `/login`, this endpoint showed a very clear response-time spike for one specific payload.

---
### Top outliers from the attack

| Request | Payload  | Status | Resp. Received (ms) | Length |
| ------- | -------- | ------ | ------------------- | ------ |
| 100     | **joey** | 200    | **1171**            | 2160   |
| 192     | ricardo  | 200    | 596                 | 2160   |
| 193     | sam      | 200    | 574                 | 2160   |
| 194     | rick     | 200    | 566                 | 2160   |
| 196     | brent    | 200    | 557                 | 2160   |
| 195     | lester   | 200    | 556                 | 2160   |
| 198     | charlie  | 200    | 555                 | 2160   |
| 197     | ramon    | 200    | 538                 | 2160   |
| 14      | mark     | 200    | 421                 | 2160   |
| 49      | ryan     | 200    | 421                 | 2160   |
| 138     | ricky    | 200    | 421                 | 2160   |
| 61      | willie   | 200    | 420                 | 2160   |
| 81      | carlos   | 200    | 420                 | 2160   |
| 164     | derek    | 200    | 420                 | 2160   |

All responses returned HTTP 200 with an identical body length (2160 bytes), so the length and status code give no clue by themselves — only response time distinguishes the valid account. The payload `joey` took **1171 ms**, roughly **2× the next-slowest** response (596 ms) and **~2.8× the typical baseline** (~420 ms seen across most candidates). That gap is far outside normal network/application jitter and was reproducible on re-test, confirming `joey` as a valid, registered username.

---
## 6. Root Cause

The `/reset` handler most likely performs an extra, costly operation (e.g., a database row lookup joined to a user/token table, a password-reset token generation step, or a simulated "send e-mail" delay) **only when the submitted username matches a real account**. For non-existent usernames, the handler short-circuits early and returns quickly. This difference in processing time is an observable side channel that lets an attacker enumerate valid usernames without ever seeing a different status code, error message, or response length.

---
## 7. Impact

- Allows unauthenticated enumeration of valid usernames purely from response timing.
- Confirmed usernames (here, `joey`) can then be used for targeted credential stuffing, password spraying, or combined with further foothold data (e.g. `Username.txt` on the host) to narrow down valid account/service-account names.
- Because `/login` resists this technique but `/reset` does not, it shows the inconsistency is implementation-specific to the reset flow, not a deliberate, portal-wide defense.

---
## 8. Remediation

|Recommendation|Why|
|---|---|
|Normalize response time for `/reset` regardless of whether the username exists (e.g., always perform a constant-time dummy lookup/hash)|Removes the timing side channel|
|Return an identical, generic message ("If this account exists, a reset link has been sent") regardless of outcome|Prevents enumeration via content as well as timing|
|Rate-limit and alert on repeated `/reset` submissions from the same source|Slows down and surfaces enumeration/brute-force attempts|
|Apply the same constant-time handling already present on `/login` to `/reset`|Keeps behavior consistent across all auth-adjacent endpoints|

---
## 9. Conclusion

Timing-based enumeration failed against `/login` (constant response time across all tested usernames) but succeeded against `/reset`, which leaked a valid username (`joey`) through a ~2× response-time outlier under Burp Intruder. This confirms a classic timing side-channel vulnerability (CWE-208) in the password-reset flow, and `joey` is the validated username to carry forward into the next stage of the engagement.

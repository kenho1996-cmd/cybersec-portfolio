---
title: "[PortSwigger] Authentication - Username Enumeration via Response Timing"
date: 2026-12-14
tags:
  - writeup
  - portswigger
  - authentication
  - username-enumeration
  - brute-force
draft: false
---

> [!summary]
> **Executive Summary:** The login endpoint only hashes/checks the submitted password when the submitted username is valid — if the username doesn't exist, the server short-circuits and returns quickly with no meaningful timing difference. Submitting a very long password string against every candidate username therefore produces a measurable, server-side response-time spike for exactly one username (the real one), because only that request actually runs the full password-comparison logic against ~100 characters of input. Combined with the login endpoint's built-in IP-based brute-force lockout, which is trivially bypassed by spoofing the `X-Forwarded-For` header, this allows a full username-then-password brute-force with no blocking at all. Overall risk: **Critical** (full account takeover via a response-timing side channel, with the IP-based anti-brute-force control bypassed entirely by a forgeable header).

Lab: PortSwigger Web Security Academy, *Username enumeration via response timing* (Practitioner). My own credentials (`wiener:peter`) are known; the lab provides candidate username and password wordlists and states the account's values can be found within them.

## Reconnaissance & Enumeration

- The lab description confirms the approach: enumerate a valid username via response timing, brute-force that user's password, then access their account page.

![[auth7-1-lab-description.png]]

*Lab description, with my own credentials and the candidate usernames wordlist link highlighted.*

- Logged in normally with my own credentials to capture a baseline request.

![[auth7-2-baseline-login-attempt.png]]

*Baseline login attempt (highlighted): my own username and password, used to capture the request structure.*

- In Burp Proxy's HTTP history, confirmed the successful `POST /login` returns `302 Found`.

![[auth7-3-proxy-history-302.png]]

*The baseline `POST /login` request (highlighted) and its `302 Found` response, confirming the request structure before tampering.*

- Experimented with invalid usernames and passwords in Repeater and confirmed that after a handful of failed attempts, the server starts returning an IP-blocked response rather than the normal invalid-credentials message.

![[auth7-4-invalid-username-password.png]]

*An invalid-credentials response (highlighted) captured while probing the login endpoint's behavior before the IP-based lockout kicked in.*

- Identified that the login endpoint honors the `X-Forwarded-For` header, which lets the IP-based brute-force protection be bypassed entirely by spoofing a different value on each request.

![[auth7-5-x-forwarded-for-spoofing.png]]

*The `X-Forwarded-For` header (highlighted), added to the request — the server trusts this client-supplied header as the "real" client IP for its brute-force lockout logic, letting each request appear to originate from a different address.*

## Exploitation

### Stage 1 — Enumerating the valid username via response timing

1. Noted that when submitting an **invalid** username, the response comes back quickly and at a roughly consistent speed regardless of password length. But when submitting **my own (valid)** username with a very long password, the response takes noticeably longer — consistent with the server only running a (relatively expensive) password check when the username actually exists.
2. Sent the captured login request to Burp Intruder and selected a **Pitchfork attack** (two payload positions iterated in lockstep, one request per pair). Added the `X-Forwarded-For` header as the first payload position (Numbers, `1`–`100`, to cycle through spoofed source IPs and dodge the lockout) and the `username` parameter as the second payload position (the candidate usernames wordlist), while setting `password` to a fixed ~100-character junk string.
3. Started the attack. Sorting by response time reveals one username, `test`, with a dramatically longer response (~1462–1463 ms) compared to every other candidate (~400–450 ms) — the telltale sign that the server actually ran the expensive password-verification logic against the long junk string, which only happens for a username that exists.

![[auth7-6-timing-attack-test-anomaly.png]]

*Pitchfork attack results (highlighted): username candidate `test` stands out with a response time roughly 3x longer than every neighboring row — identifying it as the valid username via a timing side-channel.*

### Stage 2 — Brute-forcing the password

4. Created a second Intruder attack on the same request. Kept `X-Forwarded-For` as the first payload position (still cycling `1`–`100` to avoid the IP-based lockout) and fixed `username` to the enumerated value, `test`. Set the second payload position to the `password` parameter, loaded with the candidate passwords wordlist.

![[auth7-7-second-attack-password-payload.png]]

*Second attack's payload configuration (highlighted): payload position 2 is now the `password` parameter, loaded with the full candidate password wordlist, while `username` stays fixed to the enumerated value.*

5. Started the attack. One request stands out with a `302 Found` status — `Payload 1` (the spoofed IP) is `81`, `Payload 2` (the password) is `ashley`, and the response's `Location` header points to `/my-account?id=test`, confirming the correct password.

![[auth7-8-password-attack-302-ashley.png]]

*Password attack results (highlighted): the single `302 Found` row identifies the correct password out of the entire candidate wordlist.*

6. Logged in manually with the enumerated username and the identified password.

![[auth7-9-manual-login-test.png]]

*Manual login (highlighted) using the enumerated username and the password identified via the status-code differential.*

7. Lab marked solved; account page confirms the session belongs to `test`.

![[auth7-10-lab-solved.png]]

*Lab marked `Solved` (highlighted) after logging in as the enumerated user.*

## Remediation

| Finding | Root cause | Fix |
|---------|------------|-----|
| Username enumerable via response timing | The server only performs password hashing/comparison when the username exists, creating a measurable timing difference between "unknown username" and "known username, wrong password" code paths | Always perform a constant-time password comparison (e.g. hash a dummy password of equal cost) even when the username doesn't exist, so response time is statistically indistinguishable between the two cases |
| IP-based brute-force lockout bypassed via `X-Forwarded-For` | The server trusts a client-controlled header to determine the "real" client IP for rate-limiting purposes, rather than using the actual TCP connection source or a header set only by a trusted reverse proxy | Only trust `X-Forwarded-For` (or similar) when it is set by a trusted, known proxy in front of the application — strip or ignore it from direct client connections; rate-limit on authenticated session/account identity in addition to IP |
| No secondary defense (MFA, CAPTCHA) | Password-only authentication with brute-forceable timing and IP controls means both weaknesses compound into full compromise | Require multi-factor authentication for sensitive accounts as defense in depth, independent of any single anti-brute-force control |

## Lessons Learned

- Timing side channels are a recurring enumeration vector whenever a username-dependent and username-independent code path differ in cost — this lab is the sharpest example so far, with nearly a 3x response-time difference between a valid and invalid username.
- An IP-based anti-brute-force control is only as strong as the server's trust model for determining the client's IP — if a client-supplied header like `X-Forwarded-For` is accepted at face value, the control is trivially defeated by cycling through spoofed values.
- A Pitchfork attack (lockstep multiple payload positions) is the right tool whenever two independent variables — here, spoofed IP and candidate username/password — need to be varied together across a bounded range, rather than the full cross-product a Cluster Bomb attack would produce.
- Closely related to the rest of this lab series: [[1 - Authentication - Username Enumeration via Different Responses|Authentication - Username Enumeration via Different Responses]] and [[4 - Authentication - Username Enumeration via Subtly Different Responses|Authentication - Username Enumeration via Subtly Different Responses]] both enumerate via response *content*; this lab enumerates via response *time* — different oracle, same underlying lesson that any asymmetry between valid and invalid username code paths is exploitable.

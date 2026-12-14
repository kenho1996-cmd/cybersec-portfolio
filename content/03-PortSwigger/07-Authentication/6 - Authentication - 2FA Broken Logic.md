---
title: "[PortSwigger] Authentication - 2FA Broken Logic"
date: 2026-12-14
tags:
  - writeup
  - portswigger
  - authentication
  - 2fa
  - brute-force
draft: false
---

> [!summary]
> **Executive Summary:** The two-factor verification step (`POST /login2`) determines *whose* account is being verified purely from a client-supplied `verify` cookie, not from anything tied server-side to the original username/password that was authenticated. Overwriting that cookie's value to a victim's username, before ever entering a 2FA code, causes the server to generate and expect *the victim's* 4-digit code for the current session — which can then be brute-forced directly (only 10,000 possibilities, no apparent attempt-level lockout observed within the scope tested) to complete the login as that victim. Overall risk: **Critical** (2FA entirely bypassed via a forgeable client-side identity cookie, reducing the "second factor" to a 4-digit brute-forceable code tied to an attacker-chosen identity).

Lab: PortSwigger Web Security Academy, *2FA broken logic* (Practitioner). My own credentials (`wiener:peter`) are known; the victim's username (`carlos`) is known; I also have access to the email server to receive my own 2FA verification code.

> [!warning] Work in progress
> This write-up documents the exploitation chain through launching the verification-code brute-force attack. The final confirmation steps (completed attack results, the winning `302 Found` response, and the solved account page) are not yet captured — the Intruder attack against the full 4-digit keyspace (10,000 requests) is still running at time of writing. <!-- TODO: add screenshots of the completed Intruder attack (302 Found row), the response loaded in-browser, and the solved lab page once the brute-force finishes --> This article will be updated with the final screenshots once the attack completes.

## Reconnaissance & Enumeration

- The lab description confirms both sets of credentials and notes that the email server is accessible to receive the 2FA code for my own account.

![[auth6-1-lab-description.png]]

*Lab description, with my own credentials and the victim's username highlighted.*

- Logged in with my own credentials and was redirected to a 2FA prompt asking for a 4-digit security code (retrievable via the lab's email client for my own account).

![[auth6-2-own-2fa-prompt.png]]

*The 4-digit security code prompt (highlighted) presented after a normal username/password login.*

- In Burp Proxy's HTTP history, located the `POST /login` request/response pair. The response is a `302 Found` that, critically, sets a `verify=wiener` cookie alongside the session cookie — this is what determines whose 2FA code the subsequent `GET /login2` / `POST /login2` requests are checking.

![[auth6-3-proxy-history-login2.png]]

*The `POST /login` request in Proxy history (highlighted): its `302` response sets a `verify=wiener` cookie, which is what ties the following 2FA step to my own account.*

## Exploitation

1. Logged out, then sent the `GET /login2` request to Burp Repeater and edited the `verify` cookie's value from `wiener` to `carlos`. Sending this request causes the server to generate a fresh, temporary 2FA code for **Carlos's** account, since the server trusts the client-supplied `verify` cookie to determine whose code it should be dealing with.

![[auth6-4-repeater-login2-verify-cookie.png]]

*The `GET /login2` request in Repeater (highlighted): the `verify` cookie value is changed from `wiener` to `carlos`, causing the server to generate a 2FA code for the victim's account.*

2. Went back to the login page, logged in again with my own username and password (establishing a valid session), and deliberately submitted an invalid 2FA code to capture the resulting `POST /login2` request structure.

![[auth6-5-invalid-2fa-code-submitted.png]]

*Submitting a deliberately invalid 2FA code (highlighted "Incorrect security code" response) to capture the request format needed for the brute-force attack.*

3. Sent the captured `POST /login2` request to Burp Intruder. At this point the `verify` cookie is still `wiener` and the `mfa-code` body parameter holds the invalid code just submitted.

![[auth6-6-intruder-positions-before.png]]

*Intruder Positions tab (highlighted): the captured request before tampering, with `mfa-code` identified as the parameter to attack.*

4. In Intruder, changed the `verify` cookie's value to `carlos` (matching the account whose 2FA code was generated in step 1) and marked the `mfa-code` parameter as the payload position, using a **Numbers** payload type generating every 4-digit value from `0000` to `9999`.

![[auth6-7-intruder-positions-verify-carlos.png]]

*Intruder attack configuration (highlighted): `verify=carlos` is set so the attack targets the victim's 2FA code, and `mfa-code` carries a numeric payload position covering the full 4-digit keyspace (10,000 requests).*

5. Started the attack. As of this write-up, the attack is still in progress (105 of 10,000 requests sent) — all requests observed so far return `200 OK` with an identical response length, consistent with "incorrect code" responses. The expected result, per the lab's own solution, is a single `302 Found` response at whichever 4-digit value matches Carlos's temporary code — which can then be loaded in the browser (carrying over the session) to complete the login as Carlos and solve the lab.

![[auth6-8-intruder-attack-running.png]]

*Intruder attack in progress (highlighted): 105 of 10,000 requests completed. All results so far are `200 OK`, non-matching responses; the brute-force has not yet reached the correct code.*

## Remediation

| Finding | Root cause | Fix |
|---------|------------|-----|
| 2FA target account determined by a forgeable client-side cookie | The `verify` cookie is trusted as the source of truth for which account's 2FA code is being checked, rather than being derived from a server-side session state established at the original username/password login | Bind the 2FA verification step to the server-side session created at initial login — never let a client-supplied value determine which account's second factor is being checked |
| No apparent binding between the 2FA code and the identity that supplied the first factor | A valid session for `wiener` should never be able to cause a 2FA code to be generated for, or checked against, `carlos` | Enforce that the account being verified in the 2FA step must match the account that successfully completed the first (username/password) authentication step for *that specific session* |
| 2FA code brute-forceable with no apparent rate limiting | A 4-digit numeric code is a small keyspace (10,000 values); if attempts aren't rate-limited or locked out, it is trivially brute-forceable within a request budget Burp Intruder can complete in minutes-to-hours | Rate-limit and lock out repeated 2FA verification failures per session/account, and consider a longer, non-numeric code alongside existing protections |

## Lessons Learned

- A "second factor" is only as strong as the binding between it and the first factor — if the server trusts a client-controlled value (here, a `verify` cookie) to decide *whose* second factor is being checked, the two factors are not actually linked to the same identity at all.
- This is a clear escalation of the pattern seen in [[2 - Authentication - 2FA Simple Bypass|Authentication - 2FA Simple Bypass]]: there, the 2FA step could be skipped outright by navigating around it; here, the 2FA step is enforced, but its target identity can be redirected to a victim account entirely via client-supplied state, turning "bypass 2FA" into "brute-force 2FA for whichever account I choose."
- Workflow note for future labs: a 10,000-request keyspace against a single-threaded or heavily-throttled lab target can take longer than expected to complete — worth starting this kind of brute-force attack early and working on documentation in parallel, rather than waiting on it before beginning the write-up.

---
title: "[PortSwigger] Authentication - Broken Brute-Force Protection, IP Block"
date: 2026-12-14
tags:
  - writeup
  - portswigger
  - authentication
  - brute-force
  - broken-access-control
draft: false
---

> [!summary]
> **Executive Summary:** The login endpoint temporarily IP-blocks a client after 3 consecutive failed login attempts, but critically, a *successful* login resets that failed-attempt counter back to zero. By interleaving a brute-force attempt against the victim with a guaranteed-successful login to my own account — alternating `carlos`/candidate-password with `wiener`/my own correct password, one request at a time in strict order — the failed-attempt counter never reaches the lockout threshold, because every other request resets it. Overall risk: **Critical** (brute-force lockout rendered completely ineffective by a logic flaw that lets an attacker "launder" failed attempts through their own valid credentials).

Lab: PortSwigger Web Security Academy, *Broken brute-force protection, IP block* (Practitioner). My own credentials (`wiener:peter`) are known; the victim's username (`carlos`) is known; the goal is to brute-force Carlos's password from the lab's candidate wordlist.

## Reconnaissance & Enumeration

- The lab description confirms the target and credentials, and links to a candidate password wordlist.

![[auth8-1-lab-description.png]]

*Lab description, with my own credentials, the victim's username, and the candidate passwords wordlist link highlighted.*

- Investigated the login page's brute-force protection by submitting several invalid logins in a row. After 3 consecutive failures, the IP is temporarily blocked — but logging in successfully to my own account resets this failed-attempt counter, since the login page immediately starts accepting new attempts again afterward.

![[auth8-2-ip-lockout-invalid-username.png]]

*An invalid-username response (highlighted), captured while probing the login endpoint's behavior and confirming the 3-strikes IP lockout threshold.*

## Exploitation

1. Captured an invalid login attempt and sent the `POST /login` request to Burp Intruder, configured as a **Pitchfork attack** (two payload positions stepped together, one request per pair) with payload positions on both the `username` and `password` parameters.
2. Critically, opened the **Resource pool** panel and created a new resource pool with **Maximum concurrent requests** set to `1`. This forces every request to be sent strictly one at a time, in list order — essential for this attack to work, since the whole exploit depends on the failed-attempt counter being reset by a *specific* request immediately before each real guess.

![[auth8-3-resource-pool-concurrency-1.png]]

*Resource pool configuration (highlighted): limiting the attack to a single concurrent request ensures every login attempt is sent to the server strictly in order.*

3. Configured **payload position 1** (`username`) with a list that alternates between my own username and the victim's: `wiener`, `carlos`, `wiener`, `carlos`, ... (my username first, `carlos` repeated for every password candidate). Configured **payload position 2** (`password`) by editing the candidate password wordlist to insert my own correct password (`peter`) before every candidate password — so each `wiener` row is paired with my own valid password (guaranteeing a successful login that resets the counter), and each `carlos` row is paired with one real candidate password from the wordlist, perfectly aligned between the two lists.

![[auth8-4-payloads-alternating-list.png]]

*Payload configuration (highlighted): 200 requests total (100 password candidates × 2), with the password list alternating my own valid password ahead of each candidate — so every brute-force guess against `carlos` is immediately preceded by a guaranteed-successful login as `wiener` that resets the IP block's failed-attempt counter.*

4. Started the attack. With concurrency fixed at 1 and the counter reset before every real guess, no IP block is ever triggered. Filtering out `200` (failed) responses and sorting by username isolates a single `302 Found` response for a `carlos` + password pairing, with the response's `Location: /my-account?id=carlos` header confirming a successful login.

![[auth8-5-attack-results-carlos-302.png]]

*Attack results (highlighted): the single `302 Found` row for username `carlos` identifies the correct password out of the entire candidate wordlist, with no lockout ever triggered during the attack.*

5. Logged in manually as Carlos using the identified password.

![[auth8-6-manual-login-carlos.png]]

*Manual login (highlighted) using the victim's username and the password identified via the interleaved brute-force attack.*

6. Lab marked solved; account page confirms the session belongs to `carlos`.

![[auth8-7-lab-solved.png]]

*Lab marked `Solved`; account page (highlighted) confirms the session belongs to the victim.*

## Remediation

| Finding | Root cause | Fix |
|---------|------------|-----|
| Brute-force lockout counter reset by any successful login | The server treats a successful login from any account as proof the current client is not an attacker, resetting a shared/IP-scoped failed-attempt counter rather than tracking failures per target account | Track failed-attempt counts per *target account being attacked*, not per source IP alone — a successful login to account A should never reset the failure count accrued against account B |
| Lockout logic assumes requests arrive in a trusted order with no interleaving | The protection implicitly assumes an attacker's requests are all against the same account; interleaving guesses against a victim with guaranteed-successful logins to an unrelated, attacker-controlled account defeats it entirely | Rate-limit and lock out based on the account identified in each failed attempt, independent of any other account's login outcomes from the same source |
| No secondary defense (MFA, CAPTCHA) | Relying solely on an IP-based attempt counter means a single logic flaw in that counter is sufficient for full compromise | Require multi-factor authentication for sensitive accounts, and add independent, non-bypassable throttling (e.g. exponential backoff per account) as defense in depth |

## Lessons Learned

- Any protection that can be "reset" by an action available to an attacker is not really a protection — here, the fact that *success* (not just the passage of time) clears the failure counter is exactly the gap that makes the entire lockout bypassable.
- Burp Intruder's Pitchfork attack type combined with a resource pool limited to 1 concurrent request is the key enabler here: without strict request ordering, the interleaved "fail, succeed, fail, succeed, ..." pattern this exploit depends on would not be reliably preserved.
- Directly comparable to [[5 - Authentication - Broken Brute-Force Protection, Multiple Credentials per Request|Authentication - Broken Brute-Force Protection, Multiple Credentials per Request]]: both labs defeat brute-force protection not by avoiding detection, but by exploiting a logic gap in how the protection counts what counts as an "attempt" — bundling many attempts into one request there, versus laundering attempts through unrelated successful logins here.

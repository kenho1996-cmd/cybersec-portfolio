---
title: "[PortSwigger] Authentication - Username Enumeration via Different Responses"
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
> **Executive Summary:** The login endpoint returns a subtly different response depending on whether a submitted username exists, even though the visible error text ("Invalid username" vs "Incorrect password") was intended to look identical in failure cases. The actual response body length differs measurably between the two cases, which is enough to automate username enumeration with Burp Intruder. Once a valid username is confirmed, the same brute-force approach against the password field — this time distinguished by HTTP status code (`200` vs `302`) — recovers the working credential pair outright. Overall risk: **High** (unauthenticated account takeover via a two-stage automated brute-force, enabled entirely by a response-differentiation flaw).

Lab: PortSwigger Web Security Academy, *Username enumeration via different responses* (Apprentice). The account uses a predictable username and password drawn from two supplied wordlists (candidate usernames, candidate passwords). Goal: enumerate a valid username, brute-force that user's password, then access the account page.

## Reconnaissance & Enumeration

- The lab description confirms the target is vulnerable to both username enumeration and password brute-forcing, with the valid credential pair drawn from two published wordlists.

![[auth1-1-lab-description.png]]

*Lab description: "Username enumeration via different responses" — enumerate a valid username, brute-force that user's password, then access the account page.*

- Submitted a deliberately invalid username/password pair on the login form to generate a baseline failed-login request for Burp to capture.

![[auth1-2-login-baseline.png]]

*Baseline login attempt with an arbitrary invalid username/password, used to capture the `POST /login` request structure in Burp.*

- Located the captured `POST /login` request in Burp's Proxy HTTP history.

![[auth1-3-burp-proxy-login-request.png]]

*Burp Proxy HTTP history: the captured `POST /login` request (highlighted), sent to Intruder for the username enumeration attack.*

## Exploitation

### Stage 1 — Enumerate the valid username

1. Sent the `POST /login` request to Burp Intruder, set a Sniper attack with a single payload position on the `username` parameter, and loaded the supplied candidate-username wordlist as a Simple list payload (password left at a static placeholder value).

![[auth1-4-intruder-username-payload.png]]

*Burp Intruder: payload position on `username` (`§asdada§`) and the candidate-username wordlist loaded in the Payloads panel (both highlighted).*

2. Ran the attack (101 requests) and sorted the results table by the `Length` column. Nearly every response was padded to an identical length (`3352` bytes) for the generic "Invalid username" message — except one candidate, `adam`, whose response was `3354` bytes, standing out from the rest once sorted.

![[auth1-5-username-attack-sorted.png]]

*Intruder results sorted by response `Length`: the `adam` row (highlighted) is the one anomalous length value once sorted to the top, against a sea of identical `3352`-byte responses for every invalid username.*

3. Selected the `adam` row and confirmed its response text reads **"Incorrect password"** rather than the generic "Invalid username" shown for every other candidate — proof that `adam` is a valid account on the system.

![[auth1-6-adam-incorrect-password.png]]

*The `adam` request/response pair (row highlighted): the response text reads "Incorrect password" (highlighted) instead of "Invalid username", confirming `adam` is a valid username.*

### Stage 2 — Brute-force the password

4. Cleared the previous payload positions, fixed `username=adam`, and added a new Sniper payload position on the `password` parameter, loading the supplied candidate-password wordlist.

![[auth1-7-intruder-password-payload.png]]

*Burp Intruder: `username` now fixed to `adam`, payload position moved to `password` (`§dsfgdgsgf§`), with the candidate-password wordlist loaded (both highlighted).*

5. Ran the attack (100 requests) against the password wordlist.

![[auth1-8-password-attack-running.png]]

*Password brute-force attack in progress against the `adam` account using the candidate-password wordlist.*

6. Every incorrect password returned an identical `200` status with the same response length, except one request — a single candidate from the wordlist — which returned **`302 Found`**, redirecting to `/my-account?id=adam` and issuing a fresh session cookie: the unambiguous signature of a successful login.

![[auth1-9-joshua-302-found.png]]

*The matching candidate's row (highlighted) is the sole `302 Found` response among 100 attempts; the response headers (highlighted) show the redirect to `/my-account?id=adam` and a new session cookie — confirming the correct password.*

7. Manually entered the enumerated username (`adam`) on the login form ahead of submitting the recovered password.

![[auth1-10-manual-login-adam.png]]

*Manually re-entering the enumerated username `adam` (highlighted) on the login form before submitting the brute-forced password.*

8. Logged in with the enumerated username and recovered password, reaching the account page and solving the lab.

![[auth1-11-lab-solved.png]]

*Lab marked `Solved` with the "Congratulations, you solved the lab!" banner; account page confirms the username is `adam` (all highlighted).*

## Remediation

| Finding | Root cause | Fix |
|---------|------------|-----|
| Username enumeration via response-length differential | The generic "Invalid username" error page was padded to a fixed length to *look* identical to "Incorrect password", but the padding didn't actually match — leaving a measurable length difference an automated tool can distinguish | Return byte-for-byte identical responses (status code, headers, body length, and timing) for both "no such user" and "wrong password" cases, ideally a single generic "Invalid username or password" message with no distinguishing characteristic at all |
| No rate limiting or lockout on the login endpoint | 101 username guesses and 100 password guesses were submitted back-to-back with no throttling, CAPTCHA, or account lockout triggered | Implement progressive delays, IP/account-based rate limiting, and temporary lockout after repeated failures, combined with CAPTCHA after a small number of failed attempts |
| Successful login distinguishable purely by HTTP status code | A `302` redirect with a fresh session cookie is trivially distinguishable from `200` failure responses in an automated scan | This is an inherent part of normal login flow and can't be hidden outright, which is exactly why the first two controls (identical failure responses, rate limiting) are the layers that actually need to hold |
| Predictable, wordlist-guessable credentials | The account's username and password were both drawn from small, publicly known wordlists | Enforce minimum password complexity and reject passwords present in known breach/common-password lists; avoid predictable usernames tied to common naming conventions |

## Lessons Learned

- "Looks the same" is not the same as "is the same" — a near-identical error page is still distinguishable if even one byte of length, timing, or header content differs, and automated tools like Burp Intruder are built exactly to surface that kind of differential at scale.
- A two-stage brute-force (enumerate the account, then brute-force its credential) is dramatically more efficient than guessing username/password pairs together, because each stage only needs to search one dimension — this is the core reason username enumeration flaws are treated as high-severity in their own right, even before any password is recovered.
- Sorting Intruder results by a secondary signal (response length, timing, status code) rather than just reading every response by hand is the practical technique that makes this class of attack tractable against a wordlist of any real size.
- Related: this is a lower-level sibling of [[9 - Access Control - Insecure Direct Object References|Access Control - Insecure Direct Object References]] and [[11 - Access Control - Method-Based Access Control Can Be Circumvented|Access Control - Method-Based Access Control Can Be Circumvented]] in spirit — in each case, a control that holds up against casual inspection fails against systematic, automated probing of every available signal in the response.

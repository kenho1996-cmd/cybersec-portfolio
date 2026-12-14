---
title: "[PortSwigger] Authentication - Password Reset Broken Logic"
date: 2026-12-14
tags:
  - writeup
  - portswigger
  - authentication
  - password-reset
  - broken-access-control
draft: false
---

> [!summary]
> **Executive Summary:** The password-reset endpoint accepts a `temp-forgot-password-token` value and a `username` as separate, independently-controlled parameters in the same request — and critically, never actually validates that the submitted token corresponds to the submitted username (or even that it's a non-empty, valid token at all). Removing the token value entirely still lets the reset go through, and swapping the `username` parameter to a different account resets *that* account's password with no proof of ownership whatsoever. Overall risk: **Critical** (unauthenticated full account takeover of any user by name, with no token, code, or prior access to that account needed at all).

Lab: PortSwigger Web Security Academy, *Password reset broken logic* (Apprentice). My own credentials (`wiener:peter`) are known; the victim's username (`carlos`) is known but nothing else about their account. Goal: reset Carlos's password and access his account page.

## Reconnaissance & Enumeration

- The lab description confirms the target: reset Carlos's password using only his known username, then log in and reach his account page.

![[auth3-1-lab-description.png]]

*Lab description: my own credentials and the victim's username (both highlighted) are known; the goal is to reset the victim's password and access his account.*

- Walked through the normal password-reset flow on my own account first, to understand its mechanics. Submitted my own username on the "Forgot your password?" form.

![[auth3-2-forgot-password-own-username.png]]

*Submitting my own username (highlighted) to the password-reset request form, to observe the normal flow before testing for a flaw.*

- Used the lab's **Email client** feature to view the password-reset email, which contains a reset link carrying a `temp-forgot-password-token` query parameter.

![[auth3-3-reset-email-with-token.png]]

*The password-reset email's link (highlighted), carrying a `temp-forgot-password-token` value as a URL query parameter — this is the token intended to prove the recipient owns the account.*

- Followed the link and reset my own password to confirm the flow works normally end-to-end.

![[auth3-4-reset-own-password-form.png]]

*The "New password" / "Confirm new password" form reached via the emailed reset link, used to reset my own account's password as a baseline.*

- In Burp Proxy's HTTP history, located the captured `POST /forgot-password?temp-forgot-password-token=...` request submitted when confirming the new password. Critically, this request's body carries **both** the token *and* a separate `username` parameter as a hidden form field — two independently-controlled values, rather than the server deriving the username from the token itself.

![[auth3-5-repeater-baseline-request.png]]

*The captured password-confirmation request's body (highlighted): `temp-forgot-password-token=...&username=wiener&new-password-1=...&new-password-2=...` — the token and username travel as two separate, independently-editable parameters.*

## Exploitation

1. In Burp Repeater, tested whether the token value is actually checked at all by deleting it — both from the URL query string and from the `temp-forgot-password-token` field in the request body — while leaving `username=wiener` unchanged. The password reset still succeeded. This confirms the server never validates the token value against anything; it's accepted as present but not actually checked.
2. Requested a fresh password reset in the browser to get a clean, usable session state, then captured the equivalent confirmation request in Repeater again.
3. This time, deleted the `temp-forgot-password-token` value as before, **and additionally changed the `username` parameter from `wiener` to `carlos`**, setting a new password of my choosing.

![[auth3-6-repeater-token-removed-carlos.png]]

*The tampered request (highlighted): `temp-forgot-password-token=` left empty and `username=carlos` substituted in, with a new chosen password — the response (highlighted) is `302 Found`, confirming the reset succeeded for the victim's account with no token and no prior access to it whatsoever.*

4. Logged in to `carlos`'s account using the newly-set password and accessed the account page, solving the lab.

![[auth3-7-lab-solved.png]]

*Lab marked `Solved` (highlighted); account page confirms the username is `carlos`, now controlled entirely through the forged reset request.*

## Remediation

| Finding | Root cause | Fix |
|---------|------------|-----|
| Password reset accepts an unvalidated token | The `temp-forgot-password-token` parameter is present in the request but the server never actually checks that its value is correct, non-empty, or tied to anything | Validate the token server-side on every password-reset confirmation request: it must exist, must not be empty, must match a token the server itself issued, and must not have expired or been used already |
| Username supplied as an independent, client-controlled parameter | The server derives *whose* password to reset from the client-supplied `username` field rather than from the token itself, so the two values can be mismatched arbitrarily | Bind the token to a specific account server-side at issuance time (e.g. a server-side record mapping token → user ID), and reset *that* account's password regardless of what `username` value the client sends — the token alone should determine identity, with no separate parameter needed |
| No one-time-use enforcement observed on the token | Testing proceeded by issuing fresh tokens for each attempt, but the underlying design flaw (unchecked token) means even a single-use token enforcement wouldn't close this gap, since the token isn't checked at all | Enforce single-use, time-limited tokens *in addition to* fixing the core validation gap — this is defense in depth, not a substitute for actually checking the token |

## Lessons Learned

- A password-reset token is only a security control if the server actually verifies it against something — in this lab, the mere *presence* of a token-looking parameter was enough to make the flow look secure at a glance, while the server-side check was entirely missing.
- Splitting "prove who you are" (the token) from "who this action applies to" (the username) into two independently-controlled parameters is a recurring anti-pattern: whenever an identity claim and an authorization proof travel as separate fields, test whether the proof is actually checked against the claim, or just checked for presence.
- This is conceptually close to [[2 - Authentication - 2FA Simple Bypass|Authentication - 2FA Simple Bypass]]: in both labs, a step that *looks* like a security gate (a verification code page, a reset-token parameter) turns out to have no actual server-side enforcement behind it, and the bypass is discovered simply by testing what happens when the "required" piece is removed.
- Related: [[1 - Authentication - Username Enumeration via Different Responses|Authentication - Username Enumeration via Different Responses]].

---
title: "[PortSwigger] Authentication - 2FA Simple Bypass"
date: 2026-12-14
tags:
  - writeup
  - portswigger
  - authentication
  - 2fa
  - broken-access-control
draft: false
---

> [!summary]
> **Executive Summary:** After submitting a valid username and password, the application takes the user to a second-factor verification page — but the user's session is already fully authenticated at that point, and the 2FA prompt is enforced only by which page the application chooses to redirect to next, not by any server-side check that the code was actually verified. Knowing the URL that a successful 2FA check normally redirects to (`/my-account`) is enough to reach it directly, skipping the code prompt entirely for any account whose username and password are already known. Overall risk: **High** (complete bypass of a second authentication factor using only knowledge of a static post-login URL).

Lab: PortSwigger Web Security Academy, *2FA simple bypass* (Apprentice). My own credentials (`wiener:peter`) and the victim's credentials (`carlos:montoya`) are both already known; the victim's 2FA verification code is not. Goal: access Carlos's account page without that code.

## Reconnaissance & Enumeration

- The lab description confirms both credential pairs are already known, and that the only missing piece is the victim's 2FA code — framing this explicitly as a 2FA-bypass exercise rather than a credential-recovery one.

![[auth2-1-lab-description.png]]

*Lab description: both credential pairs (highlighted) are already known; the goal is to bypass the victim's 2FA code entirely.*

- Logged in with my own credentials first, to observe the normal 2FA flow. As expected, successful username/password authentication leads to a second-factor prompt rather than the account page directly.

![[auth2-2-2fa-prompt-own-account.png]]

*The 2FA verification-code prompt shown immediately after a correct username/password login — reached before any code has been entered.*

- Used the lab's **Email client** feature to read my own 2FA verification code, confirming the code-delivery mechanism and establishing a working baseline for the normal flow.

![[auth2-3-own-2fa-code-email.png]]

*My own 2FA verification-code email (highlighted) — confirms the code-delivery mechanism, though this value is only needed to complete the normal flow, not the bypass.*

- Rather than entering that code, I navigated to the account page directly and made a note of its URL pattern (`/my-account?id=wiener`) — the address the application redirects to *after* a 2FA code is successfully verified.

## Exploitation

1. Logged out, then logged back in using the **victim's** credentials (`carlos:montoya`) instead of my own.

![[auth2-4-login-as-carlos.png]]

*Logging in with the victim's username (highlighted) and password — this succeeds and reaches the same 2FA prompt seen earlier, now tied to Carlos's session.*

2. As expected, this reached the same 2FA verification-code prompt — this time for Carlos's account, and without access to Carlos's email or verification code.
3. Rather than supplying any code, manually edited the browser's address bar to navigate directly to `/my-account` — the URL noted from my own successful 2FA flow earlier.

![[auth2-5-manual-url-bypass.png]]

*Manually typing the noted post-2FA URL into the address bar (highlighted) while still on Carlos's unverified 2FA prompt — the browser's own autocomplete even surfaces the exact pattern (`/my-account?id=wiener`) from the earlier, legitimate visit.*

4. The page loaded successfully — the application performed no server-side check that the 2FA step had actually been completed for this session, and the account page rendered as Carlos.

## Lab Solved

![[auth2-6-lab-solved.png]]

*Lab marked `Solved` with the "Congratulations, you solved the lab!" banner; account page confirms the username is `carlos` (both highlighted) — reached without ever supplying a verification code.*

## Remediation

| Finding | Root cause | Fix |
|---------|------------|-----|
| 2FA step is enforced only by UI flow, not by server-side session state | After username/password authentication, the server treats the session as fully logged in and simply *displays* a code-entry page next; it never checks whether that code was actually verified before serving `/my-account` | Use a distinct, limited-privilege intermediate session state after the first factor succeeds — one that is only upgraded to a fully authenticated session once the second factor is independently verified server-side, and that rejects any request to authenticated endpoints until that upgrade happens |
| Protected pages reachable by URL regardless of authentication stage | `/my-account` performed no check of the session's authentication stage at all — only whether *a* session cookie was present | Gate every authenticated endpoint on the *current* authentication stage stored server-side, not merely on session-cookie presence; a session that has only passed the first factor must be rejected the same way an unauthenticated one would be |
| Predictable post-2FA URL pattern reusable across accounts | The `/my-account?id=<username>` pattern observed from one account directly maps to the equivalent page for a different account, with no per-step token to prevent reuse | Independent of the above fix, avoid exposing a URL pattern that generalizes trivially across accounts; this is secondary to the missing stage check, but reduces the ease of guessing the bypass |

## Lessons Learned

- A multi-step login flow is not actually multi-factor if the server doesn't track *which* factors have been completed for the current session — from the server's point of view here, the 2FA prompt was just another page to display, not a gate it was actually enforcing.
- The most useful reconnaissance step in this lab was completing the *legitimate* flow on my own account first, specifically to learn the URL the application redirects to on success — the bypass itself required no exploit payload, only that one piece of information.
- This is conceptually the authentication-layer sibling of [[10 - Access Control - URL-Based Access Control Can Be Circumvented|Access Control - URL-Based Access Control Can Be Circumvented]]: in both cases, a control that looks like it's enforced by the request flow turns out to have no actual server-side state backing it, and is bypassed simply by requesting the right URL directly.
- Related: [[1 - Authentication - Username Enumeration via Different Responses|Authentication - Username Enumeration via Different Responses]].

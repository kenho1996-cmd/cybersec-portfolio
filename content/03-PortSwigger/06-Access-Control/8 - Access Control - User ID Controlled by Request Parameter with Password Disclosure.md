---
title: "[PortSwigger] Access Control - User ID Controlled by Request Parameter with Password Disclosure"
date: 2026-12-13
tags:
  - writeup
  - portswigger
  - access-control
  - idor
draft: false
---

> [!summary]
> **Executive Summary:** The account page's `id`-controlled IDOR (seen throughout this series: [[5 - Access Control - User ID Controlled by Request Parameter|Lab 5]], [[6 - Access Control - User ID Controlled by Request Parameter with Unpredictable User IDs|Lab 6]], [[7 - Access Control - User ID Controlled by Request Parameter with Data Leakage in Redirect|Lab 7]]) this time discloses a password rather than an API key. The page prefills a masked `<input type="password">` with the current user's existing password — masked visually in the browser, but still present in plaintext in the HTML source's `value` attribute. Switching `id` to `administrator` and reading the raw HTTP response in Burp reveals the administrator's real password, which can then be used to log in directly and delete `carlos` via the admin panel. Overall risk: **Critical** (full administrative account takeover, not just data disclosure).

Lab: PortSwigger Web Security Academy, *User ID controlled by request parameter with password disclosure* (Apprentice). Provided credentials: `wiener:peter`.

## Reconnaissance & Enumeration

- The lab description confirms the account page prefills a masked password input with the current user's existing password, and that the goal is to retrieve the `administrator` account's password this way, then use it to delete `carlos`.

![[ac8-1-lab-description.png]]

*Lab description: "User ID controlled by request parameter with password disclosure" — retrieve the administrator's password and use it to delete `carlos`, logging in first as `wiener:peter`.*

- Confirmed the baseline: `wiener`'s own account page at `/my-account?id=wiener`, showing a masked `Password` field pre-filled with `wiener`'s own (short) password.

![[ac8-2-own-account-baseline.png]]

*`wiener`'s own account page — the `Password` field is masked but prefilled, matching the lab description.*

## Exploitation

1. **Edit the `id` parameter to `administrator`.** The page loads successfully and shows `Your username is: administrator`, with the masked `Password` field now prefilled with a visibly longer string of dots — the administrator's own (longer) password, still masked in the rendered page.

![[ac8-3-id-administrator-masked.png]]

*`/my-account?id=administrator` (address bar highlighted) — the masked `Password` field (highlighted) is now prefilled with the administrator's password, visually hidden but present in the page.*

2. **Inspect the raw HTTP response in Burp Repeater instead of the rendered page.** The masked input is only hidden by the browser's `type="password"` rendering — the underlying HTML still contains the administrator's real password, in plaintext, in the input's `value` attribute.

![[ac8-4-burp-password-disclosed.png]]

*Burp Repeater: request `GET /my-account?id=administrator` (highlighted), with the response source revealing the administrator's real password in the password input's `value` attribute (highlighted) — masking is a client-side display property only, not actual protection.*

3. **Log in as `administrator` using the disclosed password.**

![[ac8-5-login-as-administrator.png]]

*Login form with `administrator` (highlighted) as the username and the disclosed password (highlighted) entered.*

4. **Confirm the login succeeded** — an `Admin panel` link now appears in the navigation bar, visible only to administrators.

![[ac8-6-admin-panel-link-appears.png]]

*Logged in as `administrator` — the `Admin panel` nav link (highlighted) confirms successful privilege escalation.*

5. **Open the admin panel and delete `carlos`.**

![[ac8-7-admin-panel-users.png]]

*Admin panel's Users list, with `carlos`'s `Delete` link (highlighted).*

6. **Confirm the lab is solved.**

![[ac8-8-lab-solved.png]]

*Lab marked `Solved`, with the "Congratulations, you solved the lab!" banner and "User deleted successfully!" confirmation (all highlighted).*

## Remediation

| Finding | Root cause | Fix |
|---------|------------|-----|
| Full account takeover via password disclosure | The account page prefills a password field with the user's actual existing password, serialized into the HTML regardless of which `id` is requested, relying only on `type="password"` to hide it visually | Never return an existing password to the client in any form, masked or not — a change-password form needs no prefilled value; if a "password set" indicator is required, use a boolean flag, not the password itself |
| Underlying IDOR unchanged from the rest of this lab series | The `id` parameter is still attacker-controlled with no server-side ownership check | As in every related lab: derive "whose data to return" from the authenticated session only, never from a client-supplied parameter |
| False sense of security from client-side masking | The development team evidently treated `type="password"`'s visual masking as equivalent to the data being protected | Client-side masking only affects rendering; it does nothing to prevent the value from being read directly out of the HTTP response or page source |

## Lessons Learned

- `type="password"` hides a value from the *screen*, not from the response. Any inspection of the raw HTTP traffic — view-source, a proxy, or even a browser's DevTools Elements panel — reveals the underlying value in full.
- This is the fourth and most severe variant of the same account-page IDOR in this series: [[5 - Access Control - User ID Controlled by Request Parameter|Lab 5]] (API key via plain IDOR), [[6 - Access Control - User ID Controlled by Request Parameter with Unpredictable User IDs|Lab 6]] (API key via GUID-based IDOR), [[7 - Access Control - User ID Controlled by Request Parameter with Data Leakage in Redirect|Lab 7]] (API key leaked despite a redirect), and this lab (the administrator's actual password, leading directly to full admin account takeover). All four share the identical missing check; only the sensitivity of what leaks increases.
- Never prefill a form with a secret the server already has and the client doesn't need back — if the UI only needs to show "a password is set," send a flag, not the value.

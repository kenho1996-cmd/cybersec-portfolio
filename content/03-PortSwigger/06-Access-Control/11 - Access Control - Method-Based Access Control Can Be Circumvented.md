---
title: "[PortSwigger] Access Control - Method-Based Access Control Can Be Circumvented"
date: 2026-12-13
tags:
  - writeup
  - portswigger
  - access-control
  - broken-access-control
draft: false
---

> [!summary]
> **Executive Summary:** The admin panel's user-role endpoint (`/admin-roles`) enforces its administrator-only check solely against `POST` requests — any other HTTP method sails through the role check entirely, because the access-control logic was wired to a specific verb instead of to the operation it protects. Submitting the exact same promote/demote request as a `GET` instead of a `POST` lets a non-admin user (`wiener`) promote themself directly to administrator. Overall risk: **Critical** (full privilege escalation to administrator from an ordinary low-privilege account).

Lab: PortSwigger Web Security Academy, *Method-based access control can be circumvented* (Practitioner). Admin credentials provided for familiarization: `administrator:admin`. Goal: log in as `wiener:peter` and promote that account to administrator.

## Reconnaissance & Enumeration

- The lab description states the access controls are based partly on HTTP method — a direct hint that the check might only apply to one specific verb.

![[ac11-1-lab-description.png]]

*Lab description: "Method-based access control can be circumvented" — log in as `wiener:peter` and promote that account to administrator.*

- Logged in as `administrator` to explore the legitimate admin panel flow.

![[ac11-2-admin-baseline.png]]

*Baseline: logged in as `administrator`.*

- In the admin panel, selected `carlos (NORMAL)` and used `Upgrade user` to see the legitimate promotion request.

![[ac11-3-admin-panel-carlos-normal.png]]

*Admin panel: `carlos` selected as `NORMAL`, about to be promoted via the `Upgrade user` control (highlighted).*

- Captured that request in Burp Proxy for use as a template in Repeater — a `POST /admin-roles` request.

![[ac11-4-burp-proxy-promote-request.png]]

*Burp Proxy: the intercepted `POST /admin-roles` request (highlighted) used to promote `carlos`, captured for reuse in Repeater.*

- Logged in separately (in a private window) as the low-privilege account `wiener`, confirming its baseline account page.

![[ac11-5-wiener-baseline.png]]

*Baseline: logged in as the non-admin account `wiener`.*

## Exploitation

1. **Replay the promotion request using `wiener`'s session.** Swapped the session cookie in the captured `POST /admin-roles` request (body: `username=carlos&action=upgrade`) for `wiener`'s own session cookie and sent it. The response is `401 "Unauthorized"` — confirming the application does check the role of the requesting user, at least for `POST`.

![[ac11-6-post-unauthorized.png]]

*`POST /admin-roles` replayed with `wiener`'s session cookie (highlighted) and the original body (highlighted) — rejected with `401 "Unauthorized"` (highlighted), confirming a role check is enforced for this method.*

2. **Probe how the method itself is parsed.** Changed the method from `POST` to the invalid `POSTX`. Instead of another `401`, the response changed to a `400 "Missing parameter 'username'"` — meaning the request reached the application's parameter-parsing logic for *any* method, but the role check that previously fired for `POST` did not trigger for `POSTX`. This strongly suggests the authorization check is hard-coded to the literal string `POST`, while the underlying business logic accepts (and parses parameters from) any method.

![[ac11-7-postx-missing-parameter.png]]

*Method changed to the invalid `POSTX` (highlighted); the response is now a parameter error (highlighted) rather than `401`, meaning the role check didn't run for this method at all.*

3. **Convert the request to a valid method the role check doesn't cover: `GET`.** Moved the body parameters (`username=carlos&action=upgrade`) into the query string and sent it as `GET /admin-roles?username=carlos&action=upgrade`. The response is `302 Found`, redirecting to `/admin` — the promotion succeeded, using `wiener`'s own unprivileged session, simply because the role check never applies to `GET`.

![[ac11-8-get-method-bypass.png]]

*`GET /admin-roles?username=carlos&action=upgrade` (highlighted) using `wiener`'s session succeeds with `302 Found` to `/admin` (highlighted) — the method-based check is completely bypassed.*

4. **Change the target username from `carlos` to `wiener` and resend**, promoting my own low-privilege account to administrator instead.

![[ac11-9-username-changed-to-wiener.png]]

*`username` parameter changed from `carlos` to `wiener` (highlighted) — about to self-promote via the same `GET` bypass.*

5. **Confirm the lab is solved** — logged in as `wiener`, now with an `Admin panel` link visible.

![[ac11-10-lab-solved.png]]

*Lab marked `Solved` with the "Congratulations, you solved the lab!" banner; logged in as `wiener` (all highlighted), who now has admin-panel access.*

6. **Verify in the admin panel** that `wiener` is now listed as `(ADMIN)`.

![[ac11-11-wiener-now-admin.png]]

*Admin panel's user dropdown confirming `wiener (ADMIN)` (highlighted) — successful self-promotion to administrator.*

## Remediation

| Finding | Root cause | Fix |
|---------|------------|-----|
| Privilege escalation via HTTP method substitution | The role/authorization check for `/admin-roles` is implemented against the literal HTTP method string `POST`, while the endpoint's actual business logic (parameter parsing, the promote/demote action) is method-agnostic and processes `GET`, or any other verb, identically | Enforce authorization checks at the level of the *route/operation*, independent of HTTP method — the same code path that performs the privileged action must always run the same authorization check, regardless of which verb reached it |
| Inconsistent behavior across methods exposed the flaw | `POSTX` returning a parameter-parsing error (rather than another `401`) revealed that the role check and the parameter-parsing/business logic are two separate code paths that aren't both guaranteed to run together | Centralize authorization enforcement in a single, method-independent middleware/filter applied before any handler logic executes, so there is no method or routing path that can reach the sensitive action without first passing the check |
| Lack of strict method allowlisting | The framework/router accepted methods beyond the intended `POST` (and even malformed ones like `POSTX`) for the same endpoint | Explicitly restrict each route to only the HTTP methods it is designed to support, rejecting all others outright, in addition to (not instead of) a method-independent authorization check |

## Lessons Learned

- Access-control logic tied to a specific HTTP method is a real-world anti-pattern: frameworks are often lenient about which methods reach a given route handler, so a check written as "if method is POST, require admin" silently becomes "every other method requires nothing."
- Sending a deliberately invalid method (like `POSTX`) is a useful diagnostic technique: a *different* error type (parameter error vs. authorization error) reveals that two independent code paths exist, and that only one of them is gated by the role check.
- This is conceptually distinct from the IDOR-style labs earlier in this series ([[5 - Access Control - User ID Controlled by Request Parameter|Lab 5]] through [[9 - Access Control - Insecure Direct Object References|Lab 9]]) and from [[10 - Access Control - URL-Based Access Control Can Be Circumvented|Lab 10]]'s path-based bypass — here, the exploitable discrepancy is entirely in *which HTTP verb* the access-control check considers "privileged."

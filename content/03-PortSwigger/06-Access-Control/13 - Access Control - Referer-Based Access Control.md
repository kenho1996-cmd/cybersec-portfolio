---
title: "[PortSwigger] Access Control - Referer-Based Access Control"
date: 2026-12-13
tags:
  - writeup
  - portswigger
  - access-control
  - broken-access-control
draft: false
---

> [!summary]
> **Executive Summary:** The admin-promotion endpoint attempts to enforce access control by checking the `Referer` header — only treating a request as authorized if it appears to have originated from the admin panel page itself. This is a client-controlled header that trivially survives being captured and replayed, so copying a legitimately-admin-originated request (with its `Referer` header intact) and simply swapping the session cookie and target username bypasses the control entirely. Overall risk: **Critical** (full self-promotion to administrator from an ordinary low-privilege account).

Lab: PortSwigger Web Security Academy, *Referer-based access control* (Practitioner). Admin credentials provided for familiarization: `administrator:admin`. Goal: log in as `wiener:peter` and promote that account to administrator.

## Reconnaissance & Enumeration

- The lab description states the control mechanism directly: access to admin functionality is gated on the `Referer` header.

![[ac13-1-lab-description.png]]

*Lab description: "Referer-based access control" — access to certain admin functionality is controlled based on the `Referer` header.*

- Logged in as `administrator`, opened the admin panel, and promoted `carlos` via the normal `Upgrade user` flow, confirming it succeeds and `carlos` is now listed as `(ADMIN)`.

![[ac13-2-admin-panel-carlos-promoted.png]]

*Admin panel confirms `carlos (ADMIN)` (highlighted) after a legitimate promotion performed as `administrator` — this request is what gets captured and reused in the exploit.*

- To confirm the nature of the control, tried browsing directly to `/admin-roles?username=carlos&action=upgrade` as the low-privilege user `wiener` by typing the URL into the address bar. Because a direct address-bar navigation sends no `Referer` header at all, the server responded `"Unauthorized"` — confirming the endpoint checks for *some* value in `Referer`, not just the session's privilege level.

![[ac13-3-direct-nav-unauthorized.png]]

*Direct navigation to `/admin-roles?username=carlos&action=upgrade` (highlighted URL) returns `"Unauthorized"` (highlighted) when no `Referer` header is sent.*

- Reproduced the same result in Burp Repeater: sending the request with `wiener`'s own session cookie but no `Referer` header returns `401 Unauthorized`.

![[ac13-4-repeater-no-referer-401.png]]

*Burp Repeater: request with `wiener`'s session cookie (highlighted) and no `Referer` header returns `401 Unauthorized` (highlighted) — confirming the `Referer` header is the actual gate.*

## Exploitation

1. **Reuse the legitimately-captured admin request** from the earlier promotion of `carlos` — it was sent from the admin panel page, so it already carries a valid `Referer: https://<lab-id>.web-security-academy.net/admin` header.
2. **Replace the session cookie** in that request with `wiener`'s own session cookie, and **change the `username` parameter** from `carlos` to `wiener`. The `Referer` header is left untouched — it still points at `/admin`, which is all the server actually checks.
3. **Resend the request.** Because `Referer` is entirely client-controlled and trivially forged/replayed, and the endpoint does no further verification of the caller's actual session privileges, the server honors it. The response is `302 Found`, redirecting to `/admin`, confirming the role change succeeded using only `wiener`'s own unprivileged session.

![[ac13-5-repeater-with-referer-302.png]]

*The same request replayed with a valid `Referer: /admin` header still present, `wiener`'s session cookie, and `username=wiener` (highlighted) — the server returns `302 Found`, confirming the forged `Referer` satisfies the access check.*

4. **Confirm the lab is solved** — logged in as `wiener`, now with admin-panel access.

![[ac13-6-lab-solved.png]]

*Lab marked `Solved` with the "Congratulations, you solved the lab!" banner; logged in as `wiener` (all highlighted), who now has admin-panel access.*

## Remediation

| Finding | Root cause | Fix |
|---------|------------|-----|
| Privilege escalation via `Referer`-based access control | The `Referer` header is fully attacker-controlled; the server trusts its presence/value as a proxy for "this request came from an authorized page" | Never use `Referer`, `Origin`, or any other client-supplied header as an access-control mechanism — enforce authorization server-side based on the authenticated session's actual role/privileges |
| No server-side privilege check on the request itself | The endpoint performs no check of whether the *session* making the request belongs to an administrator — only whether a header looks right | Re-validate the caller's role from server-side session state on every privileged request, independent of any header value |
| Legitimate admin requests are trivially replayable with a different identity | Nothing binds the captured request's `Referer`/body to the specific session that originally sent it | Use anti-CSRF tokens or equivalent per-session, per-action tokens tied server-side to the authenticated admin session, not reusable across sessions |

## Lessons Learned

- `Referer`-based access control is a variant of the same mistake seen in [[10 - Access Control - URL-Based Access Control Can Be Circumvented|Lab 10]] (trusting a client-controlled header for routing/authorization decisions) — any header the client sends is a value the client can also forge or omit.
- Capturing one legitimately-privileged request is often enough to bypass an entire access-control scheme, if that scheme checks anything replayable (a header, a cookie, a body parameter) rather than re-verifying the caller's actual session privileges server-side on every request — the same lesson reinforced across [[11 - Access Control - Method-Based Access Control Can Be Circumvented|Lab 11]] and [[12 - Access Control - Multi-Step Process with No Access Control on One Step|Lab 12]].

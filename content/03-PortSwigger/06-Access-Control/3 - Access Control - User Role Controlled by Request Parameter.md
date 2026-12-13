---
title: "[PortSwigger] Access Control - User Role Controlled by Request Parameter"
date: 2026-12-13
tags:
  - writeup
  - portswigger
  - access-control
  - broken-access-control
draft: false
---

> [!summary]
> **Executive Summary:** Unlike [[1 - Access Control - Unprotected Admin Functionality|Lab 1]] and [[2 - Access Control - Unprotected Admin Functionality with Unpredictable URL|Lab 2]], this admin panel *does* check whether the requester is an administrator before granting access — but that check relies entirely on a client-supplied cookie, `Admin`, whose value (`true`/`false`) the server trusts without any server-side verification against the actual authenticated user's role. Since the cookie is just a plaintext flag sent back to the server on every request, a logged-in low-privilege user can simply edit their own `Admin=false` cookie to `Admin=true` and be treated as an administrator — no credential theft, no session hijacking, just editing a value the client was never supposed to be able to influence. Overall risk: **Critical** (complete privilege escalation from a standard authenticated user to administrator, achievable by anyone with basic HTTP-proxy tooling).

Lab: PortSwigger Web Security Academy, *User role controlled by request parameter* (Apprentice). Provided credentials: `wiener:peter`.

## Reconnaissance & Enumeration

- The lab description states the admin panel is at the known path `/admin`, and — critically — that it "identifies administrators using a forgeable cookie." This immediately signals the vulnerability class: client-controlled authorization state.

![[ac3-1-lab-description.png]]

*Lab description: "User role controlled by request parameter" — the admin panel at `/admin` identifies administrators using a forgeable cookie; solve by deleting `carlos`, logging in first as `wiener:peter`.*

- Logged in as the provided low-privilege user, `wiener` / `peter`, via the standard login form.

![[ac3-2-login-baseline.png]]

*Logging in with the provided low-privilege credentials, `wiener` / `peter` (fields highlighted).*

- Intercepted the resulting login request/response cycle in Burp Proxy. The request carries a session cookie that already includes `Admin=false` — confirming the admin/non-admin distinction is tracked as a separate, plainly-visible cookie attribute sent back and forth with every request, not derived server-side from the authenticated session alone.

![[ac3-3-burp-cookie-admin-false.png]]

*Burp Proxy: the login `POST` request (table row highlighted) carries `Cookie: session=...; Admin=false` (highlighted) — the admin flag is a separate, client-visible, and therefore forgeable cookie attribute.*

- Confirmed that, as an ordinary logged-in user with `Admin=false`, directly visiting `/admin` is correctly blocked: *"Admin interface only available if logged in as an administrator."*

![[ac3-4-admin-panel-blocked.png]]

*`/admin` while authenticated as `wiener` with `Admin=false`: blocked with "Admin interface only available if logged in as an administrator" (highlighted).*

## Exploitation

1. **Forge the `Admin` cookie value.** Since the cookie is sent from the client and the server apparently trusts it at face value, the fix is as simple as changing `Admin=false` to `Admin=true` on any subsequent request — whether by intercepting and editing the `Set-Cookie`/`Cookie` value live in Burp Proxy, or, as done here, by sending a `GET /admin` request through Burp Repeater with the cookie value manually edited to `Admin=true`.

2. **Confirm forged access to the admin panel.** With `Admin=true` set on the request, `/admin` now renders the full admin interface — a new `Admin panel` link appears in the top navigation, and the `Users` list (`wiener`, `carlos`, each with a `Delete` link) is fully visible, even though the lab is not yet solved (no user deleted).

![[ac3-5-cookie-admin-true-forged.png]]

*Burp Repeater: `GET /admin` with the `Cookie` header's `Admin` value manually changed to `true` (highlighted) — the server accepts the forged flag and renders the full admin panel, including the `Users` list and `Delete` links.*

3. **Confirm the exact delete-request format from the panel's own HTML.** Rather than guessing the delete endpoint's parameter name, I inspected the raw HTML response for the `wiener` row's `Delete` link, which resolves to `/admin/delete?username=wiener` — confirming the pattern needed to target `carlos` instead.

![[ac3-6-delete-link-source.png]]

*Burp Repeater response (Pretty tab): the `wiener` row's `Delete` link resolves to `/admin/delete?username=wiener` (highlighted), confirming the endpoint and parameter needed to delete `carlos`.*

4. **Send the delete request for `carlos`, still with the forged `Admin=true` cookie.** `GET /admin/delete?username=carlos` returns an `HTTP/2 302 Found` redirecting back to `/admin` — the standard success response for this action, identical in shape to a legitimate administrator's delete request.

![[ac3-7-delete-carlos-request.png]]

*Burp Repeater: `GET /admin/delete?username=carlos` (request line highlighted) with the forged `Admin=true` cookie still attached, returning `HTTP/2 302 Found` / `Location: /admin` (highlighted) — the deletion succeeded.*

5. **Confirm the lab is solved.** The lab is marked `Solved` with the standard congratulations banner.

![[ac3-8-lab-solved.png]]

*Lab marked `Solved` with the "Congratulations, you solved the lab!" banner (both highlighted) — `carlos` deleted using nothing but a forged cookie value.*

## Remediation

| Finding | Root cause | Fix |
|---------|------------|-----|
| Privilege escalation via a forgeable `Admin` cookie | The server trusts a plaintext, client-supplied cookie value as the sole indicator of administrator status, with no server-side verification against the authenticated user's actual stored role | Never store or trust an authorization-relevant flag (admin/role status) in a plaintext, client-modifiable value — look up the user's role server-side (e.g. from the session store or database) on every request, independent of anything the client sends |
| No integrity protection on the role flag | Even if a cookie-based approach were kept, nothing (e.g. a signature, HMAC, or server-side session binding) stops the client from simply editing the value | If role information must travel via a cookie at all, it must be cryptographically signed and verified server-side, or — better — not trusted from the client in the first place |
| Admin panel and its destructive actions (`/admin/delete`) reachable the instant the forged flag is accepted | The `/admin` route and its sub-actions check only the forgeable `Admin` cookie, with no deeper per-action authorization check | Enforce authorization at the point of every sensitive action, not just at the panel's landing page — a forged flag that slips past one check should not then grant blanket access to every action behind it |

## Lessons Learned

- This lab is the clearest illustration yet in this series of **broken access control via a trust boundary violation**: the server asked the client "are you an admin?" and simply believed whatever answer it got back. Compare this with [[1 - Access Control - Unprotected Admin Functionality|Lab 1]] (no check at all) and [[2 - Access Control - Unprotected Admin Functionality with Unpredictable URL|Lab 2]] (a check that's bypassed by disclosure) — this lab adds a third failure mode: a check that exists, but is *delegated to the attacker* to answer honestly.
- Inspecting the raw HTML of a legitimate action (the `wiener` row's `Delete` link) to discover the exact parameter/endpoint shape, rather than guessing, is a reusable habit from this lab — it removed any uncertainty about how `/admin/delete` expects its `username` parameter.
- Any cookie, hidden form field, or request parameter that encodes a privilege or role distinction (`Admin=true/false`, `role=admin`, `isAdmin=1`) is a prime target to probe during an access-control assessment — if the server doesn't independently verify it against something it controls (the session store, the database), it should be assumed forgeable until proven otherwise.
- Related notes: [[1 - Access Control - Unprotected Admin Functionality|Access Control - Unprotected Admin Functionality]], [[2 - Access Control - Unprotected Admin Functionality with Unpredictable URL|Access Control - Unprotected Admin Functionality with Unpredictable URL]].

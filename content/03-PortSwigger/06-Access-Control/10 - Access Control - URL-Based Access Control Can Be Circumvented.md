---
title: "[PortSwigger] Access Control - URL-Based Access Control Can Be Circumvented"
date: 2026-12-13
tags:
  - writeup
  - portswigger
  - access-control
  - broken-access-control
draft: false
---

> [!summary]
> **Executive Summary:** A front-end system blocks direct external requests to `/admin`, giving the impression the admin panel is protected. The back-end application, however, is built on a framework that honors the `X-Original-URL` header to determine the "real" requested path — a feature meant for internal routing/rewrites, not exposed to untrusted input. By sending any request to a path the front-end allows (e.g. `/`) while setting `X-Original-URL: /admin`, the back-end processes it as a request to `/admin`, completely bypassing the front-end's path-based block. Overall risk: **Critical** (full admin panel access and arbitrary user deletion, with the "access control" layer trivially bypassed).

Lab: PortSwigger Web Security Academy, *URL-based access control can be circumvented* (Practitioner). Goal: access the admin panel and delete `carlos`.

## Reconnaissance & Enumeration

- The lab description explains the setup directly: an unauthenticated `/admin` panel exists, a front-end system blocks external access to that path, but the back-end framework supports the `X-Original-URL` header — a strong hint that the front-end and back-end can be made to disagree about what path is actually being requested.

![[ac10-1-lab-description.png]]

*Lab description: "URL-based access control can be circumvented" — the back-end framework supports `X-Original-URL`; delete `carlos` via the admin panel.*

- Requesting `/admin` directly returns a terse `"Access denied"` JSON response — plain and generic enough to suggest it's a front-end/gateway rejection rather than the real application's own access-control logic.

![[ac10-2-admin-blocked.png]]

*Direct request to `/admin` blocked with a bare `"Access denied"` response (highlighted) — consistent with a front-end system rejecting the path before it reaches the real application.*

- Captured the blocked request in Burp Proxy for use as a base request in Repeater.

![[ac10-3-burp-proxy-admin-request.png]]

*Burp Proxy: the intercepted `GET /admin` request (highlighted), sent to Repeater for manipulation.*

## Exploitation

1. **Test whether the back-end actually processes the `X-Original-URL` header.** Sent `GET /` (a path the front-end allows through) with the header `X-Original-URL: /invalid` added. The response was a `404 "Not Found"` from the real application — not the front-end's `"Access denied"` message — confirming the back-end is routing based on the header's value, not the request line's path.

![[ac10-4-x-original-url-invalid-404.png]]

*Request line changed to `GET /` with `X-Original-Url: /invalid` added (highlighted); the application's own `"Not Found"` response (highlighted) proves the back-end is reading the path from the header.*

2. **Change the header value to `/admin`.** The front-end still sees a harmless `GET /` request and lets it through, but the back-end now renders the actual admin panel — the Users list, including `carlos`'s entry.

![[ac10-5-x-original-url-admin-access.png]]

*`X-Original-Url: /admin` (highlighted) bypasses the front-end block entirely; the response renders the real admin panel with `carlos` listed (highlighted).*

3. **Delete `carlos` using the same technique.** Added `?username=carlos` to the real (front-end-visible) query string and changed `X-Original-URL` to `/admin/delete`. The response is a `302 Found` redirecting to `/admin`, confirming the deletion was processed by the back-end admin-panel logic.

![[ac10-6-delete-carlos-request.png]]

*Request: `GET /?username=carlos` with `X-Original-Url: /admin/delete` (highlighted); response `302 Found` redirecting to `/admin` (highlighted), confirming `carlos` was deleted via the smuggled admin path.*

4. **Confirm the lab is solved.**

![[ac10-7-lab-solved.png]]

*Lab marked `Solved` with the "Congratulations, you solved the lab!" banner (highlighted).*

## Remediation

| Finding | Root cause | Fix |
|---------|------------|-----|
| Front-end path-based block fully bypassed via `X-Original-URL` | Access control is enforced only at the front-end/gateway layer, based on the request line's path, while the back-end framework independently honors a client-controllable header to override which path it actually processes | Enforce access control at the back-end application layer itself, based on the same path it actually serves — never rely solely on an upstream proxy/gateway filtering by request-line path when the back-end can be told to process a different path |
| Client-controllable internal routing header | A header intended for internal use between trusted infrastructure components (e.g. a reverse proxy rewriting paths) is accepted directly from untrusted client requests | Strip or ignore `X-Original-URL` (and similar headers like `X-Rewrite-URL`) at the perimeter unless it originates from a trusted, internal component — never trust routing headers from the public-facing request |
| Security architecture relying on a single enforcement point | The front-end and back-end disagree about "the" URL of a request, and only one of them (the wrong one) enforces the access-control rule | Defense in depth: the admin panel should also independently verify the caller is authenticated/authorized at the application layer, regardless of which path any upstream component believes was requested |

## Lessons Learned

- Any discrepancy between what a front-end/WAF/gateway filters on and what the back-end application actually processes is a bypass opportunity — always test whether path-based blocks are enforced consistently by both layers.
- Headers like `X-Original-URL` and `X-Rewrite-URL` exist for legitimate internal routing use cases, but if a back-end framework accepts them from any client without verifying the request's origin, they become a direct access-control bypass.
- This is conceptually distinct from the earlier IDOR labs in this series ([[5 - Access Control - User ID Controlled by Request Parameter|Lab 5]] through [[9 - Access Control - Insecure Direct Object References|Lab 9]]) — there, a resource identifier was the attacker-controlled value; here, the *path itself* is attacker-controlled via a header the back-end trusts more than its own routing layer.

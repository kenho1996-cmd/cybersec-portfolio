---
title: "[PortSwigger] Access Control - Unprotected Admin Functionality"
date: 2026-12-13
tags:
  - writeup
  - portswigger
  - access-control
  - broken-access-control
draft: false
---

> [!summary]
> **Executive Summary:** The application has a fully-functional admin panel at a predictable, un-guessed-but-discoverable path, with no authentication or authorization check of any kind in front of it. The path itself is only "hidden" by convention — it's explicitly listed in `robots.txt`'s `Disallow` directive, which is meant to stop search engines from indexing it but is plaintext, publicly fetchable, and does nothing to actually restrict access. Visiting the disclosed path directly grants full, unauthenticated admin functionality, including deleting other users' accounts. Overall risk: **Critical** (complete authorization bypass — unauthenticated access to administrative functionality with no additional exploitation steps required beyond visiting a URL).

Lab: PortSwigger Web Security Academy, *Unprotected admin functionality* (Apprentice).

## Reconnaissance & Enumeration

- The lab description states plainly that the lab has an unprotected admin panel, and that solving it requires deleting the user `carlos` — the task is to locate the panel rather than to break any cryptographic or logic control.

![[ac1-1-lab-description.png]]

*Lab description: "Unprotected admin functionality" — solve by deleting the user `carlos` via an admin panel that has no access control in front of it.*

- Requested `/robots.txt` on the lab's own host, a standard first step in any web reconnaissance, since `robots.txt` frequently leaks the existence of administrative or otherwise "security-through-obscurity" paths that the site owner never intended to be guessed, only to be excluded from search-engine indexing. The file's `Disallow: /administrator-panel` line directly discloses the admin panel's location.

![[ac1-2-robots-txt-disclosure.png]]

*`/robots.txt`: the `Disallow: /administrator-panel` directive discloses the exact path to the admin panel — intended to stop search-engine crawling, not to restrict access.*

## Exploitation

1. **Navigate directly to the disclosed path.** Replacing `/robots.txt` in the address bar with `/administrator-panel` loads the admin panel immediately, with no login prompt, no redirect, and no authorization check — confirming the panel is reachable by anyone who knows (or guesses, or reads `robots.txt` for) the URL. The panel lists both existing users, `wiener` and `carlos`, each with a `Delete` action.

![[ac1-3-admin-panel-users.png]]

*`/administrator-panel` loaded directly in the browser (address bar highlighted): the full admin user-management panel, including a `Delete` link next to `carlos` (highlighted), reachable with zero authentication.*

2. **Trigger the lab's solve condition by deleting `carlos`.** Clicking the `Delete` link next to `carlos` removes the account. Since this action required no prior login, no session cookie tied to an admin role, and no CSRF or other confirmation step beyond the single click, the entire exploitation consists of knowing the URL and clicking a link.

3. **Confirm the user was deleted and the lab solved.** The response confirms `User deleted successfully!`, the `Users` list now shows only `wiener`, and the lab is marked `Solved`.

![[ac1-4-lab-solved.png]]

*After deleting `carlos`: `User deleted successfully!`, only `wiener` remains in the `Users` list, and the lab is marked `Solved`.*

## Remediation

| Finding | Root cause | Fix |
|---------|------------|-----|
| Admin panel reachable with no authentication | The application relies entirely on the URL being unguessed/unlisted ("security through obscurity") rather than enforcing any server-side access control on the route | Require authentication for every administrative route, enforced server-side on every request — never rely on a path being merely undocumented or unlinked |
| Admin panel reachable with no authorization (role) check | Even if a session exists, nothing verifies the requesting user actually holds an administrator role before serving the panel or executing its actions | Add an explicit, server-side role/permission check (e.g. `require_role(admin)`) on every admin route and on every state-changing action within it, independent of whatever authentication exists |
| `robots.txt` used as a de facto access-control mechanism | `robots.txt` is a voluntary, publicly-readable convention for search-engine crawlers — it was never designed to restrict human (or malicious automated) access | Never rely on `robots.txt`, obscure paths, or "unlinked" pages to protect sensitive functionality; if a path must not be crawled *and* must not be accessed, enforce the latter with real access control, independent of the former |
| Destructive action (user deletion) reachable via a single unauthenticated `GET`/link click | No confirmation step, CSRF token, or re-authentication is required before a destructive, irreversible action executes | Require a confirmation step and CSRF protection for destructive actions even for legitimately authenticated admins, in addition to the primary authentication/authorization fix above |

## Lessons Learned

- `robots.txt` (and similarly `sitemap.xml`, JavaScript bundle source maps, or comments in client-side code) is one of the first things worth checking during reconnaissance on any target — site owners routinely list "hidden" paths there precisely because they *don't* want them indexed, which is a strong signal those same paths were never actually secured.
- This lab is a clean illustration of the difference between **obscurity** and **access control**: a path that is merely hard to guess, or explicitly asked not to be crawled, provides no security guarantee at all once an attacker (or a search engine that ignores `robots.txt`, or a scanner, or simple recon) finds it.
- The fix is never "make the path harder to find" — it's to add a real, server-side authentication and authorization check that holds regardless of whether the path is publicly known.

---
title: "[PortSwigger] Access Control - Unprotected Admin Functionality with Unpredictable URL"
date: 2026-12-13
tags:
  - writeup
  - portswigger
  - access-control
  - broken-access-control
draft: false
---

> [!summary]
> **Executive Summary:** Like [[1 - Access Control - Unprotected Admin Functionality|Lab 1]], this admin panel has no authentication or authorization check in front of it at all. This time, though, the path is a long, unguessable, randomly-generated string (`/admin-dxo8va`) rather than a predictable one — so brute-forcing or guessing the URL isn't realistic. The location is still disclosed, however: client-side JavaScript shipped to every visitor (`labHeader.js`) builds and injects an admin-panel link whenever an `isAdmin` flag is true, and the hardcoded link target is sitting in that same file regardless of the flag's value — so simply reading the page's own source reveals the "unpredictable" path outright. Overall risk: **Critical** (complete authorization bypass; an unguessable URL provides no real protection once it's shipped to every client in plaintext JavaScript).

Lab: PortSwigger Web Security Academy, *Unprotected admin functionality with unpredictable URL* (Apprentice).

## Reconnaissance & Enumeration

- The lab description is explicit about the twist versus Lab 1: the admin panel's location is "unpredictable" (not a simple, guessable path like `/administrator-panel`), but the location is still "disclosed somewhere in the application" — directing the hunt toward the app's own client-side code rather than toward brute-forcing or wordlists.

![[ac2-1-lab-description.png]]

*Lab description: "Unprotected admin functionality with unpredictable URL" — the admin panel's location is unpredictable, but disclosed somewhere in the application.*

- Reviewed the home/product page's loaded JavaScript using the browser's DevTools Debugger. The lab's own `labHeader.js` source contains the logic responsible for rendering a top-nav "Admin panel" link: it checks a client-side `isAdmin` boolean, and only if true does it construct the link element and append it to the page. Critically, the `href` value the link is built with — `/admin-dxo8va` — is a hardcoded string literal sitting in that same conditional branch, regardless of whether `isAdmin` actually evaluates true for the current (unprivileged) user.

![[ac2-2-devtools-js-disclosure.png]]

*DevTools Debugger, `labHeader.js`: the admin-panel link is only rendered client-side when `isAdmin` is true, but its target URL — `adminPanelTag.setAttribute('href', '/admin-dxo8va')` — is a plaintext hardcoded string in the same script, readable by any visitor regardless of their actual role.*

## Exploitation

1. **Read the disclosed path directly out of the client-side script**, rather than needing to ever see the admin link actually rendered in the UI (the conditional never evaluates true for a non-admin session in the first place) — `/admin-dxo8va`.

2. **Navigate directly to the disclosed path.** Even though the path is long and effectively unguessable by brute force, it requires no further discovery once read out of `labHeader.js`. Loading `/admin-dxo8va` directly grants full admin panel access with no login prompt, exactly as in Lab 1 — confirming that an unpredictable URL alone, with no actual access control behind it, is not a security boundary.

![[ac2-3-admin-panel-users.png]]

*`/admin-dxo8va` loaded directly in the browser (address bar highlighted): the admin user-management panel, including a `Delete` link next to `carlos` (highlighted) — reachable by URL alone, with no authentication, exactly as the disclosed source predicted.*

3. **Delete `carlos` and confirm the lab is solved.** As in Lab 1, the destructive action requires nothing beyond a single click on the disclosed, unauthenticated panel.

![[ac2-4-lab-solved.png]]

*After deleting `carlos`: `User deleted successfully!`, only `wiener` remains in the `Users` list, and the lab is marked `Solved`.*

## Remediation

| Finding | Root cause | Fix |
|---------|------------|-----|
| Admin panel reachable with no authentication or authorization check | As in Lab 1, the route itself performs no server-side check of who is requesting it | Require authentication and an explicit server-side admin-role check on every request to the route — independent of how hard the URL is to guess |
| "Unpredictable" URL used as the sole protection mechanism | The development team apparently believed a long, random-looking path was itself sufficient access control | A hard-to-guess URL is still just obscurity, not access control — it fails the moment the URL leaks via *any* channel (client-side JS, logs, Referer headers, browser history, a shared link) |
| Admin-panel URL hardcoded into a publicly-served JavaScript file | The link-construction logic lives in `labHeader.js`, downloaded and parseable by every visitor regardless of their `isAdmin` status, which is itself evaluated client-side | Never ship sensitive paths, feature flags' real targets, or anything access-sensitive inside client-side code that is sent to all users — any such value must be assumed fully readable by an attacker |
| Client-side `isAdmin` flag with no corresponding server-side enforcement | `isAdmin` only controls whether a *link* is rendered in the UI, not whether the underlying route grants access — the real security decision is made (or rather, not made) entirely server-side at the route itself | Never make an authorization decision — even one as "soft" as whether to show a link — client-side only; it is both bypassable (just visit the hidden link) and, as here, a direct information-disclosure vector for whatever it was meant to hide |

## Lessons Learned

- This lab sharpens the lesson from [[1 - Access Control - Unprotected Admin Functionality|Lab 1]]: it's not enough for a path to be *merely hard to guess* — if it's disclosed anywhere at all (here, baked into a JavaScript file everyone downloads), the difficulty of guessing it is irrelevant. "Unpredictable" and "undiscoverable" are not the same property.
- Client-side JavaScript sent to the browser is never a secret — anything in it (hardcoded URLs, API endpoints, feature-flag logic, comments) should be treated as fully public, because the browser's DevTools (or just "View Source") make it trivially readable by anyone.
- A conditional that only *renders a link* based on a client-side flag (`isAdmin`) is cosmetic, not a security control — the real check has to happen on the server, on every request to the sensitive route itself, not just on whether a link to it appears in the UI.
- Related notes: [[1 - Access Control - Unprotected Admin Functionality|Access Control - Unprotected Admin Functionality]].

---
title: "[PortSwigger] Access Control - User ID Controlled by Request Parameter"
date: 2026-12-13
tags:
  - writeup
  - portswigger
  - access-control
  - idor
draft: false
---

> [!summary]
> **Executive Summary:** The account page identifies *whose* data to display using an `id` query parameter taken directly from the URL (`/my-account?id=wiener`), with no server-side check that the requested `id` matches the currently-authenticated user. Simply editing the parameter to another username (`id=carlos`) returns that other user's full account page — including their API key — with no further exploitation needed. This is a textbook **Insecure Direct Object Reference (IDOR)**: a direct object identifier is exposed to, and trusted from, the client, enabling horizontal privilege escalation between any two authenticated users. Overall risk: **Critical** (any authenticated user can read any other user's sensitive account data by editing one URL parameter).

Lab: PortSwigger Web Security Academy, *User ID controlled by request parameter* (Apprentice). Provided credentials: `wiener:peter`.

## Reconnaissance & Enumeration

- The lab description names the vulnerability class directly: a horizontal privilege escalation vulnerability on the user account page, solved by retrieving and submitting the API key belonging to a different user, `carlos`.

![[ac5-1-lab-description.png]]

*Lab description: "User ID controlled by request parameter" — solve by retrieving the API key for `carlos` and submitting it, logging in first as `wiener:peter`.*

- Logged in as `wiener` and observed the account page's own URL: `/my-account?id=wiener`. The `id` parameter visibly carries the logged-in user's own username, and the page displays `wiener`'s own API key in plaintext.

![[ac5-2-own-account-apikey.png]]

*`/my-account?id=wiener` (address bar highlighted): the account page for `wiener`, showing their own API key (highlighted) — the `id` parameter in the URL matches the logged-in user.*

## Exploitation

1. **Edit the `id` parameter directly in the browser's address bar**, replacing `wiener` with the target username, `carlos` — no proxy tooling or request interception needed, since the parameter is plainly editable in the URL itself.

![[ac5-3-id-parameter-edited.png]]

*Address bar edited to `/my-account?id=carlos` (highlighted), about to be submitted — testing whether the server enforces that the requested `id` matches the authenticated session.*

2. **Load the edited URL and confirm the IDOR.** The page returns `carlos`'s account page in full — username and API key — despite the request still being authenticated as `wiener`. The server clearly uses the `id` parameter alone to decide whose data to return, with no check that it matches the session's actual owner.

![[ac5-4-carlos-account-apikey.png]]

*`/my-account?id=carlos` loaded while still authenticated as `wiener` (address bar highlighted): `carlos`'s own account page, including their API key (highlighted) — a different user's sensitive data, disclosed via a simple parameter edit.*

3. **Submit the retrieved API key as the lab's solution**, via the `Submit solution` dialog.

![[ac5-5-submit-solution-dialog.png]]

*"Submit solution" dialog: `carlos`'s API key (highlighted) entered as the answer.*

4. **Confirm the lab is solved.**

![[ac5-6-lab-solved.png]]

*Lab marked `Solved` with the "Congratulations, you solved the lab!" banner (both highlighted) — `carlos`'s API key retrieved purely by editing the `id` parameter.*

## Remediation

| Finding | Root cause | Fix |
|---------|------------|-----|
| Horizontal privilege escalation / IDOR via the `id` query parameter | The account endpoint trusts a client-supplied identifier (`id`) to decide whose record to return, with no check that it matches the currently-authenticated user | Never derive "whose data to show" from a client-controlled parameter — determine the subject of the request from the authenticated session itself (e.g. the server-side session's own user ID), ignoring any `id` the client supplies for this purpose |
| Sensitive data (API key) returned in a plain, predictable, user-keyed endpoint | No per-request authorization check verifies that the requester is entitled to view the specific resource (`carlos`'s account) being requested | Add an explicit authorization check on every request for a user-specific resource: confirm the authenticated user either *is* the resource owner, or holds a role explicitly permitted to view other users' data |
| API keys (long-lived credentials) displayed in plaintext on a page reachable by this flaw | Combining a sensitive, reusable secret with an IDOR-vulnerable endpoint maximises the impact of the flaw — this isn't just a privacy leak, it's credential theft | Avoid ever redisplaying a long-lived secret like an API key after initial issuance; if it must be shown, ensure the endpoint showing it has layered, resource-specific authorization, not just authentication |

## Lessons Learned

- This lab is the clearest, simplest IDOR in this series: no cookie tampering ([[3 - Access Control - User Role Controlled by Request Parameter|Lab 3]]), no hidden JSON field ([[4 - Access Control - User Role Can Be Modified in User Profile|Lab 4]]) — just a URL parameter that was always visible, editable by hand, with zero additional tooling required.
- IDOR vulnerabilities are found by asking one question of every endpoint that accepts an identifier: *"does the server verify I'm allowed to access the specific object this ID refers to, or does it just trust that I supplied a valid-looking ID?"* Any endpoint keyed by a user-controllable ID (username, account number, order ID, document ID) is a candidate until proven otherwise.
- The fact that `carlos`'s data was reachable via nothing more than a GET request with a guessable, enumerable identifier (a username) makes this a textbook demonstration of why object references should never double as access-control boundaries.
- Related notes: [[3 - Access Control - User Role Controlled by Request Parameter|Access Control - User Role Controlled by Request Parameter]], [[4 - Access Control - User Role Can Be Modified in User Profile|Access Control - User Role Can Be Modified in User Profile]].

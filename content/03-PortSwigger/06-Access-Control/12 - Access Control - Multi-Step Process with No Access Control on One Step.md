---
title: "[PortSwigger] Access Control - Multi-Step Process with No Access Control on One Step"
date: 2026-12-13
tags:
  - writeup
  - portswigger
  - access-control
  - broken-access-control
draft: false
---

> [!summary]
> **Executive Summary:** Promoting a user to administrator is implemented as a two-step process: an initial request that presumably checks the caller is already an admin, followed by a separate confirmation request (`confirmed=true`) that actually performs the role change. The access-control check is only enforced on the *first* step — the confirmation step carries no authorization check of its own. By capturing the admin's confirmation request and replaying it with a low-privilege user's own session cookie (and that user's own username substituted in), the role change succeeds entirely outside of any admin context. Overall risk: **Critical** (full self-promotion to administrator from an ordinary low-privilege account).

Lab: PortSwigger Web Security Academy, *Multi-step process with no access control on one step* (Practitioner). Admin credentials provided for familiarization: `administrator:admin`. Goal: log in as `wiener:peter` and promote that account to administrator.

## Reconnaissance & Enumeration

- The lab description states the flaw plainly: the admin panel's role-change process has multiple steps, and access control is missing on (at least) one of them.

![[ac12-1-lab-description.png]]

*Lab description: "Multi-step process with no access control on one step" — log in as `wiener:peter` and promote that account to administrator.*

- Logged in as `administrator` and opened the admin panel, selecting `carlos (NORMAL)` as the target of a normal promotion.

![[ac12-2-admin-panel-carlos-normal.png]]

*Admin panel: `carlos` selected as `NORMAL` (highlighted), about to be promoted via the legitimate `Upgrade user` flow.*

- Clicked `Upgrade user` and confirmed `carlos` is now listed as `(ADMIN)` — the normal, fully-authorized promotion flow working as intended.

![[ac12-3-carlos-promoted-admin.png]]

*Admin panel confirms `carlos (ADMIN)` (highlighted) after the legitimate two-step promotion performed as `administrator`.*

- While performing that promotion, captured the second request of the flow — the confirmation step (`POST /admin-roles` with `confirmed=true`) — in Burp Repeater, to reuse as a template.
- Separately, logged in as the low-privilege account `wiener` in a private browser window and captured that session's own cookie value via a simple account-page request in Burp Repeater.

![[ac12-4-wiener-session-cookie.png]]

*`GET /my-account?id=wiener` captured in Repeater, with `wiener`'s own session cookie (highlighted) — this cookie is what gets substituted into the confirmation request.*

## Exploitation

1. **Take the captured confirmation-step request** (`POST /admin-roles`, body `action=upgrade&confirmed=true&username=carlos`, sent while authenticated as `administrator`), **replace the session cookie with `wiener`'s own session cookie**, and **change the `username` parameter from `carlos` to `wiener`**.
2. **Resend the request.** Because the confirmation step performs no authorization check of its own — it simply trusts that reaching this step implies the caller was already verified as an admin during step one — the server processes the role change unconditionally. The response is `302 Found`, redirecting to `/admin`, confirming the promotion succeeded using only `wiener`'s own unprivileged session.

![[ac12-5-confirm-step-self-promote.png]]

*The confirmation request (`POST /admin-roles`, `action=upgrade&confirmed=true&username=wiener`) replayed with `wiener`'s own session cookie substituted in (both highlighted) — the missing access control on this step lets the role change go through regardless of the caller's actual privileges.*

3. **Confirm the lab is solved** — logged in as `wiener`, now with an `Admin panel` link visible.

![[ac12-6-lab-solved.png]]

*Lab marked `Solved` with the "Congratulations, you solved the lab!" banner; logged in as `wiener` (all highlighted), who now has admin-panel access.*

## Remediation

| Finding | Root cause | Fix |
|---------|------------|-----|
| Privilege escalation via an unprotected confirmation step | A multi-step workflow enforces its authorization check only on the first request; the server has no mechanism tying the later confirmation step back to a verified admin session from step one | Re-validate authorization on *every* step of a multi-step process — never assume that reaching a later step implies an earlier check already passed, since each HTTP request is independently replayable with different credentials |
| Confirmation step trusts client-supplied `confirmed=true` and `username` with no session binding | The server has no server-side state linking "who initiated this change" to "who is confirming it" — the confirmation step accepts any session and any target username | Maintain server-side state for in-progress multi-step operations (e.g. a one-time token tied to the admin's session and the specific target user) rather than relying on the client to carry all the necessary parameters across steps |
| Workflow design assumed sequential, trusted execution | The two-step design appears intended as a confirmation UX pattern, not a security boundary, but it ended up functioning as the only access-control gate for the entire operation | Treat every request that performs a privileged action as independently security-critical, regardless of whether it's conceptually "step 1" or "step 2" of a larger flow |

## Lessons Learned

- Multi-step/confirmation workflows are a common place for access-control checks to be implemented inconsistently — always test *each* request in a multi-step flow independently, not just the first one encountered.
- A confirmation step existing purely as a UX safeguard (e.g. "are you sure?") is not a substitute for an authorization check; if the underlying action is privileged, every request that can trigger it must independently verify the caller's privileges.
- This is conceptually related to [[11 - Access Control - Method-Based Access Control Can Be Circumvented|Lab 11]] (a check applied to only one code path lets another path through) but the discrepancy here is *which step of a sequence* the check applies to, rather than *which HTTP method*.

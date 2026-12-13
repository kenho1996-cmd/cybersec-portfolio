---
title: "[PortSwigger] Access Control - User ID Controlled by Request Parameter, with Unpredictable User IDs"
date: 2026-12-13
tags:
  - writeup
  - portswigger
  - access-control
  - idor
draft: false
---

> [!summary]
> **Executive Summary:** Like [[5 - Access Control - User ID Controlled by Request Parameter|Lab 5]], the account page identifies whose data to return using a client-supplied `id` parameter with no ownership check — but this time `id` is a GUID rather than a plain username, making it unguessable by brute force. That protection is cosmetic, though: the application discloses other users' GUIDs elsewhere — specifically, every blog post's author byline links to `/blogs?userId=<GUID>`, leaking the exact identifier needed to then target that user's account page. Overall risk: **Critical** (the same IDOR as Lab 5; an unguessable identifier is not a security boundary once the application itself hands that identifier out in an unrelated, lower-trust context).

Lab: PortSwigger Web Security Academy, *User ID controlled by request parameter, with unpredictable user IDs* (Apprentice). Provided credentials: `wiener:peter`.

## Reconnaissance & Enumeration

- The lab description confirms the same horizontal privilege escalation vulnerability as Lab 5, but specifies that users are identified with GUIDs this time — directing the approach toward *finding* carlos's GUID somewhere in the application, rather than guessing or enumerating it.

![[ac6-1-lab-description.png]]

*Lab description: "User ID controlled by request parameter, with unpredictable user IDs" — find `carlos`'s GUID, then submit his API key, logging in first as `wiener:peter`.*

- Located one of `carlos`'s blog posts on the site.

![[ac6-2-carlos-blog-post.png]]

*A blog post authored by `carlos` (byline highlighted) — the author name is a link, a likely place to find more identifying information about the author.*

- Hovering/inspecting the `carlos` byline link reveals its target: `/blogs?userId=2b462a10-5fc7-4773-b945-0ff3d11dca65` — disclosing `carlos`'s GUID in a context (browsing blog posts) that has nothing to do with account management or authorization.

![[ac6-3-carlos-guid-disclosed.png]]

*The `carlos` byline link resolves to `/blogs?userId=2b462a10-5fc7-4773-b945-0ff3d11dca65` (highlighted) — the author's GUID, disclosed via a completely unrelated, low-trust feature (blog post bylines).*

- For comparison, confirmed my own account page's URL pattern while logged in as `wiener`: `/my-account?id=<wiener's own GUID>`, with my own API key displayed.

![[ac6-4-own-account-baseline.png]]

*`/my-account?id=b09c81b2-afa...` (address bar highlighted) while authenticated as `wiener`: the account page shows `wiener`'s own API key (highlighted) — confirming the same `id`-keyed account endpoint as Lab 5, just with a GUID instead of a username.*

## Exploitation

1. **Substitute the disclosed GUID into the account page's `id` parameter**, in place of my own GUID, exactly as in Lab 5 — the only extra step here was *finding* the target identifier first, via the blog byline link, since it isn't guessable or enumerable like a username.

![[ac6-5-id-parameter-edited-guid.png]]

*Address bar edited to `/my-account?id=2b462a10-5fc7-4773-b945-0ff3d11dca65` (highlighted) — `carlos`'s disclosed GUID substituted in place of `wiener`'s own — about to be loaded.*

2. **Load the edited URL and confirm the IDOR.** The page returns `carlos`'s account page, including his API key, despite the request still being authenticated as `wiener` — the server again uses the `id` parameter alone, with no check that it matches the session owner, regardless of whether the identifier is predictable or not.

3. **Submit the retrieved API key as the lab's solution.**

![[ac6-6-submit-solution-dialog.png]]

*"Submit solution" dialog: `carlos`'s API key (highlighted), retrieved from his account page after substituting his disclosed GUID into the `id` parameter.*

4. **Confirm the lab is solved.**

![[ac6-7-lab-solved.png]]

*Lab marked `Solved` with the "Congratulations, you solved the lab!" banner (highlighted), confirming `carlos`'s account — username and API key (both highlighted) — was reached purely via his disclosed GUID.*

## Remediation

| Finding | Root cause | Fix |
|---------|------------|-----|
| Horizontal privilege escalation / IDOR via the `id` query parameter, unchanged from Lab 5 | The account endpoint still trusts a client-supplied identifier to decide whose record to return, with no check against the authenticated session — switching from usernames to GUIDs did not address the actual root cause | As in Lab 5: derive "whose data to show" from the authenticated session itself, never from any client-supplied identifier, regardless of how unguessable that identifier is |
| Unguessable identifier treated as equivalent to access control | The development team apparently believed moving from predictable usernames to random GUIDs would close the vulnerability | An identifier being hard to *guess* says nothing about whether it can be *obtained* through some other, legitimate-looking channel — unpredictability is not authorization |
| Other users' GUIDs disclosed through an unrelated feature (blog author bylines) | The blog listing links each author's name to a URL containing their GUID, with no consideration that this identifier is also the key to a separate, sensitive endpoint (the account page) | Avoid reusing the same internal identifier across both a low-trust, publicly-browsable feature (blog bylines) and a sensitive, account-specific one (API key retrieval) — treat identifiers that unlock sensitive data as sensitive themselves, and don't expose them in unrelated UI |

## Lessons Learned

- This lab is the natural follow-up to [[5 - Access Control - User ID Controlled by Request Parameter|Lab 5]]: it demonstrates that switching from a predictable identifier (username) to an unpredictable one (GUID) is **not a fix** for IDOR — it just adds a step (finding the valid identifier) to an otherwise identical exploit. The actual fix is always the missing ownership check, never the identifier's format.
- Any feature that displays *other users'* identifiers — author bylines, "reviewed by," public profile links, anything with a `userId=`/`uid=`/`authorId=` parameter — is worth checking against every other identifier-keyed endpoint in the same application. An ID that looks safely random in one context can still be the exact key needed in another.
- Reusing the same GUID as both a public, browsable reference (blog authorship) and a private, sensitive lookup key (account/API key retrieval) is itself a design smell, independent of whether the access-control check is present or not — different trust levels should use different identifiers, or at minimum the sensitive endpoint should never trust the identifier alone.
- Related notes: [[5 - Access Control - User ID Controlled by Request Parameter|Access Control - User ID Controlled by Request Parameter]], [[3 - Access Control - User Role Controlled by Request Parameter|Access Control - User Role Controlled by Request Parameter]], [[4 - Access Control - User Role Can Be Modified in User Profile|Access Control - User Role Can Be Modified in User Profile]].

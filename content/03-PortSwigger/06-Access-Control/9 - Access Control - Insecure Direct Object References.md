---
title: "[PortSwigger] Access Control - Insecure Direct Object References"
date: 2026-12-13
tags:
  - writeup
  - portswigger
  - access-control
  - idor
draft: false
---

> [!summary]
> **Executive Summary:** A different flavor of IDOR from the rest of this series — rather than the account page itself, this lab's *live chat transcripts* are stored directly on the server's filesystem and retrieved via predictable, sequentially-numbered static URLs (`/download-transcript/<n>.txt`). Downloading my own transcript and simply decrementing the filename to an earlier number discloses a different user's chat history — one in which that user was socially engineered into revealing their own account password in plain text. That password can then be used to log directly into their account. Overall risk: **Critical** (direct account takeover via predictable file references, with no access-control check on the resource at all).

Lab: PortSwigger Web Security Academy, *Insecure direct object references* (Apprentice). Goal: find `carlos`'s password and log into his account.

## Reconnaissance & Enumeration

- The lab description confirms chat logs are stored directly on the filesystem and retrieved via static URLs — a strong hint that the filename itself is the only thing standing between any user and anyone else's transcript.

![[ac9-1-lab-description.png]]

*Lab description: "Insecure direct object references" — chat transcripts are stored on the filesystem and served via static URLs; find `carlos`'s password and log into his account.*

- Used the *Live chat* feature, sent a message, and selected *View transcript* — the browser downloaded my own transcript as `2.txt`.

![[ac9-2-own-transcript-downloaded.png]]

*My own chat transcript downloaded as `2.txt` (highlighted) — an incrementing numeric filename, with no accompanying token or ownership check in the URL.*

## Exploitation

1. **Edit the transcript URL, decrementing the filename from `2.txt` to `1.txt`.** Since the filenames are just a sequential counter with no per-user authorization check, any transcript number should be retrievable by any user.

![[ac9-3-filename-edited-to-1txt.png]]

*Address bar edited from `/download-transcript/2.txt` to `/download-transcript/1.txt` (highlighted) — about to request a transcript that isn't mine.*

2. **Load the edited URL and read the disclosed transcript.** `1.txt` belongs to a different user, who was being socially engineered by a chat partner ("Hal Pline") impersonating a password-reset/confirmation flow — the victim, trying to be helpful, typed their actual account password directly into the chat to "confirm" it, and it is now preserved verbatim in the stored transcript.

![[ac9-4-transcript-password-leak.png]]

*Transcript `1.txt`: the victim's own message discloses their account password in plain text (highlighted), having been social-engineered into believing they were confirming it, not leaking it.*

3. **Log in as `carlos` using the disclosed password.**

![[ac9-5-login-as-carlos.png]]

*Login form with `carlos` (highlighted) as the username and the password recovered from the leaked transcript (highlighted).*

4. **Confirm the lab is solved.**

![[ac9-6-lab-solved.png]]

*Lab marked `Solved` with the "Congratulations, you solved the lab!" banner, now logged in as `carlos` (all highlighted).*

## Remediation

| Finding | Root cause | Fix |
|---------|------------|-----|
| Any user's chat transcript readable via a predictable, sequential filename | The server stores transcripts as flat files named by an incrementing counter, with no check that the requesting user is the transcript's owner | Require the authenticated session to own the requested transcript before serving it; use random, unguessable identifiers (and still enforce the ownership check) rather than relying on obscurity alone |
| Full account takeover once a transcript is disclosed | A support/chat feature became a password-disclosure vector purely as a side effect of users pasting sensitive data into it, with no safeguard against that data later being read by someone else | Never persist raw chat text indefinitely with weak access control; treat chat transcripts as potentially containing sensitive user input and protect them at least as strongly as the account data they can lead to |
| Underlying social-engineering vector | A chat partner impersonated a legitimate password-confirmation step to get the victim to type their password in plain text | This is a user-education/process issue rather than a pure code fix: never ask (or train support staff to accept) a user's password over any channel; the application could also warn users against entering credentials into the live-chat widget |

## Lessons Learned

- "Insecure direct object reference" doesn't require a complex account page — any resource addressed by a predictable identifier (a filename, a numeric ID, a ticket number) with no ownership check is exploitable the same way as the `id`-parameter labs earlier in this series ([[5 - Access Control - User ID Controlled by Request Parameter|Lab 5]] through [[8 - Access Control - User ID Controlled by Request Parameter with Password Disclosure|Lab 8]]).
- Sequential or predictable filenames for user-generated content (transcripts, uploaded documents, exported reports) are an IDOR vector in their own right, independent of any application logic bug — the fix is always an ownership check at the point of retrieval, never relying on the identifier being hard to find.
- This lab is also a reminder that access control failures can expose social-engineering fallout that has nothing to do with the vulnerability being tested — the real "secret" here was leaked by a human in an unrelated conversation, and the IDOR only made that leak reachable by an unauthorized party.

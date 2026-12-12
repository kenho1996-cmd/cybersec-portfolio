---
title: "[PortSwigger] Blind SQL Injection — Conditional Responses"
date: 2026-12-12
tags:
  - writeup
  - portswigger
  - sqli
  - blind-sqli
  - credential-exposure
draft: false
---

> [!summary]
> **Executive Summary:** This lab's query result is never shown back to the user, so a conventional UNION attack can't read anything directly. Instead, I injected a boolean condition into the `TrackingId` cookie and used the presence or absence of a "Welcome back" message as a true/false oracle, confirmed the `users` table and an `administrator` row existed, determined the password length, and then extracted the password one character at a time via `SUBSTRING`/boolean tests. I later switched from testing one character position at a time (Burp Intruder's Sniper attack) to testing all 20 positions against all 36 possible characters in a single run (Burp Intruder's Cluster Bomb attack), recovering the full password in one pass instead of twenty. Overall risk: **Critical** (full blind read access to the `users` table, no visible query output required).

Lab: PortSwigger Web Security Academy, *Blind SQL injection with conditional responses* (Apprentice). The lab instance address, session cookies, CSRF tokens and irrelevant request headers are redacted from the screenshots; where the `TrackingId` cookie's random per-instance prefix sits on the same line as the SQL payload, only the random prefix is blacked out so the payload stays legible. The extracted administrator password is the lab's own synthetic per-instance test data and is shown because it is the technical evidence this lab is about. I followed PortSwigger's own published solution steps for the boolean-test methodology; the single-position-at-a-time Intruder step is theirs, while the two-position Cluster Bomb attack is my own optimization — which the official solution itself notes as a valid advanced alternative.

## Reconnaissance & Enumeration

- The application sets a `TrackingId` cookie on every request. Unlike the `category` parameter used in the earlier labs, this value is never reflected in the response — there is no visible query output at all.

![[bsqli1-1-lab-description.png]]

*Lab description: "Blind SQL injection with conditional responses" — the goal is to exploit a blind SQL injection vulnerability using boolean conditional responses.*

- I intercepted a baseline request in Burp Proxy to see the exact shape of the `TrackingId` cookie before touching it.

![[bsqli1-2-burp-intercept-baseline.png]]

*Burp Proxy: intercepted baseline request showing the `TrackingId` cookie (host, cookie prefix, Referer and target redacted).*

## Exploitation

1. **Confirm the injection point with a boolean true/false test.** With the original cookie treated as `TrackingId=xyz`, I appended a condition that is always true:

```http
Cookie: TrackingId=xyz' AND '1'='1
```

The response rendered the `Welcome back!` navigation text, confirming the condition was evaluated server-side and that true conditions change the response.

![[bsqli1-3-boolean-true-test.png]]

*`TrackingId=xyz' AND '1'='1`: the `Welcome back!` link appears in the response, confirming the injection point responds to a true condition (host, cookie prefix and target redacted).*

Sending the equivalent false condition (`'1'='2`) removed `Welcome back!` from the response, confirming the oracle: **true condition → `Welcome back!` present; false condition → absent.**

2. **Confirm the `users` table and the `administrator` row exist**, using the same true/false oracle against subquery existence checks:

```sql
' AND (SELECT 'a' FROM users LIMIT 1)='a
' AND (SELECT 'a' FROM users WHERE username='administrator')='a
```

Both returned `Welcome back!`, confirming the table and the row are present and reachable.

3. **Determine the password length** by stepping a `LENGTH()` boolean condition upward until it flipped from true to false:

```sql
' AND (SELECT 'a' FROM users WHERE username='administrator' AND LENGTH(password)>20)='a
```

![[bsqli1-4-password-length-test.png]]

*`LENGTH(password)>20` test: no `Welcome back!` in the rendered response, and the response is 11,537 bytes — the same length as a false result — confirming the password is exactly 20 characters long (host, cookie prefix and target redacted).*

4. **Extract the password one character at a time with Burp Intruder, one position at a time (the official solution's approach).** I sent the request to Intruder, marked the character position with a payload marker, and used a boolean `SUBSTRING` test:

```sql
' AND (SELECT SUBSTRING(password,1,1) FROM users WHERE username='administrator')='§a§
```

![[bsqli1-5-intruder-sniper-setup.png]]

*Intruder Sniper attack configured with a simple list payload (`a`–`z`, `0`–`9`) against the single marked character position (host, cookie prefix, target and session value redacted).*

Running this attack and filtering for `Welcome back!` (visible via the `Length` column jumping to `11598` for the one correct guess, versus `11537` for every wrong one) revealed the correct character at position 1.

![[bsqli1-6-sniper-attack-result.png]]

*Sniper attack results for position 1: the single row at `Length: 11598` is the correct character — every other row is 11537 (host, cookie prefix, target and session value redacted).*

Repeating this — editing the offset in `SUBSTRING(password,N,1)` from 1 to 20 and re-running the attack each time — would fully recover the password in 20 separate attacks.

5. **Recover all 20 characters in a single attack using Cluster Bomb (my own optimization).** Running 20 separate Sniper attacks felt needlessly slow for a fixed, known length. Burp Intruder's **Cluster Bomb** attack type tests every combination of two or more independent payload positions, so instead of hand-editing the offset between runs, I marked **both** the offset and the character as payload positions in one request:

```sql
' AND (SELECT SUBSTRING(password,§1§,1) FROM users WHERE username='administrator')='§a§
```

![[bsqli1-7-cluster-bomb-setup.png]]

*Cluster Bomb attack with two payload positions: position 1 cycles the offset `1`–`20`, position 2 cycles the character set `a`–`z`, `0`–`9` (host, cookie prefix and target redacted).*

This produces 20 × 36 = 720 requests — every (offset, character) combination — in a single attack, instead of 20 attacks of 36 requests each.

![[bsqli1-8-cluster-bomb-in-progress.png]]

*Cluster Bomb attack running: request 12 (offset 12, character `a`) returned `Length: 11598` — the correct character for that position (host, cookie prefix, target and session value redacted).*

6. **Read off the password from the 20 correct rows.** After the attack completed, I filtered the results for the rows where `Length` was `11598` (the "true" signal) rather than the common `11537` baseline — one row per offset, 1 through 20 — and read the `Payload 2` column for the character at each position.

![[bsqli1-9-cluster-bomb-final-results.png]]

*Final Cluster Bomb results filtered to the 20 confirmed-correct `(offset, character)` pairs — one row per password position, each at `Length: 11598`.*

Reading the 20 rows in offset order gave the full password: `6ky3ujpx2fha0o2yf5lb`.

7. **Log in as administrator** with the recovered password.

![[bsqli1-10-login-attempt.png]]

*Login form: username `administrator`, password field filled with the 20-character recovered password (masked).*

8. **Result.** The login succeeded and the lab registered as solved.

## Remediation

| Finding | Root cause | Fix |
|---------|------------|-----|
| Blind SQL injection via the `TrackingId` cookie | User-controlled cookie value concatenated into the SQL string | Use parameterised queries / prepared statements; never build SQL by string concatenation, including for values taken from cookies |
| Full `users` table readable with no visible query output | Boolean conditions in the injected query detectably changed the application's response | Validate and type-check all input server-side regardless of whether it is reflected in the response; blind injection is still full injection |
| Password recoverable character-by-character via `SUBSTRING` | No bounds on what a single injected query can evaluate | Apply least privilege to the database account used for this query — it should not be able to read arbitrary columns from `users` at all |
| 720-request automated attack went undetected | No rate limiting or anomaly detection on the tracking cookie | Rate-limit and alert on abnormal request volume or repeated near-identical requests from a single client/session |
| Password directly usable to log in once extracted | Weak or unsalted password hashing / plaintext-equivalent storage | Use a slow, salted hashing algorithm (bcrypt, scrypt, Argon2); enforce multi-factor authentication for administrative accounts |

## Lessons Learned

- A query doesn't need to reflect its results to be exploitable — any detectable difference in the application's behavior (a string appearing or not, a status code, a response length, a timing delay) can serve as a true/false oracle for blind SQL injection.
- Response **length** was a more reliable signal than visually scanning for the `Welcome back!` text in a dense results table — a lesson carried over from reading dense screenshots carefully in [[4 - SQL Injection - UNION Attack Retrieving Multiple Values in a Single Column|SQL Injection - UNION Attack Retrieving Multiple Values in a Single Column]].
- Extracting data one character and one position at a time with Burp Intruder's Sniper attack works but scales linearly with password length — one attack per character position. Marking **both** the character and the position as independent payload positions and using **Cluster Bomb** collapses that into a single attack, at the cost of testing every combination (length × charset requests instead of length separate attacks of charset requests each). This is a direct trade of request volume for wall-clock time and manual re-configuration between runs.
- This is the first lab in this series with no visible query output at all — a genuinely blind variant, distinct from the UNION-based labs ([[1 - SQL Injection - UNION Attack Determining Columns|SQL Injection - UNION Attack Determining Columns]] through [[4 - SQL Injection - UNION Attack Retrieving Multiple Values in a Single Column|SQL Injection - UNION Attack Retrieving Multiple Values in a Single Column]]) where the database's response was rendered directly into the page.
- Related notes: [[1 - SQL Injection - WHERE Clause Hidden Data|SQL Injection - WHERE Clause Hidden Data]], [[2 - SQL Injection - Login Bypass|SQL Injection - Login Bypass]].

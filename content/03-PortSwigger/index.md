---
title: "PortSwigger"
tags:
  - index
draft: false
---

PortSwigger Web Security Academy lab write-ups. Each includes my own screenshots (unredacted, since these are disposable per-instance lab environments, with key evidence highlighted) and a remediation section.

## SQL Injection

### Basic SQL Injection

- Lab 1: [[1 - SQL Injection - WHERE Clause Hidden Data|SQL Injection - WHERE Clause Hidden Data]] — SQL injection in a category filter exposing hidden products
- Lab 2: [[2 - SQL Injection - Login Bypass|SQL Injection - Login Bypass]] — SQL injection in a login form bypassing authentication as the administrator

### UNION Attacks

- Lab 1: [[1 - SQL Injection - UNION Attack Determining Columns|SQL Injection - UNION Attack Determining Columns]] — determining the column count of a query as the first step of a UNION attack
- Lab 2: [[2 - SQL Injection - UNION Attack Finding a Text Column|SQL Injection - UNION Attack Finding a Text Column]] — identifying which column accepts text, needed before extracting data with a UNION attack
- Lab 3: [[3 - SQL Injection - UNION Attack Retrieving Data from Other Tables|SQL Injection - UNION Attack Retrieving Data from Other Tables]] — using a UNION attack to read the `users` table and logging in with the extracted administrator credentials
- Lab 4: [[4 - SQL Injection - UNION Attack Retrieving Multiple Values in a Single Column|SQL Injection - UNION Attack Retrieving Multiple Values in a Single Column]] — concatenating username and password into one text column to work around a single-text-column limitation

### Blind SQL Injection

- Lab 1: [[1 - SQL Injection - Blind, Conditional Responses|SQL Injection - Blind, Conditional Responses]] — extracting the administrator password character-by-character using a true/false response oracle, with no visible query output
- Lab 2: [[2 - SQL Injection - Blind, Conditional Errors|SQL Injection - Blind, Conditional Errors]] — using a forced database error (HTTP 500 vs 200) as the true/false oracle instead of a content difference

### XML Encoding

- Lab 1: [[1 - SQL Injection - Filter Bypass via XML Encoding|SQL Injection - Filter Bypass via XML Encoding]] — bypassing a keyword-based WAF by encoding the SQL injection payload as XML character entities

## Cross-Site Scripting (XSS)

- Lab 1: [[1 - Cross-Site Scripting - Reflected XSS into HTML Context|Cross-Site Scripting - Reflected XSS into HTML Context]] — reflected XSS in a blog search function with no output encoding, confirmed via a `<script>alert(1)</script>` payload
- Lab 2: [[2 - Cross-Site Scripting - Stored XSS into HTML Context|Cross-Site Scripting - Stored XSS into HTML Context]] — stored XSS in a blog comment field with no output encoding, persisting a `<script>alert(1)</script>` payload that fires for every future visitor
- Lab 3: [[3 - Cross-Site Scripting - DOM XSS in document.write Sink|Cross-Site Scripting - DOM XSS in document.write Sink]] — DOM-based XSS via `location.search` → `document.write`, breaking out of an HTML attribute context with `"><svg onload=alert(1)>`
- Lab 4: [[4 - Cross-Site Scripting - DOM XSS in innerHTML Sink|Cross-Site Scripting - DOM XSS in innerHTML Sink]] — DOM-based XSS via `location.search` → `innerHTML`, using `<img src=1 onerror=alert(1)>` since `innerHTML` won't execute an inserted `<script>` tag
- Lab 5: [[5 - Cross-Site Scripting - DOM XSS in jQuery Anchor href Attribute Sink|Cross-Site Scripting - DOM XSS in jQuery Anchor href Attribute Sink]] — DOM-based XSS via `location.search` → a jQuery-set anchor `href`, using a `javascript:alert(document.cookie)` URL instead of HTML/script injection
- Lab 6: [[6 - Cross-Site Scripting - DOM XSS in jQuery Selector Sink via hashchange Event|Cross-Site Scripting - DOM XSS in jQuery Selector Sink via hashchange Event]] — DOM-based XSS via `location.hash` → jQuery's `$()` selector, delivered through the exploit server using a self-triggering iframe to fire a `hashchange` event after page load
- Lab 7: [[7 - Cross-Site Scripting - Reflected XSS into Attribute with Angle Brackets HTML-encoded|Cross-Site Scripting - Reflected XSS into Attribute with Angle Brackets HTML-encoded]] — bypassing angle-bracket encoding by breaking out of an existing attribute instead of opening a new tag, with `"onmouseover="alert(1)`
- Lab 8: [[8 - Cross-Site Scripting - Stored XSS into Anchor href Attribute with Double Quotes HTML-encoded|Cross-Site Scripting - Stored XSS into Anchor href Attribute with Double Quotes HTML-encoded]] — stored XSS via a `javascript:alert(1)` "Website" field value used directly as a comment author link's `href`, making quote-encoding irrelevant
- Lab 9: [[9 - Cross-Site Scripting - Reflected XSS into a JavaScript String with Angle Brackets HTML-encoded|Cross-Site Scripting - Reflected XSS into a JavaScript String with Angle Brackets HTML-encoded]] — breaking out of a JavaScript string literal with `'-alert(1)-'`, making angle-bracket encoding irrelevant since no HTML tag needs to be opened

## Access Control

- Lab 1: [[1 - Access Control - Unprotected Admin Functionality|Access Control - Unprotected Admin Functionality]] — an admin panel with no authentication or authorization check, its path disclosed via `robots.txt`'s `Disallow` directive
- Lab 2: [[2 - Access Control - Unprotected Admin Functionality with Unpredictable URL|Access Control - Unprotected Admin Functionality with Unpredictable URL]] — an unguessable admin-panel URL hardcoded in plaintext client-side JavaScript, disclosed by simply reading the page's own source
- Lab 3: [[3 - Access Control - User Role Controlled by Request Parameter|Access Control - User Role Controlled by Request Parameter]] — privilege escalation to administrator by editing a forgeable, client-supplied `Admin=false` cookie to `Admin=true`
- Lab 4: [[4 - Access Control - User Role Can Be Modified in User Profile|Access Control - User Role Can Be Modified in User Profile]] — mass-assignment privilege escalation by adding an undisclosed-but-discovered `"roleid":2` field to an unrelated email-update request
- Lab 5: [[5 - Access Control - User ID Controlled by Request Parameter|Access Control - User ID Controlled by Request Parameter]] — classic IDOR: reading another user's API key by editing the `id` query parameter on the account page
- Lab 6: [[6 - Access Control - User ID Controlled by Request Parameter with Unpredictable User IDs|Access Control - User ID Controlled by Request Parameter, with Unpredictable User IDs]] — same IDOR as Lab 5, but with GUIDs instead of usernames; the target's GUID is disclosed via an unrelated blog-post author link
- Lab 7: [[7 - Access Control - User ID Controlled by Request Parameter with Data Leakage in Redirect|Access Control - User ID Controlled by Request Parameter with Data Leakage in Redirect]] — same IDOR as Lab 5, "fixed" with a redirect that still leaks the target's API key in the response body
- Lab 8: [[8 - Access Control - User ID Controlled by Request Parameter with Password Disclosure|Access Control - User ID Controlled by Request Parameter with Password Disclosure]] — same IDOR, but the account page discloses the administrator's actual password in a masked-but-prefilled input, leading to full admin takeover
- Lab 9: [[9 - Access Control - Insecure Direct Object References|Access Control - Insecure Direct Object References]] — live chat transcripts served via sequential static filenames with no ownership check; an earlier transcript discloses another user's password
- Lab 10: [[10 - Access Control - URL-Based Access Control Can Be Circumvented|Access Control - URL-Based Access Control Can Be Circumvented]] — a front-end block on `/admin` is bypassed by setting the `X-Original-URL` header, which the back-end trusts for routing
- Lab 11: [[11 - Access Control - Method-Based Access Control Can Be Circumvented|Access Control - Method-Based Access Control Can Be Circumvented]] — the admin-promotion endpoint's role check only applies to `POST`; resubmitting as `GET` self-promotes a low-privilege user to administrator
- Lab 12: [[12 - Access Control - Multi-Step Process with No Access Control on One Step|Access Control - Multi-Step Process with No Access Control on One Step]] — the role-change flow's confirmation step has no access-control check of its own, letting a low-privilege user replay it with their own session to self-promote
- Lab 13: [[13 - Access Control - Referer-Based Access Control|Access Control - Referer-Based Access Control]] — admin functionality is gated on the client-controlled `Referer` header; replaying a captured admin request with a forged/reused `Referer` and a different session self-promotes a low-privilege user

## Authentication

- Lab 1: [[1 - Authentication - Username Enumeration via Different Responses|Authentication - Username Enumeration via Different Responses]] — a subtle response-length difference between "Invalid username" and "Incorrect password" enables automated username enumeration with Burp Intruder, followed by a status-code-distinguished password brute-force
- Lab 2: [[2 - Authentication - 2FA Simple Bypass|Authentication - 2FA Simple Bypass]] — the 2FA code prompt is just another page, not a server-enforced session stage; navigating directly to the known post-2FA URL bypasses the verification code entirely
- Lab 3: [[3 - Authentication - Password Reset Broken Logic|Authentication - Password Reset Broken Logic]] — the password-reset token is never actually validated server-side; deleting it and swapping the separately-supplied `username` parameter resets any account's password by name alone
- Lab 4: [[4 - Authentication - Username Enumeration via Subtly Different Responses|Authentication - Username Enumeration via Subtly Different Responses]] — a valid username's error response differs from every other response by a single missing trailing period; Burp's Grep - Match feature catches the byte-level discrepancy that is invisible by eye
- Lab 5: [[5 - Authentication - Broken Brute-Force Protection, Multiple Credentials per Request|Authentication - Broken Brute-Force Protection, Multiple Credentials per Request]] — the brute-force lockout counts HTTP requests, not individual credential checks; submitting a JSON array of every candidate password in one request bypasses it entirely
- Lab 6: [[6 - Authentication - 2FA Broken Logic|Authentication - 2FA Broken Logic]] — the 2FA step trusts a client-controlled `verify` cookie to decide whose code is being checked, letting the second factor be redirected to a victim account and brute-forced *(write-up in progress — brute-force attack still running)*
- Lab 7: [[7 - Authentication - Username Enumeration via Response Timing|Authentication - Username Enumeration via Response Timing]] — a valid username's response is measurably slower than an invalid one; combined with an `X-Forwarded-For`-based bypass of the IP lockout, this enables a full username-then-password brute-force
- Lab 8: [[8 - Authentication - Broken Brute-Force Protection, IP Block|Authentication - Broken Brute-Force Protection, IP Block]] — a successful login resets the IP-based failed-attempt counter; interleaving brute-force guesses against the victim with guaranteed-successful logins to my own account bypasses the lockout entirely

## Server-Side Request Forgery (SSRF)

- Lab 1: [[1 - SSRF - Basic SSRF Against the Local Server|SSRF - Basic SSRF Against the Local Server]] — a "check stock" feature performs a server-side fetch of an attacker-controlled URL; redirecting it to `http://localhost/admin` reaches a loopback-trusted admin panel and deletes another user's account
- Lab 2: [[2 - SSRF - Basic SSRF Against Another Back-End System|SSRF - Basic SSRF Against Another Back-End System]] — same SSRF primitive used as an internal network scanner, brute-forcing the final octet of a `192.168.0.X` range with Burp Intruder to find an admin interface on a separate internal host, then deleting a user through it
- Lab 3: [[3 - SSRF - SSRF with Blacklist-Based Input Filter|SSRF - SSRF with Blacklist-Based Input Filter]] — bypassing a blacklist on `127.0.0.1` with the equivalent shorthand `127.1`, then bypassing a keyword blacklist on `admin` by double-URL-encoding a single character, exploiting a decode-count mismatch between the filter and the backend
- Lab 4: [[4 - SSRF - SSRF with Filter Bypass via Open Redirection Vulnerability|SSRF - SSRF with Filter Bypass via Open Redirection Vulnerability]] — the stock checker is locked to same-host relative paths, but an unrelated "next product" open redirect is used as a stepping stone to still reach an arbitrary internal admin host
- Lab 5: [[5 - SSRF - SSRF with Whitelist-Based Input Filter|SSRF - SSRF with Whitelist-Based Input Filter]] — embedding credentials before a whitelisted hostname, then double-URL-encoding a `#` so the validator and the HTTP client disagree about where the URL actually ends, smuggling `localhost` past a hostname whitelist

## File Upload Vulnerabilities

- Lab 1: [[1 - File Upload - Remote Code Execution via Web Shell Upload|File Upload - Remote Code Execution via Web Shell Upload]] — an avatar upload feature with zero file-type validation, stored directly in a web-executable directory; uploading a one-line PHP web shell directly gives full remote code execution
- Lab 2: [[2 - File Upload - Web Shell Upload via Content-Type Restriction Bypass|File Upload - Web Shell Upload via Content-Type Restriction Bypass]] — the upload filter trusts the client-supplied multipart `Content-Type` field instead of the file's real content; editing it to `image/png` while keeping the `.php` extension and payload intact bypasses the whitelist entirely
- Lab 3: [[3 - File Upload - Web Shell Upload via Path Traversal|File Upload - Web Shell Upload via Path Traversal]] — script execution is disabled inside the avatar upload directory, but URL-encoding a directory traversal sequence (`..%2f`) in the upload filename survives the server's filter and places the shell in a parent directory where it does execute
- Lab 4: [[4 - File Upload - Web Shell Upload via Extension Blacklist Bypass|File Upload - Web Shell Upload via Extension Blacklist Bypass]] — the `.php` extension is blocked, but uploading a malicious `.htaccess` file first (an extension the blacklist never considered) remaps an arbitrary extension to PHP execution, completely bypassing the filter
- Lab 5: [[5 - File Upload - Web Shell Upload via Obfuscated File Extension|File Upload - Web Shell Upload via Obfuscated File Extension]] — a classic null byte injection (`exploit.php%00.jpg`) satisfies the extension whitelist check while the filesystem truncates the filename at the null byte, storing the file as `exploit.php`
- Lab 6: [[6 - File Upload - Remote Code Execution via Polyglot Web Shell Upload|File Upload - Remote Code Execution via Polyglot Web Shell Upload]] — genuine image-content validation is bypassed with an `exiftool`-crafted polyglot JPEG/PHP file, embedding the payload in the EXIF Comment field of an otherwise valid image

More labs coming soon.

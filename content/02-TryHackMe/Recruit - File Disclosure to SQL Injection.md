---
title: "[TryHackMe] Recruit — File Disclosure to SQL Injection"
date: 2026-11-12
tags:
  - writeup
  - tryhackme
  - lfi
  - sqli
  - information-disclosure
draft: false
---

> [!summary]
> **Executive Summary:** A recruitment portal exposed configuration clues through an unprotected mail log directory. A file-inclusion flaw then allowed reading the application's configuration, which gave access to a low-privilege HR account. A SQL injection in the dashboard search feature finally exposed administrator credentials and full administrative access. Overall risk: **High**. Three separate weaknesses chained into complete application compromise.

Room: TryHackMe **Recruit** (capstone of the Web Application Vulnerabilities I module). Flags, credentials and target addresses are intentionally omitted from this write-up.

## Reconnaissance & Enumeration

- Response headers identified an Apache web server with a PHP runtime.
- Content discovery with PHP-aware file extensions surfaced `sitemap.xml`, which listed internal endpoints such as an API script, a file-viewing script and a dashboard.
- A publicly readable mail log directory contained messages pointing to where the HR account's password was stored (an application configuration file) and noting that the administrator's password lived in the backend database.
- A database administration path indicated a MySQL backend.

<!-- TODO: add actual output/screenshot of the content discovery results -->

## Exploitation

1. **Initial access via file disclosure.** The file-viewing endpoint accepted a file reference from the user without restricting it to an allowed directory. Using it to read the application's configuration file revealed the HR account's login details, which gave access to the dashboard.
2. **Privilege escalation via SQL injection.** The dashboard's search parameter was concatenated into a database query. By establishing the number of columns in the original query and then reading the database schema, the administrator's credentials could be recovered and used to log in as the administrator.
3. **Practical note:** When sending manual GET requests in Burp Repeater, spaces in the query string must be URL-encoded; otherwise Apache rejects the request with `400 Bad Request`.

<!-- TODO: add actual request/response screenshots (redact credentials) -->

## Remediation

| Finding | Root cause | Fix |
|---------|------------|-----|
| Readable mail log directory | Sensitive operational files exposed in the web root | Remove logs and mail data from the web root; deny directory listing and direct access; never record credential locations in messages |
| File inclusion in file-viewing endpoint | User-controlled file path with no allowlist | Map user input to a fixed allowlist of files; reject path separators and URL-style wrappers; resolve and validate the final path |
| Credentials stored in an application config file | Secrets kept in plaintext within the web-accessible code tree | Store secrets outside the web root or in a secrets manager; restrict file permissions; rotate any exposed credential |
| SQL injection in search | Dynamic query built from user input | Use parameterized queries or prepared statements; apply least-privilege database accounts; validate input; avoid returning raw database errors |
| Exposed database admin interface | Management interface reachable from the application network | Restrict by network and authentication; remove if not needed |
| Weak separation between HR and admin data | Same database holds admin credentials readable via application queries | Hash passwords with a strong adaptive algorithm; give the application account only the tables it needs |

## Lessons Learned

- Content discovery should include extensions that match the technology stack (for example PHP), or key scripts and configuration files are missed.
- Operational artifacts such as mail logs are valuable intelligence; reading them before attacking saves time and reveals the chain.
- Several low and medium weaknesses chained together produced full compromise, so remediation should be prioritized by attack path, not by individual severity alone.
- Related methodology: [[Nmap Cheatsheet]]

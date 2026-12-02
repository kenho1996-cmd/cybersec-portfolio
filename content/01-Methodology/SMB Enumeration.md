---
title: "SMB Enumeration — Exposure Review"
date: 2026-12-02
tags:
  - methodology
  - enumeration
  - smb
  - remediation
draft: false
---

> [!summary]
> SMB (ports 139 and 445) is a frequent source of information exposure in Windows and mixed networks. This note covers what I check during authorized enumeration, why each item matters, and how a defender closes the gap.

Related: [[Nmap Cheatsheet]] · [[Windows PrivEsc]] · [[AD Enumeration]]

> [!warning]
> Use only in environments you are explicitly authorized to test.

## Approach

1. Confirm the SMB service, its version and supported protocol dialects.
2. Determine whether anonymous or guest access is allowed.
3. Review which shares are visible and what each one exposes.
4. With valid credentials, review share permissions and whether write access exists.
5. If the host looks like part of a domain, continue with [[AD Enumeration]].

## What I Look For and How to Fix It

### 1. Legacy protocol versions
- **Risk:** SMBv1 is outdated and has a history of serious vulnerabilities.
- **Fix:** Disable SMBv1 and require supported, current dialects.

### 2. Anonymous or guest access
- **Risk:** Unauthenticated listing of shares, users or groups reveals the environment and may expose files.
- **Fix:** Disable null sessions and guest access, and restrict anonymous enumeration through configuration and policy.

### 3. Sensitive files on shares
- **Risk:** Configuration files, scripts, backups and files containing passwords on readable shares provide credentials and context for further access.
- **Fix:** Classify what is stored on shares, remove secrets from files, and apply least privilege to share and file permissions.

### 4. Writable shares
- **Risk:** A share that is writable and also served by a web server, or whose content is executed by other systems, can become a path to code execution.
- **Fix:** Remove unnecessary write access, separate web content from file shares, and monitor changes to shared locations.

### 5. Weak authentication and signing
- **Risk:** Weak or reused passwords, lack of lockout and unsigned SMB traffic make credential attacks and relay attacks easier.
- **Fix:** Enforce strong passwords and account lockout, require SMB signing, and restrict NTLM where possible.

## Detection Ideas

- Log and review anonymous and failed SMB authentication attempts.
- Alert on bulk share enumeration and large file reads from a single host.
- Track new shares and permission changes.

## Lessons Learned

- Exposure through shares is usually a permissions and hygiene problem, not a vulnerability in the protocol.
- Removing legacy protocol support and anonymous access closes the most common gaps.
- A short, specific remediation list is more useful to a client than a long list of raw findings.

---
title: "Linux PrivEsc — Misconfiguration Review"
date: 2026-12-02
tags:
  - methodology
  - privesc
  - linux
  - remediation
draft: false
---

> [!summary]
> Linux privilege escalation in authorized assessments is mostly about misconfiguration, not exotic exploits. This note summarizes the weakness categories I review after gaining a low-privilege foothold, why each one matters, and how a defender fixes and monitors it.

Related: [[Nmap Cheatsheet]]

> [!warning]
> Use only in environments you are explicitly authorized to test.

## Approach

1. Establish who the current user is and what that account is allowed to do.
2. Review the configuration categories below manually, so every finding is understood before it is acted on.
3. Use automated enumeration only as a supplement, never as a substitute for understanding.
4. Record evidence for each finding: what was observed, why it is risky, and the recommended fix.

## Weakness Categories and Remediation

### 1. Overly permissive sudo rules
- **Risk:** A rule that lets a user run a general-purpose program as root, often without a password, effectively grants root.
- **Fix:** Grant sudo only for narrowly scoped, non-interactive commands; avoid wildcards and editors or shells; require a password where practical; review the sudoers files regularly.

### 2. Unnecessary SUID/SGID binaries
- **Risk:** Binaries that run with the owner's privileges can be abused if they allow file access or command execution beyond their intended purpose.
- **Fix:** Maintain an allowlist of expected SUID/SGID files, remove the bit from anything not needed, and alert when new ones appear.

### 3. Scheduled tasks running writable scripts
- **Risk:** If a root-owned scheduled job executes a file or directory that a lower-privileged user can modify, that user can run code as root.
- **Fix:** Make scripts and their parent directories owned by root and not writable by others; use absolute paths; audit cron and systemd timers.

### 4. Credentials left on disk
- **Risk:** Passwords or keys in configuration files, shell history, backups, or web roots enable reuse and lateral movement.
- **Fix:** Store secrets in a managed secrets store, restrict file permissions, avoid secrets in command lines, rotate any exposed credential, and prevent password reuse across accounts.

### 5. Dangerous capabilities and writable service definitions
- **Risk:** File capabilities or editable service units can give a process more privilege than it needs.
- **Fix:** Review capabilities and unit file permissions, apply the principle of least privilege to services, and run services as dedicated unprivileged accounts.

### 6. Container-related group membership and shared storage
- **Risk:** Membership in a container-management group is often equivalent to root on the host. Network file shares exported with root trust settings can let a client create privileged files.
- **Fix:** Restrict container-management group membership, avoid root-trust export options, and limit exports to named hosts.

### 7. Unpatched kernel or system packages
- **Risk:** Known vulnerabilities in outdated components can allow escalation, though stable public exploits are the exception rather than the rule.
- **Fix:** Apply security updates promptly, track kernel and package versions, and prioritize patching on shared or internet-facing hosts.

## Detection Ideas

- Alert on changes to sudoers, cron, systemd units, and SUID/SGID files.
- Monitor for unusual child processes of scheduled jobs and for new privileged group memberships.
- Centralize authentication and sudo logs and review failed or unusual escalations.

## Lessons Learned

- Most findings are configuration issues that a baseline hardening review would catch.
- Least privilege and regular configuration audits remove the majority of these paths.
- Clear evidence and a specific, actionable fix make a finding useful to the client.

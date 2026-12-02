---
title: "Windows PrivEsc — Misconfiguration Review"
date: 2026-12-02
tags:
  - methodology
  - privesc
  - windows
  - remediation
draft: false
---

> [!summary]
> Windows privilege escalation in authorized assessments usually comes from weak service configuration, excessive privileges and stored credentials rather than unknown vulnerabilities. This note lists the categories I review, why each one matters, and how a defender fixes and monitors it.

Related: [[Linux PrivEsc]] · [[SMB Enumeration]] · [[AD Enumeration]]

> [!warning]
> Use only in environments you are explicitly authorized to test.

## Approach

1. Establish the current user, group memberships and assigned privileges.
2. Review the host's patch level and installed software.
3. Review the configuration categories below, understanding each finding before acting on it.
4. Record evidence and a specific fix for every finding.

## Weakness Categories and Remediation

### 1. Weak service configuration
- **Risk:** Service paths that are not quoted correctly, services whose binaries or settings can be modified by non-administrators, or services with weak access control lists can let a low-privilege user run code in a more privileged context.
- **Fix:** Quote all service paths, restrict write access to service binaries and their folders, and audit service ACLs with a baseline.

### 2. Dangerous token privileges
- **Risk:** Accounts holding powerful privileges, such as the ability to impersonate other users, can be abused to reach SYSTEM. This is common for service accounts and web or database service identities.
- **Fix:** Run services under dedicated accounts with only the privileges they need, restrict who can hold sensitive privileges, and keep the operating system patched.

### 3. Installer policy misconfiguration
- **Risk:** If installer packages are configured to always install with elevated rights, an ordinary user can obtain elevated execution.
- **Fix:** Disable the policy in both machine and user hives and enforce this through group policy.

### 4. Writable scheduled tasks and autoruns
- **Risk:** Tasks or startup entries that run files a low-privilege user can modify allow code to run under a higher-privilege account.
- **Fix:** Restrict permissions on scheduled task actions and registry autorun locations, and review them regularly.

### 5. Stored credentials
- **Risk:** Passwords left in scripts, configuration files, the Credential Manager, browser stores or unattended-install files enable reuse and lateral movement.
- **Fix:** Remove plaintext secrets, use a managed secrets store, rotate exposed credentials, and prevent credential reuse across accounts.

### 6. Missing endpoint protection and patching
- **Risk:** Lack of up-to-date endpoint protection and security updates makes credential theft and exploitation easier once an attacker has code execution.
- **Fix:** Keep endpoint protection active and tamper-protected, patch promptly, and enable credential-protection features available in the operating system.

## Detection Ideas

- Monitor for new or modified services, scheduled tasks and autorun entries.
- Alert on unexpected use of sensitive privileges and on access to credential stores.
- Collect process creation and service installation events centrally and review unusual parent-child relationships.

## Lessons Learned

- Most paths come from configuration drift, not exotic exploits.
- A baseline configuration audit and least privilege remove the majority of these opportunities.
- Findings are most useful when they include evidence, impact and a specific fix.

---
title: "AD Enumeration — Exposure Review"
date: 2026-12-02
tags:
  - methodology
  - active-directory
  - enumeration
  - remediation
draft: false
---

> [!summary]
> In an Active Directory environment, almost any valid domain account is useful, because the directory is readable by authenticated users by design. This note summarizes what I review during authorized enumeration, why each area matters, and how a defender reduces the exposure.

Related: [[SMB Enumeration]] · [[Windows PrivEsc]]

> [!warning]
> Use only in environments you are explicitly authorized to test.

## Approach

1. Identify the domain, its controllers and the network ranges involved.
2. Gather what is visible to a low-privilege account: users, computers, groups and their relationships.
3. Map relationships and permissions to see where a path to higher privilege exists, then document it with evidence.
4. Prioritize findings by realistic attack paths rather than by raw counts.

## What I Review and How to Fix It

### 1. Excessive delegated permissions (ACLs)
- **Risk:** Permissions that let a user or group modify other accounts, groups or objects can create a path to higher privilege without any vulnerability.
- **Fix:** Review delegated rights regularly, remove unnecessary ones, and protect privileged groups and accounts with strict permissions.

### 2. Service accounts with weak passwords
- **Risk:** Accounts that have a service principal name can have their service tickets requested by any authenticated user. Weak passwords on those accounts can then be recovered offline.
- **Fix:** Use long, random passwords or managed service accounts, remove unused service principal names, and monitor ticket requests.

### 3. Accounts that do not require pre-authentication
- **Risk:** Such accounts expose material that can be attacked offline.
- **Fix:** Require pre-authentication for all accounts unless there is a documented exception, and use strong passwords for any exception.

### 4. Delegation settings
- **Risk:** Accounts or computers trusted for unconstrained or poorly scoped delegation can be abused to impersonate other users.
- **Fix:** Remove unconstrained delegation, scope constrained delegation tightly, and mark highly privileged accounts as not delegable.

### 5. Privileged account sprawl
- **Risk:** Many members in privileged groups, or administrators logging on to ordinary workstations, increase the chance of credential exposure.
- **Fix:** Apply tiered administration, use separate admin accounts, keep privileged group membership minimal, and review it often.

### 6. Information visible to all users
- **Risk:** Descriptions, naming conventions and group names often reveal roles and sometimes contain passwords or hints.
- **Fix:** Remove secrets from attributes and descriptions, and restrict readable attributes where feasible.

## Using Graph-Based Analysis Defensively

Graph tools that map relationships between users, groups, computers and permissions are valuable for defenders as well. Running them regularly on your own domain shows the shortest paths to privileged access so they can be broken before an attacker finds them.

## Detection Ideas

- Alert on unusual volumes of directory queries and on bulk service ticket requests from a single account.
- Monitor changes to privileged groups, delegation settings and ACLs on sensitive objects.
- Review authentication events for new logon patterns involving privileged accounts.

## Lessons Learned

- Active Directory risk is mostly about relationships and permissions, not single vulnerabilities.
- Regular review of delegated rights, service accounts and privileged membership removes most easy paths.
- Presenting the attack path alongside a concrete fix makes the finding actionable for the client.

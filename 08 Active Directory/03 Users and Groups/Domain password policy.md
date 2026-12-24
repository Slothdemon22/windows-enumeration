---
title: Domain password policy
aliases: [lockout, net accounts domain, spray rules]
area: windows
type: enumeration
source: CPTS AD Enumeration & Attacks module; personal CPTS notes
updated: 2026-12-24
tags: [windows, enumeration, ad, credentials]
---
# Domain password policy

Before anyone tries a password against many accounts, they need the lockout rule. Get it wrong and you lock out real people.

## Read the policy

Any domain user can read the default policy.

```powershell
net accounts /domain
Get-ADDefaultDomainPasswordPolicy
(Get-DomainPolicy).SystemAccess                            # PowerView
```

| Field | Tells me |
| --- | --- |
| Lockout threshold | wrong tries before a lock; `0` or `Never` means no lockout |
| Lockout observation window | minutes until the counter goes back to zero |
| Lockout duration | how long an account stays locked |
| Minimum password length, complexity | what users are likely to have picked |

## Stricter rules for some accounts

Fine-grained policies override the default for chosen users or groups, usually admins.

```powershell
Get-ADFineGrainedPasswordPolicy -Filter *                  # often empty for normal users: you may not be allowed to read it
Get-ADUserResultantPasswordPolicy <user>                   # empty = the default policy applies, or you can't see it
```

## Who is close to a lockout?

The counter is kept on each DC separately.

```powershell
Get-ADUser -Filter 'badPwdCount -gt 0' -Properties badPwdCount, LockedOut | Select-Object SamAccountName, badPwdCount, LockedOut
```

## What’s interesting

- No lockout, or a high threshold.
- A short minimum length with complexity on: expect patterns like a season plus a year.

## Common mistakes

- Using `net accounts` without `/domain`: that shows this computer’s policy.
- Trusting the default policy for admin accounts. A fine-grained one may be stricter.

---
→ attack: [[Password-Spraying]] · [[AD-Users-and-Password-Policy]]  
see also: [[Domain users]]  
back to [[AD Index]]

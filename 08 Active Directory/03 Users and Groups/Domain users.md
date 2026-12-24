---
title: Domain users
aliases: [get-aduser, net user domain, description password]
area: windows
type: enumeration
source: CPTS AD Enumeration & Attacks module; personal CPTS notes
updated: 2026-12-24
tags: [windows, enumeration, ad, credentials]
---
# Domain users

The user list is the base for almost everything else. Read more than the names: descriptions, password age and admin flags are where the findings are.

## List the users

From the simplest tool to the most detailed.

```powershell
net user /domain                       # names only
net user <user> /domain                # one user: groups, last logon, password age
Get-ADUser -Filter * -Properties Description, PasswordLastSet, LastLogonDate, AdminCount |
  Select-Object SamAccountName, Enabled, AdminCount, PasswordLastSet, LastLogonDate, Description
Get-DomainUser <user> | Select-Object samaccountname, description, memberof, pwdlastset, admincount     # PowerView
```

## Passwords in the description field

Admins leave notes there, and every domain user can read them.

```powershell
Get-ADUser -Filter 'Description -like "*"' -Properties Description | Select-Object SamAccountName, Description
Get-DomainUser | Where-Object description | Select-Object samaccountname, description                    # PowerView
```

## Accounts with weak settings

Each account has a set of on/off flags. These ones matter.

```powershell
Get-ADUser -Filter 'PasswordNotRequired -eq $true' -Properties PasswordNotRequired | Select-Object SamAccountName, Enabled
Get-ADUser -Filter 'PasswordNeverExpires -eq $true' -Properties PasswordNeverExpires, PasswordLastSet | Select-Object SamAccountName, PasswordLastSet
Get-DomainUser -UACFilter PASSWD_NOTREQD | Select-Object samaccountname, useraccountcontrol              # PowerView
```

| `userAccountControl` bit | Means |
| --- | --- |
| `2` | disabled |
| `32` | password not required |
| `65536` | password never expires |
| `4194304` | no Kerberos preauthentication, see [[Weak Kerberos accounts]] |

## What’s interesting

- A password, or a hint of one, in a description.
- `AdminCount = 1`: the account is, or once was, in a protected admin group.
- Service accounts (`svc_...`) with a password that is years old.
- Enabled accounts that nobody has used for months.

## Common mistakes

- Reading `PasswordNotRequired` as “has no password”. It only means an empty one is allowed.
- Listing disabled accounts as targets. Check `Enabled`.

---
→ attack: [[Password-Spraying]] · [[AD-Misc-Misconfigs]]  
see also: [[Domain groups]] · [[Domain password policy]] · [[Weak Kerberos accounts]]  
back to [[AD Index]]

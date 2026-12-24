---
title: LAPS checks
aliases: [laps passwords, admpwd]
area: windows
type: enumeration
source: CPTS AD Enumeration & Attacks module; personal CPTS notes
updated: 2026-12-24
tags: [windows, enumeration, ad, credentials]
---
# LAPS checks

LAPS gives each computer its own random local admin password and stores it in AD. That is good defence, unless the wrong group is allowed to read it.

## Is LAPS in use?

There are two versions, with different attribute names. Any user can read the expiry date, so use that to see which computers have it.

```powershell
Get-ADComputer -LDAPFilter '(ms-Mcs-AdmPwdExpirationTime=*)' | Select-Object Name           # legacy LAPS
Get-ADComputer -LDAPFilter '(msLAPS-PasswordExpirationTime=*)' | Select-Object Name         # Windows LAPS
Test-Path 'C:\Program Files\LAPS\CSE\AdmPwd.dll'           # legacy LAPS on this computer
```

## Who can read the passwords?

Look for help desk groups, or a group you can join.

```powershell
Find-LAPSDelegatedGroups                                   # LAPSToolkit: groups that may read, per OU
Find-AdmPwdExtendedRights                                  # LAPSToolkit: anyone with extended rights
Find-LapsADExtendedRights -Identity '<OU>'                 # Windows LAPS module
```

## Can I read one?

An empty password means your user has no read right.

```powershell
Get-LAPSComputers                                          # LAPSToolkit: name, password, expiry
Get-LapsADPassword -Identity <computer> -AsPlainText       # Windows LAPS module
```

## What’s interesting

- Your user, or one of its groups, can read a password.
- Computers without LAPS: their local admin password may be the same everywhere.

## Common mistakes

- Checking only the legacy attribute. Newer domains use the `msLAPS-` names.

---
→ attack: [[LAPS]]  
see also: [[AD object permissions]] · [[Domain computers and sessions]]  
back to [[AD Index]]

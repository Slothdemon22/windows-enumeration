---
title: Weak Kerberos accounts
aliases: [kerberoastable, asrep, delegation, preauth]
area: windows
type: enumeration
source: CPTS AD Enumeration & Attacks module; personal CPTS notes
updated: 2026-12-24
tags: [windows, enumeration, ad, kerberos]
---
# Weak Kerberos accounts

Some account settings let any domain user collect data that can be cracked offline, or let a server act as other users. This note only finds those accounts. The background is in [[AD logins - Kerberos and NTLM]].

## User accounts with an SPN

These run a service. Any domain user can request a ticket encrypted with that account’s key.

```powershell
Get-ADUser -Filter 'ServicePrincipalName -like "*"' -Properties ServicePrincipalName, PasswordLastSet, AdminCount |
  Select-Object SamAccountName, AdminCount, PasswordLastSet, ServicePrincipalName
Get-DomainUser -SPN | Select-Object samaccountname, admincount, pwdlastset, serviceprincipalname         # PowerView
setspn.exe -Q */*                                          # built in; lists computers too, so look for CN=Users entries
```

## Accounts without preauthentication

The DC answers for these accounts without checking a password first.

```powershell
Get-ADUser -Filter 'DoesNotRequirePreAuth -eq $true' -Properties DoesNotRequirePreAuth | Select-Object SamAccountName, Enabled
Get-DomainUser -PreauthNotRequired | Select-Object samaccountname                                        # PowerView
```

## Delegation

Delegation lets a server log in to other services as the user who connected to it. A server with that right is worth more than it looks.

```powershell
# unconstrained: may act as the user anywhere (DCs always show up here, ignore them)
Get-ADComputer -Filter 'TrustedForDelegation -eq $true' | Select-Object Name
# constrained: may act as the user, but only to the listed services
Get-ADObject -LDAPFilter '(msDS-AllowedToDelegateTo=*)' -Properties msDS-AllowedToDelegateTo | Select-Object Name, msDS-AllowedToDelegateTo
# resource-based: this computer lists who may act as users towards it
Get-ADComputer -Filter * -Properties PrincipalsAllowedToDelegateToAccount |
  Where-Object PrincipalsAllowedToDelegateToAccount | Select-Object Name, PrincipalsAllowedToDelegateToAccount
```

## What’s interesting

- An SPN on a user with `AdminCount = 1`, or with a password that is years old.
- Any enabled account without preauthentication.
- Unconstrained delegation on a server that is not a DC.

## Common mistakes

- Counting computer accounts with SPNs. Their passwords are long and random, so they are not worth cracking.
- Counting `krbtgt`: it has an SPN by default and is disabled.

---
→ attack: [[Kerberoasting]] · [[ASREPRoasting]]  
see also: [[Domain users]] · [[AD logins - Kerberos and NTLM]]  
back to [[AD Index]]

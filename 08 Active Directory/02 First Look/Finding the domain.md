---
title: Finding the domain
aliases: [nltest, domain controller, dc, get-addomain]
area: windows
type: enumeration
source: CPTS AD Enumeration & Attacks module; personal CPTS notes
updated: 2026-12-24
tags: [windows, enumeration, ad]
---
# Finding the domain

First check that there is a domain at all, then find its name and its domain controllers. Everything else in this folder needs those two facts.

## Is this box in a domain?

No tools needed. If `PartOfDomain` is `False`, skip this folder unless you have domain credentials.

```powershell
(Get-CimInstance Win32_ComputerSystem) | Select-Object Name, Domain, PartOfDomain
$env:USERDNSDOMAIN      # domain name; empty for a local account
$env:LOGONSERVER        # the DC that logged me in
whoami /fqdn            # my full DN; errors for a local account
```

## Find the domain controllers

Built-in commands that ask the domain itself.

```powershell
nltest /dsgetdc:<domain>        # one DC: name, IP and site
nltest /dclist:<domain>         # every DC
[System.DirectoryServices.ActiveDirectory.Domain]::GetCurrentDomain()     # DCs, parent, children, PDC
[System.DirectoryServices.ActiveDirectory.Forest]::GetCurrentForest()     # every domain in the forest
```

The DNS way is in [[DNS and shares]].

## Domain details with the AD module

More detail in one go, if the module is there (see [[AD tools and queries]]).

```powershell
Get-ADDomain | Select-Object DNSRoot, NetBIOSName, DomainSID, DomainMode, ParentDomain, ChildDomains, PDCEmulator
Get-ADDomainController -Filter * | Select-Object HostName, IPv4Address, OperatingSystem, IsGlobalCatalog
Get-ADObject (Get-ADDomain).DistinguishedName -Properties ms-DS-MachineAccountQuota     # computers a normal user may add, default 10
```

## What’s interesting

- A DC on an old Windows version: known CVEs may apply.
- A parent or child domain: read [[Domain trusts]].
- `ms-DS-MachineAccountQuota` above 0: a normal user can add a computer account, which some attacks need.

## Common mistakes

- Checking as a local user and deciding there is no domain. The computer can be joined while your account is local.

---
→ attack: [[AD-Initial-Enumeration]] · [[NoPac]]  
see also: [[AD tools and queries]] · [[Situational awareness]] · [[DNS and shares]]  
back to [[AD Index]]

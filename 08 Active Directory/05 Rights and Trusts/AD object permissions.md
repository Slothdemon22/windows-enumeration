---
title: AD object permissions
aliases: [ad acl, genericall, writedacl, dcsync rights]
area: windows
type: enumeration
source: CPTS AD Enumeration & Attacks module; personal CPTS notes
updated: 2026-12-24
tags: [windows, enumeration, ad, acl]
---
# AD object permissions

Every AD object has an ACL, just like a file (see [[Permissions and ACLs]]). If your user may change another user or group, you can take it over without any exploit.

## Who has rights over one object?

The AD module adds an `AD:` drive, so `Get-Acl` works on users and groups.

```powershell
Import-Module ActiveDirectory
$dn = (Get-ADUser <target>).DistinguishedName
(Get-Acl "AD:\$dn").Access | Where-Object AccessControlType -eq 'Allow' |
  Select-Object IdentityReference, ActiveDirectoryRights, ObjectType, IsInherited
```

## What can my user change?

This goes the other way: search every object for your SID. Repeat it for each group you are in.

```powershell
$sid = Convert-NameToSid <name>                   # PowerView
Get-DomainObjectAcl -ResolveGUIDs -Identity * | Where-Object SecurityIdentifier -eq $sid |
  Select-Object ObjectDN, ActiveDirectoryRights, ObjectAceType
```

It is slow in a big domain. [[Mapping with BloodHound]] gives the same answer faster.

## Rights worth writing down

The rest is mostly normal read access.

| Right | What it allows |
| --- | --- |
| `GenericAll` | everything |
| `GenericWrite` | change most attributes, group members included |
| `WriteDacl` | give yourself any right |
| `WriteOwner` | become owner, then change the ACL |
| `User-Force-Change-Password` | reset the password without knowing the old one |
| `Self` / `WriteProperty` on `member` | add members to the group |
| `DS-Replication-Get-Changes` and `...-All` together | ask a DC for every password hash (DCSync) |

## Who can copy the whole domain?

DCSync rights sit on the domain object itself. Only DCs and admins should have them.

```powershell
Get-DomainObjectAcl -Identity '<DC=domain,DC=local>' -ResolveGUIDs |
  Where-Object ObjectAceType -match 'Replication-Get' | Select-Object SecurityIdentifier, ObjectAceType
```

`ConvertFrom-SID <SID>` (PowerView) turns each SID into a name.

## Common mistakes

- Checking only your user. Most rights come through a group.
- Forgetting `-ResolveGUIDs`: without it the right shows as a long GUID.

---
→ attack: [[ACL-Enumeration]] · [[ACL-Abuse]] · [[Dump-NTDS]]  
see also: [[Permissions and ACLs]] · [[Mapping with BloodHound]] · [[Domain groups]]  
back to [[AD Index]]

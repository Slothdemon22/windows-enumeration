---
title: Domain groups
aliases: [domain admins, nested groups, get-adgroupmember]
area: windows
type: enumeration
source: CPTS AD Enumeration & Attacks module; personal CPTS notes
updated: 2026-12-24
tags: [windows, enumeration, ad]
---
# Domain groups

Rights in AD come from groups, and groups sit inside other groups. A user can be an admin without being listed in Domain Admins directly.

## Groups and their members

Always ask for nested members, or you miss people.

```powershell
net group /domain                                          # group names
net group "Domain Admins" /domain                          # direct members only
Get-ADGroupMember 'Domain Admins' -Recursive | Select-Object SamAccountName, objectClass
Get-DomainGroupMember 'Domain Admins' -Recurse | Select-Object MemberName, MemberObjectClass     # PowerView
```

## Which groups is one user in?

`whoami /groups` answers it for you, nested groups included. For someone else, ask AD.

```powershell
Get-ADPrincipalGroupMembership <user> | Select-Object Name                                       # direct groups
$dn = (Get-ADUser <user>).DistinguishedName
Get-ADGroup -LDAPFilter "(member:1.2.840.113556.1.4.1941:=$dn)" | Select-Object Name             # nested groups too
```

## Groups that matter

Not all of them have “admin” in the name.

| Group | Why |
| --- | --- |
| Domain Admins, Enterprise Admins, Administrators | full control of the domain or forest |
| Account Operators | can change most normal users and groups |
| Backup Operators, Server Operators, Print Operators | strong rights on the DCs, see [[Users and groups]] |
| DnsAdmins | can make the DNS service load a DLL |
| Group Policy Creator Owners | can create GPOs |
| Exchange Windows Permissions, Organization Management | often hold strong rights in the domain |
| Help desk and IT groups | often allowed to reset passwords, see [[AD object permissions]] |

## What’s interesting

- A normal-looking user nested into an admin group.
- Service accounts in Domain Admins.
- Domain Users nested into anything useful, because that includes you.

## Common mistakes

- Using `net group` alone: it shows direct members only and hides nested groups.
- Joining a group and expecting it to work at once. Your token updates at the next logon.

---
→ attack: [[Windows-DnsAdmins]] · [[Windows-Backup-Operators]] · [[Windows-Server-Operators-EventLog-HyperV]]  
see also: [[Domain users]] · [[Users and groups]]  
back to [[AD Index]]

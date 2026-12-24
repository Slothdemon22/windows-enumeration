---
title: Group Policy
aliases: [gpo, gpresult]
area: windows
type: enumeration
source: CPTS AD Enumeration & Attacks module; personal CPTS notes
updated: 2026-12-24
tags: [windows, enumeration, ad]
---
# Group Policy

A Group Policy Object (GPO) is a set of settings that computers in an OU download and apply as SYSTEM. It shows how machines are set up, and if you can edit one, you control every computer it applies to.

## What applies to this computer?

Built in. Run it elevated to see the computer part.

```powershell
gpresult /r                                                # applied GPOs and my groups
gpresult /h C:\Users\Public\gp.html                        # the full report as a web page
```

## List the policies

Names often say what they do.

```powershell
Get-GPO -All | Select-Object DisplayName, Id, ModificationTime                     # GroupPolicy module (RSAT)
Get-DomainGPO | Select-Object displayname, name, gpcfilesyspath                    # PowerView
Get-DomainGPO -ComputerIdentity <host> | Select-Object displayname                 # which ones hit one host
```

## Can I edit one?

Check for your user and for big groups like Domain Users.

```powershell
$sid = Convert-NameToSid 'Domain Users'                    # PowerView
Get-DomainGPO | Get-DomainObjectAcl -ResolveGUIDs | Where-Object SecurityIdentifier -eq $sid |
  Select-Object ObjectDN, ActiveDirectoryRights
Get-GPO -Guid <GUID>                                       # GUID to name
Get-DomainOU -GPLink '<GUID>' | Select-Object distinguishedname                    # which OUs it is linked to
```

## What’s interesting

- `WriteProperty`, `WriteDacl`, `WriteOwner` or `GenericWrite` on a GPO for a group you are in.
- A GPO linked to an OU with servers or DCs.
- Policies that set local admins, scripts or scheduled tasks.

## Common mistakes

- Finding an editable GPO and not checking where it is linked. With no link, it does nothing.
- Expecting changes at once. Computers refresh about every 90 minutes.

---
→ attack: [[GPO-Abuse]]  
see also: [[Domain shares and SYSVOL]] · [[AD object permissions]]  
back to [[AD Index]]

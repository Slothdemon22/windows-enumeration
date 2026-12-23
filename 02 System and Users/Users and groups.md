---
title: Users and groups
area: windows
type: concept
source: CPTS Windows PrivEsc module; personal field notes
updated: 2026-12-24
tags: [windows, enumeration]
---
# Users and groups

Your groups can give you power without the word Administrator in them, and other accounts on the box are targets. SIDs are how Windows names them all underneath.

## Groups that matter

Groups that are not Administrators but still lead to high privileges.

| Group | Why |
| --- | --- |
| `BUILTIN\Administrators` | admin, possibly behind UAC |
| `Backup Operators` | gets `SeBackupPrivilege` / `SeRestorePrivilege` |
| `Server Operators` | can configure and restart services (on domain controllers) |
| `Print Operators` | can load drivers on DCs |
| `DnsAdmins` | can make the DNS service load a DLL → SYSTEM on the DNS server |
| `Hyper-V Administrators`, `Event Log Readers` | VM control / read logs that may hold credentials |
| `Remote Desktop Users`, `Remote Management Users` | log in over RDP / WinRM |

## Local users and groups

Who else has an account here, who is an admin, and who is logged on now.

```powershell
Get-LocalUser | Select-Object Name, Enabled, LastLogon, PasswordLastSet, Description   # descriptions sometimes hold passwords
Get-LocalGroup
Get-LocalGroupMember Administrators
Get-LocalGroupMember 'Remote Desktop Users'
net user; net localgroup administrators     # old tools, work everywhere
net user <name>                              # one user's groups and password settings
query user                                   # who is logged on right now (also: qwinsta)
```

## SIDs

A SID is the real identity; names are labels. The last number is the **RID**.

| SID or RID | Meaning |
| --- | --- |
| `S-1-5-18` | Local SYSTEM |
| `S-1-5-19` / `S-1-5-20` | LOCAL SERVICE / NETWORK SERVICE |
| `S-1-5-32-544` | BUILTIN\\Administrators |
| `S-1-5-32-545` | BUILTIN\\Users |
| `S-1-5-11` | Authenticated Users |
| `S-1-1-0` | Everyone |
| RID `500` | built-in Administrator account |
| RID `501` | Guest |
| RID `1000+` | normal accounts you created |

```powershell
(New-Object System.Security.Principal.NTAccount('Administrators')).Translate([System.Security.Principal.SecurityIdentifier]).Value
(New-Object System.Security.Principal.SecurityIdentifier('S-1-5-32-544')).Translate([System.Security.Principal.NTAccount]).Value
Get-LocalUser | Select-Object Name, SID
```

## What’s interesting

- Membership in Backup Operators, Server Operators, DnsAdmins, Print Operators.
- Passwords or hints in user `Description` fields.
- Other logged-on users (`query user`): their processes and tokens may be targets.

## Common mistakes

- Comparing names instead of SIDs on non-English systems (“Administratoren”).

---
→ attack: [[CPTS/40-PrivEsc/Windows-Backup-Operators|Windows-Backup-Operators]] · [[CPTS/40-PrivEsc/Windows-DnsAdmins|Windows-DnsAdmins]] · [[CPTS/40-PrivEsc/Windows-Server-Operators-EventLog-HyperV|Windows-Server-Operators-EventLog-HyperV]] · [[CPTS/40-PrivEsc/Windows-Print-Operators-SeLoadDriver|Windows-Print-Operators-SeLoadDriver]]  
see also: [[Token and privileges]] · [[Credential hunting]]  
back to [[00 Index]]

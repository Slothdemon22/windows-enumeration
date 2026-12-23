---
title: Users SIDs privileges UAC
area: windows
type: concept
source: CPTS Windows PrivEsc module; personal field notes
updated: 2026-12-24
tags: [windows, enumeration, tokens, uac]
---
# Users SIDs privileges UAC

Your **token** (who you are, your groups, your privileges) decides what you can do. Check it first: a single privilege like `SeImpersonatePrivilege` can be the whole privesc.

## Who am I, fully

Your token in one command: account, groups, privileges and integrity level.

```powershell
whoami /all             # user SID, groups, privileges, integrity level: the single most useful command
whoami /priv            # privileges only
whoami /groups          # groups + the Mandatory Label (integrity level)
[System.Security.Principal.WindowsIdentity]::GetCurrent().Groups |
  ForEach-Object { $_.Translate([System.Security.Principal.NTAccount]) }
```

**Am I an admin right now?**

```powershell
$p = [System.Security.Principal.WindowsPrincipal][System.Security.Principal.WindowsIdentity]::GetCurrent()
$p.IsInRole([System.Security.Principal.WindowsBuiltInRole]::Administrator)   # True only in an elevated shell
```

## Reading `whoami /priv`

`State: Disabled` does **not** mean you lack the privilege. You hold it; a program just has to switch it on. A privilege that is missing from the list is the one you don’t have.

| Privilege | Why it matters | Typical abuse (module topic) |
| --- | --- | --- |
| `SeImpersonatePrivilege` | act as a client that connects to you | Potato family, PrintSpoofer → SYSTEM. Common on service accounts (IIS, SQL). |
| `SeAssignPrimaryTokenPrivilege` | start processes with another token | same family as above |
| `SeBackupPrivilege` | read any file, ignoring ACLs | copy `SAM`/`SYSTEM` hives or `ntds.dit` |
| `SeRestorePrivilege` | write any file, ignoring ACLs | replace a service binary or system file |
| `SeTakeOwnershipPrivilege` | become owner of any object | take a file, then grant yourself access |
| `SeDebugPrivilege` | open any process | dump LSASS memory, inject into SYSTEM processes |
| `SeLoadDriverPrivilege` | load kernel drivers | load a vulnerable driver |
| `SeManageVolumePrivilege` | volume-level access | write to protected locations |
| `SeShutdownPrivilege`, `SeChangeNotifyPrivilege`, `SeIncreaseWorkingSetPrivilege` | normal for everyone | ignore |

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

## Integrity levels and UAC

An admin user normally runs at **Medium** integrity; only an elevated (“Run as administrator”) process runs at **High**. SYSTEM is **System** integrity.

```powershell
whoami /groups | Select-String 'Mandatory Label'
Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System' |
  Select-Object EnableLUA, ConsentPromptBehaviorAdmin, PromptOnSecureDesktop, LocalAccountTokenFilterPolicy, FilterAdministratorToken
```

| Value | Meaning |
| --- | --- |
| `EnableLUA = 0` | UAC off: admins always get full rights |
| `ConsentPromptBehaviorAdmin = 0` | elevate without asking |
| `ConsentPromptBehaviorAdmin = 5` | default: prompt for consent for non-Windows binaries |
| `LocalAccountTokenFilterPolicy = 1` | local admins get full rights over the network (remote admin) |
| `FilterAdministratorToken = 0` | built-in RID 500 account isn’t filtered by UAC |

## Elevated vs non-elevated: the split token

When an admin logs on, Windows issues **two** tokens: a full one (all privileges, High integrity) and a filtered one (admin groups marked deny-only, Medium integrity). Every normal program runs on the filtered token. "Run as administrator" swaps in the full token, and the UAC prompt is the consent step for that swap.

This explains the behaviour that looks random:

- **Why `whoami /groups` shows Administrators as `Group used for deny only`:** you are on the filtered token — the membership is present but switched off. An elevated shell shows the same group enabled at High integrity.
- **Why "Run as administrator" sometimes asks for a password and sometimes does not:** if *your* account is an admin, Windows only needs consent (a Yes/No prompt, or nothing). If your account is **not** an admin, it has to borrow a different admin account, so it asks for that account's password. A password prompt means "this session is not an admin"; a plain Yes/No means "you are, just confirm".
- **Why you can be "in Administrators" yet still denied:** the filtered token is Medium integrity, so admin-only paths (another user's desktop, `HKLM` writes) stay blocked until you elevate.

```powershell
whoami /groups | Select-String 'Mandatory Label|deny only'   # High vs Medium; deny-only admins = not elevated
([Security.Principal.WindowsPrincipal][Security.Principal.WindowsIdentity]::GetCurrent()).IsInRole('Administrators')  # True only on the full token
```

A UAC bypass only moves you from Medium to High on an account that is **already** an admin. It is not the same as gaining another account's rights — for a real privesc you want the full token of SYSTEM or an admin you do not yet control.

## What’s interesting

- Any privilege in the abuse table above, even if `Disabled`.
- You’re in Administrators at Medium integrity: a UAC bypass, not a privesc exploit, is what you need.
- Membership in Backup Operators, Server Operators, DnsAdmins, Print Operators.
- Passwords or hints in user `Description` fields.
- Other logged-on users (`query user`): their processes and tokens may be targets.

## Common mistakes

- Reading `Disabled` as “I don’t have it”.
- Thinking “I’m in Administrators” means you’re already admin. Check the integrity level.
- Comparing names instead of SIDs on non-English systems (“Administratoren”).

---
→ attack: [[CPTS/40-PrivEsc/Windows-SeImpersonate-Potatoes|Windows-SeImpersonate-Potatoes]] · [[CPTS/40-PrivEsc/Windows-SeDebug-SeTakeOwnership|Windows-SeDebug-SeTakeOwnership]] · [[CPTS/40-PrivEsc/Windows-Backup-Operators|Windows-Backup-Operators]] · [[CPTS/40-PrivEsc/Windows-Print-Operators-SeLoadDriver|Windows-Print-Operators-SeLoadDriver]] · [[CPTS/40-PrivEsc/Windows-DnsAdmins|Windows-DnsAdmins]] · [[CPTS/40-PrivEsc/Windows-Server-Operators-EventLog-HyperV|Windows-Server-Operators-EventLog-HyperV]] · [[CPTS/40-PrivEsc/Windows-UAC-Bypass|Windows-UAC-Bypass]]  
see also: [[Named pipes]] · [[Permissions and ACLs]]  
back to [[00 Index]]

---
title: Token and privileges
aliases: [whoami priv, seimpersonate, sebackup, sedebug, potato]
area: windows
type: concept
source: CPTS Windows PrivEsc module; personal field notes
updated: 2026-12-24
tags: [windows, enumeration, tokens]
---
# Token and privileges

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

## Am I an admin right now?

Being in the group is not enough, the shell has to be elevated too. [[UAC and integrity levels]] explains why.

```powershell
$p = [System.Security.Principal.WindowsPrincipal][System.Security.Principal.WindowsIdentity]::GetCurrent()
$p.IsInRole([System.Security.Principal.WindowsBuiltInRole]::Administrator)   # True only in an elevated shell
```

## Reading `whoami /priv`

`State: Disabled` does **not** mean you lack the privilege. You hold it; a program just has to switch it on. A privilege that is missing from the list is the one you don’t have.

| Privilege | Why it matters | What it leads to |
| --- | --- | --- |
| `SeImpersonatePrivilege` | act as a client that connects to you | Potato family, PrintSpoofer → SYSTEM. Common on service accounts (IIS, SQL). |
| `SeAssignPrimaryTokenPrivilege` | start processes with another token | same family as above |
| `SeBackupPrivilege` | read any file, ignoring ACLs | copy `SAM`/`SYSTEM` hives or `ntds.dit` |
| `SeRestorePrivilege` | write any file, ignoring ACLs | replace a service binary or system file |
| `SeTakeOwnershipPrivilege` | become owner of any object | take a file, then grant yourself access |
| `SeDebugPrivilege` | open any process | dump LSASS memory, inject into SYSTEM processes |
| `SeLoadDriverPrivilege` | load kernel drivers | load a vulnerable driver |
| `SeTcbPrivilege`, `SeCreateTokenPrivilege` | act as part of Windows / build a token | as good as SYSTEM, and very rare |
| `SeManageVolumePrivilege` | volume-level access | write to protected locations |
| `SeShutdownPrivilege`, `SeChangeNotifyPrivilege`, `SeIncreaseWorkingSetPrivilege` | normal for everyone | ignore |

## What a finding looks like

```
Privilege Name                Description                               State
============================= ========================================= ========
SeImpersonatePrivilege        Impersonate a client after authentication Enabled    <- finding
SeChangeNotifyPrivilege       Bypass traverse checking                  Enabled    <- everyone has this
SeShutdownPrivilege           Shut down the system                      Disabled   <- normal
```

## What’s interesting

- Any privilege in the table that isn’t marked normal, even if it says `Disabled`.
- A shell as a service account (`iis apppool\...`, `nt service\mssql...`): these usually hold `SeImpersonatePrivilege`.

## Common mistakes

- Reading `Disabled` as “I don’t have it”.

---
→ attack: [[Windows-SeImpersonate-Potatoes]] · [[Windows-SeDebug-SeTakeOwnership]] · [[Windows-Backup-Operators]] · [[Windows-Print-Operators-SeLoadDriver]]  
see also: [[Users and groups]] · [[UAC and integrity levels]]  
back to [[00 Index]]

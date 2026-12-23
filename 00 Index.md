---
title: 00 Index
area: windows
type: reference
source: CPTS Windows PrivEsc module; personal field notes
updated: 2026-12-24
tags: [windows, enumeration]
---
# Windows enumeration

What to run on a Windows box, what the output means, and what counts as a finding. This vault is only about **finding** the way up. The attack itself is in the CPTS vault, linked from the bottom of each note.

## On a new box, in this order

1. [[Situational awareness]]: who am I, what OS, what patch level.
2. [[Users SIDs privileges UAC]]: check token privileges first, they are the quickest wins.
3. [[Processes services tasks]]: what runs as SYSTEM or as another user. Pipes are in [[Named pipes]].
4. [[Permissions and ACLs]]: can I write to any of the files those programs use?
5. [[Registry]]: autoruns, service keys, stored passwords.
6. [[Installed software and patches]]: old versions and missing updates.
7. [[Credential hunting]]: passwords people left behind.
8. [[Networking]]: other networks this box can reach. [[Ports and firewall]]: services only this box can see.
9. [[Defences and restrictions]]: what will block my tools.
10. [[File transfer and execution]]: get tools on and results off.
11. Match what you found against the table below.

**New to PowerShell, or stuck on a command?** [[Survival kit]] has the basics, [[Finding commands and objects]] shows how to work out any command yourself, and [[Getting help - cmd vs PowerShell]] explains the two shells.

## A 10-minute manual pass (copy into a shell)

One block that covers the quickest checks. It is read only: it changes nothing.

```powershell
whoami /all
Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion' | Select-Object ProductName, CurrentBuild, UBR
Get-LocalGroupMember Administrators
cmdkey /list
Get-Content (Get-PSReadLineOption).HistorySavePath -ErrorAction SilentlyContinue
Get-CimInstance Win32_Service | Where-Object { $_.PathName -notlike '*\Windows\*' } | Select-Object Name, StartName, StartMode, PathName
Get-ScheduledTask | Where-Object { $_.TaskPath -notlike '\Microsoft\*' } | Select-Object TaskName, @{N='RunAs';E={$_.Principal.UserId}}, @{N='Action';E={$_.Actions.Execute}}
Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Run'
Get-ItemProperty 'HKLM:\SOFTWARE\Policies\Microsoft\Windows\Installer','HKCU:\SOFTWARE\Policies\Microsoft\Windows\Installer' -ErrorAction SilentlyContinue
Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon' | Select-Object DefaultUserName, DefaultPassword
Get-NetTCPConnection -State Listen | Select-Object LocalAddress, LocalPort, @{N='Process';E={(Get-Process -Id $_.OwningProcess).ProcessName}} | Sort-Object LocalPort
Get-MpComputerStatus | Select-Object RealTimeProtectionEnabled
$ExecutionContext.SessionState.LanguageMode
```

Then confirm each lead with the full commands in its note, and run an automated tool ([[File transfer and execution]]) to catch what you missed.

## What I found, and what it means

Work down this table after enumeration. Each row is: what you saw, what it means, how to confirm it, and the note with the commands.

| If you see | It means | Confirm with | Note |
| --- | --- | --- | --- |
| `SeImpersonatePrivilege` or `SeAssignPrimaryTokenPrivilege` (even Disabled) | token impersonation to SYSTEM (Potato family, PrintSpoofer) | `whoami /priv`; check OS build for which tool works | [[Users SIDs privileges UAC]] |
| `SeBackupPrivilege` / `SeRestorePrivilege` | read or write any file | copy `SAM` + `SYSTEM` hives, dump hashes offline | [[Users SIDs privileges UAC]], [[Credential hunting]] |
| `SeDebugPrivilege` | open any process | dump LSASS, migrate into a SYSTEM process | [[Users SIDs privileges UAC]] |
| `SeTakeOwnershipPrivilege` | take any file | `takeown`, then `icacls /grant` | [[Users SIDs privileges UAC]], [[Permissions and ACLs]] |
| Member of Administrators at Medium integrity | UAC is the only barrier | `whoami /groups` Mandatory Label; UAC registry values | [[Users SIDs privileges UAC]] |
| Member of Backup / Server / Print Operators, DnsAdmins | group-specific privesc | `whoami /groups` | [[Users SIDs privileges UAC]] |
| Service running as `LocalSystem` with a writable binary | replace the binary, restart | `icacls <exe>`, `StartMode`, `sc.exe qc` | [[Processes services tasks]], [[Permissions and ACLs]] |
| Unquoted service path with spaces + writable earlier folder | drop a binary in that folder | unquoted-path filter + `icacls <folder>` | [[Processes services tasks]], [[Permissions and ACLs]] |
| Service you can reconfigure | change `binPath` / `ImagePath` | `sc.exe sdshow`, `accesschk`, registry key ACL | [[Processes services tasks]], [[Registry]] |
| Writable service registry key | change `ImagePath` | `Get-Acl HKLM:\SYSTEM\CurrentControlSet\Services\<svc>` | [[Registry]] |
| Scheduled task as SYSTEM/admin calling a writable script or binary | edit the script | `Get-ScheduledTask` actions + `icacls` | [[Processes services tasks]], [[Permissions and ACLs]] |
| HKLM Run entry pointing to a writable file | runs as the next user to log on (an admin) | Run keys + `icacls` | [[Registry]], [[Permissions and ACLs]] |
| Writable folder in the Machine PATH | DLL or binary hijack | PATH loop + `icacls` | [[Situational awareness]], [[Permissions and ACLs]] |
| `AlwaysInstallElevated = 1` in HKLM **and** HKCU | any `.msi` installs as SYSTEM | both registry values | [[Registry]] |
| Autologon `DefaultPassword` in Winlogon | plain-text password | Winlogon key | [[Registry]], [[Credential hunting]] |
| Password in PowerShell history, unattend, config, script | log in as that user | file search, `cmdkey /list` | [[Credential hunting]] |
| `cmdkey /list` shows an admin credential | `runas /savecred` | `cmdkey /list` | [[Credential hunting]] |
| Readable `SAM`/`SYSTEM` backups | extract hashes offline | `icacls`, `RegBack`, `repair` folders | [[Credential hunting]] |
| Old build / low UBR | kernel or component CVE | `CurrentBuild` + `UBR`, exploit suggester | [[Situational awareness]], [[Installed software and patches]] |
| Old third-party software running as a service | public CVE for that version | Uninstall keys, service list | [[Installed software and patches]] |
| Service listening on `127.0.0.1` only | local attack surface (web panel, database) | `Get-NetTCPConnection -State Listen` + process name | [[Ports and firewall]] |
| Second network or route to another subnet | pivot | `Get-NetIPConfiguration`, `Get-NetRoute` | [[Networking]] |
| WinRM 5985 / RDP 3389 open + found credentials | log in as that user | listening ports, `Test-NetConnection` | [[Ports and firewall]] |
| Defender off or writable exclusion folder | tools can run | `Get-MpComputerStatus` | [[Defences and restrictions]] |
| Readable transcription folder | other users’ full sessions | logging registry keys | [[Defences and restrictions]] |

## Notation and safety

- `<Name>` means replace it with your own value. `# comment` explains the line above or beside it.
- Practise read-only commands freely. Make changes only to test objects you created, and clean them up.
- Never edit ACLs on `C:\` or system folders, never write to `HKLM`, and never set `Machine`-scope environment variables.
- Back up anything before you change it (for example `PATH`), and print a new value before you save it.
- Only test ports, scans and transfers on machines you own or are authorised to test.

Adding or changing a note: [[Vault rules]].

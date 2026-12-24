---
title: Findings checklist
aliases: [checklist, privesc checklist, what next]
area: windows
type: reference
source: CPTS Windows PrivEsc module; personal field notes
updated: 2026-12-24
tags: [windows, enumeration]
---
# Findings checklist

You saw something odd. Find it here: what it means, how to confirm it, and the note with the commands.

## Users and privileges

| If you see | It means | Confirm with | Note |
| --- | --- | --- | --- |
| `SeImpersonatePrivilege` or `SeAssignPrimaryTokenPrivilege` (even Disabled) | token impersonation to SYSTEM (Potato family, PrintSpoofer) | `whoami /priv`; check OS build for which tool works | [Token and privileges](../02%20System%20and%20Users/Token%20and%20privileges.md) |
| `SeBackupPrivilege` / `SeRestorePrivilege` | read or write any file | copy `SAM` + `SYSTEM` hives, dump hashes offline | [Token and privileges](../02%20System%20and%20Users/Token%20and%20privileges.md), [Searching files for passwords](../05%20Credentials/Searching%20files%20for%20passwords.md) |
| `SeDebugPrivilege` | open any process | dump LSASS, migrate into a SYSTEM process | [Token and privileges](../02%20System%20and%20Users/Token%20and%20privileges.md) |
| `SeTakeOwnershipPrivilege` | take any file | `takeown`, then `icacls /grant` | [Token and privileges](../02%20System%20and%20Users/Token%20and%20privileges.md), [Permissions and ACLs](../04%20Permissions%20and%20Registry/Permissions%20and%20ACLs.md) |
| Member of Administrators at Medium integrity | UAC is the only barrier | `whoami /groups` Mandatory Label; UAC registry values | [UAC and integrity levels](../02%20System%20and%20Users/UAC%20and%20integrity%20levels.md) |
| Member of Backup / Server / Print Operators, DnsAdmins | group-specific privesc | `whoami /groups` | [Users and groups](../02%20System%20and%20Users/Users%20and%20groups.md) |

## Services, tasks and files

| If you see | It means | Confirm with | Note |
| --- | --- | --- | --- |
| Service running as `LocalSystem` with a writable binary | replace the binary, restart | `icacls <exe>`, `StartMode`, `sc.exe qc` | [Services](../03%20Programs%20and%20Services/Services.md), [Finding writable files](../04%20Permissions%20and%20Registry/Finding%20writable%20files.md) |
| Unquoted service path with spaces + writable earlier folder | drop a binary in that folder | unquoted-path filter + `icacls <folder>` | [Services](../03%20Programs%20and%20Services/Services.md), [Finding writable files](../04%20Permissions%20and%20Registry/Finding%20writable%20files.md) |
| Service you can reconfigure | change `binPath` / `ImagePath` | `sc.exe sdshow`, `accesschk`, registry key ACL | [Services](../03%20Programs%20and%20Services/Services.md), [Registry privesc checks](../04%20Permissions%20and%20Registry/Registry%20privesc%20checks.md) |
| Writable service registry key | change `ImagePath` | `Get-Acl HKLM:\SYSTEM\CurrentControlSet\Services\<svc>` | [Registry privesc checks](../04%20Permissions%20and%20Registry/Registry%20privesc%20checks.md) |
| Scheduled task as SYSTEM/admin calling a writable script or binary | edit the script | `Get-ScheduledTask` actions + `icacls` | [Tasks and autostart](../03%20Programs%20and%20Services/Tasks%20and%20autostart.md), [Finding writable files](../04%20Permissions%20and%20Registry/Finding%20writable%20files.md) |
| HKLM Run entry pointing to a writable file | runs as the next user to log on (an admin) | Run keys + `icacls` | [Registry privesc checks](../04%20Permissions%20and%20Registry/Registry%20privesc%20checks.md), [Finding writable files](../04%20Permissions%20and%20Registry/Finding%20writable%20files.md) |
| Writable folder in the Machine PATH | DLL or binary hijack | PATH loop + `icacls` | [Situational awareness](../02%20System%20and%20Users/Situational%20awareness.md), [Finding writable files](../04%20Permissions%20and%20Registry/Finding%20writable%20files.md) |
| `AlwaysInstallElevated = 1` in HKLM **and** HKCU | any `.msi` installs as SYSTEM | both registry values | [Registry privesc checks](../04%20Permissions%20and%20Registry/Registry%20privesc%20checks.md) |

## Passwords

| If you see | It means | Confirm with | Note |
| --- | --- | --- | --- |
| Autologon `DefaultPassword` in Winlogon | plain-text password | Winlogon key | [Registry privesc checks](../04%20Permissions%20and%20Registry/Registry%20privesc%20checks.md) |
| Password in PowerShell history, unattend, config, script | log in as that user | file search, `cmdkey /list` | [Credential hunting](../05%20Credentials/Credential%20hunting.md), [Searching files for passwords](../05%20Credentials/Searching%20files%20for%20passwords.md) |
| `cmdkey /list` shows an admin credential | `runas /savecred` | `cmdkey /list` | [Credential hunting](../05%20Credentials/Credential%20hunting.md) |
| Readable `SAM`/`SYSTEM` backups | extract hashes offline | `icacls`, `RegBack`, `repair` folders | [Searching files for passwords](../05%20Credentials/Searching%20files%20for%20passwords.md) |

## Software and patches

| If you see | It means | Confirm with | Note |
| --- | --- | --- | --- |
| Old build / low UBR | kernel or component CVE | `CurrentBuild` + `UBR`, exploit suggester | [Situational awareness](../02%20System%20and%20Users/Situational%20awareness.md), [Patches and drivers](../03%20Programs%20and%20Services/Patches%20and%20drivers.md) |
| Old third-party software running as a service | public CVE for that version | Uninstall keys, service list | [Installed software](../03%20Programs%20and%20Services/Installed%20software.md) |

## Network and defences

| If you see | It means | Confirm with | Note |
| --- | --- | --- | --- |
| Service listening on `127.0.0.1` only | local attack surface (web panel, database) | `Get-NetTCPConnection -State Listen` + process name | [Listening ports](../06%20Network/Listening%20ports.md) |
| `PartOfDomain = True` | the box is in a domain, so there is much more to read | `$env:USERDNSDOMAIN` | [AD Index](../08%20Active%20Directory/AD%20Index.md) |
| Second network or route to another subnet | pivot | `Get-NetIPConfiguration`, `Get-NetRoute` | [Networks and routes](../06%20Network/Networks%20and%20routes.md) |
| WinRM 5985 / RDP 3389 open + found credentials | log in as that user | listening ports, `Test-NetConnection` | [Listening ports](../06%20Network/Listening%20ports.md), [Using a found password](../05%20Credentials/Using%20a%20found%20password.md) |
| Defender off or writable exclusion folder | tools can run | `Get-MpComputerStatus` | [Antivirus and AppLocker](../07%20Defences%20and%20Tools/Antivirus%20and%20AppLocker.md) |
| Readable transcription folder | other users’ full sessions | logging registry keys | [PowerShell limits and logging](../07%20Defences%20and%20Tools/PowerShell%20limits%20and%20logging.md) |

---
back to [00 Index](../00%20Index.md)

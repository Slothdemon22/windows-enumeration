---
title: Services
aliases: [sc qc, unquoted service path, binpath, win32_service]
area: windows
type: enumeration
source: CPTS Windows PrivEsc module; personal field notes
updated: 2026-12-24
tags: [windows, enumeration, services]
---
# Services

Anything that runs as SYSTEM or another admin, but loads a file or setting **you can change**, is a privesc. This note finds what runs and as whom; [[Finding writable files]] checks whether you can change it.

## List the services

Background programs Windows starts for you, often as SYSTEM. You want the account, the binary path and the start mode.

```powershell
Get-Service | Where-Object Status -eq Running
Get-CimInstance Win32_Service |
  Select-Object Name, DisplayName, State, StartMode, StartName, PathName |
  Sort-Object StartName
```

| Property | Meaning |
| --- | --- |
| `StartName` | account it runs as: `LocalSystem` = SYSTEM; `NT AUTHORITY\LocalService` / `NetworkService` = lower; a named user = that user’s rights |
| `PathName` | the binary and its arguments: the file you want to control |
| `StartMode` | `Auto` starts at boot; `Manual` needs a start; `Disabled` won’t run |
| `State` | `Running` / `Stopped` |

## Third-party services only

This skips Windows’ own services. What is left is where most findings are.

```powershell
Get-CimInstance Win32_Service |
  Where-Object { $_.PathName -notlike '*\Windows\*' } |
  Select-Object Name, StartName, StartMode, PathName
```

## Unquoted service paths

A path with spaces and no quotes makes Windows try each prefix as a program.

```powershell
Get-CimInstance Win32_Service |
  Where-Object { $_.PathName -notlike '"*' -and $_.PathName -like '* *' -and $_.PathName -notlike '*\Windows\*' } |
  Select-Object Name, StartName, PathName
```

For `C:\Program Files\My App\svc.exe`, Windows tries `C:\Program.exe`, then `C:\Program Files\My.exe`, then the real file. If you can write to one of those folders, your file runs as the service account.

## Can I reconfigure or restart it?

A service has its own permissions, separate from its file. If you may change its config, you decide what it runs.

```powershell
sc.exe qc <service>                 # config: binary path, start type, account
sc.exe sdshow <service>             # security descriptor in SDDL
Get-Acl HKLM:\SYSTEM\CurrentControlSet\Services\<service> | Format-List   # can I edit its registry key?
accesschk.exe /accepteula -nobanner -ucv <service>     # Sysinternals: the same rights in words
accesschk.exe /accepteula -nobanner -uwcv Users *      # every service that normal users can change
SharpUp.exe audit                   # GhostPack: checks all services at once
```

`sdshow` prints one `(A;;rights;;;who)` block per account. Look for `AU` (Authenticated Users), `BU` (Users) or `WD` (Everyone) with one of these:

| In SDDL | In accesschk | Means |
| --- | --- | --- |
| `DC` | `SERVICE_CHANGE_CONFIG` | can change the program it runs |
| `RP` / `WP` | `SERVICE_START` / `SERVICE_STOP` | can start / stop it |
| `WD` / `WO` inside the rights | `WRITE_DAC` / `WRITE_OWNER` | can give themselves the rest |
| all of them | `SERVICE_ALL_ACCESS` | everything |

## What a finding looks like

```
Name       StartName    StartMode  PathName
BackupSvc  LocalSystem  Auto       C:\Program Files\Backup Tool\backup.exe
```

It runs as SYSTEM, starts at boot, and the path has spaces and no quotes. Next step: can I write to the folder?

## What’s interesting

- A service or task running as `LocalSystem` whose binary, folder or script **you can write** (check with [[Finding writable files]]).
- Unquoted paths with spaces where you can write to an earlier folder.
- A service whose config or registry key you can change, or one you can restart.
- Third-party services from vendors (peripheral tools, VPNs, updaters): they often run as SYSTEM and are less hardened.

## Common mistakes

- Using `sc` instead of `sc.exe`. In PowerShell `sc` is an alias for `Set-Content`.
- Stopping at an unquoted path. It is only a finding if you can write to one of the earlier folders.
- Finding a writable service binary but no way to restart the service: check `StartMode` (Auto = a reboot works) and your rights to start or stop it.

---
→ attack: [[Windows-Weak-Service-Permissions]]  
see also: [[Finding writable files]] · [[Registry privesc checks]] · [[Tasks and autostart]]  
back to [[00 Index]]

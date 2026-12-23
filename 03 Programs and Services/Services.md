---
title: Services
area: windows
type: enumeration
source: CPTS Windows PrivEsc module; personal field notes
updated: 2026-12-24
tags: [windows, enumeration, services]
---
# Services

Anything that runs as SYSTEM or another admin, but loads a file or setting **you can change**, is a privesc. This note finds what runs and as whom; [[Finding writable files]] checks whether you can change it.

## Services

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

**Third-party services only** (skip Windows’ own):

```powershell
Get-CimInstance Win32_Service |
  Where-Object { $_.PathName -notlike '*\Windows\*' } |
  Select-Object Name, StartName, StartMode, PathName
```

**Unquoted service paths:** a path with spaces and no quotes makes Windows try each prefix as a program.

```powershell
Get-CimInstance Win32_Service |
  Where-Object { $_.PathName -notlike '"*' -and $_.PathName -like '* *' -and $_.PathName -notlike '*\Windows\*' } |
  Select-Object Name, StartName, PathName
```

For `C:\Program Files\My App\svc.exe`, Windows tries `C:\Program.exe`, then `C:\Program Files\My.exe`, then the real file. If you can write to one of those folders, your file runs as the service account.

**Service permissions (can I reconfigure or restart it?):**

```powershell
sc.exe qc <service>                 # config: binary path, start type, account
sc.exe sdshow <service>             # security descriptor in SDDL
Get-Acl HKLM:\SYSTEM\CurrentControlSet\Services\<service> | Format-List   # can I edit its registry key?
```

In SDDL, look for an `(A;;...;;;AU)`, `;;;BU` (Users) or `;;;WD` (Everyone) entry containing `RP` (start), `WP` (stop) or `DC` (change config). Tools like `accesschk.exe -uwcqv <service>` (Sysinternals) make this readable: each account is listed with its service rights — `SERVICE_CHANGE_CONFIG` (edit the binary path), `SERVICE_START` / `SERVICE_STOP` (restart it) and `SERVICE_ALL_ACCESS` are the dangerous ones for a low-privilege group. `SharpUp.exe audit` (GhostPack) scans every service for these at once and flags the writable ones. Use `sc.exe`, not `sc`: in PowerShell `sc` is an alias for `Set-Content`.

## What’s interesting

- A service or task running as `LocalSystem` whose binary, folder or script **you can write** (check with [[Finding writable files]]).
- Unquoted paths with spaces where you can write to an earlier folder.
- A service whose config or registry key you can change, or one you can restart.
- Third-party services from vendors (peripheral tools, VPNs, updaters): they often run as SYSTEM and are less hardened.

## Common mistakes

- Using `sc` instead of `sc.exe`.
- Finding a writable service binary but no way to restart the service: check `StartMode` (Auto = a reboot works) and your rights to start or stop it.

---
→ attack: [[CPTS/40-PrivEsc/Windows-Weak-Service-Permissions|Windows-Weak-Service-Permissions]]  
see also: [[Finding writable files]] · [[Registry privesc checks]] · [[Tasks and autostart]]  
back to [[00 Index]]

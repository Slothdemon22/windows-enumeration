---
title: Processes services tasks
area: windows
type: enumeration
source: CPTS Windows PrivEsc module; personal field notes
updated: 2026-12-24
tags: [windows, enumeration, services]
---
# Processes services tasks

Anything that runs as SYSTEM or another admin, but loads a file or setting **you can change**, is a privesc. This section finds what runs and as whom; [[Permissions and ACLs]] checks whether you can change it.

## Processes

Programs running right now. Look for ones owned by SYSTEM or another user, and for passwords in command lines.

```powershell
Get-Process | Sort-Object CPU -Descending | Select-Object -First 20 Name, Id, CPU, Path
Get-Process -IncludeUserName | Select-Object Name, Id, UserName     # needs an elevated shell
Get-CimInstance Win32_Process |
  Select-Object Name, ProcessId, ParentProcessId, ExecutablePath, CommandLine     # command lines can hold passwords
Get-CimInstance Win32_Process -Filter "ProcessId=1580" | Invoke-CimMethod -MethodName GetOwner     # owner of one process
tasklist /v                    # old tool: shows the user for each process
tasklist /svc                  # which services live in each svchost.exe
```

PID `4` is `System` (the kernel). `svchost.exe` hosts many services; use `tasklist /svc` to see which.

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

## Scheduled tasks

Programs Windows runs at a set time or event. A task that runs as SYSTEM and calls a script you can edit is a win.

```powershell
Get-ScheduledTask | Where-Object State -ne Disabled |
  Select-Object TaskPath, TaskName, State,
    @{N='RunAs';  E={ $_.Principal.UserId }},
    @{N='Action'; E={ ($_.Actions | ForEach-Object { "$($_.Execute) $($_.Arguments)" }) -join '; ' }}
Get-ScheduledTask -TaskName <name> | Get-ScheduledTaskInfo     # last and next run times
schtasks /query /fo LIST /v                                     # old tool, very detailed
```

Skip tasks under `\Microsoft\`, they’re Windows’ own. Focus on custom tasks running as `SYSTEM` or an admin that call a script or binary.

## Autostart locations (overview)

Every place Windows looks for things to start by itself, at boot or at logon.

| Where | Runs when | Details |
| --- | --- | --- |
| `HKLM\...\CurrentVersion\Run`, `RunOnce` | any user logs on | [[Registry]] |
| `HKCU\...\CurrentVersion\Run` | that user logs on | [[Registry]] |
| Startup folders | logon | `C:\ProgramData\Microsoft\Windows\Start Menu\Programs\StartUp`, `$env:APPDATA\Microsoft\Windows\Start Menu\Programs\Startup` |
| Services | boot or start | above |
| Scheduled tasks | trigger time or event | above |

```powershell
Get-CimInstance Win32_StartupCommand | Select-Object Name, Command, Location, User
```

## What’s interesting

- A service or task running as `LocalSystem` whose binary, folder or script **you can write** (check with [[Permissions and ACLs]]).
- Unquoted paths with spaces where you can write to an earlier folder.
- A service whose config or registry key you can change, or one you can restart.
- Credentials in process command lines or task arguments.
- Third-party services from vendors (peripheral tools, VPNs, updaters): they often run as SYSTEM and are less hardened.
- A HKLM Run entry pointing into a user-writable folder: it runs for every user who logs on, including admins.

## Common mistakes

- Using `sc` instead of `sc.exe`.
- Running `Get-Process -IncludeUserName` without elevation and assuming the empty column means no owner.
- Finding a writable service binary but no way to restart the service: check `StartMode` (Auto = a reboot works) and your rights to start or stop it.

---
→ attack: [[CPTS/40-PrivEsc/Windows-Weak-Service-Permissions|Windows-Weak-Service-Permissions]] · [[CPTS/40-PrivEsc/Windows-Misc-Techniques|Windows-Misc-Techniques]]  
see also: [[Named pipes]] · [[Permissions and ACLs]] · [[Registry]]  
back to [[00 Index]]

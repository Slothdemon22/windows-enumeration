---
title: Tasks and autostart
aliases: [schtasks, scheduled tasks, startup, cron for windows]
area: windows
type: enumeration
source: CPTS Windows PrivEsc module; personal field notes
updated: 2026-12-24
tags: [windows, enumeration]
---
# Tasks and autostart

Windows starts some programs by itself, on a schedule or at logon. If one runs as an admin and you can edit its file, your code runs as that admin.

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
| `HKLM\...\CurrentVersion\Run`, `RunOnce` | any user logs on | [[Registry privesc checks]] |
| `HKCU\...\CurrentVersion\Run` | that user logs on | [[Registry privesc checks]] |
| Startup folders | logon | `C:\ProgramData\Microsoft\Windows\Start Menu\Programs\StartUp`, `$env:APPDATA\Microsoft\Windows\Start Menu\Programs\Startup` |
| Services | boot or start | [[Services]] |
| Scheduled tasks | trigger time or event | first section of this note |

```powershell
Get-CimInstance Win32_StartupCommand | Select-Object Name, Command, Location, User
```

## What’s interesting

- A HKLM Run entry pointing into a user-writable folder: it runs for every user who logs on, including admins.
- A task that runs a script from a folder like `C:\Scripts` that you can write to.
- Hints of a task you can’t see: a log file that changes every few minutes, or a script folder with fresh dates.

## Common mistakes

- Thinking the list is complete. A normal user doesn’t see every task, so a missing one may still exist.
- Checking the program and not its arguments. In `powershell.exe -File C:\Scripts\backup.ps1`, the script is what matters.

---
→ attack: [[Windows-Misc-Techniques]] · [[Windows-Weak-Service-Permissions]]  
see also: [[Services]] · [[Finding writable files]] · [[Registry privesc checks]]  
back to [[00 Index]]

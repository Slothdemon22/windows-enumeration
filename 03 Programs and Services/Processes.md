---
title: Processes
area: windows
type: enumeration
source: CPTS Windows PrivEsc module; personal field notes
updated: 2026-12-24
tags: [windows, enumeration]
---
# Processes

A program running as SYSTEM or another user is a target, and its command line may hold a password. This note lists what is running and who owns it.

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

## What’s interesting

- Credentials in process command lines or task arguments.

## Common mistakes

- Running `Get-Process -IncludeUserName` without elevation and assuming the empty column means no owner.

---
→ attack: [[CPTS/40-PrivEsc/Windows-Interacting-With-Users|Windows-Interacting-With-Users]]  
see also: [[Services]] · [[Token and privileges]]  
back to [[00 Index]]

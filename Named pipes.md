---
title: Named pipes
area: windows
type: enumeration
source: CPTS Windows PrivEsc module; personal field notes
updated: 2026-12-24
tags: [windows, enumeration, pipes, tokens]
---
# Named pipes

A named pipe is an in-memory channel two processes use to talk, exposed under `\\.\pipe\<name>`. It behaves like a file: it has a name and a DACL saying who may read, write or change it. That DACL is why pipes matter. A SYSTEM service often creates a pipe that a lower-privileged process may connect to; if you can talk to it (or, with `SeImpersonate`, make the service connect to **you**), the service's token comes into reach. Enumeration is just: list the pipes, then read the permissions.

```powershell
Get-ChildItem \\.\pipe\                 # list every open pipe (it is a path, so no -Path needed)
(Get-ChildItem \\.\pipe\).Count         # how many
Get-ChildItem \\.\pipe\ | Where-Object Name -like '*sql*'
```

`Get-Acl` cannot read a pipe (`Cannot find path`), so use Sysinternals `accesschk.exe` (not built in — copy it over with [[File transfer and execution]]):

```cmd
REM -v = verbose: every account and its exact rights
accesschk.exe /accepteula \\.\pipe\<name> -v
REM Sysinternals: pipes + instance counts
pipelist.exe /accepteula
```

In the `accesschk` output, each account line (`RW Everyone`, `RW BUILTIN\Users`) is followed by the exact rights (`FILE_READ_DATA`, `FILE_WRITE_DATA`, `WRITE_DAC`). The abuse itself is in the CPTS vault (link at the bottom).

## What’s interesting

- A low-privilege group holding `WRITE_DAC` or `FILE_ALL_ACCESS` on a pipe owned by a service.
- You hold `SeImpersonatePrivilege` and can make a service connect to **your** pipe.

## Common mistakes

- Using `Get-Acl` on a pipe: it fails with `Cannot find path`. Use `accesschk.exe`.

---
→ attack: [[CPTS/40-PrivEsc/Windows-SeImpersonate-Potatoes|Windows-SeImpersonate-Potatoes]]  
see also: [[Users SIDs privileges UAC]] · [[Processes services tasks]]  
back to [[00 Index]]

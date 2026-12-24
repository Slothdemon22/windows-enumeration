---
title: Named pipes
aliases: [pipes, pipelist, accesschk pipe]
area: windows
type: enumeration
source: CPTS Windows PrivEsc module; personal field notes
updated: 2026-12-24
tags: [windows, enumeration, pipes, tokens]
---
# Named pipes

A named pipe is a channel two programs use to talk to each other. It has a name, `\\.\pipe\<name>`, and a list of who may use it, just like a file. SYSTEM services open pipes that normal users can connect to, and a pipe with loose permissions can lead to the service’s rights.

## List the pipes

It is a path, so the normal file command works.

```powershell
Get-ChildItem \\.\pipe\                 # list every open pipe
(Get-ChildItem \\.\pipe\).Count         # how many
Get-ChildItem \\.\pipe\ | Where-Object Name -like '*sql*'
```

## Who may use a pipe?

`Get-Acl` can’t read pipes, so use `accesschk.exe` from Sysinternals. It is not built in: copy it over with [[File transfer]].

```cmd
REM -v = verbose: every account and its exact rights
accesschk.exe /accepteula \\.\pipe\<name> -v
REM only pipes that Everyone can write to
accesschk.exe /accepteula -nobanner -uw Everyone \pipe\*
REM Sysinternals: pipes + instance counts
pipelist.exe /accepteula
```

## What a finding looks like

```
\\.\Pipe\VendorAgent
  RW Everyone
        FILE_ALL_ACCESS        <- finding: anyone may do anything
  RW NT AUTHORITY\SYSTEM
        FILE_ALL_ACCESS        <- normal
```

## What’s interesting

- A low-privilege group holding `WRITE_DAC` or `FILE_ALL_ACCESS` on a pipe owned by a service.
- You hold `SeImpersonatePrivilege` and can make a service connect to **your** pipe.

## Common mistakes

- Reporting every pipe that says `RW Everyone`. Many are meant to be open. Look for full access or `WRITE_DAC`, on a pipe that belongs to a third-party service.
- Using `Get-Acl` on a pipe: it fails with `Cannot find path`. Use `accesschk.exe`.

---
→ attack: [[Windows-SeImpersonate-Potatoes]]  
see also: [[Token and privileges]] · [[Services]]  
back to [[00 Index]]

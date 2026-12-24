---
title: First pass commands
aliases: [quick enum, cheatsheet, start]
area: windows
type: reference
source: CPTS Windows PrivEsc module; personal field notes
updated: 2026-12-24
tags: [windows, enumeration]
---
# First pass commands

One block to paste as soon as you have a PowerShell window (in cmd, type `powershell` first). It covers the quickest checks in about 10 minutes, and it is read only: it changes nothing.

```powershell
whoami /all
$env:USERDNSDOMAIN                                    # not empty = domain box, see AD Index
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

Match what you see against the [Findings checklist](Findings%20checklist.md). Then confirm each lead with the full commands in its note, and run an automated tool ([Enumeration tools](../07%20Defences%20and%20Tools/Enumeration%20tools.md)) to catch what you missed.

---
back to [00 Index](../00%20Index.md)

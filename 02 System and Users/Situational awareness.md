---
title: Situational awareness
aliases: [systeminfo, os version, build number, ubr, path]
area: windows
type: enumeration
source: CPTS Windows PrivEsc module; personal field notes
updated: 2026-12-24
tags: [windows, enumeration]
---
# Situational awareness

First five minutes on any box: who you are, which OS and patch level, 32 or 64-bit, domain or standalone. These answers decide which privesc paths are even possible.

## Identity and host

Which account you landed on, which machine this is, and whether it belongs to a domain.

```powershell
whoami                                   # DOMAIN\user or HOST\user
hostname
$env:USERNAME; $env:USERDOMAIN; $env:COMPUTERNAME
[Environment]::Is64BitOperatingSystem    # True/False
[Environment]::Is64BitProcess            # False on a 64-bit OS = you're in a 32-bit shell
(Get-CimInstance Win32_ComputerSystem) | Select-Object Name, Domain, PartOfDomain, Manufacturer, Model
```

## OS, build and patch level

The build and patch number decide which public exploits can work here.

```powershell
Get-CimInstance Win32_OperatingSystem | Select-Object Caption, Version, BuildNumber, OSArchitecture, InstallDate, LastBootUpTime
Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion' |
  Select-Object ProductName, DisplayVersion, CurrentBuild, UBR, EditionID
systeminfo                                # text, but one command; good to copy off the box
Get-HotFix | Sort-Object InstalledOn -Descending   # installed updates (incomplete, see below)
```

| Field | Meaning |
| --- | --- |
| `CurrentBuild` | major build, see the next table |
| `UBR` | Update Build Revision: `26200.8457` means build 26200 at patch 8457. Higher = more recent patches. |
| `ProductName` | can be wrong: Windows 11 often still says “Windows 10”. Trust the build number. |
| `LastBootUpTime` | a box not rebooted for months probably missed updates |

| Build | Windows |
| --- | --- |
| 14393 | Server 2016 |
| 17763 | Server 2019 |
| 19045 | Windows 10 22H2 |
| 20348 | Server 2022 |
| 22631 | Windows 11 23H2 |
| 26100 | Windows 11 24H2, Server 2025 |
| 26200 | Windows 11 25H2 |

**Why UBR beats `Get-HotFix`:** cumulative updates often don’t show in `Get-HotFix`. Build + UBR tells you the actual patch level, which you compare against a CVE’s “fixed in” build.

## Environment variables and PATH

Settings every program inherits. `PATH` is the list of folders Windows searches for a program, so a writable folder in it is a finding.

```powershell
Get-ChildItem Env:                                    # every variable for this process
$env:PATH -split ';'                                  # one entry per line, searched top to bottom
[Environment]::GetEnvironmentVariable('Path','Machine') -split ';'
[Environment]::GetEnvironmentVariable('Path','User')    -split ';'
$env:PATHEXT                                          # extensions tried for bare command names
```

| Scope | Stored in | Who can change it |
| --- | --- | --- |
| Process | memory of that program, copied at start | that program |
| User | `HKCU:\Environment` | the user |
| Machine | `HKLM:\SYSTEM\CurrentControlSet\Control\Session Manager\Environment` | admins |

A new process gets **Machine PATH + User PATH**. Already-open windows keep their old copy.

## Other quick checks

Drives, odd folders and other users’ profiles. This is where the non-standard things show up.

```powershell
Get-PSDrive                                       # drives, including registry (HKLM:, HKCU:) and Env:
Get-CimInstance Win32_LogicalDisk | Select-Object DeviceID, VolumeName, Size, FreeSpace
Get-ChildItem C:\ -Force                           # odd top-level folders: C:\backup, C:\inetpub, C:\scripts
Get-ChildItem C:\Users -Force                      # other user profiles = other accounts to target
```

## What’s interesting

- An old build or low UBR: look up kernel and service CVEs for that exact build.
- A **writable folder in the Machine PATH**, especially before `System32`: DLL or binary hijacking (check with [[Finding writable files]]).
- Domain-joined (`PartOfDomain = True`): domain credentials and services may be in play. Continue with [[AD Index]].
- Non-default folders on `C:\`: scripts, backups and configs often contain passwords.
- A 32-bit shell on a 64-bit OS: some registry keys and `System32` look different (WOW64 redirection). Use `C:\Windows\Sysnative\WindowsPowerShell\v1.0\powershell.exe` to get a 64-bit shell.

## Common mistakes

- Trusting `ProductName` instead of the build number.
- Trusting `Get-HotFix` alone to decide a box is unpatched.
- Editing `PATH` without backing it up first, or writing `Machine` scope.

---
→ attack: [[Windows-Kernel-and-OS-CVEs]]  
see also: [[Token and privileges]] · [[Patches and drivers]] · [[Finding writable files]]  
back to [[00 Index]]

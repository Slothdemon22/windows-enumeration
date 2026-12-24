---
title: Patches and drivers
aliases: [hotfix, wes-ng, wsus, kernel, missing updates]
area: windows
type: enumeration
source: CPTS Windows PrivEsc module; personal field notes
updated: 2026-12-24
tags: [windows, enumeration]
---
# Patches and drivers

A missing Windows update or an old third-party driver can be a known way to SYSTEM. This note gets the exact patch level and driver list, so you can compare them with public CVEs.

## Patches

Which updates are on the box, and so which known bugs are still open.

```powershell
Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion' | Select-Object CurrentBuild, UBR
Get-HotFix | Sort-Object InstalledOn -Descending | Select-Object -First 10 HotFixID, Description, InstalledOn
wmic qfe list brief                  # old tool, removed on newer Windows
```

Compare **build.UBR** with the “fixed in” version of a CVE. [[Situational awareness]] explains both numbers.

**Let a tool compare for you.** WES-NG works on a saved `systeminfo`, so nothing runs on the target except one built-in command.

```powershell
systeminfo > C:\Users\Public\systeminfo.txt        # on the target, then copy it to your own machine
```

```bash
wes.py --update                 # get the latest vulnerability list
wes.py systeminfo.txt           # list what looks missing
```

`Watson` (C#) and `Sherlock` (PowerShell) do a similar check on the box itself, but both are old and miss newer CVEs.

## Updates over plain HTTP

Companies often run their own update server (WSUS). If the address starts with `http://`, someone on the same network can tamper with updates, and updates install as SYSTEM.

```powershell
Get-ItemProperty 'HKLM:\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate' -ErrorAction SilentlyContinue | Select-Object WUServer
Get-ItemProperty 'HKLM:\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate\AU' -ErrorAction SilentlyContinue | Select-Object UseWUServer
```

It counts only if `UseWUServer` is `1`. No output means the box does not use WSUS through policy.

## Drivers

Drivers run in the kernel, so a vulnerable one gives full control. Look for third-party names.

```powershell
Get-CimInstance Win32_SystemDriver | Where-Object State -eq Running |
  Select-Object Name, DisplayName, PathName | Sort-Object PathName
driverquery /v
```

Third-party drivers (outside `C:\Windows\System32\drivers` or from unusual vendors) may have known vulnerabilities.

## What’s interesting

- A low UBR or a long-unpatched box: kernel and Windows-component exploits come into play.
- `WUServer` with `http://` and `UseWUServer = 1`.
- A driver from a hardware or tuning tool: look its name and version up on `loldrivers.io`.

## Common mistakes

- Trusting a tool’s hit without reading the CVE. These tools compare patch lists, so a replaced update can look “missing” when it is not.
- Going for a kernel exploit first. It can crash the box, so check everything else before it.

---
→ attack: [[Windows-Kernel-and-OS-CVEs]]  
see also: [[Situational awareness]] · [[Installed software]]  
back to [[00 Index]]

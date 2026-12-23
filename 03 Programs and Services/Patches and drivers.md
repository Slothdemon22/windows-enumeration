---
title: Patches and drivers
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
Get-CimInstance Win32_QuickFixEngineering | Select-Object HotFixID, InstalledOn
wmic qfe list brief                  # old tool, removed on newer Windows
```

Compare **build.UBR** with a CVE’s “fixed in” version. Tools like Watson, WES-NG (run on `systeminfo` output off the box) or the module’s exploit-suggester do the matching for you.

`systeminfo` saved off the box and fed to **WES-NG** lists missing patches with nothing left on disk. **Sherlock** / **Watson** (PowerShell / C#) do the same check from inside the session. Confirm any hit against the CVE's own advisory before trusting it — these tools compare patch lists, so a superseded hotfix can read as "missing" when it is not.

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

---
→ attack: [[CPTS/40-PrivEsc/Windows-Kernel-and-OS-CVEs|Windows-Kernel-and-OS-CVEs]]  
see also: [[Situational awareness]] · [[Installed software]]  
back to [[00 Index]]

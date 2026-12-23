---
title: Installed software
area: windows
type: enumeration
source: CPTS Windows PrivEsc module; personal field notes
updated: 2026-12-24
tags: [windows, enumeration]
---
# Installed software

Old or third-party software is a common way in: a known CVE in an installed version, a service it runs as SYSTEM, or a writable install folder. List everything, then look up versions.

## Installed programs (registry, the reliable way)

Programs register under three Uninstall keys. Read all three.

| Key | Holds |
| --- | --- |
| `HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*` | 64-bit programs, all users |
| `HKLM:\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\*` | 32-bit programs, all users |
| `HKCU:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*` | per-user installs |

```powershell
Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*',
                 'HKLM:\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\*',
                 'HKCU:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*' -ErrorAction SilentlyContinue |
  Where-Object DisplayName |
  Select-Object DisplayName, DisplayVersion, Publisher, InstallDate, InstallLocation |
  Sort-Object DisplayName
```

Useful values: `DisplayName`, `DisplayVersion`, `Publisher`, `InstallDate` (text, `yyyyMMdd`), `InstallLocation`, `UninstallString`, `SystemComponent = 1` (hidden from Add/Remove Programs).

**Installed in a date range:**

```powershell
Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*',
                 'HKLM:\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\*',
                 'HKCU:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*' -ErrorAction SilentlyContinue |
  Where-Object InstallDate -like '202612*' |       # December 2026; InstallDate is text
  Select-Object DisplayName, DisplayVersion, InstallDate
```

## Other places software hides

Not every program registers itself. Check the install folders too.

```powershell
Get-ChildItem 'C:\Program Files', 'C:\Program Files (x86)' -Directory | Select-Object Name, LastWriteTime
Get-ChildItem C:\ProgramData -Directory -Force | Select-Object Name, LastWriteTime
Get-ChildItem "$env:LOCALAPPDATA\Programs" -Directory -ErrorAction SilentlyContinue
Get-AppxPackage | Select-Object Name, Version            # Store apps (rarely a privesc vector)
Get-Package -ErrorAction SilentlyContinue | Select-Object Name, Version, ProviderName
```

Folders without an Uninstall entry (copied tools, portable apps, custom scripts) are often the interesting ones.

## What’s interesting

- Old versions of anything that runs as a service: check the version for public CVEs.
- Third-party software that installs SYSTEM services (vendor tools, VPNs, backup agents, remote-support tools like TeamViewer).
- Install folders under `C:\` or `C:\ProgramData` with loose ACLs ([[Finding writable files]]).
- Software with stored credentials: database clients, FTP/SSH clients, password managers, browsers ([[Credential hunting]]).

## Common mistakes

- Reading only one Uninstall key and missing 32-bit or per-user programs.
- Treating a missing `InstallDate` as “not installed recently”: many installers don’t write it.
- Using `Win32_Product` to list software: it’s slow and can trigger repair of every MSI package. Use the registry instead.

---
→ attack: [[CPTS/40-PrivEsc/Windows-Vulnerable-Software|Windows-Vulnerable-Software]]  
see also: [[Services]] · [[Patches and drivers]]  
back to [[00 Index]]

---
title: Antivirus and AppLocker
aliases: [defender, applocker, wdac, mpcomputerstatus, credential guard]
area: windows
type: enumeration
source: CPTS Windows PrivEsc module; personal field notes
updated: 2026-12-24
tags: [windows, enumeration, applocker]
---
# Antivirus and AppLocker

Know what will stop you before you drop a tool: antivirus and application whitelisting here, PowerShell itself in [[PowerShell limits and logging]]. These checks decide which tools and techniques will work.

## Microsoft Defender

Windows’ built-in antivirus. Check if it is on and which folders it skips.

```powershell
Get-MpComputerStatus | Select-Object AMServiceEnabled, AntivirusEnabled, RealTimeProtectionEnabled, IsTamperProtected, AntivirusSignatureLastUpdated
Get-MpPreference | Select-Object ExclusionPath, ExclusionProcess, ExclusionExtension    # often hidden from non-admins
Get-MpThreatDetection | Select-Object InitialDetectionTime, ThreatID, Resources         # past detections
Get-CimInstance -Namespace root/SecurityCenter2 -ClassName AntiVirusProduct |
  Select-Object displayName, productState        # third-party AV (workstations only)
```

**Exclusion folders** are where tools won’t be scanned.

## AppLocker (which programs may run)

An allow-list that decides which programs may start. If your tool is blocked, look here.

```powershell
Get-AppLockerPolicy -Effective | Select-Object -ExpandProperty RuleCollections
Get-AppLockerPolicy -Effective -Xml        # full rules
Get-AppLockerFileInformation -Path C:\path\tool.exe | Test-AppLockerPolicy -PolicyObject (Get-AppLockerPolicy -Effective) -User Everyone
Get-Service AppIDSvc                       # AppLocker enforcement needs this service running
```

Default AppLocker rules allow everything under `C:\Windows` and `C:\Program Files`. Folders inside `C:\Windows` that standard users can write to are classic bypass spots: `C:\Windows\Tasks`, `C:\Windows\Temp`, `C:\Windows\tracing`, `C:\Windows\System32\spool\drivers\color` (check with `icacls`).

## WDAC (the stricter allow-list)

WDAC, also called App Control for Business, does the same job deeper in Windows, and is much harder to get around.

```powershell
Get-CimInstance -ClassName Win32_DeviceGuard -Namespace root\Microsoft\Windows\DeviceGuard |
  Select-Object CodeIntegrityPolicyEnforcementStatus, UsermodeCodeIntegrityPolicyEnforcementStatus     # may need admin
```

`0` = off, `1` = audit (only logs), `2` = enforced. The `Usermode` value is the one that blocks your tools.

## Path rule or publisher rule?

An allow-list can trust a **folder**, or a **signature**. Write down which one, because it decides your options: a folder rule fails if you can write to that folder, a publisher rule needs a signed file.

```powershell
Get-AuthenticodeSignature C:\path\tool.exe | Select-Object Status, SignerCertificate   # Valid / NotSigned / HashMismatch
```

- A signature proves **who** signed the file and that nobody changed it since. It does not prove the file is safe.
- A rule that trusts a whole vendor also trusts that vendor’s old, vulnerable programs.

## Other protections

Settings that guard LSASS, the process holding logon secrets, and the boot process.

```powershell
Get-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Control\Lsa' | Select-Object RunAsPPL, LsaCfgFlags   # LSASS protection / Credential Guard
Get-CimInstance -ClassName Win32_DeviceGuard -Namespace root\Microsoft\Windows\DeviceGuard -ErrorAction SilentlyContinue |
  Select-Object SecurityServicesRunning                        # 1 in the list = Credential Guard, 2 = memory integrity
Confirm-SecureBootUEFI -ErrorAction SilentlyContinue           # admin
```

## What’s interesting

- Defender disabled, or real-time protection off: standard tools will run.
- Defender exclusion paths you can write to.
- No AppLocker, or writable folders inside allowed paths.

## Common mistakes

- Dropping known tools on disk without checking Defender first.
- Forgetting that `Get-MpPreference` hides exclusions from non-admins on newer Windows: empty doesn’t mean none.

---
see also: [[PowerShell limits and logging]] · [[File transfer]]  
back to [[00 Index]]

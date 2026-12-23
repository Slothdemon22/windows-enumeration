---
title: Defences and restrictions
area: windows
type: enumeration
source: CPTS Windows PrivEsc module; personal field notes
updated: 2026-12-24
tags: [windows, enumeration, applocker]
---
# Defences and restrictions

Know what will stop you before you drop a tool: antivirus, application whitelisting, PowerShell restrictions and logging. These checks decide which tools and techniques will work.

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

## AppLocker and WDAC (which programs may run)

Allow-lists that decide which programs may start. If your tool is blocked, look here.

```powershell
Get-AppLockerPolicy -Effective | Select-Object -ExpandProperty RuleCollections
Get-AppLockerPolicy -Effective -Xml        # full rules
Get-AppLockerFileInformation -Path C:\path\tool.exe | Test-AppLockerPolicy -PolicyObject (Get-AppLockerPolicy -Effective) -User Everyone
Get-Service AppIDSvc                       # AppLocker enforcement needs this service running
```

Default AppLocker rules allow everything under `C:\Windows` and `C:\Program Files`. Folders inside `C:\Windows` that standard users can write to are classic bypass spots: `C:\Windows\Tasks`, `C:\Windows\Temp`, `C:\Windows\tracing`, `C:\Windows\System32\spool\drivers\color` (check with `icacls`).

## Code signing and why "signed" matters

A signed binary carries an Authenticode signature: a hash of the file encrypted with the publisher's private key, plus a certificate chain back to a Certificate Authority (CA) that Windows already trusts. Windows verifies it by walking that chain to a trusted root. This is the basis of AppLocker **publisher rules** ("allow anything signed by Microsoft") — the check is the signature, not the path.

```powershell
Get-AuthenticodeSignature C:\path\tool.exe | Select-Object Status, SignerCertificate   # Valid / NotSigned / HashMismatch
```

What this means for enumeration:

- A publisher rule that allows a whole vendor is broader than it looks: any signed binary from that vendor runs, including old vulnerable ones.
- "Signed" is not "safe". Malware is sometimes signed with a stolen or cheaply-bought certificate, and Windows trusts it as long as the chain validates. A valid signature tells you **who** signed it and that it was not modified since — nothing about intent.
- Getting a file signed needs a CA to issue the publisher a code-signing certificate; that is the control AppLocker leans on, and not something you do on a target. For enumeration, just record whether policy is **path-based** (bypassable via a writable allowed folder) or **publisher-based** (needs a signed binary).

## PowerShell restrictions

Two different things: execution policy (easy to get around) and language mode (a real limit).

```powershell
Get-ExecutionPolicy -List                       # per scope: MachinePolicy, UserPolicy, Process, CurrentUser, LocalMachine
$ExecutionContext.SessionState.LanguageMode     # FullLanguage or ConstrainedLanguage
$PSVersionTable.PSVersion
Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\PowerShell\1\PowerShellEngine' -ErrorAction SilentlyContinue   # v2 installed?
```

| Setting | Meaning |
| --- | --- |
| `Restricted` | no scripts at all |
| `RemoteSigned` | local scripts run; downloaded ones need a signature |
| `AllSigned` | every script needs a signature |
| `Bypass` / `Unrestricted` | anything runs |
| `ConstrainedLanguage` | no .NET calls, no `Add-Type`, limited cmdlets: many tools break |

**Execution policy isn’t a security boundary.** It’s easy to work around:

```powershell
powershell -ExecutionPolicy Bypass -File script.ps1
Set-ExecutionPolicy Bypass -Scope Process          # only this window, no admin needed
Get-Content script.ps1 | Invoke-Expression          # run as text
```

Constrained Language Mode is the stronger restriction (usually enforced by AppLocker or WDAC).

## Logging (what records your actions)

What gets written down when you run PowerShell. Readable logs can also hold other people’s passwords.

```powershell
Get-ItemProperty 'HKLM:\SOFTWARE\Policies\Microsoft\Windows\PowerShell\ScriptBlockLogging' -ErrorAction SilentlyContinue
Get-ItemProperty 'HKLM:\SOFTWARE\Policies\Microsoft\Windows\PowerShell\Transcription' -ErrorAction SilentlyContinue
Get-ItemProperty 'HKLM:\SOFTWARE\Policies\Microsoft\Windows\PowerShell\ModuleLogging' -ErrorAction SilentlyContinue
Get-Service Sysmon*, MsSense -ErrorAction SilentlyContinue   # Sysmon, Defender for Endpoint
```

A transcription `OutputDirectory` folder may contain other users’ full PowerShell sessions, including typed passwords.

## Other protections

Settings that guard LSASS, the process holding logon secrets, and the boot process.

```powershell
Get-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Control\Lsa' | Select-Object RunAsPPL, LsaCfgFlags   # LSASS protection / Credential Guard
Get-CimInstance -ClassName Win32_DeviceGuard -Namespace root\Microsoft\Windows\DeviceGuard -ErrorAction SilentlyContinue |
  Select-Object SecurityServicesRunning
Confirm-SecureBootUEFI -ErrorAction SilentlyContinue           # admin
```

## What’s interesting

- Defender disabled, or real-time protection off: standard tools will run.
- Defender exclusion paths you can write to.
- No AppLocker, or writable folders inside allowed paths.
- `FullLanguage` mode and PowerShell v2 present (v2 has no script-block logging or AMSI).
- Transcription folders you can read.

## Common mistakes

- Treating execution policy as the thing blocking you; check language mode and AppLocker instead.
- Dropping known tools on disk without checking Defender first.
- Forgetting that `Get-MpPreference` hides exclusions from non-admins on newer Windows: empty doesn’t mean none.

---
see also: [[File transfer and execution]]  
back to [[00 Index]]

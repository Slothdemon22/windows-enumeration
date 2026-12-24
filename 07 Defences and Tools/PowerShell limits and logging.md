---
title: PowerShell limits and logging
aliases: [execution policy, constrained language, clm, amsi, transcription]
area: windows
type: enumeration
source: CPTS Windows PrivEsc module; personal field notes
updated: 2026-12-24
tags: [windows, enumeration, powershell]
---
# PowerShell limits and logging

PowerShell itself can be limited, and it can record what you type. Check both before you run scripts.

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

Constrained Language Mode is the stronger restriction (usually enforced by AppLocker or WDAC). If you are in it, use built-in commands and `.exe` tools.

**AMSI** is a third limit: it hands every script to the antivirus just before it runs, even one loaded from memory. An error like `This script contains malicious content` is AMSI, not the execution policy.

## Logging (what records your actions)

What gets written down when you run PowerShell. Readable logs can also hold other people’s passwords.

```powershell
Get-ItemProperty 'HKLM:\SOFTWARE\Policies\Microsoft\Windows\PowerShell\ScriptBlockLogging' -ErrorAction SilentlyContinue
Get-ItemProperty 'HKLM:\SOFTWARE\Policies\Microsoft\Windows\PowerShell\Transcription' -ErrorAction SilentlyContinue
Get-ItemProperty 'HKLM:\SOFTWARE\Policies\Microsoft\Windows\PowerShell\ModuleLogging' -ErrorAction SilentlyContinue
Get-Service Sysmon*, MsSense -ErrorAction SilentlyContinue   # Sysmon, Defender for Endpoint
```

| Log | Records |
| --- | --- |
| Script block | the full code that ran, even if it was encoded |
| Module | each command and its parameters |
| Transcription | a text file of the whole session, input and output |

A value of `1` means it is on; no output means it is not set by policy. A transcription `OutputDirectory` folder may contain other users’ full PowerShell sessions, including typed passwords.

## What’s interesting

- `FullLanguage` mode and PowerShell v2 present (v2 has no script-block logging or AMSI).
- Transcription folders you can read.

## Common mistakes

- Treating execution policy as the thing blocking you; check language mode and AppLocker instead.

---
see also: [[Antivirus and AppLocker]]  
back to [[00 Index]]

---
title: Enumeration tools
area: windows
type: reference
source: CPTS Windows PrivEsc module; personal field notes
updated: 2026-12-24
tags: [windows, enumeration]
---
# Enumeration tools

These tools run many of the checks in this vault at once. Use them to catch what you missed, not instead of looking.

## Common enumeration tools (module context)

They automate the checks in this vault.

| Tool | What it does |
| --- | --- |
| `winPEAS` | broad automated enumeration, colour-coded findings |
| `PrivescCheck.ps1` | PowerShell privesc checks, readable report |
| `PowerUp.ps1` (`Invoke-AllChecks`) | services, paths, registry, AlwaysInstallElevated |
| `Seatbelt` | host survey (C#) |
| `SharpUp` | C# port of PowerUp |
| `Watson` / `WES-NG` | missing patches → known exploits |
| Sysinternals `accesschk`, `Autoruns`, `procmon` | permissions, autostart locations, what a process reads |

Automated tools miss things and flag false positives. Confirm every finding by hand with the commands in the other notes (start from [[Findings checklist]]).

## Common mistakes

- Running a tool without first checking Defender: it gets deleted and you may set off alerts.

---
see also: [[File transfer]] · [[Antivirus and AppLocker]]  
back to [[00 Index]]

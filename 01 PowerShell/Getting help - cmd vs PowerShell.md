---
title: Getting help - cmd vs PowerShell
area: windows
type: reference
source: CPTS Windows PrivEsc module; personal field notes
updated: 2026-12-24
tags: [windows, powershell]
---
# Getting help - cmd vs PowerShell

Two shells, two ways to ask. First, know which one you are in.

```powershell
$PSVersionTable          # exists in PowerShell; errors in cmd
$host.Name               # 'ConsoleHost' = PowerShell
echo %CD%                # prints the literal text in PowerShell, a path in cmd
```

A prompt of `PS C:\>` is PowerShell; a bare `C:\>` is cmd.

| You want | cmd (old `.exe` tools) | PowerShell (cmdlets) |
| --- | --- | --- |
| How do I use this? | `whoami /?`, `icacls /?`, `net user /?` | `Get-Help <cmd>`, `<cmd> -?` |
| List commands | `help` | `Get-Command *word*` |
| What options does it take? | read the `/?` output | `Get-Command <cmd> -Syntax` |
| What is in the output? | — (it is just text) | `<cmd> \| Get-Member` |

The rule: an `.exe` (cmd-style) tool documents itself with `/?` and only ever prints text. A PowerShell cmdlet documents itself with `Get-Help` and hands you an **object** you inspect with `Get-Member`. `whoami /?` works in both shells because `whoami.exe` is an `.exe`; `Get-Help` only works in PowerShell. If `/?` is "not recognized", you are looking at a cmdlet — switch to `Get-Help`. If `Get-Help` is unknown, you are in cmd.

---
see also: [[Survival kit]] · [[Finding commands and objects]]  
back to [[00 Index]]

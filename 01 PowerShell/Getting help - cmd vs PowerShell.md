---
title: Getting help - cmd vs PowerShell
aliases: [get-help, which shell, cmd vs powershell]
area: windows
type: reference
source: CPTS Windows PrivEsc module; personal field notes
updated: 2026-12-24
tags: [windows, powershell]
---
# Getting help - cmd vs PowerShell

Two shells, two ways to ask. First find out which one you are in, then ask it the right way.

## Which shell am I in?

The prompt tells you: `PS C:\>` is PowerShell, a bare `C:\>` is cmd. If the prompt is missing, type one of these.

```powershell
$PSVersionTable          # exists in PowerShell; errors in cmd
$host.Name               # 'ConsoleHost' = PowerShell
echo %CD%                # prints the literal text in PowerShell, a path in cmd
```

## How do I ask for help?

Old `.exe` tools explain themselves with `/?` and print text. Cmdlets use `Get-Help` and hand you an **object**.

| You want | cmd (old `.exe` tools) | PowerShell (cmdlets) |
| --- | --- | --- |
| How do I use this? | `whoami /?`, `icacls /?`, `net user /?` | `Get-Help <cmd>`, `<cmd> -?` |
| List commands | `help` | `Get-Command *word*` |
| What options does it take? | read the `/?` output | `Get-Command <cmd> -Syntax` |
| What is in the output? | — (it is just text) | `<cmd> \| Get-Member` |

## Common mistakes

- Typing `/?` after a cmdlet. If you see "not recognized", use `Get-Help`.
- Typing `Get-Help` in cmd. If it is unknown, you are in cmd: type `powershell` to switch.
- Thinking `.exe` tools only work in cmd. `whoami /?` works in both shells.

---
see also: [[Survival kit]] · [[Finding commands and objects]]  
back to [[00 Index]]

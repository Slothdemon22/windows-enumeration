---
title: Survival kit
aliases: [powershell basics, pipeline, get-member basics, shortcuts]
area: windows
type: reference
source: CPTS Windows PrivEsc module; personal field notes
updated: 2026-12-24
tags: [windows, powershell]
---
# Survival kit

PowerShell passes **objects** down the pipeline, not text. Every trick below comes from that one fact.

## Objects vs text

Before you filter anything, know which kind you have. Objects have columns you can filter on; text is just lines you search.

| Source | What comes out | How to filter |
| --- | --- | --- |
| Cmdlets (`Get-Process`, `Get-NetTCPConnection`) | objects with properties | `Where-Object` on a property |
| Old `.exe` tools (`ipconfig`, `whoami`, `icacls`, `reg`, `systeminfo`) | one `System.String` per line | search text: `Select-String` or `-match` |

Check what you have with `Get-Member`: a TypeName of `System.String` means plain text.

```powershell
ipconfig | Get-Member              # TypeName: System.String
Get-NetIPConfiguration | Get-Member   # real properties like IPv4DefaultGateway
Get-Command ipconfig               # CommandType Application = an .exe, not PowerShell
whoami /priv | Select-String 'Enabled'   # filtering text output
```

## The pipeline and `$_`

Pipeline commands (`Where-Object`, `Select-Object`, `ForEach-Object`, `Sort-Object`) handle **each object in turn**. You never write the loop yourself. Inside a script block `{ }`, `$_` is the object being handled right now.

```powershell
1..3 | Select-Object @{Name='double'; Expression={ $_ * 2 }}   # 2, 4, 6
Get-Service | Where-Object { $_.Status -eq 'Running' }          # long form, needs $_
Get-Service | Where-Object Status -eq Running                   # short form, no $_ or braces
Get-Process | ForEach-Object { "$($_.Id) $($_.ProcessName)" }    # your own code per item
```

## Everyday pipeline commands

The handful you use all day. Each one takes objects in, does one job, and passes objects on.

| Command | Use | Example |
| --- | --- | --- |
| `Where-Object` | keep rows that match | `Where-Object State -eq 'Listen'` |
| `Select-Object` | pick columns, first or last rows | `Select-Object Name, Id -First 10` |
| `Sort-Object` | order rows | `Sort-Object LocalPort` or `Sort-Object Count -Descending` |
| `Group-Object` | count by a value | `Group-Object OwningProcess` |
| `Measure-Object` | count rows | `(Get-Service).Count` does the same |
| `Format-List *` | show every property of an object | `Get-Process -Id 4 \| Format-List *` |
| `Format-Table -AutoSize` | readable wide tables | `ft -AutoSize` |
| `Select-String` | grep for text and files | `Select-String -Path *.txt -Pattern password` |

## Keyboard and line editing

- `Tab` completes names and properties; `Ctrl+Space` lists every option, including parameter values.
- `Home` / `End` jump to the line start and end (on a 60% keyboard: `Fn+O` / `Fn+L`).
- `Set-PSReadLineOption -EditMode Emacs` gives `Ctrl+A` / `Ctrl+E` for start and end of line.
- `F7` (cmd style) or `Get-History` lists previous commands; `Ctrl+R` searches them.

## Common mistakes

- **Screen output misleads:** what’s printed is a formatted view. `Get-Member` shows what the object really is.
- **Searching all of `C:\` with `-Recurse`:** slow and full of access-denied errors. Narrow the path and add `-ErrorAction SilentlyContinue`.

---
see also: [[Filtering and output]] · [[Finding commands and objects]]  
back to [[00 Index]]

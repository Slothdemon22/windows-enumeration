---
title: Survival kit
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

## Calculated properties: add your own column

`@{Name='X'; Expression={ ... }}` adds a column computed per row. Use it to turn a PID into a program name.

```powershell
Get-NetTCPConnection -State Listen |
  Select-Object LocalAddress, LocalPort, OwningProcess,
    @{Name='Process'; Expression={ (Get-Process -Id $_.OwningProcess -ErrorAction SilentlyContinue).ProcessName }} |
  Sort-Object LocalPort
```

## Comparison operators

What goes inside `Where-Object`. PowerShell uses `-eq` and friends, not `==` or `>`.

| Operator | Meaning | Example |
| --- | --- | --- |
| `-eq`, `-ne` | equal / not equal to **one** value | `$_.Name -eq 'svchost'` |
| `-gt`, `-lt`, `-ge`, `-le` | greater / less | `$_.LastWriteTime -gt (Get-Date '2026-12-09')` |
| `-like`, `-notlike` | wildcard match | `$_.Name -like '*sql*'` |
| `-match`, `-notmatch` | regex match | `$_ -match 'pass(word)?'` |
| `-in`, `-notin` | value **in a list** (list on the right) | `$_.RemoteAddress -notin '127.0.0.1','::1'` |
| `-contains`, `-notcontains` | list has value (list on the left) | `'a','b' -contains 'a'` |
| `-and`, `-or`, `-not` | combine conditions | `$_.A -eq 1 -and $_.B -eq 2` |

All comparisons ignore case by default. Use `-ceq`, `-clike` and so on for case-sensitive matching.

## Unwrapping nested lists

When a table cell shows a class name (`System.Security.AccessControl.FileSystemAccessRule`) or ends in `...`, the property holds a **list of objects**. Pull it out:

```powershell
(Get-Acl C:\Windows\System32\drivers\etc\hosts).Access            # dot access
Get-Acl <path> | Select-Object -ExpandProperty Access              # same result
(Get-Process -Id 1580).ProcessName                                  # one field instead of the whole object
```

## Useful one-liners

Small jobs that come up on every box: find files, split text, save output.

```powershell
Get-ChildItem C:\Users -Recurse -Filter *.txt -File -Force -ErrorAction SilentlyContinue   # search files quietly
(Get-Content file.txt) -split ';'          # -split is an operator: wrap the value in ()
$env:PATH -split ';'                       # one PATH entry per line
Get-History                                 # this session's commands
Set-Content out.txt $x                      # overwrite a file; Add-Content appends
```

## Common mistakes

- **Empty column, no error:** the property name is misspelled (`$_.onwingprocess`). PowerShell returns nothing for a property that doesn’t exist. Use Tab completion.
- **`where-object {localaddress -eq ...}` fails:** inside `{ }` a bare word is treated as a command. Use `$_.LocalAddress`, and quote text values: `-eq 'Inbound'`.
- **`-ne 'a','b'` keeps everything:** `-ne` compares with one value. Use `-notin`.
- **`> file.txt` fails in the registry:** relative file paths resolve in the current provider. Run `pwd`, then `cd C:` first.
- **`$new = $old + pwd` errors:** a command used as a value needs brackets: `$old + ';' + (pwd)`.
- **Saving a joined string without checking:** print it first. A missing `;` silently corrupts `PATH`.
- **Screen output misleads:** what’s printed is a formatted view. `Get-Member` shows what the object really is.
- **Searching all of `C:\` with `-Recurse`:** slow and full of access-denied errors. Narrow the path and add `-ErrorAction SilentlyContinue`.

## Keyboard and line editing

- `Tab` completes names and properties; `Ctrl+Space` lists every option, including parameter values.
- `Home` / `End` jump to the line start and end (on a 60% keyboard: `Fn+O` / `Fn+L`).
- `Set-PSReadLineOption -EditMode Emacs` gives `Ctrl+A` / `Ctrl+E` for start and end of line.
- `F7` (cmd style) or `Get-History` lists previous commands; `Ctrl+R` searches them.

---
see also: [[Finding commands and objects]] · [[Getting help - cmd vs PowerShell]]  
back to [[00 Index]]

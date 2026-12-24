---
title: Filtering and output
aliases: [where-object, select-object, operators, export-csv]
area: windows
type: reference
source: CPTS Windows PrivEsc module; personal field notes
updated: 2026-12-24
tags: [windows, powershell]
---
# Filtering and output

Most enumeration is one command that returns too much, cut down to the rows and columns you need. This note is the cutting down.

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

## Calculated properties: add your own column

`@{Name='X'; Expression={ ... }}` adds a column computed per row. Use it to turn a PID into a program name.

```powershell
Get-Process | Select-Object Name, Id, @{Name='MB'; Expression={ [int]($_.WorkingSet64 / 1MB) }}     # memory in MB
```

The version you will use most turns a port into a program name: see [[Listening ports]].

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
Get-Service | Export-Csv services.csv -NoTypeInformation     # keep every column, open it later
Get-Service | Out-String -Width 300         # stop PowerShell cutting off wide tables
```

## Common mistakes

- **Empty column, no error:** the property name is misspelled (`$_.onwingprocess`). PowerShell returns nothing for a property that doesn’t exist. Use Tab completion.
- **`where-object {localaddress -eq ...}` fails:** inside `{ }` a bare word is treated as a command. Use `$_.LocalAddress`, and quote text values: `-eq 'Inbound'`.
- **`-ne 'a','b'` keeps everything:** `-ne` compares with one value. Use `-notin`.
- **`> file.txt` fails in the registry:** relative file paths resolve in the current provider. Run `pwd`, then `cd C:` first.
- **`$new = $old + pwd` errors:** a command used as a value needs brackets: `$old + ';' + (pwd)`.
- **Saving a joined string without checking:** print it first. A missing `;` silently corrupts `PATH`.

---
see also: [[Survival kit]]  
back to [[00 Index]]

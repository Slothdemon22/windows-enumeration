---
title: Finding commands and objects
area: windows
type: reference
source: CPTS Windows PrivEsc module; personal field notes
updated: 2026-12-24
tags: [windows, powershell]
---
# Finding commands and objects

You don’t need to memorise commands. You need four questions: **which command, what object, what can it do, what values are allowed.** This note is the method for each.

## Find the command

You know roughly what you want, not the name. Search by a word, then ask that command how it works.

```powershell
Get-Command *net*                 # every command with 'net' in its name
Get-Command *adapter*
Get-Command -Verb Get -Noun *Firewall*
Get-Command ipconfig              # CommandType: Cmdlet, Function, Alias, Application (.exe), ExternalScript (.ps1)
Get-Command <name> -All           # every match, in the order PowerShell would pick them
Get-Command <cmd> -Syntax         # parameters at a glance; {A | B | C} = allowed values
Get-Help <cmd> -Examples          # examples (run Update-Help once if help is missing)
Get-Help <cmd> -Parameter <Name>  # one parameter's description
Get-Help <cmd> -Online            # Microsoft docs in the browser
```

PowerShell resolves a name in this order: **alias → function → cmdlet → external program** (searched through `PATH`, trying the extensions in `PATHEXT`).

## What object do I have? (`Get-Member`)

`Get-Member` lists everything an object holds (properties) and can do (methods). Pipe any command into it.

```powershell
Get-NetAdapter | Get-Member
```

Read the output top to bottom:

| Part | What it tells you |
| --- | --- |
| `TypeName:` line | the type of object (`System.Diagnostics.Process`, `System.String`) |
| `Method` | something it **does**: call with `.Name()` |
| `Property` | data it **holds**: read with `.Name` |
| `ScriptProperty` / `AliasProperty` | a computed or renamed property, used the same way |
| `NoteProperty` | a property PowerShell added (common on registry and `Select-Object` output) |
| `Definition` column | the return type, then the name and parameters, e.g. `int IndexOf(char value)` |

**TypeName with `#`** (`Microsoft.Management.Infrastructure.CimInstance#ROOT/StandardCimv2/MSFT_NetAdapter`): only the part before `#` is a .NET type you can put in `[ ]`. The part after it is a CIM class. Look at that with `Get-CimClass -ClassName MSFT_NetAdapter -Namespace ROOT/StandardCimv2`.

**Utility classes never appear as a TypeName.** Classes like `[System.Environment]`, `[System.IO.Path]` or `[System.Math]` only hold static tools, so no command returns one. You find them through docs, search, or the list in [[Classes methods and enums]].

## Allowed values for a parameter

Fastest first:

1. Type the command and parameter, a space, then `Ctrl+Space`: `Get-NetTCPConnection -State ` then `Ctrl+Space`.
2. `Get-Command <cmd> -Syntax`: values in `{ }` are the allowed ones.
3. The full chain, when the first two don’t help:

```powershell
(Get-Command Resolve-DnsName).Parameters['Type'].ParameterType               # what type the parameter takes
(Get-Command Resolve-DnsName).Parameters['Type'].ParameterType.IsEnum        # True: it has fixed values
(Get-Command Resolve-DnsName).Parameters['Type'].ParameterType.GetEnumNames()
(Get-Command New-Item).Parameters['ItemType'].Attributes                     # ValidateSet values, if any
```

`System.String` means free text: no fixed list. The chain is just `Get-Member` repeated: command → `Parameters` → one parameter → `ParameterType` → `GetEnumNames()`.

## Values hidden inside a property’s enum

Computed properties (like an adapter’s `Status`) may name their enum only in the full definition:

```powershell
Get-NetAdapter | Get-Member -Name Status | Format-List *
```

## Common mistakes

- Expecting `Get-Help` to show enum values for a parameter that is a plain string.

---
see also: [[Classes methods and enums]] · [[Getting help - cmd vs PowerShell]]  
back to [[00 Index]]

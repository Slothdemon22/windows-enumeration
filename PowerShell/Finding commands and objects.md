---
title: Finding commands and objects
area: windows
type: reference
source: CPTS Windows PrivEsc module; personal field notes
updated: 2026-12-24
tags: [windows, powershell]
---
# Finding commands and objects

You don’t need to memorise commands. You need four questions: **which command, what object, what can it do, what values are allowed.** This section is the method for each.

## Step 1: find the command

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

## Step 2: what object do I have? (`Get-Member`)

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

**Utility classes never appear as a TypeName.** Classes like `[System.Environment]`, `[System.IO.Path]` or `[System.Math]` only hold static tools, so no command returns one. You find them through docs, search, or a known list (below).

## Step 3: instance vs static members (`.` vs `::`)

Some members belong to one object, others to the class itself. That decides whether you type `.` or `::`.

| Kind | Belongs to | How to list | How to call |
| --- | --- | --- | --- |
| Instance | one object you have | `$obj \| Get-Member` | `$obj.Name`, `$obj.Method()` |
| Static | the class itself | `[Class] \| Get-Member -Static` | `[Class]::Name`, `[Class]::Method()` |

Analogy: a class is a business. Instance members are services one customer’s account has; static members are the front desk that anyone can walk up to.

```powershell
[Environment] | Get-Member -Static                            # GetEnvironmentVariable is here
[Environment]::GetEnvironmentVariable('Path','User')
[Environment]::OSVersion
[Environment]::Is64BitOperatingSystem
[Math]::Pow(2,10)
[System.IO.Path]::GetTempPath()
```

**Trap:** `[Environment] | Get-Member` **without** `-Static` lists members of `System.RuntimeType`: the type’s “business card” (`FullName`, `IsEnum`, `GetEnumNames()`), not what the class can do. Always try both.

## Step 4: read a method’s definition and overloads

Type a method name **without** brackets to see every way to call it (its overloads):

```powershell
[Environment]::GetEnvironmentVariable
# string GetEnvironmentVariable(string variable)
# string GetEnvironmentVariable(string variable, System.EnvironmentVariableTarget target)
```

Read it as: **return type, name, (argument type + name, ...)**.

- `void` returns nothing, so assigning it to a variable gives you nothing.
- An argument type like `System.EnvironmentVariableTarget` can be put in `[ ]` to explore it, and it’s often an enum (step 5).
- `Params char[]` means “any number of characters”.
- The same works on an object: `'text'.Split` shows the overloads of `Split`.

## Step 5: enums (a fixed list of allowed values)

An enum is a type that only accepts certain names. List them instead of guessing.

```powershell
[System.EnvironmentVariableTarget].GetEnumNames()         # Process, User, Machine
[Enum]::GetNames([Microsoft.Win32.RegistryValueKind])      # String, ExpandString, Binary, DWord, ...
[Microsoft.Win32.RegistryValueKind].GetEnumName(4)         # number to name: DWord
[Microsoft.Win32.RegistryValueKind].IsEnum                 # True if it's an enum
[System.Enum].GetEnumNames()                               # ERROR: System.Enum is the base class, not an enum
```

## Step 6: allowed values for a parameter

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

## Step 7: values hidden inside a property’s enum

Computed properties (like an adapter’s `Status`) may name their enum only in the full definition:

```powershell
Get-NetAdapter | Get-Member -Name Status | Format-List *
```

## Finding classes you don’t know

Search every loaded .NET class by a word in its name, the same idea as `Get-Command *word*`.

```powershell
[AppDomain]::CurrentDomain.GetAssemblies() |
  ForEach-Object { try { $_.GetExportedTypes() } catch {} } |
  Where-Object Name -like '*Environment*'
```

Useful classes to know by name:

| Class | For |
| --- | --- |
| `[Environment]` | env vars, OS version, user and machine name, 64-bit check |
| `[System.Security.Principal.WindowsIdentity]` | current user, token groups |
| `[System.Security.Principal.WindowsPrincipal]` | “am I admin?” checks |
| `[System.IO.File]`, `[System.IO.Path]` | read files, build paths |
| `[System.Net.WebClient]` | download files ([[File transfer and execution]]) |
| `[System.Convert]` | Base64: `[Convert]::ToBase64String(...)` |
| `[Microsoft.Win32.Registry]` | registry access from .NET |

## Common mistakes

- Using `.` for statics (`[Environment].GetEnvironmentVariable`): statics need `::`.
- Forgetting `-Static` and concluding the method doesn’t exist.
- Calling `.GetEnumName()` with no argument: it needs a number. `GetEnumNames()` (with an s) lists all.
- Expecting `Get-Help` to show enum values for a parameter that is a plain string.

---
see also: [[Survival kit]] · [[Getting help - cmd vs PowerShell]]  
back to [[00 Index]]

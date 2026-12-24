---
title: Classes methods and enums
aliases: [dotnet, static methods, enum]
area: windows
type: reference
source: CPTS Windows PrivEsc module; personal field notes
updated: 2026-12-24
tags: [windows, powershell]
---
# Classes methods and enums

Cmdlets are built on .NET classes, and you can call those classes directly when no cmdlet does the job. This note shows how to find a class, read its methods and list its allowed values.

## Instance vs static members (`.` vs `::`)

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

## Read a method’s definition and overloads

Type a method name **without** brackets to see every way to call it (its overloads):

```powershell
[Environment]::GetEnvironmentVariable
# string GetEnvironmentVariable(string variable)
# string GetEnvironmentVariable(string variable, System.EnvironmentVariableTarget target)
```

Read it as: **return type, name, (argument type + name, ...)**.

- `void` returns nothing, so assigning it to a variable gives you nothing.
- An argument type like `System.EnvironmentVariableTarget` can be put in `[ ]` to explore it, and it’s often an enum (next section).
- `Params char[]` means “any number of characters”.
- The same works on an object: `'text'.Split` shows the overloads of `Split`.

## Enums (a fixed list of allowed values)

An enum is a type that only accepts certain names. List them instead of guessing.

```powershell
[System.EnvironmentVariableTarget].GetEnumNames()         # Process, User, Machine
[Enum]::GetNames([Microsoft.Win32.RegistryValueKind])      # String, ExpandString, Binary, DWord, ...
[Microsoft.Win32.RegistryValueKind].GetEnumName(4)         # number to name: DWord
[Microsoft.Win32.RegistryValueKind].IsEnum                 # True if it's an enum
[System.Enum].GetEnumNames()                               # ERROR: System.Enum is the base class, not an enum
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
| `[System.Net.WebClient]` | download files ([[File transfer]]) |
| `[System.Convert]` | Base64: `[Convert]::ToBase64String(...)` |
| `[Microsoft.Win32.Registry]` | registry access from .NET |

## Common mistakes

- Using `.` for statics (`[Environment].GetEnvironmentVariable`): statics need `::`.
- Forgetting `-Static` and concluding the method doesn’t exist.
- Calling `.GetEnumName()` with no argument: it needs a number. `GetEnumNames()` (with an s) lists all.

---
see also: [[Finding commands and objects]]  
back to [[00 Index]]

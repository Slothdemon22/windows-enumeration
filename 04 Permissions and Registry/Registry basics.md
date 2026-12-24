---
title: Registry basics
aliases: [reg query, hklm, hkcu, get-itemproperty]
area: windows
type: concept
source: CPTS Windows PrivEsc module; personal field notes
updated: 2026-12-24
tags: [windows, registry]
---
# Registry basics

The registry is where Windows and programs keep their settings. Learn to read it here, then look for findings in [[Registry privesc checks]].

## The model

The registry is laid out like a file system: keys are folders and values are the data inside them. Hives are the top-level drives.

```
HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion        <- KEY (like a folder)
   ├─ ProgramFilesDir = C:\Program Files  (String)      <- VALUE: name = data (type)
   ├─ Run\                                              <- SUBKEY
   └─ Uninstall\                                        <- SUBKEY with its own subkeys
```

| Hive | Path in PowerShell | Scope | Who can write |
| --- | --- | --- | --- |
| HKEY\_LOCAL\_MACHINE | `HKLM:\` | whole machine | admins (mostly) |
| HKEY\_CURRENT\_USER | `HKCU:\` | current user | that user |
| HKEY\_USERS | `Registry::HKEY_USERS\` | all loaded user hives, by SID | varies |

## Which command shows what

Subkeys and values need different commands. Mixing them up is why output looks empty.

| Command | Shows | Use it for |
| --- | --- | --- |
| `Get-ChildItem <key>` (`ls`) | the **subkeys** of that key; their values appear in a display-only `Property` column | browsing |
| `Get-ItemProperty <key>` | the key’s **own values** as real properties | reading values |
| `Get-ItemProperty <key>\*` | the values of **every subkey**, one object each | Uninstall, Services |
| `Get-ItemPropertyValue <key> -Name X` | just the data of one value | scripts |
| `Get-Item <key>` | the key object (`RegistryKey`) with methods | value types, counts |

```powershell
Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion' | Select-Object ProductName, CurrentBuild, UBR
Get-ItemPropertyValue 'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion' -Name UBR
$k = Get-Item 'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion'
$k.GetValueNames(); $k.GetValueKind('UBR'); $k.GetValue('UBR'); $k.GetSubKeyNames()
```

**Value types:** `String` (REG\_SZ), `ExpandString` (REG\_EXPAND\_SZ, contains `%VAR%`), `DWord` (32-bit number), `QWord` (64-bit number), `MultiString` (list), `Binary`.

## Searching the registry

Look for a key by name, or for a word like `password` in every value.

```powershell
Get-ChildItem 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion' -Name | Select-String run    # find a subkey name
reg query HKLM /f password /t REG_SZ /s                 # search values for 'password' (slow, old tool, works well)
reg query HKCU /f password /t REG_SZ /s
```

## Writing (practice only in `HKCU`)

Create, change and delete a value in your own hive, so you learn the commands without breaking anything.

```powershell
New-Item 'HKCU:\Software\labtest'                              # create a key (no -ItemType needed)
New-ItemProperty 'HKCU:\Software\labtest' -Name demo -Value 1 -PropertyType DWord
Set-ItemProperty 'HKCU:\Software\labtest' -Name demo -Value 2
Remove-ItemProperty 'HKCU:\Software\labtest' -Name demo
Remove-Item 'HKCU:\Software\labtest' -Recurse                  # clean up
```

## Common mistakes

- Expecting `ls` to show the current key’s own values: it shows subkeys. Use `Get-ItemProperty`.
- Running `Get-ItemProperty` on `Uninstall` and getting nothing: that key has only subkeys. Add `\*`.
- `Select-Object` on `Get-Item` output gives empty columns: values aren’t properties of the key object.
- Forgetting `WOW6432Node`: 32-bit programs keep their settings there on a 64-bit system.
- Writing outside `HKCU` while practising.

---
see also: [[Registry privesc checks]]  
back to [[00 Index]]

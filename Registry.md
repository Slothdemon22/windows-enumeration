---
title: Registry
area: windows
type: enumeration
source: CPTS Windows PrivEsc module; personal field notes
updated: 2026-12-24
tags: [windows, enumeration, registry]
---
# Registry

The registry holds settings that decide what runs, as whom, and how. Privesc findings here are autoruns, insecure service keys, AlwaysInstallElevated and stored passwords.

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

## Autoruns (Run keys)

Programs Windows starts when someone logs on.

```powershell
Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Run'
Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\RunOnce'
Get-ItemProperty 'HKLM:\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Run'
Get-ItemProperty 'HKCU:\SOFTWARE\Microsoft\Windows\CurrentVersion\Run'
```

Each value is *name = command*, run at **logon** (not boot). An HKLM Run entry runs for **every** user who logs on, admins included. If you can write the program it points to ([[Permissions and ACLs]]), the next admin login runs your file.

## AlwaysInstallElevated

If **both** values are `1`, any user can install an `.msi` package with SYSTEM rights.

```powershell
Get-ItemProperty 'HKLM:\SOFTWARE\Policies\Microsoft\Windows\Installer' -ErrorAction SilentlyContinue | Select-Object AlwaysInstallElevated
Get-ItemProperty 'HKCU:\SOFTWARE\Policies\Microsoft\Windows\Installer' -ErrorAction SilentlyContinue | Select-Object AlwaysInstallElevated
```

## Service keys

Every service has a key under `HKLM:\SYSTEM\CurrentControlSet\Services\<name>` with `ImagePath` (the binary), `ObjectName` (the account) and `Start` (2 = auto, 3 = manual, 4 = disabled).

```powershell
Get-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Services\*' |
  Where-Object { $_.ImagePath -and $_.ImagePath -notlike '*\Windows\*' -and $_.ImagePath -notlike '\SystemRoot\*' } |
  Select-Object PSChildName, ObjectName, Start, ImagePath
Get-Acl 'HKLM:\SYSTEM\CurrentControlSet\Services\<name>' | Select-Object -ExpandProperty Access |
  Where-Object { $_.RegistryRights -match 'FullControl|SetValue|WriteKey' } |
  Select-Object IdentityReference, RegistryRights
```

If a low-privilege group can set values on a service key, changing `ImagePath` makes the service run your binary.

## Credentials stored in the registry

Known places where Windows and common tools save logins.

```powershell
Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon' |
  Select-Object DefaultUserName, DefaultDomainName, DefaultPassword, AutoAdminLogon      # autologon password in clear text
Get-ChildItem 'HKCU:\SOFTWARE\SimonTatham\PuTTY\Sessions' -ErrorAction SilentlyContinue | Get-ItemProperty |
  Select-Object PSChildName, HostName, UserName, ProxyPassword                          # PuTTY sessions
Get-ItemProperty 'HKCU:\SOFTWARE\ORL\WinVNC3' -Name Password -ErrorAction SilentlyContinue    # VNC (encoded)
Get-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Services\SNMP\Parameters\ValidCommunities' -ErrorAction SilentlyContinue
```

## Policy and security settings worth a look

Keys that tell you which protections are on.

| Key | What it tells you |
| --- | --- |
| `HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System` | UAC settings ([[Users SIDs privileges UAC]]) |
| `HKLM:\SYSTEM\CurrentControlSet\Control\Lsa` | `RunAsPPL` (LSASS protection), `LmCompatibilityLevel` |
| `HKLM:\SOFTWARE\Microsoft\Windows Defender\Exclusions\Paths` | Defender exclusion folders (often admin-read only) |
| `HKLM:\SOFTWARE\Policies\Microsoft\Windows\PowerShell` | PowerShell logging and execution policy set by GPO |
| `HKLM:\SOFTWARE\Microsoft\PowerShell\1\PowerShellEngine` | installed PowerShell versions (v2 = no logging, no AMSI) |

## Writing (practice only in `HKCU`)

Create, change and delete a value in your own hive, so you learn the commands without breaking anything.

```powershell
New-Item 'HKCU:\Software\labtest'                              # create a key (no -ItemType needed)
New-ItemProperty 'HKCU:\Software\labtest' -Name demo -Value 1 -PropertyType DWord
Set-ItemProperty 'HKCU:\Software\labtest' -Name demo -Value 2
Remove-ItemProperty 'HKCU:\Software\labtest' -Name demo
Remove-Item 'HKCU:\Software\labtest' -Recurse                  # clean up
```

## What’s interesting

- AlwaysInstallElevated = 1 in both hives.
- Autologon `DefaultPassword` in Winlogon.
- An HKLM Run entry or service `ImagePath` pointing to a file or folder you can write.
- A service key a low-privilege group can modify.
- Saved sessions or passwords for PuTTY, VNC, WinSCP and similar tools.

## Common mistakes

- Expecting `ls` to show the current key’s own values: it shows subkeys. Use `Get-ItemProperty`.
- Running `Get-ItemProperty` on `Uninstall` and getting nothing: that key has only subkeys. Add `\*`.
- `Select-Object` on `Get-Item` output gives empty columns: values aren’t properties of the key object.
- Forgetting `WOW6432Node`: 32-bit programs keep their settings there on a 64-bit system.
- Writing outside `HKCU` while practising.

---
→ attack: [[CPTS/40-PrivEsc/Windows-Misc-Techniques|Windows-Misc-Techniques]] · [[CPTS/40-PrivEsc/Windows-Weak-Service-Permissions|Windows-Weak-Service-Permissions]]  
see also: [[Credential hunting]] · [[Installed software and patches]]  
back to [[00 Index]]

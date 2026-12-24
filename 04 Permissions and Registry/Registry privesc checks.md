---
title: Registry privesc checks
aliases: [alwaysinstallelevated, autologon, run keys, winlogon, putty, winscp]
area: windows
type: enumeration
source: CPTS Windows PrivEsc module; personal field notes
updated: 2026-12-24
tags: [windows, enumeration, registry]
---
# Registry privesc checks

The registry holds settings that decide what runs, as whom, and how. Privesc findings here are autoruns, insecure service keys, AlwaysInstallElevated and stored passwords.

## Autoruns (Run keys)

Programs Windows starts when someone logs on.

```powershell
Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Run'
Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\RunOnce'
Get-ItemProperty 'HKLM:\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Run'
Get-ItemProperty 'HKCU:\SOFTWARE\Microsoft\Windows\CurrentVersion\Run'
```

Each value is *name = command*, run at **logon** (not boot). An HKLM Run entry runs for **every** user who logs on, admins included. If you can write the program it points to ([[Finding writable files]]), the next admin login runs your file.

## AlwaysInstallElevated

If **both** values are `1`, any user can install an `.msi` package with SYSTEM rights.

```powershell
Get-ItemProperty 'HKLM:\SOFTWARE\Policies\Microsoft\Windows\Installer' -ErrorAction SilentlyContinue | Select-Object AlwaysInstallElevated
Get-ItemProperty 'HKCU:\SOFTWARE\Policies\Microsoft\Windows\Installer' -ErrorAction SilentlyContinue | Select-Object AlwaysInstallElevated
```

Example of a finding: `1` in **both** outputs. One of the two, or no output, is not enough.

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
Get-ChildItem 'HKCU:\SOFTWARE\Martin Prikryl\WinSCP 2\Sessions' -ErrorAction SilentlyContinue | Get-ItemProperty |
  Select-Object PSChildName, HostName, UserName, Password                               # WinSCP sessions (password is weakly encoded)
Get-ChildItem 'HKCU:\SOFTWARE\Microsoft\Terminal Server Client\Servers' -ErrorAction SilentlyContinue | Get-ItemProperty |
  Select-Object PSChildName, UsernameHint                                               # hosts this user reached over RDP
Get-ItemProperty 'HKCU:\SOFTWARE\ORL\WinVNC3' -Name Password -ErrorAction SilentlyContinue    # VNC (encoded)
Get-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Services\SNMP\Parameters\ValidCommunities' -ErrorAction SilentlyContinue
```

## Policy and security settings worth a look

Keys that tell you which protections are on.

| Key | What it tells you |
| --- | --- |
| `HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System` | UAC settings ([[UAC and integrity levels]]) |
| `HKLM:\SYSTEM\CurrentControlSet\Control\Lsa` | `RunAsPPL` (LSASS protection), `LmCompatibilityLevel` |
| `HKLM:\SOFTWARE\Microsoft\Windows Defender\Exclusions\Paths` | Defender exclusion folders (often admin-read only) |
| `HKLM:\SOFTWARE\Policies\Microsoft\Windows\PowerShell` | PowerShell logging and execution policy set by GPO |
| `HKLM:\SOFTWARE\Microsoft\PowerShell\1\PowerShellEngine` | installed PowerShell versions (v2 = no logging, no AMSI) |

## What’s interesting

- AlwaysInstallElevated = 1 in both hives.
- Autologon `DefaultPassword` in Winlogon.
- An HKLM Run entry or service `ImagePath` pointing to a file or folder you can write.
- A service key a low-privilege group can modify.
- Saved sessions or passwords for PuTTY, VNC, WinSCP and similar tools.
- Servers in the RDP list: new targets, with a user name that probably works there.

## Common mistakes

- Checking only `HKCU` of your own user. Other users have their own hive under `Registry::HKEY_USERS\`, and you can often read it only as admin.

---
→ attack: [[Windows-Misc-Techniques]] · [[Windows-Weak-Service-Permissions]]  
see also: [[Registry basics]] · [[Services]] · [[Credential hunting]]  
back to [[00 Index]]

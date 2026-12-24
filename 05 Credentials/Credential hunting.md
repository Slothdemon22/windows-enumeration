---
title: Credential hunting
aliases: [passwords, cmdkey, powershell history, unattend, saved credentials]
area: windows
type: enumeration
source: CPTS Windows PrivEsc module; personal field notes
updated: 2026-12-24
tags: [windows, enumeration, credentials]
---
# Credential hunting

The easiest privesc is a password someone left behind. Check the usual places before trying exploits: history files, config files, saved credentials and old installer files.

## PowerShell history (check first)

PowerShell saves every typed command to a text file per user, passwords included.

```powershell
(Get-PSReadLineOption).HistorySavePath
Get-Content (Get-PSReadLineOption).HistorySavePath
Get-ChildItem C:\Users\*\AppData\Roaming\Microsoft\Windows\PowerShell\PSReadLine\ConsoleHost_history.txt -Force -ErrorAction SilentlyContinue
```

Admins type `-Credential`, `ConvertTo-SecureString`, `net use` and connection strings here.

## Saved Windows credentials

Logins Windows remembers for a user. You can’t read the password here, but you may be able to use it.

```powershell
cmdkey /list                    # stored credentials; if one exists, runas /savecred can use it
Get-ChildItem "$env:APPDATA\Microsoft\Credentials", "$env:LOCALAPPDATA\Microsoft\Credentials" -Force -ErrorAction SilentlyContinue
vaultcmd /list                  # Windows Vault
```

If `cmdkey /list` shows an admin account: you can run programs as that user without knowing the password. See [[Using a found password]].

## Unattended install and deployment files

Answer files from automatic Windows installs. They often keep the local admin password.

```powershell
$paths = 'C:\unattend.xml','C:\Windows\Panther\Unattend.xml','C:\Windows\Panther\Unattend\Unattend.xml',
         'C:\Windows\System32\Sysprep\unattend.xml','C:\Windows\System32\Sysprep\Panther\unattend.xml','C:\Windows\sysprep.inf'
$paths | Where-Object { Test-Path $_ }
```

Passwords there are plain text or Base64: `[Text.Encoding]::Unicode.GetString([Convert]::FromBase64String('<value>'))`. Unattend files often append the text `Password` to the value before encoding; strip it.

## Files next to the user

Quick looks that take a few seconds.

```powershell
Get-Clipboard                                          # what the current user copied last
Get-ChildItem C:\Users -Recurse -Force -Include *.rdp,*.kdbx,*.ppk,id_rsa*,*.ovpn -ErrorAction SilentlyContinue | Select-Object FullName
Get-ChildItem C:\Users\*\Desktop, C:\Users\*\Documents -Force -ErrorAction SilentlyContinue
```

## What’s interesting

- Any plain-text password, connection string or key.
- `cmdkey /list` entries for admin accounts.

## Common mistakes

- Skipping the PowerShell history file, or reading only your own. Try every user’s.
- Forgetting to decode Base64 values in unattend and FileZilla files.

---
→ attack: [[Creds-Hunting-Windows]] · [[Windows-Creds-Pillaging]]  
see also: [[Searching files for passwords]] · [[Registry privesc checks]] · [[Using a found password]]  
back to [[00 Index]]

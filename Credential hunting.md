---
title: Credential hunting
area: windows
type: enumeration
source: CPTS Windows PrivEsc module; personal field notes
updated: 2026-12-24
tags: [windows, enumeration, credentials, dpapi]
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

If `cmdkey /list` shows an admin account: `runas /savecred /user:<DOMAIN\admin> cmd.exe` runs as that user without a password.

## Unattended install and deployment files

Answer files from automatic Windows installs. They often keep the local admin password.

```powershell
$paths = 'C:\unattend.xml','C:\Windows\Panther\Unattend.xml','C:\Windows\Panther\Unattend\Unattend.xml',
         'C:\Windows\System32\Sysprep\unattend.xml','C:\Windows\System32\Sysprep\Panther\unattend.xml','C:\Windows\sysprep.inf'
$paths | Where-Object { Test-Path $_ }
```

Passwords there are plain text or Base64: `[Text.Encoding]::Unicode.GetString([Convert]::FromBase64String('<value>'))`. Unattend files often append the text `Password` to the value before encoding; strip it.

## Search files for passwords

First by file name, then by what is inside. Start with folders people actually use.

```powershell
# by name
Get-ChildItem C:\ -Recurse -Force -ErrorAction SilentlyContinue -Include *pass*,*cred*,*vnc*,*.config,*.kdbx,*.ini,*.xml,web.config |
  Where-Object { $_.FullName -notmatch '\\Windows\\|\\WinSxS\\' } | Select-Object FullName

# by content, in likely places
Get-ChildItem C:\Users, C:\inetpub, C:\ProgramData, C:\Scripts -Recurse -File -Force -ErrorAction SilentlyContinue -Include *.txt,*.ini,*.config,*.xml,*.ps1,*.bat,*.cmd |
  Select-String -Pattern 'password|passwd|pwd=|secret|connectionString' -ErrorAction SilentlyContinue |
  Select-Object Path, LineNumber, Line
findstr /si password *.xml *.ini *.txt *.config      # old tool, run inside a folder
```

## Common locations to check by hand

Places worth opening yourself, because a search can miss them.

| Location | What may be there |
| --- | --- |
| `C:\inetpub\wwwroot\web.config` and app folders | database connection strings |
| `C:\Users\*\Desktop`, `Documents`, `Downloads` | notes, password lists, scripts |
| `C:\Scripts`, `C:\Tools`, `C:\backup` and other custom folders on `C:\` | admin scripts with credentials |
| `*.kdbx` files | KeePass databases (crack offline) |
| `C:\Windows\repair\SAM`, `SYSTEM`, `C:\Windows\System32\config\RegBack\` | old copies of the hash hives |
| `%APPDATA%\FileZilla\recentservers.xml`, `sitemanager.xml` | FTP passwords (Base64) |
| WinSCP, PuTTY, VNC registry keys | [[Registry]] |
| Browser profiles (`%LOCALAPPDATA%\Google\Chrome\User Data`, `%APPDATA%\Mozilla\Firefox\Profiles`) | saved passwords (need extraction tools) |
| Sticky Notes (`%LOCALAPPDATA%\Packages\Microsoft.MicrosoftStickyNotes_*\LocalState\plum.sqlite`) | notes, sometimes passwords |
| `$env:USERPROFILE\.ssh`, `.aws`, `.azure`, `.git-credentials` | keys and cloud tokens |

## Wi-Fi and other secrets

Saved Wi-Fi passwords. People reuse them for accounts.

```powershell
netsh wlan show profiles
netsh wlan show profile name="<SSID>" key=clear       # Wi-Fi password (Key Content)
```

## Encrypted PowerShell credentials

Scripts sometimes store `Export-Clixml` credentials. They decrypt only as the same user on the same machine:

```powershell
$c = Import-Clixml C:\path\cred.xml
$c.GetNetworkCredential().Password
```

## DPAPI: how saved secrets are encrypted

Most "saved password" features — Windows Credential Manager, `cmdkey`, `Export-Clixml`, scheduled-task passwords, Chrome, `.rdp` files — do not store the password in clear text. They hand it to **DPAPI** (Data Protection API), which encrypts it with a key derived from the user's own login password. That is why:

- `cmdkey /list` shows the **target** and **user** of a stored credential but never the password — the blob is DPAPI-encrypted.
- `Import-Clixml` only returns the password when run **as the same user on the same machine** — only then is the right DPAPI key available.
- A stored `PSCredential` on disk (`pass.xml`, from `Get-Credential | Export-Clixml`) looks like XML with a long hex `<SS N="Password">` blob, not a readable string.

The decryption key material (the user's DPAPI **master key**) lives under `%APPDATA%\Microsoft\Protect\<user-SID>\`, unlocked by the login password. So having the encrypted blob is not enough; you also need to run as that user, or have their password or hash to derive the master key offline. The actual extraction (mimikatz `dpapi::`, SharpDPAPI) is in the CPTS vault (links at the bottom). Here you only **recognise** a DPAPI-protected secret and note whose account can open it.

`SessionGopher` is worth a line: it pulls saved PuTTY, WinSCP, FileZilla and RDP sessions (some DPAPI-encrypted) in one pass.

## Using a found password

Try it as that user, on this box first.

```powershell
runas /user:<user> cmd.exe                                           # interactive prompt for the password
$cred = New-Object System.Management.Automation.PSCredential('<user>', (ConvertTo-SecureString '<pass>' -AsPlainText -Force))
Start-Process cmd.exe -Credential $cred
Invoke-Command -ComputerName localhost -Credential $cred -ScriptBlock { whoami }   # needs WinRM
```

Also try it over the network: SMB, WinRM (5985) and RDP (3389), and against other accounts (password reuse).

## What’s interesting

- Any plain-text password, connection string or key.
- `cmdkey /list` entries for admin accounts.
- Readable copies of `SAM`/`SYSTEM` (hash extraction offline).
- Credentials for service accounts: they often have `SeImpersonatePrivilege` or admin rights elsewhere.

## Common mistakes

- Skipping the PowerShell history file.
- Searching all of `C:\` including `Windows` and `WinSxS`: thousands of false hits and a slow search.
- Forgetting to decode Base64 values in unattend and FileZilla files.

---
→ attack: [[CPTS/30-Access/Creds-Hunting-Windows|Creds-Hunting-Windows]] · [[CPTS/40-PrivEsc/Windows-Creds-Pillaging|Windows-Creds-Pillaging]] · [[CPTS/30-Access/Dump-SAM-LSA|Dump-SAM-LSA]]  
see also: [[Registry]] · [[Ports and firewall]]  
back to [[00 Index]]

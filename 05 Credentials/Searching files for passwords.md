---
title: Searching files for passwords
area: windows
type: enumeration
source: CPTS Windows PrivEsc module; personal field notes
updated: 2026-12-24
tags: [windows, enumeration, credentials]
---
# Searching files for passwords

When the quick places are empty, search the disk. Look by file name, by content, and in the folders where people keep things.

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
| WinSCP, PuTTY, VNC registry keys | [[Registry privesc checks]] |
| Browser profiles (`%LOCALAPPDATA%\Google\Chrome\User Data`, `%APPDATA%\Mozilla\Firefox\Profiles`) | saved passwords (need extraction tools) |
| Sticky Notes (`%LOCALAPPDATA%\Packages\Microsoft.MicrosoftStickyNotes_*\LocalState\plum.sqlite`) | notes, sometimes passwords |
| `$env:USERPROFILE\.ssh`, `.aws`, `.azure`, `.git-credentials` | keys and cloud tokens |

## Wi-Fi and other secrets

Saved Wi-Fi passwords. People reuse them for accounts.

```powershell
netsh wlan show profiles
netsh wlan show profile name="<SSID>" key=clear       # Wi-Fi password (Key Content)
```

## What’s interesting

- Readable copies of `SAM`/`SYSTEM` (hash extraction offline).

## Common mistakes

- Searching all of `C:\` including `Windows` and `WinSxS`: thousands of false hits and a slow search.

---
→ attack: [[CPTS/30-Access/Creds-Hunting-Windows|Creds-Hunting-Windows]] · [[CPTS/30-Access/Dump-SAM-LSA|Dump-SAM-LSA]]  
see also: [[Credential hunting]] · [[DPAPI and encrypted credentials]]  
back to [[00 Index]]

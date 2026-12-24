---
title: DPAPI and encrypted credentials
aliases: [dpapi, clixml, master key, sessiongopher]
area: windows
type: concept
source: CPTS Windows PrivEsc module; personal field notes
updated: 2026-12-24
tags: [windows, credentials, dpapi]
---
# DPAPI and encrypted credentials

Some saved passwords are encrypted, so you will find a blob and not the password. This note tells you what you are looking at and whose account can open it.

## Encrypted PowerShell credentials

Scripts sometimes store `Export-Clixml` credentials. They decrypt only as the same user on the same machine:

```powershell
$c = Import-Clixml C:\path\cred.xml
$c.GetNetworkCredential().Password
```

## DPAPI: how saved secrets are encrypted

Windows does not store saved passwords in clear text. It gives them to **DPAPI** (Data Protection API), which encrypts them with a key made from the user's own login password. Credential Manager, `cmdkey`, `Export-Clixml`, saved `.rdp` logins and Chrome all use it.

| I see | What it is | Who can open it |
| --- | --- | --- |
| `cmdkey /list` shows a target and a user, no password | a DPAPI blob in Credential Manager | that user |
| XML with a long hex `<SS N="Password">` | a saved `PSCredential` | the same user on the same machine |
| files in `%APPDATA%\Microsoft\Protect\<user-SID>\` | the user's **master keys**, which unlock the blobs | that user, or anyone with their password or hash |

So a blob alone is not enough. Here you only **recognise** it and write down whose account it needs. Opening it (mimikatz `dpapi::`, SharpDPAPI) is in the CPTS notes, linked at the bottom.

## Collect saved sessions in one go

`SessionGopher` pulls saved PuTTY, WinSCP, FileZilla and RDP sessions, and decodes the passwords it can.

```powershell
Import-Module .\SessionGopher.ps1
Invoke-SessionGopher -Thorough          # -Thorough also searches the disk for .ppk and .rdp files; slow
```

## Common mistakes

- Copying the XML file to your own machine and importing it there. It only opens as the same user on the same machine.
- Writing down the blob but not whose it is.

---
→ attack: [[Windows-Creds-Pillaging]]  
see also: [[Credential hunting]]  
back to [[00 Index]]

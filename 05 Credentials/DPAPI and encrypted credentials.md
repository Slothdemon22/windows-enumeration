---
title: DPAPI and encrypted credentials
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

Most "saved password" features — Windows Credential Manager, `cmdkey`, `Export-Clixml`, scheduled-task passwords, Chrome, `.rdp` files — do not store the password in clear text. They hand it to **DPAPI** (Data Protection API), which encrypts it with a key derived from the user's own login password. That is why:

- `cmdkey /list` shows the **target** and **user** of a stored credential but never the password — the blob is DPAPI-encrypted.
- `Import-Clixml` only returns the password when run **as the same user on the same machine** — only then is the right DPAPI key available.
- A stored `PSCredential` on disk (`pass.xml`, from `Get-Credential | Export-Clixml`) looks like XML with a long hex `<SS N="Password">` blob, not a readable string.

The decryption key material (the user's DPAPI **master key**) lives under `%APPDATA%\Microsoft\Protect\<user-SID>\`, unlocked by the login password. So having the encrypted blob is not enough; you also need to run as that user, or have their password or hash to derive the master key offline. The actual extraction (mimikatz `dpapi::`, SharpDPAPI) is in the CPTS vault (links at the bottom). Here you only **recognise** a DPAPI-protected secret and note whose account can open it.

`SessionGopher` is worth a line: it pulls saved PuTTY, WinSCP, FileZilla and RDP sessions (some DPAPI-encrypted) in one pass.

---
→ attack: [[CPTS/40-PrivEsc/Windows-Creds-Pillaging|Windows-Creds-Pillaging]]  
see also: [[Credential hunting]]  
back to [[00 Index]]

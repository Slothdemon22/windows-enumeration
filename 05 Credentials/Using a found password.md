---
title: Using a found password
area: windows
type: reference
source: CPTS Windows PrivEsc module; personal field notes
updated: 2026-12-24
tags: [windows, credentials]
---
# Using a found password

You found a login. This note is how to run something as that user.

## Using a found password

Try it as that user, on this box first.

```powershell
runas /user:<user> cmd.exe                                           # interactive prompt for the password
$cred = New-Object System.Management.Automation.PSCredential('<user>', (ConvertTo-SecureString '<pass>' -AsPlainText -Force))
Start-Process cmd.exe -Credential $cred
Invoke-Command -ComputerName localhost -Credential $cred -ScriptBlock { whoami }   # needs WinRM
```

Also try it over the network: SMB, WinRM (5985) and RDP (3389), and against other accounts (password reuse).

## Running things as someone else

Start a program with another account’s login.

```powershell
runas /user:<user> cmd.exe
runas /savecred /user:<user> cmd.exe                          # uses cmdkey-stored credentials
Start-Process powershell -Credential (Get-Credential)
Start-Process powershell -Verb RunAs                          # elevate (UAC prompt; you need an admin account)
Enter-PSSession -ComputerName <host> -Credential <user>       # WinRM
```

## What’s interesting

- Credentials for service accounts: they often have `SeImpersonatePrivilege` or admin rights elsewhere.

---
see also: [[Credential hunting]] · [[Listening ports]]  
back to [[00 Index]]

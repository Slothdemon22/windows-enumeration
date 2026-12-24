---
title: Using a found password
aliases: [runas, savecred, pscredential, enter-pssession]
area: windows
type: reference
source: CPTS Windows PrivEsc module; personal field notes
updated: 2026-12-24
tags: [windows, credentials]
---
# Using a found password

You found a login. This note is how to run something as that user.

## With a password you know

Try it on this box first. `runas` opens a new window, so it needs a desktop. In a plain shell, use the `$cred` way.

```powershell
runas /user:<user> cmd.exe                                           # asks for the password
$cred = New-Object System.Management.Automation.PSCredential('<user>', (ConvertTo-SecureString '<pass>' -AsPlainText -Force))
Start-Process cmd.exe -Credential $cred
Invoke-Command -ComputerName localhost -Credential $cred -ScriptBlock { whoami }   # needs WinRM; prints the result right here
```

## With a login Windows saved

`cmdkey /list` showed an account? This uses it without you knowing the password.

```powershell
runas /savecred /user:<DOMAIN\user> cmd.exe
```

## On another machine

WinRM (5985), RDP (3389) and SMB (445) all take a login. Also try the password on other accounts, because people reuse them, but read the lockout rules first ([[Domain password policy]]).

```powershell
Enter-PSSession -ComputerName <host> -Credential <user>       # WinRM
net use \\<host>\C$ /user:<user>                              # works = that user is admin there
```

## As the same user, but elevated

You are already an admin and only need the full token ([[UAC and integrity levels]]).

```powershell
Start-Process powershell -Verb RunAs                          # shows the UAC prompt
```

## What’s interesting

- Credentials for service accounts: they often have `SeImpersonatePrivilege` or admin rights elsewhere.

## Common mistakes

- Forgetting which kind of account it is: `.\user` or `HOST\user` is local, `DOMAIN\user` is a domain account.
- Deciding a password is wrong because one way failed. The user may just not be allowed to use RDP or WinRM.

---
see also: [[Credential hunting]] · [[Listening ports]]  
back to [[00 Index]]

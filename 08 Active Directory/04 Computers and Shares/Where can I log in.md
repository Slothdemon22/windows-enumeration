---
title: Where can I log in
aliases: [local admin, rdp access, winrm access, sql access]
area: windows
type: enumeration
source: CPTS AD Enumeration & Attacks module; personal CPTS notes
updated: 2026-12-24
tags: [windows, enumeration, ad]
---
# Where can I log in

A domain user with no admin rights here may still have them on another host. RDP, WinRM and SQL each count as a way in.

## Am I local admin somewhere?

PowerView tries to open the service manager on the host, which only an admin can do.

```powershell
Test-AdminAccess -ComputerName <host>                      # one host
Find-LocalAdminAccess                                      # every host: slow and loud
```

## Who may use RDP and WinRM on a host?

Two local groups decide it. Look for your user, your groups, or Domain Users.

```powershell
Get-NetLocalGroupMember -ComputerName <host> -GroupName 'Remote Desktop Users'          # PowerView
Get-NetLocalGroupMember -ComputerName <host> -GroupName 'Remote Management Users'
Test-WSMan <host>                                          # does WinRM answer at all?
```

## SQL servers

SQL servers register an SPN, so AD gives you the list without scanning.

```powershell
setspn.exe -Q MSSQLSvc/*                                   # built in
Get-SQLInstanceDomain                                      # PowerUpSQL
Get-SQLInstanceDomain | Get-SQLConnectionTestThreaded      # PowerUpSQL: which ones accept my login
```

## What’s interesting

- Domain Users inside Remote Desktop Users: everyone can log in there.
- A SQL server where your login works, above all as `sysadmin`.
- Local admin on a host where a Domain Admin has a session ([[Domain computers and sessions]]).

## Common mistakes

- Stopping because you are not admin anywhere. RDP or WinRM as a normal user still gives you a new box to check.
- Running AD commands inside the new WinRM shell and getting nothing: see [[AD logins - Kerberos and NTLM]].

---
→ attack: [[AD-Privileged-Access]] · [[Kerberos-Double-Hop]]  
see also: [[Domain computers and sessions]] · [[Using a found password]]  
back to [[AD Index]]

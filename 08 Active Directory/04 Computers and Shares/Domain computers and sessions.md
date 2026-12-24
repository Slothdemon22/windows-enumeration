---
title: Domain computers and sessions
aliases: [get-adcomputer, logged on users, sessions]
area: windows
type: enumeration
source: CPTS AD Enumeration & Attacks module; personal CPTS notes
updated: 2026-12-24
tags: [windows, enumeration, ad]
---
# Domain computers and sessions

A domain is a list of machines too. You want the old ones, the servers with a job, and the ones where an admin is logged on right now.

## List the computers

The name and description often tell you the role: `SQL01`, `BACKUP`, `DEV`.

```powershell
net view /domain                                           # old tool, often empty on modern networks
Get-ADComputer -Filter * -Properties OperatingSystem, LastLogonDate, IPv4Address, Description |
  Select-Object Name, OperatingSystem, IPv4Address, LastLogonDate, Description | Sort-Object OperatingSystem
Get-DomainComputer | Select-Object dnshostname, operatingsystem, description                             # PowerView
```

## Who is logged on where?

A logged-on admin leaves credentials in that machine’s memory. That makes the machine a target.

```powershell
qwinsta /server:<host>                                     # sessions on one host, if you are allowed
Get-NetLoggedon -ComputerName <host>                       # PowerView; needs local admin there
Get-NetSession -ComputerName <host>                        # PowerView; newer Windows only answers admins
Find-DomainUserLocation                                    # PowerView; asks every host, so it is loud
```

## What’s interesting

- Old systems (Windows 7, Server 2008 or 2012) that still log on.
- A Domain Admin session on a normal workstation or server.
- Names that say backup, SQL, dev, test or Jenkins.

## Common mistakes

- Chasing computers that no longer exist. Check `LastLogonDate`, and remember it can lag by up to two weeks.
- Reading an empty session list as “nobody is there”. You may just not be allowed to see it.

---
→ attack: [[Dump-LSASS]]  
see also: [[Where can I log in]] · [[Networks and routes]] · [[Domain shares and SYSVOL]]  
back to [[AD Index]]

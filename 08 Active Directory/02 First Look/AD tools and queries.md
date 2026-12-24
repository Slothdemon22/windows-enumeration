---
title: AD tools and queries
aliases: [powerview, adsisearcher, ldap filter, rsat, runas netonly]
area: windows
type: reference
source: CPTS AD Enumeration & Attacks module; personal CPTS notes
updated: 2026-12-24
tags: [windows, enumeration, ad, powershell]
---
# AD tools and queries

There are four ways to ask AD the same question. Pick by what the box allows, because the answers are the same.

## Which one do I use?

Start from the top. The lower rows give more, but get noticed more.

| Tool | Use it when | Needs |
| --- | --- | --- |
| `net ... /domain`, `nltest` | quick look, nothing else works | nothing |
| `[adsisearcher]` | no tools allowed, but PowerShell works | nothing |
| ActiveDirectory module | it is installed | RSAT, or a server with the AD tools |
| PowerView | you can load a script | a file or memory load, and Defender may block it |
| SharpHound | you want the whole map | see [[Mapping with BloodHound]] |

## Load the tools

Check for the Microsoft module first. It is signed, so it is less likely to be blocked.

```powershell
Get-Module -ListAvailable ActiveDirectory     # empty = not installed
Import-Module ActiveDirectory
Import-Module .\PowerView.ps1                 # copy it over with the File transfer note first
Get-Command -Module ActiveDirectory           # everything the module can do
```

## Query AD with nothing installed

`[adsisearcher]` is built into PowerShell. You give it an LDAP filter, and it returns the matching objects.

```powershell
$s = [adsisearcher]'(&(objectCategory=person)(objectClass=user))'
$s.PageSize = 1000                            # without this you get 1000 results at most
$s.FindAll() | ForEach-Object { [string]$_.Properties['samaccountname'] }     # property names in lower case
```

Swap the filter to ask something else:

| Filter | Finds |
| --- | --- |
| `(objectCategory=computer)` | computers |
| `(objectCategory=group)` | groups |
| `(&(objectCategory=person)(adminCount=1))` | users who are, or once were, in an admin group |
| `(&(objectCategory=person)(servicePrincipalName=*))` | users that run a service |
| `(userAccountControl:1.2.840.113556.1.4.803:=8192)` | domain controllers |

In LDAP `&` is and, `|` is or, `!` is not. The long number means “this bit is set”.

## Ask as another user

You have a domain login but sit in another session, or on a PC outside the domain. The new window uses that login for network access only.

```powershell
runas /netonly /user:<domain>\<user> powershell.exe      # a wrong password shows no error here, only later
```

## Common mistakes

- Getting nothing back and deciding there is nothing. Check that you run as a domain user, and not inside WinRM (see [[AD logins - Kerberos and NTLM]]).
- Reading only the default properties. The AD module hides most of them until you add `-Properties *`.

---
→ attack: [[AD-Enum-From-Windows]] · [[AD-Living-Off-The-Land]] · [[AD-Enum-From-Linux]]  
see also: [[File transfer]] · [[Antivirus and AppLocker]] · [[Finding commands and objects]]  
back to [[AD Index]]

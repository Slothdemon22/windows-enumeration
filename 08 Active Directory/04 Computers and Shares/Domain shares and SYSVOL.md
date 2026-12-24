---
title: Domain shares and SYSVOL
aliases: [sysvol, gpp, cpassword, snaffler, netlogon]
area: windows
type: enumeration
source: CPTS AD Enumeration & Attacks module; personal CPTS notes
updated: 2026-12-24
tags: [windows, enumeration, ad, credentials]
---
# Domain shares and SYSVOL

File shares hold scripts, configs and backups that nobody cleaned up. SYSVOL is the best first stop, because every domain user can read it.

## SYSVOL and NETLOGON

Login scripts and policy files live here. Older policies can hold a password in a field called `cpassword`. Microsoft published the key that encrypts it, so it can be decrypted.

```powershell
Get-ChildItem \\<domain>\NETLOGON -Recurse                 # login scripts
Get-ChildItem \\<domain>\SYSVOL -Recurse -Include *.ps1,*.bat,*.vbs,*.cmd,*.xml -ErrorAction SilentlyContinue | Select-Object FullName
findstr /S /I cpassword \\<domain>\SYSVOL\<domain>\Policies\*.xml
```

## Other shares in the domain

Start with one host, then let a tool do the rest.

```powershell
net view \\<host> /all                                     # shares on one host, hidden ones too
Find-DomainShare -CheckShareAccess                         # PowerView: only shares I can read
.\Snaffler.exe -s -d <domain> -o snaffler.log -v data      # searches readable shares for passwords and keys
```

How to search the files themselves is in [[Searching files for passwords]].

## What’s interesting

- `cpassword` in `Groups.xml`, `Services.xml`, `ScheduledTasks.xml` or `Drives.xml`.
- Passwords in login scripts.
- Shares named IT, backup, scripts or a person’s name.
- A share you can write to that other users open.

## Common mistakes

- Skipping an old password because it is old. People reuse them and follow patterns.
- Letting Snaffler print to the screen only. Save it with `-o` and search the file later.

---
→ attack: [[GPP-and-SYSVOL-Passwords]] · [[Creds-Hunting-Shares]]  
see also: [[DNS and shares]] · [[Searching files for passwords]] · [[Group Policy]]  
back to [[AD Index]]

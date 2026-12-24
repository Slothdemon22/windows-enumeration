---
title: Finding writable files
aliases: [writable, path hijack, dll hijack]
area: windows
type: enumeration
source: CPTS Windows PrivEsc module; personal field notes
updated: 2026-12-24
tags: [windows, enumeration, acl]
---
# Finding writable files

Now use those permissions to hunt: which files, folders and PATH entries can my user change that a stronger account uses?

## Is one path writable?

Shows only the risky rules: write access for groups you are probably in. No output means no finding.

```powershell
$bad = 'Everyone','BUILTIN\Users','NT AUTHORITY\Authenticated Users','NT AUTHORITY\INTERACTIVE',"$env:USERDOMAIN\$env:USERNAME"
(Get-Acl <path>).Access |
  Where-Object { $_.IdentityReference -in $bad -and $_.AccessControlType -eq 'Allow' -and
                 $_.FileSystemRights -match 'FullControl|Modify|Write|ChangePermissions|TakeOwnership' }
```

## Every service binary

Prints the permissions of each third-party service file. Look for `(M)`, `(F)` or `(W)` next to Users or Everyone.

```powershell
Get-CimInstance Win32_Service | Where-Object { $_.PathName -notlike '*\Windows\*' } | ForEach-Object {
  $exe = ($_.PathName -replace '^"([^"]+)".*','$1') -replace '^(.+?\.exe).*','$1'
  [pscustomobject]@{ Service = $_.Name; RunAs = $_.StartName; Exe = $exe; Acl = (icacls $exe 2>$null) -join ' ' }
} | Format-List
```

## Machine PATH folders

Windows looks for programs and some DLLs here, so a writable folder is a finding. Look for `(M)`, `(F)` or `(W)`; `(RX)` is normal.

```powershell
[Environment]::GetEnvironmentVariable('Path','Machine') -split ';' | Where-Object { $_ } |
  ForEach-Object { "== $_"; icacls $_ 2>$null | Select-String 'Everyone|Users|Authenticated' }
```

## Just try it

The surest test: create a file and remove it again. It works even when the permissions are hard to read.

```powershell
$t = Join-Path '<folder>' 'wtest.tmp'; try { New-Item $t -ItemType File -ErrorAction Stop | Out-Null; 'WRITABLE'; Remove-Item $t } catch { 'not writable' }
```

## Missing DLLs

A program that asks for a DLL without a full path makes Windows search for it: the program’s own folder first, then the Windows folders, the current folder, and last the folders in `PATH`. If the DLL does not exist and you can write to one of those folders, your DLL gets loaded.

To see it happen, run Sysinternals `procmon` on a **test machine** with the same software (it needs admin). Filter on `Result is NAME NOT FOUND` and `Path ends with .dll`.

## Common writable spots

Check these first, they are the usual suspects.

- Folders under `C:\` created by installers or admins (`C:\Tools`, `C:\Scripts`, `C:\backup`).
- Third-party folders in `C:\Program Files` with loose ACLs.
- `C:\ProgramData\<Vendor>` (often writable by Users by default).
- Folders in the Machine `PATH` added by installers (Python, Node, CUDA, vendor tools).
- Folders scripts or scheduled tasks read from.

## What’s interesting

- Write access to a binary or folder used by a SYSTEM service, scheduled task or HKLM Run entry.
- A writable folder early in the Machine PATH (DLL/binary hijack).
- Write access to a service’s registry key (`ImagePath` change).
- Readable sensitive files: backups of `SAM`/`SYSTEM`, configs, `unattend.xml`.

## Common mistakes

- Checking the file but not its folder: a writable folder lets you delete and replace a file you can’t edit.

---
→ attack: [[Windows-Weak-Service-Permissions]]  
see also: [[Permissions and ACLs]] · [[Services]] · [[Tasks and autostart]]  
back to [[00 Index]]

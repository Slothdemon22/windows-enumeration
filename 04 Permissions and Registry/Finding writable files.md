---
title: Finding writable files
area: windows
type: enumeration
source: CPTS Windows PrivEsc module; personal field notes
updated: 2026-12-24
tags: [windows, enumeration, acl]
---
# Finding writable files

Now use those permissions to hunt: which files, folders and PATH entries can my user change that a stronger account uses?

## Find writable things

**Is one path writable by low-privilege groups?**

```powershell
$bad = 'Everyone','BUILTIN\Users','NT AUTHORITY\Authenticated Users','NT AUTHORITY\INTERACTIVE',"$env:USERDOMAIN\$env:USERNAME"
(Get-Acl <path>).Access |
  Where-Object { $_.IdentityReference -in $bad -and $_.AccessControlType -eq 'Allow' -and
                 $_.FileSystemRights -match 'FullControl|Modify|Write|ChangePermissions|TakeOwnership' }
```

**Every service binary, checked:**

```powershell
Get-CimInstance Win32_Service | Where-Object { $_.PathName -notlike '*\Windows\*' } | ForEach-Object {
  $exe = ($_.PathName -replace '^"([^"]+)".*','$1') -replace '^(\S+\.exe).*','$1'
  [pscustomobject]@{ Service = $_.Name; RunAs = $_.StartName; Exe = $exe; Acl = (icacls $exe 2>$null) -join ' ' }
} | Format-List
```

**Machine PATH folders you can write to:**

```powershell
[Environment]::GetEnvironmentVariable('Path','Machine') -split ';' | Where-Object { $_ } |
  ForEach-Object { "== $_"; icacls $_ 2>$null | Select-String 'Everyone|Users|Authenticated' }
```

**Quick write test (in a folder you’re auditing):** create and remove a test file. If it works, you can write.

```powershell
$t = Join-Path '<folder>' 'wtest.tmp'; try { New-Item $t -ItemType File -ErrorAction Stop | Out-Null; 'WRITABLE'; Remove-Item $t } catch { 'not writable' }
```

## Common writable spots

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
→ attack: [[CPTS/40-PrivEsc/Windows-Weak-Service-Permissions|Windows-Weak-Service-Permissions]]  
see also: [[Permissions and ACLs]] · [[Services]] · [[Tasks and autostart]]  
back to [[00 Index]]

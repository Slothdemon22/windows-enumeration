---
title: Permissions and ACLs
area: windows
type: concept
source: CPTS Windows PrivEsc module; personal field notes
updated: 2026-12-24
tags: [windows, enumeration, acl]
---
# Permissions and ACLs

Most Windows privesc comes down to one question: **can a low-privilege user write to something a high-privilege process uses?** ACLs answer it.

## The model

- **ACL** (access control list): the list of rules on a file, folder, registry key or service.
- **ACE** (access control entry): one rule: *who* (a user or group SID), *Allow or Deny*, *which rights*, *how it’s inherited*.
- **Owner:** can always change the ACL, whatever it says.
- **Deny beats Allow** when both apply. Explicit rules are checked before inherited ones.
- Your effective rights = the rules for your user **plus** every group in your token (Users, Authenticated Users, Everyone, Interactive...).

The `Mode` column of `Get-ChildItem` (`-a----`) shows **attributes** (archive, hidden, read-only), not permissions. Ignore it for privesc.

## `icacls` (fast, readable)

Shows who can do what to a file or folder, one short code per right.

```powershell
icacls 'C:\Program Files\Vendor\app.exe'
icacls 'C:\Program Files\Vendor'              # folder: can I drop files in it?
```

Output like `BUILTIN\Users:(I)(OI)(CI)(M)`:

| Code | Meaning |
| --- | --- |
| `F` | Full control: everything, including changing the ACL |
| `M` | Modify: read, write, delete |
| `RX` | Read and execute |
| `R` / `W` | Read / write only |
| `D` | Delete |
| `(WD)`, `(AD)`, `(WDAC)`, `(WO)` | write data / add subfolder / write the ACL / take ownership |
| `(I)` | Inherited from the parent folder |
| `(OI)` | Object inherit: applies to files inside |
| `(CI)` | Container inherit: applies to subfolders |
| `(IO)` | Inherit only: applies to children, not this folder itself |
| `(NP)` | No propagate: only one level down |

**Danger codes for a low-privilege group:** `F`, `M`, `W`, `(WD)`, `(AD)`, `(WDAC)`, `(WO)` for `Everyone`, `BUILTIN\Users`, `Authenticated Users`, `INTERACTIVE` or your own user.

## `Get-Acl` (objects you can filter)

The same answer as `icacls`, but as objects, so you can filter it. It also works on registry keys.

```powershell
(Get-Acl <path>).Owner
(Get-Acl <path>).Access | Select-Object IdentityReference, FileSystemRights, AccessControlType, IsInherited
Get-Acl HKLM:\SYSTEM\CurrentControlSet\Services\<svc> | Select-Object -ExpandProperty Access   # works on registry keys too
```

`FileSystemRights` values to flag: `FullControl`, `Modify`, `Write`, `WriteData`, `AppendData`, `ChangePermissions`, `TakeOwnership`. For registry keys the property is `RegistryRights` and the risky ones are `FullControl`, `SetValue`, `CreateSubKey`, `ChangePermissions`.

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

## Changing ACLs (only on test objects you created)

For practice: change a rule on your own test file and watch how `icacls` output changes.

```powershell
icacls C:\lab\test.txt /grant 'Users:(R)'
icacls C:\lab\test.txt /deny  'Users:(W)'
icacls C:\lab\test.txt /remove 'Users'
icacls C:\lab\folder /inheritance:d      # d = disable and copy, e = enable, r = remove inherited (dangerous)
icacls C:\lab\test.txt /setowner <user>
takeown /f C:\lab\test.txt               # needs ownership rights
```

Never run these on system folders or `C:\`. `/inheritance:r` can lock everyone out of a folder.

## What’s interesting

- Write access to a binary or folder used by a SYSTEM service, scheduled task or HKLM Run entry.
- `(WDAC)` or `(WO)` for a low-privilege group: you can grant yourself full control.
- A writable folder early in the Machine PATH (DLL/binary hijack).
- Write access to a service’s registry key (`ImagePath` change).
- Readable sensitive files: backups of `SAM`/`SYSTEM`, configs, `unattend.xml`.

## Common mistakes

- Reading the `Mode` column as permissions.
- Checking the file but not its folder: a writable folder lets you delete and replace a file you can’t edit.
- Forgetting group membership: your user may not be listed, but `BUILTIN\Users` is, and you’re in it.
- Treating an `(IO)` entry as applying to the folder itself.

---
→ attack: [[CPTS/40-PrivEsc/Windows-Weak-Service-Permissions|Windows-Weak-Service-Permissions]]  
see also: [[Processes services tasks]] · [[Registry]]  
back to [[00 Index]]

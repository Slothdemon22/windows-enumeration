---
title: Permissions and ACLs
aliases: [icacls, get-acl, dacl, ace]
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
- **Deny beats Allow** at the same level. But rules set directly on the object are checked before inherited ones, so a direct Allow beats an inherited Deny.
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

## What a finding looks like

```
C:\Tools\backup.exe  BUILTIN\Users:(I)(M)              <- finding: every user can replace it
                     BUILTIN\Administrators:(I)(F)     <- normal
                     NT AUTHORITY\SYSTEM:(I)(F)        <- normal
```

## `Get-Acl` (objects you can filter)

The same answer as `icacls`, but as objects, so you can filter it. It also works on registry keys.

```powershell
(Get-Acl <path>).Owner
(Get-Acl <path>).Access | Select-Object IdentityReference, FileSystemRights, AccessControlType, IsInherited
Get-Acl HKLM:\SYSTEM\CurrentControlSet\Services\<svc> | Select-Object -ExpandProperty Access   # works on registry keys too
```

`FileSystemRights` values to flag: `FullControl`, `Modify`, `Write`, `WriteData`, `AppendData`, `ChangePermissions`, `TakeOwnership`. For registry keys the property is `RegistryRights` and the risky ones are `FullControl`, `SetValue`, `CreateSubKey`, `ChangePermissions`.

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

- `(WDAC)` or `(WO)` for a low-privilege group: you can grant yourself full control.

## Common mistakes

- Reading the `Mode` column as permissions.
- Forgetting group membership: your user may not be listed, but `BUILTIN\Users` is, and you’re in it.
- Treating an `(IO)` entry as applying to the folder itself.

---
see also: [[Finding writable files]]  
back to [[00 Index]]

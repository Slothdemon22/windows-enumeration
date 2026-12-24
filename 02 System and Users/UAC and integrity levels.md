---
title: UAC and integrity levels
aliases: [uac, mandatory label, run as administrator]
area: windows
type: concept
source: CPTS Windows PrivEsc module; personal field notes
updated: 2026-12-24
tags: [windows, enumeration, uac]
---
# UAC and integrity levels

Being in Administrators is not the same as running as admin. UAC keeps your programs at a lower level until you approve more, and this note shows how to tell which one you have.

## Integrity levels and UAC

An admin user normally runs at **Medium** integrity; only an elevated (“Run as administrator”) process runs at **High**. SYSTEM is **System** integrity.

```powershell
whoami /groups | Select-String 'Mandatory Label'
Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System' |
  Select-Object EnableLUA, ConsentPromptBehaviorAdmin, PromptOnSecureDesktop, LocalAccountTokenFilterPolicy, FilterAdministratorToken
```

| Value | Meaning |
| --- | --- |
| `EnableLUA = 0` | UAC off: admins always get full rights |
| `ConsentPromptBehaviorAdmin = 0` | elevate without asking |
| `ConsentPromptBehaviorAdmin = 5` | default: prompt for consent for non-Windows binaries |
| `LocalAccountTokenFilterPolicy = 1` | local admins get full rights over the network (remote admin) |
| `FilterAdministratorToken = 0` | built-in RID 500 account isn’t filtered by UAC |

## Elevated vs non-elevated: the split token

When an admin logs on, Windows makes **two** tokens:

| Token | Admin group | Integrity | Used by |
| --- | --- | --- | --- |
| filtered | present, but `Group used for deny only` | Medium | every program you open normally |
| full | enabled | High | programs you "Run as administrator" |

The UAC prompt is the moment you swap the first for the second. This explains what looks random:

- **You are in Administrators and still get access denied:** you are on the filtered token. Admin-only places, like `HKLM` writes or another user's desktop, stay blocked until you elevate.
- **The prompt asks Yes or No:** your account is an admin, and Windows only wants you to confirm.
- **The prompt asks for a password:** your account is not an admin, so it needs someone who is.

```powershell
whoami /groups | Select-String 'Mandatory Label|deny only'   # High vs Medium; deny-only admins = not elevated
```

A UAC bypass only moves you from Medium to High on an account that is **already** an admin. It does not give you another account's rights. For a real privesc you want SYSTEM, or an admin you do not control yet.

## What’s interesting

- You’re in Administrators at Medium integrity: a UAC bypass, not a privesc exploit, is what you need.

## Common mistakes

- Thinking “I’m in Administrators” means you’re already admin. Check the integrity level.

---
→ attack: [[Windows-UAC-Bypass]]  
see also: [[Token and privileges]]  
back to [[00 Index]]

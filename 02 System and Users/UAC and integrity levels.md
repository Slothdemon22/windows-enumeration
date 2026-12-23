---
title: UAC and integrity levels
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

When an admin logs on, Windows issues **two** tokens: a full one (all privileges, High integrity) and a filtered one (admin groups marked deny-only, Medium integrity). Every normal program runs on the filtered token. "Run as administrator" swaps in the full token, and the UAC prompt is the consent step for that swap.

This explains the behaviour that looks random:

- **Why `whoami /groups` shows Administrators as `Group used for deny only`:** you are on the filtered token — the membership is present but switched off. An elevated shell shows the same group enabled at High integrity.
- **Why "Run as administrator" sometimes asks for a password and sometimes does not:** if *your* account is an admin, Windows only needs consent (a Yes/No prompt, or nothing). If your account is **not** an admin, it has to borrow a different admin account, so it asks for that account's password. A password prompt means "this session is not an admin"; a plain Yes/No means "you are, just confirm".
- **Why you can be "in Administrators" yet still denied:** the filtered token is Medium integrity, so admin-only paths (another user's desktop, `HKLM` writes) stay blocked until you elevate.

```powershell
whoami /groups | Select-String 'Mandatory Label|deny only'   # High vs Medium; deny-only admins = not elevated
([Security.Principal.WindowsPrincipal][Security.Principal.WindowsIdentity]::GetCurrent()).IsInRole('Administrators')  # True only on the full token
```

A UAC bypass only moves you from Medium to High on an account that is **already** an admin. It is not the same as gaining another account's rights — for a real privesc you want the full token of SYSTEM or an admin you do not yet control.

## What’s interesting

- You’re in Administrators at Medium integrity: a UAC bypass, not a privesc exploit, is what you need.

## Common mistakes

- Thinking “I’m in Administrators” means you’re already admin. Check the integrity level.

---
→ attack: [[CPTS/40-PrivEsc/Windows-UAC-Bypass|Windows-UAC-Bypass]]  
see also: [[Token and privileges]]  
back to [[00 Index]]

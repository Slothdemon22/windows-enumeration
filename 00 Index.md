---
title: 00 Index
area: windows
type: reference
source: CPTS Windows PrivEsc module; personal field notes
updated: 2026-12-24
tags: [windows, enumeration]
---
# Windows enumeration

How to **find** a way to higher privileges on a Windows box. The attacks are in the CPTS notes, linked at the bottom of each note.

**On a new box:** paste [First pass commands](00%20Start%20Here/First%20pass%20commands.md), look up what you see in the [Findings checklist](00%20Start%20Here/Findings%20checklist.md), then go through folders 02 to 07 in order. If the box is in a domain, continue with 08.

**Looking for something?** In Obsidian press `Ctrl+O` and type a word like `potato`, `unquoted`, `icacls` or `pivot`. Every note has extra search names.

## 00 Start Here: open these first

The commands to paste on a new box, and the table that tells you what a result means.

| Note | What it is for |
| --- | --- |
| [First pass commands](00%20Start%20Here/First%20pass%20commands.md) | One read-only block to paste as soon as you have a shell. |
| [Findings checklist](00%20Start%20Here/Findings%20checklist.md) | “I see X”: what it means, how to confirm it, where to go. |
| [Vault rules](00%20Start%20Here/Vault%20rules.md) | How to add notes without making a mess. |

## 01 PowerShell: learn the tool

How PowerShell works and how to figure out a command alone. Together because you need them on any box, whatever you are looking for. Skip once you know them.

| Note | What it is for |
| --- | --- |
| [Getting help - cmd vs PowerShell](01%20PowerShell/Getting%20help%20-%20cmd%20vs%20PowerShell.md) | Which shell am I in, and how do I ask it for help? |
| [Survival kit](01%20PowerShell/Survival%20kit.md) | The basics: objects, the pipeline, everyday commands, shortcuts. |
| [Filtering and output](01%20PowerShell/Filtering%20and%20output.md) | Keep only the rows and columns you want, and unpack cells that show a class name. |
| [Finding commands and objects](01%20PowerShell/Finding%20commands%20and%20objects.md) | Work out any command yourself: find it, see what it returns, see what it accepts. |
| [Classes methods and enums](01%20PowerShell/Classes%20methods%20and%20enums.md) | The .NET side: `.` vs `::`, reading a method, listing fixed values. |

## 02 System and Users: who and where am I?

The machine, your account and its rights. Together because these answers decide which paths are possible.

| Note | What it is for |
| --- | --- |
| [Situational awareness](02%20System%20and%20Users/Situational%20awareness.md) | What box is this: OS, patch level, domain, PATH, odd folders. |
| [Token and privileges](02%20System%20and%20Users/Token%20and%20privileges.md) | What my account may do, and which privileges are a quick win. |
| [Users and groups](02%20System%20and%20Users/Users%20and%20groups.md) | Who else is here, which groups matter, how to read a SID. |
| [UAC and integrity levels](02%20System%20and%20Users/UAC%20and%20integrity%20levels.md) | Why an admin account can still get access denied. |

## 03 Programs and Services: what runs here?

Everything that runs or is installed. Together because a program with more rights than you is what you try to take over.

| Note | What it is for |
| --- | --- |
| [Processes](03%20Programs%20and%20Services/Processes.md) | What is running right now, and as whom. |
| [Services](03%20Programs%20and%20Services/Services.md) | Background programs, often SYSTEM: account, path, and can I change them? |
| [Tasks and autostart](03%20Programs%20and%20Services/Tasks%20and%20autostart.md) | Programs that start by themselves, on a schedule or at logon. |
| [Named pipes](03%20Programs%20and%20Services/Named%20pipes.md) | Channels programs use to talk, and who may use them. |
| [Installed software](03%20Programs%20and%20Services/Installed%20software.md) | Every installed program and its version, ready to look up. |
| [Patches and drivers](03%20Programs%20and%20Services/Patches%20and%20drivers.md) | Which updates are missing, and which drivers look odd. |

## 04 Permissions and Registry: what can I change?

Permissions and settings. Together because a finding from folder 03 only counts if you can change its file or its registry key.

| Note | What it is for |
| --- | --- |
| [Permissions and ACLs](04%20Permissions%20and%20Registry/Permissions%20and%20ACLs.md) | How to read who can do what to a file, folder or key. |
| [Finding writable files](04%20Permissions%20and%20Registry/Finding%20writable%20files.md) | Scan services and PATH folders for things I can change. |
| [Registry basics](04%20Permissions%20and%20Registry/Registry%20basics.md) | Keys, values and hives, and which command reads which. |
| [Registry privesc checks](04%20Permissions%20and%20Registry/Registry%20privesc%20checks.md) | Autoruns, AlwaysInstallElevated, service keys, stored passwords. |

## 05 Credentials: any passwords lying around?

Where to look, what an encrypted one looks like, and how to use one.

| Note | What it is for |
| --- | --- |
| [Credential hunting](05%20Credentials/Credential%20hunting.md) | Quick wins first: history, saved logins, install files. |
| [Searching files for passwords](05%20Credentials/Searching%20files%20for%20passwords.md) | The slower search: by name, by content, and a list of places to open by hand. |
| [DPAPI and encrypted credentials](05%20Credentials/DPAPI%20and%20encrypted%20credentials.md) | Saved secrets I can see but not read, and who can open them. |
| [Using a found password](05%20Credentials/Using%20a%20found%20password.md) | Run a program or open a shell as that user. |

## 06 Network: what can this box reach?

Other networks, name servers, shares, and ports hidden from outside.

| Note | What it is for |
| --- | --- |
| [Networks and routes](06%20Network/Networks%20and%20routes.md) | Which networks this box sits on, and which it can route to. |
| [DNS and shares](06%20Network/DNS%20and%20shares.md) | Find the domain controller, file servers and network drives. |
| [Listening ports](06%20Network/Listening%20ports.md) | Services only this box can see, and which program owns each port. |
| [Firewall](06%20Network/Firewall.md) | Which ports the firewall lets in. |

## 07 Defences and Tools: what will stop my tools?

Antivirus, blocking and logging, next to file transfer, because you check the first before you do the second.

| Note | What it is for |
| --- | --- |
| [Antivirus and AppLocker](07%20Defences%20and%20Tools/Antivirus%20and%20AppLocker.md) | Will my tool be deleted or blocked? |
| [PowerShell limits and logging](07%20Defences%20and%20Tools/PowerShell%20limits%20and%20logging.md) | What PowerShell will let me do, and what it writes down. |
| [File transfer](07%20Defences%20and%20Tools/File%20transfer.md) | Get tools onto the box and results off it. |
| [Enumeration tools](07%20Defences%20and%20Tools/Enumeration%20tools.md) | winPEAS, PowerUp and friends: what each one is for. |

## 08 Active Directory: what is in the domain?

Everything about the domain and not just this box. It has its own page, [AD Index](08%20Active%20Directory/AD%20Index.md), which lists every note and what each finding means.

| Subfolder | What it is for |
| --- | --- |
| 01 Concepts | Domains, forests, Kerberos and NTLM in plain words. |
| 02 First Look | Find the domain and its controllers, choose a tool, map it with BloodHound. |
| 03 Users and Groups | Users, nested groups, password policy, weak Kerberos settings. |
| 04 Computers and Shares | Machines, logged-on admins, where I can log in, shares and SYSVOL. |
| 05 Rights and Trusts | Object permissions, Group Policy, LAPS, certificates, other domains. |

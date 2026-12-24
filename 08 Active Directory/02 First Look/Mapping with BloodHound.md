---
title: Mapping with BloodHound
aliases: [sharphound, attack paths]
area: windows
type: enumeration
source: CPTS AD Enumeration & Attacks module; personal CPTS notes
updated: 2026-12-24
tags: [windows, enumeration, ad]
---
# Mapping with BloodHound

BloodHound collects users, groups, sessions and permissions, then draws who can reach what. It finds chains of small rights that you would not spot in lists.

## Collect the data

SharpHound runs on a domain host as any domain user and writes a zip.

```powershell
.\SharpHound.exe -c All --zipfilename <name>       # everything, and it contacts every computer
.\SharpHound.exe -c DCOnly                         # asks only the DC: quieter, but no sessions
```

Copy the zip to your own machine ([[File transfer]]) and load it into the BloodHound app.

## What to look at first

Mark every account you control as **Owned**, then ask for paths from there.

| Look for | Tells me |
| --- | --- |
| Shortest path from owned objects | what I can reach from here |
| Shortest paths to Domain Admins | the main routes in this domain |
| Kerberoastable and AS-REP roastable users | see [[Weak Kerberos accounts]] |
| Outbound object control on my user | rights I hold over others, see [[AD object permissions]] |
| `AdminTo`, `CanRDP`, `CanPSRemote`, `SQLAdmin` | where I can log in, see [[Where can I log in]] |

## Common mistakes

- Mixing versions. Legacy BloodHound and BloodHound CE each need their own collector, or the zip won’t load.
- Trusting old sessions. Logged-on users change by the hour, so collect sessions again later.
- Forgetting your groups. Your rights often come from a group you are nested in.

---
→ attack: [[BloodHound]] · [[ACL-Abuse]]  
see also: [[AD tools and queries]] · [[AD object permissions]]  
back to [[AD Index]]

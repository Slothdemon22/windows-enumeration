---
title: AD building blocks
aliases: [domain, forest, ou, distinguished name]
area: windows
type: concept
source: CPTS AD Enumeration & Attacks module; personal CPTS notes
updated: 2026-12-24
tags: [windows, ad]
---
# AD building blocks

A company with hundreds of PCs does not manage them one by one. **Active Directory (AD)** is the central database of its users, computers and rules. Any normal user can read most of it, which is why enumeration works so well here.

## The pieces

Read this once, and the output of the other notes makes sense.

| Piece | What it is | Why I care |
| --- | --- | --- |
| Domain | one group of users and computers with shared logins | my login may work on many hosts |
| Domain controller (DC) | the server that holds the database and checks logins | owning it means owning the domain |
| Object | one entry: a user, group, computer or policy | each has attributes I can read |
| OU | a folder of objects | policies are linked to it |
| GPO | settings pushed to the computers and users in an OU | whoever edits it controls those computers |
| Forest | one or more domains that share a schema and trust each other | the real security border, not the domain |
| Trust | a link that lets users of one domain log in to another | a path to the next domain |
| SYSVOL | a share on every DC with scripts and policies | every domain user can read it |

## How objects are named

The same user shows up under several names. Tools ask for different ones.

| Name | Looks like |
| --- | --- |
| `sAMAccountName` | `jdoe` (a computer ends in `$`: `PC01$`) |
| UPN | `jdoe@domain.local` |
| Distinguished name (DN) | `CN=John Doe,OU=Sales,DC=domain,DC=local` |
| SID | `S-1-5-21-<domain part>-1105` |

A domain SID works like a local one (see [[Users and groups]]): the last number is the RID.

| RID | Who |
| --- | --- |
| `500` | built-in Administrator |
| `502` | `krbtgt`, the account whose key signs Kerberos tickets |
| `512` | Domain Admins |
| `513` | Domain Users |
| `519` | Enterprise Admins (forest root domain only) |

## Common mistakes

- Treating the domain as the border. Domains in one forest trust each other, so one lost domain usually puts the whole forest at risk.
- Mixing up local and domain accounts. `PC01\admin` exists on one PC, `DOMAIN\admin` in the whole domain.

---
see also: [[AD logins - Kerberos and NTLM]] · [[Finding the domain]]  
back to [[AD Index]]

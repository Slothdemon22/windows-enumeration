---
title: AD Index
aliases: [active directory, ad enum, ad checklist]
area: windows
type: reference
source: CPTS AD Enumeration & Attacks module; personal CPTS notes
updated: 2026-12-24
tags: [windows, enumeration, ad]
---
# Active Directory enumeration

For when the box belongs to a domain. A normal domain user can read most of the domain, so you need no admin rights for almost all of this.

**On a domain box:** [Finding the domain](02%20First%20Look/Finding%20the%20domain.md), then [AD tools and queries](02%20First%20Look/AD%20tools%20and%20queries.md), then subfolders 03 to 05 in order. The commands run from Windows. For the same job from Kali, see [[AD-Enum-From-Linux]] in the CPTS vault.

## 01 Concepts

Read these once. They explain the words the other notes use.

| Note | What it is for |
| --- | --- |
| [AD building blocks](01%20Concepts/AD%20building%20blocks.md) | What a domain, DC, forest, OU and GPO are. |
| [AD logins - Kerberos and NTLM](01%20Concepts/AD%20logins%20-%20Kerberos%20and%20NTLM.md) | How a login is proven, and why tools fail over WinRM. |

## 02 First Look

Start here on a real box: find the domain, pick a tool, map it.

| Note | What it is for |
| --- | --- |
| [Finding the domain](02%20First%20Look/Finding%20the%20domain.md) | Am I in a domain, which one, and where is the DC? |
| [AD tools and queries](02%20First%20Look/AD%20tools%20and%20queries.md) | Which tool to use, and how to query AD with nothing installed. |
| [Mapping with BloodHound](02%20First%20Look/Mapping%20with%20BloodHound.md) | Collect everything once and see the paths as a graph. |

## 03 Users and Groups

The people. Together because a password or a group membership is the most common way up.

| Note | What it is for |
| --- | --- |
| [Domain users](03%20Users%20and%20Groups/Domain%20users.md) | List accounts, and spot notes, old passwords and admins. |
| [Domain groups](03%20Users%20and%20Groups/Domain%20groups.md) | Who the real admins are, through nested groups. |
| [Domain password policy](03%20Users%20and%20Groups/Domain%20password%20policy.md) | Lockout and length rules. Read this before trying any password. |
| [Weak Kerberos accounts](03%20Users%20and%20Groups/Weak%20Kerberos%20accounts.md) | Accounts with an SPN, no preauthentication, or delegation. |

## 04 Computers and Shares

The machines, who is on them, and the files they share.

| Note | What it is for |
| --- | --- |
| [Domain computers and sessions](04%20Computers%20and%20Shares/Domain%20computers%20and%20sessions.md) | Which machines exist, and where admins are logged on. |
| [Where can I log in](04%20Computers%20and%20Shares/Where%20can%20I%20log%20in.md) | Hosts where my user has admin, RDP, WinRM or SQL access. |
| [Domain shares and SYSVOL](04%20Computers%20and%20Shares/Domain%20shares%20and%20SYSVOL.md) | Files every user can read, with old passwords in them. |

## 05 Rights and Trusts

Who may change what, inside the domain and across to other domains.

| Note | What it is for |
| --- | --- |
| [AD object permissions](05%20Rights%20and%20Trusts/AD%20object%20permissions.md) | Which users, groups or computers my account can change. |
| [Group Policy](05%20Rights%20and%20Trusts/Group%20Policy.md) | Which policies apply, and can I edit one? |
| [LAPS checks](05%20Rights%20and%20Trusts/LAPS%20checks.md) | Are local admin passwords in AD, and who can read them? |
| [Certificate services](05%20Rights%20and%20Trusts/Certificate%20services.md) | Is there a CA, and which templates are risky? |
| [Domain trusts](05%20Rights%20and%20Trusts/Domain%20trusts.md) | Which other domains are connected, and in which direction. |

## What I found, and what it means

| If you see | It means | Note |
| --- | --- | --- |
| An enabled user account with an SPN | its ticket can be cracked offline | [Weak Kerberos accounts](03%20Users%20and%20Groups/Weak%20Kerberos%20accounts.md) |
| An account without preauthentication | its reply can be cracked offline | [Weak Kerberos accounts](03%20Users%20and%20Groups/Weak%20Kerberos%20accounts.md) |
| A password in a description | log in as that user | [Domain users](03%20Users%20and%20Groups/Domain%20users.md) |
| `cpassword` in SYSVOL | it can be decrypted | [Domain shares and SYSVOL](04%20Computers%20and%20Shares/Domain%20shares%20and%20SYSVOL.md) |
| No lockout threshold | password guessing will not lock anyone out | [Domain password policy](03%20Users%20and%20Groups/Domain%20password%20policy.md) |
| `GenericAll`, `WriteDacl` or similar for my group | I can take over that object | [AD object permissions](05%20Rights%20and%20Trusts/AD%20object%20permissions.md) |
| A GPO I can edit | control of every computer it applies to | [Group Policy](05%20Rights%20and%20Trusts/Group%20Policy.md) |
| A LAPS password I can read | local admin on that computer | [LAPS checks](05%20Rights%20and%20Trusts/LAPS%20checks.md) |
| My user can RDP, WinRM or SQL to a host | a new box to enumerate | [Where can I log in](04%20Computers%20and%20Shares/Where%20can%20I%20log%20in.md) |
| A Domain Admin session on a normal host | that host is a target | [Domain computers and sessions](04%20Computers%20and%20Shares/Domain%20computers%20and%20sessions.md) |
| A certificate template open to Domain Users | possible login as someone else | [Certificate services](05%20Rights%20and%20Trusts/Certificate%20services.md) |
| A parent, child or trusted domain | a path onward, if it is in scope | [Domain trusts](05%20Rights%20and%20Trusts/Domain%20trusts.md) |

---
back to [00 Index](../00%20Index.md)

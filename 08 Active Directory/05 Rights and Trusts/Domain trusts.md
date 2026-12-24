---
title: Domain trusts
aliases: [trusts, foreign members, child domain]
area: windows
type: enumeration
source: CPTS AD Enumeration & Attacks module; personal CPTS notes
updated: 2026-12-24
tags: [windows, enumeration, ad]
---
# Domain trusts

A trust lets users from one domain use another. It tells you where you could go next, and it is also where scope often ends, so check your scope first.

## List the trusts

Three tools, same answer.

```powershell
nltest /domain_trusts /all_trusts                          # built in
Get-ADTrust -Filter * | Select-Object Name, Direction, IntraForest, ForestTransitive, SIDFilteringQuarantined
Get-DomainTrustMapping                                     # PowerView: follows trusts it can reach
```

## Read the result

Direction is the part people get wrong.

| Field | Means |
| --- | --- |
| `Inbound` | the other domain trusts mine: my users can be given access **there** |
| `Outbound` | my domain trusts the other: their users can be given access **here** |
| `Bidirectional` | both |
| `IntraForest = True` | same forest, such as parent and child: very strong trust |
| `ForestTransitive = True` | a trust with another forest |

## Users who cross over

People from one domain in the groups of another are a ready-made path.

```powershell
Get-DomainForeignGroupMember -Domain <other>        # PowerView: outsiders in that domain's groups
Get-DomainForeignUser                                      # PowerView: my domain's users in other domains' groups
Get-ADUser -Filter * -Server <other> | Select-Object SamAccountName      # list the other domain's users
```

## What’s interesting

- A child or parent domain in the same forest.
- The same admin name in both domains: the password may be reused.
- A user from your domain in an admin group of the other one.

## Common mistakes

- Reading `Inbound` as “they can log in here”. It is the reverse.
- Enumerating a trusted domain that is out of scope. Ask first.

---
→ attack: [[AD-Trust-Enumeration]] · [[Trust-Child-to-Parent]] · [[Trust-Cross-Forest]]  
see also: [[AD building blocks]] · [[Finding the domain]]  
back to [[AD Index]]

---
title: Firewall
area: windows
type: enumeration
source: CPTS Windows PrivEsc module; personal field notes
updated: 2026-12-24
tags: [windows, enumeration, networking]
---
# Firewall

The firewall decides whether an open port can be reached from outside. This note reads its rules without changing them.

## Firewall (read only)

A listening port is reachable only if **an enabled inbound Allow rule matches it on the active profile** (and no Block rule does). Otherwise the default inbound action (normally Block) applies.

```powershell
Get-NetFirewallProfile | Select-Object Name, Enabled, DefaultInboundAction, DefaultOutboundAction
Get-NetConnectionProfile | Select-Object InterfaceAlias, NetworkCategory     # Public / Private / DomainAuthenticated
(Get-NetFirewallRule | Where-Object { $_.Enabled -eq 'True' -and $_.Direction -eq 'Inbound' -and $_.Action -eq 'Allow' }).Count
netsh advfirewall show allprofiles
```

A rule is split into pieces. Search the piece that holds what you know, then follow it back to the rule:

| You know | Start from | Then |
| --- | --- | --- |
| a port | `Get-NetFirewallPortFilter \| Where-Object LocalPort -eq '445'` | `\| Get-NetFirewallRule` |
| a program | `Get-NetFirewallApplicationFilter \| Where-Object Program -like '*app*'` | `\| Get-NetFirewallRule` |
| a remote address | `Get-NetFirewallAddressFilter` | `\| Get-NetFirewallRule` |
| a rule name | `Get-NetFirewallRule -DisplayName '<name>'` | `\| Get-NetFirewallPortFilter` |

Show `DisplayName, Enabled, Direction, Action, Profile` on the result. Block beats Allow. Some filters need an elevated shell (“Access is denied” means the list may be incomplete).

## What’s interesting

- A disabled firewall profile, or allow rules for any program from any address.

---
see also: [[Listening ports]]  
back to [[00 Index]]

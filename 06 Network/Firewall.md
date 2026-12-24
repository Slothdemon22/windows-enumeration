---
title: Firewall
aliases: [netsh advfirewall, firewall rules]
area: windows
type: enumeration
source: CPTS Windows PrivEsc module; personal field notes
updated: 2026-12-24
tags: [windows, enumeration, networking]
---
# Firewall

The firewall decides whether an open port can be reached from outside. This note reads its rules without changing them.

## Is the firewall on?

A listening port is reachable only if **an enabled inbound Allow rule matches it on the active profile** (and no Block rule does). Otherwise the default inbound action (normally Block) applies.

```powershell
Get-NetFirewallProfile | Select-Object Name, Enabled, DefaultInboundAction, DefaultOutboundAction
Get-NetConnectionProfile | Select-Object InterfaceAlias, NetworkCategory     # Public / Private / DomainAuthenticated
(Get-NetFirewallRule | Where-Object { $_.Enabled -eq 'True' -and $_.Direction -eq 'Inbound' -and $_.Action -eq 'Allow' }).Count
netsh advfirewall show allprofiles
```

## Which rule covers this port or program?

A rule is split into pieces. Search the piece that holds what you know, then follow it back to the rule:

| You know | Start from | Then |
| --- | --- | --- |
| a port | `Get-NetFirewallPortFilter \| Where-Object LocalPort -eq '445'` | `\| Get-NetFirewallRule` |
| a program | `Get-NetFirewallApplicationFilter \| Where-Object Program -like '*app*'` | `\| Get-NetFirewallRule` |
| a remote address | `Get-NetFirewallAddressFilter` | `\| Get-NetFirewallRule` |
| a rule name | `Get-NetFirewallRule -DisplayName '<name>'` | `\| Get-NetFirewallPortFilter` |

For example, every rule for port 445:

```powershell
Get-NetFirewallPortFilter | Where-Object LocalPort -eq '445' | Get-NetFirewallRule |
  Select-Object DisplayName, Enabled, Direction, Action, Profile
```

Block beats Allow. Some filters need an elevated shell (“Access is denied” means the list may be incomplete).

## What’s interesting

- A disabled firewall profile, or allow rules for any program from any address.
- `DefaultOutboundAction` is `Block`: a connection back to your machine may only work on allowed ports, such as 80 or 443.

## Common mistakes

- Testing a port from the box itself. The firewall doesn’t stop local connections, so test from outside.

---
see also: [[Listening ports]]  
back to [[00 Index]]

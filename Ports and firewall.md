---
title: Ports and firewall
area: windows
type: enumeration
source: CPTS Windows PrivEsc module; personal field notes
updated: 2026-12-24
tags: [windows, enumeration, networking]
---
# Ports and firewall

A service that listens only on this machine is invisible from outside but reachable now that you’re on the box. This note finds those ports, who owns them, and what the firewall lets through.

## Listening ports and who owns them

Which programs wait for connections, and from where they accept them.

```powershell
Get-NetTCPConnection -State Listen |
  Select-Object LocalAddress, LocalPort, OwningProcess,
    @{Name='Process'; Expression={ (Get-Process -Id $_.OwningProcess -ErrorAction SilentlyContinue).ProcessName }} |
  Sort-Object LocalPort
Get-NetUDPEndpoint | Select-Object LocalAddress, LocalPort, OwningProcess     # UDP has no State
netstat -ano                                                                  # old tool: -a all, -n numeric, -o PID
netstat -anob                                                                 # -b adds program name (elevated)
```

**Read `LocalAddress` as “which door”:**

| LocalAddress | Who can connect |
| --- | --- |
| `0.0.0.0` / `::` | every interface: other hosts too (if the firewall allows) |
| a specific IP like `192.168.1.8` | only via that address |
| `127.0.0.1` / `::1` | **only this machine**: not visible from outside |

| Port | Service |
| --- | --- |
| 135 / 139 / 445 | RPC / NetBIOS / SMB file sharing (PID 4 = System) |
| 3389 | RDP |
| 5985 / 5986 | WinRM (PowerShell remoting) HTTP / HTTPS |
| 1433 / 3306 / 5432 | MSSQL / MySQL / PostgreSQL |
| 80 / 443 / 8080 | web servers and admin panels |
| 49664–49700 | Windows dynamic RPC: normal |

**Connection states:** `Listen` (waiting), `Established` (live conversation), `Bound` (port reserved, nothing yet), `TimeWait` (closed, cooling down: ignore).

**Who’s talking to whom:**

```powershell
Get-NetTCPConnection -State Established | Where-Object RemoteAddress -notin '127.0.0.1','::1' |
  Select-Object LocalPort, RemoteAddress, RemotePort,
    @{N='Process'; E={ (Get-Process -Id $_.OwningProcess -ErrorAction SilentlyContinue).ProcessName }} |
  Group-Object Process | Sort-Object Count -Descending
```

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

## Reachability tests (own or authorised machines only)

Can this box reach a host and port? A quick yes or no from PowerShell.

```powershell
Test-NetConnection 127.0.0.1 -Port 445            # TcpTestSucceeded True/False
Test-NetConnection <ip> -Port 5985
Test-NetConnection <ip> -TraceRoute
1..1024 | ForEach-Object { try { if ((New-Object Net.Sockets.TcpClient).ConnectAsync('<ip>',$_).Wait(100)) { "open $_" } } catch {} }   # quick port sweep
```

## What’s interesting

- Services on `127.0.0.1` only, owned by SYSTEM processes or third-party software: local attack surface (web admin panels, databases, vendor APIs). Port-forward them to your machine to look closer.
- WinRM (5985) or RDP (3389) open: a way to log in with found credentials.
- A disabled firewall profile, or allow rules for any program from any address.

## Common mistakes

- Treating every `0.0.0.0` listener as exposed: the firewall and the network path decide reachability.
- Ignoring IPv6: a global IPv6 address often has no NAT in front of it.
- Filtering `-ne` against a list instead of `-notin`.

---
→ attack: [[CPTS/40-PrivEsc/Windows-Vulnerable-Software|Windows-Vulnerable-Software]] · [[CPTS/60-Pivoting/Windows-Port-Forwarding|Windows-Port-Forwarding]]  
see also: [[Networking]] · [[Processes services tasks]]  
back to [[00 Index]]

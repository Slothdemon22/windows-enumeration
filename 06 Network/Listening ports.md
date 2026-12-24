---
title: Listening ports
aliases: [netstat, localhost ports, port scan]
area: windows
type: enumeration
source: CPTS Windows PrivEsc module; personal field notes
updated: 2026-12-24
tags: [windows, enumeration, networking]
---
# Listening ports

A service that listens only on this machine is invisible from outside but reachable now that you’re on the box. This note finds those ports and who owns them.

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

## Who can reach the port?

Read `LocalAddress` as “which door”.

| LocalAddress | Who can connect |
| --- | --- |
| `0.0.0.0` / `::` | every interface: other hosts too (if the firewall allows) |
| a specific IP like `192.168.1.8` | only via that address |
| `127.0.0.1` / `::1` | **only this machine**: not visible from outside |

**What a finding looks like:**

```
LocalAddress  LocalPort  OwningProcess  Process
0.0.0.0       445        4              System     <- normal, everyone sees it
127.0.0.1     8080       3120           java       <- finding: a web app only this box can open
```

Open it from the box with `curl.exe http://127.0.0.1:<port>`.

## Common ports

What usually sits behind a number.

| Port | Service |
| --- | --- |
| 135 / 139 / 445 | RPC / NetBIOS / SMB file sharing (PID 4 = System) |
| 3389 | RDP |
| 5985 / 5986 | WinRM (PowerShell remoting) HTTP / HTTPS |
| 1433 / 3306 / 5432 | MSSQL / MySQL / PostgreSQL |
| 80 / 443 / 8080 | web servers and admin panels |
| 49664–49700 | Windows dynamic RPC: normal |

**Connection states:** `Listen` (waiting), `Established` (live conversation), `Bound` (port reserved, nothing yet), `TimeWait` (closed, cooling down: ignore).

## Who is talking to whom?

Live connections show which servers this box uses, and which program does it.

```powershell
Get-NetTCPConnection -State Established | Where-Object RemoteAddress -notin '127.0.0.1','::1' |
  Select-Object LocalPort, RemoteAddress, RemotePort,
    @{N='Process'; E={ (Get-Process -Id $_.OwningProcess -ErrorAction SilentlyContinue).ProcessName }} |
  Group-Object Process | Sort-Object Count -Descending
```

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

## Common mistakes

- Treating every `0.0.0.0` listener as exposed: the firewall and the network path decide reachability.
- Ignoring IPv6: a global IPv6 address often has no NAT in front of it.
- Filtering `-ne` against a list instead of `-notin`.

---
→ attack: [[Windows-Vulnerable-Software]] · [[Windows-Port-Forwarding]]  
see also: [[Firewall]] · [[Processes]]  
back to [[00 Index]]

---
title: Networking
area: windows
type: enumeration
source: CPTS Windows PrivEsc module; personal field notes
updated: 2026-12-24
tags: [windows, enumeration, networking]
---
# Networking

For privesc, the network view answers two questions: **what services listen only on this machine** (see [[Ports and firewall]]) and **what other networks this machine can reach** (pivoting).

## Adapters and addresses

Which network cards are up and which networks this box sits on.

```powershell
Get-NetAdapter | Where-Object Status -eq Up | Select-Object Name, InterfaceDescription, Status, LinkSpeed, Virtual, MacAddress
Get-NetIPConfiguration | Select-Object InterfaceAlias, IPv4Address, IPv4DefaultGateway, DNSServer
Get-NetIPAddress -AddressFamily IPv4 | Where-Object IPAddress -notlike '169.254*' | Select-Object InterfaceAlias, IPAddress, PrefixLength, PrefixOrigin
ipconfig /all                                   # text, but complete in one go
```

**Reading addresses at a glance**

| Address | Type | Care? |
| --- | --- | --- |
| `10.x.x.x`, `172.16–31.x.x`, `192.168.x.x` | private LAN | **yes**: the networks this box is on |
| `100.64–127.x.x` | carrier-grade NAT, Tailscale and other VPNs | **yes** |
| `2xxx:` / `3xxx:` IPv6 | global (public) IPv6 | **yes**, often forgotten |
| `fc..` / `fd..` IPv6 | unique local (private IPv6) | yes |
| `169.254.x.x` | APIPA: self-assigned when DHCP failed | no |
| `fe80::...%N` | IPv6 link-local, always present; `%N` = interface index | no |
| `127.x.x.x`, `::1` | loopback, this machine | no |

`PrefixLength` 24 = mask `255.255.255.0` (254 hosts). `PrefixOrigin` `Dhcp` vs `Manual` tells you whether the address is static.

**Two or more real adapters on different networks = a pivot point.**

## Routes

Where the box sends traffic. A route to a subnet you did not know about is a new network to reach.

```powershell
Get-NetRoute -AddressFamily IPv4 | Select-Object DestinationPrefix, NextHop, InterfaceAlias, RouteMetric | Sort-Object DestinationPrefix
Get-NetRoute | Where-Object { $_.NextHop -notin '0.0.0.0','::' }     # only routes through a router
route print
```

| Row | Meaning |
| --- | --- |
| `0.0.0.0/0` via `192.168.1.1` | default route: everything else goes to that router |
| `::/0` via `fe80::...` | IPv6 default route |
| `NextHop 0.0.0.0` or `::` | on-link: reachable directly, no router |
| `/32` or `/128` | a single address (yourself, broadcast): ignore |
| `10.10.20.0/24` via `192.168.1.5` | **another network behind a router**: pivot target |

Most specific prefix wins; then lowest metric.

## Reading `route print` in full

`route print` repeats a lot and looks noisy, but it is one table, grouped. Read the `IPv4 Route Table` column by column: **Network Destination, Netmask, Gateway, Interface, Metric.** A packet's destination is matched against every row; the row with the **longest matching netmask** wins, and on a tie the **lowest metric** wins.

Why the same destinations appear many times:

| Row pattern | What it is | Care? |
| --- | --- | --- |
| `0.0.0.0` mask `0.0.0.0` | the default route (matches everything); one per interface that has a gateway, which is why you may see two | the Gateway column is the real default gateway |
| `<subnet>` mask `255.255.255.0`, Gateway `On-link` | "this network is directly attached to this card" — no router needed | yes: the networks you are on |
| `<your-ip>` mask `255.255.255.255` | the card's own address (a host route to itself) | no |
| `<subnet>...255` mask `255.255.255.255` | the subnet broadcast address, one per card | no |
| `224.0.0.0` mask `240.0.0.0` | multicast | no |

**On-link** means "reachable directly on this card, send it straight to the host," versus a gateway row meaning "hand it to this router." So each interface contributes its own on-link rows (its subnet, its own IP, its broadcast) plus, if configured, a default route through its gateway. Two cards with two gateways is why `0.0.0.0` shows up twice.

**Spotting a pivot:** a row whose destination is a subnet you are **not** directly on, reached via a gateway, means this box can route into another network you cannot see from outside. Line that up with a second `Up` adapter (Adapters, at the top of this note) and you have a pivot candidate — note the subnet and the interface.

## Neighbours (ARP cache)

IP and MAC addresses of hosts this box talked to recently.

```powershell
Get-NetNeighbor -AddressFamily IPv4 | Where-Object State -ne Permanent | Select-Object IPAddress, LinkLayerAddress, State, InterfaceAlias
arp -a
```

These are hosts this machine talked to recently: other targets on the LAN. `Permanent` entries with MACs `01-00-5E-...` (multicast) or `FF-FF-FF-FF-FF-FF` (broadcast) are noise.

## DNS and the hosts file

Lookup order: **hosts file → DNS cache → DNS server.**

```powershell
Get-DnsClientServerAddress -AddressFamily IPv4 | Select-Object InterfaceAlias, ServerAddresses   # on a domain, often the DC
Resolve-DnsName example.com                       # forward: A (IPv4), AAAA (IPv6), CNAME (alias)
Resolve-DnsName 10.10.10.5                         # reverse: PTR record
Resolve-DnsName example.com -Server 8.8.8.8        # ask a specific server
Resolve-DnsName <name> -NoHostsFile               # skip the hosts file (-DnsOnly also does)
Resolve-DnsName example.com -Type MX              # also NS, TXT, SRV, SOA
Get-DnsClientCache | Select-Object Entry, Data, TimeToLive   # names this box looked up recently
Get-Content C:\Windows\System32\drivers\etc\hosts    # read only
```

`TTL` = seconds the answer may be cached. The hosts file overrides DNS in both directions; it doesn’t support wildcards (`*.domain` lines do nothing). On HTB you add `10.10.x.x name.htb` to your own hosts file for the same reason.

**Domain hints:** `Resolve-DnsName -Type SRV _ldap._tcp.dc._msdcs.<domain>` finds domain controllers.

## Roaming profiles and mapped network drives

On a domain (a university lab, a corporate network), a user's files often live on a file server and follow them to any PC they log into — a roaming profile or redirected folder, delivered over SMB. Finding those shares tells you where the real data (and sometimes credentials) sits, and gives you another host to reach.

```powershell
Get-PSDrive -PSProvider FileSystem   # drives; a 'Root' like \\fileserver\home$ is a network share, not a local disk
net use                              # mapped drives and the server behind each letter
Get-SmbMapping                       # same, as objects
Get-SmbShare                         # shares THIS machine serves out (look for non-default ones)
```

`-PSProvider FileSystem` filters out the registry and `Env:` drives so you see only disks and shares. A `Root` of `\\server\share` is the pointer you want: the server name is a new target, and the share may hold profiles, scripts or configs. `Get-SmbShare` shows what the box you are on exposes to the network — a custom writable share is both a finding and a place to stage files.

## What’s interesting

- More than one real network: pivot. Note routes to other subnets.
- DNS server = domain controller on a domain network.
- Hosts file entries nobody can explain.

## Common mistakes

- Forgetting that `Resolve-DnsName` reads the hosts file first.

---
→ attack: [[CPTS/60-Pivoting/_Checklist-Pivoting|_Checklist-Pivoting]]  
see also: [[Ports and firewall]]  
back to [[00 Index]]

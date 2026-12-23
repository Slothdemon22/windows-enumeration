---
title: DNS and shares
area: windows
type: enumeration
source: CPTS Windows PrivEsc module; personal field notes
updated: 2026-12-24
tags: [windows, enumeration, networking]
---
# DNS and shares

Names point at machines worth knowing: the domain controller, file servers, internal sites. This note finds them through DNS, the hosts file and mapped drives.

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

- DNS server = domain controller on a domain network.
- Hosts file entries nobody can explain.

## Common mistakes

- Forgetting that `Resolve-DnsName` reads the hosts file first.

---
see also: [[Networks and routes]]  
back to [[00 Index]]

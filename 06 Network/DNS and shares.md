---
title: DNS and shares
aliases: [hosts file, nslookup, resolve-dnsname, smb shares, net use]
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

**Find the domain controllers:**

```powershell
Resolve-DnsName -Type SRV _ldap._tcp.dc._msdcs.<domain>
```

## Roaming profiles and mapped network drives

In a company or a university lab, a user's files often live on a file server and follow them to every PC. Those shares are a new target, and often hold scripts, configs and sometimes passwords.

```powershell
Get-PSDrive -PSProvider FileSystem   # drives; a 'Root' like \\fileserver\home$ is a network share, not a local disk
net use                              # mapped drives and the server behind each letter
Get-SmbMapping                       # same, as objects
Get-SmbShare                         # shares THIS machine serves out (look for non-default ones)
```

A `Root` of `\\server\share` is what you want: the server name is a new target. A custom share on this box that you can write to is a finding too.

Shares across a whole domain are in [[Domain shares and SYSVOL]].

## What’s interesting

- DNS server = domain controller on a domain network.
- Hosts file entries nobody can explain.

## Common mistakes

- Forgetting that `Resolve-DnsName` reads the hosts file first.

---
see also: [[Networks and routes]] · [[Finding the domain]]  
back to [[00 Index]]

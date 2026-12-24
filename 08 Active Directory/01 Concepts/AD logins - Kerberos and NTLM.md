---
title: AD logins - Kerberos and NTLM
aliases: [kerberos, ntlm, tgt, tgs, spn, double hop, klist]
area: windows
type: concept
source: CPTS AD Enumeration & Attacks module; personal CPTS notes
updated: 2026-12-24
tags: [windows, ad, kerberos]
---
# AD logins - Kerberos and NTLM

Windows proves who you are to other machines in two ways. **Kerberos** uses tickets from the DC, and **NTLM** uses your password hash. Many AD findings are weak spots in one of these two.

## Kerberos in four steps

You show your password once, get a pass, and then use the pass to get a ticket for each service.

```
1. me  -> DC       "I am jdoe" (a timestamp encrypted with my key = preauthentication)
2. DC  -> me       TGT: my day pass
3. me  -> DC       "here is my TGT, I want the SQL service"
4. DC  -> me       TGS: a ticket for that service, encrypted with the SERVICE account's key
   me  -> service  here is my ticket
```

| Word | Meaning |
| --- | --- |
| TGT | the pass that lets me ask for other tickets |
| TGS / service ticket | a ticket for one service on one host |
| SPN | the name of a service, tied to the account that runs it: `MSSQLSvc/sql01.domain.local:1433` |
| Preauthentication | proving I know the password before the DC sends anything |

Two findings come straight from this: a **user account with an SPN** (step 4 gives me something encrypted with its key), and an account with **preauthentication off** (step 1 is skipped, so anyone can ask).

## Look at my tickets

`klist` shows the tickets in this session.

```powershell
klist                  # look for krbtgt/<DOMAIN> = I hold a TGT
klist purge            # drops my tickets; Windows asks for new ones when needed
```

## When NTLM is used instead

NTLM is the fallback, for example when you reach a host by IP address and not by name. The host sends a random challenge, and the client answers with a value made from the password hash. The password itself is never sent, but the hash alone is enough to log in.

## Common mistakes

- Running AD tools in a WinRM shell and getting empty results or access denied. That session usually has no TGT, so the host can’t ask the DC as you. This is the double hop problem: [[Kerberos-Double-Hop]].
- Using the IP address when you want Kerberos. Use the full host name.

---
→ attack: [[Kerberoasting]] · [[ASREPRoasting]] · [[Pass-the-Ticket-Windows]] · [[Pass-the-Hash]]  
see also: [[AD building blocks]] · [[Weak Kerberos accounts]]  
back to [[AD Index]]

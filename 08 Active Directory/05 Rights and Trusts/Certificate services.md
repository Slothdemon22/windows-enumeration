---
title: Certificate services
aliases: [adcs, certify, ca, templates]
area: windows
type: enumeration
source: CPTS AD Enumeration & Attacks module; personal CPTS notes
updated: 2026-12-24
tags: [windows, enumeration, ad]
---
# Certificate services

Active Directory Certificate Services (AD CS) hands out certificates, and a certificate can be used to log in. A badly set up template can let a normal user get one in an admin’s name.

## Is there a certificate authority?

The CA is listed in AD, so any user can find it.

```powershell
certutil -TCAInfo                                          # built in: lists each CA and tests it
$base = "CN=Enrollment Services,CN=Public Key Services,CN=Services,$((Get-ADRootDSE).configurationNamingContext)"
Get-ADObject -SearchBase $base -LDAPFilter '(objectClass=pKIEnrollmentService)' -Properties dNSHostName, certificateTemplates |
  Select-Object Name, dNSHostName, certificateTemplates
```

## Check the templates

A template sets who may request a certificate and what it can be used for.

```powershell
.\Certify.exe enum-templates --filter-enabled --filter-vulnerable     # GhostPack Certify 2.x
.\Certify.exe find /vulnerable                                         # the same in older 1.x builds
```

## What’s interesting

- A template that Domain Users can enroll in, that allows client authentication **and** lets the requester choose the name in the certificate.
- The web enrollment page (`http://<ca>/certsrv`) on the CA: a relay target.

## Common mistakes

- Skipping this because no CA shows up on your box. The CA is usually its own server.

---
→ attack: [[Pass-the-Certificate]]  
see also: [[AD object permissions]] · [[Domain computers and sessions]]  
back to [[AD Index]]

# Active Directory Security Assessment

**Author:** Sheikh Sabbir Hossain  
**Project type:** Hands-on security lab / portfolio documentation  
**Focus:** Active Directory enumeration, Kerberos security concepts, privilege relationships, attack-path analysis, and defensive recommendations.

## Overview
This repository documents practical Active Directory security learning performed in controlled training environments. It combines conceptual notes with selected original screenshots from TryHackMe's Attacktive Directory room, BloodHound analysis, and the CyberTask Active Directory Attack Lab.

The work is presented as a portfolio case study. It is not an assessment of a real organisation, and no claim is made that the techniques were tested against an unauthorised production environment.

## Scope and evidence
- Active Directory and Kerberos concepts: TGTs, privilege escalation, object permissions, and credential-hash risks.
- Enumeration and service discovery in the intentionally vulnerable training lab.
- BloodHound graph review to understand relationships and potential privilege paths.
- CyberTask lab workflow and completion evidence.
- Defensive controls and secure credential-handling practices.

Screenshots in [`evidence/`](evidence/) are original embedded images extracted from the supplied lab PDF. Pages that visibly contained credential material, password hashes, encoded credentials, or challenge flags were intentionally excluded from this public-ready evidence pack. The images are not edited to fabricate results.

## Repository map
```text
active-directory-security-assessment/
├── README.md
├── docs/
│   ├── methodology.md
│   ├── components-and-architecture.md
│   ├── request-and-authentication-flow.md
│   ├── credential-and-token-handling.md
│   ├── findings-and-mitigations.md
│   └── evidence-index.md
├── diagrams/
│   └── assessment-flow.mmd
└── evidence/
    └── original lab screenshots (selected and screened)
```

## High-level workflow
1. Define the lab scope and identify the target domain/controller information supplied by the training environment.
2. Enumerate exposed services and domain information using the lab's permitted tools.
3. Review Kerberos-related behaviour and directory relationships.
4. Import collected directory data into BloodHound and inspect graph relationships.
5. Validate observations only within the lab and document the security impact.
6. Recommend least-privilege, credential hygiene, monitoring, and directory hardening.

## Components
| Component | Role |
|---|---|
| Training domain controller | Provides AD DS, LDAP, Kerberos, SMB and/or WinRM services in the lab |
| Kali Linux | Assessment workstation for enumeration and analysis |
| Nmap / Impacket utilities | Service discovery and protocol-aware lab enumeration |
| BloodHound + SharpHound | Collects and visualises directory relationships and potential attack paths |
| WinRM / Evil-WinRM | Remote administration protocol/tool shown in the controlled lab workflow |
| TryHackMe / CyberTask | Isolated training platforms providing intentionally vulnerable exercises |

## Safety and responsible use
Use these techniques only on systems you own or are explicitly authorised to assess. Do not reuse, publish, or attempt to authenticate with lab credentials. Never commit passwords, hashes, access tokens, private keys, session cookies, or unredacted secrets.

## Author
**Sheikh Sabbir Hossain**

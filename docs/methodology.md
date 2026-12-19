# Assessment Methodology

## Objective
Understand how common Active Directory weaknesses can be discovered and analysed in a deliberately vulnerable training environment, then translate observations into defensive recommendations.

## Phases
1. **Scope confirmation** — use only the target and network details assigned by the training platform.
2. **Discovery** — identify reachable services and likely directory-related protocols.
3. **Enumeration** — review domain, user, group, share, and authentication information exposed by the lab.
4. **Relationship analysis** — collect permitted directory metadata and inspect BloodHound relationships.
5. **Validation** — verify the meaning of a suspected path in the lab without extending activity beyond scope.
6. **Reporting** — record evidence, impact, limitations, and practical mitigations.

## Concepts reviewed
- Kerberos ticket-granting tickets (TGTs) and the security significance of the KRBTGT account.
- Kerberos pre-authentication and service-account exposure.
- Excessive directory permissions such as GenericAll.
- Credential and password-hash exposure risks.
- Privilege escalation through unsafe identity and access relationships.

## Limitations
This is a training-lab portfolio write-up, not a formal penetration test. No production environment, business impact, or independently verified remediation is claimed. Screenshots provide supporting context but do not replace reproducible logs or a full technical report.

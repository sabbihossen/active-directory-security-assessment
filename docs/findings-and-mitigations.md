# Security Observations and Mitigations

These are learning observations about classes of Active Directory risk. They are not assertions that a specific production organisation was vulnerable.

| Risk area | Potential impact | Defensive recommendation |
|---|---|---|
| Excessive directory permissions | Unauthorised modification of users, groups, or computer objects; possible privilege escalation | Review ACLs regularly, remove unnecessary GenericAll / write permissions, and apply least privilege |
| Weak service-account passwords | Kerberos service-ticket material may be susceptible to offline password guessing | Use long random managed service-account passwords; prefer gMSA where appropriate; monitor service-account use |
| KRBTGT compromise | Forged TGTs may enable broad domain impersonation | Protect domain controllers, monitor privileged access, and follow Microsoft's documented KRBTGT rotation procedure after confirmed compromise |
| Credential/hash exposure | Offline cracking or pass-the-hash style authentication may become possible | Restrict credential access, use unique strong secrets, Credential Guard where supported, and rotate exposed credentials |
| Unnecessary remote management exposure | Expanded lateral-movement opportunities | Limit WinRM to authorised management hosts and groups; enforce firewall rules and strong authentication |
| Inadequate visibility | Suspicious authentication and privilege changes may go unnoticed | Centralise logs; monitor privileged group changes, unusual ticket activity, logons, and directory ACL modifications |

## Validation notes
The source lab evidence demonstrates hands-on interaction with training tasks and BloodHound graphs. Exact exploitability and impact should be validated against the specific lab state before describing an individual finding as confirmed.

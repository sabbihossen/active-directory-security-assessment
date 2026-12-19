# Components and Architecture

## Logical components
| Component | Responsibility |
|---|---|
| Assessment workstation | Runs discovery and analysis tools in the authorised lab |
| Active Directory Domain Services | Central identity, authentication, directory and policy services |
| DNS | Helps clients locate domain services and domain controllers |
| Kerberos | Ticket-based domain authentication |
| LDAP / LDAPS | Directory queries and object information |
| SMB | File and named-pipe access where exposed |
| WinRM | Windows remote management when enabled and authorised |
| SharpHound | Collects selected AD relationship metadata |
| BloodHound | Models relationships as a graph for path analysis |

## Architecture view
```mermaid
flowchart LR
  A[Assessment workstation] -->|DNS discovery| D[Domain controller]
  A -->|LDAP / LDAPS queries| D
  A -->|Kerberos authentication| D
  A -->|SMB enumeration| D
  A -->|Authorised WinRM session| W[Windows lab host]
  A -->|SharpHound collection| C[Directory relationship data]
  C --> B[BloodHound graph analysis]
  B --> R[Attack-path review and defensive recommendations]
```

The diagram is a conceptual representation of the lab workflow, not a packet capture or claim that every protocol was used in every exercise.

# Request and Authentication Flow

## Typical domain authentication flow (Kerberos)
1. A domain client resolves the domain controller through DNS.
2. The client requests a Ticket-Granting Ticket from the Kerberos Key Distribution Center (KDC).
3. The KDC validates the initial authentication and returns a TGT when policy requirements are met.
4. The client presents the TGT to request a service ticket for a target service.
5. The client presents the service ticket to the service; the service validates it and applies authorisation checks.

## Assessment request flow
1. The operator sends a scoped discovery or directory query from the assessment workstation.
2. The target service receives the request and applies its protocol-level and directory permissions.
3. The response exposes only information available to the test identity and service configuration.
4. Enumeration output is reviewed locally; selected directory metadata may be imported into BloodHound.
5. Graph relationships are interpreted to identify excessive privileges or risky paths.

```mermaid
sequenceDiagram
  participant Client as Lab workstation
  participant DNS
  participant KDC as Domain Controller / KDC
  participant Service as Target service
  Client->>DNS: Resolve domain services
  DNS-->>Client: DC / service records
  Client->>KDC: Request TGT
  KDC-->>Client: TGT (if authentication succeeds)
  Client->>KDC: Request service ticket
  KDC-->>Client: Service ticket
  Client->>Service: Authenticated service request
  Service-->>Client: Authorised response or denial
```

The sequence is a standard conceptual Kerberos flow; it does not reproduce any secret or claim to be a capture from the supplied lab.

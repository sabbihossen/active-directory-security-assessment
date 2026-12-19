# Credential and Token Handling

## Security principles
- Keep passwords, NTLM hashes, Kerberos tickets, API keys, session cookies, and access tokens out of source control.
- Use dedicated, low-privilege lab accounts; do not reuse personal or production credentials.
- Store temporary secrets in an approved secret manager or protected local environment, not in command history, screenshots, notes, or `.env` files committed to Git.
- Restrict file permissions on any temporary credential artefacts and securely remove them after the exercise.
- Rotate or invalidate any credential that may have been exposed.
- Treat password hashes and Kerberos tickets as sensitive authentication material: possession may enable offline attacks or impersonation.
- Do not paste tokens into online decoders, public issue trackers, chat rooms, or screenshots.

## Token lifecycle (high level)
1. **Issuance:** an identity provider / KDC issues a ticket or token after authentication.
2. **Presentation:** the client sends the token to the intended service over a protected channel.
3. **Validation:** the service validates signature or ticket integrity, expiry, audience, and applicable policy.
4. **Authorisation:** the service checks the identity's permissions for the requested action.
5. **Expiry / revocation:** short lifetimes, rotation, revocation, and session termination reduce exposure.

## Repository hygiene
Recommended `.gitignore` entries:
```gitignore
.env
.env.*
*.key
*.pem
*.p12
*.pfx
*.kdbx
*.kirbi
*.ccache
*_credentials.txt
*_secrets*
````

Before publishing, review staged changes and screenshots for credentials, hashes, tokens, internal hostnames, personal data, and challenge flags. The evidence pack in this repository intentionally omits source pages that visibly contained credential or flag material.

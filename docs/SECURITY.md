# Security Baseline

This is the initial checklist, not a claim that every control has already been implemented.

## Development baseline

- Keep `.env` out of version control; commit only sanitized `.env.example`.
- Use current supported dependencies and review security advisories.
- Use framework authentication, password hashing, CSRF protections, request validation, authorization policies, and rate limiting.
- Never expose provider credentials to React.
- Avoid logging tokens, session cookies, passwords, message content unless necessary, or sensitive personal data.
- Do not use production personal data in local development or tests.

## Tenant security

- Derive tenant context from authenticated membership, not a trusted client-supplied workspace ID.
- Check ownership and permission on every action.
- Test that users in workspace A cannot read, update, delete, search, export, or trigger jobs for workspace B.
- Apply the same rule to API endpoints, background jobs, attachments, reports, and webhooks.
- Audit platform-administrator access.

## Webhooks (when implemented)

- Verify provider signatures over the raw request body using the correct provider algorithm.
- Reject invalid signatures before processing.
- Persist/deduplicate provider event identifiers and acknowledge only according to a documented reliability strategy.
- Process heavy work asynchronously.
- Treat payload fields and embedded content as untrusted.

## Production

- HTTPS only; secure session cookies and appropriate security headers.
- Least-privilege database and OS accounts.
- Encrypted backups with restoration drills.
- Secret rotation, access review, dependency scanning, structured logs and alerting.
- Document incident response, data retention, export/deletion, and recovery procedures before launch.

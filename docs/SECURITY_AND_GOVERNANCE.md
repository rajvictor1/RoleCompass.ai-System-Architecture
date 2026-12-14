# Security and Governance

- Require authentication for backlog, research, editorial and publishing operations.
- Use role-based access (reader, writer, editor, administrator, publishing approver).
- Store credentials in environment variables or a secret manager; never commit secrets.
- Separate staging and production credentials; use least privilege.
- Validate and size-limit user/provider inputs.
- Treat retrieved pages and model output as untrusted data; defend against prompt injection.
- Apply rate limits, timeouts, bounded retries and idempotency.
- Log security actions without recording secrets or unnecessary personal data.
- Preserve source provenance, prompt/schema versions and audit history.
- Require human editorial approval before CMS staging.
- Require a separate explicit authorization for public publishing.
- Test fabricated citations, unsupported certainty, role stereotyping and injection attempts.
- Before production: backups/restore test, secret rotation, dependency scanning, monitoring, retention policy, incident response and rollback.

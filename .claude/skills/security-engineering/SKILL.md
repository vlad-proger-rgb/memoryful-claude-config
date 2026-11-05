---
name: security-engineering
description: Security guidance for implementing or reviewing authentication, authorization, sessions, credentials, tokens, secrets, personal data, cryptography, logging, API security, database access, external integrations, and security tests. Requires consulting authoritative documentation when making security-sensitive decisions.
---

# Security Engineering

## 1. Authoritative Documentation

Do not rely solely on model knowledge or generic conventions for security-sensitive decisions. Consult relevant, current, authoritative documentation.

### Primary references

**OWASP**
- [Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
- [Application Security Verification Standard (ASVS)](https://owasp.org/www-project-application-security-verification-standard/)
- [OWASP Top 10](https://owasp.org/Top10/)

Use individual Cheat Sheets relevant to the implementation, particularly Logging, Authentication, Authorization, Session Management, Password Storage, Secrets Management, Cryptographic Storage, Input Validation, Error Handling, and REST Security.

**Technology-specific references**
- [Python](https://docs.python.org/3/)
- [FastAPI](https://fastapi.tiangolo.com/)
- [SQLAlchemy](https://docs.sqlalchemy.org/)
- [Celery](https://docs.celeryq.dev/)
- [Redis](https://redis.io/docs/)
- [PostgreSQL](https://www.postgresql.org/docs/)
- [NIST](https://csrc.nist.gov/)
- [IETF RFCs](https://www.rfc-editor.org/)

### Documentation retrieval rules

1. Identify the relevant security concern and consult the specific documentation, not just its landing page.
2. Prefer primary sources over blogs, tutorials, AI-generated content, and third-party summaries.
3. Verify applicability to the technologies and versions actually used.
4. Distinguish documented requirements from recommendations and project-specific decisions.
5. Never claim to have consulted documentation that was not actually retrieved and inspected.
6. If documentation is unavailable or ambiguous, state the limitation rather than inventing requirements.

Use available web search or documentation retrieval tools. Do not introduce MCP servers or other dependencies solely for documentation access without verifying their provenance and necessity.

## 2. Project Logging Policy

Reference: [OWASP Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html).

- Use `logging.getLogger(__name__)`; never use `print()` for application logging. Ruff `T20` enforces this outside `scripts/`.
- Never log credentials, passwords, login codes, access/refresh tokens, decoded token payloads, cookies, private keys, or other secrets.
- Never log journal entries, private notes, or user-generated content.
- Avoid direct personal identifiers, including email addresses. Prefer `user_id`, session IDs, or record IDs when identification is necessary.
- Treat IP addresses as potentially personal data. Log only when justified by a security or operational requirement.
- DEBUG is not a safe place for sensitive information. Changing the logging level must never expose secrets.
- Never dump entire request bodies, forms, ORM objects, or arbitrary dictionaries. Log explicitly selected, reviewed fields.
- Sanitize untrusted values to prevent log injection, including CR/LF manipulation.
- Never expose sensitive information through API error responses or exception messages.
- Protect log access, retention, and storage appropriately.
- SQLAlchemy query echo and bound-parameter logging must remain disabled in production.

Container stdout and stderr are production log streams. Consider both when evaluating information exposure.

## 3. Open-Source Security

All three project repositories are public: FastAPI backend, Vue.js frontend, and Claude Code configuration.

Treat every committed file and Git history as publicly accessible.

- Never commit real credentials, tokens, private keys, certificates, production connection strings, or other secrets.
- Configuration examples must contain placeholders, never real values.
- Use synthetic data in tests, fixtures, screenshots, and documentation.
- Never expose real user data or production database dumps.
- Treat `CLAUDE.md`, skills, agents, commands, hooks, scripts, and settings as public source code.
- Review local context files and configuration templates for private infrastructure details and machine-specific information.
- Ensure development configurations cannot accidentally target production infrastructure.

If a secret is committed or exposed, revoke or rotate it immediately. Removing it from the latest commit is insufficient; assess and clean affected Git history as appropriate.

Security must not depend on implementation secrecy. Assume attackers can inspect all public source code.

## 4. Implementation and Review

For security-sensitive changes:

- Identify relevant threats, trust boundaries, and attack surfaces.
- Apply least privilege, secure defaults, and server-side authorization.
- Validate untrusted input and handle failures securely.
- Consider sensitive data exposure across API responses, logs, exceptions, databases, queues, and external integrations.
- Prefer established, maintained security mechanisms over custom cryptographic or authentication implementations.
- Consider dependency vulnerabilities and official security advisories when introducing or updating dependencies.

Do not introduce security mechanisms without understanding their purpose and limitations.

## 5. Security Testing

Add regression tests for security-sensitive behavior and vulnerabilities.

Consider:
- Authentication and authorization failures.
- Expired, invalid, reused, or revoked credentials.
- Cross-user resource access and privilege escalation.
- Sensitive information leakage through responses, logs, stdout, stderr, and exceptions.
- Input validation and malformed requests.
- Session expiration and invalidation.
- Rate limiting and abuse scenarios.

For security regression tests, verify that they fail against the vulnerable implementation and pass after the fix whenever practical.

Do not weaken security controls or exclude relevant execution paths merely to make tests pass.

## 6. Reporting

For meaningful security-related changes, briefly identify:
- The security concern.
- The authoritative guidance consulted.
- The implementation decision.
- Relevant tests and verification results.
- Remaining limitations or assumptions.

Avoid unnecessary security documentation for trivial changes.

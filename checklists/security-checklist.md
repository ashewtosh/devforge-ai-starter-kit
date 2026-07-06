# Security Checklist

> AI applications introduce security risks beyond traditional web applications.
> Review every item before production deployment.

---

## Prompt Injection

- [ ] User input is never concatenated directly into system prompts
- [ ] System prompts explicitly instruct the model to ignore override attempts
- [ ] Tool outputs returned to the model are sanitized and scoped
- [ ] Indirect prompt injection vectors are identified (e.g., retrieved documents, user-uploaded files)
- [ ] Retrieved RAG content is treated as untrusted input
- [ ] Model is not given access to execute arbitrary code based on its own output
- [ ] Prompt injection test cases are included in the evaluation suite

---

## Rate Limiting

- [ ] Rate limits are enforced per user, per API key, and per IP
- [ ] LLM endpoint rate limits account for token cost, not just request count
- [ ] Rate limit exceeded responses return HTTP 429 with retry-after header
- [ ] Burst allowances are configured to prevent legitimate user lockout
- [ ] Admin and internal endpoints have separate, stricter rate limits
- [ ] Rate limiting is applied at the API gateway or reverse proxy level

---

## Authentication

- [ ] All non-public endpoints require authentication
- [ ] JWT tokens have short expiration with refresh token rotation
- [ ] API keys are hashed at rest, never stored in plaintext
- [ ] Session invalidation works on logout and password change
- [ ] Multi-factor authentication is available for admin accounts
- [ ] Service-to-service authentication uses mTLS or signed tokens
- [ ] Failed authentication attempts are logged and rate-limited

---

## Authorization

- [ ] Role-based access control (RBAC) is enforced at the API layer
- [ ] Users can only access their own data (row-level security or query scoping)
- [ ] Agent tool access is scoped per user or per tenant
- [ ] Admin endpoints require elevated permissions
- [ ] Authorization checks happen server-side, never client-side only
- [ ] Privilege escalation paths are tested

---

## Secret Management

- [ ] LLM API keys are stored in a secrets manager
- [ ] Database credentials use least-privilege accounts
- [ ] Secrets are never logged, even on error
- [ ] `.env` files are in `.gitignore` and never committed
- [ ] Secret rotation procedure is documented and tested
- [ ] CI/CD pipelines use short-lived, scoped credentials
- [ ] MCP server credentials are isolated per server instance

---

## Input Validation

- [ ] All API inputs are validated with typed schemas (Pydantic, Zod, etc.)
- [ ] String inputs have maximum length limits
- [ ] File uploads are validated by type, size, and content
- [ ] SQL injection is prevented via parameterized queries or ORM
- [ ] NoSQL injection is prevented on document database queries
- [ ] XML/XXE attacks are mitigated if XML parsing is used
- [ ] LLM inputs are validated before being sent to the model

---

## File Uploads

- [ ] Allowed file types are explicitly whitelisted
- [ ] Maximum file size is enforced at the API and proxy level
- [ ] Uploaded files are scanned for malware where applicable
- [ ] Files are stored outside the web root with no direct URL access
- [ ] File content is not passed directly to LLM without sanitization
- [ ] Upload metadata (filename, MIME type) is validated independently of content
- [ ] User-uploaded content in RAG pipelines is sandboxed from system prompts

---

## Logging

- [ ] Authentication events (login, logout, failed attempts) are logged
- [ ] Authorization failures are logged with user ID and requested resource
- [ ] LLM requests are logged without including full prompts containing PII
- [ ] Tool invocations are logged for audit trail
- [ ] Logs do not contain passwords, tokens, or API keys
- [ ] Log access is restricted to authorized personnel
- [ ] Log integrity is protected (append-only or tamper-evident storage)

---

## Data Privacy

- [ ] PII is identified and classified in the data model
- [ ] User data deletion requests can be fulfilled (right to erasure)
- [ ] Data retention policies are defined and enforced
- [ ] LLM provider data handling policies are reviewed (training opt-out, zero retention)
- [ ] Conversation history retention period is documented and configurable
- [ ] Cross-border data transfer requirements are assessed
- [ ] Privacy policy accurately describes AI data processing

---

## OWASP Considerations

| OWASP Risk | Applicable | Mitigation Status |
|------------|-----------|-------------------|
| A01: Broken Access Control | Yes | [ ] |
| A02: Cryptographic Failures | Yes | [ ] |
| A03: Injection | Yes | [ ] |
| A04: Insecure Design | Yes | [ ] |
| A05: Security Misconfiguration | Yes | [ ] |
| A06: Vulnerable Components | Yes | [ ] |
| A07: Authentication Failures | Yes | [ ] |
| A08: Data Integrity Failures | Yes | [ ] |
| A09: Logging Failures | Yes | [ ] |
| A10: SSRF | If agents call URLs | [ ] |

**AI-specific additions:**

- [ ] Model output is never rendered as HTML without sanitization
- [ ] SSRF is prevented when agents fetch external URLs (allowlist enforced)
- [ ] Supply chain risk is assessed for LLM SDK and model dependencies

---

## Sign-Off

| Role | Name | Date | Status |
|------|------|------|--------|
| Security Review | | | [ ] |
| Engineering Lead | | | [ ] |

---

*Checklist version: DevForge AI Starter Kit v1.0*

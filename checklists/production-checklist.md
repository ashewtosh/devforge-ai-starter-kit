# Production Checklist

> Review every item before shipping to production.
> Not every item applies to every project — mark N/A where appropriate.

---

## Architecture

- [ ] System boundaries are documented with clear component responsibilities
- [ ] API contracts are defined with typed request/response schemas
- [ ] Service layer separates business logic from HTTP handling
- [ ] Agent orchestration is isolated from API and data layers
- [ ] Configuration is externalized via environment variables
- [ ] All external dependencies have documented fallback behavior
- [ ] Stateless API design enables horizontal scaling
- [ ] Long-running tasks are offloaded to background workers or queues

---

## Security

- [ ] Authentication is enforced on all non-public endpoints
- [ ] Authorization checks scope access per user and per resource
- [ ] API keys and tokens are rotatable without downtime
- [ ] Secrets are stored in a secrets manager, not in code or config files
- [ ] Input validation is applied at the API boundary
- [ ] LLM outputs are treated as untrusted data, never executed as instructions
- [ ] Tool access is scoped — agents can only call authorized tools
- [ ] CORS is configured to allow only trusted origins
- [ ] Dependencies are scanned for known vulnerabilities
- [ ] Security headers are set (HSTS, X-Content-Type-Options, etc.)

---

## Testing

- [ ] Unit tests cover business logic and tool functions
- [ ] Integration tests cover API endpoints with mocked LLM responses
- [ ] Agent workflow tests verify multi-step execution paths
- [ ] Prompt regression tests detect output quality degradation
- [ ] Error paths are tested (invalid input, timeout, provider failure)
- [ ] Load tests establish baseline throughput and latency
- [ ] Tests run in CI on every pull request
- [ ] Test coverage meets team-defined threshold for critical paths

---

## Logging

- [ ] Structured logging (JSON) is used across all services
- [ ] Request IDs correlate logs across agent steps and service calls
- [ ] Log levels are appropriate (no debug logs in production)
- [ ] Sensitive data (tokens, PII) is excluded from logs
- [ ] LLM prompts and responses are logged with redaction where required
- [ ] Tool invocations are logged with inputs, outputs, and duration
- [ ] Log retention policy is defined and enforced
- [ ] Logs are centralized and searchable

---

## Monitoring

- [ ] Health check endpoint returns service and dependency status
- [ ] Error rate is tracked and alerted on threshold breach
- [ ] P50/P95/P99 latency is tracked per endpoint and agent step
- [ ] Token usage is tracked per request, user, and model
- [ ] LLM provider errors (rate limits, timeouts) are monitored
- [ ] Queue depth and worker utilization are tracked (if applicable)
- [ ] Dashboards exist for on-call engineers
- [ ] Alerting routes to the correct on-call rotation
- [ ] Synthetic monitoring probes critical user paths

---

## Deployment

- [ ] Application is containerized with reproducible builds
- [ ] CI/CD pipeline runs tests before deployment
- [ ] Staging environment mirrors production configuration
- [ ] Database migrations are automated and reversible
- [ ] Deployment supports zero-downtime rollouts
- [ ] Rollback procedure is documented and tested
- [ ] Environment variables are documented with required/optional flags
- [ ] Resource limits (CPU, memory) are set on containers
- [ ] Graceful shutdown handles in-flight requests

---

## Performance

- [ ] LLM calls are minimized — caching applied where responses are repeatable
- [ ] Embedding generation is batched where possible
- [ ] Database queries are indexed for production query patterns
- [ ] Connection pooling is configured for database and Redis
- [ ] Response streaming is used for long LLM outputs
- [ ] Static assets and API responses use appropriate cache headers
- [ ] Cold start time is acceptable for serverless deployments
- [ ] Cost per request is measured and within budget

---

## Documentation

- [ ] README includes setup, configuration, and run instructions
- [ ] API documentation is auto-generated or manually maintained
- [ ] Architecture decisions are recorded in an ADR or decision log
- [ ] Runbook exists for common operational tasks
- [ ] Incident response procedure is documented
- [ ] Onboarding guide enables a new developer to run locally in under 30 minutes
- [ ] Prompt versions are documented with changelog
- [ ] Environment setup differences (dev/staging/prod) are documented

---

## Sign-Off

| Role | Name | Date | All Critical Items Pass |
|------|------|------|------------------------|
| Engineering Lead | | | [ ] |
| Security Review | | | [ ] |
| Product Owner | | | [ ] |

---

*Checklist version: DevForge AI Starter Kit v1.0 — 56 items*

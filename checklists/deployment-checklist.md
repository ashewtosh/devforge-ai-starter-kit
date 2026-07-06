# Deployment Checklist

> Complete before every production deployment.
> Use alongside the [Production Checklist](production-checklist.md).

---

## CI/CD

- [ ] Pipeline runs full test suite on every merge to main
- [ ] Linting and type checking pass without warnings
- [ ] Build artifacts are tagged with commit SHA and version
- [ ] Deployment to staging happens automatically on merge
- [ ] Production deployment requires manual approval or tagged release
- [ ] Failed deployments trigger alerts and do not retry blindly
- [ ] Pipeline secrets are scoped to the minimum required permissions
- [ ] Deployment logs are retained for audit

---

## Docker

- [ ] Dockerfile uses a specific base image tag, not `latest`
- [ ] Multi-stage build separates build dependencies from runtime image
- [ ] Container runs as a non-root user
- [ ] Image size is minimized (no dev dependencies in production image)
- [ ] `.dockerignore` excludes tests, docs, and local config
- [ ] Health check is defined in Dockerfile or orchestrator config
- [ ] Images are scanned for vulnerabilities before deployment
- [ ] Image registry access is authenticated and access-controlled

---

## Environment Variables

- [ ] All required variables are documented in `.env.example`
- [ ] Production values differ from development defaults
- [ ] No secrets are committed to version control
- [ ] Variable naming follows a consistent convention
- [ ] Missing required variables cause startup failure with a clear error
- [ ] Feature flags are configurable without redeployment where possible

---

## Secrets

- [ ] Secrets are stored in a secrets manager (not environment files on disk)
- [ ] API keys for LLM providers are rotatable without code changes
- [ ] Database credentials use least-privilege accounts
- [ ] Secrets access is audited
- [ ] Old or compromised secrets have a documented rotation procedure
- [ ] CI/CD secrets are separate from runtime secrets

---

## Health Checks

- [ ] Liveness probe confirms the process is running
- [ ] Readiness probe confirms the service can accept traffic
- [ ] Health check verifies connectivity to critical dependencies (database, Redis, LLM provider)
- [ ] Health check response includes version and uptime
- [ ] Unhealthy instances are removed from the load balancer automatically
- [ ] Health check endpoint is not exposed publicly without authentication

---

## Reverse Proxy

- [ ] Reverse proxy (nginx, Caddy, Traefik) sits in front of the application
- [ ] Request timeouts are configured at the proxy level
- [ ] Request body size limits are enforced
- [ ] WebSocket and SSE connections are proxied correctly
- [ ] Static files are served by the proxy, not the application server
- [ ] Rate limiting is applied at the proxy or API gateway level

---

## Backups

- [ ] Database backups run on a defined schedule
- [ ] Backup restoration has been tested at least once
- [ ] Backup retention policy meets compliance requirements
- [ ] Vector store data has a backup or rebuild procedure
- [ ] Backup storage is encrypted and access-controlled
- [ ] Point-in-time recovery is available for the primary database

---

## HTTPS

- [ ] TLS certificates are provisioned and auto-renewed
- [ ] HTTP traffic is redirected to HTTPS
- [ ] TLS version is 1.2 or higher
- [ ] HSTS header is configured with appropriate max-age
- [ ] Internal service-to-service communication uses TLS where exposed over network

---

## Monitoring

- [ ] Deployment is followed by a monitoring verification window (15–30 minutes)
- [ ] Error rate baseline is established before declaring deployment successful
- [ ] Latency metrics are compared pre- and post-deployment
- [ ] Token usage spike is monitored after deployment (for AI services)
- [ ] On-call engineer is notified of deployment with changelog summary
- [ ] Rollback is initiated if error rate exceeds defined threshold

---

## Post-Deployment

- [ ] Smoke tests pass against production endpoints
- [ ] Critical user flows are verified manually or via synthetic checks
- [ ] Deployment is recorded in changelog or release notes
- [ ] Stakeholders are notified of new features or breaking changes
- [ ] Previous deployment artifact is retained for rollback

---

## Sign-Off

| Step | Owner | Date | Status |
|------|-------|------|--------|
| CI/CD verified | | | [ ] |
| Secrets rotated (if needed) | | | [ ] |
| Health checks passing | | | [ ] |
| Monitoring confirmed | | | [ ] |
| Smoke tests passed | | | [ ] |

---

*Checklist version: DevForge AI Starter Kit v1.0*

# FastAPI Boilerplate

> Status: Planned — Phase 1

This boilerplate will provide a production-oriented FastAPI project structure for AI-powered backend services.

---

## Purpose

FastAPI is the recommended API layer for DevForge AI projects. It provides async support, automatic OpenAPI documentation, and Pydantic validation — all essential for LLM-backed endpoints that handle variable payloads and streaming responses.

---

## Planned Structure

```
fastapi/
├── app/
│   ├── api/           # Route handlers grouped by domain
│   ├── core/          # Configuration, security, dependencies
│   ├── models/        # Pydantic schemas (request/response)
│   ├── services/      # Business logic (no HTTP concerns)
│   └── main.py        # Application entry point
├── tests/
├── Dockerfile
├── pyproject.toml
└── README.md
```

---

## Key Patterns

- **Dependency injection** for database sessions, LLM clients, and auth context
- **Service layer** separating HTTP handling from agent orchestration
- **Structured configuration** via environment variables with validation
- **Health check endpoint** for load balancer and container orchestration
- **Request ID middleware** for log correlation across agent steps

---

## When to Use

- Building a REST or WebSocket API that calls LLMs or agents
- Serving as the HTTP layer in front of a LangGraph workflow
- Exposing MCP tool functionality through authenticated endpoints

---

## Related Resources

- [FastAPI Documentation](https://fastapi.tiangolo.com/)
- [Architecture Philosophy](../../docs/architecture.md)
- [Production Checklist](../../checklists/production-checklist.md)

---

## Contributing

If you have a production-tested FastAPI structure for AI services, open an issue or PR. See [CONTRIBUTING.md](../../CONTRIBUTING.md).

# Examples

> Curated example implementations will be added as boilerplates reach Phase 1 completion.

---

## Purpose

The `examples/` directory will contain complete, runnable reference implementations that demonstrate DevForge AI patterns in practice. Each example maps to a specific use case and includes setup instructions, architecture notes, and deployment guidance.

---

## Planned Examples

| Example | Phase | Description |
|---------|-------|-------------|
| Document Q&A API | Phase 2 | RAG-powered endpoint with file upload and streaming responses |
| Research Agent | Phase 2 | Multi-step LangGraph workflow with web search and synthesis |
| Code Assistant MCP | Phase 1 | MCP server exposing repository analysis tools |
| Support Bot | Phase 3 | Full SaaS-style deployment with auth, monitoring, and evaluation |

---

## Example Standards

Every example added to this directory must meet these criteria:

- **Runnable** — works with documented setup steps, no hidden dependencies
- **Documented** — README explains architecture decisions and trade-offs
- **Production-aware** — includes health checks, error handling, and configuration patterns
- **Tested** — includes at least integration tests for critical paths

We do not accept placeholder implementations or demos that skip error handling.

---

## Contributing an Example

1. Open an issue describing the use case and which DevForge patterns it demonstrates
2. Wait for maintainer feedback on scope and fit
3. Submit a PR following the standards above

See [CONTRIBUTING.md](../CONTRIBUTING.md) for full guidelines.

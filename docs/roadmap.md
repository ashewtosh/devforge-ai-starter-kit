# Roadmap

This roadmap outlines planned additions to the DevForge AI Starter Kit. Items are grouped by phase based on dependency order and community demand.

---

## Phase 1 — Foundations

Establish the core boilerplates and documentation that every other addition builds upon.

| Item | Status | Description |
|------|--------|-------------|
| FastAPI starter | Planned | Production-oriented API structure with async support, health checks, and configuration patterns |
| LangGraph starter | Planned | Agent workflow scaffolding with state management, tool integration, and checkpointing |
| MCP starter | Planned | Model Context Protocol server template with tool definitions and transport configuration |

**Exit criteria:** Each boilerplate has a complete README documenting structure, setup, and deployment. No placeholder code.

---

## Phase 2 — Core Patterns

Add the architectural patterns most AI products require beyond a basic chat interface.

| Item | Status | Description |
|------|--------|-------------|
| RAG starter | Planned | Retrieval-augmented generation with document ingestion, chunking, embedding, and query pipeline |
| Multi-agent starter | Planned | Supervisor and worker agent patterns with handoff protocols and shared state |
| Memory systems | Planned | Short-term conversation memory, long-term user memory, and session management patterns |

**Exit criteria:** Each pattern includes architecture documentation, a fill-in template section, and references to official tooling.

---

## Phase 3 — Production

Close the gap between a working prototype and a shippable product.

| Item | Status | Description |
|------|--------|-------------|
| AI SaaS template | Planned | Multi-tenant structure with billing hooks, user management, and API key scoping |
| Evaluation framework | Planned | LLM output evaluation with dataset management, scoring, and regression detection |
| Monitoring | Planned | Observability patterns for token usage, latency, error rates, and agent trace visualization |
| Deployment | Planned | Docker, CI/CD, and cloud deployment guides for common providers |

**Exit criteria:** End-to-end path from local development to production deployment documented and checklist-verified.

---

## How to Influence the Roadmap

- Open an issue with the `enhancement` label
- Comment on existing issues to signal demand
- Submit a PR for documentation or boilerplate improvements

Priority is given to contributions that include real-world production experience, not theoretical additions.

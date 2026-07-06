# Learning Roadmap

> A structured path for developers building AI-powered products.
> Each section lists what to learn, why it matters, and where to start.

---

## How to Use This Roadmap

1. Start with **Python** and **FastAPI** if you are new to backend development.
2. Move to **LLMs** and **Prompt Engineering** to understand model capabilities and limits.
3. Learn **RAG** and **Context Engineering** when your product needs external knowledge.
4. Study **LangGraph** and **MCP** when building multi-step agent systems.
5. Finish with **Deployment**, **Monitoring**, and **Evaluation** before shipping.

Sections are ordered by dependency. Skip sections where you already have production experience.

---

## Python

**Why:** Every DevForge AI boilerplate is Python-based. Solid fundamentals prevent debugging pain in async, typing, and package management.

**Learn:**

- Python 3.11+ syntax and type hints
- Virtual environments (`venv`, `uv`)
- Async/await fundamentals
- Package management with `pyproject.toml`

**Official resources:**

- [Python Documentation](https://docs.python.org/3/)
- [Python Typing](https://docs.python.org/3/library/typing.html)

**Milestone:** Write a typed async function that reads from an API and handles errors explicitly.

---

## FastAPI

**Why:** The standard API layer for DevForge AI projects. Handles validation, auth, and async LLM calls in one framework.

**Learn:**

- Route handlers and dependency injection
- Pydantic models for request/response validation
- Background tasks and WebSocket endpoints
- Middleware for logging and authentication
- OpenAPI documentation generation

**Official resources:**

- [FastAPI Documentation](https://fastapi.tiangolo.com/)
- [FastAPI Tutorial](https://fastapi.tiangolo.com/tutorial/)

**Milestone:** Build a REST API with authentication, input validation, and a health check endpoint.

---

## LLMs

**Why:** Understanding how models work — context windows, token limits, latency, cost — is essential for architectural decisions.

**Learn:**

- How transformer-based LLMs generate text
- Context window limits and their architectural implications
- Token counting and cost estimation
- Model selection trade-offs (capability vs. speed vs. cost)
- Streaming vs. batch completion
- Structured output and tool use

**Official resources:**

- [OpenAI API Documentation](https://platform.openai.com/docs/)
- [Anthropic API Documentation](https://docs.anthropic.com/)
- [Google AI Documentation](https://ai.google.dev/docs)

**Milestone:** Call an LLM API with streaming, count tokens, and handle rate limit errors gracefully.

---

## Prompt Engineering

**Why:** Prompts are the interface between your application logic and model behavior. Poor prompts cause unreliable products.

**Learn:**

- System vs. user vs. assistant message roles
- Few-shot examples and when they help
- Chain-of-thought prompting
- Output format constraints (JSON mode, structured output)
- Prompt versioning and regression testing
- When to fine-tune vs. prompt vs. RAG

**Official resources:**

- [OpenAI Prompt Engineering Guide](https://platform.openai.com/docs/guides/prompt-engineering)
- [Anthropic Prompt Engineering](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview)

**Milestone:** Create a versioned prompt with documented variables, test cases, and evaluation criteria. Use the [Prompt Template](../templates/prompt-template.md).

---

## Context Engineering

**Why:** What you put in the context window determines output quality. Context engineering is the discipline of selecting, structuring, and prioritizing information sent to the model.

**Learn:**

- Context window budgeting across system prompt, history, and retrieved content
- Conversation history management and summarization
- Dynamic context assembly based on user intent
- Reducing hallucination through explicit context boundaries
- Tool result formatting for model comprehension

**Official resources:**

- [Anthropic Contextual Retrieval](https://www.anthropic.com/news/contextual-retrieval)
- [OpenAI Cookbook](https://cookbook.openai.com/)

**Milestone:** Design a context assembly pipeline that stays within token budget while maximizing relevant information.

---

## RAG

**Why:** Most AI products need to answer questions about proprietary data. RAG is the standard pattern for grounding LLM responses in your knowledge base.

**Learn:**

- Document ingestion and chunking strategies
- Embedding models and vector similarity search
- Retrieval methods: dense, sparse, hybrid
- Reranking retrieved results
- Handling retrieval failures gracefully
- Evaluating retrieval quality separately from generation quality

**Official resources:**

- [LangChain RAG Tutorial](https://python.langchain.com/docs/tutorials/rag/)
- [Qdrant Documentation](https://qdrant.tech/documentation/)
- [Chroma Documentation](https://docs.trychroma.com/)

**Milestone:** Build a pipeline that ingests documents, retrieves relevant chunks, and generates answers with source citations.

---

## LangGraph

**Why:** Single-prompt applications do not scale to multi-step workflows. LangGraph provides state management, cycles, and human-in-the-loop for complex agent systems.

**Learn:**

- Graph-based workflow design (nodes, edges, state)
- State schema definition and reducers
- Conditional routing based on model output
- Tool integration within graph nodes
- Checkpointing and conversation persistence
- Human-in-the-loop breakpoints
- Supervisor-worker multi-agent patterns

**Official resources:**

- [LangGraph Documentation](https://langchain-ai.github.io/langgraph/)
- [LangGraph Tutorials](https://langchain-ai.github.io/langgraph/tutorials/)

**Milestone:** Build a multi-step agent workflow with tool calls, state persistence, and error recovery.

---

## MCP

**Why:** MCP standardizes how AI applications connect to tools and data. It replaces bespoke integrations with a protocol any compatible client can use.

**Learn:**

- MCP architecture: hosts, clients, servers
- Tool, resource, and prompt primitives
- Transport layers: stdio and HTTP
- Building an MCP server with scoped tool access
- Connecting MCP servers to agent workflows
- Security considerations for tool execution

**Official resources:**

- [MCP Specification](https://modelcontextprotocol.io/)
- [MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk)

**Milestone:** Build an MCP server that exposes at least two tools and connect it to an agent workflow.

---

## Vector Databases

**Why:** RAG and semantic search require efficient similarity search over high-dimensional embeddings.

**Learn:**

- Vector embeddings: what they represent and their limitations
- Similarity metrics: cosine, dot product, Euclidean
- Index types: HNSW, IVF, flat
- Metadata filtering combined with vector search
- Collection management and schema design
- Scaling vector stores for production load

**Official resources:**

- [Qdrant Documentation](https://qdrant.tech/documentation/)
- [Chroma Documentation](https://docs.trychroma.com/)

**Milestone:** Store embeddings, run filtered similarity queries, and measure query latency under load.

---

## Deployment

**Why:** A working local prototype is not a product. Deployment knowledge turns your agent into a service others can use.

**Learn:**

- Docker containerization for Python applications
- Environment configuration and secrets management
- CI/CD pipeline setup (GitHub Actions, GitLab CI)
- Reverse proxy configuration (nginx, Caddy)
- Database migrations in production
- Zero-downtime deployment strategies
- Horizontal scaling with load balancers

**Official resources:**

- [Docker Documentation](https://docs.docker.com/)
- [GitHub Actions Documentation](https://docs.github.com/en/actions)

**Milestone:** Deploy a FastAPI application with Docker, HTTPS, health checks, and a CI/CD pipeline. Use the [Deployment Checklist](../checklists/deployment-checklist.md).

---

## Monitoring

**Why:** LLM applications fail in ways traditional apps do not — degraded output quality, token cost spikes, provider outages. Monitoring catches these before users do.

**Learn:**

- Structured logging with correlation IDs
- Metrics: latency, error rate, token usage, cost per request
- Distributed tracing for multi-step agent workflows
- Alerting thresholds and on-call procedures
- LLM-specific observability (prompt/response logging, quality scores)
- Dashboard design for AI operations

**Official resources:**

- [OpenTelemetry Python](https://opentelemetry.io/docs/languages/python/)
- [LangSmith](https://docs.smith.langchain.com/) (LangChain observability)

**Milestone:** Instrument an agent workflow with structured logs, latency metrics, and token usage tracking.

---

## Evaluation

**Why:** LLM output quality is non-deterministic. Without systematic evaluation, prompt changes silently degrade your product.

**Learn:**

- Building evaluation datasets from production examples
- Automated scoring: exact match, semantic similarity, LLM-as-judge
- Regression testing for prompt and model changes
- A/B testing model versions and prompt variants
- Human evaluation workflows for subjective quality
- Tracking evaluation metrics over time

**Official resources:**

- [OpenAI Evals](https://github.com/openai/evals)
- [LangSmith Evaluation](https://docs.smith.langchain.com/evaluation)

**Milestone:** Create an evaluation dataset of 20+ examples with automated scoring that runs in CI on prompt changes.

---

## Suggested Timeline

| Phase | Duration | Sections |
|-------|----------|----------|
| Foundations | 2–4 weeks | Python, FastAPI, LLMs |
| Core AI | 3–5 weeks | Prompt Engineering, Context Engineering, RAG |
| Agent Systems | 3–5 weeks | LangGraph, MCP, Vector Databases |
| Production | 2–4 weeks | Deployment, Monitoring, Evaluation |

Adjust based on prior experience. Developers with backend experience can skip Python and FastAPI.

---

## Next Steps

1. Complete the [AI Project Blueprint](../templates/ai-project-blueprint.md) for your project
2. Follow the relevant boilerplate README in [`boilerplates/`](../boilerplates/)
3. Review checklists in [`checklists/`](../checklists/) before shipping

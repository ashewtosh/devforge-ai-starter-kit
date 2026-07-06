# Architecture Template

> Document your system architecture before implementation.
> Copy this file and fill in each section for your project.

---

## Document Info

| Field | Value |
|-------|-------|
| **Project** | |
| **Author** | |
| **Last Updated** | |
| **Status** | Draft / Approved |

---

## 1. Overview

_One paragraph summary of the system and its primary purpose._

---

## 2. Goals and Non-Goals

### Goals

-
-
-

### Non-Goals

-
-
-

---

## 3. System Context

_Who interacts with this system and what external systems does it depend on?_

```
[Context diagram — actors, system boundary, external dependencies]
```

| Actor / System | Interaction | Protocol |
|----------------|-------------|----------|
| | | |

---

## 4. Component Architecture

| Component | Responsibility | Technology | Owner |
|-----------|---------------|------------|-------|
| | | | |

**Component diagram:**

```
[Describe or diagram component relationships]
```

---

## 5. Data Architecture

### Data Stores

| Store | Type | Purpose | Retention |
|-------|------|---------|-----------|
| | | | |

### Data Flow

1.
2.
3.

### Schema Overview

```
[Key entities and relationships]
```

---

## 6. API Layer

| Endpoint Group | Auth | Rate Limited | Versioned |
|----------------|------|-------------|-----------|
| | | | |

**API versioning strategy:**

**Breaking change policy:**

---

## 7. Agent Architecture

| Agent / Graph | Trigger | State | Tools | Output |
|---------------|---------|-------|-------|--------|
| | | | | |

**Orchestration flow:**

```
[Step-by-step agent execution path]
```

---

## 8. Infrastructure

| Layer | Service | Environment |
|-------|---------|-------------|
| Compute | | |
| Database | | |
| Cache | | |
| Storage | | |
| CDN | | |

**Network topology:**

```
[Describe network boundaries, VPCs, ingress/egress]
```

---

## 9. Cross-Cutting Concerns

| Concern | Approach | Tool |
|---------|----------|------|
| Authentication | | |
| Logging | | |
| Monitoring | | |
| Error handling | | |
| Configuration | | |

---

## 10. Scalability and Performance

| Metric | Current Target | Scale Trigger | Scale Action |
|--------|---------------|---------------|--------------|
| Requests/sec | | | |
| Concurrent users | | | |
| Data volume | | | |

**Known bottlenecks:**

-

**Caching strategy:**

-

---

## 11. Security Architecture

| Layer | Control | Implementation |
|-------|---------|----------------|
| Network | | |
| Application | | |
| Data | | |
| AI-specific | | |

---

## 12. Deployment Architecture

| Environment | Infrastructure | Deploy Method | URL |
|-------------|---------------|---------------|-----|
| Dev | | | |
| Staging | | | |
| Production | | | |

---

## 13. Decision Log

| Date | Decision | Rationale | Alternatives Considered |
|------|----------|-----------|------------------------|
| | | | |

---

## 14. Risks and Mitigations

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| | | | |

---

*Template version: DevForge AI Starter Kit v1.0*

# Prompt Template

> Version, review, and test prompts like source code.
> Copy this file for each prompt in your system.

---

## Prompt Metadata

| Field | Value |
|-------|-------|
| **Prompt ID** | (e.g., `agent-research-v1`) |
| **Name** | |
| **Version** | 1.0 |
| **Author** | |
| **Last Updated** | |
| **Status** | Draft / Active / Deprecated |
| **Model** | (e.g., `gpt-4o`, `claude-sonnet-4`) |
| **Used By** | (agent, endpoint, or tool name) |

---

## Purpose

_One sentence describing what this prompt accomplishes._

---

## Variables

| Variable | Type | Required | Description | Example |
|----------|------|----------|-------------|---------|
| `{{variable_name}}` | string | Yes | | |
| | | | | |

---

## System Prompt

```
[The system-level instructions that define the agent's role, constraints, and behavior]
```

---

## User Prompt Template

```
[The user-facing prompt with {{variable}} placeholders]
```

---

## Output Format

_Describe the expected output structure. Use JSON schema if the output is structured._

```json
{
  "field": "description"
}
```

**Validation rules:**

-
-

---

## Constraints

- **Max input tokens:**
- **Max output tokens:**
- **Temperature:**
- **Must not:** (behaviors to explicitly prevent)
  -
  -
- **Must always:** (required behaviors)
  -
  -

---

## Examples

### Example 1: Happy Path

**Input:**

```
[Example variable values]
```

**Expected Output:**

```
[Ideal model response]
```

### Example 2: Edge Case

**Input:**

```
[Edge case variable values]
```

**Expected Output:**

```
[How the model should handle this case]
```

### Example 3: Failure Case

**Input:**

```
[Input that should trigger a safe refusal or error]
```

**Expected Output:**

```
[Expected refusal or error response]
```

---

## Evaluation Criteria

| Criterion | Weight | Pass Threshold |
|-----------|--------|----------------|
| Accuracy | | |
| Format compliance | | |
| Safety | | |
| Latency | | |

**Regression test dataset:** (link or path to evaluation examples)

---

## Changelog

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | | | Initial version |

---

## Review Checklist

- [ ] Variables are documented with types and examples
- [ ] Output format is explicitly defined
- [ ] Edge cases have example inputs and expected outputs
- [ ] Constraints include explicit "must not" behaviors
- [ ] Prompt tested against evaluation criteria
- [ ] Version number incremented if modifying an active prompt

---

*Template version: DevForge AI Starter Kit v1.0*

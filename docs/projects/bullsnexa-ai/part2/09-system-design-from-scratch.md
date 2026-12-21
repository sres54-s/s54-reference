# 09 · AI System Design from Zero

> **Interview prompt:** “We need to automate a business process with AI. How would you approach this as a software architect?”

## 45-second interview answer

> “I would start by understanding the process and the business outcome rather than immediately choosing an LLM. I'd clarify users, input and output data, existing systems, volume, security constraints, and how success will be measured. I'd separate predictable steps that can use deterministic automation from ambiguous steps requiring AI. Then I'd propose a simple high-level architecture: intake API, validation, orchestration if necessary, model or retrieval component, authorized tools, storage, and monitoring. I would identify human approval points and failure paths early, build a small MVP, and test it against representative scenarios before scaling it.”

## A repeatable five-phase interview structure

| Phase | Questions to answer | Expected artifact |
|---|---|---|
| 1. Clarify requirements | Users? Workflow? Current pain? Data? Accuracy? Security? Scale? | Explicit assumptions and success criteria |
| 2. High-level design | Components and data movement? Where does AI belong? | Component/data-flow diagram |
| 3. Deep dive | APIs, tools, state, retrieval, validation, tests? | One critical path explained end-to-end |
| 4. Trade-offs | Simpler alternatives? Bottlenecks? Privacy? Cost? Failures? | Decisions with reasons and consequences |
| 5. Close | What ships in MVP, what is deferred, how is it measured? | Rollout and evaluation plan |

### Clarifying questions to ask before designing

- “What manual steps do people repeat, and which require judgment?”
- “What data enters the process, who owns it, and can we use it for AI?”
- “What exactly should the system produce or do?”
- “Can it perform real-world actions, or should a human approve them?”
- “What existing APIs or databases do we need to integrate?”
- “How many requests per day and what response time is acceptable?”
- “What is the cost of a wrong answer, and how will success be measured?”

These are prompts for a hypothetical interview scenario, not verified requirements for an actual customer.

## Step 1 — Decide whether AI is necessary

| Problem | Prefer | Reason |
|---|---|---|
| Reject negative budgets | Deterministic validation | Known rule; reproducible |
| Copy records between two reliable APIs | Conventional workflow automation | Fixed steps and inputs |
| Extract fields from messy language | LLM + schema validation | Ambiguous input |
| Answer questions over a changing policy library | RAG + source citations | Knowledge lies outside the model |
| Choose between tools based on intermediate results | Bounded AI agent | Dynamic action selection |
| Coordinate distinct specialized tasks with complex dependencies | Possibly multi-agent/graph workflow | Only if complexity merits the overhead |

**Tricky follow-up:** “If a workflow has ten steps, must it use an agent?” **No.** Fixed workflows with ten steps may be more reliable as ordinary code. Agents are most useful where choosing the next step itself is uncertain.

## Step 2 — Sketch a high-level design

```mermaid
graph TD
    U[User / Business System] --> API[HTTP API and Authentication]
    API --> V[Input Validation and Permissions]
    V --> W[Workflow Controller]
    W --> D[Deterministic Rules]
    W --> M[LLM / Retrieval, if needed]
    M --> T[Approved Tools / APIs]
    T --> W
    W --> DB[Run State / Database]
    W --> H{Human approval required?}
    H -->|Yes| A[Authorized Review]
    H -->|No| O[Safe Output]
    A --> O
    W --> OBS[Logs / Metrics / Traces]
```

This is a **reference design**, not a claim that every component appears in BullsNexa. In BullsNexa specifically, the documented implementation uses one tool-using agent, a custom TypeScript orchestrator, deterministic business rules, run history and human review. It does **not** publish ads or provide audit-grade identity-based approvals.

## Step 3 — Explain one concrete API flow

```text
POST /api/runs
  → Validate request fields
  → Create a run identifier
  → Agent proposes action / tool
  → Orchestrator checks allowlist, schema, limits, ordering
  → Backend executes authorized tool
  → Apply deterministic readiness rules
  → Persist and return outcome (or indicate persistence failure)
```

**Important distinction:** `COMPLETED` is a technical run state. `BLOCKED` is a business decision. Both can be true for the same campaign.

## Step 4 — Discuss non-functional requirements

| Concern | Design response | Failure to avoid |
|---|---|---|
| Reliability | Timeouts, bounded retries, idempotency, fail-closed behavior | Infinite loops or duplicated actions |
| Security | Authentication, authorization, tool allowlists, untrusted-data separation | Prompt injection leading to uncontrolled action |
| Scalability | Stateless API replicas where possible, durable shared state and distributed rate limiting | Each replica behaving inconsistently |
| Performance | Avoid unnecessary LLM calls, cache eligible read operations | Excessive latency or token cost |
| Auditability | Run IDs, structured traces, versioned business rules | Decision with no explanation |
| Accuracy | Dataset-based evaluation with known expected outcomes | Trusting a demo without evidence |

### Scalability: from 10 to 10,000 users

First measure the bottleneck. It might be the model provider's rate limit, the database write path, or a long-running workflow rather than the HTTP server itself. Add a queue for slow jobs, workers with limited concurrency, shared persistent state, controlled backpressure, provider quotas and monitoring. Do not scale by simply increasing the number of autonomous agents.

### Reliability: what if Claude times out?

Apply a per-operation timeout. Retry only transient, retry-safe operations within a strict bound. If the run cannot safely complete, return a controlled failure rather than fabricating success. For business-critical policy checks, fail closed. Durable restart/resume would be a later production improvement, not something to claim in the MVP.

## Example: design a support assistant

**Requirements:** answer customers' policy questions from approved documents; escalate account changes; show source links.

**Proposed MVP:** upload and version documents → parse/clean/chunk → embed/index → retrieve relevant chunks → LLM answer with citations → refuse/route to human when evidence is insufficient. Account write operations require separate authorization and explicit confirmation.

**Choice:** start with RAG rather than an agent if the problem is only question answering. Add an agent only if the system must select among operational tools and handle branching actions.

## Interview Q&A

??? question "What would you ask the business team before choosing a tech stack?"
    Clarify the workflow, users, data, expected outputs, constraints, existing integrations, scale, risk, approval requirements and success criteria. Then choose a stack that fits.

??? question "How would you choose between RAG and a tool-using agent?"
    Choose RAG for grounded knowledge questions, an agent for dynamic action selection. They can be combined; neither is universally required.

??? question "How would you handle a server crash halfway through a run?"
    For a production design, persist checkpoints at safe boundaries, use idempotency controls, and resume only operations that can safely be repeated. BullsNexa's current MVP has run records but no full durable resume engine.

??? question "How would you measure whether this system is useful?"
    Define measurable business outcomes (manual review time, error rate, escalation rate) plus engineering metrics (latency, failure rate, model/tool accuracy). Establish a baseline and run a pilot.

!!! warning "Claims to avoid"
    Do not say “every automation needs an agent,” “a bigger model always solves it,” or “we deployed this architecture for a client” unless independently verified.

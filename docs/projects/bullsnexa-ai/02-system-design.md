# 02 · System Design & Architecture

> **Learning goal:** explain components, responsibility boundaries, data flow, and failure paths before discussing code.

## 2.1 System design fundamentals

System design answers: **Which components exist? What does each own? How do data and control move between them? What happens when a component fails?**

A good design starts with business constraints and distinguishes **functional behavior** from **operational properties** such as latency, durability, security, and cost. The best architecture is not the most complex: it is the simplest architecture that meets the requirements and is testable.

**Interview opener:**

> “I would first clarify the workflow, expected scale, data sensitivity, success criteria, and failure constraints. Then I would draw the main components and trust boundaries, define API contracts, and identify which decisions should remain deterministic.”

## 2.2 Frontend, backend, and data flow

The browser presents the form, human review, run results, approvals, and traces. The Fastify API accepts requests and validates them. The agent orchestrator coordinates tool selection, while domain functions implement the final business rules. SQLite stores run history and related records.

```mermaid
flowchart LR
    UI[Browser UI] -->|HTTP JSON| API[Fastify API]
    API --> EXT[Extraction service]
    API --> ORCH[Typed agent orchestrator]
    ORCH --> PROV[Provider interface]
    PROV --> ORCH
    ORCH --> TOOLS[Four authorized tools]
    TOOLS --> DOMAIN[Pure domain rules]
    ORCH --> STORE[(SQLite history / traces)]
    API --> STORE
    API --> UI
```

**Control vs data:** The orchestrator decides *which authorized step to execute*. The trusted domain layer decides *what result follows from the validated campaign*. A tool result is evidence, not a command that overwrites the state.

## 2.3 Components, interfaces, and API boundaries

| Component | Contract / responsibility | Boundary |
|---|---|---|
| Browser UI | Collect, review, and show information | Never trusted as a source of authority |
| Fastify routes | Parse requests, validate schemas, return safe HTTP responses | Public-to-server boundary |
| Provider interface | Produce one structured proposed action | Model outputs remain untrusted |
| Orchestrator | Verify action, authorization, order, limits | Model-to-execution boundary |
| Tool registry | Expose only four business tools | Tool allowlist |
| Domain functions | Calculate score, status, plan | Final decision authority |
| SQLite | Persist runs, traces, approvals | Storage failure handled explicitly |

Examples of the documented API surface: `POST /api/extract`, `POST /api/runs`, `GET /api/runs`, `GET /api/runs/:id`, and an approval endpoint. In a public knowledge base, describe roles and contracts, not credentials.

### What is an API contract?

A contract defines the endpoint, request body, response schema, errors, authentication requirements, and version expectations. For example, “start a run” requires a validated campaign brief; a successful response contains distinct technical and business statuses. A client must not infer that `COMPLETED` means `READY`.

## 2.4 AI agent architecture and integration

The model may propose one of four action kinds: `CALL_TOOL`, `ASK_USER`, `FINISH`, `REFUSE`. Its tool choice is **proposed**, not automatically executed. The orchestrator checks the action schema, tool identity, ordering, arguments, and execution budget. The business tools operate on trusted state rather than allowing the model to substitute campaign fields.

```mermaid
sequenceDiagram
    participant B as Browser
    participant A as API
    participant O as Orchestrator
    participant L as Model
    participant T as Tool/Domain
    B->>A: POST validated brief
    A->>O: Begin bounded run
    O->>L: Context + permitted actions
    L-->>O: Propose CALL_TOOL
    O->>O: Validate / authorize / check limits
    O->>T: Execute approved tool
    T-->>O: Deterministic result
    O->>L: Tool observation
    L-->>O: Next proposed action
    O-->>A: Decision, trace, handoff
    A-->>B: Render response
```

## 2.5 Scalability, trade-offs, and failure scenarios

**Current design:** one process, local SQLite, narrow workflows, and simulated providers for reliable offline evaluation. This is appropriate for a technical prototype, not proof of enterprise scalability.

**Possible production evolution:** managed database, job queue for long tasks, durable checkpoints, centralized telemetry, per-user authorization, rate limits shared across instances, and a backup strategy. Each change should solve a measurable problem rather than being added for its own sake.

Failures to design for: malformed model output, unauthorized tool calls, provider rate limits, slow operations, missing brief fields, database write failures, stale approvals, and unexpected restarts.

**Key trade-off:** a synchronous small workflow is easy to demo; durable resumable orchestration would add operational complexity but reduce work lost to crashes.

## 2.6 Architecture review and interview questions

**Q: Where does business authority live?** In validated deterministic domain code, not the LLM.

**Q: What does the orchestrator own?** Proposed-action validation, ordering, execution budget, state, tool execution, and trace.

**Q: Why separate technical status from business status?** A run may complete correctly while finding a blocked campaign. Conversely, an API failure should not fabricate a business decision.

**Q: Would you rewrite it as microservices?** Not for the MVP. Split services only when scale, ownership, deployment independence, or isolation justifies it.

**Exercise:** Trace three paths: valid campaign, incomplete brief, and a tool timeout. Identify where each stops and what the UI shows.

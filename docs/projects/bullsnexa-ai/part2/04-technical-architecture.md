# 04 · Technical Architecture

> **Core question:** How is BullsNexa designed and how do the components communicate?

## 30-second interview answer

> “BullsNexa is a TypeScript and Node.js application built around a controlled agent workflow. A simple UI communicates with a Fastify HTTP API. Claude can extract a brief and propose structured actions. A custom TypeScript orchestrator validates the proposals, tracks typed state, and invokes a small set of backend tools. Those tools use deterministic domain logic and a synthetic policy library. SQLite stores run history and review records. The key separation is that the model proposes while the backend controls execution and final decisions.”

## Architecture at a glance

```mermaid
flowchart TB
    User[User / UI] --> API[Fastify HTTP API]
    API --> Extract[Brief extraction: live or simulated provider]
    API --> Runs[Create / inspect run]
    Runs --> O[Custom TypeScript Orchestrator]
    O <--> L[Claude provider interface / simulated provider]
    O --> T[Allowlisted business tools]
    T --> V[Field and deterministic rules]
    T --> P[Synthetic policy search]
    T --> Plan[Draft launch plan]
    O --> DB[(SQLite run history and approvals)]
    API --> DB
```

This is a **conceptual component diagram**, not a reverse-engineered call graph of every function.

## The stack and responsibilities

| Component | Verified or documented role | Reason |
|---|---|---|
| Node.js + TypeScript | Backend runtime and typed workflow code | Full-stack fit and explicit contracts |
| Fastify | HTTP API | Request lifecycle and JSON endpoints |
| Zod | Schema validation | Validate model-proposed data at trust boundaries |
| Claude API | Live model provider | Extraction and next-action proposals |
| Offline/simulated providers | Test/demo provider modes | Repeatable testing without live API dependence |
| Custom orchestrator | Agent control loop, ~600 lines TS reported | Directly auditable constraints and state |
| SQLite (`node:sqlite`) | Local persistence | Small MVP; experimental-module caveat |
| Pino / structured logs | Safe operational metadata | Trace execution without logging brief content |
| Vitest and Playwright | Automated code/browser tests | Unit/integration/E2E coverage |

**No actual production customer adoption has been established.** Treat cloud hosting and Docker status separately from production readiness.

## Four actions, four tools

### Model-proposed actions

| Action | Meaning | Backend responsibility |
|---|---|---|
| `CALL_TOOL` | Propose a named tool invocation | Check authorization, schema, order, limits, then execute |
| `ASK_USER` | Ask for additional information | Return clarification request; prevent premature approval |
| `FINISH` | Propose workflow completion | Check required business conditions before finalizing |
| `REFUSE` | Indicate refusal | Record controlled refusal, not an arbitrary business approval |

### Business tools

| Tool | Responsibility |
|---|---|
| `checkCampaignFields` | Validate required fields, formats, and missing information |
| `searchCampaignPolicies` | Retrieve relevant excerpts from the configured synthetic policy files |
| `evaluateCampaignReadiness` | Apply deterministic readiness rules and derive status/reasons |
| `createLaunchPlan` | Produce a draft handoff plan, subject to eligibility rules |

The actions are **control-flow proposals**; the tools are **authorized backend functions**. A tool call is not executed merely because the model mentions it.

## Control sequence

```mermaid
sequenceDiagram
    participant U as User
    participant API as Fastify API
    participant O as Orchestrator
    participant M as Claude Provider
    participant T as Business Tool
    participant D as SQLite
    U->>API: Submit reviewed campaign / start run
    API->>O: Create typed run
    O->>M: State + untrusted input as delimited JSON
    M-->>O: Structured action proposal
    O->>O: Validate schema, permissions, order and limits
    alt Authorized CALL_TOOL
        O->>T: Execute permitted function
        T-->>O: Tool result
        O->>O: Update state and trace
    else Clarification / Refusal / Invalid action
        O->>O: Controlled terminal or user-needed state
    end
    O->>D: Persist run and metadata (where available)
    O-->>API: Decision, explanation, trace, persistence flag
    API-->>U: Render status and details
```

## Where the rules live

The model can interpret a sentence like “budget is five thousand euros,” but it is not authoritative about whether the budget is acceptable. The domain layer applies the approved rules. The project's study materials identify `src/agent/orchestrator.ts`, `src/agent/tools.ts`, `src/domain/readiness.ts` and `src/domain/rules-config.ts` as key architectural locations; review the live repository before claiming an exact code line or execution branch.

### Readiness model

A documented synthetic score allocates up to **40 points for completeness, 20 for budget, 25 for policy and 15 for measurable objective** (100 total). Score alone does not override blockers. **A negative budget must remain invalid**, regardless of attractive score or prompt wording.

- **Business decision:** `READY`, `NEEDS_REVIEW`, `BLOCKED`.
- **Execution status:** e.g. `COMPLETED`, `FAILED`, `WAITING_FOR_CLARIFICATION`.
- **Approval status:** separate gate such as `PENDING_APPROVAL`, `CLEARED`, `NOT_ELIGIBLE`.

Do not conflate them. A technically successful run can return a blocked business decision.

## Why a custom orchestrator?

It is **one agent, four tools and a bounded workflow**. A custom orchestrator is explainable, testable, and directly constrained. It still creates maintenance responsibilities for persistence, advanced concurrency, and recovery that more mature frameworks might supply.

## Operational and trust boundaries

**Untrusted:** user brief, external passages/policy snippets, model output, tool result text.

**Trusted execution boundary:** validated tool registry, schema checks, deterministic domain functions, and authorization/order/limit rules.

**Logging boundary:** run IDs, statuses and timings are useful; raw sensitive brief data and secrets should not be logged.

## Interview follow-ups

??? question "Why use an orchestrator instead of allowing Claude to call functions directly?"
    Claude proposes actions, but the orchestrator checks which actions are authorized and under what conditions. This allows a clear state machine, bounded execution, safe errors, and deterministic final decisions.

??? question "What is the difference between an agent and an orchestrator?"
    The **agent** is the LLM-centered decision-making component. The **orchestrator** is the backend control logic that validates and coordinates its proposed actions.

??? question "How does the frontend talk to the backend?"
    The UI sends HTTP/JSON requests to Fastify API routes. It displays structured extraction drafts, current run outcomes, traces, and approvals.

??? question "Why SQLite?"
    Local, low-friction persistence was appropriate for the time-limited MVP. Production would require durable operational storage, migration/backup plans and access controls.

??? question "How do you handle malformed JSON?"
    Treat model output as untrusted. Parse and validate the structure; reject unknown fields or unauthorized tools. If it cannot be safely interpreted within allowed recovery rules, the run fails in a controlled way rather than fabricating `READY`.

### Claims to avoid

- “Claude decides campaign readiness.” → **Incorrect.**
- “We built a multi-agent system.” → **Incorrect for this project.**
- “Our SQLite demo is fully production-grade.” → **Not supported.**
- “The score predicts marketing performance.” → **Incorrect.**

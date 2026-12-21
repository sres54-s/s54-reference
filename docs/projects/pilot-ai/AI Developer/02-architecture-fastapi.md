# Technical Architecture & FastAPI

> **Study area:** PILOT AI → Interview for AI Developer  
> **Evidence:** Verified repository analysis unless explicitly labeled *proposed*.

## Quick Summary

The architecture separates the UI, HTTP boundary, application loop, planner, coordinator, domain workers, tool adapters and persistence. The LLM proposes language interpretation or plans; it does not directly authorize writes.

## Visual Guide

!!! info "Diagram status"
    This diagram is based on the repository review. Where improvement proposals appear, they are explicitly labeled. It does not imply unverified runtime behavior.

### Architecture — Component Boundaries

```mermaid
flowchart TB
 UI[React + TypeScript] -->|JSON / SSE| API[FastAPI API]
 API --> AUTH[Session + ownership + guards]
 AUTH --> LOOP[Agent loop]
 LOOP --> PLAN[NLU + planner]
 PLAN --> COORD[Coordinator]
 COORD --> FLIGHT[Flight worker]
 COORD --> BOOK[Booking worker]
 FLIGHT --> ADAPT[Direct / MCP adapter]
 BOOK --> ADAPT
 ADAPT --> PROVIDERS[Mock / external APIs]
 LOOP <--> DB[(PostgreSQL JSONB)]
 API --> OUT[Output / PII guards]
 OUT --> UI
```


## 30-Second Interview Answer

!!! tip "Say this in an interview"
    “I used a FastAPI boundary with authentication, ownership checks, and guardrails. The request enters a custom agent loop, which combines structured planning, worker execution, deterministic evaluation and PostgreSQL state persistence. Tool adapters let workers use either direct services or MCP, while side effects remain behind backend permission checks.”

## Technical Deep Dive

```mermaid
flowchart TD
    UI[React + TypeScript] --> API[FastAPI /chat]
    API --> GUARD[Auth, Ownership, Input Guards]
    GUARD --> LOOP[run_chat]
    LOOP --> NLU[NLU + Slot State]
    NLU --> PLAN[Validated Planner]
    PLAN --> COORD[Coordinator]
    COORD --> WORK[Flight / Booking Workers]
    WORK --> ADAPTER{Direct or MCP}
    ADAPTER --> PROVIDER[Mock / External Provider]
    COORD --> EVAL[Deterministic Evaluator]
    EVAL --> LOOP
    LOOP <--> DB[(PostgreSQL JSONB)]
    API --> OUT[Output / PII Guards]
    OUT --> UI
```

### Responsibility boundaries

| Component | Owns |
|---|---|
| React / Vite | User interface and displayed progress |
| FastAPI | HTTP, session access and guards |
| NLU / Planner | Interpreting user intent, proposing structured steps |
| Coordinator | Dependency selection, permissions and tool dispatch |
| Workers | Flight and booking domain operations |
| Evaluator | Outcomes after each step |
| State store | Multi-turn workflow record |

`/chat/stream` streams **safe progress stages**, not unfiltered raw LLM tokens; the final response is guarded before being returned.

**Repository evidence:** `app/api/chat.py`, `app/agent/loop.py`, `app/agent/coordinator.py`, `app/guardrails/`, `frontend/src/`.

## Interview Questions & Answers

??? question "Why not put everything inside the FastAPI route?"
    The route stays as the HTTP/security boundary; the agent loop and workers are testable application components.

??? question "Does Claude execute bookings?"
    No. Backend permissions and approval endpoints govern side effects.

??? question "What is streamed?"
    Progress/stage updates and a final guarded response, not raw unfiltered model output.

## Follow-up Challenge

Explain how the relevant control works **in code**, which evidence supports it, and how you would improve it for a larger production system. Be explicit about what is already implemented versus proposed.

## Claims to Avoid

!!! warning "Do not overclaim"
    Avoid: “FastAPI itself is the orchestration framework”; “All agent steps execute asynchronously in parallel.”

## Source Note

This chapter is derived from `PILOT_AI_Interview_Technical_Analysis.md; repository snapshot ac62c1e09e8ff52dadd50e8133001feeebb482a8 (2026-12-07)`. It summarizes an agent-generated repository review, not a new independent code audit or execution.

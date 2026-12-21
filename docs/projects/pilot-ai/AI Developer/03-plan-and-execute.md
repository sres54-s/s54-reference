# Plan-and-Execute Architecture

> **Study area:** PILOT AI → Interview for AI Developer  
> **Evidence:** Verified repository analysis unless explicitly labeled *proposed*.

## Quick Summary

Plan-and-execute splits **deciding which bounded actions are needed** from **executing those validated actions**. PILOT uses typed plans rather than unrestricted tool instructions.

## Visual Guide

!!! info "Diagram status"
    This diagram is based on the repository review. Where improvement proposals appear, they are explicitly labeled. It does not imply unverified runtime behavior.

### Plan, Execute, Evaluate — Verified Control Pattern

```mermaid
sequenceDiagram
 participant U as User
 participant P as Planner
 participant O as Orchestrator
 participant W as Worker
 participant E as Evaluator
 U->>P: Travel request
 P-->>O: Validated Plan / PlanSteps
 loop One eligible step at a time
 O->>W: Execute allowlisted action
 W-->>O: WorkerResult
 O->>E: Evaluate result
 E-->>O: CONTINUE / RETRY / ASK / FAIL / REPLAN
 end
 O-->>U: Result or approval / clarification
```


## 30-Second Interview Answer

!!! tip "Say this in an interview"
    “The planner returns a structured plan containing step IDs, worker names, actions, and dependencies. Pydantic and action validation reject invalid output. The coordinator then executes an allowed step and records its outcome. That separation gives us an auditable, testable execution path.”

## Technical Deep Dive

### Actual plan contract

`PlanStep` contains `id`, `worker`, `action`, `depends_on`, and `status`. The `Plan` validates unique IDs and rejects dependencies that refer to unknown steps.

The planner permits a bounded set of actions and generally prefers one to four steps. Workers reject unsupported actions independently of the model prompt.

### Example: representative booking progression

```mermaid
flowchart LR
    SEARCH[search_flights] --> SELECT[validate_options]
    SELECT --> BOOK[create_booking]
    BOOK --> APPROVE[Human confirmation]
```

This is a **conceptual simplified presentation of the verified built-in path**, not a claim that every user turn necessarily performs every stage.

### Why this design?

**Benefits:** explicit dependencies; intermediate inspection; predictable tool permissions; evaluation between actions; reusable worker contracts.

**Costs:** more code, state transitions, model/validation errors, and potential divergence between plan and actual situation.

Use a fixed deterministic workflow when the business task is fully predictable and dynamic planning adds no value.

**Repository evidence:** `app/agent/planning.py`, `app/models/planning.py`, `app/agent/coordinator.py`.

## Interview Questions & Answers

??? question "What stops the model inventing a tool?"
    Prompt constraints plus Pydantic plan validation, action validation and worker allowlists.

??? question "Why not use a single model call?"
    One call cannot safely enforce intermediate state transitions and approval gates.

??? question "Does a plan guarantee task success?"
    No; the executor and evaluator still handle provider failures, missing information and time budgets.

## Follow-up Challenge

Explain how the relevant control works **in code**, which evidence supports it, and how you would improve it for a larger production system. Be explicit about what is already implemented versus proposed.

## Claims to Avoid

!!! warning "Do not overclaim"
    Avoid: “The model autonomously chooses any tool”; “The planner alone makes execution safe.”

## Source Note

This chapter is derived from `PILOT_AI_Interview_Technical_Analysis.md; repository snapshot ac62c1e09e8ff52dadd50e8133001feeebb482a8 (2026-12-07)`. It summarizes an agent-generated repository review, not a new independent code audit or execution.

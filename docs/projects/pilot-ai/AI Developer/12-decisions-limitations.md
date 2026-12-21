# Engineering Decisions, Limitations & Interview Q&A

> **Study area:** PILOT AI → Interview for AI Developer  
> **Evidence:** Verified repository analysis unless explicitly labeled *proposed*.

## Quick Summary

The strongest interview story is not that PILOT is fully autonomous; it is that the implementation makes agent behavior **inspectable and constrained**, and its current limitations are explicit.

## Visual Guide

!!! info "Diagram status"
    This diagram is based on the repository review. Where improvement proposals appear, they are explicitly labeled. It does not imply unverified runtime behavior.

### Architecture Decisions — Scope and Trade-offs

```mermaid
flowchart TD
 A[Design choice] --> B{What problem is being solved?}
 B -->|Few local tools| D[Direct adapter: lower overhead]
 B -->|Interoperable tools| M[MCP: protocol boundary]
 B -->|Current small workflow| S[Sequential dependency scheduler]
 B -->|Proposed scale| P[Cycle checks + safe parallel READ]
 B -->|High-risk side effects| H[Backend WRITE approval]
```


## 30-Second Interview Answer

!!! tip "Say this in an interview"
    “I chose a plan-and-execute architecture because flight tasks benefit from explicit prerequisites, controlled tool access and evaluation after each step. I kept deterministic approval and failure decisions in backend code. The main trade-offs are additional orchestration complexity, sequential scheduling and prototype-grade state recovery. Before production, I would prioritize concurrency-safe state transitions, graph validation and systematic live evaluation.”

## Technical Deep Dive

### Decision matrix

| Decision | Benefit | Cost / limitation |
|---|---|---|
| Plan-and-execute | Explicit intermediate steps | More state and failure paths |
| Dependency modeling | Encodes prerequisites | No cycle detection or parallel scheduler |
| Custom loop | Precise HITL and budgets | Build own durable execution capabilities |
| Deterministic evaluator | Predictable and testable | Limited semantic critique |
| Direct + MCP adapters | Interchangeable tool boundary | Two integration paths to maintain |
| PostgreSQL JSONB | Flexible state aggregate | Requires concurrency controls |

### Honest next steps (proposed, not implemented)

1. Add cycle validation before accepting plans.
2. Add state versions, transactions, checkpoints and job leases.
3. Wire evidence-based replanning triggers and test against live observations.
4. Use distributed rate limiting and isolate MCP server credentials.
5. Add browser end-to-end tests and repeatable live-model/provider evaluations.
6. Document production failure recovery and incident handling.

### 60-second project presentation

“PILOT AI is a full-stack agentic flight-assistance prototype built with Python, FastAPI, React and PostgreSQL. Its main architectural feature is a plan-and-execute workflow: a planner creates typed steps and dependencies, a coordinator executes allowed worker actions, and a deterministic evaluator decides whether to continue, retry, ask for clarification or fail. The platform supports direct and MCP tool adapters, persistent conversation state, controlled booking approval, and layered guardrails. I chose this architecture to keep dynamic planning visible and testable. The current flows are mostly sequential; full autonomous replanning and durable distributed scheduling remain improvements rather than proven production capabilities.”

### Claims to verify before interviews

Personal authorship, current deployment health, live Claude/provider behavior, recent passing tests, and whether real-world booking outcomes exist. No code analysis alone can establish all of those.

**Repository evidence:** `app/agent/`, `app/tools/adapters/`, `app/agent/state.py`, `tests/`, `evals/`.

## Interview Questions & Answers

??? question "Why not LangGraph?"
    The custom bounded loop gives direct control, but also requires building persistence and graph runtime features.

??? question "What is your biggest engineering trade-off?"
    Dynamic validated plans gain auditability but raise complexity and recovery requirements.

??? question "What would you fix first?"
    Concurrency-safe state updates and durable checkpoints before increasing autonomy.

## Follow-up Challenge

Explain how the relevant control works **in code**, which evidence supports it, and how you would improve it for a larger production system. Be explicit about what is already implemented versus proposed.

## Claims to Avoid

!!! warning "Do not overclaim"
    Avoid: “Production-ready airline booking system”; “Autonomous replanning and general DAG parallelism are implemented.”

## Source Note

This chapter is derived from `PILOT_AI_Interview_Technical_Analysis.md; repository snapshot ac62c1e09e8ff52dadd50e8133001feeebb482a8 (2026-12-07)`. It summarizes an agent-generated repository review, not a new independent code audit or execution.

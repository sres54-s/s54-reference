# Reliability, Scalability & Observability

> **Study area:** PILOT AI → Interview for AI Developer  
> **Evidence:** Verified repository analysis unless explicitly labeled *proposed*.

## Quick Summary

PILOT has a strong prototype-level reliability toolkit, but it has not been proven as a high-concurrency, production-grade agent platform.

## Visual Guide

!!! info "Diagram status"
    This diagram is based on the repository review. Where improvement proposals appear, they are explicitly labeled. It does not imply unverified runtime behavior.

### Reliability Layers — Request to External Tool

```mermaid
flowchart LR
 R[Request] --> GUARD[Input / auth guards]
 GUARD --> LIMIT[Turn and spend budgets]
 LIMIT --> TOOL[Tool call with timeout]
 TOOL --> RETRY{Transient error?}
 RETRY -->|Yes, within limit| BACK[Bounded backoff]
 BACK --> TOOL
 RETRY -->|No| EVAL[Evaluate outcome]
 TOOL --> LOG[Traces / metrics / cost]
 EVAL --> LOG
```


## 30-Second Interview Answer

!!! tip "Say this in an interview"
    “I designed bounded behavior at several layers: tool and provider timeouts, retry/backoff, circuit breakers, limits on iterations and model/tool usage, cost budgets, and idempotency. I also track runs through logs and traces. For scale I would fix concurrent state updates, introduce durable queues and shared rate limits before adding parallel execution.”

## Technical Deep Dive

### Reliability toolbox

| Control | Why it matters |
|---|---|
| Timeouts | Prevent indefinite external waits |
| Retries + backoff | Handle eligible transient failures |
| Circuit breaker | Stop hammering failing dependencies |
| Agent budgets | Bound iterations, LLM calls, tools, tokens and latency |
| Spend cap | Keep shared model costs within limits |
| Limited offline mode | Offer bounded functionality when Claude is unavailable |
| Idempotency | Protect repeated booking operations |
| Logs/traces/metrics | Diagnose which step failed and where time/cost went |

### Known scaling limits

In-memory rate limits are per process. The JSONB aggregate needs concurrency guards. Stdio subprocesses may add startup cost at volume. Current worker execution and SSE mechanisms are not durable distributed jobs.

### Proposed architecture evolution

Stateless API replicas, a transactional work queue, versioned state transitions, leases, shared rate limits, tracing and bounded concurrent **READ** steps. Side effects and approvals should remain serialized and separately audited.

### Diagnostic example

If a flight provider becomes unavailable, inspect trace IDs, provider timeouts, retry classification and circuit-breaker state before deciding whether to fall back, ask the user or fail safely.

**Repository evidence:** `app/core/timeout.py`, `retry.py`, `circuit_breaker.py`, `idempotency.py`, `tracing.py`, `metrics.py`, `turn_insights.py`.

## Interview Questions & Answers

??? question "What happens when Claude is down?"
    Limited mode can use configured deterministic NLU/planning paths for supported cases, with mode recorded.

??? question "Can this serve 10,000 users today?"
    That claim is unverified; measure and address concurrency, state updates, queues and process-level limits first.

??? question "How would you debug a failing turn?"
    Follow trace ID across API, coordinator, tool, evaluator and persisted state.

## Follow-up Challenge

Explain how the relevant control works **in code**, which evidence supports it, and how you would improve it for a larger production system. Be explicit about what is already implemented versus proposed.

## Claims to Avoid

!!! warning "Do not overclaim"
    Avoid: “The architecture is proven production-scale”; “Retries are safe for every tool.”

## Source Note

This chapter is derived from `PILOT_AI_Interview_Technical_Analysis.md; repository snapshot ac62c1e09e8ff52dadd50e8133001feeebb482a8 (2026-12-07)`. It summarizes an agent-generated repository review, not a new independent code audit or execution.

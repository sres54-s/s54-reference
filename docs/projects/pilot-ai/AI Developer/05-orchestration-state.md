# Orchestrator, Workers & State Management

> **Study area:** PILOT AI → Interview for AI Developer  
> **Evidence:** Verified repository analysis unless explicitly labeled *proposed*.

## Quick Summary

The custom orchestrator is a bounded application-level loop. It coordinates validated plans, a dependency scheduler, domain workers, an evaluator and a persistent state aggregate.

## Visual Guide

!!! info "Diagram status"
    This diagram is based on the repository review. Where improvement proposals appear, they are explicitly labeled. It does not imply unverified runtime behavior.

### Orchestrator — Bounded Step Lifecycle

```mermaid
stateDiagram-v2
 [*] --> LoadState
 LoadState --> ExtractSlots
 ExtractSlots --> AskUser: missing details
 AskUser --> [*]
 ExtractSlots --> EnsurePlan: enough details
 EnsurePlan --> SelectStep
 SelectStep --> ExecuteRead: READ step
 SelectStep --> ApprovalPending: WRITE step
 ExecuteRead --> Evaluate
 Evaluate --> SelectStep: CONTINUE
 Evaluate --> ExecuteRead: RETRY (bounded)
 Evaluate --> AskUser: ASK_USER
 Evaluate --> Replan: REPLAN (limited trigger)
 Replan --> SelectStep
 Evaluate --> Finish: FAIL / terminal
 ApprovalPending --> Finish
 Finish --> PersistState
 PersistState --> [*]
```


## 30-Second Interview Answer

!!! tip "Say this in an interview"
    “The orchestrator owns execution control, while workers own domain operations. It loads AgentState, selects the next permitted step, invokes the corresponding worker, evaluates the result and updates state. Budgets limit iterations, tool calls, model usage, latency, retries and replans, so the agent cannot loop without bounds.”

## Technical Deep Dive

### Main controls

- `app/agent/loop.py`: turn-level state machine, including `_execute_plan_until_pause()`.
- `app/agent/coordinator.py`: ready-step selection, READ/WRITE gating, worker invocation.
- `app/agent/workers/`: `FlightWorker` supports search, option validation and status; `BookingWorker` handles booking actions.
- `app/agent/budget.py`: per-turn execution bounds.
- `app/agent/reflection.py`: post-step decisions.

### Example state fields

Conversation identity, language, travel slots, plan and step statuses, flight-search data, booking data, pending approval/question, tool and reflection history, retry/replan counts, transcript, and cost counters.

### Why custom orchestration?

For a constrained prototype it keeps state transitions and approval behavior transparent. The trade-off is maintaining scheduling, crash recovery and durable checkpoints yourself.

### Distinguish three concepts

- **Orchestrator:** decides *which allowed process step runs next*.
- **Worker:** executes a domain action with stable inputs and outputs.
- **State store:** records what happened and what is pending.

**Repository evidence:** `app/agent/loop.py`, `coordinator.py`, `workers/`, `budget.py`, `state.py`.

## Interview Questions & Answers

??? question "Is the orchestrator an LLM?"
    No. It is backend control flow. The LLM contributes interpretation and planning.

??? question "Why separate workers?"
    To isolate business-domain actions and keep contracts testable.

??? question "Can a restarted process restore the conversation?"
    Saved state supports continuity, but this is not automatically durable in-flight step recovery.

## Follow-up Challenge

Explain how the relevant control works **in code**, which evidence supports it, and how you would improve it for a larger production system. Be explicit about what is already implemented versus proposed.

## Claims to Avoid

!!! warning "Do not overclaim"
    Avoid: “The LLM runs the orchestration”; “Saving JSONB automatically provides exactly-once execution.”

## Source Note

This chapter is derived from `PILOT_AI_Interview_Technical_Analysis.md; repository snapshot ac62c1e09e8ff52dadd50e8133001feeebb482a8 (2026-12-07)`. It summarizes an agent-generated repository review, not a new independent code audit or execution.

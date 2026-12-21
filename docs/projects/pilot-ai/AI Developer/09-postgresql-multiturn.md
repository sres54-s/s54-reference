# PostgreSQL & Multi-Turn Persistence

> **Study area:** PILOT AI → Interview for AI Developer  
> **Evidence:** Verified repository analysis unless explicitly labeled *proposed*.

## Quick Summary

PILOT stores a Pydantic `AgentState` aggregate as JSONB in PostgreSQL. It also has normalized database structures for identity and business records. This differs from BullsNexa's lightweight SQLite workflow store.

## Visual Guide

!!! info "Diagram status"
    This diagram is based on the repository review. Where improvement proposals appear, they are explicitly labeled. It does not imply unverified runtime behavior.

### Conversation State — Persistence and Concurrency Risk

```mermaid
sequenceDiagram
 participant A as Request A
 participant B as Request B
 participant DB as PostgreSQL JSONB
 A->>DB: Load state version N
 B->>DB: Load state version N
 A->>A: Update local state
 B->>B: Update local state
 A->>DB: Save update A
 B->>DB: Save update B (potential lost update)
 Note over A,DB: Proposed: optimistic version check or row lock
```


## 30-Second Interview Answer

!!! tip "Say this in an interview"
    “Each conversation has a strongly validated state record containing its plan, travel data, pending approvals, history and execution counters. The application loads it for a new turn and writes it back to PostgreSQL as JSONB. This preserves multi-turn context, while production multi-instance use would still require versioning or locking to avoid lost updates.”

## Technical Deep Dive

### What is persisted?

- Conversation and language context
- Travel data and flight search state
- Structured plan and step statuses
- Pending question and approval
- Tool and evaluator history
- Retry and replan counts
- Cost and budget records

The state store has both in-memory and PostgreSQL implementations, with Pydantic validation when loading structured state.

### Why JSONB?

Flexible evolving agent state and straightforward aggregate serialization for a prototype. PostgreSQL also supports relational identity/booking data.

### Trade-off and race condition

Two concurrent requests could load the same state version, modify it separately and overwrite each other's changes. Proposed protection: row locking or optimistic version checks, plus transactional step transitions.

### State versus durable workflows

Persisted conversation state helps restore context; it does not guarantee that an interrupted external side effect can be resumed safely or executed exactly once. Checkpoints, leases and idempotency contracts would be additional work.

**Repository evidence:** `app/agent/state.py`, `app/db/schema.py`, `migrations/`, `app/api/ownership.py`.

## Interview Questions & Answers

??? question "Why PostgreSQL over SQLite?"
    It provides server-based multi-user access and supports identity, bookings and shared spend accounting.

??? question "Why not normalize every agent-state field?"
    JSONB is pragmatic while the schema evolves, though it complicates indexed queries and concurrency.

??? question "How do you prevent lost updates?"
    Use row locks or optimistic versioning, coordinated with transactional writes.

## Follow-up Challenge

Explain how the relevant control works **in code**, which evidence supports it, and how you would improve it for a larger production system. Be explicit about what is already implemented versus proposed.

## Claims to Avoid

!!! warning "Do not overclaim"
    Avoid: “PILOT persists agent state in SQLite”; “PostgreSQL alone guarantees durable execution.”

## Source Note

This chapter is derived from `PILOT_AI_Interview_Technical_Analysis.md; repository snapshot ac62c1e09e8ff52dadd50e8133001feeebb482a8 (2026-12-07)`. It summarizes an agent-generated repository review, not a new independent code audit or execution.

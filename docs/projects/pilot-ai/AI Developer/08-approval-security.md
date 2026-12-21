# Human Approval, Guardrails & Booking Safety

> **Study area:** PILOT AI → Interview for AI Developer  
> **Evidence:** Verified repository analysis unless explicitly labeled *proposed*.

## Quick Summary

The strongest safety boundary is structural backend enforcement: permission classes, action allowlists, ownership checks and mandatory human approval for writes.

## Visual Guide

!!! info "Diagram status"
    This diagram is based on the repository review. Where improvement proposals appear, they are explicitly labeled. It does not imply unverified runtime behavior.

### READ vs WRITE — Approval Boundary

```mermaid
sequenceDiagram
 participant O as Coordinator
 participant G as Permission rules
 participant U as User
 participant API as Approval endpoint
 participant DB as Booking store
 O->>G: Classify action
 alt READ
 G-->>O: Authorized READ
 O->>O: Execute worker
 else WRITE
 G-->>O: Queue pending approval
 O-->>U: Approval request
 U->>API: Confirm or cancel
 API->>API: Authenticate and validate
 alt confirmed
 API->>DB: Approved booking write
 else canceled
 API-->>U: No write
 end
 end
```


## 30-Second Interview Answer

!!! tip "Say this in an interview"
    “PILOT classifies actions as READ or WRITE. READ operations may execute through approved workers, but `create_booking` queues a pending approval instead of writing immediately. An authenticated confirmation endpoint is required to proceed. Prompt-injection filters help, but permissions and approval are the real control boundary.”

## Technical Deep Dive

### Security layers verified by the analysis

1. Password hashing and HttpOnly session authentication.
2. Per-user conversation ownership authorization.
3. Input length/control-character validation and heuristic prompt-injection guard.
4. API rate limiting by IP/conversation.
5. Output filtering and email/phone redaction.
6. Allowed worker-action pairs and READ/WRITE classification.
7. Pending approval for booking writes.
8. Parameterized SQL, tracing and redacted logs.

### Approval flow

```mermaid
flowchart TD
    P[Planner proposes create_booking] --> C[Coordinator checks WRITE permission]
    C --> H[Create pending approval]
    H --> U{Authenticated user decision}
    U -->|Confirm| B[Authorized booking record operation]
    U -->|Reject| X[Cancel / no write]
```

**Residual risks:** heuristic injection detection is incomplete; shared demo identity is not production identity management; mock checkout is not payment processing; real provider behavior needs independent verification.

### Interview distinction

**Prompt instruction** = a request that the model should behave. **Permission gate** = enforced application logic that refuses prohibited operations, even if the model tries to request them.

**Repository evidence:** `app/agent/coordinator.py`, `app/agent/permissions.py`, `app/api/ownership.py`, `app/auth/`, `app/guardrails/`.

## Interview Questions & Answers

??? question "What if the model requests a write without approval?"
    The coordinator queues approval; the model cannot bypass the confirmation endpoint.

??? question "Is prompt filtering enough?"
    No. It is heuristic; structural authorization must be enforced separately.

??? question "Can you accept real payment card details?"
    No. The project documents a mock checkout, not a compliant real payment pipeline.

## Follow-up Challenge

Explain how the relevant control works **in code**, which evidence supports it, and how you would improve it for a larger production system. Be explicit about what is already implemented versus proposed.

## Claims to Avoid

!!! warning "Do not overclaim"
    Avoid: “Prompt injection is impossible”; “PILOT performs real payment processing.”

## Source Note

This chapter is derived from `PILOT_AI_Interview_Technical_Analysis.md; repository snapshot ac62c1e09e8ff52dadd50e8133001feeebb482a8 (2026-12-07)`. It summarizes an agent-generated repository review, not a new independent code audit or execution.

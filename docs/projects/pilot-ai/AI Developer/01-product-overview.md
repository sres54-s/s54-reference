# Product Overview & User Journey

> **Study area:** PILOT AI → Interview for AI Developer  
> **Evidence:** Verified repository analysis unless explicitly labeled *proposed*.

## Quick Summary

PILOT AI is a flight-search and booking-assistance **prototype**. Its purpose is to convert conversational travel requests into a validated, inspectable workflow rather than an uncontrolled sequence of model-generated instructions.

## Visual Guide

!!! info "Diagram status"
    This diagram is based on the repository review. Where improvement proposals appear, they are explicitly labeled. It does not imply unverified runtime behavior.

### User Journey — Verified Flow

```mermaid
flowchart LR
 A[User request] --> B[Authenticated chat]
 B --> C[Extract travel details]
 C --> D{Enough information?}
 D -->|No| E[Ask clarification]
 E --> B
 D -->|Yes| F[Search flight options]
 F --> G[User selection]
 G --> H[Approval for booking write]
 H --> I[Prototype booking record]
```


## 30-Second Interview Answer

!!! tip "Say this in an interview"
    “PILOT is a stateful flight-assistance prototype. A user describes a trip in natural language, and the backend extracts travel requirements, asks for missing information, builds a validated plan, and executes permitted flight-search steps. Booking writes are held for human confirmation. It demonstrates conversational workflow design, not real ticket issuance or payment processing.”

## Technical Deep Dive

### Verified end-to-end journey

1. A React interface sends a request to authenticated FastAPI routes, including `/chat` and `/chat/stream`.
2. The API checks conversation ownership, input constraints and guardrails.
3. `run_chat()` loads the conversation state, extracts travel slots and reconciles them with earlier turns.
4. Coverage and dialogue rules may ask for route, date, passengers, preferences or flight choice.
5. A planner creates a validated plan; the coordinator selects a dependency-ready step.
6. Read-only search/validation may run; a booking write pauses for explicit approval.
7. The system persists state and returns a filtered response.

!!! note "Project boundaries"
    Europe coverage rules and mock provider data are part of the verified prototype. A controlled booking record and mock checkout are **not** airline ticketing or real payment processing.

### Business value versus demonstrated outcomes

The architecture aims to reduce manual steps and make decisions auditable. No independently verified user adoption, conversion lift or real-booking outcome is reported. Avoid presenting potential value as proven business impact.

**Repository evidence:** `app/api/chat.py`, `app/agent/loop.py`, `app/agent/nlu.py`, `app/agent/state.py`.

## Interview Questions & Answers

??? question "What problem does PILOT solve?"
    It turns conversational trip requests into a validated workflow with clear pauses for missing data or human approval.

??? question "What is the actual scope?"
    Flight assistance and controlled prototype booking steps, not verified real ticket issuance or payments.

??? question "Why do users need state?"
    Multi-turn inputs, flight choices and pending approvals must survive across turns.

## Follow-up Challenge

Explain how the relevant control works **in code**, which evidence supports it, and how you would improve it for a larger production system. Be explicit about what is already implemented versus proposed.

## Claims to Avoid

!!! warning "Do not overclaim"
    Avoid: “It books and pays for real tickets automatically”; “It has proven business adoption.”

## Source Note

This chapter is derived from `PILOT_AI_Interview_Technical_Analysis.md; repository snapshot ac62c1e09e8ff52dadd50e8133001feeebb482a8 (2026-12-07)`. It summarizes an agent-generated repository review, not a new independent code audit or execution.

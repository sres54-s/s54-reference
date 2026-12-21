# PILOT AI vs BullsNexa — Architecture Comparison

> **Goal:** Explain why two different agent designs were appropriate for different tasks. PILOT details come from the source-reviewed report; BullsNexa descriptions use the previously established project baseline rather than a fresh code audit.

| Dimension | PILOT AI | BullsNexa AI |
|---|---|---|
| Product | Flight-search and booking-assistance prototype | Campaign brief to launch-ready plan |
| Backend | Python / FastAPI | Node.js / TypeScript / Fastify |
| Agent design | Structured plan-and-execute | Bounded single-agent tool-calling loop |
| Planning | Typed `PlanStep`, dependencies | Model proposes allowed next action |
| Scheduler | First dependency-ready step; **sequential** | Predetermined allowed progression |
| Tools | Worker interface, direct/MCP adapters | Narrow deterministic business tools |
| Reflection | Deterministic post-step evaluator | Business validation and controlled runtime errors |
| Replanning | Replacement mechanism; normal trigger limited | No separate replan mechanism in baseline |
| State | PostgreSQL JSONB, multi-turn | SQLite workflow runs |
| Human safety | READ/WRITE separation, approval before booking record | Campaign approval and deterministic readiness |
| Scalability | Additional state versioning and queues needed | Local persistence/scale limits |

## Visual Guide

!!! info "Diagram status"
    This diagram is based on the repository review. Where improvement proposals appear, they are explicitly labeled. It does not imply unverified runtime behavior.

### Two Architectures — Compare the Design Intent

```mermaid
flowchart LR
 subgraph B[BullsNexa AI]
 BI[Campaign brief] --> BA[Single tool-using agent]
 BA --> BD[Deterministic readiness rules]
 BD --> BH[Human approval]
 end
 subgraph P[PILOT AI]
 PI[Travel request] --> PP[Structured planner]
 PP --> PC[Dependency-aware coordinator]
 PC --> PE[Deterministic evaluator]
 PC --> PH[Booking WRITE approval]
 end
```


## 45-second interview comparison

> “BullsNexa needed a controlled business validation workflow, so a smaller tool-calling agent and deterministic decision engine were appropriate. PILOT had a more conversational, multi-step travel flow, so I explored typed plans, dependency-aware scheduling, specialized workers and an evaluator between steps. Neither system gives the model final authority over high-impact actions. PILOT is not yet a parallel DAG engine or a proven autonomous replanner; those are explicit future improvements.”

## The key trade-off

**More flexible planning** yields richer state and higher orchestration cost. **Simpler bounded execution** yields lower complexity and tighter business predictability. The best architecture depends on changing workflow needs, integrations and risk.

## Interview follow-ups

??? question "Why not build BullsNexa with multiple agents?"
    The workflow is narrow and its business decision is deterministic. More agents would add coordination and testing overhead without a demonstrated need.

??? question "Why not make PILOT a fully autonomous system?"
    Real-world travel and booking operations require trusted user data, permission checks, approval boundaries and limited side effects. Bounded planning is more defensible than uncontrolled actions.

??? question "Which project demonstrates stronger state management?"
    PILOT includes a richer multi-turn PostgreSQL aggregate with ownership checks, but it still lacks proven durable distributed step recovery. BullsNexa emphasizes a bounded campaign run and approval lifecycle.

!!! warning "Privacy and attribution"
    Before publishing, verify ownership of implementation work and remove any internal names, secrets, customer data, or private references. This is an architecture comparison, not proof of sole authorship.

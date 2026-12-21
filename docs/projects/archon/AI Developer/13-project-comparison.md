# 13 — ARCHON vs BullsNexa vs PILOT AI

## Quick Overview

The three projects demonstrate different AI-system patterns. ARCHON is a fixed domain pipeline with per-lead fan-out. BullsNexa is a bounded single tool-using agent. PILOT AI is a plan-and-execute system with explicit dependencies and workers.

!!! info "Evidence boundary"
    ARCHON findings are verified from its audited source. BullsNexa and PILOT AI use the documented baselines supplied for this comparison, not a fresh audit in this chapter.

## 30-Second Interview Answer

> ARCHON demonstrates specialized business stages and batch orchestration: discover, research, draft, approve, and report. BullsNexa demonstrates a single bounded agent with deterministic business tools. PILOT demonstrates explicit planning, dependency-ready scheduling, workers, and persistent conversational state. ARCHON is less dynamically agentic than PILOT but uniquely shows fan-out/fan-in processing and an end-to-end outreach safety boundary.

## Comparison Table

| Dimension | ARCHON | BullsNexa | PILOT AI |
|---|---|---|---|
| Architecture | fixed five-stage pipeline | single bounded tool agent | plan-and-execute workers |
| Planning | no dynamic planner | bounded custom loop | explicit planner/replacement |
| Parallelism | per-lead fan-out | controlled tool sequence | dependency-ready scheduling |
| State | Campaign/Lead/Research/Outreach | SQLite | PostgreSQL JSONB |
| Tools | predetermined production integrations | controlled business tools | MCP/direct adapters |
| Approval | email approval before adapter | human approval | READ/WRITE boundaries |
| Recovery | no durable resume | bounded execution | retry/replan infrastructure |
| Unique lesson | pipeline specialization + batch partial failure | tool safety + deterministic rules | planning + dependencies |

## Architecture Spectrum

```mermaid
flowchart LR
    B[BullsNexa\nSingle bounded agent] -->|more specialization| A[ARCHON\nFixed domain stages]
    A -->|more dynamic planning| P[PILOT AI\nPlan + dependencies + workers]
```

## Code-Level Example

ARCHON’s control flow is application-defined:

```js
const leads = await findLeads(...);
const research = await researchAllLeads(leads, ...);
const emails = await writeAllEmails(successfulLeads, research, ...);
```

This differs from a planner producing a dependency graph or one model selecting from business tools.

## Engineering Decisions

No pattern is universally superior. A fixed pipeline is strong when business stages are known and auditability matters. A single agent is compact for bounded tool tasks. Plan-and-execute is appropriate when tasks and dependencies vary at runtime.

## Trade-offs & Limitations

- ARCHON’s stage specialization adds code and rigid order.
- BullsNexa’s single-agent design can centralize too much reasoning.
- PILOT’s planner/worker model adds coordination and state complexity.
- Comparing “number of agents” alone is misleading.

## Interview Questions

??? question "What does ARCHON uniquely demonstrate?"
    **Short:** Per-lead fan-out/fan-in inside a concrete sales workflow with draft review and controlled outreach.

    **Detailed:** It combines structured handoffs, partial research failure, persistent campaign records, and a later approval effect.

??? question "When would BullsNexa’s pattern be better?"
    **Short:** For one bounded goal with a small controlled toolset and deterministic rules.

    **Detailed:** It reduces inter-stage coordination when separate specialist contracts add little value.

??? question "When would PILOT’s pattern be better?"
    **Short:** When tasks need dynamic plans, dependencies, multiple worker roles, and replanning.

    **Detailed:** It trades simplicity for flexibility and explicit scheduling.

## Follow-up Questions

- Can ARCHON evolve into plan-and-execute?
- How do approval boundaries differ?
- Which project best demonstrates reliability engineering?

## Claims to Avoid

!!! danger
    Do not rank projects by autonomy alone or claim ARCHON has dynamic planning. Label non-ARCHON baselines as documented.

## Key Takeaways

- Architecture should follow task variability and safety needs.
- ARCHON’s strength is domain pipeline orchestration.
- Honest comparisons demonstrate engineering judgment.


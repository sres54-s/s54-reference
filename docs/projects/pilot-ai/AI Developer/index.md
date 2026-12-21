# Interview for AI Developer — PILOT AI

This section is a **technical interview study guide** based on the PILOT AI repository analysis. It prioritizes areas that differ from the BullsNexa interview curriculum: explicit plans and dependencies, worker contracts, MCP, deterministic reflection, persistent conversation state, approvals, and agent evaluations.

## Visual Guide

!!! info "Diagram status"
    This diagram is based on the repository review. Where improvement proposals appear, they are explicitly labeled. It does not imply unverified runtime behavior.

### Visual Study Map — PILOT AI

```mermaid
flowchart TD
 PRO[Product and user journey] --> ARCH[Architecture and FastAPI]
 ARCH --> AGENT[Plan-and-execute]
 AGENT --> DEPS[Dependency scheduling]
 DEPS --> ORCH[Orchestration and state]
 ORCH --> MCP[MCP and direct tools]
 ORCH --> EVAL[Reflection / error handling]
 EVAL --> SAFE[Approval and guardrails]
 SAFE --> DB[PostgreSQL state]
 DB --> REL[Reliability and observability]
 REL --> TEST[Testing and evaluations]
 TEST --> COMP[Trade-offs and BullsNexa comparison]
```


## Suggested study order

**High priority:** Chapters 3 → 4 → 5 → 6 → 7 → 11 → 12.  
**Then:** Chapters 8 → 9 → 10 → 2 → 1 and the [architecture comparison](13-pilot-vs-bullsnexa.md).

## Evidence rules

- **Verified in source:** reported as observed in the code review.
- **Documented, not rerun:** 800/800 pytest claim.
- **Proposed:** cycle detection, parallel ready-set execution, distributed checkpoints, production replanning and high-concurrency scaling.
- **Not evidenced:** live operational reliability, real ticketing/payment and individual personal authorship.

## Interview speaking structure

1. Describe the user problem in one sentence.
2. Explain the architecture and your confirmed contribution.
3. Follow one request through planner → coordinator → workers → evaluator.
4. Give one failure or security example.
5. State a measurable test fact **with its evidence status**.
6. Finish with a clear trade-off and next improvement.

> **Public publishing note:** This guide deliberately avoids secrets or confidential screenshots. Always run the repository privacy scan and review source attribution before committing.

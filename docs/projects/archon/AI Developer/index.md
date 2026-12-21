# ARCHON — AI Developer Interview Guide

This handbook explains the **verified implementation** of ARCHON, an AI-assisted sales-outreach prototype. It is based on a source audit, not on marketing claims. The guide distinguishes production code, experiments, documented claims, and proposed improvements.

!!! info "Evidence labels"
    **Verified in source** means observed in the audited code. **Documented** means stated in engineering notes but not independently rerun. **Proposed** describes a future design. **Not verified** means evidence is missing.

## Study map

```mermaid
flowchart TD
    S[Product and verified scope] --> A[Five-stage architecture]
    A --> O[Orchestration]
    O --> P[Parallelism and failures]
    P --> D[Data contracts]
    D --> I[Integrations and tool use]
    I --> H[HITL email safety]
    H --> SEC[Security]
    SEC --> DB[Database and state]
    DB --> OBS[Observability]
    OBS --> T[Testing]
    T --> PROD[Production design]
    PROD --> C[Project comparison]
    C --> Q[Interview practice]
```

## Chapters

<div class="grid cards" markdown>

-   **01 · Product & Scope**

    ---

    Understand the user journey, implemented MVP, and prototype boundaries.

    [:octicons-arrow-right-24: Start](01-product-scope.md)

-   **02 · Five-Stage Architecture**

    ---

    Separate LLM-powered stages from deterministic services.

    [:octicons-arrow-right-24: Explore](02-five-stage-architecture.md)

-   **03 · Orchestration**

    ---

    Trace the Next.js workflow from query to approval.

    [:octicons-arrow-right-24: Follow the flow](03-orchestration-workflow.md)

-   **04 · Parallelism & Failures**

    ---

    Learn `Promise.all`, error isolation, and scale limits.

    [:octicons-arrow-right-24: Study concurrency](04-parallelism-failures.md)

-   **05 · Data Contracts**

    ---

    Structured generation, Zod, and validated handoffs.

    [:octicons-arrow-right-24: Inspect contracts](05-data-contracts.md)

-   **06 · Integrations & Tool Use**

    ---

    Tavily, Firecrawl, Claude, Resend, and the experimental tool loop.

    [:octicons-arrow-right-24: Review integrations](06-integrations-tool-use.md)

-   **07 · Email Safety**

    ---

    Review, bounded rewrite, approval, and idempotency risks.

    [:octicons-arrow-right-24: Learn HITL](07-email-review-approval.md)

-   **08 · Security**

    ---

    Prompt-injection defenses and remaining trust-boundary risks.

    [:octicons-arrow-right-24: Analyze security](08-prompt-injection-security.md)

-   **09 · Database & State**

    ---

    Prisma/Turso records versus durable workflow execution.

    [:octicons-arrow-right-24: Map state](09-database-state.md)

-   **10 · Observability**

    ---

    Step traces, guardrail logs, error propagation, and limitations.

    [:octicons-arrow-right-24: Trace execution](10-observability-errors.md)

-   **11 · Testing**

    ---

    Eight Jest files, 81 declared tests, and missing test layers.

    [:octicons-arrow-right-24: Assess evidence](11-testing-evaluations.md)

-   **12 · Production Design**

    ---

    Queues, bounded workers, idempotency, auth, and monitoring.

    [:octicons-arrow-right-24: Design evolution](12-scalability-production.md)

-   **13 · Project Comparison**

    ---

    Compare ARCHON with BullsNexa and PILOT AI honestly.

    [:octicons-arrow-right-24: Compare](13-project-comparison.md)

-   **14 · Interview Questions**

    ---

    Project pitches, 20 technical questions, follow-ups, and claims to avoid.

    [:octicons-arrow-right-24: Practice](14-interview-questions.md)

</div>

## Recommended order

For a fast interview review, study **02 → 03 → 04 → 07 → 08 → 09 → 12 → 14**. For a full technical understanding, follow the numbered order.

!!! warning "Public-safe content"
    Examples are anonymized. This guide contains no credentials, private recipients, lead identities, or confidential screenshots.


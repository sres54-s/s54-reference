# 03 — Orchestration & End-to-End Workflow

## Quick Overview

The orchestration entry point is `POST /api/campaign`. It is custom async JavaScript inside a Next.js route. Each stage awaits the data it needs; per-lead concurrency exists inside research, drafting, and persistence.

## 30-Second Interview Answer

> The campaign API route is ARCHON’s custom orchestrator. It creates a campaign, finds leads, persists them, researches them, excludes failed research, writes and reviews drafts, persists pending outreach, and generates a pre-send report. Later, PATCH handles editing, approval, and sending. This is explicit sequential orchestration with internal parallel batches, not a graph framework or durable workflow engine.

## Technical Deep Dive

The workflow starts when the client calls `runCampaign`. The route validates only the presence of `query`, then performs best-effort campaign creation. Database failures often log and continue with demo IDs. Research failures are represented in-band and excluded downstream. A top-level unhandled failure returns HTTP 500.

## Sequence Diagram

```mermaid
sequenceDiagram
    actor User
    participant UI as Dashboard
    participant API as Campaign route
    participant LF as Lead Finder
    participant R as Researcher
    participant W as Email Writer
    participant DB as Prisma/Turso
    participant REP as Reporter
    User->>UI: Query + filters
    UI->>API: POST /api/campaign
    API->>DB: Create Campaign (best effort)
    API->>LF: findLeads
    LF-->>API: Lead[]
    API->>DB: Persist leads concurrently
    API->>R: researchAllLeads
    R-->>API: success/error per lead
    API->>DB: Persist successful research
    API->>W: writeAllEmails(successful leads)
    W-->>API: Reviewed drafts
    API->>DB: Persist pending Outreach
    API->>REP: report + insights
    REP-->>API: Pre-send report
    API-->>UI: Campaign response
    User->>UI: Approve draft
    UI->>API: PATCH action=approved
    API->>DB: Load Outreach
    API->>API: approval guard + send adapter
    API->>DB: Store result
    API-->>UI: sent/failed/blocked
```

## Code-Level Example

```js
const leads = await findLeads(...);
const researches = await researchAllLeads(leads, logContext);
const successfulResearches = researches.filter((r) => !r.error);
const emails = await writeAllEmails(leadsWithResearch, successfulResearches, logContext);
const report = await generateReport(draftResults, logContext);
const insights = await generateInsights(report, logContext);
```

## Engineering Decisions

Explicit orchestration makes the business order obvious and keeps failure behavior close to the route. The `maxDuration = 300` hint permits a longer request, but it does not add recovery or provider timeouts.

Alternatives include a queue with stage workers, a durable workflow engine, or a graph runtime. Those add operational complexity but support resume, retries, cancellation, and scale.

## Trade-offs & Limitations

- One long HTTP request is vulnerable to disconnection and deployment limits.
- Campaign records can be partially populated.
- Database writes are not one transaction.
- Insight failure can fail the POST even after drafts were created.
- There is no retry/resume endpoint for an interrupted stage.

## Interview Questions

??? question "Why are the main stages sequential?"
    **Short:** Each stage depends on the previous stage’s result.

    **Detailed:** Research needs leads; email writing needs successful research; reporting needs draft statuses. Independent items inside a stage can still run concurrently.

??? question "Is there a dedicated orchestrator service?"
    **Short:** No. The Next.js campaign route is the orchestrator.

    **Detailed:** It imports all stage functions and defines control flow with `await`, filters, and persistence calls.

??? question "Can the workflow resume?"
    **Short:** Not reliably. Business records persist, but there are no durable checkpoints or execution attempts.

    **Detailed:** Recovery would require explicit workflow-run state, stage status, idempotent operations, and a worker able to resume from a checkpoint.

## Follow-up Questions

- Which stages should be jobs rather than HTTP work?
- How would cancellation propagate?
- How would you handle a reporter failure after draft persistence?

## Claims to Avoid

!!! danger
    Do not claim LangGraph/CrewAI orchestration, durable execution, automatic resume, or transactional pipeline completion.

## Key Takeaways

- The route is a simple, readable custom orchestrator.
- Stage sequence is explicit; approval is a later request.
- Persistence and durable workflow execution are different concepts.


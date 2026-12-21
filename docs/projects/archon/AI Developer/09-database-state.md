# 09 — Prisma/Turso & State Management

## Quick Overview

ARCHON uses Prisma with the libSQL adapter and a Turso configuration. Four models store campaigns, leads, research, and outreach. This preserves business records but does not create durable workflow execution.

## 30-Second Interview Answer

> ARCHON persists Campaign, Lead, Research, and Outreach records through Prisma and Turso/libSQL. Campaign has many leads; each lead can have one research record and one outreach draft. The schema captures review and send status, but not workflow attempts, checkpoints, approver identity, idempotency keys, or locks. Therefore persistence survives requests, but an interrupted campaign cannot reliably resume.

## Technical Deep Dive

Campaign stores query, requested count, filters, aggregate counts, status, and timestamps. Lead stores contact/company fields. Research stores the brief, JSON-string technology stack, and review status. Outreach stores subject/body, send/review status, human-review flag, regeneration count, and timestamps.

## ER Diagram

```mermaid
erDiagram
    CAMPAIGN ||--o{ LEAD : contains
    LEAD ||--o| RESEARCH : has
    LEAD ||--o| OUTREACH : has
    CAMPAIGN {
      string id PK
      string query
      int requestedLeadCount
      string status
    }
    LEAD {
      string id PK
      string campaignId FK
      string companyName
      string email
    }
    RESEARCH {
      string id PK
      string leadId FK_UK
      string problem
      string reviewStatus
    }
    OUTREACH {
      string id PK
      string leadId FK_UK
      string status
      string reviewStatus
      boolean needsHumanReview
    }
```

## Code-Level Example

```prisma
model Outreach {
  leadId           String  @unique
  status           String  @default("pending")
  reviewStatus     String  @default("pending")
  needsHumanReview Boolean @default(false)
  lead Lead @relation(fields: [leadId], references: [id], onDelete: Cascade)
}
```

## Engineering Decisions

The compact relational model suits an MVP and makes UI history straightforward. One-to-one research/outreach simplifies the current “latest state” view. A production design would add WorkflowRun, StageAttempt, AuditEvent, DeliveryOutbox, provider IDs, and version fields.

## Trade-offs & Limitations

- No transaction spans campaign stages or persistence batches.
- `Promise.all` can leave partial writes.
- Latest status overwrites history.
- No optimistic/pessimistic send lock.
- Research technology arrays are stored as JSON text.
- Database failure fallback can return non-persistent results with mock IDs.

## Interview Questions

??? question "Why is persistence not durable orchestration?"
    **Short:** Records store outcomes, not executable checkpoints or retry leases.

    **Detailed:** Resume needs stage status, attempt history, idempotent commands, ownership/lease, and a worker scheduler.

??? question "What does the unique leadId provide?"
    **Short:** At most one current Research and Outreach row per lead.

    **Detailed:** It prevents duplicate current rows but does not prevent duplicate external sends.

??? question "How would you add an outbox?"
    **Short:** Atomically create a unique delivery event and transition the draft, then let a worker deliver it.

    **Detailed:** Store idempotency key, state, attempts, provider message ID, and timestamps in the same transaction.

## Follow-up Questions

- Would PostgreSQL change the workflow model?
- How would you store immutable approval history?
- Which isolation level would sending need?

## Claims to Avoid

!!! danger
    Do not claim transactionally consistent stages, automatic resume, event sourcing, or exactly-once delivery.

## Key Takeaways

- The schema models business state clearly for an MVP.
- Workflow execution metadata is missing.
- Idempotency requires both schema and control-flow changes.


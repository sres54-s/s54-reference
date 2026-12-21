# 08 · Database, Persistence & Human Approval

> **Learning goal:** distinguish run state, stored history, approval integrity, and production durability.

## 8.1 SQL vs NoSQL

**SQL relational databases** organize structured records and relationships, support queries and transactions, and are well suited to runs, approvals, events, and audit records. **NoSQL** describes several alternatives (document, key-value, wide-column, graph); these can help with flexible schemas, specific access patterns, or different scale requirements.

Do not oversimplify this as “SQL only structured, NoSQL only unstructured.” JSON fields exist in relational databases, and NoSQL systems often enforce schema-like contracts.

## 8.2 SQLite, schema design, and CRUD

BullsNexa uses Node’s built-in `node:sqlite`, minimizing native binary build dependencies. It persists run history, traces, and approvals. The module's maturity and the absence of migrations/backup/retention are documented limitations.

**Illustrative schema (not the source DDL):**

```sql
CREATE TABLE runs (
  id TEXT PRIMARY KEY,
  execution_status TEXT NOT NULL,
  business_status TEXT,
  created_at TEXT NOT NULL
);
CREATE TABLE trace_events (
  id TEXT PRIMARY KEY,
  run_id TEXT NOT NULL REFERENCES runs(id),
  event_type TEXT NOT NULL,
  created_at TEXT NOT NULL
);
```

CRUD means create, read, update, delete. CRUD endpoints are not automatically permission-safe; checks must be enforced on the server.

## 8.3 Transactions, persistence, and integrity

A **transaction** groups database operations into an atomic unit: either all changes are committed, or the database rolls back on failure. This matters when inserting a run and related trace records, and when recording approval decisions. SQLite persists data across process restarts *when configured with durable storage*, but a platform’s ephemeral filesystem can still lose files.

**Persistence** is not the same as **checkpoint/resume**. Saving final run history does not imply that a half-complete agent can resume at the exact failed step after a process crash.

## 8.4 Run history, execution state, and audit records

The public project stores runs, per-step trace events, decision metadata, and approval state. It exposes run history by HTTP. Execution state (`COMPLETED`, `FAILED`) and business state (`READY`, `NEEDS_REVIEW`, `BLOCKED`) must be separate because they answer different questions.

A useful audit record captures **who/what acted, when, which version of the rules, which data or plan was approved, and the resulting decision**. The prototype's reviewer label is not equivalent to authenticated audit-grade identity.

## 8.5 Human-in-the-loop, hashes, and idempotency

There are **two human interventions**:

1. **Extraction review:** a person corrects the draft before evaluation.
2. **Business approval:** a reviewer explicitly approves/rejects cases that require human authorization.

A **plan fingerprint/hash** ties approval to the content that was reviewed. When a brief or plan changes, previous approval must not silently authorize a different version. A fingerprint helps integrity; it does not prove the reviewer's identity.

**Idempotency** means repeating the same operation does not create a second unintended side effect. In a future system that actually publishes campaigns or sends emails, idempotency keys and unique database constraints would be critical. The current prototype does not publish ads.

## 8.6 Database and approval implementation review

**Interview answer:**

> “I use SQLite to store runs, traces, and approval records in the MVP. The system separates technical execution from business readiness. Risky cases pause for approval, and an approval is linked to the reviewed plan so that changes cannot quietly reuse an old decision. For production, I would add per-user authentication, managed storage, backups, migrations, and durable resume support.”

**Exercise:** Design how you would enforce a one-time approval transition with a transaction and compare the expected plan hash before approving. Explain how to handle a concurrent change to the campaign.

**Claims to avoid:** audit-grade identity, robust multi-tenant isolation, and crash-safe resumability—all require additional production engineering.

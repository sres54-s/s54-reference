# 11 · Database — Technical Interview

> **Scope:** General AI Developer interview preparation. BullsNexa uses local `node:sqlite` for its MVP; production recommendations below are **not implemented claims**.

## Quick summary

Databases persist records, workflows, tool results and approval history. The choice of database should depend on relations, query patterns, concurrency, transactional integrity and operating requirements rather than on whether data looks “structured” or “unstructured.”

## 30-second interview answer

> “I would use a relational database when data has clear relationships and transactions are important. In BullsNexa, I used SQLite because the MVP needed simple local persistence without running a separate database server. For a larger multi-user service, I would evaluate managed PostgreSQL and add migrations, backups and access controls. I'd also distinguish saving run history from building true checkpoint-based workflow recovery.”

## SQL vs NoSQL

| Choice | Good fit | Examples | Caution |
|---|---|---|---|
| Relational SQL | Connected records, joins, transactions, constraints | SQLite, PostgreSQL, MySQL | Schema and migrations need care |
| Document NoSQL | Flexible documents and document-centric access | MongoDB | Plan access patterns and consistency |
| Key-value | Fast key lookup or short-lived caches | Redis | Not a substitute for durable relational history by default |
| Graph | Relationship traversal and connected entities | Neo4j | Adds operational complexity when simple joins suffice |

**Tricky point:** Neither SQL nor NoSQL is *always* better. PostgreSQL can store JSON, and many NoSQL databases support transactions.

## CRUD and REST are different layers

CRUD means **Create, Read, Update, Delete** for stored records. REST-style HTTP interfaces may use POST, GET, PUT/PATCH and DELETE to expose operations, but the HTTP method is not the same thing as the SQL statement.

```sql
-- Educational example, not a copy of the BullsNexa schema.
CREATE TABLE campaign_runs (
  id TEXT PRIMARY KEY,
  status TEXT NOT NULL,
  decision TEXT,
  created_at TEXT NOT NULL
);

INSERT INTO campaign_runs (id, status, created_at)
VALUES ('run-001', 'COMPLETED', '2026-12-21T00:00:00Z');

SELECT id, status, decision FROM campaign_runs WHERE id = 'run-001';
```

## What is a transaction?

A transaction groups operations that must be committed together or rolled back together.

**Example:** Approving a campaign could require updating the approval status and recording the approval event. If one write succeeds and the other fails, the system might show inconsistent data. A transaction helps make these writes atomic.

**ACID:** Atomicity, Consistency, Isolation, Durability.

> **Interview answer:** “A transaction ensures related database operations succeed or fail as a single unit, maintaining consistency when errors occur.”

## What BullsNexa stores and what it does not guarantee

BullsNexa's documented MVP uses local SQLite to preserve run history and related approval information. A decision may still be returned if persistence fails, with `persisted: false` to signal the storage problem.

**Important:** Saving run history does **not** automatically enable an interrupted agent to resume from a checkpoint. Durable recovery needs an explicit checkpoint format, safely replayable steps and recovery logic.

## SQLite versus PostgreSQL

| SQLite for an MVP | PostgreSQL for a larger service |
|---|---|
| Embedded database, minimal setup | Networked database server |
| Good for local/single-service deployments | Useful for concurrent clients and multiple app instances |
| Simple file/volume persistence | Backups, migrations, roles and managed operations |
| More constraints around scale and operational setup | Requires deployment and administration |

SQLite **can** be used in production. Migration is a decision driven by workload and operational needs, not a universal rule.

## State, checkpointing and idempotency

- **State:** The current information about a run: ID, step, results, errors and approvals.
- **Persistence:** Writing relevant state/history to durable storage.
- **Checkpoint:** A recoverable snapshot at a defined point in a workflow.
- **Recovery:** Restarting safely from an appropriate checkpoint after failure.
- **Idempotency:** Preventing duplicate side effects when a request or tool is retried.

**Example:** If an email send operation times out, do not automatically send again without checking whether the message already went out. Use a stable idempotency key, a send record or a provider-supported idempotency mechanism where possible.

## Production checklist

- Define migrations and versioned schemas.
- Add periodic backup and restore drills.
- Apply least-privilege database access and secret management.
- Use transactions for multi-step state updates.
- Index commonly queried columns; review slow queries.
- Document retention, deletion and privacy policies.
- Use a shared store for distributed rate limits or work queues where needed.
- Implement actual checkpoints before claiming durable resume.

## Interview questions and concise answers

??? question "1. When would you choose SQL over NoSQL?"
    “When the data is relational and consistency or transactions matter. I would still compare actual query patterns and operational needs.”

??? question "2. Why SQLite in BullsNexa?"
    “It kept the MVP lightweight and avoided provisioning a separate database server.”

??? question "3. What would you change for production?"
    “I would assess managed PostgreSQL, database migrations, access controls, backups, retention and scaling requirements.”

??? question "4. What is a transaction?"
    “A group of related operations that succeed or roll back together.”

??? question "5. How can an AI workflow recover after a crash?"
    “Persist recoverable checkpoints, distinguish completed from pending steps, and resume without replaying unsafe side effects.”

??? question "6. How do you avoid duplicates during retries?"
    “Use idempotency keys, appropriate constraints and explicit tracking of completed side effects.”

??? question "7. What is an index?"
    “A data structure that speeds up certain queries, at the cost of storage and additional write overhead.”

## Common mistakes and claims to avoid

- “SQLite is not production-ready.” (Too broad.)
- “NoSQL means unstructured data.” (Too simplistic.)
- “A saved database row means my agent can resume.” (False without recovery logic.)
- “Every failed operation can be safely retried.” (Dangerous for side effects.)
- “BullsNexa has production-grade multi-tenant persistence.” (Not implemented.)

## Key takeaway

**Database choice supports data integrity and workflow reliability. Saving history is not the same as implementing safe, durable workflow resumption.**

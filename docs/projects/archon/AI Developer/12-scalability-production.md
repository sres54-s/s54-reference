# 12 — Scalability & Production Design

## Quick Overview

ARCHON is currently an HTTP-bound prototype. Production evolution requires securing the API first, then moving work into bounded durable jobs and making email delivery transactionally idempotent.

## 30-Second Interview Answer

> The current design is suitable for small demonstration batches, not large production campaigns. Parallel provider calls are unbounded, work lives in one request, and sending lacks atomic idempotency. I would first add authentication and ownership, then introduce a durable queue with bounded workers, explicit timeouts and retry classes, workflow checkpoints, a transactional delivery outbox, centralized telemetry, cost budgets, and verified recipients.

## Current vs Proposed Architecture

=== "Current — verified"

    ```mermaid
    flowchart LR
        UI --> HTTP[One long POST]
        HTTP --> PA[Unbounded Promise.all]
        PA --> APIs[External providers]
        HTTP --> DB[(Business records)]
        UI --> PATCH[Approval PATCH]
        PATCH --> SEND[Check then send then update]
    ```

=== "Proposed — not implemented"

    ```mermaid
    flowchart LR
        UI --> API[Authenticated API]
        API --> Q[(Durable queue)]
        Q --> W[Bounded stage workers]
        W --> CP[(Checkpoints + attempts)]
        W --> RL[Rate limit / retry / budgets]
        API --> OUT[(Transactional outbox)]
        OUT --> SW[Idempotent send worker]
        W --> OT[Central telemetry]
        SW --> OT
    ```

## Technical Deep Dive

At 10 leads, concurrent I/O may be acceptable if providers permit it. At 100, bursts, request duration, and cost become major risks. At 1,000, a single request and raw `Promise.all` are inappropriate. A queue should split campaign, lead, and delivery work into retryable units with explicit state.

## Code-Level Example

```text
transaction:
  UPDATE outreach
    SET status = 'sending', version = version + 1
    WHERE id = ? AND status = 'pending' AND version = ?
  INSERT delivery_outbox(idempotency_key, outreach_id, status='pending')
worker:
  send with idempotency_key → store provider_message_id → mark sent
```

This is proposed design, not current code.

## Engineering Decisions

Security precedes scale: faster unauthenticated sending increases harm. Bounded workers provide backpressure and provider-specific concurrency. An outbox separates database commitment from unreliable network delivery. Checkpoints allow resume without repeating completed stages.

## Trade-offs & Limitations

- Queues and workers add deployment and operational complexity.
- Exactly-once processing is unrealistic; design idempotent effects and at-least-once jobs.
- Retries need classification to avoid repeating validation failures.
- Monitoring and cost controls require new infrastructure.
- Recipient verification and compliance are product requirements, not only engineering tasks.

## Interview Questions

??? question "What should be fixed first?"
    **Short:** Authentication/ownership and transactional send idempotency.

    **Detailed:** These protect user data and external recipients before throughput improvements.

??? question "How would you handle 1,000 leads?"
    **Short:** Partition into durable per-lead jobs with bounded concurrency and checkpointed state.

    **Detailed:** Use provider-specific limits, retry budgets, dead-letter handling, cancellation, and campaign aggregation.

??? question "Why use an outbox?"
    **Short:** It atomically records the intent to send with the state transition.

    **Detailed:** A worker can retry delivery by unique key without losing or duplicating the external effect.

## Follow-up Questions

- How would you calculate a campaign cost budget?
- What does backpressure look like in the UI?
- How would horizontal workers acquire leases?

## Claims to Avoid

!!! danger
    Everything in the proposed diagram is future design. Do not imply queues, durable checkpoints, centralized monitoring, or exact idempotency already exist.

## Key Takeaways

- Current architecture is optimized for clarity and demonstration.
- Security and idempotency are more urgent than additional autonomy.
- Durable bounded jobs are the path to scale.


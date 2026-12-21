# 04 — Parallelism & Partial Failures

## Quick Overview

ARCHON uses `async/await` to express dependencies and `Promise.all` to fan out independent per-lead work. Research catches each item’s failure; email drafting does not, producing different batch semantics.

## 30-Second Interview Answer

> ARCHON runs major stages sequentially but researches and drafts multiple leads concurrently. Research wraps every lead in `try/catch`, so `Promise.all` resolves with success or error objects and good leads continue. Email drafting uses raw `Promise.all`; one rejection fails the batch. Promise rejection does not cancel calls already in flight. For scale, I would use bounded concurrency, per-item settled results, provider-aware retries, and durable jobs.

## Technical Deep Dive

JavaScript’s event loop does not make CPU work parallel by itself. Here, concurrency comes from starting multiple network-bound promises before awaiting the aggregate. `Promise.all` resolves in input order when all promises fulfill and rejects on the first observed rejection. Other promises continue unless explicitly cancellable with signals.

Research isolation:

```js
const researches = await Promise.all(
  leads.map(async (lead) => {
    try { return await researchCompany(lead, logContext); }
    catch (err) { return { leadId: lead.id, error: true, message: err.message }; }
  })
);
```

Email all-or-nothing behavior:

```js
return Promise.all(
  leads.map((lead) => writeEmailWithReview(lead, matchingResearch, logContext))
);
```

## Fan-Out / Fan-In Diagram

```mermaid
flowchart TD
    B[Lead batch] --> F{{Concurrent research}}
    F --> A[Lead A succeeds]
    F --> B2[Lead B caught as error]
    F --> C[Lead C succeeds]
    A --> JOIN[Collect all result objects]
    B2 --> JOIN
    C --> JOIN
    JOIN --> FILTER{error?}
    FILTER -->|yes| SKIP[Skip drafting]
    FILTER -->|no| EMAIL[Concurrent email pipelines]
    EMAIL --> FAIL{Any rejection?}
    FAIL -->|yes| POST[Reject email batch / POST]
    FAIL -->|no| DRAFTS[Persist drafts]
```

## Failure Decision Chart

```mermaid
flowchart LR
    E[Operation fails] --> T{Stage}
    T -->|Research item| C[Return error object]
    T -->|Scrape only| FB[Use inference fallback]
    T -->|Email item| R[Reject Promise.all]
    T -->|Persistence batch| L[Log outer error; possible partial writes]
    T -->|Send| S[Return failed result]
```

## Engineering Decisions

Per-lead research isolation maximizes useful output when external sites or model outputs vary. A single email batch failure is simpler but less resilient. Serial batch sending reduces request bursts, although the 200 ms delay is not a full rate limiter.

## Trade-offs & Limitations

- No concurrency cap can cause provider bursts.
- No general timeout, cancellation, or exponential backoff exists.
- `Promise.all` database batches can partially succeed before one rejects.
- A lead count of 100 or 1,000 is unsuitable for the current request model.
- `Promise.allSettled` would preserve results but still needs bounded scheduling.

## Interview Questions

??? question "Does Promise.all cancel other promises after a rejection?"
    **Short:** No. It rejects the aggregate early, but already-started work normally continues.

    **Detailed:** Cancellation requires provider support and an `AbortSignal`; otherwise calls may still consume time and money.

??? question "Why can successful research continue?"
    **Short:** Each mapped function catches its own exception and fulfills with an error object.

    **Detailed:** The aggregate sees fulfilled promises, then the route filters unsuccessful results before drafting.

??? question "How would you scale concurrency safely?"
    **Short:** Use a queue or semaphore with a per-provider concurrency limit, timeouts, retry budgets, and backpressure.

    **Detailed:** Workers should persist item status independently so one failure or process restart does not lose successful work.

## Follow-up Questions

- When is `Promise.allSettled` preferable?
- How would you retry only transient failures?
- Could database writes race or become orphaned?

## Claims to Avoid

!!! danger
    Avoid claiming unlimited scalability, rate-limit compliance, cancellation, or uniform per-item failure isolation.

## Key Takeaways

- Sequential stages can contain concurrent fan-out.
- Research and email batches have intentionally different failure semantics.
- Bounded concurrency is the key next step for larger workloads.


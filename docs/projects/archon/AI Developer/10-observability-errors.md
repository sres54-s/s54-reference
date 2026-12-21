# 10 — Observability & Error Handling

## Quick Overview

ARCHON emits structured JSON events for stages, tools, guardrails, durations, and errors. UUID step IDs correlate start/end pairs; campaign and lead IDs connect nested work. Local JSONL can be rendered as a timeline, but it is not durable distributed tracing.

## 30-Second Interview Answer

> ARCHON wraps important operations with `withStepTrace`, which logs started, completed, or error events using the same UUID and records duration, agent, action, campaign, and lead. Guardrail blocks are first-class events, and a timeline utility reconstructs local execution. This is strong prototype observability, but local JSONL is process-local and often ephemeral in serverless deployment; there is no centralized telemetry, redaction, metrics, or alerting.

## Technical Deep Dive

`withStepTrace` creates a UUID, logs start, runs the function, then logs completion or error and rethrows. `logGuardrailBlocked` records validator, sanitizer, and send-policy decisions. The logger writes stdout and best-effort `.logs/traces.jsonl`.

Error policy varies: Tavily and Firecrawl fall back; research isolates items; email batch failures propagate; many database failures log and continue; sending converts errors to failed results; insights propagate to the top-level 500.

## Request-to-Trace Diagram

```mermaid
sequenceDiagram
    participant Route
    participant Trace as withStepTrace
    participant Work as Agent/API call
    participant Log as stdout + JSONL
    Route->>Trace: context + async function
    Trace->>Log: started(stepTraceId)
    Trace->>Work: execute
    alt succeeds
      Work-->>Trace: result
      Trace->>Log: completed(same ID, duration)
    else fails
      Work-->>Trace: error
      Trace->>Log: error(same ID, type, duration)
      Trace-->>Route: rethrow
    end
```

## Code-Level Example

```js
return withStepTrace(
  { campaignId, agent: AGENT, action: "research_lead", leadId: lead.id },
  async () => { /* scrape and model work */ }
);
```

## Engineering Decisions

One JSON event format is easy to parse and makes nested calls visible. A shared wrapper avoids inconsistent timing code. In production, use OpenTelemetry or a centralized log backend, trace context propagation, PII filters, metrics, and alerts.

## Trade-offs & Limitations

- Serverless files may disappear and differ across instances.
- Trace endpoint reads local data and may not see another instance’s events.
- No automatic secrets/PII redaction was found.
- No provider token/cost metrics exist.
- A 500 response can include internal `error.message`.

## Interview Questions

??? question "Can logs reconstruct every workflow?"
    **Short:** Only when all events remain accessible in the same log source.

    **Detailed:** Local JSONL is useful in development but does not guarantee cross-instance or restart continuity.

??? question "Why log guardrail blocks separately?"
    **Short:** A policy rejection is operationally different from a software failure.

    **Detailed:** Separate events help measure sanitizer, validation, and approval decisions without treating them as crashes.

??? question "What is the best STAR story?"
    **Short:** The bounded experimental tool loop that completed tools but failed deterministic output validation.

    **Detailed:** It demonstrates debugging SDK behavior, bounded execution, fixture testing, and accepting a guardrail rejection as correct behavior. Present the live result as documented, not rerun.

## Follow-up Questions

- Which RED/USE metrics would you add?
- How would trace IDs cross a queue boundary?
- What data must be redacted?

## Claims to Avoid

!!! danger
    Avoid “production distributed tracing,” “complete audit history,” and “centralized monitoring.”

## Key Takeaways

- Structured correlated events are a strong prototype feature.
- Failure policy differs intentionally by stage.
- Durable centralized telemetry is still required.


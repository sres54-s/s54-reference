# 11 — Testing & Evaluations

## Quick Overview

The audited repository declares 81 tests across eight Jest files. They strongly cover deterministic helpers, validation, guardrails, logging, trace formatting, and the experimental tool loop. They do not provide full browser, route, database, concurrency, or live-provider evidence.

## 30-Second Interview Answer

> ARCHON has eight Jest suites with 81 declared tests. The strongest coverage is deterministic: lead filters, structured output validation, prompt-injection sanitization, send approval, structured logging, trace timelines, and a zero-cost fixture for the experimental tool loop. The audit did not rerun the suite because dependencies were absent and the repository was read-only, so I say “81 tests are present,” not “81 passed in this audit.”

## Technical Deep Dive

| Suite | Tests | Focus |
|---|---:|---|
| `agent2ToolUse.test.mjs` | 9 | tools, fixture loop, max steps |
| `guardrailBlocked.test.mjs` | 7 | blocked-event logging |
| `leadFilters.test.mjs` | 21 | query/filter behavior |
| `logger.test.mjs` | 7 | IDs and step correlation |
| `outputValidation.test.mjs` | 10 | lead/research/draft/review schemas |
| `scrapedContentSanitizer.test.mjs` | 10 | injection patterns, truncation |
| `sendApproval.test.mjs` | 11 | send gate and statuses |
| `traceTimeline.test.mjs` | 6 | parse, merge, summarize, render |

## Test-Layer Diagram

```mermaid
flowchart TB
    E2E[Browser / full route E2E\nnot found]
    INT[DB + live provider integration\nnot found]
    COMP[Component/fixture tests\ntool loop, outreach behavior]
    UNIT[Unit tests\nfilters, schemas, sanitizer, logger]
    E2E --> INT --> COMP --> UNIT
```

## Code-Level Example

```js
it("blocks flagged email with reviewStatus pending", () => {
  expect(() => assertSendAllowed({
    needsHumanReview: true,
    reviewStatus: "pending"
  })).toThrow(SendBlockedError);
});
```

## Engineering Decisions

Extracting deterministic helpers makes the highest-risk policies inexpensive to test without paid APIs. The injectable fixture language model is a strong pattern for tool-loop tests. The next test investment should target route/database integration and concurrent send behavior.

## Trade-offs & Limitations

- No full campaign POST test was found.
- No browser/E2E, real database, or migration test was found.
- No concurrent approval/idempotency race test exists.
- No CSV formula-injection or auth test exists.
- No verified model quality, accuracy, latency, cost, or delivery metrics exist.

## Interview Questions

??? question "Which tests are most valuable?"
    **Short:** Guardrail and contract tests because they verify deterministic safety boundaries.

    **Detailed:** They catch unsafe changes without relying on stochastic model responses or paid providers.

??? question "Why use a fixture language model?"
    **Short:** It makes tool-loop behavior repeatable, fast, and free.

    **Detailed:** The test controls model steps and tool calls, including max-step exhaustion.

??? question "What should be tested next?"
    **Short:** API+DB integration and concurrent approval idempotency.

    **Detailed:** Then add provider-contract mocks, E2E approval flow, recovery, and security tests.

## Follow-up Questions

- How would you evaluate email quality statistically?
- When should a test use a mock versus a sandbox provider?
- How would you prevent flaky LLM evaluations?

## Claims to Avoid

!!! danger
    Do not state that the audit observed 81 passing tests, that production providers were tested, or that model accuracy is measured.

## Key Takeaways

- Test inventory is verified; current pass status is only documented.
- Deterministic safety logic has meaningful coverage.
- Integration and concurrency evidence remain missing.


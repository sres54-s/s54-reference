# 05 — Data Contracts & Structured LLM Output

## Quick Overview

ARCHON uses AI SDK `generateObject` for structured model responses and then applies stricter Zod-based business validation. The route transfers validated JavaScript objects between stages; there are no TypeScript interfaces.

## 30-Second Interview Answer

> ARCHON constrains Claude twice: AI SDK schemas shape the response, and deterministic Zod validators enforce business rules such as valid email format, known company-size bands, technology counts, subject length, and email word count. That improves predictable handoffs, but schema validity is not factual verification—an inferred contact can be perfectly valid JSON and still be wrong.

## Technical Deep Dive

| Contract | Selected rules | Consumer |
|---|---|---|
| Lead batch | at least one lead; valid email; URL/domain; known size; 2–5 technologies | persistence + Researcher |
| Research | bounded non-empty fields; 3–5 technologies | Email Writer |
| Email draft | subject ≤60 characters; body 50–150 words | reviewer + Outreach |
| Email review | boolean `passed`; failed criteria and feedback required on failure | bounded rewrite logic |

Malformed model output throws `OutputValidationError`, logs a `guardrail_blocked` event, and follows the calling stage’s error policy. A research validation error becomes a per-lead error; an email validation error can reject the whole draft batch.

## Validated Handoff Diagram

```mermaid
flowchart LR
    M1[Claude lead object] --> Z1{Lead Zod guard}
    Z1 -->|valid| L[Lead record]
    Z1 -->|invalid| X1[Block/error]
    L --> M2[Claude research object]
    M2 --> Z2{Research guard}
    Z2 -->|valid| R[Research record]
    Z2 -->|invalid| X2[Per-lead error]
    R --> M3[Claude draft]
    M3 --> Z3{Draft guard}
    Z3 -->|valid| D[Draft]
    Z3 -->|invalid| X3[Batch rejection]
```

## Code-Level Example

```js
const emailDraftOutputSchema = z.object({
  subject: nonEmptyString.max(60),
  body: nonEmptyString,
}).superRefine((value, ctx) => {
  const words = countWords(value.body);
  if (words < 50 || words > 150) ctx.addIssue({ path: ["body"], message: "outside 50–150" });
});
```

## Engineering Decisions

Structured outputs reduce parsing ambiguity and turn model failures into explicit application errors. Custom validators express domain rules more precisely than a loose JSON schema. A stronger design could centralize request, stage, database, and response schemas with inferred TypeScript types.

## Trade-offs & Limitations

- The project is JavaScript, so compile-time contract checking is absent.
- Valid shape does not prove source attribution or truth.
- POST input is only minimally validated.
- `toLeadRecord` drops contact title and discovered tech stack before downstream stages.
- Error objects do not share a single discriminated result schema.

## Interview Questions

??? question "Why validate after generateObject?"
    **Short:** The second validator enforces application-specific constraints and creates deterministic guardrail behavior.

    **Detailed:** Structured generation improves shape; post-validation enforces lengths, formats, enumerations, and cross-field rules.

??? question "Does Zod prevent hallucination?"
    **Short:** No. It validates representation, not factual truth.

    **Detailed:** Truth requires provenance, cross-checking, confidence, or a verification provider.

??? question "How is research handed to Email Writer?"
    **Short:** The route matches records by `leadId` and passes the research object to the draft prompt.

    **Detailed:** There is no message bus; the orchestrator owns the in-memory handoff and later persistence.

## Follow-up Questions

- How would you version contracts?
- What fields need source citations?
- Would TypeScript improve runtime safety?

## Claims to Avoid

!!! danger
    Do not claim TypeScript interfaces, factual verification, or complete API validation.

## Key Takeaways

- Structured generation and deterministic validation solve different problems.
- Failure handling depends on the stage around the validator.
- Provenance is the missing data-quality layer.


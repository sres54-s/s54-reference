# 14 — Interview Questions & Claims to Avoid

## Quick Overview

This chapter turns verified ARCHON behavior into spoken interview answers. Use the short answer first, then deepen it only when prompted.

## 60–90-Second Project Introduction

> ARCHON is an AI-assisted B2B outreach prototype built with Next.js 16 and JavaScript. It uses a custom five-stage pipeline: Lead Finder combines Tavily and Claude, Researcher combines optional Firecrawl content with structured Claude output, Email Writer drafts and reviews content with one bounded rewrite, Outreach is a deterministic approval-and-Resend service, and Reporter combines deterministic counts with Claude insights. The campaign route explicitly orchestrates these stages. It runs stages sequentially but fans out research and drafting across leads. Research isolates per-lead failures, while email generation currently has an all-or-nothing batch failure mode. Drafts are stored as pending and sending occurs only through a later approval action. I present it as a strong prototype for structured AI workflows and safety boundaries, while being clear that authentication, durable jobs, transactional idempotency, and production observability remain future work.

## Five-Minute Technical Walkthrough

1. **Request:** Dashboard posts a query, count, and optional company/role/technology filters.
2. **Discovery:** Tavily search results are transformed into structured leads by Claude; deterministic filters run afterward. Search failure falls back to synthetic Claude leads.
3. **Research:** Each lead is processed concurrently. Firecrawl content is sanitized as untrusted text before structured Claude analysis. Per-item exceptions become error objects.
4. **Drafting:** Successful research feeds parallel draft pipelines. Claude writes, reviews, and performs at most one rewrite. A second failed review marks the draft for human attention.
5. **Persistence/report:** Prisma/Turso stores business records. Reporter counts draft statuses and generates a short narrative. The initial report is pre-send.
6. **Approval/send:** A later PATCH action loads the draft and calls a deterministic approval guard and controlled Resend adapter. The current check is not transactionally idempotent.
7. **Reliability:** Structured trace IDs and guardrail events aid debugging. The next production steps are auth, queues, bounded concurrency, an outbox, checkpoints, and centralized telemetry.

```mermaid
flowchart LR
    P[Problem] --> A[Architecture]
    A --> F[One verified flow]
    F --> S[Safety boundary]
    S --> T[Trade-off]
    T --> N[Next improvement]
```

## 30-Second Interview Answer

> ARCHON’s key lesson is not the number of named agents; it is how a full-stack application combines structured LLM stages, deterministic services, parallel per-lead work, validation, persistence, observability, and human approval. I can trace every claim to code and clearly separate implemented behavior from proposed production improvements.

## 20 Technical Questions

??? question "1. Is ARCHON a five-agent autonomous system?"
    **Spoken answer:** It has five named stages, but they are a mixture. Lead Finder, Researcher, and Email Writer use Claude; Outreach is deterministic; Reporter is hybrid. The route, not autonomous negotiation, controls the workflow.

    **Detailed answer:** The production path is a fixed sequence of imported functions. Only an alternative Researcher implements a bounded model/tool loop, and it is not imported by POST.

    **Verified example:** `app/api/campaign/route.js :: POST` calls `findLeads`, `researchAllLeads`, and `writeAllEmails` explicitly.

    **Likely follow-ups:** What qualifies as an agent? When would dynamic planning help?

    **Claims to avoid:** “Five autonomous agents collaborate and select each other.”

??? question "2. How is the workflow orchestrated?"
    **Spoken answer:** A Next.js API route is the custom orchestrator. `await` expresses stage dependencies and `Promise.all` handles independent items within stages.

    **Detailed answer:** There is no graph framework, queue, or scheduler. The route also coordinates persistence, filtering, reporting, and later approval actions.

    **Verified example:** `route.js :: POST/PATCH`.

    **Likely follow-ups:** Why not LangGraph? Can it resume?

    **Claims to avoid:** “It uses a durable agent framework.”

??? question "3. Where does concurrency appear?"
    **Spoken answer:** Multiple leads are researched and drafted concurrently, and several database batches use `Promise.all`; major stages remain sequential.

    **Detailed answer:** Concurrency is network-I/O fan-out, not CPU parallelism. Bulk sending is serial with a short delay.

    **Verified example:** `researchAllLeads` maps every lead into one aggregate promise.

    **Likely follow-ups:** How would you cap concurrency? What about rate limits?

    **Claims to avoid:** “Everything runs in parallel” or “rate limits are solved.”

??? question "4. How are research failures isolated?"
    **Spoken answer:** Every lead’s research call has its own `try/catch`, so it fulfills with either research or an error object; successful leads continue.

    **Detailed answer:** The route filters `!r.error` and only those leads enter drafting. This is skip-on-item-failure, not retry or recovery.

    **Verified example:** `agent2_researcher.js :: researchAllLeads`.

    **Likely follow-ups:** Why not `allSettled`? Where are errors persisted?

    **Claims to avoid:** “All failed research is retried.”

??? question "5. Why can one email failure stop the batch?"
    **Spoken answer:** Email Writer uses raw `Promise.all` without a per-item catch, so one rejected draft/review pipeline rejects the aggregate.

    **Detailed answer:** Other calls are not automatically cancelled and may still consume time/cost. Per-item settled results would preserve successful drafts.

    **Verified example:** `agent3_email_writer.js :: writeAllEmails`.

    **Likely follow-ups:** Does `Promise.all` cancel work? How would you redesign it?

    **Claims to avoid:** “Every stage has partial-failure isolation.”

??? question "6. How are LLM outputs constrained?"
    **Spoken answer:** AI SDK structured generation shapes responses, then deterministic Zod validators enforce business constraints.

    **Detailed answer:** Lead, research, draft, and review objects have formats, bounds, counts, and conditional rules. Validation failures are logged as guardrail events.

    **Verified example:** draft subject ≤60 characters and body 50–150 words.

    **Likely follow-ups:** Does schema validation prove truth? How do you test contracts?

    **Claims to avoid:** “Zod eliminates hallucinations.”

??? question "7. Is lead data factually verified?"
    **Spoken answer:** Not fully. The prompt allows inferred emails, contacts, size, and technology, so valid-looking fields may still be wrong.

    **Detailed answer:** Search constrains company selection, but format validation cannot establish provenance. Synthetic fallback makes this boundary even clearer.

    **Verified example:** Lead Finder asks Claude to infer likely contact details.

    **Likely follow-ups:** How would you add provenance and confidence?

    **Claims to avoid:** “Every lead and email address is verified.”

??? question "8. Does the production Researcher use model tool calling?"
    **Spoken answer:** No. Application code calls Firecrawl first, then Claude. Tool calling exists only in a separate bounded experiment.

    **Detailed answer:** The experiment exposes two tools and a four-step limit, but the campaign route imports the deterministic Researcher.

    **Verified example:** `agent2_researcher_toolUse.js` is not imported by `route.js`.

    **Likely follow-ups:** Why prefer fixed tool order? How do you secure tool loops?

    **Claims to avoid:** “Claude autonomously invokes Firecrawl in production.”

??? question "9. How is prompt injection mitigated?"
    **Spoken answer:** Scraped content is labeled untrusted, wrapped in delimiters, filtered for known attack lines, truncated, and followed by structured validation.

    **Detailed answer:** Production’s predetermined tool order reduces direct tool risk, but semantic injection can still influence research and email text.

    **Verified example:** `scrapedContentSanitizer.js :: sanitizeScrapedContent`.

    **Likely follow-ups:** Can regex cover every attack? What is least privilege?

    **Claims to avoid:** “Prompt injection is completely prevented.”

??? question "10. How does email review work?"
    **Spoken answer:** Claude drafts, a second call reviews grounding/tone/format, and one failed review triggers one rewrite and re-review.

    **Detailed answer:** A second failure returns the draft with `needsHumanReview`, bounding cost and avoiding endless loops.

    **Verified example:** `agent3_email_writer.js :: writeEmailWithReview`.

    **Likely follow-ups:** Is the reviewer independent? How would you evaluate quality?

    **Claims to avoid:** “Every email is guaranteed factual and high quality.”

??? question "11. Does campaign creation send emails?"
    **Spoken answer:** No. POST creates pending drafts and a pre-send report; sending happens through a later PATCH approval action.

    **Detailed answer:** The route constructs every initial report item with `status: unsent`, so sent count begins at zero.

    **Verified example:** `route.js :: draftResults`.

    **Likely follow-ups:** Why separate these requests? How is UI state refreshed?

    **Claims to avoid:** “The five-stage POST automatically sends outreach.”

??? question "12. What does the send guard guarantee?"
    **Spoken answer:** It blocks a draft flagged for human review unless explicit approval is supplied; it does not authenticate the approver.

    **Detailed answer:** Unflagged drafts pass the guard when called, so route boundaries also matter. Authorization and approval are distinct concepts.

    **Verified example:** `sendApproval.js :: assertSendAllowed`.

    **Likely follow-ups:** Could another route call the adapter? Should all emails require approval?

    **Claims to avoid:** “Every send is authenticated and authorized.”

??? question "13. Is sending idempotent?"
    **Spoken answer:** Only for ordinary sequential repeats. Concurrent approvals can both read unsent before either writes sent.

    **Detailed answer:** The system needs an atomic transition, unique idempotency key, delivery outbox, and provider message ID.

    **Verified example:** PATCH performs read → send → update as separate operations.

    **Likely follow-ups:** How does an outbox help? Is exactly-once delivery possible?

    **Claims to avoid:** “Duplicate sending is impossible.”

??? question "14. What is the current Resend behavior?"
    **Spoken answer:** Missing configuration simulates success; configured delivery is redirected to a controlled internal test inbox rather than the inferred lead.

    **Detailed answer:** This is a useful development safeguard, but “sent” does not prove production delivery to a lead.

    **Verified example:** `agent4_outreach.js :: sendEmail`; the private address is intentionally omitted.

    **Likely follow-ups:** How would you configure environment allowlists?

    **Claims to avoid:** Exposing the address or claiming verified real-recipient delivery.

??? question "15. Is the database a workflow engine?"
    **Spoken answer:** No. It stores business records and latest statuses, not durable execution checkpoints, attempts, or leases.

    **Detailed answer:** A crash may leave partial state, and there is no worker that resumes from the last completed stage.

    **Verified example:** Prisma has Campaign, Lead, Research, and Outreach but no WorkflowRun/StageAttempt.

    **Likely follow-ups:** What tables would you add? How would replay work?

    **Claims to avoid:** “Turso automatically makes the workflow resumable.”

??? question "16. How are database failures handled?"
    **Spoken answer:** Many writes are best effort: errors are logged and processing may continue, sometimes with mock IDs.

    **Detailed answer:** Concurrent write batches are not transactional, so earlier items may persist before one rejection is caught.

    **Verified example:** lead persistence catches the aggregate and assigns mock IDs to the in-memory list.

    **Likely follow-ups:** Could partial records remain? How would you compensate?

    **Claims to avoid:** “Campaign writes are atomic.”

??? question "17. What observability exists?"
    **Spoken answer:** JSON logs correlate campaign, step, agent, action, lead, status, error, and duration; a local timeline tool merges events.

    **Detailed answer:** Step UUIDs connect start/end, and guardrail blocks are explicit. Local JSONL is not centralized or durable in serverless environments.

    **Verified example:** `logger.js :: withStepTrace`.

    **Likely follow-ups:** How would OpenTelemetry cross worker boundaries?

    **Claims to avoid:** “Production distributed tracing and alerting are implemented.”

??? question "18. What does the test evidence prove?"
    **Spoken answer:** Source contains eight Jest files and 81 declared tests, mainly for deterministic helpers and safety rules. The audit did not execute them.

    **Detailed answer:** Coverage does not include full route E2E, real DB, concurrent send races, browser tests, or live providers.

    **Verified example:** 21 lead-filter and 11 send-approval cases are declared.

    **Likely follow-ups:** What would you test next? How do you avoid paid calls?

    **Claims to avoid:** “81 tests passed during the audit.”

??? question "19. What is ARCHON’s strongest engineering trade-off?"
    **Spoken answer:** It favors explicit, inspectable business stages over dynamic planning.

    **Detailed answer:** This improves explainability, validation, and safety for a known flow, but reduces flexibility and durable recovery.

    **Verified example:** The campaign route hard-codes stage order.

    **Likely follow-ups:** When would a single agent be better? When would a planner be better?

    **Claims to avoid:** “More stages automatically means more intelligence.”

??? question "20. What would you change first for production?"
    **Spoken answer:** Add authentication and ownership, then make send effects transactionally idempotent; afterward move work to bounded durable workers.

    **Detailed answer:** Security protects users/recipients, an outbox protects side effects, and queues/checkpoints address scale and recovery. Then add provider retries, centralized telemetry, cost budgets, and recipient verification.

    **Verified example:** This is a proposed evolution from current read-check-send-update logic.

    **Likely follow-ups:** Which queue? Which retry policy? How do you migrate?

    **Claims to avoid:** Presenting proposed architecture as implemented.

## Engineering Decisions

The best interview narrative follows **problem → verified design → one code path → one failure mode → trade-off → next improvement**. It demonstrates judgment without inflating autonomy or production readiness.

## Trade-offs & Limitations

- Short answers simplify nuance; be ready to name exact file/function evidence.
- Confirm personal contribution separately from repository behavior.
- Do not quote metrics that the system does not collect.
- Treat engineering-log live runs as documented, not independently verified.

## Follow-up Question Bank

- How would you introduce cancellation and backpressure?
- What is the difference between authorization and human approval?
- Which failures are safe to retry?
- How would you measure factual grounding?
- How would you migrate current records into a durable workflow schema?
- How do BullsNexa and PILOT AI change the architecture choice?

## Claims to Avoid

!!! danger "Never overclaim"
    - Five autonomous agents or dynamic planning
    - Production-integrated Researcher tool calling
    - Verified factual leads or recipients
    - Automatic campaign sending from POST
    - Authenticated approval or impossible duplicate sends
    - Durable workflow recovery
    - Production distributed tracing
    - Observed 81/81 pass result in this audit
    - Live provider reliability, open/reply rates, accuracy, latency, or cost metrics

## Key Takeaways

- Lead with the accurate architecture, not the marketing label.
- Explain one real data path and one real failure path.
- Separate verified implementation, documented evidence, and proposed design.
- End with the production improvement that reduces the most risk.


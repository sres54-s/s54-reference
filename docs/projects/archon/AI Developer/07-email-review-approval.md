# 07 — Email Review, HITL & Send Safety

## Quick Overview

Email Writer drafts and reviews content with Claude, permits one corrective rewrite, and flags unresolved quality problems. The route stores drafts as pending. Later approval invokes a deterministic backend guard and the Resend adapter.

## 30-Second Interview Answer

> ARCHON separates AI content generation from an external side effect. Claude writes a draft, another structured call reviews grounding, tone, and format, and one failed review triggers one rewrite. Drafts remain pending until a PATCH approval action. A backend guard blocks flagged drafts without explicit approval. However, approval is not tied to an authenticated identity, and the read-check-send-update sequence is not transactionally idempotent.

## Technical Deep Dive

`writeEmailWithReview` performs draft → review → optional rewrite → re-review. If the second review fails, it returns `needsHumanReview: true`. `Outreach` stores subject, body, review state, send state, review flag, regeneration count, and schedule.

The adapter currently uses controlled internal delivery rather than sending to the inferred lead. The address must remain private. Missing/placeholder Resend configuration simulates a successful send.

## State Diagram

```mermaid
stateDiagram-v2
    [*] --> Pending: draft persisted
    Pending --> Pending: edit or deterministic UI regenerate
    Pending --> Skipped: user skips
    Pending --> Approved: approval action
    Approved --> Blocked: flagged without explicit approval
    Approved --> Sent: adapter success/simulation
    Approved --> Failed: adapter error
    Sent --> Sent: ordinary repeated request check
```

## Code-Level Example

```js
if (email.needsHumanReview === true) {
  const approved = email.humanApproved === true || email.reviewStatus === "approved";
  if (!approved) throw new SendBlockedError(...);
}
```

This is a useful guard, but unflagged email is allowed whenever code reaches the adapter.

## Engineering Decisions

Bounded review limits cost and avoids endless self-correction. Backend enforcement is stronger than a UI-only button. Controlled delivery protects real recipients during development.

Production sending should use an atomic state transition and outbox. An authenticated approver, unique idempotency key, provider message ID, and immutable audit event should be stored before delivery.

## Trade-offs & Limitations

- PATCH trusts the action body and has no authenticated approver.
- Two concurrent approvals can both observe unsent and send twice.
- Batch approval has the same race risk.
- Failed sends may receive a non-null `sentAt`, which is semantically confusing.
- UI “regenerate” randomly selects a fixed subject and appends a fixed postscript; it is not an LLM rewrite.
- Controlled internal delivery makes “sent” a test outcome, not confirmed lead delivery.

## Interview Questions

??? question "Can ARCHON send without the initial POST approval?"
    **Short:** POST does not send; a later PATCH action invokes sending.

    **Detailed:** The safety boundary is route flow plus a special guard for flagged drafts, but it lacks authenticated authorization.

??? question "Is sending idempotent?"
    **Short:** Only partially. A sequential repeat sees `sent`, but concurrent requests can race.

    **Detailed:** Check and send are separate operations without a lock, idempotency token, or transactional outbox.

??? question "Why use a model reviewer?"
    **Short:** It checks semantic criteria that fixed length rules cannot cover.

    **Detailed:** Deterministic validation still enforces shape; the model reviewer evaluates grounding and tone, then a human handles unresolved cases.

## Follow-up Questions

- How would you build exactly-once-effect semantics?
- Should unflagged drafts also require approval?
- What belongs in the approval audit trail?

## Claims to Avoid

!!! danger
    Never claim authenticated approval, impossible duplicate sends, production lead delivery, or AI-powered UI regeneration.

## Key Takeaways

- HITL is a workflow boundary, not proof of authorization.
- Deterministic guards complement model review.
- Transactional idempotency is the highest-priority send improvement.


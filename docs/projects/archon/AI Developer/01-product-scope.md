# 01 — Product & Verified Scope

## Quick Overview

ARCHON is a full-stack prototype for preparing B2B outreach. A user enters a target query and optional filters; the backend discovers or generates candidate leads, researches companies, drafts and reviews emails, and returns a pre-send report. Sending is a separate approval action.

!!! success "Verified fact"
    `POST /api/campaign` creates **pending drafts**. It does not send campaign emails. Sending occurs later through `PATCH /api/campaign` after a UI approval action.

## 30-Second Interview Answer

> ARCHON is an AI-assisted sales-outreach workflow built with Next.js, JavaScript, Claude, Tavily, Firecrawl, Prisma/Turso, and Resend. Its MVP turns a campaign query into filtered leads, research briefs, reviewed email drafts, and a report. It deliberately separates generation from sending: drafts are stored as pending, and a later human action invokes the send adapter. I describe it as a multi-stage prototype rather than a fully autonomous production platform.

## Technical Deep Dive

The dashboard sends `{query, count, companySize, targetRole, techStack}` to the campaign route. The route creates a campaign record, executes the lead/research/draft/report stages, persists intermediate records where possible, and returns results. The dashboard then allows research review, email editing, deterministic “regeneration,” skipping, individual approval, or batch approval.

The MVP boundary matters:

| Capability | Actual behavior | Evidence |
|---|---|---|
| Lead discovery | Tavily results are transformed by Claude; missing/failing search falls back to synthetic Claude leads | Verified in source |
| Research | Optional Firecrawl scrape, sanitization, then Claude structured output | Verified in source |
| Drafting | Claude draft + Claude review + at most one rewrite | Verified in source |
| Sending | Separate PATCH action; missing Resend key simulates success | Verified in source |
| Real delivery | Adapter directs configured sends to a controlled internal test inbox | Verified in source |
| Open/reply tracking | Not implemented; values remain unavailable | Verified in source |
| Production reliability | Not independently verified | Not verified |

## User Journey Visualization

```mermaid
flowchart TD
    U[User enters target] --> Q[Campaign POST]
    Q --> L[Candidate leads]
    L --> R[Research briefs]
    R --> E[Reviewed drafts]
    E --> REP[Pre-send report]
    REP --> H{Human decision}
    H -->|Edit| E
    H -->|Skip| X[Remain unsent]
    H -->|Approve| S[Controlled send adapter]
```

## Code-Level Example

```js
// app/api/campaign/route.js :: POST
const researches = await researchAllLeads(leads, logContext);
const successfulResearches = researches.filter((r) => !r.error);
const emails = await writeAllEmails(leadsWithResearch, successfulResearches, logContext);

const draftResults = emails.map((email) => ({
  leadId: email.leadId,
  status: "unsent",
  sentAt: null,
}));
```

This proves the initial report is based on unsent drafts.

## Engineering Decisions

The product uses an explicit workflow because prospecting, research, writing, approval, and sending have different contracts and risks. A fixed order is easy to inspect and demo. Separating approval from generation creates a meaningful safety boundary.

An alternative would be one general agent with tools. That may reduce orchestration code, but it would make stage order, validation, and send authorization harder to reason about.

## Trade-offs & Limitations

- Generated contacts can look valid without being factually verified.
- Campaign completion means draft-pipeline completion, not delivery.
- Database failures are sometimes logged while processing continues.
- The UI labels can make the system appear more automated than the backend behavior.
- No authentication or tenant ownership was found.

## Interview Questions

??? question "What business problem does ARCHON solve?"
    **Short:** It reduces manual work in lead discovery, research, and personalized draft preparation while retaining a human send decision.

    **Detailed:** The workflow combines search, scraped context, structured LLM outputs, and persistent drafts. Its value is orchestration and review, not verified autonomous selling.

??? question "What is the MVP boundary?"
    **Short:** It prepares and reviews drafts; production-grade recipient verification, auth, durable execution, and engagement tracking are outside the current MVP.

    **Detailed:** The code contains real provider adapters, but the inspected email behavior is deliberately controlled and operational reliability was not audited live.

??? question "Why is the report generated before sending?"
    **Short:** The POST request prepares a review package. Approval and sending are later actions, so the report initially reflects pending drafts.

    **Detailed:** This keeps generation separate from an irreversible external action, though campaign metrics must later be refreshed from stored send state.

## Follow-up Questions

- How would you verify recipient identity and consent?
- Which metrics would define product success?
- How would you distinguish synthetic and verified leads in the schema?

## Claims to Avoid

!!! danger
    Do not claim that ARCHON automatically sends a complete campaign, verifies every lead, tracks open/reply rates, or is production-ready.

## Key Takeaways

- ARCHON is a multi-stage outreach preparation prototype.
- POST produces pending drafts; PATCH performs approval/send actions.
- The strongest product decision is the separation of generation and external action.


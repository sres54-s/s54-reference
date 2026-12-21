# 01 · Business Problem & Product Thinking

> **Learning goal:** explain the business problem before choosing a model, framework, or database.
>
> **Project evidence:** BullsNexa is an independent technical-assignment prototype using synthetic data and policies. It is not a deployed advertising product.

## 1.1 Problem statement and business context

A marketing team receives campaign briefs from clients or internal stakeholders. A brief describes a proposed campaign: its objective, audience, dates, budget, channels, country, and success metric. Briefs may arrive as free text and may omit important details. Reviewing them manually is slow, inconsistent, and vulnerable to mistakes. A missing objective, negative budget, impossible date range, or privacy-sensitive campaign may be discovered only after work has begun.

BullsNexa is a **pre-launch decision-support workflow**: it extracts a draft from free text, asks a person to review the fields, checks completeness and demonstration policies, and returns a readiness decision, explanation, and a handoff plan when appropriate. It does **not** publish ads or spend money.

**30-second interview answer:**

> “BullsNexa addresses a common marketing operations problem: incomplete or inconsistent campaign briefs create delays and avoidable launch risks. I built a prototype that turns a brief into a structured, validated readiness assessment. It highlights missing information, applies deterministic policy rules, and produces a handoff plan when the campaign is eligible. The project is a synthetic-data demonstration, not a production advertising system.”

## 1.2 Users, stakeholders, and pain points

| Stakeholder | Need | Potential failure | Design response |
|---|---|---|---|
| Campaign requester | Submit an idea quickly | Vague natural language | Optional free-text extraction |
| Marketing operations | Standardized brief | Missing key fields | Field validation and clarification |
| Channel specialist | Actionable handoff | Unrealistic plan or missing channel | Deterministic plan and advisory quality notes |
| Reviewer | Explainable high-risk decision | Unapproved exception | Human approval and decision history |
| Engineering team | Debuggable workflow | Opaque LLM decisions | Typed state, trace, bounded tool calls |

The system intentionally separates **requester convenience** from **decision authority**. A friendly UI does not imply that the model may override business rules.

## 1.3 Requirements and success criteria

**Functional requirements** describe what the product does: accept a brief, validate data, query demonstration policies, compute readiness, request missing information, create a plan when permitted, record a run, and allow approval where required.

**Non-functional requirements** describe qualities: predictable decisions, bounded cost, safe errors, clear logs, limited data exposure, testability, and usable response time.

A good success criterion is observable: “a negative budget must produce `BLOCKED` and no launch plan.” A weak criterion is vague: “the AI should be smart.”

### Different kinds of success

- **Business:** fewer incomplete briefs reach the launch team (not yet measured with real users).
- **Functional:** input validation and policy decisions match predefined expected results.
- **Engineering:** unit, integration, E2E, and scripted evaluations cover failure and security paths.
- **Operational:** response times, errors, and persistence outcomes can be inspected.

**Do not claim:** that the product has reduced real campaign costs or increased conversion rates. No real-client production trial has been established.

## 1.4 Product scope, MVP, and non-goals

An MVP tests the core value with the smallest credible workflow. For this assignment, a single tool-using agent, a small HTTP API, an HTML UI, synthetic policies, and a deterministic rules engine were sufficient.

| In scope | Out of scope |
|---|---|
| Brief extraction and review | Actual campaign publishing |
| One bounded agent with four tools | Multi-agent orchestration |
| Readiness and advisory plan quality | Real advertising-performance optimization |
| Synthetic policy search | Real legal/compliance advice |
| Run history and demo approval | Enterprise identity and tenant isolation |
| Offline repeatable tests | Proving outcomes with real clients |

This avoids **scope creep**: adding attractive but unrelated features that threaten delivery of the core use case.

## 1.5 User journey and AI value

```mermaid
flowchart TD
    A[Campaign idea or structured brief] --> B[Optional AI extraction]
    B --> C[Human reviews and edits fields]
    C --> D[Start run]
    D --> E[Agent proposes actions]
    E --> F[Backend runs authorized tools]
    F --> G{Readiness decision}
    G -->|READY| H[Handoff plan]
    G -->|NEEDS_REVIEW| I[Human approval decision]
    G -->|BLOCKED| J[Explain blockers; no plan]
    F -->|Missing required fields| K[Ask for clarification]
```

Why use AI? Free text is variable: users may express the same campaign in many ways. Claude helps interpret text and choose an appropriate next action. Why use deterministic logic? Budget checks, policy rules, final statuses, and financial calculations should not vary with the wording of an LLM response.

## 1.6 Product-thinking review

**Question:** What would you ask a business stakeholder before building this?

**Answer:** “What exact process is manual today? Which decisions are rule-based? What data is available? Which outcomes require human approval? What error is unacceptable? How would we measure success?”

**Trade-off:** a human review step adds friction but lowers the chance that a wrongly extracted brief enters evaluation.

**Exercise:** Write two acceptance criteria for incomplete briefs and a high-budget campaign. Label each requirement as functional or non-functional.

**Claims to avoid:** production adoption, real policy compliance, automated campaign publishing, independently validated business ROI.

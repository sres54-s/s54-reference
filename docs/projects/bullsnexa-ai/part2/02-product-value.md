# 02 · Product Value

> **Core question:** Why is BullsNexa useful, and how would you measure its value?

## 30-second interview answer

> “The value of BullsNexa is consistency and visibility. Instead of manually interpreting every free-text campaign request, a user can get a structured draft, review it, and see a clear readiness decision with reasons. The system can request missing fields, flag policy conflicts, and prepare a launch handoff only when allowed. These are prototype capabilities; before claiming business impact, I would validate them with actual users and measure review time, error detection, and handoff quality.”

## Value, separated from technical features

| Feature | Possible user value | What would prove it |
|---|---|---|
| AI-assisted extraction | Less manual retyping | Median minutes saved per brief |
| Human correction step | Fewer extraction mistakes passed downstream | Correction rate, missed-error rate |
| Deterministic readiness rules | Consistency across similar briefs | Rule-test success and reviewer agreement |
| Policy excerpt search | Earlier detection of review requirements | Recall of policy-relevant cases |
| `ASK_USER` for missing information | Clearer briefs before handoff | Clarification rate and eventual completion |
| Launch plan draft | More structured transfer to campaign teams | Acceptance/edit rate of handoff document |
| Run history and explanation | Easier investigation | Time to explain a decision |

These are **measurement candidates**. The prototype has no measured business adoption or customer ROI.

## The value proposition in plain language

A marketing team often has a “garbage in, garbage out” problem. When the input brief lacks an objective or a valid budget, generating a polished plan does not make the campaign launch-ready. BullsNexa pushes the decision boundary earlier: correct the brief, inspect the reason, then generate the plan when eligible.

The product is not promising creative strategy optimization, legal certification, or forecasted advertising performance. It aims to improve **readiness, traceability, and safe handoff**.

## Jobs to be done

**Requester:** “Help me express my campaign idea in the required format and point out missing facts.”

**Campaign operator:** “Tell me which briefs are eligible to work on and what needs clarification.”

**Reviewer:** “Show the reasons and evidence so I can approve or reject a flagged situation.”

**Engineer:** “Show me the selected actions and tool results so I can reproduce a failure.”

## A proposed pilot evaluation

If real deployment were considered, run an anonymized **shadow pilot**: marketing reviewers continue normal decisions while BullsNexa also evaluates each brief without publishing or spending. Compare:

1. **Completeness:** percentage of missing required fields identified.
2. **Safety:** percentage of known invalid or policy-sensitive briefs blocked or escalated.
3. **Reviewer time:** manual versus assisted review time, including correction overhead.
4. **Agreement:** consistency with an approved human-reviewed reference.
5. **Handoff usefulness:** whether the draft plan was actually usable.
6. **False positives:** valid briefs incorrectly blocked or escalated.

No numbers above are current project results; this is an **illustrative measurement plan**.

## Why human review creates value rather than “slowing down AI”

Extraction from ambiguous text can be wrong. If a user writes “five grand” or makes a date mistake, a confident-looking AI form can propagate the error. Human confirmation is deliberately located **between extraction and evaluation**. This trades a little friction for better control at the riskiest input boundary.

## Trade-off: broad capabilities versus trustworthy core

A single workflow that reliably distinguishes `READY`, `NEEDS_REVIEW`, and `BLOCKED` is more useful than an impressive demo that invents business certainty. The project intentionally does **not** advertise optimized budgets or fully automated publishing.

## Interview follow-ups

??? question "Why not just use a form?"
    A form is excellent for structured capture and validation. BullsNexa adds convenience for briefs that begin as free text, while retaining an editable form as a verification step. If users already complete good forms, AI extraction might not be valuable.

??? question "How would you prove ROI?"
    Start with baseline time and error data from the real process. Measure assisted-review time, escalation accuracy, correction effort, implementation/LLM cost, and downstream rework. I would **not** claim ROI from a synthetic demonstration.

??? question "Can your quality score predict actual campaign performance?"
    No. The readiness score checks documented completeness and synthetic rules. Plan-quality values are illustrative advisory ranges, not market forecasts or verified performance data.

??? question "Who is the customer?"
    Potential users include marketing agencies, internal growth teams, and regulated brands that require structured review. These are plausible user segments, **not existing clients**.

## A simple way to distinguish product from architecture

**Product:** “A marketer can see what's missing before launch handoff.”

**Architecture:** “The model proposes; the backend validates and evaluates.”

A good interview starts with product impact **before** discussing the orchestrator.

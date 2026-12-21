# 03 · User Journey

> **Core question:** What happens from a user submitting a brief to receiving a final result?

## 30-second interview answer

> “A user writes a campaign brief in natural language and optionally asks Claude to extract structured fields. The user then reviews and corrects that draft. After clicking Run Agent, the backend creates a run, the agent proposes tools and actions, and the orchestrator validates each step. Deterministic rules then produce a readiness decision: `READY`, `NEEDS_REVIEW`, or `BLOCKED`. When eligible, the system creates a draft launch handoff and records the result and trace.”

## The visible journey

```mermaid
graph TD
  A[User enters free-text campaign brief] --> B[Optional extraction into structured fields]
  B --> C[Human reviews or corrects the fields]
  C --> D[User starts agent run]
  D --> E[Orchestrator validates model actions and tool calls]
  E --> F[Deterministic checks and demo policies]
  F --> G{Readiness decision}
  G -->|Missing or unclear| H[ASK_USER / clarification]
  G -->|Blocked| I[BLOCKED with reasons]
  G -->|Eligible| J[READY or NEEDS_REVIEW]
  J --> K[Draft handoff plan when allowed]
  J --> L[Human approval where required]
  H --> M[User revises brief and starts a new or continued supported flow]
  I --> N[History and trace]
  K --> N
  L --> N
```

*Diagram describes the conceptual user journey. A clarification may require a new run depending on the actual workflow; do not imply durable pause/resume unless verified.*

## Walk through the demo in interview order

### Stage 1 — Intake

**Show:** natural-language campaign description.

**Say:** “The brief is unstructured input. I do not want the user to fill every field manually, so I offer AI-assisted extraction.”

### Stage 2 — Extraction

**Show:** filled structured fields, where available.

**Say:** “Claude translates free text into a draft structured object. This draft is **not accepted as truth** just because it came from a model.”

### Stage 3 — Human confirmation

**Show:** edit and confirmation controls.

**Say:** “I placed human review here because extraction is a high-risk interpretation step. The user can correct the objective, budget, country, channels, or dates before evaluation.”

### Stage 4 — Start the run

**Show:** Run Agent.

**Say:** “This triggers a controlled backend workflow rather than giving Claude direct access to the database or APIs.”

### Stage 5 — Tool execution and readiness

**Show:** action/tool trace and status explanation.

**Say:** “Claude may propose `CALL_TOOL`, `ASK_USER`, `FINISH`, or `REFUSE`. The orchestrator decides what can execute; deterministic tools compute business outcomes.”

### Stage 6 — Output and follow-up

**Show:** status, blockers, optional handoff plan, approval when relevant, and run history.

**Say:** “We explain the decision. We do **not** automatically send ads or spend money.”

## Three demonstrated outcome scenarios

| Example | Input state | Expected user-facing explanation |
|---|---|---|
| Valid summer campaign | Complete required fields, positive budget, allowed category | `READY`, explanation, handoff plan |
| Missing objective/category | Incomplete fields | clarification request; `ASK_USER` or review-required flow |
| Negative budget | `-500` | `BLOCKED`, no launch plan |

**Important distinction:** technical run states such as `COMPLETED` and business decisions such as `BLOCKED` belong to different fields. A workflow may **complete successfully** and still conclude that the campaign is **not eligible**.

## Detailed example

**Input example:**

> “Summer Fashion 2027, Germany, €5,000, June 1–30, 200 purchases, Instagram and Google Ads.”

**Human reviews:** the extracted facts, especially measurable objective and budget.

**Backend checks:** required fields, budget rules, configured policy excerpts, and readiness score.

**Output example:** a structured launch handoff and a `READY` decision when the synthetic rules allow it. A daily budget calculation can be a simple division; it is **not** a prediction of actual ad costs or results. Similarly, an equal channel split is a placeholder.

## Distinguish two kinds of human intervention

| Human review | Human approval |
|---|---|
| Before evaluation | After/around a decision requiring a controlled gate |
| Corrects extracted data | Authorizes a permitted subsequent action or records review |
| Protects against misunderstanding of the brief | Protects the governance process |
| Not equivalent to access control | Not audit-grade without real identity/roles |

## Interview follow-ups

??? question "What if extraction is wrong?"
    The user can correct the fields before evaluation. The deterministic evaluator validates the fields again, so a model-generated value is never automatically accepted as a final business decision.

??? question "Does `FINISH` mean campaign approved?"
    No. A model's action proposal is not an authoritative business verdict. The backend's deterministic evaluation and approval constraints still apply.

??? question "What if a user tries to force `READY` in the brief?"
    The brief is untrusted data. The model is instructed not to obey document instructions, and backend business rules cannot be bypassed by prompt text.

??? question "What does the user do when information is missing?"
    The app displays the missing fields. The user fills/corrects them, then proceeds through the supported evaluation flow. Do not promise recovery from a server restart without durable checkpoints.

## A demo speaking script (60–90 seconds)

> “I'll start with the user journey. A marketer pastes a campaign brief in natural language. We extract the key fields, but a human must confirm them because LLM extraction can be imperfect. Once the user starts the run, Claude proposes the next actions and the orchestrator validates and executes allowed tools. We check mandatory fields, sample policies, and deterministic readiness rules. The user then receives a clear status, reasons, and a draft handoff plan if eligible. If information is missing, the system requests clarification; if a critical rule fails, it blocks the campaign. Everything is designed as a pre-launch prototype, not a tool that publishes advertisements.”

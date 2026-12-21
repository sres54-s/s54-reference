# 09 · Frontend & End-to-End Workflow

> **Learning goal:** connect business workflow states to clear user interactions and safe HTTP integration.

## 9.1 Frontend architecture and user experience

BullsNexa's UI is a small, framework-free HTML/CSS/JavaScript application, not a React or Next.js app. The UI is responsible for collecting a brief, showing the extracted draft, allowing correction, starting a run, explaining the outcome, and exposing trace/history details.

Good UX should make uncertainty visible: “information missing” should not look like “everything approved.” A `BLOCKED` campaign should explain the blockers and should not show a usable launch plan.

## 9.2 Forms, requests, and validation

The free-text field supports drafting. After extraction, fields are presented for review. Frontend validation improves the user experience but is not a security boundary: every API input is validated again on the server.

A typical flow:

```mermaid
flowchart LR
    A[Describe campaign] --> B[Extract draft]
    B --> C[Review/edit form]
    C --> D[POST /api/runs]
    D --> E[Decision view]
    E --> F[History / traces]
    E --> G[Approval if eligible]
```

**Example teaching code:**

```js
async function startRun(brief) {
  const response = await fetch('/api/runs', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ brief }),
  });
  if (!response.ok) throw new Error(`Run request failed: ${response.status}`);
  return response.json();
}
```

The exact request contracts must be matched to the repository schema before copying code into the app.

## 9.3 Displaying progress, errors, and decisions

A user should be able to distinguish: loading, waiting for clarification, successfully completed with `READY`, completed with `BLOCKED`, and technical failure. These states imply different next steps. Use readable explanations and link issues to editable form fields where possible.

Do not treat `HTTP 200` as business approval: a successful HTTP response can carry a blocked campaign decision.

## 9.4 Human approval screens and feedback

When a `NEEDS_REVIEW` case requires approval, present the reviewed information and an explicit approve/reject choice. A blocked case is not eligible for approval. An approval should be bound to the content/version reviewed; if the user edits a relevant field, mark the old decision as stale until reevaluated.

Avoid misleading calls to action such as “Launch Now”: this prototype creates a *handoff plan*, not a real external campaign.

## 9.5 Frontend–backend integration and testing

Common failure paths: invalid JSON, network interruption, 401/403, backend 500, provider timeout, persistence warning, and a stale decision after editing. Test one happy path, one incomplete brief, one blocked brief, and one approval case. A browser E2E test should verify that visible content corresponds to backend status, not merely that a button was clicked.

The repository documents five deterministic Chromium E2E user journeys with an isolated SQLite database and offline provider. Those tests do not prove full reliability with a live model or real advertising service.

## 9.6 End-to-end user journey for interviews

> “A marketer either describes a campaign in plain language or enters structured fields. The extraction step produces a draft, which the user reviews. After they start the run, the agent proposes tool calls, the backend validates them and computes readiness, and the UI shows the outcome, score, reasons, and trace. Missing information triggers clarification, risky cases can require approval, and blocked campaigns do not receive a launch plan.”

**Exercise:** Draw five screens/states and specify which API response fields control each screen. Explain how the UI prevents a stale approval after edits.

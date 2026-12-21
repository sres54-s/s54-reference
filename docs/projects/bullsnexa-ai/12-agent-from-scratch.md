# 12 · Build an AI Agent from Scratch

> **Learning goal:** build a minimal, safe single-agent workflow as a learning exercise and explain each component in an interview.
>
> All source snippets here are **educational examples**, not a reconstruction of the exact private or public BullsNexa implementation.

## 12.1 Define the business case and requirements

Example goal: accept a synthetic campaign brief, detect missing fields, classify budget validity, and return an explainable outcome. Define measurable acceptance criteria: reject invalid budgets, ask about missing fields, reject unauthorized tools, stop after a bounded number of steps.

Before choosing an AI model, ask whether rules alone would solve the task. Use the model only when interpreting variable free text or selecting steps provides real value.

## 12.2 Design state, actions, tools, and schemas

State should be explicitly typed. Use a small set of action kinds rather than letting the model invent operations.

```ts
import { z } from 'zod';

const Brief = z.object({
  objective: z.string().min(1),
  budget: z.number().finite(),
}).strict();

type Brief = z.infer<typeof Brief>;

type RunState = {
  brief: Brief;
  steps: number;
  checked: boolean;
  result?: 'READY' | 'BLOCKED';
};
```

This schema is deliberately minimal for teaching. The actual campaign model contains more fields and policy rules.

## 12.3 Build a Node.js/TypeScript agent loop

The LLM should propose a typed action, but deterministic code decides whether to run it. The following shows the control principle with a fake provider:

```ts
type Proposal =
  | { kind: 'CALL_TOOL'; tool: 'checkBudget' }
  | { kind: 'FINISH' };

type Provider = (state: RunState) => Promise<Proposal>;

async function runAgent(initial: RunState, propose: Provider) {
  const state = { ...initial };
  for (let step = 0; step < 4; step++) {
    const proposal = await propose(state);
    if (proposal.kind === 'CALL_TOOL') {
      state.checked = true;
      state.result = state.brief.budget > 0 ? 'READY' : 'BLOCKED';
      state.steps += 1;
      continue;
    }
    if (proposal.kind === 'FINISH' && state.checked && state.result) {
      return { executionStatus: 'COMPLETED', businessStatus: state.result };
    }
    throw new Error('Invalid or premature FINISH');
  }
  return { executionStatus: 'FAILED', reason: 'Step limit reached' };
}
```

A real system needs strict runtime proposal parsing, a tool allowlist, ordering rules, trace events, timeouts, safe error envelopes, and proper state mutation controls. The example only demonstrates the key boundary.

## 12.4 Add guardrails, persistence, and approval

**Guardrails:** parse all proposals with a runtime schema; reject unknown names and extra fields; enforce execution budgets; treat retrieved text as data; never let the model set a business decision directly.

**Persistence:** record run start, tool observations, result, and errors. Design for partial storage failure. **Approval:** require a real review gate before sensitive actions; bind approval to the content that was reviewed.

**Security:** do not make `exec`, unrestricted SQL, or arbitrary HTTP requests directly available to the model. Prefer task-specific functions with narrow inputs and no uncontrolled side effects.

## 12.5 Add tests, logs, Docker, and deployment

Write a minimum safe test matrix:

| Test | Expected result |
|---|---|
| Valid brief | `READY` after required checks |
| Negative budget | `BLOCKED` |
| Premature finish | Controlled failure |
| Unknown tool | Reject without execution |
| Missing fields | Clarification rather than guessing |
| Provider timeout | Controlled failure/retry if safe |
| Storage write failure | Explicit persistence warning |

Use structured logs with run ID and action duration. Build an image, run tests in CI, use environment-based secrets, and deploy only to an environment whose storage and security properties you understand.

## 12.6 Demo, debug, and defend decisions

**Suggested five-minute demo:**

1. Explain the use case (30 seconds).
2. Enter a valid brief and show the decision (60 seconds).
3. Enter a negative budget and show the blocker (60 seconds).
4. Show action trace and guardrail behavior (60 seconds).
5. Explain trade-offs and production improvements (90 seconds).

**Interview answers to rehearse:**

**Why not just call Claude once?** “A single answer would not reliably enforce the business rules or show controlled intermediate checks. The orchestrator makes execution explicit and testable.”

**How is this different from a chatbot?** “It can propose and execute authorized tools and uses trusted state to accomplish a workflow, rather than only returning prose.”

**What is your biggest design risk?** “An LLM proposal being mistaken for permission or truth. I address that by validating tool calls and making the backend authoritative.”

**What would you improve?** “More realistic live evaluations, stronger access control, durable recovery, shared rate limiting, monitoring, and real policy governance.”

**Final takeaway:** You do not need a big framework to demonstrate good agent engineering; you do need explicit boundaries, reliable failure behavior, and evidence-based claims.

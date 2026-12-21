# 05 · Engineering Decisions

> **Core question:** Why did you choose this implementation instead of alternatives?

## 45-second answer

> “My primary engineering decision was to keep the architecture proportional to the problem. I used one tool-using agent rather than multiple agents, and a small custom TypeScript orchestrator rather than a full agent framework. Claude handles natural-language interpretation and proposes actions, but business decisions use deterministic rules. I also included human review of extraction, bounded execution, schema validation, and offline providers for repeatable tests. The trade-off is fewer out-of-the-box framework capabilities, but clearer behavior and stronger control for this MVP.”

## Decision matrix

| Decision | Why | Alternative | Cost of choice |
|---|---|---|---|
| One agent, not multi-agent | Narrow workflow with clear tool contracts | Several specialized agents | Less specialization; fewer coordination risks |
| Custom TypeScript orchestrator | Transparent constraints and directly testable control loop | LangGraph, Agents SDK, etc. | Own maintenance and orchestration features |
| LLM at interpretation edges | Handle ambiguity without delegating business authority | LLM judges readiness directly | Less generative flexibility |
| Human extraction review | Correct mistakes before business evaluation | Fully automated extraction | Additional user step |
| `node:sqlite` | Simple setup, no native-package build complexity | Managed Postgres | Limited production durability; experimental module warning |
| Offline/simulated providers | Repeatable demos and test scenarios | Live Claude for all tests | Simulation cannot prove real model behavior |
| Equal budget split | Transparent placeholder, not a claim of optimization | Optimization algorithm | Less personalization |
| Synthetic rules/policies | Demonstrates architecture safely | Actual customer policy engine | Not real compliance advice |

## Decision 1 — One agent versus many agents

**Question:** “Why didn't you make BullsNexa multi-agent like your other project?”

**Short answer:** “The workflow is small and governed by deterministic rules. Splitting it into several agents would add coordination and failure modes without meaningful value.”

### When multiple agents might be justified

A hypothetical larger platform might separate specialized market research, compliance review, and strategy planning. Some tasks could run in parallel and others sequentially. This is **future design**, not an implemented feature. Agents should be introduced for clear workload, expertise, context or isolation benefits—not just because multiple agents sound sophisticated.

## Decision 2 — Custom orchestrator versus LangGraph

The project reports an orchestrator of approximately **600 TypeScript lines**. With one agent and four tools, plain code makes decisions inspectable. Key guards—maximum steps, tool calls, repeated-action detection, timeouts, action authorization and ordering—are exercised by tests.

**Trade-off:** no built-in durable graph checkpoints, streaming runtime or multi-agent workflows. These would require additional engineering and could justify a framework if the system grows.

**Interview-ready answer:**

> “I didn't choose LangGraph because the current process has one agent, four tools and a well-defined sequence. A custom orchestrator keeps execution logic explicit and makes safety constraints easier to reason about. If the workflow expanded into multiple collaborating agents, long-running approvals, or durable pause-and-resume flows, I would reconsider LangGraph.”

**Nuance:** LangGraph is not only for “big agents” and does not exclusively support parallel execution. It can orchestrate **both sequential and parallel** work. The choice is about dependency/state complexity and maintenance trade-offs.

## Decision 3 — Deterministic logic versus AI-driven logic

Use Claude for text extraction, interpreting ambiguous phrasing, and proposing an allowed next action. Use deterministic code for budget rules, missing fields, policy constraints, score computation, and authorization.

**Why:** for the same validated inputs and rule versions, a critical business decision should be reproducible and auditable. A model's wording or random variation must not approve a negative budget.

> “Claude proposes. The orchestrator validates and coordinates. Deterministic backend code decides whether a campaign meets the rules.”

## Decision 4 — Guardrails and tool calling

A valid tool with **invalid arguments** is still an invalid call. Zod ensures structured data fits the expected schema. An unknown tool, multiple unauthorized calls, malformed fields or an invalid action must be rejected before privileged execution.

Example:

```json
{"action":"CALL_TOOL","tool":"checkCampaignFields","args":{"budget":"five thousand"}}
```

If the tool expects a number, this is a **schema/type error**. By contrast `-500` is numerically valid as a type but may violate a **business rule**. That distinction is essential during interview questions.

## Decision 5 — Human review and approvals

There are **two gates**: (a) a person confirms extracted fields; (b) certain reviewed decisions require an approval step. A displayed reviewer name in a demo is **not proof of identity**; there are no genuine multi-user roles.

## Decision 6 — Reliable execution without a large framework

A bounded agent loop caps steps and tools, detects repeated actions, and applies per-operation timeouts. Retry is narrow: **one retry for explicitly transient failures** (such as rate limiting, network failures or server 5xx) only when retry is safe. Authentication/invalid-request errors must not be retried. A run should stop with controlled failure rather than pretending success.

## Interview follow-ups

??? question "How do you judge whether a task needs an agent?"
    Fixed, predictable steps often need deterministic automation. An agent is useful when the next allowed step depends on ambiguous context, interpretation or tool results.

??? question "Why not let the LLM decide `READY`?"
    Compliance and budget checks require predictable authority, versioned policies, auditability, and safety. An LLM suggestion is not a reliable policy engine.

??? question "What trade-off are you least happy with?"
    Limited live-model evaluation and reliance on synthetic policies. I intentionally scoped them for the MVP, but would validate behavior with live model evaluations and replace demo policies before real use.

??? question "What if business requirements change frequently?"
    Keep versioned rules/policies separate from prompt phrasing. Add rule tests and migration/approval discipline. A new policy version should not silently rewrite historic decision interpretation.

## A STAR-style decision story

**Situation:** a time-limited assignment requiring AI-based readiness checks.

**Task:** show flexible input handling without unsafe automatic decisions.

**Action:** use one agent, a custom bounded orchestrator, human review, deterministic rules and simulated-provider tests.

**Result:** an explainable prototype with covered control-flow cases; **not** validated real-world business outcomes.

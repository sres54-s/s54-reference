# 05 · AI Agent Architecture & Orchestration

> **Learning goal:** describe how an agent differs from an LLM or fixed automation, and what the orchestrator must control.

## 5.1 AI agent vs LLM vs traditional automation

An **LLM** generates responses or structured proposals from context. **Traditional automation** executes a predefined set of steps. An **AI agent** uses a model to select or adapt actions, often by calling tools, in pursuit of a task objective. Multiple steps alone do not justify an agent: if the sequence is fixed and reliable, deterministic automation is often cheaper and safer.

BullsNexa uses one tool-using agent; ARCHON is a separate example of a sequential multi-agent workflow. The two designs are not competing labels—each serves a different task structure.

## 5.2 Anatomy of an agent: model, tools, state, environment

| Part | Role | BullsNexa example |
|---|---|---|
| Model | Propose next action based on context | Claude or simulated provider |
| Tools | Perform specific operations | Field validation, policy lookup, evaluation, plan |
| State | Track trusted data and progress | Typed run state and tool results |
| Environment | Systems the agent can interact with | HTTP app, synthetic policy files, database |
| Orchestrator | Enforce permissions, order, and execution limits | Custom TypeScript control loop |

The model is **not** the agent by itself. Without tools and controlled execution, it is a response generator rather than an acting workflow.

## 5.3 Agentic workflows: ReAct, plan-and-execute, reflection

**ReAct-style:** observe context -> reason about next operation -> act through a tool -> observe the result -> repeat. **Plan-and-execute:** form a plan with dependencies, execute steps, and revise if evidence changes. **Reflection/evaluator:** inspect an output against requirements and potentially retry or replan.

These are general agent patterns. BullsNexa specifically has a small bounded action-proposal loop; its `createLaunchPlan` tool is **a marketing plan generator**, not proof that it builds an entire agent execution graph in advance.

## 5.4 Orchestrator responsibilities

The orchestrator validates model output, maps tool names to authorized functions, enforces action ordering, checks step and call budgets, applies timeout/retry policy, captures state and trace events, and ends the run with a valid technical state. It must reject an unrecognized tool and cannot assume a claimed `FINISH` means a valid assessment took place.

```mermaid
flowchart TD
    A[Trusted AgentState] --> B[Propose one action]
    B --> C{Valid schema and permitted?}
    C -->|No| X[Controlled failure]
    C -->|Yes| D{Action kind}
    D -->|CALL_TOOL| E[Check order/limits and execute]
    E --> F[Record actual result and trace]
    F --> A
    D -->|ASK_USER| G[WAITING_FOR_CLARIFICATION]
    D -->|FINISH| H{Evaluation completed?}
    H -->|Yes| I[COMPLETED + business status]
    H -->|No| X
    D -->|REFUSE| J[REFUSED]
```

## 5.5 State machines, execution, and reliability

**State** is the structured record of facts needed to continue a workflow: validated brief, current step, accepted tool results, number of calls, errors, trace, and decision. A **state machine** limits valid transitions. The technical outcome is separate from the business decision.

| Technical state | Meaning |
|---|---|
| `CREATED` / `PLANNING` | Run started / model step proposed |
| `TOOL_RUNNING` | Authorized tool executing |
| `WAITING_FOR_CLARIFICATION` | Missing information requires user input |
| `COMPLETED` | Workflow completed technically |
| `FAILED` | Execution ended unsuccessfully |
| `REFUSED` | Explicit refusal condition |

A completed run may be **business `BLOCKED`**. A failed run should have **no invented final business decision**. This distinction is a reliable interview signal.

**Bounded execution** stops loops from running indefinitely. Limits include maximum planning steps, maximum tool calls, repeated-action detection, per-operation deadlines, and a narrow retry rule. In BullsNexa, late responses cannot update a finished run.

## 5.6 Single-agent and multi-agent systems

**Single agent** is preferable when one model can handle a compact workflow with a small number of tools and clear rules. **Multi-agent** can help where specialized roles, context isolation, and independent branches justify coordination overhead. Multi-agent introduces failure propagation, inter-agent contracts, cost, and observability challenges.

In ARCHON, specialized agents follow a dependent sequence (lead discovery, research, writing, outreach, reporting). In BullsNexa, extra agents would not materially improve the constrained readiness-check workflow.

**Tricky question:** Does LangGraph require many agents? No. A graph runtime can coordinate one or many agents. The choice is about workflow needs, such as branching, durable state, or complex dependencies.

## 5.7 Frameworks, harnesses, and memory

Frameworks such as LangGraph may supply graph execution, checkpoints, streaming, and human-interruption patterns. A **custom orchestrator** exposes every guardrail as application code and is easy to test for small bounded tasks, but you must implement state and recovery yourself.

**Memory** is not one thing: context history, persisted workflow state, retrieval memory, and long-term user preferences have different requirements. BullsNexa's run state/history should not be confused with a persistent personal-memory feature.

## 5.8 BullsNexa architecture defense

**Why one agent?** “The pipeline was small, safety-critical, and covered by four narrow tools. More agents would create coordination failure modes without improving the core outcome.”

**Why custom TypeScript orchestrator?** “The limited workflow made a small, transparent bounded loop easier to validate and test than a larger runtime. The trade-off is implementing features such as durable checkpoints ourselves if needed later.”

**Why keep business decisions out of the LLM?** “The system must produce consistent, auditable results even if a model is prompt-injected or inconsistent.”

**Exercise:** Sketch a future architecture where a market research agent and a budget analysis agent run in parallel, followed by a strategy reviewer. Specify which dependencies are parallel, which are sequential, and where humans approve. This is a **hypothetical evolution**, not an implemented BullsNexa feature.

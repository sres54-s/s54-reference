# 11 · Design Patterns & Engineering Trade-offs

> **Learning goal:** describe concrete design choices through their problem, alternatives, benefits, and costs.

## 11.1 Separation of concerns and clean architecture

**Separation of concerns** means each module owns a different responsibility. In BullsNexa, HTTP handlers manage requests; the agent layer coordinates actions; business/domain code computes deterministic results; persistence stores records; the UI renders a user journey.

Benefits include easier tests, clearer changes, and reduced accidental coupling. A downside is some interface/adapter code even in a small project.

## 11.2 Dependency injection, Strategy, and Factory patterns

**Strategy pattern:** supply an interchangeable implementation behind one interface. BullsNexa’s provider boundary supports live, mock, and simulated modes. This is *strategy-like* behavior; describe the actual interface, not an unverified formal class hierarchy.

**Dependency injection:** pass dependencies into a module rather than constructing global services inside it. This makes tests supply deterministic providers and fake storage.

**Factory pattern:** centralize the choice/creation of an implementation from configuration. This is a useful design option, but do not claim a particular named Factory implementation exists without verifying code.

```ts
// Illustrative abstraction, not copied from BullsNexa source
type Provider = { propose: (context: unknown) => Promise<unknown> };
function runStep(provider: Provider, context: unknown) {
  return provider.propose(context);
}
```

## 11.3 Async boundaries, error patterns, and refactoring

When external calls are involved, decide where to impose timeouts, classify errors, and retry. Retry at one deliberate boundary, not independently in every layer. Keep idempotency requirements explicit to avoid duplicate side effects.

Refactor for **clarity and testability**, not just fewer lines. E.g., moving budget validation from the HTTP handler into a pure domain function enables both API and agent paths to reuse one invariant.

## 11.4 Custom orchestrator vs agent frameworks

| Choice | Strengths | Costs |
|---|---|---|
| Custom bounded loop | Explicit, small, easy to trace and test | Own maintenance, manual durable-state features |
| Graph runtime (e.g., LangGraph) | Stronger primitives for complex dependencies, state/checkpoints | Framework concepts, integration overhead |
| Fully managed agent runtime | Potentially less infrastructure to write | Provider constraints, cost/lock-in, visibility trade-offs |

BullsNexa uses a custom TypeScript loop of roughly 600 lines for one agent and four business tools. That is a project-specific trade-off, not a claim that custom orchestration is always better.

## 11.5 Scalability, cost, and reliability trade-offs

Some common architectural choices:

- **Single vs multiple agents:** specialization vs coordination cost.
- **LLM vs deterministic logic:** flexibility vs auditability.
- **Live provider vs simulation:** realistic behavior vs repeatable cheap tests.
- **SQLite vs managed PostgreSQL:** local simplicity vs operational durability and concurrency.
- **Synchronous vs queued workflow:** simplicity vs resilience for long operations.
- **Human approval vs autonomous action:** safety vs latency and user friction.
- **Equal budget split vs optimization:** honest placeholder vs costly data-intensive optimization.

For every decision, answer five questions: **What problem? What did I choose? Why? What did I give up? When would I change it?**

## 11.6 Architecture defense: interview practice

**Q: Why avoid multi-agent?** The task needed one bounded workflow with narrow tools, not additional specialized agents.

**Q: Why not let Claude decide readiness?** Business constraints must remain consistent, inspectable, and resistant to prompt injection.

**Q: What is a meaningful failure?** If the provider times out, surface technical failure, not a guessed business status.

**Q: What would make LangGraph worth adopting?** Multiple dependent/parallel branches, durable pause/resume, and complex state recovery—not simply a larger number of model calls.

**Q: What would you do differently?** Validate real-world requirements with stakeholders, add full live-model evaluations, production access control, durable persistence, and better monitoring before handling live client data.

**Exercise:** Select three decisions and practice each as a 45-second answer: choice -> rationale -> trade-off -> trigger for revisiting the choice.

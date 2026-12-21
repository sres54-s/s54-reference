# 03 · Backend Engineering — Node.js, TypeScript & Fastify

> **Learning goal:** explain the Node.js backend from runtime basics to HTTP contracts, asynchronous work, validation, and safe errors.

## 3.1 JavaScript, Node.js, and backend fundamentals

**JavaScript** is the programming language; **Node.js** is a runtime that executes JavaScript outside the browser. The backend receives HTTP requests, calls services, reads/writes data, and returns responses. **TypeScript** adds static type checking during development; it compiles into JavaScript for execution.

```ts
const budget: number = 5000;
// Type error during development:
// const budget: number = 'five thousand';
```

After compilation, runtime JavaScript no longer has the TypeScript type annotation. Consequently, **TypeScript types do not validate untrusted HTTP or LLM data at runtime**—that is why Zod schemas matter.

## 3.2 Node runtime, V8, and the event loop

V8 executes JavaScript. Node.js provides the runtime and APIs for file, network, and other operations. The **event loop** allows a Node process to respond to many I/O operations without blocking while waiting for each result.

**Illustrative example (not an excerpt from BullsNexa):**

```ts
async function getDecision() {
  const response = await fetch('https://api.example.test/status');
  return response.json();
}
```

While `fetch` is pending, the event loop can schedule other requests. `await` suspends *this async function*, not the entire Node process. CPU-heavy synchronous loops, however, can block the event loop.

**Interview answer:** “Node.js is well suited to I/O-heavy APIs. While the application waits for a model or database response, the event loop can keep serving other requests. I avoid CPU-heavy synchronous work on the main thread.”

## 3.3 Promises, async/await, and concurrency

A **Promise** represents a future value or failure. `async` functions return promises; `await` makes dependency ordering readable. `try/catch` handles rejected promises when awaited.

```ts
async function loadCampaign(id: string) {
  try {
    const result = await repository.get(id);
    if (!result) return { found: false };
    return { found: true, result };
  } catch (error) {
    logger.error({ id, error }, 'Campaign lookup failed');
    throw error;
  }
}
```

**Sequential:** task B needs the result of task A. **Parallel:** independent tasks can start together. `Promise.all` rejects if one promise rejects (the other promises are not automatically cancelled). For partial success use per-task error handling or `Promise.allSettled`.

```ts
const results = await Promise.allSettled(
  leads.map((lead) => researchLead(lead))
);
const successes = results.filter((r) => r.status === 'fulfilled');
```

This is a **general teaching example**, not a claim about the exact current implementation of BullsNexa.

## 3.4 TypeScript fundamentals and type safety

Useful concepts: primitive types, optional values, unions, interfaces, narrowing, generics, and `unknown` vs `any`. Prefer `unknown` when receiving untrusted values: the program must check what the value is before using it.

```ts
type BusinessDecision = 'READY' | 'NEEDS_REVIEW' | 'BLOCKED';
type RunResult = {
  executionStatus: 'COMPLETED' | 'FAILED' | 'WAITING_FOR_CLARIFICATION';
  businessStatus?: BusinessDecision;
};
```

These example types **illustrate** the distinction and do not replace the complete source schema.

## 3.5 Project structure, npm, and modules

Typical responsibilities in the verified project layout: `src/domain` for pure business logic, `src/agent` for orchestration/providers/tools, `src/routes` and `src/app.ts` for Fastify HTTP, `src/persistence` for storage, `src/approval` for approval integrity, and `public/` for the UI.

- `package.json` defines scripts and dependencies.
- `package-lock.json` pins resolved dependencies; `npm ci` installs reproducibly.
- `tsconfig.json` configures type checking; build config controls emitted code.
- In ESM projects, import/export boundaries matter; runtime Node executes compiled JavaScript.

Useful commands documented for BullsNexa include `npm ci`, `npm run build`, `npm test`, and `npm run eval`. Do not assume a command passed unless you ran it in that environment.

## 3.6 HTTP, REST, and client–server communication

| Method | Common use | Example |
|---|---|---|
| GET | Read | Fetch a run's result |
| POST | Create or perform an operation | Extract fields / start run |
| PUT | Replace a resource representation | Replace saved settings |
| PATCH | Partial update | Update selected fields |
| DELETE | Remove a resource | Delete a saved item |

These are **HTTP methods**. REST is an architectural style that commonly uses these methods to act on resources. Common HTTP codes: `200` success, `201` created, `400` bad input, `401` unauthenticated, `403` not allowed, `404` missing, `429` rate-limited, and `500` unexpected server error.

## 3.7 Fastify — routes, hooks, and request lifecycle

A request enters the server, may pass hooks and authentication, is validated, handled by a route, and serialized into a response. Fastify is the project’s HTTP framework; it is **not** the AI agent orchestrator.

**Illustrative Fastify route:**

```ts
import Fastify from 'fastify';
const app = Fastify({ logger: true });
app.get('/health', async () => ({ ok: true }));
await app.listen({ port: 3000 });
```

Do not put large amounts of business logic inside route handlers. The handler should validate and delegate to a service or domain function.

## 3.8 Validation, Zod, and API contracts

Static types vanish at runtime; Zod validates actual values. Use `.strict()` when unknown properties should be rejected. Validate data at every important trust boundary, especially browser input and LLM tool proposals.

```ts
import { z } from 'zod';
const BudgetSchema = z.object({
  amount: z.number().finite(),
  currency: z.string().length(3)
}).strict();

const checked = BudgetSchema.safeParse({ amount: -500, currency: 'EUR' });
// This passes the shape check but may fail a separate business rule.
```

**Tricky distinction:** `-500` is a valid JavaScript number but an invalid campaign budget. *Schema validation* and *business-rule validation* answer different questions.

## 3.9 Error handling, logging, and debugging

Return safe error information to the client, record relevant technical context for engineers, and do not leak credentials or full sensitive briefs into logs. Track request/run IDs, component, action, duration, and failure category. Distinguish errors eligible for retry (transient network/429/5xx) from authentication errors or invalid requests.

When debugging: reproduce -> inspect request and trace -> identify failing boundary -> add a regression test -> fix root cause -> verify no new failure.

## 3.10 Middleware, authentication, and security

Authentication answers **who are you?** Authorization answers **what can you do?** A shared demo login is not production RBAC. Enforce authorization on the backend regardless of whether a button is hidden in the UI. Limit request size, validate inputs, use safe CORS/CSP policies, store secrets outside source control, and sanitize logs.

## 3.11 Clean code, refactoring, and backend architecture

A maintainable backend uses clear names, small responsibility boundaries, pure domain functions, narrow interfaces, predictable errors, and tests around business behavior. **Separation of concerns** prevents HTTP routing, LLM prompts, policy rules, persistence, and UI rendering from becoming one inseparable component.

## 3.12 Practical challenge and interview checks

**Challenge:** Design `POST /api/runs` without implementing a model: accept an unknown request body, validate it, call `evaluateReadiness`, return a response with `executionStatus` and `businessStatus`, and record a trace. Write tests for missing fields, negative budgets, and invalid JSON.

**Q: What is the event loop?** Scheduling mechanism that lets Node handle asynchronous I/O without blocking for every result.

**Q: PUT vs PATCH?** Full replacement vs partial modification (typical REST semantics).

**Q: Why TypeScript and Zod?** Compile-time developer feedback plus runtime validation of untrusted inputs.

**Q: Why `async/await`?** Readable asynchronous control flow with explicit error handling.

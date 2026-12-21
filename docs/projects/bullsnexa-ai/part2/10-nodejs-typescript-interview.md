# 10 · Node.js & TypeScript Interview Essentials

> **Purpose:** concise answers to the backend questions most likely to appear after a project deep dive.

## 45-second answer: why this stack?

> “I used Node.js and TypeScript because this application connects a web UI, an HTTP API, LLM requests, and several business tools. Node.js supports asynchronous I/O, so the server can serve other requests while waiting for external providers. TypeScript adds static type checking and clearer tool/state contracts, while Fastify provides a lightweight HTTP server with structured routing and validation integrations.”

## 1. What is the Node.js event loop?

The **event loop** coordinates JavaScript callbacks and asynchronous continuations on Node.js's main JavaScript thread. While an HTTP request to an LLM is waiting on the network, the process can handle other work rather than blocking until the response arrives. I/O work is delegated to the operating system or supporting runtime mechanisms; the event loop schedules the JavaScript work when it is ready.

**Interview answer:** “The event loop lets Node.js handle many I/O-bound requests concurrently without creating a JavaScript thread per request. It does not make CPU-heavy JavaScript magically parallel.”

### Example: two concurrent model requests

```ts
const first = fetch("https://example.invalid/model-a");
const second = fetch("https://example.invalid/model-b");
const [a, b] = await Promise.all([first, second]);
```

This **illustrative example** starts both network operations before waiting for them to finish. `example.invalid` is not a real endpoint. `Promise.all()` rejects as soon as one input rejects; other operations may still be running and are not automatically cancelled.

**Important:** BullsNexa's agent steps have ordering constraints, so “everything parallel” would be incorrect. Independent network requests *can* run concurrently when there is no dependency.

## 2. What is a Promise?

A Promise represents the **eventual completion or failure** of an asynchronous operation. Its states are `pending`, `fulfilled`, or `rejected`.

```ts
async function getInfo(): Promise<string> {
  return "ready";
}

try {
  const answer = await getInfo();
  console.log(answer);
} catch (error) {
  console.error("Operation failed", error);
}
```

**Interview answer:** “A Promise is an object representing a value that may become available later. `async/await` gives us clearer syntax for working with Promises.”

## 3. async/await versus .then()

Both work with Promises. `await` suspends execution **within the async function**, without blocking the entire event loop while it waits for I/O.

```ts
// Equivalent intent, different style:
fetchData().then(handleResult).catch(handleError);

try {
  const result = await fetchData();
  handleResult(result);
} catch (err) {
  handleError(err);
}
```

The functions `fetchData`, `handleResult`, and `handleError` are placeholders for this teaching example.

## 4. JavaScript vs TypeScript

| JavaScript | TypeScript |
|---|---|
| Executes in Node.js or a browser | Adds static types and compile-time checking |
| Variables do not require declared types | Supports interfaces, union types and type annotations |
| Many type mistakes are discovered at runtime | Many type mistakes are caught during development |
| Runtime checks still necessary | Compile-time types **do not** replace runtime validation |

```ts
// TypeScript source
const budget: number = 5000;

// Runtime JavaScript after compilation (type annotation removed)
const budget = 5000;
```

TypeScript checking protects code you control; **Zod** checks external inputs and model outputs at runtime. Neither should be confused with a business-rule decision: `-500` is still a valid number type, but an invalid campaign budget.

## 5. How does Node.js handle many API requests?

**Short answer:** “Node uses non-blocking I/O and its event loop. Each request can wait for database or HTTP responses while the server processes other requests. I use limits, timeouts and backpressure to avoid exhausting resources.”

### Sequential versus concurrent operations

```ts
// Sequential — second starts only after first completes
const a = await lookupA();
const b = await lookupB();

// Concurrent — independent operations start together
const [x, y] = await Promise.all([lookupA(), lookupB()]);
```

**Trade-off:** concurrent requests can reduce latency but increase rate-limit pressure and require failure isolation. Use concurrency only when operations are independent.

## 6. HTTP, REST and Fastify

| Method | Typical meaning | Example |
|---|---|---|
| GET | Read | `GET /api/runs` |
| POST | Create or submit action | `POST /api/runs` |
| PUT | Replace a full resource | `PUT /api/items/123` |
| PATCH | Update selected fields | `PATCH /api/items/123` |
| DELETE | Remove | `DELETE /api/items/123` |

`GET`, `POST`, `PUT`, `PATCH`, and `DELETE` are **HTTP methods**; REST is an architectural style using HTTP concepts. PUT/PATCH examples are general teaching examples and are not claims about BullsNexa's implemented endpoints.

Key statuses: `200` OK, `201` Created, `400` Bad Request, `401` Unauthenticated, `403` Forbidden, `404` Not Found, `429` Rate Limited, `500` Server Error.

## 7. Error handling in asynchronous routes

```ts
// Teaching example; not copied from the BullsNexa codebase
try {
  const output = await provider.getResponse(input);
  return { status: "ok", output };
} catch (err) {
  logger.error({ err }, "Provider request failed");
  return { status: "failed" };
}
```

Do not log secrets, raw campaign briefs, or sensitive provider responses. In the documented BullsNexa design, logs carry identifiers, statuses and timings; secrets are redacted.

## 8. Type safety versus runtime safety

- **TypeScript:** catches errors in code before execution.
- **Zod:** validates real runtime values entering the system.
- **Tool allowlist:** verifies a tool name is authorized.
- **Business rules:** decide if a campaign is eligible.
- **Error handling:** controls what happens when any previous layer fails.

```text
Claude proposes tool call
  → Allowlisted name?
  → Correct JSON shape and types?
  → Allowed at this workflow stage?
  → Execute tool
  → Apply deterministic rules
```

## Fast interview follow-ups

??? question "Does async/await create a new thread?"
    No. It pauses the async function until the Promise settles. Node can process other events; a separate thread is not automatically created for each `await`.

??? question "What is the difference between a type error and a business-rule error?"
    A string budget can fail schema validation. A budget of `-500` is a number but violates the positive-budget business rule.

??? question "Does Promise.all cancel the other requests when one fails?"
    No. The combined Promise rejects, but the other operations can continue. Use explicit cancellation or per-operation error handling if necessary.

??? question "When is Node.js less suitable?"
    Heavy CPU-bound work on the main JavaScript thread can delay other requests. Consider worker threads, separate services or a suitable compute pipeline for heavy workloads.

!!! warning "Claims to avoid"
    Do not say “Node.js runs every request on a separate thread,” “TypeScript validates API inputs at runtime by itself,” or “Promise.all cancels all pending jobs after an error.”

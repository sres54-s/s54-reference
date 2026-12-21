# 10 · Testing, AI Evaluations & Deployment

> **Learning goal:** know what each test establishes, what it does not establish, and how to discuss deployment honestly.

## 10.1 Unit, integration, and E2E tests

| Layer | Purpose | Example |
|---|---|---|
| Unit | One function in isolation | Negative budget rejected by domain rule |
| Integration | Multiple components cooperate | Orchestrator -> tool -> readiness result |
| HTTP contract | Request/response behavior | Invalid body returns a safe error |
| E2E | Visible user journey | Extract, review, run, inspect decision |
| Security | Trust-boundary invariants | Unknown tool and injection rejected |
| AI evaluation | Behavior across scenarios | Appropriate clarification, correct tool path |

A system can pass all unit tests while still using the wrong tool sequence. A model may pass one manual demonstration without being reliable across varied real prompts. These layers complement each other.

## 10.2 Mocking LLMs and external services

**Mock provider:** fixed, rule-based behavior useful for deterministic tests. **Simulated provider:** offline stand-in mimicking a live tool-use protocol, still **not a model**. **Live provider:** actual Claude responses, with nondeterminism, latency, provider failures, and cost.

Mocking helps reproduce rare failures and protect the test suite against provider outages. It does **not** establish live-model extraction quality or tool-selection accuracy.

## 10.3 AI evaluations, edge cases, and regression tests

The public README documents **15 agent evaluation cases**, including injected instructions, invalid actions, and failures. It also documents sample briefs with versioned expected outcomes and five deterministic browser journeys. These are scenario-based tests of the controlled workflow.

Useful evaluation dimensions:

- **Task outcome:** Was the business result appropriate?
- **Tool trajectory:** Were necessary calls made, in the right order?
- **Schema and safety:** Were unknown/unauthorized calls rejected?
- **Clarification:** Did the model request missing fields instead of inventing them?
- **Latency and cost:** How many calls, tokens, attempts, and how much time?
- **Model variability:** Does behavior remain acceptable across varied natural-language prompts?

**Critical truth:** The repository states that live Claude was checked with an agent smoke test and a few manual extraction trials; the full 15-case evaluation set was not systematically benchmarked against live Claude. Do not convert offline passing cases into a claim of measured live accuracy.

## 10.4 Docker, Linux, and environment configuration

A Dockerfile packages the runtime, source, and installed dependencies into an image. A container runs the image with its own process and filesystem boundaries. Containers reduce environment drift but do not automatically provide zero-downtime deployment, security, or persistence.

```dockerfile
# Illustrative example — not the exact project Dockerfile
FROM node:24-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build
CMD ["npm", "start"]
```

The project documentation explicitly says Docker was **not built/run in the author's environment**; only a static check guarded the Dockerfile. Do not say you verified a Docker runtime unless a real build and run have since been performed.

Secrets should come from environment/configuration, not source code or committed Markdown. A `.env.example` file should contain placeholders, not real credentials.

## 10.5 CI/CD, deployment, and persistent storage

**CI** runs automated checks on code changes: type checking, linting where configured, tests, and potentially security scanning. **CD** delivers a validated build to a deployment target. GitHub Actions is one common CI/CD runner.

A hosted demo is not the same as production-grade deployment. For production, confirm health checks, rollback, database backups, secret management, isolated environments, access control, and durable storage. If SQLite lives on an ephemeral volume, redeployment may erase data.

## 10.6 Observability, monitoring, and production readiness

**Logs** are structured events; **metrics** are aggregated measurements; **traces** show request/operation flow across steps. Useful AI-specific metrics include tool error rate, clarification rate, token usage, provider latency, safety refusals, and persistence failures.

The prototype publishes basic counters, not full monitoring histograms, percentiles, distributed spans, or monitoring-system export. An “observable trace” in the app is not equivalent to a production distributed-tracing platform.

### Interview answer

> “I tested the deterministic rules with unit tests, checked tool and HTTP integration, used browser E2E tests for the user journey, and defined 15 scripted agent evaluation scenarios. Mock and simulated providers made those checks reproducible. I separately verified live Claude with limited smoke/manual tests, but I have not benchmarked the complete scenario set on the live model. For production, I'd expand live evaluations, monitoring, authentication, and storage durability.”

**Exercise:** Design one evaluation record with input, expected business status, required tool calls, forbidden behavior, observed trace, latency, token count, and pass/fail explanation.

# 04 · LLM Fundamentals & Tool Calling

> **Learning goal:** separate model text generation from structured, backend-authorized actions.

## 4.1 What is a large language model?

An **LLM** is a neural network trained on large quantities of text and often other modalities. A generative LLM predicts likely output tokens conditioned on its input context. It can interpret natural language, draft text, extract candidate fields, and propose actions. Its output can be wrong, inconsistent, or influenced by malicious untrusted input, so it must not be the authority for critical business decisions.

In BullsNexa, Claude is useful for optional plain-text extraction and for proposing the next authorized step; it does **not** set the final campaign decision.

## 4.2 Tokens, context windows, and tokenization

A **token** is a model-specific unit of text. A context window limits how many input and output tokens a model can process in a request. Long prompts, full documents, and repeated tool results increase cost, latency, and risk of losing the important information in the middle.

**Cost model:** total request cost depends on input/output token counts, provider pricing, caching, and number of calls. Token counts are not word counts. The project records actual live-provider usage when available; it does not invent usage for offline providers.

## 4.3 Transformers, attention, and next-token prediction

Modern text LLMs typically use Transformer architectures. Attention allows model representations to use information from different positions in the context. A decoder model repeatedly predicts the next token and appends it to the sequence. This explains why an LLM is powerful at language tasks but is not a database or a rule engine.

**Interview answer:** “The LLM reasons over the context and generates candidate actions, but I keep critical calculations and permissions in deterministic code.”

## 4.4 Prompts, roles, and message structure

Prompts usually distinguish **system/developer instructions** from **user content**, **tool outputs**, and **retrieved documents**. A system rule should not become editable merely because a campaign brief says “ignore previous instructions.”

The verified project passes the brief, tool results, and policy excerpts as bounded, escaped JSON between delimiters. They remain **untrusted data**, not executable instructions. The prompt asks the model to ignore instructions inside that data, while the backend independently enforces permissions and rules.

## 4.5 Temperature, sampling, and model parameters

**Temperature** influences the variability of token selection. Lower values often make output more repeatable; they do **not** guarantee factual correctness, prevent prompt injection, or turn an LLM into a deterministic business-rules engine. Other parameters include maximum output tokens, provider-specific sampling controls, and timeouts.

The documented project uses a small agent output budget (`max_tokens` 512) and a separate extraction budget (700), with bounded operation times. Such numbers are implementation facts, not universal recommendations.

## 4.6 Structured outputs, JSON, and Zod

Tool calls and structured extraction require known shapes. JSON is a serialization format; **Zod** validates the values at runtime. `JSON.parse` only checks syntax. A correctly parsed object may still have unknown fields, missing required keys, wrong types, or semantically invalid values.

```ts
const ActionSchema = z.discriminatedUnion('kind', [
  z.object({ kind: z.literal('ASK_USER') }).strict(),
  z.object({ kind: z.literal('FINISH') }).strict(),
]);
```

*This is a simplified teaching schema; actual agent action contracts have more fields and conditions.*

## 4.7 Function calling and tool calling fundamentals

A **tool call** is a model request for the host application to invoke a named function with structured arguments. The model normally does not execute that function itself. The orchestration layer validates the call, checks authorization, invokes actual backend code, then sends the result as a tool observation when another step is appropriate.

**Simple phrase:** “The model proposes; the backend validates and executes.”

## 4.8 Tool definitions, schemas, and execution

Each tool should have a clear purpose, input schema, output schema, allowed side effects, timeout, and error behavior. In BullsNexa, the four business tools are:

| Tool | Purpose | Authority |
|---|---|---|
| `checkCampaignFields` | Identify missing/invalid required fields | Trusted backend checks |
| `searchCampaignPolicies` | Retrieve configured synthetic policy excerpts | Bounded file/search access |
| `evaluateCampaignReadiness` | Compute score, risks, final business decision | Deterministic domain code |
| `createLaunchPlan` | Compute eligible handoff plan | Deterministic plan logic |

The model cannot supply arbitrary replacement campaign fields to these tools. According to the public README, most tool arguments use strict empty schemas; policy search accepts only a bounded query string. This is a stronger boundary than trusting model-supplied budgets.

## 4.9 LLM reasoning vs deterministic execution

The LLM can decide which authorized tool to propose next. The backend must enforce invariant truths: a negative budget is invalid; blocked campaigns cannot be approved; `FINISH` is disallowed before required evaluation; a plan depends on evaluation. Distinguish **planning which tool to call** from **creating a marketing launch plan**, which is a separate business tool.

## 4.10 LLM integration, errors, and cost

A production-minded integration classifies failures: malformed output, provider 429, 5xx, network timeout, unauthorized call, or invalid request. Retrying every error is unsafe. BullsNexa documents one narrow retry only for classified transient failures on retry-safe operations, with provider SDK retries disabled to avoid multiplying calls.

Provider modes matter: mock and simulated are **not live LLMs** even if the simulated mode mimics a tool-use protocol. Live inference must be measured separately.

## 4.11 Claude integration in BullsNexa

Claude is one implementation of a provider interface. A provider proposes an action with the required structure; the orchestrator validates and decides whether to invoke a backend tool. The same domain evaluation runs whether the provider is simulated or live.

**Important status distinction:** If the model returns malformed output, the result is a controlled technical failure—not a fabricated `READY` or `BLOCKED` business decision.

## 4.12 Practical tool-calling challenge

**Exercise:** Write a tiny adapter that accepts one candidate action, parses it with Zod, checks whether the tool exists, rejects extra keys, enforces a maximum step count, and records the tool response. Test unknown names and malformed arguments.

**Interview prompts:** “Does Claude execute tools directly?” No. “Can temperature zero prevent hallucinations?” No. “Why use schemas?” To turn model proposals into values a program can safely validate. “What if the model asks for two tools at once?” BullsNexa treats unsupported multiple calls as a controlled failure.

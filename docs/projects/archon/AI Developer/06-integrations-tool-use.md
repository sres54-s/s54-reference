# 06 — Tavily, Firecrawl, Claude & Tool Use

## Quick Overview

ARCHON integrates several providers through narrow stage-specific adapters. Production execution is mostly predetermined: search, scrape, then model calls. A separate Researcher experiment implements genuine bounded model tool selection but is not connected to the campaign route.

## 30-Second Interview Answer

> Tavily supplies search results for Lead Finder; Claude extracts structured leads. Firecrawl retrieves website markdown for Researcher; the text is sanitized before Claude generates a brief. Claude also drafts, reviews, and summarizes. Resend is the deterministic send adapter, while Prisma/Turso persists state. The production Researcher does not autonomously choose tools—only an isolated experimental module exposes a four-step tool loop.

## Technical Deep Dive

| Provider | Caller | Failure behavior | Live status |
|---|---|---|---|
| Tavily | `findLeads` | missing/failure → synthetic Claude leads | not rerun |
| Firecrawl | `researchCompany` | missing/failure → inference placeholder | not rerun |
| Claude | multiple stages | mostly propagates; email review retries once | not rerun |
| Resend | `sendEmail` | missing key → simulated success; errors → failed | no email sent in audit |
| Turso/libSQL | route persistence | some errors logged and ignored | not accessed in audit |

The alternative module exposes `scrape_website` and `check_filter_match`, injects a fixture language model for zero-cost tests, and limits the loop to four steps. Its source comment says it is not wired into POST.

## Integration Diagram

```mermaid
flowchart TD
    Q[Campaign query] --> TV[Tavily search]
    TV --> CL1[Claude lead extraction]
    CL1 --> FC[Firecrawl scrape]
    FC --> SAN[Sanitize untrusted text]
    SAN --> CL2[Claude research]
    CL2 --> CL3[Claude draft/review]
    CL3 --> DB[(Turso)]
    DB --> RE[Resend adapter after approval]
    EXP[Experimental Researcher] -. model selects .-> T1[scrape_website]
    EXP -. model selects .-> T2[check_filter_match]
```

## Code-Level Example

```js
const generated = await generateObject({
  model: anthropic("claude-sonnet-4-5-20250929"),
  schema: researchSchema,
  system: RESEARCH_SYSTEM_PROMPT,
  prompt: buildResearchPrompt(lead, websiteContent),
});
```

## Engineering Decisions

Predetermined tools are easier to secure and test when the business path is known. Tool calling is valuable when the model must choose among actions, but requires step limits, tool authorization, validation, and cost controls.

## Trade-offs & Limitations

- No general provider timeouts or exponential retries were found.
- No token or cost accounting exists.
- Tavily fallback still needs Claude, so it is not offline mode.
- Firecrawl fallback invites inference from limited data.
- Experimental tool-loop results must not be presented as production behavior.

## Interview Questions

??? question "Is Firecrawl an LLM tool in production?"
    **Short:** No. Application code calls it before Claude.

    **Detailed:** Claude receives the resulting content but does not decide whether to invoke Firecrawl.

??? question "Why bound a tool loop?"
    **Short:** Step limits prevent runaway cost and non-terminating behavior.

    **Detailed:** The experiment uses a maximum of four steps and returns a structured stop result when exhausted.

??? question "How would you handle provider reliability?"
    **Short:** Add timeouts, retry classification, jitter, rate limits, circuit breakers, and persisted item state.

    **Detailed:** Validation failures should not be retried identically; transient 429/5xx errors may be retried within a budget.

## Follow-up Questions

- How do tool calls differ from function calls?
- How would you track per-campaign cost?
- Which integrations should be mocked in CI?

## Claims to Avoid

!!! danger
    Avoid claiming production autonomous tool use, verified live providers, or a fully offline demo fallback.

## Key Takeaways

- Provider roles are narrow and stage-specific.
- Production research is deterministic scrape-then-model.
- The experiment demonstrates bounded tool use, not deployed behavior.


# 02 — Actual Five-Stage Architecture

## Quick Overview

ARCHON names five components “agents,” but their autonomy differs. Three stages use structured Claude calls, Outreach is deterministic, and Reporter combines deterministic statistics with an LLM narrative.

## 30-Second Interview Answer

> ARCHON is best described as a five-stage AI pipeline, not five fully autonomous agents. Lead Finder, Researcher, and Email Writer are LLM-powered stages. Outreach is a deterministic approval-and-delivery service. Reporter calculates metrics deterministically and uses Claude only for narrative insights. The campaign API route is the central orchestrator.

## Technical Deep Dive

| Stage | Input | Output | LLM/tools | Classification |
|---|---|---|---|---|
| Lead Finder | query, count, filters | filtered lead objects | Tavily + Claude | LLM-powered stage |
| Researcher | lead | research brief | Firecrawl + Claude | LLM-powered stage |
| Email Writer | lead + research | reviewed draft | Claude draft/reviewer | LLM-powered stage |
| Outreach | approved draft | send result | Resend | Deterministic service |
| Reporter | status results | counts + text | Claude only for insights | Hybrid stage |

Agents do not communicate peer-to-peer. The route imports functions, calls them in order, and transfers ordinary JavaScript objects. No planner dynamically selects the next component.

## Component Architecture

```mermaid
flowchart TB
    UI[Next.js Dashboard] --> ORCH[Campaign API Route\ncentral custom orchestrator]
    ORCH --> A1[1. Lead Finder\nTavily + Claude + filters]
    A1 --> A2[2. Researcher\nFirecrawl + sanitizer + Claude]
    A2 --> A3[3. Email Writer\ndraft + review + one rewrite]
    A3 --> A5[5. Reporter\ncounts + Claude insight]
    A3 --> DB[(Prisma / Turso)]
    UI -->|later approval| ORCH
    ORCH --> G[Approval guard]
    G --> A4[4. Outreach\nResend adapter]
    A4 --> DB
```

## Code-Level Example

```js
import { findLeads } from "@/lib/agents/agent1_lead_finder";
import { researchAllLeads } from "@/lib/agents/agent2_researcher";
import { writeAllEmails } from "@/lib/agents/agent3_email_writer";
import { sendEmail } from "@/lib/agents/agent4_outreach";
import { generateReport, generateInsights } from "@/lib/agents/agent5_reporter";
```

The imports in `app/api/campaign/route.js` make the route—not the agents—the controller.

## Engineering Decisions

Specialization keeps prompts and validators narrow. Deterministic sending is safer than letting an LLM decide when and where to send. A fixed pipeline is simpler than a general-purpose agent framework for a known business sequence.

## Trade-offs & Limitations

- “Five agents” is memorable product language but technically imprecise.
- Fixed stages cannot dynamically re-plan around missing information.
- Reporter is invoked before Outreach in the initial request even though its marketing number is five.
- Only the experimental Researcher has model-selected tools.

## Interview Questions

??? question "What makes a component an autonomous agent?"
    **Short:** An autonomous agent normally selects actions or tools based on state and iterates toward a goal. A function that performs one predetermined call is better called an LLM-powered stage.

    **Detailed:** ARCHON’s production order is chosen by application code. The distinction prevents overstating dynamic planning and tool autonomy.

??? question "Why keep Outreach deterministic?"
    **Short:** Sending email is an external side effect, so deterministic policy and explicit approval are easier to audit.

    **Detailed:** The LLM writes content, but backend code controls whether the side effect is allowed and which adapter executes it.

??? question "When would an agent framework help?"
    **Short:** When plans are dynamic, dependencies vary, execution must resume, or tools are selected at runtime.

    **Detailed:** For ARCHON’s fixed MVP, a framework could add unnecessary abstraction; a durable workflow engine becomes valuable at production scale.

## Follow-up Questions

- Is a multi-stage pipeline always multi-agent?
- Which component owns shared state?
- How would you add dynamic re-planning without weakening safety?

## Claims to Avoid

!!! danger
    Avoid “five autonomous agents collaborate,” “agents negotiate,” and “the production Researcher autonomously calls tools.”

## Key Takeaways

- Five named components represent a mixture of AI and deterministic services.
- The route owns control flow and shared state.
- Honest classification is a strong interview signal.


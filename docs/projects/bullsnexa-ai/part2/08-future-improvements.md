# 08 · Future Improvements

> **Core question:** What would you change before offering BullsNexa to real customers?

## 45–60-second interview answer

> “For production, I would prioritize three things: security, durable workflows, and real-model evaluation. First, replace the shared demo login with individual identities, permissions and auditable approvals. Second, move to managed persistent storage with backups, migration tooling, and safe checkpoints so work can recover after failures. Third, run representative live-Claude evaluations and add centralized monitoring and alerting. Only after those foundations would I connect real advertising APIs and replace synthetic rules with approved company policies.”

## Production roadmap: prioritize foundations before new features

| Priority | Current MVP limitation | Proposed improvement | Benefit |
|---|---|---|---|
| P0 | Shared optional demo login | Real authentication and role-based authorization | Clear identities and least privilege |
| P0 | Synthetic policies | Owner-approved, versioned real policies and validation | Actual business relevance |
| P0 | Limited live-model tests | Representative evaluation suite, reviewed labels and thresholds | Quantified reliability |
| P0 | Local SQLite, no backup/migrations | Managed storage, migrations, backup/recovery drills | Durable operations |
| P1 | No durable end-to-end checkpoints | Persist checkpoints and idempotent resume semantics | Crash recovery |
| P1 | Basic counters and local traces | Centralized logs, metrics, traces and alerts | Diagnose production failures |
| P1 | Per-process fixed-window limiter | Shared/distributed rate limiting | Consistent protections across replicas |
| P1 | Operation timeouts only | Overall run deadline and safe cancellation semantics | Bounded end-to-end resource use |
| P2 | Plan only, no publishing | Secure ads-platform connectors with explicit approval | Controlled real-world actions |
| P2 | Equal split and synthetic plan advice | Data-supported budget recommendation, expert review | More useful planning |
| Conditional | Single agent and custom orchestrator | Framework/multi-agent only if justified | Avoid unnecessary complexity |

These are **recommendations for a hypothetical production version**, not existing features.

## First improvement — Authentication and auditable approvals

Today a reviewer name is a label; it does not prove who acted. Production requires real identity, role/tenant isolation, secure sessions, least-privilege access and an approval record connected to an authenticated user.

**Example:** a requester can submit a brief but only an authorized reviewer may approve an exceptional policy-related case. The system must enforce this on the **backend**, not only hide a button.

## Second improvement — Durable state and recovery

**Persistent storage** means important data survives process restarts and deployments.

**Checkpoint** means the workflow records completed steps and relevant state at safe boundaries.

**Recovery** means that after a crash it can continue safely without repeating non-idempotent side effects.

### Example

```text
Step 1: Validate campaign fields        ✓  saved checkpoint
Step 2: Search policy excerpts         ✓  saved checkpoint
Step 3: Evaluate readiness             ×  server restarts

After recovery:
Read validated state and step history
→ Resume from a safe boundary
→ Do not rerun dangerous actions blindly
```

**Interview version:** “If the server crashes, I want to continue safely from the last completed step instead of starting everything over.”

**Current limitation:** the documented MVP does **not** implement full durable pause/resume or an overall run deadline.

## Third improvement — Live evaluations and observability

Use a representative set of anonymized briefs with manually reviewed expected fields and decisions. Measure extraction accuracy, action/tool-selection accuracy, blocker detection, false positives, latency and cost. For difficult cases, human experts review whether conclusions are supported by policies.

Collect production logs, metrics and traces under strict data-minimization rules. Define alerts for error spikes, provider downtime, high latency or unexpected approval behavior.

**Important:** do not equate adding more logs with protecting privacy; sensitive content must still be redacted or excluded.

## Later — Publishing integrations

Meta/Google Ads integrations would require actual authorization, carefully scoped tokens, platform-specific validation, cost/side-effect controls, audit logs, user confirmation and idempotency. “Generate plan” is currently **not** equivalent to “publish campaign.”

## Later — Better campaign planning

An equal channel budget split is a documented **placeholder**. A real optimizer would need customer-specific history, objectives, constraints, campaign experimentation and expert validation. Without that evidence, avoid claims about best ROI or expected performance.

## Would LangGraph or a multi-agent system be necessary?

**Not automatically.** The justification would need to come from complexity: independent specialist tasks, parallel execution, complex dependencies, long-running approvals, durable state and a need to manage them across services. A bigger organization does not by itself require more agents.

## Interview follow-ups

??? question "What is your first production priority?"
    Strong identity/authorization and policy ownership, because without them the product should not control real campaigns or handle sensitive client data.

??? question "Would you move from SQLite to PostgreSQL?"
    I'd evaluate managed relational storage for backups, concurrent users, migrations and operational reliability. The migration should be driven by load and durability requirements, not by fashion.

??? question "What if Claude is unavailable?"
    Return a safe provider error, use narrow retries only for transient failures, and avoid inventing results. An optional offline demo provider is not a substitute for production AI quality.

??? question "Would you remove the human review step?"
    Only if evidence and business risk justify it. I'd start with measured extraction errors and risk tiers, not assume the model is trustworthy enough to remove review.

??? question "How would you measure business success?"
    Use a controlled pilot comparing review time, blocker detection, correction effort, false positives, and downstream rework against the current process.

## Three-sentence closing

> “BullsNexa deliberately focuses on a safe core workflow. Before production, I would strengthen identity, durability and real-model evaluation. Then I would expand into real policy ownership, carefully approved integrations and validated planning features.”

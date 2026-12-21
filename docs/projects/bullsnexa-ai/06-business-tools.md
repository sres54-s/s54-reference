# 06 · Business Tools & Deterministic Decision Engine

> **Learning goal:** know what each of the four tools does, how the backend keeps authority, and how the readiness decision differs from advisory plan quality.

## 6.1 Tool design, responsibilities, and contracts

A good tool does one domain-specific job with a narrow contract. It should return structured evidence rather than unpredictable prose. A tool contract defines allowed inputs, output types, errors, side effects, and ordering constraints.

| Tool | Output concept | Important restriction |
|---|---|---|
| `checkCampaignFields` | Missing/invalid fields | Reads trusted campaign state |
| `searchCampaignPolicies` | Relevant synthetic policy snippets | Limited to configured files and bounded query |
| `evaluateCampaignReadiness` | Deterministic score, risk, status | Final authority for readiness |
| `createLaunchPlan` | Eligible handoff plan | Must follow evaluation; no plan if blocked |

Do not confuse *action types* (`CALL_TOOL`, `ASK_USER`, `FINISH`, `REFUSE`) with the *business tools* themselves.

## 6.2 Tool implementation: TypeScript, Zod, errors

The model proposes an action, which is parsed with a strict schema. The tool registry checks whether the requested tool is allowed. The executor uses application-owned validated campaign state. Unlike broad generic tools, these four narrowly scoped operations cannot publish ads or make payments.

**Illustrative principle:**

```ts
function evaluateBudget(amount: number): { valid: boolean; reason?: string } {
  if (!Number.isFinite(amount) || amount <= 0) {
    return { valid: false, reason: 'Budget must be positive' };
  }
  return { valid: true };
}
```

This function is teaching code, not copied from the repository. It illustrates why `-500` can be syntactically valid but business-invalid.

## 6.3 Deterministic decisions and versioned rules

**Deterministic** means the same validated inputs, configuration version, and evaluation date yield the same result. The domain layer should not rely on model wording to decide readiness.

BullsNexa's published readiness breakdown totals 100 points:

| Dimension | Maximum |
|---|---:|
| Completeness | 40 |
| Budget | 20 |
| Policy compliance | 25 |
| Measurable objective | 15 |
| **Total** | **100** |

The score is **not** the only determinant of business status. A hard blocker can prevent launch even when other sections score well. Versioning lets future rule changes be attributed to a specific policy/rubric version.

## 6.4 Campaign validation, policy checks, and scoring

Potential required fields include objective, audience, budget, currency, channels, dates, country, category, and KPI. The exact schema must be confirmed against source files before adding any new assertion to public documentation.

**Typical paths:**

- **Missing required fields:** stop and ask for clarification; do not guess.
- **Invalid negative budget:** evaluation records a blocker; no launch plan.
- **High-budget or privacy-review trigger:** may result in `NEEDS_REVIEW` with approval required.
- **Valid brief:** may be `READY` with a handoff plan.

The policies in BullsNexa are synthetic demonstration files, **not** legal guidance or real company policy.

### Readiness score vs plan-quality score

Readiness asks **“Does this brief meet configured launch rules?”** Plan quality asks **“Does the generated plan look sensible under synthetic advisory heuristics?”** Plan quality does not change business status or approval. A technically complete campaign can be `READY` with a poor advisory quality score if its KPI target looks unrealistic.

The project’s plan uses an **equal split** across channels as a placeholder; the plan should never be described as an optimized advertising allocation.

## 6.5 Dependencies, security, and testing

Evaluation must happen before a final `FINISH`; plan creation must follow evaluation. The model cannot bypass ordering by asking to finish early. Test the policy and tool boundaries with expected outputs, including malicious attempts to force `READY`.

**Separate test types:** A unit test checks a pure readiness function; an integration test checks orchestrator -> tool -> domain result; a scripted agent evaluation checks action selection and workflow outcome.

## 6.6 Four-tool practical review

**Interview answer:**

> “I separated the workflow into four focused tools: check fields, search synthetic policies, evaluate readiness using deterministic rules, and create a launch plan when eligible. The model chooses which tool to propose, but the orchestrator validates ordering and the domain layer owns the score and final status.”

**Challenge:** For a negative-budget campaign, document the expected tool trace, the readiness outcome, handoff eligibility, and whether any plan should exist. Explain why the expected technical result may be `COMPLETED` while the business decision is `BLOCKED`.

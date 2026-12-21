# Reflection, Retry & Replanning

> **Study area:** PILOT AI → Interview for AI Developer  
> **Evidence:** Verified repository analysis unless explicitly labeled *proposed*.

## Quick Summary

Reflection in PILOT is a **deterministic evaluator**. Plan replacement is implemented and tested, but production replanning triggers from normal real-world failures are not broadly wired.

## Visual Guide

!!! info "Diagram status"
    This diagram is based on the repository review. Where improvement proposals appear, they are explicitly labeled. It does not imply unverified runtime behavior.

### Evaluator Outcomes — Verified Decision Categories

```mermaid
flowchart TD
 R[WorkerResult + state] --> E[Deterministic evaluator]
 E --> C[CONTINUE]
 E --> T[RETRY: transient failure]
 E --> U[ASK_USER: missing / choice]
 E --> F[FAIL: terminal / exhausted]
 E --> P[REPLAN: mechanism implemented]
 P --> N[Note: currently mainly test-hook triggered]
```


## 30-Second Interview Answer

!!! tip "Say this in an interview"
    “After executing a step, the evaluator returns a controlled decision: continue, retry, ask the user, fail, or replan. Retries address transient execution problems; clarification handles missing trusted input. The plan-replacement mechanism is implemented, but I would not describe autonomous replanning as fully demonstrated because its current trigger is mainly a test hook.”

## Technical Deep Dive

### Evaluator decision table

| Outcome | Meaning |
|---|---|
| `CONTINUE` | Step succeeded and workflow can proceed |
| `RETRY` | Potentially transient error; bounds apply |
| `ASK_USER` | Requires human information/choice |
| `FAIL` | Terminal or unsafe condition |
| `REPLAN` | Replace strategy/plan when explicitly triggered |

`ReflectionRecord` stores the decision, trace ID, step ID and iteration for later explanation.

### Retry versus replan

Retry a search on a temporary provider timeout if the plan remains valid. Replanning is appropriate when new evidence invalidates the *strategy*, not simply because one network request failed.

### Verified limitation

`replan_for_state()` clears retry state and replaces the active plan within a bounded count. But `REPLAN` originates primarily from `consume_stub_replan()` in the current evaluator, a test-oriented hook. Avoid saying the live system routinely rethinks plans autonomously after arbitrary tool failures.

### Reliability features

Timeouts, bounded provider retries/backoff, circuit breakers, per-turn budgets, spend caps, idempotency and limited mode when Claude is unavailable.

**Repository evidence:** `app/agent/reflection.py`, `replanning.py`, `app/core/retry.py`, `circuit_breaker.py`.

## Interview Questions & Answers

??? question "Is this an LLM reflection agent?"
    No. It is deterministic application logic.

??? question "When do you retry?"
    On eligible transient failures while preserving safety and bounded retries.

??? question "What is missing for full autonomous replanning?"
    Evidence-based production triggers and broad live evaluation.

## Follow-up Challenge

Explain how the relevant control works **in code**, which evidence supports it, and how you would improve it for a larger production system. Be explicit about what is already implemented versus proposed.

## Claims to Avoid

!!! warning "Do not overclaim"
    Avoid: “The agent uses an LLM critic after every step”; “Any failed tool automatically triggers a new plan.”

## Source Note

This chapter is derived from `PILOT_AI_Interview_Technical_Analysis.md; repository snapshot ac62c1e09e8ff52dadd50e8133001feeebb482a8 (2026-12-07)`. It summarizes an agent-generated repository review, not a new independent code audit or execution.

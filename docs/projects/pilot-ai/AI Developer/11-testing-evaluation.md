# Testing, Evaluations & Results

> **Study area:** PILOT AI → Interview for AI Developer  
> **Evidence:** Verified repository analysis unless explicitly labeled *proposed*.

## Quick Summary

Testing should distinguish deterministic code correctness from stochastic model behavior. PILOT includes unit/integration/workflow tests, agent evaluations and a regression gate, but this review did **not** independently reproduce the full suite.

## Visual Guide

!!! info "Diagram status"
    This diagram is based on the repository review. Where improvement proposals appear, they are explicitly labeled. It does not imply unverified runtime behavior.

### Testing Pyramid — Different Evidence Levels

```mermaid
flowchart TB
 UNIT[Unit: parsing, rules, coordinator]
 INT[Integration: adapters, database, API]
 WF[Workflow: multi-turn, approval, SSE]
 EVA[Agent eval: outcome, trajectory, safety]
 REG[Regression gate: selected eval cases]
 UNIT --> INT --> WF --> EVA --> REG
```


## 30-Second Interview Answer

!!! tip "Say this in an interview"
    “The repository contains a broad pytest suite with mocked LLM and flight providers, plus agent evaluations for outcomes, trajectories and safety. It documents 800 passing cases, while independent source inspection confirmed 88 test modules, 692 explicit test functions, 22 eval cases and a 14-case regression manifest. I would distinguish those documented results from a fresh verified run.”

## Technical Deep Dive

### Evidence table

| Measure | Source-inspected evidence |
|---|---|
| Test modules | 88 `test_*.py` files |
| Explicit test functions | 692 definitions |
| Parametrization declarations | 22 |
| Agent eval cases | 22 |
| Regression manifest | 14 cases |
| Documented pytest result | 800/800, not independently rerun |

The expanded pytest case total can exceed the explicit function total because parametrization yields multiple cases.

### Coverage layers

- **Unit:** parsing, validation, scheduling, permissions, budgets, retries and evaluation decisions.
- **Integration:** database state, adapters, MCP bridges, API and auth.
- **Workflow/API:** search, selection, pending approval, cancel/confirm, SSE and history.
- **Agent evaluations:** outcome correctness, trajectory discipline and safety properties.
- **Regression gate:** curated cases with explicit threshold criteria.

### A concrete interview test story

**Scenario:** The planner proposes a `create_booking` step. **Expectation:** Without user approval the coordinator records a pending approval, and no booking write occurs. Test both valid confirmation and cancellation, plus a malicious attempt to bypass permission.

### What is not established?

The reviewer could not run pytest without a separate PostgreSQL test database; fixture setup deliberately rejects unsafe database names. Docker and frontend browser E2E were not verified; no browser E2E framework was visible in the frontend package configuration. Live-model accuracy and real-provider contract behavior were not independently benchmarked.

**Repository evidence:** `tests/`, `evals/`, `tests/conftest.py`, `frontend/package.json`.

## Interview Questions & Answers

??? question "Did you personally rerun 800 tests during this review?"
    No. The repository documents 800/800 but this review was blocked by missing isolated test PostgreSQL.

??? question "What do agent evals assess?"
    Outcome, trajectory and safety, not only final text similarity.

??? question "How do you test dynamic agent behavior?"
    Mock nondeterministic components for deterministic rules, and run separate versioned live-model evaluations.

## Follow-up Challenge

Explain how the relevant control works **in code**, which evidence supports it, and how you would improve it for a larger production system. Be explicit about what is already implemented versus proposed.

## Claims to Avoid

!!! warning "Do not overclaim"
    Avoid: “800 tests were independently verified here”; “Mocked tests prove real-model quality.”

## Source Note

This chapter is derived from `PILOT_AI_Interview_Technical_Analysis.md; repository snapshot ac62c1e09e8ff52dadd50e8133001feeebb482a8 (2026-12-07)`. It summarizes an agent-generated repository review, not a new independent code audit or execution.

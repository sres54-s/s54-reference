# Dependency Graphs & Scheduling

> **Study area:** PILOT AI → Interview for AI Developer  
> **Evidence:** Verified repository analysis unless explicitly labeled *proposed*.

## Quick Summary

PILOT models dependencies with `depends_on`, but the current scheduler is **sequential**, not a parallel DAG runtime. Explicit cycle detection is not implemented.

## Visual Guide

!!! info "Diagram status"
    This diagram is based on the repository review. Where improvement proposals appear, they are explicitly labeled. It does not imply unverified runtime behavior.

### Dependency Graph — Current Sequential Scheduling

```mermaid
flowchart LR
 S[search_flights] --> V[validate_options]
 V --> B[create_booking]
 B --> A[Human approval]
 A --> W[Booking write]
 classDef note fill:#e8f0ff,stroke:#4673a8,color:#122f54;
 class S,V,B,A,W note;
```


## 30-Second Interview Answer

!!! tip "Say this in an interview"
    “Each plan step can list prerequisite step IDs. The coordinator scans for the first pending step whose dependencies are complete or skipped, then executes that step. The representation can express a graph, but the current flight workflows are mostly linear. I would add cycle detection and safe ready-set concurrency before treating it as a general DAG scheduler.”

## Technical Deep Dive

### What the scheduler actually does

`find_next_executable_step_index()` collects completed or skipped IDs, scans steps in list order and selects **one** pending step whose dependencies are satisfied.

```text
Step A: search_flights       depends_on=[]
Step B: validate_options    depends_on=[A]
Step C: create_booking      depends_on=[B]
```

### Important edge cases

- Duplicate IDs and references to nonexistent steps are rejected by the plan model.
- No explicit graph cycle check is present. A cycle can leave the scheduler with no executable step.
- Two independent READ steps could theoretically run concurrently, but **they do not in the current runtime**.
- WRITE steps must remain subject to permission, idempotency and approval constraints.

### Proposed scaling improvement

Validate the graph using DFS or Kahn's algorithm, compute the set of ready steps, and parallelize only side-effect-free operations under a bounded concurrency policy. Persist per-step transitions before adding distributed workers.

**Repository evidence:** `app/models/planning.py`, `app/agent/coordinator.py:33–51`.

## Interview Questions & Answers

??? question "Is PILOT a fully general DAG executor?"
    No. It represents dependencies, but executes sequentially and lacks explicit cycle detection.

??? question "How would you detect cycles?"
    Use DFS visiting states or Kahn topological sorting when validating the plan.

??? question "When is concurrency safe?"
    For independent, read-only actions after considering provider limits and shared state.

## Follow-up Challenge

Explain how the relevant control works **in code**, which evidence supports it, and how you would improve it for a larger production system. Be explicit about what is already implemented versus proposed.

## Claims to Avoid

!!! warning "Do not overclaim"
    Avoid: “It executes multiple dependency branches in parallel”; “The planner guarantees an acyclic graph.”

## Source Note

This chapter is derived from `PILOT_AI_Interview_Technical_Analysis.md; repository snapshot ac62c1e09e8ff52dadd50e8133001feeebb482a8 (2026-12-07)`. It summarizes an agent-generated repository review, not a new independent code audit or execution.

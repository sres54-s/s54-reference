# MCP & Tool Integration

> **Study area:** PILOT AI → Interview for AI Developer  
> **Evidence:** Verified repository analysis unless explicitly labeled *proposed*.

## Quick Summary

PILOT supports both direct Python tools and Model Context Protocol (MCP) behind a shared adapter. MCP adds a protocol/process boundary, not additional authorization by itself.

## Visual Guide

!!! info "Diagram status"
    This diagram is based on the repository review. Where improvement proposals appear, they are explicitly labeled. It does not imply unverified runtime behavior.

### Tool Adapter — Direct and MCP Are Alternatives

```mermaid
flowchart TD
 W[Domain worker] --> IF[ToolAdapter contract]
 IF --> MODE{TOOLS_MODE}
 MODE -->|Direct| D[DirectToolAdapter]
 MODE -->|MCP| M[McpToolAdapter]
 D --> S[Python domain services]
 M --> C[MCP client over stdio]
 C --> SRV[MCP tool servers]
 S --> P[Mock / provider integration]
 SRV --> P
 P --> R[Validated domain result]
 R --> W
```


## 30-Second Interview Answer

!!! tip "Say this in an interview"
    “Workers call a stable ToolAdapter interface. In direct mode, the adapter invokes Python services in-process. In MCP mode, a client communicates with tool servers over stdio and validates returned payloads. That makes the tool boundary interchangeable, though MCP adds subprocess and serialization overhead.”

## Technical Deep Dive

### Architecture

```mermaid
flowchart LR
   W[Worker] --> I[ToolAdapter contract]
   I --> D[DirectToolAdapter]
   I --> M[McpToolAdapter]
   D --> S[Python services]
   M --> C[MCP Client]
   C --> P[stdio MCP servers]
```

### Actual behavior

- `DirectToolAdapter` invokes local Python flight/booking services.
- `McpToolAdapter` uses `McpClient` with tool invocation and timeout behavior.
- The MCP path lists tools/prompts/resources and validates shapes returned from servers.
- An in-process MCP client exists for local/testing scenarios.
- `validate_options` is still local within the remote MCP client; MCP mode is not an entirely remote path.

### Decision table

| Direct tools | MCP tools |
|---|---|
| Lower operational overhead for a single service | Standardized tool interaction across processes |
| Easier local debugging | May improve reuse and isolation |
| Tighter coupling to Python code | Adds startup/serialization/timeout failure paths |

Authorization is still enforced by backend READ/WRITE rules and human approval.

**Repository evidence:** `app/tools/adapters/`, `app/mcp/client.py`, `stdio_transport.py`, `worker_bridge.py`.

## Interview Questions & Answers

??? question "Why use MCP if direct calls work?"
    It demonstrates a standardized tool boundary and can support reusable independently managed tool servers.

??? question "Is MCP always better?"
    No; for a small monolith direct calls are often simpler.

??? question "Does MCP authorize a booking?"
    No. Backend permissions and the approval endpoint do.

## Follow-up Challenge

Explain how the relevant control works **in code**, which evidence supports it, and how you would improve it for a larger production system. Be explicit about what is already implemented versus proposed.

## Claims to Avoid

!!! warning "Do not overclaim"
    Avoid: “Every tool is remotely executed over MCP”; “MCP is the security layer.”

## Source Note

This chapter is derived from `PILOT_AI_Interview_Technical_Analysis.md; repository snapshot ac62c1e09e8ff52dadd50e8133001feeebb482a8 (2026-12-07)`. It summarizes an agent-generated repository review, not a new independent code audit or execution.

# Agent Harness v1 Overview

Pico is a small local coding-agent runtime. The harness turns one user request into a bounded loop of prompt construction, model completion, structured tool execution, state persistence, and final reporting.

## Agent Harness v1

The runtime is centered on `Pico.ask()`:

1. Record the user request in the session history.
2. Create a `TaskState` for the current run.
3. Build a prompt from the stable prefix, workspace snapshot, memory, relevant memory, transcript, checkpoint state, and current request.
4. Ask the configured model client for one action.
5. Parse the model response as either a structured tool call, a retry notice, or a final answer.
6. Execute approved tools through the runtime gate.
7. Persist tool results, task state, trace events, memory updates, and checkpoints.
8. Return the final answer or a bounded stop reason.

## Runtime boundaries

The model never calls Python functions directly. It must request one of the registered tools in `pico/tools.py`. The runtime validates the request before any side effect can happen.

Risky tools include shell execution and file writes. They are controlled by the configured approval policy and the workspace path resolver.

## State and audit trail

The harness separates recoverable session state from run audit artifacts:

- Sessions live under `.pico/sessions/` and store history, memory, checkpoints, and resume state.
- Runs live under `.pico/runs/<run_id>/` and store `task_state.json`, `trace.jsonl`, and `report.json`.

The task state records status, attempts, tool step count, last tool, stop reason, final answer, and checkpoint id.

## Recovery model

Checkpoints capture the current goal, completed work, blockers, next step, key files, file freshness, and runtime identity. On resume, Pico classifies the checkpoint as full-valid, partial-stale, workspace-mismatch, schema-mismatch, or no-checkpoint.

This keeps resume behavior explicit: the agent can continue from a known task state while also detecting stale file summaries or runtime changes.

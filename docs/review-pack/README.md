# Pico Review Pack

This review pack collects the public materials that help reviewers understand the Pico agent runtime without reading every source file first.

## Project pitch

Pico is a local coding-agent runtime for code repositories. It demonstrates how to connect model providers, structured tool calls, workspace-safe file operations, prompt context budgeting, memory, checkpoints, and deterministic benchmark evidence in one compact Python project.

## Architecture map

- CLI and configuration: `pico/cli.py`, `pico/config.py`
- Agent runtime loop: `pico/runtime.py`
- Tool registry and tool implementations: `pico/tools.py`
- Model provider adapters: `pico/models.py`
- Prompt context budgeting: `pico/context_manager.py`
- Working and durable memory: `pico/memory.py`
- Run artifacts and task state: `pico/run_store.py`, `pico/task_state.py`
- Benchmark harness and metrics: `pico/evaluator.py`, `pico/metrics.py`

## Review focus

- The model can only request structured `<tool>` calls or return a `<final>` answer.
- Risky tools are checked through a shared runtime gate before execution.
- File paths are resolved under the workspace root to prevent path escapes.
- Prompt context is assembled from workspace facts, memory, relevant notes, history, and the current request.
- Each run writes local audit artifacts under `.pico/runs/<run_id>/`.

## Benchmark evidence

The benchmark harness in `pico/evaluator.py` runs fixed tasks from `benchmarks/coding_tasks.json` against copied fixture repositories. It uses scripted model outputs to test runtime behavior deterministically, then verifies each result with a command-line verifier.

The benchmark is intended to validate the agent harness contract rather than the raw intelligence of a model provider.

## Sample run artifact list

Each completed run writes these local files under `.pico/runs/<run_id>/`:

- `task_state.json`
- `trace.jsonl`
- `report.json`

## Local-only artifacts

The following are intentionally ignored by Git:

- `.env`
- `.pico/`
- `.pytest_cache/`
- `__pycache__/`
- `artifacts/`
- temporary benchmark workspace copies such as `readme_intro_locked/`

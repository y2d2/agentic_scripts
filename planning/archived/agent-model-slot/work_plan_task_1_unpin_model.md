# Task Plan: Unpin agent model — config, code, tests, docs

**Task:** #1    **Session dir:** `planning/agent-model-slot/`    **Result file:** `lightweight_dev_task_1_unpin_model.md`

## Objective

The repo's `config/workflows.yaml` sets `agent.model: llama-cpp/Qwen3.8-27B`, which `AgentRunner.build_command` passes as `--model` on every `opencode run` — overriding each agent's global-config model binding (`"llama-cpp/{file:active-model.txt}"` → the `active-model.txt` slot, currently `qwen38-flash-next-q3`). Change the live value to `null` (supported end-to-end: validation accepts null, `build_command` omits `--model` when None) and sync the two stale docstrings, the test fixture, and the README so the repo no longer pins any fleet model name.

## Context

- Work in `/workspace/Python/agentic_scripts` on branch `feature/roadmap-dev-workflow` (already checked out, clean vs origin).
- Global OpenCode config (`~/.config/opencode/opencode.jsonc` + `active-model.txt`) is already correct — **do not touch it**. It resolves the agent-entry model per fresh `opencode run --standalone` process; precedence CLI `--model` > agent entry > global `model` (probe-verified v2.3.2).
- `uv` project: run tests with `uv run pytest`, lint with `uv run ruff check .`.
- Do NOT stage or commit anything under `planning/` (pre-existing untracked artifacts of other plans belong to this commit's exclusion list).

## Tasks

### Task 1: Unpin model + sync references

- **Files:**
  - `config/workflows.yaml` (modify)
  - `src/agentic_scripts/agent.py` (modify — docstring only)
  - `src/agentic_scripts/config.py` (modify — docstring only)
  - `tests/test_agent.py` (modify)
  - `README.md` (modify)

- **Do:**
  1. `config/workflows.yaml` line 12: change
     `  model: llama-cpp/Qwen3.8-27B   # string or null; null = agent's own frontmatter model`
     to
     `  model: null   # string or null; null = each agent's model from the global OpenCode config (opencode.jsonc agent entry -> active-model.txt slot); a string pins every dispatched run to that model`
  2. `config/workflows.yaml` line 14 (`timeout_minutes`): keep the value `180`; update its trailing comment to
     `# per-workflow hard timeout for the agent run (sized for local Qwen3.8-27B runs of 47-140 min; the active slot model may run faster)`
  3. `src/agentic_scripts/agent.py` — `AgentRunner.build_command` docstring **Example** block (around L151-154): remove the `--model llama-cpp/Qwen3.8-27B` tokens from the example argv so it matches the new default config (`model=None`):
     `['opencode', 'run', '--standalone', '--agent', 'noop', '--format', 'json', '--auto', 'hi']`
     Keep the `Returns` text as-is (it already says `--model` is appended only when set). No functional code change.
  4. `src/agentic_scripts/config.py` — `Agent.model` field docstring (around L136-137): replace the phrase "or None to use the agent's own frontmatter model" with "or None to let each agent use the model bound to it in the global OpenCode config (its opencode.jsonc agent entry, i.e. the active-model.txt slot)". Keep surrounding wording/style; the validation logic (L410-412) already accepts null — do not change it.
  5. `tests/test_agent.py` line 127 (fixture `config`): change `model="llama-cpp/Qwen3.8-27B"` to `model="acme/test-model"` — a neutral, fleet-independent value. The argv assertions reference `config.agent.model` (L193) and `test_build_command_minimal` already covers `model=None` via `replace()`, so no assertion changes are needed.
  6. `README.md` — "### Agent section" (around L75-78): rewrite the paragraph so it reads (adapt wording minimally): `agent.model` — model string passed as `--model` to every dispatched agent run, or `null` (default) to let each agent follow its model binding in the global OpenCode config (`~/.config/opencode/opencode.jsonc` agent entry, i.e. the `active-model.txt` model slot — flip the slot to move the whole fleet). `agent.steps` — the `steps` cap is the sanctioned stop-and-report budget knob (OpenCode has no native token budget). Remove the old wording that implied `steps` mirrors frontmatter if present, but do not restructure the section.

- **Notes:**
  - After edits, grep must show **zero** remaining `Qwen3.8-27B` (case-sensitive) occurrences in `config/` and `src/` (planning/, logs/, state/, sandbox/ are out of scope — leave them).
  - Smoke tests copy the shipped config to tmp (`tests/smoke/test_smoke_oc_todo.py::SHIPPED_CONFIG` + `_write_config`, mail isolation via the autouse `_isolate_mail_env` fixture); with `model: null` and hermetic env they still must not dispatch a live agent. If any smoke test appears to hang on a real `opencode run`, kill it and report as a blocker — do not modify smoke isolation in this task.
  - Commit exactly the five files listed, then push.

- **Acceptance:**
  1. `config/workflows.yaml` → `agent.model: null` (comment updated per Do step 1) and the timeout comment updated per Do step 2; file still loads: `uv run python -c "from pathlib import Path; from agentic_scripts.config import load_config; c=load_config(Path('config/workflows.yaml')); assert c.agent.model is None; print('OK')"`.
  2. `uv run pytest` — full suite green, including `tests/test_agent.py` and `tests/smoke/` (no live agent dispatch).
  3. `uv run ruff check .` — clean.
  4. `grep -rn 'Qwen3.8-27B' config/ src/` returns no matches.
  5. `uv run python - <<'PY' ...` equivalent of `build_command` spot-check: with the shipped config, the argv for a dummy dispatch contains no `--model` token (run `build_command(agent="oc-todo-resolver", brief="b", work_dir=Path("/tmp"))` and assert). *(This is a unit-style check, NOT a live agent run.)*
  6. One commit pushed to `feature/roadmap-dev-workflow`, message prefixed `OC:` (e.g. `OC: agent.model=null — agents follow global active-model slot`), containing ONLY the five listed files (verify with `git show --stat`).

## Out of Scope

- Edits to `~/.config/opencode/` (any file).
- Any live `opencode run` dispatch (that is Task 2).
- Changing `timeout_minutes` value, `max_steps`, or any other config key.
- `planning/` files, agent `.md` frontmatter, smoke-isolation rework.

## Notes

- [Research] `{file:active-model.txt}` resolves at config load in every fresh `--standalone` process; precedence CLI `--model` > agent-entry model > global `model` — `/workspace/Research/ai-agent-workflow/opencode-2x-run-headless.md` findings 8-10 (probe-verified 2026-11-28).
- [Fact] `load_config` validation already permits `model: null` (`src/agentic_scripts/config.py` L410-412).
- Never `git add -A` — stage the five paths explicitly.

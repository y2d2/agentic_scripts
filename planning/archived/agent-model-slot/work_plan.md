# Work Plan: Decouple agent model from repo config (use active-model slot)

**Purpose:** Stop `agentic_scripts` from pinning dispatched agents to `llama-cpp/Qwen3.8-27B`; make every headless agent run (mail-keeper, oc-todo-resolver) follow the fleet-wide model slot in the global OpenCode setup.

## Objective

`config/workflows.yaml → agent.model: llama-cpp/Qwen3.8-27B` is passed as `--model` on every `opencode run`, which overrides (CLI flag > agent-entry model > global model, probe-verified v2.3.2) the per-agent binding `"model": "llama-cpp/{file:active-model.txt}"` in `~/.config/opencode/opencode.jsonc`. End state: `agent.model: null` in the repo config so `AgentRunner` omits `--model` and every dispatch resolves to the active slot (`active-model.txt` → currently `qwen38-flash-next-q3`); docstrings/tests/README synced; one live dispatch proves the resolved model is the slot model.

## Context

- **Setup (read-only here):** `/root/.config/opencode/opencode.jsonc` defines `agent.mail-keeper` and `agent.oc-todo-resolver` with `"model": "llama-cpp/{file:active-model.txt}"`; `active-model.txt` = `qwen38-flash-next-q3`. No task edits the global config — it is already correct.
- **Repo:** `/workspace/Python/agentic_scripts`, branch `feature/roadmap-dev-workflow` (clean vs origin; `planning/mail-keeper-pruning/` holds pre-existing untracked artifacts — leave them, never stage them).
- **Mechanism (research-verified):** `AgentRunner.build_command` (`src/agentic_scripts/agent.py` L157-173) appends `--model <value>` only when `config.agent.model is not None`; `load_config` validation (`src/agentic_scripts/config.py` L410-412) already accepts `model: null`. A fresh `opencode run --standalone` process re-reads config and resolves `{file:active-model.txt}` at load; agent-entry model beats the global `model` key when no CLI flag is given (4-case live probe 2026-11-28, cache: `/workspace/Research/ai-agent-workflow/opencode-2x-run-headless.md` findings 8-10).
- **Model-of-record for verification:** the NDJSON `--format json` stream carries **no** model field; the authoritative record is the assistant message's `data.model` in `~/.local/share/opencode/opencode.db` (`session_message` table, keyed by the NDJSON `sessionID`). `session_v2.model` is NULL unless the model was explicit — do not use it.

## Tasks

### Task 1: Unpin model in repo config + sync code, tests, docs
- **Files:** `config/workflows.yaml`, `src/agentic_scripts/agent.py`, `src/agentic_scripts/config.py`, `tests/test_agent.py`, `README.md` (all modify)
- **Depends on:** none
- **Acceptance (summary):** `config/workflows.yaml` has `model: null` with a corrected comment; no hardcoded fleet model strings left in live `config/` or code docstrings; `uv run pytest` fully green (smoke suite is hermetic — no live agent dispatch); `ruff check .` clean; single `OC:`-prefixed commit pushed to `feature/roadmap-dev-workflow` excluding planning artifacts.
- **Full spec:** `work_plan_task_1_unpin_model.md`

### Task 2: Live end-to-end proof the dispatch resolves to the slot model (depends on #1)
- **Files:** throwaway script + artifacts under `/tmp/opencode/` only — **no repo files, no commit**
- **Acceptance (summary):** a dispatch through the real `load_config` + `AgentRunner` path (agent `oc-todo-resolver`, trivial prompt, throwaway work dir) has no `--model` in its argv, and `opencode.db` records the assistant `data.model` as `qwen38-flash-next-q3`; PASS/FAIL recorded in `lightweight_dev_task_2_live_verify.md`.
- **Full spec:** `work_plan_task_2_live_verify.md`

## Out of Scope

- Any edit to `/root/.config/opencode/` (agents, jsonc, slot file) — already slot-driven and correct.
- `timeout_minutes` tuning for flash runtimes (180 min remains a safe ceiling; comment updated only).
- Agent `.md` frontmatter (already carries no `model`, per agent-config-pattern).
- The unrelated `planning/mail-keeper-pruning/` untracked artifacts (leave untouched).
- Mail/vault side effects — live verification uses oc-todo-resolver only, no mail access.

## Notes

- [Research] Precedence CLI `--model` > agent-entry model > global `model`; `{file:active-model.txt}` substituted at config load by every fresh `--standalone` process — live-verified 4 cases on v2.3.2 (2026-11-28): `/workspace/Research/ai-agent-workflow/opencode-2x-run-headless.md` findings 8-10.
- [Fact] `qwen38-flash-next-q3` is text-only; fine for oc-todo-resolver and mail triage (no vision in their flows).
- [Risk] Flash may take ~20 min to cold-load on the 203 router if evicted — acceptable; it is currently resident (interactive sessions use it).
- [Assumption] Full `uv run pytest` green after the change: the previously-noted smoke `tmp_path` pollution hazard was addressed by the hermetic-mail-env plan (`planning/smoke-test-mail-isolation/` shipped); if the hazard resurfaces, report it as a blocker rather than editing smoke isolation in-task.
- Git: commit only the five files named in Task 1; `OC:` prefix; push to current branch (`feature/roadmap-dev-workflow`).

# Task Plan: Live proof — headless dispatch follows active-model slot

**Task:** #2    **Session dir:** `planning/agent-model-slot/`    **Result file:** `lightweight_dev_task_2_live_verify.md`

## Objective

Prove end-to-end (no repo changes) that after Task 1 (`config/workflows.yaml → agent.model: null`), a dispatch through the **production code path** (`load_config` → `AgentRunner.run`) of `oc-todo-resolver` with no `--model` flag actually runs on the global model slot's model — `llama-cpp/qwen38-flash-next-q3` — not `Qwen3.8-27B` and not the global fallback `Qwen3-Coder-Next-Q4_K_M`.

## Context

- Work in `/workspace/Python/agentic_scripts` (Task 1 is committed; `config/workflows.yaml` now has `agent.model: null`). **Create no files in the repo and commit nothing** — all scratch lives under `/tmp/opencode/model-slot-check/`.
- Verified facts to rely on (do not re-research): OpenCode 2.x (v2.3.2) model precedence is CLI `--model` > agent-entry model (`"llama-cpp/{file:active-model.txt}"` in `~/.config/opencode/opencode.jsonc`, substituted at config load by each fresh `opencode run --standalone` process) > global `model`. The `--format json` NDJSON stream carries **no model field** anywhere; the authoritative record of the actually-used model is the **assistant message's `data.model`** in `~/.local/share/opencode/opencode.db` (`session_message` table), queryable by the `sessionID` present in the NDJSON events. `session_v2.model` is NULL unless the model was explicit — ignore it. Source: `/workspace/Research/ai-agent-workflow/opencode-2x-run-headless.md` findings 8-10.
- The slot file is `/root/.config/opencode/active-model.txt` (currently one line: `qwen38-flash-next-q3`). Flash is currently resident on the 203 router; if the run is unusually slow, a cold model load (~20 min) is the likely cause — wait, don't kill before ~25 min.

## Tasks

### Task 1: Live dispatch + model-of-record check

- **Files (all under `/tmp/opencode/model-slot-check/`, throwaway):**
  - `check.py` (create) — verification script
  - `ndjson.out` (create) — captured agent stdout
  - `db-copy/` (create) — copy of the opencode database for read-only querying

- **Do:**
  1. `mkdir -p /tmp/opencode/model-slot-check /tmp/opencode/model-slot-check/work && cd /workspace/Python/agentic_scripts`.
  2. Write `/tmp/opencode/model-slot-check/check.py`:
     - `sys.path.insert(0, "/workspace/Python/agentic_scripts/src")`; `from pathlib import Path`; `from agentic_scripts.config import load_config`; `from agentic_scripts.agent import AgentRunner`.
     - `cfg = load_config(Path("/workspace/Python/agentic_scripts/config/workflows.yaml"))`; assert `cfg.agent.model is None`.
     - `runner = AgentRunner(config=cfg)`.
     - `cmd = runner.build_command(agent="oc-todo-resolver", brief="ping", work_dir=Path("/tmp/opencode/model-slot-check/work"))`; assert `"--model"` not in `cmd` — **FAIL with the argv printed if it is**.
     - `result = runner.run(agent="oc-todo-resolver", brief="Reply with exactly PONG and nothing else. Do not use any tools. This is a model-binding smoke check.", work_dir=Path("/tmp/opencode/model-slot-check/work"))`.
     - Dump `result.exit_code`, `result.status`, `result.final_text`, and every event's `sessionID` to stdout.
  3. Run it (allow up to ~25 min for a possible cold model load): `uv run python /tmp/opencode/model-slot-check/check.py | tee /tmp/opencode/model-slot-check/ndjson.out`. (Use `timeout 1500 uv run ...` to bound it.)
  4. Extract the `sessionID` from `ndjson.out` (any NDJSON event carries it).
  5. Copy the database to avoid write-locking the live one: `cp ~/.local/share/opencode/opencode.db* /tmp/opencode/model-slot-check/db-copy/` (includes `-wal`/`-shm` if present).
  6. Query (read-only, on the copy): find the assistant message row for that `sessionID` in the `session_message` table and print its `model` — e.g. `sqlite3 /tmp/opencode/model-slot-check/db-copy/opencode.db "SELECT json_extract(data,'\$.model') FROM session_message WHERE session_id='<SESSION_ID>';"` — adapt column/table names if the schema differs (`sqlite3 ... ".schema session_message"` to discover; the model lives in the message `data` JSON per research).
  7. **PASS condition:** the assistant message's model equals/contains `qwen38-flash-next-q3`. Also record `result.final_text` (should be `PONG` — content is informational only, NOT the pass criterion) and that argv had no `--model`.
  8. Optional corroboration (record if works, never a fail condition): `curl -s "http://192.168.122.203:8081/slots?model=qwen38-flash-next-q3"`.
  9. Clean up: delete `/tmp/opencode/model-slot-check/` (after capturing all findings into the result report).

- **Notes:**
  - `runner.run` sets `cwd=work_dir` and `PWD` itself; the empty non-git `work/` dir is intentional — the trivial prompt should make oc-todo-resolver just answer; its instruction-following quirks are irrelevant, the model-of-record is what's under test.
  - Never open the live `opencode.db` read-write; always query the copy.
  - If the dispatch fails with an error event (e.g. provider/model resolution error), capture the full `error.message` — that itself would be the FAIL evidence.

- **Acceptance:**
  1. Built argv contains no `--model` (asserted + recorded).
  2. The dispatch completes (exit 0, `status="ok"`) and a `sessionID` was captured.
  3. `session_message` `data.model` for that session contains `qwen38-flash-next-q3` — record the exact string.
  4. Result report `lightweight_dev_task_2_live_verify.md` written in the session dir with the verdict PASS/FAIL, the argv, the final text, the sessionID, the recorded model string, and (if any) router corroboration.
  5. Repo working tree unchanged (`git status --porcelain` shows nothing new under `config/ src/ tests/`).

## Out of Scope

- Any repo file edit or commit.
- mail-keeper dispatch (mail/vault side effects — forbidden here).
- Changing the slot, the jsonc, or `timeout_minutes`.
- Re-running the unit test suite (Task 1 already gated it).

## Notes

- [Research] Model-of-record + precedence: `/workspace/Research/ai-agent-workflow/opencode-2x-run-headless.md` findings 8-10 (probe-verified 2026-11-28, v2.3.2).
- [Risk] Cold flash load on the 203 router can take ~20 min → bound the run with `timeout 1500`, don't abort early.
- [Assumption] `sqlite3` CLI is available (probe: `command -v sqlite3`; if absent, use Python's stdlib `sqlite3` module on the db copy instead).

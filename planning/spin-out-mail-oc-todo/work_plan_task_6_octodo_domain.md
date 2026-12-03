# Task Plan: oc-todo — workflow enablement + tests + README (Task 6)

**Purpose:** Finish the standalone `oc-todo` repo: un-stage the oc-todo test suite, enable the
workflow in the shipped config, and write the full README.

## Objective

In the existing repo `/workspace/Python/oc-todo` (branch `main`; Task 5 already delivered the
filtered history, the `src/oc_todo/` layout with `git.py`/`github.py`, the core, and the staged
`migrated_*` test files), make the repo's full test suite pass end-to-end: the oc-todo workflow
(`src/oc_todo/workflows/oc_todo.py`) is importable, so (1) the 3 staged test files are renamed
back to their `test_*` names, (2) the shipped `config/workflows.yaml` flips
`oc-todo: enabled` from `false` to `true`, and (3) `README.md` replaces the stub with the full
standalone documentation. (No new entry point — `oc-todo` is the only CLI and is already
declared in Task 5.)

## Context

- Repo: `/workspace/Python/oc-todo` (created by Task 5). Parent
  `/workspace/Python/agentic_scripts` is READ-ONLY reference (HEAD `485c686`).
- Why this works: Task 5 left `enabled: false` to keep the scaffold suite scope tight; the
  workflow module is importable (its `oc_todo.git`/`oc_todo.github` imports resolved in Task 5's
  restructure), so the config loader's import check now passes and the entry can be enabled.
  The 3 staged test files were already import-renamed to `oc_todo.*` in Task 5 — un-staging is
  a pure rename-back, no content edits.
- **Rename rule (recap):** `agentic_scripts` → `oc_todo` (underscore) in code;
  `agentic-scripts` → `oc-todo` (hyphen CLI) in shell/docs.
- **Commit conventions:** `OC:` prefix; **no push** (Task 7 pushes); no destructive git
  operations; do not modify the parent repo.
- **Hermeticity:** verification is the pytest suite only (hermetic — tmp workspaces, local
  fixture repos via the `repo_urls` seam, no real GitHub API, no real `opencode`). No live
  runs, no cron, no state, no PRs.

## Tasks

### Task 6a: Un-stage tests, enable workflow
- **Files:** `tests/test_oc_todo.py` + `tests/test_oc_todo_pipeline.py` (rename back from
  `tests/migrated_test_oc_todo*.py`), `tests/smoke/test_smoke_oc_todo.py` (rename back from
  `tests/smoke/migrated_test_smoke_oc_todo.py`), `config/workflows.yaml`, `uv.lock` (regen).
- **Do:**
  1. `cd /workspace/Python/oc-todo && git mv tests/migrated_test_oc_todo.py tests/test_oc_todo.py`
     `git mv tests/migrated_test_oc_todo_pipeline.py tests/test_oc_todo_pipeline.py`
     `git mv tests/smoke/migrated_test_smoke_oc_todo.py tests/smoke/test_smoke_oc_todo.py`
  2. `config/workflows.yaml`: `oc-todo: enabled: false` → `enabled: true` (update any
     "flipped in Task 6" comment to reflect the final state).
  3. `uv sync --extra dev`
  4. `uv run pytest -q` → **full suite green**: 14 test modules — the 10 core unit modules
     (incl. `test_git`, `test_github`) + 2 oc-todo modules + 2 smoke modules
     (`test_smoke_base`, `test_smoke_oc_todo`). If an oc-todo test fails, diagnose: it must be
     a relocation issue (rename, path, config), not a behavior change — fix the relocation;
     never weaken or skip a test. Report anything non-mechanical as a Blocker.
  5. `uv run oc-todo --help` → usage text, exit 0.
  6. `uv run ruff check src tests` → no findings (fix pure rename artifacts; report anything
     pre-existing as a Note).
- **Acceptance:**
  1. `uv run pytest -q` → 0 failures, 0 errors, 0 skipped.
  2. `config/workflows.yaml` shows `oc-todo: enabled: true`;
     `grep -rn "agentic_scripts\|migrated_" src/ tests/` → no matches.
  3. `git status` clean after the commit (step 2 below).

### Task 6b: Full README
- **Files:** `README.md` (replace stub)
- **Do:** Write the standalone README, adapted from the parent's README (READ-ONLY source of
  truth) — structure:
  1. Title + one-line purpose: standalone oc-todo workflow (idle-gated, quiet-window,
     lock-protected; resolves `OC-todo:` markers in configured repos into reviewable PRs)
     spun out of `agentic_scripts` (2026-12-03).
  2. **Status banner (load-bearing for the deferred cutover):** NOT YET ENABLED — no cron
     entry, `oc_todo.repos` is empty (no-op until the operator adds repos), no state yet.
     Enable per `agentic_scripts` `planning/spin-out-mail-oc-todo/cutover_checklist.md`.
  3. Setup: `git clone … && bash scripts/setup.sh` (idempotent; what it does — adapted from
     the parent's setup section; not yet run).
  4. Configuration: the `config/workflows.yaml` sections (machine/agent/paths + the
     `oc_todo` table: repos / max_todos_per_repo / test_commands / repo_urls) — from the
     parent README.
  5. Environment variables: the `GITHUB_PAT` note (required when repos are configured).
  6. Running: `uv run oc-todo run [--force] [--verbose] [--config PATH]`, exit-code contract.
  7. OC-todo workflow section: how a run works (clone-or-fetch → per-branch `git grep` scan →
     state diff → per-todo worktree → agent → `OC:` commit → push fresh `oc-todo/<id>` branch →
     PR → state persist), idempotency (state + existing-PR check; unknown PR state = skip+note),
     keep-instruction, operator commands, where outputs live (PRs, clones under
     `sandbox/oc-todo/clones/`, transient worktrees, `state/oc-todo.json` v1 schema),
     guardrails (fresh-branch-only pushes, caps, per-todo failure → `failed` state,
     API-outage guardrail, agent Blockers gate, one PR per todo, no auto-merge) — adapted
     verbatim where it still holds, names renamed (`oc-todo`, `oc_todo`).
  8. Smoke test: `uv run pytest tests/smoke/ -v` (hermetic).
  9. Provenance note: spun out of `agentic_scripts` on 2026-12-03; oc-todo file history
     preserved via `git filter-repo`; the agent lives in the global OpenCode config
     (`~/.config/opencode/agents/oc-todo-resolver.md` + `skills/oc-todo-resolver/`).
- **Acceptance:**
  1. README contains the status banner and no stale `agentic_scripts`/`agentic-scripts`
     references.
  2. All references use the new names (`oc-todo` CLI, `oc_todo` package).
  3. `git status` clean after commit.

### Commit
- **Do:** `git add -A && git commit -m "OC: Enable oc-todo workflow, tests, README"` — then
  STOP (no push; Task 7 pushes).
- **Acceptance:**
  1. `git log --oneline -3` = [this commit, Task 5 restructure commit, filtered history…] —
     two new commits on top of the filtered history, `main` branch.
  2. `git status` fully clean.

## Out of Scope

- Pushing (Task 7); any live run beyond `--help`; any PR opening (the suite is hermetic — local
  fixture repos only); cron/shim/state changes (deferred cutover); any behavior change to the
  moved code; any change to the parent repo.

## Notes

- The oc-todo workflow's live behavior (scan across all branches, one PR per todo, no
  auto-merge, guardrails) is inherited unchanged from the parent — do not "improve" it while
  relocating.
- If `uv run pytest` collects a different test count than expected (14 test modules: 10 core
  unit + 2 oc-todo + 2 smoke), report the actual collected list in the result report before
  committing.

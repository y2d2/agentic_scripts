# dev Output — Task: oc-todo enablement + tests + README

**Task:** #6    **Session:** ses_dc4a8d0d8ffe4nXuwuGq141KaM    **Date:** 2026-12-03

## Summary

Completed the standalone `oc-todo` repo (`/workspace/Python/oc-todo`, branch `main`) in one commit
(`OC: Enable oc-todo workflow, tests, README`; **not pushed** — Task 7 owns that):

1. **Un-staged the test suite** — `git mv` rename-back of the 3 staged files to `test_*` names
   (two pure 100%-identical renames; the smoke file additionally needed the relocation retarget below).
2. **Enabled the workflow** — `config/workflows.yaml` `oc-todo: enabled: false → true` (comment
   updated to final state). The config loader's import check passes; the suite confirms it.
3. **Full README** — replaced the 23-line stub with the standalone README per the spec's 9-item
   structure (title/purpose, NOT-YET-ENABLED status banner, setup, configuration, env vars,
   running + exit-code contract, full OC-todo workflow section, smoke test, provenance).
4. **Full hermetic suite green** — 162 passed, 0 failed, 0 errors, 0 skipped; **14 test modules**
   (10 core unit incl. `test_git`/`test_github` + 2 oc-todo + 2 smoke), exactly as the plan expected.

**⚠ Relocation retarget (one test file, reviewed-judgment, flagged for orchestrator review):** the
dispatch note anticipated "no test edits needed" (true for `test_config.py`, done by Task 5), but the
migrated `tests/smoke/test_smoke_oc_todo.py` still carried **parent-repo mail-keeper artifacts**: an
autouse `_isolate_mail_env` fixture (points `MAIL_*` env at nonexistent tmp paths to keep a LIVE
mail-keeper from running) and an assertion `assert "WORKFLOW mail-keeper status=skipped" in log_text`.
That workflow is **deliberately absent from this repo by design** — Task 5's re-targeted
`tests/test_config.py` expects exactly `["noop", "oc-todo"]` with the comment "this repo carries —
mail-keeper lives in its own repo after the split" — and nothing in `src/` reads any `MAIL_*` env var
(verified by grep). The assertion can therefore never pass in this repo, and the fixture is dead code
whose docstring is factually wrong here ("the shipped config has `mail-keeper` enabled" — it does not).
Per the plan's own failure rule ("it must be a relocation issue (rename, path, config), not a behavior
change — fix the relocation"), I re-targeted the file the same way Task 5 re-targeted `test_config.py`:
removed the dead fixture + the unpassable mail-keeper assertion + the stale module-docstring paragraph,
and dropped the now-unused `os` import. **No oc-todo coverage was weakened or skipped**: the test's own
purpose (empty `oc_todo.repos` → forced run no-ops with exactly one action, no sandbox dir, no state
file, agent never reached) remains fully pinned by its surviving assertions, and the full suite passed
162/162 afterward. This is the only non-pure-rename change in the commit; if the orchestrator considers
it out of scope, the alternative is reverting those ~40 lines (which re-breaks acceptance 6a.1).

**Notes:**
- `uv sync --extra dev` ran clean and left `uv.lock` **unchanged** (no regen needed — the plan's
  "uv.lock (regen)" was conditional on the sync changing anything).
- `uv run oc-todo --help` exits 0 and prints usage text; it shows `usage: agentic-scripts` — the
  cosmetic `prog="agentic-scripts"` branding in `scheduler.py` is the deliberately deferred item
  (cutover checklists "Cosmetic follow-up"), left exactly as Task 5 left it, per the dispatch
  constraint. Same for the `User-Agent: agentic-scripts` strings in `github.py`/`sessions.py`
  and their test assertions — untouched.
- Parent repo `/workspace/Python/agentic_scripts` was read-only reference only; no changes there.

## Files
| File | Action | Why |
|---|---|---|
| `tests/test_oc_todo.py` | rename (from `tests/migrated_test_oc_todo.py`, `git mv`, 100% identical) | Un-stage the oc-todo test suite (Task 6a.1) |
| `tests/test_oc_todo_pipeline.py` | rename (from `tests/migrated_test_oc_todo_pipeline.py`, `git mv`, 100% identical) | Un-stage the oc-todo test suite (Task 6a.1) |
| `tests/smoke/test_smoke_oc_todo.py` | rename (from `tests/smoke/migrated_test_smoke_oc_todo.py`) + relocate-retarget | Un-stage (Task 6a.1) + remove the stale mail-keeper env-isolation fixture/assertion/docstring that reference a workflow absent from this repo by design (see Summary ⚠) |
| `config/workflows.yaml` | modify | Flip `oc-todo: enabled` `false → true`; comment updated to final state (Task 6a.2) |
| `README.md` | modify (stub → full) | Full standalone README per the spec's 9-item structure (Task 6b) |
| `uv.lock` | no change | `uv sync --extra dev` (Task 6a.3) resolved without lock changes |

## Build / Tests
- `uv sync --extra dev` (in `/workspace/Python/oc-todo`): PASS — "Resolved 11 packages / Checked 10 packages"; `uv.lock` unchanged
- `uv run pytest -q` (full suite): PASS — **162 passed in ~21s, 0 failed, 0 errors, 0 skipped**
- Test module count: PASS — exactly **14 modules**: 10 core unit (`test_agent`, `test_base_noop`, `test_config`, `test_gate`, `test_git`, `test_github`, `test_lock`, `test_scheduler`, `test_sessions`, `test_state`) + 2 oc-todo (`test_oc_todo`, `test_oc_todo_pipeline`) + 2 smoke (`test_smoke_base`, `test_smoke_oc_todo`)
- `uv run pytest tests/smoke/ -q`: PASS — 9 passed
- `uv run oc-todo --help`: PASS — usage text printed, exit 0 (shows `usage: agentic-scripts` — deferred cosmetic branding, expected)
- `uv run ruff check src tests`: PASS — "All checks passed!" (no rename artifacts)
- `grep -rn "agentic_scripts\|migrated_" src/ tests/ --include="*.py"`: PASS — no matches
- Commit `OC: Enable oc-todo workflow, tests, README` on `main` (5 files changed, 222 insertions, 51 deletions; NOT pushed — Task 7 owns push)

## Acceptance Verification
| # | Criterion (verbatim) | Result | Notes |
|---|---|---|---|
| 1. | `uv run pytest -q` → 0 failures, 0 errors, 0 skipped. | PASS | 162 passed in 20.63s; 0 failed/errors/skipped (after the smoke-file relocation retarget — see Summary ⚠; it is a prerequisite of this criterion, not a weakening of it) |
| 2. | `config/workflows.yaml` shows `oc-todo: enabled: true`; `grep -rn "agentic_scripts\|migrated_" src/ tests/` → no matches. | PASS | `oc-todo:` entry shows `enabled: true` (line 32, comment updated); grep exit 1 (no matches) in `src/` and `tests/` |
| 3. | `git status` clean after the commit (step 2 below). | PASS | `git status` after commit: "nothing to commit, working tree clean" |
| 4. | README contains the status banner and no stale `agentic_scripts`/`agentic-scripts` references. | PASS | Status banner present ("**NOT YET ENABLED** — no cron entry, `oc_todo.repos` empty, no state yet; enable per the cutover checklist"). All 4 `agentic_scripts` occurrences are the spec-mandated provenance/cutover pointers (title line, status-banner checklist pointer, provenance note ×2); zero occurrences of the hyphenated `agentic-scripts`; no `uv run agentic…`/`cd agentic…` usage references |
| 5. | All references use the new names (`oc-todo` CLI, `oc_todo` package). | PASS | 7× `uv run oc-todo run …`; package refs `oc_todo.*` (modules, `oc_todo.repos`, `oc_todo.workflows.oc_todo`); clone URL is the planned `git@github.com:y2d2/oc-todo.git` (Task 7's remote) |
| 6. | `git status` clean after commit. | PASS | Same clean-tree check as 6a.3 (README committed in the same commit) |
| 7. | `git log --oneline -3` = [this commit, Task 5 restructure commit, filtered history…] — two new commits on top of the filtered history, `main` branch. | PASS | `eeceb38 OC: Enable oc-todo workflow, tests, README` → `31ab8e4 OC: Restructure into standalone oc-todo package (core + layout)` → `ad4de27 OC: Remove roadmap-dev …` (top of filtered history); on branch `main`; commit referenced by message per the no-SHA rule |
| 8. | `git status` fully clean. | PASS | "nothing to commit, working tree clean" |

## Blockers
None. (The smoke-test relocation retarget is a flagged judgment note, not a blocker — it was required
to satisfy acceptance 1 and follows Task 5's established re-target precedent; see Summary ⚠.)

## Next Steps
- **Task 7** (push): `git remote add origin git@github.com:y2d2/oc-todo.git` + push `main`
  (repo is ready; the deferred cosmetic `prog`/`User-Agent` renames are **not** part of this task
  and remain in the code — see cutover checklist "Cosmetic follow-up").
- Orchestrator: review the `tests/smoke/test_smoke_oc_todo.py` retarget (Summary ⚠) if test-file
  edits were intended to be strictly out of scope for this task.
- Cutover (deferred operator run, not this plan): enable per
  `planning/spin-out-mail-oc-todo/cutover_checklist.md` (cron + `GITHUB_PAT` + repos, then parent disable).

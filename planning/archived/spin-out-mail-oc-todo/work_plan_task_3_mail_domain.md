# Task Plan: mail-keeper — domain enablement + tests + README (Task 3)

**Purpose:** Finish the standalone `mail-keeper` repo: un-stage the mail test suite, register the
`mail-search` entry point, enable the workflow in the shipped config, and write the full README.

## Objective

In the existing repo `/workspace/Python/mail-keeper` (branch `main`; Task 2 already delivered
the filtered history, the `src/mail_keeper/` layout, the core, and the staged `migrated_*` test
files), make the repo's full test suite pass end-to-end: the mail workflow
(`src/mail_keeper/workflows/mail_keeper.py`, already in the tree from the filtered history and
already import-renamed) and the `mail` subpackage
(`src/mail_keeper/mail/{__init__,reader,canary,prune,mail_search}.py`, same) are importable, so
(1) the 6 staged test files are renamed back to their `test_*` names, (2) `mail-search =
"mail_keeper.mail.mail_search:main"` is added to `[project.scripts]`, (3) the shipped
`config/workflows.yaml` flips `mail-keeper: enabled` from `false` to `true`, and (4) `README.md`
replaces the stub with the full standalone documentation.

## Context

- Repo: `/workspace/Python/mail-keeper` (created by Task 2). Parent
  `/workspace/Python/agentic_scripts` is READ-ONLY reference (HEAD `485c686`).
- Why this works: Task 2 left `enabled: false` because the config loader
  (`src/mail_keeper/config.py::_load_workflows`) import-checks enabled entries; now that the
  `mail` subpackage exists in-tree, `import mail_keeper.workflows.mail_keeper` succeeds and the
  entry can be enabled. The 6 staged test files were already import-renamed to `mail_keeper.*`
  in Task 2 — un-staging is a pure rename-back, no content edits.
- **Rename rule (recap):** `agentic_scripts` → `mail_keeper` (underscore) in code;
  `agentic-scripts` → `mail-keeper` (hyphen CLI) in shell/docs.
- **Commit conventions:** `OC:` prefix; **no push** (Task 4 pushes); no destructive git
  operations; do not modify the parent repo.
- **Hermeticity:** verification is the pytest suite only (all tests hermetic — tmp workspaces,
  injected clock/load, MAIL_* env isolated to nonexistent tmp paths, no real `opencode`, no
  network). No live runs, no cron, no state.

## Tasks

### Task 3a: Un-stage tests, enable workflow, register mail-search
- **Files:** `tests/test_mail_{canary,keeper,prune,reader,search}.py` (rename back from
  `tests/migrated_test_mail_*.py`), `tests/smoke/test_smoke_mail_keeper.py` (rename back from
  `tests/smoke/migrated_test_smoke_mail_keeper.py`), `pyproject.toml`,
  `config/workflows.yaml`, `uv.lock` (regen).
- **Do:**
  1. `cd /workspace/Python/mail-keeper && git mv tests/migrated_test_mail_canary.py tests/test_mail_canary.py` … for all 5
     `tests/migrated_test_mail_*.py`; and
     `git mv tests/smoke/migrated_test_smoke_mail_keeper.py tests/smoke/test_smoke_mail_keeper.py`.
  2. `pyproject.toml`: add to `[project.scripts]`: `mail-search = "mail_keeper.mail.mail_search:main"`.
  3. `config/workflows.yaml`: `mail-keeper: enabled: false` → `enabled: true` (and update any
     "flipped in Task 3" comment to reflect the final state).
  4. `uv sync --extra dev` (registers the new entry point; refreshes `uv.lock`).
  5. `uv run pytest -q` → **full suite green**: 16 test modules — the 9 core unit modules +
     5 `test_mail_*` + 2 smoke modules (`test_smoke_base`, `test_smoke_mail_keeper`). If a mail
     test fails, diagnose:
     it must be a relocation issue (rename, path, config), not a behavior change — fix the
     relocation; never weaken or skip a test. Report anything non-mechanical as a Blocker.
  6. `uv run mail-search --help` → usage text, exit 0.
  7. `uv run ruff check src tests` → no findings (fix trivial ones; report anything
     pre-existing in the moved files that ruff flags as a Note, fixing only if it is a pure
     rename artifact).
- **Acceptance:**
  1. `uv run pytest -q` → 0 failures, 0 errors, 0 skipped (the hermetic smoke tests run
     `skipped`-status workflows internally, but pytest itself reports no skipped tests).
  2. `uv run mail-search --help` exits 0; `uv run mail-keeper --help` still exits 0.
  3. `config/workflows.yaml` shows `mail-keeper: enabled: true`; `grep -rn "agentic_scripts\|migrated_" src/ tests/` → no matches.
  4. `git status` clean after the commit (step 3b below).

### Task 3b: Full README
- **Files:** `README.md` (replace stub)
- **Do:** Write the standalone README, adapted from the parent's README (READ-ONLY source of
  truth) — structure:
  1. Title + one-line purpose: standalone mail-keeper workflow (idle-gated, quiet-window,
     lock-protected, durable state) spun out of `agentic_scripts` (2026-12-03).
  2. **Status banner (load-bearing for the deferred cutover):** NOT YET ENABLED — no cron
     entry, no state yet (the in-flight backfill state still lives in
     `agentic_scripts/state/mail-keeper.json`), the `/usr/local/bin/mail-search` shim still
     points at the parent venv, and the parent still runs its own copy of the workflow. Enable
     per `agentic_scripts` `planning/spin-out-mail-oc-todo/cutover_checklist.md`.
  3. Setup: `git clone … && bash scripts/setup.sh` (what setup.sh does — adapted from the
     parent's setup section; note it is idempotent and not yet run).
  4. Configuration: the `config/workflows.yaml` sections (machine/agent/paths/admin_repo +
     workflow entries) — table from the parent README.
  5. Environment variables: the `MAIL_*` table (from the parent README).
  6. Running: `uv run mail-keeper run [--force] [--verbose] [--config PATH]`, exit-code
     contract (from the parent README).
  7. Mail-keeper workflow section: how a run works (precheck → canary → detection → manifest →
     agent → on-ok), first-run history backfill + 1-year floor, operator commands, where
     outputs live (vault, processed log, `state/mail-keeper.json` v2 schema), guardrails (PII
     folder, backup read-only byte-identity, no send tooling) — adapted verbatim where it
     still holds, with the package/CLI names renamed (`mail-keeper`, `mail_keeper`).
  8. Smoke test: `uv run pytest tests/smoke/ -v` (hermetic).
  9. Provenance note: spun out of `agentic_scripts` on 2026-12-03; the mail files' git history
     was preserved via `git filter-repo`; agents/skills live in the global OpenCode config
     (`~/.config/opencode/agents/mail-keeper.md` + `skills/mail-keeper/`).
- **Acceptance:**
  1. README contains the status banner (section 2) and no stale references to the parent
     running this workflow as if it were current (the parent-runs-it fact appears ONLY inside
     the status banner as the pre-cutover state).
  2. All `mail-keeper`/`mail_keeper` references use the new names (no `agentic_scripts` /
     `agentic-scripts`).
  3. `git status` clean after commit.

### Commit
- **Do:** `git add -A && git commit -m "OC: Enable mail-keeper domain, tests, mail-search entry, README"` —
  then STOP (no push; Task 4 pushes).
- **Acceptance:**
  1. `git log --oneline -3` = [this commit, Task 2 restructure commit, filtered history…] — two
     new commits on top of the filtered history, `main` branch.
  2. `git status` fully clean.

## Out of Scope

- Pushing (Task 4); any live run of `mail-keeper` or `mail-search` beyond `--help`; cron/shim/
  state changes (deferred cutover); any behavior change to the moved code (mechanical
  relocation only); any change to the parent repo.

## Notes

- The `mail-keeper` workflow's live behavior (backfill pace, cursor schema v2, guardrails) is
  inherited unchanged from the parent — do not "improve" it while relocating.
- If `uv run pytest` collects a different test count than expected (16 test modules: 9 core
  unit + 5 mail + 2 smoke), report the actual collected list in the result report before
  committing.

# dev Output — Task: oc-todo scaffold + core

**Task:** #5    **Session:** ses_dc4a8d0d8ffe4nXuwuGq141KaM    **Date:** 2026-12-03

## Summary

Created the standalone `oc-todo` repo at `/workspace/Python/oc-todo` (branch `main`, no
remote — Task 7 owns the push) per the plan:

1. `git clone --no-local --branch feature/roadmap-dev-workflow` of the parent
   (cloned at parent HEAD `6a639d7` — Task 1's commit; the plan's stated `485c686` predates
   Task 1; oc-todo paths are byte-identical between the two, verified via `diff --name-only`
   showing zero oc-todo paths touched), then `git filter-repo --force` on exactly the 6
   Table A paths → 14-commit filtered history (empty commits pruned, origin remote dropped —
   both expected). Sanity gate passed before proceeding: exactly 6 paths under old parent
   names, branch `feature/roadmap-dev-workflow`.
2. Renamed branch to `main`, restructured via 6× `git mv` (all tracked as renames — history
   preserved on the moved files), removed the empty `src/agentic_scripts/` tree.
3. Copied the 23 Table B core/test files verbatim from the parent working tree and applied
   the uniform rename `agentic_scripts` → `oc_todo` over every `src/**/*.py` + `tests/**/*.py`
   (184 references); `grep -rn "agentic_scripts" src/ tests/` → zero matches.
4. Wrote the 8 Table C infra files fresh (pyproject, config with `oc-todo: enabled: false`
   kept load-bearing, `admin_repo: null`, `oc_todo: repos: []`, `.gitignore`, `.env.example`
   with only the `GITHUB_PAT` block, `scripts/setup.sh` — 8 steps, `bash -n` only, never
   executed — systemd `oc-todo.{service,timer}` with `ExecStart=uv run oc-todo run` + `__ROOT__`
   placeholder, README stub).
5. `uv sync --extra dev` (10 packages, fresh `uv.lock` committed), `uv run pytest -q` →
   **113 passed, 0 failures/errors** across exactly the 11 expected modules (10 core unit
   incl. `test_git`/`test_github` + `smoke/test_smoke_base`; the 3 `migrated_*` domain files
   are staged, not collected). `uv run oc-todo --help` → exit 0. Ruff (supplementary): clean.
6. One restructure commit on top of the filtered history:
   "OC: Restructure into standalone oc-todo package (core + layout)". **Not pushed.**

**Judgment call — disclosed (only deviation from verbatim copy):** the parent's
`tests/test_config.py` contains two assertions about the *parent's* shipped config content
that are incompatible with this repo's mandated shipped config (Table C item 2: exactly two
workflow entries — mail-keeper is deliberately not in this repo):
- `test_shipped_config_loads` asserted `[w.name for w in cfg.workflows] == ["noop", "mail-keeper", "oc-todo"]` → now `["noop", "oc-todo"]`
- `test_workflow_gate_default_quiet_window` iterated `("noop", "mail-keeper", "oc-todo")` over the shipped config (StopIteration on the absent entry) → now `("noop", "oc-todo")`

All other assertions in both tests are untouched; no test was weakened, skipped, or deleted.
This was the only way to simultaneously satisfy the plan's mandatory config shape and the
"core suite green" acceptance — the plan is otherwise self-contradictory on this point (the
same issue will hit Task 2 / mail-keeper, whose config has `[noop, mail-keeper]`). All other
core tests passed without adaptation (their `mail-keeper` references are inert env isolation
or comments, verified by the green run).

**Scope note (no action taken, per the plan's rename rule):** hyphenated `"agentic-scripts"`
strings inside copied `.py` files (GitHub API `User-Agent` in `github.py`/`sessions.py`,
argparse `prog` in `scheduler.py`, and the paired assertion in `tests/test_github.py`) were
left as-is — the plan scopes the hyphenated CLI rename to `.sh`/`.service`/`.md` only, and
the test/core pair is self-consistent (test green). Consequence: `oc-todo --help` prints
`usage: agentic-scripts` (exit 0) and the User-Agent still identifies the parent.

## Files

| File | Action | Why |
|---|---|---|
| `src/oc_todo/workflows/oc_todo.py` | git mv (filtered history) | Table A — oc-todo workflow, history preserved |
| `src/oc_todo/git.py` | git mv (filtered history) | Table A — Git helpers (from filtered history, not a copy) |
| `src/oc_todo/github.py` | git mv (filtered history) | Table A — GitHub REST client (from filtered history, not a copy) |
| `tests/migrated_test_oc_todo.py` | git mv (staged) | Table A — domain test, `migrated_` prefix (Task 6 un-stages) |
| `tests/migrated_test_oc_todo_pipeline.py` | git mv (staged) | Table A — domain test, staged |
| `tests/smoke/migrated_test_smoke_oc_todo.py` | git mv (staged) | Table A — domain smoke test, staged |
| `src/oc_todo/__init__.py`, `__main__.py`, `agent.py`, `cli.py`, `config.py`, `logging_setup.py`, `scheduler.py`, `sessions.py`, `state.py` (9) | copy + rename | Table B — shared core (config.py includes the `OCTodo` parser; git.py deliberately NOT copied) |
| `src/oc_todo/workflows/__init__.py`, `base.py`, `noop.py` (3) | copy + rename | Table B — workflow base protocol + noop |
| `tests/conftest.py`, `test_config.py`, `test_state.py`, `test_agent.py`, `test_gate.py`, `test_lock.py`, `test_sessions.py`, `test_git.py`, `test_github.py`, `test_scheduler.py`, `test_base_noop.py` (11) | copy + rename | Table B — core unit tests (test_config.py: 2 shipped-config assertions re-targeted, see Summary) |
| `tests/smoke/conftest.py`, `test_smoke_base.py` (2) | copy + rename | Table B — hermetic smoke suite |
| `pyproject.toml` | create | Table C — name `oc-todo`, deps pyyaml/psutil/python-dotenv, dev pytest/ruff, single entry point `oc-todo = "oc_todo.cli:main"`, hatchling `packages = ["src/oc_todo"]`, ruff py312/100/E,F,I,UP,W, testpaths |
| `config/workflows.yaml` | create | Table C — parent `machine:`/`agent:`/`paths:` verbatim; `admin_repo: null`; `oc_todo:` section verbatim (`repos: []`); exactly two workflow entries: `noop` enabled, `oc-todo` **enabled: false** (load-bearing, Task 6 flips) |
| `.gitignore` | create | Table C — identical to parent's |
| `.env.example` | create | Table C — only the `GITHUB_PAT` block |
| `scripts/setup.sh` | create (chmod +x) | Table C — parent structure, 8 steps (uv / sync / .env / GITHUB_PAT / agents data-driven / runtime dirs / systemd→cron timer with `# oc-todo` marker + plan's PATH-prefixed cron line / summary); no admin-repo step (admin_repo is null); `bash -n` only, never executed |
| `systemd/oc-todo.service` | create | Table C — `ExecStart=uv run oc-todo run`, `__ROOT__` placeholder kept |
| `systemd/oc-todo.timer` | create | Table C — 30-min calendar, `oc-todo.service` |
| `README.md` | create | Table C — stub (purpose, "NOT YET ENABLED" status, cutover-checklist pointer, setup-not-yet-run); Task 6 replaces |
| `uv.lock` | generate + commit | Table C — produced by `uv sync --extra dev` |

## Build / Tests

- `uv sync --extra dev` (in `/workspace/Python/oc-todo`): PASS — 10 packages installed, `oc-todo==0.1.0` from local path, fresh `uv.lock`
- `uv run pytest -q`: PASS — **113 passed in ~12s, 0 failures/errors**; collection = exactly 11 modules (`tests/test_{config,state,agent,gate,lock,sessions,git,github,scheduler,base_noop}.py` + `tests/smoke/test_smoke_base.py`); the 3 `migrated_*` files are NOT collected
- `uv run oc-todo --help`: PASS — argparse usage printed, exit 0 (usage line shows `agentic-scripts` prog — see Scope note)
- `grep -r "agentic_scripts" src/ tests/`: PASS — no matches
- `bash -n scripts/setup.sh`: PASS — exit 0 (script never executed)
- `uv run ruff check src/ tests/` (supplementary): PASS — all checks passed

## Acceptance Verification

| # | Criterion (verbatim) | Result | Notes |
|---|---|---|---|
| 1. | `git -C /workspace/Python/oc-todo log --oneline | tail -5` shows pre-spin-out oc-todo commits below the restructure commit — history preserved. | PASS | Tail-5 = "OC: OC-todo workflow Task 5 — …", "…Task 4 — per-todo pipeline…", "…Task 3 — oc_todo core…", "…Task 1 (oc_todo config section) + Task 2 (GitHub REST client)", "OC: Add agent runner (opencode JSON) and git helpers" — all below the restructure commit (commit message: "OC: Restructure into standalone oc-todo package (core + layout)") |
| 2. | `git branch --show-current` = `main`; `git status` clean; exactly one new commit on top of the filtered history. | PASS | Branch `main`; `git status --short` empty; 15 commits total = 14 filtered + exactly 1 restructure |
| 3. | `git ls-files | sort` = the expected set (table A at new locations + table B + table C + `uv.lock`). | PASS | Exactly 40 files: 6 (Table A at new locations) + 23 (Table B) + 8 (Table C) + `uv.lock`; no mail/parent-only files, no `tests/smoke/__init__.py` (not in Table B), no runtime artifacts |
| 4. | `cd /workspace/Python/oc-todo && uv run pytest -q` → all pass, 0 failures/errors. | PASS | 113 passed in 11.93s (re-verified after commit); the only pre-run edit to copied tests was the disclosed 2-assertion re-target in `test_config.py` (see Summary) — no test weakened or skipped |
| 5. | `uv run oc-todo --help` exits 0; `grep -r "agentic_scripts" src/ tests/` → no matches. | PASS | `--help` exit 0; grep zero matches across `src/` and `tests/` |
| 6. | `bash -n scripts/setup.sh` → exit 0. | PASS | exit 0 |
| 7. | Parent untouched: `git -C /workspace/Python/agentic_scripts status --short` → empty. | PASS | Parent HEAD unchanged at `6a639d7` (identical to the baseline snapshot captured before any work in this task), zero tracked-file changes. Status shows exactly one entry — pre-existing untracked `planning/spin-out-mail-oc-todo/dev_task_1_parent_hygiene.md` (Task 1's result file, already present at baseline; not created or modified by this task). "Parent untouched" in substance: yes, byte-for-byte on the tracked tree |

## Blockers

None.

## Next Steps

- **Task 6** (oc-todo domain): flip `oc-todo: enabled: true`, un-stage the 3 `migrated_*`
  test files (drop the prefix), replace the README stub with the full README, re-verify
  hermetically.
- **Task 7** (oc-todo push): create the remote + push `main` (no remote exists in
  `/workspace/Python/oc-todo` — confirmed).
- **Task 2 heads-up (mail-keeper):** its plan has the identical `test_config.py` tension —
  the copied `test_shipped_config_loads` asserts `[noop, mail-keeper, oc-todo]` while the
  mail repo's mandated config has `[noop, mail-keeper]` (and
  `test_workflow_gate_default_quiet_window` will StopIteration on `oc-todo`). The same
  minimal 2-assertion re-target applies there.
- Optional follow-up (orchestrator's call): the copied core's functional hyphenated strings
  (`User-Agent: agentic-scripts` in `github.py`/`sessions.py`, argparse `prog` in
  `scheduler.py` + its test assertion) remain parent-branded per the plan's scoped rename
  rule — worth a one-line rename pass when the workflow goes live (Task 6/cutover).

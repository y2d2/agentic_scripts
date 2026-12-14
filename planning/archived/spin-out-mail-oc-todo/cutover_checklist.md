# Cutover checklist — enable the standalone mail-keeper + oc-todo repos (DEFERRED operator run)

This run was chosen by the user on 2026-12-03 ("deploy, but don't enable"). This checklist is
the **separate, later** operator run that actually switches the live system over. Do the steps
in order; the pre-cutover state (parent runs both workflows; new repos idle) remains valid
until step 6.

**Preconditions (already done by the spin-out run):**
- `y2d2/mail-keeper` + `y2d2/oc-todo` exist on GitHub; pushed to `main` (SHAs recorded in
  `dev_task_4_mail_push.md` / `dev_task_7_octodo_push.md`).
- `/workspace/Python/mail-keeper` + `/workspace/Python/oc-todo` built, full hermetic suites
  green, submodules added to the parent at `repos/{mail-keeper,oc-todo}`.
- Parent `/workspace/Python/agentic_scripts` still runs `noop` + `mail-keeper` + `oc-todo` on
  its existing cron entry; the live mail-keeper backfill state is
  `/workspace/Python/agentic_scripts/state/mail-keeper.json`; the live `mail-search` shim is
  `/usr/local/bin/mail-search` → parent venv.

## Enable (new repos)

1. **Venvs:** `cd /workspace/Python/mail-keeper && bash scripts/setup.sh` — but SKIP the timer
   step by reviewing the output first (setup.sh installs its cron entry as part of step 7 —
   either let it run and delete the entry in step 2 below, or run the steps manually).
   Same for `/workspace/Python/oc-todo`.
   *(Cleanest: run `uv sync --extra dev` in each repo, then add the cron lines manually below —
   avoids double-installing timers.)*
2. **Cron entries** (established pattern — same `*/30`, PATH prefix, absolute uv path; markers
   keep the existing `crontab` dedup logic working):
   ```
   # mail-keeper
   */30 * * * * cd /workspace/Python/mail-keeper && PATH=/root/.opencode/bin:/root/.local/bin:/usr/local/bin:/usr/bin:/bin /root/.local/bin/uv run mail-keeper run >> /workspace/Python/mail-keeper/logs/cron.log 2>&1
   # oc-todo
   */30 * * * * cd /workspace/Python/oc-todo && PATH=/root/.opencode/bin:/root/.local/bin:/usr/local/bin:/usr/bin:/bin /root/.local/bin/uv run oc-todo run >> /workspace/Python/oc-todo/logs/cron.log 2>&1
   ```
   `crontab -l` → append (both) → install.
3. **Mail state migration (in-flight backfill):**
   `mv /workspace/Python/agentic_scripts/state/mail-keeper.json /workspace/Python/mail-keeper/state/`
   (do this BEFORE the next quiet-window run at 22:00 so neither side re-bootstraps; the new
   repo's v2 schema is byte-compatible — it is the same file the same code wrote).
   Optional: also copy `/workspace/Python/agentic_scripts/sandbox/mail-keeper/notmuch-reader-config`
   to `/workspace/Python/mail-keeper/sandbox/mail-keeper/` (scratch — regenerated every run;
   safe to skip).
4. **Shim repoint:** rewrite `/usr/local/bin/mail-search` to
   `#!/bin/sh\nexec /workspace/Python/mail-keeper/.venv/bin/mail-search "$@"` (0644/0755).
   Verify: `mail-search --help` exits 0. (Agents/skills are unchanged — they call
   `mail-search` bare.)
5. **First live runs (operator's call on timing — each does real work):**
   - `cd /workspace/Python/oc-todo && uv run oc-todo run --force` → no-op (repos empty) —
     safe sanity.
   - `cd /workspace/Python/mail-keeper && uv run mail-keeper run --force` → runs the real
     agent on up to 10 messages (continues the migrated backfill). Then watch
     `logs/last-run.txt` + the next scheduled 22:00 run; verify in the morning:
     `state/mail-keeper.json` cursors advanced, no guardrail errors, processed log appended.
   - While the parent is still configured with `mail-keeper`, both sides may run on the same
     night: the shared processed-log + msg-id dedup + per-folder cursors make double-processing
     safe (at worst a message is re-queued and reported "skipped (already processed)"). The
     parent side stops entirely after step 6.
6. **oc-todo repos (only when the operator wants it live):** copy `GITHUB_PAT` from the
   parent `.env` into `/workspace/Python/oc-todo/.env` (0600), add repos to
   `/workspace/Python/oc-todo/config/workflows.yaml` (`oc_todo.repos`), re-run `--force` to
   verify one scan cycle.

## Disable (parent) — only after step 5 verified ≥ 1 clean quiet-window run

7. **Parent code removal** (a future dev/planning run in `/workspace/Python/agentic_scripts`):
   - delete `src/agentic_scripts/workflows/mail_keeper.py`,
     `src/agentic_scripts/workflows/oc_todo.py`, `src/agentic_scripts/mail/` (whole dir),
     `src/agentic_scripts/github.py`;
   - delete tests: `tests/test_mail_{canary,keeper,prune,reader,search}.py`,
     `tests/test_oc_todo.py`, `tests/test_oc_todo_pipeline.py`, `tests/test_github.py`,
     `tests/smoke/test_smoke_mail_keeper.py`, `tests/smoke/test_smoke_oc_todo.py`;
   - `src/agentic_scripts/config.py`: remove the `OCTodo` dataclass + `_EMPTY_OC_TODO` +
     `_load_oc_todo` + the `oc_todo` field of `Config` + the `admin_repo` field/parse;
   - `config/workflows.yaml`: `workflows:` → `noop` only; remove `admin_repo:` line;
   - `pyproject.toml`: remove the `mail-search` entry point;
   - `scripts/setup.sh`: remove the admin_repo step (step 4) and renumber;
   - `.env.example`: remove the `MAIL_*` block;
   - `README.md`: EOL banners for both workflows (pattern of the existing roadmap-dev banner at
     the top: "MOVED to y2d2/<repo> — do not develop here"), update the "This repo now hosts
     only …" line to `noop` only.
   - Acceptance: `uv run pytest -q` green (core + noop + base smoke only),
     `uv run agentic-scripts run --force` runs `noop` cleanly, `git status` clean, commit +
     push.
8. **Post-removal night:** verify the parent cron entry still fires (noop only) and that
   `mail-keeper`/`oc-todo` run ONLY from their new repos' cron entries. The spin-out is then
   complete; archive `planning/spin-out-mail-oc-todo/`.

## Rollback (if a new repo misbehaves)

- Remove the offending new cron entry (`crontab -e`), revert the shim to
  `exec /workspace/Python/agentic_scripts/.venv/bin/mail-search "$@"`, and — if step 7 already
  removed the parent's code — restore the parent's config entry from git (the pre-removal
  commit) instead. Steps 1–5 leave the parent fully intact, so pre-step-7 rollback is just
  cron+shim+state-file movement.

## Cosmetic follow-up (optional, at cutover)

- The copied core in both standalone repos still carries parent-branded hyphenated strings:
  argparse `prog="agentic-scripts"` (`scheduler.py`, so `<cli> --help` prints
  `usage: agentic-scripts`) and `User-Agent: agentic-scripts` (`github.py`/`sessions.py`),
  plus the paired test assertions. Deliberately deferred (relocation-only scope). At cutover,
  a one-line-per-repo pass may rename `prog` to `mail-keeper` / `oc-todo` and update the paired
  assertions; the User-Agent change is optional (the API does not care).

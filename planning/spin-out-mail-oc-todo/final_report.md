# Final Report — spin-out-mail-oc-todo

**Date:** 2026-12-13 · **Session:** ses_dc4a8d0d8ffe4nXuwuGq141KaM · **Status:** COMPLETE (8/8 tasks)

## Outcome

The `mail-keeper` workflow (incl. the `mail` package and `mail-search` CLI) and the `oc-todo`
workflow are now two **fully standalone repos**, each carrying the **preserved git history** of
the files it moved (via `git filter-repo`), and both are **pinned as submodules** of
`agentic_scripts` at `repos/mail-keeper` and `repos/oc-todo`. The parent was left fully
operational — per the user's decision, **enablement is deferred** to a later operator run
(`cutover_checklist.md` in this folder has the exact steps).

## Repos

| Repo | Local path | Remote | Pinned SHA (`main`) | Suite |
|---|---|---|---|---|
| mail-keeper (package `mail_keeper`) | `/workspace/Python/mail-keeper` | `git@github.com:y2d2/mail-keeper.git` | `8a47e49dd991d7ff86d4772dc58e726e0817a264` | 179 passed (16 modules) |
| oc-todo (package `oc_todo`) | `/workspace/Python/oc-todo` | `git@github.com:y2d2/oc-todo.git` | `eeceb3879f55979aac55d7f1eb94937a2c98eab2` | 162 passed (14 modules) |
| agentic_scripts (parent) | `/workspace/Python/agentic_scripts` | unchanged | feature branch tip = origin (submodule commit `OC: Add mail-keeper and oc-todo submodules (spin-out; enablement deferred)`) | 237 passed |

History: mail-keeper = 19 filtered mail commits + restructure + enablement (21 total);
oc-todo = 14 filtered oc-todo commits + restructure + enablement (16 total). All 46/40 moved
files were `git mv` renames — history preserved on the files themselves.

## Task log

| # | Task | Result | Notes |
|---|---|---|---|
| 1 | Parent hygiene | PASS | 3 plan files tracked, 5 stale result reports discarded (user-approved), pushed |
| 2 | mail-keeper scaffold + core | PASS (after approved unblock) | STOP gate: 2 `test_config.py` assertions referenced the parent's 3-workflow config; orchestrator approved the minimal retarget to `["noop", "mail-keeper"]` (mirrors Task 5's identical treatment) |
| 3 | mail-keeper domain + README | PASS | 16 modules green, `mail-search` entry live, full README |
| 4 | mail-keeper push | PASS (after env remediation) | Blocked once: remote created as SHA-256 (proven via packet trace); user recreated as SHA-1; retry pushed |
| 5 | oc-todo scaffold + core | PASS | Same `test_config.py` retarget to `["noop", "oc-todo"]` applied by the dev (same minimal, disclosed treatment) |
| 6 | oc-todo domain + README | PASS | One disclosed retarget: removed dead mail-keeper artifacts (env-isolation fixture + unpassable assertion) from the migrated smoke test — no oc-todo coverage weakened |
| 7 | oc-todo push | PASS (after env remediation) | Same SHA-256→SHA-1 remediation; retry pushed |
| 8 | Parent submodule pin | PASS | Both gitlinks pinned to the pushed SHAs; parent suite green; committed + pushed |

## Deviations & deferred items

- **Test retargets (3×, all minimal & disclosed):** expected-value lists in `test_config.py`
  (mail + oc-todo) and one dead-fixture/assertion block in the oc-todo smoke test — each a
  consequence of the repo legitimately carrying a different shipped config; no test weakened,
  skipped, or deleted.
- **Deferred cosmetic branding:** the copied core still shows `usage: agentic-scripts`
  (argparse `prog`) and `User-Agent: agentic-scripts` in both standalone repos — deliberately
  out of scope for a relocation; optional one-line-per-repo pass documented in
  `cutover_checklist.md` § "Cosmetic follow-up".
- **Deferred live cutover** (user decision 2026-12-03: "deploy, but don't enable"): cron
  entries, `/usr/local/bin/mail-search` shim repoint, `state/mail-keeper.json` migration,
  parent code/config removal + README banners — full operator steps in `cutover_checklist.md`.
  Until then the parent runs both workflows exactly as before; the new repos sit idle with
  green suites.

## Risks / caveats

- The two new repos were **recreated by the user** during the run (SHA-256 → SHA-1); the final
  pinned SHAs are from the post-recreation remotes — no data was in the deleted repos (they
  had never received a push).
- Agents/skills in the global OpenCode config were **not** modified (the mail agent's bare
  `mail-search` call keeps working via the existing shim until the cutover repoints it).

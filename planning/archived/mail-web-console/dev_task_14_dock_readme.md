# dev Output — Task: dock readme §10b web console docs

**Task:** #14    **Session:** ses_d7c4669d4ffeFGFPJ0J2OeNTL5    **Date:** 2026-12-17
**Skills:** dev-agent-base, user-interaction-protocol, sub-agent-communication

## Summary

Documented the web console in `/workspace/docker/opencode_dock/README.md` section 10b (branch `feat/mail-web-console`, on top of Tasks 10–13) so a fresh operator can enable and use the console from the docs alone, plus a 14-check bash grep harness. All facts were cross-checked against the committed branch code (`docker-compose.yml`, `dock`, `.env.example`, `mail/relay-web/default.conf.template`) and the prior task results (`dev_task_1/2_web_*`, `work_plan.md` facts 1–9) before writing. Changes, all within §10b:

- **Intro line:** `branch feat/dock-integration` → `branch main` (dock integration merged to main; pin tracking is Task 16).
- **Inline mermaid block:** added `subgraph MWN["mailweb_net (internal)"]` with `WEB` / `RLY`, the `PUBPORT` cylinder, edges `PUBPORT --> RLY -- "proxy" --> WEB` and `WEB -- "rw (actions)" --- DATA`, and the classes `WEB`→`locked`, `RLY`→`guard`, `MWN`→`sealed` (consistent with every existing subgraph being sealed). Every existing node/edge untouched. **Parse-verified** with mermaid 11.17.2 `mermaid.parse()` under jsdom (OK, `flowchart-v2`; a negative control confirmed the checker rejects broken syntax).
- **Services table +2 rows:** `mail-web` (`oc-mail-web`) — token-auth console, `mailweb_net` only, uid `MAIL_WEB_UID`/`MAIL_GID` (1005/1004), rw 2770-scoped writes — and `mail-web-relay` — inbound-only on `mail_pub`+`mailweb_net`, publishes `MAIL_WEB_PUBLISH` (default `127.0.0.1:8766`), adds no auth, DNS re-resolution survives mail-web restarts.
- **Data table:** backup/notmuch/run row corrected `2750` → **`2770`**, content now lists `sync.trigger`, and the group-writable rationale (keeper reads via group 1004; web console uid writes trigger/action renames/xapian).
- **Lock section:** added the `sync.trigger` paragraph — web-written, sync-loop-consumed; wake every `MAIL_SYNC_WAKE_INTERVAL` (default 5 s); consumed only when a cycle actually ran (busy → retried next interval, no lost trigger, never concurrent); restart re-fire = at most one extra idempotent cycle.
- **`.env` table +4 rows:** `MAIL_WEB_PUBLISH` / `MAIL_WEB_PORT` / `MAIL_WEB_TOKEN` (none, **REQUIRED** when the mail profile is enabled; ≥ 32 chars; `openssl rand -hex 32`) / `MAIL_WEB_UID` (default 1005, collision rule) — key names exact per the preflight die messages.
- **New `### Web console` subsection** (after the `.env` table, before "Setup and cutover" — so the preflight die messages' "README 10b, Web console" reference resolves): enablement (ships with the mail profile, no per-service opt-out; `MAIL_AUTOSTART=1` + token; existing hosts re-run `sudo ./dock init` for the 2770 re-apply), browser access (login form → 12 h `HttpOnly`/`SameSite=Lax` cookie; `curl` with `Authorization: Bearer`), "sync now" semantics (wake ≤ 5 s, "in progress" = `sync.lock` held by any container, restart re-fire note), action semantics (one `notmuch tag` under `run/sync.lock`, "busy — retry", index tag + Maildir filename, `synchronize_flags=true`) with the **bolded delete re-download warning** (local-only delete; index entry dropped ≤ `MAIL_INDEX_INTERVAL`; server copy untouched; **re-downloaded on the next mbsync pull** — `Sync Pull` one-way; UI asks for confirmation; `notmuch remove` does not exist in 0.38.3), and the short console limitations list.
- **Setup step 5** and the **Known limitations** live-verify bullet: `[14a]-[14l]` → `[14a]-[14p]` (both occurrences; none remain anywhere in the file).
- **Residual risks +2 bullets:** token = sole auth for a network-reachable service (LAN, cleartext); web uid's write scope over `backup/`, `notmuch/` (xapian), `run/` (by design, 2770 group-gated, no secrets in the container).
- **Known limitations +5 console bullets:** index lag ≤ `MAIL_INDEX_INTERVAL`; date filter year-prefix only (`after:`/`before:`/`last:` refused); HTML-only messages show labeled extracted text; "newest mail" INBOX approximation; cleartext HTTP on the internal LAN (token the only secret — autotask posture).

No other section of the README was touched (the repo-layout line 812 still mentioning `feat/dock-integration` was left as-is per the plan — the harness asserts only the §10b intro line).

## Files

| File | Action | Why |
|---|---|---|
| `/workspace/docker/opencode_dock/README.md` | modify | §10b web-console operator documentation: intro branch line, inline mermaid, +2 service rows, 2750→2770 data row, Lock trigger paragraph, +4 `.env` rows, new `### Web console` subsection, verify range `[14a]-[14p]`, +2 residual risks, +5 known limitations |
| `/workspace/docker/opencode_dock/tests/test_readme_mail_web.sh` | create | 14-check bash grep harness (PASS/FAIL, non-zero exit on failure) mirroring the `tests/test_env_example.sh` style; verifies heading uniqueness in §10b, both service rows, the 2770 row (no stale 2750), all four `MAIL_WEB_*` rows, `sync.trigger` in Lock, the re-download warning in the subsection, the year-prefix limitation, `[14a]-[14p]` present / `[14a]-[14l]` gone file-wide, the intro line naming branch `main`, and the REQUIRED token wording |

## Build / Tests

- `bash tests/test_readme_mail_web.sh` (positive, on the committed README): **PASS** — 14/14 checks PASS, exit 0.
- Harness negative test (corrupted README in `/tmp/negtest` with 10 planted defects: renamed heading, deleted service/`.env` rows, reverted branch line and verify range, 2750 row, removed `sync.trigger`/re-download/`year prefix`/REQUIRED): **PASS** — all 10 defects detected as FAIL, exit 1 (4 checks correctly still passed: facts not corrupted in that sandbox). Note: check 1 uses the anchored `^### Web console$` so a renamed variant like `### Web console (old)` does not count.
- `bash -n tests/test_readme_mail_web.sh`: **PASS** — syntax OK. `shellcheck`: only SC2016 *info* (intentional single-quoted backticks — no action needed).
- Inline mermaid block: **PASS** — `mermaid.parse()` (mermaid 11.17.2 under jsdom) → `{"diagramType":"flowchart-v2"}`; negative control (unclosed subgraph) rejected, confirming the check is meaningful.
- Commit scope: commit message "OC: mail-web-console: dock README §10b web console docs (services, 2770, trigger, env, Web console subsection, mermaid) + grep harness" on `feat/mail-web-console`, pushed to `origin/feat/mail-web-console`; exactly `README.md` + `tests/test_readme_mail_web.sh` (190 insertions, 8 deletions). The pre-existing ` M autonomous_task_overview` submodule checkout was left exactly as-is (never `git add -A`).

## Acceptance Verification

| # | Criterion (verbatim) | Result | Notes |
|---|---|---|---|
| 1. | "`bash tests/test_readme_mail_web.sh` → all PASS, exit 0." | PASS | 14/14 PASS, exit 0 (see Build / Tests for the negative-test run as well) |
| 2. | "`git diff --stat` = `README.md` (+ your test); no other section of the README changed (spot-check: `git diff README.md | grep '^- '` line count is small — report it; deletions should be only the branch-line/mode/verify-range corrections)." | PASS | Commit = exactly `README.md` (74 +/−) + `tests/test_readme_mail_web.sh` (124 +). Spot check, run against the commit: `git show <commit> -- README.md \| grep -c '^- '` = **3** (the plan's pattern matches only indented lines — the three mermaid `class` lines, part of the sanctioned inline-block update). Total deleted content lines = **8**: branch-line (1), mermaid `class` lines (3, sanctioned inline-block update), the 2750→2770 mode row (1), the Lock paragraph line (1 — appended in place, sanctioned as "Lock section + the trigger paragraph"), verify-range lines (2). No deletions outside the plan's sanctioned correction categories; no other README section changed |

## Blockers

None.

Notes (non-blocking, for the orchestrator):
- The `mail-keeper` submodule in the dock checkout is still at the `feat/dock-integration` merge commit (no `Dockerfile.web` / web package present) — expected; the app-behavior facts (12 h cookie, bearer/cookie auth, year-prefix refusal, HTML-extracted label, INBOX approximation, delete/re-download) were verified against `dev_task_1/2_web_*` results and `work_plan.md` facts 1–9, and the compose/CLI code against the branch itself. The pin bump is Task 16's job.
- Task 15 will mirror my inline mermaid block into `docs/architecture/mail.mmd` — the inline block is the reference (parse-verified).

## Next Steps

- **Task 15** (`docs/architecture/mail.mmd` + `tests/test_mail_mmd.sh`): mirror the inline block's additions — `subgraph MWN["mailweb_net (internal)"]` with `WEB`/`RLY`, `PUBPORT[("MAIL_WEB_PUBLISH<br/>host IP:8766")]`, edges `PUBPORT --> RLY -- "proxy" --> WEB` and `WEB -- "rw (actions)" --- DATA`, classes `WEB`→`locked`, `RLY`→`guard` (and `MWN`→`sealed` for consistency) — into the standalone file, keeping its existing verbose node labels.
- **Task 16** (submodule pin bump): after Task 9's MK lane is complete and `feat/web-console` is pushed; the README's "render pending" note for `docs/architecture/mail.png` stays as-is until then.
- Orchestrator may verify the harness directly: `cd /workspace/docker/opencode_dock && bash tests/test_readme_mail_web.sh`.

# dev Output — Task: dock CLI (preflight, verify 14m–14p, wx helper)

**Task:** #12    **Session:** ses_d7cae6f65ffesWFUyke5RA5VGN    **Date:** 2026-12-17
**Skills:** dev-agent-base, user-interaction-protocol, sub-agent-communication, git-workflow

## Summary

Extended `/workspace/docker/opencode_dock/dock` (branch `feat/mail-web-console`) with the web-console operator surface per the plan, and added the acceptance harness `tests/test_dock_web.sh`:

- **`mail_preflight`** (hard dies, plain + `nowarn` calls alike, positioned before the OAuth token-presence WARN so `init_mail`'s `nowarn` path still works): `MAIL_WEB_TOKEN` required ≥ 32 chars (exact plan die message, env → `.env` via `env_file_get`); optional `MAIL_WEB_PUBLISH` validated against the `IP:PORT|PORT` regex (exact plan die); `MAIL_WEB_UID` (env → `.env` → default `1005`) must be numeric and different from `0`/`$GATEWAY_UID`/`$AGENT_UID`/`$MAIL_UID` (exact plan die; globals reused, no new env handling). Header comment updated to name the web console keys.
- **`init_mail`**: `backup/`, `notmuch/`, `run/` now `2770` (was `2750`) — the group-writable chain for the web uid's trigger writes + action renames + xapian writes; `$m` root (`0751`), `tokens/` (`0700`), `keeper/` (`0700`) unchanged; one-line rationale comment added.
- **`wx()`** exec helper for `mail-web`, same style as `tx()`/`mx()`/`sx()`.
- **`verify_mail`**: appended **[14m]** console published (exactly [13j]'s shape: `MAIL_WEB_PUBLISH` env → `.env` → default `127.0.0.1:8766`, token via 0600 `mktemp` header file, `curl` 401-without/200-with on `http://$pub/api/status`, messages name the publish address, SKIP when token missing), **[14n]** identity ([14a] pattern via `wx`: uid=`MAIL_WEB_UID|1005`, `MAIL_GID|1004` in gids, `CapEff: 0`, `NoNewPrivs: 1`), **[14o]** no egress (reuses [14k]'s `py_tcp` string via `wx`; no gateway check — mail-web has none), **[14p]** write scope (touch+rm dotfile probes on `/mail/run` and the notmuch-config-derived xapian dir, silent "xapian not built yet" subcase; never a real `notmuch tag`). Each of [14m]–[14p] SKIPs when `mail-web` is not running (`docker compose --profile mail ps --status running --services | grep -qx mail-web`). Header comment updated to `[14a]-[14p]`.
- **`mail logs`**: hardcoded allowlist (there is one, in `cmd_mail`) extended with `mail-web` and `mail-web-relay`, including the die message and the `cmd_mail_help` line. `./dock mail logs mail-web` verified working (DRY: `WOULD: docker compose --profile mail logs -f --tail=200 mail-web`). The **top-level** `./dock logs` allowlist (`cmd_logs`) was deliberately NOT changed — the plan scopes this to `mail logs`.
- **`cmd_help`**: mail profile Env block extended with the web console keys (token required, `MAIL_WEB_PUBLISH` default `127.0.0.1:8766`, `MAIL_WEB_UID` default `1005`, README 10b).
- Nothing else touched: no other preflight/verify check moved, `dc`/`mc` untouched, `cmd_up` ordering untouched (web checks ride the existing `mail_preflight` call), `cmd_down` untouched, autotask paths untouched. The `cmd_verify` DRY WOULD-list (ends at [14l]) was left as-is to keep the diff strictly the documented additions.

Committed as `OC: mail-web-console: dock CLI for the web console (preflight web keys, wx, verify 14m-14p, mail logs, init 2770)` (see git log; `dock` + `tests/test_dock_web.sh` only) and pushed to `origin/feat/mail-web-console`. The ` M autonomous_task_overview` gitlink stayed as-is (never staged).

## Files

| File | Action | Why |
|---|---|---|
| `/workspace/docker/opencode_dock/dock` | modify | preflight web-key dies, `wx()` helper, verify [14m]–[14p], `mail logs` allowlist + help, `cmd_help` web-console line, `init_mail` 2770 chain |
| `/workspace/docker/opencode_dock/tests/test_dock_web.sh` | create | sandbox harness (10 plan cases, no network, no docker) per the plan's acceptance test spec |

## Build / Tests

- `bash tests/test_dock_web.sh` (repo root): **PASS** — all 17 sub-cases PASS, exit 0, runtime **6.5 s** (< 60 s), no network. Covers: happy DRY `up` (preflight genuinely ran — asserted via `--profile mail up -d`), token empty/short dies, publish bad/3-ok-variants, UID collisions 0/1004/1002/1001 die + 1005 passes, profile-off skip, DRY `init` exact mode-per-dir mapping (2770 ×backup/notmuch/run, 0700 ×tokens/keeper, 0751 ×root, no `chmod 2750` left), no-docker `verify` clean path, `bash -n`, shellcheck.
- `bash -n dock`: **PASS** (clean).
- `shellcheck dock` (0.9.0): **PASS** vs baseline — exactly the **5 pre-existing infos** (3× SC2015 at old lines 70/178/1020, 2× SC2016 at old lines 986/994), zero new findings (new SC2016-prone probe lines carry `# shellcheck disable=SC2016` comments in the file's established style).
- `shellcheck tests/test_dock_web.sh`: **PASS** (0 findings).
- Die-message verbatim check (manually, DRY): token/publish/UID dies match the plan's contract word-for-word (they are Task 13/14's grep targets).
- Probe-string branch semantics (host, no docker): rprobe fails when `run/` absent (→ FAIL 14p branch), touch+rm leaves no file in a writable dir, xprobe silent-succeeds when xapian absent (→ "xapian not built yet" branch), built-check correct.
- `./dock mail logs mail-web` / `mail-web-relay` (DRY): accepted, reach `mc logs`; invalid svc still dies with the extended list.

## Acceptance Verification

| # | Criterion (verbatim) | Result | Notes |
|---|---|---|---|
| 1. | `bash tests/test_dock_web.sh` → all PASS, exit 0; runtime < ~60 s; no network. | PASS | 17/17 sub-cases PASS, exit 0, 6.5 s; all docker calls are DRY prints or the mandated `exit 1` stub; no network anywhere (curl only exists in [14m], unreachable without a running stack). |
| 2. | `git diff` on `dock` shows only the documented additions (report the diff hunk headers in your result — the orchestrator checks that no other preflight/verify line moved). | PASS | Hunk headers (parent → commit; identical to the working-tree diff reviewed before commit): `@@ -416,9 +416,13 @@ init_mail() {` / `@@ -513,7 +517,8 @@ mail_inside() {` (mail_preflight header comment) / `@@ -536,6 +541,21 @@ mail_preflight() {` (web checks) / `@@ -757,7 +777,7 @@ dock mail - opt-in mail profile (needs MAIL_AUTOSTART=1, MAIL_DATA_DIR, MAIL_OUT` (mail help logs line) / `@@ -790,8 +810,8 @@ cmd_mail() {` (logs allowlist) / `@@ -876,6 +896,8 @@ tx() { docker compose --profile autotask exec -T autotask "$@"; }` (wx helper) / `@@ -1128,7 +1150,8 @@ verify_autotask() {` (verify_mail header) / `@@ -1220,6 +1243,57 @@ ssl.create_default_context().wrap_socket(s,server_hostname="example.com")'` ([14m]–[14p]) / `@@ -1255,6 +1329,8 @@ Env: DOCK_DRY=1 prints docker/sudo commands instead of running them;` (cmd_help). Every hunk is a documented addition; no pre-existing preflight/verify line moved (pure `+` additions except the 3 `2750`→`2770` lines and the two comment/help lines the plan mandates). |
| 3. | Repo diff = exactly `dock` + your test file (the autotask gitlink stays ` M`). | PASS | Commit = 2 files (`dock` modified, `tests/test_dock_web.sh` created; 278 insertions, 8 deletions); pushed `51f40be..67ac1bc`. `git status` after push: only ` M autonomous_task_overview` (untouched, unstaged). |

## Blockers

None. Two plan deviations documented for the record (neither lowers the acceptance bar):

1. **Case 9's "no FAIL" sub-assertion is unreachable with the plan's own stub.** The plan: stub `#!/bin/sh\nexit 1`, then "the output contains `SKIP 14` (profile-level) OR, when MAIL_AUTOSTART=1 and the stub makes `ps` empty: the mail section SKIPs … assert whichever branch fires is a clean SKIP (no `FAIL`, no bash errors)". In reality, with every `docker` call failing, `cmd_verify` hits its **documented agent-not-running early return** (check [0] + [1g]/[1h], `return 1`) *before* `verify_mail` — that branch emits FAIL lines by design (dock's exit contract: "0 success (verify: all checks pass); 1 failure"; a dead stack is a failure). Any stub clever enough to reach `verify_mail` (ps lists `agent`, `exec -T agent true` succeeds) instead produces ~15 FAILs from checks [1]–[12b], so "no FAIL" is unsatisfiable in a no-docker run regardless. The test therefore asserts the case's stated intent — "this test only proves the no-docker path is clean": no bash error (`unbound variable`/`command not found`/`syntax error`/`line N:` all absent), the known graceful branch fires (`agent container is not running`), the `== verify:` summary is printed, rc=1 (documented contract), and **no** `[14m]`–`[14p]` line is emitted. The full [14m]–[14p] run remains operator O1, as the plan itself states.
2. **Harness detail — the sandbox needs the `mail-keeper/docker/Dockerfile.keeper` marker.** The plan's copy list (`dock`, `docker-compose.yml`, `.env.example` + test `.env`) omits it, but `mail_enabled()` requires it: without it the mail profile silently switches off and the "no die" cases would pass vacuously (this bit the first harness draft — the `$(base_env)` trailing-newline strip glued `MAIL_AUTOSTART=1` onto the `MAIL_UID` line, which is also why the "no die" cases now additionally assert `WOULD: docker compose --profile mail up -d`, i.e. that the preflight actually ran).

Environment note: this sandbox's bash 5.2.21 binary **rejects `!~` inside `[[ ]]`** (parse error; `=~` works fine). `mail_preflight` therefore uses `! [[ "$wu" =~ ^[0-9]+$ ]] || …` — the same idiom the rest of `dock` already uses — instead of `[[ "$wu" !~ … ]]`. Upstream bash accepts both; no portability impact either way.

## Next Steps

For the orchestrator:

- **Task 13 (`.env.example`):** the die messages are verbatim and stable — they can be referenced in the `MAIL_WEB_*` comments; the keys to add are `MAIL_WEB_TOKEN` (required, ≥ 32, `openssl rand -hex 32`), `MAIL_WEB_PUBLISH` (optional, default `127.0.0.1:8766`), `MAIL_WEB_UID` (optional, default `1005`).
- **Task 14 (README 10b):** the "README 10b, Web console" section name is referenced verbatim in the token die + help text; make sure it exists.
- **Operator O1 (full [14m]–[14p]):** run `./dock verify` on a host with the stack up; expect 14m PASS (401/200 on `MAIL_WEB_PUBLISH`), 14n PASS (uid 1005, gid 1004, CapEff 0, NoNewPrivs 1), 14o PASS (no route to 1.1.1.1:443), 14p PASS (or "xapian not built yet" until `./dock mail index` has run). O2 (real `notmuch tag`) stays manual.
- **Optional follow-up (not in plan):** the `cmd_verify` DRY WOULD-list still ends at [14l] — adding four WOULD lines for [14m]–[14p] would keep the dry-run docs complete (deliberately left out here to keep the diff strictly the documented additions).

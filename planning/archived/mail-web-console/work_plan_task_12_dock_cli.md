# Task Plan: Dock CLI (preflight, verify 14m–14p, wx helper)

**Purpose:** Task 12 of 16 in the mail-web-console work plan: the operator surface for the console in the `dock` CLI — preflight validation of the new `.env` keys, a `wx` exec helper, the `./dock verify` checks [14m]–[14p], and `./dock mail logs` coverage of the two new services.

## Objective

Modify `/workspace/docker/opencode_dock/dock` (branch `feat/mail-web-console`; Tasks 10–11 committed) so that `./dock up`/`./dock init`/`./dock mail ...` die with actionable, key-naming messages on bad console config, `./dock verify` reports the console's health/identity/egress/write-scope, and `./dock mail logs mail-web` works.

## Context

- **Repo/branch:** `/workspace/docker/opencode_dock`, branch `feat/mail-web-console` (the ` M` autotask gitlink stays as-is; commit only `dock` + your test; `OC:` prefix; push after).
- **READ FIRST — the functions you extend (line numbers from the current file):**
  - `mail_preflight()` (lines ~516–543): the pattern to extend — loop over required keys with `die "$k in .env is empty: … or set MAIL_AUTOSTART=0 to skip the mail profile"`-style messages; `env_file_get` for .env lookup; the MAIL_UID checks at the end (reject 0/gateway/agent). Add the web checks INSIDE `mail_preflight` (the console is part of the mail profile — no separate enable flag), after the existing checks.
  - `autotask_preflight()` (lines ~478–487): the token/publish message style to mirror (token ≥ 32 chars with the `openssl rand -hex 32` hint; publish `IP:PORT|PORT` regex `^([0-9]{1,3}(\.[0-9]{1,3}){3}:)?[0-9]{1,5}$`).
  - exec helpers (lines ~875–878): `tx()` autotask, `mx()` mail-keeper, `sx()` mail-sync — add `wx()` for mail-web in the same style + one-line comment.
  - `verify_mail()` (lines ~1133–1223): the check style — `vres PASS|FAIL|SKIP <id> "message"`; [13j] (lines 1116–1128 of `verify_autotask`) is the exact 401/200 console check to mirror (token only via a 0600 `mktemp` curl header file, `curl -H "@$hf"`, cleanup); [14a] is the identity check (uid/gids/CapEff/NoNewPrivs via `sh -c` inside the container); [14k] is the no-curl python3 socket probe style (`py_tls`/`py_tcp`/`py_relay` heredoc strings, `sx python3 -c "…"`).
  - `cmd_mail` (line ~768) + `cmd_mail_help` (line ~751): check how `logs [svc]` validates the service name — if there is a hardcoded allowlist of compose service names, extend it with `mail-web` and `mail-web-relay`; if it passes through to `docker compose logs`, no change (report which).
  - `cmd_help` / usage text (line ~1232+): the mail profile description line — extend it to mention the web console (`MAIL_WEB_PUBLISH`, see README 10b).
- **Preflight rules (normative — mirror autotask + the plan's env contract):**
  - `MAIL_WEB_TOKEN`: required when the mail profile is enabled (same as AUTOTASK_WEB_TOKEN for autotask): empty or < 32 chars → `die "MAIL_WEB_TOKEN in .env is empty or shorter than 32 chars: set it (openssl rand -hex 32) — required by the mail web console (mail profile); there is no per-service opt-out (README 10b, Web console)"`. Look up env → `.env` (`env_file_get`), like the existing keys.
  - `MAIL_WEB_PUBLISH`: OPTIONAL (default `127.0.0.1:8766` is a safe loopback default) — if set, it must match the IP:PORT|PORT regex → `die "MAIL_WEB_PUBLISH in .env must look like IP:PORT or PORT (got '$pub')"`.
  - `MAIL_WEB_UID`: default `1005` when unset; must be numeric; must NOT equal `0`, `GATEWAY_UID`, `AGENT_UID`, or `MAIL_UID` → `die "MAIL_WEB_UID $wu must be a number different from 0, the gateway uid ($GATEWAY_UID), the agent uid ($AGENT_UID) and MAIL_UID ($MAIL_UID): fix it in .env"`. (Resolve `GATEWAY_UID`/`AGENT_UID` the same way `mail_preflight`'s existing MAIL_UID check does — reuse the surrounding resolution, do not invent new env handling.)
  - All three checks honor the `nowarn` variant (they are hard `die`s, not warns — `nowarn` only affects the token-presence WARN further down; position your additions so `mail_preflight nowarn` from `init_mail` still works).
- **Verify checks (normative — append to `verify_mail` after [14l], each `SKIP` when `mail-web` is not running (`docker compose --profile mail ps --status running --services | grep -qx mail-web` is false — note the profile is on, since verify_mail already early-SKIPs the whole [14] section when it isn't)):**
  - **[14m] console published:** exactly [13j]'s shape: resolve `MAIL_WEB_PUBLISH` (env → .env → default `127.0.0.1:8766`) + `MAIL_WEB_TOKEN` (env → .env); token missing → `SKIP 14m`; else 0600 header file, `curl` without token → want **401**, with token → want **200** (on `http://$pub/api/status`); PASS/FAIL messages name the publish address.
  - **[14n] identity:** `wx sh -c 'echo uid=$(id -u); echo gids=$(id -G); grep -E "^(CapEff|NoNewPrivs):" /proc/self/status'` (same `[14a]` pattern, with the shellcheck disable comment) → PASS iff `uid=<MAIL_WEB_UID or 1005>`, the MAIL_GID (or 1004) is in the gids, `CapEff: 0`, `NoNewPrivs: 1`; else FAIL with the captured output.
  - **[14o] no egress:** the image has python3 but no curl → reuse [14k]'s `py_tcp` string via `wx`: TCP connect to `1.1.1.1:443` must FAIL (internal net ⇒ no route); PASS "mail-web direct egress blocked" / FAIL otherwise. (No gateway check — mail-web has no gateway at all; do not copy [14d].)
  - **[14p] write scope (non-destructive probes):** two touch+rm dotfile probes: (a) `wx sh -c 't=/mail/run/.perm-probe-wx-$$; touch "$t" && rm -f "$t"'` → run/ writable (2770 chain); (b) xapian: `wx sh -c 'x="$(sed -n "s/^path=//p" /etc/notmuch-config 2>/dev/null || echo /notmuch)/xapian"; if [ -d "$x" ]; then t="$x/.perm-probe-wx-$$"; touch "$t" && rm -f "$t"; else true; fi'` → xapian writable when present, silent when the index is not built yet (SKIP-subcase wording: "xapian not built yet"). Both pass → PASS 14p "mail-web write scope: run/ and xapian/ writable (probe files created + removed)"; either fail → FAIL with which one. **Never** run a real `notmuch tag` here — that is operator O2.
- **Do NOT change:** any other preflight/verify check, the `dc`/`mc` helpers, `cmd_up`'s ordering (mail_preflight already runs there before `dc up` — your additions ride along), `cmd_down`, the autotask code paths.

## Tasks

### Task 1: `dock` (modify)
- **Do:** the `wx()` helper; the three `mail_preflight` additions (with the exact die messages above); the four verify checks [14m]–[14p]; the `mail logs` allowlist extension if one exists; the help-text line; AND the **`init_mail` mode change** (lines ~419–421): `mail_dir "$m/backup" 2750 "$mo"` → `2770`, `mail_dir "$m/notmuch" 2750 "$mo"` → `2770`, `mail_dir "$m/run" 2750 "$mo"` → `2770` (the group-writable chain that makes the web uid's trigger writes + action renames + xapian writes possible — global plan finding 5; the `$m` root and `tokens/`/`keeper/` modes are UNCHANGED, and the function's own comment about "existing content is never touched" still holds: re-running `./dock init` on a live host re-applies the modes to the three dirs only). Update the `mail_preflight` header comment (it currently says "dies … on an unsafe or missing mail config" — now includes the web console keys).

### Task 2: `tests/test_dock_web.sh` (create)
- **Do:** bash harness (conventions of `tests/update_sandbox.sh`: `set -uo pipefail`, `T=$(mktemp -d)`, trap cleanup, PASS/FAIL, non-zero exit on any FAIL). Harness mechanics: copy the repo's `dock` into a scratch DOCK_ROOT? — simpler and used by the existing sandbox test: run `DOCK_DRY=1` against the REAL repo with a fabricated `.env` in a temp copy of the repo root (copy `dock`, `docker-compose.yml`, `.env.example` + write the test `.env`; `DOCK_ROOT=$T`; `WORKSPACE_DIR=$T/workspace` created empty; `SECRETS_DIR` etc. defaulted; the preflight is "pure computation, so it also runs in DRY mode" — per its own comment). Cases:
  1. **Happy:** `.env` with `MAIL_AUTOSTART=1`, `MAIL_DATA_DIR=$T/maildata` (absolute, outside workspace — create it), `MAIL_OUT_DIR=$T/mailout`, `MAIL_OWNER_ADDRESS=a@b.example`, `MAIL_WEB_TOKEN=<40 hex chars>`, `MAIL_UID=1004` → `./dock up` (DRY) runs the preflight without dying on web keys (assert: no die line mentioning `MAIL_WEB_`; the command reaches the later stages / prints the would-commands; the harness greps stderr for the absence of the three key names in die messages).
  2. **Token empty:** same minus the token → non-zero exit, stderr contains `MAIL_WEB_TOKEN` and `32 chars`.
  3. **Token short:** 16-char token → same die.
  4. **Publish bad:** `MAIL_WEB_PUBLISH=not-an-ip:xx` → die containing `MAIL_WEB_PUBLISH`.
  5. **Publish OK variants:** unset (default) and `192.168.122.10:8766` and `8766` → no die on publish.
  6. **UID collisions:** `MAIL_WEB_UID=0` → die naming `MAIL_WEB_UID`; `=1004` (MAIL_UID) → die; `=1002` (GATEWAY_UID default) → die; `=1001` (AGENT_UID default) → die; `=1005` → no die.
  7. **Profile off:** `MAIL_AUTOSTART` unset (and not in env) → the web checks are skipped entirely (empty token + bad uid do NOT die; assert the NOTE "mail profile off" line instead).
  8. **`mail_preflight nowarn` path + init_mail modes:** invoke `./dock init` (DRY, non-root) with case 1's valid config → (a) no web die; (b) the printed `mail_dir` commands contain `chmod 2770` for `backup`, `notmuch`, and `run` (three occurrences, e.g. `... run chmod 2770 <dir>`) and `chmod 2770` does NOT apply to `tokens` (0700) or `keeper` (0700) — assert the exact mode-per-dir mapping from the printed lines (`tokens` → `0700`, `keeper` → `0700`, `backup|notmuch|run` → `2770`, `$m` root → `0751`).
  9. **Verify SKIP path (no docker):** put a stub `docker` executable on PATH (`#!/bin/sh\nexit 1` — every `docker` call fails) + a valid `.env`; run `./dock verify` (DRY? verify needs no DRY) → it must not crash; the output contains `SKIP 14` (profile-level) OR, when MAIL_AUTOSTART=1 and the stub makes `ps` empty: the mail section SKIPs (`mail profile disabled or mail-keeper not running`) — assert whichever branch fires is a clean SKIP (no `FAIL`, no bash error). (The full [14m]–[14p] run is operator O1 — this test only proves the no-docker path is clean.)
  10. **Syntax:** `bash -n dock` clean; `shellcheck dock` if available (report if absent).
- **Acceptance:**
  1. `bash tests/test_dock_web.sh` → all PASS, exit 0; runtime < ~60 s; no network.
  2. `git diff` on `dock` shows only the documented additions (report the diff hunk headers in your result — the orchestrator checks that no other preflight/verify line moved).
  3. Repo diff = exactly `dock` + your test file (the autotask gitlink stays ` M`).

## Out of Scope
- `./dock mail web` subcommand (logs cover it), verify checks that mutate state (the real-tag test is operator O2), compose changes (Task 11), docs (Task 14).

## Notes
- The die messages are part of the acceptance contract for dock Task 13's `.env.example` comments and Task 14's README — keep the exact wording above (operators will be grepping for the key names).
- Result file: `planning/mail-web-console/dev_task_12_dock_cli.md` (task number 12).

# LATEST REPORT — qa-docker-monitor

- **Project name:** qa-docker-monitor (hybrid QA monitoring of PostgreSQL)
- **Date/time of update:** 07.12.2026 (YTY MASTER permanent documentation/report/skill sync)
- **Current version:** No version file or Git tag exists. Unversioned QA/DevOps project; PostgreSQL 16 service container baseline `postgres:16.16-alpine3.24`. `git describe --tags --always` = `6124392` before the security-image fix.
- **Working directory:** `D:\SSD-HDD\QA\YTY_Project\GitHub\qa-docker-monitor`.
- **Last checkpoint:** `main` @ `34b6e02271ec6a6a88b68c8ff7f680588562575a` (local, not yet pushed), one commit on top of `61243929829695fb0d910866301de6fc7559dd73`.

## DONE
- PostgreSQL health signal based on real `CREATE TABLE IF NOT EXISTS` / `INSERT` / exact `SELECT` read-back of a unique per-run marker derived from `GITHUB_RUN_ID` and `GITHUB_RUN_ATTEMPT` — not a port ping.
- Windows/Jenkins-compatible `monitor.bat` path with per-run marker, isolated PowerShell contract harness using `docker.cmd`/`curl.cmd` doubles, and a stable `CI / Required gate`.
- Independent container-security workflow: Trivy fixable-CRITICAL check, `gosu` extraction, pinned `govulncheck` reachability proof, CycloneDX SBOM and saved evidence.
- GitHub Actions workflows (`main.yml`, `container-security.yml`, `telegram-test.yml`), Dependabot, CODEOWNERS, PR template, incident Issue Form, incident runbook and monitoring-boundary doc.
- **07.12.2026:** PostgreSQL baseline image moved `16.15-alpine3.24` → `16.16-alpine3.24` in all four pinned locations, unblocking the red `Security / PostgreSQL image` signal on `main`.

## WORKING
- No in-flight code change remains: the image bump is complete and verified locally; only the GitHub-side `push` (owner approval) is outstanding.

## FIXED
- **`SECURITY / POSTGRESQL IMAGE` was failing on `main` since run `47649423152` (2026-12-06 12:28 UTC).** Root cause chain, from the run's own artifacts:
  1. `postgres:16.15-alpine3.24` ships `gosu` 1.19, built against `github.com/moby/sys/user@v0.1.0`.
  2. Pinned `govulncheck v1.1.4 -mode=binary` now reports reachable vulnerability **GO-2026-6686** (`user.GetExecUser`, `user.GetExecUserPath`, `user.ParseGroupFilter`), fixed in `moby/sys/user@v0.4.1`, and exits `3`.
  3. The step is `continue-on-error: true`, so its **outcome** becomes `failure`; the policy step requires `GOSU_REACHABILITY_OUTCOME == success`, declared "gosu reachability evidence is incomplete" and exited `1`, which then failed `Enforce PostgreSQL image security result`.
- **Fix:** baseline bumped to `postgres:16.16-alpine3.24`, which ships `gosu` 1.20 built against `github.com/moby/sys/user@v0.4.1` (verified in `go.mod` at tag `1.20` and in the extracted binary). Files changed: `.github/workflows/main.yml` (service image + `POSTGRES_CLIENT_IMAGE`), `.github/workflows/container-security.yml` (`POSTGRES_IMAGE` in the security job and in the Telegram notify job), `README.md` (documented baseline + "update both files together" rule).

## VERIFIED
- **govulncheck reachability, real binary-mode runs (this host, `golang:1.26-alpine`, pinned `govulncheck@v1.1.4`):**
  - `gosu` from `16.15-alpine3.24` → `GO-2026-6686` via `moby/sys/user@v0.1.0`, "affected by 1 vulnerability", **exit 3** (reproduces the CI failure).
  - `gosu` from `16.16-alpine3.24` → "No vulnerabilities found.", "affected by 0 vulnerabilities", **exit 0** (policy's required proof).
- **Trivy on `postgres:16.16-alpine3.24`** (local, `--severity CRITICAL --ignore-unfixed`): Alpine layer 0 CRITICAL; `usr/local/bin/gosu` retains **1 CRITICAL `CVE-2025-68121`** (`stdlib` go1.24.6, TLS session resumption) — exactly the case the workflow tolerates when reachability proof shows 0 affected symbols.
- **Policy arithmetic replayed with the workflow's own `jq` filters** against real Trivy JSON: `raw=1 gosu_tls=1 other=0` → no blocking finding outside the reachability-qualified gosu CVE.
- **PostgreSQL contract on the new image (local `docker run postgres:16.16-alpine3.24`):** `pg_isready` OK; `CREATE TABLE IF NOT EXISTS robot_log(...)`, marker `INSERT`, exact `SELECT count(*)` → `MATCH_COUNT=1`; `SELECT version()` = `PostgreSQL 16.16 on x86_64-pc-linux-musl`.
- **`pwsh -NoProfile -File ./tests/monitor-contract.ps1`** → `Windows monitor contract: all scenarios passed.`, **exit 0** (all five scenarios), unchanged by the bump.
- **Workflow YAML parse check** (PyYAML, all three workflow files) → jobs and triggers resolve, `YAML OK`.
- No `16.15` reference remains in `.github/workflows/`.

## CHANGED
- `.github/workflows/main.yml`, `.github/workflows/container-security.yml`, `README.md`, `LATEST_REPORT.md`. No secrets or credential values were read or written; no database, server or Telegram transport was touched.

## BLOCKED
- **`git push` not performed**: pushing to `main` requires explicit owner approval, so no GitHub-side run has yet confirmed the fix end to end.
- The scheduled synthetic PostgreSQL path and the independently managed production/long-lived database were not contacted; a green run proves the monitoring contract in a GitHub-hosted runner, not the availability of someone else's database.

## REMAINING
- Push the fix and confirm `Security / PostgreSQL image` + `CI / Required gate` turn green on `main` with a real run ID.
- Watch for the next `gosu`/stdlib drift: `CVE-2025-68121` is tolerated only while binary-mode `govulncheck` proves 0 reachable vulnerabilities, so any new reachable finding in `gosu` will (correctly) re-open the gate.
- Consider pinning the image digest (`sha256:f2f98726820d0342055351c6e9d36e705f5bfffb3dd53ff556325114b08afb6d` for `16.16-alpine3.24`) so a silent re-tag cannot change `gosu` provenance.

## NEXT
1. Owner approves push of the image bump; confirm the security workflow and aggregate gate.
2. Re-run the Windows contract harness after any change to `monitor.bat` or the workflow orchestration.
3. Continue the YTY MASTER cycle: IMPLEMENT → TEST → FIX → VERIFY → UPDATE DOCUMENTATION → SAVE REPORT → SAVE SKILL → CLEANUP → DONE → NEXT.

## Git branch / SHA
`main` @ `34b6e02271ec6a6a88b68c8ff7f680588562575a` — one local commit on top of `61243929829695fb0d910866301de6fc7559dd73`, **not pushed** (awaiting owner approval). No tags.

## Test / build results
- 07.12.2026: `govulncheck -mode=binary` on both `gosu` binaries → exit 3 (`16.15`) vs exit 0 (`16.16`) — real execution, evidence above.
- 07.12.2026: `trivy image --severity CRITICAL --ignore-unfixed` on `postgres:16.16-alpine3.24` → 1 tolerated gosu CRITICAL, 0 others.
- 07.12.2026: `pwsh -NoProfile -File ./tests/monitor-contract.ps1` → exit 0, all five scenarios passed.
- 07.12.2026: PostgreSQL 16.16 `CREATE/INSERT/SELECT` read-back → `MATCH_COUNT=1`.
- No build step exists in this project; CI results are documented per run ID, not by badge.

## Active constraints and permissions
- Database health owns the exit code; Telegram is only an observability transport and cannot turn a healthy DB red or hide a real DB failure.
- PR validation does not send operational Telegram alerts; `CI / Required gate` cannot be green if an upstream required signal failed.
- No secrets in source control or reports: `TELEGRAM_BOT_TOKEN`/`TELEGRAM_CHAT_ID` (legacy `TG_TOKEN`/`TG_CHAT_ID`) and Jenkins credential IDs are referenced by name only; no values were read.
- Incident process forbids rerun-until-green, arbitrary sleeps and masking retries; at most one targeted diagnostic rerun after concrete evidence. No push/merge/publish/install/server change by this sync.

## Documentation save status
- Full documentation remains in the main folder (`README.md`, `CONTRIBUTING.md`, `SECURITY.md`, `docs/`, `tests/README.md`, `.github/`); the short report does not replace it. One root `LATEST_REPORT.md` and one root `SKILL.md` are published via the central tool with `--check` exit 0.

## YTY MASTER — permanent report / skill / documentation sync (07.12.2026)
ACTIVATE AUTO DOCUMENTATION. ACTIVATE AUTO REPORT. ACTIVATE AUTO SKILL SYNC.
KEEP LAST REPORT = 1. KEEP LAST SKILL = 1.
AUTO CLEANUP = ENABLED FOR MANAGED COPIES ONLY. PROJECT ISOLATION = STRICT. AUTO NEXT = ENABLED.
Canonical export: C:\Users\YTY\Pictures\REPORT\qa-docker-monitor — exactly two files: LATEST_REPORT.md and SKILL.md. No dated/archive/backup/competing versions.
Single managed mechanism: python D:\SSD-HDD\QA\YTY_Project\tools\sync_report_skill.py --project qa-docker-monitor (add --check to verify without writing). It is also the only publisher for all YTY projects; do not add another. Cycle: IMPLEMENT → TEST → FIX → VERIFY → UPDATE DOCUMENTATION → SAVE REPORT → SAVE SKILL → CLEANUP → DONE → NEXT. Saving is not a stop condition. Keep full project documentation in the main folder; never replace it with the short report. No secrets, tokens, passwords or private keys in any report.

# SKILL — qa-docker-monitor

## Purpose
Demonstrate an observable PostgreSQL health signal: a real per-run database write followed by an exact read-back marker, with Windows/Jenkins orchestration contract tests, independent container security checks and Telegram as an auxiliary transport only.

## Working paths
- Canonical project: `D:\SSD-HDD\QA\YTY_Project\GitHub\qa-docker-monitor`.
- Canonical export: `C:\Users\YTY\Pictures\REPORT\qa-docker-monitor` (exactly two files).
- Git: `main` @ `e373f8f4ad991eca6d5d13d6e731014ce0fc2044` (local commit, not yet pushed), no tags.
- Key files: `monitor.bat`, `tests/monitor-contract.ps1`, `tests/README.md`, `.github/workflows/main.yml`, `.github/workflows/container-security.yml`.

## Architecture
GitHub Actions runs a PostgreSQL 16 service container and executes `CREATE TABLE IF NOT EXISTS robot_log(...)`, `INSERT ... '<unique marker>'`, `SELECT count(*) ...` where the marker comes from `GITHUB_RUN_ID` + `GITHUB_RUN_ATTEMPT`; health requires exactly one matching row. The Windows contract harness injects `docker.cmd`/`curl.cmd` doubles into PATH and exercises `monitor.bat` scenarios with exit-code assertions. Container security is a separate workflow (Trivy, gosu binary, govulncheck reachability, CycloneDX SBOM). Aggregate `CI / Required gate` combines upstream signals; Telegram is best-effort.

## Decisions
- `monitor.bat` builds `EXPECTED_STATUS` from `BUILD_NUMBER`/`RUN_TOKEN` and reads only that marker; DB health owns the exit code.
- PR path runs SQL health + Windows contract but deliberately sends no operational Telegram alerts; scheduled runs do synthetic PostgreSQL health only.
- Security findings are evidence-backed and blocking for fixable CRITICAL; notification/cleanup failures never rewrite the health result.
- Baseline image is `postgres:16.16-alpine3.24` and is pinned in both `main.yml` and `container-security.yml`; bumping it is only safe when the new `gosu` clears `govulncheck -mode=binary` (16.15 → gosu 1.19 / `moby/sys/user` v0.1.0 fails on GO-2026-6686; 16.16 → gosu 1.20 / v0.4.1 passes).
- Synthetic GitHub-hosted check and separately managed Windows/Jenkins path are explicitly different boundaries.

## Dev / security rules
- Never treat an open port or process start as DB health; never let Telegram failure create or hide a DB signal.
- No secrets in source control or reports; reference secret names only and never print values.
- No arbitrary sleeps/retries or rerun-until-green; one targeted diagnostic rerun only after concrete evidence; keep original failed runs.
- No push, merge, publish, install or server change during a documentation sync.

## Available tools
`pwsh`, `tests/monitor-contract.ps1`, Docker/PostgreSQL CLI in CI, Trivy/govulncheck in the security workflow, GitHub Actions, Dependabot, and `python D:\SSD-HDD\QA\YTY_Project\tools\sync_report_skill.py --project qa-docker-monitor [--check]`.

## AUTOPILOT
RECOVER → IMPLEMENT → TEST → FIX → VERIFY → UPDATE DOCUMENTATION → SAVE REPORT → SAVE SKILL → CLEANUP → DONE → NEXT. Saving is not a stop condition; full docs stay in the main folder.

## Test order
1. Recover: `README.md`, `tests/README.md`, `docs/monitoring-boundary.md`, `docs/incident-runbook.md`, `LATEST_REPORT.md`.
2. Local contract: `pwsh -NoProfile -File ./tests/monitor-contract.ps1` (exit 0, all scenarios). **Passed 03.12.2026.**
3. CI checks: PostgreSQL write/read health, Windows monitor contract, container security, aggregate gate (from actual GitHub runs).
4. Publish report/skill with the central tool and `--check`.

## Context recovery
Read `README.md` for signal ownership, `tests/README.md` for the harness contract, `docs/monitoring-boundary.md` for what a green run does and does not prove, and `docs/incident-runbook.md` for triage. Check git SHA. Never read secret values.

## Handoff
State whether the contract harness was actually run and its exit code, and distinguish it from a live database check or a CI run. Keep synthetic and separately managed paths separate in every claim.

## Report rules
One root report and one root skill; publish only via `sync_report_skill.py`; exactly two files in the export folder; no dated/archive/competing versions; no secrets, tokens, passwords or private keys.

## Limitations
The harness uses command doubles and does not prove a real PostgreSQL instance is healthy. A green scheduled run proves only the contract in a GitHub-hosted runner, not availability of an external production database. Live CI state was not verified in this sync.

## Canonical state doc reference
`docs/monitoring-boundary.md` (synthetic vs managed paths), `docs/incident-runbook.md` (triage), `tests/README.md` (contract harness), `SECURITY.md`, `README.md`, `LATEST_REPORT.md`.

## YTY MASTER — permanent report / skill / documentation sync (03.12.2026)
ACTIVATE AUTO DOCUMENTATION. ACTIVATE AUTO REPORT. ACTIVATE AUTO SKILL SYNC.
KEEP LAST REPORT = 1. KEEP LAST SKILL = 1.
AUTO CLEANUP = ENABLED FOR MANAGED COPIES ONLY. PROJECT ISOLATION = STRICT. AUTO NEXT = ENABLED.
Canonical export: C:\Users\YTY\Pictures\REPORT\qa-docker-monitor — exactly two files: LATEST_REPORT.md and SKILL.md. No dated/archive/backup/competing versions; old OneDrive paths are superseded but not deleted automatically.
Single managed mechanism: python D:\SSD-HDD\QA\YTY_Project\tools\sync_report_skill.py --project qa-docker-monitor (add --check to verify without writing). It is also the only publisher for all YTY projects; do not add another. Cycle: IMPLEMENT → TEST → FIX → VERIFY → UPDATE DOCUMENTATION → SAVE REPORT → SAVE SKILL → CLEANUP → DONE → NEXT. Saving is not a stop condition. Keep full project documentation in the main folder; never replace it with the short report. No secrets, tokens, passwords or private keys in any report.

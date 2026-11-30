# GitHub Actions Browser Recovery Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Restore community collection, daily aggregation and weekly analysis without unnecessary browser installation, and collect music-show wins before final weekly analysis.

**Architecture:** Keep the frozen worker dependencies. Pin the browser-dependent community job to Ubuntu 24.04 and install Chromium directly so installer errors remain visible. Remove browser setup from HTTP/analysis jobs. Call the existing music-show workflow as a final-analysis prerequisite rather than relying on independent cron timing.

**Tech Stack:** GitHub Actions YAML, uv, Python 3.12, Scrapling 0.4.7, Playwright 1.58.0.

**Spec:** User's 2026-11-30 repair request, captured in the incident evidence and constraints below.

## Incident evidence and constraints

- Production failures: community run `44390911866`, daily run `46308536601`, weekly run `46312631945`; all failed at `scrapling install` before the intended command.
- Diagnostic run `46374650816` compares the exact frozen dependencies without secrets or database access. Ubuntu 26.04 fails with `Playwright does not support chromium on ubuntu26.04-x64`; Ubuntu 24.04 installs Chromium/dependencies and launches the browser successfully.
- Only DC/TheQoo/Instiz collectors use `StealthyFetcher`; Melon, Hanteo and music-show news use HTTP `Fetcher`. Weekly analysis and aggregation do not launch browsers.
- Do not change billing, credentials, dependency constraints, `uv.lock`, frontend code or database schemas.
- Keep existing final/interim date calculation, workflow manual entry points, data semantics and per-job timeouts.
- Music-show collection must complete successfully before a final analysis starts. Interim analysis must still run when this prerequisite is intentionally skipped. A failed or cancelled prerequisite must block final analysis.
- Use a fix branch based on clean `origin/main`; the separate diagnostic branch must not be merged.

## Task 1: Restore browser setup boundaries

**Files:** `.github/workflows/collect-6h.yml`, `collect-daily.yml`, `analyze-weekly.yml`, `melon-chart.yml`, `melon-top100.yml`, `backfill-melon-chart.yml`, `backfill-music-show-wins.yml`.

**Interfaces:** Existing worker CLI commands and frozen dependencies remain unchanged.

- [x] Reproduce the failure with visible `python -m playwright install chromium` output on Ubuntu 26.04 and compare with Ubuntu 24.04.
- [x] Set the community `collect` job's runner to `ubuntu-24.04`.
- [x] Replace its `scrapling install` command with `uv run python -m playwright install --with-deps chromium`.
- [x] Remove the six other `uv run scrapling install` steps, including their step-specific `working-directory` keys where applicable.
- [x] Validate YAML and Actions expressions with actionlint; run the existing worker tests and static checks.
- [x] Confirm browser setup is present only in the browser-dependent job and no dependency/lockfile changed.

## Task 2: Guarantee final-analysis ordering and verify recovery

**Files:** `.github/workflows/analyze-weekly.yml`, `.github/workflows/backfill-music-show-wins.yml`, this plan.

**Interfaces:** The reusable music-show workflow accepts repository secrets already used by its manual job. The weekly `bounds` job produces `ws`, `we`, `kind`; final `music-show-wins` depends on `bounds`; `analyze` consumes those outputs and depends on both jobs.

- [x] Preserve `workflow_dispatch` on music-show collection; replace the obsolete independent Sunday 23:00 UTC schedule with `workflow_call` and explicitly declare its existing secrets.
- [x] Move the existing week-bounds step into a lightweight `bounds` job without changing its calculation.
- [x] Call the music-show workflow only for `needs.bounds.outputs.kind == 'final'`, passing the existing CF/Gemini/Discord secrets explicitly.
- [x] Gate analysis with `!cancelled() && needs.bounds.result == 'success' && ((needs.bounds.outputs.kind == 'final' && needs.music-show-wins.result == 'success') || (needs.bounds.outputs.kind == 'interim' && needs.music-show-wins.result == 'skipped'))`.
- [x] Retain the analysis job's checkout, frozen environment setup and failure notification, and read week arguments from `needs.bounds.outputs`.
- [x] Verify final/interim/skipped/failure/cancellation cases and the unchanged date calculations, then obtain independent code review.
- [ ] Push the reviewed fix, run CI and the repaired workflows, and inspect actual collector/aggregate/analysis outcomes before claiming production recovery.
- [ ] Record exact applied commit/run links, observed recovery and any unresolved source-data limits in SecondBrain; distinguish implementation, CI and live data verification.

## Verification before integration

- Worker baseline: 979 tests passed; ruff passed; pyright reported 0 errors.
- All workflow YAML parsed; actionlint v1.7.12 passed for all seven modified workflows.
- Existing bounds shell script is byte-identical to main; analysis gate passed 96 final/interim/invalid-kind × dependency-status × cancellation combinations.
- [OS comparison](https://github.com/his-0203/idol-sight/actions/runs/46374650816): Ubuntu 26.04 unsupported; Ubuntu 24.04 browser installation and launch successful.
- [Actual fetcher smoke test](https://github.com/his-0203/idol-sight/actions/runs/46375085303): the replacement `playwright install --with-deps chromium` command plus Playwright and Scrapling StealthyFetcher/Patchright localhost fetch all succeeded on Ubuntu 24.04. No production secrets or DB access used.
- Independent review approved the workflow diff and gate; no code blockers.
- Before recovery, production status API showed 39/39 community combinations stale (last successes 2026-11-18 UTC), last aggregate `2026-11-18T02:00:00Z`.
- Integration and live recovery are pending; successful diagnostics do not by themselves establish fresh production data.

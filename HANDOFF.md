# HANDOFF — ci/2-transit-only-actions (base: main)

Goal: GitHub Actions transit-only per doctrine v3.59 (issue #2).
Issue: https://github.com/chrishacia/TwitchGrabBits/issues/2
Brief: `/Users/sevensparxx/dev/_fleet/coder-hooks/briefs/deploy-sweep/TwitchGrabBits.md`
Run: `/Users/sevensparxx/dev/_fleet/runs/tgb-ci-2b`

Plan (jobs: keep / mock / move-local / remove):
- `ci.yml` → `validate`: KEEP (lint, typecheck, unit on jsdom+fake-indexeddb mocks, check-only build). Added `timeout-minutes: 10`. No `services:`, no DB/compose/browser suites — none existed.
- `release.yml` → `release`: KEEP (release-please + artifact zip). Added `timeout-minutes: 10`. Untouched otherwise.
- Nothing to mock (tests already mocked) and nothing to move local (no heavy/E2E suites exist). Nothing removed.
- One-command local run: `pnpm local:full` (= lint && typecheck && test && build). Documented in `docs/RUNBOOK.md` (new) with CI-vs-local-vs-server-driver table. README Testing section points at it.

Done:
- `.github/workflows/ci.yml`: +`timeout-minutes: 10` on `validate`.
- `.github/workflows/release.yml`: +`timeout-minutes: 10` on `release`.
- `package.json`: +`local:full` script (no new deps).
- `docs/RUNBOOK.md`: new (prereqs, command, steps, reset/clean, CI vs local vs driver table).
- `README.md`: Testing section links `pnpm local:full` + RUNBOOK.
- Workflow validation: actionlint not installed, `npx --yes actionlint` disallowed, no pyyaml/js-yaml available → validated by edit-diff review + grep (2-line additive change, correct indent). Named here as the honest limit.

Done (checks):
- `pnpm local:full` exit 0 — lint OK, typecheck OK,
  `Test Files 5 passed (5) / Tests 16 passed (16)`,
  `wxt build` OK (`Built extension in 2.129 s`, chrome-mv3 output).
- Docker not needed: repo has no compose/DB/browser suites, so the
  local run was exercised directly (no Docker try needed).

Left:
- Nothing. Commits `d6c05a3` + `e1fc9bb` pushed? NO — wrapper pushes
  with explicit refspec and opens/updates the draft PR. Report written
  at `/Users/sevensparxx/dev/_fleet/runs/tgb-ci-2b/report.md`.

Next step: record `pnpm local:full` outcome above, then commit as
Christopher Hacia <git@chrishacia.com> with `(#2)` subject suffix;
write `/Users/sevensparxx/dev/_fleet/runs/tgb-ci-2b/report.md`.

Resume: branch `ci/2-transit-only-actions`, base `main`. Wrapper pushes
(explicit refspec) and opens/updates the draft PR. Do NOT merge; PR body
says `Refs #2`; workflow PRs wait for Thor's GO.

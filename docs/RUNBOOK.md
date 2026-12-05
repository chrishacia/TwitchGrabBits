# Runbook — TwitchGrabBits

## One-command local run

Prereqs: Node 22, pnpm 11 (`pnpm install --frozen-lockfile` first).

```sh
pnpm local:full
```

What it runs, in order:

| Step | Command | Notes |
| ---- | ------- | ----- |
| Lint | `pnpm lint` | ESLint, zero warnings |
| Type check | `pnpm typecheck` | `tsc --noEmit` |
| Unit tests | `pnpm test` | Vitest; IndexedDB is mocked via `fake-indexeddb`, DOM via `jsdom` — no real browser, DB, or network |
| Production build | `pnpm build` | `wxt build`; output under `.output/` |

There are no heavy suites in this repo (no real DB, compose stack,
Docker image builds, or browser/E2E suites), so the local run is the
same set of checks CI runs. If heavy suites are added later, they go
here — never into GitHub Actions.

## Reset / clean

```sh
pnpm clean 2>/dev/null || rm -rf .output .wxt
```

`clean`/`down`: this repo runs no containers, volumes, or dev servers,
so there is nothing to stop — deleting `.output/` (gitignored build
artifact) is a full reset. If dependencies look stale: `rm -rf
node_modules && pnpm install --frozen-lockfile` (never commit that).
Dev/test ports 5291+ do not apply; no local ports are used.

## CI vs local vs server driver

| Concern | CI (GitHub Actions, transit only) | Local (`pnpm local:full`) | Server driver (`chrishacia/studio-deploy`) |
| ------- | --------------------------------- | ------------------------- | ------------------------------------------ |
| Lint / typecheck / unit tests | Yes (`ci.yml`, mocked, 10 min timeout) | Yes, same commands | No |
| Production build | Yes, check-only in CI | Yes | Yes, on the VPS build hook (`pnpm build`) |
| Release notes / tagging | Yes (`release.yml`, release-please, 10 min timeout) | No | Consumes the pushed sha |
| Heavy / E2E / real-service tests | Never in CI | Here, if ever added | Driver runs full build + smoke only |
| Deploy | Never in CI | Never | Driver only (Thor-gated) |

Refs #2. Deploy hook spec lives in
[issue #2](https://github.com/chrishacia/TwitchGrabBits/issues/2);
the thin caller + hook land once `chrishacia/studio-deploy` ships.

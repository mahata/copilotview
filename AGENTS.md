# Agent guide

## Project map

copilotview is a local-only browser for Copilot session history. Treat session-state source files as read-only; the SQLite index is disposable. Do not send session data to external services.

- `src/cli.ts`: CLI entry point; `src/server/app.ts`: Hono API and static serving.
- `src/indexer/`: session metadata, event, checkpoint, and usage parsing.
- `src/db/`: SQLite schema, index writes, search, statistics, and trends.
- `web/`: React application built with Vite; `web/src/api.ts` mirrors server response types.
- `tests/`: Vitest tests, including CLI, packaging, and static website checks.
- `site/`: separate, build-free public website; not the React application.
- `scripts/` and `.github/workflows/`: bundling, packaging, releases, Homebrew, and Pages deployment.

## Development

Use Node.js 24+ (built-in `node:sqlite`) and the pnpm version pinned in `package.json`. Install with `pnpm install --frozen-lockfile`. Keep `pmOnFail: ignore` in `pnpm-workspace.yaml`: it prevents a multi-document lockfile that breaks GitHub dependency detection.

Run commands from the repository root:

```sh
pnpm test tests/events.test.ts
pnpm typecheck
pnpm lint
pnpm build
```

Replace the test path with the affected tests; `pnpm test` runs all tests. Do not insert `--` (`pnpm test -- <file>`): Vitest then ignores the filter and runs every test file. CI runs lint, typecheck, tests, build, and the bundled CLI smoke test on Node.js 24 and 26.

`pnpm serve` starts the API on `127.0.0.1:4178`; run `pnpm dev:web` separately for Vite, which proxies `/api` there. For isolated CLI work, pass `--source <fixture-dir> --index <temporary-db>` instead of using the default personal history and index.

After building, run `SMOKE_TEST_PORT=<free-port> scripts/smoke-test.sh dist/cli.js`. Choose an unused port: the default 4178 can hit an existing server and give a false pass.

## Change boundaries

- Bump `SCHEMA_VERSION` in `src/db/schema.ts` for schema changes. Migration drops and rebuilds indexed tables; do not migrate or modify the source session files.
- Keep response types in `web/src/api.ts` consistent with `src/types.ts` and `src/db/query.ts`; the frontend declares its own types rather than importing server code.
- Keep `site/` JavaScript-free with relative asset paths and illustrative data only. Its CSS/radio-button preview tabs and allowed markup are enforced by `tests/site.test.ts`.
- Edit source files, not generated `dist/` or `release/` output; both directories are ignored.

## Publishing

Pushes to `main` automatically release the next minor version after the highest `vX.Y.Z` tag only when the built CLI or web bundle differs from the newest published release. Versions live in tags; leave `package.json` at `0.0.0`. Documentation-only changes should not need a release.

The Release workflow also updates the Homebrew tap. Pages deploys only `site/` when that directory or its workflow changes on `main`; website-only changes do not release the application. See `README.md` for manual release and deployment procedures.

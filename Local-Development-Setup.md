[Home](Home) > [Local-Development-Setup](Local-Development-Setup)

# Local Development Setup

Complete, reproducible setup for a Leabhar developer. Every command below
exists in `package.json`; the flow mirrors `CONTRIBUTING.md` and the README
quickstart. Verified against the repo at wiki build time.

## Prerequisites

| Requirement | Version | Notes |
|---|---|---|
| Node.js | **>= 22** (`engines`); `.nvmrc` pins `22` | Use `nvm use` if you have nvm |
| npm | bundled with Node | `npm install` / `npm ci` |
| SQLite | none to install | SQLite is a file on disk via better-sqlite3; there is no database server |
| `makensis` (NSIS) | optional | Only for `npm run build:installer` (Windows installer). Not needed for development |
| Python 3 | optional | Only for `npm run catalogue:extract` (developer-only catalogue tooling) and fixture generation |
| Playwright browsers | optional | Only for `npm run test:e2e` — `npx playwright install chrome` |

No Docker, no services, no accounts.

## Clone and install

```bash
git clone https://github.com/aiscimi-code/Leabhar.git
cd Leabhar
npm install
```

Expected: a populated `node_modules/`. On a fresh clone this also builds the
`better-sqlite3` native binding (see "Common setup failures" if it doesn't).

## Configure (optional)

```bash
cp .env.example .env
```

The defaults work with no `.env` at all — see [Configuration](Configuration)
for the full variable list. `.env` and `.env.local` are gitignored; never
commit them.

## Initialise the database

```bash
npm run db:migrate
```

Runs `tsx src/db/migrate.ts`: applies the 62 SQL migrations in `drizzle/` to
`DATABASE_PATH` (default `./data/accounting.db`). Expected output:
`Migrations applied.`

Note: migrations also run automatically on the first `getDb()`/`openBook()`
call, so a packaged install never runs this step — but running it explicitly
gives you a clear, early failure if something is wrong.

## Seed demo data (optional)

```bash
npm run db:seed                  # demo limited company
npm run db:seed -- --sole-trader # demo sole trader
npm run db:seed -- --partnership # demo partnership
```

Runs `tsx src/db/seed/run.ts`: creates a new demo company each time (safe on an
empty database; the UI labels it as demo data). Prints the company id, entity
type, and transaction/document/supplier/customer counts.

## Run the app

```bash
npm run dev
```

Starts `next dev` on http://localhost:3000. **First run / first visit:** you
are redirected to `/login`, which renders in **setup mode** when no user exists
yet (`src/app/login/page.tsx`: `userCount(db) === 0` → `<LoginForm
mode="setup">`). Create the first local user (display name, username ≥ 2
chars, password ≥ 8 chars; role `owner`, member of all existing companies) via
`setupAction` in `src/app/login/actions.ts`. You are then logged in — the
session cookie `leabhar-session` is set (httpOnly, sameSite=lax, 30 days).
Subsequent visits show the login form instead.

Other run modes:

| Mode | Command | Notes |
|---|---|---|
| Development server | `npm run dev` | Hot reload; `next dev` |
| Production build + server | `npm run build` then `npm start` | `next build` (standalone output) + `next start` |
| CLI | `npm run cli -- <command> [flags]` | `tsx src/cli/reconcile.ts`; 125 commands + sub-modules; `--format json\|human` |
| Rules CLI | `npm run cli:rules -- <command>` | `tsx src/cli/irishRules.ts`; 13 commands |
| Build rules store | `npm run rules:build` | `tsx scripts/rules-build.ts`; writes `rules/rules.db` |
| Package (standalone) | `npm run build:package` | `node scripts/build-package.mjs` → `dist/leabhar` |
| Installer (Windows) | `npm run build:installer` | `makensis scripts/installer.nsi` |
| E2E smoke | `npm run test:e2e:smoke` | Playwright; starts `next dev` on port 3100 against `data/e2e` |

## Verify the installation

```bash
npm run typecheck
```

`tsc --noEmit`. Expected: exit 0, no output. **Currently passing on `main`**
(measured ~3 s at wiki build time).

```bash
npm test
```

`vitest run`. **Currently red on `main`**: 26 of 3697 tests fail in 17 of 238
files, all clustered in `src/domain/rules/` (catalogue re-extraction drift, a
Schedule 6 parser gap, a rule-version overlap, environment-specific SQLite
error text, and three tests exceeding the default 5 s timeout). This is a known
state of the branch, not a setup problem on your machine — see
[Known-Limitations-and-Debt](Known-Limitations-and-Debt) for the root-cause
breakdown. The full suite takes ~35 minutes; to iterate on one area:

```bash
npx vitest run src/domain/vat          # one directory
npx vitest run src/domain/money.test.ts # one file
npm run test:watch                     # watch mode
npm run verify:accounting              # vitest run --reporter=verbose
```

The documented gate (AGENTS.md) is `npm run typecheck && npm test` run locally
before every PR — there is no CI gate on pull requests, by decision.

A healthy first-run smoke: `npm run dev` → open http://localhost:3000 →
redirected to `/login` → create user → dashboard renders; optionally
`npm run db:seed` and click "Try the demo".

## Common setup failures

**`Could not locate the bindings file` (better-sqlite3).** The native module
was not built for your Node version — most often after switching Node
versions or a fresh `npm install` on a different platform. Fix:

```bash
npm rebuild better-sqlite3
```

If you use nvm/nvm-windows, `nvm use` first (`.nvmrc` pins 22).

**`RulesStoreOpenError` / missing rules store on startup.** The app attaches
`rules/rules.db` at open and stops if it is missing or unreadable (ADR-0021).
In a source checkout the file ships with the repo; if it is missing, build it:

```bash
npm run rules:build
```

**Port 3000 already in use.** `next dev` picks the next free port
automatically; the packaged launcher uses `PORT` (default 3000) and
`http://localhost:${PORT}`.

**`npm test` timeouts in `src/domain/rules/`.** Three tests exceed vitest's
default 5 s timeout (no `testTimeout` is set in `vitest.config.ts`). They pass
with a larger timeout, e.g. `npx vitest run --testTimeout=60000
src/domain/rules/rulesStoreMigration.test.ts`. Known issue, tracked in
[Known-Limitations-and-Debt](Known-Limitations-and-Debt).

**E2E: browser not installed.** `npx playwright install chrome`, then
`npm run test:e2e:smoke` (starts its own dev server on port 3100 with
`DATABASE_PATH`/`DOCUMENT_STORAGE_PATH`/`BANK_IMPORT_WATCH_PATH`/`BACKUP_PATH`
pointed at `data/e2e` and `EXTRACTION_PROVIDER=local` — see
`playwright.config.ts`).

## Working on the rules knowledge base

The statutory KB is built from `catalogue/` into `rules/rules.db`:

```bash
npm run rules:build        # build the store (fails if a released version changed)
npm run cli:rules -- --help # 13 commands: list-provisions, list-rules, review,
                           #   sync-tax-rates, lookup, versions, impact, depends,
                           #   verify-sources, test, audit
```

Tests build their own store once per run into a temp dir
(`vitest.globalSetup.ts` → `buildRulesStore`, pointed at by `LEABHAR_RULES_DB`).

---

*Related: [Home](Home) · [Configuration](Configuration) · [Technology-Stack](Technology-Stack) · [Repository-Structure](Repository-Structure) · [Testing-Strategy](Testing-Strategy) · [Troubleshooting-FAQ](Troubleshooting-FAQ)*

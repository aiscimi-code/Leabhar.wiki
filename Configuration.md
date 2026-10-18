[Home](Home) > [Configuration](Configuration)

# Configuration and Environment Variables

Every setting Leabhar reads, verified by searching `process.env` across `src/`
and `scripts/` and cross-checked against `.env.example`, `docs/RUNNING.md`, and
`playwright.config.ts`. Sources of configuration, in order of precedence:
**environment variables → defaults in `src/lib/paths.ts` → DB-stored company
settings → built-in defaults in domain code.**

## Environment variables

### Storage paths (all optional; defaults relative to the project root in dev)

| Variable | Default | Consumed at | Purpose |
|---|---|---|---|
| `DATABASE_PATH` | `./data/accounting.db` | `src/lib/paths.ts` (`databasePath`), `drizzle.config.ts` | The accounting database (SQLite, WAL) |
| `DOCUMENT_STORAGE_PATH` | `./storage/documents` | `src/lib/paths.ts` (`storageRoot`), used by `src/domain/documents/storage.ts` | Original documents, content-addressed by SHA-256 |
| `BANK_IMPORT_WATCH_PATH` | `./storage/inbox` | Documented in `.env.example` and `docs/RUNNING.md` §Configuration; set for e2e in `playwright.config.ts` | Where the refresh action looks for statements. **Note:** in the current code the per-account watch folder is the `bank_accounts.import_watch_path` DB column (`src/db/schema/company.ts:220`) and the document watch folder is the company's `document_watch_path` column — no `src/` code reads `BANK_IMPORT_WATCH_PATH` directly at wiki build time; it is an env-contract/e2e variable (inferred consumer: the import refresh path) |
| `BACKUP_PATH` | `./backups` | `src/lib/paths.ts` (`backupRoot`), `src/domain/backup/backup.ts` | Versioned backups (`v<N>/` + `manifest.json`) |
| `LEABHAR_LOG_DIR` | `<DATA_ROOT>/logs` | `src/lib/paths.ts` (`logDirectory`); used by `scripts/launcher.cjs` | Launcher/server log files (issue #61) |

### Packaging paths (set by the launcher; normally not set by hand)

| Variable | Default | Consumed at | Purpose |
|---|---|---|---|
| `LEABHAR_PACKAGED` | unset (`'1'` when packaged) | `src/lib/paths.ts:34`, `scripts/launcher.cjs:37` | Switches path defaults to the packaged layout |
| `LEABHAR_APP_ROOT` | cwd (dev) / `%LOCALAPPDATA%\Leabhar\app` (packaged) | `src/lib/paths.ts:40`, `scripts/launcher.cjs:38` | Where binaries/migrations/rules store live; owned by the installer |
| `LEABHAR_DATA_ROOT` | cwd (dev) / parent of `APP_ROOT` (packaged) | `src/lib/paths.ts:47` | Where the database, documents, backups live; never touched by install/uninstall (issue #59) |
| `LEABHAR_DATA_DIR` | `<DATA_ROOT>/data` | `src/lib/paths.ts` (`dataDir`) | Data subdirectory override |
| `LEABHAR_MIGRATIONS` | `<APP_ROOT>/drizzle` | `src/lib/paths.ts` (`migrationsFolder`) | Migrations folder override |
| `LEABHAR_RULES_DB` | `<APP_ROOT>/rules/rules.db` | `src/lib/paths.ts` (`rulesStorePath`); also set by `vitest.globalSetup.ts` to a temp store for tests | The install-level read-only rules store (ADR-0021) |

### Server

| Variable | Default | Consumed at | Purpose |
|---|---|---|---|
| `PORT` | `3000` | `scripts/launcher.cjs:33` | Port the packaged launcher serves on |
| `HOSTNAME` | `127.0.0.1` (set by launcher) | `scripts/launcher.cjs:41` | Bind address — the app is not exposed to the network in the installed configuration |
| `NODE_ENV` | — | Next.js (framework) | `production` set by the launcher |

### Extraction (optional AI)

| Variable | Default | Consumed at | Purpose |
|---|---|---|---|
| `ANTHROPIC_API_KEY` | unset | `src/domain/extraction/anthropicProvider.ts:97`; also read in `src/app/settings/company/page.tsx:443` to gate the UI radio (`aiAvailable`) | Enables the optional Anthropic extraction provider. Sensitive — treat as a secret |
| `ANTHROPIC_EXTRACTION_MODEL` | `claude-sonnet-5` | `src/domain/extraction/anthropicProvider.ts:98` | Model the AI reader uses |
| `EXTRACTION_PROVIDER` | `local` | Listed in `.env.example`; set to `local` in `playwright.config.ts:37` | Selects the extraction provider for e2e. In app code the provider is chosen per company (`companies.extraction_engine`, enum `local`/`anthropic`) via `buildProviders` (`src/domain/extraction/service.ts:33`); the env var is part of the documented/e2e contract |

### CI-only

| Variable | Consumed at | Purpose |
|---|---|---|
| `GITHUB_TOKEN`, `GITHUB_REPOSITORY` | `scripts/check-deferred-issues.mjs` | Weekly deferred-issues workflow |
| `PLAYWRIGHT_PORT`, `PLAYWRIGHT_BASE_URL`, `PLAYWRIGHT_CHROME_CHANNEL` | `playwright.config.ts` | E2E overrides |

## Configuration files

| File | Role | Notes |
|---|---|---|
| `next.config.ts` | Next.js config | `output: 'standalone'`, `serverExternalPackages: ['better-sqlite3','pdfjs-dist','exceljs']`, `compress: false` (issue #78), `experimental.serverActions.bodySizeLimit: '64mb'` (document uploads). **No `headers()` block** — no global security headers |
| `vercel.json` | `{"git": {"deploymentEnabled": false}}` | **Vestigial for a local-first app** — it only disables Vercel git-triggered deploys. The app is not deployed to Vercel; there is no Dockerfile/IaC. (The middleware is host-aware for a public marketing site on `fgi.ie`, but that hosting is out of scope for the local app.) |
| `drizzle.config.ts` | Drizzle Kit config | schema `./src/db/schema/index.ts`, out `./drizzle`, sqlite; db url from `DATABASE_PATH` |
| `tsconfig.json` | TypeScript | strict mode, `@/` → `./src` alias |
| `vitest.config.ts` | Vitest | `environment: 'node'`, include `src/**` + `tests/**`, `pool: 'forks'`, `globalSetup: './vitest.globalSetup.ts'`, `@` alias. No `testTimeout` set (default 5000 ms) |
| `playwright.config.ts` | Playwright | testDir `./tests/e2e`, workers 1, timeout 180 s, chromium only, webServer `npx next dev -p 3100 -H 127.0.0.1` with e2e env overrides |
| `.env.example` | Env contract | Lists `DATABASE_PATH`, `DOCUMENT_STORAGE_PATH`, `BANK_IMPORT_WATCH_PATH`, `BACKUP_PATH`, `EXTRACTION_PROVIDER`, commented `ANTHROPIC_API_KEY` |
| `.gitignore` | — | Ignores `data/`, `storage/`, `backups/`, `*.db*`, `.env`, `.env.local` |
| `postcss.config.mjs` | PostCSS | Tailwind pipeline |

## Company-level settings stored in the database

Most configuration is **per-company rows in the book**, not env vars. Edited via
the screens under `src/app/settings/` (all gated by `config.manage` through
`updateCompanyAction` and friends in `src/app/settings-actions.ts`):

- **Company identity** (`companies` table): legal name, CRO number, company
  type, incorporation date, registered office, addresses, tax reference,
  VAT number/registration date/status, base currency, financial year end.
- **VAT settings**: `vatAccountingBasis` (`invoice` | `cash_receipts`),
  `vatPeriodFrequency`, cash-basis eligibility/authorisation (effective-dated).
- **RCT / business profile**: RCT principal status, EORI, trading names,
  activities — effective-dated with person-confirmed facts
  (`src/domain/config/businessProfile.ts`).
- **Document ingest**: `companies.document_watch_path` — the folder the
  Documents page "Refresh from folder" scans (on-demand, local extractor only;
  originals moved to `processed/`).
- **Bank accounts** (`bank_accounts`): `import_watch_path` per account — where
  the manual refresh looks for statements; `default_import_profile_id` —
  remembered column mapping.
- **Extraction engine** (`companies.extraction_engine`): `local` (default) or
  `anthropic`; the Anthropic option only appears in the UI when
  `ANTHROPIC_API_KEY` is set (`src/app/settings/company/page.tsx:443`).
- **Chart, rates, treatments, periods**: `src/app/settings/{accounts,rates,periods}` —
  all effective-dated (supersede, never overwrite; ADR-0005).
- **Retention policies** (`document_retention_policies`): effective-dated;
  6-year default seeded into new books (`src/domain/documents/retention.ts`).
- **Users/roles** (`users`, `company_members`, `sessions`): see [Security](Security).
- **`settings` table** (`src/db/schema/config.ts:279`, key/value/description):
  "Application settings that are not company facts." **No non-test consumer
  found at wiki build time** — treat as reserved/vestigial unless you find a
  reader.

## Secrets handling

- The only secret the app itself reads is **`ANTHROPIC_API_KEY`** (optional).
  It is read from the environment at request time and never stored in the
  database or written to code.
- `.env` and `.env.local` are gitignored — **never commit them**. `.env.example`
  ships with safe defaults and a commented-out key.
- The portal vault password is **user-supplied per request and never stored**
  (`src/app/portal/actions.ts`); the vault itself is a client-held encrypted
  SQLite export (scrypt N=2^17 + AES-256-GCM).
- Passwords in the book are scrypt-hashed with a 16-byte random salt; session
  tokens are 32 random bytes, only their SHA-256 hash is stored
  (`src/domain/auth/auth.ts`).
- No secrets were found committed in the repository at wiki build time.

## Precedence and packaging notes

- Explicit env vars override the defaults in both dev and packaged modes
  (`src/lib/paths.ts`).
- In packaged mode (`LEABHAR_PACKAGED=1`) the launcher sets `LEABHAR_APP_ROOT`
  to the install `app/` dir; data defaults to its parent, so **uninstalling
  never deletes the books** (issue #59; `scripts/installer.nsi` removes only
  `app/`).
- Changing a path env var does **not** move existing data — copy/move the
  files yourself, then point the variable at the new location.

---

*Related: [Home](Home) · [Local-Development-Setup](Local-Development-Setup) · [Technology-Stack](Technology-Stack) · [Deployment-Operations](Deployment-Operations) · [Security](Security)*

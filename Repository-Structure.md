[Home](Home) > [Repository-Structure](Repository-Structure)

# Repository Structure

Annotated map of the Leabhar repository (branch `main`, verified with `ls` at
wiki build time). Focus: where to look, and where to make a change.

## Top level

```
Leabhar/
├── src/                  # all application code
├── docs/                 # design docs, ADRs, statute copies, trust model
├── drizzle/              # 62 SQL migrations + meta snapshots
├── catalogue/            # ~32 curated statute source dirs (official file + JSON entry)
├── rules/                # rules.db — the built, read-only install-level rules store
├── scripts/              # build, packaging, launcher, catalogue extraction helpers
├── tests/                # repository-guard tests, golden cases, e2e
├── fixtures/             # bank statements + synthetic invoice PDFs for tests
├── storage/              # runtime: documents/ (gitignored)
├── data/                 # runtime: accounting.db (gitignored)
├── backups/              # runtime: versioned backups (gitignored)
├── .github/              # workflows, dependabot, PR/issue templates
├── package.json          # scripts + dependencies (the command reference)
├── .env.example          # the env-var contract (see Configuration)
├── next.config.ts        # Next config (standalone output, serverActions 64mb)
├── drizzle.config.ts     # schema → ./drizzle, sqlite dialect
├── vitest.config.ts      # test runner config
├── playwright.config.ts  # e2e config (chromium, port 3100)
├── vercel.json           # vestigial: only disables git deploys
├── tsconfig.json / .nvmrc / .gitignore / AGENTS.md / CONTRIBUTING.md
└── README.md / LICENSE / NOTICE / COMMERCIAL.md / CLA.md / SECURITY.md
```

## `src/` — application code

```
src/
├── app/                  # Next.js App Router: ~73 page.tsx routes, 16 api route.ts
│   │                     #   (all GET-only), 21 'use server' action files (~203 actions),
│   │                     #   layout.tsx, globals.css, robots.ts, sitemap.ts
│   ├── page.tsx          #   root: financial dashboard (LandingPage on the public host)
│   ├── actions.ts        #   main server actions (1697 lines, 60 actions)
│   ├── settings-actions.ts / payroll-actions.ts / forecast-actions.ts / …
│   ├── login/            #   /login page + loginAction/setupAction/logoutAction
│   ├── api/              #   health, documents/[id]/file, ocr/[asset], export/*,
│   │                     #   invoices/[id]/pdf, customers|suppliers/[id]/statement, rules/*
│   ├── settings/         #   accounts, backup, company, password, periods, rates,
│   │                     #   retention, users
│   ├── reports/          #   year-end, partners, statutory, trial-balance, analysis, account/[id]
│   ├── vat/              #   [id], [id]/box/[box], [id]/pack
│   ├── payroll/          #   runs/[id], payslips/[id], err
│   ├── portal/           #   browser-only demo portal (ephemeral in-memory DB)
│   └── …                 #   reconcile, review, documents, transactions, invoices,
│                         #   customers, suppliers, purchase-orders, expenses, assets,
│                         #   inventory, farm, forecast, construction, projects, import,
│                         #   receivables, rules, statutes, search, glossary, help, audit,
│                         #   calendar, adjustments, capital-goods, pricing
├── domain/               # THE BUSINESS LOGIC — pure: zero react/next imports
│   ├── accounting/       #   journal.ts (postJournalEntry — the single posting path),
│   │                     #   ledger.ts, adjustments.ts, timing.ts, recurring.ts,
│   │                     #   yearEnd.ts, traceability.ts, postedPnl.ts, errors.ts
│   ├── money.ts          #   integer minor units, rational FX, VAT math (381 lines)
│   ├── dates.ts          #   ISO date helpers
│   ├── banking/          #   import.ts (CSV/XLSX/OFX/camt.053), classify.ts,
│   │                     #   reconciliation.ts, fingerprint.ts, journalLink.ts
│   ├── documents/        #   storage.ts (content-addressed), review.ts (confirmDocument),
│   │                     #   checks.ts, lifecycle.ts, evidence.ts, retention.ts, watch.ts
│   ├── extraction/       #   service.ts, localProvider.ts (pdfjs text layer),
│   │                     #   anthropicProvider.ts (optional), invoiceParser.ts, pdfText.ts
│   ├── invoicing/        #   invoices.ts, payments.ts, receivables.ts, onAccount.ts,
│   │                     #   badDebts.ts, debitNotes.ts, reversal.ts, purchaseOrders.ts,
│   │                     #   recurringInvoices.ts, expectedBills.ts, …
│   ├── consolidation/    #   postDocument.ts (confirmed doc → posted invoice),
│   │                     #   settle.ts, suggest.ts, trace.ts, history.ts
│   ├── matching/         #   scoring.ts (MATCH_THRESHOLDS), service.ts
│   ├── vat/              #   engine.ts (resolveTreatment/calculateVat/createVatEntries),
│   │                     #   report.ts (buildVat3Return), periodClose.ts, reconcile.ts,
│   │                     #   filingPack.ts, basis.ts, cashBasis.ts, capitalGoods.ts,
│   │                     #   rtd.ts, vies.ts, fxRate.ts, apportionment.ts, …
│   ├── rules/            #   engine.ts (coding rules), irishRules.ts (statutory KB),
│   │                     #   knowledgeBase.ts (derive steps), rulesStore.ts (build/attach),
│   │                     #   visibleRules.ts (visible_* views), coverage.ts, citation.ts,
│   │                     #   + 77 test files — the largest, most active area
│   ├── corporationTax/   #   computation.ts, ct1.ts, subjects.ts
│   ├── incomeTax/        #   computation.ts, form11.ts, classSPrsi.ts
│   ├── payroll/          #   compute.ts, runs.ts, statutory.ts, err.ts, rpn.ts, ppsn.ts
│   ├── farm/ farmTax/    #   farm accounts, livestock/crops, stock relief, averaging
│   ├── construction/     #   RCT: subcontractors, contracts, RCT35, deductions
│   ├── inventory/        #   FIFO/weighted-average costing, movements, stocktakes
│   ├── projects/         #   project costing
│   ├── forecast/         #   engine.ts, scenarios.ts, snapshots.ts, taxOutflows.ts
│   ├── assets/           #   register, depreciation, capital allowances
│   ├── partnerships/     #   partner loans, interest, allocation statements
│   ├── parties/          #   suppliers/customers, status.ts (VIES check)
│   ├── auth/             #   auth.ts (scrypt passwords, SHA-256 session tokens),
│   │                     #   permissions.ts (8 roles × actions), users.ts
│   ├── backup/           #   backup.ts (versioned, SHA-256 manifest, verify + restore)
│   ├── config/           #   mutations.ts (supersede-never-overwrite), periods.ts,
│   │                     #   chartOfAccounts.ts, setup.ts, businessProfile.ts, …
│   ├── reports/          #   financial.ts (P&L/BS), cashFlow.ts, analysis.ts,
│   │                     #   schedule3A.ts (Companies Act Sch 3A Format 1), yearEnd.ts
│   ├── review/           #   anomalies.ts (scanForAnomalies → review queue)
│   ├── decisions/        #   auditTrail.ts, explanation.ts
│   ├── expenses/ search/ help/
│   └── (30 submodules incl. root files, 274 non-test .ts files, 210 test files)
├── lib/                  # UI query/format layer (imports @/db AND @/domain)
│   ├── queries.ts        #   1180 lines of read models for the screens
│   ├── session.ts        #   requireActor (cookies-based permission check)
│   ├── apiAuth.ts        #   requireApiActor (for route handlers)
│   ├── csv.ts            #   RFC 4180 writer, formula-injection neutralised (Next-free)
│   ├── exports.ts        #   ExcelJS workbook helpers (values, never formulas)
│   ├── invoicePdf.ts / statementsPdf.ts / receivablesPdf.ts / purchaseOrderPdf.ts
│   ├── paths.ts          #   APP_ROOT/DATA_ROOT, databasePath, storageRoot, backupRoot…
│   ├── hash.ts / ids.ts / format.ts / ocrAssets.ts / statementLines.ts
│   └── portal/           #   portal crypto (scrypt + AES-256-GCM vault)
├── db/                   # persistence
│   ├── index.ts          #   openSqlite (pragmas), getDb (web cache), openBook (CLI),
│   │                     #   resetDatabase (after restore)
│   ├── migrate.ts        #   runMigrations (drizzle better-sqlite3 migrator)
│   ├── schema/           #   23 files, 125 sqliteTable defs + 5 visible_* views,
│   │                     #   re-exported by schema/index.ts
│   ├── seed/             #   run.ts (npm run db:seed; --sole-trader/--partnership), demo.ts
│   ├── testing.ts        #   createTestDatabase (in-memory, real migrations + rules store)
│   └── portal.ts         #   ephemeral in-memory DB for the portal
├── cli/                  # entry points
│   ├── reconcile.ts      #   npm run cli — 125 case commands + 8 sub-command modules
│   ├── irishRules.ts     #   npm run cli:rules — 13 rules-KB commands
│   ├── args.ts           #   hand-rolled argv parser
│   └── format.ts         #   --format json|human output
├── agent/                # CLI wrappers (28 files): reconcile.ts, classify.ts, match.ts,
│                         #   books.ts, payroll.ts, assets.ts, inventory.ts, farm.ts,
│                         #   farmTax.ts, construction.ts, forecast.ts, reports.ts,
│                         #   induction.ts, consolidate.ts, review.ts, users.ts,
│                         #   context.ts (getAgentDb), schema.ts (zod CLI inputs)
├── components/           # shared React components (ActionForm, LoginForm, ImportForm,
│                         #   DocumentReview, Nav, primitives, …)
├── browser/              # portal/demo client app: books/ (own engine), screens/,
│                         #   ui/, vault/ (IndexedDB + crypto, zustand session)
└── middleware.ts         # Edge auth middleware + host-aware public-site routing
```

## `docs/` — design and reference

| Path | Purpose |
|---|---|
| `docs/DOMAIN_MODEL.md` | Design source of truth ("when the code and that document disagree, the code is wrong") |
| `docs/RUNNING.md` | Operator guide: setup, workflows, CLI usage, config table, "What this does not do" |
| `docs/API.md` | API conventions (GET-only routes, ActionResult, no stack traces) |
| `docs/RULES_KB.md` | The rules knowledge base: ingest, derive, review lifecycle |
| `docs/TESTING.md` | Test conventions (colocated files, real schema, deterministic tests) |
| `docs/REVIEWING.md` | Pre-PR review checklist |
| `docs/ROLES.md` | Users/roles/permissions design note |
| `docs/TRUST.md`, `docs/trust/` | Trust model, current-state audit, rule provenance/traceability |
| `docs/ERRORS.md`, `docs/FEATURE_FLAGS.md`, `docs/PORTAL.md`, `docs/SPECIFICATION.md` | Error catalogue, flags, portal, original brief (preserved, not living) |
| `docs/adr/` | **21 ADRs** (0001–0021) + README + `_template.md` |
| `docs/rules/` | `coverage-matrix.json` (411 rows, test-enforced), `revenue-worked-examples.md`, README |
| `docs/statutes/` | Statute copies + python extract scripts + audit registers |
| `docs/docs-inventory.csv`, `docs/DOCS_INVENTORY.md` | Documentation inventory |

## `drizzle/` — migrations

62 numbered SQL files (`0000_sleepy_bushwacker.sql` …
`0061_rules_store_seen_versions.sql`) plus `meta/` snapshots and
`_journal.json`. `drizzle.config.ts` points at `./src/db/schema/index.ts`,
out `./drizzle`, dialect sqlite. Generate new ones with
`npm run db:generate` (drizzle-kit); never hand-edit. Migrations also run
automatically on first `getDb()`/`openBook()`, so packaged installs need no
manual step.

## `catalogue/` — statute sources

~32 directories (`finance-act-2024`, `si-639-2010`, `companies-act-2014`,
`rct`, `vat3-rtd`, `ebriefs`, `eu-282-2011`, …) each holding the official source
file (HTML/PDF, byte-for-byte) beside a curated JSON entry recording its
sha256. `catalogue/released-versions.json` pins released rule versions —
`npm run rules:build` fails if a released version is missing or changed.
`scripts/catalogue/extract.ts` (developer-only, with python helpers) writes
entries from official sources.

## `rules/` — the rules store

`rules/rules.db`: the built, read-only, install-level SQLite rules store
(ADR-0021), built by `npm run rules:build` (`scripts/rules-build.ts`). The app
attaches it at open and reads through `visible_*` views; nothing writes it
after the build.

## `scripts/` — build and tooling

| File | Purpose |
|---|---|
| `scripts/build-package.mjs` | `npm run build:package`: next build → standalone → stage `dist/leabhar/app` (copies migrations, statutes, catalogue, rules store, launcher, native addon) |
| `scripts/installer.nsi` | `npm run build:installer` (makensis): Windows NSIS installer; uninstaller removes only `app/`, never the data root |
| `scripts/launcher.cjs` | Packaged entry point: sets `LEABHAR_PACKAGED=1`, spawns the server, polls `/api/health`, opens the browser, binds `127.0.0.1` |
| `scripts/rules-build.ts` | `npm run rules:build`: builds `rules/rules.db` from the catalogue |
| `scripts/catalogue/extract.ts` + 4 python helpers | `npm run catalogue:extract` (developer-only) |
| `scripts/check-deferred-issues.mjs` | Weekly CI: fails when a coverage-matrix row defers to a closed issue |
| `scripts/generate-synthetic-invoice-pdfs.py` | Generates the synthetic invoice fixtures |
| `scripts/convert-statute-pdf.ts`, `rule-traceability-dump.ts`, `sqlite_test.mts`, `test_rules_setup.mts`, `docs-inventory/` | One-off utilities |

## `tests/`, `fixtures/`

- `tests/repository/` — guard tests: `actionsGuarded`, `apiRoutesGuarded`
  (every action/route is permission-guarded), `bankFixtures` (imports
  `fixtures/bank/*` through the real `importStatement`), `noFrcStandards`.
- `tests/golden/` — 15 JSON golden accounting cases + runner; one `it()` per
  case via `import.meta.glob`.
- `tests/e2e/` — one Playwright smoke spec (`year-end-partners.smoke.spec.ts`)
  + `global-setup.ts` (wipes `data/e2e`).
- `fixtures/bank/` — 3 sample AIB statements (CSV, OFX, camt.053) + README.
- `fixtures/documents/synthetic/` — 21 generated PDFs + `invoice_index.csv`
  ground truth.

## `.github/`

- `workflows/build.yml` — tag-triggered (`v*`) Windows installer build:
  `npm ci --ignore-scripts` → `build-package.mjs` → portable Node → `makensis`
  → `npm audit --audit-level=high` → CycloneDX SBOM → VirusTotal scan →
  GitHub Release (exe + sbom.json).
- `workflows/deferred-issues.yml` — weekly cron running `check-deferred-issues.mjs`.
- `workflows/extract-vat-docs.yml` — manual; re-extracts VAT docs and pushes a branch.
- `dependabot.yml` — weekly npm + github-actions updates.
- `PULL_REQUEST_TEMPLATE.md`, `ISSUE_TEMPLATE/{bug,feature}.yml`.

## Entry points

| Entry point | File | Invoked by |
|---|---|---|
| Web UI root | `src/app/page.tsx` | `npm run dev` / `npm start` / packaged launcher |
| Web server bootstrap | `src/app/layout.tsx`, `src/middleware.ts` | Next.js |
| Database bootstrap (web) | `src/db/index.ts` `getDb()` | first request / action |
| Database bootstrap (CLI/seed) | `src/db/index.ts` `openBook()` | `src/agent/context.ts` |
| Migrations | `src/db/migrate.ts` | `npm run db:migrate` + auto on open |
| Seed | `src/db/seed/run.ts` | `npm run db:seed [-- --sole-trader|--partnership]` |
| Main CLI | `src/cli/reconcile.ts` | `npm run cli` |
| Rules CLI | `src/cli/irishRules.ts` | `npm run cli:rules` |
| Rules store build | `scripts/rules-build.ts` | `npm run rules:build` |
| Packaged launcher | `scripts/launcher.cjs` | Start Menu shortcut |

## Where do I make a change?

| Change | Where |
|---|---|
| Posting / ledger rule | `src/domain/accounting/journal.ts` (+ tests beside it) |
| Money / FX arithmetic | `src/domain/money.ts` |
| Bank import / classification / reconciliation | `src/domain/banking/` |
| Document store / review / retention / watch | `src/domain/documents/` |
| Extraction (local parser or Anthropic provider) | `src/domain/extraction/` |
| Invoice / payment / settlement | `src/domain/invoicing/`, `src/domain/consolidation/` |
| VAT treatment, VAT3, period close | `src/domain/vat/` |
| Statutory rules (ingest/derive/cite) | `src/domain/rules/` + `catalogue/` + `scripts/rules-build.ts` |
| CT / IT / payroll / farm / construction computations | `src/domain/corporationTax/`, `incomeTax/`, `payroll/`, `farmTax/`, `construction/` |
| A screen | `src/app/<area>/page.tsx` + `src/components/` |
| A mutation the UI performs | the matching `src/app/*-actions.ts` (thin wrapper) |
| A read model for a screen | `src/lib/queries.ts` (or a `*Queries.ts` sibling) |
| An export / PDF | `src/lib/exports.ts`, `src/lib/csv.ts`, `src/lib/*Pdf.ts` |
| Auth / permissions | `src/domain/auth/`, `src/lib/session.ts`, `src/lib/apiAuth.ts` |
| Schema change | `src/db/schema/*.ts` → `npm run db:generate` (never hand-edit `drizzle/`) |
| CLI command | `src/cli/reconcile.ts` (+ `src/agent/*` wrapper, zod schema in `src/agent/schema.ts`) |
| Packaging / installer | `scripts/build-package.mjs`, `scripts/installer.nsi`, `scripts/launcher.cjs` |

---

*Related: [Home](Home) · [Architecture-Overview](Architecture-Overview) · [Core-Modules](Core-Modules) · [Technology-Stack](Technology-Stack) · [Local-Development-Setup](Local-Development-Setup)*

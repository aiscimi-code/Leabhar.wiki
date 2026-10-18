[Home](Home) · Troubleshooting & FAQ

# Troubleshooting & FAQ

Grounded in real failure modes at `main` @ `185e8ad`. Each entry: **Symptom /
Cause / Fix / Verify / Source files**. *(confirmed)* = the code or docs actually
produce this failure; the last section collects *(plausible)* suggestions no
issue or test confirms.
## Setup

### `Could not locate the bindings file` *(confirmed)*

- **Symptom:** `npm run dev` fails with better-sqlite3's `Could not locate the
  bindings file`.
- **Cause:** the native module's binary was not built for the Node version now
  running — usually after switching Node versions or a fresh `npm install` on
  another platform.
- **Fix:** `npm rebuild better-sqlite3`; with nvm, `nvm use` (`.nvmrc` pins 22).
- **Verify:** `npm run dev` starts; `http://localhost:3000` answers.
- **Source files:** CONTRIBUTING.md ("The `better-sqlite3` native binding"),
  `package.json`.

### Node older than 22 is rejected *(confirmed)*

- **Symptom:** install or dev fails on an engine check.
- **Cause:** `package.json` declares `"engines": { "node": ">=22" }`; `.nvmrc`
  pins 22.
- **Fix:** switch to Node 22 LTS (`nvm use`).
- **Verify:** `node --version` prints v22.x.
- **Source files:** `package.json:16-18`, `.nvmrc`.

### Port 3000 already in use *(confirmed)*

- **Symptom:** the app fails to start; the packaged launcher logs "port 3000 is
  already in use by another program."
- **Cause:** `npm run dev` is `next dev`, default port 3000; the launcher
  defaults to `PORT || '3000'`.
- **Fix:** close whatever uses the port, or set `PORT` to a free one.
- **Verify:** the app answers on the chosen port (the launcher polls
  `/api/health`).
- **Source files:** `scripts/launcher.cjs:33-41,83-84`, `package.json`,
  `docs/RUNNING.md:17`.

## Database

### Where the database file lives *(confirmed)*

- **Symptom:** you cannot find the book, or want another location.
- **Cause:** none — `npm run db:migrate` creates the SQLite file at
  `DATABASE_PATH`, default `./data/accounting.db`; migrations also run on
  first app start.
- **Fix:** set `DATABASE_PATH` in `.env` to relocate.
- **Verify:** the file exists after `npm run db:migrate`.
- **Source files:** `src/lib/paths.ts:58-63`, `.env.example`, `src/db/index.ts`,
  `src/db/migrate.ts`.

### Loading a demo archives the previous demo *(confirmed)*

- **Symptom:** after loading a second demo variant, the first demo's data is
  gone from the working screens.
- **Cause:** intended — loading one demo archives any earlier demo so only one
  book is active (issue #283).
- **Fix:** none. To get your own data back, restore a backup (Setup → Backup);
  the archive is not a deletion.
- **Verify:** the demo banner names the loaded variant; one demo company active.
- **Source files:** `src/components/DemoLoader.tsx:47-48`, `src/db/seed/demo.ts`.

### A book that held copied rules migrates once, on open, after a backup *(confirmed)*

- **Symptom:** on first open after the rules-store release, the app pauses and
  a new backup appears first.
- **Cause:** intended (ADR-0021). `moveBookOntoRulesStore` runs when
  `bookNeedsRulesStoreMigration` finds copied rule rows: the store opens first
  (a store that cannot be opened fails **before** the backup and before
  anything is written), then `createBackupSync`, then each book rule version is
  mapped or retained. Append-only; safe to run again.
- **Fix:** none. If the migration fails, check `backups/` — the pre-migration
  backup is the recovery point (versioned, never overwritten).
- **Verify:** the audit event "Moved onto the rules store (ADR-0021) after
  backup v<N>" names the backup version.
- **Source files:** `src/domain/rules/rulesStoreMigration.ts:20-110`,
  `src/domain/backup/backup.ts`, `src/db/index.ts`.
## Tests

### 26 tests fail on `main` — all in `src/domain/rules/` *(confirmed, known)*

- **Symptom:** `npm test` exits 1: 26 failed | 3671 passed (3697), 17 of 238
  files, all in `src/domain/rules/`. `npm run typecheck` passes.
- **Cause:** known, tracked in issue #753 (open) — real bugs being triaged, not
  environment noise: catalogue re-extraction 1466e20 left 11 parser tests
  asserting pre-re-extraction footnote numbers; VATCA Schedule 6 was never ported
  to the catalogue and its Markdown strands paragraphs 2–13 (`coverage.test.ts`,
  12 errors); commit 5f009f2 added an overlapping rule version without closing
  v1 (`ruleGraph`/`ruleImpact`/`vatSuggestion`); two tests hit
  environment-specific read-only SQLite error text; `categoriseProvision` never
  had the rct/wear-and-tear rules its tests expect; one stale premise and one
  case mismatch in the statute parsers. No CI safety net: "No CI runs on pull
  requests, by decision" (AGENTS.md:142-144).
- **Fix:** none for a user. Contributors: fix per cluster — see
  [Testing-Strategy](Testing-Strategy) "Current red state" and
  [Known-Limitations-and-Debt](Known-Limitations-and-Debt). Three of the 26 (two
  `rulesStoreMigration` tests, `dependencies.test.ts:121`) are slow, not broken:
  they pass with `npx vitest run <file> --testTimeout=60000` (default 5000 ms).
- **Verify:** targeted run `npx vitest run <file> -t '<test name>'`; the gate is
  `npm run typecheck && npm test`.
- **Source files:** `vitest.config.ts`, the 17 failing files under
  `src/domain/rules/`, issue #753.
## Runtime

### Extraction reads nothing / the AI reader is unavailable *(confirmed)*

- **Symptom:** uploaded documents produce an empty or low-quality draft, or the
  Anthropic option is not offered in company settings.
- **Cause:** the default extractor is the deterministic **local** provider (PDF
  text layer only, no OCR — scanned PDFs report almost no text). The Anthropic
  provider joins the chain only when the company's `extractionEngine` is
  `'anthropic'` **and** `ANTHROPIC_API_KEY` is set; otherwise the local provider
  is the fallback, so the app never depends on an LLM. The settings UI gates the
  radio on `aiAvailable = Boolean(process.env.ANTHROPIC_API_KEY)`. The default
  engine is `'local'`; `.env.example` documents `EXTRACTION_PROVIDER=local`, but
  no `src/` code reads that variable — the live switch is the company setting
  plus the env key (only `playwright.config.ts` sets it, for e2e).
- **Fix:** local path — supply PDFs with a text layer (browser OCR via
  tesseract.js covers photos). Anthropic path — set `ANTHROPIC_API_KEY`
  (optionally `ANTHROPIC_EXTRACTION_MODEL`, default `claude-sonnet-5`) and select
  the Anthropic engine in company settings.
- **Verify:** the review screen shows a populated draft; nothing extracted is
  used until a person confirms it.
- **Source files:** `src/domain/extraction/service.ts:33-38,127`,
  `src/domain/extraction/anthropicProvider.ts:92-116`,
  `src/domain/extraction/localProvider.ts`, `src/app/actions.ts:984-1001`,
  `.env.example`.
### The bank import watch folder finds nothing *(confirmed)*

- **Symptom:** dropping a statement into the watched folder and pressing
  "Refresh / Import bank data" imports nothing.
- **Cause:** the watch path is `BANK_IMPORT_WATCH_PATH`, default
  `./storage/inbox`; if the folder does not exist or is not readable, the scan
  returns an explicit error naming the path.
- **Fix:** create the folder, or point `BANK_IMPORT_WATCH_PATH` at the folder
  you drop files into. Files move to `processed/` after a successful ingest —
  check there first.
- **Verify:** `scanWatchFolderAction` reports imported files; statements appear
  under the bank account.
- **Source files:** `src/domain/documents/watch.ts:102-131`, `src/lib/paths.ts`,
  `docs/RUNNING.md:625`, `.env.example`.
### Session / login problems *(confirmed)*

- **Symptom:** redirected to `/login` and cannot get in, or asked to set up a
  user on a book you expected to open directly.
- **Cause:** single local install, local accounts. First run has no user, so
  `/login` renders in **setup** mode and creates the first local user (username
  ≥2 chars, password ≥8 chars, role `owner`); after that it renders in login
  mode. Sessions are one httpOnly cookie (`leabhar-session`, 30-day expiry,
  token stored only as a SHA-256 hash); middleware checks cookie presence, the
  root layout re-verifies against the database.
- **Fix:** first run — complete the setup form. Forgotten password — Settings →
  Users (an owner resets a user's password). Unexpected logout — the session
  expired (30 days) or the user was removed/deactivated.
- **Verify:** after setup you land on `/`; logout deletes the session row and
  the cookie.
- **Source files:** `src/app/login/page.tsx:12-34`, `src/app/login/actions.ts`,
  `src/domain/auth/auth.ts`, `src/domain/auth/constants.ts`, `src/middleware.ts`.

### A missing or stale rules store stops the app at start-up *(confirmed)*

- **Symptom:** the app or CLI refuses to open the book with a
  `RulesStoreOpenError` naming the store path or the rebuild command.
- **Cause:** since ADR-0021 the statutory rules live in an install-level
  read-only SQLite store (`rules/rules.db`, chmod 0o444) attached to every book
  connection; a missing or unreadable store stops the open — no fallback to
  book-copied tables.
- **Fix:** in development, `npm run rules:build`. Packaged install — reinstall;
  the installer owns the store like any other binary.
- **Verify:** the app starts; rule lookups answer from the attached store.
- **Source files:** `src/domain/rules/visibleRules.ts`,
  `src/domain/rules/rulesStore.ts`, `src/db/index.ts`, `scripts/rules-build.ts`.
## Windows installer

### SmartScreen warns about the installer *(confirmed)*

- **Symptom:** Windows shows a "Windows protected your PC" SmartScreen warning
  when running `Leabhar-Setup-x64.exe`.
- **Cause:** the installer is **unsigned** — no code signing, no notarization,
  no checksums file. SmartScreen warns about any unsigned executable; it is not
  a malware detection (docs/TRUST.md). Tracked in issue #8 (open; SignPath
  Foundation wiring is issue #62, also open).
- **Fix:** proceed past the warning (More info → Run anyway). Integrity evidence
  shipped instead of signing: a CycloneDX SBOM (`sbom.json`) and a VirusTotal
  scan result linked in the release body.
- **Verify:** the SBOM and VirusTotal link are present on the release you
  downloaded from.
- **Source files:** `docs/TRUST.md:110-151`, `.github/workflows/build.yml`,
  issues #8 and #62.
### The `v1.0.0` release has no installer *(confirmed)*

- **Symptom:** the releases page shows `v1.0.0` "major updates" with no
  downloadable file.
- **Cause:** `v1.0.0` (2026-10-05) is an **empty release** — no assets. The
  installer (`Leabhar-Setup-x64.exe` + `sbom.json`) exists only on `v0.1.0`
  (2026-09-16). Release publication is a manual tag push.
- **Fix:** download `Leabhar-Setup-x64.exe` from `v0.1.0`, or run from source
  (see [Local-Development-Setup](Local-Development-Setup)).
- **Verify:** the release you pick lists the `.exe` asset before you download.
- **Source files:** GitHub releases (`v0.1.0` assets: `Leabhar-Setup-x64.exe`,
  `sbom.json`; `v1.0.0` assets: none), `.github/workflows/build.yml`.
## Plausible suggestions — not confirmed failure modes

Reasonable things to try when the confirmed entries above do not match. None
is backed by an issue or a failing test in the repo.

- **"The app feels slow on first load"** *(plausible)* — the first `getDb()`
  call runs migrations, attaches the rules store, and checks for a store
  update; later requests reuse the cached connection.
- **"My statement imports with wrong columns"** *(plausible)* — the importer
  maps columns from a saved profile or a proposal; a bank that changes its
  export layout can mis-map. Re-check the mapping on the import screen rather
  than editing imported rows (imported bank lines are write-once evidence).
- **"A scanned PDF extracts nothing"** *(plausible; mechanism confirmed)* —
  the local provider reads the PDF text layer only and performs no OCR; the
  browser OCR path (tesseract.js) exists for photos.
- **"I changed a VAT rate and old entries moved"** *(plausible — and they must
  not)* — configuration is effective-dated and entries snapshot what they
  resolved (ADR-0005). If a rate change ever moves posted figures, that is a
  bug: file it.

---

Related pages: [Home](Home) · [Local Development Setup](Local-Development-Setup) · [Configuration](Configuration) · [Deployment & Operations](Deployment-Operations) · [Testing Strategy](Testing-Strategy) · [Known Limitations & Debt](Known-Limitations-and-Debt) · [Build CI & Release](Build-CI-Release)

[Home](Home) · Deployment & Operations

# Deployment & Operations

**The reality: this is a local desktop app. There is no hosted deployment.** Each business is its own SQLite book on the user's machine (AGENTS.md: "Local-first. Leabhar is a desktop app… A hosted version comes later." — issue #295 defers all hosted work). Verified at `main` @ `185e8ad`.

## What exists vs. what does not

| Exists (verified) | Does not exist (verified) |
|---|---|
| Windows installer `Leabhar-Setup-x64.exe` (NSIS), built on tag push | No Dockerfile, no docker-compose, no Terraform/IaC, no Kubernetes manifests (`find . -maxdepth 2` → empty) |
| Local dev server (`npm run dev` / `next start`) bound to localhost | No hosted/server deployment pipeline for the app itself |
| `vercel.json` — **vestigial**: contains only `{"git": {"deploymentEnabled": false}}` (disables Vercel's git auto-deploys). Nothing else. The public site on `fgi.ie` is served by Vercel from the same repo, but that host serves only the marketing landing page + `/portal` (middleware-enforced); it has no database | No macOS/Linux installer (Windows-only build) |
| `scripts/launcher.cjs` — packaged entry point: sets env, spawns the Next standalone server, polls `/api/health`, opens the browser, logs to `logs/leabhar.log` | No auto-updater (verified — no update-checker network calls in app code) |
| Health check `GET /api/health` → `{ status: 'ok', version }` | No code signing (installer is unsigned; SmartScreen warning is expected per docs/TRUST.md; issues #8, #62 open) |

## Release process (manual)

- **Trigger:** push of a tag `v*` (or `workflow_dispatch`). `.github/workflows/build.yml` — single job on `windows-latest`, timeout 30 min, Node 22 with npm cache:
  1. `checkout@v7` → `setup-node@v7`
  2. `npm ci --ignore-scripts` (better-sqlite3 13 ships a prebuilt Windows binary; `--ignore-scripts` avoids node-gyp needing Visual Studio)
  3. `node scripts/build-package.mjs` (`npm run build:package`) — `next build` → standalone output → copies migrations/statutes/catalogue/rules store/launcher/native addon → stages `dist/leabhar/app` → writes `leabhar.bat`. Portable Node **v22.11.0** `node.exe` is bundled into `dist/leabhar/app/`.
  4. `choco install nsis` → `makensis scripts/installer.nsi` (`npm run build:installer`) → `Leabhar-Setup-x64.exe`
  5. `npm audit --audit-level=high` (dependency audit)
  6. CycloneDX SBOM → `sbom.json`
  7. VirusTotal scan (`crazy-max/ghaction-virustotal@v5`, continue-on-error, only if `VT_API_KEY` set)
  8. `upload-artifact@v7` (`Leabhar-Setup-x64` + `sbom.json`) → `softprops/action-gh-release@v3` on tag push (`generate_release_notes: true`, body links the VirusTotal result + docs/TRUST.md). `permissions: contents:write`.
- **Releases to date (verified via `gh release list`):** `v0.1.0` (2026-09-16) **has** the assets (`Leabhar-Setup-x64.exe` + `sbom.json`); `v1.0.0` "major updates" (2026-10-05) has **no assets** — an empty release. Release publication is a manual tag push; there is no release workflow beyond the tag trigger, and **no CI runs on pull requests** (AGENTS.md:142-144 — "builds on every PR cost more than they caught"). Dependabot PRs (weekly npm + github-actions, `.github/dependabot.yml`) merge to main independently of releases.
- **Other workflows:** `deferred-issues.yml` (weekly cron Mondays 06:17 — runs `scripts/check-deferred-issues.mjs`, fails when a coverage-matrix row defers to a closed issue, #289) and `extract-vat-docs.yml` (`workflow_dispatch` only — re-extracts VAT statute docs and pushes a `docs/vat-extract-*` branch).
- **Integrity evidence shipped instead of signing:** SBOM + VirusTotal scan result pasted into the release body. No checksums file.

## End-user installation

- **Option A (README):** download `Leabhar-Setup-x64.exe` from the GitHub releases page. The installer extracts to `%LOCALAPPDATA%\Leabhar` with an `app/` subfolder; **the uninstaller removes only `app/`, never the data root** (database/documents/backups) — issue #59.
- **Option B (from source):** Node 22 LTS (`.nvmrc` pins 22; `package.json` engines `>=22`), `npm install`, `cp .env.example .env`, `npm run db:migrate`, optional `npm run db:seed`, `npm run dev` on `localhost:3000`. `npm rebuild better-sqlite3` if the native module needs rebuilding (CONTRIBUTING.md).
- In packaged mode the launcher sets `LEABHAR_PACKAGED=1`, `LEABHAR_APP_ROOT`, `NODE_ENV=production`, `PORT`, `HOSTNAME=127.0.0.1` (`scripts/launcher.cjs:37-41`). `src/lib/paths.ts` splits `APP_ROOT` (binaries, installer-owned) from `DATA_ROOT` (user data, survives uninstall).

## Data locations at runtime

All paths are env-overridable (`src/lib/paths.ts`, `.env.example`, docs/RUNNING.md:623-628):

| Env var | Default | Contents |
|---|---|---|
| `DATABASE_PATH` | `./data/accounting.db` | The SQLite book (WAL mode, `synchronous=FULL`, `foreign_keys=ON`, `busy_timeout=5000`) |
| `DOCUMENT_STORAGE_PATH` | `./storage/documents` | Original documents, content-addressed `<sha256[:2]>/<sha256><ext>`, never modified |
| `BANK_IMPORT_WATCH_PATH` | `./storage/inbox` | Watched folder for statement files (moved to `processed/` after ingest) |
| `BACKUP_PATH` | `./backups` | Versioned backups (`v<N>/`) + `pre-restore-*` snapshots |
| `LEABHAR_LOG_DIR` | `<DATA_ROOT>/logs` | Launcher log (`leabhar.log`) |
| `ANTHROPIC_API_KEY` | unset | Optional AI reader only; without it the deterministic local extractor is the fallback |
| `ANTHROPIC_EXTRACTION_MODEL` | `claude-sonnet-5` | Model the AI reader uses |
| `EXTRACTION_PROVIDER` | `local` | Extraction engine default |
| `LEABHAR_RULES_DB` | (test/global-setup only) | Override path to the rules store |

Also present at runtime: `rules/rules.db` — the install-level **read-only** statutory rules store (ADR-0021; chmod 0o444; attached to every book connection; a missing/stale store stops the open with `RulesStoreOpenError`).

## Backup / restore procedure

- **Create:** Setup → Backup (`createBackupAction`, `src/app/actions.ts:1068`, gated by `backup.manage`) → `createBackup`/`createBackupSync` (`src/domain/backup/backup.ts:51-137`): WAL-checkpoints (`pragma wal_checkpoint(TRUNCATE)`), then copies `database.db` + the whole `documents/` tree into `backups/v<N>/` (**N = max+1, never overwritten**) and writes `manifest.json` with per-file SHA-256 + `databaseSha256` (+ `application: 'leabhar'`, company id/name, timestamps).
- **Verify:** `verifyBackup(path)` (`backup.ts:195`) re-hashes the database and every document against the manifest; refuses if not usable unless `force=true`.
- **Restore:** `restoreBackupAction` (`src/app/actions.ts:1084`) → `restoreBackup` (`backup.ts:265`): runs `verifyBackup`, **moves the current DB + documents into `backups/pre-restore-<ISO timestamp>` first** (an undo path — nothing is deleted), deletes stale `-wal`/`-shm`, copies the backup in, then `resetDatabase()` (`src/db/index.ts`) closes the cached handle so the next `getDb()` reopens the restored file.
- docs/RUNNING.md:711-719 documents the same flow for operators; line 717 advises copying backups elsewhere ("They are written to `BACKUP_PATH` on this machine. Copy them somewhere else…").

## Health check and post-install verification

- **Health check:** `GET /api/health` → `{ status: 'ok', version }` (`src/app/api/health/route.ts`). Public (no auth) by design — the packaged launcher polls it before any login can exist (issue #61). It is deliberately dependency-free: a 200 means "the Next.js server is up", distinct from database/migrations health.
- **Post-install verification steps (recommended procedure — the app itself does not run an automated post-install check; this is a recommendation, not an existing capability):**
  1. Launch the app (Start Menu / Desktop shortcut → `scripts/launcher.cjs`); confirm the browser opens at `http://localhost:<PORT>`.
  2. `curl http://localhost:<PORT>/api/health` → expect `{"status":"ok","version":"0.3.0"}`.
  3. Complete first-run setup at `/login` (creates the single owner user).
  4. Create or load a company; confirm the dashboard renders figures.
  5. Import one bank statement and one document; confirm both land in the review queue (proves DB, storage, migrations, and rules store all initialised — `getDb()` runs migrations + rules-store attach on first request).
  6. Create a backup (Setup → Backup) and confirm a `backups/v1/` directory with `manifest.json` appears.
- **Logs:** `<DATA_ROOT>/logs/leabhar.log` (launcher tee of server stdout/stderr). On startup failure the launcher distinguishes "server never responded" from "server responded then died" (issue #61) and prints the reassurance line `Your accounting data has not been modified.`

## Rollback

**Rollback = restore from backup.** There is no versioned app downgrade mechanism (no auto-updater, unsigned installer, manual release process — verified). Procedure: restore the most recent verified backup via Setup → Restore (`restoreBackupAction`), which verifies hashes and moves current state aside first (see above). If the app itself fails to start after an upgrade, the previous installer can be re-run — it replaces only `app/` and never touches the data root (issue #59) — and the books remain intact.

## Operational honesty — "What this does not do" (docs/RUNNING.md:721-732)

- No Revenue/CRO filing — payroll is computed but submissions are **not** sent (issue #528).
- No compliance claim; the corporation-tax output is a bridge worksheet only.
- Not an accountant replacement.

---

Related pages: [Home](Home) · [Core Modules](Core-Modules) · [Data Model](Data-Model) · [Workflows](Workflows) · [API Reference](API-Reference) · [Security](Security) · [Testing Strategy](Testing-Strategy)

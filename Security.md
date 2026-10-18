[Home](Home) · Security

# Security

Leabhar is a **local-first desktop app**: one SQLite book on the user's machine, served over `http://localhost` by a launcher that binds `127.0.0.1` only (`scripts/launcher.cjs:41`). The threat model is "the person at the keyboard and the files on the disk", not the network. Everything below is verified against the repo at `main` @ `185e8ad`; controls are described with their evidence file — no exploitable detail.

## Authentication

- **Hand-rolled local auth** (no library) in `src/domain/auth/auth.ts`.
- **Password hashing:** `scryptSync` with a 16-byte random salt and 64-byte key (`auth.ts:39-44`); verification re-derives and compares with `timingSafeEqual` (`auth.ts:45-56`). No bcrypt/argon2/pbkdf2 anywhere (verified by `rg`).
- **Sessions:** 32-byte random token (`randomBytes(32).toString('hex')`), only its **SHA-256 hash** is stored in the `sessions` table with `expiresAt` and `createdIp` (`auth.ts:58-78`). Expiry is 30 days (`SESSION_DAYS = 30`, `auth.ts:20`). `verifySession` rejects expired sessions and sessions of deactivated users (`auth.ts:83-110`); `cleanExpiredSessions` purges them.
- **Cookie:** `leabhar-session` (`src/domain/auth/constants.ts:8`), set only by `loginAction`/`setupAction` (`src/app/login/actions.ts:36-40, 70-74`) with `httpOnly: true`, `sameSite: 'lax'`, `path: '/'`, `maxAge: 30 days`. **`Secure` is not set** — acceptable while the launcher binds 127.0.0.1, but it would be a gap if the app were ever served over plain HTTP on a network (evidence pack finding #2).
- **First-run setup:** `/login` renders setup mode when `userCount(db) === 0`; `setupAction` creates the first user (username ≥ 2 chars, password ≥ 8 chars, role `owner`, member of all existing companies) and logs them in (`src/app/login/actions.ts:49-77`). `loginAction` redirects users still on an inviter's one-time password to `/settings/password` (`mustChangePassword`, issue #472). `logoutAction` deletes the session row and the cookie.
- **Known gap:** **no rate limiting, lockout, or delay on `loginAction`** — failed logins return a generic `Incorrect username or password.` immediately (`src/app/login/actions.ts:16-47`; `rg -i 'rate.?limit|throttle|lockout|brute' src` → only Anthropic `RateLimitError` handling). Low risk for a localhost-only app; documented here as a deliberate gap.

## Authorization

- **Role matrix** in `src/domain/auth/permissions.ts`: 8 roles (`owner`, `director`, `accountant`, `bookkeeper`, `employee`, `farm_manager`, `auditor`, `readonly`) × 29 coarse actions (`books.read`, `documents.ingest`, `banking.import`, `transactions.classify`, `documents.review`, `documents.post`, `invoices.manage`, `payroll.run`, `vat.file`, `config.manage`, `rules.manage`, `company.manage`, `backup.manage`, `users.manage`, `reports.export`, …). `can`/`assertAllowed`/`assertMemberAllowed` enforce it.
- **Server actions** call `requireActor(action)` (`src/lib/session.ts:33-58`): verifies the session against the DB, checks `mustChangePassword`, then role + company membership. Throws a UI-safe message.
- **API routes** call `requireApiActor(action)` (`src/lib/apiAuth.ts:24-43`): 401 when not signed in, 403 with the matrix's message when refused.
- **Guard tests:** `tests/repository/actionsGuarded.test.ts` (every mutating action calls `requireActor` before doing anything, issue #298) and `tests/repository/apiRoutesGuarded.test.ts` (every API route verifies the caller, issue #372; `/api/health` is the documented exception).
- **User management:** `inviteUser` creates users with a one-time password (`mustChangePassword=true`); `removeUser` deactivates + deletes sessions + memberships (row kept for audit); `setUserRole`, `resetUserPassword`, `changeOwnPassword` (`src/domain/auth/users.ts`). Exposed via `src/app/users-actions.ts`, gated by `users.manage`.
- **Company scoping on every query:** `eq(table.companyId, company.id)` as defense in depth (docs/API.md rule 4).

## Route protection (middleware)

`src/middleware.ts` (Edge runtime):

- Redirects unauthenticated requests to `/login` — but it can only check **cookie presence** (no DB on Edge). Full session verification (expiry, active user) happens in the root layout via `currentUser()` (issue #482).
- Public paths: `/login`, `/api/health`, `/portal`, `/_next`, `/favicon`. Matcher: `'/((?!_next|favicon.ico|api/health).*)'`.
- **Header hygiene (issue #482 fix):** the app acts on `x-leabhar-portal` / `x-leabhar-public` request headers; `continueRequest` **deletes any client-sent copy before setting its own** (`src/middleware.ts:33-47`), closing a bypass where a hand-set header plus a stale cookie would skip the layout session check.
- **Host-aware public site:** on `fgi.ie`/`www.fgi.ie` only `/`, `/pricing`, `/portal`, `/api/health` (+ static) are served; everything else redirects to `/portal` (that host has no local database).
- `/api/health` is public on purpose: the packaged launcher polls it before any login can exist (issue #61).

## Input validation

- **CLI:** zod v4 schemas in `src/agent/schema.ts` (`isoDate` regex, `importInput`, `autoClassifyInput`, `reconcileInput`, `runPipelineInput`, `matchInput`, …) parsed before domain functions run (`src/cli/reconcile.ts:785`).
- **Web server actions:** **no zod** — FormData fields are coerced (`String()`/`text()`/optional helpers) and validated by **domain parsers**: `parseAmount` (exact decimal-string → minor units, refuses > currency precision), `parseDecimalRate`, `asIsoDate`, id lookups (`src/domain/money.ts:71`, `src/domain/dates.ts`). This is a deliberate two-style split, verified: `rg -l "from 'zod'" src` → only `src/agent/schema.ts` and `src/domain/extraction/anthropicProvider.ts`.
- **Anthropic structured output** uses `zodOutputFormat` (`InvoiceExtractionSchema`, `anthropicProvider.ts:57`) — and its output is **re-checked in code** at review time (`checkDocumentValues`), never trusted for arithmetic.

## CSRF / CORS

- **CSRF:** no custom CSRF token code exists (verified: `rg -i 'csrf' src` → no hits). Protection is Next.js Server Actions' built-in origin checking plus `SameSite=Lax` cookies. `next.config.ts` sets only `serverActions.bodySizeLimit: '64mb'` — no custom CSRF config.
- **CORS:** no configuration anywhere (verified: `rg -i 'cors|access-control-allow' src next.config.ts vercel.json` → no hits) — same-origin only by default.

## Security headers

- `next.config.ts` defines **no `headers()` block** — no site-wide CSP, HSTS, X-Frame-Options, or Referrer-Policy. `vercel.json` only disables git deploys. This is the evidence pack's finding #1; the recommendation to add a `headers()` block is a recommendation, not an existing control.
- The **one hardened response** is the stored-document file route (`src/app/api/documents/[id]/file/route.ts:40-44`): `X-Content-Type-Options: nosniff`, `Content-Security-Policy: sandbox; default-src 'none'; img-src 'self'; style-src 'unsafe-inline'`, `Cache-Control: private, max-age=3600` — so a hostile PDF/SVG cannot run script in the app's origin.

## File upload handling

- `uploadDocumentAction` (`src/app/actions.ts:339-404`) accepts multiple files via FormData; the Next `serverActions.bodySizeLimit` is raised to **64 MB** (`next.config.ts`) because a scanned invoice plus batches exceed the 1 MB default.
- **No per-file size check or extension allowlist in the action itself** (verified). The store content-addresses by SHA-256 into `storage/documents/<sha256[:2]>/<sha256><ext>` (`src/domain/documents/storage.ts:118-123`); the extension is lowercased and the MIME type sniffed from a fixed extension map (pdf/png/jpg/jpeg/gif/webp/tif/tiff/heic/csv/txt/xlsx/xls/docx/eml — `storage.ts:30-56`). Duplicate content is flagged, **never overwritten** (write with `flag: 'wx'`).
- Documents are **never modified** after ingest (AGENTS.md non-negotiable #5); the SHA-256 recorded at ingest is re-checkable (`verifyDocumentIntegrity`, `storage.ts:228`).

## Path traversal protection on document serving

`GET /api/documents/[id]/file` (`src/app/api/documents/[id]/file/route.ts`):

1. `requireApiActor('books.read')` — a member of this company with read access.
2. The document row is scoped: `eq(documents.id, id)` **and** `eq(documents.companyId, company.id)` (`:23-26`).
3. The stored path is resolved against `storageRoot()` and **rejected with 404 unless the resolved path starts with `root + sep`** (`:27-32`) — a `storagePath` containing `..` cannot escape the store.
4. The filename in `Content-Disposition` is sanitised (`["\\\r\n]` → `_`).

## Secrets

- Secrets live **only in `.env`** (gitignored, along with `.env.local`, `data/`, `storage/`, `backups/`, `*.db` — verified in `.gitignore`). `.env.example` lists the contract: `DATABASE_PATH`, `DOCUMENT_STORAGE_PATH`, `BANK_IMPORT_WATCH_PATH`, `BACKUP_PATH`, `EXTRACTION_PROVIDER`, and the commented-out `ANTHROPIC_API_KEY`.
- The only secret the app reads is the **optional** `ANTHROPIC_API_KEY` (plus `ANTHROPIC_EXTRACTION_MODEL`, default `claude-sonnet-5`) in `src/domain/extraction/anthropicProvider.ts:97-98`. Without it the deterministic local extractor is the fallback. `rg -n 'process.env' src` (excl. `NODE_ENV`) → only `src/lib/paths.ts`, `src/app/settings/company/page.tsx`, `anthropicProvider.ts`.
- No secrets found in code. The portal vault password is user-supplied per request and never stored (`src/app/portal/actions.ts`).

## Network exposure

- The packaged launcher binds `HOSTNAME='127.0.0.1'` and serves `http://localhost:PORT` (`scripts/launcher.cjs:33-41`) — the app is **not exposed to the network** in the installed configuration.
- Outbound HTTP is limited to two calls: the **VIES** VAT-number check (`src/domain/parties/status.ts:88-181`, POST to the EU VIES REST API; the answer — including `unavailable` — is stored, never treated as valid) and the optional **Anthropic** extraction call. No email/SMTP integration, no update-checker network calls.
- Browser OCR runs **in the browser** (tesseract.js), with worker/wasm/language data served from an allow-list (`src/lib/ocrAssets.ts`) via `GET /api/ocr/[asset]`; PDFs are read from their text layer in-browser (pdfjs-dist). Server-side extraction is the deterministic local parser.

## Error handling (information disclosure)

- **No `error.tsx` / `global-error.tsx`** anywhere in `src/app` (verified) — route-level error boundaries are not used.
- Action failures surface as `ActionResult { ok: false, error }` rendered inline — no stack traces.
- API routes return plain small Responses (`401 'Not signed in.'`, `403` with the permission message, `404 'Not found.'` / `'The stored file is missing.'`) — never stack traces (docs/API.md rule 5).
- Server-side error logging is essentially absent: the only `console.error` in non-test `src` is in the seed script (`src/db/seed/run.ts:48`).

## Dependency hygiene

- `.github/dependabot.yml`: weekly **npm** updates (open-pull-requests-limit 5) + weekly **github-actions** updates.
- The tag-triggered installer build (`.github/workflows/build.yml`) runs `npm audit --audit-level=high`, generates a **CycloneDX SBOM** (`sbom.json`), and runs a **VirusTotal scan** (continue-on-error, only if `VT_API_KEY` is set). The installer itself is **unsigned** — no code signing, no notarization, no checksums file; docs/TRUST.md explains the expected SmartScreen warning (issues #8, #62 open).

## Security-review checklist

For anyone changing auth, upload, or file-serving code:

- [ ] Does the change keep `requireActor`/`requireApiActor` **before** any work in the action/route? (Guard tests enforce this — run them.)
- [ ] Does every query still scope by `companyId`? (docs/API.md rule 4.)
- [ ] Does any new file-serving path resolve under the storage root and reject `..`? (Pattern: `src/app/api/documents/[id]/file/route.ts:27-32`.)
- [ ] Does any new upload path keep the content-addressed, never-overwrite store semantics? (Non-negotiable #5.)
- [ ] Does any new mutation return `ActionResult` and swallow stack traces?
- [ ] Does any new client-visible header get stripped in `continueRequest` before being set? (Issue #482 pattern.)
- [ ] Does any new input path validate in the domain layer (not just coerce)?
- [ ] Does any new outbound call get recorded here and in docs/TRUST.md?
- [ ] Does any new secret go to `.env.example` (commented) — never hard-coded?
- [ ] Does the change keep money in integer minor units and arithmetic in `src/domain`? (Non-negotiable #1; AGENTS.md: "Financial logic needs a deterministic test. Never rely on an LLM for arithmetic.")
- [ ] Run the local gate before opening a PR: `npm run typecheck && npm test`. **No CI runs on pull requests, by decision** (AGENTS.md:142-144) — the local gate is the only gate.

---

Related pages: [Home](Home) · [Core Modules](Core-Modules) · [Data Model](Data-Model) · [Workflows](Workflows) · [API Reference](API-Reference) · [Testing Strategy](Testing-Strategy) · [Deployment & Operations](Deployment-Operations)

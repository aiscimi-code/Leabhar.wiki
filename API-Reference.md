[Home](Home) · API Reference

# API Reference

Leabhar is **local-first**: there is no hosted API. What actually exists, verified against the repo at `main` @ `185e8ad`:

1. **Server actions** (`'use server'` modules under `src/app/`) — the web UI's mutation/query surface.
2. **API routes** (`src/app/api/**/route.ts`) — 16 handlers, **all GET-only** (docs/API.md rule 2).
3. **The CLI** — the real machine interface for agents: `npm run cli -- <command>`, 250 commands, JSON by default.

## Server actions

21 files carry `'use server'`; ~203 exported async actions in total. Every mutating action returns `ActionResult = { ok: true, message, warnings? } | { ok: false, error }` (no stack traces to the client) and passes the permission gate `requireActor('<action>')` (`src/lib/session.ts:33-58`), which checks sign-in, `mustChangePassword`, and role + company membership against the matrix in `src/domain/auth/permissions.ts`. Repository-guard test `tests/repository/actionsGuarded.test.ts` fails if a mutating action forgets the gate.

### `src/app/actions.ts` (60 actions — the core)

| Action | Line | One-liner |
|---|---|---|
| `classifyTransactionAction` | 78 | Classify/reclassify a bank line into a posted journal |
| `acceptMatchAction` / `rejectMatchAction` | 155 / 175 | Accept/reject a document↔bank match |
| `linkDocumentAction` / `unmatchDocumentAction` | 194 / 263 | Link/unmatch a document to a bank line |
| `withdrawMatchRejectionAction` | 221 | Withdraw a match rejection |
| `linkJournalAction` | 242 | Link a bank line to an existing journal |
| `transitionVatPeriodAction` | 287 | Move a VAT period through its state machine |
| `resolveReviewItemAction` | 314 | Resolve/dismiss/snooze a review-queue item |
| `uploadDocumentAction` | 339 | Store + extract uploaded documents (multi-file) |
| `scanWatchFolderAction` | 406 | Ingest new files from the watch folder |
| `archiveDocumentAction` / `restoreDocumentAction` / `deleteDocumentAction` | 460 / 477 / 494 | Document lifecycle (two-step retirement) |
| `applyDefaultRetentionPoliciesAction` / `setRetentionPolicyAction` / `disposeDocumentAction` | 520 / 540 / 578 | Retention policies + disposal |
| `recordManualTransactionAction` | 618 | Record a manual bank transaction |
| `rollbackImportAction` | 647 | Roll back a statement import |
| `importStatementAction` | 670 | Import a bank statement (CSV/XLSX/OFX/camt.053) |
| `confirmDocumentAction` / `rejectDocumentAction` / `reopenDocumentAction` | 725 / 759 / 773 | Review a document extraction |
| `readRecognisedTextAction` | 792 | Feed browser-OCR text as a draft |
| `postDocumentAction` | 817 | Post a confirmed document as an invoice |
| `previewSettlementAction` / `settleTransactionAction` | 859 / 887 | Dry-run / settle a bank line against invoices |
| `allocateOnAccountAction` / `reversePaymentAction` | 924 / 957 | On-account allocation / payment reversal |
| `setExtractionEngineAction` | 984 | Switch local ↔ Anthropic extraction |
| `rematchAllAction` | 1003 | Re-run matching for all documents |
| `loadDemoDataAction` | 1020 | Load demo data |
| `createBackupAction` / `restoreBackupAction` | 1068 / 1084 | Create / restore a versioned backup |
| `setCustomerTermsAction` / `addCustomerContactAction` / `customerContactAction` | 1125 / 1145 / 1165 | Customer terms + contacts |
| `createRecurringInvoiceAction` / `postDueRecurringInvoicesAction` / `deactivateRecurringInvoiceAction` | 1181 / 1212 / 1234 | Recurring sales invoices |
| `applyCreditNoteAction` / `unapplyCreditNoteAction` / `refundOnAccountAction` | 1249 / 1269 / 1286 | Credit notes + on-account refunds |
| `raiseDebitNoteAction` | 1308 | Raise a debit note |
| `writeOffBadDebtAction` / `reverseBadDebtAction` | 1339 / 1364 | Bad-debt write-off / reversal (s.99 relief) |
| `recordDeemedSupplyAction` | 1386 | Record a deemed supply |
| `produceReminderAction` | 1442 | Produce a payment reminder |
| `setSupplierTermsAction` | 1460 | Supplier terms |
| `createPurchaseOrderAction` / `linkBillToPurchaseOrderAction` / `unlinkBillFromPurchaseOrderAction` / `cancelPurchaseOrderAction` | 1480 / 1512 / 1533 / 1547 | Purchase orders |
| `createRecurringBillAction` / `runExpectedBillsAction` / `matchExpectedBillAction` / `unmatchExpectedBillAction` / `dismissExpectedBillAction` / `deactivateRecurringBillAction` | 1563 / 1591 / 1610 / 1625 / 1640 / 1655 | Recurring bills / expected-bill matching |
| `reconcileSupplierStatementAction` | 1670 | Reconcile a supplier statement |

### Other action modules

| File | Count | Covers |
|---|---|---|
| `src/app/settings-actions.ts` | 24 | Settings, chart, periods, rates, company, retention (defines `ActionResult`) |
| `src/app/payroll-actions.ts` | 19 | Employees, RPNs, pay runs, ERR |
| `src/app/forecast-actions.ts` | 13 | Forecast scenarios/snapshots/budget |
| `src/app/farm-actions.ts` | 13 | Farm profile, livestock, crops |
| `src/app/business-profile-actions.ts` | 11 | Registrations, trading names, activities |
| `src/app/construction-actions.ts` | 10 | RCT subcontractors/contracts/payments/returns |
| `src/app/inventory-actions.ts` | 7 | Items, locations, movements, stocktakes |
| `src/app/farm-tax-actions.ts` | 6 | Farm tax (stock relief, averaging) |
| `src/app/expenses-actions.ts` | 5 | Expense claims |
| `src/app/partners-actions.ts` | 5 | Partners, shares, loans |
| `src/app/users-actions.ts` | 5 | Invite/remove/role/reset password, change own |
| `src/app/assets-actions.ts` / `capital-goods-actions.ts` | 4 / 4 | Fixed assets / capital goods scheme |
| `src/app/projects-actions.ts` | 4 | Projects, budgets, overhead rates |
| `src/app/parties-actions.ts` | 3 | Suppliers/customers, VIES check (`checkViesAction`) |
| `src/app/login/actions.ts` | 3 | `loginAction`, `setupAction` (first-run), `logoutAction` |
| `src/app/portal/actions.ts` | 2 | `createVaultAction`, `importIntoVaultAction` (ephemeral in-memory DB, encrypted export, nothing persisted) |
| `company-status-actions.ts`, `corporation-tax-actions.ts`, `statutory-actions.ts` | 2 / 1 / 2 | Company status, CT decisions, statutory |

**Validation:** server actions do **not** use zod. Inputs are FormData fields coerced with `String()`/`text()`/optional helpers and validated by domain parsers (`parseAmount`, `parseRate`, `asIsoDate`, id lookups). Zod is used in the CLI layer (`src/agent/schema.ts`) and the Anthropic provider's structured output only (verified: `rg -l "from 'zod'" src` → `src/agent/schema.ts`, `src/domain/extraction/anthropicProvider.ts`).

## API routes (all GET)

16 `route.ts` handlers under `src/app/api/`, verified by `find src/app/api -name route.ts`:

| Route | Purpose |
|---|---|
| `GET /api/health` | Liveness for the packaged launcher: `{ status: 'ok', version }`. Public — polled before any login exists (issue #61). Never fails for a reason other than "server not listening" |
| `GET /api/documents/[id]/file` | Serve the stored document file (company-scoped, path-traversal-guarded, nosniff + sandbox CSP) |
| `GET /api/ocr/[asset]` | Serve tesseract.js worker/wasm/language data from an allow-list (`src/lib/ocrAssets.ts`) for browser OCR |
| `GET /api/export/report` | P&L / balance sheet / cash flow / trial balance / comparatives as `xlsx\|csv\|pdf` |
| `GET /api/export/transactions` | Transactions export |
| `GET /api/export/reconciliation` | Reconciliation export |
| `GET /api/export/year-end` | Year-end pack export (ExcelJS, values only) |
| `GET /api/export/vat/[id]` | VAT filing pack |
| `GET /api/invoices/[id]/pdf` | Sales invoice PDF (pdf-lib) |
| `GET /api/purchase-orders/[id]/pdf` | Purchase order PDF |
| `GET /api/reminders/[id]/pdf` | Reminder letter PDF |
| `GET /api/customers/[id]/statement` | Customer statement |
| `GET /api/suppliers/[id]/statement` | Supplier statement |
| `GET /api/rules/lookup` | Deterministic statutory-rule lookup (as-of date, with citation) |
| `GET /api/rules/[id]/citation` | A rule's structural citation (`ruleCitation`, `src/domain/rules/ruleInfo.ts:103`) |
| `GET /api/rules/[id]/explanation` | A rule's explanation |

Routes return plain small Responses: `401 'Not signed in.'`, `403` with the permission message, `404 'Not found.'` — never stack traces (docs/API.md rule 5). They are guarded by `requireApiActor(action)` (`src/lib/apiAuth.ts:24-43`), returning 401/403 `Response`s; `tests/repository/apiRoutesGuarded.test.ts` enforces the guard on every route except `/api/health`.

## The CLI — the real "API" for agents

- `npm run cli -- <command> [args]` → `tsx src/cli/reconcile.ts`. A second CLI: `npm run cli:rules -- <command>` → `tsx src/cli/irishRules.ts` (13 commands for the tax-rules KB: `list-provisions`, `show-provision`, `list-rules`, `review`, `sync-tax-rates`, `lookup`, `dependencies`, `versions`, `impact`, `depends`, `verify-sources`, `generate-tests`, `test`, `audit`).
- **250 commands** total: 125 `case` commands in `reconcile.ts` plus sub-command modules — payroll (24, `src/agent/payroll.ts`), assets (4), inventory (17), farm (16), farm-tax (9), construction (22), forecast (22), reports (9).
- **Output:** `--format json|human`, default **json** (`src/cli/reconcile.ts:629`) — stable for scripting.
- **Input validation:** zod schemas in `src/agent/schema.ts` (`isoDate` regex, `importInput`, `autoClassifyInput`, `reconcileInput`, `runPipelineInput`, `matchInput`, …) parsed before domain functions run.
- **Trust model:** the CLI opens the SQLite DB directly via `getAgentDb()` → `openBook()` (`src/agent/context.ts:11-17`; `src/db/index.ts:71-82`) — migrations, rules-store attach, and update checks run on open. **No auth** — same trust model as `db:migrate`/`db:seed`. CLI and web share domain code; action files are thin wrappers over the same `src/domain/*` functions (docs/API.md rule 7).
- `docs/RUNNING.md` documents 193 CLI invocations (verified: 193 `npm run cli --` occurrences, 179 unique commands).

Command families (verified `case` list in `src/cli/reconcile.ts:711-2155`):

- **Reconciliation/banking:** `list-accounts`, `list-chart`, `list-vat-treatments`, `list-reconciliations`, `import`, `list-imports`, `rollback-import`, `record-manual`, `auto-classify`, `classify`, `create-rule`, `set-fx`, `reconcile`, `run`
- **Matching:** `match`, `list-matches`, `accept-match`, `link`, `reject-match`, `unmatch`, `withdraw-rejection`, `suggest-journal`, `link-journal`
- **Users:** `list-users`, `list-roles`, `invite-user`, `remove-user`, `set-user-role`, `reset-user-password`
- **Induction:** `init-company`, `ensure-default-accounts`, `install-farm-chart`, `install-rule-pack`, `add-bank`, `add-account`, `add-loan`, `add-customer`, `create-supplier`, `archive-account`, `restore-account`, `map-account`, `unmap-account`, `list-account-mappings`, `mapped-trial-balance`
- **Invoicing/receivables:** `create-invoice`, `import-invoices`, `record-payment`, `journal`, `void-invoice`, `reverse-journal`, `show-invoice`, `create-debit-note`, `overdue`, `receivables`, `customer-statement`, `produce-reminder`, `invoice-pdf`, `write-off-bad-debt`, `claim-bad-debt-relief`, `reverse-bad-debt`, `apply-credit-note`, `unapply-credit-note`, `refund-on-account`, `customer-credit`, `set-customer-terms`, `set-supplier-terms`, `add-contact`, `list-contacts`, `create-recurring-invoice`, `list-recurring-invoices`, `post-recurring-invoices`, `create-recurring-bill`, `run-expected-bills`, `list-recurring-bills`, `match-expected-bill`, `unmatch-expected-bill`, `dismiss-expected-bill`, `deactivate-recurring-bill`
- **Purchase orders:** `create-purchase-order`, `list-purchase-orders`, `link-bill`, `unlink-bill`, `cancel-purchase-order`, `purchase-order-pdf`, `supplier-statement`, `reconcile-supplier-statement`
- **Capital goods:** `capital-goods`, `register-capital-good`, `record-cgs-interval`, `record-cgs-disposal`, `post-cgs-adjustment`
- **Parties:** `confirm-establishment`, `confirm-rct-principal`, `record-cash-basis`, `confirm-customer-status`, `check-vies`, `list-suppliers`, `list-customers`
- **Documents:** `show-document`, `confirm-document`, `line-choices`, `post-document`, `settle`, `list-on-account`, `allocate-on-account`, `trace`, `list-transactions`
- **Reporting:** `year-end`, `vat-return`, `vat-reconcile`, `rtd`, `vies`, `ct-computation`, `ct1-worksheet`, `it-computation`, `add-partner`, `set-partner-share`, `partners`, `record-partner-loan`, `record-partner-loan-interest`, `partners-report`, `ct-decide`, `suggest-vat`, `scan-anomalies`, `list-review-queue`

## Auth requirements

- **Single local user model** (multi-user is supported — 8 roles — but the install is one book on one machine): session cookie **`leabhar-session`** (`src/domain/auth/constants.ts:8`), set only by `loginAction`/`setupAction` with `httpOnly: true, sameSite: 'lax', path: '/', maxAge: 30 days`. **No `secure` flag** — the app is localhost-only by design (the packaged launcher binds `HOSTNAME=127.0.0.1`, `scripts/launcher.cjs:41`).
- Passwords: **scrypt** (16-byte random salt, 64-byte key), verified with `timingSafeEqual` (`src/domain/auth/auth.ts:39-56`). Sessions: 32-byte random token, **SHA-256 hashed before storage** in the `sessions` table, 30-day expiry, user must be active (`:58-110`).
- **Two-layer route protection:** (1) Edge middleware (`src/middleware.ts`) checks only cookie **presence** and redirects to `/login` (it cannot touch the DB on Edge); (2) the root layout re-verifies the session against the DB via `currentUser()` and redirects if invalid (issue #482). Public paths: `/login`, `/api/health`, `/portal`, `/_next`, `/favicon`.
- **Authorization matrix:** 8 roles (`owner`, `director`, `accountant`, `bookkeeper`, `employee`, `farm_manager`, `auditor`, `readonly`) × 29 coarse actions (`books.read`, `documents.ingest`, `banking.import`, `transactions.classify`, `documents.review`, `documents.post`, `invoices.manage`, `payroll.run`, `vat.file`, `config.manage`, `rules.manage`, `company.manage`, `backup.manage`, `users.manage`, `reports.export`, …) in `src/domain/auth/permissions.ts`. Server actions: `requireActor(action)`; API routes: `requireApiActor(action)` → 401/403.
- **CSRF:** no custom CSRF token code exists; protection is Next.js Server Actions' built-in origin checking plus `SameSite=Lax` cookies. No CORS configuration anywhere (same-origin only). Verified: `rg -i 'csrf|cors|access-control-allow' src next.config.ts vercel.json` → no hits.

## Deliberately absent

- **No MCP server in this repo.** (An MCP server lives in a separate repository and is out of scope for this wiki.)
- No POST/PUT/DELETE API routes — mutations go through server actions.
- No WebSocket/realtime channel; the UI revalidates paths after actions (`revalidatePath`).
- No pagination protocol on exports — exports are full listings.

---

Related pages: [Home](Home) · [Core Modules](Core-Modules) · [Data Model](Data-Model) · [Workflows](Workflows) · [Security](Security) · [Testing Strategy](Testing-Strategy) · [Deployment & Operations](Deployment-Operations)

[Home](Home) · Workflows

# Workflows

Five core workflows, traced end-to-end. Each has a **web entry point** (server action in `src/app/actions.ts` unless noted) and a **CLI entry point** (`npm run cli -- <command>`, dispatched in `src/cli/reconcile.ts` — 125 `case` commands plus 8 sub-command modules under `src/agent/`). CLI and web share the same `src/domain/*` code; the CLI opens the SQLite DB directly with no auth (same trust model as `db:migrate`/`db:seed`). CLI output defaults to JSON, `--format human` for people (`src/cli/reconcile.ts:629`); inputs are validated with zod schemas in `src/agent/schema.ts`. `docs/RUNNING.md` documents 193 CLI invocations.

Every mutating server action returns `ActionResult = { ok: true, message, warnings? } | { ok: false, error }` and wraps its body in try/catch — no stack traces reach the client (`src/app/settings-actions.ts:38-44`).

---

## (a) Bank statement import → classification → reconciliation

**Trigger:** user imports a statement file (web) or drops it in the watch folder / runs `import` (CLI).

```mermaid
sequenceDiagram
    actor U as User / CLI
    participant A as Server action / CLI handler
    participant D as src/domain/banking
    participant DB as SQLite book

    U->>A: importStatementAction (actions.ts:670) / `cli -- import --account --file`
    A->>D: importStatement() (import.ts:61)
    D->>D: detectStatementFormat → parseCsv / parseXlsx / parseOfx / parseCamt053<br/>(statementParser.ts, structuredStatements.ts)
    D->>DB: one transaction: statement_imports + bank_transactions<br/>(dedupe: file SHA-256 + fingerprint+occurrenceIndex)
    U->>A: classifyTransactionAction (actions.ts:78) / `cli -- classify` / `auto-classify`
    A->>D: classifyTransaction() (classify.ts:82, atomically)
    D->>D: resolveTreatment + calculateVat (vat/engine.ts)
    D->>DB: postJournalEntry + createVatEntries + mark bank line posted
    U->>A: reconcile page / `cli -- reconcile --account --from --to`
    A->>D: reconcileBankAccount() (reconciliation.ts:147, read-only diff)
    U->>A: sign-off: completeReconciliation() (reconciliation.ts:615) / `reconcile --sign-off`
    D->>DB: reconciliations row; lines marked reconciled (acceptDifference needs a reason)
```

- **Entry points:** `importStatementAction` (`src/app/actions.ts:670`, permission `banking.import`), `scanWatchFolderAction` (`:406` → `src/domain/documents/watch.ts` `scanWatchFolder`), `recordManualTransactionAction` (`:618`), `rollbackImportAction` (`:647`). CLI: `import`, `list-imports`, `rollback-import`, `record-manual`, `classify`, `auto-classify`, `create-rule`, `set-fx`, `reconcile`, `run` (pipeline), `list-reconciliations`.
- **Modules in order:** `banking/structuredStatements.ts` + `statementParser.ts` → `banking/import.ts` → (`banking/classify.ts` → `vat/engine.ts` → `accounting/journal.ts`) → `banking/reconciliation.ts`.
- **Data written:** `statement_imports`, `bank_transactions` (status `imported`/`unclassified`), then `journal_entries`/`journal_lines`/`vat_entries` + bank-line `posted` markers, then `reconciliations`.
- **Error paths:** row-level parse errors are collected (failed rows reported, import still lands); a duplicate file is a no-op with a warning; rolled-back lines are refused; classification refuses already-posted lines (use `reclassifyTransaction`) and refuses input VAT on a bank line (invoice-only, issue #221); sign-off refuses an unreconciled difference without `acceptDifference.reason` (audited).
- **Tests:** `src/domain/banking/{import,statementParser,structuredStatements,classify,rollback,journalLink,reconciliation,reconciliationStatement}.test.ts`, `tests/repository/bankFixtures.test.ts` (fixtures/bank: AIB CSV, OFX, camt.053), `src/cli/reconcile.test.ts`, `src/agent/classify.test.ts`.

## (b) Document upload → extraction → review/confirm

**Trigger:** user uploads files (web), the watch folder scan finds new files, or a photo is OCR'd in the browser.

```mermaid
sequenceDiagram
    actor U as User
    participant A as Server action
    participant D as src/domain/documents + extraction
    participant DB as SQLite + storage/documents

    U->>A: uploadDocumentAction (actions.ts:339, documents.ingest) — multi-file FormData
    A->>D: storeDocument() (storage.ts:104) — SHA-256, content-addressed, never overwrites
    D->>DB: documents row (one transaction); duplicate flagged, not overwritten
    A->>D: extractDocument() (extraction/service.ts:110)
    D->>D: LocalExtractionProvider (pdfjs-dist text layer) or AnthropicExtractionProvider (if engine=anthropic + ANTHROPIC_API_KEY)
    D->>DB: document_extractions draft + extractionStatus; review queue flagged (needsReview)
    Note over D: Browser OCR path: readRecognisedTextAction (actions.ts:792) → extractDocumentFromText (tesseract.js in browser, /api/ocr/[asset])
    U->>A: confirmDocumentAction (actions.ts:725) → confirmDocument() (review.ts:211)
    D->>D: checkDocumentValues() — net+VAT=gross, per-line rate checks (error blocks, warning needs acknowledgement)
    D->>DB: party resolved/created; lines + vatTotals replaced; reviewStatus=confirmed; provenanceStatus=user_confirmed; per-field audit
    D->>D: findMatchesForDocument() (matching/service.ts:53 — runs only on confirmed documents)
```

- **Entry points:** `uploadDocumentAction` (`src/app/actions.ts:339`; vault types — contract, tax/grant/payroll/company document — skip extraction, the declaration is the confirmation), `scanWatchFolderAction` (`:406`), `readRecognisedTextAction` (`:792`), `confirmDocumentAction` (`:725`), `rejectDocumentAction` (`:759`), `reopenDocumentAction` (`:773`), `archiveDocumentAction`/`restoreDocumentAction`/`deleteDocumentAction` (`:460/:477/:494`), retention actions (`:520/:540/:578`), `setExtractionEngineAction` (`:984`). CLI: `show-document`, `confirm-document`, `line-choices`, `post-document` (see workflow c).
- **Modules in order:** `documents/storage.ts` → `extraction/service.ts` → `extraction/localProvider.ts` (+ `invoiceParser.ts`, `pdfText.ts`) or `extraction/anthropicProvider.ts` → `documents/review.ts` + `documents/checks.ts` → `matching/service.ts`.
- **Data written:** `documents`, `document_extractions`, `document_lines`, `document_vat_totals`, `review_items`, then on confirm: party rows, `reviewStatus`/`provenanceStatus`, `audit_events`; then `document_matches`.
- **Error paths:** extraction failure → review item (`extraction_failed`), never a silent skip; `checkDocumentValues` error-severity blocks confirm, warnings need `acknowledgedCheckCodes`; `confirmDocument` refuses on any error; arithmetic is re-checked in code (net×rate vs printed VAT within 1 minor unit per item) — the extractor is never trusted for arithmetic.
- **Tests:** `src/domain/extraction/{localProvider,anthropicProvider,invoiceParser,syntheticFixtures,suppliers}.test.ts`, `src/domain/documents/{review,lifecycle,storage,evidence,retention,watch}.test.ts`, fixtures `fixtures/documents/synthetic/` (22 PDFs + `invoice_index.csv`).

## (c) Confirmed invoice → posting with VAT treatment → bank settlement

**Trigger:** a confirmed document is posted as an invoice; a bank line is settled against it.

```mermaid
sequenceDiagram
    actor U as User
    participant A as Server action
    participant C as src/domain/consolidation
    participant I as src/domain/invoicing + vat
    participant DB as SQLite book

    U->>A: postDocumentAction (actions.ts:817, documents.post)
    A->>C: postDocumentAsInvoice() (postDocument.ts:208, atomically)
    C->>C: per-line coding; prescribed particulars for input VAT (s.59(2)(a)/SI 639 reg.20(2));<br/>printed rate must agree with treatment; reverse-charge detection; credit-note link by number (s.67)
    C->>I: createInvoice() (invoices.ts:232, atomically)
    I->>I: resolveTreatment + calculateVat per line (as of tax point); reverse charge self-assesses
    I->>DB: postJournalEntry (Dr/Cr + VAT control, withFxRoundingLine for FX) + createVatEntries per line (snapshots)
    I->>DB: invoices + invoice_lines; documents.invoiceId stamped; audit; gross re-checked vs confirmed (≤1c/line)
    U->>A: previewSettlementAction (actions.ts:859, dry-run) → settleTransactionAction (actions.ts:887, invoices.manage)
    A->>C: settleBankTransaction() (settle.ts:55, atomically)
    C->>I: recordPayment() (payments.ts:141, atomically)
    I->>DB: payments + payment_allocations; invoice paidMinor/outstandingMinor/status; bank line posted; FX difference; cash-basis VAT released (s.80)
    C->>DB: document_matches decisions + audit + review items resolved
```

- **Entry points:** `postDocumentAction` (`src/app/actions.ts:817`), direct invoice creation via `createInvoice` (PostInvoiceForm / `src/agent/books.ts`), `previewSettlementAction` (`:859`), `settleTransactionAction` (`:887`), `allocateOnAccountAction` (`:924`), `reversePaymentAction` (`:957`). CLI: `post-document`, `settle`, `list-on-account`, `allocate-on-account`, `trace`, `create-invoice`, `record-payment`, `void-invoice`, `reverse-journal`, `show-invoice`.
- **Modules in order:** `consolidation/postDocument.ts` → `invoicing/invoices.ts` → `vat/engine.ts` → `accounting/journal.ts`; settlement: `consolidation/settle.ts` → `invoicing/payments.ts`.
- **Data written:** `invoices`, `invoice_lines`, `journal_entries`/`journal_lines`, `vat_entries`, `payments`, `payment_allocations`, `document_matches`, `audit_events`; `documents.invoiceId` stamped.
- **Error paths:** missing prescribed particulars → refuse or `holdVatForMissingParticulars`; printed rate vs chosen treatment disagreement → refuse; no-VAT treatment on a VAT-bearing line → refuse; over-allocation and direction mismatch refused; cross-currency needs an explicit rate (3-currency refused); all-or-nothing via `atomically()` — a refusal rolls back the earlier post.
- **Tests:** `src/domain/consolidation/{consolidation,invoiceParticulars,invoiceConflicts,creditNotes,blockedDeduction,compositeSupply,importValuationPosting}.test.ts`, `src/domain/invoicing/{invoicing,invoiceRequired,fxVatLines,noDocumentVat,invoiceDocument,discounts}.test.ts`, golden cases in `tests/golden/cases/` (15 JSON scenarios incl. `ie-sale-standard-rate`, `non-eu-service-reverse-charge`, `vat-discrepancy-held-back`, `unbalanced-journal-rejected`).

## (d) VAT3 return generation → reconciliation → lock

**Trigger:** a VAT period is prepared for filing.

```mermaid
sequenceDiagram
    actor U as User / CLI
    participant A as Server action / CLI
    participant V as src/domain/vat
    participant DB as SQLite book

    U->>A: /vat/[id] page + GET /api/export/vat/[id] → buildFilingPack() (filingPack.ts:82)
    A->>V: buildVat3Return() (report.ts:78) — sums vat_entries into boxes T1/T2/E1/E2/ES1/ES2/PA1 (T3/T4 derived)
    A->>V: validateVatPeriod() (periodClose.ts:63) — blocking/warning/info findings
    U->>A: reconcile: `cli -- vat-reconcile` → reconcileVatReturn() (reconcile.ts:30)
    V->>V: independent re-sum of boxes vs entries vs VAT ledger accounts; lists unclassified lines + unconfirmed documents
    U->>A: transitionVatPeriodAction (actions.ts:287) → transitionVatPeriod() (periodClose.ts:449)
    V->>DB: state machine open→review→ready→locked→submitted (ALLOWED_TRANSITIONS); ready runs validation, refuses on blocking findings; submitted snapshots filedT1..T4 + submissionReference
    Note over V: assertVatPeriodWritable (engine.ts:25) refuses VAT entries dated in locked/submitted periods; filing deadline = 15th of following month (fifteenthOfNextMonth, engine.ts:295)
```

- **Entry points:** `transitionVatPeriodAction` (`src/app/actions.ts:287`, permission `vat.file`); pages `/vat/[id]`, `/vat/[id]/box/[box]`, `/vat/[id]/pack`. CLI: `vat-return` (`:1852`), `vat-reconcile` (`:1861`), `rtd` (`:1867`), `vies` (`:1872`), `suggest-vat`. Export: `GET /api/export/vat/[id]`.
- **Modules in order:** `vat/report.ts` + `vat/filingPack.ts` → `vat/periodClose.ts` → `vat/reconcile.ts` → `vat/engine.ts` (writability guard).
- **Data written:** `vat_periods.status` transitions + `lockedAt`/`submittedAt`/`filedT1..T4` snapshots; review items synced from validation findings; audit events.
- **Error paths:** moving to `ready` refuses on blocking findings (synced to the review queue); `ALLOWED_TRANSITIONS` enforced; writing into a locked/submitted period refused (an explicit `vatDeclarationDate` escape hatch flags a review item and enforces the s.99(4) late-claim limit).
- **Tests:** `src/domain/vat/{report,reconcile,periodLock,engine,taxPoint,basis,cashBasis,capitalGoods,deemedSupply,importValuation,lateClaim,apportionment,fxRate,rtd}.test.ts`; CLI `vatReturnCli` (`src/agent/books.ts:711`).

## (e) Year-end pack

**Trigger:** the financial year is closed and the year-end pack is assembled.

```mermaid
sequenceDiagram
    actor U as User / CLI
    participant A as Server action / CLI
    participant R as src/domain/reports + accounting
    participant DB as SQLite book

    U->>A: /reports/year-end page / `cli -- year-end` (:1842)
    A->>R: yearEndPack() (reports/yearEnd.ts:100)
    R->>R: profitAndLoss + balanceSheet (financial.ts) from posted lines; fixed assets + depreciation; issues list
    U->>A: close: closeFinancialYear() (accounting/yearEnd.ts:140, atomically)
    R->>DB: year_end_close journal entry transferring the year's result to retained earnings; period status closed/locked (overrideLock audited)
    U->>A: tax computations: `cli -- ct-computation` (:1882), `ct1-worksheet` (:1889), `it-computation` (:1896), `rtd` (:1867), `vies` (:1872)
    A->>R: computeCorporationTax / buildCt1Worksheet / computeIncomeTax / buildForm11 (rule-driven)
    U->>A: export: GET /api/export/year-end (ExcelJS, values only)
```

- **Entry points:** pages `/reports/year-end`, `/reports/*` (trial-balance, analysis, account/[id], partners, statutory); `closeFinancialYear` via the year-end UI; `yearEndPack` via `src/lib/queries.ts`. CLI: `year-end`, `ct-computation`, `ct1-worksheet`, `it-computation`, `rtd`, `vies`, `partners`, `partners-report`, `ct-decide`, `add-partner`, `set-partner-share`, `record-partner-loan(-interest)`. Export routes: `/api/export/year-end`, `/api/export/report`.
- **Modules in order:** `reports/financial.ts` → `reports/yearEnd.ts` → `accounting/yearEnd.ts` (close) → `corporationTax/computation.ts` + `ct1.ts`, `incomeTax/computation.ts` + `form11.ts`, `vat/rtd.ts`, `vat/vies.ts`.
- **Data written:** the year-end close journal (sourceType `year_end_close`), period status change, CT decisions (`ct_decisions`), partner shares, audit events. The pack itself is read-only.
- **Error paths:** `closeFinancialYear` refuses a non-financial-year period and an already-closed year; CT/IT computations are rule-driven — a missing rule surfaces as a review item, not a silent zero. **Scope honesty (docs/RUNNING.md "What this does not do"):** no Revenue/CRO filing (payroll computed but submissions not sent, #528), no compliance claim, the corporation-tax output is a bridge worksheet only.
- **Tests:** `src/domain/reports/*` colocated tests, `src/domain/accounting/yearEnd.test.ts`, `src/domain/corporationTax/*`, `src/domain/incomeTax/*`, golden cases; e2e smoke `tests/e2e/year-end-partners.smoke.spec.ts`.

---

Related pages: [Home](Home) · [Core Modules](Core-Modules) · [Data Model](Data-Model) · [API Reference](API-Reference) · [Security](Security) · [Testing Strategy](Testing-Strategy) · [Deployment & Operations](Deployment-Operations)

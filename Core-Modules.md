[Home](Home) · Core Modules

# Core Modules — `src/domain/*`

The domain layer is the entire business engine. `src/domain` contains 29 submodules, 274 non-test source files and 210 test files. It is **pure**: nothing under `src/domain` imports `react`, `next/*`, `@/components` or `@/app` (verified by `rg "from '(react|next|@/components|@/app)" src/domain` → no matches). Its only upward dependencies are the type-only `AppDatabase` from `@/db`, the schema tables from `@/db/schema`, and three leaf lib modules (`@/lib/ids`, `@/lib/hash`, `@/lib/paths`). One deliberate exception by value: `src/domain/rules/rulesStore.ts:28` imports `openSqlite` from `@/db` to build the rules store.

**Money rule:** every amount in the domain is an integer number of minor units, branded as `Minor` (`src/domain/money.ts:15`). No floats in the accounting path. All arithmetic lives here, never in the UI or the app layer.

## Module dependency overview

```mermaid
flowchart TD
    money[money.ts — integer minor units] --> accounting
    money --> banking
    money --> invoicing
    money --> vat
    money --> reports
    accounting[accounting — journals/ledger] --> banking
    accounting --> invoicing
    accounting --> reports
    accounting --> vat
    vat[vat — engine/returns/periods] --> invoicing
    invoicing[invoicing — invoices/payments] --> consolidation
    banking[banking — import/classify/reconcile] --> consolidation
    documents[documents — store/review] --> extraction
    extraction[extraction — local + Anthropic] --> documents
    documents --> matching[matching — doc↔bank scoring]
    matching --> consolidation[consolidation — post/settle]
    rules[rules — coding engine + statutory KB] --> banking
    rules --> vat
    rules --> incomeTax[incomeTax]
    rules --> corporationTax[corporationTax]
    rules --> payroll[payroll]
    config[config — periods/chart/setup] --> accounting
    reports[reports — P&L/BS/year-end] --> yearEnd[accounting/yearEnd]
    backup[backup] --> db[(SQLite book)]
    review[review — anomaly scan] --> extraction
```

Read top-down: `money`/`config` are leaves; `accounting` is the posting core; `banking`, `invoicing`, `vat`, `documents`/`extraction`/`matching` feed `consolidation` (evidence → posted books); `rules` feeds classification and every tax module; `reports` reads the posted ledger.

## money.ts (domain root)

- **Responsibility:** the only place money arithmetic happens. `Minor` branded integers, exact decimal-string parsing, rational FX multiplication, VAT rate helpers, allocation.
- **Key exports** (`src/domain/money.ts`): `asMinor` (rejects non-finite/non-integer/unsafe), `parseAmount`, `isAmbiguousAmount`, `formatAmount`/`formatAmountGrouped`, `add`/`subtract`/`negate`/`absolute`/`sum`, `roundHalfUp` (half away from zero), `multiplyRational` (exact, BigInt fallback), `parseDecimalRate`, `vatFromNet`/`vatFromGross`/`netFromGross` (rates in basis points, `BASIS_POINTS_SCALE = 10_000`), `formatRate`/`parseRate`, `allocate` (remainder to largest share), `assertSameCurrency`, `currencyExponent` (JPY/KRW/ISK/CLP/VND/XOF/XAF/XPF = 0; BHD/IQD/JOD/KWD/LYD/OMR/TND = 3; default 2). Invalid money throws `MoneyError`.
- **Tests:** `src/domain/money.test.ts`, `src/domain/money.property.test.ts` (fast-check).
- **Modify when:** adding a currency, changing rounding, or touching any VAT/FX rate representation. **Do not change without considering:** every module that posts money; the `Minor` brand is the compile-time guard that keeps floats out.

## accounting

- **Responsibility:** the ledger. `journal.ts` is the **single sanctioned posting path**; `ledger.ts` is the read side; `yearEnd.ts` closes years; `adjustments.ts`, `timing.ts`, `recurring.ts` are posting helpers; `traceability.ts` traces lines to evidence; `errors.ts` defines typed `AccountingError` subclasses.
- **Key exports:** `src/domain/accounting/journal.ts` — `postJournalEntry` (validates ≥2 lines, one-sided non-negative amounts, account exists/active, FX rate required for foreign lines, base-currency debits == credits → `UnbalancedJournalError`; allocates gapless per-company `entryNumber`; writes `journal_entries` + `journal_lines` + `audit_events` in one `db.transaction`), `reverseJournalEntry` (swapped-lines reversal, cross-links `reversalOfId`/`reversedByEntryId`), `assertEntryMutable` (refuses edits to `isPosted` entries → `ImmutableEntryError`), `assertAccountingPeriodOpen` (refuses missing/locked/closed periods; `overrideLock` is audited), `atomically` (wraps steps in `db.transaction`; nested → savepoints), `withFxRoundingLine` (absorbs per-line FX rounding into a rounding-difference account). `ledger.ts` — `trialBalance`, `generalLedger`, `accountBalance`, `balancesBySystemKey`. `yearEnd.ts` — `closeFinancialYear` (posts the year's result to retained earnings inside `atomically`), `getYearEndClose`.
- **Tests:** `journal.test.ts`, `journal.integrity.test.ts`, `journal.property.test.ts`, `immutability.test.ts`, `atomicity.test.ts`, `fxRounding.test.ts`, `adjustments.test.ts`, `timing.test.ts`, `recurring.test.ts`, `yearEnd.test.ts`, `traceability.test.ts`, `reproducibility.test.ts`.
- **Modify when:** posting rules, period locking, or year-end close change. **Do not change without considering:** AGENTS.md non-negotiables #2 (posted journals immutable), #3 (entries balance) — both enforced and tested here.

## banking

- **Responsibility:** write-once bank evidence — import statements (CSV/XLSX/OFX/camt.053), classify lines into posted journals, reconcile accounts.
- **Key exports:** `src/domain/banking/import.ts` — `importStatement` (dedupes by file SHA-256 and per-transaction fingerprint + `occurrenceIndex` with unique `bank_tx_fingerprint_unique`; parses via `statementParser.parseCsv` (papaparse), `parseXlsx` (exceljs), `parseOfx`, `parseCamt053` (structuredStatements.ts); writes `statement_imports` + `bank_transactions` in one transaction), `rollbackStatementImport` (refused while books rest on a line), `recordManualTransaction`, `saveImportProfile`/`findMatchingProfile`, `parseXlsx`. `classify.ts` — `classifyTransaction` (bank line → posted journal + VAT entries inside `atomically()`; refuses already-posted, refuses input VAT on a bank line — invoice-only, issue #221), `postBankTransactionJournal` (split journals), `reclassifyTransaction`, `recordDirectorPaidExpense`. `reconciliation.ts` — `reconcileBankAccount` (read-only diff of statement vs ledger), `completeReconciliation` (writes `reconciliations` row, marks lines reconciled; `acceptDifference` requires a reason), `reconciliationHistory`. `fingerprint.ts` — `normaliseDescription`, `transactionFingerprint`, `fileHash`. `journalLink.ts` — `suggestJournalMatches`, `linkBankTransactionToJournal`. `reconciliationStatement.ts` — renders the statement.
- **Tests:** `import.test.ts`, `statementParser.test.ts`, `structuredStatements.test.ts`, `classify.test.ts`, `rollback.test.ts`, `journalLink.test.ts`, `reconciliation.test.ts`, `reconciliationStatement.test.ts`, `fingerprint.test.ts`, `bankAccounts.test.ts`; plus `tests/repository/bankFixtures.test.ts` over `fixtures/bank/` (AIB CSV, OFX, camt.053).
- **Modify when:** a new statement format, a new classification rule path, or reconciliation logic changes. **Do not change without considering:** non-negotiable #4 — imported bank lines are write-once evidence; classification lives in adjacent columns.

## invoicing

- **Responsibility:** receivables/payables — invoices, payments, credit notes, reminders, purchase orders, recurring bills.
- **Key exports:** `src/domain/invoicing/invoices.ts` — `createInvoice` (`atomically()`; validates party/direction; FX rate required for foreign currency, never assumed 1.0; resolves treatment + rate per line as of tax point; honours stated VAT; posts via `postJournalEntry` with `withFxRoundingLine`; creates VAT entries per line; import-VAT via customs valuation → PA1; holds input VAT when no confirmed supplier invoice (issue #234) or late claim), `voidInvoice`, `lineDiscount`. `payments.ts` — `recordPayment` (`atomically()`; direction vs invoice direction, credit-note sign handled (#157); over-allocation refused; cross-currency needs explicit rate, 3-currency refused; posts Dr/Cr bank + receivables/payables; writes `payments` + `payment_allocations`; updates `paidMinor`/`outstandingMinor`/`status`; releases cash-basis VAT on receipt via `computeVatReleases` (s.80)), `outstandingInvoices`, `agedAnalysis`. Also: `receivables.ts` (statements, reminders), `onAccount.ts`, `customerCredit.ts`, `badDebts.ts` (write-off + s.99 relief), `debitNotes.ts`, `reversal.ts` (`reversePayment`), `discounts.ts`, `expectedBills.ts` (recurring bills + matching), `purchaseOrders.ts`, `recurringInvoices.ts`, `invoiceDocument.ts`, `supplierStatements.ts`, `vatFxRate.ts`.
- **Tests:** 17 colocated files: `invoicing.test.ts`, `invoiceRequired.test.ts`, `fxVatLines.test.ts`, `noDocumentVat.test.ts`, `invoiceDocument.test.ts`, `discounts.test.ts`, `payments` paths via `onAccount.test.ts`, `reversal.test.ts`, `customerCredit.test.ts`, `badDebts.test.ts`, `debitNotes.test.ts`, `expectedBills.test.ts`, `purchaseOrders.test.ts`, `receivables.test.ts`, `recurringInvoices.test.ts`, `supplierStatements.test.ts`.
- **Modify when:** invoice lifecycle, payment allocation, or VAT-on-payment behaviour changes. **Do not change without considering:** `recordPayment` and `createInvoice` are the two money-movement paths — both are all-or-nothing via `atomically()`.

## consolidation

- **Responsibility:** the bridge from confirmed evidence to posted books. Not in the priority list but central to the workflows.
- **Key exports:** `src/domain/consolidation/postDocument.ts` — `postDocumentAsInvoice` (`atomically()`; reads confirmed document lines; enforces prescribed invoice particulars for input VAT (VATCA s.59(2)(a) / S.I. 639 reg.20(2)) else `holdVatForMissingParticulars`; printed rate must agree with chosen treatment; reverse-charge detection across lines; links credit notes to the original invoice by number (s.67); calls `createInvoice`; stamps `documents.invoiceId`; re-checks posted gross vs confirmed gross within 1 cent per line). `settle.ts` — `settleBankTransaction` (`atomically()`; settles a bank line against invoices via `recordPayment`; writes match decisions + audit; resolves review items), `settleInvoiceByDirector`, `previewSettlement` (dry-run, #223), `settlementRateNeed`. `suggest.ts` — `documentLineChoices`. `trace.ts` — `transactionTrace`; `history.ts` — `transactionHistory`; plus `compositeSupply.ts`, `creditNotes.ts`, `invoiceConflicts.ts`, `invoiceParticulars.ts`.
- **Tests:** `consolidation.test.ts`, `invoiceParticulars.test.ts`, `invoiceConflicts.test.ts`, `creditNotes.test.ts`, `blockedDeduction.test.ts`, `compositeSupply.test.ts`, `importValuationPosting.test.ts`.
- **Modify when:** the confirm→post or settle path changes. **Do not change without considering:** this is where document evidence becomes accounting fact — every refusal here is all-or-nothing.

## documents

- **Responsibility:** the evidence repository. Content-addressed SHA-256 store; documents are never modified (non-negotiable #5).
- **Key exports:** `src/domain/documents/storage.ts` — `storeDocument` (content-addressed path `storage/documents/<sha256[:2]>/<sha256><ext>`; duplicate content flagged, never overwritten; DB row in one transaction), `readDocument`, `verifyDocumentIntegrity`, `storageRoot`, `mimeTypeFor`, `documentAbsolutePath`. `review.ts` — `confirmDocument` (refuses on any error-severity check or unacknowledged warning; resolves/creates party from confirmed data; writes lines + `vatTotals`; sets `reviewStatus=confirmed`, `provenanceStatus=user_confirmed`; audits every changed field), `rejectDocument`, `reopenDocument`, `writeDocumentDraft`, `flagAwaitingConfirmation`, `documentReviewValues`. `checks.ts` — `checkDocumentValues` (pure arithmetic/completeness: net + VAT = gross, per-line net×rate ≈ VAT within 1 minor unit per item, lines sum to header, per-rate bands). `lifecycle.ts` — `archiveDocument`/`restoreDocument`/`deleteDocument` (two-step retirement, ADR-0010). `evidence.ts` — `documentEvidence`. `retention.ts` — effective-dated retention policies, `DEFAULT_RETENTION_YEARS = 6`, never-dispose types. `watch.ts` — `scanWatchFolder` (ingests new files, moves to `processed/`). `types.ts` — `VAULT_DOCUMENT_TYPES` (contract, tax/grant/payroll/company document) vs evidence types.
- **Tests:** `review.test.ts`, `lifecycle.test.ts`, `storage.test.ts`, `evidence.test.ts`, `retention.test.ts`, `watch.test.ts`.
- **Modify when:** ingest, review, or retention rules change. **Do not change without considering:** `confirmDocument` is the only path that turns a draft into user-confirmed fact — non-negotiable #8 (AI may propose, never overwrite `user_confirmed`).

## extraction

- **Responsibility:** turn a stored file into an **unconfirmed** draft. Never posts.
- **Key exports:** `src/domain/extraction/service.ts` — `extractDocument` (reads the stored file, builds `ExtractionContext`, tries providers in order, records an unconfirmed draft in `document_extractions` + sets `extractionStatus`, flags the review queue via `upsertReviewItem`), `extractDocumentFromText` (browser-OCR text), `buildProviders`, `createSupplierFromExtraction`. `localProvider.ts` — `LocalExtractionProvider` v2.0.0: pdfjs-dist (lazy, legacy build) extracts the PDF **text layer — no OCR**; scanned PDFs report almost-no-text. `invoiceParser.ts` parses headers/line items/VAT totals/VAT legends/supply date/payment terms against `KNOWN_RATES` (Irish VAT basis points). `anthropicProvider.ts` — optional; only when the company's `extractionEngine='anthropic'` **and** `ANTHROPIC_API_KEY` is set (model `ANTHROPIC_EXTRACTION_MODEL ?? 'claude-sonnet-5'`); zod-structured output (`InvoiceExtractionSchema`); the local provider is always the fallback. Arithmetic is **re-checked in code**, never trusted from the extractor: `checkDocumentValues` recomputes at review time; `postDocumentAsInvoice` re-checks the posted total against the confirmed gross.
- **Tests:** `localProvider.test.ts`, `anthropicProvider.test.ts`, `invoiceParser.test.ts`, `suppliers.test.ts`, `syntheticFixtures.test.ts` (over `fixtures/documents/synthetic/` — 22 generated PDFs + `invoice_index.csv` ground truth).
- **Modify when:** a new provider, a new document layout, or parser rules change. **Do not change without considering:** extraction output is always a draft — the review gate in `documents/review.ts` is the control.

## vat

- **Responsibility:** Irish VAT — treatments, rates, tax points, entries, VAT3/RTD/VIES, period lifecycle.
- **Key exports:** `src/domain/vat/engine.ts` — `resolveTreatment`/`resolveRate` (effective-dated as of the entry's own tax point), `calculateVat` (reverse charge self-assesses on net; stated VAT honoured, discrepancies flagged), `determineTaxPoint` (VATCA s.74/s.75), `fifteenthOfNextMonth` (filing deadline), `createVatEntries` (snapshots treatment + rate + boxes; reverse charge writes two entries paired via `pairedEntryId`; FX via rational rate s.37(4); s.99(4) 4-year late-claim limit), `assertVatPeriodWritable`, `findVatPeriod`, `vatBasis`. `report.ts` — `buildVat3Return` (aggregates `vat_entries` into boxes T1/T2/T3/T4/E1/E2/ES1/ES2/PA1; T3/T4 derived as net of T1−T2), `drillIntoBox`, `drillIntoEntries`, `vatPositionSummary`. `periodClose.ts` — `validateVatPeriod` (blocking/warning/info findings), `transitionVatPeriod` (state machine open→review→ready→locked→submitted with `ALLOWED_TRANSITIONS`; submitting snapshots `filedT1..T4`), `syncFindingsToReviewQueue`. `reconcile.ts` — `reconcileVatReturn` (independent re-sum of boxes vs entries vs VAT ledger accounts). `filingPack.ts` — `buildFilingPack`. Also: `basis.ts`, `cashBasis.ts`, `capitalGoods.ts`, `deemedSupply.ts`, `vies.ts`, `fxRate.ts`, `apportionment.ts`, `rtd.ts`, `taxPoint.ts`, `boxDefinitions.ts`.
- **Tests:** `engine.test.ts`, `report.test.ts`, `reconcile.test.ts`, `periodLock.test.ts` (via `src/domain/vat/`), `taxPoint.test.ts`, `basis.test.ts`, `cashBasis.test.ts`, `capitalGoods.test.ts`, `deemedSupply.test.ts`, `importValuation.test.ts`, `lateClaim.test.ts`, `mixedUse`/`apportionment`/`fxRate`/`rtd` tests.
- **Modify when:** a VAT rule, box, or period rule changes. **Do not change without considering:** `createVatEntries` snapshots config at post time — later edits to rate rows must never rewrite history (non-negotiable #6).

## rules (two systems)

- **(1) Coding-rules engine** — `src/domain/rules/engine.ts`: `evaluateRules` over `subjectFromTransaction()`, `createRule`, `proposeRuleFromClassification`, `recordRuleApplication`. Generic JSON conditions/actions, evaluated deterministically; `consumers.ts` (`RULE_CONSUMERS`/`TOPIC_RULE_CONSUMERS`) maps rule keys to UI consumers. This is a **registry, not RAG**: deterministic lookup only.
- **(2) Statutory knowledge base** — `src/domain/rules/irishRules.ts` + `knowledgeBase.ts` + `rulesStore.ts` + `visibleRules.ts`: `ingestEnactedAct` (idempotent by citation + sha256), `deriveTaxRules` (mechanical extraction from curated `SECTION_RULE_KEYS`; versions rules by closing `effectiveTo` and inserting a new `ruleVersion` with `supersedesRuleId`; never edits history), `lookupTaxRule` (as-of date, store origin only, excludes superseded), `listTaxRulesByHead/Topic/Category`, `listIngestedCitations`. `transactionLookup.ts` — `lookupTransactionRules`; `vatSuggestion.ts` — `suggestVatTreatment`/`suggestFromFacts` (statutory suggestion, always `reviewRequired`).
- **Review lifecycle:** `IRISH_RULE_REVIEW_STATUSES = draft | ai_extracted | human_review | approved | active | superseded | rejected`; derived rules start `ai_extracted` and are **never auto-approved**; `setRuleReviewStatus` appends to `irish_rule_decisions` (append-only, ADR-0020 §6); `effectiveReview.ts` resolves book decision > catalogue review > derived status; only `active` lifts `humanReviewRequired`.
- **Runtime store (ADR-0021):** rules live in an install-level SQLite store `rules/rules.db`, **not** in the book. `scripts/rules-build.ts` (`npm run rules:build`) builds it from `catalogue/` and fails if a released version is missing/changed. At open, `getDb()`/`openBook()` attach it as schema `rules` and create TEMP VIEWs (`visible_irish_tax_rules` etc.); every reader queries the views, never `rules.*`. A missing/stale store stops the open (`RulesStoreOpenError`).
- **Citations:** `irish_tax_rules.provisionId → irish_act_provisions → irish_knowledge_sources` (citation, sourceUrl, sha256, localPath); lookups carry `citation`/`sourceUrl`/`sourceSha256`. `citation.ts` formats "2010 Act 31 s.46".
- **Coverage matrix:** `docs/rules/coverage-matrix.json` (411 rows: 278 rule / 131 not_applicable / 2 deferred), enforced by `src/domain/rules/coverage.test.ts`.
- **Tests:** 77 test files under `src/domain/rules/` — **the current red cluster lives here** (see [Testing Strategy](Testing-Strategy)).
- **Modify when:** ingestion, derivation, review, or lookup semantics change. **Do not change without considering:** the store is read-only at runtime; derived rules are never auto-approved; citations must stay structurally linked to sources.

## incomeTax

- **Responsibility:** sole-trader income tax — basis period, s.284, losses (s.382/s.381), Form 11, USC, PRSI Class S.
- **Key files & exports:** `src/domain/incomeTax/computation.ts` — `computeIncomeTax(db, { companyId, year })`, `PERSONAL_STATUSES`, `IncomeTaxError`. `form11.ts` — `form11From`, `buildForm11`. `classSPrsi.ts` — `classSPrsiMinor` (rule-driven rate, €650 minimum, €5,000 disregard). `ruleManifest.ts` — `INCOME_TAX_RULE_KEYS`.
- **Tests:** colocated under `src/domain/incomeTax/`.
- **Modify when:** a tax band, credit, or USC/PRSI rule changes — always via the rules KB + rule manifest, not hard-coded numbers. **Do not change without considering:** every rate must come from the rules store with a citation; a hard-coded band is a bug.

## corporationTax

- **Responsibility:** CT computation, CT1 worksheet, close-company surcharge.
- **Key files & exports:** `src/domain/corporationTax/computation.ts` — `computeCorporationTax`, `computeBase`, `capitalAllowances`, `section440Surcharge`, `section441Surcharge`, `closeCompanySurcharge`. `ct1.ts` — `buildCt1Worksheet`, `ct1Reconciliation`. `subjects.ts`, `ruleManifest.ts`.
- **Tests:** colocated under `src/domain/corporationTax/`.
- **Modify when:** CT law or the CT1 layout changes. **Do not change without considering:** add-backs and capital allowances are rule-driven; the year-end pack is a bridge worksheet only — no CT filing (docs/RUNNING.md "What this does not do").

## construction (RCT)

- **Responsibility:** construction-sector RCT — subcontractors, contracts, payment notifications, deductions, RCT35 returns.
- **Key files & exports:** `src/domain/construction/rct.ts` — `registerSubcontractor`, `recordRctContract`, `recordContractNotification`, `notifyRctPayment`, `recordDeductionAuthorisation`, `payRctPayment`, `rctPeriod`, `fileRctReturn`, `payRctReturn`, `reconcileRct`, `listSubcontractors`/`listRctContracts`/`listRctPayments`. `projects.ts` — project costing. `ruleManifest.ts`.
- **Tests:** colocated; CLI side in `src/agent/construction.test.ts`.
- **Modify when:** RCT procedure or rates change. **Do not change without considering:** every payment notification feeds a deduction — the RCT deduction and the payment notification are one workflow, not two.

## payroll (EPIC 20 — in progress)

- **Responsibility:** PAYE/USC/PRSI from rules, pay runs, payslips, PPSN validation, ERR benefits. **Revenue submissions are not sent** (issue #528).
- **Key files & exports** (re-exported from `src/domain/payroll/index.ts`): `ppsn.ts` — `normalisePpsn`, `ppsnCheckCharacter`, `isValidPpsn`, `requireValidPpsn`. `calendar.ts` — `PERIODS_IN_YEAR` (52/26/12), `periodNumber`, `periodDates`. `statutory.ts` — `taxToCutOff`, `uscOnBands`, `classAPrsi`. `employees.ts` — `createEmployee`, `recordPpsn`, `recordCessation`, `setEmploymentTerms`, `listEmployees`. `rpn.ts` — `recordRpn`, `rpnOn`, `parseUscBands`. `compute.ts` — `computePayslip`, `yearToDate`. `runs.ts` — `createPayRun`, `recomputePayRun`, `postPayRun`, `reversePayRun`, `payNetWages`. `err.ts` — `recordSmallBenefit`, `errParticulars`, `reconcileErr`, `markBenefitsSubmitted`. `reports.ts` — `payRunTotals`, `monthlyPayrollSummary`, `reconcilePayroll`, `yearEndSummary`. `figures.ts` — `PayrollFigures`.
- **Tests:** colocated; CLI side in `src/agent/payroll.test.ts`.
- **Modify when:** payroll rules or the run lifecycle change. **Do not change without considering:** ADR-0014 — payroll figures come from RPNs and rules, never hand-keyed; PPSN validation is a hard gate.

## reports

- **Responsibility:** read-only statements built from posted journal lines.
- **Key files & exports:** `src/domain/reports/financial.ts` — `profitAndLoss`, `balanceSheet`, `explainAccount`. `cashFlow.ts` — `cashFlowStatement`. `analysis.ts` — comparative statements, `incomeExpenseByMonth`, `invoicesByParty`. `schedule3A.ts` — FRS 102 Format 1 layouts (`BALANCE_SHEET_FORMAT_1`, `PROFIT_AND_LOSS_FORMAT_1`, `mapAccountToFormatItem`, `schedule3ABalanceSheet`, `schedule3AProfitAndLoss`). `companySize.ts` — small/medium/large criteria. `yearEnd.ts` — `yearEndPack`. `explain.ts`, `ledger.ts` (base `trialBalance`). UI reads them via `src/lib/queries.ts`.
- **Tests:** colocated.
- **Modify when:** a statutory layout or report definition changes. **Do not change without considering:** reports read posted lines only — they never post; ADR-0017 (statutory layouts from ledger movements).

## backup

- **Responsibility:** versioned, hash-verified backups and restore.
- **Key file & exports:** `src/domain/backup/backup.ts` — `createBackup`/`createBackupSync` (WAL-checkpoints via `pragma wal_checkpoint(TRUNCATE)`, copies `database.db` + the whole `documents/` tree into `backups/v<N>/` (N = max+1, never overwritten), writes `manifest.json` with per-file SHA-256 + `databaseSha256`), `verifyBackup` (re-checks every hash; refuses if not usable unless `force`), `listBackups`, `restoreBackup` (caller then `resetDatabase()`), `backupRoot`.
- **Restore flow:** `restoreBackupAction` (`src/app/actions.ts:1084`, gated by `backup.manage`) runs `verifyBackup`, moves the current DB + documents into `backups/pre-restore-<ISO timestamp>` first (undo), deletes stale `-wal`/`-shm`, copies the backup in, then `resetDatabase()` reopens the handle.
- **Tests:** colocated under `src/domain/backup/`.
- **Modify when:** backup format or restore semantics change. **Do not change without considering:** the manifest hash chain is the integrity story — never weaken `verifyBackup`.

## review

- **Responsibility:** the anomaly scanner that feeds the review queue. `src/domain/review/anomalies.ts` — `scanForAnomalies` (unusual supplier amounts, document amount mismatches, round-number large payments, VAT arithmetic failures, impossible recovery, duplicate invoice numbers…), `syncAnomaliesToReviewQueue`. The queue itself is the `review_items` table (`src/db/schema/operations.ts:201`): kinds include `unmatched_transaction`, `unclassified_transaction`, `missing_document`, `uncertain_vat_treatment`, `uncertain_match`, `suspected_duplicate`, `reconciliation_difference`, `extraction_failed`, etc.; severity info|warning|error|blocking; status open|resolved|dismissed|snoozed|superseded; a `dedupeKey` so a repeated check updates its item. UI: `reviewQueue()` (`src/lib/queries.ts:396`); `resolveReviewItemAction` (`src/app/actions.ts:314`). Non-negotiable #7: nothing is silently repaired — a detected problem becomes a review item.
- **Tests:** `anomalies.test.ts`.
- **Modify when:** new anomaly detectors are added. **Do not change without considering:** every detector must upsert by `dedupeKey`, not insert duplicates.

## Other domain modules (not detailed here)

`assets` (register, depreciation, capital allowances), `config` (chart of accounts, periods, `createCompany`/`addBankAccount` setup, effective-dated mutations), `expenses` (claims, mileage rates), `farm` + `farmTax` (livestock, crops, allocations, stock relief, profit averaging), `forecast` (engine, scenarios, snapshots, recurring-pattern detection), `partnerships` (partner loans, interest, Form 1), `parties` (suppliers/customers, VIES status — `src/domain/parties/status.ts` `checkVatNumberWithVies` POSTs to the EU VIES REST API, stores the answer + audit event, tests inject `fetchImpl`), `projects`, `search`, `help`, `decisions` (audit-trail verification: `verifyAuditTrail`/`verifySerialization`/`verifyJournalBalance`/`verifyEvidenceChain`, `buildAccountingDecision`), `auth` (see [Security](Security)).

---

Related pages: [Data Model](Data-Model) · [Workflows](Workflows) · [API Reference](API-Reference) · [Security](Security) · [Testing Strategy](Testing-Strategy) · [Deployment & Operations](Deployment-Operations)

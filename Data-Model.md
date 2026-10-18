[Home](Home) · Data Model

# Data Model

Leabhar is a **local-first single book**: one SQLite file per install, owned by one company (multi-company rows exist but the UI operates on an "active company"). Storage is **better-sqlite3 + Drizzle ORM**. Money is **always integer minor units** — there is no float column anywhere in the accounting path.

## Schema layout

The Drizzle schema is split across `src/db/schema/*.ts` (24 files, 125 `sqliteTable` definitions), re-exported by `src/db/schema/index.ts`:

| File | Tables (verified) |
|---|---|
| `company.ts` | `companies`, `company_officers`, `share_capital`, `bank_accounts`, `loans`, `company_trading_names`, `company_trading_activities`, `company_registrations` |
| `config.ts` | `tax_rates`, `vat_treatments`, `accounts`, `account_mappings`, `accounting_periods`, `vat_periods`, `tax_deadlines`, `fx_rates`, `settings` |
| `parties.ts` | `suppliers`, `customers`, `customer_contacts` |
| `accounting.ts` | `journal_entries`, `journal_lines`, `vat_entries`, `recurring_journals`, `recurring_journal_lines`, `timing_adjustments` |
| `banking.ts` | `statement_imports`, `import_profiles`, `bank_transactions`, `reconciliations` |
| `documents.ts` | `documents`, `document_extractions`, `document_lines`, `document_vat_totals`, `document_matches`, `document_retention_policies` |
| `invoices.ts` | `invoices`, `recurring_invoices`, `recurring_invoice_lines`, `invoice_lines`, `payments`, `payment_allocations`, `reminder_letters`, `invoice_reminders`, `purchase_orders`, `purchase_order_lines`, `recurring_bills`, `expected_bills` |
| `operations.ts` | `rules`, `fixed_assets`, `fixed_asset_transfers`, `depreciation_charges`, `review_items`, `audit_events`, `users`, `company_members`, `sessions`, `backups`, `glossary_terms` |
| `irishRules.ts` | `irish_knowledge_sources`, `irish_act_provisions`, `irish_tax_rules`, `irish_rule_decisions`, `irish_tax_rule_tests`, `irish_rule_links`, `irish_rule_bindings`, `irish_rule_version_map`, `irish_rule_versions_retained`, `rules_store_seen` (+ 5 `visible_*` TEMP views declared `.existing()`) |
| others | `capitalGoods.ts`, `corporationTax.ts`, `partners.ts`, `expenses.ts`, `payroll.ts` (9), `inventory.ts` (7), `farm.ts` (11), `farmTax.ts` (5), `construction.ts` (7: `projects`, `sites`, `rct_subcontractors`, `rct_contracts`, `rct_payments`, `rct_returns` + 1), `projectCosting.ts`, `statutoryReporting.ts`, `forecast.ts` (9) |

## Core entities and relationships

```mermaid
erDiagram
    companies ||--o{ accounts : "chart"
    companies ||--o{ bank_accounts : "banks"
    companies ||--o{ journal_entries : "posts"
    companies ||--o{ vat_periods : "files"
    companies ||--o{ invoices : "issues"
    companies ||--o{ documents : "evidence"
    companies ||--o{ suppliers : has
    companies ||--o{ customers : has
    companies ||--o{ accounting_periods : spans
    companies ||--o{ users : via_company_members
    companies ||--o{ sessions : "auth scoped"

    accounts ||--o{ journal_lines : "posted to"
    journal_entries ||--|{ journal_lines : "balanced set"
    journal_entries ||--o{ vat_entries : "snapshots"
    journal_entries ||--o{ audit_events : "described by"

    bank_accounts ||--o{ bank_transactions : "statement lines"
    statement_imports ||--o{ bank_transactions : "wrote"
    bank_accounts ||--o{ reconciliations : "signed off"
    bank_transactions }o--|| journal_entries : "classified into"

    documents ||--|{ document_lines : "draft lines"
    documents ||--|{ document_vat_totals : "per-rate bands"
    documents ||--o{ document_extractions : "drafts"
    documents ||--o{ document_matches : "scored vs bank"
    documents }o--|| invoices : "posted as"

    invoices ||--|{ invoice_lines : contains
    invoices ||--o{ payments : settled_by
    payments ||--|{ payment_allocations : splits
    suppliers ||--o{ invoices : "bills"
    customers ||--o{ invoices : "sales"

    vat_periods ||--o{ vat_entries : "aggregated into VAT3"
    vat_treatments ||--o{ vat_entries : "snapshotted"
    tax_rates ||--o{ vat_entries : "snapshotted"

    irish_tax_rules ||--o{ irish_act_provisions : cites
    irish_act_provisions ||--o{ irish_knowledge_sources : "verbatim from"
    irish_tax_rules ||--o{ irish_rule_links : "typed links"
    irish_tax_rules ||--o{ irish_rule_decisions : "append-only review"
```

Key relationship facts (verified in `src/db/schema/`):

- **Every table is company-scoped**: `companyId` is `notNull` and references `companies.id`. Queries add `eq(table.companyId, company.id)` as defense in depth (docs/API.md rule 4).
- **FKs everywhere**: `journal_lines.journalEntryId → journal_entries`, `journal_lines.accountId → accounts`, `vat_entries.vatTreatmentId/taxRateId/vatPeriodId/journalEntryId/invoiceLineId`, etc.
- **Uniques**: `journal_entries (companyId, entryNumber)`; `journal_lines (journalEntryId, lineNumber)`; `accounts (companyId, code)`; `vat_treatments (companyId, code, effectiveFrom)`; `fx_rates (companyId, fromCurrency, toCurrency, rateDate)`; `bank_transactions (bankAccountId, fingerprint, occurrenceIndex)`; `document_lines (documentId, lineNumber)`; `irish_knowledge_sources (citation, sha256)`; `irish_act_provisions (sourceId, sectionNumber)`; `irish_tax_rules (companyId, ruleKey, ruleVersion)`; `account_mappings (companyId, accountId, chartName)`.
- **Indexes** on company + date/status/amount across `bank_transactions`, `documents`, `invoices`, `payments`, `journal_entries`/`journal_lines`, and `review_items (company, status, severity / dedupeKey / entity)`.

## VAT period state

`vat_periods.status` enum: `open | review | ready | locked | submitted` (schema `src/db/schema/config.ts:210-212`). `submitted` snapshots `filedT1Minor..filedT4Minor` + `submissionReference` so later edits are visible. Writing VAT into a locked/submitted period is refused by `assertVatPeriodWritable` (`src/domain/vat/engine.ts:25`).

## Migration strategy

- Migrations live in `drizzle/`: **62 numbered SQL files** (`0000_sleepy_bushwacker.sql` … `0061_rules_store_seen_versions.sql`) plus `drizzle/meta/` snapshots and `_journal.json`.
- `drizzle.config.ts` points at `./src/db/schema/index.ts`, out `./drizzle`, dialect `sqlite`.
- **Flow:** edit `src/db/schema/*.ts` → `npm run db:generate` (drizzle-kit generate emits the next SQL file + snapshot) → the migration is applied by `npm run db:migrate` (`tsx src/db/migrate.ts`, which calls `migrate(db, { migrationsFolder })` from `drizzle-orm/better-sqlite3/migrator` — see `src/db/migrate.ts`).
- **Auto-applied at startup:** `getDb()` (`src/db/index.ts`) runs migrations on first call in the Next server (guarded by a `migrationsApplied` flag, idempotent via `__drizzle_migrations`), then attaches the rules store, migrates the book onto it, and checks for store updates. `openBook()` does the same for CLI/seed callers. A packaged install therefore needs **no** `db:migrate` step.
- **Drift warning:** nothing in CI enforces that `drizzle/` matches the schema — a developer can edit schema without generating. The local gate (`npm run typecheck && npm test`) is the only check (AGENTS.md).
- **Connection pragmas** (`src/db/index.ts` `openSqlite`): `journal_mode = WAL`, `foreign_keys = ON`, `synchronous = FULL`, `busy_timeout = 5000`. WAL + FULL synchronous means a committed transaction survives a crash — the durability story for a local book.

## Transaction boundaries

Drizzle's `db.transaction((tx) => …)` (better-sqlite3 BEGIN/COMMIT; nested calls become savepoints) is used pervasively — ~40+ call sites in `src/domain`, `src/db`, `src/app` (verified by `rg '\.transaction\('`). The design rule (issue #231): **a path that posts then updates runs as one transaction**, so a later refusal rolls back the earlier post; `assertAccountingPeriodOpen` is called up front for multi-entry paths.

Representative boundaries:

| Workflow | Wrapping call | File |
|---|---|---|
| Post a journal | `postJournalEntry` → `db.transaction` | `src/domain/accounting/journal.ts:176` |
| Reverse a journal | `reverseJournalEntry` | `src/domain/accounting/journal.ts:386` |
| Import a statement | `importStatement` | `src/domain/banking/import.ts:166` |
| Classify a bank line | `classifyTransaction` via `atomically()` | `src/domain/banking/classify.ts:82` |
| Complete a reconciliation | `completeReconciliation` | `src/domain/banking/reconciliation.ts:633` |
| Create an invoice | `createInvoice` via `atomically()` | `src/domain/invoicing/invoices.ts:232` |
| Record a payment | `recordPayment` | `src/domain/invoicing/payments.ts:696` |
| Post a confirmed document | `postDocumentAsInvoice` via `atomically()` | `src/domain/consolidation/postDocument.ts:208` |
| Settle a bank line | `settleBankTransaction` via `atomically()` | `src/domain/consolidation/settle.ts:55` |
| Confirm a document | `confirmDocument` | `src/domain/documents/review.ts:259` |
| Store a document | `storeDocument` | `src/domain/documents/storage.ts:140` |
| Create VAT entries | `createVatEntries` | `src/domain/vat/engine.ts:573` |
| Transition a VAT period | `transitionVatPeriod` | `src/domain/vat/periodClose.ts:516` |

`atomically(db, steps)` (`src/domain/accounting/journal.ts:123`) is the shared helper for multi-step workflows.

## Immutability: DB level vs app level

There is **no DB trigger or constraint** that makes a posted journal immutable — immutability is enforced **in code** and tested:

- `assertEntryMutable(entry)` (`src/domain/accounting/journal.ts:495`) refuses edits to `isPosted` entries → `ImmutableEntryError`. Corrections are reversing entries via `reverseJournalEntry` (AGENTS.md non-negotiable #2).
- Tested by `src/domain/accounting/immutability.test.ts` and `journal.integrity.test.ts`.
- Bank transactions are write-once evidence (non-negotiable #4): imported date/amount/description/reference are never edited; classification lives in adjacent columns.
- Documents are never modified (non-negotiable #5): the SHA-256 recorded at ingest is re-checkable via `verifyDocumentIntegrity` (`src/domain/documents/storage.ts:228`); the content-addressed store never overwrites (`writeFileSync(..., { flag: 'wx' })`).
- Configuration is effective-dated, never overwritten (non-negotiable #6): `tax_rates`, `vat_treatments`, `accounts` etc. carry `effectiveFrom`/`effectiveTo`; `supersedeTaxRate` closes the old row and inserts a new one. Posted `vat_entries`/`journal_lines` **snapshot** the resolved rate/boxes/account code+name at post time, so later config edits cannot rewrite history.
- **Audit trail:** `audit_events` is append-only, written **inside the same transaction** as the change it describes (`src/db/schema/operations.ts:259`; columns: entityType/entityId, action, field, previousValue/newValue, source `user|rule|import|system|ai`, actor, reason, requestId). `src/domain/decisions/auditTrail.ts` provides `verifyAuditTrail`/`verifySerialization`/`verifyJournalBalance`/`verifyEvidenceChain` over a serialised decision.

## Backup / restore data flow

```mermaid
flowchart LR
    A[Live book: data/accounting.db + storage/documents/] -->|createBackupAction| B[backups/vN/]
    B --> B1[database.db]
    B --> B2[documents/ tree]
    B --> B3[manifest.json: per-file sha256 + databaseSha256]
    C[restoreBackupAction] -->|verifyBackup: re-hash every file| B
    C -->|moves current state aside| D[backups/pre-restore-<ISO timestamp>/]
    C -->|copies backup in + resetDatabase()| A
```

- Backups are **versioned directories** `backups/v<N>/` (N = max+1, never overwritten) containing `database.db`, the `documents/` tree, and `manifest.json` (`src/domain/backup/backup.ts:23-56,60-110`). WAL is checkpointed (`wal_checkpoint(TRUNCATE)`) before the copy.
- Restore verifies every hash first and **refuses if not usable unless `force=true`**; the current DB + documents are moved aside into `backups/pre-restore-<ISO timestamp>` first (undo path); stale `-wal`/`-shm` are deleted; `resetDatabase()` (`src/db/index.ts`) closes the cached handle so the next `getDb()` reopens the restored file.
- Runtime paths are env-overridable via `src/lib/paths.ts`: `DATABASE_PATH` (default `./data/accounting.db`), `DOCUMENT_STORAGE_PATH` (`./storage/documents`), `BANK_IMPORT_WATCH_PATH` (`./storage/inbox`), `BACKUP_PATH` (`./backups`), `LEABHAR_LOG_DIR`. In packaged mode (`LEABHAR_PACKAGED=1`) `APP_ROOT` and `DATA_ROOT` split binaries from user data so uninstall never deletes books (issue #59).

## Data lifecycle

1. **Ingest** — bank statement import or document upload writes evidence rows (write-once).
2. **Extract/classify** — drafts and proposals only; nothing posts. `provenanceStatus` marks every derived value (`imported`, `ai_extracted`, `user_confirmed`…); AI may propose, never overwrite `user_confirmed` (non-negotiable #8).
3. **Confirm** — a person confirms a document; `reviewStatus=confirmed`, per-field audit events.
4. **Post** — `postJournalEntry` writes balanced, immutable `journal_entries`/`journal_lines` + snapshots + audit, all in one transaction.
5. **Reconcile/lock** — bank reconciliations sign off; VAT periods transition to `submitted` with filed figures snapshotted; accounting periods lock (override audited).
6. **Report/export** — read-only aggregation; exports are values-only (no spreadsheet formulas — `src/lib/exports.ts`).
7. **Backup/restore** — versioned, hash-verified; restore moves current state aside first.

---

Related pages: [Home](Home) · [Core Modules](Core-Modules) · [Workflows](Workflows) · [API Reference](API-Reference) · [Security](Security) · [Testing Strategy](Testing-Strategy) · [Deployment & Operations](Deployment-Operations)

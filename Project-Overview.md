[Home](Home) > [Project-Overview](Project-Overview)

# Project Overview and Product Behaviour

What Leabhar actually does, for whom, under which rules, and what is finished
versus in progress. Grounded in `README.md`, `docs/DOMAIN_MODEL.md`,
`docs/RUNNING.md`, and the source under `src/`.

## Core features

### Books and ledger (`src/domain/accounting`, `src/domain/config`)

- Double-entry journals that must balance in base currency before they post;
  at least two lines, one-sided non-negative amounts, active accounts only.
- **Posted entries are never edited** — a correction is a reversing entry
  (`reverseJournalEntry`, cross-linked via `reversalOfId`/`reversedByEntryId`).
- Chart of accounts that follows the entity type: a company has share capital,
  dividends and a directors' account; a sole trader has a capital account and
  drawings; each partner has their own capital and current accounts.
- **Effective-dated configuration** — rates, VAT treatments and profit shares
  are superseded from a date, never overwritten; every historical entry
  resolves the configuration as of its own date and snapshots what it used.
- **Money is integer minor units with a currency**, never floats
  (`src/domain/money.ts`).
- Foreign-currency transactions carry the exchange rate used (stored as an
  exact rational so the conversion is reproducible).
- Accounting periods (financial year / month / quarter / custom) and VAT
  periods, both with lock states.
- Controlled adjustments (each requiring a reason), accruals/prepayments,
  recurring journals, depreciation schedules and a fixed-asset register with
  disposals.
- Reports: trial balance, profit and loss, balance sheet, cash flow,
  comparatives, income/expense by month, invoices by party; CSV/XLSX exports
  containing **values, never formulas** (`src/lib/csv.ts`, `src/lib/exports.ts`).

### Bank and documents (`src/domain/banking`, `src/domain/documents`, `src/domain/extraction`)

- Bank statement import from **CSV, XLSX, OFX and camt.053**, with saved
  column-mapping profiles. Dedupe by file SHA-256 and per-transaction
  fingerprint, so re-importing the same file adds nothing.
- Imported bank lines are **write-once evidence**: classification, matching and
  reconciliation live in adjacent columns; the imported date, amount,
  description and reference are never edited.
- Bank reconciliation compares the statement against the ledger, decomposes
  any difference into named reconciling items, and flags suspected duplicates.
- A **content-addressed document store**: invoices, receipts and statements are
  kept by SHA-256 hash, never modified, duplicates flagged not overwritten.
- **Extraction** reads the PDF text layer with a deterministic local provider
  (header fields, line items, VAT totals per rate, invoice wording such as
  "reverse charge"); an optional Anthropic provider can be switched on. Either
  way, **the arithmetic is re-checked in code** at review time
  (`checkDocumentValues`), and posting re-checks the posted total against the
  confirmed gross within one cent per line.
- **Review before use**: an extracted document is a draft. Nothing downstream
  (matching, posting, VAT) uses it until a person has checked it against the
  page and confirmed it.

### Invoices and payments (`src/domain/invoicing`, `src/domain/consolidation`, `src/domain/matching`)

- Invoice-led posting: a confirmed purchase or sales invoice is posted line by
  line with the VAT it states; the bank line then settles it, directly or as a
  payment a director made personally.
- **Input VAT only from a confirmed invoice.** A purchase with no confirmed
  invoice claims no input VAT and is flagged; a bank amount is never split
  into net and VAT.
- Checks on each invoice: missing particulars required by S.I. 639/2010
  reg.20(2) (posting refused, or VAT held back), foreign VAT charged, a
  reverse charge shown with VAT on it, the wrong VAT number or none, late
  issue, a credit note that exceeds or doesn't match its original.
- Sales invoicing including credit notes, part payments, on-account cash,
  bad-debt write-off with the s.99 relief claim, and aged debtors.
- Scored matching of documents to bank lines on explainable factors
  (amount, date proximity, reference, party), with thresholds
  matched/probable/possible; a person accepts, rejects or links.

### VAT (`src/domain/vat`)

- Treatment suggestions from a **statutory rules knowledge base**: each rule
  quotes the Act, Schedule or Revenue guidance it comes from, with a
  re-checkable file hash. Coverage spans rates (including Finance Act 2025
  changes), exemptions, place of supply and reverse charges, input VAT
  restrictions, and the property/margin/other schemes.
- Facts only a person can confirm are recorded by name before the rules depend
  on them: where a supplier or customer is established, a customer's VAT
  number (with a live VIES check), whether the company is an RCT principal,
  the cash-receipts basis authorisation.
- The **VAT3 return** on the invoice basis or the cash-receipts basis (cash
  basis applies to sales only). Every box (T1–T4, E1, E2, ES1, ES2, PA1)
  drills down to its entries; each box's mapping cites Revenue's definition.
- Reconciliation of each return: each box equals the sum of its entries; the
  VAT ledger accounts agree with the return; anything not yet classified or
  confirmed is listed as excluded, with its value.
- Annual Return of Trading Details (by rate) and VIES statements per customer
  VAT number.
- Capital goods scheme register with s.64 adjustments; apportionment for
  dual-use inputs; cash-basis eligibility checks.
- **Locked or filed returns are never changed** — a correction goes into an
  open period.

### Corporation tax (`src/domain/corporationTax`)

A computation from accounting profit to tax, where each adjustment cites its
section and lists the ledger lines behind it: add-backs (depreciation,
entertainment and gifts, fines, private and capital items, taxes on income),
capital allowances (wear and tear, balancing allowances/charges, short
accounting periods, 100% energy-efficient equipment claims flagged for the
SEAI list check), rates (12.5% trading / 25% other, read from the rules), loss
relief (losses carried forward automatically; a s.396A or s.396B claim is a
person's decision), close-company surcharge (ss.440/441), and the dates
(preliminary tax, CT1 filing). The CT1 worksheet is prepared.

Expense lines that look like entertainment, fines or private costs get a
suggested treatment; so do income outside the trading accounts, loss claims and
close-company status. **The figures use the suggestion until a person records a
choice.**

### Income tax (`src/domain/incomeTax`)

For sole traders and partnerships (not PAYE): basis period for the year
including commencement/cessation rules; capital allowances for the year of
assessment (s.284) given against its basis period; trading losses carried
forward against later profits of the same trade (s.382) automatically, a claim
against other income of the year (s.381) as a person's decision; a
partnership's losses split by the profit shares in force, day by day; each
person's liability (income tax at bands and credits, USC, PRSI Class S); Form 11
preparation laid out as the return asks, with the self-assessment
reconciliation and the tax provision; payment dates (preliminary tax, return
date).

### Payroll (`src/domain/payroll`) — in progress

EPIC 20: employees with the S.I. 345/2018 particulars (PPSN validated by check
character, employer reference, commencement/cessation, pay frequency, director
flags), effective-dated employment terms, Revenue payroll notifications (RPNs)
recorded by hand, pay runs that compute PAYE/USC/PRSI from the rules, posted
payroll journals, net-wage and payroll-tax payments against bank lines,
payroll reconciliation, and Enhanced Reporting Requirements (ERR) reportable
benefits. The RPN is copied by hand from ROS until retrieval is built (#528).
**Nothing is submitted to Revenue yet** — `payroll-submission --run <id>`
lists what to enter on the ROS online form (`docs/RUNNING.md`).

### Other modules

- **Farm and farm tax** (`src/domain/farm`, `src/domain/farmTax`): livestock
  and crops, allocations, stock relief, profit averaging, partnership farm tax.
- **Construction RCT** (`src/domain/construction`): subcontractors, contracts,
  RCT35 returns, deductions.
- **Inventory** (`src/domain/inventory`): FIFO/weighted-average costing,
  movements, stocktakes, closing stock at lower of cost and NRV (FRS 102 s.13).
- **Projects** (`src/domain/projects`): project costing.
- **Forecast** (`src/domain/forecast`): engine, scenarios, snapshots,
  recurring-pattern detection, tax outflows.
- **Assets** (`src/domain/assets`): register, depreciation, capital allowances.
- **Partnerships** (`src/domain/partnerships`): partner loans, interest,
  allocation statements, Form 1.

### Year-end, review and evidence

- A **year-end pack**: financial statements, the tax computation, a fixed
  asset schedule, VAT period summaries, and a document bundle whose hashes can
  be verified.
- A **review queue** (`review_items`) for anomalies (unusual amounts, VAT
  arithmetic failures, duplicates, suspense balances), rule conflicts, and
  suggestions no one has confirmed yet. Every flag is a question for a person,
  not something Leabhar silently repaired.
- An **append-only audit trail** of who did what and when, written in the same
  transaction as the change it describes.
- A **statute viewer**: every rule links to the exact slice of source text it
  quotes, and the file's hash can be re-checked.
- A **coverage matrix** (`docs/rules/coverage-matrix.json`), checked by a test:
  for each provision in scope, whether it is ruled, deferred or not applicable.
- **Backups** with SHA-256 manifests, versioned, never overwritten; restoring
  moves the current state aside first — nothing is deleted.

## Main user journeys

The canonical journey (README.md "How to use it"):

1. **Set up the business.** Choose company, sole trader or partnership. Enter
   the year end, VAT registration and basis, and VAT period frequency. For a
   partnership, add the partners and their profit shares. Record the facts VAT
   turns on: RCT principal status, and the cash-basis authorisation if used.
2. **Load the rules.** The statutory knowledge base loads from the catalogue;
   its rules are suggestions until reviewed.
3. **Import bank statements** for each account.
4. **Add documents.** For each invoice and receipt, open it on the review
   screen, check the extracted fields against the page, and confirm it.
   Nothing unconfirmed is used.
5. **Post confirmed invoices**, choosing each line's VAT treatment where more
   than one is offered. Then settle each bank line against its invoice, or
   record a director-paid expense.
6. **Classify everything else** (wages, tax payments, transfers, dividends or
   drawings) and reconcile each bank account to its statement.
7. **Work the review queue.**
8. **Each VAT period:** check the reconciliation and that the excluded-items
   list is empty; review the VAT3; lock the period once it's filed. Each year,
   also prepare the RTD; prepare VIES statements if you supply other EU
   businesses.
9. **At year end:** make the treatment decisions the computation asks for, then
   hand the year-end pack to your accountant.

The import → classify → review → post → reconcile path, the document
upload → extract → confirm → post path, and the VAT3 generation/reconciliation
path are traced step by step in [Workflows](Workflows).

## Business rules (the non-negotiables)

From `AGENTS.md`, each "enforced by tests; breaking one is a bug, not a
trade-off":

1. **Money is integer minor units.** Never a float, never a bare number
   without a currency. `asMinor()` rejects non-integers.
2. **Posted journals are immutable.** No update path exists for a posted entry.
3. **Every journal entry balances** in base currency, enforced at post time
   inside the transaction that writes it.
4. **Bank transactions are write-once evidence.** Classification lives in
   adjacent columns; the imported evidence is never edited.
5. **Documents are never modified.** Extraction reads; the SHA-256 recorded at
   ingest is re-checkable.
6. **Configuration is effective-dated, never overwritten.** Historical entries
   resolve config as of their own date and snapshot what they resolved.
7. **Nothing is silently repaired.** A detected problem becomes a review item.
8. **Provenance is mandatory.** Every derived value carries `source` and
   `provenanceStatus`. AI may propose; it may never overwrite `user_confirmed`.

Additional product-level rules worth knowing:

- **AI can propose; rules decide; accounting engines post; verification
  proves** (`docs/trust/TRUST_MODEL.md`). The LLM is never in the arithmetic
  path.
- A reverse-charge invoice total is the **net**, not the gross.
- The cash-receipts basis applies to **sales only**.
- A transaction that posts then updates runs as **one transaction**, so a later
  refusal rolls back the earlier post (issue #231).
- Input VAT is held back when a purchase has no confirmed supplier invoice, or
  is a late claim outside the s.99(4) four-year limit.

## Implemented vs in-progress vs not planned

**Implemented and in daily use** (per README "What it does" and the domain
modules): books/ledger, bank import and reconciliation, document store and
review, extraction (local + optional Anthropic), invoicing and payments,
matching, VAT engine/VAT3/reconciliation/RTD/VIES/capital goods, corporation
tax computation + CT1 worksheet, income tax computation + Form 11, farm and
farm tax, construction RCT (subcontractor side), inventory, projects, forecast,
assets, partnerships, year-end pack, review queue, audit trail, statute
viewer, backups.

**In progress:**

- **Payroll (EPIC 20, issues #524–#527, #315/#316 per AGENTS.md):** computation,
  posting, ERR and reconciliation exist; Revenue submission does not (#528).
- **RCT for principal contractors**, including payment notifications and
  returns (README.md, #213).
- **FRS 102 / Section 1A financial statements and CRO filings** (README.md,
  #214). The Schedule 3A Format 1 balance sheet and P&L layouts exist
  (`src/domain/reports/schedule3A.ts`, issue #554) but the notes and
  directors' report are not prepared.
- **An accountant pack** of tax-ready documents with every flagged item listed
  (README.md, #215).
- **VAT taxable amount rules** in VATCA ss.36–45 (#245), and the remaining VAT
  rate and exemption paragraphs (#205, #206).
- Flagged, not computed: motor vehicle cost and emissions limits on capital
  allowances (#211), chargeable gains, charges on income, group relief,
  associated companies' share of the surcharge threshold, a spouse's second
  income, other non-trading income of an individual, PRSI Class S before
  25 September 2026 and the €5,000 Class S threshold.

**Explicitly not planned (for this product):**

- A **hosted multi-client practice system**. Local-first is a scope decision,
  not a gap: "Build nothing that needs a Leabhar server" (AGENTS.md). A hosted
  version "comes later" and is tracked as future work (#295 roadmap index).
- **Filing anything** with Revenue or the CRO. Leabhar produces figures and
  evidence; a person files them.

## Input and output behaviour

- **Inputs:** bank statement files (CSV/XLSX/OFX/camt.053), invoice/receipt
  documents (PDF and images), manual entries via forms or the CLI, RPN data
  copied from ROS, and configuration entered on the settings screens.
- **Outputs:** posted journals and VAT entries in the SQLite book; the VAT3
  return (viewed, drilled into, exported); CT/IT computations and worksheets;
  the year-end pack; CSV/XLSX exports (values only, formula-injection
  neutralised); PDFs for invoices, statements, reminders and purchase orders
  (`pdf-lib`); a review queue; an audit trail.
- **External calls:** exactly two — the EU VIES VAT-number check (live, answer
  stored as evidence) and the optional Anthropic extraction provider. No email,
  no update checker, no telemetry (verified by `rg` over `src/domain`,
  `src/lib`, `src/app`; the launcher polls only localhost `/api/health`).

---

*Related: [Home](Home) · [Architecture-Overview](Architecture-Overview) · [Workflows](Workflows) · [Core-Modules](Core-Modules) · [Known-Limitations-and-Debt](Known-Limitations-and-Debt)*

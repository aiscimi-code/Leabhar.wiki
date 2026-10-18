[Home](Home) › Glossary

# Glossary

Domain terms **as used in this repo**. Each entry: one-line definition +
where it appears. The app also has an in-app glossary page
(`src/app/glossary/page.tsx`) backed by the `glossary_terms` table
(`src/db/schema/operations.ts:378`).

## VAT

- **VAT3** — the periodic VAT return (boxes T1/T2 sales/purchases VAT,
  E1/E2/ES1/ES2 EU figures, PA1 import VAT). Built by
  `buildVat3Return` — `src/domain/vat/report.ts`.
- **RTD** — Return of Trading Details, the annual return due with the year's
  final VAT3 (VATCA s.76; S.I. 639/2010 reg.24(1)). — `src/domain/vat/rtd.ts`.
- **VIES** — the EU VAT Information Exchange System; `checkVatNumberWithVies`
  validates a party's VAT number against it live and stores the answer as
  evidence. — `src/domain/parties/status.ts`.
- **Reverse charge** — the customer self-accounts for VAT; the supplier
  charges none, so the invoice total is the **net**. Writes two VAT entries
  (output T1 leg + input T2 leg). — `src/domain/vat/engine.ts`.
- **Cash receipts (invoice) basis** — output VAT on sales is declared when
  payment is received, not when the invoice issues; input VAT is still
  reclaimed by the supplier's invoice date. — `src/domain/vat/basis.ts`.
- **Capital goods scheme (s.64)** — VATCA ss.63–64: the record tracking
  deductible use of capital goods over intervals; a change of use gives VAT
  payable or deductible (s.64(2)–(4)). — `src/domain/vat/capitalGoods.ts`.
- **VATCA** — VAT Consolidation Act 2010 (Act 31 of 2010). Sources:
  `catalogue/vatca-2010/`, `catalogue/vatca-2010-revised/`. Parsers:
  `src/domain/rules/vatcaParser.ts`, `vatcaRevisedSectionParser.ts`,
  `vatcaScheduleParser.ts`.
- **S.I. 639/2010 reg.20** — VAT Regulations 2010 reg.20(2) prescribes the
  invoice particulars required for input VAT (under s.66(1)). —
  `src/domain/consolidation/invoiceParticulars.ts`.

## Corporation & income tax

- **TCA 1997** — Taxes Consolidation Act 1997. Only partly ingested
  (s.530, s.530A/530E/530G/530H/530I, s.284). — `src/domain/rules/knowledgeBase.ts:108`,
  parser `src/domain/rules/tca1997SectionParser.ts`.
- **s.284** — TCA wear-and-tear (capital allowance) rate section; curated as
  `ct.wear_and_tear_rate`. — `src/domain/rules/corporationTaxCuration.ts:166`.
- **s.381** — TCA loss relief: a trading loss claimed against other income
  of the same year; the claimed amount is the person's own figure (ADR-0011).
  — `src/domain/corporationTax/subjects.ts:86`.
- **s.382** — TCA loss relief: earlier-year losses set against a partner's
  share of partnership profit, earliest first. — `src/domain/incomeTax/computation.ts:67`.
- **s.396A / s.396B** — TCA loss relief: s.396A sets a loss against trading
  income of this and the preceding period; s.396B then against tax on other
  income at the loss-value basis. — `src/domain/corporationTax/subjects.ts:66-67`.
- **Close company** — a company controlled by ≤5 participators (s.430);
  undistributed investment/estate income attracts the s.440 surcharge in a
  later period than the income. — `src/domain/corporationTax/subjects.ts:71`,
  `src/domain/rules/corporationTaxCuration.ts`.
- **Basis period** — the period whose profits are charged for a year of
  assessment under the income-tax basis rules. — `src/domain/incomeTax/computation.ts`.
- **SEAI list** — the Sustainable Energy Authority of Ireland list naming
  energy-efficient equipment eligible for 100% first-year capital
  allowances (TCA s.285A). — `src/domain/rules/corporationTaxCuration.ts:205`.

## Payroll and social welfare

- **USC** — Universal Social Charge, charged on pay across bands in order
  (S.I. 510/2018 reg.14(2)(a)). — `src/domain/payroll/statutory.ts`,
  `src/domain/config/chartOfAccounts.ts:282`.
- **PRSI Class S** — self-employment PRSI; no contribution below the
  prescribed amount (€5,000, S.I. 312/1996 art.92). —
  `src/domain/incomeTax/classSPrsi.ts`, `src/domain/rules/prsiClassSDisregard.ts`.
- **Prescribed amount** — the SWCA 2005 Sch.1 Part 3 para.3 threshold below
  which a self-employed contributor pays no Class S PRSI. —
  `src/domain/rules/prsiClassSDisregard.ts:16`.
- **SWCA** — Social Welfare Consolidation Act 2005; source of PRSI
  contribution classes and rates. — `src/domain/rules/payrollCuration.ts`,
  `src/domain/rules/incomeTaxCuration.ts`.

## Construction

- **RCT** — Relevant Contracts Tax: withholding on payments to
  subcontractors under relevant contracts (TCA 1997 s.530 et seq.). —
  `src/domain/construction/rct.ts`, `src/domain/rules/tca1997Ingestion.ts`.

## Reporting

- **FRS 102** — the financial reporting standard for SMEs; s.13 carries
  inventories at the lower of cost and net realisable value (this book
  computes cost only and flags the NRV test as the person's). Schedule 3A
  Format 1 statutory layouts are built from the ledger. —
  `src/domain/inventory/closing.ts`, `src/domain/reports/schedule3A.ts`.
- **FRS 102 Section 1A** — the small companies regime statement form;
  **not built yet** (issue #214). — README "Not built yet".

## Core accounting concepts

- **Minor units** — money is stored as a whole number of minor units
  (cents) with an explicit currency; no floats in the accounting path.
  — `src/domain/money.ts:1-20`.
- **Book** — one business's SQLite database (`data/accounting.db`); the
  unit of local-first storage. — `src/db/index.ts`, `src/lib/paths.ts`.
- **Review queue** — the `review_items` table: every detected problem
  (unmatched transaction, uncertain VAT treatment, anomaly…) becomes an
  item with severity and status; nothing is silently repaired. —
  `src/db/schema/operations.ts:201`, `src/lib/queries.ts:396`.
- **Findings** — validation results produced by checks (e.g.
  `validateVatPeriod`, `checkDocumentValues`); blocking findings refuse the
  action, warnings need acknowledgement. — `src/domain/vat/periodClose.ts`,
  `src/domain/documents/checks.ts`.
- **Coverage matrix** — `docs/rules/coverage-matrix.json`: one row per
  provision/treatment/transaction type with status rule / not_applicable /
  deferred; enforced by `src/domain/rules/coverage.test.ts`.
- **ADR** — Architecture Decision Record in `docs/adr/` (21 accepted;
  add new, never edit accepted).
- **EPIC** — a roadmap epic in the issue #295 index (48 epics, 9
  milestones); PRs must `Closes #N` the epic too.
- **Demo company** — seeded sample data loadable only into a book with no
  real companies (`loadDemoDataAction`, `src/db/seed/demo.ts`).

## Source-code index

| Concept | File |
|---|---|
| Money / minor units | `src/domain/money.ts` |
| Posting / journals | `src/domain/accounting/journal.ts` |
| VAT engine / treatments / rates | `src/domain/vat/engine.ts` |
| VAT3 return | `src/domain/vat/report.ts`, `src/domain/vat/filingPack.ts` |
| VAT period lifecycle | `src/domain/vat/periodClose.ts` |
| RTD | `src/domain/vat/rtd.ts` |
| Reverse charge / basis | `src/domain/vat/engine.ts`, `src/domain/vat/basis.ts` |
| Cash receipts basis | `src/domain/vat/cashBasis.ts` |
| Capital goods scheme | `src/domain/vat/capitalGoods.ts`, `capitalGoodsMath.ts` |
| VIES | `src/domain/parties/status.ts` |
| RCT | `src/domain/construction/rct.ts` |
| Payroll / USC / PRSI | `src/domain/payroll/` (`statutory.ts`, `runs.ts`, `rpn.ts`) |
| Income tax / Class S | `src/domain/incomeTax/` (`computation.ts`, `classSPrsi.ts`, `form11.ts`) |
| Corporation tax | `src/domain/corporationTax/` (`computation.ts`, `subjects.ts`) |
| Rules KB pipeline | `src/domain/rules/knowledgeBase.ts` |
| Rules store (ADR-0021) | `src/domain/rules/rulesStore.ts`, `visibleRules.ts` |
| Rule review lifecycle | `src/domain/rules/review.ts`, `effectiveReview.ts` |
| VAT suggestion | `src/domain/rules/vatSuggestion.ts` |
| Transaction lookup | `src/domain/rules/transactionLookup.ts` |
| Coverage matrix | `src/domain/rules/coverage.ts`, `coverage.test.ts`, `docs/rules/coverage-matrix.json` |
| Statute parsers | `src/domain/rules/*Parser.ts` |
| Citations | `src/domain/rules/citation.ts`, `ruleInfo.ts` |
| Statute viewer | `src/app/statutes/page.tsx`, `src/app/statutes/provision/[id]/page.tsx` |
| Review queue | `src/db/schema/operations.ts` (`review_items`), `src/lib/queries.ts:396` |
| FRS 102 / Schedule 3A | `src/domain/reports/schedule3A.ts`, `src/domain/inventory/closing.ts` |
| In-app glossary | `src/app/glossary/page.tsx`, `glossary_terms` table |
| Decisions (ADRs) | `docs/adr/` |
| Demo data | `src/db/seed/demo.ts`, `loadDemoDataAction` in `src/app/actions.ts` |

## Related

- [Rules Knowledge Base](Rules-Knowledge-Base)
- [AI Agent Guide](AI-Agent-Guide)
- [Data Model](Data-Model)
- [Home](Home)

[Home](Home) · ADRs

# Architecture Decision Records (ADRs)

`docs/adr/` holds **21 ADRs (0001–0021)** plus a `README.md` and a
`_template.md` (verified: `ls docs/adr/`). Each ADR records *why* a decision
was made, once, at the time it was made — `docs/DOMAIN_MODEL.md` records *what*
the system is; an ADR records *why* a choice was taken and what it cost
(docs/adr/README.md). The first six were recorded retroactively in September
2026 (issue #296) and are marked with the date written, not the date the
decision was first taken. Statuses below are read from each file's `Status:`
line: 20 **Accepted**, one (0006) **Superseded by ADR-0007**; none Proposed.

## Foundations: what the system is

- **0001 — One local book per install, no multi-tenant server** *(Accepted).*
  One install is one book: a single SQLite file holds one business's records,
  `companyId` scopes every row, and there is no multi-tenant server model.
  Consequence: a future multi-company install would be a *local* multi-book,
  still no server.
- **0002 — A pure, UI-independent domain layer** *(Accepted).* All accounting,
  VAT, matching and reporting logic lives in `src/domain/`, takes a plain
  `AppDatabase`, and imports no Next.js/React/browser module; web UI, CLI and
  tests call the same functions. Consequence: a report and the screen showing it
  cannot disagree.
- **0003 — Money as integer minor units, FX rates as rationals** *(Accepted).*
  Every monetary value is an integer count of minor units with an ISO 4217 code
  (`src/domain/money.ts` is the only constructor); FX rates are stored as an
  exact numerator/denominator pair and conversion rounds once, half-up, at
  posting. Consequence: no float can enter the books, and a stored conversion is
  reproducible and auditable.

## Ledger and journal invariants

- **0004 — Posted journals are immutable; corrections reverse** *(Accepted).*
  No code path updates or deletes a posted entry; `postJournalEntry` is the only
  writer and `reverseJournalEntry` posts a new, cross-linked entry with inverted
  lines. Consequence: a correction is visible as a correction, and a locked or
  filed VAT period is corrected in an open period, never edited.
- **0005 — Configuration is effective-dated, never overwritten** *(Accepted).*
  Tax rates, VAT treatments and the chart of accounts are superseded, never
  updated in place; consumers resolve configuration as of a date and snapshot
  what they resolved. Consequence: an entry posted in 2020 reports under 2020's
  rates even when computed today.
- **0008 — A journal line snapshots the account it was posted to**
  *(Accepted).* `journal_lines` carries `account_code`/`account_name` captured
  at post time, so renaming an account never rewrites what a posted line says.
  Consequence: each posted line is self-describing evidence; the live chart
  stays authoritative for current reports.
- **0009 — Engine workflows own the schedule; the ledger owns the facts**
  *(Accepted).* Recurring templates, accruals/prepayments and the year being
  closed are editable metadata; what they post is an ordinary journal entry
  identified by `source_type` + `source_id`, which is the idempotency key.
  Consequence: a run posts nothing that is already there and either completes or
  leaves nothing behind.
- **0012 — Where the year-end close puts the result, per entity type**
  *(Accepted).* `closeFinancialYear` sends the result to retained earnings for
  a company, to "Accumulated profits" for a sole trader, and to each partner's
  current account (day by day through share changes) for a partnership, so the
  books and the Form 1 cannot disagree. Consequence: the close refuses, naming
  the gap, when partners' shares do not add up to 100%.

## Access and documents

- **0006 — Local accounts per install; no workspace concept** *(Superseded by
  ADR-0007).* Originally three roles (`owner`, `user`, `readonly`) and no
  invitation flow; superseded once EPIC 03 (#298) asked for the people who
  actually open a business's books.
- **0007 — Roles and business membership within a local book** *(Accepted).*
  Eight roles, one permission matrix in `src/domain/auth/permissions.ts` applied
  on every surface, plus `company_members` membership; "invite" creates a local
  user with a one-time password. Consequence: every invite, removal and role
  change is audited in the same transaction; a removed user's row stays because
  the audit trail names it.
- **0010 — Documents are retired in two audited steps, and deletion is the only
  thing that removes a file** *(Accepted).* Archive is soft and reversible
  (refused while the document supports anything); hard delete is only on an
  already-archived document that supports nothing, and removes the stored file
  only when no other row shares it. Retention policies never delete anything —
  disposal is an explicit archive by a person. Consequence: a stored file is
  never modified, and a mistaken filing is recoverable until a person disposes
  of it.

## Tax computation decisions

- **0011 — An s.381 claim records the amount; the books cannot know the other
  income** *(Accepted).* s.382 carry-forward runs automatically; an s.381 claim
  against other income is a person's decision carrying the amount, and the
  computation never assumes one. Consequence: the claimed amount leaves the
  carry-forward pool, and the tax it saves is computed on the person's own
  return, not here.
- **0013 — Leabhar does not record an individual's non-trading income**
  *(Accepted).* One book is one business: a person's pensions, rents and
  employment income are not the business's transactions, and holding them in a
  partnership book would expose each partner's private income to every user.
  Consequence: where a return needs non-trading income, it is flagged for
  review, never computed.
- **0014 — Take an employee's figures from the RPN and the statutory figures
  from the rules** *(Accepted).* Employee-specific figures come from the RPN in
  force on the pay date (copied by hand until RPN retrieval exists, #528);
  statutory bands are curated rules with verbatim excerpts. Consequence: a
  figure no rule states for the pay date stops the payslip — it never falls back
  to a shipped constant and never omits the deduction.
- **0019 — Apportion basis-period profits by months when the dates are whole
  months** *(Accepted).* The income-tax engine counts whole calendar months
  where the sub-period and the account both begin on the first and end on the
  last day of a month, and counts days otherwise. Consequence: the engine
  matches the Part 4 Notes for Guidance examples (€12,000 × 6/12 = €6,000,
  issue #671) instead of day-count apportionment.

## Reporting and analysis

- **0015 — Keep stock periodically in the ledger, perpetually in a subledger
  costed by replay** *(Accepted).* The ledger stays periodic; `stock_movements`
  is an immutable perpetual subledger whose issue costs are computed by
  replaying movements in date and recording order (which also refuses negative
  stock on any date). Consequence: `postClosingStock` is the only path from the
  subledger to the ledger, and posts only when the stock account holds exactly
  what was last booked there.
- **0016 — Keep farm enterprise and crop analysis beside the ledger, as
  allocations of posted lines** *(Accepted).* Enterprise and crop analysis lives
  in `farm_allocations` — shares in basis points of posted income/expense lines,
  never exceeding 100% — rather than as a dimension on every journal line,
  which immutability (ADR-0004) forbids. Consequence: every crop cost is a
  posted figure, and the only path from farm records into the ledger is a
  livestock valuation posted like closing stock.
- **0017 — Lay out the cash flow and the statutory formats from ledger
  movements, classified by account** *(Accepted).* The cash flow statement
  (indirect method) and the Schedule 3A Format 1 layouts are derived from the
  posted ledger account by account; nothing new is posted, and totals are
  checked against the ledger. Consequence: a person can remap an account to
  another statutory item from a date, effective-dated like any configuration.
- **0018 — Date a forecast payment by a curated rule, or leave it undated**
  *(Accepted).* A forecast payment is dated by a curated rule carrying its rule
  key (VAT s.78(2), RCT s.530, corporation tax TDM 47-06-01, income tax
  31 October with a finding). Consequence: a payment with no curated date is
  listed in `undated` and kept out of the running balance — never placed on a
  guessed day.

## The statutory rules knowledge base

- **0020 — Keep the statutory rules in one registry, with stable keys, typed
  links and shipped review** *(Accepted).* One registry: a stable readable rule
  key plus a `key@version` ID; one `irish_tax_rules` table holding every version;
  one `irish_rule_links` table with a closed list of link kinds (`uses_value`,
  `rate_from`, `silenced_by`, `excludes`, `supersedes`, `cites`); declared
  per-computation consumer manifests; and graph checks in the test gate
  (dangling link, gap, overlap, cycle). A relationship that exists only in code
  is a bug. Consequence: "what is affected if this rule changes" is a query, not
  an archaeology exercise.
- **0021 — Ship the rules as a read-only database beside the app; a book keeps
  only its decisions** *(Accepted).* The rules store is `rules/rules.db`, a
  SQLite file under `APP_ROOT`, built once at package time (`npm run
  rules:build` in development) and never written after the build; the book
  attaches it read-only and a missing or stale store stops the open — no
  fallback to book-copied tables. A book that held copied rules migrates once,
  on open, after a backup. Consequence: the installer owns the store like any
  other binary, an upgrade replaces it wholesale, and review decisions stay in
  the book where they belong.

## How to add a new ADR

The process is in `docs/adr/README.md` and the shape in `docs/adr/_template.md`:
copy the template, take the next free number (numbers are never reused or
renumbered), write it before or in the same PR as the code that depends on it,
and set `Status` to `Accepted` (or `Proposed` while the PR is open). The
governing rule is AGENTS.md:118-119:

> architecture decisions and their rationale in `docs/adr/` (add an ADR for any
> decision a future contributor would re-litigate, **never edit an accepted
> one**)

`docs/adr/README.md` adds the supersession rule: "Never edit an accepted ADR.
Supersede it: write a new one and change the old record's `Status` to
`Superseded by ADR-NNNN`." (ADR-0006 → ADR-0007 is the worked example.)

---

Related pages: [Home](Home) · [Contribution Standards](Contribution-Standards) · [Rules Knowledge Base](Rules-Knowledge-Base) · [Architecture Overview](Architecture-Overview) · [Core Modules](Core-Modules) · [Data Model](Data-Model)

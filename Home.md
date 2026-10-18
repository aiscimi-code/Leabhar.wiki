[Home](Home) > **Home**

# Leabhar — Wiki Home

Leabhar is a **local-first bookkeeping and Irish tax-preparation system** for a
small business: a limited company, a sole trader, or a partnership. Everything
runs on your own machine. The books are a local SQLite file, documents are
stored on disk, and nothing leaves the machine unless you ask it to
(package.json `description`; README.md).

- **Version:** 0.3.0 (`package.json`)
- **Licence:** AGPL-3.0-only, with a separate commercial licence
  ([LICENSE](https://github.com/aiscimi-code/Leabhar/blob/main/LICENSE),
  [COMMERCIAL.md](https://github.com/aiscimi-code/Leabhar/blob/main/COMMERCIAL.md),
  [CLA.md](https://github.com/aiscimi-code/Leabhar/blob/main/CLA.md))
- **Author:** Intleacht Research Limited
- **Repository:** https://github.com/aiscimi-code/Leabhar (branch `main`)

## The problem it solves

Small Irish businesses keep their books in spreadsheets or in general-purpose
tools that know nothing about Irish VAT, corporation tax, income tax, RCT, or
the statutory forms. The result is figures that cannot be traced to a source,
rates applied from memory, and a year-end pack assembled by hand. Leabhar keeps
double-entry books from bank statements and invoices, and prepares the VAT and
tax figures that follow from them. **Each figure cites the provision of Irish
tax law it rests on**, and can be traced back to the invoice or bank line
behind it. Where the treatment is not certain, Leabhar does not guess: it flags
the item, suggests a treatment, offers the alternatives, and records the choice
a person makes (README.md).

It prepares figures and evidence for you and your accountant. **It does not
file anything** — there is no connection to Revenue (ROS) or the CRO — and it
does not replace professional advice.

## Who it is for

- A **sole trader, limited company, or partnership** in Ireland that wants its
  own books kept properly on its own machine.
- The business owner doing their own books.
- An **accountant or bookkeeper** opening the client's book locally (roles
  exist for this — see [Security](Security) and `docs/ROLES.md`).
- An **auditor** inspecting a book read-only.

It is explicitly **not** a hosted multi-client practice system: one business
per database file, local-first by design (README.md "Scale"; AGENTS.md "Scope").

## Main capabilities

- **Books and ledger** — double-entry journals that must balance; posted
  entries are never edited (a correction is a reversing entry); an
  effective-dated chart of accounts shaped by entity type; money held as
  integer minor units, never floats; FX transactions carry the rate used;
  accounting and VAT period locks; depreciation and a fixed-asset register;
  trial balance, profit and loss, balance sheet, CSV/XLSX exports.
- **Bank and documents** — bank statement import (CSV, XLSX, OFX, camt.053);
  imported bank lines are write-once evidence; bank reconciliation that breaks
  any difference into named causes; a content-addressed document store
  (SHA-256, never modified, duplicates flagged); a local deterministic
  extraction provider that reads the PDF text layer, with an optional
  Anthropic-backed provider; **review before use** — nothing extracted is used
  until a person confirms it.
- **Invoices and payments** — invoice-led posting with per-line VAT treatment;
  input VAT only from a confirmed invoice; sales invoicing with credit notes,
  part payments and aged debtors; scored document-to-bank-line matching.
- **VAT** — treatment suggestions from a statutory rules knowledge base where
  every rule quotes its source; the VAT3 return on invoice or cash-receipts
  basis with per-box drill-down; per-return reconciliation; RTD and VIES
  statements; capital goods scheme; apportionment and cash-basis checks;
  locked or filed returns are never changed.
- **Corporation tax** (limited companies) — a computation from accounting
  profit to tax with cited adjustments, capital allowances, rates, loss relief,
  close-company surcharge, and the CT1 worksheet.
- **Income tax** (sole traders and partnerships; not PAYE) — basis periods,
  capital allowances per year of assessment, trading-loss relief, each
  person's liability (income tax, USC, PRSI Class S), Form 11 preparation.
- **Payroll (in progress)** — employees, RPNs, pay runs, PAYE/USC/PRSI
  computation, and Enhanced Reporting Requirements benefits (EPIC 20). Payroll
  is computed and posted but **not yet submitted** to Revenue.
- **Farm, construction, inventory, projects, forecast** — farm accounts and
  farm tax (stock relief, profit averaging), construction RCT for
  subcontractors, FIFO/weighted-average inventory, project costing, and a
  forecast engine.
- **Year-end, review and evidence** — a year-end pack, a review queue for every
  flag, an append-only audit trail, a statute viewer where every rule links to
  the exact slice of source text it quotes, and versioned backups with
  SHA-256 manifests.

## System context

```mermaid
flowchart LR
    subgraph machine["The user's own machine (localhost only)"]
        browser["Browser<br/>(React UI)"]
        next["Next.js server<br/>src/app routes + server actions<br/>src/middleware.ts auth"]
        domain["src/domain<br/>accounting engine, VAT, CT, IT,<br/>payroll, rules — pure TypeScript"]
        sqlite[("SQLite book<br/>data/accounting.db<br/>(better-sqlite3, WAL)")]
        rulesdb[("Rules store<br/>rules/rules.db<br/>(read-only, ADR-0021)")]
        docs[("Document store<br/>storage/documents<br/>SHA-256 content-addressed")]
        backups[("Backups<br/>backups/vN + manifest.json")]
        cli["CLI<br/>npm run cli / cli:rules<br/>(same domain code)"]
    end

    browser -->|"localhost requests"| next
    next -->|"server actions / queries"| domain
    cli -->|"openBook, no auth"| domain
    domain -->|"Drizzle ORM"| sqlite
    domain -->|"ATTACH read-only + views"| rulesdb
    domain -->|"store/read documents"| docs
    domain -->|"createBackup / restore"| backups

    vies["EU VIES API<br/>(VAT number checks)"]
    anthropic["Anthropic API<br/>(optional document extraction)"]
    domain -.->|"checkVatNumberWithVies"| vies
    domain -.->|"optional provider only"| anthropic
```

There is no server component to deploy, no background worker, no queue, and no
scheduled job. The packaged installer (`Leabhar-Setup-x64.exe`, Windows-only
NSIS) bundles a portable Node runtime and a launcher (`scripts/launcher.cjs`)
that binds to `127.0.0.1` only.

## Table of contents

| # | Page | What it covers |
|---|------|----------------|
| 1 | [Home](Home) | This page: purpose, capabilities, reading order, maturity |
| 2 | [Project-Overview](Project-Overview) | What the system does: features, user journeys, business rules, scope |
| 3 | [Architecture-Overview](Architecture-Overview) | Layers, module boundaries, data/control flow, trade-offs, weaknesses |
| 4 | [Repository-Structure](Repository-Structure) | Annotated directory tree, entry points, where to make a change |
| 5 | [Technology-Stack](Technology-Stack) | Verified dependencies, what each does, external services |
| 6 | [Local-Development-Setup](Local-Development-Setup) | Prerequisites, clone, install, migrate, seed, run, verify |
| 7 | [Configuration](Configuration) | Environment variables, config files, DB-stored settings, secrets |
| 8 | [Core-Modules](Core-Modules) | Module-by-module guide to the important code |
| 9 | [Workflows](Workflows) | End-to-end workflow guides traced through the real code |
| 10 | [API-Reference](API-Reference) | HTTP routes, server actions, CLI surface |
| 11 | [Data-Model](Data-Model) | Entities, tables, constraints, migrations, transactions, backup |
| 12 | [Security](Security) | Auth, sessions, permissions, uploads, headers, gaps |
| 13 | [Testing-Strategy](Testing-Strategy) | Vitest setup, fixtures, golden cases, e2e, known gaps |
| 14 | [Build-CI-Release](Build-CI-Release) | Build pipeline, workflows, releases, signing, dependabot |
| 15 | [Deployment-Operations](Deployment-Operations) | Install, run modes, backups, data locations, operations |
| 16 | [Troubleshooting-FAQ](Troubleshooting-FAQ) | Practical fixes grounded in real failure modes |
| 17 | [Contribution-Standards](Contribution-Standards) | Conventions, gate, PR rules, commit style |
| 18 | [ADRs](ADRs) | The 21 architectural decision records |
| 19 | [Known-Limitations-and-Debt](Known-Limitations-and-Debt) | Evidence-backed defects, gaps, roadmap |
| 20 | [AI-Agent-Guide](AI-Agent-Guide) | Guide for AI coding agents working on Leabhar |
| 21 | [Glossary](Glossary) | Domain terminology, acronyms, source-code index |

## Recommended reading order

- **Newcomer (never seen the repo):** Home → [Project-Overview](Project-Overview)
  → [Technology-Stack](Technology-Stack) →
  [Local-Development-Setup](Local-Development-Setup) →
  [Repository-Structure](Repository-Structure) → [Workflows](Workflows)
- **Experienced developer (picking up a task):** [Architecture-Overview](Architecture-Overview)
  → [Core-Modules](Core-Modules) → [Data-Model](Data-Model) →
  [Testing-Strategy](Testing-Strategy) → [Contribution-Standards](Contribution-Standards)
- **Operator / maintainer:** [Configuration](Configuration) →
  [Deployment-Operations](Deployment-Operations) → [Build-CI-Release](Build-CI-Release)
  → [Troubleshooting-FAQ](Troubleshooting-FAQ) →
  [Known-Limitations-and-Debt](Known-Limitations-and-Debt)
- **AI coding agent:** [AI-Agent-Guide](AI-Agent-Guide) first, then
  [Architecture-Overview](Architecture-Overview) and [Core-Modules](Core-Modules);
  respect the non-negotiables listed there.

## Quick start

From source (full detail in [Local-Development-Setup](Local-Development-Setup)):

```bash
git clone https://github.com/aiscimi-code/Leabhar.git
cd Leabhar
npm install
npm run db:migrate     # create the database (migrations also run on first app start)
npm run db:seed        # optional: load a demo company
npm run dev            # http://localhost:3000
```

On first run you are redirected to `/login` to create the first local user.
Alternatively, Windows users can download `Leabhar-Setup-x64.exe` from the
[releases page](https://github.com/aiscimi-code/Leabhar/releases).

## Current maturity and limitations

Leabhar is **pre-1.0 and under active development** (version 0.3.0). The
accounting core, VAT, corporation tax and income tax computation are in daily
use by the project itself; payroll is implemented but incomplete (no Revenue
submission). Known limitations, in brief:

- It **does not file anything** — no ROS or CRO submission (payroll
  submissions are tracked as #528).
- **No payroll or PAYE filing** — payroll figures are computed and posted, but
  the README's "What it does not do" still lists payroll as not done end-to-end.
- **FRS 102 / Section 1A financial statements and CRO filings** are listed as
  not built yet (README.md; the Schedule 3A layouts exist in
  `src/domain/reports/schedule3A.ts` but the notes and directors' report are
  not prepared — issue #214 per that file's docstring).
- **An accountant pack** of tax-ready documents is not built yet (README.md,
  #215).
- **One business per database, local-first** — not a multi-client practice
  system; a hosted version is explicitly deferred (AGENTS.md).
- The **test suite is currently red on `main`**: 26 of 3697 tests fail in 17
  of 238 files, all clustered in `src/domain/rules/` (catalogue re-extraction
  drift, a Schedule 6 parser gap, a rule-version overlap, environment-specific
  SQLite error text, and three tests exceeding the default 5 s timeout).
  `npm run typecheck` passes. See
  [Known-Limitations-and-Debt](Known-Limitations-and-Debt) for the full
  breakdown.
- The Windows installer is **unsigned** — the SmartScreen warning is expected
  (issue #8; `docs/TRUST.md`).

See [Known-Limitations-and-Debt](Known-Limitations-and-Debt) for the complete,
evidence-backed list.

## Maintenance note

This wiki is generated from the repository and verified against it at build
time (paths, commands, symbols, issue numbers). Treat the code as the source of
truth: `docs/DOMAIN_MODEL.md` is the design source of truth, and "when the code
and that document disagree, the code is wrong" (CONTRIBUTING.md). When you
change code, update the wiki page that covers it in the same pull request.
Items that could not be verified against the repo at wiki build time are marked
`Unknown — not verified at wiki build time` rather than guessed.

---

*Related: [Project-Overview](Project-Overview) · [Architecture-Overview](Architecture-Overview) · [Technology-Stack](Technology-Stack) · [Local-Development-Setup](Local-Development-Setup) · [Configuration](Configuration) · [Known-Limitations-and-Debt](Known-Limitations-and-Debt) · [AI-Agent-Guide](AI-Agent-Guide)*

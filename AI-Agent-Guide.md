[Home](Home) › AI Agent Guide

# AI Agent Guide

For future AI coding agents working on this repo. Read `AGENTS.md` first —
it is the authority. This page orients you; it links rather than duplicates.

## Essential architecture in five lines

1. **Local-first desktop app**: Next.js 16 + React 19 + TypeScript, one
   SQLite book per business (`better-sqlite3` + Drizzle ORM), no server.
2. **Pure domain layer** `src/domain/` — all arithmetic and invariants;
   zero imports of react/next/UI (verified).
3. **Thin app layer** `src/app/` — server actions (`'use server'` files,
   ~203 actions, the big one is `src/app/actions.ts` at 1697 lines) calling
   domain functions; actions return `ActionResult = { ok, message } |
   { ok: false, error }`.
4. **CLI** `npm run cli` (`src/cli/reconcile.ts`, 125 commands) and
   `npm run cli:rules` (`src/cli/irishRules.ts`, 13 commands) share the same
   domain code, no auth (documented trust model).
5. **Statutory KB** — catalogue → derive pipeline → read-only rules store
   (`rules/rules.db`, ADR-0021) attached to the book via TEMP views; every
   suggestion is `reviewRequired` until a human approves it.

## Authoritative files

| File | Role |
|---|---|
| `AGENTS.md` | Scope, the 8 non-negotiables, the local gate, conventions |
| `docs/DOMAIN_MODEL.md` | Design source of truth — "If the code and this document disagree, the code is wrong." |
| `docs/adr/0001–0021` | Architecture decisions (add new, never edit accepted) |
| `docs/RUNNING.md` | Setup, commands, operations |
| `docs/RULES_KB.md` | The statutory knowledge base design |
| `docs/TESTING.md` / `docs/REVIEWING.md` | Test conventions / pre-PR checklist |
| `package.json` | All scripts (`dev`, `build`, `typecheck`, `test`, `cli`, `cli:rules`, `rules:build`, `db:*`, `build:package`, `build:installer`) |

## The 8 non-negotiables (quoted from AGENTS.md)

> These are enforced by tests. Breaking one is a bug, not a trade-off.

1. **Money is integer minor units.** Never a float, never a bare number
   without a currency. Use `src/domain/money.ts`; `asMinor()` rejects
   non-integers.
2. **Posted journals are immutable.** No update path exists for a posted
   entry. Corrections are reversing entries via `reverseJournalEntry`.
3. **Every journal entry balances** in base currency, enforced at post time
   inside the transaction that writes it.
4. **Bank transactions are write-once evidence.** Classification lives in
   adjacent columns; the imported date, amount, description and reference
   are never edited.
5. **Documents are never modified.** Extraction reads. The SHA-256 recorded
   at ingest is re-checkable.
6. **Configuration is effective-dated, never overwritten.** Rates and
   treatments are superseded; historical entries resolve config as of their
   own date, and snapshot what they resolved.
7. **Nothing is silently repaired.** A detected problem becomes a review
   item.
8. **Provenance is mandatory.** Every derived value carries `source` and
   `provenanceStatus`. AI may propose; it may never overwrite
   `user_confirmed`.

## Setup

```bash
npm install && cp .env.example .env
npm run db:migrate        # optional: npm run db:seed
npm run dev               # localhost:3000
```

## Running tests

- Full gate: `npm run typecheck && npm test` (the test suite takes ~35 min).
- Targeted: `npx vitest run <file> -t '<test name>'`.
- Rules-area tests can exceed vitest's default 5000 ms `testTimeout`
  (`vitest.config.ts` sets none); use
  `npx vitest run <file> --testTimeout=60000` for the slow ones
  (`dependencies.test.ts`, parts of `rulesStoreMigration.test.ts`).
- Tests use `createTestDatabase()` (`src/db/testing.ts`): an in-memory DB
  with the real migrations and the rules store attached. Never hand-roll
  test DDL.
- `test_kb_setup.mts` (standalone tsx script, not in package.json) creates a
  test DB, ingests the statutory KB and prints the rule count — a manual
  KB-ingest smoke helper.
- Note: the gate is **currently red** on main (issue #753, 26 rules-area
  failures). If your change is outside `src/domain/rules/`, confirm your
  targeted tests pass and report the pre-existing red in the PR.

## Tracing a workflow

UI action → `src/app/actions.ts` (or `src/app/*-actions.ts`) →
`src/domain/<area>/` → `src/db/` (Drizzle schema in `src/db/schema/`).
Examples: `classifyTransactionAction` → `src/domain/banking/classify.ts`;
`postDocumentAction` → `src/domain/consolidation/postDocument.ts` →
`src/domain/invoicing/invoices.ts` → `src/domain/accounting/journal.ts`.
The CLI reaches the same domain functions via `src/agent/` wrappers.
Multi-step paths that post more than one thing run inside `atomically()`
(`src/domain/accounting/journal.ts:123`) and call
`assertAccountingPeriodOpen` before writing.

## Minimal-change guidance

- One concern per PR; every commit references an issue; `git commit -s`.
- Match the neighbouring code's conventions (docs/REVIEWING.md §6).
- Pages render what the domain returns; they never recompute a figure.
- Add an ADR for any decision a future contributor would re-litigate; never
  edit an accepted one.

## Reusable 9-step task workflow

1. **Understand** — restate the task and its acceptance criteria.
2. **Locate** — find the authoritative files (`AGENTS.md`,
   `docs/DOMAIN_MODEL.md`, `docs/adr/*`, then the code).
3. **Trace dependencies** — map what the change touches and what reads it.
4. **Identify invariants** — which of the 8 non-negotiables apply.
5. **Plan the smallest change** — one concern, minimal diff.
6. **Implement** — domain logic in `src/domain`, actions stay thin.
7. **Run checks** — `npm run typecheck` + targeted `npx vitest run <file>`;
   full `npm test` before the PR.
8. **Update docs** — `docs/DOMAIN_MODEL.md` / `docs/RULES_KB.md` /
   `docs/RUNNING.md` where behaviour changed; add an ADR if it was a
   decision.
9. **Report** — what changed, what's verified, what's left; note
   pre-existing failures (#753).

## Traps (things that are easy to get wrong)

- **Money is integer minor units** — never floats. `asMinor()` rejects
  non-integers; `parseAmount()` parses exact decimal strings.
- **Posted journals are immutable** — corrections are reversing entries
  (`reverseJournalEntry`), never edits.
- **Bank lines are write-once evidence** — classification lives in
  adjacent columns.
- **Rules are unapproved until reviewed** — derived rules start
  `ai_extracted`; only a human transition to `active` makes them
  authoritative. Never auto-post a suggestion.
- **LLMs never do arithmetic** — deterministic tests only; no LLM-computed
  figures anywhere in the accounting path.
- **A reverse-charge invoice total is the NET**, not the gross.
- **Cash receipts basis applies to sales only**; input VAT is reclaimed by
  the supplier's invoice date under both bases.
- **An extracted document is a draft, not evidence** — matching, linking and
  VAT suggestions read `review_status = 'confirmed'` documents only.
- **A locked or filed VAT return is never changed** — every VAT write path
  calls `assertVatPeriodWritable`.
- **A rule relationship that exists only in code is a bug** — declare it as
  a link (`src/domain/rules/ruleLinks.ts`, `supersessions.ts`).
- **`test_kb_setup.mts` prepares the rules KB for tests** — the store is
  built once per run by `vitest.globalSetup.ts` into a temp dir
  (`LEABHAR_RULES_DB`).

> The MCP server that exposes this app lives in a separate repository and
> is out of scope here.

## Related

- [Contribution Standards](Contribution-Standards)
- [Rules Knowledge Base](Rules-Knowledge-Base)
- [Known Limitations & Debt](Known-Limitations-and-Debt)
- [Glossary](Glossary)
- [Home](Home)

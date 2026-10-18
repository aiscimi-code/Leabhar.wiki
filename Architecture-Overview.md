[Home](Home) > [Architecture-Overview](Architecture-Overview)

# Architecture Overview

How Leabhar fits together: layers, module boundaries, data and control flow,
error handling, trade-offs, and known weaknesses. Grounded in the source under
`src/`, the ADRs in `docs/adr/`, and `AGENTS.md`.

## Architectural style

A **local-first, single-process desktop application**: one Next.js server
running on the user's machine, one SQLite file per business ("book"), no
external server, no workers, no queues, no scheduled jobs. The same domain
code also runs in a CLI process. ADR-0001 (local-first single book) and
ADR-0002 (pure domain layer) are the two decisions everything else hangs off.

## Layers and dependency direction

```mermaid
flowchart TB
    subgraph ui["Presentation — src/app, src/components, src/browser"]
        pages["~73 page.tsx routes<br/>(App Router)"]
        actions["21 'use server' files<br/>~203 server actions"]
        api["16 route.ts handlers<br/>(all GET-only)"]
        comps["React components<br/>src/components"]
        browser["src/browser — portal/demo client app<br/>(own books engine, zustand, IndexedDB vault)"]
    end

    subgraph lib["Query / glue — src/lib"]
        queries["queries.ts (1180 lines)<br/>composes domain reads + direct db selects"]
        session["session.ts / apiAuth.ts<br/>requireActor / requireApiActor"]
        fmt["csv.ts, exports.ts, *Pdf.ts,<br/>format.ts, paths.ts, ocrAssets.ts"]
    end

    subgraph agent["CLI surface — src/cli, src/agent"]
        cli["src/cli/reconcile.ts (125 commands)<br/>src/cli/irishRules.ts (13 commands)"]
        agentmods["src/agent/* — CLI wrappers<br/>zod input schemas (schema.ts)"]
    end

    subgraph domain["Business logic — src/domain (pure: zero react/next imports)"]
        accounting["accounting · banking · invoicing · vat"]
        tax["corporationTax · incomeTax · payroll · farmTax · construction"]
        docs["documents · extraction · matching · consolidation · review"]
        rules["rules (coding engine + statutory KB)"]
        reports["reports · forecast · inventory · assets · …"]
    end

    subgraph data["Persistence — src/db"]
        schema["schema/*.ts — 125 sqliteTable defs<br/>+ 5 visible_* views over the rules store"]
        drizzle["drizzle/ — 62 SQL migrations + meta"]
        index["index.ts — getDb()/openBook(),<br/>migrations + rules-store attach"]
    end

    pages --> actions
    actions --> lib
    actions --> domain
    api --> lib
    api --> domain
    pages --> lib
    comps --> actions
    browser --> actions
    cli --> agentmods
    agentmods --> domain
    lib --> domain
    lib --> data
    domain --> data
    domain -.->|"one exception: rulesStore.ts imports openSqlite"| data
```

Dependency direction is strictly downward: **UI → lib/agent → domain → db**.
`src/domain` has zero imports of `react`, `next/*`, `@/components` or `@/app`
(verified by `rg`). Its only upward dependencies are type-only `AppDatabase`
from `@/db`, the schema tables, and three leaf lib modules (`@/lib/ids`,
`@/lib/hash`, `@/lib/paths`). One deliberate exception by value:
`src/domain/rules/rulesStore.ts:28` imports `openSqlite` from `@/db` to build
the rules store.

## Module boundaries

| Layer | Owns | Must not |
|---|---|---|
| `src/domain` | All business rules: posting, VAT, tax, documents, matching, rules. Pure functions over a db handle. | Import React/Next/UI. (One documented exception: rules store build.) |
| `src/lib` | UI read models (`queries.ts`), session/permission glue, CSV/XLSX/PDF export helpers, path resolution. | Contain business rules. (Note: `exports.ts` imports `NextResponse` and `session.ts` imports `next/headers` — lib is **not** framework-free despite `csv.ts`'s docstring; only `csv.ts` is actually Next-free.) |
| `src/app` | Routes, server actions, API handlers. Actions are thin wrappers over domain functions returning `ActionResult`. | Contain business rules. (Layering is only half-held: 53 non-test files under `src/app` import `getDb`/schema from `@/db` directly, so many pages bypass `src/lib/queries` — domain logic is still respected, but "lib is the only DB reader for the UI" does not hold.) |
| `src/agent` + `src/cli` | Terminal surface: argument parsing, zod input validation, thin wrappers. Opens the DB directly with **no auth** (documented trust model). | Reimplement domain logic. |
| `src/browser` | A separate client-side app (portal + demo) with its own books engine (`src/browser/books/*`, no `@/db` import), zustand session, IndexedDB vault. Consumed by `src/app/portal/*`. | Touch the on-disk book. |
| `src/db` | Schema, migrations, connection bootstrap, test harness, portal in-memory DB. | Contain business rules. |

## Data flow and control flow

**Web request path:** browser → `src/middleware.ts` (Edge: cookie-presence
check, redirect to `/login`; host-aware public-site routing) → root layout
re-verifies the session against the DB via `currentUser()` → page or server
action → `requireActor(permission)` → domain function → `db.transaction(...)`
→ response revalidated. Mutating actions all return
`ActionResult = { ok: true, message, warnings? } | { ok: false, error }`.

**CLI path:** `npm run cli` → `src/cli/reconcile.ts` → `src/agent/*` wrappers
(zod-validated inputs) → the same domain functions → `openBook()` (migrations +
rules-store attach). The CLI and the web app share domain code but not the DB
bootstrap or auth.

**Bootstrap (both paths):** `getDb()` (web, process-wide cache) or
`openBook()` (CLI/seed) → open SQLite with pragmas (`journal_mode=WAL`,
`foreign_keys=ON`, `synchronous=FULL`, `busy_timeout=5000`) → run migrations
(62 SQL files, idempotent via `__drizzle_migrations`) → `ATTACH` the read-only
rules store (`rules/rules.db`, ADR-0021) and create `visible_*` temp views over
it → migrate legacy book rule rows onto the store → check for store updates.
A missing or stale rules store **stops the open** (`RulesStoreOpenError`) —
there is no fallback.

**Two parallel rules systems** coexist (a known structural feature, not a
bug):

1. The generic JSON **coding-rules engine** (`src/domain/rules/engine.ts`):
   deterministic conditions/actions over bank transactions, feeding
   auto-classification.
2. The **statutory knowledge base** (`src/domain/rules/irishRules.ts` +
   `src/domain/rules/knowledgeBase.ts`): ingests curated catalogue entries,
   mechanically derives tax rules, versions them (supersede, never edit
   history), and serves them through the read-only install-level store.
   `consumers.ts` bridges rule keys to UI consumers; `vatSuggestion.ts` is the
   main consumer for bank classification.

## Synchronous vs asynchronous

**Everything is synchronous request/response.** There are no background
workers, no job queues, no cron, no `setInterval` polling loops. Verified by
searching `src/` and `scripts/`: the only `setTimeout`/`setInterval` hits are a
debounce timer in `src/components/SettleForm.tsx` and an injectable delay used
by the watch-folder scan (`src/domain/documents/watch.ts`), which is on-demand
("nothing here runs unless the user asks"). The only long-lived process besides
the server is the packaged launcher (`scripts/launcher.cjs`), which polls
localhost `/api/health` until the server responds, then opens the browser.

Async exists only at the edges: server actions are async functions, VIES and
Anthropic calls are `fetch` awaits, and vitest runs tests in forked processes.

## Error propagation and recovery

- **Server actions:** every mutating action wraps its body in try/catch and
  returns `ActionResult`; a `fail()` helper converts thrown errors to
  `{ ok: false, error: message }` — **no stack traces reach the client**.
  Client components render `result.error` inline (e.g. `LoginForm`).
- **Domain layer:** typed error classes (`AccountingError` subclasses:
  `UnbalancedJournalError`, `ImmutableEntryError`, `PeriodLockedError`,
  `NoPeriodError`, `InvalidLineError`, `MissingAccountError`; `MoneyError`;
  plus per-module errors). Refusals are exceptions; multi-step workflows use
  `atomically(db, steps)` / `db.transaction(...)` so a later refusal rolls back
  the earlier post (issue #231). ~40+ transaction call sites.
- **Computations return findings, not exceptions:** `validateVatPeriod()`
  returns a `findings` array (blocking/warning/info) that is synced to the
  review queue; `reconcileBankAccount()` is a read-only diff; anomalies are
  surfaced as `review_items` rows. Nothing is silently repaired — a detected
  problem becomes a review item (non-negotiable 7 in AGENTS.md).
- **API routes:** plain small Responses — 401/403/404 with short messages,
  never stack traces (`docs/API.md` rule 5). There is no `error.tsx` or
  `global-error.tsx` anywhere in `src/app` — route-level error boundaries are
  not used.
- **Server-side error logging is essentially absent:** the only `console.error`
  in `src` is in the seed script. Failures surface through the ActionResult or
  the review queue, not a log pipeline.

## Trust boundaries

- **Browser ↔ server:** session cookie (`leabhar-session`, httpOnly,
  sameSite=lax, 30 days; no `secure` flag — localhost-only by design),
  Edge middleware cookie-presence check + layout DB re-verification, then
  per-action `requireActor(permission)` against the role matrix
  (`src/domain/auth/permissions.ts`, 8 roles × coarse actions).
- **CLI ↔ book:** no auth. The CLI opens the SQLite file directly — same trust
  model as `db:migrate`/`db:seed`. Anyone who can run the CLI can read/write
  the book.
- **Book ↔ rules store:** the store is read-only (chmod 0o444 + SQLite
  `ATTACH` + temp triggers that refuse writes); every reader queries the
  `visible_*` views, never `rules.*`.
- **Book ↔ filesystem:** documents content-addressed under
  `DOCUMENT_STORAGE_PATH`; the file-serving route resolves and rejects any path
  outside the storage root (path-traversal check).
- **Book ↔ network:** only VIES (VAT checks) and the optional Anthropic
  provider. The packaged launcher binds `127.0.0.1` only.

## Important design trade-offs

- **Local-first SQLite vs a server database.** One file per business, WAL +
  `synchronous=FULL` for crash durability, foreign keys on. Cost: no hosted
  multi-user; benefit: the books are the user's file, back-up-able, diff-able,
  and never behind a service.
- **Rules as a registry, not RAG.** Statutory rules are deterministic,
  effective-dated, versioned rows with structural citations back to source
  text — not a vector store. Retrieval is exact (`lookupTaxRule` as-of date,
  store origin only, superseded excluded). Cost: coverage is bounded by what
  the catalogue holds (tracked by `docs/rules/coverage-matrix.json`); benefit:
  every figure is explainable and re-checkable.
- **The LLM is never in the arithmetic path.** Extraction may be AI-assisted
  (optional Anthropic provider), but arithmetic is re-checked in code
  (`checkDocumentValues`, posted-gross re-check within 1 cent/line), and the
  local deterministic provider is always the fallback. AGENTS.md: "Financial
  logic needs a deterministic test. Never rely on an LLM for arithmetic."
- **Integer minor units + rational FX** (ADR-0003) over floats: exact money,
  reproducible conversions.
- **Immutability over editability** (ADR-0004): posted journals and documents
  are never modified; corrections are reversals, retirement is two-step
  (ADR-0010).
- **Supersede, never overwrite** (ADR-0005) for all configuration.

## Known architectural weaknesses and technical debt

- **The `src/app` → `src/lib` boundary is leaky.** 53 non-test files under
  `src/app` import `getDb`/schema directly, bypassing `src/lib/queries.ts`. Domain
  rules are still respected, but the "lib is the only DB reader for the UI"
  claim in the docs does not hold.
- **`src/lib` is not framework-free** despite `csv.ts`'s docstring: `exports.ts`
  imports `NextResponse`, `session.ts` imports `next/headers`.
- **The rules-store migration area is under active change** (ADR-0021): the
  statutory KB moved out of the book into an install-level read-only store;
  `moveBookOntoRulesStore` migrates legacy books and a missing/stale store
  stops the open with no fallback. Related tests are among the currently
  failing set (below).
- **The test suite is red on `main`**: 26 of 3697 tests fail (17 of 238
  files), all in `src/domain/rules/` — catalogue re-extraction drift (11),
  Schedule 6 never ported to the catalogue + a blank-line parser rule (1 test,
  12 errors), a rule-version overlap from S.I. 156/2012 (4), an
  environment-specific SQLite error-message regex (1), a `copyFileSync`
  read-only-mode issue (1), three tests exceeding vitest's default 5 s timeout,
  a categoriser that never had the `rct`/wear-and-tear rules its tests expect
  (2), a stale S.I. 156 parser premise (1), and an amends-section case
  mismatch (1). `npm run typecheck` passes. Full breakdown:
  [Known-Limitations-and-Debt](Known-Limitations-and-Debt).
- **No CI gate on pull requests** (by decision, AGENTS.md): the only automated
  checks are the tag-triggered installer build and a weekly deferred-issues
  script, so a red suite can merge.
- **Two parallel "books" code paths**: `src/agent/*` (CLI, `openBook`, no
  auth) and `src/lib`+`src/app` (web, `getDb`, session auth). They share domain
  code but not bootstrap or auth — a figure cannot disagree, but the surfaces
  can drift in behaviour.
- **`settings` table appears vestigial**: defined in
  `src/db/schema/config.ts:279` ("Application settings that are not company
  facts") and present in migration 0000, but no non-test code was found reading
  or writing it at wiki build time. Treat as reserved/unused unless you find a
  consumer.

---

*Related: [Home](Home) · [Project-Overview](Project-Overview) · [Repository-Structure](Repository-Structure) · [Data-Model](Data-Model) · [Core-Modules](Core-Modules) · [ADRs](ADRs) · [Known-Limitations-and-Debt](Known-Limitations-and-Debt)*

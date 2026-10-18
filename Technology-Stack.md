[Home](Home) > [Technology-Stack](Technology-Stack)

# Technology Stack and Dependencies

Verified against `package.json` (version 0.3.0, `engines.node >= 22`,
`.nvmrc` pins 22). "Class" = runtime (production dependency), dev (build/test
tooling), or optional (only active when configured).

## Runtime stack

| Layer | Technology | Version | What it does here |
|---|---|---|---|
| Framework | **Next.js** | `^16.3.8` | App Router, server actions, API routes, middleware, standalone output (`output: 'standalone'` in `next.config.ts`) |
| UI | **React** / **react-dom** | `^19.1.0` | The whole interface: ~73 page routes, `src/components`, `src/browser` client app |
| Language | **TypeScript** | `^7.0.2` (devDep) | Strict mode (`tsconfig.json`); `npm run typecheck` = `tsc --noEmit` |
| Database | **better-sqlite3** | `^13.0.3` | Synchronous native SQLite driver; WAL + `synchronous=FULL` + FK on (`src/db/index.ts`). Native module — see setup notes |
| ORM | **drizzle-orm** | `^0.45.4` | Typed schema (`src/db/schema/*.ts`, 125 tables), query builder, migrations (`drizzle/`), transactions |
| Migrations | **drizzle-kit** | `^0.31.11` (devDep) | `npm run db:generate` emits SQL migrations |
| Validation | **zod** | `^4.6.6` | CLI input schemas (`src/agent/schema.ts`) and Anthropic structured output (`zodOutputFormat`). **Not** used in web server actions (those use domain parsers) |
| Styling | **Tailwind CSS** | `^4.1.11` + `@tailwindcss/postcss` (devDeps) | Utility classes throughout components; `postcss.config.mjs` |
| Bank parsing | **papaparse** | `^5.5.3` | CSV statement parsing (`src/domain/banking/statementParser.ts`, `src/domain/forecast/budget.ts`) |
| Bank parsing | **exceljs** | `^4.4.0` | XLSX statement parsing (`src/domain/banking/import.ts`) and XLSX exports (`src/lib/exports.ts`, year-end export route) |
| PDF read | **pdfjs-dist** | `^6.4.299` | Extracts the text layer of uploaded PDFs for the local extraction provider (lazy legacy build, **no OCR**; `src/domain/extraction/pdfText.ts`) |
| PDF write | **pdf-lib** | `^1.17.1` | Generates invoice, statement, reminder and purchase-order PDFs (`src/lib/invoicePdf.ts`, `statementsPdf.ts`, `receivablesPdf.ts`, `purchaseOrderPdf.ts`) |
| OCR | **tesseract.js** + `@tesseract.js-data/eng` | `^7.0.0` / `^1.0.0` | Browser-side OCR for photos; worker/wasm/language data served via `/api/ocr/[asset]` from an allow-list (`src/lib/ocrAssets.ts`) |
| AI extraction (optional) | **@anthropic-ai/sdk** | `^0.133.0` | Optional document-extraction provider (`src/domain/extraction/anthropicProvider.ts`); only active when the company's engine is `anthropic` AND `ANTHROPIC_API_KEY` is set |
| State (portal) | **zustand** | `^5.0.0` | Session store for the `src/browser` portal/demo app |
| Hashing | **@noble/hashes** | `^2.4.0` | SHA-256 for content addressing, fingerprints, session-token hashing |
| CLI runner | **tsx** | `^4.23.15` (devDep) | Runs the TypeScript CLIs and seed directly (`npm run cli`, `db:migrate`, `db:seed`) |

## Test stack

| Tool | Version | Role |
|---|---|---|
| **vitest** | `^5.0.3` | Unit/integration tests; `pool: 'forks'`, include `src/**/*.test.ts` + `tests/**/*.test.ts`, globalSetup builds the rules store once (`vitest.globalSetup.ts`) |
| **fast-check** | `^4.10.2` | Property tests (`money.property.test.ts`, `journal.property.test.ts`) |
| **@playwright/test** | `^1.64.0` | E2E: one chromium smoke spec; webServer starts `next dev` on port 3100 with `data/e2e` paths |
| **@types/*** | — | `node`, `react`, `react-dom`, `better-sqlite3`, `papaparse` typings |

## Dependency relationship diagram

```mermaid
flowchart TB
    subgraph app["Leabhar application"]
        next["Next.js 16 + React 19"]
        domain["src/domain (pure TS)"]
        lib["src/lib"]
        cli["src/cli + src/agent (tsx)"]
    end

    next --> lib
    next --> domain
    cli --> domain
    lib --> domain
    domain --> drizzle["drizzle-orm"]
    drizzle --> bsqlite["better-sqlite3 (native)"]
    domain --> papa["papaparse"]
    domain --> xlsx["exceljs"]
    domain --> pdfjs["pdfjs-dist (read)"]
    domain --> anthropic["@anthropic-ai/sdk (optional)"]
    domain --> noble["@noble/hashes"]
    domain --> zod["zod (CLI + structured output)"]
    lib --> pdflib["pdf-lib (write)"]
    lib --> xlsx
    browser["src/browser (portal)"] --> zustand["zustand"]
    next --> browser
    tesseract["tesseract.js (browser OCR)"] --> next

    vitest["vitest"] -.tests.-> domain
    vitest -.tests.-> lib
    playwright["@playwright/test"] -.e2e.-> next
    drizzlekit["drizzle-kit"] -.generates.-> drizzle

    vies["EU VIES REST API"] -.live check.-> domain
    anthropicapi["Anthropic API"] -.optional.-> anthropic
```

## External services

Exactly two outbound HTTP dependencies exist in application code (verified by
`rg` over `src/domain`, `src/lib`, `src/app`):

| Service | Where | When | Caching |
|---|---|---|---|
| **EU VIES** — `https://ec.europa.eu/taxation_customs/vies/rest-api/check-vat-number` | `src/domain/parties/status.ts:90` (`VIES_CHECK_URL`), called by `checkVatNumberWithVies` | On demand, when a user checks a party's VAT number (UI action `checkViesAction`, CLI `check-vies`) | **None.** The answer (status, name, address, requestIdentifier, checkedAt) is stored on the party plus an audit event; `unavailable` is stored, never treated as valid. Tests inject `fetchImpl` to mock responses |
| **Anthropic API** | `src/domain/extraction/anthropicProvider.ts` | Only when the company's `extraction_engine` is `anthropic` AND `ANTHROPIC_API_KEY` is set; model `ANTHROPIC_EXTRACTION_MODEL` (default `claude-sonnet-5`); uses `zodOutputFormat` for structured output | None; the local deterministic provider is always the fallback, so the app never depends on an LLM |

No email/SMTP integration, no update checker, no telemetry, no webhooks. The
packaged launcher polls only localhost `/api/health`.

## Version constraints and operational notes

- **Node `>=22`** (`engines`), `.nvmrc` pins `22`. The packaged installer
  bundles portable Node v22.11.0 as `node.exe`.
- **better-sqlite3 is a native module**: after switching Node versions or
  installing on a new platform, rebuild with `npm rebuild better-sqlite3`
  (CONTRIBUTING.md). In `next.config.ts` it is listed under
  `serverExternalPackages` so the standalone build does not bundle it.
- **`overrides`** in package.json pin `esbuild ^0.25.0` and `uuid ^11.0.0`.
- **Dependabot** (`.github/dependabot.yml`): weekly npm + github-actions
  updates, max 5 open PRs.
- **Supply-chain checks in the release build** (`.github/workflows/build.yml`):
  `npm audit --audit-level=high`, CycloneDX SBOM (`sbom.json`), and a
  VirusTotal scan step (continue-on-error, only with `VT_API_KEY`).
- The installer is **unsigned** (no code signing) — SmartScreen warnings are
  expected (issue #8; `docs/TRUST.md`).

---

*Related: [Home](Home) · [Configuration](Configuration) · [Local-Development-Setup](Local-Development-Setup) · [Build-CI-Release](Build-CI-Release) · [Architecture-Overview](Architecture-Overview)*

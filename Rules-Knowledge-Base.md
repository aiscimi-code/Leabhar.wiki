[Home](Home) › Rules Knowledge Base

# Rules Knowledge Base

The statutory knowledge base (KB) is a **deterministic registry, not a RAG
system**. Statute text is ingested from hashed official sources, parsed into
provisions, and derived into versioned rules with verbatim citations. Lookup
is deterministic; every suggestion waits for human confirmation. The design is
documented in `docs/RULES_KB.md` and decided in ADR-0020 (registry) and
ADR-0021 (install-level store).

> The MCP server that exposes this KB lives in a separate repository and is
> out of scope for this wiki.

## Source documents

Two layers of statute text exist in the repo:

- `catalogue/` — the **authoritative input** to the KB. 32 source directories
  (`vatca-2010`, `vatca-2010-revised`, `si-639-2010`, `si-156-2012`,
  `finance-act-2024`, `tdm-38-01-03b`, `rct`, `vat3-rtd`, `ebriefs`,
  `eu-282-2011`, …). Each holds the official file (HTML/PDF) byte-for-byte
  beside a curated JSON entry (`catalogueEntries.ts` lists all 121 entries)
  recording the source's `sha256`, `sourceUrl`, `sourceType` and the parsed
  `provisions` and `rules`.
- `docs/statutes/` — 48 working directories of statute copies (VATCA 2010
  as-enacted and revised, TCA 1997 as-enacted extracts, Finance Acts,
  S.I.s, TDM chapters, FRS 102 pointer), each with a `README.md`, plus
  `docs/statutes/scripts/extract_payroll_sources.py` /
  `extract_vat_sources.py` and an
  audit register (`SOURCE-REGISTER.md`, `CURRENT-REGISTER.md`,
  `audit-report.json`). These are reference material for humans; the
  deterministic pipeline reads the catalogue, not these copies
  (`deriveStatutoryKnowledgeBase`, `src/domain/rules/knowledgeBase.ts:115`).
  Issue #556 tracks porting every `docs/statutes` source into the catalogue.

`catalogue/released-versions.json` pins every released rule version
(`key@version` → sha256, currently 426 entries). `npm run rules:build`
(`scripts/rules-build.ts`) fails if a released version is missing or changed.

## Ingestion pipeline

```
npm run cli:rules -- <command>     (src/cli/irishRules.ts, 13 commands)
```

Commands: `list-provisions`, `show-provision`, `list-rules`, `review`,
`sync-tax-rates`, `lookup`, `dependencies`, `versions`, `impact`, `depends`,
`verify-sources`, `generate-tests`, `test`, `audit`.

```mermaid
flowchart LR
  A[Official sources<br/>catalogue/ + docs/statutes/] --> B[Extract<br/>scripts/catalogue/extract.ts<br/>npm run catalogue:extract]
  B --> C[Curated JSON entries<br/>catalogue/&lt;source&gt;/&lt;file&gt;.json<br/>sha256 + provisions + rules]
  C --> D[deriveStatutoryKnowledgeBase<br/>src/domain/rules/knowledgeBase.ts<br/>~22 derive steps]
  D --> E[Parsers per statute family<br/>src/domain/rules/*Parser.ts]
  E --> F[Rules store<br/>rules/rules.db<br/>read-only, ADR-0021]
  F --> G[Deterministic lookup<br/>transactionLookup.ts<br/>vatSuggestion.ts]
  G --> H[Findings / suggestions<br/>reviewRequired = true]
  H --> I[Human review screen<br/>approve / reject / retire]
```

The derive pipeline (`DERIVES` in `knowledgeBase.ts`) runs ~22 steps:
`deriveTaxRules`, `deriveVatcaRules`, `deriveVatcaScheduleRules` (Schedules 2
and 3), `deriveRctRules`, `deriveVatcaRevisedRules`,
`deriveCapitalAllowancesRules`, `deriveSi639Rules`, `deriveSi156Rules`,
`deriveSi692025Rules`, `deriveFinanceAct2024VatThresholds`,
`deriveTdm3801_03bCapacityExclusionRule`, `deriveSi156CapacityExclusionRule`,
`deriveCompaniesAct2014Rules`, `deriveVatScopeRules`,
`deriveCorporationTaxRules`, `deriveIncomeTaxRules`, `deriveVat3RtdRules`,
`deriveEbriefRules`, `deriveEu282Rules`, `derivePayrollRules`,
`deriveSizeCriteriaRules`, and curated car-emissions families. Every step is
idempotent by content; **nothing is auto-approved**.

## Parsers

One parser per statute family, all in `src/domain/rules/`:

| Parser | Family |
|---|---|
| `vatcaParser.ts` | VATCA 2010 as-enacted sections |
| `vatcaRevisedSectionParser.ts` | LRC-revised VATCA sections |
| `vatcaScheduleParser.ts` | VATCA Schedules 1–3 (paragraph lists) |
| `statuteParser.ts` | generic Finance Act / statute sections |
| `tca1997SectionParser.ts` | TCA 1997 (one section per file, as-enacted) |
| `tcaNfgParser.ts` | TCA Notes for Guidance |
| `financeAct2011RctSectionParser.ts` | Finance Act 2011 RCT insertions |
| `si639Parser.ts` | S.I. 639/2010 (VAT Regulations) |
| `si156Parser.ts` | S.I. 156/2012 (mandatory e-filing) |
| `si692025Parser.ts` | S.I. 69/2025 (cash accounting thresholds) |
| `tdm3801_03bParser.ts` | Revenue TDM 38-01-03b |
| `vat3RtdParser.ts` | VAT Return of Trading Details TDM |
| `companiesAct2014SectionParser.ts` | Companies Act 2014 |

## The rules store

Runtime rules live in an **install-level SQLite store** `rules/rules.db`
(ADR-0021), not in the book. `npm run rules:build` builds it from the
catalogue via `buildRulesStore()` (`src/domain/rules/rulesStore.ts`), writes
it read-only (chmod 0o444) with a signature and catalogue digest, and runs
`checkReleasedVersions()`. At open, `getDb()`/`openBook()` attach the store
as SQLite schema `rules` and create TEMP VIEWs
(`visible_irish_tax_rules`, `visible_irish_knowledge_sources`,
`visible_irish_act_provisions`, `visible_irish_tax_rule_tests`,
`visible_irish_rule_links` — declared in `src/db/schema/irishRules.ts:579`).
Every reader queries the views, never `rules.*`; TEMP triggers refuse writes.
The views union the book's frozen versions (`irish_rule_versions_retained`)
so a posted line that applied old wording can still be explained. A missing
or stale store stops the open (`RulesStoreOpenError`). The read-only
contract is tested by `src/domain/rules/visibleRules.test.ts`.

## Rule lifecycle

Review statuses (`IRISH_RULE_REVIEW_STATUSES`,
`src/db/schema/irishRules.ts:205`):

```
draft → ai_extracted → human_review → approved → active → superseded
                                                  └→ rejected
```

Derived rules start `ai_extracted` and are **never auto-approved**.
`setRuleReviewStatus` (`src/domain/rules/review.ts:23`) appends the decision
to the append-only `irish_rule_decisions` table (ADR-0020 §6); only
`active` lifts `humanReviewRequired` for lookup, and `rejected`/`superseded`
withdraws the rule so it can never resurface. The resolver
(`ruleReviewResolver`, `src/domain/rules/effectiveReview.ts:150`) ranks a
book decision above a catalogue review above the derived status.

Suggestions are always `reviewRequired: true`
(`src/domain/rules/vatSuggestion.ts:533,551,579,754`): the KB proposes, a
human confirms on the review screen. Nothing auto-posts.

## Citations and the statute viewer

Every rule cites its provision structurally:
`irish_tax_rules.provisionId` → `irish_act_provisions` (sectionNumber,
heading, verbatim `provisionText`, `sourceStart`/`sourceEnd` offsets) →
`irish_knowledge_sources` (citation, `sourceUrl`, `sourceType`, `sha256`,
`localPath`). Lookup results carry `citation` + `sourceUrl` +
`sourceSha256` so a caller can re-check quoted text (`irishRules.ts:432`).
`provisionCitation()` (`src/domain/rules/citation.ts`) formats
`2010 Act 31 s.46` / `Sch. para n`; `GET /api/rules/[id]/citation` backs the
UI. The statute viewer (`src/app/statutes/provision/[id]/page.tsx`) shows
the stored excerpt beside the file slice at the stored offsets, with the
recorded hash for re-check. `verify-sources` (`sourceDrift.ts`) re-fetches
official files and reports drift.

## Coverage matrix

`docs/rules/coverage-matrix.json` (issue #204) has one row per provision,
VAT treatment and common transaction type — 411 rows, each with exactly one
status: `rule` (278, with ruleKeys), `not_applicable` (131, with reason) or
`deferred` (2, with reason + issue). `src/domain/rules/coverage.test.ts`
validates the matrix against the rules the KB actually derives. A weekly
workflow (`deferred-issues.yml` → `scripts/check-deferred-issues.mjs`)
fails when a row defers to a closed issue (issue #289).

## Ranking

`src/domain/rules/sourceHierarchy.ts` ranks source types: `legislation` (1)
above `revenue_guidance` (2) and below that `leabhar_implementation_rule`.
Revenue guidance never outranks the Act.

## Limitations

- **TCA 1997 only partly ingested**: s.530 (RCT definitions), s.530A/530E/
  530G/530H/530I and s.284 are ingested from as-enacted extracts
  (`knowledgeBase.ts:108-110`); the rest of the Act is not.
- **VATCA s.46 (rates) deliberately uncurated**
  (`src/domain/rules/vatcaCuration.ts:24`): the enacted text states
  historical rates; current rates come from dated TDM/Finance Act sources.
- **~440 cross-references unresolved** (ADR-0020): free-text
  `crossReferences` that resolve to no ingested rule are reported, not
  assumed.
- FRS 102 statements (Section 1A form) and CRO filings are not built
  (issue #214); the accountant pack is not built (issue #215).
- Statute staleness is tracked by issue #216 (keep sources current).

## Related

- [Build, CI & Release](Build-CI-Release)
- [Known Limitations & Debt](Known-Limitations-and-Debt)
- [AI Agent Guide](AI-Agent-Guide)
- [Glossary](Glossary)
- [Home](Home)

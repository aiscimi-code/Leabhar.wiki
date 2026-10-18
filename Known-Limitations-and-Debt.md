[Home](Home) › Known Limitations & Debt

# Known Limitations & Debt

Everything below is backed by the repo at `main` @ 185e8ad or by an open
issue. Priority order: severity × impact × confidence, then effort.

## 1. The test gate is red on main — issue #753 (OPEN)

- **Evidence:** `npm test` (vitest run) at HEAD: 26 failed / 3671 passed of
  3697 tests, 17 of 238 files, ~35 min wall. All 26 failures are in
  `src/domain/rules/`. Issue #753 "Test gate red on main: 26 rules-area
  failures (timeouts, rule-graph overlap, stale parser expectations)" is
  open (filed during this wiki build).
- **Clusters:**
  1. **Stale parser expectations after statute re-extraction** — commit
     1466e20 re-extracted VATCA schedules 1–3 without updating 7 test files
     (11 tests: lrcAnnotations, scheduleOneRules, lineRateCheck,
     vatcaScheduleParser, vatcaScheduleIngestion, vatcaParser).
  2. **Schedule 6 never ported to the catalogue** — only schedules 1–3 have
     catalogue JSON; the Markdown's blank-line-less paragraph list strands
     paragraphs 2–13 (`vatcaScheduleParser.ts:141`), so `coverage.test.ts`
     reports 12 "not a row any source or scope list defines" errors.
  3. **Rule-graph overlap** — commit 5f009f2 derived
     `vat.mandatory_electronic_filing_capacity_exclusion` v2 (S.I. 156/2012
     reg.5, from 2012-06-01) without closing v1 (TDM 38-01-03b, from
     2026-05-01, open-ended): `ruleGraph.test.ts` (2) and `ruleImpact.test.ts`
     (1) fail; `vatSuggestion.test.ts` fails on a hardcoded 426 vs actual 427.
     The released-versions build check gates only missing/changed, not added.
  4. **Read-only error-message regex** — `visibleRules.test.ts:50` expects
     `/read-only/` but this SQLite build throws "attempt to write a readonly
     database"; the 0o444 store file is refused at the VFS level before the
     TEMP TRIGGER fires.
  5. **copyFileSync preserves 0o444** — `rulesStoreMigration.test.ts:250`
     INSERTs into a copied read-only store (1 persistent failure).
  6. **Timeouts at the 5 s default** — `dependencies.test.ts:121` (~5.1 s) and
     two `rulesStoreMigration` tests exceed vitest's default `testTimeout`;
     `vitest.config.ts` sets none. They pass at `--testTimeout=60000`.
  7. **categoriseProvision never had rct/wear-and-tear rules** —
     `statuteParser.ts:295-315` has no `rct` keyword rule though tests
     expect one (commit f256f52 added the type, not the rule).
  8. **Stale si156Parser premise** — expects regs 1, 2, 4; commit 5f009f2
     re-extracted the entry to hold regs 1–9 plus both Schedules.
  9. **amendsSection case mismatch** — parser yields `Section 531AN`,
     catalogue stores `section 531AN`.
- **Benefit:** the documented gate (`npm run typecheck && npm test`) becomes
  trustworthy again; contributors stop normalising red.
- **Risk:** low — fixes are test updates, one parser blank-line rule, one
  `effectiveTo` close, one regex, one chmod, one timeout setting.
- **Next step:** work the nine clusters in #753; each is independently
  fixable.

## 2. No CI gating on pull requests (deliberate, but a real exposure)

- **Evidence:** AGENTS.md "No CI runs on pull requests, by decision"; the
  only workflows are tag-triggered build, weekly deferred-issues, and
  manual extract-vat-docs. The 26 red tests on main shipped because nothing
  automated would notice.
- **Benefit of fixing:** a red merge becomes impossible to miss.
- **Risk:** the decision was made because "builds on every PR cost more
  than they caught" — a full `npm test` run takes ~35 min; a typecheck-only
  PR gate is the cheap middle ground.
- **Next step (recommendation):** add a PR workflow running
  `npm run typecheck` (2.8 s) and optionally a rules-area test subset.

## 3. No code signing — issue #8 (OPEN)

- **Evidence:** unsigned NSIS installer; `docs/TRUST.md` documents the
  expected SmartScreen warning; no signing step in `scripts/installer.nsi`
  or `build.yml`. SBOM + VirusTotal scan are the shipped integrity evidence.
- **Benefit:** removes the scary first-run warning; raises trust for a
  financial app.
- **Risk:** SignPath Foundation free signing (issue #62) has enrolment
  overhead; a leaked cert is worse than none.
- **Next step:** enrol with SignPath (#62), then wire signing into
  `build.yml`.

## 4. No code-coverage tooling

- **Evidence:** no `@vitest/coverage-v8`/istanbul dependency, no coverage
  block in `vitest.config.ts`, no coverage script. "Coverage" in this repo
  means the statute-coverage matrix (`docs/rules/coverage-matrix.json`), not
  code coverage.
- **Benefit:** shows which domain paths tests actually exercise.
- **Risk:** low; adds a dev dependency and a CI artifact.
- **Next step:** add `@vitest/coverage-v8` and a `test:coverage` script;
  publish a summary artifact, not a gate.

## 5. Docs drift: dangling `README §N` references

- **Evidence:** 65+ source files reference `README §N` (e.g.
  `src/domain/backup/backup.ts:16` cites "README §45"), but `README.md` has
  **zero numbered sections** — only `##`/`###` headings. Every `README §N`
  pointer in `src/` and `docs/` is stale.
- **Benefit:** comments and docstrings point at real anchors again.
- **Risk:** low; mechanical.
- **Next step:** either number the README sections or rewrite the pointers
  to heading text / `docs/DOMAIN_MODEL.md` sections.

## 6. Rules-store migration churn — issues #686, #698, #700 area

- **Evidence:** #686 (OPEN) tracks the ADR-0020 migration (stable rule keys,
  typed rule links, declared consumers, shipped review). #698 and #700
  (both CLOSED) were catalogue-port footnote-date and provision-viewer
  regressions found during the migration. The store itself is ADR-0021.
- **Benefit:** finishing #686 makes rule reliance queryable and stops
  per-migration regressions.
- **Risk:** medium — the migration touches every rules test.
- **Next step:** continue #686's step list; keep the released-versions
  check gating both missing/changed **and** unexpected additions.

## 7. Statute staleness — issue #216 (OPEN)

- **Evidence:** #216 "Statute sources: keep current (Finance Acts,
  amendments), retire 2010 as-enacted texts…". `verify-sources`
  (`sourceDrift.ts`) re-fetches official files and reports drift; the
  extract-vat-docs workflow re-extracts VAT sources on demand.
- **Benefit:** the KB's figures stay tied to in-force law.
- **Risk:** medium — re-extraction without test updates is exactly what
  caused cluster 1 above.
- **Next step:** pair every re-extraction with its test updates (see #753).

## 8. FRS 102 / Section 1A statements and CRO filings — issue #214 (OPEN)

- **Evidence:** README "Not built yet": financial statements in FRS 102 /
  Section 1A form and CRO filings (#214). `src/domain/reports/schedule3A.ts`
  lays out Companies Act 2014 Schedule 3A Format 1 from the ledger, but the
  full statutory statement set and filing are not built.
- **Benefit:** completes the year-end reporting story.
- **Risk:** high — statutory layouts are exacting; FRC standards are
  copyright and stay out of the tree (`tests/repository/noFrcStandards.test.ts`).
- **Next step:** scope #214 against Schedule 3A Format 1, which already
  exists.

## 9. Accountant pack — issue #215 (OPEN)

- **Evidence:** README "Not built yet": an accountant pack of tax-ready
  documents with every flagged item listed (#215).
- **Benefit:** the handover artefact accountants actually ask for.
- **Risk:** low-medium; mostly assembly over existing exports and the
  review queue.
- **Next step:** define the pack contents from the review queue + filing
  packs.

## 10. Payroll incomplete — issue #315 (OPEN, EPIC 20)

- **Evidence:** EPIC 20 is open; payroll computes PAYE/USC/PRSI from rules
  and posts journals, but Revenue submissions are not sent (docs/RUNNING.md
  "What this does not do", #528).
- **Benefit:** closes the payroll loop.
- **Risk:** high — submissions use the employer's own certificate.
- **Next step:** work EPIC 20's subtasks in order.

## 11. Single-business scale

- **Evidence:** README "Scale: one business per database, one local user."
  Multi-user auth exists (roles, invites), but the product framing and the
  roadmap (issue #295) defer hosted/multi-book work.
- **Benefit of acknowledging:** sets contributor expectations.
- **Next step:** none — a deliberate scope decision, restated in AGENTS.md.

## 12. Vestigial and dangling artefacts

- **`vercel.json`** — only disables git deployment on Vercel; there is no
  Dockerfile, no IaC, and hosted work is deferred (AGENTS.md; issue #295).
- **LandingPage dead anchor** — `src/components/LandingPage.tsx:63` links
  to `https://github.com/aiscimi-code/Leabhar#tax-rules-mcp-server`, but the
  current README has **no** `tax-rules-mcp-server` anchor (found during this
  wiki build). Tracked under the README audit, issue #752 (OPEN, PR #754
  open).
- **Stale test-count doc** — `docs/trust/TRUST_MODEL.md:400` records
  "1111 tests, 71 files"; the suite is now 3697 tests across 238 files.

## Related

- [Rules Knowledge Base](Rules-Knowledge-Base)
- [Build, CI & Release](Build-CI-Release)
- [Contribution Standards](Contribution-Standards)
- [AI Agent Guide](AI-Agent-Guide)
- [Home](Home)

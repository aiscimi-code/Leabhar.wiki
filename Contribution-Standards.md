[Home](Home) › Contribution Standards

# Contribution Standards

Sources: `CONTRIBUTING.md`, `AGENTS.md`, `docs/REVIEWING.md`,
`docs/TESTING.md`, `.github/PULL_REQUEST_TEMPLATE.md`. Where this page and
those files disagree, those files win.

## Licence and the CLA

Leabhar is **dual-licensed**: AGPL-3.0-only for the community plus a separate
commercial licence. Every contribution is licensed to Intleacht Research
Limited under both (see `CLA.md`). **Every commit must carry a
`Signed-off-by` trailer** — use `git commit -s` — affirming the Developer
Certificate of Origin. The PR template has a CLA checkbox; tick it.

## Setup

Node 22 LTS (`.nvmrc` pins 22; `package.json` requires >=22):

```bash
npm install
cp .env.example .env
npm run db:migrate        # optional: npm run db:seed
npm run dev               # localhost:3000
npm rebuild better-sqlite3   # if the native binding is missing
```

## The gate (local, not CI)

```bash
npm run typecheck && npm test
```

"A red `typecheck` or a failing test is a blocker, not a trade-off"
(CONTRIBUTING.md). Run it before opening or updating a PR and report the
result (test count + whether the build ran) in the PR description. There is
**no CI on pull requests, by decision** — and note the gate is currently
**red** on main (issue #753, 26 rules-area failures); see
[Known Limitations & Debt](Known-Limitations-and-Debt).

## The one rule that matters most

> **Financial logic needs a deterministic test. Never rely on an LLM for
> arithmetic.**

VAT calculations, currency conversion, invoice totals, journal balancing,
period assignment, P&L/balance-sheet figures, duplicate detection — all
must have tests with fixed inputs and fixed expected outputs. Tests run
against the real schema via `createTestDatabase()` (`src/db/testing.ts`) —
"never create a test database any other way" — and live colocated as
`foo.test.ts` beside `foo.ts`. Assert on integers, not formatted strings;
prefer reading posted `journal_lines` back from the DB (docs/TESTING.md).

## Commits and branches

- **Every commit references an issue.** 142 of the last 500 commit subjects
  carry a `(#NNN)` reference.
- **Conventional-commit prefixes** are used in recent history:
  `feat:`, `fix:`, `fix(cli):`, `docs:`, `chore:`.
- **Sign off every commit** (`git commit -s`) — DCO.
- **Branch names observed:** `fix/NNN-desc` (e.g. `fix/709-capacity-exclusion-from-si156`),
  `docs/NNN-desc`, `feat/…`, `marketing/…`, `revert/NNN-…`, plus tool-generated
  `dependabot/…`, `claude/…`, `docs/vat-extract-*` branches.

## Pull requests

- **One concern per PR** (CONTRIBUTING.md).
- Include tests for any accounting logic touched.
- Run the gate and make both checks pass.
- Sign off commits; tick the CLA checkbox.
- **`Closes #N` for every issue the PR finishes — including the epic.**
  Put a keyword before *each* number: "Also closes #276, and #418, #419"
  closes only #276. (Five epics stayed open because PRs named only
  sub-issues — docs/REVIEWING.md §7.)
- A new source under `docs/statutes/` gets a row in the migration ledger
  (#556) in the same change; commit the Markdown conversion only, with the
  original's URL and SHA-256 in the front matter (docs/REVIEWING.md §8).

PR template checklist (`.github/PULL_REQUEST_TEMPLATE.md`): summary; change
type (bug / feature / accounting-logic / refactor / docs); an
accounting-logic section describing the deterministic test; `typecheck`
passes; `test` passes; tests added/updated; CLA agreement; commits signed
off.

## ADRs

Architecture decisions live in `docs/adr/` — 21 accepted ADRs (0001–0021)
plus a README and `_template.md`. **Add a new ADR for any decision a future
contributor would re-litigate; never edit an accepted one** (AGENTS.md).
Notable: ADR-0003 (integer money), ADR-0004 (immutable posted journals),
ADR-0005 (effective-dated configuration), ADR-0020 (rules registry), ADR-0021
(install-level rules store).

## Where each doc lives

- `docs/DOMAIN_MODEL.md` is the **design source of truth**. It states the
  invariants and says, exactly: *"If the code and this document disagree,
  the code is wrong."*
- `README.md` is the original specification (the project brief), not a
  living doc.
- `docs/SPECIFICATION.md` is the preserved original brief (1698 lines),
  self-described as "the specification the project was built against".
- `docs/RUNNING.md` — setup and operations; `docs/API.md` — API/action
  conventions; `docs/ERRORS.md` — error handling; `docs/TESTING.md` — test
  conventions; `docs/REVIEWING.md` — the pre-PR self-review checklist;
  `docs/RULES_KB.md` — the statutory knowledge base; `docs/TRUST.md` — the
  trust model; `docs/adr/` — decisions.
- Roadmap = epic index **issue #295** (48 epics in 9 milestones, 342/764
  subtasks done at last check); work through the epics in order.

## Proposed improvements (recommendations, not current practice)

- **Run `npm run typecheck` (and ideally a fast test subset) in CI on every
  PR.** Currently no CI runs on PRs by decision, and the gate is red on
  main (#753) with nothing automated to notice.
- **Number the README sections** (or rewrite the 65+ `README §N` pointers)
  so code comments cite real anchors.
- **Set `testTimeout` in `vitest.config.ts`** (or mark the three slow rules
  tests) so the default gate stops failing on 5 s timeouts.
- **Add a `test:coverage` script** with `@vitest/coverage-v8`; publish a
  summary, don't gate on it.

## Related

- [Build, CI & Release](Build-CI-Release)
- [Known Limitations & Debt](Known-Limitations-and-Debt)
- [AI Agent Guide](AI-Agent-Guide)
- [Home](Home)

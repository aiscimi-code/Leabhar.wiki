[Home](Home) › Build, CI & Release

# Build, CI & Release

## Local build

| Command | What it does |
|---|---|
| `npm run dev` | Next.js dev server on localhost:3000 |
| `npm run build` | `next build` (production bundle) |
| `npm run typecheck` | `tsc --noEmit` |
| `npm run test` | `vitest run` (238 test files, 3697 tests at last full run) |
| `npm run build:package` | `node scripts/build-package.mjs` — standalone package |
| `npm run build:installer` | `makensis scripts/installer.nsi` — Windows installer (Windows only) |

`scripts/build-package.mjs` runs `next build`, copies static assets, the
drizzle migrations, statute sources, the rules catalogue and the built rules
store (`rules/rules.db`, ADR-0021), the launcher and the better-sqlite3
native addon, stages everything into `dist/leabhar/app/`, and writes
`leabhar.bat`. Binaries land in an `app/` subfolder so the uninstaller never
deletes user data (issue #59; see `src/lib/paths.ts`).

`scripts/installer.nsi` (NSIS, via `makensis`) produces
`Leabhar-Setup-x64.exe`, extracting to `%LOCALAPPDATA%\Leabhar\app` with
shortcuts. **Windows-only** — makensis and the choco NSIS install only exist
in the Windows CI job.

## GitHub workflows (3)

All in `.github/workflows/`:

1. **`build.yml` — "Build installer".** Triggers on tag push `v*` +
   `workflow_dispatch`. Single job on `windows-latest`, Node 22, 30-min
   timeout: `npm ci --ignore-scripts` → `node scripts/build-package.mjs` →
   download portable Node v22.11.0 into `dist/leabhar/app/node.exe` →
   `choco install nsis` → `makensis scripts/installer.nsi` →
   `npm audit --audit-level=high` → CycloneDX SBOM (`sbom.json`) →
   VirusTotal scan (`crazy-max/ghaction-virustotal@v5`, continue-on-error,
   only when `VT_API_KEY` is set) → upload artifact → on tag push,
   `softprops/action-gh-release@v3` creates the GitHub release with the exe +
   sbom.json and `generate_release_notes: true`.
2. **`deferred-issues.yml` — "Deferred issues".** Weekly cron
   (`17 6 * * 1`, Mondays 06:17) + `workflow_dispatch`. Runs
   `node scripts/check-deferred-issues.mjs` with `GITHUB_TOKEN`; fails when
   a coverage-matrix row defers to a closed issue (issue #289). Not part of
   `npm test`.
3. **`extract-vat-docs.yml` — "Extract VAT docs".** `workflow_dispatch`
   only. Python 3.12 + beautifulsoup4/pdfplumber, runs
   `docs/statutes/scripts/extract_vat_sources.py`, then commits and pushes a
   `docs/vat-extract-YYYYMMDD-HHMMSS` branch if `docs/statutes` changed.

## No CI gate on pull requests — by decision

**There is no workflow that runs typecheck, vitest, lint, or `next build` on
a pull request.** AGENTS.md states it exactly:

> This is the only gate. No CI runs on pull requests, by decision (builds on
> every PR cost more than they caught).

The gate is local: `npm run typecheck && npm test` before opening or
updating a PR, with the result reported in the PR description
(`docs/REVIEWING.md` §8). There is no lint script and no eslint/prettier
config in the repo. The build workflow runs `next build` inside
`build-package.mjs`, but only on tag pushes — not as a PR gate.

> **Recommendation (not current state):** running `npm run typecheck &&
> npm test` in CI on every PR would catch red merges. As of this build the
> test gate is red on main (issue #753) and nothing automated would notice.

## Releases

Releases are **manual**: push a `v*` tag; `build.yml` builds the installer
and `action-gh-release` publishes it. Two releases exist:

- `v0.1.0` (2026-09-16) — assets: `Leabhar-Setup-x64.exe` + `sbom.json`.
- `v1.0.0` "major updates" (2026-10-05) — **no assets** (empty release).

## Dependency automation

`.github/dependabot.yml`: weekly npm updates (open-pull-requests-limit 5)
and weekly github-actions updates. Dependabot PRs merge to main
independently of releases; no automation links them to releases.

## No code signing

The installer is **unsigned** — no code signing, no notarization, no
checksums file. `docs/TRUST.md` explains the SmartScreen warning is
expected. Issue #8 ("Code-sign the Windows installer to clear the
SmartScreen warning") is open. Integrity evidence shipped instead: the
CycloneDX SBOM and the VirusTotal scan result linked in the release body.

## Related

- [Rules Knowledge Base](Rules-Knowledge-Base)
- [Known Limitations & Debt](Known-Limitations-and-Debt)
- [Contribution Standards](Contribution-Standards)
- [Home](Home)

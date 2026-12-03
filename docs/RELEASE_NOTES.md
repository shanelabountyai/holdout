# Holdout: release notes

Every entry is **not deployed**. Merging to `main` deploys nothing: `vercel.json` came with the template, and GitHub
lists no deployment for this repository. All data is synthetic.

Each PR number, merge commit and date below was checked with `gh api repos/shanelabountyai/holdout/pulls/<n>` and
`git merge-base --is-ancestor <commit> origin/main` on 3 Dec 2026. Dates are merge times in UTC. Holdout is a clone of
saas-foundation (D-01) with the billing module removed (D-0B); the template's own history before Phase 1 is in
`CHANGELOG.md`.

## Phase 1: the pure engine. PR #1, merge `ff94f2f`, 14 Nov 2026. Not deployed

- Deterministic assignment: MurmurHash3 of `salt:unitId` into 10,000 buckets, sticky (D-11, HO-01), with 1,000 golden
  rows from an independent Python implementation.
- Difference in proportions and in means, sample-ratio mismatch (χ²), an always-valid sequential test (mSPRT, D-10),
  and a traffic simulator.
- A Python oracle (scipy, statsmodels) that the engine must match to 1e-9 (HO-02), run as its own CI job (D-12).
- Simulated false-positive rate and power (HO-03). Sequential tests planned at 2× the fixed-horizon sample, Shane's
  decision (D-16, resolving D-14). Means need 100 units per arm (D-15).

## Phase 2: schema, experiments and ingest. PR #2, merge `5426789`, 15 Nov 2026. Not deployed

- Experiments at `/o/[org]/experiments`: variants and weights, a primary metric, guardrails, an MDE and a planned
  sample size (D-20, D-25). Members draft; owners and admins start (D-21).
- Starting freezes the design in the database, by triggers (HO-01, D-18).
- `POST /api/v1/ingest` with an `ingest`-scoped API key: 1 to 500 events per request, per-event ids so retries are safe,
  partial acceptance (D-17, D-19, D-26). `GET /api/v1/experiments` for assignment config (D-23).
- Hand-written migrations checked against the schema in CI (D-27).

## Phase 3: readout, guardrails, audit. PR #3, merge `fc3a0a9`, 16 Nov 2026. Not deployed

- The readout page: a decision first, then the numbers, rebuilt from daily looks by receive time (D-28 to D-33).
- Bonferroni for more than two variants (D-30); guardrails that hold a ship when they move (D-31).
- SRM blocks the readout (HO-04, D-33). Stopping records the readout at that moment in the audit log (HO-05, D-34).

## Phase 4: SDKs, demo site, case study. PR #4, merge `8c11663`, 16 Nov 2026. Not deployed

- A TypeScript server SDK and a browser snippet (`sdk/holdout.js`) sharing the engine's `assign()` (D-36, D-37).
- No API key in the browser: the site's server relays events (D-35).
- A local demo site, "Northwind Roasters", on port 8101 (D-38).
- The README case study: three seeded experiments through the real ingest route, rerun by CI (D-39).

## Readout clarity. PR #6, merge `2553870`, 17 Nov 2026 (fixes issue #5). Not deployed

- "Inconclusive at planned sample size" when only the reference fixed-horizon test is below α (D-40).
- "SRM not yet checkable" and no "Ship" until the split check has 80% power against an 8% exposure loss: 9,835 units
  for 50/50 (D-41).

## Template security updates. PRs #7, #8, #9, 17 to 18 Nov 2026. Not deployed

- **#7** (`f3d4c72`, 17 Nov): saas-foundation v1.6.4.
- **#8** (`a85c2ce`, 17 Nov): v1.6.5 and v1.6.6.
- **#9** (`fd75a4c`, 18 Nov): v1.7.0. `FOUNDATION_VERSION` on `main` is `v1.7.0`.
- These carry the fixes from the template's 2026-11-17 audit (`docs/audits/AUDIT-2026-11-17.md`; `CHANGELOG.md`).
  No Holdout feature changed.

## Design pass. PR #10, merge `c485e17`, 19 Nov 2026. Not deployed

- The Claude Design canvas built onto the real pages: decision banner, primary table, a daily chart of the always-valid
  interval, guardrail and SRM cards, a live planned-sample panel, and three new screens designed first (experiment list,
  draft page, install page) (D-42 to D-47).
- Three independent reviews (design, UX, accessibility); accepted findings became PRD DX-01 to DX-17. The rest are
  recorded in D-49 and D-50. An axe-core run during the PR reported 0 violations on 13 pages; it is not a committed
  test (D-48).
- The engine, schema, permissions and API did not change.

## Not merged

- No open pull requests on 3 Dec 2026 before this pack. Issue #5 is closed by PR #6.

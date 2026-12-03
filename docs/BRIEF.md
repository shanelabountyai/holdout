# Holdout: executive brief

**Status: not deployed.** Holdout is a portfolio build on synthetic data only. Nobody uses it, and it has no users,
customers or results to report. Every statistic about the engine below is its own output on seeded, synthetic traffic or
on simulation, and says so; the cost table's figures are measured CI times and a file size. This brief describes `main` at `c485e17` (19 Nov 2026).

## At a glance

- **Who it's for (positioning, not a user study):** a team that tests changes to its site or product (a button, a
  page, an offer) and needs an answer it can defend. A marketing-ops or growth lead drafts the test; an owner or admin starts and stops it (D-21,
  D-34).
- **What was decided:**
  - The page leads with a decision in plain words ("Ship", "Keep running", "Stop: sample-ratio mismatch",
    "Inconclusive at planned sample size"), and the numbers sit underneath (D-32, D-46).
  - The decision comes from a test that stays valid however often you look, so checking daily does not manufacture
    false winners (D-02, D-10).
  - Tests are sized before they start, at twice the textbook sample, Shane's call (D-16).
  - If the traffic split is broken, the results are hidden; and no winner is declared until the split check is big
    enough to catch an 8% loss of one arm's traffic most of the time, at 80% power (HO-04, D-33, D-41, D-45).
  - Once a test starts, its design cannot be edited: the database itself refuses the change. A change of plan is a
    new test (D-18).
- **What was left out:** bandits, Bayesian readouts, warehouse-native analysis and targeting rules (PRD "Out of
  scope"); CUPED variance reduction (a stretch goal, not built); a published SDK package (D-36); a dark theme (D-43).
- **The complete journey:** draft a test and see its required sample as you type → start it → install the snippet or
  server SDK → read a daily decision → stop it, and the decision at that moment is kept in the audit log (HO-05).
- **Why come back in week three:** the decision is recomputed each day and is safe to read each day. The list shows
  each test's decision and how far it is to its planned sample. A winner that hurts a guardrail metric (refunds, say)
  is held for review instead of shipped (D-31).
- **Design:** built from a Claude Design canvas onto the real pages (D-42 to D-47): one stylesheet, no web font, status
  shown as a word, a symbol and a colour, checked at phone width (390 px). Three independent reviews (design, UX,
  accessibility) fed 17 written requirements, PRD DX-01 to DX-17.

## The idea in one paragraph

It is easy to look at A/B results every day and stop when they look good. That habit turns noise into "winners".
Holdout uses a sequential test that is built to be looked at daily, plans the sample before the test starts, refuses
to report results when the traffic split itself is broken, and says "Inconclusive" or "No detectable effect" when that
is the truth.

## Why it holds

1. **The maths is checked twice.** The TypeScript engine and an independent Python oracle (scipy, statsmodels) must
   agree to 1e-9 on shared test vectors (HO-02, D-12), and CI runs the oracle on every push to `main` and every pull
   request.
2. **The error rate is measured, not asserted.** In 2,000 simulated A/A tests (no real difference), peeking at a
   fixed-horizon test every 400 units declared a difference in 24.90% of runs; the sequential test did in 1.05%
   (`tests/exp/ho-03-simulation.test.ts`, simulation, quoted in `README.md`).
3. **The decision rule is simulated end to end.** At the planned size, a true 10% → 12% lift was shipped in 85.25% of
   2,000 simulated runs, ended "Inconclusive" in 11.45% and "No detectable effect" in 2.25% (D-40; simulation).
4. **The case study is reproducible.** Three seeded experiments on a fictional coffee shop, 14 simulated days each,
   every event through the real ingest API (`npm run case-study`). CI reruns it and fails if one number changes (D-39).
   The seeded "real effect" run did **not** reach a ship by the planned sample; the README says so instead of choosing
   a kinder seed.
5. **The rules live in the database too.** Postgres triggers refuse any edit to a running experiment's design (HO-01,
   D-18), and a property test tries ramps, reorders and resizes on random designs of 2,000 units each and checks that no
   unit's assignment moves.

## What changed after review

- **"No detectable effect" was too strong** when the reference test was below 5% but the sequential test had not
  decided. The page now says "Inconclusive at planned sample size", with the reference p-value labelled "reference only,
  not a decision" (issue #5, D-40).
- **"Ship" came too early on a broken split.** In the case study, a client that lost 8% of one arm's exposures was
  shown "Ship" from day 4. Now no winner ships until the split check has 80% power to see that loss: 9,835 units for a
  50/50 test (D-41; the 80% is Shane's call, D-45). The same run still showed "Ship" on days 9 to 12 before the split check caught it
  on day 13: at 80% power the check misses one such loss in five, and the README says so.

## What it would cost

**Nothing has been measured in operation, because nothing runs anywhere.** `docs/COST.md` has the detail.

| Item | Figure | Source |
|---|---|---|
| AI model calls | none: Holdout calls no model | by construction; no Holdout code calls one (the template's AI spend guard has no caller here) |
| Hosting | not chosen and not priced | no hosting decision exists in this repository |
| CI time per push to `main` | about 6 minutes (`ci (off)` 5 min 38 s; other jobs in parallel) | GitHub check runs on `c485e17`, measured |
| Browser snippet size | 6,747 bytes, unminified | `wc -c sdk/holdout.js`, measured |

## What's next

1. **Shane's open calls from the design pass:** add `@axe-core/playwright` as a devDependency with a committed
   accessibility spec (D-48), and decide on D-49's declined items: a pre-filled baseline on the New form (declined on
   purpose), a "Draft saved" notice and "Starting…" button labels (need the template's `ActionForm`), the unstyled
   `/onboarding` page (template-owned), and per-field `aria-invalid`.
2. **Left open in NEXT.md (design pass):** the same items: axe not committed, no "Draft saved" notice and no pending
   button labels, `/onboarding` unstyled, per-field `aria-invalid`, no pre-filled baseline.
3. **A populated demo:** the local demo reaches only "not enough data" in the browser; a click-through of a full
   readout needs seeded traffic in a demo org (D-51). Not built.
4. **Not built from the PRD:** CUPED variance reduction (stretch goal).
5. **Before anyone real uses it:** a hosting decision, and every gap in the template's own "not verified" lists.

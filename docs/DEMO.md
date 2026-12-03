# Holdout: demo walkthrough

Holdout is **not deployed**. It is a portfolio build (build log #28) on **synthetic data only**: every org, person,
shop and event in it is invented. This walkthrough runs on a laptop against a local Postgres. It describes `main` at
`c485e17` (merge of PR #10, 19 Nov 2026). `vercel.json` came with the template; no deployment has been made from this
repository (GitHub lists none).

## At a glance

- **Who it's for (positioning, not a user study):** a team that runs A/B tests on its own site or product and wants an answer it can defend: a
  marketing-ops or growth lead who drafts tests, and an owner or admin who starts and stops them (D-21, D-34).
- **What was decided:**
  - The readout leads with a decision in words, and the always-valid (sequential) test makes the decision, so the
    result can be checked every day without the "peeking" error (D-02, D-10, D-32).
  - Sample size is planned before any traffic: twice the fixed-horizon size, Shane's call (D-16).
  - A broken traffic split blocks the readout (HO-04, D-33), and no winner ships until the split check is large enough
    to see an 8% loss of one arm's exposures with 80% power (D-41; Shane's call, D-45).
  - Starting an experiment freezes its design in the database; a ramp is a new experiment (D-18).
  - The browser snippet never holds an API key; the site's own server relays its events (D-35).
- **What was left out:** multi-armed bandits, Bayesian readouts, warehouse-native analysis, targeting rules beyond a
  percentage split (PRD "Out of scope"); CUPED (a PRD stretch goal, not built); an npm package for the SDKs (D-36); a
  dark theme (D-43). Open from the design pass: no "Draft saved" notice, no pending button labels, `/onboarding`
  unstyled (template-owned), per-field `aria-invalid`, and the axe check is not a committed test (D-48, D-49).
- **The complete journey:** draft an experiment and see its planned sample live → start it (the design freezes) →
  install the snippet or server SDK → traffic arrives through the ingest API → read the daily decision with the
  numbers behind it → stop it, which records the readout at that moment in the audit log (HO-05).
- **Why come back in week three:** the readout takes one look per day, and checking it every day is safe by design.
  The experiment list shows each test's current decision and its progress to the planned sample; the sample-ratio
  check turns from "not yet checkable" to a verdict as traffic grows; a winner whose guardrail moved is held for
  review instead of shipped (D-31).
- **Design:** the Claude Design canvas in `docs/design/`, built on the real pages (D-42 to D-47). One stylesheet, no web
  font, no UI library, light only. Every status is a word, a glyph and a colour (PRD DX-02). Checked at 390 px wide
  (DX-01). An axe-core run reported 0 violations on 13 pages during the design pass; that run is recorded in PR #10,
  not committed as a test (D-48).

## Before you start

Needs Node 22 and a local Postgres 17 (CI uses 17). From a clone of this repository:

```bash
npm ci
npm run db:setup     # creates holdout and holdout_test, writes .env.local (with DEMO_MODE=1) and .env.test
npm run seed:demo    # the template's demo orgs and accounts
npm run dev          # http://localhost:8100/demo
```

`seed:demo` creates two orgs, Acme Studio (`acme`) and Globex Labs (`globex`), each with an owner, an admin and a
member. This walkthrough uses one account:

| Account | Who | Org |
|---|---|---|
| `owner@acme.demo.test` | Owner (TOTP-enrolled, as the demo requires) | Acme Studio (`/o/acme`) |

`seed:demo` creates **no experiments and no traffic**. Stop 2's `demo:setup` creates one running experiment; the
demo site in stop 3 adds a visitor at a time. So a local click-through reaches the "Keep running: not enough data"
readout, not a populated one. The populated readouts in stop 4 come from the seeded case study
(`npm run case-study`, test database), whose output is committed and re-checked by CI. See D-51.

Each "verified by" names a test. The Playwright tests (`e2e/`) and the vitest suite ran green in CI on `c485e17`
(Actions run 44542574781: `ci (off)`, `modules-removed`, `oracle` all passed). **None of these stops has been clicked
through by Shane.**

## Stops

1. **Set up an experiment.** `/o/acme/experiments/new`, as `owner@acme.demo.test` (sign in at `/demo`, pick the
   account, open Acme Studio, then Experiments → New experiment).
   - Fill a name, a key (any key except `checkout-button`, which stop 2's `demo:setup` uses), the event `purchase`, a 10% baseline and a +2 pts minimum detectable effect. The
     "Planned sample" panel computes as you type: **7,682 units per arm · 15,364 in total** (2× the fixed-horizon
     3,841, D-16). The panel uses the same `planFor` the server stores (D-42).
   - Set the second weight to 40 by mistake (50/40) and press "Create draft and get the snippet": the save is refused
     with "Not saved: Variant weights must add up to exactly 100%." beside the button, and nothing typed is lost (DX-03).
   - Set it back to 50, add a guardrail event (`refund`) with "+ Add guardrail", save, and the draft page says "Draft: not started". Press "Start experiment",
     confirm, and the page says "Running since today" and "The design is frozen".
   - Verified by `e2e/holdout-experiments.spec.ts` "draft, plan, start, read out and stop an experiment"; the plan
     figures also by `tests/holdout/experiments.test.ts` "PRD conversion case 10% → 12%: 3 841 fixed-horizon, 7 682
     planned per arm, 15 364 total at 50/50"; the freeze by `tests/holdout/ho-01-freeze.test.ts`.

2. **Install.** `/o/acme/install`, same account (Main navigation → Install snippet).
   - Three steps: create an API key with `read` and `ingest` (links to Settings → API keys); on your server, load the
     config and relay events; in the page, the snippet. Below them, "Keys to use: running experiments" lists the
     experiment you started, and "Try it on the local demo site" gives the two commands.
   - In a second terminal, with `npm run dev` still running:

     ```bash
     npm run demo:setup   # starts "checkout-button" in acme, writes a read+ingest key to .env.demo-site (never printed)
     npm run demo:site    # Northwind Roasters, a fictional coffee shop, on http://localhost:8101
     ```

   - Verified by `e2e/holdout-experiments.spec.ts` (the running experiment's key and event are listed on the install
     page) and `e2e/demo-site.spec.ts` "a visitor sees the same variant from the snippet and the server SDK, and the
     purchase reaches Holdout".

3. **Send traffic from the demo shop.** `http://localhost:8101/`, any browser (no account).
   - The buy button reads "Add to cart" or "Buy now: free shipping", depending on the visitor's cookie. Press it:
     "Thanks! Your order is on its way." `/server` renders the same variant with the server SDK and no JavaScript.
   - The visitor's exposure and purchase reach Holdout through the shop's `/collect` relay; the key stays on the
     shop's server (D-35).
   - Verified by `e2e/demo-site.spec.ts` (both tests, including "sdk/holdout.js reproduces the 1 000 golden assignment
     rows inside Chromium") and `tests/sdk/demo-relay.test.ts`.

4. **Read the readout: the decision banner.** `/o/acme/experiments/<id>` (open "Northwind buy button" from the
   Experiments list), as `owner@acme.demo.test`.
   - **What you will see locally:** the banner "Decision" says **"Keep running: not enough data"**, because an arm has
     fewer than 100 units (D-15). The list row shows the same decision and "0 of 7,682 units (0%)" for an experiment
     with no traffic. Verified by `e2e/holdout-experiments.spec.ts`.
   - **The populated states** come from the seeded case study, not from a click-through. Its daily readouts are in
     `README.md` and `docs/holdout/case-study.json`: synthetic traffic, 14 simulated days of 1,200 visitors, every
     event through the real ingest route and the real readout. On those runs the banner said "Keep running",
     "Inconclusive at planned sample size", "No detectable effect at planned sample size", "Keep running: SRM not yet
     checkable", "Ship Buy now: free shipping" and "Stop: sample-ratio mismatch". Verified by
     `tests/sdk/case-study.test.ts` "reproduces docs/holdout/case-study.json exactly" and
     `tests/holdout/readout-clarity.test.ts`; the banner markup (headline, glyph hidden from assistive tech; a tone per
     state in `STATE`) by
     `tests/holdout/design-pass.test.ts` "gives every decision state a glyph and a tone, and the glyph is hidden from
     assistive tech". **A populated readout page has not been clicked through by Shane.** The design-pass reviewers
     rendered five seeded readouts (Ship, Hold, SRM, No detectable effect, Inconclusive) in a browser from a local review
     org that is not committed (PR #10, "axe results"); that data cannot be reproduced from this repository.

5. **The guardrail card.** Same page, card "Guardrails".
   - Locally, with no traffic: `refund` shows "Waiting for data" and "Checked once every arm has 100 units."
   - Once both arms have data, each guardrail shows "Held" or "Moved" with the two rates; a winner whose guardrail
     moved is reported as "Hold: a guardrail moved for …" (the variant's name) instead of shipping (D-31).
   - Verified by `tests/holdout/readout.test.ts` "a winner whose guardrail rose is held; the readout names the
     guardrail" and `tests/holdout/readout-decide.test.ts` "a winner with a guardrail that moved is held for review, not
     shipped". The card's "Waiting for data" text is **not** asserted by any test, and the populated card is not yet
     clicked through by Shane.

6. **The sample-ratio (SRM) card.** Same page, card "Sample-ratio check".
   - Locally: "Not yet checkable" and "SRM not yet checkable: 0 of 9,835 units, the sample at which a 8% loss of one
     arm's exposures would be detected (p < 0.001, 80% power). No variant ships until then." (D-41).
   - When the split is broken (p < 0.001), the page replaces every rate, effect and interval with "What we can still
     show" (units seen against units expected, and the χ² test) and "Hidden while the split is broken" (HO-04, D-33).
     In the case study's broken-client run this happened on day 13 (7,683 / 7,278 units, SRM p 0.0009, synthetic).
   - Verified by `e2e/holdout-experiments.spec.ts` (the "SRM not yet checkable: 0 of 9,835 units" text),
     `tests/holdout/design-pass.test.ts` "shows no rate, effect or interval under SRM, only the units (HO-04, D-33)" and
     `tests/holdout/readout.test.ts` "a skewed split (written around the app) gives "srm" with no effect; the healthy
     split does not". The SRM-blocked page is not yet clicked through by Shane.

7. **Stop and keep the record.** Same page, owner or admin only.
   - Type a reason, press "Stop and store this readout", confirm. The banner becomes "Stopped · decision at the stop",
     shows "Reason given at the stop: …" and "Final readout, recorded when the experiment stopped". The history says
     "Stopped by owner@acme.demo.test — “…”". A stopped experiment never restarts (D-18).
   - Verified by `e2e/holdout-experiments.spec.ts` (same test) and `tests/holdout/readout.test.ts` "one
     experiment.stopped event whose readout equals the readout as of stoppedAt; later events do not change it".

## What this walkthrough does not show

- A populated readout in the browser from seeded data in this repository (see stop 4 and D-51).
- A member's view: members can draft but not start or stop (D-21), checked by
  `tests/holdout/experiments.test.ts` "a member drafts but cannot start; an admin can (D-21)", not clicked through.
- Anything hosted. There is no public URL.

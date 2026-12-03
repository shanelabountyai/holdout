# Holdout: cost

**Holdout is not deployed.** No host, database service or other paid service is set up for it, so it has no running
cost to measure. This file keeps three kinds of figure apart:

- **measured:** a command or a GitHub record, with its source;
- **limits:** caps written in the code; they are ceilings, not usage;
- **not measured:** everything else.

It describes `main` at `c485e17` (19 Nov 2026).

## Measured

| What | Figure | Source |
|---|---|---|
| CI for one push to `main`: `ci (off)` (lint, typecheck, migrations, vitest, Playwright) | 5 min 38 s | GitHub check run on `c485e17`, 14:20:02 to 14:25:40 UTC, 19 Nov 2026 |
| CI: `modules-removed` | 1 min 19 s | same commit, 14:20:02 to 14:21:21 UTC |
| CI: `oracle` (Python oracle tests) | 29 s | same commit, 14:20:02 to 14:20:31 UTC |
| Browser snippet, `sdk/holdout.js` | 6,747 bytes, unminified | `wc -c sdk/holdout.js`, 3 Dec 2026 |
| The vitest suite in this run's cloud sandbox (Postgres 16, not CI hardware) | 61 test files: 547 passed, 25 skipped, in 237 s | `npm test`, 3 Dec 2026 (stub Prisma engine, D-56) |

The CI jobs run in parallel. Only the `off` leg of `ci` ran on `c485e17`; `ci.yml` adds an `enforce` leg only when
the repository variable `RLS_ENFORCE` is `1`.

## AI model calls

**None.** Holdout calls no model: the narrative is the readout's own fixed wording, computed in code. The template's
AI spend guard (`src/core/ai/`) and its settings card are present, but no Holdout code calls a model through it. Model
cost is zero by construction, not by measurement.

## Limits (caps in the code, not usage)

| Limit | Value | Where |
|---|---|---|
| Ingest requests per API key | 600 a minute (`ingest` scope); `read` 120 a minute | `src/app/api-scopes.ts` (D-17) |
| Events per ingest request | 1 to 500 | `MAX_BATCH`, `src/lib/holdout/ingest.ts` (D-17) |
| Event timestamps accepted | up to 5 minutes in the future, up to 7 days old | `FUTURE_SKEW_MS`, `MAX_AGE_MS`, same file (D-26) |
| Demo shop relay (`/collect`) | 64 KB and 50 events per request | `MAX_BODY_BYTES`, `MAX_EVENTS`, `demo-site/app.ts` (D-38) |
| Server SDK exposure memory | 100,000 (experiment, unit) pairs per process, then cleared | `SEEN_LIMIT`, `src/sdk/server.ts` (D-37) |
| Experiment design | 2 to 4 variants, each at least 1%; up to 5 guardrails | `LIMITS`, `src/lib/holdout/plan.ts` (D-25) |
| Demo orgs' AI spend cap (template) | $1.00 a month, so the refusal path can be shown; unused by Holdout | `scripts/seed-demo.ts` |

## Not measured

- **Hosting and database:** no host is chosen and nothing is priced.
- **Storage growth:** exposures and conversions grow with traffic; no volume was estimated. Exports skip them (D-22).
- **Readout compute at scale:** each page view rebuilds the daily looks with two grouped SQL queries (D-28); the list
  computes one readout per experiment (D-44). Neither was timed at real volumes.
- **Cost per experiment or per event:** not measured, and not estimated.

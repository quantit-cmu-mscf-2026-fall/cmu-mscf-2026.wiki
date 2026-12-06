# Audits and known issues

Cal's audits of the pipeline, and the bugs they found, updated 2026-12-05. Read this with every results page: several early numbers changed when these bugs were fixed.

**Short version:**

- The one gate survivor before the fixes (v7, `-rank(close)`) came from a look-ahead in split-adjusted prices.
- Four data and accounting fixes followed. Apart from the split look-ahead, they change results little.
- Some older numbers (v2-v4, the cost battery) were never re-scored. Their 0-survivor outcomes stand, but their Sharpe values are pre-fix.

## Bugs and leaks found

| Issue | Effect | Status |
|---|---|---|
| **Split factor anchored to 2025.** Prices were divided by a cumulative split factor that included future splits. | v7's only survivor, `-rank(close)`, went from net Sharpe 0.87 (p 0.0003) to -0.10 on the price observable that day. The future-split factor alone earns 1.63; about 30% of the survivor's Sharpe came from 2021-25 splits. On the v1 re-score, the top-20 gross Sharpe fell from 1.37 to 0.51 from this fix alone. | fixed |
| **Universe-mask look-ahead.** Index membership known before the date it applied. | small | fixed in the main code; still present in the frozen holdout code |
| **Costs between rebalances.** The book drifts between rebalances, and costs were charged as if it didn't. | small | fixed |
| **Risk-free financing.** Counted twice, and earned on cash. | small | fixed |
| **Row-blanking bug** in one re-score build: 287 of 970 variants blank. | read the patched numbers | fixed |
| **Stage-3 "k charged twice".** | not a bug: the adjustment corrects for choosing the best variant in a family | closed |
| **Trial count resets per run** (pipeline default). | undercounts trials across repeated runs | our runs count trials in one ledger per study |
| **GARCH fallbacks** | | open |

Re-scoring v7 with all four data and accounting fixes gives 0 of 271 families passing; the best family is gross profitability × size, at p 0.008 and net 0.62. The median net Sharpe moves from 0.032 to 0.027, so apart from the split look-ahead the fixes change little.

## Component audit (10 read-only audits)

The ten audits covered data, ideas, sizing, combination, validation, benchmarks, history, code against the papers, defaults, and what works. They found 7 bugs or leaks (in the table above).

What most limits the Sharpe ratio:

- an S&P 500-only universe;
- testing single signals instead of one canonical combination;
- a gate that needs t of about 3.5-4.1 to pass.

The top recommendation was one registered, cost-aware combination. That became v10 (combination over the library against the JKP book) and v11 (the wide and all-CRSP universes, nonlinear models).

## Pipeline audit (code read)

Ranked findings:

- the universe-mask look-ahead;
- split anchoring;
- an example config whose dates sat inside the search window;
- the program route testing raw return instead of alpha;
- the trial count resetting per run.

This audit only read the code; the size of each effect on real data was measured in the re-scores above.

## Adaptive-search risks

Five statistical risks of an LLM that searches with feedback, with remedies from the literature:

1. Adaptive generation makes the stage-1 p-value optimistic.
2. The registered thresholds were calibrated on a different generator.
3. Split anchoring in the evaluation panel (the look-ahead above).
4. Whether the placebo is a valid end-to-end null for a pipeline with an LLM in the loop.
5. Family drift, and a judge that doesn't bind.

Ranked remedies: rebase splits first, then measure how big the adaptive problem actually is. The stage-3 recalibration on the real run's structure, the 10-seed placebo comparisons and the family-crowding penalty followed from this list.

## Not re-scored after the fixes

| Results | Why it matters |
|---|---|
| v2, v3 and v4 scores; the cost battery | Sharpe values are pre-fix; the 0-survivor outcomes stand |
| Positive control | pre-fix; not re-run |
| Baskets on 1996-2020 | inflated pre-2003 costs; superseded by the 2003-2020 version |

The registered v10 test (2026-11-28) supersedes the earlier combination results, gate verdicts and headline claims about the agent's alpha.

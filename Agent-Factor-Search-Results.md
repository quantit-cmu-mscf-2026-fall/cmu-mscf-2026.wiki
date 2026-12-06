# Agent factor search: results, v1 to v11

Cal's results for the agent factor-search runs, updated 2026-12-04. **Short version: no run found net alpha that survives multiple-testing control.** Code and raw outputs are not in this repo; this page has the numbers only.

## Setup

- **Data:** CRSP daily, point in time. Study window 2003-08 to 2020-12; 2021-2025 is the holdout.
- **Costs:** CRSP closing quoted half spread plus Kyle-Obizhaeva impact; netted stock-level books, with borrow fees on shorts.
- **Benchmark (v10, v11):** the same construction applied to Jensen-Kelly-Pedersen characteristics. Alpha is net alpha over that book.
- **Preregistered** (v9 onward): every test, threshold and setting was fixed before the run, and each run was logged before its result was read.

## Searches (v1 to v9): agent proposes formulas from papers, then the 4-stage gate

| Run | Scope | Families | Passed the gate |
|---|---|---|---|
| v1 (re-scored) | original run, 1990-2020 | 15 | 0 |
| v2 / v3 / v4 | 10 / 50 / 50 papers | 23 / 92 / 99 | 0 / 0 / 0 |
| v5 | 45 accounting papers | 70 | 0 |
| v7 | 136 papers, 13 JKP themes | 271 | 1, a look-ahead artifact (split factor anchored to 2025); 0 after the fix |
| v8a | v7 papers on fixed code | 272 | 0 (best p 0.001, gross profitability minus size) |
| v9 | v8a plus new data fields | 306 | 0 (best p 0.0009) |
| v9 multifactor | 6 combination rules | 6 | 0 (best: equal-weight basket, net Sharpe 0.32, t 1.34) |

The gate's power is low: a true net Sharpe of 0.8 was detected 19% of the time at 6 families and about 0% at 72. On cross-section-permuted placebo data it passes nothing (0 of 101 families).

## v10: combine the library into one book and test alpha over the JKP book

| Universe | Rule | Alpha per year | t | Holm p |
|---|---|---|---|---|
| S&P 500 | EQ (IC-SHRINK and OPT fell back to EQ) | +0.53% | 0.32 | 1.00 |
| Wide (about 1,800 stocks) | EQ / IC-SHRINK / OPT | -1.66% / -1.52% / -1.66% | -1.46 / -1.39 / -1.46 | 1.00 |

Single signals: 0 of 69 (S&P) and 0 of 68 (wide) survive Romano-Wolf.

## v11: nonlinear models, three universes, 17 tests, FDR at q = 0.05

Romano-Shaikh-Wolf (2008) bootstrap step-down FDR, B = 47,519. The size check passed all 9 block and scale choices (realised FDR 5.5-5.9% at a 5% target). **0 of 17 rejected.**

| Universe | Test | Alpha per year | t |
|---|---|---|---|
| S&P 500 | GBRT | +1.97% | 2.31 |
| S&P 500 | NN3 | +1.49% | 1.68 |
| S&P 500 | RF | +0.64% | 0.75 |
| S&P 500 | blend EQ / ERC | +1.03% / +1.29% | 0.87 / 1.17 |
| Wide | GBRT | +1.07% | 2.19 |
| Wide | RF / NN3 | +0.43% / -0.36% | 0.83 / -0.71 |
| Wide | blend EQ / ERC | -0.09% / +0.05% | -0.18 / 0.11 |
| All CRSP (incl. micro) | EQ / IC-SHRINK | -0.17% / -0.27% | -0.93 / -1.41 |
| All CRSP | GBRT / RF / NN3 | +0.13% / +0.06% / +0.07% | 0.60 / 0.28 / 0.39 |
| All CRSP | blend EQ / ERC | -0.13% / -0.16% | -0.70 / -0.90 |

- Single signals on all CRSP: 0 of 53 survive.
- Re-testing v10 under the same FDR rule gives no rejections.
- The deflated Sharpe ratio of the best test (S&P GBRT, Sharpe 0.67) is 0.87. It is reported only.
- The all-CRSP tests could detect about 0.6-0.7% a year of alpha at 80% power, so the null there is fairly tight.

**Caveat on GBRT.** The leak check reruns the ML pipeline on returns shuffled across stocks, 20 times. GBRT still earned a positive score on that shuffled data (mean t 0.36, p 0.030), which fails the registered check; RF and NN3 passed. The run went ahead anyway. The two strongest v11 numbers, GBRT in S&P and wide, are therefore the least trustworthy.

## Notes

- The 2021-2025 holdout was opened once (2026-11-20) for two v5/v7 strategies, so it is no longer a clean final test.
- v11's side versions (other trading engines, portfolio sizes, cost scalings) are run after the main result and are reported without inference.

## More results

- [[Validation and Gate Tests|Validation-and-Gate-Tests]]: placebo runs, gate calibration and power, reproducing the literature, the JKP characteristics through the gate, the holdout look.
- [[Strategy Construction and Costs|Strategy-Construction-and-Costs]]: costs before and after 2003, trading controls, combiners, themes and regime overlays, allocation, what the books hold.
- [[Agent Behaviour|Agent-Behaviour]]: the judge, search bias, decay after publication, steering the search, near-miss dedup, the AI-only benchmark.
- [[Papers and Tagging|Papers-and-Tagging]]: paper sets, Jev vs Haiku tagging, alpha-first screening.
- [[Audits and Known Issues|Audits-and-Known-Issues]]: the bugs found and fixed, and which older numbers were never re-scored.

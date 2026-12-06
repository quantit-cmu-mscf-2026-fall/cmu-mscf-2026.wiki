# Validation and gate tests

Cal's tests of the 4-stage validation gate, updated 2026-12-05. These pages carry the numbers behind the short version on [[Agent Factor Search Results|Agent-Factor-Search-Results]]: they show whether the gate's "nothing found" means the search found nothing, or means the gate could not have seen it.

**Short version:** the gate passes almost nothing on noise, as it should. It also has little power at the sizes we search: a strategy with a true net Sharpe of 0.8 is found about 1 time in 5 when there are 6 families, and almost never when there are 72.

Net Sharpe is annualised and after costs unless stated. Stages 1-3 use the search period (to 2020-12-31). Stage 4 is the 2021-2025 holdout.

## Does the gate pass noise?

The returns are scored on a placebo panel: each day the stocks' returns are shuffled across the cross-section, which removes any link between a signal and the next return.

| Test | Families | Passed | Notes |
|---|---|---|---|
| v3 placebo (50 papers) | 101 | 0 | best p 0.941; the first attempt crashed on 12 empty variants and was rerun |
| v1 re-score, 10 placebo seeds | 15 per seed | 0 in all 10 | the real run's median gross Sharpe beats the placebo in 10 of 10 seeds (gap +0.16 to +0.26) |

So the "nothing" is not a gate that always says no: real formulas do score better than noise, just not by enough to pass.

## Gate calibration (synthetic worlds)

**Calibration on the real run's shape (400 seeds, target FDR 0.10).** Every rule with q1 from 0.05 to 0.3 and q4 from 0.1 to 0.5 keeps the worst-case FDR at or below 0.07. Mean power is 0.65 to 0.87; the baseline q = 0.05 has power 0.87.

**Stage-3 alpha threshold.** The calibration uses 200 synthetic worlds per scenario, built from v7's real structure:

- 271 families, mean 3.6 variants each;
- within-family correlation 0.75, across families 0.03;
- median R² on FF5 + momentum of 0.40;
- fat-tailed residuals.

| Choice | Value |
|---|---|
| alpha3 chosen | 0.01 (was 0.05); q1 0.10 and q4 0.50 unchanged |
| Why | the only value whose worst-case end-to-end FDR stays under 0.08 (16 of 200 null worlds had a false acceptance) |
| Cost in power | small: 0.140 vs 0.162 at a planted Sharpe of 0.5, 0.783 vs 0.787 at 1.0 |

Caveat: the 90% interval on the null FDR is roughly 0.05-0.11, so the 0.02 safety margin cannot be shown to hold.

## How much power does the gate have?

| Test | Result |
|---|---|
| Battery-2 N2 (planted signal, 20 seeds per cell) | Detection 19% at a true net Sharpe of 0.8 with 6 families; 0% with 72 families. Fails its registered pass rule. |
| Battery-2 N1 (pure noise) | Passes in 2003-2020 (KS p 0.31). |
| Positive control: textbook factors, S&P 500, 1990-2020 | 12-1 momentum gross Sharpe 0.10 (t 0.49), net -0.04: fails stage 1 at 2, 6 and 72 families. Size net 0.28 and reversal net -0.32 also fail. Only gross daily sector-neutral reversal (1.24) passes. |

The gate can say yes: sector-neutral reversal passes even among 92 families. But momentum is too weak in large caps over this period to serve as a positive control. Weak results are therefore not strong evidence that there is no signal.

## Does the pipeline reproduce the literature?

| Test | Question | Result |
|---|---|---|
| Battery-1 V | Do we reproduce published factor series? | Passes in 2003-2020. Fails as registered in 1990-2020 (3 of 5 series); the 2 failures are all-stock series against our S&P 500 deciles. |
| Battery-1 C | How strong are hand-built canonical signals here? | Weak: median gross Sharpe 0.17 (1990-2020), -0.06 (2003-2020). |
| Battery-1 F | Is the agent's factor faithful to its paper? | 36% of papers have a faithful factor; faithfulness is unrelated to return. |
| Battery-2 X | Published signals (22 mapped Chen-Zimmermann signals) in large caps | Median long-short Sharpe 0.05 in 2003-2020; 0 of 22 significant. |
| Battery-3 | Does better construction (rank weights, beta-neutral) rescue canonical signals? | No. Median change +0.01 gross Sharpe (the bar was +0.10). Only the low-risk subset improves on alpha (0.02 to 0.16, none with t > 2). |
| Arm P | Does giving the agent full paper text and a "replicate" mode help? | Barely. Max correlation with the canonical signal rises from 0.70 to 0.90, but median gross Sharpe stays negative (-0.11 vs canonical 0.08). |

## JKP characteristics through the same gate

There are 153 Jensen-Kelly-Pedersen characteristics, each signed by its published direction, plus customer momentum. All are run through the same S&P 500 evaluation (2003-2020) and stages 1-3 of the gate.

- Net Sharpe across the 153: median 0.09, p95 0.40, max 0.88; 60% positive.
- By theme, the best median net Sharpe is in short-term reversal and quality (0.32 each). The worst themes are momentum (-0.11), seasonality, debt issuance and profit growth (-0.17).
- **One survivor:** `seas_6_10na` (return seasonality, years 6-10; Heston and Sadka 2008), net Sharpe 0.88, stage-3 alpha t 4.4.
  - It correlates +0.52 with dividend yield and +0.35 with 60-month beta, so it looks like a defensive low-risk tilt rather than a seasonality effect.
  - It would not survive a BY correction (0.43).
  - It has not been through a holdout. Treat it as a candidate, not a finding.

## Holdout (2021-2025), opened once on 2026-11-20

| Strategy | In-sample net Sharpe | Holdout net Sharpe | Holdout t |
|---|---|---|---|
| THEME-MOM-VM (v7, all families) | 0.61 | 0.70 | 1.31 |
| VM-GARCH (v5) | 0.60 | 0.07 | 0.15 |
| Equal mix of 13 JKP themes (reference) | | 0.75 | |

**Second look (after the fact, not a gate test).** We scored every individual strategy on 2021-2025:

- Median net Sharpe was 0.12 for v7's 970 strategies (0.03 in sample) and 0.10 for v5's 274 (0.06 in sample).
- In-sample rank did not predict holdout rank: the rank correlation is -0.17 for v7 and -0.28 for v5.
- Only breadth held up.

Caveat: the frozen holdout code still has the universe-mask look-ahead (see [[Audits and Known Issues|Audits-and-Known-Issues]]). With the holdout opened, there is no untouched out-of-sample period left.

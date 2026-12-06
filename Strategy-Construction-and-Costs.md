# Strategy construction and costs

Cal's tests of how strategies are built and traded, updated 2026-12-05: costs, trading controls, combining signals, regime overlays and allocation. These are the studies that came before the registered v10 and v11 tests on [[Agent Factor Search Results|Agent-Factor-Search-Results]].

**Short version:** pre-2003 costs were mostly a data artifact, which is why the study window starts in 2003. No way of combining or timing the agent's signals produced a strategy that survives multiple-testing control. The v10 registered test superseded these as statements about the agent's alpha; the numbers below are kept because they show what was tried and how large the effects were.

Net Sharpe is annualised and after half-spread costs unless stated. "DSR" is the deflated Sharpe ratio over the number of rules tried.

## Costs

**Are the 1990s costs real?** Mostly not:

- CRSP NYSE quotes are bad until mid-2003, and the true S&P 500 half-spread in the 1990s was 8-20 bp, not the 40-50 bp the quotes imply.
- Starting in 2003 lifts the median variant's net Sharpe from -0.31 to -0.12.
- The Corwin-Schultz, Abdi-Ranaldo and Roll spread estimators are not credible for S&P 500 stocks.

**Trading controls.** We ran 44 combinations (4 signals × 11 controls, 1990-2020):

| Control | Median net Sharpe gain vs a plain 21-day hold |
|---|---|
| Partial trading at 25% | +0.11 (helped all 4 signals; turnover down 55-80%) |
| Bands, smoothing | +0.03 to +0.07 |
| Staggering | about 0 |
| Hold 63 days | helped reversal only |

Weak signals are not rescued: momentum ends at net 0.03 and reversal at 0.00. Caveat: this ran on the inflated pre-2003 costs, so the gains are probably overstated, and it was never re-run on 2003-2020.

## Combining signals

| Test | Universe / families | Result |
|---|---|---|
| Multifactor basket (registered) | 99 v4 families | net Sharpe 0.16 (t 0.66) |
| IC-weighted composite signal | v4 | best net -0.12; gate p 0.78 |
| Four combiners: PPP-TC, ENET, RPPCA, THRESH | v4 | net 0.09, -0.16, -0.48, -0.21; none beats the best single family (0.61); 0 of 103 pass |
| PPP-TC | v5 families | net 0.05 (t 0.23), rank 43 of 71, DSR 0.13 |
| Baskets: literature, all families, positive-Sharpe families | v3, 2003-2020 | in-sample only; no literature basket has alpha after FF5 + momentum |
| v9 multifactor, 6 registered rules | 306 v9 families | 0 of 6 pass; best equal-weight basket net 0.32 (t 1.34, DSR 0.10) |

## Themes and timing

| Test | Result |
|---|---|
| Theme grouping on v5 (equal, inverse-vol, momentum and volatility conditions) | Equal 0.21, theme book 0.05, momentum + volatility conditions together 0.65 (p 0.018; best single family 0.40). 0 of 71 pass BH; DSR over 23 rules 0.51. A lead, not a finding: it was chosen on the same years. |
| THEME-MOM-VM on v7 | All families 0.61 (p 0.013). Papers outside the design set only: 0.19 (p 0.22). DSR over 25 rules 0.49. |
| THEME-MOM-VM on published JKP themes | Large caps 2003-2020: 0.38 vs 0.35 for an equal mix (p 0.41). Mega caps: 0.16 vs 0.51. DSR at most 0.14 over 28 rules. |
| Regime overlays (volatility scaling, bear-market gate) on v5 | Volatility scaling lifts the 5 best families (to 0.76 at most), mostly in 2008-09. 0 of 71 pass; DSR 0.02-0.70 over 15 rules. |
| Dynamic-volatility combination rules on v5 | Rules at 0.60 and 0.54, optimiser 0.39, best single 0.40; ranked 5th, 15th and 5th of 71; none pass. DSR about 0.43 over 18 rules. |

THEME-MOM-VM is the one rule that went to the holdout (net 0.70, t 1.31; see [[Validation and Gate Tests|Validation-and-Gate-Tests]]).

## Allocation

**Decay-aware allocator (registered).** The allocator combines a pooled prior, an age slope and a capped update from each sleeve's own returns, with mean-variance sizing at 5% volatility and a gross cap of 2. We compared it with holding 19 canonical sleeves equally, net, 2005-2020:

- Net Sharpe 0.10, against 0.08 for holding everything: a difference of +0.02 (lower bound -0.24, p 0.32).
- Simpler variants: pooled level only 0.18; age cutoff 0.14.
- None of the four registered decision rules is met; DSR 0.02 over 34 rules.
- The gross cap binds on 25-89% of days.

**v9 multi-strategy.** We allocated across three S&P 500 books (the v9 basket, the v8a basket and a JKP 13-theme mix) using equal weight, equal risk contribution and the allocator, at 10% volatility:

- The mixes reach net Sharpe 0.34-0.35, against 0.42 for the JKP book alone under the same overlay.
- The gaps are not significant, and DSR is at most 0.13.
- A long-only S&P tilt of the mix gives an information ratio of 0.15 net.

## What the books hold

The two holdout candidates hold about 850-900 names, 360-490 a side, with the top name at 0.1-0.2%:

- Their real gross exposure is 0.28 and 0.30, not 1.0: about 14 cents long and 14 cents short per dollar, at about 1% volatility.
- THEME-MOM-VM's exposure comes from about 5 themes (88% of gross).
- Leverage tables must scale by this actual gross, not by 1.0.

These are the reasons v10 and v11 use netted stock-level books with a volatility target, instead of averages of sleeve returns.

## Background

- **Market regime literature.** The review recommends trailing 126-day volatility and the Daniel-Moskowitz "panic state" as regime variables.
- **Leverage scenarios (for slides).** Net returns scaled by leverage from 1 to 20, using actual gross. They leave out cash interest, borrow and price impact.

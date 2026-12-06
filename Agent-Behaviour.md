# Agent behaviour

Cal's studies of how the LLM agent searches, updated 2026-12-05: what it proposes, how well its own checks work, whether its ideas decay, and whether its search can be steered. Results of the searches themselves are on [[Agent Factor Search Results|Agent-Factor-Search-Results]].

**Short version:**

- The AI checks inside the pipeline are not enforced by code.
- When the agent refines, it drifts toward price-level formulas, which leaned on a look-ahead bug in the old data.
- A family-crowding penalty is the one search control that clearly reduces concentration without starving the search.
- Ideas lose about half their gross Sharpe after publication, but most of that drop looks like an era effect.

## Which AI decisions does no code check?

This was a read-only analysis of stages 3-5. The alignment judge, the direction check and the falsifier checks are all advisory: the judge is switched off as a filter.

- 44% of v7's seed formulas fail the judge, and 47 of them point the wrong way.
- In v3, 79% of refined children fail it, and 38% point the wrong way.
- The proposed fix is machine-checkable contracts: fields, direction and horizon declared up front and checked against the formula.

## How good is the alignment judge?

The test set is 60 real formulas plus constructed items built to fail. Each built-to-fail item has the wrong variables, the opposite direction or the wrong horizon.

| Judge | False passes: variables | direction | horizon | Good formulas wrongly flagged |
|---|---|---|---|---|
| Sonnet | 0 / 57 | 0 / 60 | 2 / 55 | 26 / 60 |
| Haiku | 3 / 57 | 0 / 60 | 3 / 55 | 32 / 60 |
| Jev tag model | 4 / 57 | | | 40 / 60 |

Sonnet catches 231 of 232 bad items but is too strict on good ones. The 60 hand labels that would settle the good-formula column are still pending.

## Does the agent bias its search?

This compares the v1 run's refined children with its seed formulas:

- Children are 85% "combination" formulas, against 51% of seeds (p 0.012).
- 93% of children use a price-level term, against 4% of seeds.
- Price-level factors lose a median 0.55 net Sharpe once the split look-ahead is fixed. So the refinement step was, in effect, finding the bug.

The counts are small, so read this as indicative.

## Do strategies decay?

| Study | Result |
|---|---|
| v1 families, calendar trend | Median slope +0.39 Sharpe per decade; 0 of 15 significantly negative. 10 of 11 dated families did better after publication (net, confounded by falling costs). |
| All 555 families, from each paper's publication date (gross, 1990-2020) | Gross Sharpe falls about 45% after publication: 0.20 before vs 0.11 after, 467 paired families (CI -0.14 to -0.04); about 0 at 15+ years. |
| Same, with placebo publication dates and year fixed effects | No decay beyond the era: the post-publication coefficient is +0.04 (CI -0.06 to +0.13); the real drop of -0.09 is no larger than the placebo drop of -0.12 (p 0.83). |
| Retirement rule | The monitor's retire rule would have retired 22% of adopted families, after a median 1.6 years. Retirements cluster in common drawdowns (2000-01, 2008-09, 2020). |

The plain before-and-after drop looks like the McLean-Pontiff result, but once calendar years are controlled for, it is not distinguishable from an era effect.

## Can the search be steered? (offline, synthetic)

Both studies use synthetic panels: one with a planted factor and one pure noise. A random editor stands in for the LLM, so they cost no model calls. There are 20 seeds per arm and a budget of 300 scored formulas.

**Regularisation.**

- A family-crowding penalty meets all three registered criteria. Concentration (HHI) falls to 0.11-0.14 from 0.98-1.00, and noise formulas admitted fall to 29-38 from 61.
- A complexity penalty alone shrinks formulas but does not reduce concentration.
- Hard family caps stop runs early (40-160 of 300 evaluations), so they cannot be compared at equal budget.
- A motif guard removes the 449 mismatched children that a drifting editor admits.
- The planted factor is almost never fully recovered (0-2 runs per arm).

**Pruning drafts before scoring.**

- Deterministic pruning (near-duplicates, complexity, crowded families) drops 93.5% of drafts.
- Correlation with the planted factor: +0.06 [-0.04, +0.16] against no pruning, and +0.04 [-0.07, +0.14] against random pruning at the same rate. There is no detectable difference.
- It does cut noise admissions (-13.6 [-23.6, -3.7] against random pruning) and concentration (HHI 0.41-0.46 against 0.80-0.83 random), mostly through the crowded-family rule.

**Settings used in the live runs.** v8a and v9 use a family-crowding penalty (λ = 3) with Sonnet as a record-only judge. Their deepen step spread over 20 families, with an HHI of 0.05.

## How many distinct near-misses are there?

Across v2-v7, 56 families with p < 0.10 collapse to 29 distinct ideas, against about 26.5 expected by chance. At p < 0.05 there are 18, against about 13 expected; at p < 0.01, 2, against 2.7-5.6 expected. The best near-miss is gross profitability (p 0.008), which also led v8a.

## AI-only benchmark

What does human paper selection add? The same pipeline, gate and model budget were run on four inputs, over 2003-2020 on the S&P 500. Edge is an arm's median variant gross Sharpe minus its median on 10 placebo panels.

| Arm | Variants / families | Edge (90% interval) | Median net Sharpe | Near-miss ideas, p < 0.10 (chance) | Cost |
|---|---|---|---|---|---|
| Human-chosen papers (126) | 1,023 / 262 | 0.089 (0.043 to 0.129) | 0.065 | 24 (13.1) | $37 |
| AI-chosen papers (136) | 901 / 241 | 0.054 (0.012 to 0.089) | 0.028 | 10 (13.3) | $20 |
| No papers (136 "own knowledge" slots) | 301 / 153 | 0.043 (0.038 to 0.064) | 0.068 | 1 (2.2) | $18 |
| 19 canonical signals | 19 / 19 | -0.010 (-0.102 to 0.144) | 0.016 | 1 (1.5) | none |

- Human minus AI-chosen papers: Edge +0.035 (90% interval -0.027 to 0.094).
- Human minus no papers: Edge +0.046 (90% interval -0.010 to 0.084).
- No family passed the gate in any arm, or in the pooled gate over all four (0 of 241 families, 4,495 trials).
- The human and AI-chosen arms produced about the same number of distinct ideas (131 and 133). The no-papers arm produced 22.
- Notes:
  - The no-papers arm hit its call cap partway through, and its deepen step got no calls.
  - The canonical signals did not exactly reproduce an earlier battery's series.
  - 42 of the AI-chosen papers had only a title and date.

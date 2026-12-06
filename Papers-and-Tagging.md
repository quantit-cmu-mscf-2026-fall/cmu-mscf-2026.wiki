# Papers and tagging

Cal's work on choosing and tagging the papers the agent reads, updated 2026-12-05.

**Short version:**

- The paper sets cover all 13 JKP themes.
- Jev, tuned on Sonnet's labels, tags papers better than Haiku does. Its relevance ranking is a little worse.
- Neither has been checked against human labels yet.

## Paper sets

| Set | Papers | Notes |
|---|---|---|
| v2 | 10 | first search |
| v3 / v4 | 50 | same papers; v4 moves the window to 2003-2020 |
| v5 | 45 (next set) | 28 accounting papers, full text and fundamentals; 35 of 45 gave families |
| v7 / v8a | 136 | 43 new; all 13 JKP themes covered |
| v9 | 145 | v8a's 136 plus 9 abstract-only papers |

## Jev vs Haiku (paper screening)

Jev is TypeSafe AI's decision model: it takes an input and a fixed set of options, and returns calibrated probabilities.

| Study | Relevance (Spearman) | Tag macro-F1 | Notes |
|---|---|---|---|
| Trial, 153 papers, Jev vs Haiku | 0.78 | 0.48 (0.60 with tuned thresholds) | weakest tags: leakage 0.00, hypothesis generation 0.11 |
| Sonnet as teacher: tuned on 300 papers, tested on 299 | Jev vs Sonnet 0.78 (Haiku 0.88) | tuned Jev 0.66; raw Jev 0.51; Haiku 0.56 | Sonnet is not ground truth |
| Full run: refit on all 599, tag everything | | | all papers tagged; 100 hand labels needed |

So tuning Jev on a stronger model's labels lifts its tagging past Haiku's, but Haiku still ranks relevance more like Sonnet does. The 100 hand labels are what would tell us which is actually right.

## Alpha-first screening

The screen scores papers on two axes:

- **Alpha content:** does the paper report testable return predictability?
- **Methods relevance:** validation, construction or agent methods.

Each paper also gets a type label: alpha finding, replication or meta-study, method (validation / construction / agent), survey, or other.

The AI-only benchmark's AI-chosen arm uses this screen. It takes the top 136 papers by alpha score, restricted to alpha findings and replication studies published by 2020.

## Published-factor list

There is a dated list of published factors (paper and publication year), used for the post-publication decay split on [[Agent Behaviour|Agent-Behaviour]].

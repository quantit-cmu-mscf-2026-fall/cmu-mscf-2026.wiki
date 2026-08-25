# Academic references

Published work only. Everything here is freely available or reachable through
the CMU library.

This page is the **wide** list: the literature around what we are attempting,
organised by the question it answers. The repository's
[`docs/reading_list.md`](../blob/main/docs/reading_list.md) is the **narrow**
one — the core multiple-testing and validation papers, four of them marked
`[start here]`. If you are in week 1, read that one first and come back here
when a specific question comes up.

Nothing on this page is assigned. It is a map of where the frontier is, so that
when you decide what to try, you are deciding against the literature rather
than against nothing.

**This page is yours to edit.** Add what you find, delete what turned out not to
be worth the time, and leave a note saying which. A reading list that only ever
grows is a list nobody has actually used. The weekly paper round is where new
work enters the project — if a paper survived a round, it belongs here with a
line about what came of it.

Years below are the first public release (arXiv v1 where that came first), with
the peer-reviewed venue named after it when the two differ.

arXiv, ACL Anthology, PLOS and the blog posts open directly. The journal DOIs
and SSRN links go through publisher paywalls — reach them through the CMU
library proxy, and check SSRN or the authors' pages for working-paper versions
when you just want to read the argument.

## Harnessing: building the thing that does the research

The gap between "the model can do this" and "this runs unattended for six hours
and produces something you would defend" is engineering, and most of it is
about what the model can see and what it is allowed to touch.

**[start here]** Anthropic, *Building effective agents* (2024) —
[engineering blog](https://www.anthropic.com/engineering/building-effective-agents).
The workflows-versus-agents distinction, and an honest account of when the
simple thing is better. Read before you build a multi-agent anything.

**[start here]** Anthropic, *Effective context engineering for AI agents* (2025)
— [engineering blog](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents).
Context as a finite budget you spend rather than a box you fill. This is the
constraint that decides whether a long research session degrades.

Anthropic, *Writing effective tools for AI agents — using AI agents* (2025) —
[engineering blog](https://www.anthropic.com/engineering/writing-tools-for-agents).
Tool descriptions are a contract with a non-deterministic caller. Applies
directly to whatever you wrap around your data loaders.

Anthropic, *Best practices for Claude Code* —
[docs](https://code.claude.com/docs/en/best-practices). Verification loops,
`CLAUDE.md`, subagents, context management. The daily-driver version of
everything above. (Living document; the older engineering-blog URL now
redirects here.)

Anthropic, *Introducing the Model Context Protocol* (2024) —
[announcement](https://www.anthropic.com/news/model-context-protocol),
[specification](https://modelcontextprotocol.io/specification/2025-06-18). The
open standard for connecting agents to data and tools, now adopted across
vendors. Worth knowing if you extend your harness beyond what ships with it.

Schick et al., *Toolformer: Language Models Can Teach Themselves to Use Tools*
(2023; NeurIPS 2023) —
[arXiv:2302.04761](https://arxiv.org/abs/2302.04761). The research foundation
under tool use: learning *when* to call something, not just how.

Yao et al., *Tree of Thoughts* (2023; NeurIPS 2023) —
[arXiv:2305.10601](https://arxiv.org/abs/2305.10601). Search over reasoning
branches with backtracking. Read next to the ReAct/Reflexion pair in
`docs/reading_list.md`.

## Evaluating agents (including your own)

You will build something that produces candidate signals. Deciding whether it
got better this week is a measurement problem, and it is the same measurement
problem as the rest of the project.

**[start here]** Miller, *Adding Error Bars to Evals* (2024) —
[arXiv:2411.00640](https://arxiv.org/abs/2411.00640). An eval is an experiment,
so it gets standard errors, clustering, and paired comparisons. The statistics
are ones you already know; the point is that nobody applies them here.

**[start here]** Kapoor et al., *AI Agents That Matter* (2024) —
[arXiv:2407.01502](https://arxiv.org/abs/2407.01502). Agent benchmarks
routinely report accuracy without cost, and overfit to their own holdouts. The
critique transfers to agentic backtests almost line for line.

Zheng et al., *Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena* (2023;
NeurIPS 2023 D&B) —
[arXiv:2306.05685](https://arxiv.org/abs/2306.05685). If you automate grading,
read this first: position bias, verbosity bias, self-enhancement bias are
measured, not hypothetical.

Sainz et al., *NLP Evaluation in trouble: On the Need to Measure LLM Data
Contamination for each Benchmark* (2023; Findings of EMNLP 2023) —
[ACL Anthology](https://aclanthology.org/2023.findings-emnlp.722/). Benchmark
leakage inflates scores. The structural analogue of backtest overfitting, and a
live concern when a model may have seen your evaluation window.

Jimenez et al., *SWE-bench* (2023; ICLR 2024) —
[arXiv:2310.06770](https://arxiv.org/abs/2310.06770). How a realistic agent
benchmark gets constructed, which is useful mostly as a template for building
your own honest one.

## Prompting: the part that looks trivial and is not

Your agent's output is a function of the prompt, and that function is less
stable than it looks. These are the papers that quantify how unstable — read at
least the first two before you trust any number that came out of a prompt.

**[start here]** Sclar et al., *Quantifying Language Models' Sensitivity to
Spurious Features in Prompt Design* (2023; ICLR 2024) —
[arXiv:2310.11324](https://arxiv.org/abs/2310.11324). Formatting choices that
carry no meaning — a colon, a newline, the order of two fields — move accuracy
by up to 76 points. If a prompt change moves your backtest, this is the first
alternative explanation to rule out.

**[start here]** Lu et al., *Fantastically Ordered Prompts and Where to Find
Them* (2021; ACL 2022) —
[arXiv:2104.08786](https://arxiv.org/abs/2104.08786). The order of your few-shot
examples alone spans near-state-of-the-art to random guessing. A researcher
degree of freedom you did not know you had, which means one you were not
controlling.

Wei et al., *Chain-of-Thought Prompting Elicits Reasoning in Large Language
Models* (2022; NeurIPS 2022) —
[arXiv:2201.11903](https://arxiv.org/abs/2201.11903). Intermediate steps unlock
multi-step reasoning. The origin of most of what you will do.

Kojima et al., *Large Language Models are Zero-Shot Reasoners* (2022; NeurIPS
2022) — [arXiv:2205.11916](https://arxiv.org/abs/2205.11916). One instruction
gets much of the same effect with no exemplars. Worth knowing as the cheap
baseline your elaborate scaffold has to beat.

Wang et al., *Self-Consistency Improves Chain of Thought Reasoning* (2022; ICLR
2023) — [arXiv:2203.11171](https://arxiv.org/abs/2203.11171). Sample many
reasoning paths, marginalise over them. You will recognise the variance
argument.

Brown et al., *Language Models are Few-Shot Learners* (2020; NeurIPS 2020) —
[arXiv:2005.14165](https://arxiv.org/abs/2005.14165). Where in-context learning
came from, and why prompting substitutes for fine-tuning in a research loop.

Zhou et al., *Large Language Models Are Human-Level Prompt Engineers* (2022;
ICLR 2023) — [arXiv:2211.01910](https://arxiv.org/abs/2211.01910). Treats the
instruction itself as something to search over and score. Note the implication
for trial counting: searching prompts is searching hypotheses.

Khattab et al., *DSPy: Compiling Declarative Language Model Calls into
Self-Improving Pipelines* (2023; ICLR 2024) —
[arXiv:2310.03714](https://arxiv.org/abs/2310.03714). The engineering answer to
hand-tuned prompt strings: declare the pipeline, optimise it against a metric.

Schulhoff et al., *The Prompt Report: A Systematic Survey of Prompt Engineering
Techniques* (2024) —
[arXiv:2406.06608](https://arxiv.org/abs/2406.06608). A taxonomy of 58
techniques. Use it as a map and a shared vocabulary, not as a reading
assignment.

Anthropic, *Prompt engineering overview* —
[Claude Docs](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview).
Vendor-canonical technique with interactive tutorials. A living document, so it
has no release year; check it rather than remembering it.

## Quant finance: what the field already knows about this failure

`docs/reading_list.md` covers the multiple-testing core (Harvey-Liu-Zhu,
deflated Sharpe, PBO). These are the surrounding results — how bad the
replication record is, what a signal is worth after publication, and what any
discovery has to beat.

**[start here]** Hou, Xue & Zhang, *Replicating Anomalies* (2020, Review of
Financial Studies) — [doi](https://doi.org/10.1093/rfs/hhy131). Of 452
published anomalies, roughly 65% fail to clear t > 1.96 once microcaps are
handled and portfolios are value-weighted. Two defensible methodology choices
erase most of a literature. Read it as a warning about your own defensible
choices.

**[start here]** McLean & Pontiff, *Does Academic Research Destroy Stock Return
Predictability?* (2016, Journal of Finance) —
[doi](https://doi.org/10.1111/jofi.12365). Predictability decays 26%
out-of-sample and 58% after publication. Your signal has an expiry date, and
part of it is set by whether anyone else can find it too.

Arnott, Harvey & Markowitz, *A Backtesting Protocol in the Era of Machine
Learning* (2019, Journal of Financial Data Science) —
[doi](https://doi.org/10.3905/jfds.2019.1.064). Seven rules, written for
exactly the situation where a machine proposes the strategies. The closest
thing to an operational checklist for this project.

Harvey & Liu, *Lucky Factors* (2021, Journal of Financial Economics) —
[doi](https://doi.org/10.1016/j.jfineco.2021.04.014). A bootstrap that imposes
the null across hundreds of candidate factors — the method, when your candidate
set is large and correlated.

Chen & Zimmermann, *Open Source Cross-Sectional Asset Pricing* (2022, Critical
Finance Review) — [doi](https://doi.org/10.1561/104.00000112). Code and data for
319 published predictors. This is the OSAP dataset in `capstone/data.py`, and
it is also the baseline your discoveries have to beat: "new" means new relative
to these.

Gu, Kelly & Xiu, *Empirical Asset Pricing via Machine Learning* (2020, Review
of Financial Studies) — [doi](https://doi.org/10.1093/rfs/hhaa009). The
canonical ML-for-returns benchmark. Note where the gains come from —
interactions and nonlinearity, not a better linear model.

Kelly & Xiu, *Financial Machine Learning* (2023, Foundations and Trends in
Finance) —
[SSRN](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4501707). The survey.
Read the parts you need rather than all of it.

Israel, Kelly & Moskowitz, *Can Machines "Learn" Finance?* (2020, Journal of
Investment Management) —
[SSRN](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3624052). Finance is
a small-data, low-signal-to-noise domain. Worth reading early, because it
calibrates how much model complexity the data can actually support.

Fama & French, *A Five-Factor Asset Pricing Model* (2015, Journal of Financial
Economics) — [doi](https://doi.org/10.1016/j.jfineco.2014.10.010). The
risk-adjustment baseline. A signal that does not survive alpha against these is
a factor exposure with extra steps.

### LLMs pointed at markets

A young literature, so read it with the replication record above in mind.

Lopez-Lira & Tang, *Can ChatGPT forecast stock price movements? Return
predictability and large language models* (2026, Journal of Financial
Economics) — [doi](https://doi.org/10.1016/j.jfineco.2026.104335). LLM
sentiment scores on headlines predict returns, and the Sharpe falls from 6.54
to 1.22 as adoption rises — a measured example of an edge decaying because
others found it. The widely circulated 2023 working paper differs materially;
cite the published version.

Chen, Kelly & Xiu, *Expected Returns and Large Language Models* (2023, SSRN
working paper) —
[SSRN](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4416687). LLM news
embeddings beat bag-of-words and technical signals, with returns surviving
costs and no look-ahead. Still a working paper.

Wu et al., *BloombergGPT: A Large Language Model for Finance* (2023) —
[arXiv:2303.17564](https://arxiv.org/abs/2303.17564). The domain-tuned-model
reference point. Not peer-reviewed.

> **One to avoid.** Kim, Muhn & Nikolaev, *Financial Statement Analysis with
> Large Language Models*, is heavily cited and will come up in your searches.
> It was **withdrawn by its authors** (arXiv:2407.17866 v3, Feb 2025) after
> replication inconsistencies in the underlying data. Do not build on it. That
> a well-known paper in exactly our area did not survive replication is the
> most on-topic fact in this list.

## Autonomous research: how far others have got

This is the literature your project sits inside. Read enough of it to know what
has already been tried, so that your version is a step rather than a repeat.
These are also the natural sources for the weekly paper round.

**[start here]** Si, Hashimoto & Yang, *The Ideation-Execution Gap: Execution
Outcomes of LLM-Generated versus Human Research Ideas* (2025) —
[arXiv:2506.20803](https://arxiv.org/abs/2506.20803). Read it immediately after
the paper below. LLM-generated ideas were rated *more novel* than expert ideas
by 100+ reviewers — and then 43 experts actually executed them, and the
advantage vanished. This pair is the closest thing in the literature to our
mission statement: generating a candidate is not the same as having found
something, and only execution tells them apart.

**[start here]** Si, Yang & Hashimoto, *Can LLMs Generate Novel Research Ideas?
A Large-Scale Human Study with 100+ NLP Researchers* (2024; ICLR 2025) —
[arXiv:2409.04109](https://arxiv.org/abs/2409.04109). The first half of that
pair, and a model for how to run a controlled comparison when the thing you are
measuring is "is this idea any good".

Lu et al., *The AI Scientist: Towards Fully Automated Open-Ended Scientific
Discovery* (2024) —
[arXiv:2408.06292](https://arxiv.org/abs/2408.06292). The full idea-to-paper
loop, with a candid account of where it breaks. Yamada et al., *The AI
Scientist-v2* (2025) —
[arXiv:2504.08066](https://arxiv.org/abs/2504.08066) — removes the human
templates; reading them in order shows what actually improved.

Google Research, *Accelerating scientific breakthroughs with an AI
co-scientist* (2025) —
[blog](https://research.google/blog/accelerating-scientific-breakthroughs-with-an-ai-co-scientist/).
A generate-debate-evolve multi-agent hypothesis engine, ranked by tournament
against an objective, with wet-lab validation of the output. The companion
paper has been retitled between versions, so cite the one you actually read.

Starace et al., *PaperBench: Evaluating AI's Ability to Replicate AI Research*
(2025; OpenAI) —
[arXiv:2504.01848](https://arxiv.org/abs/2504.01848). Can an agent reproduce a
paper from scratch? Replication is where automated research meets the same wall
we do.

Wijk et al., *RE-Bench* (2024; METR; ICML 2025) —
[arXiv:2411.15114](https://arxiv.org/abs/2411.15114). Agents beat human experts
at short horizons and lose over long ones. Useful when you decide how much
autonomy to hand your own loop, and for how long.

Chan et al., *MLE-bench* (2024; OpenAI; ICLR 2025) —
[arXiv:2410.07095](https://arxiv.org/abs/2410.07095). Kaggle-derived tasks
measuring whether agents *execute* ML engineering rather than propose it.

## Why this project exists: the meta-science

Finance discovered its multiple-testing problem late and by itself. These are
the same argument from outside the field, and they are worth reading precisely
because they are not about markets — the failure mode is general, which is the
point.

**[start here]** Gelman & Loken, *The Garden of Forking Paths* (2013,
Columbia working paper) —
[PDF](https://sites.stat.columbia.edu/gelman/research/unpublished/p_hacking.pdf).
Analysis choices made *in response to the data* inflate false positives even
when nobody p-hacks and the hypothesis was fixed in advance. An agent that
adapts its search as it looks at data is a forking-paths machine, which makes
this the sharpest statement of our central risk. (The peer-reviewed sibling is
Gelman & Loken, *The Statistical Crisis in Science*, American Scientist, 2014.)

Simmons, Nelson & Simonsohn, *False-Positive Psychology* (2011, Psychological
Science) —
[journal](https://journals.sagepub.com/doi/10.1177/0956797611417632).
Researcher degrees of freedom can make anything significant. Their proposed
disclosure rules map almost line-for-line onto what a backtest protocol should
require.

Leamer, *Let's Take the Con Out of Econometrics* (1983, American Economic
Review) —
[abstract](https://ideas.repec.org/a/aea/aecrev/v73y1983i1p31-43.html). The
specification-search critique, decades before the replication crisis had a
name. The remedy — report the whole sensitivity surface, not the best point —
is still the right instinct.

Ioannidis, *Why Most Published Research Findings Are False* (2005, PLoS
Medicine) —
[journal](https://journals.plos.org/plosmedicine/article?id=10.1371%2Fjournal.pmed.0020124).
Prior odds, power, and field-wide search volume. Also listed in
`docs/reading_list.md`; it earns the repetition.


# GitHub, A to Z

> This page is the map: where things live, and which door you use for what.
> The starter repo's [`GETTING_STARTED.md`](https://github.com/quantit-cmu-mscf-2026-fall/capstone-starter/blob/main/GETTING_STARTED.md)
> is the *drill* — clone, environment, first merged PR — and
> [`CONTRIBUTING.md`](https://github.com/quantit-cmu-mscf-2026-fall/capstone-starter/blob/main/CONTRIBUTING.md)
> is the rulebook. This page does not repeat either; it tells you when to open them.

---

## A · What exists

Everything lives in one GitHub organization: **`quantit-cmu-mscf-2026-fall`**.
You are all in the **`cmu-2026`** team, which is what grants you access.

| Repo | Visibility | What it's for |
|---|---|---|
| **`capstone-starter`** | Public, MIT | The research kit: backtest engine, multiple-testing tools, synthetic data, examples, CI. Read it and reuse it; your work does not go here. |
| **`cmu-mscf-2026`** | Team | Your team's home: code by pull request, paper rounds and topics as issues, discussions, wiki. Everything you make lands here. |
| **`session-archive`** | Private | Automated capture only. You never open a PR here. |

**The wiki is on `cmu-mscf-2026`**, not on the starter. If a link takes you to an empty
wiki on `capstone-starter`, you followed a stale link — the real one is
`github.com/quantit-cmu-mscf-2026-fall/cmu-mscf-2026/wiki`.

---

## B · Get in (once, five minutes)

1. **Accept the org invitation.** It arrives by email to the address you gave us, and it
   also sits at `github.com/orgs/quantit-cmu-mscf-2026-fall/invitation`. Until you accept,
   the repos 404 for you — GitHub does not say "no permission", it says "not found". A 404
   here almost always means an unaccepted invite, not a broken link.
2. **Check you're in the team.** Open the org page → *People*. You should see yourself.
3. **Confirm you can write.** Open `cmu-mscf-2026` — if you see a *Fork* button but no
   green *Code → branch* affordances, ping in the channel. Write access is what lets you
   push a branch directly instead of forking.
4. **Turn on 2FA** if you haven't. The org requires it and you'll be locked out mid-week
   otherwise.

Then set your identity, once per machine:

```bash
git config --global user.name  "Your Name"
git config --global user.email "you@andrew.cmu.edu"
```

Use the address attached to your GitHub account, or your commits won't link to your profile
and your contribution history will look empty.

Install the GitHub CLI — it removes most of the friction in this guide:

```bash
# macOS
brew install gh
# Ubuntu / WSL
sudo apt install gh
gh auth login          # choose GitHub.com → HTTPS → login with a browser
```

---

## C · The four doors, and which one to use

This is the part people get wrong, so it's the most important table on this page.

| You want to… | Door | Needs a PR? |
|---|---|---|
| Share a paper one-pager for the weekly round | **Issue** (*Paper round* template) | **No** — post it directly |
| Propose or claim a research direction | **Issue** (*Topic* template) | **No** |
| Track a piece of work you're doing | **Issue** (*Work item* template) | **No** |
| Argue about an idea, ask an open question | **Discussion** | **No** |
| Write up notes, references, decisions | **Wiki** | **No** — edit it directly |
| **Change code** | **Pull request** | **Yes, always** |

Say the second half of that out loud: **only code goes through review.** Your writing,
your reading, your arguments and your notes are yours to publish directly. Nobody gates
them. If you find yourself waiting for permission to post a one-pager, you have misread
this table.

Why the asymmetry? Because review exists to protect one thing — the correctness of results
that other people will build on. A wiki page that turns out to be wrong costs an edit. A
backtest with lookahead in it that four people then extend costs a month.

**Onboarding issues #4–#7** are already open in the team repo. Start there; they're written
to be done in order.

---

## D · Clone and prove the environment works

Follow `GETTING_STARTED.md` in `cmu-mscf-2026` — Steps 1 through 3. In short:

```bash
gh repo clone quantit-cmu-mscf-2026-fall/cmu-mscf-2026
cd cmu-mscf-2026
# follow the setup section of README.md
pytest -m "not network"
```

If the tests pass, your environment is real. If they don't, that's your first issue to
post — with the exact error text, not a paraphrase.

Do **Step 3 (WRDS access) on day one** even though you don't need it yet. It has a lead
time measured in days, and every cohort that leaves it for week three loses week three.

---

## E · The pull-request loop, end to end

This is the whole cycle. It should take you fifteen minutes the third time you do it.

**1 · Branch.** Naming is `<your-name>/<short-topic>`:

```bash
git switch main && git pull
git switch -c cal/purged-cv
```

**2 · Make one change.** One logical change per PR, roughly under 400 changed lines. This
isn't bureaucracy — a 1,200-line PR gets a rubber-stamp review, which means it gets no
review at all, which means the bug ships. Small PRs are how you actually get caught.

**3 · New behavior ships with a test that fails without the change.** Write the test first
if you can. If the test passes before your change, it isn't testing your change.

**4 · Run what CI runs, before you push:**

```bash
ruff check . && ruff format --check . && pytest -m "not network"
```

Three commands, under five minutes. Running them locally is the difference between one
push and six.

**5 · Push and open the PR:**

```bash
git push -u origin cal/purged-cv
gh pr create --fill
```

**6 · Fill in the PR template — including the trial count.** The template asks how many
configurations you tried before this one. **That field is not optional and it is not a
formality.** It is the input to the deflated Sharpe ratio and to every multiple-testing
correction in `capstone/evaluate.py`. A Sharpe of 1.4 found on the first try and a Sharpe
of 1.4 found on the two-hundredth try are *different numbers*, and the only thing that
tells them apart is that field. If you don't know your trial count, that's the finding —
say so, and start logging with `log_run` today.

**7 · Get a review.** A rotating teammate reviews; mentors join in but do not gatekeep.
Expect a first response within one working day. If it's been longer, bump the PR in the
channel — that's not nagging, it's the process working.

**8 · Squash-merge, imperative title.** *"Add purged cross-validation splitter"*, not
*"purged cv stuff"* or *"fixes"*. Then delete the branch. The button is right there after
the merge.

---

## F · Reviewing someone else's PR

You will review as often as you're reviewed. Three things to look for, in order:

1. **Does the claim match the evidence?** If the description says "improves Sharpe", is
   the trial count in the template consistent with that claim surviving a correction?
2. **Is there lookahead?** In this codebase the guard is `to_weights(...).shift(1)` in
   `run_backtest` — positions are formed from *yesterday's* signal. Any code path that
   sidesteps that shift is the single highest-value bug you can catch.
3. **Would this be readable to you in six weeks?**

Approve when you'd be comfortable building on it. "Looks good to me" on a PR you didn't
read is worse than no review, because it creates the record of a review that never happened.

---

## G · Secrets — one rule, no exceptions

**Nothing secret enters these repositories, ever.** `capstone-starter` is public: a key
pushed there is a key published there, and rotating it afterwards does not un-publish it.

- Credentials live in environment variables locally, and in Actions secrets in CI.
- Push protection is on. **When it blocks your push, that's a save, not an obstacle.**
  Don't work around it — remove the secret, rotate it, push again.
- Same rule in the Slack channel: paste error text, not tokens; screenshots of terminals
  are fine, screenshots that include a credential are not.

---

## H · Research hygiene, as enforced by the repo

The starter repo makes a few conventions mechanical. They exist so that results are
*re-runnable*, which is the only reason anyone should believe them:

- **Fixed seeds.** Every stochastic path takes a seed and records it.
- **Parameters in files**, not typed into a shell and forgotten.
- **One command reruns any result.** If it takes a sequence of manual steps, it isn't a
  result yet.
- **Results go in the PR description**, not committed as binaries or screenshots.
- **`.py` over notebooks** for anything that another person will run. Notebooks are great
  for looking; they diff terribly and they hide execution order.
- **`log_run(...)` once per experiment, at the moment the result exists.** This is what
  makes the trial count in §E.6 auditable rather than remembered.

---

## I · Deploying a strategy (later in the semester)

There's a registry at `deploy/strategies.yml` on `main`. Getting an entry in it is how a
strategy goes live on paper.

- Entry is by PR, and the PR must link its gate report. **No gate report, no deploy.**
- Releases are tags: `deploy-YYYY.MM.DD`. The runner only ever runs a tag, never a branch —
  so what runs is always something that was explicitly cut.
- Rollback is a revert plus a new tag. Never a deleted or moved tag.

---

## J · The weekly rhythm

- **Paper round, weekly.** Each of you brings one paper on autonomous scientific research,
  as a one-pager and five minutes: ① what it claims ② if it's right, what we'd do
  differently ③ the smallest experiment that would tell. Post it as a *Paper round* issue —
  directly, no PR. Then the following week, report back on what actually happened when you
  tried it. **Including when nothing happened.** A negative result reported is worth more
  to this project than a positive result unreported.

Five minutes is a hard limit on purpose: it's too short to summarize, so it forces you to
take a position.

---

## K · Cheat sheet

```bash
gh repo clone quantit-cmu-mscf-2026-fall/cmu-mscf-2026
git switch main && git pull
git switch -c yourname/topic

ruff check . && ruff format --check . && pytest -m "not network"

git push -u origin yourname/topic
gh pr create --fill
gh pr checks          # is CI green?
gh pr view --web      # open it in the browser

gh issue list         # what's open
gh issue create       # pick a template

git stash push -m "wip: purged cv"     # park it; git stash pop to resume
git log -S"shift(1)" --oneline         # which commits touched the lookahead guard
git bisect run pytest -q tests/        # find the commit that broke the number
git worktree add ../topic -b yourname/topic
gh run view --log-failed               # read CI's first error, not its last line
```

---

## L · When you're stuck

In order, because each step costs the next person less:

1. Read the error text. All of it — the useful line is usually not the last one.
2. Search the repo's issues; someone may have hit it already.
3. Ask in the channel with the **exact** error and what you'd already tried.
4. Open a *Work item* issue if it's going to take more than a message to resolve.

Being stuck in public is the correct behavior here. The struggle is the content of this
course, and a blocker you sat on quietly for two days is two days nobody could help you.

---

## M · Beyond the basics

Week 2 covered the loop: branch, change, PR, review. These six are what separate someone who
*uses* git from someone the team can hand a broken branch to. Each has one reason it matters
for this project in particular.

### M.1 · Undo safely — there are three different "undo"s

| Situation | Command | Note |
|---|---|---|
| Uncommitted change, want it gone | `git restore <file>` · `git restore --staged <file>` | working tree · unstage |
| Committed on your branch, not pushed | `git reset --soft HEAD~1` | keeps the work, re-commit it |
| Pushed, or anyone else has it | **`git revert <sha>`** | a new commit that undoes; never rewrite shared history |
| "I lost a commit" | `git reflog` → `git switch -c rescue <sha>` | every HEAD position for ~90 days |
| Park work to look at something else | `git stash push -m "wip: purged cv"` · `git stash pop` | |

Why here: a backtest result you cannot get back is a trial you cannot count.

### M.2 · Archaeology — who changed what, and when

```bash
git log -S"shift(1)" --oneline                 # commits that added or removed a string
git blame -w -L 40,60 capstone/backtest.py     # line-level authorship, whitespace ignored
git log --follow -p -- capstone/evaluate.py    # history across renames
gh pr list --search "deflated" --state all     # the PR is where the seed and trial count live
gh pr view <n> --comments
```

When a number changes and nobody knows why, the answer is in a commit or a PR description, and it
takes two minutes to find. Start there before re-running anything.

### M.3 · Bisect — find the commit that broke the number

```bash
git bisect start
git bisect bad                         # this commit: the null experiment now "finds" signals
git bisect good <known-good-sha>       # a commit you know was right
git bisect run pytest -q tests/test_synth.py
git bisect reset
```

One test that encodes "the gate says nothing on signal-free data" turns bisect into an automatic
detective. That is the second reason to write that test in week 3.

### M.4 · Parallel work — worktrees, and agent sessions that do not collide

```bash
git worktree add ../cmu-purged-cv -b yourname/purged-cv    # a second checkout, own branch
claude --worktree purged-cv                                # the same thing, driven by the agent
git worktree list
git worktree remove ../cmu-purged-cv
```

Two sessions editing one checkout overwrite each other; two worktrees do not. This is also how
you review a teammate's PR (`gh pr checkout <n>`) without losing your own place.

Keeping a branch current: `git fetch && git rebase origin/main`, then `git push --force-with-lease`
on **your own branch only**. Merge commits inside a feature branch make the PR diff unreadable;
a rebase keeps the diff equal to your change. Atomic commits come from `git add -p`.

### M.5 · Git hooks and Claude Code hooks are different tools

**Git hooks** run at git events. The `pre-commit` framework runs ruff before every commit, so CI
never sees a lint failure:

```bash
pip install pre-commit && pre-commit install     # with a .pre-commit-config.yaml naming ruff
```

**Claude Code hooks** (`.claude/settings.json`) run at agent events: block a write, log a run.
The "no `run_id`, no execution" rule belongs here, not in git — git never sees a run.

The rule: if it must be true of every *commit*, a git hook or CI. If it must be true of every
*agent action*, a Claude Code hook. `CLAUDE.md` is advisory; both kinds of hook are not.

### M.6 · Reading CI when it is red

```bash
gh pr checks                       # which job failed
gh run view <run-id> --log-failed  # the log, failures only — read the FIRST error
```

Reproduce with CI's own command, not your shortcut — the difference between the two is usually
the bug: `ruff check . && ruff format --check . && pytest -q -m "not network"`. And remember
what green means: CI checks that the code runs, not that the trial count is right.

---

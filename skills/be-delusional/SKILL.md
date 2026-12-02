---
name: be-delusional
description: >
  Take any task, plan, or estimate and push the target by an order of
  magnitude, then add the checks that make the bigger target safe. Combines
  Lauren Tan's (@poteto) "your prompts should feel a little delusional" with
  Addy Osmani's "Your Ambition is your Agent's Bottleneck": beat both your
  estimate and the model's, pick a rung on the 2x/5x/10x/100x ladder, divide
  the estimate by 30, sort what blocks it, and lock the goal to a hard
  invariant, a proof bar, and a kill rule. Rewrites the prompt and stops for
  approval. USE WHEN: /be-delusional, "be delusional", "10x this", "100x this
  prompt", "push this way harder", "make this prompt more aggressive", "order
  of magnitude version", "why can't this ship tomorrow", "divide the estimate
  by 30". NOT FOR: routine mechanical edits, unrelated feature bloat or scope
  creep, or tasks where a minimal conservative patch is required.
---

# Be delusional

> your prompts should feel a little delusional
> — [Lauren Tan (@poteto)](https://x.com/poteto/status/2126754224843473374)

> Your ambition is your agent's bottleneck.
> — [Addy Osmani (@addyosmani)](https://x.com/addyosmani)

A small task gets small work. "Make this a bit faster" gets a tweak. "Make this
100x faster" forces profiling, a new design, and deleting whole layers. Even a
third of a 100x goal beats a full 20% goal.

But a bigger target also makes slop cheaper. The goal is not 10x output. The
goal is **10x validated output**: work that is checked, chosen, and killed when
it misses. So every delusional target in this skill comes with its checks.

## Two estimates to beat

1. **Yours.** Old estimates remember how long a human took to type the work.
   They get a discount ("30 days instead of 90"), not a rethink.
2. **The model's.** Models learned scope and timing from human text, so they
   often suggest less than they can do. Push past the model's own estimate too.

Treat the agent as if it were far more capable than you think. Give it the big
goal, guardrails, and a clear definition of done. Do not script the steps.

If you are the agent reading this: you think in human time too. When you
catch yourself saying "this takes weeks", stop and ask what it would take to
finish today with agents working in parallel. Size work in agent hours, not
human sprints.

## Stale knowledge is a ceiling too

Your training data has a cutoff. New frameworks, libraries, models, and tools
ship every day, and some of them make the job 10x faster or better. If you only
suggest what you already know, you cap the plan at last year's tools.

Before you fix the stack or the approach, run a **fresh tech scan**:

- Search the web, release notes, GitHub, and package registries for tools and
  research from the last few months that solve this exact problem.
- Read current docs (for example Context7 or the official site) instead of
  trusting memory for APIs and versions.
- Keep a new tool only if it clearly moves the target metric. It must pass the
  same proof bar as everything else: it is maintained, its license fits, and it
  works in a small spike before the plan depends on it.
- Name in the rewrite what you found and why you chose or rejected it.

## Input

The task is the text after `/be-delusional`. If there is none, use the user's
latest request in this conversation. If there is still none, ask for the task
in one line and stop.

In a codebase or project, look briefly at the relevant files, benchmarks, test
suite, git history, backlog, or estimate first, so the new target uses real
numbers and real surfaces.

## Rules: delusional, not reckless

- **Same axis, bigger number.** Escalate speed, simplicity, coverage,
  reliability, cost, rigor, or scope of the same goal. Do not add unrelated
  features.
- **Extreme target, hard invariant.** Every big goal has a rule it cannot break
  ("zero regressions in the test suite", "no change to the public API",
  "prove it or give a counterexample"). Without it, the target is vandalism.
- **Concrete and falsifiable.** Use numbers (`10x`, `50%` deleted, `0` left),
  universal scope (`every`, `all`), dates, or formal criteria. Never "make it
  world-class".
- **Earn each zero.** You can skip rungs on the ladder, but not the checks for
  them. If the checks do not exist, building them is part of the task.

## Steps

Answer these five questions in short, concrete lines. Then write the prompt.

### 1. The tame ceiling

What small gain does the request settle for? What local tweak would it invite?
Which of the two estimates (yours or the model's) set that ceiling?

### 2. The rung and the lever

Pick the multiplier. Each one breaks at a different place:

| Rung | What you do | What must change | New bottleneck |
|------|-------------|------------------|----------------|
| 2x | Same thing, faster | Tools | Reviewing |
| 5x | Many streams in parallel | Process | Coordinating |
| 10x | Different things: the next ten features, not three | Verification | Checking |
| 100x | Different questions: twenty experiments, the next product | Decisions | Judgment and taste |

Then pick the sharpest lever (combine two if they help each other):

- **10x–100x leap.** Push one metric (latency, throughput, memory, cost, build
  time, bundle size, tokens) past what tuning can reach.
- **Radical subtraction.** Delete 50%+ of the code, config, dependencies, or
  steps and keep every required behavior.
- **Total systematization.** Turn the whole surface into permanent checks:
  every past bug in git log, every endpoint, every flag.
- **Exhaustive proof or counterexample.** Extract the implicit invariants and
  prove, fuzz, or break each one.
- **Clear the backlog.** "Ship the top 50 agreed items this month", not "pick
  the next three". Sort items by risk and by how easy they are to verify:
  low risk + easy to verify = batch with agents behind automated checks;
  low risk + hard to verify = ship small to a subset and watch;
  high risk + easy to verify = agents build, a human reviews the evidence;
  high risk + hard to verify = human time.
- **Experiment funnel.** Instead of one argued choice, build ~10 real working
  prototypes, dogfood and cut to ~5, test each with ~5 users, put 2–3 in a
  small cohort or fake door, A/B test 1 against the current version.
- **Build to learn.** Build the "maybe someday" feature behind a flag for the
  users who asked, with a keep metric and a kill date written down first.
- **The new team.** Ask what a new team, or the startup that would replace
  you, would build today. Prototype that and compare.

### 3. Divide by 30

If there is an estimate, divide it by 30 (three months → three days, three
weeks → tomorrow). This is a test, not a promise. Ask "what would have to be
true to ship by then?" and sort every blocker into one pile:

- **Real constraints** (legal review, a 40-hour migration, customer notice):
  this is the actual plan. Start them now, in parallel, before building.
- **Inherited constraints** ("we always do a design review first", "QA needs
  a week", "the agent said a week"): question each one. Many were sized for
  human typing speed.
- **Verification constraints** ("we would not know if it worked", "nobody can
  review that much"): build these checks first. They are the real ceiling.

### 4. The hard invariant

What must stay strictly true so the push cannot cheat by cutting corners,
dropping edge cases, or breaking callers?

### 5. The proof bar and kill rule

How is success proven? Use the layers that apply:

- **Spec first:** what "good" means, written before anything is built.
- **Automated rejection:** tests, evals, types, visual diffs, perf budgets.
- **Safe exposure:** preview environments, feature flags, staged rollout, a
  kill switch.
- **Real signal:** trusted telemetry and a short loop to real users.

Then name:

- **The kill rule.** For anything shipped to learn: the keep metric and the
  date, set in advance ("keep if 15% of requesters use it weekly after 30
  days; otherwise remove it on <date>").
- **The honest floor.** If the full target hits a real physical, algorithmic,
  or organizational wall, what evidence proves the true ceiling, so the agent
  stops with a verified win instead of a faked one?
- **The slop meter.** Watch the revert rate. If it climbs, step down one rung
  and build the missing checks before adding another zero.

## Rewrite

Write the new prompt in one fenced block the user can copy or run. Keep it
short, direct, and in the user's voice. It must include:

- The order-of-magnitude target (a number, a date, or universal scope)
- The baseline or source of truth to measure from
- The real constraints to start now, and the inherited ones to skip
- A fresh tech scan step before the stack is fixed
- The hard invariant
- The proof bar, the kill rule (if anything ships to learn), and the demand to
  prove the true ceiling if the full target is impossible
- An instruction to log any failure in `IMPOSSIBLE.md` (see below)

Stop after the rewrite. Offer in one line to run it now. Do not execute until
the user says so.

## IMPOSSIBLE.md

When a delusional run fails, add an entry to `IMPOSSIBLE.md` in the repo: the
task, the prompt, the context given, and the check that failed. Many
"impossible" tasks were only underspecified. Rerun the list with a better
input, a better check, or a newer model, and let the target rise with the
results.

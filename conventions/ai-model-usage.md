# AI model usage: roles, quotas and fan-out

_Which model does which job, how to spend a capped model quota without wasting it, and
what a reviewer agent needs besides a model. Companion to
[ai-agent-delegation.md](./ai-agent-delegation.md), which covers how to dispatch and
why process structure dominates model tier._

## Model roles

| Role | Model | Why |
| --- | --- | --- |
| **Default and orchestrator** — conversation, exploration, research, first drafts of specs and plans, final branch review | Opus 5.5 | Strong enough for judgment; cheap enough to spend on reading |
| **Refiner** — one pass over a finished draft: tighten a spec, resolve contradictions, challenge decisions | Fable | The most capable and the most constrained quota; spend it on thinking, with bounded evidence instead of free exploration |
| **Executor and code reviewer** — implementation from a brief, per-task review, scans | Sonnet (low, medium, high) | Long tool loops at low cost; reliable when the brief and the tools carry the rigor |
| **Mechanical worker** — one PR comment, a CI log summary, a search, a sweep, an edit with an exact recipe | Haiku (high effort) | The cheapest model that holds up when the brief is exact |

Opus and Fable run only as main sessions, never as subagents: the main session's model is the check on what workers return, and paying a strong model twice for the same unit buys little. A unit too hard for Sonnet high is split smaller, or the main session does it. _Corrected 2026-11-09: the concurrency and pipeline sections below used to dispatch Opus and Fable agents; two weeks of logs showed $387 of Opus and Fable subagent work that Sonnet or Haiku workers cover (see "The mistakes, measured")._

The rule that follows: **Fable never explores without a bound.** Exploration means opening
files, grepping, reading audit reports and doing web research, and every turn pays to
re-read all of it. Opus produces the draft and a compact package: the draft, the decisions
table, the open questions, and the few files whose exact contents matter. Fable starts from
the package and may ask for more evidence (named files, symbols, questions); code or a
cheaper agent fetches it, at most two rounds, each capped in size.

An earlier version of this page said "Fable never explores" with no exception. Two
adversarial reviews rejected it: a refiner that cannot check a claim against the
repository writes confident specs that name APIs or paths that do not exist, and a wrong
spec costs a whole implementation run. The bound, not the ban, is what saves the quota.

The model names change; the roles do not. When a new model arrives, reassign the table
rather than adding a row.

## When parallel agents pay, and when they don't

> **Corrected 2026-12-10:** the concurrency defaults and design pipeline below used to fan out
> Sonnet writers in parallel across subtasks of the same feature. External empirical studies and
> our own December 2026 measurements showed that parallel writers on coupled steps degrade quality
> and raise cost even on cheap models. **Within one task or feature, execute steps sequentially,
> one at a time.** Reserve parallelism for truly independent features in separate threads and
> worktrees (zero shared mutable state) or isolated read-only sweeps. See
> ["Sequential within a task, unhobbling, and the 3-step review cycle"](#sequential-within-a-task-unhobbling-and-the-3-step-review-cycle)
> below.

Parallel is not the problem. Parallel on the wrong model, or on the wrong kind of work, is.

**Parallel pays when** the work items are genuinely independent (separate features in separate
worktrees, or read-only research/audits that share no mutable state), the model has quota to spare,
and a lost run is cheap.

**Parallel wastes — and degrades quality — when:**

1. **Steps belong to the same coupled task (`A → B`).** Parallel writers cannot see each other's
   implicit decisions (naming, contracts, edge cases), introducing conflicting assumptions and
   compounding coordination errors.
2. **A small quota.** N agents consume N times as fast; the cap arrives in minutes.
3. **A cap cuts every agent in flight at once.** Two at a time loses at most two runs; seven
   at a time loses seven. Runs that have not started cost nothing.
4. **Exploratory work.** Agents that each read the same inputs (reports, codebase, ADRs,
   web) pay for the same reading N times.

In one line: **serialize every coupled step inside a feature; parallelize only independent features
in separate worktrees (or read-only sweeps).**

### Concurrency defaults

| Model | Concurrency | Condition |
| --- | --- | --- |
| Sonnet | 1 per feature/layer (sequential) | coupled implementation steps inside one task; independent features run in separate threads and worktrees |
| Haiku high | bounded read-only sweeps | mechanical reads, log summaries, or independent searches with an exact brief (<100k prompt tokens) |

Opus and Fable are not fan-out models; they run one main session each.

**Shared reading goes first, once.** When several agents need the same material, one agent
reads it and writes a digest file; the others read the digest. A first run on any new kind
of task is a measurement: dispatch one, read its cost, then decide how many more fit.

## Sequential within a task, unhobbling, and the 3-step review cycle

Empirical research from 2025–2026 and our own production runs converge on four rules for modern
frontier models:

1. **Match architecture to task structure — sequential inside a feature, parallel only across
   independent worktrees.**
   - **Evidence — Google DeepMind & MIT ([Towards a Science of Scaling Agent Systems](https://arxiv.org/abs/2512.08296),
     Kim et al., Dec 2025):** across controlled multi-agent evaluations, multi-agent setups
     degraded performance by **-39% to -70%** on sequential planning/step-dependent tasks due to
     coordination overhead and error amplification (up to 17.2× without central verification),
     while improving genuinely parallelizable, decomposable tasks by up to **+80.9%**. Once a
     single agent reaches baseline competence, forcing multi-agent coordination hits capability
     saturation.
   - **Evidence — Cognition ([Don't Build Multi-Agents](https://cognition.com/blog/dont-build-multi-agents),
     Walden Yan, June 2025):** *"actions carry implicit decisions."* Parallel agents writing parts
     of the same feature make conflicting implicit choices because they lack shared context; writes
     within a feature must remain single-threaded and sequential, with parallel subagents limited
     to read-only gathering or decoupled worktrees.
2. **Fold org-chart specialist subagents into a single loop with on-demand skills.**
   - **Evidence — Anthropic Applied AI ([Building agents: When to fold subagents into your main agent loop](https://claude.com/resources/articles/building-agents-when-to-fold-subagents-into-your-main-agent-loop),
     Diane Sarkis, Oct 2026) and Anthropic ([Unhobbling agent harnesses](https://claude.dev/blog/unhobbling-agent-harnesses/),
     Lance Martin, Dec 2026):** a single loop using progressive disclosure (skills loaded on
     demand) avoids lossy "telephone game" handoffs and "Frankenprompts", running roughly **2×
     faster** in an enterprise migration. Requiring delegation to a fact-finding specialist raised
     cost **~55%** due to redundant lookups.
   - **When subagents still earn their keep:** (a) **fresh-context verification** to eliminate
     anchoring/sycophancy bias, (b) **context isolation** (isolating noisy logs/sweeps or running
     one self-contained unit sequentially so the main thread stays light), and (c) **modular
     permissioning / hard tool boundaries** (e.g. a file-and-shell-only implementer sandbox).
3. **Remove old-model scaffolding ("unhobbling") while keeping hard boundaries.**
   - **Evidence — Anthropic ([Unhobbling agent harnesses](https://claude.dev/blog/unhobbling-agent-harnesses/)):**
     on support-desk benchmarks, verification rituals ("double-check after every action") added
     **~23%** cost with zero accuracy gain; per-tool-call reviewers added **~89%** with no gain;
     prompt boosters (`IMPORTANT`, `MUST`, `CRITICAL`) added **~11%**; and undersized soft token
     countdowns caused premature handoffs (late-shift resolution dropped from 100% to 41%).
     Claude Code removed over 80% of its legacy system prompt on Claude 5-generation models with no
     coding regression.
   - **What stays:** clear goals and acceptance criteria, hard permission/write boundaries,
     required human approvals, and hard safety backstops (turn/budget caps).
4. **Use one 3-step review cycle instead of multi-round review loops.**
   - **Step 1 — Propose / build:** the author session writes the spec or implementation and runs
     validation.
   - **Step 2 — One independent review:** a fresh cross-family verifier reviews the finished
     artifact **once** against the criteria (no intermediate per-step reviews, no duplicate
     weak-point pass on top of spec review, no delta re-review pass after fixes).
   - **Step 3 — Fix, strengthen, validate, and close:** the author judges every finding against the
     code, fixes real blockers/bugs, re-runs validation, records outcomes, and hands off.
   - **Exception for metered remote checks:** automated remote PR reviewers on GitHub operate on
     small diffs without re-reading session context, so a small bounded remote fix-round cap
     remains worthwhile for mechanical fixes. Never loop any adversarial reviewer "until zero
     findings".

### Measured example: process-cost baseline, 2026-12-10

On an owner workspace (`rumik-workspace`, 14 stacked PRs), API-equivalent spend totaled about $282:
design ~$101, execution-plan writing ~$112 (driven by 12 blind read-back rounds under a
"zero-findings" exit condition across 21 docs), and the build itself ~$60 for 8 issues (~$7.50 per
issue, running a Sonnet high coordinator with sequential workers). 87% of main-thread spend
occurred above 100k context tokens. A cross-family verifier (Gemini 4 Neon) ran 11 times with ~94
findings and 1 false positive — catching 18 findings on a PR where local automated review found 0 —
while 21 local automated review rounds cost $11.87 and rarely found defects past round 1.
Full numbers live in
[cs-tack `docs/evidence/2026-12-10-process-cost.md`](https://github.com/niway-dev/cs-tack/blob/main/docs/evidence/2026-12-10-process-cost.md).

### The pipeline for design work

1. **Sonnet workers explore and draft, in parallel**, dispatched by the Opus main session.
   Each explores its own area and leaves a draft plus a package: decisions, open questions,
   and the files whose exact contents matter. The Opus session merges them.
2. **Fable refines in its own thread.** Its input is the package only, never the repository
   and never the drafting conversation. One pass to challenge decisions, find contradictions
   and tighten the text.
3. **Sonnet implements and reviews, in parallel**, in worktrees, after a collision check
   against open pull requests.
4. **Short follow-ups (recording owner answers, small revisions) go to Opus directly.**
   They do not need a refiner.

Projection, not yet measured: a refinement pass reads the package (tens of thousands of
tokens) instead of the full exploration (millions), so Fable's share of a design session
drops by an order of magnitude.

## Where the tokens actually go

In an agent run, the input is not the prompt. Every turn re-sends the whole accumulated
context: everything the agent has read, plus every tool result. Output is a rounding error
next to it. Two consequences:

- **Cost scales with what the agent reads × how many turns it takes**, not with how much
  it writes. Twenty turns over a 120k-token context is about 2.4M tokens read.
- **The four buckets are priced differently.** On Anthropic's API, cache reads cost 0.1×
  the base input price, 5-minute cache writes 1.25× and 1-hour writes 2×; output
  (including thinking) is 5× input. Millions of cached reads can cost less than a few
  hundred thousand cache writes. How a subscription's usage meter weighs each bucket is
  not published: calibrate it by logging each run's usage per bucket next to the usage
  readings, before trusting "context × turns" as a cost model.
- **Reasoning is output.** A high effort level on a strong model is not free even with no
  tools; what makes a tool-less pass cheap is that it is one or two turns.
- **Prompt caching makes re-reading cheap only while the cache is alive.** When a run
  pauses past the cache lifetime (for example, waiting out a rate limit), the next turn
  re-writes the entire context at full price. Resuming is not free; it is close to
  starting over.
- **A thread's cost grows with the square of its length.** Each turn re-reads everything
  before it, so turn 100 pays for the 99 before it. Splitting one long thread into phases
  that start from an artifact keeps every turn near the floor.
- **Changing model mid-thread rewrites the whole context.** Caches are per model: the first
  turn on the new model writes everything again at the write price, and the new model then
  re-reads the old phase on every turn.

## The mistakes, measured

Knowing the mechanism above was not enough: until 2026-11 the skills that drive agent work did
not enforce it. Each mistake below, the rule that prevents it, and its share of two weeks of
main-session spend in the measured example.

| Mistake | Why it costs | Prevention |
| --- | --- | --- |
| One thread runs every phase (design, build, babysit) | Growth re-read on every turn; quadratic | One phase per thread; the next starts from the artifact (spec, issue, PR) |
| `/model` to change phase inside a thread | The whole context rewritten for the new model, then carried | A new thread on the phase's model |
| A big thread resumed after the cache expired | The whole context written again at 2× input | Small threads; resume from the artifact, not the thread |
| The main session reads raw material (whole files, CI logs, raw JSON, full diffs) | Every token re-read on every later turn | Range reads, capped output, `--jq`; a worker reads and returns the conclusion |
| Subagents on the strongest models, or forks of the conversation | Paying the top price for units a cheaper worker does; a fork inherits the whole context | Fresh workers on Sonnet or Haiku high, each with a brief that holds only its unit |
| Asking the owner what the agent can decide | A round trip, and often an idle gap that expires the cache | Decide, write the assumption, show evidence |

What turned out cheap, and stays: the end-of-run lesson step and the size of skill files
(each well under 1% of spend). Trimming them would not have moved the bill.

### Measured example: one owner's sessions, 2026-10-25 to 2026-11-08

Local Claude Code logs, 453 main sessions, priced at list API rates: $2,672 in total, $2,029
in main sessions. Re-reading conversation growth 31%, output 20%, cache writes of growth 19%,
re-caching after more than an hour idle 11%, the fixed session floor (median 37k tokens) 10%,
model switches 3%. 80% of the spend was in requests that already carried more than 100k
tokens of context. Subagents: Opus $303, Fable $84, Sonnet $255, Haiku $3.
[cs-tack ADRs 0026 and 0027](https://github.com/niway-dev/cs-tack/tree/main/docs/adr) apply
the prevention; the scripts and the full numbers are in its `tools/token-usage/` and
`docs/evidence/2026-11-09-token-spend.md`.

## Protocol: before a fan-out on a capped model

A fan-out is several agents dispatched at once. Before one on any model with a usage cap:

1. **Estimate the cost per agent from a measured run**, not a guess: turns × context size
   for a similar task (see the measured example below). If no run exists, dispatch one
   agent first and measure it.
2. **Check the remaining window** with the client's usage view (`/usage` in Claude Code).
   Note when it resets and whether unused quota expires at the reset. Quota that expires
   is free to spend; quota cut off mid-run is not, because the run is lost.
3. **Cap concurrency on the expensive model at two or three.** Agents in parallel hit the
   cap together, and a cap that lands mid-run wastes every run in flight. Sequential waves
   lose minutes; parallel waves can lose everything.
4. **Check for collisions before dispatching fixes.** List open pull requests and branches
   that touch the same paths (`gh pr list` plus each PR's files). An audit run against the
   main branch cannot see work already in flight, and a fix agent will happily duplicate
   it.
5. **Write outputs somewhere durable from the start.** A session scratch directory can be
   wiped when the session ends. Reports another step depends on go to a gitignored folder
   in the repository, and progress goes to a ledger (see the delegation page).

`cs-check-budget` is the procedure for steps 1–2 when the run is large enough to matter.

## Protocol: when an agent hits a usage limit

1. **Do not resume everything at once after the reset.** That is the same simultaneous
   fan-out that hit the limit, and the cache has expired, so it now costs more.
2. **Look at what the agent left before deciding.** Check its worktree, its commits and
   its last message. An agent that had only read (no files written) has nothing to resume.
   A fresh agent with a narrow brief costs less than restoring a context full of
   exploration.
3. **Resume only agents that were mid-write**, one or two at a time, on the model the
   user picks for the continuation.
4. **Removing an agent's worktree ends its resumability.** Follow-ups to a finished agent
   (owner answers, small revisions) go to a new agent with a brief that points to the
   artifact: the spec path, the PR and the decisions. Do not ask the new agent to re-read
   the original inputs.

## Reviewers need tools, not a bigger model

A Sonnet reviewer is as good as the deterministic checks it runs before it judges. Give
every review agent:

- **The diff as a file and the brief it is judged against.** Never a summary of either.
- **The project's gate first**: type-check, lint, format, tests (`verify` or equivalent),
  with what it covers stated.
- **Domain scanners, by what the change touches:**

| Change touches | Tool | Status here |
| --- | --- | --- |
| Secrets and git history | gitleaks, trufflehog | used; clean result was trustworthy |
| Dependencies | the package manager's audit (`bun audit`, `npm audit`), osv-scanner | `bun audit` used; osv-scanner not yet tried |
| CI workflows | actionlint (with shellcheck) | used; catches script injection and expression errors |
| Application code patterns | semgrep with a security ruleset | not yet tried |
| Electron apps | Electron's security checklist; Electronegativity | checklist used by hand; tool not yet tried |

- **A per-surface checklist** (desktop, API, web, CI and infra, database). One reviewer per
  surface beats one reviewer for everything: each one's context stays small and specific.

The model's judgment is for what tools cannot see: authorization logic, data flow,
whether the fix matches the intent. A reviewer that skips the tools spends tokens
re-deriving what a linter would have printed.

### Route reviews by risk, not by rejection count

Escalating to a stronger reviewer after the cheap one asks for changes twice selects the
wrong cases: repeated rejections measure friction (a missing test, a rename), while the
dangerous change is the one the cheap reviewer approves at once with an invariant broken in
a file it never read. Decide the reviewer **before** the first review, from risk computed by
code: sensitive paths (auth, permissions, payments, deletion, migrations, schema), fan-in of
changed exports, contract changes, config and CI, new dependencies. A change the classifier
cannot place counts as high risk. Give the strong reviewer context assembled by code (the
callers of every changed export, the full text of the decisions that mention the touched
modules) and bounded evidence requests.

### AI review in continuous integration

When agents open many PRs, review is a gate in CI, not a conversation:

- Run it only after the required checks are green; a red PR goes back to its author
  without spending review tokens.
- Report the verdict on the exact head commit (a commit status or check) so a later push
  voids it, the same rule as human QA approvals.
- Batch every finding into one repair round; the second review only verifies those fixes.
  Persistent disagreement goes to a human.
- A person merges every PR, whatever its risk (agents never merge; decided 2026-10-28). Risk sets
  how deep the review goes, not who merges.

## Open question: how much better is a Fable review than a Sonnet review?

Not measured yet. Expectations to test, not facts:

- **Deterministic findings** (lint, types, known-vulnerable dependencies, secrets,
  workflow injection) should not differ: the tools find them, and either model reports
  them.
- **Pattern findings with local evidence** (a missing ownership filter, an unvalidated
  path, a permissive config) are where Sonnet with a good checklist is expected to be
  close.
- **Cross-file and intent findings** (a fix that is correct locally but breaks an invariant
  elsewhere; a design that contradicts an ADR; a race between two flows) are where a
  stronger model is expected to pull ahead.
- **False positives** cost review time; a stronger model is expected to produce fewer, but
  that is part of what the experiment measures.

### How to measure it

Run both on the same input and score against ground truth:

1. Pick three to five merged pull requests whose real defects are known: bugs found later,
   review comments that led to fixes, or a defect planted in a copy of a branch.
2. Give each model the identical package: the diff as a file, the brief, the checklist,
   and the gate output already run (so neither spends turns on tools).
3. Score each review: true findings, missed known defects, false positives, by severity.
   Record turns and tokens from the transcripts.
4. Decide per category. The likely outcome is a split, such as Sonnet per task and a
   stronger model for the final branch review of risky surfaces (auth, payments, data
   deletion, migrations).

Record the result as a measured example on this page and update the roles table.

## Measured example: one remediation session

A security and database audit of a monorepo (Kaipu), five surfaces, then fixes and specs.
Figures come from the subagent transcripts. Output tokens were not reliably recorded per
turn, so only context written to the cache and context read back are shown.

| Run | Model | Turns | Cache written | Cache read | Produced |
| --- | --- | --- | --- | --- | --- |
| 5 audits, one per surface | Sonnet | 8–27 | 0.06–0.12M each | 0.4–2.5M each | 5 reports |
| 6 fix implementers in worktrees | Sonnet | 25–50 | 0.06–0.14M each | 2.0–4.6M each | 1 finished PR; 5 cut off by the session ending |
| 3 spec writers, uninterrupted | Fable | 19–23 | 0.14–0.20M each | 2.1–2.7M each | 3 specs |
| 4 spec writers, cut off and resumed | Fable | 17–36 | 0.42–0.88M each | 1.6–4.9M each | 2 specs; 2 nothing |
| 2 follow-ups after the reset | Fable | 10 | 0.15–0.18M each | 0.3–0.4M each | nothing |

What it showed (revised after two adversarial reviews; see "What the reviews changed" below):

- **Fable spent its quota on reading.** Each spec writer read audit reports, the
  codebase, ADRs and web sources itself (over 2M tokens re-read per spec) before writing
  about 500 lines.
- **Resuming after the wait cost 3–5× the cache writes of an uninterrupted run**,
  because the cache had expired.
- **Seven parallel Fable agents, then four resumed together, hit the cap twice.** Four of
  nine Fable runs produced nothing.
- **Session scratch was wiped when the session ended.** The five audit reports were
  recovered only by extracting them from the agents' transcripts.
- **The audit missed two open PRs** that already implemented one of its fixes. A whole
  ticket turned out to be a duplicate.

What the reviews changed. Priced by bucket, an uninterrupted Fable spec run splits
roughly evenly between cache reads, cache writes and output; in the interrupted runs,
cache writes dominate. So the likely order of causes is: **parallelism** (seven runs hit the
cap together), **runs cut mid-flight** (four produced nothing), **resuming with a cold
cache**, and only then **exploration**. The table does not separate model, task,
interruption and parallelism, so this order is inference until per-run usage is logged.
The cheapest fixes are the fan-out and usage-limit protocols above, not a ban on reading.
A second lesson: in an agent pipeline the implementer, not the reviewer or the refiner,
usually spends the most; measure it before optimizing the others.

What it would have looked like under this page's protocol (a projection, not measured):
Opus writes the five spec drafts from the audit reports. Fable refines them two at a time,
each from a compact package. The fix fan-out runs only after a collision check, and reports
go to a gitignored folder.

## Related

- [ai-agent-delegation.md](./ai-agent-delegation.md): dispatch mechanics, the ledger,
  when per-task review pays. Its model names predate this page; the roles here supersede
  them.
- [evidence-driven-optimization.md](./evidence-driven-optimization.md): the reasoning
  behind `cs-check-budget`.
- [lesson-distillation.md](./lesson-distillation.md): how this page was produced from a
  session.

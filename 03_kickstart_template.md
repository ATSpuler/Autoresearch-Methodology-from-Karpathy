# Kickstart Template (Session Handoff)

The kickstart doc is written by a human between sessions. It carries forward
the accumulated knowledge from previous experiments and sets the strategy
for the next session. This is where human expertise has the most leverage.

---

# Autoresearch Session — [tag]

Read program.md and [all relevant files] in full before doing anything.

## State

Branch: autoresearch/[tag] (forked from [previous session] best)
Baseline (original): [original metric value]
Current best: [current metric value] (after [N] experiments on [previous tag])
[Key runtime stats: steps per run, resource usage, noise floor]

## Locked-in values (do NOT revert)

These were validated in previous sessions and are now part of the baseline:

- [PARAM_1 = value (from exp N)]
- [PARAM_2 = value (from exp M)]
- [PARAM_3 = value (from exp K)]

## Setup

1. `git checkout -b autoresearch/[tag]` (if not already done)
2. Verify [prerequisites]
3. Create results.tsv with header row
4. First run: baseline on current code to anchor this session's numbers

## Priority experiments (in order)

### P1: [Highest-leverage hypothesis] (RETEST / NEW / BUG FIX)

[Context: why this is worth trying now]
[What changed since it was last tested, if a retest]
[Exact code reference or value to change]
[Expected effect and reasoning]

### P2: [Second hypothesis]

[...]

### P3: [Third hypothesis]

[...]

### PN: Combinations

If P1 works, immediately retest P2 on top of it.
If P1+P2 both work, try P3 on the combined code.
Stack winners aggressively.

## Context the agent should know

Things that save the agent from wasting experiments:

- [Key insight about the regime, e.g. "this model is STEP-STARVED"]
- [Dead code or red herrings to ignore]
- [Things that were tested and definitively don't work]
- [Non-obvious facts about the current configuration]

## After priority list: free exploration ideas

- [Idea 1 with brief reasoning]
- [Idea 2 with brief reasoning]
- [...]

## Rules

- Noise floor ±[value]. Only keep if Δ > [threshold].
- Log every experiment to results.tsv (tab-separated, 5 columns).
- git commit before each run. Keep on improvement, reset on regression.
- Loop forever. Do not ask permission to continue.
- If a run exceeds [N] minutes wall clock, kill it.
- Each run: `[run command] > run.log 2>&1`
- Check: `[metric extraction command]`

---

## How to write a good kickstart

1. **Read all previous results.tsv** — understand what worked, what didn't, what was borderline
2. **Identify retests** — things that failed before but context has changed (new baseline, different model size, more steps)
3. **Lock in winners** — explicitly list values that should not be reverted
4. **Prioritize by leverage** — put the highest expected-value experiments first
5. **Include anti-knowledge** — what definitely doesn't work and why, so the agent doesn't retry
6. **Give the "why"** — don't just say "try X=0.5", explain the theory so the agent can reason about related experiments
7. **Suggest combinations** — tell the agent to stack winners, this is where compounding gains come from

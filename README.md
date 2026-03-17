# Autoresearch Methodology

How to encode problems in the autoresearch pattern — an autonomous LLM agent
running experiments in a loop with git-based rollback.

Extracted from 54 experiments on Karpathy's nanochat (RTX 3060, mar12+mar15 sessions).

## The core idea

The repo IS the skill. program.md is the prompt. The harness is the eval.
Git is the rollback mechanism. No framework needed — just a repo convention.

## Workflow: How to use this

### Step 1: Evaluate — Is your problem a fit?

Read **[What Problems Fit](04_what_problems_fit.md)**. Your problem needs: a scalar
metric, fast iteration cycles (<15 min), deterministic-enough evaluation, a clear
mutable/immutable boundary, and a rich search space. If any of these are missing,
adapt the problem formulation before proceeding.

### Step 2: Understand — What makes a good program.md?

Read **[How to Write program.md](01_how_to_write_program_md.md)**. It breaks down
the six components: the contract (what's touchable), the metric (with noise floor),
hardware context, research agenda, anti-knowledge, and the loop protocol. Understand
the *why* behind each section before writing your own.

### Step 3: Build — Set up the repo

Follow the **[Checklist](06_checklist_new_problem.md)** step by step:
- Build the evaluation harness (the untouchable part)
- Create the mutable artifact (the starting point the agent will modify)
- Calibrate: run the baseline 3-5 times to measure the noise floor
- Set keep/discard thresholds based on the noise floor

### Step 4: Write — Create your program.md

Use the **[program.md Template](02_program_md_template.md)** as a starting point.
Fill in every bracketed section. The hardest part is the research agenda — this is
where your domain expertise goes. Each hypothesis needs: what to change, current vs.
proposed value, why it might work, and how big the change is.

### Step 5: Launch — Run the first session

Point the agent at program.md and let it go. It will establish a baseline, then
loop through experiments autonomously. Walk away.

### Step 6: Iterate — Write kickstart docs between sessions

After a session completes, read the results.tsv. Use the
**[Kickstart Template](03_kickstart_template.md)** to write a session handoff:
lock in winners, identify retests in changed context, add new hypotheses, flag
dead ends. This is the irreplaceable human contribution — synthesizing results
and setting strategy for the next round.

Repeat steps 5-6 until diminishing returns set in.

## Reference

- **[Lessons from the Karpathy Runs](05_lessons_from_karpathy_runs.md)** — What
  worked, what didn't, meta-patterns, and the improvement trajectory from 54
  experiments. Read this for calibrated expectations of what the agent can and
  cannot do.

## Contents

| # | File | Purpose |
|---|------|---------|
| 01 | [How to Write program.md](01_how_to_write_program_md.md) | The six components and why each matters |
| 02 | [program.md Template](02_program_md_template.md) | Copy-paste template — fill in the brackets |
| 03 | [Kickstart Template](03_kickstart_template.md) | Session handoff template + how to write one |
| 04 | [What Problems Fit](04_what_problems_fit.md) | Fit criteria, good/poor fits, edge cases |
| 05 | [Lessons from the Karpathy Runs](05_lessons_from_karpathy_runs.md) | Findings, meta-patterns, trajectory |
| 06 | [Checklist: New Problem](06_checklist_new_problem.md) | Step-by-step setup checklist |

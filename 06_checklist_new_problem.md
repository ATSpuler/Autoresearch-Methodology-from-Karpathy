# Checklist: Setting Up a New Autoresearch Problem

Step-by-step guide for encoding a new problem in the autoresearch pattern.

## Phase 0: Is this problem a fit?

- [ ] Can I reduce the goal to a single scalar metric?
- [ ] Can each experiment run in under 15 minutes?
- [ ] Are runs deterministic enough? (noise < 5% of expected gains)
- [ ] Is there a clear mutable/immutable boundary?
- [ ] Are there enough knobs to explore? (at least 10+ experiments worth)

If any answer is "no", reconsider or adapt before proceeding.

## Phase 1: Build the harness

- [ ] Write the eval script (the "prepare.py" equivalent)
  - Must be self-contained and deterministic
  - Must output the metric in a grep-able format (e.g. `metric_name: 1.234567`)
  - Must not be editable by the agent
- [ ] Prepare fixed eval data / benchmark
  - Store in a known path, document it
  - Must not change between experiments
- [ ] Create the mutable artifact (the "train.py" equivalent)
  - The starting point that the agent will modify
  - Should be a working baseline — not broken code
- [ ] Write a run command that works end-to-end
  - `[command] > run.log 2>&1` must produce a log with the metric
- [ ] Write the metric extraction command
  - `grep "^metric_name:" run.log` or equivalent
  - Test it — make sure it returns exactly one number

## Phase 2: Calibrate

- [ ] Run the baseline 3-5 times identically
- [ ] Record the metric from each run
- [ ] Compute the noise floor (stddev of identical runs)
- [ ] Set thresholds:
  - Keep: improvement > 3x noise
  - Borderline: 1-3x noise (keep only if also a simplification)
  - Noise: < 1x noise (discard always)
- [ ] Record baseline numbers: metric value, resource usage, runtime

## Phase 3: Write program.md

Using the template (02_program_md_template.md), fill in:

- [ ] Setup section (files to read, prerequisites to verify)
- [ ] Hardware/environment context (limits, gotchas, "not a bug" notes)
- [ ] CAN/CANNOT boundary (be explicit and exhaustive)
- [ ] Goal statement (metric name, direction, baseline to beat)
- [ ] Noise floor and thresholds (from Phase 2)
- [ ] Output format (paste actual example output)
- [ ] Logging format (results.tsv columns)
- [ ] Research agenda (see below)
- [ ] Loop protocol (mostly copy from template)

## Phase 4: Write the research agenda

This is the hard part. It requires domain expertise.

- [ ] List 10-20 hypotheses
- [ ] For each hypothesis, include:
  - What to change (specific parameter/code reference)
  - Current value → proposed value
  - Why it might work (the theory)
  - How big the change is (one-line tweak vs. structural)
- [ ] Order by expected leverage (highest first)
- [ ] Group into phases (e.g. "optimizer", "architecture", "schedule")
- [ ] End with a "free exploration" phase for creative ideas
- [ ] Include anti-knowledge: things NOT to try and why

## Phase 5: Initialize the repo

- [ ] Create the branch: `git checkout -b autoresearch/<tag>`
- [ ] Ensure all files are committed (baseline must be in git)
- [ ] Create empty results.tsv with header row
- [ ] Add results.tsv and run.log to .gitignore
- [ ] Verify the run command works: run once manually, check log output

## Phase 6: Launch

- [ ] Point the agent at program.md
- [ ] Let it run the baseline first
- [ ] Verify it logs correctly to results.tsv
- [ ] Walk away — the agent runs autonomously from here

## Between sessions (for multi-session problems)

- [ ] Read results.tsv from the completed session
- [ ] Identify winners, losers, and borderline results
- [ ] Write a kickstart doc (use 03_kickstart_template.md):
  - Lock in validated winners
  - Identify retests in new context
  - List new hypotheses based on observed patterns
  - Include anti-knowledge from failed experiments
- [ ] Create new branch from previous best
- [ ] Launch new session with kickstart doc

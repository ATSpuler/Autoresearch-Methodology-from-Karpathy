# program.md Template

Copy this template and fill in the bracketed sections for a new autoresearch problem.

---

# [Problem Name]

This is an autonomous experiment to optimize [what].

## Setup

To set up a new experiment, work with the user to:

1. **Agree on a run tag**: propose a tag based on today's date (e.g. `mar12`). The branch `autoresearch/<tag>` must not already exist.
2. **Create the branch**: `git checkout -b autoresearch/<tag>` from current master.
3. **Read the in-scope files**: Read these files for full context:
   - `[harness file]` — fixed evaluation, data, constants. Do not modify.
   - `[mutable file]` — the file you modify. [describe what's in it].
4. **Verify prerequisites**: Check that [data/models/dependencies] exist at [path]. If not, tell the human to run `[setup command]`.
5. **Initialize results.tsv**: Create `results.tsv` with just the header row.
6. **Confirm and go**.

## Hardware / Environment context

[Describe the machine, GPU, CPU, memory, relevant limits]

Key constraints:
- [Hard limit 1, e.g. VRAM budget: 12GB]
- [Hard limit 2, e.g. time budget: 600s]
- [Expected throughput / baseline performance numbers]
- [Things that look like bugs but aren't — tell the agent not to worry]

## Experimentation

[Run command]: `[e.g. uv run train.py]`

**What you CAN do:**
- Modify `[mutable file(s)]` — [scope of allowed changes]

**What you CANNOT do:**
- Modify `[harness file(s)]`. Read-only.
- [Other restrictions: no new packages, no external calls, etc.]

**The goal is simple: [minimize/maximize] [metric name].**

**[Secondary constraint]** is a soft constraint. [How much slack is acceptable].

**Noise floor**: On this hardware, identical runs vary by ~±[value]. Therefore:
- Improvement of > [3x noise]: real, keep it
- Improvement of [1-3x noise]: borderline, keep only if also a simplification
- Improvement of < [noise]: noise, discard regardless
- Simplification with equal metric: always keep

**The first run**: Always establish the baseline first by running the code as-is.

## Output format

The script prints a summary like:
```
[paste example output with metric, secondary metrics, resource usage]
```

Extract the key metric:
```
[grep/awk command to extract the number]
```

## Logging results

Log every experiment to `results.tsv` (tab-separated, 5 columns):

```
commit	[metric_name]	[resource_col]	status	description
```

1. git commit hash (short, 7 chars)
2. [metric] achieved — use 0.000000 for crashes
3. [resource usage], rounded — use 0.0 for crashes
4. status: `keep`, `discard`, or `crash`
5. short text description of what this experiment tried

## Research agenda

Work through this agenda in order. Validate each finding empirically.

### Phase 1: [Highest-leverage area]

[Why this area matters. What's currently suboptimal.]

1. **[Hypothesis name]**: [What to change, current value → proposed value]
   - [Why it might work — the theory]
   - [How big the change is — one-line? structural?]

2. **[Hypothesis name]**: ...

### Phase 2: [Second area]

[...]

### Phase 3: [Third area]

[...]

### Phase N: Free exploration

After the structured phases, explore freely. Ideas:
- [Idea 1]
- [Idea 2]
- [...]

## The experiment loop

The experiment runs on a dedicated branch (e.g. `autoresearch/<tag>`).

LOOP FOREVER:

1. Look at the git state: the current branch/commit we're on
2. Edit `[mutable file]` with an experimental idea.
3. git commit
4. Run the experiment: `[run command] > run.log 2>&1` (redirect everything)
5. Read out the results: `[metric extraction command]`
6. If the output is empty, the run crashed. Run `tail -n 50 run.log` to read the stack trace and attempt a fix. If you can't fix it after a few attempts, give up on this idea.
7. Record the results in results.tsv (do NOT commit results.tsv)
8. If [metric] improved, keep the git commit (advance the branch)
9. If [metric] is equal or worse, git reset back to where you started

**Timeout**: If a run exceeds [N minutes] wall clock, kill it and treat as failure.

**Crashes**: If it's a dumb bug (typo, import), fix and re-run. If the idea is fundamentally broken, log "crash" and move on.

**NEVER STOP**: Do NOT pause to ask the human if you should continue. The human expects you to work indefinitely until manually stopped. If you run out of ideas, think harder — re-read the code, try combinations of near-misses, try more radical changes. The loop runs until interrupted.

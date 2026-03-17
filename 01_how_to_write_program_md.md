# How to Write a Good program.md

There are really **six components** that make a good program.md, and each one does specific work:

## 1. The contract — what's touchable, what's sacred

```
CAN modify: train.py
CANNOT modify: prepare.py, pyproject.toml
CANNOT: install packages, change eval
```

This is the most important part. It prevents the agent from "cheating" — optimizing the metric by gaming the harness. The tighter the boundary, the more honest the results. Notice how `prepare.py` contains both the data loading AND the evaluation — the agent literally cannot change how it's graded.

## 2. The metric — one number, with calibration

Not just "minimize val_bpb" but:
- The **noise floor** (±0.001) from running identical experiments
- **Decision thresholds** (>0.003 keep, 0.001-0.003 borderline, <0.001 noise)
- **How to extract it** (`grep "^val_bpb:" run.log`)
- **What "good" looks like** (baseline = 1.3145, H100 reference = 0.997)

Without the noise floor, the agent can't distinguish signal from noise. This is the part most people would skip and it's the part that matters most.

## 3. Hardware context — the constraints the agent can't discover

```
RTX 3060 12GB, PCIe Gen 2
VRAM budget: 12GB hard limit
DEVICE_BATCH_SIZE = 16 (tuned for this GPU)
Expected throughput: ~86K tok/sec
MFU ~2% — this is normal, not a bug
```

That last line is key — "this is normal, not a bug." Without it, the agent would waste experiments trying to fix the MFU. **Telling the agent what NOT to worry about** is as valuable as telling it what to try.

## 4. The research agenda — prioritized hypotheses with reasoning

This is where domain expertise goes. Look at how each hypothesis is structured:

```
### P2: Muon momentum warmup horizon 300→150 (BUG FIX)
Current code: [exact code snippet]
With 233 steps, momentum never reaches 0.95 — it peaks at 0.934.
The model trains its ENTIRE life in warmup. This was never intentionally tested.
Try `step / 150` so warmup completes at step 150, leaving ~80 steps at full momentum.
This is nearly free — just a constant change. Test independently.
```

Each one has: **what** to change, **why** it might work, **what value to try**, and **how big the change is**. The agent doesn't have to guess intent — it knows the theory behind each experiment. And they're ordered by expected leverage, not alphabetically.

## 5. Anti-knowledge — what's already been tried and failed

From a kickstart doc:
```
- Cosine warmdown was tested and is worse than linear. Don't retry.
- Matrix LR 0.10 is the sweet spot. 0.12 was worse. Don't sweep LR.
- adam_betas parameter is dead code — ignore it.
- Embedding norm means magnitude is irrelevant — don't waste experiments on init std.
```

This is **accumulated session memory**. Without it, a new session agent would re-run experiments that previous sessions already disproved. This is the part that makes multi-session research work — the kickstart carries forward the negative results.

## 6. The loop protocol — mechanical, unambiguous

```
1. Look at git state
2. Edit the mutable file(s)
3. git commit
4. Run: [run command] > run.log 2>&1
5. Check: [metric extraction command]
6. Empty? → crashed → tail -n 50 → fix or skip
7. Log to results.tsv
8. Better? → keep commit. Worse? → git reset
9. NEVER STOP
```

No judgment calls here. This is the part that is nearly identical across problems. The only problem-specific bits are the run command and the grep pattern.

## The hard part and the easy part

The **easy part** to replicate across problems: sections 1, 6 (the contract and the loop). These are almost identical for any problem.

The **hard part**: sections 2-5. These require you to:
- Run the experiment a few times identically to measure the noise floor
- Understand your hardware constraints well enough to warn the agent
- Have enough domain knowledge to write a prioritized hypothesis list
- Know what's already been tried (or run a first session to find out)

## The real insight

The kickstart doc is actually more interesting than program.md. It's a **session handoff** — a human reads the previous session's results, synthesizes what worked, identifies retests, locks in winners, and writes new hypotheses. That's the irreplaceable human contribution: **looking at N experiments and deciding what the next N should focus on.**

The program.md is the rules of the game. The kickstart is the strategy. You need both, and the strategy is what requires the expert.

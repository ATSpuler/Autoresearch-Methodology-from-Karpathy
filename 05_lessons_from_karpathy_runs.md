# Lessons from the Karpathy Autoresearch Runs

Observations from 54 experiments across two sessions (mar12: 42 exps, mar15: 12+ exps)
on RTX 3060, 10-minute time budget, ~50M param transformer.

## What the agent did well

### Systematic exploration
The agent followed the research agenda in order, tested one variable at a time,
and logged everything. It didn't skip ahead or get distracted.

### Stacking winners
After finding individual improvements, the agent combined them (e.g. matrix LR 0.10 +
warmdown 0.25). This is where compounding gains come from.

### Recognizing the step-starved regime
The biggest wins all came from increasing step count (halving batch size: +0.043,
shrinking MLP: +0.013). The agent learned this pattern and kept pushing in that direction.

### Disciplined discard
Borderline improvements (Δ < 0.003) were correctly discarded even when they "looked"
positive. This prevents noise accumulation over many experiments.

## What the agent did NOT do

### No architectural innovation
Every experiment was a knob-turn on the existing architecture. The agent never proposed
a new attention mechanism, a novel normalization scheme, or a fundamentally different
training approach. It operates by local search, not creative leaps.

### No theoretical reasoning about scaling
The agent didn't reason about compute-optimal scaling laws to predict the optimal
model size / batch size / step count ratio. A human with Chinchilla knowledge
could have predicted the batch-size win without running 20 experiments first.

### No cross-experiment analysis
The agent treats each experiment independently. It doesn't build a model of
"parameter X has diminishing returns" or "these two changes are redundant because
they affect the same gradient path." A human synthesized this in the kickstart doc.

## Key experimental findings (specific to this setup)

### Biggest wins (in order of impact)
1. Batch 2^19 → 2^18 (2x steps): Δ = -0.043 — by far the largest single improvement
2. QK-norm post-scale 1.15: Δ = -0.017 — sharpening attention was a surprise win
3. Warmdown 0.5 → 0.35 + final LR 0.05: Δ = -0.016 — more time at peak LR
4. MLP ratio 4x → 3x: Δ = -0.013 — smaller MLP, more steps
5. Matrix LR sweep 0.04 → 0.08: Δ = -0.010 cumulative — LR was way too low

### Things that consistently don't work
- Architecture swaps (SwiGLU, GELU, parallel attn+MLP): all worse
- Attention pattern changes (SSSL → SSLL): worse
- RoPE theta 100K: worse
- Depth changes (7 or 10 layers): worse in both directions
- Cosine warmdown: worse than linear

### The meta-pattern
On step-starved hardware, every change that increases step count wins.
Every change that increases compute-per-step loses. This is a specific
instance of compute-optimal training — with a 10-minute fixed budget,
the model is over-parameterized for the number of optimizer updates it gets.

## Implications for methodology

### Session handoffs matter
The mar15 kickstart doc (written by a human after reading mar12 results) was
critical. It identified retests that might work in changed context, locked in
winners, and flagged dead ends. Without it, the agent would have re-explored
the same failures.

### Noise floor calibration is essential
The ±0.001 noise floor and 0.003 keep-threshold prevented the agent from
accumulating noise. Over 54 experiments, keeping 0.001-level "improvements"
would have drifted the config randomly.

### Diminishing returns are real
- mar12: 1.3145 → 1.1890 = -0.1255 over 42 experiments (big structural wins available)
- mar15: 1.1890 → 1.1819 = -0.0071 over 12 experiments (mostly warmdown tuning)

Each session gets less juice. The human's job between sessions is to identify
whether there's still low-hanging fruit or if the problem is "solved" for this setup.

## Total improvement trajectory

```
Original baseline:      1.3145
After optimizer fixes:  1.3040  (-0.0105)
After schedule tuning:  1.2878  (-0.0162)
After QK-norm scaling:  1.2704  (-0.0174)
After LR sweep:         1.2481  (-0.0223)
After batch halving:    1.2050  (-0.0431)
After MLP shrink:       1.1890  (-0.0160)
After warmdown tuning:  1.1819  (-0.0071)
                        ------
Total:                  -0.1326 (~10% improvement in val_bpb)
```

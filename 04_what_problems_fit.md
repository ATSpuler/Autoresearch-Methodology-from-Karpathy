# What Problems Fit the Autoresearch Pattern

## Requirements for a problem to work

The pattern needs ALL of these:

### 1. A scalar metric
One number that goes up or down. If you can't reduce your goal to a single number,
the agent can't make keep/discard decisions. Composite metrics work if they're
pre-combined (e.g. F1 score, not "precision and recall separately").

### 2. Fast iteration cycles
Each experiment must complete in minutes, not hours. The power of the pattern
comes from running many experiments. If each takes 2 hours, you get ~12 overnight
instead of ~40. Still useful, but less so.

Rule of thumb: under 15 minutes per experiment is the sweet spot.

### 3. Deterministic-enough evaluation
The noise floor must be measurable and small relative to expected gains.
If identical runs vary by ±5%, you need huge improvements to distinguish
signal from noise, and the keep/discard logic breaks down.

### 4. A clear mutable/immutable boundary
The agent needs to know what it can touch and what's sacred. If everything
is mutable, the agent will game the metric. If the eval is editable,
the agent will make the eval easier rather than the solution better.

### 5. A rich enough search space
There must be enough knobs to turn that the agent doesn't exhaust the space
in 5 experiments. The ML training example works because there are dozens of
hyperparameters, architectural choices, and schedule options.

## Good fits

| Problem | Mutable | Metric | Cycle time |
|---------|---------|--------|------------|
| ML training (this repo) | model/optimizer/hyperparams | val_loss | ~10 min |
| Prompt engineering | system prompt / few-shot examples | accuracy on eval set | seconds-minutes |
| Code performance | algorithm implementation | runtime on benchmark | seconds-minutes |
| Compiler/build optimization | flags, passes, config | binary size or speed | minutes |
| Search/ranking tuning | scoring weights, thresholds | nDCG / MAP on eval set | minutes |
| Compression | algorithm params, codebook | ratio × speed on corpus | seconds-minutes |
| SQL query optimization | indexes, query rewrites, config | query time on benchmark | seconds |
| Image processing pipeline | filter params, order, thresholds | quality metric (SSIM/PSNR) | seconds |
| RL reward shaping | reward function weights | episode return on eval | minutes |

## Poor fits

| Problem | Why it doesn't work |
|---------|-------------------|
| UI/UX design | No scalar metric — quality is subjective |
| Writing/content | No automated eval — needs human judgment |
| Security hardening | Can't reduce to one number meaningfully |
| Integration testing | Pass/fail, not continuous — no gradient to follow |
| Architecture design | Changes are too large per experiment, can't isolate |
| Long training runs | Cycle time too slow for rapid iteration |

## Edge cases — might work with effort

- **Frontend performance**: Lighthouse score is a scalar, but it's noisy and composite.
  Could work if you pin the measurement environment carefully.
- **API latency optimization**: p99 latency is a good metric, but you need stable load
  generation and the noise floor can be high.
- **Data pipeline throughput**: rows/sec is clean, but the search space might be thin
  (only a few knobs in most ETL configs).

## Adapting for non-ML problems

The ML case is ideal because training already has the structure. For other problems,
the main work is building the harness:

1. **Write the eval script** (equivalent of prepare.py) — this is the fixed measurement tool
2. **Prepare the eval data** — a fixed, representative dataset/benchmark
3. **Define the metric extraction** — a grep/awk command that pulls the number from output
4. **Measure the noise floor** — run the exact same config 3-5 times, compute stddev
5. **Set thresholds** — typically 3x stddev for "keep", 1-3x for "borderline"

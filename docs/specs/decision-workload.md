# Decision workload and confirmation protocol

[Benchmark contract](README.md) · [Discovery A](https://github.com/alvarovillalbaa/model-architectures/blob/main/docs/specs/decision-model.md) · [Runtime evidence](https://github.com/alvarovillalbaa/model-serving/blob/main/docs/specs/decision-runtime.md) · [Research controller](https://github.com/alvarovillalbaa/research-controller/blob/main/docs/specs/discovery-goals.md) · [Program](https://github.com/alvarovillalbaa/ai-lab/blob/main/docs/research/training-factory/README.md)

**Proposed protocol v1.** There is no runner or performance result yet. Test simultaneous improvement in predictive quality, latency and economic cost. Freeze one operating point per system, the comparator, input population, tolerances, split hashes, seeds, statistical plan and resource caps before confirmation.

## Population and targets

- Build permitted cases for revision comparison, evidence entailment with missing facts, routing among tools and ordered rubric decisions. Supply ground truth by construction or independent adjudication. Exclude commercial teacher outputs without documented permission. Score the final outcome, including any downstream action, in [open-evals](https://github.com/alvarovillalbaa/open-evals) or another external frozen scorer.
- Group by underlying state, document lineage, template and source before generating paraphrases. Separate training, calibration, development, unseen-source confirmation and untouched replication. Score a challenge set with option permutations, similar distractors, conflicting spans, missing data, changed numbers, Spanish/English wording and increased option counts.
- Start development with 50 states per task family and at least two source templates per family. Estimate disagreements, within-family correlation and tail variance. Size sealed tests using a paired simulation for 90% power at the specified margins and a prespecified alternative beyond them. If underpowered, retain an exploratory result. A thousand variants of one state are still one independent state.
- Compare a tuned generative model producing constrained JSON, direct calibrated option logits, a fine-tuned per-question encoder, a shared-state encoder and a simple cascade. Include a deterministic rules baseline where meaningful. Use only permitted implementations. Freeze the strongest eligible comparator on development by highest exact task success subject to the same fixed operational caps, breaking ties by lower cost then p95. Also publish the full Pareto frontier. A win against one baseline does not imply dominance of the frontier.

## Measurement design

| Variable | Proposed primary setting | Stress sweeps |
|---|---|---|
| Input | Same visible state near 2,048 tokens in the reference tokenizer, 8 independent questions, 4 choices each | 512 / 2,048 / 4,096 tokens, 1 / 8 / 32 questions, 2 / 4 / 16 choices. Compare identical content and report actual tokens per model |
| Runtime | Same device, precision, process limits and transport. No cross-request cache reuse. Include intra-request reuse in all capable baselines | Cold vs warm, cache hits, supported quantizers and second device class reported separately |
| Load | Open-loop arrivals at 60% of the baseline's sustainable request rate, fixed from development. Cap in-flight at 16, preserving overflow as failures | Single-request service time, concurrency 1 / 4 / 16 and saturation sweep. Freeze arrival schedule, timeout and reject policy |
| Repetition | Randomize paired run order, 100 warm-ups then ≥1,000 scheduled requests per measured block, ≥3 paired blocks and ≥3 training seeds | Increase blocks until precision is adequate. Repeat independently on a new split and clean environment |

Client clock starts at scheduled arrival and stops when the whole validated response or terminal action is available. Include queueing, tokenization, preprocessing, retrieval, selection, all rereads, retries and fallbacks. Count invalid, missing, timed-out, rejected and unapproved abstention results as unsuccessful. Assign at least the fixed timeout to failures for the primary tail metric and also publish observed success-only p50/p95/p99, error rate and achieved load. Direct decisions have no meaningful inter-token latency. Record TTFT and tokens/s for text generators separately.

## Proposed acceptance rule

Compute differences on identical requests and report absolute values, denominators, seed spread and simultaneous one-sided 95% confidence bounds. Pre-register family-block and paired-time-block resampling, preserving within-state questions, paired seeds and machine runs. Allocate error across three primary endpoints and any additional primary comparisons before opening the test. Use a fresh sealed cohort or a preallocated sequential testing budget after a failed attempt.

| Metric at frozen operating point | Required bound for a joint win |
|---|---|
| Macro average of per-family correct decisions / scheduled decisions | Lower bound of candidate minus comparator ≥ +2 percentage points |
| p95 validated end-to-end request time | Upper bound of candidate / comparator ≤ 0.80 |
| Amortized cost per correct decision | Upper bound of candidate / comparator ≤ 0.80 |

These thresholds are proposed minimum practical effects. Pre-register before use. Also require no new critical failure, no task family losing over 2 points, no lower full-workflow success, no reduced coverage at the same fixed error ceiling and no worse Brier score beyond a prespecified 0.005 tolerance. Report log loss, reliability plots and risk–coverage curves. Count valid target “insufficient evidence” separately from declining to act. Uncertain guardrails or unobserved metrics block confirmation.

Use `(fixed_cost / expected_lifetime_requests + observed_variable_cost / scheduled_requests) / (correct_decisions / scheduled_requests)` with the same currency and traffic mix. Include training, unsuccessful search and conversion once in fixed cost, keep idle hosting, energy, review and escalation in the appropriate non-overlapping bucket. Report marginal serving alone and total at 10k, 1M and 100M lifetime requests, with 1M as the illustrative primary volume. Distinguish billed cost from modeled hardware opportunity cost. Missing costs remain unknown. No correct decisions means undefined unit economics and a failed gate.

Retain raw request IDs, timestamps, failures, versioned external scores, input hashes, machine and pricing metadata, scorer revision, calibration cutoffs, confidence intervals and the first violated condition. Repeat on a separate sealed population before proposing a discovery. Label faster-but-less-accurate results as trade-offs. [TypedBench](https://arxiv.org/abs/2610.11392) and [Fast Models, Slow Evidence](https://arxiv.org/abs/2610.02267) motivate these stress and cost controls.

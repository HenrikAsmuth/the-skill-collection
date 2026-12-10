# Domain profile: machine learning

For investigations that train models and compare training runs. Phase skills read the section named after them; `CONVENTIONS.md` and the phase skill stay authoritative for everything else.

Default flow: **light** (see `CONVENTIONS.md`).

## Vocabulary

| Suite term | Means here |
|---|---|
| Solver | the model and training code repo (often a submodule of the investigation repo) |
| Build, frozen build | the code commit plus the locked environment; train only from a clean tree at a recorded commit, never from uncommitted edits |
| Case | one training arm: a config, a seed, a data split |
| Control | the reference config, trained from the same commit |
| Test bed | a cheaper stand-in for the target training: one fold instead of all, a data subset, a smaller model, fewer epochs |
| Bridge case | the same arm on the test bed and on the target, compared on the predicted metric |
| Null case | a metric check with a known answer: a perfect predictor, a constant predictor scoring the base rate, shuffled targets scoring chance |
| `planned_end` | epochs or optimiser steps |
| Noise band | spread across seeds of the reference config |

## Frame

Write each causal chain in model terms: which input, target, sample, loss term or architecture element produces the observed metric effect, on which outputs or data groups.

## Design

- Each test arm changes one thing against the reference config. Where the noise band is unknown, give the reference at least three seeds.
- When the gap is generalisation to held-out groups, weigh arms that add new groups above arms that add rows from known groups.
- Smoke test per arm: a few optimiser steps plus one validation pass, from the frozen build, with the arm's real config. In light flow or while design choices are being refined, confirm the split, input features, validation/evaluation metrics, and arm grid with the user first; during drafting, smoke at most a single control arm. Run the full sweep once immediately before final design approval.

## Run

- First-output check: the loss is finite, the first validation metrics are written, throughput and GPU memory match the estimate.
- Monitoring cadence: one status check per expected epoch duration.
- Changes that keep results comparable (allowed without asking): restart from the last checkpoint, move to another GPU, more data-loader workers. Everything else (batch size, even with gradient accumulation to the same effective batch; learning rate, data, code, epochs) is a change to the case: ask first.
- Restarts and resumes create new output or version folders: record which folder now holds the run in the case's `interventions`.

## Analyse

Validity items, in addition to those in the phase skill:

- **Target**: trace how the target is derived from the raw data, and check its distribution (class balance, value range, moments) against the data contract. Look for parts that are identical by construction (one source value copied onto several outputs), inherited by derived outputs, or fixed by deterministic rules (thresholds, clipping, fill values) that are trivially predictable and inflate metrics.
- **Evaluation rows**: same rows, same scored outputs, same metric path across compared cases. A split defined by fixed ids can still gain rows between data versions. Pooled metrics over different outputs or row sets are not comparisons; restrict to the shared subset or report per output.
- **Checkpoint selection**: the metric comes from the epoch and version folder you think it does, and the checkpoint monitor matches the configured one.
- **Path parity**: when a second scoring path exists (deployment inference, export, re-validation), score both on identical rows. A gap means train/serve skew, and that path's metrics are void until it is explained.
- **Metric fit**: the metric reflects the decision the model serves. Report per output; check how the loss shapes the prediction distribution (weighted or robust losses shift scores and bias); prefer metrics that do not hinge on an arbitrary cut-off or scale (per-output thresholds or threshold-free scores; normalised errors, bias and error quantiles).
- **Noise band**: spread across seeds for best and smoothed metrics, and per group for small groups. Use smoothed or late-epoch-mean metrics; a single best epoch selects noise.

**Stratify** before giving verdicts. Break performance down by the axes that plausibly drive it: data owner or source, site or group, output, how and at what granularity the target was produced, target magnitude (rare or extreme values), extent of the pattern, operating regime, availability of context inputs, and whether a feature is measured or derived. Before attributing an effect to one axis, check it within strata of the others (a per-source effect may be a per-output rule). Each candidate explanation gets a stratified number with its denominator; each **confound** you can name is checked or listed as unchecked, including metadata too sparse to stratify on.

Next items proposed for `STATE.md`, ranked by expected gain over cost, each with: the hypothesis and its ledger entry, the single change versus the reference config, the expected effect against the noise band and the result that would change your mind, implementation effort (flag code changes), and expected wall-clock time. Drop arms whose plausible effect sits inside the noise band unless seeds are added.

## Working rules

- Row extraction, learning curves, seed spread and path parity recur every iteration: keep them in `tools/` and extend them there rather than copying them into `scripts/`.
- Use `multiprocessing.get_context("spawn")` for pools that touch zarr, dask, polars or other threaded libraries; `fork` deadlocks.
- Name things as precisely as the data identifies them ("export record", not "physical device"; "candidate share", not a validated error rate, unless checked against ground truth).

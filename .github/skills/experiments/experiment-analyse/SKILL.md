---
name: experiment-analyse
description: Judge an iteration's hypotheses against its predictions, behind a validity gate.
disable-model-invocation: true
---

# Experiment analyse

Judges the hypotheses against the predictions and acceptance criteria fixed in the design—or evaluates a mid-run stage gate in **Stage-gate mode**. Every claim is a **ledger** entry with an evidence level.

Read [CONVENTIONS.md](../experiment/CONVENTIONS.md) first (including **Session isolation and handoff**), and the Analyse section of the domain profile. Runs in its own fresh session—never inside a `run` session; if invoked in a session that already executed another phase, refuse per `CONVENTIONS.md`.

For a mid-run stage gate (`plan.yaml` stage `status: gate_pending`), run steps 1–3 scoped to the active stage's cases and locked gate criteria, then follow **Stage-gate mode** instead of steps 4–7.

## Steps

1. **Load.** Read the Frame and Design sections of `LOG.md` and `plan.yaml`. List the predictions and acceptance criteria (or locked stage-gate criteria) to judge.

2. **Validity gate.** Before interpreting any metric, give each item below and each validity item of the domain profile a one-line verdict with evidence:
   - **Completion**: each case reached `planned_end`; truncated cases are compared over the common window only.
   - **Provenance**: commit, build and config hash match `plan.yaml`; every recorded intervention is accounted for, and outputs are read from the folder the latest one names.
   - **Comparability**: the compared cases share metric definition, window, normalisation and region.
   - **Diagnostics**: every null case gives its known answer.
   - **Controls**: every control reproduces its baseline within the noise band.
   - **Noise band**: from replicates or temporal variability, stated per metric.
   _Done when_ every item has a verdict. A failed item becomes finding #1, and results resting on it stay unjudged; when it invalidates the design, commit and hand back to `/experiment` for the `experiment-design` detour (in stage-gate mode, see below).

3. **Compute.** Each analysis is a script in `scripts/` that reuses `tools/` and the `METRICS.md` definitions and writes a table to `tables/`; figures read the tables. Quote numbers from tables only. When the domain profile asks for stratification, do it here, before any verdict. Every verdict, gate, or pass/fail column emitted by an analysis script must be computed directly from locked numerical tolerances and criteria—never written as a hardcoded string literal.
   _Done when_ every acceptance criterion (or gate criterion) has its number in a table and no verdict column is hardcoded.

4. **Verdicts.** Apply each hypothesis's acceptance criteria: supported, refuted or inconclusive, with the ledger entry and an evidence level. List what no prediction covered as **unexplained observations**, described, with no mechanism attached.
   _Done when_ every hypothesis has a verdict that cites a table.

5. **Write Results** in `LOG.md`: bottom line, validity verdicts, one table per question, verdicts, unexplained observations, proposed changes to `STATE.md` and `METRICS.md` (applied later by `/experiment-close`; Next items in the domain profile's format). Before proposing to mark any metric `validated` in `METRICS.md`, verify that every locked analytic and solver-null check for that metric passed within tolerance; any failed or unreported check keeps the metric unvalidated. In multi-stage iterations, reuse the stage scripts and tables already in `scripts/` and `tables/` to write one unified Results section. Re-run the quoted numbers and correct mismatches.
   _Done when_ the log's numbers match the tables and every link resolves.

6. **Cold read.** Start one subagent in a fresh context with only the Results section, its figures, `GLOSSARY.md` and `METRICS.md`. It lists every term not defined at first use, every number without its unit, denominator or what it measures, every figure without a caption or with illegible labels, and every passage a reader needs an earlier log to follow. Fix each item, then set phase `review` (light flow: `close`, with "skipped (light flow)" in the Review section) and commit all stage changes in the investigation repo (`analyse: <summary>`).
   _Done when_ every listed item is fixed.

7. **Discuss** the results with the user, explain-only. In the light flow, when the user asks for a review, set phase `review` and remove the "skipped" note. Commit any follow-up edits requested by the user (`analyse: <summary>`) and hand back to `/experiment` per `CONVENTIONS.md`.

## Stage-gate mode

Replaces steps 4–7 when evaluating a mid-run stage gate (`NN · gate-<stage>`). Writes only gate artifacts (`scripts/`, `tables/`, `plan.yaml`)—never final `## 3. Results` in `LOG.md`.

1. **Validity outcome.** If a validity-gate failure invalidates the gate or design, record Finding #1 and set the stage `status: validity_failed` with `decision` in `plan.yaml`, commit (`analyse: stage <id> validity failed`), and hand back to `/experiment` for the `experiment-design` detour. If it affects only a non-gating metric, record Finding #1, leave that metric unjudged, and decide the gate on the valid metrics.
2. **Propose gate decision.** Score the locked Go/No-Go criteria from Design against the stage's tables, record the proposed verdict and table citations in `plan.yaml` (`decision`, keeping `status: gate_pending` and `gate_approved` empty), commit (`analyse: stage <id> gate proposal`), and present the proposal to the user for confirmation.
3. **Record confirmed decision.** On the user's Go/No-Go confirmation, set `gate_approved` (date) and update `plan.yaml`:
   - **Go:** set this stage `status: passed`, mark any declined conditional cases `status: skipped` with `skip_reason`, and keep `LOG.md` phase `run`.
   - **No-Go** (or no remaining non-skipped stages): set this stage `status: halted` (or `passed` if the stage succeeded while halting downstream), mark downstream stages `status: halted` and their cases `status: skipped` with `skip_reason`, and set `LOG.md` phase `analyse` so a fresh `analyse` session writes the unified `## 3. Results`.
   Commit all stage changes (`analyse: stage <id> gate <go|no-go>`) and hand back to `/experiment` per `CONVENTIONS.md`.

## Working rules

- Run scripts with the interpreter and environment from `CONSTRAINTS.md`, and follow the domain profile's working rules.
- Analysis scripts in `scripts/` are disposable evidence: keep them runnable; skip linting and unit tests. Reusable metric and loader functions belong in `tools/` with unit tests covering boundary and edge cases (including floating-point window edges).
- Read large outputs lazily and subsample in time; outputs stay in the data root.

---
name: experiment-design
description: Turn approved predictions into a run plan with controls, fixed acceptance criteria and a solver spec.
disable-model-invocation: true
---

# Experiment design

Turns the approved predictions into a run plan: the cheapest valid **test bed**, cases with **controls**, acceptance criteria fixed before any run, validated diagnostics, and `SPEC.md` when the solver must change.

Read [CONVENTIONS.md](../experiment/CONVENTIONS.md) first. Requires `frame_approved`.

## Steps

1. **Load.** Read the Frame section of `LOG.md`, `plan.yaml`, `TESTBEDS.md`, `METRICS.md` and `CONSTRAINTS.md`.

2. **Test beds.** For each prediction pick the cheapest test bed whose proxy validity for this question is validated in `TESTBEDS.md`. Where it is not, add a **bridge case**: the same configuration on the test bed and on the target, compared on the predicted metric.
   _Done when_ every prediction has a validated or bridged test bed.

3. **Cases.** Write the case registry in `plan.yaml`. Each test case changes one thing against its control and names the predictions it serves. Controls cover:
   - the baseline with the switch off, from the same build;
   - the configuration without the suspected ingredient;
   - replicates, or a variability estimate, wherever the noise band is unknown.
   Name cases with `GLOSSARY.md` terms. For multi-stage plans with mid-run Go/No-Go gates, add an optional `stages:` list to `plan.yaml` (one entry per gated stage, not un-gated execution sub-batches) and tag every case with `stage: <id>`.
   _Done when_ every prediction maps to a test case and its control, and every case states its role and the predictions it serves.

4. **Acceptance criteria.** For each hypothesis, the outcome that supports it and the outcome that refutes it: metric, window, threshold against the noise band. Write them into the Design section; once runs start they stay fixed, and any later change is recorded as a change. When `stages:` is used, lock each stage gate's Go/No-Go criteria (metric, window, threshold, and conditional cases unlocked or skipped) in Design alongside the hypothesis criteria.
   _Done when_ an analyst could give every verdict (and every stage-gate Go/No-Go call) from the criteria alone.

5. **Diagnostics.** Every new or changed diagnostic gets a **null case** in the matrix: a configuration with a known answer (zero by construction, analytic solution, conservation identity, bitwise equality with the switch off). Existing metrics that a verdict depends on and that `METRICS.md` lists as not validated get one too.
   _Done when_ every metric in an acceptance criterion is validated or has a null case.

6. **Solver changes** (branch: the plan needs a change in the solver). Write `SPEC.md` from the [template](../experiment/templates/SPEC.md): scope, switches whose default reproduces the base build bitwise, diagnostics with exact output format, unit seams, smoke tests with expected numbers (including the switch-off identity and the null cases), build and frozen build per `CONSTRAINTS.md`, commit trailer, deliverables.
   _Done when_ `SPEC.md` is self-contained: an implementer needs no conversation context.

7. **Budget.** Estimate wall time and resources per case and in total against `CONSTRAINTS.md`. Order the cases so the cheapest discriminating ones finish first.

8. **Approval.** Present the design, bottom line first. On approval set `design_approved` and phase `implement` (with `SPEC.md`) or `run` (without). Commit all stage changes in the investigation repo (`design: <summary>`) and hand back to `/experiment` per `CONVENTIONS.md`.

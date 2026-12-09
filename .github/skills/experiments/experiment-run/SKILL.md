---
name: experiment-run
description: Launch or attach to an iteration's cases with full provenance, monitor them and recover failures, or report their status.
disable-model-invocation: true
---

# Experiment run

Launches the planned cases, or attaches to cases started by hand, and keeps `plan.yaml` as the **provenance** record. Invoked while cases run, it reports status or monitors them. Interpretation and stage-gate evaluation belong to fresh `/experiment-analyse` sessions—this phase reports progress and health only and never runs analysis or gate verdicts in-place.

Read [CONVENTIONS.md](../experiment/CONVENTIONS.md) first (including **Session isolation and handoff**), and the Run section of the domain profile. Requires `design_approved`. When `plan.yaml` defines `stages:`, operate only on the active (or next `pending`) stage. When that scope's cases are already recorded as launched, go to step 5.

## Steps

1. **Solver build** (branch: `SPEC.md` exists). Find the implementation commits by the iteration trailer and check the spec's deliverables: the frozen build exists and `SMOKE.md` reports every smoke test passed. Record the commits in `solver_commits` and the build in `plan.yaml`. A missing deliverable or failed smoke test means the implementation is unfinished: report it and stop.
   _Done when_ every case points at a frozen build with a recorded commit.

2. **Generate** (branch: the design left generation to this phase and no case has been started by hand). Produce the case configurations for the iteration (or active stage) from `plan.yaml` with the case generator from `CONSTRAINTS.md`, into the data root. Diff each test case against its control, and write the launch command into the Launch subsection of Design (one per stage when staged).
   _Done when_ every diff shows exactly the change `plan.yaml` declares.

3. **Launch or attach.**
   - **Launch:** check free resources with the command from `CONSTRAINTS.md`, then start the cases with the Launch command from Design for the active stage only, detached and in `plan.yaml` order, so the runs survive logout.
   - **Attach** (branch: cases already started by hand): identify each case's process or job, config, output, log and commit from the status command, the process list and the existing files; never regenerate configurations for cases already started.

   Record per case: status, resource, solver commit, build, config hash, PID or job id, output, log, launch time; mark what you could not confirm as unconfirmed. Set `LOG.md` phase `run` (and mark the active stage `status: active` in `plan.yaml` when staged).

4. **First-output check.** Once each case has written its first output, apply the domain profile's first-output check. Stop or relaunch only runs recorded in `plan.yaml`, by their PID or job id.
   _Done when_ every case has passed or is marked failed with a log excerpt.

5. **Status.** Run the status command from `CONSTRAINTS.md` and update each case's status in `plan.yaml`. Report progress against `planned_end`, the estimated finish, and failures with log excerpts.

6. **Monitor** (branch: the user asks you to watch the runs). Repeat step 5 at the domain profile's cadence, with one command per check that waits and then runs the status command. On a failure:
   - fixable by a change the domain profile lists as keeping results comparable: apply it, relaunch, and record it in the case's `interventions`;
   - anything else: stop monitoring and report the diagnosis (use the diagnosing-bugs skill when the cause is unclear) with the options; the user decides.
   _Done when_ every case has finished, or a failure waits on the user's decision.

7. **Finish.** When every case in the iteration (or active stage) has finished—or any non-relaunchable failure is logged with a log excerpt and accepted:
   - **Multi-stage with a gate (`gate != none`):** set the active stage's `status: gate_pending` in `plan.yaml` (keeping `LOG.md` phase `run`).
   - **Single-stage, or final stage (`gate: none`):** set the stage `status: passed` (if staged) and `LOG.md` phase `analyse`.
   Update the repo-owned files run maintains, commit all stage changes in the investigation repo (`run: <summary>`) and hand back to `/experiment` per `CONVENTIONS.md`.

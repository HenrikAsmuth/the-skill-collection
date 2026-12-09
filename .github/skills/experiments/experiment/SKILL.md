---
name: experiment
description: Track a numerical or ML investigation and orchestrate its phases as nested sessions in the session tree.
disable-model-invocation: true
---

# Experiment

Orchestrator over the `experiment-*` skills for iterative investigations, numerical or ML: hypothesis, run, evaluation, repeated. It reads the investigation's files, reports status, and spawns each phase as a **nested session** in the current session tree via `create_session`. It edits no repository files itself; every phase runs in its own child session.

Before describing what a skill does, read its `SKILL.md`. Shared rules for all phases: [CONVENTIONS.md](CONVENTIONS.md).

## Steps

1. **Inspect state.** Locate the investigation repo (the path the user gives, else the current directory) and note whether it differs from `cwd`. If `CONSTRAINTS.md` or `STATE.md` is missing, note whether `cwd` looks like an unrelated existing repo vs. a new investigation folder; the tentative next step is `init`. Otherwise read the Flow and Layout sections of `CONSTRAINTS.md`, then the status block of the latest iteration's `LOG.md` (highest `iteration` number, in the folder pattern from Layout) and `plan.yaml` (including `stages:` when present), cross-checked against the files with the **Phase table** (when block and files disagree, trust the files and report the mismatch). Call `get_current_session` to inspect existing nested sessions in `chats` (matching canonical titles `NN · <step>`, including `NN · run-<stage>` and `NN · gate-<stage>`, and using `list_sessions` / `get_session_context` when a child's status or verdict—such as `review-spec`—decides the next step).
   _Done when_ you know the workspace alignment, the phase (and active stage, if staged) from disk, any open child session for it, and the next step or stop condition.

2. **Report status** in at most ten lines: workspace-mismatch warning (whenever the investigation repo differs from `cwd`, or when no path was given and `CONSTRAINTS.md`/`STATE.md` are missing), iteration and topic, phase (and active stage/gate if staged), blockers (missing approval, running cases with progress from `plan.yaml`, failed cases), any open nested session for the current phase/stage (as a clickable `openLink`), the next step with a one-line reason, and any detour that applies.

3. **Confirm workspace and spawning.** When `create_session` is unavailable, end after step 2 and recommend running the next skill in a fresh session. Otherwise ask with `ask_user` before calling `create_session`:
   - **Workspace mismatch (path given ≠ `cwd`):** first offer to switch this session's workspace to the investigation repo with `isolation: false` (default), continue with explicit workspace overrides, or status only. If the user confirms switching (both folder and `isolation: false`), call `set_workspace(workspaceFolder=<investigation_repo>, isolation=false)` as the turn's final tool call and end the turn so the host resumes here in the investigation repo.
   - **Missing `CONSTRAINTS.md`/`STATE.md` (no path given):** ask whether to point to an existing investigation repo (and confirm `set_workspace` with `isolation: false`—default when `cwd` already holds an unrelated codebase) or initialize a new investigation in `cwd` via `experiment-init`.
   - **Open session:** if an active or idle nested session already exists for the current phase/stage, ask whether to continue there or spawn a fresh one.
   - **Spawn mode:** otherwise confirm spawning the next phase session and the advancement mode: **spawn and auto-advance** (default: automatically spawn subsequent unblocked phases as each finishes up to the next stop condition), **spawn this phase only**, or **status only**.

4. **Spawn the nested session.** Call `create_session` with default `relationship` (`currentSession`) following **Session setup**. Reply with the spawned session's clickable `openLink` and end the turn.

5. **Advance on completion.** When a nested session finishes and wakes this session (or the user returns to advance), re-run step 1 from disk and inspect the finished child's outcome via `get_session_context`.
   - In **auto-advance** mode, if the child completed cleanly, the files advanced to an **unblocked** next step, and no stop condition or detour holds, spawn the next session directly with step 4.
   - At any **stop condition** (approval gate, stage-gate decision, iteration boundary, running/failed cases, validity-gate failure, blocking `review-spec` findings, detour, child error/stall) or in single-step mode, report status with the relevant `openLink` and wait for the user.

## Phase table

| The files show | Phase | Next skill | Workspace | Auto-advance |
|---|---|---|---|---|
| `CONSTRAINTS.md` or `STATE.md` missing | init | `experiment-init` | investigation | **stop** (confirm setup / workspace) |
| No iteration, or latest has `closed` | none open | `experiment-frame` (light flow: `experiment-design`) (top of `STATE.md` Next) | investigation | **stop** (iteration boundary) |
| Frame section, no `frame_approved` | frame | continue open `frame` session (light flow: `design` session) | investigation | **stop** (awaiting approval) |
| `frame_approved`, Design empty | design | `experiment-design` | investigation | unblocked |
| Design section, no `design_approved` | design | continue open `design` session | investigation | **stop** (awaiting approval) |
| `design_approved`, `SPEC.md`, no solver commit with trailer, no passing `review-spec` session yet | implement | `review-spec` | solver | unblocked |
| `design_approved`, `SPEC.md`, `review-spec` ready, no solver commit with trailer | implement | `implement` | solver | unblocked (**stop** on blocking findings) |
| Solver commits with trailer (`solver_commits` empty), or `design_approved` without `SPEC.md`, or next stage / cases planned | run | `experiment-run` (scoped to next `pending` stage if `stages:` present) | investigation | unblocked |
| Active stage (or single-stage) has cases launched/running or unresolved failures | run | `experiment-run` (status or relaunch) | investigation | **stop** (wait for runs or fix failures) |
| Stage `status: gate_pending`, no gate proposal yet | run (gate) | `experiment-analyse` (stage-gate mode) | investigation | unblocked (pauses in child for gate decision) |
| Stage `status: gate_pending` with gate proposal, no `gate_approved` | run (gate) | continue open `gate-<stage>` session | investigation | **stop** (awaiting gate decision) |
| Stage `status: validity_failed` | run (gate) | detour → `experiment-design` | investigation | **stop** (validity-gate failure) |
| All non-skipped cases finished (and all stages `passed`/`halted`), Results empty | analyse | `experiment-analyse` | investigation | unblocked |
| Results written, validity gate passed, phase `review`, `review.md` missing | review | `experiment-review` | investigation | unblocked (pauses in child for dispositions) |
| `review.md` has findings without a disposition | review | continue open `review` session | investigation | **stop** (awaiting dispositions) |
| Phase `close` (all findings have dispositions, or review skipped in the light flow), `closed` empty | close | `experiment-close` | investigation | unblocked |

## Session setup

- **Title:** `init`, or `NN · <step>` (e.g. `03 · frame`, `03 · review-spec`, `03 · implement`, `03 · run`). For multi-stage iterations, include the stage id on run and gate sessions: `NN · run-<stage>` and `NN · gate-<stage>` (e.g. `01 · run-A`, `01 · gate-A`, `01 · run-B1`).
- **Workspace:** omit when this session is already in the investigation repo; otherwise pass the investigation repo's absolute path with `worktree: false`. For `review-spec` and `implement`, pass the solver repo's absolute path from `CONSTRAINTS.md` (`Solver → Repo`) with `worktree: false` so work runs directly on the experiment branch.
- **Prompt:** keep it pointer-based and self-contained:
  1. Absolute path to the target skill's `SKILL.md` (resolved from this skill's directory: `../experiment-<phase>/SKILL.md`, or `../../engineering/<skill>/SKILL.md`—falling back to `../<skill>/SKILL.md` in flattened installs), instructing the child to read and follow it completely.
  2. Absolute paths to the investigation repo and the current iteration folder (plus `SPEC.md` and `CONSTRAINTS.md` for solver sessions), and any user argument passed to `/experiment`.
  3. For multi-stage `run-<stage>`: name the active stage `<id>` so the child operates only on that stage's cases.
  4. For `gate-<stage>`: specify **stage-gate mode** for stage `<id>` (evaluate stage validity and the locked gate criteria in Design / `plan.yaml`; pause for user Go/No-Go confirmation; do not write final `## 3. Results`).
  5. For `implement`: state the `SPEC.md` deliverables (commit trailer, frozen build, `SMOKE.md` next to `SPEC.md`).

## Detours

Any detour is a **stop condition** for auto-advance; report it and confirm the branch before spawning:

- **The desk check answers the question:** from frame straight to `experiment-close`, no runs.
- **The validity gate fails** (null case wrong, control misses baseline): back to `experiment-design` in the same iteration.
- **Failed runs:** `experiment-run` to diagnose and relaunch before analysing.
- **The review overturns a mechanism:** close this iteration with the correction; open the next iteration for the new hypothesis.
- **A question asked in passing:** answer it explain-only in this session; the phase stays.

## The flow

Orientation only; each skill's `SKILL.md` is authoritative. The light flow (see `CONVENTIONS.md`) merges steps 1–2 into one `experiment-design` session and runs step 6 only on request.

- Once per investigation: **`experiment-init`** sets up the investigation repo (`CONSTRAINTS.md`, `STATE.md`, `TESTBEDS.md`, `METRICS.md`). Expects the domain model (`GLOSSARY.md`) to exist.
- Per iteration (one iteration folder, per the Layout section of `CONSTRAINTS.md`):
  1. **`experiment-frame`** — question, decision, desk-checked hypotheses, predictions. Gate: user approves.
  2. **`experiment-design`** — test beds, controls, fixed acceptance criteria, null cases, `SPEC.md` if solver changes, runnable configs and launch command. Gate: user approves.
  3. **Implement** (only with `SPEC.md`, in solver repo) — **`review-spec`** on `SPEC.md`, then **`implement`** (ending with `code-review`).
  4. **`experiment-run`** — records solver commit and frozen build, launches or attaches to cases, keeps provenance in `plan.yaml`, reports status, monitors and recovers on request.
  5. **`experiment-analyse`** — validity gate, then verdicts against predictions, then a cold read of the Results.
  6. **`experiment-review`** — independent reviewer recomputes and challenges results. Gate: user decides dispositions.
  7. **`experiment-close`** — conclusions, `STATE.md`, registries, iteration frozen.

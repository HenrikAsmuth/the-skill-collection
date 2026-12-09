# Experiment conventions

Shared reference for the `experiment-*` skills. Every phase skill reads it first. Facts specific to one investigation live in that investigation's repo, set up by `/experiment-init`; this file stays generic.

## Domain profile

`CONSTRAINTS.md` names the investigation's domain; its profile is `domains/<domain>.md` next to this file ([numerics](domains/numerics.md), [ml](domains/ml.md)). Each phase skill reads the profile section named after it: vocabulary, extra validity items, checks and working rules. **Solver** always means the code that produces the runs: a numerical solver, or the model and training code.

## Investigation repo layout

```
AGENTS.md            pointers for any session in this repo
CONTEXT.md, GLOSSARY.md, docs/adr/    domain model
CONSTRAINTS.md       resources, data, solver, environment, hard rules
paths.local.toml.example  template for gitignored paths.local.toml (user-specific paths)
STATE.md             the current picture; the only document rewritten across iterations
TESTBEDS.md          test beds, cost, proxy validity
METRICS.md           metric definitions, scripts, reference values, validation status
tools/               shared loaders, case generator, metric scripts
archive/             material from before the workflow, read-only
iterations/NN_<topic>/
  LOG.md             status block, then Frame, Design, Results, Review, Conclusions
  plan.yaml          predictions and the case registry
  SPEC.md            solver change spec, only when the solver changes
  review.md          independent review
  scripts/  tables/  figures/
```

`NN` is a two-digit running number. Large outputs live under the data root from `CONSTRAINTS.md`, at `<data root>/iterations/NN_<topic>/<case>/`; the repo keeps only files under the size limit there. File formats: [templates/](templates/).

**Layout mapping.** A repo with its own experiment conventions keeps them: the Layout section of `CONSTRAINTS.md` can move the investigation files under an investigation root, replace the iteration folder pattern (e.g. `experiments/<YYYY-MM-DD>_<model>_<slug>/`), and list **repo-owned files**: files the repo's conventions require (a metadata file with a status field, a config, a summary), each with the phase that maintains it. Paths in the suite refer to the mapped locations; `NN` stays the running number in the status block whatever the folder is called.

## Flow

`CONSTRAINTS.md` sets the flow; the domain profile gives the default.

- **Full**: every phase in its own session, as listed in the status block below.
- **Light**: frame and design run as one `experiment-design` session with one approval, and review runs only when the user asks for it at the end of analyse; otherwise analyse goes straight to close and the Review section of `LOG.md` reads "skipped (light flow)". Analyse runs its cold read in both flows.

## Status block

The YAML front matter of `LOG.md`. The router reads it; each phase skill updates it as its last step.

| Field | Set by |
|---|---|
| `phase`: `frame` → `design` → `implement` (only with `SPEC.md`) → `run` → `analyse` → `review` (light flow: only on request) → `close` → `closed` | each phase skill on exit |
| `frame_approved`, `design_approved` (date) | frame, design, on the user's approval |
| `solver_commits` | run, after checking the implementation deliverables |
| `closed` (date) | close |

When the block and the files disagree, the files win; fix the block and say so.

## Provenance

- Every case in `plan.yaml` records solver commit, build, config hash and output path (or `status: skipped` with `skip_reason` when halted or declined at a stage gate), and every **intervention** after launch (restart, resume, new output folder, changed resources) with date and reason. Multi-stage plans with mid-run Go/No-Go gates may add an optional `stages:` block (one entry per gated stage, not un-gated sub-batches) and tag each case with `stage: <id>`.
- Each phase skill directly commits all changes it makes in the investigation repo before exiting (including before pausing for approval, dispositions, or waiting on runs), with the stage prefix `<stage>: <summary>` (`init:`, `frame:`, `design:`, `run:`, `analyse:`, `review:`, `close:`). Respect `CONSTRAINTS.md` "Changes to leave untouched".
- If the investigation repo provides a check script (e.g. `tools/check_repo.py`), run it before committing.
- Solver changes are committed in the solver repo on an experiment branch with the trailer `Investigation: <investigation name>/<NN>`, and run from a frozen build.
- Every number in a log is a **ledger** entry: the number, its window or denominator, and the script in `scripts/` or `tools/` whose table it comes from.

## Evidence levels

Tag every claim in `LOG.md` and `STATE.md` with one level:

| Level | Requires |
|---|---|
| **proven** | code reading with file:line, or an exact test: bitwise identity, analytic solution, conservation identity |
| **established** | controlled comparison whose control reproduces its baseline, effect outside the noise band, consistent across at least two cases or test beds |
| **supported** | one controlled comparison; alternatives not excluded |
| **suggested** | correlation, an uncontrolled comparison, or a single case |
| **speculative** | mechanism argument without a test |

Scope each claim to the conditions tested: "not observed in X" stays about X, and an exclusion needs a test that could have shown the effect. A metric that improved is evidence about that metric; check the others before calling a configuration correct.

## Writing for the human

- Bottom line first, in plain language.
- Each section self-contained: restate the setup in one or two sentences.
- Name cases and switches with `GLOSSARY.md` terms or in words; define each metric with units at its first use in a section, or link its `METRICS.md` entry.
- One table per question; numbers carry units and the averaging window.
- Observation and interpretation in separate sentences.
- Corrections marked in place: "corrected after review: …".

## Explain-only questions

A question asked during any phase ("why", "elaborate", "what is") gets its answer in chat. Files change once the user asks for it ("add it"); the phase and status block stay as they are.

## State discipline

- Each phase reads `STATE.md`, `CONSTRAINTS.md` and its own iteration folder, and earlier logs only through the links in `STATE.md`.
- Closed logs are frozen; new knowledge goes into the open iteration and `STATE.md`.
- `STATE.md` holds the current picture: superseded items move to "Did not work" or leave with a one-line reason and a link.

## Session isolation and handoff

- **Single phase per session.** Every `experiment-*` phase skill runs in a fresh session dedicated to that single phase (and to one stage for multi-stage `run` or stage-gate evaluation); in the light flow, frame and design count as one phase. If a different `experiment-*` phase skill—or a different stage—is invoked in a session that already ran a phase, refuse to run in-place, explain that cross-phase execution introduces context pollution and confirmation bias, and direct the user to advance from `/experiment` (or a fresh session).
- **Allowed within the same phase.** Multi-turn refinement before approval, status checks or relaunches within the same `run` stage, explain-only Q&A, discussion and dispositions, embedded helper skills (`diagnosing-bugs`, `research`, `grilling`, `domain-modeling`), and bounded `task` subagents (such as `experiment-review`'s independent reviewer) all stay in the phase session.
- **Orchestrator owns spawning.** `/experiment` is the sole spawner of phase sessions via `create_session`. Child phase sessions never call `create_session` to launch a subsequent phase, even if asked to "launch the next session"—direct the user back to the parent `/experiment` session.
- **Exit handoff.** On exit, update the repo-owned files this phase maintains (per the Layout section of `CONSTRAINTS.md`), commit all stage changes, update the status block (and `plan.yaml`), report a concise summary, and end cleanly so `/experiment` advances. When running standalone without a parent `/experiment` session, instruct the user to run `/experiment` in a fresh session (or, for solver implementation with `SPEC.md`, `/review-spec` then `/implement` in a fresh solver-repo session).

## Delegation

- Subagents read `CONSTRAINTS.md` themselves. Give them the iteration folder, a bounded task, the verified facts they need and a stop condition.
- Implementation works from `SPEC.md` alone.
- Reviewers get artifacts, never conclusions to defend.

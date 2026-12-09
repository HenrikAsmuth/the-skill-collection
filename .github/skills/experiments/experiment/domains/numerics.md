# Domain profile: numerical simulation

For investigations that change and run a numerical solver. Phase skills read the section named after them; `CONVENTIONS.md` and the phase skill stay authoritative for everything else.

Default flow: **full** (see `CONVENTIONS.md`).

## Vocabulary

| Suite term | Means here |
|---|---|
| Solver | the simulation code repo |
| Build, frozen build | a compiled binary per `CONSTRAINTS.md`; a frozen build is never rebuilt in place |
| Case | one simulation configuration |
| Null case | a configuration with a known answer: zero by construction, analytic solution, conservation identity, bitwise equality with the switch off |
| `planned_end` | simulated time or iterations |
| Noise band | replicates or temporal variability of the metric |

## Frame

Write each causal chain in solver terms: which operator, step or term, acting on which nodes, cells or fields, produces the observed effect.

## Design

- Smoke test per case: a run of a few output intervals from the frozen build with the case's real configuration, passing the first-output check below.
- With `SPEC.md`, its own smoke tests come first: the switch at its default is bitwise identical to the base build, plus a null case per new diagnostic.

## Run

- First-output check: the process is alive, the log and first fields are free of NaN/Inf, and the first diagnostic values sit in the plausible range from `METRICS.md`.
- Monitoring cadence: one status check per expected output interval.
- Changes that keep results comparable: relaunch a failed case unchanged from the same frozen build, or on another resource. A physical blow-up is a result, not a failure to retry.

## Analyse

No validity items beyond those in the phase skill. Results rest on the null cases and controls from the design.

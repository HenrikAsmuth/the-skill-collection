---
name: experiment-init
description: Set up the repo of a numerical or ML investigation for the experiment skills, or fill gaps in an existing setup.
argument-hint: "Investigation name and repo path; prior logs or results to adopt"
disable-model-invocation: true
---

# Experiment init

Creates the investigation files and records everything specific to this investigation, so the phase skills stay generic. Layout and rules: [CONVENTIONS.md](../experiment/CONVENTIONS.md). File formats: [templates/](../experiment/templates/). Domain profiles: [domains/](../experiment/domains/).

Re-run it whenever the setup is incomplete or the repo's conventions changed: with `CONSTRAINTS.md` present, audit every section against the template and the repo's current practice, ask only for gaps and drift, and leave the rest untouched.

## Steps

1. **Locate the repo.** Use the given path, else the current directory; `git init` if it is not a repo yet. Check the domain model: `CONTEXT.md` and `GLOSSARY.md`. When they are missing, recommend `/grill-with-docs` (or the domain-modeling skill) and stop.
   _Done when_ the repo exists and holds a glossary.

2. **Existing conventions** (branch: the repo already organises experiments). Read its `AGENTS.md`, README, experiment templates and the two most recent experiment folders. Note the folder pattern, the files each experiment carries and who writes them, status fields, launch and status commands, and where docs and practice disagree (a file every recent experiment has but no doc mentions).
   _Done when_ every convention you will map has a source: a doc line or an experiment folder.

3. **Domain, flow, layout.** Fill the Investigation and Layout sections of `CONSTRAINTS.md` from the template. Propose the domain and the profile's default flow; map the conventions from step 2 onto the Layout slots, each repo-owned file with the phase that maintains it (e.g. status `planned` by design, `running`/`done` by run, a summary by close). Confirm with the user in one `ask_user` form, together with any drift from step 2 that needs a decision.
   _Done when_ every Investigation and Layout field holds a value or a confirmed "default".

4. **Constraints.** Fill the remaining sections of `CONSTRAINTS.md`. Fill what the environment answers yourself: solver repo and branches from git, resource inventory from the system's tools, interpreter and packages. Ask the user for the rest with one `ask_user` form per template section: sharing rules, detached launch, status command, data root and size limit, build and frozen-build procedure, changes to leave untouched, hard rules. Put user- or machine-specific paths (local run roots, local dataset copies) in a gitignored `paths.local.toml` with a tracked `paths.local.toml.example` template, and reference its keys from `CONSTRAINTS.md`, `METRICS.md`, and `STATE.md` so the tracked files stay shareable across users.
   _Done when_ every field holds a value or an "n/a" the user confirmed, and no tracked file hardcodes a user-specific path.

5. **Test beds and metrics.** Write `TESTBEDS.md` and `METRICS.md` from the templates with the test beds, metrics and reference data the user and existing material name, in the domain profile's vocabulary. Proxy validity and metric validation stay "not validated" until evidence is linked.
   _Done when_ every test bed has a cost and what it stands in for, and every metric a definition, units, window and script (or "script missing").

6. **Tooling.** Locate or create `tools/` for shared loaders, the case generator and metric scripts, and record the paths in `CONSTRAINTS.md`.

7. **Adopt prior material** (branch: logs or results from before the workflow exist). Move or link them into `archive/` unchanged; with repo rules against moving experiments, link only. Seed `STATE.md` from their most recent state summary: each item gets an evidence level and a link to its source section; an item without traceable evidence is **speculative**.
   _Done when_ every `STATE.md` item links to its source.

8. **State and pointers.** Without prior material, write the Problem and Setup sections of `STATE.md` with the user and leave the rest empty. Write `AGENTS.md` from `AGENTS.template.md`; when the repo already has an `AGENTS.md`, add the template's lines to it instead of replacing it. Create the iteration parent folder unless the layout maps it onto an existing one.

9. **Commit** all stage changes in the investigation repo as `init: <summary>`. Report the files created and hand back to `/experiment` per `CONVENTIONS.md`.

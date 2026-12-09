# The Skill Collection

Reusable agent skills for GitHub Copilot in VS Code. Each skill lives in its own directory under `.github/skills/` and contains a `SKILL.md` file. Supporting references and scripts can live alongside it.
A large part of it is a curated selection of Matt Pococks' skills (https://github.com/mattpocock/skills) with small adaptions. Others are continuously being added (see below).

## Spec review

Use `/review-spec` to review the latest spec written by a previous agent, or provide a spec file or issue explicitly. It checks comprehension, design soundness, behavioral completeness, and implementation readiness, then returns one prioritized report and a readiness verdict. It leaves the spec unchanged and runs no remediation or re-review loops. 
Inspired by the review concerns in Google's [EGM review workflow](https://github.com/google/elephant-goldfish-model/blob/main/skills/egm-review/SKILL.md). This skill uses its own condensed review instructions and requires no EGM installation, reviewer personas, or pipeline state.


See the [review-spec skill](.github/skills/engineering/review-spec/SKILL.md) for the full review criteria. It is standalone and requires no EGM installation.

## Establish coding standards

Use `/establish-coding-standards` to reconcile conventions in an existing codebase. It surfaces competing patterns with concrete code examples, grills you in decision rounds to agree on a repo-wide standard and scoped exceptions, and proposes enforcement and incremental adoption. Repository changes require explicit approval; mass reformatting is not assumed.

See the [establish-coding-standards skill](.github/skills/engineering/establish-coding-standards/SKILL.md) for the full workflow.

## Experiments (numerical and ML)

The `experiments/` skills run an iterative investigation (hypothesis, run, evaluation, repeat) as a fixed sequence of phases, each its own skill. A domain profile ([numerics](.github/skills/experiments/experiment/domains/numerics.md), [ml](.github/skills/experiments/experiment/domains/ml.md)) supplies the domain-specific vocabulary, validity checks and run checks. Use `/experiment` to check where an investigation stands and orchestrate its phases as nested sessions in the VS Code session tree (confirming before spawning, then optionally auto-advancing across unblocked phases up to the next gate).

- `/experiment-init` once per investigation (re-run to fill gaps): sets up the investigation repo and records everything specific to it (domain, flow, resources, data, solver repo and build rules, test beds, metrics). In a repo with its own experiment conventions it maps the suite onto them instead of imposing its layout. Expects a domain model from `/grill-with-docs`.
- Per iteration: `/experiment-frame` (hypotheses checked against the code, predictions), `/experiment-design` (cases with controls, acceptance criteria fixed before runs, solver spec; ends runnable with a launch command you can also start by hand), implementation with `/review-spec` and `/implement` in the solver repo, `/experiment-run` (launch or attach, monitor, recover), `/experiment-analyse` (ends with a cold read of the results), `/experiment-review`, `/experiment-close`.
- The **light flow** (default for ML) runs frame and design as one session and review only on request.

Logs, plans and small results live in the investigation repo, one folder per iteration, with a living `STATE.md`; solver changes stay in the solver's git, linked by a commit trailer. Shared rules and file templates: [experiments/experiment/](.github/skills/experiments/experiment/).

## Install for your user

Clone this repository on each machine where you want to use the skills, then use the installer for your shell.

### Windows PowerShell

From the repository folder, run:

```powershell
.\scripts\install-skills.ps1
```

This creates a directory junction from `%USERPROFILE%\.copilot\skills\` to this repository's `.github/skills/` directory.

### Bash

If Bash is installed through Git for Windows (Git Bash) or WSL, run:

```bash
bash scripts/install-skills.sh
```

This creates a symlink from `~/.copilot/skills/` to this repository's `.github/skills/` directory. 

Both installers leave an existing destination untouched and report a conflict. If you already have personal skills at the destination, merge or move them before installing; do not replace the directory blindly. Since the destination is a link, changes pulled into this repository are immediately available. To stop using the collection, remove the link at the destination path.

Skills in `.github/skills/` are also available when you open this repository directly in VS Code. See the [VS Code Agent Skills documentation](https://code.visualstudio.com/docs/copilot/customization/agent-skills) for skill format and discovery details.

## Changelog

### 2026-12-09

- Generalized the [experiment skills](.github/skills/experiments/experiment/SKILL.md) to numerical and ML investigations and moved them from `numerics/` to `experiments/`: domain profiles, layout mapping onto a repo's existing experiment conventions, a light flow, a runnable end to design, attach/monitor/recover with logged interventions in run, and a cold read in analyse. Replaces `analyze-runs`, whose checks live on in the [ML profile](.github/skills/experiments/experiment/domains/ml.md). Distilled from a retrospective of four ML analysis sessions.

### 2026-11-16

- Added the [numerics experiment skills](.github/skills/experiments/experiment/SKILL.md): a router plus init, frame, design, run, analyse, review and close phases for iterative numerical investigations, with shared conventions and templates. Distilled from a retrospective of a multi-week solver investigation.

### 2026-11-13

- Made [TDD](.github/skills/engineering/tdd/SKILL.md) test runs selective: one test per cycle, then the affected behavior and callers after each slice.
- Updated [implement](.github/skills/engineering/implement/SKILL.md) and [implement-spec](.github/skills/engineering/implement-spec/SKILL.md) to check test duration before broad runs and require a full-suite gate on the final revision after integration and review fixes, regardless of duration, rather than repeating it per agent. Blocked gates must be reported explicitly; scoped tests are not a substitute.
- Updated [code-review](.github/skills/engineering/code-review/SKILL.md) to reuse validation results, run targeted tests to verify concrete findings, and check for missing behavioral test coverage. The implementer owns the final full-suite gate; standalone reviews coordinate one full run if no result exists for the reviewed revision.
- Added [retro](.github/skills/engineering/retro/SKILL.md) guidance for recording observed test durations and scoped-run pointers.
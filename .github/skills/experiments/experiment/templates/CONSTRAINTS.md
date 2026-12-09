# Constraints: <investigation name>

Read at the start of every session. Hard rules bind subagents too.

## Investigation

- Domain: <numerics | ml> (profile: `domains/<domain>.md` in the experiment skills)
- Flow: <full | light>

## Layout

Defaults from `CONVENTIONS.md` unless set here.

- Investigation root:
- Iteration folder pattern:
- Repo-owned files (file, what it holds, phase that maintains it):
- Repo rules for experiments (naming, what must never be committed or renamed):

## Compute

- Resources available to this investigation:
- Check free resources: `<command>`
- Sharing rules:
- Launch detached (survives logout): `<command pattern>`
- Status of an iteration's runs: `<command>`
- Stop a run: by its recorded PID or job id

## Data

- Local paths file: `paths.local.toml` (gitignored; copy from `paths.local.toml.example` — holds user- and machine-specific paths)
- Data root (large outputs):
- Size limit for files kept in this repo:
- Reference data:

## Solver (code that produces the runs)

- Repo:
- Base branch; experiment branch naming:
- Build: `<command>`
- Frozen builds: <procedure; a frozen build is never rebuilt in place>
- Commit trailer: `Investigation: <investigation name>/<NN>`
- Changes to leave untouched (unstaged edits, files owned by others):

## Tooling

- Interpreter and environment variables:
- Case generator:
- Shared loaders and metric scripts:

## Hard rules

-

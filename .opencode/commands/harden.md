---
description: Hardens an already-implemented feature - attacks it with adversarial tests, fixes the findings with build, and repeats.
agent: orchestrator
# model: <provider/model-id>
---

You orchestrate a hardening cycle over code that **already exists**: attack it, fix what
breaks, attack again. You coordinate; each stage is run by the corresponding mode. This
command never builds new features.

Usage:
- /harden <target> [--budget=<seconds>] [--severity=<high|medium|low>] [--no-review]

## Input

Arguments: `$ARGUMENTS`

Parse and remove the flags first; what is left is the **target**:

- `--budget=<seconds>`: fuzz budget per target. Default 60.
- `--severity=<level>`: lowest severity that blocks and gets fixed. Default `high`
  (`critical` and `high` block; `medium` and `low` are only reported). With `medium`,
  `medium` findings are fixed too; with `low`, everything is.
- `--no-review`: skip the final review gate.

The target can be:

1. **Paths** (existing files or directories): scope is exactly those paths.
2. **A git range or ref** (`main..HEAD`, `HEAD~5`, a tag): scope is the files changed in
   that range, read-only (`git diff --name-only <range>`).
3. **A feature description** (free text): launch an `explore` subagent (read-only) to map
   the feature to its files and entry points, then show the list to the user in one
   short message and continue unless they correct it.

If the target is missing, ask before starting.

## Preconditions (check before launching anything)

1. `git status --short`. The working tree must be **clean**, so the fixes and the new
   adversarial tests are isolated from unrelated work in progress. If it is dirty, say
   so and ask whether to continue; never stash, reset or commit anything yourself.
2. `git rev-parse HEAD` and `git branch --show-current`. Record the base commit in
   `state.md`. Suggest working on a dedicated branch, but do not create one: branches
   belong to the `commit` stage.
3. **Spec.** Look, in this order: a path the user passed, the specification files that
   the commit flow leaves in `.agents/changes/*-specification.md` matching the feature,
   then `docs/`, `specs/`, `.scratch/`. If there is none, continue without one and say so:
   the adversary then derives invariants from signatures and documented behaviour, and
   its findings are capped at `high` and flagged `unconfirmed` unless a failing test
   reproduces them.
4. If the scope touches authentication, payments or personal data, warn the user and ask
   before continuing. Pass the answer in the adversary's brief.

## Run state, heartbeats and recovery

Follow `.opencode/commands/ship.md` unchanged for everything about the run directory,
`state.md`, `findings.json`, `events.jsonl`, `reports/adversary.md`, heartbeats, the
watcher and recovery, the severity mapping, and the adversary time-budget rule. Use the
same `.agents/ship/<run-id>/` layout and add these to `state.md`:

```md
Kind: harden
Scope: <paths | range | feature description and the resolved file list>
Base commit: <sha>
Blocking severity: <critical+high | +medium | +low>
```

## How to run each stage

Same hard rule as `/ship`: every stage runs in a visible subagent launched with the
`subagent` tool, with a self-contained brief and the standard run block (Run ID, Stage,
Attempt, State, Findings, Watcher session data, Heartbeat). The orchestrator never
attacks, fixes, tests or reviews inline. The valid agents are `adversary`, `build`,
`test` and `review` (plus `explore` for scoping and `general` as the documented
fallback).

Briefs:

- `adversary`: the spec (or "no spec"), `Scope:` (the paths, or the files from the
  range, or the file list resolved from the description), `Adversarial: yes`, the fuzz
  budget, the path of the previous adversary report if there is one, and the instruction
  to replay existing regression seeds first. There is **no diff**: tell it to attack the
  scoped files and their public callers instead. Do not pass anyone's opinion of whether
  the code is correct.
- `build`: **fix mode only.** Pass the open blocking findings, each with its
  reproduction (command, minimised input, failing test path, `file:line`, invariant).
  Rules for this run: make the smallest change that fixes each finding; do not add
  features or refactor beyond it; never delete, weaken or skip anything under
  `tests/adversarial/` or `fuzz/`; the failing adversarial test must pass because the
  code is right, not because the test changed. If a finding depends on a decision the
  spec does not settle (what *should* happen), do not guess: return it as
  `needs-decision` with the options.
- `test`: run the existing suite and add example-based tests only where the fix
  introduced a behaviour no test covers. Report regressions with `file:line`. Property
  tests and fuzzing stay with `adversary`.
- `review`: only at the end (see below). Pass the spec, the diff command
  (`git diff HEAD`, which holds the fixes and the new adversarial tests; untracked files
  included), the test state and the path of the adversary report.

## Flow

```
adversary -> build -> test -> adversary -> ... -> review
```

Per iteration (limit **3**):

1. **adversary**: attack the scope. From iteration 2 it replays the stored regression
   tests and corpus first, then attacks again. Write its report to
   `reports/adversary.md`, normalise its findings into `findings.json` (stage
   `adversary`) and update `state.md`.
2. **Decide.**
   - No open findings at or above the blocking severity, and no `BLOCKED`: leave the
     loop and go to the final review.
   - The adversary was `skipped` on the first iteration (no attack surface): stop,
     report why, and finish without changing anything.
   - `BLOCKED` (missing library, no toolchain, no permission): stop and report; ask the
     user for what is missing.
   - Otherwise continue.
3. **build** (fix mode) on the blocking findings. If it returns `needs-decision`
   findings, stop the loop, show the options to the user and wait.
4. **test**: run the suite. A regression goes back to `build` as a finding within the
   same iteration.
5. Next iteration starts again at 1, always with the replay.

**Stop conditions** (stop, summarise the state and ask how to proceed):

- 3 iterations used with blocking findings still open.
- **Stagnation**: the same finding (same invariant and location) reappears after two fix
  attempts. Report it as probably a design problem, not a patch problem.
- `build` reports `needs-decision` or `blocked`.

### Final review

After the loop ends green, unless `--no-review` was given, launch **one** `review`: the
fixes were written by `build` and are new code. It runs on the full uncommitted diff.
It passes with no `high` or `critical` findings across Standards, Spec and Adversarial
(findings the attacker refuted do not count). If it fails, the findings go to `build`,
which counts as one more iteration, and the cycle restarts from `test`. If the limit is
reached, stop as above.

## Pass/fail criterion

- `adversary`: passes when there are no open findings at or above the blocking
  severity, or it was validly `skipped`. A failing adversarial test is the expected
  signal and sends the cycle to `build`; an agent that could not run is `BLOCKED`.
- `test`: passes if all relevant tests are green.
- `review`: as in `/ship`.

When everything is green, offer to run `/mode commit` to close the work. Suggest the
`fix` branch type, since this is hardening of existing behaviour. **Do not run `commit`
automatically.**

## Final report

When done (or when stopping), reply with:

- Scope attacked and spec used (or "no spec").
- Iterations used and the result of each gate (pass/fail).
- Findings fixed: invariant, `file:line`, and the regression test that now guards it.
- Findings pending (medium/low below the blocking severity, `needs-decision`, or
  unresolved after the limit), each with its reproduction.
- Adversarial coverage: invariants covered, fuzz targets and time used, and what has no
  coverage and why.
- Next step: suggest `/mode commit`.

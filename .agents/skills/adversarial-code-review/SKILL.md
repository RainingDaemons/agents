---
name: adversarial-code-review
description: "Adversarial review of pending or committed changes: a reviewer sub-agent hunts for bugs backed by concrete counterexamples, then a fresh-context attacker sub-agent tries to break the reviewer's verdict (missed bugs, false positives). Also provides the attack-angle catalogue used to pick targets for adversarial tests. Use when the user asks for an adversarial or red-team review, or as the third axis next to code-review (Standards, Spec)."
metadata:
  author: rainingdaemons/agents
  version: "1.0"
---

Adversarial review of a diff. Its only job is to **break the code and the reviewer's confidence in it**. It does not fix anything.

Two roles, always in separate sub-agents with a fresh context window:

- **Reviewer**: finds bugs and reasons why the code does not work, each backed by a concrete counterexample.
- **Attacker**: receives the reviewer's report and tries to break it: bugs the reviewer missed, findings that are false positives, "looks fine" verdicts that are not.

The roles run **in sequence** (the attacker needs the reviewer's report), unlike the Standards and Spec axes of `code-review`, which run in parallel. One round only: no debate loops.

## Inputs

Reuse what the calling agent already pinned: the diff command, the commit list (may be empty in a pre-commit state), the spec source (may be missing) and, if provided, the **adversarial stage report** (invariants, properties, fuzz targets, results). Untracked files are part of the change; read them in full.

If the diff command or the diff itself is missing, stop and say so. Do not re-derive the fixed point on your own.

## Hard rules

- Read-only. No edits, no staging, no commits. Sub-agents are read-only too: say so in every prompt.
- Every finding carries a **counterexample**: a concrete input or state, the expected behaviour, the actual behaviour, traced through specific `file:line`s. No counterexample, no `critical`.
- Never invent a requirement. Expected behaviour comes from the spec, from documented standards, or from the evident contract of the code (name, types, docs, callers). Say which.
- Do not report style or convention issues here; they belong to the Standards axis.
- Report problems, do not propose patches beyond one line of direction.

## Severity and confidence

Each finding has both:

| Confidence | Meaning | Severity cap |
| --- | --- | --- |
| `traced` | A concrete input was followed through the code to a wrong result, crash or violated invariant | none |
| `speculative` | Plausible but not traced end to end, or depends on an unverified assumption | `major`, and flagged "needs executable repro" |

Severity: `critical` (wrong results, data loss or corruption, security hole, crash on reachable input), `major` (wrong behaviour on realistic edge cases, resource exhaustion, silent failure), `minor` (unlikely or cosmetic-but-incorrect).

## Process

### 1. Reviewer sub-agent

Prompt must include: the diff command and commit list, the spec (path or contents), the attack-angle catalogue below pasted in full, and the read-only reminder. Brief:

"Find bugs and reasons why this change does not work. For each finding give: ID (R1, R2...), severity, confidence, `file:line`, the counterexample (input -> expected -> actual, with the trace), and the spec line or contract it violates. List the angles you checked and found safe, with one line of evidence each. Do not report style. Under 400 words."

### 2. Attacker sub-agent

Start only after the reviewer returns. Fresh context. Prompt must include: the diff command, the spec, the **full reviewer report**, the catalogue, the adversarial stage report if there is one, and the read-only reminder. Brief:

"Break the reviewer's report. (a) Missed bugs: apply the catalogue to every place the reviewer did not mention or declared safe, and report new findings in the same format (A1, A2...). (b) False positives: for each reviewer finding, try to show its counterexample cannot occur (upstream guard, type constraint, unreachable path, caller contract). Mark it `upheld` or `refuted` and quote the `file:line` evidence. (c) Challenge every 'checked and safe' claim you can falsify. Under 400 words."

### 3. Coverage check of the adversarial tests (only if a stage report was provided)

Judge the report, do not re-run it. Flag:

- Spec requirements with no invariant behind them.
- **Vacuous properties**: the test reimplements the function under test, only asserts "does not throw" where the spec says more, or generates inputs that never reach the interesting branch.
- Untrusted-input entry points in the diff with no fuzz target and no stated reason.
- Fuzz budgets that were not used, or runs that stopped at the first crash without minimising.
- Skipped stages whose reason does not hold up.

### 4. Aggregate

Present under a single `## Adversarial` heading with these subsections, verbatim or lightly cleaned:

- `### Findings`: upheld reviewer findings plus attacker additions, ordered by severity, each with its counterexample.
- `### Refuted`: reviewer findings the attacker disproved, with the evidence. Kept visible so the calling agent does not spend an iteration on them.
- `### Test coverage`: the output of step 3, or "no adversarial stage report provided".

Do not merge these with the Standards or Spec axes and do not rerank across axes. End with one line: total findings (upheld / refuted), and the worst upheld issue.

## Attack-angle catalogue

Paste this list into both sub-agent prompts and into the adversarial test planning.

- **Boundaries**: empty, single element, max size, off-by-one, zero, negative, first/last, exactly-at-limit.
- **Numeric**: overflow and underflow, integer vs float, NaN and infinity, rounding, division by zero, unit mix-ups, precision loss.
- **Text and encoding**: unicode (combining marks, RTL, emoji, surrogates), invalid UTF-8, very long strings, leading/trailing whitespace, embedded NUL and newlines, case folding, locale.
- **Structure**: missing or extra fields, wrong types, duplicate keys, deeply nested input, cycles, huge collections, unsorted or duplicated items where order or uniqueness is assumed.
- **State and ordering**: calling twice (idempotency), out-of-order calls, reuse after failure, stale cache, partial updates, rollback on error.
- **Concurrency**: races, interleaving, double submit, lock ordering, shared mutable state, retries that duplicate effects.
- **Failure paths**: I/O errors, timeouts, partial writes, dependency down, error swallowed or mapped to success, resource not released on the error path.
- **Resources**: unbounded loops, allocation proportional to input, regex with catastrophic backtracking, quadratic behaviour on adversarial input.
- **Trust boundaries**: injection (SQL, shell, path traversal, template), authorisation checks skipped on a path, secrets in logs, input trusted after validation was bypassed, TOCTOU.
- **Contract drift**: callers of changed signatures or behaviour not updated, defaults changed, error types changed, serialisation formats not backward compatible.
- **Shell scripts**: unquoted expansions, filenames with spaces or leading dashes, glob characters, `set -e` surprises, pipelines hiding failures, unset variables.

## Why two roles

A single reviewer tends to approve what it cannot immediately fault and to report plausible bugs it never verified. The attacker removes both failure modes: it attacks the approval and it attacks the accusations. Only findings that survive with a counterexample should cost the build agent an iteration.

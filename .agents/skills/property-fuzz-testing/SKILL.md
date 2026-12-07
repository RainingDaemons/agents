---
name: property-fuzz-testing
description: "Write and run adversarial tests that try to break code: property-based tests (invariants that must always hold) and time-boxed fuzzing (random or malformed input at scale) with minimised, reproducible failures. Covers invariant derivation from the spec, a property catalogue, per-language tooling (Hypothesis, fast-check, proptest, cargo-fuzz, Atheris, Go native fuzzing), determinism, regression persistence and mutation checks. Use when attacking parsers, validators, serialisation, arithmetic, state machines or any code that handles untrusted input."
metadata:
  author: rainingdaemons/agents
  version: "1.0"
---

Executable adversarial testing. Example-based tests say "input 2 gives 4". This skill states **rules that must always hold** and lets a machine search for the input that violates them.

A failing property or a crashing fuzz input that exposes a real bug is the **correct outcome**. Report it; never fix it, never delete the test, never quarantine it.

## When it applies

Apply it to code where the input space is large or hostile:

- Parsers, deserialisers, format converters, template or query builders.
- Validators and sanitisers, authorisation and permission rules.
- Arithmetic, money, dates, units, rounding, pagination, sorting, diffing.
- State machines, caches, queues, idempotent operations, anything with encode/decode pairs.
- Rust `unsafe`, FFI, bounds-sensitive code.

Skip it, and say why, for: pure UI or styling, thin CRUD wrappers with no logic, generated code, docs, config-only changes, and flows that need real external services. Skipping with a reason is a valid result; padding with vacuous properties is not.

## Process

### 1. Derive invariants from the spec, not from the code

Read the spec and the public signatures first. Write the invariant list **before** reading the implementation in depth. Properties written by reading the code encode what the code does, including its bugs.

For each invariant keep: ID, the spec line or contract it comes from, the technique (`property`, `fuzz`, `example`, `none`) and the target file. A requirement with technique `none` needs a reason.

Property catalogue:

- **Round trip**: `decode(encode(x)) == x`, `parse(print(x)) == x`.
- **Idempotence**: `f(f(x)) == f(x)` (sort, normalise, trim, dedupe).
- **Invariants preserved**: output is sorted, length unchanged, set of elements unchanged, balance never negative, totals match the sum of parts.
- **Monotonicity and bounds**: more input never yields less output; results stay inside a stated range.
- **Commutativity, associativity, identity** where the domain promises them.
- **Oracle or differential**: compare against a slow obviously-correct version, a stdlib function or a previous implementation. Never against a copy of the code under test.
- **Metamorphic**: a known transformation of the input implies a known change in the output (double all prices, total doubles).
- **No crash on any input**: for fuzz targets. The weakest property; use it only where the spec says nothing stronger.
- **Error contract**: invalid input fails with the documented error, never with a panic, a hang or success.

### 2. Guard against vacuous properties

Before running, check every property against these:

- Does it reimplement the function inside the test? Rewrite it as an invariant or an oracle.
- Does the generator ever reach the interesting branches? Constrain or bias generators toward boundaries (empty, max, duplicates, unicode); count rejected samples.
- Can the property fail at all? Do a **mutation check**: break the implementation by hand in the copy a tool provides (or use `cargo mutants`, `mutmut`, Stryker on the touched files) and confirm at least one property fails. A surviving mutant means a weak property. Mutation tools never run against the real working tree in a way that leaves changes behind; if the tool cannot guarantee that, skip it and say so.

### 3. Property tests

Follow the repo's existing test runner, layout and naming. Put adversarial tests where the calling agent says, by default:

- `tests/adversarial/` for property tests.
- `fuzz/` for fuzz targets and corpora.

| Stack | Property testing | Fuzzing | Mutation |
| --- | --- | --- | --- |
| Python | Hypothesis | Atheris | mutmut |
| TypeScript / JavaScript | fast-check | Jazzer.js | Stryker |
| Rust | proptest (or quickcheck) | cargo-fuzz (libFuzzer, needs nightly) | cargo-mutants |
| Go | `testing/quick` or rapid | `go test -fuzz` | go-mutesting |
| Shell | no PBT: a Bats loop over a table of hostile inputs (spaces, newlines, leading `-`, empty, glob characters, unicode, very long) | none | none |

Rules:

- One property per test, named after the invariant ("sorting twice equals sorting once").
- Run enough examples to matter (hundreds, not the default of a handful) but keep the suite fast; state the number you used.
- Keep failures reproducible: persist the failing case (Hypothesis example database, `proptest-regressions/`, fast-check `seed` and `path` printed in the failure) and commit-ready as part of the test files.
- Shrinking is mandatory: report the **minimised** failing input, not the first one found.
- Use the repo's current library versions. If the library is not a dependency, **ask before installing it**.

### 4. Fuzzing

Only for targets that take untrusted or structured-but-hostile input: a function from bytes or strings to a result. Not for E2E flows, not for anything that needs a network, a database or real credentials.

- Write the smallest harness that feeds bytes to one function. Prefer structure-aware input (Arbitrary in Rust, FuzzedDataProvider in Python/JS) when raw bytes rarely get past validation.
- Seed the corpus with valid examples from the repo's tests and fixtures; they get the fuzzer past the front door.
- **Time-box every run**, for example 60 seconds per target, and state the budget: `cargo +nightly fuzz run <target> -- -max_total_time=60`, `go test -fuzz=FuzzX -fuzztime=60s`, and the equivalent flag for Atheris or Jazzer.js. Never run an unbounded fuzzer.
- Enable the detectors the stack offers (sanitisers in Rust or native extensions, assertion-heavy builds, timeouts to catch hangs, memory limits to catch blow-ups).
- On a crash, **minimise** (`cargo fuzz tmin`, libFuzzer `-minimize_crash=1`, or the tool's equivalent) and save the input under the target's artifacts directory.
- Turn each crash into a plain regression test that replays the minimised input, so the failure reproduces without the fuzzer.
- Run in a sandbox: no network, no real credentials, no writes outside the test and fuzz directories and the temp dir.

### 5. Report

For each finding give:

- ID (`A1`, `A2`...), severity (`critical`, `major`, `minor`), and the invariant it breaks (ID and spec line).
- The **minimised input** and the exact command that reproduces it.
- Expected vs actual, and the suspected location (`file:line`).
- The path of the failing regression test.

Then list: invariants covered, invariants without adversarial coverage and why, commands run with their result and budget actually used, and mutation-check outcome if you ran one. Do not claim a pass for a command you did not run.

## Hard rules

- Never edit production code to make a property or a fuzz run pass. Never loosen a property to turn a run green. A property may only be weakened if the spec was misread, and then say so in the report.
- Never use `skip`, `fixme`, `xfail` or `#[ignore]` on an adversarial test without asking, tied to an issue.
- Do not change CI config, install packages or enable nightly toolchains without asking.
- Never point generated or random input at production or at real third-party services. Payment, refund and money flows only through the application's own sandbox or test mode, never with real credentials.
- Keep seeds and example databases so the next iteration replays known failures first; it is cheaper and deterministic.

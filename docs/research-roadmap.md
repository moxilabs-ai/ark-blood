# ARK Blood — research roadmap

Status: proposed. Owner review required before implementation.

## In plain English

Explore whether Blood can provide small, verifiable building blocks for local-first systems. Begin with a synthetic packet validator and a finite workflow model, not a rewrite of an existing runtime. Publish reproducible evidence, including negative results.

## Research principles

- Scope and test every change. Correctness before performance.
- Treat typed effects and capabilities as explicit boundaries, not as a substitute for security review.
- Use synthetic data and invented public interfaces only. No private source, logs, contracts, credentials, or customer data.
- Keep experiments isolated from production. No production compatibility claim, deployment, or deadline dependency.
- Publish findings only after checking the evidence and disclosure boundary. No claim that this is an official Blood subproject.

## R0 — Toolchain and agent setup

Reference the [upstream README](https://github.com/anomalyco/blood), [agent skill](https://github.com/anomalyco/blood/tree/dev/skills/blood), and [package guide](https://github.com/anomalyco/blood/blob/dev/docs/guide/packages.md).

1. Choose a released toolchain and record its version, platform, source revision, and artifact checksum where available. Inspect the upstream installation instructions and installer before executing it; do not run an unreviewed remote script in an environment holding secrets.
2. Read the upstream skill from the matching source revision before writing Blood code. Record any differences between released and development documentation.
3. In a clean research workspace, scaffold a toy program with `blood new hello`; run `blood check`, `blood test`, and `blood run`. Record actual commands, exit codes, and versions.
4. Create a library package for the experiment (verify scaffold flags in the selected compiler's help). Pin dependencies and commit the lockfile if supported. Do not publish a tag until the project owner approves licensing and release scope.

Acceptance: a clean checkout reproduces a successful smoke test on at least one supported platform; unsupported platforms and setup failures are documented.

## R1 — Synthetic packet validator (first implementation task)

Implement a small deterministic validator for an invented versioned envelope, independent of any existing ARK packet format. Suggested fields: version, identifier, operation, requested capabilities, and bounded payload. Use explicit approval context and a tiny allowlist supplied by the caller. Parsing untrusted input must be separated from validation and execution; this experiment executes nothing.

Tests:
- Valid minimal envelope accepted; invalid syntax and missing, unknown, duplicate or wrongly typed fields denied according to a documented strict schema.
- Unsupported versions, unknown operations, excessive size, and ungranted capabilities rejected.
- Repeated validation of identical inputs and policy yields identical outcomes.
- Property tests generate valid and invalid envelopes; preserve minimized counterexamples and fixed seeds where available.
- No network, shell, privileged filesystem, or production dependencies.

Acceptance: standalone library and CLI demonstrate accept/reject with structured reason codes; tests pass against the pinned toolchain; malformed inputs fail closed. Document any assumptions about parser behavior and resource limits.

## R2 — Model-check a workflow

Define a bounded synthetic transition system, e.g. proposed → approved → running → verified or failed. Actions include request, approve, start, finish, revoke, and retry. Make the state bounds and assumptions explicit.

Candidate invariants: execution cannot start without approval and required capabilities; revoked authorization blocks a new start; a failed or unverified result cannot be treated as verified; illegal state transitions are rejected. Start with deliberately broken models to demonstrate counterexamples, then repair them. Compare the executable transition function against the model with tests to avoid proving a disconnected specification.

Acceptance: reproducible exploration reports include state/action bounds, verdicts, and counterexamples; label bounded results accurately and do not equate them with a proof of the production system.

## R3 — Benchmark and portability

Only after semantic correctness, benchmark the validator against a simple reference implementation with identical inputs, acceptance rules, and output. Publish fixtures or generators, CPU/OS/compiler settings, warmup, repeated measurements, elapsed time distributions, memory and binary size when measured. Include malformed inputs. Test a native build first; investigate WebAssembly separately without claiming cross-platform support until tested. Compare engineering time and test feedback, not only runtime speed.

## R4 — Review and decide

Record one of: continue, revise, pause, or archive. Consider language maturity, toolchain reproducibility, correctness evidence, engineering cost, and portability. Any production integration is a separate reviewed decision. Blood remains pre-alpha; its ownership checker has known limitations and crypto/TLS are unaudited. No security-critical use.

## Suggested agent workflow

One bounded task per branch; begin with R0, then R1. Review upstream documentation for the chosen version and define acceptance criteria before coding. Run relevant checks and tests, capture actual evidence, and open a PR with plain-English summary, changes, evidence, risks, and reviewer notes. Stop on unresolved permissions, toolchain incompatibility, budget limits, or missing approval. Never treat a generated example as tested evidence.

## Licensing and publication

This proposal does not select a license for Moxi Labs code. Obtain owner approval before adding a license or publishing a package. Blood dependencies are referenced, not vendored here. The upstream package system supports Git-based references; no central name reservation is assumed.

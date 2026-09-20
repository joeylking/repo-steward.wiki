# Validation and Readiness

Validation produces evidence. Readiness decides whether the evidence supports a proposal. Both are code with no judgment calls.

## Validation

Three checks run in the execute profile on a materialized snapshot: `go build ./...` with output to a tmpfs path, `go vet ./...`, and `go test -json ./...`. Each has its own timeout. The parser is fail-closed: a check is conclusive only when its exit code and its parsed output agree. Cases that make a check inconclusive rather than passing:

- timeout;
- truncated output;
- non-zero exit with nothing parsed;
- diagnostics on exit zero;
- a package that never reported a terminal event;
- non-JSON where JSON was expected.

A test package that fails to build prints text to stderr and no JSON events; that is parsed as a conclusive package finding, because the earlier behaviour, silence, let a broken test package look like a passing one.

Findings carry stable keys: package and message for build, package and position for vet, package and test name for test. Two validations on different trees can then be diffed. The set of findings present after a change and absent in the baseline is the introduced set, and its hash is what the policy's repair budget watches.

A validation record stores the tree hash, the configuration hash, the toolchain image digest, the runtime step id, and the full run. Records from a step that did not complete are never accepted.

## Baseline

The unchanged tree is validated first. A conclusive failure ends the run as `baseline_failing`; an inconclusive check ends it as `baseline_inconclusive`. Neither makes a model call or a mutation. The baseline findings are what "introduced" is measured against.

## Readiness

`proposal.Evaluate` runs against the current candidate tree and lists every failure it finds:

| Code | Meaning |
|---|---|
| `validation_missing` | no accepted post-change validation of exactly this tree under this configuration and toolchain |
| `validation_unclean` | a check was inconclusive |
| `validation_regressed` | a finding is present that the baseline did not have |
| `manifest_violation` | Gate B failed, or the target did not resolve |
| `protected_file_changed` | the diff against base touches a protected path |
| `scope_exceeded` | changed source files or lines exceed the hard limits |

Ready means the list is empty. `prepare_proposal` returns the list to the agent when it is not, so the agent can act on it; `validation_missing` after a normalization is the common case and the system prompt tells the model to validate again rather than give up.

## What readiness does not do

It does not check that the change is good. It checks that the change is exactly one eligible upgrade, that the toolchain accepts it, that nothing outside the allowed paths moved, that the size is bounded, and that the evidence is about this tree. The human reading the pull request decides whether the change is good. The point of readiness is that the human is never handed a claim the code cannot back.

## Repair budgets

Independently of the runtime's step and call limits, the policy aborts the run when the validation count reaches eight, or when three consecutive validations introduce the same findings. Both are visible in the run's events as policy aborts with a reason.

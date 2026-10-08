# Contributing

## Conventions

- **Standard library where possible.** The engine client and the GitHub client are minimal and dependency-free on purpose.
- **Fixed argument vectors, no shells.** Git and the toolchain run with explicit argv; there is no string that becomes a command.
- **Fail closed.** When a parser, a probe, or a verification cannot tell, the answer is inconclusive or refused, never passing.
- **Evidence over inference.** Recovery compares journals with hashes; it never concludes from an artifact merely existing.
- **Status language.** Documentation describes controls as Required, Implemented, or Verified with a test name. Nothing is described above its status.
- **No rates without files.** Any number about model behaviour points at a result file written by the harness.
- **No attribution lines.** Commits, pull requests, and files carry no tool or assistant attribution of any kind.

## Rules learned the hard way

- Never delete and recreate a path that a container has mounted within a run; use unique names. VM-backed engines cache lookups.
- Keep tool results free of run-specific values, or recordings and comparisons break.
- Register tools conditionally rather than changing a tool's shape, for the same reason.
- Build the binary for exit-code checks.
- Load rows before opening a transaction on the single SQLite connection; a query inside a transaction deadlocks.
- Restart a step's active-time clock on resume; time spent waiting for a human is not active time.

## Working with the runtime

Repo Steward pins a released version of agent-runtime. For local work on both, a `go.work` covering the two modules is convenient and should stay uncommitted. To bump the pin after a runtime release:

```sh
GOWORK=off go get github.com/joeylking/agent-runtime@v0.5.0 \
  github.com/joeylking/agent-runtime/bench@v0.1.1 \
  github.com/joeylking/agent-runtime/providers/ollama@v0.2.0 \
  github.com/joeylking/agent-runtime/providers/anthropic@v0.2.0
GOWORK=off go mod tidy
```

The benchmark vocabulary and the provider adapters are nested modules with
their own tags (`bench/v0.1.1`, `providers/ollama/v0.2.0`,
`providers/anthropic/v0.2.0`), so each is requested separately; `bench` has
no dependencies and moves independently of the core. Confirm new `go.sum`
lines against `https://sum.golang.org/lookup/<module>@<version>`. Run the bump with `GOWORK=off` so it resolves from
`go.mod` as CI does; an uncommitted `go.work` would otherwise shadow the
released tags.

Runtime abstractions are added only when this project needs them.

## Vulnerability work

The scan code keeps three rules: parse the scanner's output fail-closed, verify the scanner and the database on the host immediately before every scan and never rebuild on a mismatch, and pass any database text into a proposal only through the one bounding function. Its tests need the network; see [Testing](Testing) and [Vulnerability Scan Pipeline](Vulnerability-Scan-Pipeline).

## Adding a tool

1. Add the name to `steward/names`.
2. Implement it in `tools` with a schema that has `additionalProperties: false`, a side-effect class, and a timeout.
3. Add it to the right phase set in `policy`, and to the policy switch if it needs more than phase gating.
4. Write containment and rule tests.
5. If the tool is only sometimes present, register it conditionally so recordings stay valid.
6. Re-record and re-run benchmarks if its presence changes the request.

## Adding a fixture and scenario

1. Create the repository under `internal/fixture/testdata/fixtures/repos/<name>` with `go.mod.embed`.
2. Add any module versions under `modules/<path>@<version>`.
3. Run the fixture tests once to get the id, pin it in `fixture.json`.
4. Declare the scenario in `internal/scenario/testdata/scenarios/<id>.json` with expected and acceptable outcomes, allowed and required files, and oracles.
5. Run it in baseline and scripted modes, then in model mode.

## Before pushing

```sh
go vet -tags integration ./... && go vet -tags faultinject ./...
go test -race ./...
go test -tags faultinject ./internal/manifest/ ./internal/proposal/
go test -tags integration -p 1 ./...
```

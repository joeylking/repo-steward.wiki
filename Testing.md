# Testing

Tests are organized by what they need. Most need nothing but Go and Git. Some need a container engine. A few need a specially built binary.

## Unit

```sh
go test -race ./...
```

Fast, hermetic, no engine. Covers the Git wrapper, fixtures and pinned ids, snapshots and materialization, the module proxy, profile refusals, validation parsing, gate rules, readiness, policy (as agent-runtime `testkit` conformance tables and never-assertions over the real tool specs), tools containment and schema fuzzing, the fake GitHub server, publication reconciliation, locks, and the CLI's argument handling.

## Integration

```sh
go test -tags integration -p 1 ./...
```

Runs against a real engine: sandbox guarantees, cold-cache inspect, baseline maintain, scripted scenarios, model mode from recordings, publication end to end against the fake API and a bare repository, approvals across processes. `-p 1` because the inspect path reaps every labelled container. Temporary directories come from `testtmp`, rooted under the home directory so a VM-backed engine can see them. The pinned image must be pulled first.

## Fault injection

```sh
go test -tags faultinject ./internal/manifest/ ./internal/proposal/
```

The build tag compiles fault points into the binary; `REPO_STEWARD_FAULT=<point>` makes the process exit there. Tests build the binary, run it to a fault point, run recovery, and assert the journal and the workspace agree. Publication interruption tests in the integration job use the same binary.

## Replay

Model mode in CI uses recordings with the server pointed at a closed port. A miss fails; a live call cannot happen.

## Smoke steps

The CI workflow runs the quick start on fixtures with a built binary and checks exit codes. It must be a built binary: `go run` reports every non-zero exit as 1.

## Smoke against public modules

```sh
go test -tags smoke -count=1 -p 1 -v ./internal/smoke/
```

Clones pinned public repositories and runs the deterministic pipeline through the real module proxy. Needs the network and the pinned images for Go 1.25 and 1.26. Runs in its own workflow on demand and weekly.

## Live model runs

Not in CI. Locally, with Ollama running:

```sh
go run ./cmd/repo-steward bench run -mode model -model ollama:qwen3:30b-a3b -scenarios S1,S2
```

## Re-recording

After any change to the system prompt, a tool description or schema, or a tool result shape:

```sh
go run ./cmd/repo-steward maintain <fixture-dir> -mode model -model ollama:qwen3:30b-a3b \
  -record internal/steward/testdata/recordings/qwen3-30b-a3b/<fixture> -fixture-proxy <proxy>
```

Then re-run the benchmarks so the committed results match the committed prompt.

## What a change should come with

A control gets a named test, and the status table in `docs/status.md` points at it. A recovery path gets a fault point and an interruption test. A new fixture gets a pinned id. A new scenario gets an expectation and, where the agent could cheat, an oracle.

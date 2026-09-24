# Roadmap and Status

## Released: v0.1.0

Milestones 0 through 5 are complete. The shipped `docs/status.md` lists every control with its status and test reference.

| Milestone | Delivered |
|---|---|
| 0 | Git wrapper, fixtures with pinned ids, exact snapshots, container profiles, fail-closed validation, offline module proxy, OS locks, `inspect` |
| 1 | baseline pipeline, manifest staging and gates, promotion journal with fault-injected recovery, bound validation, readiness, frozen proposals, scripted mode, tools and policy, approvals and resume across processes |
| 2 | model interface and accounting in the runtime, Ollama adapter, model mode, recording and replay in CI, benchmark harness with explicit-denominator scoring |
| 3 | publication: destination verification, proposal-bound approval, journaled push and pull request, reconciliation, fake GitHub server, interruption tests |
| 4 | eleven scored scenarios with hidden oracles, six more fixtures, `bench summarize`, committed results |
| 5 | time limits and approval expiry in the runtime, security and architecture documents, decision records, tagged releases |

## Done since v0.1.0

- **A publication run against github.com**, 2026-09-22, on a private repository of the author's. It confirmed the real API and pull request flow and exposed one bug, a destination parsed from the origin remote was not persisted for resume, now fixed with a regression test.
- **Pinned smoke scenarios against public modules**, 2026-09-24. Five scenarios on labstack/echo, go-playground/validator, and schollz/progressbar at pinned commits, run through the public module proxy on demand and weekly. They exposed two defects the synthetic fixtures had hidden: library-only modules could not be built, and a `go.mod` under `_examples` was refused as a nested module. Both fixed with unit tests. See [Fixtures, Scenarios and Benchmarks](Fixtures-Scenarios-and-Benchmarks).

## Awaiting a decision

These are ready to run and are held for an explicit go-ahead, because each reaches outside the machine or costs money.

- **One budgeted paid-provider measurement.** An opt-in flag, a key in the environment, the runtime's cost cap, and a result file, to compare a frontier model with the local ones on the same scenarios.

## Candidates for later

In no committed order, each to be justified by a need:

- a larger and less synthetic scenario corpus;
- a second upgrade per run, or multiple dependencies, under the same gates;
- a second ecosystem, which would mean new manifest gates and validation parsers but the same runtime, sandbox, and publication path;
- a blob table for large tool outputs in the runtime;
- an OpenTelemetry exporter for the event log.

## Not planned

Multi-agent orchestration, a service or daemon mode, a web interface, a shell tool, reading configuration from the target repository, auto-merge, or any path that publishes without a human approval.

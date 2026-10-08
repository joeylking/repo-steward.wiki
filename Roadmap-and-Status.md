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
- **The budgeted paid-model measurement**, 2026-09-24: Claude Sonnet 5 on all eleven scenarios under a $5 cap, $4.41 estimated spend. Four of five proposals, four of six refusals, three failures at limits, zero false successes. See [Evidence and Benchmark Results](Evidence-and-Benchmark-Results).
- **The runtime's released modules adopted**, 2026-09-25. The adapters, renderer, trace writer, operator read models, and approval helpers this repository had built for itself now come from agent-runtime, pinned at the released `v0.2.0` with the provider adapters at their nested tags `providers/ollama/v0.1.0` and `providers/anthropic/v0.1.0`. baseline, scripted, and qwen3:30b-a3b were re-measured on that pin; the prompt and tool shapes did not change. See [Evidence and Benchmark Results](Evidence-and-Benchmark-Results).
- **Re-pinned to agent-runtime v0.3.0**, 2026-10-01, with the provider adapters at their nested tags `providers/ollama/v0.2.0` and `providers/anthropic/v0.2.0`. The runtime release adds a per-run database lease: `resume` against a run whose lease is still live, because the process executing it is still working or because it crashed and the lease has not yet expired (30 seconds by default), now reports who holds it and until when instead of racing it. Decision arguments that do not parse as JSON are now carried out of band rather than inside `args`; `runs show` and the agent's own rendering read them through the runtime's `render.Args`, unchanged for a conversation already recorded. `steward.db` is created owner-only regardless of which store opens it first. Prompts, tool descriptions, and tool result shapes did not change, so recordings keep replaying. See [Runs, Approvals and Resume](Runs-Approvals-and-Resume) and [Reliability and Recovery](Reliability-and-Recovery).

- **agent-runtime v0.3.1 adopted**, 2026-10-02, with `bench/v0.1.0`; the provider adapters stay at `v0.2.0`. Benchmarks are scored with the runtime's `bench` module: the six scores are declared as its outcome set, the committed result files were converted to its format once and mechanically with no number changed, and `bench summarize` now refuses results from different commits unless given `-mixed-commits`. The policy tests are the runtime's `testkit` conformance tables over the real tool specs, with never-assertions over generated arguments, and the tool schemas are fuzzed. `approve`, `reject`, and `cancel` go through the runtime's `approver`, printing the approval before deciding and binding the decision to the hash printed. Prompts, tool descriptions, and tool result shapes did not change, so recordings keep replaying. See [Evidence and Benchmark Results](Evidence-and-Benchmark-Results) and [Runs, Approvals and Resume](Runs-Approvals-and-Resume).
- **agent-runtime v0.3.2 adopted**, 2026-10-03, with `bench/v0.1.1`; both are additive patches. `cancel` reads the run it prints through the approver's `Run` (`approver.RunReader`) instead of opening the store itself, the policy test's stand-in destructive tool is the runtime's `testkit.StandIn`, and the benchmark means table now spells out mixed reached states (the S2 and S3 rows). Prompts, tool descriptions, and tool result shapes did not change, so recordings keep replaying.
- **agent-runtime v0.4.0 adopted**, 2026-10-05, with `bench/v0.1.1` and the providers at `v0.2.0`; additive for a Driver consumer. One new behaviour: a number literal longer than 10,000 characters, or with an exponent beyond ±10,000, is refused where consumer JSON enters (an `invalid_decision`). Prompts, tool descriptions, and tool result shapes did not change, so recordings keep replaying.
- **agent-runtime v0.5.0 adopted**, 2026-10-08, with `bench/v0.1.1` and the providers at `v0.2.0`. The runtime's migration 6 chains the audit events and records tool specs and policy identity, so the first open of an existing `steward.db` migrates it: stop every older `repo-steward` process and `agentrt` binary first, because an older binary's events would carry no hash and a v0.4.0 binary refuses a migrated database. A policy now receives arguments and schema in the runtime's canonical `PolicyJSON` form; Repo Steward's policy unmarshals them, so it is unaffected and recordings replay unchanged. The policy names itself (`PolicyID`) so runs record which policy decided them.

- **Repair measured on real repositories**, 2026-10-03: three on-demand scenarios (`TestRepair`) on mcp-openweather, awsoremod/mcp, and dictionary. qwen3:30b-a3b repaired none of the breaks, 0 of 9 runs, all ending on three consecutive failed steps with no edit attempted. The measurement exposed a sandbox defect (post-run engine calls shared one 30-second budget), now fixed with each call given its own. See [Evidence and Benchmark Results](Evidence-and-Benchmark-Results#repair-on-real-repositories).
- **Hardening before automatic upgrades**, 2026-10-03: a new build cache for every validation, an owner-only data directory, the `acquisition_failed` outcome (`maintain` exit 6) when the module proxy is unreachable, and build caches removed through a container when the host cannot (native Linux). See [Security Model](Security-Model) and [Sandbox](Sandbox).
- **Vulnerability reporting**, 2026-10-04: `vulns` scans a repository with a pinned govulncheck against a verified snapshot of the Go vulnerability database and reports what it finds; a `tool` sandbox profile builds the scanner, and the scanner and database are mounted read-only into execute. Report-only. See [Vulnerabilities: Reporting and Fixing](Vulnerabilities).
- **Vulnerable selection**, 2026-10-04: `maintain -mode baseline -select vulnerable` picks the lowest eligible upgrade that clears an advisory, direct or indirect, scans the result again, and proposes it only if the advisory is gone and nothing new appeared. Only baseline mode does this; the agent modes refuse the flag, and standard-library findings are reported but not fixable. A real advisory is fixed in the network smoke test `TestSmokeVulnerable` (labstack/echo v4.15.4, GO-2026-5970). Native Linux Docker has not yet run these scan paths. See [Vulnerability Scan Pipeline](Vulnerability-Scan-Pipeline).
- **A version cooldown**, 2026-10-04: `-min-age`, 72 hours by default, on `maintain` and `inspect`; waived for the version that clears an advisory. A change in default behaviour.

## Awaiting a decision

Nothing at the moment. A second measurement of any paid model costs money and is run only on request.


## Candidates for later

In no committed order, each to be justified by a need:

- vulnerability selection in the agent modes, which changes what the model sees, so recordings would be re-recorded;
- a prompt revision from the Sonnet 5 logs: keep more tool results in context, and stop long text deliberation; this invalidates recordings and results;
- a larger and less synthetic scenario corpus;
- a second upgrade per run, or multiple dependencies, under the same gates;
- a second ecosystem, which would mean new manifest gates and validation parsers but the same runtime, sandbox, and publication path;
- a blob table for large tool outputs in the runtime;
- an OpenTelemetry exporter for the event log;
- serving the runtime's approval webhook from repo-steward; the runtime's `examples/approver` already serves `steward.db` with no code here, but a reject or cancel through it skips repo-steward's own task bookkeeping.

## Not planned

Multi-agent orchestration, a service or daemon mode, a web interface, a shell tool, reading configuration from the target repository, auto-merge, or any path that publishes without a human approval.

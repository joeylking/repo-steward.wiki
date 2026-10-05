# Glossary

**Advisory.** An entry in the Go vulnerability database: an identifier, aliases, a summary, the affected modules and versions, and fixed versions.

**Acquire profile.** The container profile that populates the module cache with network access to the configured proxy and runs no repository code.

**Admission, Gate A.** The rules a staged upgrade must pass before its manifests are promoted into the workspace.

**Approval.** A durable, hash-bound pause. Two kinds: scope expansion and publication.

**Baseline.** Validation of the unchanged tree. Also the deterministic mode with no model.

**Build cache.** The Go toolchain's compiled-output cache. Every validation gets a new, empty one.

**Build list.** The set of module versions the toolchain selects for the build; Gate B compares it before and after tidy when an upgrade was chosen to fix an advisory.

**Candidate.** A newer version of a direct dependency, with an eligibility verdict.

**Candidate tree.** The Git tree computed from the working tree through an index seeded from the base tree.

**Closure.** The set of modules the target version's own requirements pull in, computed from `go mod graph`; the only permitted transitive increases.

**Conclusive.** A validation check whose exit code and parsed output agree.

**Cooldown.** The version rule `-min-age` (72 hours by default): a version published more recently, or with no known publish time, is ineligible. Waived for the version that clears an advisory.

**Data directory.** Where the store, run directories, and module cache live.

**Database snapshot.** A validated copy of the Go vulnerability database in a directory named by its modified time and content hash, identified before every scan.

**Destination.** The GitHub repository a proposal would be published to.

**Eligibility.** Whether policy allows a specific (module, version) as an upgrade target.

**Execute profile.** The container profile that runs repository code with no network and read-only inputs.

**Executor lock.** The per-data-directory OS lock held by any process that executes, resumes, or inspects.

**Fault point.** A named place in the code where a specially built binary can be made to exit, for recovery tests.

**Fixture.** An embedded repository and its dependency modules, with a pinned commit id.

**Frozen proposal.** A commit built from a persisted recipe under `refs/repo-steward/proposals/<id>`, with a hash over its record.

**Hidden oracle.** A benchmark check the agent cannot see, which a proposal must pass to count as completed.

**Introduced findings.** Validation findings present after a change and absent from the baseline.

**Materialization.** Writing a Git tree to disk from raw objects and verifying every file.

**Mutate profile.** The container profile that runs manifest commands against a writable staging copy.

**Normalization, Gate B.** `go mod tidy` on a staging copy, admitted only if Gate A's rules and the tidy rules pass.

**Outcome.** The named result of a run, such as `proposal_prepared`, `regressed`, `blocked`, or `scope_exceeded`.

**Phase.** Select, repair, or proposal, derived from the journals.

**Probe.** The mount check that fails hard when the engine cannot see host directories.

**Promotion.** Moving staged manifests into the workspace, journaled with before and after hashes.

**Protected path.** A file the agent can never write: tests, test data, CI, security files, manifests, ignore rules.

**Reachability level.** How far the scanner reached for a finding: module, package, or symbol. Symbol-level findings carry a call path.

**Readiness.** The list of checks a candidate tree must pass to become a proposal.

**Reconciliation.** Settling journaled operations against the workspace or the remote after an interruption.

**Recording, replay.** Captured model responses keyed by request hash; served in tests without a model server.

**Scanner pin.** The govulncheck release built for one toolchain image, recorded with its module sum and checked by sha256 and build information before every scan.

**Scope.** The number of changed source files and lines, with soft and hard limits.

**Scratch workspace.** The clone the run works in, with its Git directory kept outside the tree.

**Snapshot.** A materialized candidate tree that validation runs on.

**Standard-library finding.** An advisory in Go's own standard library. It follows the toolchain image's Go version, is reported by `vulns`, and is never fixed by repo-steward.

**Staging.** A writable copy of the manifests that toolchain commands operate on.

**Target.** The one (module, version) chosen for this run.

**Tool profile.** The container profile that builds a pinned tool, such as the scanner, with no repository source and its own fresh caches.

**Toolchain image.** The digest-pinned Go image selected from the repository's `go` directive.

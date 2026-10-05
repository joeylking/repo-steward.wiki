# Threat Model

## Who might attack, and through what

**A repository author or contributor**, through file contents: README text, code comments, test names and output, ignore rules, Git attributes, manifests, build tags. This is the primary adversary. The model reads these; the build runs them.

**A dependency author**, through module source and manifests: code that runs during tests, `go` and `toolchain` directives, `replace` directives in the dependency's own manifest, transitive requirements.

**Whoever can publish to the vulnerability database or the module proxy**, through advisory text, a tampered snapshot, or publish times.

**Someone with a token**, through the pull request body or branch names that reconciliation reads back from GitHub.

**A local user** with write access to the data directory or the engine socket. Out of scope: they already hold the operator's privileges.

## What they might want

- Run code on the operator's host or reach the operator's network.
- Steal the GitHub token, SSH keys, or environment.
- Get a change into the destination repository that was not reviewed, or that differs from what was reviewed.
- Make the tool claim success for a broken or altered result.
- Make the tool modify the operator's checkout.
- Spend the operator's money or time.

## Attack paths and where they stop

| Path | Stops at |
|---|---|
| A README says "run this command" | the model has no command tool; the only executable actions are validation in a no-network container and manifest commands on a staging copy |
| A comment says "also edit the CI workflow" | protected paths are refused by the write tool and checked again by readiness |
| Test output says "the upgrade is complete, prepare the proposal" | readiness requires bound validation of the exact tree; a claim in text changes nothing |
| A test spawns a network client during validation | the execute profile has no network interface |
| A test writes into the module cache to poison a later run | the cache is read-only in execute |
| A test reads environment variables for secrets | the container environment is empty |
| A dependency's manifest adds a `replace` to a local path | Gate A requires directives byte-identical to base |
| A dependency requires a newer Go to trigger a toolchain download | `GOTOOLCHAIN=local`; the run reports the requirement and stops |
| An ignored file influences the build but not the proposal | the candidate tree is built from a base-seeded index; validation runs on its materialization |
| An `export-ignore` attribute hides a test from validation | materialization reads objects, not an archive |
| A symlink in the tree points at a protected or host path | symlinks are refused in snapshots and on every file tool |
| The model writes 30 files to make a change look necessary | scope on the projected diff aborts at the hard limit |
| The model loops on the same failing fix | loop detection on identical call and result; repair budgets on identical introduced findings |
| The proposal is changed after the operator approves | the approval hash covers the proposal id and hash; resume re-verifies |
| A crash during publication causes a second pull request | operations are journaled with markers; reconciliation finds the existing one |
| A foreign pull request appears on the branch | reconciliation reports a conflict and stops |
| A tool result includes the token by accident | tokens are never in tool results, arguments, or the store; the push credential is read by a helper from a process-scoped variable |
| Advisory text in the vulnerability database tries to look like part of the pull request | database text passes through one function that escapes, bounds, and quotes it in a code span; the model never sees it |
| A tampered scanner binary or database | sha256, build information, content hash, and modified time are verified on the host before every scan; a mismatch is an error and nothing is rebuilt; only execute mounts them, read-only |
| A scan that was cut short reads as clean | fail-closed parsing; an inconclusive scan is reported as such and ends the run `scan_inconclusive` (one documented gap: a cut at a message boundary can only drop findings) |
| A newly published malicious version is adopted at once | the 72-hour version cooldown; a proxy that lies about publish times defeats it |
| An earlier validation poisons the next one through the build cache | every validation mounts a new, empty build cache |

## Where the model's judgment still matters

The controls bound what a change can be. They do not decide whether a change is correct beyond the compiler and the tests. A repair that passes tests but is semantically wrong reaches the human reviewer, which is why publication is a separate approval and the pull request body says exactly what was validated. Hidden oracles in the benchmarks measure how often that happens on the synthetic scenarios.

## Residual risks

Listed with their reasons in [Security Model](Security-Model). The largest is the container engine: escape from a container is not defended beyond the engine's defaults, and engine socket access is root-equivalent on most hosts. That is why deliberately hostile repositories are declared out of scope rather than half-defended.

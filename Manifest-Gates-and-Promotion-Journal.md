# Manifest Gates and Promotion Journal

The agent never edits `go.mod` or `go.sum`. Manifests change only through the Go toolchain, on a staging copy, and the result is admitted into the workspace only after explicit rules pass.

## Staging

`apply_upgrade` and `normalize_manifests` copy the manifests into a staging directory mounted read-write in the mutate profile and run `go get` or `go mod tidy` with `-modfile` pointing at the copy. The source snapshot stays read-only. The toolchain writes what it wants; the gates decide whether it lands.

## Gate A: admission after `apply_upgrade`

Compared with the base manifests, the staged manifests must satisfy:

- exactly the eligible target module is at exactly the requested version;
- no module is at a lower version than before;
- every other version increase is within the closure computed from `go mod graph`, that is, required by the target's own requirements;
- no direct dependency is added or removed;
- `replace`, `exclude`, `retract`, `go`, and `toolchain` directives are byte-identical to the base;
- the module path is unchanged.

Any violation is `admission_refused` and nothing is promoted.

## Gate B: normalization after `normalize_manifests`

Gate A's rules again, plus: the target is still a direct dependency, not demoted to indirect by tidy; a second tidy changes nothing; `go mod verify` passes against the cache; and the target resolves to the requested version. Violations are `normalization_refused`.

### Build-list rules (vulnerable selection)

When the upgrade was chosen to fix an advisory, Gate B also compares the build list the toolchain selects before and after tidy. The target must be selected at exactly its version, every other module that enters or moves up must be in the target's closure, and nothing moves down. A tidy that drops an indirect requirement and so reselects the vulnerable version is refused, which a plain upgrade check would not notice. The rules are verified by `TestVerifyBuildList` and, against the real toolchain at the gates, by `TestBuildListGate_TidyDroppingAnIndirectTargetIsRefused` (fixture `indirect-dropped`). A scan cannot reach that case today: govulncheck reports only modules whose packages it loads, and tidy keeps the requirement of every such module.

## Promotion journal

Moving staged manifests into the workspace is two file writes that a crash can split. Before the first write, a promotion row records the kind, the target, the SHA-256 of both manifests before and after, and the staging directory. The status moves through promoting, then promoted or aborted.

Recovery reads the row and hashes the current workspace manifests:

| Journal status and workspace state | Action |
|---|---|
| staged, never started | aborted |
| both files at the before-hashes | nothing changed; aborted |
| `go.mod` at after, `go.sum` at before | `go.sum` is taken from the retained staging copy if it matches the journal; promoted. Without a matching staging copy this is a conflict, because `go.sum` bytes cannot be derived from a hash |
| both files at the after-hashes | promoted |
| anything else | conflict; the run stops |

A conflict is a state the journal cannot explain, and the program stops rather than guess.

Once an upgrade promotion is in flight, selection is closed: a second `apply_upgrade` is denied for the rest of the run.

## Fault injection

Five fault points sit around the promotion writes. Under the `faultinject` build tag, `REPO_STEWARD_FAULT=<point>` makes the process exit at that point, and the test then runs recovery and asserts the workspace is at exactly one of the two hashed states with the journal agreeing. The same technique covers proposal freezing and publication.

```sh
go test -tags faultinject ./internal/manifest/ ./internal/proposal/
```

## Why gates instead of trusting the toolchain

`go get` does what the module graph requires, which can include changes nobody asked for: a transitive bump that pulls a new major, a direct dependency dropped because tidy no longer sees an import. The gates express what an upgrade of one dependency is allowed to mean. Because the rules compare against the base, a repository that already has a `replace` directive keeps it, but the run can never introduce, alter, or remove one.

# Sandbox

Every command that runs the Go toolchain against a repository runs in a container created through the Docker Engine API. The engine can be Docker Desktop, OrbStack, Colima, or Rancher Desktop; only the socket matters.

## Why containers, and why through the API

A subprocess with restrictions on the host would still share the host filesystem, network, and environment. A container gives a separate root filesystem, a separate network namespace that can be disabled, an empty environment, and resource limits, all enforced by the engine rather than by this program. Talking to the engine over its API instead of shelling out to the `docker` binary keeps the argument shape explicit and avoids inheriting whatever the CLI reads from the user's configuration.

The client in `sandbox/dockerapi` implements only what is needed: create, start, wait, logs, remove, list by label, and inspect. It has no dependencies.

## Profiles

| Profile | Source snapshot | Module cache | Staging | Network | Runs repository code |
|---|---|---|---|---|---|
| acquire | read-only | writable | none | as configured, proxy only | no |
| mutate | read-only | writable | read-write copy of the manifests | as configured | no |
| execute | read-only | read-only | none | none, enforced by the engine | yes |

The separation is the security argument in one table. The profile that runs repository code has no network and cannot write anything that persists. The profiles that need the network run only the toolchain's own module commands, never a build or a test.

## Common settings

Every container gets: an empty environment with only the variables the profile sets, an unprivileged user, all capabilities dropped and no new privileges, a read-only root filesystem, a tmpfs at `/tmp` mounted with exec because the toolchain builds test binaries there, a per-invocation build cache directory, cpu, memory, and pids limits, an in-container timeout that kills and removes the container, and a label that identifies it as this program's so orphans can be reaped.

Environment in the containers: `GOFLAGS=-mod=mod`, `GOTOOLCHAIN=local`, `GOPROXY` set to the configured proxy with no direct fallback, `GOSUMDB` on unless a fixture proxy is in use, `GOPRIVATE` empty, `GOMODCACHE` pointing at the mounted cache, `GOCACHE` at the build cache, `HOME` and `TMPDIR` under `/tmp`.

## The mount probe

VM-backed engines share only some host paths with the virtual machine. A bind mount of an unshared path does not fail; it silently appears empty. Validating an empty directory would pass with zero packages and produce a false claim. So before any profile runs, a probe writes a uniquely named marker file into each host directory the run will mount, starts a container that lists them, and fails hard if any marker is missing. The marker name is unique per probe because some engines cache path lookups and a reused name could report a stale result.

## Rules that came from real failures

- **Never delete and recreate a mounted path within a run.** Path caching in the VM can leave a container looking at the old inode. Snapshot directories, staging directories, and build caches all get unique names.
- **Build output goes to `/tmp`.** `go build ./...` writes into the package directory, which is read-only; the validator passes `-o` to a tmpfs path.
- **Test setup failures are on stderr only.** `go test -json` reports a package that fails to build as text, not as a JSON event; the parser treats that as a conclusive package finding rather than silence.
- **Output is capped.** Stdout and stderr are bounded and the truncation is flagged. A truncated validation is inconclusive, never passing.

## Orphans and locks

Containers carry a label with the run id. `inspect` and `maintain` reap any labelled container left by a crashed process before starting. Because reaping is global, integration tests run serially.

## Toolchain images

The image is `golang:<minor>-bookworm` pinned by digest, selected from the repository's `go` directive. A directive outside the table is a refusal. `GOTOOLCHAIN=local` means the toolchain never downloads a newer Go inside the container; a dependency that needs one fails at `go get` and the run reports `requires_newer_toolchain`. Runs never pull images; `-pull` or `docker pull` does that once.

## Tests

Integration tests under `-tags integration` exercise each guarantee against a real engine: no network in execute, source and cache read-only, environment built from scratch, timeout kills and removes, output cap flags truncation, orphans reaped, probe detects an unshared directory. They run with `-p 1` because reaping is global, and their temporary directories live under the home directory so a VM-backed engine can see them.

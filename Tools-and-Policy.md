# Tools and Policy

The agent acts only through tools. The policy sees every tool request, with its parsed arguments, before it runs. Read these two packages together: the argument shape of each tool is what makes the policy able to say something about it.

## The tool set

| Tool | Class | Phase | What it does |
|---|---|---|---|
| `get_repository_profile` | read-only | all | module path, Go version, requirements, protected paths |
| `list_candidates` | read-only | all | outdated direct dependencies, every newer version, and its eligibility with reasons |
| `read_file` | read-only | all | a text file from the working tree, with a notice that the content is data |
| `list_directory` | read-only | all | entries of a directory; `.git` never appears |
| `search_files` | read-only | all | Go regular expression search over text files |
| `read_dependency_source` | read-only | all | a file or directory inside a module version in the cache |
| `git_diff` | read-only | all | unified diff against the base commit with per-file statistics |
| `apply_upgrade` | local mutation | select | `go get` on a staging copy, Gate A, journaled promotion |
| `write_file` | local mutation | repair | full-content write of one source file, atomic, scoped, protected paths refused |
| `normalize_manifests` | local mutation | repair | `go mod tidy` on a staging copy, Gate B, journaled promotion |
| `run_validation` | read-only | repair | build, vet, test on the exact current tree; reports introduced findings |
| `prepare_proposal` | local mutation, terminal unless publishing | repair | readiness, then a frozen proposal commit |
| `publish_proposal` | remote mutation, terminal | proposal | push and pull request; registered only with `-publish` |
| `report_blocked` | terminal | all | end the run with a stated reason |

Every tool has a JSON schema with `additionalProperties: false`, a side-effect class, and a timeout. The runtime validates arguments against the schema before the policy sees them.

Tool results carry nothing run-specific: no run ids, no absolute paths, no timestamps. That keeps the model's requests identical across runs, which is what makes recordings replayable and results comparable.

## Containment inside the read and write tools

Paths are resolved through an `os.Root` on the working tree. A path with a symlink component, a traversal, or `.git` is refused before any file is opened. After that, protected paths are matched lexically against the glob list. Writes go to a temporary file and are renamed into place. An ignored path cannot be written as a new file; a tracked file that matches an ignore rule can, because tracked files are not subject to ignore rules.

## The policy

`policy.Steward` wraps the runtime's default policy and answers first:

1. **Phase gating.** Each phase has an allowed set. Select: read-only tools, `apply_upgrade`, `report_blocked`. Repair: read-only tools, `write_file`, `normalize_manifests`, `run_validation`, `prepare_proposal`, `report_blocked`. Proposal: read-only tools, `publish_proposal`, `report_blocked`. Anything else is denied with the phase named.
2. **`apply_upgrade`.** The module and version must be an eligible target exactly; the reasons for ineligibility are in the denial. Selection is closed once a promotion is in flight.
3. **`write_file`.** The projected diff after the write is computed before anything lands. Within soft limits: allow. Beyond soft but within hard, and no expansion granted or requested yet: require a scope-expansion approval whose presentation states the numbers. Expansion already granted: allow up to the hard limits. Beyond hard: abort the run as `scope_exceeded`. The tool itself refuses protected and uncontained paths regardless.
4. **`run_validation`.** Abort when the validation count reaches the budget, or when the last three validations introduced the same findings.
5. **`publish_proposal`.** Always require a publication approval whose capability names the frozen proposal's id and hash.

Everything else falls through to the runtime's default policy, which allows read-only and local mutations and requires approval for remote mutations.

Denials return to the agent as failed observations with the reason; aborts end the run. Both are events in the log, and the benchmarks count them.

## Why the model cannot reach the policy

The policy is constructed by the steward from session facts and handed to the runtime. The model receives tool specifications and tool results. There is no tool that reads or changes the policy, scope, budgets, or eligibility, and no path by which repository content becomes configuration.

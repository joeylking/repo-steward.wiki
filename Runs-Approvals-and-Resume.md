# Runs, Approvals and Resume

Every `maintain` invocation is a run with a persistent identity. Runs are designed to stop and continue across processes: a pause for a human, a crash, or a reboot never loses the work or the record of it.

## What a run persists

Under the data directory, one SQLite file holds the runtime's runs, steps, approvals, model calls, and events, and Repo Steward's tasks, promotions, validation records, proposals, and publication operations. Each run also has a directory with its scratch clone, snapshots, staging area, and a per-run lock file. The options a run started with and the candidate facts it discovered are persisted at start, so a later process resumes it under the same configuration.

`runs show <id>` prints all of it. `-events` adds the event log, which records every decision, policy verdict, tool start and finish, model call, approval, limit, and status change in order.

## Approvals

Two kinds exist.

**Scope expansion.** A write that would push the changed source files or lines past the soft limit pauses the run once. Approving raises the soft limits to the hard limits for the rest of the run; crossing a hard limit ends the run without asking. A second request is never made.

**Publication.** With `-publish`, asking to publish always pauses. The approval names the frozen proposal's id and hash, so it covers exactly what you reviewed and nothing else.

An approval is a row with a hash over its kind, capability, presentation, and the exact tool request. `approve` and `reject` print the approval to stderr before deciding, in the sanitised text form agent-runtime's webhook channel uses, and the decision carries the hash of what was printed: if the stored approval is not the one you were shown, nothing is decided. The runtime also recomputes that hash before recording your decision. On `resume`, the runtime re-evaluates policy and executes the recorded request only if policy allows it or asks for precisely the approval that was granted; if policy now wants something different, the run pauses again. Approvals can expire.

```sh
repo-steward maintain ~/src/myrepo -mode model -publish     # exit 5: paused
repo-steward runs show <run-id>                            # read the presentation
repo-steward approve <run-id> -note "reviewed the diff"
repo-steward resume <run-id>
```

`reject` cancels the run and records the outcome; nothing pending ever lands.

An approval, once decided, stays decided. If you approved and then changed your mind before resuming, or a resume failed and you want the run closed, use `cancel`; it ends the run as `cancelled` with nothing executed.

## Interruption

If the process dies mid-step, the run is left RUNNING with a step in flight, and the runtime's own per-run lease (below) is still live until it expires. Once `resume` is allowed to proceed, it marks that step interrupted, reconciles every journaled operation, and continues:

- A manifest promotion is finished or aborted from its journal's before and after hashes.
- A proposal being frozen is finished by re-running its persisted commit recipe, which reproduces the same commit id.
- A publication is reconciled against the remote: an absent branch is pushed again, a branch already at the commit is accepted, a pull request is found by its marker and never recreated, and a contradiction ends the run as a conflict rather than acting.

No side effect is re-executed by the runtime itself. When reconciliation shows the publication already succeeded, the run completes without asking the agent anything.

## Locks

Each run has an exclusive OS-level lock held by the process working on it, and each data directory has an executor lock held by any process that executes, resumes, or inspects. The kernel releases a lock when its holder exits by any means; a suspended holder keeps it. There is no heartbeat and no takeover, so a paused process cannot be raced by a second one.

Separately, agent-runtime leases a RUNNING run in the database itself, to the process executing it, renewed on a heartbeat while that process runs. This is a different mechanism from the OS lock above: the kernel drops the OS lock the instant a crashed process exits, but a stored lease does not notice a crash and stays live until it expires (`agentrt.DefaultLeaseTTL`, 30 seconds by default). `resume` against a run whose lease is still live, whether that is because the process is genuinely still working or because it crashed and the lease has not yet run out, is refused rather than raced; repo-steward reports who holds it and until when, and that a crash becomes resumable once that wait is over.

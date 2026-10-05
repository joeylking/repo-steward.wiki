# Proposals and Publication Internals

## Freezing a proposal

When readiness passes, the proposal is frozen as a real commit. The recipe is persisted first: tree id, parent commit, author, committer, dates, and the exact message bytes. The commit is built from the recipe with `commit-tree`, so its id depends only on the recipe and is identical when the recipe is replayed after a crash. The commit is placed under `refs/repo-steward/proposals/<proposal-id>`, never on a branch, so the scratch workspace's HEAD is irrelevant.

The proposal record stores the id, the commit, the tree, the parent, the target, the changed files, the title and body, and a SHA-256 over the whole body. `proposal.Verify` recomputes the hash, reads the ref, and checks that the commit's tree and parent are the recorded ones.

In vulnerable selection the body gains an advisory section naming each fixed advisory with its aliases, summary, reachability and call path at the base, and found and fixed versions; whether the dependency is direct or indirect; the third-party findings that remain and why; the count of standard-library findings and why they are not acted on; the scanner version; and the database snapshot and its modified time. Text from the database is untrusted: it goes through one function that escapes control and invisible characters, collapses whitespace to one space, replaces backticks, cuts each value to a fixed length, and places it in a code span after a fixed label, so it cannot pose as a line of the body, a commit trailer, or a mention, link, or HTML in the pull request (`TestAdvisorySection`, `TestUntrusted`). A finding that readiness did not see resolved is never listed as fixed. When the cooldown was waived for the version that clears the advisory, the body says so. The model never sees this text.

The message carries trailers naming the run and the proposal, and the body states which base commit the change was validated against.

## Recovery of an interrupted freeze

Fault points sit around the commit and the ref update. If the process dies between them, recovery re-runs the recipe, gets the same commit id, and finishes the ref. If it dies before the record is complete, the proposal is marked aborted and the agent can prepare again.

## Publication capture

With `-publish`, before the run directory exists, `captureDestination` parses the destination, verifies the repository exists, checks the base branch is exactly at the local HEAD, and records the base branch name, the base commit, and the destination in the task. The token is read from `GITHUB_TOKEN` at that moment and kept in memory.

## The publish tool

`publish_proposal` is registered only when publishing, so the tool set, and therefore the model requests and recordings, are unchanged for ordinary runs. It is a remote mutation and terminal. The policy always answers it with a publication approval whose capability names the current frozen proposal's id and hash. Approving anything else produces a different hash and cannot authorize this request.

## Journaled operations

Two rows in the publication operations table, each created before its side effect is dispatched:

**push.** Records the branch, the commit, and a marker. The push runs Git with a credential helper configured inline that echoes a token from an environment variable set only for that Git process. The token never appears in the argument list, the Git configuration, or the store.

**pull request.** Records the branch, base, title, body, and the marker. The body contains an HTML comment naming the proposal id, which is how reconciliation recognizes its own pull request.

## Reconciliation

On `resume` after an interruption, `publish.Reconcile` reads the remote and settles each operation:

| Remote state | Action |
|---|---|
| branch absent | push again |
| branch at the proposal commit | mark the push done |
| branch at another commit | conflict; stop |
| no pull request for the branch | create it |
| an open, closed, or merged pull request with the marker | record it; never recreate |
| a pull request on the branch without the marker | conflict; stop |

A conflict ends the run as `publication_conflict` with the evidence in the result. A settled state ends it as `proposal_published` without asking the agent anything.

## Tests

The fake GitHub server in `github/fake` reads refs from a local bare repository, so the push goes to a real Git remote and the API answers from the same state. Integration tests cover the approval binding, interruptions at each fault point, and every reconciliation row. One run has gone against github.com, on 2026-09-22, against a private repository of the author's; it opened pull request #1 there and exposed the missing persistence of a parsed destination, which is now fixed and tested.

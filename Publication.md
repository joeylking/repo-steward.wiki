# Publication

Publication is the only path by which anything leaves your machine, and it is a separate, opt-in step with its own approval.

## Before the run starts

With `-publish`, the destination is determined and verified before the run directory even exists:

1. The destination is `owner/repo` from `-destination`, or parsed from the source checkout's `origin` remote. Only github.com is supported.
2. The repository must exist and the source checkout must be on a branch; a detached HEAD is refused because a pull request needs a base.
3. The base branch on the destination must be exactly at your local HEAD. If you are behind, pull; if you are ahead, push first. Otherwise the pull request would carry commits nobody reviewed with this change.

A token is required unless the push URL is a local file path, which only tests use. It is read from `GITHUB_TOKEN` and never persisted. Use a fine-grained token with contents and pull requests permissions on the target repository only.

## During the run

`prepare_proposal` is no longer terminal: after readiness passes and the proposal is frozen, the agent may call `publish_proposal`. The policy always answers that with a publication approval whose presentation shows the branch, base, commit, target, and changed files, and whose capability names the proposal's id and hash. The run pauses with exit code 5.

## After approval

`resume` re-verifies the frozen proposal against the repository: the commit exists with the recorded tree and parent, the proposal ref points at it, and the stored hash matches the stored body. The working tree must still be the proposal tree; any drift ends the run as `proposal_invalidated` with nothing pushed.

Then two journaled operations run:

1. **Push.** The proposal commit is pushed to `refs/heads/repo-steward/<module>-<version>` on the destination, over HTTPS, with the token supplied through a credential helper that reads a process-scoped environment variable. The token is never a command-line argument and never written to disk.
2. **Pull request.** Opened against the base branch with the proposal's title and body. The body states which base commit the change was validated against and carries a hidden marker naming the proposal, which reconciliation uses.

If the base branch moved since the run started, publication proceeds unchanged and says so in the body. The change is never rebased and the proposal is never regenerated.

## If something goes wrong

Every operation is recorded before it is dispatched. `resume` on an interrupted publication asks the remote what happened and settles each operation: see [Reliability and Recovery](Reliability-and-Recovery). A pull request that was created but never recorded is found by its marker; a closed or merged one is recorded, never recreated; a foreign pull request on the same branch is a conflict that stops the run.

## What you see on GitHub

A branch named `repo-steward/<module>-<version>` at exactly the reviewed commit, authored by the identity you gave with `-author`, and one pull request with the deterministic body. The commit message includes trailers naming the run and proposal. Nothing else is touched: no base branch, no other branch, no comment.

## Status

Publication is tested end to end against a fake GitHub API server and a local bare repository, including interrupted and conflicting cases. It has run against github.com once, on 2026-09-22, against a private repository of the author's: a patch upgrade of pgx, approved by the operator, pushed as one branch with one pull request whose body carried the marker and the validated base commit. That run also exposed and fixed a bug where a destination parsed from the origin remote was not persisted for resume.

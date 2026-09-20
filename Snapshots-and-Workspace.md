# Snapshots and Workspace

Two packages decide what code the sandbox sees and what code the proposal will contain. They are built so that those are always the same thing.

## Workspace

`workspace.Create` clones the operator's checkout into the run directory with the Git directory kept outside the working tree, so nothing inside the tree can be mistaken for repository content and no tool can reach it by path. The source must be clean: a dirty checkout is refused because the base commit would not describe what the operator has. After the clone, the source is never opened for writing by anything in this program; every benchmark run asserts an unchanged status on it.

Reads go through an `os.Root` opened on the working tree. Any path with a symlink component, any traversal, and anything under `.git` is refused before the file is opened. Writes are atomic: a temporary file next to the target, then a rename.

## Candidate tree

A proposal is a commit whose tree must be exactly what validation ran on. The candidate tree is computed by creating a temporary index seeded from the base tree, then adding the working tree to it. Seeding from the base tree means a tracked file that happens to match an ignore rule stays tracked, and an ignored untracked file never enters, no matter what an agent writes. The result is a tree object id.

## Materialization

Validation does not run on the working tree, and it does not run on a `git archive` export. Archives honour `export-ignore` attributes, which can drop tracked test files, and attribute filters can transform content. Instead the tree is listed with NUL delimiters and sizes, and each blob is read by size from `cat-file --batch` and written with its recorded mode. A verification pass then re-reads every file and compares path, content, and mode with the listing. Symlink and submodule entries are refused rather than reinterpreted.

Limits on file count and total bytes are checked against the listing before anything is written.

## Why the effort

The alternative designs each admit a false claim: validating the working tree lets an ignored file influence the build without appearing in the proposal; exporting an archive can omit a file that is in the proposal; trusting the filesystem after writing lets a bug or a concurrent process change what was validated. Materializing from objects and verifying the result closes all three.

## Tests

`TestCandidateTree_IgnoredFileCannotAffectSnapshot`, `TestMaterialize_ExportIgnoreIncluded`, `TestMaterialize_UnusualNamesModesAndContents`, `TestMaterialize_RefusesSymlinkAndSubmodule`, `TestVerify_DetectsTampering`, `TestMaterialize_FixtureRoundTrip`, `TestCreate_RefusesDirtySource`, `TestReadFile_RefusesSymlinkComponents`.

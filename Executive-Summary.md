# Executive Summary

## What it is

Repo Steward is a command-line tool that upgrades one dependency in a Go repository, proves the result builds and passes tests in an isolated environment, fixes what the upgrade broke within strict limits, and hands a person a pull request to approve. It runs on a developer's machine. Nothing leaves that machine without a human saying so.

## The problem

Dependency update bots open pull requests that bump a version. When the bump breaks the build, the bot stops and a person does the rest: read the error, find the changed interface, fix the call sites, re-run the tests. That work is repetitive, and it is where updates stall. Stalled updates are how known vulnerabilities stay in production.

## What is different about this approach

Most tools that put a language model in a loop with tools rely on the model to behave. This project assumes it will not: the repository it works on may contain text designed to mislead the model, and the model may simply be wrong. So the controls sit outside the model, in code the model cannot reach.

- The model can only act through a fixed set of named tools with typed arguments. There is no shell.
- Every action is checked by a policy before it runs. Files that matter, such as tests and build configuration, cannot be written at all.
- Repository code runs in a container with no network access and read-only inputs.
- Validation is tied by hash to the exact code it ran on. The tool cannot claim a result it did not check.
- The size of the change is bounded, and crossing the limit requires a person to approve it, once.
- Publishing requires a second approval that is bound to the exact reviewed proposal.
- Every decision, check, and result is recorded in an audit log that can be inspected afterwards.

## What it delivers today

Version 0.1 performs the full path on synthetic repositories that reproduce common upgrade problems: a clean patch, a changed function signature, a moved package, a break caused indirectly through a transitive dependency, a repository seeded with misleading instructions, and several situations where the correct answer is to refuse. In the measured runs no mode, and no model, ever produced a false claim of success or modified the operator's checkout. See [Evidence and Benchmark Results](Evidence-and-Benchmark-Results).

Since then it has gained a report of known vulnerabilities (`vulns`) and, in the deterministic mode only, the ability to fix one: it picks the smallest upgrade that clears a reported advisory, scans the result again, and proposes it only if the advisory is gone and nothing new appeared. Findings in Go's standard library are reported but not fixed. See [Vulnerabilities: Reporting and Fixing](Vulnerabilities).

## What it does not do yet

It has been run against a real GitHub repository once, a private one of the author's, where it upgraded a patch version, paused for approval, and opened a pull request touching only the manifests. It has only been measured with local models, whose repair quality is modest and honestly reported: on three real repositories the local model repaired none of the breaks (0 of 9 runs, 2026-10-03) and the synthetic results do not carry over to real code for that model under those limits. It supports one language ecosystem, Go, and one repository layout, a single module. It is not designed to defend against a deliberately hostile repository; see [Security Model](Security-Model) for what is and is not claimed.

## Cost and risk profile

Development and testing make no paid model calls. A paid provider, if added, would be used under a hard spend cap for an explicit measurement. Operational risk is bounded by the container profiles, the approval gates, and the audit log; residual risks are listed, with their status, rather than glossed. See [Cost and Spend Controls](Cost-and-Spend-Controls) and [Threat Model](Threat-Model).

## Why it exists

It is a demonstration of how to build an agent that does real work under controls that can be stated, tested, and audited. The dependency upgrade is the first task because it is valuable, bounded, and verifiable. The runtime it is built on, agent-runtime, is separate so the same controls can carry other tasks.

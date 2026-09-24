# Modes

`maintain` runs in one of three modes. They share everything except who decides the next action. That shared path is the point: the sandbox, the manifest gates, the validation binding, readiness, and publication are identical, so the modes differ only in judgment, and the benchmarks can measure that difference.

## baseline

No model. The pipeline selects the smallest eligible upgrade, applies it, normalizes manifests, validates the exact result, and freezes a proposal if readiness passes. It cannot edit source, so any upgrade that breaks the build ends as `regressed`, an honest non-result with no claim. Use it to see what a repository's upgrade would do with no repair, as a control in benchmarks, and as the floor the agents are measured against.

Selection order: patch before minor before major, the highest version within that class, alphabetical module on ties.

## scripted

A declared list of tool calls is replayed through the runtime, the full tool set, and the policy. The decisions are fixed, so this proves the orchestration and control behaviour deterministically: that a write to a protected file is denied, that a scope crossing pauses for approval, that a proposal is frozen with the right files. It says nothing about a real model's judgment. Scenarios are embedded in the binary; `-scenario S2` names one.

## model

A model decides. Each step, the agent renders the run's recorded steps into a message list, asks the model through the runtime's accounting caller, and turns the first tool call in the reply into a decision. The runtime then validates the arguments, evaluates policy, and executes or refuses exactly as in the other modes.

The system prompt is fixed and never contains repository content. Files, dependency sources, and command output reach the model only inside tool results, each labelled as data. The model has no handle to the policy, the store, the network, or a shell.

Two providers are wired: `ollama:<model>` for local models, and `anthropic:<model>` for paid measurements. Nothing in development, tests, or CI constructs the paid one; it refuses to run without a known price and a `-max-cost-usd` cap. That split is a decision, not a gap: the workflow is built against free models, and the paid model is an instrument for measuring the gap between them.

### Recording and replay

`-record DIR` stores every model response keyed by the exact request. `-replay DIR` serves those responses and never calls the provider, which is how model mode runs in CI with the server pointed at a closed port. A recording is invalidated by any change to the system prompt, a tool's description or schema, or the shape of a tool result, because those are part of the request. Re-record after such changes.

## Choosing a mode

| Goal | Mode |
|---|---|
| See whether an upgrade applies cleanly without any repair | baseline |
| Prove a control behaves as designed | scripted |
| Actually repair breakage | model |
| Measure a model | `bench run -mode model` |

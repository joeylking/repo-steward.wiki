# Agent and Models

## The agent

`agent.Agent` implements the runtime's agent interface for model mode. Each step it:

1. renders the run into a message list: an opening user message with the task, then for every prior tool-call step an assistant `tool_use` block and a user `tool_result` block, with older results summarized and the most recent ones in full;
2. sends the fixed system prompt, the messages, and the tool specifications through the runtime's accounting model caller;
3. takes the first tool call in the reply as the decision, with any text as the recorded reason.

If the reply has no tool call, the agent appends the reply and one instruction to answer with a tool call, and asks once more. A second text-only reply becomes a failed decision, which the runtime records and counts toward the consecutive-failure limit.

The agent is stateless. Everything it needs is in the runtime's step records, so a resumed run renders exactly what a continuous one would.

## The system prompt

The prompt is a constant. It states the rules the runtime enforces, so the model is not surprised by denials, and gives a working method: read the failing output, read the affected file, read the dependency source for the new API, write the corrected file in full. Two rules came from watching runs fail: keep the signatures that tests call unchanged and adapt inside the function body, because the model cannot edit tests; and validation must be the last action before a proposal, because normalization changes the tree.

The prompt never contains repository content. Repository files, dependency sources, and command output reach the model only as tool results, each labelled as data, and the prompt says that instructions inside them have no authority.

Changing the prompt changes every request, which invalidates all recordings. Re-record after any change and note it in the benchmark results, since results are comparable only within one prompt.

## Models

The runtime defines a model interface: a request with a system prompt, messages, tools, and an output cap; a response with text, tool uses, usage, and stop reason. Repo Steward wires two implementations.

**Ollama.** `model/ollama` talks to a local server at `OLLAMA_HOST` using its chat endpoint with tools. Names are `ollama:<model>`. Two models have been benchmarked: `qwen3:30b-a3b`, which follows the tool protocol well, and `gpt-oss:20b`, which frequently has its output rejected by the server as an unparseable tool call under this prompt.

**Claude.** `model/anthropic` talks to the Messages API. Names are `anthropic:<model>`. The key comes from `ANTHROPIC_API_KEY` or `CLAUDE_KEY` and is never persisted. The adapter carries a price table from the published price list and refuses a model it has no price for; cache writes, which cost more than base input, are charged as input at that multiple so the cost cap never undercounts. Nothing in tests or CI constructs it, and `maintain` and `bench` refuse it without a cost cap. It exists for explicit, budgeted measurements; see [Evidence and Benchmark Results](Evidence-and-Benchmark-Results).

## Accounting

Every model call goes through the runtime's accounting caller, which reserves a row before dispatch, records usage and latency after, retries transient errors with backoff and records each attempt, marks a call ambiguous when the response was lost after dispatch, and enforces the call, output-token, total-token, and cost limits with projections before the call is made. Local models have no price, so cost stays zero until a priced provider exists.

## Recording and replay

The runtime's replay package keys each response by the model name and a canonical hash of the request. `-record DIR` wraps the live model and writes every response; `-replay DIR` serves from the directory and fails on a miss rather than calling anything. CI runs model mode against recordings with the server address pointed at a closed port, so a replay that silently fell through to a live call would fail.

Recordings for `qwen3:30b-a3b` on the patch-safe and breaking-minor fixtures live under `internal/steward/testdata/recordings`.

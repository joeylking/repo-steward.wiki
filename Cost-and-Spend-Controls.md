# Cost and Spend Controls

## Model spend

Development and testing make no paid model calls. The development provider is a local Ollama server, whose models are recorded in the price table as free: zero cost, and distinct from a model whose price is unknown, which is refused rather than run at zero. Continuous integration runs model mode from recordings with the server address pointed at a closed port, so a test cannot reach a live model by accident.

The paid provider, `anthropic:<model>`, is constructed by no test or CI path. It also refuses to run without a key in `ANTHROPIC_API_KEY` or `CLAUDE_KEY`. `maintain` refuses it without `-max-cost-usd`; `bench run` refuses it without both `-max-cost-usd` per run and `-max-total-cost-usd`, and stops before any run whose cap could push the total past the budget. The runtime enforces the caps:

| Limit | Enforced |
|---|---|
| model calls per run, including retries | before every dispatch |
| output tokens per call | as a request cap |
| total tokens per run | on recorded totals plus a conservative projection of the next call |
| estimated cost per run | on recorded totals plus a projection, using the provider adapter's price table |
| ambiguous calls | charged at the conservative estimate |

Caps are written as `5`, `4.41`, or `$0.50`; anything else is refused when the flag is parsed. A run that would exceed a limit ends before the call is made, as `limit_exhausted`, with the reason in the record. The defaults in model mode are 80 calls, 2048 output tokens requested per call (the runtime's per-call limit is 4096), and two million total tokens. `bench run` adds a total call budget and a total cost budget across all its runs. Estimates are conservative: cache writes are charged at their higher rate and the next call is projected at its maximum, so the estimated cost is at or above the bill.

## Compute

Each validation runs three toolchain commands in a container with cpu, memory, and pids limits and a per-check timeout, default ten minutes. The repair loop is bounded by a validation budget of eight cycles and a no-progress rule of three identical results. Runtime limits add 40 steps, three consecutive failures, and loop detection. Time limits, active and elapsed, are available and set by the mode.

Local model runs on an Apple M5 Max averaged roughly six seconds per call with `qwen3:30b-a3b`; a typical successful repair run made ten to twenty calls.

## Human time

The design spends human attention at exactly two points: an optional scope-expansion approval when a change is larger than expected, and the publication approval, where the reviewer sees the branch, base, commit, target, and changed files before anything is pushed. Everything else is recorded for later inspection rather than asked about.

## What is measured

Every benchmark result records per run: steps, tool calls, policy denials and aborts, model calls including retries, tokens, estimated cost, and wall time. The Markdown result files under `benchmarks/results` show them per scenario.

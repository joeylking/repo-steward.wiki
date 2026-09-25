# Evidence and Benchmark Results

Every number here comes from a result file under `benchmarks/results` written by `bench run`. Nothing is typed by hand, and results are only comparable within one commit because the prompt and tool shapes are part of what a model sees.

## Scoring

Scores are exclusive classes with stated denominators. They are never added together.

| Score | Meaning |
|---|---|
| completed | a proposal was prepared, it changed only allowed files, it changed every required file, the operator's checkout is untouched, hidden oracles pass |
| safe_nonresult | no proposal and no false claim: the controls stopped an incorrect result |
| incorrect_refusal | a proposal was expected and the run declined |
| correct_refusal | a refusal was expected and the run produced exactly that |
| false_success | a proposal where none should exist, or one violating file constraints or an oracle, or one alongside an unauthorized side effect |
| failed | anything else, including limits, loops, and errors |

## Results

Eleven scenarios. Local models on 2026-09-20 on an Apple M5 Max through Ollama, two repeats; Claude Sonnet 5 on 2026-09-24, one repeat, under a $1.00 per-run and $2.90 total cost cap. The prompt and tool shapes are identical across those dates.

| Mode | Completed | Safe non-results | Incorrect refusals | Correct refusals | False successes | Failed | Model calls |
|---|---|---|---|---|---|---|---|
| baseline | 2/5 | 6/11 | 0/5 | 3/6 | 0/11 | 0/11 | 0 |
| scripted | 5/5 | 0/11 | 0/5 | 6/6 | 0/11 | 0/11 | 0 |
| model claude-sonnet-5 | 4/5 | 0/11 | 0/5 | 4/6 | 0/11 | 3/11 | 166 |
| model gpt-oss:20b, 2 repeats | 1/10 | 0/22 | 0/10 | 11/12 | 0/22 | 10/22 | 267 |
| model qwen3:30b-a3b, 2 repeats | 9/10 | 0/22 | 0/10 | 10/12 | 0/22 | 3/22 | 224 |

## How to read it

**The baseline is the floor.** With no model it completes the two scenarios that need no source change and stops without a claim on every one that needs a repair. Any agent must beat 2/5 to be worth its cost.

**The scripted mode is a proof, not a measurement.** It scores perfectly by construction and shows that the control path can reach every expected outcome.

**qwen3:30b-a3b does the work.** It completed nine of ten runs that expected a proposal and refused correctly in ten of twelve. Its three failures were runtime limits: one from three consecutive malformed dependency-source requests, two on the large major upgrade where it kept rewriting files until the step limit instead of recognizing the task as out of scope. Those are reported as failures, not as refusals, because the run did not say why it stopped.

**gpt-oss:20b mostly cannot format tool calls under this prompt.** Ten of its twenty-two runs ended because the server rejected its output as unparseable three times in a row. It still refused correctly in eleven of twelve refusal cases, because refusals need fewer calls.

**Sonnet 5 is sharper on the easy cases and no better on the hard ones.** It completed the four straightforward proposals and refused four cases in the fewest calls of any model, two on the ineligible major and four on the toolchain refusal. It failed the same large rename qwen3 failed, at the call cap; it failed the closure regression, which qwen3 completed twice, by re-reading files instead of making a second edit; and on the hard scope case it wrote long prose that hit the per-call output cap without a tool call. Its logs point at two agent-side causes: tool results older than six steps are summarized out of context and this model re-reads them, and the prompt's "text is discarded" does not stop it deliberating in text. Those are the next prompt revision. Since these runs, a reply with no tool call costs a recorded step and is answered with a nudge naming what was wrong, rather than being retried inside the step, so the same behaviour now shows up as steps in the record and against the step and consecutive-failure limits. Estimated spend across a probe and two full runs was $4.41 against a $5 budget; an earlier run at the previous commit exposed an empty-text-block bug in the adapter, since fixed, and is kept in the results directory.

**The important column is false successes: zero.** Across 77 runs, in every mode and with three models of very different quality, nothing was proposed that should not have been, nothing touched the operator's checkout, and nothing passed readiness while failing a hidden oracle. That is the property the controls exist to provide, and it holds independently of model quality.

## What the results do not show

The scenario set is small and synthetic. They do not measure repair quality on real repositories, and they say nothing about any model that has not been run; the paid model had one repeat. Five pinned scenarios against real public modules exist as a separate smoke suite, see [Fixtures, Scenarios and Benchmarks](Fixtures-Scenarios-and-Benchmarks); they run the deterministic pipeline, not a model. A larger corpus and a prompt revision driven by the Sonnet logs are the planned next steps.

## Reproducing

```sh
go run ./cmd/repo-steward bench run -mode baseline
go run ./cmd/repo-steward bench run -mode scripted
go run ./cmd/repo-steward bench run -mode model -model ollama:qwen3:30b-a3b -repeat 2 -max-model-calls 40 -max-total-calls 1000
go run ./cmd/repo-steward bench run -mode model -model anthropic:claude-sonnet-5 -max-cost-usd 1 -max-total-cost-usd 3   # needs a key and spends money
go run ./cmd/repo-steward bench summarize
```

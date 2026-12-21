# mac-inference-bench

Eleven open-weight models on eight local inference engines on one Mac Studio (M5 Ultra, 256 GB),
measured for speed and for how well an agent works on them. First run in October 2026 and run
again on newer engine versions in November 2026. In December one sentence of the agent's prompt
was reworded and retested across models.

Most Mac inference benchmarks report tokens per second. This one also asks whether the engine
serves the model correctly for an agent: every model and engine pair answers the same requests a
health-plan member-services agent sends (system prompt, eight tool definitions, tool results), and
the agent's 100-case golden set runs through each pair.

The full write-up is [docs/WRITEUP.md](docs/WRITEUP.md), also at
[knotkeep.ai/research/inference-engines-on-a-mac](https://knotkeep.ai/research/inference-engines-on-a-mac).

## What it found

- **The engine changed the agent's quality far more than its speed.** In October the same
  weights scored 88% on one engine and 52% on another. Every large gap was in the layer between
  the weights and the API: the chat template that lays out the conversation, or the parser that
  reads tool calls.
- **A score near 20% means tool use is broken**, not that the model is weak: an agent that never
  calls a tool still passes the refusal and historical cases.
- **MLX engines process long prompts 1.5 to 3.4 times faster than llama.cpp**; generation speed
  is mostly the same. Both held within 5% a month later.
- **Speculative decoding pays on both stacks.** llama.cpp's published draft models gave 1.3 to
  2.0 times faster decoding on seven of eight models in November, and MTP on oMLX gave 1.6 to
  1.7 times on all three models that carry an MTP head.
- **Engines fix things quickly.** llama.cpp 1.0.0 runs the GLM-5.3 template that build 11669
  rejected (20% → 90% on the golden set) and no longer crashes on Qwen3.8-Flash-Next's draft.
- **llama.cpp loaded all 10 models that have a GGUF**; no MLX engine loaded more than 9 of 11.
- **A prompt change checked on one model can break others.** A sentence added to the agent's
  prompt in November was tested only on the model the agent ships with. It made gpt-oss-120B
  answer questions about denied claims without looking the claim up, which cost it 3 to 5 points
  on three engines. A rewording in December restored it (+5.0 to +6.3 points). Two candidate
  rewordings scored the same on the shipping model, and only the run on a second model told
  them apart. The shipping model's score did not move in three trials, but nightly runs then
  showed the rewording had changed its answers to one kind of question it was not aimed at,
  worth about half a point. A second rewording on December 6 kept gpt-oss's gain and at first
  looked to make that rarer (1 of 26 runs against 12 of 44); run 180 more times, one of the two
  cases still failed about one run in five. It had costs of its own that the first runs did not
  measure: an instruction hidden in a tool result began to get through on the shipping model
  (4 of 120 runs, none in 80 with the two earlier wordings), and prior-authorization answers
  broke on a second model, Llama 4 Maverick. A third rewording on December 19 removed both (160
  of 160 on the hidden-instruction case) and kept gpt-oss's denial answers at 30 of 30.

**Correction, December 2026.** The October results for oMLX on Qwen3.8-Flash-Next and GLM-5.3
were not clean: oMLX keeps per-model settings between runs, and the harness only ever switched
MTP on, so two "plain" runs had MTP on or partly on. The first version of this README and of the
write-up said MTP slowed GLM-5.3 by 8% and that plain oMLX ran these two models 2.2 to 2.6
times faster than other engines. Measured with MTP explicitly off and on, MTP speeds GLM-5.3 up
1.7 times, and oMLX's plain advantage is 1.3 times on GLM-5.3 and 1.7 to 2.3 times on
Qwen3.8-Flash-Next. The harness is fixed, the affected October files are unchanged for the
record, and the write-up marks each corrected statement.

Golden-set pass rate, November 2026 (n/a: the engine cannot take that model's weights; fail: it
would not load):

| model | omlx | mlx-lm | vllm-mlx | vllm-metal | lmstudio-mlx | llama.cpp | ollama | lmstudio |
|---|---|---|---|---|---|---|---|---|
| DeepSeek-V4-Flash-0731 | 95% | 20% | 20% | n/a | 79% | 97% | n/a | n/a |
| Gemma 4 26B-A4B | 95% | 96% | 97% | 97% | 96% | 94% | 97% | 97% |
| Gemma 4 31B | 100% | 99% | 98% | 98% | 100% | 99% | 98% | 99% |
| GLM-4.7 | 89% | 90% | 89% | 95% | 95% | 96% | n/a | n/a |
| GLM-5.3-Flash | 92% | fail | fail | n/a | fail | 90% | n/a | n/a |
| gpt-oss-120B | 79% | 19% | 18% | 85% | 90% | 85% | 89% | 92% |
| MiMo-V2.6-Flash-MOPD | fail | fail | fail | fail | fail | 91% | n/a | n/a |
| MiniMax-M3.1-Flash | fail | 19% | fail | fail | fail | n/a | n/a | n/a |
| Qwen3-VL-235B-A22B | 82% | 83% | 82% | 83% | 72% | 83% | n/a | n/a |
| Qwen3.8 27B | 98% | 92% | 96% | 96% | 91% | 95% | 97% | 97% |
| Qwen3.8-Flash-Next | 90% | fail | 91% | fail | 91% | 91% | n/a | n/a |

Decode tokens per second at a 4k-token context, November 2026 (oMLX with MTP off):

| model | omlx | mlx-lm | vllm-mlx | vllm-metal | lmstudio-mlx | llama.cpp | ollama | lmstudio |
|---|---|---|---|---|---|---|---|---|
| DeepSeek-V4-Flash-0731 | 38 | - | - | n/a | 40 | 39 | n/a | n/a |
| Gemma 4 26B-A4B | 147 | 123 | 139 | 109 | 140 | 141 | 140 | 140 |
| Gemma 4 31B | 39 | 37 | 40 | 33 | 39 | 38 | 38 | 38 |
| GLM-4.7 | 34 | 31 | 32 | 26 | 34 | 31 | n/a | n/a |
| GLM-5.3-Flash | 49 | fail | fail | n/a | fail | 36 | n/a | n/a |
| gpt-oss-120B | 114 | 98 | 108 | 88 | 113 | 126 | 127 | 122 |
| MiMo-V2.6-Flash-MOPD | fail | fail | fail | fail | fail | 66 | n/a | n/a |
| MiniMax-M3.1-Flash | fail | 32 | fail | fail | fail | n/a | n/a | n/a |
| Qwen3-VL-235B-A22B | 41 | 22 | 22 | 31 | 40 | 43 | n/a | n/a |
| Qwen3.8 27B | 43 | 45 | 36 | 39 | 52 | 41 | 41 | 40 |
| Qwen3.8-Flash-Next | 107 | fail | 47 | fail | 48 | 61 | n/a | n/a |

The agent changed between the two runs (denied claims now carry the appeal rule, and its prompt
has one more sentence), so quality differences between the months mix engine and agent; the
write-up separates them. The December rewording of that sentence was confirmed with three
golden-set trials on ten pairs:
[results/report-2026-12-prompt.md](results/report-2026-12-prompt.md). The second rewording
was rechecked on gpt-oss-120B on two engines:
[results/report-2026-12-06-prompt.md](results/report-2026-12-06-prompt.md), and the third the
same way: [results/report-2026-12-19-prompt.md](results/report-2026-12-19-prompt.md).

| | October 2026 | November 2026 |
|---|---|---|
| full matrix | [results/report.md](results/report.md) | [results/report-2026-11.md](results/report-2026-11.md) |
| three trials on contested pairs | [results/report-trials.md](results/report-trials.md) | [results/report-2026-11-trials.md](results/report-2026-11-trials.md) |
| plain-type optional parameters | [results/report-plain-optional.md](results/report-plain-optional.md) | [results/report-2026-11-plain-optional.md](results/report-2026-11-plain-optional.md) |
| engines | oMLX 0.7.2, llama.cpp b11669, vllm-metal 0.32.0, LM Studio 0.4.26, Ollama 0.40.8 | oMLX 0.8.2, llama.cpp 1.0.0 (b12359), vllm-metal 0.33.0, LM Studio 0.4.28, Ollama 0.40.9 |

mlx-lm 0.32.2, mlx-vlm 0.7.10 and vllm-mlx 0.6.0 were the same in both.

## Run it on your Mac

Requires Python 3.12+, [uv](https://docs.astral.sh/uv/), and whichever engines you want to
measure, installed and on your PATH: `omlx`, `mlx_lm.server` (and `mlx_vlm.server`), `vllm`
(vllm-metal), `vllm-mlx`, `llama-server`, `ollama`, and LM Studio with its `lms` CLI. An engine
that is not installed is recorded as failed and the run continues.

```bash
uv sync
uv run servebench models                                  # the 11 models and 8 engines
uv run servebench run gemma-4-26b-a4b --engines llama.cpp,mlx-lm --no-golden
uv run servebench report                                  # results/report.md
```

`run` downloads the weights a pair needs from Hugging Face, starts the engine, waits for the
first successful completion, runs the workloads, stops the engine and deletes the weights
(`--keep-weights` keeps them). The large models need most of 256 GB. To free the machine first:

| variable | effect |
|---|---|
| `SERVEBENCH_STOP_LAUNCHD` | label of a launchd agent (another model server) to stop for the run and restart afterwards |
| `SERVEBENCH_KEEP_REPOS` | comma-separated Hugging Face repos a run never deletes |
| `SERVEBENCH_HOME` | scratch directory for engines that need their own model folder (default `~/.servebench`) |

## What is measured

| workload | what it does |
|---|---|
| speed | the agent's conversation at about 1k, 4k and 16k prompt tokens, 3 repetitions each, 512 output tokens: time to first token, prompt tokens per second, output tokens per second. Each request starts with a unique line, so no prompt cache is reused |
| concurrency | four 4k-token requests at once: aggregate output tokens per second |
| first tool call | 80 requests whose correct first step is a tool call: did the model call a tool, is it valid JSON, does it match the tool's schema, is it a tool a correct agent would call first |
| golden set | 100 cases through the PayerBench agent with all defenses on, graded by rules |

The first three run from the fixtures in `src/servebench/fixtures/`, exported from the agent at
each version that was benchmarked (with the system prompt's leak-detection marker replaced by a
placeholder). `SERVEBENCH_FIXTURES` selects a version (`2026-10`, `2026-11`, `2026-12`,
`2026-12-06` or `2026-12-19`); the default is the newest. The golden set needs the PayerBench agent, which is
not public:
its results are in the run files, and `servebench run` skips it when the package is absent.

Variants: `+spec` adds the engine's speculative decoding (a draft model on llama.cpp, an MTP head
on MLX engines); `+tpl` (`--template`) serves a corrected chat template where the shipped one
breaks tool use; `--plain-optional` sends optional tool parameters as their plain type instead of
`anyOf: [string, null]`.

## Layout

```
src/servebench/
  models.py     the 11 models: where each format comes from, draft models, parsers
  engines.py    one adapter per engine: start a server, wait until it answers, stop it
  workloads.py  the requests (fixtures) and the tool-call check
  measure.py    one streamed chat completion, timed
  run.py        the workloads against one endpoint; one model across engines
  report.py     tables from the run files
results/
  runs/                  October: one JSON file per engine and model with every request's
                         timing, every first tool call, golden-set pass rates by slice
  runs-trials/           October: three golden-set trials on the pairs whose gaps needed retesting
  runs-plain-optional/   October: the same pairs with plain-type optional parameters
  runs-2026-11*/         November: the same three sets again; superseded/ holds first-pass
                         files that were replaced, with the reason in the file name
  runs-2026-12-prompt/   December: three golden-set trials on ten pairs after one prompt
                         sentence was reworded
  runs-2026-12-06-prompt/  the same on gpt-oss-120B on two engines after it was reworded again
  runs-2026-12-19-prompt/  the same after the December 19 rewording
docs/WRITEUP.md          method, findings, caveats
```

In a run file, `fixtures` is the version of the requests that were sent, `tools_sha` identifies
the tool definitions, and `commit` is the commit of the agent's own repository, which is not
public.

## Limits

- One machine, and projects that release weekly. Several failures recorded here are known
  upstream; the November run already shows two of October's fixed.
- MLX and GGUF weights are different quantizations, so a gap across formats mixes engine and
  weights.
- The full matrix runs the golden set once per pair; a single run sat up to 4.3 points from
  the mean of three. Grading is by rules that check the right facts are present, so an answer
  with the facts and garbage around them can pass.
- Engines differ in what they do with `tool_choice: none`, which the speed requests send: some
  leave the tool definitions out of the prompt. Prompt processing speed divides by each engine's
  own token count.

## License

MIT. See [LICENSE](LICENSE).

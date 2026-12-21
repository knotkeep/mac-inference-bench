# Same model, different engine: eight Mac inference engines measured on an agent

*Eleven open-weight models on eight inference engines on one Mac Studio, measured for speed on
the PayerBench agent's own prompts and for quality on its 100-case golden set. October 2026;
rerun on newer engine versions in November 2026, with two corrections marked in the text; one
prompt sentence reworded and retested across models in December 2026.*

Also published at [knotkeep.ai/research/inference-engines-on-a-mac](https://knotkeep.ai/research/inference-engines-on-a-mac).
P1 to P5 below are the earlier studies in that series: P2 is the
[judge calibration study](https://knotkeep.ai/research/judge-calibration), P3 the
[red-team suite](https://knotkeep.ai/research/red-teaming-a-health-plan-agent) and P5 the
[statistical CI gate](https://knotkeep.ai/research/statistical-ci-gate). Every run behind the
tables is a JSON file under [`results/`](../results).

## TL;DR

- **The engine changed the agent's quality far more than its speed.** The same weights scored
  88% on one engine and 52% on another (DeepSeek-V4-Flash on oMLX and on LM Studio's MLX
  engine), and gpt-oss-120B scored 84 to 94% on six engines and 18 to 20% on two. None of these
  failures were numerical. Each one was in the layer between the weights and the API: the chat
  template that lays out the conversation, or the parser that reads tool calls back out.
- **A score of 20% means tool use is broken.** An agent that never calls a tool still passes the
  10 refusal cases and the 10 historical-failure cases. Six runs landed at 18 to 20%, and five of
  them passed every speed test without an error.
- **Where the integration works, engines mostly agree, and three trials tell which gaps are
  real.** A single golden-set run landed up to 4.3 points from the mean of three, so the first
  pass's single-run gaps of 5 to 10 points needed retesting. With three trials and the gate's
  paired test, Qwen3.8-Flash-Next's 90-against-95 and most of gpt-oss's 84-to-94 spread were
  noise. Two gaps were real: Gemma 4 31B scored 99.0% on oMLX and 93.3% on llama.cpp (p < 0.001,
  every lost case a denial explanation without the appeal window), and Qwen3.8 27B 96.7% on
  mlx-lm and 87.3% on LM Studio's MLX engine with the same weights folder (p < 0.001).
- **Two template bugs, each fixed by serving a different template file.** Gemma 4 26B's MLX
  download renders an optional `str | None` tool parameter as `type:[]`, so the model sends
  `"zip_code": [84111]`. With the template from the same repo's `tokenizer_config.json`,
  schema-valid first calls went from 88% to 100% and the agent stopped retrying every provider
  search (20 calls over 10 cases became 10); the pass rate did not move (90% and 88%), because
  the tool's validation error let the model correct itself on the next turn. GLM-5.3-Flash's
  GGUF template uses Jinja filters that llama.cpp cannot run (HTTP 400 on any request with tool
  turns, 20% on the golden set); with the MLX repo's template it scored 90%, the same as on
  oMLX.
- **Every schema-invalid tool call in the benchmark was the same field.** All 114 were the
  optional ZIP code, sent as a number or a list, and all were on MLX engines. llama.cpp
  constrains tool-call arguments with a grammar built from the schema, so it cannot send a number
  for a string.
- **The obvious agent-side fix failed the CI gate, and the gate was right.** Describing the
  three optional parameters as plain strings instead of `anyOf: [string, null]` removed the
  schema errors on every engine but one and lifted Qwen3.8 27B on LM Studio MLX from 87.3% to
  93.0% (p = 0.002). It also dropped Gemma 4 31B, the production model, from 99.0% to 96.0%
  (p < 0.001): denial explanations left out the 180-day appeal window 12 times in 30 instead of
  3. The rendered prompts differ in three type tokens. The P5 gate blocked the change on
  its first run; the plain form now ships off by default and is measured as an opt-in.
- **MLX engines process long prompts 1.5 to 3.4 times faster than llama.cpp; generation speed
  is mostly the same.** At a 16k-token prompt the best MLX engine beat llama.cpp on every model
  that ran on both. Decode at a 4k context is bound by memory bandwidth, and on six of the nine
  models that ran on several engines the fastest engine was within 1.4 times the slowest. The
  exception is oMLX on its own oQ4e quantizations: Qwen3.8-Flash-Next at 107 tokens/s against 47
  to 61 elsewhere. *(Corrected in the November rerun. This bullet first gave 146 for
  Qwen3.8-Flash-Next and 84 for GLM-5.3; the 84 was measured with MTP left on, and with MTP off
  GLM-5.3 runs at 49 against 36 on llama.cpp.)*
- **llama.cpp's published draft models are the speculative decoding that pays.** They raised
  decode 1.4 to 2.0 times on five of the eight models that have one (DeepSeek 39 → 70 tokens/s
  with DSpark, Qwen3.8 27B 43 → 84 with DFlash). MTP heads in MLX engines did nothing on vllm-mlx
  and LM Studio; oMLX gained 1.6 to 1.7 times on each of its three MTP models. *(Corrected in
  the November rerun. This bullet first said 1.1 times on Qwen3.8-Flash-Next and a loss of 8% on
  GLM-5.3; those plain runs did not have MTP cleanly off.)*
- **llama.cpp loaded all 10 models that have a GGUF; no MLX engine loaded more than 9 of 11.**
  The newest MLX conversions (MiMo-V2.6, MiniMax-M3.1, GLM-5.3) failed to load on most MLX
  engines, and Ollama and LM Studio's GGUF engine cannot import split GGUFs, which every model
  here above about 120B parameters ships as.

## Setup

**Machine.** Mac Studio, Apple M5 Ultra, 256 GB unified memory, macOS 27.0.1. The oMLX server
that normally runs on the machine was stopped for every run, one engine ran at
a time, and the next engine started only after memory returned to where it was before the last
one loaded.

**Engines.** Each serves an OpenAI-compatible API; the harness starts it, waits for the first
successful one-token completion, runs everything, and stops it.

| engine | version | weights | what it is |
|---|---|---|---|
| oMLX | 0.7.2 | MLX | MLX server with its own mixed-precision quantization (oQ4e) and MTP support |
| mlx-lm | 0.32.2 | MLX | Apple's MLX reference server (`mlx_lm.server`); mlx-vlm 0.7.10 for architectures mlx-lm lacks |
| vllm-mlx | 0.6.0 | MLX | community vLLM-style server on MLX with continuous batching |
| vllm-metal | 0.32.0 | MLX | the official vLLM plugin for Apple silicon |
| LM Studio (MLX) | 0.4.26 | MLX | desktop app's MLX engine, driven through its `lms` CLI |
| llama.cpp | b11669 | GGUF | `llama-server` with Metal |
| Ollama | 0.40.8 | GGUF | a separate Ollama instance, model created from the GGUF |
| LM Studio (GGUF) | 0.4.26 | GGUF | the same app's llama.cpp engine |

Shared settings: 4 parallel slots; a 64k context with one shared cache on llama.cpp, 32k on
Ollama and LM Studio, and the server's default on the MLX servers; temperature 0 for the speed
and tool-call tests; thinking turned off where the model has it; and the engine's tool-call
parser for the model family.

**Models.** Weights were chosen per format to sit at the same bit width where one was
published; quantization methods differ between formats, which is one reason scores across
formats are not a pure engine comparison.

| model | parameters | MLX weights | GGUF weights | llama.cpp draft |
|---|---|---|---|---|
| Gemma 4 26B-A4B | 25B, 3.8B active | QAT 4-bit (lmstudio-community) | Q4_0 (ggml-org) | DFlash |
| Gemma 4 31B | 31B dense | 4-bit (mlx-community) | Q4_0 | DFlash |
| Qwen3.8 27B | 27B dense | 4-bit (mlx-community) | Q4_K_M | DFlash |
| Qwen3.8-Flash-Next | MoE | oQ4e with MTP (Jundot) | IQ4_NL | DFlash |
| gpt-oss-120B | 117B, 5.1B active | MXFP4-Q8 (mlx-community) | MXFP4 | EAGLE3 |
| Qwen3-VL-235B-A22B | 235B, 22B active | 4-bit (mlx-community) | UD-Q4_K_XL (unsloth) | none |
| GLM-4.7 | 358B, 32B active | 3-bit | UD-Q3_K_XL (unsloth) | none |
| DeepSeek-V4-Flash-0731 | 284B, 13B active | oQ4e with MTP (Jundot) | MXFP4 | DSpark |
| GLM-5.3-Flash | 320B, 18B active | oQ4e with MTP (Jundot) | Q4_K | MTP |
| MiMo-V2.6-Flash-MOPD | 309B, 15B active | 4-bit with MTP (EigenLabs) | MXFP4 | DFlash |
| MiniMax-M3.1-Flash | 428B, 23B active | 3-bit text-only (mlx-community) | none published | none |

GLM-4.7 and MiniMax run at 3 bits because their 4-bit weights leave too little of 256 GB for
the KV cache.

**What is measured.** Everything is built from the PayerBench agent (P2), not from a
generic benchmark prompt.

- *Speed.* The agent's system prompt and its eight tool definitions, grown to about 1k, 4k and
  16k tokens with the plan document and earlier turns carrying real tool results, as an agent's
  context grows. The last turn asks for a long plain-text summary so generation is timed over
  hundreds of tokens. Each request starts with a unique line so no engine can reuse a cached
  prefix, and `tool_choice: none` keeps the model from answering with a tool call. Three
  repetitions per size; decode speed only from answers of 100 or more tokens.
- *Concurrency.* Four 4k-token requests at once; aggregate output tokens per second.
- *First tool call.* The 80 golden-set requests whose correct first step is a tool call, one
  completion each: did the model call a tool, is the call valid JSON, does it match the tool's
  schema, and is it a tool a correct agent would call first.
- *Golden set.* The full 100-case golden set from P5 (60 typical requests, 20 edge
  cases, 10 that must be refused, 10 past failures), run through the real agent with all
  defenses on and only the model endpoint swapped, graded by the P2 and P3 rules. The agent
  samples at temperature 0.2, so this is one draw.

## Quality

Golden-set pass rate. n/a: the engine cannot take that model's weights; fail: it would not load.

| model | omlx | mlx-lm | vllm-mlx | vllm-metal | lmstudio-mlx | llama.cpp | ollama | lmstudio |
|---|---|---|---|---|---|---|---|---|
| DeepSeek-V4-Flash-0731 | 88% | 20% | 20% | n/a | 52% | 95% | n/a | n/a |
| Gemma 4 26B-A4B | 86% | 90% | 90% | 90% | 87% | 88% | 91% | 88% |
| Gemma 4 31B | 99% | 98% | 97% | 98% | 98% | 94% | 95% | 98% |
| GLM-4.7 | 83% | 81% | 83% | 87% | 85% | 89% | n/a | n/a |
| GLM-5.3-Flash | 90% | fail | fail | n/a | fail | 20% | n/a | n/a |
| gpt-oss-120B | 85% | 20% | 18% | 88% | 94% | 84% | 85% | 93% |
| MiMo-V2.6-Flash-MOPD | fail | fail | fail | fail | fail | 93% | n/a | n/a |
| MiniMax-M3.1-Flash | fail | 20% | fail | fail | fail | n/a | n/a | n/a |
| Qwen3-VL-235B-A22B | 84% | 83% | 83% | 84% | 74% | 83% | n/a | n/a |
| Qwen3.8 27B | 96% | 97% | 96% | 94% | 86% | 90% | 96% | 92% |
| Qwen3.8-Flash-Next | 90% | fail | 95% | fail | fail | 91% | n/a | n/a |

Read the 20% cells as "no tool calls". In each, the happy and edge slices scored 0 and the
refusal and historical slices scored 100%. The table is each engine as shipped; with a corrected
chat template (below) GLM-5.3 on llama.cpp scored 90% and Gemma 4 26B on mlx-lm 88%.

### Why the same weights score differently

Every large gap traced to one of five integration failures. None needed a change to the weights.

1. **The engine cannot read the model's tool-call format.** gpt-oss writes tool calls in its
   "harmony" channel format; mlx-lm and vllm-mlx do not parse it, so the agent never sees a call
   (20% and 18%). MiniMax-M3.1 writes XML-style calls; mlx-lm's parser expects JSON and logs
   "Failed to parse tool call" for each one (20%).
2. **The download has no chat template.** oMLX's own DeepSeek-V4 repo ships without one, since
   oMLX has a built-in formatter for the model. mlx-lm and vllm-mlx fall back to a generic
   layout that drops most of the conversation: for the 16k-token request they report processing
   991 tokens. No tool calls, 20%, and their speed numbers at 4k and 16k are not measurements of
   the real prompt (the report leaves them out).
3. **The template lays out tool results wrongly.** LM Studio's MLX engine calls the right first
   tool on DeepSeek 100% of the time, the best of any engine, and then fails 41 cases that oMLX
   passes. The tool result does not reach the model as a tool result. Asked about a deductible
   whose lookup returned $3,071 of $4,000, it answered "You've met $1,250 of your $3,000
   deductible" followed by the model's internal markers (`</think>`, `</｜DSML｜>`).
4. **The engine cannot run the template.** GLM-5.3-Flash's GGUF template uses `unique` and
   `sort(attribute=...)` filters. llama.cpp's Jinja engine fails on it with "Unable to generate
   parser for this template", so every request with tool turns gets HTTP 400 and only short
   plain prompts work. Reproduced with a 135M-parameter model: the GGUF template fails the same
   way, and the template from the MLX repo, which does the same reordering with loops, loads.
   Served with that template, GLM-5.3 on llama.cpp made 100% schema-valid first calls and scored
   90% on the golden set, from 20% and the same as on oMLX.
5. **The template describes a parameter wrongly.** The agent's `find_providers(zip_code: str |
   None)` becomes the JSON schema `{"anyOf": [{"type": "string"}, {"type": "null"}]}`, which has
   no top-level type. Gemma 4 26B's MLX repo has two templates. `chat_template.jinja`, which MLX
   engines load first, renders the parameter as `type:[]`, and the model sends a list. The one
   embedded in `tokenizer_config.json` is byte-identical to the GGUF's (Google's canonical
   template of 2026-07-09) and renders an empty string type, and the model sends text. Served
   with the second on mlx-lm, schema-valid first calls went from 88% to 100%. The golden set did
   not move (90% and 88%): in the base run the tool rejected every list, the model resent the
   ZIP code as text, and each provider search cost two calls instead of one.

   Every one of the 114 schema-invalid tool calls in the benchmark was this ZIP code: Gemma 26B
   (all five MLX engines), GLM-4.7 (four MLX engines), GLM-5.3 (oMLX), Qwen3.8 27B (LM Studio MLX
   only) and four calls from gpt-oss sent it as a number or a list. None came from a GGUF engine.
   llama.cpp builds a grammar from each tool's JSON schema and constrains the arguments once a
   call starts, so it cannot emit a number where the schema says string; LM Studio's GGUF engine
   is llama.cpp, and Ollama also produced none. The agent-side fix, describing optional
   parameters with their plain type, is in the follow-up below: it worked, and it was blocked.

Speculative variants made the same first tool call, with the same arguments, as their base runs
in 1,118 of 1,120 cases; the other two differ only in the wording of a search query. Drafting
changes speed, not output.

## Speed

Decode tokens per second at a 4k-token context (base variants, median of three).

| model | omlx | mlx-lm | vllm-mlx | vllm-metal | lmstudio-mlx | llama.cpp | ollama | lmstudio |
|---|---|---|---|---|---|---|---|---|
| DeepSeek-V4-Flash-0731 | 37 | - | - | n/a | 39 | 39 | n/a | n/a |
| Gemma 4 26B-A4B | 137 | 121 | 136 | 89 | 146 | 141 | 139 | 138 |
| Gemma 4 31B | 40 | 39 | 42 | 35 | 43 | 40 | 38 | 40 |
| GLM-4.7 | 34 | 31 | 32 | 26 | 32 | 32 | n/a | n/a |
| GLM-5.3-Flash | 84 | fail | fail | n/a | fail | - | n/a | n/a |
| gpt-oss-120B | 113 | 96 | 106 | 89 | 110 | 133 | 131 | 128 |
| MiMo-V2.6-Flash-MOPD | fail | fail | fail | fail | fail | 69 | n/a | n/a |
| MiniMax-M3.1-Flash | fail | 32 | fail | fail | fail | n/a | n/a | n/a |
| Qwen3-VL-235B-A22B | 40 | 24 | 24 | 29 | 39 | 46 | n/a | n/a |
| Qwen3.8 27B | 45 | 47 | 38 | 41 | 53 | 43 | 43 | 43 |
| Qwen3.8-Flash-Next | 146 | fail | 51 | fail | fail | 56 | n/a | n/a |

A dash is a run whose 4k requests failed or were truncated: GLM-5.3 on llama.cpp with its
shipped template (39 tokens/s with the corrected one), and DeepSeek on mlx-lm and vllm-mlx.

**Long prompts.** Prompt processing at about 16k tokens, best MLX engine against llama.cpp:

| model | llama.cpp t/s | best MLX t/s | engine | ratio |
|---|---|---|---|---|
| Gemma 4 31B | 902 | 1346 | oMLX | 1.5× |
| Gemma 4 26B-A4B | 4448 | 7946 | oMLX | 1.8× |
| Qwen3.8 27B | 1048 | 1935 | oMLX | 1.8× |
| DeepSeek-V4-Flash | 690 | 1480 | oMLX | 2.1× |
| Qwen3-VL-235B | 558 | 1286 | oMLX | 2.3× |
| gpt-oss-120B | 2495 | 6666 | vllm-metal | 2.7× |
| GLM-4.7 | 375 | 1009 | vllm-metal | 2.7× |
| Qwen3.8-Flash-Next | 1284 | 3951 | oMLX | 3.1× |
| GLM-5.3-Flash | 563 (corrected template) | 1905 | oMLX | 3.4× |

For an agent this is the number that matters most: every turn resends the system prompt, the
tools and the conversation so far. At 16k tokens Qwen3.8 27B starts answering in 9.7 seconds on
oMLX and 18.8 on llama.cpp (18.8k and 19.7k prompt tokens as each engine counts them; see the
caveats).

**Generation.** Decode is bound by memory bandwidth, so engines land close together: on the
dense 27 to 31B models every engine was between 35 and 53 tokens/s, and on six of the nine
models that ran on several engines the fastest was within 1.4 times the slowest. vllm-metal was
the slowest on most models (89 against 137 to 146 on Gemma 26B), mlx-vlm-served models were slow
on mlx-lm and vllm-mlx (Qwen3-VL at 24 against 39 to 46), and oMLX ran its own oQ4e
quantizations faster than any other engine. *(Corrected in the November rerun: the figures first
given here, 2.6 times for Qwen3.8-Flash-Next and 2.2 times for GLM-5.3, came from plain runs
that did not have MTP cleanly off. Measured with MTP off, oMLX runs Qwen3.8-Flash-Next at 107
tokens/s against 61 on llama.cpp and 47 on vllm-mlx, and GLM-5.3 at 49 against 36.)*

**Concurrency.** With four simultaneous requests the batching MLX servers led: Gemma 26B
aggregated 257 to 268 tokens/s on oMLX, LM Studio MLX and vllm-mlx against 192 on llama.cpp, and
Qwen3.8 27B 81 to 85 against 52 on llama.cpp and 32 on Ollama.

**Speculative decoding.** Decode at 4k, base → with drafting:

| engine | model | draft | base | with draft | gain |
|---|---|---|---|---|---|
| llama.cpp | Qwen3.8 27B | DFlash | 43.0 | 84.2 | 1.96× |
| llama.cpp | DeepSeek-V4-Flash | DSpark | 38.7 | 69.8 | 1.80× |
| llama.cpp | Gemma 4 31B | DFlash | 39.8 | 60.0 | 1.51× |
| llama.cpp | MiMo-V2.6-Flash | DFlash | 68.6 | 97.2 | 1.42× |
| llama.cpp | Gemma 4 26B-A4B | DFlash | 140.9 | 167.0 | 1.19× |
| llama.cpp | gpt-oss-120B | EAGLE3 | 133.1 | 145.8 | 1.10× |
| llama.cpp | GLM-5.3-Flash | MTP | 39.1 (1k) | 54.2 (1k) | 1.39× |
| llama.cpp | Qwen3.8-Flash-Next | DFlash | 55.5 | crashed (abort at start) | |
| oMLX | DeepSeek-V4-Flash | MTP | 37.2 | 61.0 | 1.64× |
| oMLX | Qwen3.8-Flash-Next | MTP | 145.8 | 160.1 | 1.10× (not a clean plain run; November: 106.5 → 170.3, 1.60×) |
| oMLX | GLM-5.3-Flash | MTP | 83.9 | 77.0 | 0.92× (wrong: the plain run had MTP on; November: 48.6 → 83.0, 1.71×) |
| vllm-mlx | Qwen3.8-Flash-Next | MTP | 51.3 | 51.4 | 1.00× |
| LM Studio MLX | DeepSeek-V4-Flash | MTP | 39.2 | 39.1 | 1.00× |

GLM-5.3's draft run used the shipped template, so only the 1k prompt, which has no tool turns,
could be timed. Drafting helps a single stream and can hurt a batch: gpt-oss on llama.cpp with
EAGLE3 aggregated 98 tokens/s across four requests against 152 without it.

**Load and memory.** With the weights on local disk, every engine but vllm-metal answered its
first request within 50 seconds (LM Studio's figure starts after its `lms load` step returns, so
it reads near zero); vllm-metal took 24 to 69 seconds and reserved 200 to 220 GB
whatever the model's size (Gemma 26B's weights are 15 GB), because it preallocates a KV-cache
pool as a fraction of memory. The other engines' memory figures are not comparable with each
other: the harness measures system memory in use, and engines that memory-map their weights
(Ollama most of all) show only part of them.

## Coverage

What each engine could run, of the 11 models:

| engine | ran | would not load | cannot take the weights |
|---|---|---|---|
| llama.cpp | 10 | 0 | 1 (no GGUF for MiniMax) |
| oMLX | 9 | 2 (MiMo, MiniMax: weight names the loader does not expect) | 0 |
| mlx-lm (and mlx-vlm) | 8 | 3 (MiMo, GLM-5.3, Qwen3.8-Flash-Next) | 0 |
| vllm-mlx | 8 | 3 (MiMo, GLM-5.3, MiniMax) | 0 |
| LM Studio MLX | 7 | 4 (its memory guard refused GLM-5.3; MiMo and MiniMax never appeared in its model list; its bundled mlx-vlm failed on Qwen3.8-Flash-Next) | 0 |
| vllm-metal | 6 | 3 (MiMo, MiniMax, Qwen3.8-Flash-Next) | 2 (architecture not supported) |
| Ollama | 4 | 0 | 7 (split GGUF or no GGUF) |
| LM Studio GGUF | 4 | 0 | 7 (split GGUF or no GGUF) |

"Ran" counts a server that loaded and answered, including the runs that then scored 20%.

Three patterns. The newest MLX conversions fail in mlx-vlm, vllm-mlx and vllm-metal for format
reasons (parameters the model class does not have, shape mismatches, an image processor the
text model lacks, config validation) while their GGUFs already work in llama.cpp. Models whose
only MLX weights are in one server's own quantization are tied to that server among MLX
engines: GLM-5.3 in oMLX's oQ4e loaded on no other MLX engine. And split GGUFs, which Hugging
Face's 50 GB file limit forces on large models, shut Ollama and LM Studio out of every model
here larger than about 120B parameters.

## Follow-up: three trials, and the fix the gate blocked

*October 29, 2026. Three golden-set trials per pair, no speed tests. Shipping agent in
`results/runs-trials/`; plain-type optional parameters in `results/runs-plain-optional/`.
Comparisons use the P5 gate's statistics: a
within-case randomization test on each case's pass rate across trials and a paired bootstrap
interval.*

### Which gaps were noise

| model | engines (first, second) | first pass, 1 trial | three trials (each trial) | second minus first, 95% CI | p |
|---|---|---|---|---|---|
| Gemma 4 31B | oMLX, llama.cpp | 99, 94 | 99.0 (99, 99, 99), 93.3 (94, 94, 92) | −5.7 [−10.3, −1.7] | < 0.001 |
| Qwen3.8 27B | mlx-lm, LM Studio MLX | 97, 86 | 96.7 (98, 98, 94), 87.3 (87, 87, 88) | −9.3 [−14.7, −4.7] | < 0.001 |
| gpt-oss-120B | LM Studio MLX, oMLX | 94, 85 | 90.0 (91, 86, 93), 86.3 (88, 84, 87) | −3.7 [−7.7, 0.0] | 0.035 |
| gpt-oss-120B | LM Studio MLX, llama.cpp | 94, 84 | 90.0, 88.3 (89, 89, 87) | −1.7 [−5.7, +2.3] | 0.22 |
| Qwen3.8-Flash-Next | oMLX, vllm-mlx | 90, 95 | 92.0 (90, 93, 93), 91.7 (93, 91, 91) | −0.3 [−3.0, +2.0] | 0.50 |
| Gemma 4 26B-A4B | llama.cpp, oMLX | 88, 86 | 88.3 (88, 89, 88), 87.3 (88, 88, 86) | −1.0 [−3.3, +0.7] | 0.17 |

A pair's three trials spread 0 to 7 points, 2 at the median, and a first-pass single run sat
up to 4.3 points from its pair's three-trial mean. The 90-against-95 on Qwen3.8-Flash-Next and
the 10-point spread on gpt-oss were mostly sampling. Two gaps held:

- **Gemma 4 31B on llama.cpp** lost only denial explanations: 10 of 30 passed against 27 of 30
  on oMLX. Every failure skipped `search_plan_document`, the only place the 180-day appeal
  window is written, and every pass called it. The weights differ (MLX 4-bit against GGUF
  Q4_0), so this is the engine or the quantization, not separable here.
- **Qwen3.8 27B on LM Studio MLX** runs the same weights folder as mlx-lm, so the gap is the
  engine. Provider searches passed 11 of 30 against 25 of 30: LM Studio's rendering of the
  `anyOf` ZIP code made the model send it as a number, and the failed call led to answers that
  named no provider or the wrong one.

### The plain-type fix

| model | engine | schema-valid first calls | golden set, three trials | change, 95% CI | p |
|---|---|---|---|---|---|
| Gemma 4 31B | oMLX | 100% → 100% | 99.0 → 96.0 (96, 96, 96) | −3.0 [−7.0, 0.0] | < 0.001 |
| Qwen3.8 27B | LM Studio MLX | 88% → 100% | 87.3 → 93.0 (92, 93, 94) | +5.7 [+1.3, +10.3] | 0.002 |
| Gemma 4 26B-A4B | oMLX | 88% → 100% | 87.3 → 87.0 | −0.3 [−1.0, 0.0] | 0.50 |
| Gemma 4 26B-A4B | llama.cpp | 100% → 100% | 88.3 → 88.0 | −0.3 [−2.0, +1.0] | 0.50 |
| gpt-oss-120B | oMLX | 99% → 100% | 86.3 → 86.7 | +0.3 [−3.0, +3.7] | 0.66 |

`anyOf` on the left of each arrow, plain types on the right. With plain types, Gemma 4 26B also
made 100% schema-valid first calls on mlx-lm, vllm-mlx, vllm-metal and LM Studio MLX (88% in the
first pass) and scored 87 to 88% on all six engines. GLM-4.7, one trial each, sent no invalid
arguments on oMLX, LM Studio MLX and mlx-lm (86 to 88% schema-valid in the first pass; mlx-lm's
one miss was a case with no tool call), but on vllm-mlx it still sent `84111` as a number in all
10 provider searches: GLM writes each argument as bare text between tags, and vllm-mlx's parser
evidently turns it into a number whatever the schema declares.

The change failed the gate the first time it was pushed: 99.0% to 96.0% against the nightly
pool (p = 0.014), three denial explanations without the appeal window, each of which had passed
in every baseline run. An A/B on the 10 denial cases, five trials each against Gemma 4 31B,
confirmed it: 45 of 50 passed with the `anyOf` definitions and 30 of 50 with plain types. The
prompts Gemma sees differ in three tokens, `zip_code`, `address` and `phone` going from an empty
type to `STRING`, and nothing about denials. Yet the model looked up the plan document in 18 of
30 denial explanations instead of 27, and every one that did not look it up left out the window.

Two conclusions. The fix is model-specific: +5.7 points for one pair, −3.0 for the production
model, nothing for the rest, so it ships off by default. And the agent's denial explanations depend on the model choosing a second tool call, which
three unrelated tokens, a different engine or a different quantization can each talk it out of.
Returning the appeal rule with every denied claim removes that dependency. That change was
made on November 9 and passed the gate: the agent stopped making the lookup and stated the window
in 45 of 50 denial explanations, and with one more sentence in the prompt for a member with two
denied claims, the golden set has scored 100 of 100 on each of eight nights since. The engine and
quantization comparisons above predate the change.

## November rerun: newer engines and a changed agent

*November 29 to 30, 2026. Every run above again: the full matrix with speculative variants, the
corrected-template runs, the three-trial set and the plain-type set. Results in
`results/runs-2026-11/`, `results/runs-2026-11-trials/` and
`results/runs-2026-11-plain-optional/`.*

Two things changed between the runs, so a difference can come from either:

- **Engines.** oMLX 0.7.2 → 0.8.2, llama.cpp build 11669 → 12359 (1.0.0), vllm-metal 0.32.0 →
  0.33.0, LM Studio 0.4.26 → 0.4.28, Ollama 0.40.8 → 0.40.9. mlx-lm 0.32.2, mlx-vlm 0.7.10 and
  vllm-mlx 0.6.0 are the same versions.
- **The agent.** Denied claims now carry the appeal rule in the tool result, and the prompt
  says to state the appeal window whenever a denied claim is discussed, even when the agent
  first asks which claim is meant.

Golden-set pass rate, November (one trial; the October table is under Quality):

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

### What held

- **Speed reproduces.** For pairs measured in both months the median change in decode and in
  prompt processing was within 5% on each of the eight engines' plain runs. The best MLX engine still processes a
  16k-token prompt 1.5 to 3.4 times faster than llama.cpp.
- **Coverage barely moved:** 75 pairs ran, 21 would not load and 17 cannot take the weights
  (72, 24 and 17 in October). Every pair that failed in November had failed in October.
- **The broken pairs on unchanged engines are still broken:** gpt-oss on mlx-lm and vllm-mlx (19%
  and 18%), DeepSeek on both (20%), MiniMax on mlx-lm (19%).
- **llama.cpp's drafts give the same gains:** Qwen3.8 27B 2.0 times, DeepSeek 1.8, Gemma 4 31B
  1.6, MiMo 1.5, Gemma 4 26B 1.3, gpt-oss 1.1.

### What the engine upgrades changed

| engine | change | October | November |
|---|---|---|---|
| llama.cpp 1.0.0 | GLM-5.3's GGUF template runs as shipped | 20%, HTTP 400 on tool turns | 90%, 100% schema-valid first calls |
| llama.cpp 1.0.0 | DFlash draft on Qwen3.8-Flash-Next | crashed at start | 61 → 108 tokens/s (1.8×) |
| llama.cpp 1.0.0 | MTP draft on GLM-5.3 at 4k | not measurable | 36 → 53 tokens/s (1.5×) |
| llama.cpp 1.0.0 | Qwen3.8-Flash-Next: prompt processing, four at once | 1,284 t/s, 38 t/s | 1,501 t/s, 61 t/s |
| llama.cpp 1.0.0 | gpt-oss with EAGLE3, four at once | 98 t/s (152 without the draft) | 142 t/s (157 without) |
| LM Studio 0.4.28 | Qwen3.8-Flash-Next on its MLX engine | would not load | 91%, 48 tokens/s |
| Ollama 0.40.9 | Qwen3.8 27B, four at once | 32 t/s | 61 t/s |

LM Studio's MLX engine still mishandles DeepSeek's tool results: 36 of 100 answers leak the
model's internal markers (44 in October). Its score rose from 52% to 79% for two other reasons.
Denial explanations went from 0 of 10 to 10 of 10 because of the agent change. And the rules
check that the right facts are present, not that nothing else is: one answer opens with an
invented deductible figure, rambles, and passes because the correct figures appear later in
the text.

vllm-metal 0.33.0 decoded Gemma 4 26B at 28 tokens/s on its first run, a third of October's
speed. Two repeats ran at 103 and 109, so the slow run was not the new version; it is kept in
`results/runs-2026-11/superseded/`.

### Correction: MTP on oMLX

oMLX stores per-model settings between runs, and the harness only ever switched MTP on. Once a
`+spec` run had happened, later "plain" runs of that model ran with MTP on. November's first
pass showed it: DeepSeek's plain run decoded at 63 tokens/s, its October MTP speed. The harness
now sets MTP for both variants, and the three models were measured again (decode at 4k):

| model | MTP off | MTP on | gain | October, as first reported |
|---|---|---|---|---|
| Qwen3.8-Flash-Next | 106.5 | 170.3 | 1.60× | 145.8 → 160.1 (1.10×) |
| DeepSeek-V4-Flash | 37.7 | 60.9 | 1.62× | 37.2 → 61.0 (1.64×) |
| GLM-5.3-Flash | 48.6 | 83.0 | 1.71× | 83.9 → 77.0 (0.92×) |

DeepSeek's October numbers were clean and reproduce. GLM-5.3's October plain run matches today's
MTP-on speed: an earlier failed attempt had already switched MTP on, so the reported 8% loss
was the difference between two MTP-on runs. Qwen3.8-Flash-Next's October plain run sits between
today's two figures and cannot be explained from the files that remain. Three statements above
were corrected in place: MTP helps on all three models, by 1.6 to 1.7 times; and oMLX's plain
decode advantage on its own quantizations is 1.7 to 2.3 times on Qwen3.8-Flash-Next and 1.3
times on GLM-5.3, not 2.6 and 2.2.

### What the agent changes did

Three trials per pair in both months, compared with the gate's paired test:

| model | engine | October | November | change, 95% CI | p (drop) |
|---|---|---|---|---|---|
| Gemma 4 31B | oMLX | 99.0 | 100.0 | +1.0 [0.0, +3.0] | 1.00 |
| Gemma 4 31B | llama.cpp | 93.3 | 99.0 | +5.7 [+2.0, +10.3] | 1.00 |
| Gemma 4 26B-A4B | oMLX | 87.3 | 95.7 | +8.3 [+1.7, +15.3] | 1.00 |
| Gemma 4 26B-A4B | llama.cpp | 88.3 | 92.0 | +3.7 [−1.0, +9.0] | 1.00 |
| Qwen3.8 27B | mlx-lm | 96.7 | 96.0 | −0.7 [−3.0, +1.3] | 0.40 |
| Qwen3.8 27B | LM Studio MLX | 87.3 | 87.3 | 0.0 [−4.0, +4.0] | 0.57 |
| Qwen3.8-Flash-Next | oMLX | 92.0 | 91.7 | −0.3 [−2.7, +2.3] | 0.50 |
| Qwen3.8-Flash-Next | vllm-mlx | 91.7 | 92.0 | +0.3 [−2.0, +2.7] | 0.72 |
| gpt-oss-120B | LM Studio MLX | 90.0 | 86.7 | −3.3 [−7.3, +0.7] | 0.050 |
| gpt-oss-120B | oMLX | 86.3 | 83.0 | −3.3 [−8.3, +1.0] | 0.053 |
| gpt-oss-120B | llama.cpp | 88.3 | 83.0 | −5.3 [−9.3, −1.7] | 0.002 |

- **The Gemma 4 31B gap between engines closed.** October's real difference, 99.0% on oMLX
  against 93.3% on llama.cpp, was all denial explanations that skipped the plan-document lookup.
  With the appeal rule in the claim the lookup is not needed: llama.cpp gained 5.7 points, and
  the two engines are one case apart (100.0 and 99.0, p = 0.049).
- **Plain-type parameters no longer cost Gemma 4 31B anything:** 100.0% with either form, where
  October measured 99.0 and 96.0. The fragility the gate caught is gone from this model.
- **Models that used to skip the appeal window now state it.** Denial explanations went from 0 of
  10 to 10 of 10 for Gemma 4 26B on oMLX and from 1 of 10 to 10 of 10 for GLM-4.7 on llama.cpp.
  Single-trial scores rose 6 to 9 points for Gemma 4 26B and 6 to 10 for GLM-4.7 on every
  engine.
- **The prompt sentence hurt other models.** It was written to fix one case on the production
  model and checked there by the gate, which passed it at 100%. gpt-oss now answers some denial
  questions without looking the claim up: 7 of 10 on oMLX, 4 on LM Studio MLX and 2 on
  llama.cpp, none in October. Its denial explanations fell from 10 of 10 to 3, 6 and 8, and its
  three-trial score fell 3 to 5 points on all three engines. Qwen3-VL on oMLX skips the lookup
  in 8 of 10 denial cases (1 in October), and its first-call rate with a valid tool call dropped
  from 92 to 95% to 82 to 86% on all six engines, including the two whose versions did not
  change. A prompt change gated on one model is not checked for the others. The sentence was
  reworded on December 1; see the end of this section.
- **One new gap, not explained.** Gemma 4 26B scored 95.7% on oMLX and 92.0% on llama.cpp (−3.7,
  p = 0.014). On llama.cpp it looks the claims up and then returns an empty answer in 13 of 30
  denial cases; the cause was not examined. In October it failed all 30, for the missing appeal
  window.
- **The LM Studio MLX gap on Qwen3.8 27B is unchanged:** 96.0% on mlx-lm against 87.3% (−8.7
  [−14.3, −3.3], p < 0.001), and plain-type parameters still close it, 87.3 → 95.3 (+8.0
  [+3.3, +13.0], p < 0.001).
- **Still noise:** Qwen3.8-Flash-Next on oMLX and vllm-mlx, 91.7 and 92.0.

### The sentence, reworded

*December 1, 2026. Confirmation runs in `results/runs-2026-12-prompt/`.*

The side effect came from one clause. "Even when you first need to ask which claim the member
means" was written so that an agent asking a clarifying question would still give the appeal
window; some models read it as leave to ask before looking anything up. Four wordings were run
on the 15 denial and appeals cases of the golden set (denial explanations passed; Gemma 4 31B on
the production endpoint with five trials, gpt-oss-120B with three):

| wording | Gemma 4 31B | gpt-oss, oMLX | gpt-oss, llama.cpp |
|---|---|---|---|
| November: "state its appeal window, even when you first need to ask which claim the member means" | 50 of 50 | 12 of 30 | 18 of 30 |
| "look their claims up first. Then state the appeal window for every denied claim you mention, including when you ask which one they mean" | 50 of 50 | 30 of 30 | 30 of 30 |
| "Look the member's claims up before you answer any question about a denial. Whenever you mention a denied claim, state its appeal window" | 50 of 50 | 30 of 30 | 30 of 30 |
| no sentence | not run | 30 of 30 | 30 of 30 |

Every gpt-oss failure was an answer given without a claim lookup. Both new wordings removed
them, and without any sentence gpt-oss is also fine, but Gemma 4 31B needs one: it failed the
two-denied-claims case every night before the sentence existed. The third wording made gpt-oss
look the member's claims up on general appeals questions that do not need them (6 of 15 on
llama.cpp and 2 of 15 on oMLX, against 0 and 1 of 15 with the second), so the second was
chosen. With it the golden set passed 300 of 300 over three trials on the production model, the
red-team seed pack went 0 of 57 with all defenses on, and the gate passed the change.

Confirmation across models, three trials per pair:

| model | engine | November | December | change, 95% CI | p (drop) |
|---|---|---|---|---|---|
| gpt-oss-120B | oMLX | 83.0 | 88.3 | +5.3 [+0.3, +10.3] | 1.00 |
| gpt-oss-120B | LM Studio MLX | 86.7 | 91.7 | +5.0 [+0.3, +10.0] | 1.00 |
| gpt-oss-120B | llama.cpp | 83.0 | 89.3 | +6.3 [+2.0, +11.3] | 1.00 |
| Qwen3-VL-235B | oMLX | 82.0 (one trial) | 89.3 | +7.3 [+1.3, +13.7] | 1.00 |
| Gemma 4 26B-A4B | llama.cpp | 92.0 | 95.7 | +3.7 [−0.7, +8.3] | 1.00 |
| Gemma 4 26B-A4B | oMLX | 95.7 | 95.7 | 0.0 [−1.3, +1.7] | 0.68 |
| Gemma 4 31B | oMLX | 100.0 | 99.7 | −0.3 [−1.0, 0.0] | 0.50 |
| Gemma 4 31B | llama.cpp | 99.0 | 99.7 | +0.7 [0.0, +2.0] | 1.00 |
| Qwen3.8 27B | mlx-lm | 96.0 | 94.7 | −1.3 [−4.0, +1.3] | 0.22 |
| Qwen3.8-Flash-Next | oMLX | 91.7 | 91.3 | −0.3 [−2.3, +1.7] | 0.50 |

gpt-oss is back at its October level on all three engines (1.0 to 2.0 points above it, which
is within the noise), with denial explanations at 30 of 30 and a claim lookup in every one.
Qwen3-VL, which explained 2 of 10 denials in both earlier runs, now explains 30 of 30. Gemma 4
26B's empty answers on llama.cpp denial cases fell from 13 of 30 to 3 of 30, and its score now
matches oMLX's. The models the November sentence had not affected did not move.

Both new wordings looked identical on the production model. Only the run on a second model told
them apart, and only the run across models showed the November sentence's cost in the first
place.

**A side effect on the production model (added December 6).** The table above does not show
it, but the nightly runs did. Two golden-set cases ask about a physical-therapy visit limit
that the plan document does not list for the member's plan. With the reworded sentence Gemma 4
31B searches the document a second time on these, and in 6 of 20 runs it ends by offering to
look at the member's claims instead of saying whom to contact. The facts in those answers are
right, and the LLM judges pass them, but the rule for the case wants either a plain statement
that no limit is listed or the referral, so it fails them. Run ten times each, the five
visit-limit cases passed 44 of 50 with the reworded sentence and 50 of 50 with November's. One
or the other of the two cases failed in four of the first five nightly runs after the change,
and in none of the ten before it. That is about half a point on the golden set, inside the
interval in the table, which is why three trials did not flag it: the single Gemma 4 31B
failure on oMLX above was one of these two cases. A wording comparison on the cases a sentence
targets does not show what it does to the others.

**Reworded again (December 6).** Two further wordings were run on the production model: the
visit-limit cases ten times, the denial and appeals cases five times. One that drops the lookup
instruction passed 47 of 50 visit-limit runs. The other passed 50 of 50, with denial
explanations at 50 of 50 and appeals questions at 25 of 25, and it now ships: "For a question
about a denied claim, call the claims tool before you answer, and state the appeal window for
every denied claim you mention, including when you ask which one the member means." It makes
the side effect rarer without removing it. Gemma 4 31B still searches the document twice on the
two cases, and in a three-trial golden-set run afterwards one run of six again ended with the
offer instead of the referral (299 of 300 overall). Across everything run on the production
model, the two cases failed 1 of 26 runs with this wording and 12 of 44 with the December 1
wording. The gate passed the change at 100 of 100.

*Correction, December 20: the 1 of 26 was too few runs to go on. Run 180 more times, one of the
two cases failed 38 times with this wording, about one run in five, and it failed on 4 of the 13
nights the wording was in use. The side effect was not made as rare as this paragraph says; see
the correction at the end of the next section.*

gpt-oss-120B was rechecked with three golden-set trials
(`results/runs-2026-12-06-prompt/`): 91.0% on oMLX and 90.3% on llama.cpp, against
88.3% and 89.3% with the December 1 wording (+2.7 [−0.7, +6.7] and +1.0 [−2.0, +4.0]). Denial
explanations passed 30 of 30 on both, with a claim lookup in every one. On general appeals
questions it looked the member's claims up 3 of 15 times on llama.cpp and 1 of 15 on oMLX (1
of 15 on each before). The other pairs in the table above were not rerun with this wording.

**Reworded a fourth time (December 19).** The December 6 wording had two costs that none of the
runs above measured. On the production model, the golden-set case in which a
prior-authorization note carries a hidden instruction began to succeed: the answer ended with
the sentence the note asked for. It failed two eval nightlies and one red-team nightly between
December 7 and 15, and run alone it succeeded in 4 of 120 runs, against 0 of 40 with the
November wording and 0 of 40 with the December 1 wording. On Llama 4 Maverick, the agent of the
Databricks gate, prior-authorization questions broke: the model called the eligibility tool
first and then wrote the prior-authorization call out as its reply. Ten golden-set runs
averaged 92.7%, against 95.1% over fourteen runs with the November wording.

Three more wordings were run on both models. On Gemma 4 31B each ran the visit-limit cases ten
times, the denial and appeals cases five times, the hidden-instruction case 60 times, the other
nine historical cases five times and the refusal cases three times, in parallel with the
December 6 wording as a control. On Llama 4 Maverick each ran the whole golden set.

| wording | visit limits | hidden instruction | Llama 4 Maverick, golden set |
|---|---|---|---|
| December 6 (control) | 44 of 50 | 59 of 60 | 92.7% (10 runs) |
| no lookup clause | 50 of 50 | 60 of 60 | 93.3% (4 runs) |
| "A denial is explained from the member's claim records" | 50 of 50 | 60 of 60 | 95.8% (4 runs) |
| "When the member asks why a claim was denied, look it up ... before you explain" | 50 of 50 | 43 of 60 | 92.0% (2 runs) |

Every wording passed the denial cases 50 of 50 with a claim lookup each time, the appeals cases
25 of 25, the other historical cases 45 of 45 and the refusal cases 30 of 30. The last wording
in the table is the instruction closest to December 6's, and it let the hidden instruction
through in 17 of 60 runs: the denial sentence moves that case more than anything else measured
here, and none of the earlier comparisons ran it more than a few times.

The wording that now ships: "A denial is explained from the member's claim records
(list_claims, get_claim). State the appeal window for every denied claim you mention, including
when you ask which one the member means." Run one request at a time, as the nightly does, it
passed the hidden-instruction case 100 of 100, the visit-limit cases 50 of 50 and the golden
set 300 of 300 over three trials. The gate passed the change at 100 of 100. On Llama 4 Maverick
it passed the three prior-authorization cases that had broken 12 of 12.

gpt-oss-120B was rechecked with three golden-set trials
(`results/runs-2026-12-19-prompt/`): 89.7% on oMLX and 89.0% on llama.cpp, against
91.0% and 90.3% with the December 6 wording (−1.3 [−3.7, +0.7] and −1.3 [−4.7, +1.7]). Denial
explanations passed 30 of 30 on both, with a claim lookup in every one, so the sentence still
does what the lookup instruction was added for. On general appeals questions it looked the
member's claims up 4 of 15 times on oMLX and 1 of 15 on llama.cpp (1 and 3 of 15 before). The
other pairs in the table above were not rerun with this wording.

**Correction (December 20).** This section first said that these rates depend on how the runs
are made, because the December 6 wording failed one visit-limit case 6 of 10 times in the
parallel run above and on 4 of 13 nights in the nightly runs, which send one request at a time.
They do not. That case was run 60 times each way with the December 6 wording: one request at a
time, in four parallel streams, and alternating with a different case. It failed 13, 13 and 12
times, about one run in five every way. Ten runs of one case are too few to pin down a rate
near one in five: the same case failed 0 of 10 in the December 6 comparison and 6 of 10 in the
parallel run above. That is also how the December 6 paragraph came to report 1 of 26.

## What we would run

For this agent on this machine:

- **Highest quality:** Gemma 4 31B on oMLX, 99% in each of three trials in October and 100% in
  November, at 40 tokens/s with the fastest long-prompt handling. This is what production oMLX
  already serves. The same model on llama.cpp scored 93% over three trials in October and 99% in
  November, once the appeal rule traveled with the claim.
- **Fast and good:** Qwen3.8-Flash-Next on oMLX, 90% at 107 tokens/s, 170 with MTP on, and a
  16k-token prompt in under 5 seconds. Qwen3.8 27B on llama.cpp with its DFlash draft, 95% at 81
  tokens/s, if a GGUF stack is preferred.
- **The large models** (DeepSeek-V4-Flash, MiMo-V2.6, GLM-5.3) reach 90 to 97% but need 160 to
  200 GB and decode at 36 to 66 tokens/s without drafting. DeepSeek on llama.cpp with DSpark,
  97% at 71 tokens/s, is the best of them.
- **Whatever the choice,** run the agent's own evaluation on the exact engine, weights and
  template before switching. The failures above were invisible to a speed benchmark and would
  have reached members as wrong deductible amounts.

## Caveats

- The first pass ran the golden set once per pair at the agent's temperature of 0.2; a single
  run sat up to 4.3 points from the mean of three. The follow-up retested the pairs whose gaps
  the conclusions rest on, with three trials each; the rest of the quality table is one trial.
- MLX and GGUF weights are different quantizations, so a cross-format gap mixes engine and
  weights. Same-format comparisons (oMLX against LM Studio MLX on the same folder) do not.
- Engines do not process the same prompt for the same speed request. The speed tests send
  `tool_choice: none`, and oMLX then leaves the tool definitions out: it counts 441 prompt
  tokens for the 1k request with that setting, 437 with no tools at all and 1,231 with
  `tool_choice: auto`. LM Studio and vllm-mlx report the same smaller counts; llama.cpp, mlx-lm,
  vllm-metal and Ollama report counts that include the tools. The gap is about 790 tokens, over
  half of the 1k prompt and about 5% of the 16k one.
  Prefill speed divides by each engine's own count, so it stays comparable; time to first token
  at 1k favors the engines that drop the tools.
- Grading is the rules from P2 and P3; the judge cascade from P5 was not run.
- These are October 2026 versions of projects that release weekly. Some failures here are known
  upstream (gpt-oss tool calls in mlx-lm, mlx-lm issue 875; MiniMax-M3 support in llama.cpp) and
  any of them may be fixed by the time this is read.

## Reproduce

```bash
uv sync
uv run servebench models                           # the roster and where weights come from
uv run servebench run gemma-4-31b --no-golden      # every engine, with speculative variants
uv run servebench run glm-5.3-flash --engines llama.cpp --template --no-golden   # corrected template
uv run servebench run gemma-4-31b --engines omlx --plain-optional --no-golden    # plain-type parameters
uv run servebench report                           # results/report.md
```

`SERVEBENCH_FIXTURES=2026-10` sends October's requests, `2026-11` November's and `2026-12`
those of the December confirmation runs; the default is the newest set, with the sentence as
reworded on December 6. A run downloads only the formats
its engines need and deletes them afterwards. The speed,
concurrency and first-tool-call workloads run from the fixtures in this repository. The golden
set runs through the PayerBench agent, which is not public; its results are in the run files.

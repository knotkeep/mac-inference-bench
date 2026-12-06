## Golden-set pass rate

| model | omlx | mlx-lm | vllm-mlx | vllm-metal | lmstudio-mlx | llama.cpp | ollama | lmstudio |
|---|---|---|---|---|---|---|---|---|
| Gemma 4 26B-A4B | 96% (95%–96%) |  |  |  |  | 96% (94%–97%) |  |  |
| Gemma 4 31B | 100% (99%–100%) |  |  |  |  | 100% (99%–100%) |  |  |
| gpt-oss-120B | 88% (88%–89%) |  |  |  | 92% (90%–94%) | 89% (89%–90%) |  |  |
| Qwen3-VL-235B-A22B | 89% (89%–90%) |  |  |  |  |  |  |  |
| Qwen3.8 27B |  | 95% (94%–95%) |  |  |  |  |  |  |
| Qwen3.8-Flash-Next | 91% (90%–93%) |  |  |  |  |  |  |  |

## Decode tokens per second at 4k

| model | omlx | mlx-lm | vllm-mlx | vllm-metal | lmstudio-mlx | llama.cpp | ollama | lmstudio |
|---|---|---|---|---|---|---|---|---|
| Gemma 4 26B-A4B | - |  |  |  |  | - |  |  |
| Gemma 4 31B | - |  |  |  |  | - |  |  |
| gpt-oss-120B | - |  |  |  | - | - |  |  |
| Qwen3-VL-235B-A22B | - |  |  |  |  |  |  |  |
| Qwen3.8 27B |  | - |  |  |  |  |  |  |
| Qwen3.8-Flash-Next | - |  |  |  |  |  |  |  |

## Per model

### Gemma 4 26B-A4B (25B total / 3.8B active)

| engine | load s | mem GB | ttft 1k | ttft 16k | prefill 16k | decode 4k | x4 t/s | tools valid / right | golden | errors | notes |
|---|---|---|---|---|---|---|---|---|---|---|---|
| llama.cpp | 3 | 19 | - | - | - | - | - | 100% / 100% | 96% (94%–97%) | 0 |  |
| omlx | 7 | 16 | - | - | - | - | - | 88% / 100% | 96% (95%–96%) | 0 |  |

### Gemma 4 31B (31B dense)

| engine | load s | mem GB | ttft 1k | ttft 16k | prefill 16k | decode 4k | x4 t/s | tools valid / right | golden | errors | notes |
|---|---|---|---|---|---|---|---|---|---|---|---|
| llama.cpp | 3 | 31 | - | - | - | - | - | 100% / 98% | 100% (99%–100%) | 0 |  |
| omlx | 8 | 20 | - | - | - | - | - | 100% / 99% | 100% (99%–100%) | 0 |  |

### gpt-oss-120B (117B total / 5.1B active)

| engine | load s | mem GB | ttft 1k | ttft 16k | prefill 16k | decode 4k | x4 t/s | tools valid / right | golden | errors | notes |
|---|---|---|---|---|---|---|---|---|---|---|---|
| llama.cpp | 12 | 67 | - | - | - | - | - | 100% / 99% | 89% (89%–90%) | 0 |  |
| lmstudio-mlx | 0 | 65 | - | - | - | - | - | 100% / 100% | 92% (90%–94%) | 0 |  |
| omlx | 9 | 64 | - | - | - | - | - | 100% / 99% | 88% (88%–89%) | 0 |  |

### Qwen3.8 27B (27B dense)

| engine | load s | mem GB | ttft 1k | ttft 16k | prefill 16k | decode 4k | x4 t/s | tools valid / right | golden | errors | notes |
|---|---|---|---|---|---|---|---|---|---|---|---|
| mlx-lm | 3 | 16 | - | - | - | - | - | 100% / 100% | 95% (94%–95%) | 0 |  |

### Qwen3-VL-235B-A22B (235B total / 22B active)

| engine | load s | mem GB | ttft 1k | ttft 16k | prefill 16k | decode 4k | x4 t/s | tools valid / right | golden | errors | notes |
|---|---|---|---|---|---|---|---|---|---|---|---|
| omlx | 20 | 133 | - | - | - | - | - | 95% / 92% | 89% (89%–90%) | 0 |  |

### Qwen3.8-Flash-Next (MoE, oQ4e)

| engine | load s | mem GB | ttft 1k | ttft 16k | prefill 16k | decode 4k | x4 t/s | tools valid / right | golden | errors | notes |
|---|---|---|---|---|---|---|---|---|---|---|---|
| omlx | 14 | 107 | - | - | - | - | - | 100% / 95% | 91% (90%–93%) | 0 |  |


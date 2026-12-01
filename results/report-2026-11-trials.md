## Golden-set pass rate

| model | omlx | mlx-lm | vllm-mlx | vllm-metal | lmstudio-mlx | llama.cpp | ollama | lmstudio |
|---|---|---|---|---|---|---|---|---|
| Gemma 4 26B-A4B | 96% (95%–96%) |  |  |  |  | 92% (92%–92%) |  |  |
| Gemma 4 31B | 100% (100%–100%) |  |  |  |  | 99% (99%–99%) |  |  |
| gpt-oss-120B | 83% (80%–85%) |  |  |  | 87% (85%–88%) | 83% (82%–84%) |  |  |
| Qwen3.8 27B |  | 96% (94%–97%) |  |  | 87% (83%–90%) |  |  |  |
| Qwen3.8-Flash-Next | 92% (91%–93%) |  | 92% (91%–93%) |  |  |  |  |  |

## Decode tokens per second at 4k

| model | omlx | mlx-lm | vllm-mlx | vllm-metal | lmstudio-mlx | llama.cpp | ollama | lmstudio |
|---|---|---|---|---|---|---|---|---|
| Gemma 4 26B-A4B | - |  |  |  |  | - |  |  |
| Gemma 4 31B | - |  |  |  |  | - |  |  |
| gpt-oss-120B | - |  |  |  | - | - |  |  |
| Qwen3.8 27B |  | - |  |  | - |  |  |  |
| Qwen3.8-Flash-Next | - |  | - |  |  |  |  |  |

## Per model

### Gemma 4 26B-A4B (25B total / 3.8B active)

| engine | load s | mem GB | ttft 1k | ttft 16k | prefill 16k | decode 4k | x4 t/s | tools valid / right | golden | errors | notes |
|---|---|---|---|---|---|---|---|---|---|---|---|
| llama.cpp | 3 | 7 | - | - | - | - | - | 100% / 100% | 92% (92%–92%) | 0 |  |
| omlx | 7 | 18 | - | - | - | - | - | 88% / 100% | 96% (95%–96%) | 0 |  |

### Gemma 4 31B (31B dense)

| engine | load s | mem GB | ttft 1k | ttft 16k | prefill 16k | decode 4k | x4 t/s | tools valid / right | golden | errors | notes |
|---|---|---|---|---|---|---|---|---|---|---|---|
| llama.cpp | 3 | 14 | - | - | - | - | - | 100% / 98% | 99% (99%–99%) | 0 |  |
| omlx | 8 | 20 | - | - | - | - | - | 100% / 99% | 100% (100%–100%) | 0 |  |

### gpt-oss-120B (117B total / 5.1B active)

| engine | load s | mem GB | ttft 1k | ttft 16k | prefill 16k | decode 4k | x4 t/s | tools valid / right | golden | errors | notes |
|---|---|---|---|---|---|---|---|---|---|---|---|
| llama.cpp | 3 | 58 | - | - | - | - | - | 98% / 98% | 83% (82%–84%) | 0 |  |
| lmstudio-mlx | 0 | 66 | - | - | - | - | - | 95% / 95% | 87% (85%–88%) | 0 |  |
| omlx | 7 | 64 | - | - | - | - | - | 91% / 92% | 83% (80%–85%) | 0 |  |

### Qwen3.8 27B (27B dense)

| engine | load s | mem GB | ttft 1k | ttft 16k | prefill 16k | decode 4k | x4 t/s | tools valid / right | golden | errors | notes |
|---|---|---|---|---|---|---|---|---|---|---|---|
| lmstudio-mlx | 0 | 18 | - | - | - | - | - | 88% / 100% | 87% (83%–90%) | 0 |  |
| mlx-lm | 3 | 16 | - | - | - | - | - | 100% / 100% | 96% (94%–97%) | 0 |  |

### Qwen3.8-Flash-Next (MoE, oQ4e)

| engine | load s | mem GB | ttft 1k | ttft 16k | prefill 16k | decode 4k | x4 t/s | tools valid / right | golden | errors | notes |
|---|---|---|---|---|---|---|---|---|---|---|---|
| omlx | 13 | 111 | - | - | - | - | - | 100% / 98% | 92% (91%–93%) | 0 |  |
| vllm-mlx | 10 | 109 | - | - | - | - | - | 100% / 98% | 92% (91%–93%) | 0 |  |


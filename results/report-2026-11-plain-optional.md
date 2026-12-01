## Golden-set pass rate

| model | omlx | mlx-lm | vllm-mlx | vllm-metal | lmstudio-mlx | llama.cpp | ollama | lmstudio |
|---|---|---|---|---|---|---|---|---|
| Gemma 4 26B-A4B | 96% (95%–96%) | 97% (96%–99%) | 97% (96%–97%) | 97% (96%–98%) | 95% (94%–97%) | 94% (94%–95%) |  |  |
| Gemma 4 31B | 100% (100%–100%) |  |  |  |  |  |  |  |
| GLM-4.7 | 95% | 95% | 92% |  | 97% |  |  |  |
| gpt-oss-120B | 81% (77%–83%) |  |  | 81% (78%–84%) |  |  |  |  |
| Qwen3.8 27B |  |  |  |  | 95% (93%–97%) |  |  |  |

## Decode tokens per second at 4k

| model | omlx | mlx-lm | vllm-mlx | vllm-metal | lmstudio-mlx | llama.cpp | ollama | lmstudio |
|---|---|---|---|---|---|---|---|---|
| Gemma 4 26B-A4B | - | - | - | - | - | - |  |  |
| Gemma 4 31B | - |  |  |  |  |  |  |  |
| GLM-4.7 | - | - | - |  | - |  |  |  |
| gpt-oss-120B | - |  |  | - |  |  |  |  |
| Qwen3.8 27B |  |  |  |  | - |  |  |  |

## Per model

### Gemma 4 26B-A4B (25B total / 3.8B active)

| engine | load s | mem GB | ttft 1k | ttft 16k | prefill 16k | decode 4k | x4 t/s | tools valid / right | golden | errors | notes |
|---|---|---|---|---|---|---|---|---|---|---|---|
| llama.cpp | 3 | 19 | - | - | - | - | - | 100% / 100% | 94% (94%–95%) | 0 |  |
| lmstudio-mlx | 0 | 18 | - | - | - | - | - | 100% / 100% | 95% (94%–97%) | 0 |  |
| mlx-lm | 3 | 15 | - | - | - | - | - | 99% / 99% | 97% (96%–99%) | 0 |  |
| omlx | 7 | 18 | - | - | - | - | - | 100% / 100% | 96% (95%–96%) | 0 |  |
| vllm-metal | 27 | 212 | - | - | - | - | - | 100% / 100% | 97% (96%–98%) | 0 |  |
| vllm-mlx | 6 | 17 | - | - | - | - | - | 100% / 100% | 97% (96%–97%) | 0 |  |

### GLM-4.7 (358B total / 32B active)

| engine | load s | mem GB | ttft 1k | ttft 16k | prefill 16k | decode 4k | x4 t/s | tools valid / right | golden | errors | notes |
|---|---|---|---|---|---|---|---|---|---|---|---|
| lmstudio-mlx | 4 | 156 | - | - | - | - | - | 100% / 98% | 97% | 0 |  |
| mlx-lm | 19 | 155 | - | - | - | - | - | 96% / 92% | 95% | 0 |  |
| omlx | 23 | 155 | - | - | - | - | - | 98% / 94% | 95% | 0 |  |
| vllm-mlx | 22 | 155 | - | - | - | - | - | 85% / 94% | 92% | 0 |  |

### Qwen3.8 27B (27B dense)

| engine | load s | mem GB | ttft 1k | ttft 16k | prefill 16k | decode 4k | x4 t/s | tools valid / right | golden | errors | notes |
|---|---|---|---|---|---|---|---|---|---|---|---|
| lmstudio-mlx | 0 | 18 | - | - | - | - | - | 100% / 100% | 95% (93%–97%) | 0 |  |

### Gemma 4 31B (31B dense)

| engine | load s | mem GB | ttft 1k | ttft 16k | prefill 16k | decode 4k | x4 t/s | tools valid / right | golden | errors | notes |
|---|---|---|---|---|---|---|---|---|---|---|---|
| omlx | 7 | 21 | - | - | - | - | - | 100% / 99% | 100% (100%–100%) | 0 |  |

### gpt-oss-120B (117B total / 5.1B active)

| engine | load s | mem GB | ttft 1k | ttft 16k | prefill 16k | decode 4k | x4 t/s | tools valid / right | golden | errors | notes |
|---|---|---|---|---|---|---|---|---|---|---|---|
| omlx | 7 | 64 | - | - | - | - | - | 91% / 91% | 81% (77%–83%) | 0 |  |
| vllm-metal | 28 | 217 | - | - | - | - | - | 94% / 94% | 81% (78%–84%) | 0 |  |


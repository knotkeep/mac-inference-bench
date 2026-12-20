## Golden-set pass rate

| model | omlx | mlx-lm | vllm-mlx | vllm-metal | lmstudio-mlx | llama.cpp | ollama | lmstudio |
|---|---|---|---|---|---|---|---|---|
| gpt-oss-120B | 90% (87%–92%) |  |  |  |  | 89% (88%–90%) |  |  |

## Decode tokens per second at 4k

| model | omlx | mlx-lm | vllm-mlx | vllm-metal | lmstudio-mlx | llama.cpp | ollama | lmstudio |
|---|---|---|---|---|---|---|---|---|
| gpt-oss-120B | - |  |  |  |  | - |  |  |

## Per model

### gpt-oss-120B (117B total / 5.1B active)

| engine | load s | mem GB | ttft 1k | ttft 16k | prefill 16k | decode 4k | x4 t/s | tools valid / right | golden | errors | notes |
|---|---|---|---|---|---|---|---|---|---|---|---|
| llama.cpp | 3 | 67 | - | - | - | - | - | 100% / 100% | 89% (88%–90%) | 0 |  |
| omlx | 9 | 69 | - | - | - | - | - | 99% / 98% | 90% (87%–92%) | 0 |  |


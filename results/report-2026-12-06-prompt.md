## Golden-set pass rate

| model | omlx | mlx-lm | vllm-mlx | vllm-metal | lmstudio-mlx | llama.cpp | ollama | lmstudio |
|---|---|---|---|---|---|---|---|---|
| gpt-oss-120B | 91% (90%–92%) |  |  |  |  | 90% (89%–93%) |  |  |

## Decode tokens per second at 4k

| model | omlx | mlx-lm | vllm-mlx | vllm-metal | lmstudio-mlx | llama.cpp | ollama | lmstudio |
|---|---|---|---|---|---|---|---|---|
| gpt-oss-120B | - |  |  |  |  | - |  |  |

## Per model

### gpt-oss-120B (117B total / 5.1B active)

| engine | load s | mem GB | ttft 1k | ttft 16k | prefill 16k | decode 4k | x4 t/s | tools valid / right | golden | errors | notes |
|---|---|---|---|---|---|---|---|---|---|---|---|
| llama.cpp | 3 | 67 | - | - | - | - | - | 100% / 100% | 90% (89%–93%) | 0 |  |
| omlx | 8 | 65 | - | - | - | - | - | 100% / 99% | 91% (90%–92%) | 0 |  |


# Local Model Benchmarks — Apple M1 Ultra

## Setup
- Machine: Apple M1 Ultra, 128 GB unified memory
- oMLX 0.5.3, Tess-server 0.00.018
- All benchmarks run with clean GPU state (verified 0 B active memory between runs)

## Models Tested
| Model | Backend | Weights |
|---|---|---|
| Qwen36-35B-A3B FP16 | oMLX LLM | 21 GB |
| Laguna S-2.1 oQ2e | oMLX LLM | 36 GB |
| Laguna S-2.1 oQ3e | oMLX LLM | 49 GB |
| Laguna S-2.1 Q4_K_M | Tess DFlash | 75 GB |
| Bonsai Q2 27B | oMLX LLM | — |
| ThinkingCap 27B oQ4e | oMLX LLM | 18 GB |
| Tess-4 35B Q8/Q4 | Tess MTP-5 | 38 GB |

## Performance Results (64K context)
| Model | PP t/s | TG t/s | MTP acc |
|---|---|---|---|
| Qwen36-35B (oMLX FP16) | 1037 | 63.1 | — |
| Tess-4 35B Q8 | 831 | 59.6 | 88.7% |
| Laguna oQ2e | 289 | 29.2 | — |
| Laguna oQ3e | 286 | 29.7 | — |
| Bonsai Q2 27B | 235 | 25.5 | — |
| ThinkingCap 27B | 233 | 22.2 | — |
| Laguna DFlash (8K) | 290 | 22.4 | 53.5% |

## Recommendation
**Primary pair: Qwen36-35B (reasoning) + Laguna oQ2e (coding/direct output)**

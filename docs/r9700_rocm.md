# SenseNova-Loop-9B on one Radeon AI PRO R9700

English | [简体中文](r9700_rocm_CN.md)

Local smoke tests on **one AMD Radeon AI PRO R9700 (32 GB, gfx1201)** with **ROCm 10.1.0 and HIP 7.16.26385** on December 2, 2026. The host used Linux kernel `7.0.0-42-generic` and amdgpu module `7.1.9.31600000`. Each row reports a single run.

| Workload | Configured window | Prompt tokens | Prompt eval | Decode | Timed decode steps | Result |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| Text | 4,096 | 27 | 18.20 tokens/s | 16.12 tokens/s | 3 | `91` |
| Image Q&A | 8,192 | 216 | 92.14 tokens/s | 22.06 tokens/s | 46 | `Blue` |

Both runs reported **58/58 layers offloaded to ROCm0**. The text test asked for 13 × 7. The image test asked for the color of the circle. The image encoder reported 0.861 s. Decode throughput comes from the runtime eval timer. Runs used a HIP build, standard decoding, temperature 0 and seed 42.

<img src="assets/r9700/loop-vision-input.png" alt="Loop test input with a red square and a blue circle" width="256">

Configured window sizes reflect the allocated context. The largest usable context on this GPU and sustained decode throughput with longer outputs are pending. [SenseNova-Loop](https://github.com/OpenSenseNova/SenseNova-Loop/tree/e19d54117b23e83b6719f1d17bba381b8396b3a5) · [Loop GGUF revision](https://huggingface.co/sensenova/SenseNova-Loop-9B-GGUF/tree/921744aac9f0f2d4b55908b2e06def8056236867) · [llama.cpp HIP source revision](https://github.com/blueswhen/llama.cpp/tree/2683845da0871e81a689fd8609a2c0458f5b5777).

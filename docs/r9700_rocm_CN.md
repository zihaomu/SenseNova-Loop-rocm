# SenseNova-Loop-9B R9700 单卡实测

[English](r9700_rocm.md) | 简体中文

2026 年 12 月 2 日在 **单张 AMD Radeon AI PRO R9700（32 GB，gfx1201）** 上完成基础推理验证。环境为 **ROCm 10.1.0、HIP 7.16.26385**，Linux 内核 `7.0.0-42-generic`，amdgpu 模块 `7.1.9.31600000`。表中每行对应一次运行。

| 测试 | 配置窗口 | 实际输入 | 输入处理速度 | 输出解码速度 | 解码计时次数 | 结果 |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| 文本 | 4,096 | 27 token | 18.20 token/s | 16.12 token/s | 3 | `91` |
| 看图问答 | 8,192 | 216 token | 92.14 token/s | 22.06 token/s | 46 | `Blue` |

两次运行都报告 **58/58 层卸载到 ROCm0**。文本题为 13 × 7，看图题询问圆形颜色，图像编码用时 0.861 秒。输出速度来自运行时的解码计时。两次都使用 HIP 构建、普通解码、temperature 0 和 seed 42。

<img src="assets/r9700/loop-vision-input.png" alt="Loop 测试图，左边是红色方块，右边是蓝色圆形" width="256">

窗口大小为运行时配置值。单卡最大可用上下文和较长输出下的持续解码速度待测。 [SenseNova-Loop](https://github.com/OpenSenseNova/SenseNova-Loop/tree/e19d54117b23e83b6719f1d17bba381b8396b3a5) · [Loop GGUF 版本](https://huggingface.co/sensenova/SenseNova-Loop-9B-GGUF/tree/921744aac9f0f2d4b55908b2e06def8056236867) · [llama.cpp HIP 源码版本](https://github.com/blueswhen/llama.cpp/tree/2683845da0871e81a689fd8609a2c0458f5b5777)

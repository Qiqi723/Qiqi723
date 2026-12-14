# Wenqi Ye

I’m an M.S. student in Computer Engineering at UC San Diego and contribute to [Splash](https://github.com/incoai/splash), Inco AI’s open-source inference engine. I write Metal kernels to reduce the time and memory needed to run language and video models on Apple silicon.

[Personal website](https://qiqi723.github.io/Wenqi_Ye.github.io/) · [CV](https://qiqi723.github.io/Wenqi_Ye.github.io/files/Wenqi_Ye_Resume.pdf) · [My Splash fork](https://github.com/Qiqi723/splash) · [MiniMax-H3 video demos](https://h3-showcase.pages.dev/)

### Pika-6 on Apple M4

I implemented training-free block-sparse attention for Pika-6 in Metal. The first two denoising steps stay dense. In later steps, I select video blocks per query using the mean score plus 0.7 standard deviations, keep nearby spatial and temporal blocks, and use a centroid-based residual to approximate skipped blocks.

| One 480p text-to-video request | Dense | Sparse | Time saved |
| --- | ---: | ---: | ---: |
| Server job | 40m 00s | 34m 43s | **13.2%** |
| Denoising | 2,076.2 s | 1,758.2 s | **15.3%** |

Both runs used the same build, prompt and seed on a 16 GB M4. Each requested four seconds of video. I ran each configuration once. The sparse run went first and was faster even in the two dense steps. I plan to reverse the order, check visual quality across more scenes and test 768p on M5.

[Experiment notes](https://qiqi723.github.io/Wenqi_Ye.github.io/#pika-6)

### Selected Splash pull requests

- [Qwen3.5-4B with DFlash2 · #559](https://github.com/incoai/splash/pull/559) — Implemented speculative decoding for the 4B model, including grouped-query attention kernels for its 16 query heads and 4 key/value heads.
- [MiniMax-H3 on M3 and M4 GPUs · #1146](https://github.com/incoai/splash/pull/1146) — Ported attention kernels to Apple9 and tuned tile sizes to avoid register spills. On an M4, the fused FC1 + SwiGLU operation went from 1,533.6 ms to 1,500.7 ms.
- [Video job cancellation · #810](https://github.com/incoai/splash/pull/810) — Added cancellation checks between transformer blocks and VAE clips so users can stop a job partway through a denoising step.

### Research

I benchmarked EAGLE-3 on vLLM to study when speculative decoding helps and when it slows inference down. I tested 12 draft tree configurations across batch sizes from 1 to 128 and profiled the underlying CUDA kernels.

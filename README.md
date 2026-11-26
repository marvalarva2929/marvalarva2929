### Joshua Vigel

cs @ ut austin. inference kernels at [longhorn silicon](https://longhornsilicon.com), a student-led team building an AI accelerator chip.

**longhorn silicon** · [reef](https://github.com/LonghornSilicon/reef), our first chip, extends the Coral NPU for AI inference

- **end-to-end LLM inference through 32 KB.** Wrote the firmware that runs GPT-Neo (TinyStories-28M, ~75 MB of int8 weights) on reef's RISC-V vector core, matrix engine and DMA. Weights and the KV cache stream from external memory through 32 KB of on-chip memory. Decode runs at **1.43 tok/s** at token 200 (1.30 at 1024-token context, 50 MHz) on the architecture team's performance model.
- **7× faster decode.** Measured every optimization on the performance model, one switch at a time: **0.19 → 1.43 tok/s**. Storing weights transposed, in the order the matrix engine reads them, gave **+400%**, and double-buffering loads behind compute gave **+43%**.
- **flash attention.** Block-flash attention with an online softmax streams the KV cache one block at a time, so attention fits in a few KB no matter the context length.
- **memory bandwidth requirements.** My roofline analysis of each kernel's compute per 2 KB chunk set the chip's targets: **100 MB/s** from flash for weights and **50 MB/s** from PSRAM for the KV cache.
- **no floating point.** Every kernel is integer-only (fixed-point requantization, Q15 LayerNorm, lookup-table exp and GeLU), so the chip can drop its floating-point unit. All of it fits in the 8 KB instruction memory, with a CI check that fails the build past the limit.
- **[reef-perf-explorer](https://marvalarva2929.github.io/reef-perf-explorer/).** An interactive roofline tool, built from measured performance-model runs, that lets the model efficiency team try architectures and the hardware teams see what changing bandwidth or clock does.
- **C++ inference engine.** Host GPT-Neo engine that loads Hugging Face checkpoints and runs prefill, cached decode and generation in fp32 or W8A8. The on-chip kernels match it bit for bit, checked by golden tests in CI.

writing about it: [running an LLM at 1.5 tokens/s on a chip with 32 KB of memory](https://marvalarva2929.github.io/longhorn-silicon/)

www.inclusivecompute.org

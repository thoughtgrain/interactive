# ADR 0002 · MLX, embedded in-process

**Status:** Accepted, 2026-09-23

## Context

"Everything stays local" means on-device inference. The candidates were a local server (Ollama), embedded llama.cpp, and embedded MLX.

## Options

1. **Ollama.** The easiest model management, and a mature API. But it's a separate install and a separate process, with a localhost port that other local software can also reach. It also sits outside the app's sandbox and outside the app's own egress ledger.
2. **llama.cpp embedded.** Portable GGUF models, with full control. It needs the most integration work (C API, build flags, Metal backend tuning), and its VLM support is uneven.
3. **MLX embedded (`mlx-swift`, `MLXLLM`, `MLXVLM`, `MLXEmbedders`).** Built for Apple Silicon unified memory, with first-class Swift bindings, an active `mlx-community` model ecosystem on Hugging Face, and LLM, VLM, and embedding support in one stack.

## Decision

Option 3. Inference runs in-process in the Swift app, behind the core's `InferenceProvider` interface.

## Consequences

- Apple Silicon only. Intel Macs aren't supported. That matches the hardware anyone doing local inference realistically has.
- Nothing to install besides the app, and no open port.
- The app has to manage model memory itself (load and unload per role). See [05 · Local AI](../05-local-ai.md).
- Since inference is behind a callback interface, a future `LlamaCppProvider` or `OllamaProvider` stays possible without touching the core.

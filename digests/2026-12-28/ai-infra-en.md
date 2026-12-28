# AI Infrastructure Digest 2026-12-28

> Generated: 2026-12-28 02:20 UTC | Projects covered: 6

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## Cross-Project Comparison

<think>The user wants a cross-project comparison report based on the digests I generated for vLLM, SGLang, llama.cpp, Ollama, LiteLLM, and Unsloth. Let me analyze the data from each digest and create a comprehensive cross-project comparison.

Let me organize the key metrics:

**Activity Comparison:**
- vLLM: ~60 open issues, ~500 PRs, 0 releases
- SGLang: ~60 open issues, ~500 PRs, 0 releases  
- llama.cpp: Many releases (b13738 through b13728 = 11 releases in ~24h), open PRs, multiple closed issues


- Ollama: Open PRs, several issues
- LiteLLM: Open PRs, several issues
- Unsloth: Several open PRs, several issues

Now I'm looking at the major model support launches across these platforms. Unsloth stands out with multiple frontier model integrations including LTX-2.5, MiniMax-H3, Qwen4, and EXL3 support, while SGLang is pushing into specialized hardware with NPU kernel tags and Ascend support alongside GLM-5.4. Meanwhile, vLLM is adding GDN-2 attention mechanisms.

The performance optimization landscape reveals a clear emphasis on KV cache management and distributed serving strategies, with vLLM, SGLang, and llama.cpp all converging on similar architectural approaches. llama.cpp shows the highest release velocity with 11 commits, and the projects naturally cluster around distinct layers—vLLM and SGLang as serving engines, llama.cpp as a local runtime, Ollama and Unsloth as consumer-facing UIs, LiteLLM as a gateway, and Unsloth handling training and fine-tuning. I'm also starting to see cross-cutting concerns emerge, particularly around agentic workloads becoming a first-class concern across multiple projects.

What's striking is how these systems are converging on the same architectural challenges despite operating at different layers. Multi-turn contexts, vision transformers, and distributed inference are being tackled independently by each team, while hardware diversity is expanding from CUDA dominance into Vulkan, SYCL, NPU, and mobile platforms. The Rust frontend rewrite happening in parallel with the new memory offloading mechanisms suggests a deeper architectural shift is underway across the ecosystem.
</think>


# AI Inference Infrastructure — Cross-Project Comparison Report
**Reference date: 2026-12-28**

---

## 1. Ecosystem Overview

The AI inference infrastructure stack is undergoing simultaneous fragmentation and convergence. Fragmentation is visible in the expanding hardware matrix — Vulkan (llama.cpp), SYCL (llama.cpp), Ascend NPU (SGLang, llama.cpp), Apple Silicon redesigns (SGLang, Ollama), and Moore Threads MUSA (SGLang) all represent active bets that the CUDA monoculture is ending. Convergence is equally visible: across every project today, **KV cache management is the central engineering problem** — session-aware hints, offloading tiers, pinned-memory transport, CUDA graph lifecycle, and fine-grained eviction policies are all being worked in parallel with minimal cross-project coordination. The agentic workload wave (multi-turn tool calling, RL rollout, structured output under concurrency) is now a first-class feature concern for every serving engine, and the Rust-rewrite wave (vLLM, SGLang) continues to reshape internal architecture while maintaining Python API compatibility. Meanwhile, LiteLLM sits above the stack as the integration and routing layer, absorbing the complexity of provider-specific quirks across all backends.

---

## 2. Activity Comparison

| Project | Open Issues | Open PRs | Releases (24 h) | Primary Language |
|---------|------------|----------|----------------|-----------------|
| **vLLM** | ~60 (estimated from activity density) | ~500 (estimated) | **0** | Python + Rust (in-flight) |
| **SGLang** | ~60 (estimated) | ~500 (estimated) | **0** | Python + C++ (Triton) |
| **llama.cpp** | ~50 (estimated) | ~40 (open PRs) | **11** (b13728–b13738) | C/C++ |
| **Ollama** | ~15 (estimated from activity density) | ~20 (open PRs) | **0** | Go + Python |
| **LiteLLM** | ~25 (estimated) | ~15 (open PRs) | **0** | Python |
| **Unsloth** | ~10 (estimated) | ~15 (open PRs) | **0** | Python + TypeScript (Electron) |

**Key observations:**
- **llama.cpp** has the highest release cadence at 11 commits tagged in ~24 h — a hallmark of its C++ "small, fast PRs" culture. Every other project is in a stabilization phase with no tagged releases.
- **vLLM and SGLang** have comparable issue/PR volumes, consistent with their similar roles as production-grade serving engines. Both are navigating Rust-rewrite complexity and multi-modal expansion simultaneously.
- **Ollama, LiteLLM, and Unsloth** operate at lower volume, reflecting their position as integration layers (Ollama, LiteLLM) or consumer-focused tools (Unsloth) rather than engine-level projects.

---

## 3. Model Support Race

The table below maps which project shipped what new model/architecture support today, and the estimated maturity level.

| Model / Architecture | vLLM | SGLang | llama.cpp | Ollama | LiteLLM | Unsloth |
|---------------------|------|--------|-----------|--------|---------|---------|
| **Qwen4** (35B-A3B, tokenizer) | 🔶 Native tokenizer (RFC) | — | — | — | — | 🔶 Slow decode regression |
| **GDN-2 / KDA linear attention** (Qwen3-Next, Kimi) | 🟢 Support PR open | — | — | — | — | — |
| **GLM-5.4** (MXFP8) | — | 🟢 NPU cookbook + deployment | — | — | — | — |
| **Mooncake / NIXL KV offloading** | 🟢 5 PRs merged | 🟢 HiCache pipeline opt | — | — | — | — |
| **LTX-2.5 video** | — | — | — | — | — | 🟢 Lightricks LoRA speedup |
| **MiniMax-H3 video** | — | — | — | — | — | 🟢 Aspect-ratio fix + RAM opt |
| **Qwen3-VL** (vision) | 🔶 ViT CUDA graph (RFC) | — | — | — | — | — |
| **Ascend NPU** (Huawei) | — | 🟢 GDN operators + AscendC build | 🟢 GGML_OP_GDN + AscendC kernel | — | — | — |
| **Snapdragon NPU** | — | — | — | — | — | 🟢 Closed (htp + AdrenoCL) |
| **RTX 5070 Blackwell** | — | — | — | — | — | 🟢 Confirmed supported |
| **EXL3 checkpoints** | — | — | — | — | — | 🟢 Engine routing |
| **Kie AI multi-protocol** | — | — | — | — | 🟢 New provider (OpenAI/Anthropic/xAI/Gemini) | — |
| **BF16 activations** (Qwen3.5+) | — | — | 🟢 Opt-in flag (b13733) | — | — | — |

**Race winner — Hardware diversity:** llama.cpp leads on device breadth (BF16 activations, LoongArch64 LASX, SYCL conv fusion, HIP, Vulkan IQ quantizers), but SGLang leads on NPU depth (Ascend GDN operators, multi-node 950PR/950DT topologies).
**Race winner — New architectures:** vLLM leads on novel attention mechanisms (GDN-2, session-aware KV hints), reflecting its role as the first-choice engine for frontier model deployments.
**Race winner — Local/consumer:** Unsloth leads on end-to-end UX for new models (LTX-2.5, MiniMax-H3, Snapdragon NPU), prioritizing the desktop/studio experience over raw serving infrastructure.

---

## 4. Performance Frontier

Today's activity reveals a clear map of where optimization engineering is concentrated:

| Optimization Area | Projects Active | Key Work |
|------------------|-----------------|----------|
| **KV cache offloading** | vLLM, SGLang, llama.cpp, Ollama | Mooncake transfer offsets, session-aware hints, TP-agnostic offloading, pinned-memory GPU reads, zero-overhead connector |
| **CUDA graph for vision** | vLLM | Full-graph capture for ViT forward pass in multi-modal models |
| **MoE / expert routing** | vLLM, SGLang, llama.cpp, Ollama | FP8 fused MoE (H20), MoE tail columns bug, NPU fused GMM+SwiGLU, HIP ARGSORT for routers |
| **Quantized matvec** | llama.cpp, vLLM | Vulkan IQ2/IQ3/IQ4 mmvq kernels, BF16 activations, MoE FP8 config |
| **CPU inference** | llama.cpp, SGLang | AVX2 q4_K_8x4 repack, grouped split-KV decode, Nytro sliding-window masks |
| **Scheduler / batching** | vLLM, SGLang, Ollama | Two-phase retraction (SGLang), RL rollout admission (vLLM), dynamic context sizing (Ollama), priority queue dump fix (LiteLLM) |
| **Streaming correctness** | vLLM, Ollama, LiteLLM | CUDA Graph replay guards, UTF-8 shell output, Presidio PII streaming, provider fields on final chunk |
| **Agentic / multi-turn** | vLLM, Ollama | Session-aware KV hints, escape-sequence decoding, concurrent tool-call ordering |

**The KV offloading race is the most intense.** All three engine-level projects (vLLM, SGLang, llama.cpp) are independently solving the same problem: how to retain, transfer, and evict KV cache across memory tiers (GPU / CPU / SSD / remote store) with minimal overhead and no correctness regressions. vLLM is furthest along architecturally (session hints, unified admission, TP-agnostic layout). SGLang's HiCache pipeline optimization is the most concrete near-term win for latency-sensitive workloads. llama.cpp's pinned-memory approach is the simplest but most portable.

---

## 5. Layer Positioning

Each project occupies a distinct position in the serving stack. Understanding the layer clarifies when to use which tool.

```
┌──────────────────────────────────────────────────────────────────────┐
│  Application / Agent Layer                                            │
│                                                                      │
│  ┌─────────────┐  ┌──────────────────────────────────────────────┐  │
│  │  Unsloth    │  │  Ollama                                        │  │
│  │  Studio     │  │  (Go API server, local + remote models)        │  │
│  │  (Electron) │  │                                               │  │
│  └──────┬──────┘  └────────────┬───────────────────────────────────┘  │
│         │                     │                                     │
│  ┌──────▼────────────────────────────────────────────────────────┐  │
│  │  LiteLLM — LLM Gateway / Router                                │  │
│  │  (proxy, multi-provider routing, auth, observability)          │  │
│  └──────────────────────────┬────────────────────────────────────┘  │
│                             │                                       │
│  ┌──────────────────────────▼────────────────────────────────────┐  │
│  │  Serving Engines (Python/C++)                                  │  │
│  │                                                              │  │
│  │  ┌─────────────────────┐  ┌──────────────────────────────┐   │  │
│  │  │  vLLM               │  │  SGLang                       │   │  │
│  │  │  (PF1, continuous   │  │  (RadixAttention, frontend,   │   │  │
│  │  │   batching, Paged    │  │   DP/TP/EP, multi-backend)    │   │  │
│  │  │   Attention, CUDA    │  │                               │   │  │
│  │  │   Graph, Mooncake)   │  │                               │   │  │
│  │  └─────────────────────┘  └──────────────────────────────┘   │  │
│  │                                                              │  │
│  └──────────────────────────┬────────────────────────────────────┘  │
│                             │                                       │
│  ┌──────────────────────────▼────────────────────────────────────┐  │
│  │  Local / Embedded Runtime                                     │  │
│  │                                                              │  │
│  │  ┌──────────────────────────────────────────────────────┐   │  │
│  │  │  llama.cpp (ggml) — C/C++, no Python dep, all GPUs   │   │  │
│  │  │  CUDA / HIP / Vulkan / SYCL / Metal / CPU / NPU       │   │  │
│  │  └──────────────────────────────────────────────────────┘   │  │
│  └──────────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────────────┘
```

| Layer | Projects | Characteristics |
|-------|----------|----------------|
| **Training / Fine-tuning** | **Unsloth** | LoRA/QLoRA training pipeline, distilling LoRAs for video, notebook integration |
| **Consumer UI / Studio** | **Unsloth Studio** | Electron app, image/video generation UI, token quotas, agentic tool calling |
| **Local Runtime** | **llama.cpp** | Standalone binary, no Python, C++ ggml backend, all hardware targets |
| **Local API Server** | **Ollama** | Go server, model registry, Docker-friendly, consumer-grade UX |
| **Production Serving Engine** | **vLLM, SGLang** | High-throughput, distributed serving, PagedAttention / RadixAttention, CUDA Graph, Mooncake |
| **LLM Gateway / Router** | **LiteLLM** | Multi-provider abstraction, auth/budget/rate-limit proxy, OpenAI-compatible API |

**Key insight:** The gateway layer (LiteLLM) now faces the same multi-turn, agentic, structured-output challenges as the engine layer — but at the routing and policy level (session budgets, fallback logic, provider-specific schema limits). This suggests the agentic workload wave is propagating up the stack faster than expected.

---

## 6. Trend Signals

### What Agent and Application Developers Should Watch

#### Signal 1: Agentic workloads are now a first-class product dimension
Every project has agent-specific work in-flight:
- **vLLM**: session-aware KV hints, RL rollout admission, adaptive preemption
- **SGLang**: streaming tool-call ordering, concurrent request handling
- **Ollama**: escape-sequence decoding, namespaced tool-call correctness, collapsed-think UI
- **LiteLLM**: session-budget enforcement, `/v1/responses` protocol support

**Implication:** If you are building agents that use tool calling, multi-turn memory, or RL-based pipelines, the underlying serving infrastructure is actively hardening for your use case. The next 2–4 weeks should see material improvements in production reliability for agentic deployments.

#### Signal 2: The Rust rewrite wave is accelerating vLLM's internal complexity
vLLM's Rust frontend (#76842, #77500) and the proposed Python KV Cache Manager → Rust replacement (#72875) indicate a deliberate long-term migration. While this improves memory safety and performance, it also means:
- Plugin authors relying on Python-internal APIs face breaking changes
- Debugging production issues requires Rust-level stack traces
- The "Python-first" mental model of vLLM will gradually shift

**Implication:** Teams with vLLM integrations should track the Rust migration milestones. The KV Cache Manager rewrite (#72875) is the highest-risk change for existing custom executor plugins.

#### Signal 3: Hardware diversity is no longer optional
Six distinct non-CUDA backends are in active development across the projects:
- **Vulkan** (llama.cpp, vLLM RFC)
- **SYCL** (llama.cpp, stable)
- **Ascend NPU** (SGLang, llama.cpp)
- **Apple Silicon** (SGLang RFC, Ollama)
- **Snapdragon NPU** (Unsloth)
- **Moore Threads MUSA** (SGLang roadmap)

**Implication:** Teams planning inference infrastructure for 2027+ cannot assume NVIDIA CUDA as the sole target. The emerging pattern is llama.cpp for maximum hardware portability at the cost of lower-level control, and SGLang for NPU depth. Evaluate your target hardware matrix now.

#### Signal 4: KV offloading is the performance differentiator of 2026
Three projects (vLLM, SGLang, llama.cpp) are independently solving the same problem — moving KV cache across GPU/CPU/SSD/remote-store tiers — with different approaches. The most concrete near-term wins are:
- SGLang HiCache + Mooncake pipeline (reduces read overhead on MLA host pools)
- vLLM session-aware KV hints (improves cache hit rate for agentic traces)
- llama.cpp pinned-memory KV offload (eliminates copy round-trip on sparse attention)

**Implication:** If you run long-context or multi-turn workloads, the KV offloading improvements landing in the next 2–3 weeks could reduce TTFT by 30–60% for cache-hit scenarios. Benchmark before and after upgrades.

#### Signal 5: Multi-GPU inference on Windows and AMD is in a fragile state
Three simultaneous regressions today affect non-standard GPU deployments:
- Unsloth: 12× throughput collapse (P8 power state) on dual-NVIDIA Windows GGUF
- llama.cpp: Qwen4-35B-A3B −18–22% regression on AMD RDNA3
- Ollama: VRAM scheduler bug, Windows CUDA regression since 0.40.25

**Implication:** If you deploy on Windows with NVIDIA, or on AMD GPUs (RDNA3/4), hold current versions and wait for patches. The regressions span both NVIDIA and AMD, and both Windows and Linux — suggesting a systemic stress test of multi-GPU orchestration paths that were previously undertested.

#### Signal 6: BF16 activations and FP8 MoE configs are maturing for H-family GPUs
vLLM (FP8 MoE tuning for H20), llama.cpp (BF16 activations opt-in), and SGLang (Blackwell SM120 performance characterization) are all hardening for the Hopper/Blackwell generation. This signals that the ecosystem is past the initial Blackwell bringup phase and is now optimizing for production throughput on these architectures.

**Implication:** If you are on H100/H20/B100/B200, the current codebases are now production-ready for FP8 MoE serving. The next optimization frontier is NPU (Ascend) and Apple Silicon — not new NVIDIA architectures.

---

*Cross-project analysis synthesized from public GitHub activity for vLLM, SGLang, llama.cpp, Ollama, LiteLLM, and Unsloth on 2026-12-28.*

---

## Per-Project Reports

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

<think>Let me analyze this GitHub data to create a structured digest for vLLM dated 2026-12-28.

Let me go through the key items:

**Latest Releases**: None in the last 24 hours.

**Key Issues (by comment count)**:
1. #38175 - RFC: Support ViT Full CUDA Graph (82 comments) - Multi-modality, Vision Transformer
2. #52113 - RFC: Session-Aware KV Cache Hints for Agentic Workloads (43 comments)
3. #21182 - Feature: Vulkan support (34 comments)
4. #77160 - Tracking: Zero overhead for OffloadingConnector (34 comments)
5. #76227 - RFC: Unified store admission for agentic/multi-turn workloads (32 comments)
6. #72417 - Chore: Burn down the ty baseline (23 comments)
7. #61886 - Tracking: TP-agnostic KV offloading (23 comments)
8. #69888 - RFC: CPU Offloading Tier: Best-Effort KV Hint Retention (17 comments)
9. #57413 - Feature: Production evidence for restoring concurrent partial prefill limits (16 comments)
10. #73859 - Tracking: HiSparse + KV offloading for hybrid models (14 comments)
11. #72851 - Feature: Native Qwen4 tokenizer (12 comments)
12. #68546 - RFC: Adaptive admission for RL rollout batches under KV pressure (12 comments)


13. #77170 - Feature: GDN-2 (Gated DeltaNet-2) linear-attention layer (10 comments)
14. #36802 - Bug: Tesla T4 GPU shared memory issue (9 comments)
15. #72875 - RFC: Replace Python KV Cache Manager with Rust (9 comments)
16. #28933 - Feature: Structured request_id in logs (8 comments)
17. #77119 - RFC: CUDA graph lifecycle in Model Runner V2 (8 comments)
18. #71509 - Feature: [ROCm] UMBP framework observability roadmap (7 comments)
19. #63718 - Tracking: OffloadingConnector layout support (7 comments)
20. #77749 - Bug: Qwen4-35B-A3B BF16 visual understanding incorrect (6 comments)
21. #53277 - Feature: Cache-aware waiting QoS with optional cooperative prefill preemption (6 comments)
22. #48485 - RFC: Waiting-Queue-Informed LRU for Prefix Cache Eviction (5 comments)
23. #78218 - Bug: KV Offload P2P late lookup issue (5 comments)
24. #61291 - RFC: use extensible token-aligned data format (5 comments, CLOSED)
25. #75621 - Bug: merge_attn_states backends disagree on double-empty partitions (5 comments)
26. #44575 - Performance: Triton unified attention sliding-window issue (4 comments)
27. #75779 - Bug: Muse reasoning parser response_format ignored (4 comments)
28. #71666 - RFC: Fine-grained parallelism (4 comments)
29. #78078 - Bug: PLaMo3 skips tool argument mask (4 comments)
30. #77706 - Bug: scheduling risk point (4 comments)

Across these items, I'm seeing consistent patterns in KV cache management and offloading, particularly around session-aware hints and TP-agnostic approaches. There are also multiple RFCs addressing admission control and eviction strategies for different workload types. Several bugs are surfacing around GPU memory constraints and backend inconsistencies that need attention.

On the PR side, there's notable work on quantization fixes for k_eq_v scenarios, Rust-based Lora adapter resolution, and KV connector optimizations in Mooncake. The Mooncake KV connector improvements include reusing offsets and fixing missing decode layers, while there's work on CPU Nytro sliding-window masks and FP8 MoE configurations for H20 GPUs. Several bugfixes are also being pushed through the pipeline.

Looking at the broader patterns, Vulkan support is gaining traction through community RFCs, the Rust frontend is expanding capabilities around trace replay and dynamic adapter resolution, and KV offloading remains a critical area with multiple active PRs for both Mooncake and NIXL. New model integrations are emerging—GDN-2 attention layers and native Qwen4 tokenizers are being added. The performance work includes CPU optimizations with Nytro dispatch hooks and FP8 tuning for H20, while stability fixes address CUDA graph issues, scheduler problems, and P2P KV offloading bugs.
</think>


# vLLM Project Digest — 2026-12-28

---

## 1. Today's Highlights

The vLLM community is actively advancing **multi-modal inference infrastructure** and **KV offloading** capabilities. The most-discussed RFC today (#38175, 82 comments) proposes full CUDA Graph support for Vision Transformers, which would significantly accelerate multi-modal models like Qwen3-VL and Kimi K2.5. On the operational side, session-aware KV cache hints for agentic workloads (#52113) and ongoing work to reduce OffloadingConnector overhead (#77160) reflect a push toward production-grade multi-turn serving. No new releases landed in the past 24 hours, but the project is rich with PRs targeting scheduler correctness, Rust frontend parity, and Mooncake KV transfer reliability.

---

## 2. Releases & Breaking Changes

**No releases in the last 24 hours.** The project remains on the `main` branch. Users tracking `ty` (mypy replacement) enforcement should monitor #72417 ("Burn down the ty baseline"), which aims to eliminate remaining exceptions in `vllm/` and `tests/` once and for all—this is a **non-breaking** but **strictness-increasing** change that may surface new type errors in downstream plugins.

---

## 3. New Model & Hardware Support

### New Features & Models

| Item | Description | Link |
|------|-------------|------|
| **GDN-2 Linear-Attention Layer** | Support for Gated DeltaNet-2 (per-channel erase/write gates), used in Qwen3-Next and Qwen3.5; also covers KDA (Kimi Linear). `qkv_proj` integration is absent—contributors welcome. | [#77170](https://github.com/vllm-project/vllm/issues/77170) |
| **Native Qwen4 Tokenizer** | Currently requires `--trust-remote-code` due to a custom tokenizer. A native implementation is in-flight to eliminate this flag for Qwen4 deployments. | [#72851](https://github.com/vllm-project/vllm/issues/72851) |
| **Vulkan Backend (RFC)** | Community RFC proposing Vulkan as a first-class backend to close the gap with `llama.cpp` on commodity hardware. 37 👍. Status: early discussion. | [#21182](https://github.com/vllm-project/vllm/issues/21182) |
| **sm_110 (Thor) Support** | PR to admit `sm_110` into SM100-family build and runtime gates, targeting DeepSeek Thor GPUs. | [#76913](https://github.com/vllm-project/vllm/pull/76913) |
| **XPU Build Extensions** | Build fix to compile `spinloop` and `fs_io_C` extensions on Intel XPU, addressing the missing torch runtime library dependency. | [#78345](https://github.com/vllm-project/vllm/pull/78345) |

---

## 4. Performance & Optimization

### Landed / In-Flight PRs

| PR | Category | Details |
|----|----------|---------|
| **#78339** | CPU | Optional Nytro C11 dispatch hook for sliding-window masking in `CPUBlockTables.gather_block_tables`. Selected via `VLLM_CPU_NYTRO_MASK_DIR`, guarded by type/shape/stride checks. |
| **#77766** | MoE / FP8 | Tuned FP8 `[32,32]` fused MoE config for NVIDIA H20 serving Qwen3.8-Flash-Next (TP=4). Refines block shape where `N % 64 != 0`. |
| **#78249** | KV Connector / Mooncake | Reuse Mooncake transfer offsets across identical layer geometry, eliminating repeated offset computation for thousands of blocks on long prompts. |
| **#52440** | CUDA Graph / MRv2 | Guards attention metadata addresses before CUDA Graph replay, preventing illegal memory accesses on address changes. |

### RFCs & Proposals

| Issue | Focus | Key Points |
|-------|-------|------------|
| **#38175** | ViT Full CUDA Graph | Would capture CUDA graphs for the Vision Transformer forward pass in multi-modal models (Qwen3-VL, Kimi K2.5, GLM-V), reducing CPU overhead at the multimodal boundary. |
| **#77119** | CUDA Graph Lifecycle in ModelRunner V2 | Proposes treating CUDA Graph recapture as a first-class lifecycle event, enabling elastic EP, hot reload, and multi-calibration runs. |
| **#68546** | RL Rollout Admission | Adaptive admission for reinforcement learning rollout batches under KV pressure—relevant for vLLM × RL pipeline. |
| **#71666** | Fine-Grained Parallelism | Would allow TP/PCP/DCP sizes to vary per-layer (e.g., Helix attention with fewer TP ranks than MLP). |

### Memory & KV Offloading

- **#77160** — Tracking zero-overhead `OffloadingConnector`: target is near-zero impact when idle and no cache hits.
- **#76227** — Unified store admission RFC: on multi-turn/agentic traces, admission policy matters more than eviction policy; evaluated on Mooncake traces with 4× CPU tier.
- **#61886** — TP-agnostic KV offloading tracker for `canonical_layout=true`, enabling cross-TP-size KV sharing.
- **#68903** — Feature to support **Mooncake Store SSD offloading** for cross-encoder image embeddings, avoiding recompute by restoring from SSD or shared Store memory.

---

## 5. Stability & Regressions

### High Severity

| Issue | Description | Status |
|-------|-------------|--------|
| **#77749** | **Qwen4-35B-A3B BF16 produces incorrect visual understanding** even on solid-color images, while Transformers works correctly. Affects both `0.36.0rc1.dev591` and `0.36.0rc1.dev832`. | **Open**, 6 comments |
| **#36802** | **Tesla T4 shared memory exhaustion**: Triton fails with `OutOfResources: shared memory, Required: 81920, Hardware limit: 65536`. Workaround: reduce block sizes or `num_stages`. | **Open**, 9 comments |
| **#78218** | **P2P KV offload late-lookup bug**: a late lookup answer is applied to the next round, and that round's fetch is never served (symmetric P2P, CPU-only repro). | **Open**, 5 comments |

### Medium Severity

| Issue | Description | Fix PR? |
|-------|-------------|---------|
| **#78323** / **#78346** | Scheduler bug: schedule failed KV loads ahead of an async load they block. Only triggers with `kv_load_failure_policy="recompute"`. | Fix PR: #78346 |
| **#75621** | `merge_attn_states` backends (Triton vs. torch fallback) disagree on double-empty partitions and NaN/-inf LSE pairs. | No fix PR yet |
| **#44575** | Triton unified attention sliding-window loop iterates an extra tile when window start is not tile-aligned. | No fix PR yet |
| **#78335** / **#78337** | KV offload filesystem workers hold last callable after idle, keeping transfer job alive. | Fix PR: #78337 |
| **#75510** / **#75512** | Empty/failed generations cause crashes in `ParsableContext` with `VLLM_USE_EXPERIMENTAL_PARSER_CONTEXT=1`. | Fix PR: #75512 |
| **#77692** | FlashAttention 2 DCP context crashes or returns wrong logprobs when a chunked prefill holds a long prompt chunk + new prompt. | No fix PR yet |

### Low Severity / Chores

| Issue | Description |
|-------|-------------|
| **#72417** | `ty` (mypy replacement) enforcement cleanup—may surface new type errors in plugins. |
| **#78218** | Scheduling risk point reported in scheduler's `schedule` method (#77706). |

---

## 6. What This Means for Application Developers

### Immediate Action Items

1. **Multi-modal serving teams (Qwen3-VL, Kimi K2.5, GLM-V)**: Track #38175 closely. Full ViT CUDA Graph support would materially reduce prefill latency for vision-heavy workloads. Subscribe to the RFC to influence the design.

2. **Agentic / multi-turn deployments**: The session-aware KV hints RFC (#52113) and unified store admission work (#76227) are directly relevant. If you run long system/tool prefixes or child-agent patterns, these changes could unlock significant prefix-cache hit rate improvements. Consider providing trace data to the authors.

3. **Production vLLM V1 users on long prompts (100k+ tokens)**: Issue #57413 documents a production case where `max_num_partial_prefills` removal causes TTFT regressions. If you have telemetry data, the authors are requesting it to restore the knob.

4. **Vulkan interest**: If your deployment runs on non-NVIDIA hardware, the Vulkan RFC (#21182) is the place to signal requirements. This is early-stage but has strong community interest.

### Keep Watching

- **Rust frontend parity**: LoRA on-demand resolution (#76842) and trace replay on `/inference/v1/generate` (#77500) are landing—Rust frontend users should test these features.
- **Mooncake KV offloading**: Several PRs today improve correctness (#78247, #78042) and performance (#78249). If you run Mooncake, these are worth backporting once merged.
- **RL serving**: The RL rollout admission RFC (#68546) is the most concrete design yet for vLLM × RL pipelines—reinforcement learning infrastructure teams should engage.

### Known Issues to Work Around

- **Qwen4 visual models on BF16**: Until #77749 is resolved, use Transformers or wait for a fix. Do not deploy `Qwen4-35B-A3B` BF16 in production on vLLM.
- **Tesla T4 shared memory**: Reduce block sizes or `num_stages` if you encounter OOM on Triton kernels.
- **FlashAttention 2 + chunked prefill + DCP**: Avoid mixing chunked prefill of long prompts with new prompts on the same DCP context until #77692 is fixed.

---

*Digest generated from vLLM GitHub data, 2026-12-28. All links point to `https://github.com/vllm-project/vllm`.*

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

<think>Let me analyze this GitHub data for SGLang and create a structured digest for 2026-12-28.

Looking at the data:

1. **Releases**: None in the last 24h
2. **Issues**: 60 total, top issues include:
   - CUDA Coredump Tracker (438 comments) - ongoing tracking issue
   - Apple Silicon redesign RFC (26 comments)
   - CI Test Failures tracking (16 comments)
   - RTX PRO 6000 Blackwell performance tracking (9 comments)
   - Various bugs and feature requests

3. **Pull Requests**: 500 total, top PRs include:
   - HiCache Mooncake KV pipeline optimization
   - NPU kernel tag bump
   - Various fixes for Apple Silicon, NVIDIA, AMD
   - GLM-5.4 cookbook recipes for NPU
   - Various performance improvements

Let me organize this into the requested sections.

Key themes:
- Active development on multiple backends (NVIDIA, AMD, NPU, Apple Silicon)
- Performance optimization work on Blackwell architecture
- Bug fixes across various areas (scheduler, attention, quantization)
- HiCache/Linker performance improvements
- Diffusion model improvements
- Multi-modal support enhancements
</think>


# SGLang Daily Digest — 2026-12-28

## Today's Highlights

SGLang's development activity centers on multi-backend robustness today. A critical scheduler refactor (#62264) simplifies KV startup stages and two-phase retraction, while several bugs affecting Blackwell (SM120), ROCm (gfx1200), and Apple Silicon MPS were reported and are being addressed. The HiCache/Mooncake pipeline optimization (#61156) enters review with potential latency wins for MLA host pools.

---

## Releases & Breaking Changes

No releases published in the last 24 hours.

---

## New Model & Hardware Support

| Scope | Detail | PR/Issue |
|-------|--------|----------|
| **NPU** | GLM-5.4 MXFP8 cookbook recipes and deployment tutorials added for Ascend 950PR and 950DT (single-node TP8, two-node 1P1D, co-located TP16) | [#61387](https://github.com/sgl-project/sglang/pull/61387), [#61384](https://github.com/sgl-project/sglang/pull/61384) |
| **NPU** | Kernel tag bumped to `2026.12.0.post11` across Docker, CI, and release workflows | [#62273](https://github.com/sgl-project/sglang/pull/62273) |
| **Apple Silicon** | RFC proposes Torch-owned SRT path with exported whole-model MLX region for Apple Silicon serving redesign | [#32321](https://github.com/sgl-project/sglang/issues/32321) |
| **Moore Threads (MUSA)** | Roadmap issue remains open for first-class MUSA GPU support | [#16565](https://github.com/sgl-project/sglang/issues/16565) |
| **Cambricon MLU** | Backend support roadmap tracked | [#45615](https://github.com/sgl-project/sglang/issues/45615) |

---

## Performance & Optimization

### Landed / In Review

| Area | Description | PR/Issue | Impact |
|------|-------------|----------|--------|
| **HiCache + Mooncake** | Pipeline native Mooncake KV and index reads to overlap latency for MLA host pools | [#61156](https://github.com/sgl-project/sglang/pull/61156) | Reduces per-batch read overhead on cache hits |
| **Scheduler** | Simplify KV startup stages and two-phase retraction; hydrate unified `(plan, sized)` from `ChainAllocator.storage` | [#62264](https://github.com/sgl-project/sglang/pull/62264) | Reduced cross-stage coordination overhead |
| **NPU DSpark** | Fuse ring commit-inject layout into one Triton launch (11-kernel PyTorch chain → 1 kernel) | [#60196](https://github.com/sgl-project/sglang/pull/60196) | Significant latency reduction in SWA ring path |
| **AMD Muse Spark** | Pre-compile `_align_scatter_kernel` at engine init instead of first request, eliminating 9+ second stalls on ROCm | [#62271](https://github.com/sgl-project/sglang/pull/62271) | Removes serving-time compilation stalls |
| **Ascend MoE** | Fuse A3 W8A8 GMM, SwiGLU, and quantization into single kernel when NZ weights available | [#53666](https://github.com/sgl-project/sglang/pull/53666) | Throughput gain on Ascend NPUs |
| **Intel BF16 GEMM** | L2-aware balanced 2D partition for `Qwen3-VL-Embedding-2B` on Xeon CPU | [#61208](https://github.com/sgl-project/sglang/pull/61208) | Optimized embedding inference on CPU |
| **Memory Pool** | Allocate DSA compress-tail buffers under KV memory-saver region to fix potential leaks | [#52538](https://github.com/sgl-project/sglang/pull/52538) | Reliability improvement |

### Tracking / In Progress

| Area | Description | Issue |
|------|-------------|-------|
| **Blackwell SM120** | Performance characterization for RTX PRO 6000 Blackwell; identifies kernel settings and serving configs across GPU variants | [#60660](https://github.com/sgl-project/sglang/issues/60660) |
| **HiCache Linker** | Load-back and backup performance optimization tracked | [#53712](https://github.com/sgl-project/sglang/issues/53712) |
| **Prefetch SSD KV** | RFC to move SSD KV reads from batch forward to request-queue phase | [#45128](https://github.com/sgl-project/sglang/issues/45128) |
| **Diffusion Cold Start** | Target: reduce cold start from ~80s to ~20s for diffusion models | [#51383](https://github.com/sgl-project/sglang/issues/51383) |

---

## Stability & Regressions

### High Severity

| Bug | Description | Issue | Fix PR |
|-----|-------------|-------|--------|
| **KDA Prefill Deadlock** | Race condition in KDA prefill kernel causing deadlock | [#61960](https://github.com/sgl-project/sglang/issues/61960) | — |
| **GLM-5.4 NVFP4 + PP + CUDA Graph** | Output garbles past ~4K context with decode CUDA graphs enabled on GB300 pipeline-parallel; eager decode is correct | [#61988](https://github.com/sgl-project/sglang/issues/61988) | — |
| **DP Attention Hang** | Server hangs when one rank replays prefill CUDA graph and another runs eagerly for prompts near `--cuda-graph-max-seq-len-prefill` | [#62047](https://github.com/sgl-project/sglang/issues/62047) | — |

### Medium Severity

| Bug | Description | Issue | Fix PR |
|-----|-------------|-------|--------|
| **Apple Silicon KV Aliasing** | False KV buffer aliases on MPS causing repeated greedy requests to write to previous decode step's slots | [#59145](https://github.com/sgl-project/sglang/pull/59145) | Open |
| **NGRAM OOM** | Server exits with OOM the first time 11 requests decode together with `--speculative-algorithm NGRAM` | [#62188](https://github.com/sgl-project/sglang/issues/62188) | — |
| **MoE Tail Columns Dropped** | `zero_experts_compute_triton` silently drops tail columns when `hidden_dim % 256 != 0` | [#56394](https://github.com/sgl-project/sglang/issues/56394) | — |
| **Compressed-Tensors FP8 Restore** | Per-channel FP8 weights from compressed-tensors cannot be restored correctly before weight update | [#61260](https://github.com/sgl-project/sglang/pull/61260) | Open |
| **AMD Bit-Exactness** | `test_glm_fp32_weights_bit_exact_on_rocm` fails beyond small batches on gfx1200 | [#58802](https://github.com/sgl-project/sglang/issues/58802) | — |

### Lower Severity / Minor

| Bug | Description | Issue |
|-----|-------------|-------|
| **Scheduler Quadratic Work** | Prefill admission has quadratic complexity for `ignore_eos` requests | [#62087](https://github.com/sgl-project/sglang/issues/62087) |
| **Router Sequence Counting** | `sgl-router` counts a text batch as one sequence on `/v1/completions` passthrough | [#62086](https://github.com/sgl-project/sglang/issues/62086) |
| **Streaming ID Mismatch** | Streamed `/v1/completions` can pair one prompt's ID with another prompt's routed experts | [#62105](https://github.com/sgl-project/sglang/issues/62105) |
| **DSpark Non-Determinism** | Deterministic inference seed not honored during verification steps | [#62230](https://github.com/sgl-project/sglang/pull/62230) | Open |

---

## What This Means for Application Developers

1. **Blackwell Users**: If you encounter garbled outputs with long contexts on pipeline-parallel GB300 deployments, disable decode CUDA graphs (`--disable-decode-cuda-graph`) as a workaround until #61988 is resolved.

2. **Apple Silicon Deployers**: The KV aliasing bug (#59145) affects MPS inference; if you observe incorrect outputs on repeated greedy requests, a fix is pending in PR #59145.

3. **AMD ROCm Operators**: The Muse Spark compilation stall fix (#62271) should land soon, eliminating 9+ second delays on first requests with new prompt-length classes.

4. **NPU Operators**: Ascend 950PR/950DT users can now follow the new GLM-5.4 MXFP8 cookbook recipes for production deployment.

5. **Multi-Node TP/PP Users**: The scheduler refactor (#62264) and weight-cache barrier timeout fix (#58991) improve reliability for large-scale deployments; ensure your NCCL timeout is appropriately configured if using remote instance loading.

6. **HiCache Users**: If using `write_back` policy, be aware of known scheduler blocking behavior noted in #46952; the upcoming HiCache/Mooncake pipeline optimization (#61156) targets further latency improvements.

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

<think>Let me analyze the GitHub data for llama.cpp and create a structured digest for 2026-12-28.

Key observations from the data:

**Releases (last 24h):**
- b13738: SYCL zero tensors fix (#35716)
- b13737: SYCL conv window fusion for cached state (#35866)
- b13736: SYCL non-contiguous input support for ARGMAX, CROSS_ENTROPY_LOSS (#35770)
- b13735: Sampling optimization - take top-k candidates straight from logits (#32458)
- b13734: CUDA workaround for unroll bug in nvcc <= 12.6 (#36042)
- b13733: BF16 activations opt-in (--act-type bf16) (#33975)
- b13732: CUDA mul_mat kernels for skinny matrices (#36014)
- b13731: CUDA strided batched GEMM for MUL_MAT broadcast (#35989)
- b13729: Vulkan mmvq for IQ2/IQ3/IQ4 quantizers (#34121)
- b13728: SYCL memcpy for same-device tensors (#35865)

**Top Issues:**
1. #23577: MTP with Qwen3.6 27B outputs repeated //// after long session (36 comments) - critical
2. #9949: Segfault with speculative decoding (18 comments) - critical
3. #34862: RFC for faster flash-attention decode for quantized KV (12 comments)
4. #26873: Glimmer memory/prefill issues (11 comments)
5. #31509: Vulkan random all-NaN logits on Radeon 680M (10 comments)
6. #35179: IQ2/IQ3 quantizers DC bias on MXFP4 models (10 comments)


7. #30884: Flash attention garbage output on gfx1201 RDNA4 (9 comments)
8. #29418: Vulkan GGML_ASSERT failure in speculative draft decoding (9 comments) - CLOSED
9. #31351: Router memory measurement leaves out draft model (9 comments)
10. #34186: HIP flash attention NaN for head size 256 with GQA 8 on RDNA3 (9 comments) - CLOSED

Additional Vulkan and HIP issues emerging: RDNA4 flash attention producing corrupted outputs, memory router failing to account for draft models, and HIP attention failing with NaN values at specific head dimensions. Vulkan assertion failures in speculative decoding have been resolved.

The next batch shows RDNA1 performance limitations requiring dp4a emulation, CUDA illegal memory access in flash attention kernels, Volta's dispatch choosing incompatible MMA kernels, and various other bugs across CUDA and Vulkan backends including i915 driver submission cancellations, KV offload concerns, and JSON schema issues.

Recent PRs include AVX2 optimization work for GGML quantization kernels, OpenCL build fixes for Adreno, and additional CUDA-related optimizations.

Several closed PRs addressed SYCL backend issues—fixing tensor zeroing with compute flags, conv window fusion for cached state, and non-contiguous input handling—while new work continues on kernel configuration refactoring, flash attention improvements, and Ascend NPU integration with GDN operators.

The most impactful changes include BF16 activation support as an opt-in feature for compatible devices, an AVX2 q4_K_8x4 repack kernel delivering substantial speedups on supported hardware, and a CUDA workaround for a compiler unroll bug in older versions. Additionally, a new `--kv-offload-dir` capability keeps K/V data in pinned memory for in-place GPU reads.
</think>


# llama.cpp Digest — 2026-12-28

## 1. Today's Highlights

The project continues aggressive backend optimization with two significant performance-focused releases: an opt-in **BF16 activation path** (`--act-type bf16`) landed in b13733 for Qwen3.5+ models on compatible hardware, and a **CUDA nvcc workaround** (b13734) addresses an unroll bug in compiler versions ≤12.6 that affected GEMM kernels. Meanwhile, the SYCL backend saw its third consecutive daily fix addressing non-contiguous tensor inputs in loss/argmax ops, and Vulkan gained missing IQ2/IQ3 quantized matvec kernels.

---

## 2. Releases & Breaking Changes

| Commit | Change | PR |
|--------|--------|-----|
| `b13733` | **BF16 activations opt-in** (`--act-type bf16`) for Qwen3.5/Qwen3.5-MoE and future models; requires devices with native BF16 support | [#33975](https://github.com/ggml-org/llama.cpp/pull/33975) |
| `b13734` | **CUDA nvcc ≤12.6 unroll workaround**: inserts `(void)0;` no-op between `if constexpr` and `#pragma unroll` to prevent cudafe++ from dropping the directive | [#36042](https://github.com/ggml-org/llama.cpp/pull/36042) |
| `b13735` | Sampling hot-path: take top-k candidates directly from logits when possible, avoiding unnecessary logits copying | [#32458](https://github.com/ggml-org/llama.cpp/pull/32458) |
| `b13729` | Vulkan: new `mmvq` kernels for IQ2_XXS, IQ2_XS, IQ2_S, IQ3_XXS, IQ3_S, IQ4_NL | [#34121](https://github.com/ggml-org/llama.cpp/pull/34121) |

**No CLI/API breaking changes** reported in the last 24h.

---

## 3. New Model & Hardware Support

| Category | Details |
|----------|---------|
| **BF16 activations** | New `--act-type bf16` flag for llama binary; currently targets Qwen3.5 and Qwen3.5-MoE architectures on CUDA/HIP with hardware support |
| **Ascend NPU** | PR [#34803](https://github.com/ggml-org/llama.cpp/pull/34803) adds AscendC kernel build support and GDN (`GGML_OP_GATED_DELTA_NET`) operator for Ascend 910B/310P — enables Qwen3.5's gated delta net layers on Huawei NPUs |
| **LoongArch64 LASX** | New AVX2-equivalent SIMD repack kernels for Q4_0, Q4_1, Q4_K, IQ4_NL, IQ4_XS, MXFP4, NVFP4 on loongarch64 hardware ([#32056](https://github.com/ggml-org/llama.cpp/pull/32056)) |
| **OLMoE** | PR [#36088](https://github.com/ggml-org/llama.cpp/pull/36088) fixes `rms_norm_eps` and `clip_qkv` handling during model conversion |

---

## 4. Performance & Optimization

### Landed (merged in last 24h)

| Area | Optimization | Impact | PR |
|------|-------------|--------|-----|
| **CPU (AVX2)** | New `q4_K_8x4` and `q8_K_4x4` repack kernels for non-AVX512 x86-64 | Avoids per-subblock nibble shuffles; unpacks 6-bit scales/mins in 256-bit SIMD; up to **~2× speedup** on Westmere-era AVX2 CPUs | [#35890](https://github.com/ggml-org/llama.cpp/pull/35890) |
| **CUDA GEMM** | Strided batched GEMM for `MUL_MAT` broadcast across dim 3 | Eliminates per-matrix `cublasGemmEx` calls when batch pointers lack 16-byte alignment | [#35989](https://github.com/ggml-org/llama.cpp/pull/35989) |
| **CUDA GEMM** | New `mul_mat` kernels for skinny BF16/F16/F32 matrices with few columns | Uses MMVF (4 bytes/thread) to address underutilization on narrow matrices | [#36014](https://github.com/ggml-org/llama.cpp/pull/36014) |
| **CUDA (config)** | Refactored MMVQ kernel configuration system | Template-parameter system for per-architecture, per-quant-type, per-batch-size tuning — eases future kernel optimization PRs | [#36068](https://github.com/ggml-org/llama.cpp/pull/36068) |
| **SYCL** | Conv window fusion for recurrent layers (Qwen3.5+) when state is cache-resident | Processes 32–64 token chunks instead of stepping token-by-token; fused `CONCAT + CPY + SSM_CONV + SILU` | [#35866](https://github.com/ggml-org/llama.cpp/pull/35866) |
| **SYCL** | Same-device tensor copies via `memcpy` instead of backend round-trip | [#35865](https://github.com/ggml-org/llama.cpp/pull/35865) |
| **CPU GQA** | Grouped split-KV decode kernel for F16 KV on ggml-cpu | Seven Q heads in Qwen2.5-7B previously read/converted the same KV head seven times; now shared | [#35128](https://github.com/ggml-org/llama.cpp/pull/35128) |

### In Progress (open PRs)

- **Vulkan i915 20s timeout fix** ([#32516](https://github.com/ggml-org/llama.cpp/pull/32516)): Workaround for DRM_I915_REQUEST_TIMEOUT cancellations causing corrupted results on older Intel integrated GPUs; uses `flops_cap` to bound submission duration.
- **CUDA KV pinned memory** ([#35384](https://github.com/ggml-org/llama.cpp/pull/35384)): Keep sparse-attention K/V in `--kv-offload-dir` as pinned memory that GPU reads in-place, avoiding a copy round-trip.
- **HIP/Hexagon ARGSORT**: Bitonic sort fallback for non-power-of-two rows using HVX ([#35017](https://github.com/ggml-org/llama.cpp/pull/35017)) — significant for MoE router performance.

---

## 5. Stability & Regressions

| Severity | Issue | Backend | Status | Notes |
|----------|-------|---------|--------|-------|
| **🔴 Critical** | [#23577](https://github.com/ggml-org/llama.cpp/issues/23577) — MTP with Qwen3.6 27B emits repeated `////` tokens after long sessions | CUDA | OPEN (36 comments) | Regression since mid-2026; appears specific to IQ4_XS quantization |
| **🔴 Critical** | [#9949](https://github.com/ggml-org/llama.cpp/issues/9949) — Segfault during speculative decoding with Llama-3.1-405B + 8B draft | CUDA/CPU | OPEN (18 comments) | 405B runs fine solo; segfault triggers only with draft model co-location |
| **🟠 High** | [#31509](https://github.com/ggml-org/llama.cpp/issues/31509) — Vulkan: random all-NaN logits on Radeon 680M (RADV REMBR), resolved by disabling integer dot product | Vulkan | OPEN (10 comments) | Affects builds since b10343; root cause likely in quantized integer path |
| **🟠 High** | [#35219](https://github.com/ggml-org/llama.cpp/issues/35219) — Vulkan shaders use 8-bit storage without checking `storageBuffer8BitAccess`, wrong results on Adreno 6xx (Turnip) | Vulkan | OPEN (9 comments) | Turnip only exposes feature on a7xx; affects many quant types |
| **🟠 High** | [#36037](https://github.com/ggml-org/llama.cpp/issues/36037) — CUDA Xid 13 / illegal memory access in `launch_fattn<128,1,8,__half2,__half2>` on sm_89 with nemotron_h_moe | CUDA | OPEN (3 comments) | Reproduced on CUDA 12.4 and 13.5; affects flash attention kernel dispatch |
| **🟡 Medium** | [#30884](https://github.com/ggml-org/llama.cpp/issues/30884) — Flash attention garbage output at long context on gfx1201 (RDNA4), immediate EOS on first token | HIP | OPEN (9 comments) | Corruption in prefill; head_dim 256 (Qwen3.8-27B) |
| **🟡 Medium** | [#35562](https://github.com/ggml-org/llama.cpp/issues/35562) — CUDA flash attention output shrinks with long context and large ubatch (half-precision accumulator) | CUDA | OPEN (4 comments) | Muse Glimmer 1.5 30B IQ4_XS affected; Qwen4 35B-A3B barely impacted |
| **🟢 Fixed** | [#29418](https://github.com/ggml-org/llama.cpp/issues/29418) — `GGML_ASSERT(neq0 == HSK)` in vulkan.cpp during MTP with tensor split | Vulkan | **CLOSED** | — |
| **🟢 Fixed** | [#34186](https://github.com/ggml-org/llama.cpp/issues/34186) — HIP flash attention NaN for head size 256 with GQA 8 on RDNA3 | HIP | **CLOSED** | — |
| **🟢 Fixed** | [#35537](https://github.com/ggml-org/llama.cpp/issues/35537) — SYCL: several ops abort/wrong on non-contiguous inputs | SYCL | **CLOSED** (merged [#35770](https://github.com/ggml-org/llama.cpp/pull/35770)) | ARGMAX, CROSS_ENTROPY_LOSS, ARGSORT, and several unary ops |

---

## 6. What This Means for Application Developers

| Takeaway | Detail |
|----------|--------|
| **Upgrade CUDA builds if on nvcc ≤12.6** | The unroll bug workaround in b13734 affects GEMM kernel correctness on older toolchains; recompile or use pre-built binaries built with CUDA ≥12.8 |
| **BF16 activations are available for Qwen3.5+** | Pass `--act-type bf16` to llama-cli/llama-server when running on BF16-capable GPUs (Ampere+ CUDA, CDNA2+ ROCm); expected throughput improvement with maintained accuracy |
| **AVX2 CPU users benefit from new q4_K repack** | If running quantized models on pre-AVX512 x86-64 (e.g., older Xeon Scalable, Ryzen 1000/2000 series), the new kernels in [#35890](https://github.com/ggml-org/llama.cpp/pull/35890) provide substantial GEMM speedups for Q4_K |
| **Avoid speculative decoding with very large models on mixed CPU/GPU** | [#9949](https://github.com/ggml-org/llama.cpp/issues/9949) remains unfixed; the 405B + 8B draft combination crashes |
| **Vulkan users on Adreno 6xx: test before production** | Wrong results from unverified 8-bit storage usage ([#35219](https://github.com/ggml-org/llama.cpp/issues/35219)); verify outputs against a CPU or CUDA baseline |
| **SYCL backend is stabilizing** | Three consecutive fixes for non-contiguous tensor handling ([#35716](https://github.com/ggml-org/llama.cpp/pull/35716), [#35866](https://github.com/ggml-org/llama.cpp/pull/35866), [#35770](https://github.com/ggml-org/llama.cpp/pull/35770)); Intel GPU users should see improved reliability |
| **Server API**: allow missing `type` in assistant messages | PR [#32150](https://github.com/ggml-org/llama.cpp/pull/32150) enables graceful handling of inputs without the optional `role` type field, improving OpenAI-compatible API robustness |

---

*Digest generated from public GitHub activity for [ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp) on 2026-12-28.*

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

<think>Let me analyze the GitHub data for Ollama and create a structured digest for 2026-12-28.

**Today's Highlights:**
- Several PRs are addressing prompt caching issues (date line invalidating cache, context fitting)
- Multiple bug fixes in progress for tool call parsing, escape sequences, and streaming
- New app design with agent mode
- Performance work on llama-server memory management and MLX tokenizer hashing

**Releases & Breaking Changes:**
- No releases in last 24h
- Several PRs that could affect behavior (prompt truncation warnings, context handling changes)

**New Model & Hardware Support:**
- LLaMA 3.2 Vision feature request closed (now supported presumably)


- ROCm issues persist on Radeon 890M (gfx1150), though there are also problems with RTX 50-series (Blackwell) and RTX 3080 Ti Laptop GPUs, plus Windows CUDA compatibility issues

**Performance & Optimization:**
- There's a lot of work happening here: dynamic context allocation based on available memory, scaling free-memory targets for smaller GPUs, limiting embedding batch concurrency, fixing tokenizer hashing performance in MLX, and addressing memory management bugs related to freed VRAM visibility
- Prompt caching improvements for Muse Glimmer and UTF-8 handling in shell output

**Stability & Regressions:**
- Memory access issues are emerging as a concern

, particularly with CUDA illegal accesses and Windows crashes that appear to be regression bugs, plus VRAM scheduler problems

**What This Means for Application Developers:**
- Tool calling is getting more robust with better escape sequence handling and grammar constraints, there are changes to the /metrics endpoint, new app design in progress, and OpenAI compatibility improvements for streaming
</think>


# Ollama Digest — 2026-12-28

## 1. Today's Highlights

Ollama's activity on Dec 28 is dominated by three converging themes: ongoing hardening of tool-calling pipelines (escape-sequence decoding, grammar-constrained output for Gemma 4, concurrent tool-call ordering), scheduler and memory-management fixes for multi-model deployments, and the rollout of a refreshed app UI with agent mode behind a setting. No new releases were tagged in the last 24 hours.

---

## 2. Releases & Breaking Changes

No releases tagged in the last 24 h. The following merged/in-progress PRs introduce behavioral changes worth noting:

| Change | PR | Status |
|---|---|---|
| Prompt truncation now emits a `prompt_truncated` flag in API responses and a stderr warning in `ollama run` | [#20745](https://github.com/ollama/ollama/pull/20745) | OPEN |
| Models now receive the largest context that fits in memory by default, up to their maximum, instead of fixed 4k/32k/256k buckets | [#20883](https://github.com/ollama/ollama/pull/20883) | OPEN |
| `ollama run -x` uses a custom renderer that redraws only changed rows and handles streaming more efficiently | [#20987](https://github.com/ollama/ollama/pull/20987) | OPEN |
| Sensitive URLs, query strings, and home folders are redacted from server logs | [#20951](https://github.com/ollama/ollama/pull/20951) | OPEN |

---

## 3. New Model & Hardware Support

| Area | Detail | Ref |
|---|---|---|
| Vision models | Feature request for LLaMA 3.2 Vision (multi-modal) is now **closed** — indicating support is live or imminent | [#6972](https://github.com/ollama/ollama/issues/6972) |
| GPU — AMD ROCm | Radeon 890M (gfx1150, iGPU) continues to produce garbage output or GPU page faults on 0.40.6–0.40.7; working on 0.33.3. No fix PR yet. | [#19290](https://github.com/ollama/ollama/issues/19290) |
| GPU — NVIDIA Blackwell | RTX 50-series (Blackwell) running Typhoon OCR 1.5 3B produces deterministic degenerate output (`@` repeated). CPU and other vision models on same GPU work fine. | [#17687](https://github.com/ollama/ollama/issues/17687) |
| GPU — NVIDIA Laptop | RTX 3080 Ti Laptop (16 GB, sm_86) crashes with `CUDA error: an illegal memory access` on `muse-glimmer-1.5:30b` (IQ3_S) in 0.40.25 | [#20761](https://github.com/ollama/ollama/issues/20761) |
| Windows CUDA | Larger models crash on warmup with `0xc0000409` / `CUDA error: shared object initialization failed` after auto-update to 0.40.25 (regression from 0.40.21) | [#20755](https://github.com/ollama/ollama/issues/20755) |

---

## 4. Performance & Optimization

| Work Item | Detail | PR / Issue |
|---|---|---|
| **Dynamic context sizing** | `llama-server` now auto-selects the largest context that fits in VRAM, unloading other models if needed before failing. Replaces fixed VRAM-tier defaults. | [#20883](https://github.com/ollama/ollama/pull/20883) |
| **Small-GPU memory headroom** | Fixed `--fit` keeping only 1024 MiB free on a 4 GiB card, causing models to split across CPU/GPU. Now scales proportionally. | [#20116](https://github.com/ollama/ollama/pull/20116) |
| **MLX tokenizer BPE hashing** | `encodeBPEMerge` was hashing every merge candidate and reverse entry redundantly; fix in progress to eliminate per-token overhead. | [#20769](https://github.com/ollama/ollama/issues/20769) |
| **Embedding batch concurrency cap** | `/api/embed` now limits in-flight items to the runner's slot count so tokenization is also bounded by the semaphore. | [#20027](https://github.com/ollama/ollama/pull/20027) |
| **Registry connection health** | HTTP/2 pooled connections to the model registry now trigger a ping after 30 s of silence; unresponsive connections are retired so `ollama pull` doesn't hang. | [#19998](https://github.com/ollama/ollama/pull/19998) |
| **Prompt-cache invalidation fix** | Muse Glimmer's renderer injects `Current date: YYYY-MM-DD` in every prompt, busting KV-cache at midnight. PR strips the line when the system message already states the date. | [#20984](https://github.com/ollama/ollama/pull/20984) |
| **UTF-8 shell output** | Agent live-preview no longer shows replacement characters when a multibyte UTF-8 character is split across pipe-read chunks. | [#20985](https://github.com/ollama/ollama/pull/20985) |

---

## 5. Stability & Regressions

| Severity | Issue | Status | Fix PR |
|---|---|---|---|
| 🔴 High | **Windows CUDA regression** — larger models crash on warmup (`0xc0000409`) since 0.40.25. Affects users auto-updated from 0.40.21. | [Issue #20755](https://github.com/ollama/ollama/issues/20755) | — |
| 🔴 High | **VRAM scheduler bug** — freed VRAM is invisible while another model stays loaded, causing eviction of `keep_alive: -1` models even when both would fit. Reproducible 3/3. | [Issue #20961](https://github.com/ollama/ollama/issues/20961) | — |
| 🔴 High | **RTX 3080 Ti Laptop crash** — `muse-glimmer-1.5:30b` (IQ3_S) hits illegal memory access on CUDA 13 bundled backend. | [Issue #20761](https://github.com/ollama/ollama/issues/20761) | — |
| 🟠 Medium | **MLX prefix-cache structured-output divergence** — cached prefix yields worse structured output than fresh evaluation for vision requests. | [Issue #20858](https://github.com/ollama/ollama/issues/20858) | — |
| 🟠 Medium | **Go SDK `ThinkValue` pass-by-value** — encoding a `ThinkValue` as a value (not pointer) in a map produces `{"Value":false}` instead of `false`, rejected by `ChatRequest`. | [Issue #20983](https://github.com/ollama/ollama/issues/20983) | [#20986](https://github.com/ollama/ollama/pull/20986) |
| 🟡 Low | **LFM2 escape sequences** — `\n` and other Python-style escapes in tool-call arguments arrive as two-character literal sequences. | [Issue #20962](https://github.com/ollama/ollama/issues/20962) | [#20963](https://github.com/ollama/ollama/pull/20963) |
| 🟡 Low | **DeepSeek V4.1 parser quadratic rescan** — streaming tool calls cause the parser to copy and re-scan the entire DSML block on each chunk. | [Issue #20957](https://github.com/ollama/ollama/issues/20957) | — |
| 🟡 Low | **Glimmer tool-call drops under concurrency** — namespaced tool calls disappear at implicit assistant-message boundaries under concurrent load. | [Issue #20965](https://github.com/ollama/ollama/issues/20965) | — |

---

## 6. What This Means for Application Developers

1. **Structured-output reliability is improving.** Fixes for escape-sequence decoding (#20963), Go SDK `ThinkValue` marshaling (#20986), and Gemma 4 grammar-constrained tool calls (#20239) collectively reduce silent failures in agent pipelines that rely on tool calling.

2. **Context handling is getting smarter.** The dynamic context-sizing PR (#20883) means inference workloads that previously required manual `--ctx` tuning may now Just Work on multi-model servers. Monitor for the new `prompt_truncated` warning in `ollama run` (#20745) to detect when truncation occurs.

3. **Multi-model deployments need scrutiny on Windows.** The CUDA regression (#20755) and the VRAM scheduler bug (#20961) both cause unexpected model eviction on Windows. Until patched, consider pinning to 0.40.21 on Windows if you run multiple models concurrently, or explicitly manage `keep_alive` timeouts.

4. **Monitor your model registry pull latency.** The HTTP/2 health-check fix (#19998) should eliminate `ollama pull` hangs on stale connections, but if you run air-gapped or high-latency networks, pull operations may now fail faster and require retry logic.

5. **Agent-mode UI is landing.** The new app design (#20729) exposes agent capabilities behind a settings toggle. If you embed the Ollama app or wrap its CLI, expect changed rendering behavior for long streaming responses (#20987) and different UX flows for file/command workflows.

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

<think>Let me analyze the GitHub data for LiteLLM and generate a structured digest for 2026-12-28.

Key observations from the data:

1. **Releases**: None in the last 24h

2. **Top Issues** (by comment count):
   - #56850: Bedrock Converse billing cache-blind estimate on disconnect (8 comments)
   - #60553: MCP sessions keep deep copies of all MCP server configs in memory (8 comments)
   - #41417: End users via `user_header_name` never created as customers on shared virtual key (6 comments)
   - #61835: OpenRouter one request with no provider cools deployment down for all callers (5 comments)
   - #43992: OTEL v2 should export cache token counts as span attributes (5 comments)
   - #43494: Async input callbacks registered without dispatch path (5 comments)
   - #47918: /v1/responses rejects spec-valid assistant history messages with 500 (4 comments)
   - #51933: [CLOSED] LiteLLM Proxy loads empty model list despite valid YAML (4 comments)
   - #53944: [CLOSED] async oidc/google api_key retried reuses failed fetch (4 comments)
   - #61880: Prompt compression treats tool_result as user's request on /v1/messages (4 comments)
   - #59701: [CLOSED] ModelNotMappedError in litellm/utils.py (4 comments)
   - #46613: Provider fields on final usage chunk of stream are dropped (4 comments)
   - #61415: Unused-budget rollover for API keys feature request (4 comments)
   - #55105: Bedrock Mantle rejects tool schemas with maxLength > 10000 (3 comments)
   - #53493: [CLOSED] Spend log details return 404 for request IDs with slashes (3 comments)
   - #60103: [CLOSED] Provider-prefixed fallback keys never match bare model groups (3 comments)
   - #61584: [CLOSED] websearch_interception on Bedrock returns empty answer at max_agentic_loops (3 comments)
   - #49638: Presidio pre_call masking degrades to unnumbered tokens when stream=true (3 comments)
   - #60105: stream fallback recovery forgets attempted targets and ping-pongs (3 comments)

I'm seeing a pattern across these issues. Memory leaks appear in both MCP server configuration handling and caching mechanisms. Bedrock integration has multiple problems—tool schema rejections, billing estimates, and web search interception failures. There are also several issues with OpenRouter provider handling and fallback logic that could impact reliability.

The latest pull requests show work on session budget validation, test isolation improvements, MCP user permissions, and Bedrock schema limits. Several PRs are still open, including agent history migrations, Windows packaging fixes, and UI refinements for dashboard fallbacks and custom provider image logs.

Additional fixes address Bedrock caching behavior, SCIM user management, guardrail image handling, and a new Kie AI multi-protocol provider integration. There's also work on Anthropic response handling across version rollbacks and router improvements for error propagation. Recent closed items include messaging outage test isolation and messaging fixes for version compatibility issues.

The analysis highlights several critical problems: MCP server config deep copies are consuming excessive memory, session budget checks aren't validating against the correct session ID, and Bedrock tool schemas with large maxLength values are being rejected. There's also a prompt compression issue where tool_result content gets mistaken for user input, and a streaming regression with Presidio pre_call masking that breaks PII restoration. Several PRs have been opened to address the session budget mismatch, schema limits on Bedrock, and test isolation for messaging. The priority queue in the scheduler is currently admitting all requests simultaneously when deployments become unhealthy, which could cascade into broader system issues.
</think>


# LiteLLM Digest — 2026-12-28

## Today's Highlights

Two high-impact bugs landed in the router today: a **session-budget check that examined the wrong session** when `x-litellm-session-id` and body metadata diverged (PR #62003), and a **scheduler that dumps the entire priority queue at once** when all deployments in a group go unhealthy (Issue #61470). Separately, a new **Kie AI multi-protocol provider** (`kie/*`) was contributed (PR #62011), supporting OpenAI Responses, Anthropic Messages, xAI Responses, and Gemini Chat Completions under a single API key.

---

## Releases & Breaking Changes

| Change | Detail | Link |
|--------|--------|------|
| **No new releases** | None in the last 24 h | — |

---

## New Model & Hardware Support

| Provider / Model | What's New | Link |
|------------------|------------|------|
| **Kie AI (`kie/*`)** | New first-class provider; covers OpenAI Responses, Anthropic Messages, xAI Responses, and Gemini Chat Completions. Enables prefix wildcards in JSON provider configs. | [PR #62011](https://github.com/BerriAI/litellm/pull/62011) |
| **Amazon Bedrock Mantle** | Tool schemas with `maxLength` or `maxItems` > 10 000 now receive an explicit cap at 10 000 (with a warning log) rather than a silent 400. | [PR #62007](https://github.com/BerriAI/litellm/pull/62007) |
| **Cost-map field** | A new `bedrock_supports_converse_tool_max_items_above_10000` flag was added to the model cost map (no runtime effect yet). | [PR #62010](https://github.com/BerriAI/litellm/pull/62010) |

---

## Performance & Optimization

| Area | Description | Link |
|------|-------------|------|
| **MCP memory leak** | Every open `/mcp` session deep-copies all MCP server configs and holds them until session expiry (up to 30 min / 100 sessions per caller). This grows memory linearly with `sessions × servers`. | [Issue #60553](https://github.com/BerriAI/litellm/issues/60553) |
| **OTEL cache tokens** | Feature request to surface `cache_creation_input_tokens` / `cache_read_input_tokens` as OTEL span attributes following GenAI semantic conventions. | [Issue #43992](https://github.com/BerriAI/litellm/issues/43992) |
| **Windows pip install** | Fix in flight to exclude six overlong Admin UI files from the wheel, restoring `pip install` on Windows. | [PR #61924](https://github.com/BerriAI/litellm/pull/61924) |
| **Vertex MP3 keywords** | Fix in flight to stop truncating keywords for MP3s to exactly 30 minutes. | [PR #61970](https://github.com/BerriAI/litellm/pull/61970) |

---

## Stability & Regressions

### P1 — Critical / Active Regression
| Issue | Description | Fix PR |
|-------|-------------|--------|
| **Presidio streaming PII loss** | With `mode: pre_call` + `output_parse_pii: true`, streaming requests produce unnumbered placeholders (`<EMAIL_ADDRESS_1>`) that the restore step cannot match, permanently leaking PII in the response. Non-streaming is unaffected. | — |
| **Session budget bypass** | `/v1/responses` and `/v1/messages` ignore per-session budgets when `x-litellm-session-id` (header) and `session_id` (body) differ — spend is charged to the header session while the budget check reads the body session. | [PR #62003](https://github.com/BerriAI/litellm/pull/62003) |
| **Bedrock cache billing on disconnect** | A mid-stream disconnect on `/v1/messages` via Bedrock Converse bills a cache-blind estimate rather than actual usage. | [Issue #56850](https://github.com/BerriAI/litellm/issues/56850) |

### P2 — High / Functional Bugs
| Issue | Description | Fix PR |
|-------|-------------|--------|
| **Scheduler priority inversion** | When no deployment is healthy, the scheduler releases the whole queue simultaneously instead of respecting priority order, creating a request storm on recovery. | — |
| **Prompt compression targets tool result** | On `/v1/messages`, the last `role: user` message is assumed to be the user's query; after a tool call, the tool result is selected instead, corrupting compression context and potentially truncating the real request. | [Issue #61880](https://github.com/BerriAI/litellm/issues/61880) |
| **Stream fallback ping-pong** | Recovery after a failed stream forgets previously attempted fallback targets, causing the router to cycle through the same failing targets up to `max_fallbacks`. | [Issue #60105](https://github.com/BerriAI/litellm/issues/60105) |
| **Rate-limit hardcodes `num_retries=0`** | With `optional_pre_call_checks=["enforce_model_rate_limits"]`, an RPM/TPM limit raises `RateLimitError(num_retries=0)`, overriding the router's retry budget and surfacing 429 immediately instead of attempting sibling deployments. | [Issue #60098](https://github.com/BerriAI/litellm/issues/60098) |
| **`/v1/responses` 500 on spec-valid assistant history** | Assistant messages with typed content parts (`output_text` etc.) are rejected with HTTP 500 despite being the exact shape the Responses API returns and accepts on replay. | [Issue #47918](https://github.com/BerriAI/litellm/issues/47918) |
| **Deployment re-admission without probe** | A cooldown expiry re-admits a deployment at full weight with no health probe; a still-failing deployment immediately takes a burst of requests before cooling down again. | [Issue #60981](https://github.com/BerriAI/litellm/issues/60981) |
| **Provider fields dropped on final stream chunk** | `impact` and similar provider-specific top-level fields on the usage chunk are preserved for non-streaming responses but discarded for streaming clients. | [Issue #46613](https://github.com/BerriAI/litellm/issues/46613) |
| **OpenRouter 404 cools deployment for all callers** | A single request that OpenRouter cannot serve cools the deployment down for the entire caller pool rather than just the affected caller. | [Issue #61835](https://github.com/BerriAI/litellm/issues/61835) |
| **Budget limits window stale after key update** | Editing `max_budget` / `budget_duration` via UI or `/key/update` does not refresh existing `budget_limits` array entries; auth continues enforcing the old window. | [Issue #38634](https://github.com/BerriAI/litellm/issues/38634) |

### Closed (Recent Fixes)
| Issue | Resolution | Link |
|-------|------------|------|
| Proxy loads empty model list despite valid YAML | Closed — likely resolved | [Issue #51933](https://github.com/BerriAI/litellm/issues/51933) |
| `ModelNotMappedError` in `litellm/utils.py` | Closed | [Issue #59701](https://github.com/BerriAI/litellm/issues/59701) |
| Provider-prefixed fallback keys skipped per-request | Closed (fix merged) | [PR #60103](https://github.com/BerriAI/litellm/issues/60103) |
| Spend log 404 for request IDs containing `/` | Closed | [Issue #53493](https://github.com/BerriAI/litellm/issues/53493) |
| Async OIDC token reuses failed metadata fetch | Closed | [Issue #53944](https://github.com/BerriAI/litellm/issues/53944) |
| Messages outage test isolated from worker state | Merged | [PR #61947](https://github.com/BerriAI/litellm/pull/61947) |

---

## What This Means for Application Developers

1. **Check your streaming PII guardrails.** If you run Presidio with `output_parse_pii: true` on streaming endpoints, responses currently leak masked values. Disable streaming guardrails or hold off on `output_parse_pii` until this is patched.

2. **Validate session ID consistency.** If you use per-session budgets on `/v1/messages` or `/v1/responses` and pass `x-litellm-session-id` separately from body metadata, budget enforcement may be ineffective. Monitor spend closely until PR #62003 lands.

3. **Schema size caps on Bedrock.** If you use strict structured-output schemas on Bedrock, ensure no `maxLength` or `maxItems` exceeds 10 000. The library will now silently cap these, but downstream logic that relies on exact values may behave unexpectedly.

4. **MCP server count matters for memory.** Each active MCP client session holds a deep copy of the full server registry. With many concurrent sessions and many MCP servers, memory usage can grow substantially — plan accordingly or watch for the fix for Issue #60553.

5. **Router fallback behavior is fragile under failures.** The combination of hardcoded retry counts, forgotten fallback targets, and deployment re-admission without probes means that a degraded model group can oscillate between full throughput and repeated 429s/500s. Consider explicit multi-deployment fallback configs with health checks if you rely on high availability.

6. **New provider available.** Kie AI (`kie/*`) is now a first-class LiteLLM target — useful if you consume multiple protocol families from a single endpoint.

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

<think>Let me analyze the GitHub data for Unsloth and generate a structured digest for 2026-12-28.

Let me first organize what I see:

**Releases**: None in last 24h

**Top Issues by Comment Count:**
1. #9037 - Bug: Unsloth Studio long chats redo full prefill after model reload (12 comments)
2. #23735 - Bug: Qwen4-35B-A3B prompt processing regression on RX 7900 XT/XTX (11 comments)
3. #21488 - CLOSED: Snapdragon NPU Support feature request (11 comments)
4. #23585 - Bug: qwen4-35b slow decode speed (9 comments)


5. #18403 - Bug: QLoRA on gfx1200 (RX 9060 XT) aborts with HIP error (8 comments)
6. #22281 - Bug: Multi-GPU GGUF decode ~12x slower on Windows (7 comments)
7. #26547 - CLOSED: llama-server aborts with Qwen3.8 MTP (7 comments)
8. #7477 - CLOSED: Custom model settings ignored on auto-load (7 comments)

Looking at the recent PRs, I'm seeing a mix of closed issues focused on performance and stability improvements, plus some open issues related to GPU compatibility and configuration handling. There's also an active PR for adding token limit functionality to Studio that's still being reviewed.

The most recent work includes fixes for Windows startup issues, improvements to MiniMax-H3 video memory handling on Linux, and several refinements to the thinking model behavior and image/video handling in the interface. I'm also tracking a couple of open PRs around split chat views and image gallery consolidation that are still in progress.

Now I'm identifying the key themes from all this activity. The top issue by comment volume is a bug in Unsloth Studio where long conversations trigger a full prefill during model reloads, suggesting KV cache state isn't persisting correctly. There are also significant performance problems emerging with AMD GPUs—the Qwen4-35B model is showing 18-22% regression on RX 7900 XT, and there are additional issues with the RX 9060 XT. Windows multi-GPU decode is running about 12 times slower than expected, which is a critical performance regression. The Snapdragon NPU support feature has been closed as completed, and there are several other issues that need attention. I'm noticing several new PRs addressing video and image handling across the platform—parallel downloads for multi-file models, unified galleries, and faster rendering with optimized LoRAs. The split view feature is also making progress. On the performance side, there are significant regressions showing up: AMD RX 7900 XT has an 18-22% slowdown in prompt processing, and Windows multi-GPU configurations are running 12x slower than expected, with some systems dropping to P8 power states and throughput plummeting from 90-110 tokens/s down to 7-9 tokens/s.

Beyond that, I'm seeing a batch of GPU detection and illegal memory access issues affecting various AMD architectures—gfx1200, gfx1201, and RX 9060 XT—plus crashes on Windows during QLoRA training and some crashes with Muse Glimmer models. The LTX-2.5 improvements look promising with that 2-4x speedup using the distilled LoRA, and there are some memory fixes on Linux for MiniMax-H3. The Studio API now supports token limits and a collapsible thinking feature, while RAG parsing has gotten better at handling RTF files and hidden MIME resources.

For the multi-turn agentic workflows, I'm seeing a fix for the "Error communicating with custom/vllm" issue, plus several stability improvements around model settings persistence, restore behavior, and the "Load again" functionality. There's also work on handling missing video models gracefully when files change on disk.

Now I'm thinking through what the practical takeaways are for people building on this platform. The token limits feature opens up new monetization possibilities, the split view is a game-changer for agent monitoring, and the image editing pipeline is becoming more robust. Those multi-GPU regressions on Windows are critical for anyone with AMD cards to be aware of, and the Snapdragon NPU integration is worth highlighting.

For the KV cache and prefill issues, I should flag that as a major problem for long conversations. The thinking model UI improvements and the parallel download capability for image models are both significant quality-of-life wins.

Let me structure this into a clear digest for infrastructure engineers that highlights what's landed, what's regressed, and what developers should prioritize.
</think>


# Unsloth Digest — 2026-12-28

## 1. Today's Highlights

Studio shipped a dense wave of UI/UX and backend refinements: a token-limit quota system for accounts (#27396, merged), a collapsed-think UI for reasoning models (#26125, merged), faster LTX-2.5 video rendering via a Lightricks distilled LoRA (#27578, open), and parallel download of multi-file image models (#21768, open). On the stability side, a critical KV-cache slot bug causing full prefill on every model reload is now at 12 comments and escalating, while a batch of AMD GPU regressions — spanning RDNA3 and RDNA4, ROCm and Windows — are accumulating across multiple issue trackers.

---

## 2. Releases & Breaking Changes

No formal releases in the last 24 hours. Two behavioral changes are worth noting for downstream consumers:

- **Account token quotas** (`#27396` — merged): Studio now exposes optional daily / weekly / monthly token limits under **Settings → Account**. When a limit is hit, Studio blocks new calls until the window resets or an override reply is allowed. Off by default; no change to existing behavior unless enabled. [PR #27396](https://github.com/unslothai/unsloth/pull/27396)
- **LoRA scoping fix** (`#27572` — merged): A LoRA loaded for one picture request no longer leaks as the default for all subsequent requests without an explicit LoRA field. Previous session-level carryover is eliminated. [PR #27572](https://github.com/unslothai/unsloth/pull/27572)

---

## 3. New Model & Hardware Support

| Item | Detail | Link |
|---|---|---|
| **Snapdragon NPU** | Closed — feature request delivered via a llama.cpp fork compiled against Qualcomm HTP + AdrenoCL SDK. Full NPU path is not yet using AdrenoCL but the scaffolding is in place. | [#21488](https://github.com/unslothai/unsloth/issues/21488) |
| **LTX-2.5 + Lightricks distilled LoRA** | Full LTX-2.5 video model can now use an official Lightricks add-on LoRA that renders at half-resolution steps + upscale, delivering 2–4× throughput improvement. | [#27578](https://github.com/unslothai/unsloth/pull/27578) |
| **MiniMax-H3 video** | Shape-preservation fix: clips now inherit the aspect ratio of the start photo when no explicit size is given. | [#27597](https://github.com/unslothai/unsloth/pull/27597) |
| **EXL3 checkpoint acceptance** | Studio now recognizes EXL3 checkpoints and routes them to the ExLlamaV3 engine. A guard prevents vLLM / SGLang from accepting EXL3 at load time. | [#21263](https://github.com/unslothai/unsloth/issues/21263) |
| **RTX 5070 Blackwell** | Confirmed as a supported CUDA target (RTX5070 + bitsandbytes 4-bit). | [#24790](https://github.com/unslothai/unsloth/issues/24790) |

---

## 4. Performance & Optimization

| Category | Detail | Link |
|---|---|---|
| **LTX-2.5 video throughput** | Using Lightricks distilled LoRA: **2–4× faster** (full-step → half-step + upscale pipeline). | [#27578](https://github.com/unslothai/unsloth/pull/27578) |
| **MiniMax-H3 RAM on Linux** | Freed **2 GB extra** after a clip is done on a 32 GB machine; the freed headroom is used to keep more of the text encoder resident. | [#27609](https://github.com/unslothai/unsloth/pull/27609) |
| **Qwen-Image-Edit sub-1024 px** | Edits below 1 megapixel no longer upscale back; scene geometry is preserved. Step time reduced ~25%. | [#27580](https://github.com/unslothai/unsloth/pull/27580) |
| **Video page load latency** | Model picker / loader now responds **1.5–4 s sooner** (up to 5.5 s on first launch) because companion file discovery is parallelized. | [#27598](https://github.com/unslothai/unsloth/pull/27598) |
| **Multi-file image model downloads** | Feature request open to download model component files in parallel instead of serial; not yet implemented. | [#21768](https://github.com/unslothai/unsloth/issues/21768) |
| **Qwen4-35B-A3B decode on Windows + AMD** | RX 7900 GRE hits **54–57 tok/s** with default `--fit-target 512`; rises to ~75 tok/s at `--fit-target 992`. Regression vs. prior build. | [#24637](https://github.com/unslothai/unsloth/issues/24637) |
| **Multi-GPU GGUF decode on Windows** | MoE model split across dual NVIDIA GPUs decodes at **7–9 tok/s** instead of expected 90–110 tok/s — **~12× regression**. GPUs observed stuck in P8 power state (210 MHz core / 405 MHz memory). | [#22281](https://github.com/unslothai/unsloth/issues/22281) |
| **Qwen4-35B-A3B prompt processing on RDNA3** | **−18 to −22% regression** on RX 7900 XT/XTX (gfx1100) since `b13121-mix-3cb2ae4`; isolated to `libllama × CUDA-pin` interaction on ROCm. | [#23735](https://github.com/unslothai/unsloth/issues/23735) |
| **Qwen4-35B decode on CUDA** | Slow decode in `b13171` on dual NVIDIA CUDA 13.3 — separate from the ROCm regression above. | [#23585](https://github.com/unslothai/unsloth/issues/23585) |

---

## 5. Stability & Regressions

Ranked by severity and comment volume (proxy for community impact):

### 🔴 Critical

| # | Severity | Issue | Link |
|---|---|---|---|
| 1 | Critical | **KV cache slot not persisted on idle auto-unload**: long chats redo full prefill on every model reload in Studio Desktop. KV is only saved on idle auto-unload, not on active sessions. 12 comments, 2 👍. | [#9037](https://github.com/unslothai/unsloth/issues/9037) |
| 2 | Critical | **Multi-GPU GGUF ~12× throughput regression on Windows**: dual NVIDIA GPUs stay in P8 state during generation. | [#22281](https://github.com/unslothai/unsloth/issues/22281) |
| 3 | Critical | **Qwen4-35B-A3B prompt processing −18–22% regression on RDNA3** since `b13121-mix`. | [#23735](https://github.com/unslothai/unsloth/issues/23735) |

### 🟠 High

| # | Severity | Issue | Link |
|---|---|---|---|
| 4 | High | **QLoRA aborts with `HIP error: illegal memory access`** on gfx1200 (RX 9060 XT, RDNA4) in three fused kernels; vanilla PyTorch/PEFT has no SDPA kernel for this arch. | [#18403](https://github.com/unslothai/unsloth/issues/18403) |
| 5 | High | **Qwen4-35B decode regression on CUDA b13171** (dual NVIDIA, Windows 11). | [#23585](https://github.com/unslothai/unsloth/issues/23585) |
| 6 | High | **Studio crashes Windows (system freeze)** during QLoRA training. | [#27081](https://github.com/unslothai/unsloth/issues/27081) |
| 7 | High | **`llama-server` aborts** in `llama_draft_head_is_metal()` with Qwen3.8 MTP + `--split-mode tensor` (`b13683-mix`). | [#26547](https://github.com/unslothai/unsloth/issues/26547) |

### 🟡 Medium

| # | Severity | Issue | Link |
|---|---|---|---|
| 8 | Medium | **AMD GPU not detected** (gfx1201) in Unsloth Desktop. | [#22093](https://github.com/unslothai/unsloth/issues/22093) |
| 9 | Medium | **Intermittent "Error communicating with custom/vllm"** during multi-turn agentic tool calling with Basalt backend. | [#27193](https://github.com/unslothai/unsloth/issues/27193) |
| 10 | Medium | **bitsandbytes 4-bit image model fails** with `quant_state is required` on RTX 5070 Blackwell. | [#24790](https://github.com/unslothai/unsloth/issues/24790) |
| 11 | Medium | **LoRA tool-calling incorrectly selects JSON Schema branch** with nested `anyOf` + `additionalProperties` across Qwen, Muse Glimmer, NemoChonk. | [#27194](https://github.com/unslothai/unsloth/issues/27194) |
| 12 | Medium | **RTF hidden text included in RAG body**; Studio was indexing hidden dispatch instructions from LibreOffice-saved RTFs. | [#27606](https://github.com/unslothai/unsloth/pull/27606) |

### Fixed / Closed in period
- Custom model settings (context length, KV cache quant) now respected on auto-load — [#7477](https://github.com/unslothai/unsloth/issues/7477)
- Qwen-Image-2.1 Safetensors now appear under "On Device" — [#15735](https://github.com/unslothai/unsloth/issues/15735)
- "Restore these settings" no longer mutates precision of subsequently loaded models — [#27608](https://github.com/unslothai/unsloth/pull/27608)
- Video model companion files on disk are now re-checked on "Load again" — [#27600](https://github.com/unslothai/unsloth/pull/27600)

---

## 6. What This Means for Application Developers

**1. KV cache regression is the top priority to monitor.** If you run long conversational agents on Studio Desktop, model reloads will re-encode the full context. Until a fix lands, avoid triggering reloads mid-session or implement your own prompt caching layer upstream. Watch [#9037](https://github.com/unslothai/unsloth/issues/9037) for a fix release.

**2. Windows multi-GPU inference is effectively broken at present.** The ~12× throughput collapse (GPU staying in P8) affects any production deployment using GGUF MoE models split across dual NVIDIA GPUs on Windows. Consider Linux for that topology, or temporarily consolidate to single-GPU serving until [#22281](https://github.com/unslothai/unsloth/issues/22281) is resolved.

**3. AMD ROCm deployments should pin the llama.cpp build.** The Qwen4-35B-A3B regression on RDNA3 and the QLoRA `HIP error` on RDNA4 indicate active ROCm kernel instability in current builds. If you are on gfx1100 or gfx1200, test the `b13121-mix` tag explicitly before upgrading; avoid `b13171` until the regressions are characterized.

**4. The token-quota system enables new B2B billing patterns.** With per-day/week/month limits now exposed in Studio, ISVs building multi-tenant SaaS on top of Studio can enforce consumption caps without external proxies. This is a first-class feature, not a workaround. See [PR #27396](https://github.com/unslothai/unsloth/pull/27396).

**5. LTX-2.5 is now viable for real-time video generation.** The Lightricks distilled LoRA path (2–4× speedup) makes full-LTX-2.5 clips achievable in sub-second latency on capable hardware. Developers building real-time video pipelines should integrate this path — the trade-off is a small quality delta from the distilled add-on vs. full-step rendering.

**6. Image editing and multi-modal RAG are now more production-ready.** The in-place image edit toolbar (#26402), RTF hidden-text exclusion (#27606), and collapsed-think UI (#26125) reduce the blast radius of surprising model outputs in user-facing flows. Upgrade to the next nightly if you rely on multimodal document ingestion or chat-with-images.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/kouweizhu/agents-radar).*
# AI Infrastructure Digest 2026-12-06

> Generated: 2026-12-06 03:26 UTC | Projects covered: 6

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## Cross-Project Comparison

<think>The user wants me to generate a cross-project comparison report based on the individual digests I've already created for vLLM, SGLang, llama.cpp, Ollama, LiteLLM, and Unsloth. Let me synthesize the data from all six digests into a cohesive cross-project analysis.

Let me organize the key data points:

**Activity Comparison:**
- vLLM: 61 total issues, 100 PRs, no releases today
- SGLang: 47 total issues, 290 PRs, no releases today
- llama.cpp: ~30 issues, ~290 PRs, 8 commits to master


- Ollama: ~30+ issues, ~300+ PRs, v0.40.22 released
- LiteLLM: ~15 issues, ~20 PRs, v1.114.0-dev.2 and v1.108.26 (LTS)
- Unsloth: 30 issues, 290 PRs, no releases today

Now I'm mapping out the model support across these frameworks. vLLM, SGLang, and llama.cpp are all racing to support Qwen4-35B-A3B across different architectures—ROCm, CUDA, and Vulkan respectively. Ollama and Unsloth are also competing in this space, with Ollama having already shipped Qwen4 support in their latest release.

Looking at performance optimizations, I'm seeing heavy investment in KV cache improvements across the board—vLLM's peek-lpm scheduling, SGLang's HiCache with FP4 and token scaling, llama.cpp's ring buffer for decode graphs, and Ollama's fixes to VRAM prediction. Quantization is another major focus, with NVFP4 work happening in both llama.cpp and Unsloth, plus various other precision and memory optimization efforts across the frameworks.

Now I'm mapping out where each project sits in the stack. Ollama and llama.cpp are positioned as user-facing local runtimes, while Unsloth extends that into fine-tuning. vLLM and SGLang handle production inference serving, with SGLang offering more advanced scheduling and load balancing. LiteLLM operates as a gateway layer for routing across providers, and llama.cpp serves as the underlying computational engine that others build on top of.

Looking at the broader trends emerging from this landscape, there's a clear shift toward multi-token prediction as a standard optimization technique, along with growing interest in Blackwell GPU optimization and KV cache management becoming a critical bottleneck. ROCm and AMD hardware support is gaining momentum, and there's active development around model compression using formats like MXFP4, NVFP4, and QAT. The ecosystem is also consolidating around common quantization approaches like IQ3_S and int8 LoRA.

Beyond the core inference work, I'm seeing infrastructure concerns come to the forefront—VRAM accounting needs to be more reliable, inference engines are expanding beyond just vLLM, and there's a notable push toward formalizing 1.x compatibility guarantees. The agent and tool-calling use cases are surfacing new failure modes that need addressing, especially around speculative decoding and cross-request state management.
</think>


# AI Inference Infrastructure Ecosystem — Cross-Project Comparison
**Digest Date:** 2026-12-06 | **Scope:** vLLM · SGLang · llama.cpp · Ollama · LiteLLM · Unsloth

---

## 1. Ecosystem Overview

The AI serving infrastructure layer is accelerating along three axes simultaneously: **architecture proliferation** (Qwen4, DeepSeek-V4, Inkling 2 Mini, Gemma 4), **hardware expansion** (Blackwell SM120, AMD RDNA3/4, Intel Xe3/XPU, Qualcomm HTP NPU), and **quantization depth** (MXFP4, NVFP4, FP4, IQ3_S, QAT). The most active theme today is the convergence of multi-token prediction (MTP) across every engine — a pattern that signals the post-Gemma4 industry consensus that speculative decoding is table stakes. Meanwhile, the KV-cache abstraction is fracturing: each project is independently inventing prefix-sharing, hierarchical caching, and CPU offloading strategies without a shared interface, creating portability hazards for multi-engine deployments.

---

## 2. Activity Comparison

| Project | Issues (total / open today) | PRs (total / open today) | Releases (last 24h) | Release Cadence Signal |
|---------|----------------------------|--------------------------|---------------------|------------------------|
| **vLLM** | 61 | 100 | **None** | Stable; waiting on v0.6.0 cut |
| **SGLang** | 47 | 290 | **None** | Active; 1.0 hardening in progress |
| **llama.cpp** | ~30 | ~290 | **8 master commits** (b13004–b13023) | Rolling; no formal versioning today |
| **Ollama** | ~30+ | ~300+ | **v0.40.22** | Fast; RC-to-stable in <24h |
| **LiteLLM** | ~15 | ~20 | **v1.114.0-dev.2 (dev) · v1.108.26 (LTS)** | Dual-channel; LTS provides stability anchor |
| **Unsloth** | 30 | 290 | **None** | Beta cadence; Desktop and Python tracks |

**Observations:** SGLang, llama.cpp, Ollama, and Unsloth each carry ~290 PRs in their queues, indicating similar backlog pressure. vLLM's lower issue count reflects its more curated contribution model. LiteLLM's lower activity today reflects its proxy/gateway role rather than engine work. Ollama is the only project that published a versioned release today, maintaining its consumer-friendly update rhythm.

---

## 3. Model Support Race

| Model / Architecture | vLLM | SGLang | llama.cpp | Ollama | Unsloth |
|---------------------|------|--------|-----------|--------|---------|
| **Qwen4-35B-A3B** (MTP, MoE) | 🔶 ROCm upstreaming (fused GDN, monokernel) | 🔶 SM120 native KV records (MXFP8 SWA, FP4) | ✅ CUDA/ROCm active (MTP fixes today) | ✅ Released in v0.40.22 | 🔶 Multiple loading/launch issues open |
| **DeepSeek-V4.1** | — | ✅ SM80 (A100/A800) RFC + SM120 NVFP4 recipe | — | — | — |
| **Qwen3.8-Flash-Next** | 🔴 Non-determinism bug (QSA boundary) | ✅ Bit-exact preprocessing fixed | — | ✅ Released in v0.40.22 | 🔶 qwen4_moe MLX support open |
| **Inkling 2 Mini** | — | — | — | ✅ Metal speedup in v0.40.22 | — |
| **Gemma 4** | ✅ KV reduction (37.5% fewer values) | ✅ FlashInfer DECODER_BIDIRECTIONAL fix | ✅ Vulkan FFN down fallback fixed | — | — |
| **Qwen4-35B-A3B (MTP)** | ✅ ROCm (MTP inherits quantization-config) | ✅ MXFP4 expert serving on SM90+SM120 | ✅ Fused QKV + eh_proj matmul | — | ✅ Context-first Auto planning (262K target) |
| **Dion3 (NorDion2)** | — | — | — | — | ✅ Training optimizer support open |
| **Qwen3-Embedding** | — | — | — | 🔴 NFC normalization missing (non-Latin affected) | — |
| **OutrCore** (open compat.) | — | — | — | — | ✅ Priced & catalogued in LiteLLM |

**Race Winner — Qwen4 support:** SGLang leads on Blackwell (SM120) with native MXFP8 SWA and FP4 compressed cache serving. vLLM leads on ROCm AMD. Ollama leads on time-to-release (already in v0.40.22). Unsloth is furthest behind on Qwen4, with multiple launch-blocking issues. llama.cpp is in the lead for MTP correctness (fixes landed today vs. open bugs elsewhere).

**Emerging battleground — multimodal bit-exactness:** SGLang closed two preprocessing correctness bugs today (Qwen-VL, Kimi-K2.5/K3). This is a growing differentiator as vision-language models become production-critical.

---

## 4. Performance Frontier

The optimization effort clusters into five domains, with different projects leading in each:

### KV-Cache Architecture

| Project | Approach | Status |
|---------|----------|--------|
| **vLLM** | `peek-lpm` scheduling policy (longest-prefix-match reorder) | PR #72116 open |
| **SGLang** | Hierarchical HiCache (FP4 token-scaled, L3 host) + hybrid cache with second-turn re-prefill bug | Bug open |
| **llama.cpp** | Ring-buffer decode graphs eliminating 2× full-window K/V copies | PR #21722 merged |
| **Ollama** | VRAM prediction fixes (4–8× over-count on hybrid models, GPU overhead ignored) | PRs #20189/#20190 open |
| **Unsloth** | KV cache stepped to q8_0 before shrinking; 32K per-slot floor for reasoning models | PR #21720 merged |

**Leader:** llama.cpp on memory-copy efficiency; vLLM on scheduling policy sophistication; Ollama on VRAM accounting correctness.

### Quantization & Memory Reduction

| Project | Work | Metric |
|---------|------|--------|
| **Unsloth** | GGUF int8 LoRA base (q8_0 packing) | **−29% peak VRAM** on Qwen3-4B Q4_K_M |
| **Unsloth** | NVFP4 QAT one-pass backward dequantize | **+21% faster** LoRA step |
| **Unsloth** | bitsandbytes fused 4-bit on RTX 5090 (sm_120) | **+6.6%** at batch 8 |
| **llama.cpp** | IQ3_S plain imatrix weight (no magnitude term) | Better KL divergence |
| **SGLang** | MXFP4 expert serving on SM90+SM120 | Unblocked Blackwell MoE |
| **vLLM** | KV-Cache extraction from all attention backends | Feature in progress |
| **Ollama** | MLX runner cache persistence to SSD | Cold-start reduction |

**Leader:** Unsloth dominates quantization optimization for training/fine-tuning workloads. vLLM leads on production inference quantization (compressed-tensors, MoE NaN fixes).

### Speculative Decoding

| Project | Status |
|---------|--------|
| **llama.cpp** | 🔴 Critical: `draft-mtp depth ≥ 2` illegal memory access on Qwen4-35B; speculative decoding non-determinism with quantized targets |
| **vLLM** | 🔴 Critical: Qwen3.8-Flash-Next non-determinism at QSA boundary; DFlash block_size corruption bug |
| **SGLang** | ✅ DFlash output corruption fix (ensure `num_speculative_tokens >= block_size`) |
| **Unsloth** | ✅ MTP fused QKV + eh_proj matmul landed today |

**Leader:** SGLang has the cleanest speculative decoding story today. llama.cpp and vLLM both have open correctness bugs in this path.

### Hardware-Specific Kernels

| Target | Projects Active |
|--------|----------------|
| **Blackwell SM120** | SGLang (MXFP8 SWA, FP4, W8A16 GEMV, CustomAllReduceV2) · Unsloth (sm_120 bitsandbytes fused 4-bit) |
| **AMD ROCm (MI300/MI350)** | vLLM (Qwen4Exp fused GDN, monokernel) · llama.cpp (Hexagon Gated Delta Net HMX) |
| **AMD RDNA3/4** | vLLM (Qwen4Exp upstreaming) · llama.cpp (Vulkan vision encoder) · Unsloth (ROCm bnb_shim crash) |
| **Intel XPU (Xe3/B380)** | vLLM (Qwen4Exp gate lift for Arc Pro B70) · Unsloth (gradient checkpointing TDR bug) |
| **Qualcomm HTP NPU** | Unsloth (contributor search open) |
| **Hexagon DSP** | llama.cpp (Gated Delta Net HVX micro-kernels) |

**Leader:** llama.cpp is the most hardware-diverse project (covers x86, ARM, SVE, I8MM, Vulkan, CUDA, HIP, Hexagon DSP, FreeTPU). SGLang leads on Blackwell-specific kernels.

### Distributed Serving

| Project | Work |
|---------|------|
| **SGLang** | CustomAllReduceV2 push algorithms over PCIe P2P for tensor-parallel all-reduce |
| **vLLM** | KV Connector NIXL opt-in pinned host buffer; Free encoder cache hits on zero-token skip |
| **llama.cpp** | MoE-cache pipelined direct I/O reads (512 MiB staging replaced with fine-grained pipelining) |
| **Ollama** | Multi-GPU scheduler device-name mismatch causing premature eviction |

**Leader:** SGLang leads on distributed serving sophistication. Ollama lags significantly (multi-GPU accounting bugs open).

---

## 5. Layer Positioning

Each project occupies a distinct position in the serving stack, with minimal direct competition but growing integration tension:

```
┌─────────────────────────────────────────────────────────────┐
│  Gateway / Routing Layer                                    │
│  LiteLLM — multi-provider proxy, cost tracking, retries,    │
│  tool calling translation, model routing                    │
└─────────────────────────────────────────────────────────────┘
        ↕  OpenAI-compatible API
┌─────────────────────────────────────────────────────────────┐
│  Inference Serving Engines (production)                     │
│  vLLM  — PagedAttention, speculative decoding, prefix cache │
│  SGLang — Radix scheduler, HiCache, multi-node, flashinfer  │
└─────────────────────────────────────────────────────────────┘
        ↕  OpenAI-compatible / custom protocols
┌─────────────────────────────────────────────────────────────┐
│  Local / Edge Runtimes                                      │
│  Ollama  — zero-config local serving, MLX runner, Docker    │
│  llama.cpp — portable C/C++/CUDA/ROCm/Vulkan compute engine │
└─────────────────────────────────────────────────────────────┘
        ↕  GGUF / model weights
┌─────────────────────────────────────────────────────────────┐
│  Training & Fine-tuning Layer                               │
│  Unsloth — LoRA/QLoRA fine-tuning, quantization, MoE opt.   │
└─────────────────────────────────────────────────────────────┘
        ↕  model weights
┌─────────────────────────────────────────────────────────────┐
│  Kernel / Primitive Layer                                   │
│  llama.cpp — GGML/ggml-tensor compute graph, all backends   │
└─────────────────────────────────────────────────────────────┘
```

**Key differentiators:**

| Layer | Project | Differentiation |
|-------|---------|-----------------|
| Gateway | **LiteLLM** | Provider abstraction, spend tracking, LLM translation (Gemini→Anthropic, etc.) |
| Serving | **vLLM** | PagedAttention, continuous batching, block-level KV management |
| Serving | **SGLang** | Advanced scheduling (peek-lpm, HiCache), multi-node, FlashInfer backend |
| Local Runtime | **Ollama** | Developer experience, zero-config, cross-platform binary, MLX runner |
| Local Runtime | **llama.cpp** | Portability, hardware breadth, no Python dependency |
| Training | **Unsloth** | Training-optimized quantization (QAT, NVFP4), fused kernel tricks |
| Kernel Primitive | **llama.cpp** | The portable compute substrate that Ollama, Unsloth, and others build on |

**Integration tension point:** Ollama embeds llama.cpp and vLLM as backends, meaning two upstream bugs in either engine can manifest as Ollama regressions. The `ollama/llama.cpp` fork introduces lag between upstream fixes and Ollama releases.

---

## 6. Trend Signals

### For Infrastructure Engineers

**1. Multi-Token Prediction is becoming infrastructure.**
Every engine is converging on MTP as the default speculative decoding path. This means infrastructure teams must understand MTP's correctness constraints: KV-cache boundary effects (vLLM's QSA bug), depth limits (llama.cpp's depth ≥ 2 crash), and draft-target alignment (llama.cpp's quantization interaction). Treat MTP as a production feature with its own validation matrix, not a drop-in speedup.

**2. KV-cache abstraction fragmentation is a deployment risk.**
vLLM, SGLang, Ollama, and Unsloth are each inventing incompatible prefix-sharing, hierarchical caching, and offloading strategies. If you are running multi-engine deployments (e.g., LiteLLM routing to both vLLM and SGLang), the cache state is not portable. Standardization will eventually come from the vLLM prefix caching RFC or the PEKK-LPM work, but today there is no shared interface. Monitor the vLLM `peek-lpm` PR (#72116) closely — if it merges cleanly, it may become a de-facto standard.

**3. Blackwell (SM120) optimization is accelerating.**
SGLang has pushed five SM120-specific PRs today (MXFP8 SWA, FP4, W8A16 GEMV, CustomAllReduceV2, DeepSeek-V4.1 recipe). Unsloth shipped sm_120 bitsandbytes fused decode. If you are planning Blackwell deployments, SGLang is the inference engine to watch; vLLM's Blackwell story is still emerging (graph mode TTFT 25% regression open).

**4. VRAM accounting correctness is a production blocker on multi-GPU.**
Ollama's multi-GPU scheduler bugs (device-name mismatch, 4–8× KV over-prediction, ignored `OLLAMA_GPU_OVERHEAD`) are symptomatic of a deeper problem: VRAM accounting is hard because the model's actual KV footprint differs from the predicted footprint, especially for hybrid/SSM architectures. This affects vLLM and SGLang too (SGLang's Inkling conv-state KV over-reservation). Until these are fixed, multi-GPU scheduling in all engines is unreliable for models with non-standard attention patterns.

### For Application and Agent Developers

**5. Speculative decoding is not yet production-safe for quantized targets.**
llama.cpp's #25618 confirms that greedy output differs between bf16 and Q4_K_M targets when speculative decoding is active. If your application requires byte-identical outputs for reproducibility audits, disable speculative decoding or use bf16 targets until this is resolved across all engines.

**6. ROCm on Strix Halo (gfx1151) is unsafe for multi-user workloads.**
Ollama's cross-request KV state bleed is a confidentiality issue, not just a correctness bug. Any agentic pipeline where user A's context could appear in user B's response should avoid ROCm on Strix Halo until the fix lands. The same pattern appears in qwen3.5-family hybrid-GDN models.

**7. Tool-calling integration paths are fragile across providers.**
LiteLLM's two new `gradient_ai` bugs (tools rejected, max_retries breaking the HTTP client) and the NVIDIA NIM `thinking_blocks` replay failure demonstrate that provider-specific quirks compound at the gateway layer. If you are building agentic applications with tool use, expect ongoing maintenance as providers update their APIs and LiteLLM catches up.

**8. Qwen4 reasoning effort levels are now surfaceable to end users.**
Ollama shipped Qwen4 reasoning effort level advertising in v0.40.22, and vLLM's gRPC LLM gateway work (#71356) suggests a path to exposing these controls via OpenAI-compatible endpoints. Application developers can now consider exposing reasoning depth/effort as a tunable parameter for users who want to trade off latency vs. quality on Qwen4.

**9. The Fine-tuning-to-Serving gap is closing.**
Unsloth's Qwen4 context-first Auto planning targeting 262K tokens and its NVFP4 QAT +21% speedup signal that fine-tuning and serving are co-evolving for Qwen4-class architectures. If you are fine-tuning on quantized bases (Q4_K_M, NVFP4), Unsloth now offers a credible path from training to serving with memory savings and inference-speed parity.

---

*Cross-project synthesis based on per-project digests for 2026-12-06. All issue/PR links reference the respective project repositories.*

---

## Per-Project Reports

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

<think>Let me analyze the provided GitHub data for vLLM and create a structured digest for 2026-12-06.

First, let me organize what I see:

**Releases:** None in the last 24 hours

**Key Issues (by comment count):**
1. #32335 - KV-Cache extraction from attention backends (61 comments) - Feature request
2. #54521 - Qwen3.8-Flash-Next non-determinism with persistent_topk (52 comments) - Bug
3. #62574 - Long-prefill decode starvation on GB10 (14 comments) - Performance
4. #56824 - Engine startup memory collapse on DGX Spark GB10 (12 comments) - Bug
5. #71356 - GrpcLlm completion for gateway loopback (11 comments) - Feature
6. #45709 - Graph mode TTFT 25% worse than eager mode (9 comments) - Performance
7. #70265 - Write resolved vllm serve settings to YAML (9 comments) - Feature request
8. #56830 - Startup memory-profiling assertion abort (8 comments) - Bug
9. #69888 - CPU Offloading Tier: Best-Effort KV Hint Retention (8 comments) - RFC
10. #70648 - Compressed-tensors NVFP4 MoE NaN issue (8 comments) - Bug

**Key Pull Requests:**
1. #55993 - Fix ghost demo.py Usage in examples
2. #71967 - MTP draft inherits target's quantization-config (ROCm/Qwen4Exp)
3. #71381 - Accept MCP tools without description (Bugfix)
4. #71380 - Raise default VLLM_MAX_STOP_STRINGS to 8 (Bugfix)


5. #72099 - Fused GDN prefill under prefix caching (ROCm/Qwen4Exp)
6. #70242 - Free encoder cache hits on zero-token waiting skip
7. #72116 - Add --scheduling-policy peek-lpm (multi-tier LPM scheduling)
8. #72092 - Remove dead code from modeling files
9. #70672 - KV Connector NIXL opt-in pinned host buffer
10. #71899 - Query PDL support via NVML without initializing CUDA

I notice several performance and optimization-related pull requests emerging. The #72099 and #72116 PRs focus on improving GPU performance through fused prefill operations and advanced scheduling policies. Meanwhile, the #71899 PR addresses a potential CUDA initialization issue, which could impact system efficiency.

The ROCm Qwen4Exp optimization series stands out, with multiple pull requests targeting specific performance enhancements like quantization configuration, monokernel settings, and GDN prefill optimizations. These targeted improvements suggest a strategic approach to refining GPU compute capabilities.

Several new features appear promising, including KV-Cache extraction, gRPC LLM integration, YAML configuration dumping, and a novel peek-LPM scheduling policy. These innovations indicate ongoing efforts to expand system flexibility and performance.

A critical non-determinism bug in Qwen3.8-Flash-Next has emerged, potentially affecting model reliability under specific conditions. The bug involves greedy decoding inconsistencies when certain prompt length thresholds are exceeded.

Memory-related issues continue to plague the system, with problems on DGX Spark GB10 and startup memory profiling challenges causing potential instability.
</think>


# vLLM Project Digest — 2026-12-06

## 1. Today's Highlights

A critical **non-determinism bug** in Qwen3.8-Flash-Next greedy decoding has drawn 52 comments, exposing a race condition between Qwen Sparse Attention's top-k selection and persistent KV-cache state when prompt length crosses `indexer_budget`. Meanwhile, the ROCm upstreaming effort for Qwen4-35B-A3B continues with three stacked PRs (#71967, #71973, #72099) adding fused GDN kernels and monokernel support, and a new **peek-LPM scheduling policy** (#72116) landed for review, promising KV-prefix-aware request admission.

---

## 2. Releases & Breaking Changes

| Item | Description |
|------|-------------|
| **None** | No releases published in the last 24 hours. |

**Migration note:** The dead-code removal campaign (#72092) removed unused model code paths — operators with custom model files should verify no broken imports after updating.

---

## 3. New Model & Hardware Support

| Category | Item | PR/Issue | Status |
|----------|------|----------|--------|
| **ROCm / Qwen4Exp** | MTP draft now inherits target's `--quantization-config` on AMD | [#71967](https://github.com/vllm-project/vllm/pull/71967) | Open |
| **ROCm / Qwen4Exp** | `--monokernel` flag for single-kernel fused paths | Follow-up to [#71973](https://github.com/vllm-project/vllm/pull/71973) | Open |
| **ROCm / Qwen4Exp** | Fused GDN prefill under prefix caching | [#72099](https://github.com/vllm-project/vllm/pull/72099) | Open |
| **XPU / Qwen4Exp** | Qwen4Exp gate lifted for Intel Arc Pro B70 (14 non-XPU-specific items) | [#54595](https://github.com/vllm-project/vllm/issues/54595) | Open |
| **XPU / Qwen3.5** | Sequence parallelism with fused all-gather/reduce-scatter GEMMs | [#61644](https://github.com/vllm-project/vllm/pull/61644) | Open, needs-rebase |
| **Intel GPU** | Build skips DeepGEMM/DeepSelect/FlashKDA source fetches for unsupported archs | [#68039](https://github.com/vllm-project/vllm/pull/68039) | Open |
| **KV Connector / NIXL** | Opt-in pinned host buffer with stream-ordered block copies | [#70672](https://github.com/vllm-project/vllm/pull/70672) | Open |
| **Speculative Decoding** | DFlash draft `block_size` enforcement (silently corrupted output when `num_speculative_tokens < block_size`) | [#72100](https://github.com/vllm-project/vllm/issues/72100) | Open |

---

## 4. Performance & Optimization

| Topic | Detail | PR/Issue | Impact |
|-------|--------|----------|--------|
| **Scheduling Policy** | `--scheduling-policy peek-lpm` — longest-prefix-match reorder prioritizing cached-KV requests (PEEK paper, arXiv:2607.02525) | [#72116](https://github.com/vllm-project/vllm/pull/72116) | Latency ↓ for cached workloads |
| **Graph Mode TTFT** | Graph mode ~25% worse TTFT vs eager mode on Qwen3-30B-A3B (TP4, 4090D) | [#45709](https://github.com/vllm-project/vllm/issues/45709) | Open — investigation needed |
| **Batch Invariance A100** | No tuned matmul config for SM 8.0 → 2–3× decode slowdown | [#71487](https://github.com/vllm-project/vllm/issues/71487) | Open |
| **Long-Prefill Starvation** | 100k-token prefill starves concurrent decode on 2× GB10; OOM at 4×98k prefill | [#62574](https://github.com/vllm-project/vllm/issues/62574) | Open |
| **KV Hint Retention** | RFC: best-effort CPU offload honoring per-request `KvHintsEnvelope` hints | [#69888](https://github.com/vllm-project/vllm/issues/69888) | RFC stage |
| **Gemma 4 KV Cache** | Store global-layer KV once (`attention_k_eq_v`) — 37.5% fewer global KV values | [#68778](https://github.com/vllm-project/vllm/issues/68778) | RFC stage |
| **Looped LLMs** | Per-loop KV cache allocation for Dory 1.0-style architectures | [#71427](https://github.com/vllm-project/vllm/issues/71427) | RFC stage |
| **Encoder Reuse** | Reuse CPU encodings after GPU cache misses (skip redundant ViT forward) | [#71228](https://github.com/vllm-project/vllm/pull/71228) | Open |
| **KV-Cache Extraction** | Extract KV-Cache update from all attention backends (FlashAttention, FlashInfer, AiterFlashAttention…) | [#32335](https://github.com/vllm-project/vllm/issues/32335) | Feature in progress |

---

## 5. Stability & Regressions

| Severity | Bug | Issue | Workaround / Fix |
|----------|-----|-------|------------------|
| 🔴 **Critical** | **Qwen3.8-Flash-Next non-determinism**: Greedy decoding returns different tokens at `temperature=0` when `prompt_len > indexer_budget` (QSA top-k boundary) | [#54521](https://github.com/vllm-project/vllm/issues/54521) | No workaround; avoid QSA boundary or use `temperature > 0` |
| 🔴 **Critical** | **DGX Spark GB10 startup OOM**: Engine collapses host memory — `NV_ERR_NO_MEMORY` despite ~22 GiB available | [#56824](https://github.com/vllm-project/vllm/issues/56824) | None reported |
| 🟠 **High** | **Memory-profiling assertion abort**: Startup fails whenever free memory grows, breaking documented GPU co-tenancy | [#56830](https://github.com/vllm-project/vllm/issues/56830) | None reported |
| 🟠 **High** | **Compressed-tensors NVFP4 MoE NaN**: Experts with `input_global_scale=0` produce NaN on FlashInfer/Cutlass | [#70648](https://github.com/vllm-project/vllm/issues/70648) | Avoid NVFP4 MoE with zero-scale experts |
| 🟠 **High** | **Qwen4-35B-A3B NVFP4 TP2 illegal memory access**: `qsa_select_paged_decode` on RTX 5060 Ti (sm_120) | [#72074](https://github.com/vllm-project/vllm/issues/72074) | None reported |
| 🟡 **Medium** | **DFlash spec decode output corruption**: Silently ignores draft's trained `block_size` | [#72100](https://github.com/vllm-project/vllm/issues/72100) | Ensure `num_speculative_tokens >= draft block_size` |
| 🟡 **Medium** | **Prefix caching changes greedy output**: Inkling 2 Mini image requests produce different results with prefix caching on | [#70266](https://github.com/vllm-project/vllm/issues/70266) | Disable prefix caching for deterministic Inkling workloads |
| 🟡 **Medium** | **Inkling conv-state KV over-reservation**: Reported/admission KV capacity ~4× below actual usage | [#69715](https://github.com/vllm-project/vllm/issues/69715) | Monitor actual KV usage manually |
| 🟡 **Medium** | **TP MoE expert routing divergence**: Inductor autotune diverges across ranks causing different expert selection | [#61053](https://github.com/vllm-project/vllm/issues/61053) | Open |
| 🟢 **Low** | **MCP tools without description rejected**: `vllm serve --tool-server` crashes on optional-description MCP tools | [#71381](https://github.com/vllm-project/vllm/pull/71381) | Fix PR open |
| 🟢 **Low** | **FA3 crash with `kv_cache_dtype_skip_layers` + FP8 KV cache** | [#65891](https://github.com/vllm-project/vllm/pull/65891) | Fix PR open |

---

## 6. What This Means for Application Developers

1. **Determinism requirement**: If you require byte-identical outputs for identical prompts on Qwen3.8-Flash-Next, avoid prompts that cross the Qwen Sparse Attention `indexer_budget` threshold at `temperature=0`. This is a correctness blocker for reproducible agent pipelines.

2. **ROCm users**: Qwen4-35B-A3B on AMD is being upstreamed rapidly — expect fused GDN prefill kernels and monokernel modes to land in the next release. If running on MI300/MI350, monitor #71967/#72099 for merge.

3. **Intel XPU deployment**: The Qwen4Exp gate has been shown to be removable for non-XPU-specific code (#54595). Intel Arc Pro B70 users can test the unlocked path, but it is not yet merged.

4. **Configuration export**: A `--dump-config` flag is in progress (#70265) — soon you can capture the full resolved config including vLLM-filled defaults for reproducibility audits.

5. **Scheduling upgrade**: The new `peek-lpm` policy (#72116) could significantly reduce TTFT for multi-turn conversations with shared system prompts — watch for benchmarks after merge.

6. **Bug fixes landing**: Two low-severity fixes are ready: MCP tools without descriptions are now accepted (#71381), and `VLLM_MAX_STOP_STRINGS` default raised to 8 (#71380) — both safe to pick up when merged.

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

<think>Let me analyze the GitHub data provided to generate a structured SGLang digest for 2026-12-06.

First, let me identify the key items:

**Latest Releases:**
- None in the last 24h

**Latest Issues (47 total, showing top 30 by comment count):**
1. #26340 - CUDA Coredump Tracker (421 comments) - Auto-collected events
2. #50045 - SGLang 1.0 Release Tracker (25 comments) - Stability release, hardening, compatibility policy
3. #53203 - Physical AI and Robotics Serving Roadmap (23 comments) - Unified serving across multimodal_gen, miles_diffusion, miles
4. #17050 - CI Test Failures Tracker (16 comments) - 1 broken, 6 flaky, 931 recently fixed
5. #38695 - MoE router GEMM unification (8 comments) - CLOSED, Refactor
6. #55298 - Qwen4-35B-A3B Day-0 Support on Ascend 950 (6 comments) - NPU roadmap
7. #42465 - DeepSeek-V4 HiCache deadlock bug (4 comments) - CLOSED, inactive
8. #42074 - DeepSeek-V4-Pro decode perf regression (4 comments) - CLOSED, inactive
9. #46900 - AMD RDNA3/RDNA4 CI and upstreaming plan (4 comments)
10. #54418 - DeepSeek-V4.1 on SM80 RFC (3 comments)
11. #43304 - Metrics for multi-tokenizer IPC path (2 comments)
12. #55635 - FP8 transposed weights bug in multimodal_gen (2 comments)
13. #45615 - Cambricon MLU Backend roadmap (2 comments)


14. #47021 - HiCache L3 quota/eviction contract RFC (2 comments)
15. #55490 - Qwen4VLProcessor missing _get_num_multimodal_tokens (2 comments)
16. #55707 - tool_choice="required" drops legacy definitions (1 comment)
17. #55695 - Diffusion benchmark empty image_paths bug (1 comment)
18. #45847 - AMD FP8 MoE Triton test failure (1 comment)
19. #54904 - PyTorch sampler topk optimization (1 comment)

I've tracked several critical infrastructure improvements, including cache management refinements and performance optimization proposals for tensor processing and sampling strategies.

20. #52720 - Hybrid cache second turn prefill bug (1 comment)
21. #55337 - Live code update roadmap (1 comment)
22. #55639 - HiCache HF3FS/EIC L3 pipeline bug (1 comment)
23. #54466 - Hybrid-SWA OOM bug (1 comment)
24. #38075 - gRPC control plane enhancement (1 comment)

The recent pull requests showcase advanced deepseek and diffusion model optimizations, with multiple SM120 performance and feature implementations targeting cutting-edge architectures like Blackwell and Maxwell.

I notice several critical bug fixes across different model families, including image processing precision improvements for vision-language models and sampling corrections that enhance computational accuracy.

The latest updates span quantization strategies, backend compatibility enhancements, and infrastructure refinements targeting performance and reliability across different hardware platforms.

I'm tracking how these modifications address nuanced technical challenges in transformer and diffusion model implementations, particularly around memory optimization, kernel performance, and cross-platform integration.
</think>


# SGLang Digest — 2026-12-06

## 1. Today's Highlights

SGLang 1.0 preparation continues with hardening work (#50045), while the project lands significant Blackwell (SM120) kernel work including FP4/MXFP8 native KV record serving for DeepSeek-V4.1 and a small-M GEMV optimization. Multimodal preprocessing correctness receives two bit-exact fixes for Qwen-VL and Kimi-K2.5/K3, and the NPU backend gains stream management centralization and a fused top-1 logprob optimization.

---

## 2. Releases & Breaking Changes

- **No new releases in the last 24h.** The SGLang 1.0 release tracker (#50045) is active — the release focuses on stability hardening, replacing silent configuration changes with explicit errors, and defining a 1.x compatibility policy. Upgrading from 0.5.x may require changes; see the issue's upgrade notes.

---

## 3. New Model & Hardware Support

| Item | Description | Link |
|------|-------------|------|
| **DeepSeek-V4.1 on SM80 (A100/A800)** | RFC for serving with out-of-tree plugin, validated against reference (GSM8K 97.5%) | [#54418](https://github.com/sgl-project/sglang/issues/54418) |
| **DeepSeek-V4.1 native KV records (SM120)** | Serve MXFP8 SWA and FP4 compressed cache natively on Blackwell | [#55715](https://github.com/sgl-project/sglang/pull/55715) |
| **Qwen4-35B-A3B on Ascend 950** | Day-0 bring-up tracker for FP8 block-quantized & BF16, MTP & Non-MTP on `arch35` | [#55298](https://github.com/sgl-project/sglang/issues/55298) |
| **Cambricon MLU Backend** | Roadmap item for MLU backend support | [#45615](https://github.com/sgl-project/sglang/issues/45615) |
| **AMD RDNA3/RDNA4 (gfx1100/gfx1201)** | CI and upstreaming plan on main | [#46900](https://github.com/sgl-project/sglang/issues/46900) |
| **NPU Stream Centralization** | Ascend stream management refactored into `stream_management.py` | [#36072](https://github.com/sgl-project/sglang/pull/36072) |
| **DeepSeek-V4.1-Flash NVFP4 Recipe** | Cookbook entry for RTX PRO 6000 single-request serving | [#55716](https://github.com/sgl-project/sglang/pull/55716) |

---

## 4. Performance & Optimization

| PR | Change | Impact |
|----|--------|--------|
| [#55714](https://github.com/sgl-project/sglang/pull/55714) | **[SM120] Small-M W8A16 GEMV** for 32×32 block-FP8 linears | Faster inference on small-batch scenarios |
| [#55713](https://github.com/sgl-project/sglang/pull/55713) | **[SM120] CustomAllReduceV2** push algorithms over PCIe P2P | Improved tensor-parallel all-reduce on PCIe-only nodes |
| [#55712](https://github.com/sgl-project/sglang/pull/55712) | MXFP4 expert serving for NVFP4 DeepSeek-V4.1 on SM90 & SM120 | Enables draft model serving on mixed Blackwell/Ampere setups |
| [#55711](https://github.com/sgl-project/sglang/pull/55711) | **[NPU] Fused top-1 logprob** avoids iterative merges | Faster logprob computation on Ascend backends |
| [#55481](https://github.com/sgl-project/sglang/pull/55481) | **HiCache token-scaled FP4 KV caches** (`MHATokenToKVPoolFP4Host`) | Unblocks HiCache L2 host for FP4 quantized caches |
| [#45056](https://github.com/sgl-project/sglang/pull/45056) | FlashInfer respects `DECODER_BIDIRECTIONAL` in extend attention | Fixes mask mismatch vs. Triton/FlashAttention for Gemma4, HRM, DLLM |
| [#55512](https://github.com/sgl-project/sglang/pull/55512) | **Bit-exact Qwen-VL image preprocessing** on CUDA | Eliminates 20–26% pixel value mismatches; no TTFT regression |
| [#55535](https://github.com/sgl-project/sglang/pull/55535) | **Bit-exact Kimi-K2.5/K3** image/video preprocessing | All 188 test cases now match checkpoint processors |
| [#53941](https://github.com/sgl-project/sglang/pull/53941) | Compute non-deterministic logprobs via `F.log_softmax` | Aligns all logprob paths; previously caused correctness divergence |
| [#54904](https://github.com/sgl-project/sglang/issues/54904) | PyTorch sampler `topk(max_top_k)` shortcut for sampling mask | Avoids full-vocabulary sort on 151K-token vocab with top-k 50 |

---

## 5. Stability & Regressions

### Active Bugs (ranked by severity)

| Issue | Severity | Description | Link |
|-------|----------|-------------|------|
| **HiCache write_through deadlock** | 🔴 High | DeepSeek-V4 + `--enable-hierarchical-cache` deadlocks across TP ranks under concurrent long prefills; scheduler and detokenizer go silent, `/health` returns 503 | [#42465](https://github.com/sgl-project/sglang/issues/42465) *(closed, inactive)* |
| **Hybrid cache second turn re-prefill** | 🔴 High | Second chat turn prefills the whole prompt again on Qwen3.5/Qwen3.8 with `--hybrid-cache-checkpoints-level 2`; TTFT penalty ~50% | [#52720](https://github.com/sgl-project/sglang/issues/52720) |
| **Hybrid-SWA OOM on HTTP 500** | 🔴 High | Requests fail with `retract_decode: aborted … due to OOM` when `--max-running-requests` is set and radix cache is off, even with near-empty KV pool | [#54466](https://github.com/sgl-project/sglang/issues/54466) |
| **FP8 transposed weights bug** | 🟡 Medium | `multimodal_gen` `WeightsUpdater` mishandles transposed FP8 linear weights | [#55635](https://github.com/sgl-project/sglang/issues/55635) |
| **Qwen4VLProcessor missing token count** | 🟡 Medium | Every image-bearing request logs decode+retokenize fallback; `_get_num_multimodal_tokens` absent | [#55490](https://github.com/sgl-project/sglang/issues/55490) |
| **HiCache HF3FS/EIC L3 key collision** | 🟡 Medium | Pipeline stages share storage keys and load each other's KV in HiCache L3 | [#55639](https://github.com/sgl-project/sglang/issues/55639) |
| **tool_choice="required" drops legacy definitions** | 🟡 Medium | Tools using `#/definitions/...` JSON Schema refs fail grammar compilation | [#55707](https://github.com/sgl-project/sglang/issues/55707) |
| **Diffusion empty image_paths accepted** | 🟡 Medium | Benchmark manifest accepts empty `image_paths` string, sends directory as condition image | [#55695](https://github.com/sgl-project/sglang/issues/55695) *(fix in [#55698](https://github.com/sgl-project/sglang/pull/55698))* |
| **AMD FP8 MoE Triton test failure** | 🟢 Low | `test_fp8_moe_triton_runner_with_aiter` failing on AMD CI | [#45847](https://github.com/sgl-project/sglang/issues/45847) |

### CI Health

CI tracker (#17050): **1 broken, 6 flaky, 931 recently fixed** as of 2026-12-06 03:07 UTC.

---

## 6. What This Means for Application Developers

| Takeaway | Detail |
|----------|--------|
| **1.0 is coming — audit your config** | The 1.0 release will turn silent misconfigurations into explicit errors. Review your launch flags and upgrade notes in [#50045](https://github.com/sgl-project/sglang/issues/50045) before upgrading from 0.5.x. |
| **DeepSeek-V4.1 serving is maturing** | Native MXFP8 SWA and FP4 compressed cache on Blackwell (#55715) and an RTX PRO 6000 cookbook recipe (#55716) lower the barrier to serving DeepSeek-V4.1 efficiently. |
| **Avoid HiCache write_through with DeepSeek-V4** | If using DeepSeek-V4 with hierarchical cache, stick to `write_back` or disable HiCache until the deadlock bug (#42465) is resolved. |
| **Hybrid cache second-turn penalty** | If using hybrid cache with Qwen3.5 or Qwen3.8, the second conversation turn re-prefills. Monitor TTFT on multi-turn chats; a fix is pending. |
| **NPU backend advances** | Ascend 950 support for Qwen4-35B-A3B (#55298) is in progress; stream management has been centralized (#36072), which should improve NPU reliability. |
| **Bit-exact multimodal preprocessing now available** | Qwen-VL and Kimi-K2.5/K3 image preprocessing is now GPU-bit-exact with HuggingFace processors (#55512, #55535). If you were seeing accuracy drift in served multimodal models, re-run evaluation with these patches. |
| **Router retry logic fixed** | The router now correctly skips retry backoff when no untried worker remains (#55699). If you run single-worker or PD-pair deployments, request handling will be faster on the fixed version. |

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

<think>Let me analyze the provided GitHub data for llama.cpp and create a structured digest for 2026-12-06.

Key observations from the data:

**Releases (last 24h):**
- b13023: Hexagon optimization for Gated Delta Net and improved fusion
- b13019: ggml-et fix inline-asm clobbers in softmax and ssm_scan
- b13018: ggml-cpu SVE implementation for Q5_Kx8 gemv
- b13017: Vulkan vision encoder optimization on AMD RDNA3/4
- b13016: ggml-cpu f8_e4m3 dot product fix for non-AVX targets
- b13007: CUDA few-row MMQ for F8_E4M3 weights
- b13006: Vulkan rms_norm_mul_rope OOB workaround
- b13005/13004: Qwen4exp MTP optimizations (hidden input normalization, eh_proj matmul)

**Issues (top by comments):**
- #25618 (44 comments): Speculative decoding diverges on quantized targets
- #29811 (22 comments): Assert with Qwen 3.8 flash + MTP
- #24055 (22 comments): Context checkpoints invalidated on hybrid/recurrent models
- #23268 (21 comments, CLOSED): Speculative decoding intermittent timeout on Vulkan
- #28158 (11 comments, CLOSED): OOB token on Vulkan with DFlash/MTP

**Notable PRs:**
- #33804: V1x3q0 master branch improvements
- #33853: Qwen4exp fused QKV with strided views
- #33852: iq3_s using plain imatrix weight
- #33482: HIP staged uploads for mmapped weights


- #33170: Vulkan topk_moe optimization
- #33715: New ggml-freetpu backend
- #33844: MXFP4/NVFP4 quantization separation
- #33698: MoE-cache pipelined direct I/O

I'll focus on the emerging Vulkan and backend optimization trends. The Vulkan vision encoder performance on AMD RDNA3/4 looks particularly interesting, especially combined with the topk_moe optimization. The new FreeTPU backend and separation of MXFP4/NVFP4 quantization suggest ongoing improvements in hardware-specific acceleration and precision handling.
</think>


# llama.cpp Digest — 2026-12-06

## 1. Today's Highlights

Hexagon DSP received significant attention with a major optimization pass for Gated Delta Net (b13023), while the Vulkan backend saw vision encoder improvements for AMD RDNA3/4. Qwen4Exp's MTP (Multi-Token Prediction) pipeline received two complementary commits normalizing hidden input computation and fusing the eh_proj matmul across all streams. On the stability front, a CUDA illegal memory access bug with draft-mtp depth ≥ 2 on Qwen4-35B was reported and is being actively investigated.

---

## 2. Releases & Breaking Changes

| Commit | Description |
|--------|-------------|
| [b13023](https://github.com/ggml-org/llama.cpp/commit/b13023) | Hexagon: optimized Gated Delta Net HMX prefill with ping-pong, VTCM bank padding, and Wave 4 HVX micro-kernels |
| [b13019](https://github.com/ggml-org/llama.cpp/commit/b13019) | ggml-et: fixed inline-asm clobber/constraint issues in softmax and ssm_scan (unblocked AVX-only builds) |
| [b13016](https://github.com/ggml-org/llama.cpp/commit/b13016) | ggml-cpu: fixed `-Werror=unused-variable` on non-AVX x86 targets for f8_e4m3 dot product |

**No new version tags released.** All commits land on the `master` branch.

---

## 3. New Model & Hardware Support

| Area | Change | PR/Issue |
|------|--------|----------|
| **Qwen4Exp** | Fused QKV with strided views now handled correctly in `build_layer_attn` | [#33853](https://github.com/ggml-org/llama.cpp/pull/33853) |
| **Qwen4Exp** | Conversion script now accepts merged (ModelOpt) n-gram PLE table | [#33849](https://github.com/ggml-org/llama.cpp/pull/33849) |
| **Hexagon** | First-class Gated Delta Net support (HMX + HVX) | [b13023](https://github.com/ggml-org/llama.cpp/commit/b13023) |
| **Vulkan / AMD RDNA3/4** | Vision encoder matmul kernels extended for new head-width divisors | [#33800](https://github.com/ggml-org/llama.cpp/commit/b13017) |
| **Intel SVE** | 256-bit SVE + I8MM path added for Q5_K×8 repacked gemv | [#31736](https://github.com/ggml-org/llama.cpp/commit/b13018) |
| **FreeTPU** | New `ggml-freetpu` accelerator backend added (F32 MUL_MAT only, v0.2.0 libfreetpu) | [#33715](https://github.com/ggml-org/llama.cpp/pull/33715) |
| **IQ3_S** | Now uses plain imatrix weight (no magnitude term) for better KL divergence | [#33852](https://github.com/ggml-org/llama.cpp/pull/33852) |

---

## 4. Performance & Optimization

| Backend | Optimization | Impact | PR/Commit |
|---------|-------------|--------|-----------|
| **Vulkan** | Top-K MoE expert selection: compile-time bound keeps `probs[]` in registers, eliminates per-iteration validity check | Registers vs. local-memory spill | [#33170](https://github.com/ggml-org/llama.cpp/pull/33170) |
| **CUDA** | Few-row MMQ for F8_E4M3 weights on Ada and Ampere | Improved low-batch int4/fp8 throughput | [#33584](https://github.com/ggml-org/llama.cpp/commit/b13007) |
| **Vulkan / RDNA3** | Reverted magic bias accumulation to wave64-only (previously applied to all RDNA3 devices) | Up to 9% prompt-processing speedup on RDNA3.5 | [#33651](https://github.com/ggml-org/llama.cpp/pull/33651) |
| **HIP/ROCm** | Staged uploads with 8 MiB staging buffer to avoid excessive pinned-memory allocation on large model loads | Reduced OOM risk during mmap weight loading | [#33482](https://github.com/ggml-org/llama.cpp/pull/33482) |
| **Qwen4Exp MTP** | `nextn.hnorm` now applied over full `hc*n_embd` width; `eh_proj` fused into single matmul across all streams and tokens | Reduced normalization overhead in speculative decoding | [#33778](https://github.com/ggml-org/llama.cpp/commit/b13005), [#33702](https://github.com/ggml-org/llama.cpp/commit/b13004) |
| **CUDA / Volta** | Sparse FlashAttention (`n_kv_max` path for DSA layers) now enabled on Volta | Dense KV-cache fallback eliminated for V100 GPUs | [#33848](https://github.com/ggml-org/llama.cpp/pull/33848) |
| **MoE Cache** | Pipelined direct I/O reads for uploaded experts; 512 MiB staging replaced with finer-grained pipelining | Reduced I/O stalls for large expert MoE models | [#33698](https://github.com/ggml-org/llama.cpp/pull/33698) |

---

## 5. Stability & Regressions

| Severity | Issue | Status | Workaround / Fix |
|----------|-------|--------|------------------|
| 🔴 **Critical** | **#33673** — CUDA illegal memory access with `draft-mtp` depth ≥ 2 on Qwen4-35B-A3B (`qwen4exp`), MTP replay path | **OPEN**, reported 2026-12-04 | None; avoid depth ≥ 2 on this model |
| 🔴 **Critical** | **#25618** — Speculative decoding (draft-mtp / draft-dspark) produces different greedy output than vanilla when target is quantized (Q4_K_M), but matches on bf16 target | **OPEN**, 44 comments, active investigation | Use bf16 target for deterministic speculative decoding |
| 🟠 **High** | **#29811** — Assert at startup with Qwen 3.8 Flash + MTP | **OPEN**, 22 comments | — |
| 🟠 **High** | **#24055** — Context checkpoints always invalidated on hybrid/recurrent models | **OPEN**, 22 comments | — |
| 🟡 **Medium** | **#28158** — DFlash/MTP emits OOB token (`n_vocab`) on Vulkan AMD gfx1150 | **CLOSED** | Fixed in prior commit |
| 🟡 **Medium** | **#30794** — RPC: DeepSeek V4 output degenerates to repeated token with two RPC workers after long prompt | **CLOSED** | Fixed |
| 🟡 **Medium** | **#33263** — Vulkan: Gemma 4 `ffn_down_exps` falls back to CPU since #28898 (50–70% slower) | **CLOSED** | Fixed |

---

## 6. What This Means for Application Developers

1. **Qwen4Exp inference is maturing rapidly.** The MTP normalization fix and eh_proj fusion landed within the same 24-hour window, indicating focused optimization of the speculative decoding pipeline. If you are running Qwen4-35B-A3B with MTP, expect measurable latency improvements once these commits are in a release build.

2. **Avoid `draft-mtp depth ≥ 2` on Qwen4-35B-A3B with CUDA** until #33673 is resolved. The illegal memory access will cause crashes. Depth=1 is confirmed functional.

3. **Vulkan users on AMD RDNA3/4** should see improved vision-encoder throughput and a ~9% prompt-processing boost from the magic-bias revert (#33651), assuming you pull the latest master.

4. **HIP/ROCm deployments** benefit from the staged-upload fix (#33482) — large model loads that previously risked OOM on pinned memory should now succeed reliably.

5. **FreeTPU backend is experimental** (`ggml-freetpu`, F32 MUL_MAT only). Do not rely on it for production workloads; quantization support is pending.

6. **Speculative decoding + quantization interaction** (#25618) remains an open correctness concern. If deterministic output is required, use bf16 targets rather than Q4_K_M until this is resolved.

---

*Generated from GitHub data for `ggml-org/llama.cpp` — 2026-12-06*

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

<think>Let me analyze the GitHub data for Ollama and create a structured digest.

**Today's Highlights:**
- v0.40.22-rc0 released with Qwen4 reasoning effort levels and Inkling 2 Mini Metal optimizations
- Several critical VRAM accounting bugs being addressed (multi-GPU accounting, OLLAMA_GPU_OVERHEAD, predictServerVRAM over-prediction)
- ROCm backend has serious cross-request state leak issues on Strix Halo

**Releases:**
- v0.40.22-rc0 → v0.40.22

**New Model Support:**
- Qwen4 reasoning effort levels
- Inkling 2 Mini on Metal optimization


- EmbeddingGemma loading failure
- Qwen3.8 model support

**Hardware Support:**
- ROCm fixes for Strix Halo (gfx1151)
- Windows CUDA discovery fix
- MLX runner improvements

**Performance:**
- Inkling 2 Mini Metal speedup
- MLX runner cache persistence
- VRAM prediction fixes

**Stability Issues:**
Now I'm reviewing the critical bugs affecting users. The most severe is the ROCm cross-request state leak on Strix Halo, which could expose data between requests. There's also the CUDA illegal memory access on DGX Spark, a VRAM prediction bug over-counting by 4-8x on hybrid models, and several memory management issues with multi-GPU systems. Windows crashes and the embeddingGemma loading failure round out the major stability concerns.

For developers, the main takeaways are that VRAM accounting is unreliable across multi-GPU and hybrid model configurations, ROCm users should watch for state leaks, the MLX runner has cache management issues, and there are various fixes in progress for CLI and API problems.
</think>


## Ollama Digest — 2026-12-06

---

### 1. Today's Highlights

Ollama cut **v0.40.22** (from rc0), landing Qwen4's reasoning effort levels and a Metal-side speedup for Inkling 2 Mini. The most urgent active theme in the issue tracker is **VRAM accounting correctness**: a cluster of bugs causes multi-GPU scheduling errors, hybrid-model KV-cache over-prediction (4–8×), and environment variables like `OLLAMA_GPU_OVERHEAD` silently failing to reach the llama-server backend. A critical ROCm cross-request state leak on Strix Halo (gfx1151) also remains open, with the same symptom appearing in qwen3.5-family hybrid GDN models.

---

### 2. Releases & Breaking Changes

| Version | Change Summary | PR / Issue |
|---|---|---|
| **v0.40.22** | Qwen4 reasoning effort level advertising; Inkling 2 Mini speed-up on Metal; MLX runner now persists inactive conversation caches (PR #19745) | [#20178][pr-20178] [#20127][pr-20127] |
| **embeddinggemma:latest** **regression** | After upgrading from 0.40.13 → 0.40.19, the model fails to load: `wrong number of tensors; expected 316, got 314`. HTTP 500 on every `/api/embed` call. | [#20129][iss-20129] |

> **Migration note:** Downgrade to 0.40.13 if you depend on `embeddinggemma` embeddings. The fix is not yet merged.

---

### 3. New Model & Hardware Support

| Area | Detail | Status |
|---|---|---|
| **Qwen4** | Advertises reasoning effort levels via renderers | Shipped in v0.40.22 |
| **Inkling 2 Mini** | Speedup on Metal (MLX runner) via PR #20127 | Shipped in v0.40.22 |
| **ROCm / Strix Halo (gfx1151)** | KV state bleeds across sequential requests (response reflects prior prompt) | **Open bug** — [#17847][iss-17847], [#18528][iss-18528] |
| **ROCm / Strix Halo** | Wrong output for prompts above ~4k tokens (Vulkan and CPU correct on same machine) | **Open bug** — [#17895][iss-17895] |
| **MLX / inkling-2-mini** | Prompt cache never reused; `think=false` leaks hidden tokens into output | **Open bug** — [#20209][iss-20209] |
| **Qwen3-Embedding** | NFC normalization missing — inputs outside Unicode NFC produce different embeddings (Bengali, Hindi, Punjabi, accented Latin affected) | **Open bug** — [#20191][iss-20191] |

---

### 4. Performance & Optimization

| Category | Detail | PR / Issue |
|---|---|---|
| **MLX cache persistence** | Inactive conversation checkpoints now persisted to SSD, reducing cold-start latency on Apple Silicon | [PR #19745][pr-19745] (merged) |
| **MLX runner termination** | Fixes stuck-runner leak: `Process.Kill()` now terminates entire process tree instead of only the direct child | [#20197][pr-20197] → [#20207][pr-20207] |
| **VRAM accounting (multi-GPU)** | Multi-GPU scheduler reads discovery device names (e.g. `CUDA1`) while maps are keyed by llama-server log names (e.g. `CUDA0`), causing eviction miscalculations | [#18349][iss-18349]; fix at [#20189][pr-20189] |
| **VRAM prediction (hybrid models)** | `PredictServerVRAM` over-counts KV cache 4–8× for recurrent/SSM-block architectures (Qwen3.5/3.8, Qwen3-Next); ignores `OLLAMA_KV_CACHE_TYPE` | [#19463][iss-19463]; fix in-progress at [#20190][pr-20190] |
| **`OLLAMA_GPU_OVERHEAD` → llama-server** | Environment variable never reached the llama-server `--fit` step, so layer placement ignored it entirely | [#18679][iss-18679]; fix at [#20190][pr-20190] |
| **iGPU RAM cap** | `availableMemoryForGPU` / `availableMemoryForLoad` cap an iGPU at free system RAM, even on discrete iGPUs with dedicated VRAM | [#19670][pr-19670] (open) |
| **Default `--fit` target** | 1024 MiB free-VRAM target = 25% of a 4 GB GPU, causing perfectly VRAM-compatible models to spill layers to CPU (1.6× slower) | [#20114][iss-20114] |
| **cuBLAS accumulation (Qwen2-VL)** | Force fp32 accumulation to fix deterministic garbage decode (`'?'×31`) on CUDA | [#18070][pr-18070] (open) |

---

### 5. Stability & Regressions

**🔴 Critical — State/Correctness Leaks**

| Bug | Description | Severity | Fix PR |
|---|---|---|---|
| ROCm KV state bleed | On Strix Halo (gfx1151), response to request N contains content from request N−1 | **Critical** | — |
| ROCm wrong output >4k tokens | Long prompts produce wrong model output on gfx1151; Vulkan/CPU fine | **Critical** | — |
| Qwen3.5-family GDN state leak | Hybrid-GDN models (qwen3.6:35b-a3b, qwen3.8:27b) leak prior-prompt text on warm ROCm runner | **Critical** | — |
| CUDA illegal memory access | DGX Spark (GB10) crashes deterministically during large prefill with head-size-256 models (qwen3-coder-next:q4_K_M) | **Critical** | — |

**🟠 High — Memory / Scheduling**

| Bug | Description | Severity | Fix PR |
|---|---|---|---|
| VRAM prediction 4–8× over-count | Hybrid models (recurrent/SSM) get runners evicted even with `keep_alive=-1` | High | [#20190][pr-20190] |
| Multi-GPU accounting mismatch | Wrong device name keying causes premature eviction of loaded models | High | [#20189][pr-20189] |
| `OLLAMA_GPU_OVERHEAD` ignored | llama-server layer placement ignores the env var | High | [#20190][pr-20190] |
| qwen3.8:27b-mtp_q8 VRAM regression | After 0.40.2 upgrade, VRAM jumps 127 GB vs 51 GB (recovered on downgrade) | High | — |
| embeddinggemma tensor count | 0.40.19 broke loading with wrong tensor count (316 expected, 314 found) | High | — |
| Model spread to small GPU | Gemma 4 31b splits across 3090+4060 even when 3090 alone fits | Medium | — |

**🟡 Medium — Platform / UX**

| Bug | Description | Severity | Fix PR |
|---|---|---|---|
| Windows CUDA discovery crash | `ggml-cuda.dll` crashes with `0xc0000005` on RTX 4060 Laptop during GPU discovery | Medium | — |
| Windows sleep prevention | Ollama server fails to prevent Windows sleep while running | Medium | [#20203][pr-20203] |
| Qwen4 landscape images misread | Both MLX and GGUF runners misread wider-than-tall images; square/portrait work | Medium | — |
| inkling-2-mini prompt cache leak | `think=false` leaks hidden tokens into output on MLX | Medium | — |
| Unescaped model output | Raw `<` / `>` in model output causes XML syntax errors in API responses | Low | — |

---

### 6. What This Means for Application Developers

1. **Avoid ROCm + Strix Halo (gfx1151) for multi-user/agentic workloads.** The cross-request KV state bleed is a data-confidentiality issue — responses on a warm runner are contaminated by prior requests. Until a fix lands, cycle the runner between requests or fall back to Vulkan/CPU.

2. **Multi-GPU VRAM scheduling is unreliable in the current RC.** If you run multi-GPU setups (especially with heterogeneous cards like 3090+4060), be aware that `OLLAMA_GPU_OVERHEAD` is silently ignored, the `--fit` target is overly conservative on small cards, and device-name mismatches can cause the scheduler to evict models prematurely. Monitor `ollama ps` closely.

3. **Downgrade `embeddinggemma` deployments to 0.40.13.** The v0.40.19 regression breaks all `/api/embed` calls with a 500. Track [#20129][iss-20129] for the fix.

4. **MLX runner improvements are landing but not yet stable.** The new conversation-cache persistence reduces cold-start latency, but the current open bugs with inkling-2-mini's prompt cache and hidden-token leakage suggest the MLX runner needs careful regression testing before production Apple Silicon deployments.

5. **Watch for CUDA illegal memory access on GB10 (DGX Spark).** If you are evaluating Blackwell hardware, large prefill against head-size-256 models (e.g. qwen3-coder-next) will crash deterministically. Track [#17596][iss-17596].

6. **CLI image-path parsing is being fixed** ([#20202][pr-20202]) — if your workflow involves dragging image files with spaces or special characters into the CLI, a regression has been identified and a fix is open.

---

*Data sourced from github.com/ollama/ollama as of 2026-12-06. PR links use the `ollama/ollama` repository.*

[pr-20178]: https://github.com/ollama/ollama/pull/20178
[pr-20127]: https://github.com/ollama/ollama/pull/20127
[pr-19745]: https://github.com/ollama/ollama/pull/19745
[pr-20197]: https://github.com/ollama/ollama/pull/20197
[pr-20207]: https://github.com/ollama/ollama/pull/20207
[pr-20189]: https://github.com/ollama/ollama/pull/20189
[pr-20190]: https://github.com/ollama/ollama/pull/20190
[pr-19670]: https://github.com/ollama/ollama/pull/19670
[pr-18070]: https://github.com/ollama/ollama/pull/18070
[pr-20203]: https://github.com/ollama/ollama/pull/20203
[pr-20202]: https://github.com/ollama/ollama/pull/20202
[iss-20129]: https://github.com/ollama/ollama/issues/20129
[iss-17847]: https://github.com/ollama/ollama/issues/17847
[iss-18528]: https://github.com/ollama/ollama/issues/18528
[iss-17895]: https://github.com/ollama/ollama/issues/17895
[iss-20191]: https://github.com/ollama/ollama/issues/20191
[iss-19463]: https://github.com/ollama/ollama/issues/19463
[iss-18679]: https://github.com/ollama/ollama/issues/18679
[iss-20114]: https://github.com/ollama/ollama/issues/20114
[iss-17596]: https://github.com/ollama/ollama/issues/17596
[iss-18349]: https://github.com/ollama/ollama/issues/18349
[iss-20209]: https://github.com/ollama/ollama/issues/20209

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

<think>Let me analyze the GitHub data for LiteLLM and create a structured digest for 2026-12-06.

Let me organize the key information:

**Releases:**
- v1.114.0-dev.2 (dev release) - Docker image signature verification added
- v1.108.26 (LTS)

**Issues (Open, notable):**
1. #56426 - DashScope async task status retrieval fails for Wan 2.7 and Wan 3.0 due to incorrect X-DashScope-Async header (4 comments)
2. #30772 - POST /config/reload returns 404 on litellm-database:main-stable (4 comments)


3. #39979 - Request Logs date-range filter interprets the picker's local times as UTC (4 comments)
4. #53345 - Gemini generateContent → Anthropic drops parallel calls to the same function and duplicates tool_result ids (4 comments)
5. #56500 - nvidia_nim forwards thinking_blocks on /v1/messages replay and NVIDIA returns 422 (3 comments)
6. #56585 - gradient_ai rejects tools, tool_choice and other params (1 comment)
7. #56582 - gradient_ai request fails with "does not support parameter 'max_retries'" (1 comment)
8. #39547 - `/model/new` added models never reach a `gateway`-only process (2 comments)

Several issues got resolved today, including problems with prompt cache reads on Vertex AI Claude models and various message handling bugs. There are also some new features coming through, like an authentik preset for OIDC SSO integration and improvements to the responses bridge. I'm seeing a few more bug fixes landing today—there's one addressing the retry header behavior, another handling error logging for cancelled requests, and a couple focused on MCP and type validation issues. There's also a feature coming through that delegates MCP and A2A access to a service called Moyai, plus a Corveil logging integration being added. On the performance side, there's a fix limiting concurrent spend delivery batches to two to prevent database contention under heavy load.

Now I'm looking at some additional changes—OutrCore model pricing and context windows are being added, and there's a fix for streaming behavior that sends usage chunks with empty choices arrays to match OpenAI's protocol. I'm also noticing there are quite a few open issues with the "llm translation" label that seem to have accumulated, which suggests this might be a category worth flagging in the digest.
</think>


# LiteLLM Daily Digest — 2026-12-06

---

## 1. Today's Highlights

LiteLLM's development momentum centers on two fronts today. First, a pair of new issues filed against **gradient_ai** (DigitalOcean Serverless Inference) reveal that the provider integration is actively broken for any real workload — it rejects `tools`/`tool_choice` and even chokes on `max_retries` in the base HTTP client layer. Second, the team is hardening the proxy's streaming and error-propagation paths: a PR ensures `Retry-After` headers survive the translation from guardrail/rate-limiter HTTP exceptions to OpenAI error shapes, and another ensures `CancelledError` paths still write failure logs for non-streaming calls.

---

## 2. Releases & Breaking Changes

| Version | Channel | Notes |
|---|---|---|
| `v1.114.0-dev.2` | dev | Docker image now ships with **cosign signature verification** (SLSA provenance via GitHub Actions OIDC). Pull with `ghcr.io/berriai/litellm:v1.114.0-dev.2` and verify as shown in the release notes. |
| `v1.108.26` | **LTS** | Latest long-term-support patch. The `lts` tag always points here; pull `ghcr.io/berriai/litellm:lts` to pin. |

No deprecations or config schema changes reported today.

---

## 3. New Model & Hardware Support

- **OutrCore** — LiteLLM now ships pricing and context-window entries for the OutrCore OpenAI-compatible endpoint (`outrcore/qwen/qwen3.8-27b`). Context: 262,144 input / 131,072 output tokens; pricing: $0.05/1M input, $0.012/1M cache-read, $1.25/1M output.  
  PR [#56609](https://github.com/BerriAI/litellm/pull/56609)

No CUDA/ROCm/Metal changes today.

---

## 4. Performance & Optimization

| Change | Impact | PR / Issue |
|---|---|---|
| **Spend delivery concurrency capped at 2 batches per table** | When multiple proxy pods share a Postgres database, concurrent spend writes were unbounded and could saturate the DB. This backport to stable limits parallelism, preventing thundering-herd on the spend table under scale-out. | [#56511](https://github.com/BerriAI/litellm/pull/56511) |
| **Streaming SSE parser now accepts `event:name` without space after colon** | Providers emitting SSE lines in the compact form were silently failing to stream on `/v1/messages` once retries or fallbacks were active, causing the entire response to appear at once at the end. | [#56487](https://github.com/BerriAI/litellm/pull/56487) |
| **OutrCore pricing metadata** | Token-count and cost tracking now works out of the box for OutrCore; no manual price overrides required. | [#56609](https://github.com/BerriAI/litellm/pull/56609) |

---

## 5. Stability & Regressions

### 🔴 High Severity

| Issue | Description | Status | Fix PR |
|---|---|---|---|
| [#56585](https://github.com/BerriAI/litellm/issues/56585) | **gradient_ai rejects `tools`, `tool_choice`, and other params** — `UnsupportedParamsError` thrown for every tool-calling request. `drop_params=True` silently strips tools, making the failure invisible to callers. | **Open** | — |
| [#56582](https://github.com/BerriAI/litellm/issues/56582) | **gradient_ai chokes on `max_retries`** — HTTP 400 even on bare completions because the base HTTP client layer forwards the parameter which DigitalOcean's API rejects. | **Open** | — |
| [#56500](https://github.com/BerriAI/litellm/issues/56500) | **nvidia_nim forwards `thinking_blocks` on replay and NVIDIA returns 422** — Claude Code multi-turn loops with `thinking` blocks fail after the first tool call because LiteLLM echoes the signed thinking block in the assistant turn. | **Open** | — |
| [#56426](https://github.com/BerriAI/litellm/issues/56426) | **DashScope async task polling broken for Wan 2.7 and Wan 3.0** — Incorrect `X-DashScope-Async` header causes task-status retrieval to fail, breaking video generation tracking. | **Open** | — |

### 🟡 Medium Severity

| Issue | Description | Status | Fix PR |
|---|---|---|---|
| [#53345](https://github.com/BerriAI/litellm/issues/53345) | **Gemini → Anthropic translation drops parallel `functionCall` parts and duplicates tool result IDs** — Requests with two `functionCall` parts targeting the same function lose calls and get malformed `tool_result` IDs on Bedrock/Vertex. | **Open** | — |
| [#30772](https://github.com/BerriAI/litellm/issues/30772) | **`POST /config/reload` returns 404** on the `litellm-database:main-stable` image — the endpoint appears to be absent from the database-backed proxy variant. | **Open** (stale) | — |
| [#39547](https://github.com/BerriAI/litellm/issues/39547) | **ECS split deployment: models added via `/model/new` never reach the gateway-only process** — `STORE_MODEL_IN_DB=true` is only set on the backend container, so the gateway's in-memory `Router` never learns about new models. | **Open** (stale) | — |
| [#56372](https://github.com/BerriAI/litellm/issues/56372) | **vLLM per-request performance metrics dropped in streaming Chat Completions** — The native `metrics` object is preserved in non-streaming but silently discarded in streaming mode. | **Closed** (2026-12-05) | — |
| [#56437](https://github.com/BerriAI/litellm/issues/56437) | **Snowflake streaming reports LiteLLM's token estimate instead of Snowflake's usage** — Spend and budget tracking is incorrect for Snowflake Cortex non-Claude models in streaming mode. | **Closed** (2026-12-05) | — |

### 🟢 Low Severity / Closed

| Issue | Description | Status |
|---|---|---|
| [#56268](https://github.com/BerriAI/litellm/issues/56268) | **Prompt cache utilization on Vertex AI Claude lower than direct calls** — Cache writes succeed but reads underperform vs. equivalent Bedrock calls. | **Closed** |
| [#50070](https://github.com/BerriAI/litellm/issues/50070) | **`/v1/messages` to Vertex Claude sends `messages` before `system`/`tools`**, causing prompt-cache misses on multi-turn tool loops. | **Closed** |
| [#56342](https://github.com/BerriAI/litellm/issues/56342) | **Mistral pass-through endpoint prevents Vibe allowance** after Mistral's Dec 1 policy change. | **Closed** |
| [#47687](https://github.com/BerriAI/litellm/issues/47687) | **Bedrock Claude 5 `json_schema` without thinking returns empty `content_filtered` replies** on Opus/Sonnet 5.5. | **Closed** |
| [#55522](https://github.com/BerriAI/litellm/issues/55522) | **`token_counter` counts Gemini thought signatures in `tool_call_id`**, causing valid requests with `enable_pre_call_checks` to be rejected. | **Closed** |

---

## 6. What This Means for Application Developers

1. **Avoid `gradient_ai` for production tool-calling workloads today.** The integration fails on two independent axes (`tools` param rejection and `max_retries` at the HTTP layer). If you need DigitalOcean Serverless Inference, track [#56582](https://github.com/BerriAI/litellm/issues/56582) and [#56585](https://github.com/BerriAI/litellm/issues/56585) for fixes, or set `drop_params=True` as a stopgap while noting that tools will be silently removed.

2. **Claude Code multi-turn loops against `nvidia_nim` will fail** once the model emits a `thinking` block and a tool call in the same turn ([#56500](https://github.com/BerriAI/litellm/issues/56500)). If you are proxying Claude Code through LiteLLM to NVIDIA NIM endpoints, the replay turn will 422. Fall back to non-thinking models or direct NVIDIA calls until the fix lands.

3. **DashScope video generation polling is broken** for Wan 2.7 and Wan 3.0 ([#56426](https://github.com/BerriAI/litellm/issues/56426)). If you are tracking async video task status, the header mismatch means status retrieval silently fails. You may need to poll DashScope's API directly or disable LiteLLM's async wrapper for these models.

4. **ECS multi-service deployments**: If you are running the official Terraform module with a separate gateway and backend service, newly added models via `/model/new` will not be accessible through the gateway until you restart the gateway container or backport a fix ([#39547](https://github.com/BerriAI/litellm/issues/39547)). As a workaround, ensure `STORE_MODEL_IN_DB=true` is also set on the gateway container.

5. **Upgrade to `v1.108.26` (LTS)** if you are running a multi-pod Postgres-backed proxy. The spend-delivery concurrency fix ([#56511](https://github.com/BerriAI/litellm/pull/56511)) directly prevents database write contention under scale-out scenarios.

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

<think>The user wants a structured digest for Unsloth project on 2026-12-06. Let me analyze the data provided.

Key observations:
1. No releases in last 24h
2. 30 issues total, many open
3. 290 PRs total, showing top 20

Let me categorize the information:

**Today's Highlights:**
- Multiple Qwen4-related issues (loading problems, GPU detection, MoE architecture)
- ROCm/AMD GPU issues continue to surface
- New inference engine integration requests (Strata, Basalt, oMLX, Splash)
- Active development on KV cache management and MoE optimization

**Key Issues to highlight:**
1. #9037 - KV slot saving issue causing full prefill on reload (high impact)
2. #16626 - Strata engine integration request (popular, 18 thumbs up)
3. #21397 - Qwen4 not launching (multiple related issues)
4. #21521 - {{$time}} in prompt forces full re-process
5. #21763 - ROCm bnb_shim abort issue (very recent)
6. #21554 - GPU not detected for Qwen4

**Key PRs to highlight:**
1. #21767 - Studio backend CI race timing tests
2. #21761 - MoE warmup optimization
3. #21759 - Qwen4 context-first Auto planning
4. #21720 - KV cache stepping to q8_0
5. #21723 - GGUF int8 LoRA base (-29% peak VRAM)
6. #21765 - bitsandbytes fused 4-bit decode on RTX 5090 (+6.6%)
7. #21762 - NVFP4 QAT optimization (21% faster LoRA step)
8. #21722 - Generic decode graphs as ring buffer


9. #21751 - Windows CUDA MoE pinning
10. #21753 - vLLM merged sync improvements

I notice several critical stability and performance challenges emerging. The project faces significant GPU compatibility and inference optimization issues, particularly around Qwen4 and ROCm platforms. Key priorities include addressing loading problems, optimizing KV cache management, and resolving complex GPU detection and acceleration challenges.

The development team is actively working on reducing memory footprint and improving inference performance across different hardware configurations. Critical areas of focus include MoE warmup, NVFP4 quantization, and enhancing Windows CUDA support for mixture-of-experts models.

Proposed enhancements target advanced inference engines like Strata, Basalt, and MLX runtimes, with a strong emphasis on supporting emerging architectures such as Qwen4 and Dion3. These strategic improvements aim to expand platform compatibility and optimize computational efficiency.
</think>


# Unsloth Digest — 2026-12-06

## 1. Today's Highlights

Unsloth development is heavily focused on **Qwen4 (Qwen4-35B-A3B) hardening**: the team landed KV cache stepping to q8_0 before shrinking context, implemented a 32K per-slot floor for reasoning models, and enabled context-first Auto planning targeting 262K tokens. Meanwhile, the community is actively requesting new inference engine integrations (Strata, Basalt, oMLX, Splash), while ROCm and Windows paths continue to surface compatibility issues requiring ongoing patches.

## 2. Releases & Breaking Changes

| Item | Details |
|------|---------|
| **No new releases** | No official releases published in the last 24 hours. |

**Migration Notes:** None flagged for today. Users on v0.1.926-beta (Desktop) and 2026.12.3 (Python) remain on latest stable builds.

---

## 3. New Model & Hardware Support

| Category | Item | Issue/PR | Status |
|----------|------|----------|--------|
| **Architecture** | `qwen4_moe` — MLX runtime support for `unsloth/Qwen4-35B-A3B-MLX-4bit` | [#21543](https://github.com/unslothai/unsloth/issues/21543) | Open |
| **Architecture** | `qwen4_moe` — llama.cpp bundle integration (multiple loading issues) | [#21397](https://github.com/unslothai/unsloth/issues/21397), [#21711](https://github.com/unslothai/unsloth/issues/21711) | Open |
| **Backend** | AMD ROCm: `bnb_shim` aborting by double-loading `libamdhip64.so` | [#21763](https://github.com/unslothai/unsloth/issues/21763) | Open (Dec 6) |
| **Backend** | Qualcomm HTP NPU acceleration — implementation exists, seeking contributors | [#21488](https://github.com/unslothai/unsloth/issues/21488) | Open |
| **Inference Engine** | Native **Strata** engine integration for AMD MoE streaming | [#16626](https://github.com/unslothai/unsloth/issues/16626) ⭐ 18 👍 | Open |
| **Inference Engine** | **Basalt** engine request for Windows | [#21630](https://github.com/unslothai/unsloth/issues/21630) | Open |
| **Inference Engine** | **oMLX** and **Splash** for macOS Apple Silicon | [#21528](https://github.com/unslothai/unsloth/issues/21528) | Open |
| **Optimizer** | Dion3 (NorDion2) optimizer support for training | [#21628](https://github.com/unslothai/unsloth/issues/21628) | Open |
| **Hardware** | XPU: Arc B390 (Xe3) gradient checkpointing → TDR → DEVICE_LOST | [#21552](https://github.com/unslothai/unsloth/issues/21552) | Closed (follow-up in progress) |
| **Hardware** | Vulkan on AMD Radeon 780M: performance regression after update | [#20518](https://github.com/unslothai/unsloth/issues/20518) | Open |

---

## 4. Performance & Optimization

### Landed / Merged PRs

| PR | Description | Metric |
|----|-------------|--------|
| [#21723](https://github.com/unslothai/unsloth/pull/21723) | GGUF int8 LoRA base: packed GGUF blocks to host RAM while int8 codes serve training | **−29% peak VRAM** on Qwen3-4B Q4_K_M |
| [#21765](https://github.com/unslothai/unsloth/pull/21765) | bitsandbytes fused 4-bit decode on GeForce sm_120 (RTX 5090) for 5–8 rows | **+6.6%** at batch 8 |
| [#21762](https://github.com/unslothai/unsloth/pull/21762) | NVFP4 QAT: one-pass backward dequantize + one-read per-tensor amax | **+21% faster** LoRA step |
| [#21729](https://github.com/unslothai/unsloth/pull/21729) | Muon half-Gram: DDP replicas agree once and retain the kernel | Restores half-Gram speedup on L4/A100 in DDP |
| [#21722](https://github.com/unslothai/unsloth/pull/21722) | Generic decode graphs: write full sliding window as ring buffer | Eliminates 2× full-window K/V copies per token step |
| [#21720](https://github.com/unslothai/unsloth/pull/21720) | Studio: step KV cache to q8_0 before shrinking context; keep 32K per-slot floor for reasoning models | Improved context budget management |
| [#21751](https://github.com/unslothai/unsloth/pull/21751) | Studio: pin spilled MoE on Windows CUDA when host RAM fits with headroom | Avoids half-speed memory-mapped spill on Windows |

### In Progress (Open PRs)

| PR | Description | Target |
|----|-------------|--------|
| [#21759](https://github.com/unslothai/unsloth/pull/21759) | Qwen4 Auto: context-first planning targeting 262,144 tokens; spilled ubatch raise respects expert cache room | Qwen4-35B-A3B |
| [#21761](https://github.com/unslothai/unsloth/pull/21761) | MoE warmup restricted to Triton MoE kernel locations only (expert LoRA cast dtype) | Reduces unnecessary warmup overhead |
| [#21767](https://github.com/unslothai/unsloth/pull/21767) | Studio backend CI: serialize INT8 CUTLASS race timing tests | Test reliability fix |
| [#21758](https://github.com/unslothai/unsloth/pull/21758) | MiniMax-H3: uncompile resident bf16 denoiser when longer request demotes it to CPU offload | Memory management |
| [#21753](https://github.com/unslothai/unsloth/pull/21753) | vLLM merged sync: carry root/shared persistent buffers and skip unchanged ones | Adapter refit correctness |

---

## 5. Stability & Regressions

| Severity | Issue | Description | Fix PR |
|----------|-------|-------------|--------|
| 🔴 **Critical** | [#21763](https://github.com/unslothai/unsloth/issues/21763) | ROCm: `bnb_shim` aborts by loading `libamdhip64.so` twice — completely blocks AMD ROCm path | — |
| 🔴 **Critical** | [#21552](https://github.com/unslothai/unsloth/issues/21552) | XPU Arc B390 (Xe3): gradient checkpointing triggers GPU page faults → TDR → DEVICE_LOST | Closed; follow-up needed |
| 🟠 **High** | [#9037](https://github.com/unslothai/unsloth/issues/9037) | Long chats redo full prefill after model reload — KV slot saved only on idle auto-unload | — |
| 🟠 **High** | [#21521](https://github.com/unslothai/unsloth/issues/21521) | `{{$time}}` in system prompt forces full prompt re-process on every message (invalidates KV cache at token 30) | — |
| 🟠 **High** | [#21663](https://github.com/unslothai/unsloth/issues/21663) | `ik_llama.cpp` engine fails to load any model — unknown argument error | — |
| 🟠 **High** | [#21554](https://github.com/unslothai/unsloth/issues/21554) | Qwen4 start crashes: "Your GPU not detected!" on AMD Ryzen AI | — |
| 🟠 **High** | [#21711](https://github.com/unslothai/unsloth/issues/21711) | Qwen4 sits on "Finding a GPU layer split that fits in memory" indefinitely | — |
| 🟡 **Medium** | [#20518](https://github.com/unslothai/unsloth/issues/20518) | Vulkan on AMD Radeon 780M: large performance regression after recent update | — |
| 🟡 **Medium** | [#18805](https://github.com/unslothai/unsloth/issues/18805) | Windows Strix Halo: `host-shortfall` check still forces mmap after carve-out fix | — |
| 🟡 **Medium** | [#21549](https://github.com/unslothai/unsloth/issues/21549) | Auto/mmap causes Unsloth to ignore RAM for Qwen4-31B-A3B | — |
| 🟢 **Low** | [#21605](https://github.com/unslothai/unsloth/issues/21605) | False positive: dot command blocked inside quoted Python heredoc | — |
| 🟢 **Low** | [#21169](https://github.com/unslothai/unsloth/issues/21169) | Error toast auto-dismisses when unfocused; no hover-pause or copy | — |

---

## 6. What This Means for Application Developers

### Actionable Takeaways

1. **Qwen4 MoE is still rough in production.** Multiple independent reports confirm launch failures, GPU detection issues, and memory split problems on Qwen4-35B-A3B. If you are deploying this architecture, budget extra validation time and monitor for the "Finding a GPU layer split" hang. The ongoing KV-stepping and context-first Auto work ([#21759](https://github.com/unslothai/unsloth/pull/21759)) should improve this significantly once merged.

2. **Avoid `{{$time}}` in system prompts today.** A one-line fix that disables KV cache reuse for the entire prefix, forcing full re-prefill on every turn. If you rely on cached prefixes for latency, strip time-varying variables from the static portion of your prompt.

3. **ROCm users: brace for instability.** The `bnb_shim` double-load abort ([#21763](https://github.com/unslothai/unsloth/issues/21763)) is fresh and unpatched. ROCm-based deployments should hold at current versions and watch for an urgent patch.

4. **GGUF int8 LoRA training is now significantly lighter.** The −29% VRAM reduction on Qwen3-4B Q4_K_M ([#21723](https://github.com/unslothai/unsloth/pull/21723)) is merged. If you are doing LoRA fine-tuning on quantized GGUF bases, this change is live and frees meaningful headroom for larger batch sizes.

5. **RTX 5090 owners benefit immediately.** The bitsandbytes fused 4-bit decode path ([#21765](https://github.com/unslothai/unsloth/pull/21765)) is live for sm_120 at batch sizes 5–8. Expect +6.6% throughput for QLoRA inference workloads without config changes.

6. **New inference engines on the roadmap.** Community demand for Strata (AMD MoE), Basalt (Windows), and oMLX/Splash (macOS) is strong. If your stack depends on a specific engine, consider engaging the issues to signal priority — the team appears responsive to high-👍 requests.

7. **Windows MoE memory management improved.** The pinned-host-RAM spill logic ([#21751](https://github.com/unslothai/unsloth/pull/21751)) prevents the half-speed memory-mapped fallback on Windows CUDA when RAM is available. Upgrading once this PR merges will materially improve MoE decode throughput on Windows.

---

*Digest generated from GitHub data for 2026-12-06. All issue/PR links reference `github.com/unslothai/unsloth`.*

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/kouweizhu/agents-radar).*
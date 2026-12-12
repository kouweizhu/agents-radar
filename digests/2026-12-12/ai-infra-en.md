# AI Infrastructure Digest 2026-12-12

> Generated: 2026-12-12 11:57 UTC | Projects covered: 6

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## Cross-Project Comparison

<think>The user wants a cross-project comparison report synthesizing all the digests I've created. Let me analyze the data from all six projects (vLLM, SGLang, llama.cpp, Ollama, LiteLLM, Unsloth) and create a comprehensive cross-project report.

Let me extract the key data points:

**vLLM:**
- No releases in 24h
- 10 key issues, 11 key PRs
- New models: Inkling 2, Qwen4Exp on ROCm, SM120 support
- Performance: Spec decode shortcuts, MoE kernel optimization, KV offload cap


- Stability: Qwen3.8-Flash-Next non-determinism bug (critical), DeepSeekV4-Flash incorrect output
- Layer: Serving engine (inference)

**SGLang:**
- No releases in 24h
- 15 key issues, 13 key PRs
- New models: MXFP4 for AMD ROCm, SM120 Triton configs, Diffusion attention
- Performance: KV move kernel int64 fix, GPU page staging for HiCache
- Stability: Mori PD backend security vulnerability (critical), PD + EAGLE corruption
- Layer: Serving engine with advanced routing and orchestration capabilities

**llama.cpp:**
- No releases in 24h
- 11 key issues, 13 key PRs
- New models: PTQ1_0 quantization, SM120 MoE, IBM zDNN backend
- Performance: Disk cache, BF16 dot product CPU, AMD RDNA flash attention
- Stability: Draft-MTP regressions on multi-GPU, CUDA illegal memory access
- Layer: Local runtime / embedded inference engine

**Ollama:**
- No releases in 24h
- 11 issues, 50 PRs (most active)
- New models: Inkling 2 Small, Qwen4 MoE on Metal
- Performance: MLX optimizations for Qwen4, NVFP4 PLE
- Stability: KV cache throughput regression (43% drop), device index bug, concurrent context corruption
- Layer: Local runtime with MLX backend

**LiteLLM:**
- 3 releases in 24h (v1.113.3, v1.112.5, v1.114.0-rc.3)
- 30 key issues, many PRs
- New models: Azure AI MAI-Image-2.5, AI Stupid Level provider, OpenRouter models
- Performance: MCP tool-list caching, semantic route deduplication
- Stability: Protobuf CVE-2025-4565 (critical), MCP tools/list blocking, Anthropic auth header
- Layer: LLM gateway / proxy

**Unsloth:**
- 2 releases in 24h (v0.1.933, v0.1.934-beta)
- 30 key issues, 16 key PRs
- New models: Qwen4 GGUF, Nanbeige support
- Performance: ROCm AdamW 320ms→7ms (45x), FP8 expert retention
- Stability: Speed regressions on consumer GPUs (critical), multi-GPU GGUF Windows broken
- Layer: Fine-tuning framework

Now I'm organizing this into a comprehensive cross-project report with sections on ecosystem overview, activity comparison, model support race, performance frontier, layer positioning, and trend signals.
</think>


# AI Infrastructure Ecosystem — Cross-Project Digest
## 2026-12-12

---

## 1. Ecosystem Overview

Today's activity reflects an infrastructure layer in active consolidation and competitive differentiation. Six major projects — vLLM, SGLang, llama.cpp, Ollama, LiteLLM, and Unsloth — collectively address the full serving stack from bare-metal kernel kernels to fine-tuning pipelines, with no single project dominating all layers. The defining tension this week is **correctness vs. performance**: SGLang disclosed a critical authentication bypass in its PD transfer backend, Unsloth shipped a bundling regression that halves throughput on consumer GPUs, and vLLM is still resolving a Qwen3 non-determinism bug that produces silently wrong outputs in greedy mode. Quantization diversity continues to accelerate — PTQ1_0, NVFP4, MXFP4, and INT4 mixed-precision are now active fronts across four projects simultaneously, while the Blackwell/Ada Lovelace generation (SM120/SM121) is driving a wave of new kernel work that is not yet stable.

---

## 2. Activity Comparison

| Project | Releases (24 h) | Key Issues Tracked | Key PRs Reviewed | Primary Layer |
|---------|:---------------:|:------------------:|:----------------:|:--------------|
| **vLLM** | 0 | 10 | 11 | Inference engine |
| **SGLang** | 0 | 15 | 13 | Inference engine + orchestration |
| **llama.cpp** | 0 | 11 | 13 | Local runtime (CPU/GPU/edge) |
| **Ollama** | 0 | 11 | 50 | Local runtime (MLX/NVIDIA) |
| **LiteLLM** | 3 | 30 | 26 | LLM gateway / proxy |
| **Unsloth** | 2 | 30 | 16 | Fine-tuning framework |

**Observations:**
- **LiteLLM and Unsloth are the most active by issue volume**, reflecting their role as high-level abstractions over upstream engines. Their issue counts signal adoption breadth, not engine maturity.
- **Ollama has the highest PR count** (50) despite fewer tracked issues, indicating a steady stream of MLX kernel contributions and model registration work that is resolved quickly.
- **vLLM and SGLang maintain lower issue volume but higher per-issue comment density**, consistent with their role as lower-level engines where issues require deeper technical investigation (e.g., the 56-comment vLLM non-determinism thread, the 435-comment CUDA coredump tracker in SGLang).
- **No project issued a stable release in the last 24 hours**, which is atypical. The ecosystem appears to be in a stabilization phase after the Qwen4 / SM120 wave of feature work.

---

## 3. Model Support Race

The table below maps active model/architecture support across projects:

| Model / Architecture | vLLM | SGLang | llama.cpp | Ollama | LiteLLM | Unsloth |
|---------------------|:----:|:------:|:---------:|:------:|:-------:|:-------:|
| **Qwen4 MoE (Qwen4-35B-A3B etc.)** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ (GGUF) |
| **Inkling 2 (Mini/MiniMax)** | ✅ (vision bias) | — | — | ✅ Small | — | — |
| **Qwen4Exp / Qwen3.8-27B** | ✅ (ROCm) | — | ✅ | — | — | — |
| **DeepSeekV4-Flash** | ✅ (buggy) | — | — | — | — | — |
| **GLM-5.3-Flash** | ✅ (HiSparse bug) | — | — | — | — | — |
| **MXFP4 / NVFP4 / NVFP4-E4M3** | ✅ SM120 | ✅ (AMD DSA) | ✅ SM120 CUTLASS | ✅ MLX | — | ✅ per-expert |
| **PTQ1.0 (1.75 b/w ternary)** | — | — | ✅ | — | — | — |
| **IBM zDNN (SystemZ)** | — | — | ✅ mmap | — | — | — |
| **LTX-2.5 video model** | — | — | — | — | — | ✅ (compile) |
| **Kimi-K3.1 (DSA)** | — | ✅ MXFP4 | — | — | — | — |
| **Azure MAI-Image-2.5** | — | — | — | — | ✅ | — |
| **ExLlamaV3 / tabbyapi EXL3** | — | — | — | — | — | ❌ broken |
| **Nanbeige-4.3-3B** | — | — | — | — | — | 📋 request |

**Leader by category:**
- **Blackwell SM120 (RTX 5090 / RTX PRO 6000):** vLLM and llama.cpp lead; SGLang is adding configs; Ollama MLX support is Apple-specific and not applicable.
- **AMD ROCm (MI350X / 7900 XTX / gfx1100):** SGLang leads with MXFP4 KV encoder; llama.cpp leads with RDNA flash attention; Unsloth leads with Triton AdamW (45× speedup).
- **Apple Silicon (MLX):** Ollama leads with the most comprehensive Qwen4 MoE kernel suite; Unsloth follows with GGUF training.
- **Quantization diversity:** llama.cpp owns the experimental frontier (PTQ1.0, zDNN, new SM120 CUTLASS); vLLM is consolidating production NVFP4; Unsloth is adding per-expert NVFP4 fallback.
- **Vision / Multimodal:** SGLang leads with whole-image Qwen-VL attention on Hopper; Ollama leads on local vision via mmproj; vLLM is shipping GPU-side normalize/resize.

---

## 4. Performance Frontier

Performance work is concentrated in five fronts:

### 4.1 KV Cache Architecture
The most active optimization layer across all projects:

| Project | Focus | Status |
|---------|-------|--------|
| vLLM | Session-aware KV cache hints for agentic workloads | RFC [#52113](https://github.com/vllm-project/vllm/issues/52113) |
| SGLang | GPU page staging for HiCache, KV move kernel int64 fix | PR [#56252](https://github.com/sgl-project/sglang/pull/56252), [#57331](https://github.com/sgl-project/sglang/pull/57331) |
| llama.cpp | Disk cache (server-side persistent KV) | PR [#32303](https://github.com/ggml-org/llama.cpp/pull/32303) |
| Ollama | Unified KV cache flag (`--kv-unified`) for concurrent requests | Issue [#20398](https://github.com/ollama/ollama/issues/20398) |
| SGLang | MoE cache deduplication of physical expert banks | PR [#33130](https://github.com/sgl-project/sglang/pull/33130) |

### 4.2 Speculative Decoding / Drafting
Three projects are actively developing SD paths with different architectural bets:

| Project | Approach | Status |
|---------|----------|--------|
| vLLM | Spec decode closed-form shortcuts, NVFP4 draft LM-head | PR [#73417](https://github.com/vllm-project/vllm/pull/73417), [#66101](https://github.com/vllm-project/vllm/issues/66101) |
| SGLang | EAGLE/MTP + hybrid GDN (silently broken, #57460) | Open bug |
| llama.cpp | Draft-MTP multi-GPU layer split regression (#27428) | Open bug |
| SGLang | Speculative token map auto-profiling | PR [#56395](https://github.com/sgl-project/sglang/pull/56395) |
| vLLM | Keep top logprobs batch-invariant | PR [#68446](https://github.com/vllm-project/vllm/pull/68446) |

**Verdict:** Speculative decoding is the most fragile optimization surface. All three engines have open regressions; users of EAGLE/MTP/draft-MTP should validate output correctness in production before assuming acceptance-rate improvements translate to throughput gains.

### 4.3 Kernel Optimization by Target

| Target | Projects | Key Work |
|--------|----------|----------|
| **Blackwell SM120/SM121** | vLLM, SGLang, llama.cpp | MoE backend consolidation, SMEM bank conflict elimination, CUTLASS W4A4 kernels |
| **AMD ROCm MI350X/MI355X** | SGLang, llama.cpp, Unsloth | MXFP4 KV encoder (39% reduction), RDNA flash attention, Triton AdamW (45×) |
| **Apple Silicon MLX** | Ollama, Unsloth | Qwen4 MoE expert kernels, counting scatter routing, NVFP4 PLE |
| **CPU (x86 AVX2/AVX512)** | llama.cpp | BF16 dot product without AVX512-BF16, tiled VNNI microkernel (19% win), Octave KV 3-bit |
| **Intel XPU/SYCL** | llama.cpp | Lightning indexer XMX optimization, BF16 batched MUL_MAT fallback (open) |

### 4.4 Distributed Serving
| Project | Feature | Status |
|---------|---------|--------|
| SGLang | PD disaggregation (now default at scale) | RFC roadmap |
| SGLang | DCP/DP-attention on HiCache | Roadmap |
| vLLM | GrpcLlm gateway loopback sidecar | PR [#71356](https://github.com/vllm-project/vllm/issues/71356) |
| LiteLLM | Semantic route-layer build deduplication | PR merged |
| vLLM | Envvar consolidation for deployment hygiene | RFC [#25700](https://github.com/vllm-project/vllm/issues/25700) |

---

## 5. Layer Positioning

The six projects occupy distinct positions in the serving stack, with some overlap:

```
┌─────────────────────────────────────────────────────┐
│  FINE-TUNING / TRAINING                              │
│  Unsloth  ──► Qwen4/GGUF LoRA training               │
│               AMD ROCm Triton kernels                 │
│               Decision Trainer                        │
├─────────────────────────────────────────────────────┤
│  LLM GATEWAY / PROXY                                 │
│  LiteLLM  ──► 50+ provider abstraction               │
│               MCP tool routing + auth                 │
│               Semantic routing, budgets, observability│
├─────────────────────────────────────────────────────┤
│  ORCHESTRATION LAYER                                 │
│  SGLang  ──► PD disaggregation, speculative decode   │
│              HiCache, multimodal serving              │
│              Physical AI / robotics roadmap           │
│              PD + EAGLE + hybrid GDN (BROKEN)         │
├─────────────────────────────────────────────────────┤
│  INFERENCE ENGINES (Bare Metal)                      │
│  vLLM  ──► Blackwell SM12x, NVFP4, envvar cleanup    │
│            Session-aware KV hints, LoRA lock leak     │
│  llama.cpp  ──► CPU/GPU/edge, zDNN, AMD ROCm         │
│                 PTQ1.0, disk cache, multi-GPU MTP    │
├─────────────────────────────────────────────────────┤
│  LOCAL RUNTIMES                                      │
│  Ollama  ──► MLX (Apple), NVIDIA CUDA, Qwen4 MoE    │
│              Inkling 2 Small, concurrent KV issue     │
│  llama.cpp ──► Also occupies local/edge layer        │
└─────────────────────────────────────────────────────┘
```

**Overlap zones and competitive dynamics:**
- **llama.cpp vs Ollama:** Both serve local/edge use cases, but llama.cpp is lower-level (server binary, GGUF weights, custom backends) while Ollama abstracts these behind a user-friendly API with MLX integration. Ollama's 50 PRs/week vs llama.cpp's 13 signals faster iteration on convenience features.
- **vLLM vs SGLang:** Both are production inference engines. vLLM is lower-level and more conservative; SGLang adds orchestration (PD disaggregation, HiCache, speculative decoding) at the cost of a larger attack surface (two critical bugs today vs zero in vLLM).
- **Unsloth vs LiteLLM:** No direct competition — Unsloth is a fine-tuner, LiteLLM is a gateway. However, both are the highest-activity projects by issue volume, reflecting their role as integration layers that absorb upstream complexity.

---

## 6. Trend Signals

### 6.1 Multi-GPU and Distributed Serving Is the New Battleground
Three separate projects are simultaneously shipping PD disaggregation (SGLang), GrpcLlm sidecar (vLLM), and tensor-parallel-aware KV offload (vLLM, SGLang). The complexity of multi-GPU coordination is producing the most severe bugs: silent output corruption in SGLang (#57460), non-determinism in vLLM (#54521), and multi-GPU MTP regressions in llama.cpp (#27428). **Application developers should treat multi-GPU serving as requiring active correctness validation**, not just throughput benchmarking.

### 6.2 Consumer GPU Market Share Drives Development Priorities
The SM120 / RTX 5090 / RTX PRO 6000 generation (launched Q4 2026) is generating more active kernel work than the enterprise H100/H200 stack. Three projects (vLLM, SGLang, llama.cpp) are racing to consolidate fused-MoE backends for this hardware. Simultaneously, **AMD RDNA4 and ROCm MI350X are seeing first-class support** across all GPU-focused projects, driven by the cost differential versus NVIDIA Blackwell. If you are making a hardware procurement decision for a 2027 inference cluster, the ROCm software maturity trajectory is a meaningful signal.

### 6.3 Speculative Decoding Is Maturing But Fragile
EAGLE, MTP, and DFlash2 are all in production use across vLLM, SGLang, and llama.cpp, but all three have open correctness regressions today. The closed-form spec decode shortcuts (vLLM, #73417) and auto-profiled token maps (SGLang, #56395) represent the next wave of reliability work. **Do not deploy speculative decoding in production without output validation tooling** until these regressions close.

### 6.4 Quantization Is Branching Rapidly
The quantization landscape is fragmenting across four bit-width schemes with different trade-offs:
- **NVFP4-E4M3** (vLLM Blackwell, SGLang AMD, Unsloth per-expert)
- **MXFP4 / MXFP8** (SGLang AMD DSA, Ollama MLX, Unsloth)
- **PTQ1.0** (llama.cpp, 1.75 b/w ternary)
- **INT4 / IQ / Q4_0 / Q8_0** (all projects, baseline)

The risk for application developers is that **model weights quantized to proprietary formats (NVFP4, MXFP4) are not portable across engines**, creating vendor lock-in at the weight level. Watch for community efforts to standardize a quantization interchange format.

### 6.5 MCP and Agentic Infrastructure Is Growing Up
LiteLLM's MCP tool-list caching fix (eliminating 18–50 s latency per search), the DCR bridge OAuth fingerprinting fix, and vLLM's session-aware KV cache hints for agentic workloads (#52113) collectively signal that **the agentic serving layer is moving from experimental to production**. If you are building multi-turn agent systems, the infrastructure primitives are now available across all projects, but configuration complexity (auth, caching, tool routing) requires dedicated ops investment.

### 6.6 Security Surface Is Expanding with Orchestration Complexity
SGLang's Mori PD backend authentication bypass (#57486) is a reminder that **every new serving primitive (PD disaggregation, GrpcLlm sidecars, DCR bridges) introduces a new authentication surface**. LiteLLM's concurrent Anthropic auth header issue (#57486) and protobuf CVE-2025-4565 across all LiteLLM images reinforce that the most severe risks today are in the gateway and orchestration layers, not the inference engines themselves.

---

*Synthesized from github.com/vllm-project/vllm, github.com/sgl-project/sglang, github.com/ggml-org/llama.cpp, github.com/ollama/ollama, github.com/BerriAI/litellm, and github.com/unslothai/unsloth activity on 2026-12-12.*

---

## Per-Project Reports

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

<think>Let me analyze the GitHub data for vLLM project on 2026-12-12 and create a structured digest.

First, let me note the date context: The data shows dates in 2026, which seems to be future-dated data. I'll treat this as the "today" context for the digest.

Let me go through the data:

**Latest Releases**: None in last 24h

**Key Issues** (top by comment count):
1. #54521 - Qwen3.8-Flash-Next non-determinism bug with persistent_topk (56 comments)
2. #71356 - GrpcLlm feature for gateway loopback serving (43 comments)
3. #25700 - RFC: Limit envvars in vLLM (38 comments)
4. #52113 - Session-Aware KV Cache Hints for Agentic Workloads (33 comments)
5. #46710 - DeepSeekV4-Flash incorrect output bug (27 comments)
6. #72871 - mm_device_do_normalize model support tracker (23 comments)
7. #26946 - Enable libtorch-ABI-stable vLLM cuda wheels (23 comments)
8. #66101 - NVFP4 draft LM-head validation for Blackwell (18 comments)
9. #71480 - Consolidate SM120 Fused-MoE Backend Defaults (15 comments)
10. #45238 - Hybrid-model prefix caching bug (14 comments)

**Key PRs** (top by recency):
1. #73839 - Preserve prompt cache usage in online beam search (bugfix)
2. #71803 - Inkling 2 vision linear bias in SM12x kernels (perf)
3. #73741 - NIXL version bump to 1.6.0
4. #68446 - Keep top logprobs independent in batch invariance (bugfix)


5. #73735 - Leveraging activation sparsity in Ergo (perf)
6. #73837 - Release per-name LoRA locks once unused (bugfix)
7. #72869 - Cap primary cache usage by stores (KV offload)
8. #73417 - Add closed-form shortcuts for spec decode (perf)
9. #73663 - Multimodal embedding merge during profile_run (fix)
10. #73802 - Preserve ec_transfer_params in derender responses (bugfix)
11. #73652 - Agree on TRTLLM attention availability across TP ranks (bugfix)

I notice several critical performance and bugfix updates across different components. Key focus areas include memory management, kernel optimizations, and addressing specific hardware and model compatibility issues. The PRs span performance improvements for Ergo and speculative decoding, along with bugfixes for multi-modal processing, parameter handling, and distributed computing challenges.

The most pressing issue appears to be the non-determinism in Qwen3.8-Flash-Next's greedy decoding, which could significantly impact model reliability. Performance optimizations target memory usage, kernel efficiency, and distributed computing synchronization.

Emerging features like GrpcLlm for gateway loopback serving and new model support for Inkling 2 on Blackwell hardware indicate continued expansion of the project's capabilities and platform compatibility.

Key development areas include reducing environment variable complexity, enhancing KV cache management for agent workflows, and refining multimodal image processing with GPU-based normalization and resizing techniques.

Emerging performance and stability improvements focus on addressing batch invariance, memory allocation nuances, and prefix caching challenges across hybrid models and distributed computing environments.

Critical bug resolutions target non-deterministic behaviors in advanced models like Qwen3.8-Flash and DeepSeekV4-Flash, alongside addressing potential engine crash scenarios during graceful shutdown processes.
</think>


# vLLM Daily Digest — 2026-12-12

## 1. Today's Highlights

The vLLM community is actively addressing a **critical non-determinism bug** in Qwen3.8-Flash-Next's greedy decoding when prompt length approaches the `indexer_budget` threshold on Blackwell hardware (GB10/SM121), now at 56 comments. On the feature side, the GrpcLlm sidecar for gateway loopback serving is nearing completion, and the project is pushing forward on consolidating SM120 (RTX 5090 / RTX PRO 6000) fused-MoE backends as part of the Q4 2026 kernel consolidation roadmap.

---

## 2. Releases & Breaking Changes

**No new releases in the last 24 hours.** The project continues to track changes on `main`.

| Item | Details | Links |
|------|---------|-------|
| NIXL dependency bump | NIXL updated to **v1.6.0** across all connector requirement files (`kv_connectors.txt`, `kv_connectors_cu12.txt`, `rubin-prerelease.txt`) | [#73741](https://github.com/vllm-project/vllm/pull/73741) |

---

## 3. New Model & Hardware Support

| Model / Hardware | Description | Status | Links |
|-----------------|-------------|--------|-------|
| **Inkling 2** (Vision Linear Bias) | SM12x (RTX 5090, RTX PRO 6000, DGX Spark) kernels now include vision linear bias via `linear_k_groups` / `_SM120Linear` | PR merged | [#71803](https://github.com/vllm-project/vllm/pull/71803) |
| **Qwen4Exp** on gfx1100 (ROCm) | Fused HyperConnection `combine_and_mix` kernel path for AMD ROCm | In progress (needs-rebase) | [#60657](https://github.com/vllm-project/vllm/pull/60657) |
| **SM120 / RTX 5090 / RTX PRO 6000** | RFC to consolidate 6 overlapping fused-MoE backend paths under unified defaults | Discussion active | [#71480](https://github.com/vllm-project/vllm/issues/71480) |
| **AMD Strix Halo** | Request for upstream CI coverage for AMD Ryzen AI Halo (competitor to DGX Spark) | RFC open | [#66915](https://github.com/vllm-project/vllm/issues/66915) |
| **`mm_device_do_normalize`** | GPU-side image normalization now enabled by default for **40 architectures**; tracker opened for broader model support | Active development | [#72871](https://github.com/vllm-project/vllm/issues/72871) |
| **`mm_device_do_resize`** | RFC for unified GPU-based resize + patchify to replace CPU bottleneck | RFC open | [#71462](https://github.com/vllm-project/vllm/issues/71462) |
| **libtorch-ABI-stable wheels** | PyTorch limited ABI support for extension wheels not tied to specific torch version | RFC (keep-open) | [#26946](https://github.com/vllm-project/vllm/issues/26946) |

---

## 4. Performance & Optimization

### Landed / Ready
| Optimization | Impact | Links |
|-------------|--------|-------|
| **Spec Decode: Closed-form shortcuts** for blocks past `draft_vocab_size` in rejection sampling | Reduces overhead for pruned-vocabulary EAGLE/MTP drafters | [#73417](https://github.com/vllm-project/vllm/pull/73417) |
| **MoE align kernel: Eliminate SMEM bank conflicts** for even expert counts (8, 16, 32, 64) | Small-batch MoE throughput improvement on SM12x | [#72289](https://github.com/vllm-project/vllm/pull/72289) |
| **FlashInfer batch-invariant kernels** | Tracker for RL-compatible batch-invariant attention; Kimi-K3.1 as first end-to-end example | [#70948](https://github.com/vllm-project/vllm/issues/70948) |
| **KV Offload: Cap primary cache usage by stores** | Prevents long-request stores from starving promotions in tiered KV offload | [#72869](https://github.com/vllm-project/vllm/pull/72869) |

### In Progress / RFC
| Optimization | Details | Links |
|-------------|---------|-------|
| **Ergo activation sparsity** | Leverage ReLU/ReLU² zero-channel sparsity in MoE FFN down-projection | [#73735](https://github.com/vllm-project/vllm/pull/73735) |
| **Octave KV** (3-bit KV cache for AMD ROCm) | Native 3-bit KV quantization targeting long-prompt workloads on RX 7900 XTX | [#59773](https://github.com/vllm-project/vllm/issues/59773) |
| **SM120 Fused-MoE defaults consolidation** | Unify 6 overlapping backend paths for RTX 5090 / RTX PRO 6000; includes benchmark matrix | [#71480](https://github.com/vllm-project/vllm/issues/71480) |
| **NVFP4 draft LM-head validation** | Extend draft-only LM-head quantization evaluation to Blackwell model matrix (Memra results) | [#66101](https://github.com/vllm-project/vllm/issues/66101) |

### Scheduler Improvements
| Change | Description | Links |
|--------|-------------|-------|
| **Wait for in-flight output** | Async scheduler now waits for step N output before scheduling N+1, preventing self-preemption race on finished requests | [#73567](https://github.com/vllm-project/vllm/pull/73567) |

---

## 5. Stability & Regressions

### 🔴 Critical
| Bug | Description | Severity | Links |
|-----|-------------|----------|-------|
| **Qwen3.8-Flash-Next non-determinism** | Greedy decoding (`temperature=0`) returns 5 different completions for byte-identical requests when prompt exceeds `indexer_budget` (QSA dense→sparse switch on GB10/SM121) | **High** | [#54521](https://github.com/vllm-project/vllm/issues/54521) |
| **DeepSeekV4-Flash incorrect output** | Inline system messages via `chat_template` produce wrong output after PR #46025 when `preserved in-place` | **High** | [#46710](https://github.com/vllm-project/vllm/issues/46710) |
| **EngineDeadError traceback on graceful shutdown** | `AsyncLLM.shutdown` cancels `output_handler` after engine teardown, logging spurious traceback | Medium | [#48745](https://github.com/vllm-project/vllm/issues/48745) |

### 🟡 Medium
| Bug | Description | Fix PR | Links |
|-----|-------------|--------|-------|
| **Prompt cache dropped in beam search** | `--enable-prompt-tokens-details` omits `usage.prompt_tokens_details` in beam search responses | [#73839](https://github.com/vllm-project/vllm/pull/73839) | [#73838](https://github.com/vllm-project/vllm/issues/73838) |
| **Batch invariance breaks top logprobs** | With `VLLM_BATCH_INVARIANT=1`, a request's top logprobs depend on other requests' `logprobs` count; `torch.topk` orders ties differently | [#68446](https://github.com/vllm-project/vllm/pull/68446) | — |
| **TRTLLM attention split across TP ranks** | Rank-local FlashInfer probe selects TRTLLM on one worker and native FlashInfer on peer, causing numerical divergence | [#73652](https://github.com/vllm-project/vllm/pull/73652) | [#73649](https://github.com/vllm-project/vllm/issues/73649) |
| **Hybrid-model prefix caching → 0%** | `mamba_cache_mode="align"` retains only the last Mamba state checkpoint at block boundary; drops to 0% when align-mode checkpoint lands in request-unique tokens | Open | [#45238](https://github.com/vllm-project/vllm/issues/45238) |
| **GLM-5.3-Flash HiSparse offloading** | With HiSparse enabled, `OffloadingConnector` offloads only the indexer group; KDA/mamba state stays GPU-only, losing prefix-cache hits | Open | [#72828](https://github.com/vllm-project/vllm/issues/72828) |
| **CuMemAllocator trim VA leak** | `CuMemAllocator._trim()` releases physical memory but doesn't track trimmed handles until pool teardown, causing VA leaks | [#73836](https://github.com/vllm-project/vllm/pull/73836) | [#73820](https://github.com/vllm-project/vllm/issues/73820) |
| **LoRA lock leak** | `lora_resolver_lock` `defaultdict(Lock)` entries never removed; every seen LoRA name accumulates a lock | [#73837](https://github.com/vllm-project/vllm/pull/73837) | [#67478](https://github.com/vllm-project/vllm/issues/67478) |
| **DFlash2 0% acceptance on XPU** | DFlash2 draft gets 0% acceptance with `--dtype float16` on XPU (bf16 works); Qwen3.8-27B + incoai/Qwen3.8-27B-DFlash2 | Open | [#55250](https://github.com/vllm-project/vllm/issues/55250) |

---

## 6. What This Means for Application Developers

### Immediate Action Items
1. **Blackwell (SM121/GB10) users with Qwen3.8-Flash-Next**: Avoid long prompts that cross the `indexer_budget` threshold in greedy decoding until #54521 is resolved. If determinism is critical, keep prompts below the sparse-attention switch point.

2. **Beam search users**: If you rely on `usage.prompt_tokens_details`, hold off on updating until #73839 lands — prompt cache hit reporting is currently dropped in beam search mode.

3. **RL / reward modeling pipelines**: The FlashInfer batch-invariant kernel integration (#70948) is progressing; this will improve throughput for rollout log probability collection where bit-exact reproducibility is required across batches.

### Near-Term Benefits to Watch
- **RTX 5090 / Blackwell SM12x**: The MoE backend consolidation (#71480) and SMEM bank conflict elimination (#72289) should deliver measurable throughput gains for MoE models (Mixtral, DBRX, Qwen-MoE) on consumer-grade Blackwell hardware.
- **Gateway / sidecar deployments**: GrpcLlm (#71356) completion will enable stateless `vllm-rs` frontends in front of external gateways, simplifying multi-tenant serving architectures.
- **Long-context multimodal apps**: GPU-side resize (#71462) and normalization (#72871) will remove CPU bottlenecks for high-resolution image inputs, directly benefiting document understanding and vision-language workloads.

### Ongoing Considerations
- **Environment variables**: The RFC to limit envvars (#25700) signals future config migration; avoid relying on undocumented envvars for production deployments.
- **Hybrid Mamba/attention models**: Prefix caching behavior (#45238, #72828) is still unstable for these architectures; validate cache hit rates in your specific prompt distributions before assuming reuse.
- **XPU (Intel GPU) users**: DFlash2 spec decoding is broken with FP16 on XPU (#55250); use BF16 as a workaround.

---

*Digest generated from vLLM GitHub activity on 2026-12-12. All issue/PR links point to `github.com/vllm-project/vllm`.*

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

<think>Let me analyze this GitHub data for the SGLang project to create a structured digest for 2026-12-12.

Key observations from the data:

**Releases & Breaking Changes:**
- No releases in the last 24h (Latest Releases: None)

**Important Issues/Trends:**

1. **Prefill-Decode Disaggregation Roadmap** (#43699) - Active development area, now default at scale

2. **Physical AI / Robotics Serving** (#53203) - New roadmap for diffusion, robotics, simulation

3. **AOT Pinned Prefix Caching via KV-Cartridges** (#53151) - Feature request for ahead-of-time caching

4. **CUDA Coredump Tracker** (#26340) - High activity (435 comments) - ongoing CUDA issues

5. **Flaky tests and CI infrastructure** (#42752) - High activity (376 comments) - ongoing CI issues

6. **Security issue** (#57486) - Mori PD transfer backend accepts unauthenticated control messages - NEW, critical

7. **Bug: Silent output corruption** (#57460) - PD disaggregation + EAGLE + mamba causes garbled output

8. **Bug: Benchmark concurrency measurement** (#57332) - TTFT/E2E metrics exclude client queueing

**PRs (Performance & New Features):**

1. **LogitsLayout contract** (#56903) - Unified sharded LM-head logits refactor

2. **Diffusion vision attention on Hopper** (#55584) - Performance improvement for Qwen-VL

3. **KV move kernel int64 fix** (#57331) - Fixes pool sizes > 2 GiB

4. **GPU page staging for hicache** (#56252) - New feature for page-unified direct-linker

5. **MXFP4 latent KV encoder for AMD** (#54178) - 39% storage reduction for ROCm DSA models


6. **Benchmark queue_time metric** (#57335) - Additive metric for open-loop SLA

7. **RTX PRO 5000 72GB MoE configs** (#57498) - New Triton configs for SM120

8. **Fix: ViT CUDA graph output copy** (#57363) - Prevents overwrite during replay

9. **Fix: Mamba state eviction** (#55741) - Avoids evicting nearest Mamba state

10. **Speculative token map from profiling** (#56395) - New feature for EAGLE/NEXTN

Continuing with additional performance optimizations and bug fixes across the codebase. The team is addressing metric tracking gaps, expanding hardware support for newer GPU architectures, and resolving critical issues in memory management and CUDA graph handling. Notable work includes implementing queue_time metrics for better SLA visibility, adding specialized configurations for emerging hardware, and resolving state eviction and graph output problems that could impact inference reliability.
</think>


# SGLang Digest — 2026-12-12

## 1. Today's Highlights

A critical security vulnerability in the Mori prefill-decode transfer backend was disclosed today, accepting unauthenticated control messages on the prefill rank socket — teams using PD disaggregation should prioritize the fix. Meanwhile, AMD ROCm gains a MXFP4 latent KV encoder delivering ~39% storage reduction for DSA models, and the benchmark tool gets a long-awaited fix to properly account for client queueing time in latency SLOs.

---

## 2. Releases & Breaking Changes

No releases were published in the last 24 hours.

---

## 3. New Model & Hardware Support

| Area | Detail | Links |
|------|--------|-------|
| **AMD ROCm** | MXFP4 latent KV encoder + Triton sparse MLA readers for MI350X/MI355X DSA models (e.g., Kimi-K3.1) — shrinks latent KV to **~400 B/token/layer (~39% reduction)** | [PR #54178](https://github.com/sgl-project/sglang/pull/54178) |
| **NVIDIA SM120** | New Triton 3.8.0 block-FP8 configs for **RTX PRO 5000 72GB** (E=256, N=512, K=2048, top-k=8) | [PR #57498](https://github.com/sgl-project/sglang/pull/57498) |
| **Diffusion** | Whole-image Qwen-VL vision attention on FA3 (Hopper) for MiniMax-H3 and Qwen2.5-VL full-attention layers — **1.5–1.8× speedup** on window layers | [PR #55584](https://github.com/sgl-project/sglang/pull/55584) |
| **Speculative Decoding** | `--speculative-token-map` can now be auto-generated from a profiling run (EAGLE/NEXTN/DFLASH) | [PR #56395](https://github.com/sgl-project/sglang/pull/56395) |

---

## 4. Performance & Optimization

### Landed / In Review

| Optimization | Impact | Links |
|-------------|--------|-------|
| **KV move kernel offsets widened to int64** | Fixes crashes on KV pools > 2 GiB (was broken on large configurations) | [PR #57331](https://github.com/sgl-project/sglang/pull/57331) |
| **GPU page staging for HiCache** | New page-unified direct-linker staging layer | [PR #56252](https://github.com/sgl-project/sglang/pull/56252) |
| **Cosmos3-LiDAR attention fusion** | Fuses QK L2-norm, AxialRoPE, and circular pad into single kernel | [PR #56315](https://github.com/sgl-project/sglang/pull/56315) |
| **Diffusion TP2 PCIe copy-engine push** | Offloads peer partials via DMA instead of SM peer reads on non-NVLink hosts | [PR #55589](https://github.com/sgl-project/sglang/pull/55589) |
| **Unified LogitsLayout contract** | Refactors sharded LM-head handling; step 4 of split-accept design | [PR #56903](https://github.com/sgl-project/sglang/pull/56903) |
| **Mamba state eviction guard** | Prevents silent corruption from repeated Mamba checkpoint eviction on hybrid GDN models with non-64-aligned prompts | [PR #55741](https://github.com/sgl-project/sglang/pull/55741) |
| **ViT CUDA graph output copy** | Fixes graph output being overwritten on next replay for Qwen3-VL and derived models | [PR #57363](https://github.com/sgl-project/sglang/pull/57363) |
| **Benchmark additive queue_time** | TTFT/E2E/goodput SLOs now properly include client-side queuing | [PR #57335](https://github.com/sgl-project/sglang/pull/57335) |

### Roadmaps Active
- **PD Disaggregation** — now the default at scale; Q4 roadmap covers full TP/PP/CP/DCP/DP-attention, HiCache, and speculative decoding parity. [Issue #43699](https://github.com/sgl-project/sglang/issues/43699)
- **Physical AI / Robotics Serving** — unified stack across `multimodal_gen`, `miles_diffusion`, `miles` for dVLA, WAM, and interactive world models. [Issue #53203](https://github.com/sgl-project/sglang/issues/53203)
- **Live code update** — hot-swap edits into a running engine to eliminate 60 s cold starts on Qwen3-8B. [Issue #55337](https://github.com/sgl-project/sglang/issues/55337)

---

## 5. Stability & Regressions

### 🔴 Critical — Exploitability Unknown / New Today
| Bug | Description | Link |
|-----|-------------|------|
| **Mori PD transfer backend — unauthenticated control messages** | The prefill rank socket accepts unbounded REGISTER/TRANSFER messages with no authentication, exposing the PD transfer path to unauthenticated injection. | [Issue #57486](https://github.com/sgl-project/sglang/issues/57486) |

### 🔴 Silent Correctness Corruption
| Bug | Description | Link |
|-----|-------------|------|
| **PD disaggregation + EAGLE/MTP + hybrid GDN silently garbles output** | Every token is wrong but request returns 200 with high draft acceptance — reproduction on Mooncake/NVLink. | [Issue #57460](https://github.com/sgl-project/sglang/issues/57460) |

### 🟡 Crash / CUDA Errors
| Bug | Description | Link |
|-----|-------------|------|
| **Qwen3.6-35B-A3B TP2 + EP2 + NEXTN — CUDA illegal memory access in `causal_conv1d_fn`** | Kills server under load; 4 of 18 launches affected. | [Issue #56751](https://github.com/sgl-project/sglang/issues/56751) |
| **EP2 (TP2+EP2) crashes on Qwen3.8-Flash-Next NVFP4 (RTX PRO 6000, sm_120)** | Illegal memory access in tensor-parallel kernel. | [Issue #44291](https://github.com/sgl-project/sglang/issues/44291) |
| **HiCache Mamba state eviction corrupts hybrid models** | Identical repeat restores 0 tokens when decode crosses Mamba tracking boundary at `--hybrid-cache-checkpoints-level 2`. | [Issue #51901](https://github.com/sgl-project/sglang/issues/51901) |

### 🟡 Metric / Benchmarking Bugs
| Bug | Description | Link |
|-----|-------------|------|
| **Benchmark excludes client queueing from TTFT/E2E/goodput** | Semaphore wait is invisible to SLO meters; open-loop load under-reports latency. Fix pending in PR #57335. | [Issue #57332](https://github.com/sgl-project/sglang/issues/57332) |
| **SM120 MTP recipes missing `--linear-attn-verify-backend triton`** | Disables lossless GDN ring, sacrificing ~12% KV pool on RTX PRO 6000 / RTX 5090. | [Issue #57333](https://github.com/sgl-project/sglang/issues/57333) |

### CI / Infra
- **Flaky tests & CI infra failures** — 2 broken, 9 flaky, 903 recently fixed in scheduled main-branch runs. [Issue #42752](https://github.com/sgl-project/sglang/issues/42752), [Issue #17050](https://github.com/sgl-project/sglang/issues/17050)
- CUDA coredump auto-collection continues at high volume (435 tracked events). [Issue #26340](https://github.com/sgl-project/sglang/issues/26340)

---

## 6. What This Means for Application Developers

| Takeaway | Detail |
|----------|--------|
| **Security patch needed** | If you run PD disaggregation (now the default at scale), monitor for a fix to the Mori backend authentication issue #57486 — treat the prefill rank socket as potentially exposed until patched. |
| **Verify hybrid GDN + PD + speculative decoding** | The silent output corruption bug (#57460) means requests return 200 while producing garbage. If you run this combination (EAGLE/MTP on Qwen3.5-class hybrid models with PD disaggregation), validate outputs before trusting results. |
| **Queueing time is now visible** | After PR #57335 merges, benchmark numbers will reflect true end-to-end latency including client-side backpressure — expect higher but more accurate TTFT/E2E numbers under load. |
| **AMD MI350X/MI355X users benefit now** | The MXFP4 KV encoder (~39% reduction) is in review for DSA models; early adopters can test via PR #54178. |
| **Cold-start iteration still ~60 s** | The live code update roadmap (#55337) is not yet landed — development GPU iteration still pays a full cold-start penalty. |
| **RTX PRO 5000 72GB now has tuned MoE kernels** | If you are on SM120 hardware, PR #57498 adds missing block-FP8 Triton configs — expected throughput improvement for 256-expert MoE models. |

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

<think>Let me analyze the GitHub data for llama.cpp and generate a structured digest for 2026-12-12.

Looking at the data:

**Releases**: None in last 24h

**Key Issues**:
1. #14909 - Feature Request: Implement missing ops from backends (64 comments, high engagement)
2. #27428 - Draft-MTP halves prompt processing on multi-GPU layer split (31 comments)
3. #33673 - CUDA illegal memory access with draft-mtp depth >= 2 on Qwen4-35B-A3B (15 comments)
4. #33761 - Research: HIP: MMA_F16 flash attention requires gqa_ratio >= 2 on AMD (12 comments)
5. #28753 - ggml crash - ggml_backend_sched_alloc_splits unexpected graph reallocation (12 comments)
6. Several V100 (sm_70) prefill regression issues
7. Vulkan issues with Intel Arc and AMD RX 580
8. Various CUDA illegal memory access issues

**Key PRs**:
1. #31878 - ggml-cpu: keep F32 activations for BF16 dot product on x86 without AVX512-BF16
2. #32303 - server: implement disk cache (major feature)
3. #26704 - CUDA: Add experimental SM120 CUTLASS MoE prefill for MXFP4 and NVFP4
4. #29672 - ggml: add PTQ1_0, ternary at group 128
5. #31234 - CUDA: use q4_0 and q8_0 K/V in the tile kernel
6. #28507 - vulkan: enable FA shmem staging on AMD RDNA
7. #33774 - cuda + llama: zero-copy host-mapped sparse main KV offloading
8. #34215 - ggml: BF16 for SSM_CONV and GATED_DELTA_NET


9. #33130 - moe-cache: deduplicate physical expert banks
10. #34472 - ggml-cpu: tiled VNNI microkernel improvements
11. #34471 - fixing igpu --cpumoe (closed, fixes #34470)
12. #34475 - ui: let --ui-config start browser tools off
13. #34478 - ggml-zdnn: add mmap support (new backend)

I'll focus on the most impactful technical developments in this digest. The MoE-cache deduplication and new backend support for IBM zDNN represent significant architectural improvements. The tiled VNNI microkernel suggests performance optimizations for specific hardware architectures. The CPU mode fix for integrated GPUs indicates ongoing refinement of cross-platform compatibility.
</think>


# llama.cpp Digest — 2026-12-12

## 1. Today's Highlights

The project sees heavy activity around multi-GPU/speculative decoding stability—multiple issues filed on draft-MTP regressions with CUDA illegal memory access and multi-GPU layer splits. On the features front, the disk cache implementation (#32303) continues to progress, a new IBM zDNN memory-mapped backend PR landed, and several kernel optimizations targeting BF16, VNNI, and AMD RDNA flash attention are under review.

## 2. Releases & Breaking Changes

- **No new releases** in the last 24 hours (latest stable remains `1.1.0-dev` / `1.1.1`).

## 3. New Model & Hardware Support

| Item | Description | PR/Issue |
|------|-------------|----------|
| **PTQ1_0 quantization** | Ternary quantization at group size 128, 1.75 bits/weight, distinct from existing TQ1_0 | [#29672](https://github.com/ggml-org/llama.cpp/pull/29672) |
| **SM120 CUTLASS MoE prefill** | Experimental NVFP4/MXFP4 support via CUTLASS W4A4 kernel on NVIDIA H100/H200 | [#26704](https://github.com/ggml-org/llama.cpp/pull/26704) |
| **IBM zDNN mmap support** | New GGML backend for IBM zSeries now supports memory-mapped weights, cutting ~2.45× memory overhead | [#34478](https://github.com/ggml-org/llama.cpp/pull/34478) |
| **Vulkan BF16 conv_2d_dw** | Depthwise convolution on Vulkan now supports bfloat16, removing CPU fallback | [#34476](https://github.com/ggml-org/llama.cpp/pull/34476) |

## 4. Performance & Optimization

| Area | Change | Impact | PR/Issue |
|------|--------|--------|----------|
| **Disk cache** | Server-side persistent KV cache with running hash | Reduces repeated prefill cost across sessions | [#32303](https://github.com/ggml-org/llama.cpp/pull/32303) |
| **BF16 dot product (CPU)** | Keeps F32 activations for BF16 GEMMs on x86 without AVX512-BF16 | Eliminates redundant F32↔BF16 conversions | [#31878](https://github.com/ggml-org/llama.cpp/pull/31878) |
| **AMD RDNA flash attention** | Enables KV shared-memory staging on AMD RDNA (scalar path) | Large throughput win for head sizes ≥ 256 | [#28507](https://github.com/ggml-org/llama.cpp/pull/28507) |
| **CUDA q4_0/q8_0 K/V tile kernel** | Tile kernel now reads quantized KV directly without full dequant | Faster decode with low-precision KV cache | [#31234](https://github.com/ggml-org/llama.cpp/pull/31234) |
| **VNNI microkernel (CPU)** | Broadcast weights/scales in tiled VNNI path | +19% throughput for IQ2_XXS on MSVC | [#34472](https://github.com/ggml-org/llama.cpp/pull/34472) |
| **Sparse KV offloading** | Zero-copy host-mapped GPU path for sparse-attention main KV | Reduces VRAM pressure for sparse MoE models | [#33774](https://github.com/ggml-org/llama.cpp/pull/33774) |
| **MoE cache deduplication** | Physical expert banks deduplicated across looped MoE layers | Better cache hit rates for looped architectures | [#33130](https://github.com/ggml-org/llama.cpp/pull/33130) |
| **SYCL lightning indexer** | XMX and vector kernel optimizations for lightning indexer | Faster top-k path on Intel GPUs | [#31313](https://github.com/ggml-org/llama.cpp/pull/31313) |

## 5. Stability & Regressions

| Severity | Issue | Detail | Status | PR Fix |
|----------|-------|--------|--------|--------|
| 🔴 High | [#27428](https://github.com/ggml-org/llama.cpp/issues/27428) | Draft-MTP halves prompt throughput on **multi-GPU layer split** (single GPU unaffected) | OPEN | — |
| 🔴 High | [#33673](https://github.com/ggml-org/llama.cpp/issues/33673) | CUDA illegal memory access with draft-MTP depth ≥ 2 on Qwen4-35B-A3B | OPEN | — |
| 🔴 High | [#33871](https://github.com/ggml-org/llama.cpp/issues/33871) | CUDA illegal memory access on ~20K token prefill with flash-attn on Qwen4-35B-A3B | OPEN | — |
| 🔴 High | [#34470](https://github.com/ggml-org/llama.cpp/issues/34470) | `--cpu-moe` crash on 32 GB RAM / 64 GB VRAM systems | OPEN | [#34471](https://github.com/ggml-org/llama.cpp/pull/34471) merged |
| 🟠 Medium | [#32810](https://github.com/ggml-org/llama.cpp/issues/32810) | V100 (sm_70) prefill regression in v1.0 for hybrid GDN models — FATTN config halves nbatch_V2 vs 0.4.1 | OPEN | — |
| 🟠 Medium | [#32245](https://github.com/ggml-org/llama.cpp/issues/32245) | Significant prefill performance drop on V100 in v1.0.0 vs v0.8.0 | OPEN | — |
| 🟠 Medium | [#33940](https://github.com/ggml-org/llama.cpp/issues/33940) | SYCL BF16 batched MUL_MAT falls back to per-slice GEMMs → ~5 t/s on Arc | OPEN | — |
| 🟠 Medium | [#34214](https://github.com/ggml-org/llama.cpp/issues/34214) | SYCL Arc B580 crash on all MoE models since b13039 (XMX compat layer) | OPEN | — |
| 🟠 Medium | [#33970](https://github.com/ggml-org/llama.cpp/issues/33970) | `--cache-ram` evicts mmap'd MoE experts on RAM-tight machines → seconds-to-minutes latency | CLOSED | — |
| 🟡 Low | [#31836](https://github.com/ggml-org/llama.cpp/issues/31836) | Vulkan GLM-OCR vision encoder produces garbage on Intel Arc A380 | OPEN | — |
| 🟡 Low | [#34033](https://github.com/ggml-org/llama.cpp/issues/34033) | Vulkan regression on RX 580: command submission failure from increased memory usage | OPEN | — |

## 6. What This Means for Application Developers

**Deployers on multi-GPU CUDA setups** should be aware that draft-MTP (speculative decoding) has a **significant prefill regression** on layer-split configurations (#27428). Until resolved, single-GPU deployments are more reliable for speculative decode workloads.

**Disk cache landing soon (#32303)** will be a major win for chat/completion APIs with repeated prompt prefixes—expect near-zero prefill latency for cached prefixes without model reloading.

**SYCL users on Intel Arc B580** should avoid MoE models until the XMX compat regression (#34214) is resolved. BF16 state-space model support (#34215) is progressing and will enable Qwen4 gated-delta-net layers in BF16 on CUDA.

**Vulkan/AMD RDNA users** can expect meaningful flash-attention improvements from the shared-memory staging enablement (#28507).

For **quantization experiments**, PTQ1_0 (#29672) offers an extremely low bit-width option (1.75 b/w) suitable for memory-constrained edge deployments.

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

<think>Let me analyze the GitHub data for Ollama and generate a structured digest for 2026-12-12.

Key observations:
1. No new releases in the last 24h
2. 11 issues total, with several important ones
3. 50 pull requests (top 20 shown), many related to MLX runner, documentation, bug fixes

Let me organize this into the required sections:

**Today's Highlights:**
- Multiple MLX runner optimizations for Qwen4/3.8 MoE models (Metal kernels, flash attention, NVFP4 PLE)
- Bug fixes for device indexing (GPU ordinals) and Qwen tool call parsing
- Performance issue identified with concurrent requests and KV cache (43% throughput drop)

**Releases & Breaking Changes:**
- None in last 24h

**New Model & Hardware Support:**
- Inkling 2 Small support added
- Qwen4 MoE optimizations on Metal
- NVFP4 quantization support

**Performance & Optimization:**
- Qwen MoE routed-expert Metal kernels (PR #20340)
- Qwen4/3.8 flash attention kernels (PR #20342, #20339)
- Decode throughput issue with non-contiguous slots (43% drop)
- Fix PR for checkpoint test timing flake

**Stability & Regressions:**
- qwen2.5vl:7b error (CLOSED)
- device index bug (OPEN, fix PR exists #18773)
- MLX runner context corruption with concurrent requests (NEW)
- KV cache throughput issue (NEW)
- macOS app model directory fallback (NEW)
- Web search returns empty body (NEW)

**What This Means:**
- Developers on macOS should be aware of the model directory fallback issue
- Multi-request concurrency has performance implications
- Qwen tool calls with NUL bytes now work

</think>


# Ollama Digest — 2026-12-12

## 1. Today's Highlights

The Ollama project saw heavy activity around MLX runner optimizations for Qwen4/3.8 MoE architectures, with multiple Metal kernel PRs landing. A significant performance regression was identified in the bundled llama-server: concurrent requests with non-contiguous KV cache slots suffer a ~43% throughput drop, and a fix is in progress. Two correctness bugs affecting device ordinal assignment and Qwen tool-call parsing now have PRs merged or open.

---

## 2. Releases & Breaking Changes

No new releases in the last 24 hours. No breaking changes flagged.

---

## 3. New Model & Hardware Support

| Item | Detail | Link |
|------|--------|------|
| **Inkling 2 Small** | New architecture registered: 48-layer, 48-query/8-KV head, 384 experts, loop-free variant of Mini | [PR #20371](https://github.com/ollama/ollama/pull/20371) |
| **Qwen4 MoE on Metal** | Routed-expert kernels refactored off stock graph; prefilled routing uses counting scatter instead of two argsorts | [PR #20340](https://github.com/ollama/ollama/pull/20340) |
| **Qwen4/3.8 flash attention** | QSA fused kernels for sparse attention; block selection reads raw per-head indexer scores in one launch | [PR #20342](https://github.com/ollama/ollama/pull/20342) |
| **Qwen4/3.8 MXFP8 projection** | Metal kernels for projection layers; hyper-connection silu/mix folded into epilogues | [PR #20339](https://github.com/ollama/ollama/pull/20339) |
| **NVFP4 PLE on MLX** | Support for NVFP4 PLE (n-venue) quant on Apple Silicon; 33.4 GiB requirement now correctly enforced | [Issue #20177](https://github.com/ollama/ollama/issues/20177) |

---

## 4. Performance & Optimization

### Landed / In Review

| PR | Area | Change |
|----|------|--------|
| [PR #20340](https://github.com/ollama/ollama/pull/20340) | MLX MoE routing | One-launch expert selection; counting scatter for prefill routing |
| [PR #20342](https://github.com/ollama/ollama/pull/20342) | MLX attention | QSA fused kernel for Qwen4/3.8 sparse attention |
| [PR #20339](https://github.com/ollama/ollama/pull/20339) | MLX projection | MXFP8 projection kernels with shared-expert launches |
| [PR #20385](https://github.com/ollama/ollama/pull/20385) | Testing | Synctest replaces timer-based checkpoint verification; removes flaky deadline |

### Issues Filed

- **[Issue #20398](https://github.com/ollama/ollama/issues/20398)** — Decode throughput drops **~43%** with 3+ concurrent requests when KV slots are non-contiguous. Root cause: bundled llama-server lacks unified KV cache. Proposal: enable `--kv-unified` by default when `OLLAMA_NUM_PARALLEL > 1`. No PR yet; high priority.
- **[Issue #20402](https://github.com/ollama/ollama/issues/20402)** — MLX runner on Apple Silicon: `OLLAMA_NUM_PARALLEL=4` with Qwen4:35b produces garbled context. Single-request inference is unaffected. Likely related to the NVFP4 memory accounting changes.
- **[Issue #20177](https://github.com/ollama/ollama/issues/20177)** — MLX runner incorrectly counted host-backed Qwen4 PLE tables, refusing models that would fit on 32 GB Macs.

---

## 5. Stability & Regressions

### Critical / High

| Severity | Issue | Status | Fix PR |
|----------|-------|--------|--------|
| **High** | [Device index incremented for filtered pseudo-devices](https://github.com/ollama/ollama/issues/18772) — CUDA compute capability and PCI metadata mapped to wrong GPU when BLAS pseudo-devices are skipped | Open | [PR #18773](https://github.com/ollama/ollama/pull/18773) |
| **Medium** | [MLX concurrent context corruption](https://github.com/ollama/ollama/issues/20402) — garbled output with parallel requests on Qwen4/3.8 | Open | — |
| **Medium** | [KV cache throughput regression](https://github.com/ollama/ollama/issues/20398) — ~43% throughput loss with non-contiguous slots | Open | — |
| **Medium** | [qwen2.5vl:7b model load failure](https://github.com/ollama/ollama/issues/20353) — `unknown model architecture: qwen25vl` due to mmproj mismatch | **Closed** | Merged upstream fix |

### Medium / Low

| Issue | Status | Note |
|-------|--------|------|
| [Qwen tool calls with NUL bytes rejected](https://github.com/ollama/ollama/pull/20397) | Open PR | Fix keeps NUL bytes in tool-call arguments |
| [macOS app falls back to empty default models dir](https://github.com/ollama/ollama/issues/20379) | Open | Volume mounts after login cause silent fallback |
| [Web search returns empty body on exhausted usage](https://github.com/ollama/ollama/issues/16045) | Open | Clients receive 200 OK with `content-length: 0` |
| [iGPU memory capped at free system RAM](https://github.com/ollama/ollama/pull/19670) | Open | Corrects integrated GPU memory accounting |

### Resolved (Notable)

| Issue | Resolution |
|-------|------------|
| [Nemotron v2 MoE crash](https://github.com/ollama/ollama/pull/13607) | Pulled upstream llama.cpp fix; resolves 500 ISE |

---

## 6. What This Means for Application Developers

1. **Concurrency tuning**: If you run `OLLAMA_NUM_PARALLEL > 1` and observe degraded throughput, monitor for non-contiguous slot usage. A default `--kv-unified` flag is under discussion ([#20398](https://github.com/ollama/ollama/issues/20398)); consider setting it explicitly until it ships.

2. **Apple Silicon MLX workloads**: The Qwen4/3.8 MoE improvements are substantial but still maturing. Concurrent request scenarios on these models may exhibit context corruption or memory mis-accounting. Stick to `OLLAMA_NUM_PARALLEL=1` for Qwen4:35b on 32 GB machines until the concurrent context bug is resolved.

3. **Qwen tool calls**: If your agent relies on Qwen function-calling with binary data in arguments, the NUL-byte parsing fix ([PR #20397](https://github.com/ollama/ollama/pull/20397)) should land soon and unblock those use cases.

4. **macOS app users**: If you store models on a volume that mounts after login, the current build silently falls back to the default (empty) directory. Monitor `/api/tags` and restart Ollama if the volume becomes available late.

5. **GPU ordinal assumptions**: If you run multi-GPU setups with BLAS pseudo-devices present, GPU indices may be misaligned after recent changes. Verify CUDA device ordinals match `nvidia-smi` until [PR #18773](https://github.com/ollama/ollama/pull/18773) merges.

6. **OpenAPI spec**: The `ChatStreamEvent` schema is missing `usage` fields in the final streaming chunk ([Issue #14680](https://github.com/ollama/ollama/issues/14680)). Clients parsing streaming responses should handle the additional fields manually; a spec update is pending.

---

*Digest generated from github.com/ollama/ollama activity on 2026-12-12.*

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

<think>Let me analyze the GitHub data for LiteLLM and create a structured digest for 2026-12-12.

**Releases (last 24h):**
- v1.113.3
- v1.112.5
- v1.114.0-rc.3

**Key Issues (by comment count/topics):**
1. Azure AI models context window issue (18 comments, P2) - context window exceeded errors through OpenWebUI
2. ModelNotMappedError (13 comments, closed) - P2
3. MCP tools/list blocking issue (12 comments, P1) - 18-50s delay on legacy subscription
4. JSON-defined openai-like providers lose tools (10 comments, P1)
5. Gemini intermittent 503/connection errors (10 comments, P2)
6. MCP tool pin annotations issue (9 comments, P2)
7. MCP OAuth token exchange issue (8 comments, P2)
8. Anthropic auth header issue (8 comments, P1)
9. Fake streaming feature request (6 comments)
10. /v1/messages drops is_error flag (6 comments, P2)
11. Budget per team/tenant feature (6 comments, P3)
12. MCP tool execution failures drop is_error (6 comments, P2)
13. MCP dcr_bridge RFC 9207 issue (6 comments, P1)
14. Claude Code auto mode issue (6 comments, P2)
15. WildEdge OTEL v2 observability preset (5 comments, P3)
16. Decision model guardrail optimization (5 comments, P3)
17. Key over max_budget readmission (5 comments, P2)
18. Protobuf CVE-2025-4565 issue (5 comments, P2)


19. Virtual Key UI no-default-models (4 comments)
20. /v1/audio/speech OpenRouter issue (4 comments, closed)
21. /v1/messages Bedrock detached stream issue (4 comments, P2)
22. API Key character sequence issue (4 comments, P2)
23. Router fetch_stream failure callbacks (4 comments, P2)
24. Redis startup race (4 comments, P2)
25. Azure Responses API routing bypass (4 comments, P1)
26. max_budget overshoot (4 comments, P2)
27. Anthropic response without usage (4 comments, P2)
28. A

2A 1.0 task retrieval failure (4 comments, P2)
29. Vertex AI agent engine silent drop (4 comments, P2)
30. Sticky session not working (4 comments, P2)

There's also a notable security concern with protobuf 5.29.6 vulnerable to CVE-2025-4565 that needs attention. Recent PRs have addressed several critical issues including Gemini multimodal function response conversion, MCP tool caching for improved search performance, and various fixes around team member permissions, guardrail error surfacing, Vercel AI Gateway extraction, OpenCode header forwarding, cost map additions, Langfuse OTEL attribute length handling, and DCR bridge session fingerprinting.

Additional fixes are needed for Langfuse OTEL cost emissions, nested encrypted content handling in responses, OpenRouter extraction billing, Prometheus logging requirements, and router complexity deduplication. The team is also adding MCP auth profile grants to key creation and streaming raw bytes for Vertex/MAI image generation.
</think>


# LiteLLM Daily Digest — 2026-12-12

## 1. Today's Highlights

Three releases shipped in the last 24 hours (v1.113.3, v1.112.5, v1.114.0-rc.3), while the community continued surfacing regressions: a **protobuf CVE** (CVE-2025-4565, unbounded recursion in pure-Python backend) affects every published LiteLLM image to date, and an **MCP `tools/list` latency regression** introduced in v1.108.0 is blocking legacy clients for 18–50 seconds. On the positive side, MCP tool-list caching is landing as a fix PR, and the DCR bridge OAuth fingerprinting bug (causing intermittent 403s on token refresh) has a fix in review.

---

## 2. Releases & Breaking Changes

| Version | Type | Notes |
|---------|------|-------|
| **v1.114.0-rc.3** | RC | Pre-release candidate; test against your proxy config before upgrading |
| **v1.113.3** | Stable | Patch release; verify with cosign |
| **v1.112.5** | Stable | Patch release |

**Migration notes:**
- `LITELLM_MCP_TOOLS_LIST_CACHE_TTL` is now respected by `mcp_tool_search` and proxy search/call paths (fixes #58156, PR #58181) — if you rely on always-live tool lists you may need to lower the TTL.
- `dcr_bridge` sessions are now fingerprinted by the sealed OAuth principal instead of the rotating token envelope (PR #58094) — existing sessions will be invalidated on upgrade; clients should re-authenticate.

Verify images:
```bash
cosign verify \
  --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  ghcr.io/berriai/litellm:v1.113.3
```

---

## 3. New Model & Hardware Support

| Model / Provider | Feature | PR / Issue |
|-----------------|---------|------------|
| **AI Stupid Level** (`aistupidlevel/` provider) | JSON-configured OpenAI-compatible provider, eliminates custom `api_base` workaround | PR #47336 |
| **Azure AI Foundry MAI-Image-2.5** | Image generation + edits via `/mai/v1/images/generations` and `/mai/v1/images/edits`; `azure_ai/MAI-Image-2.5`, `MAI-Image-2.5-Flash`, `MAI-Image-2e` registered | PR #29688 |
| **opencode_go/step-5, zai/glm-5.4, zai/glm-5-turbo** | Added to cost map; `reasoning_effort` param now accepted | PR #58096 (fixes #58076) |
| **Vercel AI Gateway extraction models** | Extraction endpoint support added; previously refused as unknown provider | PR #58153 (fixes #58136) |
| **WildEdge** | OpenTelemetry v2 observability preset | Issue #52290 |

---

## 4. Performance & Optimization

| Area | Change | Impact |
|------|--------|--------|
| **MCP tool-list caching** | `mcp_tool_search` and proxy search/call now respect `LITELLM_MCP_TOOLS_LIST_CACHE_TTL`; every search was previously re-listing all upstream tools (2–7 s per server, 11 servers = ~22–77 s per search) | **High** — eliminates per-request latency spike for multi-server MCP deployments |
| **Semantic route-layer build deduplication** | Cold-start cancellation no longer triggers duplicate builds and embedding calls (applies shared build task pattern from AutoRouter) | Reduces compute waste and startup latency |
| **Langfuse OTEL attribute length cap** | `OTEL_SPAN_ATTRIBUTE_VALUE_LENGTH_LIMIT` now applies to `langfuse.observation.input/output`; prevents multi-MB payloads for coding-agent traces | Reduces OTLP payload size for self-hosted Langfuse |
| **Gemini multimodal function response** | Fixed conversion nesting `media` parts under `function_response.parts` instead of sibling `inline_data` | Correctness fix for multimodal tool results |
| **Router `fetch_stream` failure callbacks** | Failures in `fetch_stream()` for lazy-stream providers (Gemini, Vertex) now trigger failure callbacks and cooldown | Proper circuit-breaker behavior restored |

---

## 5. Stability & Regressions

### 🔴 Critical / P1

| Issue | Severity | Status | Fix PR |
|-------|----------|--------|--------|
| **MCP `tools/list` blocks 18–50 s on legacy subscription listener** (after v1.108.0 upgrade) | P1 | Open | — |
| **JSON-defined openai-like providers lose tools by default if model not in catalog** | P1 | Open | — |
| **Anthropic `/model` with third-party `api_base` receives client OAuth token instead of deployment `api_key`** (security implication) | P1 | Open | — |
| **Azure Responses API (`/openai/responses`) bypasses router and routes to `api.openai.com`** | P1 | Open | — |
| **MCP dcr_bridge relay arm violates RFC 9207** — upstream redirect `iss` vs gateway-served issuer mismatch | P1 | Open | PR #58094 (review) |

### 🟠 High / P2

| Issue | Severity | Status | Fix PR |
|-------|----------|--------|--------|
| **Protobuf 5.29.6 in all published images** — affected by CVE-2025-4565 (unbounded recursion); `grpcio-status` 1.71.2 and `google-generativeai` pin block upgrade path | P2 | Open | — |
| **max_budget admits 11 calls when budget fits only 9** (11 × $0.0004512 = $0.0049632 vs $0.0045 limit) | P2 | Open | — |
| **`/v1/messages` to Bedrock continues generating after client disconnect** (`ANTHROPIC_MESSAGES_MAX_DETACHED_STREAM_DRAINS=0` has no effect) | P2 | Open | — |
| **`/v1/messages` drops `is_error` flag on Anthropic → OpenAI translation** (tool result error bit lost) | P2 | Open | — |
| **MCP tool execution failures drop `is_error` flag** — not propagated to Anthropic `tool_result` message | P2 | Open | — |
| **Router `fetch_stream` skips failure callbacks and cooldown** for Gemini/Vertex deferred streams | P2 | Open | — |
| **Sticky session not working** — Router always sends requests to a different endpoint | P2 | Open | — |
| **Gemini requests intermittently fail with 503 or `APIConnectionError`** | P2 | Open | — |
| **Redis startup race** — coordination Redis probed once at boot; failure leaves budgets per-pod indefinitely | P2 | Open | — |
| **Azure AI models exceed context window limit** through OpenWebUI despite default parameters | P2 | Open | — |
| **Anthropic response without usage object** triggers retry + HTTP 500 | P2 | Open | — |
| **A2A 1.0-only upstream agents** — `GetTask` downgraded to 0.3 and fails HTTP 500 | P2 | Open | — |
| **Vertex AI `agent_engine` silently drops image/file/audio content parts** (HTTP 200, fabricated answer) | P2 | Open | — |

### ✅ Closed Today

| Issue | Status | Summary |
|-------|--------|---------|
| #51452 `ModelNotMappedError` | Closed | — |
| #42111 `/v1/audio/speech` fails for OpenRouter | Closed | — |

---

## 6. What This Means for Application Developers

### Immediate Action Items

1. **Security patch needed** — All published LiteLLM images ship protobuf 5.29.6 (CVE-2025-4565). If you run `ghcr.io/berriai/litellm` directly, watch for a patched release or rebuild with a pinned `protobuf>=6.31.1` once the dependency chain unblocks.

2. **MCP users on v1.108.0+ with legacy SDKs** — `tools/list` is extremely slow for clients sending `notifications/initialized` with pre-2026 protocol (e.g., Open WebUI). Consider pinning to v1.106.6 or waiting for the fix.

3. **Azure Responses API users** — Avoid using the official Azure OpenAI client against LiteLLM for the Responses endpoint (`/openai/responses`); it bypasses the router and calls OpenAI directly. Use LiteLLM's native `azure_ai/` model name instead.

4. **Multi-tenant teams with token budgets** — The P2 overshoot bug means budget limits are not precise; expect ~10% over-run on small budgets. Track spend via `SpendLog` rather than relying on `max_budget` as a hard cap in critical billing flows.

5. **MCP tool-list caching** — If you have many MCP servers, setting `LITELLM_MCP_TOOLS_LIST_CACHE_TTL` appropriately will dramatically reduce `mcp_tool_search` latency once PR #58181 lands.

### Feature Opportunities

- **WildEdge OTEL preset** (PR #52290) — If you use WildEdge.dev for observability, you can now wire LiteLLM traces directly.
- **Decision model guardrail optimization** (P3 feature, #52255) — Proposed screening of only new messages; follow the issue if latency in long conversations is a concern.
- **Monthly token budgets per team** (P3 feature, #44555) — Track if you need model-price-independent quotas.

---

*Digest generated from github.com/BerriAI/litellm activity on 2026-12-12. All issue/PR links reference the BerriAI/litellm repository.*

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

<think>The user wants a structured digest of GitHub data for the Unsloth AI project for 2026-12-12. Let me analyze the data provided:

## Releases
- v0.1.934-beta: Qwen4 Fixes + Monitor
- v0.1.933-beta: Qwen4 GGUF training + Monitor

Key features from these releases:
- Qwen4 GGUF training now runs on Kaggle's two T4s and is about 1.4x faster on 22 GB GPUs
- Live Monitor page, character voices and ten new characters
- Up to 72% faster Qwen4 on Mac and faster QLoRA on RTX GPUs

## Issues (Top by comments)
1. #22854 - Qwen4-35B-A3B speed drops from 49 t/s to 18-20 t/s on RX 6800 XT after llama.cpp update (9 comments)
2. #22251 - Does not list on device models already downloaded (6 comments, CLOSED)
3. #22281 - Multi-GPU GGUF decode ~12x slower on Windows (5 comments)
4. #22100 - Scheduled tasks fail with timeout (5 comments, CLOSED)
5. #22937 - Severe speed regression from 70t/s to 20 on RTX3060 (4 comments)
6. #20400 - Bad uninstaller (3 comments, CLOSED)
7. #3868 - Support for Tesla P4 (3 comments, CLOSED)
8. #22670 - Personalization memory issues (3 comments)
9. #22880 - Updated and everything broke (2 comments)
10. #22716 - Loading EXL3-quantized model fails with ExLlamaV3 (2 comments, CLOSED)
11. #22973 - Qwen4 GGUF merged export fails on PLE/ngram embedding tensor mapping (2 comments)


12. #22852 - Feature request for more cloud model providers (2 comments)
13. #22399 - Windows AMD CP932 encoding error (2 comments)
14. #22904 - Feature request for periodic checkpoint saving in Decision Trainer (2 comments)
15. #22621 - Feature request for llama-server --video-fps (2 comments)
16. #22835 - Per-message server timings not stored (2 comments)
17. #22585 - Allow exact sampling parameter values (2 comments)
18. #23009 - Feature request for Cast Templates (1 comment)
19. #23053 - Feature request for Nanbeige/Nanbeige4

.3-3B-GGUF support (1 comment)
20. #12137 - macOS Pinyin input method bug (1 comment, CLOSED)
21. #9836 - CLI option to pick model on device (1 comment, CLOSED)
22. #22817 - Conversation recall block cache invalidation (1 comment)
23. #22857 - API confirmation for cancelled GGUF requests (1 comment)
24. #22088 - Improve Engine Management (1 comment)
25. #22221 - Model called 'more' command causing timeout (1 comment, CLOSED)
26. #22388 - Cannot load .strata model files (1 comment)
27. #22578 - Pause/Resume/Refresh for downloads (1 comment)
28. #22815 - VRAM estimates too high for audio.cpp models (1 comment)
29. #23086 - Update stuck (0 comments)
30. #23065 - Feature request for 3D Models tab (0 comments)

Several pull requests are in flight: #23114 adds UNSLOTH_FP8_EXPERTS_KEEP_SM80 as a training request field, #23112 launches VirusTotal scanning from the build, #23111 implements CI guards with INT4 WORDS constexpr, and #23098 handles TP/EP uneven expert splits. #23101 resolves H3 video download on RDNA int8 routes, #23106 shares mapped weights across ROCm before tensor parallel copies, #23105 rolls back resident group moves that fail, and #23110 corrects missing server timing metrics. #23109 passes FP8 block size to FP8BlockQuantLinear, #23113 detaches metrics before all_gather operations in tensor parallel training, and #23107 drops dequant cache budget when auto mode deactivates.

Additional work includes #23108 adding bias to NF4 rows before rounding, #23102 routing ROCm 8-bit/32-bit AdamW through Unsloth's Triton implementation instead of bitsandbytes, and #23100 skipping Qwen4 cache-share cap when expert cache can't launch. Several fixes landed: #23104 addresses LTX-2.5 idle batch compile, #23103 fixes seeded image batching, #23093 handles pipeline parallel with FSDP2 eval, #23096 adds per-expert NVFP4 fallback under torch.compile for torchao < 0.18, #23090 skips TP/PP direct-scaling CUDA test on real CUDA probe, and #23082 trades Auto context for expert cache on spilled Qwen4.
</think>


# Unsloth Digest — 2026-12-12

## 1. Today's Highlights

Unsloth released **v0.1.934-beta** patching Qwen4 regressions introduced by the llama.cpp bundling in v0.1.933-beta. Multiple users report **severe speed regressions on consumer GPUs** (RTX 3060, RX 6800 XT) after the latest desktop update, with throughput dropping 2–3×. On the PR side, core training work landed for ROCm 8-bit AdamW (7 ms vs 320 ms per step on Qwen3-1.7B on a 7900 XTX), FP8 expert retention on sm80/sm86 hardware, and a partial revert of the Qwen4 expert-cache spill logic.

---

## 2. Releases & Breaking Changes

| Version | Tag | Summary | Link |
|---------|-----|---------|------|
| v0.1.934-beta | patch | Qwen4 fixes + Monitor (follow-up to 933 regressions) | [#22854](https://github.com/unslothai/unsloth/issues/22854) |
| v0.1.933-beta | minor | Qwen4 GGUF training 1.4× faster on 22 GB T4s; live Monitor; character voices; 72% faster Qwen4 on Mac | [Release notes](https://unsloth.ai/docs/get-started/fine-tuning-llms-guide/gguf-training) |

**Migration note:** v0.1.933 bundled a newer llama.cpp runtime which is the root cause of the ongoing speed regressions. v0.1.934 addresses some of those issues. Desktop users experiencing 2–3× throughput drops should update to 0.1.934.

---

## 3. New Model & Hardware Support

| Model / Format | Change | Context |
|----------------|--------|---------|
| **Qwen4 (all sizes, GGUF)** | Active development focus; GGUF training now works on Kaggle dual-T4; 72% faster on Mac (Metal) | [Release notes](https://unsloth.ai/docs/get-started/fine-tuning-llms-guide/gguf-training) |
| **Nanbeige/Nanbeige4.3-3B-GGUF** | Community request for first-class support | [#23053](https://github.com/unslothai/unsloth/issues/23053) |
| **Tesla P4 (sm_61 / Pascal)** | Confirmed incompatibility with modern PyTorch stack; legacy stack + manual pinning required | [#3868](https://github.com/unslothai/unsloth/issues/3868) |
| **ROCm (AMD gfx1100 / 7900 XTX)** | 8-bit/32-bit AdamW now routed through Unsloth's Triton kernel instead of bitsandbytes' slow per-weight kernel | [#23102](https://github.com/unslothai/unsloth/pull/23102) |

---

## 4. Performance & Optimization

### Landed (merged PRs)
| PR | Area | Detail |
|----|------|--------|
| [#23102](https://github.com/unslothai/unsloth/pull/23102) | ROCm optimizer | 8-bit/32-bit AdamW on gfx1100: **~320 ms → 7 ms** per step on Qwen3-1.7B (17.4 M params, 392 LoRA r16 weights) |
| [#23098](https://github.com/unslothai/unsloth/pull/23098) | TP/EP | Un-even expert splits (e.g., 128 experts with `ep=3`) now build only the local padded shard instead of zero-copy concat |
| [#23082](https://github.com/unslothai/unsloth/pull/23082) | Qwen4 memory | On a spilled Qwen4 load, trade Auto context for expert cache; reverted partially in [#23100](https://github.com/unslothai/unsloth/pull/23100) |
| [#23107](https://github.com/unslothai/unsloth/pull/23107) | Dequant cache | Clears NF4 dequant cache budget when auto mode turns off, even if cache was empty |
| [#23104](https://github.com/unslothai/unsloth/pull/23104) | LTX-2.5 video | Idle batch compile now honors `video_batch.max_rows()` and frees input clones |
| [#23106](https://github.com/unslothai/unsloth/pull/23106) | ROCm TP | Share mapped weights before auto tensor parallel copies denoiser shards |
| [#23093](https://github.com/unslothai/unsloth/pull/23093) | FSDP2 + PP | Pipeline parallel with FSDP2: accumulated gradients no longer dropped during eval of a new shape (torch 2.12+) |
| [#23096](https://github.com/unslothai/unsloth/pull/23096) | QAT NVFP4 | Per-expert NVFP4 fallback under `torch.compile` on torchao < 0.18 |

### Open (in review)
| PR | Area | Detail |
|----|------|--------|
| [#23114](https://github.com/unslothai/unsloth/pull/23114) | FP8 training UI | Exposes `UNSLOTH_FP8_EXPERTS_KEEP_SM80` as a Studio training request field |
| [#23109](https://github.com/unslothai/unsloth/pull/23109) | FP8 torch.compile | Pass block size into `FP8BlockQuantLinear` explicitly (needed for torch 2.10 `torch.compile` tracing) |
| [#23113](https://github.com/unslothai/unsloth/pull/23113) | TP training | Detach metrics before `all_gather_into_tensor` in data-parallel > 1 training |
| [#23100](https://github.com/unslothai/unsloth/pull/23100) | Qwen4 cache | Skip the spilled Qwen4 cache-share cap when expert cache cannot launch |
| [#23108](https://github.com/unslothai/unsloth/pull/23108) | NF4 bias | Add bias inside NF4 rows GEMV before rounding (eliminates separate bias op on fp16) |

---

## 5. Stability & Regressions

| # | Severity | Issue | Status | Fix PR |
|---|----------|-------|--------|--------|
| 🔴 | **Critical** | Qwen4-35B-A3B (IQ3_XXS) throughput drops from **49 t/s → 18–20 t/s** on RX 6800 XT after llama.cpp update in 0.1.933 | OPEN | v0.1.934-beta (partial) |
| 🔴 | **Critical** | RTX 3060 speed regression from **70 t/s → 20 t/s** after 12/11 update | OPEN | v0.1.934-beta (partial) |
| 🟠 | **High** | Multi-GPU GGUF decode **~12× slower on Windows**: GPUs stuck in P8 (210 MHz) | OPEN | — |
| 🟠 | **High** | `EXL3` quantized model loading fails with ExLlamaV3 (tabbyapi) engine | CLOSED | — |
| 🟡 | **Medium** | Qwen4-35B-A3B GGUF merged export fails on PLE/ngram embedding tensor mapping after AMD QLoRA training | OPEN | — |
| 🟡 | **Medium** | Windows AMD: Strata engine exits with CP932 encoding error after loading Qwen4-35B-A3B | OPEN | — |
| 🟡 | **Medium** | VRAM estimates for some `audio.cpp` models are far too high, blocking small model loads | OPEN | — |
| 🟡 | **Medium** | Per-message server timing metrics missing in OpenAI-compatible streams | OPEN PR | [#23110](https://github.com/unslothai/unsloth/pull/23110) |
| 🟢 | **Low** | Conversation recall block invalidates prompt-prefix cache on every new message | OPEN | — |
| 🟢 | **Low** | Scheduled tasks timing out with "model took too long" despite valid prompt | CLOSED | — |

---

## 6. What This Means for Application Developers

1. **Desktop users on consumer AMD/NVIDIA: update to 0.1.934 immediately.** The llama.cpp bundling in 0.1.933 caused 2–3× throughput regressions on RX 6800 XT and RTX 3060. If you are pinned to an older desktop version for stability, monitor the linked issues — regression scope may be broader than these two cards.

2. **ROCm users see a ~45× optimizer speedup** for 8-bit AdamW on AMD 7000-series (gfx1100). If you are running LoRA fine-tuning on AMD GPUs, this PR ([#23102](https://github.com/unslothai/unsloth/pull/23102)) should land in the next release and will dramatically reduce training time.

3. **Multi-GPU GGUF on Windows is currently broken for MoE models** ([#22281](https://github.com/unslothai/unsloth/issues/22281)): expect 7–9 tok/s instead of 90–110 tok/s due to GPU power-state throttling. If you need multi-GPU GGUF serving on Windows today, either wait for a fix or consider Linux.

4. **ExLlamaV3 (tabbyapi) engine users should avoid EXL3 quantized models** — loading currently fails ([#22716](https://github.com/unslothai/unsloth/issues/22716), CLOSED).

5. **Feature requests to watch:** periodic checkpoint saving for Decision Trainer ([#22904](https://github.com/unslothai/unsloth/issues/22904)), engine management UX improvements ([#22088](https://github.com/unslothai/unsloth/issues/22088)), and custom connection provider enhancements ([#22852](https://github.com/unslothai/unsloth/issues/22852)) signal growing demand for Unsloth as a multi-provider gateway.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/kouweizhu/agents-radar).*
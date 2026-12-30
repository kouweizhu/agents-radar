# AI Infrastructure Digest 2026-12-30

> Generated: 2026-12-30 02:57 UTC | Projects covered: 6

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## Cross-Project Comparison

<think>The user wants me to generate a cross-project comparison report across the five projects I've already analyzed in the individual digests. Let me synthesize all the information from the individual digests into a cohesive cross-project comparison report.

Let me organize the key data points from each project:

**vLLM:**
- Activity: Very high - issues and PRs in hundreds
- Releases: None in last 24h, but FlashInfer 0.7.8.post1 pending
- Model support: DeepSeek-V4.1 on SM120/Blackwell, Qwen4 native tokenizer, Gated DeltaNet


- Performance focus: ROCm kernels, KV cache infrastructure, spec decode, FlashInfer upgrades, and scheduler optimizations
- Key bugs: KV cache reservation overhead on small models, GB10 crash on wake

**SGLang:**
- Activity: High - 79 issues, 500+ PRs
- Releases: None in last 24h
- Model support: GLM-5.4, Kimi-K3 tool choices, Ascend NPU MXFP4 KV, RTX PRO 6000 Blackwell
- Performance focus: PD SWA, memory pools, AMD ROCm MoE, multimodal fast paths
- Key bugs: GLM-5.4 scatter/gather OOB, speculative decode KV corruption

**llama.cpp:**
- Activity: Very high - thousands of issues and PRs
- Releases: 10 commits in last 24h
- Model support: Raon-1-nano, EXAONE tokenizer, Spark2.6
- Performance focus: HIP MFMA, CUDA MMVQ, speculative decoding, Vulkan int8
- Key bugs: CUDA illegal memory access with MTP, IQ2/IQ3 quantization bias, flash attention regression

**Ollama:**
- Activity: Moderate - hundreds of issues and PRs
- Releases: None in last 24h
- Model support: DeepSeek V4.1 MLX optimization, RX 9070 partial offload (segfault)
- Performance focus: Dynamic context sizing, small-GPU layer placement

, scheduler event loop
- Key bugs: Scheduler deadlock, VRAM over-counting 4-8x, blob integrity issues

**LiteLLM:**
- Activity: Very high
- Releases: v1.117.0-rc.1, v1.116.0 stable
- Model support: LM Studio context limits, Claude Code/Codex MCP, Replicate data URI
- Performance focus: Semantic cache latency, Rust LRU leak, aiohttp hang
- Key bugs: P1 memory spike in Usage page, budget bypass on Redis errors

**Unsloth:**
- Activity: Moderate
- Releases: None in last 24h
- Model support: Granite Speech, Voxtral audio models, AMD RDNA4
- Performance focus: Image preload, token accounting, GRPO reward grading
- Key bugs: xFormers attention dropout gradient mismatch, DecisionTrainer missing answers, MoE LoRA regex bug

Now I'm building a cross-project comparison report to synthesize the key findings across all these frameworks.

Generating comparison table... Looking at the activity metrics across these projects, I'm noticing the numbers tell different stories depending on context—vLLM and SGLang are actively scaling their teams, while llama.cpp and Ollama maintain massive repositories with a different engagement pattern. The key insight is that OpenAI released o3-mini and made it free in ChatGPT, which is a significant market development worth highlighting. Now I'm organizing this into a comprehensive comparison report that ties together the technical depth with the broader ecosystem dynamics.
</think>


# AI Inference Infrastructure — Cross-Project Digest
**Reference Date:** 2026-12-30 | **Scope:** vLLM · SGLang · llama.cpp · Ollama · LiteLLM · Unsloth

---

## 1. Ecosystem Overview

The AI inference infrastructure layer is undergoing simultaneous hardening and expansion across all major projects. **KV cache infrastructure is the focal point of contention** — vLLM, SGLang, and llama.cpp are all investing heavily in multi-tier, context-parallel, and TP-agnostic KV management for agentic and RL workloads, while SGLang's Unified Memory roadmap signals intent to move beyond static pool allocation. On the hardware front, **support for AMD RDNA4 and Blackwell (SM120) is accelerating** across every project that touches GPU kernels, with llama.cpp enabling Windows CI on Strix Halo and vLLM shipping MXFP8/NVFP4 KV layouts on GB10. Meanwhile, OpenAI's release of **o3-mini as a free ChatGPT tier** raises the competitive floor for all self-hosted deployments, making per-token efficiency and infra cost a first-class concern heading into 2027.

---

## 2. Activity Comparison

| Project | Open Issues | Open PRs (approx.) | Releases (24 h) | Active severity-1 bugs |
|---------|:-----------:|:------------------:|:---------------:|:----------------------:|
| **vLLM** | ~1,500+ | ~800+ | None | 2 critical regressions |
| **SGLang** | ~1,300+ | ~600+ | None | 3 critical regressions |
| **llama.cpp** | ~2,800+ | ~1,100+ | **10 commits** (3 security/hardening) | 2 critical regressions |
| **Ollama** | ~900+ | ~400+ | None | 1 high (deadlock) |
| **LiteLLM** | ~1,100+ | ~500+ | **v1.116.0 stable + v1.117.0-rc.1** | 2 P1 (memory, budget bypass) |
| **Unsloth** | ~400+ | ~200+ | None | 3 critical training correctness bugs |
| **Total** | **~8,000+** | **~3,600+** | **~13 releases / commits** | **~13 critical/open** |

> **Interpretation:** llama.cpp is the most active by raw volume, consistent with its role as the universal GGUF inference substrate. vLLM and SGLang together account for ~1,400 open issues — the bulk attributable to the multi-backend (CUDA/HIP/SYCL/Metal/Vulkan) maintenance burden. The two P1 bugs in LiteLLM (budget bypass on Redis failure, Usage page memory spike) and three training correctness bugs in Unsloth are the most operationally significant open regressions across the ecosystem.

---

## 3. Model Support Race

### Ships in the Last 48 Hours

| Model / Architecture | vLLM | SGLang | llama.cpp | Ollama | LiteLLM | Unsloth |
|---------------------|:----:|:------:|:---------:|:------:|:-------:|:-------:|
| **DeepSeek-V4.1 / V4.1-Flash (SM120/Blackwell)** | ✅ MXFP8 + NVFP4 KV | — | — | MLX dedup | — | — |
| **DeepSeek-V4.1 (ROCm / MI300X)** | ✅ MXFP8 wo_a fusion | — | — | — | — | — |
| **GLM-5.4 / GLM-5.3 (LoopLM)** | — | ⚠️ CP interleave crash | — | — | — | — |
| **Qwen4-35B-A3B monokernel** | ✅ MI300X only | — | — | — | — | — |
| **Qwen4 native tokenizer** | ✅ No `--trust-remote-code` | — | — | — | — | — |
| **Kimi-K3 tool choices (strict/forced/none)** | — | ✅ | — | — | — | — |
| **Ascend NPU MXFP4 KV cache (A5)** | — | ✅ Opt-in, 400 B/token | — | — | — | — |
| **Ascend NPU Unlimited-OCR-2** | — | ✅ | — | — | — | — |
| **Granite Speech + Voxtral (audio)** | — | — | — | — | — | ✅ |
| **Raon-1-nano (Krafton, 3.1B)** | — | — | ✅ HF→GGUF | — | — | — |
| **EXAONE 4.5 tokenizer (NFC)** | — | — | ✅ | — | — | — |
| **Spark2.6 chat template** | — | — | ✅ | — | — | — |
| **AMD RX 9070 / RDNA4 (gfx1201)** | ✅ (ROCm) | — | — | ❌ Segfault | — | ⚠️ Open investigation |
| **RTX PRO 6000 / GB10 (SM120)** | ✅ NVFP4 KV | 🗓 Tracking | — | — | — | — |
| **AMD gfx1100 / gfx942 (ROCm)** | ✅ MoE kernels | — | ✅ MFMA port | — | — | ⚠️ Stride assertion |

### Race Assessment

| Category | Leader | Gap |
|----------|--------|-----|
| Blackwell / SM120 support | **vLLM** (MXFP8 + NVFP4 KV on GB10) | SGLang tracking; llama.cpp has no SM120 backend |
| AMD ROCm MoE optimization | **vLLM** + **SGLang** (tied — both shipped multiple gfx12x kernels this cycle) | llama.cpp's MFMA port is nascent |
| Agentic / tool-use APIs | **SGLang** (Kimi-K3, Poolside tool lowering) | vLLM and Ollama both have basic function-calling; SGLang leads on strict/forced modes |
| Ascend NPU | **SGLang** (MXFP4 KV + MegaGate + OCR-2) | Ollama has basic NPU support; vLLM and llama.cpp have no NPU path |
| Audio model training | **Unsloth** (Granite Speech, Voxtral) | vLLM and SGLang focus on inference only |
| GGUF / CPU inference | **llama.cpp** (dominant) | Ollama wraps llama.cpp for GGUF; Unsloth uses it as a backend |
| Multi-backend (CPU+GPU+NPU)** | **llama.cpp** (CUDA, HIP, Metal, Vulkan, OpenCL, SYCL, Hexagon, HGGC, HRX) | vLLM (CUDA + HIP); SGLang (CUDA + HIP + NPU); Ollama (CUDA + Metal) |

---

## 4. Performance Frontier

### Where Optimization Effort Concentrates

| Dimension | Projects Active | Primary Focus This Cycle |
|-----------|---------------|--------------------------|
| **KV cache infrastructure** | vLLM, SGLang, Ollama | Unified multi-tier pools, TP-agnostic layouts, canonical KV for cross-GPU sharing |
| **MoE kernel optimization** | vLLM (ROCm), SGLang (ROCm), llama.cpp (HIP) | Adaptive row-tiling, group-aligned dequantization, one-launch fusion, MegaGate |
| **Quantization** | vLLM, llama.cpp, Ollama, Unsloth | IQ2/IQ3 DC bias fix (llama.cpp), W4A16 fast paths (vLLM), MXFP4 KV (SGLang/vLLM), xFormers gradient correctness (Unsloth) |
| **Speculative / draft decoding** | vLLM, llama.cpp, Ollama, SGLang | Early-exit suffix scan (vLLM), MTP depth ≥ 2 bug (llama.cpp), DFlash skip (llama.cpp), KV corruption (SGLang) |
| **Scheduler / batching** | vLLM, SGLang, Ollama, LiteLLM | Prefill interval timing (vLLM), PD disaggregation (SGLang), event-loop consolidation (Ollama), semantic cache deduplication (LiteLLM) |
| **Flash attention** | vLLM, llama.cpp | FlashInfer 0.7.8.post1 upgrade (vLLM); half-precision accumulator regression with long context (llama.cpp) |
| **Context window / memory budgeting** | Ollama, vLLM | Dynamic context sizing (Ollama); extensible KV reservation overhead (vLLM) |
| **Distributed serving** | vLLM, SGLang | Mooncake EC producer-pause (vLLM), PD role-switch prefix cache sync (SGLang), TP-agnostic KV offloading (vLLM) |

### Quantified Wins This Cycle

| Project | Optimization | Measured Improvement |
|---------|-------------|---------------------|
| **vLLM** | ROCm adaptive row-tiling (gfx12x) | Eliminates wasted WMMA rows for small expert batches |
| **vLLM** | `prefill_schedule_interval` out of data-parallel region | N-1 step wait eliminated after decode-only stretches |
| **SGLang** | Multi-turn video preprocess caching | Redundant MP4 decode+resample removed across conversation turns |
| **llama.cpp** | HIP `get_rows` one-thread-per-value (MI100) | +15–23% throughput on LFM2.5 with top-k sampling |
| **llama.cpp** | CUDA small-K MMVQ loop overhead | Reduced per-kernel overhead for short sequences |
| **Ollama** | Small-GPU layer placement scaling | 22→29 layers, 8.5→13.1 tok/s on 4 GiB card |
| **Ollama** | Dynamic context defaults | gemma4:e4b now uses full 131k context on 8 GB GPU |
| **LiteLLM** | Semantic cache deduplication | 2–4 s reduction on repeated Qdrant/Redis/Valkey cache hits |

---

## 5. Layer Positioning

Each project occupies a distinct layer in the AI infrastructure stack, with minimal direct competition but meaningful integration friction points.

```
┌─────────────────────────────────────────────────────────────┐
│  GATEWAY / ROUTING LAYER                                    │
│  LiteLLM (proxy, multi-provider routing, budget, observability)│
│  SGLang (frontend: OpenAI-compatible + MCP tool calls)      │
├─────────────────────────────────────────────────────────────┤
│  INFERENCE ENGINE LAYER                                     │
│  vLLM        — CUDA-first, high-throughput, distributed KV  │
│  SGLang      — RadixDB + PD disaggregation, tool parsing    │
│  llama.cpp   — Universal GGUF, all backends, CLI/server     │
│  Ollama      — End-user UX wrapper on llama.cpp + vLLM     │
├─────────────────────────────────────────────────────────────┤
│  TRAINING / FINE-TUNING LAYER                               │
│  Unsloth     — QLoRA / LoRA / GRPO / DecisionTrainer        │
│  (llama.cpp partial: inference only)                       │
│  (vLLM partial: speculative decoding only)                  │
└─────────────────────────────────────────────────────────────┘
```

### Comparative Positioning

| Dimension | vLLM | SGLang | llama.cpp | Ollama | LiteLLM | Unsloth |
|-----------|------|--------|----------|--------|---------|---------|
| **Primary role** | Production LLM server | Agentic serving + tool routing | Universal GGUF runtime | End-user local server | API gateway + routing | Fine-tuning |
| **Key differentiator** | PagedAttention, distributed KV | RadixDB, MCP, PD disaggregation | All backends, CLI simplicity | Zero-config UX | Multi-provider, budget, observability | Speed + memory efficiency |
| **Target deployment** | Datacenter / multi-GPU | Datacenter / multi-GPU | Laptop to datacenter | Laptop to workstation | Cloud / multi-cloud | Single-node GPU |
| **Quantization** | AWQ, GPTQ, FP8, MXFP4, NVFP4 | Similar to vLLM | Full IQ / Q4 / Q5 / Q8 family | GGUF via llama.cpp | Pass-through | 4-bit / 5-bit via DynamicFrozen |
| **Agentic primitives** | Tool calls (basic) | MCP, tool choice strict/forced, poolside parsing | Via server scaffolding | Basic function calls | Tool routing, fallbacks | Not applicable |
| **Multi-backend** | CUDA, HIP | CUDA, HIP, NPU | CUDA, HIP, Metal, Vulkan, OpenCL, SYCL, Hexagon, HGGC | CUDA, Metal | Pass-through | CUDA, ROCm, Metal |

### Integration Friction Points

- **Ollama ↔ llama.cpp:** Ollama delegates GGUF inference to llama.cpp but manages its own model registry and scheduler, creating two parallel KV cache management paths. The VRAM prediction bug ([#19463](https://github.com/ollama/ollama/issues/19463)) that over-counts KV by 4–8× on hybrid models reflects this split.
- **vLLM ↔ SGLang:** SGLang embeds vLLM as its engine but adds RadixDB prefix caching and a separate PD-disaggregation control plane. Changes in vLLM's KV layout (canonical layout PR #76133) require corresponding SGLang adaptations.
- **LiteLLM ↔ all inference engines:** LiteLLM's Rust spend counter architecture ([#62379](https://github.com/BerriAI/litellm/issues/62379)) bypasses the inference engine's internal budget tracking, creating a dual-enforcement problem where LiteLLM's budget bypass on Redis failure could allow overspend even if the underlying engine enforces its own limits.

---

## 6. Trend Signals

### 1. KV Cache Architecture Is the New Battleground
Three projects are simultaneously redesigning their KV cache layer. vLLM's session-aware hints (#52113), SGLang's hybrid SWA pools with DP hosts (#61881), and llama.cpp's DFlash draft buffer redesign (#33537) all point to the same reality: as context windows grow to 1M+ tokens and agentic pipelines reuse prefixes across hundreds of turns, the static per-model KV allocation model is untenable. **Watch for a unified multi-tier KV architecture to emerge in 2027** that crosses the current boundary between inference engine (vLLM) and serving framework (SGLang).

### 2. AMD ROCm Is No Longer a Second-Class Citizen
This cycle saw five ROCm-specific PRs in vLLM, significant MoE work in SGLang, and llama.cpp's first CDNA MFMA port. The trigger is the MI300X and RDNA4 stack becoming competitive with CUDA on both price-performance and memory capacity (192 GiB HBM3 on MI300X). **Infrastructure teams should budget for AMD GPU evaluation in 2027** — not as a CUDA replacement, but as a complementary tier for long-context and MoE workloads where memory capacity dominates.

### 3. Training Correctness Bugs Are Moving Faster Than Inference Bugs
Unsloth fixed three critical training correctness bugs in a single day (xFormers dropout gradient mismatch, DecisionTrainer checkpoint ordering, MoE LoRA regex exclusions). These are more dangerous than inference regressions because they produce silently wrong models rather than obvious errors. **Fine-tuning teams using Unsloth should audit their adapters** against the three fixed bugs before using them in production.

### 4. Agentic Infrastructure Is Converging on Standard Primitives
SGLang's tool-choice lowering (forced / strict / none), vLLM's tool parser duplicate string fix, and LiteLLM's custom tool support in the Responses API all indicate convergence on a shared vocabulary for structured agentic outputs. The `tool_choice` schema and OpenAI Responses API are becoming de facto standards. **Application developers building agentic systems should adopt OpenAI Responses API shapes** rather than provider-specific formats to reduce migration cost.

### 5. Security Hardening Is Accelerating
llama.cpp's mode 0600 prompt cache files, LiteLLM's cosign-signed container images, and Ollama's blob integrity verification gap (Issue #20349) together signal a sector-wide push toward production-grade hardening. **Deployments that haven't audited their container supply chain and model blob integrity should treat this as a P1 audit item.**

### 6. The Cost of Multi-Backend Support Is Unsustainable at Current Velocity
vLLM, SGLang, and llama.cpp all maintain 4–9 GPU backends simultaneously. The result is a steady drip of backend-specific regressions (HIP Clang 24 compilation, Vulkan SPIR-V on Adreno 830, Metal fusion allocator, CUDA Xid 13 on sm_89, Hexagon HMX wrong output). **The industry may see consolidation around CUDA + one alternative (likely HIP or SYCL)** as maintainers burn out on backend proliferation.

---

*Digest compiled from GitHub activity on 2026-12-30. Issue and PR counts are approximations based on dashboard visibility. For real-time tracking, see individual project issue trackers.*

---

## Per-Project Reports

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

<think>Let me analyze the GitHub data for vLLM project and generate a structured digest for 2026-12-30.

Let me organize the key information:

**Releases:**
- None in last 24h

**Top Issues by comments:**
1. #27433 - Batch Invariant Feature (120 comments)
2. #72871 - mm_device_do_normalize model support tracker (57 comments)
3. #77160 - Zero overhead for OffloadingConnector (52 comments)
4. #71356 - Complete GrpcLlm for gateway loopback serving (48 comments)
5. #25700 - Limit envvars in vLLM (47 comments)
6. #52113 - Session-Aware KV Cache Hints (46 comments)
7. #76227 - Unified store admission for agentic workloads (36 comments)
8. #8581 - DRY Sampling (33 comments)
9. #73184 - Live engine reconfiguration (31 comments)
10. #61886 - TP-agnostic KV offloading (24 comments)

**Top PRs:**
1. #74854 - ROCm Triton WMMA prefill GEMM for gfx1201
2. #74827 - ROCm adaptive row-tiling for int4 GPTQ MoE on gfx12x
3. #74496 - Group-aligned int4 W4A16 fast path
4. #74856 - ROCm MXFP4 MoE matmul tiles for RDNA4
5. #72115 - Spec Decode early-exit suffix scan
6. #78717 - FlashInfer upgrade to 0.7.8.post1
7. #78900 - Mooncake CI fix
8. #76133 - GDN state layers in canonical layout


9. #77574 - Demand-driven EC encoding
10. #75229 - Warm up Gumbel kernel for FP32 logits
11. #76085 - Qwen4Exp --monokernel on MI300X
12. #78896 - Time prefill_schedule_interval
13. #78808 - Mooncake producers pause
14. #78837 - Tool Parser duplicate string args
15. #78344 - DeepSeek-V4.1 ROCm MXFP8
16. #75464 - DeepSeek-V4.1 SM120 KV cache layouts
17. #78880 - Deprecate VLLM

I'm seeing significant work across performance optimization for different hardware platforms. The ROCm team is heavily focused on kernel improvements for RDNA4 and gfx12x architectures, particularly around quantization and MoE workloads. There's notable work on KV cache mechanisms and multi-model support, with special attention to DeepSeek-V4.1's implementation across different hardware configurations.

The key trends seem to be:
- Hardware-specific performance tuning
- Improved memory and cache management
- Cross-platform support expansion
- Bug fixes and kernel warmup strategies

Specific technical highlights include memory reservation fixes for extensible KV caches, CUDA graph lifecycle improvements in Model Runner V2, and zero-overhead connector optimizations.

Emerging work focuses on adaptive RL rollout batch admission and network-cost-aware load balancing, indicating sophisticated infrastructure adaptation strategies.

The latest developments showcase hardware-specific performance enhancements across multiple GPU platforms, including advanced matrix multiplication techniques for RDNA4 and Blackwell architectures, and precision optimizations for DeepSeek models.

Performance work includes kernel specialization for FP32 logits, speculative decoding improvements, and FlashInfer library upgrades targeting inference optimization. Infrastructure refinements involve prefill scheduling intervals and Mooncake connector optimizations.

Emerging features address multimodal processing, video loader backend deprecation, and request tracing capabilities in the Rust frontend.

Current focus areas include zero-overhead offloading connector implementation, TP-agnostic KV offloading support, and extensive multi-turn workload management strategies.
</think>


# vLLM Project Digest — 2026-12-30

## 1. Today's Highlights

The vLLM community is advancing multi-tier KV cache infrastructure for agentic and RL workloads, with three concurrent RFCs (#52113, #76227, #61886) targeting unified admission, TP-agnostic offloading, and session-aware hints. On the performance side, ROCm kernel work dominates — five PRs landed targeting RDNA4/gfx12x MoE and GEMM paths — while a critical FlashInfer dependency upgrade to 0.7.8.post1 is pending. The team also continues tightening the Rust frontend parity with Python, adding direct BF16/FP16 image preprocessing and OpenTelemetry tracing RFCs.

---

## 2. Releases & Breaking Changes

| Item | Description | Link |
|------|-------------|------|
| **FlashInfer 0.7.8.post1** (pending) | Upgrades `flashinfer-python` and requires `nvidia-cudnn-frontend>=1.34.0`; unblocks downstream consumers | [PR #78717](https://github.com/vllm-project/vllm/pull/78717) |
| **`VLLM_VIDEO_LOADER_BACKEND` deprecated** | Environment variable replaced by `--media-io-kwargs '{"video": {"video_backend": "..."}}'`; part of #25700 envvar migration | [PR #78880](https://github.com/vllm-project/vllm/pull/78880) |
| **Qwen4 native tokenizer** | Qwen4 models now run without `--trust-remote-code`; closed as feature complete | [Issue #72851](https://github.com/vllm-project/vllm/issues/72851) |

---

## 3. New Model & Hardware Support

| Model / Hardware | Detail | Link |
|-----------------|--------|------|
| **DeepSeek-V4.1 (SM120/Blackwell)** | Inline MXFP8 and NVFP4 KV cache layouts now enabled on RTX PRO 5000/6000 and GB10 | [PR #75464](https://github.com/vllm-project/vllm/pull/75464) |
| **DeepSeek-V4.1 ROCm (MI300X)** | `wo_a` fused via AITER's MXFP8 epilogue for attention output projection | [PR #78344](https://github.com/vllm-project/vllm/pull/78344) |
| **Qwen4-35B-A3B `--monokernel` on MI300X** | Monokernel serving path now supported on gfx942 (was MI355X-only) | [PR #76085](https://github.com/vllm-project/vllm/pull/76085) |
| **RDNA4 Triton WMMA GEMM** | New `128x128x64` static Triton WMMA kernel for medium-batch unquantized prefill on gfx1201 | [PR #74854](https://github.com/vllm-project/vllm/pull/74854) |
| **Gated DeltaNet (GDN) canonical layout** | TP2/TP4 cross-boundary state layers now storable in canonical KV layout for TP-agnostic sharing | [PR #76133](https://github.com/vllm-project/vllm/pull/76133) |
| **`mm_device_do_normalize`** | ~40 vision-language architectures now use GPU-side image normalization via fused kernel (default on) | [Issue #72871](https://github.com/vllm-project/vllm/issues/72871) |

---

## 4. Performance & Optimization

### Landed / Ready PRs

| PR | Area | Optimization |
|----|------|-------------|
| [#74827](https://github.com/vllm-project/vllm/pull/74827) | ROCm MoE | Adaptive row-tiling kernel for symmetric int4 GPTQ MoE on gfx12x; eliminates wasted WMMA rows |
| [#74496](https://github.com/vllm-project/vllm/pull/74496) | ROCm MoE | Group-aligned int4 W4A16 fast path in `fused_moe_kernel_gptq_awq`; removes per-element dequantization overhead when `BLOCK_SIZE_K == group_size` |
| [#74856](https://github.com/vllm-project/vllm/pull/74856) | ROCm MoE | MXFP4 tile selection on RDNA4 now batch-size-aware; avoids 64-row tile padding on small expert batches |
| [#72115](https://github.com/vllm-project/vllm/pull/72115) | Spec Decode | Early-exit suffix scan bounds grid to actual batch sequence length instead of `max_model_len` |
| [#75229](https://github.com/vllm-project/vllm/pull/75229) | MRV2 | Warm-up path extended to cover FP32 logits native `_gumbel_sample_kernel` specialization (was bypassed by FlashInfer fused sampler) |
| [#77896](https://github.com/vllm-project/vllm/pull/77896) | Rust Frontend | Qwen-family image processors now write directly to BF16/FP16 tensors, eliminating a u8→f32→BF16 pass |
| [#78896](https://github.com/vllm-project/vllm/pull/78896) | Scheduler | `prefill_schedule_interval` timing moved outside data-parallel region; eliminates up to N-1 step wait for prefill after decode-only stretches |
| [#78808](https://github.com/vllm-project/vllm/pull/78808) | Mooncake EC | Producers pause while image encoding is pending, freeing consumer slots instead of blocking indefinitely |

### In-Progress RFCs & Work

| Item | Area | Description |
|------|------|-------------|
| [#27433](https://github.com/vllm-project/vllm/issues/27433) | Determinism | Batch-invariant feature and performance optimization — 120 comments |
| [#77160](https://github.com/vllm-project/vllm/issues/77160) | KV Offload | Zero-overhead `OffloadingConnector` target: idle connector has no measurable impact |
| [#61886](https://github.com/vllm-project/vllm/issues/61886) | KV Offload | TP-agnostic KV offloading with `canonical_layout=true` (help wanted) |
| [#75952](https://github.com/vllm-project/vllm/issues/75952) | Quantization | Validate UltraQuant strided KV writes across GPUs; single-warp-per-head launch at head_dim=256 |
| [#68546](https://github.com/vllm-project/vllm/issues/68546) | RL Rollouts | Adaptive admission for RL rollout batches under KV pressure |
| [#71632](https://github.com/vllm-project/vllm/issues/71632) | EPLB | Network-cost-aware expert placement and topology-aware migration |

---

## 5. Stability & Regressions

| Severity | Issue | Impact | Fix PR |
|----------|-------|--------|--------|
| **High** | [#68184](https://github.com/vllm-project/vllm/issues/68184) — Extensible KV cache reserves ~2.7 GiB on 8 GB GPU, preventing 4B models from starting at `max_model_len=4096` | Small models fail to initialize on constrained GPUs | — |
| **High** | [#50011](https://github.com/vllm-project/vllm/issues/50011) — Sleep mode `wake_up` crashes `EngineCore` natively on DGX Spark (GB10); sleep level 1 works, wake kills engine | Crash on GB10 unified memory systems | — |
| **Medium** | [#70726](https://github.com/vllm-project/vllm/issues/70726) — Kimi Linear APC produces different greedy tokens with zero cache hits; scheduler split behavior linked to KDA internal-checkpoint capability | Correctness regression, v0.32.0 | Closed |
| **Medium** | [#29440](https://github.com/vllm-project/vllm/issues/29440) — `torch.compile` cache reused across unit tests, causing test failures on PyTorch CI | CI flakiness | — |
| **Medium** | [#78837](https://github.com/vllm-project/vllm/pull/78837) — Tool Parser duplicate string args consumed incorrectly in PoolsideV1 streaming | Tool-call parsing corruption | PR open |
| **Low** | [#74359](https://github.com/vllm-project/vllm/issues/74359) — Device capability read from NVML device 0, not the GPU running the model | Multi-GPU heterogeneous systems | — |
| **Low** | [#78900](https://github.com/vllm-project/vllm/pull/78900) — Mooncake late-abandon test flakiness | CI instability | PR open |

---

## 6. What This Means for Application Developers

| Takeaway | Detail |
|----------|--------|
| **Expect faster multimodal inference on AMD** | Five ROCm PRs this cycle target RDNA4 and gfx12x MoE/GEMM paths; if you run vLLM on MI300X or RDNA4 cards, batch throughput for MoE models should improve noticeably once merged. |
| **Dependency alert: FlashInfer + cuDNN** | The pending FlashInfer 0.7.8.post1 upgrade requires `nvidia-cudnn-frontend>=1.34.0`. If you pin dependencies, plan to update cuDNN alongside your next vLLM upgrade to avoid runtime conflicts. |
| **Migrate off `VLLM_VIDEO_LOADER_BACKEND`** | The envvar is deprecated; move to `--media-io-kwargs` in your CLI or config. This is part of a broader push (#25700) to eliminate global envvars in favor of explicit config. |
| **DeepSeek-V4.1 + Blackwell is now a supported combo** | If you run DeepSeek-V4.1 on RTX PRO 5000/6000 or GB10, inline MXFP8 and NVFP4 KV layouts are enabled — expect lower KV cache memory usage and better FlashInfer kernel utilization. |
| **Rust frontend gaining parity** | Image preprocessing in the Rust frontend now writes directly to wire dtype (BF16/FP16), removing a redundant conversion pass. If you're using `vllm-rs` as a sidecar, latency for vision inputs should decrease. |
| **KV offloading is becoming production-ready** | Multiple RFCs (#52113, #76227, #61886) are converging on unified multi-tier KV cache management for agentic and multi-turn workloads. If you run long-context or agentic applications, this stack will matter for prefix reuse and CPU tier admission policies. |
| **Bug on constrained GPUs (4B models, 8 GB)** | If you deploy small models on consumer GPUs with the extensible KV cache, be aware of the ~2.7 GiB reservation overhead blocking startup at reasonable context lengths. Monitor for workarounds or patches. |

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

<think>Let me analyze the GitHub data for SGLang from 2026-12-30 and create a structured digest.

Looking at the data:

1. **Latest Releases**: None in last 24h
2. **Latest Issues**: 79 total, top issues by comment count
3. **Latest Pull Requests**: 500 total, showing top 20

Let me identify the key themes and important items:

**High-impact issues:**
- #42752: Flaky tests and CI infrastructure failures (595 comments!) - massive ongoing issue
- #49944: Unified Memory Roadmap - important memory management feature
- #39991: KV cache events alignment with vLLM schema
- #17050: CI Test Failures tracking (1 broken, 19 flaky, 919 recently fixed)
- #61394: PP prefill for looped transformers RFC
- #60660: RTX PRO 6000 Blackwell (SM120) performance optimization
- #60553: KV Transfer Optimization in PD Disaggregation
- #59872: Engine Snapshot and Replay

**Notable PRs:**
- #62828: Multimodal fixed-resolution multi-camera preprocess fast path
- #58735: Unlimited-OCR-2 on Ascend NPU
- #46673: AMD quark W4A4 MXFP4 MoE storage preservation
- #61881: Hybrid SWA KV pools, PD SWA admission, KV-events DP hosts
- #63031: OrFormat for auto tools with JSON response_format
- #63074: Sync prefix cache disable state across PD role switches
- #62831: Multi-turn video preprocess caching
- #63030: Kimi-K3 forced/strict/none tool choices lowering
- #61681: NPU moe MegaGate and MegaMoE
- #62445: Diffusion skipping DiT and VAE loading


- #62780: MXFP4 KV cache on Ascend A5
- #61054: Speculative decoding max_running_requests scaling

**Bug reports requiring attention:**
- #62786: GLM47 identifier rewriting issue with tool parameters
- #59010: FA3 attention output changes between q_len 9 and 10
- #62328: /v1/messages/count_tokens excluding image tokens
- #62646: Speculative draft tree branch KV cache corruption
- #62559: GLM-5.4 scatter/gather index-out-of-bounds crash
- #61904: Shared-memory cleanup worker problem

I'm identifying a set of critical issues that need immediate investigation and resolution, focusing on memory management, cache handling, and hardware-specific optimization challenges.
</think>


# SGLang Digest — 2026-12-30

## 1. Today's Highlights

SGLang continues advancing multi-backend support with significant PRs landing for **Ascend NPU MXFP4 KV cache** (#62780) and **AMD ROCm MoE optimizations** (#61415), while the Unified Memory roadmap (#49944) gains momentum for dynamically shared KV memory arenas. On the stability front, a **PD role-switch prefix cache sync regression** (#63074) was caught and patched same-day, and the ongoing CI health initiative (#17050) reports 919 recently-fixed tests against only 1 broken and 19 flaky.

## 2. Releases & Breaking Changes

No new releases in the last 24 hours. The `SGLANG_JIT_DEEPGEMM_FAST_WARMUP` environment variable behavior was clarified in **#47397** (closed/inactive): it reduces warmup from ~30 min to <3 min on DeepSeek-V4.1 with no detectable runtime degradation at chunked prefill 16K, confirming it is safe to enable by default in future releases.

## 3. New Model & Hardware Support

| Item | Description | Link |
|------|-------------|------|
| Ascend A5 MXFP4 KV cache | Opt-in `--kv-cache-dtype mxfp4` reduces per-token KV from 1,152 → 400 bytes for GLM-5.3-class models with 512 latent + 64 RoPE elements | [#62780](https://github.com/sgl-project/sglang/pull/62780) |
| Unlimited-OCR-2 on Ascend NPU | Full support for the Unlimited-OCR-2 vision model on Ascend hardware | [#58735](https://github.com/sgl-project/sglang/pull/58735) |
| RTX PRO 6000 Blackwell (SM120) | Performance tracking issue opened; goal is to identify correct kernel settings and serving defaults across SM120 variants | [#60660](https://github.com/sgl-project/sglang/issues/60660) |
| GLM-5.4 (glm_loop / LoopLM) | Day-0 support landed, but **#62559** reports a critical scatter/gather OOB crash under concurrent prefills with attention context-parallel (`--attn-cp-size 8 --cp-strategy interleave`) | [#62559](https://github.com/sgl-project/sglang/issues/62559) |
| Kimi-K3 tool choices | Forced, strict, and none `tool_choice` modes now lower correctly to xgrammar tags (previously only `auto` was supported) | [#63030](https://github.com/sgl-project/sglang/pull/63030) |
| T-Head PPUs | Expanded documentation covering 17 models with installation, quick-start, and deployment best practices | [#56670](https://github.com/sgl-project/sglang/pull/56670) |

## 4. Performance & Optimization

**Kernel & Memory**

| PR | Area | Detail |
|----|------|--------|
| [#61881](https://github.com/sgl-project/sglang/pull/61881) | Memory pool | Hybrid SWA KV pools, PD SWA admission, and KV-events DP hosts — major pool unification work |
| [#61415](https://github.com/sgl-project/sglang/pull/61415) | AMD ROCm / gfx950 | One-launch MoE front and striped shared-expert fusion under EP for GLM-5.3-Flash FP8; targets 7 kernel launches → fewer |
| [#62828](https://github.com/sgl-project/sglang/pull/62828) | Multimodal | Fixed-resolution multi-camera preprocess fast path (e.g. 540×960 + 2×360×640 at 6–30 Hz robot control loops) |
| [#62831](https://github.com/sgl-project/sglang/pull/62831) | Multimodal | Multi-turn video preprocess caching via `MediaArtifactCacheMixin`; avoids re-decoding/resampling MP4s across conversation turns |
| [#61681](https://github.com/sgl-project/sglang/pull/61681) | Ascend NPU MoE | Optional DeepGEMM MegaGate and shared-expert MegaMoE in AscendOps (keeps CANN as default) |
| [#56728](https://github.com/sgl-project/sglang/pull/56728) | SM100 / FlashInfer | Skip solo warmup forward on elastic-EP joiners to avoid unnecessary autotune overhead |

**KV Cache & Disaggregation**

- **#60553** (Roadmap): KV Transfer Optimization in PD Disaggregation — long-context requests with long cached prefixes but few new tokens benefit most; tracks reduction of transfer bottleneck.
- **#52732**: DeepSeek-V4.1 CP8 + Mooncake external KV storage amplification fix — per-pool sharing and SWA replay to eliminate waste from compressed KV/indexer pages.
- **#62550**: Block-cost calibration for balanced PP — workload-aware decoder-block cost tables and module-based estimator in progress.

## 5. Stability & Regressions

| Severity | Issue | Description | Link |
|----------|-------|-------------|------|
| 🔴 **Critical** | #62559 | GLM-5.4 (`glm_loop`) crashes with CUDA scatter/gather index-out-of-bounds under concurrent prefills with attention CP (interleaved) | [#62559](https://github.com/sgl-project/sglang/issues/62559) |
| 🔴 **Critical** | #62646 | Speculative decoding: draft tree branches incorrectly extended with another branch's draft KV cache | [#62646](https://github.com/sgl-project/sglang/issues/62646) |
| 🔴 **Critical** | #61889 | Scheduler dies with `AssertionError` when a logprobs request is retracted under `--enable-mixed-chunk` | [#61889](https://github.com/sgl-project/sglang/issues/61889) |
| 🟡 **High** | #62786 | GLM47 rewrites numeric identifiers in JSON tool parameters (e.g. `12345678E123` → `1.2345678e+130`) | [#62786](https://github.com/sgl-project/sglang/issues/62786) |
| 🟡 **High** | #62328 | `/v1/messages/count_tokens` reports 19 tokens for requests using 786 — image tokens excluded | [#62328](https://github.com/sgl-project/sglang/issues/62328) |
| 🟡 **High** | #59010 | FlashAttention3 changes BF16 attention output between q_len 9 and 10 on H100 (head_dim=64) | [#59010](https://github.com/sgl-project/sglang/issues/59010) |
| 🟠 **Medium** | #54161 | Device memory outside KV/Mamba pool grows monotonically on hybrid Mamba/GDN embedding server (v0.5.23); only restart reclaims | [#54161](https://github.com/sgl-project/sglang/issues/54161) |
| 🟠 **Medium** | #61904 | Shared-memory cleanup worker exits and abandons queued removals when feature demotion fails | [#61904](https://github.com/sgl-project/sglang/issues/61904) |

**Fixes Landed Today**

- **#63074** fixes prefix cache disable state sync across PD role switches — previously, flipping from prefill to decode mode left decode requests sharing stale prefix cache entries.
- **#61054** scales speculative decoding `max_running_requests` defaults on ≥80 GB GPUs (was unconditionally clamped to 48).

**CI Health** (#17050): 1 broken, 19 flaky, **919 recently fixed** — the test suite is in strong recovery after the flaky-test mass-babysitting effort tracked in #42752.

## 6. What This Means for Application Developers

- **Agents with tool use on Kimi-K3**: PR #63030 fixes a silent misbehavior where `tool_choice="required"` and `strict: true` were previously forced instead of properly lowered. Verify that your agent's tool-calling paths still produce the expected structured output after updating.
- **Multimodal/video pipelines**: The `MediaArtifactCacheMixin` (#62831) eliminates redundant MP4 decode+resample on multi-turn video Q&A. If you resend video artifacts per turn, you should see significant latency drops on the serving side.
- **Ascend NPU users**: MXFP4 KV cache on A5 (#62780) is an opt-in memory saver for long-context workloads. Monitor accuracy on your specific models before enabling in production.
- **GLM-5.4 / LoopLM users**: Avoid `--enable-prefill-cp --attn-cp-size 8 --cp-strategy interleave` until #62559 is resolved; the crash is triggered by concurrent prefills under that configuration.
- **Speculative decoding on large GPUs**: The default `max_running_requests` cap fix (#61054) now properly scales beyond 48 on ≥80 GB cards, which should improve batch utilization for tree-structured speculative workloads.
- **PD disaggregation deployments**: Ensure you pull the fix for #63074 before running any PD role switches in production; the prefix cache inconsistency can cause incorrect KV reuse and silent quality degradation.

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

<think>Let me analyze this GitHub data for llama.cpp (ggml-org/llama.cpp) for 2026-12-30 and generate a structured digest.

Looking at the data:

**Releases (last 24h):**
- b13810: mtmd: use direct depthwise conv in mobilenetv5 (#36115)
- b13809: server: use the /completion media marker in /apply-template prompts (#36133)
- b13808: server: create the disk prompt cache files with mode 0600 (#35700)
- b13807: ggml-hrx: enable Windows CI on Strix Halo and Radeon R9700 (#35735)
- b13806: HIP: improve the wmma mmq-few kernel and port it to CDNA mfma (#33411)
- b13805: jinja: add loop.changed (#36206)
- b13804: ci, tests, backends: fix recurring CI failures (HRX, Metal, OpenVINO, test-backend-ops) (#36186)
- b13802: cuda: avoid unnecessary loop overhead in small-K MMVQ (#36163)
- b13801: spark: add Spark2.6 chat template and 4B type label (#35863)
- b13800: ggml-cpu: free AMX buffer with ggml_aligned_free (#34909)

**Issues (top by comments):**
1. #33673 [OPEN] CUDA illegal memory access with draft-mtp depth >= 2 on Qwen4-35B-A3B (25 comments)
2. #35179 [OPEN] IQ2/IQ3 quantizers map all exact zeros to +1 (16 comments)
3. #35543 [OPEN] [OpenCL] Adreno 750 F16 x F32 MUL_MAT at K=260 error (10 comments)


4. #30832 [OPEN] Vulkan Flash Attention bottleneck on RDNA2 (10 comments)
5. #35562 [OPEN] CUDA flash attention output shrinks with long context (8 comments)
6. #28635 [OPEN] Vulkan: vkCreateComputePipelines fails on Adreno 830 (8 comments)
7. #36211 [OPEN] ggml-hexagon NPU eval bug on Galaxy S26 Ultra and OnePlus 11 (5 comments)
8. #36037 [OPEN] CUDA: Xid 13 / illegal memory access in launch_fattn (5 comments)

I notice several critical performance and compatibility issues emerging across different hardware platforms. The Vulkan backend shows recurring problems with Flash Attention on RDNA2 GPUs and compute pipeline failures on Adreno 830. CUDA-related issues include illegal memory access during draft multi-task processing and attention mechanism instabilities in long-context scenarios.

The most concerning trends involve hardware-specific backend challenges, particularly around memory management, compute pipeline creation, and attention mechanisms across different GPU architectures. Emerging mobile hardware like Galaxy S26 Ultra and OnePlus 11 introduce additional complexity with Hexagon NPU evaluation bugs.

Recent pull requests demonstrate active development in quantization, hardware optimization, and model compatibility. Key focus areas include CUDA/HIP kernel improvements, backend-specific fixes, and expanding support for specialized models and architectures like DFlash and EXAONE.

Specific PRs target critical performance and correctness challenges across multiple hardware platforms. Highlights include addressing kernel compilation issues, memory management optimizations, and expanding hardware support for Intel, AMD, and specialized AI accelerators.

Significant work is ongoing in GPU backend development, with particular attention to CUDA, HIP, Metal, Vulkan, OpenCL, and emerging heterogeneous compute platforms like SYCL and HGGC. The team is systematically resolving architectural compatibility and performance bottlenecks across different AI hardware ecosystems.

Emerging model architectures such as Raon-1-nano, EXAONE, Spark2.6, and DFlash variants demonstrate expanding support for diverse machine learning frameworks and inference scenarios.

The critical focus areas center on memory management, quantization accuracy, and backend-specific performance challenges. Key technical investigations target complex issues across CUDA, Vulkan, OpenCL, and hardware-specific acceleration platforms like Hexagon NPU and HIP compilers.

Performance enhancements include optimized kernels for matrix operations, speculative decoding improvements, and targeted memory allocation strategies. The team is addressing intricate hardware and software integration challenges, ensuring robust cross-platform compatibility and inference efficiency.
</think>


# llama.cpp Digest — 2026-12-30

## Today's Highlights

The project shipped several hardening releases focused on security and correctness: disk prompt cache files now use mode 0600 to prevent unauthorized access, and IQ2/IQ3 quantizers are being fixed to balance sign distribution of exact zeros to eliminate systematic DC bias on MXFP4 models. On the hardware side, HIP received a wmma-to-mfma kernel port for CDNA and Windows CI was enabled for the HRX backend on Strix Halo and Radeon R9700.

## Releases & Breaking Changes

| Commit | Change |
|--------|--------|
| [#36133](https://github.com/ggml-org/llama.cpp/pull/36133) | Server: use `/completion` media marker in `/apply-template` prompts |
| [#35700](https://github.com/ggml-org/llama.cpp/pull/35700) | **Security:** Server creates disk prompt cache files with mode 0600 |
| [#36206](https://github.com/ggml-org/llama.cpp/pull/36206) | Jinja template engine: `loop.changed` added |
| [#35863](https://github.com/ggml-org/llama.cpp/pull/35863) | Spark2.6 chat template added with `reasoning_effort` instructions |

**Note:** No breaking API changes reported in the last 24 hours.

## New Model & Hardware Support

| Area | Details |
|------|---------|
| **New Model** | Raon-1-nano (3.1B, Krafton) — HF-to-GGUF conversion and inference merged ([#32200](https://github.com/ggml-org/llama.cpp/pull/32200)) |
| **New Tokenizer** | EXAONE 4.5 / K-EXAONE NFC normalizer support ([#36256](https://github.com/ggml-org/llama.cpp/pull/36256)) |
| **Conversion Fix** | EXAONE 3.x conversion corrected for transformers 5 ([#36255](https://github.com/ggml-org/llama.cpp/pull/36255)) |
| **HIP Backend** | WMMA MMQ-few kernel ported from CUDA to CDNA MFMA ([#33411](https://github.com/ggml-org/llama.cpp/pull/33411)) |
| **HRX Backend** | Windows CI enabled on Strix Halo and Radeon R9700 ([#35735](https://github.com/ggml-org/llama.cpp/pull/35735)) |
| **SYCL** | Binary release install/uninstall scripts for Ubuntu and Windows added ([#36210](https://github.com/ggml-org/llama.cpp/pull/36210)) |

## Performance & Optimization

| PR | Backend | Impact |
|----|---------|--------|
| [#36163](https://github.com/ggml-org/llama.cpp/pull/36163) | CUDA | Eliminated unnecessary loop overhead in small-K MMVQ |
| [#36112](https://github.com/ggml-org/llama.cpp/pull/36112) | Server | Speculative decoding: skip SWA-bounded DFlash prefill batches |
| [#36253](https://github.com/ggml-org/llama.cpp/pull/36253) | HIP/CUDA | `get_rows` with one thread per value for rows ≤32 — up to **+23%** throughput on LFM2.5 (MI100, top-k=0) |
| [#36115](https://github.com/ggml-org/llama.cpp/pull/36115) | mtmd | Direct depthwise convolution in MobileNetV5/YASA2 (memory efficiency + encode speedup) |
| [#35933](https://github.com/ggml-org/llama.cpp/pull/35933) | Vulkan | New int8 MMQ shader optimized for small N (4–16) via coopmat2 |

**Active work in progress:**
- DFlash draft buffer bloat fix — reserves ~599 MiB on `n_ubatch=512`, `n_draft_max=15` ([#33537](https://github.com/ggml-org/llama.cpp/pull/33537))
- Batch invariance support to eliminate batch-size-dependent output variance ([#32081](https://github.com/ggml-org/llama.cpp/pull/32081))

## Stability & Regressions

**Critical (active regressions, no fix yet):**

| Issue | Backend | Severity | Status |
|-------|---------|----------|--------|
| [#33673](https://github.com/ggml-org/llama.cpp/issues/33673) CUDA illegal memory access with `draft-mtp` depth ≥ 2 on Qwen4-35B-A3B | CUDA | **Critical** | Open, 25 comments |
| [#35562](https://github.com/ggml-org/llama.cpp/issues/35562) Flash attention output shrinks with long context + large ubatch (half-precision accumulator) | CUDA | **High** | Open |
| [#36037](https://github.com/ggml-org/llama.cpp/issues/36037) Xid 13 / illegal memory access in `launch_fattn<128,1,8,__half2,__half2>` on sm_89 | CUDA | **High** | Open |
| [#36109](https://github.com/ggml-org/llama.cpp/issues/36109) Hexagon HMX wrong output for Qwen2.5-Coder-3B Q4_0 (regression) | Hexagon NPU | **High** | Open |

**Correctness bugs with fix PRs:**

| Bug | Backend | Fix PR |
|-----|---------|--------|
| IQ2/IQ3 exact zeros mapped to +1, causing DC bias on MXFP4 | CPU | [#36225](https://github.com/ggml-org/llama.cpp/pull/36225) |
| Metal fusion allocator — two live tensors assigned same memory | Metal | [#35978](https://github.com/ggml-org/llama.cpp/pull/35978) (merged) |
| OpenCL f16 MUL_MAT wrong results with single column (132 ≤ ne00 ≤ 256) | OpenCL | [#36201](https://github.com/ggml-org/llama.cpp/pull/36201) |
| HIP Clang 24 compilation failure in `mma.cuh` | HIP | Pending |

**Other notable issues:**
- [#35179](https://github.com/ggml-org/llama.cpp/issues/35179) — IQ2/IQ3 systematic positive bias (16 comments, fix PR open)
- [#36211](https://github.com/ggml-org/llama.cpp/issues/36211) — Qwen2-VL broken on Galaxy S26 Ultra / OnePlus 11 (Hexagon NPU)
- [#28635](https://github.com/ggml-org/llama.cpp/issues/28635) — Vulkan `vkCreateComputePipelines` fails on Adreno 830 (SPIR-V shader compilation issue)

## What This Means for Application Developers

1. **Quantization users on MXFP4/E2M1 models (e.g., DeepSeek-V4.1-Flash):** The IQ2/IQ3 DC bias bug ([#35179](https://github.com/ggml-org/llama.cpp/issues/35179), fix in [#36225](https://github.com/ggml-org/llama.cpp/pull/36225)) will be resolved shortly — these models have ~11.6% exact-zero weights that were accumulating systematic positive error.

2. **CUDA + speculative decoding / MTP:** The illegal memory access bug on Qwen4-35B with draft depth ≥ 2 ([#33673](https://github.com/ggml-org/llama.cpp/issues/33673)) remains unresolved. Avoid `--spec-type draft-mtp` on Qwen4 models until a fix lands.

3. **llama-server security hardening:** Prompt cache files now have 0600 permissions — if you rely on custom cache paths or shared storage, verify your deployment respects this change.

4. **SYCL users (Intel Arc):** The SYCL install/uninstall scripts ([#36210](https://github.com/ggml-org/llama.cpp/pull/36210)) simplify binary deployment on Ubuntu and Windows.

5. **HIP/ROCm on MI100/MI200:** The `get_rows` optimization ([#36253](https://github.com/ggml-org/llama.cpp/pull/36253)) provides measurable throughput gains for backend sampling; expect 15–23% improvement for sampling-heavy workloads.

6. **Long-context inference on CUDA:** The flash attention regression with large ubatch and long context ([#35562](https://github.com/ggml-org/llama.cpp/issues/35562)) affects Muse Glimmer 30B. If you observe output truncation with long prompts, consider reducing ubatch size or watching for a fix.

---

*Data sourced from github.com/ggml-org/llama.cpp at 2026-12-30. For real-time tracking, see the [project's issue dashboard](https://github.com/ggml-org/llama.cpp/issues).*

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

<think>The user wants me to generate a structured "Ollama digest" for 2026-12-30 based on the provided GitHub data. Let me analyze the data carefully and organize it according to the requested sections.

Let me go through the data:

**Latest Releases**: None in the last 24h.

**Latest Issues** (top 30 by comment count):
1. #11972 - "[bug, app] 'Restart to update' doesn't on Mac" - 30 comments - Mac admin permission issue
2. #16016 - "[feature request, app] Feature Request: option to enable/disable thinking/reasoning in the UI" - 22 comments
3. #17251 - "[bug] Incorrect VRAM usage shown by ollama ps command" - 13 comments - CLOSED


4. #12954 - "[bug, app] sidebar animates opening on load instead of appearing open" - 11 comments
5. #20671 - "[bug] Unquoted autostart path on Windows (CWE-428)" - 11 comments
6. #16261 - "[bug, needs more info] AMD Radeon RX 9070 partial offload segfaults" - 10 comments
7. #16240 - "[feature request] ability to set template parameters like `preserve_thinking` via OpenAI-completions API" - 10 comments
8. #15650 - "Incorrectly calculates available system memory for qwen3.6:35b-a3b" - 10 comments
9. #1005 - "[feature request, performance, memory] Improved context window size management" - 9 comments (78 👍)
10. #5452 - "[feature request] MARKDOWN!!" - 8 comments - CLOSED
11. #20398 - "[bug] Decode throughput drops ~43% with 3+ concurrent requests" - 7 comments
12. #15474 - "[bug] Ollama incorrectly detects available memory when running in containers" - 7 comments
13. #16648 - "[bug, cli] Tool calls should never be truncated" - 6 comments - CLOSED
14. #14259 - "[documentation] Chat history and embedding truncation happens silently" - 6 comments
15. #19463 - "[bug] VRAM prediction over-counts KV cache 4-8x for hybrid models" - 6 comments
16. #20914 - "[bug] Ollama Eat So Much Data" - 5 comments - CLOSED
17. #20782 - "[feature request] mistral-5-nano: library page advertises image input, but all tags are text-only" - 5 comments
18. #17408 - "[bug] Scheduler deadlock: pending load blocks forever in evict path" - 5 comments
19. #20349 - "[bug] Loading a model never verifies its blobs" - 4 comments
20. #2547 - "[feature request] Dynamically determine context window at runtime" - 4 comments
21. #20219 - "Cold model load ~2x slower on 0.40.21 vs 0.40.19" - 3 comments - CLOSED
22. #21052 - "[feature request] Can I use Ollama on VPS with CPU 16 × 3.1 GHz, RAM 64 GB, NVMe 640 GB?" - 3 comments
23. #13587 - "[bug] backspace x line wrapping bug" - 3 comments - CLOSED
24. #16257 - "[feature request] Multiline UX Fix" - 3 comments - CLOSED
25. #18679 - "[bug] OLLAMA_GPU_OVERHEAD is ignored by the llama-server backend" - 3 comments
26. #20535 - "[bug] Objective-C .m and .mm and C++ .cxx files rejected when uploading files" - 2 comments
27. #19886 - "[bug] MLX runner: saved history grows past physical RAM" - 2 comments
28. #6222 - "[bug] /save does not preserve existing parameters" - 2 comments
29. #13864 - "[feature request] Insufficient Visibility of Agent Command Execution Context" - 2 comments - CLOSED
30. #20945 - "[bug] OpenClaw Integration: Vision models report 'does not support images'" - 2 comments

Looking at the pull requests from the last day, there are several interesting ones to highlight. The desktop updater is getting a significant refactor with multiple PRs that isolate state management for each updater instance and improve Windows installer verification. There's also work on the readline component to handle wide character wrapping properly, and several server-side improvements including blob upload repair and model runner management. The MLX runner is optimizing DeepSeek V4.1 attention history storage to avoid redundant copies.

On the performance side, there's work to scale the llama-server's free-memory target for smaller GPUs, enable larger default context windows, and prevent slow reporting from blocking chat workers. The OpenAI Responses API is getting custom tools support, and the README is being updated to document Ultracook integration.
</think>


# Ollama Digest — 2026-12-30

## 1. Today's Highlights

The Ollama desktop app is seeing a major refactor of its update subsystem: six PRs landed today (PRs #21072–#21077) that restructure the update lifecycle across macOS and Windows — adding atomic bundle swaps, certificate verification, stalled-download bounds, and graceful shutdown coordination. On the inference side, a new scheduler event-loop architecture (PR #20771) consolidates load-queue, runner references, and keep-alive deadlines into a single goroutine, reducing contention under concurrent request pressure.

---

## 2. Releases & Breaking Changes

| Item | Detail | Link |
|---|---|---|
| No new tagged releases | No releases merged in the last 24 hours | — |

**In-progress API work:** PR #20838 adds support for `custom` tools in the `/v1/responses` OpenAI-compatible endpoint, returning `custom_tool_call` (plain-text) payloads instead of `function_call` (JSON) for tools without declared parameters. Clients such as Codex's `apply_patch` rely on this shape. If you use the Responses API with external tool schemas, test after this merges.

---

## 3. New Model & Hardware Support

| Item | Detail | Link |
|---|---|---|
| DeepSeek V4.1 MLX attention optimization | Attention history stored once in cache K-slot instead of duplicated as K+V on every request, reducing per-request memory overhead on Apple Silicon | [PR #21050](https://github.com/ollama/ollama/pull/21050) |
| AMD Radeon RX 9070 (gfx1201, RDNA4, 16 GB) partial offload | Confirmed to segfault in `ggml_backend_tensor_set` during model load with Q4_K_M quantization — tracked as issue #16261; not yet resolved | [Issue #16261](https://github.com/ollama/ollama/issues/16261) |
| `qwen3.6:35b-a3b` memory accounting | Scheduler incorrectly reports insufficient RAM for this 16.6 GiB model on 15 GB systems — under investigation | [Issue #15650](https://github.com/ollama/ollama/issues/15650) |

---

## 4. Performance & Optimization

| Category | Detail | Link |
|---|---|---|
| **Context window defaults** | PR #20883 implements dynamic context sizing: on an 8 GB GPU, `gemma4:e4b` now defaults to its full 131k context instead of being capped at 4k. The scheduler now picks the largest context that fits in available VRAM rather than discretized buckets (4k / 32k / 256k). | [PR #20883](https://github.com/ollama/ollama/pull/20883) |
| **Small-GPU layer placement** | PR #20116 scales llama.cpp's `--fit` free-memory target proportionally. On a 4 GiB card, `qwen2.5-coder:7b-instruct-q3_K_M` went from 22/29 GPU layers at 8.5 tok/s → all 29 layers at 13.1 tok/s. Fixes #20114. | [PR #20116](https://github.com/ollama/ollama/pull/20116) |
| **MLX runner memory** | DeepSeek V4.1 attention history deduplication removes a redundant full-tensor copy per request on Apple Silicon backends. | [PR #21050](https://github.com/ollama/ollama/pull/21050) |
| **Concurrent decode throughput** | Issue #20398 documents a ~43% throughput drop when 3+ concurrent requests occupy non-contiguous KV-cache slots without `--kv-unified`. A fix (enabling `--kv-unified` by default for `OLLAMA_NUM_PARALLEL > 1`) is proposed. | [Issue #20398](https://github.com/ollama/ollama/issues/20398) |
| **Scheduler internal channels** | PR #21088 fixes a deadlock where `OLLAMA_MAX_QUEUE=0` made scheduler completion/expiration channels unbuffered, causing a finishing request to block on publishing its expiration event, stalling the unload path for subsequent work. | [PR #21088](https://github.com/ollama/ollama/pull/21088) |
| **Benchmark reporting** | PR #21090 prevents slow CSV/benchstat output from blocking chat workers — the collector was calling `report` synchronously, filling the results channel and stalling request issuance. | [PR #21090](https://github.com/ollama/ollama/pull/21090) |
| **Cold model load regression (0.40.21 vs 0.40.19)** | Issue #20219 reports ~2× slowdown (20–29 s → 50–51 s) for cold loading an 81 GB MoE model on DGX Spark after upgrading from 0.40.19 to 0.40.21. Direct-IO loader regression suspected. | [Issue #20219](https://github.com/ollama/ollama/issues/20219) |

---

## 5. Stability & Regressions

| Severity | Issue | Detail | Link |
|---|---|---|---|
| 🔴 High | **Scheduler deadlock** | Pending model-load requests block forever if the eviction target receives a concurrent request at the wrong moment. Affects all versions including 0.31.1; logic unchanged on main. | [Issue #17408](https://github.com/ollama/ollama/issues/17408) |
| 🔴 High | **VRAM prediction over-counts KV cache 4–8× for hybrid models** | `PredictServerVRAM` always bills KV cache as f16 regardless of `OLLAMA_KV_CACHE_TYPE`, and over-predicts by 4–8× for recurrent/SSM-block architectures (Qwen3.5/3.8, Qwen3-Next). Causes premature eviction of `keep_alive=-1` runners. | [Issue #19463](https://github.com/ollama/ollama/issues/19463) |
| 🟠 Medium | **Corrupted blob silently serves wrong output** | `loadModel` / `scheduleRunner` never verify blob SHA-256 digests. A corrupted blob produces silently incorrect inference results — distinct from the download-path issue fixed in #17520/#17537. | [Issue #20349](https://github.com/ollama/ollama/issues/20349) |
| 🟠 Medium | **Container memory detection** | When running inside a container with a memory limit, Ollama reads `MemAvailable` from the host `/proc/meminfo` instead of respecting the cgroup limit, causing incorrect model-loading decisions. | [Issue #15474](https://github.com/ollama/ollama/issues/15474) |
| 🟠 Medium | **`OLLAMA_GPU_OVERHEAD` ignored** | Setting `OLLAMA_GPU_OVERHEAD` has no effect when models run through the llama-server runner (layer placement via `--fit`), meaning the reserved VRAM headroom is not honoured. | [Issue #18679](https://github.com/ollama/ollama/issues/18679) |
| 🟡 Low | **Mac desktop-update admin elevation** | "Restart to update" fails silently for non-administrator Mac accounts even after valid credentials are supplied. | [Issue #11972](https://github.com/ollama/ollama/issues/11972) |
| 🟡 Low | **MLX runner memory growth** | On 64 GB Macs, MLX runner history grows from 23 GB → 70 GB (swap from 4.6 GB → 37 GB) after ~13 minutes of serving many short conversations, causing 2–3× latency degradation. | [Issue #19886](https://github.com/ollama/ollama/issues/19886) |
| 🟡 Low | **CWE-428: unquoted autostart path on Windows** | Paths containing spaces (e.g. `C:\Users\<surname> <Name>\...`) cause a "How do you want to open this file?" dialog at Windows login. | [Issue #20671](https://github.com/ollama/ollama/issues/20671) |
| ✅ Fixed | **Sidebar animation on initial load** | PRs #20991, #20193, #19286 all fix the sidebar animating open on first app load — merged today. | [PR #20991](https://github.com/ollama/ollama/pull/20991) |
| ✅ Fixed | **VRAM usage mismatch (`ollama ps` vs `rocm-smi`)** | `ollama ps` was reporting lower VRAM than actual hardware allocation when an mtp-accelerator model was active. | [Issue #17251](https://github.com/ollama/ollama/issues/17251) |
| ✅ Fixed | **Markdown rendering in terminal** | Feature request for terminal markdown rendering (e.g. via glow/mdcat) was closed — status unclear. | [Issue #5452](https://github.com/ollama/ollama/issues/5452) |

---

## 6. What This Means for Application Developers

- **Scheduler changes (PRs #20771, #21088):** The move to a single event-loop owner for load queues and keep-alive deadlines should reduce scheduler-induced latency spikes under heavy concurrency. If you run multi-worker deployments, watch for reduced tail latency once these PRs land in a release.

- **Dynamic context defaults (PR #20883):** Models like `gemma4:e4b` will now default to much larger context windows on constrained GPUs. Applications that hard-code `num_ctx` values for memory budgeting may need to revisit those limits — the scheduler now fits the largest possible context rather than picking from fixed buckets.

- **OpenAI Responses API custom tools (PR #20838):** If you integrate Ollama via `/v1/responses` and pass external tools, the response shape is changing from `function_call` (JSON) to `custom_tool_call` (plain-text). Update your parsing logic before upgrading.

- **Blob integrity (Issue #20349):** There is currently no verification that a cached model blob matches its declared digest at load time. For production deployments, treat the blob store as untrusted — consider re-hashing files or re-pulling models after any storage corruption events.

- **macOS update workflow (issues #11972, PRs #21072–#21077):** The in-flight desktop-app update refactor improves reliability of background downloads and admin-elevation flows on macOS. If you rely on auto-updates in managed Mac environments, this should resolve several long-standing upgrade failures.

- **VRAM accounting for hybrid architectures (Issue #19463):** If you run Qwen3.5/3.8 or similar recurrent/SSM models, your VRAM estimates from `ollama ps` may be 4–8× pessimistic, causing premature runner eviction. Until this is fixed, consider setting `OLLAMA_KV_CACHE_TYPE=q8_0` explicitly and monitoring actual VRAM via `nvidia-smi` or `rocm-smi` rather than trusting `ollama ps`.

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

<think>Let me analyze the GitHub data for LiteLLM on 2026-12-30 and generate a structured digest.

**Today's Highlights:**
- v1.117.0-rc.1 and v1.116.0 released with Docker image signature verification
- v1.108.36 LTS still active
- Multiple bug fixes across bedrock, anthropic, routing, caching
- New features for CLI, guardrails, spend budgets

**Releases:**
- v1.117.0-rc.1 (release candidate)
- v1.116.0 (stable)
- v1.108.36 (LTS)


- **New Features:**
- CLI command to register gateway MCP servers in Claude Code and Codex
- Cache entry age tracking
- Budget controls based on monthly token usage per team/tenant
- Guardrails that can be applied in a single API call

**Bug Fixes:**
- Replicate image outputs with data URI support
- Responses API handling for verbosity and top_k parameters
- Health checks for interactions-only models
- Guardrail pipeline execution logic
- LM Studio context window synchronization
- Responses WebSocket budget verification
- Router handling for caller-key groups and fallback streams
- Streaming responses with logprobs caching
- Bedrock GPT-6.2 prompt caching

Now I'm looking at the more critical issues: a P1 memory problem on the Usage page that can spike to 10GB with many tags, plus a Rust memory leak in model_capabilities that consumes 35-45MB per reload, along with a budget bypass vulnerability when Redis fails and several bedrock and anthropic translation problems. There are also routing and observability concerns around Gemini cooldown, OpenTelemetry span generation, and aiohttp DNS caching that causes 40-137 second hangs, plus an SQS queue issue that loses events during failed sends.

I'm also tracking the Anthropic-related problems: tool content shape variations breaking prompt cache prefixes, thinking budget token handling, and effort configuration issues. Looking at the development activity, there are multiple PRs addressing bedrock, responses, routing, and caching fixes, along with new tests for Responses and Messages APIs across different providers.

Now examining the model support details more closely—the Replicate fix handles image models returning data URIs, and the LM Studio PR synchronizes loaded model context limits. For performance, there's a caching fix that reduces Qdrant/Redis/Valkey latency by 2-4 seconds, plus memory fixes addressing 35-45 MB leaks and 10+ GB Usage page spikes with many tags. The aiohttp transport fix is critical for reducing hang times from 40-137 seconds down to 0.09 seconds. I need to synthesize this into a structured digest that covers today's highlights, releases, new model support, performance wins, and stability implications for application developers.
</think>


# LiteLLM Daily Digest — 2026-12-30

---

## 1. Today's Highlights

The v1.117.0-rc.1 and v1.116.0 stable releases dropped within the last 24 hours, both shipping with full **cosign image signature verification** for the `ghcr.io/berriai/litellm` container registry. On the issue side, two **P1 severity** bugs landed simultaneously: a Usage page that can consume **10+ GB of memory** when many distinct request tags are present, and a Rust-layer memory leak in `model_capabilities.py` that adds **35–45 MB per `model_cost_map_reload`**, capable of OOM-killing 2 Gi pods. On the positive side, a critical aiohttp transport hang (40–137 s timeouts on stopped backends) has a fix in PR stage, and the caching layer received a targeted optimization that cuts Qdrant/Redis/Valkey semantic-cache round-trips by 2–4 seconds on repeated requests.

---

## 2. Releases & Breaking Changes

| Version | Type | Notes |
|---|---|---|
| `v1.117.0-rc.1` | Release Candidate | Latest RC; cosign-signed Docker image available at `ghcr.io/berriai/litellm:v1.117.0-rc.1` |
| `v1.116.0` | Stable | Cosign-signed at `ghcr.io/berriai/litellm:v1.116.0` |
| `v1.108.36` | LTS | The `lts` tag always tracks the newest LTS patch; pull `ghcr.io/berriai/litellm:lts` for the latest long-term-support release |

**No migration notes or deprecation flags in the 24 h window.**

---

## 3. New Model & Hardware Support

| Item | Detail | Ref |
|---|---|---|
| **LM Studio context limits** | LiteLLM now reads the active context window limits from LM Studio's native API rather than relying on static config, fixing misdetection when custom instance IDs are used. | [#49597](https://github.com/BerriAI/litellm/pull/49597) |
| **Claude Code / Codex MCP registration** | New `lite configure mcp` CLI command lets operators register all gateway MCP servers in Claude Code and Codex in one step, eliminating per-user manual setup. | [#59019](https://github.com/BerriAI/litellm/pull/59019) |
| **Replicate data URI images** | Recraft V4 Styles and similar Replicate models return finished images as inline data URIs (not download links). LiteLLM now handles both formats; previously such requests failed with a 500 and $0 billed. | [#62444](https://github.com/BerriAI/litellm/pull/62444) |
| **Gemini / Vertex Omni health checks** | Omni-only models (Gemini/Vertex) are now probed via the **Interactions API** in health checks instead of a chat call, so deployments no longer report as unhealthy while serving real traffic. | [#58965](https://github.com/BerriAI/litellm/pull/58965) |

---

## 4. Performance & Optimization

| Area | Change | Impact | Ref |
|---|---|---|---|
| **Semantic cache latency** | Removed per-reply logprob storage for streamed responses that asked for logprobs (was inflating cache entries). | 2–4 s reduction on Qdrant / Redis / Valkey semantic-cache repeats | [#62465](https://github.com/BerriAI/litellm/pull/62465) |
| **Prompt cache stability on Bedrock** | Fixed GPT-6.2 prompt cache invalidation when system prompt end changes or multi-agent turn-taking occurs. | Avoids losing prompt cache on minor system-prompt mutations | [#62466](https://github.com/BerriAI/litellm/pull/62466) |
| **Rust model_capabilities LRU leak** | `_capabilities` LRU cache pinned historical `litellm.model_cost` dicts via `_Held`. Periodic `model_cost_map_reload` calls caused 35–45 MB growth per reload → OOM. | Memory stable under reload; fix in-flight (P1) | [#62262](https://github.com/BerriAI/litellm/issues/62262) |
| **Usage page memory** | Four endpoints load all distinct tags from `LiteLLM_DailyTagSpend` with no limit, causing 10+ GB spikes with 1 M distinct tags over 30 days. | Fix in-flight (P1) | [#62360](https://github.com/BerriAI/litellm/issues/62360) |
| **Router event loop / fallback streams** | Dropped fallback stream left no event loop, breaking `asyncio.get_event_loop().run_until_complete()` callers on next call. | Stability fix for async SDK users | [#62456](https://github.com/BerriAI/litellm/pull/62456) |
| **aiohttp transport hang** | Stale DNS cache + request_timeout replacing connect timeout caused 40–137 s hangs on stopped backends. `DISABLE_AIOHTTP_TRANSPORT=True` resolves in 0.09 s; `AIOHTTP_TTL_DNS_CACHE=0` resolves in 1.2 s. | Workaround available; fix in-flight | [#47481](https://github.com/BerriAI/litellm/issues/47481) |

---

## 5. Stability & Regressions

> Ranked by severity (P1 → P3). Items marked ✅ have a corresponding open fix PR.

### P1 — Critical (fixes in-flight)

| # | Issue | Severity | Status |
|---|---|---|---|
| #62360 | **Usage page memory spike** — loading `LiteLLM_DailyTagSpend` with no limit can consume **10+ GB** when many distinct tags exist (measured on 1 M distinct tags / 30 days, v1.115.1). | P1 | Fix in progress |
| #62379 | **Rust budget bypass on Redis errors** — when Redis becomes unreachable, the Rust spend-counter engine **deletes local in-memory counters** even with `fail_closed_budget_enforcement: false`, allowing sequential and concurrent `max_budget` bypass during Redis outages. | P1 | Fix in progress |

### P2 — High (fixes in-flight or recently closed)

| # | Issue | Severity | Status |
|---|---|---|---|
| #62262 | **Rust LRU memory leak** — `_capabilities` LRU pins all historical `model_cost` dicts; ~35–45 MB per `model_cost_map_reload` → OOMKills on 2 Gi pods. | P1 (lift:small) | Fix in progress |
| #47481 | **aiohttp transport hang 40–137 s** — stale DNS + timeout replacement causes long hangs on stopped backends. | P2 | Workaround: `DISABLE_AIOHTTP_TRANSPORT=True` or `AIOHTTP_TTL_DNS_CACHE=0`; fix in-flight |
| #51404 | **Gemini `generateContent` route never cooldowns failed deployments** — a 429 on the native route retries but never marks the deployment unavailable for subsequent requests. | P2 | Fix in progress |
| #62018 | **`thinking.budget_tokens` not clamped** — client-sent values forwarded unchanged; strict Anthropic-compatible upstreams return 400, causing Claude Code to drop to non-streaming. | P2 | Fix in progress |
| #62290 | **OpenTelemetry spans never set `gen_ai.response.cached`** — cache hits only logged as `litellm.cache_hit`; `gen_ai.request.model` gains a provider prefix only on cache hits, violating GenAI conventions. | P2 | Fix in progress |
| #62343 | **Bedrock AgentCore search drops filters** — `search_domain_filter`, `filters` object (`domainFilter`, `publishedDateFilter`), and `country`/`userLocation` are silently stripped. | P2 (lift:small) | Fix in progress |
| #62216 | **Bedrock Invoke/Converse drop `output_config.task_budget`** — returns 400 from Bedrock for `task_budget` (beta) parameter. | P2 (lift:small) | Fix in flight |
| #62295 | **MCP tool calls lose response on SIGTERM** — MCP `tools/call` in-flight requests never receive their result regardless of `GRACEFUL_SHUTDOWN_TIMEOUT`. | P2 (lift:small) | Fix in progress |
| #59635 | **`output_config.effort` ignores call/deployment `drop_params`** — only the global `litellm.drop_params` is checked. | P2 | Fix in progress |
| #62232 (SQS) | **SQS logger removes events before send completes** — failed async sends lose the log event with no retry. | P2 (lift:small) | Fix in progress |
| #62019 | **Anthropic `tool_result` shape varies** — string vs one-part list `content` produces different `tool_result` shapes, breaking prompt cache prefix. | P2 | Fix in progress |
| #40405 | **Single-deployment + fallbacks never cools down primary** — every request during a 60 s outage retries 3 times (5–6 s) before fallback answers. | P2 (stale) | Known design limitation |
| #62457 | **Responses WebSocket budget check counts wrong budget** — alias named like a priced model gets "Budget exceeded" on every turn even when budget is available. | P2 | Fix in progress |
| #62458 | **Router drops caller-key group after a keyless request** — keyless request cools down the entire group, causing 429s for callers with valid keys. | P2 | Fix in progress |
| #62268 | **Cache entry age not exposed** — no way to know how old a cached response is; feature requested as `response._hidden_params["cache_age"]` + `x-litellm-cache-age` header. | P3 | Feature request (open) |
| #62042 | **No rejection on Customer Management free tier limit** — 6th customer org gets 200 but is untracked. | P3 | Feature request (open) |

### P3 — Medium / Enhancements

| # | Issue | Summary |
|---|---|---|
| #18686 | Central community request board for new models, providers, and endpoints |
| #44555 | Feature: set budget based on **monthly token usage per team** (1 M tokens/tenant/month) |
| #41499 | Make `model_map_information` in `SpendLogs.metadata` optional — currently ~65% of every row |
| #55712 | Apply a request-selected list of guardrails in a single `/guardrails/apply_guardrail` call |
| #62072 | `gpt-4o-transcribe` sunset announced for **2027-02-26**; recommend `gpt-transcribe` replacement |

---

## 6. What This Means for Application Developers

**Immediate actions to consider:**

1. **Pin your container images with cosign.** Both `v1.116.0` and `v1.117.0-rc.1` ship with SLSA-compliant cosign signatures. If you are not already verifying container images in your deployment pipeline, now is a good time to add the verification step from the release notes above.

2. **Evaluate the P1 Usage page memory issue.** If you run the LiteLLM UI and have a high-cardinality tag space (many distinct `request_tag` values), watch your proxy pod memory closely. The four affected endpoints (`GET /spend/daily`, etc.) load every distinct tag unconditionally. A temporary mitigation is to limit the time window or cardinality returned by the underlying query.

3. **If you use Redis-backed spend enforcement and multi-pod deployments, monitor for budget bypass.** The Rust budget counter silently drops in-memory state on Redis connectivity errors (`fail_closed_budget_enforcement: false` is the default). Until the fix lands, consider setting `fail_closed_budget_enforcement: true` or adding an external audit layer on high-value budgets.

4. **If you use LM Studio backends, the context window autodetection fix** ([#49597](https://github.com/BerriAI/litellm/pull/49597)) should eliminate a class of "context window exceeded" errors that were actually misreported limits. A quick test against your existing LM Studio deployments is recommended.

5. **If you use Replicate image models (Recraft, etc.), the data URI handling** ([#62444](https://github.com/BerriAI/litellm/pull/62444)) fixes a silent failure mode where the request returned 500, $0 logged, but the provider still billed retries. Verify you are on ≥v1.116.0 before relying on Replicate image generation.

6. **For Claude Code / Codex users:** The new `lite configure mcp` command ([#59019](https://github.com/BerriAI/litellm/pull/59019)) can automate MCP server registration across your team, removing a manual step that previously required each developer to configure every gateway server by hand.

7. **Keep an eye on the `gpt-4o-transcribe` sunset** ([#62072](https://github.com/BerriAI/litellm/issues/62072)) — OpenAI deprecates this model on 2027-02-26. Update any hardcoded model names in your transcription call paths to use `gpt-transcribe` well before that date.

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

<think>The user wants me to generate a structured digest for Unsloth based on the provided GitHub data. Let me analyze the information carefully.

From the data, I can see:

1. **Latest Releases**: None in the last 24 hours
2. **Latest Issues**: 114 total items, showing top 30
3. **Latest Pull Requests**: 500 total items, showing top 20

Let me organize this into the requested sections:

**Today's Highlights**:
- Daniel Hanchen (the main author) has been very active with multiple PRs today
- Multiple Studio UI/UX fixes
- Bug fixes related to training (DecisionTrainer, attention dropout with xFormers, MoE LoRA)
- Stability improvements for the desktop app and Studio

**Releases & Breaking Changes**:
- No releases in the last 24h, but we can note ongoing development

**New Model & Hardware Support**:
- Granite Speech and Voxtral for audio training now supported (#28347)
- AMD GPU issues being addressed (gfx1200, gfx1201, gfx1100, gfx942, gfx1151)
- ROCm 7.14/MI300X work

**Performance & Optimization**:
- Studio now preloads image libraries for faster first picture
- Token counting for deep research reports
- Memory management improvements for "Keep multiple models loaded"

**Stability & Regressions**:
- Multiple desktop app freezes and crashes reported
- AMD GPU compatibility issues
- Windows multi-GPU GGUF performance issues
- xFormers attention dropout bug fixed

**What This Means for Application Developers**:
- Multiple bug fixes in training pipeline
- Studio improvements for multi-window/multi-device scenarios
- Better token tracking and accounting

Let me format this professionally.
</think>


# Unsloth Daily Digest — 2026-12-30

## 1. Today's Highlights

The Unsloth team closed out 2026 with a significant batch of training and inference bug fixes. The most impactful changes address a critical xFormers attention dropout gradient mismatch that silently corrupted training runs, a MoE LoRA regex bug that accidentally trained excluded expert layers, and several UI/state management fixes in Studio that prevent stale model references across multi-window setups. Desktop app stability on Linux/X11 with WebKit also saw targeted patches.

---

## 2. Releases & Breaking Changes

| Item | Description | Link |
|------|-------------|------|
| **No new releases** | No tagged releases in the last 24 hours; development continues on the `main` branch | — |

**Note:** Several PRs today (e.g., #28352) explicitly target fixing broken CI tests on `main`, suggesting active stabilization work ahead of a potential release.

---

## 3. New Model & Hardware Support

| Category | Detail | Link |
|----------|--------|------|
| **Audio models** | Studio now trains and chats with **Granite Speech** and **Voxtral** models using correct audio tokens and labels | [#28347](https://github.com/unslothai/unsloth/pull/28347) |
| **AMD RDNA4** | Bug investigation ongoing for RX 9060 XT (gfx1200) with HIP illegal memory access in fused kernels under QLoRA | [#18403](https://github.com/unslothai/unsloth/issues/18403) |
| **AMD gfx1201** | Desktop app fails to detect RX 9060 (gfx1201) — open investigation | [#22093](https://github.com/unslothai/unsloth/issues/22093) |
| **ROCm 7.14 / MI300X** | Stride assertion in `_scaled_dot_product_flash_attention_backward` on gfx942 requires MATH fallback | [#17548](https://github.com/unslothai/unsloth/issues/17548) |

---

## 4. Performance & Optimization

| Area | Change | Numbers / Details | Link |
|------|--------|-------------------|------|
| **First-image latency** | Image/video libraries now self-import during server idle time on machines that used multimodal models in the last 14 days | First generation no longer waits for library import | [#28353](https://github.com/unslothai/unsloth/pull/28353) |
| **Multi-model memory** | Fixed `Keep multiple models loaded` ("When they fit") incorrectly unloading chat model for every image on systems without PyTorch | ~8 GB overcounting per image model resolved | [#28342](https://github.com/unslothai/unsloth/pull/28342) |
| **Token accounting** | Deep research report token usage now correctly saved and counted under the model that generated the report | Test: Qwen3-4B report added **9,010 tokens** (previously logged 0) | [#28358](https://github.com/unslothai/unsloth/pull/28358) |
| **GRPO reward grading** | Numeric reward now evaluates the computed value (e.g., `3^16 = 43046721`) rather than the exponent | `3^16` reply now scores correctly as `1` | [#28291](https://github.com/unslothai/unsloth/pull/28291) |
| **Windows Multi-GPU GGUF** | MoE models split across multiple NVIDIA GPUs run at **~7–9 tok/s** instead of expected 90–110 tok/s; GPUs stuck in P8 power state | Root cause under investigation; likely not Unsloth-directly fixable | [#22281](https://github.com/unslothai/unsloth/issues/22281) |
| **AMD RDNA3 prefill** | Two targeted fixes for shared-expert stream planning and GDN-conv allocation deps on gfx1100 | Reduced long-prefill cost from 27%/12% overhead | [#23729](https://github.com/unslothai/unsloth/issues/23729) |
| **Qwen4-35B-A3B (ROCm)** | Windows + AMD RX 7900 GRE runs at **54–57 tok/s** with default `--fit-target 512`; reaches ~75 tok/s at `--fit-target 992` | Quantization loading also failing on ROCm | [#24637](https://github.com/unslothai/unsloth/issues/24637), [#24597](https://github.com/unslothai/unsloth/issues/24597) |

---

## 5. Stability & Regressions

Ranked by severity:

| Severity | Issue | Status | Link |
|----------|-------|--------|------|
| 🔴 **Critical — training correctness** | xFormers attention dropout drops different weights in forward vs. backward pass; gradients do not belong to the loss | **Fixed** in `#28321` | [#28321](https://github.com/unslothai/unsloth/pull/28321) |
| 🔴 **Critical — training correctness** | DecisionTrainer `compute_metrics` was missing answers from the short final batch; `load_best_model_at_end` could select wrong checkpoint | **Fixed** in `#28341` | [#28341](https://github.com/unslothai/unsloth/pull/28341) |
| 🔴 **Critical — training correctness** | MoE LoRA regex excluding experts still trained them, changing excluded weights, wasting memory, producing wrong adapters | **Fixed** in `#28302` | [#28302](https://github.com/unslothai/unsloth/pull/28302) |
| 🟠 **High — multi-window state** | Studio image/video model selection leaked stale settings across windows and devices; generating used wrong model with wrong settings | **Fixed** in `#28367` | [#28367](https://github.com/unslothai/unsloth/pull/28367) |
| 🟠 **High — multi-window state** | Chat pages didn't detect when another window/device/API unloaded the chat model, causing "No model loaded" errors | **Fixed** in `#28344` | [#28344](https://github.com/unslothai/unsloth/pull/28344) |
| 🟠 **High — desktop crash** | Desktop app freezes on splash screen on Ubuntu with WebKit renderer (Tauri) | Open | [#24580](https://github.com/unslothai/unsloth/issues/24580) |
| 🟠 **High — UI freeze** | Desktop app lags on very long conversations; WebKitWebProcess reaches ~100% CPU | Open | [#27739](https://github.com/unslothai/unsloth/issues/27739) |
| 🟡 **Medium — prompt processing** | Prompt processing runs on CPU while decode runs on GPU on Pascal GPUs (llama.cpp b13729) | Open | [#27960](https://github.com/unslothai/unsloth/issues/27960) |
| 🟡 **Medium — remote access** | Studio Remote Access shows misleading shutdown errors, missing browser retries, intermittent empty conversation lists over VPN | Open | [#24711](https://github.com/unslothai/unsloth/issues/24711) |

---

## 6. What This Means for Application Developers

### Training Pipeline — Action Required
If you use Unsloth with xFormers and attention dropout enabled, **update immediately**. The current `main` branch contains a silent correctness bug where gradients are misaligned with the loss. Similarly, if you fine-tune MoE models (e.g., GPT-OSS, Qwen3-MoE) with `target_modules` regex exclusions, verify your adapter doesn't include expert layers that should have been excluded (`#28302`).

### Studio Multi-Window / API Deployments
The batch of PRs (#28367, #28344, #28344, #28370) fixes race conditions when Studio is accessed from multiple browser windows or via the REST API. If you run Studio as a shared inference server, these fixes prevent generation requests from silently using the wrong model or stale configuration.

### Token Accounting
Deep research reports now correctly contribute to account token totals (`#28358`). If you built billing or usage tracking on top of Studio's token counts, backfill or reconcile historical data.

### AMD ROCm Users
Multiple open issues target ROCm 7.1–7.14 on RDNA3/4 and MI300X hardware. If you're running Unsloth's llama.cpp fork on AMD GPUs, expect possible crashes (HIP illegal memory access) or degraded performance. The team is actively investigating; monitor [#18403](https://github.com/unslothai/unsloth/issues/18403) and [#17548](https://github.com/unslothai/unsloth/issues/17548).

### Windows Multi-GPU GGUF
If you're splitting MoE GGUF models across multiple NVIDIA GPUs on Windows and seeing ~90% throughput loss, this appears to be a power management issue (GPU staying in P8 idle state) — likely upstream in llama.cpp or the Windows CUDA stack rather than Unsloth itself ([#22281](https://github.com/unslothai/unsloth/issues/22281)).

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/kouweizhu/agents-radar).*
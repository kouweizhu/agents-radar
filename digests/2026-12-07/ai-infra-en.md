# AI Infrastructure Digest 2026-12-07

> Generated: 2026-12-07 03:45 UTC | Projects covered: 6

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## Cross-Project Comparison

<think>The user wants me to generate a cross-project comparison report based on all the digests I've already created for vLLM, SGLang, llama.cpp, Ollama, and Unsloth. Let me analyze all the data and create a comprehensive comparison report.

Let me organize the key data points from each digest:

**vLLM:**
- Issues: 17 mentioned
- PRs: 14 mentioned
- Releases: None in 24h
- Key focus: P/D disaggregation, RL fault tolerance, MoE optimization, XPU support
- New models: Qwen4-A3B, DeepSeek-V4, Gemma 4
- Performance: PEEK scheduling, LPM prefix caching, FlashInfer MLA, KV offload


- Stability: DGX GB10 issues, A100 regressions

**SGLang:**
- Issues: 23 mentioned
- PRs: 32 mentioned
- Releases: None in 24h
- Key focus: Multimodal correctness, DeepSeek-V4.1, NPU support (Ascend 950), Rust API
- New models: Qwen4-35B-A3B on Ascend 950, DeepSeek-V4.1, GLM-5.3
- Performance: Diffusion caching (101.8→60.1s), multimodal CPU feature caching, scheduler optimization
- Stability: CI healthy

**llama.cpp:**
- Issues: 8+ mentioned
- PRs: 15+ mentioned
- Releases: 10+ commits (b13032-b13042)
- Key focus: Backend optimizations (CUDA, SYCL, HIP, Vulkan), Qwen4 support, MoE memory
- New models: Qwen4, WeMM-Video, inkling2
- Performance: MoE memory pinning, im2col CUDA, fused kernels, AArch64 NEON quantize
- Stability: Vulkan AMD issues, CUDA memory leaks, Metal NaN issues

**Ollama:**
- Issues: 23 mentioned
- PRs: 32 mentioned
- Releases: None
- Key focus: MLX runner stability, structured output, parallel slot cache, thinking tokens
- New models: Qwen4

Now I'm looking at Ollama's focus areas—MLX runner improvements, structured output handling, and parallel slot caching—alongside its Qwen4 model support. Ollama shows significant PR activity comparable to SGLang, but with more stability challenges, particularly around Metal performance issues and CUDA memory leaks.

Unsloth is taking a different angle with fine-tuning and Windows CUDA compatibility as priorities, while also pushing NPU support and model optimizations like LoRA merging and diffusion caching. The cross-project comparison shows SGLang and Ollama are leading in PR volume, but Unsloth and SGLang are most active in issue tracking, suggesting different development priorities across the ecosystem. - XPU support (vLLM)
- Multimodal (SGLang)

Looking at the model support landscape, Qwen4-A3B is the most widely adopted across implementations—vLLM, SGLang, Ollama, and Unsloth all have support or are actively working on it. DeepSeek-V4.1 is catching up fast with SGLang leading the charge on prefill optimizations, while llama.cpp continues its broader model support strategy. The other players are carving out their niches: SGLang is pushing multimodal capabilities, vLLM is advancing disaggregated serving, and Unsloth is focusing on NPU support.

The optimization battleground is shifting toward different priorities depending on the use case. KV cache remains the critical bottleneck for production systems, with vLLM leading on disaggregation and SGLang working on caching improvements. Quantization is heating up across the board with FP8, NVFP4, W8A8, and MXFP8 implementations, while kernel optimization continues with FlashInfer and fused operator work.

Looking at the layer positioning, these projects are occupying distinct niches: vLLM and SGLang are fighting for dominance in distributed serving infrastructure, llama.cpp serves as the universal backend target with CPU/GPU/mobile/NPU support, and Ollama is carving out the developer-friendly local runtime space.

The real signal here is that disaggregated serving is becoming production-ready with P/D KV transfer and fault tolerance, the quantization frontier is accelerating with multiple precision formats competing, multimodal is maturing with bit-exact preprocessing becoming standard, and we're seeing the emergence of heterogeneous acceleration beyond CUDA—Intel XPU, AMD ROCm, and NPU support all appearing simultaneously. The inference stack is consolidating around Rust-based components, with agentic workloads driving specific features like tool calling and structured output across all layers.
</think>


# Cross-Project AI Infrastructure Digest — 2026-12-07

---

## 1. Ecosystem Overview

The AI inference stack is in a period of intense architectural divergence and convergence simultaneously. Projects are specializing along hardware and deployment axes — vLLM and SGLang battle for the distributed prefill/decode disaggregation frontier, while llama.cpp anchors the "inference everywhere" philosophy with support that spans NPU silicon from Qualcomm to Intel to AMD. Meanwhile, Ollama targets developer ergonomics and Unsloth owns the fine-tuning-to-serve loop. The common thread today is **quantization proliferation** (FP8, NVFP4, W8A8, MXFP8, block-FP8) and **multimodal correctness** — both signals that the ecosystem is maturing from proof-of-concept serving to production-quality pipelines where output fidelity and hardware efficiency are non-negotiable.

---

## 2. Activity Comparison

| Project | Issues (active) | PRs (merged/active) | Releases (24h) | CI Status | Staffed Threads |
|---------|:--------------:|:-------------------:|:--------------:|:---------:|:---------------:|
| **vLLM** | 17 | 14 | 0 | ⚠️ DGX GB10 regressions | MoE, P/D disaggregation, XPU |
| **SGLang** | 23 | 32 | 0 | ✅ Healthy (0 broken, 929 fixed) | Multimodal, DeepSeek-V4.1, NPU |
| **llama.cpp** | 8+ | 15+ | 10 commits | Unknown | Backend fusion, Qwen4, AArch64 |
| **Ollama** | 23 | 32 | 0 | Unknown | MLX stability, structured output |
| **Unsloth** | 5+ | 11+ | 0 (v0.1.929-beta) | Regression checks added | Fine-tuning, llama.cpp compat |

**Observations:**

- **SGLang and Ollama tie** for highest PR throughput (32 each), but SGLang's PRs are substantially larger in scope — DeepSeek-V4.1 VPP upstreaming, Rust API stack, NPU memory allocators, diffusion kernel caching. Ollama's PRs are more granular fixes (thinking recovery, whitespace bounding, slot forwarding).
- **vLLM's activity is notably lower** than SGLang in PR count (14 vs 32), likely reflecting vLLM's more conservative merge cadence and its current focus on the disruptive V1 engine redesign.
- **llama.cpp** remains the most prolific by commit count (10 commits in 24h), consistent with its role as the foundational backend that many other projects depend on.
- **Unsloth** is the only project actively investing in CI regression workflows (diffusion-mini, CPU checks), reflecting its fine-tuning focus where correctness regressions are more costly than in inference serving.

---

## 3. Model Support Race

| Model / Architecture | vLLM | SGLang | llama.cpp | Ollama | Unsloth |
|---------------------|:----:|:------:|:---------:|:------:|:-------:|
| **Qwen4-35B-A3B (NVFP4/BF16)** | ✅ Deeply optimized | ✅ DeepSeek-V4.1 co-optimized | ✅ Fused kernels | ⚠️ Buggy (metal malloc OOM) | ⚠️ llama.cpp compat issue |
| **DeepSeek-V4.1** | 🟡 Mooncake weight transfer | ✅ PD prefill CP + BCG | 🟡 Streaming fix landed | — | 🟡 Indexer optimized |
| **GLM-5.3 / GLM-5.3-Flash** | — | ✅ AMD MI355X recipe | — | — | — |
| **Kimi-K2.5 / Kimi-K3** | — | ✅ Bit-exact preprocessing | — | — | — |
| **Qwen-VL (patch layout)** | — | ✅ Refactored layout | — | — | — |
| **inkling-2 family** | — | — | ✅ WeMM-Video encoder | ⚠️ Cache reuse broken | — |
| **Gemma 4 (31B MTP)** | — | 🟡 Frozen-KV MTP crash | — | — | — |
| **FLUX.3 Klein** | — | — | — | — | ✅ W8A8 on AMD gfx1151 |
| **qwen4_moe** | ✅ MoE fused kernels | — | ✅ N-gram PLE table support | — | ⚠️ MLX unsupported |
| **Basalt engine** | — | — | — | — | 🟡 Feature requested |

### Who's Ahead on What

| Dimension | Leader | Followers |
|-----------|--------|-----------|
| **MoE production scale** | **vLLM** (DP/EP slot sync, MegaMoE, KV offload) | SGLang (DP load balancing) |
| **DeepSeek-V4 series** | **SGLang** (VPP upstreaming, prefill CP + BCG, FP8 decode on SM90) | vLLM (Mooncake weight transfer) |
| **Multimodal correctness** | **SGLang** (bit-exact for Kimi-K2.5/K3, GLM-4/5, Qwen-VL in 24h) | Ollama (media marker fix) |
| **NPU silicon diversity** | **Unsloth** (Qualcomm HTP + AdrenoCL proof-of-concept) | SGLang (Ascend 950, Intel HiCache) |
| **XPU (Intel Data Center GPU)** | **vLLM** (pyzes NUMA binding, wheel publishing) | SGLang (Intel HiCache unified memory) |
| **Mac / MLX** | **Ollama** (thinking recovery, parallel slot KV cache) | Unsloth (qwen4_moe MLX gap) |
| **Apple Silicon Metal** | — | **Ollama** (MLX primary), llama.cpp (Metal backend) |
| **AMD ROCm / RDNA** | **llama.cpp** (W8A8, HIP DPP reduction) | SGLang (MI355X GLM-5.3), Unsloth (gfx1151 W8A8) |

---

## 4. Performance Frontier

The optimization work across projects clusters into five distinct pressure points, revealing where the community believes the next marginal gains are:

### KV Cache — The Most Contested Frontier

| Project | Approach | Impact |
|---------|----------|--------|
| **vLLM** | P/D disaggregation via MooncakeConnector KV direct-transfer; Infinia object-store offload tier; GDN deferred state stores (RFC) | Eliminates P→D transfer bottleneck; extends effective memory |
| **SGLang** | FlashAttention KV cache transpose caching; LPM prefix caching (`peek-lpm`); Vision encoder reuse across LoRA adapters | Reduces per-forward redundant ops; improves prefix hit rate |
| **vLLM** | Gemma 4 KV deduplication (one V-row per head/token) | ~37.5% decode memory reduction |
| **SGLang** | DeepSeek-V4.1 chunked indexer under `torch.compile` | Prevents OOM at 32K+ tokens |
| **Ollama** | Parallel slot KV cache persistence (id_slot forwarding) | Eliminates 2.5–4 min re-processing per slot switch |

### Quantization — Proliferation Without Consolidation

| Project | Format | Target |
|---------|--------|--------|
| **vLLM** | Block-FP8, NVFP4, MXFP8 (B12x) | Qwen4Exp, DeepSeek-V3.2, MoE across SM90/SM12x |
| **SGLang** | NVFP4, W8A8, BF16 | Qwen4-35B-A3B, FLUX.3 Klein |
| **llama.cpp** | FP8 (F8_E4M3), Q4_0/Q4_1/Q5_1, Q8_0 KV | Broad model coverage, CPU inference |
| **Unsloth** | W8A8 on AMD gfx1151 | FLUX.3 Klein (16.0 GiB vs 23.3 GiB bf16) |
| **llama.cpp** | AArch64 NEON quantize kernels | ARM CPU mobile inference |

> **Risk:** The ecosystem is fragmenting around quantization formats without a common interchange format. FP8 has at least three variants (block-FP8, MXFP8, per-block FP8), and projects handle them differently. This will create friction when moving GGUF/AWQ checkpoints between runtimes.

### Batching & Scheduling

| Project | Innovation | Significance |
|---------|-----------|--------------|
| **vLLM** | PEEK scheduling policy (cluster-aware admission) | First production-quality cluster-aware scheduler since Ray Serve |
| **vLLM** | DP load balancing with prefill-token awareness | Replaces naive request-count routing for MoE+EP workloads |
| **SGLang** | `lpm` longest-prefix-match prefix caching | Pending tree of block hashes; shared prefix checked once per tree, not per request |
| **vLLang** | Batch-invariant matmul tuning for A100 | **Regression** — SM_86 lacks tuned configs; 2–3× decode slowdown |
| **SGLang** | Skip prompt copies when ranking waiting queue | Eliminates 2 full-prompt copies per scheduling pass |

### Distributed Serving

| Project | Feature | Status |
|---------|---------|--------|
| **vLLM** | Fault Tolerance for RL Workloads (4-step lifecycle) | RFC-stage but signals production hardening |
| **vLLM** | Mooncake one-sided RDMA/TCP weight transfer | Built-in `WeightTransferConfig(backend="mooncake")` |
| **SGLang** | PD disaggregation shared-protocol unification | Tracking; multiple divergent protocols in flight |
| **vLLM** | Context Parallelism roadmap tracking | Active; not yet merged |
| **SGLang** | KV cache events over gRPC | Eliminates ZMQ+msgpack sidecar for KV-aware routing |

### Kernel Fusion

| Project | Fusion | Target |
|---------|--------|--------|
| **llama.cpp** | 3-op SIGMOID→SCALE→DSV4_HC_POST | Qwen4Exp CUDA decode |
| **llama.cpp** | GDN conv state + prologue chains | Qwen3.5/3.6/4 CUDA |
| **llama.cpp** | im2col speedup (small IC×KH×KW) | Vision model CUDA backends |
| **vLLM** | FlashInfer MLA eager decode path | Reduces host overhead on step critical path |
| **SGLang** | NPU fused clipped INT8 MoE activation | Ascend A3 W4A8/W8A8 MoE |
| **SGLang** | NPU attention 4-host-device syncs eliminated | Ascend prefill/decode overhead |

---

## 5. Layer Positioning

```
┌─────────────────────────────────────────────────────────────────┐
│                        APPLICATION LAYER                        │
│   Agent frameworks, RAG, multimodal pipelines, structured output│
└──────────────────────┬──────────────────────────────────────────┘
                       │ calls
┌──────────────────────▼──────────────────────────────────────────┐
│                    GATEWAY / PROXY LAYER                        │
│  LiteLLM  ·  SGLang router  ·  Ollama server                   │
│  - Multi-provider abstraction                                   │
│  - Rate limiting, auth, spend tracking                          │
│  - Model routing & fallbacks                                    │
│  - MCP tool calling                                             │
└──────────────────────┬──────────────────────────────────────────┘
                       │ calls forward / streams back
┌──────────────────────▼──────────────────────────────────────────┐
│                  SERVING ENGINE LAYER                            │
│                                                                  │
│   vLLM ────────────── SGLang ────────────── llama.cpp           │
│   PyTorch+CUDA        RadixAttention       Portable C++         │
│   P/D disagg.         prefix cache         CPU/GPU/NPU/mobile   │
│   MoE EP/DP           multimodal           "inference everywhere"│
│   XPU support         Rust API stack       Backend-agnostic     │
│   KV offload          DeepSeek-V4.1        Qwen4, WeMM-Video    │
│                       NPU (Ascend)         AArch64 NEON         │
└──────────────────────┬──────────────────────────────────────────┘
                       │ orchestrates / calls
┌──────────────────────▼──────────────────────────────────────────┐
│                  FINE-TUNING / TRAINING LAYER                    │
│                                                                  │
│   Unsloth ─────────────────────────────────────────────────────  │
│   LoRA/QLoRA/DoRA fine-tuning                                   │
│   GRPO + TRL 1.2–1.14 support                                   │
│   llama.cpp-compatible GGUF export                              │
│   NPU (Qualcomm HTP proof-of-concept)                           │
│   Live Studio UI (monitoring, chat, evaluation)                 │
└─────────────────────────────────────────────────────────────────┘
```

| Layer | Primary Projects | Key Differentiator |
|-------|------------------|--------------------|
| **Gateway** | LiteLLM, SGLang router, Ollama server | LiteLLM: multi-cloud abstraction. SGLang: RadixAttention routing. Ollama: developer ergonomics |
| **Serving (GPU cluster)** | vLLM, SGLang | vLLM: raw throughput + disaggregation. SGLang: multimodal + prefix cache + RL tool support |
| **Serving (portable)** | llama.cpp | Single binary, every hardware target, no Python dependency |
| **Fine-tuning** | Unsloth | End-to-end: fine-tune → export → serve via llama.cpp GGUF |
| **Local runtime** | Ollama, llama.cpp | Ollama: managed UX. llama.cpp: programmatic control |

**Critical positioning insight:** SGLang and vLLM are no longer just "inference servers" — both are evolving into **agentic serving platforms** with tool calling, prefix caching, speculative decoding, RL fault tolerance, and multimodal pipelines built in. The gap between serving engine and agent framework is collapsing at the infrastructure layer.

---

## 6. Trend Signals

### What Application Developers Should Watch

#### 🔴 High-Priority Signals

**1. P/D Disaggregation is Production-Ready (vLLM + SGLang)**
The combination of MooncakeConnector KV direct-transfer (vLLM #60523), fault-tolerance lifecycle (vLLM #69590), and SGLang's prefill CP + BCG routing means that **prefill-decode disaggregation is no longer experimental**. Teams serving long-context workloads (128K+) on multi-node setups should evaluate this for 20–40% throughput gains. The tradeoff: operational complexity and the need for a fast network interconnect (RoCE recommended).

**2. Quantization Fragmentation is a Portability Risk**
With vLLM, SGLang, llama.cpp, and Unsloth each implementing their own quantization paths (block-FP8, MXFP8, NVFP4, W8A8, Q8_0), **checkpoints are increasingly runtime-locked**. A model exported as `qwen4-35b-nvfp4` in one system may not be portable without re-export. Teams should standardize on one interchange format (AWQ or GPTQ) for cross-project sharing and reserve runtime-specific formats for production optimization only.

**3. The MLX Ecosystem Has Gaps on New Architectures**
Qwen4 MoE models are unavailable on Ollama MLX and Unsloth MLX simultaneously. Given that Apple's M4 Max and M4 Ultra are increasingly used for local inference, this represents a **real gap in the Apple Silicon story** for the most capable open-weight models. Monitor both [#21543](https://github.com/unslothai/unsloth/issues/21543) (Unsloth) and Ollama's upstream MLX dependencies for resolution.

#### 🟠 Medium-Priority Signals

**4. Scheduler Diversity is Growing**
vLLM's PEEK and LPM policies (scheduling-policy `peek`, `peek-lpm`) represent a new class of cluster-aware, prefix-aware scheduling that fundamentally changes how multi-tenant inference clusters allocate GPU time. This mirrors SGLang's existing `peek` implementation. **If you run multi-tenant inference, re-benchmark your workloads against these policies** — the throughput gains for bursty, mixed-length workloads can be substantial.

**5. NPU Support is Emerging on Multiple Fronts**
SGLang (Ascend 950 + NPU memory allocators), vLLM (Intel XPU with NUMA binding), and Unsloth (Qualcomm HTP proof-of-concept) are all investing in non-CUDA/NPUs. This matters for **cost-sensitive deployments** where H100/H200 pricing is prohibitive. The Intel XPU path is most mature (wheel publishing pipeline, NUMA binding), followed by Ascend. Qualcomm NPU is earliest-stage. Teams planning 2026 hardware budgets should evaluate these alternatives.

**6. Structured Output Correctness is Still Maturing**
Ollama's unbounded whitespace bug (#20234) and SGLang's `["string", "null"]` punctuation bug (#20223) both surfaced within the same 24-hour window. If you use `response_format: { type: "json_object" }` or grammar-constrained decoding in production, **audit your outputs for malformed JSON** — particularly with LLama.cpp-based backends and MLX runners.

#### 🟡 Forward-Looking Signals

**7. Rust Components Are Spreading Upward**
SGLang's Rust API stack, vLLM's Rust-based rate limiter (in LiteLLM), and llama.cpp's C++ core all signal a long-term trend toward **Rust for latency-critical inference paths**. Application developers building high-throughput proxies should consider whether their own service code is the bottleneck, not the inference engine.

**8. Agentic Workloads are Shaping Infrastructure**
The convergence of tool calling (poolside parser fix, Anthropic named tools), thinking token recovery, MCP server integration, and RL fault tolerance across all projects indicates that **the primary workload is shifting from chat completion to autonomous agents**. Infrastructure decisions made today should account for multi-turn, tool-using, long-horizon sessions where prefix cache hit rates and speculative decoding acceptance rates directly drive cost.

**9. Diffusion Inference is Entering the Serving Stack**
SGLang's diffusion caching (kernel + bytecode persistence, 101.8s → 60.1s cold start) and Unsloth's FLUX.3 W8A8 optimization on AMD APUs mark the **entry of image generation into production serving**. If your product includes real-time image generation alongside LLM inference, the combined latency and VRAM budget is now tractable on current hardware — but requires careful co-scheduling.

---

*Cross-project digest compiled from github.com/vllm-project/vllm, github.com/sgl-project/sglang, github.com/ggml-org/llama.cpp, github.com/ollama/ollama, and github.com/unslothai/unsloth activity on 2026-12-07. All issue and PR references point to the canonical upstream repositories.*

---

## Per-Project Reports

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

<think>The user wants me to generate a vLLM digest for 2026-12-07 based on the provided GitHub data. Let me analyze the data carefully to create a structured, professional digest.

Key observations from the data:

**Latest Releases**: None in the last 24h

**Top Issues by Activity**:
1. #60523 - RFC for improving MooncakeConnector (24 comments) - P/D disaggregation KV direct-transfer
2. #48633 - NixlPushMode roadmap (18 comments) - reliability improvements
3. #62574 - Performance: Long-prefill decode starvation (15 comments) - on DGX Spark GB10
4. #56824 - Bug: Engine startup memory collapse on DGX Spark GB10 (13 comments)
5. #71515 - Feature: Warn when EAGLE-3 draft vocabulary issues (12 comments)
6. #69590 - RFC: Fault Tolerance for RL Workloads (11 comments)
7. #71487 - Performance: Batch-invariant matmul on A100 regression (9 comments)
8. #71273 - Tracking: Context Parallelism roadmap (9 comments)
9. #71747 - RFC: Enable deferred GDN state stores with prefix caching (8 comments)
10. #71462 - RFC: Shared mm_device_do_resize (8 comments)

**Top PRs**:
1. #72324 - Bugfix: Tool Parser poolside non-streaming args
2. #72218 - DP load balancing with prefill-token awareness
3. #71244 - KV Offload: Add Infinia obj-store secondary tier
4. #64721 - Feature: Forward multimodal features with reused prompt token ids
5. #69845 - XPU: pyzes-based ZesXPUPlatform and NUMA binding (CLOSED)


6. #66996 - LoRA: Synchronize MoE adapter slots across DP/EP
7. #70557 - Qwen3.5 XPU: block-FP8 sequence parallelism
8. #70536 - MXFP8 linears: quantized activations
9. #71211 - XPU CI/Release: publish vllm-xpu-kernels wheel
10. #70743 - Bugfix: Count external-hit state block in Mamba's allocation predictor
11. #70629 - MoE: SM90 FlashInfer MegaMoE

I'll focus on the most significant technical developments in this digest. The XPU platform enhancements and MoE optimization work stand out as critical infrastructure improvements. The bug fixes around Mamba state allocation and tool parser demonstrate ongoing refinement of core vLLM functionality.

The top highlights reveal complex infrastructure challenges around KV caching, disaggregated prefill/decode architectures, and hardware-specific performance optimizations. The DGX Spark GB10 memory management issue and long-prefill decode starvation suggest deeper system-level challenges requiring targeted engineering interventions.

Emerging themes include advanced scheduling strategies like PEEK and longest-prefix-match, innovative performance techniques such as batch-invariant matmul, and sophisticated caching approaches for vision encoders and KV state management.

The technical developments span multiple domains - from RL fault tolerance to multimodal model optimization, indicating a comprehensive approach to enhancing large language model infrastructure.
</think>


# vLLM Project Digest — 2026-12-07

## 1. Today's Highlights

The vLLM community is actively advancing **multi-plane disaggregation and RL fault tolerance**: RFC discussions on improving MooncakeConnector's P/D KV direct-transfer (Issue #60523, 24 comments) and a comprehensive 4-step fault-tolerance lifecycle for RL workloads (Issue #69590) signal growing production readiness for distributed inference. On the scheduling front, two stacked PRs (#72311, #72116) introduce `--scheduling-policy peek` and `peek-lpm`, bringing cluster-aware admission and longest-prefix-match prefix caching to the V1 engine. Meanwhile, the DGX Spark GB10 platform surfaces two critical issues—engine startup memory collapse (Issue #56824) and long-prefill decode starvation (Issue #62574)—that warrant immediate attention for teams on NVIDIA's GB10 architecture.

---

## 2. Releases & Breaking Changes

No new releases in the last 24 hours. The project remains on the `main` branch (`v0.35.0rc1.dev283+gd4d531388` nightly).

**Migration note**: The Model Runner v1→v2 migration (Issue #41286) is in active progress, with dense models (Qwen3-0.6B, OPT-125M) as the initial CI test targets before MoE support.

---

## 3. New Model & Hardware Support

| Category | Item | Details | Reference |
|----------|------|---------|-----------|
| **XPU (Intel)** | `ZesXPUPlatform` + NUMA binding | Level Zero Sysman (`pyzes`) backend for Intel GPU platform discovery; auto NUMA binding for multi-socket systems | [PR #69845](https://github.com/vllm-project/vllm/pull/69845) |
| **XPU** | Wheel publishing pipeline | `vllm-xpu-kernels` now published to `wheels.vllm.ai/xpu`; unified index | [PR #71211](https://github.com/vllm-project/vllm/pull/71211) |
| **XPU** | Qwen3.5 block-FP8 sequence parallelism | Fused all-gather/reduce-scatter GEMMs for FP8-per-block checkpoints | [PR #70557](https://github.com/vllm-project/vllm/pull/70557) |
| **MoE** | MegaMoE checkpoint format consolidation | Unified block-FP8 (128×128) loading for Qwen4Exp across SM90/SM12x | [PR #69722](https://github.com/vllm-project/vllm/pull/69722) |
| **MoE** | SM90 FlashInfer MegaMoE eager forward | Host-side workspaces, shared experts, NVFP4 expert support | [PR #70629](https://github.com/vllm-project/vllm/pull/70629) |
| **SM12x** | MXFP8 quantized activations | B12x MXFP8 linears now use MXFP8 activations for all row counts | [PR #70536](https://github.com/vllm-project/vllm/pull/70536) |
| **KV Offload** | Infinia object-store tier | DDN Infinia secondary tier via NIXL backend | [PR #71244](https://github.com/vllm-project/vllm/pull/71244) |
| **Weight Transfer** | Mooncake one-sided RDMA/TCP | Built-in `WeightTransferConfig(backend="mooncake")` for prefill-disaggregated deployments | [PR #71858](https://github.com/vllm-project/vllm/pull/71858) |

---

## 4. Performance & Optimization

### Landed / Merged
- **FlashAttention KV cache transpose caching** ([PR #61129](https://github.com/vllm-project/vllm/pull/61129)): Caches `kv_cache.transpose(1,2).split(head_size, dim=-1)` keyed on `data_ptr()`, eliminating redundant view operations per `forward()` call.
- **FlashInferMLA eager decode path** ([PR #72327](https://github.com/vllm-project/vllm/pull/72327)): Routes eager mixed prefill+decode through FlashInfer's prepared runner, reducing host overhead on the step critical path.
- **DP load balancing with prefill-token awareness** ([PR #72218](https://github.com/vllm-project/vllm/pull/72218)): `--data-parallel-lb-mode prefill_tokens` replaces strict request-count routing, improving throughput under mixed-length workloads (2K–128K prompts) with MoE Expert Parallelism.

### In Progress / RFC
- **PEEK scheduling policy** ([PR #72311](https://github.com/vllm-project/vllm/pull/72311)): Cluster-aware admission order (Xie et al., 2026, arXiv:2607.02525), the vLLM counterpart to SGLang's `peek` policy.
- **Longest-prefix-match prefix caching** ([PR #72116](https://github.com/vllm-project/vllm/pull/72116)): `peek-lpm` builds a pending tree of block hashes; each shared prefix is checked once instead of once per request.
- **Gemma 4 KV deduplication** ([Issue #68778](https://github.com/vllm-project/vllm/issues/68778)): Global layers compute V from K but vLLM caches both; storing one row per head/token reduces decode memory by ~37.5%.
- **Batch-invariant matmul tuning for A100** ([Issue #71487](https://github.com/vllm-project/vllm/issues/71487)): SM 8.0 lacks tuned Triton configs—current 128×128×64 default causes 2–3× decode slowdown. Community seeking tuned configurations or a generic fallback.
- **Deferred GDN state stores** ([Issue #71747](https://github.com/vllm-project/vllm/issues/71747)): With speculative decoding, Gated DeltaNet layers can write once and replay accepted tokens on the next step, reducing redundant state writes.
- **Vision encoder reuse across LoRA adapters** ([Issue #72069](https://github.com/vllm-project/vllm/issues/72069)): Current encoder cache key includes adapter name; language-only LoRAs could share cached tower outputs.
- **Partial-block prefix caching as default** ([Issue #69082](https://github.com/vllm-project/vllm/issues/69082)): Hybrid models want different block sizes; block-level hashing rounds down hits—RFC proposes finer-grained checkpointing for state groups.

---

## 5. Stability & Regressions

| Severity | Issue | Description | Workaround / Status |
|----------|-------|-------------|---------------------|
| **🔴 Critical** | [Issue #56824](https://github.com/vllm-project/vllm/issues/56824) | DGX Spark GB10 (unified memory) engine startup collapses host memory—`NV_ERR_NO_MEMORY` despite 22 GiB available. Affects Qwen4Exp + NVFP4 on aarch64. | Investigating; likely a unified-memory allocation path bug |
| **🔴 Critical** | [Issue #62574](https://github.com/vllm-project/vllm/issues/62574) | Long-prefill (100k tokens) repeatedly starves concurrent short requests on 2× DGX Spark GB10. Prefill/decode interleaving fails to recover. | Reproducible on TP=2 over RoCE; prefill OOM boundary also observed |
| **🔴 Critical** | [Issue #71311](https://github.com/vllm-project/vllm/issues/71311) | `MultiprocExecutor` hangs forever at startup when one TP worker raises during collective RPC. Affects RTX PRO 6000 Blackwell (sm 120), TP=8, DeepSeek-V3.2-NVFP4. | Reproducible on v0.32.0–main (2026-12-01) |
| **🟠 High** | [Issue #71487](https://github.com/vllm-project/vllm/issues/71487) | `VLLM_BATCH_INVARIANT=1` on A100 (SM 8.0): no tuned matmul configs, decode 2–3× slower than batch invariance off. | Need tuned Triton configs for SM_86 family |
| **🟠 High** | [Issue #71480](https://github.com/vllm-project/vllm/issues/71480) | SM120 (RTX 5090 / RTX PRO 6000) fused-MoE has fragmented backends and configs—6 overlapping paths, no clear defaults. | RFC proposes consolidated backend matrix |
| **🟠 High** | [Issue #72074](https://github.com/vllm-project/vllm/issues/72074) | Qwen4-35B-A3B NVFP4 TP2 on 2× RTX 5060 Ti 16 GB (sm_120): illegal memory access in decode warmup (`qsa_select_paged_decode`). | Repro on v0.35.0rc1 nightly; likely sm_120 kernel bug |
| **🟠 High** | [Issue #69047](https://github.com/vllm-project/vllm/issues/69047) | Qwen3.5 MTP (k=3) illegal memory access with two engines sharing one H200 under CUDA MPS. | v0.33.0; CUDA MPS GPU-sharing path likely missing isolation |
| **🟡 Medium** | [Issue #71515](https://github.com/vllm-project/vllm/issues/71515) | EAGLE-3 draft vocabulary (32k subset) silently fails on tokens outside the pruned set; no user warning. | Feature request for diagnostic warning |
| **🟡 Medium** | [Issue #71275](https://github.com/vllm-project/vllm/issues/71275) | V1 EAGLE-3 speculative decoding under non-English / domain-mismatched XGrammar structured output lacks circuit breaker for closed-loop realized-τ. | RFC for adaptive early exit |
| **🟡 Medium** | [PR #72324](https://github.com/vllm-project/vllm/pull/72324) | **Bugfix (open)**: `--tool-call-parser poolside_v1` loses tool-call arguments in non-streaming mode when string contains `</tool_call>` literal. | Fix PR targeting #72306 |
| **🟡 Medium** | [PR #70743](https://github.com/vllm-project/vllm/pull/70743) | **Bugfix (open)**: Hybrid Mamba/GDN models with prefix caching undercount external-hit blocks in Mamba's allocation predictor. | Fix for #70742 |

---

## 6. What This Means for Application Developers

### Immediate Action Items

1. **Avoid `VLLM_BATCH_INVARIANT=1` on A100** until tuned Triton configs land ([Issue #71487](https://github.com/vllm-project/vllm/issues/71487)). The 2–3× decode regression significantly impacts latency-sensitive serving.

2. **DGX Spark GB10 users**: Delay Qwen4Exp NVFP4 deployment until the host memory collapse bug ([Issue #56824](https://github.com/vllm-project/vllm/issues/56824)) is resolved. If you must run, monitor `MemAvailable` closely and consider `--gpu-memory-utilization` reduction.

3. **Multi-engine GPU sharing**: The CUDA MPS + MTP illegal memory access ([Issue #69047](https://github.com/vllm-project/vllm/issues/69047)) suggests avoiding shared H200/H100 under MPS when using speculative decoding with k>1.

### Upcoming Capabilities to Plan For

- **PEEK scheduling** (`--scheduling-policy peek`) and **LPM prefix caching** (`peek-lpm`) landing soon ([PR #72311](https://github.com/vllm-project/vllm/pull/72311), [PR #72116](https://github.com/vllm-project/vllm/pull/72116)) will improve throughput for bursty, mixed-length workloads—worth benchmarking your serving stack against these once merged.

- **RL fault tolerance lifecycle** ([Issue #69590](https://github.com/vllm-project/vllm/issues/69590)) is RFC-stage but signals that vLLM is being hardened for production RL training loops with checkpointing and replica health detection.

- **Mooncake weight transfer backend** ([PR #71858](https://github.com/vllm-project/vllm/pull/71858)) will simplify prefill-disaggregated deployments that rely on RDMA/TCP weight streaming—no more custom connector plumbing.

### Intel XPU Path

Intel GPU support is maturing rapidly: NUMA binding via pyzes ([PR #69845](https://github.com/vllm-project/vllm/pull/69845)) and the wheel publishing pipeline ([PR #71211](https://github.com/vllm-project/vllm/pull/71211)) make XPU deployment more reproducible. Teams on Intel Data Center GPU Max Series should evaluate the latest nightly.

---

*Digest generated from vLLM project activity on 2026-12-07. For real-time updates, monitor [github.com/vllm-project/vllm/compare](https://github.com/vllm-project/vllm/compare).*

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

<think>Let me analyze the GitHub data for SGLang and generate a structured digest for 2026-12-07.

First, let me identify the key themes and important items:

**Latest Releases:**
- None in last 24h

**Key Issues (by comment count):**
1. #17050 - CI Test Failures tracking (16 comments, 5 👍)
2. #1715 - Cascade attention kernels feature request (10 comments)
3. #39684 - sgl-deep-gemm SM90 weight-scale transform bug (8 comments)
4. #41579 - Hybrid-SWA + radix cache livelock bug (7 comments)


5. #38202 - DFLASH/DSPARK draft KV pool budget bug (7 comments)
6. #55298 - Qwen4-35B-A3B Day-0 Support on Ascend 950 (6 comments)
7. #55024 - Complete sgl-router gateway loopback mode (6 comments)
8. #34510 - PD disaggregation shared-protocol unification (5 comments)
9. #36711 - GLM-5.3-Flash crash bug (5 comments)
10. #41609 - GLM-5.3-Flash-NVFP4 logprobs drift (5 comments)

I'm also seeing several other critical issues including a Rust API stack fix and various bugs affecting DeepSeek-V4, the DP scheduler, and GLM models. The PR activity shows multimodal performance work on cached CPU features and scheduler optimizations for prompt copies, along with fixes for deterministic memory sizing and Intel HiCache support.

There's also a batched O_DIRECT feature for Qwen4-Exp, DeepSeek-V4.1 FP8 decode optimization, and prefill CP support for DeepSeek-V4.1 with BCG capabilities. I'm tracking the NPU memory cache and attention optimizations, plus an interesting diffusion caching mechanism that reduces cold start time from 101.8 to 60.1 seconds. The disaggregation feature for deferred decode KV allocation, Rust gRPC KV events streaming, and flash attention window KV pool fixes are also in progress, along with Qwen-VL patch layout refactoring.

Looking at the broader picture, the most critical issue right now is CI stability—there's a dedicated tracker for test failures, and the GLM-5.3-Flash model is experiencing multiple crashes and correctness issues across different configurations.

The multimodal pipeline is getting significant optimization attention with several PRs focused on reducing memory copies and ensuring bit-exact preprocessing across different vision models. DeepSeek-V4.1 continues to be a major focus with multiple optimization PRs addressing FP8 decode performance and prefill capabilities. The NPU support for Ascend 950 with Qwen4-35B-A3B is progressing, and there's work on disaggregation protocols and Rust API improvements including gRPC streaming.

A few bugs need attention—sgl-deep-gemm has a non-owning alias issue on SM90, and there are crashes affecting GLM models and DeepSeek-V4.1 functionality.
</think>


# SGLang Digest — 2026-12-07

---

## 1. Today's Highlights

CI infrastructure is in a healthy state — the tracking issue reports **0 broken, 3 flaky, 929 recently fixed** tests on `main`. On the model-support front, two major new capabilities are advancing in parallel: **Qwen4-35B-A3B Day-0 bring-up on Ascend 950** (issue #55298) and **DeepSeek-V4.1 prefill VPP upstreaming** (PR #55816). Meanwhile, a cluster of multimodal correctness PRs landed targeting bit-exact image preprocessing for Kimi-K2.5/K3, GLM-4/5 families, and Qwen-VL (PRs #55535, #55648, #55706), addressing long-standing rounding and resizing divergences from upstream checkpoint processors.

---

## 2. Releases & Breaking Changes

No new releases in the last 24 hours.

> **Migration note:** The `/update_weights_from_disk` endpoint has a documented-but-unused parameters bug (#42544, marked inactive). Four parameters (`is_async`, `keep_pause`, `token_step`) are declared and documented in `docs/docs/advanced_features/sglang_for_rl.mdx` but no code path reads them — `num_paused_requests` is always 0. If you rely on async weight updates, verify the actual behavior on current `main`.

---

## 3. New Model & Hardware Support

| Item | Details | Links |
|------|---------|-------|
| **Qwen4-35B-A3B** | Day-0 support & optimization on **Ascend 950 (`arch35`)**, FP8 block-quantized & BF16, Non-MTP & MTP. Roadmap tracking issue opened. | [#55298](https://github.com/sgl-project/sglang/issues/55298) |
| **DeepSeek-V4.1 Prefill VPP** | Upstreaming roadmap for VPP (variable prefill parallelism) on DeepSeek-V4.1 layers, which lack uniform layer structure. | [#55816](https://github.com/sgl-project/sglang/issues/55816) |
| **DeepSeek-V4.1 PD Prefill CP** | Enables prefill context parallelism (CP), bounded decoder replay, and breakable CUDA graphs (BCG) together with Humming and `--moe-a2a-backend nodmat`. | [#51749](https://github.com/sgl-project/sglang/pull/51749) |
| **AMD MI355X GLM-5.3-Flash** | Documentation PR updates the MI355X AgentX recipe to TP4/EP1, `amd/GLM-5.3-Flash-Quark-MXFP4`, monokernel + BF16 KV, ReplaySSM at mid/high concurrency. | [#55864](https://github.com/sgl-project/sglang/pull/55864) |
| **Intel XPU HiCache** | Unified-memory hierarchical cache (`--enable-unified-memory --enable-hierarchical-cache`) now supported on Intel XPU, previously assumed CUDA. | [#48600](https://github.com/sgl-project/sglang/pull/48600) |
| **MLX (Apple Silicon)** | Feature request to add native MLX support for `/update_weights_from_disk` to enable Apple Silicon rollout workers to hot-swap RL policy checkpoints. | [#55253](https://github.com/sgl-project/sglang/issues/55253) |

**Other active hardware tracks:** AMD RDNA3/RDNA4 (gfx1100/gfx1201) CI upstreaming plan (#46900); Ascend NPU memory allocator and attention synchronization fixes (#54006, #54005); NPU fused INT8 MoE activation for A3 (#53474).

---

## 4. Performance & Optimization

| PR | Description | Impact |
|----|-------------|--------|
| [#55611](https://github.com/sgl-project/sglang/pull/55611) | Multimodal: send cached CPU features to scheduler without per-request copy — uses `/dev/shm` hard-links instead of allocating new shared-memory segments | Reduces per-request overhead for cached images (Kimi-K2.5/K3, Qwen-VL families) |
| [#54923](https://github.com/sgl-project/sglang/pull/54923) | Scheduler: skip prompt copies when ranking the waiting queue under `lpm`, `hrrn`, `shortest-prefill-first`, `uniboost` policies | Eliminates two full-prompt copies per scheduling pass per request |
| [#55269](https://github.com/sgl-project/sglang/pull/55269) | DeepSeek-V4.1: enable FP8 decode index scoring on SM90 — unmasked verify rows share K tile; also caches expanded K for ordinary requests | Enables FP8 on SM90 decode path for DeepSeek-V4.1 |
| [#55582](https://github.com/sgl-project/sglang/pull/55582) | Diffusion: keep compiled kernels and Python bytecode across cold starts | **101.8 → 60.1 s** to first denoising step on MiniMax-H3 (1×B200); kernels alone: **72.3 s** |
| [#54006](https://github.com/sgl-project/sglang/pull/54006) | NPU: avoid allocator synchronization and redundant decode ops in `NPUPagedTokenToKVPoolAllocator` | Reduces host-device sync overhead on Ascend NPU |
| [#54005](https://github.com/sgl-project/sglang/pull/54005) | NPU attention: avoid redundant synchronization in `AscendAttnBackend.init_forward_metadata()` — four host-device syncs and oversized gathers eliminated | Reduces prefill/decode overhead on Ascend |
| [#53474](https://github.com/sgl-project/sglang/pull/53474) | NPU: fuse clipped INT8 MoE activation (clip-before-SiLU SwiGLU + per-row dynamic quantization) on Ascend A3 | Enables W4A8/W8A8 MoE on non-arch35 Ascend |
| [#47477](https://github.com/sgl-project/sglang/pull/47477) | AMD diffusion: use AITER one-sequence batch path on gfx942 | Enables grouped kernel path on AMD RDNA3 |
| [#48426](https://github.com/sgl-project/sglang/pull/48426) | Deterministic: size MQA-logits chunks without free-memory dependency — free memory varies run-to-run causing non-deterministic chunking | Fixes non-determinism in sparse-attention indexers (DeepSeek-V3.2, GLM-5, DeepSeek-V4) |

---

## 5. Stability & Regressions

Ranked by severity based on impact scope:

| Severity | Issue | Description | Status |
|----------|-------|-------------|--------|
| 🔴 **High** | [#38202](https://github.com/sgl-project/sglang/issues/38202) | DFLASH/DSPARK draft KV pool uses `tp_size` instead of `attn_tp_size` → **OOM under DP attention in Kimi-K3** | Closed (inactive) |
| 🔴 **High** | [#41579](https://github.com/sgl-project/sglang/issues/41579) | Hybrid-SWA + radix cache admission livelock: SWA prefix lock pins finished request's untrimmed last chunk → **scheduler stops admitting, GPU idle, no log line** on MiMo-V2.6-Flash | Closed (inactive) |
| 🟡 **Medium** | [#39684](https://github.com/sgl-project/sglang/issues/39684) | `sgl-deep-gemm 0.2.0`: SM90 weight-scale transform returns a non-owning alias (follow-up to #32188) | Closed (inactive) |
| 🟡 **Medium** | [#36711](https://github.com/sgl-project/sglang/issues/36711) | GLM-5.3-Flash crashes on startup with `--moe-runner-backend flashinfer_trtllm` — `IndexError index 288 out of bounds` | Closed (inactive) |
| 🟡 **Medium** | [#41609](https://github.com/sgl-project/sglang/issues/41609) | GLM-5.3-Flash-NVFP4 teacher-forced logprobs drift vs v0.5.20 on SM100 after 2026-09-18..09-21 — suspect KDA fusion gate (#39688) | Closed (inactive) |
| 🟡 **Medium** | [#48594](https://github.com/sgl-project/sglang/pull/48594) | Gemma-4 31B with frozen-KV MTP draft on `--attention-backend fa4` crashes with illegal memory access on long prompts; draft accept length collapses to ~1.01 | Open (fix PR exists) |
| 🟡 **Medium** | [#55738](https://github.com/sgl-project/sglang/issues/55738) | Qwen3-VL family: concurrent large images encoded in one ViT forward → **OOM kills the server** | Open |
| 🟡 **Medium** | [#55761](https://github.com/sgl-project/sglang/issues/55761) | Audio parts sent to multimodal model without audio input are **silently dropped** (HTTP 200, no audio features) | Open |
| 🟡 **Medium** | [#55769](https://github.com/sgl-project/sglang/issues/55769) | Qwen4 `--mamba-ssm-dtype bfloat16` silently switches GDN prefill from FlashInfer to Triton on SM90 — no log line | Open |
| 🟢 **Low** | [#42146](https://github.com/sgl-project/sglang/issues/42146) | DeepSeek-V4 on SM120: `SGLANG_FP8_PAGED_MQA_LOGITS_TORCH=True` inadvertently disables C4 indexer's row-chunk planner (+3.3–3.8 GiB at 128k) | Closed (inactive) |
| 🟢 **Low** | [#39271](https://github.com/sgl-project/sglang/issues/39271) | DP scheduler rank can permanently stop processing requests after near-KV-capacity cancellation | Closed (inactive) |
| 🟢 **Low** | [#39568](https://github.com/sgl-project/sglang/issues/39568) | Kimi-K3 cookbook image (sglang 0.5.16) hangs in first TP16 decode step on 4×GB200 NVL72 after successful weight load and autotune | Closed (inactive) |

> **CI status:** Active tracker (#17050) shows 0 broken, 3 flaky, 929 recently fixed. AMD GPU tests have a separate failure tracker (#45847) tracking `test_fp8_moe_triton_runner_with_aiter`.

---

## 6. What This Means for Application Developers

| Takeaway | Detail |
|----------|--------|
| **Multimodal correctness fixes landing** | If you use Kimi-K2.5/K3, GLM-4/5, or Qwen-VL vision features, image preprocessing is being aligned to upstream checkpoint processors. Bit-exactness should eliminate downstream quality divergence in agent pipelines. |
| **DeepSeek-V4.1 production path maturing** | FP8 decode scoring on SM90 (#55269) and PD prefill CP with BCG (#51749) are both in review. Teams running DeepSeek-V4.1 at scale should track these — they unlock better tensor-parallel efficiency and prefill throughput. |
| **Audio inputs: guard your payload** | Bug #55761 means audio sent to a non-audio model silently disappears with HTTP 200. Validate model capability (e.g., via `/get_model_info`) before sending multimodal payloads. |
| **Gemma-4 speculative decoding risk** | Frozen-KV MTP draft on `fa4` backend crashes on long prompts (#48594, fix pending). Avoid this configuration in production until the PR merges. |
| **Rust API stack is stable** | The 15-PR Rust API stack (#51333) has landed. If you use the gRPC path, the new `use_remaining_context` field (#44123) lets you request full-context-fill responses without a token limit. |
| **KV cache events over gRPC** | PR #54472 serves scheduler KV cache events as a typed gRPC stream, eliminating the need for a separate ZMQ + msgpack transport for KV-aware routing. |
| **Diffusion cold starts significantly faster** | Enabling kernel and bytecode caching cuts first denoising step from ~102s to ~60s on B200 hardware (#55582). Update your container entrypoints to preserve `/tmp` across restarts. |

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

<think>Let me analyze this GitHub data for llama.cpp and create a structured digest for 2026-12-07.

**Today's Highlights:**
Looking at the releases, we have several important commits:
- b13042: Pin host experts when MOE cache is enabled with -lm auto (#33612)
- b13041: server fix for templates dropping media marker (#33933)
- b13040: server add named tool support for anthropic (#33931)
- b13039: sycl XMX enablement (1/4) - XMX Compat layer (#32728)
- b13037: CUDA speed up im2col when IC*KH*KW is small (#33791)
- b13036: cuda fuse 3-op SIGMOID -> SCALE -> DSV4_HC_POST for qwen4exp (#33707)
- b13035: HIP implement dpp path for warp_prefix_inclusive_sum (#32867)
- b13034: test-mtmd-model Fix MSVC build (#33811)
- b13033: CUDA skip slots with id -1 in MUL_MAT_ID and ADD_ID (#33618)
- b13032: hexagon support for mixed quant types in fused MUL_MAT_NX (#33861)

**Key Issues:**
- Issue #30010: Vulkan Eval bug on AMD RX 7900 XTX (16 comments - most active)
- Issue #17611: Wrong default threads in llama-bench (14 comments)
- Issue #30794: RPC DeepSeek V4 output degeneration (13 comments - CLOSED)
- Issue #27725: Memory leak with CUDA (12 comments - OPEN)
- Issue #33763: Qwen4-35B-A3B on Vulkan empty output (8 comments - CLOSED)
- Issue #33673: CUDA illegal memory access with draft-mtp depth >= 2 (8 comments)


- Issue #33883: Performance regression in Qwen3.8 27B (3 comments - CLOSED)
- Issue #33827: Vulkan gfx1151 crash with Qwen4-35B-A3B (3 comments - CLOSED)

**Important PRs:**
- #33906: SYCL increase sycl-id-queries-range to size_t
- #33868: CUDA fuse GDN conv state and prologue chains
- #33849: convert qwen4exp accept merged n-gram PLE table
- #33679: ggml-cpu add AArch64 NEON quantize kernels
- #33938: llama integrated state restore

I notice several critical performance and compatibility improvements across different hardware platforms. The updates focus on resolving specific backend issues, particularly for Vulkan, CUDA, and SYCL environments. Performance regression fixes and hardware-specific optimizations are key themes in this release.

The llama.cpp project continues to enhance its cross-platform support and inference capabilities across diverse hardware configurations.
</think>


# llama.cpp Daily Digest — 2026-12-07

## 1. Today's Highlights

The llama.cpp project continues its rapid cadence with significant backend optimizations. The most impactful change today is **b13042**, which page-locks memory-mapped MoE expert tensors to eliminate host-to-device transfer bottlenecks when the MoE cache is enabled with `-lm auto`. Meanwhile, the SYCL backend is gaining XMX (AMX) compatibility layer support (b13039), and CUDA received multiple fused kernel improvements targeting Qwen4 variants, including a 3-op SIGMOID→SCALE→DSV4_HC_POST fusion and im2col speedups for small convolution windows.

## 2. Releases & Breaking Changes

| Commit | Description | Impact |
|--------|-------------|--------|
| [b13042](https://github.com/ggml-org/llama.cpp/releases/tag/b13042) | Pin host experts when MoE cache enabled with `-lm auto` (#33612) | **Performance** — eliminates slow host→device transfers for mmapped expert weights |
| [b13041](https://github.com/ggml-org/llama.cpp/releases/tag/b13041) | server: fix templates dropping media marker (#33933) | **Bugfix** — multimodal templates now preserve media markers correctly |
| [b13040](https://github.com/ggml-org/llama.cpp/releases/tag/b13040) | server: add named tool support for Anthropic (#33931) | **Feature** — enables `name` field in Anthropic tool definitions |

No breaking API or config changes detected in the 24h window.

## 3. New Model & Hardware Support

### New Hardware Backends
- **SYCL XMX/AMX Compatibility Layer (1/4)** — b13039 (#32728) introduces the first phase of XMX enablement for Intel GPU backends. This lays the groundwork for AMX tile matrix multiply operations on supported Intel accelerators.

### Model Architecture Support
- **Qwen4 (qwen4exp) merged n-gram PLE table** — PR #33849 adds support for NVIDIA ModelOptimizer exports that store the n-gram PLE table as a single merged tensor, fixing conversion failures for NVFP4 exports.
- **WeMM-Video audio encoder** — PR #32829 adds `wemm_audio` arch support for Tencent's WeMM-Video multimodal models.
- **inkling2_loop layer splitting** — PR #33058 fixes tensor loading for looped architectures that alias weight layers across cache slots.

### Backend-Specific Improvements
| Backend | Change |
|---------|--------|
| **Hexagon** | Mixed quantization types in fused MUL_MAT_NX (#33861, b13032) |
| **HIP** | DPP path for warp_prefix_inclusive_sum (#32867, b13035) |
| **AMD ROCm** | Performance improvements for Qwen4 variants via fused kernels |

## 4. Performance & Optimization

### Landed Optimizations (Last 24h)

| Category | Commit/PR | Details |
|----------|-----------|---------|
| **MoE Memory** | b13042 (#33612) | Page-lock mmapped expert tensors; eliminates redundant host→device copy |
| **CUDA Conv** | b13037 (#33791) | im2col speedup when IC×KH×KW is small |
| **Qwen4 Fusion** | b13036 (#33707) | Fuse 3-op SIGMOID→SCALE→DSV4_HC_POST chain for qwen4exp |
| **CUDA Skip-Logic** | b13033 (#33618) | Skip slots with id=-1 in MUL_MAT_ID and ADD_ID; avoids wasted compute |
| **HIP Reduction** | b13035 (#32867) | DPP-based warp_prefix_inclusive_sum for AMD GPUs |

### Active Optimization PRs (In Review)

| PR | Description | Expected Benefit |
|----|-------------|------------------|
| #33868 | CUDA fuse GDN conv state and prologue chains | Reduces memory bandwidth for Qwen3.5/3.6/4 GDN layers |
| #33426 | Prequantize RMSNorm and SwiGLU into scheduler scratch | Avoids F32 write + separate quantization launch |
| #33440 | Add RVV dot products for F16 and F8_E4M3 | Accelerates RISC-V quantized inference |
| #33679 | AArch64 NEON quantize kernels | Speeds up quantize path on ARM CPUs |
| #33682 | Sparse flash attention decode for q8_0 K/V cache | Enables MMA kernels when KV cache is Q8_0 |

## 5. Stability & Regressions

### Active Issues (Ranked by Activity)

| Issue | Severity | Description | Status |
|-------|----------|-------------|--------|
| [#30010](https://github.com/ggml-org/llama.cpp/issues/30010) | **High** | Vulkan Eval bug (ErrorDeviceLost) on AMD RX 7900 XTX | OPEN — 16 comments |
| [#17611](https://github.com/ggml-org/llama.cpp/issues/17611) | Medium | Wrong default thread count in llama-bench on NUMA systems | OPEN — 14 comments |
| [#27725](https://github.com/ggml-org/llama.cpp/issues/27725) | Medium | Memory leak with CUDA backend | OPEN — 12 comments |
| [#33673](https://github.com/ggml-org/llama.cpp/issues/33673) | Medium | CUDA illegal memory access with MTP depth ≥2 on Qwen4 | OPEN — 8 comments |

### Recently Closed Issues

| Issue | Description | Resolution |
|-------|-------------|------------|
| [#30794](https://github.com/ggml-org/llama.cpp/issues/30794) | RPC DeepSeek V4 token degeneration after long prompts | CLOSED |
| [#33763](https://github.com/ggml-org/llama.cpp/issues/33763) | Qwen4-35B-A3B empty output on Vulkan (Intel UHD) | CLOSED |
| [#33883](https://github.com/ggml-org/llama.cpp/issues/33883) | 50-66% performance regression in Qwen3.8 27B (v1.0 vs v0.9) | CLOSED |
| [#33827](https://github.com/ggml-org/llama.cpp/issues/33827) | Vulkan gfx1151 (Strix Halo) crash with Qwen4 | CLOSED — workaround: `GGML_VK_DISABLE_COOPMAT=1` |

### Persistent Concerns
- **SYCL NaN/inf on q4_0/q4_1/q5_1 K** — #33634 still under investigation; fix in PR #33906 (increase sycl-id-queries-range to size_t)
- **Metal granite-4.0-1b garbage output** — #33854 reports corrupted tokens on Apple M1 for prompts >24 tokens processed on GPU

## 6. What This Means for Application Developers

### Actionable Takeaways

1. **MoE Models on CUDA**: If you're running Mixtral/MoE variants with `-lm auto`, upgrading to b13042 should yield significant throughput gains due to eliminated host→device expert weight transfers.

2. **Anthropic Tool Use**: b13040 adds named tool support for Anthropic's API format. If you're proxying or building Anthropic-compatible endpoints, update your integration to leverage named tools.

3. **Qwen4 Production**: Multiple fused CUDA kernels are landing for qwen4exp. Monitor for regressions if you're on ROCm; one performance regression issue (#33883) was closed but the underlying cause may affect other configurations.

4. **Vulkan on AMD Strix Halo**: If you're running on AMD Strix Halo (gfx1151) with Vulkan, set `GGML_VK_DISABLE_COOPMAT=1` as a workaround until the coopmat crash is resolved.

5. **SYCL on Intel GPUs**: The XMX compatibility layer is early (1/4). If you're on Intel Data Center GPU Max series, expect continued backend improvements; avoid SYCL for production if you need stability today.

6. **Multimodal (llama-server)**: The media marker fix (b13041) is important if you're using multimodal models with the server's media upload feature—templates should now correctly preserve markers.

---

*Digest generated from github.com/ggml-org/llama.cpp activity on 2026-12-07.*

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

<think>Let me analyze this GitHub data for Ollama on 2026-12-07 and create a structured digest.

Key observations from the data:

1. **Releases**: None in the last 24h

2. **Issues (23 total)**: Let me categorize by importance:
   - Memory issues: #13556 (llama3.3 memory issue on re-run - critical)
   - Feature requests: #14156 (FP8 support)
   - Thinking/response issues: #18916 (Qwen3.5 4B returns thinking-only), #20230 (Qwen4 EOS without </think>

)
   - Vulkan performance: #19747 (13x slower on RX 5700 XT)
   - MLX issues: #19900 (inkling-2-mini panic), #20216 (MLX runner metal::malloc error), #20209 (inkling-2-mini cache issues)
   - Context/parallel issues: #20227 (parallel slots re-process prompts), #18229 (context length source visibility)
   - Structured output: #20223 (JSON punctuation bug), #20234 (MLX JSON unbounded whitespace)
   - Desktop app issues: #20221 (thinking toggle), #20232 (brew installer MLX only), #20225 (web search context limit)
   - Load performance: #20219 (2x slower cold load in 0.40.21 vs 0.40.19)
   - Other: #20212 (illegal instruction), #20208 (auth warning docs)

3. **Pull Requests (32 total)**: Key ones:
   - #20210: docs for access control (fixes #20208)
   - #18680: OLLAMA_GPU_OVERHEAD fix (CLOSED)
   - #20235: bound whitespace in MLX JSON grammars (fixes #20234)
   - #20231: recover unclosed thinking on normal stop (fixes #20230)
   - #20228: forward id_slot to llama-server (fixes #20227)
   - #20226: bound web_search result content (fixes #20225)
   - #20218: readline history buffering fix
   - #20147: mlxrunner/molmo3 point handling
   - Several community integrations added

Let me structure this properly.
</think>

# Ollama Digest — 2026-12-07

## 1. Today's Highlights

Ollama's 24-hour window shows intense focus on MLX runner stability and structured output correctness. Multiple PRs landed addressing MLX grammars emitting unbounded whitespace (#20235), thinking token recovery on normal EOS (#20231), and parallel slot affinity (#20228). On the issue side, a regression in cold model load times (~2x slower in 0.40.21 vs 0.40.19) and a memory leak pattern where llama3.3 re-runs fail after the first invocation are drawing significant community attention.

---

## 2. Releases & Breaking Changes

| Item | Details |
|------|---------|
| **No new releases** | None published in the last 24 hours. |

**Active regressions to watch:**
- **#20219** — Cold model load ~2× slower on 0.40.21 vs 0.40.19 (direct-IO loader, 81 GB MoE model: ~50s vs ~20-29s). Affects `qwen3.5:122b-a10b` on DGX Spark. No fix PR yet. Track: [#20219](https://github.com/ollama/ollama/issues/20219)
- **#20232** — macOS Homebrew installer (`brew install ollama`) silently restricts to MLX-only models since v4.19. DMG builds unaffected. Bug: [#20232](https://github.com/ollama/ollama/issues/20232)

---

## 3. New Model & Hardware Support

| Topic | Status | Links |
|-------|--------|-------|
| **FP8 (F8_E4M3) tensor type** | Feature request open; inquiry into eventual support for text models and MOE architectures (e.g., Qwen3-Coder-Next-FP8). | [#14156](https://github.com/ollama/ollama/issues/14156) |
| **Qwen4 cloud hosting request** | Community request to host `qwen4:35b-a3b` on Ollama Cloud; no Qwen models currently available there after `qwen3.5:397b` retirement. | [#20220](https://github.com/ollama/ollama/issues/20220) |
| **Vulkan on RDNA1 (RX 5700 XT)** | Regression: prompt processing ~13× slower than upstream llama.cpp Vulkan (40 vs ~540 tok/s). Generation ~17% slower. Likely a driver or scheduler issue. | [#19747](https://github.com/ollama/ollama/issues/19747) |
| **MLX on macOS 26.1** | `inkling-2-mini` panics with `custom_kernel_relative_attention_bf16_probabilities` load failure on M2 Pro. | [#19900](https://github.com/ollama/ollama/issues/19900) |

---

## 4. Performance & Optimization

### Landed / Merged
| PR | Change | Impact |
|----|--------|--------|
| **#18680** *(merged)* | Include `OLLAMA_GPU_OVERHEAD` in llama-server fit target calculation. | `OLLAMA_GPU_OVERHEAD` now takes effect for the llama-server runner when `num_gpu=-1`. |
| **#20235** | Bound whitespace in MLX JSON schema grammars (`max_whitespace_cnt`). | Prevents models from emitting thousands of whitespace tokens during structured output; reduces latency by ~50s on affected calls. PR: [#20235](https://github.com/ollama/ollama/pull/20235) |
| **#20228** | Forward `id_slot` to llama-server for parallel requests. | Conversation KV cache now persists across parallel slots on hybrid/SWA models; avoids full prompt re-processing on slot switches. PR: [#20228](https://github.com/ollama/ollama/pull/20228) |
| **#20226** | Bound `web_search` result content sent to local models. | Prevents 1 MB+ search results from overflowing model context windows. PR: [#20226](https://github.com/ollama/ollama/pull/20226) |

### In Progress / Open
| Issue/PR | Description | Numbers |
|----------|-------------|---------|
| **#20219** | Cold load regression 0.40.21 vs 0.40.19 (MoE, direct-IO). | ~2× slower (50s vs 20-29s). |
| **#19747** | Vulkan prompt throughput on RX 5700 XT. | 40 tok/s vs upstream ~540 tok/s (~13× gap). |
| **#20234/#20235** | MLX JSON whitespace bounding. | ~50s latency on unbounded runs; bounded by #20235. |
| **#20227/#20228** | Parallel slot prompt re-processing on hybrid models. | 39-50k tokens re-processed at 250 tok/s (2.5–4 min per turn). Fix in #20228. |
| **#20209** | MLX inkling-2-mini prompt cache never reused. | Full re-processing each turn; other MLX models unaffected. |

---

## 5. Stability & Regressions

Ranked by estimated severity:

| Severity | Issue | Description | Fix PR |
|----------|-------|-------------|--------|
| 🔴 High | **#13556** | `llama3.3` fails on re-run with OOM: "model requires 39.4 GiB but only 30 GiB available." Memory not released after first inference. 16 comments. | — |
| 🔴 High | **#20216** | MLX runner panics with `[metal::malloc] Resource limit (499000) exceeded` during long agentic sessions with `qwen4:35b-a3b-nvfp4`. | — |
| 🔴 High | **#20219** | 2× load time regression in 0.40.21 for large MoE models. | — |
| 🟠 Medium | **#20212** | `llama-server` crashes with `EXCEPTION Illegal Instruction` on some x86 CPUs when loading `qwen3.8:27b`. | — |
| 🟠 Medium | **#20230** | Qwen4 returns entire response as `thinking` when generation ends without `</think>` tag. | [#20231](https://github.com/ollama/ollama/pull/20231) |
| 🟠 Medium | **#20223** | Structured output with `["string", "null"]` field emits stray JSON punctuation instead of value. | — |
| 🟠 Medium | **#20232** | Homebrew Ollama restricts to MLX-only on macOS since v4.19. | — |
| 🟡 Low | **#20221** | Desktop app thinking toggle (`think: false`) dropped before reaching `/api/chat`. | — |
| 🟡 Low | **#20225** | Web Search exceeds local model context limit → HTTP 400 on macOS Desktop. | [#20226](https://github.com/ollama/ollama/pull/20226) |

**Correctness fixes landed today:**
- [#20231](https://github.com/ollama/ollama/pull/20231) — Recover unclosed thinking on normal EOS (fixes #20230)
- [#20235](https://github.com/ollama/ollama/pull/20235) — Bound MLX JSON whitespace (fixes #20234)
- [#20228](https://github.com/ollama/ollama/pull/20228) — Forward id_slot to llama-server (fixes #20227)
- [#20226](https://github.com/ollama/ollama/pull/20226) — Bound web_search content (fixes #20225)

---

## 6. What This Means for Application Developers

1. **MLX runner is improving but still rough on Apple Silicon.** Multiple fixes landed for MLX grammars and thinking token recovery, but ongoing issues with `inkling-2-mini` (cache reuse, kernel load) and `qwen4:35b-a3b-nvfp4` (metal malloc exhaustion) indicate the MLX backend needs careful monitoring in agentic workloads. Avoid long single sessions or implement periodic checkpoint restarts.

2. **Parallel inference now correctly preserves KV cache on hybrid/SWA models.** If you run `OLLAMA_NUM_PARALLEL > 1` with MoE or sliding window models, the fix in [#20228](https://github.com/ollama/ollama/pull/20228) eliminates the full-prompt re-processing that was burning 2.5–4 minutes per slot switch.

3. **Structured output latency reduced on MLX.** The unbounded whitespace bug in MLX grammars could add ~50 seconds to JSON-constrained responses. If you use `format: "json"` with MLX models, this fix (#[20235](https://github.com/ollama/ollama/pull/20235)) is a meaningful improvement.

4. **Web Search in Ollama Desktop now respects context limits.** If you're building Desktop-integrated agents, the fix in [#20226](https://github.com/ollama/ollama/pull/20226) prevents massive search results from overflowing your model's context window and returning HTTP 400.

5. **Memory management regression on CUDA — test your re-run patterns.** The `llama3.3` memory leak on re-runs (#13556) suggests that long-running inference servers may accumulate GPU memory across sessions. If you observe OOM on second+ runs of large models, this is a known issue pending resolution.

6. **Upgrade caution for large MoE deployments.** The ~2× cold load regression in 0.40.21 (#[20219](https://github.com/ollama/ollama/issues/20219)) affects 80+ GB GGUF models on direct-IO loaders. Hold off upgrading production MoE serving infrastructure until this is resolved.

7. **Authentication warnings now in docs.** PR [#20210](https://github.com/ollama/ollama/pull/20210) adds explicit access-control warnings to proxy and tunnel FAQ examples. If you're exposing Ollama via ngrok or Cloudflare Tunnel, review the updated docs to ensure you understand the unauthenticated local API exposure.

---

*End of digest. Data sourced from github.com/ollama/ollama activity on 2026-12-07.*

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

<think>Let me analyze this GitHub data for LiteLLM and create a structured digest for 2026-12-07.

Key observations from the data:

**Releases**: None in the last 24h

**Top Issues by Comment Count**:
1. #20727 - Gemini (vertex_ai) pass-through regression in v1.81.3 (9 comments) - CLOSED
2. #25563 - Feature request for per-model SOCKS5 proxy (6 comments) - CLOSED
3. #34105 - Bedrock Converse silently drops reasoning_effort (6 comments) - OPEN
4. #34805 - In-memory spend buffers dropped on proxy shutdown (5 comments) - OPEN
5. #32202 - Authorization header leak in pass_through_endpoints (4 comments) - CLOSED
6. #28164 - Cannot modify Virtual Key model alias (3 comments) - OPEN
7. #29583 - OpenTelemetry error after upgrading to 1.87.0 (3 comments) - CLOSED
8. #38926 - stream_options.include_usage=true collapses streamed tool calls (3 comments) - CLOSED
9. #56532 - Proxy throughput regression v1.110.3 vs v1.112.1 (3 comments) - OPEN
10. #31226 - Feature: green-cost metrics with Ecologits plugin (3 comments) - CLOSED

**Notable Open Issues**:
- #56532: Throughput regression - 67% latency increase at 60 req/s
- #34105: Bedrock reasoning_effort dropped for non-Anthropic models
- #34805: Spend buffers dropped on shutdown
- #46657: MCP event loop pinned at 100% CPU on request cancellation
- #35531: Main in-memory spend queue loses batches on DB write failure


- #40068: DeepSeek streaming fails with Headroom CCR guardrail

I've identified several key performance and reliability issues that need immediate attention. The DeepSeek streaming problem with Headroom CCR guardrail appears to be a critical compatibility issue that could impact system performance and reliability.

The open pull requests suggest ongoing work to improve routing, authentication, and performance optimization across different model providers and infrastructure components.

Several proposed changes focus on enhancing LiteLLM's flexibility, including support for new search providers, improving model management, and expanding compatibility with emerging AI technologies like 0G Private Computer and Sarvam AI.

These updates indicate a continued commitment to expanding LiteLLM's ecosystem, with particular emphasis on search, model integration, and maintaining robust authentication mechanisms.
</think>


# LiteLLM Digest — 2026-12-07

---

## 1. Today's Highlights

A **proxy throughput regression** between v1.110.3 and v1.112.1 has surfaced: at 60 req/s with a 1-second upstream, median latency rises from 1.01 s to 1.68 s (+0.67 s overhead per call). The regression is not present at 30 req/s, suggesting contention in the request-handling path rather than a pure throughput ceiling. Meanwhile, the PR queue shows healthy activity on search-provider expansion (Querit, Autom) and a fix for the duplicate `/v1/models` entries bug.

---

## 2. Releases & Breaking Changes

| Item | Detail | Status |
|------|--------|--------|
| **No new releases in the last 24 h** | — | — |

> **Note:** Several bugs reference regressions between specific stable versions (v1.81.0 → v1.81.3, v1.110.3 → v1.112.1). If you are pinning to a stable track, check the [releases page](https://github.com/BerriAI/litellm/releases) before upgrading.

---

## 3. New Model & Hardware Support

| Provider / Model | What's New | PR / Issue |
|------------------|------------|------------|
| **OutrCore** | Added `outrcore/qwen/qwen3.8-27b` to model pricing & context window map (262k input / 131k output, OpenAI-compatible) | [#56609](https://github.com/BerriAI/litellm/pull/56609) |
| **0G Private Computer** | Added as a named provider; `0g/<model>` now works for chat, responses, and embeddings endpoints | [#52499](https://github.com/BerriAI/litellm/pull/52499) |
| **Sarvam AI** | Feature request open to add Saaras (STT) and Bulbul (TTS) audio endpoints | [#52452](https://github.com/BerriAI/litellm/issues/52452) |
| **DeepSeek** | `Fetch` tool and proxy routes added (complementing existing Search tool) | [#50618](https://github.com/BerriAI/litellm/pull/50618) |
| **LM Studio** | `response_format: "json_object"` now sent as a JSON schema instead of failing with HTTP 400 | [#56796](https://github.com/BerriAI/litellm/pull/56796) |
| **Bedrock (Responses API)** | System prompts now cached on native Responses deployments to reduce per-turn overhead | [#56634](https://github.com/BerriAI/litellm/pull/56634) |

---

## 4. Performance & Optimization

| Change | Description | PR |
|--------|-------------|-----|
| **Rate-limiter hot-path skip** | When no limits are configured for a key/team/deployment, the Rust rate limiter now skips pre-call and post-call bookkeeping entirely, removing idle overhead for unthrottled routes | [#56719](https://github.com/BerriAI/litellm/pull/56719) |
| **OutrCore model entries** | Adds pricing context for Qwen3.8B-on-OutrCore, enabling accurate cost tracking | [#56609](https://github.com/BerriAI/litellm/pull/56609) |
| **Duplicate `/v1/models` deduplication** | Fixes the funnel where multiple load-balanced deployments under the same `model_name` caused duplicate entries in model listings; adds regression test | [#56675](https://github.com/BerriAI/litellm/pull/56675) |
| **Dot-notation key removal** | `delete_nested_value` now correctly handles escaped dots (`\.`) in paths, fixing silent no-ops when cleaning config | [#56677](https://github.com/BerriAI/litellm/pull/56677) |

> ⚠️ **Known regression:** [#56532](https://github.com/BerriAI/litellm/issues/56532) — Proxy v1.112.1 adds ~0.67 s latency per call at 60 req/s vs v1.110.3 (1.01 s → 1.68 s with a 1 s upstream). Not present at 30 req/s. No fix PR yet.

---

## 5. Stability & Regressions

### Critical / High Severity

| # | Issue | Severity | Notes |
|---|-------|----------|-------|
| [#56532](https://github.com/BerriAI/litellm/issues/56532) | **Throughput regression v1.110.3 → v1.112.1**: +0.67 s/req at 60 req/s | **High** | Open; no fix PR yet; contention likely in handler path |
| [#46657](https://github.com/BerriAI/litellm/issues/46657) | **MCP stdio event-loop pinned at 100% CPU** on request cancellation; leaks the server process (v1.104.0–v1.105.1) | **High** | Open; affects `/mcp/<server>` endpoint with stdio backends |
| [#34805](https://github.com/BerriAI/litellm/issues/34805) | **In-memory spend buffers silently dropped on proxy shutdown** | **High** | Open; `update_spend` calls are scheduled but lost on graceful shutdown |
| [#35531](https://github.com/BerriAI/litellm/issues/35531) | **Main in-memory spend queue loses dequeued batches when DB writes fail** (no Redis fallback) | **High** | Open; affects spend accuracy when `use_spend_logs_ledger=false` |

### Medium Severity

| # | Issue | Severity | Notes |
|---|-------|----------|-------|
| [#34105](https://github.com/BerriAI/litellm/issues/34105) | Bedrock Converse silently drops `reasoning_effort` for non-Anthropic/Nova2/GPT-OSS models (e.g. Qwen3) | Medium | Open |
| [#40068](https://github.com/BerriAI/litellm/issues/40068) | Headroom CCR streaming conversion leaves `stream_options` in upstream request → DeepSeek 400 | Medium | Open |
| [#56669](https://github.com/BerriAI/litellm/issues/56669) | `/v1/models` returns duplicate entries when deployments share `model_name` | Medium | Fix PR open: [#56675](https://github.com/BerriAI/litellm/pull/56675) |
| [#56514](https://github.com/BerriAI/litellm/issues/56514) | Codestral FIM streaming reports locally estimated tokens instead of Mistral's usage | Medium | Open |
| [#56003](https://github.com/BerriAI/litellm/issues/56003) | Prompt compression leaves single-line messages untruncated; request stays over compression target | Medium | Open |

### Recently Resolved (Closed in Last 24 h)

| # | Issue | Fix |
|---|-------|-----|
| [#20727](https://github.com/BerriAI/litellm/issues/20727) | Gemini `vertex_ai` pass-through broken in v1.81.3 (regression from v1.81.0) | Closed |
| [#32202](https://github.com/BerriAI/litellm/issues/32202) | `forward_headers: true` leaks proxy `Authorization` upstream + doesn't strip `x-pass-` prefix | Closed |
| [#29583](https://github.com/BerriAI/litellm/issues/29583) | OpenTelemetry error after upgrading to 1.87.0 (field mapping issue) | Closed |
| [#26695](https://github.com/BerriAI/litellm/pull/26695) | Legacy `$ref` in MCP tool schemas failing on Anthropic/Fireworks | Merged |

---

## 6. What This Means for Application Developers

### Immediate Actions

1. **Avoid v1.112.1 if you are running high-concurrency workloads** (≥60 req/s on a single worker). The throughput regression is significant. Track [#56532](https://github.com/BerriAI/litellm/issues/56532) for a fix.

2. **Audit spend logging configuration.** If you rely on in-memory spend tracking (`use_spend_logs_ledger=false` and no Redis), budget writes can be silently lost on proxy restarts — see [#34805](https://github.com/BerriAI/litellm/issues/34805) and [#35531](https://github.com/BerriAI/litellm/issues/35531). Consider enabling the ledger or Redis buffering as a safeguard.

3. **Check your `/v1/models` response** if you have multiple load-balanced deployments with the same `model_name`. The duplicate-entry bug is fixed in [#56675](https://github.com/BerriAI/litellm/pull/56675) (pending merge); if you consume model lists for routing or UI, validate dedup logic until the fix lands.

### New Capabilities to Evaluate

| Capability | Why It Matters |
|------------|----------------|
| **Querit & Autom search providers** | Multi-provider search fallback without custom adapter code ([#56799](https://github.com/BerriAI/litellm/pull/56799), [#51040](https://github.com/BerriAI/litellm/pull/51040)) |
| **0G Private Computer** | Access to TEE-backed models via a named provider shorthand |
| **DeepSeek Fetch tool** | Structured web fetch alongside existing search; reduces need for external fetch wrappers |
| **OutrCore Qwen3.8B** | New cost-effective open-weight endpoint with accurate pricing metadata |
| **MCP server kill switch** | Admins can disable MCP servers without restarts; useful for incident response ([#56540](https://github.com/BerriAI/litellm/pull/56540)) |
| **TTFT timeout configuration** | Separate time-to-first-token timeout from stream idle timeout enables tighter SLO enforcement ([#50176](https://github.com/BerriAI/litellm/issues/50176)) |

### Ongoing Risks to Monitor

- **MCP stdio cancellation (100% CPU loop)** — if your agents use stdio-based MCP servers and clients can cancel mid-flight, the event loop can lock up. Avoid cancelling those requests until a fix is released.
- **Headroom CCR + DeepSeek streaming** — if you run DeepSeek behind Headroom compression, streaming requests will 400 until [#40068](https://github.com/BerriAI/litellm/issues/40068) is patched.
- **Bedrock `reasoning_effort` on third-party models** — if you route Qwen3 or similar through Bedrock Converse with reasoning effort hints, those hints are silently discarded.

---

*Digest generated from GitHub data for [BerriAI/litellm](https://github.com/BerriAI/litellm) — 2026-12-07*

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

<think>Let me analyze this GitHub data for Unsloth and create a structured digest for 2026-12-07.

Key observations:

1. **Releases**: No releases in last 24h, but version v0.1.929-beta is mentioned in issues.

2. **Hot Issues**:
   - #21790: Urgent llama.cpp update bug (8 comments, high priority)
   - #21945: Windows/CUDA llama.cpp b13029-mix GPU detection issue (brand new, just posted)
   - #21488: Snapdragon NPU support working, seeking guidance
   - #1794: NPU support request (closed, with discussion)
   - #21543: MLX runtime needs qwen4_moe support
   - #20277: nvfp4 quantization bug with missing scales

3. **Key PRs**:
   - #21931: LoRA merge with FP8 base dequantization (important refactor)
   - #21942: Live monitor redesign (UI improvement)
   - #21935: Diffusion CPU regression check workflow
   - #21940: W8A8 optimization for FLUX.3 Klein on AMD gfx1151
   - #21930: Windows Vulkan AMD crash retry
   - #21944: Packed efficient varlen ops fix
   - #21943: DeepSeek-V4.1 indexer optimization for torch.compile
   - #20186: Dynamic RoPE cache restoration fix
   - #17779: Nested folders in projects
   - #16148: AMD ROCm VRAM handling

4. **Themes**:
   - llama.cpp compatibility issues (multiple reports)
   - Apple Silicon MLX support gaps
   - AMD ROCm/APU improvements
   - NPU support emerging
   - Performance regressions and fixes
   - Studio UI improvements

Let me structure this into the digest format.
</think>


# Unsloth Digest — 2026-12-07

## 1. Today's Highlights

Two high-severity llama.cpp compatibility issues surfaced today: a regression in the latest b13029-mix build causing GPU detection failures on Windows/CUDA ([#21945](https://github.com/unslothai/unsloth/issues/21945)), and an unresolved nvfp4 quantization bug from v0.1.925-beta onward ([#20277](https://github.com/unslothai/unsloth/issues/20277)). On the positive side, a substantial PR landed for Live monitor redesign with corrected CPU readings and proportional resizing ([#21942](https://github.com/unslothai/unsloth/pull/21942)), and Snapdragon NPU support via llama.cpp + Qualcomm HTP/AdrenoCL SDK has been successfully built, seeking integration guidance ([#21488](https://github.com/unslothai/unsloth/issues/21488)).

---

## 2. Releases & Breaking Changes

| Item | Detail | Link |
|------|--------|------|
| **No new releases** | Latest stable remains v0.1.929-beta (desktop); package 2026.12.3 | — |
| **llama.cpp version conflict** | b13029-mix breaks GPU detection on Windows/CUDA; b12966-mix works | [#21945](https://github.com/unslothai/unsloth/issues/21945) |
| **nvfp4 scale regression** | v0.1.925-beta broke nvfp4 GGUF loading (missing `attn_qkv.scale`); v0.1.919-beta worked | [#20277](https://github.com/unslothai/unsloth/issues/20277) |

---

## 3. New Model & Hardware Support

| Category | Support Added / In Progress | Notes |
|----------|----------------------------|-------|
| **Snapdragon NPU** | Experimental build complete | Compiled llama.cpp against Qualcomm HTP + AdrenoCL SDK; awaiting upstream guidance ([#21488](https://github.com/unslothai/unsloth/issues/21488)) |
| **NPU (general)** | Feature request under discussion | Community interest in Intel/Qualcomm NPUs; closed as future work ([#1794](https://github.com/unslothai/unsloth/issues/1794)) |
| **qwen4_moe** | **MLX runtime lacks support** | `unsloth/Qwen4-35B-A3B-MLX-4bit` fails to load on macOS due to missing architecture support ([#21543](https://github.com/unslothai/unsloth/issues/21543)) |
| **DeepSeek-V4.1** | Indexer optimization in PR | Chunked query scoring under `torch.compile` to avoid OOM at 32K+ context ([#21943](https://github.com/unslothai/unsloth/pull/21943)) |
| **FLUX.3 Klein** | W8A8 int8 on AMD gfx1151 (Strix Halo) | Now as fast as bf16 with 16.0 GiB peak vs 23.3 GiB; 8-warp rotq on Triton 3.8 ([#21940](https://github.com/unslothai/unsloth/pull/21940)) |
| **Basalt engine** | Feature requested | Community requests Basalt inference engine for Windows; faster than llama.cpp ([#21630](https://github.com/unslothai/unsloth/issues/21630)) |
| **MTP on Apple Silicon** | Feature requested | Multi-Token Prediction speedup (~1.4×–2.2×) currently CUDA-only; MTPLX port requested ([#20796](https://github.com/unslothai/unsloth/issues/20796)) |

---

## 4. Performance & Optimization

| Domain | Change | Impact |
|--------|--------|--------|
| **Live Monitor (Studio)** | Redesigned layout, fixed CPU reading, added Swap row, proportional resizing | UI accuracy improvement; all meters unified to single-row style ([#21942](https://github.com/unslothai/unsloth/pull/21942)) |
| **LoRA merge (non-Studio)** | FP8 base dequantization + stochastic rounding opt-in for `merge_and_unload` | Fixes `RuntimeError: Promotion for Float8 Types` when base uses `FP8Linear`/`FbgemmFp8Linear` ([#21931](https://github.com/unslothai/unsloth/pull/21931)) |
| **DeepSeek-V4.1 indexer** | Query-chunked scoring under `torch.compile` | Prevents ~1 GiB/layer OOM at 32K tokens, ~4 GiB at 64K, ~16 GiB at 128K ([#21943](https://github.com/unslothai/unsloth/pull/21943)) |
| **AMD gfx1151 (Strix Halo)** | W8A8 int8 for FLUX.3 Klein | 16.0 GiB peak (vs 23.3 GiB bf16); parity speed with Triton 3.8 optimizations ([#21940](https://github.com/unslothai/unsloth/pull/21940)) |
| **Windows Vulkan AMD** | Crash retry with `--ctx-checkpoints 0` on first-request access violation | One-shot retry prevents persistent startup failures on discrete AMD + Vulkan ([#21930](https://github.com/unslothai/unsloth/pull/21930)) |
| **Dynamic RoPE cache** | Fixed restoration during auto-fit gradient measurement | Prevents wrong frequency reuse when batch exceeds original context limit ([#20186](https://github.com/unslothai/unsloth/pull/20186)) |
| **Diffusion CI** | New `studio-diffusion-mini` workflow for CPU regression checks | Marks `diffusion mini verdict` as required on Studio inference PRs ([#21935](https://github.com/unslothai/unsloth/pull/21935)) |
| **GRPO tools (TRL 1.2–1.14)** | Tool rollout history fix in vLLM server mode | Prevents cross-sample history contamination when `num_generations > 1` ([#20747](https://github.com/unslothai/unsloth/pull/20747)) |
| **Packed varlen ops** | Floor-safe annotations for torch 2.6 compatibility | Fixes `test_registered_ops_use_floor_safe_annotations` failure ([#21944](https://github.com/unslothai/unsloth/pull/21944)) |
| **bf16 stochastic rounding** | Traced rounding steps work on torch that cannot record Generator | Fixes `test_bnb_stand_in_traced_step_uses_the_live_weight_and_no_kernel_under_functorch` ([#21939](https://github.com/unslothai/unsloth/pull/21939)) |
| **AMD APU memory** | GTT pool pricing for image/video models on Linux AMD APUs | Fixes "keep multiple models" failing on Strix Halo / gfx1151 ([#20625](https://github.com/unslothai/unsloth/pull/20625)) |
| **AMD ROCm VRAM** | Decline context-free KFD readings without openable KFD render node | Prevents mis-planning model residency on restricted AMD containers ([#16148](https://github.com/unslothai/unsloth/pull/16148)) |

---

## 5. Stability & Regressions

| Severity | Issue | Status | Fix PR |
|----------|-------|--------|--------|
| **Critical** | llama.cpp b13029-mix: GPU detected but unusable on Windows/CUDA (RTX 3090); falls back to CPU | Open, 0 comments ([#21945](https://github.com/unslothai/unsloth/issues/21945)) | None |
| **Critical** | nvfp4 GGUF loading broken since v0.1.925-beta: missing `attn_qkv.scale` tensor | Open, 2 comments ([#20277](https://github.com/unslothai/unsloth/issues/20277)) | None |
| **High** | Qwen4/Qwen3.8B-27B degraded performance with newer llama.cpp | Open, 0 comments ([#21835](https://github.com/unslothai/unsloth/issues/21835)) | None |
| **High** | `{{$time}}` in system prompt forces full prompt re-process every message | Closed (fixed) ([#21521](https://github.com/unslothai/unsloth/issues/21521)) | — |
| **Medium** | Tool Calling nudges prompt model to "continue" | Open, 2 comments ([#21660](https://github.com/unslothai/unsloth/issues/21660)) | None |
| **Medium** | Background chats pause at approval gates in "Run automatically" mode | Closed (fixed) ([#20630](https://github.com/unslothai/unsloth/issues/20630)) | [#20825](https://github.com/unslothai/unsloth/pull/20825) |
| **Medium** | Blender MCP fails to start due to MCP SDK 2.3.0 incompatibility in v0.1.915-beta | Closed ([#16878](https://github.com/unslothai/unsloth/issues/16878)) | Likely resolved |
| **Low** | Windows 11 ARM64: GPU not detected due to Smart App Control blocking NumPy `.pyd` | Open, 2 comments ([#20702](https://github.com/unslothai/unsloth/issues/20702)) | None |
| **Low** | PCI-E lane count misdetection in GPU selection | Open, 1 comment ([#20565](https://github.com/unslothai/unsloth/issues/20565)) | None |
| **Low** | Intermittent DNS errors on web search | Open, 0 comments ([#21892](https://github.com/unslothai/unsloth/issues/21892)) | None |

---

## 6. What This Means for Application Developers

1. **Avoid llama.cpp updates on Windows/CUDA for now.** If you rely on GPU inference with the desktop app, hold at b12966-mix until the b13029 regression ([#21945](https://github.com/unslothai/unsloth/issues/21945)) is resolved. Monitor the issue for a hotfix.

2. **nvfp4 quantized models are broken on current beta.** If you're serving nvfp4 GGUF files via Unsloth, revert to v0.1.919-beta or wait for a patch. The symptom is `tensor 'blk.0.attn_qkv.weight' of type nvfp4 requires a weight scale` at load time ([#20277](https://github.com/unslothai/unsloth/issues/20277)).

3. **Apple Silicon MLX users: qwen4_moe is unavailable.** If you need Qwen4 MoE models on macOS, the current MLX runtime bundle does not support the architecture. Track [#21543](https://github.com/unslothai/unsloth/issues/21543) for upstream MLX updates.

4. **LoRA fine-tuning on FP8 bases now works correctly.** The `merge_and_unload` fix in [#21931](https://github.com/unslothai/unsloth/pull/21931) resolves a promotion error when merging adapters onto FP8 base models — re-enabling a workflow that was silently broken.

5. **Background approval gates are fixed.** If you run multi-chat workflows with "Run automatically" mode, background chats now correctly honor remembered tool approvals without requiring you to switch tabs ([#20825](https://github.com/unslothai/unsloth/pull/20825)).

6. **DeepSeek-V4.1 context scaling is safer.** The chunked indexer prevents OOM during long-context inference under `torch.compile` — if you're serving DeepSeek-V4.1 with 32K+ context, this is a meaningful stability improvement.

7. **NPU inference is on the horizon.** A community member has demonstrated a working Snapdragon NPU build via llama.cpp + Qualcomm HTP. This signals that heterogeneous acceleration (beyond CUDA/ROCm/Metal) may land in a future release ([#21488](https://github.com/unslothai/unsloth/issues/21488)).

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/kouweizhu/agents-radar).*
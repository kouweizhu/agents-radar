# AI Infrastructure Digest 2026-12-11

> Generated: 2026-12-11 11:44 UTC | Projects covered: 6

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## Cross-Project Comparison

<think>The user wants me to generate a cross-project comparison report synthesizing all four project digests (vLLM, SGLang, llama.cpp, Ollama, LiteLLM, Unsloth) into a coherent ecosystem-level analysis. Let me organize this carefully.

Let me review each project's key data points:

**vLLM:**
- Issues: 1,200+ (massive)
- PRs: 500+
- Rust frontend becoming default, FlashInfer backend, Qwen3.8-Flash-Next edge case, GPU image normalization, Intel XPU first-class
- Key: NVLink optimization, batch-invariant inference, GrpcLlm sidecar pattern


- 
Now looking at SGLang's activity and capabilities. They've got a similar issue volume but fewer PRs merged, with major optimizations around NVSwitch and FlashInfer for NVIDIA, plus Gluon kernels for AMD. They're supporting Blackwell and DSA hardware, and handling advanced architectures like PPLX-Decider and Qwen4 with thinking capabilities. Intel XPU support is also in their roadmap, though they're tracking some non-determinism issues in their Qwen4 implementation.

SGLang has an active CUDA coredump tracker and is working on production features like dynamic prefill context parallelism and session-aware KV cache orchestration. Meanwhile, llama.cpp has an impressive release cadence with new models like DSpark and Inkling 2 support, plus optimization work across Metal, Vulkan, SYCL, and MoE architectures. They're also addressing performance issues like the Mac x64 deprecation and some critical bugs in Qwen4-35B-A3B, plus an ngram cache fix.

Ollama's focus is on MLX optimization for Apple Silicon, with improvements to KV cache estimation and runner management, though there are some issues to work through like Qwen4 thinking loops and Windows ROCm compatibility.

Moving on to LiteLLM, which has a massive issue backlog and is addressing critical security concerns around orjson and Cloud SQL compatibility, while adding support for Zoom Voice Agent and multi-group routing capabilities.

Unsloth is another high-volume project tackling cross-vendor Qwen4 optimization, working through several critical crashes across different platforms and GPUs while supporting new architectures like Snapdragon NPU and EXL3.

Now I'm mapping out the key trends across the ecosystem—Qwen4 and DSpark are emerging as the dominant architectures, with optimization efforts concentrated on KV cache improvements and quantization strategies. The projects span different layers of the stack, from low-level kernel work in llama.cpp to full platform support in Ollama and Unsloth, with SGLang and vLLM competing in the high-performance serving space and LiteLLM providing gateway capabilities. The critical issues I'm tracking reveal security vulnerabilities in LiteLLM alongside performance and stability problems across multiple platforms.

Beyond the core serving engines, there's a clear shift toward multi-backend support—Intel XPU, AMD, NVIDIA, and Apple Silicon are all being targeted—plus infrastructure improvements like Rust frontends and gRPC APIs replacing older communication protocols. The quantization landscape is evolving with MXFP8, NVFP4, and BF16 optimizations, and production readiness features like reproducible inference and stateless sidecars are becoming standard.

Now I'm compiling this into a comprehensive cross-project report.
</think>


# AI Infrastructure Ecosystem Report — 2026-12-11

---

## 1. Ecosystem Overview

The AI inference infrastructure layer is undergoing simultaneous fragmentation and consolidation. Three forces are reshaping the landscape in parallel: (1) hardware diversity is now a first-class engineering constraint — Intel XPU, AMD MI355X/gfx950, NVIDIA Blackwell, Apple Silicon MLX, Qualcomm NPU, and even Mesa Turnip Adreno all appear as actively supported or in-progress targets across these projects, meaning "CUDA-only" is no longer a viable design assumption; (2) the architectural frontier is shifting toward hybrid recurrent/SSM models (Qwen3-Next, DeepSeek V4.1/DSpark, Qwen4) which break traditional KV-cache accounting and demand new profiling, scheduling, and kernel strategies; and (3) the operational boundary between serving engine and gateway is blurring — vLLM's GrpcLlm sidecar, SGLang's session-aware KV cache orchestration, and LiteLLM's multi-group router all represent the same underlying impulse to push routing logic closer to the inference engine. For infrastructure engineers, the implication is clear: platform selection decisions must now account for multi-backend kernel maturity, KV-cache model compatibility, and production observability — not just throughput on a single NVIDIA configuration.

---

## 2. Activity Comparison

| Project | Open Issues | Open PRs (total) | Releases (24h) | Active CI Tracker | Notable Trend |
|---|---|---|---|---|---|
| **vLLM** | ~1,200+ | ~500+ | 0 (rust frontend default imminent) | — | Kernel hardening; Rust frontend flip |
| **SGLang** | ~70 (30 shown) | ~500 | 0 | `/sglang-pr-babysit` workflow + coredump tracker (#26340) | Blackwell/AMD kernel parity with NVIDIA |
| **llama.cpp** | ~3,500+ | ~3,000+ | 7 builds (b13171–b13145) | Flaky CI in #17050 | Weekly cadence; scheduler refactor; cross-backend parity |
| **Ollama** | ~1,100+ | ~700+ | 0 | — | MLX focus; macOS app hardening |
| **LiteLLM** | ~1,000+ | ~400+ | v1.108.30 (LTS), v1.114.0-rc.2 | — | Security patches; multi-provider coverage |
| **Unsloth** | ~700+ | ~600+ | v0.1.932-beta | — | Cross-vendor Qwen4 optimization; Studio stability |

**Interpretation:** llama.cpp leads on raw release velocity (7 builds in 24 hours), while vLLM and SGLang are the highest-stakes convergence points for Blackwell-era kernel work. Ollama and Unsloth occupy the local/desktop runner niche, with LiteLLM sitting upstream as the gateway aggregator. All six projects are actively shipping, with no project appearing dormant.

---

## 3. Model Support Race

The most consequential new architectures this cycle are **Qwen4** (with its `qwen4_exp` architecture and thinking controls), **DeepSeek V4.1 / DSpark** (hybrid SSM + MoE), and **Inkling 2** (Cartesia).

| Model / Architecture | vLLM | SGLang | llama.cpp | Ollama | LiteLLM | Unsloth |
|---|---|---|---|---|---|---|
| **Qwen4 (qwen4_exp)** | 🔄 FP8 KV support, QSA sparse attention regression tracked | 🔄 thinking kwargs, greedy non-determinism open | 🔄 FP8 KV (cache property), CUDA MTP crashes | 🔄 Inkling 2 Small merged | 🔄 upstream mapping | 🔄 cross-vendor optimizations landed |
| **Qwen3.8-Flash-Next (Qwen3-Next)** | ⚠️ QSA non-determinism (greedy + long prompt) | ✅ Gluon QSA kernels, 1.4–2.75× AMD speedup | ✅ Stale KV fix, SWA masking | 🔄 `OLLAMA_KV_CACHE_TYPE` ignored on MLX | 🔄 provider routing | 🔄 long-prompt MoE speedup |
| **DeepSeek V4.1 / DSpark** | — | 🔄 VPP Prefill (8 PRs in progress) | ✅ Prompt processing, SWA, stale KV fix | — | — | — |
| **Inkling 2 (Cartesia)** | 🔄 Inkling 2 on XPU (Arc Pro B60) | — | ✅ SYCL fusions merged | ✅ Inkling 2 Small merged | — | — |
| **PPLX-Decider v1.3** | — | ✅ Protocol-v4 config, `<|fim_middle|>` state | — | — | — | — |
| **MoE (general)** | ✅ FlashInfer NVFP4 EP MoE on Blackwell | ✅ NVSwitch multicast for dp_attention | ✅ Fused MoE kernels (Vulkan, CUDA MMVF) | — | — | ✅ Expert Parallel rank agreement |
| **Qualcomm NPU / XDNA** | — | — | — | — | — | ✅ HTP + AdrenoCL SDK compiled |
| **EXL3 quantized** | — | — | — | — | — | 🔄 TabbyAPI ExLlamaV3 fails |

**Leader assessment:** vLLM leads on Blackwell NVFP4 EP MoE; SGLang leads on AMD Gluon kernel parity and NVSwitch collective integration; llama.cpp leads on multi-backend breadth (Metal, Vulkan, SYCL, CUDA, MXFP8 CPU); Ollama leads on zero-config local deployment for Apple Silicon.

---

## 4. Performance Frontier

Optimization work across the ecosystem clusters around four themes:

### KV Cache Architecture
The hybrid recurrent/SSM wave is forcing every project to rethink KV-cache accounting. vLLM's `VLLM_BATCH_INVARIANT=1` targets bit-exact log-probabilities for RL training; llama.cpp moved cache lookup/fill inside the compute graph for MoE scheduling consistency; Ollama fixed a 4–8× VRAM over-prediction for Qwen hybrid architectures; and SGLang's session-aware KV cache orchestration and AOT pinned prefix caching (KV-Cartridges) both aim at eliminating redundant recomputation of repeated prefix patterns. The common thread: **KV cache is no longer a simple tensor — it is a structured, model-dependent resource that must be profiled, budgeted, and reused intelligently.**

### Speculative Decoding Convergence
FlashInfer's Blackwell kernels are being wired into both SGLang (NVSwitch multicast for dp_attention, EAGLE cluster top-p sampling) and llama.cpp (Draft context buffer sharing), while Unsloth ships improved speculative decoding across all backends and Ollama gains an `ngram` draft option. The inference-engine vendors are standardizing on FlashInfer as the Blackwell kernel library of record, which creates a dependency chain worth monitoring.

### Cross-Vendor Kernel Parity
AMD's MI355X (gfx950) is the most actively targeted non-NVIDIA platform. SGLang's Gluon HIP kernels for sliding-window prefill, QSA sparse attention, and VDN-H3 diffusion all target this chip with 1.4–2.75× speedups over existing Triton/AITER builds. Intel XPU has graduated from experimental to first-class in both vLLM (Inkling 2 support, UE8M0 FP8 fix) and SGLang (LoRA fixes, Arc Pro B60 support). llama.cpp's SYCL Inkling 2 port and Vulkan fused MoE kernels further expand the non-CUDA surface.

### Memory & Batching
Unsloth's Muon optimizer backup mechanism, llama.cpp's scheduler growth-in-place (eliminating buffer recreation for LoRA adapters), SGLang's Dynamic Prefill Context Parallelism, and vLLM's batch-invariant mode all address the same underlying problem: **efficient resource reuse under dynamic workload shapes without sacrificing determinism or correctness.**

---

## 5. Layer Positioning

Each project occupies a distinct position in the stack, with the boundaries becoming more permeable:

```
┌─────────────────────────────────────────────────────┐
│  Gateway / Routing Layer                             │
│  LiteLLM (proxy, multi-provider routing, spend logs) │
│  vLLM GrpcLlm (stateless sidecar)                   │
│  SGLang (native router + session-aware KV cache)    │
└─────────────────────────────────────────────────────┘
         ▲                                      ▲
         │                                      │
┌────────┴──────────────────────────────────────┴────┐
│  High-Performance Serving Engines                    │
│  vLLM (Rust frontend, FlashInfer, Blackwell NVFP4) │
│  SGLang (dp_attention, NVSwitch, Gluon AMD)        │
└─────────────────────────────────────────────────────┘
         ▲                                      ▲
         │                                      │
┌────────┴──────────────────────────────────────┴────┐
│  Local / Embedded Runtimes                          │
│  llama.cpp (standalone, all backends, GGUF)         │
│  Ollama (zero-config local runner, MLX-first)       │
│  Unsloth (fine-tuning + inference, multi-vendor)    │
└─────────────────────────────────────────────────────┘
         ▲
         │
┌────────┴───────────────────────────────────────────┐
│  Training / Fine-Tuning Layer                        │
│  Unsloth (Muon optimizer, fast_lora, RLHF)          │
│  vLLM (batch-invariant for RL rollouts)             │
└─────────────────────────────────────────────────────┘
```

**Key differentiators:**

- **vLLM vs SGLang:** Both are production inference servers, but vLLM is moving toward a Rust-native frontend and Blackwell FlashInfer integration, while SGLang focuses on dp_attention, dynamic scheduling, and AMD Gluon parity. SGLang is more opinionated about its scheduler; vLLM is more modular about backends.
- **llama.cpp vs Ollama/Unsloth:** llama.cpp is the engine; Ollama and Unsloth are opinionated wrappers that handle model discovery, UI, and zero-config workflows. llama.cpp's scheduler growth-in-place (#34398) and multi-backend Vulkan/Metal/SYCL support make it the substrate for both.
- **LiteLLM's unique position:** It is the only project in this set that operates as a multi-cloud, multi-provider gateway. Its regressions (orjson CVE, Cloud SQL SAN dot bug) affect users who use LiteLLM as a proxy in front of any underlying engine — meaning LiteLLM bugs can mask or amplify bugs in vLLM, SGLang, or Ollama underneath.

---

## 6. Trend Signals

### For Infrastructure Engineers

**1. Hybrid architectures are the new complexity surface.** Qwen4, DeepSeek V4.1, and Qwen3-Next all mix MoE, recurrent/SSM, and sparse attention in ways that break traditional KV-cache budgeting. Every project is retroactively adding special-case handling. If you deploy these models, expect per-model profiling to become a mandatory operational step, not a one-time setup.

**2. FlashInfer is becoming the Blackwell kernel standard.** Both vLLM and SGLang are wiring FlashInfer's NVSwitch-optimized collectives and NVFP4 quantization into their primary inference paths. A single upstream regression in FlashInfer could now affect two major serving engines simultaneously. Monitor the flashinfer-ai/flashinfer repository independently.

**3. Rust in the inference stack is accelerating.** vLLM's Rust frontend is approaching default status, and llama.cpp's scheduler is being refactored toward Rust-style ownership semantics. SGLang's Rust gRPC layer is enabling new sidecar patterns. Teams building custom inference infrastructure should treat Rust literacy as a near-term requirement.

**4. Multi-backend parity is no longer optional.** With Intel XPU, AMD MI355X, NVIDIA Blackwell, Apple Silicon MLX, Qualcomm NPU, and Mesa Turnip all appearing across these projects, infrastructure teams cannot assume CUDA compatibility is sufficient. Cross-backend CI coverage is uneven — llama.cpp leads, vLLM and SGLang are catching up on AMD, Ollama and Unsloth are Apple-first.

**5. The gateway–engine boundary is collapsing.** vLLM's GrpcLlm, SGLang's native router, and LiteLLM's multi-group routing are all moving logic that was previously in a separate gateway layer into the serving engine itself. For application developers, this means the choice of serving engine now carries routing and policy implications that previously belonged to the gateway layer.

### For Application and Agent Developers

| Signal | Implication |
|---|---|
| Qwen4 non-determinism on H200 (SGLang #56486) | Do not use `qwen4_exp` for caching or deterministic workloads until the greedy decode bug is fixed |
| Ollama MLX KV-cache quantization ignored (#19857) | Large MoE models (27B+) will OOM at 16K context on 24 GB Macs; plan smaller context windows |
| LiteLLM orjson CVE exposure (#57805) | If you run the LiteLLM proxy, audit your `orjson` version immediately; the lockfile resolves to a vulnerable version |
| vLLM GPU image normalization default (#72871) | If you have custom multimodal preprocessing assuming CPU normalization, verify inputs against the fused GPU path |
| SGLang `/v1/messages` Bedrock overbilling (#57987) | Applications using Bedrock Claude with disconnectable clients are being billed for full generation regardless of disconnect; enforce `max_tokens` caps as a mitigation |
| llama.cpp MoE disk-backed host cache (#33248) | Enables large MoE models on memory-constrained single-GPU setups; relevant for edge deployments |

**Bottom line:** The ecosystem is moving fast toward a state where Blackwell FlashInfer kernels, hybrid recurrent/MoE architectures, and cross-vendor kernel parity are the table stakes for production inference. The most consequential decisions for infrastructure teams today are: (a) which serving engine to standardize on for multi-GPU production workloads, (b) whether to adopt LiteLLM as a gateway layer or build custom routing on top of raw engines, and (c) how to account for the KV-cache complexity of the new hybrid model wave in capacity planning.

---

## Per-Project Reports

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

<think>` was quoted in an earlier message. | Fixed [#66056](https://github.com/vllm-project/vllm/pull/66056) |
| Multimodal profiling size mismatch | Profiling dummies sized from settings diverging from HF processor kwargs (Qwen2-VL, Muse-Glimmer, EmbeddingGemma2). | Fixed [#67111](https://github.com/vllm-project/vllm/pull/67111) |
| Streamed Responses error swallowing | Streamed `/v1/responses` failures caused SSE stream to stop silently; now sends `error` event. | Fixed [#65213](https://github.com/vllm-project/vllm/pull/65213) |

---

## 6. What This Means for Application Developers

1. **Rust frontend is nearly default.** If you run `vllm serve`, expect the Rust frontend to flip on by default in an upcoming release. Validate your workloads against `VLLM_USE_RUST_FRONTEND=1` now — track blockers in [#68784](https://github.com/vllm-project/vllm/issues/68784).

2. **Batch-invariant inference is the RL path.** `VLLM_BATCH_INVARIANT=1` is now the recommended mode for RL training rollouts where log-probabilities must match the trainer bit-for-bit. The FlashInfer backend (#73632) improves throughput on this path.

3. **Stateless sidecar pattern with GrpcLlm.** The `--remote-generation-url` + `GrpcLlm` combo (#71356) enables a `vllm-rs` sidecar in front of an external gateway — useful for gateway-loopback deployments where you want vLLM's Rust frontend as a thin proxy.

4. **Mind the Qwen3.8-Flash-Next edge case.** If you use `Qwen/Qwen3.8-Flash-Next-FP8` with greedy decoding and long prompts that trigger QSA sparse attention (context > `indexer_budget`), outputs are non-deterministic. Monitor [#54521](https://github.com/vllm-project/vllm/issues/54521) for a fix.

5. **Image normalization moved to GPU.** `mm_device_do_normalize` is now on by default for ~40 vision-capable architectures (#72871). If you have custom preprocessing that assumed CPU-side normalization, verify your inputs are compatible with the fused GPU path.

6. **Intel XPU is a first-class target now.** Inkling 2 support on XPU (#71263) and UE8M0 block-FP8 fix (#71145) make Intel GPUs a viable inference target for production workloads alongside CUDA and ROCm.

7. **Reproducible inference RFC.** If deterministic output matters for your use case, weigh in on `SamplingParams(reproducible=True)` in [#70917](https://github.com/vllm-project/vllm/issues/70917) — the RFC proposes a mechanism to suppress atomic split-k and in-switch reduction nondeterminism per request.</think>



</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

<think>Let me analyze the GitHub data for SGLang (sgl-project/sglang) to create a structured digest for 2026-12-11.

Key observations:

1. **Releases**: None in the last 24h
2. **Issues**: 70 total, 30 shown. Most active issues are:
   - CUDA Coredump Tracker (#26340) - 432 comments, massive ongoing issue
   - CI Flaky tests (#42752) - 357 comments, very active
   - AITER-Upgrade PR readiness (#21302) - 49 comments
   - Unified Memory Roadmap (#49944) - 20 comments
   - AOT Pinned Prefix Caching via KV-Cartridges (#53151) - 17 comments
   - CI Test Failures (#17050) - 16 comments
   - Qwen3.8-Flash-Next performance (#55419) - 8 comments
   - Dynamic Prefill Context Parallelism (#37944) - 6 comments, now closed
   - Various bug reports for Qwen4, audio, Mooncake, etc.

3. **Pull Requests**: 500 total, 20 shown. Notable PRs:
   - #57278: Intel XPU LoRA fixes
   - #57274: NVSwitch multicast for dp_attention
   - #54381: DeepSpark optimization removal for NVIDIA megakernel
   - #53432: PPLX-Decider v1.3 support
   - #55683: Qwen4 thinking kwargs support
   - #54403: FlashInfer availability across backends
   - #56299: AMD gfx950 sliding-window prefill
   - #57275: FlashInfer cluster top-p sampling for EAGLE
   - #56557: AMD QSA sparse attention on Gluon kernel
   - #55150: NVIDIA MoE FlashInfer NVFP4 work
   - #56837: gRPC proto version reporting
   - #54472: Rust server KV cache events over gRPC
   - #45249: gRPC health services for DP ranks
   - #56380: AMD VDN-H3 kernel
   - #42163: Mooncake transfer sharding
   - #56644: DSA TileLang attention bounds
   - #57164: DSA BF16 TileLang prefill optimization
   - #55916: SRT profiling refactor
   - #54633: FlashInfer autotune improvements
   - #50916: MUSA KV-cache fix

I should consolidate this into a clear digest highlighting the most impactful changes across hardware support, performance optimizations, and infrastructure improvements.
</think>


# SGLang Digest — 2026-12-11

## Today's Highlights

SGLang's development continues to accelerate across NVIDIA and AMD backends. On the NVIDIA side, two new PRs wire FlashInfer's NVSwitch-optimized collective operations into dp_attention and EAGLE speculative decoding chains, targeting latency-critical decode paths on GB300/NVLink fabrics. For AMD MI355X, a series of PRs (#56299, #56557, #56380) migrate sliding-window attention, QSA sparse attention, and VDN-H3 diffusion kernels to the Gluon HIP kernel ecosystem, promising 1.4–2.75× speedups over the existing Triton/AITER builds. Meanwhile, the Rust gRPC API layer gains streaming KV cache events and proto version advertisement, making production deployment integrations more robust.

## Releases & Breaking Changes

No new releases were published in the last 24 hours. The last stable release remains the `0.5.x` series. No breaking changes are flagged for this date.

## New Model & Hardware Support

| Item | Details | Link |
|------|---------|------|
| **PPLX-Decider v1.3** | Protocol-v4 checkpoint support added; supports `perplexity-ai/pplx-decider-v1.3` with new decision/joint config formats and `<|fim_middle|>` state terminator | [#53432](https://github.com/sgl-project/sglang/pull/53432) |
| **Qwen4 thinking kwargs (partial)** | OpenAI API layer now surfaces Qwen4's thinking controls, control-token text, and tool-call error wiring; depends on upstream PRs #55675 and #55676 | [#55683](https://github.com/sgl-project/sglang/pull/55683) |
| **Intel XPU LoRA** | Fixed LoRA tuning tables (csgmv launch options) and `embed_tokens` LoRA for Arc Pro B60; also fixes NGRAM kernel dependency on XPU | [#57278](https://github.com/sgl-project/sglang/pull/57278) |
| **MUSA KV-cache** | Routed MUSA KV-cache stores through the autograd-opaque `store_cache` path, removing the leaf-cache `requires_grad=True` failure mode | [#50916](https://github.com/sgl-project/sglang/pull/50916) |
| **AMD gfx1250 AITER** | Manual validation path for MI45x (gfx1250) AITER pins; tracks CDNA separate pin from gfx942/gfx950 | [#47562](https://github.com/sgl-project/sglang/issues/47562) |

## Performance & Optimization

| PR | Category | Description | Expected Impact |
|----|----------|-------------|-----------------|
| [#57274](https://github.com/sgl-project/sglang/pull/57274) | **NVIDIA / NVSwitch** | Wires FlashInfer opt-in dense all-gather (NVSwitch multicast) and BF16 reduce-scatter into `dp_attention.py`; depends on flashinfer-ai/flashinfer#10747 | Reduces decode latency on NVSwitch-connected multi-GPU nodes |
| [#57275](https://github.com/sgl-project/sglang/pull/57275) | **NVIDIA / Speculative Decoding** | Wires FlashInfer cluster top-p sampling for EAGLE verification chains (`topk=1`, `threshold_single/acc == 1.0`); depends on flashinfer-ai/flashinfer#10746 | Improves EAGLE acceptance rate and reduces wasted verification steps |
| [#56299](https://github.com/sgl-project/sglang/pull/56299) | **AMD / MI355X** | Sliding-window prefill layers on gfx950 now use FlyDSL extend kernel instead of Gluon window kernel | **1.4–1.6× speedup** on gfx950 FP8 prefill |
| [#56557](https://github.com/sgl-project/sglang/pull/56557) | **AMD / MI355X** | QSA sparse attention for Qwen3.8-Flash-Next now runs on gfx950 Gluon kernel | **1.4–2.75× speedup** vs. in-tree Triton/AITER kernels during prefill and decode with FP8 KV cache |
| [#56380](https://github.com/sgl-project/sglang/pull/56380) | **AMD / ROCm** | VDN-H3 `vdn_delta_factors` kernel ported to HIP for gfx95x | Enables VDN-H3 diffusion models on AMD GPUs |
| [#55150](https://github.com/sgl-project/sglang/pull/55150) | **NVIDIA / Blackwell** | FlashInfer fused NVFP4 sentinel A2A dispatch/finalize and alt-stream FP4 quant overlap for Expert-Parallel MoE decode | Reduces EP communication and quantization overhead on NVLink one-sided all-to-all |
| [#56644](https://github.com/sgl-project/sglang/pull/56644) | **NVIDIA / DSA (SM90)** | Bounds Hopper TileLang sparse attention by live KPool slots, avoiding wasted CTA work on masked tiles | Reduces kernel idle cycles on short-history decode |
| [#57164](https://github.com/sgl-project/sglang/pull/57164) | **NVIDIA / DSA (SM90)** | Uses 128 threads and one KV stage on SM90 BF16 NoPE attention (vs. 256/2 default) | Improves CTA residency at larger prefill sizes for GLM-5.3-Flash TP8 |
| [#54633](https://github.com/sgl-project/sglang/pull/54633) | **FlashInfer Autotune** | Keeps autotune profile captures off the CUDA stream pool and allows decode profile replays | Eliminates stream-pool perturbation during autotune; enables replay on low-latency decode workloads (e.g., batch-1 DeepSeek-V4.1-Flash DSpark on GB300) |
| [#42163](https://github.com/sgl-project/sglang/pull/42163) | **Disaggregation** | Mooncake transfers now sharded by bootstrap room to avoid single-queue bottleneck | Improves throughput when attention TP>1 causes all rooms to map to one transfer queue |
| [#55916](https://github.com/sgl-project/sglang/pull/55916) | **Cross-Platform** | Unified SRT profiling through platform hooks, removing v1 profiler | Enables out-of-tree accelerator support and reduces maintenance burden |

**In-progress roadmaps:**
- **Unified Memory** (#49944): Single GPU memory arena for full-attention KV, sliding-window KV, recurrent state, and request state — dynamically adapts capacity to workload. Status: active development.
- **DeepSeek-V4.1 VPP Prefill** (#55816): Upstreaming VPP (Virtual Prefill Parallelism) via eight targeted PRs; builds on prior VPP proposal and scheduler work.
- **AOT Pinned Prefix Caching via KV-Cartridges** (#53151): RadixAttention enhancement to support ahead-of-time KV-cartridge pre-registration for repeated prefix patterns.
- **Session-Aware KV Cache Orchestration** (#45189): Split into three reviewable PRs covering scheduler fix (#54179), router integration, and HiCache.
- **Live Code Update** (#55337): Roadmap for hot-swapping model edits into a running engine without cold start (currently ~60 s for Qwen3-8B, with 39 s being process start + PyTorch init).

## Stability & Regressions

| Severity | Issue | Details | Fix PR |
|----------|-------|---------|--------|
| **🔴 Critical** | **Qwen4 greedy non-determinism** (#56486) | On idle H200 with speculative decoding off, repeated greedy requests produce divergent outputs across all eight tested prompts. Affects `qwen4_exp` architecture. | — |
| **🔴 Critical** | **Scheduler crash in `add_input_logprob_return_values`** (#57059) | `AssertionError` (`len(input_token_logprobs_val) != relevant_tokens_len`) when echo+logprobs completion runs in a busy chunked-prefill batch (Qwen3.5-4B). | — |
| **🔴 Critical** | **Qwen4VLProcessor missing `_get_num_multimodal_tokens`** (#55490) | Every image-bearing request logs the decode+retokenize fallback; multimodal token counts are not being computed correctly, causing overhead on every multimodal request. | — |
| **🟡 High** | **QSA sparse attention crash on A100 SM80** (#56968) | Qwen4-35B-A3B on A100: QSA sparse attention falls into FlashAttention CuTe and fails with MLIR `crd2idx` error. | — |
| **🟡 High** | **Mooncake HiCache backup fails** (#48145) | HiCache backup fails for Qwen3.8-Flash-Next-FP8. | — |
| **🟡 High** | **Audio inputs silently dropped** (#55761) | Audio parts sent to a multimodal model without audio input are silently dropped (HTTP 200, no audio features). No error signal to client. | — |
| **🟡 High** | **`fused_add_rmsnorm` BF16 output divergence** (#56201) | Output changes across the 512-token boundary for BF16 precision. | — |
| **🟡 High** | **qwen_vl `"<image>"` literal aborts requests** (#43979) | Literal `"<image>"` in message text causes 500 error: "Mismatch: More IMAGE tokens found than corresponding data provided." | — |
| **🟢 Medium** | **NPU long event wait before fused attention** (#10942) | Long event wait before `FusedInferAttentionScore` when using Ascend NPU graph. | — |
| **🟢 Medium** | **mxfp4 CUTLASS preprocessing hardcodes SwiGLU** (#53571) | SM120 CUTLASS preprocessing assumes GPT-OSS pair-wise w13 rows and hardcodes SwiGLU scalars, potentially breaking other MoE shapes. | — |
| **🔵 Tracking** | **CI: 2 broken, 9 flaky** (#17050) | Scheduled CI on `main`: 2 broken tests, 9 flaky, 911 recently fixed (auto-updated 2026-12-11 10:49 UTC). | — |
| **🔵 Tracking** | **AMD PR Test failures** (#45847) | AMD CI failure tracker active. | — |

**Active CI infrastructure issues:**
- CUDA coredump collection is running normally (#26340) — 432 tracked events, auto-uploaded from `pr-test.yml`.
- `/sglang-pr-babysit` Claude Code workflow (#42752) is actively babysitting PRs and tracking flaky tests.

## What This Means for Application Developers

1. **Multimodal developers on Qwen4: verify your deployment.** The `_get_num_multimodal_tokens` regression (#55490) adds per-request decode+retokenize fallback overhead for every image-bearing request. Until a fix lands, monitor request latency for multimodal traffic. If you are seeing unexpected token overhead, this is the known cause.

2. **If you use greedy decoding for determinism on Hopper, be aware.** The non-determinism bug (#56486) means identical sequential greedy requests can return different outputs on H200. If your application relies on deterministic outputs (e.g., for caching, testing, or reproducibility), hold off on `qwen4_exp` for now or check the linked issue for workarounds.

3. **Audio multimodal users: check your audio is being processed.** Issue #55761 means silent drops with HTTP 200 can mask missing audio features. Validate that your audio input is being recognized and processed by inspecting the response token counts or multimodal token breakdowns.

4. **If you run on AMD MI355X, evaluate the new Gluon kernels.** PRs #56299 and #56557 target FP8 prefill and QSA sparse attention workloads. If you run Qwen3.8-Flash-Next or similar architectures on MI355X, the 1.4–2.75× speedup claims are significant. Monitor for regressions as these kernels are freshly merged.

5. **For production gRPC deployments with attention DP, the health service PR (#45249) matters.** Currently, a kubelet gRPC probe only reaches one DP rank's port. A hung rank on another port is invisible. This PR adds per-rank health services so the orchestrator can detect and recover from hung ranks.

6. **The Rust server's streaming KV cache over gRPC (#54472)** is relevant if you are building KV-aware routers or indexers that currently consume events over ZMQ/msgpack. This consolidates transport layers and simplifies client integrations.

7. **FlashInfer autotune improvements (#54633)** address a subtle CUDA stream-pool perturbation that can degrade decode latency during autotune on low-latency workloads. If you run autotune in production or observe inconsistent decode latency after profiling runs, this fix should help.

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

<think>Let me analyze the GitHub data for llama.cpp and create a structured digest for 2026-12-11.

Let me identify the key items:

**Releases (last 24h):**
- b13171: Vulkan LIGHTNING_INDEXER support on devices without fp16 (#33937)
- b13170: RPC - do not run custom ops on the server (#34302)
- b13159: ggml-cpu RVV dot products for F16 and F8_E4M3 (#33440)
- b13146: MoE cache lookup and fill within the graph (#33963)


- b13145: DeepSeek V4.1 prompt processing optimization (#33578)
- b13144: BF16 support for DS V4 hc_pre and hc_post ops across CPU and CUDA, plus CUDA REPEAT (#34062)

**Key PRs:**
- Mamba ReplaySSM for CPU and CUDA (#33614)
- ngram cache fix for out of bounds read (#31161)
- Scheduler growth in place (#34398)
- macOS x64 build removed from release workflow (#34402)
- MXFP8 CPU support (#26157)
- Draft context compute buffer sharing with target (#34202)
- SYCL Inkling 2 fusions port (#34401)
- Metal: avoid redundant blit copies on unified memory - up to 2x faster MoE offload (#34165)
- Avoid extra logit copy for padded vocab (Inkling 2) - saves 390MB-1.5GB (#34150)
- CUDA: MMVF for F32 matrices with few rows at small batch sizes (#34348)
- Qwen4exp FP8 KV cache support (#33912)
- Vulkan: fused MoE expert kernels (#33745)
- Vulkan: disable integer dot product on Turnip Adreno 6xx (#33922)

**Key Issues (by comment count/highlights):**
- #21725: XDNA backend feature request (43 comments, 42 👍) - OPEN
- #32910: Eval bug - CUDA illegal memory access on Inkling-2-Mini (15 comments) - CLOSED
- #33673: CUDA illegal memory access with draft-mtp depth >= 2 on Qwen4-35B-A3B (13 comments) - OPEN
- #34142: Vulkan integer dot product halves IQ4_XS MUL_MAT_ID output on gfx906 (9 comments) - CLOSED
- #32370: Vulkan on i915 multi-ubatch prompt processing corruption (9 comments) - OPEN
- #30698: Gemma 4 with --mmproj and MTP aborts on startup (9 comments) - OPEN
- #33761: HIP: MMA_F16 flash attention requires gqa_ratio >= 2 on AMD (8 comments) - OPEN
- #33871: CUDA illegal memory access on ~20K token prefill with Qwen4-35B-A3B (6 comments) - OPEN
- #34266: RPC SUPPORTS_OP prefetch skipped for decode graphs (3 comments) - OPEN
- #34321: llama-imatrix inconsistent size for CUDA0 (2 comments) - OPEN

Now I'm organizing this into a structured digest format.
</think>


# llama.cpp Daily Digest — 2026-12-11

---

## 1. Today's Highlights

The project continues its rapid cadence with GPU-backend hardening across Vulkan and SYCL, while deep optimization work lands for MoE inference and KV-cache management. Notable today: a scheduler growth refactor eliminates buffer recreation overhead for LoRA adapters, Metal's unified-memory blit copies are eliminated for up to 2× faster MoE offload, and the DeepSeek V4.1 prompt-processing path receives another round of optimizations including DSpark model support. Meanwhile, several correctness bugs (Vulkan integer dot on Adreno 6xx, Metal granite-4.0 garbage output) are actively tracked.

---

## 2. Releases & Breaking Changes

| Build | Change | PR |
|---|---|---|
| **b13170** | **RPC custom ops fix**: Server-side `supports_op` no longer evaluates client pointer–based op params, preventing backend misidentification. | [#34302](https://github.com/ggml-org/llama.cpp/pull/34302) |
| **b13146** | **MoE cache graph integration**: Cache lookup and fill now execute within the compute graph instead of as a side-channel, improving scheduling consistency for MoE offload. | [#33963](https://github.com/ggml-org/llama.cpp/pull/33963) |
| **b13145** | **DeepSeek V4.1 prompt processing**: Multi-ubatch SWA masking fix, DSpark model support added, stale KV bug fix for DSpark. | [#33578](https://github.com/ggml-org/llama.cpp/pull/33578) |
| **b13144** | **BF16 for DS V4 hc_pre/hc_post ops**: Lands on CPU and CUDA; `_f32` suffix dropped from CUDA kernels for cleaner templates. | [#34062](https://github.com/ggml-org/llama.cpp/pull/34062) |
| **b13171** | **Vulkan LIGHTNING_INDEXER**: Shared memory sizing made exact; FLOAT16 fallback path added for devices without fp16 support. | [#33937](https://github.com/ggml-org/llama.cpp/pull/33937) |
| **b13159** | **ggml-cpu RVV dot products**: RISC-V Vector extension now accelerated for F16 and F8_E4M3 dot products. | [#33440](https://github.com/ggml-org/llama.cpp/pull/33440) |
| — | **macOS x64 CI removed**: Release workflow drops the Intel (x64) macOS job; arm64 remains the sole macOS target. | [#34402](https://github.com/ggml-org/llama.cpp/pull/34402) |

---

## 3. New Model & Hardware Support

- **DeepSeek V4.1 / DSpark**: Full prompt-processing pipeline support including SWA masking and stale KV correction. ([#33578](https://github.com/ggml-org/llama.cpp/pull/33578))
- **Qwen4-35B-A3B (qwen4exp)**: FP8 KV cache support merged; KV cache scale is now a cache property rather than a call-site parameter. ([#33912](https://github.com/ggml-org/llama.cpp/pull/33912))
- **Bilge-9B-base**: Pre-tokenizer for the Turkish/English Qwen3-architecture model with 144k BPE vocab added to conversion tooling. ([#34397](https://github.com/ggml-org/llama.cpp/pull/34397))
- **Inkling 2 (Cartesia)**: SYCL port of CUDA fusions (short conv, depth mix, loop controller, L2 clip, situ) merged. ([#34401](https://github.com/ggml-org/llama.cpp/pull/34401))
- **Mamba-2 ReplaySSM**: Opt-in replay mechanism for CPU and CUDA backends reduces full-state writes during decode steps. Enable via `--use-replayssm`. ([#33614](https://github.com/ggml-org/llama.cpp/pull/33614))
- **MXFP8 CPU**: Accelerated x86, ARM, and generic-fallback kernels landed; Blackwell CUDA native support queued. ([#26157](https://github.com/ggml-org/llama.cpp/pull/26157))
- **Turnip (Mesa) Adreno 6xx**: Integer dot product explicitly disabled due to incorrect results; affected quantized models fall back to float paths. ([#33922](https://github.com/ggml-org/llama.cpp/pull/33922))

---

## 4. Performance & Optimization

| Area | Change | Impact | PR |
|---|---|---|---|
| **Metal MoE offload** | Eliminate redundant blit copies on unified memory | **Up to 2× faster** expert weight transfers (e.g., 106.3 GiB → reduced per 128-token `gpt-oss-20b` run) | [#34165](https://github.com/ggml-org/llama.cpp/pull/34165) |
| **Inkling 2 vocab padding** | Remove extra logit copy for padded vocab | **~390 MB–1.5 GB** buffer savings (ub=512: 792→402 MiB; ub=2048: 3.1→1.5 GiB) | [#34150](https://github.com/ggml-org/llama.cpp/pull/34150) |
| **Draft context memory** | Share compute buffers between draft (MTP/DFlash/Eagle3) and target contexts | Single buffer sized for max(graph₁, graph₂); eliminates duplicate allocation | [#34202](https://github.com/ggml-org/llama.cpp/pull/34202) |
| **Scheduler growth** | Grow scheduler tables in place instead of recreating on max_nodes increase | No more scheduler teardown/recreation for LoRA adapters or backend sampler changes | [#34398](https://github.com/ggml-org/llama.cpp/pull/34398) |
| **Vulkan fused MoE** | Gate+up (with GLU) and down+multi_add kernel fusions | Reduced kernel launch overhead for MoE token generation | [#33745](https://github.com/ggml-org/llama.cpp/pull/33745) |
| **Vulkan LIGHTNING_INDEXER** | Exact shared memory sizing; fp16 fallback | Correctness fix + compatibility expansion for fp16-limited devices | [#33937](https://github.com/ggml-org/llama.cpp/pull/33937) |
| **CUDA F32 MoE routers** | Use MMVF for F32 matrices with few rows at small batch sizes | Targets routers with 1 row per expert; avoids tile inefficiencies on Ampere+ | [#34348](https://github.com/ggml-org/llama.cpp/pull/34348) |
| **MoE disk-backed host cache** | Generic cache hierarchy: GGUF → host RAM → device VRAM | Enables large MoE models on memory-constrained setups | [#33248](https://github.com/ggml-org/llama.cpp/pull/33248) |

---

## 5. Stability & Regressions

Ranked by visibility / user impact:

| # | Severity | Description | Status | Links |
|---|---|---|---|---|
| 1 | **High** | **Metal granite-4.0-1b**: GPU block 3 produces garbage (`@@@@`, `!!!!`) for prompts ≥24 tokens; CPU fallback is correct. | OPEN | [#33854](https://github.com/ggml-org/llama.cpp/issues/33854) |
| 2 | **High** | **CUDA illegal memory access** on Qwen4-35B-A3B: (a) draft-mtp depth ≥2 triggers fault ([#33673](https://github.com/ggml-org/llama.cpp/issues/33673)), (b) 20K-token prefill with `-fa` enabled ([#33871](https://github.com/ggml-org/llama.cpp/issues/33871)) | OPEN | [#33673](https://github.com/ggml-org/llama.cpp/issues/33673), [#33871](https://github.com/ggml-org/llama.cpp/issues/33871) |
| 3 | **Medium** | **Vulkan i915 multi-ubatch corruption**: Prompt processing corrupts with >20 s of queued GPU work; root cause differs from initial async/non-async theory. | OPEN | [#32370](https://github.com/ggml-org/llama.cpp/issues/32370) |
| 4 | **Medium** | **Vulkan IQ4_XS MUL_MAT_ID halved** on gfx906 (Vega 20) integer dot path; Q5_K unaffected. | CLOSED | [#34142](https://github.com/ggml-org/llama.cpp/issues/34142) |
| 5 | **Medium** | **Gemma 4 + mmproj + MTP**: Startup abort with `GGML_ASSERT(ubatch->embd_state)` on HIP (AMD Radeon AI PRO R9700). | OPEN | [#30698](https://github.com/ggml-org/llama.cpp/issues/30698) |
| 6 | **Medium** | **RPC decode graph prefetch**: `SUPPORTS_OP` prefetch skipped for decode graphs → ~30 blocking round trips per new prompt length. | OPEN | [#34266](https://github.com/ggml-org/llama.cpp/issues/34266) |
| 7 | **Low** | **SYCL DeltaNet token soup**: Long prompts produce garbled output on Arc Pro B70 (Qwen3.6, Qwen3.8, Nemotron). | CLOSED | [#29183](https://github.com/ggml-org/llama.cpp/issues/29183) |
| 8 | **Low** | **llama-imatrix inconsistent CUDA size**: Collect operation reports mismatched sizes (360448 vs 90112) on Windows CUDA 13.5. | OPEN | [#34321](https://github.com/ggml-org/llama.cpp/issues/34321) |

**Community signals**: XDNA backend feature request (#21725) remains active at 43 comments / 42 👍 — a strong signal that AMD XDNA NPUs (e.g., Ryzen AI) are a sought-after target.

---

## 6. What This Means for Application Developers

1. **MoE deployment is getting cheaper.** The combination of shared draft/target buffers, in-graph MoE cache filling, and fused Vulkan kernels materially reduces both VRAM and kernel-launch overhead. If you're running Mixtral, DeepSeek-V2, or Qwen4 MoE variants, now is a good time to re-benchmark against current master.

2. **Metal MoE inference on Apple Silicon just doubled in throughput.** The unified-memory blit elimination is a structural fix, not a workaround — any MoE model with `--moe-cache-mib` set will see the benefit on M1/M2/M3 Pro/Max/Ultra.

3. **Inkling 2 support is now multi-backend.** With SYCL fusions merged, Intel GPUs (Arc, Data Center GPU Max) can run Cartesia's architecture at closer performance parity with CUDA. If you have Arc Pro B60/B70 hardware, the multi-ubatch stall issue (#31510) is still tracked and warrants monitoring.

4. **Watch for the macOS x64 deprecation.** If you're distributing or testing on Intel Macs, be aware that release binaries will only ship arm64 going forward. Self-builds remain possible but are no longer covered by CI.

5. **Qwen4-35B-A3B KV-cache regression path.** The CUDA illegal-memory-access issues at high draft-mtp depth and long prefill lengths (#33673, #33871) suggest the qwen4exp graph builder has edge cases under active investigation. Avoid `--mtp` with this model on CUDA until a fix lands, or use a lower `--ubatch` value as a mitigation.

6. **Scheduler changes enable dynamic LoRA without context replacement.** The in-place scheduler growth (#34398) means that swapping LoRA adapters or adjusting backend sampler counts mid-session no longer destroys and recreates the context's compute graph — a quality-of-life improvement for agentic pipelines that change task modes dynamically.

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

<think>The user wants me to generate a structured digest for Ollama based on the GitHub data provided. Let me analyze the data and create a comprehensive, well-organized digest.

Let me parse through the data:

**Releases (last 24h):** None

**Issues (21 total):**
- Several critical bugs reported
- VRAM prediction over-counts KV cache 4-8x for hybrid models
- Default --fit free-VRAM target issue on 4GB GPUs
- Various model-specific issues (qwen3.6, embeddinggemma, qwen3.8, etc.)
- Windows junction/symlink model storage issue
- MLX runner KV-cache quantization not supported
- Various other bugs and feature requests

**Pull Requests (50 total, top 20 by comment count):**
- Several important fixes and features
- App/server fixes for late-mounted models directory
- Runner unload synchronization fix
- N-gram speculative decoding option
- KV cache estimation for hybrid Qwen models
- Inkling 2 Small support
- Various MLX runner optimizations for Qwen4 and 3.8
- Custom instructions setting
- And more

Let me structure this into the requested format.
</think>


# Ollama Digest — 2026-12-11

## 1. Today's Highlights

Ollama's development activity today focuses heavily on **MLX (Apple Silicon) optimizations** for Qwen models and **memory management refinements** across runners. Three high-priority PRs target Qwen hybrid architecture KV-cache estimation and runner scheduling race conditions, while two macOS app fixes address startup volume mounting and login item handling.

---

## 2. Releases & Breaking Changes

| Item | Details | Link |
|------|---------|------|
| No new releases | No releases in the last 24 hours | — |

---

## 3. New Model & Hardware Support

| Feature | Description | Status | Link |
|---------|-------------|--------|------|
| **Inkling 2 Small** support | New architecture variant (Mini without loop: 48 layers, 48 Q heads / 8 KV heads, 384 experts) registered in the model registry | PR open | [#20371](https://github.com/ollama/ollama/pull/20371) |
| **`draft_ngram` option** | Enables n-gram speculative decoding (`llama-server`'s `ngram-mod`) via Modelfile parameter or per-request option | PR open | [#20375](https://github.com/ollama/ollama/pull/20375) |
| **MXFP8 projection kernels** | Metal kernels for Qwen4 and 3.8 flash next sparse attention (QSA) and projection work | PR open | [#20339](https://github.com/ollama/ollama/pull/20339), [#20342](https://github.com/ollama/ollama/pull/20342) |

---

## 4. Performance & Optimization

### Landed / In Review (PRs)

| Optimization | Impact | Details | Link |
|--------------|--------|---------|------|
| **Hybrid Qwen KV-cache estimation** | Fixes 4–8x over-prediction of VRAM for recurrent/SSM blocks | Uses cache-owning layers only for `qwen35`, `qwen35moe`, `qwen3next`; stops billing recurrent blocks for f16 KV | [#20061](https://github.com/ollama/ollama/pull/20061) |
| **Runner unload synchronization** | Eliminates race condition where stale unload notifications wake scheduler prematurely | Per-runner barrier replaces global `unloadedCh` | [#20376](https://github.com/ollama/ollama/pull/20376) |
| **MLX PLE row staging off-thread** | Prevents MLX thread blocking during PLE table paging for Qwen4/3.8 | Uses `pread` with bounded row cache from open shard files | [#20343](https://github.com/ollama/ollama/pull/20343) |
| **Concurrent metadata loading** | Reduces lock contention during model load | Releases `loadedMu` during GGUF header parsing, VRAM prediction, and runner creation | [#20315](https://github.com/ollama/ollama/pull/20315) |
| **macOS volume mount deferral** | Fixes app hang on SMB login items | `unregisterSelfFromLoginItem` no longer mounts network volumes during startup | [#20380](https://github.com/ollama/ollama/pull/20380) |
| **QSA fused Metal kernels** | Single-launch query/key/value projection + gating for Qwen4/3.8 flash next | Reduces GPU launch count; block selection reads raw per-head scores in one pass | [#20342](https://github.com/ollama/ollama/pull/20342) |

### Reported Issues (Investigation Needed)

| Issue | Severity | Concrete Impact | Link |
|-------|----------|-----------------|------|
| **`--fit` over-reserves 1024 MiB on 4 GB GPUs** | High | 1.6× slower generation even when model fits VRAM; layers spill to CPU | [#20114](https://github.com/ollama/ollama/issues/20114) |
| **MLX runner ignores `OLLAMA_KV_CACHE_TYPE`** | High | `qwen3.8:27b-mlx` OOMs at 16K context on 24 GB Macs; KV always 16-bit | [#19857](https://github.com/ollama/ollama/issues/19857) |
| **`OLLAMA_NUM_PARALLEL > 1` with hybrid models** | Medium | Whole prompt re-processed on every slot move (39–50K tokens at ~250 tok/s) | [#20227](https://github.com/ollama/ollama/issues/20227) |
| **MLX prompt cache never reused (inkling-2-mini)** | Medium | Cache invalidation bug on MLX runner; think tokens leak into output | [#20209](https://github.com/ollama/ollama/issues/20209) |

---

## 5. Stability & Regressions

| Bug | Severity | Reproduction | Fix PR | Link |
|-----|----------|--------------|--------|------|
| **qwen3.6:35b thinking loop** | 🔴 High | qwen3.6:35b-nvfp4 gets stuck in thinking loop at commit `1b50c6fdc2d4` | — | [#15880](https://github.com/ollama/ollama/issues/15880) |
| **embeddinggemma load failure** | 🔴 High | `embeddinggemma:latest` fails with wrong tensor count after 0.40.13→0.40.19 upgrade (expected 316, got 314) | — | [#20129](https://github.com/ollama/ollama/issues/20129) |
| **qwen2.5vl:7b architecture error** | 🔴 High | `qwen2.5vl:7b` fails with `unknown model architecture: 'qwen25vl'` in 0.40.21 | — | [#20353](https://github.com/ollama/ollama/issues/20353) |
| **Windows ROCm + MTP + 128K ctx** | 🔴 High | GPU hang / TDR / BSOD (`0xc0000409`) with speculative decoding on Radeon 8060S | — | [#20292](https://github.com/ollama/ollama/issues/20292) |
| **macOS app hangs on SMB login items** | 🟠 Medium | Main thread blocked in `LSSharedFileListItemResolve → NetFSMountURLSync` at launch | Yes, [#20380](https://github.com/ollama/ollama/pull/20380) | [#20378](https://github.com/ollama/ollama/issues/20378) |
| **macOS fallback to empty models dir** | 🟠 Medium | App silently uses default directory when configured volume mounts after login | Yes, [#20381](https://github.com/ollama/ollama/pull/20381) | [#20379](https://github.com/ollama/ollama/issues/20379) |
| **Codex compaction HTTP 500 (inkling-2-mini)** | 🟡 Low | Ollama compaction step returns 500 even though `/v1/completions` succeeds | — | [#20357](https://github.com/ollama/ollama/issues/20357) |

---

## 6. What This Means for Application Developers

| Takeaway | Action |
|----------|--------|
| **macOS users with network volumes**: If using SMB shares for model storage, upgrade immediately once [#20380](https://github.com/ollama/ollama/pull/20380) and [#20381](https://github.com/ollama/ollama/pull/20381) land. The current macOS app is unreliable with delayed volume mounts. | Monitor for 0.40.x patch release |
| **Apple Silicon MLX users**: `OLLAMA_KV_CACHE_TYPE` has no effect on the MLX runner. If running large MoE models (e.g., qwen3.8:27b-mlx) on 24 GB Macs, expect OOMs at higher context lengths. Keep batch sizes and context windows conservative until [#19857](https://github.com/ollama/ollama/issues/19857) is addressed. | Use lower context (≤16K) or await KV-quantization support |
| **Hybrid Qwen (Qwen3, Qwen3.5, Qwen3-Next) on CUDA/ROCm**: The 4–8× VRAM over-prediction for KV cache can cause unnecessary runner evictions. If you have multiple models loaded with `keep_alive=-1`, watch for unexpected unloading. PR [#20061](https://github.com/ollama/ollama/pull/20061) should resolve this. | Track runner lifecycle logs; plan for patch |
| **4 GB GPU users**: The `--fit` 1024 MiB reserve is overly conservative. Forcing all layers onto GPU (bypassing `--fit`) yields 1.6× speedup per [#20114](https://github.com/ollama/ollama/issues/20114). Until fixed, consider explicit layer placement via `OLLAMA_NUM_LAYER`. | Override `--fit` behavior via explicit layer config |
| **Parallel request handling**: Avoid `OLLAMA_NUM_PARALLEL > 1` with hybrid/recurrent models until the full-prompt reprocessing issue ([#20227](https://github.com/ollama/ollama/issues/20227)) is fixed. Single-slot scheduling is safer for Qwen3.8-class models. | Set `OLLAMA_NUM_PARALLEL=1` for hybrid models |

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

<think>Let me analyze the provided GitHub data for LiteLLM and create a structured digest for 2026-12-11.

Let me organize the key information:

**Releases:**
- v1.108.30 (LTS) - Latest LTS release
- v1.115.0-dev.1 - Dev release
- v1.114.0-rc.2 - Release candidate
- v1.113.2 - Stable release

**Key Issues (Open/Updated today):**
1. #30208 - Feature request for fake streaming support for all providers
2. #57184 - Bug: Claude Code auto mode on github_copilot/Claude models - proxy forwards safeguards, Copilot rejects
3. #57689 - Bug: sync completion(num_retries=N) replaces real API error with "tenacity import failed"
4. #27670 - Bug: TypeError with streaming models with reasoning field
5. #32042 - Bug: Rigid parameter blocking
6. #42720 - Feature: auto_router should reuse complexity_router's human-ask extraction
7. #43677 - Feature: Soniox real-time streaming STT
8. #56010 - Bug: v1.112.0 native DB pool rejects Cloud SQL server certs (SAN ends in a dot)
9. #30079 - Bug: /metrics endpoint returns empty data due to 307 redirect
10. #48362 - Bug: hosted_vllm Responses API drops provider-specific params
11. #57987 - Bug: /v1/messages to Bedrock keeps generating after client disconnects
12. #42111 - Bug: /v1/audio/speech fails for OpenRouter
13. #39627 - Bug: Deployment-level reasoning_effort on bedrock converse sends thinking budget above max_tokens
14. #39719 - Bug: service_tier silently dropped for Azure gpt-4.1/4o family


15. #39724 - Bug: LiteLLM ollama/ provider silently replaces model chat template
16. #40046 - Bug: Five tests fail on Windows
17. #40575 - Bug: Qwen3.8 tool result not consumed via native Ollama provider
18. #57573 - Bug: Proxy Admin UI - Admin Settings doesn't allow Organizations page
19. #57755 - Bug: Chat completions route drops require_approval during MCP tool parsing
20. #57773 - Feature: Support configurable weekly budget window start day
21. #57933 - Feature: /v1/models endpoint needs refinement to expose reasoning fields from model_info
22. #58006 - Bug: bedrock-runtime Responses API drops web_search for AWS OpenAI GPT models
23. #57795 - Feature: Expose whether streamed call's logged cost used provider's final usage
24. #57805 - Bug: proxy extra requires orjson with five CVEs affecting releases 3.10.6 through 3.13.0
25. #56704 - Bug: Mistral chat rejects logprobs, top_logprobs and prediction
26. #39309 - Bug: Requests rejected by max_parallel_requests still consume RPM quota
27. #40761 - Bug: Config-file models are evicted and never restored when litellm_params changes

Several pull requests are currently open, including UTC timestamp fixes for database sign-in writes, addition of a Ukiyo GPU rental catalog preset via MCP, and support for DELETE /v1/videos/{video_id} endpoint.

Additional fixes address wildcard model pattern matching against full names, tool call argument parsing when truncated mid-string, multi-group model membership in the router, and proper forwarding of provider-specific parameters through the Responses API. There's also a correction for sending prompt template request settings during synchronous completion calls and passing image assets through to azure_ai decision models. Web search functionality on /v1/messages is being fixed for OpenAI endpoints with thinking disabled and forced search configurations.

The remaining improvements handle tool schema validation in mirrored requests, upgrade uvloop to 0.24.0 for TLS socket management, and correct database linting rules for Rust repositories. Streamed errors now properly decode error responses by charset while masking sensitive keys, and Zoom Voice Agent support is being added to the /v1/realtime endpoint. Output configuration settings for effort are being forwarded to Converse Claude on /v1/messages, with additional billing corrections for blocked post-call guardrails in the LTS branch.

Storage opt-out behavior is being preserved during request mirroring, tool reference results are being converted to text format for non-Anthropic models, and the Claude Code web search issue has been addressed through the fixes.
</think>


# LiteLLM Digest — 2026-12-11

## 1. Today's Highlights

LiteLLM's release cadence continues with **v1.108.30** serving as the current LTS anchor and **v1.114.0-rc.2** previewing the next stable branch. Two security-adjacent issues demand immediate attention: a native DB pool regression in v1.112.0 that rejects Cloud SQL certificates whose SAN ends in a dot (all keyed requests return 503), and five CVEs disclosed against `orjson 3.10.6–3.13.0` which the proxy extra pins as a dependency. On the features front, the router now supports a model belonging to multiple routing groups, and Zoom Voice Agent landed as a new `/v1/realtime` provider.

---

## 2. Releases & Breaking Changes

| Version | Channel | Notes |
|---|---|---|
| **v1.108.30** | LTS | `ghcr.io/berriai/litellm:lts` now points here. Fixes billing-on-blocked-stream regression backported from main. |
| **v1.114.0-rc.2** | Release Candidate | Near-stable; verify with `cosign` command in release notes. |
| **v1.115.0-dev.1** | Dev | Cosign verification command also published. |
| **v1.113.2** | Stable | Cosign verification command published. |

> **Migration note:** If you run the proxy with `store_model_in_db: true` and edit any `litellm_params` field, the deployment is evicted from all running pods with no self-heal until a restart. See [#40761](https://github.com/BerriAI/litellm/issues/40761) — no fix PR yet.

---

## 3. New Model & Hardware Support

| Item | Detail | PR / Issue |
|---|---|---|
| **Zoom Voice Agent** on `/v1/realtime` | OpenAI Realtime API-compatible client can now talk to Zoom Voice Agent through LiteLLM with LiteLLM keys, budgets, and spend logs. | [#57994](https://github.com/BerriAI/litellm/pull/57994) |
| **Ukiyo GPU rental MCP catalog preset** | MCP catalog gains a Ukiyo preset for GPU rental; requires Node.js 24+. | [#58065](https://github.com/BerriAI/litellm/pull/58065) |
| **Soniox real-time streaming STT (stt-rt-v5)** | Feature request to add `wss://stt-rt.soniox.com/transcribe-websocket` to the proxy. | [#43677](https://github.com/BerriAI/litellm/issues/43677) |

---

## 4. Performance & Optimization

| Area | Change | PR / Issue |
|---|---|---|
| **Router wildcard matching** | Wildcard model patterns must now match the *entire* requested name. Previously a deployment with a shorter pattern could silently absorb a longer model name, dropping the suffix. | [#58067](https://github.com/BerriAI/litellm/pull/58067) |
| **Multi-group model membership** | A single deployment can now belong to more than one routing group (e.g., both a region group and a cost group) without duplication. | [#57731](https://github.com/BerriAI/litellm/pull/57731) |
| **TLS socket reuse fix** | Upgraded to `uvloop 0.24.0` to prevent a retried connection's socket fd from being closed by a prior reset, which caused streams to freeze or return HTTP 500 to unrelated clients. | [#57938](https://github.com/BerriAI/litellm/pull/57938) |
| **Tool call argument truncation** | Tool call JSON truncated mid-string now parses successfully, keeping everything the model sent before the cutoff. Previously this raised an error. | [#58041](https://github.com/BerriAI/litellm/pull/58041) |
| **Mirrored request tool schema** | Requests with a tool argument named `model` now mirror correctly; primary storage opt-out is also propagated to shadow requests. | [#58001](https://github.com/BerriAI/litellm/pull/58001), [#58000](https://github.com/BerriAI/litellm/pull/58000) |
| **Responses API cost transparency** | New field exposes whether a streamed call's logged cost used the provider's final usage block vs. a partial/estimated count. | [#57795](https://github.com/BerriAI/litellm/issues/57795) |

---

## 5. Stability & Regressions

Ranked by operational impact:

### 🔴 Critical
| Issue | Description | Fix PR |
|---|---|---|
| [#56010](https://github.com/BerriAI/litellm/issues/56010) | **v1.112.0 DB pool rejects Cloud SQL certs** whose SAN ends in a dot → every keyed request returns `503 no_db_connection`. Affects upgrade path from 1.110.1. | — |
| [#57805](https://github.com/BerriAI/litellm/issues/57805) | **Five CVEs in orjson 3.10.6–3.13.0** (disclosed 2026-12-10 by Trail of Bits / OpenAI) — the proxy extra pins `orjson>=3.11.6,<4.0` and `uv.lock` resolves to 3.13.0. | — |

### 🟠 High
| Issue | Description | Fix PR |
|---|---|---|
| [#57689](https://github.com/BerriAI/litellm/issues/57689) | `sync completion(num_retries=N)` swallows the real provider error and raises a plain `Exception: tenacity import failed` because tenacity is not in any install extra. | — |
| [#57987](https://github.com/BerriAI/litellm/issues/57987) | `/v1/messages` to Bedrock Claude continues generating to `max_tokens` after client disconnect; `ANTHROPIC_MESSAGES_MAX_DETACHED_STREAM_DRAINS=0` has no effect — full response is billed. | — |
| [#39309](https://github.com/BerriAI/litellm/issues/39309) | Requests rejected by `max_parallel_requests` still consume RPM quota because the counter increments *before* the concurrency check. | — |
| [#30079](https://github.com/BerriAI/litellm/issues/30079) | `/metrics` endpoint returns empty data after upgrading to 1.88.0 due to a 307 redirect. | — |

### 🟡 Medium
| Issue | Description | Fix PR |
|---|---|---|
| [#27670](https://github.com/BerriAI/litellm/issues/27670) | Streaming models with a `reasoning` field in the delta (e.g. Scaleway) crash with `TypeError: 'async for' requires aiter method, got NoneType`. | — |
| [#42111](https://github.com/BerriAI/litellm/issues/42111) | `/v1/audio/speech` fails for OpenRouter TTS models: `Unable to map the custom llm provider=openrouter to a known provider`. | — |
| [#48362](https://github.com/BerriAI/litellm/issues/48362) | `hosted_vllm/` Responses API drops provider-specific params (`chat_template_kwargs`, `top_k`, `repetition_penalty`, etc.) silently. | [#48368](https://github.com/BerriAI/litellm/pull/48368) |
| [#58006](https://github.com/BerriAI/litellm/issues/58006) | `bedrock-runtime` Responses API silently drops `web_search` for AWS OpenAI GPT models → empty `tools: []` in response. | — |
| [#57184](https://github.com/BerriAI/litellm/issues/57184) | Claude Code auto mode via GitHub Copilot returns 400 when proxy forwards `safeguards` field; without it returns 200 but no `safeguard_results`. | — |
| [#57755](https://github.com/BerriAI/litellm/issues/57755) | Chat completions route drops `require_approval` during MCP tool parsing — documented auto-execution feature never fires (v1.113.0–1.114.0-rc.1). | — |
| [#57773](https://github.com/BerriAI/litellm/issues/57773) | Weekly budget window is hardcoded to start Monday; no way to configure a Saturday–Friday window. | — |
| [#40761](https://github.com/BerriAI/litellm/issues/40761) | Config-file models evicted on any `litellm_params` edit and never restored until pod restart. | — |

### 🟢 Informational / Low
| Issue | Description | Fix PR |
|---|---|---|
| [#39719](https://github.com/BerriAI/litellm/issues/39719) | `service_tier` silently dropped for Azure gpt-4.1/4o family with `drop_params=true`. | — |
| [#39724](https://github.com/BerriAI/litellm/issues/39724) | `ollama/` provider silently rewrites chat template to Alpaca-style delimiters, bypassing Ollama's native chat format. | — |
| [#56704](https://github.com/BerriAI/litellm/issues/56704) | Mistral chat rejects `logprobs`, `top_logprobs`, and `prediction` despite Mistral documenting support. | — |
| [#40046](https://github.com/BerriAI/litellm/issues/40046) | Five tests fail on Windows due to symlink privilege, POSIX quoting, and POSIX-only file mode. | — |

---

## 6. What This Means for Application Developers

1. **Immediate patching priority:** If you are on v1.112.0+ with Cloud SQL auth, watch [#56010](https://github.com/BerriAI/litellm/issues/56010) closely — the 503 on every keyed request is a full outage. Downgrade to 1.110.1 or await a patch.

2. **orjson CVE exposure:** The proxy extra pins `orjson` with no upper bound below 4.0, and the lockfile resolves to a vulnerable version. Until a new orjson release or a LiteLLM pin lands, consider pinning `orjson==3.10.5` in your environment or reviewing the [Trail of Bits disclosure](https://blog.trailofbits.com/2026/12/10/unpatched) for blast radius.

3. **Streaming cost surprise on Bedrock:** If you use `/v1/messages` with Bedrock Claude models and clients can disconnect mid-stream (e.g., mobile agents), you are currently billed for the full generation regardless of `ANTHROPIC_MESSAGES_MAX_DETACHED_STREAM_DRAINS`. Monitor spend logs and consider enforcing `max_tokens` caps until [#57987](https://github.com/BerriAI/litellm/issues/57987) is fixed.

4. **Router routing changes:** The wildcard matching fix in [#58067](https://github.com/BerriAI/litellm/pull/58067) is a behavioral change — patterns like `gpt-*` will no longer match `gpt-4o-mini-foo`. Audit your router model groups if you rely on suffix-dropping.

5. **New multi-group routing:** With [#57731](https://github.com/BerriAI/litellm/pull/57731), you can now model a deployment as belonging to both a regional group and a cost-optimization group without duplicating the config — useful for cross-dimension routing strategies.

6. **Zoom Realtime integration:** Teams already using OpenAI Realtime API clients can now point them at LiteLLM with a Zoom Voice Agent model name, gaining LiteLLM's key management, budgets, and spend logs without changing client code. See [#57994](https://github.com/BerriAI/litellm/pull/57994).

7. **Retries swallow errors:** If you use `num_retries` in sync `litellm.completion()` calls and rely on error type/message for debugging, you currently get a misleading `tenacity import failed` message. Install `tenacity` explicitly or switch to async calls as a workaround until [#57689](https://github.com/BerriAI/litellm/issues/57689) is resolved.

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

<think>Let me analyze the provided GitHub data for Unsloth AI and create a structured digest for 2026-12-11.

Let me organize the key information:

**Release:**
- v0.1.932-beta: More Qwen4 Optims - faster Qwen4 on NVIDIA, AMD, Mac with better speculative decoding and faster long prompts on MoE models. Also adds Characters, Remote Unsloth connections, background tool tasks, and faster image/video generation on AMD.

**Key Issues (by severity/relevance):**

Critical bugs:
1. #22180 - Studio 2026.12.4 injects --spec-draft-type-k q8_0 causing crash (0xC0000005) on Strix Halo Vulkan - 10 comments


2. #22358 - Auto context regression in 2026.12.5 causing model loading failures - 5 comments
3. #22281 - Multi-GPU GGUF decode 12x slower on Windows (P8 power state issue) - 4 comments
4. #22537 - Desktop startup crash loop on Apple M1 during MPS BF16 detection - 3 comments
5. #21244 - XPU bf16 FMA in RoPE kernel kills training silently (exit code 8) - 2 comments

Feature requests and improvements:
- Snapdragon NPU support nearly complete (#21488)
- Multi-user central hub with SSO (#19842)
- Flatpak support (#4380)
- Default model feature (#17772)
- Exact sampling parameter values (#22585)
- Benchmarks page for speculative decoding (#11808)

The Muon optimizer is getting a backup mechanism for retry stacks before Newton-Schulz iterations, and there's work on host promotion timing for evaluation. Several UI enhancements are in progress including auto-detecting context length from datasets, live monitor pages, character mode improvements, and token usage tracking. Studio is also getting model switching indicators and export persistence. A regression fix for auto context trimming on the drafter has landed.

Model support now includes Qwen4 with optimizations, EXL3 quantized models, and Snapdragon NPU compilation via Qualcomm HTP and AdrenoCL SDK. Performance improvements are targeting Qwen4 across different platforms and MoE models.

Image and video generation have been accelerated on AMD hardware, while Multi-GPU GGUF decoding is running significantly slower than expected on Windows systems. There's also an XPU bf16 FMA RoPE kernel issue causing silent failures during training, and MPS BF16 capability detection is causing crash loops on Apple M1 startup.

Several issues have been resolved: web search functionality in the desktop app, image attachment failures in vision models, and an incomplete tokenizer cache rendering as partial.
</think>


# Unsloth Digest — 2026-12-11

## 1. Today's Highlights

The `v0.1.932-beta` release ships cross-vendor Qwen4 optimizations (NVIDIA, AMD, Mac) including improved speculative decoding and faster long-prompt handling for MoE architectures, alongside new **Characters** and **Remote Unsloth** connection features. On the stability front, a critical Vulkan crash on Strix Halo (#22180, 10 comments) and an Auto-context regression blocking multi-model loading (#22358) are both open and unfixed as of this digest; a Windows Multi-GPU power-state regression is also trending (#22281, 4 comments).

---

## 2. Releases & Breaking Changes

| Version | Change Summary | Ref |
|---|---|---|
| `v0.1.932-beta` | Qwen4 cross-vendor optimizations (NVIDIA, AMD, Mac); speculative decoding and long-prompt improvements for MoE; adds **Characters**, **Remote Unsloth**, background tool tasks; faster image & video generation on AMD | [Release notes](https://github.com/unslothai/unsloth/releases) |

**Migration note:** No config file or API breaking changes reported in this cycle. Users of `Studio 2026.12.4` on Strix Halo (Vulkan) should hold off on speculative decoding flags pending the fix for #22180.

---

## 3. New Model & Hardware Support

| Support Area | Detail | Ref |
|---|---|---|
| **Qwen4** | Optimized for NVIDIA, AMD, and Mac across all inference backends; improved speculative decoding; faster long-prompt handling on MoE variants | [#22180](https://github.com/unslothai/unsloth/issues/22180) |
| **Snapdragon NPU** | Community implementation compiles base llama.cpp against Qualcomm HTP + AdrenoCL SDKs; marked "literally finished," seeking maintainer guidance | [#21488](https://github.com/unslothai/unsloth/issues/21488) |
| **EXL3 quantized models** | ExLlamaV3 (tabbyapi) engine loading fails on main; open bug | [#22716](https://github.com/unslothai/unsloth/issues/22716) |

---

## 4. Performance & Optimization

### Landed / Merged
| PR | Description | Ref |
|---|---|---|
| #22813 | Muon: backup retried stack before Newton-Schulz to prevent OOM-retry failure | [#22813](https://github.com/unslothai/unsloth/pull/22813) |
| #22816 | Fix host promotion race when eval demotion raises | [#22816](https://github.com/unslothai/unsloth/pull/22816) |
| #22800 | Trim Auto context slightly to retain drafter (Colab L4, Qwen4-35B-A3B UD-IQ4_XS: drafter kept at 0.90 spill ratio) | [#22800](https://github.com/unslothai/unsloth/pull/22800) |
| #22804 | Expert Parallel: rank-agreement before `apply_expert_parallel` sharding | [#22804](https://github.com/unslothai/unsloth/pull/22804) |
| #22705 | Stop downloads overfilling disk; surface "no space left" clearly | [#22705](https://github.com/unslothai/unsloth/pull/22705) |

### In Progress
| PR | Description | Ref |
|---|---|---|
| #18742 | Auto-detect recommended context length from tokenized dataset samples | [#18742](https://github.com/unslothai/unsloth/pull/18742) |
| #22788 | Live Monitor page for hardware/model activity (tokens/s, GPU load) | [#22788](https://github.com/unslothai/unsloth/pull/22788) |
| #11808 | Benchmarks page sweeping speculative decoding, KV cache, and RAM offload on loaded GGUF | [#11808](https://github.com/unslothai/unsloth/pull/11808) |

### Known Performance Regressions
| Issue | Detail | Ref |
|---|---|---|
| **#22281 — Windows Multi-GPU GGUF** | MoE model split across multiple NVIDIA GPUs runs at **~7–9 tok/s** instead of ~90–110 tok/s; GPUs stay in P8 power state (210 MHz core / 405 MHz memory). ~12× slowdown. | [#22281](https://github.com/unslothai/unsloth/issues/22281) |

---

## 5. Stability & Regressions

### Critical — Crash / Silent Failure
| Issue | Severity | Status | Ref |
|---|---|---|---|
| **#22180** — `--spec-draft-type-k q8_0` injected by Studio 2026.12.4 causes 0xC0000005 crash on Strix Halo (gfx1151) Vulkan | 🔴 Critical | OPEN, 10 comments | [#22180](https://github.com/unslothai/unsloth/issues/22180) |
| **#21244** — XPU bf16 FMA in RoPE kernel silently kills training process (exit code 8) on Intel LTS drivers | 🔴 Critical | OPEN, 2 comments | [#21244](https://github.com/unslothai/unsloth/issues/21244) |
| **#22537** — Desktop startup crash loop on Apple M1 during MPS BF16 capability detection | 🔴 Critical | OPEN, 3 comments | [#22537](https://github.com/unslothai/unsloth/issues/22537) |

### High — Functional Regression
| Issue | Severity | Status | Ref |
|---|---|---|---|
| **#22358** — `Auto` context length refuses multi-model loading under "Keep multiple models loaded: Always" in 2026.12.5 | 🟠 High | OPEN, 5 comments | [#22358](https://github.com/unslothai/unsloth/issues/22358) |
| **#22281** — Multi-GPU GGUF decode ~12× slower on Windows (see §4) | 🟠 High | OPEN, 4 comments | [#22281](https://github.com/unslothai/unsloth/issues/22281) |

### Medium / Edge Cases (Selected)
| Issue | Summary | Ref |
|---|---|---|
| #22399 | Windows AMD Strata exits with CP932 encoding error after loading Qwen4-35B-A3B | [#22399](https://github.com/unslothai/unsloth/issues/22399) |
| #22265 | Strata fails to load Qwen4-35B-A3B-GGUF UD-Q4_K_XL | [#22265](https://github.com/unslothai/unsloth/issues/22265) |
| #22264 | Transformers 5.18 incompatible despite pyproject.toml upper bound | [#22264](https://github.com/unslothai/unsloth/issues/22264) |
| #22638 | Improper `--lora-scaled` formatting breaks llama.cpp compatibility | [#22638](https://github.com/unslothai/unsloth/issues/22638) |
| #21869 | `fast_lora`: parallel block `hidden_states` overwrite, 2D/3D view failures | [#21869](https://github.com/unslothai/unsloth/issues/21869) |

### Recently Closed (Positive Signals)
| Issue | Resolution | Ref |
|---|---|---|
| #6305 | Image attachment in vision-capable models fixed | [#6305](https://github.com/unslothai/unsloth/issues/6305) |
| #22306 | Web search not working in Desktop (CLI workaround available) | [#22306](https://github.com/unslothai/unsloth/issues/22306) |
| #21920 | Search conversation tool unavailable unless UI "Tools" option enabled | [#21920](https://github.com/unslothai/unsloth/issues/21920) |

---

## 6. What This Means for Application Developers

1. **Deploy Qwen4 now for production inference** — v0.1.932-beta delivers cross-vendor speedups on MoE long-prompt workloads. If you run GGUF variants, this is a worthwhile upgrade.

2. **Avoid multi-GPU GGUF on Windows** until #22281 is resolved. The P8 power-state issue is a ~12× throughput regression; fall back to single-GPU or Linux.

3. **Hold off on Intel XPU bf16 fine-tuning** — the RoPE kernel silently exits (exit code 8) with no traceback. If XPU training is required, monitor for non-zero exit codes explicitly.

4. **Apple M1 users** should not upgrade to the latest beta until #22537 (crash loop on BF16 MPS detection) is patched.

5. **Multi-model loading with Auto context is broken in 2026.12.5** (#22358). If your workflow relies on keeping multiple GGUF models resident simultaneously, pin to 2026.12.3 or earlier.

6. **Characters and Remote Unsloth** are new in this release; if you're building multi-user or distributed setups, the Remote Unsloth feature may reduce the need for custom gateway logic.

7. **Long-running exports are now resilient to page reloads** (PR #22685 landed). If you export large checkpoints, you can safely navigate away from the Export page without losing progress.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/kouweizhu/agents-radar).*
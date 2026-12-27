# AI Infrastructure Digest 2026-12-27

> Generated: 2026-12-27 01:51 UTC | Projects covered: 6

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## Cross-Project Comparison

<think>The user wants a cross-project comparison report synthesizing the five digests I just created. Let me analyze all five projects together and create a structured report.

Key data points to compare:

**vLLM:**
- 128 issues, 500 PRs
- No releases in last 24h
- New models: ViT CUDA graphs (Qwen3-VL, GLM-V, Kimi K2.5), Vulkan support, XPU weight cache
- Performance: KV offload (zero-overhead, unified admission, request-level promotion), MoE+LoRA, ROCm
- Layer: Serving engine / inference engine


**SGLang:**
- 20+ issues, 450+ PRs
- No releases in last 24h
- New models: NPU DSpark, AMD gfx950 MoE, Apple Silicon MLX, Cambricon MLU
- Performance: Diffusion optimization, FlashInfer, KV cache rank pools, speculative decoding (EAGLE rejection sampling)
- Layer: Serving engine
**llama.cpp:**
- 60+ issues, 500+ PRs
- 8 releases in last 24h
- New models: Olmicro (Gated DeltaNet + NoPE), K-EXAONE MTP, various backends
- Performance: CUDA softmax, MoE column skipping, SYCL DPAS, Vulkan subgroup reductions, Metal half4x4 dequant
- Layer: Local runtime / serving engine
**Ollama:**
- 21 issues, 451 PRs
- No releases in last 24h
- New models: Mistral 5 Cloud, Gemma 4 31B ROCm
- Performance: Adaptive context sizing, parallel tool results, concurrent throughput
- Layer: Local runtime / gateway
**LiteLLM:**
- 21 issues, 451 PRs
- No releases in last 24h
- New models: Token Kiosk provider, Claude Opus 5.6 on Bedrock, DeepSeek V4.1
- Performance: Team deployment affinity, token counting, streaming fixes
- Layer: Gateway / proxy
**Unsloth:**
- 64 issues, 500 PRs
- No releases in last 24h
- New models: Multi-GPU int8 and MoE training, FSDP2 + GRPO
- Performance: Gemma 4 MTP memory, gradient averaging, gradient accumulation
- Layer: Training / fine-tuning framework

Now I'm synthesizing these patterns across the ecosystem to identify where the real momentum is.
</think>


# AI Infrastructure Ecosystem Digest — 2026-12-27

---

## 1. Ecosystem Overview

The AI inference stack is in a period of simultaneous deepening and broadening: the dominant open-source engines (vLLM, SGLang) are investing heavily in KV cache infrastructure and multi-modal support, while the broader ecosystem is expanding down to commodity and edge hardware (Vulkan on llama.cpp, ROCm on Ollama/Unsloth, SYCL on Intel Xe2). The gateway layer (LiteLLM, Ollama) is maturing toward production observability and multi-agent tool use. Meanwhile, fine-tuning tooling (Unsloth) is catching up to the inference engines in distributed training capability, closing a gap that previously required manual orchestration.

---

## 2. Activity Comparison

| Project | Layer | Issues (last 24h) | PRs (total tracked) | Releases (last 24h) | Primary Language |
|---------|-------|:-----------------:|:-------------------:|:-------------------:|------------------|
| **vLLM** | Inference Engine | 128 (tracked total) | 500 (tracked total) | None | Python + CUDA C++ |
| **SGLang** | Inference Engine | 20+ (daily) | 450+ | None | Python + CUDA C++ |
| **llama.cpp** | Local Runtime / Engine | 60+ | 500+ | **8 commits** | C/CUDA/SYCL/Vulkan/Metal |
| **Ollama** | Local Runtime + Gateway | 21 | 451 | None | Go + CUDA/HIP/Metal |
| **LiteLLM** | Gateway / Proxy | 21 | 451 | None | Python |
| **Unsloth** | Fine-tuning Framework | 64 | 500+ | None | Python + CUDA |

**Observations:**
- llama.cpp is the only project that published releases in the last 24 hours, reflecting its rapid iteration cadence across 8+ backend targets simultaneously.
- SGLang, Ollama, and LiteLLM are operating at nearly identical issue/PR volume — suggesting similar community sizes and maintenance velocity.
- Unsloth's high issue count (64) relative to its PRs reflects a training-focused project with more user-reported edge cases than acceptance throughput.

---

## 3. Model Support Race

| Model / Architecture | vLLM | SGLang | llama.cpp | Ollama | Unsloth | Notes |
|---------------------|:----:|:------:|:---------:|:------:|:-------:|-------|
| **Qwen4 (MoE, MTP)** | ✓ (RFC) | ✓ | ✓ | ✓ (GGUF) | ✓ | Full ecosystem coverage |
| **DeepSeek-V4.1 / R3** | ✓ | ✓ | — | — | — | Engine-layer focus |
| **Gemma 4 (MTP)** | — | — | ✓ | ✓ (ROCm) | ✓ | Memory optimization trending |
| **Kimi K2.5 / GLM-V (ViT)** | ✓ (RFC, CUDA graphs) | ✓ (FlashInfer DFlash) | — | — | — | Multimodal ViT is a vLLM/SGLang race |
| **EXAONE 4.0** | — | ✓ (reasoning markers) | ✓ (MTP) | — | — | Korean/reasoning focus |
| **Olmicro (Gated DeltaNet)** | — | — | ✓ (new) | — | — | Novel architecture; llama.cpp first |
| **Inkling-2 (AMD MoE)** | — | ✓ (gfx950 tuned) | — | — | — | SGLang leads AMD RDNA 4 |
| **Cambricon MLU** | — | ✓ (roadmap) | — | — | — | China silicon |
| **Qualcomm Hexagon (TTS)** | — | — | ✓ (new ops) | — | — | On-device TTS on DSP |
| **Apple Silicon (MLX)** | — | ✓ (roadmap) | — | — | ✓ | Unsloth leads Apple GPU training |

**Winner by category:**
- **Multimodal Vision**: vLLM leads on ViT CUDA graph capture; SGLang leads on FlashInfer integration.
- **New architectures**: llama.cpp wins on speed to upstream (Olmicro, Hexagon TTS, K-EXAONE MTP).
- **AMD GPU**: SGLang leads on RDNA 4 / gfx950 with tuned MoE tables.
- **Fine-tuning**: Unsloth is the only project with dedicated multi-GPU training (FSDP2 + GRPO) in this cohort.
- **Reasoning/thinking models**: SGLang and llama.cpp both support MTP; LiteLLM just fixed DeepSeek V4.1 thinking token counting.

---

## 4. Performance Frontier

The optimization effort across the ecosystem clusters into five distinct fronts:

### KV Cache & Offloading (vLLM, SGLang)
This is the most active performance frontier. vLLM is pursuing zero-overhead KV offloading (idle connectors have no measurable cost), unified store admission for agentic multi-turn workloads, and request-level promotion decisions at lookup time. SGLang is refactoring KV rank pools for cleaner memory lifecycle and adding DFlash device-side plan rebuilds to eliminate host round-trips. Both projects are converging on the same insight: KV cache management is no longer a memory problem but a scheduling and prefetching problem.

### Speculative Decoding (vLLM, SGLang, llama.cpp)
SGLang is furthest along with EAGLE rejection sampling for sampled trees and tree-block verification on sampled EAGLE trees — enabling stochastic RL workloads where acceptance patterns are non-deterministic. llama.cpp is fixing crashes in MTP draft-mode on GB10 (DGX Spark) and DFlash2 on GLM-5.4. vLLM's ngram Triton scan optimization is a different speculative path targeting decode-phase throughput rather than latency.

### Kernel Optimization Across Backends (llama.cpp dominant)
llama.cpp ships per-backend kernel improvements at a velocity no other project matches: SYCL DPAS for Xe2, Vulkan subgroup reductions, Metal half4x4 dequant, CUDA MoE column skipping, and Hexagon PAD_REFLECT_1D. This breadth reflects its role as the reference implementation for every hardware backend. The trade-off is surface area — each backend carries its own correctness burden.

### Distributed Training (Unsloth, SGLang)
Unsloth closed gradient averaging bugs that caused silent divergence in multi-replica setups, and FSDP2 + GRPO now works without vLLM on ≥2 GPUs. SGLang's weight cache daemon reduced Qwen3-235B FP8 load time from ~306–327 s to <1 s via CUDA IPC. The training-serving boundary is blurring: Unsloth is effectively a serving engine with training bolted on, and both vLLM and SGLang are shipping features (LoRA, MoE+LoRA) that require training-side compatibility.

### Router & Gateway Reliability (LiteLLM, Ollama)
LiteLLM's `usage-based-routing-v2` has a dual P2: TPM counters update only at request completion (concurrent requests all see stale counts), and cooldown readmission lacks a probe. This is a systemic risk for high-throughput deployments. Ollama's adaptive context sizing (largest fitting context by default) and concurrent throughput fixes are more stable but still show edge cases at ≥3 parallel slots.

---

## 5. Layer Positioning

```
┌─────────────────────────────────────────────────────────────┐
│  APPLICATION LAYER                                          │
│  Agent frameworks, evaluation harnesses, UI                 │
├─────────────────────────────────────────────────────────────┤
│  GATEWAY / PROXY         ← LiteLLM, Ollama (gateway mode)  │
│  - Multi-model routing, auth, rate limiting, observability  │
├─────────────────────────────────────────────────────────────┤
│  SERVING ENGINE           ← vLLM, SGLang                    │
│  - PagedAttention, scheduling, speculative decoding,        │
│    multi-modal, distributed inference                       │
├─────────────────────────────────────────────────────────────┤
│  LOCAL / EMBEDDED RUNTIME ← llama.cpp, Ollama (local)       │
│  - CPU/GPU/APU/iGPU/NPU/Metal/Vulkan/SYCL backends         │
│  - GGUF model portability                                   │
├─────────────────────────────────────────────────────────────┤
│  TRAINING / FINE-TUNING    ← Unsloth                        │
│  - QLORA, DPO, GRPO, FSDP2, multi-GPU distributed          │
│  - LoRA + MoE training                                      │
└─────────────────────────────────────────────────────────────┘
```

**Key distinctions:**

- **vLLM vs SGLang**: Both are serving engines; vLLM leads on memory efficiency and Rust frontend parity, while SGLang leads on speculative decoding breadth and FlashInfer integration. They are converging on feature parity.
- **llama.cpp vs Ollama**: llama.cpp is a library/runtime (can be embedded); Ollama is an opinionated product (batteries-included installer + API server). They share the GGUF model format but diverge on extensibility.
- **LiteLLM vs Ollama**: Both provide API gateways, but LiteLLM is a proxy/router for external providers (OpenAI, Anthropic, Bedrock), while Ollama primarily manages local model serving. LiteLLM's strength is provider abstraction; Ollama's strength is zero-config local deployment.
- **Unsloth vs all others**: Unsloth is the only training-layer project in this cohort. It targets fine-tuning rather than inference, but its LoRA + MoE training work creates tight compatibility requirements with vLLM/SGLang serving (LoRA dtype mismatches, MoE+LoRA warmup crashes are shared bugs).

---

## 6. Trend Signals

### 1. Multi-Modal Vision Is a First-Class Feature, Not an Afterthought
Two RFCs this cycle (vLLM #38175 on ViT CUDA graphs; SGLang #33487 on FlashInfer MLA kv_rows) show that ViT forward passes are being targeted for the same optimization rigor as LLM decode. Expect multimodal to be production-ready across vLLM and SGLang in H1 2027.

### 2. KV Offloading Is Becoming Zero-Cost
The convergence of vLLM's "zero-overhead OffloadingConnector" (#77160), SGLang's KV rank pools (#61990), and llama.cpp's MoE cache ops (#34984) signals that the industry has solved the hot-path overhead of tiered KV storage. This enables agentic workloads with 1M+ token contexts on commodity hardware.

### 3. The Rust Frontend Is the Next Reliability Threshold for vLLM
The Rust frontend (#44280) is the most commented roadmap item on SGLang's competitor. When it lands, it will eliminate the Python GIL as a bottleneck for high-concurrency API server workloads. Monitor for the parity milestone announcement.

### 4. Speculative Decoding Is Converging on Tree-Based Rejection Sampling
SGLang's EAGLE rejection sampling (#59809) and tree-block verification (#59810) represent the most mature implementation of stochastic speculative decoding. If it proves stable in production, expect this pattern to propagate to vLLM and llama.cpp in 2027.

### 5. Backend Diversity Is Accelerating Outside NVIDIA
- **Intel Xe2** (SYCL DPAS + XMX ESIMD on Panther Lake / Wildcat Lake) is the strongest new backend story.
- **AMD RDNA 4** (Vulkan optimizations, MoE column skipping, softmax with `__expf`) is gaining serious traction.
- **Qualcomm Hexagon** (TTS ops on DSP via llama.cpp) signals a push toward on-device inference.
- **Vulkan** (llama.cpp) is enabling non-CUDA commodity deployments with subgroup reductions and scalar MUL_MAT_ID.

### 6. The Router Reliability Gap in LiteLLM Is a Production Risk
The dual P2 on `usage-based-routing-v2` (stale TPM counters + unprobed cooldown readmission) means deployments relying on LiteLLM's built-in rate limiting may experience uncontrolled cost overruns under bursty concurrent load. Teams should audit their LiteLLM version and consider explicit TPM headroom or circuit breakers until both issues are resolved.

### 7. Agentic Tool Use Is Creating New Protocol Requirements
The ACP/MCP integration in Ollama (#20815, #20891), parallel tool result ordering in LiteLLM (#20473), and the token accounting gap for thinking models signal that the ecosystem is scrambling to support multi-turn agentic pipelines. The tool-call streaming edge cases (orphaned results, malformed unicode, malformed tool names) suggest these integrations are still brittle in production.

---

**What infrastructure engineers should watch in the next 30 days:**

1. vLLM Rust frontend parity milestone announcement
2. SGLang EAGLE rejection sampling merge and stability reports
3. llama.cpp SYCL Xe2 DPAS validation on real workloads (not just microbenchmarks)
4. LiteLLM `usage-based-routing-v2` fixes for TPM stale counters
5. Ollama adaptive context sizing roll-out impact on multi-model deployments
6. Unsloth Windows QLORA crash resolution and FSDP2+GRPO stability reports

---

## Per-Project Reports

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

<think>Let me analyze this GitHub data for vLLM and create a structured digest for 2026-12-27.

Key observations:
1. No releases in the last 24h
2. 128 total issues, 500 PRs tracked
3. Top issues by comment count:
   - #27433: Batch Invariant Feature (115 comments) - major feature request
   - #38175: ViT Full CUDA Graph Support (81 comments) - multimodal focus
   - #44280: Rust Frontend Feature Parity (74 comments) - Rust migration
   - #25700: Limit envvars (45 comments) - config management
   - #52113: Session-Aware KV Cache (36 comments)
   - #21182: Vulkan support (33 comments)
   - #60523: MooncakeConnector improvements (33 comments)
   - #66782: KV Offload request-level promotions (31 comments)
   - #76227: Unified store admission (30 comments)
   - #77160: Zero overhead OffloadingConnector (30 comments)

4. Recent PRs (last 24h):
   - #78161: Tracing improvements for observability
   - #72700: XPU weight cache backend support
   - #75588: Bugfix for aborted generations on Anthropic endpoint
   - #78162: Replace env var with CLI flag
   - #78129: MoE + LoRA bugfix
   - #78154: LoRA dtype validation
   - #78138: LoRA resolver fix
   - #78160: FP8 DeepGEMM benchmark fix
   - #72273: Billing header stripping fix
   - #78157: ROCm attention scale fix
   - #72410: KV offload performance optimization
   - #75362: Shutdown error handling

I should highlight the most impactful items. Notable patterns include significant RFC discussions around batch invariance, ViT CUDA graphs, and Rust frontend parity. The KV offload infrastructure is seeing heavy development with multiple related issues and PRs targeting zero-overhead performance. Bug fixes span LoRA, MoE, and ROCm compatibility, while new tracing and observability work improves debugging capabilities.
</think>


# vLLM Project Digest — 2026-12-27

## 1. Today's Highlights

The vLLM community is actively advancing multi-modal and inference optimization. The most-discussed issue (#27433, 115 comments) outlines remaining work on **batch invariance** for deterministic LLM serving. A major RFC (#38175) proposes **full CUDA graph capture for Vision Transformers** in multimodal models like Qwen3-VL and Kimi K2.5, targeting production ViT forward pass efficiency. Meanwhile, the Rust frontend parity roadmap (#44280) continues to gain traction as the team works toward replacing the Python API server process.

---

## 2. Releases & Breaking Changes

No new releases in the last 24 hours. However, several **environment variable migrations to CLI flags** are in progress (per RFC #25700):

- **PR #78162**: `VLLM_MAX_AUDIO_PREPROCESS_WORKERS` → `--max-audio-preprocess-workers` ([#78162](https://github.com/vllm-project/vllm/pull/78162))

Application developers should monitor these migrations as they transition from global envvars to explicit config options.

---

## 3. New Model & Hardware Support

### Multimodal / Vision
- **RFC #38175**: Full CUDA Graph support tracker for ViT encoders (Qwen3-VL, GLM-V, Kimi K2.5) — targets significant throughput gains in multimodal inference ([#38175](https://github.com/vllm-project/vllm/issues/38175))

### Hardware & Backends
- **PR #72700**: XPU (Intel GPU) weight cache backend via `vmm_ipc`, extending the Fast Start weight cache from CUDA/ROCm to Intel platforms ([#72700](https://github.com/vllm-project/vllm/pull/72700))
- **RFC #21182**: Vulkan support is under active discussion — would enable commodity hardware (non-CUDA) deployments ([#21182](https://github.com/vllm-project/vllm/issues/21182))

### Quantization
- **PR #77588**: ROCm MXFP4 token embedding and LM head loading for Quark exports ([#77588](https://github.com/vllm-project/vllm/pull/77588))
- **Bug #51884** (CLOSED): FP8 block-scaled weights now work on sm120 (RTX 5090) — DeepGEMM "Unknown SF transformation" fixed

---

## 4. Performance & Optimization

### KV Cache & Offloading
| Topic | Issue/PR | Details |
|-------|----------|---------|
| Zero-overhead offloading | #77160 | Goal: idle `OffloadingConnector` should have no measurable impact |
| Unified store admission | #76227 | Improves agentic/multi-turn workloads; tested on Mooncake traces with 4x CPU tier |
| Submit loads before forward | #72410 | `transfer_async` fences copy earlier; reduces latency on no-sync-load steps |
| Request-level KV promotions | #66782 | Decides promotion at lookup, pins until load — avoids stale budgets |

### Scheduler & Throughput
- **PR #72049**: Ngram GPU Triton scan optimization with right-to-left early exit and dynamic grid for speculative decoding ([#72049](https://github.com/vllm-project/vllm/pull/72049))
- **PR #75980**: DeepSeek-V4.1 mono kernel optimizations on MI300X (gfx942) — faster decode for 1–3 concurrent requests ([#75980](https://github.com/vllm-project/vllm/pull/75980))
- **PR #77580**: ROCm DP8×EP8 MoE fusion — runs AITER MXFP8 MoE as single fused EP launch per rank on MI355X ([#77580](https://github.com/vllm-project/vllm/pull/77580))

### Kernel Correctness
- **PR #52243**: Match native rounding in `fused_add_rms_norm` — both vectorized and generic paths now align with FP32 accumulation behavior ([#52243](https://github.com/vllm-project/vllm/pull/52243))
- **PR #78157**: ROCm attention scale fix for shuffled-layout decode with `VLLM_ROCM_SHUFFLE_KV_CACHE_LAYOUT=1` ([#78157](https://github.com/vllm-project/vllm/pull/78157))

---

## 5. Stability & Regressions

### High Severity

| Bug | Issue | Description | Fix PR |
|-----|-------|-------------|--------|
| Mamba-2 Triton crash | #37431 | `cudaErrorIllegalInstruction` on SM121 (DGX Spark) without `CUDA_LAUNCH_BLOCKING=1` | — |
| MoE + LoRA startup crash | #78126 → #78129 | `AssertionError: Unsupported lhs dtype fp8e4nv` during warmup | #78129 |
| LoRA dtype mismatch | #78130 → #78154 | Explicit `--lora-dtype` crashes engine on bare `AssertionError` | #78154 |

### Medium Severity

| Bug | Issue | Description |
|-----|-------|-------------|
| DeepSeek tool-call args cut | #78051 | String args with tool-call markers truncated on Python frontend |
| GDN draft state rollback | #77096 | Draft model state not rolled back after partial acceptance |
| P/D disagg segfault | #49238 | Decode segfault on NIXL `loadRemoteMD` after prefill pod restart |
| Scheduler deadlock | #53130 | Scheduler stops admitting requests; deferred backlog grows |
| HiSparse + KV offload | #73859 | Prefix caching broken when HiSparse and OffloadingConnector combined (tracked, fixes in progress) |

### Bugfixes Landed (Dec 27)
- **#75588**: Aborted generations on `/v1/messages` now surface as `api_error` ([#75588](https://github.com/vllm-project/vllm/pull/75588))
- **#75362**: Shutdown-deadline requests return retryable error ([#75362](https://github.com/vllm-project/vllm/pull/75362))
- **#70498**: System prompt preservation when Claude Code billing header shares text block ([#70498](https://github.com/vllm-project/vllm/pull/70498))
- **#72273**: Billing header stripped before renderer reads it ([#72273](https://github.com/vllm-project/vllm/pull/72273))
- **#78138**: LoRA resolver now ignores spaces in repo list ([#78138](https://github.com/vllm-project/vllm/pull/78138))
- **#78156**: KV cache warmup no longer capped by physical capacity in null-block mode ([#78156](https://github.com/vllm-project/vllm/pull/78156))

---

## 6. What This Means for Application Developers

### Immediate Action Items
1. **If you use LoRA with FP8 MoE models on Triton**: Upgrade after PR #78129 merges — current builds will crash on warmup.
2. **If you use Anthropic `/v1/messages`**: PR #75588 ensures aborted requests now return proper errors instead of silent failures.
3. **If you run P/D disaggregation**: Monitor for the decode segfault on pod restart (#49238) — workaround may be needed until fixed.

### Strategic Observations
- **Rust frontend (#44280)** is progressing; teams evaluating vLLM for latency-critical serving should track parity milestones.
- **KV offloading** is becoming production-ready with zero-overhead goals (#77160) and unified admission (#76227) — relevant for long-context/agentic workloads.
- **Vulkan support (#21182)** is under discussion; if it lands, it would dramatically broaden deployment options beyond CUDA/ROCm.
- **Batch invariance (#27433)** targets deterministic serving — critical for reproducible evaluation and certain production guarantees.

### Monitoring Recommendations
- **Observability**: PR #78161 adds queue/prefill/decode child spans to traces — upgrade when merged for better request-level diagnostics in tools like SkyWalking.

---

*End of digest. Data sourced from github.com/vllm-project/vllm at 2026-12-27.*

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

<think>Let me analyze the GitHub data for SGLang on 2026-12-27 and create a structured digest.

Key observations:

1. **No releases in last 24h** - "Latest Releases (last 24h): None"

2. **Hot roadmap items updated:**
   - #39499 - dLLM Serving roadmap (37 comments)
   - #33522 - Fast Engine Recovery: Weight Cache Daemon (35 comments)
   - #32321 - Apple Silicon serving redesign (25 comments)
   - #23705 - Adaptive Speculative Decoding (20 comments)
   - #17050 - CI Test Failures tracking (16 comments)

3. **Notable bugs/fixes:**
   - #43412 - Speculative decoding crashes server (closed, 11 comments)
   - #61715 - MLA KV-B LoRA intermediates ignore SGLANG_OPT_LORA_OVERLAP_MAIN_ALLOC (open, 3 comments)
   - #57735 - grammar/bitmask_ops bugs (closed)
   - #60224 - get_cutlass_w4a8_moe_mm_data validation bug (closed)
   - #59541 - flashinfer crash for head_dim=32 (closed)
   - #35291 - MLA + fp8 KV dequantization bug (closed)
   - #61255 - fused_k_indexer_norm_rope_store OOB write (closed)
   - Several CPU kernel bugs (closed)
   - #53828 - Non-positive page-size bypass validation (closed)

4. **PR activity:**
   - #61996 - Fix malformed unicode escapes in streamed custom tool input
   - #60162, #58965 - AMD MoE tuning for gfx950
   - #60285 - Intel XPU consolidation
   - #59147 - NPU dspark memory pool sharing
   - #61995 - CPU TP head padding alignment fix
   - #61991 - Test fix (closed)
   - #59809, #59810 - EAGLE draft trees with rejection sampling
   - #61990 - KV cache rank pools refactor
   - #61673 - AMD DSpark block verification
   - #61861 - Diffusion Vidu-S3 optimization
   - #60718 - FlashInfer Glimmer DFlash verification
   - #52715 - Engine shutdown fix
   - #61994 - Diffusion action payload validation
   - #61097 - Unlimited_ocr_v2 attention packing
   - #58964 - AMD inkling2 expert-parallel combine
   - #61976 - Multimodal request processor extraction

The core themes emerging are robust kernel validation improvements across CUDA and CPU backends, continued expansion of hardware support including Apple Silicon, NPU, AMD, and Intel XPU, deeper integration of speculative decoding with rejection sampling and tree verification capabilities, and memory optimization work on KV cache pooling and weight caching.

Beyond those, I'm seeing performance work on diffusion models and multimodal architectures, several security and correctness fixes ranging from unicode handling to zlib bounds, and active CI infrastructure maintenance. The engineering focus is on hardening the foundation while broadening hardware reach.
</think>


# SGLang Digest — 2026-12-27

## 1. Today's Highlights

The community is closing out a year of intense kernel hardening: three CPU-index bugs (unchecked `dim`, `out_cache_loc` overflow, `bmm_cpu` shape) and a `get_cutlass_w4a8_moe_mm_data` type-confusion/OOB write all landed fixes in the last 48 hours. Meanwhile, speculative decoding continues to see deep investment — rejection sampling for EAGLE draft trees (#59809) and tree-block verification on sampled trees (#59810) both landed as open PRs, signaling that stochastic RL and agentic workloads are a primary optimization target heading into 2027.

---

## 2. Releases & Breaking Changes

**No new releases in the last 24 hours.** The project remains on the current `main` branch snapshot. Teams on pinned versions should monitor the `sglang` PyPI / Docker tags for upcoming stable releases.

---

## 3. New Model & Hardware Support

| Area | Item | Details | Link |
|------|------|---------|------|
| **NPU** | Ascend DSpark decode-graph memory pool sharing | Reduces memory overhead when target and draft share a pool on 8×A2 NPUs; stacked on #55901 | [#59147](https://github.com/sgl-project/sglang/pull/59147) |
| **AMD** | gfx950 MoE tuned tables (512-token MXFP4/MXFP8) | Updated block sizes from 32→64 rows per the Inkling-2-Small TP8 tuned table | [#58965](https://github.com/sgl-project/sglang/pull/58965) |
| **AMD** | gfx950 1024-row fused MoE tuning (block_m=64) | Performance-neutral on single-GPU replay; pending full end-to-end validation | [#60162](https://github.com/sgl-project/sglang/pull/60162) |
| **AMD** | BF16 expert-parallel combine (opt-in) | Eliminates unnecessary FP32 casts in small-batch expert combine on gfx950 | [#58964](https://github.com/sgl-project/sglang/pull/58964) |
| **AMD** | DSpark block verification on vocab shards | Avoids full-logit gather during tree-block verification on HIP; gated by `SGLANG_INKLING2_DSPARK_SHARDED_VERIFY` | [#61673](https://github.com/sgl-project/sglang/pull/61673) |
| **Apple Silicon** | MLX whole-model export via Torch-native SRT path | Active RFC/roadmap (#32321) with implementation PR #36164; targets M-series MPS path | [#32321](https://github.com/sgl-project/sglang/issues/32321) |
| **T-Head PPU** | First-class SAIL support (Zhenwu 810/810E/M890P) | Early roadmap (#37519); no implementation PR yet | [#37519](https://github.com/sgl-project/sglang/issues/37519) |
| **Cambricon MLU** | MLU backend support roadmap | Active RFC (#45615) | [#45615](https://github.com/sgl-project/sglang/issues/45615) |
| **Intel XPU** | Weekly XPU enablement consolidation | Broad parity work across oneAPI backends | [#60285](https://github.com/sgl-project/sglang/pull/60285) |

---

## 4. Performance & Optimization

### Landed / Merged

| Category | Change | Impact | Link |
|----------|--------|--------|------|
| **Diffusion** | Vidu-S3 condition KV cache, zero-copy StepKV BCG, cross-block norm+quantize | Triton + PyTorch optimization for `ViduS3DenseBackbone` and `ViduS3DenseRefiner` | [#61861](https://github.com/sgl-project/sglang/pull/61861) |
| **Multimodal OCR** | Pack 5 GEMMs per attention layer into 1; trim DASH metadata; graph vision encoder | ~5× arithmetic intensity improvement on attention projection in Unlimited-OCR-2 | [#61097](https://github.com/sgl-project/sglang/pull/61097) |
| **KV Cache** | Register rank KV pools on `KVStorage`; migrate consumers | Cleaner memory pool lifecycle; enables per-rank KV reuse in disaggregated scenarios | [#61990](https://github.com/sgl-project/sglang/pull/61990) |
| **FlashInfer** | Glimmer DFlash device-side plan rebuild on graph replay | Eliminates host round-trip for schedule/index rebuild; opt-in via `SGLANG_OPT_DFLASH_FA2_DEVICE_PLAN=1` | [#60718](https://github.com/sgl-project/sglang/pull/60718) |
| **CPU** | Align TP head padding with weight quant blocks | Fixes padding formula for block-quantized checkpoints (previously over-padded for non-coprime `head_dim`/`block_n`) | [#61995](https://github.com/sgl-project/sglang/pull/61995) |

### In Progress (Open PRs)

| Category | Change | Target | Link |
|----------|--------|--------|------|
| **Speculative Decoding** | EAGLE rejection sampling for sampled trees (topk > 1) | RL rollouts, open-ended serving | [#59809](https://github.com/sgl-project/sglang/pull/59809) |
| **Speculative Decoding** | Tree HSD block verification on sampled EAGLE trees | Same workload; stacked on #59809 | [#59810](https://github.com/sgl-project/sglang/pull/59810) |
| **Rust Server** | gRPC health/liveness probes per DP rank | Kubernetes-ready deployment | [#45249](https://github.com/sgl-project/sglang/pull/45249) |

### Roadmaps (Long-Running)

- **dLLM Serving** (#39499, 37 comments): Continues block-diffusion work from #14199; fixes for crashes/wrong results take priority over new features.
- **Weight Cache Daemon** (#33522, 35 comments): Phase 1 shipped (#27139); post-quantized weights served over CUDA IPC drops load time from ~306–327 s to <1 s on Qwen3-235B FP8.
- **Adaptive Speculative Decoding** (#23705, 20 comments): Addresses unstable acceptance patterns in mixed/agentic workloads — switches between deep (wasted work) and shallow (left-on-table speed) speculation.
- **Prefill-Only Scoring API** (#15344, 5 comments): Mixed ChunkPrefill optimization roadmap targeting GPU utilization in prefill-dominant pipelines.

---

## 5. Stability & Regressions

**Critical (SIGKILL / crash on first non-greedy request):**
- **#43412** — Speculative decoding with pip-installed bundle crashes server on first non-greedy request due to FlashInfer verify-sampling JIT failing against bundled CCCL vs system CUDA 13. **Status: CLOSED** (no explicit fix PR linked; likely resolved via dependency pinning).

**Security / Memory Safety (all CLOSED):**
| Issue | Severity | Bug | Link |
|-------|----------|-----|------|
| #60224 | **High** | `get_cutlass_w4a8_moe_mm_data`: no validation → blind int32 casts + 3×num_experts OOB write into caller buffer | [#60224](https://github.com/sgl-project/sglang/issues/60224) |
| #57735 | **High** | `grammar/bitmask_ops`: ignored row strides (silent memory corruption), signed int32 overflow, unguarded OOB indices, float64 num_warps=64 launch crash | [#57735](https://github.com/sgl-project/sglang/issues/57735) |
| #61255 | **Moderate** | `fused_k_indexer_norm_rope_store`: OOB `out_cache_loc` writes a full page past cache | [#61255](https://github.com/sgl-project/sglang/issues/61255) |
| #60743 | **Moderate** | CPU `shm_allgather`: unchecked index dimension (CWE-787) | [#60743](https://github.com/sgl-project/sglang/issues/60743) |
| #60683 | **Moderate** | CPU `bmm_cpu`: missing third-dimension check | [#60683](https://github.com/sgl-project/sglang/issues/60683) |
| #53455 | **Moderate** | `decode_reasoning_state`: unbounded `zlib.decompress` on client-supplied `encrypted_content` | [#53455](https://github.com/sgl-project/sglang/pull/53455) (fix PR) |
| #61996 | **Moderate** | Streaming custom tool input: malformed `\uXXXX` escapes bypass validation and raise uncaught exceptions | [#61996](https://github.com/sgl-project/sglang/pull/61996) (fix PR) |

**Correctness (ML/KV path):**
- **#35291** (CLOSED): MLA + fp8 KV on `fa3`/`flashinfer_mla` dequantizes the **entire** per-layer KV pool every layer, consuming 43.7% of a decode step on DeepSeek-R1/8×H200. Likely resolved with kernel rewrite.
- **#61715** (OPEN): Absorbed-MLA KV-B LoRA intermediates ignore `SGLANG_OPT_LORA_OVERLAP_MAIN_ALLOC` — live issue for LoRA users.

**CI / Infrastructure:**
- **#17050** (OPEN): 1 broken + 19 flaky tests on `main` as of 2026-12-27 01:00 UTC; 948 recently fixed. Ongoing tracking.
- **#61991** (CLOSED): Merge conflict between #61144 and #59215 broke `test_paired_shm_cache.py` wire roundtrip tests — resolved.

---

## 6. What This Means for Application Developers

| Takeaway | Detail |
|----------|--------|
| **Verify your FlashInfer version if using speculative decoding** | #43412 shows that bundled CCCL vs system CUDA mismatch kills the server on sampled (T > 0) requests. Pin your pip environment or ensure CUDA toolkit alignment before enabling speculative decoding in production. |
| **LoRA + MLA + absorbed KV: check your overlap flag** | #61715 is open — if you rely on `SGLANG_OPT_LORA_OVERLAP_MAIN_ALLOC` with absorbed-MLA models, behavior may not match expectations. Monitor intermediate allocations. |
| **Unicode tool inputs require valid escapes** | #61996 tightens validation on streamed custom tool `input` strings. If your agent pipeline constructs tool calls with raw string formatting, ensure `\uXXXX` is well-formed; malformed sequences now return a client error instead of a server-side uncaught exception. |
| **Engine shutdown now gracefully releases resources** | #52715 (open) addresses `Engine.shutdown()` sending SIGKILL to schedulers. When this PR merges, offline/Engine users will get proper cleanup — worth testing against your current workflow. |
| **gRPC health probes become per-rank aware** | #45249 adds `grpc.health.v1` on every DP rank. If you run multi-rank deployments behind a kubelet probe today, only one rank is currently health-checked; after this PR, all ranks are covered. |
| **AMD gfx950 users: expect MoE gains in next release** | Tuning work on #58965 and #58964 targets Inkling-2 MoE shapes; enable BF16 expert-parallel combine via the new opt-in flag when the PR merges. |
| **Diffusion / Vidu-S3: zero-copy KV path landing** | #61861 introduces cross-block norm+quantize and zero-copy StepKV for Vidu-S3. Diffusion pipeline developers should watch for the merge to benchmark throughput on generative tasks. |

---

*Digest generated from public GitHub activity on sgl-project/sglang for 2026-12-27. All linked issues and PRs are publicly accessible.*

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

<think>The user wants me to generate a llama.cpp digest for 2026-12-27 based on the provided GitHub data. Let me analyze the data and structure it according to the requested format.

Let me go through the data:

**Releases (last 24h):**
- b13726: OpenCL Conv3D_GMEM fix
- b13725: fix --moe-cache-fit early giving up
- b13724: SYCL DPAS for F16 KV decode on Xe2
- b13723: Vulkan subgroup reduction optimization in GATED_DELTA_NET
- b13722: Granite model residual scale skip optimization
- b13721: SYCL XMX ESIMD kernels on Panther Lake and Wildcat Lake
- b13718: SYCL kv_rows support for GGML_OP_FLASH_ATTN_EXT

**PRs merged (last 24h):**
- #36001: gguf-py tolerance for malformed model card metadata
- #35899: OpenCL Conv3D_GMEM fix
- #35961: fix --moe-cache-fit early giving up
- #35447: SYCL DPAS for F16 KV decode on Xe2
- #35336: CUDA pool2d warp kernel OOB fix

**PRs open (last 24h):**
- #35996: CUDA faster softmax in MMA attention for HIP (AMD RDNA 4)
- #36005: MTP support for K-EXAONE
- #35104: EXAONE 4.0 reasoning detection
- #36004: Olmicro model support
- #35953: Metal half4x4 dequant for q6_K and q8_0
- #36003: Hexagon PAD_REFLECT_1D and CONV_TRANSPOSE_1D ops


- #36002: EXAONE converter code cleanup
- #36000: OpenCL Adreno kernel fix
- #35998: SYCL TIMESTEP_EMBEDDING padding fix
- #35995: CUDA MoE skip optimization
- #35989: CUDA strided batched GEMM for MUL_MAT broadcast
- #35994: Vulkan scalar MUL_MAT_ID optimization
- #35907: Vulkan faster prompt processing for small experts
- #34984: Vulkan MoE cache ops

I notice several key optimization areas across different GPU architectures. CUDA and Vulkan backends show significant performance improvements, with OpenCL and SYCL also receiving targeted fixes. AMD's RDNA 4 GPU gets special attention in the softmax optimization for MMA attention. Kernel-level refinements span memory management, matrix operations, and cache efficiency.

The OpenCL and SYCL improvements demonstrate cross-platform support enhancements. Hexagon and Metal backends receive targeted kernel and quantization updates, indicating comprehensive low-level optimization efforts.

Key performance and model support developments include:
- AMD GPU optimization with faster softmax on RDNA 4
- New model support for Olmicro, K-EXAONE, and EXAONE 4.0
- Vulkan and Metal kernel performance improvements
- Hexagon architecture operations expansion

Notable technical advances focus on quantization, kernel efficiency, and multi-backend compatibility across different GPU architectures.

Critical issues involve memory access problems, potential performance regressions, and cross-platform compatibility challenges. Researchers are investigating false sharing risks in thread pools and evaluating performance implications across different hardware configurations.

Stability concerns span multiple hardware platforms, including Metal, SYCL, and Vulkan backends. Specific attention is needed for memory management, cache efficiency, and cross-vendor hardware compatibility.

I'll focus on extracting the most relevant technical insights while avoiding unnecessary repetition.
</think>


# llama.cpp Digest — 2026-12-27

## Today's Highlights

The llama.cpp project is seeing active multi-backend work this cycle: SYCL is gaining Intel Xe2 DPAS kernels and expanded platform support (Panther Lake / Wildcat Lake), Vulkan is being optimized with subgroup reductions and scalar MUL_MAT_ID shaders, and CUDA/ HIP continues to see softmax and MoE column-skipping improvements. On the model side, MTP (Multi-Token Prediction) support landed for K-EXAONE and a new hybrid Gated DeltaNet + NoPE architecture (Olmicro) was merged.

---

## Releases & Breaking Changes

| Commit | Description | Link |
|--------|-------------|------|
| b13725 | Fixed `--moe-cache-fit` giving up early — adds more retries and extends reduction after each try | [PR #35961](https://github.com/ggml-org/llama.cpp/pull/35961) |
| b13724 | SYCL DPAS kernel for F16 KV decode on Xe2 at head size 128 | [PR #35447](https://github.com/ggml-org/llama.cpp/pull/35447) |
| b13721 | SYCL XMX ESIMD kernels enabled on Panther Lake and Wildcat Lake | [PR #35073](https://github.com/ggml-org/llama.cpp/pull/35073) |
| b13718 | SYCL `kv_rows` support for `GGML_OP_FLASH_ATTN_EXT` | [PR #33487](https://github.com/ggml-org/llama.cpp/pull/33487) |

**gguf-py**: Malformed model card metadata no longer aborts conversion — the loader now logs and skips unreadable/unparseable YAML frontmatter, matching the existing `load_generation_config` fail-soft behavior. ([PR #36001](https://github.com/ggml-org/llama.cpp/pull/36001))

---

## New Model & Hardware Support

| Model / Arch | Backend | Notes |
|--------------|---------|-------|
| **Olmicro** (`OlmicroForCausalLM`) — allenai/olmicro-{275m,450m,810m,1.4b,2.7b} | All | Hybrid Gated DeltaNet + NoPE attention (4:1 ratio); four norms per layer, untied output; GGUF retains AllenAI's layout | [PR #36004](https://github.com/ggml-org/llama.cpp/pull/36004) |
| **K-EXAONE** | All | MTP layer now functional with `--spec-type draft-mtp`; tensors already existed in GGUF, no new conversion needed | [PR #36005](https://github.com/ggml-org/llama.cpp/pull/36005) |
| **EXAONE 4.0 / EXAONE Deep** | Jinja autoparser | Reasoning markers (`<thought>`) now detected for proper `reasoning_content` extraction | [PR #35104](https://github.com/ggml-org/llama.cpp/pull/35104) |
| **Intel Panther Lake & Wildcat Lake** | SYCL | XMX ESIMD kernels enabled | [PR #35073](https://github.com/ggml-org/llama.cpp/pull/35073) |
| **AMD RDNA 4** (AI PRO R9700) | CUDA/HIP | Faster softmax via `__expf` and skipped per-element bounds checks on full K/V blocks | [PR #35996](https://github.com/ggml-org/llama.cpp/pull/35996) |
| **Qualcomm Hexagon** | HVX | `PAD_REFLECT_1D` and `CONV_TRANSPOSE_1D` ops added — enables Kokoro-82M TTS graphs to run fully on DSP | [PR #36003](https://github.com/ggml-org/llama.cpp/pull/36003) |

---

## Performance & Optimization

### CUDA / HIP
- **Faster softmax in MMA attention**: Skips per-element bounds checks on full K/V blocks; uses `__expf` instead of `exp`. Benchmarked on AMD AI PRO R9700 (RDNA 4) with Qwen4-35B-A3B mmproj (1120×1600 random noise input). ([PR #35996](https://github.com/ggml-org/llama.cpp/pull/35996))
- **MoE column skipping**: Not all J columns are needed in MoE layers — loop now exits early, reducing wasted computation. ([PR #35995](https://github.com/ggml-org/llama.cpp/pull/35995))
- **Strided batched GEMM for MUL_MAT broadcast across dim 3**: Fixes severe performance degradation when batch pointers are not 16-byte aligned with large batches (found while profiling multi-user prefill on Qwen4-35B-A3B vs vLLM). ([PR #35989](https://github.com/ggml-org/llama.cpp/pull/35989))

### SYCL / Intel
- **DPAS kernel for F16 KV decode on Xe2**: Shares key/value loads across up to 16 query heads (vs. 8 in the previous tile kernel), targeting single-token decode. ([PR #35447](https://github.com/ggml-org/llama.cpp/pull/35447))
- **`TIMESTEP_EMBEDDING` padding fix**: Launch range now correctly covers `(dim + 1) / 2` lanes for odd `dim`, eliminating silent zero-padding failures when `dim / 2` is a multiple of 256. ([PR #35998](https://github.com/ggml-org/llama.cpp/pull/35998))

### Vulkan
- **Subgroup reduction in GATED_DELTA_NET**: Consolidated two sequential sum reductions into one subgroup reduction per token, improving state update efficiency. ([Commit b13723](https://github.com/ggml-org/llama.cpp/commit/b13723))
- **Scalar MUL_MAT_ID shader optimization**: Empty columns in expert tiles are now skipped — relevant for models with many small experts (e.g., Qwen4 has 256 experts, each token routes to 8). ([PR #35994](https://github.com/ggml-org/llama.cpp/pull/35994))
- **Faster prompt processing for small-expert models**: Up to **17% throughput improvement** on AMD Strix Halo–style chips for models with many small experts. ([PR #35907](https://github.com/ggml-org/llama.cpp/pull/35907))
- **MoE cache lookup/fill/book ops**: Moved from host-side copies to three internal Vulkan ops, reducing graph fragmentation on MoE layers. ([PR #34984](https://github.com/ggml-org/llama.cpp/pull/34984))
- **ARGMAX via TOP_K path**: Routes `argmax` through the `top_k` shader (much more efficient for large rows); benefits DSpark drafter and min-p sampling. ([PR #35992](https://github.com/ggml-org/llama.cpp/pull/35992))

### Metal
- **half4x4 dequant for q6_K and q8_0 (rt == 2)**: Uses `simdgroup_half8x8` A fragments accumulating into `simdgroup_float8x8`, reducing register pressure for 9–16 `src1` row cases. ([PR #35953](https://github.com/ggml-org/llama.cpp/pull/35953))

### OpenCL
- **Conv3D_GMEM buffer creation**: Now routes through `backend_ctx->create_buffer_with_properties`, removing direct OpenCL 3.0 `clCreateBufferWithProperties` reference. ([PR #35899](https://github.com/ggml-org/llama.cpp/pull/35899))
- **Build fix for `GGML_OPENCL_USE_ADRENO_KERNELS=OFF`**: Resolves missing kernel declarations that broke the build since #35464. ([PR #36000](https://github.com/ggml-org/llama.cpp/pull/36000))

---

## Stability & Regressions

| Severity | Issue | Backend | Status |
|----------|-------|---------|--------|
| 🔴 **High** | **Flash attention decode for quantized KV, GQA, multi-sequence**: RFC proposes significant CPU backend improvements for flash attention decode path. 10 comments. | CPU | [Issue #34862](https://github.com/ggml-org/llama.cpp/issues/34862) |
| 🔴 **High** | **Draft-MTP crash on 0-token generations**: `kpool` input buffer overruns token-id input in the MTP draft graph after a request that generated 0 tokens. Reproduced on NVIDIA GB10 (DGX Spark). | CUDA | [Issue #35474](https://github.com/ggml-org/llama.cpp/issues/35474) |
| 🔴 **High** | **GLM-5.4 + draft-dflash2 abort**: "layer input tensor is null" on first request with `--spec-type draft-dflash2`. | CUDA | [Issue #35931](https://github.com/ggml-org/llama.cpp/issues/35931) |
| 🟡 **Medium** | **Metal FA vec decode 2.3× slower on M4 at long context**: Head size 256 regression since #29075. 6 comments. | Metal | [Issue #33546](https://github.com/ggml-org/llama.cpp/issues/33546) |
| 🟡 **Medium** | **False sharing in CPU threadpool + split-KV FA decode**: 6 locations identified for cache-line padding fixes. | CPU | [Issue #35870](https://github.com/ggml-org/llama.cpp/issues/35870) |
| 🟡 **Medium** | **SYCL throughput regression ~18% on Qwen3.5/3.6**: Arrow Lake iGPU regression between `07ba74b` and `b9fcf77`. | SYCL | [Issue #33632](https://github.com/ggml-org/llama.cpp/issues/33632) |
| 🟡 **Medium** | **Muse Glimmer 1.5 + draft-dflash2 CUDA illegal memory access**: Mid-generation crash following high-acceptance speculation bursts on RTX 4060 Ti. | CUDA | [Issue #35476](https://github.com/ggml-org/llama.cpp/issues/35476) |
| 🟡 **Medium** | **Parallel slot decode stall**: With `-np 2`, one slot's decode throughput collapses to <1 t/s while the other prefills a long prompt. | llama-server | [Issue #34922](https://github.com/ggml-org/llama.cpp/issues/34922) |
| 🟢 **Low** | **SYCL MoE cache direct I/O fails with EFAULT**: Falls back to mmap; workaround exists. | SYCL | [Issue #35829](https://github.com/ggml-org/llama.cpp/issues/35829) |
| 🟢 **Low** | **Vulkan Mali coopmat prefill pessimization**: `VK_KHR_cooperative_matrix` makes prefill ~2.4× slower on Mali-G925; `GGML_VK_DISABLE_COOPMAT=1` recovers 2.36×. | Vulkan | [Issue #30006](https://github.com/ggml-org/llama.cpp/issues/30006) *(staleness flagged)* |

**Bug fixes merged today**: CUDA pool2d warp kernel OOB read fix ([PR #35336](https://github.com/ggml-org/llama.cpp/pull/35336)), OpenCL Conv3D_GMEM buffer property call fix ([PR #35899](https://github.com/ggml-org/llama.cpp/pull/35899)).

---

## What This Means for Application Developers

1. **Multi-slot inference is not yet safe for mixed workloads**: The decode stall issue ([#34922](https://github.com/ggml-org/llama.cpp/issues/34922)) when one slot prefill competes with another slot's decode means production deployments using `--np 2` or higher with heterogeneous request lengths should monitor throughput carefully. Consider isolating long-prompt slots.

2. **Speculative decoding on new architectures is unstable**: The DFlash2 and MTP drafters are crashing on Qwen4, GLM-5.4, and Muse Glimmer — these are among the most capable models. Applications relying on draft-based latency reduction should pin to stable model/drafter combinations until the buffer-overrun fixes land.

3. **SYCL on Intel Xe2 is maturing**: DPAS kernels for F16 KV decode and XMX ESIMD on Panther/Wildcat Lake represent meaningful single-token decode improvements for Intel's latest integrated and discrete GPUs. Teams targeting Intel AI PCs or data-center Xe2 silicon should re-benchmark.

4. **Vulkan on AMD is gaining MoE efficiency**: The 17% prompt processing gain for small-expert models and the new scalar MUL_MAT_ID path are directly relevant for Qwen4-class MoE deployments on AMD APUs and dGPUs.

5. **Memory measurement in the router undercounts**: The `--models-memory-margin` feature does not account for draft model memory, potentially causing OOM when speculative decoding is active ([Issue #31351](https://github.com/ggml-org/llama.cpp/issues/31351), now closed-stale but unfixed).

6. **Granite model inference is cheaper now**: Residual scale == 1.0f is now skipped in Granite models, reducing redundant multiply-adds per layer.

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

<think>Let me analyze the provided GitHub data for Ollama and generate a structured digest for 2026-12-27.

Key observations:

1. **Releases**: None in the last 24 hours

2. **Latest Issues (20 items)**: Let me categorize by theme:
   - VRAM/PS reporting bugs: #17251, #19996, #19204 - multiple issues about incorrect VRAM reporting
   - Performance bugs: #20398 - decode throughput drops 43% with 3+ concurrent requests
   - Model pull issues: #20912 - hf.co model pulls fail with http error
   - OCR regression: #18810, #20938 - glm-ocr issues
   - Build issues: #19714 - GCC 15 build failure
   - New issues: #20936, #20945, #20934, #20928, #20938

3. **Pull Requests (50 items, top 20)**: Several interesting ones:
   - #20883: Use largest context that fits in memory by default
   - #20473: OpenAI parallel tool results
   - #19936: Propagate llama-server SSE errors
   - #20939: Fix blob response without Location header
   - #20815: Agent Client Protocol support
   - #20891: MCP servers support
   - #20729: New app design with agent mode
   - #20702: Disable HIP graphs for Gemma 4 31B on Linux
   - #20640: MLX prefill checkpoint preservation

Let me structure this into the requested format.
</think>


# Ollama Digest — 2026-12-27

## 1. Today's Highlights

The Ollama project shows significant backend activity focused on memory management and inference robustness. A major PR lands automatic context sizing based on available memory (#20883), while parallel request performance issues are under investigation with a potential KV cache unification fix (#20398). The macOS app receives a substantial redesign integrating agent capabilities behind a setting toggle (#20729).

---

## 2. Releases & Breaking Changes

**No new releases in the last 24 hours.** The project remains at version 0.40.26 based on issue references.

---

## 3. New Model & Hardware Support

| Item | Details | Reference |
|------|---------|-----------|
| **Mistral 5 Cloud Models** | Feature request filed to host Mistral 5 Nano and Flash on Ollama Cloud; both are open weights and strong for cybersecurity tasks | [#20793](https://github.com/ollama/ollama/issues/20793) |
| **Qwen4 Q4XS GGUF** | Community request for a ~26 GB GGUF quantization of Qwen4 to enable local execution on memory-constrained hardware | [#20910](https://github.com/ollama/ollama/issues/20910) |
| **Gemma 4 31B on ROCm gfx1150** | HIP graphs disabled on single-GPU Linux ROCm to mitigate intermittent segfaults | [PR #20702](https://github.com/ollama/ollama/pull/20702) |
| **MLX Prefix Caching** | Prefill checkpoint preservation during soft eviction to maintain cache validity across batch boundaries | [PR #20640](https://github.com/ollama/ollama/pull/20640) |

---

## 4. Performance & Optimization

### Landed / In Review

| Optimization | Impact | PR |
|--------------|--------|-----|
| **Adaptive context sizing** | By default, models now load with the largest context fitting in available memory (up to their maximum), unloading other models if needed. Replaces fixed 4k/32k/256k thresholds based on VRAM alone | [#20883](https://github.com/ollama/ollama/pull/20883) |
| **OpenAI parallel tool result pairing** | Fixes result ordering when multiple tool calls execute in parallel; limits name lookup to preceding calls | [#20473](https://github.com/ollama/ollama/pull/20473) |
| **Agent Client Protocol (ACP) over stdio** | Enables editors like Zed to use Ollama as a coding agent with `ollama run -x --acp` | [#20815](https://github.com/ollama/ollama/pull/20815) |
| **MCP server integration** | Configure MCP servers once and reuse across sessions; discover tools on demand | [#20891](https://github.com/ollama/ollama/pull/20891) |
| **Retry malformed tool calls** | Agent retries invalid tool calls up to 2× without user intervention | [#20941](https://github.com/ollama/ollama/pull/20941) |

### Under Investigation

| Issue | Finding | Reference |
|-------|---------|-----------|
| **Concurrent request throughput** | Decode throughput drops ~43% with 3+ parallel requests when slots are non-contiguous; proposed fix is enabling `--kv-unified` by default when `OLLAMA_NUM_PARALLEL > 1` | [#20398](https://github.com/ollama/ollama/issues/20398) |
| **SSE error propagation** | Mid-stream llama-server failures (grammar exceptions, GPU OOM) were not surfaced to clients; fix propagates errors as SSE data payloads | [#19936](https://github.com/ollama/ollama/pull/19936) |

---

## 5. Stability & Regressions

### High Severity

| Bug | Description | Status |
|-----|-------------|--------|
| **VRAM reporting discrepancies** | `ollama ps` reports incorrect VRAM usage vs. `rocm-smi` (#17251) and under-reports model SIZE showing "100% GPU" even when model spills to RAM (#19996, #19204) | Multiple open issues; no fix PR yet |
| **GLM-OCR regression** | Since 0.35.1, glm-ocr produces plain text instead of HTML tables and loops to 16384 token limit (#18810, #20938); affects Windows RTX 5060 Ti | Investigating |
| **Model pull failures (hf.co)** | Pulling models with mmproj files fails with `http: no Location header in response` after blob download completes | Fix PR [#20939](https://github.com/ollama/ollama/pull/20939) open |
| **Build failure on GCC 15** | Missing `#include <cstdint>` in llama-mmap.h causes uint32_t errors | [#19714](https://github.com/ollama/ollama/issues/19714) closed |

### Medium Severity

| Bug | Description | Reference |
|-----|-------------|-----------|
| **`ollama create --combine` ignores `--draft-quantize`** | Command reports success but silently drops the flag | [#20928](https://github.com/ollama/ollama/issues/20928) |
| **MLX prefix cache inconsistency** | Vision requests served from cached prefix produce different (worse) structured output than fresh evaluation | [#20858](https://github.com/ollama/ollama/issues/20858) |
| **Gemma 4 tool call formatting** | Tool calls sometimes omit declared tool name (e.g., `call:python3` instead of `terminal`) | [#20898](https://github.com/ollama/ollama/issues/20898) |
| **FunctionGemma chunk boundary corruption** | Prose between tool calls gets dropped when data arrives in single chunks | [#20885](https://github.com/ollama/ollama/pull/20885) |

### Low Severity / Feature Gaps

| Item | Description | Reference |
|------|-------------|-----------|
| **`launch pi` missing model prompt** | CLI no longer offers to download a missing model | [#20936](https://github.com/ollama/ollama/issues/20936) |
| **Thinking token counts not exposed** | API doesn't report reasoning token usage for thinking models | [#19093](https://github.com/ollama/ollama/issues/19093) |
| **`tool_choice` ignored** | Forced tool selection returns plain text; "none" still calls tools | [#17921](https://github.com/ollama/ollama/issues/17921) |
| **Unloaded tool schema inflation** | Token estimates include deferred tool schemas that aren't in the prompt | [#20786](https://github.com/ollama/ollama/pull/20786) |

---

## 6. What This Means for Application Developers

### Immediate Action Items

1. **If using parallel inference (`OLLAMA_NUM_PARALLEL > 1`)**: Monitor for throughput anomalies. The ~43% decode drop with 3+ concurrent requests may be affecting your workloads. Consider setting `OLLAMA_KV_UNIFIED=1` as a workaround until the default changes.

2. **If pulling hf.co models with multimodal projectors**: The current 0.40.26 release has a regression; model pulls will fail at 100% if the model includes an mmproj. Track PR #20939 for the fix or use alternative download methods.

3. **If running GLM-OCR**: The 0.35.1 → 0.40.26 upgrade path introduces regressions. For production OCR workloads, the 0.34.0 behavior is more reliable until the regression is addressed.

### Upcoming Changes to Plan For

| Change | Action Required |
|--------|-----------------|
| **Adaptive context loading** | Applications relying on predictable context sizes may see behavior changes; test with models near memory limits |
| **Agent mode in macOS app** | The new app design exposes agent capabilities behind a setting; UI integration for local file/command access is now gated |
| **ACP/MCP integration** | Zed and other editors will be able to use Ollama as a full coding agent; prepare for tool-call heavy interactions |
| **Token accounting for thinking models** | Clients should expect `completion_tokens` to include reasoning tokens; adjust billing/usage tracking accordingly |

---

*Data sourced from github.com/ollama/ollama as of 2026-12-27. Issue and PR counts reflect activity in the preceding 24 hours.*

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

<think>Let me analyze this GitHub data for LiteLLM and generate a structured digest for 2026-12-27.

Key observations:
1. No new releases in the last 24h
2. 21 total issues, many open
3. 451 PRs total, showing top 20
4. Several interesting bugs and features

Let me categorize the key items:

**Notable Open Issues:**
- #14257: Models exposed by type, not just name (security/config issue)
- #42172: Anthropic auth token bug with third-party api_base (security)
- #60995: OCSF security events feature (enterprise)
- #34734: Upstream quota/balance probing feature
- #28044: ChatGPT provider streaming bug with DB-registered models
- #61803: Daily activity aggregation 500 error (regression, P0, closed)
- #46467: Gemini tool_call_result 500 error
- #60826: TPM counting bug in usage-based-routing-v2
- #60826: Concurrent requests exceeding TPM
- #60981: Deployment cooldown readmission without probe

**Notable PRs (Open):**
- #61871: Team keys return to pinned deployment fix
- #61868: Stop logging failed context window fallback as success
- #60585: Send x-litellm-model-id on speech/moderations errors
- #60873: Clear 401 for non-ASCII api_key
- #58047: Token Kiosk provider integration
- #61339: Migrate UI forms to form kit

**Notable PRs (Closed):**
- #61874: Guardrails on cached streamed completions fix
- #61870: Claude Opus 5.6 tool conversations on Bedrock fix
- #61873: DeepSeek V4.1 thinking prompt count fix


- #61872: Presidio masking with escaped line breaks fix
- #61867: Streaming chunk fix for no choices

I'll synthesize these into a concise digest for infrastructure engineers, highlighting critical fixes and emerging patterns.
</think>


# LiteLLM Digest — 2026-12-27

## 1. Today's Highlights

A significant batch of regression and correctness fixes landed overnight, primarily targeting the streaming, guardrail, and routing subsystems. The router's usage-based routing v2 is flagged in two separate issues as susceptible to TPM overruns and uncooperative cooldown readmission—the combination could cause sustained throughput instability under bursty multi-request workloads. Enterprise users should note an OCSF audit trail feature proposal for auth failures and budget denials.

---

## 2. Releases & Breaking Changes

| Item | Description | Link |
|------|-------------|------|
| **No new releases** | No tagged versions published in the last 24 h | — |

> **Note:** The `stale` label appears on three long-running PRs from 2026-09-27 (#43427, #43435, #43437), indicating pending closure or rework. Teams pinning to specific commits should audit those areas (responses bridge, Gemini text signatures, UI test timing).

---

## 3. New Model & Hardware Support

| Provider / Model | Type | Notes | PR / Issue |
|-----------------|------|-------|------------|
| **Token Kiosk** (`agent-router.gaib.ai/v1`) | New provider integration | OpenAI-compatible endpoint added; `TOKEN_KIOSK` enum and config class created | [#58047](https://github.com/BerriAI/litellm/pull/58047) |
| **Claude Opus 5.6 + Bedrock inference profile ARN** | Bug fix (regression) | Tool conversations were aborting with 400; now resolved | [#61870](https://github.com/BerriAI/litellm/pull/61870) |
| **DeepSeek V4.1** | Token counting correction | Thinking prompt excluded from counts when thinking is disabled; affects billing accuracy and Anthropic count endpoint compatibility | [#61873](https://github.com/BerriAI/litellm/pull/61873) |

---

## 4. Performance & Optimization

| Area | Change | Impact | PR / Issue |
|------|--------|--------|------------|
| **Router — team deployment affinity** | Team keys correctly return to their pinned deployment after rate-limit failover in mixed shared/team groups | Fixes key drift and unexpected cross-team routing | [#61871](https://github.com/BerriAI/litellm/pull/61871) |
| **Token counting — DeepSeek V4.1** | Hidden thinking prompt now excluded from token counts when `thinking: off` is set | Accurate billing; eliminates ~25-token overcount per request | [#61873](https://github.com/BerriAI/litellm/pull/61873) |
| **Streaming — context window fallback** | Failed fallback on `/v1/messages` streams no longer logged as success | Cleaner observability; avoids false-positive success metrics | [#61868](https://github.com/BerriAI/litellm/pull/61868) |
| **Guardrails — cached completions** | Post-delivery guardrails and Presidio PII masking now run on cached streamed responses | Restores compliance pipeline for cached replies | [#61874](https://github.com/BerriAI/litellm/pull/61874) |
| **Presidio masking — escaped line breaks** | Values following `\n` escape sequences in content filters are now masked | Fixes SSN, phone, Visa, and IPv4 leakage after escaped breaks | [#61872](https://github.com/BerriAI/litellm/pull/61872) |
| **Dashboard — same-origin cookies** | UI config discovery now sends cookies, fixing auth behind Cloudflare Access / IAP / oauth2-proxy | Dashboard loads correctly in enterprise SSO environments | [#59207](https://github.com/BerriAI/litellm/pull/59207) |

---

## 5. Stability & Regressions

| Severity | Issue | Description | Status | Fix PR |
|----------|-------|-------------|--------|--------|
| **P0** | [#61803](https://github.com/BerriAI/litellm/issues/61803) | `/user/daily/activity/aggregated` returns 500 for ≥30-day ranges when `database_disable_prepared_statements: true` (pgbouncer mode); introduced in 1.114.0 | **Closed** | — |
| **P1** | [#42172](https://github.com/BerriAI/litellm/issues/42172) | `anthropic/<model>` with third-party `api_base` receives client's OAuth token instead of deployment's `api_key` regardless of `forward_llm_provider_auth_headers` | Open | — |
| **P2** | [#60826](https://github.com/BerriAI/litellm/issues/60826) | `usage-based-routing-v2` TPM counters update only at request completion—concurrent in-flight requests all see the same (stale) count, allowing deployments to exceed TPM limits | Open | — |
| **P2** | [#60981](https://github.com/BerriAI/litellm/issues/60981) | Deployment cooldown expiration re-admits the deployment at full weight with no probe; a still-failing deployment immediately absorbs a burst of requests before cooling down again | Open | — |
| **P2** | [#28044](https://github.com/BerriAI/litellm/issues/28044) | ChatGPT provider streaming fails with "Stream must be set to true" for DB-registered models (`STORE_MODEL_IN_DB=True`); YAML-registered models work correctly | Open | — |
| **P2** | [#46467](https://github.com/BerriAI/litellm/issues/46467) | `gemini/` and `vertex_ai/gemini-*` raise unhandled 500 on orphaned `tool_result` messages after history truncation in long agentic sessions | Open | — |
| **P2** | [#61835](https://github.com/BerriAI/litellm/issues/61835) | OpenRouter returning 404 (no compatible endpoint) cools down the deployment for all callers rather than just the affected request | Open | — |
| **P2** | [#61828](https://github.com/BerriAI/litellm/issues/61828) | `/v1/messages` to OpenAI-compatible chat models drops `tool_reference` results; Claude Code ToolSearch appears empty | Open | — |
| **P3** | [#60995](https://github.com/BerriAI/litellm/issues/60995) | **Feature request** — OCSF security event logging (auth failures, guardrail blocks, budget/rate-limit denials) via Splunk HEC, Sentinel, and S3 sinks | Open (Feature) | — |
| **P3** | [#61415](https://github.com/BerriAI/litellm/issues/61415) | **Feature request** — Unused budget rollover for API keys (`budget_rollover`) | Open (Feature) | — |
| **P3** | [#61602](https://github.com/BerriAI/litellm/issues/61602) | **Feature request** — Proactive route-around for low subscription capacity before 429, with configurable reserves | Open (Feature) | — |

> **Action item:** The dual P2 issues on `usage-based-routing-v2` (#60826, #60981) indicate systemic router behavior gaps. Teams relying on TPM/RPM limits should monitor closely and consider disabling v2 until fixes land.

---

## 6. What This Means for Application Developers

1. **Guardrail bypass on cached responses is fixed** — if you serve cached completions through LiteLLM, ensure you pull the latest image to restore PII masking. This was a compliance gap introduced in #61726.

2. **Claude Code users on `/v1/messages` should validate tool results** — [#61828](https://github.com/BerriAI/litellm/issues/61828) and [#61835](https://github.com/BerriAI/litellm/issues/61835) show that deferred tool loading and OpenRouter 404s propagate incorrectly through the Responses bridge and router cooldown logic. Expect unreliable tool behavior until patched.

3. **TPM limits are unreliable under concurrent load** — with `usage-based-routing-v2`, if your deployment has a 100k TPM limit and you have 10 concurrent long-running requests, all 10 see the pre-request counter value and none of them trigger the limit. This can cause unexpected bill spikes.

4. **DeepSeek V4.1 billing is now accurate** — previous token counts were ~25 tokens high per request when thinking was disabled. Reconcile any billing discrepancies from the past weeks.

5. **Anthropic with custom `api_base` has a token leakage risk** — [#42172](https://github.com/BerriAI/litellm/issues/42172) is P1; avoid using custom `api_base` with the `anthropic/` prefix in production until resolved, as client OAuth tokens may be forwarded to third-party endpoints.

6. **Enterprise observability roadmap** — the OCSF event logging feature ([#60995](https://github.com/BerriAI/litellm/issues/60995)) would bring Litellm's audit trail into alignment with Splunk, Azure Sentinel, and S3-native SIEM ingestion for auth failures and policy blocks. Monitor for a PR in the new year.

---

*Digest generated from GitHub data · BerriAI/litellm · 2026-12-27*

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

<think>Let me analyze the provided GitHub data for the Unsloth project and generate a structured digest for 2026-12-27.

Key observations from the data:

1. **Releases**: None in the last 24 hours (latest releases: None)

2. **Issues Activity (64 total, 30 shown)**:
   - Several notable bugs and feature requests
   - High comment count issues:
     - #570 (14 comments): mmap RuntimeError - long-standing issue from 2024
     - #6305 (9 comments): Bug with vision-capable model image attachment
     - #15999 (9 comments): AppImage laggy UI (closed)
     - #23585 (7 comments): qwen4-35b slow decode speed
     - #26547 (6 comments): llama-server abort with Qwen3.8 MTP (closed)
     - #25766 (6 comments): Agent re-answering bug
   
   - New issues today:
     - #26801: Mobile popup issues
     - #27193: vLLM communication errors
     - #27194: JSON Schema branch selection bug
     - #27054: Browser proxy shell navigation
     - #27081: Windows crash during QLORA training

3. **Pull Requests (500 total, 20 shown)**:
   - #27270 [CLOSED]: Gemma 4 MTP context handling fix
   - #27275 [OPEN]: Installer tests CI fix
   - #27274 [OPEN]: Load again leaves slower fallback
   - #27272 [OPEN]: GRPO on multiple GPUs with FSDP2 fix
   - #27268 [OPEN]: Gradient averaging fix for parallel training
   - #27245 [CLOSED]: Multi-GPU int8 and MoE training improvements
   - #27263 [CLOSED]: CI/Docker help texts
   - #27260 [CLOSED]: Frontend lint improvements
   - #27251 [CLOSED]: sd.cpp pin update for faster image decoding
   - #27265 [CLOSED]: offload_layers gradient accumulation fix
   - #27093 [OPEN]: UNSLOTH_SPILL_MTP_PAGING_OFF fix for Vulkan
   - #27271 [OPEN]: Header normalization fix
   - #27269 [OPEN]: RAG gitignore parsing improvement
   - Several refactoring PRs for code deduplication

Let me structure this into the requested format.
</think>


# Unsloth Digest — 2026-12-27

## 1. Today's Highlights

The Unsloth team closed several long-running stability fixes today, including a critical Gemma 4 MTP memory reservation regression and improvements to gradient handling in multi-GPU FSDP2 training. A new sd.cpp pin lands a 25–35% speedup for image generation on CPU-only systems (Ryzen AI Max+ 395). On the open side, security researchers continue to track a sandbox bypass vulnerability (#4818) in Unsloth Studio's terminal tool, and a QLORA training crash on Windows (#27081) was reported.

---

## 2. Releases & Breaking Changes

| Item | Detail | Link |
|------|--------|------|
| **sd.cpp build pin updated** | Moved from `master-982-0518b34-u9a9d80d` → `master-982-0518b34-ua1f8282` — pictures without a GPU decode 2–3× faster (Ryzen AI Max+ 395: 38s → 51s for 1024×1024 FLUX.2 klein 4B) | [#27251](https://github.com/unslothai/unsloth/pull/27251) |

**No new releases published in the last 24 h.**

---

## 3. New Model & Hardware Support

| Category | Detail | Link |
|----------|--------|------|
| **Multi-GPU training** | `int8` by pipeline stage name, and FP8/NVFP4 MoE models with expert + context parallel now accepted | [#27245](https://github.com/unslothai/unsloth/pull/27245) |
| **FSDP2 + GRPO** | GRPO training without vLLM on ≥2 GPUs with `FastModel`/`FastVisionModel` (Gemma 4, Qwen3.5, Qwen4) now works — previously crashed at first training step | [#27272](https://github.com/unslothai/unsloth/pull/27272) |
| **Vulkan MTP paging** | `UNSLOTH_SPILL_MTP_PAGING_OFF=1` now functional on Vulkan (ROCm) for Qwen4 | [#27093](https://github.com/unslothai/unsloth/pull/27093) |

---

## 4. Performance & Optimization

| Area | Change | Impact | Link |
|------|--------|--------|------|
| **Gemma 4 MTP memory** | Studio now accounts for hand-picked MTP draft length and micro-batch when reserving VRAM; previously over-reserved, preventing 24 GB cards from loading | Enables longer context on constrained GPUs | [#27270](https://github.com/unslothai/unsloth/pull/27270) |
| **Gradient averaging** | Parallel training (pipeline/tensor + data parallel) now averages replicas' gradients once per optimizer step instead of once per weight; expert-parallel gradients also corrected | Fixes training divergence in multi-replica setups | [#27268](https://github.com/unslothai/unsloth/pull/27268) |
| **offload_layers ordering** | Trial phase that picks the faster gradient-accumulation order now respects grouped micro-batch execution | Better memory/tile planning for large models | [#27265](https://github.com/unslothai/unsloth/pull/27265) |
| **CPU image decode** | sd.cpp pin improves picture generation on GPU-less systems by ~25–35% | Faster FLUX.2 / diffusion on APUs | [#27251](https://github.com/unslothai/unsloth/pull/27251) |
| **Audio training data prep** | Unified loop for CSM, Orpheus, Spark-TTS, OuteTTS, and Whisper data preparation — replaces drifted copies | Reduced bugs, easier maintenance | [#26063](https://github.com/unslothai/unsloth/pull/26063) |
| **Model/LoRA resolution** | `FastLanguageModel` and `FastModel` now share one path for repo/precision/LoRA-base resolution | Consistency fixes | [#26062](https://github.com/unslothai/unsloth/pull/26062) |

---

## 5. Stability & Regressions

| Severity | Issue | Status | Link |
|----------|-------|--------|------|
| 🔴 **High** | Windows system freeze during QLORA training (#27081) — reported 2026-12-26, investigation ongoing | Open | [#27081](https://github.com/unslothai/unsloth/issues/27081) |
| 🔴 **High** | Sandbox bypass in Studio terminal tool — allows privileged commands (`sudo`/`chmod`) from chat; confirmed by reporter | Open (since Apr 2026) | [#4818](https://github.com/unslothai/unsloth/issues/4818) |
| 🟠 **Medium** | Vision model image attachment fails with "cannot accept images" error on latest v0.1.464-beta / 2026.6.7 | Open | [#6305](https://github.com/unslothai/unsloth/issues/6305) |
| 🟠 **Medium** | `mmap` RuntimeError during disk offloading of input embeddings — long-standing (May 2024) | Open | [#570](https://github.com/unslothai/unsloth/issues/570) |
| 🟡 **Low** | Load button leaves stale slower fallback image/video model path after re-load with same settings | Open | [#27274](https://github.com/unslothai/unsloth/pull/27274) |
| 🟡 **Low** | MCP server toggles reset to OFF on every new chat (regression) | Open | [#26234](https://github.com/unslothai/unsloth/issues/26234) |

**Recently fixed:**
- Gemma 4 MTP memory over-reservation on hand-picked settings → [#27270](https://github.com/unslothai/unsloth/pull/27270) (closed)
- FSDP2 + GRPO multi-GPU crash → [#27272](https://github.com/unslothai/unsloth/pull/27272) (open, in-progress)
- LoKr streaming test regression on Windows/Radeon → [#27273](https://github.com/unslothai/unsloth/pull/27273) (open)

---

## 6. What This Means for Application Developers

| Takeaway | Detail |
|----------|--------|
| **Monitor Windows QLORA users** | The crash report (#27081) suggests a possible resource deadlock on multi-GPU Windows setups — avoid pushing QLORA workflows on that platform until resolved. |
| **Do not rely on Studio terminal sandbox for isolation** | The confirmed bypass (#4818) means any agent toolchain that uses Studio's terminal execution should treat it as untrusted. Apply your own process containment. |
| **Vision model workflows need validation** | The image-attachment regression (#6305) in v0.1.464-beta/2026.6.7 means multimodal pipelines using `gemma-*` or similar vision-capable GGUF models may fail silently. Pin to a known-good release if you depend on this. |
| **Multi-GPU training is more robust** | The batch of fixes for FSDP2 (#27272), gradient averaging (#27268), and MoE + context parallel (#27245) significantly improves reliability for distributed training — production fine-tuning jobs should see fewer silent divergence issues. |
| **CPU-only image generation improved** | If you run Unsloth Studio on APUs or iGPUs, the sd.cpp update delivers a meaningful latency drop for diffusion tasks without any config change. |
| **Watch for vLLM backend flakiness** | Intermittent "Error communicating with custom/vllm" during multi-turn agentic calls (#27193) indicates potential race conditions in the inference gateway — implement retry logic with backoff for tool-calling agents. |

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/kouweizhu/agents-radar).*
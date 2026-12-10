# AI Infrastructure Digest 2026-12-10

> Generated: 2026-12-10 10:42 UTC | Projects covered: 6

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## Cross-Project Comparison

<think>The user wants me to generate a cross-project comparison report based on the individual digest summaries I created for vLLM, SGLang, llama.cpp, Ollama, LiteLLM, and Unsloth. Let me synthesize the information across all projects into the requested format.

Let me compile the key data points:

**Ecosystem Overview:**
- Multiple active development streams across inference engines, local runtimes, and gateway layers
- vLLM, SGLang, and llama.cpp are the primary serving engines with different optimization focuses
- Ollama and Unsloth serve the local/fine-tuning layer


- LiteLLM provides the gateway/orchestration layer
- No new releases from vLLM, SGLang, Ollama, or Unsloth, though LiteLLM had a substantial release with four versions and Unsloth shipped a batch of training and inference fixes

**Activity Comparison:**
Now I'm looking at the project metrics—vLLM leads with 167 issues and 500 pull requests, SGLang has 65 issues with 500+ PRs and two closed RFCs, llama.cpp issued 65 commits but no releases, Ollama has 85 open issues and 500+ PRs with multiple releases, LiteLLM pushed four releases, and Unsloth has 8 issues and 500+ PRs.

**Model Support Race:**
Looking at which models each project supports, vLLM has the widest coverage including Kimi-K3, Qwen3.8-Flash-Next, DeepSeek-V4-Flash, GLM-5.3, and Muse Spark Open with partial AMD support. SGLang adds compressed-tensors W8A8 INT8 linear and MoE SiLU fusion, while llama.cpp focuses on Qwen4-exp and Inkling 2 with CUDA and Vulkan optimizations plus ROCm support. Ollama is working on Qwen4 35B-A3B-NVFP4 for Apple Silicon MLX, and LiteLLM recently added Sarvam support.

**Performance Frontier:**
On the optimization side, vLLM is pushing KV offload request-level promotions, KV checksums for PCP/DCP, and session-aware caching, while SGLang is refining scheduler behavior for ignore_eos requests and unified radix cache management. Llama.cpp is heavily optimizing MoE kernels across CUDA and Vulkan, implementing per-split host weight copies, and working on speculative decoding performance with CUDA graphs.

Ollama's MLX backend is tackling MoE experts, QSA attention, and PLE table staging, while LiteLLM is addressing O(n²) guardrail streaming and client disconnect cleanup. Unsloth is optimizing ROCm memory and layer offloading heuristics, plus Muon FSDP2.

**Layer Positioning:**
Now I'm mapping where each framework sits in the stack—vLLM and SGLang handle low-latency inference as primary serving engines, llama.cpp serves as the versatile inference engine across embedded and server scenarios, Ollama provides local inference as the primary runtime, and there's more to come on the architecture positioning.

LiteLLM operates as an LLM gateway and API proxy layer, while Unsloth handles fine-tuning and training across local and cloud setups.

**Trend Signals:**
Looking at the broader patterns emerging—speculative decoding is expanding across multiple engines, ROCm optimization is gaining traction especially on AMD's newer silicon, Rust frontend migrations are becoming standard practice, and there are active efforts to unify KV cache APIs and checkpoint management. The ecosystem is also moving toward comprehensive quantization support across INT8, NVFP4, MXFP4, FP8, and emerging formats like IQ4_XS, while MoE model optimization is becoming a shared priority.

Beyond quantization, there's a clear shift toward addressing scheduler correctness and memory management challenges, multi-modal architecture support through ViT and Vision Transformer integration, and increasing automation of deployment patterns with desired-state reconciliation and alert systems. The training and inference layers are also starting to converge, with fine-tuning frameworks gaining inference capabilities.

Now I'll structure this into a clean report format.
</think>


# AI Infrastructure Ecosystem — Cross-Project Digest
**Date: 2026-12-10**

---

## 1. Ecosystem Overview

The AI inference infrastructure layer is in a period of intense, parallel maturation across serving engines, local runtimes, and API gateways. vLLM and SGLang are converging on similar performance targets—prefill throughput, speculative decoding correctness, and multi-modal ViT support—but diverge on scheduling philosophy and AMD/ROCm investment. llama.cpp continues to serve as the definitive reference for quantization variety and portability across hardware backends, while simultaneously pushing CUDA graph correctness fixes for Blackwell-class hardware. Ollama and Unsloth occupy the developer-friendly, local/fine-tuning layer, with Ollama deepening its Apple Silicon MLX portfolio and Unsloth addressing ROCm memory management regressions. LiteLLM's gateway layer is absorbing the operational complexity of multi-provider deployments with fleet-wide reconciliation and spend alerting. Across all six projects, the common thread is **memory efficiency under long-context, multi-turn, and multi-user workloads**—the infrastructure bottleneck that is reshaping every layer of the stack.

---

## 2. Activity Comparison

| Project | Issues (Open) | PRs | Releases (24h) | Notable State |
|---------|:---:|:---:|:---:|---|
| **vLLM** | 167 | ~500 | 0 | Rust frontend nearing default; heavy RFC activity |
| **SGLang** | 65 | ~500 | 0 | SGLang 1.0 release tracker active; hardening phase |
| **llama.cpp** | 65 | ~500 | 0 | 10 commits; no formal release tag |
| **Ollama** | 85 | ~500 | 4 (v1.112.4, v1.113.1, v1.114.0-rc.1, v1.108.29 LTS) | MLX Qwen optimization sprint; blob verification fix |
| **LiteLLM** | — | — | 4 | Fleet reconciliation system landing; RC1 cutting edge |
| **Unsloth** | 8 | ~500 | 0 | Training/inference hybrid; ROCm memory fixes merged |

**Interpretation:** vLLM and SGLang are the highest-volume serving engines by issue density. LiteLLM and Ollama are the most actively versioned. llama.cpp ships via commit cadence rather than release tags. All projects maintain a large PR backlog, with the most critical work visible in the top-10 issues by comment volume.

---

## 3. Model Support Race

### Leaderboard by Architecture

| Model / Architecture | vLLM | SGLang | llama.cpp | Ollama | LiteLLM | Unsloth |
|---|---|---|---|---|---|---|
| **Qwen4 (3.8-Flash-Next / 35B-A3B)** | ✅ AMD gfx950 (MI355X) | ✅ | ✅ CUDA + Vulkan + MoE kernels | ✅ MLX (Metal kernels) | — | — |
| **Qwen3.5 / 3.6 (MoE)** | ✅ DCP + MTP bug | ✅ | ✅ | — | — | ✅ |
| **DeepSeek-V4-Flash** | ✅ FlashInfer workspace fix | — | — | — | — | — |
| **DeepSeek-V3 / V2** | ✅ | — | ✅ (QLoRA rank optional) | — | — | — |
| **Inkling 2** | — | — | ✅ CUDA RP bias + SYCL | — | — | — |
| **GLM-5.3 / GLM-4V** | ✅ | — | ✅ | — | — | — |
| **Muse Spark Open** | ✅ AMD gfx942 (PTPC-FP8) | — | — | — | — | — |
| **Kimi-K3** | ✅ (tool streaming fix) | — | — | — | — | — |
| **Mistral v11 tokenizers** | ✅ (tool-call ID fix) | — | — | — | — | — |
| **Nemotron 3 Puzzle 75B** | ✅ | ✅ (expert count fix) | — | — | — | — |
| **Gemma 4** | ✅ | — | ✅ | — | — | — |
| **Compressed-tensors W8A8 INT8** | — | ✅ (just merged) | — | — | — | — |
| **Compressed-tensors (general)** | — | ✅ | — | — | — | — |

### Key Observations

- **vLLM leads on breadth**, with active support tracks across AMD, NVIDIA, MoE, multi-modal ViT, and speculative decoding variants. Its 167 open issues reflect a wider surface area.
- **SGLang is closing the gap on quantization**, with compressed-tensors W8A8 INT8 support merging today—a capability vLLM does not yet have listed.
- **llama.cpp leads on hardware diversity**, with active Vulkan, CUDA, HIP, Metal, WebGPU, SYCL, and OpenVINO backends. Its Qwen4-exp support is the most complete across quantization formats.
- **Ollama leads on Apple Silicon**, with dedicated MLX Metal kernels for Qwen4 MoE expert routing, QSA attention, and MXFP8 projections that no other project matches.
- **LiteLLM leads on provider coverage**, with the Sarvam Qwen model added today and Vertex AI Partner Models on the roadmap.
- **Unsloth leads on fine-tuning + inference convergence**, being the only project with simultaneous training (Muon optimizer fixes) and inference (ROCm memory, layer offload) development.

---

## 4. Performance Frontier

The optimization landscape across projects reveals distinct but overlapping focus areas:

### KV Cache & Memory Management

| Project | Focus | Detail |
|---------|-------|--------|
| **vLLM** | KV offload, checksums, session-aware hints | Request-level promotions (#62702), PCP/DCP checksums (#72934), session-aware hints (#62702) |
| **SGLang** | Unified radix cache eviction order | SWA window reclaim last (#42840), `joint_lru` fallback warning (#57005) |
| **llama.cpp** | Per-split host weight copies | Separate host memory path per tensor split (#33256)—improves multi-GPU tensor parallelism |
| **Unsloth** | ROCm shared read-only mapping | Prevents anonymous memory growth in cgroup-capped containers (#22562) |

### Batching & Scheduling

| Project | Focus | Detail |
|---------|-------|--------|
| **vLLM** | Rust frontend, async scheduling | Rust frontend nearing default; async engine RFC (#68784) |
| **SGLang** | `ignore_eos` scheduler refactor | Crash fix + code consolidation (#56979); RMSNorm JIT row ordering (#56324) |
| **llama.cpp** | Speculative decoding CUDA graphs | sm_120 RTX 5090 workaround (`GGML_CUDA_DISABLE_GRAPHS=1`); MTP depth ≥2 illegal memory access (#33673) |

### Quantization

| Project | Focus | Detail |
|---------|-------|--------|
| **vLLM** | MXFP4 (AMD), NVFP4 (Nemotron), FP8 | UE8M0 exponent enforcement (#73352), ROCm prefill 20-30% TTFT improvement |
| **SGLang** | INT8 W8A8 compressed-tensors | Just merged (#56809); MoE SiLU + INT8 per-token RNE (#56951) |
| **llama.cpp** | IQ4_XS, Q4_0, FP8, MXFP8, NVFP4 | Vulkan GCN MMVQ fix (#34291), Q8_1 correction sum (#33425), CUDA K/V dequant shared across GQA heads (#34293) |
| **Unsloth** | GSQ-RCO (requested) | Hybrid quantization method from ISTA Labs requested (#22464) |

### Kernel / Backend Optimization

| Project | Focus | Detail |
|---------|-------|--------|
| **llama.cpp** | MoE expert routing | Registers-first topk_moe (#33170), SIGMOID→SCALE→hc_post fusion (#33710), gate+up+down+expert_sum fused (#33745) |
| **llama.cpp** | Vulkan GCN / Mali | 128×128 large tile i-quant/K-quant (#33784), bfloat16 ROPE/FILL/fusions (#34028) |
| **Ollama** | MLX Metal kernels | One-launch MoE routing (#20340), QSA sparse attention (#20342), PLE row staging via pread (#20343) |
| **SGLang** | Triton vs FlashInfer cutlass | Triton MoE remains 5-8× slower than FlashInfer on H100 TP8; default remains FlashInfer |
| **vLLM** | CUDA graph dispatch | Per-iteration dispatch mode + padding visibility (#73359); memset→fill kernel rewrite (#73350) |

### Distributed Serving

| Project | Focus | Detail |
|---------|-------|--------|
| **vLLM** | PD disaggregation | Roadmap tracked (#21703, closed); MooncakeConnector complexity under review |
| **SGLang** | Pipeline parallelism | Roadmap tracked (#11857, closed) |
| **llama.cpp** | Multi-GPU via GGML splits | Per-split host weight copies (#33256); MTP context pipeline parallelism disabled (#33767) saves 170 MiB/GPU |
| **LiteLLM** | Fleet desired-state reconciliation | Fleet-wide model/key/budget sync via control plane (#55606, #55616) |

---

## 5. Layer Positioning

```
┌─────────────────────────────────────────────────────┐
│                    LiteLLM                          │  ← Gateway / API Proxy
│        (Multi-provider routing, spend, auth)        │    (LLM gateway layer)
├─────────────────────────────────────────────────────┤
│        Ollama          │         Unsloth            │  ← Local Runtime + Fine-tuning
│  (Local inference,     │  (Fine-tuning + inference, │    (Developer-friendly
│   Docker/Desktop)      │   Muon optimizer, LTX)     │     local/cloud layer)
├─────────────────────────────────────────────────────┤
│        vLLM            │        SGLang              │  ← Inference Serving Engines
│  (Async engine,        │  (Radix cache, scheduler,  │    (High-throughput,
│   Rust frontend,       │   constrained decoding,    │     low-latency serving)
│   Mooncake P2P)        │   RL reproducibility)      │
├─────────────────────────────────────────────────────┤
│                  llama.cpp                          │  ← Portable Inference Engine
│  (Quantized inference, all backends,                │    (Versatile engine:
│   embedded, GGUF, GGML)                            │     server + desktop + mobile)
└─────────────────────────────────────────────────────┘
```

| Layer | Projects | Primary Buyer / User | Distinctive Value |
|-------|----------|----------------------|-------------------|
| **LLM Gateway** | LiteLLM | Platform engineers, API providers | Multi-provider routing, spend management, auth, fleet reconciliation |
| **Local Runtime + Fine-tuning** | Ollama, Unsloth | App developers, researchers, hobbyists | One-command local serving, fine-tuning with minimal setup |
| **High-throughput Serving** | vLLM, SGLang | MLaaS providers, enterprises, research clusters | Batched inference, speculative decoding, context parallelism, RL training support |
| **Portable Inference Engine** | llama.cpp | Embedded, edge, browser (WebGPU), mobile | GGUF format, widest hardware backends, no server dependency |

### Overlap Zones

- **Ollama ↔ llama.cpp**: Ollama delegates inference to llama.cpp for most GGUF models. Ollama's value is in packaging, model management, and the REST API layer.
- **vLLM ↔ SGLang**: Both target high-throughput serving. vLLM leads on Rust frontend and P2P KV (Mooncake). SGLang leads on constrained decoding UX and scheduler control. The gap is narrowing.
- **Unsloth ↔ llama.cpp**: Unsloth exports to GGUF, making llama.cpp the natural inference target for fine-tuned models. The ROCm memory fixes benefit both.

---

## 6. Trend Signals

### What Today's Activity Reveals

**1. Speculative Decoding is Production-Grade Across All Serving Engines**

MTP and DFlash/DFlash2 are now under active optimization on vLLM, SGLang, llama.cpp, and Ollama simultaneously. The focus has shifted from correctness (getting it working) to memory sizing correctness and kernel fusion. The vLLM bug on Qwen3.6-35B-A3B with DCP=2 + MTP (#72719) and llama.cpp's MTP depth ≥2 illegal memory access (#33673) suggest the memory sizing invariants are not yet fully understood across all hardware configurations.

> **Watch for:** Unified memory sizing APIs for speculative decoding in vLLM and SGLang. If you're running MTP/DFlash in production, expect config changes as these invariants are hardened.

**2. AMD ROCm Investment is Accelerating Across the Board**

vLLM's 20-30% TTFT improvement on Llama-3.1-405B across all quantization modes, SGLang's DSA kernel work on gfx950, llama.cpp's GDN prolog fusion on non-warp32 machines, and Unsloth's ROCm memory fixes all landed within the same 24-hour window. This is not coincidence—it reflects a coordinated ecosystem response to MI355X (gfx950) and Strix Halo (gfx1201) hitting production readiness.

> **Watch for:** AMD MI355X becoming a first-class citizen in all three serving engines. If your organization has AMD hardware, the software stack is now production-ready for most MoE workloads.

**3. The Rust Frontend Migration (vLLM) is Nearing Completion**

vLLM's Rust frontend (#68784) is nearing default status. This is significant because it restructures the async engine architecture and changes how scheduler callbacks interact with the LLM engine. Downstream projects that subclass or patch vLLM's engine internals will need to update.

> **Watch for:** A potential vLLM 0.6.0 or 0.7.0 release with the Rust frontend as default. Coordinate testing if you run custom vLLM extensions.

**4. KV Cache APIs are Converging but Fragmentation Remains**

All three serving engines (vLLM, SGLang, llama.cpp) are independently designing KV cache checkpoint/restoration APIs for hybrid Mamba+Transformer models. vLLM has `mamba-frontier-checkpoint`, SGLang has `--hybrid-cache-checkpoints-level 2`, and llama.cpp has its own state serialization. None are compatible with each other, and each has correctness gaps (e.g., SGLang's hybrid Mamba boundary issue #51901, Unsloth's auto-context regression #22358).

> **Watch for:** A potential convergence or standard format (possibly via GGUF's model architecture extension) as hybrid models (Mamba, RWKV, Hyena) become more common in fine-tuning outputs.

**5. Quantization Format Explosion is Creating Compatibility Gaps**

The proliferation of formats—IQ4_XS, MXFP4, NVFP4, FP8 UE8M0, W8A8 INT8, compressed-tensors, GSQ-RCO—is outpacing validation coverage. llama.cpp's IQ4_XS regression on gfx906 (#34142) and SGLang's FP8 KV cache scale being ignored for multiple model families (#48749) illustrate the testing debt. Each new format requires a full correctness validation matrix across hardware, batch size, and context length.

> **Watch for:** Formalized quantization validation suites and regression testing frameworks. Projects that invest in automated accuracy benchmarking for new formats will have a competitive edge in production reliability.

**6. Gateway Layer is Absorbing Fleet Operational Complexity**

LiteLLM's fleet-wide desired-state reconciliation (#55606, #55616) and organization spend alerts (#57745) signal that the gateway layer is evolving from a simple proxy to a control plane. This is a significant architectural shift: the gateway is no longer stateless routing—it now holds desired state and reconciles it against dataplane reality.

> **Watch for:** Gateway-as-control-plane patterns becoming standard. If you operate multi-team, multi-model deployments, budget reconciliation and model key management at the gateway layer will increasingly replace custom scripts.

**7. Fine-tuning and Inference Layers are Converging**

Unsloth's simultaneous work on Muon FSDP2 optimization, ROCm memory management, and inference server integration (#22564) reflects a broader trend: fine-tuning frameworks are expanding downward into inference serving, and inference engines are expanding upward into training support (vLLM's RL reproducibility work, SGLang's pipeline parallelism). The boundary between "training framework" and "inference engine" is dissolving at the tooling layer.

> **Watch for:** Unified training + serving toolchains from Unsloth, and inference-oriented features (batched gradient updates, LoRA serving) appearing in vLLM/SGLang.

---

## Quick Reference: Decision Matrix

| Need | Recommended Project | Reason |
|------|---------------------|--------|
| Highest throughput, production multi-user | **vLLM** or **SGLang** | Batched inference, context parallelism, speculative decoding |
| Maximum hardware portability | **llama.cpp** | 10+ backends, GGUF format, embedded/mobile/browser |
| Fastest local setup, developer ergonomics | **Ollama** | One-command, Desktop app, REST API |
| Fine-tuning with inference export | **Unsloth** | Muon optimizer, GGUF export, ROCm + CUDA + Metal |
| Multi-provider API gateway with spend control | **LiteLLM** | Fleet reconciliation, spend alerts, unified API |
| Apple Silicon with MoE models | **Ollama (MLX)** or **Unsloth (MLX)** | Dedicated Metal kernels, one-launch expert routing |
| AMD ROCm production serving | **vLLM** | Fastest ROCm prefill gains, widest MoE support |
| RTX 5090 / Blackwell CUDA graphs | **Wait on llama.cpp** | Active regression; use `GGML_CUDA_DISABLE_GRAPHS=1` |
| INT8 compressed-tensors serving | **SGLang** (just merged) | Only project with W8A8 support listed |
| Speculative decoding with ≥2 draft depth | **Avoid on CUDA/MTP** | vLLM #72719 and llama.cpp #33673 both active |

---

*Cross-project digest synthesized from GitHub metadata for vLLM, SGLang, llama.cpp, Ollama, LiteLLM, and Unsloth on 2026-12-10.*

---

## Per-Project Reports

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

<think>Let me analyze this GitHub data for vLLM and create a structured digest for 2026-12-10.

Key observations:
1. No releases in the last 24h
2. 167 issues, top issues involve:
   - Rust frontend feature parity (67 comments)
   - ViT Full CUDA Graph support (58 comments)
   - AMD Qwen3.8-Flash-Next performance (38 comments)
   - KV Offload request-level promotions (28 comments)
   - GrpcLlm feature completion (27 comments)
   - MooncakeConnector improvements (26 comments)
   - Session-Aware KV Cache hints (25 comments)
   - Various model development changes (23 comments)
   - Qwen3.6-35B-A3B with DCP + MTP bug (21 comments)

3. 500 PRs, notable ones:
   - Performance fix for Kimi-K3 tool response rescans
   - CUDA graph dispatch logging
   - LoRA alpha validation fix
   - KV checksums with PCP/DCP support
   - Mamba state support for KV checksums
   - ROCm prefill behavior fixes
   - Nemotron Shortcut NVFP4 speedup
   - DeepSeekV3 streaming tool-call fix
   - DeepSeek-V4-Flash FlashInfer workspace sizing
   - FP8 linear kernel UE8M0 requirement
   - Various bug fixes

Let me structure this into the requested format.
</think>


# vLLM Daily Digest — 2026-12-10

## 1. Today's Highlights

vLLM's activity centers on performance work across AMD ROCm and NVIDIA platforms, with significant RFC activity around KV cache management and multi-modal ViT support. A batch of bugfixes landed targeting tool-calling streaming, LoRA validation, and speculative decoding memory allocation. The Rust frontend migration continues toward becoming the default, while the MooncakeConnector architecture faces scrutiny for its growing complexity.

---

## 2. Releases & Breaking Changes

| Item | Details | Link |
|------|---------|------|
| **No new releases** | No tagged releases in the last 24 hours | — |

---

## 3. New Model & Hardware Support

| Model / Hardware | Status | Notes |
|-----------------|--------|-------|
| **Kimi-K3** | Active optimization | Tool response rescans being addressed ([#73360](https://github.com/vllm-project/vllm/pull/73360)) |
| **Qwen3.8-Flash-Next** (AMD gfx950/MI355X) | Performance optimization track | MXFP4 MoE with QuerySparse Attention ([#59575](https://github.com/vllm-project/vllm/issues/59575)) |
| **DeepSeek-V4-Flash** (SM120/SM121) | Bugfix in progress | FlashInfer workspace sizing for split-K decode ([#72901](https://github.com/vllm-project/vllm/pull/72901)) |
| **GLM-5.3** | Performance work | Based on `glm_moe_dsa` architecture, optimization PRs pending ([#57406](https://github.com/vllm-project/vllm/issues/57406)) |
| **Muse Spark Open** (AMD gfx942) | Performance optimization | PTPC-FP8 quantization path ([#64018](https://github.com/vllm-project/vllm/issues/64018)) |
| **Mistral v11 tokenizers** (Small 3.2, Magistral, Devstral) | Bugfix landed | Tool-call ID parsing fix ([#73355](https://github.com/vllm-project/vllm/pull/73355)) |

---

## 4. Performance & Optimization

### Landed / Merged

| PR | Area | Impact |
|----|------|--------|
| [#73334](https://github.com/vllm-project/vllm/pull/73334), [#73323](https://github.com/vllm-project/vllm/pull/73323), [#73169](https://github.com/vllm-project/vllm/pull/73169) | **ROCm prefill behavior** | ~20% TTFT improvement (MXFP4), ~25% (FP8), ~30% (BF16) on Llama-3.1-405B |
| [#73360](https://github.com/vllm-project/vllm/pull/73360) | **Kimi-K3 tool streaming** | Skips redundant response rescans after opening tools channel |
| [#73359](https://github.com/vllm-project/vllm/pull/73359) | **CUDA graph dispatch logging** | Enables per-iteration dispatch mode and padding visibility |
| [#73352](https://github.com/vllm-project/vllm/pull/73352) | **FP8 linear kernel** | Enforces UE8M0 weight scale exponents for DeepGEMM-Ascend compatibility |
| [#73350](https://github.com/vllm-project/vllm/pull/73350) | **CUDA Graph memset rewrite** | Rewrites small memset nodes into fill kernels (PyTorch ≥2.17) |
| [#72056](https://github.com/vllm-project/vllm/pull/72056) | **Nemotron Shortcut NVFP4** | Speeds up NVFP4 aggregated serving by eliminating redundant K/V copies |

### In Progress (Open PRs / RFCs)

| Issue/PR | Area | Description |
|----------|------|-------------|
| [#38175](https://github.com/vllm-project/vllm/issues/38175) | **ViT Full CUDA Graph** | RFC tracker for Vision Transformer CUDA graph support (Qwen3-VL, GLM-V, Kimi K2.5) |
| [#59575](https://github.com/vllm-project/vllm/issues/59575) | **AMD gfx950 MI355X** | Qwen3.8-Flash-Next optimization: GatedDeltaNet, QuerySparse Attention, MXFP4 MoE |
| [#64018](https://github.com/vllm-project/vllm/issues/64018) | **AMD gfx942 Muse Spark** | PTPC-FP8 performance uplift tracking |
| [#57406](https://github.com/vllm-project/vllm/issues/57406) | **GLM-5.3** | Continued optimization work on `glm_moe_dsa` architecture |
| [#66881](https://github.com/vllm-project/vllm/pull/66881) | **Mamba hybrid prefix caching** | Exact-end checkpoints + GreedyDual-Size eviction for hybrid models |
| [#72934](https://github.com/vllm-project/vllm/pull/72934) | **KV checksums PCP/DCP** | Adds prefill and decode context parallelism support to KV checksums |
| [#72933](https://github.com/vllm-project/vllm/pull/72933) | **Mamba state checksums** | Extends KV checksum verification to Mamba state groups |

---

## 5. Stability & Regressions

### Critical Bugs

| Issue | Severity | Model/Config | Status | Fix PR |
|-------|----------|--------------|--------|--------|
| [#72719](https://github.com/vllm-project/vllm/issues/72719) | **High** | Qwen3.6-35B-A3B, DCP=2 + MTP speculative decoding | Open | None yet |
| [#68184](https://github.com/vllm-project/vllm/issues/68184) | **High** | Extensible KV cache: 4B models fail to start at 4096 context on 8GB GPUs | Open | None yet |
| [#71937](https://github.com/vllm-project/vllm/issues/71937) | **High** | Spec decode OOM: adaptive verification profile not measured during KV sizing | Fix PR [#71997](https://github.com/vllm-project/vllm/pull/71997) pending | [#71997](https://github.com/vllm-project/vllm/pull/71997) |

### Moderate Bugs

| Issue | Severity | Description | Fix |
|-------|----------|-------------|-----|
| [#73220](https://github.com/vllm-project/vllm/issues/73220) | Medium | LoRA `lora_alpha` / `alpha_pattern` validation missing | Fix PR [#73358](https://github.com/vllm-project/vllm/pull/73358) |
| [#73354](https://github.com/vllm-project/vllm/issues/73354) | Medium | Mistral v11 tool-call ID in parsed names | Fix PR [#73355](https://github.com/vllm-project/vllm/pull/73355) |
| [#72495](https://github.com/vllm-project/vllm/pull/72495) | Medium | DeepSeekV3 streaming tool-call args truncated when closing tag spans multi-token delta | Fix PR [#72901](https://github.com/vllm-project/vllm/pull/72901) |
| [#39392](https://github.com/vllm-project/vllm/issues/39392) | Medium | Gemma4 tool-call parser produces `<pad>` tokens under concurrent requests | Open |
| [#72901](https://github.com/vllm-project/vllm/pull/72901) | Medium | DeepSeek-V4-Flash FlashInfer workspace insufficient at 1M context on SM120 | Fix PR open |

### Known Regressions / Stale Issues

| Issue | Age | Summary |
|-------|-----|---------|
| [#42770](https://github.com/vllm-project/vllm/issues/42770) | Closed RFC | Changes in vLLM Model Development — architectural refactoring proposal |
| [#42505](https://github.com/vllm-project/vllm/issues/42505) | Stale | DFlash slower than baseline at concurrency >8 on Qwen3.5-35B-A3B |

---

## 6. What This Means for Application Developers

### Actionable Takeaways

1. **Tool-calling reliability improving**: Multiple streaming tool-call bugs are being addressed (DeepSeekV3, Mistral v11, Gemma4 concurrent requests). If you're using structured output with tool calls, expect fixes to land soon.

2. **ROCm users: upgrade when available**: The prefill behavior fixes deliver 20–30% TTFT improvements on Llama-3.1-405B across all quantization modes. Track [#73334](https://github.com/vllm-project/vllm/pull/73334).

3. **Speculative decoding memory sizing**: If using DFlash or MTP with large context lengths, watch [#71997](https://github.com/vllm-project/vllm/pull/71997) — the current KV cache sizing underestimates memory needs for adaptive verification.

4. **Rust frontend approaching default**: The Rust frontend ([#68784](https://github.com/vllm-project/vllm/issues/68784)) is nearing default status for `vllm serve`. If you rely on Python-specific behavior, test with `VLLM_USE_RUST_FRONTEND=1`.

5. **AMD platform CI gaps**: A vendor verifier CI for AMD/Kimi accuracy testing is being requested ([#66699](https://github.com/vllm-project/vllm/issues/66699)). If deploying on ROCm, consider contributing test cases.

6. **MooncakeConnector complexity**: The P2P KV connector is approaching 5,500 lines ([#62243](https://github.com/vllm-project/vllm/issues/62243)). A modular refactor is in RFC. If you're extending KV transfer, coordinate with maintainers to avoid conflicts.

### Feature Flags to Watch

| Flag | Purpose | Status |
|------|---------|--------|
| `VLLM_USE_RUST_FRONTEND=1` | Rust-based API server | Nearing default |
| `VLLM_BATCH_INVARIANT=1` | RL reproducible inference | Active development ([#70948](https://github.com/vllm-project/vllm/issues/70948)) |
| `--mamba-frontier-checkpoint` | Hybrid model Mamba state checkpointing | Off by default, PR [#66881](https://github.com/vllm-project/vllm/pull/66881) |

---

*Digest generated from vllm-project/vllm activity on 2026-12-10. Data source: GitHub issue/PR metadata.*

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

<think>Let me analyze the GitHub data for SGLang and create a structured digest for 2026-12-10.

Looking at the data:

**Latest Releases**: None in last 24h

**Latest Issues** (top by comment count):
1. #26340 - CUDA Coredump Tracker (428 comments) - ongoing CI tracking
2. #42752 - CI Flaky tests tracker (350 comments)
3. #21302 - AITER-Upgrade PR readiness (49 comments)
4. #39499 - dLLM Serving roadmap (33 comments)
5. #50045 - SGLang 1.0 Release Tracker (29 comments)
6. #53203 - Diffusion Physical AI roadmap (27 comments)
7. #11857 - Pipeline parallelism roadmap (20 comments) - CLOSED
8. #17050 - CI Test Failures tracker (16 comments)
9. #55024 - sgl-router gateway loopback mode (10 comments)
10. #21703 - PD Disaggregation roadmap (10 comments) - CLOSED

**Latest PRs** (top by recency):
- #56979 - scheduler refactor for ignore_eos requests
- #57005 - mem_cache warning for joint_lru fallback
- #57006 - MXFP4 buffer padding fix
- #56951 - MoE SiLU fusion with INT8 quantization
- #56809 - compressed-tensors W8A8 INT8 linear support
- #57004 - MoE finalize push plane fix
- #57003 - documentation fixes
- #57002 - nemotron_h expert count fix
- #56837 - grpc proto version reporting
- #54472 - KV cache events over gRPC
- #45249 - health services for each DP rank
- #56324 - rmsnorm fix for token-count schedules
- #56825 - related to #57005
- #51067 - spec EAGLE post-verify graph pool


- #51054 - compact verify support optimization

Several PRs are actively addressing critical infrastructure improvements. The team is focusing on core system enhancements, including advanced quantization techniques, memory management refinements, and robust error handling mechanisms. Key initiatives involve optimizing expert routing, implementing more efficient caching strategies, and strengthening the system's overall reliability across different computational backends.

The current work demonstrates a systematic approach to resolving complex technical challenges in distributed AI model serving, with particular emphasis on performance optimization, memory efficiency, and fault tolerance.
</think>


# SGLang Digest — 2026-12-10

## 1. Today's Highlights

SGLang's development momentum continues with significant infrastructure work landing across scheduling, quantization, and kernel optimization. The team is actively addressing scheduler correctness for `ignore_eos` requests (PR #56979), extending MoE INT8 quantization support (PRs #56951, #56809), and refining memory management in the unified radix cache (PR #57005). Meanwhile, the SGLang 1.0 release tracker (#50045) signals that hardening work is ramping up as the project moves toward a stability-focused milestone.

---

## 2. Releases & Breaking Changes

No new releases in the last 24 hours. The **SGLang 1.0 Release Tracker** (#50045) remains active, emphasizing:

- Hardening existing functionality
- Replacing silent configuration changes with explicit errors
- Defining a compatibility policy for the 1.x series
- Potential upgrade changes from 0.5.x

**Action item**: If you run pre-1.0 versions, monitor this tracker for upgrade notes. ([#50045](https://github.com/sgl-project/sglang/issues/50045))

---

## 3. New Model & Hardware Support

| Area | Details |
|------|---------|
| **Quantization** | **Compressed-tensors W8A8 INT8 linear** support merged (PR #56809) — enables INT8 inference for compatible checkpoints |
| **MoE Quantization** | **SiLU-and-mul fusion with per-token RNE INT8 quantization** for SAIL MoE (PR #56951) |
| **Model Fix** | `nvidia/NVIDIA-Nemotron-Labs-3-Puzzle-75B-A9B` checkpoints (FP8/NVFP4/BF16) now read expert count correctly — was failing on default launch (PR #57002) |
| **NPU Roadmap** | Day-0 support tracking for **Qwen4-35B-A3B** on Ascend 950 & 910B (#55298) |

No regressions in CUDA/HIP Metal/CPU support reported today.

---

## 4. Performance & Optimization

| PR | Area | Description |
|----|------|-------------|
| #56979 | Scheduler | **Refactored `ignore_eos` admission path** — eliminated scheduler crash from missed rules (fixes #56937); consolidated duplicate code from #1339 |
| #56324 | RMSNorm JIT | **Reduced rows in consistent fp32 order** across decode/prefill token-count schedules (fixes #56201) |
| #57005 | Unified Radix Cache | **Warning for `joint_lru` fallback** on trees with multiple windows (fixes #56825) |
| #42840 | Memory Cache | **Reclaim SWA window last in unified eviction** — prevents idle conversations from evicting busy windows prematurely |
| #51067 | Speculative Decoding | **Presize EAGLE post-verify graph pool** for largest batch size |
| #51054 | Spec Verify | **Two split-row launches for compact verify top-p bound** — optimization split from reverted #50156 |
| #47276 | AMD DSA | **Faster fused indexer logits and top-k for MTP verify rows** on gfx950 |

**Quantization performance note**: Triton MoE remains 5–8× slower than `flashinfer_cutlass` for Nemotron 3 Nano FP8 at TP8 on H100 (#51626) — default users are unaffected as `flashinfer_cutlass` is the default on Hopper.

---

## 5. Stability & Regressions

Ranked by severity:

### Critical (Server-killing bugs)

| Issue | Description | Status |
|-------|-------------|--------|
| [#56751](https://github.com/sgl-project/sglang/issues/56751) | **CUDA illegal memory access** in `causal_conv1d_fn` (GDN prefill, breakable CUDA graph) with Qwen3.6-35B-A3B, TP2 + DP attention + EP2 + NEXTN speculative decoding — 4 of 18 launches | Open |
| [#56249](https://github.com/sgl-project/sglang/issues/56249) | **`/v1/completions` with `echo=true, logprobs=N`** on ~2.9K-token prompt OOMs in input-logprob chunk, kills entire server | Open |
| [#42508](https://github.com/sgl-project/sglang/issues/42508) | **Scheduler aborts with `double free or corruption`** in idle-loop invariant check (`session_held_tokens` walk) — server hangs permanently | Open |

### Moderate (Correctness/quality issues)

| Issue | Description | Status |
|-------|-------------|--------|
| [#51901](https://github.com/sgl-project/sglang/issues/51901) | **Hybrid models at `--hybrid-cache-checkpoints-level 2`**: identical repeat restores 0 tokens when previous decode crossed Mamba tracking boundary | Open |
| [#48749](https://github.com/sgl-project/sglang/issues/48749) | **FP8 KV-cache scales ignored** — attention built without quant_config for GLM-4.5, Llama 4, Qwen3-MoE, GPT-OSS, HunYuan, HY3, K-EXAONE, LFM2 | Open |
| [#43413](https://github.com/sgl-project/sglang/issues/43413) | **`--enable-deterministic-inference` doesn't make hybrid Mamba2 models batch-invariant** | Closed (inactive) |

### Low (Infrastructure/CI)

| Issue | Description | Status |
|-------|-------------|--------|
| [#17050](https://github.com/sgl-project/sglang/issues/17050) | **CI tracker**: 2 broken, 9 flaky, 921 recently fixed | Ongoing |
| #26340 | CUDA coredump tracker — auto-collected events from PR testing | Ongoing |

---

## 6. What This Means for Application Developers

**1. Scheduler reliability is improving — but watch `ignore_eos` paths.**
PR #56979 consolidates scheduler logic and fixes a crash that could hit production workloads using `ignore_eos` requests. If you're on an older build with `ignore_eos`, upgrade once this PR merges.

**2. New INT8 quantization path enables better throughput on compatible hardware.**
Compressed-tensors W8A8 support (PR #56809) and SAIL MoE INT8 fusion (PR #56951) expand quantization options. Validate accuracy on your specific checkpoint before switching.

**3. Memory issues remain the top stability risk.**
Three separate server-crash bugs involve memory access violations or OOM conditions. If you serve long prompts with `echo`/`logprobs` or use hybrid Mamba architectures, monitor for the fixes or consider workarounds (e.g., splitting requests, limiting logprobs).

**4. AMD ROCm users: DSA kernel work is ongoing.**
Performance improvements for gfx950 (PR #47276) target MTP verification kernels. If you run speculative decoding on AMD hardware, this PR will be worth testing.

**5. Plan for SGLang 1.0.**
The release tracker signals breaking changes from 0.5.x. Start auditing your launch scripts and configuration for silent behavior that may become explicit errors.

---

*Data sourced from github.com/sgl-project/sglang at 2026-12-10.*

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

<think>Let me analyze the provided GitHub data for llama.cpp and generate a structured digest for 2026-12-10.

Key data points to extract:

**Releases/Commits (last 24h):**
- b13141: ggml - use separate host weight copy for each split (#33256)
- b13132: ggml-hrx - transpile kernels to .loomb at build time (#33754)
- b13129: CUDA - fuse Inkling 2 relative-position bias (#33726)
- b13122: vulkan - fuse qwen4exp's SIGMOID -> SCALE -> hc_post chain (#33710)
- b13121: vulkan - use large tile for i-quant and K-quant matmul on GCN (#33784)
- b13120: vulkan - optimize expert selection in topk_moe (#33170)
- b13115: CUDA/HIP - support gdn prolog fusion on non-warp32 machines (#34076)
- b13111: model - fix fused QKV support in qwen4exp (#33853)
- b13107: vulkan - dequantize once per row in mul_mat_vec; prefer dequant path over MMVQ on Mali (#33704)
- b13105: common - return freed state blobs to system on Apple platforms (#34106)

**Latest Issues (65 total, showing top 30 by comment count):**

High priority/interesting issues:
1. #14909 - Feature Request: Implement missing ops from backends (63 comments)
2. #30010 - Eval bug: decode() failed: vk::Queue::submit: ErrorDeviceLost (26 comments)
3. #23268 - Eval bug: Speculative Decoding intermittent timeout (22 comments)
4. #27330 - Eval bug: CUDA graphs hang GPU on RTX 5090 Laptop / sm_120 (15 comments) - CRITICAL


5. #32910 - Eval bug: Inkling-2-Mini: ~7.2-7.8 GB CUDA0 compute buffer (13 comments)
6. #33673 - CUDA illegal memory access with draft-mtp depth >= 2 on Qwen4-35B-A3B (11 comments)
7. #30698 - Regression: Gemma 4 with --mmproj and MTP aborts (9 comments)
8. #34142 - Vulkan integer dot product halves IQ4_XS output on gfx906 (7 comments)

I notice several critical performance and compatibility issues emerging across different hardware platforms. The CUDA and Vulkan backends are experiencing significant challenges with specific model architectures and GPU configurations. Memory management, compute buffer allocation, and decoding errors appear to be the primary concerns across multiple hardware generations.

The Vulkan backend's integer dot product problem on older GPU architectures like gfx906 suggests potential precision and quantization challenges. CUDA memory access violations and compute buffer miscalculations indicate underlying complexity in multi-backend model support.

New feature developments reveal substantial infrastructure modernization, including kernel transpilation, model architecture support, and performance optimizations for specialized AI model architectures like Qwen4 and DeepSeek. Graphics processing improvements span kernel tiling strategies, relative-position bias fusion, and novel quantization approaches targeting different GPU generations.

Performance optimizations target critical inference bottlenecks through intelligent memory management, including host memory path refinements and state blob release mechanisms, particularly on Apple platforms.

Emerging hardware and model support focuses on expanding quantization capabilities for AMD and Mali GPU architectures, with ongoing implementation of sparse attention mechanisms for advanced models like Qwen4.

High-impact stability and performance challenges include GPU channel hanging on RTX 5090, decode failures across multiple hardware platforms, and critical Vulkan and CUDA memory access issues that could compromise computational reliability.

The latest infrastructure improvements demonstrate targeted backend refinements, with WebGPU multi-adapter support and specialized kernel optimizations for complex model architectures like MoE and Qwen4.

Performance gains are significant: expert selection and memory reduction strategies have been implemented, with specific focus on high-end GPU configurations and large model inference optimization.
</think>


# llama.cpp Digest — 2026-12-10

## 1. Today's Highlights

The project continues intensive work on **Qwen4-exp (Qwen4)** support with fused QKV fixes, MoE kernel fusions, and SIGMOID→SCALE→hc_post chain optimizations landing across CUDA and Vulkan backends. A major architectural change introduces **per-split host weight copies** in GGML for better multi-GPU tensor parallelism, while **ROCm/HIP** gains GDN prolog fusion for non-warp32 machines. On the stability front, a critical CUDA graphs hang on **RTX 5090 / sm_120** is being tracked with a confirmed workaround.

---

## 2. Releases & Breaking Changes

No formal version bumps or migration notes in the last 24 hours. The following are notable internal changes:

| Commit | Change | Impact |
|--------|--------|--------|
| `b13141` | GGML: per-split host weight copies (#33256) | Changes memory layout for multi-device inference; may affect custom backends |
| `b13105` | common: return freed state blobs to system on Apple (#34106) | Reduces ~3 GB RAM bloat during long agent loads with prompt cache |
| `b13132` | GGML-HRX: transpile kernels to `.loomb` at build time (#33754) | Build-time tooling change; no runtime API impact |

**Website:** https://llama.app  
**Attestations:** https://github.com/ggml-org/llama.cpp/attestations/78866858

---

## 3. New Model & Hardware Support

### Hardware Enablement
- **AMD GCN (Polaris/RX 580):** Vulkan backend now uses MMVQ (multi-matrix vector quantization) kernels for 4×8 bit packed integer dot products, which are faster than the dequant mat-vec path on this architecture. PR #34291 — https://github.com/ggml-org/llama.cpp/pull/34291
- **Mali (G720):** Vulkan now prefers dequantized `mul_mat_vec` over MMVQ; MMVQ is slower on this GPU. PR #33704 — https://github.com/ggml-org/llama.cpp/pull/33704
- **ROCm / RDNA3:** HIP flash attention now supports head size 256 with GQA 8 on RDNA3 (ROCm 7.2.1), though a NaN/wrong values issue is reported (#34186). GDN prolog fusion is enabled on non-warp32 AMD hardware. Commit `b13115`.
- **Intel Arc Alchemist (Xe1):** Cooperative matrices (`coopmat`) are now enabled on Mesa, after fixing register spills and thread ID calculation issues. PR #32706 (merged) — https://github.com/ggml-org/llama.cpp/pull/32706
- **WebGPU multi-GPU:** All compatible adapters are now exposed as separate `WebGPU0`, `WebGPU1`, … devices. PR #34298 — https://github.com/ggml-org/llama.cpp/pull/34298

### Model & Architecture Support
- **Qwen4-exp:** Fused QKV support with strided views (#33853); SIGMOID→SCALE→hc_post fusion on Vulkan (#33710); expert selection optimization in `topk_moe` (#33170); gate+up and down+expert_sum fused MoE kernels on Vulkan (#33745).
- **DeepSeek-V2/V3:** Query LoRA rank is now optional (#34296); PR #34296 — https://github.com/ggml-org/llama.cpp/pull/34296
- **Inkling 2:** CUDA fused relative-position bias (#33726); SYCL support for compact indexed attention bias tracked in #32757.
- **Kolibri model renamed to Bienenelfe** for legal reasons (#34301); backward-compatible with old `LLM_ARCH_KOLIBRI1`.

---

## 4. Performance & Optimization

### Landed / Merged (last 24h)

| Area | Optimization | Metric / Detail |
|------|-------------|-----------------|
| **Vulkan MoE** | Expert selection kept in registers (#33170) | Removes loop non-unrolling bottleneck for non-power-of-two expert counts |
| **Vulkan GCN** | 128×128 large tile for i-quant/K-quant matmul (#33784) | halves shared memory traffic per MAC; up to 16× improvement (per commit description) |
| **Vulkan Qwen4-exp** | SIGMOID→SCALE→hc_post fusion (#33710) | Streamlines the 2·sigmoid(inject) + delta-net pattern |
| **Vulkan Flash Attention** | Q4_0 KV cache dequant+transpose fast path (#30738, merged) | Major speedup on Tahiti/GCN1 (D700) |
| **Vulkan SWA** | Round-robin split-K for sliding-window attention (#32585, merged) | Reduces idle workgroups and repeated mask loads |
| **Vulkan bfloat16** | ROPE, FILL, and fusions support (#34028, merged) | Enables bfloat16 activation paths |
| **CUDA Flash Attention** | K/V dequantization shared across GQA heads (#34293) | One K/V row loaded once per block instead of once per Q head in single-token decode |
| **CUDA Flash Attention** | Q8_1 correction sum fix (#33425) | Corrects arithmetic error between quantized and original query sums |
| **CUDA Inkling 2** | Relative-position bias fusion (#33726) | Single fused kernel for RP bias |
| **Apple platforms** | Freed state blobs returned to system (#34106) | ~3 GB RAM saved during long prompt-cache/checkpoint sessions |
| **MTP draft context** | Pipeline parallelism disabled (#33767) | ~170 MiB freed per GPU on 2-GPU layer-sliced setups |
| **AMD Vulkan allreduce** | Private host memory path (#34027, merged) | Fixes AMD allreduce slowdown by removing imported host memory |

### In Progress (Open PRs)

- **Vulkan MoE fused kernels** — gate+up (GLU) and down+expert_sum (#33745): one subgroup per row, 4 rows per expert.
- **CPU flash attention** — quantized and asymmetric KV in tiled path (#33664): removes scalar fallback for prefill.
- **SYCL XMX dense enablement** — online dequantization for Intel Xe2 (#32750): 4th of 4-part series.

---

## 5. Stability & Regressions

### 🔴 Critical / High Severity

| Issue | Backend | Description | Workaround |
|-------|---------|-------------|------------|
| **#27330** | CUDA | CUDA graphs hang GPU channel on RTX 5090 (sm_120); RC watchdog + Xid 8 errors | `GGML_CUDA_DISABLE_GRAPHS=1` |
| **#30010** | Vulkan | `decode() failed: vk::Queue::submit: ErrorDeviceLost` on RX 7900 XTX | None reported |
| **#33673** | CUDA | Illegal memory access with draft-MTP depth ≥ 2 on Qwen4-35B-A3B; affects MTP replay path | Avoid MTP depth ≥ 2 with qwen4exp |
| **#30698** | HIP | Gemma 4 with `--mmproj` and MTP aborts with `GGML_ASSERT(ubatch->embd_state)` | Use `--mmproj` without MTP on AMD |
| **#31711** | CUDA | Decode fragmentation with non-unified KV and 32 variable-length requests | None reported |

### 🟡 Medium Severity

| Issue | Backend | Description |
|-------|---------|-------------|
| **#34142** | Vulkan (gfx906) | Integer dot product halves IQ4_XS MUL_MAT_ID output; Q5_K unaffected |
| **#34251** | Vulkan (gfx1201) | Qwen4-35B-A3B outputs only "/" for any image-containing request |
| **#34186** | HIP (RDNA3) | Flash attention gives NaN/wrong values for head size 256 with GQA 8 |
| **#34033** | Vulkan (RX 580) | Regression: command submission failure due to increased memory usage |
| **#33854** | Metal (M1) | granite-4.0-1b produces garbage tokens for prompts ≥ 24 tokens on GPU |
| **#33979** | Vulkan (gfx1151) | 1M context hits 4 GiB k-pool gather allocation limit |

### Notable Fixes Merged
- **#34027** (Vulkan): AMD allreduce slowdown fixed — removes `sync_fd` path on AMD.
- **#32706** (Vulkan): Intel Arc Alchemist coopmat now enabled after register spill fixes.
- **#30738** (Vulkan): Q4_0 KV cache fast path for flash attention.
- **#32585** (Vulkan): Sliding-window attention split-K balance.
- **#34028** (Vulkan): bfloat16 support for ROPE, FILL, and fusions.

---

## 6. What This Means for Application Developers

**1. RTX 5090 users: disable CUDA graphs for now.** If you are running speculative decoding or continuous batching on an RTX 5090 Laptop, set `GGML_CUDA_DISABLE_GRAPHS=1` to avoid channel hangs. The maintainers are aware and this is tracked in #27330.

**2. Qwen4-exp is maturing rapidly.** The fused QKV, MoE kernel, and SIGMOID→SCALE→hc_post optimizations landed this cycle make it the most actively optimized new architecture. If you are running Qwen4-35B-A3B (MoE), expect meaningful throughput gains on both CUDA and Vulkan with the next build. However, avoid MTP depth ≥ 2 on CUDA due to illegal memory access (#33673).

**3. Memory behavior on Apple has changed.** With #34106, freed state blobs are now returned to the system on macOS/iOS. If you were working around the ~3 GB prompt-cache bloat with `--cache-ram` tuning, re-evaluate your settings — the pressure profile will be lower.

**4. Vulkan on AMD GCN (Polaris) is faster for quantized models.** The MMVQ path is now re-enabled for 4×8 bit quantized mat-vec on GCN, which was previously using the slower dequant shader. RX 580 users should see improvement.

**5. SYCL + Intel Arc Pro B70 users: be cautious with long prompts.** #34272 reports an MKL fallback abort on 14k+ prompts when `GGML_SYCL_FA_ONEDNN_MAX_KV > 0`. Until this is fixed, monitor prompt lengths on Xe2 hardware.

**6. WebGPU multi-GPU is now a first-class option.** Systems with integrated + discrete GPUs (e.g., laptops) can now target specific adapters via `WebGPU0`, `WebGPU1`, etc. (#34298). If you are building a browser-based inference UI, this unlocks device selection.

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

<think>Let me analyze the GitHub data for Ollama on 2026-12-10 and create a structured digest.

**Today's Highlights:**
- Several PRs landed around MLX runner optimizations for Qwen4/3.8 (Metal kernels, MoE experts, flash attention, batching)
- New PR to verify model blobs before loading (security/correctness fix)
- Parser updates for DRAFT Modelfile instruction
- Bug reports around scheduling on AMD Strix Halo, speculative decoding on Windows+ROCm, and MLX crashes on Apple Silicon

Let me structure this properly.

Key items to highlight:
1. **MLX Runner Work** - Multiple PRs (#20339, #20340, #20342, #20343, #20296) from dhiltgen on Qwen4/3.8 optimizations
2. **Model Blob Verification** - PR #20350 addresses issue #20349 about loading corrupted blobs silently
3. **DRAFT Instruction** - PR #20352 enables model references for DRAFT in Modelfiles
4. **Scheduler Issues** - Issue #20114 about VRAM over-provisioning, #20334 about AMD Strix Halo scheduling
5. **Bug Reports** - Various crashes and correctness issues

Let me organize this into the requested format.
</think>


# Ollama Digest — 2026-12-10

## 1. Today's Highlights

Ollama's MLX backend received substantial investment today, with five related PRs from **dhiltgen** landing to optimize Qwen4 and Qwen3.8 serving on Apple Silicon—covering MoE expert kernels, flash attention, MXFP8 projections, and batched DFlash2 verification. On the correctness front, a new PR addresses a long-standing gap where model blobs are never verified at load time, meaning a corrupted blob silently produces wrong outputs; the fix carries a dedicated test. The DRAFT Modelfile instruction also gained support for model references (e.g., `hf.co/...`), resolving an inconsistency with how FROM handles remote models.

---

## 2. Releases & Breaking Changes

- **No new releases** in the last 24 hours.

| Change | Detail | PR / Issue |
|---|---|---|
| `DRAFT` instruction now accepts model references | Previously only local GGUF paths worked; `hf.co/...` URIs now resolve correctly during `ollama create`. | [#20352](https://github.com/ollama/ollama/pull/20352) |
| Manifest digest validation moved to parse time | Previously validated only at filesystem-write time; now caught earlier in the call stack. | [#16181](https://github.com/ollama/ollama/pull/16181) (closed) |
| `hf.co` realm now redirects to `huggingface.co` | Fixes `ollama pull hf.co/...` failing with realm host mismatch. | [#16180](https://github.com/ollama/ollama/pull/16180) (closed) |
| `ollama launch nodecode` integration | Adds first-class launch support for the Nodecode Common Lisp coding agent. | [#20351](https://github.com/ollama/ollama/pull/20351) |

---

## 3. New Model & Hardware Support

| Area | Change | PR / Issue |
|---|---|---|
| **Apple Silicon / MLX** | Qwen4 35B-A3B-NVFP4 and Qwen3.8 MoE now have dedicated Metal kernels for routed experts, MXFP8 projections, QSA sparse attention, and PLE row staging—replacing stock graph operations. | [#20339](https://github.com/ollama/ollama/pull/20339), [#20340](https://github.com/ollama/ollama/pull/20340), [#20342](https://github.com/ollama/ollama/pull/20342), [#20343](https://github.com/ollama/ollama/pull/20343) |
| **Apple Silicon / MLX** | Batched DFlash2 serving with packed Qwen4/3.8 flash-next verification; shared verification forward packs rows instead of padding to widest round. | [#20296](https://github.com/ollama/ollama/pull/20296) |
| **Intel OpenVINO** | Feature request open to auto-default to OpenVINO for inference on Intel CPUs/GPUs (tracking #2169, 96 👍). | [#2169](https://github.com/ollama/ollama/issues/2169) |
| **AMD ROCm (Strix Halo / gfx1151)** | Reported scheduler over-predicting memory and evicting resident models despite correct available-memory figures. | [#20334](https://github.com/ollama/ollama/issues/20334) |

---

## 4. Performance & Optimization

| Component | Change | Detail | PR / Issue |
|---|---|---|---|
| **MLX runner — Qwen MoE** | Routed-expert Metal kernels | Router picks top experts and weights in one Metal launch; prefill orders expert-major with counting scatter instead of two argsorts. | [#20340](https://github.com/ollama/ollama/pull/20340) |
| **MLX runner — MXFP8** | Projection kernels | Small-row MXFP8 projections share one Metal launch; hyper-connection silu and stream mix folded into projection epilogues. | [#20339](https://github.com/ollama/ollama/pull/20339) |
| **MLX runner — QSA attention** | Sparse attention kernels | One launch prepares Q/K/V projections and indexing; block selection reads raw per-head scores in one launch instead of graph-level reduce/mask/sort. | [#20342](https://github.com/ollama/ollama/pull/20342) |
| **MLX runner — PLE table** | Off-thread row staging | PLE rows read via `pread` from open shard files behind a bounded row cache, eliminating MLX-thread blocking during prompt growth. | [#20343](https://github.com/ollama/ollama/pull/20343) |
| **MLX runner — batched serving** | DFlash2 verification | Shared verification forward packs rows; rolled-back request replays recurrent state from one conv window. | [#20296](https://github.com/ollama/ollama/pull/20296) |
| **Server — lock contention** | Release `loadedMu` during model load | `Scheduler.load` held global mutex across `llm.LoadModel`, VRAM projection, and runner creation; now released to unblock concurrent metadata reads. | [#20315](https://github.com/ollama/ollama/pull/20315) |
| **OpenAI API** | Grammar metadata in `/v1/models` | Listed models now carry grammar OCI content descriptor (`text/tab-separated-values`, sha256, size, URL) via `describedby` field. | [#20139](https://github.com/ollama/ollama/pull/20139) |

---

## 5. Stability & Regressions

Ranked by severity based on scope and workaround availability:

| Severity | Issue | Detail | Status | Fix PR |
|---|---|---|---|---|
| 🔴 **Critical** | Corrupted blob served silently | `loadModel` never verifies blob contents match digest; a corrupted blob produces wrong output with no warning. | Open | [#20350](https://github.com/ollama/ollama/pull/20350) |
| 🔴 **Critical** | Windows + ROCm + speculative decoding + ≥128k ctx → TDR/BSOD | GPU hang with exit code `0xc0000409` (stack buffer overrun), intermittent on Radeon 8060S. | Open | — |
| 🟠 **High** | MLX: Qwen4 35B crashes past indexer budget | Metal compiler aborts on `indexed_block_attention_mma` after ~2,048 tokens on M2. | Open (MLX backend) | — |
| 🟠 **High** | MLX: inkling-2-mini panic on M2 Pro | Unable to load kernel `custom_kernel_relative_attention_bf16_probabilities` on macOS 26.1. | Closed | — |
| 🟠 **High** | VRAM over-provisioning on 4 GB GPUs | Fixed 1,024 MiB `--fit` target forces layers to CPU even when model fits; 1.6× slower throughput. | Open | — |
| 🟠 **High** | AMD Strix Halo scheduler evicting resident models | Scheduler over-predicts memory despite correct `available` figure and `system_limited=false`. | Open | — |
| 🟡 **Medium** | Qwen tool-call parsing rejects NUL in arguments | Literal `\x00` in tool-call params causes parser failure and full response rejection. | Open | [#20320](https://github.com/ollama/ollama/pull/20320) |
| 🟡 **Medium** | ministral-3b tool parser fails on tab-indented code | HTTP 500 `"invalid character '\t'"` in string literal when editing tab-indented files. | Open | — |
| 🟡 **Medium** | `ollama launch chatgpt` leaves stale config | `openai_base_url` persists in `~/.codex/config.toml` after session ends, causing Codex to hang when Ollama is offline. | Open | — |
| 🟢 **Low** | Preamble re-read on every question | `system` prompt re-parsed on each turn in same conversation. | Closed | — |
| 🟢 **Low** | Incomplete SSE streams not surfaced | Stream closing before `done: true` returned success with partial output instead of error. | Open | [#20107](https://github.com/ollama/ollama/pull/20107) |

---

## 6. What This Means for Application Developers

| Takeaway | Detail |
|---|---|
| **MLX is closing the gap on Qwen MoE** | If you run Qwen4 or Qwen3.8 on Apple Silicon, the new Metal kernels (MoE experts, flash attention, MXFP8 projections, PLE staging) should materially reduce latency and memory pressure. Watch for the next release to pick these up. |
| **Verify your model cache is uncorrupted** | Issue [#20349](https://github.com/ollama/ollama/issues/20349) is a silent correctness trap: blobs verified only on download, never on load. If you copy blobs between machines or have unreliable storage, pull fresh copies before trusting inference output. PR [#20350](https://github.com/ollama/ollama/pull/20350) addresses this. |
| **Avoid speculative decoding + large contexts on Windows ROCm** | If you need ≥128k context with draft models on AMD Strix Halo iGPU under Windows, expect intermittent TDR/BSOD. Use CUDA backends or reduce context length as a workaround. |
| **DRAFT Modelfile instruction now accepts remote references** | You can now attach community drafters to community GGUF targets using `DRAFT hf.co/...` syntax, enabling speculative decoding pipelines without local copies. |
| **Watch lock contention if running multi-model workloads** | PR [#20315](https://github.com/ollama/ollama/pull/20315) relaxes the global `loadedMu` held across model load and runner creation, which should improve scheduling responsiveness under concurrent requests. |
| **Tool-call edge cases on Qwen** | NUL characters in model-generated tool arguments (e.g., binary file writes) will currently reject the entire response. PR [#20320](https://github.com/ollama/ollama/pull/20320) sanitizes XML-illegal control characters; expect a fix soon. |

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

<think>Let me analyze this GitHub data for LiteLLM and create a structured digest for 2026-12-10.

Key observations:
1. **Releases**: Multiple releases in the last 24h - v1.112.4, v1.114.0-rc.1, v1.113.1, and v1.108.29 (LTS)
2. **Active issues**: 85 total items, top issues involve bugs in model exposure, max_parallel_requests, Claude Code, MCP endpoints
3. **PRs**: 500 items, many new features around control plane, fleet management, email alerts, etc.

Let me structure this into the requested format.
</think>


# LiteLLM Digest — 2026-12-10

---

## 1. Today's Highlights

LiteLLM shipped four releases in the last 24 hours, including the latest **v1.114.0-rc.1** alongside stable patches v1.112.4 and v1.113.1, while the LTS track refreshed to **v1.108.29**. The community merged significant new infrastructure around fleet-wide model/key management via desired-state reconciliation (PR #55606, #55616) and introduced a new email alert system for organization spend thresholds (PR #57745). On the bug front, a critical regression in streaming request cancellation (PR #51393, fixed) and a broken OpenSSL 3.5.9 → 3.5.10 security gap (Issue #57415) were both addressed within the window.

---

## 2. Releases & Breaking Changes

| Version | Type | Notes |
|---------|------|-------|
| [v1.114.0-rc.1](https://github.com/BerriAI/litellm/releases/tag/v1.114.0-rc.1) | Release Candidate | Latest pre-release; verify via cosign |
| [v1.113.1](https://github.com/BerriAI/litellm/releases/tag/v1.113.1) | Stable Patch | Bug-fix release |
| [v1.112.4](https://github.com/BerriAI/litellm/releases/tag/v1.112.4) | Stable Patch | Bug-fix release |
| [v1.108.29](https://github.com/BerriAI/litellm/releases/tag/v1.108.29) | LTS Patch | `lts` tag now points here; rolling deployments should pull `ghcr.io/berriai/litellm:lts` |

### Breaking Changes
- **Fleet team budgets overwrite edits** — The control-plane fleet reconciliation (PR #55606) now overwrites `max_budget` and `budget_duration` when the fleet definition sets them. Dataplane edits to these fields are restored on reconciliation. Teams relying on dataplane-only budget overrides should review their fleet definitions before upgrading.

---

## 3. New Model & Hardware Support

| Model / Provider | Support Type | Details |
|------------------|--------------|---------|
| **Sarvam `sarvam/qwen38-27b`** | Cost map added | PR [#57764](https://github.com/BerriAI/litellm/pull/57764) adds the row; tool-calling and `reasoning_effort` now work correctly and spend is tracked |
| **Vertex AI Partner Models** (Meta Muse, OpenAI GPT 6.x, ...) | Feature requested | Issue [#51074](https://github.com/BerriAI/litellm/issues/51074) proposes support via the publisher Responses API in `vertex_ai/` provider |

No new CUDA/ROCm/Metal/CPU backend changes or quantization format additions in this window.

---

## 4. Performance & Optimization

| Change | PR / Issue | Impact |
|--------|------------|--------|
| **Guardrail streaming: O(n²) → O(n)** | [#57748](https://github.com/BerriAI/litellm/pull/57748) | `streaming_end_of_stream_only` guardrails re-scanned every prior chunk on each new arrival; long streams were dramatically slowed. Fix checks only the newly arrived chunk. |
| **Client-disconnect cleanup** | [#50885](https://github.com/BerriAI/litellm/issues/50885) (fixed) | Legacy `max_parallel_requests` slot leaked on client disconnect; fix ensures the v3 handler releases the slot. |
| **Streaming cancellation regression fixed** | [#51393](https://github.com/BerriAI/litellm/issues/51393) (fixed) | Regression in 1.107.0 where streaming requests were no longer cancelled when the client disconnected before the first chunk; `_aread_first_chunk` behavior corrected. |
| **Rust DB pool TLS refactor** | [#57043](https://github.com/BerriAI/litellm/pull/57043), [#57699](https://github.com/BerriAI/litellm/pull/57699) | TLS settings now read and settled in one place for the Rust connection pool; Unix-socket deployments with `sslmode=prefer` no longer refuse to boot. |
| **`litellm_overhead_latency_metric` excludes guardrails** | [#57343](https://github.com/BerriAI/litellm/issues/57343) (fixed) | Processing overhead metric was incorrectly including guardrail time; aligned with documented behavior. |

---

## 5. Stability & Regressions

### High Severity
| Issue | Description | Status |
|-------|-------------|--------|
| [#27955](https://github.com/BerriAI/litellm/issues/27955) | `max_parallel_requests` counter in Redis monotonically increases when clients cancel streaming `/v1/messages` requests mid-stream — eventually every request is rejected | **OPEN** — 6 comments |
| [#57133](https://github.com/BerriAI/litellm/issues/57133) | Streamed error bodies reach exception mapping as raw bytes; a Gemini 503 wrapping a 429 is reported as 503 instead of 429 | **OPEN** — 2 comments |
| [#43014](https://github.com/BerriAI/litellm/issues/43014) | Gemini streaming errors bypass exception mapping entirely — raw bytes repr returned as error message, no `ContextWindowExceededError` | **OPEN** — 2 comments |

### Medium Severity
| Issue | Description | Status |
|-------|-------------|--------|
| [#57689](https://github.com/BerriAI/litellm/issues/57689) | `sync completion(num_retries=N)` replaces the real API error with `"tenacity import failed"` — tenacity is not a dependency of any install extra | **OPEN** — 3 comments |
| [#57415](https://github.com/BerriAI/litellm/issues/57415) | Docker image ships OpenSSL 3.5.9; 3.5.10 (2026-12-01 security patch) not picked up | **OPEN** — 2 comments |
| [#54893](https://github.com/BerriAI/litellm/issues/54893) | Clearing a team's Default Key Duration saves `""` instead of `null`, breaking member key creation | **OPEN** — 2 comments |
| [#32142](https://github.com/BerriAI/litellm/issues/32142) | Native MCP `/mcp` endpoint misinterprets `SERVER_ROOT_PATH` prefix as scoped server name, returns 0 tools | **OPEN** — 5 comments |

### Recently Resolved (within 24h)
| Issue | Description | Fix PR |
|-------|-------------|--------|
| [#43578](https://github.com/BerriAI/litellm/issues/43578) | `_strip_prisma_query_params` drops `host`, breaking every Unix-socket Postgres deployment | — (closed, fix pending) |
| [#57343](https://github.com/BerriAI/litellm/issues/57343) | `litellm_overhead_latency_metric` included guardrail time | — (closed, fix merged) |
| [#50885](https://github.com/BerriAI/litellm/issues/50885) | Client-disconnect cleanup leaked `max_parallel_requests` slot | — (closed) |
| [#51393](https://github.com/BerriAI/litellm/issues/51393) | Streaming request not cancelled on early client disconnect (regression in 1.107.0) | — (closed) |
| [#57415](https://github.com/BerriAI/litellm/issues/57415) | OpenSSL version lag in Docker image | — (closed) |

---

## 6. What This Means for Application Developers

**Deployments using the proxy as a multi-model gateway:**
- If you expose models by type (e.g., `gpt-4.1`) and rely on name-based access control, be aware of Issue [#14257](https://github.com/BerriAI/litellm/issues/14257) — models are currently also addressable by their underlying type, which may bypass intended restrictions. Review your access policies.
- If you use **Claude Code** with LiteLLM as a backend, Issues [#57184](https://github.com/BerriAI/litellm/issues/57184) and [#25427](https://github.com/BerriAI/litellm/issues/25427) document ongoing incompatibilities with safeguards and authentication. Test your integration against the latest RC if you are on the cutting edge.

**Teams using streaming:**
- The guardrail performance regression (O(n²) → O(n) fix in [#57748](https://github.com/BerriAI/litellm/pull/57748)) is critical if you run `streaming_end_of_stream_only` guardrails on long streams. Upgrade to capture this fix.
- The streaming cancellation regression (fixed [#51393](https://github.com/BerriAI/litellm/issues/51393)) means mid-flight request abortion now works correctly again — verify your timeout/disconnect handling behaves as expected after upgrading past 1.107.0.

**Database connectivity:**
- If you run LiteLLM against Postgres over a Unix socket with `sslmode=prefer`, the TLS handshake bug preventing proxy boot is resolved in [#57699](https://github.com/BerriAI/litellm/pull/57699). Upgrade to clear startup failures.

**Control plane / multi-dataplane operators:**
- The fleet-wide model and virtual key reconciliation system (PRs [#55606](https://github.com/BerriAI/litellm/pull/55606), [#55616](https://github.com/BerriAI/litellm/pull/55616)) is landing soon. Budget and key-limit edits made directly on dataplane nodes will now be overwritten by the fleet desired state. Audit your reconciliation policies before adoption.

**Spending visibility:**
- Organization-level email alerts on budget threshold crossings (PR [#57745](https://github.com/BerriAI/litellm/pull/57745)) provide a new proactive ops capability — watch for the PostgreSQL migration requirement when rolling out.

---

*Digest generated from GitHub data for [BerriAI/litellm](https://github.com/BerriAI/litellm) — 2026-12-10.*

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

<think>` handling to match official Qwen3-*-Instruct-2507 templates | [#22240](https://github.com/unslothai/unsloth/pull/22240) |
| Qwen3.5+ tokenizer compatibility | PR #21997 preserves pre-tokenizer when transformers 5.x loads Qwen2Tokenizer | [#21997](https://github.com/unslothai/unsloth/pull/21997) |

**Migration note:** Deployments using Qwen3-Instruct chat templates should update to capture the corrected template handling. Users on transformers 5.x with Qwen3.5+ models should verify tokenizer behavior after this fix.

---

## 3. New Model & Hardware Support

| Component | Status | Notes | Link |
|-----------|--------|-------|------|
| **Snapdragon NPU** | In progress | Community contributor has compiled llama.cpp against Qualcomm HTP and AdrenoCL SDKs; seeking upstream guidance | [#21488](https://github.com/unslothai/unsloth/issues/21488) |
| **GSQ-RCO quantization** | Feature request | Hybrid quantization method from ISTA Labs; request to add one-click support in Desktop training tab | [#22464](https://github.com/unslothai/unsloth/issues/22464) |
| **AMD GPU detection (gfx1201)** | Bug filed | Desktop app fails to detect Radeon AI PRO R9700 (gfx1201) | [#22093](https://github.com/unslothai/unsloth/issues/22093) |
| **ROCm memory optimization** | PR merged | Shared read-only mapping for host weights on ROCm prevents anonymous memory growth | [#22562](https://github.com/unslothai/unsloth/pull/22562) |

---

## 4. Performance & Optimization

| Area | Change | Impact | Link |
|------|--------|--------|------|
| **ROCm memory** | PR #22562: Use shared read-only file mapping for host→device weight copies | Prevents anonymous memory growth in cgroup-capped containers (e.g., LTX-2.5 render was hitting limits) | [#22562](https://github.com/unslothai/unsloth/pull/22562) |
| **Layer offload heuristic** | PR #22565: Keep layer-major windows only when steps are not slower | Default `UNSLOTH_OFFLOAD_LAYER_MAJOR=auto` now more accurately gates on measured copy stalls (>5% threshold) | [#22565](https://github.com/unslothai/unsloth/pull/22565) |
| **Multi-GPU GGUF on Windows** | Issue #22281: ~12× decode slowdown reported (7–9 tok/s vs 90–110 tok/s expected); GPUs stay in P8 power state | MoE models split across NVIDIA GPUs on Windows exhibit severe underperformance; likely a llama.cpp/Windows GPU power management issue | [#22281](https://github.com/unslothai/unsloth/issues/22281) |
| **Muon optimizer** | PR #22558: Fixes FSDP2 overlap and 8-bit momentum on torch 2.10/2.11 | Compiled Muon steps and sharded 8-bit momentum now functional with regression tests | [#22558](https://github.com/unslothai/unsloth/pull/22558) |
| **Max Tokens UI** | PR #22564: Slider now reaches server-reported `--max-model-len` for vLLM, llama.cpp, SGLang, Remote Unsloth | Previously capped at 32,768 regardless of server capacity | [#22564](https://github.com/unslothai/unsloth/pull/22564) |

---

## 5. Stability & Regressions

### Critical

| Issue | Severity | Description | Status | Link |
|-------|----------|-------------|--------|------|
| llama.cpp GPU detection regression | **High** | Windows CUDA build b13029-mix detects GPU but cannot use it; b12966-mix works | Open | [#21945](https://github.com/unslothai/unsloth/issues/21945) |
| Multi-GPU GGUF decode slowdown | **High** | ~12× performance regression on Windows with MoE models; GPUs idle in P8 | Open | [#22281](https://github.com/unslothai/unsloth/issues/22281) |
| Auto context regression | **High** | Since 2026.12.5: loading GGUF embedding model with "Auto" context alongside another model fails with contradictory memory error | Open | [#22358](https://github.com/unslothai/unsloth/issues/22358) |

### Medium

| Issue | Severity | Description | Status | Link |
|-------|----------|-------------|--------|------|
| Qwen4 not launching | Medium | Studio fails to start Qwen 4 models | Closed (fix pending?) | [#21397](https://github.com/unslothai/unsloth/issues/21397) |
| Installation permission error | Medium | `uv` venv creation fails with EACCES at `~/.local/share/uv/python/` | Open | [#22156](https://github.com/unslothai/unsloth/issues/22156) |
| Windows install.ps1 HashMismatch | Medium | Authenticode hash mismatch on v0.1.925-beta; also blocked by Kaspersky | Open | [#19908](https://github.com/unslothai/unsloth/issues/19908) |
| tokenizer `local_files_only` still queries Hub | Medium | Non-GGUF path bypasses `local_files_only` parameter | Closed | [#21969](https://github.com/unslothai/unsloth/issues/21969) |

### Low / Fixed

| Issue | Description | Status | Link |
|-------|-------------|--------|------|
| LoRA/Merged export folder visibility | Exported models under one-level folder don't appear in Chat/Library | Closed | [#22426](https://github.com/unslothai/unsloth/issues/22426) |
| `/image` CLI with spaces in filename | Drag-and-drop file with spaces fails | Closed | [#22380](https://github.com/unslothai/unsloth/issues/22380) |
| Checkpoint loss display | Stop-and-Save checkpoint shows no loss in Export/list | Closed | [#22435](https://github.com/unslothai/unsloth/issues/22435) |
| RawTextDataLoader joins JSONL/CSV | Documents concatenated, single EOS appended | Open | [#22420](https://github.com/unslothai/unsloth/issues/22420) |
| XML tool parameter escaping | Literal `</tool_call>` inside parameter values parsed as structure | Closed | [#22185](https://github.com/unslothai/unsloth/pull/22185) |

---

## 6. What This Means for Application Developers

| Takeaway | Detail |
|----------|--------|
| **Validate llama.cpp builds on Windows** | If deploying on Windows with NVIDIA GPUs, avoid b13029-mix; stick with b12966-mix or wait for a fix to #21945. This affects GGUF inference reliability. |
| **Watch ROCm memory behavior in containers** | PR #22562 addresses a memory exhaustion risk when loading large GGUF/safetensor files under cgroup limits. Update once merged if running in containerized ROCm environments. |
| **Multi-GPU Windows GGUF is problematic** | Current MoE multi-GPU setups on Windows see 12× slowdown. Consider single-GPU inference or Linux for multi-GPU GGUF workloads until the power-management/llama.cpp issue is resolved. |
| **Max Tokens now respects server limits** | If connecting to custom vLLM/SGLang/llama.cpp backends with large context windows (>32k), the UI slider now properly reflects server capacity (#22564). |
| **Spell-check UI now configurable** | Desktop users on non-English OS can now set spell-check language independently (#22523), improving UX for multilingual teams. |
| **Qwen3.5+ tokenizer changes** | The pre-tokenizer preservation fix (#21997) is important if you rely on transformers 5.x with Qwen3.5/3.6/3.8 models—verify chat template output is correct. |
| **Snapdragon NPU path opening** | Initial work on Qualcomm NPU support (#21488) suggests future mobile edge deployment options; track this if building for ARM/Qualcomm hardware. |

---

*Digest generated from GitHub activity on 2026-12-10. All links point to `github.com/unslothai/unsloth`.*</think>



</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/kouweizhu/agents-radar).*
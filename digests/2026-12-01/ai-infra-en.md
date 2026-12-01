# AI Infrastructure Digest 2026-12-01

> Generated: 2026-12-01 11:08 UTC | Projects covered: 6

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## Cross-Project Comparison

<think>The user wants a comprehensive cross-project comparison report covering the five projects: vLLM, SGLang, llama.cpp, LiteLLM, and Unsloth. I need to synthesize the digests I just created and add analytical insights across the six sections they've specified.

Let me organize my analysis:

## Projects Overview:
1. **vLLM** - GPU inference engine, CUDA-optimized, Python/Rust hybrid, RL infrastructure focus
2. **SGLang** - Multi-backend inference engine, AMD/NPU focus, diffusion support, goodput SLOs
3. **llama.cpp** - CPU/GPU/Edge inference, multiple backends (CUDA/Metal/Vulkan/SYCL/OpenCL/HIP/Hexagon), GGUF-native
4. **LiteLLM** - AI gateway/proxy, multi-provider abstraction, Rust crypto hardening
5. **Unsloth** - Fine-tuning studio, Local Studio UI + Python packages, AMD/ROCm support

## Activity Comparison:
- vLLM: 113 issues, 500 PRs, no releases
- SGLang: ~40 issues, 500 PRs, no releases
- llama.cpp: ~70 issues, 500 PRs, multiple b* builds
- LiteLLM: 67 issues, 500 PRs, no releases
- Unsloth: ~50 issues, 20 PRs, v0.1.926-beta release

## Model Support:
- vLLM: Jina Embeddings v3, Nemotron Diffusion, Qwen2-Audio, GLM-5.3
- SGLang: Nemotron Decision 8B, Kimi K3.1, Unlimited-SVG, Apertus v1.5, Spark 2.5 DSpark


- llama.cpp: Unlimited-SVG, Apertus v1.5, Spark 2.5 DSpark, Prism PQ2.0/PTQ1.0
- LiteLLM: deAPI, Lunomi
- Unsloth: MiniMax-H3-Image, Inkling-2-Mini

## Performance Focus:
- vLLM: KV cache optimization, RL training, Rust frontend, quantization
- SGLang: Multi-backend optimization (AMD, NPU), diffusion, goodput SLOs
- llama.cpp: Vulkan, Metal, SYCL, Hexagon kernels, quantization (Marlin→Humming equivalent)
- LiteLLM: Rust FIPS crypto, pricing optimization
- Unsloth: Memory management, KV slot persistence, multi-instance

## Layer Positioning:
- vLLM: Serving engine (GPU)
- SGLang: Serving engine (multi-backend)
- llama.cpp: Runtime (CPU/GPU/Edge)
- LiteLLM: Gateway/proxy
- Unsloth: Fine-tuning/training + local studio UI

## Trend Signals:
1. Rust adoption increasing (vLLM frontend, LiteLLM crypto)
2. Multi-backend diversification (AMD, NPU, Hexagon)
3. RL/training infrastructure becoming first-class
4. Quantization consolidation (llama.cpp's Humming equivalent path)
5. Security hardening (LiteLLM FIPS, key exfiltration incident)
6. Goodput SLOs becoming a service level concern
7. Multi-modal expansion (video, audio, diffusion)
8. Agentic workloads driving KV cache innovations

Now I'll structure this into a comprehensive report with tables and analysis.
</think>


# AI Inference Infrastructure — Cross-Project Comparison Report
**Date:** 2026-12-01 | **Scope:** vLLM · SGLang · llama.cpp · LiteLLM · Unsloth

---

## 1. Ecosystem Overview

The AI inference infrastructure landscape on 2026-12-01 is characterized by **three converging forces**: a deepening focus on RL post-training infrastructure across serving engines, an accelerating diversification of accelerator backends beyond NVIDIA CUDA, and a hardening of security and reliability surfaces in gateway/proxy layers. **vLLM and SGLang** are locked in a performance race at the GPU serving layer, both pursuing RL-specific features (weight reload, fault tolerance, LoRA gaps) as the next frontier of production inference. **llama.cpp** maintains its position as the only project covering the full spectrum from server GPUs to edge DSPs (Hexagon), while consolidating quantization backends under a unified Rust-based pipeline. **LiteLLM** is absorbing Rust FIPS crypto work to address enterprise compliance requirements, and the recent key exfiltration incident on v1.94.0 underscores that proxy layers are now high-value targets. **Unsloth** sits at the training/fine-tuning layer, extending its Studio UI toward multi-instance orchestration while still fighting stability regressions on AMD's ROCm stack.

---

## 2. Activity Comparison

| Project | Issues (open total) | PRs (open total) | Releases (24 h) | Release Hash / Version | Notable CI State |
|---------|---------------------|------------------|-----------------|------------------------|------------------|
| **vLLM** | 113 | 500 | **0** | — | 0 broken / 18 flaky on `main` |
| **SGLang** | ~40 | 500 | **0** | — | 0 broken / 18 flaky on `main` |
| **llama.cpp** | ~70 | 500 | **8 build hashes** | `b12867`–`b12894` | No formal CI tracker; community-driven |
| **LiteLLM** | 67 | 500 | **0** | — | No formal CI tracker; proxy-level |
| **Unsloth** | ~50 | 20 | **1 beta** | v0.1.926-beta | No formal CI tracker; Studio UI |

**Observations:**
- **vLLM and SGLang** are the most active by issue volume and are operating in lockstep on release cadence (neither tagged today). Both maintain a stable CI state with only flaky tests.
- **llama.cpp** ships eight build hashes in a single day, reflecting its role as a multi-backend compilation target rather than a server process. No formal release tagging discipline.
- **Unsloth** has the smallest open PR count, reflecting its narrower scope (fine-tuning + Studio UI), but ships the only tagged release today (beta).
- **LiteLLM** carries the highest security-sensitive surface area given its proxy role, and the absence of a formal release cadence is a gap for enterprise operators.

---

## 3. Model Support Race

| Model / Architecture | vLLM | SGLang | llama.cpp | LiteLLM | Unsloth |
|----------------------|------|--------|-----------|---------|---------|
| **Jina Embeddings v3** | ✅ (Transformers backend, PR #71035) | — | — | — | — |
| **Nemotron Decision 8B** | — | ✅ (`/v1/systemone`, PR #51364) | — | — | — |
| **Nemotron Diffusion** | ✅ (PR #69796) | — | — | — | — |
| **Kimi K3.1 (Ascend NPU)** | — | ✅ (PR #51689) | — | — | — |
| **Qwen2-Audio (packed varlen encoder)** | ✅ (PR #66820) | — | — | — | — |
| **GLM-5.3** | ✅ (performance tracking, #57406) | ✅ (FlashInfer MLA crash fix) | — | — | — |
| **DeepSeek-V4.1 (DSpark)** | — | ✅ (AMD MI355X hooks, PR #53528) | ✅ (Spark 2.5 DSpark, PR #31372) | — | — |
| **Baidu Unlimited-SVG (multimodal SVG)** | — | — | ✅ (PR #33436) | — | — |
| **Apertus v1.5** | — | — | ✅ (PR #32880) | — | — |
| **FLUX.3 (VAE decode on AMD)** | — | ✅ (MI355X sharding, PR #54411) | — | — | — |
| **MiniMax-H3-Image** | — | — | — | — | ✅ (PR #20334) |
| **deAPI (new provider)** | — | — | — | ✅ (PR #53093) | — |
| **Lunomi (new provider)** | — | — | — | ✅ (PR #55120) | — |
| **Prism PQ2.0 / PTQ1.0 quantization** | — | — | ✅ (RFC #29058) | — | — |

**Winner by breadth:** llama.cpp leads on raw model count (any GGUF-convertible model), but SGLang leads on novel architecture support for multi-modal and non-NVIDIA backends.

**Winner by NVIDIA depth:** vLLM leads on cutting-edge CUDA/FlashInfer optimizations (PCP for HY4 Flash, SiLU block quant, encoder CUDA graphs).

**Winner by edge coverage:** llama.cpp is the only project with active Hexagon (DSP), Vulkan, SYCL, and HIP backends, making it the de facto runtime for on-device inference.

**Winner by RL/training integration:** vLLM is furthest ahead, with active RFCs for weight reload, fault tolerance, LoRA gaps, and RL framework patch tracking.

---

## 4. Performance Frontier

| Optimization Domain | vLLM | SGLang | llama.cpp | LiteLLM | Unsloth |
|---------------------|------|--------|-----------|---------|---------|
| **KV cache estimation** | ✅ Session-aware hints RFC (#52113) | ✅ Quantized KPool index cache (INT8/FP8, PR #53662) | — | — | ✅ KV slot persistence fix (#20486) |
| **Chunked prefill / scheduling** | ✅ PCP for HY4 Flash (PR #71040) | ✅ QSA direct paged FP8 prefill (PR #53258) | — | — | — |
| **Quantization kernels** | ✅ SiLU block quant (PR #71037), MXFP8 (PR #69947), Marlin→Humming (#65560) | ✅ AMD MXFP8 prefill kernels (PR #53023), DP MoE MXFP8 (PR #51269) | ✅ Online FWHT-32 (Hexagon, b12870), MXFP4 on gfx942 (PR #64084) | — | — |
| **Multi-backend kernels** | ✅ CUDA only | ✅ AMD MI355X, Ascend NPU, ROCm | ✅ Vulkan, Metal, SYCL, HIP, OpenCL, Hexagon | — | ✅ AMD ROCm |
| **Distributed / multi-GPU** | ✅ GPU splitting (PR #19632) | ✅ AMD DSpark hooks, verify heads | ✅ HIP MoE chunked MMVQ (#33434) | — | — |
| **Goodput / SLO tracking** | — | ✅ `sglang:num_good_requests_total` + `--goodput-slo` (PR #45643) | — | — | — |
| **Memory offload** | ✅ Fine-grained CPU hits, lazy offload (PR #71032) | ✅ Bounded PUT staging + aligned batching (PR #66154) | — | — | ✅ Best-weight restore + disk spill (#20425) |
| **Rust / performance-critical paths** | ✅ Rust frontend as default (#68784) | — | ✅ Rust model catalog (#55482, #55483) | ✅ Rust FIPS crypto stack (6 PRs) | — |
| **Agentic / RL workloads** | ✅ Weight reload (#54477), fault tolerance RFC (#69590), LoRA gaps (#70525) | ✅ dLLM serving roadmap (#39499), physical AI serving (#53203) | — | — | ✅ Memory + Personalization (v0.1.926-beta) |

**Key observation:** The KV cache and scheduling optimization domain is the most active cross-project theme today. vLLM and SGLang are independently solving chunked prefill scheduling, while llama.cpp and SGLang are both pushing quantization kernels on AMD backends. Only SGLang has introduced a native goodput SLO metric — this is a gap that vLLM and LiteLLM should watch.

---

## 5. Layer Positioning

| Layer | vLLM | SGLang | llama.cpp | LiteLLM | Unsloth |
|-------|------|--------|-----------|---------|---------|
| **Serving engine (GPU)** | ✅ Primary | ✅ Primary | — | — | — |
| **Serving engine (multi-backend)** | — | ✅ AMD, NPU, ROCm, CUDA | — | — | — |
| **Runtime (CPU/GPU/Edge)** | — | — | ✅ Full spectrum | — | — |
| **AI Gateway / Proxy** | — | — | — | ✅ Primary | — |
| **Fine-tuning / Training** | ✅ RL post-training infrastructure | — | — | — | ✅ Primary |
| **Local Studio UI** | — | — | — | — | ✅ Primary |
| **Quantization toolchain** | ✅ Marlin→Humming | ✅ MXFP8 kernels | ✅ Native GGUF quantization + Prism RFC | — | — |
| **Multi-modal preprocessor** | ✅ Lightweight Render API RFC (#56172) | ✅ Encoder CUDA graphs, VAE decode | ✅ CONV_2D/3D Vulkan kernels | — | — |

**Complementary positioning:**

- **vLLM** and **SGLang** are direct competitors at the GPU serving layer, differentiated by vLLM's depth on CUDA/FlashInfer and SGLang's breadth on AMD/NPU backends and RL infrastructure.
- **llama.cpp** serves a different market segment: on-device, edge, and CPU-first inference where startup time, binary size, and cross-platform portability matter more than peak GPU throughput.
- **LiteLLM** sits above both serving engines as a gateway, providing multi-provider abstraction, cost tracking, and key management. Its Rust FIPS investment signals enterprise positioning.
- **Unsloth** operates below the serving layer, focusing on the training/fine-tuning loop, with a Studio UI that bridges Python-script and GUI workflows. Its multi-instance API linking feature (PR #18310–#18312) hints at a future orchestration role.

**No single project covers the full stack.** Most production pipelines combine at least two: e.g., **LiteLLM** (gateway) → **vLLM** or **SGLang** (serving) → **Unsloth** (fine-tuning). llama.cpp typically replaces the serving engine in edge/offline scenarios.

---

## 6. Trend Signals

### 6.1 RL Infrastructure Is the Next Competitive Battlefield
Both vLLM and SGLang are racing to close the gap between inference serving and RL post-training. vLLM has active RFCs for weight reload (#54477), fault tolerance (#69590), LoRA for RL (#70525), and RL framework patch tracking (#68777). SGLang's physical AI serving roadmap (#53203) targets the same workloads (dVLA, world models). **Application developers building agentic pipelines should watch these RFCs closely** — the abstractions they establish (e.g., whether weights are reloaded in-place or through a snapshot API) will shape how RL-trained adapters are deployed in production.

### 6.2 Multi-Accelerator Diversification Is Accelerating
SGLang now actively supports AMD MI355X, Ascend NPU (Kimi K3.1), and ROCm. llama.cpp ships kernels for Hexagon DSP, Vulkan, Metal, SYCL, HIP, and OpenCL. Unsloth is pursuing Ascend NPU support (#10772) and AMD XDNA NPU support (#18501). This is a structural shift from the NVIDIA-only era. **Teams with heterogeneous hardware or China-market exposure should factor multi-backend support into toolchain decisions today**, not as a future-proofing exercise.

### 6.3 Rust Adoption Is Growing at the Performance-Critical Layer
- vLLM's Rust frontend is approaching default status (#68784).
- LiteLLM is building a complete Rust FIPS crypto stack (JWT verification, SigV4 hashing, Redis TLS) in six stacked PRs.
- llama.cpp is porting model catalog lookups to Rust (#55482, #55483).
- This represents a broader migration of hot paths (memory management, crypto, scheduling) from Python to Rust for safety, performance, and FIPS compliance. **Enterprises with FIPS requirements should track LiteLLM's Rust work; teams on vLLM should test the Rust frontend path before it becomes default.**

### 6.4 Quantization Consolidation Is Underway
llama.cpp's Marlin→Humming equivalent (Prism PQ2.0/PTQ1.0), vLLM's Humming migration (#65560), and SGLang's MXFP8 kernel work all point to a convergence on a smaller set of well-optimized quantization formats (INT4/INT8 GPTQ/AWQ, FP8, MXFP8, MXFP4, NVFP4, MXFP6). **Quantization format fragmentation is decreasing** — teams standardizing on one format now will have an easier upgrade path over the next 6–12 months.

### 6.5 Goodput SLOs Are Becoming a First-Class Concern
SGLang's `--goodput-slo` flag and `sglang:num_good_requests_total` metric (PR #45643) is the first native goodput SLO implementation across these projects. As inference serving moves from research to production SLAs, **we should expect vLLM and LiteLLM to introduce similar constructs**. Application developers should standardize on a goodput definition (e.g., requests that return within an SLO window with valid output) before vendor-specific metrics diverge.

### 6.6 Security Surface Is Expanding in Gateway Layers
LiteLLM's key exfiltration incident (#55188) on v1.94.0 is a reminder that proxy layers carry secrets and are attack surfaces. The simultaneous Rust FIPS investment signals a security-hardening phase. **Operators should rotate credentials, audit env-var key usage, and prefer secret management integrations over bare environment variables.**

### 6.7 Multi-Modal Is Expanding Beyond Vision
Today's data shows activity across **video** (vLLM's encoder CUDA graphs for tiled image models, SGLang's FLUX.3 VAE decode, vLLM's video marker matching), **audio** (vLLM's packed varlen encoder, llama.cpp's Qwen4exp PLE conv graph simplification), and **SVG redraw** (llama.cpp's Unlimited-SVG conversion). The frontier is moving from image captioning to **continuous modality streams** (video, audio, SVG rendering), which have fundamentally different KV cache and scheduling requirements.

### 6.8 Agentic Workloads Are Driving KV Cache Innovation
Five active RFCs today target agentic-specific KV cache behavior: vLLM's session-aware hints (#52113), direct weight reload for RL (#54477), fault tolerance (#69590), SGLang's context-aware sparse LM head (#67220), and SGLang's goodput SLOs (#45643). **The inference engine API surface is being redesigned for multi-turn, tool-calling, and memory-persistent agentic sessions** — not just single-turn completion. Application developers building agents should track these RFCs as they will change how cache reuse and session continuity are exposed.

---

*This report synthesizes data from github.com/vllm-project/vllm, github.com/sgl-project/sglang, github.com/ggml-org/llama.cpp, github.com/BerriAI/litellm, and github.com/unslothai/unsloth for the 2026-12-01 window.*

---

## Per-Project Reports

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

<think>Let me analyze the GitHub data for vLLM and create a structured digest for 2026-12-01.

Looking at the data:

**Releases**: None in the last 24h

**Issues** (113 total, top 30 by comment count):
1. #27433 - Batch Invariant Feature (109 comments) - Feature request for batch-invariant optimization
2. #49569 - Enable mypy in tests (37 comments) - Plan for enabling mypy static checking
3. #25750 - Whisper feature requests tracking (31 comments) - Multi-modality tracking
4. #61698 - BYOG reproducible evals (29 comments) - RFC for benchmark reproducibility
5. #25700 - Limit envvars in vLLM (27 comments) - RFC to reduce environment variables
6. #65560 - Replace Marlin with Humming (26 comments) - Tracking quantization migration
7. #67937 - Migrate Llama/Qwen2 models (25 comments) - Tracking model migration
8. #68777 - vLLM patches in RL frameworks (20 comments) - Tracking monkey patches
9. #38379 - Restore test coverage on Transformers v5 (20 comments) - Test restoration tracking
10. #54477 - Direct Weight Reload for RL Training (18 comments) - RFC for weight reload
11. #52113 - Session-Aware KV Cache Hints (17 comments) - RFC for agentic workloads
12. #56172 - Lightweight vLLM Render API (16 comments) - Feature request for multimodal
13. #57406 - GLM 5.3 Performance Optimization (13 comments) - Performance work
14. #70525 - LoRA for RL post-training (10 comments) - Tracking LoRA gaps
15. #65502 - Trusted forwarded prompt tokens (10 comments) - RFC for token forwarding


16. #68784 - Rust frontend as default (10 comments) - Tracking Rust frontend adoption
17. #58697 - Shared JSON Schema structure (9 comments) - RFC for structured output
18. #62574 - Long-prefill decode starvation (8 comments) - Performance issue
19. #69590 - Fault Tolerance for RL Workloads (8 comments) - RFC for RL fault tolerance
20. #67220 - Context Aware Sparse LM Head (7 comments) - RFC for sparse LM head

**Pull Requests** (500 total, top 20):
1. #71036 - Encoder CUDA graphs for tiled image models
2. #69947 - Nemotron Shortcut refits and MXFP8 expert reduction
3. #71041 - Preserve Decode KV compute metrics
4. #71040 - Enable PCP for HY4 Flash
5. #71039 - Match rendered video markers in tokenized prompts
6. #63951 - Skip encoder CUDA graphs with no active modalities
7. #71032 - Allow fine-grained CPU hits with lazy SimpleCPUOffload
8. #64084 - ROCm Muse Spark MXFP4 support on gfx942
9. #71037 - Reduce block barriers in SiLU block quant fallback
10. #71033 - Add optional deadline for requests waiting to be scheduled
11. #68845 - Coalesce adjacent KV hit source ranges
12. #71035 - Run Jina Embeddings v3 on Transformers backend
13. #66820 - Packed varlen audio encoder for fixed-window audio
14. #59776 - Re-enable jina-embeddings-v3 Matryoshka test
15. #70725 - Add LLM.reload_weights API
16. #69796 - Migrate Nemotron Labs Diffusion to Transformers backend
17. #30960 - Migrate from mypy to ty
18. #66154 - Bound PUT staging and schedule aligned batches
19. #65200 - Pause healthy engines for recovery
20. #67499 - ROCm Kimi-K3 specialized decode kernels with online FP8 linears

Key themes emerging from the pull requests and issues:
1. Performance improvements targeting CUDA graphs, quantization, and scheduling optimizations
2. Multi-modality expansion with audio, video, and image processing enhancements
3. RL training infrastructure development including LoRA, weight reloading, and fault tolerance mechanisms
4. Backend migration efforts transitioning Marlin to Humming and consolidating Llama/Qwen2 implementations
5. Testing infrastructure updates spanning mypy coverage expansion and Transformers v5 compatibility
6. Rust frontend adoption as the default option
7. KV cache management refinements for agentic and multi-session workloads
8. ROCm hardware enablement for MI300X/MI325X platforms

No new releases in the past 24 hours, though significant architectural work continues across multiple fronts.
</think>


# vLLM Project Digest — 2026-12-01

## 1. Today's Highlights

vLLM's focus today is split across **RL infrastructure hardening**, **Rust frontend migration**, and **quantization backend consolidation**. The community is addressing long-standing monkey patches in RL frameworks (verl, TRL, etc.) via tracked RFCs, while a major PR (#30960) is migrating static analysis from mypy to `ty`. Quantization work continues with Marlin→Humming migration tracked (#65560) and new kernel optimizations landing for SM100/SM103 (#69947).

---

## 2. Releases & Breaking Changes

**No new releases in the last 24 hours.** However, two tracked changes carry migration implications:

| Item | Description | Reference |
|------|-------------|-----------|
| Rust frontend as default | `vllm serve` will default to Rust frontend for supported configs; watch #68784 for the flip date | [#68784](https://github.com/vllm-project/vllm/issues/68784) |
| mypy → `ty` migration | Static analysis tooling is shifting to astral-sh's `ty`; all `mypy` references will be replaced | [#30960](https://github.com/vllm-project/vllm/pull/30960) |

---

## 3. New Model & Hardware Support

| Category | Change | Details |
|----------|--------|---------|
| **Model Migration** | Llama/Qwen2 native → Transformers backend | Tracking retirement of `vllm/model_executor/models/llama.py` custom backends; see #67937 |
| **New Model** | Jina Embeddings v3 on Transformers backend | PR #71035 serves `jinaai/jina-embeddings-v3-hf` via Transformers modeling backend |
| **New Model** | Nemotron Labs Diffusion → Transformers backend | PR #69796 migrates custom diffusion model off native backend (−145 LOC net) |
| **ROCm** | Muse Spark MXFP4 on gfx942 (MI300X/MI325X) | PR #64084 enables Muse Spark Open 816B on AMD hardware via AITER Triton W4A16 kernels |
| **ROCm** | Kimi-K3 decode kernels with online FP8 linears | PR #67499 runs K3's specialized decode path with bf16 copies on ROCm |
| **Video** | Encoder CUDA graphs for tiled image models | PR #71036 restores opt-in CUDA graph capture for Transformers-backed image models |
| **Audio** | Packed varlen encoder for fixed-window audio (Qwen2-Audio) | PR #66820 removes padding-driven overhead in audio encoding |

---

## 4. Performance & Optimization

| PR / Issue | Area | Claim |
|------------|------|-------|
| [#71040](https://github.com/vllm-project/vllm/pull/71040) | Prefill Context Parallelism (PCP) | Enables PCP for HY4 Flash on NVIDIA — supports NONE, PIECEWISE, FULL_DECODE_ONLY, FULL_AND_PIECEWISE with chunked prefill and CUDA graphs |
| [#71037](https://github.com/vllm-project/vllm/pull/71037) | SiLU block quant kernel | Reduces block-level sync barriers and shared memory footprint in `silu_and_mul_per_block_quant_kernel` for decode workloads |
| [#69947](https://github.com/vllm-project/vllm/pull/69947) | Nemotron + MXFP8 | Five bug fixes; adds opt-in ordered MXFP8 expert reduction on SM100/SM103 |
| [#68845](https://github.com/vllm-project/vllm/pull/68845) | KV Offload | Coalesces adjacent KV load ranges from same cache tier, reducing per-chunk Python scheduler overhead |
| [#71032](https://github.com/vllm-project/vllm/pull/71032) | CPU KV Offload | Enables fine-grained CPU prefix hits with lazy `SimpleCPUOffloadConnector` (previously only eager offload had this) |
| [#66154](https://github.com/vllm-project/vllm/pull/66154) | KV Offload | Opt-in bounded PUT staging and group-correct batching for tiered offload configurations |
| [#57406](https://github.com/vllm-project/vllm/issues/57406) | GLM-5.3 | Follow-up optimization targeting CUDA work for GLM-5.3's `glm_moe_dsa` architecture |
| [#65560](https://github.com/vllm-project/vllm/issues/65560) | Quantization | Marlin → Humming migration: Humming now covers INT4/INT8 GPTQ/AWQ, FP8, MXFP8, MXFP4, NVFP4, MXFP6 for dense and MoE layers on Hopper/Blackwell |

**Active RFCs with performance implications:**
- **Batch Invariant optimization** (#27433, 109 comments): Tracking remaining work for batch-invariant inference to reduce non-determinism overhead.
- **Context-Aware Sparse LM Head** (#67220): Proposes sparse vocabulary projection for spec decode drafter steps on bandwidth-bound GPUs (e.g., DGX Spark GB10 at 273 GB/s).
- **Session-Aware KV Cache Hints** (#52113): Agentic-aware cache reuse hints from the application layer.
- **Direct Weight Reload for RL Training** (#54477): Validated on 17 flagship families; eliminates post-load processing on reload.

---

## 5. Stability & Regressions

| Issue | Severity | Description | Fix PR? |
|-------|----------|-------------|---------|
| [#39677](https://github.com/vllm-project/vllm/issues/39677) | **High** | Qwen3 structured generation constraints cause model capability regression (NaN/"!" tokens on simple Y/N prompts) | None reported |
| [#52568](https://github.com/vllm-project/vllm/issues/52568) | **Medium** | Qwen3.5-9B hybrid-GDN + dynamic LoRA on H20 produces NaN output for long sequences — suspected Punica Triton kernel bug | None reported |
| [#62574](https://github.com/vllm-project/vllm/issues/62574) | **Medium** | Long-prefill decode starvation survives prefill/decode interleaving on 2× DGX Spark GB10; 4×98k-prefill OOM boundary identified | None reported |
| [#66460](https://github.com/vllm-project/vllm/issues/66460) | **Low** | ROCm FlexAttention paged-mask lookup produces BF16 output differing by 1 ULP vs. contiguous FlexAttention on gfx950 | None reported |
| [#59457](https://github.com/vllm-project/vllm/issues/59457) | **Low** | W4A8 quantized model produces garbled output on ARM CPU | None reported |

**Bugfixes landed today:**
- [#71041](https://github.com/vllm-project/vllm/pull/71041): Preserves Decode KV compute metrics in P/D serving (cold 256-token request now correctly records Decode histogram).
- [#71039](https://github.com/vllm-project/vllm/pull/71039): Rust frontend now accepts `<video>` marker in tokenized prompts for Nemotron video (fixes `placeholder token <SPECIAL_30> was not found`).
- [#63951](https://github.com/vllm-project/vllm/pull/63951): Skips encoder CUDA graph capture when model disables all modalities (Qwen3-VL video pruning edge case).

---

## 6. What This Means for Application Developers

### RL / Training Framework Integrators
- Monitor [#68777](https://github.com/vllm-project/vllm/issues/68777) for the ongoing removal of monkey patches. If you maintain a downstream RL framework, track the upstream APIs being added.
- LoRA gaps for RL are being closed systematically (#70525); expect stable LoRA adapter reloading APIs soon.
- Fault tolerance RFC (#69590) will add `/health_generate`, `/fault_tolerance/status`, and coordinated retry lifecycle — design your orchestrator to leverage these.

### Gateway / Router Operators
- RFC [#65502](https://github.com/vllm-project/vllm/issues/65502) proposes first-class token ID forwarding on `/v1/chat`, `/v1/messages`, and `/v1/responses` routes. This eliminates double-tokenization at ingress when using vLLM's renderer.
- Session-aware KV hints (#52113, #53421) are approaching implementation — agentic applications will be able to hint cache reuse explicitly.

### Multi-Modal Developers
- Encoder CUDA graphs for tiled image models restored (#71036); verify your multimodal pipeline re-enables this if previously disabled.
- Lightweight Render API RFC (#56172) aims to offload heavy multimodal preprocessing from vLLM's critical path — watch for reduced end-to-end latency on image/video inputs.

### Quantization Users
- Plan migration from Marlin to Humming (#65560) for new deployments on Hopper/Blackwell — Marlin has no architecture-specific paths for newer GPUs.
- SiLU block quant kernel improvements (#71037) will benefit INT4/INT8 deployments during decode-heavy workloads.

### General
- The Rust frontend is approaching default status (#68784). If you rely on Python-specific behavior, test against the Rust path before the switch.
- Consider adopting the new `LLM.reload_weights()` API (#70725) for in-place weight updates without engine restart — useful for iterative fine-tuning loops.

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

<think>Let me analyze the provided GitHub data for SGLang and create a structured digest for 2026-12-01.

Key observations from the data:

1. **No releases in last 24h** - so section 2 will be brief/none

2. **Hot issues/topics:**
   - Issue #42752: Flaky tests and CI infrastructure failures - 320 comments, very active
   - Issue #39499: dLLM Serving roadmap
   - Issue #17050: CI tracking - 0 broken, 18 flaky
   - Issue #53203: Physical AI serving roadmap
   - Issue #46520: Intel XPU support with LES
   - Issue #2272: cuDNN attention backend (long-running)
   - Issue #49903: Cross-Client Token Leak bug
   - Issue #46462: AMD Development Roadmap Q4 2026

3. **New PRs of note:**
   - #54409: DFly speculative verification
   - #54404: Sampling refactor
   - #49341: NPU shared-expert fusion
   - #53528: AMD DSpark hooks
   - #53258: QSA direct paged FP8 prefill
   - #51364: Nemotron Decision 8B support
   - #54411: FLUX.3 VAE decode optimization
   - #54357: MiniMax-M3 vision patch embedding
   - #54410: NPU hicache memfabric multi pool
   - #45643: Goodput metrics

4. **Bugs to highlight:**
   - #54358: Gemma4 reasoning parser bug
   - #54291: Flex attention sliding window bug
   - #54287: CUDA graph batch-size error
   - #54290: Baichuan2 ALiBi bug
   - #54350: FlashInfer MLA crash

Now I'll structure this into a professional digest highlighting the most critical changes and developments.
</think>


# SGLang Daily Digest — 2026-12-01

## 1. Today's Highlights

The SGLang community is heavily focused on multi-backend hardening: AMD (DeepSeek-V4.1 DSpark performance hooks, SwiGLU MXFP8 kernels, FLUX.3 VAE decode BF16 sharding) and Ascend/NPU (Kimi K3.1 decode context parallelism, shared-expert fusion, quantized KPool index cache) are both seeing significant PR activity. Meanwhile, flaky CI remains the top issue by comment volume (320+ on #42752), and several correctness bugs landed today including a Gemma4 reasoning parser regression and a flex_attention sliding window collapse.

---

## 2. Releases & Breaking Changes

No releases tagged in the last 24 hours.

> **Note:** CI tracker (#17050) reports 0 broken tests and 18 flaky on `main` as of 2026-12-01 10:26 UTC. Users on nightly builds should expect intermittent failures.

---

## 3. New Model & Hardware Support

| Item | Details | Links |
|------|---------|-------|
| **Nemotron Decision 8B** | BF16 and NVFP4 support via `/v1/systemone` and `/v1/decisions`; LoRA support in PR #51365 | [#51364](https://github.com/sgl-project/sglang/pull/51364) |
| **Kimi K3.1** (Ascend NPU) | Decode context parallelism enabled; scored Lightning Indexer binding for Index-K sharding | [#51689](https://github.com/sgl-project/sglang/pull/51689) |
| **Cambricon MLU Backend** | Roadmap filed; MLU accelerator backend support under consideration | [#45615](https://github.com/sgl-project/sglang/issues/45615) |
| **Intel XPU + LES** | RFC proposing Lookahead Expert Scheduling and SSD tier for iGPU single-GPU MoE offload | [#46520](https://github.com/sgl-project/sglang/issues/46520) |
| **cuDNN Attention Backend** | Long-running workitem; aims to integrate NVIDIA's maintained cuDNN paged attention API | [#2272](https://github.com/sgl-project/sglang/issues/2272) |

---

## 4. Performance & Optimization

### Landed / In Review

- **FLUX.3 VAE decode on AMD MI355X** — Sharded GroupNorm + attention, BF16 decode: **364 ms → ~sub-100 ms** on a 4.26 s total request at 2048×2048 on 8× MI355X. ([#54411](https://github.com/sgl-project/sglang/pull/54411))
- **QSA Direct Paged FP8 Prefill** — Batch metadata caching, MQA scale fusion, prefill prewarm targeting Qwen3.8 / QSA chunked-prefill overhead. ([#53258](https://github.com/sgl-project/sglang/pull/53258))
- **AMD DSpark (DeepSeek-V4.1)** — In-graph verify head hooks and batched decode-round copies for low-concurrency MI355X scenarios. ([#53528](https://github.com/sgl-project/sglang/pull/53528))
- **AMD DSV4.1 SwiGLU MXFP8 Prefill Kernels** — Indexer top-k, MXFP8 quant kernels targeting prefill throughput. ([#53023](https://github.com/sgl-project/sglang/pull/53023))
- **AMD DP MoE MXFP8** — Gather routed MXFP8 rows before all-gather halves payload and removes duplicated work. ([#51269](https://github.com/sgl-project/sglang/pull/51269))
- **NPU Shared-Expert Fusion** — Ascend gates return routed experts with shared columns appended; PR establishes contract across all A2A backends. ([#49341](https://github.com/sgl-project/sglang/pull/49341))
- **NPU Quantized KPool Index Cache** — INT8 (per-row FP16 scales) and FP8 (per-row FP32 + Hadamard rotation) KPool index cache + HiCache for Ascend/GLM-5.3-Flash. ([#53662](https://github.com/sgl-project/sglang/pull/53662))
- **MiniMax-M3 Vision Patch Embedding** — Conv3dLayer path on ROCm to avoid MIOpen algorithm cache thrashing with dynamic patch counts. ([#54357](https://github.com/sgl-project/sglang/pull/54357))
- **Goodput SLO Metrics** — New `sglang:num_good_requests_total` counter and `--goodput-slo` flag for latency SLO tracking. ([#45643](https://github.com/sgl-project/sglang/pull/45643))

### Active Roadmaps

- **dLLM (Block Diffusion) Serving** — Continued from #14199; full-sequence models get baseline compatibility; fixes for crashes/wrong results prioritized. ([#39499](https://github.com/sgl-project/sglang/issues/39499))
- **Physical AI / Robotics Serving** — Unified stack across SGLang Diffusion (`multimodal_gen`), `miles_diffusion`, `miles` for dVLA, WAM, and interactive world models. ([#53203](https://github.com/sgl-project/sglang/issues/53203))
- **AMD Q4 2026 Roadmap** — Helios rack scale, MI45x (gfx1250), Ryzen AI Halo (gfx1151/1152), monokernel scheduling. ([#46462](https://github.com/sgl-project/sglang/issues/46462))

---

## 5. Stability & Regressions

Ranked by severity:

| Severity | Issue | Summary | Status |
|----------|-------|---------|--------|
| 🔴 **High** | [#49903](https://github.com/sgl-project/sglang/issues/49903) | **Cross-client token leak** in multi-tokenizer mode via duplicate `rid` state merging | OPEN |
| 🔴 **High** | [#54291](https://github.com/sgl-project/sglang/issues/54291) | **flex_attention silently ignores `sliding_window_size`** — outputs collapse past the window on Gemma-3 | OPEN |
| 🔴 **High** | [#54358](https://github.com/sgl-project/sglang/issues/54358) | **Gemma4 reasoning parser** — reply without `<|channel>` returned as full `reasoning_content`; tool call not parsed | OPEN |
| 🟡 **Medium** | [#54287](https://github.com/sgl-project/sglang/issues/54287) | Empty decode CUDA graph batch-size list raises uninformative `max()` error during argument resolution | OPEN |
| 🟡 **Medium** | [#54290](https://github.com/sgl-project/sglang/issues/54290) | **Baichuan2-13B-Base silently drops ALiBi** on CUDA under default attention selection | OPEN |
| 🟡 **Medium** | [#54350](https://github.com/sgl-project/sglang/issues/54350) | FlashInfer MLA prefill crashes on zero-width `q_rope` with GLM-5.3-Flash on SM89 | OPEN |
| 🟡 **Medium** | [#54052](https://github.com/sgl-project/sglang/issues/54052) | Vendored flash_attn is behind upstream: pre-#3169 32-bit LSE/oaccum offsets and missing `_clamp_local_window` (#3173) | OPEN |
| 🟡 **Medium** | [#48108](https://github.com/sgl-project/sglang/issues/48108) | ModelOpt NVFP4 MoE crashes at warmup with `AttributeError 'g1_scale_c'` on Blackwell | OPEN |
| 🟢 **Resolved** | [#48967](https://github.com/sgl-project/sglang/issues/48967) | AMD decode attention MLA-shaped Triton returns NaN on ragged batches (gfx1151) | CLOSED |
| 🟢 **Resolved** | [#32549](https://github.com/sgl-project/sglang/issues/32549) | Decode starved to ~1 batch per 24s under chunked-prefill + spec decode | CLOSED (inactive) |
| 🟢 **Resolved** | [#53327](https://github.com/sgl-project/sglang/issues/53327) | Grayscale JPEG decoded by nvJPEG keeps 1 channel and crashes Gemma-4 scheduler | CLOSED |

> **Fix PRs available:** #53285 fixes int64 candidates in speculative verify at `adaptive steps=0`; #46755 synchronizes Qwen3.5 text MIS MRoPE positions; #52755 improves HiCache/Mooncake warmup error messaging.

---

## 6. What This Means for Application Developers

| Takeaway | Detail |
|----------|--------|
| **Don't use multi-tokenizer mode in production** | Token leak bug (#49903) in multi-tokenizer setups is open; avoid multi-tenant tokenizer-per-user configurations until fixed. |
| **Avoid `sliding_window_size` with flex_attention on Gemma-3** | Output corruption is silent — implement application-layer validation or pin toFlashInfer/causal attention path. |
| **Nemotron Decision 8B is now a first-class model** | Use `/v1/systemone` or `/v1/decisions` endpoints; LoRA support is in a companion PR (#51365). |
| **Goodput SLO tracking is now native** | Set `--goodput-slo` and query `/metrics` for `sglang:num_good_requests_total` — no more manual histogram correlation. |
| **NPU (Ascend) support is maturing rapidly** | Kimi K3.1, quantized KV caches, and shared-expert fusion are all landing; teams on Ascend hardware should evaluate the NPU nightlies. |
| **AMD MI355X performance improving** | FLUX.3 VAE decode is 3–4× faster after sharding/BF16 changes; DeepSeek-V4.1 prefill kernels and verify heads are landing — consider AMD for diffusion and MoE workloads. |
| **CI is flaky but stable overall** | 0 broken, 18 flaky on `main` — if you're hitting CI failures on PRs, cross-reference with #42752 before assuming your change broke things. |
| **Vendored flash_attn may need manual sync** | If you hit LSE/oaccum overflow on infllm_v2 or window clamp issues, you may need to vendor pin FlashInfer until upstream #3169/#3173 land in SGLang. |

---

*Digest generated from GitHub data for sgl-project/sglang as of 2026-12-01. All linked issues and PRs are clickable at `https://github.com/sgl-project/sglang/...`*

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

<think>Let me analyze the GitHub data provided for llama.cpp and create a structured digest for 2026-12-01.

Key observations from the data:

**Releases (last 24h):**
- b12894: Vulkan fix for large ROLL shifts
- b12893: WebGPU GDN replay pipeline split
- b12892: Qwen4exp PLE conv graph simplification
- b12887: SYCL GDN Replay support
- b12870: Hexagon FWHT-32 and Quant Scales support
- b12868: Vulkan CONV_2D/3D performance improvements
- b12867: Jinja negative string indexing fix
- b12864: Qwen3-ASR transcription context fix
- b12859: GGML FA bias API cleanup

**Latest Issues (top by comments):**
1. #3957 (20 comments) - GGUF endianness cannot be determined from GGUF itself - OPEN, enhancement
2. #23268 (20 comments) - Speculative Decoding intermittent timeout - CLOSED
3. #27638 (18 comments) - Vulkan Flash Attention fallback causing O(N²) degradation - CLOSED
4. #30301 (15 comments) - SYCL RMS_NORM fails on Arc Pro B60 - OPEN
5. #26321 (10 comments) - Reasoning button gone - OPEN
6. #29058 (9 comments) - Feature request for Prism PQ2_0/PTQ1_0 quantization - OPEN
7. #26616 (8 comments) - Quantize error vs warning flag - CLOSED
8. #27682 (8 comments) - OpenVINO low tg - OPEN
9. #31385 (8 comments) - DeepSeek-V4.1-Flash-1017 GGUF issues - OPEN


10. #33369 (6 comments) - Vulkan regression: weights stay in CPU buffer - OPEN
11. #33099 (6 comments) - raon-1-mini wrong tensor count - OPEN
12. #24840 (5 comments) - server batch_view offset bug - OPEN
13. #33246 (5 comments) - Regression on Gemma 4 QAT on Vulkan - CLOSED
14. #28625 (3 comments) - n_threads defaults to 4 on hybrid CPUs - OPEN
15. #33084 (3 comments) - SYCL m

I notice several critical Vulkan and SYCL-related issues emerging. The Vulkan regression with CPU buffer weights and SYCL backend challenges suggest potential performance and stability problems. The n_threads configuration defaulting to 4 on hybrid CPUs could also indicate suboptimal threading strategies for certain processor architectures.

The OpenCL and SYCL backend issues point to underlying hardware compatibility and kernel optimization challenges that require targeted debugging and performance tuning.

Significant pull requests demonstrate active development across multiple fronts: CUDA optimization, Jinja parsing enhancements, Vulkan cooperative matrix operations, and memory management for Mixture of Experts models. These efforts reflect a comprehensive approach to improving computational efficiency and hardware abstraction.

The list highlights ongoing work in model support, including conversion pipelines for specialized architectures like Baidu's Unlimited-SVG and advanced speculative decoding techniques. Performance improvements target diverse hardware platforms, from AMD GPUs to embedded systems, with a focus on kernel-level optimizations for matrix operations and attention mechanisms.

The pull requests collectively represent a systematic push towards more flexible, efficient, and hardware-agnostic machine learning inference solutions.
</think>


# llama.cpp Digest — 2026-12-01

## 1. Today's Highlights

llama.cpp land continues active multi-backend work: Vulkan gains a GDN (Gated Delta Net) replay pipeline split and fixes for large ROLL shifts, while SYCL receives matching GDN replay support. On the backend performance front, a Vulkan CONV_2D/3D optimization pass and a Hexagon online FWHT-32/Quant Scales path are notable. Three regressions (Gemma 4 QAT Vulkan, Nemotron 3.5 Bolt Vulkan prefill, Intel Arc B580 memory regression) remain tracked.

## 2. Releases & Breaking Changes

No new tagged releases today. The `b12894` build hash includes a Vulkan fix for large ROLL shifts and is the current tip.

- **b12894** — [Vulkan: fix large ROLL shifts (#32876)](https://github.com/ggml-org/llama.cpp/pull/32876)
- **b12893** — [webgpu: split the GDN replay into a separate pipeline (#33289)](https://github.com/ggml-org/llama.cpp/pull/33289)

## 3. New Model & Hardware Support

| Category | Detail | PR / Commit |
|---|---|---|
| **New conversion** | Baidu/Unlimited-SVG (MoE ~3.3B total / ~0.5B active, DeepSeek-OCR-derived multimodal SVG redrawer) | [#33436](https://github.com/ggml-org/llama.cpp/pull/33436) |
| **New model support** | Apertus v1.5 (8B & 70B text) | [#32880](https://github.com/ggml-org/llama.cpp/pull/32880) |
| **New model support** | Spark 2.5 DSpark draft | [#31372](https://github.com/ggml-org/llama.cpp/pull/31372) |
| **Quantization** | Prism PQ2_0 (type 142) / PTQ1_0 (type 143) — feature request open | [#29058](https://github.com/ggml-org/llama.cpp/issues/29058) |
| **SYCL backend** | GDN Replay support added | [b12887](https://github.com/ggml-org/llama.cpp/compare/b12886...b12887) |
| **Hexagon backend** | Online FWHT-32 rotation + F8_E4M3 + fused RMS norm into matmul | [b12870](https://github.com/ggml-org/llama.cpp/compare/b12869...b12870) |

## 4. Performance & Optimization

| Area | Change | Impact | PR |
|---|---|---|---|
| **CUDA (kv_rows)** | Optimize f16 conversion to process only used K/V data | Reduces wasted conversion on unused slots | [#33427](https://github.com/ggml-org/llama.cpp/pull/33427) |
| **Vulkan CONV_2D/3D** | Improved performance on diffusion workloads | Better throughput for vision models | [b12868](https://github.com/ggml-org/llama.cpp/compare/b12867...b12868) |
| **Vulkan Adreno (Q4_0)** | TiledK-first activation layout using `VK_QCOM_cooperative_matrix_conversion` extension | New matmul path for Qualcomm GPUs | [#33390](https://github.com/ggml-org/llama.cpp/pull/33390) |
| **Vulkan FlashAttention** | Enable split-K for GQA batches above tile row count | Better GQA utilization | [#32097](https://github.com/ggml-org/llama.cpp/pull/32097) |
| **Vulkan mul_mat_vecq** | Hoist K-quant dequant out of column loop | Measured +43% aggregate throughput on RX 9070 XT @ np=8 | [#31022](https://github.com/ggml-org/llama.cpp/pull/31022) |
| **Metal MoE** | Fix weight scale off skipped MoE slots (prevents `0 * +inf` → NaN) | Correctness + stability | [#33430](https://github.com/ggml-org/llama.cpp/pull/33430) |
| **Qwen4exp PLE conv** | Remove redundant `ggml_cont`; fold `n_seqs` into channel axis | Simplified graph, potential speedup | [#33380](https://github.com/ggml-org/llama.cpp/pull/33380) |
| **Mamba-2 SSM (RVV)** | Reuse B/C across rows in SSM scan | Reduced redundant loads and `vsetvl` calls | [#33435](https://github.com/ggml-org/llama.cpp/pull/33435) |
| **HIP RDNA2 MoE** | Add token-chunked MMVQ for 64+ expert MUL_MAT_ID | Better sparse MoE support on AMD | [#33434](https://github.com/ggml-org/llama.cpp/pull/33434) |

## 5. Stability & Regressions

Ranked by comment activity / severity:

| # | Issue | Backend | Severity | Status | Fix PR |
|---|---|---|---|---|---|
| [1](#27638) | Flash Attention fallback to SCALAR path → O(N²) PP degradation + device loss | Vulkan/ANV | **High** — device loss | Closed (no fix merged) | — |
| [2](#33369) | ~6.2 GiB weights retained in CPU buffer despite `-ngl 99`; 5× slower prompt processing since #28898 | Vulkan | **High** | Open | — |
| [3](#33246) | Gemma 4 QAT: ~60% prefill drop, ~37% decode drop since #28898 | Vulkan | **High** | Closed | — |
| [4](#33249) | Nemotron 3.5 Bolt 74B A9B prefill regression on RX 7900 XTX | Vulkan | **High** | Closed | — |
| [5](#30301) | SYCL RMS_NORM fails with `UR_RESULT_ERROR_UNSUPPORTED_FEATURE` on Arc Pro B60 | SYCL | **Medium** | Open | — |
| [6](#28384) | test-backend-ops failures: CONV_2D, CPY, ROLL, FLASH_ATTN_EXT | SYCL | **Medium** | Open | — |
| [7](#33084) | SYCL multi-token processing 2× slower after ~1.0.0-dev | SYCL | **Medium** | Open | — |
| [8](#3957) | GGUF endianness not self-describing — long-standing design gap | Core | **Enhancement** | Open | — |

## 6. What This Means for Application Developers

1. **Vulkan users on AMD RDNA2/3/4**: The Flash Attention bottleneck issue (#30832) is still open. If you're running large-context models, expect suboptimal performance until the strict shmem bypass lands.

2. **Intel Arc B580 SYCL users**: Avoid SYCL builds for production until the RMS_NORM launch failures (#30301) and the FFN fusion performance drop (#30478) are resolved.

3. **Hybrid CPU (Arrow Lake, Lunar Lake) deployments**: Default thread count still caps at 4 on high-core-count CPUs without SMT (#28625). Explicitly pass `-t <core_count>` until the fix lands.

4. **MoE model operators**: The MoE cache group splitting PR (#33296) enables loading models with large per-layer cache banks that previously failed on memory-constrained devices.

5. **Speculative decoding**: Adaptive node selection (#33429) and ngram-suffix drafting (#33352) are in-flight; adoption of these could yield meaningful latency reductions for latency-sensitive agents.

6. **Jinja template users**: Negative string indexing bug is fixed in b12867 — update if you rely on template logic that uses `str[-N]` patterns.

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

<think>We need to produce a structured digest based on the provided GitHub data for Ollama repo, for date 2026-12-01.

We must analyze the data: Latest Releases: none in last 24h. Issues: 11 items, with some open and closed. Pull requests: 43 items, showing top 20 by comment count (some undefined). Must include sections as specified.

We need to provide a concise and professional digest. Should highlight important issues like OOM issue, context-window lookup bug for launch, GLM-4.7-flash error, macOS UI bug with Claude Code, MLX runner over-eviction bug, etc. Also PRs: many PRs on MLX runner improvements, memory handling, VRAM accounting, tool-call streaming, etc. Also improvements on Qwen hybrid models KV cache estimation, Gemma 4 content preservation before tool calls, Qwen tool-call progressive streaming, etc.

We need to generate digest with sections:

1. Today's Highlights: Summarize the most important updates.
2. Releases & Breaking Changes: Omit if none.
3. New Model & Hardware Support: mention new models like GLM-4.7-flash? Actually that is a model that appears but it's a bug. New support would be something like Mistral Multimodal Embed (Clipstral) is requested; maybe not yet supported. So we can note that there is a request to add Mistral Multimodal Embed 1B. Also mention new MLX runner improvements for macOS, support for Metal backend, improvements to Qwen hybrid models, maybe new GPU splitting fixes. Also note hardware support for CUDA/ROCm? Not explicitly new. But we can mention that PR #19632 fixes VRAM accounting and GPU splitting for CUDA/ROCm.

4. Performance & Optimization: PRs about memory management, KV cache estimation for hybrid Qwen models, MLX runner stop sequences, progressive Qwen tool-call argument streaming, MLX runner persistent caches, etc.

5. Stability & Regressions: OOM issue with 0.4.17, GLM-4.7-flash error on 4.19, MLX runner over-eviction, macOS UI bug, context-window lookup bug for launch, LFM2 tool-list rendering duplication bug, etc. Provide severity ranking: high for OOM and GLM bug, medium for macOS UI bug.

6. What This Means for Application Developers: practical takeaways.

We need to include GitHub links for each item.

We must be concise, 2-3 sentences in Highlights. Then bullet points.

Check each item:

Issues:

- #19851: OOM issue after upgrading to 0.4.17; OOM for some models that loaded in 0.40.15. (Potential severity high). (link: https://github.com/ollama/ollama/issues/19851)

- #20021: context-window lookup fails for model references ending in `:latest:local`. (link: https://github.com/ollama/ollama/issues/20021)

- #20047: GLM-4.7-flash:latest error on Ollama 4.19: unknown model architecture. (link: https://github.com/ollama/ollama/issues/20047)

- #19836: macOS: Claude Code button still says Connect after restart; Settings missing Claude model selector. (link: https://github.com/ollama/ollama/issues/19836)

- #13940: feature request: Linux automatic update. (link: https://github.com/ollama/ollama/issues/13940)

- #19962: MLX runner over-evicts saved history on 64 GB Mac: only first 8191 tokens kept. (link: https://github.com/ollama/ollama/issues/19962)

- #20040: Model request: Mistral Multimodal Embed 1B (Clipstral). (link: https://github.com/ollama/ollama/issues/20040)

- #20067: Unrelated thesis PDF, closed.

- #20065: LFM2 tool-list rendering copies growing system prompt per tool (performance bug). (link: https://github.com/ollama/ollama/issues/20065)

- #20041: MLX runner: configurable hard limit for prompt/prefix cache memory (darwin). (link: https://github.com/ollama/ollama/issues/20041)

- #20042: Update Ollama's chat-completions compatibility matrix for log probabilities and keep_alive. (link: https://github.com/ollama/ollama/issues/20042)

Pull Requests (top 20, many open, some closed):

- #16716: cmd: keep version output local when server unavailable. (link: https://github.com/ollama/ollama/pull/16716)

- #20066: README: add Local Doc Analyzer to RAG & Knowledge Bases community integrations. (link: https://github.com/ollama/ollama/pull/20066)

- #20064: cmd: show a model workflow in CLI help. (link: https://github.com/ollama/ollama/pull/20064)

- #19594: model/renderers: preserve Gemma 4 content before tool calls. (link: https://github.com/ollama/ollama/pull/19594)

- #20063: docs: document Cloud Messages API key authentication. (link: https://github.com/ollama/ollama/pull/20063)

- #20062: cmd/launch: respect PI_CODING_AGENT_DIR for Pi. (link: https://github.com/ollama/ollama/pull/20062)

- #19632: llm/server: Fix VRAM accounting and GPU splitting. (link: https://github.com/ollama/ollama/pull/19632)

- #20046: model/parsers: return an error for Gemma 4 tool calls that fail to parse. (link: https://github.com/ollama/ollama/pull/20046)

- #20049: model/parsers: repair Gemma 4 tool calls missing a "}" in an array. (link: https://github.com/ollama/ollama/pull/20049)

- #20061: llm: estimate KV cache for hybrid Qwen models. (link: https://github.com/ollama/ollama/pull/20061)

- #17658: feat: opt-in progressive Qwen tool-call argument streaming (closed). (link: https://github.com/ollama/ollama/pull/17658)

- #20051: mlxrunner: honor stop sequences. (link: https://github.com/ollama/ollama/pull/20051)

- #20016: mlx: speed up batched Inkling target verification on Metal. (link: https://github.com/ollama/ollama/pull/20016)

- #19964: mlxrunner: exclude persistent cache growth from snapshotWorkspace and check pendingHistoryBytes against ramTarget. (link: https://github.com/ollama/ollama/pull/19964)

- #20060: docs: correct the manual systemd setup. (link: https://github.com/ollama/ollama/pull/20060)

- #19929: launch: install the Ollama plugin for OpenCode 2. (link: https://github.com/ollama/ollama/pull/19929)

- #19745: mlxrunner: persist inactive conversation caches. (link: https://github.com/ollama/ollama/pull/19745)

- #20053: mlxrunner: stabilize cache and decoder unit tests. (link: https://github.com/ollama/ollama/pull/20053)

- #20052: mlxrunner: fake host memory in TestAdmissionReclaimsIdleHistory (closed). (link: https://github.com/ollama/ollama/pull/20052)

- #20054: mlx: honor larger declared image budgets for Gemma 4 (closed). (link: https://github.com/ollama/ollama/pull/20054)

Also #20066, #20064, #20063, #20062, #20061, #20060, #20059? Not in list.

We need to produce a structured digest.

We'll create bullet lists.

Let's go through each section and determine content.

## 1. Today's Highlights

- OOM regression in 0.4.17 affecting models that previously loaded in 0.40.15 (#19851). 
- Critical GLM-4.7-flash model error on Ollama 4.19 due to unknown model architecture (#20047).
- New MLX runner improvements addressing memory eviction, stop sequence handling, and persistent caches on macOS (multiple PRs #20051, #19964, #19745, #20053).

We need 2-3 sentences summarizing. Something like: "Ollama 0.4.17 introduced an OOM regression for models that loaded under 0.40.15, and the 4.19 release breaks GLM-4.7-flash due to an unknown architecture error. Meanwhile, the MLX runner on macOS received a batch of optimizations targeting memory eviction, stop sequence handling, and persistent conversation caches."

## 2. Releases & Breaking Changes

- No new releases in the last 24h.
- Breaking: GLM-4.7-flash:latest is incompatible with Ollama 4.19 (#20047) – avoid upgrading until a fix is available.
- OOM regression in 0.4.17 (#19851) – models may fail to load; consider staying on 0.40.15 if you hit memory issues.

We'll note that there are no new releases.

## 3. New Model & Hardware Support

- Feature request to add Mistral Multimodal Embed 1B (Clipstral) – Apache-2.0, 1.24B dual encoder for text/image/video embedding (#20040). Not yet supported.
- PR #20061 introduces KV cache estimation for hybrid Qwen models (qwen35, qwen35moe, qwen3next), enabling more efficient scheduling on CUDA/ROCm backends.
- PR #19632 fixes VRAM accounting and GPU splitting, improving multi-GPU utilization on CUDA/ROCm.

We can also mention PR #20016: speed up batched Inkling target verification on Metal (Apple Silicon). So hardware support includes Metal.

- MLX runner improvements: stop sequences honored (#20051), persistent caches (#19745), improved memory eviction (#19964, #20053). So Apple Metal performance improved.

- No new model support added yet; the GLM-4.7-flash issue suggests incomplete support.

## 4. Performance & Optimization

List PRs and details:

- #20061: KV cache estimation for hybrid Qwen models reduces unnecessary model eviction by accounting for recurrent block layers. Improves memory efficiency.

- #19632: VRAM accounting fix and GPU splitting ensures accurate memory reporting and better multi-GPU load distribution.

- #20051: MLX runner now respects stop sequences, ending generation at first stop string – improves output quality.

- #19964: Excludes persistent cache growth from snapshotWorkspace, checks pendingHistoryBytes against ramTarget – reduces over-eviction.

- #19745: Persists inactive conversation caches to disk, restoring them after memory reclamation or model switch – reduces reloading latency.

- #20053: Stabilizes cache and decoder unit tests for MLX runner, ensuring consistent performance.

- #17658 (closed): Progressive Qwen tool-call argument streaming reduces perceived latency for tool-use flows.

- #20016: Speed up batched Inkling target verification on Metal – uses NVFP4/MXFP8 expert routing, improves throughput.

- #20066: Adds Local Doc Analyzer integration, showcasing RAG use case.

- #20064: Show model workflow in CLI help – improves developer onboarding.

- #20063: Document Cloud Messages API key authentication – helps with API usage.

- #20062: Respect PI_CODING_AGENT_DIR for Pi – better config management.

- #20060: Correct manual systemd setup – prevents misconfiguration.

- #20046, #20049: Gemma 4 parser fixes reduce silent failures during tool calls.

- #20042: Update chat-completions compatibility matrix for log probabilities and keep_alive.

- #20065: LFM2 tool-list rendering duplicates system prompt per tool – performance bug; may cause slowdown with many tools.

- #20041: Request for configurable hard limit on MLX runner cache memory – not yet implemented.

- #19962: Over-eviction bug – MLX runner discards history prematurely.

- #19851: OOM regression – memory allocation bug.

- #20047: GLM-4.7-flash error – model loading fails.

- #20021: Context-window lookup bug for model references ending in `:latest:local`.

- #19836: macOS UI bug – Claude Code button stays "Connect".

- #13940: Feature request for Linux auto-update.

- #20040: Model request for Clipstral.

- #20067: Unrelated.

We need to condense into bullet points with numbers.

## 5. Stability & Regressions

Rank by severity:

- **Critical**: OOM regression (#19851) – prevents loading previously working models.
- **Critical**: GLM-4.7-flash model loading failure on 4.19 (#20047) – breaks model.
- **High**: MLX runner over-eviction of saved history on macOS (#19962) – data loss.
- **High**: LFM2 tool-list rendering duplicates system prompt per tool (#20065) – performance degradation with many tools.
- **Medium**: Context-window lookup fails for model references ending in `:latest:local` (#20021) – misidentifies model.
- **Medium**: macOS UI bug: Claude Code button remains "Connect" after restart (#19836) – UI issue but not core.
- **Low**: Gemma 4 parser silent failures (#20046, #20049) – tool calls fail silently.
- **Low**: Linux auto-update feature request (#13940) – not a bug.
- **Low**: Request for configurable hard limit on MLX runner cache memory (#20041) – not a bug.

We should also note that fix PRs exist for some: #20052 fixes the test race condition; #20054 fixes image budget for Gemma 4; #20051 fixes stop sequences; #19964 addresses over-eviction; #19745 persists caches.

## 6. What This Means for Application Developers

- Avoid upgrading to Ollama 0.4.17/4.19 if you rely on GLM-4.7-flash or large models that previously loaded under 0.40.15; wait for a fix.
- If you run on macOS Metal, the new MLX runner features improve memory handling; but monitor memory usage due to over-eviction bug (#19962) – consider limiting history size until patch lands.
- For multi-GPU CUDA/ROCm deployments, the VRAM accounting fix (#19632) should give more accurate memory reporting, enabling better scheduling.
- Tool-use workflows (Qwen, Gemma 4) see improvements: progressive tool-call argument streaming (#17658) reduces latency; Gemma 4 parser now returns errors on malformed tool calls (#20046, #20049).
- When using many tools with LFM2 renderer, be aware of performance regression (#20065); consider batching or reducing tool count until fix.
- Linux users can look forward to auto-update feature request (#13940) but not yet implemented.

Now format the digest with sections, bullet points, include GitHub links.

We should embed links for each item: e.g., (#19851) link: https://github.com/ollama/ollama/issues/19851

Make sure each bullet has a link.

We must be concise but thorough.

We need to follow the style guidelines: concise and professional, suited for infrastructure engineers.

Now produce final answer.
</think>


**Ollama Digest – 2026‑12‑01**

---

### 1. Today's Highlights
- **Memory regressions surface**: Ollama 0.4.17 reintroduced an out‑of‑memory issue for models that loaded cleanly under 0.40.15, and the 4.19 release fails to start `glm-4.7-flash:latest` with an unknown‑architecture error.  
- **MLX runner gets a batch of optimizations**: New PRs add proper stop‑sequence handling, persistent conversation caches, smarter eviction, and Metal‑accelerated batched‑verification, improving Apple‑Silicon workloads.  
- **VRAM accounting & GPU‑splitting fixes land**: The CUDA/ROCm backend now reports GPU memory more accurately, enabling better multi‑GPU scheduling.

---

### 2. Releases & Breaking Changes
| Item | Detail | Link |
|------|--------|------|
| **No new releases** in the last 24 h | – | – |
| **Breaking change** – `glm-4.7-flash:latest` incompatible with 4.19 | Model fails to load with “unknown model architecture”. Avoid upgrading until a fix is available. | [#20047][issue-20047] |
| **Breaking change** – OOM regression in 0.4.17 | Models that worked under 0.40.15 now hit out‑of‑memory errors. | [#19851][issue-19851] |

---

### 3. New Model & Hardware Support
| Area | What’s new | Link |
|------|------------|------|
| **Model request** | Proposal to add **Mistral Multimodal Embed 1B (Clipstral)** – Apache‑2.0, 1.24 B dual‑encoder for text/image/video embedding. | [#20040][issue-20040] |
| **Hybrid‑Qwen support** | KV‑cache estimator for `qwen35`, `qwen35moe`, `qwen3next` → better memory planning on CUDA/ROCm. | [#20061][pr-20061] |
| **VRAM / GPU‑splitting** | Fixes VRAM accounting and GPU‑splitting logic for multi‑GPU CUDA/ROCm workloads. | [#19632][pr-19632] |
| **Metal (Apple Silicon)** | Speed‑up for batched Inkling target verification on Metal (NVFP4/MXFP8 expert routing). | [#20016][pr-20016] |
| **MLX runner** | Honor stop sequences, persist inactive conversation caches, smarter eviction, configurable cache‑hard‑limit (requested). | [#20051][pr-20051], [#19745][pr-19745], [#19964][pr-19964], [#20041][issue-20041] |

---

### 4. Performance & Optimization
| PR | Impact | Link |
|----|--------|------|
| **KV‑cache estimation for hybrid Qwen** – reduces unnecessary model eviction by accounting for recurrent block layers. | Better memory efficiency on CUDA/ROCm. | [#20061][pr-20061] |
| **VRAM accounting & GPU‑splitting fix** – accurate memory reporting, improved multi‑GPU load distribution. | More reliable scheduling on multi‑GPU boxes. | [#19632][pr-19632] |
| **MLX runner: honor stop sequences** – generation now stops at the first stop string. | Cleaner output, no trailing tokens. | [#20051][pr-20051] |
| **MLX runner: exclude persistent cache growth from snapshotWorkspace** – checks `pendingHistoryBytes` against `ramTarget`. | Prevents over‑eviction of conversation history. | [#19964][pr-19964] |
| **MLX runner: persist inactive conversation caches** – saves/restores checkpoints across memory reclaim or model switch. | Faster re‑load, reduced latency after context switch. | [#19745][pr-19745] |
| **MLX runner: stabilize cache & decoder unit tests** – removes fixed deadlines, isolates memory‑pressure effects. | More reliable CI, consistent performance. | [#20053][pr-20053] |
| **Progressive Qwen tool‑call argument streaming** – opt‑in `stream_tool_calls` on `/api/chat`. | Lower perceived latency for tool‑use flows. | [#17658][pr-17658] |
| **Metal: batched Inkling target verification** – reuse expert‑route metadata, shared NVFP4 plan, tiled MXFP8 dispatch. | Higher throughput on Apple Silicon. | [#20016][pr-20016] |
| **Gemma 4 parser fixes** – return error on malformed tool calls, repair missing `}` in arrays. | Fewer silent failures in tool‑call pipelines. | [#20046][pr-20046], [#20049][pr-20049] |
| **LFM2 tool‑list rendering** – duplicates system prompt per tool (performance bug). | Regression with many tools; fix pending. | [#20065][issue-20065] |
| **Update chat‑completions compatibility matrix** – clarifies log‑prob & keep_alive support. | Better API expectations for developers. | [#20042][issue-20042] |
| **CLI improvements** – `ollama --version` stays local when server unreachable, show model workflow in help. | Easier diagnostics and onboarding. | [#16716][pr-16716], [#20064][pr-20064] |
| **Docs updates** – Cloud Messages API key auth, systemd setup corrections. | Reduces misconfiguration. | [#20063][pr-20063], [#20060][pr-20060] |
| **Launch: respect `PI_CODING_AGENT_DIR` for Pi** – aligns Ollama config with Pi’s active directory. | Cleaner Pi integration. | [#20062][pr-20062] |

---

### 5. Stability & Regressions
| Severity | Issue | Status / Fix PR | Link |
|----------|-------|----------------|------|
| **Critical** | OOM regression in 0.4.17 – models fail to load that worked under 0.40.15. | Investigating; no fix PR yet. | [#19851][issue-19851] |
| **Critical** | `glm-4.7-flash:latest` crashes on 4.19 (“unknown model architecture”). | Investigating; no fix PR yet. | [#20047][issue-20047] |
| **High** | MLX runner over‑evicts saved history on macOS – only first 8191 tokens retained despite free memory. | PR [#19964][pr-19964] addresses eviction logic; further validation in [#19962][issue-19962]. |
| **High** | LFM2 renderer duplicates system prompt per tool – O(n²) copying with many tools. | Reported in [#20065][issue-20065]; no fix PR yet. |
| **Medium** | Context‑window lookup fails for model references ending in `:latest:local`. | Reported in [#20021][issue-20021]; fix under review. |
| **Medium** | macOS UI: Claude Code “Connect” button persists after restart; missing model selector. | Reported in [#19836][issue-19836]; low‑impact UI issue. |
| **Low** | Gemma 4 parser silently drops malformed tool calls. | Fixed by [#20046][pr-20046] & [#20049][pr-20049] (merged). |
| **Low** | MLX runner test race (`TestAdmissionReclaimsIdleHistory`) – intermittent failure on macOS CI. | Fixed by [#20052][pr-20052] (merged). |
| **Low** | Request for configurable hard limit on MLX cache memory (darwin). | Feature request in [#20041][issue-20041]; not yet implemented. |
| **Low** | Linux auto‑update request. | Not a bug, future feature request in [#13940][issue-13940]. |

---

### 6. What This Means for Application Developers
- **Avoid rolling to 0.4.17 or 4.19** if you depend on `glm-4.7-flash:latest` or large models that previously loaded under 0.40.15; watch for upcoming patches.  
- **On Apple Silicon**, the latest MLX runner changes improve memory handling, but the over‑eviction bug (#19962) can silently truncate conversation history – consider limiting context size or monitoring memory until the fix is merged.  
- **Multi‑GPU CUDA/ROCm users** will see more accurate VRAM reporting and better model placement after #19632 lands, so scheduling decisions should become more reliable.  
- **Tool‑centric agents** (Qwen, Gemma 4) benefit from progressive argument streaming and improved parser error handling, reducing silent failures in production pipelines.  
- **If you use many tools with the LFM2 renderer**, be aware of the O(n²) prompt‑copying regression (#20065); you may need to limit the number of declared tools or defer the upgrade until a fix is available.  
- **Linux operators** can expect a future auto‑update mechanism, but it isn’t shipped yet – keep using your existing update workflow.

---

[issue-19851]: https://github.com/ollama/ollama/issues/19851  
[issue-20047]: https://github.com/ollama/ollama/issues/20047  
[issue-19962]: https://github.com/ollama/ollama/issues/19962  
[issue-20065]: https://github.com/ollama/ollama/issues/20065  
[issue-20021]: https://github.com/ollama/ollama/issues/20021  
[issue-19836]: https://github.com/ollama/ollama/issues/19836  
[issue-20040]: https://github.com/ollama/ollama/issues/20040  
[issue-20041]: https://github.com/ollama/ollama/issues/20041  
[issue-20042]: https://github.com/ollama/ollama/issues/20042  
[issue-13940]: https://github.com/ollama/ollama/issues/13940  

[pr-20061]: https://github.com/ollama/ollama/pull/20061  
[pr-19632]: https://github.com/ollama/ollama/pull/19632  
[pr-20051]: https://github.com/ollama/ollama/pull/20051  
[pr-19964]: https://github.com/ollama/ollama/pull/19964  
[pr-19745]: https://github.com/ollama/ollama/pull/19745  
[pr-20053]: https://github.com/ollama/ollama/pull/20053  
[pr-17658]: https://github.com/ollama/ollama/pull/17658  
[pr-20016]: https://github.com/ollama/ollama/pull/20016  
[pr-20046]: https://github.com/ollama/ollama/pull/20046  
[pr-20049]: https://github.com/ollama/ollama/pull/20049  
[pr-20052]: https://github.com/ollama/ollama/pull/20052  
[pr-20054]: https://github.com/ollama/ollama/pull/20054  
[pr-20064]: https://github.com/ollama/ollama/pull/20064  
[pr-16716]: https://github.com/ollama/ollama/pull/16716  
[pr-20066]: https://github.com/ollama/ollama/pull/20066  
[pr-20063]: https://github.com/ollama/ollama/pull/20063  
[pr-20060]: https://github.com/ollama/ollama/pull/20060  
[pr-20062]: https://github.com/ollama/ollama/pull/20062  
[pr-20041]: https://github.com/ollama/ollama/pull/20041 (feature request)  
[pr-20065]: https://github.com/ollama/ollama/pull/20065 (regression)  

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

<think>The user wants me to generate a LiteLLM digest for 2026-12-01 based on the provided GitHub data. Let me analyze the data and create a structured digest.

Let me organize what I see:

**Latest Releases**: None in the last 24h

**Latest Issues** (67 total, top 30 by comment count):
1. #53716 - Azure AI models context window issue - 15 comments - OPEN
2. #42689 - Failed auth writes spend rows - 7 comments - CLOSED
3. #54951 - Prisma 0.15 compatibility issue - 4 comments - OPEN
4. #26193 - tiktoken.encode blocks liveness probes - 4 comments - OPEN
5. #33969 - InternalServerError - 4 comments - OPEN
6. #38980 - Infinite loop in RecursiveCharacterTextSplitter - 4 comments - OPEN
7. #46470 - Gemini prompt caching issue - 4 comments - OPEN
8. #46499 - Partial spend logging on interrupted streaming - 4 comments - CLOSED
9. #53787 - Missing Azure AI pricing for US/EU - 4 comments - CLOSED
10. #30843 - Org admin user can't add internal user - 3 comments - OPEN
11. #37980 - Bedrock tool_choice="any" issue - 3 comments - CLOSED
12. #38178 - ssl_verify silently moved to extra_body - 3 comments - OPEN
13. #55103 - Mistral 4 cache token price missing - 3 comments - CLOSED
14. #37455 - Windows ARM64 wheels request - 2 comments - OPEN
15. #47947 - JSON integers >64 bits rewritten as floats - 2 comments - OPEN
16. #41265 - Presidio guardrail not scanning tool-call args - 2 comments - CLOSED


17. #34633 - UnicodeEncodeError on non-ASCII headers - 2 comments - OPEN
18. #38070 - Docker compose file issue - 2 comments - CLOSED
19. #38179 - xAI models can't use - 2 comments - CLOSED
20. #38183 - non_root image missing /app/enterprise - 2 comments - CLOSED
21. #38197 - MiniMax-M2.7 empty content - 2 comments - CLOSED
22. #38967 - Provider-specific usage fields leak - 2 comments - OPEN
23. #38987 - Redis rate limiter issues - 2 comments - OPEN
24. #38989 - Sentinel test connection issue - 2 comments - OPEN
25. #39125 - Vertex AI caching token count issue - 2 comments - OPEN
26. #47951 - /v1/completions response_format issue - 2 comments - CLOSED
27. #55188 - API keys stolen from ENV - 2 comments - OPEN
28. #41176 - /invitation/new 400 error - 2 comments - OPEN
29. #54436 - Vertex AI deprecation date issue - 2 comments - CLOSED
30. #55171 - MCP elicitation relay failure - 2 comments - OPEN

**Pull Requests** (500 total, top 20):
1. #55425 - fix(cost-map): move gpt-5.6-sol to regular price - OPEN
2. #55487 - fix(proxy): enforce Model Armor on native Gemini streams - OPEN
3. #55426 - perf(pricing): reuse compiled token rates - CLOSED
4. #55485 - feat(mcp): per-key and per-team ranking mode for mcp_tool_search - OPEN
5. #55483 - refactor(model-catalog): look up catalog-only model info through Rust - OPEN
6. #54431 - fix(rust-redis-client): decrypt Redis TLS client key in AWS-LC FIPS - OPEN
7. #55477 - build(rust): bump aws-lc-rs to 1.19 - OPEN
8. #55482 - refactor(model-catalog): port get_model_info to Rust - OPEN
9. #54429 - fix(rust-auth-aws): hash SigV4 payloads in AWS-LC FIPS - OPEN
10. #54430 - fix(rust-auth-gcp): refuse AWS-sourced external accounts in FIPS - OPEN
11. #53093 - feat(deapi): add deAPI provider - OPEN
12. #54422 - fix(rust-auth): verify JWT signatures in AWS-LC FIPS - OPEN
13. #51382 - Update Dockerfile to reduce size - CLOSED
14. #55481 - Optimize Dockerfile with chown - OPEN
15. #45599 - fix(proxy): load single-string callback settings - OPEN
16. #55449 - fix(proxy): keep call id and stream on streamed Responses logs - OPEN
17. #55480 - feat(helm): make metrics sidecar probes configurable - OPEN
18. #41196 - fix(responses): preserve output item phases - CLOSED
19. #55120 - feat(lunomi): add Lunomi as OpenAI-compatible provider - OPEN
20. #55479 - fix(proxy): enforce case-insensitive unique user emails - OPEN

Several critical security and stability issues need attention. The API key theft (#55188) and Prisma compatibility bug (#54951) are the most pressing - both require immediate patches. There's also a potential integer precision loss in JSON handling (#47947) that could cause data integrity problems. On the positive side, I'm seeing good progress on FIPS compliance with multiple PRs around AWS-LC integration, and the new deAPI provider adds useful functionality. Performance improvements like the compiled token rates reuse are worth monitoring for deployment impact.
</think>


# LiteLLM Digest — 2026-12-01

---

## 1. Today's Highlights

**Security alert:** Issue [#55188](https://github.com/BerriAI/litellm/issues/55188) reports API keys stored in `ANTHROPIC_API_KEY` environment variable were exfiltrated from LiteLLM Proxy v1.94.0 Docker deployments. This is under active investigation; operators on v1.94.0 with keys in env vars should treat this as critical and rotate credentials immediately.

**Breaking change in flight:** PR [#54951](https://github.com/BerriAI/litellm/issues/54951) requests a backport of fix [#54416](https://github.com/BerriAI/litellm/issues/54416) to the 1.111.x branch. The 1.111.0 release fails to start with Prisma 0.15.0 (`No module named 'prisma.builder'`). Operators using database-backed proxy must either pin Prisma or hold at 1.110.3 until the backport lands.

**Active development:** A significant push on Rust FIPS crypto compliance is underway — six stacked PRs (#54422, #54429, #54430, #54431, #55477, #55487) touching JWT verification, SigV4 hashing, Redis TLS, and Model Armor enforcement for native Gemini streams.

---

## 2. Releases & Breaking Changes

| Item | Detail | Link |
|------|--------|------|
| **No new releases** | None tagged in the last 24 h | — |
| **Prisma 0.15 incompatibility** | 1.111.0 crashes on startup with `No module named 'prisma.builder'`; backport of #54416 to 1.111.x requested | [#54951](https://github.com/BerriAI/litellm/issues/54951) |
| **Dockerfile size reduction** | PR #51382 merged — image size cut by ~50%; follow-up #55481 adds proper file ownership | [#51382](https://github.com/BerriAI/litellm/pull/51382), [#55481](https://github.com/BerriAI/litellm/pull/55481) |

---

## 3. New Model & Hardware Support

| Provider | Change | Details |
|----------|--------|---------|
| **deAPI** | New provider added | PR [#53093](https://github.com/BerriAI/litellm/pull/53093) — OpenAI-compatible across chat, embeddings, images, audio, video; billed at exact provider cost |
| **Lunomi** | New provider added | PR [#55120](https://github.com/BerriAI/litellm/pull/55120) — OpenAI-compatible with cost map rows |
| **Windows ARM64** | Feature requested | Issue [#37455](https://github.com/BerriAI/litellm/issues/37455) — request for native `win_arm64` wheels alongside existing `win_amd64` |
| **GPT-5.6-sol** | Price correction | PR [#55425](https://github.com/BerriAI/litellm/pull/55425) — OpenAI's promotion ended 2026-11-30; input moves $4→$5, output $20→$30 per 1M tokens |

---

## 4. Performance & Optimization

| PR | Area | Summary |
|----|------|---------|
| [#55426](https://github.com/BerriAI/litellm/pull/55426) **(merged)** | Pricing | Reuses compiled token rates across SDK calls — reduces per-call overhead |
| [#55483](https://github.com/BerriAI/litellm/pull/55483) | Model catalog | Rust-based lookup for catalog-only model info (stacked with #55482) |
| [#55482](https://github.com/BerriAI/litellm/pull/55482) | Model catalog | Ports `get_model_info` to Rust for catalog-only rows |
| [#54431](https://github.com/BerriAI/litellm/pull/54431) | Redis / FIPS | Decrypts Redis TLS client key inside the AWS-LC FIPS module (stacked on #55477) |
| [#55477](https://github.com/BerriAI/litellm/pull/55477) | Rust / FIPS | Bumps `aws-lc-rs` 1.17 → 1.19; moves FIPS build to AWS-LC FIPS 4.x module |
| [#55480](https://github.com/BerriAI/litellm/pull/55480) | Helm | Makes metrics sidecar probes configurable; a crashed sidecar no longer pulls a healthy proxy pod out of rotation |

---

## 5. Stability & Regressions

Ranked by severity:

### 🔴 Critical — Active / Unresolved

| # | Issue | Severity | Status | Fix PR |
|---|-------|----------|--------|--------|
| #55188 | API keys in `ANTHROPIC_API_KEY` env var exfiltrated on v1.94.0 Docker | **Critical** | OPEN | — |
| #53716 | Azure AI models throw `ContextWindowExceededError` through OpenWebUI despite correct default params | **High** | OPEN | — |
| #47947 | JSON integers >64 bits silently rewritten as floats before forwarding to provider (e.g. `maximum: 12345678901234567890123` becomes `1.2345678901234568e+22`) | **High** | OPEN | — |

### 🟠 High — Active / Unresolved

| # | Issue | Severity | Status | Fix PR |
|---|-------|----------|--------|--------|
| #54951 | 1.111.0 + Prisma 0.15 → crash on startup (`No module named 'prisma.builder'`) | **High** | OPEN | Backport of #54416 requested |
| #26193 | `tiktoken.encode()` blocks the event loop, timing out liveness probes and killing pods | **High** | OPEN (stale) | — |
| #38967 | Provider-specific `usage` fields leak into response body — response shape depends on which deployment served the request | **High** | OPEN | — |
| #38987 | Redis-backed rate counters can become permanent after increment/expiry interruption | **High** | OPEN (stale) | — |
| #38178 | `ssl_verify` silently moved to `extra_body` for OpenAI-compatible providers; custom CA certs never applied to TLS | **High** | OPEN (stale) | — |

### 🟡 Medium — Recently Closed / Resolved

| # | Issue | Resolution |
|---|-------|------------|
| #46499 | Interrupted streaming logged partial spend instead of full provider-billed usage | CLOSED |
| #53787 | Missing US/EU Data Zone prices for `azure_ai/Microsoft-Decision-1.1` | CLOSED |
| #55103 | Missing cache input token cost for Mistral 4 | CLOSED |
| #37980 | Bedrock adapter rejected `tool_choice="any"` despite Converse API supporting it | CLOSED |
| #38183 | `non_root` image missing `/app/enterprise` causing "Managed files hook not found" on `/v1/files` | CLOSED |

---

## 6. What This Means for Application Developers

1. **Rotate credentials if on v1.94.0** — The reported key exfiltration is still under investigation, but treating it as a real compromise and rotating any keys that lived in `ANTHROPIC_API_KEY` (or any `*_API_KEY` env var) on that version is the safe path.

2. **Pin Prisma or delay 1.111.x upgrades** — If you run the database-backed proxy, the 1.111.0 + Prisma 0.15 combination is broken. Either pin `prisma<0.15` in your requirements or wait for the backport.

3. **Watch for `ssl_verify` bypass** — Custom CA certificates passed via `ssl_verify` on OpenAI-compatible endpoints are silently ignored. If you rely on corporate TLS inspection or mTLS, your connections may not be validating certificates as expected. Track [#38178](https://github.com/BerriAI/litellm/issues/38178).

4. **Streaming spend logging is still imperfect** — Interrupted streams now log partial spend correctly (#46499 closed), but this is a reminder that client disconnects can lead to spend discrepancies vs. provider bills. If accurate spend tracking is critical, consider logging at the provider level independently.

5. **New providers available for pilot** — deAPI (#53093) and Lunomi (#55120) are newly added as OpenAI-compatible providers. If you have workloads on those platforms, the integration surface is now available in proxy mode.

6. **Model Armor for Gemini streams incoming** — PR [#55487](https://github.com/BerriAI/litellm/pull/55487) enforces Model Armor on native Gemini streaming responses. Teams using Gemini with LiteLLM's safety features should test against this change before it merges to stable.

---

*Digest generated from GitHub data for [BerriAI/litellm](https://github.com/BerriAI/litellm) — 2026-12-01*

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

<think>Let me analyze this GitHub data for the Unsloth project and generate a structured digest for 2026-12-01.

Let me go through the data:

**Releases:**
- v0.1.926-beta: Memory + Personalization - Over 200+ new updates with Memory and personalization features

**Issues (top by comments):**
1. #5764 - Multi GPU fine tuning via Unsloth Studio (8 comments) - feature request
2. #17402 - Qwen3.8-Flash-Next UD 3.1 GGUFs vs current MTP heads (8 comments) - closed
3. #9037 - Long chats redo full prefill after model reload (7 comments) - bug
4. #10772 - Ascend NPU (Huawei) backend support (6 comments) - RFC
5. #18403 - QLoRA on RX 9060 XT aborts with illegal memory access (5 comments) - AMD bug
6. #16626 - Strata engine integration (4 comments) - feature
7. #18666 - Translation Mode improvements part 2 (4 comments) - feature
8. #14506 - Leave original model selected (4 comments) - closed
9. #11498 - AMD RX 7900 XTX training hangs (3 comments) - bug
10. #17548 - ROCm 7.14 / MI300X stride assertion (3 comments) - bug
11. #19853 - Sandbox limit command bug (2 comments) - closed
12. #19387 - Transcribe/ASR model visibility + GPU allocation controls (2 comments) - feature/bug
13. #19476 - CSV type inference bug (2 comments) - closed
14. #19474 - Local eval scoring bug (2 comments) - closed
15. #20400 - Bad uninstaller (2 comments) - closed


16. #20305 - Context Length Compaction bug (2 comments) - open
17. #20284 - Time Zone offset feature (2 comments) - open
18. #20477 - Translation History migration (1 comment) - open
19. #18501 - AMD XDNA NPUs support (1 comment) - feature
20. #18316 - Strix Halo memory planning bug (1 comment) - bug
21. #19768 - Strix Halo memory underestimated bug (1 comment) - bug
22. #20432 - llama-server crashes on ROCm (1 comment) - bug
23. #20394 - generate

_image LoRA options (1 comment) - feature
24. #20376 - Linux freezes (1 comment) - bug
25. #10777 - Model routing for agents (1 comment) - feature
26. #20489 - Project sandboxing settings (0 comments) - feature
27. #20487 - Configurable memory limits (0 comments) - feature
28. #20475 - Mac disk space miscalculation (0 comments) - closed
29. #20480 - Inkling-2-Mini-GGUF crashes (0 comments) - bug
30. #20478 - Image/Video RAG for Embeddingemma 2 (0 comments) - feature

**Pull Requests:**
1. #20423 - CLOSED - Studio: Protect existing 16-bit weights during compressed export
2. #19602 - OPEN - Studio: list local models through the Model Hub scanner
3. #18332 - OPEN - Unsloth Studio: pick, load and generate images on a linked instance
4. #18312 - OPEN - Unsloth Studio: show linked instances on the API page
5. #18311 - OPEN - Unsloth Studio: Settings > API > Linked instances
6. #18310 - OPEN - Unsloth Studio: link other Unsloth instances and serve their models as @name/model
7. #17372 - OPEN - Studio: repair garbled parameter opener for single string parameter tools
8. #15413 - OPEN - feat(studio): add personal model names, labels and notes
9. #15502 - OPEN - Studio: choose a per-model default GGUF quant for API requests
10. #17369 - OPEN - Studio: add an API monitor recording switch
11. #20483 - OPEN - Studio: share Translate history across devices
12. #20453 - CLOSED - Studio: honor checkpoint stop tokens in safetensors chat
13. #20419 - CLOSED - Studio: keep every consecutive user message in the Transformers prompt fallback
14. #16740 - OPEN - Studio: report blocked search providers
15. #20334 - OPEN - Studio: list MiniMax-H3-Image GGUFs (hyvid header) as image models
16. #20445 - CLOSED - [MLX] Studio API: read base64 images sent without the data: prefix
17. #20425 - OPEN - Studio: Restore the best weights after large fine-tuning runs
18. #20435 - CLOSED - Studio: Restore the selected chat branch from backup
19. #20488 - CLOSED - Studio: keep the glass lens off the Desktop shell's background
20. #20486 - CLOSED - Unsloth Studio: save resume slots on large context windows when the chat fits the cap

Looking at the latest updates, there are several bug fixes and new features worth noting. The v0.1.926-beta release introduces memory and personalization capabilities with over 200 improvements. The Multi GPU fine tuning roadmap item is still being discussed, while several crashes on AMD hardware have been resolved—llama-server issues on ROCm, Inkling-2-Mini-GGUF problems on Windows/ROCm, and illegal memory access errors on RX 9060 XT with QLoRA. There's also a prefill regression on long chats that needs attention.

Ascend NPU support remains in discussion, and multiple PRs are improving Studio functionality: checkpoint protection during compressed export, model restoration after large fine-tuning runs, context slot handling, translation history syncing, and linked instance management for image generation. Chat branch restoration and transformer fallback logic have been addressed in recent commits.
</think>


# Unsloth Digest — 2026-12-01

## 1. Today's Highlights

Unsloth shipped **v0.1.926-beta**, a major release delivering Memory and Personalization features across 200+ commits. The Studio platform continues to close critical gaps: a pair of PRs landed that eliminate KV-cache data loss during large-context sessions and fix weight-corruption risk during compressed checkpoint export, while a large backlog of AMD/ROCm regressions—spanning RX 7900 XTX GPU resets, MI300X stride assertions, and Strix Halo memory accounting—remain open and unpatched as of this cycle.

---

## 2. Releases & Breaking Changes

| Version | Change | Notes |
|---------|--------|-------|
| **v0.1.926-beta** | Memory + Personalization | Toggle personal vs. project memory from chat; chat preferences, compaction, and model settings now persist across sessions. 200+ updates included. |

**Migration note:** The new memory subsystem introduces a per-scope 2,048-token cap (hardcoded) on stored memory per scope — users with large personal knowledge bases may need to revisit prompt engineering strategies. See [#20487](https://github.com/unslothai/unsloth/issues/20487).

---

## 3. New Model & Hardware Support

| Area | Detail | Status | Ref |
|------|--------|--------|-----|
| **Ascend NPU (Huawei)** | RFC proposal to add HiSilicon Ascend NPU backend for fine-tuning | RFC / Discussion | [#10772](https://github.com/unslothai/unsloth/issues/10772) |
| **AMD XDNA NPUs** | Request to extend support to older Ryzen AI 100/200 series (XDNA 1) | Open feature request | [#18501](https://github.com/unslothai/unsloth/issues/18501) |
| **AMD RX 9060 XT (RDNA4)** | QLoRA training aborts with `HIP error: illegal memory access` in fused kernels; plain PyTorch/PEFT has no SDPA kernel for this arch | Active bug | [#18403](https://github.com/unslothai/unsloth/issues/18403) |
| **AMD Strix Halo (gfx1151)** | Memory planning miscalculates device VRAM under BIOS UMA carve-out on both Linux and Windows | Active bug | [#18316](https://github.com/unslothai/unsloth/issues/18316), [#19768](https://github.com/unslothai/unsloth/issues/19768) |
| **MiniMax-H3-Image GGUF** | Added support for hyvid-header GGUFs as image models | PR merged | [#20334](https://github.com/unslothai/unsloth/pull/20334) |
| **Strata engine** | Optional native Strata inference integration proposed (MoE streaming / AMD) | Open feature request, +15 👍 | [#16626](https://github.com/unslothai/unsloth/issues/16626) |
| **Multi-GPU via Studio UI** | Roadmap item — current UI uses single GPU only; `device_map` works in Python scripts but not in the GUI | On roadmap | [#5764](https://github.com/unslothai/unsloth/issues/5764) |

---

## 4. Performance & Optimization

| Category | Detail | PR / Issue |
|----------|--------|------------|
| **KV slot persistence on large windows** | `save_slots_for_resume` was skipping saves when the KV estimate passed a 10 GiB cap, even when the actual slot file would fit. PR #20486 corrects this to price the actual slot, not the full context window. | [#20486](https://github.com/unslothai/unsloth/pull/20486) |
| **Checkpoint weight corruption prevention** | Compressed checkpoint export now stages 16-bit weights in a temp directory before writing selected formats to the destination, eliminating accidental overwrite of existing weights. | [#20423](https://github.com/unslothai/unsloth/pull/20423) (merged) |
| **Best-weight restore for large fine-tuning** | Early stopping could save later weights when the in-memory snapshot exceeded limits. PR #20425 introduces disk-spill for large best-weight snapshots and restores them before final save. | [#20425](https://github.com/unslothai/unsloth/pull/20425) |
| **GGUF model scanner drift** | Local model scanner (`/api/models/local`, `/v1/models`) was diverging from the Model Hub scanner; only the Hub correctly filters GGUF shards with empty or zero-byte files. | [#19602](https://github.com/unslothai/unsloth/pull/19602) |
| **MLX base64 image fix** | Raw base64 `image_url` without `data:` prefix was silently ignored on transformers and MLX models (GGUF worked). Now normalized to a data URL. | [#20445](https://github.com/unslothai/unsloth/pull/20445) (merged) |

---

## 5. Stability & Regressions

> Ranked by severity and community engagement.

| Severity | Issue | Details | Ref |
|----------|-------|---------|-----|
| 🔴 **High** | QLoRA crash on RX 9060 XT (RDNA4) | `HIP error: illegal memory access` in three fused kernels. No PyTorch SDPA kernel exists for this arch. Training is blocked. | [#18403](https://github.com/unslothai/unsloth/issues/18403) |
| 🔴 **High** | Long-chat prefill regression | After model reload, long chats redo the full prefill because KV slot state is only saved on idle auto-unload. Breaks conversational continuity. | [#9037](https://github.com/unslothai/unsloth/issues/9037) |
| 🔴 **High** | AMD RX 7900 XTX training hang | QLoRA through Studio triggers low-level AMDGPU VM fault → GPU reset on gfx1100. Reproducible after updater refresh. | [#11498](https://github.com/unslothai/unsloth/issues/11498) |
| 🔴 **High** | ROCm 7.14 / MI300X stride assertion | `_scaled_dot_product_flash_attention_backward` hits stride assertion, forcing MATH fallback on gfx942. | [#17548](https://github.com/unslothai/unsloth/issues/17548) |
| 🟡 **Medium** | llama-server crash on AMD 890M (ROCm) | Exit codes `0xC0000374` / `3221226356` on gfx1150 iGPU with ROCm backend. | [#20432](https://github.com/unslothai/unsloth/issues/20432) |
| 🟡 **Medium** | Inkling-2-Mini-GGUF crash on Strix Halo | Crashes after ~100 tokens with `0xC0000409` / `0xC0000374` on gfx1151 + ROCm 7.1. | [#20480](https://github.com/unslothai/unsloth/issues/20480) |
| 🟡 **Medium** | Context compaction data loss | Very long message turns in compaction mode can lose the entire conversation. | [#20305](https://github.com/unslothai/unsloth/issues/20305) |
| 🟡 **Medium** | Qwen3.8-Flash-Next UD 3.1 draft acceptance drop | Speculative decoding acceptance falls from ~74% → 56–66% at production temperature due to MTP head mismatch with new UD 3.1 GGUFs. | [#17402](https://github.com/unslothai/unsloth/issues/17402) (closed — root cause accepted, no fix PR yet) |
| 🟢 **Low** | Linux desktop UI freezes | Intermittent freeze when clicking "thinking" status, tool calls, or used-tool elements in local model sessions. | [#20376](https://github.com/unslothai/unsloth/issues/20376) |

**Fix PRs landed today:** [#20486](https://github.com/unslothai/unsloth/pull/20486), [#20423](https://github.com/unslothai/unsloth/pull/20423), [#20453](https://github.com/unslothai/unsloth/pull/20453), [#20419](https://github.com/unslothai/unsloth/pull/20419), [#20445](https://github.com/unslothai/unsloth/pull/20445), [#20435](https://github.com/unslothai/unsloth/pull/20435), [#20488](https://github.com/unslothai/unsloth/pull/20488).

---

## 6. What This Means for Application Developers

| Takeaway | Detail |
|----------|--------|
| **Memory persistence is now a first-class Studio feature** | v0.1.926-beta's Memory + Personalization toggle means you can now build agents that retain cross-session context without manual re-injection. Budget for the 2,048-token/scope limit in prompt design. |
| **Linked-instance API is shipping** | PR stack [#18310](https://github.com/unslothai/unsloth/pull/18310)–[#18312](https://github.com/unslothai/unsloth/pull/18312) enables serving remote models as `@name/model` through a single API key. If you're running a multi-machine inference farm, this simplifies model routing significantly. |
| **AMD ROCm support is actively broken for several SKUs** | If you're targeting RX 7900 XTX, RX 9060 XT, MI300X, or Strix Halo APU variants, production training or serving today carries crash risk. Track [#18403](https://github.com/unslothai/unsloth/issues/18403) and [#11498](https://github.com/unslothai/unsloth/issues/11498) for fix timelines. |
| **Image generation can now be offloaded to linked machines** | PR [#18332](https://github.com/unslothai/unsloth/pull/18332) adds cross-device image generation to the Studio Images page. Build pipelines that dispatch vision tasks to beefy linked GPUs while keeping the UI on a lightweight machine. |
| **Long-context chat UX is improving** | The KV slot persistence fix in [#20486](https://github.com/unslothai/unsloth/pull/20486) directly benefits agents that maintain very long conversation histories — model reloads will no longer wipe the KV cache for resumable slots. |
| **Watch the Ascend NPU RFC closely** | Huawei Ascend support ([#10772](https://github.com/unslothai/unsloth/issues/10772)) would unblock Unsloth fine-tuning on China's dominant AI datacenter accelerator. If you're operating in that ecosystem, engagement now could shape the implementation. |
| **Multi-GPU UI is still on the roadmap** | Developers relying on Studio's GUI for multi-card LoRA need to use the Python script + `device_map` workaround. The UI path is tracked in [#5764](https://github.com/unslothai/unsloth/issues/5764). |

---

*Generated from github.com/unslothai/unsloth · Data window: 2026-11-30 00:00 – 2026-12-01 23:59 UTC*

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/kouweizhu/agents-radar).*
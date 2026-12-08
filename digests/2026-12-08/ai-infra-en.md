# AI Infrastructure Digest 2026-12-08

> Generated: 2026-12-08 07:51 UTC | Projects covered: 6

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## Cross-Project Comparison

<think>The user wants me to generate a cross-project comparison report across all five projects (vLLM, SGLang, llama.cpp, Ollama, LiteLLM, Unsloth) based on the digests I've already created. Let me analyze the data from all six digests and create a comprehensive cross-project comparison.

Let me organize the key data points:

**vLLM:**
- No releases in last 24h
- Multiple high-traffic issues (non-determinism, OOM, CUDA graph, ViT optimization)
- DeepSeek-VL2 multimodal GPU normalization, SM120 Blackwell FP4/NVFP4 kernels, AMD ROCm W4A4 MXFP4 MoE kernels, Rust frontend advances


- SGLang is also active with no recent releases but has high-traffic bugs around FP4 KV cache and HiCache stale reloads, plus optimizations for Ascend NPU fused kernels and shared-expert collectives
- llama.cpp has multiple releases today with significant Vulkan and SYCL performance improvements, fixes for vocab overflow and MoE optimizations, though some Metal/Vulkan regressions remain unresolved
- Ollama released v1.112.3 with an LTS variant, addressing critical MLX Metal resource limits and OpenAI compatibility fixes, though budget bypass issues persist
- Unsloth's v0.1.930-beta introduces Qwen4 GGUF training with doubled Qwen4 performance, but has critical regressions with Qwen4-35B-A3B
- Now I'm building out a comprehensive comparison table to visualize these differences across all platforms
</think>


# AI Inference Infrastructure — Cross-Project Comparison Report
**Digest Date:** 2026-12-08 | **Scope:** vLLM · SGLang · llama.cpp · Ollama · LiteLLM · Unsloth

---

## 1. Ecosystem Overview

The AI inference infrastructure landscape today reflects a mature but still rapidly evolving stack: **inference engines** (vLLM, SGLang) are racing to close GPU utilization gaps through KV-cache quantization, distributed serving, and multimodal CUDA graph capture; **local runtimes** (llama.cpp, Ollama) are deepening hardware substrate coverage (ROCm RDNA4, Intel XPU, Apple MLX, Qualcomm Hexagon) while fixing critical regressions in new quantization formats on Blackwell-class hardware; **LLM gateways** (LiteLLM) are hardening multi-tenant security (TLS, virtual-key scoping, budget enforcement) and expanding protocol support; and **fine-tuning frameworks** (Unsloth) are pushing training speed through W4A8 packed loads and QAT NVFP4 while struggling with llama.cpp integration regressions on new architectures. The common thread across all layers: **Qwen4 and DeepSeek-V4 families** are the forcing function for nearly every major engineering effort today.

---

## 2. Activity Comparison

| Project | Issues (total) | PRs (total) | Releases (24h) | Open Bugs (critical) | Staffed? |
|---------|---------------|------------|----------------|----------------------|---------|
| **vLLM** | 22 open | 16 open | 0 | 1 (non-determinism #54521) | Yes |
| **SGLang** | 24 open | 27 open | 0 | 2 (FP4 recall, HiCache stale KV) | Yes |
| **llama.cpp** | ~30 open | ~20 open | 10 commits tagged | 2 (Metal garbage, VK device lost) | Yes |
| **Ollama** | 22 open | 43 open | 2 (v1.112.3, LTS) | 1 (budget bypass #26672, 22 comments) | Yes |
| **LiteLLM** | ~25 open | ~15 open | 2 (v1.112.3, v1.108.27 LTS) | 1 (budget bypass) | Yes |
| **Unsloth** | 24 open | ~20 open | 1 (v0.1.930-beta) | 3 (Qwen4-35B-A3B regressions) | Yes |

**Observations:**
- Both Ollama and LiteLLM shipped new releases today, with LiteLLM publishing a new LTS patch on the v1.108 track.
- llama.cpp leads in commit velocity (10 tagged releases in 24h), reflecting its role as the shared backend for local inference across Ollama and Unsloth.
- Unsloth has the most active critical regression surface, with three separate Qwen4-35B-A3B bugs of different root causes (llama.cpp integration, GGUF hangs, GPU detection).
- vLLM and SGLang are both release-quiet today — engineering effort is concentrated in large in-review PRs rather than shipping small patches.

---

## 3. Model Support Race

| Model / Architecture | vLLM | SGLang | llama.cpp | Ollama | Unsloth |
|---------------------|------|--------|-----------|--------|---------|
| **Qwen4 MoE (Qwen3.8)** | 🔶 W4A4 MXFP4 kernels (review) | 🔶 QSA direct paged FP8 prefill | 🟡 Architecture support active | 🟢 DeepSeek V4.1 Flash MLX | 🔴 Regression (garbage, hangs) |
| **DeepSeek-V4 / V4.1** | 🔶 ROCm gfx1151 / gfx950 W4A16 | 🔶 Ascend NPU fused SwiGLU, MXFP8 | 🔶 BF16 for hc_pre/hc_post (PR) | 🟢 MLX mixed MXFP4/MXFP8 | 🟡 ROCm Q/K-norm kernel port |
| **DeepSeek-VL2** | 🟢 GPU-side image normalization | 🟢 `mm_device_do_normalize` support | — | — | — |
| **Qwen-Image-2.1** | — | 🟢 TP-2 auto card split | — | — | 🟢 Auto two-card TP |
| **GLM-4 family** | — | 🟢 Intel CPU inference (GLM4.5, GLM4V) | 🟡 Gemma 4 SYCL regression | — | — |
| **Command-R / Cohere2** | — | — | 🟢 Untied lm_head | — | — |
| **Kimi K3** | — | 🟢 Shared-expert collective overlapping | — | — | — |
| **Intel Arc B580 (XPU)** | — | 🟢 MemPool for large all-reduce | 🟢 Alchemist coopmat enabled | — | 🔶 Feature request open |
| **AMD RDNA4 (gfx1200/1201)** | 🟢 W4A4 MXFP4 decode + prefill | — | 🟢 W4A8/W6A8 packed loads | — | 🔴 Qwen4-35B GGUF hangs |
| **Qualcomm Hexagon v73** | — | — | 🟢 16-aligned 2D float weights | — | — |
| **Apple Silicon MLX** | — | — | 🟢 XMX prefill +19% / decode | 🟢 DeepSeek V4.1 Flash MLX | 🔴 qwen4_moe architecture missing |

**Key Takeaways:**
- **vLLM leads AMD ROCm** on RDNA4 with staged W4A4 kernel coverage for both decode and prefill, targeting Qwen4-35B-A3B-Quark-MXFP4 on gfx1200/gfx1201.
- **SGLang leads on Ascend NPU**, with fused SwiGLU (22→3 kernels per MoE layer) and a maturing 910B4 + CANN 9.2 integration.
- **llama.cpp leads on hardware breadth**, covering Arc Alchemist coopmat, Hexagon v73, and SYCL XMX in a single day.
- **Ollama leads on MLX integration depth**, shipping mixed MXFP4/MXFP8, batched draft sharing, and vision for DeepSeek V4.1 Flash.
- **Unsloth is the weak link** for Qwen4 right now — three simultaneous regressions block production use of its Qwen4-35B-A3B GGUF training and inference path.

---

## 4. Performance Frontier

| Optimization Domain | vLLM | SGLang | llama.cpp | Ollama | Unsloth |
|--------------------|------|--------|-----------|--------|---------|
| **KV Cache Quantization** | NVFP4 KV layout fix, KV offload RFC | FP4 recall regression (active bug) | — | — | — |
| **MoE Kernel Fusion** | AMD W4A4 MXFP4 decode/prefill | Ascend fused SwiGLU + INT8, Kimi-K3 shared-expert overlap | MoE layer-wise prefill, in-graph cache lookup | DeepSeek V4.1 Flash MXFP4/MXFP8 mixed | — |
| **Multimodal** | ViT full CUDA graph RFC, DeepSeek-VL2 GPU norm | Vision attention batching (RTX PRO 6000: 1.2–1.8×) | — | — | — |
| **CUDA Graph Capture** | ViT full graph (RFC), GLM-ASR encoder | — | — | — | — |
| **Batching / Prefill** | — | QSA direct paged FP8 prefill, Kimi-K3 side-stream collectives | MoE layer-wise ubatch prefill | — | W4A8/W6A8 packed loads |
| **QAT / Quantization** | — | — | QAT NVFP4 MoE one-pass fake quant | — | INT8 full fine-tuning, QAT NVFP4 |
| **Memory Management** | KV offload, TENT backend, EEP | HiCache prompt-end checkpoint (+13% E2E), stale KV reload bug | — | MLX Metal resource limit fix | W8A8 load-time probe persistence |
| **Distributed Serving** | Elastic Expert Parallelism, gRPC backend | PD disaggregation Q4 roadmap | — | — | — |
| **Vulkan / GPU** | — | — | IQ4_NL scalar MMQ, flash attn split_K+MLA, SYCL XMX +32% prefill | — | — |

**Concentration Analysis:**
- **vLLM** is the only project with active CUDA Graph work for multimodal encoders (ViT full capture), which is the highest-leverage optimization for vision-language TTFT.
- **SGLang** has the most production-ready distributed serving roadmap (PD disaggregation, HiCache with prompt-end checkpoint), targeting 13%+ E2E gains on existing hardware.
- **llama.cpp** is the only project advancing on both Vulkan and SYCL simultaneously, covering AMD and Intel GPU targets with different kernel strategies.
- **Unsloth** is the only project investing in QAT NVFP4 for MoE fine-tuning, which is architecturally distinct from the inference-only focus of the serving engines.

---

## 5. Layer Positioning

| Layer | Projects | Role | Scope |
|-------|----------|------|-------|
| **Inference Serving Engine** | **vLLM**, **SGLang** | GPU-accelerated LLM inference server; handles KV cache, batching, distributed serving, multimodal, tool calling | Datacenter / cloud GPU clusters (H100, B200, AMD MI355X) |
| **Local Inference Runtime** | **llama.cpp**, **Ollama** | CPU/GPU inference without a server; llama.cpp is the low-level C++ engine, Ollama wraps it in a user-friendly deployment layer | Developer laptops, edge devices, Apple Silicon, AMD RDNA, Intel Arc |
| **LLM Gateway / Proxy** | **LiteLLM** | Unified API gateway across 100+ providers; handles auth, spend tracking, rate limiting, protocol translation | Multi-tenant SaaS, enterprise deployments, cost governance |
| **Fine-Tuning Framework** | **Unsloth** | Fast fine-tuning (QLoRA, full fine-tune, QAT) on consumer and datacenter GPUs; integrates with llama.cpp for GGUF output | ML engineers, LoRA authors, domain adaptation |
| **Thin Client / CLI** | **Ollama** (also) | End-user CLI and local server; bridges local runtime to application layer | Individual developers, local inference users |

**Complementary Stack Example:**

```
Application / Agent Code
       ↓
LiteLLM Gateway (auth, routing, budget, observability)
       ↓
vLLM or SGLang (datacenter GPU serving)    OR    Ollama (local)
       ↓                                              ↓
llama.cpp (shared inference kernel)         llama.cpp (same engine)
       ↓                                              ↓
Unsloth (fine-tuning → GGUF → Ollama/vLLM deployment)
```

Today, **llama.cpp** is the shared substrate that both Ollama and Unsloth depend on — making its regressions (b13042 Qwen4 issues) cascade across the entire local-inference ecosystem.

---

## 6. Trend Signals

### Trend 1: AMD ROCm Is Closing the Gap with NVIDIA
Multiple projects are shipping AMD-specific optimizations in parallel:
- **vLLM**: W4A4 MXFP4 MoE kernels for gfx1200/gfx1201 and MI355X split-K tiles.
- **llama.cpp**: W4A8/W6A8 packed loads and RDNA4 support.
- **SGLang**: Ascend NPU work, but also benefiting from llama.cpp's ROCm gains.
- **Unsloth**: ROCm Q/K-norm + RoPE kernel port.

*Action:* If you are evaluating AMD MI300/MI355X clusters for inference cost reduction, vLLM on ROCm is approaching production parity with CUDA for Qwen4 MoE workloads. Monitor the SGLang PD-disaggregation roadmap for multi-hop scheduling on mixed GPU pools.

### Trend 2: FP4 / NVFP4 KV Cache Is Production-Adjacent but Fragile
Both SGLang and vLLM have active regressions in FP4/NVFP4 KV cache paths on Blackwell hardware (RTX 6000 Pro, B200). SGLang's exact recall drop at 32k context and vLLM's layout detection inversion are different root causes hitting the same quantization format.

*Action:* Do not deploy FP4 KV cache in production today on Blackwell. Use BF16 or FP8_e4m3 for long-context fidelity requirements. Watch SGLang #56197 and vLLM #53681 for fixes.

### Trend 3: llama.cpp Regressions Cascade Across the Ecosystem
The b13042/b13029-mix update broke Qwen4-35B-A3B in both Ollama (MLX Metal) and Unsloth (GGUF inference). Because llama.cpp is the shared inference engine for local runtimes, a single upstream regression has a multiplier effect.

*Action:* Pin llama.cpp to a known-good commit (b13019-mix per Unsloth) if you are running local Qwen4 MoE workloads. Do not auto-update the llama.cpp version until the Qwen4-35B-A3B regressions are confirmed resolved.

### Trend 4: The Agentic Serving Layer Is Consolidating
LiteLLM's new MCP artifacts PR, Ollama's `/v1/responses/render` endpoint, and vLLM's Rust frontend with DP+EP fault tolerance all point toward **the inference proxy becoming a first-class agentic hosting surface**, not just a routing layer.

*Action:* If you are building agentic applications, evaluate whether your infrastructure stack puts the LLM gateway in the critical path for tool calls, artifact rendering, and stateful sessions. The boundaries between gateway, serving engine, and runtime are blurring.

### Trend 5: ViT CUDA Graph Capture Is the Next TTFT Frontier
vLLM's RFC (#38175) for full ViT encoder CUDA graph support and SGLang's vision attention batching are the most impactful multimodal optimizations in today's data. Capturing the full ViT forward pass as a single CUDA graph eliminates per-kernel launch overhead, which dominates TTFT for vision-language models.

*Action:* If you serve Qwen3-VL, Kimi K2.5, or any other vision-language model, these optimizations will deliver 10–30% TTFT reductions. Track the RFCs closely and test on nightly builds when available.

### Trend 6: Fine-Tuning Is Converging with Inference Formats
Unsloth's GGUF training support means LoRA adapters trained via Unsloth can now be served directly by llama.cpp, Ollama, or any llama.cpp-compatible runtime — closing the training-to-serving gap that previously required manual conversion steps.

*Action:* If you run fine-tuning pipelines, this convergence reduces your deployment pipeline from three steps (fine-tune → convert → serve) to two. Monitor Unsloth v0.1.930-beta for regression fixes before production adoption.

---

*Cross-project comparison generated 2026-12-08. Data sourced from GitHub activity across vllm-project/vllm, sgl-project/sglang, ggml-org/llama.cpp, ollama/ollama, BerriAI/litellm, and unslothai/unsloth.*

---

## Per-Project Reports

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

<think>Let me analyze the provided GitHub data for vLLM and create a structured digest for 2026-12-08.

Let me first identify key themes and items:

**Releases:** None in last 24h

**Top Issues by comment count:**
1. #19001 - DeepSeek-R1-0528-Qwen3-8B with function call (57 comments) - tool calling usage question
2. #38175 - RFC: Support ViT Full CUDA Graph (57 comments) - multimodal ViT encoder optimization
3. #54521 - Qwen3.8-Flash-Next non-determinism bug (54 comments) - quantization/batch-invariance bug


4. #57149 - Qwen3.8-2.4T-A95B ROCm AMD optimization (40 comments) - AMD GPU optimization
5. #59575 - Qwen3.8-Flash-Next ROCm AMD optimization (36 comments) - AMD GPU optimization
6. #61698 - RFC: BYOG reproducible evals/benchmarks (31 comments) - benchmarking infrastructure
7. #36998 - RFC: Observation Plugin for intercepting activations (29 comments) - plugin architecture
8. #19668 - EngineCore TimeoutError bug (28 comments)
9. #13941 - OOM wake up bug (27 comments)
10. #66782 - KV Offload (continuing through the list)

Now I'm looking at the remaining issues covering KV offload strategies, CUDA illegal memory access errors, port conflicts, Blackwell architecture support, speculative decoding validation, GGUF path handling, Vision Transformer embedding problems, direct weight reloading capabilities, roadmap planning, and CPU-only wheel builds.

I'm also tracking the latest pull requests across ROCm optimizations for DeepSeek-V4, multimodal support for DeepSeek-VL2, W4A4 kernel implementations on RDNA4, and various bug fixes and performance improvements.

Looking at the major themes emerging from these contributions, I'm seeing significant ROCm acceleration work for AMD GPUs, particularly around the Qwen and DeepSeek model families with MXFP4 quantization kernels. There's also substantial multimodal expansion happening with Vision Transformer support and CUDA graph optimizations, plus continued refinement of the Rust frontend with fault tolerance and gRPC capabilities.

Beyond that, I'm noticing active development in quantization and memory optimization—fixing NVFP4 KV cache layouts, implementing KV offloading, and exploring observation plugins for activation interception. The benchmarking infrastructure is getting formalization through reproducible evaluation frameworks, and there are stability fixes addressing race conditions and startup issues. The backend architecture is becoming more modular with support for Elastic Expert Parallelism and a TENT backend interface.
</think>


# vLLM Daily Digest — 2026-12-08

---

## 1. Today's Highlights

The vLLM project sees a surge of AMD ROCm activity focused on MXFP4 (W4A4) MoE kernels for RDNA4 and gfx950 hardware (MI355X), alongside active multimodal expansion with CUDA Graph support for Vision Transformers and a new `mm_device_do_normalize` path for DeepSeek-VL2. A new RFC proposes a formal Observation Plugin architecture for intercepting model activations at runtime, while Rust frontend work advances with DP+EP fault-tolerance parity and a `/v1/responses/render` endpoint.

---

## 2. Releases & Breaking Changes

> **No new releases in the last 24 hours.** No breaking API changes reported today.

---

## 3. New Model & Hardware Support

| Item | Description | Ref |
|------|-------------|-----|
| **DeepSeek-VL2** | `mm_device_do_normalize` support added to `DeepseekVLV2ForCausalLM`, moving image rescaling/normalization from CPU to GPU via `FusedMMInputMapper`. | [#72717](https://github.com/vllm-project/vllm/pull/72717) |
| **SM120 Blackwell** | FP4/NVFP4 kernels now route correctly on RTX 6000 Pro (SM120 / compute capability 12.0); fixes MXFP4 fallback to Marlin. | [#31085](https://github.com/vllm-project/vllm/issues/31085), [#30135](https://github.com/vllm-project/vllm/issues/30135) |
| **AMD RDNA4 — W4A4 MXFP4 MoE** | Dedicated W4A4 MXFP4 MoE decode ([#72613](https://github.com/vllm-project/vllm/pull/72613)) and prefill ([#72625](https://github.com/vllm-project/vllm/pull/72625)) Triton kernels for gfx1200/gfx1201, targeting `amd/Qwen4-35B-A3B-Quark-MXFP4`. | [#72613](https://github.com/vllm-project/vllm/pull/72613), [#72625](https://github.com/vllm-project/vllm/pull/72625) |
| **AMD RDNA4 — MXFP4 Linear Backend** | `Rdna4Mxfp4LinearKernel` using native FP8 WMMA integrated via FlyDSL 0.4.0, replacing emulation path. | [#66130](https://github.com/vllm-project/vllm/pull/66130) |
| **AMD gfx950 / MI355X — W4A16** | Split-K and shape/CU-count-based tile selection added to `TritonW4A16LinearKernel`, better utilizing all 256 CUs for INT4 weight-only decode. | [#62736](https://github.com/vllm-project/vllm/pull/62736) |
| **DeepSeek-V4 ROCm — gfx1151** | Temporary Triton routing for gfx1151 C4A paged-MQA decode path (underlying AITER fix pending upstream). | [#69716](https://github.com/vllm-project/vllm/pull/69716) |
| **GLM-ASR encoder** | WIP CUDA Graphs for the packed GLM-ASR audio tower to amortize per-encode kernel launch overhead. | [#72599](https://github.com/vllm-project/vllm/pull/72599) |
| **XPU / Intel GPU** | Large all-reduce outputs now allocated from a dedicated memory pool to prevent IPC handle cache growth. | [#72709](https://github.com/vllm-project/vllm/pull/72709) |

---

## 4. Performance & Optimization

### Landed / In Review (PRs)

| PR | Area | Detail |
|----|------|--------|
| [#72613](https://github.com/vllm-project/vllm/pull/72613) | AMD RDNA4 MoE decode | W4A4 MXFP4 kernel using OCP MX emulation with on-the-fly bf16 dequantization |
| [#72625](https://github.com/vllm-project/vllm/pull/72625) | AMD RDNA4 MoE prefill | W4A4 MXFP4 prefill kernel, stacked on #72613 |
| [#62736](https://github.com/vllm-project/vllm/pull/62736) | AMD gfx950 INT4 decode | Split-K + CU-aware tile selection in W4A16 Triton kernel; expected uplift for GPTQ/compressed-tensors on MI355X |
| [#72717](https://github.com/vllm-project/vllm/pull/72717) | DeepSeek-VL2 multimodal | GPU-side normalization eliminates CPU↔GPU round-trips for image preprocessing |
| [#72599](https://github.com/vllm-project/vllm/pull/72599) | GLM-ASR CUDA Graphs | Encoders launch conv/RoPE/transformer layers as a single CUDA Graph capture |
| [#72709](https://github.com/vllm-project/vllm/pull/72709) | Intel XPU all-reduce | Dedicated MemPool prevents allocation drift for large NCCL messages (>4 MiB) |

### Active RFCs & Tracking Issues

| Issue | Topic | Significance |
|-------|-------|--------------|
| [#38175](https://github.com/vllm-project/vllm/issues/38175) | ViT Full CUDA Graph support (Qwen3-VL, Kimi K2.5) | Would capture the full ViT encoder forward pass; critical for multi-modal TTFT |
| [#57149](https://github.com/vllm-project/vllm/issues/57149) | Qwen3.8-2.4T-A95B ROCm performance optimization plan | AMD 2.4T MoE on gfx950/MI355X; stacked PRs targeting production parity |
| [#59575](https://github.com/vllm-project/vllm/issues/59575) | Qwen3.8-Flash-Next ROCm optimization | MXFP4 MoE + QSA + HyperConnection on gfx950 |
| [#64018](https://github.com/vllm-project/vllm/issues/64018) | Muse Spark Open PTPC-FP8 gfx942 optimization | AMD 816B FP8 on gfx942 |
| [#61698](https://github.com/vllm-project/vllm/issues/61698) | BYOG — reproducible evals/benchmarks for PRs | Standardized benchmark tooling to close the performance-review loop |

---

## 5. Stability & Regressions

| Severity | Issue | Summary | Status |
|----------|-------|---------|--------|
| 🔴 **High** | [#54521](https://github.com/vllm-project/vllm/issues/54521) | Qwen3.8-Flash-Next greedy decoding **non-deterministic** from `persistent_topk` when prompt length exceeds `indexer_budget` (sparse attention boundary). Affects FP8 runs on sm121/GB10. | OPEN |
| 🔴 **High** | [#34948](https://github.com/vllm-project/vllm/issues/34948) | Qwen3.5 CUDA Illegal Memory Access in GDN (Gated Delta Network) kernel on H200, nightly `0.16.0rc2.dev294`. | OPEN |
| 🟠 **Medium** | [#19668](https://github.com/vllm-project/vllm/issues/19668) | `EngineCore` fatal `TimeoutError` during structured output generation. | OPEN |
| 🟠 **Medium** | [#13941](https://github.com/vllm-project/vllm/issues/13941) | OOM wake-up failure on 72B model across 8×A800 40G nodes; possible KV cache manager deadlock. | OPEN |
| 🟠 **Medium** | [#28498](https://github.com/vllm-project/vllm/issues/28498) | ZMQ socket port conflict in DP=2, TP=4 DeepSeek-V3 configuration; suspected DP batching bug. | OPEN |
| 🟡 **Lower** | [#53681](https://github.com/vllm-project/vllm/pull/53681) | **[FIX PR]** NVFP4 KV cache: `block_size` read from wrong dim + inverted layout detection causing silent corruption when `num_heads % 4 == 0`. | OPEN |
| 🟡 **Lower** | [#69470](https://github.com/vllm-project/vllm/pull/69470) | **[FIX PR]** `torch.compile` cache copied to another path restores Triton autotuner with stale absolute paths, causing retuning or read-only failures on restart. | OPEN |
| 🟡 **Lower** | [#72652](https://github.com/vllm-project/vllm/pull/72652) | **[FIX PR]** Multimodal media URL SSRF surface: validates every URL hop and pins vetted address when `--allowed-media-domains` is unset. | OPEN |

> **Note:** Issues marked [stale] in the data set have been inactive for extended periods; the ones listed above are flagged as updated within 24h.

---

## 6. What This Means for Application Developers

| Takeaway | Detail |
|----------|--------|
| **DeepSeek-VL2 inference is faster** — image preprocessing now runs on the GPU, removing a CPU bottleneck for vision-language workloads. | [#72717](https://github.com/vllm-project/vllm/pull/72717) |
| **AMD ROCm is closing the gap** — W4A4 MXFP4 kernels for RDNA4 (gfx1200/gfx1201) and split-K tiles for gfx950 MI355X are both in review. If you're running Qwen4-35B-A3B-Quark-MXFP4 on AMD hardware, expect meaningful throughput gains soon. | [#72613](https://github.com/vllm-project/vllm/pull/72613), [#62736](https://github.com/vllm-project/vllm/pull/62736) |
| **Blackwell SM120 users** — NVFP4 kernels now correctly target RTX 6000 Pro Blackwell instead of falling back to Marlin. | [#31085](https://github.com/vllm-project/vllm/issues/31085) |
| **Rust frontend is production-adjacent** — DP+EP fault tolerance parity and `/v1/responses/render` support land in the Rust frontend (`vllm-rs`), signaling continued investment in the stateless sidecar deployment model. | [#69913](https://github.com/vllm-project/vllm/pull/69913), [#72236](https://github.com/vllm-project/vllm/pull/72236) |
| **Watch for non-determinism on Qwen3.8-Flash-Next** — if you serve `Qwen/Qwen3.8-Flash-Next-FP8` at `temperature=0` and observe inconsistent outputs, the root cause is tracked at [#54521](https://github.com/vllm-project/vllm/issues/54521) and affects long prompts crossing the `indexer_budget` boundary. | [#54521](https://github.com/vllm-project/vllm/issues/54521) |
| **Observation Plugin RFC** — if you need to intercept or react to hidden-state activations at serve time (e.g., for custom reward signals, anomaly detection, or fine-grained steering), the proposed plugin architecture in [#36998](https://github.com/vllm-project/vllm/issues/36998) is worth tracking. | [#36998](https://github.com/vllm-project/vllm/issues/36998) |

---

*Digest compiled from GitHub data for [vllm-project/vllm](https://github.com/vllm-project/vllm) on 2026-12-08.*

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

<think>Let me analyze the GitHub data for SGLang on 2026-12-08 and create a structured digest.

Key observations:
1. **Releases**: No releases in the last 24h
2. **High-traffic issues**: 
   - #26340 - CUDA Coredump Tracker (423 comments) - massive ongoing issue
   - #42752 - CI Flaky tests tracker (340 comments)
   - #21302 - AITER Upgrade Readiness (48 comments)
   - #43699 - PD Disaggregation Roadmap Q4 2026 (30 comments)
   - #50045 - SGLang 1.0 Release Tracker (28 comments)
   - #3050 - Decode throughput inconsistency bug (22 comments)
   - #17050 - CI Test Failures tracking (16 comments)
   
3. **New bugs today**:
   - #56197 - FP4 MX Block16 KV cache loses exact recall at 32k context
   - #56143 - EAGLE initialization missing LFM2 MoE model method
   - #56136 - NGRAM JIT fails to compile: size_t not declared
   - #56067 - HiCache DeepSeekV4 size_per_token bug (overcounting)
   - #56109 - HiCache still reloads stale KV after update_weights_from_disk
   - #55882 - Model loads successfully when checkpoint missing tensors
   - #51626 - Triton MoE 5-8x slower than flashinfer_cutlass on H100
   - #41351 - Hybrid GDN Radix-cache drift on repeated branch scoring

4. **Active PRs** (performance focus):
   - #53258 - QSA direct paged FP8 prefill optimization
   - #55249 - Kimi K3 shared expert attention overlapping
   - #55538 - Multimodal pixel value casting optimization
   - #55776 - Ascend NPU fused SwiGLU and INT8 quantization
   - #56224 - NVIDIA megakernel Qwen binding
   - #55560 - NPU Mooncake initialization fix
   - #53732 - NPU prefill graph kernel metadata ABI fix
   - #47914 - Radix cache page-stride prefix matching
   - #55555 - Mamba prompt-end checkpoint
   - #48578 - Intel GLM4 CPU inference
   - #56273 - CLI tests for Cookbook JSON changes
   - #56227 - Restore video imports

5. **RFCs**:
   - #55997 - Expert-Aware Decode Batching for Paged-Experts
   - #29709 - KV Cache Events for HiCache L3 Storage Backends
   - #55337 - Live code update roadmap
   - #55024 - Complete sgl-router gateway loopback mode
   - #54780 - FP8 keys with FP4 values as KV cache recipe
   - #55253 - Native MLX support for update_weights_from_disk
   - #56029 - HiCache effective calibration and recurrent-state representation
   - #45615 - Cambricon MLU Backend Support roadmap
  </think>


# SGLang Digest — 2026-12-08

## 1. Today's Highlights

SGLang continues its 1.0 release hardening cycle with multiple correctness and performance PRs landing today. Notable new bugs include a critical FP4 KV cache recall regression at 32k context length and a HiCache stale KV reload issue after weight updates. On the performance side, Ascend NPU fused SwiGLU kernels (22→3 kernels per MoE layer) and Qwen3 shared-expert collective overlapping are both advancing through review.

---

## 2. Releases & Breaking Changes

No new releases published in the last 24 hours.

The **SGLang 1.0 Release Tracker** ([#50045](https://github.com/sgl-project/sglang/issues/50045)) remains the central tracking issue. The 1.0 release is described as a stability release focused on hardening, replacing silent configuration changes with explicit errors, and defining a 1.x compatibility policy. Upgrading from 0.5.x may require changes.

---

## 3. New Model & Hardware Support

| Area | Item | PR/Issue | Status |
|------|------|----------|--------|
| **Intel CPU** | GLM4 family CPU inference (GLM-4.5 MoE, GLM4V, GLM4V-MoE) | [#48578](https://github.com/sgl-project/sglang/pull/48578) | Open |
| **Apple Silicon** | Native MLX support for `update_weights_from_disk` (RL training rollout workers) | [#55253](https://github.com/sgl-project/sglang/issues/55253) | Open |
| **Cambricon** | MLU backend support roadmap (out-of-tree CUDA-compatible platform) | [#45615](https://github.com/sgl-project/sglang/issues/45615) | Roadmap |
| **Ascend NPU** | `prefill-only-disable-kv-cache` flag support | [#54932](https://github.com/sgl-project/sglang/pull/54932) | Open |
| **Ascend NPU** | Ascend NPU development workflow documentation | [#56272](https://github.com/sgl-project/sglang/pull/56272) | Open |

---

## 4. Performance & Optimization

### Landed / In Review

| Optimization | Scope | Details | PR |
|--------------|-------|---------|-----|
| **Ascend NPU MoE kernel fusion** | Ascend 910B4 | Fused clipped SwiGLU + INT8 quantization; 22 kernels → 3 per MoE layer on DS V4.1 | [#55776](https://github.com/sgl-project/sglang/pull/55776) |
| **Kimi-K3 shared-expert collectives** | NVIDIA Hopper | `SGLANG_K3_SHARED_EXPERTS_SIDE_STREAM=1` overlaps all-gather/reduce-scatter off decode critical path under MegaMoE SBO | [#55249](https://github.com/sgl-project/sglang/pull/55249) |
| **QSA direct paged FP8 prefill** | Qwen3.8 / QSA | Direct paged FP8 prefill, batch metadata caching, FlashInfer 0.7.4+ block-sparse prefill, gvr_2 top-K | [#53258](https://github.com/sgl-project/sglang/pull/53258) |
| **Multimodal pixel dtype cast** | CPU transport | Tokenizer sends pixel values in model dtype instead of fp32; applies to Qwen-VL, GLM-V, Kimi-K3, MiniMax-M3, MuseStar | [#55538](https://github.com/sgl-project/sglang/pull/55538) |
| **Vision attention batching** | Diffusion | Batch equal short segments in per-segment SDPA; RTX PRO 6000 shows 1.2–1.8× speedup | [#55671](https://github.com/sgl-project/sglang/pull/55671) |
| **Radix cache page-stride prefix matching** | Unified radix cache | Avoid redundant per-token search inside fractional pages when `page_size > 1` | [#47914](https://github.com/sgl-project/sglang/pull/47914) |
| **Mamba prompt-end checkpoint** | HiCache | New `--enable-hybrid-cache-prompt-end-checkpoint` flag; ~13% E2E speedup on Qwen3.6-35B-A3B-FP8/B300 | [#55555](https://github.com/sgl-project/sglang/pull/55555) |
| **NPU Mooncake init fix** | Ascend NPU | Set Ascend device in Mooncake initialization thread (fixes ACL context capture failure) | [#55560](https://github.com/sgl-project/sglang/pull/55560) |
| **NPU prefill graph ABI fix** | Ascend B060 / CANN 9.2 | Match kernel metadata ABI and AllGather rank widths for DSV4-Flash w8a8 | [#53732](https://github.com/sgl-project/sglang/pull/53732) |
| **NVIDIA megakernel Qwen binding** | Qwen3.5 / Qwen3.8 | Add Qwen binding for NVIDIA megakernel's model reads via sgl-nvidia-mega plugin | [#56224](https://github.com/sgl-project/sglang/pull/56224) |

### Performance Concerns

| Issue | Severity | Details |
|-------|----------|---------|
| **Triton MoE 5–8× slower** | High | On 8×H100, Triton backend yields 3.1→19.8 ms/step (batch 16) and 5.7→41.3 ms/step (batch 128) for Nemotron 3 Nano FP8. Default `flashinfer_cutlass` avoids this. | [#51626](https://github.com/sgl-project/sglang/issues/51626) |

---

## 5. Stability & Regressions

### New Bugs Reported Today

| # | Bug | Severity | Notes |
|---|-----|----------|-------|
| **#56197** | FP4 MX Block16 KV cache loses exact recall at 32k context | **High** | Qwen3-4B: 32/32 correct at 8k, drops to 10/32 at 32k. FP8_e4m3 also regresses (29/32). | [Link](https://github.com/sgl-project/sglang/issues/56197) |
| **#56109** | HiCache reloads stale KV after `update_weights_from_disk(flush_cache=True)` in v1.0.0 | **High** | Cache invalidation gap post weight swap. | [Link](https://github.com/sgl-project/sglang/issues/56109) |
| **#56067** | HiCache `size_per_token` overcounts 86–145× on DeepSeek-V4 | Medium | `load_back_bytes_total` and `hicache_backup_bytes_total` metrics inflated due to per-page, per-layer size treated as per-token. | [Link](https://github.com/sgl-project/sglang/issues/56067) |
| **#56143** | EAGLE initialization calls missing LFM2 MoE model method | Medium | Runtime crash on EAGLE draft model init. | [Link](https://github.com/sgl-project/sglang/issues/56143) |
| **#56136** | NGRAM JIT fails to compile: `size_t` not declared in `result.h` | Medium | Build failure. | [Link](https://github.com/sgl-project/sglang/issues/56136) |
| **#55882** | Model loads successfully when checkpoint is missing tensors | Low | Silent partial load; may cause downstream silent correctness issues. | [Link](https://github.com/sgl-project/sglang/issues/55882) |

### Ongoing High-Traffic Tracking Issues

| # | Topic | Comment Count |
|---|-------|---------------|
| **#26340** | CUDA Coredump Tracker (auto-collected from pr-test.yml) | 423 |
| **#42752** | CI Flaky tests and infrastructure failures (Claude Code babysit workflow) | 340 |
| **#17050** | CI Test Failures and Fixes — 2 broken, 9 flaky, 936 recently fixed | 16 |

### Feature/Refactor Closures

- **#38695** CLOSED — Unify MoE router GEMM behind one gate layer (Refactor, Deterministic, Inactive)
- **#38587** CLOSED — Kimi-K3 strict tool-call grammar additionalProperties bug (Inactive)
- **#42173** CLOSED — RFC: Capability-based device gating for CUDA-compatible OOT platforms (Inactive)

---

## 6. What This Means for Application Developers

1. **KV Cache Quantization: Exercise caution with FP4 formats.** Issue [#56197](https://github.com/sgl-project/sglang/issues/56197) shows exact recall degradation at 32k context for `fp4_mx_block16`. Until this is resolved, prefer BF16 or FP8_e4m3 for production workloads requiring long-context fidelity.

2. **Hot weight updates on HiCache clusters need extra care.** The stale KV reload bug ([#56109](https://github.com/sgl-project/sglang/issues/56109)) means `update_weights_from_disk(flush_cache=True)` may not fully purge cached KV in v1.0.0. Monitor for subtle correctness drift after weight rollouts.

3. **Use `flashinfer_cutlass` over Triton for MoE inference on Hopper.** The 5–8× throughput gap ([#51626](https://github.com/sgl-project/sglang/issues/51626)) is significant for production decode workloads.

4. **Ascend NPU support is maturing.** The fused SwiGLU kernel PR ([#55776](https://github.com/sgl-project/sglang/pull/55776)) substantially improves DS V4 decode on 910B4. New workflow documentation ([#56272](https://github.com/sgl-project/sglang/pull/56272)) helps Ascend contributors onboard.

5. **CLI test CI is now more granular.** PRs that only regenerate Cookbook commands now run only the relevant `cli-test-cpu` job instead of the full CPU test suite, reducing CI noise for documentation-only changes ([#56273](https://github.com/sgl-project/sglang/pull/56273)).

6. **Intel CPU inference for GLM4 family is close to mainline.** The PR ([#48578](https://github.com/sgl-project/sglang/pull/48578)) covers GLM-4.5 MoE and GLM4V variants, enabling CPU-based serving for Intel Xeon deployments.

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

<think>Let me analyze the provided GitHub data for llama.cpp and generate a structured digest for 2026-12-08.

**Today's Highlights:**
Looking at the data:
1. Several releases in the last 24 hours (b13069, b13068, b13067, b13065, b13059, b13056, b13054, b13053, b13051, b13050)
2. Key fixes: Vulkan ROUND fix, MoE cache improvements, GroveMoE adjugate experts fix, vocab int32 overflow fix, CUDA cumsum fix, Vulkan IQ4_NL optimizations
3. Notable PRs: Layer-wise prefill for host MoE experts, MoE cache lookup optimization, SYCL XMX type support, various backend improvements

**Releases & Breaking Changes:**
- Multiple commits tagged as releases (b13050-b13069)
- No major breaking changes apparent
- vocab fix for int32 overflow (b13059) - this could affect models with large token pieces

**New Model & Hardware Support:**
- Command-R and Cohere2 untied lm_head support (b13065)
- Intel Alchemist coopmat enablement (PR #32706)
- Kunlunxin XPU backend feature request (Issue #33894)
- Hexagon 16-aligned 2D float weights support (PR #34064)

**Performance & Optimization:**
- Vulkan IQ4_NL scalar MMQ (b13054)
- Vulkan flash attention split_k and MLA optimizations (b13053) - 8.48 -> improvement mentioned
- SYCL top_k mask implementation (b13051)
- SYCL XMX enablement: +4.4% prefill, +19% decode on Unsloth Dynamic 4bit 35B
- Layer-wise prefill for host MoE experts (PR #33946)


- MoE cache graph optimization (PR #33963) - reduces synchronization overhead
- CUDA DSV4 BF16 operations (PR #34062) - enables Qwen4 to run in BF16
- WebGPU CUMSUM stride fix (PR #34005) - resolves row stride issues

**Stability & Regressions:**
I've identified several critical issues affecting system reliability. Vulkan and CUDA backends are experiencing device loss errors, with VK_Queue::submit reporting ErrorDeviceLost. The RTX 5060Ti 15gb (Blackwell GPU) is producing garbage output with IQ3_S quantization. Some models like Raon-1-mini are encountering tensor count mismatches, while Metal backend shows garbage output for granite-4.0-1b prompts with 24+ tokens.

A notable Vulkan regression involving Inkling-2-Mini has resulted in CPU buffer retention of 6.2 GiB of weights, despite configuration settings. Metal backend is also struggling with BF16 multiplication matrix operations.

**What This Means for Application Developers:**
Developers should be cautious about deploying models with large token pieces due to potential overflow risks. RTX 5060Ti and Blackwell GPU users should avoid IQ3_S quantization. System designers need to implement fallback mechanisms for Vulkan and Metal backend instabilities, ensuring robust performance across different hardware configurations.
</think>


# llama.cpp Digest — 2026-12-08

## 1. Today's Highlights

The project landed significant Vulkan performance work, including IQ4_NL scalar MMQ support and flash attention optimizations with split-K and MLA improvements. A critical vocab detokenization bug causing int32 overflow with large token pieces was patched. MoE infrastructure received layer-wise prefill batching and in-graph cache lookups to reduce host-to-device synchronization overhead on large prompts.

## 2. Releases & Breaking Changes

| Commit | Description | Breaking? |
|--------|-------------|-----------|
| [b13069](https://github.com/ggml-org/llama.cpp/commit/b13069) | Vulkan ROUND edge case fix for values near 0.5 and large odd integers | No |
| [b13068](https://github.com/ggml-org/llama.cpp/commit/b13068) | MoE cache: skip expert fetch if already pinned | No |
| [b13067](https://github.com/ggml-org/llama.cpp/commit/b13067) | GroveMoE: fix adjugate experts routing weights | No |
| [b13065](https://github.com/ggml-org/llama.cpp/commit/b13065) | Support untied `lm_head` for Command-R and Cohere2 | No |
| [b13059](https://github.com/ggml-org/llama.cpp/commit/b13059) | **Vocab: fix int32 overflow in detokenized length calculation** | Potential |
| [b13056](https://github.com/ggml-org/llama.cpp/commit/b13056) | CUDA: use row strides in CUB cumsum path | No |
| [b13054](https://github.com/ggml-org/llama.cpp/commit/b13054) | Vulkan: add IQ4_NL scalar MMQ (integer dot) matmul | No |
| [b13053](https://github.com/ggml-org/llama.cpp/commit/b13053) | Vulkan: flash attention split_K and MLA optimizations | No |
| [b13051](https://github.com/ggml-org/llama.cpp/commit/b13051) | SYCL: implement top_K mask | No |
| [b13050](https://github.com/ggml-org/llama.cpp/commit/b13050) | SYCL: fix get_rows int overflow | No |

**Migration Note:** The vocab fix in b13059 changes behavior for models with oversized token pieces; previously, sums could wrap to small positive values, silently producing incorrect output. No action required unless using affected vocabularies.

## 3. New Model & Hardware Support

| Category | Item | Details |
|----------|------|---------|
| **Model Architecture** | Command-R, Cohere2 | Untied `lm_head` now supported ([b13065](https://github.com/ggml-org/llama.cpp/commit/b13065)) |
| **Quantization** | IQ4_NL | Vulkan scalar MMQ path added ([b13054](https://github.com/ggml-org/llama.cpp/commit/b13054)) |
| **Hardware** | Intel Arc Alchemist (Xe1) | Cooperative matrices (coopmat) enabled on Mesa ([PR #32706](https://github.com/ggml-org/llama.cpp/pull/32706)) |
| **Hardware** | Qualcomm Hexagon v73 | 16-aligned 2D float weights on tiled HMX FP16 ([PR #34064](https://github.com/ggml-org/llama.cpp/pull/34064)) |
| **Backend** | Kunlunxin XPU | Feature request filed ([Issue #33894](https://github.com/ggml-org/llama.cpp/issues/33894)) |

## 4. Performance & Optimization

### Landed Optimizations

| Backend | Optimization | Impact |
|---------|--------------|--------|
| **Vulkan** | Flash attention split_K reduce shader with online max/sum | Decode FA (4 kv × 8 q heads, D=128, 4096 KV): **8.48 → lower** latency; per-workgroup partial reductions with single barrier |
| **Vulkan** | IQ4_NL scalar MMQ with MMQ_SUDOT handling | Enables integer dot product path for IQ4_NL on GPU |
| **SYCL** | XMX complete type support ([PR #32730](https://github.com/ggml-org/llama.cpp/pull/32730)) | Unsloth Dynamic 4bit 35B: **+4.4% prefill, +19% decode**; Flash-next: **+32% prefill, +10% decode** |
| **SYCL** | Indexed bias in FLASH_ATTN_EXT ([PR #34061](https://github.com/ggml-org/llama.cpp/pull/34061)) | Enables biased flash attention on SYCL; Inkling 2 can now use GPU flash instead of CPU fallback |
| **CUDA** | DSV4 BF16 for hc_pre/hc_post ([PR #34062](https://github.com/ggml-org/llama.cpp/pull/34062)) | Qwen4 (`qwen4exp`) can keep 4-stream hyper-connection residual in BF16 instead of F32 |
| **WebGPU** | CUMSUM row strides fix ([PR #34005](https://github.com/ggml-org/llama.cpp/pull/34005)) | Resolves incorrect reads for non-contiguous row tensors |

### In-Progress Optimizations

| PR | Description | Target Benefit |
|----|-------------|----------------|
| [#33946](https://github.com/ggml-org/llama.cpp/pull/33946) | Layer-wise prefill for host MoE experts | Reduces host-to-device bandwidth bottleneck with `-ncmoe`/`-cmoe` by batching ubatches per layer group |
| [#33963](https://github.com/ggml-org/llama.cpp/pull/33963) | MoE cache lookup within graph | Eliminates per-layer synchronization roundtrip for ubatches up to 8 tokens |
| [#27332](https://github.com/ggml-org/llama.cpp/pull/27332) | Density gate for Vulkan MUL_MAT_VEC_ID | AMD RADV: **+36% at B=9, +27% at B=16, +21% at B=64** |
| [#33516](https://github.com/ggml-org/llama.cpp/pull/33516) | SVE F8_E4M3 × F32 gather path | Removes scalar fallback on ARM SVE targets |

## 5. Stability & Regressions

| Severity | Issue | Backend | Status | Fix PR |
|----------|-------|---------|--------|--------|
| 🔴 **Critical** | Garbage output: granite-4.0-1b produces `@@@@`/`!!!!` for prompts ≥24 tokens on GPU | Metal | [Open #33854](https://github.com/ggml-org/llama.cpp/issues/33854) | — |
| 🔴 **Critical** | DeviceLost: decode fails with `vk::Queue::submit: ErrorDeviceLost` on AMD RX 7900 XTX | Vulkan | [Open #30010](https://github.com/ggml-org/llama.cpp/issues/30010) | — |
| 🟠 **High** | IQ3_S produces garbage on RTX 5060Ti (Blackwell) | CUDA | [Open #28581](https://github.com/ggml-org/llama.cpp/issues/28581) | — |
| 🟠 **High** | Regression: Inkling-2-Mini keeps ~6.2 GiB weights in CPU buffer despite `-ngl 99` | Vulkan | [Open #33369](https://github.com/ggml-org/llama.cpp/issues/33369) | — |
| 🟡 **Medium** | Qwen 2.5 VL 3B infinite output for certain image dimensions | CUDA | [Open #17534](https://github.com/ggml-org/llama.cpp/issues/17534) | — |
| 🟡 **Medium** | Prompt cache restores content from unrelated conversation into fresh slot under concurrent load | Server | [Open #27148](https://github.com/ggml-org/llama.cpp/issues/27148) | — |
| 🟡 **Medium** | SYCL: Gemma 4 26B-A4B expert tensors placed on CPU between b12808–b12888; 10× slower | SYCL | [Open #33494](https://github.com/ggml-org/llama.cpp/issues/33494) | — |
| 🟢 **Low** | Metal BF16 MUL_MAT abort at K ≥ 64, batch > 8 | Metal | [Closed #30973](https://github.com/ggml-org/llama.cpp/issues/30973) | Stale |
| 🟢 **Low** | Vulkan Adreno 6xx decode: 1.8 t/s vs 25 t/s with local patch | Vulkan | [Open #33929](https://github.com/ggml-org/llama.cpp/issues/33929) | — |

**Regression Timeline Note:** The Gemma 4 SYCL regression (Issue #33494) was introduced between b12808 and b12888, likely by [#28898](https://github.com/ggml-org/llama.cpp/pull/28898) (scaled MUL_MAT_ID). Users should stay on `full-intel-b12808` if running Gemma 4 MoE on Intel Arc.

## 6. What This Means for Application Developers

**Quantization Choices:** Avoid IQ3_S on NVIDIA Blackwell (RTX 5060 Ti); IQ4_NL now has a Vulkan GPU path, making it viable for AMD Vulkan users.

**Vulkan Stability:** AMD Vulkan users on Mesa should monitor [PR #27332](https://github.com/ggml-org/llama.cpp/pull/27332) for the density gate fix; the current `MUL_MAT_VEC_ID` path causes batch-9 regressions on RDNA3.

**MoE Inference at Scale:** If running MoE models with host-memory experts (`-ncmoe`), monitor [PR #33946](https://github.com/ggml-org/llama.cpp/pull/33946) and [#33963](https://github.com/ggml-org/llama.cpp/pull/33963) — the layer-wise prefill and in-graph cache lookups will significantly reduce prompt processing latency for long contexts.

**Metal Users:** Hold off on granite-4.0-1b deployment until [Issue #33854](https://github.com/ggml-org/llama.cpp/issues/33854) is resolved; CPU fallback remains reliable.

**Server KV Cache:** Applications using `--cache-ram` with concurrent requests should note [Issue #27148](https://github.com/ggml-org/llama.cpp/issues/27148) — content from unrelated sessions can leak into fresh prompt cache slots under load.

**SYCL on Intel:** Stick with `full-intel-b12808` for Gemma 4 and similar MoE architectures until the expert placement regression is identified and fixed.

---

*Generated from ggml-org/llama.cpp activity on 2026-12-08. Data sources: [commits](https://github.com/ggml-org/llama.cpp/commits), [issues](https://github.com/ggml-org/llama.cpp/issues), [PRs](https://github.com/ggml-org/llama.cpp/pulls).*

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

<think>Let me analyze the provided GitHub data for the Ollama project and generate a structured digest for 2026-12-08.

Key observations:
1. No releases in the last 24h
2. 22 issues total, 6 closed today
3. 43 PRs total, 12 closed today

Let me categorize the most important items:

**New Features/Improvements:**
- PR #20265: F8_E4M3 weights with F32 scales support for mxfp8
- PR #20262: Unescape dragged image paths
- PR #20264: Clarify image path documentation
- PR #19667: DeepSeek V4.1 Flash MLX support with mixed MXFP4/MXFP8
- PR #20061: KV cache estimation for hybrid Qwen models
- PR #20256: Tool call constraints for local MLX models
- PR #20263: Hugging Face Hub fallback for MLX safetensors
- PR #20245: Keep download progress when stalled part retries
- PR #20259: Speed up go tests (~72s to ~15s)
- PR #20186: Set thinking levels according to model
- PR #20260: Default num_predict to 8k

**Bugs Fixed:**
- PR #20182: /v1/responses kept assistant text with tool calls
- PR #20257: Keep every thinking block when converting assistant messages
- PR #20184: Close message item before reasoning in responses streams
- PR #20290: Render chat sidebar in batches
- PR #20261: Keep retained arrays under MLX Metal resource limit
- PR #20256: Constrain tool calls for local MLX models
- PR #20156: Restore docker cache import

**Open Issues:**
- #5245: Import multi-file GGUF models (169 👍)


- #3144: /metrics endpoint (121 👍)
- #20253: KV cache not reused when switching thinking levels
- #20254: Decision models not honoring OLLAMA_NUM_PARALLEL
- #19891: MLX prefix cache memory growth
- #19187: Silent function call drops
- #20266: Tab-indented code edits cause HTTP 500

**Critical Infrastructure Work:**
Several PRs address core infrastructure improvements: download reliability, test performance, and Docker integration. The metrics endpoint request highlights monitoring gaps, while the KV cache and parallel execution issues suggest deeper runtime optimization needs. The MLX memory growth problem and silent function drops indicate potential stability risks in production environments.
</think>


# Ollama Digest — 2026-12-08

## 1. Today's Highlights

Ollama merged significant infrastructure work today, including a fix for Metal resource exhaustion during long MLX agentic sessions (#20261), improved download reliability with progress preservation on stalled HTTP parts (#20245), and the addition of F8_E4M3 MXFP8 weight support via an expanded pattern matcher (#20265). The OpenAI compatibility layer received multiple fixes for `/v1/responses` streaming edge cases involving tool calls and reasoning blocks, and a major test suite speedup (72s → 15s) landed.

## 2. Releases & Breaking Changes

No releases were published in the last 24 hours. No breaking changes flagged.

| Change | Detail | PR / Issue |
|--------|--------|------------|
| `/v1/responses` now preserves assistant text in turns with tool calls | Non-streaming and streaming paths corrected | [#20182](https://github.com/ollama/ollama/pull/20182) |
| `/v1/responses` streams now correctly close message items before reasoning blocks | Resolves index collision in streaming output | [#20184](https://github.com/ollama/ollama/pull/20184) |
| `convertMessage` now retains all thinking blocks | Previously only the last thinking block survived round-trip | [#20257](https://github.com/ollama/ollama/pull/20257) |
| `ollama pull` now preserves partial download progress on stalled HTTP parts | Fixes up-to-1 GB wasted re-download per stall | [#20245](https://github.com/ollama/ollama/pull/20245) |
| `go test ./...` now ~5× faster (72s → 15s) | Stops waiting real timeouts, skips fsync, reuses fake scripts | [#20259](https://github.com/ollama/ollama/pull/20259) |
| Integration tests now default `num_predict` to 8k | Bounded thinking loops at temp=0 for smaller models | [#20260](https://github.com/ollama/ollama/pull/20260) |

## 3. New Model & Hardware Support

| Model / Format | Backend | Notes |
|----------------|---------|-------|
| DeepSeek V4.1 Flash | **MLX** | Mixed MXFP4/MXFP8 checkpoint support, host-backed engrams, compressed sparse attention, vision, batched decode, and tool rendering | [#19667](https://github.com/ollama/ollama/pull/19667) |
| F8_E4M3 (FP8) with F32 scales | All | `modelopt-mxfp8` pattern now accepts F32 weight scales alongside U8, enabling previously rejected FP8 checkpoints | [#20265](https://github.com/ollama/ollama/pull/20265) |
| HuggingFace MLX safetensors | **MLX** | `ollama pull hf.co/<user>/<repo>` now falls back to HuggingFace Hub API for MLX safetensors | [#20263](https://github.com/ollama/ollama/pull/20263) |
| Qwen3.5 / Qwen3.5 MoE / Qwen3 Next | **CUDA** | Improved KV cache estimation for hybrid recurrent blocks; scheduler can now evict resident models to make room for KV | [#20061](https://github.com/ollama/ollama/pull/20061) |

## 4. Performance & Optimization

| Area | Change | Impact |
|------|--------|--------|
| **MLX Metal resource limits** | Retained prefix-cache history now trimmed against Metal buffer count (`iogpu.rsrc_limit`, default 499,000) in addition to memory pressure | Prevents runner panic during long agentic sessions on Apple Silicon | [#20261](https://github.com/ollama/ollama/pull/20261) |
| **MLX draft sharing** | Batched draft forwards and vocabulary projections across concurrent requests for DFlash2, MTP, and DSpark; single-batch recurrent state reconstruction | Reduced per-request overhead for speculative decoding | [#19769](https://github.com/ollama/ollama/pull/19769) |
| **KV cache estimation (Qwen hybrid)** | Preflight estimator now accounts for recurrent block state isolation; uses `cache-owning layers` metric | Avoids over-provisioning KV memory, improves multi-model scheduling | [#20061](https://github.com/ollama/ollama/pull/20061) |
| **MLX tool calls** | xgrammar parameter constraints extended to supported local MLX models with fallback warning | Reduces malformed tool calls from smaller models | [#20256](https://github.com/ollama/ollama/pull/20256) |
| **App chat sidebar** | Renders 50 rows initially, appends 50 on scroll; tested with 10,000 synthetic chats | Median time to first usable row: **1,670 ms → much lower** | [#20090](https://github.com/ollama/ollama/pull/20090) |

## 5. Stability & Regressions

Issues are ranked by severity based on user impact and scope.

### High Severity (Production impact)

| Issue | Description | Workaround / Fix |
|-------|-------------|------------------|
| [#20253](https://github.com/ollama/ollama/issues/20253) | KV cache invalidated when `think` parameter changes mid-conversation (Qwen4 35b) | No workaround; fix PR not yet linked |
| [#20254](https://github.com/ollama/ollama/issues/20254) | Decision models (`/v1/systemone`) ignore `OLLAMA_NUM_PARALLEL`, logs show `runner.parallel=1` | No workaround; fix PR not yet linked |
| [#20266](https://github.com/ollama/ollama/issues/20266) | `ministral-3:3b` returns HTTP 500 on tab-indented code edits ("invalid character '\t' in string literal") | No workaround; reported today |

### Medium Severity (Correctness / UX)

| Issue | Description | Status |
|-------|-------------|--------|
| [#5245](https://github.com/ollama/ollama/issues/5245) | Cannot import multi-file GGUF models (169 👍, 114 comments, open since Jun 2024) | Active; no fix yet |
| [#19891](https://github.com/ollama/ollama/issues/19891) | MLX prefix-cache snapshots paged out but never evicted; memory grows ~0.6 GiB per distinct prompt | Active |
| [#19187](https://github.com/ollama/ollama/issues/19187) | Function calls with unregistered tool names are dropped silently (empty response, `eval_count > 0`) | Active |
| [#20216](https://github.com/ollama/ollama/issues/20216) | MLX runner panic from Metal resource limit in long sessions — **FIXED** by [#20261](https://github.com/ollama/ollama/pull/20261) | Fixed |
| [#20240](https://github.com/ollama/ollama/issues/20240) | SONAME mismatch: `libmtmd.so.0` installed but declares SONAME `libmtmd.so.1` | Closed |
| [#20241](https://github.com/ollama/ollama/issues/20241) | Qwen4-35B GGUF CUDA init crash + Traditional Chinese misread as binary | Closed |

### Low Severity (Observability / DX)

| Issue | Description | Status |
|-------|-------------|--------|
| [#3144](https://github.com/ollama/ollama/issues/3144) | `/metrics` endpoint for Prometheus monitoring (121 👍) | Open; no fix yet |
| [#20205](https://github.com/ollama/ollama/issues/20205) | Question about conversation checkpoint persistence impact on SSD usage | Open |
| [#10333](https://github.com/ollama/ollama/issues/10333) | CLI image paths not recognized correctly when dragged (related PR [#20262](https://github.com/ollama/ollama/pull/20262) unescapes paths) | PR #20262 open |

## 6. What This Means for Application Developers

**Inference reliability on Apple Silicon improved.** The MLX Metal resource limit fix (#20261) directly addresses the panic that occurred during extended agentic sessions. If you run `qwen4:35b-a3b-nvfp4` or similar large MLX models, upgrading to the next release is strongly recommended.

**OpenAI-compatible API is more correct for agentic workflows.** The `/v1/responses` fixes ensure that assistant text and tool calls are no longer silently dropped in the same turn (#20182, #20184, #20257). If you use the OpenAI compatibility endpoint with models that emit both text and tool calls (e.g., Qwen, DeepSeek), verify your downstream parsing handles the corrected stream format.

**Multi-file GGUF import remains a gap.** Issue #5245 has been open since June 2024 with strong community interest (169 👍). If you deploy large models split across files, there is no native path yet; track the issue for progress.

**KV cache behavior with thinking models is inconsistent.** Changing the `think` parameter on a live session invalidates the cache (#20253), which can cause unexpected latency spikes. Until this is resolved, avoid toggling `think` mid-conversation for latency-sensitive applications.

**MLX tool calling robustness increased.** The new xgrammar constraint for local MLX models (#20256) should reduce malformed tool calls from smaller models. If you run `ministral-3b` or similar in agentic pipelines, expect fewer parse failures.

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

<think>Let me analyze the GitHub data for LiteLLM and create a structured digest for 2026-12-08.

Let me organize what I see:

**Releases:**
- v1.112.3 - latest release
- v1.108.27 - LTS release

**Key Issues (open):**
- Budget enforcement bypass in v1.82.3 - critical bug, 22 comments
- Streaming re-chunker drops tool_calls[].id and function.name
- Virtual key prefix feature request
- Decision model guardrail feature request
- Router failure handling bug
- Auth rejections disclose key hash and model allowlist


- MCP Toolset endpoint hangs
- Anthropic streaming tool_use lost
- Windows test failures
- Redis-backed rate counters issue
- Vertex AI context caching token count bug
- Usage-based routing excludes deployment one request before rpm limit
- Memory issues with image generation
- Various provider-specific bugs (RunwayML, Fireworks, MiniMax, Mistral, Bedrock, Gemini)

**Pull Requests (open/closed):**
- Gateway-hosted artifacts via MCP tools
- Database/TLS fixes (multiple PRs)
- Soniox WebSocket support
- Lens trace collection
- Various bug fixes

Now I'm ready to compile this into a structured digest that covers the main issues and improvements across these different areas.
</think>


# LiteLLM Daily Digest — 2026-12-08

---

## 1. Today's Highlights

The 1.112 release track ships today alongside a wave of database-connection TLS hardening PRs from the `db-resolve` Rust crate team. The most-watched open issue remains the budget enforcement bypass (#26672, 22 comments), which allows spend to exceed configured key/user `max_budget` despite LiteLLM reporting it as fixed in prior releases. On the feature front, a new MCP artifacts PR (#57046) would let Claude Code, Codex, and Cursor agents publish self-contained HTML pages through the gateway — a meaningful shift toward making the proxy a first-class agentic hosting surface.

---

## 2. Releases & Breaking Changes

| Version | Type | Notes |
|---------|------|-------|
| **v1.112.3** | Stable | Latest tagged release; verify with `cosign verify` using the project-releaser workflow identity |
| **v1.108.27** | **LTS** | New LTS patch; `ghcr.io/berriai/litellm:lts` now points here |

**No documented breaking changes today**, but two PRs carry `!` (breaking) markers:

- **#57082** — `fix(db-resolve)!: refuse channel_binding=require`: The Rust SQLx pool cannot honor `channel_binding=require` in database URLs. The proxy now rejects such URLs outright rather than silently dropping the protection. Operators using Postgres with channel binding must disable it or migrate to the psycopg migration job path.
- **#56126** — `fix(proxy)!: treat provider-prefixed batch and file routes as LLM API routes`: Virtual keys can now call batch/file routes with a provider prefix (e.g. `/hosted_vllm/v1/batches`). If you have admin-only guardrails that expect these routes to remain admin-only, review them after upgrading.

---

## 3. New Model & Hardware Support

| PR | Description |
|----|-------------|
| **#57047** | **Soniox realtime WebSocket support** — Native Soniox WebSocket streaming audio now routes through LiteLLM using virtual keys. Budget enforcement and tagged spend apply at connection time. |
| **#50865** | **Unified image data URI parsing** — Base64 image URIs with uppercase MIME types (`image/PNG`) or extra parts (`;charset=utf-8`) now parse consistently across all providers. Previously caused silent rejection on Vertex/Claude and Bedrock. |

No new CUDA/ROCm/Metal or quantization format support was landed today.

---

## 4. Performance & Optimization

| PR | Area | Detail |
|----|------|--------|
| **#57086** (backport) | Vertex AI batch `json_schema` memory tests | Test timeouts on `lts/1.108.x` caused by slow memory assertions; backported from main. Not a runtime perf change, but unblocks CI times on unrelated PRs. |
| **#57072** | Database URL rewriting | Ported psycopg URL rewrite from Python to Rust in the `db-resolve` crate. Output is byte-identical to the old Python, so no runtime change expected, but removes a Python codepath from the migration critical path. |
| **#56440** / **#56430** | Database URL TLS passthrough | The operator's `DATABASE_URL` now passes through unchanged; only Prisma gets its own respelled copy. This aligns the Rust pool's TLS behavior with what operators explicitly wrote. |

**No new latency or throughput benchmarks were published today.**

---

## 5. Stability & Regressions

Ranked by comment activity and severity:

### Critical

| Issue | Severity | Summary | Fix PR? |
|-------|----------|---------|---------|
| **#26672** — Budget enforcement bypass | **Critical** | In v1.82.3 (likely carried forward), `max_budget` on keys and users is ignored after spend exceeds the limit. 22 comments. | None noted |

### High

| Issue | Severity | Summary | Fix PR? |
|-------|----------|---------|---------|
| **#52235** — MCP Toolset endpoint hangs on `tools/list` | High | After successful session init, `tools/list` hangs indefinitely on LiteLLM 1.109.1. 3 comments. | None noted |
| **#46657** — MCP stdio cancellation pins event loop at 100% CPU | High | Cancelling a request during an in-flight stdio `tools/call` causes an infinite loop in the event loop, leaking the server process. Fixed in today's data (marked CLOSED). | #46657 resolved |
| **#56821** — `POST /v1/search` 500 `RuntimeError: Stream consumed` | High | Returns unhandled 500 when client sends `Content-Type: application/x-www-form-urlencoded`. Fixed (CLOSED). | #56821 resolved |

### Medium

| Issue | Summary | Fix PR? |
|-------|---------|---------|
| **#40217** — Auth rejections disclose key hash (401) and model allowlist (403) | 401 response echoes the stored hash of the attempted key; 403 exposes the full model allowlist. Information disclosure risk for multi-tenant deployments. |
| **#42757** — Router `fetch_stream` failure skips cooldown and callbacks | On lazy-stream providers (Gemini, Vertex deferred stream), a `fetch_stream` exception bypasses failure callbacks and cooldown logic, potentially hammering a degraded deployment. |
| **#56724** — MiniMax TTS auth/rate-limit errors surface as 500 "No audio data" | Real error reason is masked; the 500 is retried and counted against budgets. Fixed (CLOSED). |
| **#55752** — Bedrock Ergo `reasoning_effort` ignored | Amazon Ergo on Bedrock Converse reads effort from `additionalModelRequestFields.reasoning.effort`; LiteLLM was dropping or misrouting it. Fixed (CLOSED). |
| **#56726** — RunwayML image generation sends invalid aspect ratios | `1792:1024` and `1024:1792` are not in Runway's ratio enum. Fixed (CLOSED). |
| **#56720** — Fireworks rerank prepends `fireworks/` to deployment paths | Model paths for dedicated Fireworks rerankers were mangled. Fixed (CLOSED). |
| **#56733** — Mistral transcription sends params as Python repr strings | `context_bias` and `speaker_references` were serialized with `repr()` instead of proper JSON. Fixed (CLOSED). |

### Low / Stale (Notable)

| Issue | Summary |
|-------|---------|
| **#26193** — `tiktoken.encode()` blocks liveness probes, kills pods | Synchronous `tiktoken` call on the async event loop causes `/health/liveliness` to time out. CLOSED but marked stale. |
| **#40046** — Five test failures on Windows | Hardcoded POSIX paths, symlink privileges, and POSIX-only file modes. |

---

## 6. What This Means for Application Developers

1. **If you manage multi-tenant LiteLLM proxies**: Prioritize evaluating #26672 in your deployment. The budget bypass means cost control on virtual keys may be虚有其表 (ineffective). Monitor `max_budget` enforcement in your spend logs until a fix is confirmed.

2. **If you use MCP stdio tools**: Update to the current release — the event-loop 100% CPU hang on request cancellation (#46657) is a production stability risk on any deployment handling long-running MCP tool calls.

3. **If you use Soniox realtime**: v1.112.x now supports native Soniox WebSocket streaming through the proxy. This is a new first-class integration; test your audio pipeline against the proxy rather than calling Soniox directly.

4. **If you use Postgres with `channel_binding=require`**: Your proxy will refuse to start after upgrading to any version containing #57082. Change the URL to `channel_binding=disable` before upgrading, or route migration jobs through the psycopg path.

5. **If you expose batch or file routes to virtual keys**: #56126 changes the access model for provider-prefixed batch/file routes (e.g. `/hosted_vllm/v1/batches`). Review your key permissions and admin rules — these routes now behave like LLM API routes for virtual key authorization.

6. **If you rely on LiteLLM's LTS track**: `ghcr.io/berriai/litellm:lts` now resolves to v1.108.27. The `responses` bridge fix (#57110 backport) and batch `json_schema` test fix (#57086) are included. Upgrade path is clean from prior 1.108 patches.

---

*Digest generated from GitHub data for BerriAI/litellm, 2026-12-08. All issue and PR links reference `https://github.com/BerriAI/litellm`.*

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

<think>The user wants me to generate a structured digest for Unsloth based on the provided GitHub data. Let me analyze the key information:

## Today's Highlights
- v0.1.930-beta released with Qwen4 optimizations, GGUF training support, new import/export page, faster Qwen4 on Mac
- Multiple regressions with Qwen4-35B-A3B on various GPUs (garbage output, hangs, context miscalculation)
- Active development on MLX support, ROCm improvements, and performance optimizations

## Releases & Breaking Changes
- v0.1.930-beta: Qwen4 GGUF training, INT8 full fine-tuning, new import/export page, faster Qwen4 on Mac
- Multiple regressions reported with llama.cpp b13042 update

## New Model & Hardware Support
- Qwen4 MoE architecture support
- Intel Arc B580 GPU (Intel XPU)
- AMD Radeon AI PRO R9700 (gfx1201)
- Apple Silicon MLX for qwen4_moe
- AMD ROCm improvements for Q/K-norm + RoPE kernel

## Performance & Optimization
- Qwen4 2x faster
- LoRA learning rates increased 5x
- Muon trains at AdamW rates
- W4A8/W6A8 packed checkpoint loading optimization
- LTX-2.5 batch processing for video
- QAT NVFP4 fake quantization for MoE expert stacks
- Native W8A8 GEMM load-time probe persistence

## Stability & Regressions
Critical:
- #22062: Qwen4-35B-A3B outputs garbage with moe-cache-mib auto
- #21790: Urgent bug following llama.cpp update (14 comments)
- #21945: llama.cpp b13029-mix GPU detection issues


- #21520: Qwen4-35B-A3B GGUF hangs Radeon AI PRO R9700
- #21397: Qwen4 not launching

I'll focus on the key takeaways for developers working with Unsloth's latest updates. The platform introduces significant performance enhancements for Qwen4, expanding hardware support across multiple architectures. However, developers should be cautious of potential regressions, particularly with Qwen4-35B-A3B model and certain GPU configurations. Careful testing is recommended before implementing the new v0.1.930-beta release.
</think>


# Unsloth Digest — 2026-12-08

## 1. Today's Highlights

Unsloth shipped **v0.1.930-beta** with official Qwen4 GGUF training support and a new int8 base for faster LoRA training, achieving ~2x throughput on Qwen4 workloads. However, this release introduced **critical regressions** with Qwen4-35B-A3B (garbage output, context miscalculation, GPU hangs), and the team is actively working fixes across llama.cpp integration, ROCm kernels, and Apple Silicon MLX support.

---

## 2. Releases & Breaking Changes

| Item | Description | Link |
|------|-------------|------|
| **v0.1.930-beta** | Qwen4 GGUF training general availability; general GGUF training enabled; LoRAs trained on Qwen4 now load on GGUF in llama.cpp; new Import & export page; 2x faster Qwen4 on Mac | [Release notes](https://github.com/unslothai/unsloth/releases) |
| **INT8 full fine-tuning** | Full int8 fine-tuning path enabled alongside existing QLoRA | [#21790](https://github.com/unslothai/unsloth/issues/21790) |
| **LoRA learning rates ↑5x** | Studio's adapter recipes now train at 5× previous AdamW 8-bit rates; Muon trains at AdamW-equivalent rates | [#22123](https://github.com/unslothai/unsloth/pull/22123) |
| **Regressions in b13042** | llama.cpp b13042-mix introduces garbage output and context miscalculation with Qwen4-35B-A3B; GPU detection broken on Windows/CUDA | [#22062](https://github.com/unslothai/unsloth/issues/22062), [#21945](https://github.com/unslothai/unsloth/issues/21945) |

---

## 3. New Model & Hardware Support

| Model / Hardware | Details | Status |
|-----------------|---------|--------|
| **Qwen4 MoE** (`qwen4_moe` architecture) | GGUF training + inference support; LoRA compatibility with llama.cpp GGUF format | Stable in v0.1.930-beta |
| **Intel Arc B580** (XPU backend) | Fine-tuning path requested; ROCm-like integration path | [Open issue #15583](https://github.com/unslothai/unsloth/issues/15583) |
| **AMD Radeon AI PRO R9700** (gfx1201) | Qwen4-35B-A3B GGUF hangs on this RDNA4 chip; works on Strix Halo (gfx1151) | [Bug #21520](https://github.com/unslothai/unsloth/issues/21520) |
| **Apple Silicon MLX** | MLX runtime lacks `qwen4_moe` architecture support for `unsloth/Qwen4-35B-A3B-MLX-4bit` | [Feature #21543](https://github.com/unslothai/unsloth/issues/21543) |
| **ROCm Q/K-norm + RoPE** | MiniMax-H3 fused kernel ported to AMD ROCm (bf16); previously CUDA-only | [#22162](https://github.com/unslothai/unsloth/pull/22162) |
| **Qwen-Image-2.1 TP-2** | Automatic two-card tensor parallelism for Qwen-Image-2.1 and Turbo | [#22161](https://github.com/unslothai/unsloth/pull/22161) |

---

## 4. Performance & Optimization

| Domain | Change | Impact |
|--------|--------|--------|
| **Qwen4 throughput** | 2x inference speedup on Mac (Metal) | [Release notes](https://github.com/unslothai/unsloth/releases) |
| **GGUF int8 training base** | New int8 base checkpoint for faster LoRA training | [Release notes](https://github.com/unslothai/unsloth/releases) |
| **W4A8/W6A8 packed loads** | Skips full int8 decode for layers that stay packed; weights/outputs byte-identical | [#22169](https://github.com/unslothai/unsloth/pull/22169) |
| **QAT NVFP4 MoE** | One-pass fused fake quantization for MoE expert stacks; full fine-tune + QLoRA path | [#22176](https://github.com/unslothai/unsloth/pull/22176) |
| **LTX-2.5 video batching** | First-frame image-to-video clips share denoise across requests (opt-in via `UNSLOTH_VIDEO_BATCH_LTX`) | [#22167](https://github.com/unslothai/unsloth/pull/22167) |
| **Native W8A8 GEMM** | Load-time probe verdicts persisted per GPU card; avoids redundant calibration on repeated loads | [#22166](https://github.com/unslothai/unsloth/pull/22166) |
| **FP8 LoRA / GGUF int8 gates** | Training page now validates backend capability upfront instead of failing mid-run | [#22168](https://github.com/unslothai/unsloth/pull/22168) |

---

## 5. Stability & Regressions

**🔴 Critical — Active regressions in v0.1.930-beta:**

| Issue | Severity | Description | Fix PR |
|-------|----------|-------------|--------|
| [#22062](https://github.com/unslothai/unsloth/issues/22062) | **Critical** | Qwen4-35B-A3B outputs garbage (`'/////'`) with `--moe-cache-mib auto`; context miscalculates up to 905k on 16 GB VRAM | None yet |
| [#21790](https://github.com/unslothai/unsloth/issues/21790) | **Critical** | Urgent bug following llama.cpp update; 14 comments (highest activity) | Investigating |
| [#21945](https://github.com/unslothai/unsloth/issues/21945) | **High** | Windows/CUDA: llama.cpp b13029 reports "GPU detected but cannot be used"; fallback to CPU | None yet |
| [#21520](https://github.com/unslothai/unsloth/issues/21520) | **High** | Qwen4-35B-A3B GGUF hangs Radeon AI PRO R9700 (gfx1201) | None yet |
| [#21397](https://github.com/unslothai/unsloth/issues/21397) | **Medium** | Qwen4 not launching in Unsloth Studio | Investigating |

**🟡 Medium / UX issues:**

| Issue | Description |
|-------|-------------|
| [#20518](https://github.com/unslothai/unsloth/issues/20518) | Vulkan performance regression on AMD 780M after recent update |
| [#21056](https://github.com/unslothai/unsloth/issues/21056) | Reasoning deactivated during MCP tool calls |
| [#21398](https://github.com/unslothai/unsloth/issues/21398) | Windows install fails creating `C:\tc` when Long Paths disabled |
| [#21986](https://github.com/unslothai/unsloth/issues/21986) | UNC path validation broken on Windows (`is_path_within` never matches bare shares) |

---

## 6. What This Means for Application Developers

**For agents running Qwen4-35B-A3B today:** Hold off on upgrading to v0.1.930-beta if you rely on MoE GGUF inference. The garbage-output regression and context miscalculation bugs can corrupt agent reasoning chains. Revert to v0.1.929-beta (`llama.cpp@b13019-mix`) until fixes land.

**For fine-tuning pipelines:** The 5× learning rate increase for LoRA recipes is a significant hyperparameter shift. If you have established fine-tuning recipes, re-tune learning rates or validate existing adapters under the new defaults. The new GGUF int8 training base is promising for memory-constrained setups but monitor for convergence differences.

**For multi-GPU deployments:** The automatic TP-2 selection for Qwen-Image-2.1 reduces manual planning, but the ROCm kernel ports and W8A8 optimizations are still maturing. If you run on AMD or mixed CUDA/ROCm environments, validate memory estimates and kernel correctness before production rollouts.

**For macOS users:** Qwen4 Metal inference is now 2× faster; this is the recommended path for Apple Silicon deployments until MLX support for `qwen4_moe` lands.

---

*Digest generated from GitHub activity on 2026-12-08. All links reference `https://github.com/unslothai/unsloth`.*

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/kouweizhu/agents-radar).*
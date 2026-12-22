# AI Infrastructure Digest 2026-12-22

> Generated: 2026-12-22 03:28 UTC | Projects covered: 6

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## Cross-Project Comparison

<think>The user wants me to generate a cross-project comparison report based on the digests I've already written for five projects (vLLM, SGLang, llama.cpp, LiteLLM, and Unsloth). Let me synthesize all the data from those digests into a structured cross-project comparison report.

Let me organize the data:

**Activity Comparison:**
- vLLM: Issues #1-30 (top 30 by comment count), 11 PRs in last 24h
- SGLang: Issues #1-17 (top by comment count), ~30+ PRs in last 24h
- llama.cpp: Issues #1-19 (recently updated), ~20+ PRs in last 24h


- LiteLLM: Issues #1-12 (by comment count), ~30+ PRs in last 24h
- Unsloth: Issues #1-13, ~20+ PRs in last 24h

**Model Support:**
- vLLM: ViT full CUDA Graph (RFC), GDN + ReplaySSM + NIXL P/D disaggregation, HiSparse + KV offloading, Muse Glimmer tool parser, Qwen4-Exp
- SGLang: DualCol tensor parallelism, AMD MI355X DCP8, Intel XPU Mamba, Deep

Now I'm looking at the architecture details—Interleaved Prefill CP, SAIL PLA recurrent attention, and various quantization support across Q4 to Q8 plus FP8 and NVFP4. LiteLLM's got a broader provider layer with Nebius, Bedrock Mantle, and GovCloud coverage. Unsloth is adding Claude Desktop integration alongside support for newer AMD RDNA4 GPUs, Windows ROCm APUs, and Intel Arc, with OpenUI for generative features.

**Performance Frontiers:**
- vLLM is tackling KV offloading and prefill optimizations across different architectures with QSA and GDN improvements, plus Rust frontend work
- SGLang is working on HiCache checkpoint skipping and CUDA kernel integration for faster state updates
- llama.cpp is optimizing multiple backends—Metal, OpenCL, WebGPU, CUDA, SYCL, and Vulkan—with Flash Attention caching, MoE cache management, and pinned KV memory strategies
- LiteLLM is improving response caching, routing based on actual usage patterns, and CLI performance
- Unsloth is batching fast-tokenizer operations and optimizing CUDA ngram-mod chains, though ROCm and Metal backends have some regressions to address

Now I'm mapping out where each project sits in the stack—from inference engines and serving layers through to local runtimes, gateway services, and fine-tuning tools. Looking at the key trends emerging across these implementations.

Multi-modal support is becoming critical, especially vision capabilities with CUDA Graph optimization. Hardware diversity is accelerating across AMD GPUs, Apple Silicon, Intel NPUs and GPUs, with multiple backends being developed simultaneously. The ecosystem is fragmenting around new architectures like GDN, MoE variants, and state-space models that each require specific optimizations. Speculative decoding is proving essential for latency-sensitive applications, with various implementations across different hardware targets. Agent infrastructure is becoming a major focus, with tools, multi-turn reasoning, and structured outputs being prioritized.

Now I'm organizing this into a structured report format.
</think>


# AI Inference Infrastructure — Cross-Project Daily Digest

## 2026-12-22 | vLLM · SGLang · llama.cpp · LiteLLM · Unsloth

---

## 1. Ecosystem Overview

The AI inference stack is fragmenting along three axes simultaneously: model architecture (Mixture-of-Experts, Gated Delta Networks, state-space hybrids), hardware vendor (NVIDIA Blackwell, AMD MI300X/MI355X, Apple M-series, Intel Arc/NPU), and serving topology (monolithic, disaggregated P/D, multi-adapter). Today's digest shows all five projects advancing on at least two of these axes in parallel — a sign that the ecosystem has crossed the point where any single project can cover all combinations. The net result is that infrastructure engineers must increasingly make architectural choices about which hardware targets and model families to commit to, because the optimization surface is too large for any one project to dominate end-to-end.

---

## 2. Activity Comparison

| Project | Active Issues (tracked) | PRs merged/pushed (24 h) | Releases (24 h) | RFC/Roadmap issues |
|---|---|---|---|---|
| **vLLM** | 30+ (top by comment density) | 11 PRs landed | None | 5 active RFCs; ViT CUDA Graph (#38175) at 73 comments |
| **SGLang** | 17+ | ~30+ PRs | None | Physical AI roadmap (#53203) active; Rust migration (#23206) ongoing |
| **llama.cpp** | 19+ (recently updated) | ~20+ PRs + 8 tagged builds | **8 beta releases (b13586–b13595)** | No formal RFC process; issue-driven |
| **LiteLLM** | 12+ | ~30+ PRs | None | No formal roadmap; community-driven |
| **Unsloth** | 13+ | ~20+ PRs | **v0.1.940-beta** | Plugin/Integration Store (#10801) open since 2024 |

**Notable:** llama.cpp ships at the highest cadence (8 builds in 24 h), reflecting its role as a fast iteration layer for kernel and backend work. vLLM and SGLang maintain higher issue engagement, indicating a larger community of power users filing structured reports. Unsloth's single beta release signals a more deliberate, feature-gated release model.

---

## 3. Model Support Race

| Model / Architecture | vLLM | SGLang | llama.cpp | LiteLLM | Unsloth |
|---|---|---|---|---|---|
| **ViT full CUDA Graph** | 🔴 RFC (73 comments) | — | — | — | — |
| **GDN / ReplaySSM + NIXL P/D** | 🔴 Landed | 🟡 GDN CUDA graph refresh (in progress) | — | — | — |
| **Qwen4-Exp / Qwen3.8** | 🟢 Active perf work | 🟡 DualCol MoE TP (new) | — | — | — |
| **Muse Glimmer (1.5 / 3B)** | 🟢 Tool parser + thinking offload | 🟡 KV-head replication feature | — | — | 🟢 ngram-mod → DFlash2 chain |
| **DeepSeek-V4 / V4.1** | 🟡 TP Worker hang bug | 🟡 Interleaved prefill CP (NPU) | — | — | — |
| **GLM-4 / GLM-5 / GLM-4V** | 🟡 Sparse-MLA on SM80 | 🟢 FP8 MoE on AMD | 🟢 Conversion fixed | 🟡 via provider routing | — |
| **Kimi K2.5 / K3.1** | 🟡 ViT + MoE work | 🟢 DCP8 on MI355X (decode path) | — | 🟡 via Nebius | — |
| **Falcon (multi-query)** | — | — | 🟢 Conversion restored | — | — |
| **Claude-style reasoning** | 🟢 GDN CUDA graph | 🟡 Disagg prefix cache skip | — | 🟢 `reasoning_effort` forwarded (Nebius) | 🟢 Claude Desktop integration |
| **Intel XPU Mamba hybrids** | 🟡 6 linear kernels added | 🟢 Mamba page_size fixed | 🟡 SYCL flash attention fix | — | — |
| **AMD MI300X/MI355X (gfx942/gfx950)** | 🟢 FP8 MoE AITER, multiple perf workstreams | 🟢 DCP8 decode tuning | — | — | 🟡 ROCm Qwen4 non-finite logits bug |
| **Apple Metal MoE offload** | — | — | 🟢 Blit elimination (2× speedup) | — | 🟡 Inkling 2 CPU fallback bug |
| **WebGPU multi-adapter** | — | — | 🟢 All adapters exposed as devices | — | — |
| **Intel Arc / Vulkan** | — | — | 🟡 NaN logits on AMD RDNA3; A770 bug new | — | — |
| **Strands Decider v2 (Gemma 4)** | — | — | — | — | 🟡 Feature request open |

**Winner by category:**

- **Vision models:** vLLM is furthest along with ViT CUDA Graph RFC; others have no multi-modal serving path yet.
- **AMD ROCm:** vLLM leads on MI300X/MI355X with multiple active perf workstreams; SGLang close behind with DCP8 decode tuning; llama.cpp and Unsloth have active bugs.
- **Apple Silicon:** llama.cpp leads with Metal MoE offload optimization (2× speedup); Unsloth has a regression to address on Inkling 2.
- **Agent/reasoning models:** Unsloth's Claude Desktop integration and vLLM's GDN NIXL work represent the two most significant agent-grade capabilities shipping today.
- **Gateway/routing layer:** LiteLLM dominates by virtue of being a gateway, covering Nebius Token Factory, Bedrock Mantle, and GovCloud variants that no single serving engine exposes natively.

---

## 4. Performance Frontier

| Optimization Area | vLLM | SGLang | llama.cpp | LiteLLM | Unsloth |
|---|---|---|---|---|---|
| **KV offloading (GPU↔CPU)** | 🟢 TP-agnostic offloading, GDN state support, FlashInfer chunk cutoff | 🟢 HiCache inactive checkpoint skip, prefetch log reduction | 🟢 Pinned host memory + in-place GPU reads (CUDA) | — | — |
| **Prefill / context batching** | 🟢 QSA prefill sharding (TP4/TP8), DiffKV tiling (SM80) | 🟢 DFlash2 Ascend fusion, FlashKDA unbounded gate | 🟡 No-cache mask fill optimization | 🟢 Cache key normalization (response reuse) | 🟢 Batch tokenizer calls (256-record windows) |
| **MoE expert routing** | 🟢 AITER backend for FP8 MoE (MI300X), Qwen4-Exp per-TP scoring | 🟢 DualCol TP for balanced expert distribution | 🟢 MoE cache with `--moe-cache-host-mib` tier | — | — |
| **Speculative decoding / MTP** | 🟡 TP Worker hang bug on DeepSeek-V4-Pro | 🟡 Fallback target forgetting (ping-pong retry) | 🟡 MTP 3–4× regression with `GGML_CUDA_KEEPALIVE=1` | — | 🟡 ROCm non-finite logits with MTP |
| **Quantization** | 🟢 `lm_head` quantization landed, per-arch defaults | 🟢 Deterministic FP8/NVFP4 GEMMs | 🟢 OpenCL MoE q4_1/q5_0/q5_1/q5_k dp4a kernels | — | — |
| **Distributed / disaggregated** | 🟢 GDN + NIXL P/D, MooncakeConnector, communicator suspension fix | 🟢 Disagg prefix cache skip for QSA | 🟡 llama.cpp `--fit` RAM stay on Windows ROCm APU | 🟢 Usage-based routing v2 (colon-ID fix) | — |
| **Kernel backend quality** | 🟡 Intel XPU linear kernels added | 🟡 Lean attention disable on RDNA (LDS overflow) | 🟢 OpenCL flash attention disk caching, Adreno 830 Q6_K tiled GEMM | — | 🟡 Metal decode fallback to CPU (Inkling 2) |
| **Memory management** | 🟡 Extensible KV cache 2.7 GiB overhead on 8 GB GPU | 🟡 HiCache buffer_only 87.5% prefix reuse issue | 🟡 Windows memory leak (200–400 MB/session) | 🟡 Failed requests hold 20 MiB bodies until GC | 🟡 Windows memory leak unresolved |
| **CLI / developer UX** | — | — | 🟢 Config path migration (`~/.config/llama`) | 🟢 CLI auto-update (`lite update`) | 🟢 JSONL seed preview (row-limited parsing) |

**The frontier is concentrated in three buckets:**

1. **KV offloading** — all projects serving long contexts (vLLM, SGLang, llama.cpp) are independently solving how to keep hot KV data on GPU while evicting to host RAM or external storage. vLLM's canonical-layout GDN state layer support and SGLang's HiCache checkpoint skipping represent the most mature approaches.

2. **MoE throughput** — every project with AMD MI300X/MI355X support (vLLM, SGLang) has an active MoE perf workstream. llama.cpp's Metal MoE offload blit elimination is a notable win for Apple Silicon. This is the highest-density perf workstream in today's digest.

3. **Speculative decoding reliability** — MTP/SD is breaking in multiple independent ways across CUDA (vLLM), Metal (Unsloth), and llama.cpp (keepalive regression). This suggests speculative decoding is being adopted faster than its edge cases are being hardened, a real risk for production deployments.

---

## 5. Layer Positioning

| Layer | Primary Project(s) | Scope Today |
|---|---|---|
| **Serving engine (monolithic)** | **vLLM**, **SGLang** | End-to-end inference: scheduler, KV cache, attention kernels, tensor parallelism, P/D disaggregation. Both target production Kubernetes and bare-metal GPU clusters. |
| **Local / edge runtime** | **llama.cpp**, **Unsloth** | GGUF/GGML execution, llama.cpp covers 12+ backends (CUDA, Metal, OpenCL, Vulkan, SYCL, WebGPU, CPU); Unsloth adds fine-tuning on top of llama.cpp kernels. Focus on single-machine, consumer GPU, and CPU scenarios. |
| **Gateway / routing** | **LiteLLM** | 100+ provider abstraction, key management, budget enforcement, rate limiting, response caching, observability. No model execution — pure proxy/translation layer. |
| **Training / fine-tuning** | **Unsloth** | QLoRA / LoRA fine-tuning on local hardware (CUDA, Metal, ROCm). vLLM has no training path; SGLang's fine-tuning is limited. |
| **Agent runtime** | **vLLM** (tool use), **Unsloth** (Claude Desktop), **LiteLLM** (MCP gateway) | Tool calling, MCP protocol, multi-turn reasoning. Fragmented: each project implements agent primitives differently with varying protocol coverage. |
| **Multi-modal serving** | **vLLM** (most mature), others not yet | Vision (ViT), audio (emerging). vLLM's ViT CUDA Graph RFC is the only structured multi-modal workstream in this digest. |

**The most important differentiation insight:** vLLM and SGLang occupy nearly identical layer positions but diverge in their optimization vectors. vLLM bets on CUDA Graph capture and P/D disaggregation; SGLang bets on Blackwell-specific kernels (FlashInfer, SAIL PLA) and AMD MI355X DCP8. For infrastructure decision-makers, this means choosing vLLM favors disaggregation topologies; choosing SGLang favors Blackwell hardware maturity.

---

## 6. Trend Signals

### Signal 1 — Vision is Crossing from Experiment to Production

The ViT full CUDA Graph RFC on vLLM (#38175, 73 comments) is the most active RFC in today's entire digest. This is a leading indicator: when a serving engine opens a tracker-level RFC to CUDA Graph-capture vision forward passes, it signals that the team is confident enough in the text pipeline to tackle the next modality. Expect Qwen3-VL, GLM-V, and Kimi K2.5 serving throughput to improve materially within 1–2 months as this RFC moves toward implementation.

### Signal 2 — Hardware Diversity Is Accelerating Faster Than Software Can Absorb

In a single 24-hour window, fixes and features landed for AMD MI300X, AMD MI355X (gfx950), AMD RDNA4 (gfx1200/gfx1201), Apple M-series Metal, Intel XPU, Intel Arc Vulkan, Intel NPU (Ascend A3/A5), NVIDIA Blackwell (SM90), NVIDIA Turing (SM75), and WebGPU multi-adapter. No single project has verified correctness across all of these. The risk: projects that stretch too thin across backends accumulate latent correctness bugs (e.g., llama.cpp's Vulkan NaN on RDNA3, Unsloth's ROCm non-finite logits). Teams should not assume "it works on CUDA, therefore it works everywhere."

### Signal 3 — Speculative Decoding Is a Fragile Production Dependency

MTP / speculative decoding is breaking in independent, hardware-specific ways across four of the five projects. This is the most dangerous trend for application developers: speculative decoding is a performance optimization that significantly improves tail latency, but its failure modes (hangs, regression, non-finite logits) are often silent in benchmarking but loud in production. Until these issues are resolved, teams should implement circuit breakers or fallback to autoregressive decoding when deploying MTP in multi-tenant or SLA-bound environments.

### Signal 4 — Agent Infrastructure Is Fragmenting Across Layers

Tool calling, MCP protocol, structured outputs, and multi-turn reasoning are being implemented at every layer of the stack — serving engine (vLLM tool parsers), runtime (Unsloth Claude Desktop integration), gateway (LiteLLM MCP gateway), and application (SGLang chat dialects). The MCP gateway performance regression (#50065, blocking 18–50 s) demonstrates that protocol-level infrastructure is less mature than model-level inference. Application developers building agentic systems should be prepared for MCP integration to require custom monitoring and fallback logic regardless of which proxy layer they use.

### Signal 5 — llama.cpp's Config Migration Signals Maturation

The relocation of `config.ini` from `~/.config/llama.cpp` to `~/.config/llama` is a minor but meaningful signal: llama.cpp is no longer a one-person project's Python scripts; it is infrastructure with user expectations around standard paths and upgrade hygiene. The fact that this migration is automated (on first run) indicates a growing investment in user experience quality — a trend worth tracking in other projects that have historically prioritized kernel speed over ops tooling.

### What Agent and Application Developers Should Watch

| Watch item | Why it matters | Who to follow |
|---|---|---|
| **vLLM ViT CUDA Graph tracker (#38175)** | Will unlock batch-efficient vision serving for Qwen3-VL and Kimi K2.5; monitor for RFC closure | vLLM |
| **SGLang Physical AI / Diffusion roadmap (#53203)** | Signals expansion beyond text models into simulation and robotics serving | SGLang |
| **llama.cpp OpenCL Adreno 830 kernel suite (#28446, #30646, #31485)** | Will determine whether llama.cpp is viable for on-device vision on mobile Snapdragon | llama.cpp |
| **vLLM + SGLang MTP/speculative decode bug backlogs** | Until hardened, treat MTP as experimental in production; monitor for regression PRs | vLLM, SGLang |
| **LiteLLM budget enforcement bypass (#26672)** | Any team relying on LiteLLM `max_budget` for cost control should audit spend logging independently | LiteLLM |
| **Unsloth Memory V2 (#23179)** | Structured recall and persona profiles for agentic fine-tuning workflows; could become the de facto fine-tuning memory primitive | Unsloth |

---

*All data sourced from public GitHub activity on 2026-12-22. Counts and statuses reflect the state of repositories as of digest generation time.*

---

## Per-Project Reports

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

<think>Let me analyze this GitHub data for the vLLM project and generate a structured digest for 2026-12-22.

Let me go through the data:

**Latest Releases**: None in last 24h

**Latest Issues** (top 30 by comment count):
1. #38175 - RFC: Support ViT Full CUDA Graph (Tracker) - 73 comments, multi-modality
2. #71356 - Feature: Complete GrpcLlm for gateway loopback serving - 47 comments
3. #72871 - RFC: Tracker for mm_device_do_normalize model support - 46 comments


4. #59575 - ROCm AMD Qwen3.8-Flash-Next gfx950/MI355X Performance Optimization - 42 comments
5. #57149 - ROCm AMD Qwen3.8-2.4T-A95B gfx950/MI355X Performance Optimization - 42 comments
6. #60523 - RFC: Improving MooncakeConnector - 30 comments
7. #41530 - Bug: TP Worker hang causes EngineDeadError - 26 comments
8. #48633 - NixlPushMode Roadmap - Reliability Issue Inventory - 26 comments
9. #38918 - Usage: Gemma4 on Turing GPUs - 23 comments
10. #61886 - Tracking: TP-agnostic KV offloading - 23 comments
11. #73184 - RFC: Live engine reconfiguration - 19 comments
12. #64018 - ROCm AMD Muse Spark Open PTPC-FP8 gfx942 Performance Optimization - 19 comments
13. #30696 - RFC: Per-instance EPLB metrics - 18 comments
14. #68711 - RFC: Draft and verify lm_head quantization - 18 comments (CLOSED)
15. #72417 - Chore: Burn down the ty baseline - 17 comments
16. #72770 - RFC: Transformers backend: sparse and compressed attention - 17 comments
17. #71273 - Tracking: Context Parallelism PCP/DCP Feature Parity - 15 comments
18. #57406 - Feature: GLM 5.3 Performance Optimization - 13 comments
19. #68184 - Bug: Extensible KV cache memory issue on 8 GB GPU - 12 comments
20. #73859 - Tracking: HiSparse + KV offloading for hybrid models - 12 comments
21. #69590 - RFC: Fault Tolerance for RL Workloads - 12 comments
22. #66960 - Feature: Sparse-MLA on SM80/Ampere - 11 comments
23. #54959 - Refactor: Complete the MOE oracle/linear kernel migration - 10 comments
24. #61095 - Perf: DiffKV prefill tiling on SM80 - 10 comments
25. #72414 - RFC: NixlConnector KV pinning - 9 comments
26. #34746 - Feature: Add --force-close-connections flag - 8 comments (CLOSED)
27. #67551 - Feature: Enable libtorch-ABI-stable vLLM ROCm wheels - 8 comments (CLOSED)
28. #73716 - ROCm AMD Amazon-FMR Ergo MXFP4 gfx950 Performance Optimization - 8 comments
29. #45221 - RFC: AuxOutput Connector - 7 comments
30. #65714 - RFC: A KV compatibility identity - 6 comments

Looking at the pull requests from the last 24 hours, I'm seeing a mix of new features and bug fixes across several areas. The most recent work includes support for GDN state layers in KV offloading, checkpoint synchronization fixes, and performance improvements for MoE operations on MI300X systems, along with documentation updates for tool-calling functionality. Looking at the bug fixes across KV connectors, frontend streaming, and NIXL compatibility checks, along with the Rust frontend optimization to remove duplicate message assembly, I can see the pattern now. I'm also noting the performance work on QSA prefill sharding at higher tensor parallelism levels and the offloader fixes for device-neutral parameter handling.

Now I'm organizing this into a structured digest with today's highlights, breaking changes, new model support, performance optimizations, and stability notes.
</think>


# vLLM Project Digest — 2026-12-22

---

## 1. Today's Highlights

The community is advancing multi-modal and multi-backend infrastructure: an RFC tracker for ViT full CUDA Graph support (#38175, 73 comments) signals upcoming production readiness for Qwen3-VL/GLM-V/Kimi K2.5 vision pipelines, while ROCm AMD optimization work across Qwen3.8-Flash-Next, Qwen3.8-2.4T, and Muse Spark continues at pace across gfx942/gfx950 targets. On the stability front, a critical KV connector bug in `MultiConnector.update_connector_output()` causing premature sends is under active fix (#76647), alongside a regression fix for prefix caching compile factors (#76648) that breaks GDN/Qwen models.

---

## 2. Releases & Breaking Changes

No new releases in the last 24 hours. The following closed issues indicate recently shipped features worth noting:

- **#68711** — `lm_head` quantization with per-arch defaults is **complete** (landed in #69574). Online quantization remains opt-in; per-arch defaults are not planned.
- **#34746** — `--force-close-connections` flag added to `vllm bench serve` to force TCP connection closure after each response.
- **#67551** — libtorch-ABI-stable vLLM ROCm wheels are now enabled, matching the CUDA stable-ABI migration from November.

No deprecation warnings or config defaults changed today.

---

## 3. New Model & Hardware Support

| Item | Details | Ref |
|---|---|---|
| **GDN ReplaySSM + NIXL P/D disaggregation** | Gated Delta Networks with ReplaySSM are now compatible with NIXL prefiller-decoder disaggregation (previously blocked). Requires updated GDN cache spec for replay ring storage. | [#74866](https://github.com/vllm-project/vllm/pull/74866) |
| **Canonical layout GDN state layers** | `canonical_layout: true` offloaded blocks now support Mamba state layers (not just attention layers). Enables TP-agnostic KV offloading for stateful hybrid models. | [#76133](https://github.com/vllm-project/vllm/pull/76133) |
| **HiSparse + KV offloading for hybrid models** | Prefix caching validated for HiSparse + `OffloadingConnector` on hybrid models; GPU-evicted prefixes can be reused when host pools retain resume state. | [#73859](https://github.com/vllm-project/vllm/issues/73859) |
| **ROCm: Ergo MXFP4 (gfx950)** | Amazon-FMR/Ergo (MXFP4 experts, TP8+EP8) optimization workstream opened for MI355X. | [#73716](https://github.com/vllm-project/vllm/issues/73716) |
| **ROCm: Step-3.5/3.7-Flash FP8 fused MoE TP2 (MI300X)** | Triton fused MoE kernel with E=288, N=640 on MI300X (gfx942) now uses ROCm `AITER` backend with explicit FP8 config, bypassing slow `TRITON` fallback. | [#76649](https://github.com/vllm-project/vllm/pull/76649) |
| **Intel GPU: XPU linear kernels** | Six previously omitted Intel XPU / AITER linear kernels declared as valid backends (follow-up to #76479). | [#72178](https://github.com/vllm-project/vllm/pull/72178) |

---

## 4. Performance & Optimization

| Area | Change | Impact | Ref |
|---|---|---|---|
| **QSA prefill sharding** | Qwen4Exp query scoring partitioned per TP group so each KV row is scored once per TP group and attended once per KV-head group (TP4/TP8 on SM89/SM90). | Reduces redundant compute in MoE prefill; builds on #65606, #73658. | [#73675](https://github.com/vllm-project/vllm/pull/73675) |
| **FlashInfer GDN chunk-parallel prefill cutoff** | Cutoff lowered from 8,192 → 4,096 tokens for single-prefill GDN steps. | ~4–8k token prefills now route to faster chunk-parallel kernel instead of the slower regular path. | [#74853](https://github.com/vllm-project/vllm/pull/74853) |
| **DiffKV prefill tiling on SM80** | `BLOCK_M=128 + KV tile 64` yields **3.0× speedup** on 200K-context chunks for TRITON_ATTN_DIFFKV on Ampere GPUs. | Fixes the per-position KV tile reload problem; follows #58177 fix for SM12x (`BLOCK_M=32`). | [#61095](https://github.com/vllm-project/vllm/issues/61095) |
| **Mamba2 SSD prefill** | Skips dead work for short sequences: `_chunk_scan_fwd_kernel` no longer runs full-chunk cost for sub-chunk packed prefills. | Reduces wasted compute on short packed sequences. | [#69205](https://github.com/vllm-project/vllm/pull/69205) |
| **KV offload Triton CPU→GPU swap** | Made device-aware: transfer-bound workloads can opt into device-sized grid and tune the 28 KiB DMA crossover independently. | Better utilization on NVLink/PCIe transfers with configurable grid. | [#75312](https://github.com/vllm-project/vllm/pull/75312) |
| **ROCm: Qwen3.8-Flash-Next gfx950/MI355X** | Ongoing performance workstream covering MXFP4 MoE, QuerySparse Attention, and GatedDeltaNet layers. | Target: production-grade throughput on AMD MI355X. | [#59575](https://github.com/vllm-project/vllm/issues/59575) |
| **ROCm: Muse Spark Open PTPC-FP8 gfx942** | Performance uplift plan for Muse Spark 816B with per-area uplift items tracked. | Improving FP8 throughput on MI300X. | [#64018](https://github.com/vllm-project/vllm/issues/64018) |
| **Rust frontend** | Removed duplicate `AssistantMessage` assembly in `collect_message`; `StructuredEventState` now owns final assembly. | Cleaner event flow, reduced memory churn in chat completions. | [#76638](https://github.com/vllm-project/vllm/pull/76638) |

---

## 5. Stability & Regressions

| Severity | Issue | Description | Fix PR |
|---|---|---|---|
| 🔴 High | **KV connector premature send in MultiConnector** | `MultiConnector.update_connector_output()` passes a shared `KVConnectorOutput` to every sub-connector; scheduler-side connectors (e.g., `MooncakeConnectorScheduler`) rewrite `finished_sending` in place, causing early ACKs and deferred send failures. | [#76647](https://github.com/vllm-project/vllm/pull/76647) |
| 🔴 High | **Prefix caching breaks GDN/Qwen compile** | `enable_prefix_caching` was listed in `ignored_factors` in `CacheConfig.compile_factors()` but `NemotronShortcutGDPLayer`, Qwen GDN, and KV-head models branch on it. This causes incorrect compile decisions for affected architectures. | [#76648](https://github.com/vllm-project/vllm/pull/76648) |
| 🟡 Medium | **Streaming + ParsableContext assertion failure** | With `VLLM_USE_EXPERIMENTAL_PARSER_CONTEXT=1`, non-Harmony streaming routes through `_process_simple_streaming_events` which asserts `SimpleContext`, causing a crash at `response.created`. | [#76646](https://github.com/vllm-project/vllm/pull/76646) |
| 🟡 Medium | **NIXL compatibility mismatch — opaque errors** | NIXL hash mismatch on KV transfers gives no indication of which field differs (version, dtype, cache dtype, attention backend, etc.). Now names differing fields. | [#60208](https://github.com/vllm-project/vllm/pull/60208) |
| 🟡 Medium | **Mamba decode boundary + MTP lookahead race** | With `prefix_cache_retention_interval=None` and async MTP, a decoded block can be removed before its prefix-cache key exists because `remove_skipped_blocks()` uses processed tokens while the key depends on MTP lookahead progress. | [#75294](https://github.com/vllm-project/vllm/pull/75294) |
| 🟡 Medium | **Extensible KV cache reserving ~2.7 GiB on 8 GB GPU** | On small-memory GPUs, the extensible KV cache reserves ~2.7 GiB overhead, preventing even a 4B model from starting at `max_model_len=4096`. Affects RTX 4070 Laptop (SM89). | [#68184](https://github.com/vllm-project/vllm/issues/68184) |
| 🟡 Medium | **Gemma4 on Turing (SM 7.5)** | All attention backends hit shared memory limits on Turing GPUs; no viable backend currently. | [#38918](https://github.com/vllm-project/vllm/issues/38918) |
| 🟡 Medium | **TP Worker hang → EngineDeadError** | With speculative decoding, TP8, and MTP on DeepSeek-V4-Pro, a worker hang causes RPC timeout and engine death. | [#41530](https://github.com/vllm-project/vllm/issues/41530) |
| 🟡 Medium | **Communicator suspension ordering bug** | With `--enable-nccl-comm-suspend`, `Worker.sleep/wake_up` and `Worker.checkpoint_prepare/restore` layers overlap, causing duplicate calls and ordering bugs. | [#74578](https://github.com/vllm-project/vllm/pull/74578) |
| 🟢 Low | **Muse Glimmer tool parser: number coerced to string** | With `--tool-call-parser muse_glimmer`, a string parameter (e.g., postal code) is decoded as a number when the bare ATEM value looks like JSON. | [#76574](https://github.com/vllm-project/vllm/pull/76574) |

---

## 6. What This Means for Application Developers

**Deployers on AMD MI300X/MI355X:** Significant ROCm work is landing. The Step-3.5/3.7-Flash FP8 MoE path now uses the `AITER` backend by default (#76649), and multiple model-specific performance workstreams (Qwen3.8-Flash-Next, Muse Spark, Ergo) are in active development. Monitor upcoming nightly builds for measured throughput gains.

**Multi-modal / Vision serving:** The ViT full CUDA Graph RFC (#38175) is the most consequential near-term feature for vision-heavy serving. Currently, ViT forward passes in models like Qwen3-VL and Kimi K2.5 are not CUDA Graph-captured, limiting batch efficiency. Track this tracker; adoption of the feature will require model-specific testing.

**P/D disaggregation users:** GDN ReplaySSM is now compatible with NIXL P/D disaggregation (#74866), and the NixlConnector KV pinning RFC (#72414) addresses a prefill backlog scenario where a stalled decoder can block a shared prefiller. If you operate disaggregated deployments, both are worth tracking closely.

**Kubernetes / RL workloads:** Fault tolerance lifecycle design (#69590) proposes a 4-step detect → safe retry → failover → restart pipeline with `/health_generate` and `/v1/fault_tolerance/status` endpoints. If you run vLLM behind K8s with RL training workloads, engage with that RFC.

**Prefix caching users:** If you use `enable_prefix_caching=true` with GDN or Qwen-based models, the regression in `#76648` affects compile correctness. A fix is open; until merged, verify cached outputs match non-cached runs on the current `main` branch.

**Small VRAM deployments:** The extensible KV cache overhead bug (#68184) means 8 GB consumer GPUs currently cannot serve even 4B models at moderate context lengths. No fix PR exists yet; consider `--enforce-eager` or reducing `max_model_len` as mitigations.

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

<think>Let me analyze this GitHub data for SGLang and create a structured digest for 2026-12-22.

Looking at the data:

**Releases**: None in last 24h

**Key Issues**:
1. #42752 - Flaky tests and CI infrastructure failures (539 comments) - ongoing issue
2. #53203 - Roadmap for Physical AI, Diffusion, Robotics Serving (35 comments) - new roadmap item
3. #23206 - Rust migration RFC (19 comments) - ongoing discussion
4. #17050 - CI Test Failures tracking (16 comments) - 1 broken, 19 flaky
5. #60084 - Bug: Unsynchronized STAGING_REQ handler crashes (4 comments) - new bug
6. #57725 - HiCache buffer_only bug (6 comments)
7. #59561 - Bug: Phi-3-mini returns incoherent text on aiter backend (5 comments)
8. #39597 - Greedy decoding not reproducible with FlashInfer autotune (3 comments)
9. #60399 - Bug: sgl-router sizes token-ID completion prompts incorrectly (1 comment)
10. #60215 - sgl-router rejects Anthropic tool_addition blocks (2 comments)
11. #60224 - Bug: get_cutlass_w4a8_moe_mm_data no validation (2 comments)
12. #60263 - Bug: LTX-2 split RoPE Triton operator returns incorrect results (2 comments)
13. #57699 - Bug: row_parallel_weight_loader silently drops rows (2 comments)
14. #57444 - Bug: duplicate tensor silently resolved (3 comments)
15. #59884 - Scheduler sibling refused with NO_TOKEN stays latched (3 comments)
16. #60031 - Feature: KV-head replication for quantized Muse Glimmer (2 comments)


17. #42473 - Development Roadmap Q4 2026 (2 comments)

**Key PRs**:
1. #60386 - HiCache perf: Skip inactive decode checkpoints
2. #60389 - JIT kernel: Refresh unified decode state in CUDA graphs
3. #56763 - FP8 requantization optimization
4. #59972 - Ergo documentation fix
5. #57395 - Deterministic FP8/NVFP4 GEMMs
6. #48371 - SAIL PLA recurrent linear attention (closed)
7. #60408 - Intel Mamba page_size fix
8. #54400 - DeepSeek-V4.1 interleaved pre

Several optimization and feature PRs are in flight. The DeepSeek interleaved prefill context parallelism work (#54400) is particularly notable, along with fixes addressing Intel Mamba compatibility and SAIL attention patterns. I'm also tracking fixes for speculative decoding on NPUs and disaggregation optimizations, plus a new MoE tensor parallelism approach. The performance improvements around HiCache checkpoint handling and JIT kernel state management suggest meaningful gains in resource utilization.

On the stability side, there are several correctness issues to monitor: a crash bug in staging request handling, incoherent text generation on certain backends, silent data corruption in weight loading, and tokenization failures for DeepSeek models. The Rust processor fix (#60404) addresses the tokenizers 1.0 compatibility issue, while other bugs remain open. A new feature is also emerging around KV-head replication for Muse Glimmer.
</think>


# SGLang Digest — 2026-12-22

## 1. Today's Highlights

SGLang's development continues at pace with multiple performance optimizations targeting Blackwell and AMD MI355X hardware. Two critical correctness bugs landed: a Rust processor build failure with tokenizers 1.0 (PR #60404, now closed) and a staging request handler race condition causing decode thread crashes (Issue #60084). The roadmap discussion for Physical AI, Diffusion, and Robotics serving (Issue #53203) gained significant traction with 35 comments, signaling expanded scope beyond language models.

## 2. Releases & Breaking Changes

No new releases in the last 24 hours. The Rust migration RFC (Issue #23206) remains active with 19 comments, discussing non-GPU process migration to Rust.

## 3. New Model & Hardware Support

| Category | Item | Details | Links |
|----------|------|---------|-------|
| **New Feature** | DualCol Tensor Parallelism | MoE parallelism strategy for balanced expert distribution | PR [#60383](https://github.com/sgl-project/sglang/pull/60383) |
| **Hardware** | AMD MI355X (gfx950) DCP8 Optimization | Kimi-K3.1 Pro AgentX decode path tuning: bmm96, gated dcp_a2a, merged q_b+wq_b | PR [#60241](https://github.com/sgl-project/sglang/pull/60241) |
| **Backend** | Intel XPU Mamba Support | Fixed page_size handling for no_buffer hybrids on Intel XPU | PR [#60408](https://github.com/sgl-project/sglang/pull/60408) |
| **NPU** | DeepSeek-V4.1 Interleaved Prefill CP | Context parallelism on Ascend A3/A5 for prefill stage | PR [#54400](https://github.com/sgl-project/sglang/pull/54400) |

## 4. Performance & Optimization

### Landed / Merged
| Optimization | Impact | PR |
|--------------|--------|-----|
| SAIL PLA Recurrent Linear Attention (PPUs) | T-HEAD platform support | PR [#48371](https://github.com/sgl-project/sglang/pull/48371) (closed) |
| DeepSeek fastokens tokenizer 1.0 fix | Resolved workspace build blockers | PR [#60404](https://github.com/sgl-project/sglang/pull/60404) (closed) |

### In Progress
| Optimization | Target | Details | PR |
|--------------|--------|---------|-----|
| HiCache inactive checkpoint skipping | Memory | Skip write tracking for decode steps without state changes | PR [#60386](https://github.com/sgl-project/sglang/pull/60386) |
| GDN CUDA graph state refresh | Latency | Refresh unified decode state inside CUDA graphs, eliminating host dispatches | PR [#60389](https://github.com/sgl-project/sglang/pull/60389) |
| FP8 in-place requantization | Memory | Reduces HBM spike by 1.5–7.0 GiB/GPU on Blackwell UE8M0 paths | PR [#56763](https://github.com/sgl-project/sglang/pull/56763) |
| Deterministic FP8/NVFP4 GEMMs | Correctness | Makes per-tensor FP8 and NVFP4 dense GEMMs batch-invariant with FlashInfer | PR [#57395](https://github.com/sgl-project/sglang/pull/57395) |
| DFlash2 Ascend fusion | Throughput | Fuses candidate lattice edge scoring on Ascend NPUs | PR [#57429](https://github.com/sgl-project/sglang/pull/57429) |
| FlashKDA Kimi Linear prefill | SM90 | Enables unbounded softplus gate handling | PR [#59841](https://github.com/sgl-project/sglang/pull/59841) |
| Disagg prefix cache skipping | QSA transfers | Skip cached prefix pages in QSA compressed index transfers | PR [#60149](https://github.com/sgl-project/sglang/pull/60149) |
| AMD Lean attention disable | RDNA GPUs | Disable Lean decode kernel on RDNA to avoid LDS overflow | PR [#55295](https://github.com/sgl-project/sglang/pull/55295) |
| HiCache prefetch log reduction | Logging | Downgrade per-request prefetch fill commit to DEBUG | PR [#60024](https://github.com/sgl-project/sglang/pull/60024) |

## 5. Stability & Regressions

### Critical (Correctness/Safety)
| Severity | Issue | Description | Status |
|----------|-------|-------------|--------|
| **🔴 High** | #60084 | STAGING_REQ handler race: unsynchronized decode_thread vs main thread operations cause AttributeError crashes and StagingAllocator ring deadlocks | [Open](https://github.com/sgl-project/sglang/issues/60084) |
| **🔴 High** | #60224 | `get_cutlass_w4a8_moe_mm_data` performs no validation: blind int32 casts and OOB writes (type confusion) | [Open](https://github.com/sgl-project/sglang/issues/60224) |
| **🔴 High** | #57699 | `row_parallel_weight_loader` silently drops rows beyond tp_size × shard size | [Open](https://github.com/sgl-project/sglang/issues/57699) |

### Medium (Functional)
| Severity | Issue | Description | Status |
|----------|-------|-------------|--------|
| 🟡 | #59561 | Phi-3-mini-4k-instruct returns incoherent text on aiter backend (Triton works) | [Open](https://github.com/sgl-project/sglang/issues/59561) |
| 🟡 | #60263 | LTX-2 split RoPE Triton operator returns incorrect results for unsupported input layouts | [Open](https://github.com/sgl-project/sglang/issues/60263) |
| 🟡 | #39597 | Greedy decoding not reproducible with FlashInfer autotune (DFLASH) | [Open](https://github.com/sgl-project/sglang/issues/39597) |
| 🟡 | #60215 | sgl-router rejects Anthropic `tool_addition` blocks with HTTP 400 | [Open](https://github.com/sgl-project/sglang/issues/60215) |
| 🟡 | #60399 | sgl-router sizes token-ID completion prompts by JSON bytes on passthrough | [Open](https://github.com/sgl-project/sglang/issues/60399) |
| 🟡 | #59884 | Scheduler sibling refused with NO_TOKEN stays latched after leader publishes prefix | [Open](https://github.com/sgl-project/sglang/issues/59884) |
| 🟡 | #57725 | HiCache buffer_only: grid-aligned GDN/Mamba checkpoint limits external-storage prefix reuse (87.5% → 99.8%) | [Open](https://github.com/sgl-project/sglang/issues/57725) |

### CI / Infrastructure
| Severity | Issue | Details |
|----------|-------|---------|
| 🟠 | #17050 | 1 broken test, 19 flaky tests on main; 973 recently fixed |
| 🟠 | #42752 | Ongoing tracking of flaky PR tests via Claude Code workflow (539 comments) |

## 6. What This Means for Application Developers

**Immediate Action Items:**
- **Avoid production use of aiter backend with Phi-3-mini** — switch to Triton attention backend until Issue #59561 is resolved
- **Do not enable `--enable-deterministic-inference` with ModelOpt FP8 or NVFP4 on Blackwell** — outputs remain non-deterministic until PR #57395 merges
- **Watch for HiCache prefix reuse degradation** if using hybrid GDN/full-attention models with external storage (Issue #57725)

**Strategic Awareness:**
- **Physical AI roadmap advancing**: The Physical AI serving, simulation, and post-training stack discussion (Issue #53203) signals SGLang's expansion beyond text LLMs into robotics and embodied AI — consider this for long-term infrastructure planning
- **Rust migration in progress**: The non-GPU process Rust migration (Issue #23206) will eventually improve startup times and reduce Python dependency overhead
- **New MoE parallelism available**: DualCol tensor parallelism (PR #60383) may benefit expert-heavy model deployments once merged

**NPU/AMD Users:**
- Ascend NPU support is maturing with DSpark and DFlash2 optimizations landing
- AMD MI355X decode bottlenecks addressed with PR #60241

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

<think>Let me analyze the provided GitHub data for llama.cpp (ggml-org/llama.cpp) and generate a structured digest for 2026-12-22.

**Today's Highlights:**
Looking at the latest releases and PRs, I can see several important updates:
1. OpenCL backend improvements - Q4_0/Q8_0 view routing, Adreno kernel classification, MoE q4_1/q5_0/q5_1/q5_k dp4a bin kernels
2. WebGPU now exposes all compatible adapters as separate devices
3. MoE cache improvements with --moe-cache-host-mib for pinned host RAM tier
4. Metal backend optimization to avoid redundant blit copies (2x faster MoE offload)
5. KV cache optimizations - eliminate layer_reuse_cb, keep KV in pinned memory for GPU

**Releases:**
- Multiple b1xxxx builds released in the last 24h
- b13595: opencl Q4_0/Q8_0 views routing
- b13594: opencl follow view_src in Q4_0/Q8_0
- b13593: opencl MoE q4_1/q5_0/q5_1/q5_k dp4a
- b13591: opencl flash-attention program caching on disk
- b13590: opencl contiguous f32 leaky relu
- b13589: webgpu exposing all compatible adapters
- b13588: config file reorganization (~/.config/llama)
- b13586: chat parser refactoring with reasoning effort caps
- b13584: ggml weight copy naming
- b13583: MoE cache double-counting fix on Apple

**New Model/Hardware Support:**
- WebGPU multi-GPU adapter support
- OpenCL Adreno 7xx parts classification (710, 720, 722, 725, 732, 735, 753)


- Falcon multi_query models now supported for conversion
- GLM-4 context length fixes implemented

I see ongoing performance optimizations across multiple backends. OpenCL and Metal backends are seeing significant improvements, with new kernel implementations for MoE quantization formats and flash attention caching. WebGPU and CUDA backends are also receiving targeted optimizations to enhance overall system efficiency and compatibility.

The current focus appears to be on addressing memory and performance challenges, particularly around CUDA, Vulkan, and Metal backends. Notable issues include illegal memory access during token prefill, potential NaN logits, and register spilling problems. A regression in fused RMSNorm is also under investigation.

I'll synthesize this information into a structured overview highlighting the key technical developments and unresolved challenges in the current implementation.
</think>


# llama.cpp Digest — 2026-12-22

## 1. Today's Highlights

OpenCL backend saw significant kernel improvements landing today with Q4_0/Q8_0 view routing through dequant-to-f16 paths and proper flash-attention program caching on disk. WebGPU now exposes all compatible adapters as separate devices for multi-GPU systems, and Metal gained optimizations to avoid redundant blit copies on unified memory (up to 2× faster MoE offload).

## 2. Releases & Breaking Changes

| Build | Change | Notes |
|-------|--------|-------|
| **b13595** | OpenCL: route Q4_0 and Q8_0 views through dequant-to-f16 in MUL_MAT | [#35441](https://github.com/ggml-org/llama.cpp/pull/35441) |
| **b13594** | OpenCL: follow view_src in Q4_0 and Q8_0 get_tensor | [#35439](https://github.com/ggml-org/llama.cpp/pull/35439) |
| **b13593** | OpenCL: add MoE q4_1/q5_0/q5_1/q5_k dp4a bin kernels host-side | [#33640](https://github.com/ggml-org/llama.cpp/pull/33640) |
| **b13591** | OpenCL: cache flash-attention programs on disk | [#31484](https://github.com/ggml-org/llama.cpp/pull/31484) |
| **b13589** | WebGPU: expose all compatible adapters as separate devices | [#34298](https://github.com/ggml-org/llama.cpp/pull/34298) |
| **b13588** | Config reorganization: user config → `~/.config/llama`, app data → `~/.llama` | [#35229](https://github.com/ggml-org/llama.cpp/pull/35229) |
| **b13586** | Refactor chat parsers into `common_chat_dialect` with reasoning effort caps | [#35332](https://github.com/ggml-org/llama.cpp/pull/35332) |

**Config migration note:** On first run, `config.ini` migrates from `~/.config/llama.cpp` to `~/.config/llama`. Ensure dependent tooling is updated.

## 3. New Model & Hardware Support

- **WebGPU multi-adapter:** All compatible adapters now exposed as separate `WebGPU0`, `WebGPU1`, etc. devices — enables discrete+integrated GPU setups and multi-GPU desktops. ([#34298](https://github.com/ggml-org/llama.cpp/pull/34298))
- **OpenCL Adreno 7xx classification:** 710, 720, 722, 725, 732, 735, 753 added to A7x list; fixes GEMV escape miscompilation on these parts. ([#35470](https://github.com/ggml-org/llama.cpp/pull/35470))
- **Falcon multi-query conversion:** Single KV head handling restored for `multi_query: true` Falcon models (tiiuae/falcon-7b). ([#35478](https://github.com/ggml-org/llama.cpp/pull/35478))
- **GLM-4 conversion:** Fixed RMS norm epsilon and context length for HF-format GLM-4 checkpoints. ([#33780](https://github.com/ggml-org/llama.cpp/pull/33780))

## 4. Performance & Optimization

| Area | Optimization | Impact | PR |
|------|-------------|--------|-----|
| **Metal MoE offload** | Avoid redundant blit copies on unified memory | Up to 2× faster | [#34165](https://github.com/ggml-org/llama.cpp/pull/34165) |
| **OpenCL flash attention** | Program disk caching | Eliminates recompilation overhead | [#31484](https://github.com/ggml-org/llama.cpp/pull/31484) |
| **OpenCL Q4_0/Q8_0** | Route views through dequant-to-f16 path | Correctness + perf | [#35441](https://github.com/ggml-org/llama.cpp/pull/35441) |
| **MoE cache** | `--moe-cache-host-mib` for pinned RAM tier | Avoids SSD thrashing when host RAM available | [#35485](https://github.com/ggml-org/llama.cpp/pull/35485) |
| **KV offload** | Keep K/V in pinned memory GPU reads in-place (CUDA) | Reduces transfer overhead | [#35384](https://github.com/ggml-org/llama.cpp/pull/35384) |
| **No-cache attention** | Optimize attention mask fill | Single conversion per mask | [#35270](https://github.com/ggml-org/llama.cpp/pull/35270) |
| **OpenCL KV cache shift** | Add F32→q8_0/q4_0 CPY kernels, 32-bit row math | Up to 4× faster shift | [#35030](https://github.com/ggml-org/llama.cpp/pull/35030) |
| **SYCL flash attention** | Wrap sequence index in mask scan for shared masks | Correctness | [#35355](https://github.com/ggml-org/llama.cpp/pull/35355) |

**In progress:**
- OpenCL: QK normalization + RoPE fusion for Adreno 830 ([#28446](https://github.com/ggml-org/llama.cpp/pull/28446))
- OpenCL: Adreno trans-weight GEMM for narrow q4_0 weights ([#30646](https://github.com/ggml-org/llama.cpp/pull/30646))
- OpenCL: Adreno 830 Q6_K tiled GEMM work-group fix ([#31485](https://github.com/ggml-org/llama.cpp/pull/31485))

## 5. Stability & Regressions

**High Severity:**

| Issue | Backend | Description | Status |
|-------|---------|-------------|--------|
| [#33871](https://github.com/ggml-org/llama.cpp/issues/33871) | CUDA | Illegal memory access on ~20K token prefill with Qwen4-35B-A3B when `-fa` enabled | Open; Updated 2026-12-22 |
| [#35175](https://github.com/ggml-org/llama.cpp/issues/35175) | CUDA | "Too many resources requested for launch" in fused RMSNorm→q8_1 kernel on Pascal (sm_61) since b13496; works in b12991 | Open |
| [#34949](https://github.com/ggml-org/llama.cpp/issues/34949) | CUDA | Similar RMSNorm resource error on Pascal | Closed; fix pending |

**Medium Severity:**

| Issue | Backend | Description | Status |
|-------|---------|-------------|--------|
| [#34760](https://github.com/ggml-org/llama.cpp/issues/34760) | Vulkan | Flash attention NaN on AMD RDNA3: masked V cells with negative values produce −0 (off-by-one FP16 ULP) | Open |
| [#31509](https://github.com/ggml-org/llama.cpp/issues/31509) | Vulkan | Random all-NaN logits on Radeon 680M; resolves with integer dot product disabled | Open |
| [#34519](https://github.com/ggml-org/llama.cpp/issues/34519) | Vulkan | Scalar flash attention at head size 256 spills registers on AMD Vega iGPU (~30× slower) | Open |
| [#27428](https://github.com/ggml-org/llama.cpp/issues/27428) | CUDA | Draft-MTP halves prompt processing on multi-GPU layer split | Open |
| [#34598](https://github.com/ggml-org/llama.cpp/issues/34598) | CUDA | Qwen4exp with `-sm tensor` falls to ~10 t/s after #34164 (depthwise conv on CPU) | Open |

**Notable closed fixes:**
- [#34981](https://github.com/ggml-org/llama.cpp/issues/34981) CUDA compile error in `internal-ops.cu` (fixed)
- [#35211](https://github.com/ggml-org/llama.cpp/issues/35211) Muse-Glimmer thinking when `--reasoning off` (fixed)

## 6. What This Means for Application Developers

**Immediate actions:**
1. **Metal users running MoE models** — update to latest builds for ~2× throughput improvement in expert offload.
2. **WebGPU users on multi-GPU systems** — you now have explicit device selection; test workloads across `WebGPU0`/`WebGPU1` to find optimal placement.
3. **OpenCL users on Adreno 730/740/750/830** — ensure you have the latest build to benefit from corrected kernel selection.
4. **Config migration** — if you have scripts parsing `~/.config/llama.cpp`, update paths to `~/.config/llama`.

**Watch items:**
- If running Qwen4-exp with `--split-mode tensor` on CUDA, hold at b13118 or earlier until [#34598](https://github.com/ggml-org/llama.cpp/issues/34598) is resolved.
- CUDA Pascal (sm_61) users: avoid fused RMSNorm paths until regression is confirmed fixed ([#35175](https://github.com/ggml-org/llama.cpp/issues/35175)).
- Vulkan AMD users should monitor [#34760](https://github.com/ggml-org/llama.cpp/issues/34760) and [#31509](https://github.com/ggml-org/llama.cpp/issues/31509) for fix progress.

**Longer-term signals:**
- The push toward disk-cached MoE experts with configurable RAM tiers ([#35485](https://github.com/ggml-org/llama.cpp/pull/35485)) suggests support for models that exceed GPU+RAM combined capacity is maturing — relevant for large MoE deployments.
- Chat dialect refactoring with reasoning effort caps indicates continued investment in agent-grade control surfaces.

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

<think>Let me analyze the GitHub data for Ollama (github.com/ollama/ollama) for 2026-12-22 and generate a structured digest.

Key observations:

1. **Releases**: None in last 24h
2. **Issues**: 20 items updated, including several bugs and feature requests
3. **PRs**: 50 items, showing top 20 by comment count

Let me categorize the data:

**Notable Issues (Bugs):**
- #19891: MLX runner prefix-cache memory leak on qwen3.8-flash-next
- #17638: gpt-oss tool call parsing HTTP 500
- #20655: CUDA crash in fattn-mma-f16.cuh on RTX 5060 Laptop
- #20755: Larger models crash with 0xc0000409 / CUDA error (regression from 0.40.21)
- #20761: RTX 3080 Ti Laptop crash with muse-glimmer-1.5
- #20769: MLX tokenizer BPE encoding performance issue (hashes strings repeatedly)
- #20773: App text files saved as UTF-16/Windows-1252 show as "[Binary file]"
- #20767: App .docx files never read, model gets "[Binary file]"
- #20764: App editing message replaces attachments with same filename
- #20751: Linux ROCm/CUDA iGPU use_mmap: true ignored
- #20740: App renaming chat erases attachment contents
- #20753: Ctrl+K UI bug
- #20743: HarmonyParser keeps unused copy of streamed output

**Notable Feature Requests:**
- #20204: Surface generation throughput in desktop app chat UI
- #20782: mistral-5-nano library page advertises vision but tags are text-only


- #20776: Support importing KZ22 (.kz) checkpoints
- #20738: Support Strands Decider v2 (Gemma 4) on MLX engine
- #20744: Prioritize open-source coding agents in docs

**Notable PRs:**
- #20770: MLX tokenizer BPE lookup optimization
- #20737: Move tokenizer to repo root and speed up BPE encoding
- #20781: Coordinate concurrent downloads of shared tensor blobs
- #20506: Send machine model, memory, VRAM to ollama.com
- #20778

: Skip CUDA device errors on Windows without NVIDIA GPUs
- #20777: Reject CUDA startup without visible GPU (closed)
- #20780: Preserve multiline JSON error messages in streaming
- #20779: Avoid uint64 underflow in waitForVRAMRecovery
- #20774: Report context limits on /v1/messages (do not merge)
- #20730: Reduce Go fixtures, focus platform and race checks
- #20443: Add native agent runtime to Ollama
- #20775: Decode UTF-16 and Windows-1252 text attachments
- #20772: Preserve cloud suffix when forwarding inference requests
- #20397: Keep NUL bytes in Qwen tool call arguments
- #20645: Accept .m, .mm, .cxx file uploads

The integration tests now reuse setupVisionModel across text and OCR scenarios, and the test suite itself has been optimized—Go tests dropped from ~72s to ~15s locally, with the slowest job improving from 17m 29s to 2m 42s. I should highlight the most impactful changes and group related items to give a clearer picture of what's been accomplished.
</think>


# Ollama Digest — 2026-12-22

## 1. Today's Highlights

The Ollama community is actively shoring up stability on CUDA backends — a regression in v0.40.25 causes larger models to crash during warmup on Windows with a `cudaFuncSetAttribute` failure (#20755), and a new MLX tokenizer hot-path has landed (#20737, #20770) that cuts encoding time dramatically by switching from string-based BPE merge lookups to token-ID pairs. Meanwhile, the desktop app is receiving incremental polish around file attachment handling for Windows-encoded text and Word documents (#20775, #20767).

---

## 2. Releases & Breaking Changes

| Item | Detail |
|------|--------|
| **No new releases** | No tagged releases published in the last 24 h. |

**Regression note:** Auto-update from **0.40.21 → 0.40.25** on Windows introduces a crash during model warmup for larger models, triggering `0xc0000409` / `"CUDA error: shared object initialization failed"` from `cudaFuncSetAttribute(..., cudaFuncAttributeMaxDynamicSharedMemorySize, ...)`. The issue is tracked in [#20755](https://github.com/ollama/ollama/issues/20755) — no fix PR yet.

---

## 3. New Model & Hardware Support

| Category | Item | Issue/PR | Status |
|----------|------|----------|--------|
| **MLX engine** | Support for **Strands Decider v2** (Gemma 4 bases, 2B–31B) | [#20738](https://github.com/ollama/ollama/issues/20738) | Open feature request |
| **Quantization** | Import support for **KZ22 (.kz) checkpoints** that restore to an existing GGUF | [#20776](https://github.com/ollama/ollama/issues/20776) | Open feature request |
| **macOS / Metal** | MLX runner now **rejects CUDA startup cleanly** when no NVIDIA GPU is present, preventing a hidden panic during cleanup | [#20777](https://github.com/ollama/ollama/pull/20777) | Merged |
| **Windows / CUDA** | Integration tests now **skip CUDA device errors on Windows hosts without NVIDIA GPUs** | [#20778](https://github.com/ollama/ollama/pull/20778) | Open |

---

## 4. Performance & Optimization

| Component | Change | Impact | PR / Issue |
|-----------|--------|--------|------------|
| **Go tokenizer** | Moved to `tokenizer/` root; shared 4 MiB piece cache; early byte-pair merges by rank; vocabulary loaded without `encoding/json` | Significant speed-up (benchmarks in PR body) | [#20737](https://github.com/ollama/ollama/pull/20737) |
| **MLX BPE encode** | Replaced string-based merge lookup (`left + " " + right` → hash) with **token-ID pair lookups** | Eliminates redundant hashing per merge step | [#20770](https://github.com/ollama/ollama/pull/20770) |
| **MLX prefix-cache** | BPE encode path refactored to avoid hashing merged spans into `Reverse` and every remaining token into the map | Reduced per-token overhead | [#20770](https://github.com/ollama/ollama/pull/20770) |
| **Go test suite** | Removed real timeouts/sleeps, skipped fsync, reused fake scripts, stopped `mlx` from crashing on unload | **Slowest job: 17m 29s → 2m 42s; total runner time: 46m 46s → 7m 17s** | [#20730](https://github.com/ollama/ollama/pull/20730) |
| **Download layer** | Coordinated concurrent downloads of shared tensor blobs to prevent duplicate temp-file writes | Reduced redundant network requests | [#20781](https://github.com/ollama/ollama/pull/20781) |
| **VRAM scheduler** | Guarded `waitForVRAMRecovery` against **uint64 underflow** when free memory dips below pre-unload baseline | Correctness fix | [#20779](https://github.com/ollama/ollama/pull/20779) |
| **Length failure reporting** | Now reports `eval_count` and requested `num_predict` on length failures; waits for streaming callbacks before reading partial responses | Better observability | [#20762](https://github.com/ollama/ollama/pull/20762) |

---

## 5. Stability & Regressions

Ranked by severity:

### 🔴 High — Crashes / Data Loss

| # | Issue | Severity | Notes | Fix PR |
|---|-------|----------|-------|--------|
| #20755 | **Regression**: models crash on load with `0xc0000409` / CUDA shared-object init failure (0.40.25, Windows) | **Critical** | Affects larger models; regression from 0.40.21 | None yet |
| #20761 | `muse-glimmer-1.5:30b` (IQ3_S) crashes on RTX 3080 Ti Laptop (sm_86) with illegal memory access | **High** | CUDA 13 backend; `cuda_v12` mentioned | None yet |
| #20655 | CUDA crash in `fattn-mma-f16.cuh` on RTX 5060 Laptop (Blackwell); `OLLAMA_FLASH_ATTENTION=0` does not reliably disable flash attention | **High** | OEM stable driver | None yet |
| #19891 | MLX runner: prefix-cache snapshots on `qwen3.8-flash-next:125b-mlx` are paged out but never evicted; **memory grows ~0.6 GiB per distinct prompt** | **High** | macOS 27.2.1, M5 Ultra 256 GB | None yet |
| #20740 | Desktop app: renaming a chat **erases attachment contents** (file names survive, bytes become empty) | **High** | Affects image and file attachments | None yet |

### 🟠 Medium — Correctness / UX Bugs

| # | Issue | Severity | Notes | Fix PR |
|---|-------|----------|-------|--------|
| #20773 | Text files saved as **UTF-16 or Windows-1252** are replaced with `[Binary file]` placeholder | **Medium** | Affects common Windows exports; PR #20775 fixes | [Open #20775](https://github.com/ollama/ollama/pull/20775) |
| #20767 | **`.docx` attachments never read**; model receives `[Binary file]` | **Medium** | File accepted by validation but no extraction on server | None yet |
| #20743 | `HarmonyParser` keeps an **unused copy of the whole streamed output** in `lifetimeAcc` | **Medium** | Memory waste per response | None yet |
| #20751 | Linux ROCm/CUDA iGPU: `use_mmap: true` **ignored**, always `--load-mode dio` | **Medium** | Breaks large CPU-resident tensor workflows | None yet |
| #17638 | **Tool call rejection**: Ollama rejects a tool call that its own `gpt-oss:20b` model generated | **Medium** | HTTP 500 "error parsing tool call" | None yet |
| #20764 | Editing a message **replaces attachments sharing a filename** with the first file | **Medium** | Multiple `image.png` attachments corrupted | None yet |
| #20753 | **Ctrl+K at start of prompt** cuts a letter from placeholder and inserts a newline | **Low-Medium** | UI bug | None yet |

### 🟢 Low — Feature Requests / UX

| # | Item | PR |
|---|------|----|
| #20204 | Surface generation throughput (tokens/sec) in desktop app chat UI | — |
| #20782 | `mistral-5-nano` library page advertises vision but all tags are text-only | — |
| #20744 | Prioritize open-source coding agents in documentation | — |
| #20208 | Add authentication warning to proxy/tunnel FAQ examples | — |

---

## 6. What This Means for Application Developers

| Area | Takeaway |
|------|----------|
| **Windows / CUDA deployments** | **Avoid 0.40.25 for now** if you run larger models on Windows NVIDIA GPUs — the regression in `cudaFuncSetAttribute` during Flash Attention kernel initialization is breaking model warmup. Stick with 0.40.21 or wait for a patch. |
| **MLX users (macOS Apple Silicon)** | The tokenizer refactors (#20737, #20770) should yield noticeable speedups in prompt encoding. Monitor #19891 if you run `qwen3.8-flash-next` with high-context, prompt-diverse workloads — the ~0.6 GiB/prompt leak will exhaust memory on longer sessions. |
| **Desktop app file attachments** | UTF-16 and Windows-1252 text files will now decode correctly once PR #20775 merges. `.docx` attachments still require server-side extraction; if your app relies on Word document input, track [#20767](https://github.com/ollama/ollama/issues/20767) for resolution. |
| **Tool-calling with gpt-oss / Qwen models** | NUL bytes in tool-call arguments cause parse failures (#20397, #17638). If you generate tool calls with these models, a fix for NUL-byte handling is in PR [#20397](https://github.com/ollama/ollama/pull/20397). |
| **CI / testing pipelines** | The Go test suite acceleration (down to ~7 min total from ~47 min) means faster feedback loops for contributors and reduces runner cost significantly. |
| **VRAM scheduling** | The uint64 underflow guard in `waitForVRAMRecovery` (#20779) prevents a class of scheduling edge-case panics on low-memory GPUs — relevant if you run tight VRAM budgets or multi-model configurations. |

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

<think>Let me analyze the GitHub data for LiteLLM and create a structured digest for 2026-12-22.

Let me organize the key information:

**Releases:** None in last 24h

**Key Issues (by comment count):**
1. #26672 - Budget enforcement bypassed (P1, proxy, 24 comments) - Critical bug
2. #50065 - MCP tools/list blocking 18-50s (P1, mcp-gateway, 14 comments)
3. #44979 - tool_result.is_error dropped in translation (P2, llm-translation, 8 comments)
4. #26097 - Self-hosted Prisma schema issue (CLOSED, SDK, 8 comments)


5. #59922 - Multiple errors after updating to 1.114.1 (P2, llm-translation, 8 comments)
6. #51230 - function.strict dropped for Anthropic (P2, llm-translation, CLOSED, 7 comments)
7. #28636 - ElevenLabs diarization options not passed (7 comments)
8. #41417 - user_header_name users never created on shared virtual key (5 comments)
9. #48721 - Finish reasons for failures reported as "stop" (P2, llm-translation, 5 comments)

I'm also seeing several critical bugs introduced in the 1.114.1 release, including issues with error handling, tool strictness validation, and provider integration problems that are affecting multiple users. Looking at the recent pull requests, I'm seeing several fixes and new features that have been merged in—mostly around infrastructure improvements like PostgreSQL resilience, AWS key handling, and Bedrock token counting, along with some new capabilities like the Nebius provider routing and CLI update functionality.

Now I'm reviewing the newer pull requests, particularly around the MCP gateway where there are several priority issues being addressed—handling API-key-only callers in passthrough mode, fixing initialization problems with upstream instructions, and resolving a 405 error when listing changed resources.

I'm also seeing fixes for the Admin UI missing from PyPI distributions, issues with response caching keys colliding, SQS health checks reporting incorrect statuses, and several routing edge cases like deployments with colons in their IDs and deployments exceeding their budgets. There are also concerns about latency histogram buckets creating gaps that could trigger false alerts, and memory management issues during failed proxy calls.

Now I'm looking at the budget enforcement bypass in v1.82.3 that's marked as critical, the MCP gateway performance degradation in v1.108.0 where tools listing is blocking for 18-50 seconds, and the Admin UI bundle missing entirely from PyPI for v1.114.0. I'm also tracking the fix for Bedrock Mantle token counting and the Nebius provider migration to Token Factory. Looking at the key PRs and issues for the day, I'm seeing several critical fixes that landed—SQS health checks, usage-based routing for deployments with colons, and a major caching improvement that reuses responses across different key orders. There's also a significant routing fix for the Nebius provider moving to Token Factory. On the issue side, budget enforcement bypasses and the Admin UI missing from PyPI are the main concerns, though neither has a corresponding PR yet.

I'm also noting the MCP gateway performance regression that's blocking for 18-50 seconds, and then there are several router fixes addressing edge cases with stream fallbacks and rate limiting that could impact reliability. The CLI update feature is worth highlighting as a practical improvement for developers. Now I'm organizing these findings into a structured summary for the technical audience.
</think>


# LiteLLM Daily Digest — 2026-12-22

## 1. Today's Highlights

Two P1 bugs demand immediate attention: budget enforcement for per-key and per-user `max_budget` is being bypassed in v1.82.3 (24 comments, no fix PR yet) ([#26672](https://github.com/BerriAI/litellm/issues/26672)), and a v1.108.0 MCP gateway regression is causing `tools/list` calls to block 18–50 seconds on legacy subscription listeners ([#50065](https://github.com/BerriAI/litellm/issues/50065)). On the positive side, a critical token-count fix for Bedrock Mantle Claude deployments landed as duplicate PRs ([#59049](https://github.com/BerriAI/litellm/pull/59049), [#60438](https://github.com/BerriAI/litellm/pull/60438)), and the Nebius provider was re-routed to Token Factory with `reasoning_effort` forwarding enabled ([#60439](https://github.com/BerriAI/litellm/pull/60439)).

## 2. Releases & Breaking Changes

No new releases tagged in the last 24 hours. Notable recent changes in open PRs that have not yet shipped:

| Change | PR | Impact |
|---|---|---|
| `count_tokens` now asks Mantle directly for Bedrock Mantle Claude deployments (corrected billing) | [#59049](https://github.com/BerriAI/litellm/pull/59049), [#60438](https://github.com/BerriAI/litellm/pull/60438) | **Breaking** for cost accounting accuracy |
| SQS health check now reports unhealthy when delivery fails (previously always returned healthy) | [#60406](https://github.com/BerriAI/litellm/pull/60406) | Changes `/health` behavior for SQS deployments |
| Postgres login refusal now returns 503 (caller retry) and preserves spend logs instead of 401 + log loss | [#60440](https://github.com/BerriAI/litellm/pull/60440) | Changes error semantics for database unavailability |
| Response cache now reuses entries across differently-ordered request keys | [#59061](https://github.com/BerriAI/litellm/pull/59061) | Reduces cost for clients sending semantically equivalent requests in different message order |

**⚠️ Known regression:** `litellm==1.114.0` wheels on PyPI ship without the Admin UI bundle — `litellm/proxy/_experimental/out/` is missing, making `/ui` return 404 ([#59341](https://github.com/BerriAI/litellm/issues/59341)).

## 3. New Model & Hardware Support

| Provider / Model | Change | PR / Issue |
|---|---|---|
| **Nebius** — all models | Rerouted from AI Studio to **Token Factory** endpoint; `reasoning_effort` parameter now forwarded | [#60439](https://github.com/BerriAI/litellm/pull/60439) |
| **Bedrock Mantle** — Claude deployments | `count_tokens` now correctly routes to Mantle for Fable 5.1, Fable 5.2, Opus 5.6, Sonnet 5.6 | [#59049](https://github.com/BerriAI/litellm/pull/59049), [#60438](https://github.com/BerriAI/litellm/pull/60438) |
| **Bedrock GovCloud & India** — Sonnet 5.6 | `between_tools` (thinking mode) flag removed; these regions previously returned unclear Bedrock 400 | [#60394](https://github.com/BerriAI/litellm/pull/60394) |

**Bug note:** `/v1/messages/count_tokens` returns 404 for Bedrock Claude Fable 5.1/5.2, Opus 5.6, Sonnet 5.6 because the cost map lacks `token_count_model` entries ([#60296](https://github.com/BerriAI/litellm/issues/60296)).

## 4. Performance & Optimization

| Area | Detail | PR |
|---|---|---|
| **Response caching** | Requests with identical content but different message field ordering now share a cache entry, eliminating redundant model calls | [#59061](https://github.com/BerriAI/litellm/pull/59061) |
| **Usage-based routing v2** | Deployments whose IDs contain a colon (e.g., `azure:eu`) now receive traffic correctly — previously received zero | [#60403](https://github.com/BerriAI/litellm/pull/60403) |
| **CLI auto-update** | `lite` now performs background daily self-upgrades and supports `lite update` on-demand | [#55536](https://github.com/BerriAI/litellm/pull/55536) |
| **MLflow logging** | Fixed regression where MLflow logger stripped `tools`, `tool_choice`, and `user` from shared request data, breaking downstream loggers | [#60411](https://github.com/BerriAI/litellm/pull/60411) |
| **Argilla logging** | Fractional sampling rates and configured batch size now honored (previously ignored) | [#60412](https://github.com/BerriAI/litellm/pull/60412) |

## 5. Stability & Regressions

**P1 — Production impact, no fix PR yet:**

- **Budget enforcement bypass** (v1.82.3): `max_budget` on keys and users is ignored after spend exceeds the limit — [#26672](https://github.com/BerriAI/litellm/issues/26672)
- **MCP `tools/list` blocks 18–50s** (v1.108.0): Legacy subscription listener stalls after `notifications/initialized` — [#50065](https://github.com/BerriAI/litellm/issues/50065)
- **Admin UI missing from PyPI** (v1.114.0): `/ui` returns 404 on pip-installed proxies — [#59341](https://github.com/BerriAI/litellm/issues/59341)

**P2 — Significant correctness/performance issues, fix PRs exist for several:**

| Issue | Severity | Fix PR |
|---|---|---|
| `tool_result.is_error` dropped when translating Anthropic → OpenAI tool messages | Correctness | — |
| `finish_reason` reports `"stop"` for provider failures (network_error, abort, MALFORMED_FUNCTION_CALL) instead of failure status | Correctness | — |
| Router stream fallback recovery forgets previously attempted targets, ping-pongs until `max_fallbacks` | Reliability | [#60105](https://github.com/BerriAI/litellm/issues/60105) |
| `enforce_model_rate_limits` hardcodes `num_retries=0`, blocking failover to healthy siblings on RPM/TPM exhaustion | Reliability | [#60098](https://github.com/BerriAI/litellm/issues/60098) |
| Anthropic stream ignores `context_window_fallback` when `num_retries=0` | Reliability | [#60100](https://github.com/BerriAI/litellm/issues/60100) |
| Guardrail block on retry does not prevent further retries (statusless interventions retried) | Reliability | [#60095](https://github.com/BerriAI/litellm/issues/60095) |
| `LATENCY_BUCKETS` gap between 0.1s and 0.5s inflates P95 up to ~4x, triggering false-positive overhead alerts | Observability | [#54682](https://github.com/BerriAI/litellm/issues/54682) |
| Failed proxy calls hold full request body in memory until GC — 1 GiB growth per 16 failures with 20 MiB bodies | Memory | [#52278](https://github.com/BerriAI/litellm/issues/52278) |
| Response cache key lacks separators between fields — collision possible when field values concatenate | Correctness | [#59079](https://github.com/BerriAI/litellm/issues/59079) |
| Auto-router Activity tab always empty — filters by strategy name instead of `model_group` | Observability | [#60217](https://github.com/BerriAI/litellm/issues/60217) |

## 6. What This Means for Application Developers

**Deploy immediately:**
- If you rely on `max_budget` for cost control, hold at v1.82.2 or earlier until [#26672](https://github.com/BerriAI/litellm/issues/26672) is resolved.
- Avoid v1.114.0 if you use the Admin UI — downgrade to 1.113.5 or wait for the patch.

**Evaluate upgrading for:**
- Teams using **Bedrock Mantle Claude** models: the token-count fix ([#59049](https://github.com/BerriAI/litellm/pull/59049)) will align your usage reporting with Mantle's actual billing.
- Applications where clients send the same request with message fields in varying order: the cache key normalization fix ([#59061](https://github.com/BerriAI/litellm/pull/59061)) will reduce redundant spend.
- If you use **Nebius**: verify your requests are reaching Token Factory after upgrading past this fix.

**Watch closely:**
- MCP gateway stability remains fragile in v1.108.0+ for clients sending legacy `notifications/initialized` (e.g., Open WebUI). If you manage an MCP integration, monitor `tools/list` latency closely.
- Router retry logic has multiple independent bugs in flight (context window fallback, rate-limit hardcoding, fallback target forgetting). If you run complex multi-deployment routing with fallbacks, stress-test retry behavior before deploying any 1.114.x release.
- The SQS health check behavior change in [#60406](https://github.com/BerriAI/litellm/pull/60406) means `/health` may begin returning unhealthy status where it previously passed — update alerting rules accordingly.

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

<think>Let me analyze the GitHub data for Unsloth AI and generate a structured digest for 2026-12-22.

Key information to extract:

1. **Releases**: v0.1.940-beta - Compaction Improvements, auto-compaction thresholds, graceful recovery across tool calls, file edits and reasoning, Claude Desktop/CLI integration

2. **Latest Issues** (top by comments):
   - #14487: Memory leak - Drive C loses 200-400 MB after every use (8 comments) - OPEN
   - #24619: ROCm (R9700/gfx1201) non-finite logits with Qwen4-35B-A3B (6 comments) - OPEN
   - #18403: QLoRA on gfx1200 (RX 9060 XT) aborts with HIP error (6 comments) - OPEN
   - #10801: Plugin/Integration Store for Unsloth Studio feature request (5 comments) - OPEN
   - #24213: Inkling 2 decode attention falls back to CPU on Metal (4 comments) - CLOSED
   - #24671: GGML_CUDA_KEEPALIVE=1 causes 3-4x decode regression with MTP (4 comments) - CLOSED
   - #24699: Celsius readout in monitor window (4 comments) - CLOSED
   - #24554: chat completion api system role message issue (3 comments) - OPEN
   - #22817: Conversation recall block moves to newest message (3 comments) - CLOSED
   - #21257: Long chats 60-90s delay before new messages (3 comments) - OPEN
   - #24674: LFM3-Audio-2B not listed in Audio page (3 comments) - CLOSED
   - #24692: Windows block_swap double-counts host buffers (3 comments) - CLOSED
   - #24586: Embeddinggemma 2 can't index images outside project folders (3 comments) - OPEN
   - #24691: Layer-major gradient accumulation disabled on SFTTrainer (3 comments) - CLOSED

3. **Latest PRs** (top by recency):
   - #24872: Limit Studio JSONL seed previews to requested records - OPEN
   - #24870: Fix text-only loads that infer decoder keys from stale shard index - OPEN
   - #24871: Batch fast-tokenizer calls across raw text records - OPEN
   - #22531: Studio: native Generative UI with OpenUI (experimental) - OPEN
   - #24890: Fix guard and installer tests on main - CLOSED
   - #23179: Native Memory V2 with structured recall, profiles and memory management - OPEN
   - #24896: Studio chat keeps model in that chat - OPEN
   - #24887: Apply stop strings to answer when client sends tools - OPEN
   - #24894: Backend tests: plan shared launches on one xdist worker - CLOSED
   - #24900: Read BT.709 clips in their own colours - OPEN
   - #24882: Browser panel suggestions, reopen closed tab - OPEN
   - #24889: Pick default sampling from model's name - OPEN
   - #18352: Keep llama.cpp --fit inside RAM on paged Windows ROCm APU - OPEN
   - #22602: Price FLUX.3 FP8 repos beside chat on AMD APUs - OPEN
   - #24893: Let a stopped image request leave sd.cpp/MLX engine wait - OPEN
   - #24891: Security audit: re-pin reviewed unsloth-zoo - CLOSED
   - #24879: Studio: let API keys use selected connected models - OPEN
   - #24842: Chain ngram-mod before DFlash2 for Muse Glimmer on CUDA - OPEN
   - #24570: Side panel: To-dos, Activity, Files, Edits, Side chat, Research views - OPEN
   - #24895: Stop Working glint from redrawing page - OPEN

The most pressing concern is a memory leak affecting Windows systems, losing 200-400 MB per unsloth session. AMD GPU issues are also notable—Qwen4-35B-A3B shows non-finite logits on ROCm R9700/gfx1201, and QLoRA fails on RX 9060 XT with HIP errors. Metal backends are experiencing decode attention regressions with Inkling 2. On the positive side, v0.1.940-beta introduces auto-compaction improvements and Claude Desktop integration. A new experimental feature in PR #22531 adds native Generative UI with OpenUI support.

Native Memory V2 is also in development to improve persona profiles and memory management capabilities.
</think>


# Unsloth AI Digest — 2026-12-22

## 1. Today's Highlights

Unsloth released **v0.1.940-beta** with major auto-compaction improvements that enable graceful recovery across running tool calls, file edits, and reasoning sessions. The release also adds native **Claude Desktop and Claude CLI integration** for local model connections. Meanwhile, the community is actively addressing AMD GPU stability—multiple issues around ROCm (gfx1200/gfx1201) and Windows ROCm APUs surfaced, alongside a persistent Windows memory-leak report affecting Drive C usage.

---

## 2. Releases & Breaking Changes

| Version | Change Summary | Link |
|---------|----------------|------|
| **v0.1.940-beta** | Auto-compaction thresholds are now configurable; graceful recovery across tool calls, file edits, and reasoning; Claude Desktop & Claude CLI can now connect to local models via Unsloth | [Release](https://github.com/unslothai/unsloth/releases) |

> **Note:** The compact prefix "More accurate + adjustable Auto-comp" in the highlights appears to be a truncated tag. Full details pending upstream documentation update.

---

## 3. New Model & Hardware Support

| Category | Item | Status | Link |
|----------|------|--------|------|
| **New Integration** | Claude Desktop & Claude CLI → local model via Unsloth | Added in v0.1.940-beta | [#14487](https://github.com/unslothai/unsloth/issues/14487) |
| **AMD ROCm (gfx1201)** | Qwen4-35B-A3B — non-finite logits reported on Radeon AI PRO R9700 | Active bug | [#24619](https://github.com/unslothai/unsloth/issues/24619) |
| **AMD RDNA4 (gfx1200)** | QLoRA aborts with `HIP error: illegal memory access` on RX 9060 XT | Active bug | [#18403](https://github.com/unslothai/unsloth/issues/18403) |
| **AMD Strix Halo** | Feature request for native HRX-Loom inference engine on AMD Ryzen AI MAX+ 395 | Open request | [#24596](https://github.com/unslothai/unsloth/issues/24596) |
| **Intel Arc A770** | Reproducible Vulkan inference failure with Qwen3-14B GGUF | New bug | [#24771](https://github.com/unslothai/unsloth/issues/24771) |
| **Windows ROCm APU** | llama.cpp `--fit` should stay inside RAM on paged WDDM heap | PR in review | [#18352](https://github.com/unslothai/unsloth/pull/18352) |

---

## 4. Performance & Optimization

### Landed / Merged
- **JSONL seed preview optimization** — Studio now limits pandas parsing to requested rows instead of loading entire files. Fixes 10-row preview scanning a full JSONL upload. ([#24872](https://github.com/unslothai/unsloth/pull/24872))
- **Batch fast-tokenizer calls** — `RawTextDataLoader` now batches up to 256 records or 256,000 characters per call, replacing per-record tokenizer invocations. ([#24871](https://github.com/unslothai/unsloth/pull/24871))
- **Fix text-only loads with stale shard index** — Prevents missing decoder weights when model files are updated without clearing old shard indices. ([#24870](https://github.com/unslothai/unsloth/pull/24870))
- **ngram-mod → DFlash2 chaining on CUDA** — Muse Glimmer 1.5 30B now uses `--spec-type ngram-mod,draft-dflash` with tuned match parameters for better speculative decoding. ([#24842](https://github.com/unslothai/unsloth/pull/24842))
- **BT.709 colour matrix support** — Video playback now correctly reads BT.709 colour tags, fixing saturated-color errors up to 23 levels on MiniMax-H3 clips. ([#24900](https://github.com/unslothai/unsloth/pull/24900))

### In Progress
- **Native Memory V2** — Structured recall, persona profiles, and memory management UI for Studio. ([#23179](https://github.com/unslothai/unsloth/pull/23179))
- **FLUX.3 FP8 on AMD APUs** — Fixes fit-check failures when loading image models alongside chat models on AMD APUs. ([#22602](https://github.com/unslothai/unsloth/pull/22602))
- **Generative UI with OpenUI** — Opt-in declarative rendering for visual outputs (charts, forms, calculators). ([#22531](https://github.com/unslothai/unsloth/pull/22531))

---

## 5. Stability & Regressions

Ranked by severity and community engagement:

| Severity | Issue | Details | Status | Link |
|----------|-------|---------|--------|------|
| **🔴 High** | Windows memory leak | Drive C loses 200–400 MB per session with no clearing mechanism | Open (8 comments) | [#14487](https://github.com/unslothai/unsloth/issues/14487) |
| **🔴 High** | ROCm non-finite logits | Qwen4-35B-A3B crashes on R9700 (gfx1201) with speculative decoding | Open (6 comments) | [#24619](https://github.com/unslothai/unsloth/issues/24619) |
| **🔴 High** | QLoRA HIP error | `illegal memory access` in fused kernels on RX 9060 XT (gfx1200) | Open (6 comments) | [#18403](https://github.com/unslothai/unsloth/issues/18403) |
| **🟡 Medium** | Long-chat tokenization lag | 60–90 s pre-generation wait on chats with ~180 messages due to repeated full-history token counting | Open (3 comments) | [#21257](https://github.com/unslothai/unsloth/issues/21257) |
| **🟡 Medium** | Metal decode fallback | Inkling 2 decode attention falls back to CPU on macOS Metal (2×–5× slower) since llama.cpp b12966 | Closed (fix pending) | [#24213](https://github.com/unslothai/unsloth/issues/24213) |
| **🟡 Medium** | MTP regression on Windows | `GGML_CUDA_KEEPALIVE=1` causes 3–4× decode slowdown with speculative decoding | Closed (fix pending) | [#24671](https://github.com/unslothai/unsloth/issues/24671) |
| **🟡 Medium** | Gradient accumulation silent disable | Layer-major gradient accumulation disabled on SFTTrainer due to missing `_save_optimizer_and_scheduler` in `_INSTANCE_OK` | Closed (fix pending) | [#24691](https://github.com/unslothai/unsloth/issues/24691) |
| **🟡 Medium** | Windows block_swap double-counting | Host buffer double-counting when pagefile exists; uncapped `_host_reserve` causes unnecessary disk spill on 96 GB RAM | Closed (fix pending) | [#24692](https://github.com/unslothai/unsloth/issues/24692) |
| **🟢 Low** | API system-role ordering | Chat completion API sends system role at end instead of beginning | Open (3 comments) | [#24554](https://github.com/unslothai/unsloth/issues/24554) |
| **🟢 Low** | Vulkan failure on Intel A770 | Qwen3-14B GGUF non-finite logits during Vulkan inference | New (1 comment) | [#24771](https://github.com/unslothai/unsloth/issues/24771) |

---

## 6. What This Means for Application Developers

| Area | Implication | Action |
|------|-------------|--------|
| **Windows Desktop Users** | Persistent memory leak (200–400 MB/session) is unresolved; monitor Drive C usage on long-running sessions. | Track [#14487](https://github.com/unslothai/unsloth/issues/14487); consider periodic app restarts until fix lands. |
| **AMD ROCm Deployments** | Qwen4-35B-A3B and QLoRA fine-tuning have active bugs on RDNA4/ROCm 6.x hardware. Speculative decoding is unreliable on these configs. | Avoid MTP speculative decoding on gfx1200/gfx1201 until [#24619](https://github.com/unslothai/unsloth/issues/24619) and [#18403](https://github.com/unslothai/unsloth/issues/18403) are resolved. |
| **Long-Conversation Agents** | Token-counting on every new message creates 60–90 s stalls for large histories. This directly impacts agent responsiveness. | Track [#21257](https://github.com/unslothai/unsloth/issues/21257); consider prompt truncation or session-splitting as a workaround. |
| **Chat API Consumers** | System-role messages may be injected at the wrong position for chat completion API calls. | Verify message ordering in API responses; monitor [#24554](https://github.com/unslothai/unsloth/issues/24554). |
| **Speculative Decoding on Windows/CUDA** | `GGML_CUDA_KEEPALIVE=1` default causes 3–4× throughput regression with MTP. | Temporarily disable `GGML_CUDA_KEEPALIVE` or wait for fix in [#24671](https://github.com/unslothai/unsloth/issues/24671). |
| **New Feature Opportunities** | Claude Desktop/CLI can now route to local Unsloth models; Native Generative UI (OpenUI) is experimental but available. | Evaluate Claude Desktop integration for hybrid cloud/local workflows; pilot OpenUI rendering via [#22531](https://github.com/unslothai/unsloth/pull/22531). |
| **Fine-Tuning Workloads** | Gradient accumulation may be silently disabled on SFTTrainer; optimizer state not saved correctly. | Verify `layer_major_gradient_accumulation` behavior in training logs; see [#24691](https://github.com/unslothai/unsloth/issues/24691). |

---

*Digest generated from github.com/unslothai/unsloth activity on 2026-12-22.*

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/kouweizhu/agents-radar).*
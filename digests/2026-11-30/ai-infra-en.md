# AI Infrastructure Digest 2026-11-30

> Generated: 2026-11-30 03:40 UTC | Projects covered: 6

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## Cross-Project Comparison

<think>The user wants a cross-project comparison report based on the individual digests I generated for vLLM, SGLang, llama.cpp, Ollama, LiteLLM, and Unsloth. Let me compile this into a comprehensive cross-project analysis.

Let me organize the key data points from each digest:

**vLLM:**
- 20 issues tracked, 20 PRs tracked
- No releases in last 24h
- New: ViT Full CUDA Graph, Intel XPU kernel 0.1.18, Model retirement (Llama/Qwen2 native)
- Performance: Batch invariance BMM optimization, Block-FP8 on QuACK MXFP8, MFU metrics for custom quantization, Mamba checkpoints, KV offload, GDS KV offloading


- Stability issues: SM120 Blackwell regression with DeepSeek-V4.1-Flash showing degraded decode throughput, Gemma4 streaming problems, CUDA coredump tracking, HiCache storage attachment hangs, multimodal batch contamination, and MXFP4 quantization bugs
- RL infrastructure: LoRA support for RL post-training, fault tolerance mechanisms, speculative decoding with Qwen3.8 fused draft metadata, and dynamic SD scheduling observability

**SGLang:**
- 20+ issues, 20+ PRs
- No releases
- New: Kimi-K3 language-model-only mode, XPU/Intel LES + SSD tier support, and Gluon MegaMoE integration with EP8 MXFP4/EP16 FP8
- Performance optimizations: KV layout switch to HND for FP8, MoE TopK skipping on Ascend NPU, trtllm MHA split skipping on Blackwell, DFlash KV for SM90, GDN prefill graph capture, MiniMax M3 page table optimizations, breakable prefill replay on AMD, MTP reduce kernel fusion
- Stability concerns: 11 broken tests with 16 flaky, CUDA coredump tracking, HiCache storage attachment hangs, multimodal batch contamination, MXFP4 quantization bugs
- Active roadmaps: dLLM Serving, Agentic Cache Scheduling, Multi-GPU Partial Expert Offload

**llama.cpp:**
- 17 issues, 20+ PRs
- 9 releases

llama.cpp has 9 releases including Anthropic /v1/messages timing responses, KV arg parser sharing, JSON schema in chat, CUDA HIP sparse flash attention, WebGPU flash attention prefill, and Gemma4 fixes. New models supported: GigaChat 4 (708B MoE with DSA and GDN), Spark2.5 DSpark drafts, BERT dense projections, MiniCPM5 XML tool calls, and OpenCL scaled MUL_MAT. Performance work spans AVX-VNNI Q4_K GEMM, AVX-512 VBMI/VNNI IQ2/IQ3 support, SYCL MMQ re-enablement, ESIMD DMMV for Intel, WebGPU GDN replay, and Vulkan matmul tile clamp for Intel Xe2 ANV.

Several stability issues need addressing: Vulkan Gemma4 has 50-70% regression since #28898, QAT performance dropped 60% for Gemma4, MoE decode on RDNA4 is severely underutilized at 25% memory bandwidth, RDNA2 flash attention is bottlenecked, and there are Intel Arc 64B assertion failures plus multi-GPU MoE pinning issues. There's also a pending security fix for ggml_nbytes() integer overflow.

Ollama has 27 issues and 32 PRs with no releases, though seroval received a security bump. Inkling 2 Mini now has CUDA backend support with NVFP4 activation and tensor cores, plus video input capability through llama-server. MLX runner improvements include cache eviction fixes, batch drafting, Inkling target verification, attention prologue, and Gemma4 attention optimization. Speculative decoding is being explored for Gemma4.

Several bugs are blocking progress: Mac restart/update failures on non-admin accounts, Windows RTX 5090 tool calling disconnects, ROCm JSON schema regressions in v0.40.18, MLX prefix cache eviction and history truncation, beam tool calls regression, and Qwen3-Coder/OLMo3 system message drops. CLI speech streaming has paragraph handling issues.

LiteLLM shows 10 issues and 17 PRs with no releases. Prisma 0.15 incompatibility with v1.111.0 blocks proxy startup, Azure AI context window handling needs fixes, and Gemini pass-through regressed. MCP infrastructure improvements include bounded buffered event notifications, OAuth reauthentication propagation, cursor binding, and catalog pagination fixes. Gateway now serves base_model chat/completion deployments, Python pricing routes uncostable calls to the Rust gateway, and image_guard callback trims oversized payloads. Prometheus metrics are now integrated.

Unsloth has 12 issues and 172 PRs with no releases. nvfp4 GGUF tensor loading regressed in v0.1.925-beta and Context Length Compaction has a bug. Ascend graph decoding support added for Qwen3. FSDP2 float16 optimization delivers 12-23% speedup, zero-copy optimizer state offload is available, and TP/EP MoE now has sorted accumulation for repeatability. bitsandbytes MatMul4Bit has gradient fixes for non-reentrant checkpointing.

QAT distillation now supports opt-in candidate_k, Studio H3 video cold start improved 17.9%, and timezone timestamp features plus nested sidebar sections are in UI polish. PowerPoint RAG date parsing has a fix available.
</think>


# AI Infrastructure Ecosystem — Cross-Project Comparison Report
**Date: 2026-11-30 | Audience: Infrastructure Engineers & Technical Decision-Makers**

---

## 1. Ecosystem Overview

Today's activity reflects an ecosystem in three distinct phases of maturity. At the **engine layer**, vLLM and SGLang are converging on RL-ready infrastructure—batch invariance, KV offload tiering, and speculative decoding are table stakes, while RL fault tolerance and LoRA for post-training are the new frontier. At the **runtime layer**, llama.cpp is handling its chronic Vulkan regressions while expanding to architectures (GigaChat 4, Inkling 2) that demand novel attention patterns (GDN, DSA). Ollama continues its mission to make local inference frictionless, with the MLX runner absorbing all the complexity that llama.cpp exposes to users. LiteLLM sits at the **gateway layer**, bridging the growing gap between OpenAI-compatible APIs and the heterogeneous model landscape. Unsloth anchors the **training/fine-tuning** layer, racing to optimize multi-backend training with FSDP2, zero-copy offload, and QAT distillation. Across all six projects, the dominant theme is **multi-modal, multi-backend, and multi-tenant serving at scale**—with Blackwell, RDNA4, Intel Xe2, Ascend NPUs, and Apple Silicon all appearing in active development simultaneously.

---

## 2. Activity Comparison

| Project | Issues (tracked) | PRs (active/open) | Releases (24h) | Open Bugs (high) | Notable CI Status |
|---------|-----------------|-------------------|----------------|------------------|-------------------|
| **vLLM** | ~20 | ~20 | 0 | 3 critical (SM120 perf regression, Gemma4 streaming, Qwen3.5 MTP IMA) | Stable (no report) |
| **SGLang** | ~20 | ~20 | 0 | 3 high (MXFP4 CUTLASS bug, HiCache hang, multimodal batch cross-contamination) | 11 broken, 16 flaky |
| **llama.cpp** | 17 | ~20 | 9 | 2 high (Vulkan Gemma4 50–70% regression, ggml_nbytes overflow pending fix) | Not reported |
| **Ollama** | 27 | 32 | 0 | 2 high (Mac installer, Windows RTX 5090 tool-call disconnect) | Not reported |
| **LiteLLM** | 10 | 17 | 0 | 2 high (Azure AI context window, Prisma startup regression) | Not reported |
| **Unsloth** | 12 | 172 (incl. bulk) | 0 | 1 high (nvfp4 GGUF regression in v0.1.925-beta) | Not reported |

**Takeaway:** SGLang carries the highest CI debt today (11 broken tests), followed by vLLM's stable-but-active bug backlog. Ollama and LiteLLM both have critical path regressions that would block production deployments. llama.cpp has a security fix pending and a Vulkan performance crisis on the same model family.

---

## 3. Model Support Race

| Model / Architecture | vLLM | SGLang | llama.cpp | Ollama | LiteLLM | Unsloth |
|----------------------|------|--------|-----------|--------|---------|---------|
| **Gemma 4 (MTP)** | ✅ (streaming bug) | ✅ | ✅ (Vulkan regression) | ✅ (MLX perf) | ✅ | ✅ |
| **Qwen3 (incl. VL)** | ✅ ViT graph planned | ✅ (breakable prefill) | ✅ (AVX/AVX-512 ops) | ✅ (tool-call bug) | ✅ | ✅ (Ascend) |
| **DeepSeek-V4.1 / V4.1-Flash** | ✅ (SM120 perf bug) | ✅ (Ascend opt.) | — | — | — | — |
| **Kimi K2.5** | ✅ (ViT graph plan) | ✅ (breakable prefill) | — | — | — | — |
| **Inkling 2 Mini** | — | ✅ (MTP) | ✅ (GDN, DSA) | ✅ (MLX) | — | ✅ (TP/EP) |
| **GigaChat 4 (708B MoE, DSA+GDN)** | — | — | ✅ (in review) | — | — | — |
| **MiniCPM5** | — | — | ✅ (MoE, XML tool) | — | — | — |
| **MiniMax M3 / H3** | ✅ (page table) | ✅ (MTP) | — | ✅ (MLX) | — | ✅ (Studio) |
| **GLM-5.3** | — | ✅ (MTP, breakable) | — | ✅ (MLX) | ✅ | ✅ |
| **Spark 2.5 / DSpark** | — | ✅ | ✅ (draft support) | — | — | — |
| **BERT/Sentence Transformers** | — | — | ✅ (dense proj.) | — | — | — |
| **ERNIE-4.5-VL** | — | — | — | — | ✅ | — |

**Race winner — Multi-modal:** vLLM and SGLang are both investing in Vision Transformer CUDA graph capture for Qwen3-VL and Kimi K2.5, with vLLM taking the more architectural approach and SGLang optimizing existing paths.

**Race winner — MoE:** llama.cpp has the broadest MoE model coverage (GigaChat 4, Inkling 2, MiniCPM5) but with mixed backend stability. SGLang and Unsloth are strong on specific MoE targets with cleaner backends.

**Race winner — RL post-training:** vLLM is uniquely positioned with active LoRA-for-RL work and RL fault tolerance infrastructure. Unsloth covers the training side with FSDP2 and QAT distillation. SGLang targets serving performance for RL inference workloads.

**Gap:** No project today has production-quality support for the same model across training → serving → gateway layers in a unified pipeline. Teams using RL still compose Unsloth (training) + vLLM (serving) + LiteLLM (gateway) manually.

---

## 4. Performance Frontier

The optimization landscape has fractured into four distinct battlegrounds:

### KV Cache & Memory Tiering
**vLLM** leads with the most sophisticated multi-tier strategy: GDS-based KV offload (#54777), request-level KV promotions (#66782), Mamba internal checkpoint support across all prefill chunks (#70469), and batch-invariant BMM padding (#69655). **SGLang** competes with HiSparse (long-context sparse serving roadmap), Agentic Cache Scheduling (supernode KV sharing), and HND KV layout for FP8 (#53186). **Ollama** and **llama.cpp** focus on prefix cache eviction correctness rather than tiering sophistication.

### Quantization & Kernel Matmul
**vLLM** is the most advanced: Block-FP8 on QuACK MXFP8 kernels (#70711), MFU metrics for custom quantization (#65143), and EPLB for Intel GPU MoE (#66368). **llama.cpp** is the most democratized: AVX-VNNI Q4_K, AVX-512 VBMI/VNNI IQ2/IQ3 (1.15×–2.3× speedup), and Vulkan matmul tile clamp for Intel Xe2. **SGLang** has the most diverse backend support: NVIDIA (HND KV, DFlash, GDN), AMD (breakable prefill, MTP fusion), and Ascend NPU (5 PRs today optimizing gate kernels, BF16 retention, compressed KV skipping).

### Distributed Serving & RL
**vLLM** dominates RL infrastructure: LoRA for RL post-training (#70525), RL fault tolerance (#69590), and batch invariance for zero train-inference mismatch (#27433, 109 comments—highest engagement in the ecosystem today). **Unsloth** advances training: FSDP2 float16 optimization (−12% to −23% step time), zero-copy optimizer offload, and TP/EP MoE sorted accumulation for repeatability. **SGLang** owns multi-GPU MoE partial expert offload (RFC #50336) for models exceeding single-GPU expert capacity.

### Speculative Decoding
**vLLM** and **SGLang** are neck-and-neck. vLLM ships Qwen3.8 fused draft metadata (#58449) and dynamic SD schedule observability (#54748). SGLang pushes DFlash KV preservation (#52082), GDN prefill graph capture via Triton (#51815), and breakable prefill graph replay for AMD (#48875). **llama.cpp** is absent from speculative decoding; it remains a pure single-model inference engine.

---

## 5. Layer Positioning

Each project occupies a distinct position in the serving stack, with the critical insight that **adjacent layers are actively invading each other's territory**:

```
┌──────────────────────────────────────────────────────────────┐
│  GATEWAY LAYER           LiteLLM                             │
│  - Multi-provider routing   - /v1/responses, /v1/messages   │
│  - Cost & budget control    - MCP, A2A, Prometheus          │
│  - Protocol translation     - Rust gateway + Python pricing  │
├──────────────────────────────────────────────────────────────┤
│  SERVING ENGINE LAYER    vLLM  ↔  SGLang                    │
│  - Batched inference       - Feature parity on most axes     │
│  - Speculative decoding    - vLLM leads RL infra            │
│  - KV cache management     - SGLang leads multi-backend opt │
│  - Distributed serving     - Both target RL + MoE workloads │
├──────────────────────────────────────────────────────────────┤
│  LOCAL / EDGE RUNTIME     Ollama  ↔  llama.cpp              │
│  - Single-node inference   - llama.cpp: broadest arch.      │
│  - Developer UX            - Ollama: best UX + MLX runner   │
│  - Multi-backend           - Both share backend tech (llama.cpp│
│                              kernels under Ollama)           │
├──────────────────────────────────────────────────────────────┤
│  TRAINING / FINE-TUNING   Unsloth                            │
│  - FSDP2, DDP, LoRA       - Multi-backend (CUDA, ROCm,      │
│  - QAT distillation         Apple MLX, Ascend)              │
│  - Multi-GPU TP/EP        - Studio UI for fine-tuning       │
└──────────────────────────────────────────────────────────────┘
```

**The convergence signal:** vLLM is adding RL fault tolerance and LoRA-for-RL features that blur the line between serving engine and training pipeline. Unsloth is adding serving-capable inference paths (Ascend graph decoding for Qwen3) that blur the line into serving. LiteLLM's Rust gateway is absorbing pricing logic that previously lived in Python. The stack is flattening.

---

## 6. Trend Signals

### For Infrastructure Engineers

| Signal | Evidence | Implication |
|--------|----------|-------------|
| **RL workloads are productionizing** | vLLM #70525, #69590, #27433; SGLang dLLM Serving roadmap; Unsloth QAT distillation | RLHF/DPO pipelines will increasingly run through vLLM or SGLang rather than custom scripts. Prepare to evaluate serving engines on RL-specific metrics (checkpoint recovery time, LoRA hot-reload, replay safety). |
| **Multi-backend optimization is mandatory** | SGLang: 4 PRs for Ascend 950; llama.cpp: Vulkan RDNA4 crisis; Unsloth: Ascend graph decoding; Ollama: CUDA + MLX | No single backend wins everywhere. Platforms serving diverse hardware fleets need abstraction layers (LiteLLM, or internal routing) or will carry significant per-backend maintenance burden. |
| **Blackwell (SM120) readiness is lagging** | vLLM: DeepSeek-V4.1-Flash decode regression; SGLang: MXFP4 CUTLASS preprocessing assumptions | Production Blackwell deployments should be considered experimental for complex MoE/speculative decoding workloads. CUDA graph capture for ViT and MoE kernels on SM120 is actively being developed but not production-ready. |
| **Batch invariance is the RL serving foundation** | vLLM #27433 (109 comments—highest in ecosystem today), dynamic BLOCK_SIZE_M padding, zero-mismatch-rl recipes | Teams building RL serving infrastructure must treat batch invariance as a non-negotiable requirement for train-inference parity. The tooling is maturing in vLLM first. |
| **Vulkan backend debt is mounting** | llama.cpp: 50–70% Gemma4 regression since #28898, MoE at 25% memory bandwidth on RDNA4 | llama.cpp's Vulkan path is significantly behind its CUDA path. For production Vulkan deployments, consider Metal (Ollama MLX) or Intel ANV (with tile clamp fix in #33076) as alternatives until the Vulkan stack stabilizes. |
| **Multi-modal is entering the optimization phase** | vLLM ViT CUDA Graph RFC; SGLang breakable prefill; Ollama video input; llama.cpp Gemma4 fixes | Multi-modal (vision + language) is moving from "it works" to "it's optimized." Expect 2–3× prefill speedups on vision models within 2–4 months as graph capture and batch fusion land. |
| **Gateway security surface is growing** | LiteLLM seroval CVE fix; push URL validation; MCP OAuth propagation | As LiteLLM routes more traffic and exposes more protocol features (MCP, A2A), its security surface expands. Teams should monitor dependency updates and consider pinning LiteLLM versions in production. |

### For Technical Decision-Makers

1. **If you are building an RL pipeline today:** Compose Unsloth (training) + vLLM (serving) + LiteLLM (gateway). The batch invariance and RL fault tolerance work in vLLM makes it the strongest serving choice for production RL workloads. Monitor SGLang's dLLM Serving roadmap for potential substitution.

2. **If you are supporting diverse hardware:** SGLang's cross-backend optimization velocity (NVIDIA + AMD + Ascend in the same PR cycle) outpaces vLLM, which focuses primarily on NVIDIA with secondary Intel support. Evaluate SGLang if your fleet is heterogeneous.

3. **If you need the broadest model coverage with a single binary:** llama.cpp remains unmatched for model architecture diversity (GigaChat 4, Inkling 2, MiniCPM5, Gemma 4, BERT, DSpark). The Vulkan regressions are a real risk for Intel/AMD iGPU deployments; CUDA and Metal paths are more stable.

4. **If you need the best developer experience for local inference:** Ollama continues to win on ergonomics. The MLX runner fixes (cache eviction, batch drafting, embedding truncation) address the most common developer pain points. Watch the RTX 5090 tool-call disconnect issue before deploying on Windows with newer NVIDIA hardware.

5. **If you are on a budget and need multi-provider routing:** LiteLLM is the clear choice, but watch the Prisma 0.15.0 incompatibility with v1.111.0—a fresh install right now will leave you with a broken proxy.

---

*Cross-project analysis compiled from github.com/vllm-project/vllm, github.com/sgl-project/sglang, github.com/ggml-org/llama.cpp, github.com/ollama/ollama, github.com/BerriAI/litellm, and github.com/unslothai/unsloth on 2026-11-30.*

---

## Per-Project Reports

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

<think>Let me analyze the provided GitHub data for vLLM and generate a structured digest for 2026-11-30.

Looking at the data:

**Latest Releases**: None in last 24h

**Latest Issues** (top by comment count):
1. #27433 - Batch Invariant Feature and Performance Optimization (109 comments) - Feature request for batch invariance
2. #38175 - RFC: Support ViT Full CUDA Graph (54 comments) - Multi-modality, tracking CUDA graph support for Vision Transformers
3. #56892 - DeepSeek-V4.1-Flash on SM120 extremely low decode throughput (38 comments) - Bug/Perf issue on RTX PRO 6000 Blackwell
4. #61698 - RFC: Bring-Your-Own-GPU reproducible evals (27 comments) - ROCm related, for PR testing
5. #66782 - RFC: KV Offload request-level promotions (26 comments)
6. #25700 - RFC: Limit envvars in vLLM (25 comments)
7. #67937 - Retire native models derived from Llama and Qwen2 (23 comments)
8. #70525 - RFC: LoRA for RL post-training (9 comments)
9. #70057 - DFlash2 best-first tree verification (9 comments)
10. #49717 - Gemma4 streaming bug with empty content (8 comments)
11. #62574 - Long-prefill decode starvation (8 comments)
12. #69590 - Fault Tolerance for RL Workloads (8 comments)
13. #54777 - GDS kv offloading RFC (6 comments)
14. #47647 - SSE keep-alive for idle periods (5 comments)
15. #69047 - Illegal memory access with Qwen3.5 MTP (5 comments)


16. #69699 - Migrate Mamba Prefix-Caching Models (5 comments)
17. #66368 - EPLB for Intel GPU MoE (5 comments)
18. #66960 - Sparse-MLA on SM80/Ampere (5 comments)
19. #67598 - Qwen3.5-0.8B slow on AVX2 CPU (4 comments)
20. #59457 - W4A8 quantized model garbled output on ARM CPU (4 comments)

**Latest PRs** (top items):
1. #70728 - [Bugfix][EPLB] Stabilize Humming expert scale layouts (

bug, ci/build, quantization)
2. #58449 - [Spec Decode][Qwen3.8] Enable fused draft metadata updates (needs-rebase, qwen)
3. #66550 - [Docs] Point batch invariance users to zero-mismatch-rl recipes (documentation, batch-invariance)
4. #69826 - [XPU][MoE][GDN] bump up kernel to 0.1.18 (intel-gpu, ci/build, quantization)
5. #65143 - [Metrics][Quantization] Let quantization configs report weight bytes for MFU (documentation, quantization)
6. #54748 - [Spec Decode] Make the dynamic SD schedule observable (documentation, speculative-decoding, needs-rebase, scheduler)
7. #67699 - [Frontend][Responses] Merge instructions with leading system input items (frontend, needs-rebase)
8. #63874 - [Bugfix][Distributed] Release FlashInfer one-sided workspaces on teardown (bug, documentation)
9. #70711 - [Perf] Run block-FP8 MLPs on QuACK's MXFP8 kernels (documentation, speculative-decoding, torch.compile, ci/build, mrv2, dflash)
10. #70472 - [Bugfix][Parser] Keep fenced Ripple tool-call examples as content (bug, tool-calling)
11. #66712 - [Bugfix][MoRIIO] Validate WRITE prompt identity and coverage (bug, documentation, kv-connector)
12. #62916 - [Bugfix][KV Connector] Synchronize engine IDs across PCP ranks (bug, kv-connector)
13. #68439 - [Bugfix] Raise a clear error when weights leave no room for sampler state (bug, mrv2)
14. #68531 - [Bugfix] Explain OOM during model loading instead of PyTorch's fragmentation hint (bug)
15. #70698 - [KVConnector] Allow expandable_segments with SimpleCPUOffloadConnector (kv-connector)
16. #69655 - [Perf][Batch Invariance] Optimize small-M padding for batch-invariant BMM on CUDA (documentation, performance, ci/build, nvidia, batch-invariance)
17. #65962 - [Docs] Clarify prefix-caching determinism expectations (documentation, batch-invariance)
18. #70469 - [Feature][Mamba] Support internal checkpoints in all prefill chunks (documentation, needs-rebase, qwen, cpu, mrv2, kimi, scheduler, kv-cache-manager)
19. #70727 - [Test][Draft] Candidate consistency test: KDA align-vs-none numerics (ci/build, kimi, batch-invariance)
20. #70725 - [Core] Add LLM.reload_weights that resets caches of the old weights (documentation, frontend)

The recent work spans several key areas: critical bug fixes for KV management and model loading, performance improvements targeting CUDA operations and batch processing, expanded multi-modality support including Vision Transformer integration and Mamba enhancements, and tooling upgrades like Intel GPU kernel updates and fault tolerance mechanisms for RL workloads. Additionally, there are stability refinements addressing FlashInfer resource management, improved error diagnostics, and tooling-call parsing corrections.

Now I need to organize these developments into a clear digest format that highlights the most impactful changes for different user segments.
</think>


# vLLM Daily Digest — 2026-11-30

## 1. Today's Highlights

vLLM continues advancing multi-modal and RL-ready infrastructure. The **#38175 ViT Full CUDA Graph RFC** (54 comments) lays out plans to accelerate Vision Transformer forward passes for Qwen3-VL, Kimi K2.5, and similar models by capturing full CUDA graphs. Meanwhile, **#70525** tracks closing LoRA gaps for RL post-training frameworks (verl, SkyRL, TRL), a blocker for production reinforcement learning pipelines. On the stability front, **#56892** reports severe decode throughput degradation on NVIDIA RTX PRO 6000 Blackwell (SM120) with DeepSeek-V4.1-Flash when using `--enforce-eager`.

---

## 2. Releases & Breaking Changes

| Item | Details | Links |
|------|---------|-------|
| **No official releases** | None in the last 24 hours | — |

**Migration Notes:**
- **#25700 RFC — Envvar reduction**: A formal proposal to migrate many environment variables to proper configuration parameters (e.g., attention backend, KV cache layout). This will eventually affect deployment scripts that rely on undocumented envvars. Track: [#25700](https://github.com/vllm-project/vllm/issues/25700)

---

## 3. New Model & Hardware Support

### Vision Transformer / Multi-Modal
- **ViT Full CUDA Graph Support (RFC)** — Tracking CUDA graph capture for Vision Transformer encoders used by Qwen3-VL, Qwen3.5, GLM-V, Kimi K2.5. Currently, ViT forward passes launch a large number of small kernels; full graph capture should significantly improve multi-modal prefill latency. | [#38175](https://github.com/vllm-project/vllm/issues/38175)

### Hardware Enablement
- **SM120 / RTX PRO 6000 Blackwell** — DeepSeek-V4.1-Flash benchmarking underway; however, **#56892** reports critical performance issue (see Section 5).
- **Intel XPU** — Kernel bumped to **0.1.18** with updated API for MoE/GDN workloads. MoE weight prepacking moved to `process_weights_after_loading`. | [#69826](https://github.com/vllm-project/vllm/pull/69826)

### Architecture & Model Retirement
- **Retiring Native Llama/Qwen2 Models** — Tracking issue to deprecate `vllm/model_executor/models/llama.py` and Qwen2-derived classes in favor of Transformers backend for top-level checkpoints. | [#67937](https://github.com/vllm-project/vllm/issues/67937)

---

## 4. Performance & Optimization

### Batch Invariance (Critical Path)
Batch invariance work remains the highest-discussion item (**#27433**: 109 comments). Two PRs landed/improved today:

| PR | Optimization | Impact |
|----|--------------|--------|
| [#69655](https://github.com/vllm-project/vllm/pull/69655) | Dynamic `BLOCK_SIZE_M` selection for batch-invariant BMM (16/32/64 for `M ≤ 64`, 128 otherwise) | Reduces masked-out rows during decode (typical `M = 1–64`) |
| [#66550](https://github.com/vllm-project/vllm/pull/66550) | Docs: point users to zero-mismatch-rl recipes for RL training with batch-invariant serving | Documentation only |

### Kernel & Quantization
- **Block-FP8 MLP on QuACK MXFP8 kernels (SM100/SM103)** — New `PassConfig.fuse_gemm_swiglu_quack` option (off by default) routes MLP ops through Dao-AILab's QuACK kernels for UE8M0 scales at batch ≥128 tokens. | [#70711](https://github.com/vllm-project/vllm/pull/70711)
- **MFU Metrics for Custom Quantization** — `QuantizationConfig.get_weight_byte_size()` added so out-of-tree quantization methods get accurate MFU estimates. | [#65143](https://github.com/vllm-project/vllm/pull/65143)
- **EPLB for Intel GPU MoE** — Expert Placement Load Balancing now places routed experts across device/host memory based on usage statistics rather than offloading whole layers. | [#66368](https://github.com/vllm-project/vllm/issues/66368)

### Memory & KV Cache
- **Mamba Internal Checkpoints in All Prefill Chunks** — Extend align-mode prefix caching to every eligible prefill chunk, allowing mid-forward recurrent state export. | [#70469](https://github.com/vllm-project/vllm/pull/70469)
- **GDS KV Offloading RFC** — Proposing GPUDirect Storage as a primary offload tier alongside CPU. | [#54777](https://github.com/vllm-project/vllm/issues/54777)
- **KV Offload Request-Level Promotions** — RFC to decide promotions at request time and pin until load, closing the window where stale budgets cause eviction races. | [#66782](https://github.com/vllm-project/vllm/issues/66782)
- **Expandable Segments with SimpleCPUOffloadConnector** — Previously blocked; now allowed for this connector type. | [#70698](https://github.com/vllm-project/vllm/pull/70698)

### Speculative Decoding
- **Qwen3.8 Fused Draft Metadata for QSA Side Cache** — Enables metadata reuse across draft steps for speculative decoding with `num_speculative_tokens > 1`. | [#58449](https://github.com/vllm-project/vllm/pull/58449)
- **Dynamic SD Schedule Observability** — `SpeculativeConfig.__repr__` now prints resolved schedule for debugging. | [#54748](https://github.com/vllm-project/vllm/pull/54748)

### RL & Fault Tolerance
- **LoRA for RL Post-Training** — Consolidated tracking issue (#70525) for remaining gaps: adapter loading from in-memory sources (✅ done), hot-reload, multi-adapter batch support, etc. | [#70525](https://github.com/vllm-project/vllm/issues/70525)
- **RL Fault Tolerance RFC** — 4-step lifecycle: Detect → Safe Retry → Checkpoint Recovery → Replay. Integrates external K8s/Ray/NVML health checks with `/health_generate` and `/fault_tolerance/status`. | [#69590](https://github.com/vllm-project/vllm/issues/69590)

---

## 5. Stability & Regressions

### Critical / P0

| Issue | Severity | Description | Workaround / Fix |
|-------|----------|-------------|------------------|
| [#56892](https://github.com/vllm-project/vllm/issues/56892) | **Critical** | DeepSeek-V4.1-Flash on SM120 (RTX PRO 6000 Blackwell) shows extremely low decode throughput with `--enforce-eager`; CUDA graphs unusable. Affects 8× GPU setup. | Use CUDA graphs (if acceptable) or await graph capture fix for SM120 |
| [#49717](https://github.com/vllm-project/vllm/issues/49717) | **High** | Gemma4 streaming: `content` empty while `reasoning` holds entire output when reasoning channel left open | No workaround; fix in progress |

### High

| Issue | Severity | Description | Fix PR |
|-------|----------|-------------|--------|
| [#61233](https://github.com/vllm-project/vllm/issues/61233) | **High** | Full-graph replay with ≥2 concurrent sequences kills engine on SM75 (RTX 2080 Ti); logits diverge from PIECEWISE path | None yet |
| [#69047](https://github.com/vllm-project/vllm/issues/69047) | **High** | Illegal memory access with Qwen3.5-family MTP (`method=mtp, k=3`) under CUDA MPS on H200 | None yet |
| [#70701](https://github.com/vllm-project/vllm/issues/70701) | **High** | ExllamaLinearKernel uninitialized shared memory / OOB access when `in_features % 32 != 0` | None yet |

### Medium / Bugfixes Landed

| PR | Fix |
|----|-----|
| [#68439](https://github.com/vllm-project/vllm/pull/68439) | Clear error when model weights leave no room for sampler state (OOM during init) |
| [#68531](https://github.com/vllm-project/vllm/pull/68531) | Explain OOM during model loading instead of cryptic PyTorch fragmentation hint |
| [#63874](https://github.com/vllm-project/vllm/pull/63874) | Release FlashInfer one-sided workspaces on teardown (resource leak) |
| [#70728](https://github.com/vllm-project/vllm/pull/70728) | Stabilize EPLB Humming expert scale layouts across ranks |
| [#70472](https://github.com/vllm-project/vllm/pull/70472) | Ripple parser: keep fenced tool-call examples as content |
| [#70373](https://github.com/vllm-project/vllm/issues/70373) | Bug: Qwen3 reasoning parser emits `<|im_end|>` in content even with `skip_special_tokens: true` |

---

## 6. What This Means for Application Developers

### For Agents & App Builders
1. **Multi-modal is getting faster**: The ViT CUDA graph work (#38175) will improve image processing latency for Qwen3-VL, Kimi K2.5, and similar models. Expect meaningful prefill speedups once shipped.
2. **RL integration is maturing**: If you're using TRL, verl, or SkyRL for post-training, the LoRA gap tracking (#70525) signals that native vLLM integration for RL loops is a priority. Monitor this thread if you currently patch internals.
3. **SSE keep-alive improvements pending**: Long-thinking LLMs behind reverse proxies risk timeout disconnects during queue/prefill waits. [#47647](https://github.com/vllm-project/vllm/issues/47647) proposes keep-alive comments; no fix yet.
4. **Tool-calling bug with Qwen3 reasoning parser**: `skip_special_tokens` doesn't suppress special tokens in content when using `--reasoning-parser qwen3` with `enable_thinking: false`. Workaround: manually strip `<|im_end|>` and `<|endoftext|>` from output until fixed.

### For Platform / Infra Engineers
1. **Config dumping feature**: A `--dump-config` flag is proposed (#70265) to serialize resolved vLLM settings to YAML. Useful for reproducible deployments and audit trails.
2. **SM120 Blackwell readiness**: Production deployments on RTX PRO 6000 Blackwell should hold off on `--enforce-eager` until the CUDA graph capture fix lands for SM120 (#56892).
3. **Batch invariance for deterministic serving**: The ongoing batch-invariance work (tracking #27433) is the foundation for zero train-inference mismatch in RL serving. If you're doing RLHF/DPO with vLLM, this is critical to watch.
4. **EPLB for Intel GPUs**: MoE expert placement on Intel GPUs now uses usage-based tiering, which should improve memory efficiency for mixture-of-experts models on that platform.

---

*Digest generated for 2026-11-30. Data sourced from vllm-project/vllm.*

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

<think>Let me analyze the GitHub data for SGLang and create a structured digest for 2026-11-30.

Key observations:
1. No releases in last 24h
2. Significant activity across multiple fronts:
   - CUDA coredump tracking (391 comments) - indicates ongoing stability work
   - dLLM Serving roadmap
   - CI test failures tracking (11 broken, 16 flaky)
   - HiSparse roadmap for long-context sparse serving
   - KVPress integration feature
   - XPU/Intel support RFC with paged-experts
   - Multiple bug reports including MXFP4, multimodal issues, HiCache issues
   - Agentic Cache Scheduling roadmap
   - Various performance PRs for NVIDIA, AMD, NPU

Let me structure this into the requested format.
</think>


# SGLang Digest — 2026-11-30

## 1. Today's Highlights

The SGLang project shows intense cross-platform development with significant PR activity targeting NVIDIA Blackwell (SM120), AMD MI355X, and Ascend NPU backends. A critical MXFP4 quantization bug in the CUTLASS preprocessing path was reported affecting GPT-OSS pairwise w13 rows, while the Agentic Cache Scheduling roadmap and dLLM Serving roadmap both received substantial updates indicating forward progress on long-context and diffusion serving capabilities.

## 2. Releases & Breaking Changes

**No releases in the last 24 hours.** The project remains in active development with no version bumps recorded.

## 3. New Model & Hardware Support

| Item | Description | Link |
|------|-------------|------|
| **Kimi-K3 `--language-model-only`** | PR adds vision-tower skip flag for Kimi-K3 and Kimi-K3.1 text-only serving, eliminating HBM waste and kernel precompilation overhead | [#52502](https://github.com/sgl-project/sglang/pull/52502) |
| **XPU/Intel LES + SSD Tier** | RFC proposes Lookahead Expert Scheduling (LES) and iGPU SSD offload for Intel XPU, extending the paged-experts infrastructure from #42557 | [#46520](https://github.com/sgl-project/sglang/issues/46520) |
| **Gluon MegaMoE EP8 MXFP4/EP16 FP8** | Closed RFC with companion code implementing expert parallelism 8 with MXFP4 and EP16 with FP8 for Gluon MegaMoE | [#41853](https://github.com/sgl-project/sglang/issues/41853) |

## 4. Performance & Optimization

### Landed / In Progress PRs

| PR | Area | Optimization | Platform |
|----|------|--------------|----------|
| [#53186](https://github.com/sgl-project/sglang/pull/53186) | KV Layout | Switch MHA KV writers and HiCache to HND layout for FP8 KV cache — reduces L2 read requests by 2× on SM107 decode kernels | NVIDIA |
| [#53815](https://github.com/sgl-project/sglang/pull/53815) | MoE TopK | Skip unused TopK recorder masks on Ascend NPU dispatch | NPU |
| [#53943](https://github.com/sgl-project/sglang/pull/53943) | trtllm MHA | Skip decode seq-len split on sliding-window layers for Blackwell | NVIDIA |
| [#53835](https://github.com/sgl-project/sglang/pull/53835) | Attention | Skip unused compressed KV lengths on Ascend 950 for DeepSeek-V4.1 | NPU |
| [#53836](https://github.com/sgl-project/sglang/pull/53836) | DSpark | Keep `wo_a` operands in BF16 on Ascend 950 — eliminates 128 MiB weight cast temporary per call | NPU |
| [#53837](https://github.com/sgl-project/sglang/pull/53837) | Engram | Fuse gate kernel on Ascend 950 for contiguous BF16 activations | NPU |
| [#53838](https://github.com/sgl-project/sglang/pull/53838) | MoE HashTopK | Avoid double masking on padded rows when no Waterfill balancer present | NPU/AMD |
| [#52082](https://github.com/sgl-project/sglang/pull/52082) | DFLASH KV | Preserve FP8 KV cache for DFLASH FA4 drafts on SM90 | NVIDIA |
| [#51815](https://github.com/sgl-project/sglang/pull/51815) | GDN Prefill | Prefer Triton over FlashInfer for GDN prefill graph capture on SM90 | NVIDIA |
| [#53219](https://github.com/sgl-project/sglang/pull/53219) | MiniMax M3 MSA | Build MSA-v1 page table with single 2-D gather instead of row-copy indexing | NVIDIA |
| [#48875](https://github.com/sgl-project/sglang/pull/48875) | GLM-5.3-Flash | Enable breakable prefill graph replay for cached-prefix extends on AMD | AMD |
| [#44417](https://github.com/sgl-project/sglang/pull/44417) | GLM-5.3-Flash MTP | Reduce DSA k-pool indexer launches in MTP verify (fuse casts/index kernels) | AMD |

### Active Roadmaps & RFCs

| Issue | Topic | Status |
|-------|-------|--------|
| [#39499](https://github.com/sgl-project/sglang/issues/39499) | **dLLM Serving** — block-diffusion serving continuation | Active roadmap |
| [#43098](https://github.com/sgl-project/sglang/issues/43098) | **Agentic Cache Scheduling** — supernode-wide KV cache sharing (L1 GPU / L2 host) | Q4 roadmap |
| [#50336](https://github.com/sgl-project/sglang/issues/50336) | **Multi-GPU Partial Expert Offload** for large MoE inference | RFC |

## 5. Stability & Regressions

### Critical Bugs (Active)

| Issue | Severity | Description | Workaround / Fix |
|-------|----------|-------------|------------------|
| [#53571](https://github.com/sgl-project/sglang/issues/53571) | **High** | MXFP4 SM120 CUTLASS preprocessing assumes GPT-OSS pairwise w13 rows and hardcodes SwiGLU scalars — incorrect routing for other architectures | Awaiting fix |
| [#53849](https://github.com/sgl-project/sglang/issues/53849) | **High** | Dynamic HiCache storage attach hangs healthy ranks in `_create_sync_groups` when any rank is non-idle | Awaiting fix |
| [#53818](https://github.com/sgl-project/sglang/issues/53818) | **High** | Native multimodal `/generate` batch returns another image's description under correct request ID | Awaiting fix |
| [#53934](https://github.com/sgl-project/sglang/issues/53934) | **Medium** | `--enable-return-routed-experts` on ERNIE-4.5-VL crashes on startup (config has `moe_k`, not `num_experts_per_tok`) | Awaiting fix |
| [#53766](https://github.com/sgl-project/sglang/issues/53766) | **Medium** | `/v1/completions` with `--completion-template` inserts literal `"None"` into prompt when suffix absent | Awaiting fix |
| [#53828](https://github.com/sgl-project/sglang/issues/53828) | **Medium** | Non-positive `--page-size` bypasses validation and crashes startup | Awaiting fix |

### CI Status

- **11 broken tests**, **16 flaky** on `main` branch (last auto-update: 2026-11-30 03:10 UTC)
- AMD nightly benchmark tracking AMD-specific failures at [#45847](https://github.com/sgl-project/sglang/issues/45847)
- 914 tests recently fixed (infrastructure improvements ongoing)

### Previously Active / Now Closed

| Issue | Topic | Notes |
|-------|-------|-------|
| [#53447](https://github.com/sgl-project/sglang/issues/53447) | Malformed `response_format.schema` returns HTTP 500 vs 400 | Closed |
| [#41654](https://github.com/sgl-project/sglang/issues/41654) | Mamba hybrid model `--max-total-tokens` crash | Closed |
| [#37834](https://github.com/sgl-project/sglang/issues/37834) | `--enable-linear-replayssm` degrades Mamba prefix caching | Closed |

## 6. What This Means for Application Developers

**Deploying today?** The CI shows 11 active breakages — avoid upgrading on the day of a major commit if stability is critical. The multimodal batch cross-contamination bug ([#53818](https://github.com/sgl-project/sglang/issues/53818)) is severe for production vision pipelines; avoid native `/generate` batching until resolved.

**Long-context workloads:** The HiSparse roadmap ([#28874](https://github.com/sgl-project/sglang/issues/28874)) and Agentic Cache Scheduling ([#43098](https://github.com/sgl-project/sglang/issues/43098)) both target memory reduction for extended contexts — teams planning 128K+ context deployments should monitor these roadmaps for landing timelines.

**AMD/ROCm users:** The GLM-5.3-Flash breakable prefill fix ([#48875](https://github.com/sgl-project/sglang/pull/48875)) dramatically changes agentic turn performance on MI355X; this is a significant improvement for production agentic deployments on AMD hardware.

**MoE deployments:** The Multi-GPU Partial Expert Offload RFC ([#50336](https://github.com/sgl-project/sglang/issues/50336)) addresses working-set management for large MoE models — if you're serving models beyond single-GPU expert capacity, this RFC is worth tracking closely.

**NPU/Ascend users:** 4 PRs landed today targeting Ascend 950 optimizations (gate fusion, BF16 operand retention, compressed KV length skipping) — if you're on Huawei infrastructure, the upstream gains are substantial.

---

*Generated from github.com/sgl-project/sglang — data as of 2026-11-30*

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

<think>Let me analyze the GitHub data for llama.cpp and create a structured digest for 2026-11-30.

Key observations:

**Releases (last 24h):**
- b12855: Anthropic /v1/messages timing responses
- b12854: Share KV arg parser with llama-bench
- b12853: --json-schema passed to chat parsing
- b12852: CUDA HIP sparse fattn
- b12849: HIP CU_CHECK macro fix for VMM
- b12847: MiniCPM5 MoE support
- b12846: WebGPU flash attention prefill speedup
- b12845: WebGPU weight scale for MUL_MAT
- b12844: Gemma 4 12B model size label fix

**Issues of note:**
1. #33263 - Vulkan: Gemma 4 ffn_down_exps fall back to CPU since #28898 (scaled MUL_MAT_ID unsupported) - 50-70% slower - HIGH SEVERITY
2. #33246 - Regression on Gemma 4 QAT on Vulkan - slower since #28898
3. #33040 - Multi-GPU placement on MoE models issues
4. #33270 - Vulkan MoE decode on RDNA4 using only ~25% memory bandwidth
5. #30832 - Vulkan RDNA2 Flash Attention bottleneck

**PRs of note:**
1. #33343 - AVX-VNNI Q4_K GEMM for CPU
2. #33331 - AVX-512 VBMI/VNNI vec_dot for IQ2/IQ3
3. #33076 - Vulkan matmul tile clamp for Intel Xe2 ANV
4. #32961 - SYCL MMQ re-enablement
5. #32767 - GigaChat 4 support (708B MoE with DSA and GDN)


6. #33240 - OpenCL scaled mm support
7. #33264 - Integer overflow fix in ggml_nbytes()

I'll focus on extracting the most critical technical insights for infrastructure engineers. The digest reveals significant Vulkan performance challenges with Gemma 4 and MoE models, particularly around memory bandwidth and computational efficiency. Key areas of concern include scaled MUL_MAT_ID support, multi-GPU placement complexities, and backend-specific optimization needs across Vulkan, SYCL, and OpenCL platforms.
</think>


# llama.cpp Digest — 2026-11-30

## 1. Today's Highlights

The project shipped timing telemetry parity for Anthropic's `/v1/messages` API (PR #30244), bringing consistency across OpenAI and Responses endpoints. Meanwhile, ongoing backend performance issues dominate the issue tracker: Vulkan users report 50–70% regressions for Gemma 4 and MoE workloads since a recent scaled-MUL_MAT change, and a new integer overflow vulnerability in `ggml_nbytes()` has a pending fix. CPU SIMD acceleration continues with AVX-VNNI and AVX-512 VBMI/VNNI paths landing for Q4_K and IQ2/IQ3 quantization kernels.

---

## 2. Releases & Breaking Changes

| Commit | Change | Impact |
|--------|--------|--------|
| [`b12855`](https://github.com/ggml-org/llama.cpp/commit/b12855) | Server: include `timings` in Anthropic `/v1/messages` streaming & non-streaming responses | API parity — clients consuming Anthropic responses now receive latency metadata |
| [`b12854`](https://github.com/ggml-org/llama.cpp/commit/b12854) | Share KV cache argument parser between `llama-cli` and `llama-bench`; `llama-bench` now supports `f32` KV caches | Config compatibility; benchmark results may differ if previously limited to quantized caches |
| [`b12853`](https://github.com/ggml-org/llama.cpp/commit/b12853) | Server: pass `--json-schema` through the Jinja chat template | Behavioral change — schema constraints now enforced during chat template parsing |

**No deprecation or migration notices detected today.**

---

## 3. New Model & Hardware Support

| PR / Commit | Scope | Details |
|-------------|-------|---------|
| [`#32767`](https://github.com/ggml-org/llama.cpp/pull/32767) (OPEN) | **GigaChat 4** — 708B MoE, 41B active | Hybrid architecture combining **DeepSeek Sparse Attention (DSA)** and **Gated DeltaNet (GDN)** with clipped SwiGLU; first major upstream support for this Russian LLM |
| [`#31372`](https://github.com/ggml-org/llama.cpp/pull/31372) (OPEN) | **Spark2.5 DSpark** draft support | Conversion and inference for Spark-X2.6 draft heads (reuses Spark2.5 runtime) |
| [`#33280`](https://github.com/ggml-org/llama.cpp/pull/33280) (OPEN) | **BERT dense projections** | Supports `dense_2.weight` output projection for Sentence Transformers (e.g., 384→1024 dim) |
| [`b12852`](https://github.com/ggml-org/llama.cpp/commit/b12852) | **ROCm HIP sparse flash attention** (GCN) | New sparse attention kernel path for AMD GPUs via HIP |
| [`#33240`](https://github.com/ggml-org/llama.cpp/pull/33240) (OPEN) | **OpenCL scaled MUL_MAT** | Adds `ggml_mul_mat_ext` epilogue kernel for scaled weight operations |
| [`#32746`](https://github.com/ggml-org/llama.cpp/pull/32746) (OPEN) | **MiniCPM5 XML tool calls** recovery | Restores MiniCPM5 tool-use parsing and client-side tool discovery in Responses API |

---

## 4. Performance & Optimization

### Landed

| PR / Commit | Area | Improvement |
|-------------|------|-------------|
| [`#33343`](https://github.com/ggml-org/llama.cpp/pull/33343) | **CPU — AVX-VNNI Q4_K GEMM** | New `ggml_gemm_q4_K_8x8_q8_K` path for AVX2+VNNI (no AVX-512) targets; weight unpacking amortized across 16-row tile |
| [`#33331`](https://github.com/ggml-org/llama.cpp/pull/33331) | **CPU — AVX-512 VBMI/VNNI IQ2/IQ3** | 1.15×–2.3× speedup vs AVX2 for IQ2_XXS/XS/S and IQ3_XXS/S; bit-identical results |
| [`#32961`](https://github.com/ggml-org/llama.cpp/pull/32961) | **SYCL — MMQ re-enabled** for Q4_0/Q4_1/Q5_0/Q5_1/Q8_0 | Fixed scratch-buffer zeroing bug; mixed-precision quantization now functional on SYCL |
| [`#33154`](https://github.com/ggml-org/llama.cpp/pull/33154) | **SYCL — ESIMD DMMV for IQ3_S** | Reordered single-column decode with optional SLM staging buffer |
| [`b12846`](https://github.com/ggml-org/llama.cpp/commit/b12846) | **WebGPU — flash attention prefill** | Prefill kernel throughput improved |
| [`b12845`](https://github.com/ggml-org/llama.cpp/commit/b12845) | **WebGPU — MUL_MAT/MUL_MAT_ID weight scale** | Fixes regression for NVFP4 experts and Q8_0 Gemma 4 experts (was rejected by `supports_op` since #28898) |

### In Progress

| PR | Area | Target | Notes |
|----|------|--------|-------|
| [`#33076`](https://github.com/ggml-org/llama.cpp/pull/33076) | **Vulkan — Intel Xe2 ANV matmul tile clamp** | Arc Pro B60 / BMG G21 | Large-tile dispatch (>64×64) stalls compute engine; limits tile size to medium on ANV |
| [`#33339`](https://github.com/ggml-org/llama.cpp/pull/33339) | **SYCL — Gated DeltaNet pending-token replay** | Intel GPUs via SYCL | Follow-up to #31669; moves GDN replay into separate pipeline, eliminates CPU fallback during speculative decoding |
| [`#33289`](https://github.com/ggml-org/llama.cpp/pull/33289) | **WebGPU — GDN replay split pipeline** | WebGPU backend | Separates pending-token replay from gated delta net op |
| [`#33264`](https://github.com/ggml-org/llama.cpp/pull/33264) | **Security — `ggml_nbytes()` overflow** | All backends | Multiplication-before-division in `size_t` wraps for large tensors (~10¹⁷ elements); returns catastrophically small value |

---

## 5. Stability & Regressions

| Issue | Severity | Backend | Summary | Fix PR? |
|-------|----------|---------|---------|---------|
| [**#33263**](https://github.com/ggml-org/llama.cpp/issues/33263) | 🔴 **High** | Vulkan | Gemma 4 `ffn_down_exps` falls back to CPU since #28898 (scaled MUL_MAT_ID unsupported); **50–70% slower** | — |
| [**#33246**](https://github.com/ggml-org/llama.cpp/issues/33246) | 🔴 **High** | Vulkan | Gemma 4 QAT regression — ~60% prefill drop, ~37% decode drop since #28898 | — |
| [**#33270**](https://github.com/ggml-org/llama.cpp/issues/33270) | 🟡 **Medium** | Vulkan | MoE decode on RDNA4 GPU-busy but only ~25% memory bandwidth utilization; ~50–67 tok/s vs 260–280 tok/s roofline | — |
| [**#30832**](https://github.com/ggml-org/llama.cpp/issues/30832) | 🟡 **Medium** | Vulkan | Severe RDNA2 Flash Attention bottleneck — large-context models stall due to strict shmem limits | — |
| [**#33228**](https://github.com/ggml-org/llama.cpp/issues/33228) | 🟡 **Medium** | Vulkan | Intel Arc 64B alignment assertion failure (`ggml-vulkan.cpp:6464`) with Inkling-2-Mini DSpark drafter | — |
| [**#33040**](https://github.com/ggml-org/llama.cpp/issues/33040) | 🟡 **Medium** | CUDA | Multi-GPU MoE: all weights pinned to device 0 with default split; `--n-cpu-moe` only offloads device 0; DS-V4 fused op pinned to device 0 | — |
| [**#33263**](https://github.com/ggml-org/llama.cpp/issues/33263) | 🟢 **Low** | OpenVINO | Low token generation rate on B580 + 5700X3D (Issue #27682, stale) | — |
| [**#28384**](https://github.com/ggml-org/llama.cpp/issues/28384) | 🟢 **Low** | SYCL | `test-backend-ops` failures for CONV_2D, CPY, ROLL, FLASH_ATTN_EXT | — |

**Closed notable issues today:**
- [#30577](https://github.com/ggml-org/llama.cpp/issues/30577) — llama-server VRAM DoS via `--cache-prompt` (CLOSED)
- [#29498](https://github.com/ggml-org/llama.cpp/issues/29498) — `X-Conversation-Id` causing uncapped resumable-stream sessions (CLOSED)

---

## 6. What This Means for Application Developers

**1. Anthropic API parity is now complete.** If you're routing Anthropic-format requests through llama.cpp's server, you can now rely on `timings` fields in both streaming delta events and final responses—just as you would with OpenAI endpoints. Update any client-side timing extraction logic to consume these fields.

**2. Vulkan backend is carrying significant regressions for Gemma 4 and MoE models.** The 50–70% decode slowdown from the #28898 scaled-MUL_MAT change affects anyone running Gemma 4 (especially QAT variants) on Intel Arc or AMD RDNA3/4 GPUs. If performance is critical, consider CUDA or CPU backends for these workloads until the issue is resolved. Track [#33263](https://github.com/ggml-org/llama.cpp/issues/33263) and [#33246](https://github.com/ggml-org/llama.cpp/issues/33246).

**3. New AVX-VNNI CPU path benefits Alder Lake and newer Intel client chips.** Applications using Q4_K quantization on AVX2-only CPUs (no AVX-512) will see improved per-token latency without code changes—just rebuild against the latest commit.

**4. GigaChat 4 is incoming.** The 708B MoE with Gated DeltaNet architecture is under active review ([#32767](https://github.com/ggml-org/llama.cpp/pull/32767)). If you need GigaChat support, monitor this PR; it introduces DSA + GDN hybrid attention that differs significantly from existing MoE patterns.

**5. Security fix pending for `ggml_nbytes()` integer overflow.** PR [#33264](https://github.com/ggml-org/llama.cpp/pull/33264) addresses a bypass of GHSA-96jg. Applications loading GGUF files with unusual tensor dimensions should prioritize updating once this merges.

**6. WebGPU is tightening up Gemma 4 support.** The weight-scale fix for MUL_MAT/MUL_MAT_ID ([b12845](https://github.com/ggml-org/llama.cpp/commit/b12845)) re-enables NVFP4 and Q8_0 Gemma 4 experts on WebGPU—if you were blocked, re-test now.

---

*Digest generated from github.com/ggml-org/llama.cpp activity on 2026-11-30. All links reference the `ggml-org/llama.cpp` repository.*

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

<think>The user wants me to generate an Ollama digest for 2026-11-30 based on the provided GitHub data. Let me analyze the data and create a structured digest.

Looking at the data:

**Latest Releases**: None in the last 24h

**Latest Issues**: 27 total, let me identify the most important ones:
1. #11972 - Mac "Restart to update" bug (high engagement - 28 comments)
2. #19439 - Windows RTX 5090 runner disconnects during tool calling (16 comments)
3. #19851 - OOM issue in 0.4.17
4. #18193 - Cloud glm-5.3 endless reasoning (closed)
5. #20021 - Context-window lookup fails for :latest:local
6. #19918 - 0.40.18 regression with JSON schema
7. #19976 - HF pull with substring match issue
8. #7125 - OpenAI max_completion_tokens support (feature request)
9. #19819 - MLX Inkling 2 prefix cache eviction
10. #19957 - GPU workload coordination question
11. #19949 - AutoTrust decision models ignore criteria text
12. #19804 - Cloud beam tool_calls regression
13. #20004 - MLX Gemma 4 first response latency
14. #20007 - Modelfile serialization (closed)
15. #20020 - CLI speech CRLF issue
16. #19962 - MLX runner over-evicts history
17. #20003 - Gemma 4 attention normalization copy
18. #19975 - Qwen3-Coder/OLMo3 system message drop
19. #20030 - ollama push retry issue
20. #20028 - MLX /api/embed UTF-8 truncation


21. #20022 - Gemma 4 tool call parentheses issue
22. #20018 - ollama launch openclaw JSON5 issue
23. #20006 - Request priority feature
24. #20005 - OpenAI compat wrong-typed messages
25. #19996 - ollama ps under-reports size
26. #19997 - phi4-mini malformed JSON
27. #19995 - MLX Inkling 2 synchronization

**Pull Requests**: 32 total, let me identify the most significant ones:
1. #20031 - mlxrunner: preserve token IDs when truncating text embeddings
2. #20027 - server: limit embedding batch concurrency
3. #20029 - README: add Trek to community integrations
4. #20026 - cmd: detect CRLF paragraph breaks in speech streaming
5. #19909 - inkling2: CUDA backend (NVFP4 activation, tensor-core experts)
6. #20025 - model/parsers: handle parenthesized gemma4 tool call arguments
7. #20023 - mlxrunner: retain recurrent checkpoints on the live prefix
8. #19964 - mlxrunner: exclude persistent cache growth
9. #20013 - llm: report zero fallback VRAM for CPU-only runners
10. #12962 - llm: support video input through llama-server
11. #19769 - mlxrunner: batch drafting proposals and recurrent replay
12. #20019 - cmd/launch: leave openclaw config untouched
13. #20017 - README: add Desktop LLM Helper
14. #20016 - mlx: batch inference optimizations
15. #20015 - app: remove Claude and ChatGPT switches from macOS menu bar
16. #20014 - server: regression test cloud passthrough for beam tool chat
17. #19968 - mlxrunner/model/autotrustdecision: include noul and score criteria
18. #20012 - mlxrunner: keep a chat's restore points (CLOSED)
19. #20010 - security(ui): bump seroval to 1.6.11 (CLOSED - security fix)
20. #19963 - app/ui: label Claude Desktop as Claude

The most critical issues to address are the Mac restart bug with 28 comments and the Windows RTX 5090 runner disconnects with 16 comments, which represent the highest community engagement. I should prioritize these alongside the open pull requests that fix embedding concurrency, CUDA backend support, and the various model-specific improvements for Gemma 4 and MLX runners.

The security patch in #20010 is already closed, and the MLX runner checkpoint retention work in #20012 is also resolved. The CUDA backend for Inkling 2 Mini appears to be the most substantial new feature in development. The MLX runner's cache management needs attention—issues with checkpoint retention and history eviction are being addressed across multiple PRs. CPU-only VRAM reporting requires a fix, and there's work on batching for embedding concurrency and handling Gemma 4's tool call formats correctly. Video input support and batched inference for Inkling are also in progress.

On the stability side, version 0.40.18 introduced regressions with JSON schema handling in ROCm environments and model loading on Mac systems. Windows users face runner disconnects during tool operations on newer GPU hardware, while memory constraints are affecting MLX runner performance with long conversations. Some models are also dropping system messages silently.

The API layer has an issue with malformed JSON output from phi4-mini during multi-turn tool conversations, and there are problems with size reporting on Windows plus embedding truncation errors when handling UTF-8. Recent security patches have addressed vulnerabilities in the seroval library. For developers, the 0.40.18 update introduces JSON schema regressions worth monitoring, and the OpenAI compatibility endpoint needs max_completion_tokens support. MLX-based applications should be aware of the cache eviction issues and related fixes, while Windows users with newer GPU hardware should watch the tool calling stability concerns.
</think>


# Ollama Digest — 2026-11-30

## 1. Today's Highlights

Ollama maintainers are advancing the **Inkling 2 Mini CUDA backend** (PR #19909), bringing NVFP4 activation and tensor-core expert routing to NVIDIA GPUs—a significant expansion beyond the existing Metal path. Simultaneously, the **MLX runner** is receiving multiple targeted fixes: cache eviction regression (PR #20023, #19964), Gemma 4 tool-call parsing (PR #20025), and embedding truncation correctness (PR #20031). A **security patch** for two critical CVEs in the `seroval` dependency (CVE-2026-104846, CVE-2026-59940) landed in PR #20010.

## 2. Releases & Breaking Changes

No new releases in the last 24 hours.

| Item | Details | Link |
|------|---------|------|
| **Security patch** | `seroval` bumped to 1.6.11 to resolve CVE-2026-104846 and CVE-2026-59940 in `app/ui/app` | [PR #20010](https://github.com/ollama/ollama/pull/20010) |
| **Regression** | v0.40.18 introduces JSON schema failures mid-load on Windows/ROCm (HTTP 200 + empty body) | [Issue #19918](https://github.com/ollama/ollama/issues/19918) |

## 3. New Model & Hardware Support

| Feature | Status | Details | Link |
|---------|--------|---------|------|
| **Inkling 2 Mini CUDA backend** | In progress | NVFP4 activation (4-over-6), SM120/121 CUDA kernels, MXFP8 expert gathers via BF16 tensor cores (qmm_sm80) | [PR #19909](https://github.com/ollama/ollama/pull/19909) |
| **Video input** | In progress | Native `videos` field in API, OpenAI-compatible `video_url` input, desktop attachments via llama-server | [PR #12962](https://github.com/ollama/ollama/pull/12962) |
| **OpenAI `max_completion_tokens`** | Feature request | Align with API deprecation of `max_tokens` in chat completions | [Issue #7125](https://github.com/ollama/ollama/issues/7125) |

## 4. Performance & Optimization

| Area | Change | Impact | Link |
|------|--------|--------|------|
| **MLX cache eviction** | Restore-point retention on live prefix | Fixes 8,191 → 19,493 cached-token plateau for long conversations | [PR #20023](https://github.com/ollama/ollama/pull/20023) |
| **MLX batch drafting** | Batched proposal/replay for DFlash2, MTP, DSpark | Shares draft forwards and vocabulary projections across concurrent requests | [PR #19769](https://github.com/ollama/ollama/pull/19769) |
| **MLX Inkling target verification** | Reuse expert route metadata across output tiles | Faster Metal inference for Inkling 2 Mini | [PR #20016](https://github.com/ollama/ollama/pull/20016) |
| **MLX Inkling attention prologue** | Reduced threadgroup synchronization | Fewer barriers (5 → 1 on query-only heads; 9 → 5 on K/V heads) | [PR #19995](https://github.com/ollama/ollama/pull/19995) |
| **Gemma 4 attention** | Normalize before transpose to avoid contiguous buffer materialization | Eliminates layout copy in MLX runner | [PR #20003](https://github.com/ollama/ollama/pull/20003) |
| **Gemma 4 first-token latency** | Speculative decoding path with target-model first token | Faster TTFT on warm Gemma 4 MTP chat | [Issue #20004](https://github.com/ollama/ollama/issues/20004) |
| **Embedding batch concurrency** | Limit concurrent items to llama-server slot count | Prevents tokenization connections from bypassing the semaphore | [PR #20027](https://github.com/ollama/ollama/pull/20027) |

## 5. Stability & Regressions

Ranked by user impact:

| Severity | Issue | Status | Link |
|----------|-------|--------|------|
| **High** | Mac: "Restart to update" fails for non-admin users (28 comments) | Open | [Issue #11972](https://github.com/ollama/ollama/issues/11972) |
| **High** | Windows RTX 5090: Runner disconnects during tool calling, HTTP 500 `/tokenize` | Open | [Issue #19439](https://github.com/ollama/ollama/issues/19439) |
| **Medium** | v0.40.18 ROCm: JSON schema requests fail mid-load with empty body (HTTP 200) | Open | [Issue #19918](https://github.com/ollama/ollama/issues/19918) |
| **Medium** | MLX: Prefix cache fully evicted past ~64k tokens on Inkling 2 (regression) | Open | [Issue #19819](https://github.com/ollama/ollama/issues/19819) |
| **Medium** | MLX: History truncated to 8,191 tokens despite ~17 GiB free RAM | Fix PRs open | [Issue #19962](https://github.com/ollama/ollama/issues/19962) |
| **Medium** | Cloud `beam`: Tool calls missing in requests with tools array | Regression test PR | [Issue #19804](https://github.com/ollama/ollama/issues/19804), [PR #20014](https://github.com/ollama/ollama/pull/20014) |
| **Medium** | Qwen3-Coder / OLMo3: Later system messages silently dropped | Open | [Issue #19975](https://github.com/ollama/ollama/issues/19975) |
| **Low** | phi4-mini: Malformed JSON in multi-turn `tool_calls` history | Open | [Issue #19997](https://github.com/ollama/ollama/issues/19997) |
| **Low** | Windows: `ollama ps` under-reports model size and shows 100% GPU when spilling to RAM | Fix PR open | [Issue #19996](https://github.com/ollama/ollama/issues/19996) |
| **Low** | MLX: Embedding vectors change when truncation splits UTF-8 character | Fix PR open | [Issue #20028](https://github.com/ollama/ollama/issues/20028), [PR #20031](https://github.com/ollama/ollama/pull/20031) |

## 6. What This Means for Application Developers

1. **Upgrade immediately if on macOS**: The v0.40.18 update introduced a JSON schema regression on Windows/ROCm; macOS users should verify their workloads before auto-update if they rely on structured output.

2. **Tool-calling reliability on Windows RTX 50-series**: If you are running Ollama on Windows with newer NVIDIA hardware and your agents use function calling, monitor for intermittent HTTP 500 errors. A fix has not yet landed.

3. **MLX runner cache behavior**: Long conversation sessions on Apple Silicon may be re-tokenizing more context than expected. PRs #20023 and #19964 are pending; if you need a workaround now, consider breaking sessions into shorter turns.

4. **Cloud API `beam` model**: If you are using the hosted `beam` model with tools, expect empty `tool_calls` until the regression test (PR #20014) lands and the underlying issue is fixed.

5. **Embedding truncation**: If your pipeline relies on `/api/embed` with `truncate:true` on multi-byte text via MLX, hold off on v0.40.18 until PR #20031 merges.

6. **CLI speech streaming**: If piping Windows-generated text to `ollama speech`, the current release buffers paragraphs until EOF; PR #20026 fixes this.

7. **Community integrations**: Trek (cross-platform coding agent runner) and Desktop LLM Helper (Windows hotkey overlay) are newly listed integrations in PRs #20029 and #20017 respectively.

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

<think>Let me analyze the GitHub data for LiteLLM and generate a structured digest for 2026-11-30.

Key observations:

**Releases**: No releases in the last 24h

**Top Issues by Comment Count**:
1. #53716 - Azure AI models context window limit bug (11 comments)
2. #20727 - Gemini (vertex_ai) pass-through stopped working with v1.81.3 (9 comments)
3. #23451 - Can't login despite setting password (9 comments) - CLOSED
4. #25563 - Feature Request: per-model SOCKS5/outbound proxy settings (6 comments)
5. #26771 - pg-vector vector store support issue (6 comments) - CLOSED
6. #27492 - use_chat_completions_api drops content when provider returns reasoning_content (6 comments) - CLOSED
7. #20870 - Fallbacks on STREAMING don't work with Pydantic-AI when Gemini throws 429 (5 comments) - CLOSED
8. #38270 - /v1/responses leaks Gemini thought signatures and foreign function-call IDs (5 comments)
9. #46470 - gemini-4-argon supports_prompt_caching issue (4 comments)
10. #36929 - Gemini reasoning/thinking content leaks into output_text for /responses (4 comments)

**Notable PRs**:
- #55138 - fix(caching): pass cache_params.namespace to the RedisCache
- #54742 - chore(cost-map): update model registry and fix Databricks priority image rates
- #55112 - fix(bedrock_mantle): cap tool schema maxLength at 10000
- #54815 - fix(mcp): propagate managed oauth reauthentication
- #54014 - feat(mcp): include each server's server_id in /v1/mcp/registry.json


- #51839 - Add image_guard callback: trim oversized image payloads before vLLM
- #50152 - feat(skills)!: add portable version history - CLOSED
- #53221 - feat(lens): add hierarchy workspace switchers
- #42737 - fix(router): skip model-info discovery when token limits already configured
- #53626 - feat(mcp): bound buffered event notifications
- #54964 - feat(gateway): serve /v1/messages deployments that set model_info.mode to chat or completion - CLOSED
- #55077 - feat(gateway): serve base_model and chat or completion mode deployments natively

I'm seeing several interesting developments in the LiteLLM ecosystem. The image_guard callback for trimming oversized payloads before vLLM looks promising for performance optimization. The MCP features, particularly around buffered event notifications and server ID inclusion in registry, suggest continued investment in the Model Context Protocol integration. The gateway improvements for serving different deployment modes indicate growing flexibility in model handling.

The A2A integration work seems particularly noteworthy, with multiple PRs addressing agent-to-agent communication nuances. The authentication and security-related fixes, like OAuth reauthentication propagation and the push URL validation, demonstrate a thoughtful approach to robust system design.

The MCP event handling improvements show a mature understanding of distributed system challenges, with bounded callbacks and cursor management. The image payload trimming feature suggests practical optimization for large-scale model deployments.

The Prometheus metrics integration through the Rust crate indicates a strategic move towards more efficient monitoring and observability, which could significantly improve system introspection capabilities.
</think>


# LiteLLM Digest — 2026-11-30

## 1. Today's Highlights

A critical bug has surfaced where **Azure AI models exceed context window limits** when routed through LiteLLM Proxy with OpenWebUI (#53716, 11 comments), indicating a parameter translation gap in the `llm translation` layer. Meanwhile, the MCP subsystem continues to receive significant investment—three PRs landed to improve OAuth reauthentication propagation, event cursor binding, and callback timeout handling. The Rust gateway is gaining momentum with native pricing logic that now routes uncostable calls to Python, plus Prometheus metrics integration via the Rust crate.

## 2. Releases & Breaking Changes

- **No new releases** in the last 24 hours.
- **Migration note (potential breakage):** Proxy version **1.111.0** is incompatible with **Prisma 0.15.0** due to a missing module import (`prisma.builder`), blocking startup when a database is configured (#54951, 3 comments). A backport of #54416 to the 1.111.x branch is requested. **If you run `pip install` on a fresh environment, hold at 1.110.3 or patch manually.**

## 3. New Model & Hardware Support

- **Cost map updates** — PR #54742 refreshes the model registry across Azure AI Foundry, Cloudflare, Databricks, Fireworks, Groq, Voyage, Together, Perplexity, Nebius, Vertex, Bedrock, Mistral, OpenAI, Qwen, and ai&. Notably includes Databricks priority image rates correction and Mistral 4 cache token pricing (10% of normal input cost per the Azure announcement).
- **Bedrock Mantle schema cap** — PR #55112 limits `maxLength` in tool/structured-output schemas to 10,000 tokens, as Bedrock Mantle now rejects larger values. This directly affects MCP and editor tool schemas forwarded to Bedrock deployments.
- **Claude Code tool references** — Issue #36540 (2 comments, 5 👍) flags that `/v1/responses` transform drops `tool_result` blocks containing `tool_reference`, breaking Claude Code's tool search on OpenAI Responses-path models.

## 4. Performance & Optimization

| PR | Area | Description |
|----|------|-------------|
| [#55138](https://github.com/BerriAI/litellm/pull/55138) | Caching | `cache_params.namespace` now correctly passed to `RedisCache` for native stores; upgrades from v1.110.0+ split counters once. |
| [#42737](https://github.com/BerriAI/litellm/pull/42737) | Router | Skips `/v1/models` discovery polling when token limits are already configured, avoiding cold-starts and billing on scale-to-zero GPU backends. |
| [#51839](https://github.com/BerriAI/litellm/pull/51839) | Callbacks | New `image_guard` callback proactively trims oversized image payloads before hitting vLLM-backed multimodal deployments (production-tested at ShanghaiTech GenAI platform). |
| [#55077](https://github.com/BerriAI/litellm/pull/55077) | Gateway | Unpricable calls now routed to Python for all callers (previously only those with a budget); enables accurate spend tracking. |
| [#55118](https://github.com/BerriAI/litellm/pull/55118) | Observability | Python proxy metrics now recorded through the Rust crate for Prometheus export. |
| [#54891](https://github.com/BerriAI/litellm/pull/54891) | CI | Rust test job timeout extended from 30 to 45 minutes to prevent premature cancellation. |

## 5. Stability & Regressions

**High severity:**
- [#53716](https://github.com/BerriAI/litellm/issues/53716) — Azure AI models throw `ContextWindowExceededError` through OpenWebUI despite default parameters. LLM translation layer likely setting conflicting context limits. No fix PR yet.
- [#20727](https://github.com/BerriAI/litellm/issues/20727) — Gemini `vertex_ai` pass-through regressed in v1.81.3 (working in v1.81.0); fallbacks are used incorrectly. Persists since February, updated Nov 30.

**Medium severity:**
- [#38270](https://github.com/BerriAI/litellm/issues/38270) — `/v1/responses` leaks Gemini thought signatures and foreign function-call IDs to non-Gemini providers across multi-step tool-calling workflows.
- [#36929](https://github.com/BerriAI/litellm/issues/36929) — Gemini reasoning/thinking content leaks into `output_text` for `/responses` with `reasoning.effort=medium|high`, breaking strict `json_schema` enforcement.
- [#38926](https://github.com/BerriAI/litellm/issues/38926) — `stream_options.include_usage=true` collapses streamed tool-call arguments into an end-of-stream burst, altering client-visible chunk granularity.

**Lower severity (with fixes in progress):**
- [#55121](https://github.com/BerriAI/litellm/pull/55121) — Fixed MCP catalog pagination to no longer key on client IP, resolving issues with load-balancer scenarios.
- [#55123](https://github.com/BerriAI/litellm/pull/55123) — Fixed MCP OAuth to retain `offline_access` scope during authorization.
- [#54815](https://github.com/BerriAI/litellm/pull/54815) — MCP OAuth reauthentication now propagates to HTTP response as standard 401.

**Recently closed (verified fixes):**
- [#23451](https://github.com/BerriAI/litellm/issues/23451) — UI login failure despite correct password set → **CLOSED**.
- [#27492](https://github.com/BerriAI/litellm/issues/27492) — `use_chat_completions_api: true` dropped `content` on `reasoning_content` → **CLOSED**.
- [#54964](https://github.com/BerriAI/litellm/pull/54964) — Gateway now serves `/v1/messages` deployments with `model_info.mode=chat/completion` → **MERGED**.

## 6. What This Means for Application Developers

1. **If you run a database-backed proxy:** Pin to v1.110.3 or watch for the Prisma 0.15 backport before upgrading. A `pip install --upgrade` right now will leave you with a non-starting proxy.

2. **If you use Bedrock Mantle with complex tool schemas:** Apply the schema cap workaround in #55112 (set `maxLength ≤ 10000`) until the fix is merged, or your tool calls will error silently.

3. **If you use MCP servers behind a load balancer:** The pagination cursor fix in [#55121](https://github.com/BerriAI/litellm/pull/55121) removes the client-IP dependency—upgrade when available to avoid cursor mismatches.

4. **If you rely on `/v1/responses` across providers:** The thought-signature leak (#38270) and `json_schema` bleed (#36929) mean responses from Gemini may carry non-standard fields that downstream code or validators will reject. Consider explicit field stripping until patched.

5. **If you run vLLM multimodal deployments:** The new `image_guard` callback (#51839) can trim oversized payloads before they hit your GPU workers, reducing OOM risk on misconfigured requests.

6. **If you need per-model egress routing:** The feature request for SOCKS5/outbound proxy per model (#25563, 8 👍) remains open. Today's workaround is global `HTTP_PROXY`/`HTTPS_PROXY` at the process level.

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

<think>Let me analyze the GitHub data for the Unsloth project and generate a structured digest for 2026-11-30.

Key observations:
1. No releases in the last 24h
2. 12 issues total, 5 closed, 7 open
3. 172 PRs total, showing top 20 by comment count

Let me categorize the data:

**Releases & Breaking Changes:**
- No releases in last 24h

**New Model & Hardware Support:**
- PR #20357: Add opt-in Ascend graph decoding for Qwen3 token generation
- Issue #20307: MiniMax-H3-Image GGUF labeled incorrectly but works on Apple Silicon

**Performance & Optimization:**
- PR #20345: Studio H3 video cold start -17.9% on L4 (text encoder caching)
- PR #20348: Optimizer state offload with zero-copy (UNSLOTH_OFFLOAD_OPTIMIZER_STATE_ZERO_COPY)
- PR #20346: TP/EP MoE sorted accumulate for repeatability
- PR #20340: FSDP2 float32 decoder all-gather as float16 (-23% s/step on Qwen3-1.7B, -12% on 0.6B)
- PR #20355: bnb stand-in MatMul4Bit fix for non-reentrant checkpointing
- PR #20347: qat_distill opt-in candidate_k for KD

**Stability & Regressions:**
- Issue #20277: nvfp4 tensor requires weight scale error (regression from v0.1.919-beta to v0.1.925-beta)
- Issue #20305: Context Length Compaction bug can lose whole conversation
- Issue #19590: Offscreen start bug
- Issue #20045: MLX model picker loads FP16 checkpoint with 4-bit runtime quantization


- Issue #20349: Studio RAG indexes PowerPoint chart dates as serial numbers

**What This Means for Application Developers:**
The optimization work is substantial—FSDP2 improvements deliver meaningful throughput gains, optimizer offload addresses memory constraints, and the Ascend integration expands hardware compatibility. The nvfp4 regression is concerning and needs attention. Studio enhancements like timezone support and nested sidebar sections improve usability, while the new Qwen3 decoding capability opens up additional model deployment options.
</think>


# Unsloth Digest — 2026-11-30

## 1. Today's Highlights

Unsloth shipped significant performance work in the training stack, including a major FSDP2 improvement for float16 GPUs and a zero-copy optimizer offload path. On the Studio side, UI polish and RAG fixes dominate, while a regression in the nvfp4 GGUF loader (introduced in v0.1.925-beta) is actively reported. No new releases landed today.

---

## 2. Releases & Breaking Changes

No new releases published in the last 24 hours.

**Migration Note:** Users of `nvfp4` GGUF models should be aware of a regression (see Section 5). If affected, downgrading to v0.1.919-beta restores functionality until a fix is available.

---

## 3. New Model & Hardware Support

| Item | Description | Link |
|------|-------------|------|
| **Ascend Graph Decoding for Qwen3** | New opt-in `generate_tokens` entry point for Qwen3-1.7B with frozen W8A16 base and FP32 Q/K/V/O LoRA on Ascend NPUs. 28 layers, 16 query heads configured. | [#20357](https://github.com/unslothai/unsloth/pull/20357) |
| **MiniMax-H3-Image GGUF on Apple Silicon** | Bug report: the Images catalog incorrectly marks MiniMax-H3-Image GGUF as unsupported, but it loads and generates successfully on Apple Silicon. Likely a catalog metadata issue rather than a runtime problem. | [#20307](https://github.com/unslothai/unsloth/issues/20307) |

---

## 4. Performance & Optimization

| PR | Change | Quantified Impact |
|----|--------|-------------------|
| [#20340](https://github.com/unslothai/unsloth/pull/20340) | FSDP2: all-gather float32 decoder Linear shards as float16 under float16 autocast | **−23% s/step on Qwen3-1.7B, −12% on Qwen3-0.6B** (Kaggle 2× T4), bitwise unchanged |
| [#20345](https://github.com/unslothai/unsloth/pull/20345) | Studio H3 video: prefetch text encoder into page cache during int8 GEMM race | **−17.9% cold-start time on L4** (308s → ~253s end-to-end) |
| [#20348](https://github.com/unslothai/unsloth/pull/20348) | Optimizer state offload: opt-in zero-copy step over pinned host state (`UNSLOTH_OFFLOAD_OPTIMIZER_STATE_ZERO_COPY=1`) | Reduces peak pinned memory by staging only the largest single weight chunk per ring entry |
| [#20346](https://github.com/unslothai/unsloth/pull/20346) | TP/EP MoE: sorted accumulate for per-token expert combine | Restores bit-exact repeatability across TP=2, EP=2 runs on Inkling-2-Mini 2× T4 |
| [#20355](https://github.com/unslothai/unsloth/pull/20355) | bitsandbytes stand-in `MatMul4Bit`: take `dX` from recomputed weight under non-reentrant checkpointing | Fixes gradient correctness bug matching upstream bitsandbytes fix in unsloth-zoo#3028 |
| [#20347](https://github.com/unslothai/unsloth/pull/20347) | QAT distillation: opt-in `candidate_k` — KD over each token's teacher top-K token ids | Enables more focused knowledge distillation when combined with unsloth-zoo#3027 |

---

## 5. Stability & Regressions

| Severity | Issue | Description | Status |
|----------|-------|-------------|--------|
| **🔴 High** | [#20277](https://github.com/unslothai/unsloth/issues/20277) | nvfp4 GGUF tensor loading regression: `blk.0.attn_qkv.weight` of type `nvfp4` requires a weight scale but `blk.0.attn_qkv.scale` is missing. Introduced in v0.1.925-beta; works on v0.1.919-beta. | Open, no fix PR yet |
| **🔴 High** | [#20305](https://github.com/unslothai/unsloth/issues/20305) | Context Length Compaction bug on very long message turns can lose the entire conversation history in Studio. | Open |
| **🟡 Medium** | [#20045](https://github.com/unslothai/unsloth/issues/20045) | Studio MLX model picker loads a local unquantized FP16 checkpoint but applies 4-bit runtime quantization, causing a mismatch. | Closed |
| **🟡 Medium** | [#19590](https://github.com/unslothai/unsloth/issues/19590) | Offscreen start: Studio window launches off-screen on desktop application. | Closed |
| **🟡 Medium** | [#20349](https://github.com/unslothai/unsloth/issues/20349) | Studio RAG indexes PowerPoint chart dates as serial numbers instead of human-readable dates. Fix PR [#20350](https://github.com/unslothai/unsloth/pull/20350) already merged. | Closed (fix in-flight) |
| **🟢 Low** | [#20155](https://github.com/unslothai/unsloth/issues/20155) | Native chat image swap is unreachable from Studio UI when no image model is loaded (`UNSLOTH_CHAT_IMAGE_SWAP=1` ignored). | Open |
| **🟢 Low** | [#20307](https://github.com/unslothai/unsloth/issues/20307) | MiniMax-H3-Image GGUF catalog mislabeling (see Section 3). | Open |

---

## 6. What This Means for Application Developers

**Training Infrastructure:**
- The FSDP2 float16 optimization ([#20340](https://github.com/unslothai/unsloth/pull/20340)) is a meaningful step-time reduction for anyone running full fine-tuning on T4/V100 fleets. If you are using `UNSLOTH_PARALLEL=tp=2`, ensure you pull the latest — runs are now also deterministic.
- The zero-copy optimizer offload ([#20348](https://github.com/unslothai/unsloth/pull/20348)) reduces pinned host memory pressure. Enable via `UNSLOTH_OFFLOAD_OPTIMIZER_STATE_ZERO_COPY=1` to test on memory-constrained setups.
- The `MatMul4Bit` gradient fix ([#20355](https://github.com/unslothai/unsloth/pull/20355)) matters if you are using Unsloth without a working bitsandbytes installation — gradient correctness in checkpointed training paths was affected.

**nvfp4 Users — Action Required:**
If you are serving nvfp4 GGUF models, the current stable (v0.1.925-beta) has a breaking regression. Revert to v0.1.919-beta or watch for a hotfix.

**Studio / Application Layer:**
- The timezone timestamp feature ([#20284](https://github.com/unslothai/unsloth/issues/20284), [#20352](https://github.com/unslothai/unsloth/pull/20352)) improves auditability of long-running chat sessions — useful for agentic workflows where a single turn spans hours.
- The nested sidebar sections feature ([#19481](https://github.com/unslothai/unsloth/pull/19481), [#20356](https://github.com/unslothai/unsloth/pull/20356)) improves multi-project organization for users managing many concurrent fine-tuning or inference sessions.
- The PowerPoint RAG date parsing fix ([#20350](https://github.com/unslothai/unsloth/pull/20350)) resolves incorrect indexing when your documents contain Excel-originated charts — expected in enterprise slide decks.

**Hardware Diversification:**
- Ascend NPU support for Qwen3 ([#20357](https://github.com/unslothai/unsloth/pull/20357)) signals continued expansion beyond NVIDIA backends. Teams evaluating Ascend hardware for inference can begin testing with the opt-in path.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/kouweizhu/agents-radar).*
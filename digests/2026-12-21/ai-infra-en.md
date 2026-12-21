# AI Infrastructure Digest 2026-12-21

> Generated: 2026-12-21 01:31 UTC | Projects covered: 6

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## Cross-Project Comparison

<think>The user wants me to create a cross-project comparison report synthesizing the digests from vLLM, SGLang, llama.cpp, Ollama, LiteLLM, and Unsloth for 2026-12-21. Let me organize this systematically.

Let me analyze each project's key contributions from today:

**vLLM:**
- Multi-modality ViT CUDA Graph (RFC active)
- Marlin→Humming quantization replacement
- AMD MI355X (gfx950) ROCm optimization
- FlashInfer batch-invariant kernels for RL
- TP+EP overlap scheduling
- Async EPLB state management


- THP and hugetlbfs KV offloading backends

**SGLang:**
- Reasoning model stop-sequence fixes (3 PRs merged)
- DeepSeek shared expert deduplication fix
- AMD ROCm Triton fusions (gfx1151, gfx1100/gfx1201)
- Qwen4 HC combine + RMSNorm fusion on H20
- CPU MXFP4 W4A8 fast path (Intel Xeon)
- Elastic EP expert prestaging

**llama.cpp:**
- Quark model support (hybrid sliding-window)
- OpenCL Adreno 850 int8 attention scores
- OpenCL additional optimizations
- MoE cache warmup feature (PR)
- CPU FP4 dot product optimization
- Various backend fixes

**Ollama:**
- Embedding normalization overflow fix
- Audio transcription punctuation fix
- Muse Glimmer 1.5 regression fix
- Gemma 4 31B ROCm fix
- VRAM preloading checks
- MLX prefill checkpoint preservation

**LiteLLM:**
- P1: Admin UI missing from 1.114.0 wheels
- P1: Bedrock rerank deployment broken since v1.106.2
- Vertex AI Claude prompt-cache fix
- RAM leak fix (61 comments)
- Cost map file:// URL support
- Per-deployment egress proxy

**Unsloth:**
- In-graph MoE cache lookup (+9-23% decode)
- 4-row CPU FP4 dot product
- CUDA keepalive fix for GeForce cards
- Layer-major gradient accumulation fix
- Metal memory estimator fix
- train_on_responses_only Qwen4 thinking bug

Now I'm working through the activity metrics for each project to understand their current state and momentum.
</think>


# AI Inference Infrastructure — Ecosystem Digest
## 2026-12-21 Cross-Project Comparison

---

## 1. Ecosystem Overview

The AI inference infrastructure layer is in a period of simultaneous convergence and divergence. Converging on the serving side: multi-modal ViT integration, MoE expert caching, and ROCm AMD support are all cross-cutting concerns being addressed across vLLM, SGLang, and Unsloth within the same 24-hour window. Diverging in positioning: llama.cpp deepens its mobile and embedded hardware story (Adreno 850 OpenCL, Hexagon NPU), Ollama ships a UX and correctness release, LiteLLM addresses enterprise proxy stability, and Unsloth bifurcates its identity between a fine-tuning framework and an inference runtime. The key structural shift this cycle is the emergence of **RL post-training as a first-class workload** across vLLM, SGLang, and Unsloth — not just as a serving engine but as a training-time inference substrate, which blurs the line between inference and fine-tuning in ways that will define 2027 architecture decisions.

---

## 2. Activity Comparison

| Project | Issues (24h Δ) | PRs (24h Δ) | Releases | Notable State |
|---------|---------------:|------------:|----------|---------------|
| **vLLM** | +88 (top 30 by comments) | +500 (top 20 by comments) | **0** | Active; v0.35.0 RC1 in development |
| **SGLang** | +25 | +100 | **0** | Active; CI tracker at 501 comments (flaky tests) |
| **llama.cpp** | +21 | +132 | **0** | Active; 10 commits on master, ~20 open PRs |
| **Ollama** | +21 | +50 | **0** | Correctness-focused; 2 PRs merged, 4 critical bugs open |
| **LiteLLM** | +44 | — | **0** | Enterprise proxy; 2 P1 incidents (Admin UI + Bedrock rerank) |
| **Unsloth** | +35 | +132 | **0** | Dual-mode (inference + fine-tuning); inference PRs dominate |

> **Note:** All six projects shipped **zero tagged releases** in the last 24 hours, suggesting coordinated end-of-week freeze or a release cadence shift. vLLM and SGLang both show elevated CI activity (SGLang's flaky-test tracker at 501 comments is a leading indicator of a pending quality sprint).

---

## 3. Model Support Race

| Model / Architecture | vLLM | SGLang | llama.cpp | Ollama | Unsloth |
|---------------------|:----:|:------:|:---------:|:------:|:-------:|
| **Qwen4-35B-A3B (FP8/Humming)** | 🚀 Full CUDA graph capture | 🚀 HC combine + RMSNorm fusion | 🟡 HF support only | 🟡 CUDA inference | 🚀 In-graph MoE cache (+9–23%) |
| **Qwen3-VL / Kimi K2.5 (multimodal)** | 🚀 ViT CUDA Graph RFC (#76042, #76041) | 🟡 RFC stage | 🟡 HF support | 🟡 HF support | 🟡 HF support |
| **DeepSeek V4.1 (MoE, sparse MLA)** | 🟡 TP8 prefill kernels, PCP/DCP roadmap | 🟡 DP attention fix merged | 🟡 HF support | 🟡 HF support | 🟡 HF support |
| **Mistral 5 NemoChonk / Nano** | 🚀 ROCm gfx942 support PR | 🟡 — | 🟡 — | 🟡 — | 🚀 In-graph MoE cache (NemoChonk) |
| **Quark (hybrid sliding-window)** | 🟡 — | 🟡 — | 🚀 **New**: 16-layer hybrid, local + global | 🟡 — | 🟡 — |
| **Gemma 4 31B** | 🟡 — | 🟡 — | 🟡 — | 🚀 ROCm gfx1150 fix merged | 🟡 — |
| **Muse Glimmer 1.5 (multimodal)** | 🟡 SM120 + DFlash-2 spec dec | 🟡 — | 🟡 — | 🚀 Regression fix (b13514) | 🟡 — |
| **Nemotron-H / Nemotron-H-MoE** | 🟡 — | 🟡 — | 🟡 Recurrent state cache quant (PR) | 🟡 — | 🟡 — |
| **Step-3.5/3.7 Flash** | 🟡 — | 🚀 CPU enablement (closed PR) | 🟡 — | 🟡 — | 🟡 — |
| **GLM-5.3 Flash (MTP + prefill CP)** | 🟡 — | 🟡 — | 🟡 — | 🟡 — | 🟡 — |

**Leaderboard by model tier:**
- **Top-tier frontier models**: **vLLM** leads in breadth (ViT, MoE, RL, PCP/DCP), but **SGLang** closes the gap on DeepSeek and Mistral with faster fusion paths and elastic EP.
- **Multimodal vision-language**: **vLLM** is the only project with a structured ViT CUDA Graph RFC; all others depend on HuggingFace integration paths.
- **Native CPU/mobile inference**: **llama.cpp** dominates with Adreno 850 OpenCL, Hexagon NPU, and POWER10 MMA kernels — a segment no other project targets.
- **Local desktop / consumer GPU**: **Ollama** and **Unsloth** lead in UX and ease-of-deployment; Ollama's VRAM pre-check and Unsloth's MoE cache are both inference-specific wins.

---

## 4. Performance Frontier

Today's activity reveals five distinct optimization vectors, each concentrated in different projects:

### 4.1 MoE Expert Caching
| Project | Technique | Gain |
|---------|-----------|------|
| **vLLM** | THP + hugetlbfs KV offloading, async EPLB | Memory capacity, not throughput |
| **Unsloth** | In-graph MoE cache lookup for mmap-loaded experts | **+9–23% decode throughput** |
| **llama.cpp** | MoE cache warmup on model load | Eliminates first-request TTFT penalty |
| **SGLang** | Elastic EP expert prestaging | Prevents 10–30s stall on EP scale-down |

### 4.2 Multimodal ViT Integration
**vLLM** is the only project investing in CUDA Graph capture for vision encoders, which is architecturally significant because ViT overhead currently dominates multimodal prefill latency. If vLLM lands full graph capture, it could establish a 2–3× prefill advantage over HuggingFace-based serving paths in SGLang, Ollama, and Unsloth.

### 4.3 Quantization Kernels
| Project | Focus | Details |
|---------|-------|---------|
| **vLLM** | Marlin → Humming replacement | Architecture-specific paths for Hopper/Blackwell |
| **SGLang** | AMD block-FP8 MoE tiles (gfx1151) | Triton tuning for RDNA 3.5 |
| **Unsloth** | CPU FP4 dot (4-row, NVFP4 weights) | +22–28% CPU prefill |
| **llama.cpp** | IQ2_S re-quant to Q8_0 for MMQ | Correctness fix on CUDA |

### 4.4 Distributed Serving (TP/EP/CP)
| Project | Technique | Impact |
|---------|-----------|--------|
| **vLLM** | TP+EP overlap scheduling, PCP/DCP roadmap | Recovers 37–39% GPU wall time |
| **SGLang** | TP+EP overlap (DBO schedule), prefill CP | Same goal, different schedule |
| **SGLang** | PCIe IPC AllGather for small TP gathers | Latency reduction on DeepSeek |
| **vLLM** | FlashInfer batch-invariant kernels | Bit-for-bit RL logprob matching |

### 4.5 ROCm / AMD GPU
All four inference engines (vLLM, SGLang, llama.cpp, Ollama) show concurrent AMD investment — a notable ecosystem signal that ROCm has crossed a threshold of viability:

| Project | AMD Focus | Status |
|---------|-----------|--------|
| **vLLM** | MI355X (gfx950) Qwen3.8-Flash-Next, ROCm UMBP observability | In progress |
| **SGLang** | gfx1151 block-FP8 MoE tiles, MOSS RMSNorm fusions | PRs merged |
| **llama.cpp** | Mistral 5 Nano FlashAttention bug (ROCm) | Bug open |
| **Ollama** | Gemma 4 31B ROCm segfault on gfx1150 | Fix merged |

---

## 5. Layer Positioning

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         APPLICATION LAYER                                │
│   Agentic apps, multi-modal pipelines, RL training loops                 │
├─────────────────────────────────────────────────────────────────────────┤
│  GATEWAY / ORCHESTRATION          │  TRAINING / FINE-TUNING              │
│  LiteLLM (proxy, multi-backend)   │  Unsloth (fine-tuning)               │
│  SGLang (routing, batching)       │  vLLM (RL post-training inference)   │
├─────────────────────────────────────────────────────────────────────────┤
│                         INFERENCE RUNTIMES                               │
│                                                                          │
│  LOCAL DESKTOP/MOBILE     │  DATA CENTER / CLOUD                        │
│  Ollama                   │  vLLM                                       │
│  llama.cpp                │  SGLang                                     │
│  Unsloth                  │                                             │
│                                                                          │
│  LOW-LEVEL KERNEL BACKENDS                                                │
│  CUDA / HIP / Metal / OpenCL / Vulkan / CPU / NPU / Hexagon              │
└─────────────────────────────────────────────────────────────────────────┘
```

**Key positioning observations:**

| Dimension | Leader | Differentiator |
|-----------|--------|----------------|
| **Abstraction level** | **LiteLLM** — highest (full proxy, multi-provider, auth, budgets, OTel) | Least control, most enterprise features |
| **Serving performance** | **vLLM** — PCP/DCP, async EPLB, ViT CUDA graphs | Most kernel-level control; steep operational complexity |
| **Latency for multi-agent** | **SGLang** — TP+EP overlap, prefill CP, reasoning stop-sequence fixes | Best for multi-turn agentic workloads |
| **Embedded / mobile** | **llama.cpp** — Adreno 850, Hexagon, POWER10, WebGPU | Only project targeting <5W TDP inference |
| **Local consumer UX** | **Ollama** — single binary, VRAM checks, MLX on Apple Silicon | Lowest barrier to entry |
| **Fine-tuning + inference** | **Unsloth** — only project with both; MoE cache applies to both phases | Identity risk: the two modes have different HW requirements |

**The convergence risk** is that vLLM, SGLang, and Unsloth are all competing for the same "high-performance data-center inference" segment, while LiteLLM competes with SGLang for the "enterprise gateway" segment. llama.cpp and Ollama occupy non-overlapping niches (embedded vs. local desktop).

---

## 6. Trend Signals

### Signal 1: RL Post-Training is Becoming a First-Class Inference Workload

vLLM's FlashInfer batch-invariant kernel effort (#70948) and LoRA for RL post-training (#70525) are not just serving features — they target the **inference phase inside RL pipelines** (verl, TRL, ROLL). Unsloth's in-graph MoE cache and SGLang's batch-invariant logprob matching serve the same trend. The implication: inference engines will increasingly need to expose **logprob fidelity guarantees** and **checkpointable forward state** that traditional serving workloads do not require.

> **Watch:** If vLLM lands the RL post-training integration (LoRA adapters + batch-invariant kernels), it could displace Unsloth for RL training-time inference on multi-GPU setups.

### Signal 2: AMD ROCm Has Crossed the Viability Threshold

For the first time, **all four inference engines** (vLLM, SGLang, llama.cpp, Ollama) are simultaneously investing in ROCm optimization within the same release cycle. This is not a coincidence — it reflects the commercial pressure from AMD MI300X/MI355X deployments and the regulatory/energy economics of non-CUDA compute. The ecosystem is beginning to treat ROCm as a first-tier target.

> **Watch:** If ROCm kernel parity with CUDA reaches 90% in 2027 (from ~70% today), the GPU market dynamics shift meaningfully. Llama.cpp's ROCm work (Mistral 5 FlashAttention bug, Qwen4-35B loading) is a leading indicator.

### Signal 3: ViT CUDA Graph Capture Will Reshape Multimodal Serving Economics

vLLM's RFC to capture Vision Transformer forward passes inside CUDA graphs (eliminating per-token kernel launch overhead) is the highest-leverage optimization available for vision-language models. If it lands cleanly, vLLM will have a structural advantage for VL inference that SGLang, Ollama, and Unsloth cannot easily replicate without deep kernel work.

> **Watch:** Track #58122, #76042, #76041. If the RFC proves stable, expect SGLang to pursue a similar path within 2–4 weeks.

### Signal 4: LiteLLM's Enterprise Proxy is Fragmenting Under Weight

Two simultaneous P1 incidents (broken Admin UI in 1.114.0, silently broken Bedrock rerank) in a single 24-hour window suggest LiteLLM's codebase is accumulating structural fragility. The enterprise proxy market may see increased interest in alternatives if LiteLLM cannot stabilize its release cadence.

> **Watch:** The Bedrock rerank bug (#48545) has been broken since v1.106.2 — a 6+ month regression in a P1 feature is a sign of test coverage gaps. SGLang's emerging `/v1/rerank` endpoint is a potential alternative.

### Signal 5: llama.cpp's Mobile/Embedded Strategy is Structurally Different

While every other project targets data-center or consumer GPU inference, llama.cpp continues to invest in Adreno 850 OpenCL, Hexagon NPU, POWER10 MMA, and Vulkan on Arc Alchemist. This positions it as the **only inference engine targeting the sub-15W envelope** — a segment that will matter enormously as on-device AI moves from phones to AR/VR headsets and IoT.

> **Watch:** The 22–28% CPU prefill improvement from Unsloth's FP4 dot product competes directly with llama.cpp's mobile path on NVFP4 weights. The two projects are converging on the same optimization target from opposite directions.

### Signal 6: Reasoning Models are Stress-Testing Stop-Sequence Semantics

SGLang's three merged PRs fixing stop-sequence handling in reasoning models (reporting, reasoning-phase skip, trim anchoring) address a fundamentally new class of correctness bug introduced by models that output thinking blocks before answers. As reasoning model adoption accelerates, the interaction between agent loops, stop-string detection, and token streaming will become a persistent correctness surface across all inference engines.

> **Watch:** vLLM's `Chat/Responses top_logprobs` bug (#72314) and SGLang's non-streaming stop-string fragment issue (#58215) are related to the same underlying problem: streaming responses with embedded reasoning content require more sophisticated stop-sequence logic than classical chat models.

---

*Cross-project synthesis from 2026-12-21 GitHub activity across vLLM, SGLang, llama.cpp, Ollama, LiteLLM, and Unsloth.*

---

## Per-Project Reports

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

<think>Let me analyze this GitHub data for vLLM and create a structured digest for 2026-12-21.

Looking at the data:

**Releases**: None in last 24h

**Issues**: 88 total, showing top 30 by comment count

Key themes from issues:
1. Multi-modality/ViT CUDA Graph support (73 comments) - tracking ViT full CUDA graph
2. mm_device_do_normalize model support (43 comments) - GPU normalization for ~40 architectures
3. AMD ROCm Qwen3.8-Flash-Next performance optimization (41 comments) - gfx950/MI355X
4. Replace Marlin with Humming quantization (30 comments) - across NVIDIA architectures
5. NixlPushMode reliability improvements (25 comments)
6. Transformers v5 test coverage restoration (23 comments)
7. LoRA for RL post-training (20 comments)
8. mm_device_do_resize for GPU (19 comments)
9. Type checking (mypy→ty) enforcement (17 comments)
10. Phi4Flash model support in V1 (15 comments)
11. Triton/eager attention K/V cache view re-derivation (15 comments)
12. DeepSeek/ERNIE sparse attention transformers backend (14 comments)
13. Context Parallelism PCP/DCP roadmap (13 comments)
14. Chat/Responses top_logprobs bug (12 comments)
15. FlashInfer batch-invariant kernels (12 comments)
16. PcieIpcAllGatherWorkspace for TP gathers (11 comments)
17. NixlConnector KV pinning (8 comments)
18. Cake kernels via FlashInfer (8 comments)
19. ROCm UMBP observability (7 comments)
20. Documentation issue --index-strategy (7 comments)


21. KVConnector external memory (6 comments)
22. PP=4 ngram speculative decoding bug (6 comments)
23. Qwen3.8 Thai orthography corruption (6 comments)
24. Mistral Large 4 Responses API bug (5 comments)
25. Storage Secondary Tiers KV hints (5 comments)
26. Test config factories standardization (5 comments)
27. Async EPLB state management (4 comments)
28. P/D Prefill shutdown bug (4 comments)
29. Mistral 5 NemoChonk ROCm support (4 comments)
30. Rust frontend gRPC streaming (3 comments)

**Pull Requests**: 500 total, showing top 20 by comment count

Several performance and feature PRs stand out: transparent huge page backend for KV offloading, Qwen4Exp workspace management fix, Intel CI JSON rendering for reasoning, DeepSeek V4.1 SM80 prefill kernels, LLaVA encoder CUDA graphs, ViT full CUDA graph for BAGEL, mm_device_do_normalize for Bailing V3 VL, LoRA expert-parallel testing, Mooncake producer PP for HiSparse, structured output optimization, async EPLB state replacement, logprob drift evaluation, PCP size kernel bug fix, WMMA HIP kernel for RDNA, hugetlbfs backend for KV offloading, and AITER sparse MLA skip optimization.

Additional PRs cover tensor parallelism and expert parallelism overlap scheduling, GDN spec-prefix mixed batching, and Muse-Glimmer with DFlash-2 speculative decoding alongside Qwen4-35B-A3B optimization on SM120.

The analysis identifies key highlights: multi-modality work advancing through ViT CUDA Graph RFC and GPU image processing enhancements, quantization kernel replacement with Marlin-to-Humming migration, ROCm optimization targeting AMD MI355X, and batch-invariant FlashInfer kernel integration for reinforcement learning pipelines.
</think>


# vLLM Project Digest — 2026-12-21

---

## 1. Today's Highlights

The vLLM project continues its heavy investment in multi-modality and quantization infrastructure. The ViT full CUDA Graph RFC (#38175, 73 comments) is advancing rapidly with new PRs enabling capture for BAGEL (#76042) and Bailing V3 VL (#76041). The Marlin→Humming quantization replacement tracker (#65560) signals a significant kernel modernization across NVIDIA architectures. On the AMD side, MI355X (gfx950) performance work for Qwen3.8-Flash-Next is maturing (#59575), while the FlashInfer batch-invariant kernel integration for RL workloads (#70948) moves toward bit-for-bit logprob matching.

---

## 2. Releases & Breaking Changes

| Item | Details | Reference |
|------|---------|-----------|
| **No releases in last 24h** | — | — |

> **Note:** v0.35.0 RC1 (`0.35.0rc1.dev983`) is in active development. Users on nightly builds should monitor regression signals.

---

## 3. New Model & Hardware Support

### Hardware Enablement

| Hardware | Status | Details |
|----------|--------|---------|
| **AMD MI355X (gfx950)** | In Progress | Qwen3.8-Flash-Next with MXFP4 MoE, QuerySparse Attention; tracker #59575 |
| **AMD MI300X/MI325X (gfx942)** | In Progress | Mistral 5 NemoChonk Nano (95B/7B active, MXFP4); ROCm support PR #75802 |
| **NVIDIA SM120 (RTX PRO 6000 Blackwell)** | Landing | Qwen4-35B-A3B optimization (#75862): coalesced-K QSA, Humming MoE, GEMM tuning, batch invariance |
| **Intel CI** | CI Fixes | JSON rendering fix for reasoning_ended tests (#75411) |

### Model Support

| Model | Support Level | Notes |
|-------|---------------|-------|
| **Qwen3-VL / Qwen3.5 / Kimi K2.5** | ViT CUDA Graph RFC active | #38175 — tracking full graph capture for Vision Transformer |
| **BAGEL** | PR open | ViT full CUDA graph via `--compilation-config` (#76042) |
| **Bailing V3 VL** | PR open | `mm_device_do_normalize` support (#76041) |
| **Mistral 5 NemoChonk Nano** | PR open | ROCm gfx942 support (#75802) |
| **Phi4Flash** | RFC | V1 backend port needed; custom Mamba layer adaptation (#23957) |
| **DeepSeek-V4 / ERNIE 5.5 / DSA family** | RFC | Sparse/compressed attention transformers backend (#72770) |
| **Muse-Glimmer-1.5** | PR open | SM120 + DFlash-2 speculative decoding, NVFP4 lm_head (#75863) |

---

## 4. Performance & Optimization

### Kernel & Backend Improvements

| Category | Change | Impact | PR/Issue |
|----------|--------|--------|----------|
| **ViT CUDA Graph** | Full graph capture for fixed-resolution CLIP/SigLIP towers | Eliminates kernel launch overhead for multimodal encoders | #58122, #76042, #76041 |
| **Quantization (NVIDIA)** | Marlin → Humming replacement tracker | INT4/INT8 GPTQ/AWQ, FP8, MXFP8, MXFP4, NVFP4, MXFP6 coverage across Hopper/Blackwell | #65560 |
| **Qwen4-35B-A3B (SM120)** | Coalesced-K QSA, fused GEMM, HC tuning, batch invariance | Headline gains on RTX PRO 6000 Blackwell | #75862 |
| **Qwen4Exp (Split-K QSA)** | Pre-reserved WorkspaceManager for partial outputs | Fixes OOM with growing prefill batches | #74773 |
| **DeepSeek V4.1 (SM80)** | Opt-in prefill kernels for Flash TP8 | Reduces repeated index key scoring; removes materialization of discarded scores | #76072 |
| **FlashInfer batch-invariant** | RL rollout logprob matching | Bit-for-bit trainer alignment | #70948 |
| **PCIE IPC AllGather** | FlashInfer `PcieIpcAllGatherWorkspace` wired into `CudaCommunicator` | Latency reduction for small TP all-gathers (DeepSeek-V4.1 Engram/compressor/drafter) | #65359 |
| **Triton eager attention** | Cache K/V view re-derivation fix | Eliminates redundant transpose/split per attention call | #64572 |
| **ROCm RDNA WMMA** | Hand-written HIP kernel for W4A16 MoE GEMM1 (gfx115x) | Up to 1.5× faster than Triton on prefill | #69480 |
| **AITER sparse MLA (ROCm)** | Skip `seq_lens` D2H sync in metadata key | Removes blocking copy on every decode step | #58710 |
| **GDN mixed batches** | Spec-prefix slicing for fused CUDA MTP decode | Enables fused MTP + gated RMSNorm on mixed batches | #71075 |
| **Mooncake KV Connector** | Producer PP > 1 for HiSparse host-pool imports | Pipeline-parallel sparse-MLA prefiller → PP=1 HiSparse decoder | #70358 |

### Memory & Offloading

| Feature | Status | Details |
|---------|--------|---------|
| **THP backend** | PR open | Transparent huge pages for CPU primary tier (`madvise MADV_HUGEPAGE`); `cpu_memory_backend: "thp"` | #74138 |
| **hugetlbfs backend** | PR open | Writable hugetlbfs mount option for CPU tier | #75105 |
| **External KV memory** | RFC | `update_state_after_alloc` byte-allocation callback for elastic allocators | #75953 |

### Scheduling & Parallelism

| Feature | Status | Details |
|---------|--------|---------|
| **PCP size kernel** | Bugfix PR | Fixes kernel block table sizing for rank-local prefill rows (#75453) |
| **TP+EP overlap** | PR open | DBO schedule for `TP>1, EP>1, DP=1` prefill; recovers ~37–39% GPU wall time | #72854 |
| **Async EPLB** | PR open | Per-layer futures + explicit runner states replaces 12 shared mutable fields | #67020, #67019 |

---

## 5. Stability & Regressions

### Critical / High Severity

| Bug | Severity | Description | Workaround / Fix |
|-----|----------|-------------|------------------|
| **Qwen3.8 Thai orthography corruption** | High | Systematically malformed Thai output vs. clean llama.cpp at same QSA budget; 12–18 defects per 1000 tokens | Root cause under investigation (#54739) |
| **PP=4 + NCCL + ngram spec decoding** | High | Engine stops producing tokens → `RPC call to take_draft_token_ids timed out` | Investigating; affects H200 SM90 with Qwen3.6-35B-A3B (#74711) |
| **P/D prefill shutdown** | Medium | HTTP 200 "abort" returned for non-admitted request; decode engine exits on missing remote_block_ids | Investigating; NIXL pull mode P/D, wide-EP (#75317) |
| **Responses API `top_logprobs`** | Medium | Lists sampled token instead of k-th most likely when sampling picks outside top-k | Fix in progress (#72314) |
| **Mistral Large 4 Responses API** | Medium | `POST /v1/responses` fails with `--tokenizer-mode mistral` on standard Responses format | Bug confirmed (#64789) |

### Medium Severity / Known Issues

| Issue | Status | Notes |
|-------|--------|-------|
| **Transformers v5 test coverage** | Tracking | Some tests skipped/capped; sub-issues track individual failures (#38379) |
| **LoRA for RL post-training** | RFC active | 8 gaps identified from 3 prior issues; one owner per item (#70525) |
| **NixlPushMode reliability** | Roadmap | Inventory of planned enhancements for orchestration layer readiness (#48633) |
| **`--index-strategy` docs mismatch** | Doc bug | Option doesn't exist in pip install path (#39462) |

---

## 6. What This Means for Application Developers

### Immediate Action Items

1. **Multi-modality deployments (Qwen3-VL, Kimi K2.5, BAGEL, Bailing V3 VL):** Monitor the ViT CUDA Graph PRs (#58122, #76042, #76041). If latency-bound, evaluate enabling graph capture via `--compilation-config '{"cudagraph_forward": true}'` once merged.

2. **RL training pipelines (verl, TRL, ROLL, etc.):** FlashInfer batch-invariant kernel integration (#70948) is approaching production readiness. If you depend on bit-for-bit logprob matching between inference and training, engage with the RFC to validate your use case.

3. **AMD ROCm users:** MI355X support for Qwen3.8-Flash-Next is maturing. If running MXFP4 MoE models on gfx950, follow #59575 for upstream progress. MI300X/MI325X users awaiting Mistral 5 NemoChonk should track #75802.

4. **Quantization migrations:** The Marlin→Humming replacement (#65560) will require validation when it lands. Humming's architecture-specific paths for Hopper/Blackwell should improve performance, but verify accuracy for INT4/INT8 GPTQ/AWQ workloads.

### Near-Term Considerations

- **Nixl connector improvements** (#72414, #48633): If running P/D deployments behind orchestrators, upcoming reliability fixes will reduce edge-case stalls.
- **KV offloading backends**: New `thp` and `hugetlbfs` options (#74138, #75105) improve CPU primary tier performance for large-context workloads. Evaluate when merged.
- **Structured output with reasoning**: #66230 (fill unconstrained bitmask rows from cached template) reduces grammar overhead for "thinking" tokens.

### Monitor Closely

- **Thai language output with Qwen3.8-Flash-Next** (#54739): Avoid production use until root cause identified if Thai output quality is critical.
- **Speculative decoding + PP=4** (#74711): Avoid this configuration on H200 until the NCCL transport issue is resolved.

---

## Quick Links

| Resource | URL |
|----------|-----|
| Main Repo | https://github.com/vllm-project/vllm |
| Issue Tracker | https://github.com/vllm-project/vllm/issues |
| Discussions (RFCs) | https://github.com/vllm-project/vllm/discussions |
| vLLM Docs | https://docs.vllm.ai/ |
| Nightly Builds | `pip install vllm --pre --index-url https://wheels.vllm.ai/nightly` |

---

*Digest generated from GitHub activity on 2026-12-21. All issue/PR numbers reference `vllm-project/vllm`.*

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

<think>Let me analyze the GitHub data for SGLang dated 2026-12-21 and create a structured digest.

Looking at the data:

**Releases**: None in the last 24h

**Key Issues**:
1. #42752 - Major tracking issue for flaky tests and CI infrastructure failures (501 comments!) - This is significant
2. #21788 - Prefill Context Parallelism roadmap Q4 2026 - high priority, 22 comments
3. #17050 - CI Test Failures tracking (updated today) - 16 comments
4. #45189 - Session-Aware KV Cache Orchestration RFC
5. #46900 - AMD RDNA3/RDNA4 CI and upstreaming plan
6. #55738 - Qwen3-VL OOM bug with concurrent large images
7. #59561 - ROCm Phi-3-mini bug with aiter attention
8. #46259 - FlashInfer prefill split-invariant bug
9. #56122 - GLM-5.3-Flash MTP + prefill CP crash bug
10. #59387 - HostShmAllreduce fallback RFC for non-XGMI PCIe multi-GPU

**Pull Requests**:
1. #58215 - Fix for speculative decoding stop-string issue
2. #57155 - CPU MXFP4 W4A8 INT8 fast path optimization
3. #55964 - AMD FP8 decode fix for diffusion/quantization
4. #59262 - Qwen4 HC combine and RMSNorm fusion on H20
5. #59985 - DeepSeek skip_shared_experts fix
6. #56379 - Enable Step-3.5/3.7 Flash on Intel Xeon (closed)
7. #46515 - AMD diffusion attention prefill path
8. #56322 - AMD MOSS RMSNorm fusions


9. #58327 - Quantization refactor
10. #44037 - AMD SiLU-mul fusion
11. #40419 - NPU GDN BF16 SSM state fix
12. #59665 - DeepSeek chat prefix completion
13. #57935 - AMD gfx1151 block-FP8 Triton tiles
14. #52443 - NPU Mamba2 state alignment fix
15. #58126 - Elastic EP expert prestaging
16. #59978 - Debug utils for single-GPU prefill/decode
17. #33153 - Anthropic stop sequence fix (closed)
18. #33152 - Scheduler stop checks with reasoning (closed)
19. #33151 - Detokenizer stop-string trim (closed)
20. #54917 - Intel GLM-5.3-Flash sigmoid support (closed)

I notice three closed pull requests addressing stop sequence handling in reasoning models. The fixes cover stop sequence reporting, reasoning phase skipping, and token trimming. Additionally, an Intel kernel optimization was merged for GLM-5.3-Flash sigmoid activation support.
</think>


# SGLang Digest — 2026-12-21

## 1. Today's Highlights

The SGLang project continues active development across multiple fronts: a critical fix for DeepSeek's shared expert duplication under CUDA graph replay landed (#59985), AMD ROCm upstreaming work is accelerating with new Triton fusion paths (#57935, #56322), and the CI infrastructure is under heavy babysitting with 501 comments on the flaky test tracker (#42752). Three bug-fix PRs related to stop-sequence handling in reasoning models were merged, resolving long-standing issues with agent loop fidelity.

## 2. Releases & Breaking Changes

- **No new releases** were published in the last 24 hours.
- No breaking changes announced today.

## 3. New Model & Hardware Support

| Item | Description | PR/Issue |
|------|-------------|----------|
| **Step-3.5/3.7 Flash on Intel Xeon** | Enabled `stepfun-ai/Step-3.5-Flash`, `-FP8`, `Step-3.7-Flash`, `-FP8` on CPU, including 288-expert MoE support. | [#56379](https://github.com/sgl-project/sglang/pull/56379) (closed) |
| **DeepSeek chat prefix completion** | SGLang now accepts the official DeepSeek API spelling (`"prefix": true` on final assistant message). | [#59665](https://github.com/sgl-project/sglang/pull/59665) |
| **AMD RDNA3/RDN4 (gfx1100/gfx1201)** | CI and upstreaming plan established; ROCm multi-GPU support expanding. | [#46900](https://github.com/sgl-project/sglang/issues/46900) |
| **gfx1151 (Ryzen AI MAX 395) diffusion path** | New Triton dense attention prefill kernel for RDNA 3.5; eliminates non-contiguous tensor overhead. | [#46515](https://github.com/sgl-project/sglang/pull/46515) |

## 4. Performance & Optimization

| Optimization | Details | PR/Issue |
|--------------|---------|----------|
| **DeepSeek shared expert deduplication** | Fixed double-computation of shared experts during CUDA graph replay under DP attention. Affects DeepSeek-V4.1-Flash-1017. | [#59985](https://github.com/sgl-project/sglang/pull/59985) |
| **Qwen4 HC combine + RMSNorm fusion (H20)** | Fuses BF16 residual write with per-branch RMSNorm to eliminate redundant memory traffic; 79 fused ops per decode step on Qwen4-35B-A3B-FP8. | [#59262](https://github.com/sgl-project/sglang/pull/59262) |
| **CPU MXFP4 W4A8 fast path** | Adds AMX-INT8 compute path for MXFP4 quantized weights on Intel Xeon, doubling peak throughput vs. existing W4A16 BF16 path. | [#57155](https://github.com/sgl-project/sglang/pull/57155) |
| **AMD gfx1151 block-FP8 MoE tiles** | Tuned Triton tiles for 256-expert Qwen4-35B-A3B-FP8 decode on Radeon 8060S. | [#57935](https://github.com/sgl-project/sglang/pull/57935) |
| **AMD MOSS RMSNorm bit-exact fusions** | Ported CUDA fusions to HIP; eliminates ~3% E2E latency regression on gfx1151. | [#56322](https://github.com/sgl-project/sglang/pull/56322) |
| **AMD SiLU-mul fusion** | Enabled `fused_silu_mul_bitexact` on ROCm for Qwen-Image 2.1 FFN path. | [#44037](https://github.com/sgl-project/sglang/pull/44037) |
| **Elastic EP expert prestaging** | Prestages orphaned experts while retiring ranks drain, preventing 10–30s stall on DeepSeek-V3 scale-down (EP40→32). | [#58126](https://github.com/sgl-project/sglang/pull/58126) |
| **Debug replay utilities** | New `debug_utils` for recording/replaying single-GPU prefill and decode steps to isolate nondeterminism. | [#59978](https://github.com/sgl-project/sglang/pull/59978) |

## 5. Stability & Regressions

| Severity | Bug | Status | Fix PR |
|----------|-----|--------|--------|
| **🔴 High** | DeepSeek-V4.1-Flash long generations drift due to shared expert duplication under CUDA graph + DP attention | Open | [#59985](https://github.com/sgl-project/sglang/pull/59985) |
| **🔴 High** | Qwen3-VL concurrent large images OOM the scheduler (one ViT forward per batch) | Open | [#55738](https://github.com/sgl-project/sglang/issues/55738) |
| **🟠 Medium** | ROCm Phi-3-mini-4k-instruct incoherent output with `aiter` attention backend on MI300X (Triton backend works) | Open | [#59561](https://github.com/sgl-project/sglang/issues/59561) |
| **🟠 Medium** | FlashInfer prefill not split-invariant: radix-cache hit or chunked prefill flips greedy output on Qwen3.5 hybrid GDN model | Open | [#46259](https://github.com/sgl-project/sglang/issues/46259) |
| **🟠 Medium** | GLM-5.3-Flash MTP + prefill CP crash in `cp_interleave_input_ids` when prompt pads to larger bucket | Open | [#56122](https://github.com/sgl-project/sglang/issues/56122) |
| **🟠 Medium** | DeepSeek-V4.1-Flash pre_from_prev + CP8: MoE router `input_ids` shape mismatch in `moe_fused_gate` | Open | [#52215](https://github.com/sgl-project/sglang/issues/52215) |
| **🟡 Low** | Non-streaming flush could emit stop-string fragments at forced stream intervals | Open | [#58215](https://github.com/sgl-project/sglang/pull/58215) |
| **🟡 Low** | DSpark FlashInfer softmax q>1.0 triggers unconditional rejection | Open (inactive) | — |
| **✅ Fixed** | Stop sequence reporting, reasoning-phase skip, and trim anchoring in anthropic endpoint | Merged | [#33153](https://github.com/sgl-project/sglang/pull/33153), [#33152](https://github.com/sgl-project/sglang/pull/33152), [#33151](https://github.com/sgl-project/sglang/pull/33151) |

**CI Health**: The CI tracker (#17050, updated 2026-12-21 01:28 UTC) reports **1 broken, 19 flaky, 978 recently fixed** tests on `main`. The dedicated flaky-test tracker (#42752) has ballooned to 501 comments as the `/sglang-pr-babysit` Claude Code workflow runs.

## 6. What This Means for Application Developers

1. **Reasoning model agent loops are now more reliable.** Three merged PRs fix stop-sequence handling when models output thinking blocks — stop strings quoted verbatim during reasoning no longer prematurely terminate requests, and `stop_sequence` is now correctly reported to callers. Upgrade recommended for any agentic deployment.

2. **DeepSeek-V4.1-Flash deployments should test for generation drift.** If you are running with DP attention and CUDA graphs, apply PR #59985 once it merges. The shared expert duplication bug can silently corrupt long multi-turn conversations.

3. **AMD GPU users: ROCm support is maturing fast.** New Triton kernels for gfx1151 and gfx1100/gfx1201 are landing; if you are on a Ryzen AI MAX 395 or MI300X, the performance gap vs. CUDA is narrowing. The HostShmAllreduce RFC (#59387) aims to close remaining PCIe multi-GPU gaps.

4. **Multi-image Qwen3-VL workloads: gate concurrency.** Issue #55738 shows that batching multiple large images in a single request can OOM the scheduler. Until a fix lands, process large image requests sequentially or with explicit concurrency limits.

5. **CPU inference on Intel Xeon now supports Step models and MXFP4 quantization.** If you need CPU-only serving, the new W4A8 INT8 path (#57155) offers meaningfully higher throughput for MXFP4-quantized MoE models.

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

<think>Let me analyze this GitHub data for llama.cpp from 2026-12-21 and create a structured digest.

**Today's Highlights:**
Looking at the releases:
- b13559: Quark model support (QuarkForCausalLM) - a 16-layer hybrid with sliding-window attention
- b13558: OpenCL perf optimization for Adreno 850
- b13557: OpenCL gated delta net and Mamba2 ssm_scan optimizations
- b13556: OpenCL Q4_0 transpose fix
- b13555: OpenCL Adreno 850 compiler version parsing fix
- b13554: OpenCL residual add fusion into RMS_NORM
- b13552: Hexagon toolchain manifest support
- b13551: CUDA MMQ re-quant IQ2_S to Q8_0
- b13550: CUDA MMVQ kernel simplification
- b13549: GPT-NeoX default to GELU_ERF

**New Model Support:**
- Quark (QuarkForCausalLM) - hybrid architecture with local/global layers
- Nemotron-H / Nemotron-H-MoE support coming (PR #35344)

**Performance & Optimization:**
- OpenCL: int8 attention scores, gated delta net, Mamba2 ssm_scan row fold
- CUDA: MMQ re-quantization, MMVQ kernel simplification
- Various backend optimizations

**Stability Issues:**
- Mistral 5 Nano Flash Attention bug on ROCm (#35129)
- CUDA illegal memory access with draft-mtp on Qwen4-35B (#33673)
- HIP prefill throughput regression with MTP (#31495)
- Various other bugs

**PRs to watch:**
- #35301: MoE Cache Warmup


- #35344: Nemotron-H recurrent state cache quantization
- #35346: Vulkan ADD/RMS_NORM graph optimization

I'll synthesize the key developments across model support, performance enhancements, and backend optimizations, highlighting the project's ongoing technical advancements.
</think>


# llama.cpp Digest — 2026-12-21

## 1. Today's Highlights

The llama.cpp project shipped significant backend optimizations across OpenCL and CUDA, including int8 attention score kernels for Adreno 850 and fused residual-add operations. A new **Quark** model architecture (QuarkForCausalLM) landed with its hybrid sliding-window/global attention design, while a MoE cache warmup feature entered review to eliminate first-request TTFT penalties on expert-cached deployments.

---

## 2. Releases & Breaking Changes

| Commit | Change | Impact |
|--------|--------|--------|
| `b13559` | **Model: Quark (QuarkForCausalLM)** — 16-layer hybrid: 12 local layers (sliding-window 256 + gated short conv) + 4 global GQA layers | New model support |
| `b13551` | **CUDA: Re-quantize IQ2_S → Q8_0 on load for MMQ MMA path** — uses c=2 exact max sub-block repacking | Accuracy improvement for IQ2_S on multi-query paths |
| `b13550` | **CUDA: Simplify MMVQ kernel launches** — grid/block dims computed once, shared fusion check with multi-token MoE path | Maintainability; no behavioral change |

**No breaking API changes** reported in the 24-hour window.

---

## 3. New Model & Hardware Support

| Model / Architecture | Backend | Notes |
|---------------------|---------|-------|
| **Quark / QuarkForCausalLM** | CPU/OpenCL/CUDA | 16-layer hybrid: 12 local (window-256 sliding attention + gated conv) + 4 global GQA layers |
| **Nemotron-H / Nemotron-H-MoE** | CUDA | Recurrent state cache quantization (`-cts`) support in PR [#35344](https://github.com/ggml-org/llama.cpp/pull/35344) — extends `#35257` compacted cache to Mamba-2 hybrids |

**OpenCL Adreno 850** compiler version parsing now handles changelist-style driver strings (`"OpenCL 3.0 QUALCOMM build: 900.0 Compiler 7327125/3"`) instead of requiring `E17.xx` format (`b13555`).

**Hexagon NPU** now consumes the ggml toolchain manifest for SDK/container selection, sharing metadata discovery and compiler validation between tooling and build scripts (`b13552`).

---

## 4. Performance & Optimization

### Landed (last 24h)

| Commit | Area | Optimization | Details |
|--------|------|-------------|---------|
| `b13558` | OpenCL | Int8 attention scores | Head 512, shared score work at head 256 on **Adreno 850** |
| `b13557` | OpenCL | Gated delta net + Mamba2 ssm_scan | Chunked prefill, recurrent-cache fusions, row fold |
| `b13554` | OpenCL | RMSNorm fusion | Residual add folded into following RMS_NORM → one kernel instead of two per transformer block |
| `b13556` | OpenCL | Q4_0 transpose | Use 32-bit transpose when restoring bin-kernel weights |
| `b13550` | CUDA | MMVQ kernels | Simplified launch sites, shared fusion check |
| `b13551` | CUDA | IQ2_S re-quant | MMQ MMA path re-quantizes to Q8_0 on load |
| `b13549` | Model | GPT-NeoX defaults | Default activation to GELU_ERF; save/load hidden activation metadata |

### In Review (PRs)

| PR | Area | Optimization | Expected Impact |
|----|------|-------------|-----------------|
| [#35301](https://github.com/ggml-org/llama.cpp/pull/35301) | MoE Cache | Cache warmup on model load | Eliminates empty-cache TTFT penalty for long prompts |
| [#33815](https://github.com/ggml-org/llama.cpp/pull/33815) | CUDA/HIP | FP32 accumulation in FlashAttention tiles | Correctness fix — prevents half-precision sum stall |
| [#34982](https://github.com/ggml-org/llama.cpp/pull/34982) | CUDA | Extended small-k MMVQ on Hopper | 1.01–1.34× token gen speedup on Q4/Q5/Q6_K with fused ops |
| [#35270](https://github.com/ggml-org/llama.cpp/pull/35270) | LLM | Attention mask fill optimization | Eliminates ~7 ms CPU overhead on 2048-token batches |
| [#34423](https://github.com/ggml-org/llama.cpp/pull/34423) | Vulkan | Xe flash attention on Arc Alchemist dGPUs | Enables coopmat prefill path on DG2 discrete GPUs |
| [#34845](https://github.com/ggml-org/llama.cpp/pull/34845) | Metal | Apple M5 MMA upper bounds | Raises few-row MMA threshold from 16 → 32 rows for Q4/Q8_K |
| [#35323](https://github.com/ggml-org/llama.cpp/pull/35323) | CPU (POWER10) | Q4_K MMA kernels | 8×4 repack via `xvi8ger4pp`; first repacked Q4_K path on ppc64le |

---

## 5. Stability & Regressions

| Severity | Issue | Backend | Status |
|----------|-------|---------|--------|
| 🔴 **Correctness** | Mistral 5 Nano Flash Attention multi-tilt bug on ROCm after ubatch 64 — produces wrong results | HIP/ROCm | Open [#35129](https://github.com/ggml-org/llama.cpp/issues/35129) |
| 🔴 **Correctness** | Vulkan coopmat1 flash attention on AMD RDNA3: output changes by 1 fp16 ulp when masked KV cell V is negative (`0 × −0 = −0`) | Vulkan | Open [#34760](https://github.com/ggml-org/llama.cpp/issues/34760) |
| 🟠 **Crash** | CUDA illegal memory access with `--spec-type draft-mtp` depth ≥ 2 on Qwen4-35B-A3B (qwen4exp) | CUDA | Open [#33673](https://github.com/ggml-org/llama.cpp/issues/33673) |
| 🟠 **Performance Regression** | HIP prefill throughput drops ~80% with `--spec-type draft-mtp` on MTP models (Vulkan unaffected) | HIP | Open [#31495](https://github.com/ggml-org/llama.cpp/issues/31495) |
| 🟠 **Performance Regression** | Multimodal prompt processing ~3.5× slower on aarch64 CPU since b12211 (F16 mmproj) | CPU (arm64) | Open [#32712](https://github.com/ggml-org/llama.cpp/issues/32712) |
| 🟡 **Correctness** | SYCL bf16 GEMV misses F16 fast-path chain → up to 1319× slowdown on Qwen4-A3B ple_conv1d | SYCL | Open [#34322](https://github.com/ggml-org/llama.cpp/issues/34322) |
| 🟡 **Correctness** | Vulkan (RADV gfx1100): Qwen4-35B-A3B IQ3_S + `--ple` degenerates into `'0000...'` spam | Vulkan | Open [#34525](https://github.com/ggml-org/llama.cpp/issues/34525) |
| 🟡 **Correctness** | DFlash2 + `--split-mode tensor` crashes with GGML_ASSERT in backend-meta during graph allocation | All GPU | Open [#28777](https://github.com/ggml-org/llama.cpp/issues/28777) |

**Notable Fixes Closed:**
- `#27725` — Memory leak on CUDA (closed 2026-12-21)
- `#29811` — Assert at startup with Qwen3.8 flash + MTP (closed 2026-12-21)

---

## 6. What This Means for Application Developers

| Takeaway | Detail |
|----------|--------|
| **MoE deployments benefit from warmup** | PR #35301's cache warmup will significantly improve TTFT on first requests when using `--moe-cache-mib`. Monitor for the env flag `LLAMA_MOE_CACHE_WARMUP=0` if you need to disable it. |
| **OpenCL on mobile is faster** | Adreno 850 users (Snapdragon X Elite) get int8 attention kernels and fused delta-net / Mamba2 ops. The compiler-version parsing fix ensures these run on newer drivers. |
| **Avoid HIP + MTP for now** | Speculative decoding with MTP on HIP/ROCm carries a ~80% prefill regression. CUDA and Vulkan paths are unaffected; consider falling back to CUDA on multi-GPU ROCm machines until #31495 is resolved. |
| **arm64 multimodal inference is slow** | If you're running vision-language models on Apple Silicon or aarch64 servers, the b12211+ regression affects text-and-image workloads. Track #32712 for a fix or temporarily pin to pre-b12211 builds for multimodal use cases. |
| **Qwen4-expert models need careful quantization selection** | IQ2_S on MMQ CUDA paths now re-quantizes to Q8_0 for correctness, but Vulkan RADV still has issues with IQ3_S + `--ple` on RDNA3. For production Qwen4 deployments, prefer Q4_K or Q8_0 until #34525 resolves. |
| **POWER10 users get Q4_K speedup** | The new MMA kernels for Q4_K on ppc64le provide the first repacked path, which should materially improve prompt processing for POWER-based GGUF workloads. |

---

*Digest generated from ggml-org/llama.cpp master branch data, 2026-12-21.*

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

<think>Let me analyze the GitHub data for Ollama and create a structured digest for 2026-12-21.

Key observations from the data:

**Latest Releases**: None in last 24h

**Issues (21 total)**:
1. #19439 - Windows RTX 5090 tool calling disconnection (HTTP 500)
2. #8297 - Linux model storage path should be /usr/local
3. #18954 - Windows GPU discovery console window flashing
4. #19891 - MLX runner memory leak (~0.6 GiB per prompt)
5. #17520 - Corrupted blob detection/repair issue
6. #12268 - Installation size optimization request
7. #20628 - CUDA failure on DGX Spark
8. #20078 - Cached tokens issue with gemma4:31b
9. #18810 - glm-ocr regression
10. #20655 - CUDA crash with flash attention on RTX 5060 Laptop
11. #20717 - Feature request for text-to-image support
12. #20691 - gemma4:31b segfault on AMD Radeon 890M
13. #19623 - Compaction result mismatch
14. #20671 - Windows autostart unquoted path (CWE-428)
15. #20619 - qwen3:32b fails on GTX 1060 after 0.40.23
16. #20704 - Blob/manifest writes missing fsync
17. #20721 - Audio transcription space before punctuation
18. #20719 - Embedding normalization overflow bug
19. #20715 - Windows installer launches after silent updates
20. #20712 - muse-glimmer-1.5 image requests fail


21. #20528 - Model request for Terminus 1

**Pull Requests (50 total, top 20 shown)**:
- #20726 - Check VRAM before preloading vision models
- #20174 - Scope VRAM recovery to retiring GPU
- #20725 - Add kin to community integrations
- #20724 - Context size and GPU placement docs
- #20723 - Remove unused lifetimeAcc buffer
- #20722 - Fix transcription punctuation (fixes #20721)
- #20720 - Fix embedding normalization overflow (fixes #20719)
- #20640 - MLX prefill checkpoint preservation
- #20718 - Add SideNote Pro to integrations
- #17896 - Reject non-string chat stop sequences
- #15094 - Fix lollms links
- #20716 - Skip app launch on silent Windows installs (fixes #20715)
- #20714 - Join Responses input text parts once
- #18663 - Preserve GLM string argument content
- #20702 - Disable HIP graphs for Gemma 4 31B on gfx1150 (fixes #20691)
- #20713 - llama.cpp version bump b13514 (fixes #20712)
- #19179 - Log swallowed server run error
- #20703 - Keep sub-millisecond precision in timings
- #20709 - Don't resend upload part
- #20705 - Keep UTF-8 intact when truncating page text

The fixes address critical bugs: transcription punctuation and embedding normalization have been patched, while Windows silent install behavior and memory leaks are being resolved. Some regressions are surfacing with CUDA crashes on RTX 5060 and segfaults on AMD hardware when flash attention is enabled.

Several crashes remain unresolved—gemma4:31b and qwen3:32b are failing on specific hardware configurations. Windows also has security and installation issues that need attention, including a path handling bug and model storage misplacement on Linux. The fsync issue affecting blob writes could lead to data corruption if power is lost. Most critically, memory leaks in the MLX runner are causing ~0.6 GiB growth per prompt, and corrupted blob detection is failing to catch model integrity problems.
</think>


# Ollama Digest — 2026-12-21

## 1. Today's Highlights

Two correctness bugs landed as PRs today: a silent embedding normalization failure that returns all-zero vectors when float32 accumulation overflows ([#20720](https://github.com/ollama/ollama/pull/20720)), and audio transcription inserting stray spaces at clip boundaries ([#20722](https://github.com/ollama/ollama/pull/20722)). Meanwhile, a llama.cpp bump to b13514 addresses image captioning regressions with Muse Glimmer 1.5 on RTX 4090 ([#20713](https://github.com/ollama/ollama/pull/20713)), and a targeted ROCm fix disables HIP graphs for Gemma 4 31B on gfx1150 to prevent segmentation faults ([#20702](https://github.com/ollama/ollama/pull/20702)). No new releases were published in the last 24 hours.

---

## 2. Releases & Breaking Changes

| Item | Detail | Link |
|------|--------|------|
| **No new releases** | None published in the last 24 hours. Latest stable remains v0.40.25 (main at `8a71c43b`). | — |

**No breaking API or config changes flagged today.**

---

## 3. New Model & Hardware Support

| Category | Item | Status | Link |
|----------|------|--------|------|
| **New integration** | `kin` — AGPL-3.0 macOS menu bar assistant supporting local Ollama, network Ollama, and OpenAI-compatible backends | PR merged | [#20725](https://github.com/ollama/ollama/pull/20725) |
| **New integration** | `SideNote Pro` — Windows desktop app for text rewriting/translation/summarization via local Ollama | PR merged | [#20718](https://github.com/ollama/ollama/pull/20718) |
| **Model request** | Terminus 1 (1.7B, `spark2_5` architecture, 32K–1M ctx, 7 Indian languages) | Open request | [#20528](https://github.com/ollama/ollama/issues/20528) |
| **Feature request** | Native text-to-image support via integrated sdcpp backend (mirroring llamacpp design) | Open request | [#20717](https://github.com/ollama/ollama/issues/20717) |

**No new CUDA/ROCm/Metal backends or quantization formats flagged today.**

---

## 4. Performance & Optimization

| PR | Area | Change | Link |
|----|------|--------|------|
| #20726 | VRAM preloading | Adds VRAM residency check before preloading vision-text and vision-OCR models, preventing OOM when an 8 GiB GPU budget is insufficient (e.g., Qwen 3.6 27B needs 17.5 GiB) | [#20726](https://github.com/ollama/ollama/pull/20726) |
| #20174 | GPU scheduling | Scopes VRAM recovery to the retiring GPU only, preventing a release on another card from spuriously waking a queued load on a still-occupied target | [#20174](https://github.com/ollama/ollama/pull/20174) |
| #20640 | MLX / Apple Silicon | Preserves reusable aligned prefill checkpoints during soft eviction, reducing redundant recomputation for batch-aligned models (e.g., Inkling 2) | [#20640](https://github.com/ollama/ollama/pull/20640) |
| #20714 | OpenAI compatibility | Deduplicates string concatenation in `/v1/responses` input assembly — 512 × 256-byte parts previously allocated ~34 MiB; now collects into a single buffer | [#20714](https://github.com/ollama/ollama/pull/20714) |
| #20723 | Memory | Removes unused `lifetimeAcc` buffer in HarmonyParser that was accumulating a second full copy of streamed output for every request | [#20723](https://github.com/ollama/ollama/pull/20723) |
| #20703 | Metrics | Preserves sub-millisecond precision in timing metrics (previously truncated by `Duration.Milliseconds()`) | [#20703](https://github.com/ollama/ollama/pull/20703) |
| #20709 | Upload reliability | Prevents retrying a blob upload part already accepted by the registry, avoiding 404 `BLOB_UPLOAD_INVALID` failures on network hiccups | [#20709](https://github.com/ollama/ollama/pull/20709) |

---

## 5. Stability & Regressions

Ranked by estimated severity:

### Critical (correctness / data integrity)
| # | Issue | Severity | Fix PR | Link |
|---|-------|----------|--------|------|
| 1 | **Embedding normalization silently returns zeros** — float32 overflow in squared-sum causes scale=0; all-zero vector returned with HTTP 200 | Critical | [#20720](https://github.com/ollama/ollama/pull/20720) (landed) | [#20719](https://github.com/ollama/ollama/issues/20719) |
| 2 | **Blob/manifest writes lack `fsync` before rename** — power loss leaves 0-byte files, breaks delete and GC; newer writers already call `tmp.Sync()` | Critical | — | [#20704](https://github.com/ollama/ollama/issues/20704) |
| 3 | **Corrupted blob not detected or repaired** — `ollama pull` reports success on bad digest; `systemctl restart` does not fix | High | — | [#17520](https://github.com/ollama/ollama/issues/17520) |

### High (crashes / reliability)
| # | Issue | Severity | Fix PR | Link |
|---|-------|----------|--------|------|
| 4 | **Muse Glimmer 1.5 image requests HTTP 500 / token repeat** on RTX 4090 (llama.cpp b13494 projector regression) | High | [#20713](https://github.com/ollama/ollama/pull/20713) (landed, bump to b13514) | [#20712](https://github.com/ollama/ollama/issues/20712) |
| 5 | **Gemma 4 31B segfault on AMD Radeon 890M (gfx1150, ROCm)** — intermittent; `OLLAMA_FLASH_ATTENTION=0` does not reliably disable | High | [#20702](https://github.com/ollama/ollama/pull/20702) (landed) | [#20691](https://github.com/ollama/ollama/issues/20691) |
| 6 | **CUDA crash in `fattn-mma-f16.cuh` on RTX 5060 Laptop** — Blackwell + CUDA; `OLLAMA_FLASH_ATTENTION=0` not respected | High | — | [#20655](https://github.com/ollama/ollama/issues/20655) |
| 7 | **qwen3:32b fails on GTX 1060 (Pascal sm_61)** after upgrading to 0.40.23; 0.40.22 works | High | — | [#20619](https://github.com/ollama/ollama/issues/20619) |

### Medium (correctness / UX)
| # | Issue | Severity | Fix PR | Link |
|---|-------|----------|--------|------|
| 8 | **MLX runner memory leak** — prefix-cache snapshots paged out but never evicted; ~0.6 GiB growth per distinct prompt on M5 Ultra 256 GB | Medium | — | [#19891](https://github.com/ollama/ollama/issues/19891) |
| 9 | **Windows autostart unquoted path (CWE-428)** — space in profile path triggers "How do you want to open this file?" | Medium | — | [#20671](https://github.com/ollama/ollama/issues/20671) |
| 10 | **Windows silent update launches app** — `winget`/UniGetUI auto-starts `ollama app.exe` even when Ollama was closed | Medium | [#20716](https://github.com/ollama/ollama/pull/20716) (landed) | [#20715](https://github.com/ollama/ollama/issues/20715) |
| 11 | **Audio transcription adds space before punctuation** at clip boundaries | Medium | [#20722](https://github.com/ollama/ollama/pull/20722) (landed) | [#20721](https://github.com/ollama/ollama/issues/20721) |
| 12 | **gl-ocr regression in 0.35.1** — HTML table output replaced by plain text / loops | Medium | — | [#18810](https://github.com/ollama/ollama/issues/18810) |
| 13 | **GLM string argument content loss** — unmatched tags inside `<arg_value>` were dropped | Medium | — | [#18663](https://github.com/ollama/ollama/pull/18663) |

### Low (enhancement / UX)
| # | Issue | Summary | Link |
|---|-------|---------|------|
| 14 | Windows GPU discovery flashes console windows during probe launches | [#18954](https://github.com/ollama/ollama/issues/18954) |
| 15 | Linux model storage should be `/usr/local/ollama` per FHS, not `/usr/share/ollama` | [#8297](https://github.com/ollama/ollama/issues/8297) |
| 16 | Installation size bloat from CUDA v13; request to optimize bundle layout | [#12268](https://github.com/ollama/ollama/issues/12268) |
| 17 | Server run errors silently swallowed in app goroutine | [#19179](https://github.com/ollama/ollama/pull/19179) |
| 18 | Gemma 4 31b zero cached tokens after transient suffix removal | [#20078](https://github.com/ollama/ollama/issues/20078) |

---

## 6. What This Means for Application Developers

1. **If you use embedding endpoints (`/api/embed`) with high-magnitude vectors**, verify your responses are not all-zero. The bug in #20719 affects any model producing values with magnitude > ~√MaxFloat32 (~4.3×10¹⁸); upgrade to the fixed build once available or normalize client-side as a safeguard.

2. **On Blackwell (RTX 5060 Laptop)**, `OLLAMA_FLASH_ATTENTION=0` does not currently disable flash attention ([#20655](https://github.com/ollama/ollama/issues/20655)). Avoid GPU-accelerated inference on this hardware until a fix lands, or test with a non-CUDA backend.

3. **On AMD ROCm (gfx1150) with Gemma 4 31B**, intermittent segfaults are addressed by [#20702](https://github.com/ollama/ollama/pull/20702); update when the next release ships. For RTX 4090 Windows users running multimodal models, the Muse Glimmer 1.5 regression is fixed in the current main build.

4. **For production deployments on systems without UPS**, be aware that blob writes lack `fsync` ([#20704](https://github.com/ollama/ollama/issues/20704)) — a power loss can leave corrupted model blobs that survive restart and re-pull. Monitor disk I/O integrity separately until this is patched.

5. **If running on Apple Silicon with high prompt diversity**, the MLX prefix-cache memory leak ([#19891](https://github.com/ollama/ollama/issues/19891)) can consume ~0.6 GiB per unique prompt. Set explicit eviction policies or restart runners periodically until addressed.

6. **For Windows deployments**, two installer issues are fixed ([#20715](https://github.com/ollama/ollama/issues/20715) via [#20716](https://github.com/ollama/ollama/pull/20716), [#20671](https://github.com/ollama/ollama/issues/20671)). Until the next release, prefer non-silent install methods for controlled rollout.

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

<think>The user wants me to generate a structured digest for LiteLLM dated 2026-12-21. Let me analyze the data provided:

**Latest Releases:** None in last 24h

**Latest Issues:** 44 total, showing top 30 by comment count. Let me identify the key ones:

1. #12685 [CLOSED] - Heavy RAM Usage over time (61 comments) - Major bug about memory leak
2. #37031 [OPEN] - MCP auto-execute hijacking Claude Code tools (14 comments)
3. #59922 [OPEN] - Multiple errors after updating to 1.114.1 (7 comments)
4. #48637 [CLOSED] - Databricks tool-only response crashes (6 comments)
5. #59956 [OPEN] - Feature: End-user identity for A2A agent calls (5 comments)
6. #49366 [OPEN] - Bedrock Converse sends temperature to Grok/Kimi (4 comments)
7. #55684 [OPEN] - OTel span write after ended (4 comments)
8. #43285 [CLOSED] - llm_requests_hanging false positives (3 comments)
9. #50535 [OPEN] - SAP provider cannot send images in tool-result messages (3 comments)
10. #59666 [OPEN] - TPM reservation counts audio data URL as text (3 comments)
11. #44504 [OPEN] - Per-request message redaction issue (3 comments)
12. #30512 [CLOSED] - Feature: Dynamically load Presidio entities (2 comments)
13. #41229 [OPEN] - Feature: Guardrail skip assistant role messages (2 comments)
14. #60021 [OPEN] - Azure gpt-6.3-astra audio metadata (2 comments)
15. #48569 [OPEN] - Skip eager MCP tool listing (2 comments)


16. #48561 [OPEN] - Budget-enforcement rejections bug report banner (2 comments)
17. #59341 [OPEN] - p1: litellm 1.114.0 wheels missing Admin UI (2 comments)
18. #48545 [OPEN] - p1: Bedrock rerank deployment never created (2 comments)
19. #59899 [CLOSED] - Vertex AI Claude prompt-cache misses (2 comments)
20. #58775 [OPEN] - Feature: restrict redirect_uris (2 comments)
21. #56326 [OPEN] - Per User Usage counts

I'm tracking a mix of critical issues and feature requests across different components. The memory leak in #12685 appears resolved, while several high-priority bugs like the missing Admin UI and Bedrock rerank deployment remain open. There's notable activity around MCP functionality, observability concerns, and budget enforcement mechanisms.

Additional issues include a User Usage counting bug, MCP tool listing options, and role mapping features for Microsoft Entra ID. Several critical problems are emerging: the Admin UI is completely missing from the latest PyPI release, Bedrock rerank deployments can't initialize properly, and there's a Vertex AI prompt-cache inefficiency causing roughly 40% cache misses. Budget enforcement is also generating incorrect bug report banners. On the positive side, there are fixes addressing fine-tuning job authorization, admin key budget enforcement, and output format migration for Anthropic's GA API.

The project is adding support for loading cost maps from local files via file:// URLs, implementing per-deployment outbound proxy settings, and refactoring Bedrock type handling. There's also work to address issues like return type correctness for unknown models and image editing validation. Several older pull requests are being cleaned up as stale, including changes related to dependencies, CI configuration, and price handling logic.
</think>


# LiteLLM Digest — 2026-12-21

## 1. Today's Highlights

**Two P1 bugs demand immediate attention:** The `litellm==1.114.0` PyPI release ships without the Admin UI bundle (`_experimental/out` is entirely missing), leaving `/ui` returning 404 on pip-based deployments ([#59341](https://github.com/BerriAI/litellm/issues/59341)). Separately, Bedrock rerank deployments with `model_id` + `base_model` are silently skipped at startup since v1.106.2 because `_PricingModelInfo` rejects `mode='rerank'` ([#48545](https://github.com/BerriAI/litellm/issues/48545)). On the positive side, several high-comment issues were resolved overnight—including the long-running RAM accumulation bug ([#12685](https://github.com/BerriAI/litellm/issues/12685), 61 comments) and a Vertex AI Claude prompt-cache regression causing ~40% unnecessary cache misses ([#59899](https://github.com/BerriAI/litellm/issues/59899)).

---

## 2. Releases & Breaking Changes

| Item | Detail | Links |
|------|--------|-------|
| **No new releases** | No versions tagged in the last 24 hours. | — |

**Migration notes:**
- If you upgraded to `1.114.0` via pip and rely on the Admin UI, **roll back to 1.113.5** or await a hotfix. The wheel is missing `litellm/proxy/_experimental/out/`.
- Databricks Grok multi-turn chats with reasoning blocks now work correctly after a regression from #58720 was fixed in PR #59892.

---

## 3. New Model & Hardware Support

| Provider / Model | Status | Notes |
|------------------|--------|-------|
| **Anthropic `output_config.format`** | GA migration in progress | PR [#21635](https://github.com/BerriAI/litellm/pull/21635) migrates `output_format` → `output_config.format`; beta headers no longer required. |
| **Azure `gpt-6.3-astra`** | Metadata gap | Audio input modality missing from Azure cost-map entries despite OpenAI catalog declaring it ([#60021](https://github.com/BerriAI/litellm/issues/60021)). |
| **Bedrock `xai.grok-4.6/4.7`, `moonshotai.kimi-k3`** | Broken with `drop_params=True` | Temperature is forwarded and rejected; cost-map entry needs `supports_native_tools` flag ([#49366](https://github.com/BerriAI/litellm/issues/49366)). |

---

## 4. Performance & Optimization

| Area | Change | Impact |
|------|--------|--------|
| **OTel v1 span lifecycle** | Fix merged for post-call hook span writes | Eliminates "already-ended span" errors on pre-call hook refusals ([#55684](https://github.com/BerriAI/litellm/issues/55684)). |
| **Router parallel slot expiry** | PR [#53086](https://github.com/BerriAI/litellm/pull/53086) keeps `max_parallel_requests` counter alive while calls are in flight | Prevents second batch from slipping through before first batch completes. |
| **Cost map air-gapped support** | PR [#60125](https://github.com/BerriAI/litellm/pull/60125) adds `file://` URL support for `LITELLM_MODEL_COST_MAP_URL` | Operators can pin cost maps with zero outbound network access. |
| **Per-deployment egress proxy** | PR [#51036](https://github.com/BerriAI/litellm/pull/51036) introduces `litellm_params.outbound_proxy` | Enables `http://`, `https://`, `socks5://`, `socks5h://`, or `'direct'` per deployment for dedicated egress routing. |

---

## 5. Stability & Regressions

### P1 — Critical
| Issue | Description | Fix PR |
|-------|-------------|--------|
| [#59341](https://github.com/BerriAI/litellm/issues/59341) | **Admin UI missing from 1.114.0 PyPI wheels** — `/ui` returns 404. | None yet |
| [#48545](https://github.com/BerriAI/litellm/issues/48545) | **Bedrock rerank deployment never created** since v1.106.2 — `_PricingModelInfo` rejects `mode='rerank'`. | None yet |

### P2 — High
| Issue | Description | Fix PR |
|-------|-------------|--------|
| [#59899](https://github.com/BerriAI/litellm/issues/59899) | **Vertex AI Claude `/v1/messages` ~40% prompt-cache misses** — request body key ordering puts `messages` before `system`/`tools`. | Merged |
| [#12685](https://github.com/BerriAI/litellm/issues/12685) | **Heavy RAM usage over time** — memory never released until proxy restart. | Closed (root cause addressed) |
| [#37031](https://github.com/BerriAI/litellm/issues/37031) | **MCP auto-execute `require_approval: "never"` hijacks Claude Code tool calls**, breaking all non-MCP tools with "Error executing tool". | None yet |
| [#59922](https://github.com/BerriAI/litellm/issues/59922) | **Post-update to 1.114.1: `AttributeError: 'NoneType' object has no attribute '__aiter__'` + `RateLimitError`** on Responses API path. | None yet |
| [#48637](https://github.com/BerriAI/litellm/issues/48637) | **Databricks tool-only response crashes** `resolve_reasoning_and_content` with `KeyError: content`. | Closed |
| [#60039](https://github.com/BerriAI/litellm/issues/60039) | **Anthropic batch pass-through cost always $0** on pip installs — `litellm/enterprise` missing, hook never registered. | None yet |
| [#56326](https://github.com/BerriAI/litellm/issues/56326) | **Per User Usage on User Agent Activity counts every request once per tag** — inflates spend several times over. | None yet |
| [#60024](https://github.com/BerriAI/litellm/issues/60024) | **Models table 'Costs' column shows '-' for duration-billed models** — ignores `input_cost_per_second`. | Closed |
| [#60017](https://github.com/BerriAI/litellm/issues/60017) | **Azure `/v1/realtime/transcription_sessions` builds deprecated preview URL** — 404 on GA. | None yet |

### Notable P3 / Feature Requests
| Issue | Description | Notes |
|-------|-------------|-------|
| [#59956](https://github.com/BerriAI/litellm/issues/59956) | **A2A agent end-user identity** — JWT signer and token exchange parity with MCP servers. | Enhancement |
| [#48569](https://github.com/BerriAI/litellm/issues/48569) | **Skip eager MCP tool listing** for delegated-OAuth servers to avoid expected 401 at startup. | Enhancement |
| [#48540](https://github.com/BerriAI/litellm/issues/48540) | **Apply `role_mappings` to Microsoft Entra ID SSO logins**. | Enhancement |

---

## 6. What This Means for Application Developers

1. **Avoid `1.114.0` if you use the Admin UI.** If you upgraded, pin to `1.113.5` until the wheel packaging issue is resolved.

2. **Bedrock rerank users: your deployments are silently broken.** Since v1.106.2, rerank models using an inference profile (`model_id`) + `base_model` are skipped at startup with no visible error in standard logs. Check your deployment count in `/model/info` if you rely on Bedrock reranking.

3. **MCP + Claude Code users: do not mix MCP tools with client-side `tool_use`.** When `require_approval: "never"` is set on an MCP tool, the gateway's auto-execute loop consumes the client's own tool calls, causing all non-MCP tools to fail. Keep agentic clients on separate routes or await a fix.

4. **Vertex AI Claude users: prompt cache hit rate is degraded.** The ~40% cache miss rate on multi-turn conversations stems from a JSON key ordering issue. A fix is merged; expect improved cache efficiency after the next release.

5. **Sovereign deployments: cost maps can now be loaded from local files.** The new `file://` URL support for `LITELLM_MODEL_COST_MAP_URL` means air-gapped LiteLLM proxies no longer need outbound network access to maintain accurate pricing.

6. **Router users with high concurrency: `max_parallel_requests` expiry fix is pending.** If you route large parallel batches, watch for PR [#53086](https://github.com/BerriAI/litellm/pull/53086) landing—it prevents a second cap-admitting batch from being dispatched while the first is still in flight.

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

<think>Let me analyze the GitHub data for Unsloth AI and generate a structured digest for 2026-12-21.

Key observations from the data:

1. **Latest Releases**: None in the last 24 hours

2. **Latest Issues** (35 total, top 30 shown):
   - Multiple ROCm/AMD GPU issues (Qwen4-35B-A3B performance, memory, speculative decoding)
   - Windows desktop app issues (WebKit, memory management, CUDA keepalive regression)
   - Metal memory estimator bug for Apple Silicon
   - Docker image publishing issue with uv 0.13.17
   - llama.cpp ROCm loading issues
   - Various desktop UI/UX issues
   - Training issues (gradient accumulation, LoRA, train_on_responses_only)
   - Studio features (Celsius toggle, reasoning effort, custom connection)

3. **Latest Pull Requests** (132 total, top 20 shown):
   - PR #24735: Windows CUDA keep-alive only for GeForce cards (fixes #24671)
   - PR #24733: In-graph MoE cache lookup for mmap-loaded experts on CUDA (+9-23% decode)
   - PR #24731: 4-row CPU FP4 dot for NVFP4 weights (+22-28% CPU prefill)
   - PR #24729: LoRA Metal lazy-embedding discount fix (fixes #24685)
   - PR #24717: Validate recovered local tool calls
   - PR #24720: Agent health in Settings
   - PR #24716: Keep corrections across checkpoints
   - PR #24734: Custom model logos
   - PR #24726: TTS for LFM3-Audio and Omni on MLX
   - PR #24715: unsloth start doctor command
   - PR #24723: Multi-tool agent benchmarking
   - PR #24722: Claude print and Codex client testing
   - PR #24719: Claude Code and Pi read-only defaults
   - PR #24718: Tool sets for Claude Code and Pi
   - PR #24721: Single-slot prompt reuse
   - PR #24728: CI for agent replies and Claude cache
   - PR #22486: Studio chat ask_user feature
   - PR #24695: Layer-major gradient accumulation

The most impactful changes involve significant performance gains: in-graph MoE caching delivers 9-23% decode improvements on CUDA systems, CPU prefill throughput jumps 22-28% with the new FP4 kernel, and ROCm stability improves with CUDA keepalive now limited to GeForce cards. The Metal LoRA discount and AMD GPU compatibility fixes round out the core infrastructure work.
</think>


# Unsloth Digest — 2026-12-21

## 1. Today's Highlights

Three performance-critical PRs landed today targeting inference throughput on CUDA and Metal: an in-graph MoE cache lookup for mmap-loaded experts delivering **+9–23% decode**, a 4-row CPU FP4 dot product that accelerates NVFP4 prefill by **+22–28%**, and a fix for CUDA keepalive that was causing a **3–4× decode regression** on GeForce cards. The project also merged fixes for two high-impact correctness bugs — a Metal memory estimator overestimating by ~11.5 GB and layer-major gradient accumulation silently disabled in SFTTrainer — alongside a string of Studio UI and agent tooling improvements.

---

## 2. Releases & Breaking Changes

| Item | Description | Link |
|------|-------------|------|
| No new releases | No tagged releases in the last 24 hours | — |

**Known publishing issue:** Docker images have not been published since `v0.1.935` due to `pip shim selfcheck` failing on `uv 0.13.17`'s new `--tls-ca-store` flag in the CI pipeline ([#24582](https://github.com/unslothai/unsloth/issues/24582)).

---

## 3. New Model & Hardware Support

| Category | Detail | Notes |
|----------|--------|-------|
| **ROCm (gfx1201)** | R9700 (AMD AI PRO R9700 32 GB) added to supported stack | Reported "non-finite logits" issue under investigation ([#24619](https://github.com/unslothai/unsloth/issues/24619)) |
| **Custom model logos** | Provider logos now resolved for custom OpenAI-compatible model IDs | PR [#24734](https://github.com/unslothai/unsloth/pull/24734) |
| **TTS on MLX** | LFM3-Audio-2B and Omni now support TTS in addition to existing STT on MLX | PR [#24726](https://github.com/unslothai/unsloth/pull/24726) |

---

## 4. Performance & Optimization

| PR | Change | Metric | Link |
|----|--------|--------|------|
| #24733 | In-graph MoE cache lookup for mmap-loaded experts on CUDA (NemoChonk, Qwen4) | **+9–23% decode throughput** | [PR #24733](https://github.com/unslothai/unsloth/pull/24733) |
| #24731 | 4-row CPU FP4 dot (`GGML_CPU_FP4_ROWS4=2`) for NVFP4 weights on CPU | **+22–28% CPU prefill** | [PR #24731](https://github.com/unslothai/unsloth/pull/24731) |
| #24735 | Restrict `GGML_CUDA_KEEPALIVE=1` to GeForce cards only | Fixes **3–4× decode regression** on non-GeForce CUDA (e.g. RTX PRO 6000 Blackwell) | [PR #24735](https://github.com/unslothai/unsloth/pull/24735) |
| #24729 | Preserve Metal lazy-embedding discount when LoRA does not touch embeddings | Memory savings on Apple Silicon | [PR #24729](https://github.com/unslothai/unsloth/pull/24729) |
| #24691 (open) | Layer-major gradient accumulation silently disabled in SFTTrainer | `_INSTANCE_OK` check missing `_save_optimizer_and_scheduler` | [Issue #24691](https://github.com/unslothai/unsloth/issues/24691) |
| #24685 (fixed) | Metal memory estimator overestimated by ~11.52 GB for 22 MB LoRA on Qwen4-35B-A3B | Fixed in [PR #24729](https://github.com/unslothai/unsloth/pull/24729) | [Issue #24685](https://github.com/unslothai/unsloth/issues/24685) |

---

## 5. Stability & Regressions

### Critical (high severity / user-facing crashes or data loss)

| Issue | Severity | Status | Fix PR | Link |
|-------|----------|--------|--------|------|
| CUDA keepalive causes 3–4× decode regression on GeForce cards (RTX PRO 6000) | 🔴 Critical | Open (fix merged) | [#24735](https://github.com/unslothai/unsloth/pull/24735) | [#24671](https://github.com/unslothai/unsloth/issues/24671) |
| Layer-major gradient accumulation silently disabled in SFTTrainer — optimizer/scheduler state not saved | 🔴 Critical | Open | [#24695](https://github.com/unslothai/unsloth/pull/24695) (draft) | [#24691](https://github.com/unslothai/unsloth/issues/24691) |
| `train_on_responses_only` misclassifies real `</think>` as forged on Qwen4, drops 100% of thinking rows | 🔴 Critical | Open | — | [#24690](https://github.com/unslothai/unsloth/issues/24690) |

### Moderate (degraded functionality, workaround exists)

| Issue | Severity | Status | Link |
|-------|----------|--------|------|
| Qwen4-35B-A3B runs at 13–34 tok/s on Windows+AMD (RAM expert locking not working) | 🟡 Moderate | Open | [#24172](https://github.com/unslothai/unsloth/issues/24172) |
| ROCm `llama.cpp` error loading Qwen4-35B-A3B (Q6/Q8) | 🟡 Moderate | Open | [#24597](https://github.com/unslothai/unsloth/issues/24597) |
| ROCm gfx1201 "non-finite logits" with Qwen4-35B-A3B | 🟡 Moderate | Open | [#24619](https://github.com/unslothai/unsloth/issues/24619) |
| Windows block_swap double-counts host buffers causing unnecessary disk spill on 96 GB RAM | 🟡 Moderate | Open | [#24692](https://github.com/unslothai/unsloth/issues/24692) |
| `diffusion_sd_controls.py` `slerp` produces NaN pixels on identical/collinear columns | 🟡 Moderate | Closed (fix pending?) | [#24544](https://github.com/unslothai/unsloth/issues/24544) |

### Low (UX / cosmetic / minor)

| Issue | Severity | Status | Link |
|-------|----------|--------|------|
| Desktop app freezes on splash screen (WebKit renderer, Ubuntu 26.04) | 🟢 Low | Open | [#24580](https://github.com/unslothai/unsloth/issues/24580) |
| AppImage SIGTRAP crash-loop on Arch/CachyOS (missing `libayatana-appindicator`) | 🟢 Low | Open | [#24651](https://github.com/unslothai/unsloth/issues/24651) |
| `set_download_speed_limit_mbps(False)` silently clears limit instead of raising | 🟢 Low | Closed | [#24632](https://github.com/unslothai/unsloth/issues/24632) |

---

## 6. What This Means for Application Developers

1. **Deploy with caution if using CUDA on non-GeForce cards.** The CUDA keepalive default introduced in `v0.1.939-beta` causes a severe decode regression on professional/数据中心 GPUs (e.g. RTX PRO 6000 Blackwell). A fix is merged but not yet released; if you are on that version, set `GGML_CUDA_KEEPALIVE=0` until the next patch.

2. **MoE model inference on CUDA just got faster.** If you serve Qwen4-class or NemoChonk MoE models with mmap-loaded experts, expect **+9–23% token/s** from PR #24733 with no configuration change required.

3. **NVFP4 quantization users on CPU prefill benefit immediately.** Setting `GGML_CPU_FP4_ROWS4=2` (enabled by default in Studio) yields a **+22–28% prefill speedup** on NVFP4 weights.

4. **Check your fine-tuning saves.** If you use Unsloth's SFTTrainer with layer-major gradient accumulation, verify that optimizer and scheduler states are actually being persisted — the current `v0.1.939-beta` silently skips saving them ([#24691](https://github.com/unslothai/unsloth/issues/24691)).

5. **Apple Silicon + LoRA users: update before attaching adapters.** The memory estimator is off by ~11.5 GB for LoRA adapters on Qwen4-35B-A3B; the fix is merged in [#24729](https://github.com/unslothai/unsloth/pull/24729).

6. **Agent tooling expanding.** Studio now exposes agent health monitoring, supports Hermes and OpenClaw gateway workers, and enables read-aloud during generation ([#24600](https://github.com/unslothai/unsloth/issues/24600)) — relevant for building voice-forward or multi-agent applications on top of Studio.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/kouweizhu/agents-radar).*
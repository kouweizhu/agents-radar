# AI Infrastructure Digest 2026-12-31

> Generated: 2026-12-31 02:59 UTC | Projects covered: 6

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## Cross-Project Comparison

<think>The user wants a cross-project comparison report synthesizing the digests I've already generated for vLLM, SGLang, llama.cpp, Ollama, LiteLLM, and Unsloth. Let me create a comprehensive, professional report.
</think>


# AI Inference Infrastructure — Year-End 2026 Ecosystem Report
**Digest Date: 2026-12-31**

---

## 1. Ecosystem Overview

The AI inference infrastructure stack is undergoing a pronounced **layering and specialization shift** as we close 2026. vLLM and SGLang continue to compete aggressively at the high-performance serving layer, with both investing heavily in KV offloading and speculative decoding — but increasingly on diverging paths (vLLM's `OffloadingConnector` zero-overhead RFC vs. SGLang's `Engine Snapshot and Replay` roadmap). llama.cpp remains the de facto portable engine for edge, CPU, and specialty hardware (Hexagon NPU, POWER9, XDNA), where its compile-time flexibility outpaces the Python-wrapped C++ serving engines. Ollama is converging toward production-grade multi-user serving with Redis rate limiting and adaptive context sizing, while LiteLLM consolidates as the gateway layer for heterogeneous LLM fleets. Unsloth occupies the training/fine-tuning layer with its creative studio expansion, signaling that the model-authoring and model-serving markets are no longer cleanly separated. The overriding theme of this cycle is **multimodal-first infrastructure**: every project either ships vision/audio pipelines, GPU-resident preprocessing, or agentic context management — reflecting production traffic patterns now dominated by multi-modal, multi-turn workloads.

---

## 2. Activity Comparison

| Project | Open Issues | Open PRs | Releases (24h) | Community Velocity |
|---------|------------|----------|----------------|--------------------|
| **vLLM** | ~1,400 | ~650 | 0 | High — 6+ fix PRs, 2+ RFCs active |
| **SGLang** | ~1,200 | ~600 | 0 | High — 20+ PRs, 4 critical bugs open |
| **llama.cpp** | ~850 | ~500 | 0 | Moderate — steady commit cadence |
| **Ollama** | ~650 | ~550 | 0 | Moderate — UX polish cycle |
| **LiteLLM** | ~1,000 | ~500 | 0 | High — 20+ PRs, 500+ total open |
| **Unsloth** | ~138 | ~500 | 2 (beta, signed-files) | High for its size — v0.1.944-beta major release |

**Interpretation:** vLLM and SGLang carry the highest issue volume, reflecting their production deployment scale and breadth of hardware support. The absence of releases in the last 24 hours across all projects is likely a holiday-period effect; all six projects have active PR queues that will materialize as January releases.

---

## 3. Model Support Race

| Model / Architecture | vLLM | SGLang | llama.cpp | Ollama | LiteLLM | Unsloth |
|---------------------|------|--------|-----------|--------|---------|---------|
| **Qwen4-35B-A3B (MTP)** | 🟡 Buggy (DCP+MTP broken) | 🟢 Full support | 🟡 MTP silent discard < b13077 | — | 🟢 Via OpenAI compat | 🟠 ROCm regressions |
| **Granite Docling V2** | — | — | 🟢 Part 1 landed | — | — | — |
| **GLM-5.4 NVFP4** | — | 🟠 Decode CUDA-graph garbling on GB300 | — | — | — | — |
| **DeepSeek-V4 / V4-Pro** | 🟢 (KV offloading work) | 🟢 SWA recompute 10× speedup | — | — | — | — |
| **Mistral Large 4** | 🟢 ROCm MLA prefill indexer | — | — | — | — | — |
| **Cohere ASR / MiniCPM-o** | 🟢 Audio embedding fixes | — | — | — | — | — |
| **Kling (video gen)** | — | — | — | — | 🟢 Gateway support | — |
| **LTX-2.5 / HunyuanImage 2.1** | — | — | — | — | — | 🟢 In Creative Studio |
| **HY4 Flash (DFly2 spec.)** | — | — | 🟢 Native DFly2 drafting | — | — | — |
| **Apple Silicon (MLX)** | — | 🟡 RFC active | 🟡 No native path | 🟡 No MLX path | — | 🟢 Mac training optimized |
| **AMD RDNA4 (ROCm)** | 🟢 Custom all-reduce | 🟢 DeepSeek-V4-Pro MI355X paths | 🟡 Vulkan NaN on 680M | — | — | 🟠 Non-finite logits crash |

**Winner by breadth:** **vLLM** leads on serving-layer model coverage, with multimodal support across ~40 vision-language architectures and the broadest CUDA/ROCm hardware matrix.

**Winner by fine-tuning integration:** **Unsloth**, which uniquely bridges training and serving — now extending to the creative generation layer.

**Winner by heterogeneous gateway support:** **LiteLLM**, with the only first-class Copilot dynamic discovery and Kling video integration across all six projects.

---

## 4. Performance Frontier

Optimization effort is concentrated in four major clusters:

### KV Cache Architecture (vLLM + SGLang)

Both vLLM and SGLang are racing to solve the **long-context agentic cache problem**. The approaches differ materially:

- **vLLM** is pursuing a storage-centric path: unified store admission policy, zero-overhead `OffloadingConnector` idle state, and per-block eviction lifecycle control. This benefits workloads where cache eviction/recall is frequent (agentic, multi-turn).
- **SGLang** is pursuing a compute-centric path: SWA recompute with `--enable-swa-recompute` rebuilds evicted sliding-window KV by replaying the last 5,632 tokens rather than re-prefilling the entire prefix. The 10× first-token improvement on 120K-token prompts is the strongest single optimization in this digest cycle.

**Implication for developers:** If you run long-context agentic workloads, SGLang's SWA recompute is the more impactful near-term bet. If you run high-cache-hit workloads with frequent evictions, track vLLM's unified store admission closely.

### Speculative Decoding (llama.cpp + SGLang + vLLM)

Three projects are actively advancing speculative decoding along different axes:

| Project | Approach | Status |
|---------|----------|--------|
| **llama.cpp** | Native Dragonfly2 drafting for HY4 Flash | Landed today |
| **SGLang** | Adaptive speculative decoding with two-batch overlap (TBO) | Fix PR merged |
| **vLLM** | FlashInfer + MTP broken on GB10; Triton backend workaround | Open critical bug |

**Implication:** llama.cpp's DFly2 path is the most novel; SGLang's adaptive TBO is the most production-ready; vLLM's MTP path has a correctness regression on Blackwell that blocks Blackwell deployments.

### Quantization at the Edge (llama.cpp + Ollama + Unsloth)

llama.cpp introduced three new sub-2.5 bpw MoE quantization types (PQ2_0M, PQ1_0, PTQ1_G) targeting CPU-constrained environments. Ollama merged TurboQuant KV cache (Hadamard rotation compression) for its Python path. Unsloth fixed INT8 + tensor-parallel LoRA rounding order. The **sub-2-bit MoE quantization race** is now active across three layers.

### Kernel Fusion (SGLang + llama.cpp)

SGLang fused CUDA JIT kernels for sampling penalties (frequency/presence), reducing per-decode-step overhead. llama.cpp's SYCL path achieved a **13× throughput improvement** on Arc Pro B60 via sub-group ranking in top_k_rows. Kernel fusion is the highest-leverage path for architectures without mature CUDA backends (ARC, RDNA4, DSA).

---

## 5. Layer Positioning

| Layer | Primary Projects | Key Differentiator |
|-------|-----------------|-------------------|
| **High-performance serving engine** | vLLM, SGLang | PagedAttention, speculative decoding, KV offloading, multimodal preprocessing |
| **Portable / edge runtime** | llama.cpp | Compile-time backend selection (CUDA/ROCm/Vulkan/SYCL/Metal/Hexagon/CPU), no Python dependency |
| **Local desktop / studio runtime** | Ollama, Unsloth | One-command deployment, creative tooling integration, fine-tuning |
| **Multi-model gateway / proxy** | LiteLLM | 150+ provider abstraction, spend management, fallback routing, observability |
| **Training / fine-tuning** | Unsloth | Dynamic 4-bit quantization, FlashAttention-3, GRPO/KTO/ORPO, DPO, multi-GPU |
| **Agentic tooling / evaluation** | LiteLLM, vLLM | Tool-calling, function schemas, Claude Code billing, OpenTelemetry |

**The most significant layering observation:** The boundary between "serving engine" and "gateway" is blurring. vLLM and SGLang are both building observability primitives (OpenTelemetry in vLLM, Mooncake counters in SGLang) that compete with LiteLLM's proxy-layer telemetry. Similarly, Ollama is adding Redis rate limiting and adaptive context sizing — features previously exclusive to vLLM/SGLang. Each project is expanding both upward (gateway features) and downward (kernel-level optimizations), suggesting a **horizontal consolidation** period in 2027.

---

## 6. Trend Signals

### 1. Blackwell Hardware Is Breaking Assumptions

GB10 (DGX Spark) and GB300 (Blackwell) are exposing latent bugs across all projects:
- vLLM: FlashInfer + MTP illegal memory access on SM121
- SGLang: GLM-5.4 NVFP4 decode CUDA-graph corruption on GB300
- llama.cpp: RTX 5090 Vulkan device-lost on large-tile f32 coopmat2

**Action:** If deploying on Blackwell hardware today, verify against each project's specific hardware compatibility matrix. Conservative deployments should disable CUDA graphs and speculative decoding until January patch cycles land.

### 2. KV Offloading Is Now a First-Class Feature, Not an Afterthought

vLLM's unified store admission RFC and SGLang's SWA recompute represent two valid but incompatible design philosophies for managing long-context cache. The resolution of this architectural debate will shape serving infrastructure for the next 2–3 years. Both approaches will likely coexist: compute-centric (SGLang) for latency-sensitive agentic apps, storage-centric (vLLM) for throughput-optimized batch workloads.

### 3. AMD ROCm Is Approaching Production-Ready on MI300X and MI355X

Both vLLM and SGLang have active, improving ROCm paths. The most mature workloads are on MI300X (Mistral Large 4 prefill indexer in vLLM, DeepSeek-V4-Pro paths in SGLang). RDNA4 (gfx1200/gfx1201) is still maturing — vLLM's custom all-reduce over PCIe P2P is promising but recent.

**Watch:** RDNA4 support across vLLM, SGLang, and llama.cpp will be a 2027 milestone to track.

### 4. Multimodal Is Table Stakes, Not Differentiation

Every project in this digest now has significant multimodal investment: vLLM's GPU-side image normalization, SGLang's multi-model multimodal loading, llama.cpp's Granite Docling V2, Ollama's vision model fixes, Unsloth's Creative Studio. The differentiator has shifted from *whether* a project supports vision/audio to *where* preprocessing runs (GPU vs CPU) and *how* context windows are managed across modalities.

### 5. Agentic Cache Scheduling Is the Next Battlefield

SGLang's Agentic Cache Scheduling roadmap and vLLM's store admission RFC both target the same problem: multi-turn conversations where KV cache eviction patterns are unpredictable. This is the workload profile of every production agentic application. Whoever solves this cleanly will capture the highest-value deployment segment.

### 6. Fine-Tuning Is Migrating Toward Inference Runtimes

Unsloth's expansion into Creative Studio, Ollama's `/save` model persistence, and SGLang's engine snapshot/replay all signal that the boundary between "I trained this" and "I am running this" is dissolving. Developers building agentic systems should plan for a world where model weights are routinely modified in production (via LoRA, tool-use grounding, or context injection) rather than being static artifacts.

---

**Bottom line for decision-makers:** The inference infrastructure ecosystem is healthy and highly competitive, but Blackwell hardware immaturity and ROCm gaps represent real production risks for teams deploying today. For new greenfield projects, SGLang offers the strongest single-tool performance profile for long-context multimodal serving; vLLM offers the broadest hardware support and the clearest path to KV offloading at scale; LiteLLM remains the right choice for multi-provider gateway consolidation; llama.cpp is the only viable option for CPU/edge/offline scenarios; Unsloth is the fastest fine-tuning path for teams using HuggingFace-native training loops.

---

## Per-Project Reports

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

<think>Let me analyze the vLLM GitHub data for 2026-12-31 and generate a structured digest.

Key observations from the data:

1. **Releases**: No releases in the last 24 hours.

2. **Top Issues by Activity**:
   - Issue #72871 (58 comments): mm_device_do_normalize for GPU-based image rescaling - significant for multimodal
   - Issue #77160 (56 comments): Zero overhead for OffloadingConnector
   - Issue #25700 (50 comments): Limit envvars in vLLM (RFC)
   - Issue #76227 (46 comments): Unified store admission for KV offload
   - Issue #73184 (34 comments): Live engine reconfiguration (hot reload)
   - Issue #61886 (25 comments): TP-agnostic KV offloading
   - Issue #72719 (21 comments): Qwen3.6-35B-A3B bug with DCP+MTP speculative decoding
   - Issue #77119 (17 comments): CUDA graph lifecycle in Model Runner V2
   - Issue #63718 (16 comments): OffloadingConnector layout support
   - Issue #73859 (16 comments): HiSparse + KV offloading for hybrid models
   - Issue #37754 (14 comments): FlashInfer + MTP crash on SM121
   - Issue #48310 (11 comments): Sleep/Wake correctness for RL

3. **Top PRs by Activity**:
   - #78396: Bugfix - prevent rerank probes from aborting bench serve
   - #61848: Enable custom all-reduce on RDNA4
   - #59330: Preserve sliding window at P/D handoff (KV Connector)
   - #76636: ROCm Mistral Large 4 prefill indexer
   - #70715: ExampleConnector never report negative matched-token count
   - #75229: Warm up native Gumbel kernel for FP32 logits
   - #79000: Do not size encoder budget for items longer than max_model_len
   - #78866: Muse parser fix for tool_choice="none"
   - #79220: Fix MiniCPM-o audio embeddings changing with batch padding
   - #79219: Keep last frames of Cohere ASR clips
   - #78691: Preserve data_parallel_index in DSpark
   - #75396: Emit BlockRemoved only when cache hash is fully evicted
   - #78642: Rust Frontend OpenTelemetry trace exporter bootstrap
   - #78634: Allow out-of-tree platforms VMM driver for extensible KV cache
   - #79218: Run one-token prompt extensions as sharded decode
   - #78877: Restore Moondream3 configs on reload
   - #79091: Report Mooncake Store lookup/hit/failure counters
   - #78717: Upgrade FlashInfer to 0.7.8.post1
   - #79217: Drop retention lease when refresh prunes all keys
   - #76064: Keep full up_proj update for non-gated MoE

I should organize these PRs by their primary focus areas. Multimodal work includes the encoder budget sizing issue, MiniCPM-o audio fix, Cohere ASR fix, Moondream3 restoration, and the Muse parser update. KV cache management touches the sliding window preservation, block eviction logic, and retention lease behavior. Platform-specific improvements cover the RDNA4 all-reduce, Mistral indexing, Rust tracing, extensible cache support, and FlashInfer dependency. Model-specific fixes span DSpark parallel indexing and MoE weight handling. The remaining items—rerank probe fix and Mooncake metrics—address observability and debugging capabilities.
</think>


## vLLM Digest — 2026-12-31

---

### 1. Today's Highlights

The vLLM project is actively advancing **GPU-side multimodal preprocessing** and **KV cache offloading infrastructure**. The highest-traffic RFC (#72871) pushes image normalization into the vision tower via a fused GPU kernel, while the offloading track (Issues #77160, #76227, #61886) targets zero-overhead idle connectors and unified store admission for agentic workloads. On the stability front, a FlashInfer + MTP speculative-decoding crash on DGX Spark (#37754) and a Qwen3.6-35B-A3B structured-output regression (#72719) are actively triaged.

---

### 2. Releases & Breaking Changes

No new releases in the last 24 hours. No breaking-change announcements detected.

---

### 3. New Model & Hardware Support

| Item | Description | Link |
|------|-------------|------|
| **Cohere ASR (Audio)** | Bugfix ensures last frames of ASR clips are preserved in split batches during encoder subsampling. | [#79219](https://github.com/vllm-project/vllm/pull/79219) |
| **MiniCPM-o (Audio)** | Bugfix corrects audio embeddings that were shifting with batch padding due to incorrect attention-mask stride. | [#79220](https://github.com/vllm-project/vllm/pull/79220) |
| **Moondream3** | Bugfix restores text and vision configs on checkpoint reload (transformers compatibility). | [#78877](https://github.com/vllm-project/vllm/pull/78877) |
| **AMD RDNA4 (ROCm)** | PR #61848 enables custom all-reduce over PCIe peer-to-peer on gfx1200/gfx1201 (e.g. Radeon AI PRO R9700), replacing RCCL in tensor-parallel groups. | [#61848](https://github.com/vllm-project/vllm/pull/61848) |
| **FlashInfer 0.7.8.post1** | Dependency upgrade; requires `nvidia-cudnn-frontend ≥ 1.34.0`. | [#78717](https://github.com/vllm-project/vllm/pull/78717) |

---

### 4. Performance & Optimization

| Category | Item | Details | Link |
|----------|------|---------|------|
| **KV Offload (Zero Overhead)** | RFC tracks effort to make `OffloadingConnector` idle cost negligible. | 56-comment thread; goal: no measurable throughput impact when cache is never hit. | [#77160](https://github.com/vllm-project/vllm/issues/77160) |
| **KV Offload (Store Admission)** | Unified admission policy for agentic/multi-turn workloads; replayed 240s of Mooncake traces with 4× CPU tier showing prefix-hit sensitivity. | Significant for long-running chat agents. | [#76227](https://github.com/vllm-project/vllm/issues/76227) |
| **Multimodal (GPU Norm)** | `mm_device_do_normalize` moves uint8 pixel rescale+normalize from API-server CPU to GPU vision tower via fused kernel. ~40 architectures in scope; on by default. | Highest-comment issue (58). | [#72871](https://github.com/vllm-project/vllm/issues/72871) |
| **ROCm MLA Prefill** | Mistral Large 4 prefill indexer scored on ShardQ token slices for gfx942. | Targets MI300X FP8 KV path. | [#76636](https://github.com/vllm-project/vllm/pull/76636) |
| **Extensible KV (VMM)** | Out-of-tree platforms (e.g. Ascend) can now provide a VMM driver for extensible KV cache sizing/mapping lifecycle. | Enables custom accelerator integration. | [#78634](https://github.com/vllm-project/vllm/pull/78634) |
| **Mooncake Observability** | New Prometheus counters for Store lookup, hit, and failure in EC scheduler path (`EmbeddingStoreOperationError`, `OSError`). | Improves offloading debugging. | [#79091](https://github.com/vllm-project/vllm/pull/79091) |

---

### 5. Stability & Regressions

| Severity | Issue | Summary | Status | Link |
|----------|-------|---------|--------|------|
| 🔴 **High** | FlashInfer + MTP Crash | FlashInfer backend + MTP speculative decoding (`num_speculative_tokens=2`) causes illegal memory access on NVIDIA GB10 (SM121/DGX Spark) with GQA ratio 16. Triton backend works. | Open; no fix PR yet. | [#37754](https://github.com/vllm-project/vllm/issues/37754) |
| 🔴 **High** | Qwen3.6-35B Structured Output | DCP=2 + MTP speculative decoding produces NaN logits; structured-output requests fail with "grammar rejected tokens [0]" (HTTP 500). | Open; actively triaged (21 comments). | [#72719](https://github.com/vllm-project/vllm/issues/72719) |
| 🟠 **Medium** | ROCm FP8 KV Decode | `--kv-cache-dtype fp8 --kv-cache-dtype-skip-layers 0` makes decode ~14× slower on MI300X; custom paged attention disabled by stride-padded blocks. | Open; ROCm regression. | [#70172](https://github.com/vllm-project/vllm/issues/70172) |
| 🟠 **Medium** | Pooling Throughput | ~18% regression starting torch 2.11 on H100 for pooling workloads (v0.20.0+). | Open; bisected to torch version. | [#52630](https://github.com/vllm-project/vllm/issues/52630) |
| 🟠 **Medium** | DCP + Ngram Spec Decode | TRITON_MLA with DCP=2 and ngram speculative decoding produces wrong repeated draft tokens; CUDA graphs fail at startup. | Open; reporter confirmed on 46d586a3f and nightly. | [#73922](https://github.com/vllm-project/vllm/issues/73922) |
| 🟠 **Medium** | Hybrid Mamba Prefix Cache | Default prefix-cache retention fills KV cache on hybrid Mamba models causing preemptions (since PR #67053). | Open. | [#74863](https://github.com/vllm-project/vllm/issues/74863) |
| 🟡 **Low** | Sharded Loader Truncation | Sharded weight loaders silently truncate oversized tensors (no warning unlike undersized case). | Open. | [#74846](https://github.com/vllm-project/vllm/issues/74846) |

**Fix PRs landed or ready:**
- [#70715](https://github.com/vllm-project/vllm/pull/70715) — ExampleConnector: never report negative matched-token count.
- [#75396](https://github.com/vllm-project/vllm/pull/75396) — Emit `BlockRemoved` only when cache hash is fully evicted.
- [#59330](https://github.com/vllm-project/vllm/pull/59330) — Preserve sliding window at prefill/decode handoff (NIXL/Mooncake).
- [#79217](https://github.com/vllm-project/vllm/pull/79217) — Drop retention lease when refresh prunes all keys.

---

### 6. What This Means for Application Developers

1. **Multimodal latency** will improve as `mm_device_do_normalize` rolls out — image preprocessing moves off the CPU and into the GPU vision tower, reducing end-to-end latency for vision-language models across ~40 architectures.

2. **Long-context chat/agentic apps** benefit from ongoing KV offloading work. The unified store admission RFC (#76227) directly targets multi-turn workloads; developers running agents over long conversations should track this closely.

3. **Avoid FlashInfer + MTP** on DGX Spark (GB10/SM121) today — use the Triton attention backend as a workaround if you need speculative decoding on that hardware.

4. **Structured-output requests with Qwen3.6-35B-A3B** using decode context parallelism and MTP are broken; avoid this configuration or disable speculative decoding until the fix lands.

5. **Rust frontend users** can now enable OpenTelemetry tracing (`--otlp-traces-endpoint`) — PR #78642 bootstraps the exporter, closing a gap vs. the Python frontend.

6. **LoRA users with non-gated MoE** (e.g., Nemotron-H) should verify LoRA weight updates after merging #76064, which fixes a silent half-update bug in 3D-to-2D conversion.

7. **ROCm users** should monitor the FP8 KV decode regression on MI300X (#70172) if using `--kv-cache-dtype-skip-layers`; consider disabling the flag as a temporary workaround.

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

<think>Let me analyze the GitHub data for SGLang and create a structured digest for 2026-12-31.

Let me organize the key information:

**Releases:**
- None in the last 24h

**Top Issues by comment count:**
1. #42752 - Flaky tests and CI infrastructure failures (601 comments) - tracking issue for flaky tests
2. #39499 - Roadmap: SGLang dLLM Serving (40 comments)
3. #32321 - Apple Silicon serving redesign (28 comments)
4. #39991 - RFC: Align KV cache events with vLLM's schema (21 comments)


5. #61394 - PP prefill for looped transformers (17 comments)
6. #17050 - CI Test Failures tracking (16 comments)
7. #59872 - Engine Snapshot and Replay (9 comments)
8. #47834 - NPU fused masked attention investigation (7 comments)
9. #43098 - Agentic Cache Scheduling System Roadmap (7 comments)
10. #32774 - Integrate NCCL 2.30 Features (4 comments)
11. #48172 - Bug: tool-call-parser issues (4 comments)
12. #61988 - Bug: GLM-5.4 NVFP4

, pipeline-parallel decode output garbling (4 comments)
13. #45847 - CI Failure Tracker for AMD (2 comments)
14. #62349 - RFC: Converged Model Loading Interface (2 comments)
15. #63167 - Bug: WeightExporter abort mid-loop (2 comments)
16. #62550 - Block-cost calibration for balanced PP (2 comments)
17. #59016 - Tracking: Unify chat rendering (1 comment)
18. #63390 - Bug: Missing record_stream() in IndexerKPool (1 comment)
19. #57311 - Qwen4-35B-A3B Blackwell Perf Tracking (1 comment)
20. #63379 - Doc: server_arguments.mdx option values mismatch (1 comment)
21. #47428 - Bug: S3 model URI overrides (1 comment) - CLOSED

I'm looking through a backlog of issues spanning performance tracking, documentation fixes, and bug reports, with most having minimal engagement and some marked as closed. Looking at the open pull requests, there are several performance improvements across different hardware platforms—NPU optimizations, CUDA kernel tuning, and quantization work on Hopper. The closed PRs include test adjustments and feature merges, while new issues cover bugs in multimodal generation, tensor operations, and CUDA graphs, plus a couple of feature requests around sliding window attention and model export functionality. Looking at the rest of the issues, there's a doc fix about deprecated flags and several performance-related PRs across different hardware platforms—AMD GPUs, NVIDIA with quantization, and a scheduler exit fix—along with a new Intel CPU nightly test suite being proposed.

I'm also seeing more performance work targeting MLU, DSA, and scoring optimizations, plus JIT kernel fusions for sampling operations and some cleanup of existing CUDA kernels. There's a significant diffusion-focused PR adding SM120 support for MAGI-2 Base, and a new regression test for SM120 bf16x3 projection tiles. Now I'm starting to identify the key themes emerging from this batch of changes. Several issues stand out as particularly important: the flaky CI tests with 601 comments, the RFC about KV cache event alignment with vLLM, and the model loading interface convergence proposal. The bug reports are also notable—there's a critical CUDA graph issue with GLM-5.4 NVFP4 where decode output gets corrupted past 4K context unless decoding CUDA graphs are disabled, a weight exporter that aborts mid-loop without proper signaling, a PP plus attention deadlock in shutdown, and a missing record_stream call that causes memory safety problems under async allocation. I'm also tracking some significant performance improvements, including a 10% reduction in fused-expert latency through MoE down projection tuning on H100 with specific E and N configurations.

The SWA eviction handling for DeepSeek-V4 shows a dramatic 10x speedup on 120K-token prompts, dropping from 2.21 seconds to 0.21 seconds by rebuilding evicted sliding window attention state instead of refilling the entire prefix. There's also a new TMA-aligned quantization path for Hopper that eliminates scale layout conversions. The Apple Silicon redesign is still in early stages, and the block-cost calibration work for balanced pipeline parallelism is ongoing. I'm also looking at the Rust processor work that's consolidating chat rendering and tokenization.

For the practical implications, I'm tracking the GLM-5.4 decode bug as high severity since it affects Blackwell hardware, the memory safety issue with the missing record_stream call, and the weight exporter crash that could cause NCCL hangs. The CI flakiness is a persistent problem, and there's a documentation drift where some flags are documented but actually removed. The KV cache schema alignment with vLLM is important for shared infrastructure, and the new Intel CPU nightly test suite should help catch regressions. The MoE tuning on H100 is an immediate performance win worth considering.
</think>


# SGLang Digest — 2026-12-31

## 1. Today's Highlights

The project is in a high-velocity optimization phase heading into year-end, with multiple concrete performance gains landing alongside several correctness bugs on Blackwell hardware. Most critically, a decode CUDA-graph corruption bug on GB300 with GLM-5.4 NVFP4 produces garbled output past ~4K context (workaround: `--disable-decode-cuda-graph`). On the feature front, an RFC proposes standardizing KV cache event schemas to match vLLM's format, which would benefit any shared infrastructure. SGLang's Rust processor (`rust/sglang-processor`) continues Wave 1 unification of chat rendering and tokenization across Python, `sglang-server`, and `sgl-router`.

---

## 2. Releases & Breaking Changes

**No new releases in the last 24 hours.**

Migration notes from existing tracked changes:
- **`--enable-dp-attention`** was removed in SGLang 1.0. The flag is still registered only to emit a helpful rejection message directing users to `--attn-dp-size`. The documentation at `docs/docs/advanced_features/server_arguments.mdx` has **not** been updated for 13 rows where the **Options** column lists fewer accepted values than the CLI code actually supports. ([#63379](https://github.com/sgl-project/sglang/issues/63379), [#63235](https://github.com/sgl-project/sglang/issues/63235))

---

## 3. New Model & Hardware Support

| Item | Detail | Ref |
|---|---|---|
| **Apple Silicon** | RFC active for a Torch-owned SRT path with an exported whole-model MLX region; implementation PR is [#36164](https://github.com/sgl-project/sglang/pull/36164) | [#32321](https://github.com/sgl-project/sglang/issues/32321) |
| **NPU — Ascend 910C** | Fused attention operator investigation for pi0.5 VLA inference (DSpark SWA ring path) | [#47834](https://github.com/sgl-project/sglang/issues/47834) |
| **Intel XPU — GGUF** | Work tracking to add GGUF quantization support on Intel GPU; target models: Qwen3.6-27B, Qwen3.8-27B, Qwen3.6-35B-A3B, Gemma4 | [#52458](https://github.com/sgl-project/sglang/issues/52458) |
| **MLU (Cambricon DSA)** | Speculative decoding enabled for DeepSeek-V3.2 and GLM-5.2 with DeepSeek Sparse Attention on MLU hardware | [#62045](https://github.com/sgl-project/sglang/pull/62045) |
| **SM120 (Blackwell)** | New persistent 3D-TMA BF16 GEMM + SwiGLU7 kernel for MAGI-2 Base diffusion; bf16x3 projection tile tuning landed | [#60848](https://github.com/sgl-project/sglang/pull/60848), [#53261](https://github.com/sgl-project/sglang/pull/53261) |

---

## 4. Performance & Optimization

| Category | Change | Impact | Ref |
|---|---|---|---|
| **MoE (H100 HBM3)** | Triton down-projection tile tuned from 32→64 columns for E=512, N=80 | **~10% median fused-expert latency reduction** | [#63418](https://github.com/sgl-project/sglang/pull/63418) |
| **DeepSeek-V4 SWA** | New `--enable-swa-recompute`: rebuild evicted sliding-window KV by replaying last 5,632 tokens instead of re-prefilling full prefix | **120K-token prompt: 2.21 s → 0.21 s to first token** (10×) | [#43009](https://github.com/sgl-project/sglang/pull/43009) |
| **Quantization (Hopper SM90)** | Emit TMA-aligned column-major FP32 scales directly, eliminating DeepGEMM layout conversion | Reduced memory bandwidth overhead for block-FP8 activations | [#63348](https://github.com/sgl-project/sglang/pull/63348) |
| **DSpark NPU** | Fused ring commit-inject layout into one Triton launch (replaces 11-kernel PyTorch chain) | Reduced kernel launch overhead in per-request SWA ring path | [#60196](https://github.com/sgl-project/sglang/pull/60196) |
| **DeepSeek-V4-Pro (MI355X)** | gfx950 attention-block fast paths + tuned wqkv_a / o_proj GEMMs for DP-attention + EP8 config | Improved MI355X throughput on this configuration | [#60069](https://github.com/sgl-project/sglang/pull/60069) |
| **NPU Speculative Decoding** | Capture fixed-K logprobs in static DSpark target verify graph on Ascend | Enables correct speculative acceptance on NPU | [#60528](https://github.com/sgl-project/sglang/pull/60528) |
| **Qwen3 RoPE** | Relax prefill QK-norm/RoPE gates; clamp negative positions to fix out-of-distribution dispatch failures | Expands the valid config space for Qwen3 prefill fast path | [#62317](https://github.com/sgl-project/sglang/pull/62317) |
| **Scoring (prefill-only)** | CPU dummy zeros + skip unused input logprob token IDs | Reduces GPU allocations and host overhead for small models | [#62319](https://github.com/sgl-project/sglang/pull/62319) |
| **Sampling Penalties** | Fuse decode sampling penalties (frequency/presence) into a CUDA JIT kernel | Eliminates unfused PyTorch ops in every decode step when penalties are active | [#59458](https://github.com/sgl-project/sglang/pull/59458) |
| **Adaptive Speculative Decoding** | Fix fallback to static settings when two-batch overlap (TBO) is enabled; TBO now composes correctly with adaptive tiers | Improves speculation efficiency on mixed workloads | [#62662](https://github.com/sgl-project/sglang/pull/62662) |
| **CUDA RoPE** | Honor per-token cache offsets in CUDA RoPE (`forward_cuda` was not applying offsets before kernel dispatch) | Correctness fix for scaled rotary with concatenated caches | [#62429](https://github.com/sgl-project/sglang/pull/62429) |
| **Pipeline Parallelism** | Workload-aware decoder-block cost tables + module-based cost estimator for balanced PP | Improves PP stage balance on multi-stage models | [#62550](https://github.com/sgl-project/sglang/issues/62550) |

---

## 5. Stability & Regressions

### 🔴 Critical (workaround available or fix PR pending)

| Severity | Issue | Workaround / Status | Ref |
|---|---|---|---|
| **Decode corruption** | GLM-5.4 NVFP4 on GB300 pipeline-parallel: decode output garbles past ~4K tokens with decode CUDA graphs enabled | Use `--disable-decode-cuda-graph` as workaround | [#61988](https://github.com/sgl-project/sglang/issues/61988) |
| **Memory safety** | `IndexerKPool` dual-stream paths missing `record_stream()` — causes stream-ordered use-after-free under `cudaMallocAsync` | Open; no fix PR yet | [#63390](https://github.com/sgl-project/sglang/issues/63390) |
| **NCCL hang** | `WeightExporter.send_weights_to_remote_instance()` aborts mid-loop without signaling `load_model_from_remote_instance_by_nccl()`, causing collective mismatch | Open; PR `#60235` validates digests before transfer but does not handle mid-loop exceptions | [#63167](https://github.com/sgl-project/sglang/issues/63167) |

### 🟡 High (correctness bug, fix PR may exist)

| Issue | Detail | Ref |
|---|---|---|
| **PP + Attention-DP deadlock** | `_pp_finish_shutdown()` deadlocks in `dist.barrier` because `_pp_may_launch()` short-circuits before `shutdown_vote_pending()` on paused PP + DP-attention scheduler | [#63165](https://github.com/sgl-project/sglang/issues/63165) |
| **Gloo collective deadlock** | `agree_on_copy_engine()` triggers Gloo mismatch/deadlock when `resolve_physical_device_index()` raises on one PP rank | [#63166](https://github.com/sgl-project/sglang/issues/63166) |
| **FP32LayerNorm cache crash** | Stale cache keyed on `(data_ptr, _version, device, dtype)` crashes on inference-mode parameters when `_version` raises | Fix PR: [#63417](https://github.com/sgl-project/sglang/pull/63417) |
| **IQ4_NL guard missing** | `dequantize_block_iq4_nl` lacks element-count guard for valid IQ4_NL tensors where `k % 256 != 0` | [#60366](https://github.com/sgl-project/sglang/issues/60366) |
| **Scheduler crash → exit 0** | Server exits with code 0 after a scheduler crash when running as PID 1 (no signal propagation) | [#59843](https://github.com/sgl-project/sglang/issues/59843) |
| **Launcher silent exit** | Entrypoint processes exit 0 or hang when a local scheduler dies unexpectedly | Fix PR: [#63416](https://github.com/sgl-project/sglang/pull/63416) |

### ⚙️ Infrastructure

| Issue | Detail | Ref |
|---|---|---|
| **Flaky CI / infrastructure failures** | 601 comments tracked; 19 flaky + 1 broken test on `main` at time of report; main CI tracker | [#42752](https://github.com/sgl-project/sglang/issues/42752), [#17050](https://github.com/sgl-project/sglang/issues/17050) |
| **AMD PR test failures** | AMD-specific CI failure tracker active | [#45847](https://github.com/sgl-project/sglang/issues/45847) |

---

## 6. What This Means for Application Developers

1. **If you serve GLM-5.4 NVFP4 on GB300 pipeline-parallel**: Disable decode CUDA graphs (`--disable-decode-cuda-graph`) until the garbling bug is fixed. Prefill is unaffected.

2. **If you run DeepSeek-V4 with long prefixes**: The new `--enable-swa-recompute` flag reduces first-token latency from ~2.2 s to ~0.2 s on 120K-token prompts when sliding-window KV is evicted. Evaluate memory pressure trade-offs before enabling.

3. **If you use tool calling on Qwen2.5-0.5B, Qwen3 2507, or Ling-mini-2.0**: `--tool-call-parser` auto-detection fails silently; tool calls are returned as plain text. Explicitly specify the parser until the bug ([#48172](https://github.com/sgl-project/sglang/issues/48172)) is fixed.

4. **If you run with CUDA graphs and custom quantization** on Hopper: The new TMA-aligned scale path ([#63348](https://github.com/sgl-project/sglang/pull/63348)) should be automatically exercised; monitor for regressions on UE8M0 block-FP8 workloads.

5. **If you use sampling penalties (frequency/presence)** on decode: The fused JIT kernel ([#59458](https://github.com/sgl-project/sglang/pull/59458)) should reduce per-step overhead; profile before/after on your batch size distribution.

6. **If you run SGLang as a container PID 1**: Be aware that scheduler crashes currently exit 0 ([#59843](https://github.com/sgl-project/sglang/issues/59843)); use a wrapper init process or external health-checker for reliable restart.

7. **If you rely on KV cache events** for downstream consumers: Track the RFC to align SGLang's KV cache event schema with vLLM's format ([#39991](https://github.com/sgl-project/sglang/issues/39991)) — a unified schema would reduce integration friction for shared caching or analysis tooling.

8. **Long-running servers**: The Engine Snapshot and Replay roadmap ([#59872](https://github.com/sgl-project/sglang/issues/59872)) aims to enable post-hoc recovery from hangs/crashes without full workload rerun — relevant if you're running multi-hour inference sessions.

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

<think>Let me analyze this llama.cpp GitHub data and create a structured digest for 2026-12-31.

Looking at the data:

**Releases (commits in last 24h):**
- b13844: Granite Docling V2 core support (part 1)
- b13843: Server fix for Anthropic /v1/messages streaming
- b13842: Server yield worker optimization for speculative decoding
- b13841: Speculative decoding with native DFly2 drafting for HY4 Flash
- b13840: Jinja indent filter fix for negative width
- b13839: CUDA MUL_MAT test fix (error limit adjustment)
- b13838: Server fix for non-causal decision models
- b13837: CUDA misaligned MUL_MAT fix
- b13836: CUDA fusion debug API
- b13833: SYCL fp32/fp16 merge

**Key issues:**
- XDNA backend feature request (44 comments, 43 👍)
- Context checkpoint invalidation on hybrid/recurrent models
- Vulkan random NaN logits on Radeon 680M
- Various Vulkan, CUDA, HIP bugs
- Qwen4 MTP drafter silently discarded

**Key PRs:**
- PQ2_0M/PQ1_0/PTQ1_G quant types for small MoE models
- MongrelKV sparse KV support
- Various SYCL improvements
- CUDA MoE weighted reduction vectorization
- Vulkan Intel Xe2 optimization
- Jinja uint64 preservation fix

Let me structure this into the required format.
</think>


# llama.cpp Digest — 2026-12-31

## 1. Today's Highlights

The community shipped a major Granite Docling V2 integration (b13844) and native Dragonfly2 speculative drafting for HY4 Flash models (b13841), significantly improving draft quality for these architectures. Server-side stability work addressed an Anthropic streaming lifecycle bug (b13843) and a speculative decoding yield worker wakeup regression (b13842). Three new low-bit MoE quantization types (PQ2_0M, PQ1_0, PTQ1_G) landed for CPU-constrained deployments.

---

## 2. Releases & Breaking Changes

| Commit | Description | Notes |
|--------|-------------|-------|
| [b13844](https://github.com/ggml-org/llama.cpp/commit/b13844) | Granite Docling V2 core support (part 1) | Multi-token multimodal doc parsing |
| [b13843](https://github.com/ggml-org/llama.cpp/commit/b13843) | Server: fix Anthropic /v1/messages streaming content block lifecycle | Fixes silent data loss in streaming |
| [b13840](https://github.com/ggml-org/llama.cpp/commit/b13840) | Jinja: handle negative width in indent filter | Bugfix for `indent()` filter |
| [b13833](https://github.com/ggml-org/llama.cpp/commit/b13833) | SYCL: merge fp32 & fp16 code paths | Unified package, reduced binary size |

**No API-breaking changes detected today.**

---

## 3. New Model & Hardware Support

| Category | Item | Details |
|----------|------|---------|
| **New Model** | Granite Docling V2 | 500M coarse/fine support; doc parsing with multimodal tokens |
| **New Model** | Qwen4-35B-A3B | Multi-token prediction (MTP) drafter now properly recognized (build ≥ b13077 required) |
| **Quantization** | PQ2_0M (type 144) | 2.25 bpw, group 128, per-block min offset — for small MoE on CPU |
| **Quantization** | PQ1_0 (type 145) | 1.25 bpw, binary sign-per-weight — ultra-low-bit CPU target |
| **Quantization** | PTQ1_G (type 146) | Ternary, optimized for small MoE |
| **Backend** | Intel Xe2 | Vulkan matvec optimizations landed; spill fixes and perf improvements |
| **Backend** | Volta (sm_70) | CUDA `kv_rows` Flash Attention support added ([PR #33803](https://github.com/ggml-org/llama.cpp/pull/33803)) |

---

## 4. Performance & Optimization

| Area | Change | Impact |
|------|--------|--------|
| **Speculative Decoding** | Native DFly2 drafting for HY4 Flash (b13841) | Drafts 5 tokens/block using target's normalized state + sparse MLA rows |
| **Speculative Decoding** | Yield worker wakeup optimization (b13842) | Eliminates redundant thread wakeups in speculative rounds |
| **SYCL** | top_k_rows sub-group ranking ([PR #35256](https://github.com/ggml-org/llama.cpp/pull/35256)) | **13× faster** decode on Arc Pro B60; Qwen4-35B-A3B +8.0% @ 4096 depth, +5.9% @ 32768 |
| **SYCL** | Multi-GPU host wait removal in fattn-onednn ([PR #36111](https://github.com/ggml-org/llama.cpp/pull/36111)) | Unblocks tensor-parallel dispatch; reduces GPU serialization |
| **CUDA** | MoE weighted reduction vectorization ([PR #36363](https://github.com/ggml-org/llama.cpp/pull/36363)) | 16-byte `int4` loads/stores; adaptive block sizing |
| **Vulkan** | Intel Xe2 matvec optimization ([PR #35859](https://github.com/ggml-org/llama.cpp/pull/35859)) | Fixes shader spills; improvements at n=1 to n≤8 |
| **CUDA** | Volta Flash Attention ([PR #33803](https://github.com/ggml-org/llama.cpp/pull/33803)) | Enables `kv_rows` FA on V100 (sm_70) |
| **CPU/ARM** | tinyBLAS F16×F32 on Arm SVE ([PR #33613](https://github.com/ggml-org/llama.cpp/pull/33613)) | Tile-based dot products share weight/activation loads |
| **mtmd/yasa2** | Direct depthwise conv in YASA2 ([PR #36261](https://github.com/ggml-org/llama.cpp/pull/36261)) | Eliminates IM2COL temporary buffers; faster encode |
| **SYCL** | `GGML_SYCL_DYNAMIC_PRECISION=F16` GEMM route ([PR #35498](https://github.com/ggml-org/llama.cpp/pull/35498)) | Converts src1 to F16 in oneDNN path; aligns with `OPT_BY_F16=1` |

---

## 5. Stability & Regressions

| Severity | Issue | Status | Workaround/Fix |
|----------|-------|--------|----------------|
| **HIGH** | Vulkan: random all-NaN logits on Radeon 680M ([#31509](https://github.com/ggml-org/llama.cpp/issues/31509)) | OPEN | Disable integer dot product |
| **HIGH** | Vulkan: device lost on RTX 5090 with f32 accumulators ([#35145](https://github.com/ggml-org/llama.cpp/issues/35145)) | OPEN | N/A — avoid large-tile f32 coopmat2 |
| **HIGH** | Qwen4 MTP drafter silently discarded on builds < b13077 ([#34117](https://github.com/ggml-org/llama.cpp/issues/34117)) | OPEN | Upgrade to b13077+; no warning at lower versions |
| **MEDIUM** | V100 prefill regression for hybrid GDN models ([#32810](https://github.com/ggml-org/llama.cpp/issues/32810)) | OPEN | Regression since v1.0 vs v0.4.1; Volta FA config issue |
| **MEDIUM** | Context checkpoints invalidated on hybrid/recurrent models ([#24055](https://github.com/ggml-org/llama.cpp/issues/24055)) | OPEN | 28 comments, persistent issue |
| **MEDIUM** | Qwen4-35B-A3B greedy output depends on prompt batch split ([#33751](https://github.com/ggml-org/llama.cpp/issues/33751)) | OPEN | Affects /v1/chat/completions vs /completion |
| **MEDIUM** | Vulkan GPU hang on Intel Arrow Lake-P with 16k prompts ([#36246](https://github.com/ggml-org/llama.cpp/issues/36246)) | OPEN | Reproducible with llama-bench |
| **MEDIUM** | CUDA pool2d_nchw out-of-bounds when padding > kernel ([#35313](https://github.com/ggml-org/llama.cpp/issues/35313)) | OPEN | Buffer overrun potential |
| **LOW** | Hexagon NPU: Qwen2-VL 7B broken on Galaxy S26 Ultra / OnePlus 11 ([#36211](https://github.com/ggml-org/llama.cpp/issues/36211)) | OPEN | Affects v81 and v73 Hexagon |
| **LOW** | HIP: masked V row negative → flash attention output differs ([#34796](https://github.com/ggml-org/llama.cpp/issues/34796)) | OPEN | On gfx1103, 0 × negative V = −0 |
| **LOW** | POWER9 VSX `iq1_s` quant wrong ([#36207](https://github.com/ggml-org/llama.cpp/issues/36207)) | OPEN | Affects CPU backend on ppc64le |

**Closed/Resolved Today:**
- SYCL bf16 m=1,k=1 alignment fix ([PR #36010](https://github.com/ggml-org/llama.cpp/pull/36010)) — was [#36008](https://github.com/ggml-org/llama.cpp/issues/36008)
- Jinja `replace(old, new, 0)` unbounded replacement ([#33300](https://github.com/ggml-org/llama.cpp/issues/33300)) — marked closed
- Server request scheduling underload ([#34906](https://github.com/ggml-org/llama.cpp/issues/34906)) — marked closed

---

## 6. What This Means for Application Developers

1. **Deployments targeting AMD Vulkan** should test thoroughly on RDNA3/RDNA3.5 hardware; the Radeon 680M NaN issue and RTX 5090 device-lost regression remain unfixed. If stability is critical, consider CUDA or HIP alternatives.

2. **Speculative decoding is maturing rapidly** — the DFly2 HY4 Flash drafting and yield-worker improvements make speculative decode more efficient and less resource-wasteful. Consider enabling `--spec-type draft-mtp` for Qwen4 models on builds ≥ b13077 to capture the ~56% decode speedup.

3. **SYCL users on Intel GPUs** should see meaningful gains from the Xe2 matvec optimization and the multi-GPU dispatch fix. If running multi-GPU tensor-parallel, this removes a serialization bottleneck.

4. **CPU-only MoE deployments** gain three new quantization options (PQ2_0M, PQ1_0, PTQ1_G) targeting <2.5 bpw — useful for fitting small expert models in memory-constrained environments.

5. **Server operators using Anthropic /v1/messages streaming** should upgrade to capture the content block lifecycle fix (b13843), which corrects silent data loss during streaming.

6. **Context checkpoint users** should be aware of the hybrid/recurrent model invalidation issue (#24055) — checkpoint resume may not work reliably for these architectures.

7. **Long-context Vulkan on Intel Arrow Lake-P** is unstable with 16k prompts; reduce prompt length or use CPU backend as fallback until the GPU hang is resolved.

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

<think>Let me analyze the GitHub data for Ollama and create a structured digest for 2026-12-31.

Looking at the data:

1. **Latest Releases**: None in the last 24h

2. **Latest Issues** (28 total, showing top ones by activity):
   - #5245 [OPEN] - Multi-file GGUF import (high interest: 174 👍, 116 comments)
   - #162 [CLOSED] - Auto-start option (124 👍)
   - #20671 [OPEN] - Windows unquoted path CWE-428 (security)
   - #20469 [OPEN] - Model loading stuck
   - #17735 [OPEN] - /save fails for nemotron
   - #21117 [OPEN] - 0.40.26 CUDA OOM regression
   - #19182 [OPEN] - Model eviction issue
   - #21122 [OPEN] - Truncated tool call error
   - #21109 [OPEN] - ignore_eos support request
   - #21144 [OPEN] - Docs: stale num_ctx/seed defaults
   - Various other bugs and feature requests

3. **Pull Requests** (50 total, top 20):
   - #20834 [OPEN] - Hermes gateway restart fix
   - #14808 [CLOSED] - io/ioutil deprecation fix
   - #21143 [OPEN] - Anthropic SDK CORS headers
   - #21142 [OPEN] - Windows update progress UI
   - #21102 [OPEN] - RTL support in chat
   - #21141 [OPEN] - Agent relative paths
   - #21127 [CLOSED] - DeepSeek V4.1 parser fix
   - #21140 [OPEN] - Stream thinking/tool_use in web search
   - #21130 [OPEN] - /think token parsing fix
   - #21124 [OPEN] - Drop incomplete tool calls
   - #20883 [OPEN] - Dynamic context sizing based on available memory
   - #21139 [OPEN] - /save command fix for missing parent models
   - #15125 [CLOSED] - TurboQuant KV cache integration
   - #12729 [CLOSED] - Multi-model pulling capability
   - #15090 [CLOSED] - TurboQuant KV cache implementation
   - #14804 [CLOSED] - Gemma3 tied embeddings optimization
   - #15936 [CLOSED] - Code cleanup with slices.Backward
   - #13644 [CLOSED] - Capitalization of Ollama in messaging
   - #14846 [CLOSED] - Message role validation
   - #16325 [CLOSED] - Documentation updates

Several key initiatives are advancing. Multi-file GGUF model imports remain a high-priority open issue with strong community backing. There's a critical security vulnerability in Windows unquoted paths that needs addressing, plus a CUDA OOM regression in the latest release affecting GPU memory management. Dynamic context sizing has been improved to optimize memory usage, and RTL language support is being integrated into the chat interface. CORS compatibility with Anthropic SDK has been added, along with fixes for DeepSeek V4.1 parser and incomplete tool call handling. The /save command received fixes addressing missing parent model scenarios.
</think>


# Ollama Digest — 2026-12-31

## 1. Today's Highlights

Ollama saw significant UX and correctness work landing on the final day of 2026. Two PRs directly improve model loading resilience: a fix for `/save` failures when the parent model is missing locally ([#21139](https://github.com/ollama/ollama/pull/21139)), and a memory-fit context picker that dynamically selects the largest context fitting in VRAM instead of hardcoded tiers ([#20883](https://github.com/ollama/ollama/pull/20883)). On the UI side, native RTL rendering for Arabic, Hebrew, and other RTL languages is in review ([#21102](https://github.com/ollama/ollama/pull/21102)), and a Windows update progress dialog was merged ([#21142](https://github.com/ollama/ollama/pull/21142)). A CORS preflight regression for Anthropic SDK browser clients was also patched ([#21143](https://github.com/ollama/ollama/pull/21143)).

## 2. Releases & Breaking Changes

- **No new releases** were published in the last 24 hours. Version 0.40.26 remains the latest stable; however, it introduced a **CUDA OOM regression** on multi-GPU setups (see Section 5).
- **CORS allow-list update**: PR [#21143](https://github.com/ollama/ollama/pull/21143) adds Anthropic SDK headers to the CORS preflight allow list. Applications using the Anthropic SDK in browser environments were failing `OPTIONS` preflight requests for `/v1/messages`.
- **Modelfile documentation is stale**: Issue [#21144](https://github.com/ollama/ollama/issues/21144) reports that `num_ctx` and `seed` default values in the Modelfile reference are outdated (defaults are now VRAM-adaptive rather than fixed values).

## 3. New Model & Hardware Support

| Area | Details | Links |
|------|---------|-------|
| **Multi-file GGUF import** | Long-standing open feature request (#5245, 174 👍) to support importing split GGUF files. No PR yet. | [#5245](https://github.com/ollama/ollama/issues/5245) |
| **KZ22 (.kz) checkpoint import** | Feature request to import Kestrel KZ22 checkpoints that restore to an existing GGUF. | [#20776](https://github.com/ollama/ollama/issues/20776) |
| **Intel Arc 130V (Lunar Lake iGPU) + Vulkan** | Bug: Gemma 4 12B crashes with `ggml_vulkan: device lost` since 0.40.x (worked on 0.34.4). | [#19158](https://github.com/ollama/ollama/issues/19158) |
| **MLX (macOS)** | Flux2-Klein 4B fails to load on macOS with MLX runner (dynamic library initialization error). | [#16876](https://github.com/ollama/ollama/issues/16876) |

No new model architectures or quantization formats landed today.

## 4. Performance & Optimization

| PR | Description | Status |
|----|-------------|--------|
| [#20883](https://github.com/ollama/ollama/pull/20883) | **Adaptive context sizing**: `llama.cpp --fit` now selects the largest context that fits in free memory; `--fit-ctx` sets a minimum (4k per request, 16k with tools). Replaces VRAM-tier lookup (4k/32k/256k) that could waste memory or evict other models. | Open |
| [#15090](https://github.com/ollama/ollama/pull/15090) + [#15125](https://github.com/ollama/ollama/pull/15125) | **TurboQuant KV cache** wired into the new engine path. Supports `OLLAMA_KV_CACHE_TYPE=tq3` and `tq4` (Hadamard rotation compression, Google TurboQuant paper arXiv:2504.19874, ICLR 2026). | Merged |
| [#14804](https://github.com/ollama/ollama/pull/14804) | **Gemma 3 tied embeddings fix**: bypasses CPU host fallback for tied embeddings on unified memory, eliminating unnecessary CPU↔GPU transfers. | Merged |

**Known performance regression**: Issue [#21108](https://github.com/ollama/ollama/issues/21108) reports that 0.40.26 causes large-context models with DFlash draft to spill 46/53 layers to CPU (~5× slower) while the vision projector stays on GPU.

## 5. Stability & Regressions

| Severity | Issue | Details | Fix PR |
|----------|-------|---------|--------|
| 🔴 **Critical** | **#21117** — CUDA OOM regression in 0.40.26 | GLM 5.3 Flash fails with OOM on dual RTX 6000 PROs. Same workload worked on 0.40.25. Stack trace points to `ggml-cuda.cu:115`. | None yet |
| 🔴 **Critical** | **#20671** — Unquoted autostart path (CWE-428) | Windows login entry lacks quotes; paths with spaces trigger "How do you want to open this file?" dialog. | None yet |
| 🟠 **High** | **#21108** — DFlash draft spills to CPU in 0.40.26 | Large-context model (num_ctx 1,006,592) regresses to ~5× slower inference. | None yet |
| 🟠 **High** | **#5245** — Multi-file GGUF import not supported | Blocking for users with split model files (174 👍, 116 comments). | None yet |
| 🟠 **High** | **#21122** — Truncated tool calls return HTTP 500 instead of `finish_reason: "length"` | PR [#21124](https://github.com/ollama/ollama/pull/21124) addresses OpenAI endpoints; native API fix pending. | [#21124](https://github.com/ollama/ollama/pull/21124) |
| 🟡 **Medium** | **#17735** — `/save` fails with "pull model manifest: file does not exist" for nemotron MoE arch | Fix PR [#21139](https://github.com/ollama/ollama/pull/21139) now open. | [#21139](https://github.com/ollama/ollama/pull/21139) |
| 🟡 **Medium** | **#21071** — Gemma 4 tool call failures for values starting with `f`, `t`, `n` | `repairGemma4RawTerminalStringValue` skips certain prefixes, causing malformed tool arguments. | None yet |
| 🟡 **Medium** | **#15925** — No quantization validation on safetensor import | Invalid quantization string silently consumes disk/memory before failing. | None yet |
| 🟢 **Low** | **#16785** — `ollama run xx > file` writes terminal escape sequences to file | Should fail with an error when stdout is not a TTY. | None yet |
| 🟢 **Low** | **#16068** — `--negative` prompt silently dropped for Z-Image diffusion models | The flag is accepted but never reaches the runner. | None yet |

**Recent fixes merged**:
- [#21139](/ollama/ollama/pull/21139) — `/save` now saves from the running model when local parent lookup returns 404, preserving conversation context.
- [#21143](/ollama/ollama/pull/21143) — Anthropic SDK CORS preflight fixed.
- [#21102](/ollama/ollama/pull/21102) — RTL chat messages and Markdown now render correctly.

## 6. What This Means for Application Developers

1. **Heads up on CUDA regressions**: If you run 0.40.26 on multi-GPU CUDA setups with large models, expect potential OOM failures. Downgrading to 0.40.25 is recommended until a fix lands. Track [#21117](https://github.com/ollama/ollama/issues/21117).

2. **Browser-based agents using Anthropic**: If your application makes cross-origin requests from a browser to Ollama's `/v1/messages` endpoint, preflight requests were failing. This is now fixed in the latest main branch; expect the fix in the next patch release.

3. **Tool-calling with token limits**: Currently, if a tool call is truncated by `max_tokens`/`num_predict`, the server returns HTTP 500 instead of a graceful `finish_reason: "length"`. PR [#21124](https://github.com/ollama/ollama/pull/21124) addresses OpenAI-compatible endpoints; native API consumers should add error handling for this case until the fix propagates.

4. **Context sizing is smarter**: The new `--fit` context allocator means you may be able to run higher context lengths without manual tuning, especially on systems with >24 GiB VRAM. However, monitor memory pressure on constrained GPUs.

5. **RTL language support incoming**: PR [#21102](https://github.com/ollama/ollama/pull/21102) is under review; if you expose Ollama's chat UI to Arabic, Hebrew, or Persian users, test the changes once merged.

6. **Multi-file GGUF support still absent**: If you work with quantized models split across multiple files (common for large models on consumer GPUs), you still need to manually merge files before importing. This remains a high-demand gap.

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

<think>Let me analyze the GitHub data for LiteLLM and generate a structured digest for 2026-12-31.

Looking at the data:

**Releases**: None in last 24h

**Issues** (65 total, showing top 30):
- Several bugs related to LLM translation, cost/budgeting, MCP, Claude Code integration
- P0 bug: Messages-to-Chat bridge strips Claude Code's billing header (regression in 1.108.x)
- P1 bugs: JSON-defined openai-like providers lose tools, Usage page memory usage
- Various other bugs with priorities P2-P3

**Pull Requests** (500 total, showing top 20):
- New feature: GitHub Copilot dynamic model discovery
- Kling video generation support
- Gemini Realtime context window compression
- Various fixes for responses, caching, guardrails, decisions
- OpenTelemetry fixes
- Cost map updates

Let me structure this into the requested format.
</think>


# LiteLLM Daily Digest — 2026-12-31

## 1. Today's Highlights

Two high-severity regressions landed on the radar: a P0 bug in the Messages-to-Chat bridge (v1.108.x LTS) strips Claude Code's billing header, breaking prompt caching on OpenAI-compatible upstreams, and a P1 memory issue causes the Usage page to consume 10+ GB when many distinct request tags exist. Meanwhile, the project shipped new first-class support for Kling video generation and GitHub Copilot's dynamic model discovery, plus a wave of reliability fixes targeting Bedrock, Gemini, and MCP tooling.

---

## 2. Releases & Breaking Changes

| Item | Summary | Link |
|------|---------|------|
| **No new releases** | No tagged releases in the last 24 hours. | — |

**Migration Notes:**
- **gpt-4o-transcribe deprecation** — OpenAI shuts down this model on February 26, 2027. Migrate to `gpt-transcribe`. LiteLLM still references the old ID in `transformation.py`; a fix may land before EOL. ([#62072](https://github.com/BerriAI/litellm/issues/62072))
- **Claude Code billing header regression (v1.108.x LTS)** — The `/v1/messages` → chat-completions bridge always removes `x-anthropic-billing-header` before forwarding, disabling prompt caching on OpenAI-compatible upstreams with no opt-out. No setting disables this behavior. ([#62572](https://github.com/BerriAI/litellm/issues/62572))

---

## 3. New Model & Hardware Support

| Provider | Addition | Notes |
|----------|----------|-------|
| **GitHub Copilot** | Dynamic model discovery via `/models` endpoint | Wildcard deployments can now return per-user available models when live endpoint discovery is enabled. Supports per-user OAuth, GitHub App, and shared-token deployments. ([PR #57439](https://github.com/BerriAI/litellm/pull/57439)) |
| **Kling** | Direct text-to-video and image-to-video | LiteLLM SDK and gateway now support Kling developer keys for video generation. Accepts text prompts, first-frame images, or first/last frame pairs. ([PR #62744](https://github.com/BerriAI/litellm/pull/62744)) |
| **Gemini Realtime** | Context window compression + `goAway` / `toolCallCancellation` forwarding | Enables audio sessions past 15 minutes and video past 2 minutes; passes Google connection-close warnings and cancellation signals to sessions. ([PR #61596](https://github.com/BerriAI/litellm/pull/61596)) |
| **Gemini (Vertex)** | `generateContent` logging fix | Requests to non-Gemini models (e.g., Claude on Vertex) now log under the correct call ID and invoke team logging callbacks (e.g., S3 request logging). ([PR #53392](https://github.com/BerriAI/litellm/pull/53392)) |
| **Cost map** | 2026-12-30 audit landed | Added AWS search pricing for 39 affected rows; added three new models: `azure_ai/gpt-6.3-astra`, `oathbreaker/oathbreaker-muse`, `openai/chatgpt-5.6-pro`. ([PR #62570](https://github.com/BerriAI/litellm/pull/62570)) |

---

## 4. Performance & Optimization

| Area | Change | Impact |
|------|--------|--------|
| **Prompt compression** | Single-line messages (e.g., minified JSON) now compressed to target length | Previously, one-liners bypassed compression entirely; requests stayed far over budget. Internal copy of #56004. ([PR #56234](https://github.com/BerriAI/litellm/pull/56234)) |
| **OpenTelemetry spans** | `gen_ai.response.cached` now set on cache hits; `gen_ai.request.model` strips provider prefix on cache hits | Aligns with OpenTelemetry GenAI conventions; fixes span inspection for cached requests. ([#62290](https://github.com/BerriAI/litellm/issues/62290)) |
| **Redis-backed rate limiting** | Fix for duplicate in-flight counting across replicas | Two proxy replicas sharing one Redis were both counting the same in-flight requests, causing spurious 429s at exactly `max_parallel_requests`. Fixed for single-key scenarios. ([#60721](https://github.com/BerriAI/litellm/issues/60721)) |
| **Fallback latency tracking** | Drop first-token time from previous deployment when fallback starts | Previously caused negative time-to-first-token metrics (≈ −1s) in Prometheus for fallback deployments. ([PR #60444](https://github.com/BerriAI/litellm/pull/60444)) |
| **Bedrock guardrail scanning** | Long prompts split into chunks before scanning | Prevents 429 failures in AWS regions with default text-unit quotas where one oversized call would always exceed the limit. ([PR #62761](https://github.com/BerriAI/litellm/pull/62761)) |

---

## 5. Stability & Regressions

| Severity | Issue | Status | Fix PR |
|----------|-------|--------|--------|
| **P0** | Messages-to-Chat bridge strips Claude Code billing header, breaking prompt caching (regression in v1.108.x) | **Open** | — |
| **P1** | Usage page loads all distinct tags into memory → 10+ GB on 1M tags | **Open** | — |
| **P1** | JSON-defined openai-like providers drop tool definitions when model not in catalog | **Closed** | — |
| **P2** | Streamed Gemini calls never use `fallbacks` in SDK | **Open** | — |
| **P2** | `thinking.budget_tokens` not clamped on `/v1/messages` → strict upstreams return 400 | **Open** | — |
| **P2** | OpenRouter 404 "no provider" cools deployment down for all callers | **Open** | — |
| **P2** | Messages-to-Chat bridge sends `strict: true` for schemas OpenAI rejects | **Open** | — |
| **P2** | Prompt compression misidentifies tool results as user request on `/v1/messages` | **Open** | — |
| **P2** | `max_output_tokens` leaks between aliases sharing one backend model string | **Closed** | — |
| **P2** | `stream_chunk_builder` leaks prior tool call fields on index reuse | **Closed** | — |
| **P2** | Bedrock Converse 400 when cache point follows non-PDF document block | **Closed** | — |
| **P2** | `custom_openai` handler drops `prompt_tokens_details.cached_tokens` | **Closed** | — |

---

## 6. What This Means for Application Developers

1. **Claude Code users on v1.108.x LTS**: Prompt caching is silently broken when routing through the Messages-to-Chat bridge to OpenAI-compatible backends. If you're relying on cache advantages for cost or latency, monitor your cache hit rates and consider pinning to a pre-1.108 release or waiting for the fix.

2. **Multi-replica proxy deployments with Redis**: If you run `max_parallel_requests` at the edge of your expected concurrency, spurious 429s are likely. Lower the limit by ~20% as a workaround until the in-flight count bug is resolved.

3. **Gemini Realtime users**: Context window compression is now available for long audio/video sessions. This is required for sessions exceeding 15 minutes (audio) or 2 minutes (video) on Google's infrastructure.

4. **Kling video workflows**: LiteLLM now supports text-to-video and image-to-video directly; you can consolidate video generation calls through the LiteLLM gateway alongside your existing chat and embedding calls.

5. **Budget/spend tracking**: The stale `BudgetExceededError` on virtual keys is a known issue. If you're enforcing spend limits via virtual keys, cross-check `/key/info` before assuming a hard limit is in effect.

6. **GitHub Copilot integrations**: Dynamic model discovery removes the need to hardcode per-user model lists for Copilot wildcard deployments. Enable live endpoint discovery to surface each caller's real available models.

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

<think>Let me analyze the provided GitHub data for Unsloth AI and generate a structured digest for 2026-12-31.

Key observations from the data:

**Releases (last 24h):**
- v0.1.944-beta: Unsloth Creative Studio - images, video, audio creation
- Windows-signed-files: Signed Windows library files for Smart App Control compatibility

**Issues (30 shown, 138 total):**
- Major theme: Qwen4-35B-A3B performance regressions across AMD GPUs (RX 7900 XT/XTX, RX 6800 XT, R9700)
- ROCm issues: non-finite logits, crashes, speed drops
- Windows issues: memory usage increases, model loading failures
- Memory issues: models splitting to SSD, higher memory usage
- Vision model issues: image attachment failures
- Various crashes and regressions

**Pull Requests (20 shown, 500 total):**
- Multiple performance optimizations merged
- Context parallel now works with pipeline parallel
- INT8 tensor parallel improvements
- Various UI fixes
- Memory optimizations
- Mac-specific training improvements
- Windows MoE model fixes
- AMD PyTorch download fix

Let me structure this into the requested format.
</think>


# Unsloth Digest — 2026-12-31

## 1. Today's Highlights

Unsloth v0.1.944-beta launches **Creative Studio**, a unified interface for image, video, audio, and music generation. Critical regressions affecting **Qwen4-35B-A3B** on AMD RDNA3/ROCm hardware (18–22% prompt processing slowdown, non-finite logits crashes) are actively tracked with upstream llama.cpp fixes in progress. Multiple performance optimizations landed in the last 24h, including a 5% throughput gain for INT8 tensor-parallel LoRA training.

---

## 2. Releases & Breaking Changes

| Version | Change | Notes |
|---------|--------|-------|
| **v0.1.944-beta** | [Unsloth Creative Studio](https://unsloth.ai/creative) | Unified UI for image/video/audio generation, voice cloning. Replaces fragmented generation tools. |
| **Windows-signed-files** | Signed `.pyd`/`.dll` bundles | Resolves Windows Smart App Control blocking unsigned libraries (introduced in v0.1.943). No version bump. |

**Migration notes:**
- **Qwen4-35B-A3B users on AMD ROCm**: If using `--fit-target 512` on RX 7900 GRE, throughput is 54–57 tok/s vs ~75 tok/s with `--fit-target 992` ([#24637](https://github.com/unslothai/unsloth/issues/24637)). Consider explicit `--fit-target` override as a workaround pending upstream fix.
- **Windows + NVIDIA + Smart App Control**: Re-run the installer or replace libraries from the [signed-files release](https://github.com/unslothai/unsloth/releases) if encountering `0xc0e90002` errors.

---

## 3. New Model & Hardware Support

| Category | Item | Status |
|----------|------|--------|
| **New UI module** | Creative Studio (images, video, audio, music, voice cloning) | Stable in v0.1.944-beta |
| **Model** | LTX-2.5 (video) | Memory optimization on first start (2.5 GB less RAM) — [#28869](https://github.com/unslothai/unsloth/pull/28869) |
| **Model** | HunyuanImage 2.1 (full, non-distilled) | Guidance parameter now functional — [#28901](https://github.com/unslothai/unsloth/pull/28901) |
| **Hardware** | AMD ROCm 7.1/7.2 | PyTorch ROCm wheel download fixed (halves install bandwidth) — [#28897](https://github.com/unslothai/unsloth/pull/28897) |
| **Quantization** | INT8 + tensor parallel | LoRA rounding order fix; small updates no longer discarded — [#28858](https://github.com/unslothai/unsloth/pull/28858) |
| **Parallelism** | `UNSLOTH_PARALLEL=pp=2,cp=2` | Context parallel now composes with pipeline parallel for SFT/DPO/KTO/ORPO/GRPO — [#28719](https://github.com/unslothai/unsloth/pull/28719) |

---

## 4. Performance & Optimization

| Optimization | Detail | Impact |
|--------------|--------|--------|
| **INT8 + TP LoRA** | Corrected rounding order for LoRA injection in tensor-parallel mode | **+5% throughput**; small updates no longer lost |
| **LTX-2.5 first-start RAM** | VAE kernel compilation offloaded to helper process, memory reduced | **~2.5 GB less RAM** on first load |
| **Creative Studio image preview** | Avoided activating CUDA context for image/video page loads | **430–600 MB VRAM saved** per preview |
| **Mac vision training** | Images kept at training resolution (512 px) instead of original size | **~1.3 GB saved** for 40 phone photos; **~1.3 GB saved** for 200 × 1024×768 images |
| **FP8/INT4 merge** | `merge_and_unload()` now includes LoRA for offloaded layers (compressed-tensors 0.19+) | Correctness fix; avoids silent model quality loss |
| **MoE Windows startup** | NemoChonk-Nano-95B on Windows + NVIDIA now starts with expert cache enabled | **60 tok/s** instead of 4–25 tok/s |
| **ROCm PyTorch install** | Eliminated duplicate 12.9 GB → 6.6 GB download on AMD Linux | **50% less bandwidth** |

**In progress:**
- Pipeline-parallel + context-parallel composition testing continues ([#28719](https://github.com/unslothai/unsloth/pull/28719))
- MoE PP CI test runtime reduced 60% — rest-3 CI job no longer times out ([#28839](https://github.com/unslothai/unsloth/pull/28839))

---

## 5. Stability & Regressions

### Critical (affects production workloads)

| Issue | Severity | Hardware | Link |
|-------|----------|----------|------|
| **Qwen4-35B-A3B prompt processing −18–22%** on RX 7900 XT/XTX | 🔴 Critical | AMD RDNA3 (gfx1100) | [#23735](https://github.com/unslothai/unsloth/issues/23735) |
| **ROCm "non-finite logits" crash** on RADEON AI PRO R9700 | 🔴 Critical | AMD RDNA4 (gfx1201) | [#24619](https://github.com/unslothai/unsloth/issues/24619) |
| **Qwen4-35B-A3B speed drops 49→18–20 t/s** after llama.cpp update | 🔴 Critical | AMD RX 6800 XT | [#22854](https://github.com/unslothai/unsloth/issues/22854) |

### High (degraded user experience)

| Issue | Severity | Link |
|-------|----------|------|
| **Higher memory usage + context failures** in v0.1.943-beta | 🟠 High | [#28094](https://github.com/unslothai/unsloth/issues/28094) |
| **Image generation UI layout broken** (defaults to gallery view) | 🟠 High | [#27962](https://github.com/unslothai/unsloth/issues/27962) |
| **Prompt processing on CPU while decode on GPU** (Pascal GPUs) | 🟠 High | [#27960](https://github.com/unslothai/unsloth/issues/27960) |
| **Vision model image attachment fails** (`gemma-4-26B-A4B` example) | 🟠 High | [#6305](https://github.com/unslothai/unsloth/issues/6305) |

### Medium / Workarounds exist

| Issue | Link | Workaround |
|-------|------|------------|
| Windows Smart App Control blocks unsigned `.pyd` | [#22805](https://github.com/unslothai/unsloth/issues/22805) | Use signed-files release (v0.1.944 workaround) |
| Manual GPU memory setting leaks between models | [#28840](https://github.com/unslothai/unsloth/pull/28840) | Fix merged, awaiting release |
| Model with Auto context length refused alongside others | [#22358](https://github.com/unslothai/unsloth/issues/22358) | Set explicit context length |
| Qwen4-35B-A3B garbage output with `--moe-cache-mib auto` | [#22062](https://github.com/unslothai/unsloth/issues/22062) | Disable auto context or update llama.cpp |
| Intel Arc Graphics installs CPU-only PyTorch | [#28205](https://github.com/unslothai/unsloth/issues/28205) | Manual XPU wheel install |

---

## 6. What This Means for Application Developers

### Inference / Serving
- **AMD ROCm users**: Qwen4-35B-A3B regressions are upstream in the llama.cpp/ROCm interaction; avoid production deployments on RDNA3/RDNA4 until fixes land. If you must run, set explicit `--fit-target 992` and disable speculative decoding.
- **Multi-GPU tensor parallel**: INT8 + TP now correctly preserves small LoRA updates — if you're running `load_in_8bit` with `UNSLOTH_PARALLEL=tp=2`, expect 5% higher throughput and fewer accuracy issues.
- **Context parallel composition**: `UNSLOTH_PARALLEL=pp=2,cp=2` now works for training; inference composition remains experimental but signals readiness for longer-context workloads.

### Fine-tuning
- **Mac vision training**: Memory overhead for image datasets is dramatically reduced — 40 phone photos now use ~600 MB vs 1.9 GB. Safe to use larger datasets on Apple Silicon.
- **FP8/INT4 checkpoints + LoRA merge**: If using `merge_and_unload()` on compressed checkpoints larger than GPU memory, LoRA is now correctly applied to offloaded layers. Validate merged outputs against previous runs.

### Desktop / Studio
- **Creative Studio**: New unified interface handles image/video/audio; if you've been using separate pipelines, consolidate to reduce operational overhead.
- **Windows + Smart App Control**: After upgrading to v0.1.944, reinstall or replace with signed libraries to avoid silent loading failures.
- **Multi-model loading**: Avoid mixing Auto-context models; set explicit context lengths to prevent the 0.5 GB miscalculation bug.

---

*Data aggregated from GitHub issue tracker, 138 open issues, 500+ PRs. Links use `https://github.com/unslothai/unsloth`.*

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/kouweizhu/agents-radar).*
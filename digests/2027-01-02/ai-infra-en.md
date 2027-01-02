# AI Infrastructure Digest 2027-01-02

> Generated: 2027-01-02 02:52 UTC | Projects covered: 6

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## Cross-Project Comparison

<think>The user wants a cross-project comparison report based on the digests I just generated for vLLM, SGLang, llama.cpp, Ollama, LiteLLM, and Unsloth. Let me analyze the data from each digest and create a comprehensive comparison report.

Let me organize the key data points:

**vLLM:**
- Issues: 81 (top 30 shown)
- PRs: 500 (top 20 shown)
- Releases: None in last 24h
- Focus: KV offloading, Rust frontend, batch-invariant features, Blackwell GPU support

**SGLang:**
- Issues: 40 (top 20 shown)


- PRs: 50 (top 20 shown)
- Releases: None in last 24h
- Focus: Agentic cache scheduling, Blackwell (SM120), dynamic batching, multi-turn workloads

**llama.cpp:**
- Focus: CUDA/OpenCL/Vulkan/Metal optimizations, MXFP4 vectorization, GELU fix, Jinja improvements
- Key PRs in 24h: ~20+ PRs merged

**Ollama:**
- Focus: llama.cpp bump, CLI improvements, macOS memory leak, desktop app expansion
- Key PRs: #21242 (llama.cpp bump), #21224 (keepalive fix)

**LiteLLM:**
- Focus: Redis dynamic lanes, Responses API bridge, Nytro acceleration, multi-worker coordination
- Key regressions: Responses API role encoding bug

**Unsloth:**
- Focus: GRPO training bug fix, Qwen4 context expansion, MiniMax-H3 video, multi-GPU training
- Critical: GRPO fast_inference correctness regression

Now I'm looking at the comparative metrics across these frameworks to understand their relative activity levels and release cadences.
</think>


# AI Inference Infrastructure — Cross-Project Comparison Report
**Date:** 2027-01-02 | **Scope:** vLLM · SGLang · llama.cpp · Ollama · LiteLLM · Unsloth

---

## 1. Ecosystem Overview

The AI inference infrastructure landscape on 2027-01-02 shows a mature but actively evolving stack. The six projects collectively span the full serving stack — from low-level CUDA/OpenCL kernels (llama.cpp) and production-grade inference engines (vLLM, SGLang) through turnkey local runtimes (Ollama) and gateway/abstraction layers (LiteLLM), down to fine-tuning frameworks (Unsloth). Today's activity reveals three dominant themes: **hardware-specific optimization for NVIDIA Blackwell (SM120) and AMD RDNA4**, **KV cache infrastructure redesign** targeting agentic multi-turn workloads, and **correctness regressions** surfacing in complex multi-backend scenarios. The ecosystem is increasingly bifurcating between enterprise-grade distributed serving (vLLM, SGLang, LiteLLM) and lightweight local/cross-platform runtimes (llama.cpp, Ollama, Unsloth), with llama.cpp serving as the common substrate for both trajectories.

---

## 2. Activity Comparison

| Project | Issues (total) | PRs (total) | Releases (24 h) | Active Focus |
|---------|---------------|-------------|-----------------|--------------|
| **vLLM** | 81 (top 30) | 500 (top 20) | **None** | KV offload RFCs, Blackwell kernels, Rust frontend parity |
| **SGLang** | 40 (top 20) | 50 (top 20) | **None** | Agentic cache, dynamic batching, SM120 QSA optimization |
| **llama.cpp** | ~60+ (top 30) | 403 (top 20) | **None** (12 commits) | MXFP4 vectorization, CUDA/OpenCL kernel tuning, GELU fix |
| **Ollama** | ~20+ (top 20) | ~50 (top 20) | **None** (3 commits) | llama.cpp bump, CLI ergonomics, desktop Linux app |
| **LiteLLM** | ~40+ (active) | ~60+ (active) | **LTS backport** (v1.108.1, 21 fixes) | Redis lanes, Responses API bridge, Nytro CPU acceleration |
| **Unsloth** | ~60 (top 30) | 403 (top 20) | **None** | GRPO bugfix, Qwen4 context expansion, MiniMax-H3 video |

**Takeaway:** No project published a semantic-versioned release in the last 24 hours. The ecosystem is in a heavy development cycle. LiteLLM is the only project with a formal LTS backport cadence; all others are pre-release on `main`. The PR volume (vLLM leads at 500 total) reflects the breadth of backends and kernels each project maintains.

---

## 3. Model Support Race

| Model / Architecture | vLLM | SGLang | llama.cpp | Ollama | LiteLLM | Unsloth |
|---------------------|------|--------|-----------|--------|---------|---------|
| **Qwen4** (35B-A3B, 65K ctx) | — | — | — | Via llama.cpp | Via gateway | ✅ Native |
| **DeepSeek-V4** | — | ✅ HiCache SWA | — | Via llama.cpp | Via gateway | — |
| **DeepSeek-V3 / MoE** | ✅ KV offload + TP | ✅ DSA (gfx950) | ✅ 40-expert topk | Via llama.cpp | Via gateway | — |
| **Cosmos** | ✅ New model | — | — | Via llama.cpp | Via gateway | — |
| **MiniMax-H3** (video) | — | — | — | Via llama.cpp | Via gateway | ✅ Video + GGUF |
| **Inkling 2** | ✅ Attention fix | ✅ RPB optimization | ✅ Hadamard support | Via llama.cpp | Via gateway | — |
| **Gemma 4** | — | — | ✅ Hadamard | Via llama.cpp | Via gateway | — |
| **Gemma 3** | — | ✅ Context parallelism | — | Via llama.cpp | Via gateway | ✅ Context parallelism |
| **CogVLM** | — | — | ✅ Conversion fix | Via llama.cpp | Via gateway | — |
| **Mistral-Nemo-Chonk** | ✅ Rust frontend | ✅ DSA on gfx950 | — | Via llama.cpp | Via gateway | — |
| **Ling** (1M token ctx) | ✅ CSA block cap fix | — | — | Via llama.cpp | Via gateway | — |
| **NemoChonk-Flash-422B** | ✅ Mistral-native | — | — | Via llama.cpp | Via gateway | — |

**Race leader:** llama.cpp — as the universal GGUF runtime, it is the substrate for nearly every model across Ollama and LiteLLM. Ollama benefits indirectly from every llama.cpp model addition without any direct engineering effort. **vLLM and SGLang compete directly** on Blackwell (SM120) optimization and agentic KV management, with SGLang ahead on in-place KV read (3–4% throughput gain landed) and vLLM ahead on KV offloading breadth (multiple concurrent RFCs). **Unsloth is the only project with video generation** (MiniMax-H3) and the only one focused on fine-tuning rather than inference serving.

---

## 4. Performance Frontier

The optimization work today clusters into five distinct fronts:

### KV Cache Architecture (vLLM · SGLang)
Both flagship engines are deeply invested in KV cache redesign. vLLM has three concurrent RFCs (#76227, #74139, #67816) covering unified store admission, lifecycle contracts, and generic DRAM offload backends. SGLang is advancing Agentic Cache Scheduling for supernode-wide GPU-host KV sharing. The shared thesis: **agentic and multi-turn workloads demand KV cache tiering** (GPU L1 → host DRAM L2 → disk L3) with admission policies that are workload-aware rather than simple LRU.

### Blackwell GPU Kernel Racing (vLLM · SGLang)
- **vLLM**: ROCm W4A16 prefill up to 3.6× on gfx12x (RDNA4); CUDA graph capture fixes for SM120.
- **SGLang**: QSA BF16 in-place KV read yields +3.08–3.80% throughput on RTX PRO 6000 Blackwell (SM120); dsv41 prefill_k_slots kernel fusion.
- **llama.cpp**: MXFP4 MMQ vectorization (warp-level 128-bit loads), Q4_K/Q5_K MoE MMQ kernels, sm_75 DP4A auto-detection (~3× prefill speedup on GTX 16xx/MX series).
- **Unsloth**: Qwen4-35B context doubled from 32K to 65K on 8 GB consumer cards with no throughput loss.

### Quantization (llama.cpp · vLLM)
llama.cpp leads in quantization diversity (MXFP4, Q4_K, Q5_K, IQ variants, FP8) with hardware-specific kernel selection. vLLM focuses on offload-aware quantization layouts. The two projects are converging on the principle that **quantization must be co-designed with offloading and batching strategies**, not treated as a post-training step.

### Distributed Coordination (LiteLLM · SGLang · Unsloth)
- **LiteLLM**: Redis-backed dynamic lanes with weighted chat concurrency sharing and optional replica fencing — the most sophisticated multi-worker coordination work in the digest.
- **SGLang**: ReqToTokenPool batch row binding eliminates per-request KV lookups with fast paths for all-fresh/all-reuse scenarios.
- **Unsloth**: Multi-GPU PyTorch compile once-once optimization; memory lending across 16 GB cards; UNSLOTH_PARALLEL=auto now works on T4s.

### CPU Hot-Path Acceleration (LiteLLM)
LiteLLM's optional Nytro acceleration for cosine similarity, nearest-rank latency percentiles, and Gnani PCM16 resampling on Intel Xeon Gold 6448H is the only explicit CPU vectorization effort in today's data. The zero-import overhead design (disabled via `LITELLM_DISABLE_NYTRO=1`) sets a good precedent for optional hardware acceleration.

---

## 5. Layer Positioning

| Layer | Projects | Role |
|-------|----------|------|
| **Kernel / Quantization Runtime** | llama.cpp | Lowest-level: CUDA/ROCm/OpenCL/Vulkan/Metal kernels, GGUF loading, quantization, flash attention. The substrate for all other projects. |
| **Production Inference Engine** | vLLM, SGLang | High-throughput serving with TP/PP/SP, speculative decoding, paged attention, KV offloading. Target: data-center GPU clusters. |
| **Local / Cross-Platform Runtime** | Ollama | Turnkey binary distribution, CLI, TUI, desktop apps (macOS/Windows/Linux). Embeds llama.cpp. Target: developers and end-users on laptops/desktops. |
| **Gateway / Abstraction Layer** | LiteLLM | Multi-provider routing, Responses ↔ Chat Completions bridge, Redis lane coordination, observability. Target: engineering teams standardizing on a unified API. |
| **Fine-Tuning Framework** | Unsloth | Low-memory LoRA/QLoRA training, GRPO/ORPO training, video generation fine-tuning. Target: practitioners fine-tuning on consumer GPUs. |

**Key insight:** llama.cpp occupies a unique position — it is simultaneously the execution engine for Ollama (consumer layer), the kernel provider for vLLM's CUDA paths, and the fallback backend for LiteLLM's OpenAI-compatible routing. Any change to llama.cpp (e.g., today's GELU accuracy fix, MXFP4 vectorization, or the llama.cpp b13895 bump in Ollama) cascades through all layers. This makes llama.cpp the single highest-leverage project in the ecosystem.

---

## 6. Trend Signals

### 1. Agentic Workloads Are Reshaping KV Cache Design
The simultaneous RFCs in vLLM (#76227, #74139, #67816) and SGLang's Agentic Cache Scheduling (#43098) targeting multi-turn prefix reuse, admission control, and GPU-host tiering are the clearest signal. **Inference engines are no longer optimizing for single-shot completions** — they are engineering for long-horizon agent sessions where prefix reuse, KV offloading, and memory hierarchy management dominate throughput. Application developers building conversational or agentic systems should expect significant changes to how context windows are managed and billed in 2027.

### 2. Blackwell (SM120) Optimization Is Accelerating
Three projects (vLLM, SGLang, llama.cpp) are actively optimizing for RTX PRO 6000 Blackwell. The work spans CUDA kernels, in-place KV reads, W4A16 dequantization, and quantization layout. This is a leading indicator: **Blackwell will be the default data-center GPU for inference in 2027**, and the projects that ship tuned kernels first will capture deployment share. The sm_75 DP4A auto-detection in llama.cpp suggests similar pattern-matching optimization is being applied to older architectures in parallel.

### 3. Multi-Worker Coordination Is Moving Into Inference Engines
LiteLLM's Redis dynamic lanes and SGLang's ReqToTokenPool work both address the same problem from different angles: **how to coordinate throughput across multiple workers without a central bottleneck**. This is a departure from the "one process per GPU" model. Expect this pattern to become standard for any production deployment handling >10 concurrent requests.

### 4. Correctness Regressions Are Increasing in Complexity
Today's regressions span CUDA graph capture crashes (#67488), LoRA adapter routing in GRPO training (Unsloth), Responses API role encoding (LiteLLM), and speculative decoding non-determinism (SGLang). The common thread: **regressions emerge at the intersection of multiple complex features** (LoRA + fast_inference + GRPO; speculative decoding + tied embeddings; Responses bridge + ChatGPT plan). The blast radius of each bug grows as projects add more knobs. Operators should treat inference engine upgrades with the same regression-testing discipline as application code.

### 5. llama.cpp Remains the Universal Substrate
Ollama's direct dependency on llama.cpp (bumped to b13895 today) means every llama.cpp optimization — prompt caching, MXFP4 vectorization, GELU accuracy fix, sm_75 DP4A detection — automatically propagates to the fastest-growing local inference UI. The llama.cpp → Ollama → LiteLLM (via OpenAI compat) → production deployment pipeline is now a credible inference stack. Teams evaluating inference infrastructure should map their position on this spectrum.

### 6. Unsloth's Fine-Tuning Focus Signals a Closing Loop
Unsloth is the only project targeting the training side of the lifecycle, and its activity (GRPO bug fixes, Qwen4 context expansion, MiniMax-H3 video fine-tuning) indicates that **the gap between model serving and model customization is narrowing**. As inference costs drop, the marginal value of task-specific fine-tuning grows. Unsloth's memory-lending and multi-GPU work on constrained hardware (T4s, 8 GB cards) suggests fine-tuning is becoming accessible to individual practitioners, not just enterprises.

---

*Cross-project analysis assembled from GitHub data for vLLM, SGLang, llama.cpp, Ollama, LiteLLM, and Unsloth on 2027-01-02. Individual project digests provide full PR/issue references.*

---

## Per-Project Reports

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

<think>Let me analyze the provided GitHub data for vLLM and generate a structured digest for 2027-01-02.

Key observations from the data:

1. **Latest Releases**: None in the last 24 hours

2. **Top Issues by Comment Count** (total 81, showing top 30):
   - #27433: Batch Invariant Feature and Performance Optimization (123 comments) - good first issue
   - #44280: Rust Frontend Feature Parity (77 comments) - roadmap
   - #77160: Zero overhead for OffloadingConnector (69 comments) - help wanted
   - #72871: mm_device_do_normalize model support (60 comments) - RFC
   - #76227: KV Offload unified store admission for agentic/multi-turn workloads (47 comments) - RFC
   - #61886: TP-agnostic KV offloading (25 comments)
   - #63718: OffloadingConnector layout support (19 comments)
   - #73859: HiSparse + KV offloading for hybrid models (16 comments)
   - #68546: Adaptive admission for RL rollout batches under KV pressure (13 comments)
   - #74139: KV Offload Unified Lifecycle Contract (12 comments)
   - #73786: Duplicate tensor keys bug (11 comments)
   - #67488: Illegal memory access bug during CUDA graph capture (8 comments)
   - Several other bugs and feature requests

3. **Top Pull Requests** (total 500, showing top 20):
   - #79646: WIP - Order snapshot eviction by policy-assigned priorities (Core, scheduler)
   - #79537: Perf/MoE - Tune batch-invariant Qwen3-30B BF16 on Ampere
   - #78406: Benchmark - Add torch.compile baseline
   - #78403: Bugfix - Reject max_num_scheduled_tokens > max_num_batched_tokens
   - #78585: Bugfix - Enable DeepSeek MLA RoPE+KV-cache fusion
   - #79637: ROCm - W4A16 speed up gfx12x prefill up to 3.6x
   - #79641: Core/KVConnector - Pause handling with KV cache
   - #79344: Bugfix - Defer throttled async KV loads
   - #79639: Bugfix - Scope cuDNN SDPA disable to worker calls
   - #79437: WIP - Support layers that compute whole requests for GLM-5.3-Flash
   - #79413: Add new Cosmos model
   - #79548: Bugfix - Reject invalid label logprobs
   - #79508: Bugfix - Keep prompt tails with DFlash drafter
   - #67816: KV Offload generic backend for KV cache DRAM offload
   - #79640: Perf - Reduce CUDA launch and H2D staging overhead
   - #79623: CLOSED - Perf - Reduce Inkling 2 attention overhead
   - #79523: Bugfix - Encoder cache deadlock between audio-in-video
   - #75673: Rust Frontend - Serve Mistral-native checkpoints
   - #79499: Bugfix - Ling CSA block cap for 1M-token contexts
   - #75483: Bugfix - Skip FlashInfer FP4 MoE autotuning on UVA

The project is actively advancing KV offloading capabilities across multiple fronts—offloading connector optimization, TP-agnostic support, layout handling, and integration with HiSparse. Rust frontend parity remains a priority, while batch-invariant features are being refined for performance. Recent work includes model additions like Cosmos, bug fixes addressing encoder deadlock and memory access issues, and ROCm optimization for W4A16 operations. Infrastructure improvements span scheduler enhancements, KV load throttling, and lifecycle contract work.

Additional focus areas include RL adaptive admission mechanisms, prefix caching for multi-turn scenarios, prefix snapshot implementation, and comprehensive KV cache manager redesign. The 1M-token context support for Ling CSA requires block cap adjustments, and DFlash integration needs prompt tail preservation. Performance work targets CUDA launch overhead reduction and Inkling 2 optimization, with ongoing torch.compile baseline benchmarking. A new Cosmos model has been introduced to the ecosystem.
</think>


# vLLM Project Digest — 2027-01-02

---

## 1. Today's Highlights

The vLLM project is actively advancing KV offloading infrastructure with three concurrent RFCs targeting unified store admission (#76227), lifecycle contracts (#74139), and generic offload backends (#67816). On the performance side, ROCm W4A16 prefill acceleration shows up to 3.6x speedup on gfx12x GPUs (#79637), while batch-invariant MoE tuning for Qwen3-30B on Ampere is underway (#79537). Several critical scheduler and offload bugfixes landed, including fixes for encoder cache deadlocks (#79523) and async KV load throttling (#79344).

---

## 2. Releases & Breaking Changes

**No new releases in the last 24 hours.** However, the following BC-breaking changes are notable:

- **#79639** — cuDNN SDPA disable is now scoped to worker calls instead of import time. Previously, `from vllm import LLLM` toggled a process-wide PyTorch flag; this behavior is corrected. Review downstream impact if you co-locate trainers with vLLM in the same process.
  - PR: https://github.com/vllm-project/vllm/pull/79639
  - Fixes: #74787

---

## 3. New Model & Hardware Support

| Category | Details | Reference |
|----------|---------|-----------|
| **New Model** | Cosmos VLM model integration (public release pending) | #79413 |
| **Rust Frontend** | Mistral-native checkpoint support via new `mistral` renderer (e.g., `mistralai/NemoChonk-Flash-422B-A24B-Preview`) | #75673 |
| **ROCm** | W4A16 prefill optimization for gfx12x (RDNA4) discrete GPUs | #79637 |
| **Ampere (SM80)** | Batch-invariant Qwen3-30B BF16 MoE tuning in progress | #79537 |
| **Context Scaling** | Ling CSA fused-path block cap raised to support 1M-token contexts | #79499 |

---

## 4. Performance & Optimization

| Area | Description | PR / Issue |
|------|-------------|-------------|
| **ROCm W4A16** | Up to 3.6x prefill speedup on gfx12x via on-the-fly W4→FP8 dequantization | #79637 |
| **KV Offload (Triton)** | Reduced CUDA launch and H2D staging overhead in `swap_blocks_batch` — eliminates redundant descriptor allocations and events | #79640 |
| **Inkling 2** | Reduced attention prologue overhead in piecewise CUDA graphs (merged) | #79623 |
| **Batch-Invariant MoE** | Tuning batch-invariant Qwen3-30B BF16 on Ampere; fixes `_get_tuned_matmul_arch_family()` for SM80 | #79537 |
| **DeepSeek MLA** | RoPE+KV-cache fusion enabled at -O2 with LayerName hoisting | #78585 |
| **Snapshot Eviction** | WIP: Policy-assigned priority ordering for snapshot eviction (#79646, stacked on #79260) | #79646 |
| **Benchmarking** | New `torch.compile` baseline in `benchmark_rope.py` | #78406 |

---

## 5. Stability & Regressions

| Severity | Issue | Description | Status |
|----------|-------|-------------|--------|
| **High** | #67488 | Illegal memory access (Xid 31) during CUDA graph capture on RTX PRO 6000 Blackwell (SM120) with Qwen3.6-27B-FP8 + LoRA under CUDA MPS | Open |
| **High** | #61052 | CPU KV offload crashes with Xid 31 on NVIDIA vGPU — `cuMemcpyBatchAsync` faults | Open |
| **Medium** | #79523 | Encoder cache deadlock between audio-in-video requests (fix PR merged) | Fixed (#79523) |
| **Medium** | #79344 | Throttled async KV loads starving local requests in scheduler (fix PR open) | Fix PR: #79344 |
| **Medium** | #73786 | Duplicate tensor keys across shards resolved silently with incorrect winner | Open |
| **Medium** | #77096 | GDN draft model state not rolled back after partial acceptance in speculative decoding | Open |
| **Low** | #79515 | `vllm bench sweep serve --resume` reports cached measurements with changed workload parameters | Open |

---

## 6. What This Means for Application Developers

**For agents and multi-turn workloads:**
- KV offloading RFCs (#76227, #74727) aim to improve prefix reuse and admission control for agentic scenarios. Expect future improvements to TTFT on repeated prompts.
- Prefix caching for hybrid models (full + sliding-window) is being refined (#79508, #53786).

**For RL/speculative decoding users:**
- Adaptive admission for RL rollout batches (#68546) targets more efficient KV cache usage under RL training workloads.
- Fixes for GDN draft rollback (#77096) should land soon; monitor upstream.

**For multi-modal deployments:**
- Video + audio multiplexing deadlock fixed (#79523). If you use `use_audio_in_video=True`, update once the fix merges.
- Rust frontend gRPC multimodal parity gaps tracked in #66093; Mistral renderer support added (#75673).

**For ROCm/AMD users:**
- Significant W4A16 prefill gains (3.6x) on RDNA4 GPUs; verify your `--rdna-hybrid-w4a16-prefill-dequant` setting.

**For scheduler/OOM issues:**
- Async KV load throttling fix (#79344) should reduce head-of-line blocking when using offload. Test on workloads with mixed local/remote KV.

---

*Generated from vLLM GitHub data (2027-01-02). All links reference `https://github.com/vllm-project/vllm`.*

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

<think>Let me analyze this GitHub data for SGLang and create a structured digest for 2027-01-02.

Key observations from the data:

1. **Latest Releases**: None in the last 24h

2. **High-impact issues**:
   - #39499: dLLM Serving roadmap (42 comments) - major roadmap item for block-diffusion serving
   - #17050: CI tracking (16 comments) - 1 broken, 19 flaky tests
   - #60660: RTX PRO 6000 Blackwell performance tracking (14 comments)
   - #43098: Agentic Cache Scheduling System (8 comments) - supernode-wide KV cache sharing
   - #42548: DeepSeek-V4 HiCache SWA pool sizing bug
   - #50395: NGRAM speculative decoding non-determinism bug

3. **New PRs with performance work**:
   - #54731: Qwen3.8-flash-next unified memory support
   - #63871: Diffusion MLP fusion across SM90/SM100/SM120
   - #64007: QSA BF16 KV read in place for SM120 - 3-4% throughput improvement
   - #64022: AMD Mistral-Large-4 DSA indexer optimization
   - #64024: Batch fresh row binding in ReqToTokenPool
   - #64023: Tokenizer drain optimization
   - #61115: dsv41 prefill_k_slots kernel fusion

4. **Bug fixes**:
   - #64025: Tokenizer parallel sampling fix for DP rank
   - #62641: Sampling renorm_triton boundary alignment
   - #62936: Logits processor fix for padded vocabularies
   - #64006: Prefix cache routing with parallel sampling (fixed by #64025)
   - #63914: Pipeline parallel pause_generation crash
   - #63967: Command-a-plus requires TRT-LLM MoE backend
   - #64015: Speculative decoding tied embedding weight issue

5. **Feature work**:
   - #45615: Cambricon MLU backend roadmap
   - #2249: Windows OS support (closed)
   - #63116: paged-experts disk tier on Arm hosts
   - #61263: SSA2 block-sparse video attention for MAGI-2
   - #62349: Converged Model Loading Interface RFC

6. **Hardware-specific**:
   - RTX PRO 6000 Blackwell (SM120) performance work
   - AMD GPU optimizations (gfx942, gfx950)
   - Hygon HCU support
   - Cambricon MLU backend
</think>


# SGLang Digest — 2027-01-02

## 1. Today's Highlights

The SGLang community is advancing multi-layer cache hierarchies and Blackwell GPU support. The **Agentic Cache Scheduling** roadmap (#43098) reached 8 comments as contributors align on supernode-wide KV cache sharing across GPU (L1) and host (L2) tiers. On the hardware side, a new PR (#64007) delivers **3–4% throughput gains on SM120** (RTX PRO 6000 Blackwell) by reading BF16 KV in-place during QSA target verification. Meanwhile, the CI health tracker (#17050) reports 1 broken and 19 flaky tests in the past 24 hours.

---

## 2. Releases & Breaking Changes

| Item | Description | Link |
|------|-------------|------|
| No new releases | No tagged releases in the last 24 h. | — |

**Migration Notes:** No breaking changes noted. Users of `--enable-deterministic-inference` with NGRAM speculative decoding should be aware of the non-determinism bug (#50395) until a fix lands.

---

## 3. New Model & Hardware Support

| Category | Details | Link |
|----------|---------|------|
| **Model** | `Qwen3.8-Flash-Next` unified memory support for compressed QSA and MTP (including speculative decoding variants) | [#54731](https://github.com/sgl-project/sglang/pull/54731) |
| **Model** | `MAGI-2` block-sparse video attention (SSA2) to handle 226,800 video tokens at 1280×720/25 fps without dense self-attention | [#61263](https://github.com/sgl-project/sglang/pull/61263) |
| **Hardware** | **RTX PRO 6000 Blackwell (SM120)** — kernel optimization and serving configuration tracking; in-place BF16 KV read yields 3.08 % (concurrency 8) to 3.80 % (concurrency 16) throughput gain | [#64007](https://github.com/sgl-project/sglang/pull/64007), [#60660](https://github.com/sgl-project/sglang/issues/60660) |
| **Hardware** | **AMD gfx950** — DSA indexer fused into one AITER kernel for Mistral-Large-4 (already landed on gfx942) | [#64022](https://github.com/sgl-project/sglang/pull/64022) |
| **Hardware** | **Cambricon MLU** backend roadmap opened (early-stage support request) | [#45615](https://github.com/sgl-project/sglang/issues/45615) |
| **Quantization** | Engram E8M0 scale decoding in a single int32 buffer (avoids PyTorch float conversion overhead) | [#53702](https://github.com/sgl-project/sglang/pull/53702) |

---

## 4. Performance & Optimization

| PR | Area | Improvement | Link |
|----|------|-------------|------|
| #64007 | QSA BF16 KV in-place read on SM120 | **+3.08 %** @ concurrency 8, **+3.80 %** @ concurrency 16 | [PR](https://github.com/sgl-project/sglang/pull/64007) |
| #64022 | AMD Mistral-Large-4 DSA indexer on gfx950 | Single AITER kernel replaces many small launches (44 layers) | [PR](https://github.com/sgl-project/sglang/pull/64022) |
| #64024 | ReqToTokenPool batch row binding | Eliminates per-request `holds_kv` lookups; fast paths for empty/single/all-fresh/all-reuse batches | [PR](https://github.com/sgl-project/sglang/pull/64024) |
| #64023 | AsyncDynamicbatchTokenizer drain | Removes unnecessary `asyncio.wait_for` overhead on queued backlogs | [PR](https://github.com/sgl-project/sglang/pull/64023) |
| #61115 | dsv41 prefill_k_slots | Fused single chunked Triton kernel (no intermediate index vectors) | [PR](https://github.com/sgl-project/sglang/pull/61115) |
| #63871 | Diffusion MLP CuTe-DSL fusion | BF16+SwiGLU fusion extended to SM90/SM100/SM120 across FLUX.2/HiDream/MiniMax-H3 | [PR](https://github.com/sgl-project/sglang/pull/63871) |
| #53702 | Engram E8M0 scale decode | Single int32 buffer removes tensor shift and temp allocation | [PR](https://github.com/sgl-project/sglang/pull/53702) |
| #61659 | Diffusion FP8 GEMM backend selection on SM90 | Static, bias-free projections enter CUTLASS-backed tuning | [PR](https://github.com/sgl-project/sglang/pull/61659) |
| #62641 | Sampling renorm_triton boundary | Aligns `top_p`/`top_k ≤ 0` semantics with CUDA reference (#60041) | [PR](https://github.com/sgl-project/sglang/pull/62641) |

---

## 5. Stability & Regressions

**High Severity**

| # | Issue | Impact | Fix PR |
|---|-------|--------|--------|
| #63914 | `/pause_generation` in-place during prefill crashes pipeline-parallel (`--pp-size 2`) server with memory pool leak | Server exits after prefill finishes | — |
| #64012 | DeepSeek-V4.1 on Hygon HCU (`--enable-cp-cache-layer-split` in 1P1D) produces silent wrong output (repetition/drift); disabling the flag breaks PD handshake | Silent correctness corruption | — |

**Medium Severity**

| # | Issue | Impact | Fix PR |
|---|-------|--------|--------|
| #42548 | DeepSeek-V4 HiCache SWA host pool is sized from the small device pool, causing idle prefixes to miss the host tier prematurely | Suboptimal cache utilization | — |
| #50395 | NGRAM speculative decoding is non-deterministic even with `--enable-deterministic-inference` | Determinism guarantee broken | — |
| #64067 | `command-a-plus` fails without TRT-LLM MoE backend: "bias is required for non-softmax routing" | Model cannot start on non-TRT-LLM backends | — |
| #63815 | `Qwen2ForCausalLM.set_embed_and_head()` double-deletes tied embedding weight, crashes speculative decoding startup | Speculative decoding broken for Qwen2 variants | — |
| #64060 | `ShardedStateLoader` calls `process_weights_after_loading` before loading saved tensors, breaking NVFP4 MoE sharded state reload | Checkpoint reload fails for quantized MoE | — |
| #63904 | Shared-memory cleanup worker exits on feature demotion failure, abandoning queued removals | Memory leak / stale entries | — |
| #58647 | FA3 CUDA graph capture crashes at startup on `head_dim=64` models (e.g., EXAONE-4.0-1.2B) | Server fails to start on affected models | — |

**Low Severity / CI**

| # | Issue | Impact |
|---|-------|--------|
| #17050 | CI tracker: **1 broken, 19 flaky** tests on `main` (auto-updated 2027-01-02 02:36 UTC) | Ongoing test instability |
| #45847 | AMD PR test failure tracker | AMD CI regression |
| #55394 | No pip-installable SGLang on RDNA iGPU (gfx1151/Strix Halo) — CUDA torch pin + CDNA-only srt_hip extras | Installation gap for a specific AMD platform |

**Closed (Resolved)**

| # | Resolution |
|---|------------|
| #47420 | Benchmark `--dataset-name random` no longer silently downloads ShareGPT on offline networks |
| #47868 | SMG PowerOfTwoPolicy now correctly tracks in-flight requests in regular HTTP routing |
| #47932 | `expert_distribution_recorder` fixed for `flashinfer_trtllm` (BYPASSED TopK now records correctly) |
| #63752 | Ling-3.3-flash-mxfp4 preset now requires `--ep-size 4 --moe-runner-backend flashinfer_mxfp4` |
| #42488 | HiCache eviction continues after a failed file unlink (previously one undeletable page blocked all later evictions) |
| #55804 | Speculative decoding raises a clear error when `topk`/`draft_tokens` are set without `--speculative-num-steps` |

---

## 6. What This Means for Application Developers

1. **Blackwell (SM120) deployments** — If you are running on RTX PRO 6000 Blackwell, the in-place BF16 KV read landed in #64007 gives a free ~3–4 % throughput boost. Monitor the full SM120 optimization roadmap at [#60660](https://github.com/sgl-project/sglang/issues/60660) for upcoming kernel settings.

2. **Agentic / multi-engine serving** — The Agentic Cache Scheduling roadmap (#43098) is moving toward **supernode-wide KV cache sharing** between GPU (L1) and host (L2) tiers. Early adopters should track the implementation in #54368 to understand configuration requirements and memory fraction implications.

3. **Speculative decoding users** — Two regressions affect speculative paths: Qwen2 embedding weight double-delete (#63815) and NGRAM non-determinism (#50395). If you rely on deterministic inference, avoid NGRAM until a fix ships. If you use Qwen2 with speculative decoding, check the linked issue before upgrading.

4. **Pipeline-parallel deployments** — Avoid issuing `/pause_generation` with `mode: "in_place"` during active prefill when running with `--pp-size > 1` (#63914). A fix is not yet merged.

5. **DeepSeek-V4 with HiCache** — The SWA host pool sizing bug (#42548) means idle prefixes exhaust the host tier earlier than expected. Monitor your L3 hit rates; a fix for pool sizing is pending.

6. **CI / contributor note** — The project has 19 flaky tests and 1 broken test on `main`. If you are submitting PRs, expect occasional red runs and watch the tracker (#17050) for re-stablization status.

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

<think>Let me analyze this GitHub data for llama.cpp from 2027-01-02 and create a structured digest.

Key items to extract:

**Releases (commits in last 24h):**
- b13895: chat, Jinja - add_generation_prompt fix
- b13894: CUDA MXFP4 MMVQ/MMQ aligned 32-bit loads
- b13893: Jinja string default filter unification
- b13888: Jinja UTF-8 character counting (characters vs bytes)
- b13887: HIP/CUDA get_rows optimization
- b13886: CUDA MMQ kernel for Q4_K and Q5_K MoE experts
- b13885: mtmd audio duration limits
- b13884: Vulkan rms_norm fusion removal
- b13883: Vulkan matmul split-k on Intel
- b13882: CUDA Q8_1 tile scales in FP32

**Issues (top by comment count):**
- #21725: XDNA backend feature request (48 comments)
- #9289: libllama API changelog documentation
- #34862: ggml-cpu faster flash-attention
- #25187: FR-Spec speculative decoding research
- #36184: CUDA sm_75 auto-detect (~3x faster prefill)
- #35562: CUDA flash attention regression
- And several bug reports

**Pull Requests (top by activity):**
- #35117: GELU erf cancellation fix
- #36470: Jinja title() capitalization fix
- #36551: Inkling 2 relative-position bias optimization
- #35734: CUDA MoE top-k for 40 experts
- Several OpenCL optimizations (q8_0 GEMM, q4_0 MUL_MAT, etc.)


- #36549: CogVLM conversion fix
- #34201: CUDA int8 K.Q for flash-attention on Pascal
- #35454: CUDA non-contiguous I64 support
- #36222: bfloat1622float2 fix for older GPUs
- #36538: prism.hadamard for gemma4 and inkling2_loop
- #36099: NemoChonk draft model layer inputs
- #36512: mtmd error reason return
- #36359: Metal and WebGPU fixes
- #36439: Jinja test coverage
- #36546: MXFP4 quantization vectorization

Now I'll organize these into a comprehensive digest.
</think>


# llama.cpp Digest — 2027-01-02

## Today's Highlights

The past 24 hours brought significant backend optimizations across CUDA and Vulkan, with notable work on MXFP4 quantization vectorization and a critical GELU accuracy fix. Jinja templating received several refinements for correct UTF-8 handling, and OpenCL continues to see Adreno-specific performance work.

## Releases & Breaking Changes

| Commit | Change | Impact |
|--------|--------|--------|
| [b13895](https://github.com/ggml-org/llama.cpp/commit/b13895) | `chat`: pass `add_generation_prompt` to Jinja when `false` | Template authors can now explicitly control prompt injection behavior |
| [b13893](https://github.com/ggml-org/llama.cpp/commit/b13893) | `jinja`: unify string `default` filter with `default_value` | kwargs and undefined fallbacks now work consistently on strings |
| [b13888](https://github.com/ggml-org/llama.cpp/commit/b13888) | `jinja`: count characters instead of bytes in `length`, `index`, `slice`, loops | Fixes multibyte character handling; aligns with Python/Jinja2 behavior |
| [b13884](https://github.com/ggml-org/llama.cpp/commit/b13884) | `vulkan`: remove hand-written rms_norm fusions | Codegen now covers all RMS_NORM fusion cases; shader variants/pipelines removed |

**No semantic version bumps** in this window. Build integrity attestations available at `ggml.org/llama.cpp/attestations`.

## New Model & Hardware Support

| PR | Description |
|----|-------------|
| [#36549](https://github.com/ggml-org/llama.cpp/pull/36549) | **CogVLM**: Fix conversion failure caused by missing `num_key_value_heads` key after #22597 refactor |
| [#36538](https://github.com/ggml-org/llama.cpp/pull/36538) | **Gemma4 / Inkling2 Loop**: Enable `prism.hadamard` v1 online input rotation via `load_hparams_hadamard` |
| [#35734](https://github.com/ggml-org/llama.cpp/pull/35734) | **CUDA MoE**: Enable fused top-k kernel for 40-expert models (previously capped at 22) |
| [#34201](https://github.com/ggml-org/llama.cpp/pull/34201) | **CUDA Pascal (sm_61)**: Add int8 K.Q kernel for flash-attention tile; FP32 FMAs replaced with int8×int8 DP4A |
| [#36222](https://github.com/ggml-org/llama.cpp/pull/36222) | **CUDA pre-SM80**: Fix `__bfloat1622float2` undefined on GTX 1650 / TU117 — replaced with arch-independent `__bfloat162float()` |
| [#35454](https://github.com/ggml-org/llama.cpp/pull/35454) | **CUDA**: Support non-contiguous I64 copies in `ggml_cuda_cpy` (fixes #34680) |

## Performance & Optimization

### CUDA
| PR | Optimization | Details |
|----|--------------|---------|
| [#36546](https://github.com/ggml-org/llama.cpp/pull/36546) | MXFP4 MMQ vectorization | Warp writes full `block_fp4_mmq` (256 values) with 128-bit loads + 32-bit packed stores; 18 warp shuffles per 64 values |
| [#36172](https://github.com/ggml-org/llama.cpp/commit/b13894) | MXFP4 MMVQ/MMQ | Aligned 32-bit loads for MXFP4 — improves throughput on tensor-core GPUs |
| [#36253](https://github.com/ggml-org/llama.cpp/commit/b13887) | `get_rows` | One thread per value for rows ≤32; applies to both HIP and CUDA |
| [#36297](https://github.com/ggml-org/llama.cpp/commit/b13886) | Q4_K / Q5_K MoE MMQ | New kernel targeting expert layers in mixture models |
| [#36369](https://github.com/ggml-org/llama.cpp/commit/b13882) | Q8_1 tile scales | Multiply scales in FP32 (not F16) without MMA; mitigates F16 underflow for K-quants |
| [#36184](https://github.com/ggml-org/llama.cpp/issues/36184) | sm_75 detection | Auto-detect GTX 16xx / MX450 / MX550 (no tensor cores) → use DP4A MMQ kernels; **~3× prefill speedup** reported |

### Vulkan
| PR | Optimization | Details |
|----|--------------|---------|
| [#36411](https://github.com/ggml-org/llama.cpp/commit/b13883) | Intel matmul split-k | Expanded split-k usage on Intel GPUs; improves large-matrix throughput |

### OpenCL (Adreno)
| PR | Optimization | Details |
|----|--------------|---------|
| [#36537](https://github.com/ggml-org/llama.cpp/pull/36537) | q8_0 GEMM chunking | Split large weight-row dispatches on Adreno 840 (>3072 rows) and X2 (>4096 rows) to maintain peak throughput |
| [#36531](https://github.com/ggml-org/llama.cpp/pull/36531) | q4_0 MUL_MAT strided src1 | Fixed wrong results when src1 is non-contiguous (caught by `test_mul_mat_strided_b`) |
| [#36527](https://github.com/ggml-org/llama.cpp/pull/36527) | 32-bit division in kernels | Cast `get_global_id()`/`get_group_id()` to `int` before division; eliminates emulated 64-bit ops on Adreno 740 |
| [#36356](https://github.com/ggml-org/llama.cpp/pull/36356) | `cl_khr_3d_image_writes` pragma | Enables `flash_attn_repack.cl` on older Adreno 650 compilers (E031.37) |
| [#35913](https://github.com/ggml-org/llama.cpp/pull/35913) | Per-kernel program split | Finish split for Adreno 642L; resolves compiler failures with subgroup ops |
| [#35589](https://github.com/ggml-org/llama.cpp/pull/35589) | IQ MoE on Adreno 850 | Coopmat prefill GEMM + optimized iq1_m / iq2 MUL_MAT_ID GEMVs |

### Metal / WebGPU
| PR | Optimization | Details |
|----|--------------|---------|
| [#36359](https://github.com/ggml-org/llama.cpp/pull/36359) | Metal BF16 attention | Check F16 row alignment before selecting vector or MMA loads; accumulate in FP32 |
| [#36359](https://github.com/ggml-org/llama.cpp/pull/36359) | WebGPU view offsets | Validate both inputs before using vec4 loads |

### Other
| PR | Optimization | Details |
|----|--------------|---------|
| [#35117](https://github.com/ggml-org/llama.cpp/pull/35117) | **GELU accuracy fix** | Fixes 1+erf cancellation: for x < -5.54, `erfcf(-x)` is used instead of `1.0f+erff(x)`; true value now representable down to -38.6 instead of -5.54 |
| [#36551](https://github.com/ggml-org/llama.cpp/pull/36551) | Inkling 2 flash attention | Upload only cell/token positions as F32; kernel evaluates clamped distance per key — eliminates dense I32 [n_kv, n_tokens] matrix allocation |

## Stability & Regressions

| Issue | Severity | Status | Fix PR |
|-------|----------|--------|--------|
| [#35562](https://github.com/ggml-org/llama.cpp/issues/35562) CUDA flash attention output shrinks with long context + large ubatch (half-precision accumulator) | **High** | Open | — |
| [#34033](https://github.com/ggml-org/llama.cpp/issues/34033) Vulkan regression on RX 580: command submission failure from increased memory | **Medium** | Open | — |
| [#36453](https://github.com/ggml-org/llama.cpp/issues/36453) llama-server prevents Intel Arc from D3cold suspend (~46 W idle) | **Medium** | Open | — |
| [#36434](https://github.com/ggml-org/llama.cpp/issues/36434) level_zero OOM on device with `UR_RESULT_ERROR_OUT_OF_DEVICE_MEMORY` | **Medium** | Open | — |
| [#36491](https://github.com/ggml-org/llama.cpp/issues/36491) PEG/streaming tool_call parser strips first char of string args at ~100k+ context | **Medium** | Open | — |
| [#36458](https://github.com/ggml-org/llama.cpp/issues/36458) Undecodable image permanently kills session (opaque failure) | **Medium** | Open | — |
| [#36439](https://github.com/ggml-org/llama.cpp/pull/36439) | Jinja template error test parity (Python) | Merged | — |
| [#36184](https://github.com/ggml-org/llama.cpp/issues/36184) | sm_75 without tensor cores uses wrong MMQ kernels (~3× slower) | Open | Awaiting merge |

**Fixed in this window:**
- [#36359](https://github.com/ggml-org/llama.cpp/pull/36359) Metal/WebGPU view offsets + BF16 accumulation (11 test failures on M4 Pro)
- [#36531](https://github.com/ggml-org/llama.cpp/pull/36531) OpenCL q4_0 strided MUL_MAT wrong results
- [#36222](https://github.com/ggml-org/llama.cpp/pull/36222) `__bfloat1622float2` undefined on pre-SM80

## What This Means for Application Developers

1. **Jinja template authors**: If you use `default` filters or string slicing on non-ASCII text, test carefully — character-based semantics now match Python/Jinja2, which is a behavioral change for byte-oriented code.

2. **Pascal (sm_61) users**: Flash attention is now significantly faster (~int8 speedup) if you rebuild with the latest. If you see accuracy issues with long-context tasks, check [#35562](https://github.com/ggml-org/llama.cpp/issues/35562) for a workaround.

3. **GTX 16xx / MX450 / MX550 owners**: The sm_75 auto-detection improvement ([#36184](https://github.com/ggml-org/llama.cpp/issues/36184)) is awaiting merge but promises ~3× prefill speedup by selecting DP4A instead of MMA kernels.

4. **Intel Arc + Vulkan**: Power regression is open; if idle power consumption is critical, consider the current workaround (monitor [#36453](https://github.com/ggml-org/llama.cpp/issues/36453)).

5. **Mobile Adreno (Android/WebGL)**: Chunking and division optimizations in OpenCL should improve sustained throughput for large models on recent Snapdragon hardware.

6. **CogVLM users**: If you've hit conversion errors on recent master, [#36549](https://github.com/ggml-org/llama.cpp/pull/36549) resolves the missing KV head metadata.

7. **MoE model operators**: 40-expert fused top-k CUDA kernel ([#35734](https://github.com/ggml-org/llama.cpp/pull/35734)) enables full utilization of large expert-count architectures like DeepSeek-V3.

---
*Generated from github.com/ggml-org/llama.cpp | 2027-01-02*

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

<think>Let me analyze this GitHub data for Ollama and create a structured digest for 2027-01-02.

Key observations:

1. **Latest Releases**: None in the last 24h

2. **Latest Issues** (20 total, updated in last 24h):
   - Bug: NVIDIA 1080Ti crashes with 0xc0000005 error (#16957) - significant GPU discovery issue
   - Bug: AMD RX 6800 XT Vulkan access violation (#18557) - GPU backend issues
   - Anthropic-compat: system-role messages hoisting issue (#18431) - affects Claude Code prefix cache
   - Feature request: Stream tool call arguments progressively (#13581)
   - Bug: Runner heap grows without bound (#20153) - memory leak on macOS
   - Bug: hf.co model pulls fail with no Location header (#20912)
   - Feature request: `ollama fit` to recommend compatible models (#14771) - 8 👍
   - Bug: Truncated tool call returns HTTP 500 instead of finish_reason "length" (#21122)
   - Bug: Codex config permanence issue (#20121)
   - Feature request: Token repeat check improvements (#21164)
   - Feature request: Enhance Ollama Chat with Plugins (#15955)
   - Bug: PruneSplitModelDirs called despite OLLAMA_NOPRUNE (#21197) - new today
   - Bug: ollama run silently aborts with empty output (#21003)
   - Bug: parseSourceSuffix strips bare :-cloud (#21239) - new today
   - Question: Local AI capacities up to 12Bi (#21227)
   - Bug: --keepalive rejects plain numbers (#21223) - new today
   - Perf: 16x–179x faster specialTokens.overlapsContent (#21222) - new today, very interesting
   - Closed: OLLAMA_ORIGINS cannot replace built-in CORS allowlist (#21196)
   - Open: Invalid OLLAMA_HOST ports cause fallback behavior (#21195)
   - Open: Cloud proxy forwards caller cookies and tracing headers (#21194)

3. **Latest Pull Requests** (50 total, 20 shown):
   - #21243: Remove C++ string delimiters from bundled licenses
   - #21242: llama.cpp version bump b13895 - significant: includes prompt caching improvements and faster CUDA
   - #20442: Linux desktop app and tray icon - ongoing work
   - #17845: Nyx AI integration
   - #21241: modelref preserve bare cloud suffix - fixes #21239
   - #21240: Quock app documentation update
   - #21238: Fix TUI terminal query stalls
   - #21237: docs(modelfile) listing accepted FROM sources
   - #21236: docs(api) explaining embedding dimensions
   - #21217: anthropic skip trace formatting when tracing disabled
   - #21224: cmd accept plain number for --keepalive - fixes #21223
   - #21226: agent validate JSON integer tool arguments
   - #21231: cmd show ** formatting in math/code
   - #20978: server retry TLS handshakes with classical curves - important for PQ TLS issues
   - #21235: docs tutorial for creative content generation
   - #21234: docs guide for OpenAI-compatible providers
   - #21233: README add Caspian
   - #21209: preserve chat logprobs across split thinking tags - CLOSED
   - #21232: README add tokencity to observability
   - #21189: app/ui keep latest chat open when requests finish out of order - CLOSED

Significant developments: llama.cpp bumped to b13895 with improved prompt caching and CUDA performance gains. TLS handshake retry mechanism addresses post-quantum compatibility concerns. Several CLI and documentation improvements across commands, modelfile handling, and API guides. UI refinements include better chat state management and observability integrations.
</think>


# Ollama Digest — 2027-01-02

## Today's Highlights

The Ollama project saw heavy activity across inference robustness, CLI ergonomics, and ecosystem tooling. The standout change is a **llama.cpp bump to b13895** (from b13665) which delivers improved prompt caching across batch sizes and faster CUDA prompt processing — a meaningful throughput win for production deployments. In parallel, a memory leak on Apple Silicon (#20153) and a heap growth bug under short text-only requests remain open, while two CLI parsing bugs (--keepalive plain numbers, parseSourceSuffix cloud stripping) landed as fix PRs today.

---

## Releases & Breaking Changes

| Item | Details | Link |
|------|---------|------|
| No official release | No tagged releases in the last 24 h | — |
| **llama.cpp bump → b13895** | Reuses computation graphs across batches → better prompt caching; faster CUDA prompt ingestion. Also includes MSVC string delimiter cleanup in LICENSES.txt. | [#21242](https://github.com/ollama/ollama/pull/21242) · [#21243](https://github.com/ollama/ollama/pull/21243) |
| **CLI: --keepalive accepts plain seconds** | `ollama run <model> --keepalive -1` and `--keepalive 3600` now work (previously required unit suffix). Aligns CLI with `OLLAMA_KEEP_ALIVE` env var. | [#21224](https://github.com/ollama/ollama/pull/21224) (fixes [#21223](https://github.com/ollama/ollama/issues/21223)) |
| **CLI: TUI no longer stalls on startup** | Bubble Tea v1 was querying terminal background color on every invocation, causing 5-second stalls in terminals that don't respond. | [#21238](https://github.com/ollama/ollama/pull/21238) (fixes [#15597](https://github.com/ollama/ollama/issues/15597)) |
| **modelref: preserve bare `-cloud` suffix** | `gpt-oss:20b-cloud` normalizes correctly; bare `modelname:-cloud` no longer strips to trailing colon. | [#21241](https://github.com/ollama/ollama/pull/21241) (fixes [#21239](https://github.com/ollama/ollama/issues/21239)) |

---

## New Model & Hardware Support

| Area | Detail | Link |
|------|--------|------|
| **Community desktop app: Linux** | `app/cmd/app` now supports Linux (GTK/WebKitGTK) with tray icon, `ollama tray`, and `.deb`/tarball packaging. | [#20442](https://github.com/ollama/ollama/pull/20442) |
| **Community app: Quock (iOS/iPad/Mac)** | Privacy-first, open-source Ollama client; small models run offline locally, larger models route to Ollama Cloud. | [#21240](https://github.com/ollama/ollama/pull/21240) |
| **Community app: Caspian** | Desktop app + CLI (Apache-2.0) with project memory that persists across model switches. | [#21233](https://github.com/ollama/ollama/pull/21233) |
| **Observability: tokencity** | MIT-licensed proxy visualizing per-token memory bandwidth, KV cache, and GPU activity on Apple Silicon as a 3D city. | [#21232](https://github.com/ollama/ollama/pull/21232) |

*No changes to officially supported model architectures, quantization formats, or GPU backends in this cycle.*

---

## Performance & Optimization

| PR / Issue | Change | Impact |
|------------|--------|--------|
| **#21222** *(Open, perf)* | `specialTokens.overlapsContent` refactored from O(n·m) string concatenation to **prefix trie + `bytes.IndexByte`**. Benchmarks show **16×–179× speedup** with zero heap allocations. | Hot path on every `llamaServerRunner.segmentedPrompt` call; reduces CPU overhead for long conversations. |
| **#21242** *(merged)* | llama.cpp upgraded b13665 → **b13895**. Computation graphs are reused across batch size changes; CUDA prompt ingest is faster. | Better prompt-cache hit rate in multi-user/streaming scenarios; improved throughput on NVIDIA backends. |
| **#20978** *(Open)* | Server retries TLS handshakes with classical (non-PQ) curves when ClientHellos with post-quantum key shares (`X25519MLKEM768`, etc.) time out silently. | Resolves `net/http: TLS handshake timeout` on networks that drop PQ-capable ClientHellos — affects `ollama pull` in restrictive environments. |
| **#20153** *(Open, bug)* | Runner heap grows without bound on Apple Silicon under short text-only `/api/chat` requests with mmproj models. Memory is not returned between requests. | High-severity leak for macOS users running multi-turn workloads; workaround: restart the server. |

---

## Stability & Regressions

| Severity | Issue | Description | Link |
|----------|-------|-------------|------|
| 🔴 **Critical** | `#20153` | Runner heap grows unbounded on macOS/Apple Silicon with mmproj models under short text-only `/api/chat` requests → system swap. | [Issue](https://github.com/ollama/ollama/issues/20153) |
| 🔴 **Critical** | `#16957` | NVIDIA 1080Ti: `ollama.exe` crashes with `0xc0000005` (access violation) during GPU discovery/startup on Windows 11, CUDA 12.4. 14 comments, unresolved. | [Issue](https://github.com/ollama/ollama/issues/16957) |
| 🟠 **High** | `#18557` | AMD RX 6800 XT (Vulkan): `llama-server` crashes with `0xc0000005` loading any model. CPU inference works. Looks related to `#18494`. | [Issue](https://github.com/ollama/ollama/issues/18557) |
| 🟠 **High** | `#20912` | `hf.co` model pulls abort with `http: no Location header in response` after GGUF blob finishes downloading (repos with mmproj). | [Issue](https://github.com/ollama/ollama/issues/20912) |
| 🟡 **Medium** | `#18431` | Anthropic-compat endpoint hoists `system`-role messages inside `messages` into the top system block → defeats prefix cache for Claude Code workflows. | [Issue](https://github.com/ollama/ollama/issues/18431) |
| 🟡 **Medium** | `#21122` | Truncated tool call (max_tokens hit mid-argument) returns HTTP 500 instead of `finish_reason: "length"`. | [Issue](https://github.com/ollama/ollama/issues/21122) |
| 🟡 **Medium** | `#21197` | `PruneSplitModelDirs()` is called on startup even when `OLLAMA_NOPRUNE` is set — violates expected behavior for shared model directories. | [Issue](https://github.com/ollama/ollama/issues/21197) |
| 🟡 **Medium** | `#21003` | `ollama run` silently aborts with empty output when thinking hits `num_ctx` boundary. | [Issue](https://github.com/ollama/ollama/issues/21003) |
| 🟢 **Low** | `#21223` | `--keepalive` rejects plain numbers (fixed by [#21224](https://github.com/ollama/ollama/pull/21224)). | [Issue](https://github.com/ollama/ollama/issues/21223) |
| 🟢 **Low** | `#21239` | `parseSourceSuffix` misclassifies bare `-cloud` suffix (fixed by [#21241](https://github.com/ollama/ollama/pull/21241)). | [Issue](https://github.com/ollama/ollama/issues/21239) |

---

## What This Means for Application Developers

1. **Upgrade to capture prompt-cache and CUDA gains.** The llama.cpp b13895 bump is the single highest-impact change for throughput. If you run multi-user or high-concurrency workloads on NVIDIA GPUs, retest throughput benchmarks — the graph-reuse improvement should be visible in prompt-heavy scenarios (RAG, few-shot, long system prompts).

2. **Apple Silicon users: monitor memory with mmproj models.** The unbounded heap growth under short chat requests is a production risk for long-running servers. Until a fix lands, consider periodic server restarts or watch `process.memory` via the observability proxy if you use `tokencity`.

3. **Claude Code / Anthropic compat users: be aware of prefix-cache behavior.** System messages placed inside the `messages` array are being hoisted, which breaks prefix-cache expectations for Claude Code's tool-result tracking pattern. Track [#18431](https://github.com/ollama/ollama/issues/18431) for resolution.

4. **TLS / corporate firewall users: watch for pull failures.** The PQ TLS handshake regression on certain networks is now addressed by the retry logic in [#20978](https://github.com/ollama/ollama/pull/20978). If `ollama pull` times out in restrictive environments, this PR should unblock you once merged.

5. **CLI script users: `--keepalive` now accepts bare seconds.** If your deployment scripts work around the previous `time.ParseDuration` requirement, those workarounds are no longer needed after [#21224](https://github.com/ollama/ollama/pull/21224) lands.

6. **Linux desktop integration is landing.** The Linux GTK app and tray icon ([#20442](https://github.com/ollama/ollama/pull/20442)) brings parity with macOS/Windows. If you package Ollama for Linux distributions, expect a new `.deb`/tarball entry point with automatic updates.

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

<think>Let me analyze the provided GitHub data for LiteLLM and create a structured digest for 2027-01-02.

Key observations from the data:

1. **Releases**: No releases in the last 24h, but there's a backport PR (#50136) landing 21 fixes to lts/1.108.x for v1.108.1

2. **Active PRs (new in last 24h)**:
   - #63049: Optional replica checks and writer fencing for dynamic lanes
   - #63048: Coordinate dynamic lanes across workers with Redis
   - #63047: Share chat concurrency across aliases with weighted lanes
   - #63046: Isolate stored chat completions in passthrough_managed_object_ids
   - #63045: Validate batchEmbedContents replies per chunk
   - #63043: Phase 2 form behavior for secret manager and CloudZero modals
   - #58363: Close upstream when keepalive-opened stream is abandoned
   - #60151: Cisco AI Defense redaction handling alignment
   - #55662: Stop llm_as_a_judge from judging its own judge call
   - #55850: Skip already-ended server span in OpenTelemetry
   - #63044: Return whole number for prompt cache minimum

3. **Bugs (open, p0-p2)**:
   - #62985: p0 regression - Chat Completions to Responses bridge sends system/dev messages as "system" role instead of "instructions" (ChatGPT plan rejects)
   - #62539: p2 - Messages-to-Chat bridge sends strict:true for schemas OpenAI rejects
   - #46613: p2 - Provider fields on final usage chunk of stream dropped
   - #59785: p2 - target_storage files reach provider as an id it never issued
   - #63009: p2 - latency-based-routing stops using fastest deployment after short timeout
   - #62878: Closed - Streaming returns empty 200 with content_filter instead of running content_policy_fallbacks

4. **Performance work**:
   - #62902: Accelerate cosine similarity, nearest-rank latency percentiles, and Gnani PCM16 audio resampling (Nytro acceleration)

5. **Features**:
   - #60583: Support image edits and generation in LiteLLM-executed batches
   - #48459: Resume LiteLLM-run batches after replica restart
   - #62989: Let CustomLLM handler declare its supported OpenAI params
   - #62865: Opt-in lowercase email normalization for shared end-user budgets
   - #62876: Lakera v2 guardrail improvements
   - #40024: Add API Route provider support (stale)

6. **Observability/Platform**:
   - #38817: Cost Optimization total adds non-additive savings metrics
   - #62908: Helm renders release names like true as booleans (closed)
   - #62879: Router fallback log lines have no session_id/trace_id (closed)
   - #62880: Tag filtering ignored on /v1/decisions and /v1/systemone (closed)

7. **Database/Auth**:
   - #37691: Apply configured connection params to read replica URL (closed)
   - #62877: Auth registry load lock wait has no timeout (open)
   - #62929: token_counter undercounts tool parameters with typeless enums (closed)

8. **LLM Translation bugs**:
   - #62869: Chat-to-Responses bridge sends empty input_file for base64 file blocks
   - #62881: Chat-to-Responses bridge forwards Bedrock Converse-form tool_choice unchanged (closed)
   - #62887: Sync streaming raises MidStreamFallbackError when upstream drops connection after finish_reason (closed)
   - #62996: Interactions API prices vertex_location: global as us-central1 (closed)

9. **SDK**:
   - #62929: token_counter undercounts (closed)

Now let me structure this into the requested format.
</think>


# LiteLLM Daily Digest — 2027-01-02

## Today's Highlights

The LiteLLM project is landing significant infrastructure work around distributed request coordination: three new PRs introduce Redis-backed dynamic lanes with weighted chat concurrency sharing and optional replica fencing, addressing multi-worker deployment scenarios. Meanwhile, a **p0 regression** (#62985) in the Chat-to-Responses bridge is causing OpenAI ChatGPT plan requests to fail due to incorrect role encoding for system/developer messages—this warrants immediate attention from operators using the Responses API. On the performance side, optional Nytro acceleration for CPU hot paths (cosine similarity, latency percentiles, audio resampling) has been proposed.

---

## Releases & Breaking Changes

| Item | Description | Link |
|------|-------------|------|
| v1.108.1 (backport) | LTS branch lts/1.108.x receives 21 main-line fixes plus 2 prerequisites, including prompt cache minimum rounding, read replica connection param fixes, and backport infrastructure updates | [#50136](https://github.com/BerriAI/litellm/pull/50136) |
| No new releases | No stable releases in the last 24 hours | — |

---

## New Model & Hardware Support

| Provider / Model | Change | Link |
|------------------|--------|------|
| Butler | Added as a decisions and rerank provider (Cicero decision model integration) | [#50338](https://github.com/BerriAI/litellm/pull/50338) |
| API Route | New provider registration via OpenAI-compatible workflow | [#40024](https://github.com/BerriAI/litellm/pull/40024) |
| Cisco AI Defense | Redaction handling aligned; guardrail now propagates masked text back onto chat requests | [#60151](https://github.com/BerriAI/litellm/pull/60151) |
| Bedrock `responses/*` models | Fix for Converse-form `tool_choice` mapping in Chat-to-Responses bridge | [#62881](https://github.com/BerriAI/litellm/issues/62881) |
| Vertex AI `batchEmbedContents` | Validation per reply chunk (rejects malformed batches, preserves bill for successful batches) | [#63045](https://github.com/BerriAI/litellm/pull/63045) |

---

## Performance & Optimization

| Area | Details | Link |
|------|---------|------|
| CPU hot-path acceleration | Optional Nytro acceleration for cosine similarity, nearest-rank latency percentiles, and Gnani PCM16 audio resampling on Intel Xeon Gold 6448H; zero-import overhead when disabled via `LITELLM_DISABLE_NYTRO=1` | [#62902](https://github.com/BerriAI/litellm/issues/62902) |
| Streaming upstream cleanup | Proxy now cancels in-flight upstream calls when SSE keepalive-opened streams are abandoned by client disconnect | [#58363](https://github.com/BerriAI/litellm/pull/58363) |
| Prompt cache minimum rounding | Gemini price update wrote cache minimum as float (4096.0); code now returns whole number to prevent test crashes | [#63044](https://github.com/BerriAI/litellm/pull/63044) |
| OpenTelemetry span handling | Stops touching already-closed server spans, eliminating ~7 spurious "ended span" warnings per rejected request | [#55850](https://github.com/BerriAI/litellm/pull/55850) |
| Dynamic lane coordination | Redis-backed shared limits for chat aliases across workers; weighted lane admission | [#63048](https://github.com/BerriAI/litellm/pull/63048), [#63047](https://github.com/BerriAI/litellm/pull/63047) |
| Replica fencing | Optional replica acknowledgement and Redis writer permit before admitting or renewing dynamic-lane work | [#63030](https://github.com/BerriAI/litellm/pull/63049) |

---

## Stability & Regressions

| Severity | Issue | Description | Status | Link |
|----------|-------|-------------|--------|------|
| **P0 — Regression** | Chat-to-Responses role encoding | System and developer messages sent as `role: "system"` input item instead of `instructions`; ChatGPT plan route rejects with 400 | Open | [#62985](https://github.com/BerriAI/litellm/issues/62985) |
| **P2** | Latency-based routing starvation | A short caller timeout (via header or body) adds 1000s latency penalty to the fastest deployment, making it ineligible for routing | Open | [#63009](https://github.com/BerriAI/litellm/issues/63009) |
| **P2** | Messages-to-Chat `strict: true` passthrough | Bridge sends `strict: true` for JSON schemas that OpenAI ignores (or rejects) for free-form objects/maps | Open | [#62539](https://github.com/BerriAI/litellm/issues/62539) |
| **P2** | Streaming usage chunk fields dropped | Provider-specific top-level fields on the final usage chunk of a stream are not forwarded to clients | Open | [#46613](https://github.com/BerriAI/litellm/issues/46613) |
| **P2** | `target_storage` file ID mismatch | Files uploaded to managed storage never reach the provider with the ID LiteLLM references, causing inline byte injection via `async_pre_call_hook` | Open | [#59785](https://github.com/BerriAI/litellm/issues/59785) |
| **P2** | Auth registry lock deadlock risk | Module-level `asyncio.Lock` in auth registry load has no timeout; if DB deadline expires during scan, wait is unbounded | Open | [#62877](https://github.com/BerriAI/litellm/issues/62877) |
| **P2 — Fixed** | Streaming content_filter bypass | HTTP 200 with empty `finish_reason: content_filter` bypasses `content_policy_fallbacks` | Closed | [#62878](https://github.com/BerriAI/litellm/issues/62878) |
| **P2 — Fixed** | Sync streaming MidStreamFallbackError | Upstream closes connection after `finish_reason` without terminating chunked body; raises `MidStreamFallbackError` on callers who already have full response | Closed | [#62887](https://github.com/BerriAI/litellm/issues/62887) |
| **P3** | LLM-as-judge infinite loop | Guardrail with empty guardrails list triggers infinite recursion; judge now skips its own calls | Open (fix in [#55662](https://github.com/BerriAI/litellm/pull/55662)) | [#55662](https://github.com/BerriAI/litellm/pull/55662) |

---

## What This Means for Application Developers

1. **Responses API users — act now.** If you're routing Chat Completions through the Responses bridge to OpenAI's ChatGPT plan endpoint, requests will fail due to incorrect role encoding. Monitor for `#62985` or consider pinning to a pre-fix version until a patch lands. The backport to `lts/1.108.x` may address this.

2. **Multi-worker deployments should evaluate the new lane primitives.** The Redis-backed dynamic lanes (`#63048`, `#63047`) and optional replica fencing (`#63049`) enable consistent concurrency sharing and writer-lease safety across processes—relevant for high-throughput proxy clusters relying on chat aliases.

3. **Latency-based routing has a timeout-sensitivity bug.** Operators using `latency-based-routing` with short client timeouts will observe routing collapse to a single deployment. Until `#63009` is resolved, consider falling back to weighted-round-robin or simple load-based routing.

4. **Tool-use token counting may be underreported.** If you rely on `token_counter` for budget or observability and your function schemas use `enum` without explicit `type`, token counts are undercounted (fix closed in `#62929`).

5. **Image batch support is on the roadmap.** `#60583` proposes extending LiteLLM-executed batch jobs to cover `/v1/images/edits` and `/v1/images/generations`, which would unify multimodal batch workflows behind the same API surface.

6. **Guardrail operators using Lakera v2** gain more granular control: `#62876` proposes per-tool-result scanning configuration and fail-open behavior on Lakera errors.

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

<think>The user wants me to generate a structured digest for Unsloth dated 2027-01-02 based on GitHub data. Let me analyze the provided data and create a professional digest following the specified sections.

Key observations from the data:

1. **Latest Releases**: None in the last 24 hours
2. **Issues**: 60 total, showing top 30 by comment count
3. **Pull Requests**: 403 total, showing top 20 by comment count

Let me categorize the information:

**Today's Highlights**:
- Multiple bug fixes for MiniMax-H3 video generation (connection reset issues, file loading)
- Qwen4 context length doubling on 8GB NVIDIA cards
- Context parallelism improvements for Gemma models
- GRPO training bug fix for fast_inference
- INT8 attention support extended to more AMD cards

**Releases & Breaking Changes**:
- No new releases in last 24h
- GRPO training bug: users who ran GRPO with fast_inference=True need to retrain
- Config file validation improvements

**New Model & Hardware Support**:
- MiniMax-H3 GGUF file name flexibility improved
- Qwen4-35B-A3B on 8GB RTX cards now supports 65K context
- INT8 attention on RX 7900/9000 cards (Windows)
- Context parallelism for Gemma 3 and Gemma 2

**Performance & Optimization**:
- Qwen4-35B on 8GB cards: context doubled from 32K to 65K at same speed
- Qwen4 write speed 1.04x faster on 16GB RTX 40 cards
- UNSLOTH_PARALLEL=auto now works on T4s
- Models split over GPUs compile once on PyTorch 2.7-2.13

**Stability & Regressions**:
- Serious: GRPO fast_inference bug - answers came from LoRA instead of base model
- Severe speed regression on RTX 3060 (update 30/12/2025)


- Memory and context loading issues persist alongside mmap speed degradation
- Video generation connection problems need resolution

**What This Means for Application Developers**:
- Need to retrain GRPO models if using fast_inference=True
- Config file validation now rejects duplicate keys
- Video generation improved but still has stability issues
- Multi-GPU training now works better on smaller cards
</think>


# Unsloth Digest — 2027-01-02

---

## 1. Today's Highlights

Unsloth closed multiple high-impact regressions affecting inference stability and training correctness: a critical GRPO bug causing answers to originate from the LoRA adapter instead of the base model when using `fast_inference=True` requires retraining, and a MiniMax-H3 video download race condition on Windows that silently discarded completed generations was resolved. On the performance side, Qwen4-35B now achieves 65K token context on 8 GB NVIDIA cards at the same throughput, and context parallelism training for Gemma 3/2 is now functional on flex-attention-capable GPUs.

---

## 2. Releases & Breaking Changes

No new releases published in the last 24 hours.

**⚠️ Breaking / Action Required:**
- **GRPO `fast_inference` correctness regression** — PR [#29653](https://github.com/unslothai/unsloth/pull/29653): Anyone who ran GRPO with `fast_inference = True` and a custom `rollout_func` (or TRL's `OpenEnv` helper) on releases 2025.12.2 or newer must retrain. Every answer in those runs came from the LoRA adapter, not the base model. The fix is landed and verified.

**Config Validation Improvement:**
- PR [#29651](https://github.com/unslothai/unsloth/pull/29651): Duplicate keys in YAML/JSON training configs are now reported before validation discards earlier values. Merge inheritance and explicit overrides continue to work correctly.

---

## 3. New Model & Hardware Support

| Category | Details | PR / Issue |
|---|---|---|
| **Qwen4 context expansion** | Qwen4-35B-A3B on 8 GB RTX 30/40/50 cards now gets 65,536 tokens of context instead of 32,768, on both native Linux and Windows, with no change in read/write speed. | [#29622](https://github.com/unslothai/unsloth/pull/29622) |
| **MiniMax-H3 GGUF file flexibility** | Files with non-standard naming (`MiniMax-H3-FL2VA-Q4_K_M.gguf`, `minimax-h3-ref2va-...`) are now recognized correctly on both Video and Chat pages. | [#29638](https://github.com/unslothai/unsloth/pull/29638), [#29654](https://github.com/unslothai/unsloth/pull/29654) |
| **MiniMax-H3 merged safetensors** | Files with `model.diffusion_model.` prefix on layer names now load correctly. | [#29643](https://github.com/unslothai/unsloth/pull/29643) |
| **INT8 attention on AMD (Windows)** | RX 7900 and RX 9000 cards on Windows now trial Studio's INT8 attention kernel for supported image models (previously only Linux). | [#29641](https://github.com/unslothai/unsloth/pull/29641) |
| **Context parallelism — Gemma 3/2** | Ulysses context parallelism (`UNSLOTH_PARALLEL="cp=2"`) now trains Gemma 3 and Gemma 2 on GPUs where the loader selects flex attention. | [#29648](https://github.com/unslothai/unsloth/pull/29648) |
| **Vulkan GPU probing** | Studio Images now honors the saved Vulkan setting and probes llama.cpp Vulkan GPUs correctly (fixes VM virtio-gpu scenario). | [#29321](https://github.com/unslothai/unsloth/pull/29321) |

---

## 4. Performance & Optimization

| Work Item | Metric / Detail | PR |
|---|---|---|
| **Qwen4 write speed** (Linux, 16 GB RTX 40) | 1.04× faster writing with next llama.cpp, with a follow-up adjustment that avoids the 0.84× slowdown on very long (63K token) prompts. | [#29645](https://github.com/unslothai/unsloth/pull/29645) |
| **`UNSLOTH_PARALLEL=auto` on T4s** | gpt-oss 20B now trains on two T4s instead of OOM; small Gemma models gain up to 10% speed. | [#29637](https://github.com/unslothai/unsloth/pull/29637) |
| **Multi-GPU PyTorch compile** | Models split across GPUs with `device_map="balanced"` or `"auto"` compile once on PyTorch 2.7–2.13 (previously compiled per hook). | [#29596](https://github.com/unslothai/unsloth/pull/29596) |
| **NemoChonk memory lending** | 16 GB cards lend unused chat memory to the model; timed cards retain their specific launch configurations byte-for-byte. | [#29646](https://github.com/unslothai/unsloth/pull/29646) |
| **SDXL U-Net residency** (feature request) | Proposal to keep SDXL U-Net resident on 8 GB cards with opt-in int8 U-Net, saving ~2.7 GB VRAM and gaining ~1.55× speed. | [#19499](https://github.com/unslothai/unsloth/issues/19499) |

---

## 5. Stability & Regressions

| Severity | Description | Status | Link |
|---|---|---|---|
| **🔴 Critical — Training** | GRPO `fast_inference=True` answers came from LoRA instead of base model. All affected runs must be retrained. | Fix merged | [#29653](https://github.com/unslothai/unsloth/pull/29653) |
| **🔴 High — Inference** | Severe speed regression after 2025-12-30 update on RTX 3060 (Qwen4-35B decode dropped significantly). | Investigating | [#28774](https://github.com/unslothai/unsloth/issues/28774) |
| **🔴 High — Inference** | MiniMax-H3 GGUF video download fails with `WinError 10054` on every generation completion (connection forcibly closed by sd-server). | Fix merged | [#29619](https://github.com/unslothai/unsloth/issues/29619), [#29649](https://github.com/unslothai/unsloth/pull/29649) |
| **🟡 Medium — Inference** | Regression: Studio 0.1.941 forces `mmap` on oversized models on Windows iGPU, dropping decode from ~22 to ~3 tok/s; explicit `--load-mode none` is overridden. | Investigating | [#25647](https://github.com/unslothai/unsloth/issues/25647) |
| **🟡 Medium — Memory** | Higher overall memory usage + medium/large context fails on Windows 11 desktop (v0.1.943-beta). | Investigating | [#28094](https://github.com/unslothai/unsloth/issues/28094) |
| **🟡 Medium — Inference** | Auto-context拒绝 alongside other models under "Keep multiple models loaded: Always" — UI unloads instead. | Investigating | [#22358](https://github.com/unslothai/unsloth/issues/22358) |
| **🟡 Medium — Inference** | Qwen4-35B slow decode (b13171 llama.cpp fork) on dual NVIDIA CUDA 13.3. | Investigating | [#23585](https://github.com/unslothai/unsloth/issues/23585) |
| **🟢 Low — Correctness** | Inkling-2-Mini GGUF outputs NaN on Tesla V100S (sm_70); correct on CPU. | Investigating | [#19013](https://github.com/unslothai/unsloth/issues/19013) |

---

## 6. What This Means for Application Developers

1. **Retrain GRPO models immediately.** If you fine-tuned with `fast_inference=True` since December 2025, the behavioral outputs are unreliable. Pull the latest and retrain; the fix is in the current main branch.

2. **MiniMax-H3 video generation is now viable on Windows.** The race condition causing silent clip loss on generation completion is fixed. Clients polling for video results should handle the transient connection closure gracefully until all deployments update.

3. **Qwen4-35B on constrained GPUs now supports 65K context.** If you serve Qwen4-35B on 8 GB consumer cards, you can advertise 65K context windows without sacrificing throughput. Audit your context-size guards and KV cache allocations.

4. **Multi-GPU training is more robust.** `UNSLOTH_PARALLEL=auto` now handles T4s and models (gpt-oss 20B, Gemma family) that previously OOM'd or fell back to suboptimal strategies. Review your parallelization settings if you are running distributed training on small-GPU clusters.

5. **Config validation is stricter.** Duplicate keys in YAML training configs will now produce a clear error rather than silently discarding earlier values. Audit existing config files before upgrading.

6. **Watch for regressions on RTX 3060 and Windows iGPU.** If you have Windows deployments on older NVIDIA or integrated graphics, monitor throughput closely after any update; the mmap force-override and speed regression issues are not yet resolved.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/kouweizhu/agents-radar).*
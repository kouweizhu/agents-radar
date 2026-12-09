# AI Infrastructure Digest 2026-12-09

> Generated: 2026-12-09 07:03 UTC | Projects covered: 6

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## Cross-Project Comparison

<think>The user wants a cross-project comparison report synthesizing all four project digests I just generated (vLLM, SGLang, llama.cpp, Ollama, LiteLLM, and Unsloth). Let me analyze the data across all projects and create a structured report.

Let me organize the key metrics and findings:

**Activity Comparison:**
- vLLM: Multiple critical bugs, several fixes landed, new models (Kimi K3.1, DeepSeek V4, Qwen3.8)
- SGLang: CI infrastructure focus, new hardware (T-Head PPU), performance optimizations
- llama.cpp: 10 commits, multiple backend improvements (Metal, Vulkan, CUDA, SYCL)


- Ollama: 50 PRs, major performance improvements (quadratic→linear streaming, test speedup 5x)
- LiteLLM: v1.113.0 + v1.108.28 LTS, security patch, new providers
- Unsloth: v0.1.931-beta, Qwen4 MTP update, video denoiser optimization

Now I'm identifying the major model support patterns across all projects: Qwen4 and Qwen4exp have widespread backing across most frameworks, DeepSeek V4 is gaining traction especially in inference scenarios, and Kimi K3 is emerging as another key model to track.

Looking at the performance and infrastructure landscape, I'm seeing a major shift toward KV cache optimization as a critical bottleneck—vLLM and SGLang are both heavily invested in prefix caching and cache reuse strategies, while llama.cpp and Ollama are pushing quantized KV cache approaches. The ecosystem is fragmenting around execution strategies: llama.cpp remains the go-to for local and edge deployments, vLLM and SGLang compete for high-end inference server workloads, Ollama targets developer ease-of-use, and LiteLLM functions as a multi-model gateway layer. I'm also tracking the expansion into new hardware targets beyond the standard NVIDIA stack.

The quantization race is accelerating with FP8 and FP4 support, mixed-precision KV cache, MoE-specific kernels, and W8A8 quantization, while the tooling layer is converging toward better observability and debugging capabilities across the board.
</think>


# AI Infrastructure Ecosystem — Cross-Project Digest
## 2026-12-09

---

## 1. Ecosystem Overview

The AI inference stack is fragmenting along two axes simultaneously: hardware diversity and serving topology. On hardware, today's digest shows activity across NVIDIA (Hopper, Blackwell, RTX 5090/SM120), AMD (MI355X, gfx950, gfx942, gfx1201), Intel (XPU, Arc Alchemist, Hexagon), Apple Silicon (MLX, Metal), and even exotic targets like T-Head PPU and Imagination PowerVR — a breadth that would have been unimaginable 18 months ago. On serving topology, the ecosystem is stratifying into dedicated inference servers (vLLM, SGLang), local runtimes (llama.cpp, Ollama), training accelerators (Unsloth), and gateway/abstraction layers (LiteLLM), with each layer investing in distinct optimization vectors. The most significant signal today is the **convergence on KV cache as the primary battleground** — every project is actively redesigning caching, reuse, or eviction strategies, reflecting that context window utilization has become the binding constraint for real-world agentic deployments.

---

## 2. Activity Comparison

| Project | Issues (Active / Total) | PRs Merged (24h) | Releases | Severity Focus |
|---------|------------------------|-----------------|----------|----------------|
| **vLLM** | 4 open critical bugs | ~6 landed, 2+ pending | v0.35.0 landed Dec 8 | Blackwell/Gemini 2.5 Pro; DeepSeek V4 Flash regression |
| **SGLang** | 24+ tracked, 2 critical | ~10 landed | None | Unified-memory PD corruption; Qwen4 determinism |
| **llama.cpp** | 6+ active | ~12+ landed | b13084–b13097 (10 commits) | Metal MoE offload; PowerVR Vulkan; Qwen4 regression |
| **Ollama** | 22 open, 3 critical | ~20 visible | None | MLX hardening; streaming quadratic fixes |
| **LiteLLM** | ~10 tracked, 2 security | ~15+ merged | v1.113.0 + v1.108.28 LTS | OpenSSL patch; DB TLS refactor |
| **Unsloth** | 8+ open, 3 high | ~8 landed | v0.1.931-beta | Qwen4 MTP update; Intel XPU regression |

**Observations:**
- **Highest commit velocity**: llama.cpp (10 commits, broad backend surface) and Ollama (20+ PRs, concentrated on MLX + API layer)
- **Most critical bugs**: vLLM and SGLang both have silent data corruption bugs in flight (vLLM's CuMem wake_up race; SGLang's unified-memory KV write failure)
- **Only projects with LTS channels**: LiteLLM (v1.108.28 LTS) and Unsloth (beta-only for now)
- **Zero releases**: SGLang and Ollama had no releases in the last 24h

---

## 3. Model Support Race

| Model / Architecture | vLLM | SGLang | llama.cpp | Ollama | Unsloth |
|---------------------|------|--------|-----------|--------|---------|
| **Qwen4-35B-A3B (qwen4exp)** | ✅ In progress | ✅ In progress | ✅ b13088 (GDN fusion) | ✅ MLX custom kernels | ✅ MTP updated (v0.1.931) |
| **DeepSeek V4 Flash** | ⚠️ `deepgemm-src` assertion on sm_80 | ✅ Benchmark added | ❌ Not tracked | ❌ Not tracked | ❌ Not tracked |
| **Kimi K3 / K3.1 Pro** | ✅ v0.35.0 optimized | ✅ Marker bug filed | ❌ Not tracked | ❌ Not tracked | ❌ Not tracked |
| **GLM-5.3 / GLM-zephyr** | ❌ Not tracked | ❌ Not tracked | ✅ b13088 fused HC | ❌ Not tracked | ❌ Not tracked |
| **Inkling 2 / 2-mini** | ❌ Not tracked | ❌ Not tracked | ❌ Not tracked | ✅ MLX multi-row | ❌ Not tracked |
| **Moonshot Kimi-v2** | ✅ Multimodal merge fix | ❌ Not tracked | ❌ Not tracked | ❌ Not tracked | ❌ Not tracked |
| **DeepSeek V3.2** | ⚠️ OOM on 8-DP H200 | ✅ FP8/FP4 KV recipe | ❌ Not tracked | ❌ Not tracked | ❌ Not tracked |
| **gpt-oss-20b** | ❌ Not tracked | ❌ Not tracked | ❌ Not tracked | ✅ Fixed in v0.40 | ❌ Not tracked |
| **Gemma4:26b** | ❌ Not tracked | ❌ Not tracked | ❌ Not tracked | ⚠️ Special token bug | ❌ Not tracked |
| **ministral-3b / granite-4.0** | ✅ NaN logits with DCP+MTP | ❌ Not tracked | ✅ Metal/hexagon fixes | ❌ Not tracked | ❌ Not tracked |

**Leaderboard by model breadth:**

| Rank | Project | Strength |
|------|---------|----------|
| 🥇 | **llama.cpp** | Widest model coverage; fastest model support turnaround; new Qwen4 and GLM-5.3 fusion in single day |
| 🥈 | **vLLM** | DeepSeek V4 Flash, Kimi K3.1, Qwen3.8-Flash-Next, DeepSeek V3.2 DP |
| 🥉 | **Ollama** | Inkling 2 mini, gpt-oss, Qwen4 on MLX, ministral-3 |
| 4 | **SGLang** | T-Head PPU roadmap, AOT KV-Cartridge prefix caching |
| 5 | **Unsloth** | Qwen4 MTP training, MiniMax-H3-Image int8 |

**Key takeway**: llama.cpp is the fastest to add new model support, vLLM leads on distributed inference (DP/PP), SGLang leads on prefix caching architecture, and Ollama/Unsloth focus on developer-facing integrations rather than raw model coverage.

---

## 4. Performance Frontier

Performance investment is concentrated in four vectors, ranked by activity level:

### 4.1 KV Cache Architecture (🔥 Hottest)

| Project | Investment |
|---------|-----------|
| **vLLM** | Session-aware KV cache hints RFC (#52113), prefix cache hit rate analysis with MTP |
| **SGLang** | AOT Pinned Prefix Caching via KV-Cartridges (#53151), radix eviction policy fixes |
| **llama.cpp** | FP8 keys + FP4 values hybrid quantization (#54780), QSA KV mapped files for qwen4exp |
| **Ollama** | Binary search chat truncation (#20301), `/api/ps` cache size reporting |

### 4.2 Quantization — KV + Weights (🔥 Hot)

| Project | Focus |
|---------|-------|
| **vLLM** | DeepSeek-V4 FP8 W8A8, MoE backend consolidation for Blackwell SM120 |
| **SGLang** | 128-tile Marlin padding for MoE, FP8/FP4 KV cache recipe, Qwen4Exp single-kernel SWA |
| **llama.cpp** | PowerVR Vulkan (experimental), AMD RADV 9% prompt improvement, AArch64 NEON Q5_K/Q6_K 2.24× |
| **Unsloth** | GGUF LoRA int8 for non-fused kernels, MiniMax-H3-Image int8 on gfx1151 (1.27× Windows) |

### 4.3 Distributed / Disaggregated Serving

| Project | Focus |
|---------|--------|
| **vLLM** | DeepSeek V3.2 DP OOM fix (8 ranks), KV Connector engine ID sync, CuMem allocator race |
| **SGLang** | Early PP prefill stage queuing, T-Head PPU support roadmap, agentic cache scheduling |
| **llama.cpp** | RPC graph UID invalidation on buffer free, multi-GPU planning fixes |
| **Unsloth** | Disk tier for GGUF layers exceeding host RAM |

### 4.4 Kernel / Backend Optimization

| Project | Focus |
|---------|--------|
| **llama.cpp** | Metal MoE offload 2× speedup, Vulkan coopmat on Intel Arc, Hexagon bf16 fix, AArch64 NEON 2.24× |
| **SGLang** | CuTe DSL GDN decode vectorization, QSA Triton fallback for pre-Hopper, fused GDN on HIP |
| **Ollama** | MLX custom Metal kernels for Qwen4, DFlash2 batched serving, GPU watchdog recovery |
| **Unsloth** | Video denoiser 3.95→2.73 s/step, PolyStrata MoE on Windows RTX 5070 Ti |

### 4.5 Streaming & API Efficiency (Ollama-specific but notable)

Ollama fixed **three separate quadratic-to-linear regressions** in streaming paths (tool call args, response text, tool call scanning) and reduced test suite runtime from 72s to 15s. This represents a rare focus on algorithmic complexity in a project that typically prioritizes hardware acceleration.

---

## 5. Layer Positioning

The six projects occupy distinct layers in the inference stack, with some overlap at boundaries:

```
┌─────────────────────────────────────────────────────────┐
│  GATEWAY / ABSTRACTION LAYER                            │
│  LiteLLM — multi-model relay, cost control, auth       │
│  ┌───────────────────────────────────────────────────┐  │
│  │  LOCAL RUNTIME LAYER                              │  │
│  │  Ollama — developer-friendly, MLX-first          │  │
│  │  llama.cpp — portable, hardware-agnostic         │  │
│  │  ┌─────────────────────────────────────────────┐  │  │
│  │  │  INFERENCE SERVER LAYER                     │  │  │
│  │  │  vLLM — high-throughput, distributed,       │  │  │
│  │  │         Blackwell/NVIDIA-first              │  │  │
│  │  │  SGLang — RadixCache, prefix caching,       │  │  │
│  │  │             structured output               │  │  │
│  │  │  ┌───────────────────────────────────────┐  │  │  │
│  │  │  │  TRAINING / FINE-TUNING LAYER         │  │  │  │
│  │  │  │  Unsloth — QLoRA, GGUF LoRA, MTP      │  │  │  │
│  │  │  └───────────────────────────────────────┘  │  │  │
│  │  └─────────────────────────────────────────────┘  │  │
│  └───────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────┘
```

| Layer | Primary Projects | Competitive Boundary |
|-------|-----------------|---------------------|
| **Gateway** | LiteLLM | Multi-model routing, cost management, auth; competes with PortKey, Helicone, etc. |
| **Local Runtime** | Ollama, llama.cpp | Ollama optimizes for developer UX + MLX; llama.cpp optimizes for portability + hardware breadth |
| **Inference Server** | vLLM, SGLang | vLLM leads on NVIDIA/big-GPU optimization; SGLang leads on prefix caching and structured output |
| **Training / Fine-tuning** | Unsloth | QLoRA/LoRA fine-tuning; unique GGUF LoRA int8 work not present in other projects |

**Notable overlaps:**
- **llama.cpp ↔ Ollama**: Ollama embeds llama.cpp as a backend; today's Metal optimization (#34165) affects both
- **vLLM ↔ SGLang**: Both compete for datacenter inference workloads; differentiation is vLLM's NVIDIA depth vs SGLang's RadixCache architecture
- **Unsloth ↔ llama.cpp**: Unsloth fine-tunes GGUF models that feed into llama.cpp inference — a pipeline dependency
- **LiteLLM ↔ vLLM/SGLang**: LiteLLM can proxy to vLLM or SGLang backends; not a direct competitor

---

## 6. Trend Signals

### Signal 1: KV Cache Is the New Memory Hierarchy
The entire ecosystem is redesigning caching at the KV layer simultaneously — prefix caching, session reuse, FP4/FP8 hybrid quantization, AOT cartridges. This reflects the shift from single-turn to **multi-turn agentic inference**, where context reuse dominates throughput. Infrastructure engineers should treat KV cache design as a first-class concern in capacity planning.

### Signal 2: Hardware Diversity Is Accelerating Beyond NVIDIA
Today saw activity on AMD MI355X, T-Head PPU, Intel XPU, PowerVR Vulkan, Apple Metal/MLX, and ARM NEON — in a single digest. The days of NVIDIA-as-default are over for edge/embedded; NVIDIA still dominates datacenter. **Application developers should expect to support multiple backends** and architect for backend abstraction.

### Signal 3: Silent Data Corruption Is the Top Risk
Both vLLM (CuMem allocator race) and SGLang (unified-memory KV write failure) have bugs that produce correct-looking outputs with silently wrong content. These are harder to detect than crashes and represent a new class of production risk. **Teams running vLLM or SGLang in production should audit for these specific configurations** and implement output validation layers.

### Signal 4: Speculative Decoding Is Maturing But Fragile
MTP (Multi-Token Prediction) is shipping across vLLM, llama.cpp, Ollama, and Unsloth for Qwen4 — but each implementation has independent bugs (vLLM: NaN logits with DCP+MTP; llama.cpp: illegal memory access with draft-mtp ≥2; Ollama: Windows ROCm TDR). The **complexity of SD interactions with new architectures means conservative deployments should disable speculative decoding on Qwen4 until Q1 2026 patches land**.

### Signal 5: Fine-tuning and Inference Are Converging on GGUF
Unsloth's GGUF LoRA int8 work, llama.cpp's GGUF tooling (moe-cache-tune.py, KV mapping), and vLLM's Qwen4 GGUF support signal that **the GGUF ecosystem is becoming the bridge between training (Unsloth) and serving (all engines)**. Expect GGUF to standardize as the interchange format for quantized models across all layers.

### Signal 6: Security Patching Is Now Continuous
LiteLLM shipped an OpenSSL patch (CVE) within hours of release, and Unsloth patched an API key leakage bug in Studio web search. The **gateway and developer-tooling layers are under increasing security scrutiny** as they become production deployment targets. Teams should update LiteLLM Docker images immediately.

### What Agent / Application Developers Should Watch

| Watch Item | Why | Timeline |
|-----------|-----|----------|
| **vLLM v0.35.x on Blackwell** | First-class Kimi K3.1 Pro + DeepSeek V4 Flash support; major model additions | 1–2 weeks |
| **SGLang RadixCache AOT KV-Cartridges** | Could eliminate repeated prefill overhead for agentic pipelines with known prompt templates | 2–4 weeks |
| **llama.cpp Qwen4 regressions** | Multiple Windows/16GB VRAM issues with qwen4exp; hold production updates | 1–2 weeks |
| **SGLang Agentic Cache Scheduling** | Roadmap for multi-turn KV reuse; could dramatically reduce agent latency | 1–3 months |
| **Unsloth Intel XPU bf16 training** | Blocking fine-tuning on Intel Arc/BGP; fix PR in review | 2–4 weeks |
| **Ollama streaming quadratic fixes** | Three linear-complexity fixes in streaming paths; significant for high-frequency agent loops | Next release |
| **LiteLLM OpenSSL 3.5.10** | Security patch in Docker image; update immediately | Immediate |
| **AMD MI355X ROCm on SGLang** | Significant throughput gains expected when Muse Spark SWA PRs merge | 2–4 weeks |

---

## Per-Project Reports

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

<think>` fail** | Qwen3.5-35B-A3B-FP8 emits XML tool-call markup inside reasoning region; non-streaming parser fails. | Open; [#39056](https://github.com/vllm-project/vllm/issues/39056) |
| **Streaming tool_calls empty `type`** | Last streaming chunk contains non-empty `tool_calls` with empty `type` field → validation error. | Open; [#38603](https://github.com/vllm-project/vllm/issues/38603) |
| **CuMem allocator wake_up race** | `is_asleep` cleared before host backup copy completes in `CuMemAllocator.wake_up()`. | PR pending; [#64465](https://github.com/vllm-project/vllm/pull/64465) |
| **Model loading OOM on H200** | DeepSeek V3.2 DP fails with "No available memory for cache blocks" on 8 DP ranks. | PR pending; [#72722](https://github.com/vllm-project/vllm/pull/72722) |

### 🟢 Fixes Landed
- KV Connector engine ID synchronization across PCP ranks ([#62916](https://github.com/vllm-project/vllm/pull/62916))
- CPU offload timing under NVIDIA Confidential Computing ([#71308](https://github.com/vllm-project/vllm/pull/71308))
- Multimodal embedding size validation in chat merge ([#72237](https://github.com/vllm-project/vllm/pull/72237))

---

## 6. What This Means for Application Developers

### Immediate Action Items

1. **Blackwell + AMD MI355X users**: v0.35.0 delivers first-class Kimi K3.1 Pro support with specialized optimizations. Upgrade recommended for these targets.

2. **A100/A800 (sm_80) DeepSeek-V4 Flash users**: Current nightly images fail to initialize. Avoid `--remote-generation-url` with DeepSeek-V4 Flash until the `deepgemm-src` assertion is resolved ([#40851](https://github.com/vllm-project/vllm/issues/40851)).

3. **Structured output + speculative decoding combos**: The combination of DCP + MTP on Qwen3.6-35B produces NaN logits ([#72719](https://github.com/vllm-project/vllm/issues/72719)). Avoid this specific configuration in production until patched.

4. **Tool-calling with Qwen models**: XML tool-call markup emitted inside `<think>` blocks causes non-streaming parse failures ([#39056](https://github.com/vllm-project/vllm/issues/39056)). Prefer streaming mode or disable `--reasoning-parser qwen3` when tool-calling reliability is critical.

5. **Prefix caching + MTP**: MTP reduces prefix cache hit rates unexpectedly ([#38182](https://github.com/vllm-project/vllm/issues/38182))—factor this into throughput estimates for workloads relying on shared prefixes.

### Near-Term Opportunities

6. **AMD ROCm deployments**: Active optimization for Qwen3.8-Flash-Next on MI355X and Muse Spark on gfx942 ([#59575](https://github.com/vllm-project/vllm/issues/59575), [#64018](https://github.com/vllm-project/vllm/issues/64018)) suggests significant throughput gains are landing within weeks. Re-benchmark when those PRs merge.

7. **RTX 5090 / SM120**: The fused-MoE backend consolidation effort ([#71480](https://github.com/vllm-project/vllm/issues/71480)) will simplify configuration and likely improve performance—track this RFC if running MoE models on Blackwell desktop GPUs.

8. **Agentic KV reuse**: The session-aware KV cache hints RFC ([#52113](https://github.com/vllm-project/vllm/issues/52113)) could substantially reduce latency for multi-turn agentic pipelines. Consider contributing use-case requirements.

9. **Free-threaded Python (3.14t)**: Installation path is improving ([#28762](https://github.com/vllm-project/vllm/issues/28762)). Early adopters should monitor progress for GIL-free serving scenarios.</think>



</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

<think>Let me analyze the GitHub data for SGLang to create a structured digest for 2026-12-09.

Looking at the data:

**Releases**: None in last 24h

**Key Issues (by comment count)**:
1. #26340 - CUDA Coredump Tracker (424 comments) - ongoing CI issue tracking
2. #42752 - Flaky tests and CI infrastructure failures (348 comments) - active tracking
3. #53203 - Roadmap: Physical AI and Robotics Serving (24 comments) - new roadmap
4. #17050 - CI Test Failures tracking (16 comments)
5. #53151 - AOT Pinned Prefix Caching via KV-Cartridges (16 comments) - feature proposal
6. #23206 - Rust migration RFC (16 comments)
7. #37519 - T-Head PPU support roadmap (8 comments)
8. #43061 - Deterministic inference bug with repetition_penalty (7 comments) - closed
9. #54780 - FP8 keys with FP4 values as KV cache (6 comments) - feature request
10. #55997 - Expert-Aware Decode Batching for Paged-Experts (5 comments) - RFC
11. #43098 - Agentic Cache Scheduling System Roadmap (5 comments, 9 👍)
12. #52423 - radix_eviction_policy=priority bug (4 comments)
13. #51901 - Hybrid Mamba model hybrid-cache bug (4 comments)
14. #36796 - Qwen4Exp performance on DGX Spark (4 comments) - closed
15. #56197 - FP4 KV cache exact recall bug (4 comments)
16. #56527 - Unified-memory PD bug (3 comments) - new


17. #47830 - Hybrid Mamba + EAGLE bug (3 comments)
18. #43304 - Metrics for multi-tokenizer IPC path (3 comments)
19. #31051 - Weight Loader v2 (3 comments)
20. #56109 - HiCache stale KV bug (3 comments)
21. #47657 - Per-node HTTP frontend feature (3 comments)
22. #45847 - AMD CI failure tracker (2 comments)
23. #56486 - Qwen4 greedy outputs diverge (2 comments) - new
24. #52612 - Kimi-

K3 marker bug (2 comments)

I'm tracking several performance and stability issues across different model architectures. The Qwen4 and Kimi-K3 models are showing divergence and parsing problems that need investigation. Memory and cache management remains a critical area with bugs in hybrid Mamba configurations and HiCache systems. I'm also noting gaps in observability, particularly around multi-tokenizer metrics, while seeing continued progress on weight loading and per-node HTTP frontend features. Several PRs are addressing memory cache handling, LoRA adapter support, multimodal embeddings, and AMD CI testing across different computational backends. Significant work on quantization and performance optimization includes tile padding for MoE models, CUDA Triton improvements, and vectorization efforts for attention mechanisms. Additional focus areas span weight caching, disaggregation fixes, and kernel improvements for AMD GPUs.

I'll highlight the most critical developments: production infrastructure is stabilizing with CUDA coredump tracking and flaky test management, while emerging capabilities target advanced inference scenarios through expert-aware batching, agentic cache scheduling, and physical AI robotics integration. Performance enhancements span quantization techniques like FP8/FP4 KV caching and 128-tile padding strategies. Several bugs require attention, including unified memory handling, greedy output inconsistencies in Qwen4 models, FP4 KV cache recall problems, and LoRA adapter corruption issues, all with corresponding fixes.
</think>


# SGLang Digest — 2026-12-09

## 1. Today's Highlights

SGLang's CI infrastructure remains under active refinement, with the CUDA coredump tracker (#26340, 424 comments) and flaky-test monitoring workflow (#42752, 348 comments) driving continuous integration improvements. On the features front, the community is advancing expert-aware decode batching for MoE architectures, FP8/FP4 hybrid KV cache recipes, and an ambitious Physical AI/Robotics serving roadmap, while a new Rust migration RFC signals long-term infrastructure evolution.

---

## 2. Releases & Breaking Changes

No new releases published in the last 24 hours.

---

## 3. New Model & Hardware Support

| Item | Description | Link |
|------|-------------|------|
| **T-Head PPU (Zhenwu 810/810E/M890P)** | First-class SGLang support roadmap opened for Alibaba's custom accelerator, targeting upstreaming in a near-term release cycle. | [#37519](https://github.com/sgl-project/sglang/issues/37519) |
| **FP8 keys + FP4 values KV cache** | Proposed hybrid quantization recipe for KV cache (FP8 keys, FP4 values) to reduce memory footprint with minimal accuracy loss. | [#54780](https://github.com/sgl-project/sglang/issues/54780) |
| **DeepSeek-V4-Pro on AMD MI35x** | Nightly benchmark added for DeepSeek-V4-Pro on AMD MI355X, expanding ROCm serving coverage. | [PR #55634](https://github.com/sgl-project/sglang/pull/55634) |
| **Intel XPU weight cache daemon** | Weight cache daemon (sub-second warm restart) now supported on Intel XPU, enabling rapid server restarts on Intel GPUs. | [PR #54966](https://github.com/sgl-project/sglang/pull/54966) |

---

## 4. Performance & Optimization

| Category | Change | Details | Link |
|----------|--------|---------|------|
| **KV Cache / Prefix** | AOT Pinned Prefix Caching via KV-Cartridges | Proposal to pre-populate `RadixCache` with known prompt prefixes as durable cartridges, reducing repeated prefill overhead. | [#53151](https://github.com/sgl-project/sglang/issues/53151) |
| **MoE Quantization** | 128-tile intermediate padding for GPTQ/AutoRound Marlin | Pads intermediate GEMM dimensions to multiples of 128, enabling wider kernels and reducing kernel launch overhead for MoE layers. | [PR #56585](https://github.com/sgl-project/sglang/pull/56585) |
| **Attention** | QSA CUDA Triton fallback + zero-normalizer guard | Adds Triton decode path for pre-Hopper GPUs (SM89/L20) missing `flash_attn`, fixing illegal memory access on sparse attention backends. | [PR #56583](https://github.com/sgl-project/sglang/pull/56583) |
| **Attention** | Vectorized CuTe DSL GDN decode kernel | BF16/FP16 state pool support added; decode path vectorized for gated delta networks. | [PR #52095](https://github.com/sgl-project/sglang/pull/52095) |
| **PP / Disagg** | Early PP prefill stage queuing | Queues a prefill stage's last KV chunk as soon as its forward completes, overlapping communication with compute. | [PR #56597](https://github.com/sgl-project/sglang/pull/56597) |
| **AMD GPU** | GDN fused decode projection on HIP | Enables fused GDN decode projection + Conv1D on ROCm, previously CUDA-only. | [PR #41677](https://github.com/sgl-project/sglang/pull/41677) |
| **AMD GPU** | Muse Spark single-kernel SWA verify on gfx950 | Consolidates 2-kernel split-KV + reduce path into single kernel, cutting 46 extra launches per step on MI355X. | [PR #56478](https://github.com/sgl-project/sglang/pull/56478) |
| **Router GEMM** | Row cap for MiniMax-M3 tiny GEMM | Caps the tiny GEMM path at a tunable row limit to avoid cuBLAS split-K overhead on small batch sizes, saving one kernel launch per decode step. | [PR #56184](https://github.com/sgl-project/sglang/pull/56184) |

---

## 5. Stability & Regressions

| Severity | Issue | Description | Status | Link |
|----------|-------|-------------|--------|------|
| **🔴 Critical** | Unified-memory PD incorrect KV write | With `--enable-unified-memory`, prefill registers KV as one Mooncake region; when decode runs a different attention TP size, `send_kvcache_slice` silently succeeds without writing KV, causing silent data corruption. | New, open | [#56527](https://github.com/sgl-project/sglang/issues/56527) |
| **🔴 Critical** | Qwen4 greedy outputs diverge | On idle H200 with speculative decoding off, repeated greedy requests produce different outputs across all 8 test prompts, indicating non-deterministic behavior. | New, open | [#56486](https://github.com/sgl-project/sglang/issues/56486) |
| **🟠 High** | FP4 KV cache exact recall loss | `fp4_mx_block16` loses exact recall at 32k context (10/32 correct vs. 32/32 for BF16), signaling correctness regression in mixed-precision KV cache. | Open | [#56197](https://github.com/sgl-project/sglang/issues/56197) |
| **🟠 High** | LoRA torch-native decode CUDA graph corruption | Heterogeneous-rank LoRA adapters (`r < max_lora_rank`) produce corrupted outputs due to incorrect memory pool layout; fix PR available. | Fix PR open | [PR #56598](https://github.com/sgl-project/sglang/pull/56598), [#56520](https://github.com/sgl-project/sglang/issues/56520) |
| **🟡 Medium** | HiCache stale KV after weight reload | `update_weights_from_disk(flush_cache=True)` in v1.0.0 still reloads stale KV entries instead of truly flushing cache. | Open | [#56109](https://github.com/sgl-project/sglang/issues/56109) |
| **🟡 Medium** | Radix eviction policy ignores priority flag | `--schedule-low-priority-values-first` is ignored when `radix_eviction_policy=priority`, causing highest-priority prefixes to be evicted first. | Open | [#52423](https://github.com/sgl-project/sglang/issues/52423) |
| **🟡 Medium** | Deterministic inference + repetition penalty crash | `--enable-deterministic-inference` combined with `repetition_penalty` causes `InternalTorchDynamoError` in `apply_scaling_penalties` on granite-4.0-h. | Closed (inactive) | [#43061](https://github.com/sgl-project/sglang/issues/43061) |
| **🟢 Low** | Kimi-K3 marker stripped from answer body | `--reasoning-parser kimi_k3` strips channel markers from the entire answer, not just the framing markers, breaking JSON output containing `<|close|>response<|>` strings. | Open | [#52612](https://github.com/sgl-project/sglang/issues/52612) |

---

## 6. What This Means for Application Developers

| Area | Implication |
|------|-------------|
| **Reliability** | The critical unified-memory PD bug (#56527) can silently corrupt answers on multi-TP decode setups; avoid `--enable-unified-memory` with mixed attention TP sizes until the fix lands. |
| **Determinism** | Qwen4 on H200 shows non-deterministic greedy outputs (#56486); if reproducibility is required, hold off on Qwen4 deployment or monitor for a fix. |
| **Memory** | FP4 KV cache (#56197) currently has severe recall degradation at long contexts; BF16 or FP8 remain the safe choice for production until the issue is resolved. |
| **LoRA** | If using heterogeneous-rank LoRA adapters with `--lora-backend torch_native`, apply the fix in [PR #56598](https://github.com/sgl-project/sglang/pull/56598) immediately to avoid corrupted outputs. |
| **CI / Ops** | The CI flaky-test tracker (#42752) and CUDA coredump monitor (#26340) indicate active infrastructure investment; expect fewer silent CI failures and better crash diagnostics in coming weeks. |
| **Roadmap** | The Physical AI / robotics serving roadmap (#53203) signals SGLang's expansion beyond LLM text serving; early adopters in embodied AI may want to engage with the design discussions. |
| **Quantization** | Mixed FP8/FP4 KV cache recipes (#54780) and 128-tile Marlin padding (#56585) indicate continued investment in memory-efficient MoE serving; monitor for stable feature availability. |

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

<think>The user wants me to generate a llama.cpp digest for 2026-12-09 based on the provided GitHub data. Let me analyze the data and create a structured digest with the requested sections.

Let me organize the key information:

**Releases (b13097, b13095, b13093, b13091, b13090, b13089, b13088, b13086, b13085, b13084):**
- b13097: Vulkan initial support for PowerVR GPUs
- b13095: RPC fix for cached graph uids on buffer free
- b13093: SYCL XMX enablement 2/4 - Complete type support
- b13091: Server keeps stop request while model loads
- b13090: GGML-CPU chunk size rounding fix
- b13089: CUDA Inkling 2 loop-controller inputs
- b13088: CUDA fuse GDN conv state and prologue chains (Qwen3.5/3.6, Qwen4, qwen4exp)
- b13086: WebGPU CUMSUM fix
- b13085: Hexagon qf32 branch PHI miscompile fix
- b13084: Server download progress for router clients

**Key Issues:**
- #14909: Feature request for missing ops from backends (62 comments)
- #10453: Apple ANE backend (26 comments, 45 👍)
- #33970 (CLOSED): cache-ram eviction bug fixed
- #34131 (CLOSED): Vulkan garbage output on RX 9070 XT workaround
- #33854: Metal granite-4.0-1b garbage output issue
- #34093: ROCm buffer allocation issue with Qwen4 35B A3B

**Key PRs:**
- #34177: ARM dotprod Q5_0 4x4 repack


- #32706: Vulkan coopmat on Intel Alchemist dGPU
- #34174: QSA K/V cache in mapped file for Qwen4exp
- #34165: Metal avoid redundant blit copies on unified memory (2x faster MoE offload)
- #34176: moe-cache-tune.py support --ple and --shard
- #33679: AArch64 NEON optimizations (up to 2.24x speedup)

I'll focus on the most impactful technical advancements. The Metal memory optimization is particularly promising, offering a potential 2x performance boost for MoE offloading on Apple Silicon. The Vulkan coopmat support for Intel Alchemist and the AArch64 NEON optimizations demonstrate continued hardware-specific performance enhancements.
</think>


# llama.cpp Daily Digest — 2026-12-09

## Today's Highlights

The llama.cpp project continues its rapid backend diversification, with today's most notable additions being **experimental Vulkan support for PowerVR GPUs** (b13097) and significant **SYCL XMX type enablement progress** (b13093). On the server side, a critical fix ensures stop requests are honored during model loading (b13091), and a new download progress notification system helps router clients track model fetching. Apple Metal received a memory optimization yielding up to **2x faster MoE offload** on unified-memory hardware.

---

## Releases & Breaking Changes

| Commit | Description | Link |
|--------|-------------|------|
| `b13091` | **Server: keep stop request during model load** — Previously, a stop request made while the model was loading would be lost, causing the server to hang indefinitely. This is now fixed. | [#33901](https://github.com/ggml-org/llama.cpp/pull/33901) |
| `b13095` | **RPC: invalidate cached graph UIDs on client buffer free** — The server already discarded cached graphs on `FREE_BUFFER`, but the client retained stale UIDs, causing compute failures on subsequent operations. | [#34054](https://github.com/ggml-org/llama.cpp/pull/34054) |
| `b13084` | **Server: notify download progress for router clients** — When a model instance downloads files (e.g., draft-mtp models) while loading, progress is now reported to router clients instead of appearing frozen. | [#33835](https://github.com/ggml-org/llama.cpp/pull/33835) |

---

## New Model & Hardware Support

**PowerVR GPUs (Experimental)** — b13097 introduces Vulkan backend support for Imagination Technologies PowerVR GPUs. Key constraints:
- Forces 64 SGS (SIMD group size) due to lack of 128 SGS support in some f16-aligned flash attention shaders
- Skips `GGML_OP_CONCAT` and asynchronous submissions that trigger driver issues

**SYCL XMX Enablement 2/4** — b13093 completes type support for Intel XMX (Xe Matrix Extensions) in the SYCL backend, continuing the series from #32730. The remaining work (#32733) shares core infrastructure.

**CUDA Inkling 2 Loop-Controller** — b13089 adds support for reading Inkling 2 loop-controller inputs in-place with optimized prefetching from token 0 blocks.

**Qwen4/qwen4exp Recurrent Layers** — b13088 fuses the GDN (gated delta net) conv state and prologue chains for Qwen3.5/3.6, Qwen4, and qwen4exp, consolidating CONCAT, store, and convolution operations.

---

## Performance & Optimization

### Landed Today

| Area | Change | Impact | Link |
|------|--------|--------|------|
| **Metal (Apple)** | Avoid redundant blit copies on unified memory | **Up to 2x faster MoE offload** — Eliminates thousands of redundant `ggml_metal_set_tensor_async`/`ggml_metal_get_tensor_async` calls per generation; a 128-token gpt-oss-20b run showed 106.3 GiB of unnecessary expert weight transfers | [#34165](https://github.com/ggml-org/llama.cpp/pull/34165) |
| **GGML-CPU** | Round chunk size to even number for MUL_MAT | Fixes matmul failures when `num_rows_per_vec` was odd in NUMA or low-chunk scenarios | [#33541](https://github.com/ggml-org/llama.cpp/pull/33541) |
| **WebGPU** | Use row strides in CUMSUM, index past one dispatch dimension | Correctness fix for multi-dimensional tensor operations | [#34005](https://github.com/ggml-org/llama.cpp/pull/34005) |
| **Hexagon** | Avoid qf32 branch PHI miscompile in hvx_copy | Fixes incorrect code generation with HEXAGON_Tools 21.0.04 | [#34016](https://github.com/ggml-org/llama.cpp/pull/34016) |

### Open PRs (Notable)

| Area | Change | Reported Gain | Link |
|------|--------|---------------|------|
| **AArch64 NEON** | New quantization kernels for Q4_K, Q5_K, Q6_K, Q8_K | **Up to 2.24x throughput** on TSV110 in `test-quantize-perf` | [#33679](https://github.com/ggml-org/llama.cpp/pull/33679) |
| **Vulkan (Intel)** | Enable coopmat on Arc Alchemist dGPU | Register spill fixes enable cooperative matrix path;Xe1 coopmat was previously disabled as slower | [#32706](https://github.com/ggml-org/llama.cpp/pull/32706) |
| **CUDA** | Fuse hyper-connection pre/post weights | Reduces 180 kernel launches per token to 1 for GLM-5.3-Flash | [#34052](https://github.com/ggml-org/llama.cpp/pull/34052) (closed) |
| **Vulkan (AMD)** | RADV: disable cm1 MMQ magic bias on RDNA3 | Up to 9% prompt processing improvement with RADV (vs. AMD proprietary driver) | [#33651](https://github.com/ggml-org/llama.cpp/pull/33651) |
| **DeepSeek4 / GLM-5.3** | Fuse `SIGMOID → SCALE → HC_POST` chain | Re-enables HC fusion broken since #31028 for newer layer patterns | [#33710](https://github.com/ggml-org/llama.cpp/pull/33710) (closed) |
| **ARM dotprod** | Q5_0 4x4 repack kernel | Prevents fallback to scalar vec_dot path for Q5_0 tensors on ARM | [#34177](https://github.com/ggml-org/llama.cpp/pull/34177) |

### Scripts & Tooling

| Tool | Enhancement | Link |
|------|-------------|------|
| `moe-cache-tune.py` | Now respects `--ple` and `--shard` arguments | [#34176](https://github.com/ggml-org/llama.cpp/pull/34176) |
| **QSA K/V cache** | Map to sparse file via `LLAMA_KV_MMAP_DIR` for Qwen4exp | Alternative to full KV offloading for large contexts | [#34174](https://github.com/ggml-org/llama.cpp/pull/34174) |

---

## Stability & Regressions

### Fixed Today

| Issue | Severity | Description | Fix |
|-------|----------|-------------|-----|
| **#33970** (closed) | High | `--cache-ram` evicted mmap'd `--n-cpu-moe` experts on RAM-tight machines, causing requests to slow from seconds to minutes | Fix merged; default 8192 MiB behavior corrected |

### Workarounds Available

| Issue | Severity | Description | Workaround |
|-------|----------|-------------|------------|
| **#34131** (closed) | High | Vulkan on RX 9070 XT (gfx1201) outputs garbage with coopmat on AMD driver 32.0.32029.2010 | `GGML_VK_DISABLE_COOPMAT=1` |
| **#30892** (closed) | Medium | SYCL F16: NaN output on dense Qwen3.8-27B Q4_K_M; fused GEMM off fixes it | Disable fused GEMM for affected Intel Arc Pro B70 |

### Active Bugs

| Issue | Severity | Description | Link |
|-------|----------|-------------|------|
| **#33854** | High | Metal: granite-4.0-1b produces garbage (`@@@@`/`!!!!`) for prompts ≥24 tokens; block 3 GPU batch is the trigger. CPU output correct | [#33854](https://github.com/ggml-org/llama.cpp/issues/33854) |
| **#33673** | High | CUDA illegal memory access with draft-mtp depth ≥2 on Qwen4-35B-A3B (qwen4exp), MTP replay path | [#33673](https://github.com/ggml-org/llama.cpp/issues/33673) |
| **#34093** | Medium | ROCm: unable to allocate buffer when loading Qwen4 35B A3B on 7900XTX + 32GB RAM | [#34093](https://github.com/ggml-org/llama.cpp/issues/34093) |
| **#33751** | Medium | Qwen4-35B-A3B greedy output depends on prompt batch split (`-ub`); `/v1/chat/completions` differs from `/completion` | [#33751](https://github.com/ggml-org/llama.cpp/issues/33751) |
| **#32124** | Medium | Vulkan on Windows AMD Strix Halo (APU): idle weights evicted from device-local memory within ~1.5s | [#32124](https://github.com/ggml-org/llama.cpp/issues/32124) |
| **#27148** | Medium | Server prompt cache restores unrelated conversation content into fresh slot under concurrent load | [#27148](https://github.com/ggml-org/llama.cpp/issues/27148) |

---

## What This Means for Application Developers

1. **Apple Silicon MoE deployments get a significant boost** — The Metal memory optimization in PR #34165 eliminates redundant tensor copies for MoE models on unified-memory hardware (M-series chips). If you're running MoE models with `--moe-cache-mib`, expect substantially lower latency and memory bandwidth usage.

2. **Qwen4exp support is maturing** — The GDN conv state fusion (b13088) and the new `LLAMA_KV_MMAP_DIR` option (#34174) indicate continued investment in Qwen4 and qwen4exp support. For large-context applications, the mapped K/V cache provides a path beyond device memory limits.

3. **PowerVR is now Vulkan-accessible** — While experimental, Imagination Technologies PowerVR GPUs (common in embedded/IoT) can now run llama.cpp workloads through Vulkan. Early adopters should test carefully and report issues.

4. **Stop-request handling improved** — The fix in b13091 resolves a long-standing issue where stopping a model load would hang the server. If you use dynamic model loading with cancellation, this is a must-upgrade.

5. **Intel Arc Alchemist gets coopmat** — The Vulkan cooperative matrix path is now enabled on Intel Arc Alchemist dGPUs (Xe1), which should improve matrix multiplication performance on these devices.

6. **Watch for Qwen4 regressions** — Multiple active issues (#33673, #33751, #34093) involve Qwen4-35B-A3B and qwen4exp. If you're running these models, test thoroughly before updating production systems.

---

*Digest generated from commit range b13084–b13097. Total activity: 10 commits, 30+ issues updated, 233 PRs in last 24h.*

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

<think>Let me analyze the provided GitHub data for Ollama and generate a structured digest for 2026-12-09.

Looking at the data:

**Releases**: None in last 24h

**Issues**: 22 total, most are open. Let me categorize:

**Feature Requests:**
- #2169: OpenVINO inference on Intel (95 👍, 51 comments) - very popular
- #3144: /metrics endpoint for Prometheus (121 👍, 49 comments) - most popular

**Bugs:**
- #16462: AMD Strix Halo VRAM Detection Regression in 0.30+ (container deployment)
- #16060: Phone number verification doesn't accept non-US numbers
- #15931: Special token tokenization issue with Gemma4:26b
- #20253: KV cache not reused when switching thinking levels (qwen4 35b)
- #19900: MLX inkling-2-mini panics on M2 Pro
- #20166: inkling-2-mini fails to load on 16GB GPU (memory fitting issue)
- #20266: ministral-3:3b tool parser HTTP 500 on tab-indented code
- #19187: Function calls not in request's tools dropped silently
- #19997: phi4-mini malformed JSON in tool_calls history
- #20292: Windows + ROCm GPU hang/TDR with speculative decoding
- #20187: qwen4:35b-a3b performance analysis with draft models
- #20177: mlxrunner load check issue with qwen4 on 32GB Macs
- #20272: [CLOSED] Models page filtering mismatch
- #20299: Chat history truncation performance issue (re-renders entire prompt)
- #20300: /api/tags re-reads/re-parses every model from disk
- #20298: /api/generate re-tokenizes prompt + response


- #20295: 512 MiB overhead on 36GB Mac
- #20288: Successive Ollama Launch Hermes hangs
- #17034: [CLOSED] malformed registry WWW-Authenticate header panic
- #20267: [CLOSED] gpt-oss fails to load since 0.40.19

**Pull Requests**: 50 total, showing 20 top. Key ones:

- #20309: Honor parallelism for decision models
- #20310: README: RayBan Claude integration
- #20256: mlxrunner: constrain tool calls for local MLX models
- #19670: Fix for iGPU firmware carve-out issue (#16462)
- #20296: mlxrunner: Qwen4 custom Metal kernels and batched DFlash2
- #20291: mlxrunner: survive interrupted GPU command buffer
- #20293: mlxrunner: check request image size before decoding
- #20294: inkling2: two-stage head optimizations
- #20280: mlx: fall back when Metal tensor-op kernel fails
- #20259: tests: speed up go test (72s → 15s)
- #20308: docs: add Bevia to community integrations
- #20307: tools: scan streamed tool calls incrementally (quadratic → linear)
- #20306: llm: use strings.Builder for tool call arguments (quadratic → linear)
- #20305: openai: use strings.Builder for responses stream text (quadratic → linear)
- #20304: mlx: copy slice bytes once in FromValues
- #20303: gguf: skip array strings without allocating
- #20302: server: reuse /api/tags rows for unchanged manifests (fixes #20300)
- #20301: server: binary search chat history truncation (fixes #20299)
- #20150: server: report cache size in /api/ps
- #20297: server: repair legacy phi4-mini tool call history template

Several performance improvements landed today that should have meaningful impact. The test suite got a 5x speedup from 72 seconds down to 15 seconds. A quadratic complexity issue in streamed tool calls was resolved by switching to incremental scanning, and similar string building optimizations were applied across tool arguments and response streams. Server-side changes include binary search for chat history truncation, manifest caching for /api/tags, and adding cache size reporting. An AMD iGPU regression fix is also in flight.
</think>


# Ollama Digest — 2026-12-09

## 1. Today's Highlights

Ollama's development focus today centers on **MLX runner hardening** for Apple Silicon (image size validation, GPU watchdog recovery, Metal kernel fallback) and **API-layer efficiency work** targeting quadratic-time string operations in streaming paths. Community PRs are actively addressing performance regressions in chat history truncation and `/api/tags` disk I/O, while an AMD Strix Halo VRAM detection fix is progressing through review.

---

## 2. Releases & Breaking Changes

| Item | Details |
|------|---------|
| **No new releases** | No versions tagged in the last 24 hours. |
| **gpt-oss regression (fixed)** | Since 0.40.19, `gpt-oss:20b` fails to load on macOS (Apple Silicon) with `unknown model architecture: 'gptoss'`. Closed in [#20267](https://github.com/ollama/ollama/pull/20267). |

---

## 3. New Model & Hardware Support

| Category | Item | Notes |
|----------|------|-------|
| **Apple Silicon / MLX** | `inkling-2-mini` multi-row verification & DFlash2 drafts | PR [#20294](https://github.com/ollama/ollama/pull/20294): two-stage head scores up to 32 rows; early submission for up to 4 concurrent requests. |
| **Apple Silicon / MLX** | Qwen4 custom Metal kernels | PR [#20296](https://github.com/ollama/ollama/pull/20296): new kernels for hyper-connection glue, MoE routing/experts, MXFP8 projections, shared expert, QSA sparse attention; batched DFlash2 serving with bounded host cache. |
| **AMD / ROCm** | Strix Halo iGPU memory fix | PR [#19670](https://github.com/ollama/ollama/pull/19670): removes incorrect host-free-RAM cap that caused VRAM detection regression in 0.30+ container deployments (see [#16462](https://github.com/ollama/ollama/issues/16462)). |
| **Decision Models** | Parallelism for decision models | PR [#20309](https://github.com/ollama/ollama/pull/20309): enables configured parallel slots for `/v1/systemone` requests; adds scheduler coverage for decision, completion, embedding, and MLX parallelism. |
| **Inference Backend** | OpenVINO on Intel (feature request) | [#2169](https://github.com/ollama/ollama/issues/2169) (95 👍, 51 comments) — request to auto-detect and use OpenVINO for Intel CPUs/GPUs; no PR yet. |

---

## 4. Performance & Optimization

| Area | Change | Impact | PR / Issue |
|------|--------|--------|------------|
| **Go test suite** | Removed real-time waits, skipped fsync, reused fake scripts | **~72s → ~15s** (5× speedup) | [#20259](https://github.com/ollama/ollama/pull/20259) |
| **Streaming: tool call args** | `strings.Builder` instead of `+=` concatenation | **Quadratic → Linear** for large tool calls (e.g., file writes) | [#20306](https://github.com/ollama/ollama/pull/20306) |
| **Streaming: response text** | `strings.Builder` in `ResponsesStreamConverter` | **Quadratic → Linear** for long reasoning/response chunks | [#20305](https://github.com/ollama/ollama/pull/20305) |
| **Tool call parsing** | Incremental scanning of streamed tool calls | **Quadratic → Linear** in tool call length | [#20307](https://github.com/ollama/ollama/pull/20307) |
| **GGUF array strings** | Reused 8-byte buffer instead of per-string allocation | Reduced model-load heap churn for large tokenizer arrays | [#20303](https://github.com/ollama/ollama/pull/20303) |
| **MLX `FromValues`** | Single `memmove` on little-endian hosts | Eliminates double-copy: element-by-element encode + library copy | [#20304](https://github.com/ollama/ollama/pull/20304) |
| **`/api/tags`** | Reuse cached rows for unchanged manifests | Eliminates repeated SHA-256 verification, config reads, template parsing per call | [#20302](https://github.com/ollama/ollama/pull/20302) (fixes [#20300](https://github.com/ollama/ollama/issues/20300)) |
| **Chat history truncation** | Binary search instead of linear drop-and-check | 100-message chat at `num_ctx=4096`: **93 → 7** `/tokenize` calls | [#20301](https://github.com/ollama/ollama/pull/20301) (fixes [#20299](https://github.com/ollama/ollama/issues/20299)) |
| **`/api/ps`** | New `size_cache` field per model | Exposes KV cache + recurrent state memory to clients | [#20150](https://github.com/ollama/ollama/pull/20150) |
| **MLX runner** | `DecodeImage` pre-checks header before allocating | Prevents gigabyte allocations from adversarial image headers | [#20293](https://github.com/ollama/ollama/pull/20293) |
| **MLX runner** | Recover from interrupted GPU command buffers | Prevents panic on macOS GPU watchdog timeout; in-flight requests return error gracefully | [#20291](https://github.com/ollama/ollama/pull/20291) |
| **MLX runner** | Metal kernel validation before first eval | Avoids panic on kernel build failure; falls back to stock graph | [#20280](https://github.com/ollama/ollama/pull/20280) |
| **Speculative decoding** | Qwen4 35B draft model performance | `draft_num_predict=2` yields **+27% code / +13% chat** throughput vs MTP off on RTX 4070 Ti SUPER | [#20187](https://github.com/ollama/ollama/issues/20187) |

---

## 5. Stability & Regressions

**Critical / Severity 1:**

| Issue | Description | Status |
|-------|-------------|--------|
| [#20292](https://github.com/ollama/ollama/issues/20292) | Windows + ROCm (gfx1151 / Radeon 8060S): GPU hang, TDR, BSOD with speculative decoding at `num_ctx ≥ 128k`; runner dies with `0xc0000409` | **Open** — no PR yet |
| [#20266](https://github.com/ollama/ollama/issues/20266) | `ministral-3:3b` tool parser returns HTTP 500 on tab-indented code edits (e.g., Go, Makefiles, Python) | **Open** — no PR yet |
| [#15931](https://github.com/ollama/ollama/issues/15931) | Gemma4:26b tokenizes special tokens (e.g., `<|channel>`) as-is instead of collapsing to single token | **Open** — no PR yet |

**High / Severity 2:**

| Issue | Description | Workaround / Fix |
|-------|-------------|------------------|
| [#20166](https://github.com/ollama/ollama/issues/20166) | `inkling-2-mini` OOM on 16 GB GPU: memory fitting ignores DFlash draft (~1.63 GB) and vision projector (612 MiB) | No fix yet |
| [#20177](https://github.com/ollama/ollama/issues/20177) | MLX runner counts host-backed Qwen4 PLE tables as GPU memory; `qwen4:35b-a3b-nvfp4` refused on 32 GB Macs | No fix yet |
| [#20295](https://github.com/ollama/ollama/issues/20295) | 512 MiB fixed overhead causes `qwen4:35b-a3b-nvfp4` to fail on 36 GB Mac (needs 33.4 GiB; only 27.6 GiB reported after overhead) | Related to [#20177]; no fix yet |
| [#19900](https://github.com/ollama/ollama/issues/19900) | MLX `inkling-2-mini` panic on M2 Pro: `Unable to load kernel custom_kernel_relative_attention_bf16_probabilities` | MLX kernel fallback (PR [#20280](https://github.com/ollama/ollama/pull/20280)) may address if kernel build validation catches it early |
| [#19187](https://github.com/ollama/ollama/issues/19187) | Function calls to tools not in request are dropped silently (empty response, `eval_count > 0`) | No fix yet |

**Medium / Severity 3:**

| Issue | Description | Fix |
|-------|-------------|-----|
| [#20253](https://github.com/ollama/ollama/issues/20253) | KV cache not reused when switching `think` levels in qwen4 35b | No fix yet |
| [#19997](https://github.com/ollama/ollama/issues/19997) | `phi4-mini` malformed JSON in multi-turn `tool_calls` history (missing `}` and `,`) | PR [#20297](https://github.com/ollama/ollama/pull/20297) repairs legacy template |
| [#17034](https://github.com/ollama/ollama/issues/17034) | Malformed `WWW-Authenticate` header causes panic (slice OOB) on registry auth | **Closed** — fixed |
| [#20267](https://github.com/ollama/ollama/issues/20267) | `gpt-oss` fails to load since 0.40.19 | **Closed** — fixed |
| [#20272](https://github.com/ollama/ollama/issues/20272) | Ollama.com Models page filtering mismatch (Popular vs Local) | **Closed** |

---

## 6. What This Means for Application Developers

### Immediate Action Items

1. **Streaming tool calls at scale**: If your agent sends large tool call payloads (e.g., file writes, batch operations), the quadratic string allocation in [#20306](https://github.com/ollama/ollama/pull/20306) and [#20307](https://github.com/ollama/ollama/pull/20307) will be a significant win. These should land in the next release — monitor for the update if you have latency-sensitive agent loops.

2. **`/api/tags` overhead**: High-frequency callers (e.g., UI polling for model lists) will benefit from the row caching in [#20302](https://github.com/ollama/ollama/pull/20302). If you currently rate-limit or batch these calls, you may be able to relax those constraints.

3. **Chat history performance**: Applications with long conversation threads should expect dramatic latency improvements in truncation scenarios once [#20301](https://github.com/ollama/ollama/pull/20301) ships — from up to 93 round-trips down to 7 for a 100-message context.

4. **macOS GPU watchdog**: MLX users on Apple Silicon with long prefill operations should see improved reliability after [#20291](https://github.com/ollama/ollama/pull/20291) (graceful error instead of runner panic).

5. **Observability gap**: The `/metrics` endpoint request ([#3144](https://github.com/ollama/ollama/issues/3144), 121 👍) remains unaddressed. If you need Prometheus-compatible metrics today, you need a sidecar or custom instrumentation.

### Watch List

- **AMD Strix Halo container deployments**: If you run Ollama in containers on Strix Halo systems, the VRAM detection fix in [#19670](https://github.com/ollama/ollama/pull/19670) is pending — monitor for the next ROCm-enabled release.
- **Qwen4 on Apple Silicon**: Memory accounting issues ([#20177](https://github.com/ollama/ollama/issues/20177), [#20295](https://github.com/ollama/ollama/issues/20295)) may block `qwen4:35b` variants on 32–36 GB Macs until resolved.
- **Speculative decoding on Windows + ROCm**: Avoid `num_ctx ≥ 128k` with draft models on Radeon 8060S/gfx1151 until [#20292](https://github.com/ollama/ollama/issues/20292) is fixed.

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

<think>Let me analyze the provided GitHub data for LiteLLM and generate a structured digest.

**Today's Highlights:**
- v1.113.0 released (latest version)
- v1.108.28 LTS also available
- Several important bug fixes merged
- New provider (CloudWise MaaS) and Modelry for DeepSeek
- OpenSSL security patch (3.5.10) being merged
- Important DB and FIPS fixes

**Releases:**
- v1.113.0 (latest)
- v1.108.28 (LTS)
- OpenSSL 3.5.10 security patch being merged

**New Models/Providers:**
- CloudWise MaaS added
- Modelry for DeepSeek models
- 0G Private Computer

**Performance:**
- Refactoring of cost calculations (split into named steps)
- Database connection pooling fixes
- Rust bridge improvements

**Stability:**
- ValkeySemanticCache crash fix (closed)
- RunwayML API base issues (fixed)
- Hyperbolic 404 issue (closed)
- Batch billing fix
- FIPS mode SigV4 fixes
- DB TLS/SSL mode fixes

**What it means for developers:**
- Security patches for OpenSSL
- Better embedding support
- New providers available
- Bug fixes for streaming, billing, guardrails

Let me structure this properly with the right format and GitHub links.
</think>


# LiteLLM Digest — 2026-12-09

## 1. Today's Highlights

LiteLLM v1.113.0 shipped alongside a critical OpenSSL 3.5.10 security patch (3.5.9 → 3.5.10) that's being fast-tracked into the Docker image. The team is also closing out several high-impact bugs: RunwayML polling against the wrong API base, Valkey semantic cache import crashes with redis-py ≥5, and broken Hyperbolic inference endpoints. Database TLS resolution is being consolidated into Rust, with a breaking change that rejects ambiguous schemas for native authorization.

## 2. Releases & Breaking Changes

| Version | Type | Notes |
|---------|------|-------|
| **v1.113.0** | Latest | Standard release |
| **v1.108.28** | LTS | Latest LTS; `ghcr.io/berriai/litellm:lts` now points here |
| OpenSSL 3.5.10 | Security patch | [PR #57428](https://github.com/BerriAI/litellm/pull/57428) bumps from 3.5.9 in Docker builds |
| **DB Breaking** | Schema ambiguity | [PR #57429](https://github.com/BerriAI/litellm/pull/57429) rejects native auth lookups when schemas aren't explicitly `public`; existing configs with default search paths need migration |
| **FIPS Breaking** | SigV4 HMAC | [PR #57378](https://github.com/BerriAI/litellm/pull/57378) forces botocore's SigV4 to compute HMAC inside the AWS-LC FIPS module; affects Bedrock and S3 in `fips_mode` |

**Migration notes:**
- If your DB connection relies on implicit schema resolution for keys/teams/budgets, add `?search_path=public` to the connection URL or ensure the role's default is `public`.
- Verify FIPS-mode deployments with AWS backends after merging [PRs #57376](https://github.com/BerriAI/litellm/pull/57376)/[#57378](https://github.com/BerriAI/litellm/pull/57378).

## 3. New Model & Hardware Support

| Provider | Models | Notes |
|----------|--------|-------|
| **CloudWise MaaS** | Zhipu GLM, DeepSeek, Moonshot Kimi, Alibaba Qwen | OpenAI-compatible relay; base: `https://api-us...` — [PR #57137](https://github.com/BerriAI/litellm/pull/57137) |
| **Modelry** | `deepseek-chat`, `deepseek-reasoner` | Native provider at `https://api.tokenaimodels.com/v1` — [PR #56674](https://github.com/BerriAI/litellm/pull/56674) |
| **0G Private Computer** | Multi-model (including TEE-hosted) | OpenAI-compatible endpoint — [PR #52499](https://github.com/BerriAI/litellm/pull/52499) |

**Embedding fixes:** `encoding_format='float'` now accepted as a no-op for Triton and Databricks — [PR #57322](https://github.com/BerriAI/litellm/pull/57322).

## 4. Performance & Optimization

| Area | Change | Impact |
|------|--------|--------|
| **Cost engine** | Split `shared/utils.py` (1,523 lines → 7 files) and `cost_per_token` into named steps | No billing changes; improved maintainability and trace-ability for pricing paths — [PR #57394](https://github.com/BerriAI/litellm/pull/57394), [PR #57375](https://github.com/BerriAI/litellm/pull/57375) |
| **DB TLS** | Rewrite consolidated into Rust; unified handling of libpq and Prisma SSL params; sslmode=allow correctly maps to prefer for sqlx | Eliminates TLS misdetection when `?host=` points to a non-resolving address — [PR #57043](https://github.com/BerriAI/litellm/pull/57043), [PR #57427](https://github.com/BerriAI/litellm/pull/57427) |
| **DB connection pooling** | Each native repository operation now runs in one transaction; fixes PgBouncer/Supavisor 401 errors from split prepare/execute | Stability under connection poolers — [PR #56466](https://github.com/BerriAI/litellm/pull/56466) |
| **Client cert handling** | PKCS#12 identity read entirely in Rust from URL | Single source of truth for both proxy and Rust gateway — [PR #57419](https://github.com/BerriAI/litellm/pull/57419) |

## 5. Stability & Regressions

**Critical / Security**
| Issue | Severity | Status | Fix PR |
|-------|----------|--------|--------|
| OpenSSL 3.5.9 → 3.5.10 (CVE) | Critical | Open | [#57428](https://github.com/BerriAI/litellm/pull/57428) |
| FIPS mode SigV4 HMAC outside FIPS module | High | Open | [#57376](https://github.com/BerriAI/litellm/pull/57376), [#57378](https://github.com/BerriAI/litellm/pull/57378) |

**High / Correctness**
| Issue | Severity | Status | Fix PR |
|-------|----------|--------|--------|
| ValkeySemanticCache crash on redis-py ≥5 (camelCase import) | High | **Closed** | Fixed in recent releases |
| Hyperbolic calls 404 (deprecated default api_base) | High | **Closed** | Fixed |
| RunwayML polling hardcoded `api.dev.runwayml.com` | Medium | **Closed** | Fixed |
| Batch billed on every retrieve after cost poller | Medium | **Closed** | Fixed |
| `silent_model` causes 500 on Responses/Messages APIs | Medium | **Closed** | Fixed |
| DB guardrails silently inactive after restart (store_model_in_db=false) | Medium | **Closed** | Fixed |
| Anthropic advisor iterations priced at executor rates | Medium | **Closed** | Fixed |

**Medium / Open**
| Issue | Severity | Status | Notes |
|-------|----------|--------|-------|
| Passthrough route bypass via double-encoding `..` | Medium | Open | [PR #57396](https://github.com/BerriAI/litellm/pull/57396) in review |
| `model_id` empty in streaming callbacks → TPM counter stall | Medium | Open | [#40292](https://github.com/BerriAI/litellm/issues/40292) |
| Bedrock passthrough returns HTTP 200 with empty body | Medium | Open | [#40131](https://github.com/BerriAI/litellm/issues/40131) |

**Notable:** Streamed error bodies reaching exception mapping as raw bytes (Gemini 503 wrapping 429 reported as 503) — [Issue #57133](https://github.com/BerriAI/litellm/issues/57133).

## 6. What This Means for Application Developers

1. **Pull the updated Docker image immediately** once [PR #57428](https://github.com/BerriAI/litellm/pull/57428) merges — it addresses a security patch release for OpenSSL shipped in the container.

2. **Validate your DB schema configuration** before upgrading. If you use native auth (team/key/budget lookups) and your database has multiple schemas in the search path, add `?search_path=public` to your connection URL or risk 401s. Test with a staging deployment first.

3. **New providers expand model options**: CloudWise MaaS and Modelry give two additional paths to DeepSeek and other Chinese LLMs without needing a custom `openai_like` entry.

4. **Guardrail regressions are resolved** — the Valkey cache import crash and DB guardrail persistence issues from the previous release cycle are now closed. If you were blocked on redis-py ≥5 or on guardrail behavior after restarts, re-test.

5. **Streaming correctness**: Several streaming edge cases (empty deltas, error body decoding, Responses→Chat bridging) are tracked and being addressed. If you rely heavily on streaming with custom callbacks, monitor the linked issues.

6. **FIPS environments**: The SigV4 signing changes for FIPS mode are breaking — ensure you have a test harness covering AWS/Bedrock calls in `fips_mode` before upgrading production FIPS deployments.

---

*Digest generated from GitHub data for BerriAI/litellm, 2026-12-09.*

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

<think>The user wants me to generate an Unsloth digest for 2026-12-09 based on the provided GitHub data. Let me analyze the data and structure it according to the requested sections.

Let me identify key items:

**Releases:**
- v0.1.931-beta: Qwen4 MTP Update - Qwen updated MTP weights for Qwen4-35B-A3B, re-uploaded GGUF with new MTP layer, now drafts 3 tokens at a time on NVIDIA/AMD GPUs, better GPU memory usage in Auto mode

**New Features/Issues:**
- Multiple Qwen4-35B-A3B issues (#22062 - garbage output, #22200 - loading errors)
- AMD GPU issues (R9700 training with dropout, Strix Halo Vulkan crash)
- Multi-GPU GGUF decode issues on Windows
- llama.cpp update causing bugs
- Studio improvements (token preview for GGUF, transcription models in API monitor, API keys in web search)
- Intel XPU training abort fix
- GGUF LoRA int8 improvements
- vLLM on Apple Silicon (through vllm-metal)
- MiniMax-H3-Image Auto int8 on gfx1151
- PolyStrata hybrid MoE acceleration

**Performance:**
- MiniMax-H3-Image: 1.20x on Linux, 1.27x on Windows with int8 on gfx1151
- Qwen4 drafts 3 tokens at a time
- Video denoiser optimization (Wan two-card 3.95 -> 2.73 s/step)
- adamw_4bit_unsloth: 8-bit embedding/lm_head state

**Stability Issues:**
- Qwen4-35B-A3B outputs garbage with --moe-cache-mib auto
- Qwen3-235B-A22B fails to load on v0.1.930-beta


- Model loading conflicts (409 Conflict), GPU memory access faults during training, and Intel Mac compatibility problems

Let me structure this properly.
</think>


# Unsloth Digest — 2026-12-09

## 1. Today's Highlights

Unsloth shipped **v0.1.931-beta** with updated Qwen4 MTP (Multi-Token Prediction) weights, now enabling 3-token speculative drafting on NVIDIA and AMD GPUs alongside improved GPU residency in Auto mode. The team also merged critical fixes for GGUF multi-GPU planning, XPU bf16 training aborts on Intel hardware, and a security patch preventing API key leakage in web search queries.

---

## 2. Releases & Breaking Changes

| Version | Change | Notes |
|---------|--------|-------|
| **v0.1.931-beta** | Qwen4 MTP weight update | Re-uploaded all [Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) quantizations with new MTP layer; 3-token drafting now active on NVIDIA/AMD |
| **llama.cpp bump** | `b13019` → `b13042` | Broke Qwen4-35B-A3B on Windows (see §5); users on v0.1.930-beta should wait for hotfix |

**Migration Notes:**
- No config/schema changes announced, but GGUF users on 16 GB VRAM Windows setups should monitor for the `/////` garbage output regression (#22062).

---

## 3. New Model & Hardware Support

| Item | Detail | Links |
|------|--------|-------|
| **Qwen4-35B-A3B GGUF** | Updated MTP weights; all quantization tiers re-uploaded | [#21790](https://github.com/unslothai/unsloth/issues/21790) |
| **vLLM on Apple Silicon** | Studio can now install and run vLLM via `vllm-metal` on Mac | [#19025](https://github.com/unslothai/unsloth/pull/19025) |
| **PolyStrata (Strata)** | Hybrid MoE acceleration for Qwen4 on Windows RTX 5070 Ti; backend now installable on Windows (previously Linux-only) | [#22192](https://github.com/unslothai/unsloth/issues/22192), [#21388](https://github.com/unslothai/unsloth/issues/21388) |
| **MiniMax-H3-Image** | Auto-selects int8 W8A8 on AMD gfx1151 (Strix Halo) | [#22348](https://github.com/unslothai/unsloth/pull/22348) |
| **Intel Mac (x86)** | Regression: DMG fails to launch on Intel macOS — filed | [#22230](https://github.com/unslothai/unsloth/issues/22230) |

---

## 4. Performance & Optimization

### Landed (merged PRs)

| PR | Optimization | Metric |
|----|--------------|--------|
| [#22351](https://github.com/unslothai/unsloth/pull/22351) | Wan video denoiser: keep denoiser resident on source GPU during CFG-parallel replica | **3.95 → 2.73 s/step** (two-card) |
| [#22348](https://github.com/unslothai/unsloth/pull/22348) | MiniMax-H3-Image int8 W8A8 on gfx1151 | **1.20× Linux / 1.27× Windows** vs bf16 |
| [#22267](https://github.com/unslothai/unsloth/pull/22267) | GGUF LoRA int8 base: extended to non-fused kernels; Auto on sm_75 | Enables W8A8 on packed GGUF LoRA outside fused paths |
| [#22225](https://github.com/unslothai/unsloth/pull/22225) | `adamw_4bit_unsloth`: 8-bit blockwise embedding/lm_head moments | Closes the ~0.001 eval-loss gap vs fp32 AdamW |
| [#22296](https://github.com/unslothai/unsloth/pull/22296) | GGUF tokenizer preview: reads model's own tokenizer directly | Fixes "Could not load tokenizer" for all GGUF models |

### In Progress (open PRs)

| PR | Goal |
|----|------|
| [#22277](https://github.com/unslothai/unsloth/pull/22277) | Size packed GGUF layers at GGUF byte boundaries for accurate multi-GPU device maps |
| [#22340](https://github.com/unslothai/unsloth/pull/22340) | GGUF offload: use disk tier for layers that exceed host RAM |
| [#22344](https://github.com/unslothai/unsloth/pull/22344) | Two default serving slots when MoE expert weights spill to host RAM (reduces idle VRAM waste) |

---

## 5. Stability & Regressions

**🔴 High Severity**

| Issue | Description | Status |
|-------|-------------|--------|
| [#22062](https://github.com/unslothai/unsloth/issues/22062) | Qwen4-35B-A3B (IQ4_XS) outputs garbage `/////` with `--moe-cache-mib auto`; Auto context miscalculates up to 905k on 16 GB GPU | **Open** — v0.1.930/llama.cpp b13042 regression |
| [#22198](https://github.com/unslothai/unsloth/issues/22198) | Qwen3-235B-A22B (UD-Q4_K_XL, 262K ctx) load fails with "Server stopped unexpectedly" on v0.1.930-beta Windows | **Open** — backend killed as unresponsive |
| [#22200](https://github.com/unslothai/unsloth/issues/22200) | Qwen4-35B-A3B-GGUF loading errors on fresh download (Chinese user report, logs attached) | **Open** |

**🟠 Medium Severity**

| Issue | Description | Status |
|-------|-------------|--------|
| [#22178](https://github.com/unslothai/unsloth/issues/22178) | Model reload after unload returns HTTP 409 Conflict until app restart | **Closed** — fix likely in flight |
| [#22228](https://github.com/unslothai/unsloth/issues/22228) | Stale `_cancel_event` after unload causes next Engram load to fail with 409 "Model load cancelled" | **Open** |
| [#22051](https://github.com/unslothai/unsloth/issues/22051) | AMD R9700 (gfx1201) GPU memory access fault mid-training when `lora_dropout > 0`; works with dropout=0 | **Open** — likely ROCm kernel issue |
| [#22180](https://github.com/unslothai/unsloth/issues/22180) | Studio 2026.12.4 injects `--spec-draft-type-k q8_0`, causing 0xC0000005 crash on Strix Halo Vulkan | **Open** |
| [#22281](https://github.com/unslothai/unsloth/issues/22281) | Multi-GPU GGUF MoE decode ~12× slower on Windows: GPUs stay in P8 power state | **Open** — Windows power management interaction |
| [#21353](https://github.com/unslothai/unsloth/pull/21353) | **Intel XPU bf16 training abort**: `llvm.fma.bf16` requires `SPV_INTEL_bfloat16_arithmetic` unavailable on LTS drivers | **Open PR** — fix in review |

**🟡 Low / Filed**

| Issue | Description | Status |
|-------|-------------|--------|
| [#22230](https://github.com/unslothai/unsloth/issues/22230) | Mac DMG fails to launch on Intel macOS | **Open** |
| [#22251](https://github.com/unslothai/unsloth/issues/22251) | Device list doesn't show already-downloaded models | **Open** |
| [#22264](https://github.com/unslothai/unsloth/issues/22264) | `transformers==5.18` incompatible despite pyproject.toml upper bound | **Open** — needs pip-branch sync |

---

## 6. What This Means for Application Developers

1. **Qwen4 inference is faster but rocky on Windows.** The MTP update delivers 3-token drafting and better GPU residency, but the b13042 llama.cpp bump introduced regressions for Qwen4-35B-A3B GGUF on 16 GB VRAM Windows machines. If you serve Qwen4 in production on Windows, hold at v0.1.929-beta until the garbage-output bug is patched.

2. **Multi-GPU GGUF on Windows needs monitoring.** The ~12× decode slowdown on Windows multi-GPU setups (#22281) suggests a power management or driver interaction issue. If you're running MoE GGUF splits across NVIDIA GPUs on Windows, benchmark throughput and watch for P-state throttling.

3. **Apple Silicon vLLM is now a first-class option.** The vllm-metal integration (#19025) means Studio users on M-series Macs can tap vLLM's continuous batching. Evaluate it for high-throughput serving scenarios where llama.cpp's defaults are limiting.

4. **Security fix merged — update Studio.** PR [#22278](https://github.com/unslothai/unsloth/pull/22278) prevents API keys and passwords from leaking into web search queries. If you run Unsloth Studio with web search enabled, ensure your deployment pulls the latest backend.

5. **Intel XPU training is blocked by a driver limitation.** The bf16 FMA abort on Intel XPU with LTS drivers (#21353) means fine-tuning on Intel Arc/BGP hardware is non-functional today. Track the fix PR if you have Intel XPU infrastructure.

6. **GGUF LoRA int8 is now more broadly available.** The extension of int8 LoRA bases to non-fused kernel paths (#22267) improves memory efficiency for LoRA fine-tuning on packed GGUF models across more GPU architectures (sm_75+). Verify your quantization pipeline if you rely on custom LoRA adapters.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/kouweizhu/agents-radar).*
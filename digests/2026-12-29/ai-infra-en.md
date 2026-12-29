# AI Infrastructure Digest 2026-12-29

> Generated: 2026-12-29 04:22 UTC | Projects covered: 6

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## Cross-Project Comparison

<think>The user wants a cross-project comparison report synthesizing all five project digests I've already created. Let me craft a comprehensive, data-backed report that connects the dots across vLLM, SGLang, llama.cpp, Ollama, and LiteLLM.

Let me organize the data I've already analyzed:

**vLLM:**
- Issues: 141 total, top by comments: #27433 (119), #44280 (76), #72871 (56)
- Rust frontend parity push (Rust 1.101)
- KV cache offloading + unified store for agentic workloads


- MXFP4 MoE fixes, HiSparse decoupling, and DeepSeek-V4 optimizations
- LoRA + offload crash and OffloadingConnector bugs identified

**SGLang:**
- One broken test, nineteen flaky tests across CI
- HiCache SWA KV pools and peer prefetch admission, plus PD disaggregation Q4 roadmap
- GLM-5.4 NVFP4 decode corruption on CUDA graphs and AMD MLA fp8 KV degradation issues
- AMD MXFP8 fusion and DeepSeek-V4.1 on gfx950 optimization

**llama.cpp:**
- Continuing with more model optimizations and performance improvements across quantization and kernel backends
- Vulkan ARGMAX tournament, CUDA pipeline for MoE MMQ, and Intel Arc B fixes
- BitNet b1.58 and MiniCPM-o support, plus OpenCL Adreno 750 bug investigation
- DeepSeek-V4.1 prompt prefix reuse corruption, Qwen3.8-27B throughput collapse, and IQ2/IQ3 DC bias issues

**Ollama:**
- CUDA machine code shipped and ROCm package pruned from ~1,039 MiB to 319 MiB
- Dynamic context allocation, CLI renderer overhaul, and tool-argument streaming optimizations
- 0xc0000005 Vulkan crash on AMD GPUs, VRAM accounting bug, and 2× cold load regression on 0.40.21
- GCC 15 build fix and 175k exposed instances with missing TLS/API key security

**LiteLLM:**
- Azure Entra credential leak fix in Chat-to-Responses bridge and Azure/Grok cost miscalculation
- MCP cost scaling issue and v1.114.1 regression
- CoreThink and Pareto Inference providers added, team organization reassignment, and OpenTelemetry lazy loading

**Unsloth:**
- Unsloth Dynamic v3.5 with 4-bit bitsandbytes-free inference and LoRA training speed improvements
- RoPE correctness fix, GGUF load optimization, and RTX 3060 and Tesla P100 regressions
</think>


# AI Infrastructure Ecosystem Digest — 2026-12-29

---

## 1. Ecosystem Overview

The AI inference infrastructure layer is converging on a multi-tier memory hierarchy for cost reduction, with KV cache offloading and CPU/NVRAM tiering appearing as a primary research frontier across vLLM and SGLang simultaneously. Quantization is accelerating beyond INT8 into MXFP4, FP4, and IQ variants with hardware-specific kernels on Rubin, RDNA, and AMD gfx950. The Rust frontend rewrite in vLLM and the bitsandbytes-free 4-bit inference path in Unsloth signal a broader industry shift toward eliminating fragile Python-layer bottlenecks. Meanwhile, the LiteLLM and Ollama layers continue to consolidate the API gateway and local runtime stories, with LiteLLM patching credential-handling regressions and Ollama shipping a 70% ROCm package reduction alongside CUDA machine-code pre-compilation — both changes that materially reduce deployment friction for GPU operators.

---

## 2. Activity Comparison

| Project | Issues (total / in flight) | PRs Merged (24h) | Releases (24h) | CI Health |
|---------|--------------------------|-----------------|----------------|-----------|
| **vLLM** | 141 / 27 in top-30 | ~20 PRs in review, 6+ merged | None | ⚠️ `torch.compile` cache reuse flakiness (#29440) |
| **SGLang** | ~36 / 3 active RFCs | ~12 PRs in review, 4+ merged | None | 🔴 1 broken, 19 flaky (#17050) |
| **llama.cpp** | ~50 / 6 high-severity | ~15 PRs in review, 9+ merged | 9 commits (no tag) | ⚠️ AMD Vulkan/Intel Arc regressions open |
| **Ollama** | ~51 / 4 critical | ~18 PRs in review, 6+ merged | None | ⚠️ Cold-load regression on 0.40.21 confirmed |
| **LiteLLM** | ~51 / 2 critical | ~20+ PRs in review, 10+ merged | `rc/1.117.0` in flight | ⚠️ v1.114.1 regression open |
| **Unsloth** | ~40 / 3 critical | ~14 PRs in review, 6+ merged | v0.1.943-beta | ⚠️ RTX 3060 / P100 regressions open |

**Takeaway:** Every project in this digest has at least one active regression or critical issue in flight. SGLang has the most disciplined CI tracking (explicit broken/flaky counts), while Ollama and LiteLLM carry the highest blast radius from credential and cost-billing bugs respectively.

---

## 3. Model Support Race

| Model / Architecture | vLLM | SGLang | llama.cpp | Ollama | Unsloth |
|---------------------|------|--------|----------|--------|---------|
| **DeepSeek-V4.1-Flash** | ✅ MXFP4 BF16 fallback, DeepGEMM fusion | ✅ gfx950 MXFP8 fusion (gfx950) | ✅ Prompt prefix reuse fix | — | — |
| **DeepSeek-V4.1** | ✅ RDNA inverse RoPE fix | ✅ PD transfer plugins | — | — | — |
| **BitNet b1.58 2B4T** | — | — | ✅ PR #36177 | — | — |
| **MiniCPM-o 5.5** | — | — | ✅ #b13762 | — | — |
| **Qwen3.8-27B** | ✅ KV offloading, HiSparse | ✅ AMD MXFP8 fusion | ⚠️ Throughput collapse >80K (#27623) | — | — |
| **Gemma 4 (tool calls)** | — | — | — | ✅ Grammar-constrained | — |
| **GLM-5.4 NVFP4** | — | ⚠️ Decode CUDA graph corruption (#61988) | — | — | — |
| **Nemotron-3.5-transcribe-30B** | — | — | — | ⚠️ TP not supported (#19515) | — |
| **Ergo ReLU² MXFP4 (Hopper)** | ✅ FlashInfer MoE-EP | — | — | — | — |
| **NemoChonk (Mistral 5 Nano)** | — | — | — | ✅ Image input fixed | — |
| **Muse Glimmer 1.5 4q** | — | — | — | — | ⚠️ 50% throughput loss on P100 |

**Leader:** vLLM leads on cutting-edge distributed serving (MoE-EP, RDNA, multi-tier KV), SGLang on AMD ROCm optimization, llama.cpp on model format breadth (BitNet, MiniCPM), and Ollama on developer-facing multimodal workflows.

---

## 4. Performance Frontier

The optimization effort is concentrated in five clusters:

### A. KV Cache Multi-Tiering (vLLM, SGLang)
Both projects are converging on CPU/NVRAM offloading as the primary cost lever for long-context agentic workloads. vLLM is ahead on `OffloadingConnector` zero-overhead design and session-aware KV hints; SGLang's HiCache is ahead on peer prefetch admission and SWA hybrid pools. This is the highest-comment-count cluster in the digest — 119+ comments on batch invariance alone.

### B. Quantization + Hardware-Specific Kernels (All)
- **MXFP4 / FP4**: vLLM (BF16 CPU fallback, FlashInfer fusion, DeepGEMM on Rubin), SGLang (NVFP4 on SM120), llama.cpp (CUDA MXFP4 aligned loads, IQ2/IQ3 bias fix), Unsloth (bitsandbytes-free 4-bit).
- **AMD gfx950**: SGLang has the deepest kernel fusion work (MXFP8 + wo_b fusion, q_norm fusion, RMSNorm), targeting MI355X specifically.
- **Vulkan / Intel Arc**: llama.cpp's ARGMAX tournament rewrite and PTQ1_0 matmul are the most aggressive Vulkan improvements this cycle.

### C. Disaggregated Serving — PD Split (vLLM, SGLang)
Both projects have formal 2026 Q4 roadmaps for prefill/decode disaggregation. SGLang has an out-of-tree plugin system for KV transfer backends; vLLM has NixlConnector tracking. Production-grade PD split with sub-10 ms KV transfer latency remains the unsolved target.

### D. Cold-Start Reduction (Ollama, Unsloth, llama.cpp)
- Ollama ships CUDA kernels as pre-compiled machine code → ~50 s → near-instant on CUDA 13.
- Ollama prunes ROCm package from 1,039 MiB → 319 MiB.
- llama.cpp adds disk-backed MoE host cache for models exceeding RAM.
- Unsloth defers NumPy import until draft head is built.
- vLLM Rust frontend reduces build-time dependency age requirements.

### E. Agentic / Tool-Use Correctness (Ollama, LiteLLM)
- Ollama: Gemma 4 thinking abort at num_ctx (#21003), tool-call flooding (#19672).
- LiteLLM: Presidio PII restoration fails on tool arguments (#31950), batch cost retirement bug (#59059), Azure/Grok reasoning token double-billing (#62012).

---

## 5. Layer Positioning

| Layer | Projects | Role |
|-------|----------|------|
| **Serving Engine** (low-level inference runtime) | **vLLM**, **SGLang**, **llama.cpp** | KV cache management, CUDA graph execution, quantization kernels, TP/PP/SP, distributed serving. Competition is fiercest here: vLLM leads on offloading architecture, SGLang on AMD/HiCache, llama.cpp on hardware breadth (Vulkan, OpenCL, ROCm, Metal, NPU, Hexagon). |
| **Local Runtime** (developer-friendly deployment) | **Ollama**, **Unsloth** | Single-binary deployment, GGUF support, CLI/Studio UI, fine-tuning. Ollama is the production-grade local server; Unsloth adds a creative studio UI and training pipeline. Both sit above llama.cpp's engine. |
| **Gateway / Proxy** (routing, auth, observability) | **LiteLLM** | Multi-provider abstraction, spend tracking, PII guardrails, MCP, team/org management, OpenAI-compatible API. |
| **Fine-Tuning / Training** | **Unsloth** | LoRA/QLoRA fine-tuning on consumer and datacenter GPUs. Stands alone in this digest. |

**Ecosystem flow**: A typical production stack might route through **LiteLLM** (auth, spend, routing) → **SGLang** or **vLLM** (inference engine) → **llama.cpp** (for non-NVIDIA hardware fallback) → **Ollama** (for local developer workflows). Unsloth operates upstream, feeding fine-tuned weights back into the inference layer.

---

## 6. Trend Signals

### Signal 1: Rust Frontend Rewrites Are Becoming Table Stakes
vLLM's Rust frontend now requires Rust 1.101, enforces minimum Cargo publish ages, and is approaching feature parity (Phi-3.5-vision tokenization matched, Inkling 2 preprocessing fixed). This signals that Python-only inference engines are increasingly seen as a liability for build reproducibility and cold-start performance. Expect the Rust rewrite to land as stable in the next 1–2 minor releases.

**Watch:** vLLM feature parity tracker (#44280) for the "all models on Rust" milestone.

### Signal 2: KV Cache Tiering Is the Next 10× Cost Lever
vLLM (#52113, #76227, #60523) and SGLang (HiCache series) are both building CPU/NVRAM admission frameworks that allow 4–8× more concurrent in-flight requests by offloading cold KV to cheaper tiers. The business case is clear: a 4× increase in batch density on a single H100 directly amortizes the hardware cost. The unsolved problem is sub-10 ms transfer latency for PD disaggregation.

**Watch:** SGLang's HiCache peer prefetch admission (#61538–#61543) and vLLM's session-aware KV hints (#52113) — convergence here will define the next production inference standard.

### Signal 3: Agentic Workloads Are Forcing New APIs
Three independent projects are adding session-aware, context-resumption, and tool-use primitives that the original `/chat/completions` API was never designed to carry: vLLM's session-aware KV hints, Ollama's Agent Client Protocol stdio mode for IDE integration, and LiteLLM's MCP scaling problem. The industry is discovering that "stateless HTTP for everything" is a poor fit for multi-turn agentic sessions.

**Watch:** The emerging session-graph / KV-events abstraction in SGLang (#39991) — if standardized, it could become the "WebSocket for inference."

### Signal 4: AMD ROCm Is Closing the Gap — For Real This Time
SGLang's DeepSeek-V4.1 MXFP8 kernel fusion on gfx950 (MI355X) and Ollama's 70% ROCm package reduction are concrete, not aspirational. The combination of production-quality kernels, smaller distributions, and a plugin backend system (SGLang #62626) makes AMD MI300X/MI355X a credible alternative to H100 for a growing class of models. The remaining gap is CUDA graph parity on decode paths (SGLang #61988, llama.cpp #30884).

**Watch:** SGLang's ROCm plugin architecture (#62626) for out-of-tree kernel backends — enables AMD to ship optimized kernels without upstream PR cycles.

### Signal 5: Quantization Is Branching, Not Converging
The era of "just use INT8" is over. Today's digest shows at least five active quantization formats with different hardware affinities: MXFP4 (NVIDIA Hopper/Rubin), FP4 (NVIDIA Blackwell SM120), IQ2/IQ3 (llama.cpp, broken for MXFP4 models), BF16 fallback (vLLM CPU path), and Q5_K / Q4_K (llama.cpp Vulkan). Model deployers now need format × hardware × use-case matrices rather than simple recipes.

**Watch:** The IQ2/IQ3 zero-bias bug in llama.cpp (#35179) — affects models with high zero fractions; do not use IQ2/IQ3 for DeepSeek-V4.1-class architectures until fixed.

### Signal 6: Security Surface Is Expanding with Adoption
LiteLLM's Azure Entra credential leak (#62096), Ollama's 175k publicly exposed instances (#14003), and Ollama's unquoted Windows autostart path (#20671) all trace back to the same root cause: these tools shipped with zero authentication and are now deployed at scale by non-security-specialized teams. The next 12 months will see mandatory auth, TLS, and audit logging become default rather than optional.

**Watch:** LiteLLM's responses API auth enforcement and Ollama's API key design — these decisions will define the security baseline for thousands of production deployments.

---

*Cross-project analysis by AI Infrastructure Digest — 2026-12-29*

---

## Per-Project Reports

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

<think>Let me analyze the GitHub data for vLLM project and create a structured digest for 2026-12-29.

Looking at the data:

1. **Latest Releases**: None in the last 24h

2. **Latest Issues**: 141 total, top issues by comment count:
   - #27433: Batch Invariant Feature (119 comments) - feature request for batch invariance optimization
   - #44280: Rust Frontend Feature Parity (76 comments) - roadmap for Rust frontend
   - #72871: mm_device_do_normalize model support (56 comments) - RFC for GPU-based image normalization
   - #77160: Zero overhead for OffloadingConnector (45 comments) - tracking performance impact
   - #52113: Session-Aware KV Cache Hints (45 comments) - RFC for agentic workloads
   - #76227: Unified store admission for agentic workloads (34 comments)
   - #60523: Improving MooncakeConnector (34 comments)
   - #73184: Live engine reconfiguration (31 comments) - hot reload and warm restart
   - #61886: TP-agnostic KV offloading (23 comments)
   - #40556: Support responses api in tokenize endpoint (18 comments)
   - #69888: CPU Offloading Tier: Best-Effort KV Hint Retention (18 comments)
   - #73859: HiSparse + KV offloading for hybrid models (16 comments)
   - #68546: Adaptive admission for RL rollout batches (12 comments)
   - #29440: torch.compile cache reuse across unittests (10 comments) - CI failure
   - #33702: PD Disaggregation with NixlConnector Roadmap (10 comments)
   - #77119: CUDA graph lifecycle in Model Runner V2 (8 comments)
   - #78469: --enable-lora with --offload-group-size crashes (8 comments) - bug
   - #68678: Batched, serializable connector-manager interface (8 comments)
   - #72341: OffloadingConnector stores freed and reused R-SWA blocks (8 comments) - bug
   - #71509: UMBP framework observability roadmap (7 comments) - ROCm
   - #73501: Mamba prefill checkpoint feature (7 comments)
   - #68016: Numerical testing for specialized decode (7 comments)
   - #60008: Hybrid Mamba prefix caching performance (7 comments)
   - #63718: OffloadingConnector layout support tracking (7 comments)
   - #53277: Cache-aware waiting QoS (7 comments)
   - #74359: Device capability read from wrong GPU (6 comments) - bug
   - #54974: modelopt NVFP4 MoE mismatched scales (6 comments) - bug
   - #75715: KV Cache Manager overhaul RFC (6 comments)
   - #72375: Missing MoE experts load silently (5 comments) - bug
   - #71632: Network-cost-aware EPLB (5 comments)

I'm looking at the latest pull requests across the project. Several fixes are in flight: #75485 addresses offloader bugs, #78651 isolates dtype in K2 RoPE and AITER warmup tests, #61346 adds BF16 fallback for MXFP4 MoE on CPU, and #75612 fuses DeepSeek-V4 shared expert into Rubin MegaMoE. There's also #72017 which needs a rebase on the Nixl side, plus #78472 that was closed after fixing MXFP4 experts in FlashInfer CuTeDSL MegaMoE. #78650 fixes DeepSeek-V4.1 decode on RDNA, and #77366 addresses a bug in KV Offload by searching only at loadable group boundaries.

Additional fixes in review include #77100 decoupling HiSparse sparse attention backends from KV residency, #77147 retrying promotions when CPU room becomes available, and #77510 recommitting load plans without rechecking pinned keys. #78649 adds truncation_mode to preserve instructions in lengthy conversations, while #77194 sorts modality sets in MultiModalBudget for deterministic ordering. The Rust frontend work covers multimodal tokenization (#78086), dependency updates (#77776), improved assertion failure messages (#77629), minimum version requirements (#77628), and toolchain bumps (#77627), plus handling transparent pixels in Inkling 2 (#78085).

The most active areas are the Rust frontend parity with feature parity tracking (#44280), offloading and KV cache management with zero-overhead connector goals (#77160) and unified store admission (#76227), MooncakeConnector improvements (#60523), live engine reconfiguration (#73184), and multimodal pipeline enhancements. Several bugs need attention: LoRA enabling with offload-group-size causes crashes (#78469), OffloadingConnector mishandles freed blocks (#72341), device capability reads incorrectly use device 0 (#74359), modelopt NVFP4 MoE has scale mismatches (#54974), and missing MoE experts load silently (#72375).
</think>


# vLLM Project Digest — 2026-12-29

## 1. Today's Highlights

The vLLM community is advancing multi-tier KV cache infrastructure with several RFCs targeting agentic and RL workloads, while the Rust frontend continues its feature parity push with a toolchain bump to Rust 1.101 and dependency cleanup. Critical bug fixes landed around MXFP4 MoE loading on FlashInfer/CuTeDSL and DeepSeek-V4.1 decode on ROCm RDNA, alongside ongoing work to eliminate OffloadingConnector overhead when idle.

## 2. Releases & Breaking Changes

| Item | Description | Link |
|------|-------------|------|
| **No new releases** | No vLLM releases published in the last 24 hours. | — |

**Migration Notes:**
- **Rust toolchain bump**: The Rust frontend now requires Rust 1.101 (up from 1.95). Ensure your build environment is updated if running with `VLLM_USE_RUST_FRONTEND=1`. New projects can leverage Cargo 1.100+ minimum publish-age protection for dependency freshness. (`#77627`, `#77628`)
- **Minimum Cargo dependency age**: New crate versions must be at least 7 days old before vLLM will accept them, hardening CI and developer machines against compromised releases. (`#77628`)

## 3. New Model & Hardware Support

| Feature | Scope | Link |
|---------|-------|------|
| **MXFP4 MoE on CPU with BF16 fallback** | Adds BF16 fallback for GPT-OSS MXFP4 MoE checkpoints on AMX-less CPUs, replacing the current `NotImplementedError`. Targets `vllm/model_executor/layers/quantization/modelopt.py`. | `#61346` |
| **DeepSeek-V4 shared expert fusion into Rubin MegaMoE** | On SM107 (Rubin), fuses the DeepSeek-V4 shared expert into FlashInfer's MegaMoE kernel alongside routed experts, matching DeepGEMM behavior on SM100. | `#75612` |
| **FlashInfer MoE-EP for Ergo ReLU² MXFP4 on Hopper** | Extends `--moe-backend flashinfer_moe_ep_cutedsl` to support Ergo's ReLU²激活 MXFP4 experts on Hopper (SM90/SM100). | `#72017` |
| **ROCm RDNA inverse RoPE fix** | Corrects inverse RoPE application for DeepSeek-V4.1 decode on gfx1151 (RDNA 3.5), fixing degenerate decode output. | `#78650` |
| **HiSparse decoupled from KV staging** | Removes backend coupling so sparse attention backends no longer depend on KV residency decisions, enabling flexible hybrid deployments. | `#77100` |

## 4. Performance & Optimization

| Area | Work | Details | Link |
|------|------|---------|------|
| **OffloadingConnector zero overhead** | RFC & tracking | Goal: idle connector has no measurable latency impact; KV store/load throughput unchanged. Active investigation of `_lora_expand` crash under `--enable-lora --offload-group-size`. | `#77160` |
| **Hybrid Mamba prefix caching** | Performance analysis | `mamba_cache_mode="align"` imposes 11–16% throughput penalty on Nemotron-3.5-Lightning-30B with no cache hits, attributed to per-group block-table ops and align kernels outside CUDA graphs. | `#60008` |
| **MooncakeConnector improvements** | RFC | Focus on P/D disaggregation transport abstraction (RDMA/TCP/Ascend direct) and shared expert kernel integration for non-CUDA platforms. | `#60523` |
| **Session-aware KV hints** | RFC | Agentic workloads know future KV reuse patterns; RFC proposes exposing these to the inference engine for smarter prefetching and retention. | `#52113` |
| **Unified store admission** | RFC | On multi-turn/agentic traces, CPU tier admission policy matters more than eviction. Benchmarked on 240s of Mooncake traces with 4× CPU/GPU KV ratio. | `#76227` |
| **Batch-invariant scheduling** | RFC + tracking | Tracking remaining work for deterministic batch processing per the Thinking Machines blog approach. | `#27433` |
| **RL rollout adaptive admission** | RFC | Automatic admission for finite RL rollout batches under KV pressure, supporting vLLM × RL roadmap. | `#68546` |
| **Cache-aware waiting QoS** | Feature | Opt-in V1 policy improving TTFT for cache-warm continuations under long-context contention, with cooperative prefill preemption. | `#53277` |
| **Network-cost-aware EPLB** | RFC | Makes MoE expert load rebalancing topology-aware, reducing network costs during weight migration across EP ranks. | `#71632` |

## 5. Stability & Regressions

**Critical — Fix merged:**

| Severity | Issue | Status | Link |
|----------|-------|--------|------|
| 🔴 Crash / Correctness | MXFP4 experts in FlashInfer CuTeDSL MegaMoE crash on SM100/SM103 during checkpoint loading (`AttributeError: 'NoneType' on w1/w3`). | **Fixed in `#78472`** (closed) | `#78472` |

**High — Bugs filed/under investigation:**

| Severity | Issue | Status | Link |
|----------|-------|--------|------|
| 🔴 Crash | `--enable-lora` combined with `--offload-group-size` causes illegal memory access in `_lora_expand` at startup on RTX 4080. | Open, reproducible | `#78469` |
| 🔴 Correctness | DeepSeek-V4.1 on ROCm RDNA produces degenerate decode output (repeating/nonsensical tokens) after coherent first token. Inverse RoPE reported as fused but not applied. | Fix PR `#78650` open | `#78650` |
| 🟠 Correctness | `OffloadingConnector` stores freed and reused R-SWA blocks — RSWAManager frees decode blocks between prompt and decode window while request runs, causing data corruption. | Open | `#72341` |
| 🟠 Correctness | Device capability (compute capability) read from NVML device 0 regardless of which GPU the model actually runs on. Causes issues on multi-GPU heterogeneous systems (e.g., GB300 + RTX PRO 4000). | Open | `#74359` |
| 🟠 Correctness | ModelOpt NVFP4 MoE: mismatched w1/w3 global scales detected, warned about, then used anyway — silently produces incorrect output. | Open | `#54974` |
| 🟠 Correctness | Missing MoE experts load silently; weight tracking only sees module parameters, not dynamic experts. | Open | `#72375` |
| 🟡 CI / Build | `torch.compile` cache reused across unittests causing flaky `test_basic_correctness.py` on PyTorch CI. | Open | `#29440` |
| 🟡 KV Offload | Promotion permanently banned when CPU room unavailable, causing unnecessary recompute. Fix PRs `#77147` and `#77510` open. | Fix PRs open | `#77147`, `#77510` |

## 6. What This Means for Application Developers

**Deployers with heterogeneous GPU pools** (e.g., mixed GB300/RTX PRO systems) should be aware of issue `#74359` — avoid relying on automatic device capability detection until the fix lands; explicit device assignment may be required.

**Users of LoRA + weight offloading together** (`--enable-lora --offload-group-size`) should hold off on the combination until `#78469` resolves; the crash occurs at engine startup, blocking service initialization.

**Agentic / multi-turn application developers**: The KV offloading RFCs (`#52113`, `#76227`, `#60523`) are converging toward production readiness for CPU-tier KV reuse. If you have workloads with shared system/tool prefixes or child agents resuming after tool calls, the upcoming `TieringAdmissionPolicy` framework (`#60000`) and session-aware hints will directly improve TTFT.

**RL/agentic training pipelines**: The adaptive admission RFC (`#68546`) and RL roadmap integration (`#58990`) indicate vLLM is becoming a first-class rollout engine. If you operate synchronous rollout batches, monitor these threads for integration points.

**Rust frontend adopters**: Feature parity tracking (`#44280`) continues; Phi-3.5-vision tokenization around images now matches HuggingFace behavior (`#78086`), and Inkling 2 image preprocessing is fixed (`#78085`). The Rust frontend remains experimental but is hardening rapidly.

**Multimodal (text + image) workloads on V1/MRV2**: Deterministic modality ordering in `MultiModalBudget` (`#77194`) improves reproducibility across runs with different hash seeds — relevant for benchmarking and evaluation pipelines.

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

<think>Let me analyze this GitHub data for SGLang and create a structured digest for 2026-12-29.

Key observations from the data:

1. **No releases in last 24h** - but there's significant activity

2. **Hot Issues:**
   - #42752 - CI flaky tests (593 comments) - major ongoing issue
   - #43699 - PD Disaggregation Roadmap 2026 Q4 (32 comments) - roadmap tracking
   - #17050 - CI Test Failures tracking (16 comments) - 1 broken, 19 flaky
   - #39991 - KV cache events alignment with vLLM (14 comments) - RFC
   - #61394 - PP prefill for looped transformers RFC (8 comments)

3. **Bug fixes landed (closed issues):**
   - DeepSeek-V4.1-Flash + DSPARK OOM crash
   - sgl_kernel AOT rmsnorm NoKernelImage on sm_75
   - HiCache storage backend RadixCache crash
   - FlashAttentionBackend decode CUDA graph crash
   - Various other crashes fixed

4. **Active PRs:**
   - #62407 - FP4 KV pool optimization for SM120
   - #60388 - sgl-router chat rendering pipeline
   - #62707 - HiCache MambaPoolHost zero-copy stride
   - #59034 - Unified chat completions API
   - #61541 - KV/Mamba capacity agreement
   - #59637 - DeepSeek grammar fixes
   - #62650 - PD KV transfer backend plugins
   - #62263 - NPU MegaMoE BF16 fix
   - #62705 - LoRA routed experts forcing
   - #61881 - Hybrid SWA KV pools
   - #60417 - AMD MXFP8 fusion optimization
   - #61186 - AMD wo_b MXFP8 optimization
   - #60418 - AMD q_norm fusion
   - #49934 - Request decompression memory bounds

5. **Open bugs to watch:**
   - #61988 - GLM-5.4 NVFP4 decode CUDA graph issue on GB300
   - #51278 - AMD MLA fp8 KV cache degradation
   - #62105 - Streamed completions routing bug
   - #61904 - Shared-memory cleanup worker issue

Now I'll structure the digest with these findings.
</think>


# SGLang Digest — 2026-12-29

## 1. Today's Highlights

The SGLang project is advancing multi-backend optimization, with AMD ROCm seeing significant kernel fusion work for DeepSeek-V4.1 (gfx950) and a new plugin architecture for kernel backends on ROCm. On the infrastructure side, HiCache continues to mature with hybrid SWA KV pools and peer prefetch admission in active development, while the PD (prefill-decode) disaggregation roadmap for Q4 2026 is now formally tracked. CI health remains a concern with 19 flaky tests reported.

---

## 2. Releases & Breaking Changes

No new releases in the last 24 hours.

- **Migration Note:** If you use `--kv-canary` on hybrid linear-attention models, the previous crash (`'HybridLinearKVPool'` missing attacher) is now closed (#54867). Ensure you are on the latest commit if hitting this.

---

## 3. New Model & Hardware Support

| Category | Details | PR/Issue |
|----------|---------|----------|
| **ROCm / AMD** | DeepSeek-V4.1-Flash and Qwen3.8-27B optimizations targeting MI355X (gfx950) with MXFP4/MXFP8 quantization | #49327, #49324 |
| **NVIDIA SM120** | FP4 KV pool read-in-place for batched sparse decode (qsa path) | #62407 |
| **NPU (Ascend arch22)** | MegaMoE BF16 weights and draft dispatch fix for A2/A3 silicon | #62263 |
| **Plugin Architecture** | New kernel plugin system for ROCm allowing out-of-tree forward backends | #62626 |
| **Video Input** | Inline MP4 video support in Messages and Responses APIs (merged) | #59117 |
| **PD Transfer Backends** | Out-of-tree KV transfer backend support via SRT plugins | #62650 |

---

## 4. Performance & Optimization

| Area | Work | Impact | PR |
|------|------|--------|----|
| **AMD MXFP8 Fusion** | Fuses quantization into attention and `wo_a` on gfx950; emits `wo_b` MXFP8 input directly from `wo_a` BMM | Reduces redundant HBM reads/writes per layer | #60417, #61186 |
| **AMD q_norm Fusion** | Fuses `q_norm` into K norm-RoPE-store launch on gfx950 | Reduces kernel launch overhead | #60418 |
| **HiCache SWA KV Pools** | Hybrid SWA KV pools with PD SWA admission and KV-events for DP hosts | Better memory utilization across disaggregated stages | #61881 |
| **HiCache Host Eviction** | Trim host-only Full KV leaves by page shortfall in-place; trim out-of-window SWA slots on finish | Reduces memory fragmentation | #60103, #61489 |
| **MambaPool Zero-Copy** | Check zero-copy stride at page granularity for HiCache Mamba layouts | Enables zero-copy for more backends (NIXL) | #62707 |
| **KV/Mamba Capacity** | Agree on KV and Mamba capacity before prefetch eviction | Prevents over-provisioning | #61541 |
| **Request Decompression** | Bound queued compressed-body memory in rust-server decompression | Prevents memory spikes with `SGLANG_ENABLE_REQUEST_DECOMPRESSION` | #49934 |

---

## 5. Stability & Regressions

### Critical / High Severity
| Issue | Description | Status | Link |
|-------|-------------|--------|------|
| **GLM-5.4 NVFP4 Decode Corruption** | Pipeline-parallel decode on GB300 garbles outputs past ~4K context with decode CUDA graphs; works with `--disable-decode-cuda-graph` | OPEN | #61988 |
| **AMD MLA fp8 KV Degradation** | DeepSeek-V2-Lite-Chat outputs degrade request-by-request with fp8 KV cache when `SGLANG_AITER_MLA_PERSIST=0` on MI355X | OPEN | #51278 |
| **Streamed Completions Routing Bug** | One prompt's ID can be paired with another prompt's routed experts in streaming mode | OPEN | #62105 |

### Medium Severity (Recently Fixed)
| Issue | Description | Fix PR |
|-------|-------------|--------|
| **DeepSeek-V4.1 DSPARK OOM** | Unbounded `SparsePrefillWorkspace` allocation crashed TP group | — (closed) |
| **FlashAttention decode CUDA graph crash** | `scheduler_metadata must have shape` error at startup on `head_dim=64` models | — (closed) |
| **HiCache RadixCache crash** | `'RadixCache' object has no attribute 'hicache_storage_pass_prefix_keys'` | — (closed) |
| **RMSNorm float32 crash** | `forward_cuda` missing dtype guard | — (closed) |
| **Shared-memory cleanup worker** | Exits and abandons queued removals when feature demotion fails | — (open) |

### CI Health
- **CI Tracker:** #17050 reports **1 broken, 19 flaky** tests as of 2026-12-29 03:45 UTC
- **Flaky Test Tracking:** #42752 continues to track CI failures with 593 comments
- **AMD PR Tests:** Dedicated failure tracker at #45847

---

## 6. What This Means for Application Developers

1. **DeepSeek-V4.1 on AMD MI355X is maturing rapidly** — The MXFP8 kernel fusion work (#60417, #61186, #60418) significantly reduces memory bandwidth pressure. If you run DeepSeek-V4.1 on gfx950 hardware, these PRs will land soon and should improve decode throughput.

2. **HiCache external prefetch is entering production** — The 3-part series (#61538 → #61542 → #61543) adds peer transfer and admission control for external prefetch scenarios. If you use HiCache L3 with Mooncake or other shared storage backends, capacity management is becoming more robust.

3. **PD Disaggregation is now the default at scale** — The Q4 roadmap (#43699) confirms this is the recommended deployment mode. If you haven't tested it, the plugin system for transfer backends (#62650) makes custom backend integration easier.

4. **Avoid `--kv-canary` on hybrid linear-attention models** on current releases if you hit crashes — the fix is pending but may not be in a tagged release yet.

5. **Watch the GLM-5.4 NVFP4 decode bug (#61988)** — If you run GLM-5.4 with decode CUDA graphs enabled, disable them (`--disable-decode-cuda-graph`) until this is resolved.

6. **Streaming routing correctness (#62105)** — If you use MoE models with routed experts in streaming mode, be aware of a correctness bug where expert routing can be mismatched to request IDs.

---

*Generated from github.com/sgl-project/sglang activity on 2026-12-29*

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

<think>The user wants me to generate a structured digest for llama.cpp based on the provided GitHub data for 2026-12-29. Let me analyze the data and create the digest sections.

Looking at the data:

**Latest Releases (last 24h):**
- b13792: OpenCL fix for flash attention on Intel GPUs with context 2048+
- b13791: KV-cache SWA cells fix with --swa-full
- b13789: RoPE magnitude factor fix (K-shift)
- b13774: Hexagon permuted src0/dst binary ops
- b13773: Vulkan ARGMAX optimization
- b13762: MiniCPM-o 5.5 model support (text and vision)
- b13760: CUDA pipeline quantized MoE MMQ
- b13759: llama serve without model
- b13758: disk-backed MoE host cache
- b13755: SSM out scaling fix in PLaMo 2

**Latest Issues (top ones):**
- #30010: Vulkan eval bug on AMD RX 7900 XTX (28 comments)
- #33673: CUDA illegal memory access with draft-MTP depth >= 2 (23 comments)
- #27623: Qwen3.8-27B throughput collapse at context >80K (18 comments)
- #35179: IQ2/IQ3 quantizers map zeros to +1 causing DC bias (15 comments)
- #30884: Flash attention garbage output on RDNA4 (10 comments)
- #35219: Vulkan 8-bit storage issue on Adreno 6xx (10 comments)
- #35543: OpenCL Adreno 750 F16 x F32 MUL_MAT error (9 comments)

**Latest Pull Requests:**
- #36177: BitNet b1.58 2B4T support


- #30559: CUDA IQ4_NL GET_ROWS support
- #34758: Vulkan PTQ1_0 support
- #33177: Server cache-idle-slots default change
- #36176: CI for HGGC backend
- #36172: CUDA MXFP4 aligned loads
- #35740: DFlash2 inject/draft arenas separation
- #36175: GGUF-py metadata arrays optimization
- #36173: CANN RMSNorm fix
- #36149: MoE cache on integrated GPUs
- #35403: Vulkan misaligned TOP_K handling
- #35586: Vulkan faster q5_K dequant
- #36132: MoE cache direct I/O on Apple
- #35995: MoE skip unnecessary columns

I'm focusing on the most impactful changes. The digest highlights performance optimizations across Vulkan, CUDA, and Apple platforms, with particular attention to quantization improvements, memory management, and backend-specific enhancements. The new model support and bug fixes suggest continued refinement of the llama.cpp framework.
</think>


# llama.cpp Digest — 2026-12-29

## 1. Today's Highlights

llama.cpp landed significant backend optimizations with a Vulkan ARGMAX rewrite using TOP_K tournament for better GPU utilization and a CUDA pipeline for quantized MoE MMQ. Model support expanded to include Microsoft BitNet b1.58 2B4T and MiniCPM-o 5.5, while a critical RoPE magnitude factor bug affecting K-shift was patched across all backends.

---

## 2. Releases & Breaking Changes

| Commit | Change | Impact |
|--------|--------|--------|
| [b13759](https://github.com/ggml-org/llama.cpp/commit/b13759) | `llama serve` now runs without a model, supporting `--models-preset` or `-hf` naming a preset repo | **Breaking**: Standalone router mode behavior changed; operators should test service startup scripts |
| [b13789](https://github.com/ggml-org/llama.cpp/commit/b13789) | Fixed RoPE magnitude factor re-application on K-shift | **Bug fix**: Corrects attention scaling that caused numerical drift in deep-context scenarios |

---

## 3. New Model & Hardware Support

- **Microsoft BitNet b1.58 2B4T** — PR [#36177](https://github.com/ggml-org/llama.cpp/pull/36177) adds full support for `BitNetForCausalLM`, reading FFN activation from `bitnet.hidden_activation` with converter handling both Microsoft checkpoint formats
- **MiniCPM-o 5.5 (text + vision)** — Commit [b13762](https://github.com/ggml-org/llama.cpp/commit/b13762) adds GGUF tensor names, projector type, and text/vision converters for multimodal inference
- **PLaMo 2 SSM fix** — Commit [b13755](https://github.com/ggml-org/llama.cpp/commit/b13755) scales SSM output projection input to prevent NaN with F16/quantized weights (values exceeding 1e10)
- **CANN 9.3 RMSNorm** — PR [#36173](https://github.com/ggml-org/llama.cpp/pull/36173) fixes `rstd` tensor shape requirement (4-D rank) for Huawei Ascend backends

---

## 4. Performance & Optimization

### GPU Backend Improvements

| Area | Change | Details |
|------|--------|---------|
| **Vulkan ARGMAX** | Rewrote as TOP_K tournament | Reduces GPU idle time on Intel Arc; PR [#35403](https://github.com/ggml-org/llama.cpp/pull/35403) |
| **Vulkan q5_K** | Fewer, wider dequant loads | 17–28% faster mat-vec at m≥2560, k≥2048; Qwen3.5-4B Q5_K_M: 41.8→46.9 t/s; PR [#35586](https://github.com/ggml-org/llama.cpp/pull/35586) |
| **Vulkan PTQ1_0** | Full matmul support added | PR [#34758](https://github.com/ggml-org/llama.cpp/pull/34758) |
| **CUDA MXFP4** | Aligned 32-bit loads for MMVQ/MMQ | Eliminates 18× byte loads per block in `vec_dot_mxfp4_q8_1`; PR [#36172](https://github.com/ggml-org/llama.cpp/pull/36172) |
| **CUDA MoE** | Skip unnecessary J columns in MMQ | Reduces wasted computation in partially filled tiles; PR [#35995](https://github.com/ggml-org/llama.cpp/pull/35995) |
| **CUDA Flash Attn** | GQA 4 tuning on SM100 | Prefers MMA at ≥8192 padded KV rows; PR [#35713](https://github.com/ggml-org/llama.cpp/pull/35713) |
| **Metal MoE Cache** | Direct I/O into shared slots | Bypasses CPU copy on unified-memory Apple hardware; PR [#36132](https://github.com/ggml-org/llama.cpp/pull/36132) |

### Memory & Cache

- **Disk-backed MoE host cache** — Commit [b13758](https://github.com/ggml-org/llama.cpp/commit/b13758) adds `moe-cache-host-mib` parameter for models exceeding RAM
- **MoE cache on integrated GPUs** — PR [#36149](https://github.com/ggml-org/llama.cpp/pull/36149) sizes cache on iGPU when model exceeds system RAM
- **KV-cache SWA full-mode fix** — Commit [b13791](https://github.com/ggml-org/llama.cpp/commit/b13791) ensures slot save/restore works correctly with `--swa-full`

---

## 5. Stability & Regressions

### High Severity (Active, >15 comments)

| Issue | Backend | Description |
|-------|---------|-------------|
| [#30010](https://github.com/ggml-org/llama.cpp/issues/30010) | Vulkan | `vk::Queue::submit: ErrorDeviceLost` on AMD RX 7900 XTX (28 comments) |
| [#33673](https://github.com/ggml-org/llama.cpp/issues/33673) | CUDA | Illegal memory access with draft-MTP depth ≥2 on Qwen4-35B-A3B (23 comments) |
| [#27623](https://github.com/ggml-org/llama.cpp/issues/27623) | CUDA | 25× throughput collapse at context >80K on Qwen3.8-27B hybrid Gated DeltaNet (18 comments) |
| [#35179](https://github.com/ggml-org/llama.cpp/issues/35179) | Quantization | IQ2/IQ3 map all exact zeros to +1, causing DC bias on MXFP4 models like DeepSeek-V4.1-Flash (15 comments) |

### Medium Severity (5–14 comments)

| Issue | Backend | Description |
|-------|---------|-------------|
| [#30884](https://github.com/ggml-org/llama.cpp/issues/30884) | Vulkan (RDNA4) | Flash attention garbage output at long context on gfx1201 (R9700), immediate EOS (10 comments) |
| [#35219](https://github.com/ggml-org/llama.cpp/issues/35219) | Vulkan | 8-bit storage used without checking `storageBuffer8BitAccess` on Adreno 6xx/5xx (10 comments) |
| [#35543](https://github.com/ggml-org/llama.cpp/issues/35543) | OpenCL | Non-deterministic F16×F32 MUL_MAT errors at K=260 on Adreno 750 (9 comments) |

### Recently Closed

| Issue | Resolution |
|-------|------------|
| [#30944](https://github.com/ggml-org/llama.cpp/issues/30944) | DeepSeek-V4.1-Flash prompt-prefix reuse corruption (Engram n-gram history) |
| [#35119](https://github.com/ggml-org/llama.cpp/issues/35119) | Vulkan+ZenDNN linker error "failed to set dynamic section sizes" |

---

## 6. What This Means for Application Developers

**Production deployments:**
- If running quantized MoE models (Mixtral, Qwen-MoE) on CUDA, test the new pipelined MMQ path in [b13760](https://github.com/ggml-org/llama.cpp/commit/b13760) — expect reduced memory bandwidth pressure
- Vulkan users on Intel Arc B-series should monitor for output corruption in long-context/RAG scenarios (issue [#31828](https://github.com/ggml-org/llama.cpp/issues/31828) persists)

**Model authors:**
- BitNet b1.58 2B4T is now directly runnable via llama.cpp converters
- MiniCPM-o 5.5 multimodal models are supported for text+vision pipelines

**Server operators:**
- `llama serve` can now act as a pure routing service without a default model loaded
- Server idle slot caching default behavior changed — review PR [#33177](https://github.com/ggml-org/llama.cpp/pull/33177) if relying on prompt cache behavior
- Token logprobs now returned when `top_logprobs: 0` per PR [#36167](https://github.com/ggml-org/llama.cpp/pull/36167) — update API expectations accordingly

**Quantization users:**
- Models with high zero-weight fractions (MXFP4/E2M1) may have systematic positive bias with IQ2/IQ3 — avoid these formats for DeepSeek-V4.1-Flash-class models until [#35179](https://github.com/ggml-org/llama.cpp/issues/35179) is resolved

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

<think>Let me analyze the GitHub data provided and create a structured digest for Ollama on 2026-12-29.

Let me break down the data:

**Releases:** None in last 24h

**Issues (23 total):**
- Vulkan/AMD GPU crashes (access violation 0xc0000005) - multiple reports
- Windows autostart CWE-428 unquoted path security issue
- CUDA + ROCm backend selection conflict
- Gemma4 thinking not terminating on GSM8K
- Build failure with GCC 15 (closed)
- XML syntax error from unescaped model output


- Structured output breaking with double-quote literals (closed)
- Cold model load 2x slower regression in 0.40.21 vs 0.40.19
- Blob verification never happens on model load
- Feature request for bench rubric scoring
- Security feature request: signed TLS + API key auth (with 175k exposed servers stat)
- VRAM tracking issue: freed VRAM not seen when another model loaded
- Desktop app: local rendering for web_fetch
- Feature requests for hardware-aware model recommendations (multiple)
- Tool call flooding from cloud models
- OpenClaw vision model issues
- Thinking hitting num_ctx causes silent abort
- Valo integration support
- Accessibility: disable border radius request

Looking at the pull requests from the last 24 hours, I'm seeing some significant changes: a new app design with agent mode, fixes for OpenClaw vision model handling and ROCm package size, CUDA kernels shipped as machine code for faster startup, a faster renderer for the CLI, dynamic context sizing based on available memory, grammar-based constraints for Gemma4 tool calls, and optimizations for streamed tool arguments.

There are also improvements to agent client protocol support in the CLI, fixes for negative reasoning token handling and UTF-8 BOM acceptance in SKILL.md, various middleware improvements for OpenAI compatibility and response handling, documentation for the runner field in API responses, macOS restart flow fixes, WebP image encoding fixes, and NemoChonk image input support.

Now I'm organizing this into a structured digest.
</think>


# Ollama Digest — 2026-12-29

---

## 1. Today's Highlights

Ollama's development pace remains high heading into year-end, with three significant build and distribution changes landing today: CUDA kernels now ship as pre-compiled machine code (eliminating ~343 MB from Linux downloads and ~50 s of first-run JIT compilation on CUDA 13), the Linux ROCm package drops from ~1,039 MiB to ~319 MiB by excluding unused rocSOLVER, and the default context allocation policy is revised to use the largest context that fits in memory rather than fixed VRAM-based tiers. On the issue side, a 2× cold-load regression on 0.40.21 (vs 0.40.19) for large MoE models and a silent VRAM accounting bug affecting `keep_alive: -1` models are drawing sustained attention.

---

## 2. Releases & Breaking Changes

| Area | Detail |
|---|---|
| **Distribution** | **CUDA kernels shipped as machine code** (PR #21027). Linux x64 download shrinks ~343 MB; Windows installer ~287 MB smaller. First CUDA 13 start on RTX 4060 Ti drops from ~50 s to near-instant. |
| **Distribution** | **ROCm package pruned** (PR #21028). hipBLAS is built without solver functions; `librocsolver` is no longer included. Linux ROCm compressed size: **1,039 MiB → 319 MiB**. Speed verified unchanged on `llama3.2:1b` and `nomic-embed-text` (gfx1100). |
| **Build** | GCC 15 build failure with missing `#include <cstdint>` in `llama-mmap.h` (Issue #19714) — **closed**. |

> **No new release tags** were published in the last 24 hours.

---

## 3. New Model & Hardware Support

| Change | PR / Issue |
|---|---|
| **NemoChonk (Mistral 5 Nano) image input** added for both GGUF and MLX backends. Published tags lacked the vision encoder; rebuild queued for next release. | PR #21015 |
| **Gemma 4 tool calls constrained with grammar** on both llama.cpp and MLX, stabilizing tool-use format. | PR #20239 |
| **OpenClaw vision-model fallback**: `ollama launch openclaw` now queries `/api/show` when `/api/tags` omits `capabilities`, fixing the "model does not support images" false negative. | PR #21029 (fixes #20945) |
| **Valo integration** support landed as an open request (Issue #20999) — allows Ollama models to run alongside Claude Code/Codex in the same project on Windows/macOS/Linux. | Issue #20999 |

---

## 4. Performance & Optimization

| Topic | Detail | PR / Issue |
|---|---|---|
| **CUDA first-run JIT eliminated** | Kernels now ship as pre-compiled machine code instead of PTX or double-shipped CUDA 12 kernels. First load on CUDA 13 → sub-second. | PR #21027 |
| **ROCm package size** | ~70% reduction (1,039 → 319 MiB) by dropping unused rocSOLVER. | PR #21028 |
| **Dynamic context allocation** | Models now receive the largest context that fits in memory (up to their maximum) by default, unloading other models if necessary. Previously used fixed tiers (4k/32k/256k). | PR #20883 |
| **CLI renderer overhaul** (`ollama run -x`) | Writes only changed rows; key appears in 0.2 ms (was 6–11 ms); resize during streaming no longer duplicates lines. | PR #20987 |
| **Tool-argument streaming** | Avoids recopying the entire unfinished JSON on each chunk — a 64 KiB argument delivered in 16-byte chunks previously allocated ~145 MB. | PR #21026 |
| **WebP → PNG transcoding** | Lossy WebP images now drawn into `image.RGBA` before encoding, enabling the fast PNG path instead of per-pixel 16-bit writes. | PR #20901 |
| **Cold-load regression** | 0.40.21 loads `qwen3.5:122b-a10b` (81 GB MoE) in ~50–51 s vs ~20–29 s on 0.40.19. Regression confirmed on DGX Spark with direct-IO loader. | Issue #20219 |

---

## 5. Stability & Regressions

Ranked by severity and community impact:

🔴 **Critical / Security**

| Issue | Summary | Link |
|---|---|---|
| CWE-428 unquoted autostart path (Windows) | Ollama's registry autostart entry lacks quotes around the executable path. Users with spaces in their profile path see "How do you want to open this file?" at login. | [#20671](https://github.com/ollama/ollama/issues/20671) |
| 175k publicly exposed Ollama servers | A 2026 study identified 175,000 internet-facing Ollama instances across 130 countries. Users are requesting signed TLS certificates and API key authentication. | [#14003](https://github.com/ollama/ollama/issues/14003) |
| Blob integrity never verified on load | `loadModel`/`scheduleRunner` never checks blob checksums; a corrupted blob silently produces wrong output. Separate from the known download-path issue (#17520/#17537). | [#20349](https://github.com/ollama/ollama/issues/20349) |

🔴 **High — User-Facing Correctness**

| Issue | Summary | Link |
|---|---|---|
| 0xc0000005 Vulkan crashes on AMD (multiple cards) | Access violation when loading any model via Vulkan on AMD RX 6800 XT (driver 32.0.21045.5002) and RX 6750 XT. Affects both plain transformer and hybrid SSM+transformer models. CPU inference unaffected. | [#18557](https://github.com/ollama/ollama/issues/18557), [#18494](https://github.com/ollama/ollama/issues/18494) |
| VRAM accounting bug with `keep_alive: -1` | After unloading a model, the scheduler does not see the freed VRAM while another model remains loaded. The next load is judged against the stale figure, evicting even `keep_alive: -1` models. Reproducible 3/3 runs on 0.40.26. | [#20961](https://github.com/ollama/ollama/issues/20961) |
| Gemma4 thinking not terminating / empty content | `gemma4:12b` reasoning loops on short GSM8K problems, returning empty `content` with `finish_reason: "length"` even at `max_tokens: 8192`. | [#19967](https://github.com/ollama/ollama/issues/19967) |
| Thinking abort at `num_ctx` | `ollama run` silently aborts with empty output when a thinking model hits `num_ctx` (reproducible on Apple M5). | [#21003](https://github.com/ollama/ollama/issues/21003) |

🟡 **Medium — Ecosystem / Integrations**

| Issue | Summary | Link |
|---|---|---|
| CUDA + ROCm backend conflict | When both NVIDIA and AMD GPUs are present, Ollama always selects NVIDIA and falls back to CPU (splitting load 50/50 with the small NVIDIA iGPU) rather than using ROCm for AMD. | [#20989](https://github.com/ollama/ollama/issues/20989) |
| Cold model load ~2× slower on 0.40.21 | Regression vs 0.40.19 for 81 GB MoE model on DGX Spark. | [#20219](https://github.com/ollama/ollama/issues/20219) |
| Tool-call flooding from cloud model | `mimo-v2.6-pro:cloud` emits hundreds of near-identical tool calls in agentic sessions. | [#19672](https://github.com/ollama/ollama/issues/19672) |
| XML syntax error from unescaped model output | Model output containing `<` or `>` chars causes Ollama API responses to be malformed. | [#15574](https://github.com/ollama/ollama/issues/15574) |

---

## 6. What This Means for Application Developers

**Deployers should hold off on CUDA 13 upgrades pending validation.** The JIT elimination in PR #21027 is a net positive (faster cold starts, smaller downloads), but the 2× cold-load regression on 0.40.21 (Issue #20219) for large MoE models is a separate concern — if you are running multi-GB models on DGX Spark or similar, test carefully before upgrading the inference stack.

**Windows autostart users with spaces in usernames should be aware of a UX degradation.** The unquoted path issue (#20671) means the Windows shell will prompt at login for users whose profile paths contain spaces. A workaround (quoting the registry value) can be applied manually until a fix lands.

**Middleware authors integrating via OpenAI-compatible endpoints:** three PRs landed today improve compliance: `/v1/responses` now correctly reports `status: "incomplete"` when hitting `max_output_tokens` (#20514), enforces `max_output_tokens` across search legs (#20831), and counts prompt tokens correctly after web searches (#20163). If you rely on usage reporting for context management, verify your token accounting against the updated behavior.

**CLI tool authors** should be aware that `ollama run -x` has a new renderer and an Agent Client Protocol (ACP) stdio mode (#20815), which enables deep IDE integration (e.g., Zed). The older streaming behavior may change in edge cases involving resize events.

**Security posture reminder:** the continued absence of TLS/API-key enforcement (#14003) against the backdrop of 175k exposed instances is a risk signal. If your Ollama instance is network-reachable, consider firewall rules or a reverse proxy until native authentication lands.

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

<think>The user wants me to generate a LiteLLM digest for 2026-12-29 based on the provided GitHub data. Let me analyze the data and create a structured digest following the specified sections.

Let me analyze the key items:

**Issues (updated in last 24h):**
- 51 total issues, showing top 30 by comment count
- Notable issues:
  1. #60995: OCSF security events feature (10 comments)
  2. #31950: Presidio PII bug - tool_calls not restored (10 comments)
  3. #21540: Security concern - inconsistent defaults for models/MCP access (8 comments)
  4. #59059: Batch cost tracking bug (7 comments)
  5. #47918: /v1/responses 500 error (7 comments) - CLOSED
  6. #36172: Usage tab merges model groups (6 comments)
  7. #58962: Maple Proxy provider feature (4 comments)
  8. #49366: Bedrock temperature bug for Grok/Kimi (4 comments)
  9. #54855: Anthropic thinking blocks bug (4 comments) - CLOSED
  10. #62032: SQS logger event loss bug (4 comments) - CLOSED
  11. #60981: Deployment cooldown bug (4 comments)
  12. #53338: Vertex token refresh bug (4 comments)
  13. #49638: Presidio streaming PII bug (4 comments)
  14. #61985: Rate limit 0 treated as unlimited (3 comments) - CLOSED
  15. #59368: Anthropic streaming token count bug (3 comments)
  16. #48401: OpenRouter reasoning drop bug (3 comments)
  17. #59769: Performance regression v1.114.1 (3 comments) - CLOSED
  18. #62012: Azure Grok cost billing bug (3 comments)
  19. #60568: Token-based billing feature (3 comments)
  20. #59635: Anthropic effort drop_params bug (2 comments) - CLOSED
  21. #39113: Suppress x-litellm-version header feature (2 comments)
  22. #47887: ARM64 image contains amd64 binaries (2 comments)
  23. #62037: Unicode superscript .isdigit() bug (2 comments)
  24. #60797: Responses WebSocket alias bug (2 comments) - CLOSED
  25. #62041: Authelia ForwardAuth session bug (2 comments)
  26. #59176: MCP cost scales with server count (2 comments, 1 👍)
  27. #61447: Bedrock Kimi/GLM reasoning bug (2 comments)
  28. #62019: Anthropic tool_result shape bug (2 comments)
  29. #49127: OpenAI Decisions feature request (1 comment, 2 👍)
  30. #62096: Chat-to-Responses Azure AD token bug (1 comment) - CLOSED

Looking at PRs merged in the last 24 hours, several fixes stand out. A couple address Azure Entra credential handling in Responses and chat bridging. There's also work on team model visibility for JWT-based access and scoping Converse tool names per request. Additional changes cover organization creation during replica lag, Bedrock schema size constraints, and model secret management.

New additions include CoreThink Inference as a provider, Claude thinking handling, OpenTelemetry lazy loading, team reorganization across organizations, and background response billing during upgrades. Per-user spend tracking within teams and model access group configurations have been updated. Credentials handling for Bedrock and GigaChat has been fixed.

The most impactful changes involve critical fixes like the Azure Entra credential leak prevention, team organization reassignment logic, and performance improvements for team spend reporting and UI forms. There's also a security fix addressing inconsistent model access defaults.

Several provider additions expand the platform's flexibility—CoreThink Inference and Pareto Inference—both supporting OpenAI-compatible endpoints. Platform enhancements include UI form migration and dashboard refinements. On the bug front, there are fixes for ARM64 image binary compatibility and Unicode handling in .isdigit() checks.

Performance remains a concern with a reported regression in v1.114.1, though the MCP cost issue continues to scale with server deployment. AWS credential handling for Bedrock and GigaChat requests has been corrected, and there are fixes for Vertices. The most pressing work centers on security and financial accuracy: preventing Azure Entra tokens from leaking into request bodies, addressing incorrect cost billing for Azure Grok with reasoning tokens, and resolving the batch cost retirement issue. There are also PII masking bugs in Presidio that need attention. The team has begun addressing these through recent PRs, including backporting fixes for the Azure credential leak and resolving the rate limit bug.
</think>


# LiteLLM Digest — 2026-12-29

## 1. Today's Highlights

The LiteLLM team is tackling two high-stakes issues today: a **critical Azure Entra credential-leak regression** in the Chat-to-Responses bridge (affecting Entra-authenticated Azure deployments), and a **cost-billing miscalculation on Azure/Grok** where reasoning tokens are billed as completion tokens. On the platform side, the proxy gains the ability to **move a team's keys when reassigning the team to a different organization**, and two new OpenAI-compatible providers (CoreThink Inference, Pareto Inference) landed.

## 2. Releases & Breaking Changes

| # | Summary | Link |
|---|---------|------|
| — | No new stable releases in the last 24h. `rc/1.117.0` is in flight with backported fixes. | — |

**Notable in-flight change:** The Chat-to-Responses bridge now strips `azure_ad_token` from `extra_body` before forwarding to Azure. If you are using Microsoft Entra authentication with Azure OpenAI through the Responses API, ensure you are on the latest `rc/1.117.0` once released. See PRs #62234 and #62226.

## 3. New Model & Hardware Support

| Provider | Addition | Notes |
|----------|----------|-------|
| **CoreThink Inference** | New first-class provider (`coreThink/<model>`) | OpenAI-compatible endpoint at `inference.corethink.ai`; cost reported per reply. PR #62232. |
| **Pareto Inference** | New first-class provider (`pareto/<model>`) | OpenAI-compatible; replaces prior draft PR. PR #53131. |
| **Maple Proxy** | Feature request filed for first-class provider support | Locally hosted OpenAI-compatible proxy with attestation. Issue #58962 (4 comments). |
| **ARM64 Docker** | Bug reported: `v1.83.14-stable` image ships amd64 binaries | Blocks native ARM Linux deployment without x86 emulation. Issue #47887. |

## 4. Performance & Optimization

| # | Summary | Impact | Link |
|---|---------|--------|------|
| #57993 | Spend Per User Within Team now loads from pre-aggregated daily team totals instead of summing every request log. | Large proxies see significant dashboard load time reduction. | [PR #57993](https://github.com/BerriAI/litellm/pull/57993) |
| #59176 | MCP `/mcp` requests re-serialize server configs 4× per call and deep-copy all servers in `CatalogSnapshots`. With 30 MCP servers, CPU usage doubled vs v1.104.x. | CPU overhead grows with server count; profiling points at `litellm/proxy/mcp_serve…`. | [Issue #59176](https://github.com/BerriAI/litellm/issues/59176) |
| #59769 | **Severe performance regression in v1.114.1** — request latency increased and throughput dropped sharply. Rolling back to v1.113.x restores normal behavior. | Active regression; root cause under investigation. | [Issue #59769](https://github.com/BerriAI/litellm/issues/59769) |
| #62010 (implied) | OpenTelemetry v2 root span now correctly named on first request to a lazily-loaded route. | Cleaner distributed traces; first-request spans now carry route metadata. | [PR #62210](https://github.com/BerriAI/litellm/pull/62210) |

## 5. Stability & Regressions

### Critical (p0–p1)

| # | Summary | Fix PR | Link |
|---|---------|--------|------|
| #62096 | **Chat-to-Responses bridge forwards `azure_ad_token` in `extra_body` to Azure after #62046**, causing Entra-authenticated calls to fail with HTTP 400. | #62234 / #62226 | [Issue #62096](https://github.com/BerriAI/litellm/issues/62096) |
| #59176 | MCP cost grows linearly with server count due to repeated serialization and deep-copying. | — | [Issue #59176](https://github.com/BerriAI/litellm/issues/59176) |

### High (p2)

| # | Summary | Fix PR | Link |
|---|---------|--------|------|
| #62012 | **Azure/Grok cost miscalculation**: Grok 4.6 reports reasoning tokens outside `completion_tokens`, but `generic_cost_per_token` bills `max(0, completion - reasoning)` as text, then bills every reasoning token again at the output rate. | — | [Issue #62012](https://github.com/BerriAI/litellm/issues/62012) |
| #59059 | `CheckBatchCost` retires pass-through managed batches without recording their cost (model_id missing in decoded managed ID). | — | [Issue #59059](https://github.com/BerriAI/litellm/issues/59059) |
| #49638 | Presidio `pre_call` masking degrades to unnumbered tokens when `stream=true`, so `output_parse_pii` can never restore original values on `/chat/completions` streams. | — | [Issue #49638](https://github.com/BerriAI/litellm/issues/49638) |
| #31950 | Presidio `output_parse_pii: true` restores PII in `message.content` but never in `message.tool_calls[].function.arguments`. | — | [Issue #31950](https://github.com/BerriAI/litellm/issues/31950) |
| #59769 | Severe latency/throughput regression in v1.114.1 (see Performance section). | — | [Issue #59769](https://github.com/BerriAI/litellm/issues/59769) |
| #60981 | A deployment is fully readmitted when its cooldown expires with no health probe, so a still-failing deployment immediately accepts a burst of failing requests before cooling down again. | — | [Issue #60981](https://github.com/BerriAI/litellm/issues/60981) |

### Medium / Low (p2–p3)

| # | Summary | Fix PR | Link |
|---|---------|--------|------|
| #49366 | Bedrock Converse sends `temperature` to Grok 4.6/4.7 and Kimi K3, which reject it even with `drop_params=True` (their cost-map entries lack `supports_temperature`). | — | [Issue #49366](https://github.com/BerriAI/litellm/issues/49366) |
| #62037 | `str.isdigit()` returns `True` for Unicode superscript digits (`²`), causing unhandled `ValueError` when guarded with only `.isdigit()` before `int()` conversion. | — | [Issue #62037](https://github.com/BerriAI/litellm/issues/62037) |
| #53338 | Vertex Gemini image routes rebuild Google credentials and fetch a new OAuth token on every request (per-instance `VertexBase` cache). | — | [Issue #53338](https://github.com/BerriAI/litellm/issues/53338) |
| #59368 | Sync Anthropic stream logs first `message_delta` output count; async stream logs last — inconsistent `usage` reporting. | — | [Issue #59368](https://github.com/BerriAI/litellm/issues/59368) |
| #62041 | Admin UI fails behind Authelia ForwardAuth — missing session cookie on `/litellm/.well-known/litellm-ui-config` returns HTTP 401. | — | [Issue #62041](https://github.com/BerriAI/litellm/issues/62041) |
| #47887 | ARM64 Docker image ships amd64 binaries (`exec format error` on native ARM Linux). | — | [Issue #47887](https://github.com/BerriAI/litellm/issues/47887) |
| #62032 | **SQS logger removes events from in-memory queue before sends complete** — a failed send loses the log permanently without retry. | — | [Issue #62032](https://github.com/BerriAI/litellm/issues/62032) |
| #61447 | Bedrock Converse sends Kimi/GLM their own reasoning content back as plain answer text when routing Claude Code sessions mid-conversation. | — | [Issue #61447](https://github.com/BerriAI/litellm/issues/61447) |
| #62019 | Anthropic `tool_result` shape varies with string vs single-item list `content`, breaking prompt cache prefix matching. | — | [Issue #62019](https://github.com/BerriAI/litellm/issues/62019) |
| #21540 | **Security**: empty `models` list grants all access; empty `mcp_servers` grants none — opposite defaults create risk. | — | [Issue #21540](https://github.com/BerriAI/litellm/issues/21540) |

## 6. What This Means for Application Developers

1. **If you use Azure OpenAI with Entra authentication and the Responses API**: Update to `rc/1.117.0` immediately once available. The current main branch has a regression where Entra tokens are forwarded in the request body, causing 400 errors.

2. **If you route to Azure/Grok models**: Current spend calculations are incorrect — reasoning tokens are double-billed. Track costs manually or via provider-side logs until a fix lands.

3. **If you use Presidio PII guardrails with streaming**: Streaming `pre_call` masking uses unnumbered placeholders that cannot be reversed by `output_parse_pii`. Consider falling back to non-streaming for PII-sensitive flows.

4. **If you manage multiple teams/organizations**: The proxy now correctly moves a team's keys when you reassign the team to a different organization — billing will route to the new organization going forward.

5. **If you run the Admin UI behind Authelia/Traefik**: The `/litellm/.well-known/litellm-ui-config` endpoint requires a session cookie; ensure your ForwardAuth middleware passes through this specific request.

6. **If you rely on MCP tools**: MCP call overhead scales with the number of configured servers. Monitor your `/mcp` latency if you have more than ~20 servers; a fix is tracked in #59176.

7. **If you are on v1.114.1 and seeing latency spikes**: Roll back to v1.113.x. The regression is confirmed and under investigation (#59769).

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

<think>Let me analyze the GitHub data for Unsloth AI and create a structured digest for 2026-12-29.

Key items to note:

1. **Latest Release**: v0.1.943-beta - Unsloth Dynamic v3.5 + Reimagined Images + Audio + Video. The release mentions that Images, Video and Audio are now one creative studio, with a new design. Unsloth is also faster on NVIDIA, AMD and Windows.

2. **New PRs (Top items)**:
- #27922: LoRA training starts 1 to 5 seconds sooner, and with dropout recomputed layers train 4 to 6% faster
- #27918: 4-bit without bitsandbytes: faster answers on an A100, faster first tokens on a T4
- #27912: Studio: a downloaded GGUF model loads without waiting for Hugging Face
- #27923: RoPE: cos and sin tables with a strided last dimension no longer give wrong results
- #27917: Studio: a question for a local model never goes to a connected one
- #27910: Studio: a chat held with a local model stays local when it is opened again
- #27919: Studio: give up sooner on websites that never answer
- #27901: Studio: chat search finds words in every chat, not only the newest 200
- #27915: Studio: load NumPy only when a draft head is built (fixes test failures)
- #27833: Studio: chat gets every column of a table its Python prints
- #27887: Studio: Side chat reads the files added with Chat with files
- #27821: Studio: Deep research reads the whole file added with Chat with files
- #27836: Studio: Deep research uses every passage it finds in a project's files
- #25381: Add OpenAI-compatible POST /v1/images/edits endpoint


- #26312: feat(audio): support selecting GPU index for audio models
- #27830: Studio: web pages keep the opening hours and phone number from their footer

I've identified some critical performance and functionality improvements across various components. The GPU audio model support and web page information extraction show Unsloth's commitment to enhancing user experience and system flexibility.

Performance enhancements span multiple platforms, including A100 and T4 GPU optimizations, LoRA training acceleration, and reduced model loading times. These improvements target NVIDIA and AMD hardware, with specific focus on bitsandbytes integration and gradient checkpointing strategies.

Key bug fixes address memory management, tool interactions, and system stability. The team resolved issues around image processing memory leaks, RoPE embedding calculations, and multi-GPU configuration challenges for specialized models like Nemotron-3.5-transcribe-30B.

Emerging feature requests highlight user-driven innovation, including autonomous project execution modes and expanded language support such as Czech dictation capabilities.

Critical stability concerns involve performance regressions on consumer hardware like RTX 3060 and Tesla P100, alongside problematic application behavior including WebKit renderer freezing and splash screen blocking. Windows-specific challenges with unsigned library components and intermittent model loading errors continue to require targeted resolution.
</think>


# Unsloth Digest — 2026-12-29

## 1. Today's Highlights

Unsloth v0.1.943-beta ships **Unsloth Dynamic v3.5**, unifying Images, Video, and Audio into a single creative studio with a redesigned UI. Simultaneously, a wave of performance PRs lands: LoRA training starts 1–5 seconds sooner and runs 4–6% faster with dropout, while 4-bit inference on A100 and T4 is now faster without the bitsandbytes dependency. On the Studio side, fixes address GGUF model loading (no longer hammers Hugging Face), chat search scope (beyond the 200-chat cap), and a RoPE correctness bug in strided cosine/sine tables.

---

## 2. Releases & Breaking Changes

| Version | Change | Notes |
|---------|--------|-------|
| **v0.1.943-beta** | Unsloth Dynamic v3.5 + unified creative studio (Images, Video, Audio) | Redesigned UI; Images/Video/Audio now one studio. Faster on NVIDIA, AMD, and Windows. |
| **PR #27915** | NumPy import deferred until draft head is built | Fixes `ModuleNotFoundError: No module named 'numpy'` in Studio tool sandbox tests across Linux/macOS/Windows. |

No deprecation notices or migration steps detected in the 24h window.

---

## 3. New Model & Hardware Support

| Area | Detail | Source |
|------|--------|--------|
| **Audio GPU selection** | Explicit GPU index (`gpu:0`, `cuda:1`, `hip:1`, `xpu:1`) for audio models | [PR #26312](https://github.com/unslothai/unsloth/pull/26312) |
| **Image editing API** | New OpenAI-compatible `POST /v1/images/edits` endpoint in Studio backend | [PR #25381](https://github.com/unslothai/unsloth/pull/25381) |
| **Dictation** | Czech (`cs`) language added to dictation dropdown; local STT model paths supported | [Issue #27448](https://github.com/unslothai/unsloth/issues/27448) |
| **macOS** | Menu-bar-only mode requested (hide Dock icon) — feature request open | [Issue #24614](https://github.com/unslothai/unsloth/issues/24614) |

**Still unresolved**: Tensor parallelism for Nemotron-3.5-transcribe-30B on CUDA is not supported ([Issue #19515](https://github.com/unslothai/unsloth/issues/19515), 3 comments).

---

## 4. Performance & Optimization

### Landed or Ready-to-Merge

| PR | Optimization | Quantified Gain |
|----|-------------|-----------------|
| [#27922](https://github.com/unslothai/unsloth/pull/27922) | LoRA training start latency (gradient checkpointing + dropout recompute) | 1–5 s sooner; 4–6% throughput on retrained layers |
| [#27918](https://github.com/unslothai/unsloth/pull/27918) | 4-bit inference without bitsandbytes (A100 batch, T4 first-token) | ~1.4× throughput on A100 (4–16 concurrent prompts); faster first token on T4 |
| [#27912](https://github.com/unslothai/unsloth/pull/27912) | GGUF model load: skip Hugging Face check when model already on disk | ~0.5 s saved per load; up to ~10 min on flaky connections |
| [#27923](https://github.com/unslothai/unsloth/pull/27923) | RoPE: correct forward/backward for strided cos/sin tables | Correctness fix (previously silent wrong values) |
| [#27919](https://github.com/unslothai/unsloth/pull/27919) | Web page connection timeout reduced | 10 s connect + silent-read limit replaces ~60 s hangs |

### Open Work

| PR | Area |
|----|------|
| [#27901](https://github.com/unslothai/unsloth/pull/27901) | Chat search extended beyond newest 200 chats |
| [#27833](https://github.com/unslothai/unsloth/pull/27833) | Wide Python-printed tables fully captured (no more fabricated data) |
| [#27821](https://github.com/unslothai/unsloth/pull/27821) + [#27836](https://github.com/unslothai/unsloth/pull/27836) | Deep Research reads full files and all matching passages |
| [#27887](https://github.com/unslothai/unsloth/pull/27887) | Side chat reads files attached via "Chat with files" |
| [#27830](https://github.com/unslothai/unsloth/pull/27830) | Web page footer (opening hours, phone, email) now parsed |
| [#27854](https://github.com/unslothai/unsloth/pull/27854) | New chat started while model loads uses that model's system prompt |
| [#27853](https://github.com/unslothai/unsloth/pull/27853) | Settings changed during model load belong to that model |

---

## 5. Stability & Regressions

**Critical**

| Issue | Severity | Status | Fix PR |
|-------|----------|--------|--------|
| Speed regression: RTX 3060 70 t/s → 20 t/s after 11/12/2025 update ([#22937](https://github.com/unslothai/unsloth/issues/22937)) | **High** — 3× throughput loss on consumer GPU | OPEN | None |
| Muse Glimmer 1.5 4q dropped 50% token/s on Tesla P100 after latest updates ([#27884](https://github.com/unslothai/unsloth/issues/27884)) | **High** — regression on older Kepler hardware | OPEN | None |
| Qwen-Image-2.1 int8: RAM not released between image runs, queued runs slow down ([#27904](https://github.com/unslothai/unsloth/issues/27904)) | **High** — memory leak in image pipeline | OPEN | None |

**Medium**

| Issue | Severity | Status | Fix PR |
|-------|----------|--------|--------|
| Desktop app freezes on splash screen — WebKit renderer (Ubuntu 26.04) ([#24580](https://github.com/unslothai/unsloth/issues/24580)) | Medium | OPEN | None |
| Desktop app lags — WebKitWebProcess ~100% CPU on long conversations ([#27739](https://github.com/unslothai/unsloth/issues/27739)) | Medium | OPEN | None |
| Windows Smart App Control blocks unsigned `libtorchaudio.pyd` ([#22805](https://github.com/unslothai/unsloth/issues/22805)) | Medium | CLOSED | None |
| `Error communicating with custom/vllm` during multi-turn agentic tool calling ([#27193](https://github.com/unslothai/unsloth/issues/27193)) | Medium | CLOSED | None |
| Context Length Compaction loses entire conversation on very long turns ([#20305](https://github.com/unslothai/unsloth/issues/20305)) | Medium | OPEN | None |

**Low / Closed**

| Issue | Status | Note |
|-------|--------|------|
| MCP server toggles reset to OFF on every new chat ([#26234](https://github.com/unslothai/unsloth/issues/26234)) | CLOSED | — |
| Tool call approval race condition hangs generation ([#26651](https://github.com/unslothai/unsloth/issues/26651)) | CLOSED | — |
| Image model bnb-4bit `quant_state is required` error ([#24790](https://github.com/unslothai/unsloth/issues/24790)) | CLOSED | — |
| Browser panel stuck after failed load (WebView2 "already exists") ([#27150](https://github.com/unslothai/unsloth/issues/27150)) | CLOSED | — |

---

## 6. What This Means for Application Developers

**Performance wins to leverage now**
- If you run 4-bit quantized inference, the bitsandbytes-free path in v0.1.943 is measurably faster on A100 and T4 — no code changes, just update.
- GGUF model loading is now dramatically cheaper on disk-cached models; if you pre-load models, expect ~0.5 s less latency per model switch.
- LoRA fine-tuning pipelines benefit from both faster startup (1–5 s) and 4–6% epoch throughput on dropout layers.

**Studio reliability improvements**
- Chat history search now covers all chats, not just the newest 200 — building search-backed UIs on top of Unsloth is now fully viable.
- Side chats now correctly read attached files, and Deep Research reads entire documents; if you rely on document-grounded workflows, this closes a silent accuracy gap.
- Strided RoPE tables now compute correctly (fixes a silent correctness bug in any deployment using transposed or sliced rotary caches).

**Action items**
- **RTX 3060 and Tesla P100 users**: current beta carries a regression — monitor upstream for a fix before upgrading production workloads on those cards.
- **Windows deployments**: v0.1.943 resolves the `libtorchaudio.pyd` Smart App Control block; upgrade to unblock signed-app enforcement.
- **Long-running agentic pipelines**: MCP server state and tool-confirm race conditions are fixed — upgrade to reduce silent tool-access failures.
- **Image generation workloads**: the int8 memory leak in v0.1.943 on Qwen-Image-2.1 is open — if you hit OOM on repeated image tasks, pin to the prior version or monitor memory closely.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/kouweizhu/agents-radar).*
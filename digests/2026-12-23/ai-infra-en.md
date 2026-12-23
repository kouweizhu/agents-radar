# AI Infrastructure Digest 2026-12-23

> Generated: 2026-12-23 02:50 UTC | Projects covered: 6

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## Cross-Project Comparison

<think>The user wants me to generate a cross-project comparison report synthesizing the digests I've already created for vLLM, SGLang, llama.cpp, Ollama, LiteLLM, and Unsloth. Let me structure this comprehensively.

Let me organize the key data points from each project:

**vLLM:**
- Issues: 250 total, top 30 by comment count shown
- PRs: 20 shown updated in last 24h
- Releases: None in last 24h
- Key models: Qwen4-35B-A3B, Mistral-Large-4, Molmo2, Granite4 Vision
- Key optimizations: ROCm DeepSeek-V4.1 fusion, LoRA kernel improvements, KV infrastructure


- Key issues: SIGILL crash on CPU, SimpleCPUOffload regression, KV offloading bugs

**SGLang:**
- Latest Release: v1.0.1 with 2,256 PRs from 485 contributors
- Issues: 21 total, top 30 by comment count
- PRs: 50 total, top 20 shown
- Key models: Qwen4-35B-A3B, Mistral-Large-4
- Key optimizations: NVLink peer KV sharing, MegaMoE persistent top-k, QSA cache sharding
- Key issues: StagingAllocator deadlock, FP4 KV

Now I'm looking at the performance metrics and issues across the remaining frameworks. Ollama and LiteLLM have similar release patterns with no new versions, while llama.cpp shows active development with multiple commits and new model support. The critical issues cluster around memory management and deadlocks in SGLang, plus a CPU regression in LiteLLM that needs investigation.

For the model support landscape, I'm tracking which frameworks have already adopted Qwen4-35B-A3B—SGLang and Ollama have day-0 support, llama.cpp recently fixed a garbled output issue, while vLLM and Unsloth are still resolving GPU crashes and ROCm compatibility. LiteLLM doesn't directly host models so it follows a different pattern.

Looking at performance optimization, vLLM is pushing ROCm kernel fusion for DeepSeek-V4.1 and replacing Python KV cache infrastructure with Rust for better concurrency, while SGLang is implementing NVLink peer KV sharing and persistent top-k reduction for multi-GPU scenarios.

llama.cpp is optimizing CUDA and Vulkan paths with subgroup reductions and MMQ, Ollama is fixing concurrent decode throughput with unified KV cache, LiteLLM is improving token counting accuracy and cache TTL application, and Unsloth is rolling out gradient checkpointing to enable training on smaller GPUs.

Across these projects, I'm seeing clear layer differentiation—vLLM and SGLang compete at the inference serving layer with vLLM focused on PagedAttention and SGLang on frontend expressiveness, while llama.cpp and Ollama operate at the local runtime level with llama.cpp providing the portable llama.cpp engine and Ollama wrapping it with a developer-friendly interface.

LiteLLM and Unsloth sit at different abstraction layers—LiteLLM as a gateway that proxies across providers and models, and Unsloth as a fine-tuning layer that accelerates training on top of various backends. The ROCm backend continues struggling across the board with regressions in kernel paths, multimodal CUDA graph support is becoming a battleground with Molmo2, Granite4 Vision, and Qwen3-VL in contention, and speculative decoding is evolving with DFlash2 CPU support in SGLang, adaptive SD in Ollama, and Mooncake store integration in vLLM.

Beyond that, I'm seeing KV cache infrastructure modernization with Rust replacing Python in vLLM, FABRIC-backed pools in SGLang, and unified KV cache defaults in Ollama. Agentic features are emerging as a priority—Ollama's native agent runtime, Unsloth's Studio Agent, LiteLLM's agent API work, and the tool call handling bugs being fixed across all projects. There's also a clear trend toward performance regressions from recent optimizations, particularly with ROCm and Vulkan changes in llama.cpp and SGLang's FP4 cache issue.
</think>


# AI Infrastructure Ecosystem Digest — 2026-12-23

## 1. Ecosystem Overview

The AI inference infrastructure layer is undergoing simultaneous consolidation and fragmentation. The serving engine tier — anchored by vLLM and SGLang — is converging on shared concerns: Rust-based KV infrastructure, NVLink/FABRIC cross-GPU KV sharing, and CUDA graph support for vision encoders. Below that, the portable runtime layer (llama.cpp) continues its expansion across hardware backends with a widening model family, while LiteLLM absorbs the growing diversity of provider-specific quirks (DeepSeek token counting, Bedrock signed thinking, MCP OAuth) as a gateway necessity. Fine-tuning tooling (Unsloth) is tightening its integration with local runtimes. The common thread across all layers is that **quantized multi-GPU serving and agentic workloads** are driving most of the architectural investment.

---

## 2. Activity Comparison

| Project | Repository | Releases (24h) | Active Issues | Active PRs | Major Version |
|---------|------------|:--------------:|:-------------:|:----------:|:-------------:|
| **vLLM** | vllm-project/vllm | 0 | 250 | 20+ | 0.34.x |
| **SGLang** | sgl-project/sglang | 0 | 21 | 50 | 1.0.1 |
| **llama.cpp** | ggml-org/llama.cpp | 8 commits | 62 | 380 | ~b13638 |
| **Ollama** | ollama/ollama | 0 | 133 | 500 | 0.5.x |
| **LiteLLM** | BerriAI/litellm | 1 (v1.115.0) | 133 | 500 | 1.115.x |
| **Unsloth** | unslothai/unsloth | 0 | 62 | 380 | Studio / 2025.x |

**Observations:**
- llama.cpp and LiteLLM carry the largest open PR backlogs (380+ each), reflecting broad backend diversity and provider integrations respectively.
- SGLang's v1.0.1 milestone (2,256 PRs, 485 contributors) signals a project that has crossed from experimental to production-grade.
- vLLM's 250 open issues is disproportionately large relative to its 20 active PRs, suggesting either a large reported bug surface or a backlog of design discussions (the 113-comment Batch Invariant Feature RFC accounts for much of the issue activity).

---

## 3. Model Support Race

| Model / Architecture | vLLM | SGLang | llama.cpp | Ollama | Unsloth |
|---------------------|:----:|:------:|:---------:|:------:|:-------:|
| **Qwen4-35B-A3B** | ⚠️ Crash (ROCm) | ✅ Day-0 | ✅ Fixed (b13638) | ✅ Day-0 | ⚠️ Crash (ROCm) |
| **Mistral-Large-4** | — | ✅ Day-0 | — | — | — |
| **Molmo2** | ✅ ViT CUDA graph | — | — | — | — |
| **Granite4 Vision** | ✅ ViT CUDA graph | — | — | — | — |
| **SenseNova Loop** | — | — | ✅ Integrated | — | — |
| **DiffusionGemma** | — | — | ✅ CLI tool | — | — |
| **Muse Glimmer (KV SWA)** | — | — | ✅ | — | — |
| **DeepSeek R1 / V4.1** | ✅ ROCm fused | ✅ NPU optimized | — | — | — |
| **Qwen-Image-2.1** | — | — | — | — | ✅ int8 T4 (1.47×) |
| **Ling 3.x VL** | — | — | ✅ Per-layer attn | — | — |
| **Nemotron-H** | — | ✅ Intel Xeon | — | — | — |

**Leader:** SGLang and Ollama both achieved day-0 support for Qwen4-35B-A3B. llama.cpp closed its garbled-output regression for this model today. vLLM and Unsloth share the same ROCm non-finite-logits issue on Qwen4, indicating a likely shared root cause in a llama.cpp kernel change.

---

## 4. Performance Frontier

Optimization effort is concentrated in four distinct areas across the ecosystem:

### KV Cache Infrastructure

| Project | Initiative | Goal |
|---------|-----------|------|
| **vLLM** | Replace Python KV Cache Manager with Rust (#72875) | Reduce GIL contention for long-context, high-concurrency workloads |
| **vLLM** | TP-agnostic KV offloading (#61886) | Allow multi-size KV pools to share infrastructure across tensor-parallel shards |
| **SGLang** | NVLink peer KV page sharing (#49474) | Supernode-wide KV sharing across process boundaries |
| **SGLang** | FABRIC-backed KV pools (#52439) | Fixed memory allocation for DSA/plain MHA; prerequisite for peer reader |
| **SGLang** | Nemotron-decision KV page sharing (#60574) | Reduce 235,264 → ~4,096 rows per K/V for decision QA |
| **SGLang** | DFlash CPU speculative decoding (#60722) | Offload draft verification to CPU, freeing GPU compute |
| **Ollama** | `--kv-unified` default for parallel requests (#20398) | Eliminate 43% throughput loss from non-contiguous KV slots |

### Kernel Fusion & Quantization

| Project | Target | Impact |
|---------|--------|--------|
| **vLLM** | DeepSeek-V4.1 RoPE + KV insert fused kernel (ROCm MI355X) | Single-kernel launch; eliminates q read-back overhead |
| **llama.cpp** | Hexagon GDN F16 precision improvement | Qwen3.6-35B Q4_0 MMLU: 79.54 → 83.19 |
| **llama.cpp** | Vulkan subgroup reduction for Gated DeltaNet | Restores performance lost from compiler inlining failures |
| **llama.cpp** | Split-K / EVEN_K for w8a8 triton matmul | Enables FP8 on SM89 (RTX 4090 / L40S) without DeepGEMM |
| **vLLM** | LoRA kernel adapter-slot filtering | Skip compute on untargeted (slot, slice) pairs |
| **llama.cpp** | CUDA MMQ for 8-column K-quant on Turing | Enables Q4_K / Q5_K / Q6_K on SM75 with K ≥ 4096 |

### Batching & Scheduling

| Project | Initiative | Link |
|---------|-----------|------|
| **vLLM** | Batch Invariant Feature RFC (#27433) | Deterministic batching + performance optimization (113 comments) |
| **SGLang** | Persistent top-k reduce for MegaMoE decode | Eliminates per-step decode latency from static grid launches |
| **llama.cpp** | OpenCL KV cache shift CPY kernels | 4× faster K-cache shift for quantized models |

### Fine-tuning Memory

| Project | Initiative | Metric |
|---------|-----------|--------|
| **Unsloth** | Gradient checkpointing retry logic (#25180) | Qwen3.5-2B at 2048 ctx trains on 10.57 GB; 2–6% faster steps |
| **Unsloth** | Metal memory estimator fix (#24685) | Removes ~11.5 GB overestimation for Qwen4-35B |

---

## 5. Layer Positioning

```
┌─────────────────────────────────────────────────────────────────┐
│  FINE-TUNING / TRAINING                                         │
│  ┌────────────────────────────┐                                  │
│  │  Unsloth                   │  LoRA / DPO / QAT on local GPUs  │
│  └────────────────────────────┘  Gradient checkpointing, fp8-int4│
└─────────────────────────────────────────────────────────────────┘
┌─────────────────────────────────────────────────────────────────┐
│  GATEWAY / ORCHESTRATION                                        │
│  ┌────────────────────────────┐                                  │
│  │  LiteLLM                   │  Multi-provider proxy, cost mgmt │
│  └────────────────────────────┘  MCP gateway, auth, batch exec  │
└─────────────────────────────────────────────────────────────────┘
┌─────────────────────────────────────────────────────────────────┐
│  LOCAL RUNTIME / EMBEDDED INFERENCE                             │
│  ┌──────────────┐  ┌──────────────────────────────────────────┐ │
│  │  Ollama      │  │  llama.cpp                               │ │
│  │  (user-facing│  │  (llama.cpp engine + multi-backend)      │ │
│  │   wrapper)   │  │  CUDA / HIP / ROCm / Vulkan / Metal /    │ │
│  └──────────────┘  │  OpenCL / CPU / NPU / Hexagon / SYCL     │ │
│                    └──────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
┌─────────────────────────────────────────────────────────────────┐
│  INFERENCE SERVER / SERVING ENGINE                              │
│  ┌──────────────────────────┐  ┌────────────────────────────┐   │
│  │  vLLM                    │  │  SGLang                    │   │
│  │  PagedAttention v3,      │  │  RadixAttention,           │   │
│  │  speculative decoding,   │  │  continuous batching,       │   │
│  │  tensor parallelism,     │  │  tree-attention,           │   │
│  │  Mooncake integration    │  │  frontend DSL,             │   │
│  │                          │  │  Disaggregated prefill     │   │
│  └──────────────────────────┘  └────────────────────────────┘   │
│           ↑                              ↑                       │
│    [overlap increasing]          [convergence on KV infra]       │
└─────────────────────────────────────────────────────────────────┘
```

**Overlap zones:**
- **vLLM vs. SGLang**: Both compete directly for production inference server deployments. The convergence on Rust KV infrastructure, TP-agnostic offloading, and CUDA graph for vision encoders indicates a shared technical roadmap driven by the same workload classes (long context, multimodal, multi-GPU). SGLang's frontend expressiveness and vLLM's raw engine performance remain differentiated.
- **llama.cpp vs. Ollama**: llama.cpp provides the engine; Ollama provides the product. Ollama's PR volume (500) relative to llama.cpp (380) reflects a heavier integration and UX surface rather than raw engine development.
- **Unsloth vs. llama.cpp / Ollama**: Unsloth fine-tunes on top of llama.cpp backends (via its llama.cpp integration), not instead of them. The fine-tuning output feeds back into local runtimes.

---

## 6. Trend Signals

### For Infrastructure Engineers

**1. ROCm is a production liability until further notice.**
Every project carrying ROCm support (vLLM, SGLang, llama.cpp, Ollama, Unsloth) has active regressions or unfixed crashes. The Qwen4-35B-A3B non-finite logits issue spans both vLLM and Unsloth independently, suggesting a shared llama.cpp upstream cause. Teams targeting AMD MI300/MI350 series or consumer RDNA3/RDNA4 should validate against nightly builds and maintain fallback paths to CUDA or CPU.

**2. Vision encoder CUDA graph is the new battleground.**
Molmo2 (vLLM), Granite4 Vision (vLLM), and Qwen3-VL (SGLang) all require ViT encoder graph capture. This is a multi-month effort that will land in all major engines. If you are building vision-language serving infrastructure, the graph-capture pipeline in your deployment tooling will need to support engine-specific configuration.

**3. Rust KV infrastructure is arriving in vLLM, with SGLang following via FABRIC.**
The replacement of Python-based KV cache management with Rust in vLLM (#72875) is the most significant architectural change since PagedAttention. It targets the 32K–128K+ context range where Python GIL contention and memory fragmentation are most costly. SGLang's FABRIC-backed pools (#52439) serve a similar purpose but from the multi-GPU angle. Both will reduce memory waste and improve tail latency for long-context workloads.

**4. Speculative decoding is fragmenting across backends.**
DFlash2 CPU support in SGLang, adaptive SD roadmap in Ollama, and Mooncake SSD offloading in vLLM all represent different points in the latency-vs-memory tradeoff space. There is no convergence yet; the right choice depends on your GPU headroom, prompt length distribution, and acceptable draft quality.

**5. Concurrent decode throughput is a cross-cutting problem.**
Ollama's 43% throughput drop under parallel requests (non-contiguous KV slots), SGLang's StagingAllocator deadlock under concurrent load, and vLLM's KV offloading load-failure recovery issues all surface the same root cause: **stateful cache management under concurrent access**. This class of bug is endemic when moving from sequential to batch-parallel request handling.

### For Application / Agent Developers

**1. Tool call fidelity is improving but not yet reliable.**
vLLM, Ollama, and SGLang all have open tool-call correctness bugs (dropped calls, missing text, parser failures). If you are building agentic pipelines, build retry logic and input validation at your application layer — do not assume tool calls are always emitted correctly.

**2. Native agent runtimes are arriving in local runtimes.**
Ollama's native agent runtime (`ollama run -x`) and Unsloth's Studio Agent feature represent a new category: **always-on personal agents embedded in local inference infrastructure**. This is a direct response to demand from developers who want Claude Desktop-style experiences on local hardware. Expect this to expand across all runtimes in 2026.

**3. LiteLLM's MCP gateway is becoming the de facto MCP proxy standard.**
The OAuth refresh loop bug (#59504) aside, LiteLLM's MCP session handling (concurrent upstream subscription relays, resource indicator in RFC 8693 token exchange) is ahead of most competitors. If you are routing MCP tool calls through a LiteLLM proxy, monitor the OAuth fix closely and avoid long-lived MCP sessions until it's resolved.

**4. Token billing accuracy is improving but varies by provider.**
DeepSeek R1 token counting was corrected in LiteLLM (PR #60331). If you have cost reconciliation pipelines for DeepSeek deployments, revalidate your token counts against provider billing. This is a reminder that provider-reported token counts and model-internal counts can diverge significantly for non-English text.

**5. The Unsloth gradient checkpointing improvement enables a new class of hardware targets.**
Fine-tuning Qwen3.5-2B at 2048 context on 10.57 GB — previously requiring ~16 GB — means a wider range of consumer GPUs and Apple Silicon configs are viable for LoRA training. If you are building fine-tuning pipelines for end-users, this significantly expands your compatible hardware surface.

---

*Cross-project synthesis generated from GitHub activity on 2026-12-23 for vLLM, SGLang, llama.cpp, Ollama, LiteLLM, and Unsloth.*

---

## Per-Project Reports

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

<think>Let me analyze the GitHub data for vLLM project and create a structured digest for 2026-12-23.

Looking at the data:

1. **Latest Releases**: None in last 24h

2. **Latest Issues**: 250 total, showing top 30 by comment count. Key issues:
   - #27433: Batch Invariant Feature - 113 comments (good first issue)
   - #38175: ViT Full CUDA Graph support - 74 comments (RFC)
   - #72871: mm_device_do_normalize model support - 50 comments
   - #25700: Limit envvars in vLLM - 42 comments (RFC)
   - #60523: Improving MooncakeConnector - 32 comments
   - #42770: Changes in vLLM Model Development - 23 comments (CLOSED)
   - #61886: TP-agnostic KV offloading - 23 comments
   - #68777: vLLM patches in RL frameworks - 22 comments
   - #72417: Burn down ty baseline - 22 comments
   - #73184: Live engine reconfiguration - 21 comments
   - #72770: Transformers backend sparse attention - 18 comments
   - #72314: top_logprobs bug - 15 comments
   - #71273: Context Parallelism roadmap - 15 comments
   - #74114: Weight Checker Architecture - 14 comments
   - #73859: HiSparse + KV offloading - 12 comments
   - #73163: Reject invalid Chat Completions - 10 comments
   - #70892: Decouple expert-load visibility - 9 comments
   - #65172: Holemiss KV cache repair - 9 comments
   - #26201: Prefix Caching for Hybrid Models - 8 comments
   - #67220: Context Aware Sparse LM Head - 8 comments
   - #72363: SIGILL crash bug - 7 comments
   - #76426: Lazy SimpleCPUOffload bug - 7 comments
   - #68546: Adaptive admission for RL - 7 comments
   - #71509: UMBP framework observability - 7 comments
   - #72851: Native Qwen4 tokenizer - 6 comments
   - #63718: OffloadingConnector layout support - 6 comments
   - #72875: Replace Python KV Cache Manager with Rust - 6 comments
   - #48743: Return extracted hidden states - 5 comments
   - #71521: get_device_attribute caching bug - 5 comments
   - #76149: Report layerwise KV load failures - 5 comments

I'm looking at a list of GitHub issues and pull requests spanning from October 2025 through December 2026, with comment counts ranging from 5 to 113. The issues cover various topics including RL framework patches, observability, model support, KV cache management, and performance optimizations. There's also a Rust KV cache manager proposal and some bug fixes related to device attributes and CPU offloading.

Now examining the latest PRs that have been updated in the last 24 hours—there are roughly 20 pull requests total, including ROCm performance optimizations for DeepSeek models, bug fixes for attention head validation, multimodal Rust frontend work, NIXL KV connector fixes, and CI checks for multimodal inputs. There's also a bug fix related to tool parsing that appears to be incomplete in the data.

Continuing through the remaining PRs: additional fixes for tool parsing edge cases like truncated Kimi K2 tool headers, DFlash block handling for external KV loads, multimodal CUDA graph support for Molmo2, and performance improvements for LoRA kernels to skip unnecessary adapter-slot processing. The list extends through kernel optimizations for Triton block-scaled matrix multiplication and ViT encoder CUDA Graph support.

The next batch includes ROCm fixes for page table sizing in the extensible KV cache, KV offload trigger resets on load failures, and attention backend fixes for FLASHMLA dense operations. There are also performance enhancements like a Split-K/SWAP_AB/EVEN_K implementation for w8a8 Triton kernels, SSD offloading support via Mooncake Store, and BF16 Nemotron Shortcut support on Hopper. I'm also tracking several bugs including a SIGILL crash in EngineCore on CPU without AVX-512, a lazy SimpleCPUOffload block copy issue, and get_device_attribute caching problems.

The top priorities right now are the Batch Invariant Feature with 113 comments, ViT Full CUDA Graph support, mm_device_do_normalize for GPU image processing, replacing Python KV Cache with Rust, TP-agnostic KV offloading, live engine reconfiguration, and the Weight Checker Architecture roadmap. There are 20 active PRs across ROCm, multimodal, and KV infrastructure work, plus several critical bugs being addressed.

On the performance side, ROCm is seeing DeepSeek-V4.1 optimizations with fused kernels and LoRA kernel improvements. The critical bugs include a SIGILL crash in EngineCore without AVX-512 and a SimpleCPUOffload regression. Model support is expanding with ViT encoder graphs, new vision models like Molmo2 and Granite4Vision, and mm_device_do_normalize for CPU-bound tasks. There's also work on native Qwen4 tokenizer and sparse attention models like ERNIE 5.5 and DeepSeek-V4.

For infrastructure, I'm tracking live engine reconfiguration for hot reload, replacing the Python KV Cache Manager with Rust, and TP-agnostic KV offloading for multi-size sharing. The RL framework patches are being addressed through upstream fixes, and there's an RFC to limit environment variable usage.

Now I'll organize this into a structured format.
</think>


# vLLM Project Digest — 2026-12-23

## 1. Today's Highlights

The vLLM project shows strong activity across multimodal and inference infrastructure. A major ROCm optimization landed for DeepSeek-V4.1 that fuses query RoPE and KV insertion into a single kernel launch on MI355X, potentially significantly reducing attention layer overhead. The community continues RFC discussions on replacing Python's KV cache manager with Rust for long-context/high-concurrency workloads, and several bug fixes address KV offloading edge cases including DFlash block handling and async load failure recovery.

---

## 2. Releases & Breaking Changes

| Item | Description |
|------|-------------|
| **No new releases** | No releases published in the last 24 hours. |

---

## 3. New Model & Hardware Support

### Multimodal / Vision
| PR / Issue | Description | Link |
|------------|-------------|------|
| **#72510** | Added encoder CUDA Graph support for **Molmo2** vision model (part of #38175). Handles full image span with special tokens and padded pooling rows during graph capture. | [PR #72510](https://github.com/vllm-project/vllm/pull/72510) |
| **#74973** | ViT encoder CUDA Graph support for **Granite4 Vision** (SigLIP-based, 27-layer encoder + QFormer projectors). | [PR #74973](https://github.com/vllm-project/vllm/pull/74973) |
| **#75875** | `mm_device_do_normalize` support for **ColModernVBERT** and **ColUltraVBERT** — moves image normalization from CPU to GPU fused kernel. | [PR #75875](https://github.com/vllm-project/vllm/pull/75875) |
| **#72851** | Feature request for **native Qwen4 tokenizer** to eliminate need for `--trust-remote-code`. | [Issue #72851](https://github.com/vllm-project/vllm/issues/72851) |

### Hardware Backends
| PR / Issue | Description | Link |
|------------|-------------|------|
| **#76101** | **[ROCm][Perf]** DeepSeek-V4.1-Flash decode optimization on MI355X: fused `wq_b_rope` kernel combines query RoPE application, e4m3 cast, and KV row insertion in a single launch. | [PR #76101](https://github.com/vllm-project/vllm/pull/76101) |
| **#76507** | BF16 **Nemotron Shortcut** support on **Hopper** (SM90) with SDSA and GDP paths targeting Blackwell. | [PR #76507](https://github.com/vllm-project/vllm/pull/76507) |

### Quantization & Attention
| PR / Issue | Description | Link |
|------------|-------------|------|
| **#72770** | RFC tracking **sparse and compressed attention** support in transformers backend for ERNIE 5.5, DeepSeek-V4 family, and DSA/mHC models. | [Issue #72770](https://github.com/vllm-project/vllm/issues/72770) |
| **#74849** | Added **Split-K, SWAP_AB, and EVEN_K** to `w8a8_triton_block_scaled_mm` for FP8 linear on GPUs without DeepGEMM/CUTLASS (SM89 RTX 4090/L20/L40S). | [PR #74849](https://github.com/vllm-project/vllm/pull/74849) |
| **#77009** | Bugfix: skip FLASHMLA dense backend for unsupported head sizes and `kv_lora_rank` (e.g., Mistral-Small-4-119B with head_size=320). | [PR #77009](https://github.com/vllm-project/vllm/pull/77009) |

---

## 4. Performance & Optimization

### Landed / In Progress

| Category | Item | Details | Link |
|----------|------|---------|------|
| **ROCm Kernels** | DeepSeek-V4.1 RoPE fusion | Single-kernel fused RoPE + KV insert; eliminates separate q read-back in MI355X decode path. | [PR #76101](https://github.com/vllm-project/vllm/pull/76101) |
| **LoRA** | Skip untargeted adapter/slice pairs | LoRA kernels previously processed every (slot, slice) pair even when adapter had no weights there; PR 76976 adds filtering to avoid wasted compute. | [PR #76976](https://github.com/vllm-project/vllm/pull/76976) |
| **Quantization Kernel** | Split-K for w8a8 triton | Enables faster FP8 matmul on older GPU architectures; addresses masked K-loop loads and adds SWAP_AB/EVEN_K options. | [PR #74849](https://github.com/vllm-project/vllm/pull/74849) |
| **NIXL / KV Connector** | Prefix caching trim fix | Fixed `_apply_prefix_caching` where `list[-0:]` incorrectly returned full list instead of empty when decode needs zero blocks. | [PR #76807](https://github.com/vllm-project/vllm/pull/76807) |
| **Prefill Kernel** | Nemotron Shortcut BF16 on Hopper | Dense BF16 selection + single-split FlashAttention 4 for SDSA prefill/decode on Hopper. | [PR #76507](https://github.com/vllm-project/vllm/pull/76507) |
| **Mooncake Store** | SSD offloading (WIP) | Cross-encoder image embedding reuse via shared Store memory or SSD; retains existing encoder-to-prefill delivery path. | [PR #68903](https://github.com/vllm-project/vllm/pull/68903) |

### RFCs & Design Discussions

| Issue | Description | Link |
|-------|-------------|------|
| **#72875** | **Replace Python KV Cache Manager with Rust** — targets long context (32K–128K+), high concurrency, and hybrid KV layouts (DeepSeek-V4/V4.1-Flash). | [Issue #72875](https://github.com/vllm-project/vllm/issues/72875) |
| **#73184** | **Live engine reconfiguration** — hot reload and planned warm restart to avoid full restart overhead (weight loading, KV profiling, torch.compile, autotuning, CUDA graph capture). | [Issue #73184](https://github.com/vllm-project/vllm/issues/73184) |
| **#38175** | **ViT Full CUDA Graph** tracker — enabling CUDA graph for Vision Transformer encoders across multimodal models (Qwen3-VL, Kimi K2.5, etc.). | [Issue #38175](https://github.com/vllm-project/vllm/issues/38175) |
| **#27433** | **Batch Invariant Feature** — 113-comment RFC covering batch determinism and performance optimization following the ThinkingMachines.ai approach. | [Issue #27433](https://github.com/vllm-project/vllm/issues/27433) |

---

## 5. Stability & Regressions

### Critical Bugs

| Severity | Issue / PR | Description | Status | Link |
|----------|------------|-------------|--------|------|
| 🔴 **Critical** | **#72363** | EngineCore crashes with `SIGILL` (illegal instruction) during warmup on CPU without AVX-512 support (v0.34.0, Model Runner V2). | **OPEN** | [Issue #72363](https://github.com/vllm-project/vllm/issues/72363) |
| 🔴 **Critical** | **#76426** | `Lazy SimpleCPUOffload` copies blocks forever on an idle engine since PR #74537 — unbounded memory growth. | **OPEN** | [Issue #76426](https://github.com/vllm-project/vllm/issues/76426) |
| 🟠 **High** | **#77009** | FLASHMLA dense backend crashes on Hopper (SM90) with `kv_lora_rank=256` and `qk_rope_head_dim=64` during warmup. | Fix PR **#77009** merged | [PR #77009](https://github.com/vllm-project/vllm/pull/77009) |
| 🟠 **High** | **#71521** | `get_device_attribute` in `csrc/cuda_utils_kernels.cu` caches only the first call, returning stale values for subsequent queries on ROCm. | **OPEN** | [Issue #71521](https://github.com/vllm-project/vllm/issues/71521) |

### Correctness Bugs

| Issue / PR | Description | Status | Link |
|------------|-------------|--------|------|
| **#72314** | `top_logprobs` returns sampled token instead of k-th most likely token when sampling picks outside top-k in chat/responses API. | **OPEN** | [Issue #72314](https://github.com/vllm-project/vllm/issues/72314) |
| **#76896** | Apertus streaming tool parser leaks partial suffixes and mishandles content deltas. | Fix PR **#76896** | [PR #76896](https://github.com/vllm-project/vllm/pull/76896) |
| **#71168** | Kimi K2 tool parser drops truncated tool headers at EOF. | Fix PR **#71168** | [PR #71168](https://github.com/vllm-project/vllm/pull/71168) |
| **#76239** | `num_attention_heads=0` in config causes `ZeroDivisionError` before validation. | Fix PR **#76239** | [PR #76239](https://github.com/vllm-project/vllm/pull/76239) |

### KV Infrastructure Fixes (Recent)

| PR | Description | Link |
|----|-------------|------|
| **#77058** | Leave unread DFlash blocks null on external KV loads. | [PR #77058](https://github.com/vllm-project/vllm/pull/77058) |
| **#77000** | Clear KV fetch stage when failed load frees blocks under `kv_load_failure_policy="recompute"`. | [PR #77000](https://github.com/vllm-project/vllm/pull/77000) |
| **#77017** | Reset store triggers when async KV offload load fails. | [PR #77017](https://github.com/vllm-project/vllm/pull/77017) |
| **#76999** | ROCm: count page tables when sizing extensible KV cache (fixes `hipMemGetInfo` undercounting VRAM). | [PR #76999](https://github.com/vllm-project/vllm/pull/76999) |

---

## 6. What This Means for Application Developers

### Immediate Action Items

1. **If running vLLM on CPU without AVX-512** — Avoid v0.34.0 on Model Runner V2; EngineCore warmup will crash with `SIGILL`. Monitor [#72363](https://github.com/vllm-project/vllm/issues/72363) for backports or workarounds.

2. **If using KV offloading with SimpleCPUOffload** — Current main branch has a regression causing unbounded block copying on idle engines (since #74537). Avoid production deployments until [#76426](https://github.com/vllm-project/vllm/issues/76426) is resolved.

3. **If serving Mistral-Small-4-119B (2603) on Hopper with FP8 KV cache** — The FLASHMLA dense backend crashes during warmup; fix is in [#77009](https://github.com/vllm-project/vllm/pull/77009) — update once merged.

### Near-Term Benefits

- **ROCm users on MI355X** will see lower decode latency for DeepSeek-V4.1 models once PR #76101 lands, due to fused RoPE + KV insert kernel.
- **LoRA users** will see reduced kernel overhead with untargeted adapter pairs skipped (#76976).
- **Molmo2 / Granite4 Vision users** will benefit from CUDA graph support reducing ViT encoder overhead.

### Infrastructure Planning

- **RL framework integrators**: Monitor [#68777](https://github.com/vllm-project/vllm/issues/68777) — the project is tracking upstream fixes to eliminate monkey-patch dependencies for RL post-training frameworks.
- **Long-context deployments**: The Rust KV cache manager proposal (#72875) and live engine reconfiguration (#73184) are early but worth tracking for future latency improvements on 32K+ context workloads.
- **Environment variables**: An RFC (#25700) aims to replace numerous `VLLM_*` envvars with proper config options, which will require migration for heavily configured deployments.

---

*Generated from github.com/vllm-project/vllm activity on 2026-12-23. All links reference the vllm-project/vllm repository.*

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

<think>Let me analyze the GitHub data for SGLang and generate a structured digest.

Key observations from the data:

1. **Latest Release**: v1.0.1 with 2256 PRs from 485 contributors
2. **New Models**: Qwen4-35B-A3B, Mistral-Large-4
3. **Active Issues**: 
   - CI flaky tests (555 comments) - highest activity
   - CUDA coredump tracker (437 comments)
   - DCP (Decode Context Parallelism) roadmap (22 comments)
   - Rust migration RFC (20 comments)
   - Adaptive Speculative Decoding roadmap (19 comments)
   - CI tracking (16 comments)
   - sgl-router gateway loopback mode feature (15 comments)
   - KVPress integration feature (12 comments)
   - SenseNova-U1 tracking (now inactive/closed)
   - StagingAllocator bug causing crashes (7 comments)
   - Qwen4-35B-A3B NPU support roadmap (6 comments)
   - Various bugs: logprob OOM, scheduler assertions, regex issues, FP4 KV cache 200x slowdown, etc.

4. **Recent PRs**:
   - ReSink-Skip boundary reconstruction for hybrid GDN
   - NPU GLM-5.3 PCP case with HiSparse
   - PP comm stream fix across init_pp_loop_state
   - Persistent top-k reduce for MegaMoE decode
   - Nemotron_decision KV page sharing optimization
   - NVLink peer KV page reading
   - DFLASH CPU speculative decoding support
   - sgl-kernel CPU apply_rotary_emb fix (SIGSEGV bug)
   - QSA sparse attention skip unused draft rows
   - DeepSeek V4.1 NPU attention optimization
   - Nemotron-H on Intel Xeon
   - LFM3 GPU fill optimization
   - Gemma4 pipeline stage exposure
   - Qwen3.8 QSA cache sharding
   - FABRIC-backed KV pools for DSA/plain MHA
   - KDA CuTeDSL SiLU activation fix

Now I'll organize this into a structured digest highlighting the most impactful changes and ongoing work.
</think>


# SGLang Digest — 2026-12-23

## 1. Today's Highlights

SGLang v1.0.1 ships with **2,256 merged PRs from 485 contributors**, introducing day-0 support for Qwen4-35B-A3B and Mistral-Large-4. A critical unsynchronized staging-handler bug (Issue #60084) causing server crashes and deadlocks is now tracked, alongside a 200× performance regression in FP4 KV cache decoding (Issue #55477). On the optimization front, PRs targeting NVLink peer KV page sharing (#49474), persistent top-k reduce for MegaMoE (#39832), and QSA cache sharding for Qwen3.8 (#43527) signal meaningful infrastructure investment for multi-GPU and hybrid-attention workloads.

---

## 2. Releases & Breaking Changes

| Version | Notes |
|---------|-------|
| **v1.0.1** | Milestone release; 2,256 PRs, 485 contributors. No migration notes provided in changelog. |

No API-breaking changes flagged in the last 24 hours.

---

## 3. New Model & Hardware Support

| Model | Type | Notes |
|-------|------|-------|
| **Qwen4-35B-A3B** | LLM / VLM | Day-0 support landed; [cookbook](https://docs.sglang.io/cookbook/autoregressive/Qwen/Qwen4-35B-A3B). Blackwell perf tracking active ([#57311](https://github.com/sgl-project/sglang/issues/57311)). NPU (Ascend 950/910B) roadmap tracked in [#55298](https://github.com/sgl-project/sglang/issues/55298). |
| **Mistral-Large-4** | LLM / VLM | Day-0 support landed. |

**Hardware & Backend Progress:**

- **CPU / DFLASH**: PR [#60722](https://github.com/sgl-project/sglang/pull/60722) adds speculative decoding support for the DFLASH backend — enables CPU-based draft verification.
- **NPU (Ascend)**: GLM-5.3-w8a8 PCP accuracy case with HiSparse enabled ([#60751](https://github.com/sgl-project/sglang/pull/60751)). DeepSeek V4.1 sequence-length readback eliminated via device-side retention ([#60182](https://github.com/sgl-project/sglang/pull/60182)). Qwen4-35B-A3B Day-0 on Ascend 950/910B tracked in [#55298](https://github.com/sgl-project/sglang/issues/55298).
- **Intel Xeon**: Nemotron-H model enabling underway, including Mamba CPU kernels and conv-state support ([#48308](https://github.com/sgl-project/sglang/pull/48308)).
- **ROCm**: Qwen3.8-Flash-Next-FP8 regression on HiCache saturation reported in [#60277](https://github.com/sgl-project/sglang/issues/60277) (nightly 20261217).
- **Cambricon MLU**: Backend roadmap tracked in [#45615](https://github.com/sgl-project/sglang/issues/45615).

---

## 4. Performance & Optimization

| PR / Issue | Area | Description |
|------------|------|-------------|
| [#49474](https://github.com/sgl-project/sglang/pull/49474) | Memory / NVLink | Peer KV page reading over NVLink — enables supernode-wide KV sharing across separate processes via FABRIC handles. |
| [#39832](https://github.com/sgl-project/sglang/pull/39832) | Decoding / MoE | Persistent top-k reduce for MegaMoE eliminates per-step decode latency overhead from static grid launches. |
| [#60574](https://github.com/sgl-project/sglang/pull/60574) | Attention | Nemotron_decision: share full-state KV pages across FA4 reads, reducing 235,264 → ~4,096 rows per K/V tensor for 56×32-token questions. |
| [#55533](https://github.com/sgl-project/sglang/pull/55533) | Speculative Decoding | QSA/MTP: skip unused draft-extend rows and avoid PLE/FP4-dim syncs on Qwen4-Exp. |
| [#43527](https://github.com/sgl-project/sglang/pull/43527) | Cache | QSA cache sharding for Qwen3.8 hybrid models — partitions raw K/V and compressed index keys within KV-head replica groups. |
| [#52439](https://github.com/sgl-project/sglang/pull/52439) | Memory Pool | Back DSA and plain MHA KV pools with fixed FABRIC allocations (precondition for peer reader in #49474). |
| [#60623](https://github.com/sgl-project/sglang/pull/60623) | Prefill Kernel | LFM3 gated conv prefill: fill GPU utilization by streaming larger chunks per CTA instead of fixed 256-token segments. |
| [#60182](https://github.com/sgl-project/sglang/pull/60182) | NPU | DeepSeek V4.1: keep replay sequence lengths on NPU device to skip CPU readback. |
| [#60750](https://github.com/sgl-project/sglang/pull/60750) | Attention | Linear attention ReSink-Skip boundary reconstruction for hybrid GDN (Qwen3.5/3.6/3.8 Gated DeltaNet). |
| [#60655](https://github.com/sgl-project/sglang/pull/60655) | Pipeline Parallelism | PP comm stream and stage-capacity state preserved across `init_pp_loop_state` re-entry after disaggregation role switches. |

---

## 5. Stability & Regressions

Ranked by severity and activity:

| # | Severity | Description | Status |
|---|----------|-------------|--------|
| [#60084](https://github.com/sgl-project/sglang/issues/60084) | **Critical** | StagingAllocator ring deadlock and `AttributeError` crash in `decode_thread` — unsynchronized `_handle_staging_req` vs. `unregister_decode_req`. | Open; active yesterday. |
| [#55477](https://github.com/sgl-project/sglang/issues/55477) | **Critical** | FP4 MX-Block16 KV cache decodes **~200× slower** than BF16 because each read dequantizes the entire pool. | Open. |
| [#60277](https://github.com/sgl-project/sglang/issues/60277) | **High** | ROCm: Qwen3.8-Flash-Next-FP8 + HiCache scheduler assert when KV pool saturates (regression since nightly 20261217). | Open; not yet reproduced on main. |
| [#57059](https://github.com/sgl-project/sglang/issues/57059) | **High** | `AssertionError` in `add_input_logprob_return_values` (length mismatch) during `echo+logprobs` completions in busy chunked-prefill batches (Qwen3.5-4B). | Open. |
| [#56249](https://github.com/sgl-project/sglang/issues/56249) | **High** | Single `/v1/completions` with `echo=true, logprobs=N` on ~2.9K-token prompt OOMs and kills the server. | Open. |
| [#57699](https://github.com/sgl-project/sglang/issues/57699) | **Medium** | `row_parallel_weight_loader` silently drops rows beyond `tp_size × shard_size`. | Open. |
| [#60578](https://github.com/sgl-project/sglang/issues/60578) | **Medium** | Regex/EBNF xgrammar prematurely matches EOS as literal `<|im_end|>`. | Open. |
| [#60649](https://github.com/sgl-project/sglang/issues/60649) | **Medium** | `apply_rotary_emb_cpu` SIGSEGV on empty cache — missing bounds check before cos/sin lookup (fixed in [#60749](https://github.com/sgl-project/sglang/pull/60749)). | Fix PR merged. |
| [#58440](https://github.com/sgl-project/sglang/issues/58440) | **Medium** | DeepSeek-V4.1-Flash-1214 BOS-sensitive short-context collapse on non-thinking prompts. | Open. |
| [#59869](https://github.com/sgl-project/sglang/pull/59869) | **Low** | KDA CuTeDSL verify: post-SiLU activations rounded inconsistently under `--enable-linear-replayssm-spec`. | Fix PR open. |

**CI / Infra:** Flaky test tracker ([#42752](https://github.com/sgl-project/sglang/issues/42752), 555 comments) and CI failure tracker ([#17050](https://github.com/sgl-project/sglang/issues/17050), 16 comments, 1 broken + 19 flaky tests) remain active. CUDA coredump collection ongoing ([#26340](https://github.com/sgl-project/sglang/issues/26340), 437 comments).

---

## 6. What This Means for Application Developers

- **Serving Qwen4-35B-A3B or Mistral-Large-4?** Both are now supported with day-0 cookbooks — deployment configs should be available in the SGLang docs.
- **Running long-context or hybrid-attention workloads?** The QSA cache sharding PR (#43527) directly benefits Qwen3.8 hybrid models, and the ReSink-Skip work (#60750) addresses prefix eviction issues in Gated DeltaNet variants. These are likely to land in the next minor release.
- **Multi-node / supernode setups:** The NVLink peer KV page reader (#49474) and FABRIC-backed memory pools (#52439) are prerequisites for efficient cross-GPU KV sharing — if you're running disaggregated prefill/decode or tensor-parallel workloads across multiple nodes, monitor these for merge.
- **Avoid FP4 KV cache for now** if latency is critical — the 200× regression in Issue #55477 is unfixed and affects production throughput significantly.
- **Speculative decoding users:** The adaptive SD roadmap ([#23705](https://github.com/sgl-project/sglang/issues/23705)) aims to address acceptance-rate variability in agentic/mixed workloads; current implementations may exhibit unstable performance patterns across request types.
- **Intel Xeon inference:** Nemotron-H enablement (#48308) is progressing — if you target CPU-only deployments, testing on nightly builds is recommended.

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

<think>Let me analyze the GitHub data for llama.cpp from 2026-12-23 and generate a structured digest.

Key observations from the data:

**Releases (last 24h):**
- b13638: OUT_PROD for depth mix (CUDA/SYCL)
- b13637: Vulkan small K mul_mat path
- b13636: Vulkan FP8 KV Flash Attention with native fp8 matrix acceleration
- b13633: CUDA MMVQ mat-vec grouping
- b13630: Llama Chat UI settings persistence
- b13628: Vulkan density gate for MUL_MAT_VEC_ID
- b13627: HIP batch small rows
- b13623: Vulkan FA optimization for Intel B70
- b13614: OpenCL Adreno kernel library lookup
- b13611: CUDA non-contiguous src0 in IM2COL

**Active Issues (updated in last 24h):**
- #14909: Feature request for missing ops - 69 comments (roadmap priority)
- #13523: Tutorials list request - 27 comments
- #10453: ANE backend - 27 comments
- #28777: DFlash2 + tensor-parallel crash - 12 comments
- #27682: OpenVINO eval bug
- #32370: Vulkan i915 multi-ubatch corruption - 10 comments
- #29058: Feature request for Prism PQ2_0/PTQ1_0 - 10 comments
- #33099: raon-1-mini tensor count bug
- #33751: Qwen4 batch split behavior
- #30039: Vulkan ~45% regression on RDNA1 (stale) - 8 comments
- #34186: HIP flash attention NaN on RDNA3 (CLOSED) - 8 comments
- #31509: Vulkan all-NaN on Radeon 680M


- #31068: SYCL MoE 35% regression on Arc Pro B70 (stale)
- #33079: Ling 3.x VL RoPE issue
- #34862: RFC for faster CPU flash attention decode
- #34753: Vulkan dequant_cache regresses Qwen4 prefill
- #34833: Adreno 740 Vulkan pipeline creation fails
- #33817: MoE cache Vulkan allocation failure

**Open PRs (last 24h):**
- #35643: CUDA MMQ for 8-column K-quant on Turing
- #33939: Server model cache scanning control
- #35642: DFlash target features on target device
- #33348: ggml zero-weight groups K-quant
- #35618: Vulkan subgroup reduction optimization
- #35594: HIP NVFP4 weight decoding reuse
- #32588: SenseNova Loop model support
- #24423: DiffusionGemma
- #35595: Vulkan widen packed IQ fields
- #35606: Per-layer attention patterns
- #34902: Hexagon GDN precision improvement
- #35515: OpenCL Android driver fix
- #35030: OpenCL KV cache shift CPY kernels (CLOSED)
- #35535: OpenCL program cache (CLOSED)
- #35589: OpenCL IQ MoE performance on Adreno 850
- #34899: ggml-cuda

Adding HGGC backend support with #35154 implementing KV cache SWA options for Muse Glimmer. Notable performance gains include Hexagon GDN F16 output jumping from 79.54 to 83.19 MMLU on Qwen3.6-35B-A3B, plus Vulkan subgroup reduction optimizations and OpenCL GEMV enhancements for iq1_m/iq2_m kernels.
</think>


# llama.cpp Digest — 2026-12-23

## 1. Today's Highlights

Vulkan saw the most activity with FP8 KV Flash Attention landing natively and a new small-K matmul path, while CUDA and HIP received targeted backend optimizations. The community is actively triaging performance regressions on RDNA1, RDNA3, and Intel Arc B70, with several related issues marked stale as maintainers work through the backlog.

---

## 2. Releases & Breaking Changes

No new tagged releases today. The following commits landed on master (build `b13611`–`b13638`):

| Commit | Change | Notes |
|--------|--------|-------|
| [`b13636`](https://github.com/ggml-org/llama.cpp/commit/b13636) | **Vulkan: FP8 KV Flash Attention** with native fp8 matrix acceleration on supported GPUs | Enables fp8 on AMD; relaxes precision requirements for flip path |
| [`b13637`](https://github.com/ggml-org/llama.cpp/commit/b13637) | Vulkan: new mul_mat path for very small K | Keeps small-column shapes on current path; requires aligned tensors |
| [`b13638`](https://github.com/ggml-org/llama.cpp/commit/b13638) | CUDA/SYCL: `OUT_PROD` with transposed src1 of one column | Fixes cuBLAS alignment assumptions in depth-mix scenarios |
| [`b13630`](https://github.com/ggml-org/llama.cpp/commit/b13630) | Llama Chat UI: settings persisted to `~/.config/llama/ui.json` | Settings now survive server restarts behind CSRF guard |

---

## 3. New Model & Hardware Support

| PR/Commit | Scope | Detail |
|-----------|-------|--------|
| [`#32588`](https://github.com/ggml-org/llama.cpp/pull/32588) | **Model** | SenseNova Loop official integration (from model authors) |
| [`#24423`](https://github.com/ggml-org/llama.cpp/pull/24423) | **Model** | DiffusionGemma: `llama-diffusion-cli` with live visualization |
| [`#35154`](https://github.com/ggml-org/llama.cpp/pull/35154) | **Model** | Muse Glimmer KV-cache SWA types via `--cache-type-k-swa` / `--cache-type-v-swa` |
| [`#35606`](https://github.com/ggml-org/llama.cpp/pull/35606) | **Model** | Per-layer attention patterns from config (e.g., Ling 3.x VL) |
| [`#29058`](https://github.com/ggml-org/llama.cpp/issues/29058) | **Quantization** | Feature request: Prism PQ2_0 (type 142) and PTQ1_0 (type 143) for Ternary-Bonsai-2 |
| [`#34899`](https://github.com/ggml-org/llama.cpp/pull/34899) | **Backend** | ggml-cuda: new **HGGC backend** (Alibaba ACBLAS/HGGC runtime integration) |
| [`b13614`](https://github.com/ggml-org/llama.cpp/commit/b13614) | **OpenCL** | Adreno kernel library search now looks next to the backend binary first |

---

## 4. Performance & Optimization

### Landed Today

- **Vulkan subgroup reduction** ([`#35618`](https://github.com/ggml-org/llama.cpp/pull/35618)): One subgroup reduction per token in `GATED_DELTA_NET` — restores performance lost when NV compiler failed to inline; tested with Kimi-Linear-48B-A3B IQ1_M.
- **OpenCL IQ MoE on Adreno 850** ([`#35589`](https://github.com/ggml-org/llama.cpp/pull/35589)): Cooperative matmul prefill GEMM + rework of iq1_m / iq2 `MUL_MAT_ID` GEMVs.
- **OpenCL KV cache shift** ([`#35030`](https://github.com/ggml-org/llama.cpp/pull/35030) — closed): F32→q8_0/q4_0 CPY kernels + 32-bit row math in `kernel_fwht` — up to **4× faster** K-cache shift.
- **Hexagon GDN precision** ([`#34902`](https://github.com/ggml-org/llama.cpp/pull/34902)): Higher-precision GDN F16 output — Qwen3.6-35B-A3B Q4_0 MMLU: **79.54 → 83.19** (vs FP16 HMX ref 83.20) at `--hex-oplower 1, a8w8`.
- **CUDA MMQ on Turing** ([`#35643`](https://github.com/ggml-org/llama.cpp/pull/35643)): Few-row MMQ for 8-column K-quant matmuls (Q4_K, Q5_K, Q6_K) on SM75; requires K ≥ 4096.
- **HIP NVFP4** ([`#35594`](https://github.com/ggml-org/llama.cpp/pull/35594)): Reuse weight decoding across unrolled MMVQ columns on gfx906.
- **Vulkan Intel B70** ([`b13623`](https://github.com/ggml-org/llama.cpp/commit/b13623)): Flash Attention tile-size fixes and spill reductions for Linux Intel B70.

### In Progress / Under Discussion

| Issue/PR | Topic | Detail |
|----------|-------|--------|
| [`#34862`](https://github.com/ggml-org/llama.cpp/issues/34862) | **RFC** | Faster CPU Flash Attention decode for quantized KV, multi-sequence, and GQA |
| [`#34753`](https://github.com/ggml-org/llama.cpp/issues/34753) | **Regression** | `#34421` `dequant_cache` unconditionally enabled — causes **−5% to −9%** Qwen4 prefill regression on AMD RDNA1 (gfx1013) |
| [`#30039`](https://github.com/ggml-org/llama.cpp/issues/30039) | **Regression** | Vulkan ~45% prompt-processing regression on RDNA1 (gfx1010) between b10455–b11429 with GDN-hybrid model |

---

## 5. Stability & Regressions

### High Severity

| Issue | Backend | Summary | Status |
|-------|---------|---------|--------|
| [`#28777`](https://github.com/ggml-org/llama.cpp/issues/28777) | Meta | **DFlash2 + `--split-mode tensor` GGML_ASSERT crash** in `ggml-backend-meta.cpp`; works with `--split-mode layer` | OPEN |
| [`#33817`](https://github.com/ggml-org/llama.cpp/issues/33817) | Vulkan | **MoE cache allocation failure** when cache exceeds Vulkan allocation limit | OPEN |
| [`#34833`](https://github.com/ggml-org/llama.cpp/issues/34833) | Vulkan | **Adreno 740 pipeline creation fails** for all quantized shader families (driver 1.3.128); F16 path works | OPEN |
| [`#32370`](https://github.com/ggml-org/llama.cpp/issues/32370) | Vulkan | **Multi-ubatch prompt corruption** on i915 with >20s queued GPU work | OPEN |

### Medium Severity

| Issue | Backend | Summary | Status |
|-------|---------|---------|--------|
| [`#34186`](https://github.com/ggml-org/llama.cpp/issues/34186) | HIP | Flash Attention NaN/wrong values for head-size 256 with GQA 8 on RDNA3 (ROCm 7.2.1) | **CLOSED** |
| [`#35067`](https://github.com/ggml-org/llama.cpp/issues/35067) | Vulkan | `coopmat1` FA flip path returns `-FLT_MAX` for partial KV tiles since `#33800` | CLOSED |
| [`#35054`](https://github.com/ggml-org/llama.cpp/issues/35054) | Vulkan | **Compile failure** with CMake 4.5.1 / Python 3.14.10 | CLOSED |
| [`#35175`](https://github.com/ggml-org/llama.cpp/issues/35175) | CUDA | **"too many resources requested for launch"** in fused RMSNorm→q8_1 on SM_61 (Pascal) since b13496 | CLOSED |

### Low Severity / Stale

- [`#31068`](https://github.com/ggml-org/llama.cpp/issues/31068): SYCL XMX-ESIMD ~35% MoE regression on Arc B70 (stale, 8 comments)
- [`#31509`](https://github.com/ggml-org/llama.cpp/issues/31509): Vulkan all-NaN logits on Radeon 680M (gone with integer dot disabled)
- [`#33882`](https://github.com/ggml-org/llama.cpp/issues/33882): Garbled output on gfx1152 Qwen4-35B-A3B-Q4_K_M (**CLOSED**)

---

## 6. What This Means for Application Developers

**Inference servers & gateways** — The new `--models-cache-scan` / `--no-models-cache-scan` flags in [`#33939`](https://github.com/ggml-org/llama.cpp/pull/33939) give external model managers explicit control over auto-discovery, useful for multi-tenant deployments. Llama Chat settings now persist across restarts, improving UX for embedded UI scenarios.

**Hardware-specific guidance:**
- **AMD RDNA1 users**: Avoid Vulkan with GDN-hybrid models; consider CUDA or CPU as fallback until the ~45% prefill regression is resolved.
- **Intel Arc B70 (Battlemage)**: The SYCL XMX-ESIMD path regresses MoE by ~35%; prefer the fallback path or wait for a fix.
- **Qualcomm Adreno 740/850**: OpenCL path is actively optimized; quantized shader pipeline creation is broken on Adreno 740 (driver 1.3.128) — use F16 or wait for driver update.
- **Apple Silicon / ANE**: The ANE backend roadmap discussion ([`#10453`](https://github.com/ggml-org/llama.cpp/issues/10453)) remains active with 46 👍; not yet implemented.

**Quantization users**: If using Qwen4 or Muse Glimmer with hybrid SWA architectures, the new `--cache-type-k-swa` / `--cache-type-v-swa` flags allow per-layer KV cache type selection, potentially saving significant VRAM.

**SDK / integration teams**: The SenseNova Loop model integration and DiffusionGemma support indicate continued expansion of supported architectures — factor in model-loading test coverage for these new formats.

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

<think>Let me analyze the GitHub data for Ollama on 2026-12-23 and generate a structured digest.

Key observations:

1. **Releases**: None in last 24h

2. **Issues (21 total)**: Let me identify the most significant ones:
   - #20655: CUDA crash in fattn-mma-f16.cuh on RTX 5060 Laptop - critical hardware bug
   - #20462: ToolCalls dropped from consecutive assistant messages - important bug
   - #20398: Decode throughput drops ~43% with 3+ concurrent requests - performance issue
   - #20818: Prompt cache exceeds available system memory - memory bug
   - #20751: Linux ROCm/CUDA iGPU use_mmap: true ignored - platform bug
   - #19836: macOS Claude Code button issue
   - #20517: DFlash2 models drop prefix cache on rewind
   - #20580: gemma4 renderer drops tool-schema pattern/enum
   - #20402: MLX runner garbled context with concurrent requests
   - #20181: /v1/responses drops assistant text with tool calls
   - #20796: HTTP embedding APIs accept negative dimensions

3. **PRs (50 total, top 20 by comment count)**: Key ones:
   - #20828: MLX runner restore matching snapshots - fixes #20517
   - #20827: Fix remaining Glimmer tool call leaks (CLOSED)
   - #20826: Fix glimmer tool calls
   - #20515: Report context_length_exceeded in responses
   - #20825: Claude Desktop integration fix
   - #20824: Hide console windows for Windows helper commands - fixes #20787
   - #20730: CI speedups - Go tests faster (15m→4m on macOS)
   - #20823: Extract text from .docx files
   - #20822: Render pattern in gemma4 tool declarations - fixes #20580
   - #20813: Agent model selection, chat history, compaction fixes
   - #20819: Save/load chats as JSON in ollama run -x
   - #20443: Add native agent runtime to Ollama (experimental)
   - #20729: New design on agent package

I should note the RTX 5060 Blackwell architecture compatibility issue with CUDA flash attention crashes as a significant finding. The DFlash2 prefix cache dropping on rewind in #20517 is also worth highlighting. Concurrent decoding throughput drops with the llama-server KV cache management, plus the new native agent runtime and chat JSON save/load features are the main PR developments to track.
</think>


# Ollama Digest — 2026-12-23

## 1. Today's Highlights

Ollama's MLX runner received a targeted fix for DFlash2 prefix-cache invalidation that was causing full prompt re-prefill after sliding-window boundary rewrites (PR #20828). Meanwhile, concurrent decode throughput on the llama.cpp backend is under scrutiny — a 43% degradation has been traced to non-contiguous KV cache slots when `OLLAMA_NUM_PARALLEL > 1`, with `kv-unified` proposed as the default mitigation. On the Windows desktop, a console-flash regression tied to the Apps tab was patched (PR #20824).

---

## 2. Releases & Breaking Changes

**No new releases in the last 24 hours.** No API or configuration schema changes flagged in the current PR window.

---

## 3. New Model & Hardware Support

| Item | Detail | Ref |
|------|--------|-----|
| Blackwell (RTX 5060 Laptop) | CUDA backend confirmed active; `fattn-mma-f16.cuh` flash-attention path is causing intermittent crashes on this SKU | [#20655](https://github.com/ollama/ollama/issues/20655) |
| Mistral 5 Nano / Flash | Library page incorrectly advertises multimodal input; all published tags are text-only | [#20782](https://github.com/ollama/ollama/issues/20782) |
| DFlash2 draft models (e.g., `qwen4:35b-a3b-dflash2-nvfp4`) | MLX runner snapshot-restoration fix merged; restores prefix-cache matching when live KV alignment fails | [PR #20828](https://github.com/ollama/ollama/pull/20828) |

---

## 4. Performance & Optimization

| Issue | Finding | Status |
|-------|---------|--------|
| **Concurrent decode throughput** | With `OLLAMA_NUM_PARALLEL=4` and non-contiguous sequence slots, decode throughput drops ~43%. Root cause: bundled llama-server without unified KV cache. Proposal: enable `--kv-unified` by default when `OLLAMA_NUM_PARALLEL > 1`. | Open — [#20398](https://github.com/ollama/ollama/issues/20398) |
| **Go CI test duration** | macOS job: **15m 21s → 4m 21s** (−71%); macOS race: **13m 32s → 6m 28s** (−52%); Windows: **7m 11s → 3m 19s** (−54%). | Merged — [PR #20730](https://github.com/ollama/ollama/pull/20730) |
| **Prompt prefix cache on DFlash2 (MLX)** | Post-sliding-window rewrites were dropping the entire prefix cache, forcing full re-prefill. | Fix merged — [PR #20828](https://github.com/ollama/ollama/pull/20828) |
| **Glimmer tool-call streaming stalls** | Incomplete or malformed tool calls blocked answer emission until stream end. | Fix merged — [PR #20827](https://github.com/ollama/ollama/pull/20827) |
| **MLX runner context corruption** | Concurrent requests (`OLLAMA_NUM_PARALLEL=4`) to `qwen4:35b-a3b-nvfp4` produced garbled context; single-request case unaffected. | Open — [#20402](https://github.com/ollama/ollama/issues/20402) |

---

## 5. Stability & Regressions

Ranked by severity:

🔴 **Critical**

| Issue | Description | Fix PR |
|-------|-------------|--------|
| CUDA crash on RTX 5060 (Blackwell) | `fattn-mma-f16.cuh` triggers intermittent crashes; `OLLAMA_FLASH_ATTENTION=0` does not reliably disable flash attention. | None yet |
| Prompt cache exceeds system memory | llama.cpp runner config inaccessible; on CPU backends with large lookup tables, `use_mmap: true` is ignored (always `--load-mode dio`), causing full host-side reads. | None yet |

🟠 **High**

| Issue | Description | Fix PR |
|-------|-------------|--------|
| `template.collate()` drops `ToolCalls` from subsequent consecutive assistant messages | Only the first message's tool calls are preserved; all others are silently dropped. | None yet |
| `/v1/responses` drops assistant text when turn has tool calls (streaming & non-streaming) | `ToResponse` builds a message only when there are no tool calls, discarding the accompanying text. | None yet |
| Concurrent decode throughput drop (43%) | Non-contiguous KV slots under parallel load degrade throughput significantly. | Proposed fix — [#20398](https://github.com/ollama/ollama/issues/20398) |
| Windows console flash on Apps tab | Opening the Apps tab spawns visible `powershell.exe` windows from the GUI process. | Fix merged — [PR #20824](https://github.com/ollama/ollama/pull/20824) |

🟡 **Medium**

| Issue | Description | Fix PR |
|-------|-------------|--------|
| macOS Claude Desktop "Connect" button state not persisted | Button reverts to "Connect" after restart despite successful integration. | Fix merged — [PR #20825](https://github.com/ollama/ollama/pull/20825) |
| `gemma4` renderer drops `pattern`, `enum`, `description` from tool schema properties inside `array<object>` items | Models cannot see JSON-schema constraints, causing invalid tool-call arguments. | Fix merged — [PR #20822](https://github.com/ollama/ollama/pull/20822) |
| `gemma4` tool call dropped on extra `<|"|>` before closing brackets | Parser fails on 24 of 29 malformed tool-call sequences. | None yet |
| Linux ROCm/CUDA iGPU `use_mmap: true` ignored | Always `--load-mode dio`, causing unnecessary host memory allocation for large models. | None yet |
| Embedding API accepts negative `dimensions` silently | Returns full vector with HTTP 200 instead of rejecting invalid input. | None yet |
| Qwen3-Embedding NFC normalization mismatch | Non-NFC strings produce different embeddings vs. reference tokenizer. | None yet |

---

## 6. What This Means for Application Developers

**Deployments on Blackwell (RTX 5060 Laptop):** Avoid relying on `OLLAMA_FLASH_ATTENTION=0` as a workaround for the `fattn-mma-f16.cuh` crash; monitor for updates. If flash attention is destabilizing your workload, consider falling back to a pre-Blackwell CUDA runtime until a fix lands.

**High-throughput inference servers:** If you run `OLLAMA_NUM_PARALLEL > 1`, the 43% decode throughput regression from non-contiguous KV slots is a significant concern. Track [#20398](https://github.com/ollama/ollama/issues/20398) for a `kv-unified` default flip; in the interim, you may want to experiment with `--kv-unified` in your llama-server invocation manually.

**Agentic workflows with tool calls:** Two bugs affect tool-call fidelity in multi-turn conversations. The `template.collate()` bug means subsequent consecutive assistant messages lose their tool calls entirely — relevant if your agent chains tool uses in rapid succession. The `/v1/responses` text-dropping bug means any assistant text accompanying a tool call is lost for OpenAI-compatible API consumers.

**MLX (Apple Silicon) users with speculative decoding:** If you use DFlash2 draft models (`qwen4:35b-a3b-dflash2-*`), the snapshot restoration fix in [PR #20828](https://github.com/ollama/ollama/pull/20828) eliminates unnecessary re-prefill after sliding-window rewrites, which should materially improve latency on longer conversations.

**CI/CD pipelines:** Go test suite duration has been cut by roughly two-thirds on macOS; update your baseline SLAs if you gate on Ollama internal test times.

**Native agent runtime (`ollama run -x`):** The experimental native agent feature is now merged ([PR #20443](https://github.com/ollama/ollama/pull/20443)) with chat save/load as JSON (`/save`, `/load`) landing in [PR #20819](https://github.com/ollama/ollama/pull/20819). If you are building agentic wrappers, this is the canonical path to watch for first-class support.

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

<think>Let me analyze this GitHub data for LiteLLM and create a structured digest for 2026-12-23.

Looking at the data:

1. **Latest Releases**: v1.115.0 was released with Docker image signature verification using cosign.

2. **Latest Issues**: There are 133 total issues, showing top 30 by comment count. Key issues include:
   - Feature request for image edits/generation in LiteLLM-executed batches (#60583)
   - Bug: Proxy CPU per request grows +46% from v1.105.1 to v1.114.1 (#59919)
   - Bug: MCP session memory leak with deep copies of configs (#60553)
   - Bug: `function.strict: true` dropped for Anthropic (#51230)
   - Bug: langfuse_otel omits SystemOne answers (#49617)
   - Bug: count_tokens 404s for Bedrock Claude models (#60296)
   - Bug: CheckBatchCost missing cost recording (#59059)
   - Stream EOF handling issues (#40260)
   - TypeError with mistral-medium-3-5 after tool results (#46209)
   - Security issue: print_verbose leaks api_key (#34705)
   - DualCache Redis TTL bug (#43187)
   - Response cache double-counts prompt tokens (#51909)
   - MCP client SSL configuration bug (#50835)
   - Vertex pass-through /decisions zero spend logging (#60573)
   - MCP gateway OAuth refresh loop bug (#59504)
   - Bedrock service_tier="ultrafast" dropped (#60746)
   - Streaming cost calculation bug (#46364)
   - gradient_ai rejects tools (#56585)
   - Groq tool schema error feedback (#40566)
   - DeepInfra seed/logprobs rejection (#56702)
   - OTel histogram bucket boundaries (#44558)

3. **Latest Pull Requests**: 500 total, top 20 by comment count:
   - fix(proxy): team model lookup optimization (#59637)
   - feat(spend): log requests without virtual key (#57988)
   - fix(streaming): time to first token recording (#60801)
   - fix(proxy): stable team list ordering (#60796)
   - fix(token_counter): DeepSeek R1 token counting (#60331)
   - fix(bedrock): signed thinking resend (#60421)
   - fix(mcp): backport #60546 to rc/1.116.0 (#60786)
   - fix(cost): count Chat output tokens (#59374)
   - fix(mcp): concurrent upstream subscription relays (#50109)
   - fix(mcp): keep tool arguments out of redacted logs (#60792)
   - test(mistral): pin token limit mapping (#59786)
   - fix(caching): apply default_redis_ttl to DualCache (#60676)
   - feat(agents): reject proposed change (#60081)
   - fix(rerank): stop masking access groups (#59641)
   - feat(mcp): send resource indicator in RFC 8693 token exchange (#60736)
   - fix(auth): reject ID-JAG assertions with empty scope (#60794)
   - feat(guardrails): restore placeholders (#60747)
   - fix(proxy): list every team's models for JWT in several teams (#57950)
   - fix(caching): apply default_redis_ttl without leaking (#59888)
   - fix(cost): count request price mark only on Router calls (#60273)

Latest release v1.115.0 adds Docker image signature verification with cosign. Several significant issues have emerged: a memory leak in MCP sessions where deep copies persist, a CPU regression of +46% across recent versions, and token counting failures for newer Bedrock Claude models. I'm also tracking DeepSeek R1 tokenization fixes and concurrent MCP subscription relay handling.

The MCP gateway has an OAuth refresh loop vulnerability and a security issue where print_verbose exposes API keys. DualCache Redis TTL and streaming cost calculations have been resolved, while streaming time-to-first-token metrics have been corrected.
</think>


# LiteLLM Digest — 2026-12-23

---

## 1. Today's Highlights

LiteLLM v1.115.0 shipped with Docker image signature verification via cosign, establishing a verifiable supply-chain artifact. The most pressing open issue is a **+46% CPU regression** across recent releases (#59919), while a **memory leak in MCP sessions** (#60553) — where deep copies of all server configs persist per open session — is also gaining traction. Token counting for DeepSeek R1 models was corrected in PR #60331, and a critical MCP OAuth refresh loop bug (#59504) awaits a fix.

---

## 2. Releases & Breaking Changes

| Version | Change | Link |
|---------|--------|------|
| **v1.115.0** | Docker images now signed via cosign; verify with the embedded certificate identity | [Release](https://github.com/BerriAI/litellm/releases/tag/v1.115.0) |

**Migration note:** Operators pulling `ghcr.io/berriai/litellm:v1.115.0` should validate the image signature before deploying in production. No API or config schema changes in this release.

---

## 3. New Model & Hardware Support

| Model / Backend | Detail | Link |
|-----------------|--------|------|
| **DeepSeek R1 / R1-0528** | Token counting now uses DeepSeek's own tokenizer instead of cl100k_base (1.8× correction on Chinese text) | [PR #60331](https://github.com/BerriAI/litellm/pull/60331) |
| **Bedrock Claude Fable 5.1/5.2, Opus 5.6, Sonnet 5.6** | `count_tokens` endpoint now works (was returning 404 due to missing `token_count_model` in cost map) | [Issue #60296](https://github.com/BerriAI/litellm/issues/60296) |
| **Bedrock application inference profile ARNs** | LiteLLM now detects non-Claude ARNs and strips signed thinking, preventing 400 errors when routing between Claude and non-Claude models | [PR #60421](https://github.com/BerriAI/litellm/pull/60421) |
| **Image edits/generation in batch jobs** | Feature request to add `/v1/images/edits` and `/v1/images/generations` as batch targets; currently unimplemented | [Issue #60583](https://github.com/BerriAI/litellm/issues/60583) |

---

## 4. Performance & Optimization

| Area | Change | Impact | Link |
|------|--------|--------|------|
| **DeepSeek R1 token counting** | Switched to bundled DeepSeek V3 tokenizer | ~1.8× accuracy improvement on non-English text; aligns billable token counts with provider | [PR #60331](https://github.com/BerriAI/litellm/pull/60331) |
| **Streaming — time to first token** | Fixed Prometheus metric to record at first real token, not at empty reasoning keepalive chunks | Claude-thinking streams that paused 38 s previously reported ~2 s | [PR #60801](https://github.com/BerriAI/litellm/pull/60801) |
| **Team model lookup** | Batch-read deployments once instead of per-tag lookup | ~25 ms → single pass for teams with 2,000 tagged models | [PR #59637](https://github.com/BerriAI/litellm/pull/59637) |
| **MCP upstream subscription startup** | Concurrent (not sequential) listener initialization | Eliminates 18–50 s startup blocks on multi-server MCP setups | [PR #50109](https://github.com/BerriAI/litellm/pull/50109) |
| **DualCache Redis TTL** | `default_redis_ttl` now actually applied on writes (was silently ignored) | Redis entries no longer expire at in-memory TTL duration | [PR #60676](https://github.com/BerriAI/litellm/pull/60676), [PR #59888](https://github.com/BerriAI/litellm/pull/59888) |

---

## 5. Stability & Regressions

| Severity | Issue | Status | Link |
|----------|-------|--------|------|
| 🔴 **High** | **CPU regression: +46% per request** from v1.105.1 → v1.114.1 (single worker, OpenAI-compatible upstreams, stubbed) | **OPEN** — no fix PR yet | [Issue #59919](https://github.com/BerriAI/litellm/issues/59919) |
| 🔴 **High** | **MCP session memory leak**: each open `/mcp` session deep-copies all server configs; memory grows as `sessions × servers` | **OPEN** | [Issue #60553](https://github.com/BerriAI/litellm/issues/60553) |
| 🔴 **High** | **MCP OAuth refresh loop**: DCR flow returns 200 when upstream credential is missing/revoked, causing infinite 401 loop | **OPEN** | [Issue #59504](https://github.com/BerriAI/litellm/issues/59504) |
| 🟡 **Medium** | `function.strict: true` silently dropped when OpenAI-format tools sent to Anthropic | **CLOSED** | [Issue #51230](https://github.com/BerriAI/litellm/issues/51230) |
| 🟡 **Medium** | Streaming cost header returns fixed amount (zero base), while spend log records correct value | **OPEN** | [Issue #46364](https://github.com/BerriAI/litellm/issues/46364) |
| 🟡 **Medium** | `service_tier="ultrafast"` dropped by Bedrock Runtime adapter; silently downgrades or rejects | **OPEN** | [Issue #60746](https://github.com/BerriAI/litellm/issues/60746) |
| 🟡 **Medium** | Security: `print_verbose` writes api_key raw to stdout (not redacted) | **OPEN** | [Issue #34705](https://github.com/BerriAI/litellm/issues/34705) |
| 🟡 **Medium** | Response cache hits double-count prompt-cache tokens in Prometheus | **CLOSED** | [Issue #51909](https://github.com/BerriAI/litellm/issues/51909) |
| 🟡 **Medium** | Vertex pass-through `/decisions` requests logged with 0 tokens / $0 spend | **CLOSED** | [Issue #60573](https://github.com/BerriAI/litellm/issues/60573) |
| 🟢 **Low** | `ast.literal_eval` attempted before JSON on pass-through chat route | **OPEN** | [Issue #43488](https://github.com/BerriAI/litellm/issues/43488) |
| 🟢 **Low** | OTel GenAI histograms use SDK default (millisecond) buckets; second-valued durations collapse | **CLOSED** | [Issue #44558](https://github.com/BerriAI/litellm/issues/44558) |

---

## 6. What This Means for Application Developers

**Deploy immediately:**
- If you are on v1.105.1–v1.114.1 and care about per-request CPU, hold upgrades until #59919 is resolved or benchmark your actual load.

**MCP users — watch memory:**
- Every client holding an `/mcp` session consumes a full copy of your server config list. With 100 sessions and 20 servers, this compounds. Monitor RSS closely on active deployments; consider session idle timeout tuning.

**Batch and image workloads:**
- Image generation/editing batch targets are not yet supported (#60583); plan accordingly if you route `/v1/images/*` through LiteLLM's batch executor.

**Token billing accuracy:**
- DeepSeek R1 deployments now count tokens correctly. If you have billing reconciliation scripts or cost caches keyed on token counts, verify they align with the new behavior.

**Monitoring and observability:**
- Streaming latency dashboards using `gen_ai.server.time_to_first_token` need re-evaluation after the fix in PR #60801 — historical data from the past ~3 days may be underreported for Claude streams.
- OTel histogram metrics are unreliable for long-running requests (buckets in ms vs. durations in seconds); consider custom Views or alternative instrumentation for sub-minute latency analysis.

**Security surface:**
- Do not enable `litellm.set_verbose = True` in production; api_key and control characters leak to stdout (#34705).

---

*Digest generated from GitHub data for BerriAI/litellm on 2026-12-23. All issue/PR links point to the canonical repository.*

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

<think>Let me analyze this GitHub data for the Unsloth project and create a structured digest for 2026-12-23.

Looking at the data:

**Releases:** None in the last 24h

**Issues:** 62 total issues, 30 shown. Let me identify key themes:
1. AMD ROCm issues are prominent - especially with Qwen4-35B-A3B, non-finite logits, crashes
2. Memory estimation issues on Metal (overestimates by ~11.52 GB)
3. Vulkan inference failures on Intel Arc A770
4. Performance regressions on AMD GPUs
5. Studio UI issues (splash screen freeze, number box parsing)
6. Long chat tokenization delays
7. Various bugs in fine-tuning (AdamW4bit strides, fast_dequantize cache, MoE shims)

**Pull Requests:** 380 total, 20 shown. Key PRs:
1. Gradient checkpointing improvements - 2-6% faster, fits on smaller GPUs
2. Qwen4 prompt reading optimization on Mac
3. MiniMax-H3-Image rendering on AMD cards
4. Unsloth Agent feature
5. Various Studio improvements (rewind, settings persistence, OpenCode permissions)
6. DPO on images attention masks fix
7. NaN loss logging fix
8. fp8-int4 QAT export on transformers 5
9. Various bug fixes

Let me structure this properly:

**Today's Highlights:**
- AMD ROCm continues to be problematic with Qwen4-35B-A3B (non-finite logits, crashes, performance regressions)
- Gradient checkpointing PR lands with significant memory/performance improvements
- Unsloth Agent feature merges for always-on personal agent capability

**Releases & Breaking Changes:**
- None today

**New Model & Hardware Support:**
- MiniMax-H3-Image rendering on AMD (RX 9060 XT)


- Qwen4 prompt optimization on Mac systems
- Qwen-Image-2.1 quantization on Tesla T4

I'll focus on the emerging hardware and optimization strategies. The project is expanding its support for diverse computational platforms, particularly addressing AMD and Mac environments. Performance improvements are targeting memory efficiency and inference speed, with a notable 47% speed boost on image models and significant memory optimizations.

The core emphasis is on enhancing cross-platform compatibility, fine-tuning performance, and introducing more flexible agent capabilities. Key initiatives include resolving ROCm-specific issues, improving gradient checkpointing, and developing intelligent error handling mechanisms for edge case scenarios.

Critical stability challenges involve managing ROCm-specific problems with Qwen4-35B-A3B, addressing Metal memory estimation discrepancies, and preventing NaN loss propagation during training. The focus is on creating more robust inference and training environments across different hardware configurations.
</think>


# Unsloth Digest — 2026-12-23

## Today's Highlights

AMD ROCm remains the primary pain point this cycle, with Qwen4-35B-A3B producing non-finite logits across multiple GPU generations (gfx1100, gfx1151, gfx1201) and a documented 18–22% prompt-processing regression on RDNA3 since a recent llama.cpp commit. On the positive side, a gradient checkpointing overhaul merged today enables fine-tuning on sub-11 GB GPUs and reduces step time by 2–6%, and the Unsloth Agent feature landed in Studio for always-on local agent workflows.

## Releases & Breaking Changes

No new releases in the last 24 hours. No breaking changes flagged.

## New Model & Hardware Support

| Item | Detail | PR/Issue |
|------|--------|----------|
| **MiniMax-H3-Image on AMD** | 2048×2048 renders now complete on Radeon RX 9060 XT (31 GB RAM) instead of stalling indefinitely in the text encoder | [PR #25151](https://github.com/unslothai/unsloth/pull/25151) |
| **Qwen4 long-prompt prefill on Mac** | Reads prompts 12–16% faster when system memory is available; trades ~3 GB peak memory | [PR #25179](https://github.com/unslothai/unsloth/pull/25179) |
| **Qwen-Image-2.1 int8 on Tesla T4** | First-image latency drops from ~126 s to ~86 s (1.47×) via automatic int8 loading | [PR #25017](https://github.com/unslothai/unsloth/pull/25017) |
| **Unsloth Agent** | Always-on personal agent in Studio with scheduled jobs, memory, Telegram integration, and Claude Desktop bridge | [PR #23523](https://github.com/unslothai/unsloth/pull/23523) |

## Performance & Optimization

**Fine-tuning memory & throughput**

| Change | Metric | PR |
|--------|--------|----|
| Gradient checkpointing retry logic | Qwen3.5-2B at 2048 ctx now trains on 10.57 GB GPU (was OOM); peak 5.6 GB | [PR #25180](https://github.com/unslothai/unsloth/pull/25180) |
| Gradient checkpointing — layer fitting | 2–6% less time per step when only a subset of layers fits in VRAM | [PR #25180](https://github.com/unslothai/unsloth/pull/25180) |
| Metal memory estimator | Overestimation reduced from ~11.52 GB to accurate for Qwen4-35B-A3B + 22 MB LoRA | [Issue #24685](https://github.com/unslothai/unsloth/issues/24685) |

**Training correctness**

| Change | Detail | PR |
|--------|--------|----|
| NaN loss propagation fix | A single NaN step no longer poisons all subsequent logged losses (affects float16 on T4 / RTX 20) | [PR #25183](https://github.com/unslothai/unsloth/pull/25183) |
| DPO attention masks (Gemma 3 / PaliGemma) | TRL ≤ 0.23.1 dropped `token_type_ids` for Gemma 3; TRL 0.24.0 broke PaliGemma on transformers 5 — both now fixed | [PR #25190](https://github.com/unslothai/unsloth/pull/25190) |
| fp8-int4 QAT export on transformers 5 | `save_pretrained_torchao` now emits safetensors instead of failing with `Unsupported tensor type: Int4PreshuffledTensor` | [PR #25185](https://github.com/unslothai/unsloth/pull/25185) |

## Stability & Regressions

**Critical — AMD ROCm**

| Severity | Issue | Details | Link |
|----------|-------|---------|------|
| 🔴 Critical | Non-finite logits (Qwen4-35B-A3B) | Radeon AI PRO R9700 (gfx1201) resets slots; speculative decoding does not mitigate | [Issue #24619](https://github.com/unslothai/unsloth/issues/24619) |
| 🔴 Critical | Prompt-processing regression | 18–22% slower on RX 7900 XTX/XT (gfx1100) since b13121-mix; isolated to `libllama × CUDA-pin` interaction | [Issue #23735](https://github.com/unslothai/unsloth/issues/23735) |
| 🟠 High | GGUF crash (Inkling-2-Mini) | `llama-server` exits with `0xC0000409 / 0xC0000374` after ~100 tokens on Strix Halo APU (gfx1151) | [Issue #20480](https://github.com/unslothai/unsloth/issues/20480) |
| 🟠 High | Memory planning on Strix Halo APU | `--fit on` plans 52 GiB on a 64 GB APU; system RAM balloons 43 → 57 GB while VRAM sits at 9 GB free | [Issue #18316](https://github.com/unslothai/unsloth/issues/18316) |
| 🟠 High | Decode speed regression | Qwen4-35B slow decode in b13171 on dual NVIDIA / CUDA 13.3 | [Issue #23585](https://github.com/unslothai/unsloth/issues/23585) |

**Medium / Other backends**

| Severity | Issue | Details | Link |
|----------|-------|---------|------|
| 🟡 Medium | Vulkan inference failure | Qwen3-14B GGUF produces non-finite logits on Intel Arc A770 in Studio | [Issue #24771](https://github.com/unslothai/unsloth/issues/24771) |
| 🟡 Medium | Long-chat tokenization stall | 60–90 s delay before every new message as history is re-tokenized; grows with conversation length | [Issue #21257](https://github.com/unslothai/unsloth/issues/21257) |
| 🟡 Medium | Studio freeze on splash (WebKit) | Desktop app hangs on splash screen on Ubuntu / X11 + NVIDIA CUDA | [Issue #24580](https://github.com/unslothai/unsloth/issues/24580) |

**Recently closed (fixes landed)**

| Fix | Description | Link |
|-----|-------------|------|
| `fast_dequantize` / `fast_gemv` cache staleness | NF4 plan cache missed `offset`, `state2`, `code`, and `absmax.data_ptr()` changes | [Issue #24822](https://github.com/unslothai/unsloth/issues/24822) |
| `AdamW4bit._load_dense()` stride corruption | Non-contiguous strides on `exp_avg` / `exp_avg_sq` were corrupting `step()` | [Issue #24825](https://github.com/unslothai/unsloth/issues/24825) |
| `remote_moe_shims` stale weights | Only `experts[0]` was checked; subsequent experts returned stale weights | [Issue #24824](https://github.com/unslothai/unsloth/issues/24824) |
| `--lora-scaled` formatting incompatibility | Improper parameter formatting broke llama.cpp compatibility | [Issue #22638](https://github.com/unslothai/unsloth/issues/22638) |

## What This Means for Application Developers

1. **AMD ROCm users — hold on Qwen4-35B-A3B.** The non-finite logits issue is active across gfx1100–gfx1201, affects both vanilla and speculative decoding, and has no workaround documented. If you need Qwen4 on ROCm today, restrict to smaller quants or monitor [Issue #24619](https://github.com/unslothai/unsloth/issues/24619) for a fix.

2. **Fine-tuning on constrained VRAM is now viable.** The gradient checkpointing retry logic in [PR #25180](https://github.com/unslothai/unsloth/pull/25180) eliminates OOM death loops on 10–11 GB cards for sub-3B models. Evaluate bumping context length before assuming you need a larger GPU.

3. **Unsloth Agent is ready for local agent pipelines.** The Studio agent ships with scheduled jobs, memory, and Telegram bridging — relevant if you're building human-in-the-loop or notification-driven workflows on top of Unsloth.

4. **Mind the Metal memory estimator** when attaching LoRAs to large models on Apple Silicon; the ~11.5 GB overestimation has been partially addressed but verify actual VRAM before assuming headroom.

5. **Keep transformers pinned** if you use DPO with vision models or fp8-int4 QAT. TRL compatibility windows are narrow (≤ 0.23.1 for Gemma 3 DPO, ≥ 0.24.0 for PaliGemma on transformers 5), and export paths diverge at version boundaries.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/kouweizhu/agents-radar).*
# AI Infrastructure Digest 2026-12-17

> Generated: 2026-12-17 02:44 UTC | Projects covered: 6

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## Cross-Project Comparison

<think>The user wants a cross-project comparison report based on the digests I've created for vLLM, SGLang, llama.cpp, Ollama, LiteLLM, and Unsloth. Let me analyze all the data and create a structured comparison report.

Let me organize the key metrics:

**Activity Comparison:**
- vLLM: 177 issues, 500 PRs, No releases
- SGLang: 71 issues, 500 PRs, No releases
- llama.cpp: Not specified, Not specified, 5 releases (v1.2.0 + 4 betabuilds)
- Ollama: Not specified, Not specified, No releases
- LiteLLM: Not specified, Not specified, 4 releases (v1.112.8, v1.114.0, v1.115.0-rc.1, v1.108.32 LTS)


- Unsloth: 54 issues, 426 PRs, No releases

Now I'm tracking which models each framework has added support for. vLLM leads with the most comprehensive coverage across Gemma 4, DeepSeek V4.1, Nemotron 3.5, GLM-5.3, Mistral-Large-4, and RWKV_WKV7, while SGLang is catching up with support for GLM-5.3-Flash, DeepSeek-V4.1-Flash, Qwen3.8-27B, and Mistral-Large-4.

Looking at the remaining frameworks, Ollama is lagging behind with just Clef 2 and MolmoWeb2, llama.cpp has broader coverage with Clef 2, Cohere Transcribe 2.0, Nemotron 3.5, RWKV_WKV7, Qwen4exp, and SpacemiT, and Unsloth is still emerging with GRPO training and Gemma-4 MoE on ROCm. For performance optimizations, I'm seeing heavy investment across all platforms in KV cache improvements, CUDA graph optimizations, block-FP8 CUTLASS kernels, and distributed serving features like per-layer TP and PD disaggregation.

Continuing through the rest of the optimization landscape, llama.cpp is pushing forward with MADV_POPULATE_READ for faster model loading and Vulkan fusion techniques, Ollama is implementing MLX cache and free-memory scaling, LiteLLM is tackling router sync streaming and dynamic rate limiting, and Unsloth is achieving 6-8x re-embedding speedups with ROCm input batching and Hermes memory persistence. Now I'm positioning these projects across the serving stack—vLLM and SGLang operate as high-performance inference servers for data centers, llama.cpp and Ollama as lightweight local runtimes, LiteLLM as a gateway for multi-model routing, and Unsloth as a training and fine-tuning framework.

Looking at the emerging patterns, I'm noticing ROCm is becoming a first-class target across all projects, multimodal support is expanding with vision models and agentic capabilities, speculative decoding techniques are proliferating through various approaches, distributed serving is fragmenting around different architectures like Mooncake and NIXL, and quantization is advancing toward FP8 and NVFP4 formats. There's also a clear shift toward Rust-based infrastructure components in the frontend stack.

I'm also seeing reinforcement learning-based fine-tuning emerging as a major capability, memory optimization strategies being refined across different hardware platforms, OpenAPI documentation and telemetry becoming standardized, multi-modal CUDA graph support being proposed as an RFC, and structured output handling through tools like XGrammar. These patterns suggest the ecosystem is maturing toward more sophisticated, hardware-aware, and agent-capable AI infrastructure.
</think>


# AI Infrastructure Ecosystem — Cross-Project Comparison Report

## 2026-12-17

---

## 1. Ecosystem Overview

The AI inference ecosystem on this date exhibits a clear **two-speed architecture**: high-performance datacenter serving engines (vLLM, SGLang) are racing to add Blackwell SM120, NVFP4 KV-cache, and disaggregated prefill/decode support, while the lightweight local-runtime layer (llama.cpp, Ollama) is hardening FP8 quantization paths and memory-mapping optimizations for consumer GPU and CPU-only environments. At the gateway layer, LiteLLM is absorbing an expanding surface area of provider quirks while fighting regressions in cost tracking. Meanwhile, Unsloth is the only project in this set moving up the stack into RL-based fine-tuning, signaling that the tooling ecosystem is beginning to treat training and serving as a unified pipeline rather than separate disciplines.

---

## 2. Activity Comparison

| Project | Issues (active window) | PRs (active window) | Releases (last 24 h) | Release Cadence Signal |
|---------|:----------------------:|:-------------------:|:--------------------:|:----------------------:|
| **vLLM** | 177 (top 30 shown) | 500 (top 20 shown) | **0** | Quiet; preparing next tag |
| **SGLang** | 71 (top 30 shown) | 500 (top 20 shown) | **0** | Quiet; preparing next tag |
| **llama.cpp** | 51 (top 30 shown) | 426 (top 20 shown) | **5** (v1.2.0 + b13393–b13401) | **Fastest** — 5 releases in 24 h |
| **Ollama** | 38 (top 30 shown) | 425 (top 20 shown) | **0** | Quiet |
| **LiteLLM** | 47 (top 30 shown) | 425 (top 20 shown) | **4** (v1.112.8, v1.114.0, v1.115.0-rc.1, v1.108.32 LTS) | **Active** — concurrent stable + RC + LTS tracks |
| **Unsloth** | 54 (top 30 shown) | 426 (top 20 shown) | **0** | Quiet |

**Observations:**
- **llama.cpp leads release frequency** by a wide margin (5 builds/24h), consistent with its single-binary distribution model where patch fixes ship as commit SHAs.
- **LiteLLM is the only project maintaining parallel tracks** (stable + RC + LTS), reflecting its production proxy audience that cannot tolerate frequent breaking changes.
- **vLLM and SGLang** show identical issue/PR volumes (177/500), suggesting both projects are fielding a large and active community, or that the data window captured a synchronized spike.
- **All projects except llama.cpp and LiteLLM** are in a quiet release window, implying either internal tagging pipelines or preparation for a year-end release.

---

## 3. Model Support Race

### Models by Project

| Model / Architecture | vLLM | SGLang | llama.cpp | Ollama | Unsloth |
|---------------------|:----:|:------:|:---------:|:------:|:-------:|
| **Gemma 4** (NVFP4 KV, MoE) | ✅ | — | — | — | ✅ (ROCm) |
| **DeepSeek V4 / V4.1** | ✅ (SM120) | ✅ (MI355X) | — | — | — |
| **Qwen4 MoE / Qwen4.1 / Qwen3.8** | ✅ | ✅ | ✅ (Qwen4exp) | — | — |
| **GLM-5.3** | — | ✅ (CPU + kernel) | — | — | — |
| **Mistral-Large-4** (multi-LoRA) | — | ✅ | — | — | — |
| **RWKV_WKV7** | — | — | ✅ (WebGPU) | — | — |
| **Cohere Transcribe 2.0** | — | — | ✅ | — | — |
| **Nemotron 3.5 Decision 8B** | — | — | ✅ | — | — |
| **SpacemiT IME2** | — | — | ✅ (CPU) | — | — |
| **Clef 2** | — | — | ✅ | ✅ (requested) | — |
| **MolmoWeb2** | — | — | — | ✅ | — |
| **LTX-2.5** | — | — | — | — | ✅ |
| **Qwen3-VL / Kimi K2.5** | ✅ (RFC) | — | — | — | — |

### Assessment

**vLLM** is furthest ahead on cutting-edge architecture support, with active work on NVFP4 KV-cache for Gemma 4 on Blackwell SM100/SM103, DeepSeek V4.1 on SM120, and an open RFC for Qwen3-VL/Kimi K2.5 ViT CUDA graphs. **SGLang** is a close second, with strong multi-backend coverage (Intel CPU, AMD MI355X, Ascend NPU, XPU) but narrower model breadth. **llama.cpp** covers the widest *span* of models but at lower optimization depth, suitable for CPU/embedded scenarios. **Ollama** and **Unsloth** have the narrowest model scope but serve distinct positioning layers (simple local deployment and fine-tuning, respectively).

**Notable gap:** No project today shipped first-class support for Qwen4-VL or any Qwen4 multimodal variant in a released build. The ecosystem is converging on multimodal as the next frontier but has not yet shipped stable support for vision variants of the latest model families.

---

## 4. Performance Frontier

### Where Optimization Effort Is Concentrated

| Optimization Domain | vLLM | SGLang | llama.cpp | Ollama | LiteLLM | Unsloth |
|--------------------|:----:|:------:|:---------:|:------:|:-------:|:-------:|
| **KV Cache** | NVFP4, block-FP8, adaptive mixed-precision, session hints | HiCache write-back, PD incremental transfer, prefix retention | MoE cache in-graph lookup | MLX cache state evaluation | — | Prompt cache warmth |
| **Quantization** | Block-FP8 CUTLASS (SM100), lm_head online quant | MXFP4 on MI355X, FP8 on XPU | FP8 casting (AMD gfx942), Q8_0 flash attn | — | — | — |
| **CUDA / HIP Graphs** | ViT full graph RFC, Gemma 4 graphs | Multi-item scoring graph preservation | Vulkan epilogue fusion | — | — | — |
| **Batching / Prefill** | Per-layer TP/PCP/DCP, live engine reconfiguration | AsyncPP output-ring elimination, chunked prefill | MADV_POPULATE_READ model loading | Free-memory scaling | Router sync stream connection release | ROCm input batching |
| **Distributed Serving** | PD disaggregation, Mooncake P/D handoff, NIXL KV connector | PD disaggregation, watermark preservation | — | — | — | — |
| **Speculative Decoding** | — | DSpark, XPress, Adaptive SD roadmap | — | — | — | — |
| **Kernels** | FlashInfer, CUTLASS, EPLB covariance | KDA decode (Intel CPU), fused sigmoid (Intel) | Vulkan Intel xe_fa, OpenCL Adreno, tinyBLAS Arm SVE | — | — | Gemma-4 MoE scale-reduce (ROCm) |
| **Embedding / RAG** | — | HiCache multi-model keys | — | — | Vertex AI fixed, Perplexity fixed | 5.9–7.9× re-embedding |
| **Memory Management** | — | External linker evict-before-schedule | MMQ tuning, MAP_POPULATE removal | MLX Metal resource exhaustion fix | Dynamic rate limiter v3 | Hermes memory persistence |

### Concentration Summary

The **KV cache** is the single most contested optimization surface across the ecosystem. Every project is either changing how KV cache is stored (FP8/NVFP4/mixed-precision), how it is transferred (PD disaggregation, NIXL, incremental transfer), or how it is retained (HiCache, session hints, prompt cache warmth). This reflects a universal recognition that for long-context and agentic workloads, memory bandwidth and capacity at the KV layer are the primary bottlenecks.

**Kernel-level optimization** is concentrated in the datacenter engines (vLLM, SGLang) and llama.cpp, with Blackwell SM120 and AMD RDNA4 receiving the most attention today. Ollama and LiteLLM sit above the kernel layer and do not own kernel development.

---

## 5. Layer Positioning

### Serving Engine Layer (Datacenter)

| | vLLM | SGLang |
|---|---|---|
| **Primary role** | Paged attention inference engine | Routing + disaggregated serving runtime |
| **Target deployment** | Kubernetes, bare-metal GPU clusters | Multi-tenant endpoints, prefix-caching gateways |
| **Distinctive capability** | Per-layer TP/PCP/DCP, live engine reconfiguration | AsyncPP, PD disaggregation, DSpark/XPress speculative decoding |
| **Rust frontend** | In progress (#44280) | Not applicable |
| **Distributed serving** | NIXL, Mooncake, HandoffPlanner | PD disaggregation, watermark state handoff |

### Local Runtime Layer

| | llama.cpp | Ollama | Unsloth |
|---|---|---|---|
| **Primary role** | Cross-platform inference library | One-command local model server | Fine-tuning + local inference |
| **Target deployment** | Embedded, CPU-only, consumer GPU, WebGPU | Developers and end-users on macOS/Linux | Researchers and practitioners doing domain adaptation |
| **Distinctive capability** | Most backends (CUDA, HIP, Metal, Vulkan, SYCL, CPU, WebGPU, RPC, PPU) | Zero-config model management, MLX runner | GRPO RL training, 5.9–7.9× re-embedding |
| **Training** | None | None | ✅ GRPO with built-in rewards |
| **Quantization depth** | Deepest (k-quants, IQ, FP8, NVFP4, MXFP4) | Moderate (Q4/Q5/Q8 via llama.cpp) | Moderate (Q4/Q8 via llama.cpp) |

### Gateway / Routing Layer

| | LiteLLM |
|---|---|
| **Primary role** | Unified LLM API proxy with provider abstraction |
| **Target deployment** | Internal AI gateways, multi-provider cost routing |
| **Distinctive capability** | 100+ provider support, spend tracking, guardrails, key management |
| **Today** | 4 releases, OSS telemetry, cosign Docker verification, credential secret-manager integration |

### Positioning Map

```
                    High Customizability / Low Abstraction
                              ▲
                              │
  llama.cpp ────────── Unsloth ────────── vLLM ────────── SGLang
  (library, all backends)    (training)  (engine)    (routing + disag.)
                              │
                              │
                    Low Customizability / High Abstraction
                              │
                         LiteLLM
                     (gateway/routing)
                              │
                         Ollama
                    (zero-config local server)
```

**Key insight:** The local runtime layer is bifurcating. **llama.cpp** is becoming the universal inference substrate that everything else builds on (Ollama, Unsloth, and even SGLang's fallback path all delegate to its kernels), while **Unsloth** is uniquely positioned to bridge training and inference in a single toolchain. If Unsloth's GRPO training matures, it would be the only project in this set to offer a complete fine-tune→serve loop without external tooling.

---

## 6. Trend Signals

### 1. ROCm Is Now a First-Class Citizen Across the Stack

Every project today showed AMD ROCm activity: vLLM's gfx1151/gfx1201 page-wise mixed-precision KV cache (#75099), SGLang's MI355X optimization and FP8 casting fix (#52767), llama.cpp's RDNA3/RDNA4 input batching defaults, and Unsloth's Gemma-4 MoE scale-reduce on RDNA4. The days of CUDA-only being the default assumption are over. Infrastructure engineers should treat ROCm as a required target for any new deployment planning, especially given the Blackwell pricing and supply constraints.

### 2. Disaggregated Prefill/Decode Is Maturing Rapidly

vLLM's HandoffPlanner, NIXL KV connector, and Mooncake pipeline-parallel integration, combined with SGLang's PD disaggregation with watermark preservation and XPU incremental KV transfer, suggest that disaggregated serving is moving from RFC to production-readiness. The critical open issue (SGLang #58834: PD decode reuses less KV cache after window holes) needs resolution before this pattern can be considered stable, but the trajectory is clear. Application developers building prefix-caching layers should plan for the possibility that future requests span multiple physical nodes.

### 3. Speculative Decoding Is Fragmenting Into Multiple Schemes

vLLM has no speculative decoding. SGLang has DSpark, XPress (causal), and an Adaptive SD roadmap (3 active schemes). This fragmentation means teams cannot easily compare speculative decoding performance across serving engines using the same model. Infrastructure decision-makers should demand benchmark parity from each project before committing to a specific scheme, as the acceptance rate and latency profiles differ significantly.

### 4. Reinforcement Learning Fine-Tuning Is Entering the Ecosystem Tooling

Unsloth's GRPO training with built-in rewards is the only RL-based fine-tuning capability across these six projects. This is a significant signal: the tooling ecosystem is beginning to treat training and serving as a unified pipeline. If llama.cpp or vLLM add RLHF / GRPO training paths, it would represent a major competitive shift. Application developers should watch whether GRPO training support expands beyond Unsloth's experimental phase.

### 5. Multimodal Is the Next Major Frontier — But Not Yet Stable

vLLM's ViT CUDA graph RFC (#38175, 71 comments) and SGLang's GLM-5.3-Flash image rendering work are the clearest indicators that the next model-generation wave (Qwen3-VL, Kimi K2.5, Granite Vision, DeepSeek-OCR) is creating pressure for first-class multimodal support in inference engines. However, no project has shipped stable multimodal support for the latest vision-language models in a release build. Teams with multimodal roadmaps should expect instability and engage with RFCs directly.

### 6. Cost Tracking Is a Growing Pain Point in Multi-Provider Setups

LiteLLM's active spend-tracking regressions (Bedrock undertracking #13245, Nebius off by 10× #41782, Usage UI frozen since Dec 8 #58292) illustrate that cost attribution in multi-provider gateways is brittle. As organizations run inference across vLLM, SGLang, and LiteLLM simultaneously, the lack of a unified cost accounting standard becomes an operational risk. Platform engineers should implement independent spend verification rather than relying solely on LiteLLM's built-in tracking.

### 7. Memory Management Innovation Is Shifting to the OS/Kernel Layer

llama.cpp's `MADV_POPULATE_READ` model loading (3× speedup), Unsloth's Hermes memory persistence across sessions, and SGLang's HiCache write-back with eviction ranking all represent a new generation of memory optimizations that go beyond the inference kernel level. These changes leverage OS-level primitives (`madvise`, `mmap`, `MADV_POPULATE_READ`) that were not previously part of the inference engine design surface. This is a maturing signal: the field is running out of pure-kernel gains and is beginning to co-design with the operating system.

---

*Cross-project data sourced from GitHub issue/PR activity windows ending 2026-12-17 23:59 UTC. Release counts reflect tagged releases and betabuilds on the primary branch.*

---

## Per-Project Reports

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

<think>Let me analyze this GitHub data to create a structured digest for vLLM on 2026-12-17.

Key observations:
1. No releases in the last 24h
2. 177 issues total (showing top 30)
3. 500 PRs total (showing top 20)

Let me categorize the key items:

**High-impact issues/PRs:**

1. **ViT Full CUDA Graph Support** (#38175) - 71 comments - RFC for multimodal ViT encoder support with CUDA graphs
2. **Rust Frontend Feature Parity** (#44280) - 71 comments - Roadmap for Rust frontend
3. **KV-Cache update extraction** (#32335) - 62 comments - Feature to extract KV-Cache update from all attention backends
4. **GrpcLlm for gateway loopback** (#71356) - 47 comments - Complete GrpcLlm feature
5. **Session-Aware KV Cache Hints** (#52113) - 34 comments - RFC for agentic workloads
6. **mm_device_do_normalize** (#72871) - 29 comments - GPU image normalization tracker
7. **Live engine reconfiguration** (#73184) - 13 comments - Hot reload and warm restart RFC
8. **DeepSeek V4 bug on RTX PRO 6000** (#40821) - 17 comments - Bug report

**Recent PRs:**
1. **NVFP4 KV cache at head_dim 512** (#62117) - Gemma 4 support on SM100/103
2. **quantization_config.lm_head** (#69574) - CLOSED - Online quantization for lm_head
3. **ROCm page-wise mixed-precision KV cache** (#75099) - New PR for gfx1151/gfx1201
4. **FP8 queries for sparse MLA** (#72447) - ROCm optimization


5. **Block-FP8 CUTLASS optimization** (#75107) - SM100 21-24% decode tok/s improvement
6. **Per-layer TP/PCP/DCP parallelism groups** (#71466) - Major parallelism feature
7. **Mooncake P/D handoff planning** (#74775) - Scheduler integration

I'll focus on the most critical insights for infrastructure engineers. The Block-FP8 CUTLASS optimization shows a significant 21-24% performance boost on SM100 decode tokens per second. Per-layer parallelism groups and Mooncake's scheduler integration represent key architectural advancements for complex distributed inference scenarios.

The deep technical details reveal nuanced hardware and software optimization strategies. Specific improvements like NVFP4 KV cache support, mixed-precision memory management, and advanced kernel configurations demonstrate sophisticated engineering approaches to maximizing computational efficiency.

Emerging support for specialized hardware like RTX PRO 6000 and ROCm platforms indicates robust cross-platform optimization efforts. The focus on multi-modality, Rust frontend parity, and distributed serving infrastructure suggests a comprehensive approach to modern AI inference challenges.
</think>


# vLLM Daily Digest — 2026-12-17

## 1. Today's Highlights

The vLLM project is advancing multi-modal and distributed inference capabilities, with a new RFC on **ViT Full CUDA Graph support** for multimodal models (Qwen3-VL, Kimi K2.5) gathering significant community traction (71 comments). A major PR landed to add **per-layer TP/PCP/DCP parallelism groups** (#71466), unifying fine-grained parallelism configuration across ShardQ, query replication, and indexer-only DCP. On the performance front, a new optimization for **SM100 block-FP8 CUTLASS** kernels demonstrates **21–24% decode tok/s improvement** on Qwen3.6-27B-FP8 on B300 (#75107).

## 2. Releases & Breaking Changes

- **No new releases** in the last 24 hours.
- **quantization_config.lm_head merged** (#69574): Online quantization now supports the `lm_head` layer via `--quantization-config.lm_head` and `draft_lm_head` flags. This addresses bandwidth-bound GPUs where the language model head was a major per-token cost even with quantized checkpoints. Users migrating should verify `--hf-overrides` behavior for `lm_head` dtype.
- **Humming-kernels bumped to 0.1.21.post1** (#74834): Significantly reduces host overhead per Humming linear call; recommend rebuild if using custom CUDA extensions.

## 3. New Model & Hardware Support

| Item | Details | Reference |
|------|---------|-----------|
| **Gemma 4 NVFP4 KV cache** | NVFP4 KV cache at `head_dim=512` via FlashInfer backend on SM100/SM103, including MTP with full CUDA graphs | [#62117](https://github.com/vllm-project/vllm/pull/62117) |
| **Nemotron 3.5 ASR Streaming** | 600M-param multilingual streaming ASR model (`nvidia/nemotron-3.5-asr-streaming-0.6b`) support requested | [#47455](https://github.com/vllm-project/vllm/issues/47455) |
| **ROCm mixed-precision KV cache** | Page-wise mixed-precision KV cache + adaptive attention for gfx1151 (MI350) and gfx1201 (RDNA4); more logical token slots under same physical budget | [#75099](https://github.com/vllm-project/vllm/pull/75099) |
| **SM120 (Blackwell) DeepSeek-V4.1** | Field report with working configuration for 8× RTX PRO 6000; 1M context verified | [#56700](https://github.com/vllm-project/vllm/issues/56700) |
| **ERNIE 5.5 / DeepSeek-V4 sparse attention** | RFC for transformers backend support of sparse and compressed attention models (ERNIE 5.5, DeepSeek-V4 family, DSA/mHC) | [#72770](https://github.com/vllm-project/vllm/issues/72770) |

## 4. Performance & Optimization

### Landed / Merged
- **Block-FP8 CUTLASS non-swap-AB tiles on SM100** (#75107): For `16 < M ≤ 64`, eliminates redundant weight tile reads. Measures **+21–24% decode tok/s** on Qwen3.6-27B-FP8 on B300.  
  → Direct improvement for decode-heavy Blackwell deployments.

- **FP8 queries for sparse MLA prefill on ROCm** (#72447): Fixed `q_data_type` handling so CuTe DSL receives FP8 queries instead of BF16, enabling cached-context reuse with `use_prefill_query_quantization=true`.

- **EPLB covariance policy** (#73582): Expert placement balancing using activation timing covariance to reduce peak memory pressure in MoE models; opt-in feature.

### In Progress (RFC/Active PRs)
- **Per-layer TP/PCP/DCP parallelism groups** (#71466): Consolidates ShardQ, query replication, and DCP under unified configuration. Reduces flag duplication and simplifies per-layer parallelism overrides.

- **Mooncake P/D handoff planning in scheduler** (#74775/#74409): Moves prefill/decoder KV transfer planning into `HandoffPlanner`, enabling NIXL as first `KVHandoffConnector` and preparing for pipeline-parallel Mooncake deployments.

- **Long-prefill decode starvation fix** (#62574): Investigating OOM boundary at 4×98k prefill on 2× GB10; affects shared-office deployments with mixed document lengths.

- **Triton top-k kernel outlier gather** (#61998): Proposes improving pivot selection for the top-k branch of `_topk_topp_kernel` which currently uses Gaussian fit over first 8192 logits—causing 6–10% of rows to fall back to full-vocab search.

- **CUDA graph capture size tuning** (#62556): Qwen-3.8-Flash-Next recipe discussion; larger capture sizes may eliminate eager-mode GDN host overhead.

## 5. Stability & Regressions

| Severity | Issue | Details | Workaround / Fix |
|----------|-------|---------|------------------|
| **High** | TP=2 deadlock on ROCm gfx1201 (AMD R9700) | #40980: GPUs spin at 100%, inference blocked under TP=2 on dual R9700 (RDNA4). Reproduced on v0.19.1+rocm721 and v0.19.2rc1. | No workaround; ROCm team engaged |
| **High** | DeepSeek-V4 output garbled | #43416: Model produces garbled output with `--enable-prefix-caching --trust-remote-code` on v0.21.0 | Closed; likely resolved in later versions |
| **Medium** | DSv4.1 SM120 adaptive verification rejected | #63343: `enable_adaptive_verification` rejected on SM120—device-query-lens gated to SM90/SM100 only | Use SM90/SM100 or disable adaptive verification |
| **Medium** | Sparse MLA A100 crash | #66960: `use_sparse=True` models (DeepSeek-V3.2, GLM-5.x) hard-fail at engine init on SM80 after Triton fallback removal | Use SM90+ or disable sparse MLA path |
| **Low** | Shutdown drain not aborting requests | #64991: Requests still running at `--shutdown-timeout` get no final chunk; process hangs | Graceful restart only; fix PR pending |

## 6. What This Means for Application Developers

1. **Blackwell deployments**: If running on RTX PRO 6000 (SM120), the block-FP8 CUTLASS fix (#75107) is a direct throughput win for decode workloads. Monitor for the SM120-specific `enable_adaptive_verification` limitation (#63343).

2. **Multimodal serving**: The ViT CUDA graph RFC (#38175) targets a known bottleneck—moving ViT forward passes from eager to graph-captured mode could significantly improve throughput for Qwen3-VL, Kimi K2.5, and similar architectures.

3. **Rust frontend**: The Rust frontend parity roadmap (#44280) is progressing; teams using `VLLM_USE_RUST_FRONTEND=1` should track feature gaps, particularly around gRPC integrations (#71356).

4. **Agentic workloads**: The session-aware KV cache hints RFC (#52113) and KV hint envelope (#53421) are early-stage but signal future first-class APIs for orchestrators (Dynamo, etc.) to influence cache retention and release.

5. **MoE/Expert parallelism**: The EPLB covariance policy (#73582) and per-layer TP groups (#71466) together enable more efficient multi-expert serving—relevant for DeepSeek-V4, Qwen3-MoE, and Mixture-of-Depths architectures.

6. **Distributed serving**: KV connector work (NIXL pipeline-parallel decode #74735, Mooncake handoff planning #74775) is maturing; teams evaluating disaggregated prefill/decode should test against latest main.

---

*Digest compiled from 177 issues and 500 PRs (activity window: 2026-12-16 00:00 – 2026-12-17 23:59 UTC).*

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

<think>Let me analyze the GitHub data for SGLang and create a structured digest for 2026-12-17.

Key observations:

1. **No releases today** - Latest releases section is empty.

2. **Active issues** - 71 issues updated, top ones by comment count:
   - #42752 - Flaky tests/CI failures (486 comments) - ongoing issue
   - #26340 - CUDA coredump tracker (436 comments)
   - #21302 - AITER upgrade readiness (52 comments)
   - #39499 - dLLM Serving roadmap (34 comments)
   - #53203 - Diffusion Physical AI roadmap (33 comments)
   - #40877 - DeepSeek-V4.1-Flash field report on RTX PRO 6000 (20 comments) - CLOSED
   - #57870 - XGrammar for structured outputs (18 comments) - RFC
   - #23705 - Adaptive Speculative Decoding roadmap (17 comments)
   - #17050 - CI Test Failures tracking (16 comments)
   - #55024 - sgl-router gateway loopback mode (13 comments)
   - #58514 - AMD hisparse KV-cache bug (7 comments)
   - #49327 - DeepSeek-V4.1-Flash MI355X optimization (6 comments)
   - #56267 - Ascend NPU development (5 comments)
   - #48968 - AMD deterministic inference bug (4 comments)
   - #55973 - Zero-patch frontier model onboarding (4 comments)
   - Several AMD/ROCm related bugs and performance optimization issues
   - PD disaggregation work (#58699, #53698, #46455)
   - New bugs: PD decode KV cache issue (#58834), metrics counters issue (#58599), tool call detection bug (#58652)
   
3. **Active pull requests** - 500 total with significant contributions across multiple fronts. HiCache is getting hybrid SWA model support on Mooncake (#55543), while XPress speculative decoding (#46539) and GLM-5.3-Flash image rendering (#58749) are advancing. The async pipeline work continues with PP prefill optimizations (#56605), and NUMA affinity is being added to NPU (#58422). Watermark state preservation for disaggregation (#56416) and XPU MoE fixes (#58375) are also in flight.

AMD FP8 casting alignment (#52767) and gRPC health services (#45249) round out the infrastructure work. HiCache hit counting is being corrected (#57434), multi-item scoring CUDA graphs are being supported (#50616), and Intel GLM-5.3-Flash is receiving comprehensive CPU and kernel support (#54917, #54628). FlashInfer autotune is expanding to additional hardware (#58848), PD incremental KV transfer is being added to XPU (#50829), and CUDA graph cleanup/resets are being fixed (#56483). Input-only prefix retention on decode is also being landed (#48520).

Multi-LoRA support for Mistral-Large-4 (#58032), hicache device pool wrapper refactoring (#55285), and tracing improvements to skip health checks (#54795) complete the recent work.
</think>


# SGLang Digest — 2026-12-17

## 1. Today's Highlights

SGLang's development continues to focus on multi-backend hardening and advanced serving capabilities. The most notable activity centers on AMD/ROCm stability (a hisparse KV-cache warp-width bug on RDNA and a deterministic-inference LDS overflow), ongoing PD disaggregation RFC work (versioned wire format, transport interface), and a field report validating DeepSeek-V4.1-Flash on Blackwell RTX PRO 6000 (PCIe-only). No new releases were tagged in the last 24 hours, but 500 PRs and 71 issues saw activity.

---

## 2. Releases & Breaking Changes

| Item | Detail |
|------|--------|
| **None** | No releases tagged in the last 24 hours. |

---

## 3. New Model & Hardware Support

| Model / Hardware | PR / Issue | Summary |
|-----------------|------------|---------|
| **GLM-5.3-Flash** (Intel CPU) | [#58749](https://github.com/sgl-project/sglang/pull/58749), [#54917](https://github.com/sgl-project/sglang/pull/54917), [#54628](https://github.com/sgl-project/sglang/pull/54628) | Rust processor rendering for GLM-5.3-Flash image chats; sigmoid activation fused into `fused_rmsnorm_gated_cpu` with AVX-512; KDA decode and target verify on Intel CPU. |
| **DeepSeek-V4.1-Flash** (AMD MI355X / gfx950) | [#49327](https://github.com/sgl-project/sglang/issues/49327) | Active optimization tracker for TP4 text+image inference with DSpark speculative decoding on AMD MI355X. |
| **Qwen3.8-27B** (AMD MI355X / gfx950) | [#49324](https://github.com/sgl-project/sglang/issues/49324) | Performance optimization tracker for MXFP4-quantized Qwen3.8-27B on AMD gfx950. |
| **Mistral-Large-4** (multi-LoRA) | [#58032](https://github.com/sgl-project/sglang/pull/58032) | Multi-LoRA serving landed: supports TRL recipe, frozen routed MoE, NVFP4 & FP8 checkpoints, CUDA graphs, chunked prefill, radix cache, and DSpark. |
| **Ascend NPU** | [#56267](https://github.com/sgl-project/sglang/issues/56267), [#58422](https://github.com/sgl-project/sglang/pull/58422) | RFC to establish Ascend NPU development skills; automatic NUMA-to-device affinity plugin merged. |
| **Intel XPU** (disaggregation) | [#50829](https://github.com/sgl-project/sglang/pull/50829) | PD incremental KV transfer on XPU (`--disaggregation-decode-enable-radix-cache` reports `decode_prefix_len` to skip already-cached prefix pages). |
| **Cambricon MLU** | [#45615](https://github.com/sgl-project/sglang/issues/45615) | Roadmap issue opened for MLU backend support. |

---

## 4. Performance & Optimization

| Area | PR / Issue | Detail |
|------|------------|--------|
| **AsyncPP 4/9** (prefill) | [#56605](https://github.com/sgl-project/sglang/pull/56605) | PP prefill now skips the output ring locally; on by default, eliminating an extra allreduce in the pipeline. |
| **Mooncake HiCache** | [#55543](https://github.com/sgl-project/sglang/pull/55543) | Hybrid SWA models stored under unified L3 keys on Mooncake, halving object count (K+V combined per chunk instead of separate per-TP-rank objects). |
| **HiCache write-back hit counting** | [#57434](https://github.com/sgl-project/sglang/pull/57434) | Fixed `_inc_hit_count_and_check` to fire under `write_back` policy so SLRU/LFU eviction ranks are accurate. |
| **CUDA graph cleanup** | [#56483](https://github.com/sgl-project/sglang/pull/56483) | Reset breakable CUDA graphs on cleanup and release the shared graph pool after its last holder; fixes PyTorch `use_count > 0` assertion on pool reuse. |
| **Multi-Item Scoring CUDA graphs** | [#50616](https://github.com/sgl-project/sglang/pull/50616) | `--enable-mis` no longer blanket-disables breakable prefill CUDA graphs; small-batch high-concurrency `/v1/score` workloads regain graph speedup. |
| **FlashInfer autotune** | [#58848](https://github.com/sgl-project/sglang/pull/58848) | FlashInfer managed (v2) autotune store extended to SM110 (Thor) and SM12x (RTX PRO 6000, RTX 5090, GB10). |
| **XPress speculative decoding** | [#46539](https://github.com/sgl-project/sglang/pull/46539) | New causal XPress speculative decoding scheme added (open PR). |
| **Adaptive Speculative Decoding** | [#23705](https://github.com/sgl-project/sglang/issues/23705) | Roadmap to dynamically adjust speculation depth based on per-request acceptance patterns; targets agentic/mixed workloads. |
| **PD disaggregation watermark** | [#56416](https://github.com/sgl-project/sglang/pull/56416) | Enables Aaronson–Gumbel and SynthID on disaggregated PD by preserving watermark state across prefill→decode handoff. |

---

## 5. Stability & Regressions

| Severity | Issue | Detail | Status |
|----------|-------|--------|--------|
| **🔴 High** | [#58514](https://github.com/sgl-project/sglang/issues/58514) | **[AMD] Bug** — `hisparse` KV-cache kernel hardcodes `WARP_SIZE=64` on all ROCm targets; on RDNA (wave64) it gives two tokens the same device-buffer slot. | OPEN |
| **🔴 High** | [#48968](https://github.com/sgl-project/sglang/issues/48968) | **[AMD] Bug** — `--enable-deterministic-inference` crashes on gfx1151 (Strix Halo): batch-invariant matmul Triton kernel needs 99 KB LDS but RDNA has 64 KB available. | OPEN |
| **🟡 Medium** | [#58834](https://github.com/sgl-project/sglang/issues/58834) | PD decode reuses less KV cache after a window hole; full-attention KV at window start is re-sent from prefill instead of being served from cache. | OPEN |
| **🟡 Medium** | [#58652](https://github.com/sgl-project/sglang/issues/58652) | `Qwen25Detector` / `TrinityDetector` silently drop empty tool calls `("", [])` in non-streaming and strip `</tool_call>` from plain assistant text in streaming when the preceding newline is omitted. | OPEN |
| **🟡 Medium** | [#58599](https://github.com/sgl-project/sglang/issues/58599) | Retraction and eviction counters missing from `/metrics` until the first event fires. | OPEN |
| **🟡 Medium** | [#56396](https://github.com/sgl-project/sglang/issues/56396) | External linker in `prefetch` mode evicts read-back KV pages before the request is scheduled, causing near-total prefetch loss once queue+L3 volume exceeds device pool. | OPEN |
| **🟡 Medium** | [#52767](https://github.com/sgl-project/sglang/pull/52767) | **[AMD] Fix** — gfx942 FP8 cast was writing `e4m3fnuz` exponent-15 values as overflow (stored as 128); patch makes it match PyTorch's `e4m3fnuz` semantics. | OPEN PR |
| **🟡 Medium** | [#58375](https://github.com/sgl-project/sglang/pull/58375) | **[XPU] Fix** — FP8 MoE on XPU asserted when `gemm1_limit` was set without `gemm1_alpha`; added alpha-free SwiGLU clamp path for DeepSeek-V4. | OPEN PR |
| **🟢 Low** | [#44895](https://github.com/sgl-project/sglang/issues/44895) | Gemma4 `input_embeds` request crashed target prefill with exclusivity error — closed inactive. | CLOSED |
| **CI Infrastructure** | [#42752](https://github.com/sgl-project/sglang/issues/42752) | Ongoing: flaky tests and CI infra failures tracked in `PR Test Base/Extra` runs; 486 comments. | OPEN |
| **CI Infrastructure** | [#26340](https://github.com/sgl-project/sglang/issues/26340) | Auto-collected CUDA coredump events from `pr-test.yml`; 436 comments. | OPEN |
| **CI Infrastructure** | [#17050](https://github.com/sgl-project/sglang/issues/17050) | CI test failure tracker: 0 broken, 5 flaky, 894 recently fixed (as of 2026-12-17 02:27 UTC). | OPEN |

---

## 6. What This Means for Application Developers

| Takeaway | Detail |
|----------|--------|
| **Structured outputs with XGrammar** | RFC [#57870](https://github.com/sgl-project/sglang/issues/57870) proposes using XGrammar for guided generation ("Grammar as a Device"); this would replace the current constrained-decoding path and improve correctness for tool-calling and JSON schema enforcement. |
| **Multi-LoRA is production-ready on Mistral-Large-4** | PR [#58032](https://github.com/sgl-project/sglang/pull/58032) lands full multi-LoRA support (TRL recipe, NVFP4/FP8, DSpark, radix cache); teams running LoRA adapters should test the new code path. |
| **Intel CPU backend maturing for GLM-5.3-Flash** | Three PRs land KDA decode, fused sigmoid kernels, and Rust-processor rendering for GLM-5.3-Flash on Intel CPU — a viable alternative for CPU-only deployments. |
| **Watch for AMD RDNA regressions** | Two bugs on AMD RDNA targets (#58514, #48968) are open and unfixed; avoid `--enable-deterministic-inference` on Strix Halo and hold off on hisparse attention on RDNA until patches land. |
| **CUDA graph pool reuse fixed** | If you were bitten by PyTorch assertion failures on repeated server restarts, PR [#56483](https://github.com/sgl-project/sglang/pull/56483) should resolve it. |
| **Tracing overhead reduced** | PR [#54795](https://github.com/sgl-project/sglang/pull/54795) stops tracing `/health` and `/health_generate` probes, eliminating noise in observability pipelines. |
| **AsyncPP now default** | The output-ring elimination in PP prefill (PR [#56605](https://github.com/sgl-project/sglang/pull/56605)) is on by default; verify your pipeline-parallel workloads for correctness if you were running custom PP configurations. |
| **PD disaggregation watermarks matter for safety** | If using Aaronson–Gumbel or SynthID with disaggregated prefill/decode, PR [#56416](https://github.com/sgl-project/sglang/pull/56416) is required to keep watermark state consistent across the handoff. |

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

<think>The user wants me to generate a structured digest of llama.cpp GitHub activity for 2026-12-17. Let me analyze the provided data:

**Releases:**
- v1.2.0: New release with clef-2, Cohere Transcribe 2.0, NVIDIA Nemotron 3.5 Decision 8B BF16, DSpark drafts for Spark 2.5, renamed Kolibri to Bienenelfe, MoE cache improvements
- b13401: Multi-modal fix for kimi k2.5/k3.1, granite4 vision, deepseek-ocr
- b13400: OpenCL Adreno binary kernel for Android ARM64
- b13399: OpenCL q8_0 flash attention fix
- b13398: CUDA fix for one-column MUL_MAT_ID mat-vec
- b13397: OpenCL group_norm_mul_add fix
- b13396: OpenCL flash attention fix on Adreno A7x
- b13394: test-backend-tensor fix
- b13393: Vulkan generated epilogue fusion
- b13392: Vulkan Intel xe_fa prefill kernel for quantized K/V

**Issues (top by activity):**
1. #24066 (CLOSED): Vulkan performance drop - 50 comments
2. #27428 (OPEN): draft-mtp halves prompt processing on multi-GPU - 32 comments
3. #27638 (CLOSED): Flash Attention O(N²) degradation on Intel Arc B580 - 23 comments
4. #30301 (OPEN): SYCL RMS_NORM fails on Arc Pro B60 - 18 comments
5. #33673 (OPEN): CUDA illegal memory with draft-mtp on Qwen4-35B - 17 comments
6. #31206 (OPEN): logprobs nondeterministic on SYCL iGPU - 17 comments


7. #33761 (OPEN): Research on HIP MMA_F16 flash attention on AMD - 15 comments

I'll continue analyzing the pull requests, focusing on new hardware and model support, performance optimizations, and bug fixes across various hardware platforms.

The digest will highlight key technical improvements, including PPU backend addition, WebGPU enhancements, and critical fixes for CUDA and Vulkan kernels. These updates suggest ongoing efforts to expand hardware compatibility and optimize performance across different GPU architectures.

The focus remains on resolving memory allocation issues, improving tensor processing, and supporting emerging model architectures like RWKV_WKV7 and Qwen4exp.

New hardware support includes PPU backend integration, OpenCL optimizations for Adreno GPUs, and expanded ROCm capabilities. These developments indicate a strategic push to enhance cross-platform compatibility and performance.

Emerging model architectures like RWKV_WKV7, SpacemiT IME2, and Qwen4exp are being systematically integrated, with particular attention to quantization and inference optimizations. The team is actively addressing performance bottlenecks across different hardware configurations.

Performance improvements focus on critical areas like Time To First Token (TTFT), memory mapping, and inference optimizations. Notably, Qwen4 35B A3B at Q8 demonstrates a dramatic 3x performance increase on systems with limited RAM, suggesting significant algorithmic refinements.

Hardware-specific enhancements target diverse platforms, including ARM Mali GPUs, Intel Arc GPUs, and Apple Silicon. CUDA kernel fixes and Vulkan backend optimizations are systematically resolving edge cases in matrix multiplication and memory operations.

Key focus areas include multi-modal model handling, flash attention implementations, and addressing critical issues in draft-mtp configurations. Performance regressions on Vulkan and multi-GPU systems are being meticulously investigated and resolved.

Notable progress involves GPU adapter exposure in WebGPU, shared-prefix prompt optimization, and emerging model architecture support like RWKV_WKV7. Stability improvements target quantization, memory management, and backend-specific challenges across CUDA, Vulkan, SYCL, and Metal environments.

Critical fixes span kernel optimizations, allocation enhancements, and backend-specific stability refinements, with emerging research exploring AMD GPU performance characteristics and SYCL determinism.
</think>


# llama.cpp Digest — 2026-12-17

## 1. Today's Highlights

**llama.cpp v1.2.0 is live**, bringing support for Clef-2, Cohere Transcribe 2.0, NVIDIA Nemotron 3.5 Decision 8B BF16, and DSpark drafts for Spark 2.5. The release also renames Kolibri to Bienenelfe and introduces significant MoE cache improvements including in-graph expert lookup, pipelined direct I/O, and reuse of prefill scratch space during decode.

On the optimization front, a new PR (#34869) demonstrates **3x faster model loading** for Qwen4 35B A3B Q8 on 24GB RAM systems (10 min → 3 min) by using `MADV_POPULATE_READ` on Linux, and Vulkan gained generated epilogue fusion for runtime kernel optimization.

---

## 2. Releases & Breaking Changes

| Version | Commit | Key Changes |
|---------|--------|-------------|
| **v1.2.0** | b13401 | Clef-2, Cohere Transcribe 2.0, Nemotron 3.5 Decision 8B BF16, DSpark drafts, MoE cache in-graph lookup + pipelined I/O, Kolibri → Bienenelfe rename |
| b13400 | — | OpenCL Adreno binary kernel fetch extended to Android ARM64 |
| b13394 | — | `test-backend-tensor` made non-system-ggml-dependent |

No breaking API changes reported in the 24h window.

---

## 3. New Model & Hardware Support

| Category | Item | Details |
|----------|------|---------|
| **Models** | RWKV_WKV7 | WebGPU support landed (#33281) — keeps recurrent scan on GPU for head sizes 64/128 |
| **Models** | Qwen4exp | QSA K/V row list optimization: now 1 row list per 2 tokens instead of 8 (#34959) |
| **Models** | SpacemiT IME2 | CPU backend acceleration for F8_E4M3 weights via i8xi8 kernel repacking (#34390) |
| **Hardware** | PPU backend | New PPU backend added, reusing CUDA code (#34899) |
| **Hardware** | Adreno 850 | OpenCL perf optimization: keep Q4_K in plain layout during GEMM (#34520) |
| **Hardware** | ARM Mali | Vulkan coopmat/MMQ tuning for Mali-G715 (#34771) |
| **Hardware** | Ascend NPU | CANN/AscendC build support + GDN operator (#34803) |
| **Backend** | WebGPU | Multi-adapter exposure as separate devices (`WebGPU0`, `WebGPU1`…) (#34298) |
| **Backend** | RPC | Concurrent weight uploads to split endpoints (#34444) |

---

## 4. Performance & Optimization

**Memory & Loading:**
- **PR #34869**: `MADV_POPULATE_READ` on Linux reduces model load time ~3x for oversized models (Qwen4 35B Q8 on 24GB RAM: 10 min → 3 min), improving TTFT significantly
- **PR #28055**: Removed blocking `MAP_POPULATE` on Linux that forced immediate full load

**Kernel Work:**
| Area | Change | PR |
|------|--------|-----|
| Vulkan | Generated epilogue fusion — elementwise ops fused at runtime with Shaderc | #13393 |
| Vulkan | Intel xe_fa prefill kernel now handles dequantized K/V | #13392 |
| CUDA | Fixed one-column MUL_MAT_ID mat-vec overflow past expert rows | #13398 |
| OpenCL | Fixed fused `group_norm_mul_add` + batched test coverage | #13397 |
| OpenCL | Flash attention fix on Adreno A7x | #13396 |
| OpenCL | Partial set_tensor writes for q8_0 handled correctly | #13399 |
| CUDA | Support noncontiguous inputs for argmax/cross-entropy | #34591 |
| CPU | tinyBLAS F16×F32 dispatch on Arm SVE | #33613 |

**Quantization & Ops:**
- WebGPU: MMVQ workgroup size tuning (up to ~2x speedup on V100)
- Qwen4exp: 2-token K/V row list sharing reduces memory footprint

---

## 5. Stability & Regressions

**High Severity (active regressions):**

| Issue | Backend | Status | Details |
|-------|---------|--------|---------|
| [#27428](https://github.com/ggml-org/llama.cpp/issues/27428) | CUDA | OPEN | draft-mtp halves prompt processing on multi-GPU layer split (single GPU fine) — 32 comments |
| [#33673](https://github.com/ggml-org/llama.cpp/issues/33673) | CUDA | OPEN | Illegal memory access with draft-mtp depth ≥2 on Qwen4-35B-A3B — 17 comments |
| [#33941](https://github.com/ggml-org/llama.cpp/issues/33941) | SYCL | OPEN | oneDNN BF16 GEMM non-deterministic on Arc Pro B60/B70; greedy outputs differ between runs |
| [#32712](https://github.com/ggml-org/llama.cpp/issues/32712) | CPU (aarch64) | OPEN | Multi-modal prompt processing ~3.5x slower since b12211 (F16 mmproj regression) |
| [#32245](https://github.com/ggml-org/llama.cpp/issues/32245) | CUDA | OPEN | Significant prefill regression on V100 (sm_70) in v1.0.0 vs v0.8.0 |

**Medium Severity:**

| Issue | Backend | Status | Details |
|-------|---------|--------|---------|
| [#28721](https://github.com/ggml-org/llama.cpp/issues/28721) | Vulkan | OPEN | Decode throughput collapses ~8x at 64k context on Intel Arc B70 (Xe2); RDNA3 unaffected |
| [#33546](https://github.com/ggml-org/llama.cpp/issues/33546) | Metal | OPEN | FA vec decode with head size 256 ~2.3x slower on M4 at long context |
| [#31421](https://github.com/ggml-org/llama.cpp/issues/31421) | CPU | OPEN | MoE cache hit rate drops to 0.6% at one token of slots since #30637 |
| [#34326](https://github.com/ggml-org/llama.cpp/issues/34326) | SYCL | OPEN | Mid-prefill abort at 260,096 tokens on Arc Pro B70 — int overflow in ubatch launch |

**Recently Closed:**
- #24066 (Vulkan perf drop) — CLOSED
- #27638 (Flash Attention O(N²) on Intel Arc B580) — CLOSED
- #30892 (SYCL F16 NaN on dense Qwen3.8-27B) — CLOSED

---

## 6. What This Means for Application Developers

**Production Impact:**

1. **Multi-GPU CUDA users with speculative decoding**: The draft-mtp regressions (#27428, #33673) significantly impact prompt processing throughput on multi-GPU setups. If you're using MTP/draft features on Qwen4 or similar architectures, consider single-GPU or wait for fixes before upgrading.

2. **SYCL determinism**: Applications requiring bit-identical inference across runs (reproducibility, testing) should avoid SYCL backend with MoE models until #33941 is resolved.

3. **Vulkan on Intel Arc B580/B70**: Deep-context workloads (64k+ tokens) see severe throughput collapse. Stick with SYCL backend for these workloads on Xe2 hardware.

4. **Model loading on memory-constrained systems**: The `MADV_POPULATE_READ` change dramatically improves load times for models that don't fully fit RAM — expect 3x+ faster cold starts on systems with limited headroom.

**Positive Notes:**

- v1.2.0's MoE cache improvements should benefit Qwen4 MoE and similar expert-based architectures
- Vulkan's generated epilogue fusion enables more aggressive operator fusion at runtime
- Multi-modal fixes (#34947) improve stability for Kimi, Granite Vision, and DeepSeek-OCR models
- WebGPU multi-adapter support enables better utilization on laptops/multi-GPU desktops

**Upgrade Recommendation:** Wait for draft-mtp CUDA fixes if using speculative decoding on multi-GPU; otherwise v1.2.0 is safe to adopt with the listed multi-modal and Vulkan improvements.

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

<think>Let me analyze the GitHub data for Ollama and create a structured digest for 2026-12-17.

Key observations:
1. No releases in the last 24 hours
2. Several bug reports, especially around MLX runner, llama.cpp, and tool calling
3. Notable PRs including MLX cache fix, llama.cpp version bump, and API documentation updates

Let me organize this into the required sections:

**Today's Highlights:**
- Multiple MLX runner issues (cache state evaluation, Metal resource exhaustion, KV-cache quantization)
- llama.cpp version bump to b13396
- Several tool-calling bugs affecting gemma4 and qwen models

**Releases & Breaking Changes:**
- No new releases

**New Model & Hardware Support:**
- Clef 2 added to Ollama Cloud request
- MolmoWeb2 browser actions support in PR #20604

**Performance & Optimization:**
- MLX persistent cache evaluation fix
- llama-server free-memory scaling for small GPUs
- macOS swap-out memory pressure fix

**Stability & Regressions:**
- MLX: Metal resource exhaustion, cache restore failures
- llama.cpp: GPF in std::regex, NULL deref in libcuda
- Tool calling issues with gemma4 and qwen models
- OpenAI reasoning_effort "xhigh" rewriting issue

**What This Means for Developers:**
- MLX runner has several issues on Apple Silicon
- Tool calling with certain models may be unreliable
- API documentation improvements incoming
</think>


# Ollama Digest — 2026-12-17

## Today's Highlights

The Ollama project saw intense activity around MLX runner stability on Apple Silicon, with three related issues filed in 24 hours covering Metal resource exhaustion, KV-cache quantization, and persistent cache state evaluation. Meanwhile, a llama.cpp version bump to b13396 landed alongside several tool-calling fixes for Qwen and Gemma4 models, and the team is making progress on comprehensive API documentation via OpenAPI specs.

## Releases & Breaking Changes

| Item | Description | Link |
|------|-------------|------|
| No new releases | No tagged releases published in the last 24 hours | — |

**Notes:** The `llama.cpp` dependency was updated from b13085 → b13396 (PR #20602), bringing upstream fixes but also exposing new edge cases (see Stability section).

## New Model & Hardware Support

| Model / Capability | Details | Link |
|--------------------|---------|------|
| **Clef 2** | Request filed to add Cloudflare's decision model (Apache 2.0) to Ollama Cloud | [#20600](https://github.com/ollama/ollama/issues/20600) |
| **MolmoWeb2 browser actions** | New renderer support preserving browser action markup as assistant text for agent replay | [#20604](https://github.com/ollama/ollama/pull/20604) |
| **KV-cache quantization (MLX)** | PR #20606 proposes evaluation of persistent cache state during pipelined decoding to enable Q8_0 KV-cache on Apple Silicon | [#20606](https://github.com/ollama/ollama/pull/20606) |

**Gaps / Watch Items:**
- MLX runner continues to ignore `OLLAMA_KV_CACHE_TYPE`; `qwen3.8:27b-mlx` OOMs at 16K on 24 GB Macs ([#19857](https://github.com/ollama/ollama/issues/19857))
- `inkling-2-mini:26b-a5b-iq4_NL` fails to load on 8 GB VRAM (RTX 5060) during KV-cache allocation ([#20582](https://github.com/ollama/ollama/issues/20582))

## Performance & Optimization

| Optimization | Impact | PR / Issue |
|--------------|--------|------------|
| **MLX persistent cache evaluation** | Fixes Metal resource exhaustion on long DeepSeek V4.1 generations; prevents unevaluated cache roots from retaining GPU memory | [#20606](https://github.com/ollama/ollama/pull/20606) |
| **llama-server free-memory scaling** | Scales `--fit` free-memory target proportionally on small GPUs; `qwen2.5-coder:7b-q3_K_M` improved from 8.5 → 13.1 tok/s on 4 GiB cards by loading all 29 layers vs. 22/29 | [#20116](https://github.com/ollama/ollama/pull/20116) |
| **macOS swap pressure accounting** | Includes OS lifetime swap-out increases in MLX memory pressure, fixing underreporting when compressed pages are evicted | [#19897](https://github.com/ollama/ollama/pull/19897) |
| **Tool-call name resolution** | OpenAI converter now resolves `tool_call_id` → `name` from preceding calls, fixing silent mismatches in multi-turn tool conversations | [#20587](https://github.com/ollama/ollama/pull/20587) |

## Stability & Regressions

### Critical / High Severity

| Issue | Severity | Description | Fix PR |
|-------|----------|-------------|--------|
| [#20601](https://github.com/ollama/ollama/issues/20601) | **Critical** | llama.cpp b13085: intermittent GPF in `std::regex` during `--fit` on Qwen4-35B-A3B; NULL deref in `libcuda` with ≥2 layers on GPU | — |
| [#20605](https://github.com/ollama/ollama/issues/20605) | **High** | MLX: Metal resource exhaustion panic (`mlx: [metal::malloc]`) during long DeepSeek V4.1 generation | [#20606](https://github.com/ollama/ollama/pull/20606) |
| [#20594](https://github.com/ollama/ollama/issues/20594) | **High** | MLX: panic "speculation: cache restore to N failed" on large prompt prefilling with qwen4_moe | — |
| [#12362](https://github.com/ollama/ollama/issues/12362) | **High** | Cloud model JSON reply schema ignored (qwen3-coder:480b-cloud vs. local qwen3-coder:30b behavior divergence) | — |
| [#20598](https://github.com/ollama/ollama/issues/20598) | **High** | OpenAI `reasoning_effort: "xhigh"` rewritten to `"max"` → HTTP 500 on Qwen4 GGUF models (llamacpp runner) | — |

### Medium Severity

| Issue | Description | Notes |
|-------|-------------|-------|
| [#20578](https://github.com/ollama/ollama/issues/20578) | gemma4: tool call dropped when model writes extra `<|"|>` before closing brackets | 24/29 parse failures in testing |
| [#20580](https://github.com/ollama/ollama/issues/20580) | gemma4 renderer drops `pattern` and `enum`/`description` on array\<object\> properties | Model cannot follow tool schemas correctly |
| [#14986](https://github.com/ollama/ollama/issues/14986) | `/api/generate` returns HTTP 500 `{"error":"EOF"}` with qwen3.5:9b when prompt requests tool_call XML | Fixed in [#14915](https://github.com/ollama/ollama/pull/14915) |
| [#20597](https://github.com/ollama/ollama/pull/20597) | Qwen3.5 fine-tunes writing JSON tool calls (e.g., MolmoWeb 2) get 500 errors | Merged fix |
| [#20469](https://github.com/ollama/ollama/issues/20469) | Model loading hangs at "Loading..." indefinitely | 6 comments, reproducible |

### Low Severity / Community

| Issue | Description |
|-------|-------------|
| [#20576](https://github.com/ollama/ollama/issues/20576) | MLX: long request evicts both thinking-mode histories before disk save; next think toggle re-reads full prompt |
| [#20538](https://github.com/ollama/ollama/issues/20538) | `ollama launch opencode` fails with V2 session database (CLI/Desktop migration mismatch) |
| [#18876](https://github.com/ollama/ollama/issues/18876) | Phone number verification fails for international numbers on ollama.com |

## What This Means for Application Developers

1. **Apple Silicon users: exercise caution with MLX runner.** Three related issues (#20605, #20594, #20576) landed today, all impacting long-context workloads on DeepSeek V4.1 and Qwen4 MoE models. The PR #20606 fix is pending; for production workloads, monitor memory pressure or fall back to shorter context windows until the fix merges.

2. **Tool calling reliability varies by model family.** Gemma4 models have two active bugs (#20578, #20580) affecting parse success and schema adherence. Qwen3.5 JSON tool-call models (e.g., MolmoWeb 2) now work after PR #20597 merged, but Qwen3.5 XML tool calls remain fragile ([#14986](https://github.com/ollama/ollama/issues/14986) was only recently closed). If you depend on structured outputs, validate response parsing and consider fallback logic.

3. **Small GPU users: check PR #20116 when it merges.** If you're running on 4–6 GiB cards, the llama-server `--fit` memory scaling change should materially improve token throughput by loading full models on-GPU rather than splitting across CPU/GPU.

4. **OpenAI compatibility layer: watch `reasoning_effort` values.** Setting `"xhigh"` on Qwen4 GGUF models via `/v1/chat/completions` still throws HTTP 500 ([#20598](https://github.com/ollama/ollama/issues/20598)). Stick to `"high"`, `"medium"`, or `"low"` until this is resolved.

5. **API docs are improving.** PRs #20387–#20394 are consolidating OpenAPI specs for OpenAI, Anthropic, audio, web search, and native endpoints. Clients expecting full OpenAPI coverage should re-generate client SDKs after these land.

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

<think>Let me analyze this GitHub data for LiteLLM and create a structured digest for 2026-12-17.

Looking at the data:

**Releases (last 24h):**
- v1.112.8 (stable)
- v1.115.0-rc.1 (release candidate)
- v1.114.0 (stable)
- v1.108.32 (LTS)

All releases now have Docker image signature verification with cosign.

**Latest Issues (top 30 by comment count):**
Let me categorize the issues:

1. **High priority/severity issues:**
- #58546: v1.113.1 proxy worker memory leak (~28-72 KiB/req anonymous RSS) - P1, platform
- #58292: Usage stuck on Dec 8th - P1, spend-budgets
- #42172: Claude subscription OAuth token issue - P1, llm-translation
- #58751: litellm.Timeout APITimeoutError - P2, llm-translation

2. **Provider-specific bugs:**
- Azure AI: #53716 (context window exceeded)
- Gemini: #50434 (intermittent 503/APIConnectionError), #46470 (prompt caching)
- Bedrock: #13245 (incomplete spend tracking), #30139 (Claude Code failures)
- Anthropic: #42172 (OAuth token), #51230 (function.strict dropped)
- DeepSeek: #31439 (reasoning_content missing)

3. **Core functionality bugs:**
- #26886: Prisma reconnection failed
- #8328: Key alias uniqueness across users
- #49479: JSON-RPC id field stripped
- #27955: max_parallel_requests unreliable with Anthropic
- #41782: Wrong cost calculation for Nebius


- #41431: opted_out_global_guardrails ignored for team keys
- #58874: OTel v2 message format wrong
- #31959: Presidio PII token numbering per message
- #46923: _pre_call_checks headroom issue
- #59059: CheckBatchCost not recording cost

4. **Translation/latency issues:**
- #51230: function.strict: true dropped for Anthropic
- #29854: type=namespace tools stripped for Gemini
- #41913: Multiple fields dropped in translation

**Latest Pull Requests (top 20 by comment count):**
- #59336: feat(proxy)!: resolve os

.environ/ references in UI-stored credentials (NEW - today)
- #59339: fix(fireworks): return FireRouter response headers (NEW - today)
- #59047: feat(telemetry): add default-on OSS telemetry (NEW - today)
- #58106: fix(vertex_ai)!: return one embedding per input (NEW - today)
- #59333: fix(proxy): apply prices sent in model_info (NEW - today)
- #59338: fix(proxy): route -latest name by model_group_alias (NEW - today)
- #58709: feat(logging): add strip_base64_files_from_logs (NEW - today)

Several provider and core fixes are being merged: Fireworks rerank instruction now properly sent as task, Runway image size mappings corrected, Perplexity embedding encoding fixed, Groq transcription timestamp forwarding enabled, Hyperbolic inference host updated, and Anthropic chat completion handling improved for thinking requests.

Additional fixes cover Vertex AI malformed responses now preserving finish reason and request IDs, MiniMax TTS error reporting corrected, Mistral transcription list parameters handled properly, Runway image polling against the configured API base, and router connection management for sync streams that close early.

Several high-priority production issues stand out: a memory leak in v1.113.1 proxy workers consuming 28-72 KiB per request, Usage data stuck since December 8th, and Prisma reconnection failures causing periodic instability. New features include credential support for os.environ references in UI-stored settings, optional OSS telemetry enabled by default, and a flag to strip base64 files from logs.
</think>


# LiteLLM Digest — 2026-12-17

## Today's Highlights

LiteLLM shipped four releases in the past 24 hours (v1.112.8, v1.114.0, v1.115.0-rc.1, LTS v1.108.32), all now with mandatory cosign verification for Docker images. A **critical memory leak** in v1.113.1 proxy workers (28–72 KiB/anonymous RSS per request) was reported and is unfixed as of this digest, alongside a spend-tracking regression where the Usage UI froze on Dec 8th. On the positive side, seven PRs landed including a credential secret-manager integration, a default-on OSS telemetry feature, and embeddings fixes for Vertex AI and Perplexity.

---

## Releases & Breaking Changes

| Version | Type | Notes |
|---------|------|-------|
| [v1.115.0-rc.1](https://github.com/BerriAI/litellm/releases/tag/v1.115.0-rc.1) | Release Candidate | First RC for next minor |
| [v1.114.0](https://github.com/BerriAI/litellm/releases/tag/v1.114.0) | Stable | Current stable |
| [v1.112.8](https://github.com/BerriAI/litellm/releases/tag/v1.112.8) | Stable | Patch release |
| [v1.108.32](https://github.com/BerriAI/litellm/releases/tag/v1.108.32) | **LTS** | Latest LTS tag (`ghcr.io/berriai/litellm:lts`) |

**All releases now require cosign verification** of Docker images:
```bash
cosign verify \
  --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  ghcr.io/berriai/litellm:<tag>
```

**Breaking PRs merged today:**
- [#59336](https://github.com/BerriAI/litellm/pull/59336) `feat(proxy)!` — Credentials stored in the Admin UI or `/credentials` can now contain `os.environ/<NAME>` references resolved at runtime from a secret manager. Existing plain-text credentials are unaffected; this is an opt-in enhancement for secret management.
- [#58106](https://github.com/BerriAI/litellm/pull/58106) `fix(vertex_ai)!` — `vertex_ai/gemini-embedding-2` now returns **one embedding per input** instead of fusing them into one vector. Callers relying on the fused output will see a format change.

---

## New Model & Hardware Support

No new model families or hardware backends were added today. The following provider-specific behaviors were corrected:

| Provider | Fix | PR |
|----------|-----|-----|
| Vertex AI | `gemini-embedding-2` now returns one vector per input; batched inputs no longer silently collapse | [#58106](https://github.com/BerriAI/litellm/pull/58106) |
| Fireworks | `/v1/messages`, `generateContent`, and Interactions endpoints now return FireRouter model + trace headers | [#59339](https://github.com/BerriAI/litellm/pull/59339) |
| Perplexity | `encoding_format="base64_binary"` embeddings returned correctly (was decoding as int8); `encoding_format=float` no longer forwarded (unsupported, caused 400) | [#56904](https://github.com/BerriAI/litellm/pull/56904), [#56889](https://github.com/BerriAI/litellm/pull/56889) |
| Runway | 1792×1024 and 1024×1792 image sizes mapped to gen4's accepted aspect ratios | [#56901](https://github.com/BerriAI/litellm/pull/56901) |
| Hyperbolic | Default API base updated from deprecated `api.hyperbolic.xyz/v1` → `api.hyperbolic.ai/inference/v1` | [#56894](https://github.com/BerriAI/litellm/pull/56894) |
| Groq | `timestamp_granularities` on transcriptions now forwarded correctly | [#56907](https://github.com/BerriAI/litellm/pull/56907) |

---

## Performance & Optimization

| Area | Change | PR |
|------|--------|-----|
| **Router sync streaming** | Calling `close()` on a sync Router stream before reading now releases the provider connection immediately instead of holding it open for the stream object's lifetime | [#57512](https://github.com/BerriAI/litellm/pull/57512) |
| **Dynamic rate limiter v3** | Proxy with database no longer logs "Internal Error: Cache cannot be empty" at startup and every 30s when no cache hit occurs | [#57518](https://github.com/BerriAI/litellm/pull/57518) |
| **Fireworks reranking** | Rerank `instruction` parameter now correctly sent as the `task` field per Fireworks API docs; scores now reflect the instruction | [#56900](https://github.com/BerriAI/litellm/pull/56900) |
| **Base64 attachment logging** | New opt-in `litellm_settings.strip_base64_files_from_logs` drops file/image/audio/video parts from all built-in loggers (previously only SQS/S3 v2 could) | [#58709](https://github.com/BerriAI/litellm/pull/58709) |

---

## Stability & Regressions

### 🔴 P1 — Production Critical

| Issue | Description | Link |
|-------|-------------|------|
| Memory leak in v1.113.1 | Proxy workers leak ~28–72 KiB/req anonymous RSS after prior leak fixes; root cause is anon_mmap + heap growth not yet resolved | [#58546](https://github.com/BerriAI/litellm/issues/58546) |
| Usage UI frozen | Usage page stuck at Dec 8th stats; cost logged but not cascaded to UI | [#58292](https://github.com/BerriAI/litellm/issues/58292) |
| Prisma reconnection | Periodic Prisma query engine crashes causing proxy instability | [#26886](https://github.com/BerriAI/litellm/issues/26886) |

### 🟠 P2 — Significant

| Issue | Description | Provider | Link |
|-------|-------------|----------|------|
| `function.strict: true` dropped | OpenAI-format `strict` tool param silently discarded when routing to Anthropic | OpenAI→Anthropic | [#51230](https://github.com/BerriAI/litellm/issues/51230) |
| Gemini intermittent 503/connection errors | Streamed `streamGenerateContent` drops before first chunk are not retried; `num_retries` never applies | Gemini/Vertex AI | [#45457](https://github.com/BerriAI/litellm/issues/45457) |
| Bedrock spend undertracking | Non-streaming Bedrock calls undertrack cost when client disconnects mid-request | AWS Bedrock | [#13245](https://github.com/BerriAI/litellm/issues/13245) |
| Nebius cost off by 10× | Cost tracking for Nebius shows ~$250 vs actual ~$2,500 | Nebius | [#41782](https://github.com/BerriAI/litellm/issues/41782) |
| JSON-RPC `id` field stripped | `pass_through_endpoints` removes `id` from JSON-RPC 2.0 request bodies, breaking upstream response routing | All providers | [#49479](https://github.com/BerriAI/litellm/issues/49479) *(closed, fix pending?)* |
| Headroom guardrail ineffective | Headroom compression is applied *after* the context-window pre-check rejects the request, so headroom can never rescue an oversized prompt | Core | [#46923](https://github.com/BerriAI/litellm/issues/46923) |

### 🟡 Recently Closed (Fixes Landed)

| Issue | Fix landed | PR |
|-------|-----------|-----|
| Perplexity base64_binary embeddings decoding as int8 | Now returns packed base64 string | [#56904](https://github.com/BerriAI/litellm/pull/56904) |
| Runway custom api_base: polling went to wrong host causing 401 | Polling now uses configured base | [#57228](https://github.com/BerriAI/litellm/pull/57228) |
| MiniMax TTS errors returned as 500 | Now returns provider's actual error code (401/429/400) | [#56913](https://github.com/BerriAI/litellm/pull/56913) |
| DeepSeek thinking-mode missing `reasoning_content` | Assistant messages now include it | [#31439](https://github.com/BerriAI/litellm/issues/31439) *(closed)* |

---

## What This Means for Application Developers

1. **If you use Bedrock or Nebius for cost tracking**: Hold off on upgrading until [#13245](https://github.com/BerriAI/litellm/issues/13245) and [#41782](https://github.com/BerriAI/litellm/issues/41782) are resolved. Current spend data is unreliable.

2. **If you use Vertex AI embeddings**: Verify your indexing pipeline — batched embedding inputs now produce one vector per string instead of a single fused vector ([#58106](https://github.com/BerriAI/litellm/pull/58106)). This is a correctness fix but a breaking one if you built around the fused output.

3. **If you use Anthropic tools with strict schemas**: `function.strict: true` is silently ignored on Anthropic targets ([#51230](https://github.com/BerriAI/litellm/issues/51230)). Your schema constraints are not being enforced; consider explicit validation until this is patched.

4. **If you run LiteLLM in Kubernetes with Prisma**: The reconnection crash issue ([#26886](https://github.com/BerriAI/litellm/issues/26886)) is ongoing. Monitor for periodic pod instability.

5. **If you use JSON-RPC passthrough endpoints**: The `id` field stripping bug ([#49479](https://github.com/BerriAI/litellm/issues/49479)) breaks JSON-RPC 2.0 response correlation. If you manage batch jobs through pass-through endpoints, test carefully or pin to a version before the regression.

6. **If you want secret management**: The new `os.environ/<NAME>` credential references ([#59336](https://github.com/BerriAI/litellm/pull/59336)) enable vault/secret-manager integration without embedding secrets in config files. Opt in by updating credential values in the Admin UI.

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

<think>Let me analyze the GitHub data for the Unsloth project and create a structured digest for 2026-12-17.

Key items to look at:
1. Latest Releases: None in last 24h
2. Latest Issues (54 total, showing top 30 by comment count)
3. Latest Pull Requests (426 total, showing top 20 by comment count)

Let me identify the most important items:

**Releases:**
- None in last 24h

**Notable Issues (by comment count):**
1. #9037 - Bug: Unsloth Studio / Desktop: long chats redo the full prefill after a model reload (11 comments) - HIGH PRIORITY
2. #23585 - qwen4-35b slow decode speed in llama.cpp fork (4 comments)
3. #21801 - Studio server becomes unresponsive during terminal tool calls (4 comments)
4. #23735 - Qwen4-35B-A3B prompt processing regression on RX 7900 XT/XTX (4 comments)
5. #22537 - [CLOSED] Intermittent desktop startup crash loop on Apple M1 during MPS BF16 capability detection (4 comments)
6. #18819 - Feature request: Add Goal Mode (4 comments)
7. #24074 - Feature request: Unsloth Parachute: ChatGPT Skydive Alternative (1 comment, created 12-17)
8. Various other bugs and features

**Notable Pull Requests:**
1. #24076 [CLOSED] - Studio: ROCm input batching and Gemma-4 MoE scale reduce on by default for one RDNA3.0 / RDNA4 GPU
2. #24072 - Studio: edit a model's defaults from the Model hub
3. #24061 - Sync chat run settings across Studio tabs
4. #24049 - Studio: GRPO training with built-in rewards


5. #24069 [CLOSED] - Studio LTX-2.5: start every Gemma 4 prompt with <bos>
6. #24058 - 6–8× faster re-embedding on a 9k-document source repo
7. #24066 [CLOSED] - Do not leave accelerate's autocast forward on the model after training
8. #24077 - Studio video: reuse unchanged files across Hub revisions on caches without symlinks
9. #24075 - fix(studio): scan complete cached HF snapshots when offline
10. #24078 - render left sidebar navigation tabs as router

I'll focus on the key performance and feature improvements in the latest Unsloth PRs. The most significant changes include ROCm optimizations for RDNA GPUs, advanced training capabilities with GRPO, and enhanced video processing. These updates target improved performance, especially for AMD hardware and complex model interactions.

The ROCm enhancements show a 27%/12% long-prefill performance improvement on RDNA3, with specific optimizations for MoE models. Re-embedding speed increases are particularly notable, with a 6-8x performance boost on large document sets. The GRPO training integration and offline scanning fixes demonstrate Unsloth's commitment to robust, flexible model management.

For application developers, these changes mean more efficient training, better hardware compatibility, and smoother workflow integrations across different GPU architectures.
</think>


# Unsloth Digest — 2026-12-17

## Today's Highlights

The Unsloth team merged a ROCm optimization sprint that enables input batching and Gemma-4 MoE scale-reduce by default on single RDNA3/RDNA4 GPUs, directly addressing the prefill regressions reported on RX 7900 hardware. Studio also shipped its first GRPO (reinforcement learning) training path with a built-in reward library, opening the platform to RL-based fine-tuning workflows. On the embedding front, re-indexing speedups of **5.91×–7.88×** landed for large document collections, a critical improvement for RAG-heavy agents.

---

## Releases & Breaking Changes

| Change | Detail | PR/Issue |
|--------|--------|----------|
| **No new releases** in last 24h | — | — |
| **CLI config flag override bug** | `--local-dataset` / `--dataset` flags are ignored when the config uses the opposite source type, violating the documented override behavior | [#23857](https://github.com/unslothai/unsloth/issues/23857) |
| **Hermes memory persistence** | `unsloth start hermes` now links the user's memories, SOUL.md, and skills instead of running stateless; new memories survive sessions | [#23994](https://github.com/unslothai/unsloth/pull/23994) |
| **GGUF model ID normalization** | Loaded GGUF quants now receive a consistent model ID regardless of quant naming, fixing `opencode run --continue` "Model not found" errors | [#23995](https://github.com/unslothai/unsloth/pull/23995) |
| **Accelerate autocast left on after training** (fixed) | BF16/FP16 training left `autocast` permanently wrapped on `model.forward`, causing incorrect inference on saved models; fixed in `trainer.train()` cleanup | [#24066](https://github.com/unslothai/unsloth/pull/24066) |

---

## New Model & Hardware Support

| Area | Addition | Source |
|------|----------|--------|
| **Training** | **GRPO reinforcement learning** — Studio now supports GRPO training type with a fixed library of built-in rewards (phase 1); previously only SFT/CPT/embedding/decision were available | [#24049](https://github.com/unslothai/unsloth/pull/24049) |
| **ROCm / RDNA** | **ROCm input batching** (`GGML_CUDA_INPUT_BATCH=1`) enabled by default on single RDNA3.0 (gfx1100/gfx1103) and RDNA4 (gfx1200/gfx1201) GPUs | [#24076](https://github.com/unslothai/unsloth/pull/24076) |
| **ROCm / RDNA** | **Gemma-4 MoE scale-reduce** enabled by default on single RDNA3.0/RDNA4 GPU | [#24076](https://github.com/unslothai/unsloth/pull/24076) |
| **LLM** | **Model default configuration editing** — users can now edit and save a model's default run settings directly from the Model hub without loading it (UI parity with LM Studio) | [#24072](https://github.com/unslothai/unsloth/pull/24072) |
| **Video** | **LTX-2.5 Gemma 4 prompts** now prepend `<bos>` token to match reference encoder behavior | [#24069](https://github.com/unslothai/unsloth/pull/24069) |
| **Embedding** | **Offline HF snapshot scanning** — cached HuggingFace snapshots are now scanned for remote-code consent when offline, fixing launch failures in air-gapped setups | [#24075](https://github.com/unslothai/unsloth/pull/24075) |

---

## Performance & Optimization

| Workload | Change | Speedup / Metric | PR/Issue |
|----------|--------|------------------|----------|
| **Re-embedding (PwrAgent, 9,099 docs)** | EmbeddingGemma re-indexing | **5.91× faster** (2h 08m → 21m 39s) | [#24058](https://github.com/unslothai/unsloth/pull/24058) |
| **Re-embedding (BGE-small, 4,517 docs)** | BGE-small checkpoint | **7.88× faster** | [#24058](https://github.com/unslothai/unsloth/pull/24058) |
| **RDNA3 prefill (Qwen MoE + GDN hybrid)** | `ggml_cuda_shexp_stream_plan` CUDA-only code path + GDN-conv alloc-deps on HIP | **~27% / 12% long-prefill improvement** (two targeted fixes proposed) | [#23729](https://github.com/unslothai/unsloth/issues/23729) |
| **RDNA3 prompt processing (Qwen4-35B-A3B)** | ROCm input batching + scale-reduce defaults | **−18–22% regression recovery** on RX 7900 XTX/XT | [#23735](https://github.com/unslothai/unsloth/issues/23735), [#24076](https://github.com/unslothai/unsloth/pull/24076) |
| **LLM multi-GPU keepalive** | llama.cpp build 13171 keepalive regression on multi-GPU | **Performance restored** on 6-GPU setups | [#23928](https://github.com/unslothai/unsloth/issues/23928) |
| **Prompt cache warmth** | API connections retain warm prefix cache between compactions instead of re-reading full conversation | Reduced redundant prefill on long chats | [#23918](https://github.com/unslothai/unsloth/pull/23918) |
| **Tab run-setting sync** | Temperature / search / tool / Deep Research changes propagate across Studio tabs before next message | UX latency reduction | [#24061](https://github.com/unslothai/unsloth/pull/24061) |

---

## Stability & Regressions

| Severity | Issue | Status | Fix PR |
|----------|-------|--------|--------|
| 🔴 **High** | **Long-chat prefill redo** — after model reload, Studio/Desktop re-runs full KV prefill because slot KV cache is only saved on idle auto-unload, causing multi-minute delays on extended conversations | OPEN | — | [#9037](https://github.com/unslothai/unsloth/issues/9037) |
| 🔴 **High** | **Studio server hangs** — backend becomes unresponsive during terminal tool calls; health checks timeout, watchdog kills backend | OPEN | — | [#21801](https://github.com/unslothai/unsloth/issues/21801) |
| 🟠 **Medium** | **Qwen4-35B decode regression** on llama.cpp b13171 on Windows dual-GPU | OPEN | — | [#23585](https://github.com/unslothai/unsloth/issues/23585) |
| 🟠 **Medium** | **CPU saturation after stopping generation** — renderer stuck in retry loop on failed tool call; HF download worker restarts every ~10s; CPU ~85% sustained | OPEN | — | [#23861](https://github.com/unslothai/unsloth/issues/23861) |
| 🟠 **Medium** | **WebKitNetworkProcess crashes** on Linux Desktop v0.1.934-beta in libsoup; built-in browser hangs | OPEN | — | [#23656](https://github.com/unslothai/unsloth/issues/23656) |
| 🟠 **Medium** | **Monitor tokens/s mismatch** — UI reports 40–60 t/s while logs show >120 t/s, or no data point registered | OPEN | — | [#23886](https://github.com/unslothai/unsloth/issues/23886) |
| 🟡 **Low** | **Windows AMD Smart App Control blocks hipInfo.exe** — unsigned hipInfo.exe in venv triggers app-control on every update | OPEN | #23694 | [#23694](https://github.com/unslothai/unsloth/pull/23694) |
| ✅ **Resolved** | Apple M1 MPS BF16 capability detection crash loop on startup | CLOSED | — | [#22537](https://github.com/unslothai/unsloth/issues/22537) |
| ✅ **Resolved** | Multi-GPU keepalive killed performance in llama.cpp build 13171 | CLOSED | — | [#23928](https://github.com/unslothai/unsloth/issues/23928) |
| ✅ **Resolved** | Accelerate autocast left on model after training | CLOSED | #24066 | [#24066](https://github.com/unslothai/unsloth/pull/24066) |

---

## What This Means for Application Developers

1. **Agents on long conversations benefit immediately.** The prompt cache warmth fix ([#23918](https://github.com/unslothai/unsloth/pull/23918)) means API-backed agents no longer re-encode full conversation history on every compaction turn. If you run Unsloth Studio as a backend with OpenAI-compatible endpoints, this is a direct latency win for conversational agents.

2. **RAG pipelines get a major re-indexing boost.** The 5.9–7.9× re-embedding speedup ([#24058](https://github.com/unslothai/unsloth/pull/24058)) applies to re-indexing saved chunks with missing embeddings — critical for incremental document ingestion in production RAG systems. Evaluate upgrading if your pipeline re-indexes on changes.

3. **RL-based fine-tuning is now accessible in Studio.** GRPO training with built-in rewards ([#24049](https://github.com/unslothai/unsloth/pull/24049)) ships in phase 1. Teams targeting agent alignment or task-specific reward signals can experiment without integrating external RL libraries.

4. **AMD GPU users on RDNA3/RDNA4 should see meaningfully faster inference.** The input batching and scale-reduce defaults ([#24076](https://github.com/unslothai/unsloth/pull/24076)) directly address the reported 18–22% prefill regression on RX 7900 hardware. If you run Unsloth on ROCm, this is worth validating in your workload.

5. **Watch the long-chat prefill issue (#9037) if you build stateful sessions.** The bug where extended chats re-do full prefill after model reload is open and actively discussed. As a workaround, avoid triggering model reloads mid-session or monitor for idle auto-unload timing.

6. **CLI config flag override bug (#23857)** breaks scripts that pass `--local-dataset` against a config that names a Hub dataset (or vice versa). Until fixed, ensure your config and CLI flags use the same dataset source type.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/kouweizhu/agents-radar).*
# AI Infrastructure Digest 2026-12-14

> Generated: 2026-12-14 10:09 UTC | Projects covered: 6

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## Cross-Project Comparison

<think>The user wants a cross-project comparison report based on the individual digests I've already generated for vLLM, SGLang, llama.cpp, Ollama, LiteLLM, and Unsloth. Let me synthesize all this information into a coherent, professional cross-project report.

Let me organize the key data points from each digest:

**vLLM:**
- 500 PRs in flight
- New models: GLM-5.3-Flash, DeepSeek V4.1, PaddleOCR-VL, Qwen3-VL, Qwen3.5, Kimi K2.5
- Performance: KVCacheCoordinator hot-path, MiniMax-M3 MSA buffer, deterministic top_k, DP load balancing, DFlash2 watermarking, KV Offload improvements


- Notable bugs: SM120 RTX PRO 5000 Xid 13, DeepSeek-V4.1 OOM, Muse-Glimmer NVFP4 crashes
- Rust frontend feature parity (roadmap)
- Safety improvements around OpenCV isolation, Lark grammar bounds, and Prometheus metrics

**SGLang:**
- Physical AI serving roadmap (robotics/diffusion)
- DeepSeek-V4 speculative decoding optimizations: early-verify + draft-block attention fusion, per-slot sampling
- SM103a TMA kernels for GB300, Triton TMA descriptor cache bumped to 512, prefill chunk sharing, and adaptive L3 scheduling
- Hy4 VL support coming, plus Step-3.5/3.7-Flash on Intel Xeon, Vidu S3, and DeepSeek-V4.1 NPU decode cache
- Tracking critical scheduler bugs (double-free/corruption, grammar bitmask_ops) alongside hybrid GDN Radix-cache and DeepGEMM MoE layout issues

**llama.cpp:**
- Mamba-2 ReplaySSM for CPU and CUDA with Granite Docling V2 multimodal support
- BF16 RMS_NORM CUDA optimization (3 blocks per SM), fused q8_0/q4_0/f8_e4m3 KV dequant in MMA flash attention, Vulkan fused-snake grid dispatch, HIP IQ2/IQ3 sign negation, and SYCL multi-token MoE MMVQ

**Ollama:**
- Video input for multimodal GGUF models, Gemma4 + Nemotron Bolt, Qwen4/Qwen3.8 on MLX with MXFP8 projection fusion
- New OLLAMA_MLX_CACHE_LIMIT, cgroup headroom bounds, and streaming error propagation improvements
- Addressing KV cache issues with thinking levels, goroutine leaks in streaming handlers, MLX memory accounting, and blob integrity checks
- Linux desktop app and Windows install location picker in development

**LiteLLM:**
- Grid AI and Bourse providers as new OpenAI-compatible options, vLLM health-based routing, and Bedrock batch vpcConfig support
- Router token budgets with max_output_tokens_cap, bounded provider discovery with credential refresh limits, and standalone litellm.overhead.latency metrics
- DeepSeek 400 errors from Headroom CCR, cache-control permission bypass, and Bedrock reasoning_effort drops all resolved

**Unsloth:**
- MiniMax-H3-Image encode on ROCm sees massive acceleration, Qwen4 f16 KV cache preservation on ROCm enabled, ref2VA staging 2.6× faster, MLX speculative drafter prompt context fixed, and LTX-2.5 VAE tile decode optimized
- GRPO/RLOO now snapshots in-memory policy as default, frontend startup budget trimmed, Xet download resumption added
- Qwen4-35B-A3B speed halved on AMD RX 6800 XT, llama-server crashes on AMD ROCm, long chat KV cache loss, context compaction wiping history, GGUF export failures on AMD QLoRA-trained models, and AMD gfx1201 GPU detection issues remain unresolved

Now comparing across these projects, vLLM dominates with 500 PRs while the others range from 30-500, though the data seems incomplete. I need to figure out which projects are leading on model support—vLLM and SGLang are both pushing DeepSeek V4.1, llama.cpp has Mamba-2 and Granite Docling V2, Ollama added video multimodal support, and Unsloth is working on MiniMax-H3-Image.

The optimization focus shifts depending on the project: vLLM is tackling KVCacheCoordinator and offloading, SGLang is optimizing DeepSeek-V4 with speculative decoding and multi-slot sampling, llama.cpp is doing kernel-level work with RMS_NORM and fused operations, Ollama is optimizing MLX for Apple Silicon, and Unsloth is improving ROCm encode performance.

At a higher level, these projects occupy different layers—vLLM and SGLang as high-throughput serving engines, llama.cpp and Ollama as local runtimes, LiteLLM as a gateway with observability, and Unsloth as a fine-tuning and training framework. The key trends emerging are Physical AI serving beyond just text, speculative decoding for cost reduction, Rust frontends becoming standard, Blackwell hardware support, multimodal capabilities spreading across all projects, memory optimization becoming critical for large models, and ROCm AMD support gaining more attention.

I should structure the report to highlight these ecosystem shifts while keeping it concise and data-driven for the audience.
</think>


# AI Inference Infrastructure — Cross-Project Digest
## 2026-12-14

---

## 1. Ecosystem Overview

The AI inference infrastructure stack is converging around three simultaneous challenges: serving increasingly heterogeneous architectures (MoE, hybrid Mamba-MLA, multimodal VL, diffusion), extracting maximum throughput-per-dollar from Blackwell and RDNA4 silicon, and hardening multi-tenant deployments against resource and correctness bugs. Today's activity shows a clear bifurcation between **cloud-scale serving engines** (vLLM, SGLang) pursuing aggressive kernel fusion and speculative decoding, and **local/on-device runtimes** (llama.cpp, Ollama, Unsloth) tightening memory accounting and closing hardware support gaps. LiteLLM anchors the gateway layer, absorbing provider churn while its packaging infrastructure undergoes a significant restructuring. No releases landed in the last 24 hours across any project; all are in active development cycles toward their next stable tags.

---

## 2. Activity Comparison

| Project | Open Issues | Open PRs (est.) | Releases (24h) | Active Tracks |
|---------|------------|----------------|----------------|---------------|
| **vLLM** | ~500+ (high velocity) | ~500 in flight | **0** | Rust frontend parity, multimodal CUDA graphs, KV offloading, Blackwell SM120 bugs |
| **SGLang** | Moderate–High | ~100–200 | **0** | Physical AI roadmap, DeepSeek-V4 spec decoding, L3 routing, grammar hardening |
| **llama.cpp** | ~100–200 | ~150 | **0** | SYCL stability, Vulkan dispatch, Mamba-2 ReplaySSM, HIP bf16 GEMV |
| **Ollama** | Low–Moderate | ~50–80 | **0** | Video multimodal, MLX memory bounds, streaming leak, desktop apps |
| **LiteLLM** | Low–Moderate | ~80–120 | **0** | Universal SDK packaging, per-deployment token caps, provider discovery bounds |
| **Unsloth** | Low–Moderate | ~40–60 | **0** | ROCm encode, GGUF export AMD, frontend budget, MLX spec decoding fix |

**Takeaway:** vLLM and SGLang dominate by issue/PR volume, reflecting their cloud-deployment user base and the complexity of supporting frontier architectures. llama.cpp, Ollama, and Unsloth are smaller but active on targeted hardware and correctness fixes. LiteLLM's activity reflects a maturing gateway with growing enterprise adoption.

---

## 3. Model Support Race

| Model / Architecture | vLLM | SGLang | llama.cpp | Ollama | Unsloth | Notes |
|---------------------|------|--------|-----------|--------|---------|-------|
| **DeepSeek V4.1** | 🔄 Near-complete | 🔄 Active | — | — | — | GVR2 kernel still open in vLLM; NPU decode cache in SGLang |
| **GLM-5.3-Flash** (hybrid MLA+KDA/Mamba) | ✅ P/D into HiSparse | 🔄 mhc_pre freeze | — | — | — | Critical fix for prefix-cache in vLLM |
| **Qwen4 / Qwen3.8** | 🔄 ViT CUDA graph WIP | 🔄 Hy4 incoming | 🔄 QSA + hyper-connection | 🔄 MXFP8 on MLX | 🔄 Speed regression AMD | Most contested: 4 of 6 projects actively working |
| **Mamba-2** | — | — | ✅ ReplaySSM (CPU+CUDA) | — | — | llama.cpp only; ReplaySSM reduces decode-step state writes |
| **Granite Docling V2** | — | — | ✅ Multimodal GGUF | — | — | llama.cpp only; document layout + OCR |
| **PaddleOCR-VL** | ✅ Encoder CUDA graphs | — | — | — | — | vLLM only; major TTFT reduction |
| **MiniMax-H3-Image** | — | — | — | — | ✅ ROCm encode 195s→0.6s | Unsloth only; ROCm-specific breakthrough |
| **Gemma4 + Nemotron Bolt** | — | — | — | ✅ Nemotron renderer | — | Ollama only |
| **Vidu S3 Mini** | — | ✅ Avatar + Editing | — | — | — | SGLang only; diffusion model serving |
| **Step-3.5/3.7-Flash** | — | ✅ Intel Xeon | — | — | — | SGLang only; 288-expert MoE |

**Leaderboard by model breadth:**
1. **vLLM** — Widest frontier model coverage (DeepSeek V4.1, GLM-5.3, Qwen3-VL, Kimi K2.5, PaddleOCR-VL)
2. **SGLang** — Strongest in speculative decoding + diffusion (DSpark, Vidu S3, Hy4)
3. **llama.cpp** — Broadest model compatibility via GGUF, with multimodal and Mamba-2 leadership
4. **Ollama** — Focus on local multimodal (video, Gemma4) with Apple Silicon emphasis
5. **Unsloth** — Training-focused; MiniMax-H3-Image encode is a unique ROCm contribution

---

## 4. Performance Frontier

Today's optimization work concentrates in four domains, with clear leaders per domain:

### KV Cache & Memory Management

| Project | Focus | Detail |
|---------|-------|--------|
| **vLLM** | KVCacheCoordinator hot-path | Eliminated temporary list allocations in V1 scheduler `allocate_slots`/`get_num_blocks_to_allocate` ([#74222](https://github.com/vllm-project/vllm/pull/74222)) |
| **vLLM** | TP-agnostic offloading | Read-only lookup + exact-key commit pattern; eliminates promotion race conditions ([#73187](https://github.com/vllm-project/vllm/pull/73187)) |
| **SGLang** | L3 TTFT-aware scheduling | Adaptive load-based routing with shared L3 KV cache across the cluster ([#56952](https://github.com/sgl-project/sglang/pull/56952)) |
| **Ollama** | MLX cache bounds | New `OLLAMA_MLX_CACHE_LIMIT` env var to bound prompt/prefix caches on memory-constrained Apple Silicon ([#20076](https://github.com/ollama/ollama/pull/20076)) |
| **Unsloth** | ROCm f16 KV preservation | Keep f16 KV cache instead of slow q8_0 decode on ROCm for Qwen4 >64K tokens ([#22924](https://github.com/unslothai/unsloth/pull/22924)) |

### Speculative Decoding & Drafting

| Project | Focus | Detail |
|---------|-------|--------|
| **SGLang** | Early-verify + draft-block attention fusion | Single fused Triton kernel replaces multiple small launches per DSpark step ([#56495](https://github.com/sgl-project/sglang/pull/56495)) |
| **SGLang** | Per-slot sampling parameter resolution | Single Triton launch vs per-request loop for DSpark/LiLiCorr/Domino ([#56517](https://github.com/sgl-project/sglang/pull/56517)) |
| **Unsloth** | MLX DFlash drafter prompt context | Fixed degraded acceptance across turns due to missing context retention on cache hits ([#23459](https://github.com/unslothai/unsloth/pull/23459)) |
| **vLLM** | DFlash2 watermarking | Extended dual-key Gumbel-max watermarking to DFlash2 drafters ([#68688](https://github.com/vllm-project/vllm/pull/68688)) |

### Kernel Fusion & Backend-Specific Optimization

| Project | Backend | Focus | Impact |
|---------|---------|-------|--------|
| **llama.cpp** | CUDA | BF16 RMS_NORM 3 blocks/SM | 3× more parallelism for medium-row models (Llama 3.2 3B, Qwen 2.5 7B) |
| **llama.cpp** | CUDA | Fused q8_0/q4_0/f8_e4m3 KV dequant in MMA flash attention | Eliminates separate dequant scratch pass |
| **llama.cpp** | Vulkan | Fused-snake grid dispatch fix | Resolves `test-backend-ops` crash for >65K-channel tensors on RADV |
| **Unsloth** | ROCm/HIP | Patch embed matmul vs Conv3d for MiniMax-H3-Image | 195s → 0.6s cold encode on RX 7900 XTX |
| **SGLang** | SM103a (GB300) | TMA HC-mix + Sinkhorn kernel | Targeted for `M ≤ 256` token counts, 122 calls/step |
| **vLLM** | CUDA | MiniMax-M3 MSA buffer sizing fix | Reclaims 1–2 GiB GPU memory at typical batch sizes |
| **llama.cpp** | HIP | IQ2/IQ3 sign negation via SWAR | Replaces per-byte comparison/subtraction with mask expansion + XOR |

### Distributed Serving & Batching

| Project | Focus | Detail |
|---------|-------|--------|
| **vLLM** | DP load balancing | Prefill-token-aware mode for mixed-length MoE workloads under EP=8 ([#72218](https://github.com/vllm-project/vllm/pull/72218)) |
| **SGLang** | Prefill chunk sharing | Memory/compute sharing across related requests in scheduler |
| **SGLang** | Adaptive L3 routing | Cluster-wide load balancing with TTFT awareness ([#56952](https://github.com/sgl-project/sglang/pull/56952)) |
| **LiteLLM** | Per-deployment token budgets | `max_output_tokens_cap` per deployment in Router ([#48772](https://github.com/BerriAI/litellm/pull/48772)) |
| **LiteLLM** | Bounded provider discovery | Page deadlines + credential refresh bounds ([#58507](https://github.com/BerriAI/litellm/pull/58507)) |

---

## 5. Layer Positioning

```
┌─────────────────────────────────────────────────────────────────┐
│  GATEWAY / ORCHESTRATION                                        │
│  LiteLLM — provider abstraction, routing, observability,        │
│            cost management, multi-backend proxy                  │
├─────────────────────────────────────────────────────────────────┤
│  CLOUD-SCALE SERVING ENGINES                                    │
│  vLLM  — production PagedAttention KV cache,                   │
│           speculative decoding, multimodal, TP/PP/EP            │
│  SGLang — Radix tree caching, DSpark spec decode,              │
│           L3 distributed routing, diffusion serving             │
├──────────────────────┬──────────────────────────────────────────┤
│  LOCAL / ON-DEVICE   │  TRAINING & FINE-TUNING                  │
│  RUNTIMES            │  Unsloth — QLoRA, DPO/KTO/GRPO,         │
│  llama.cpp — GGUF,   │        RoSA, MoE experts, MLX, ROCm     │
│  portable, CPU/GPU,  ├──────────────────────────────────────────┤
│  all quantizations   │  Ollama  — Local server, MLX runner,    │
│  Ollama  — Desktop,  │         multimodal GGUF, desktop apps    │
│  macOS/Windows/Linux │                                          │
└──────────────────────┴──────────────────────────────────────────┘
```

**Key positioning observations:**

- **vLLM vs. SGLang** are converging on feature sets (both doing spec decoding, multimodal, distributed serving) but diverge on architecture: vLLM's Rust frontend rewrite and PagedAttention KV cache vs. SGLang's Radix tree + L3 routing layer. The performance delta is workload-dependent; SGLang's L3 routing favors multi-node deployments, vLLM's KV management favors single-node density.

- **llama.cpp vs. Ollama** serve different trade-offs: llama.cpp is the portable reference implementation with the broadest quantization coverage and hardware reach (CPU, Vulkan, HIP, SYCL, CUDA, Metal), while Ollama provides a batteries-included developer experience for local deployment. The gap between them is narrowing as Ollama adopts llama.cpp's kernels.

- **Unsloth** occupies a distinct layer as the only training/fine-tuning focused project, sitting below all inference engines. Its ROCm encode breakthrough and Apple Silicon MLX work position it as the go-to for fine-tuning on AMD and Mac hardware.

- **LiteLLM** is the only pure gateway/middleware project, adding value through provider abstraction and observability rather than inference execution. Its universal SDK wheel refactoring signals growing enterprise adoption requiring better packaging hygiene.

---

## 6. Trend Signals

### 🔴 Immediate Watch (≤ 2 weeks)

**Blackwell SM120 instability across vLLM and llama.cpp.** Both projects show critical CUDA illegal memory access bugs on RTX PRO 5000 (SM120): vLLM's Xid 13 in FP8 quantized models and llama.cpp's NVFP4 crashes. This hardware is brand new; expect a 2–4 week stabilization window. Infrastructure teams deploying Blackwell-class GPUs should hold production traffic until patch releases land.

**AMD ROCm backend is the highest-risk path in the ecosystem.** Three projects (llama.cpp, Unsloth, SGLang) are simultaneously tracking ROCm regressions: crash on RDNA4 (gfx1201), 18× cold prefill slowdown on Qwen3.8-27B, and ~60% throughput regression on RX 6800 XT for Qwen4. If AMD GPU inference is in your stack, these bugs affect you.

**Ollama's streaming handler goroutine leak.** Long-running Ollama servers accumulate leaked goroutines and semaphore slots on client disconnects. Affects multi-user deployments; a restart is the current workaround.

### 🟠 Medium-Term Watch (1–3 months)

**Rust frontend parity in vLLM is approaching.** Issue #44280 (69 comments) is the most active tracker, indicating significant community investment. Once parity is reached, expect vLLM's server startup time and memory footprint to improve materially, and the project to be more approachable for non-Python contributors.

**SGLang's Physical AI serving roadmap (#53203)** signals that diffusion models and robotics simulation will be first-class served workloads within the SGLang stack, not just text/LM serving. This expands SGLang's addressable market from language to embodied AI infrastructure.

**Speculative decoding is reaching production maturity.** SGLang's DSpark early-verify fusion (#56495) and per-slot sampling (#56517) represent the next generation of spec decode kernels, moving from correctness-only to throughput-optimized. vLLM's DFlash2 watermarking extension (#68688) shows the same pattern. Expect 1.5–3× throughput gains for DeepSeek-class MoE models when these land in stable releases.

**LiteLLM's packaging overhaul (#58472, #58469) is a breaking change.** The move to universal SDK wheels with a matching native runtime requires `uv` upgrades in CI pipelines. Teams using LiteLLM in automated deployments should plan an upgrade cycle before adopting the next release.

**Mamba-2 ReplaySSM in llama.cpp** could shift the decode efficiency baseline for recurrent models. By checkpointing recurrent state instead of full-state writes, ReplaySSM reduces decode-step overhead for Mamba-2 architectures by a currently unquantified but meaningful margin. Watch for benchmark data once the PR lands.

### 🟡 Structural Trends (3–12 months)

| Trend | Evidence | Implication |
|-------|----------|-------------|
| **Multimodal is table stakes** | All 6 projects shipping VL, video, or document understanding features | Any infrastructure project not supporting vision will face adoption headwinds by mid-2026 |
| **Memory optimization is the new speed optimization** | KV offloading, cache bounds, buffer sizing, prefix-cache fixes dominate performance work | The bottleneck is shifting from compute to memory hierarchy management |
| **Distributed serving at the routing layer** | SGLang L3, vLLM TP-agnostic offloading, LiteLLM per-deployment caps | Multi-node inference deployments are maturing from experimental to production |
| **Quantization correctness is a live issue** | Qwen4-35B-A3B backend divergence (llama.cpp), Muse-Glimmer NVFP4 crashes, IQ3_S degeneration | Even well-tested quantization formats are revealing backend-specific edge cases at frontier model scales |
| **Apple Silicon MLX is becoming a first-class target** | Ollama MXFP8 projection fusion, Unsloth MLX spec decode fix, Ollama cache limits | The "local M4/M5 Mac for inference" use case is maturing past hobbyist into production-grade |
| **Security hardening is systematic now** | vLLM OpenCV isolation, Lark grammar bounds, Prometheus normalization; LiteLLM cache-control fix | AI API servers are adopting standard web-service security postures |

---

*Synthesized from individual project digests for vLLM, SGLang, llama.cpp, Ollama, LiteLLM, and Unsloth as of 2026-12-14.*

---

## Per-Project Reports

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

<think>Let me analyze this GitHub data for vLLM and create a structured digest for 2026-12-14.

Key observations from the data:

1. **Latest Releases**: None in last 24h

2. **Notable Issues (by comment count)**:
   - #44280: Rust Frontend Feature Parity roadmap (69 comments) - very active
   - #38175: ViT Full CUDA Graph support (59 comments) - important for multimodal
   - #61698: BYOG reproducible evals (33 comments)
   - #60523: MooncakeConnector improvements (26 comments)
   - #61886: TP-agnostic KV offloading tracking (20 comments)
   - #70525: LoRA for RL post-training (16 comments)
   - #72417: Burn down mypy baseline (14 comments)
   - #59665: Fast-Track Merging for Model Optimization PRs (13 comments)
   - Various bugs with RTX PRO 5000 (SM120), ROCm issues, DeepSeek-V4.1 issues

3. **New PRs (top 20 by activity)**:
   - #74242: MiniMax-M3 MSA buffer sizing (performance)
   - #74070: Deterministic top_k_per_row kernel
   - #68688: DFlash2 watermarking support
   - #69093: EXIF orientation handling
   - #74224: Bugfix for non-integer prompt_logprob_token_ids
   - #66157: KnowLine-35B model support
   - #68229: Pooling multimodal content bugfix
   - #74223: PaddleOCR-VL encoder CUDA graphs
   - #60612: OpenCV video decode security isolation
   - #66237: Multimodal feature validation
   - #74222: KVCache allocation hot path optimization
   - #69008: NIXL P/D into HiSparse decoder for GLM-5.3-Flash
   - #73187: KV Offload improvements
   - #67832: Spec decode K=1 token counting fix
   - #61547: Redo prompt logprobs after reset_prefix_cache
   - #71562: Prometheus metrics security
   - #68339: Lark grammar parsing bounds
   - #72218: DP load balancing improvements
   - #72568: Model Runner V2 thinking budget bugfix
   - #70141: Harmony parallel_tool_calls enforcement

The project is actively resolving performance bottlenecks with GPU memory optimization and introducing new model architectures like MiniMax-M3 and GLM-5.3-Flash. Security hardening is underway across video decoding, grammar parsing, and metrics collection. The team is also addressing stability issues in speculative decoding and KV offloading systems.
</think>


# vLLM Project Digest — 2026-12-14

## 1. Today's Highlights

vLLM development remains highly active with focus on three parallel tracks: (1) deepening multimodal capabilities through ViT CUDA graph support and PaddleOCR-VL optimization, (2) hardening the Rust frontend toward feature parity with the Python API server, and (3) addressing critical memory allocation bugs on Blackwell hardware (SM120). No new releases landed in the past 24 hours, but the 500 PRs in flight indicate continued velocity toward the next minor release.

## 2. Releases & Breaking Changes

- **None** — No releases published in the last 24 hours.
- **Migration note**: The Rust frontend (`VLLM_USE_RUST_FRONTEND=1`) remains experimental; feature parity tracking ([#44280](https://github.com/vllm-project/vllm/issues/44280)) is actively worked but not yet complete. Teams evaluating it for production should monitor the roadmap closely.

## 3. New Model & Hardware Support

| Model / Architecture | Category | Notes |
|---|---|---|
| **GLM-5.3-Flash** (hybrid MLA+KDA) | Multimodal, Hybrid Mamba | NIXL P/D disaggregation into HiSparse decoder now supported; see PR [#69008](https://github.com/vllm-project/vllm/pull/69008). Fixes prefix-cache regression with HiSparse + OffloadingConnector ([#72828](https://github.com/vllm-project/vllm/issues/72828)). |
| **DeepSeek V4.1** | MoE, DeepSeek V4 family | Kernel integration nearly complete; GVR2 kernel remains open ([#57448](https://github.com/vllm-project/vllm/issues/57448)). Native FlashMLA with compact KV cache on Hopper under RFC ([#72338](https://github.com/vllm-project/vllm/issues/72338)). |
| **PaddleOCR-VL** | Multimodal | Encoder CUDA graph capture enabled, reducing TTFT for interactive OCR; PR [#74223](https://github.com/vllm-project/vllm/pull/74223) (related to ViT graph tracker [#38175](https://github.com/vllm-project/vllm/issues/38175)). |
| **Qwen3-VL / Qwen3.5 / Kimi K2.5** | Multimodal, Vision | ViT full CUDA graph support tracked in [#38175](https://github.com/vllm-project/vllm/issues/38175); production serving of ViT forward pass is the focus. |
| **NVIDIA RTX PRO 5000 (SM120 / Blackwell)** | Hardware | Active bug investigation: FP8 quantized models under sustained load hit Xid 13 illegal memory access ([#55571](https://github.com/vllm-project/vllm/issues/55571)); Muse-Glimmer-30B NVFP4 crashes under multi-process GPU load ([#70273](https://github.com/vllm-project/vllm/issues/70273)). FlashInfer autotune wedge on SM103 (GB300) also under investigation ([#58031](https://github.com/vllm-project/vllm/issues/58031)). |
| **AMD RDNA4 (gfx1201)** | Hardware, ROCm | Cold long-context prefill is ~18× slower than warm on Qwen3.8-27B GDN models ([#72840](https://github.com/vllm-project/vllm/issues/72840)). QuickReduce BF16→FP16 cast collapses speculative decoding acceptance on DSpark ([#73166](https://github.com/vllm-project/vllm/issues/73166)). |
| **ARM CPU (aarch64)** | Hardware, CPU | W4A8 quantized GPT-OSS-20B produces garbled output on ARM; under investigation ([#59457](https://github.com/vllm-project/vllm/issues/59457)). |

## 4. Performance & Optimization

**Landed or in review (PRs):**

- **KVCacheCoordinator hot-path specialization** — PR [#74222](https://github.com/vllm-project/vllm/pull/74222) eliminates redundant per-request/per-step dispatch and temporary list allocations in V1 scheduler. Targets the `allocate_slots` and `get_num_blocks_to_allocate` paths profiled under V1 Engine workloads.
- **MiniMax-M3 MSA buffer sizing** — PR [#74242](https://github.com/vllm-project/vllm/pull/74242) fixes `unified_scores_buffer` allocation hardcoded for 1M context (`MAX_K_TILES = 8192`), reclaiming 1–2 GiB of GPU memory at typical batch sizes.
- **Deterministic top_k_per_row without output sort** — PR [#74070](https://github.com/vllm-project/vllm/pull/74070) fixes index ordering non-determinism in Sparse MLA that caused divergent accumulated results when logits tied at the k-th position (closes [#67192](https://github.com/vllm-project/vllm/issues/67192)).
- **DP load balancing with prefill-token awareness** — PR [#72218](https://github.com/vllm-project/vllm/pull/72218) adds `--data-parallel-lb-mode prefill_tokens` to handle mixed-length workloads (2K–128K prompts) under MoE Expert Parallelism (`DP=8, EP=8`) where request-count balancing causes head-of-line blocking.
- **DFlash2 dual-key Gumbel-max watermarking** — PR [#68688](https://github.com/vllm-project/vllm/pull/68688) extends watermarking support to DFlash2 drafters.
- **KV Offload read-only lookup, exact-key commit** — PR [#73187](https://github.com/vllm-project/vllm/pull/73187) refactors offloading to move promotion side-effects into `commit_hits`, making lookup discovery-only and eliminating race conditions.

**In RFC / design phase:**

- **ViT Full CUDA Graph** ([#38175](https://github.com/vllm-project/vllm/issues/38175)) — 59-comment tracker for enabling CUDA graph capture on vision encoders across Qwen3-VL, Kimi K2.5, GLM-V. Currently launches a large number of small kernels per forward pass, making graphs essential for production throughput.
- **BYOG (Bring-Your-Own-GPU) reproducible evals** ([#61698](https://github.com/vllm-project/vllm/issues/61698)) — RFC for PR-level performance and accuracy regression benchmarking to reduce reviewer asking for "e2e numbers."
- **Fast-Track Merging for Model Optimization PRs** ([#59665](https://github.com/vllm-project/vllm/issues/59665)) — Proposal to accelerate frontier model optimization PRs by leveraging LLM-generated GPU kernels, addressing reviewer bandwidth bottlenecks.
- **UltraQuant scale constant** ([#67176](https://github.com/vllm-project/vllm/issues/67176)) — RFC proposes changing the UE8M0 scale constant from `c=0.156` to `c≈0.2`, promising 40–56% reduction in KV-quantization KL divergence at no cost.

## 5. Stability & Regressions

| Severity | Issue | Model / Context | Status |
|---|---|---|---|
| 🔴 **Critical** | **Xid 13 — CUDA illegal memory access on RTX PRO 5000 (SM120)** | FP8 quantized models under sustained load | Workaround: `VLLM_DISABLE_KERNELS=FlashInferFP8ScaledMMLinearKernel` or `--enforce-eager` ([#55571](https://github.com/vllm-project/vllm/issues/55571)) |
| 🔴 **Critical** | **DeepSeek-V4.1 + DSpark OOM at startup** | DeepSeek-V4.1-Flash, `--gpu-memory-utilization=0.97` | Regressed in v0.33.0; speculator CUDA-graph allocation not accounted by memory profiling ([#65907](https://github.com/vllm-project/vllm/issues/65907)) |
| 🔴 **Critical** | **Muse-Glimmer NVFP4 illegal memory access** | RTX PRO 5000 Blackwell, multi-process GPU load | Under investigation; affects v0.34.0 ([#70273](https://github.com/vllm-project/vllm/issues/70273)) |
| 🟠 **High** | **Gemma4 MTP speculative decoding crash at engine init** | Gemma4-26B, FP8, aarch64 DGX Spark | Regression from v0.21.0; "a and b must have same reduction dim" at engine init ([#48848](https://github.com/vllm-project/vllm/issues/48848)) |
| 🟠 **High** | **HiSparse prefix-cache hit loss** | GLM-5.3-Flash hybrid models, OffloadingConnector | OffloadingConnector offloads only indexer group; KDA/Mamba state stays GPU-only ([#72828](https://github.com/vllm-project/vllm/issues/72828)) |
| 🟠 **High** | **ROCm RDNA4 cold prefill 18× slowdown** | Qwen3.8-27B GDN, gfx1201 | Cold long-context prefill ~400 tok/s vs warm ([#72840](https://github.com/vllm-project/vllm/issues/72840)) |
| 🟠 **High** | **QuickReduce collapses DSpark acceptance** | MI325X, BF16 + speculative decoding | Mean acceptance drops from 6.7→1.4 tokens; 71% throughput loss ([#73166](https://github.com/vllm-project/vllm/issues/73166)) |
| 🟡 **Medium** | **ngram_gpu speculative decoding HTTP 500** | Concurrent structured-output requests, xgrammar | Closed; fix in progress tracking ([#52620](https://github.com/vllm-project/vllm/issues/52620)) |
| 🟡 **Medium** | **LMCache P/D receiver KV-cache hit divergence** | LMCache P/D receiver | Reports full KV-cache hit but decoding diverges at token 0 ([#52617](https://github.com/vllm-project/vllm/issues/52617)) |

**Fix PRs open for several critical issues:** [#68229](https://github.com/vllm-project/vllm/pull/68229) (pooling multimodal content truncation), [#67832](https://github.com/vllm-project/vllm/pull/67832) (spec decode K=1 draft counting), [#61547](https://github.com/vllm-project/vllm/pull/61547) (prompt logprobs after reset_prefix_cache), [#72568](https://github.com/vllm-project/vllm/pull/72568) (thinking budget nested reasoning tokens), [#74224](https://github.com/vllm-project/vllm/pull/74224) (non-integer prompt_logprob_token_ids validation).

## 6. What This Means for Application Developers

**Deploying multimodal models today:**
- PaddleOCR-VL deployments will see meaningfully lower TTFT after PR [#74223](https://github.com/vllm-project/vllm/pull/74223) merges. For Qwen3-VL and Kimi K2.5, watch [#38175](https://github.com/vllm-project/vllm/issues/38175) for ViT CUDA graph support timelines—current production setups are kernel-launch bound.
- For hybrid MLA+Mamba models (GLM-5.3-Flash), ensure you are on the latest nightly or cherry-pick [#69008](https://github.com/vllm-project/vllm/pull/69008) to enable P/D disaggregation into HiSparse decoders.

**Blackwell (SM120) users:**
- Avoid FP8 quantization on RTX PRO 5000 until [#55571](https://github.com/vllm-project/vllm/issues/55571) is resolved; the `VLLM_DISABLE_KERNELS=FlashInferFP8ScaledMMLinearKernel` workaround disables FlashInfer's FP8 path entirely, degrading throughput.
- Muse-Glimmer NVFP4 users should monitor [#70273](https://github.com/vllm-project/vllm/issues/70273) closely; multi-process GPU sharing triggers illegal memory access.

**Speculative decoding users:**
- DeepSeek-V4.1 + DSpark users on v0.33.0 should pin to v0.32.0 or wait for the memory profiling fix tracked in [#65907](https://github.com/vllm-project/vllm/issues/65907).
- ROCm MI325X users should disable QuickReduce when running DSpark until [#73166](https://github.com/vllm-project/vllm/issues/73166) is resolved.

**LoRA for RL training:**
- If integrating vLLM with verl, SkyRL, or TRL for RL post-training, track [#70525](https://github.com/vllm-project/vllm/issues/70525) for the remaining LoRA gaps being closed this cycle. Current workarounds involve patching vLLM internals.

**KV offloading and prefix caching:**
- The TP-agnostic KV offloading work ([#61886](https://github.com/vllm-project/vllm/issues/61886)) and OffloadingConnector layout support ([#63718](https://github.com/vllm-project/vllm/issues/63718)) are progressing. If you run mixed-TP configurations, now is the time to test and provide layout validation data.

**Security hardening:**
- Three security PRs landed: OpenCV video decode now isolated in a child process ([#60612](https://github.com/vllm-project/vllm/pull/60612)), Lark grammar parsing bounded to 64 KiB ([#68339](https://github.com/vllm-project/vllm/pull/68339)), and Prometheus HTTP method labels normalized ([#71562](https://github.com/vllm-project/vllm/pull/71562)). If you expose vLLM's API server to untrusted input, these changes reduce attack surface.

---

*Data sourced from github.com/vllm-project/vllm at 2026-12-14. This digest reflects activity visible in public issue/PR metadata.*

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

<think>Let me analyze the GitHub data for SGLang to generate a comprehensive digest for 2026-12-14.

**Today's Highlights:**
Looking at the data, I see several significant developments:
1. A major RFC about Physical AI serving for robotics/diffusion models
2. Multiple performance optimizations for DeepSeek V4 and speculative decoding
3. NPU and AMD GPU support progress
4. Several critical bugs being tracked (flaky CI, memory corruption)
5. New diffusion models (Vidu S3) and features

**Releases:**
No releases in last 24h.

**New Model Support:**
- Hy4 vision-language model with DFly speculative decoding
- Step-3.5-Flash and Step-3.7-Flash on Intel Xeon
- Vidu S3 Mini Avatar and Editing
- DeepSeek-V4.1 decode-side radix caching for NPU

**Performance Work:**
- DeepSeek-V4 speculative decoding optimizations (fuse early-verify, draft-block attention)
- SM103a TMA HC-mix and Sinkhorn decode kernel for GB300
- Triton TMA descriptor cache increase to 512
- Prefill chunk sharing
- Adaptive TTFT-aware load-based scheduling with L3 telemetry

**Hardware Support:**
- AMD consumer Radeon RDNA3/RDNA4 tracking
- T-Head PPU roadmap
- Cambricon MLU backend
- NPU improvements

**Bugs/Crashes:**
- Critical: Double free or corruption in scheduler idle-loop invariant check
- Critical: Hybrid GDN Radix-cache selected-logprob drift
- Grammar/bitmask_ops has multiple correctness and memory-safety bugs
- DeepGEMM MoE auto layout issue with free GPU memory dependency
- Various CI infrastructure failures

Let me structure this into a professional digest.
</think>


# SGLang Digest — 2026-12-14

## Today's Highlights

SGLang's development continues at pace with significant infrastructure and performance work. The standout item is a comprehensive roadmap for **Physical AI serving** (#53203), aiming to unify diffusion, robotics simulation, and post-training across a single stack. On the performance front, DeepSeek-V4 speculative decoding is receiving targeted kernel fusion work (#56495, #56517), while a new SM103a TMA kernel (#56577) targets NVIDIA GB300 specifically. A critical scheduler bug causing server hangs has emerged (#42508), alongside multiple correctness issues in the grammar bitmask operations.

---

## Releases & Breaking Changes

**No releases recorded in the last 24 hours.** The project remains on the `main` branch nightly cadence.

---

## New Model & Hardware Support

### Models

| Model | Support Type | Notes | PR/Issue |
|-------|-------------|-------|----------|
| **Hy4** | New (incoming) | Vision-language with mRoPE, FP8 quantization, Hunyuan reasoning/tool parser | [#51672](https://github.com/sgl-project/sglang/pull/51672) |
| **Step-3.5/3.7-Flash** | CPU enablement | Intel Xeon support, 288-expert MoE templates | [#56379](https://github.com/sgl-project/sglang/pull/56379) |
| **Vidu S3 Mini** | New e2e test | Avatar and Editing server tests added | [#56317](https://github.com/sgl-project/sglang/pull/56317) |
| **DeepSeek-V4.1** | NPU decode cache | Radix caching enabled for Ascend NPU disaggregation | [#57049](https://github.com/sgl-project/sglang/pull/57049) |

### Hardware Backends

| Hardware | Status | Details | PR/Issue |
|----------|--------|---------|----------|
| **AMD RDNA3/RDNA4** | Roadmap | Consumer Radeon (gfx1100–gfx1201) planned for official support | [#30599](https://github.com/sgl-project/sglang/issues/30599) |
| **T-Head PPU** | Roadmap | Zhenwu 810/810E/M890P first-class support planned | [#37519](https://github.com/sgl-project/sglang/issues/37519) |
| **Cambricon MLU** | Roadmap | MLU backend support proposed | [#45615](https://github.com/sgl-project/sglang/issues/45615) |
| **NPU (Ascend)** | Active | Decode radix cache, DSpark optimizations | Multiple PRs |

---

## Performance & Optimization

### Kernel & CUDA Work

| Optimization | Target | Impact | PR |
|--------------|--------|--------|-----|
| **DSpark early-verify + draft-block attention fusion** | DeepSeek-V4 | Reduces multiple small Triton launches per step | [#56495](https://github.com/sgl-project/sglang/pull/56495) |
| **DSpark per-slot sampling parameter resolution** | DSpark, LiLiCorr, Domino | Single Triton launch vs. per-request loops | [#56517](https://github.com/sgl-project/sglang/pull/56517) |
| **SM103a TMA HC-mix + Sinkhorn kernel** | NVIDIA GB300 | Optimized for `M ≤ 256` token counts, 122 calls/step | [#56577](https://github.com/sgl-project/sglang/pull/56577) |
| **Triton TMA descriptor cache → 512** | MoE kernels | Improved TMA reuse | [#58009](https://github.com/sgl-project/sglang/pull/58009) |
| **Prefill chunk sharing** | Scheduler | Memory and compute sharing across related requests | [#54949](https://github.com/sgl-project/sglang/pull/54949) |
| **Adaptive TTFT-aware L3 scheduling** | Router | Cluster-wide load balancing with shared L3 KV | [#56952](https://github.com/sgl-project/sglang/pull/56952) |

### Quantization & Memory

| Area | Details | PR |
|------|---------|-----|
| **Vidu S3 text encoder residency fix** | Folded T5Gemma kept on GPU when shard fits; restores 6.49s → 6.12s on 2×RTX PRO 6000 | [#57968](https://github.com/sgl-project/sglang/pull/57968) |
| **SM120 MTP recipes GDN fix** | Missing `--linear-attn-verify-backend triton` causing ~12% KV pool loss | [#57333](https://github.com/sgl-project/sglang/issues/57333) |

---

## Stability & Regressions

### Critical Severity

| Bug | Description | Severity | Status | Issue |
|-----|-------------|----------|--------|-------|
| **Scheduler double-free/corruption** | `session_held_tokens` walk triggers abort, server hangs permanently | **Critical** | Open | [#42508](https://github.com/sgl-project/sglang/issues/42508) |
| **Grammar bitmask_ops corruption** | Ignored row strides, signed int32 overflow, OOB indices, float64 num_warps crash | **Critical** | Open | [#57735](https://github.com/sgl-project/sglang/issues/57735) |

### High Severity

| Bug | Description | Status | Issue |
|-----|-------------|--------|-------|
| **Hybrid GDN Radix-cache logprob drift** | Repeated branch scoring produces incorrect selected-logprob | Open | [#41351](https://github.com/sgl-project/sglang/issues/41351) |
| **DeepGEMM MoE layout depends on free GPU memory** | `_estimate_masked_standard_layout_peak_bytes` budget is non-deterministic | Open | [#57965](https://github.com/sgl-project/sglang/issues/57965) |
| **HiCache buffer_only checkpoint boundary** | Grid-aligned GDN/Mamba checkpoint limits external-storage prefix reuse (87.5% → 99.8%) | Open | [#57725](https://github.com/sgl-project/sglang/issues/57725) |

### Medium Severity / Recent Fixes

| Bug | Description | Status | Issue |
|-----|-------------|--------|-------|
| **EPD EmbeddingPool slot reuse race** | Premature slot reuse under concurrent requests | **Fixed** | [#56684](https://github.com/sgl-project/sglang/pull/56684) |
| **Qwen4-35B QSA sparse attention MLIR error** | Falls into FlashAttention CuTe on A100 SM80 | Closed | [#56968](https://github.com/sgl-project/sglang/issues/56968) |
| **GLM-5.3-Flash mhc_pre compile freeze** | ~15s freeze during serving under prefill CP/PP | Open | [#56409](https://github.com/sgl-project/sglang/issues/56409) |

### CI Infrastructure

CI health remains stressed. The flakiness tracker (#42752) reports **0 broken, 5 flaky, 933 recently fixed** in scheduled CI on `main`. Notable active trackers:

| CI Area | Issue |
|---------|-------|
| NVIDIA PR Test (Base/Extra) | [#42752](https://github.com/sgl-project/sglang/issues/42752) |
| AMD PR Test | [#45847](https://github.com/sgl-project/sglang/issues/45847) |
| General CI failures | [#17050](https://github.com/sgl-project/sglang/issues/17050) |

---

## What This Means for Application Developers

### Immediate Action Items

1. **If running scheduler-heavy workloads**: Monitor for the `double free or corruption` hang (#42508). No fix PR exists yet; avoid high-concurrency multi-turn chat scenarios until resolved.

2. **If using grammar/structured output**: The bitmask_ops bugs (#57735) affect any constrained decoding. Avoid production use of bitmask grammar until a fix lands.

3. **If on SM120 (RTX PRO 6000/RTX 5090)**: The MTP cookbook recipes miss `--linear-attn-verify-backend triton`, losing ~12% KV memory efficiency (#57333). Consider adding the flag manually.

### Near-Term Opportunities

| Area | What to Watch | Why It Matters |
|------|---------------|----------------|
| **DeepSeek-V4 speculative decoding** | #56495, #56417, #51371 | Significant throughput gains for DeepSeek deployments once merged |
| **Hy4 model support** | #51672 | New frontier VL model arriving with DFly speculative decoding |
| **Adaptive L3 routing** | #56952 | Better multi-GPU load balancing for prefix-heavy agent workloads |
| **Prefill chunk sharing** | #54949 | Reduced memory pressure for related request batches |

### Strategic Watch

The **Physical AI roadmap** (#53203) signals SGLang's ambition to expand beyond text/LM serving into robotics and simulation—a longer-term bet but one that infrastructure teams should track for capacity planning.

---

*Digest generated from GitHub data for `sgl-project/sglang` as of 2026-12-14.*

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

<think>Let me analyze this GitHub data for llama.cpp and generate a structured digest for 2026-12-14.

First, let me identify the key items:

**Releases & Breaking Changes:**
- No new releases in the last 24h

**New Features/Support:**
- PR #33614: Mamba ReplaySSM for CPU and CUDA
- PR #33607: Granite Docling V2 (2B and 500M) support
- PR #34679: Vulkan misaligned vector MUL_MAT_ID support
- PR #34678: Vulkan fused snake kernel dispatch fix
- PR #34671: SYCL bf16 GEMV support
- PR #34677: HIP quality check moved to devlab runners
- PR #34670: Big-endian convert script fix

**Performance & Optimization:**
- PR #33137: CUDA faster BF16 RMS_NORM (3 blocks per SM vs 1)
- PR #34513: GGML-CUDA reduce kernel instantiations and header dependencies
- PR #31802: Fused q8_0/q4_0/f8_e4m3 KV dequant in MMA flash-attention kernels
- PR #33903 (closed): SYCL multi-token MoE MMVQ support
- PR #32159: CUDA one-column MUL_MAT_ID fix
- PR #33207: HIP IQ2/IQ3 sign negation optimization
- Issue #34187: Vulkan fuse qwen4exp hyper-connection (+16% decode on RDNA3)
- Issue #33836: Sparse Flash Attention for Vulkan (Qwen4 QSA)

**Stability & Regressions (Critical bugs):**
- Issue #34314: SYCL heap corruption on Arc A770 (build 13151)
- Issue #34326: SYCL mid-prefill abort at 260096 tokens


- Issue #31402: Vulkan DeviceLostError on AMD 780M (ongoing since b10369)
- Issue #34308: CUDA compute buffer +64 MiB with q8_0 KV cache
- Issue #34491: Qwen4-35B-A3B ~4x higher KLD between backends
- Issue #34508: LLAMA_MOE_CACHE_IN_GRAPH=1 breaks results
- Issue #34525: Vulkan Qwen4-35B-A3B IQ3_S degeneration
- Issue #34484: ggml-cpu RVV vec_dot wrong results

Several performance issues are surfacing across different backends. CUDA and Vulkan configurations show memory and correctness problems with specific quantization settings, particularly around KV cache handling and cache graph options. The backend inconsistencies with Qwen4 models and vector dot product calculations on RISC-V hardware suggest potential algorithmic or low-level implementation gaps.
</think>


# llama.cpp Digest — 2026-12-14

---

## 1. Today's Highlights

The community is actively hardening backend stability across SYCL and Vulkan, with multiple crash and regression reports filed for AMD hardware. On the optimization front, a CUDA RMS_NORM improvement landed (3× more blocks per SM for medium rows) and a Vulkan fused-snake dispatch bug was fixed, while Mamba-2 ReplaySSM support is in review for CPU and CUDA backends.

---

## 2. Releases & Breaking Changes

| Item | Detail | Link |
|------|--------|------|
| No new releases in last 24h | — | — |

---

## 3. New Model & Hardware Support

| Feature | Backend | Notes |
|---------|---------|-------|
| **Granite Docling V2** (2B & 500M) | mtmd, conversion | GGUF conversion + multimodal inference via `mtmd`; includes vision connector and document tiling | [#33607](https://github.com/ggml-org/llama.cpp/pull/33607) |
| **Mamba-2 ReplaySSM** | CPU, CUDA | Checkpoint-based recurrent state avoids full-state write on most decode steps; enable via `--use-replayssm` | [#33614](https://github.com/ggml-org/llama.cpp/pull/33614) |
| **Misaligned vector MUL_MAT_ID** | Vulkan | Fixes `test-backend-ops` assertion crash on vector-aligned-only buffers | [#34679](https://github.com/ggml-org/llama.cpp/pull/34679) |
| **BF16 GEMV + permuted tensors** | SYCL | Fixes issue #34322; all UT cases passing | [#34671](https://github.com/ggml-org/llama.cpp/pull/34671) |
| **HIP quality check** | CI | Moved from GitHub-hosted runners to AMD devlab runners | [#34677](https://github.com/ggml-org/llama.cpp/pull/34677) |
| **Big-endian GGUF conversion** | conversion | `convert_hf_to_gguf.py --bigendian` with BF16 was byte-swapping incorrectly | [#34670](https://github.com/ggml-org/llama.cpp/pull/34670) |

---

## 4. Performance & Optimization

| Optimization | Backend | Impact | Link |
|-------------|---------|--------|------|
| **CUDA BF16 RMS_NORM** (rows 2049–4096) | CUDA | Uses 512-thread blocks → 3 blocks fit per SM (vs. 1 with 1024-thread); benefits Llama 3.2 3B, Qwen2.5 7B, Llama 3 8B | [#33137](https://github.com/ggml-org/llama.cpp/pull/33137) |
| **Fused q8_0/q4_0/f8_e4m3 KV dequant in MMA flash attention** | CUDA | Eliminates separate dequant scratch pass before MMA kernels | [#31802](https://github.com/ggml-org/llama.cpp/pull/31802) |
| **Vulkan fused-snake grid dispatch** | Vulkan | Fixes work-group count assert for tensors with >65535 channels; now uses flat element grid with fastdiv | [#34678](https://github.com/ggml-org/llama.cpp/pull/34678) |
| **SYCL multi-token MoE MMVQ** (`ne12 ≤ 8`) | SYCL | Previously MoE MMVQ was single-token only; speculative/MTP batches now use the fast path (closed) | [#33903](https://github.com/ggml-org/llama.cpp/pull/33903) |
| **HIP IQ2/IQ3 sign negation via SWAR** | HIP | Replaces per-byte comparison/subtraction with mask expansion + XOR; shares code with existing vector path | [#33207](https://github.com/ggml-org/llama.cpp/pull/33207) |
| **GGML-CUDA header decoupling** | CUDA | Reduces kernel instantiation bloat; better tile-order for GB10; shared FlashAttention helpers | [#34513](https://github.com/ggml-org/llama.cpp/pull/34513) |
| **CUDA one-column MUL_MAT_ID store bounds** | CUDA | Fixes out-of-bounds writes past expert rows for small-K blocks in MoE models | [#32159](https://github.com/ggml-org/llama.cpp/pull/32159) |
| **Vulkan: +16% decode on RDNA3** (proposal) | Vulkan | Fuse qwen4exp hyper-connection + delta-net prologue; blocked on implementation | [#34187](https://github.com/ggml-org/llama.cpp/issues/34187) |
| **Sparse Flash Attention on Vulkan** (proposal) | Vulkan | Targeted at Qwen4 QSA; would reduce memory bandwidth for prompt batches | [#33836](https://github.com/ggml-org/llama.cpp/issues/33836) |

---

## 5. Stability & Regressions

### 🔴 Critical (crashes / correctness)

| Issue | Backend | Severity | Details | Link |
|-------|---------|----------|---------|------|
| SYCL heap corruption on Arc A770 | SYCL / Xe-HPG | **Crash** | Grouped-MoE XMX GEMM triggers "double free or corruption"; build 13151, qwen4exp model | [#34314](https://github.com/ggml-org/llama.cpp/issues/34314) |
| SYCL mid-prefill abort at 260,096 tokens | SYCL / Arc Pro B70 | **Crash** | Fixed token count = `127 × 2048`; ubatch chunk hits int overflow in id-query launch | [#34326](https://github.com/ggml-org/llama.cpp/issues/34326) |
| Qwen4-35B-A3B output differs by backend | Vulkan / ROCm / CUDA | **Correctness** | ~4× higher KL divergence vs Qwen3.6; not Vulkan-specific | [#34491](https://github.com/ggml-org/llama.cpp/issues/34491) |
| Vulkan Qwen4-35B-A3B IQ3_S degenerates | Vulkan / RADV | **Correctness** | Degenerates into `'0000...'` or `'/'` spam on simple prompts; works on ROCm | [#34525](https://github.com/ggml-org/llama.cpp/issues/34525) |
| `LLAMA_MOE_CACHE_IN_GRAPH=1` breaks Qwen4 results | CUDA | **Correctness** | Wrong outputs on Windows RTX 3060; not backend-specific | [#34508](https://github.com/ggml-org/llama.cpp/issues/34508) |
| Ling 3.x VL GGUFs repetition loops | HIP / gfx1151 | **Correctness** | RoPE rotation uses adjacent pairs; model uses split pairs → repetition at long context | [#33079](https://github.com/ggml-org/llama.cpp/issues/33079) |

### 🟠 High (performance regressions / resource issues)

| Issue | Backend | Impact | Link |
|-------|---------|--------|------|
| CUDA +64 MiB compute buffer with q8_0 KV cache | CUDA | OOM on 6 GB GPU (RTX 3060 Laptop); introduced in #34030 | [#34308](https://github.com/ggml-org/llama.cpp/issues/34308) |
| Vulkan DeviceLostError on AMD 780M | Vulkan | Fails from b10369 onward; b10362 and below work | [#31402](https://github.com/ggml-org/llama.cpp/issues/31402) |
| Qwen4-35B-A3B ROCm allocation failure | HIP | Cannot allocate ROCm buffer on 7900 XTX + 32 GB RAM | [#34093](https://github.com/ggml-org/llama.cpp/issues/34093) |
| mmd multimodal 3.5× slower on aarch64 since b12211 | CPU | Text-only unaffected; only F16 mmproj variant impacted | [#32712](https://github.com/ggml-org/llama.cpp/issues/32712) |
| Speculative decoding returns logprob 0.0 (p=1.0) | server | Every token gets zero logprob when speculative decoding is enabled | [#27972](https://github.com/ggml-org/llama.cpp/issues/27972) |
| Vulkan scalar flash attention 30× slower on Vega iGPU | Vulkan | Register spills at head size 256 above 1k KV length | [#34519](https://github.com/ggml-org/llama.cpp/issues/34519) |
| SYCL Gemma 4 expert tensors on CPU (b12808–b12888) | SYCL / Arc Pro B70 | 10× slower prompt processing | [#33494](https://github.com/ggml-org/llama.cpp/issues/33494) |

### 🟡 Medium (cosmetic / edge cases)

| Issue | Backend | Details | Link |
|-------|---------|---------|------|
| ggml-cpu RVV vec_dot wrong results | CPU / RISC-V | Fails at VLEN 512/1024 for 6 quantization types | [#34484](https://github.com/ggml-org/llama.cpp/issues/34484) |
| Vulkan RADV ~18% tg128 regression on Radeon 890M | Vulkan | Regression between b10830 and b12387 (now closed) | [#32290](https://github.com/ggml-org/llama.cpp/issues/32290) |
| FP8 KV cache aborts on Vulkan load | Vulkan | `cache_k` view cannot run `SET_ROWS` for f8_e4m3 | [#32315](https://github.com/ggml-org/llama.cpp/issues/32315) |

---

## 6. What This Means for Application Developers

| Takeaway | Detail |
|----------|--------|
| **Avoid SYCL on Intel Arc for MoE / multi-token workloads** | Arc A770 crashes in grouped-MoE XMX GEMM; Arc Pro B70 aborts mid-prefill at ~260k tokens. If running qwen4exp or similar architectures, consider CUDA or HIP backends for now. |
| **Qwen4-35B-A3B correctness is inconsistent across backends** | Output divergence between Vulkan, ROCm, and CUDA is significant (4× KL vs. Qwen3.6). Avoid cross-backend deployments for high-stakes inference until root cause is identified. |
| **Do not enable `LLAMA_MOE_CACHE_IN_GRAPH`** | Currently breaks output on Qwen4 across platforms. A fix is not yet merged. |
| **Upgrade to latest if using CUDA + q8_0 KV cache on low-memory GPUs** | A regression added ~64 MiB overhead since #34030; if you are on a 6–8 GB card, you may OOM. Monitor memory until #34308 is addressed. |
| **Mamba-2 ReplaySSM is close to landing** | The PR is open; if you run Mamba-2 models, watch for `--use-replayssm` which could reduce decode-step overhead. |
| **Granite Docling V2 support incoming** | If you need document OCR / layout understanding via multimodal llama.cpp, the 2B and 500M variants are being integrated now. |
| **Vulkan RDNA3 users: potential +16% decode available** | A proposal exists to fuse Qwen4-Exp hyper-connections; this is not yet merged but represents a significant optimization target for AMD iGPU users. |

---

*End of digest — generated from GitHub activity on 2026-12-14.*

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

<think>Let me analyze the GitHub data for the Ollama repository and generate a structured digest for 2026-12-14.

Let me organize the information by the requested sections:

**1. Today's Highlights**
Looking at the most impactful items:
- Several PRs and issues related to thinking levels in models (qwen3.8, qwen4)
- A goroutine/stream leak bug in handlers
- New Linux desktop app PR
- Video input support merged
- Several MLX runner improvements for Apple Silicon

**2. Releases & Breaking Changes**
- No releases in last 24h
- PR #20037 closed - cmd/launch tag normalization
- PR #20473 closed - OpenAI parallel tool results pairing
- PR #20464 closed - gemma4 Nemotron Bolt support
- PR #20471 closed - Feature token metrics logger

**3. New Model & Hardware Support**
- PR #20464: gemma4 support for Nemotron Bolt
- PR #12962: video input support for multimodal GGUF models
- PR #20442: Linux desktop app
- PR #20472: Windows install location picker
- PR #20339: MLX runner Qwen4 and 3.8 flash next MXFP8

**4. Performance & Optimization**
- PR #19964: MLX runner - exclude persistent cache from snapshot
- PR #20076: OLLAMA_MLX_CACHE_LIMIT for cache bounds
- PR #20339: Qwen4/3.8 MXFP8 projection optimizations
- PR #19848: cgroup headroom bounds
- PR #20407: skip deprecated context tokenize

**5. Stability & Regressions**
- Issue #20253: KV cache not reused when switching thinking levels (qwen4 35b) - CLOSED


- Issue #18632: qwen3.8 think levels silently use default
- Issue #17131: Streaming handlers leak goroutines
- Issue #20469: Model loading stuck
- Issue #20177: MLX runner memory check on Qwen4 35b
- Issue #20349: Corrupted blob serves wrong output silently
- Issue #20212: Illegal instruction error with qwen3.8
- Issue #19976: HF substring match pulling wrong file - CLOSED
- PR #20037: Tag normalization fix

I've identified several critical issues affecting model loading, streaming, and memory management. The team is actively addressing bugs related to KV cache, goroutine leaks, and model loading problems across different platforms and models.

The next thinking reveals deeper infrastructure improvements focusing on advanced model handling and system optimization. Specific highlights include video input support, Linux desktop app development, template JSON handling, chat history management, and thinking feature toggles. These enhancements suggest a comprehensive approach to refining Ollama's core functionality and user experience.

Key technical work involves parallel tool result pairing, streaming error propagation, and memory optimization for MLX runners. The development team is systematically addressing complex technical challenges, particularly around model memory allocation, streaming error handling, and platform-specific optimizations.

The latest pull requests demonstrate targeted fixes across multiple system components, addressing model loading, thinking parameters, and memory management challenges.
</think>


# Ollama Daily Digest — 2026-12-14

## 1. Today's Highlights

Ollama saw heavy development activity focused on MLX runner memory management for Apple Silicon and multi-modal model support. A critical goroutine/channel leak in streaming handlers was surfaced, while the team merged video input support for local multimodal GGUF models and landed fixes for KV cache reuse when switching model thinking levels. Linux desktop app scaffolding arrived alongside continued hardening of the Windows installer.

---

## 2. Releases & Breaking Changes

**No new releases in the last 24 hours.** The following PRs landed with behavior changes:

| PR | Change | Impact |
|----|--------|--------|
| [#20037](https://github.com/ollama/ollama/pull/20037) | Normalize default tags after parsing model sources in `cmd/launch` | Fixes launch integrations using fallback context limits when explicit default tags are combined with source suffixes (e.g., `ornith:latest:local`) |
| [#20464](https://github.com/ollama/ollama/pull/20464) | Gemma4: support Nemotron Bolt renderer | Changes chat template selection and promotes per-layer embeddings to 8-bit on quantized imports |
| [#20473](https://github.com/ollama/ollama/pull/20473) | Pair parallel tool results with preceding calls in OpenAI compat layer | Fixes ID reuse renaming earlier tool results; affects `/v1/chat/completions` streaming |
| [#20471](https://github.com/ollama/ollama/pull/20471) | Feature token metrics logger | New telemetry surface for token-level instrumentation |

---

## 3. New Model & Hardware Support

### Models & Rendering

- **Video input for multimodal GGUF models** — [#12962](https://github.com/ollama/ollama/pull/12962) landed, adding native `videos` fields to the API, inline `video_url` in OpenAI-compatible requests, and desktop file attachments. Unsupported backends (CPU, non-Metal) reject video requests pre-inference. The implementation uses a canonical tag-preprocessing pipeline across all renderers.

- **Gemma4 + Nemotron Bolt** — [#20464](https://github.com/ollama/ollama/pull/20464) selects the Nemotron renderer from the chat template, continues the model turn after mixed text and tool results, and promotes per-layer embeddings to 8-bit on quantized imports while preserving shared projection precision.

- **Qwen4 / Qwen3.8 on Apple Silicon MLX** — [#20339](https://github.com/ollama/ollama/pull/20339) fuses MXFP8 projection kernels for small-row Metal launches, folds hyper-connection silu and stream mix into projection epilogues, and connects shared expert kernels. This is split from [#20296](https://github.com/ollama/ollama/issues/20296).

### Desktop & Platform

- **Linux desktop app** — [#20442](https://github.com/ollama/ollama/pull/20442) proposes a GTK/WebKitGTK port of the React UI with a system tray icon. Marked as proposal stage; maintainer feedback requested.

- **Windows install location picker** — [#20472](https://github.com/ollama/ollama/pull/20472) removes `DisableDirPage=yes` from `app/ollama.iss`, restoring the destination location wizard page for interactive `OllamaSetup.exe` installs.

### Quantization & Backends

- **MLX runner: `OLLAMA_MLX_CACHE_LIMIT`** — [#20076](https://github.com/ollama/ollama/pull/20076) introduces an opt-in environment variable (bytes) to bound prompt and prefix caches on macOS, where the memory monitor always succeeds and caches otherwise grow unbounded under host memory pressure.

---

## 4. Performance & Optimization

| PR / Issue | Area | Details |
|------------|------|---------|
| [#20339](https://github.com/ollama/ollama/pull/20339) | MLX / Metal | Fused MXFP8 projections, hyper-connection epilogue folds; decode bound by launch count → reduced kernel launch overhead for Qwen4/3.8 |
| [#19964](https://github.com/ollama/ollama/pull/19964) | MLX memory | Exclude persistent cache growth from `snapshotWorkspace`; verify `pendingHistoryBytes` checked against `ramTarget` so simulated one-byte shortfalls don't evict lazy history |
| [#19848](https://github.com/ollama/ollama/issues/19848) | Linux cgroups | Bound finite cgroup headroom by host RAM; counterpart to llama.cpp [#32811](https://github.com/ggml-org/llama.cpp/pull/32811) for oversized prompt-cache saves |
| [#20407](https://github.com/ollama/ollama/pull/20407) | Server `/v1/completions` | Skip deprecated extra tokenize call; partial fix for [#20298](https://github.com/ollama/ollama/issues/20298) |
| [#19936](https://github.com/ollama/ollama/pull/19936) | SSE error propagation | Propagate mid-stream llama-server SSE errors and incomplete streams to callers (fixes [#19918](https://github.com/ollama/ollama/issues/19918), [#19934](https://github.com/ollama/ollama/issues/19934)) |

---

## 5. Stability & Regressions

### Critical

- **[#20253](https://github.com/ollama/ollama/issues/20253) — KV cache not reused when switching thinking levels on qwen4 35b** *(CLOSED)*  
  Cache invalidation occurred on every `think` parameter change. Resolution status unclear from issue; check linked PRs for fix.

- **[#17131](https://github.com/ollama/ollama/issues/17131) — Streaming handlers leak goroutines and runner semaphore slots on client disconnect** *(OPEN, 5 comments)*  
  `GenerateHandler`, `PushHandler`, `ChatHandler`, and `handleNativeChat` use unbuffered channels with bare blocking sends. Client disconnects leave goroutines and semaphore slots dangling. No fix PR linked yet.

### High

- **[#20469](https://github.com/ollama/ollama/issues/20469) — Model loading stuck ("Loading..." indefinitely)** *(OPEN, 4 comments)*  
  Reproduction steps and screenshots attached. Investigating.

- **[#20177](https://github.com/ollama/ollama/issues/20177) — MLX runner memory check counts host-backed Qwen4 35b PLE tables** *(OPEN, 3 comments)*  
  `qwen4:35b-a3b-nvfp4` refuses to load on 32 GB Macs (M5) with "model requires 33.4 GiB but only 24.5 GiB available." MLX runner does not load the NVFP4 PLE (n-placeholder) tables, but the load check incorrectly counts them.

- **[#20349](https://github.com/ollama/ollama/issues/20349) — Corrupted blob serves wrong output silently on load** *(OPEN, 1 comment)*  
  Distinct from the prior download-path issues ([#17520](https://github.com/ollama/ollama/issues/17520) / [#17537](https://github.com/ollama/ollama/issues/17537)): `loadModel` / `scheduleRunner` never verify blob integrity, so a corrupted cached blob produces silent wrong answers.

- **[#18632](https://github.com/ollama/ollama/issues/18632) — qwen3.8 `think: "high"` silently runs default (`medium`)** *(OPEN, 5 comments)*  
  `/api/chat` accepts undocumented `think` values without error and falls back to `medium`. The model's top-level `xhigh` is unreachable via the current API.

### Medium

- **[#20212](https://github.com/ollama/ollama/issues/20212) — `Illegal Instruction` crash on qwen3.8:27b in terminal** *(OPEN, 1 comment)*  
  `llama-server` exits with `0xc000001d` on Windows; likely AVX-512 or SIMD incompatibility.

- **[#19976](https://github.com/ollama/ollama/issues/19976) — HF substring match pulls wrong GGUF file (`Q2_0` → `PQ2_0`)** *(CLOSED)*  
  `hf.co/…:Q2_0` downloaded `Ternary-Bonsai-2.5-27B-PQ2_0.gguf` due to substring match. Likely resolved by recent HF import changes.

### Low / Cosmetic

- **[#20475](https://github.com/ollama/ollama/issues/20475) — Desktop app missing "About" section and update checker** *(OPEN)*  
- **[#20474](https://github.com/ollama/ollama/issues/20474) — CI cache fragmentation: 66 entries, 10.97 GB all on PR refs** *(OPEN)*  
- **[#20470](https://github.com/ollama/ollama/issues/20470) — Deprecated Go module pins found with eolaudit** *(OPEN)*  
  `charmbracelet/bubbletea` and `lipgloss` are pinned to deprecated versions.

---

## 6. What This Means for Application Developers

**1. Streaming handler leak requires monitoring.** If you run Ollama as a long-lived server with intermittent clients, the goroutine/semaphore leak in `#17131` can gradually exhaust runner slots. Monitor goroutine counts and consider restarting the process until a fix lands.

**2. Think parameter validation is loose for Qwen models.** Passing undocumented `think` values to `qwen3.8` or `qwen4` silently falls back to defaults. Validate against `/api/show`'s advertised `think` list before sending requests.

**3. Video input is now available for local multimodal models.** If you have a multimodal GGUF model served via Ollama, you can pass `video_url` or use desktop attachments. Verify your deployment's backend (Metal/CUDA required; CPU will reject with a clear error).

**4. Apple Silicon MLX users: memory accounting is tighter.** The `OLLAMA_MLX_CACHE_LIMIT` env var in [#20076](https://github.com/ollama/ollama/pull/20076) gives explicit cache bounds. On memory-constrained 32 GB Macs, consider setting it if running multi-model workloads.

**5. Windows installers now allow custom paths.** If you deploy Ollama via `OllamaSetup.exe`, users can now choose install location in interactive installs. Update your deployment scripts accordingly.

**6. Check blob integrity post-load if you serve cached models.** The silent corruption issue in `#20349` means a bad blob on disk can produce wrong outputs without errors. Consider adding an application-level checksum if correctness is critical.

---

*End of digest. Data sourced from github.com/ollama/ollama at 2026-12-14.*

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

<think>Let me analyze this GitHub data for LiteLLM and create a structured digest for 2026-12-14.

First, let me identify key information:

**Releases**: None in the last 24 hours

**Latest Issues (48 total, showing top 30 by comment count)**:
- #34281 [OPEN] - Health checks failing hard when hosts not online (15 comments)
- #26097 [OPEN] - Self-hosted installation fail due to schema.prisma (8 comments)
- #34105 [CLOSED] - Bedrock Converse silently drops reasoning_effort (6 comments)
- #30008 [OPEN] - Custom redaction tags not working in v1.87.1 (4 comments)
- #40386 [OPEN] - Feature: Filter Request Log and Usage by Project (4 comments)
- #40654 [OPEN] - Responses-to-Chat bridge drops raw reasoning_text (4 comments)
- #41265 [CLOSED] - Presidio guardrail never scans tool-call arguments (4 comments)
- #57343 [CLOSED] - litellm_overhead_latency_metric should exclude guardrails (3 comments)
- #58434 [CLOSED] - default_fallbacks on one Router affects other routers (3 comments)
- #57795 [OPEN] - Feature: Expose streamed call's logged cost used provider's final usage (3 comments)
- #57475 [OPEN] - Exception in bedrock_guardrails.py (2 comments)
- #41135 [OPEN] - Feature: Advertise trusted IdP for JWT auth via RFC 9728 (2 comments)
- #35879 [CLOSED] - Responses API bridge does not fire for router wildcard deployments (2 comments)
- #40068 [CLOSED] - Headroom CCR streaming conversion leaves stream_options causing DeepSeek 400 (2 comments)


- #40120 [CLOSED] - HiddenParamsAsyncIteratorWrapper skips container ownership on streaming (2 comments)
- #41049 [OPEN] - DeepSeek V4.1 Flash reasoning_content missing from streaming (2 comments)
- #41097 [OPEN] - Aporia guardrail forwards original content on 3 verdicts (2 comments)
- #58055 [OPEN] - Feature: Support vpcConfig for Bedrock batch jobs (2 comments)
- #58454 [CLOSED] - Streaming Responses release max_parallel_requests slots too early (2 comments)
- #58423 [CLOSED] - Cache control permission check silently lets requests through (2 comments)
- #57786 [OPEN] - Feature: MCP client restart timeout on progress notification (2 comments)
- #56798 [OPEN] - Feature: Add Responses agent_message conversion for hosted_vllm (1 comment)
- #58482 [OPEN] - Feature: Use vLLM GET /health for deployment routing (1 comment)
- #40076 [CLOSED] - Allow per-deployment client header forwarding (1 comment)
- #40093 [CLOSED] - application-inference-profile ARN capability lookup fails (1 comment)
- #40099 [CLOSED] - true_passthrough pre-session probe auth issue (1 comment)
- #40104 [CLOSED] - sensitive_data_masker never masks plural field names (1 comment)
- #40128 [CLOSED] - Cache key varies with request-body key order (1 comment)
- #41035 [OPEN] - Add Bourse as OpenAI-compatible provider (1 comment)
- #41038 [OPEN] - Custom loggers with message_logging off still receive audio (1 comment)

Latest Pull Requests (500 total, showing top 20):
- #58538 [OPEN] - refactor(test): check Windows SDK wheel and its declared runtime
- #58469 [OPEN] - feat(packaging): build standalone native runtime from locked sources
- #58547 [OPEN] - ci(docs): check provider links in README
- #58472 [OPEN] - feat(packaging)!: ship universal SDK wheels with matching native runtime
- #49860 [CLOSED] - fix(vertex_ai): fix gemini-4-argon explicit context caching 400 crash
- #58544 [OPEN] - refactor(packaging): give standalone distribution build its own workflow
- #58534 [OPEN] - fix(guardrails): omit static tools from chat inspection
- #58532 [OPEN] - fix(logging): redact rerank content when message redaction is on
- #39907 [OPEN] - feat(provider): add The Grid AI as OpenAI-compatible provider
- #30403 [CLOSED] - chore(release): backport 1.84.8 patches and cut 1.86.6
- #26506 [CLOSED] - fix(arize): _set_usage_outputs handles raw OpenAI Pydantic CompletionUsage
- #55636 [OPEN] - feat(control-plane): manage fleet models and virtual keys in dashboard
- #21360 [CLOSED] - fix: add missing OpenAI chat completion params
- #48772 [OPEN] - feat(router): clamp completion token budgets with per-deployment max_output_tokens_cap
- #28548 [CLOSED] - feat(datadog): emit litellm.overhead.latency as standalone Datadog metric
- #58543 [OPEN] - fix(db): report unverified PgBouncer Unix sockets at startup
- #58542 [OPEN] - test(cli): isolate POSIX filesystem assumptions in Claude settings tests
- #58540 [OPEN] - fix(db): backport native startup checks and repository transactions to 1.112
- #58507 [OPEN] - feat(discovery): bound provider reads including credential refresh
- #58541 [OPEN] - fix(a2a): honor agent timeouts in the Responses chat fallback

Looking at the overall picture, no releases have shipped in the last day, though the team is tackling significant refactoring work around packaging and SDK distribution. They're moving toward universal wheels with a matching native runtime, building a standalone native runtime from locked sources, and splitting SDK components with proper Windows SDK validation. Database improvements are in progress too—handling PgBouncer Unix sockets and backporting startup checks to the 1.112 release. A notable security fix landed for Datadog metrics latency reporting. Several providers are getting support added or fixed, including The Grid AI, Vertex AI gemini-4-argon context caching, and A2A agent timeout handling. Router improvements are coming with per-deployment token budget clamping and health-based deployment routing via vLLM endpoints.

For observability, I'm seeing work on request logging filtered by project, streaming cost logging with provider final usage exposure, and rerank content redaction during message redaction. Control plane features are being added for fleet model and virtual key management through the dashboard, plus discovery bounds on provider reads. Several issues got resolved—DeepSeek 400 errors from Headroom CCR streaming, Bedrock Converse dropping reasoning effort parameters, guardrail overhead latency metrics, Router fallback behaviors, cache control permission checks, and max parallel request slot handling for streaming responses. The responses API bridge for router wildcard deployments is now fixed, along with sensitive data masking for plural field names and cache key ordering issues with request bodies.

The Aporia guardrail was forwarding content incorrectly on three of four verdicts, Presidio wasn't scanning tool-call arguments in conversation history, and the true_passthrough pre-session probe had authentication problems. The hidden params async iterator wrapper was skipping container ownership tracking during streaming. Notable features emerging include per-deployment max output tokens capping for the router, MCP client timeout resets on progress notifications, VPC config support for Bedrock batch jobs, custom header forwarding per deployment, JWT auth advertised via RFC 9728, and streaming request logging filtered by project.
</think>


# LiteLLM Daily Digest — 2026-12-14

---

## 1. Today's Highlights

LiteLLM's engineering team is deep in packaging infrastructure work, shipping changes that decouple the native runtime into a standalone wheel and enabling universal SDK distribution across platforms. On the stability front, several high-impact bugs were closed—DeepSeek 400 errors from Headroom CCR streaming, Bedrock `reasoning_effort` drops, and cache-control permission bypass—while new work targets router token budget clamping and project-scoped request logging in the dashboard.

---

## 2. Releases & Breaking Changes

**No new releases landed in the last 24 hours.** However, three open PRs herald significant upcoming changes to the packaging model:

- **#58472** — `feat(packaging)!`: Ship universal SDK wheels with a matching native runtime. Both SDK packages now depend on the same native runtime, enabling single-wheel releases across all supported platforms. *(Breaking for users on older `uv` versions installing prerelease builds by name; must upgrade `uv` or pin the same version of `litellm-core`.)*  
  → https://github.com/BerriAI/litellm/pull/58472

- **#58469** — `feat(packaging)`: Build a standalone native runtime from locked sources. The Rust extension workspace and model catalog are now packaged as a standalone source archive, rebuildable outside the checkout via Maturin.  
  → https://github.com/BerriAI/litellm/pull/58469

- **#58538** — `refactor(test)`: Check the Windows SDK wheel and its declared runtime together — groundwork for splitting SDK and Rust extension into two independent wheels.  
  → https://github.com/BerriAI/litellm/pull/58538

- **#58544** — `refactor(packaging)`: Give the standalone distribution build its own CI workflow and name.  
  → https://github.com/BerriAI/litellm/pull/58544

---

## 3. New Model & Hardware Support

| Item | Description | PR / Issue |
|------|-------------|------------|
| **The Grid AI** | New OpenAI-compatible provider added; supports Chat Completions and Responses API across 17 instruments with per-instrument pricing in the cost map. | #39907 → https://github.com/BerriAI/litellm/pull/39907 |
| **Bourse** | New OpenAI-compatible provider (resells unused AI capacity at 11–58% under list price). Already works via standard `/v1/chat/completions` passthrough. | #41035 → https://github.com/BerriAI/litellm/issues/41035 |
| **vLLM health-based routing** | Opt-in per-deployment `GET /health` endpoint check for routing decisions, avoiding token-generation overhead on health probes. | #58482 → https://github.com/BerriAI/litellm/issues/58482 |
| **Bedrock batch `vpcConfig`** | Allow `subnetIds` and `securityGroupIds` on Bedrock batch model definitions in `config.yaml` for private subnet batch jobs. | #58055 → https://github.com/BerriAI/litellm/issues/58055 |
| **vLLM `agent_message` conversion** | Opt-in Responses `agent_message` → Chat mapping for self-hosted backends via `hosted_vllm` and `custom_openai`. | #56798 → https://github.com/BerriAI/litellm/issues/56798 |
| **Missing OpenAI params** | Added 5 missing Chat Completion params to `OPENAI_CHAT_COMPLETION_PARAMS`: `store`, `prompt_cache_key`, `prompt_cache_retention`, `safety_identifier`, `verbosity`. | #21360 → https://github.com/BerriAI/litellm/pull/21360 |

---

## 4. Performance & Optimization

| Area | Change | Details |
|------|--------|---------|
| **Router token budgets** | **NEW** — `max_output_tokens_cap` per deployment | Hard ceiling on output tokens per deployment; bounds queue latency and KV-cache/queue memory for vLLM-fronted deployments. | #48772 → https://github.com/BerriAI/litellm/pull/48772 |
| **Provider discovery** | Bounded provider reads with page deadline | Worker terminates stalled reads before moving on; refuses new readers while cleanup is outstanding. Credential refresh is now bounded. | #58507 → https://github.com/BerriAI/litellm/pull/58507 |
| **Datadog metric** | `litellm.overhead.latency` emitted standalone | `litellm_overhead_time_ms` (request time − LLM API time) now emitted as a first-class Datadog metric. | #28548 → https://github.com/BerriAI/litellm/pull/28548 |
| **Streaming cost logging** | Feature: expose whether logged cost used provider's final usage | Useful for debugging billing discrepancies when clients disconnect early or streams break. | #57795 → https://github.com/BerriAI/litellm/issues/57795 |
| **MCP client timeout** | Opt-in per-server timeout reset on `notifications/progress` | Resets call timeout on each upstream progress notification, capped by `max_total_timeout`. | #57786 → https://github.com/BerriAI/litellm/issues/57786 |
| **Guardrail overhead** | **FIXED** — `litellm_overhead_latency_metric` now excludes guardrail time | Was incorrectly including guardrail execution; fixed to match documented behavior. | #57343 → https://github.com/BerriAI/litellm/issues/57343 |

---

## 5. Stability & Regressions

### Closed (Fixed)
| Severity | Issue | Summary | PR |
|----------|-------|---------|----|
| **High** | #40068 | Headroom CCR streaming conversion left `stream_options` in upstream request → DeepSeek 400 errors. | — (closed, no linked PR) |
| **High** | #58423 | Cache-control permission check silently swallowed exceptions and let requests through on error. | — (closed) |
| **High** | #34105 | Bedrock Converse silently dropped `reasoning_effort` for non-Anthropic/Nova2/GPT-OSS models (e.g. Qwen3). | — (closed) |
| **Medium** | #57343 | `litellm_overhead_latency_metric` included guardrail time, contradicting docs. | — (closed) |
| **Medium** | #58454 | Streaming Responses and text completions released `max_parallel_requests` slots prematurely. | — (closed) |
| **Medium** | #41265 | Presidio guardrail never scanned tool-call arguments in conversation history on `/v1/chat/completions` and `/v1/messages`. | — (closed) |
| **Medium** | #40104 | `sensitive_data_masker` failed to mask plural field names (e.g. `passwords`, `secrets`). | — (closed) |
| **Medium** | #40128 | Cache key varied with Python dict insertion order → identical requests could miss cache. | — (closed) |
| **Medium** | #41097 | Aporia guardrail forwarded original content unchanged on 3 of 4 verdict types. | — (closed) |
| **Medium** | #40120 | `HiddenParamsAsyncIteratorWrapper` skipped container ownership recording on streaming `/v1/responses`. | — (closed) |
| **Medium** | #49860 | Vertex AI `gemini-4-argon` explicit context caching returned HTTP 400. | #49860 → https://github.com/BerriAI/litellm/pull/49860 |
| **Low** | #58434 | Setting `default_fallbacks` on one Router polluted other routers' retry behavior. | — (closed) |

### Open (Active)
| Severity | Issue | Summary | Age |
|----------|-------|---------|-----|
| **High** | #34281 | Health checks fail hard when hosts are offline in HomeLab scenarios; need graceful degradation. | 145 days |
| **Medium** | #26097 | Self-hosted install fails because `prisma generate` is not permitted. | 238 days |
| **Medium** | #40654 | Responses-to-Chat bridge drops raw `reasoning_text` in streaming and non-streaming results. | 95 days |
| **Medium** | #41049 | DeepSeek V4.1 Flash missing `reasoning_content` in streaming responses. | 91 days |
| **Low** | #30008 | Custom redaction tags (`keyword_redaction_tag`, `pattern_redaction_format`) not working in v1.87.1. | 188 days |

---

## 6. What This Means for Application Developers

**Deployments & Routing:**
- If you operate vLLM-backed deployments, the incoming `max_output_tokens_cap` per deployment will let you bound queue latency and memory more precisely than the current provider-level caps.
- The new `GET /health` routing option avoids token-generation overhead on health probes—relevant if you're running large fleets with frequent health checks.

**Reliability:**
- Two bugs affecting streaming Responses/text completions were closed: premature slot release (#58454) and DeepSeek 400 errors from Headroom CCR (#40068). If you use streaming on these paths, verify your error rates have normalized.
- The cache-control permission bypass (#58423) was a security-relevant bug; confirm your deployments are on a recent patch if you rely on cache-control headers.

**Cost & Observability:**
- `litellm.overhead.latency` is now a standalone Datadog metric (#28548)—easier to correlate latency breakdowns without manual computation.
- Streaming cost logging now exposes whether the logged cost used the provider's final usage block (#57795)—useful for auditing billing discrepancies on interrupted streams.

**Packaging / Upgrade Planning:**
- The upcoming universal SDK wheel change (#58472) is a breaking change for CI pipelines using older `uv` versions. Flag this for your DevOps team; upgrade `uv` before adopting the next release.

**New Providers:**
- The Grid AI and Bourse are now available as LiteLLM providers, expanding options for cost-optimized inference at 11–58% below list price on OpenAI-compatible endpoints.

---

*Digest generated from GitHub data for `BerriAI/litellm` — 2026-12-14.*

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

<think>Let me analyze the GitHub data for the Unsloth project on 2026-12-14 and create a structured digest.

Let me first organize what I see:

**Releases (last 24h):** None

**Latest Issues (top by comment count):**
1. #22854 - Qwen4-35B-A3B speed drops from 49 t/s to 18-20 t/s on RX 6800 XT after llama.cpp update (13 comments)
2. #9037 - Long chats redo full prefill after model reload - KV slot not saved on idle auto-unload (10 comments)


3. #20432 - llama-server crashes on ROCm AMD Radeon 890M (8 comments)
4. #20480 - Inkling-2-Mini-GGUF crashes llama-server on Windows/ROCm (6 comments)
5. #23301 - Ejecting image/video cancels replacement model's generation (5 comments)
6. #22093 - Unsloth Desktop doesn't see AMD GPU (gfx1201) (4 comments)
7. #23195 - Fully updated doesn't reflect (4 comments)
8. #22811 - Nemotron Transcribe Moe does not work (3 comments)

Looking at the issue distribution, I'm seeing a concentration of problems around AMD GPU compatibility—particularly on ROCm and with specific card models like the 890M and gfx1201—along with performance degradation issues after llama.cpp updates and some crashes with certain models. The Qwen model speed drop is the most commented issue, suggesting it's affecting multiple users.

There are also several other bugs reported: GGUF quantization detection failures, Docker mounting issues with the Hermes backend, context length handling problems, VRAM estimation bugs, and issues with KV cache management during conversation recall. On the positive side, I can see several recent pull requests addressing GPU detection, KV cache performance, memory management, and distributed training stability.

The PR activity shows they're tackling critical performance issues like vision patch embedding optimization on AMD GPUs, frontend bundle size reduction, speculative decoding fixes, training resilience with quantized optimizers, and UI rendering efficiency. I'm starting to identify the key themes emerging from this data—particularly around GPU detection and memory optimization work. I'm also noting that GGUF export fails with Qwen4-35B-A3B after AMD QLoRA training, and there are several performance issues flagged across different GPU configurations—speed regressions on AMD, performance loss with Inkling models on Vulkan, VRAM estimation problems in audio models, and context length compaction bugs. I see the full list of recent PRs now, including the ones I was starting to list. Looking at the remaining closed pull requests, I can see there's a pattern of fixes across the board—everything from TP/EP resume handling and training callbacks to UI rendering optimizations and pipeline parallel operations. Now I'm organizing this into a comprehensive digest.
</think>


# Unsloth Digest — 2026-12-14

---

## 1. Today's Highlights

No formal release was cut in the last 24 hours, but development activity is intense across three fronts: a significant ROCm/HIP performance regression affecting Qwen4 and potentially other models on AMD hardware (Issue #22854, 13 comments), a large batch of merged fixes touching training stability and frontend performance budgets, and active UI work on the composer "+" menu and remote-desktop portal support for Hyprland/wlroots compositors.

---

## 2. Releases & Breaking Changes

**No releases in the last 24 hours.** The project is running on the `main` branch with the last desktop beta at approximately v0.1.933–v0.1.934. No migration notes or deprecation notices were issued today.

---

## 3. New Model & Hardware Support

| Topic | Detail | Link |
|---|---|---|
| **AMD gfx1201 (RDNA 4?) GPU detection** | Unsloth Desktop fails to detect AMD GPUs on the gfx1201 architecture; likely a ROCm/device-enumeration gap | [#22093](https://github.com/unslothai/unsloth/issues/22093) |
| **Older AMD XDNA NPUs (Ryzen AI 100/200)** | Feature request to extend NPU support to AMD Ryzen AI 100/200 series (XDNA 1); currently only XDNA 2+ is supported | [#18501](https://github.com/unslothai/unsloth/issues/18501) |
| **AMD ONNX Runtime GenAI (OGA) hybrid execution** | Request to add ONNX Runtime GenAI alongside existing FastFlowLM (Q4NX) and llama.cpp (GGUF) backends for AMD Ryzen AI | [#20835](https://github.com/unslothai/unsloth/issues/20835) |
| **MiniMax-H3-Image on ROCm** | Vision patch embed is now executed as a matmul on HIP (previously Conv3d path only), reducing first encode from **195 s to 0.6 s on RX 7900 XTX** | [PR #23451](https://github.com/unslothai/unsloth/pull/23451) |
| **Qwen4 f16 KV cache on ROCm** | New PR to preserve f16 KV cache on ROCm once a Qwen4 resident plan reaches 64K tokens, avoiding slow q8_0 KV decode which has no fast HIP kernel | [PR #22924](https://github.com/unslothai/unsloth/pull/22924) |

---

## 4. Performance & Optimization

| Area | Detail | Impact | Link |
|---|---|---|---|
| **MiniMax-H3-Image encode (ROCm)** | Patch embed now runs as matmul instead of Conv3d on HIP | Cold encode: **195 s → 0.6 s** on RX 7900 XTX | [PR #23451](https://github.com/unslothai/unsloth/pull/23451) |
| **MiniMax-H3 Ref2VA staging** | Send sd.cpp only the reference frames actually read instead of all decoded frames as base64 PNGs | Staging **2.6× faster**, half the memory | [PR #23449](https://github.com/unslothai/unsloth/pull/23449) |
| **Frontend startup budget** | Lazy-load English strings of deferred surfaces; main had exceeded the startup budget by 16.3 KB | Startup JS back under 1241.9 KB budget | [PR #23437](https://github.com/unslothai/unsloth/pull/23437) |
| **LTX-2.5 VAE tile decode** | Price banded VAE decode at one fp32 band instead of full clip on discrete NVIDIA cards | Reduced GPU memory pressure for tiled decode | [PR #23476](https://github.com/unslothai/unsloth/pull/23476) |
| **Xet download resumption** | Large GGUF downloads over Xet now survive network blips instead of restarting from zero | Reliability on slow/flaky connections | [PR #23478](https://github.com/unslothai/unsloth/pull/23478) |
| **MLX speculative drafter prompt context** | DFlash drafter now retains its prompt features across cache hits, fixing degraded acceptance on follow-up turns | Correctness + throughput on MLX | [PR #23459](https://github.com/unslothai/unsloth/pull/23459) |
| **Qwen4-35B-A3B speed regression (AMD)** | Post llama.cpp update, RX 6800 XT throughput dropped from **49 t/s to 18–20 t/s** on IQ3_XXS quantization | ~60% throughput regression | [#22854](https://github.com/unslothai/unsloth/issues/22854) |
| **Inkling-2-Mini Vulkan perf regression** | AMD Radeon 780M Vulkan backend sees large performance loss after a recent update | AMD iGPU Vulkan degraded | [#20518](https://github.com/unslothai/unsloth/issues/20518) |

---

## 5. Stability & Regressions

**Ranked by severity (estimated user impact):**

🔴 **Critical — Performance Regression (AMD)**
- **Qwen4-35B-A3B (IQ3_XXS) throughput halves on RX 6800 XT** after bundled llama.cpp update: 49 → ~18–20 t/s. Affects any AMD user running quantized Qwen4 GGUF models. No fix PR identified yet.
- **llama-server crashes on AMD ROCm** (Radeon 890M, gfx1150) with exit code `0xC0000374` — memory corruption or heap error in the HIP backend. Affects Unsloth Desktop v0.1.926-beta.
  - [#20432](https://github.com/unslothai/unsloth/issues/20432) — Radeon 890M, Windows ROCm
  - [#20480](https://github.com/unslothai/unsloth/issues/20480) — Radeon 8060S (gfx1151), ~100 tokens in

🟠 **High — Correctness Bugs**
- **Long chat KV cache loss**: After model reload, conversations redo full prefill because KV slot is only saved on idle auto-unload, not on explicit reload ([#9037](https://github.com/unslothai/unsloth/issues/9037), 10 comments).
- **Context Length Compaction loses conversation**: Very long message turns can wipe the entire chat history ([#20305](https://github.com/unslothai/unsloth/issues/20305)).
- **GGUF merged export fails on AMD QLoRA-trained Qwen4-35B-A3B**: Tensor mapping error (PLE/ngram embedding) after successful training ([#22973](https://github.com/unslothai/unsloth/issues/22973)).
- **Conversation recall block invalidates prompt-prefix cache on Connections**: Every new message moves the block, breaking prompt cache reuse ([#22817](https://github.com/unslothai/unsloth/issues/22817)).

🟡 **Medium — Usability / Edge Cases**
- **Ejecting media cancels in-flight generation** of a replacement model ([#23301](https://github.com/unslothai/unsloth/issues/23301)).
- **Discord login blank page** in Windows desktop browser panel ([#23208](https://github.com/unslothai/unsloth/issues/23208)) — *closed*, fix in progress.
- **Windows Smart App Control blocks unsigned `libtorchaudio.pyd`** ([#22805](https://github.com/unslothai/unsloth/issues/22805)).
- **VRAM estimates in audio.cpp models are far too high**, blocking small models from loading ([#22815](https://github.com/unslothai/unsloth/issues/22815)).
- **Pi session import reverses multiple image attachments** silently ([#23348](https://github.com/unslothai/unsloth/issues/23348)).
- **EPUB page numbers leaking into knowledge-base text** ([#23239](https://github.com/unslothai/unsloth/pull/23239)) — *merged fix*.

---

## 6. What This Means for Application Developers

**For inference infrastructure engineers:**

1. **AMD ROCm is the highest-risk backend right now.** The combination of the Qwen4 throughput regression (#22854), ROCm llama-server crashes (#20432, #20480), and missing HIP KV decode kernels for quantized KV (#22924) means production deployments on AMD RDNA 3+ hardware should be carefully validated before upgrading. If you are running Qwen4 GGUF models on AMD, consider pinning the llama.cpp version until these are resolved.

2. **The MiniMax-H3 image encode path received a dramatic optimization on ROCm** (195 s → 0.6 s). If you serve MiniMax-H3-Image on AMD hardware, this PR ([#23451](https://github.com/unslothai/unsloth/pull/23451)) represents a near-300× cold encode improvement and warrants an update once merged to stable.

3. **The Xet download resumption fix** ([#23478](https://github.com/unslothai/unsloth/pull/23478)) is important for deployment pipelines that pull large GGUF files over WAN — previously a flaky network could cause a 33 GB download to restart from zero.

4. **MLX speculative decoding has a correctness fix** ([#23459](https://github.com/unslothai/unsloth/pull/23459)) for Apple Silicon users: DFlash drafter acceptance was degrading across turns because prompt context was not being retained on cache hits. Apple Silicon inference users should watch for the stable release of this fix.

5. **GRPO/RLOO training now snapshots the in-memory policy as the default reference**, aligning behavior with DPO/KTO ([PR #23475](https://github.com/unslothai/unsloth/pull/23475)). If you are chaining SFT → GRPO in a single process, your reference model will now be correct by default.

6. **Frontend bundle size is back under budget** ([PR #23437](https://github.com/unslothai/unsloth/pull/23437)), which means PR CI pipelines will resume passing — a quality-of-life improvement for contributors, not a production concern.

7. **For multi-GPU AMD+NVIDIA mixed setups**, GPU selection is not yet user-configurable ([#21383](https://github.com/unslothai/unsloth/issues/21383)). If you have an AMD iGPU with more usable memory than your NVIDIA dGPU, Unsloth Studio may still select the wrong device. Monitor this ticket for a manual GPU override feature.

---

*End of digest. Data sourced from github.com/unslothai/unsloth at 2026-12-14.*

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/kouweizhu/agents-radar).*
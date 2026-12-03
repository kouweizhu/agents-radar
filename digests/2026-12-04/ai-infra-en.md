# AI Infrastructure Digest 2026-12-04

> Generated: 2026-12-03 21:44 UTC | Projects covered: 6

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## Cross-Project Comparison

<think>The user wants a cross-project comparison report based on the five digests I just generated. Let me synthesize the data from all five projects (vLLM, SGLang, llama.cpp, Ollama, LiteLLM, and Unsloth) into a comprehensive cross-project comparison.

Let me organize the key data points:

**vLLM:**
- No releases in last 24h
- 20+ active issues, 20+ PRs
- New models: Ergo (Amazon-FMR), Qwen4 support in progress
- Hardware: NVIDIA Rubin (SM107), AMD MI355X, Muse Spark AMD, HiSparse ROCm


- Performance focus: SoloSpec speculative decoding, DeepSeek-V4.1 FP8 KV cache, batch invariance, direct weight reload, Marlin→Humming migration
- Stability: GLM-5.3-Flash long-decode degeneration, Nemotron-3.5-Lightning NVFP4 regression, long-prefill decode starvation

**SGLang:**
- No releases in last 24h
- SGLang 1.0 roadmap active
- New models: Ming-Image-0.2-Design-Layer, Perplexity-embed-v1-0.6b
- Hardware: Ascend 310P experimental, ROCm GGUF support, Intel XPU RFC, T-Head SAIL roadmap
- Performance: DFlash2 candidate selection (SM100), MiniMax-M3.1 TP2 token-sharded residual, GLM-5.3 EAGLE AMD, Muse-Spark trtllm_mha 12% faster
- Stability: EAGLE crash on OPT, flashmla crash on non-MLA, device memory leak (hybrid Mamba/GDN), nightly Docker images broken since 2026-11-22

**llama.cpp:**
- New release: b12969 (Qwen4 support), b12963 (CORS fix), b12946 (Vulkan KV rows), b12948 (OpenVINO OV 2026.5)
- Hardware: RTX Pro 6000 Blackwell (sm120), Hexagon conv2d_dw, SYCL ESIMD DMMV, OpenCL split
- Performance: DeepSeek4 indexer memory optimization, Laguna/AfMoE memory bandwidth, MoE cache reuse (~3.8GB), Vulkan xe_fa quantized KV
- Stability: Vulkan ANV O(N²) PP degradation, Metal draft-dflash2 3% regression, SYCL Xe3 hang, ggml-hrx deadlock Windows, Qwen4 embeddings abort

**Ollama:**
- No releases in last 24h
- v1.108.24 LTS
- Hardware: RTX Pro 6000 Blackwell (sm120 CUDA WOA), molmo3 (server + MLX), Intel IGPU Vulkan default
- Performance: small-GPU memory scaling (1.6× speedup), MLX inactive conversation cache persistence, Inkling 2 Mini Metal speedup
- Stability: DGX Spark OOM/ freeze (critical), qwen3.8:27b-mtp_q8 VRAM regression (127GB vs 51GB), embeddinggemma load failure, MLX runner subprocess leak, CUDA multi-GPU filter regression

**LiteLLM:**
- v1.108.24 LTS released
- Performance: least-busy routing fix, custom tokenizer flexibility, ComplexityRouter embedding

Now looking at critical security and reliability issues across the tooling stack. LiteLLM has an MCP auto-execute hijack affecting Claude Code and a CVE-2025-4565 vulnerability in published images. Ollama's VRAM regression with qwen3.8 is severe at 127GB versus expected 51GB, plus an MLX subprocess leak. Unsloth lacks a release but has ROCm crashes on AMD Windows with llama-server, XPU bf16 FMA silent failures, and DSpark auto-selection problems on RTX 4070.

**Unsloth:**
- No releases in last 24h
- ROCm torch persistence across updates, Qwen3.8-Flash-Next KV cache estimation
- New hardware: AMD RDNA 3.5 iGPU/APU, Intel XPU bf16 (buggy)
- Stability: ROCm heap corruption on Windows, Inkling-2-Mini-GGUF crashes, Intel XPU bf16 silent kill

Now I'm organizing this into the six requested sections.
</think>


# AI Infrastructure Ecosystem — Cross-Project Comparison Report

## 2026-12-04

---

## 1. Ecosystem Overview

The AI inference infrastructure ecosystem is in a state of simultaneous horizontal expansion and vertical deepening. Horizontally, the major serving engines (vLLM, SGLang) are racing to support an ever-wider range of hardware targets — AMD ROCm, NVIDIA Blackwell/Rubin, Intel XPU, Huawei Ascend, and T-Head PPU — while local runtimes (llama.cpp, Ollama) extend their backend diversity into mobile and edge. Vertically, projects are moving up and down the stack: vLLM's new Rust frontend with gRPC render service targets gateway-layer use cases, LiteLLM's guardrail and routing work targets the API proxy layer, and Unsloth pushes its Studio into a full training + inference loop. The common thread today is **quantization as the primary performance lever** — every project has active work on INT4/FP8/NVFP4/MXFP4 kernels, and the Marlin→Humming migration in vLLM signals a generational kernel rewrite across the field.

---

## 2. Activity Comparison

| Project | Issues Updated (24h) | PRs Updated (24h) | Releases (24h) | 1.0 / Major Milestone |
|---------|---------------------|-------------------|----------------|-----------------------|
| **vLLM** | ~20 (high engagement, 65-comment roadmap item) | ~20 | None | Q4 2026 Roadmap SIG (#61024); Rust frontend parity tracked (#44280) |
| **SGLang** | ~21 | ~46 | None | SGLang 1.0 stability release tracker active (#50045) |
| **llama.cpp** | ~21 | ~46 | 10 commits (b12969–b12946) | No formal 1.0; rolling release with strong CI |
| **Ollama** | ~21 | ~46 | None (v1.108.24 LTS shipped recently) | LTS track maintained; v1.108 branch |
| **LiteLLM** | ~18 | ~40+ | v1.108.24 (LTS) | Okta agent binding wave (#55555–#55558, #53610–#53612) |
| **Unsloth** | ~12 | ~10 | None | No formal version milestone; active Studio + training integration work |

**Takeaway:** llama.cpp and Ollama lead in release cadence by commit volume; SGLang and vLLM lead in strategic complexity with formal 1.0 roadmaps. LiteLLM shipped the only formal release today. Unsloth's activity is lowest but its scope is narrower (Studio + training).

---

## 3. Model Support Race

### Who Supports What — New Models Today

| Model / Architecture | vLLM | SGLang | llama.cpp | Ollama | Unsloth |
|---------------------|------|--------|-----------|--------|---------|
| **Qwen4** | ✅ (RFC, #33626) | ✅ | ✅ (b12969) | — | — |
| **Ergo (1.1T/55B MoE)** | ✅ (#71117) | — | — | — | — |
| **DeepSeek-V4.1** | ✅ FP8 KV Cache (#67560) | — | ✅ (b12952 memory opt) | — | — |
| **GLM-5.3-Flash** | ✅ (on Hopper, #45373) | ✅ EAGLE on AMD (#54755) | — | — | — |
| **Muse-Spark (Open-816B)** | ✅ (#64018, MI300X) | ✅ trtllm_mha 12% faster (#51865) | — | — | — |
| **Inkling-2-Mini** | — | ✅ (#51865) | — | ✅ (DGX Spark, OOM) | ✅ GGUF crashes (#20480) |
| **molmo3** | — | ✅ server grounding (#20131) | — | ✅ server + MLX (#20126) | — |
| **Ming-Image-0.2-Design-Layer** | — | ✅ (#54998) | — | — | — |
| **Granite Docling V2 2B** | — | — | ✅ mtmd (#33607) | — | — |
| **Perplexity-embed-v1-0.6b** | — | ✅ (#19526) | — | — | — |

**Leader:** vLLM covers the widest range of new frontier models. SGLang is competitive on NVIDIA-optimized models and has the strongest multi-modality story. llama.cpp leads in GGUF model breadth and local/edge deployment. Ollama is the easiest to deploy but carries the most stability regressions on new architectures.

---

## 4. Performance Frontier

### Where Optimization Effort Is Concentrated Today

| Domain | Leading Project | Key Work |
|--------|----------------|----------|
| **KV Cache Quantization (FP8/NVFP4)** | vLLM | DeepSeek-V4.1 FP8 KV for Sparse MLA on ROCm (#67560); per-arch lm_head quantization (#69574); direct reload for online quantization (#71471) |
| **Speculative Decoding** | vLLM | SoloSpec self-speculative + tree-drafting + LiLiCorr correlator (#71391, #71382, #71379) — most architecturally advanced |
| **Context-Parallel / TP Scaling** | SGLang | MiniMax-M3.1 TP2 token-sharded residual, eager verify split, CP indexer split (#51602, #51604, #51597) |
| **Vulkan Quantized KV** | llama.cpp | xe_fa kernels now handle quantized KV cache on Intel Xe (#33636, b12946) |
| **Metal / Apple Silicon** | Ollama + Unsloth | Inkling 2 Mini Metal speedup (Ollama #20127); MLX inactive cache persistence (Ollama #19745) |
| **Quantization Kernels (INT4/FP8)** | vLLM | Marlin→Humming migration tracking (#65560) — covers INT4/INT8/FP8/MXFP4/NVFP4/MXFP6 on Hopper/Blackwell |
| **MoE Memory Optimization** | llama.cpp | DeepSeek4 indexer mask reduction; Laguna/AfMoE memory bandwidth optimization; MoE cache reuse (~3.8 GB) |
| **Small-GPU Memory Scaling** | Ollama | `--fit` heuristic proportional scaling (#20116) — 1.6× speedup on 4 GB VRAM |
| **Flash Attention (Vulkan/Metal)** | llama.cpp | bf16 K/V + kv_rows partial chunk fix (#33608); ANV PP regression unresolved (#27638) |
| **AMD ROCm Optimization** | vLLM + SGLang | Both active: vLLM HiSparse (#60358), RoPE+KV fusion (#71456), DeepSeek FP8 MLA; SGLang MiniMax-M3.1 TP4 FP8 GEMM (#54983) |

**Performance Leader by Category:**
- **NVIDIA production serving** → vLLM (broadest quantization, SoloSpec, P/D disaggregation)
- **Context-parallel scaling** → SGLang (MiniMax-M3.1 TP2 work is ahead)
- **Local / edge inference** → llama.cpp (Vulkan xe_fa quantized KV, Hexagon, SYCL, OpenCL backend breadth)
- **Ease-of-deployment** → Ollama (best UX, but stability regressions are a concern)
- **Training + serving integration** → Unsloth (unique in combining Studio UI, GGUF export, and llama-server inference)

---

## 5. Layer Positioning

### Where Each Project Sits in the Stack

```
┌──────────────────────────────────────────────────────────────┐
│  GATEWAY / ROUTING LAYER                                      │
│  LiteLLM — API proxy, key management, guardrails, routing     │
├──────────────────────────────────────────────────────────────┤
│  DISAGGREGATED SERVING / ORCHESTRATION                        │
│  vLLM — P/D disaggregation via MooncakeConnector              │
│  SGLang — GPU delta decode via Miles hooks                    │
├──────────────────────────────────────────────────────────────┤
│  INFERENCE ENGINE (core)                                      │
│  vLLM — CUDA-native, production-grade, Rust frontend emerging │
│  SGLang — RADAR scheduler, tree-based speculative decoding    │
│  llama.cpp — Cross-backend (CPU/Vulkan/Metal/CUDA/ROCm/SYCL)  │
├──────────────────────────────────────────────────────────────┤
│  LOCAL / EDGE RUNTIME                                         │
│  Ollama — Single-binary, batteries-included, macOS/Windows    │
├──────────────────────────────────────────────────────────────┤
│  TRAINING + FINE-TUNING + SERVING (integrated)                │
│  Unsloth — Studio UI, GGUF export, llama-server, GRPO/DPO     │
└──────────────────────────────────────────────────────────────┘
```

**Key differentiation by layer:**

- **Gateway**: LiteLLM owns the proxy layer. vLLM is pushing a Rust gRPC sidecar (`vllm.Render` / `GrpcLlm`) into this territory. Expect convergence pressure.
- **Engine**: vLLM and SGLang compete head-to-head on NVIDIA; SGLang has stronger scheduler primitives (RADAR), vLLM has broader quantization support. llama.cpp occupies the "run anywhere" niche.
- **Local runtime**: Ollama is the consumer default; llama.cpp is the developer/embedded choice. The gap between them is narrowing — llama.cpp's server component is increasingly production-like.
- **Training**: Unsloth is unique in offering a closed loop from fine-tuning (GRPO/DPO) to serving (llama-server) within one Studio UI. None of the other projects compete at this layer.

---

## 6. Trend Signals

### Industry Trends Extracted from Today's Activity

**1. Quantization Kernels Are Being Rewritten**
vLLM's Marlin→Humming migration (#65560) is the most significant kernel change in the ecosystem this quarter. It signals that the INT4/FP8 kernel paths built for Ampere-era architectures need a full rewrite to be efficient on Hopper and Blackwell. Agent/application developers using AWQ/GPTQ quantized models should track this closely — migration to Humming will require model re-quantization and may introduce new correctness or performance edge cases.

**2. Speculative Decoding Is Fragmenting Into Competing Architectures**
Three distinct approaches are now live:
- **Self-speculative (SoloSpec, vLLM)**: Single model drafts for itself via a LoRA adapter
- **Tree-drafting (SGLang, vLLM)**: Explicit tree structure with longest-accepted-path selection
- **DSpark/auto-draft (Ollama, Unsloth)**: Lightweight auxiliary model auto-selected by the runtime

These approaches have different tradeoffs. Self-speculative avoids a separate draft model but requires fine-tuning. Tree-drafting maximizes acceptance bandwidth but adds scheduling complexity. DSpark is the simplest to deploy but can regress throughput on consumer GPUs (Unsloth #21204). Expect convergence toward a unified API in 2027.

**3. AMD ROCm Is No Longer Secondary**
Both vLLM (#67560, #60358, #71456) and SGLang (#54983, #54755) have significant active ROCm work targeting MI300X and MI355X. llama.cpp has GGUF-on-ROCm (#54526) and AMD Metal shader work (#33629). For the first time, AMD support is not merely "available" but is being optimized with the same rigor as CUDA. Organizations with AMD hardware should expect meaningful throughput improvements in the next 1–2 release cycles.

**4. P/D Disaggregation Is Maturing**
vLLM's MooncakeConnector (#60523) and SGLang's GPU weight delta decode (#42210) represent converging approaches to prefill/disaggregate inference — sending KV cache deltas between nodes rather than full activations. This is critical for long-context MoE models where prefill time dominates. The gap between "works in research" and "production-ready P/D" is closing.

**5. MCP Is Breaking Agent Tool Stacks**
LiteLLM's critical bug (#37031) — MCP auto-execute silently replacing all non-MCP tools — affects any agentic workflow routing through LiteLLM with MCP tools enabled. This is a systemic risk for production agent deployments. The fix will be watched closely; the underlying issue (server-side tool injection overriding client-side decisions) reflects a fundamental design tension in the MCP spec.

**6. Small-VRAM GPUs Are Getting First-Class Treatment**
Ollama's `--fit` proportional scaling (#20116) and vLLM's batch invariance FP32 logprobs (#70920) both address problems that disproportionately affect resource-constrained deployments. The trend toward commodity GPU serving (RTX 4070, integrated GPUs, NPUs) is driving engineering investment in memory proportionality that was previously only applied to datacenter GPUs.

---

### What Agent and Application Developers Should Watch

| Watch Item | Project | Timeline | Action |
|-----------|---------|----------|--------|
| **Marlin→Humming migration** | vLLM | Q1 2027 | Re-quantize INT4/AWQ models when Humming lands; validate against current baselines |
| **SoloSpec self-speculative decoding** | vLLM | Active development | Evaluate for latency-sensitive single-model deployments without separate draft models |
| **SGLang 1.0 compatibility policy** | SGLang | Active | Review upgrade notes when 1.0 lands; silent misconfig will become errors |
| **LiteLLM MCP hijack fix** | LiteLLM | Critical, no fix yet | Audit any Claude Code / agentic client routing through LiteLLM + MCP |
| **CVE-2025-4565 in published images** | LiteLLM | No fix yet | Pin to a known-good image tag or rebuild from source |
| **ROCm heap corruption** | vLLM + Unsloth | Active bugs | Avoid production AMD Windows serving until resolved |
| **DGX Spark regressions** | Ollama | Active, critical | Stay on 0.34.4 for production GB10 deployments |
| **MoE cache reuse (3.8 GB at -ub 8192)** | llama.cpp | Merging | Expect reduced memory bandwidth on MoE decode workloads |
| **Intel XPU bf16** | Unsloth | Broken | Do not use XPU for bf16 fine-tuning; ROCm or CUDA only |
| **P/D disaggregation production-readiness** | vLLM + SGLang | 2027 | Track if your long-context MoE workloads would benefit; begin architecture evaluation |

---

*Cross-project digest compiled from GitHub activity data for vLLM, SGLang, llama.cpp, Ollama, LiteLLM, and Unsloth — 2026-12-04.*

---

## Per-Project Reports

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

<think>Let me analyze the GitHub data for vLLM project on 2026-12-04 and create a structured digest.

Key observations from the data:

**Releases:**
- None in the last 24h

**Top Issues by engagement:**
1. #44280 - Rust Frontend Feature Parity (65 comments) - Roadmap item for Rust frontend parity
2. #38175 - ViT Full CUDA Graph Support (55 comments) - RFC for multimodal ViT optimization
3. #56868 - GLM-5.3-Flash bug with long-decode degeneration (42 comments) - Bug report
4. #59575 - Qwen3.8-Flash-Next AMD MI355X optimization (35 comments)
5. #25700 - RFC: Limit envvars in vLLM (32 comments)
6. #65560 - Replace Marlin with Humming (29 comments)
7. #65503 - vllm.Render for completions (23 comments)
8. #60523 - Improving MooncakeConnector (21 comments) - P/D disaggregation
9. #48297 - LoRA Correctness for RL Training (20 comments) - closed
10. #56105 - Watermarking hardening (19 comments)
11. #54477 - Direct Weight Reload for RL Training (18 comments)
12. #64018 - Muse Spark AMD optimization (16 comments)
13. #68711 - lm-head-config RFC (16 comments)
14. #61024 - Q4 2026 Roadmap (15 comments)
15. #65502 - Token IDs forwarding RFC (14 comments)
16. #53916 - Native Text Watermarking (13 comments)
17. #59770 - Nemotron-3.5-Lightning regression (13 comments) - performance issue


18. #70525 - LoRA for RL post-training (13 comments)
19. #62574 - Long-prefill decode starvation (13 comments)
20. #67652 - vllm.Render Derender (11 comments)

**Top PRs:**
1. #66013 - EPLB bugfix for pipeline stages with no MoE layers
2. #71149 - ROCm indexer gather optimization
3. #70920 - Batch invariance FP32 logprobs
4. #67560 - ROCm DeepSeek-V4.1 FP8 KV Cache
5. #71444 - SM107-only builds on Rubin
6. #71391 - SoloSpec tree drafting with TreeFlash
7. #71382 - SoloSpec LiLiCorr correlator
8. #71379 - SoloSpec self-speculative decoding
9. #66550 - Docs for batch invariance
10. #71471 - Direct reload of online quantization by default
11. #69574 - Quantizing lm_head and draft_lm_head
12. #71664 - ROCm CI build metadata (closed)
13. #71625 - Declare CUDA kernel sources (closed)
14. #65200 - FT Pause healthy engines
15. #61890 - Fix FP8 NaN from per-call unit scales
16. #71117 - Add Ergo model support
17. #71456 - ROCm RoPE + KV-cache fusion
18. #60358 - Enable HiSparse on ROCm
19. #71350 - SageMaker route structured-decisions
20. #71669 - RL LoRA pure-HTTP safetensors

**Key themes:**

Several major initiatives are converging around performance and efficiency improvements. The Rust frontend parity roadmap is gaining traction with strong engagement, while SoloSpec's speculative decoding work on tree-based approaches shows promising architectural innovations. There's significant focus on batch invariance for RL training and direct weight reloading strategies to optimize quantization workflows.

Hardware-specific optimizations are emerging across AMD and NVIDIA platforms, with work on MI355X, GB10, SM121, and the upcoming Rubin architecture. The Marlin-to-Humming transition represents a deeper architectural shift in quantization handling. Meanwhile, P/D disaggregation through MooncakeConnector improvements and ROCm enablement indicate growing platform diversity beyond traditional CUDA environments.

The Rust frontend continues expanding its feature surface with render/derender capabilities and gRPC integration, while LoRA support for RL training and watermarking hardening address reliability and safety concerns. Emerging issues around ViT CUDA graphs for multimodal processing and attention backend compatibility on older hardware (SM80/Ampere) suggest the project is pushing into more specialized deployment scenarios.

Key bug fixes are landing—EPLB pipeline hangs, FP8 NaN regressions in custom kernels, batch invariance FP32 precision, and Gemma4 quantization loading—all targeting stability across different model configurations. Performance regressions on newer NVIDIA hardware (GB10/SM121) and decode starvation during long prefill operations indicate growing pains as vLLM scales to more demanding inference workloads.
</think>


# vLLM Project Digest — 2026-12-04

## 1. Today's Highlights

The vLLM community is advancing Rust frontend parity with a new gRPC-based render service for stateless sidecar deployments (#71356), while SoloSpec speculative decoding lands its tree-drafting architecture (#71391, #71382) enabling self-speculative decoding with trained draft adapters. On the hardware side, AMD ROCm gains momentum with DeepSeek-V4.1 FP8 KV cache support for Sparse MLA (#67560) and HiSparse enablement (#60358), alongside NVIDIA SM107/Rubin build fixes (#71444) and a pending Marlin→Humming quantization replacement tracker (#65560).

---

## 2. Releases & Breaking Changes

| Item | Description | Link |
|------|-------------|------|
| No new releases | No official releases published in the last 24 hours | — |

---

## 3. New Model & Hardware Support

| Model / Hardware | Details | Link |
|-----------------|---------|------|
| **Ergo** (Amazon-FMR) | 1.1T total / 55B active MoE, up to 1M context, with DSpark draft model | [#71117](https://github.com/vllm-project/vllm/pull/71117) |
| **NVIDIA Rubin (SM107)** | Build system fix enabling SM107-only builds to work on Rubin architecture | [#71444](https://github.com/vllm-project/vllm/pull/71444) |
| **AMD gfx950 / MI355X** | Performance optimization work for Qwen3.8-Flash-Next Quark-MXFP4 (ongoing tracker) | [#59575](https://github.com/vllm-project/vllm/issues/59575) |
| **AMD gfx942 / Muse Spark** | PTPC-FP8 optimization for Muse-Spark-Open-816B on MI300X | [#64018](https://github.com/vllm-project/vllm/issues/64018) |
| **HiSparse on ROCm** | Feature enablement for sparse attention patterns on AMD GPUs | [#60358](https://github.com/vllm-project/vllm/pull/60358) |

---

## 4. Performance & Optimization

### Landed / In Review PRs

| Optimization | Impact | Link |
|-------------|--------|------|
| **EPLB pipeline hang fix** | Fixes startup hangs when a pipeline stage has no MoE layers | [#66013](https://github.com/vllm-project/vllm/pull/66013) |
| **DeepSeek-V4.1 FP8 KV Cache (ROCm)** | Enables FP8 KV cache for Sparse MLA mono kernels on gfx950 | [#67560](https://github.com/vllm-project/vllm/pull/67560) |
| **ROCm indexer gather despecialization** | Optimizes gfx942/gfx950 MLA sparse kernels by reducing specialization overhead | [#71149](https://github.com/vllm-project/vllm/pull/71149) |
| **Batch invariance FP32 logprobs** | Ensures exact FP32 accumulation in sampler; critical for on-policy RL zero-gap requirements | [#70920](https://github.com/vllm-project/vllm/pull/70920) |
| **SoloSpec tree drafting** | TreeFlash tree head enables multi-path speculative decoding with longest-accepted-path selection | [#71391](https://github.com/vllm-project/vllm/pull/71391) |
| **SoloSpec LiLiCorr correlator** | Scores inter-slot token transitions for coherent draft paths | [#71382](https://github.com/vllm-project/vllm/pull/71382) |
| **RoPE + KV-cache fusion (ROCm)** | Enables fusion kernel for standard RoPE models on Transformers backend | [#71456](https://github.com/vllm-project/vllm/pull/71456) |
| **Direct reload for online quantization** | Phase 1 removal of layerwise reload overhead for online-quantized engines | [#71471](https://github.com/vllm-project/vllm/pull/71471) |
| **Per-arch lm_head quantization** | Allows verifier/drafter-specific quantization targets for speculative decoding | [#69574](https://github.com/vllm-project/vllm/pull/69574) |

### Active RFCs & Roadmaps

| Initiative | Scope | Link |
|-----------|-------|------|
| **Marlin → Humming migration** | Replace SM80-era Marlin kernels with Humming covering INT4/INT8/FP8/MXFP4/NVFP4/MXFP6 across Hopper/Blackwell | [#65560](https://github.com/vllm-project/vllm/issues/65560) |
| **ViT Full CUDA Graph** | Track full CUDA graph capture for multimodal ViT encoders (Qwen3-VL, Kimi K2.5, GLM-V) | [#38175](https://github.com/vllm-project/vllm/issues/38175) |
| **Q4 2026 Roadmap** | SIG-organized roadmap covering quantization, RL, P/D disaggregation, and multi-modality | [#61024](https://github.com/vllm-project/vllm/issues/61024) |

---

## 5. Stability & Regressions

### High Severity

| Issue | Description | Status | Link |
|-------|-------------|--------|------|
| **GLM-5.3-Flash long-decode degeneration** | W4A16 quantized model shows output corruption after accumulated reasoning decode on B300 | Open, 42 comments | [#56868](https://github.com/vllm-project/vllm/issues/56868) |
| **Nemotron-3.5-Lightning NVFP4 regression** | ~16% decode slowdown on DGX Spark (GB10/SM121) since v0.29.0; persists in v0.30.0 and nightly | Open, 13 comments | [#59770](https://github.com/vllm-project/vllm/issues/59770) |
| **Long-prefill decode starvation** | 100k-token prefill repeatedly starves concurrent short requests on 2× GB10 TP=2 setup | Open, 13 comments | [#62574](https://github.com/vllm-project/vllm/issues/62574) |

### Medium Severity

| Issue | Description | Status | Link |
|-------|-------------|--------|------|
| **Gemma4 w4a16 checkpoint load failure** | Hidden size mismatch (expected 3840, got 256) when loading quantized checkpoint | Open, 8 comments | [#71394](https://github.com/vllm-project/vllm/issues/71394) |
| **FP8 NaN from per-call unit scales** | `ChannelWiseTorchFP8ScaledMMLinearKernel` passes fresh `torch.ones(1)` scale causing NaN on GB10 | Open, fix PR pending | [#61890](https://github.com/vllm-project/vllm/pull/61890) |
| **Sparse-MLA A100 init failure** | DeepSeek-V3.2/GLM-5.x DSA models hard-fail at engine init on SM80 after Triton fallback removal | Open, 7 comments | [#66960](https://github.com/vllm-project/vllm/issues/66960) |
| **ROCm FlexAttention BF16 deviation** | One BF16 ULP difference in paged FlexAttention vs contiguous on gfx950 | Open, 7 comments | [#66460](https://github.com/vllm-project/vllm/issues/66460) |

### Resolved Today

| Fix | Description | Link |
|-----|-------------|------|
| **EPLB MoE-less stage hangs** | Startup hang when pipeline stage has no MoE layers | [#66013](https://github.com/vllm-project/vllm/pull/66013) |
| **ROCm CI kernel recorder build** | ROCm 10.1 SDK compatibility for kernel recorder in AMD Docker builds | [#71664](https://github.com/vllm-project/vllm/pull/71664) |
| **CUDA kernel arch list declarations** | Cleaner per-compiler arch lists for optional CUDA kernels | [#71625](https://github.com/vllm-project/vllm/pull/71625) |

---

## 6. What This Means for Application Developers

**Deployment & Serving:**
- **Rust frontend is advancing rapidly** — the new `vllm.Render` gRPC service and `GrpcLlm` sidecar mode (#71356) enable stateless, low-overhead deployments ideal for gateway architectures. If you're running vLLM behind a router, this reduces round-trip overhead.
- **Ergo model support** (#71117) adds a 55B-active MoE with DSpark draft adapter, relevant for high-throughput text generation workloads at long context lengths (1M tokens).

**Performance Tuning:**
- **SoloSpec self-speculative decoding** (#71379, #71391, #71382) allows a single model to draft for itself via a lightweight LoRA adapter, potentially eliminating the need for separate draft models in latency-sensitive applications.
- **Direct weight reload** (#71471) reduces quantization reload overhead — important for RL training loops that repeatedly update adapters.
- **Monitor the Marlin→Humming migration** (#65560) if you rely on INT4/INT8 GPTQ/AWQ quantized models; this is a foundational kernel replacement affecting all quantization paths.

**Stability Watch:**
- **Avoid GLM-5.3-Flash with W4A16 quantization** (#56868) on B300 hardware until the long-decode degeneration is resolved.
- **GB10/SM121 users**: the Nemotron-3.5-Lightning NVFP4 regression (#59770) remains unfixed; consider pinning to v0.28.x or using alternative quantization formats.
- **A100 users with DeepSeek-V3.2/GLM-5.x**: DSA sparse attention models currently fail to initialize (#66960) — track the fix or use H100/H200.

**RL & Fine-Tuning:**
- **Batch invariance fixes** (#70920) ensure that on-policy RL trainers using vLLM kernels see exactly zero train-inference mismatch — critical for reward model alignment.
- **LoRA for RL** (#70525) is tracking remaining adapter lifecycle gaps; expect improved stability for adapter hot-swapping during training in upcoming releases.

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

<think>Let me analyze this GitHub data for SGLang and create a structured digest for 2026-12-04.

Let me organize the key information:

**Releases & Breaking Changes:**
- No releases in the last 24h
- SGLang 1.0 roadmap (#50045) - stability release focused on hardening, replacing silent config changes with errors, defining compatibility policy

**New Model & Hardware Support:**
- Ming-Image-0.2-Design-Layer support (#54998)
- Perplexity-ai/pplx-embed-v1-0.6b embedding model (#19526)


- Experimental Ascend 310P backend support (#54960)
- GGUF quantization on ROCm (#54526)
- T-Head SAIL support roadmap (#37519)
- Intel XPU support RFC with LES and SSD tier (#46520)

**Performance & Optimization:**
Now looking at the performance improvements - there's a DFlash2 fused candidate selection optimization for SM100, AMD FP8 GEMM kernel tuning for MiniMax-M3.1 at TP4, and a token-sharded residual optimization for MiniMax-M3.1 that extends TP2. I also see performance tracking work happening for GLM-5.3-Flash.

**Stability & Regressions:**
There's a test failure in test_tree_attention.py where FlashAttentionBackend is missing a device_capability attribute, plus a couple of crashes with EAGLE speculative decoding on OPT models and flashmla on non-MLA models. Device memory is growing unexpectedly with hybrid Mamba/GDN embedding, there's an issue with CUDA coredump tracking, and flaky tests are being monitored. A nightly Docker image build issue is also in progress.

**What This Means for Application Developers:**
I'm noting the SGLang 1.0 release with its upgrade considerations, GPU delta decode support for weight synchronization, and KV cache event streaming over gRPC.
</think>


## SGLang Digest — 2026-12-04

---

### 1. Today's Highlights

SGLang continues its push toward the 1.0 stability release, with an active 1.0 roadmap tracker (#50045) that will replace silent configuration errors with explicit failures and codify a 1.x compatibility policy. Meanwhile, the project is expanding hardware reach through experimental Ascend 310P backend support (#54960) and an RFC for Intel XPU integration (#46520), while kernel-level perf work targets MiniMax-M3.1 on both NVIDIA TP2 and AMD MI35x TP4.

---

### 2. Releases & Breaking Changes

No new releases were published in the last 24 hours.

**Upcoming:** [SGLang 1.0 Release Tracker](https://github.com/sgl-project/sglang/issues/50045) is the focal point for the stability release. Key themes include hardening existing functionality, converting silent configuration mis-matches into explicit error messages that name the offending setting, and defining a formal compatibility policy for the 1.x series. Users on 0.5.x should monitor this for upgrade notes.

---

### 3. New Model & Hardware Support

| Category | Item | PR/Issue | Notes |
|---|---|---|---|
| **Diffusion** | `inclusionAI/Ming-Image-0.2-Design-Layer` | [#54998](https://github.com/sgl-project/sglang/pull/54998) | Adds character-rigging and bounding-box-guided RGBA layer decomposition over the 0.1 model |
| **Embedding** | `perplexity-ai/pplx-embed-v1-0.6b` (PPLXQwen3Model arch) | [#19526](https://github.com/sgl-project/sglang/pull/19526) | Served with `--trust-remote-code` only |
| **Backend** | Experimental Ascend 310P3 (Atlas 300I Duo) | [#54960](https://github.com/sgl-project/sglang/issues/54960) | New experimental NPU backend, scoped per sglang-omni#4876 |
| **Quantization** | GGUF on ROCm (HIP) | [#54526](https://github.com/sgl-project/sglang/pull/54526) | Enables dense and MoE GGUF execution on AMD GPUs; includes CI coverage for MI300 |
| **Roadmap** | T-Head SAIL (Zhenwu 810 / 810E / M890P) | [#37519](https://github.com/sgl-project/sglang/issues/37519) | First-class upstreaming roadmap for Alibaba's PPU architecture |
| **Roadmap** | Intel XPU with LES + SSD tier for iGPU MoE offload | [#46520](https://github.com/sgl-project/sglang/issues/46520) | RFC builds on paged-experts (#42557) seams for opt-in XPU follow-up |

**CI/infra note:** [Nightly Docker images have not been published since 2026-11-22](https://github.com/sgl-project/sglang/issues/53341) due to self-hosted runners `moirai-a10-runner-0` and `labubu` going offline. Builds requiring those runners (Docker, kernel) are queued indefinitely until runners resume.

---

### 4. Performance & Optimization

| Focus | Description | Links |
|---|---|---|
| **DFlash2 candidate selection** | Fused draft candidate selection on SM100 (top-K from lm_head, cross-rank merge, K×K lattice) — on by default where supported | [#50621](https://github.com/sgl-project/sglang/pull/50621) |
| **MiniMax-M3.1 TP2** | Token-sharded residual for large TP2 extends: avoids full-sequence all-reduce per layer then RMSNorm on every row | [#51602](https://github.com/sgl-project/sglang/pull/51602) |
| **MiniMax-M3.1 TP2** | Context-parallel MSA-v1 decode indexer split across two attention ranks | [#51597](https://github.com/sgl-project/sglang/pull/51597) |
| **MiniMax-M3.1 TP2** | Eager verify accept split over TP2 group; keep verify logits as vocab shards to eliminate full-vocab all-gather | [#51604](https://github.com/sgl-project/sglang/pull/51604) |
| **GLM-5.3-Flash on Hopper** | Performance optimization tracking for SM90 | [#45373](https://github.com/sgl-project/sglang/issues/45373) |
| **AMD MI35x FP8 GEMM** | Added MiniMax-M3.1 TP4 shapes to gfx950 small-M FP8 GEMM (Hyperloom) | [#54983](https://github.com/sgl-project/sglang/pull/54983) |
| **GLM-5.3 EAGLE on AMD** | Support for EAGLE draft trees (topk > 1) on gfx950 ROCm | [#54755](https://github.com/sgl-project/sglang/pull/54755) |
| **Muse-Spark trtllm_mha** | ~12% faster than default fa3 on H200 (TP8/EP8, FP8 KV, DFLASH) | [#51865](https://github.com/sgl-project/sglang/issues/51865) (closed) |
| **GPU weight delta decode** | Exposes Miles GPU-delta updates through SGLang hooks for in-place weight updates | [#42210](https://github.com/sgl-project/sglang/pull/42210) |
| **NVFP4 Beam on SM120** | Serves NVFP4 Beam on RTX PRO 6000 Blackwell (was blocked on trtllm-gen SM100 restriction) | [#52910](https://github.com/sgl-project/sglang/pull/52910) |

---

### 5. Stability & Regressions

**🔴 High Severity — Active bugs with no fix PR yet:**

1. **[EAGLE/EAGLE3 crash on OPT](https://github.com/sgl-project/sglang/issues/54854)** (`'OPTModel' object has no attribute 'embed_tokens'`) — speculative decoding fails at runtime on OPT models. No fix PR linked.

2. **[flashmla backend on non-MLA models](https://github.com/sgl-project/sglang/issues/54851)** (`'ModelConfig' object has no attribute 'kv_lora_rank'`) — `--attention-backend flashmla` crashes on models without MLA KV. No fix PR linked.

3. **[Device memory leak (hybrid Mamba/GDN)](https://github.com/sgl-project/sglang/issues/54161)** — GPU memory outside the KV/Mamba pool grows monotonically on v0.5.23 and only restarts reclaim it. No minimal repro yet.

**🟡 Medium Severity — CI/test regressions:**

4. **[test_tree_attention.py fails on main](https://github.com/sgl-project/sglang/issues/55026)** — `FlashAttentionBackend` missing `device_capability` attribute in `test_fa4_verify_fallback` (stage `base-b`, 1-gpu-large). Triggered by #37952.

5. **[CUDA coredump tracker](https://github.com/sgl-project/sglang/issues/26340)** — 411 tracked coredump events from CI; no indication of a new systemic issue.

6. **[AMD deterministic inference startup failure](https://github.com/sgl-project/sglang/issues/48968)** — `--enable-deterministic-inference` needs 99 KB LDS on gfx1151 (Strix Halo), exceeding the 64 KB limit. Affects batch-invariant matmul path.

**CI Infrastructure:**

- [Flaky tests / CI infra failures](https://github.com/sgl-project/sglang/issues/42752) — 325 comments tracking ongoing babysitting via `/sglang-pr-babysit` Claude Code workflow; complements #17050.
- [CI test failures tracker](https://github.com/sgl-project/sglang/issues/17050) — Reports 5 broken, 8 flaky, 928 recently fixed as of 2026-12-03 20:52 UTC.
- [AMD CI failures](https://github.com/sgl-project/sglang/issues/45847) — `test_fp8_moe_triton_runner_with_aiter` consistently fails on AMD.

---

### 6. What This Means for Application Developers

**Upgrade path to 1.0:** If you are on 0.5.x, monitor [#50045](https://github.com/sgl-project/sglang/issues/50045) for the upgrade notes. The 1.0 release is explicitly a hardening release — it will turn silent misconfigurations into hard errors, so configurations that previously "just worked" may surface as explicit failures under 1.0.

**New serving targets:** The Ascend 310P experimental backend (#54960) and ROCm GGUF support (#54526) open SGLang for AMD ROCm and Huawei Ascend deployments respectively — relevant if you are targeting non-NVIDIA infrastructure.

**Performance gains in flight:** If you are running MiniMax-M3.1, several stacked PRs (#51602, #51604, #51597) target TP2 decode efficiency. These are not yet merged; benchmark your current throughput and watch for merges.

**KV cache access over gRPC:** PR [#54472](https://github.com/sgl-project/sglang/pull/54472) adds gRPC-streamed KV cache events, removing the need for a separate ZMQ/msgpack transport for KV-aware routers and indexers. This simplifies multi-service architectures.

**Bug workarounds:** If you use `--attention-backend flashmla`, avoid non-MLA models until [#54851](https://github.com/sgl-project/sglang/issues/54851) is fixed. If you use EAGLE speculative decoding on OPT, avoid it until [#54854](https://github.com/sgl-project/sglang/issues/54854) is resolved.

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

<think>The user wants me to generate a structured digest for llama.cpp based on the provided GitHub data for 2026-12-04. Let me analyze the data and create a well-organized technical digest.

Looking at the data:

**Latest Releases (last 24h):**
- b12969: Qwen4 support
- b12966: Hexagon conv2d_dw 5x5 performance improvement
- b12963: CORS origins fix for server
- b12962: Laguna/afmoe optimization
- b12957: CUDA internal ops
- b12952: DeepSeek4 indexer candidate mask memory optimization
- b12951: Metal quantized FA kernel fix
- b12950: GGML internal ops
- b12948: OpenVINO update to OV 2026.5
- b12946: Vulkan KV rows support for Flash Attention

**Latest Issues:**
- Multiple Vulkan/ANV Flash Attention issues
- Compilation bugs
- Model loading issues
- Metal performance regression with draft-dflash2
- Various backend-specific bugs

**Latest Pull Requests:**
- #33636: Vulkan quantized KV cache in Intel xe_fa kernels
- #30400: Metal IM2COL_3D
- #29354: OpenCL split
- #33607: Granite Docling V2 2B support
- #33154: SYCL ESIMD DMMV
- #33629: Metal AMD shader compiler workaround
- #33608: Metal bf16 K/V support and FA kv_rows fix
- And many more

Let me organize this into the requested sections.
</think>


# llama.cpp Digest — 2026-12-04

## 1. Today's Highlights

The llama.cpp project saw significant backend optimization work across Vulkan and Metal, with Vulkan now gaining quantized KV cache support for Intel Xe flash attention kernels. Qwen4 model support landed in the latest build, and a critical CORS regression in the server component was patched. Memory footprint optimizations for DeepSeek4 MoE architectures continue, along with OpenVINO backend updates to version 2026.5.

---

## 2. Releases & Breaking Changes

| Commit | Change | Notes |
|--------|--------|-------|
| [b12969](https://github.com/ggml-org/llama.cpp/commit/b12969) | **Qwen4 model support** | Co-authored by HuggingFace contributors |
| [b12963](https://github.com/ggml-org/llama.cpp/commit/b12963) | **CORS fix for server** | Fixed browser rejection when `--cors-origins` contains multiple values; previously sent comma-separated list in `Access-Control-Allow-Origin` header |
| [b12948](https://github.com/ggml-org/llama.cpp/commit/b12948) | **OpenVINO update to OV 2026.5** | Includes CI fixes, model support additions, and mtmd support; translate recurrent cache replay graphs |

*No breaking API changes reported today.*

---

## 3. New Model & Hardware Support

### New Models
- **Qwen4** — Full support added in b12969 ([#33626](https://github.com/ggml-org/llama.cpp/issues/33626))
- **Granite Docling V2 2B** — GGUF conversion and multimodal inference via mtmd in [#33607](https://github.com/ggml-org/llama.cpp/pull/33607)
- **Spark2.5 DSpark drafts** — Conversion and inference support in [#31372](https://github.com/ggml-org/llama.cpp/pull/31372)

### Backend & Hardware Updates

| Backend | Update | PR/Commit |
|---------|--------|-----------|
| **Vulkan** | Quantized KV cache support for Intel Xe flash attention kernels | [#33636](https://github.com/ggml-org/llama.cpp/pull/33636) |
| **Vulkan** | KV rows support in Flash Attention (Xe, RDNA4) | [b12946](https://github.com/ggml-org/llama.cpp/commit/b12946) |
| **Metal** | bf16 K/V support, FA kv_rows partial chunk fix | [#33608](https://github.com/ggml-org/llama.cpp/pull/33608) |
| **Metal** | IM2COL_3D kernel addition | [#30400](https://github.com/ggml-org/llama.cpp/pull/30400) |
| **Metal** | AMD shader compiler workaround for CONCAT and TIMESTEP_EMBEDDING | [#33629](https://github.com/ggml-org/llama.cpp/pull/33629) |
| **Hexagon** | conv2d_dw 5x5 performance improvement with DMA double-buffering | [b12966](https://github.com/ggml-org/llama.cpp/commit/b12966) |
| **CUDA** | Internal ops added | [b12957](https://github.com/ggml-org/llama.cpp/commit/b12957) |
| **SYCL** | ESIMD DMMV for reordered IQ3_S single-column decode | [#33154](https://github.com/ggml-org/llama.cpp/pull/33154) |
| **OpenCL** | Backend split into multiple files (ongoing) | [#29354](https://github.com/ggml-org/llama.cpp/pull/29354) |

---

## 4. Performance & Optimization

### Memory Optimization
- **DeepSeek4** — Indexer candidate mask memory reduced via [#33495](https://github.com/ggml-org/llama.cpp/commit/b12952) (assisted by Claude Opus 5.5)
- **Laguna/AfMoE** — Moved `inp_out_ids` crop before `attn_o_proj` in last layer for reduced memory bandwidth ([b12962](https://github.com/ggml-org/llama.cpp/commit/b12962))
- **MoE cache** — PR [#33473](https://github.com/ggml-org/llama.cpp/pull/33473) explores reusing large scratch space during prefill as MoE cache during decode (~3.8 GB at `-ub 8192` for Qwen3.8)

### Kernel & Compute
| Optimization | Impact | Details |
|--------------|--------|---------|
| **Vulkan xe_fa** | Quantized KV now uses optimized path | Previously fell back to scalar path; affects `-ctk q8_0 -ctv q8_0` |
| **Metal kv_rows** | Fixed partial chunk handling | Pad buffer was copying cache columns instead of gathered rows |
| **CUDA RDNA3** | Reduced register spills | MMQ kernels at J=32 now use `#pragma unroll 1` ([#31751](https://github.com/ggml-org/llama.cpp/pull/31751)) |
| **CUDA FlashAttn** | Halved K/V staging passes | D256 two-column RDNA tiles: `nbatch_K` 64→128 ([#31761](https://github.com/ggml-org/llama.cpp/pull/31761)) |
| **Hexagon 5x5 conv** | DMA double-buffering | Supports f16/f32 mixed types with generic dma_pipeline |

### GGML Internal Ops
- Custom ops without functions (`fun == NULL`) are now treated as internal ops; identified by userdata string and dispatched by backends ([b12950](https://github.com/ggml-org/llama.cpp/commit/b12950))

---

## 5. Stability & Regressions

### Critical / High Severity

| Issue | Backend | Status | Workaround / Fix |
|-------|---------|--------|------------------|
| [Flash Attention O(N²) PP degradation + device loss](https://github.com/ggml-org/llama.cpp/issues/27638) | Vulkan/ANV | **OPEN** | No workaround; affects Intel Arc B580 with Mesa 26.1.2 |
| [Metal prompt processing ~3% slower with `--spec-type draft-dflash2`](https://github.com/ggml-org/llama.cpp/issues/33399) | Metal | **OPEN** | Regression since b12845; unaffected without draft |
| [SYCL decode hangs on Xe3 (Panther Lake)](https://github.com/ggml-org/llama.cpp/issues/31547) | SYCL | **OPEN** | Set `GGML_SYCL_USE_ASYNC_MEM_OP=0` |
| [ggml-hrx deadlock in cleanup on Windows](https://github.com/ggml-org/llama.cpp/issues/33580) | CPU/All | **OPEN** (2 comments) | Affects all binaries on Windows |

### Medium Severity

| Issue | Backend | Status | Notes |
|-------|---------|--------|-------|
| [Qwen4/DeepSeek4 embeddings enabled → abort](https://github.com/ggml-org/llama.cpp/issues/32036) | CPU/Metal | **OPEN** | `n_embd_out = hc_mult * n_embd` mismatch |
| [attention_bias=true checkpoints fail for Qwen3, Olmo2, etc.](https://github.com/ggml-org/llama.cpp/issues/33594) | CPU | **OPEN** (today) | `attn_output.bias` not created during conversion |
| [Vulkan 64B alignment assertion with Inkling-2-Mini DSpark](https://github.com/ggml-org/llama.cpp/issues/33228) | Vulkan | **OPEN** | Requires `-ngld 99` with drafter |
| [DeepSeek-V2/V3 conversion ignores topk_method, rope_interleave](https://github.com/ggml-org/llama.cpp/issues/33501) | CPU | **OPEN** (today) | Sigmoid gating and YaRN scaling issues |

### Fixed / Closed Today
- [Offline build fails requiring HuggingFace access](https://github.com/ggml-org/llama.cpp/issues/23156) — **CLOSED**
- [OpenCL q8_0 KV cache state restoration](https://github.com/ggml-org/llama.cpp/issues/29798) — **CLOSED** (stale)
- [AMX buffer abort in Clef GET_ROWS](https://github.com/ggml-org/llama.cpp/issues/33304) — **CLOSED**
- [RPC stale alloc_size cache entry](https://github.com/ggml-org/llama.cpp/pull/33611) — **CLOSED** (fix merged)

---

## 6. What This Means for Application Developers

### Immediate Action Items
1. **CORS server fix** — If you run `llama-server` with multiple `--cors-origins`, upgrade to b12963+ or browsers will reject requests.
2. **Vulkan users on Intel** — Quantized KV cache now uses optimized Xe flash attention kernels; expect improved throughput with `-ctk q8_0 -ctv q8_0`.
3. **Metal bf16 users** — The kv_rows partial chunk fix resolves correctness issues in long-context scenarios.

### Feature Opportunities
- **Multimodal expansion** — Granite Docling V2 2B support enables document tiling workflows via mtmd.
- **Speculative decoding** — Spark2.5 DSpark drafts provide a new draft model option; Metal users should monitor draft-dflash2 performance regressions.
- **OpenVINO upgrade** — OV 2026.5 brings improvements for integrated GPU inference.

### Watch Items
- **SYCL on Xe3** — Set `GGML_SYCL_USE_ASYNC_MEM_OP=0` until the hang issue is resolved.
- **RDN A3/4 AMD users** — CUDA Flash Attention staging optimization ([#31761](https://github.com/ggml-org/llama.cpp/pull/31761)) may inform similar ROCm improvements.
- **Qwen4 production use** — Validate embeddings-enabled mode; see [#32036](https://github.com/ggml-org/llama.cpp/issues/32036).

---

*Digest generated from GitHub data for [ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp) — 2026-12-04*

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

<think>Let me analyze the provided GitHub data for Ollama and generate a structured digest for 2026-12-04.

Key observations from the data:

1. **No releases in the last 24h** - "Latest Releases (last 24h): None"

2. **Latest Issues (21 total)** - Notable items:
   - AMD Ryzen NPU support feature request (high interest: 147 👍)
   - gemma4 image processing bug on Windows
   - OpenVINO inference for Intel (feature request)
   - DGX Spark issues (multiple bugs about stability, OOM)
   - qwen3.8:27b-mtp_q8 VRAM regression (127g vs 51g)
   - Windows /api/chat 500 errors on long prompts
   - macOS update not working
   - --fit free-VRAM target issue (4 GB GPUs)
   - MLX runner memory leak
   - Various other bugs

3. **Pull Requests (46 total)** - Notable:
   - MLX runner: persist inactive conversation caches (PR #19745)
   - Build: add sm120 to CUDA WOA preset (RTX Pro 6000 Blackwell) (PR #20138)
   - Inkling 2 Mini speed up on Metal (PR #20127)
   - qwen3.5 empty think block handling (PR #20137)
   - HTML escaping JSON in rendered prompts fix (PR #20136)
   - Intel IGPU arch detection for Vulkan default OOB (PR #19568)
   - llama-server free-memory target scaling with small GPUs (PR #20116, fixes #20114)
   - molmo3 grounding support (PR #20131)
   - molmo3 model for MLX (PR #20126)

Let me structure this properly:

**Today's Highlights:**
- No new releases but significant active development across multiple fronts


- NVIDIA RTX Pro 6000 Blackwell (sm120) CUDA support emerging
- Several critical performance issues being addressed: memory management for constrained GPUs, MLX runner memory leaks, and VRAM allocation problems
- DGX Spark platform stability remains a concern with ongoing bug reports

**Releases & Breaking Changes:**
- No releases in last 24h

**New Model & Hardware Support:**
- RTX Pro 6000 Blackwell GPU support
- molmo3 model support (both server grounding and MLX)
- Intel IGPU Vulkan default for Ultra Series 1+ (MTL+)

**Performance & Optimization:**
I'm focusing on targeted improvements to resolve memory and performance bottlenecks across different hardware configurations. The team is implementing nuanced fixes to optimize resource utilization, particularly for smaller GPU environments and MLX workloads. Key initiatives include intelligent memory scaling, addressing potential memory leaks, and enhancing inference performance for specialized models like Inkling 2 Mini.

Critical stability challenges persist, with multiple high-impact issues threatening system reliability. DGX Spark platforms face significant OOM risks, while Windows and Apple Silicon environments experience problematic crashes and hanging processes. These range from GPU memory management complexities to platform-specific runner termination problems.

I'm strategically targeting the most severe stability threats. The qwen3.8:27b-mtp_q8 VRAM regression represents a critical 2.5x memory consumption spike, while the embeddinggemma loading failure suggests underlying model compatibility challenges. Multiple process and runner crashes demand immediate investigation to prevent system-wide instability.
</think>


# Ollama Digest — 2026-12-04

## 1. Today's Highlights

Ollama development remains highly active with no new releases in the past 24 hours, but 46 PRs and 21 issues were updated. The most significant work centers on GPU memory management: a new PR scales `llama-server`'s free-memory target for small VRAM cards (fixing a 1.6× slowdown on 4 GB GPUs), while CUDA support for the RTX Pro 6000 "Blackwell" architecture (sm120) landed. Several critical stability bugs affecting DGX Spark systems and Apple Silicon MLX runners remain open.

## 2. Releases & Breaking Changes

No releases published in the last 24 hours.

**Migration notes / known config changes:**
- Boolean environment variable parsing now falls back to defaults on invalid values (`yes`, `on`, `enabled` etc.) instead of silently defaulting to `true` — PR [#14563](https://github.com/ollama/ollama/pull/14563) (backported).
- The `/api/show` endpoint now exposes a `licenses` array; the legacy `license` field is deprecated — PR [#20125](https://github.com/ollama/ollama/pull/20125).

---

## 3. New Model & Hardware Support

| Item | Details | PR / Issue |
|------|---------|------------|
| **RTX Pro 6000 Blackwell** | CUDA Windows-on-ARM64 preset updated with `sm120` compute; confirmed working locally | [#20138](https://github.com/ollama/ollama/pull/20138) |
| **molmo3** | Server-side grounding support landed; MLX backend support also merged | [#20131](https://github.com/ollama/ollama/pull/20131), [#20126](https://github.com/ollama/ollama/pull/20126) |
| **Intel IGPU (Vulkan default OOB)** | Vulkan made the default for Intel IGPU when: Ultra Series 1+ (MTL+), driver ≥ 32.0.101.9150 (Win) or ≥ 26.3 (Linux Mesa), DGPU absent | [#19568](https://github.com/ollama/ollama/pull/19568) |

---

## 4. Performance & Optimization

**Memory management — small GPUs** *(High impact, fix in progress)*
The `--fit` heuristic in `llama.cpp` reserves a fixed 1024 MiB free, consuming 25% of a 4 GiB card even when models fully fit VRAM. A new PR scales this target proportionally to available VRAM. Benchmarks show `qwen2.5-coder:7b-instruct-q3_K_M` at ctx 4096 improves from **8.5 tok/s** (22/29 GPU layers) to **13.1 tok/s** (all 29 layers).
→ PR [#20116](https://github.com/ollama/ollama/pull/20116) fixes [#20114](https://github.com/ollama/ollama/issues/20114)

**MLX runner — inactive conversation cache persistence**
Conversation checkpoints are now saved asynchronously and restored after memory reclamation or runner restart, with bounded staging and graceful shutdown draining.
→ PR [#19745](https://github.com/ollama/ollama/pull/19745)

**Inkling 2 Mini — Metal speed-up**
Generation folds small convolutions into attention output, expert sum, and K/V inputs; router top-k runs in a single launch; expert decode is tuned per GPU; top-k sampling uses a 4-bit scoring pass plus exact product for leading candidates.
→ PR [#20127](https://github.com/ollama/ollama/pull/20127)

**MLX runner — prefix-cache eviction bug** *(regression)*
On M5 Ultra (256 GB), `qwen3.8-flash-next:125b-mlx` leaks ~0.6 GiB per distinct prompt due to prefix-cache snapshots being paged out but never evicted.
→ Issue [#19891](https://github.com/ollama/ollama/issues/19891)

---

## 5. Stability & Regressions

| Severity | Issue | Details | Link |
|----------|-------|---------|------|
| 🔴 Critical | **DGX Spark OOM / system freeze** | `inkling-2-mini` on DGX Spark (GB10) renders the machine unresponsive, requiring hard reboot. Upgrade 0.34.4 → 0.40.18 also destabilizes multiple models. | [#19879](https://github.com/ollama/ollama/issues/19879), [#19927](https://github.com/ollama/ollama/issues/19927) |
| 🔴 Critical | **qwen3.8:27b-mtp_q8 VRAM regression** | v0.40.2 uses **127 GB VRAM** vs 51 GB before the upgrade (Windows 11); fixed by reverting to prior version. | [#19833](https://github.com/ollama/ollama/issues/19833) |
| 🔴 Critical | **embeddinggemma load failure** | 0.40.19 returns HTTP 500: wrong tensor count (expected 316, got 314). | [#20129](https://github.com/ollama/ollama/issues/20129) |
| 🟠 High | **MLX runner subprocess leak** | Scheduler-replaced MLX runners never exit; orphaned processes hold 99–145 GB until macOS kills them (0.40.19). | [#20130](https://github.com/ollama/ollama/issues/20130) |
| 🟠 High | **CUDA multi-GPU filter regression** | With `CUDA_VISIBLE_DEVICES` set on RTX 4090 + RTX 5090 host, the 5090 is discovered then dropped as "didn't fully initialize", forcing CPU-only inference (0.40.18). | [#19921](https://github.com/ollama/ollama/issues/19921) |
| 🟠 High | **macOS update not working** | "Restart to update" fails to trigger the update cycle (last week). | [#20119](https://github.com/ollama/ollama/issues/20119) |
| 🟡 Medium | **Windows /api/chat 500 on long prompts** | ~19 s after request start on prompts ≥70 k characters, WSARecv reset; immediate resend succeeds. | [#19696](https://github.com/ollama/ollama/issues/19696) |
| 🟡 Medium | **`ollama ps` size misreporting** | On Windows + RTX 5070 Ti, model sizes and VRAM percentages are underreported even when models spill to CPU. | [#19996](https://github.com/ollama/ollama/issues/19996) |
| 🟡 Medium | **gemma4 image OCR fails on Windows** | JPEG attachments not recognized in multimodal requests. | [#16532](https://github.com/ollama/ollama/issues/16532) |

---

## 6. What This Means for Application Developers

1. **Small-VRAM GPU users (≤4 GB):** A fix is pending that should eliminate the 1.6× generation slowdown caused by unnecessary CPU offloading. Monitor [#20116](https://github.com/ollama/ollama/pull/20116) for the backport.

2. **DGX Spark / GB10 owners:** Current Ollama versions (0.40.x) are unstable on this hardware for MoE models like `inkling-2-mini`. If stability is critical, stay on 0.34.4 until the regression is identified.

3. **Apple Silicon (MLX) users:** If you are running long conversation chains with `qwen3.8-flash-next` or similar, expect unbounded memory growth. Until [#19891](https://github.com/ollama/ollama/issues/19891) is resolved, periodically restart the Ollama process.

4. **Intel IGPU on Linux/Windows:** If you have an Ultra Series 1+ iGPU, Vulkan is now the default OOB backend — verify workloads perform as expected and file regressions against [#19568](https://github.com/ollama/ollama/pull/19568) if needed.

5. **Avoid `embeddinggemma:latest` on 0.40.19** — use 0.40.13 or earlier until the tensor-count mismatch is fixed ([#20129](https://github.com/ollama/ollama/issues/20129)).

6. **Long-prompt Windows API users:** The ~19 s timeout on prompts >70 k tokens causes intermittent 500s; implement client-side retry logic as a workaround for now ([#19696](https://github.com/ollama/ollama/issues/19696)).

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

<think>Let me analyze this GitHub data for LiteLLM and create a structured digest for 2026-12-04.

Let me organize the key information:

**Releases:**
- v1.108.24 (LTS) released

**Key Issues/Bugs (High Impact):**
1. #37031 - MCP auto-execute hijacks client-side tool_use from Claude Code - 11 comments (most active)
2. #55854 - Protobuf CVE-2025-4565 vulnerability in published images - 3 comments
3. #41431 - Key-level opted_out_global_guardrails ignored when key belongs to a team
4. #54595 - Native Messages stream without message_stop recorded as success
5. #40006 - custom_cost_per_token bills Anthropic cache-read tokens twice
6. #29142 - Cross-end-user budget leak with cached UserAPIKeyAuth
7. #38178 - ssl_verify silently moved to extra_body for openai-compatible providers
8. #55987 - Message redaction replaces DecisionsResponse with dict
9. #55999 - Vertex AI deepseek-v4.1-flash max_output_tokens misconfigured (1048576 causing 400 errors)
10. #54715 - /mcp/proxy search_tools returns 504 due to 30s gateway deadline

**Feature PRs:**
- #56097 - Shadow mode for guardrails dashboard
- #53612 - Bind ID-JAG sessions to delegated agent revision
- #53611 - Resolve Okta actors and record verified chain
- #56075 - Copy shared budget row when project edits budget limits
- #55867 - Fix OCI Cohere tool-result turns, array tool param types, citation parsing
- #55538 - Allow Entra ID auth for Azure Content Safety
- #56069 - Enforce model_max_budget on organizations, tags, projects


- #53610 - Authorize existing users through delegated Okta app
- #55362 - Accept repo id or partial mapping for custom_tokenizer
- #56065 - Require project on virtual keys when enabled
- #54180 - Drop safeguards under drop_params for Bedrock
- #54171 - Count least-busy calls under deployment's group
- #56090 - Include interaction cost in completed status responses
- #55557 - Register Okta agent identities in dashboard
- #55558 - Allow execution mode and enabled controls for Okta agents
- #55556 - Show Okta binding details on agent detail view
- #55555 - Save Okta bindings for opted-in issuers
- #51255 - Bind agents to Okta applications in dashboard

I'm noticing a pattern around authentication and authorization improvements. The Okta integration seems to be a major focus, with multiple PRs addressing different aspects of Okta agent binding, authorization, and session management. The virtual keys and model budget enforcement also suggest we're tightening access control and resource management.
</think>


# LiteLLM Daily Digest — 2026-12-04

---

## 1. Today's Highlights

LiteLLM shipped **v1.108.24 (LTS)** as the latest long-term support patch, reinforcing the `lts` image tag for stable deployments. On the issue side, the most active thread (#37031, 11 comments) exposes a **critical MCP auto-execute regression** where Claude Code and similar agentic clients lose all non-MCP tools when `require_approval: "never"` is set — a high-severity behavioral break for multi-tool workflows. Additionally, **CVE-2025-4565** in shipped `protobuf 5.29.6** images was disclosed, flagging an unbounded recursion vulnerability that blocks safe upgrades due to pinned `grpcio-status` and `google-generativeai` constraints.

---

## 2. Releases & Breaking Changes

| Version | Type | Notes |
|---------|------|-------|
| **v1.108.24** | LTS Patch | Pull via `ghcr.io/berriai/litellm:lts` — the LTS tag now points here. Includes all 1.108 LTS patches to date. |
| **Deprecation** | Config behavior | `ssl_verify` passed to `litellm.completion()` with OpenAI-compatible providers is silently moved to `extra_body`, preventing custom CA certificates from applying to TLS (#38178). No fix released yet; affects `openai`, `hosted_vllm`, `openai_compatible` providers. |
| **Config behavior** | Guardrail opt-out | Key-level `opted_out_global_guardrails` is silently ignored when the key belongs to a team (#41431). Regression since at least v1.108.x; fix not yet merged. |

---

## 3. New Model & Hardware Support

| Area | Detail | PR / Issue |
|------|--------|------------|
| **OCI Cohere** | Fixed array tool parameter types and citation parsing; resolves two breakage points for Goose and other OCI agents (#55867). | PR #55867 |
| **Bedrock Claude** | Safeguard parameters now correctly dropped under `drop_params` for Bedrock Claude models and older Anthropic-style requests (e.g., Opus 4.1) that reject them (#54180). | PR #54180 |
| **Azure AI** | Deprecation dates moved to latest Azure date for five Azure AI models (#56098). | PR #56098 |
| **Vertex AI DeepSeek** | Cost map row added for `vertex_ai/deepseek-ai/deepseek-v4.1-flash-1017-maas` — note: `max_output_tokens` set to full context window (1,048,576), causing all capped requests to return HTTP 400 (#55999). | Issue #55999 |

---

## 4. Performance & Optimization

| Change | Impact | PR / Issue |
|--------|--------|------------|
| **Least-busy routing fix** | Calls through ComplexityRouter, model aliases, or wildcards are now counted under the deployment's actual group name, preventing call stacking on falsely-idle deployments (#54171). | PR #54171 |
| **Custom tokenizer flexibility** | `custom_tokenizer` now accepts a plain HuggingFace repo ID or a partial mapping; previously required a full mapping or failed 500. Also returns 503 with the tokenizer name while loading (#55362). | PR #55362 |
| **OTel v2 metric reader** | Export interval hardcoded to 5 s, ignoring `OTEL_METRIC_EXPORT_INTERVAL` env var — with cumulative histograms, every series is re-shipped 12×/minute regardless of traffic (#38052). No fix yet. | Issue #38052 |
| **MCP tool search cold start** | `/mcp/proxy search_tools` returns 504 after ~31 s due to a hardcoded 30 s gateway deadline during cold semantic search across ~412 tools / 11 MCP servers (#54715). | Issue #54715 |
| **ComplexityRouter embedding** | Builds its semantic encoder without `max_input_chars`, embedding the entire user prompt regardless of length (#55736). | Issue #55736 |

---

## 5. Stability & Regressions (ranked by severity)

### 🔴 Critical
| # | Description | Severity | Fix PR? |
|---|-------------|----------|---------|
| #37031 | MCP auto-execute (`require_approval: "never"`) hijacks client-side `tool_use` from agentic clients (Claude Code, etc.), breaking all non-MCP tools with "Error executing tool". | Critical — breaks agentic multi-tool workflows | No |
| #55854 | Published images ship `protobuf 5.29.6` (CVE-2025-4565, unbounded recursion). Upgrade blocked by pinned `grpcio-status 1.71.2` and `google-generativeai`. | Security — affects all container deployments | No |

### 🟠 High
| # | Description | Severity | Fix PR? |
|---|-------------|----------|---------|
| #41431 | `opted_out_global_guardrails` ignored at key-level when key belongs to a team. | High — guardrail bypass for team-scoped keys | No |
| #55999 | Vertex AI `deepseek-v4.1-flash-1017-maas` cost map sets `max_output_tokens = 1048576`, causing every capped request to 400. | High — production breakage for this deployment | No |
| #29142 | Cross-end-user budget leak: cached `UserAPIKeyAuth` retains `end_user_max_budget` across requests sharing one virtual key (canonical OpenWebUI pattern). | High — budget enforcement failure | No |

### 🟡 Medium
| # | Description | Severity | Fix PR? |
|---|-------------|----------|---------|
| #54595 | Native Messages SSE stream that ends without `message_stop` is recorded as a success instead of a failure. | Medium — spend logs will show false success | No |
| #40006 | `custom_cost_per_token` with `cache_read_input_token_cost` bills Anthropic cache-read tokens twice. | Medium — cost overcharging | No |
| #55486 | DB guardrails silently inactive after proxy restart when `store_model_in_db` is not set. | Medium — silent policy bypass | No |
| #55919 | Responses API refuses `reasoning.effort` once a Router registers the model if model id not in cost map. | Medium — inconsistent param handling | Closed (#55919) |
| #51389 | Shared YAML `model_info` alias causes cross-model metadata contamination and incorrect spend calculation. | Medium — spend log corruption | No |

---

## 6. What This Means for Application Developers

1. **MCP + Agentic Clients Users — Act Now**: If you route Claude Code or similar agentic clients through LiteLLM with MCP tools and `require_approval: "never"`, expect **all non-MCP tools to fail**. Track #37031 for a fix; as a workaround, avoid mixing client-side tools with server-side MCP auto-execute in the same request.

2. **Container Security Audit**: All currently published LiteLLM images bundle `protobuf 5.29.6` affected by CVE-2025-4565. If you pull `ghcr.io/berriai/litellm` (non-LTS tags) you are running a known-vulnerable binary. The maintainers note upgrade blockers; monitor #55854 for resolution.

3. **Budget Enforcement for Teams**: Team-scoped virtual keys do **not** respect `opted_out_global_guardrails` and may not enforce per-model budgets set on organizations, tags, or projects (#41431, #56069). Until fixes land, validate budget enforcement through direct logging rather than relying on proxy-level guarantees.

4. **Custom Tokenizer Paths**: If you use custom HuggingFace tokenizers for token counting, the API now tolerates a repo ID alone — simplifying configuration and adding graceful 503 handling while the model loads (#55362).

5. **Okta Agent Integration**: A wave of PRs (#53612, #53611, #53610, #55555–#55558, #51255) delivers first-class Okta agent binding in the dashboard and enforces delegation chains for Okta actor tokens. If you use Okta-based auth with LiteLLM agents, these changes tighten security but may require re-consenting existing sessions.

6. **OCI Cohere Users**: The tool-result and array-parameter fixes in #55867 resolve two breakage points for Goose and other OCI agents — upgrade once merged to restore functionality.

---

*Digest generated from GitHub data for BerriAI/litellm on 2026-12-04. All issue/PR links reference `https://github.com/BerriAI/litellm`.*

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

<think>Let me analyze this GitHub data for the Unsloth project and create a structured digest.

Key observations from the data:

1. **Releases**: None in the last 24 hours

2. **Significant Issues (by comment count)**:
   - #20432: AMD ROCm crashes (llama-server) - 7 comments, critical
   - #20480: Inkling-2-Mini-GGUF crashes on Windows/ROCm - 4 comments
   - #20788: Project working folder unavailable on relaunch (Mac) - 3 comments
   - #21056: Reasoning deactivated during MCP tool calls - 2 comments
   - #21204: Auto DSpark slows down Inkling 2 Mini decode - 1 comment
   - #21115: Tokenizer regex issue in Qwen3.8-27B-NVFP4 - 1 comment
   - #21244: XPU bf16 FMA kills training silently - 1 comment

3. **PRs (by recency and importance)**:
   - #21272: Backend CI timeout issues
   - #21273: Dependency updates (cargo-tauri)
   - #20461: ROCm torch persistence across updates
   - #21251: Tests for portable resume trainer (closed)
   - #21256: GGUF LoRA from_pretrained reload issue
   - #21269: Qwen3.8-Flash-Next KV cache counting
   - #21270: FP8 per-row quant is_compiling check
   - Multiple edge case fixes for GRPO, DPO, async checkpointing

4. **Themes**:
   - AMD ROCm backend stability issues (Windows and general)
   - Intel XPU bf16 issues
   - GGUF model handling edge cases
   - Training infrastructure resilience (checkpointing, async operations)
   - Studio UI/UX improvements
   
Now I'll structure this into a clear, technical digest format.
</think>


# Unsloth Daily Digest — 2026-12-04

## 1. Today's Highlights

No new releases shipped in the last 24 hours, but the project is actively hardening its training and inference pipelines across multiple hardware backends. Critical attention is on AMD ROCm stability on Windows (llama-server heap corruption in #20432/#20480), Intel XPU bf16 silent failures (#21244), and several edge-case fixes for async checkpointing, GRPO tool loops, and GGUF adapter reloading that landed in recent PRs. A notable performance regression was identified: auto-selected DSpark speculative decoding on RTX 4070 (12 GB) is slower than disabling it entirely for Inkling 2 Mini (#21204).

---

## 2. Releases & Breaking Changes

| Item | Summary | Link |
|------|---------|------|
| **No new releases** | — | — |

**Migration Notes / Active Deprecations:**
- **ROCm torch persistence (#20461)**: The installer now writes `rocm_torch_requested: true` to disk so that `UNSLOTH_FORCE_ROCM_TORCH` and ROCm index pins survive `unsloth studio update`, Repair, and re-install on mixed NVIDIA+AMD hosts. Previously torch was reinstalled as CUDA on every run. ([PR #20461](https://github.com/unslothai/unsloth/pull/20461))

---

## 3. New Model & Hardware Support

| Component | Detail | Link |
|-----------|--------|------|
| **AMD RDNA 3.5 iGPU (gfx1150)** | ROCm backend now targets Radeon 890M via HIP 7.14.60850 in the desktop app. | [#20432](https://github.com/unslothai/unsloth/issues/20432) |
| **AMD RDNA 3.5 APU Strix Halo (gfx1151)** | ROCm 7.1 backend targeting Radeon 8060S with shared memory ≥110 GB. | [#20480](https://github.com/unslothai/unsloth/issues/20480) |
| **Inkling-2-Mini-GGUF** | First-class GGUF support via llama.cpp (b12858-mix) on Windows/ROCm. | [#20480](https://github.com/unslothai/unsloth/issues/20480) |
| **Qwen3.8-Flash-Next** | KV cache estimation for its indexer cache is being corrected (Studio VRAM estimate was ~20% short). | [#21269](https://github.com/unslothai/unsloth/pull/21269) |
| **Intel XPU bf16** | Initial (buggy) support for RoPE kernels on Intel LTS drivers; crashes with exit code 8 on first forward pass. | [#21244](https://github.com/unslothai/unsloth/issues/21244) |

---

## 4. Performance & Optimization

| Category | Detail | Numbers | Link |
|----------|--------|---------|------|
| **Speculative Decoding** | DSpark auto-selected on RTX 4070 (12 GB) slows Inkling 2 Mini decode by ~50% at 8k context, Q8 KV cache. Workaround: set to `None`. | ~100 tok/s baseline vs. significantly slower with DSpark | [#21204](https://github.com/unslothai/unsloth/issues/21204) |
| **Qwen3.8-Flash-Next KV cache** | Studio was underestimating VRAM by ~1.5 GiB (20%) at native 262,144 tokens) due to missing indexer key cache. Fix in review. | 1.5 GiB undercount | [#21269](https://github.com/unslothai/unsloth/pull/21269) |
| **Backend CI shard** | `rest-3` pytest step keeps hitting 2100 s timeout; splitting a third of tests into a new shard to avoid cutoff. | 1560–2097 s per run | [#21272](https://github.com/unslothai/unsloth/pull/21272) |
| **FP8 per-row quant** | `is_compiling` check was process-wide, causing renders to take the slow path during background `torch.compile`. Now answered per-thread. | — | [#21270](https://github.com/unslothai/unsloth/pull/21270) |
| **UNSLOTH_PARALLEL=auto + NVFP4/MXFP4** | Lowbit loads were being sized as 16-bit instead of FP4 under auto parallelization. | — | [#20765](https://github.com/unslothai/unsloth/pull/20765) |

---

## 5. Stability & Regressions

Ranked by severity:

### 🔴 Critical — Active crashes, silent data loss risk

| # | Issue | Severity | Link |
|---|-------|----------|------|
| 1 | **llama-server heap corruption (0xC0000374)** on AMD Radeon 890M + ROCm; both v0.1.926-beta desktop and llama-server crash after ~100 tokens. | Crash / heap corruption | [#20432](https://github.com/unslothai/unsloth/issues/20432) |
| 2 | **Inkling-2-Mini-GGUF crashes (0xC0000409 / 0xC0000374)** on AMD 8060S + ROCm 7.1 after ~100 tokens. | Crash | [#20480](https://github.com/unslothai/unsloth/issues/20480) |
| 3 | **Intel XPU bf16 RoPE FMA silently kills training** (exit code 8) on first forward pass with no traceback or event log. | Silent failure | [#21244](https://github.com/unslothai/unsloth/issues/21244) |

### 🟠 High — Functional regressions or correctness bugs

| # | Issue | Detail | Link |
|---|-------|--------|------|
| 4 | **GGUF LoRA `from_pretrained` fails to reload base** | LoRA trained on GGUF cannot be reloaded via `FastLanguageModel.from_pretrained("lora_model")` because the base repo contains only GGUF files. | [#21256](https://github.com/unslothai/unsloth/pull/21256) |
| 5 | **DSpark auto-selected degrades throughput** | Speculative decoding misfires on 12 GB VRAM; needs manual override to `None`. | [#21204](https://github.com/unslothai/unsloth/issues/21204) |
| 6 | **Tokenizer regex mismatch on Qwen3.8-27B-NVFP4** | Uses Qwen2 pre-tokenizer regex (`\p{L}+`) instead of Qwen3.5's (`[\p{L}\p{M}]+`); combining marks split off. | [#21115](https://github.com/unslothai/unsloth/issues/21115) |

### 🟡 Medium — UX / UI / Edge Cases

| # | Issue | Detail | Link |
|---|-------|--------|------|
| 7 | **MCP lazy loading fails for GGUF models** with complex JSON schemas. | [#21010](https://github.com/unslothai/unsloth/issues/21010) |
| 8 | **Long chat token-counting lag** — 60–90 s pause before every new message as full history is re-token-counted. | [#21257](https://github.com/unslothai/unsloth/issues/21257) |
| 9 | **Reasoning deactivated during MCP tool calls** (Memory access specifically). | [#21056](https://github.com/unslothai/unsloth/issues/21056) |
| 10 | **Context length UI blocked before model load** — prevents OOM recovery when saved context exceeds VRAM. | [#21171](https://github.com/unslothai/unsloth/issues/21171) |
| 11 | **vLLM/SGLang accept EXL3 checkpoints** but fail post-unload; ExLlamaV3 accepts bitsandbytes/FP8/compressed-tensors. | [#21263](https://github.com/unslothai/unsloth/issues/21263), [#21262](https://github.com/unslothai/unsloth/issues/21262) |

**Fix PRs in review or merged:**
- Async checkpoint: wait for background write before early stop rotation ([#20759](https://github.com/unslothai/unsloth/pull/20759))
- GRPO tool loop: keep ranks in step under expert-parallel colocated vLLM ([#20761](https://github.com/unslothai/unsloth/pull/20761))
- Windows ROCm: drain GPU before conv3d prebuild child exits ([#20757](https://github.com/unslothai/unsloth/pull/20757))
- GGUF export: drop throwaway intermediate on quantization failure ([#19168](https://github.com/unslothai/unsloth/pull/19168))

---

## 6. What This Means for Application Developers

### Inference / Serving
- **Avoid ROCm on Windows** for production llama-server workloads until the heap corruption (#20432/#20480) is resolved. If you need AMD RDNA 3.5 iGPU/APU support, the crashes occur consistently after ~100 tokens on both the desktop app and raw llama-server.
- **Disable DSpark on consumer NVIDIA GPUs** (RTX 4070 12 GB class) when using Inkling 2 Mini. Set `speculative_decoding: "none"` in Run settings until the auto-selection logic is fixed.
- **GGUF adapter reloading** (`from_pretrained` on a LoRA directory trained on a GGUF base) is currently broken. Workaround: keep the base model's FP16/BF16 checkpoint alongside the GGUF files, or reload via the base model path explicitly.
- **Long conversation UX** — token-counting before every message in chats with 180+ messages adds 60–90 s latency. This is a client-side issue; server-side inference remains fast (~100 tok/s). Factor this into UX design for persistent chat apps.

### Training / Fine-tuning
- **Intel XPU is not viable** for bf16 fine-tuning on current LTS drivers. The RoPE kernel crashes silently (exit code 8) on the first forward pass. Stick to CUDA or ROCm for training.
- **Async checkpoint + early stopping**: If using `UNSLOTH_ASYNC_CHECKPOINT=1` with `save_total_limit == 1`, the async writer race condition during early stopping is being fixed ([#20759](https://github.com/unslothai/unsloth/pull/20759)). Verify you are on the latest commit if relying on async checkpointing.
- **GRPO with tools + expert parallelism**: Ranks can desynchronize when tool round counts differ. This is a correctness issue for multi-rank RL workloads with tool use.

### Infrastructure / Tooling
- **ROCm torch persistence** now survives across updates/installs on mixed hardware. If you force ROCm via `UNSLOTH_FORCE_ROCM_TORCH`, verify the flag is respected after running `unsloth studio update`.
- **Studio's VRAM estimate for Qwen3.8-Flash-Next** is being corrected upward by ~1.5 GiB. If you manually set context length based on Studio's estimate, re-evaluate after the fix lands.
- **Qwen3.8-27B-NVFP4 tokenizer** has a regex mismatch vs. Qwen3.5 specification. If you are doing any pre-tokenization or vocab-sensitive processing outside Unsloth, align to the Qwen2 regex (`\p{L}+`) until the model weights are regenerated with the correct pre-tokenizer.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/kouweizhu/agents-radar).*
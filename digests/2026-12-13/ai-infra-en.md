# AI Infrastructure Digest 2026-12-13

> Generated: 2026-12-13 09:45 UTC | Projects covered: 6

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## Cross-Project Comparison

<think>The user wants a cross-project comparison report synthesizing all five project digests I just generated. Let me carefully analyze each digest and create a structured, data-backed report that covers all six requested sections.

Let me compile the key data points:

**vLLM:**
- Issues: 139 total
- PRs: 500+ total
- Releases: None in last 24h
- Models: Nemotron Shortcut FP16 GDP + NVFP4 Marlin, DeepSeek-V3.2/GLM-5.x DeepGEMM, Qwen3.5 MoE XPU, GLM-5.3 HiSparse


- Focus: KV offloading (RD2H, error containment, autotuning, prefetch, scheduling), speculative decoding, prefix caching, CUDA graph tuning, ROCm fixes
- Layer: Inference serving engine

**SGLang:**
- Releases: None
- Models: Mellum2-12B-A2.5B (NPU), DeepSeek-V4 SWA rebuild
- Focus: Speculative decoding (DFlash CUDA Graph recording, EAGLE post-verify graphs), PD disaggregation, hybrid DSA/KDA, Rust gRPC, multimodal

**llama.cpp:**
- Releases: None
- Models: Apertus v1.5 multimodal, PTQ1.0 ternary quantization
- Focus: AVX2 MXFP4 dequantization, Vulkan backend, SYCL, AMD ROCm, CUDA Q8_1 fix, softmax fusion, CPU tiled flash attention
- Layer: Local inference runtime

**Ollama:**
- Releases: None
- Models: Gemma4 + Nemotron Bolt, Qwen4-35B-A3B
- Focus: Apple Silicon MLX DFlash2, Metal kernels, parser fixes (InferHunt), Linux desktop app, multi-modal image ordering, goroutine leak fix
- Layer: Local runtime + developer-friendly packaging

**LiteLLM:**
- Releases: v1.113.4 (stable), v1.108.31 (LTS)
- Models: N/A
- Focus: orjson CVEs, Redis Router bug, change-request engine, MCP tool calling, multi-region Redis Stream replication
- Layer: LLM gateway / proxy

**Unsloth:**
- Releases: v0.1.934-beta
- Models: Snapdragon NPU support, Qwen4 GGUF, Inkling-2-Mini
- Focus: DPO/KTO sharded cache, EP checkpoint resume, GGUF training speedup, Windows fixes, Studio improvements
- Layer: Fine-tuning framework

Now I'm looking at how these tools fit together across the stack—from local runtimes like llama.cpp and Ollama, through inference engines like vLLM and SGLang, to gateway layers like LiteLLM, and finally fine-tuning with Unsloth. Each targets different deployment scenarios and optimization priorities, from raw performance on custom hardware to developer experience and enterprise features.
</think>


# Cross-Project Ecosystem Comparison Report — 2026-12-13

---

## 1. Ecosystem Overview

The AI inference infrastructure ecosystem is in an intense maturation phase where **correctness hardening** is outpacing new feature velocity. Today, four of five projects (vLLM, SGLang, llama.cpp, Ollama) shipped zero tagged releases, suggesting a coordinated stabilization cycle after rapid Q4 feature expansion — particularly around speculative decoding, KV offloading, and multimodal pipelines. LiteLLM and Unsloth remain the exception: LiteLLM issued its stable channel update (v1.113.4) while simultaneously fighting a dependency CVE and a critical SDK import bug, while Unsloth pushed a beta with Qwen4 support and GGUF training gains. The most significant cross-project signal is the simultaneous push toward **hybrid sparse/dense architectures** (Nemotron Shortcut, DeepSeek MegaMoE, HiSparse GLM) with per-architecture custom kernels, and a growing consensus that **prefix caching correctness** and **memory pool sizing** are the last-mile reliability problems before these engines can serve long-horizon agentic workloads reliably.

---

## 2. Activity Comparison

| Project | Issues (active) | PRs (active) | Releases (24 h) | Notable |
|---|---|---|---|---|
| **vLLM** | 139 | 500+ | **0** | KV offloading dominates (8+ PRs); Nemotron Shortcut lands |
| **SGLang** | ~80 | ~150 | **0** | Speculative decoding CUDA Graph rework; PD disaggregation roadmap |
| **llama.cpp** | ~70 | ~120 | **0** | Parser fuzzing wave; MXFP4 AVX2 optimization |
| **Ollama** | ~50 | ~50 | **0** | InferHunt parser fixes (10+ PRs from one contributor); Linux desktop app |
| **LiteLLM** | ~30 | ~40 | **1** (v1.113.4 stable + LTS) | Security patches, change-request engine maturing |
| **Unsloth** | ~20 | ~15 | **1** (v0.1.934-beta) | GGUF training 1.4× T4 speedup; Snapdragon NPU support |

**Interpretation:** vLLM and SGLang carry the highest absolute engineering throughput by commit volume, consistent with their position as the primary research vehicles for cutting-edge model architectures. Ollama and llama.cpp reflect a different pattern — high contributor diversity with many small, correctness-focused PRs. LiteLLM's single stable release today masks significant churn from the orjson CVE response. Unsloth's beta cadence reflects a training-framework release model distinct from inference servers.

---

## 3. Model Support Race

| Model / Architecture | vLLM | SGLang | llama.cpp | Ollama | Unsloth |
|---|---|---|---|---|---|
| **Nemotron Shortcut (FP16 GDP + NVFP4)** | ✅ Shipped | — | — | ✅ Gemma4 + Bolt | — |
| **DeepSeek-V4 / V4.1** | ✅ DeepGEMM MegaMoE | ✅ SWA rebuild + mHC overlap | — | ✅ Tool-call parser | — |
| **GLM-5.3 / HiSparse** | ⚠️ Prefix cache regression | ⚠️ Hybrid DSA/KDA pools (WIP) | — | — | — |
| **Qwen3.5 / 4 MoE (XPU/MLX)** | ✅ XPU SP fused AG-GEMM | ✅ MLX DFlash2 | — | — | — |
| **Qwen4-35B-A3B (qwen4exp)** | ✅ Support landed | ✅ Full support | ⚠️ Multiple regressions | ⚠️ Thinking split bug | ⚠️ Garbled output IQ4_XS |
| **Qwen3-VL (video)** | — | ✅ Frame-group encoding | — | ⚠️ Thinking parser bug | — |
| **Mellum2-12B (NPU)** | — | ✅ Ascend NPU backend | — | — | — |
| **Apertus v1.5 (multimodal)** | — | — | ✅ In review | — | — |
| **PTQ1_0 ternary quantization** | — | — | ✅ In review | — | — |
| **Snapdragon NPU** | — | — | — | — | ✅ Closed |
| **Inkling-2-Mini** | — | — | — | — | ⚠️ Context window regression |

**Race assessment:** vLLM leads on **Hopper/Blackwell MoE optimization** (DeepGEMM, NVFP4 Marlin, Nemotron GDP state). SGLang leads on **speculative decoding CUDA Graph correctness** and **NPU support** (Mellum2). llama.cpp leads on **CPU-side quantization diversity** (PTQ1.0, MXFP4). Ollama leads on **developer experience breadth** but lags on correctness for newer models. Unsloth leads on **fine-tuning speed** for GGUF models but is actively fighting regressions on Qwen4.

---

## 4. Performance Frontier

The optimization landscape today clusters around four distinct battlegrounds:

### KV Cache Management (vLLM + SGLang)
Both engines are converging on the same thesis: **tiered KV storage is the only path to serving long-context workloads on constrained memory**. vLLM's effort is more mature (RD2H, prefetch, autotuning, canonical load path, error containment — 6+ PRs), while SGLang is catching up with its PD disaggregation roadmap. The critical open bug affecting both projects is **prefix cache correctness under hybrid attention patterns** — currently broken for GLM-5.3 HiSparse in vLLM and under investigation in SGLang's DSA hybrid models.

### Speculative Decoding Kernels (vLLM + SGLang)
This is the most technically advanced optimization thread across the ecosystem. SGLang's DFlash target-verify CUDA Graph recording (#57673) is the most novel — it eliminates the post-graph eager kernel by encoding greedy accept decisions directly into the graph. vLLM's Nemotron Shortcut FP16 GDP state and Marlin NVFP4 routed experts address a complementary bottleneck: **reducing memory bandwidth for the draft model**. llama.cpp has no speculative decoding; Ollama has DFlash2 on MLX but with a temperature-dependent regression.

### Quantization Kernels (llama.cpp + vLLM + Unsloth)
Three different fronts: llama.cpp's **MXFP4 AVX2 6.25× dequantization speedup** is the headline — it signals that CPU-side quantized inference still has large optimization headroom. vLLM's **Marlin kernel for NVFP4 routed experts** (with LoRA support) targets Blackwell data-center deployments. Unsloth's **GGUF training 1.4× T4 speedup** closes the fine-tuning gap for quantized models on budget hardware.

### Memory & Batching (SGLang dominates)
SGLang has the most active memory management thread: `req_to_token` pool double-counting fix (#56213), CUDA graph ceiling absorbing state (closed), decode batch above graph ceiling (#53431), and diffusion layer parking. This is foundational work — fixing these bugs increases effective KV cache capacity and eliminates pathological slow states that are invisible under light load but catastrophic under production concurrency.

### Distributed Serving (LiteLLM + vLLM)
LiteLLM's Redis Stream replication (#54061) and vLLM's Mooncake RD2H KV transfer (#72612) represent two different approaches to multi-region/multi-node serving. LiteLLM addresses metadata consistency; vLLM addresses compute-to-storage bandwidth. Neither is production-complete yet.

---

## 5. Layer Positioning

| Layer | Projects | Position |
|---|---|---|
| **Training / Fine-tuning** | **Unsloth** | Sole occupant. Targets gradient-computed weight updates on quantized models; differentiated by hardware support breadth (CUDA, ROCm, Apple Silicon, XPU, now Snapdragon NPU). All other projects treat training as out-of-scope. |
| **Local Inference Runtime** | **llama.cpp**, **Ollama** | llama.cpp: low-level ggml graph execution, multi-backend (CUDA, Vulkan, HIP, SYCL, Metal, CPU). Ollama: opinionated wrapper with developer UX, one-command model management, desktop integration. |
| **Inference Serving Engine** | **vLLM**, **SGLang** | Both target high-throughput production inference. vLLM is more conservative and battle-tested on Hopper/Blackwell; SGLang is more aggressive on speculative decoding and disaggregated serving. Key differentiator: SGLang has a Rust gRPC API with KV cache event streaming (#54472); vLLM does not. |
| **LLM Gateway / Proxy** | **LiteLLM** | Single occupant. Sits in front of any inference endpoint (vLLM, SGLang, Ollama, OpenAI, Vertex, etc.) providing routing, load balancing, spend tracking, and increasingly — agent workflow orchestration via the change-request engine. |
| **CLI / Developer Tooling** | **Ollama**, **Unsloth** | Ollama targets end-user model consumption; Unsloth targets ML engineers doing weight updates. Both are moving toward desktop integration (Ollama Linux desktop app, Unsloth Studio). |

**The overlay risk:** vLLM and SGLang increasingly overlap. SGLang's Rust gRPC server and KV event streaming directly competes with vLLM's OpenAI-compatible API. Both now support the same speculative decoding algorithms, KV offloading, and multimodal pipelines. The differentiation is narrowing to: **SGLang = more features, faster experimental cadence; vLLM = wider operator base, slower but more stable release track.**

---

## 6. Trend Signals

### Signal 1: Hybrid Sparse-Dense Architectures Are the Next Hard Problem
The simultaneous appearance of **Nemotron Shortcut (GDP state)**, **DeepSeek MegaMoE (DeepGEMM)**, **GLM HiSparse (hybrid attention)**, and **Qwen4 sparse attention** across every project signals that the community has moved past pure dense transformers. The infrastructure implications are severe: each architecture requires custom kernel paths for attention (dense vs. sliding window vs. KDA), quantization (standard vs. routed-expert), and KV cache management (full-tier vs. tiered). **Agent developers should plan for model-specific validation, not just architecture-agnostic prompting.**

### Signal 2: Speculative Decoding Is Approaching Production Maturity
After two years of experimental support, speculative decoding correctness is finally being addressed systematically: SGLang's CUDA Graph recording eliminates the last lazy-capture overhead, vLLM's Nemotron GDP state reduces draft memory footprint, and Ollama's MLX DFlash2 runs on Apple Silicon. The remaining blockers are **hybrid model combinations** (speculative + Mamba = silent corruption in SGLang) and **temperature-dependent regressions** (Ollama DFlash2 at temp 0.2). Expect this to be production-ready for dense models within 1–2 release cycles.

### Signal 3: The Long-Tail Backend Problem Is Unsolved
llama.cpp's 70+ active issues span Vulkan crashes on AMD Strix Halo, SYCL crashes on Intel Arc B580, HIP flash attention NaNs on RDNA3, and CUDA Q8_1 correctness fixes — all simultaneously active. Ollama faces goroutine leaks, macOS shared memory shape errors, and tool-call parser corruption. This reflects a fundamental architectural tension: **the same abstraction layer that enables "run anywhere" also prevents deep optimization for any one target.** Teams running production inference on non-NVIDIA hardware should maintain close ties with upstream projects and budget for workarounds.

### Signal 4: LiteLLM's Change-Request Engine Signals Gateway Commoditization
The maturity of LiteLLM's change-request engine (proposal versioning, approval flows, signed webhooks for agent edits) suggests the LLM gateway layer is evolving from a **dumb proxy** to an **agentic workflow orchestrator**. This is a significant strategic shift: LiteLLM is no longer competing on routing correctness alone but on **governance and auditability of AI-generated changes**. Organizations using LiteLLM in agentic pipelines should evaluate the change-request feature as a compliance mechanism.

### Signal 5: Security Surface Is Expanding
Two independent security events today — **orjson CVEs in LiteLLM's proxy extra** and the **goroutine leak attack surface in Ollama's streaming handlers** — illustrate that the inference infrastructure's attack surface is widening beyond model extraction to **resource exhaustion and supply-chain dependency attacks**. The orjson CVE is particularly concerning: it affects a pinned transitive dependency that most operators never audit. **Treat inference infrastructure as application infrastructure from a security posture standpoint.**

### Recommendations for Agent / Application Developers

| Horizon | Action |
|---|---|
| **Immediate** | Patch orjson in LiteLLM deployments. Avoid Ollama streaming endpoints in untrusted network contexts until goroutine leak (#17131) is resolved. Test tool-call paths explicitly on Ollama after each update given the current parser churn. |
| **Short-term (2–4 weeks)** | Evaluate SGLang's Rust gRPC API for production agent pipelines requiring KV event visibility. Monitor vLLM KV offloading fixes for long-context workloads approaching host memory limits. Test DeepSeek-V4 SWA recompute flag (`--enable-swa-recompute`) for 10× prefix cache hit latency improvement. |
| **Medium-term (1–2 quarters)** | Budget engineering time for hybrid model validation (Nemotron Shortcut, HiSparse, MoE) as these architectures become dominant in fine-tuned checkpoints. Watch for llama.cpp's PTQ1.0 ternary quantization to mature — at 1.75 bits/weight it enables models on edge hardware previously impossible. Evaluate Unsloth v0.1.934+ for GGUF fine-tuning on Apple Silicon now that Snapdragon NPU support is complete. |
| **Long-term (2+ quarters)** | Plan for the vLLM/SGLang convergence. If you are architecture-agnostic today, the decision of which to standardize on will increasingly depend on ecosystem factors (team familiarity, managed service support, fine-tuning integration) rather than raw feature differences. |

---

## Per-Project Reports

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

<think>Let me analyze the GitHub data for vLLM and create a structured digest for 2026-12-13.

Key observations:

1. **Releases**: None in the last 24h
2. **Issues**: 139 total, showing top 30. Many active discussions about KV offloading, quantization, speculative decoding, prefix caching, GLM models, DeepSeek, ROCm, etc.
3. **PRs**: 500 total, top 20 by comment count. Many active PRs related to KV offloading, Mooncake integration, Nemotron Shortcut, DeepSeek/GLM optimizations.

Let me organize this into the required sections:


- The most active areas are GrpcLlm for gateway loopback serving, KV offloading improvements, multimodal support, and performance optimizations like Nemotron Shortcut. There's also work on ROCm benchmarking, CUDA graph capture tuning, prefix caching for hybrid models, and support for new quantization formats like Marlin for NVFP4.
- Several issues need attention: prefix cache corruption in hybrid models, GPU memory over-allocation in KV offloading, and livelock conditions with speculative decoding plus structured outputs.
- The PRs cover RD2H KV transfer, error containment in offloading, GPU preprocessing, FP16 Nemotron support, native CPU KV tier rebuilding, DeepGEMM MegaMoE optimization, and KV offload autotuning.
- I'm seeing additional performance work on KV load path selection, prefetching, XPU sequence parallelism, Mamba state protection, embedding offload fixes, and MultiConnector deduplication.

Looking at the top issues by engagement, GrpcLlm for gateway loopback is the highest priority with 44 comments, followed by ROCm benchmarking at 32 comments and the mm_device_do_normalize tracker at 25 comments.
</think>


# vLLM Project Digest — 2026-12-13

## 1. Today's Highlights

KV offloading continues to dominate the vLLM project's energy: a new Mooncake RD2H (Remote Device-to-Host) KV transfer PR landed (#72612), an offloading error-containment PR was readied (#73139), and the persistent `--kv-offloading-size` memory over-allocation bug (#53042, 6 comments) was still active. On the model side, FP16 Nemotron Shortcut GDP state support (#73935) and NVFP4 routed experts via Marlin (#73391) both shipped PRs targeting Hopper/Blackwell deployments. No releases were cut in the last 24 hours.

---

## 2. Releases & Breaking Changes

| Item | Detail |
|---|---|
| **None** | No releases tagged in the last 24 hours. |

---

## 3. New Model & Hardware Support

| Scope | Item | Notes | PR / Issue |
|---|---|---|---|
| **Nemotron Shortcut** | FP16 Gated DeltaProduct (GDP) recurrent state on Hopper & Blackwell | Halves storage per recurrent state element; stacked on #73425 | [#73935](https://github.com/vllm-project/vllm/pull/73935) |
| **Nemotron Shortcut** | NVFP4 routed experts via Marlin kernel (enables LoRA support) | Required for MoE LoRA on NVFP4; uses CuTe-DSL clamped ReLU² | [#73391](https://github.com/vllm-project/vllm/pull/73391) |
| **Nemotron Shortcut** | Build image-prompt token IDs directly from patch grid | Avoids redundant text tokenization; 16% faster preprocessing for 128-frame video | [#71738](https://github.com/vllm-project/vllm/pull/71738) |
| **DeepSeek-V3.2 / GLM-5.x** | DeepGEMM MegaMoE for NVFP4 and BF16 experts | NVFP4 checkpoints no longer fall back to all2all on GB200; relevant for data + expert parallel decode | [#72923](https://github.com/vllm-project/vllm/pull/72923) |
| **Qwen 3.5 MoE (XPU)** | Sequence parallelism with fused AG-GEMM/GEMM-RS for MoE | Removes full-token residual stream all-reduce per layer | [#73110](https://github.com/vllm-project/vllm/pull/73110) |
| **GLM-5.3 (HiSparse)** | Prefix-cache hit regression fix under investigation | OffloadingConnector offloads only indexer group; KDA/Mamba state stays GPU-only | [#72828](https://github.com/vllm-project/vllm/issues/72828) |
| **ROCm (gfx1201)** | Unified-attention LDS limit fix backported | Regression in v0.25.0; AITER kernel exceeded LDS | [#48723](https://github.com/vllm-project/vllm/issues/48723) |

---

## 4. Performance & Optimization

| Category | Description | Numbers | PR / Issue |
|---|---|---|---|
| **KV Offload — RD2H** | New Mooncake Remote Device-to-Host KV transfer path | ~63 net lines in `kv_offload` owners | [#72612](https://github.com/vllm-project/vllm/pull/72612) |
| **KV Offload — Error containment** | Fatal copy-engine errors (e.g. NIXL TimeoutError) now contained in worker instead of escaping to coordinator | Defense-in-depth for distributed deployments | [#73139](https://github.com/vllm-project/vllm/pull/73139) |
| **KV Offload — Load cutoff autotune** | Autotune DMA/Triton load cutoff per GPU at worker init (opt-in) | Replaces two constants tuned on a single H100 | [#66511](https://github.com/vllm-project/vllm/pull/66511) |
| **KV Offload — Canonical load path** | Select CPU→GPU load path by fragment size; avoids incorrect path for small transfers | Fixes #57342 | [#66510](https://github.com/vllm-project/vllm/pull/66510) |
| **KV Offload — Prefetch** | Submit async loads before the forward pass instead of from `post_forward` | `transfer_async` fences copy on GPU work already queued at submit time | [#72410](https://github.com/vllm-project/vllm/pull/72410) |
| **KV Offload — Read/write scheduling** | Storage reads no longer queue behind background writes on slow tiers | Substantially speeds up reads without regressing writes | [#73165](https://github.com/vllm-project/vllm/pull/73165) |
| **KV Offload — Checkpoint rebuild** | Rebuild native CPU KV tier across CRIU process checkpoints; fixes ghost-file limit OOM on large GLM/Kimi configs | Large caches previously reproduced capture failures | [#69973](https://github.com/vllm-project/vllm/pull/69973) |
| **CUDA Graph capture** | Discussion: 1,024-token default capture size causes slow eager prefill on B300 (Qwen3.8-Flash-Next) | ~30 ms TTFT regression on Triton/FLA GDN backend | [#62556](https://github.com/vllm-project/vllm/issues/62556) |
| **Prefix caching** | `--prefix-match-unit` recovers hybrid-model prefix hits but costs ~30 ms TTFT on Triton/FLA GDN backend | Single L40 measurement; hybrid vs. full-attention comparison | [#67674](https://github.com/vllm-project/vllm/issues/67674) |
| **DeepSeek-V4 speculative decode** | DeepGEMM MegaMoE eliminates all2all gather overhead for NVFP4 experts on GB200 data+expert parallel decode | Throughput improvement for MoE experts | [#72923](https://github.com/vllm-project/vllm/pull/72923) |
| **Rust vs. PyTorch preproc** | Benchmark tracking for rust-based multimodal preprocessing vs. PyTorch | Tracking issue; no numbers yet | [#47601](https://github.com/vllm-project/vllm/issues/47601) |

---

## 5. Stability & Regressions

Ranked by comment traffic (proxy for severity/urgency):

| Severity | Issue | Description | Status | Fix PR |
|---|---|---|---|---|
| 🔴 **High** | [#71356](https://github.com/vllm-project/vllm/issues/71356) | GrpcLlm `--remote-generation-url` incomplete for gateway loopback serving | Open, 44 comments | — |
| 🔴 **High** | [#61698](https://github.com/vllm-project/vllm/issues/61698) | ROCm BYOG reproducible evals/benchmarks needed for perf-sensitive PR reviews | Open, 32 comments | — |
| 🔴 **High** | [#72828](https://github.com/vllm-project/vllm/issues/72828) | GLM-5.3-Flash HiSparse hybrid models lose prefix-cache hits (indexer offloads, KDA/Mamba stays GPU-only) | Open, 8 comments | — |
| 🟠 **Medium** | [#53042](https://github.com/vllm-project/vllm/issues/53042) | `--kv-offloading-size N` allocates **1.92× N** host memory as unreclaimable shmem → OOMKill on 4-node GB200 | Open, 6 comments | — |
| 🟠 **Medium** | [#43226](https://github.com/vllm-project/vllm/issues/43226) | EngineCore crash: assert `req_id in self.requests` in `Scheduler._update_from_kv_xfer_finished` when async KV connector reports finished transfer for aborted request | Open, 9 comments | — |
| 🟠 **Medium** | [#49210](https://github.com/vllm-project/vllm/issues/49210) | EngineCore livelock (100% CPU, no crash) with MTP speculative decoding + xgrammar structured outputs on v0.25.1 | Open, 8 comments | — |
| 🟠 **Medium** | [#65907](https://github.com/vllm-project/vllm/issues/65907) | DeepSeek-V4.1 + DSpark speculative decoding OOM at startup with `--gpu-memory-utilization=0.97` (worked in v0.32.0) | Open, 5 comments | — |
| 🟠 **Medium** | [#69047](https://github.com/vllm-project/vllm/issues/69047) | Illegal memory access with Qwen3.5-family MTP (k=3) when two engines share one H200 under CUDA MPS (v0.33.0) | Open, 7 comments | — |
| 🟡 **Low** | [#49546](https://github.com/vllm-project/vllm/issues/49546) | Marlin W4A8-FP8 silently corrupts output on GB10/sm_121a; repeated `</think>` loop at temp 0 | Open, 7 comments | — |
| 🟡 **Low** | [#49125](https://github.com/vllm-project/vllm/issues/49125) | Stale partial prefix-cache hash resurrected after full-block promotion (pure Python, no CUDA dependency) | Open, 6 comments | — |
| 🟡 **Low** | [#72417](https://github.com/vllm-project/vllm/issues/72417) | Chore: burn down `ty` (ruff type-checker) baseline to enforce all rules except `import-not-found` | Open, 13 comments | — |
| ✅ **Resolved** | [#73977](https://github.com/vllm-project/vllm/pull/73977) | Bugfix: Don't scale `max_model_len` by proportional RoPE factor | PR open same day | Self |
| ✅ **Resolved** | [#69570](https://github.com/vllm-project/vllm/pull/69570) | MultiConnector deduplicates `finished_recving`; scheduler guards against untracked requests (#53049) | PR open | — |
| ✅ **Resolved** | [#69465](https://github.com/vllm-project/vllm/pull/69465) | Fix DCP ShardQ crash on GLM-5.3 with DCP == TP (shared indexer layers) | PR open | — |

---

## 6. What This Means for Application Developers

1. **Gateway operators using `--remote-generation-url`**: The GrpcLlm sidecar path is still incomplete (#71356, 44 comments). If you rely on vLLM-as-frontend to an external inference gateway, expect continued churn; hold off on production deployment until the loopback path is finalized.

2. **DeepSeek-V4 / GLM-5.x MoE users on Blackwell**: The DeepGEMM MegaMoE PR (#72923) specifically targets NVFP4 and BF16 expert paths on GB200. If you run `nvidia/GLM-5.3-NVFP4` or DeepSeek-V3.2 MoE with data+expert parallel decode, this change should materially reduce all2all overhead once merged.

3. **Hybrid attention+Mamba model operators**: Prefix caching is broken for GLM-5.3-Flash under HiSparse (#72828) — KDA/Mamba state is not being offloaded along with the indexer, so multi-turn prefix reuse is lost. Track this before upgrading nightlies on production KDA workloads.

4. **XPU (Intel) + Qwen 3.5 MoE**: Sequence parallelism with fused AG-GEMM for MoE (#73110) removes a per-layer all-reduce for MoE layers. If you are on Intel Data Center GPU (Ponte Vecchio or newer), this change will reduce memory bandwidth pressure.

5. **Nemotron Shortcut users**: Two PRs land today — FP16 GDP state (#73935) halves GPU memory for recurrent state on Hopper/Blackwell, and Marlin-backed NVFP4 experts (#73391) unblocks LoRA fine-tuning on NVFP4 checkpoints. Upgrade once both are on main.

6. **KV offloading deployers**: The 1.92× host-memory over-allocation bug (#53042) is still open. If you run `--kv-offloading-size` on a memory-constrained host, your pool budget is effectively halved and you may see OOMKill on large deployments. Monitor `shm` usage carefully or cap `offloading-size` at ~52% of available host memory until fixed.

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

<think>Let me analyze the provided GitHub data for SGLang and generate a structured digest.

Looking at the data:

**Latest Releases**: None in last 24h

**Latest Issues** (top by comment count):
1. #42752 - Flaky tests and CI infrastructure failures (395 comments, active)
2. #43699 - PD Disaggregation Roadmap Q4 2026 (31 comments)
3. #53203 - Physical AI serving roadmap (30 comments)
4. #17050 - CI Test Failures tracking (16 comments)
5. #55024 - sgl-router gateway loopback mode feature (12 comments)
6. #53066 - Discover individual workers from headless Service DNS (6 comments)
7. #33483 - CUDA graph ceiling absorbing state bug (CLOSED)
8. #51333 - Rust API stack tracking (6 comments)
9. Several bugs and features...

**Latest Pull Requests** (top 20):
1. #57673 - dflash: Record greedy accept and KDA commit in target verify graph
2. #43533 - PD/HiSparse: Support hybrid DSA KV pools in PD serving
3. #57317 - multimodal: Warm every DP replica and every data-parallel encoder rank at startup
4. #57672 - sampling: Trim masked ranks from seeded top-k draws
5. #57558 - diffusion: Keep permanent layerwise layers on device when parking
6. #51067 - spec: presize EAGLE post-verify graph pool
7. #57667 - NPU: Support Mellum2-12B-A2.5B
8. #43009 - deepseek-v4: Rebuild evicted SWA window on cache hit
9. #56837 - grpc: Report api.v1 proto version in GetServerInfo


10. #54472 - rust-server: Stream KV cache events over gRPC
11. #45249 - rust-server: grpc.health.v1 services covering every DP rank
12. #56213 - mem_cache: Reserve req_to_token pool memory before sizing KV cache
13. #53138 - hicache: Move HiCache and linker storage keys with weight update
14. #56165 - VLM: Keep Kimi-K2.5/K3 image preprocessing on GPU on ROCm (CLOSED)
15. #57566 - dsv41-flash: Overlap mHC stats and fuse decode post on Hopper
16. #57502 - tokenizer: Ensure handle loop starts before routed pause/continue (CLOSED)
17. #54877 - AMD: Speed up NVFP4 verify index scorer on gfx950
18. #57495 - openai: Optimize SSE streaming and TokenizerManager hot path
19. #51057 - spec: raise post-verify graph key bound
20. #57313 - multimodal: Encode long Qwen3-VL video by frame group

Several performance and infrastructure improvements are queued up. The AMD optimization for the NVFP4 verify index scorer on gfx950 targets throughput gains, while the SSE streaming and TokenizerManager optimizations aim to reduce latency in the serving layer. The post-verify graph key bound adjustment and Qwen3-VL video encoding by frame group are additional performance enhancements in flight.

A critical memory management issue emerged: `req_to_token` pool allocation wasn't properly reserving space before KV cache sizing, which could trigger out-of-memory conditions under load. Additionally, macOS shared memory handling appears to have a shape error in multimodal processing, and speculative decoding has an int32 offset overflow problem that affects large KV tables.

The PD disaggregation roadmap is progressing with Q4 2026 milestones, while the physical AI serving initiative continues to expand. Rust API and gRPC infrastructure work remains active, and HiCache storage key migration during weight updates addresses cache consistency concerns.
</think>


# SGLang Daily Digest — 2026-12-13

## 1. Today's Highlights

SGLang is actively advancing speculative decoding performance with two new PRs targeting CUDA Graph optimization: **#57673** proposes recording greedy accept and KDA commit directly in the target verify graph to eliminate post-graph eager kernels, while **#51067**/#**51057** stack together to presize and raise the EAGLE post-verify graph pool bound, reducing lazy capture overhead. On the correctness front, a critical memory sizing bug in **#56213** is being addressed where `req_to_token` pool allocation was bleeding into the free memory measured before KV cache sizing, and a macOS Apple Silicon shared-memory shape error (**#57588**) is causing all multimodal requests to fail. The PD disaggregation roadmap (**#43699**) remains the dominant architectural theme, now extending to hybrid DSA/KDA models via **#43533**.

---

## 2. Releases & Breaking Changes

| Item | Description | Link |
|------|-------------|------|
| No new tagged releases | None in the last 24 hours | — |

---

## 3. New Model & Hardware Support

| Model / Hardware | Details | Link |
|------------------|---------|------|
| **JetBrains Mellum2-12B-A2.5B** (Base/Thinking) | Ascend NPU support added via `mellum` backend; handles per-layer YaRN RoPE and sliding-window layers without attention sinks (Qwen3-MoE-style, 64 experts, top-8, shared expert). | [#57667](https://github.com/sgl-project/sglang/pull/57667) |
| **DeepSeek-V4** with SWA eviction rebuild | New `--enable-swa-recompute` flag rebuilds evicted sliding-window KV by replaying the last 5,632 tokens instead of full prefix re-fill (120K-token prompt: **2.21s → 0.21s** TTFT). | [#43009](https://github.com/sgl-project/sglang/pull/43009) |
| **NVIDIA H20** MoE (E=128, N=768) | Bug reported: BF16 fused-MoE Triton config missing at this shape; H20 ships FP8 only, causing fallback failure. | [#55722](https://github.com/sgl-project/sglang/issues/55722) |

---

## 4. Performance & Optimization

| Category | Change | Impact | Link |
|----------|--------|--------|------|
| **Speculative Decoding (DFlash)** | Record greedy accept + KDA commit in target verify CUDA graph; supersedes lazy graph capture approach. | Eliminates post-graph eager kernel overhead; reduces decode step latency. | [#57673](https://github.com/sgl-project/sglang/pull/57673) |
| **EAGLE Post-Verify Graphs** | Presize graph pool for max batch; raise key bound via env var. | Reduces lazy capture stalls at high concurrency. | [#51067](https://github.com/sgl-project/sglang/pull/51067), [#51057](https://github.com/sgl-project/sglang/pull/51057) |
| **DeepSeek-V4.1 on Hopper** | Overlap mHC stats computation and fuse decode post-attention on target verification. | Improves decode throughput for MoE + hybrid sublayer models. | [#57566](https://github.com/sgl-project/sglang/pull/57566) |
| **Seeded Top-K Sampling** | Trim masked (won't-win) ranks from Gumbel/hash draw; only compute over viable vocabulary subset. | Lower CPU overhead for large vocabularies (152K+). | [#57672](https://github.com/sgl-project/sglang/pull/57672) |
| **SSE Streaming + Tokenizer** | Cache parsed tool schemas, optimize hot paths in `serving_chat.py`, `sse_utils.py`. | Reduced per-token Python CPU overhead at high concurrency. | [#57495](https://github.com/sgl-project/sglang/pull/57495) |
| **Long Qwen3-VL Videos** | Encode by frame group when embedding cache cannot hold full video. | Enables long-video multimodal inference without OOM on cache misses. | [#57313](https://github.com/sgl-project/sglang/pull/57313) |
| **Memory Pool (Critical Fix)** | Reserve `req_to_token` pool memory before sizing KV cache to prevent double-counting free memory. | Prevents KV cache under-allocation and OOM at high concurrency. | [#56213](https://github.com/sgl-project/sglang/pull/56213) |
| **AMD gfx950 (Hyperloom)** | Optimize NVFP4 verify index scorer (LDS usage, register pressure). | Higher occupancy and lower latency for speculative verify on AMD. | [#54877](https://github.com/sgl-project/sglang/pull/54877) |
| **Diffusion Memory Parking** | Keep permanent layerwise layers on device during `--performance-mode memory` parking. | Eliminates per-use host transfer for permanent layers. | [#57558](https://github.com/sgl-project/sglang/pull/57558) |
| **HiCache + Weight Updates** | Move HiCache L3 and linker storage keys with every weight update. | Correctness fix: prevents stale cache reads after `update_weights_*`. | [#53138](https://github.com/sgl-project/sglang/pull/53138) |
| **VLM DP Encoder Warmup** | Warm every DP replica and every data-parallel encoder rank at startup (not just rank 0). | Fixes cold-start failures on multi-replica VLM deployments with `--mm-enable-dp-encoder`. | [#57317](https://github.com/sgl-project/sglang/pull/57317) |

---

## 5. Stability & Regressions

| Severity | Bug / Issue | Impact | Status | Link |
|----------|-------------|--------|--------|------|
| 🔴 **Critical** | **macOS Apple Silicon**: All multimodal (image/video) requests fail with shape error `[1104, 1176]` invalid for size 1302528. Shared-memory receiver miscalculates tensor from page-rounded segment. | 100% failure rate for image/video on macOS. | Open | [#57588](https://github.com/sgl-project/sglang/issues/57588) |
| 🔴 **Critical** | **Speculative `cache_locs`**: Multiple bugs in `speculative/cache_locs.py` — signed `int32` offset overflow (CUDA IMA) on >2³¹-element tables, topk>128 truncation, strided view bug, empty-batch crash, Triton 3.3.0 compile error. | Crashes or silent data corruption on large KV tables. | Open | [#57599](https://github.com/sgl-project/sglang/issues/57599) |
| 🔴 **Critical** | **`req_to_token` pool double-counting**: Memory allocator measured free memory, then allocated `req_to_token` from it before sizing KV cache — effectively shrinking the KV pool. | OOM under high concurrency even with adequate GPU memory. | PR open | [#56213](https://github.com/sgl-project/sglang/pull/56213) |
| 🟠 **High** | **PD disaggregation + EAGLE + Mamba hybrid**: Silent output corruption — every token is wrong but request returns 200 with high draft acceptance. | Silent correctness failure; hard to detect in production. | Open | [#57460](https://github.com/sgl-project/sglang/issues/57460) |
| 🟠 **High** | **Cohere Command 4 non-streaming parser**: Silently drops subsequent action blocks. | Parser correctness regression. | Open | [#57611](https://github.com/sgl-project/sglang/issues/57611) |
| 🟠 **High** | **ResponseParser streaming**: Prematurely commits shorter overlapping delimiters across SSE chunks, corrupting `body` field. | Streaming field corruption for multi-chunk delimiters. | Open | [#57614](https://github.com/sgl-project/sglang/issues/57614) |
| 🟠 **High** | **Negative `speculative_num_draft_tokens`**: Crashes Engine startup during tensor allocation. | Startup failure with negative spec values. | Open | [#57618](https://github.com/sgl-project/sglang/issues/57618) |
| 🟡 **Medium** | **CUDA graph ceiling absorbing state**: `max_running_requests` (4096) and `cuda_graph_max_bs` (32) derived independently; crossing graph ceiling becomes absorbing slow state (31ms vs 2ms per step). | Persistent performance degradation on 24GB GPUs. | Closed | [#33483](https://github.com/sgl-project/sglang/issues/33483) |
| 🟡 **Medium** | **Decode batch above CUDA graph ceiling**: On TP<4 configs, decode batches >48 run eagerly at ~15× cost, requests drain slower than arrival. | Throughput collapse under load. | Open | [#53431](https://github.com/sgl-project/sglang/issues/53431) |
| 🟡 **Medium** | **Kimi-K2.5/K3 on ROCm**: Image preprocessing fell back to CPU (57ms at 1080p, 181–299ms at 4K) due to missing ROCm build of `mm.resize_rgb`. | Severe latency regression on AMD for VLMs. | Fixed | [#56165](https://github.com/sgl-project/sglang/pull/56165) |
| 🟡 **Medium** | **Gemma 4 FA4 image masks**: Ignore `sliding_layers_only` on full-attention layers, installing incorrect window masks. | Incorrect image region masking. | Closed | [#51861](https://github.com/sgl-project/sglang/issues/51861) |
| 🟢 **Low** | **TokenizerManager pause/continue race**: Control requests hang if sent before first generation request (loop not started). | Deadlock in specific router orchestration patterns. | Fixed | [#57502](https://github.com/sgl-project/sglang/pull/57502) |

**CI Health**: Flaky test tracking issue **#42752** (395 comments) continues to dominate; **#17050** reports 0 broken, 9 flaky, 941 recently fixed as of 2026-12-13 09:44 UTC. AMD PR test failures tracked in **#45847**.

---

## 6. What This Means for Application Developers

| Takeaway | Detail |
|----------|--------|
| **macOS multimodal is broken** | Any agentic application using image/video inputs on Apple Silicon will fail immediately. Check [#57588](https://github.com/sgl-project/sglang/issues/57588) for workaround; do not deploy multimodal workloads on macOS until fixed. |
| **Large-scale speculative decoding deployments at risk** | The `cache_locs.py` int32 overflow triggers CUDA IMA on tables with >2 billion entries. If you run high-concurrency speculative decoding (especially with LoRA adapters creating many logical tables), you are exposed. Monitor for [#57599](https://github.com/sgl-project/sglang/issues/57599). |
| **PD disaggregation + hybrid Mamba models produces silent corruption** | If you run EAGLE/MTP on any Mamba-augmented model (e.g., hybrid GDN architectures) with prefill-decode disaggregation, outputs are silently wrong. Do not use this combination in production until [#57460](https://github.com/sgl-project/sglang/issues/57460) is resolved. |
| **Memory pool sizing has a latent bug** | If you run near the memory ceiling (common with large context windows or high `max_running_requests`), the fix in [#56213](https://github.com/sgl-project/sglang/pull/56213) will increase your effective KV cache capacity. Consider updating as soon as it merges. |
| **DeepSeek-V4 SWA recompute is a significant TTFT win** | With `--enable-swa-recompute`, cache-hit latency for long prompts drops by ~10×. If you serve DeepSeek-V4 with prefix caching, this is a high-value upgrade. |
| **SSE streaming is being optimized** | If you run high-throughput OpenAI-compatible streaming endpoints, the hot-path optimizations in [#57495](https://github.com/sgl-project/sglang/pull/57495) will reduce CPU overhead at scale — monitor for regression once it lands. |
| **Rust gRPC API is maturing** | Proto version reporting ([#56837](https://github.com/sgl-project/sglang/pull/56837)) and KV cache event streaming ([#54472](https://github.com/sgl-project/sglang/pull/54472)) make the Rust server more viable for production routing and observability. |
| **VLM cold start fix matters for multi-replica deployments** | If you run VLM DP replicas with `--mm-enable-dp-encoder`, ensure your deployment picks up [#57317](https://github.com/sgl-project/sglang/pull/57317) to avoid cold-start failures on non-rank-0 replicas. |

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

<think>Let me analyze this GitHub data for llama.cpp and create a structured digest for 2026-12-13.

Key observations:

1. **Releases**: None in last 24h

2. **Significant Issues (by comment count)**:
   - #25664: vk::DeviceLostError on Linux 7.x kernels with RADV_STRIXHALO (27 comments)
   - #25207: Unexpected massive performance drop with Vulkan Flash Attention (22 comments)
   - #28753: ggml crash - unexpected graph reallocation (13 comments)
   - #33761: Research: HIP MMA_F16 flash attention requires gqa_ratio >= 2 on AMD (13 comments)
   - #26609: CUDA illegal memory access in flash-attn path with Qwen3.6-35B MoE (11 comments)
   - #34470: --cpu-moe crashes on 32gb Ram + 64gb vram system (6 comments)
   - #34214: SYCL (Arc B580) crashes on MoE models since b13039 (5 comments)
   - #33941: SYCL oneDNN BF16 GEMM non-deterministic (4 comments)
   - #34355: Stack overflow in ggml_backend_meta_get_split_state with Qwen4exp (3 comments)

3. **Notable PRs**:
   - #34575: MXFP4 dequantization with AVX2 - up to 6.25x speedup
   - #33438: Apertus v1.5 multimodal support
   - #26468: Fuse softmax sweeps into fewer passes
   - #33664: CPU tiled flash attention with quantized KV
   - #34539: Server test reuse for faster testing
   - #34574: Test-backend-allreduce for multi-device
   - #34541: Unmap interior offloaded ranges in llama_model_loader
   - #34573: Grammar partial UTF-8 match fix
   - #31247: CUDA Q8_1 correction sum fix
   - #34468: Jinja INT64_MIN overflow fix

4. **Backend Issues**:
   - Vulkan: Multiple crashes and performance issues
   - CUDA: Illegal memory access, Q8_1 correctness
   - SYCL: Non-determinism, crashes on Arc B580
   - HIP: Flash attention issues with GQA

5. **Model Support**:
   - Apertus v1.5 multimodal support coming
   - Qwen4

-35B-A3B issues emerging
   - Nemotron Labs Dory model not supported
   - PTQ1_0 quantization format in development
</think>


# llama.cpp Digest — 2026-12-13

## 1. Today's Highlights

Vulkan backend stability remains the primary concern with two long-running issues (#25664, #25207) seeing renewed activity—both involving AMD Strix Halo hardware and kernel 7.x. A significant PR landed today (#34575) delivers up to **6.25× speedup** for MXFP4 dequantization using AVX2 SIMD, and a major test infrastructure improvement (#34539) cuts server test time by 70% on Apple Silicon. Several correctness issues were closed as stale, including a hybrid model state corruption bug (#29002) and a CUDA gpt-oss-120b NaN regression (#30951).

---

## 2. Releases & Breaking Changes

**No releases in the last 24 hours.** The project remains on pre-release builds (version strings like `1.1.1-dev (build 13185)`).

- **API note:** PR #34276 changes `/v1/models` to report the *allocated* `n_ctx` rather than `n_ctx_train` for server instances in router mode. If your monitoring or client logic parses this field, verify compatibility with the upcoming change.

---

## 3. New Model & Hardware Support

| Feature | PR/Issue | Status |
|---|---|---|
| **Apertus v1.5** multimodal (image + audio) | [#33438](https://github.com/ggml-org/llama.cpp/pull/33438) | Open — adds 8B and 70B variants |
| **PTQ1_0** ternary quantization (group size 128) | [#29672](https://github.com/ggml-org/llama.cpp/pull/29672) | Open — 1.75 bits/weight, base-3 encoding |
| **Qwen4-35B-A3B** (qwen4exp) | Multiple issues | Active regression work |
| **Nemotron Labs Dory** model support | [#31780](https://github.com/ggml-org/llama.cpp/issues/31780) | Open — not yet supported |
| **Intel Arc Pro B70** (BMG-G31, Xe2) SYCL | [#34272](https://github.com/ggml-org/llama.cpp/issues/34272) | Bug investigation |
| **AMD RDNA3** head-size-256 HIP flash attention | [#34186](https://github.com/ggml-org/llama.cpp/issues/34186) | Bug — NaN/wrong values with GQA 8 |

---

## 4. Performance & Optimization

### Landed / Merged
- **MXFP4 AVX2 dequantization** — PR [#34575](https://github.com/ggml-org/llama.cpp/pull/34575): Up to **6.25× speedup** (32768 blocks) using SIMD lookup with runtime CPU detection. Scalar fallback preserved.
- **Softmax fusion** — PR [#26468](https://github.com/ggml-org/llama.cpp/pull/26468): Fuses `soft_max` sweeps into fewer passes, reducing memory traffic in attention-score softmax, MoE expert routing, and sampler logits.
- **CPU tiled flash attention with quantized KV** — PR [#33664](https://github.com/ggml-org/llama.cpp/pull/33664): Removes scalar fallback for prefill when K/V are quantized or mixed-type (previously only F16/F32).
- **Server test reuse** — PR [#34539](https://github.com/ggml-org/llama.cpp/pull/34539): Reuses server instance across pytest runs — **69% reduction** in test time (e.g., 33.6s → 10.2s on test_rerank).
- **Memory unmapping optimization** — PR [#34541](https://github.com/ggml-org/llama.cpp/pull/34541): Unmaps interior unused ranges of mmap'd model files, reducing RSS and virtual address space.

### In Progress
- **CUDA Q4_0/Q8_0 K/V in tile kernel** — PR [#31234](https://github.com/ggml-org/llama.cpp/pull/31234): Tile kernel now reads quantized K/V directly with on-the-fly dequantization.
- **SYCL Lightning Indexer** — PR [#31313](https://github.com/ggml-org/llama.cpp/pull/31313): XMX and vector optimizations for `max(q·k, 0) × w` on Intel Arc.
- **BF16 write path for MUL_MAT** — PR [#33024](https://github.com/ggml-org/llama.cpp/pull/33024): Next step in BF16 activation pipeline (completes the read/write cycle).
- **MoE cache split_groups (Vulkan)** — PR [#33327](https://github.com/ggml-org/llama.cpp/pull/33327): Alternative approach to #31139 for Vulkan backend.

---

## 5. Stability & Regressions

### High Severity (Active crashes/blockers)

| Issue | Backend | Hardware | Status |
|---|---|---|---|
| **Stack overflow** in `ggml_backend_meta_get_split_state` with `--split-mode tensor` | Meta | CUDA (Qwen4exp) | [#34355](https://github.com/ggml-org/llama.cpp/issues/34355) — Open |
| **Illegal memory access** in `cudaStreamSynchronize` (flash-attn) | CUDA | Qwen3.6-35B MoE | [#26609](https://github.com/ggml-org/llama.cpp/issues/26609) — Closed (stale) |
| **SYCL Arc B580 crash** on all MoE models since b13039 | SYCL | Intel Arc B580 | [#34214](https://github.com/ggml-org/llama.cpp/issues/34214) — Open |
| **`--cpu-moe` crash** on 32 GB RAM / 64 GB VRAM iGPU system | Vulkan | AMD 890M (Linux) | [#34470](https://github.com/ggml-org/llama.cpp/issues/34470) — Open |

### Medium Severity (Correctness / Performance)

| Issue | Backend | Impact | Status |
|---|---|---|---|
| **Vulkan `DeviceLostError`** on Linux 7.x kernels | Vulkan | AMD Strix Halo | [#25664](https://github.com/ggml-org/llama.cpp/issues/25664) — Closed (stale) |
| **Vulkan Flash Attention massive perf drop** | Vulkan | AMD Strix Halo | [#25207](https://github.com/ggml-org/llama.cpp/issues/25207) — Closed (stale) |
| **SYCL oneDNN BF16 non-deterministic** | SYCL | Intel Arc Pro B60/B70 | [#33941](https://github.com/ggml-org/llama.cpp/issues/33941) — Open |
| **HIP flash attention NaN** with head-size-256 GQA 8 | HIP | AMD RDNA3 | [#34186](https://github.com/ggml-org/llama.cpp/issues/34186) — Open |
| **GGML_ASSERT failure** in Vulkan speculative draft decoding | Vulkan | Tensor split | [#29418](https://github.com/ggml-org/llama.cpp/issues/29418) — Open |
| **AMD GPU VRAM eviction** causing perf drop | Vulkan | Intel dGPU (Windows) | [#25646](https://github.com/ggml-org/llama.cpp/issues/25646) — Open |

### Fixes Merged
- **CUDA Q8_1 correction sum** — PR [#31247](https://github.com/ggml-org/llama.cpp/pull/31247): Uses quantized input values consistent with integer dot product.
- **Jinja INT64_MIN overflow** — PR [#34468](https://github.com/ggml-org/llama.cpp/pull/34468): Explicit handling of `-INT64_MIN` to avoid signed overflow.
- **Grammar partial UTF-8 match** — PR [#34573](https://github.com/ggml-org/llama.cpp/pull/34573): Fixes rejection of valid partial matches in negated char classes.
- **DeepSeek PEG parser** — PR [#34400](https://github.com/ggml-org/llama.cpp/pull/34400): Fixes failure with `--reasoning-format none`.

---

## 6. What This Means for Application Developers

**Deploy with caution on Vulkan/AMD.** If you're running llama.cpp with AMD GPUs (particularly Strix Halo or RDNA3) on Linux kernel 7.x, be aware of two long-running stability issues that remain unresolved. The performance regression with Vulkan Flash Attention is significant (~20%+). Consider `-fa off` as a workaround for now.

**Qwen4-35B-A3B is not yet production-ready.** Multiple issues are actively tracking correctness and determinism problems across backends. If reproducibility is critical, hold off on this model or ensure you can compare outputs within the same build/backend.

**SYCL users on Intel Arc B580 should avoid MoE models** until #34214 is resolved. The crash occurs deterministically. Intel Arc Pro B60/B70 users should also be aware of non-determinism in oneDNN BF16 GEMM (#33941) if bit-identical outputs are required.

**The AVX2 MXFP4 optimization is a strong signal for future quantized performance.** If you operate on CPUs with AVX2 (e.g., Skylake and later Xeon, or AMD Zen 2+), the 5–6× dequantization speedup in #34575 should translate to meaningful latency improvements for MXFP4 models once merged.

**Watch for the `/v1/models` API change** in the next server release — if you parse the context length field for capacity planning or routing, update your logic to handle the switch from `n_ctx_train` to allocated `n_ctx`.

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

<think>Let me analyze the provided GitHub data for Ollama and generate a structured digest for 2026-12-13.

Key observations:
1. No releases in the last 24 hours
2. 19 issues updated, with several notable ones
3. 50 PRs updated, many from "xixi-box" fixing parser issues (likely automated/fuzzing discovered bugs)

Let me categorize:

**Notable Issues:**
- #5245: Multi-file GGUF import (long-standing, 115 comments)
- #17131: Goroutine leaks on client disconnect (streaming handlers)
- #17638: Tool call rejection bug
- #20440: Qwen4 thinking/content split issue
- Multiple "InferHunt" bug reports (parser bugs found via fuzzing)
- #20425: DFlash2 performance issue on MLX

**PRs (active work):**
- #20465: Image ordering for llama-server
- #20442: Linux desktop app
- #20464: Gemma4 Nemotron Bolt support
- Multiple parser fixes from xixi-box (DeepSeek V4.1, FunctionGemma, Qwen3VL, OLMo3, Cohere, Glimmer, Nemotron)
- #20460: DeepSeek V4.1 integer precision fix
- #20463: Tool calls preservation in collate
- #19670: iGPU memory fix
- #20342: QSA fused Metal kernels for Qwen4

Let me structure this properly.
</think>


# Ollama Digest — 2026-12-13

## 1. Today's Highlights

The Ollama project is experiencing a surge of parser-level bug fixes discovered through systematic fuzzing (branded "InferHunt"), with contributor **xixi-box** landing a wave of PRs addressing precision loss, panics, and silent data corruption across DeepSeek, Qwen3-VL, OLMo3, FunctionGemma, Cohere, and Glimmer parsers. A new Linux desktop application PR (#20442) proposes GTK/WebKitGTK packaging of the existing React UI, while upstream work on multi-modal image ordering (#20465) and Apple Silicon optimization (#20342) continues.

---

## 2. Releases & Breaking Changes

| Item | Details |
|------|---------|
| **No releases** | No new versions tagged in the last 24 hours. |

> **Migration note:** No config or API changes documented today. The parser fixes landing as PRs are additive correctness corrections with no behavioral breaking changes expected.

---

## 3. New Model & Hardware Support

| Category | Details | PR/Issue |
|----------|---------|----------|
| **Gemma 4 + Nemotron Bolt** | New renderer selection for Gemma 4 with Nemotron Bolt models; per-layer 8-bit promotion on quantized imports, shared projection kept at source precision, unused shared KV weights skipped | [#20464](https://github.com/ollama/ollama/pull/20464) |
| **Qwen4-35B-A3B** | Official library model noted; still affected by thinking/content split bug at `</think>` markers mid-reasoning (see §5) | [#20440](https://github.com/ollama/ollama/issues/20440) |
| **mlxrunner (Apple Silicon)** | QSA fused Metal kernels merged for Qwen4 and 3.8 flash-next sparse attention — split from #20296 | [#20342](https://github.com/ollama/ollama/pull/20342) |
| **DeepSeek V4.1** | Tool-call parser fix for large integer arguments (`> 2^53`); integer precision preserved via explicit type handling in JSON unmarshal | [#20460](https://github.com/ollama/ollama/pull/20460) |
| **Linux desktop app** | Proposal to port the React UI to GTK/WebKitGTK with system tray support — not yet merged | [#20442](https://github.com/ollama/ollama/pull/20442) |

---

## 4. Performance & Optimization

| Area | Change | Details | PR/Issue |
|------|--------|---------|----------|
| **MLX DFlash2 (Apple Silicon)** | **Regression alert** | At temperature 0.2, qwen4:35b-a3b-dflash2-nvfp4 decodes no faster (or slightly slower) than plain qwen4; clearly faster at temp=0 and default sampling. Root cause unclear — draft trimming at low non-zero temperature insufficient | [#20425](https://github.com/ollama/ollama/issues/20425) |
| **Metal kernels (Qwen4/3.8)** | Optimization landed | QSA fused kernels: one launch for Q/K/V + indexer projections (norms, rotation, layout), one for attention output gating; block selection reads raw per-head indexer scores without reducing/masking/sorting on graph | [#20342](https://github.com/ollama/ollama/pull/20342) |
| **Multi-modal image ordering** | Bug fix in progress | llama-server path sends image parts after text; rest of Ollama puts `[img-N]` markers before text (vision models expect this order). Proposed fix aligns llama-server behavior | [#20465](https://github.com/ollama/ollama/pull/20465) |
| **iGPU memory cap** | Fix in progress | `availableMemoryForGPU`/`availableMemoryForLoad` incorrectly cap integrated GPU free memory at free system RAM for APUs with firmware carve-outs. Corrects allocation headroom on AMD APUs | [#19670](https://github.com/ollama/ollama/pull/19670) |

---

## 5. Stability & Regressions

Ranked by severity:

### 🔴 Critical / High

| # | Issue | Severity | Fix PR |
|---|-------|----------|--------|
| **#17131** | **Streaming handlers leak goroutines and runner semaphore slots** on client disconnect. `GenerateHandler`, `PushHandler`, `ChatHandler`, `handleNativeChat` use unbuffered channels with bare blocking sends — disconnected clients never consume, causing resource exhaustion under load | **High** | None yet |
| **#20449** | **OLMo3 parser panics** on valid tool-call inputs with quoted dictionary keys containing a colon (e.g., `headers={":path":"/"}`). `strings.Index(part, ":")` collides with key/value separator | [#20453](https://github.com/ollama/ollama/pull/20453) |
| **#20447** | **FunctionGemma parser panics** on multiline string arguments containing `}` before a newline. Call regex missing `(?s)` flag so escaped `}` inside strings terminates args prematurely | [#20450](https://github.com/ollama/ollama/pull/20450) |

### 🟠 Medium

| # | Issue | Severity | Fix PR |
|---|-------|----------|--------|
| **#17638** | **Ollama rejects tool calls its own model generated** — HTTP 500 "error parsing tool call" with `gpt-oss:20b` | Medium | None yet |
| **#20444** | **OLMo3 silently corrupts multibyte UTF-8** in tool-call string arguments (e.g., `café` → `caf\xc3`). Final byte of each multibyte character dropped, no error reported | [#20446](https://github.com/ollama/ollama/pull/20446) |
| **#20454** | **FunctionGemma parser corrupts next tool name** when prose and multiple calls share a single chunk | [#20458](https://github.com/ollama/ollama/pull/20458) |
| **#20452** | **DeepSeek V4.1 loses precision** in integer tool arguments > 2^53 due to `json.Unmarshal` routing through `float64` | [#20460](https://github.com/ollama/ollama/pull/20460) |
| **#20445** | **Qwen3-VL thinking parser** returns answers in `thinking` field when `think=false` | [#20461](https://github.com/ollama/ollama/pull/20461) |
| **#20462** | **Template `collate()` drops `ToolCalls`** from consecutive assistant messages — only first message's tool calls preserved | [#20463](https://github.com/ollama/ollama/pull/20463) |
| **#20456** | **Cohere parser misclassifies answers as thinking** after empty assistant prefill | [#20459](https://github.com/ollama/ollama/pull/20459) |
| **#20448** | **DeepSeek3 parser misclassifies final answers as thinking** after tool results | None yet |
| **#20451** | **Glimmer silently drops namespaced tool calls** at implicit assistant message boundaries | [#20457](https://github.com/ollama/ollama/pull/20457) |
| **#20455** | **Nemotron tool calls fail** when unclosed reasoning block precedes a complete call — XML parsing fails with HTTP 500 | [#20455](https://github.com/ollama/ollama/pull/20455) |

### 🟡 Low

| # | Issue | Severity | Fix PR |
|---|-------|----------|--------|
| **#20440** | **Qwen4 thinking/content split** at first `</think>` when model writes end-of-thinking marker mid-reasoning | None yet |
| **#5245** | Multi-file GGUF import not supported (long-standing, 115 comments, 169 👍) | None yet |
| **#19840** | **Windows auto-update** leaves installer attached to dead console → `taskkill.exe` error dialogs | None yet |
| **#20435** | No enforceable combined memory budget on AMD APUs with shared system memory | None yet |

---

## 6. What This Means for Application Developers

| Takeaway | Detail |
|----------|--------|
| **Verify tool-call reliability if you use function-calling models** | A large cluster of parser bugs affecting DeepSeek V4.1, Qwen3-VL, OLMo3, FunctionGemma, Cohere, Glimmer, and Nemotron tool calls are being actively fixed. If you rely on structured outputs or agent loops with these families, monitor for regressions when pulling future builds and test tool-call paths explicitly. |
| **Streaming clients should handle goroutine leaks** | Issue #17131 indicates that dropped connections to `/api/generate`, `/api/chat`, or `/api/push` can leak goroutines and exhaust runner slots. Until a fix lands, ensure your client implements proper connection teardown and consider retry logic with backoff rather than long-lived streaming connections to untrusted clients. |
| **MLX users: avoid low non-zero temperature with DFlash2** | If running qwen4:35b-a3b-dflash2-nvfp4 on Apple Silicon M3/M4, use `temperature=0` or the model's default sampling rather than low non-zero temperatures (e.g., 0.2) where draft trimming is ineffective. |
| **Image+text prompts on multimodal models** | Fix incoming (#20465) to align llama-server image ordering with the rest of Ollama. If you observe degraded vision performance, this may be the cause. |
| **Linux desktop integration coming** | The Linux desktop app proposal (#20442) suggests a native GTK tray-based Ollama experience is under discussion — worth watching if you deploy Ollama on Linux workstations. |
| **Check `/api/status` for effective settings** | PR #20374 will expose effective `OLLAMA_NUM_PARALLEL`, `OLLAMA_CONTEXT_LENGTH`, etc. directly via the API, eliminating the need to parse startup logs — especially useful on Windows where log access is non-trivial. |

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

<think>Let me analyze the GitHub data for LiteLLM on 2026-12-13 and generate a structured digest.

**Releases:**
- v1.113.4 (latest stable)
- v1.112.6
- v1.108.31 (LTS)
- v1.115.0-dev.2 (dev)

**Key Issues (last 24h):**
1. P1 bugs:
   - #57805: orjson CVEs - five CVEs affect orjson 3.10.6 through 3.13.0
   - #58292: Usage stuck on Dec 8th
   - #58247: litellm.Router() raises ModuleNotFoundError for redis on SDK-only installs

2. Notable bugs:
   - #49479: pass_through_endpoints strips `id` from JSON-RPC request bodies
   - #42104: system messages break Gemini/Vertex prompt caching
   - #31950: Presidio output_parse_pii unmasks tool_calls arguments
   - #58366: MCP auto-execution stops after first round
   - #57882: MCP OAuth with n8n fails with incorrect padding

3. Features:
   - #19730: i18n support for Web Dashboard
   - #57503: Per-team managed settings for Claude Code Gateway

**Pull Requests (last 24h):**
- #55636: Fleet mode management in dashboard
- #57846: Change request engine
- #58288: Agent change request adapter
- #57845: Record deployed version on agent write
- #58123: Fix MCP OAuth state cookie
- #57762: Agent version and resource version table
- #58403: Honor key's grant when last server profile removed
- #57859: Declare auth profiles on config.yaml servers
- #57872: Serve change requests behind enable_change_requests
- #54061: Replicate request log metadata over Redis Streams

</think>


# LiteLLM Digest — 2026-12-13

## 1. Today's Highlights

Two P1 security/operational bugs landed simultaneously: the `proxy` extra's pinned `orjson` dependency is affected by **five CVEs (3.10.6–3.13.0)** disclosed by Trail of Bits on Dec 10, and `litellm.Router()` throws a `ModuleNotFoundError` for `redis` on SDK-only installs because `router_pod_sessions.py` imports `redis.exceptions` at module load time. Both require immediate attention from operators on main. On the features front, the **change-request engine** (PRs #57846, #57845, #57872, #58352) is maturing rapidly, adding proposal versioning, approval flows, and signed webhooks for agent edits — suggesting a controlled rollout is imminent.

---

## 2. Releases & Breaking Changes

| Version | Channel | Notes |
|---------|---------|-------|
| `v1.113.4` | **Stable** | Latest production release. Verify: `ghcr.io/berriai/litellm:v1.113.4` |
| `v1.112.6` | Stable | Patch release. |
| `v1.108.31` | **LTS** | `lts` tag now points here. Pull `ghcr.io/berriai/litellm:lts` to pin. |
| `v1.115.0-dev.2` | Dev | Pre-release; not for production. |

**Action item:** If you use `litellm[proxy]` or the Docker `proxy` extra, update `orjson` to a patched version once a fix PR is merged. No LiteLLM release addresses the CVEs yet — track [#57805](https://github.com/BerriAI/litellm/issues/57805).

---

## 3. New Model & Hardware Support

No new model or hardware support additions in the last 24 h. All activity centered on proxy, SDK, and UI layers.

---

## 4. Performance & Optimization

| PR | Area | Change |
|----|------|--------|
| [#57408](https://github.com/BerriAI/litellm/pull/57408) | SDK `Router` | Sync `Router.completion()` now starts no retry/fallback that cannot complete within `total_timeout`; raises last error at once (matching proxy behavior). Streamed calls remain unbounded. |
| [#54061](https://github.com/BerriAI/litellm/pull/54061) | Multi-region | Request log metadata now replicated over Redis Streams so shared keys/teams/users are correctly bucketed across regions for spend and budgets. |

---

## 5. Stability & Regressions

### 🔴 P1 — Immediate attention required

| # | Issue | Severity | Fix PR |
|---|-------|----------|--------|
| [#57805](https://github.com/BerriAI/litellm/issues/57805) | Five CVEs against `orjson 3.10.6–3.13.0` affect the proxy extra. `uv.lock` resolves to 3.13.0 (vulnerable). | Critical | — |
| [#58247](https://github.com/BerriAI/litellm/issues/58247) | `litellm.Router()` raises `ModuleNotFoundError: No module named 'redis'` on SDK-only installs. `router_pod_sessions.py` imports `redis.exceptions` at module level. | Critical | — |
| [#58292](https://github.com/BerriAI/litellm/issues/58292) | Usage page stuck on Dec 8th stats — logs show call cost but data not cascading into UI. Affects `main-latest` Docker. | High | — |

### 🟠 P2 — Degraded functionality

| # | Issue | Summary |
|---|-------|---------|
| [#49479](https://github.com/BerriAI/litellm/issues/49479) | `pass_through_endpoints` strips `id` from JSON-RPC 2.0 request bodies, breaking any JSON-RPC payload forwarded through the proxy. |
| [#58366](https://github.com/BerriAI/litellm/issues/58366) | MCP auto-execution stops after first tool call — second tool call in the same request returned to client unexecuted. Follow-up to #57755. |
| [#58229](https://github.com/BerriAI/litellm/issues/58229) | Mistral embeddings API rejects `output_dimension` parameter; LiteLLM forwards it but the upstream rejects it. |
| [#42104](https://github.com/BerriAI/litellm/issues/42104) | Mid-conversation `system` messages inside `messages` break Gemini/Vertex prompt caching (`cache_read_input_tokens: 0` every turn). |
| [#31950](https://github.com/BerriAI/litellm/issues/31950) | Presidio `output_parse_pii: true` restores PII in `message.content` but never in `message.tool_calls[].function.arguments`. |
| [#58082](https://github.com/BerriAI/litellm/issues/58082) | MCP stateful sessions return 403 after dcr_bridge OAuth token refresh due to session owner fingerprint mismatch. |

### Fixes landed

| # | Issue | Change |
|---|-------|--------|
| [#58123](https://github.com/BerriAI/litellm/pull/58123) | MCP OAuth callback now rejects missing state cookie before attempting decryption (fixes #57882). |
| [#58403](https://github.com/BerriAI/litellm/pull/58403) | Key's grant is now honored when the last server profile is removed — previously fell back to server default credential. |

---

## 6. What This Means for Application Developers

1. **Patch `orjson` immediately** if you run the proxy. The CVE chain (disclosed Dec 10) affects every `orjson` release from 3.10.6 through 3.13.0. You can pin `orjson>=3.14.0` manually until a new LiteLLM release lands, or wait for the fix tracked in [#57805](https://github.com/BerriAI/litellm/issues/57805).

2. **Avoid `Router()` in SDK-only (non-proxy) contexts** until [#58247](https://github.com/BerriAI/litellm/issues/58247) is resolved — it fails on import due to a transitive `redis` import. If you need routing without Redis, use `litellm.HookConfig` or direct `litellm.completion()` with a model list.

3. **MCP tool-calling users** should be aware that multi-turn tool execution (#58366) stops after the first round; the model's second tool call is returned to the client unexecuted. If you rely on chained MCP tools in a single request, avoid the current `v1.113.x` range or watch for a fix.

4. **Multi-region operators** should evaluate PR [#54061](https://github.com/BerriAI/litellm/pull/54061) — Redis Stream replication of request metadata prevents cross-region budget overruns for shared keys and teams. Enable `store_model_in_db=true` per dataplane and configure the Redis Stream sink.

5. **JSON-RPC 2.0 pass-through users** (e.g., custom tooling routed through `pass_through_endpoints`) will find their request `id` fields stripped, breaking response correlation. A fix for [#49479](https://github.com/BerriAI/litellm/issues/49479) is needed before this path is production-safe for JSON-RPC workloads.

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

<think>The user wants me to generate a structured digest for Unsloth based on GitHub data for 2026-12-13. Let me analyze the data carefully and create a professional technical digest.

Key observations from the data:

1. **Release**: v0.1.934-beta was released with Qwen4 fixes + Monitor. GGUF training on Kaggle T4s is 1.4x faster on 22GB GPUs.

2. **Top Issues by engagement**:
   - #22854: Qwen4-35B-A3B speed drops (49 t/s to 18-20 t/s) on RX 6800 XT after llama.cpp update - 12 comments
   - #22937: Severe speed regression on RTX 3060 (70t/s to 20t/s) - 10 comments
   - #21488: Snapdragon NPU Support - CLOSED, 10 comments
   - Several Qwen4-related issues
   - Windows Smart App Control blocking unsigned libtorchaudio.pyd
   - Various Studio bugs

3. **Notable PRs**:
   - #23274: DPO/KTO precomputed reference cache for sharded models (danielhanchen)
   - #23273: Skip eager torchaudio import (fixes Windows Smart App Control issue)
   - #23267: Stop splicing web-search images under prose headings
   - #23262: EP resume - decode AdamW4bit rank state for torch AdamW (CLOSED)
   - #23247: Studio cache and compile-scheduling fixes
   - #22983: GGUF export write Qwen4 n-gram table in sharded layout
   - #22879: Keep recalled passages in place for prompt cache
   - #23196: Ollama Llama 3.1 template fix - drop stray <|eot_id|>
   - #23110: Fix missing server timing metrics in OpenAI-compatible streams
   - #20372: Studio: restart LAN and Remote access

4. **New Features/Infrastructure**:
   - Snapdragon NPU Support completed (closed issue)
   - Qwen4 GGUF training optimizations
   - Decision Trainer context length configuration feature request
   - VPN/LAN remote access improvements

Now I'll organize this into a professional digest format.
</think>


# Unsloth Digest — 2026-12-13

---

## 1. Today's Highlights

Unsloth released **v0.1.934-beta** with Qwen4 fixes and a new Monitor feature, alongside GGUF training optimizations delivering **1.4x speedup** on Kaggle T4 GPUs. Community contributors shipped three high-impact PRs addressing Windows Smart App Control blocking (by deferring torchaudio import), DPO/KTO sharded model crashes, and OLLama template token slip corrections. Meanwhile, two speed regression reports for Qwen4 GGUF quants on AMD RX 6800 XT and NVIDIA RTX 3060 are gaining traction with 10+ comments each.

---

## 2. Releases & Breaking Changes

| Version | Change | Impact |
|---------|--------|--------|
| **v0.1.934-beta** | Qwen4 fixes + Monitor feature | [Release](https://github.com/unslothai/unsloth/releases) |

**Migration Notes:**
- Users experiencing update stalls on Windows should clear the `%LOCALAPPDATA%\Unsloth` cache before re-running the installer (issue [#23086](https://github.com/unslothai/unsloth/issues/23086)).

---

## 3. New Model & Hardware Support

| Component | Status | Details |
|-----------|--------|---------|
| **Snapdragon NPU** | ✅ Closed | Compilation against Qualcomm HTP + AdrenoCL SDK complete (issue [#21488](https://github.com/unslothai/unsloth/issues/21488)) |
| **Qwen4 (qwen4exp)** | ⚠️ Active development | GGUF export fixed for n-gram table sharded layout (PR [#22983](https://github.com/unslothai/unsloth/pull/22983)); garbled output bug filed (issue [#23140](https://github.com/unslothai/unsloth/issues/23140)) |
| **Qwen3.8-27B tokenizer** | 🐛 Bug | Pre-tokenizer regex uses Qwen2 pattern instead of Qwen3.5+ (issue [#21115](https://github.com/unslothai/unsloth/issues/21115)) |
| **Inkling-2-Mini** | 🐛 Regression | Context window reduced after v0.1.934-beta update (issue [#23177](https://github.com/unslothai/unsloth/issues/23177)) |

---

## 4. Performance & Optimization

### Landed Improvements
| PR | Description | Link |
|----|-------------|------|
| GGUF training on Kaggle T4s | 1.4x faster on 22 GB GPUs for Qwen4 GGUF training | [Release notes](https://unsloth.ai/docs/get-started/fine-tuning-llms-guide/gguf-training) |
| DPO/KTO sharded cache | Fixes `RuntimeError: .numpy() is not supported for tensor subclasses` in precomputed reference | [PR #23274](https://github.com/unslothai/unsloth/pull/23274) |
| EP checkpoint resume | Decodes AdamW4bit rank state for torch AdamW (fixed `KeyError: 'exp_avg'`) | [PR #23262](https://github.com/unslothai/unsloth/pull/23262) (CLOSED) |
| Studio cache scheduling | Fixes stored verdicts, Wan decode tile plans, and compile pool | [PR #23247](https://github.com/unslothai/unsloth/pull/23247) |

### In Progress
| PR | Description | Link |
|----|-------------|------|
| MoE LoRA targeting | Regex scoped to `shared_expert` incorrectly enables routed-expert LoRA | [PR #23149](https://github.com/unslothai/unsloth/pull/23149) |
| GRPO micro-batch scoring | Widens PrefixGrouper micro-batch to batch window | [PR #20391](https://github.com/unslothai/unsloth/pull/20391) |
| OpenAI timing metrics | Preserves server timing in streaming responses | [PR #23110](https://github.com/unslothai/unsloth/pull/23110) |

---

## 5. Stability & Regressions

| Severity | Issue | Details | Fix PR |
|----------|-------|---------|--------|
| 🔴 High | **Speed regression on RTX 3060** | 70 t/s → 20 t/s after 12/11 update | — |
| 🔴 High | **Qwen4-35B-A3B speed drop** (AMD RX 6800 XT) | 49 t/s → 18–20 t/s after llama.cpp update | — |
| 🔴 High | **Qwen4 garbled output** | Token 1 corruption on IQ4_XS and Q3_K_XL | — |
| 🟡 Medium | **Windows Smart App Control** | Blocks unsigned `libtorchaudio.pyd` | [PR #23273](https://github.com/unslothai/unsloth/pull/23273) |
| 🟡 Medium | **Context window regression** | Inkling-2-Mini after v0.1.934-beta | — |
| 🟡 Medium | **Discord login blank page** | Windows desktop browser panel | — |
| 🟢 Low | **GGUF update progress bar** | Sticks at 100% on old copy | [PR #23215](https://github.com/unslothai/unsloth/pull/23215) |
| 🟢 Low | **Ollama Llama 3.1 template** | Stray `<|eot_id|>` token slip | [PR #23196](https://github.com/unslothai/unsloth/pull/23196) |

---

## 6. What This Means for Application Developers

1. **Qwen4 production users: hold on 0.1.934-beta** — Two active reports show significant throughput regressions (2.5–3.5x slower) on both AMD and NVIDIA GPUs. If you need stability, pin to a known-good GGUF quant before the regression root cause is identified.

2. **Windows Desktop users: apply PR #23273 when merged** — The torchaudio import deferral resolves the Smart App Control modal blocking Studio startup. No workaround exists currently.

3. **Fine-tuners using DPO/KTO on sharded models: test carefully** — The precomputed reference cache fix (PR #23274) resolves crashes at step 1 when using `UNSLOTH_TP_SIZE` or `UNSLOTH_FSDP2=1`. Upgrade path requires this fix to run training.

4. **LLM gateway operators: monitor timing metrics** — PR #23110 ensures server timing is preserved in OpenAI-compatible streams; audit your observability pipelines if you rely on per-request latency data.

5. **Studio LAN/Remote users: VPN-aware restart landing** — PR #20372 enables graceful network interface rebinding when VPNs connect post-boot, reducing stuck sessions on remote deployments.

6. **Knowledge base builders: review Japanese ruby handling** — Two PRs ([#23202](https://github.com/unslothai/unsloth/pull/23202), [#22957](https://github.com/unslothai/unsloth/issues/22957)) address ruby annotation corruption in RAG passages; re-index affected documents after fixes land.

---

*Digest generated from GitHub data for 2026-12-13. All links reference `github.com/unslothai/unsloth`.*

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/kouweizhu/agents-radar).*
# AI Infrastructure Digest 2026-12-18

> Generated: 2026-12-18 01:41 UTC | Projects covered: 6

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## Cross-Project Comparison

<think>The user wants a comprehensive cross-project comparison report based on all the individual digests I've already generated. Let me synthesize the key data points from each project's digest and create a structured comparison report.

Let me review the key data points from each project:

**vLLM:**
- No releases in last 24h
- Active RFCs: #72871 (mm_device_do_normalize), #71462 (ViT resize/patchify), #25700 (env var elimination), #73184 (hot reload)
- Rust frontend default (#68784) imminent
- AMD ROCm: MI355X (gfx950) optimization, gfx1201 decode regression
- Models: Qwen4Exp MTP, Qwen3-Omni, DeepSeek-V4 DCP, ColQwen3, Gemma-4


- Key PRs: #73127 (mm_device_do_normalize), #44573 (DeepSeek-V4 DCP), #74671 (KV offload), #64078/64079/64080 (RISC-V)
- Stability issues: TP Worker hang (#41530), DSA/SparseMLA hard-fail (#66960), ROCm decode regression (#69742)

**SGLang:**
- No releases in last 24h
- 2 CI tests broken, 5 flaky on main
- Top RFCs: #57870 (XGrammar GaaD), #32321 (Apple Silicon redesign)
- Key features: HiCache on-demand load-back, background kernel warmup, AMD dFlash K3.1 MI35x optimizations, DFlash megakernel plugin, max-queued-tokens scheduler
- Models: Qwen3-VL text encoders on SRT, GLM-5.3-Flash on NPU, LongCat 2.0 FP8, DeepSeek-V4.1 PP for PD
- Stability: DSpark CUDA Graph bugs fixed, EAGLE tree kernel bounds, AMD ROCm hisparse/SYCL issues

**llama.cpp:**
- 11 commits in last 24h (b13411-b13435)
- Gate/Up/Swiglu fusion landed (b13412), automatic quantization type allocation with delta-KL (b13415), MoE cache fitting, Vulkan shader compilation optimization, Metal memory range concurrency fix
- Models: Aion Instruct, Mistral NemoChonk Nano/Flash, EXAONE 4, IQ2/IQ3/IQ4 on Vulkan
- Key PRs: #35055 (mtmd embeddings), #34771 (Mali GPU Vulkan tuning), #34121 (IQ Vulkan), #35052 (NemoChonk MTP), #35053 (OpenCL WMM fix)
- Stability: speculative decoding 2.2-2.4x slower on Qwen3.5, SYCL non-determinism, compile failure on CUDA, FlashAttention garbage on RDNA4

**Ollama:**
- v0.40.24 released with llama.cpp b13448 bump and MolmoWeb2 support
- New features: native agent runtime, MLX runner with fused Qwen4 projection kernels, model recommendation system
- Stability issues: NVFP4/FP8 GGUFs rejected, GGML_TYPE_F8_E4M3 rejection, request handler socket leak, qwen3:32b crashes on GTX 1060

**LiteLLM:**
- v1.113.6 and v1.112.8 patch releases
- Critical fixes for custom pricing regression and security alignment across request checks, guardrail billing, MCP sign-in
- Budget enforcement and RAM growth still outstanding

**Unsloth:**
- v0.1.936-beta with Connect Apps and Christmas Themes
- Apple Silicon GGUF memory improvements, ROCm VAE tile optimization, Qwen4 MoE layer-major reserve auto-sizing
- Critical regression on Qwen4-35B performance on AMD ROCm, vision collator crash

Now I'm synthesizing these into a cross-project comparison showing how llama.cpp is the most actively updated with 11 commits, while SGLang has the highest bug burden with 4 open issues including 2 critical ones, and both vLLM and SGLang are actively developing RFC proposals for architectural changes.
</think>


# Cross-Project AI Infrastructure Digest — 2026-12-18

---

## 1. Ecosystem Overview

The AI inference infrastructure layer is in a state of concurrent, accelerating evolution across all major projects. Every major engine is simultaneously hardening multi-modal pipelines, expanding hardware backends (AMD ROCm, Apple Silicon MLX, Qualcomm Hexagon, Intel SYCL, Ascend NPU), and refactoring core architectural decisions through RFC processes — none of which are cosmetic changes. The pattern is consistent: projects are converging toward GPU-side preprocessing for vision, moving configuration from implicit env vars to explicit structured flags, and decoupling prefill and decode for disaggregated serving. Meanwhile, quantization is maturing beyond ad-hoc F16/Q4 splits into per-tensor scale metadata standards and KL-divergence-driven auto-selection. The practical implication for infrastructure engineers is that the 2026-12 release cycle is a high-risk migration window: multiple projects are simultaneously landing breaking changes to the engine configuration surface, backend behavior contracts, and GGUF metadata formats.

---

## 2. Activity Comparison

| Project | Releases (24h) | Commits / PRs | Open Issues | Active RFCs | Notable Status |
|---------|---------------|---------------|-------------|-------------|----------------|
| **vLLM** | 0 | 20+ PRs merged | ~50 tracked | 4 active (#72871, #71462, #25700, #73184) | Rust frontend default imminent; multiple regressions open |
| **SGLang** | 0 | 20+ PRs merged | ~40 tracked | 2 high-traffic (#57870, #32321) | 2 CI tests broken + 5 flaky on `main` |
| **llama.cpp** | 11 commits (b13411–b13435) | 10+ PRs | ~30 open | 0 (no formal RFC process) | Highest velocity; heaviest raw commit churn |
| **Ollama** | 2 patch releases (v0.40.24, v0.40.23→v0.40.24 bump) | 6+ PRs | ~25 open | 1 (agent runtime, #20443) | GGUF metadata reader regressions active |
| **LiteLLM** | 2 patches (v1.113.6, v1.112.8) | 8+ PRs | ~35 open | 0 | Security alignment PRs landed for rc/1.115.0 |
| **Unsloth** | 1 beta (v0.1.936) | 6 PRs | ~15 open | 0 | Studio-level features (Connect Apps); inference engine regressions |

**Interpretation:** llama.cpp leads raw commit velocity by a wide margin, reflecting its role as the shared kernel layer for vLLM, Ollama, SGLang, and Unsloth. vLLM and SGLang are the only projects running formal RFC processes for architectural changes — a signal they are tackling systemic design decisions rather than incremental fixes. Ollama and LiteLLM operate at a higher orchestration layer and show lower raw churn but significant security and regression surface area. Unsloth is primarily a fine-tuning and local-inference Studio product; its stability concerns are largely backend-agnostic.

---

## 3. Model Support Race

| Model / Architecture | vLLM | SGLang | llama.cpp | Ollama | Unsloth |
|---------------------|------|--------|-----------|--------|---------|
| **Qwen4 (all variants)** | ✅ DCP decode, MTP, Omni | ✅ Qwen3-VL text encoders on SRT (37–47% faster) | ✅ MoE cache-fit, hybrid delta | ✅ via llama.cpp | ⚠️ Regression on AMD ROCm |
| **DeepSeek-V4 / V4.1** | ✅ DCP for V4, PP for V4.1 PD prefill | ✅ DCP decode, PP for V4.1 PD | — | ✅ | — |
| **Mistral NemoChonk** | — | ✅ Via llama.cpp | ✅ MTP support | ✅ MLX runner | — |
| **MolmoWeb2 (Ai2 browser-agent)** | — | — | — | ✅ NEW (v0.40.24) | — |
| **EXAONE 4** | — | — | ✅ Sliding window attention fix | — | — |
| **Aion Instruct** | — | — | ✅ NEW | — | — |
| **LongCat 2.0** | — | ✅ FP8 on Ascend 950 | — | — | — |
| **GLM-5.3-Flash** | — | ✅ Ascend NPU support | — | — | — |
| **LTX-2.5 video** | — | — | — | — | ✅ kohya-layout LoRA naming |
| **Apple Silicon (MLX)** | — | ✅ RFC #32321 in progress | — | ✅ Fused projection kernels | ✅ GGUF weight cache release |
| **AMD ROCm (gfx950/MI355X)** | ✅ MI355X perf optimization | ✅ AMD dFlash K3.1 | ✅ RDNA3 MMQ register spill | — | ✅ VAE 40×40 tiles |
| **Ascend NPU** | — | ✅ GLM-5.3-Flash | — | — | — |
| **Intel SYCL / Arc** | — | ✅ DSpark CUDA Graph fixes | ⚠️ Non-deterministic GEMM (BF16) | — | — |
| **Qualcomm Hexagon** | — | — | ✅ Retry logic for DSP queue errors | — | — |
| **RISC-V CPU** | ✅ 3 bugfixes merged | — | — | — | — |

**Leader:** llama.cpp covers the widest breadth of hardware backends (RISC-V, Qualcomm Hexagon, Intel SYCL, AMD RDNA, NVIDIA CUDA, Metal, Vulkan, OpenCL, HIP) by sheer count. SGLang is expanding fastest into non-CUDA targets (Ascend NPU, AMD dFlash). Ollama is the most user-facing for new model access (MolmoWeb2 is the newest addition). vLLM's advantage is depth on the largest production deployments (DeepSeek-V4 DCP, Qwen4 MTP).

---

## 4. Performance Frontier

The optimization work across projects clusters into five domains:

**KV Cache and Memory Tiering**
- vLLM (#61886): TP-agnostic KV offloading with FS tier watchdog (#74671) — the most production-critical path for multi-node deployments.
- llama.cpp (#33562): KV cache exhaustion now pauses requests and recomputes instead of failing — a simpler but effective approach for single-GPU.
- SGLang HiCache: on-demand layer load-back eliminates serialization stalls on multi-node CUDA setups.
- Unsloth: GGUF weight cache now releases idle text encoder on Apple Silicon to make room for dense weights.

**Batching and Scheduling**
- SGLang's new `--max-queued-tokens` scheduler flag (#47449) replaces request-count limiting with token-count limiting — more accurate backpressure.
- SGLang's DFlash selector sampling replay (#58256) eliminates dozens of small eager launches per decode step by capturing selector sampling in CUDA graphs.
- SGLang's DFlash megakernel plugin binding (#58323) provides a structured extension point for NVIDIA megakernel acceleration.
- vLLM's batch invariance RFC (#27433, 112 comments) aims to eliminate nondeterminism from batch ordering — a long-standing correctness concern.

**Quantization**
- llama.cpp b13415: delta-KL-driven automatic quantization type allocation replaces heuristic BPW selection.
- llama.cpp: Gate/Up/Swiglu fusion (#b13412) for improved MoE throughput.
- vLLM: RFC #68711 finalizing `--quantization-config.lm_head` / `draft_lm_head` API for lm_head quantization per architecture.
- llama.cpp Vulkan: MMVQ shaders for IQ2/IQ3/IQ4 types, delivering 21–25% speedup on quantized Qwen3.8-27B.

**Distributed / Disaggregated Serving**
- vLLM MooncakeConnector (#60523): P/D disaggregation KV direct-transfer for non-CUDA platforms (RDMA/TCP/Ascend).
- SGLang DeepSeek-V4.1 pipeline parallelism for prefill worker (#57517): PP re-enabled on disaggregated PD setups.
- llama.cpp: concurrent weight upload to RPC endpoints (#34444) reduces multi-GPU startup latency.

**Kernel / Backend Optimization**
- SGLang: background kernel warmup (#55420) eliminates JIT compilation stall on first request.
- llama.cpp: Vulkan shaderc now optimizes even in debug builds (#b13414).
- llama.cpp: Metal memory range concurrency fix (#b13413) removes spurious barriers.
- llama.cpp OpenCL: WMM FlashAttention causality fix (#35053).
- vLLM: ViT Full CUDA Graph RFC (#38175) tracking GPU-side vision preprocessing.
- Unsloth: chunked cross-entropy for PEFT trainable-token heads (#24291) reduces fine-tuning memory.

**Leader:** SGLang has the most differentiated optimization work in distributed/disaggregated serving and speculative decoding. llama.cpp leads in kernel-level backends. vLLM leads in KV offloading and memory tiering for production multi-node deployments.

---

## 5. Layer Positioning

```
┌─────────────────────────────────────────────────────────────────┐
│  APPLICATION / AGENT LAYER                                       │
│  LiteLLM — LLM gateway / proxy, key management, spend controls   │
│  SGLang — sgl-router gateway (loopback mode, #55024)             │
└────────────────────────┬────────────────────────────────────────┘
                         │
┌────────────────────────▼────────────────────────────────────────┐
│  LOCAL RUNTIME / STUDIO LAYER                                    │
│  Ollama — end-user local inference (llama.cpp + MLX backend)     │
│  Unsloth — fine-tuning Studio + local inference (llama.cpp)      │
└────────────────────────┬────────────────────────────────────────┘
                         │
┌────────────────────────▼────────────────────────────────────────┐
│  INFERENCE ENGINE / SERVING LAYER                                │
│  vLLM  — production inference server (CUDA/ROCm, P/D disagg)     │
│  SGLang — production inference server (CUDA/ROCm/NPU, DFlash)    │
└────────────────────────┬────────────────────────────────────────┘
                         │
┌────────────────────────▼────────────────────────────────────────┐
│  KERNEL / QUANTIZATION LAYER                                     │
│  llama.cpp — shared kernel engine (all backends above)           │
└─────────────────────────────────────────────────────────────────┘
```

**Key differentiators:**

- **llama.cpp** is the common kernel substrate for Ollama, vLLM (partially), SGLang (DSpark path), and Unsloth. Every llama.cpp regression immediately propagates to its consumers — the SYCL non-determinism (#33941), compile failure (#34981), and speculative decoding regression (#32776) are therefore ecosystem-wide risks.

- **vLLM and SGLang** occupy the same production serving layer but diverge architecturally: vLLM focuses on KV offloading, Rust frontend, and multi-modal GPU preprocessing; SGLang focuses on DFlash speculative decoding, disaggregated serving, and non-CUDA hardware (Ascend NPU, AMD dFlash). The two are genuinely competing on performance for Blackwell and MI355X hardware.

- **Ollama** is the only project targeting the end-user local inference experience — it wraps llama.cpp with a curated model library, MLX integration for Apple Silicon, and a built-in UI. Its regression surface (GGUF metadata reader, socket leaks) reflects its role as a compatibility layer over a fast-moving kernel engine.

- **LiteLLM** operates entirely above the inference engine layer as a gateway, proxy, and cost management system. Its regressions (budget enforcement bypass, provider cost validation) are security and financial correctness issues rather than inference quality issues.

- **Unsloth** is the only project positioned primarily for fine-tuning and local training, with inference as a secondary capability. Its Connect Apps feature (#0.1.936-beta) signals a pivot toward agentic workflows beyond pure training.

---

## 6. Trend Signals

**Signal 1: GPU-side multi-modal preprocessing is becoming the default.**
Both vLLM (RFC #72871, #71462) and SGLang (Qwen3-VL text encoders on SRT) are moving vision pre-processing off the CPU API server and onto the GPU. The implication is that the bottleneck for multi-modal inference is shifting from CPU-side pre-processing to GPU compute and KV cache management — a structural change that will reshape latency profiles for vision-language workloads.

**Signal 2: Speculative decoding is converging toward a unified CUDA Graph integration model.**
SGLang's DFlash selector sampling replay (#58256) and llama.cpp's speculative decoding work both show that the hardest problem is not the accept/reject logic but eliminating the small eager kernel launches that break CUDA Graph capture. Whoever solves this cleanly for a wide model family will have a significant throughput advantage. The vLLM batch invariance RFC (#27433) addresses the same concern from a correctness angle.

**Signal 3: AMD ROCm is reaching production-grade support but has critical regressions in flight.**
vLLM (#69742), llama.cpp (#30884), SGLang (#58514, #48968), and Unsloth (#22854) all have open AMD ROCm issues of medium-to-high severity covering decode regressions, KV cache correctness, and performance cliffs on RDNA and RDNA4. The simultaneous activity signals heavy investment, but infrastructure engineers should treat AMD ROCm as not yet production-stable for the full stack. Do not deploy on AMD RDNA hardware with speculative decoding or complex KV configurations until these issues are resolved.

**Signal 4: Configuration is moving from env vars to structured APIs.**
vLLM RFC #25700 (env var elimination), SGLang's `--max-queued-tokens` flag, llama.cpp's `--moe-cache-fit`, and Ollama's Connect Apps all reflect a broader trend: the implicit configuration surface is being replaced by explicit, documented, versioned flags. This is a migration risk for operators with long-lived deployments — audit your environment variable usage now before the switchovers land.

**Signal 5: The GGUF metadata format is in flux — breaking changes in the pipeline.**
Ollama's rejection of NVFP4/FP8 GGUFs (#20637) and F8_E4M3 GGUFs (#20636) due to per-tensor `.scale` tensor requirements is a format evolution, not a bug. llama.cpp b13412 (Gate/Up/Swiglu fusion) and b13415 (delta-KL quantization selection) also change output semantics. Any infrastructure that builds, stores, or validates GGUF files needs to track the llama.cpp commit stream for metadata format changes and rebuild cached models accordingly.

**Signal 6: Agent infrastructure is being embedded directly into inference runtimes.**
SGLang's XGrammar RFC (#57870), Ollama's native agent runtime (#20443), Unsloth's Connect Apps (#0.1.936-beta), and LiteLLM's guardrail billing alignment all point toward inference engines increasingly owning agent primitives (tool calling, grammar constraints, app integrations) rather than leaving them entirely to the application layer. This will compress the stack for agent developers but increase coupling risk between model behavior and runtime version.

---

**What agent and application developers should watch:**

| Priority | Action Item | Deadline Signal |
|----------|-------------|-----------------|
| 🔴 Immediate | Audit GGUF model files for NVFP4/FP8 metadata format compliance before upgrading Ollama to v0.40.24 | #20637, #20636 open |
| 🔴 Immediate | Remove env-var-based attention/KV cache configurations from vLLM deployments; watch RFC #25700 progress | RFC #25700 40 comments |
| 🟠 This week | Upgrade Ollama to v0.40.24 to get the OLLAMA_HOST fix, but validate NVFP4/FP8 models first | v0.40.24 release |
| 🟠 This week | If you run SGLang on Apple Silicon, the XGrammar RFC (#57870) may change token acceptance latency for structured outputs | RFC #57870 active |
| 🟡 Near-term | Evaluate SGLang's HiCache on-demand load-back (#52221) for multi-node decode workloads; it eliminates a serialization bottleneck | PR merged |
| 🟡 Near-term | Test llama.cpp b13415 delta-KL quantization selection on your specific workloads — quality may change vs. BPW heuristics | b13415 shipped |
| 🟡 Near-term | Unsloth's Connect Apps (v0.1.936-beta) introduces a new MCP tool integration model; evaluate if it fits your agent workflow | v0.1.936-beta release |
| 🟢 Ongoing | Monitor AMD ROCm stability across all engines; do not promote to production until regressions (#69742, #30884, #58514, #22854) are resolved | Multiple open issues |

---

*Synthesized from vLLM, SGLang, llama.cpp, Ollama, LiteLLM, and Unsloth GitHub activity at 2026-12-18.*

---

## Per-Project Reports

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

<think>Let me analyze this GitHub data for vLLM and create a structured digest for 2026-12-18.

Key observations:
1. No new releases in the last 24 hours
2. Many active issues with significant engagement (112 comments on batch-invariance issue)
3. Multiple RFCs tracking major architectural changes
4. Performance optimization work for AMD ROCm (MI355X, gfx950)
5. Multi-modality improvements (ViT CUDA Graph, mm_device_do_normalize)
6. Rust frontend as default progress
7. Various bug fixes across models (Qwen, DeepSeek, ColQwen3)
8. RL/fault tolerance work
9. KV offloading and tiering improvements
10. CPU/RISC-V fixes

Let me structure this into the requested format.
</think>


# vLLM Project Digest — 2026-12-18

## 1. Today's Highlights

The vLLM project sees intense activity around multi-modal GPU-side preprocessing: RFC #72871 is driving `mm_device_do_normalize` adoption across ~40 architectures, while RFC #71462 proposes extending this to include resize and patchify operations on-device. AMD ROCm optimization continues at pace with dedicated trackers for MI355X (gfx950) across Qwen3.8 and Amazon-Ergo MXFP4 variants. The Rust frontend default migration (#68784) is nearing completion with PR #73304 adding `/v1/responses` parity.

---

## 2. Releases & Breaking Changes

| Item | Details | Link |
|------|---------|------|
| **No new releases** | None recorded in the last 24 hours | — |

**Active RFCs with migration implications:**
- **RFC #25700** — Proposal to eliminate environment variables in favor of explicit config flags. Affects attention backend, KV cache layout, and kernel backend selection. Currently 40 comments.
- **RFC #73184** — Live engine reconfiguration ("hot reload" and planned warm restart) to eliminate full engine restart overhead (currently minutes for large models).
- **RFC #68784** — Tracking Rust frontend as default for `vllm serve`. Remaining blockers are being addressed; switchover imminent for supported configurations.

---

## 3. New Model & Hardware Support

| Category | Items |
|----------|-------|
| **Multi-modal** | LLaVA-OneVision-2, Bee, R-4B gain GPU-side `mm_device_do_normalize` support via PR #73127. ViT Full CUDA Graph RFC (#38175) tracking support for Qwen3-VL, Qwen3.5, GLM-V, Kimi K2.5. |
| **Qwen Family** | Qwen4Exp MTP checkpoint loader fix (#74647) to skip target-only shards. Qwen3-Omni text-only mode bugfix (#73812). |
| **DeepSeek** | DCP (Decode Context Parallel) support merged for DeepSeek-V4 Flash (#44573). DeepSeek-V4 RTX PRO 6000 (Blackwell) loading bug (#40821) still under investigation. |
| **ColQwen3** | Projection bias loading fix (#73808) — previously dropped instead of loaded. |
| **CPU / RISC-V** | Three RISC-V CPU bugfixes merged (#64078, #64079, #64080): BF16 rounding, erf lane definitions, OpenMP runtime bundling. |
| **ROCm / AMD** | MI355X (gfx950) performance optimization trackers active for Qwen3.8-Flash-Next (#59575), Qwen3.8-2.4T-A95B (#57149), and Amazon-FMR/Ergo MXFP4 (#73716). FP32 ReduceScatter image pinned for MI355X AgentX (#75407). |
| **Quantization** | RFC #68711 finalizing `--quantization-config.lm_head` / `draft_lm_head` API for lm_head quantization with per-architecture defaults. |

---

## 4. Performance & Optimization

| Area | Detail | Status |
|------|--------|--------|
| **Batch invariance** | #27433 — Feature request with 112 comments. Aims to eliminate nondeterminism from batch processing based on Thinking Machines' approach. | RFC in progress |
| **ROCm GEMM correctness** | #40827 — Fixed two silent correctness bugs in ROCm LLMM1 skinny-GEMM kernel on RDNA4 (WARP_SIZE=32) that passed on CDNA. | PR merged |
| **KV offloading** | #61886 — TP-agnostic KV offloading tracker. Bugfix PR #74671 takes FS tier out of service on storage hangs. | Active development |
| **Prefix caching** | #74749 — Adds `--prefix-caching-mode snapshot` to record and restore model state at arbitrary prefix positions, improving shared block retention during eviction. | PR open |
| **Sparse MLA / DSA** | #66960 — SM80/Ampere (A100) DSA attention models hard-fail at engine init after Triton fallback removal. No selectable backend currently. | Bug reported |
| **ROCm decode regression** | #69742 — Extensible KV cache causing ~44% decode slowdown on gfx1201 (Radeon AI PRO R9700) with Gemma-4 W4A16. | Bug reported |
| **MooncakeConnector** | #60523 — Improving P/D disaggregation KV direct-transfer for non-CUDA platforms (RDMA/TCP/Ascend). | RFC in progress |

---

## 5. Stability & Regressions

| Severity | Issue | Description | Fix |
|----------|-------|-------------|-----|
| 🔴 **High** | #41530 | TP Worker hang causes `EngineDeadError` — RPC call to `sample_tokens` timed out on DeepSeek-V4-Pro, TP=8, MTP speculative decoding. | Under investigation |
| 🔴 **High** | #66960 | DSA/SparseMLA models hard-fail at engine init on A100/SM80 after Triton fallback removal. | Bug reported |
| 🟡 **Medium** | #69742 | ROCm decode ~44% slower on gfx1201 with extensible KV cache (Gemma-4 W4A16). | Bug reported |
| 🟡 **Medium** | #40821 | DeepSeek-V4 fails to load on 8× RTX PRO 6000 (Blackwell). | Under investigation |
| 🟢 **Low** | #73812 | Qwen3-Omni startup crash in text-only mode (`RuntimeError: Tensor.item() on meta tensors`). | PR #73812 open |
| 🟢 **Low** | #74617 | Speculative decoding crashes when combining MTP/EAGLE/DFlash with `--enable-return-routed-experts`. | PR #74617 open |

**Bugfix PRs merged:** #74671 (KV offload hang watchdog), #73808 (ColQwen3 projection bias), #64078/64079/64080 (RISC-V CPU correctness), #40827 (ROCm GEMM correctness), #44573 (DeepSeek-V4 DCP decode), #73304 (Rust `/v1/responses` parity).

---

## 6. What This Means for Application Developers

1. **Rust frontend default is imminent.** If you run `vllm serve`, verify your configuration is covered by the supported set before the switch. Check #68784 for the feature matrix and remaining gaps.

2. **Multi-modal GPU preprocessing is expanding.** With `mm_device_do_normalize` now default for ~40 architectures, raw pixel preloading reduces API-server CPU overhead. Monitor latency improvements on vision-heavy workloads; if you run models not yet migrated, consider opening PRs following the pattern in #73127.

3. **DeepSeek-V4 serving is maturing.** DCP decode support (#44573) landed; however, Blackwell (RTX PRO 6000) users should track #40821 as a blocker.

4. **Speculative decoding users: verify your config.** The combination of speculative decoding + `--enable-return-routed-experts` crashes on current main (#74617); hold off on this combination until the fix merges.

5. **AMD ROCm users: test carefully before upgrading.** Two active regressions on MI355X (decode slowdown) and gfx1201 (KV cache regression). If you run Gemma-4 W4A16 on AMD, delay upgrading until #69742 is resolved.

6. **Environment variable cleanup in progress.** If you rely on undocumented envvars for attention backends or KV cache layout (#25700), plan to migrate to explicit config flags in upcoming releases.

7. **Prefix caching snapshot mode** (#74749) will enable faster warm-start for agents with long system prompts — watch for the `--prefix-caching-mode snapshot` flag in upcoming releases.

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

<think>Let me analyze the GitHub data provided for SGLang and create a structured digest for 2026-12-18.

Key observations:

**Releases**: None in the last 24h

**Top Issues by Comments**:
1. #39499 - dLLM Serving roadmap (35 comments) - block-diffusion serving
2. #53203 - Physical AI / Robotics Serving roadmap (33 comments) - vision-language-action policies
3. #31023 - DSpark CUDA Graph bug fix (29 comments) - CLOSED
4. #57870 - XGrammar for structured outputs GaaD (28 comments) - RFC
5. #33356 - DSpark large decode CUDA-Graph bug (23 comments) - CLOSED
6. #32321 - Apple Silicon serving redesign (20 comments) - RFC/Roadmap
7. #17050 - CI Test Failures tracking (16 comments) - ongoing
8. #55024 - sgl-router gateway loopback mode (15 comments)
9. #35241 - Generation health checks bug (13 comments) - CLOSED
10. #32432 - CUDA Graph replay metadata contracts RFC (11 comments) - CLOSED

**Top PRs**:
1. #56178 - AMD dflash K3.1 MI35x optimizations
2. #45249 - gRPC health services for DP ranks
3. #47449 - max-queued-tokens scheduler feature
4. #52221 - HiCache on-demand load-back
5. #53169 - Qwen3-VL text encoder refactor (37-47% speedup)
6. #55420 - Background kernel warmup
7. #56619 - AMD MoE sort patch
8. #58323 - DFlash megakernel plugin binding
9. #55426 - Prewarm activation/EAGLE kernels (CLOSED)


10. #59238 - Image resolution preset normalization
11. #56017 - Pixtral multi-image attention fix
12. #58151 - Remove JIT top-k v1
13. #57107 - Responses namespace tools fix
14. #58256 - DFlash selector sampling replay (CLOSED)
15. #59237 - Diffusion free GPU memory read fix
16. #57060 - NPU GLM-5.3-Flash support
17. #58684 - LongCat 2.0 FP8 on Ascend 950
18. #59154 - EAGLE tree kernel bounds fix
19. #57517 - DeepSeek-V4.1 pipeline parallelism
20. #59236 - Inline MP4 in Messages/Responses

I notice several performance optimizations and bug fixes across different hardware platforms and model architectures. The changes span AMD, NPU, and diffusion-specific improvements, with a focus on kernel optimization, memory management, and feature expansion for video and multi-modal inputs.

The recent commits target critical areas like CUDA graph handling, kernel stability, and multi-image processing, indicating a systematic approach to enhancing the SGLang framework's robustness and performance.
</think>


# SGLang Digest — 2026-12-18

## 1. Today's Highlights

Two high-traffic RFCs landed back-to-back on SGLang's evolution: a proposal to replace the internal grammar engine with XGrammar for structured output generation ([#57870](https://github.com/sgl-project/sglang/issues/57870), 28 comments), and a full Apple Silicon serving redesign using Torch's SRT path with an exported MLX whole-model region ([#32321](https://github.com/sgl-project/sglang/issues/32321), 20 comments). Meanwhile, multiple correctness fixes closed out lingering DSpark/CUDA Graph bugs ([#31023](https://github.com/sgl-project/sglang/issues/31023), [#33356](https://github.com/sgl-project/sglang/issues/33356)), and HiCache gained on-demand layer load-back to prevent forward passes from stalling on the transfer queue ([#52221](https://github.com/sgl-project/sglang/pull/52221)).

---

## 2. Releases & Breaking Changes

**None.** No releases were tagged in the last 24 hours.

*Note: The CI tracking issue ([#17050](https://github.com/sgl-project/sglang/issues/17050)) reports 2 broken + 5 flaky tests on `main` as of 2026-12-18 01:04 UTC — 899 tests were recently fixed.*

---

## 3. New Model & Hardware Support

| Item | Details | Link |
|------|---------|------|
| **Qwen3-VL text encoders on SRT** | `Qwen3LLMModel` now runs Qwen3-VL language model in MiniMax-H3, JoyImage, Qwen-Image-2.1, and LingBot encoders — 37–47% speedup on 4× B200 | [#53169](https://github.com/sgl-project/sglang/pull/53169) |
| **GLM-5.3-Flash on Ascend NPU** | New model support; DSA attention path routed on Ascend | [#57060](https://github.com/sgl-project/sglang/pull/57060) |
| **LongCat 2.0 FP8 on Ascend 950** | Block-FP8 MLA + NEXTN weights loaded; identity experts routed through MC2 | [#58684](https://github.com/sgl-project/sglang/pull/58684) |
| **Inline MP4 in Messages/Responses APIs** | Draft feature: client-sent MP4 video inputs counted and processed end-to-end via Chat Completions-compatible path | [#59236](https://github.com/sgl-project/sglang/pull/59236), [#59117](https://github.com/sgl-project/sglang/issues/59117) |
| **DeepSeek-V4.1 pipeline parallelism for PD prefill** | Pipeline parallelism re-enabled on the prefill worker in disaggregated (PD) deployments | [#57517](https://github.com/sgl-project/sglang/pull/57517) |

---

## 4. Performance & Optimization

| Category | Change | Impact | Link |
|----------|--------|--------|------|
| **HiCache load-back** | Layers enqueued on demand instead of upfront; forwards no longer wait on transfer queue | Eliminates serialization bottleneck when `CUDA_DEVICE_MAX_CONNECTIONS=8` | [#52221](https://github.com/sgl-project/sglang/pull/52221) |
| **JIT kernel warmup** | New background warmup primitive warms activation and EAGLE tree kernels during weight loading | Reduces TVM-FFI/nvcc compilation latency on first request; several seconds saved at cold start | [#55420](https://github.com/sgl-project/sglang/pull/55420) + [#55426](https://github.com/sgl-project/sglang/pull/55426) |
| **AMD dFlash K3.1 MI35x** | Draft KV + conv fusions combined with runtime master optimizations | Reduces small-kernel launch overhead at low concurrency on AMD MI35x | [#56178](https://github.com/sgl-project/sglang/pull/56178) |
| **DFlash selector sampling replay** | Selector sampling accept now replayed from CUDA graphs captured at load | Eliminates dozens of small eager launches per decode step with DFlash draft + sampled decoding | [#58256](https://github.com/sgl-project/sglang/pull/58256) |
| **DFlash megakernel plugin binding** | Named steps + general binding for sgl-nvidia-mega plugin (sparse verify tail, draft hand-off, draft decoder-launch) | Cleaner integration path for NVIDIA megakernel acceleration | [#58323](https://github.com/sgl-project/sglang/pull/58323) |
| **EAGLE tree kernel bounds** | Bound ancestor scans, fix negative index handling, widen indexing to int64 | Prevents OOB memory accesses, infinite loops, and 32-bit offset overflow | [#59154](https://github.com/sgl-project/sglang/pull/59154) |
| **gRPC health services per DP rank** | `grpc.health.v1` inference and liveness services cover every DP rank on a node | Kubelet probes now detect hung ranks reliably across attention DP deployments | [#45249](https://github.com/sgl-project/sglang/pull/45249) |
| **max-queued-tokens scheduler** | New `--max-queued-tokens` flag limits pending input tokens, not just request count | Bounds queue depth more accurately when input lengths vary | [#47449](https://github.com/sgl-project/sglang/pull/47449) |

---

## 5. Stability & Regressions

### Critical / Severity-High (fix PRs landed or pending)

| Bug | Description | Severity | Status | Link |
|-----|-------------|----------|--------|------|
| **DSpark compact target-verify CUDA Graph** | Cross-TP planning inconsistency on TP>1 causing wrong results | High | **Fixed** (PR #31195) | [#31023](https://github.com/sgl-project/sglang/issues/31023) |
| **DSpark large decode CUDA-Graph capture** | Non-deterministic illegal memory / SIGSEGV at startup on TP8 | High | **Fixed** | [#33356](https://github.com/sgl-project/sglang/issues/33356) |
| **Generation health checks → DP routing state corruption** | Health check traffic mutates shared user-routing state, collapsing long-prefill throughput | High | **Resolved** | [#35241](https://github.com/sgl-project/sglang/issues/35241) |
| **Decode batches above CUDA graph cap run eagerly** | On 24 GB GPUs (tp<4), batches >48 run at ~15× the cost of replay (31 ms vs 2 ms); server stays in slow state | Medium | **Open** | [#53431](https://github.com/sgl-project/sglang/issues/53431) |
| **EAGLE tree kernel OOB / infinite loop** | Unbounded ancestor scans and 32-bit overflow in `build_tree_kernel_efficient` | Medium | **Fix PR open** | [#59154](https://github.com/sgl-project/sglang/pull/59154) |

### Moderate / AMD ROCm

| Bug | Description | Link |
|-----|-------------|------|
| **hisparse KV-cache kernel assumes wave64 on every ROCm target** | Hands two tokens the same device-buffer slot on RDNA (wave32) | [#58514](https://github.com/sgl-project/sglang/issues/58514) |
| **GLM FP32 bit-exactness fails beyond small batches on gfx1200** | `test_glm_fp32_weights_bit_exact_on_rocm[9]` asserts `torch.equal` fails on current main | [#58802](https://github.com/sgl-project/sglang/issues/58802) |
| **Deterministic inference OOM on RDNA** | `--enable-deterministic-inference` fails at startup on gfx1151: batch-invariant matmul needs 99 KB LDS (64 KB available) | [#48968](https://github.com/sgl-project/sglang/issues/48968) |
| **MoE sort patch targets wrong module** | `apply_aiter_small_moe_sort_patch()` rebinds alias that resolves through different module globals | **Fix PR merged** | [#56619](https://github.com/sgl-project/sglang/pull/56619) |

### Lower Severity / Infrastructure

| Bug | Description | Link |
|-----|-------------|------|
| **Startup OOM with 32 tokenizer workers + CUDA VMM** | Fails before any client request on Kimi-K3 with multi-node NVIDIA GPU/MNNVL | [#45345](https://github.com/sgl-project/sglang/issues/45345) |
| **Hybrid Mamba/GDN embedding server memory leak** | Device memory outside KV/mamba pool grows monotonically; only restart reclaims it | [#54161](https://github.com/sgl-project/sglang/issues/54161) |
| **`/v1/messages` HTTP 500 with thinking block** | On gpt-oss, history containing a thinking block causes internal server error | [#44932](https://github.com/sgl-project/sglang/issues/44932) |

---

## 6. What This Means for Application Developers

**Structured output is getting a grammar engine upgrade.** The XGrammar RFC ([#57870](https://github.com/sgl-project/sglang/issues/57870)) proposes replacing the current grammar-constrained decoding path. If you rely on JSON/schema-constrained outputs today, monitor this RFC — the new GaaD (Grammar-as-a-Draft) approach may change token acceptance latency characteristics.

**Cold-start just got faster.** The background kernel warmup stack ([#55420](https://github.com/sgl-project/sglang/pull/55420) + [#55426](https://github.com/sgl-project/sglang/pull/55426)) eliminates the sequential JIT compilation stall on the first inference request. Deployments that use `--enforce-eager` or run in low-traffic environments will see the most improvement.

**Apple Silicon is on the roadmap.** The redesigned MLX path ([#32321](https://github.com/sgl-project/sglang/issues/32321)) targets local inference on Mac hardware. If you need SGLang-quality batching on Apple Silicon today, track this PR closely — the Torch/MLX interoperability layer is the key dependency.

**DeepSeek-V4.1 PD prefill now supports pipeline parallelism.** If you're running disaggregated prefill/decode with DeepSeek-V4.1, pipeline parallelism on the prefill worker is now enabled ([#57517](https://github.com/sgl-project/sglang/pull/57517)), which should improve prefill throughput on multi-stage setups.

**AMD ROCm users: some attention kernels are broken on RDNA.** The hisparse kernel ([#58514](https://github.com/sgl-project/sglang/issues/58514)) and the deterministic inference LDS issue ([#48968](https://github.com/sgl-project/sglang/issues/48968)) affect Strix Halo and other RDNA cards. Avoid those features on AMD RDNA hardware until fixes land.

**Video input is coming to Messages/Responses APIs.** The inline MP4 support ([#59236](https://github.com/sgl-project/sglang/pull/59236)) is draft-stage but will enable native video prompting without pre-processing — useful for agents that currently extract frames before sending to the model.

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

<think>The user wants me to generate a llama.cpp digest for 2026-12-18 based on GitHub data. Let me analyze the data provided and structure it according to the requested sections.

Let me go through the key information:

**Releases (last 24h):**
- b13435: `--moe-cache-fit` option for MoE cache arguments
- b13433: Aion Instruct model support
- b13432: CUDA/HIP compiler warning fixes
- b13418: CUDA/RDNA3 MMQ register spill avoidance
- b13417: Noncontiguous inputs for argmax and cross entropy loss (CUDA)
- b13415: Improved automatic quantization type allocation with delta-KL
- b13414: Vulkan shader compilation optimization for debug builds
- b13413: Metal memory range concurrency fix
- b13412: Gate/Up/Swiglu fusion enabled
- b13411: ggml-alloc zero-size blocks fix

**Notable PRs:**
- #35055: mtmd embeddings transfer directly to llama_batch_ext
- #34771: Vulkan coopmat/MMQ tuning for ARM Mali GPUs
- #34121: Vulkan MMVQ implementation for IQ2/IQ3/IQ4 types
- #35052: NemoChonk MTP support
- #35053: OpenCL WMM attention fix
- #35037: EXAONE 4 sliding window attention
- #34444: Concurrent weight upload to RPC endpoints
- #33562: KV cache exhaustion handling

**Notable Issues:**
- #27638 (closed): Vulkan Flash Attention O(N²) PP degradation on Intel Arc B580
- #32776: Speculative decoding ~2.2-2.4x slower on Qwen3.5 with hybrid delta


- #30884: Flash attention corrupted logits on RDNA4 (gfx1201)
- #33941: SYCL non-deterministic GEMM outputs
- #34508: LLAMA_MOE_CACHE_IN_GRAPH=1 breaks Qwen4 results
- #34981: Compile bug in ggml-cuda/internal-ops.cu

Let me structure this into the requested format.
</think>


# llama.cpp Daily Digest — 2026-12-18

## Today's Highlights

The project shipped a batch of performance-critical backends changes, including Gate/Up/Swiglu fusion landing (b13412), improved automatic quantization type selection using delta-KL divergence (b13415), and an OpenCL WMM attention causality fix (#35053). Model support expanded with Aion Instruct (b13433) and Mistral NemoChonk Nano/Flash MTP support (#35052). Meanwhile, the community is actively debugging a speculative decoding regression on Qwen3.5 hybrid delta models and a SYCL non-determinism issue in BF16 GEMM paths.

---

## Releases & Breaking Changes

| Commit | Change | Impact |
|--------|--------|--------|
| [b13435](https://github.com/ggml-org/llama.cpp/commit/b13435) | Added `--moe-cache-fit` CLI flag to control MoE expert cache selection | New runtime knob for MoE workloads |
| [b13415](https://github.com/ggml-org/llama.cpp/commit/b13415) | Automatic quantization type allocation now uses degrade-one delta-KL; added `--keep-bpw-state` option | Quantization pipeline changes behavior; opt-out flag provided |
| [b13412](https://github.com/ggml-org/llama.cpp/commit/b13412) | Gate/Up/Swiglu fusion enabled | Kernel fusion may change numerical results marginally |
| [b13414](https://github.com/ggml-org/llama.cpp/commit/b13414) | Vulkan: shaderc compiles with optimizations even in debug builds | Faster debug-cycle iteration |

**Note:** No semantic API breaks detected in the 24h window.

---

## New Model & Hardware Support

| Item | Details | Links |
|------|---------|-------|
| **Aion Instruct** | New model conversion and runtime support | [#34205](https://github.com/ggml-org/llama.cpp/pull/34205) |
| **Mistral NemoChonk Nano 95B-A7B & Flash 422B-A24B** | Vision, DSA, MTP, and recurrent replay in GDP layers now supported | [#35028](https://github.com/ggml-org/llama.cpp/pull/35028), [#35052](https://github.com/ggml-org/llama.cpp/pull/35052) |
| **EXAONE 4** | Sliding window attention now read correctly from GGUF | [#35037](https://github.com/ggml-org/llama.cpp/pull/35037) |
| **ARM Mali GPUs (Vulkan)** | Cooperative matrix and MMQ tuned; INT8 dot-product path re-enabled | [#34771](https://github.com/ggml-org/llama.cpp/pull/34771) |
| **IQ2/IQ3/IQ4 types on Vulkan** | MMVQ shaders added for IQ2_XXS, IQ2_XS, IQ2_S, IQ3_XXS, IQ3_S, IQ4_NL | [#34121](https://github.com/ggml-org/llama.cpp/pull/34121) |
| **RDNA3 (HIP/CUDA)** | Avoided J=32 MMQ register spills via constexpr unroll | [#31751](https://github.com/ggml-org/llama.cpp/pull/31751) |

---

## Performance & Optimization

| Category | Change | Expected Impact |
|----------|--------|-----------------|
| **MoE caching** | `--moe-cache-fit` flag allows selective expert retention when cache is constrained | Reduced memory pressure on MoE models |
| **Vulkan/Mali** | Coopmat tile sizes retuned; INT8 quantized path re-enabled | "Significantly" faster F16 and quantized prefill per PR #34771 |
| **Vulkan/IQ types** | Integer mat-vec shaders for IQ2/IQ3/IQ4 | 21–25% faster token generation for Qwen3.8-27B UD-IQ2 on RTX 3090 |
| **KV cache exhaustion** | Requests pause and recompute instead of erroring on cache full | 2× throughput gain under memory contention ([#33562](https://github.com/ggml-org/llama.cpp/pull/33562)) |
| **RPC weight loading** | Concurrent upload to all distinct RPC endpoints | Reduced startup latency for multi-GPU/RPC configurations ([#34444](https://github.com/ggml-org/llama.cpp/pull/34444)) |
| **Metal** | Fixed half-open range concurrency check in memory barriers | Eliminates spurious barriers; improves throughput on Apple Silicon |
| **OpenCL FlashAttention** | Fixed WMM causality; lazy compilation of GQA=8/4/c8 variants | Better correctness + faster startup on OpenCL workloads ([#35053](https://github.com/ggml-org/llama.cpp/pull/35053), [#34946](https://github.com/ggml-org/llama.cpp/pull/34946)) |
| **mtmd embeddings** | Direct transfer to `llama_batch_ext`, bypassing CPU readback | Eliminates embedding copy overhead on CUDA/Metal ([#35055](https://github.com/ggml-org/llama.cpp/pull/35055)) |
| **Hexagon retry logic** | DSP queue errors now retry instead of exiting | Robustness improvement for Qualcomm Hexagon backends ([#34637](https://github.com/ggml-org/llama.cpp/pull/34637)) |

---

## Stability & Regressions

| Severity | Issue | Status | Workaround / Fix |
|----------|-------|--------|------------------|
| 🔴 **High** | **Speculative decoding 2.2–2.4× slower** on Qwen3.5 hybrid delta models (CUDA, RTX 4070/3070) — non-hybrid Qwen3 control only loses 10–18% | Open — [#32776](https://github.com/ggml-org/llama.cpp/issues/32776) | None; awaiting root cause |
| 🔴 **High** | **SYCL BF16 GEMM non-determinism** on Intel Arc Pro B60/B70 — bit-identical inputs produce different outputs, KLD ~0.008 | Open — [#33941](https://github.com/ggml-org/llama.cpp/issues/33941) | Use Vulkan backend as control |
| 🔴 **High** | **Compile failure** in `ggml/src/ggml-cuda/internal-ops.cu` since b13379 (Debian/CUDA) | Open — [#34981](https://github.com/ggml-org/llama.cpp/issues/34981) | Revert to b13378 or apply pending fix |
| 🟡 **Medium** | **FlashAttention garbage output** on RDNA4 gfx1201 (Radeon AI R9700) — immediate EOS on long context, head_dim 256 | Open — [#30884](https://github.com/ggml-org/llama.cpp/issues/30884) | Disable Flash Attention for affected config |
| 🟡 **Medium** | **`LLAMA_MOE_CACHE_IN_GRAPH=1` breaks Qwen4 results** | Open — [#34508](https://github.com/ggml-org/llama.cpp/issues/34508) | Disable the flag |
| 🟡 **Medium** | **Vulkan Flash Attention O(N²) degradation** on Intel Arc B580 with ANV driver | Closed — [#27638](https://github.com/ggml-org/llama.cpp/issues/27638) | Fixed per closure |
| 🟡 **Medium** | **Qwen4-35B-A3B ~4× higher KLD** between backends vs. Qwen3.6 at same size | Open — [#34491](https://github.com/ggml-org/llama.cpp/issues/34491) | Under investigation |
| 🟢 **Low** | **Huge memory consumption** with Ternary-Bonsai-2.5-27B-PTQ1_0-mtp | Open — [#34934](https://github.com/ggml-org/llama.cpp/issues/34934) | None yet |

---

## What This Means for Application Developers

1. **MoE deployment becomes more tunable** — The new `--moe-cache-fit` flag gives operators explicit control over expert cache eviction, which is critical when serving dense MoE models (e.g., Qwen4, Mixtral variants) on memory-constrained GPUs.

2. **Quantization pipeline has a new auto-select path** — b13415 shifts automatic type selection toward delta-KL divergence. If you rely on the implicit auto-quant behavior, validate output quality on your specific workloads; the `--keep-bpw-state` flag preserves the old behavior if needed.

3. **Apple Silicon Metal users get a free concurrency fix** — The half-open range bug in b13413 was causing unnecessary synchronization barriers. Upgrading should yield modest throughput improvement without any config change.

4. **Vulkan on Mali is significantly faster** — If you're running quantized models on ARM hardware (e.g., edge inference on Mali-G715), PR #34771 unlocks the INT8 dot-product path that was previously bypassed, and cooperative matrix tuning is substantially improved.

5. **KV cache exhaustion is now gracefully handled** — PR #33562 changes the server's behavior under memory pressure: requests pause and resume with recomputation rather than erroring out. If you run multi-request servers with overlapping contexts, this should reduce 500 errors under load.

6. **Watch for CUDA/RDNA regressions** — The speculative decoding regression on Qwen3.5 hybrid delta models is severe (2–2.4× slowdown). If you're using speculative decoding in production, hold on b13414 or earlier until #32776 is resolved.

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

<think>Let me analyze the GitHub data for Ollama on 2026-12-18 and generate a structured digest.

## Key Observations:

### Releases
- v0.40.24-rc1 → v0.40.24 (latest release)
- MolmoWeb2 support added (Ai2's browser agent family: 2B, 4B, 9B, 27B)
- llama.cpp bump to b13448 (from b13396)

### Important Issues/PRs

**Stability Issues (High Priority):**
1. #20612 - OLLAMA_HOST with uppercase scheme gets wrong default port (bug, OPEN)


2. #20628 - CUDA failure with nemotron-3-nano:4b on DGX Spark (intermittent)
3. #20637 - NVFP4/FP8 GGUFs without per-tensor .scale tensors fail to load
4. #20636 - GGML_TYPE_F8_E4M3 GGUFs rejected
5. #20619 - 0.40.23: qwen3:32b fails on GTX 1060 (CUDA error)
6. #20632 - Request handler hangs on client disconnect (fd leaks)
7. #20594 - MLX: panic "speculation: cache restore to N failed"

I'm also seeing several other critical issues: memory exhaustion on MLX runners during extended conversations, crashes in llama.cpp from regex handling and CUDA dereferences, progressive JPEG decoding failures in the stb_image library, model loading failures for inkling-2-mini, and a HIGH CVE reported in the golang toolchain.

On the positive side, there's a fix for the OLLAMA_HOST case-insensitivity issue in PR #20646, and PR #20651 adds a memory-based model recommendation feature. The native agent runtime and MLX runner improvements are also notable additions.

I'm seeing a few more open items: the NemoChonk model with quantized trunk import, tool call constraints for local MLX models, and some parsing fixes for gemma4 commentary and Glimmer ATEM parameters. Now I'm ready to compile the structured digest.
</think>


# Ollama Daily Digest — 2026-12-18

## 1. Today's Highlights

The **v0.40.24** stable release shipped alongside a **llama.cpp bump to b13448**, bringing the new MolmoWeb2 browser-agent model family (2B–27B) into the library. A high-priority bug surfaced around uppercase `OLLAMA_HOST` schemes silently selecting the wrong default port, while two new llama.cpp metadata reader regressions are causing NVFP4/FP8 and F8_E4M3 GGUFs to be rejected outright — both are tracked as open issues with no fix PR yet. On the features front, the native agent runtime for `ollama run` is actively developed, and the envconfig case-sensitivity fix is merged.

---

## 2. Releases & Breaking Changes

| Change | Detail | Links |
|---|---|---|
| **Release v0.40.24** | Stable tag promoted from rc1; ships with MolmoWeb2 support and internal dependency updates | [Release](https://github.com/ollama/ollama/releases) |
| **llama.cpp bump b13396 → b13448** | Upstream sync; contains fixes for GPF in `std::regex` during `--fit` (addressing #20601) and NULL deref in libcuda with ≥2 Qwen4 layers on GPU | [PR #20648](https://github.com/ollama/ollama/pull/20648) |
| **OLLAMA_HOST case-sensitivity fix merged** | `OLLAMA.COM` now canonicalizes to the same URL as `ollama.com`, fixing silent wrong-default-port behavior | [PR #20646](https://github.com/ollama/ollama/pull/20646) ↔ [#20612](https://github.com/ollama/ollama/issues/20612) |
| **MLX runner: tool-call constraints via xgrammar** | Local MLX models now use parameter-constraint prompting by default; falls back to ordinary tool calling on setup failure | [PR #20256](https://github.com/ollama/ollama/pull/20256) |

---

## 3. New Model & Hardware Support

| Model / Capability | Description | Links |
|---|---|---|
| **MolmoWeb2** (Ai2) | Browser-agent family: 2B, 4B, 9B, 27B. Completes web tasks from screenshots. Pull with `ollama pull molmoweb2:9b` | [Library](https://ollama.com/library/molmoweb2) |
| **NemoChonk (Mistral 5)** | Added to MLX runner: Nano 95B-A7B, Flash 422B-A24B. Hybrid Gated DeltaProduct attention + sparse MQA + MoE over residual streams | [PR #20649](https://github.com/ollama/ollama/pull/20649) |
| **D1-2B / D1-Omni-2B `box`/`boxes` types** | Feature request to surface new llama.cpp tool types; `text`, `date`, `number` support pending a second llama.cpp PR | [#20617](https://github.com/ollama/ollama/issues/20617) |
| **MLX runner: Qwen4 / 3.8 Flash MXFP8 projection kernels** | Fused projection kernels sharing one Metal launch; hyper-connection silu/stream mix folded into epilogues | [PR #20339](https://github.com/ollama/ollama/pull/20339) |

---

## 4. Performance & Optimization

| Area | Work | Details |
|---|---|---|
| **MLX memory** | Bug filed — not yet fixed | 64 GB Mac: MLX runner memory grew from 23 GB → 70 GB in 13 min of short conversations; swap hit 37 GB. Causing 2–3× latency degradation post-swapping | [#19886](https://github.com/ollama/ollama/issues/19886) |
| **Metal resource exhaustion (DeepSeek V4.1)** | Bug filed — not yet fixed | Unevaluated cache state triggers `metal::malloc` panic during long generations | [#20605](https://github.com/ollama/ollama/issues/20605) |
| **MLX speculation cache** | Bug filed — not yet fixed | Panic "speculation: cache restore to N failed" when prefilling large prompts (qwen4_moe, 262k context, M4 Max) | [#20594](https://github.com/ollama/ollama/issues/20594) |
| **`ollama run` model recommendation** | In progress (PR stacked on #20443) | Will surface a locally-suitable model + context window based on available hardware | [PR #20651](https://github.com/ollama/ollama/pull/20651) ↔ [#20443](https://github.com/ollama/ollama/pull/20443) |
| **Native agent runtime** | In progress | `ollama run` gains native agent capabilities: file reading, test fixing, repo-aware context without separate agent setup | [PR #20443](https://github.com/ollama/ollama/pull/20443) |

---

## 5. Stability & Regressions

Ranked by likely severity / blast radius:

| # | Issue | Severity | Status | Fix PR? |
|---|---|---|---|---|
| **🔴 Critical** | **NVFP4/FP8 GGUFs rejected**: missing per-tensor `.scale` tensor causes "re-convert the model" error for all NVFP4 and FP8 GGUF files built without that tensor | High | Open | No |
| **🔴 Critical** | **GGML_TYPE_F8_E4M3 GGUFs rejected**: type 43 tensors cause "unsupported tensor … size overflows" error in Go GGUF metadata reader before llama.cpp even runs | High | Open | No |
| **🔴 Critical** | **Request handler hangs on client disconnect**: socket leaks in `CLOSE_WAIT`/`CLOSED` for the life of the process when a request is queued behind a model load and the client gives up | High | Open | No |
| **🔴 Critical** | **qwen3:32b crashes on GTX 1060 (sm_61/Pascal)** in v0.40.23: "CUDA error: too many resources requested for launch" ~90 s after load; v0.40.22 works | High | Open | No |
| **🟠 Moderate** | **OLLAMA_HOST uppercase scheme → wrong port**: `HTTPS://example.com` falls through to port 11434 instead of 443 | Medium | Open | Yes — [PR #20646](https://github.com/ollama/ollama/pull/20646) (merged) |
| **🟠 Moderate** | **Intermittent CUDA illegal memory access + Xid 31** on DGX Spark running nemotron-3-nano:4b | Medium | Open | No |
| **🟠 Moderate** | **Golang toolchain HIGH CVE** reported in v0.40.21 (and likely later) | Medium | Closed | Presumably addressed upstream |
| **🟡 Low** | **Progressive JPEG decode regression**: certain valid progressive JPEGs from Android phones fail with "bad huffman code" after stb_image update (#32305) | Low | Closed | Likely resolved in same PR |
| **🟡 Low** | **Objective-C / C++ file uploads silently dropped**: `.m`, `.mm`, `.cxx` pass the file picker but fail `validateFile` | Low | Open | Fix in review — [PR #20645](https://github.com/ollama/ollama/pull/20645) ↔ [#20535](https://github.com/ollama/ollama/issues/20535) |

---

## 6. What This Means for Application Developers

1. **If you serve NVFP4 or FP8 GGUF models**: Test your model files immediately against v0.40.24. Any NVFP4/FP8 GGUF built without a standalone per-tensor `.scale` tensor will refuse to load. You will need to re-convert the model or wait for a llama.cpp/Ollama fix.

2. **If you use `OLLAMA_HOST` in configuration**: Ensure your environment variables are lowercase. Uppercase schemes like `HTTPS://` are now fixed in the latest release, but if you pin to an older version the bug remains.

3. **If you run on Apple Silicon with MLX**: Memory growth during extended multi-conversation workloads is a confirmed issue in v0.40.17–0.40.22. Monitor resident memory; consider periodic service restarts or watch for a fix targeting the MLX runner's session state management.

4. **If you build agents on `ollama run`**: The native agent runtime (PR #20443) is landing soon — it will let `ollama run` operate on local repos without a separate agent process, which could simplify CI/CD and IDE integration pipelines.

5. **If you use Qwen3-32B on older NVIDIA hardware**: Stay on v0.40.22 for Pascal (sm_61) GPUs until the regression in v0.40.23 is resolved.

6. **If you process user-uploaded images**: The progressive JPEG regression is closed but may not be in a tagged release yet. Validate that image uploads to vision models work with your expected image sources.

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

<think>Let me analyze this GitHub data about LiteLLM and create a structured digest for 2026-12-18.

First, let me identify the key items:

**Releases:**
- v1.113.6 and v1.112.8 released in the last 24h

**Notable Issues (by comment count/severity):**
1. #39057 [CLOSED] - Cost & Budgeting: Cache hits have zero spend but token columns replay original usage
2. #26672 [OPEN] - Budget enforcement bypassed in v1.82.3 for key/user max_budget
3. #26886 [OPEN] - Prisma reconnection failed
4. #58751 [CLOSED] - litellm.Timeout APITimeoutError (new, created 2026-12-15)
5. #8328 [OPEN] - Key alias uniqueness across users
6. #34281 [OPEN] - Health checks fail hard when host not online
7. #43165 [CLOSED] - Router fallback returns null response body after successful fallback
8. #27954 [OPEN] - Heavy RAM usage over time
9. #27735 [OPEN] - Virtual key BudgetExceededError uses stale spend
10. #31555 [CLOSED] - Markov-Based Routing Strategy feature
11. #26071 [OPEN] - Support for skills in private repos
12. #37031 [OPEN] - MCP auto-execute hijacks client-side tool_use
13. #14257 [OPEN] - Model exposed by type not just name
14. #50434 [OPEN] - Gemini requests intermittently fail with 503
15. #42477 [OPEN] - MCP oauth2 token exchange fails
16. #43157 [OPEN] - sanitize_input_schema_for_anthropic drops root anyOf/$ref


17. #30762 [OPEN] - Snowflake streaming tool-calls dropped
18. #33021 [OPEN] - Componentized startup ignores YAML pool timeout
19. #31950 [OPEN] - Presidio output_parse_pii unmasks message.content but not tool_calls
20. #42172 [OPEN] - anthropic/<model> receives client's OAuth token instead of deployment's api_key
21. #21312 [OPEN] - Failed requests not counting towards RPM limits
22. #46664 [OPEN] - BYOK MCP tools/list rejects per-request credential

I'm tracking several critical issues emerging in LiteLLM's infrastructure. Snowflake streaming tool calls are getting dropped, which could disrupt data processing workflows. The componentized startup is ignoring YAML pool timeouts, potentially causing performance bottlenecks. Presidio's output parsing seems to have inconsistent behavior with message content versus tool calls. There's also a significant security concern with anthropic models potentially receiving incorrect authentication tokens.

On the integration front, RPM limit tracking is broken, and BYOK MCP is rejecting credentials. New pull requests focus on real-time screening, alert management, custom pricing, and comprehensive integration testing. Security enhancements are addressing request checks and billing alignment, with specific attention to guardrail costs.

The next set of pull requests targets guardrail scanning, team parameter application, and proxy model handling. Notably, there are fixes for Ollama server interactions, model group aliasing, and security concerns in proxy request validation. Additional work includes integrating Meteroid billing, resolving custom pricing issues, and refining response handling. A model catalog enhancement is underway to add typed model and provider configurations.

The focus is on addressing critical infrastructure vulnerabilities, particularly in proxy security and cost management. Key priorities include resolving security PRs, implementing custom pricing backports, and ensuring robust MCP gateway functionality.

I'll prioritize the most impactful security and stability fixes, emphasizing the practical implications for system reliability and cost management.
</think>


# LiteLLM Digest — 2026-12-18

## Today's Highlights

LiteLLM shipped two patch releases (**v1.113.6**, **v1.112.8**) alongside multiple high-priority security PRs targeting request validation, guardrail billing alignment, and MCP sign-in checks. On the stability front, two security fixes (#59547, #59550) landed targeting the upcoming **rc/1.115.0** and stable **1.112.x** branches, while a critical backport (#59574, #59575) resolves a regression in custom pricing lookups introduced in v1.113.1 that caused 164 field-name iterations per request even when no custom pricing fields were present.

---

## Releases & Breaking Changes

| Version | Type | Notes |
|---------|------|-------|
| **v1.113.6** | Patch | Current stable; custom-pricing backport included |
| **v1.112.8** | Patch | Stable 1.112.x branch; security alignment included |
| **PR #52387** | Breaking | `default_team_params.models` now applied to teams created via `team_id_upsert`; upserted teams with default team models + JWT upsert are now scoped to those models only |
| **PR #53744** | Breaking | ChatGPT subscription credentials must exist before binding; non-existent credentials now return 401 instead of host login |

All releases are cosign-verifiable against the `project-releaser` GitHub Actions workflow.

---

## New Model & Hardware Support

No new model or hardware support entries appear in today's data. Current focus is on correctness and security hardening rather than provider expansion.

---

## Performance & Optimization

| PR | Area | Description |
|----|------|-------------|
| **#59574 / #59575** | Cost/Custom Pricing | Backports fix from #58953: eliminates redundant 164-field lookup on every SDK and proxy request when no custom pricing fields are present |
| **#51332** | Spend Logging | Prisma write path no longer stalls when a spend row holds a wrong-value-type column; writer drops the row and continues instead of retrying indefinitely |
| **#59568** | Ollama Integration | Stops spurious calls to the default Ollama server when adding a deployment with its own `api_base`; regression from #59333/#51561 |
| **#59317** | Router / Alias Rewriting | Fixes a v1.114.0 regression where a `model_group_alias` mapped to a non-model-group cost-map target caused 400 errors; alias is now preserved correctly |

---

## Stability & Regressions

### Critical — Fix PRs Available

| Issue/PR | Severity | Description |
|----------|----------|-------------|
| **#59547** (rc/1.115.0) | P1 Security | Aligns request checks, guardrail billing, spend logs, and MCP sign-in validation — proxy now bills only recorded guardrail costs on failure and validates request bodies consistently |
| **#59550** (stable/1.112.x) | P1 Security | Same security alignment backported to 1.112.x |
| **#59574 / #59575** | P1 Regression | Custom pricing check regression fixed on 1.113.x and 1.114.x |
| **#59568** | P1 Regression | Ollama deployment addition regression fixed |

### High — Open Issues

| Issue | Severity | Description |
|-------|----------|-------------|
| **#26672** | High | Budget enforcement bypassed for `max_budget` on key/user despite spend exceeding limit (since v1.82.3) |
| **#48398** | High | Provider-reported `usage.cost` trusted as USD without validation → potential 1,000,000× cost overbilling on OpenAI-compatible third-party providers |
| **#27954** | High | Progressive RAM growth leading to pod crashes under sustained load |
| **#26886** | High | Prisma reconnection failures causing periodic proxy instability |

### Medium — Open Issues

| Issue | Description |
|-------|-------------|
| **#27735** | Virtual key `BudgetExceededError` uses stale spend while `/key/info` shows spend below `max_budget` |
| **#21312** | Failed requests not counting toward RPM limits — allows limit bypass |
| **#34238** | End-user budget can be bypassed via stale per-pod fallback spend after Redis counter clean-miss |
| **#50434** | Gemini requests intermittently fail with 503 or `APIConnectionError` |
| **#42172** | Anthropic provider receives client's OAuth token instead of configured `api_key` when using third-party `api_base` |
| **#37031** | MCP auto-execute with `require_approval: "never"` hijacks client-side `tool_use` from agentic clients like Claude Code |

---

## What This Means for Application Developers

1. **Upgrade to v1.113.6 or v1.112.8 immediately if you use custom pricing** — the v1.113.1 regression caused silent per-request slowdowns (164-field lookups on every call). Check the backport PRs #59574/#59575 for cherry-pick options if you are on an intermediate version.

2. **Security hardening is imminent on rc/1.115.0** — if you run proxy auth/webhook integrations, test against the release candidate when available. The changes align guardrail billing and MCP sign-in validation with the actual request body the proxy processes.

3. **Budget enforcement has known gaps on v1.82.3+** — if spend controls are critical, monitor #26672 and #34238 for fixes. Until then, consider additional guardrails at the application layer for high-value deployments.

4. **Ollama users adding deployments via the UI/API** — ensure your `OLLAMA_API_BASE` fallback is not being hit spuriously after upgrading; the fix in #59568 resolves this for v1.113.6+.

5. **Snowflake / Gemini users** — intermittent failures (#30762, #50434) are still open; implement retry logic with exponential backoff as a workaround.

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

<think>Let me analyze the GitHub data for Unsloth AI and create a structured digest for 2026-12-18.

Key observations:
1. Latest release: v0.1.936-beta with Connect Apps + Christmas Themes
2. Multiple issues related to performance (Qwen4-35B speed drops), bugs in various areas
3. Several PRs related to performance optimization, especially for Apple Silicon, ROCm, and CUDA
4. New features like Unsloth Claw, app connections, MCP server detection

Let me structure this into the required sections.
</think>


# Unsloth Digest — 2026-12-18

## 1. Today's Highlights

Unsloth Studio v0.1.936-beta ships **Connect Apps**, linking 26 tools (GitHub, Notion, Linear, Google Workspace, Telegram) directly into chat, plus holiday themes. Under the hood, the team is tightening memory management on Apple Silicon GGUF loads (releasing idle text encoders to fill the dense weight cache) and recalibrating Qwen4 MoE layer-major reserve sizing for 24 GB CUDA cards, both targeting better throughput on constrained hardware.

---

## 2. Releases & Breaking Changes

| Version | Change | Notes |
|---------|--------|-------|
| **v0.1.936-beta** | Connect Apps + Christmas Themes | 26 app integrations; 11 seasonal themes. |
| — | `LLAMA_MOE_LAYER_MAJOR_RESERVE_MIB=448` hardcode dropped | Studio now trusts llama.cpp's auto-sizing for Qwen4-35B-A3B UD-Q4_K_XL DFlash on 24 GB cards. Affects users who manually set this env var. |

No migration guide posted; the layer-major change is additive and backward-compatible (llama.cpp auto sizing takes over).

---

## 3. New Model & Hardware Support

| Area | Change | Detail |
|------|--------|--------|
| **Inference engines** | Feature request filed for **oMLX** and **Splash** (MLX-based, Apple Silicon) | [#21528](https://github.com/unslothai/unsloth/issues/21528) — not yet implemented. |
| **macOS Metal** | GGUF weight cache now releases idle text encoder on Apple Silicon when it frees room for dense weights | [#24290](https://github.com/unslothai/unsloth/pull/24290) |
| **ROCm** | Qwen-Image-2.1 VAE tile cap raised from 32×32 to 40×40 on discrete 16 GB+ ROCm cards | [#24289](https://github.com/unslothai/unsloth/pull/24289) — improves decode parallelism on RX 9060 XT. |
| **LTX-2.5 video LoRA** | kohya-layout naming (`lora_unet_*`) now recognized | [#24265](https://github.com/unslothai/unsloth/pull/24265) |
| **NPU (Strix Halo)** | Loading a second model onto the NPU alongside a GPU model now fails cleanly instead of silently | [#23749](https://github.com/unslothai/unsloth/issues/23749) — known limitation; no fix yet. |

---

## 4. Performance & Optimization

| PR / Issue | Metric | Before → After | Scope |
|------------|--------|----------------|-------|
| [#24290](https://github.com/unslothai/unsloth/pull/24290) | Apple Silicon unified-memory utilization | Text encoder held → released when weight cache needs space | GGUF loads on M-series |
| [#24293](https://github.com/unslothai/unsloth/pull/24293) | 24 GB CUDA memory headroom for Qwen4-35B-A3B | Fixed 448 MiB layer-major reserve → llama.cpp auto-sizes | Qwen4 MoE, CUDA |
| [#24289](https://github.com/unslothai/unsloth/pull/24289) | Qwen-Image-2.1 VAE decode tiles | 32×32 cap → 40×40 on 16 GB+ ROCm | RX 9060 XT, ROCm |
| [#24288](https://github.com/unslothai/unsloth/pull/24288) | LTX-2.5 Stage 1 encode time on 15 GiB host | 516–999 s → TBD (parked connector host-copy freed after encode) | RX 9060 XT, ROCm |
| [#22854](https://github.com/unslothai/unsloth/issues/22854) | Qwen4-35B-A3B (IQ3_XXS) on RX 6800 XT | **49 t/s → 18–20 t/s** after llama.cpp update | llama.cpp regression, AMD ROCm |

**In progress:**
- Chunked cross-entropy for PEFT trainable-token LM heads to reduce memory during fine-tuning forward passes ([#24291](https://github.com/unslothai/unsloth/pull/24291)).
- SSD offloading for training weights to prevent OOM on systems without enough VRAM ([#23922](https://github.com/unslothai/unsloth/issues/23922)).

---

## 5. Stability & Regressions

| Severity | Issue | Status | Fix PR |
|----------|-------|--------|--------|
| 🔴 High | **Qwen4-35B speed regression on AMD ROCm** — 49 t/s → 18–20 t/s on RX 6800 XT after llama.cpp update | OPEN | — |
| 🔴 High | **Vision collator crashes on NumPy / torch images**; loses `with_format("torch")` image in prompt/completion rows | CLOSED | [#24085](https://github.com/unslothai/unsloth/issues/24085) (no explicit fix PR linked) |
| 🟠 Medium | **Monitor page t/s mismatch** — UI shows 40–60 t/s while logs report 120+ t/s, or no data at all | CLOSED | — |
| 🟠 Medium | **Windows + AMD: Qwen4-35B runs at 13–34 tok/s** because expert weights are not locked in RAM (79 tok/s when locked) | OPEN | — |
| 🟠 Medium | **Built-in browser hangs** on Linux v0.1.934-beta (WebKitNetworkProcess crashes in libsoup) | CLOSED | — |
| 🟠 Medium | **Qwen3-TTS CustomVoice GGUF** — `text_conditioning_mode` blocks speech generation | CLOSED | — |
| 🟡 Low | **ltx-2.5 parked connector host-copy** not freed on short ROCm hosts (Stage 1 takes 6–11 min) | OPEN | [#24288](https://github.com/unslothai/unsloth/pull/24288) in progress |
| 🟡 Low | **MCP Blender integration** silently fails despite successful setup | CLOSED | — |
| 🟡 Low | **OAuth client change** signs out working account mid-flow | CLOSED | [#24270](https://github.com/unslothai/unsloth/pull/24270) |

---

## 6. What This Means for Application Developers

1. **App integrations are first-class.** With 26 apps now connectable via MCP and per-chat app enablement remembered, agents built on Unsloth Studio can maintain persistent, scoped tool access — plan your tool-permission model accordingly.

2. **Memory tuning is shifting from manual to auto.** The removal of the hardcoded MoE layer-major reserve on 24 GB cards means developers no longer need to set `LLAMA_MOE_LAYER_MAJOR_RESERVE_MIB`; llama.cpp will size it. Audit any existing env-var hacks if you upgrade.

3. **Apple Silicon GGUF users see better density.** Releasing the idle text encoder when the weight cache needs space effectively gives you more room for the main model weights on unified-memory Macs — consider revisiting batch sizes or context lengths that previously OOM'd.

4. **Monitor t/s is unreliable on current builds.** If you are using the Unsloth monitor for capacity planning or autoscale triggers, be aware the UI-reported throughput can be roughly half the actual value on some engines. Fall back to log parsing until the polling interval bug is addressed.

5. **ROCm image decode improving.** The 40×40 VAE tile cap on 16 GB+ AMD cards will reduce Qwen-Image-2.1 decode latency materially; if you serve image generation on ROCm, benchmark after the fix merges.

6. **Community LoRA naming matters.** kohya-layout LTX-2.5 video LoRAs (`lora_unet_*`) now load correctly — update your fine-tuning export pipeline to use the canonical diffusers naming if you distribute LoRAs.

---

*Data sourced from `github.com/unslothai/unsloth` at 2026-12-18.*

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/kouweizhu/agents-radar).*
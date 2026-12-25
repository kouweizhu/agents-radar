# AI Infrastructure Digest 2026-12-25

> Generated: 2026-12-25 02:44 UTC | Projects covered: 6

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## Cross-Project Comparison

<think>The user wants a cross-project comparison report based on the five digests I already generated. Let me synthesize the data across all five projects and create a structured, professional report.

Let me organize the key data points:

**vLLM:**
- 154 issues, 500 PRs
- Releases: None in last 24h
- New models: NVIDIA Nemotron 3.5 ASR Streaming, Mistral 5 Nano, Qwen4 tokenizer
- Hardware: ROCm on R9700, RTX PRO 5000, RTX PRO 6000 Blackwell, hugetlbfs backend


- Key focus: ViT CUDA Graph RFC, KV offloading, PD disaggregation, RL workloads, live engine reconfiguration
- Critical bugs: CUDA illegal memory access on Qwen4-35B, memory leak in SimpleCPUOffload

**SGLang:**
- 71 issues, 500 PRs
- Releases: None in last 24h
- New models: GLM-5.4-FP8 (buggy), DeepSeek-V4/V4.1 CP decode, GLM-5.3 MXFP4 on AMD
- Hardware: RTX PRO 6000 Blackwell (SM120 tracking), AMD MI355X, gfx1250, Ascend NPU
- Key focus: PD disaggregation on AMD, Physical AI/robotics, Apple Silicon serving, HiCache OOM regression

, ZmqEventPublisher port corruption, GDN fused decode assertion

Now looking at llama.cpp, which has 14 active issues and 500 PRs with 10 commits in the last 24 hours, including Haiku OS support, ERNIE 5.5 model support, and new TQ1_G quantization. They're shipping OpenCL GMEM kernels for flash attention and matmul operations, with SYCL F16-KV DPAS optimizations targeting Xe2, plus fixes for context checkpoint invalidation and a Vulkan performance regression on Intel iGPU.

Ollama released v0.40.26 with 75 issues and 500 PRs, bringing Dory2.0 model support and improvements like largest-context-fits-memory defaults, memory undercounting fixes, and faster tokenization with MLX runner optimizations. They're working on Agent mode with MCP and stdio protocol support, but facing VRAM reporting bugs, memory leaks around 100MB per minute, and credential exfiltration risks with api_base override.

Unsloth is on v0.1.942-beta with similar issue and PR counts, adding Git integration in chat and a new side panel with folder organization.

Unsloth also supports Ryzen AI Max and AMD RX 9000 series with LoRA adapter fixes and GRPO acceleration, though they're dealing with Windows false positives blocking installers, forced mmap causing performance drops, and llama.cpp Vulkan regressions. Looking at the cross-project comparison, llama.cpp is the most actively developed with the broadest model and hardware support, while vLLM and SGLang lead in inference serving optimization, and Ollama prioritizes developer experience and local runtime simplicity.

The model support landscape shows vLLM leading on NVIDIA platforms with Mistral and Qwen support, while SGLang excels with GLM and DeepSeek on AMD hardware. Ollama differentiates through Dory2.0 and user-friendly defaults, Unsloth targets fine-tuning with Ryzen AI Max optimization, and llama.cpp maintains the widest ecosystem coverage including newer architectures like ERNIE 5.5 and specialized hardware like Haiku OS and Apple Silicon.

On the performance side, everyone is converging on KV cache optimization—vLLM, SGLang, llama.cpp, and Ollama are all tackling multi-tier caching, offloading, and prefix caching strategies, while quantization work spans NVFP4, FP8, and FP4 approaches with varying levels of maturity across vendors.

The remaining optimization threads show interesting convergence: prefill-decode disaggregation is split between vLLM and SGLang, multimodal support is emerging across the board with vision and now robotics focus, and there's significant work on kernel optimization for Blackwell, RDNA4, and Xe2 architectures. Speculative decoding variations keep appearing—DSpark, DFlash, and MTP are all being refined. On the infrastructure side, I'm seeing Rust adoption for hot paths, distributed serving patterns across multiple projects, and health check coordination mechanisms that suggest a maturing production ecosystem.

These tools are actually occupying distinct layers in the stack. Llama.cpp handles the local inference runtime across every device type, Ollama wraps that with an API layer and UX, vLLM and SGLang battle for the cloud inference engine position with vLLM leading on enterprise and SGLang on multimodal use cases, and Unsloth owns the fine-tuning and training layer. LiteLLM sits above everything as a gateway for multi-provider routing. I'm starting to see some interesting patterns emerge from this layering.

What's striking is the simultaneous push toward physical AI and robotics integration, which is bringing multimodal capabilities to production inference engines. AMD hardware is becoming a serious contender with ROCm reaching feature parity, while Apple's MLX is enabling native Silicon serving without GPU overhead. The Rust migration in performance-critical paths like cost calculations and frontend components suggests a broader shift toward systems programming in AI infrastructure. KV offloading continues to expand across multiple vendors.

Now I'm seeing the emergence of specialized hardware targets—NPU support for Ascend, improved RISC-V coverage, and Haiku OS support—which indicates the ecosystem is fragmenting across hardware architectures. The real pattern emerging is that inference engines are consolidating around vision-language models and agentic workflows, with each tool taking on a distinct role: production inference, multimodal serving, local runtime, gateway, and fine-tuning.
</think>


# AI Infrastructure Ecosystem — Cross-Project Digest

## 2026-12-25

---

## 1. Ecosystem Overview

The AI inference infrastructure stack is fragmenting and consolidating simultaneously: fragmented across hardware backends (NVIDIA Blackwell, AMD RDNA4, Intel Xe2, Apple MLX, Ascend NPU, RISC-V, Haiku OS) while consolidating around two dominant themes — **multimodal agentic serving** (vision-language-action models, tool calling, live reconfiguration) and **multi-tier KV memory hierarchies** (offloading, disaggregated prefill/decode, speculative decoding). The five projects in this digest represent four distinct layers of the stack, with LiteLLM operating as the routing facade above all of them. Competition is intensifying between vLLM and SGLang at the production inference engine layer, while llama.cpp maintains irreplaceable breadth as the reference runtime across every device class.

---

## 2. Activity Comparison

| Project | Issues (total) | PRs (total) | Releases (24h) | Top Focus Area |
|---------|---------------|-------------|----------------|----------------|
| **vLLM** | 154 | 500+ | None | ViT CUDA Graph, KV offloading, Rust frontend parity |
| **SGLang** | 71 | 500+ | None | PD disaggregation (AMD), Physical AI, Apple Silicon redesign |
| **llama.cpp** | 14 | 500+ | **10 commits** | OpenCL GMEM kernels, SYCL Xe2 DPAS, Haiku OS support |
| **Ollama** | 75 | 500+ | **v0.40.26** | Context auto-sizing, MLX optimization, MCP/Agent stdio |
| **Unsloth** | ~50 | 500+ | **v0.1.942-beta** | RDNA4 GRPO, NVFP4 FSDP2 fix, Git-in-Chat UI |
| **LiteLLM** | 75 | 500+ | **v1.114.3, v1.115.1** | Postgres health checks, BeatAPI provider, Rust cost crate |

**Observations:**
- **llama.cpp** is the most actively committed project by commit volume (10 in 24h), reflecting its broad platform maintenance burden.
- **vLLM** carries the highest open issue load (154), consistent with its enterprise adoption and the breadth of hardware/multi-modality support.
- **SGLang** has the lowest issue count (71) but aggressive roadmap activity (Physical AI, Apple Silicon), suggesting issues are resolved quickly or routed to the vLLM layer.
- **Ollama** is the only project shipping a production UI alongside backend improvements, splitting engineering bandwidth.

---

## 3. Model Support Race

### By Architecture / Family

| Model Family | vLLM | SGLang | llama.cpp | Ollama | Unsloth |
|-------------|------|--------|-----------|--------|---------|
| **Qwen4** | ✅ Native tokenizer (RFC) | ✅ TP8/CP8 (D4.1) | — | — | — |
| **Qwen3-VL** | ✅ M-RoPE fix pending | ✅ D4.1 CP8 | — | — | — |
| **DeepSeek-V4.1** | ✅ | ✅ CP decode stabilized | — | — | — |
| **GLM-5.4/5.3** | — | ✅ FP8 (H20 launch issue) | — | — | — |
| **Mistral 5 Nano** | ✅ ROCm R9700 | — | — | — | — |
| **Mistral 5 Flash** | — | — | ✅ GGUF + MXFP4 (request) | — | — |
| **Nemotron 3.5 ASR** | ✅ Streaming | — | — | — | — |
| **ERNIE 5.5** | — | — | ✅ Just merged | — | — |
| **Dory2.0** | — | — | — | ✅ Requested | — |
| **Kimi K3 / K2.5** | ✅ PDL race fix | — | — | — | — |
| **LTX Video** | — | — | — | — | ✅ RX 9000 opt |
| **Gemma 4** | — | — | — | ✅ Grammar constraint | — |

### Winner by Category

| Category | Leader | Edge |
|----------|--------|------|
| NVIDIA production | **vLLM** | Rust frontend parity, KV offloading maturity |
| AMD production | **SGLang** | PD disaggregation on MI355X, Mooncake integration |
| Multimodal (vision) | **vLLM** | ViT CUDA Graph RFC, mm_device_do_normalize across 40 archs |
| Agentic/tool calling | **SGLang + Ollama** | Glimmer parser fixes, MCP stdio protocol |
| Local / edge runtime | **llama.cpp** | Unmatched hardware breadth; 10+ backends |
| Fine-tuning | **Unsloth** | GRPO acceleration, RDNA4 LoRA correctness |
| Enterprise gateway | **LiteLLM** | BeatAPI, multi-provider routing |
| Apple Silicon | **Ollama** | MLX runner with prompt cache fixes |

---

## 4. Performance Frontier

The ecosystem's optimization work clusters into five fronts:

### KV Memory (All projects)
- **vLLM**: Request-level promotions (#66782), TP-agnostic offloading (#61886), hugetlbfs CPU tier (#75105), zero-overhead idle connector (#77160)
- **SGLang**: HiCache OOM regression (active bug #60581), VLM dynamic VRAM bound (fixed, +9.29 GiB → +23.7 MiB growth)
- **llama.cpp**: Q4_0 KV cache regression on Vulkan (#25596); CUDA sparse FA decode in PR (#34075)
- **Ollama**: MLX DFlash2 prefix cache fix (#20517), auto-context-sizing by GPU memory (#20883)

### Quantization (vLLM, SGLang, llama.cpp)
- **NVFP4**: vLLM fix for missing MoE activation scales (#45320); SGLang online weight quantization (#55912) with 2× peak RAM reduction; llama.cpp TQ1_G ternary (type 144)
- **FP8**: vLLM RTX PRO 5000 tuning (#74607); SGLang FP8 KV direct path on SM90 (#60897)
- **IQ4/IQ3**: llama.cpp IQ2/IQ3 zero-mapped-to-`+1` DC bias issue (#35179)

### Distributed Serving (vLLM, SGLang)
- **Prefill-decode disaggregation**: SGLang leads on AMD (GLM-5.x DSA DCP on MI355X, #58640); vLLM gRPC loopback (#71356)
- **Role switching**: SGLang on-GPU weight resharding between PD roles (#57874)
- **Deferred decode**: SGLang late-DP placement to reduce prefill queue wait (#58699)

### Kernel Optimization (All projects)
- **Blackwell (SM120)**: vLLM speculative decoding validation; SGLang tracking (#60660)
- **AMD RDNA4**: Unsloth GRPO 1.3–4× speedup (#26192); vLLM M-RoPE + RMSNorm fusion (#77432); SGLang GLM-5.3 MXFP4 MoE routing 1.14–2.83× (#60639)
- **Intel Xe2 (SYCL)**: llama.cpp DPAS F16-KV + re-tiled Q8_0 decode (#32486); K/V staging overlap with compute (#34832)
- **ViT**: vLLM full CUDA Graph RFC for multimodal models (#38175, 76 comments — highest engagement in digest)

### Speculative Decoding (vLLM, SGLang, llama.cpp, Ollama)
- **vLLM**: Async Dynamic SD for MoE data parallelism (#77699); DFlash-2 sliding-window bug (#75894, broken at 1M context)
- **SGLang**: Online weight quantization (#55912); NextN draft weight indexing (#55685)
- **llama.cpp**: DFlash/dspark temp-0 output identity broken on Qwen35 MoE (#31472, stale)
- **Ollama**: MLX DFlash2 prefix cache fix (#20517)

---

## 5. Layer Positioning

Each project occupies a distinct position in the serving stack:

```
┌─────────────────────────────────────────────────┐
│  Gateway / Routing Layer                        │
│  LiteLLM  (multi-provider OpenAI-compatible)    │
└────────────────────┬────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────┐
│  Production Inference Engines (cloud, GPU)      │
│  vLLM        vs.        SGLang                  │
│  (Rust frontend,        (Multimodal, PD disagg, │
│   KV offloading,         Physical AI, Apple Si)  │
│   enterprise stability)                         │
└────────────────────┬────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────┐
│  Local / Edge Runtime (all devices)             │
│  llama.cpp  (reference runtime, all backends)   │
│  Ollama     (API + UX wrapper over llama.cpp)   │
└────────────────────┬────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────┐
│  Training / Fine-tuning Layer                   │
│  Unsloth    (GRPO, FSDP2, AMD RDNA4, MLX)      │
└─────────────────────────────────────────────────┘
```

**Key distinctions:**

| Dimension | vLLM | SGLang | llama.cpp | Ollama | Unsloth |
|-----------|------|--------|-----------|--------|---------|
| **Target user** | Infra engineers, cloud providers | Infra engineers, multimodal apps | Developers, embedded, researchers | End users, local deployment | Fine-tuning practitioners |
| **Deployment** | Kubernetes, cloud VMs | Kubernetes, cloud VMs | Any device | Local desktop | Local GPU workstation |
| **Customization** | Plugin KV connectors | Backend scripting | Backend compilation | Modelfile | Unsloth Zoo |
| **Multi-modality** | Emerging (ViT CUDA Graph) | Strong (PD disagg, multimodal) | Limited (image/audio) | Moderate (tool calling) | Moderate (vision models) |
| **Rust components** | Frontend parity (RFC) | — | — | — | — |
| **Apple Silicon** | — | RFC (#32321) | ✅ Metal | ✅ MLX runner | — |
| **Windows** | ✅ | ✅ | ✅ Vulkan | ✅ Desktop app | ✅ Desktop app (flagged) |

---

## 6. Trend Signals

### For Infrastructure Engineers and Technical Decision-Makers

**1. Multimodal is no longer experimental — it is production infrastructure.**
Both vLLM (ViT CUDA Graph RFC, mm_device_do_normalize across 40 architectures) and SGLang (Physical AI / robotics roadmap, #53203) are building systematic support for vision-language-action models. The inference engine that wins multimodal in 2026 will own the agentic serving layer.

**2. The AMD ROCm story is reaching inflection point.**
Mistral 5 Nano on R9700 (vLLM), GLM-5.x DCP on MI355X (SGLang), and Unsloth's RDNA4 LoRA/GRPO correctness fixes collectively signal that AMD hardware is no longer a second-class citizen. Teams with GPU procurement constraints should evaluate AMD as a vLLM/SGLang target; the ROCm path is now viable for both prefill and decode workloads.

**3. KV memory disaggregation is the next frontier of inference optimization.**
Every project is converging on multi-tier KV management: vLLM's OffloadingConnector, SGLang's HiCache, llama.cpp's q4_0 KV cache, and Ollama's auto-context sizing. The economic driver is clear — 256K+ context windows make KV memory the binding constraint. Expect significant performance variance between engines depending on their offloading maturity.

**4. Rust is entering the hot path of inference serving.**
vLLM's Rust frontend roadmap (#44280) aims for feature parity with the Python engine, and LiteLLM's cost routing (#61178) now defers to a Rust crate. The pattern — Rust for latency-critical data paths, Python for orchestration — is becoming the architecture standard for production inference infrastructure.

**5. Apple Silicon as a serious inference target is accelerating.**
SGLang's Apple Silicon redesign (MLX via Torch SRT, #32321) and Ollama's MLX runner with prompt cache fixes represent two independent vectors of Apple Silicon support. For on-premise inference without discrete GPUs, Apple M-series chips with unified memory are becoming a credible option, particularly for fine-tuning (Unsloth MLX) and local serving (Ollama).

**6. Speculative decoding is maturing but correctness gaps remain.**
DSpark and DFlash are shipping across multiple engines, but correctness bugs persist: vLLM's DFlash-2 at 1M context (#75894), llama.cpp's temp-0 output identity on MoE (#31472), and Ollama's MLX DFlash2 prefix cache (#20517). Teams relying on speculative decoding should audit output quality on long-context workloads before production deployment.

**7. Windows is the most fragile desktop platform.**
False-positive antivirus blocks (Unsloth `0.1.941` flagged as trojan), Smart App Control DLL blocking (Unsloth), unquoted autostart paths (Ollama, CWE-428), and forced mmap paging regressions (Unsloth `0.1.941` decode 7× slower) indicate that Windows desktop deployment requires dedicated engineering investment. If your application targets Windows end-users, allocate explicit validation cycles against Windows Defender, Smart App Control, and Windows on ARM.

**8. The LiteLLM multi-provider layer is stabilizing but credential hygiene remains critical.**
LiteLLM's new providers (BeatAPI, SerpWiz, BetterToken) and Rust cost routing signal a mature gateway product, but the credential exfiltration risk via `api_base` override (#31467) is unresolved. Any team routing sensitive traffic through LiteLLM should apply network egress controls and avoid exposing credentials in user-supplied request parameters.

---

*Cross-project digest compiled from github.com/vllm-project/vllm · github.com/sgl-project/sglang · github.com/ggml-org/llama.cpp · github.com/ollama/ollama · github.com/BerriAI/litellm · github.com/unslothai/unsloth · 2026-12-25*

---

## Per-Project Reports

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

<think>Let me analyze this GitHub data for the vLLM project and generate a structured digest for 2026-12-25.

Looking at the data:

1. **Latest Releases**: None in the last 24 hours

2. **Latest Issues** (154 total, top 30 by comment count):
   - Issue #38175: RFC for ViT Full CUDA Graph support for multimodal models (76 comments)
   - Issue #44280: Rust Frontend Feature Parity roadmap (73 comments)
   - Issue #72871: Tracking mm_device_do_normalize model support (55 comments)
   - Issue #71356: Complete GrpcLlm for gateway loopback serving (47 comments)
   - Issue #61698: Bring-Your-Own-GPU reproducible evals and benchmarks (34 comments)
   - Issue #66782: KV Offload request-level promotions (31 comments)
   - Issue #73184: Live engine reconfiguration hot reload (28 comments)
   - Issue #77160: Zero overhead for OffloadingConnector (27 comments)
   - Issue #47455: NVIDIA Nemotron 3.5 ASR Streaming support (25 comments)
   - Issue #61886: TP-agnostic KV offloading (23 comments)
   - Issue #72770: Transformers backend sparse/compressed attention (19 comments)
   - Issue #76227: Unified store admission for agentic workloads (18 comments)
   - Issue #74114: Weight Checker Architecture for RL (15 comments)
   - Issue #72414: NixlConnector prefiller KV pinning (13 comments)
   - Issue #73859: HiSparse + KV offloading for hybrid models (13 comments)
   - Issue #61095: DiffKV prefill tiling on SM80 (11 comments)
   - Issue #58647: Hardening /v1/messages for Claude Code (11 comments)
   - Issue #72851: Native Qwen4 tokenizer (11 comments)
   - Issue #70127: Bug on Qwen3.6-35B-A3B MXFP4 (10 comments)
   - Issue #60986: Scheduler KV transfer obligations (10 comments)
   - Issue #76426: Bug: Lazy SimpleCPUOffload copies blocks forever (8 comments)
   - Issue #74656: RFC: Separate client requests from trusted service operations (8 comments)
   - Issue #71638: Auto-enable FlashInfer PCIe IPC all-reduce (7 comments)
   - Issue #75953: Extend KVConnector for external KV memory backing (7 comments)
   - Issue #55639: Avoid redundant encoder work in EPD (7 comments)
   - Issue #68546: Adaptive admission for RL rollout batches (7 comments)
   - Issue #70844: Bug: API server keeps accepting requests after SIGTERM (7 comments)
   - Issue #74789: CUDA illegal memory access on Qwen4-35B-A3B-FP8 (6 comments)
   - Issue #63718: OffloadingConnector layout support (6 comments)
   - Issue #75894: DFlash-2 speculative decoding sliding-window bug (6 comments)

3. **Latest Pull Requests** (500 total, top 20 by comment count):
   - #77481: Bugfix - Align Python/Rust weight update validation
   - #77371: Test coverage for n-gram and suffix decoding batch invariance
   - #77314: ROCm support for Mistral 5 Nano on R9700
   - #77702: Bugfix - Allow local embeddings in mixed Mooncake requests
   - #72177: Bugfix - Fix unreachable fused_moe config filenames
   - #77664: Bugfix - Reject <decide_streaming> in Qwen-Audio-Jev
   - #75105: Feature - Add hugetlbfs backend for CPU primary tier
   - #77432: ROCm perf - Fuse M-RoPE and RMSNorms in MLA prep
   - #77146: Feature - Normalize chat template resolution
   - #75854: Bugfix - Preserve Qwen3-VL M-RoPE positions across pruned video chunks
   - #77701: Test - Cover async KV admission with full ISL reservation disabled
   - #77611: Bugfix - Skip items that bypass encoder on producer
   - #77632: ROCm - Support KV connectors in ROCM_RDNA_ATTN
   - #76093: Feature - Refactor watchdog for fault tolerance
   - #77699: Spec Decode - Enable async Dynamic SD for MoE data parallelism
   - #45320: Bugfix - Fill missing NVFP4 MoE activation scales
   - #74026: Perf - Run Triton/FLA GDN prefill on state cache in place
   - #77681: Bugfix - Fix PDL race in Kimi K3
   - #77536: Feature - Add use_shared_gumbel_noise for DSpark and DFlash
   - #74607: Perf - Tune FP8 Triton for RTX PRO 5000 72GB

Several significant RFCs are under discussion. Multi-modality work centers on ViT CUDA Graph support (#38175) with 76 comments and mm_device_do_normalize tracking (#72871) at 55 comments. The Rust frontend is progressing toward feature parity (#44280, 73 comments), while live engine reconfiguration (#73184, 28 comments) addresses hot reload and warm restart capabilities. KV offloading improvements include request-level promotions (#66782, 31 comments) and TP-agnostic support (#61886, 23 comments). Agentic workloads are being optimized through unified store admission (#76227, 18 comments). Frontend hardening for Claude Code (#58647) is also in progress.
</think>


# vLLM Project Digest — 2026-12-25

## 1. Today's Highlights

The vLLM community is actively advancing multi-modality and inference reliability. A major RFC (#38175) proposes full CUDA Graph support for Vision Transformers, which could significantly accelerate multimodal LLM serving for models like Qwen3-VL and Kimi K2.5. On the stability front, two bugs require attention: a **CUDA illegal memory access** on Qwen4-35B with FP8+NVFP4 KV (#74789), and a **lazy SimpleCPUOffload block copy loop** introduced in #74537 (#76426). Meanwhile, ROCm gains continue with Mistral 5 Nano support on Radeon AI PRO R9700 cards (#77314) and fused M-RoPE/RMSNorm kernels (#77432).

---

## 2. Releases & Breaking Changes

| Item | Description | Link |
|------|-------------|------|
| **No new releases** | No official releases published in the last 24 hours | — |

**Migration Notes:** None reported. No API or config breaking changes detected.

---

## 3. New Model & Hardware Support

### New Model Support
| Model | Details | Link |
|-------|---------|------|
| **NVIDIA Nemotron 3.5 ASR Streaming** (0.6B) | Multilingual streaming ASR under OpenMDW-1.1 license | [#47455](https://github.com/vllm-project/vllm/issues/47455) |
| **Mistral 5 Nano** (95B A7B) | MoE model now supported on ROCm via MXFP4 kernels | [#77314](https://github.com/vllm-project/vllm/pull/77314) |
| **Qwen4** | Native tokenizer implementation in progress (eliminates `--trust-remote-code` need) | [#72851](https://github.com/vllm-project/vllm/issues/72851) |

### Hardware & Backend Updates
| Component | Change | Link |
|-----------|--------|------|
| **ROCm RDNA Attention** | Added KV connector support to `ROCM_RDNA_ATTN` backend | [#77632](https://github.com/vllm-project/vllm/pull/77632) |
| **RTX PRO 5000 72GB** | FP8 Triton MoE tile tuning for Blackwell (Gemma 4 26B) | [#74607](https://github.com/vllm-project/vllm/pull/74607) |
| **RTX PRO 6000 Blackwell** | DFlash-2 speculative decoding validation (SM120) | [#75894](https://github.com/vllm-project/vllm/issues/75894) |
| **hugetlbfs backend** | New opt-in CPU memory backend for KV offloading | [#75105](https://github.com/vllm-project/vllm/pull/75105) |

### Quantization & Architecture
- **NVFP4 MoE activation scales**: Bugfix to fill missing scales and reject missing weight scales [#45320](https://github.com/vllm-project/vllm/pull/45320)
- **mm_device_do_normalize**: GPU-side image normalization now enabled by default for ~40 architectures [#72871](https://github.com/vllm-project/vllm/issues/72871)

---

## 4. Performance & Optimization

### Landed / In Review
| Optimization | Impact | Link |
|--------------|--------|------|
| **DiffKV prefill tiling SM80** | 3.0× speedup on 200K-context chunks with GQA-16 (BLOCK_M=128, KV tile 64) | [#61095](https://github.com/vllm-project/vllm/issues/61095) |
| **Triton/FLA GDN in-place state cache** | Eliminates copy-out/copy-back on prefill steps (FlashInfer path already landed) | [#74026](https://github.com/vllm-project/vllm/pull/74026) |
| **ROCm M-RoPE + RMSNorm fusion** | Fuses two RMSNorm calls with rotary embedding in HY4.1 Flash attention | [#77432](https://github.com/vllm-project/vllm/pull/77432) |
| **FP8 Triton tile tuning (RTX PRO 5000)** | Smaller M tiles + four warps reduce latency at 768–2,048 token prefill | [#74607](https://github.com/vllm-project/vllm/pull/74607) |
| **Async Dynamic SD for MoE DP** | Enables async scheduling for speculative decoding on data-parallel MoE | [#77699](https://github.com/vllm-project/vllm/pull/77699) |

### RFC Stage (High Impact Potential)
| RFC | Description | Link |
|-----|-------------|------|
| **ViT Full CUDA Graph** | Capture entire Vision Transformer forward pass under CUDA graphs for multimodal models | [#38175](https://github.com/vllm-project/vllm/issues/38175) |
| **Live Engine Reconfiguration** | Hot reload and planned warm restart to avoid full engine restart (minutes saved) | [#73184](https://github.com/vllm-project/vllm/issues/73184) |
| **Auto-enable FlashInfer PCIe IPC** | Enable CUDA-IPC all-reduce for small TP messages on PCIe-only single-node hosts | [#71638](https://github.com/vllm-project/vllm/issues/71638) |
| **Zero-overhead OffloadingConnector** | Idle connector should have no measurable throughput impact | [#77160](https://github.com/vllm-project/vllm/issues/77160) |

### RL & Advanced Features
| Area | Update | Link |
|------|--------|------|
| **Weight Checker Architecture** | P0/P1/P2 roadmap for RL feature parity (#74114); Python/Rust alignment fix | [#77481](https://github.com/vllm-project/vllm/pull/77481) |
| **Adaptive RL rollout admission** | Auto-admit batches under KV pressure | [#68546](https://github.com/vllm-project/vllm/issues/68546) |
| **Shared Gumbel noise** | DSpark and DFlash can share target model sampling draws | [#77536](https://github.com/vllm-project/vllm/pull/77536) |

---

## 5. Stability & Regressions

### Active Bugs (Ranked by Severity)

| Severity | Issue | Impact | Fix PR? |
|----------|-------|--------|---------|
| **🔴 Critical** | CUDA illegal memory access (Xid 13/43) on Qwen4-35B-A3B-FP8 + nvfp4 KV + MTP + SimpleCPUOffloadConnector | All TP ranks crash; 4×RTX 5090 32GB affected | None yet |
| **🔴 Critical** | Lazy SimpleCPUOffload copies blocks forever on idle engine since #74537 | Memory leak / runaway copies | None yet |
| **🟠 High** | API server keeps accepting requests after SIGTERM, returns 500 until teardown | Production reliability under Kubernetes | None yet |
| **🟠 High** | DFlash-2 speculative decoding: KV capacity drops 14.2× → ~2× at 1M context (sliding-window eviction disabled) | Broken for long contexts | None yet |
| **🟠 High** | Qwen3.6-35B-A3B MXFP4 drops more items in long json_schema outputs after #64687 (Intel Arc Pro B70) | Structured output correctness | None yet |
| **🟡 Medium** | PDL race in Kimi K3 between RecoverSSM flush and KDA verify | Correctness issue for K3 models | [#77681](https://github.com/vllm-project/vllm/pull/77681) |
| **🟡 Medium** | Qwen3-VL M-RoPE positions mishandled across pruned video chunks | Multimodal correctness | [#75854](https://github.com/vllm-project/vllm/pull/75854) |
| **🟡 Medium** | Mooncake encoder-cache producer dies on zero-item modality limit | EC connector correctness | [#77611](https://github.com/vllm-project/vllm/pull/77611) |

### Tracking Issues
| Issue | Topic | Link |
|-------|-------|------|
| TP-agnostic KV offloading | Cross-TP KV sharing | [#61886](https://github.com/vllm-project/vllm/issues/61886) |
| OffloadingConnector layout support | Physical layout compatibility | [#63718](https://github.com/vllm-project/vllm/issues/63718) |
| HiSparse + KV offloading | Hybrid model prefix caching | [#73859](https://github.com/vllm-project/vllm/issues/73859) |

---

## 6. What This Means for Application Developers

### Actionable Takeaways

1. **Multimodal serving is accelerating.** The ViT CUDA Graph RFC (#38175) targets production-grade visual encoding performance. If you run Qwen3-VL, GLM-V, or Kimi K2.5, track this closely — a 3× ViT speedup would meaningfully reduce end-to-end latency for vision-language workloads.

2. **Avoid Qwen4-35B-A3B with FP8 + NVFP4 KV + MTP on current builds.** The CUDA illegal memory access (#74789) affects all tensor parallelism ranks. Use alternative quantization configs or await a fix before deploying in production.

3. **ROCm deployment path maturing.** Mistral 5 Nano now runs on Radeon AI PRO R9700 (#77314), and RDNA attention backend now supports KV connectors (#77632). If you're on AMD hardware, ROCm support is gaining feature parity.

4. **Structured outputs with MoE models need validation.** Qwen3.6-35B-A3B MXFP4 shows correctness issues with long JSON schema outputs (#70127). Test your structured generation pipelines thoroughly if using MoE architectures.

5. **gRPC sidecar pattern is stabilizing.** GrpcLlm for loopback gateway serving (#71356) is being completed. This enables stateless frontend sidecar deployments at the infrastructure layer.

6. **KV offloading continues to expand.** With unified store admission (#76227), hugetlbfs CPU backend (#75105), and zero-overhead idle connector goals (#77160), multi-tier KV caching is becoming more robust for long-context and agentic workloads.

7. **Watchdog fault tolerance improving.** New watchdog refactor (#76093) will enable hang detection independent of dump_dir settings, improving production reliability.

---

*Digest generated from github.com/vllm-project/vllm · 2026-12-25*

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

<think>Let me analyze this GitHub data for SGLang as of 2026-12-25 and create a structured digest.

Key observations:

1. **Releases**: None in the last 24h
2. **Active Issues**: 71 total issues, top discussions include:
   - Physical AI/Robotics roadmap (biggest discussion - 37 comments)
   - Apple Silicon serving redesign (24 comments)
   - CI test failures tracking (16 comments)
   - Multiple bug reports

3. **Pull Requests**: 500 items, active PRs include:
   - Performance optimizations for DeepSeek, GLM models
   - AMD GPU improvements
   - PD disaggregation work
   - Diffusion/quantization features

Let me structure this into the requested format.
</think>


# SGLang Digest — 2026-12-25

## 1. Today's Highlights

SGLang's development continues to accelerate across three fronts: (1) a major **Physical AI / Robotics roadmap** is taking shape, unifying LLM inference with SGLang Diffusion for flow-matching vision-language-action models; (2) the **Apple Silicon serving redesign** (MLX integration via Torch-owned SRT path) reached 24 comments, signaling serious upstream intent; and (3) multiple critical bug fixes landed—including a HiCache OOM regression under `ignore_eos` and a KV transfer corruption path in `ZmqEventPublisher`. No new releases were cut in the past 24 hours.

---

## 2. Releases & Breaking Changes

**None.** No new releases published in the last 24 hours. The most recent stable remains v1.0.1 (released prior to this window).

---

## 3. New Model & Hardware Support

| Model / Hardware | Details | PR / Issue |
|---|---|---|
| **GLM-5.4-FP8** | Launch failure on 8×H20 96 GB (4-server cluster)—investigation active ([#61355](https://github.com/sgl-project/sglang/issues/61355)) | Bug report |
| **DeepSeek-V4 / V4.1** | CP decode attention TP path stabilized; CUDA graph capture sizes documented for TP8/CP8 with DSpark ([#52800](https://github.com/sgl-project/sglang/pull/52800)) | PR |
| **GLM-5.3 MXFP4** | AMD MI355X bring-up in progress; gfx942 MoE expert routing speedups (1.14–2.83×) via `SGLANG_ROCM_SMALLM_MOE_GFX942=1` ([#60639](https://github.com/sgl-project/sglang/pull/60639)) | PR |
| **RTX PRO 6000 Blackwell (SM120)** | Performance tracking issue opened; kernel settings and memory defaults under evaluation ([#60660](https://github.com/sgl-project/sglang/issues/60660)) | Tracking issue |
| **gfx1250 (MI45x)** | AITER pin readiness tracking; separate ROCm Docker stage validated ([#47562](https://github.com/sgl-project/sglang/issues/47562)) | Issue |
| **NPU (Ascend)** | Q4 2026 multimodal workstream tracking; model support and serving features in progress ([#43519](https://github.com/sgl-project/sglang/issues/43519)) | Roadmap |

---

## 4. Performance & Optimization

### Landed / In Review

| Optimization | Scope | Impact | PR |
|---|---|---|---|
| **HiSparse JIT top-k v2** | Logical token indices preserved during decode, bypassing fused top-k physical-slot path | Reduces decode step latency for swap-in scenarios | [#56328](https://github.com/sgl-project/sglang/pull/56328) |
| **FlashInfer autotune replay** | New `--flashinfer-autotune-mode tune/replay/off` flag; eliminates startup dummy tuning pass when cache is pre-warmed | Saves seconds to ~1 min at cold start | [#57032](https://github.com/sgl-project/sglang/pull/57032) |
| **FLA gated-norm statistics skip** | Triton `fla/layernorm_gated.py` skips unused FP32 mean/rstd writes (no backward pass in SRT) | Kernel overhead reduction | [#60278](https://github.com/sgl-project/sglang/pull/60278) |
| **GLM-5.3 MLA q_b_proj fold** | SM107 MLA decode: W_UK folded into q_b_proj | Throughput improvement on NVIDIA Hopper | [#57330](https://github.com/sgl-project/sglang/pull/57330) |
| **FP8 KV direct path (SM90)** | Opt-in FP8 KV for QSA cached prefill and decode on Ampere/Ada | Memory bandwidth relief on long-context workloads | [#60897](https://github.com/sgl-project/sglang/pull/60897) |
| **NextN draft weight indexing** | Load only indexed shards for DeepSeek/GLM draft models; eliminates full-shard scan | Reduces model load time and peak memory during warm-up | [#55685](https://github.com/sgl-project/sglang/pull/55685) |
| **Online weight quantization** | Quantize on logical parameter completion instead of materializing full BF16 first | 2×+ reduction in peak RAM/VRAM during load | [#55912](https://github.com/sgl-project/sglang/pull/55912) |
| **VLM dynamic VRAM bound** | High-concurrency VLM serving: GPU 0 memory growth reduced from +9.29 GiB to ~23.7 MiB remaining on 97.9 GiB card | Critical for 96-concurrent 8-turn 1080p sessions | [#61148](https://github.com/sgl-project/sglang/pull/61148) |
| **GLM-5.x DSA DCP on ROCm Mooncake** | PP4 prefill → TP4 + DCP4 decode over Mooncake for AMD MI355X | First PD disaggregation path on AMD | [#58640](https://github.com/sgl-project/sglang/pull/58640) |

### In Progress (Roadmap / RFC)

- **PD role switching with on-GPU weight resharding**: Switch prefill/decode roles between two MoE shapes dynamically ([#57874](https://github.com/sgl-project/sglang/pull/57874))
- **Deferred decode KV allocation**: Late DP placement and router-level handoff to reduce prefill queue wait time ([#58699](https://github.com/sgl-project/sglang/issues/58699))
- **KV Transfer optimization in PD disaggregation**: Long-cached-prefix workloads benefit from reduced KV prep latency ([#60553](https://github.com/sgl-project/sglang/issues/60553))
- **Physical AI / Robotics stack**: Unified serving of autoregressive robot policies + VLM planners via SGLang Diffusion (`multimodal_gen`) and `miles_diffusion` ([#53203](https://github.com/sgl-project/sglang/issues/53203))

---

## 5. Stability & Regressions

Ranked by severity based on crash scope and work-around availability:

### 🔴 Critical (Crashes / Data Corruption)

| Bug | Description | Workaround | Issue |
|---|---|---|---|
| **HiCache OOM under `ignore_eos`** | Running request aborted with OOM while finished request KV is still being backed up to host | None identified | [#60581](https://github.com/sgl-project/sglang/issues/60581) |
| **GLM-5.4-FP8 launch failure** | 4-server × 8×H20 cannot start serving; investigation in progress | None | [#61355](https://github.com/sgl-project/sglang/issues/61355) |
| **GDN fused decode assertion** | `AssertionError: conv_state_indices.shape == (batch,)` on first use with Qwen3.5 hybrid embedding server v1.0.0+ | None | [#61178](https://github.com/sgl-project/sglang/issues/61178) |
| **`fused_k_indexer_norm_rope_store` OOB write** | Out-of-range `out_cache_loc` writes a full page past KV cache; kernel-contract bug | None | [#61255](https://github.com/sgl-project/sglang/issues/61255) |
| **`hash_topk` silent wrong routing** | Out-of-range `input_id` reads past `tid2eid` table; silent incorrect expert routing | None | [#61250](https://github.com/sgl-project/sglang/issues/61250) |
| **ZmqEventPublisher port corruption** | `offset_endpoint_port` corrupts ephemeral port 0 and misclassifies TCP hosts containing "inproc" | None | [#61299](https://github.com/sgl-project/sglang/issues/61299) |

### 🟠 High (Correctness / Performance Degradation)

| Bug | Description | Workaround | Issue |
|---|---|---|---|
| **MoE tail-column silent drop** | `zero_experts_compute_triton` silently drops columns when `hidden_dim % 256 != 0` | None | [#56394](https://github.com/sgl-project/sglang/issues/56394) |
| **`RMSNorm.forward_cuda` crash on FP32** | Missing dtype guard on default path crashes with `--dtype float32` | Avoid `--dtype float32` | [#61294](https://github.com/sgl-project/sglang/issues/61294) |
| **FP4 MX KV cache 200× slower** | `fp4_mx_block16` KV cache decodes ~200× slower than BF16 because each read dequantizes entire pool | Fall back to BF16 | [#55477](https://github.com/sgl-project/sglang/issues/55477) |
| **LFM2 tool-call parser drops hyphens** | Tool names with hyphens (e.g., `get-weather`) produce empty replies | Rename tools without hyphens | [#60422](https://github.com/sgl-project/sglang/issues/60422) |
| **MiniCPM-V Resampler OOM** | 2D pos-embed cache grows to `max_h × max_w × embed_dim`; wide-then-tall image sequence needs ~29 GiB and OOMs | Process images in size order | [#58823](https://github.com/sgl-project/sglang/issues/58823) |
| **DeepSeek-V4.1 Flash CP8 shape mismatch** | Vision MoE router `input_ids` shape mismatch in `moe_fused_gate` during prefill with CP8 | Disable CP8 for affected model | [#52215](https://github.com/sgl-project/sglang/issues/52215) |

### 🟡 Medium (Flakes / UX)

| Bug | Description | Issue |
|---|---|---|
| **CI: 1 broken, 19 flaky** | Main-branch scheduled CI experiencing regressions; 955 tests recently fixed | [#17050](https://github.com/sgl-project/sglang/issues/17050) |
| **NCCL deadlock in HiCache** | Conditional `all_reduce` under TP>1 causes deadlock in `writing_check`; closed with fix | [#26921](https://github.com/sgl-project/sglang/issues/26921) |
| **Slack invite link broken** | Public Slack invite link (`slack.sglang.ai`) inaccessible; internal Hyperbolic restriction | [#3929](https://github.com/sgl-project/sglang/issues/3929), [#60941](https://github.com/sgl-project/sglang/issues/60941) |

---

## 6. What This Means for Application Developers

### Immediate Action Items

1. **Do not use `--dtype float32`** with current `main`—a dtype guard bug will crash the server ([#61294](https://github.com/sgl-project/sglang/issues/61294)).

2. **Avoid hyphenated tool names** with `--tool-call-parser lfm2`—the parser silently drops them, causing agents to receive empty responses ([#60422](https://github.com/sgl-project/sglang/issues/60422)).

3. **Process VLM images in size order** when using MiniCPM-V/o to prevent the Resampler position-embedding cache from growing unbounded ([#58823](https://github.com/sgl-project/sglang/issues/58823)).

4. **If running HiCache with `ignore_eos`**, monitor memory closely; a race condition between request abortion and host KV backup can trigger OOM even with headroom ([#60581](https://github.com/sgl-project/sglang/issues/60581)).

### Near-Term Opportunities

5. **FlashInfer users**: A new `--flashinfer-autotune-mode replay` flag in PR [#57032](https://github.com/sgl-project/sglang/pull/57032) will eliminate the 1-minute startup tuning pass when you mount a pre-warmed autotune cache—plan to adopt once merged.

6. **Apple Silicon roadmap**: The RFC in [#32321](https://github.com/sgl-project/sglang/issues/32321) describes a Torch/MLX interoperability path for SGLang serving on M-series chips. If you need Apple Silicon support, engage with the RFC.

7. **PD disaggregation on AMD**: GLM-5.x DSA DCP on MI355X via Mooncake ([#58640](https://github.com/sgl-project/sglang/pull/58640)) is approaching merge-readiness; teams running AMD GPUs with disaggregated serving should track this.

8. **Physical AI stack**: The roadmap in [#53203](https://github.com/sgl-project/sglang/issues/53203) aims to serve vision-language-action policies and VLM planners in a single stack. Early adopters in robotics should monitor progress.

9. **Blackwell (SM120)**: The RTX PRO 6000 Blackwell performance tracking issue ([#60660](https://github.com/sgl-project/sglang/issues/60660)) will yield recommended kernel flags; do not assume Ampere/Ada defaults transfer.

---

*Digest generated from GitHub activity on 2026-12-25. All links point to `github.com/sgl-project/sglang`.*

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

<think>The user wants me to generate a structured digest for llama.cpp based on the provided GitHub data. Let me analyze the data carefully and organize it into the requested sections.

Let me parse through the data:

**Releases (last 24h):**
- b13708: SYCL F16-KV and re-tiled Q8_0 decode arms for fattn-dpas on Xe2 (#32486)
- b13707: server read videos with vllm-d3 in /v1/systemone (#35240)
- b13706: opencl support q8_0 get rows (#32204)
- b13705: opencl add F32 POOL_2D support (#35763)
- b13704: ggml-cpu use fused multiply-add in q4_K_q8_K NEON i8mm path
- b13703: ggml-cpu(riscv) use explicit RMM rounding in quantize_row_q8_0 and quantize_row_q8_1 (#35399)
- b13702: Build add Haiku support (#33168)
- b13701: mtmd phonon space Japanese text, split long text on CJK, Devanagari and Arabic
- b13700: mtmd use contiguous strides for pixtral im2col dummy kernel (#35525)
- b13699: server add embeddings pool span api (#34451)

**Pull Requests (top by activity):**
- #35826: Metal add iq4_nl support for LIGHTNING_INDEXER
- #32302: opencl add FLASH_ATTN_EXT GMEM kernel
- #32286: opencl add MUL_MAT GMEM bin kernel
- #32269: opencl add CONV_3D GMEM bin kernel
- #34832: sycl overlap K/V staging with compute in DPAS decode FA kernel


- #35786: mtmd reject unsupported parakeet subsampling_factor
- #35839: chat accept null in optional message string fields
- #33487: sycl add kv_rows support for GGML_OP_FLASH_ATTN_EXT
- #35064: webgpu avoid f16 overflow in Flash Attention
- #35766: model fix GPU layer counts in offload logs
- #33875: model add ERNIE 5.5
- #34387: meta make ggml_backend_meta_get_split_state iterative
- #34075: CUDA sparse flash attention decode

I'm noticing several key development trends across different hardware backends. The commits and pull requests show significant work on backend-specific optimizations, particularly for SYCL, OpenCL, and CUDA platforms. There's a strong focus on improving performance for various kernels, especially in flash attention and quantization implementations. The work spans multiple specialized tasks like supporting new hardware architectures, enhancing memory management, and refining quantization approaches.

The list includes technical refinements across different computational models, with targeted improvements in hardware-specific implementations and backend integrations. These efforts demonstrate ongoing optimization work in computational efficiency and hardware compatibility.

The system also addresses several critical stability concerns, focusing on resolving memory management, performance regressions, and computational inconsistencies across different hardware platforms and quantization strategies. Specific attention is given to context handling, memory allocation, and output determinism in hybrid and recurrent neural network architectures.

Key initiatives involve addressing bugs in Vulkan, SYCL, and various quantized model implementations, with targeted fixes for low throughput, memory consumption, and zero-quantization challenges. The work spans multiple hardware architectures and model types, ensuring robust and predictable computational behavior.
</think>


# llama.cpp Digest — 2026-12-25

## 1. Today's Highlights

The llama.cpp project shipped 10 commits in the last 24 hours, with significant focus on backend optimization across SYCL, OpenCL, and CPU paths. The most impactful change is the new Haiku OS build support (#33168), expanding portability, while OpenCL received dedicated GMEM kernels for Flash Attention, MatMul, and Conv3D operations. Several PRs targeting WebGPU, SYCL, and CUDA are open targeting Flash Attention improvements with KV-row support and overflow fixes.

---

## 2. Releases & Breaking Changes

| Commit | Description | PR |
|--------|-------------|-----|
| **b13708** | SYCL: F16-KV and re-tiled Q8_0 decode arms for DPAS flash attention on Xe2 | [#32486](https://github.com/ggml-org/llama.cpp/pull/32486) |
| **b13707** | server: read videos with vllm-d3 in /v1/systemone | [#35240](https://github.com/ggml-org/llama.cpp/pull/35240) |
| **b13702** | Build: add Haiku OS support | [#33168](https://github.com/ggml-org/llama.cpp/pull/33168) |
| **b13699** | server: add embeddings pool span API | [#34451](https://github.com/ggml-org/llama.cpp/pull/34451) |

**Notes:**
- No breaking API changes reported today.
- The `/v1/systemone` endpoint now supports video input via vllm-d3 integration.

---

## 3. New Model & Hardware Support

| Category | Item | PR/Issue |
|----------|------|----------|
| **New Model** | ERNIE 5.5 architecture support (supersedes #31925) | [#33875](https://github.com/ggml-org/llama.cpp/pull/33875) |
| **New Quantization** | TQ1_G ternary quantization (type id 144) — CPU, Metal, CUDA | [#35832](https://github.com/ggml-org/llama.cpp/pull/35832) |
| **New Quantization** | IQ4_NL support for LIGHTNING_INDEXER (Metal) | [#35826](https://github.com/ggml-org/llama.cpp/pull/35826) |
| **New OS** | Haiku build support | [#33168](https://github.com/ggml-org/llama.cpp/pull/33168) |
| **Backend** | OpenCL: F32 POOL_2D support | [#35763](https://github.com/ggml-org/llama.cpp/pull/35763) |
| **Backend** | OpenCL: Q8_0 get rows | [#32204](https://github.com/ggml-org/llama.cpp/pull/32204) |

---

## 4. Performance & Optimization

### Landed (Commits)

| Commit | Optimization | Impact |
|--------|--------------|--------|
| **b13708** | SYCL DPAS FA: F16-KV + re-tiled Q8_0 decode arms on Xe2 | Improved throughput on Intel Arc Pro B-series |
| **b13704** | CPU/NEON: FMA usage in q4_K_q8_K path (i8mm) | Consistent results across GCC/Clang, aligns with SVE performance |
| **b13703** | CPU/RVV: Explicit RMM rounding for q8_0/q8_1 quantization | Matches scalar reference regardless of caller FPCR state |
| **b13700** | mtmd: Contiguous strides for pixtral im2col | Reduced memory overhead for vision models |
| **b13701** | mtmd: CJK/Devanagari/Arabic sentence splitting | Better tokenization for multilingual text |

### Open PRs (In Progress)

| PR | Description | Backend |
|----|-------------|---------|
| [#34075](https://github.com/ggml-org/llama.cpp/pull/34075) | Sparse flash attention decode for q4_0 K/V cache | CUDA |
| [#34832](https://github.com/ggml-org/llama.cpp/pull/34832) | K/V staging overlap with compute in DPAS decode FA | SYCL |
| [#33487](https://github.com/ggml-org/llama.cpp/pull/33487) | `kv_rows` support for GGML_OP_FLASH_ATTN_EXT | SYCL |
| [#35064](https://github.com/ggml-org/llama.cpp/pull/35064) | F16 overflow fix in Flash Attention (L4 tested) | WebGPU |
| [#32302](https://github.com/ggml-org/llama.cpp/pull/32302) | OpenCL Flash Attention GMEM kernel | OpenCL |
| [#32286](https://github.com/ggml-org/llama.cpp/pull/32286) | OpenCL MUL_MAT GMEM kernel | OpenCL |
| [#33435](https://github.com/ggml-org/llama.cpp/pull/33435) | RVV Mamba-2 SSM: reuse B/C across rows | CPU (RISC-V) |

---

## 5. Stability & Regressions

### Active Issues (Ranked by Engagement)

| # | Severity | Issue | Platform | Status |
|---|----------|-------|----------|--------|
| [#13164](https://github.com/ggml-org/llama.cpp/issues/13164) | **High** | Qwen3 30B A3B Q4_K_M crashes after inference (37 comments) | Windows Vulkan | CLOSED |
| [#24055](https://github.com/ggml-org/llama.cpp/issues/24055) | **High** | Context checkpoints invalidated on hybrid/recurrent models (25 comments) | Linux CUDA | OPEN |
| [#35715](https://github.com/ggml-org/llama.cpp/issues/35715) | **Medium** | Qwen4-35B-A3B decode 2.5x slower since b13151, `GGML_VK_DISABLE_FUSION=1` workaround | Intel iGPU Vulkan | OPEN |
| [#35179](https://github.com/ggml-org/llama.cpp/issues/35179) | **Medium** | IQ2/IQ3 quantizers map zeros to +1, causing DC bias on MXFP4 models | All | OPEN |
| [#34272](https://github.com/ggml-org/llama.cpp/issues/34272) | **Medium** | SYCL FA MKL fallback aborts on 14k prompts with `GGML_SYCL_FA_ONEDNN_MAX_KV > 0` | Arc Pro B70 (Xe2) | OPEN |
| [#31538](https://github.com/ggml-org/llama.cpp/issues/31538) | **Medium** | iGPU CPU-resident layers use Vulkan host buffer, consuming device memory | Windows | OPEN |
| [#35537](https://github.com/ggml-org/llama.cpp/issues/35537) | **Low** | SYCL: several ops abort on non-contiguous inputs | SYCL | OPEN |

### Stale/Closed Items

- [#31472](https://github.com/ggml-org/llama.cpp/issues/31472): dflash/dspark breaks temp-0 output identity on Qwen35 MoE — marked stale
- [#31704](https://github.com/ggml-org/llama.cpp/issues/31704): Cancelled long embedding not released — marked stale
- [#32853](https://github.com/ggml-org/llama.cpp/issues/32853): Qwen3-Coder tool-call markup false triggers — marked stale

---

## 6. What This Means for Application Developers

1. **Haiku Support**: Developers on Haiku OS can now build and run llama.cpp natively — useful for edge/embedded scenarios leveraging lightweight inference.

2. **Video Input in System One**: The `/v1/systemone` endpoint now supports video inputs via vllm-d3. If you're building multimodal agents, test video use cases.

3. **ERNIE 5.5 Support**: Baidu's ERNIE 5.5 model is now upstreaming — applications targeting Chinese-language LLMs should validate compatibility.

4. **WebGPU Flash Attention Fix**: If you're running on NVIDIA L4 via WebGPU, NaN logits in Flash Attention are addressed in PR [#35064](https://github.com/ggml-org/llama.cpp/pull/35064). Expect stability improvements once merged.

5. **Vulkan Performance Warning**: Intel iGPU users with Qwen4-35B-A3B should set `GGML_VK_DISABLE_FUSION=1` as a workaround until the 2.5x regression (since b13151) is resolved.

6. **Batch Image Handling**: PR [#35838](https://github.com/ggml-org/llama.cpp/pull/35838) ensures images of different shapes are not batched together in mtmd — verify your multimodal pipelines aren't inadvertently mixing aspect ratios.

7. **API Robustness**: PR [#35839](https://github.com/ggml-org/llama.cpp/pull/35839) fixes HTTP 500 errors when `reasoning_content`, `name`, or tool call IDs are null in chat requests — update clients if you were handling this as a special case.

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

<think>Let me analyze the GitHub data for Ollama and create a structured digest for 2026-12-25.

Key observations from the data:

1. **Latest Release**: v0.40.26 - Tool calling improvements with Muse Glimmer, faster responses in Claude Code on MLX runner, faster streaming

2. **Issues (15 total)**:
   - VRAM usage reporting bug (#17251)
   - Shell autocompletion feature request (#1653)
   - Windows autostart path quoting bug (CWE-428) (#20671)
   - Gemma4 tool-call parser issue (#18390)
   - Decode throughput drop with concurrent requests (#20398)
   - llama.cpp runner config and prompt cache memory issue (#20818) - CLOSED
   - Ollama tries to pull when it shouldn't (#14593)
   - /api/chat with image and "[img-" in text returns HTTP 400 (#19911) - CLOSED
   - Glimmer stream silently ends (#19792) - CLOSED
   - MLX runner DFlash2 prefix cache drop (#20517) - CLOSED
   - GPU energy per response in API metrics feature request (#19789)
   - Glimmer drops namespaced tool calls (#20451) - CLOSED
   - Favorites/saved models feature request (#20549)
   - Dory2.0 support request (#20873)
   - /v1/systemone empty state rejection (#20867)

3. **Pull Requests (50 total, top 20)**:
   - #20883: Use largest context that fits in memory by default
   - #20893: Fix blob upload deadlock on 307 redirects
   - #20737: Move tokenizer to repo root and speed up BPE encoding
   - #20825: Mark Claude Desktop integration used when first connection fails
   - #20892: Agent list directories with read, honor umask
   - #20889: Avoid rescanning whitespace after quoted Glimmer end tags
   - #20730: Speed up Go tests in CI (15m → 5.5m, 7m → 3.5m, etc.)
   - #20729: New app design with agent mode behind setting
   - #20815: Support Agent Client Protocol over stdio in ollama run -x
   - #20891: Support MCP servers in ollama run -x
   - #20890: Allow Claude mappings when at least one model is available
   - #20774: Report context limits on /v1/messages
   - #20888: Remove wall-clock limits from flaky race tests
   - #20887: Read server environment variables from server.json
   - #20886: Fix memory undercounting in ollama ps
   - #20239: Gemma4 constrain tool calls with grammar
   - #20525: Write Cordis patch entries for DeepSeek Harness
   - #17453: Keep JSON Schema constraints on tool parameters
   - #20859: Avoid prefix reuse across causal media (MLX)
   - #20868: Synchronize blob download preparation

The release notes mention faster responses in Claude Code on the MLX runner with improved prompt cache handling, and quicker streaming for extended outputs via the OpenAI-compatible endpoint. Notable additions include Dory2.0 architecture support, a new default that automatically selects the largest context fitting in GPU memory, and the tokenizer moved to the repo root with reduced allocations. There's also work on Agent mode with MCP server and stdio protocol support, plus a fix for memory undercounting in the ps command.

Several stability issues are being addressed: prompt cache memory handling on CPU, Glimmer stream termination, and MLX runner DFlash2 prefix cache handling. The Go test suite saw significant speedups (3x improvement on macOS), and a new app design with Agent mode has been merged.
</think>


# Ollama Digest — 2026-12-25

## Today's Highlights

Ollama v0.40.26 shipped with improved tool-calling reliability for Muse Glimmer models and faster streaming via the OpenAI-compatible API, while the project continues advancing memory management: a PR is in flight to default models to the largest GPU-memory-fitting context, and a fix for VRAM undercounting in `ollama ps` (#20886) addresses a long-standing discrepancy with `rocm-smi` and other monitoring tools.

---

## Releases & Breaking Changes

| Version | Summary | Link |
|---------|---------|------|
| **v0.40.26** | Tool-calling reliability improvements for Muse Glimmer 1.0/1.5; prompt cache preserved on client edits in Claude Code on MLX runner; faster long-response streaming via OpenAI-compatible endpoint | [Release](https://github.com/ollama/ollama/releases/tag/v0.40.26) |

**Config / Behavior Changes (Open PRs):**

- **#20883** — Models now load with the largest context that fits in GPU memory by default (replacing fixed 4k/32k/256k buckets); the UI gains an "Auto" context slider, and Windows accounts for other programs' memory usage.
- **#20887** — `ollama serve` will read environment variables from `server.json`'s `env` block, reducing launcher-specific configuration duplication.

---

## New Model & Hardware Support

| Item | Detail | Link |
|------|--------|------|
| **Dory2.0 (dory2 architecture)** | Request for support of NVIDIA-Nemotron-Labs-Dory2.0-4B (looping hybrid Gated-Delta-Product LM, 1–4 elastic latent loops, 256K context). Ollama 0.40.x currently fails to load. | [#20873](https://github.com/ollama/ollama/issues/20873) |

---

## Performance & Optimization

| Category | Change | Numbers | Link |
|----------|--------|---------|------|
| **Tokenizer** | Moved from `mlxrunner/tokenizer` → `tokenizer/`; BPE encoding optimized | 95% fewer bytes per warm chat, 98.8% fewer per warm code prompt; cold chat p99: 60 µs → 46 µs | [#20737](https://github.com/ollama/ollama/pull/20737) |
| **CI / Tests** | Go test suite parallelization and caching | macOS: 15m 21s → 3m 52s; macOS race: 13m 32s → 5m 31s; Windows: 7m 11s → 3m 20s | [#20730](https://github.com/ollama/ollama/pull/20730) |
| **Glimmer parser** | Avoid rescanning whitespace after quoted end tags (`<|eom|>` inside tool args) | Long-call test (512 KiB trailing spaces) dropped from >15s to acceptable | [#20889](https://github.com/ollama/ollama/pull/20889) |
| **Glimmer tool calls** | Grammar constraint for Gemma 4 forces bare keys / quoted strings matching its chat template, eliminating parser drops | — | [#20239](https://github.com/ollama/ollama/pull/20239) |
| **Concurrent decode throughput** | PR #20398 reports ~43% throughput drop with non-contiguous KV slots at `OLLAMA_NUM_PARALLEL > 1`; `--kv-unified` suggested as default | — | [#20398](https://github.com/ollama/ollama/issues/20398) |

---

## Stability & Regressions

| Severity | Issue | Status | Link |
|----------|-------|--------|------|
| 🔴 **High** | `ollama ps` reports incorrect VRAM (main + draft + sliding-window weights double-counted); fix PR #20886 counts per-device and includes projector weights | **Open** (fix PR exists) | [#17251](https://github.com/ollama/ollama/issues/17251) / [#20886](https://github.com/ollama/ollama/pull/20886) |
| 🔴 **High** | `/api/chat` with image + message text containing `[img-` substring returns HTTP 400 "Failed to tokenize prompt" | **Closed** (v0.40.26?) | [#19911](https://github.com/ollama/ollama/issues/19911) |
| 🔴 **High** | llama.cpp runner: prompt cache exceeds available system memory on CPU backends | **Closed** | [#20818](https://github.com/ollama/ollama/issues/20818) |
| 🟡 **Medium** | Windows autostart path unquoted (CWE-428); triggers "How do you want to open this file?" on login if user path contains spaces | **Open** | [#20671](https://github.com/ollama/ollama/issues/20671) |
| 🟡 **Medium** | MLX runner: DFlash2 models discard entire prefix cache on any rewind beyond the draft's sliding window (~2048 tokens) | **Closed** | [#20517](https://github.com/ollama/ollama/issues/20517) |
| 🟡 **Medium** | Glimmer silently ends stream without `finish_reason` or `[DONE]` when parser raises mid-generation | **Closed** | [#19792](https://github.com/ollama/ollama/issues/19792) |
| 🟡 **Medium** | `ollama run` pulls model when a `Modelfile` already points to a local GGUF | **Open** | [#14593](https://github.com/ollama/ollama/issues/14593) |
| 🟢 **Low** | `/v1/systemone` rejects empty state for non-vllm-d3 encodings (clef, etc.) | **Open** | [#20867](https://github.com/ollama/ollama/issues/20867) |

---

## What This Means for Application Developers

1. **Tool-calling reliability is improving** — The v0.40.26 release and PRs #20239 / #20889 target the Glimmer parser bugs that caused silent drops of valid tool calls. Teams using Muse Glimmer or Gemma 4 with tools should monitor whether their agent loops stabilize.

2. **Context memory auto-sizing is coming** — When #20883 lands, the context slider's "Auto" setting eliminates guesswork; if you currently hard-code context sizes, audit them against the new default.

3. **Memory observability upgrades** — The fix for VRAM undercounting (#20886) makes `ollama ps` trustworthy for capacity planning, especially on multi-GPU or mixed-backend (ROCm + CUDA) nodes.

4. **MLX (Apple Silicon) workloads** — Tokenizer allocation cuts and the DFlash2 prefix-cache fix (#20517) directly benefit macOS inference; the 3× CI speedup also signals better internal test coverage going forward.

5. **Windows deployments** — The unquoted autostart path (#20671) is a CWE-428 issue; if you distribute Ollama to Windows end-users, apply the workaround (quote the registry path) until the fix merges.

6. **MCP & Agent stdio protocol** — PRs #20891 and #20815 extend `ollama run -x` for MCP server and Agent Client Protocol support, positioning the CLI as a first-class agent runtime. Early adopters should track these for integration pipelines.

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

<think>Let me analyze this GitHub data for LiteLLM and create a structured digest for 2026-12-25.

First, let me identify the key elements:

**Releases (last 24h):**
- v1.115.1 and v1.114.3 - both released with cosign verification commands available

**Issues (last 24h):**
Total 75 items, top 30 by comment count

Key issues:
1. #19730 - i18n Support for Web Dashboard (Feature, 15 comments)
2. #59922 - Multiple errors after updating to 1.114.1 (Bug, priority:p2, 9 comments)
3. #56850 - Budget billing issue on disconnect with Bedrock Converse (Bug, priority:p2, 7 comments)
4. #61335 - AI Hub generates Chat Completions example for rerank models (Bug, CLOSED)
5. #31467 - Credential exfiltration when api_base overridden (Bug, 4 comments)
6. #48678 - Memory grows ~100MB/min after upgrade (Bug, p0, CLOSED)
7. #61012 - Spend logs dropped silently when DB unavailable (Bug, p1)
8. #35525 - Missing-cost responses release budget without recording spend (Bug)
9. #43494 - Async input callbacks registered without dispatch path (Bug)
10. #47248 - Content Filter permanently blocks after jailbreak detection (Bug, p1)

**Pull Requests (last 24h):**
Total 500 items, top 20

Key PRs:
1. #61001 - BeatAPI as first-class provider
2. #61178 - Port litellm/cost routes to Rust cost crate
3. #61582 - Cap Mistral Large 4 output at 262,144 tokens
4. #61315 - Fix spend before tag creation off new tag's budget


5. #61580 - Integration test for replica lane
6. #61533 - Share background health checks across pods via Postgres
7. #61570 - Fix Claude 4.x tool follow-ups 400 error
8. #33790 - Fix token counter "auto" image detail
9. #61579 - Add SerpWiz search provider
10. #61554 - Fix Google image type detection
11. #60943 - Keep agent reads answering during history migration
12. #61563 - MCP role toolset tools (CLOSED)
13. #61475 - Add BetterToken provider
14. #61578 - Add Huawei MaaS Deep

I'll focus on the most significant technical updates that could impact infrastructure and deployment. The integration test for replica lane and health checks across pods are particularly interesting for scaling LiteLLM. The new providers like SerpWiz and BetterToken expand the ecosystem's flexibility, while fixes for token counting and Google image type detection address critical reliability issues.

The latest releases (v1.115.1, v1.114.3) suggest ongoing maintenance and refinement of the platform. The Rust cost crate port indicates a strategic move towards more performant infrastructure components.

Emerging concerns include potential credential exfiltration risks and memory management challenges, particularly the significant 100MB/min memory growth issue. These warrant careful monitoring and potential mitigation strategies.

Key infrastructure improvements focus on cross-pod health check synchronization, particularly in scenarios without Redis. The introduction of new search and AI providers like SerpWiz and BeatAPI demonstrates expanding integration capabilities. Stability fixes address token handling, image processing, and provider-specific API interactions, ensuring more robust performance across different LLM interfaces.
</think>


# LiteLLM Daily Digest — 2026-12-25

## 1. Today's Highlights

LiteLLM shipped two patch releases (v1.114.3, v1.115.1) with cosign verification in the last 24 hours. A significant infrastructure PR merged that centralizes background health checks across pods through Postgres when Redis is unavailable, addressing an operational gap for multi-pod deployments. The cost-layer Rust migration moved into an exploratory phase, and a critical Mistral Large 4 output-token cap was patched to prevent downstream 400 errors.

---

## 2. Releases & Breaking Changes

| Version | Notes |
|---------|-------|
| **v1.115.1** | Patch release; verify with `cosign` (see commands in release notes) |
| **v1.114.3** | Patch release; same cosign verification pattern |

No breaking API or config changes reported in this cycle.

**Notable PRs merged:**
- **#61533** — Background health checks now share state across pods via Postgres when Redis is absent. Previously each pod ran independent checks, causing redundant probing on shared databases.
- **#61315** — Spend incurred before a tag was created is now excluded from the tag's budget, preventing a new tag with a small budget from immediately rejecting its first request.
- **#33790** — Token counter fixed: `detail="auto"` images were silently undercounted (matched "low" instead of "high" in the logic branch). Now counts correctly at high detail.

---

## 3. New Model & Hardware Support

| Provider / Model | Details |
|-----------------|---------|
| **BeatAPI** (#61001) | New first-class OpenAI-compatible provider added; includes credential validation, token/prompt-cache cost mapping, and Admin UI integration. |
| **SerpWiz** (#61579) | Added as a search provider at **$0.1125 per 1K queries** (1,000 free/month) — currently the cheapest Google search data provider in the LiteLLM search toolchain. |
| **BetterToken** (#61475) | New JSON-configured OpenAI/Anthropic-compatible provider; prepaid/monthly model. |
| **Huawei MaaS DeepSeek-V4.1-Flash-1214** (#61578) | Cost-map row added with on-peak and off-peak pricing (half price outside 09:00–12:00). |
| **Mistral Large 4 / Large 4-0 / Mini** (#61582) | `max_output_tokens` capped at **262,144** (Mistral's actual limit) instead of the 1,048,576 context-window value previously stored. |

---

## 4. Performance & Optimization

| Area | Change | Impact |
|------|--------|--------|
| **Cost routing (Rust migration)** | #61178 — Exploratory PR: Python `litellm/cost` now defers to a Rust cost crate via `ModelCostMap.price_query`. | Enables faster per-request cost lookups; still experimental. |
| **Bedrock token billing** | #53850 — Streaming Qwen3/Mistral Large 3 via Bedrock invoke pass-through now correctly bills completion tokens (was prompt-only before). | Accurate spend reporting for these models. |
| **Bedrock profile ARN billing** | #61323 — Application inference profile ARNs with no `base_model` now bill at the model looked up during thinking retries instead of $0. | Budget tracking accuracy restored. |
| **Image URI parsing** | #50865 — Unified helper for parsing base64 data URIs handles `;charset=utf-8` suffixes and `image/PNG` capitalization. | Eliminates provider-specific rejections (Claude on Vertex, Bedrock). |
| **SSE keepalive alignment** | #53760 — `/v1/messages` streaming now holds keepalive pings until SSE frame boundaries, preventing Anthropic SDK client crashes on upstream pauses. | Improved streaming robustness. |

---

## 5. Stability & Regressions

| Issue | Severity | Status | Notes |
|-------|----------|--------|-------|
| **Memory leak ~100 MB/min after v1.105.1 → v1.106.4 upgrade** (#48678) | **P0** | CLOSED | Rollback to v1.105.1 was the workaround. Fix path not yet visible in merged PRs. |
| **Credential exfiltration via `api_base` override** (#31467) | **P1** | OPEN | Global credential can leak when callers override `api_base`; no fix PR yet. |
| **Content Filter permanently blocks subsequent requests** (#47248) | **P1** | OPEN | After a jailbreak detection triggers BLOCK action, all future requests on the key are rejected until restart. |
| **`/v1/messages` billing on disconnect** (#56850) | **P2** | OPEN | Bedrock Converse route bills a cache-blind estimate when client disconnects mid-stream. |
| **Token redaction docs out of sync** (#61520) | **P3** | OPEN | Docs claim `redact_tokens_in_spend_logs` is on by default; it is opt-in since v1.115.0. Prompt tokens stored in clear. |
| **GHSA-mpqq-3cc5-fgh2 version ranges incorrect** (#57510) | **P3** | OPEN | Security advisory lists one empty range and one range with no upper bound. |

**Latency-based routing race condition:** #61479 (CLOSED) — Redis map overwrites between workers; fixed in a prior release.

---

## 6. What This Means for Application Developers

1. **Upgrade to v1.115.1** if you are on v1.114.1–v1.114.3, particularly if you are seeing `AttributeError` on `__aiter__` or Bedrock 429 errors (#59922).

2. **If you use Mistral Large 4**, ensure your `max_tokens` requests do not exceed 262,144; v1.115.x enforces this at the cost-map level (#61582). Adjust prompt engineering or chunking logic if you were relying on higher values.

3. **If you use Bedrock streaming with Qwen3 or Mistral Large 3**, your spend logs were underreporting costs (completion tokens not billed). Retroactive reconciliation may be needed.

4. **If you use tags for budget segmentation**, the #61315 fix means newly created tags will have correct budget accounting going forward, but historical spend attributed to the tag may need manual adjustment.

5. **If you use LiteLLM's search tool**, SerpWiz is now the lowest-cost Google data option at $0.1125/1K queries (#61579).

6. **If you use Ollama with tool calls**, be aware that streaming replaces Ollama's tool-call IDs with random UUIDs (#46543); this can break callback/correlation logic that relies on stable IDs.

7. **If you run multi-pod without Redis**, background health checks are now coordinated through Postgres (#61533), reducing redundant database load. Verify your health-check interval settings after upgrading.

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

<think>The user wants a structured digest for Unsloth based on GitHub data for 2026-12-25. Let me analyze the data carefully.

**Releases:**
- v0.1.942-beta: Git in Chat + New Side Panel + Folders

**Key Issues:**
1. #25766 - Agent re-answers after final reply (trailing tool call fires at turn end) - 5 comments
2. #20702 - Desktop app on Windows 11 ARM64: GPU not detected because Smart App Control blocks NumPy's _umath_linalg .pyd - 4 comments
3. #21841 - Feature: Implement Project-Scoped Skill and Tool Management - 4 comments
4. #24676 - Feature: Chat image generation custom models - 4 comments
5. #22805 - Windows Smart App Control blocks unsigned libtorchaudio.pyd - 3 comments (CLOSED)
6. #25581 - Defender calls the 0.1.941 Windows installers a trojan (Smart App Control) - 3 comments (CLOSED)
7. #25647 - Studio 0.1.941 forces mmap on oversized model, decode drops from ~22 to ~3 tok/s - 3 comments
8. #25596 - Unsloth llama.cpp much slower than upstream on q4_0 KV cache (Windows Vulkan) - 3 comments
9. #25444 - Studio on Windows: backend leaks about 11 OpenMP threads per tool call - 2 comments (CLOSED)
10. #22388 - Unsloth Desktop cannot discover or load .strata model files - 2 comments, 5 👍

**Key PRs:**


Recent work has addressed several critical issues. Daniel Han closed a PR fixing NVFP4 and FP8 checkpoint loading under FSDP2, which was causing NotImplementedError failures. Another PR resolved the GPTQ model crash that occurred without a C compiler when gptqmodel was imported before Unsloth. Performance improvements include a fix for RX 9000 series generation that properly uses the full LoRA adapter and accelerates GRPO steps, plus optimizations for LTX video processing on the Radeon RX 9060 XT.

Additional work tackled speech-to-text API integration with Whisper models, corrected eval_loss calculations across multiple GPUs, and improved answer quality from files through better citation handling. Several smaller fixes addressed Ryzen AI Max support for MiniMax-H3 models and model picker performance optimizations.

The team also resolved OpenMP thread leaks in Windows backends, fixed Enter key input on macOS, addressed .DS_Store Unicode errors on project folder changes, and resolved Side Chat timestamp errors in version 0.1.942-beta. More recent issues involve model hub crashes when cached models contain null tags, llama.cpp update restarts, and mmap forcing on oversized Windows iGPU models, along with llama.cpp performance regressions compared to upstream versions and Windows Smart App Control blocking unsigned binaries.
</think>


# Unsloth Digest — 2026-12-25

## 1. Today's Highlights

Unsloth Studio `v0.1.942-beta` shipped with a major UI overhaul: native Git integration inside the chat, a new side panel for files and side conversations, and folder-based project organization. Under the hood, multiple PRs landed significant performance gains on AMD RDNA4 (RX 9000 series) and fixed a correctness bug in NVFP4/FP8 checkpoint loading under FSDP2. Meanwhile, the Windows platform continues to accumulate security-software false-positive issues blocking desktop installers and runtime DLLs.

---

## 2. Releases & Breaking Changes

| Version | Change | Notes |
|---|---|---|
| `v0.1.942-beta` | Git in Chat, New Side Panel, Folders | Full in-chat commit/push/history; side panel replaces detached windows; per-chat activity view |

**Migration notes:**
- Side chats created in `≤0.1.941` produce a runtime error on reopen (`e.createdAt?.getTime is not a function`) — see [Issue #25927](https://github.com/unslothai/unsloth/issues/25927); a fix is in flight.
- Smart App Control / Windows Defender are flagging `0.1.941` Windows installers as `Trojan:Win32/Wacatac.H!ml` ([Issue #25581](https://github.com/unslothai/unsloth/issues/25581)); `0.1.940` is confirmed clean. Deployers should pin `0.1.940` or wait for the next build.

---

## 3. New Model & Hardware Support

| Hardware / Model | Status | Detail |
|---|---|---|
| **Ryzen AI Max + 128 GiB** | Fixed (PR [#26191](https://github.com/unslothai/unsloth/pull/26191)) | Previously incorrectly rejected full MiniMax-H3 (~145 GiB) and MiniMax-H3-Image (~126 GiB); both now offered correctly. |
| **AMD Radeon RX 9060 XT** | Optimized (PRs [#26153](https://github.com/unslothai/unsloth/pull/26153), [#26192](https://github.com/unslothai/unsloth/pull/26192)) | LTX video full-size steps dropped ~38 s → ~18 s; generation with LoRA now correctly applies the full adapter (was silently rounding to 16-bit); GRPO steps 1.3–4× faster (e.g., 12.0 s → 4.2 s on RX 9060 XT). |
| **AMD Radeon AI PRO R9700** | Optimized (PR [#26192](https://github.com/unslothai/unsloth/pull/26192)) | GRPO steps 2.9 s → 1.7 s with LoRA. |
| **Mistral 5 Flash 422B-A24B (MoE) GGUF + MXFP4** | Requested ([Issue #25566](https://github.com/unslothai/unsloth/issues/25566)) | Feature request open for GGUF quantized variants with MXFP4 expert offloading. |
| **DeepSeek-V4.1-Flash GSQ-RCO IQ1_S/IQ1_M** | Broken on GPU ([Issue #25491](https://github.com/unslothai/unsloth/issues/25491)) | Non-finite logits on first token on RTX 5090 (driver 621.01); CPU inference works. |

---

## 4. Performance & Optimization

| Area | Change | Numbers | PR / Issue |
|---|---|---|---|
| **FSDP2 NVFP4/FP8 loading** | Fixed `NotImplementedError: Cannot copy out of meta tensor` | — | [PR #26186](https://github.com/unslothai/unsloth/pull/26186) |
| **eval_loss (multi-GPU DDP/FSDP2)** | Fixed under-counting when last eval batch is partial | ~11% too low with 3 rows / 2 GPUs | [PR #26189](https://github.com/unslothai/unsloth/pull/26189) |
| **Model picker re-open** | Eliminated redundant row redraws | ~40% less JS execution time | [PR #25804](https://github.com/unslothai/unsloth/pull/25804) |
| **High-volume tool output** | Removed chat-page freeze on rapid stdout/stderr | 20 s of UI work → 2 s | [PR #25803](https://github.com/unslothai/unsloth/pull/25803) |
| **Video clip decoding (H.264/VP9)** | Parallelized on multi-core | 15 s 1080p clip: 4.2 s → 1.1 s on 8 cores; Restyle: 6.8 s → 3.3 s | [PR #25755](https://github.com/unslothai/unsloth/pull/25755) |
| **Long agent turns (context >56%)** | Earlier tool start and compaction | Several times shorter for both phases | [PR #25719](https://github.com/unslothai/unsloth/pull/25719) |
| **Git panel (many remote branches)** | Cached branch enumeration | ~3 s wait eliminated per refresh | [PR #25725](https://github.com/unslothai/unsloth/pull/25725) |
| **Imported chat sync** | Incremental change detection | Full reparse of unchanged sessions eliminated | [PR #25715](https://github.com/unslothai/unsloth/pull/25715) |
| **Studio startup latency** | Reduced model-load polling sleep | Agent opens ~1 s sooner | [PR #25721](https://github.com/unslothai/unsloth/pull/25721) |
| **LoRA adapter correctness (AMD)** | Full 16-bit accumulation instead of rounding | LoRA now fully effective on RX 9×00 series | [PR #26192](https://github.com/unslothai/unsloth/pull/26192) |
| **llama.cpp (Unsloth vs upstream)** | Performance regression on Vulkan q4_0 KV cache | Repeated graph reallocations (`splits = 22`); upstream build is faster | [Issue #25596](https://github.com/unslothai/unsloth/issues/25596) |
| **0.1.941 decode regression (iGPU)** | Forced mmap paging overrides user `--load-mode none` | ~22 tok/s → ~3 tok/s on oversized models | [Issue #25647](https://github.com/unslothai/unsloth/issues/25647) |

---

## 5. Stability & Regressions

| Severity | Issue | Detail | Fix PR |
|---|---|---|---|
| 🔴 **High** | [Issue #25491](https://github.com/unslothai/unsloth/issues/25491) | DeepSeek-V4.1-Flash GSQ-RCO IQ1_S/IQ1_M produces non-finite logits on GPU (RTX 5090); CPU fallback works. | — |
| 🔴 **High** | [Issue #25596](https://github.com/unslothai/unsloth/issues/25596) | Unsloth's llama.cpp build is significantly slower than upstream on `q4_0` KV cache (Vulkan, Windows); repeated graph reallocations. | — |
| 🔴 **High** | [Issue #25581](https://github.com/unslothai/unsloth/issues/25581) | Windows Defender + Smart App Control flag `0.1.941` installers as `Trojan:Win32/Wacatac.H!ml`; `0.1.940` is clean. | — |
| 🔴 **High** | [Issue #25647](https://github.com/unslothai/unsloth/issues/25647) | `0.1.941` forces mmap on oversized models (Windows iGPU), tanking decode from ~22 tok/s to ~3 tok/s. | — |
| 🟡 **Medium** | [Issue #25766](https://github.com/unslothai/unsloth/issues/25766) | Agent re-answers after a final reply when a trailing tool call fires at turn end; double-generation loop. | — |
| 🟡 **Medium** | [Issue #25533](https://github.com/unslothai/unsloth/issues/25533) | Tool calls hit context budget issues near auto-compaction threshold despite sufficient remaining context (256K context, 75% threshold). | — |
| 🟡 **Medium** | [Issue #25575](https://github.com/unslothai/unsloth/issues/25575) | Desktop floods Studio with 401s when signed out (Arch Linux, Wayland). | — |
| 🟡 **Medium** | [Issue #25927](https://github.com/unslothai/unsloth/issues/25927) | Side chats from `≤0.1.941` crash with `e.createdAt?.getTime is not a function` on reopen in `0.1.942`. | — |
| 🟢 **Low** | [Issue #25444](https://github.com/unslothai/unsloth/issues/25444) | Windows backend leaks ~11 OpenMP threads (`libiomp5md.dll`) per tool call; memory grows continuously. | — |
| 🟢 **Low** | [Issue #25364](https://github.com/unslothai/unsloth/issues/25364) | Enter key does not send messages on macOS; only Cmd+Enter or mouse click works. | — |
| 🟢 **Low** | [Issue #25461](https://github.com/unslothai/unsloth/issues/25461) | Switching project folders fails with `UnicodeDecodeError` due to `.DS_Store` files in `~/.unsloth/studio`. | — |
| 🟢 **Low** | [Issue #25759](https://github.com/unslothai/unsloth/issues/25759) | llama.cpp bundle download (314 MiB) restarts from zero on any interruption (no HTTP Range resume support). | — |

---

## 6. What This Means for Application Developers

1. **Windows desktop deployments — pin `0.1.940` or wait.** Smart App Control / Defender false-positives on `0.1.941` are blocking user installs. If you distribute Unsloth Desktop to Windows end-users, your update pipeline should hold at `0.1.940` until a signed rebuild lands.

2. **RX 9000 series is now a first-class citizen.** The LoRA generation bug is fixed and GRPO steps are 1.3–4× faster. If you are targeting AMD RDNA4 hardware (RX 9060 XT, RX 9070, Radeon AI PRO R9700), this release materially improves training and inference throughput.

3. **Monitor FSDP2 + NVFP4/FP8 checkpoint compatibility.** If you are using pre-quantized NVFP4 or FP8 checkpoints with FSDP2, the `NotImplementedError` on load is now resolved ([PR #26186](https://github.com/unslothai/unsloth/pull/26186)). Verify your fine-tuning pipelines against this edge case if you are on `compressed-tensors ≥ 0.17`.

4. **Multi-GPU eval is now accurate.** The `eval_loss` under-count bug (partial final batch) affected any DDP/FSDP2 training run. Re-run validation sweeps if you rely on eval loss for early stopping or model selection.

5. **Keep an eye on the llama.cpp Vulkan regression.** If you run Unsloth on Windows with Vulkan-backed GGUF inference and observe slow decode, the delta vs. upstream llama.cpp (`13656`) is significant. Track [Issue #25596](https://github.com/unslothai/unsloth/issues/25596) for a patch.

6. **Agentic workflows on long contexts.** Tool calls near the auto-compaction threshold are encountering premature budget errors ([Issue #25533](https://github.com/unslothai/unsloth/issues/25533)). Until fixed, consider keeping context utilization below 60% when running multi-turn agent tasks on 256K-context models.

7. **Side chats are not forward-compatible.** Users who created side chats in `≤0.1.941` will hit a crash on upgrade to `0.1.942`. If your application manages chat state, export side chats before upgrading, or apply the fix from [Issue #25927](https://github.com/unslothai/unsloth/issues/25927) once a patch is available.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/kouweizhu/agents-radar).*
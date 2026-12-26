# AI Infrastructure Digest 2026-12-26

> Generated: 2026-12-26 02:35 UTC | Projects covered: 6

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## Cross-Project Comparison

<think>The user wants a cross-project comparison report synthesizing all five digests I've created. Let me analyze the data across all projects and create a comprehensive, professional comparison report.

Key observations:

1. **Activity Comparison:**
- vLLM: Most active with v0.36.0 release, 1,055 commits, 427 contributors
- SGLang: Active development, no releases today, multiple backends
- llama.cpp: 9 commits on dev branch, multi-backend optimization
- Ollama: Moderate activity, 50 PRs, 19 issues updated
- LiteLLM: High activity, 500 PRs, 34 issues, no releases
- Unsloth: Active, no releases, 500 PRs, 35 issues


2. **Model Support Race:**
- vLLM leads with Qwen4 MoE support across NVIDIA/AMD ROCm/Intel XPU
- SGLang adding DeepSeek-V4.1 image support on Ascend NPU, MLU MoE support
- llama.cpp: Qwen4 OpenCL optimization, Ascend NPU support emerging
- Unsloth: DeepSeek-V4.1 training optimization
- Ollama: Q4XS quantization request for Qwen4

3. **Performance Frontier:**
- KV offloading is the major focus area with multiple projects working on it (vLLM's TP-agnostic offloading, Mooncake P2P, HiSparse integration), while quantization advances through vLLM's EPLB for MXFP4/NVFP4, llama.cpp's SYCL XMX completion, and SGLang's MXFP4 support for MI350X. Backend optimization spans CUDA graphs in vLLM, SYCL XMX in llama.cpp, and multi-GPU strategies in SGLang, with RL/speculative decoding getting attention across vLLM and SGLang.

4. **Layer Positioning:**
- Each project targets different infrastructure layers, from low-level optimization engines like llama.cpp to high-level training frameworks like Unsloth.

5. **Trend Signals:**
- Multi-backend expansion is accelerating (AMD ROCm, Intel XPU, Intel MLU, Ascend NPU), agentic architecture is driving new requirements like session-aware KV hints and adaptive batching, and the quantization landscape is evolving from FP8 toward next-generation formats like NVFP4/MXFP4.

- Model Runner V2 and CUDA graph lifecycle management in vLLM point toward elastic inference, while agent frameworks like LiteLLM are pushing toward automatic tool attachment and gateway-level abstraction, and training systems are adapting to support reasoning models with persistent thinking across turns.
</think>


# AI Inference Infrastructure — Cross-Project Digest
**Date:** 2026-12-26 | **Scope:** vLLM · SGLang · llama.cpp · Ollama · LiteLLM · Unsloth

---

## 1. Ecosystem Overview

The AI infrastructure stack is entering a consolidation phase with fragmented multi-backend support as the defining challenge. The six projects surveyed today collectively represent the full spectrum of serving, runtime, gateway, and fine-tuning layers — and all of them are simultaneously expanding hardware reach beyond NVIDIA CUDA while hardening KV cache infrastructure for the next generation of agentic workloads. Qwen4 MoE is the competitive battleground across all inference engines, DeepSeek-V4.1 is the proving ground for multimodal and training optimizations, and the quantization format wars have shifted from FP8 to NVFP4/MXFP4 as the precision target for MoE efficiency. Meanwhile, LiteLLM's gateway layer and Unsloth's training layer both reveal that the industry is treating agent-native features — persistent reasoning, tool-call routing, session-keyed state — as first-class product requirements, not afterthoughts.

---

## 2. Activity Comparison

| Project | Releases (24h) | Issues Updated | PRs Updated | Key Driver |
|---------|:--------------:|:--------------:|:-----------:|------------|
| **vLLM** | **v0.36.0** ✅ | ~20 tracked | ~20 merged | KV offloading, Qwen4 MoE cross-backend |
| **SGLang** | None | 19 | 50 | Multi-backend enablement, tool parsers |
| **llama.cpp** | None (dev only) | ~15 | ~15 | SYCL XMX completion, Vulkan fix |
| **Ollama** | None | 19 | 50 | Memory accounting, CLI redesign |
| **LiteLLM** | None | 34 | 500 | Security fix, spend logging, MCP gateway |
| **Unsloth** | None | 35 | 500 | LoRA NVFP4/MXFP4 fix, DeepSeek-V4.1 train opt |

**Observations:**
- **vLLM** is the only project with a tagged release today, carrying the most substantial cross-project feature delta (Qwen4 MoE, three backends, Amazon-FMR Ergo, RL framework compatibility). Its 1,055-commit release cycle reflects sustained high velocity.
- **LiteLLM and Unsloth** show the highest raw activity volume (500 PRs each), consistent with their role as high-level orchestration and training layers where small contributions accumulate rapidly.
- **SGLang, Ollama, and llama.cpp** are in a mid-cycle stabilization phase with no releases but active bug fixing and backend work.

---

## 3. Model Support Race

| Model / Architecture | vLLM | SGLang | llama.cpp | Ollama | Unsloth | Leader |
|----------------------|:----:|:------:|:---------:|:------:|:-------:|--------|
| **Qwen4 MoE** | ✅ Full (NVIDIA + ROCm + XPU) | 🟡 Partial (MLU) | 🟡 OpenCL prefill opt | 🟡 Q4XS request filed | 🟡 Train opt | **vLLM** |
| **DeepSeek-V4.1** | 🟡 TP-agnostic offloading | ✅ Image on Ascend NPU | 🟡 Train opt | — | ✅ Gradient checkpointing fix | **SGLang / Unsloth** |
| **GLM-5.4** | 🟡 Qwen4 recipes | ✅ MXFP4 on MI350X | — | — | — | **SGLang** |
| **Qwen3.5 VL** | 🟡 ViT CUDA graphs | ✅ DFlash MRoPE | — | — | — | **SGLang** |
| **FLUX.3 klein** | — | — | — | — | ✅ INT8 on RTX 40 | **Unsloth** |
| **Ling 3.3 Flash** | — | — | — | — | 🟡 Feature request | **Unsloth** |
| **Amazon-FMR Ergo** | ✅ NVIDIA + AMD MI | — | — | — | — | **vLLM** |
| **Molmo2** | ✅ Encoder CUDA graphs | — | — | — | — | **vLLM** |

**Verdict:** vLLM leads on Qwen4 MoE with the broadest hardware coverage. SGLang is the most aggressive on heterogeneous backends (Ascend NPU, Cambricon MLU, T-Head PPU, Apple Silicon). llama.cpp is the only project with meaningful Ascend NPU support via native CANN/AscendC build paths. Unsloth is the only project optimizing training for DeepSeek-V4.1. Ollama's model support is largely community-driven via GGUF imports, creating a lag compared to first-class integrations.

---

## 4. Performance Frontier

### Where Optimization Effort Concentrates

| Optimization Domain | Projects Active | Intensity |
|---------------------|:---------------:|:---------:|
| **KV Offloading** | vLLM, SGLang | 🔴 Critical mass |
| **Quantization (NVFP4/MXFP4)** | vLLM, SGLang, Unsloth, llama.cpp | 🔴 Active |
| **Speculative / RL Batching** | vLLM, SGLang | 🟠 High |
| **Multi-Backend (ROCm, XPU, MLU, NPU)** | All | 🟠 High |
| **CUDA Graph / JIT Kernels** | vLLM, llama.cpp | 🟡 Active |
| **MoE Kernel Efficiency** | All inference engines | 🟡 Active |
| **Scheduler Optimization** | vLLM, SGLang, llama.cpp | 🟡 Active |
| **Session / Agentic KV Reuse** | vLLM | 🟡 Early-stage RFC |
| **Tool-Call Parsing** | vLLM, SGLang, Ollama, LiteLLM | 🟡 Ongoing |
| **Local Runtime Memory** | Ollama, llama.cpp, Unsloth | 🟡 Ongoing |

### Key Findings

**KV Offloading is the highest-stakes race.** vLLM's 20+ open issues and PRs on offloading represent the most concentrated optimization effort in the ecosystem. The focus has shifted from "does offloading work?" to "can we make it zero-overhead?" with TP-agnostic layouts, HiSparse hybrid models, Mooncake P2P peer-to-peer transfer, and holemiss repair policies all in simultaneous development. SGLang is a step behind but has comparable prefill/decode decoupling work.

**Quantization is entering a new phase.** The migration from FP8 to NVFP4/MXFP4 (4-bit block floating point) is underway across all inference engines. llama.cpp's SYCL XMX completion enables Intel GPUs to run these formats efficiently. vLLM's EPLB expansion for packed MXFP4/NVFP4 backends removes the last quantization-path gaps. SGLang's GLM-5.4 MXFP4 recipe for MI350X shows AMD is in the race.

**Speculative decoding is productionizing.** vLLM's RL-framework integration work (P3M, OpenRLHF, veRL compatibility), adaptive batch admission, and scheduler skip-speculative-padding optimization signal that speculative decoding has moved from research to infrastructure. SGLang's AMD n-gram spec-dec fix shows this extends to non-NVIDIA backends.

**Kernel-level work is accelerating on llama.cpp.** The 9 commits today include SYCL XMX dense dequant (a 2–4× potential speedup on Intel Data Center GPUs), OpenCL Qwen4 prefill kernels, and a 64× reduction in CONCAT kernel launch counts. This reflects llama.cpp's position as the default runtime for non-CUDA hardware.

---

## 5. Layer Positioning

```
┌─────────────────────────────────────────────────────────────────────────┐
│  GATEWAY / ORCHESTRATION                                                 │
│  LiteLLM ────────────────────────────────────────────────────────────── │
│  Abstracts 100+ providers behind OpenAI-compatible API; budget, routing, │
│  guardrails, MCP gateway, observability. No inference engine of its own. │
│                                                                         │
│  TRAINING / FINE-TUNING                                                  │
│  Unsloth ────────────────────────────────────────────────────────────── │
│  LoRA/full-finetune on llama.cpp + HuggingFace; Studio UI; multi-GPU    │
│  FSDP2; NVFP4/MXFP4 adapter training; reasoning-preservation in agents. │
│                                                                         │
│  LOCAL RUNTIME                                                           │
│  Ollama ──────── llama.cpp ───────────────────────────────────────────  │
│  End-user facing. Downloads GGUF models, runs locally. Ollama wraps      │
│  llama.cpp with a user-friendly API and CLI. Emphasis on zero-config.    │
│                                                                         │
│  INFERENCE ENGINE (Serving)                                              │
│  vLLM ──────── SGLang ────────────────────────────────────────────────  │
│  High-throughput production serving. Both compile against CUDA/SYCL/     │
│  ROCm/XPU backends. SGLang adds RadixAttention, DSP, DSL for pipelines. │
│  vLLM focuses on raw throughput and offloading; SGLang on flexibility.   │
└─────────────────────────────────────────────────────────────────────────┘
```

| Layer | Primary Projects | Key Differentiator |
|-------|-----------------|-------------------|
| **Gateway** | LiteLLM | Provider abstraction, budget management, observability |
| **Training / Fine-tuning** | Unsloth | Speed (2–5× faster than HF), NVFP4/MXFP4 training, Studio UX |
| **Local Runtime** | Ollama + llama.cpp | llama.cpp is the engine; Ollama is the distribution layer |
| **Inference Engine** | vLLM + SGLang | vLLM = throughput and offloading depth; SGLang = flexibility and DSL |

**Critical insight for decision-makers:** These projects are not competitors in the traditional sense — they occupy adjacent layers and increasingly depend on each other. Unsloth fine-tunes GGUF models that Ollama serves. LiteLLM proxies to both vLLM and SGLang backends. llama.cpp is the runtime substrate that Ollama wraps and that Unsloth trains on. Decisions at one layer constrain or enable capabilities at others.

---

## 6. Trend Signals

### What Application and Agent Developers Should Watch

#### 🔴 High-Priority Signals

**1. Agentic KV infrastructure is arriving in production engines.**
vLLM's RFCs on session-aware KV hints (#52113) and unified store admission (#76227) are not academic — they directly address the multi-turn, tool-use, branching-reasoning workload patterns that define modern agentic applications. The gap between "KV cache for single-turn inference" and "KV cache for 50-turn agentic traces" is substantial, and vLLM is building toward closing it. Teams running long-horizon agents should monitor these RFCs closely and consider providing workload characteristics to shape the admission API.

**2. Multi-backend support is no longer optional for production infrastructure.**
Today shows simultaneous development across AMD ROCm (vLLM, SGLang, llama.cpp), Intel XPU (vLLM, llama.cpp), Cambricon MLU (SGLang), Ascend NPU (SGLang, llama.cpp), and T-Head PPU (SGLang). Infrastructure teams that have been NVIDIA-only should treat multi-backend testing as a 2026 requirement, not a future consideration. The hardware diversity is driven by cost (MI350X, Intel Data Center GPUs), geography (Ascend for China markets), and specialization (MLU for certain MoE patterns).

**3. Quantization is evolving from FP8 to NVFP4/MXFP4.**
The next generation of MoE models (Qwen4 MoE, GLM-5.4, Ling 3.3) is designed around NVFP4 and MXFP4 precision, not FP8. All inference engines are racing to support these formats. Teams should begin evaluating NVFP4 as the standard precision for new deployments, as FP8-based optimization work may become obsolete faster than expected.

**4. RL post-training infrastructure is embedding itself in serving layers.**
vLLM's RL framework compatibility work (P3M, OpenRLHF, veRL) and adaptive batch admission for rollout batches (#68546) signal that the boundary between inference serving and training data generation is blurring. If your infrastructure handles both training and inference, vLLM is becoming a candidate for both roles.

#### 🟠 Medium-Priority Signals

**5. Tool-call parsing remains fragile across all layers.**
The number of active tool-parser bugs across vLLM (Qwen3.5 thinking budget leak, LFM2.5 repeated tool bodies, DeepSeek DSML self-closing tags), SGLang (k2_horizon JSON format, gpt-oss dot-separated names, reasoning effort empty content), and Ollama (Inkling 2 Mini stop list) represents a systemic quality gap. Any agentic application that relies on structured tool calls should implement robust parsing fallbacks and not assume correct markup from any model or engine combination.

**6. Local and edge inference is gaining production-grade tooling.**
Ollama's memory accounting fixes (VRAM reporting, update streaming), llama.cpp's SYCL XMX completion for Intel Data Center GPUs, and Unsloth's INT8 loading on non-compilable PCs all point toward a maturing edge inference stack. The gap between "local demo" and "local production" is narrowing.

**7. Hot reload and elastic inference are close to landing in vLLM.**
The combination of live engine reconfiguration (#73184), CUDA graph lifecycle management (#77119), and gRPC loopback serving (#71356) means vLLM is approaching the elastic serving capabilities that production Kubernetes deployments require. This would eliminate one of the longest-standing operational friction points for vLLM in production environments.

---

## Summary Table

| Signal | Projects Affected | ETA | Action |
|--------|------------------|-----|--------|
| Agentic KV reuse APIs | vLLM | 2026 Q1–Q2 | Engage with RFCs; profile your multi-turn workloads |
| NVFP4/MXFP4 as standard precision | All inference engines | 2026 Q1 | Audit current FP8 pipelines; plan migration |
| Multi-backend production readiness | All | 2026 ongoing | Add AMD ROCm / Intel XPU to CI matrix |
| Tool-call parser stability | vLLM, SGLang, Ollama | 2026 Q1 | Implement client-side tool-call validation |
| Elastic serving (vLLM hot reload) | vLLM | 2026 Q1–Q2 | Evaluate for zero-downtime deployments |
| RL serving embedded in vLLM | vLLM | 2026 Q2 | Assess for rollout infrastructure if running RL training |
| Ascend NPU support | SGLang, llama.cpp | 2026 Q1 | Plan China-market inference stack |
| Local inference production tooling | Ollama, llama.cpp, Unsloth | 2026 Q1 | Evaluate for on-device agent deployments |

---

*Cross-project digest compiled from github.com/vllm-project/vllm, github.com/sgl-project/sglang, github.com/ggml-org/llama.cpp, github.com/ollama/ollama, github.com/BerriAI/litellm, and github.com/unslothai/unsloth on 2026-12-26.*

---

## Per-Project Reports

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

<think>The user wants me to generate a vLLM digest for 2026-12-26 based on the provided GitHub data. Let me analyze the data and create a structured digest with the requested sections.

Let me go through the key information:

**Latest Releases:**
- v0.36.0 released with 1,055 commits from 427 contributors (107 new)
- New models: Qwen4 MoE across NVIDIA, AMD ROCm, and Intel XPU with RedHat NVFP4 and DGX Spark recipes
- Amazon-FMR Ergo on NVIDIA and AMD MI

**Latest Issues (Top by comments):**
1. #38175 - ViT Full CUDA Graph support (78 comments) - multimodal models
2. #71356 - Complete GrpcLlm for gateway loopback serving (47 comments)
3. #52113 - Session-Aware KV Cache Hints for Agentic Workloads (35 comments)
4. #77160 - Zero overhead for OffloadingConnector (30 comments)
5. #73184 - Live engine reconfiguration: hot reload (29 comments)
6. #61886 - TP-agnostic KV offloading (23 comments)
7. #68777 - vLLM patches/workarounds in RL frameworks (22 comments)
8. #76227 - Unified store admission for agentic/multi-turn workloads (21 comments)
9. #72414 - NixlConnector bound prefiller KV pinning (14 comments)
10. #39697 - Qwen3.5 thinking_token_budget bug (13 comments)
11. #58147 - Qwen3 parser tool-call markup bug (13 comments)
12. #73859 - HiSparse + KV offloading for hybrid models (13 comments)
13. #65172 - Holemiss: Selective KV cache repair (11 comments)
14. #49238 - Decode segfault on NIXL after prefill pod restart (10 comments)


15. #76426 - Lazy SimpleCPUOffload copies blocks forever (10 comments)
16. #62243 - Modular Architecture for Mooncake P2P KV Connector (9 comments)
17. #68546 - Adaptive admission for RL rollout batches (8 comments)
18. #77119 - CUDA graph lifecycle in Model Runner V2 (8 comments)
19. #68678 - Batched, serializable connector-manager interface (7 comments)
20. #76456 - Key-based linear kernel dispatch (7 comments)

**Latest Pull Requests (Top):**
1. #77417 - Enable EPLB for packed MXFP4 and NVFP4 backends
2. #77831 - [Perf][HiSparse] Call finish_kv_update in DeepseekV32Attention
3. #77535 - [Bugfix][RL] Use pinned memory for auxiliary output copies
4. #77963 - [Benchmark] Avoid FP16 staging in the FP8 reshape-and-cache benchmark
5. #72510 - [MM] Add encoder CUDA graph support for Molmo2
6. #77962 - [ROCm][Perf][DSv4/4.1] Launch the K cache gather with workers first
7. #77624 - [Bugfix][KV Offload] Clamp recorded offload hit
8. #77526 - [KV Offload] Preserve decode checkpoints after preemption recovery
9. #73567 - [Core] Wait for in-flight output instead of self-preempting
10. #77814 - [Recipes] GLM-5.3-Flash: add Hygon BW1100 8x channel FP8 W8A8
11. #75239 - [MoRIIO] WRITE from a pipeline-parallel TP1 prefill into TP8+DCP8 decode
12. #77961 - [Bugfix][Tool Parser] Stop streaming LFM2's repeated tool-call body
13. #77684 - [Bugfix][HiSparse] Use CUDA device pointers for bidirectional host KV DMA
14. #77959 - [Bugfix] Register calling stream on auxiliary tensors
15. #69887 - [Bugfix][Perf][Scheduler] Skip speculative padding for fresh one-token prompts
16. #73013 - [Bugfix][Core] Check sampler buffer limits at EngineCore admission
17. #56536 - docs: fix 'allows to' grammar in Quark quantization docs
18. #77958 - [Bugfix][Tool Parser] Support self-closing DeepSeek DSML invoke tags
19. #70729 - [Bugfix][CPU] Fix weight reload for unquantized MoE and AMX MLA
20. #77935 - [Bugfix][Tool Parser] Ignore Step3 markers inside open steptml:parameter

Now I need to organize these into the requested sections. Let me structure this as a comprehensive digest covering the major changes, bug fixes, and performance improvements across KV offloading, tool parsing, scheduler optimizations, and CPU backend fixes.
</think>


# vLLM Daily Digest — 2026-12-26

---

## 1. Today's Highlights

v0.36.0 has landed, representing 1,055 commits from 427 contributors and bringing first-class Qwen4 MoE support across NVIDIA, AMD ROCm, and Intel XPU with new RedHat NVFP4 and DGX Spark deployment recipes. The community continues to focus heavily on KV offloading infrastructure, with multiple PRs targeting zero-overhead offloading connectors and unified store admission for agentic workloads, while a new RFC (#77119) proposes formalizing CUDA graph lifecycle management for Model Runner V2 to support hot reload and elastic execution.

---

## 2. Releases & Breaking Changes

| Version | Key Changes |
|---------|-------------|
| **v0.36.0** | 1,055 commits; 107 first-time contributors. Qwen4 MoE support (NVIDIA, AMD ROCm, Intel XPU); Amazon-FMR Ergo support; RedHat NVFP4 and DGX Spark deployment recipes (#71659, #71866, #60650, #74366). |

*No breaking API changes reported in the last 24 hours.*

---

## 3. New Model & Hardware Support

### New Model Support
- **Qwen4 MoE** — Multi-head-of-experts architecture now supported across all major backends ([#71659](https://github.com/vllm-project/vllm/pull/71659), [#71866](https://github.com/vllm-project/vllm/pull/71866), [#60650](https://github.com/vllm-project/vllm/pull/60650), [#74366](https://github.com/vllm-project/vllm/pull/74366))
- **Amazon-FMR Ergo** — Added on NVIDIA and AMD MI backends
- **GLM-5.3-Flash** — New Hygon BW1100 8× channel FP8 W8A8 recipe ([#77814](https://github.com/vllm-project/vllm/pull/77814))
- **Molmo2** — Image encoder CUDA graph support added ([#72510](https://github.com/vllm-project/vllm/pull/72510))

### Backend / Hardware Updates
| Area | Update |
|------|--------|
| **ROCm** | K cache gather kernel for DeepSeek-V4/V4.1 now launches on `(workers, requests)` grid to prevent single-die bottleneck on MI350X ([#77962](https://github.com/vllm-project/vllm/pull/77962)) |
| **Intel XPU** | Explicit support in Qwen4 MoE release notes |
| **Hygon** | BW1100 8× channel FP8 W8A8 added to model taxonomy ([#77814](https://github.com/vllm-project/vllm/pull/77814)) |

### Quantization
- **EPLB for Packed MXFP4 / NVFP4** — Backends previously excluded from EPLB capability declarations now enabled ([#77417](https://github.com/vllm-project/vllm/pull/77417))

---

## 4. Performance & Optimization

### Landed / Merged
| PR | Description | Impact |
|----|-------------|--------|
| [#77962](https://github.com/vllm-project/vllm/pull/77962) | DeepSeek-V4/V4.1 K cache gather: workers-first grid launch | Stops prefill stalls on MI350X with uneven prompts |
| [#77831](https://github.com/vllm-project/vllm/pull/77831) | HiSparse `finish_kv_update()` called per-layer in `DeepseekV32Attention` | Overlaps prefill mirroring; reduces host mirroring latency |
| [#73567](https://github.com/vllm-project/vllm/pull/73567) | Core: wait for in-flight output instead of self-preempting with async scheduling | Eliminates spurious preemption under async scheduling race |
| [#69887](https://github.com/vllm-project/vllm/pull/69887) | Scheduler: skip speculative padding for fresh one-token prompts and mixed batches | Reduces compute waste in speculative decode |
| [#72510](https://github.com/vllm-project/vllm/pull/72510) | Molmo2 encoder CUDA graph support | Enables full-image-span graph capture for multimodal encoder |
| [#77963](https://github.com/vllm-project/vllm/pull/77963) | Benchmark: avoid FP16 staging in FP8 reshape-and-cache benchmark | Removes 64 GiB extraneous allocation on 32 GiB destination |

### In Progress (Open RFCs / Tracking Issues)
| Issue | Topic | Goal |
|-------|-------|------|
| [#77119](https://github.com/vllm-project/vllm/issues/77119) | CUDA graph lifecycle in Model Runner V2 | Formalize recapture API for elastic EP, hot reload, startup calibration |
| [#77160](https://github.com/vllm-project/vllm/issues/77160) | Zero-overhead OffloadingConnector | Idle connector has no measurable impact; no latency penalty on store path |
| [#73184](https://github.com/vllm-project/vllm/issues/73184) | Live engine reconfiguration: hot reload & planned warm restart | Eliminate multi-minute restart cost for large models |
| [#52113](https://github.com/vllm-project/vllm/issues/52113) | Session-aware KV cache hints for agentic workloads | Allow applications to guide cache reuse (tool waits, branch completion, prefix sharing) |
| [#76227](https://github.com/vllm-project/vllm/issues/76227) | Unified store admission for agentic/multi-turn workloads | On multi-turn traces, admission policy matters more than eviction policy |
| [#68546](https://github.com/vllm-project/vllm/issues/68546) | Adaptive admission for RL rollout batches under KV pressure | Automatic batch rejection when KV headroom is insufficient |

### KV Offloading (Active Development)
- **TP-agnostic KV offloading** — Canonical layout support tracked in [#61886](https://github.com/vllm-project/vllm/issues/61886); physical layout support in [#63718](https://github.com/vllm-project/vllm/issues/63718)
- **HiSparse + KV offloading** — Prefix caching after GPU eviction for hybrid models ([#73859](https://github.com/vllm-project/vllm/issues/73859)); D2H host KV DMA now uses CUDA device pointers ([#77684](https://github.com/vllm-project/vllm/pull/77684))
- **Offload hit clamping** — Bugfix ensuring recorded hit counts reflect only Core-adopted tokens ([#77624](https://github.com/vllm-project/vllm/pull/77624))
- **Decode checkpoint preservation** — After preemption recovery, decode checkpoints now eligible for finish-time storage ([#77526](https://github.com/vllm-project/vllm/pull/77526))
- **Mooncake P2P** — Modular architecture refactor proposed to split the monolithic 5,602-line connector ([#62243](https://github.com/vllm-project/vllm/issues/62243))
- **Holemiss** — Opt-in KV load failure policy to repair missing state instead of full replay ([#65172](https://github.com/vllm-project/vllm/issues/65172))

---

## 5. Stability & Regressions

| Severity | Issue | Description | Status |
|----------|-------|-------------|--------|
| **🔴 High** | [#39697](https://github.com/vllm-project/vllm/issues/39697) | Qwen3.5 `thinking_token_budget` causes `reasoning_end_str` to leak into `content` field | Open |
| **🔴 High** | [#77749](https://github.com/vllm-project/vllm/issues/77749) | Qwen4-35B-A3B BF16 produces incorrect visual understanding even on solid-color images | Open; Transformers works correctly |
| **🔴 High** | [#77892](https://github.com/vllm-project/vllm/issues/77892) | DeepSeek-V4 loses self-closing `<｜DSML｜invoke name="submit"/>` tool calls | **Fix PR:** [#77958](https://github.com/vllm-project/vllm/pull/77958) |
| **🔴 High** | [#49238](https://github.com/vllm-project/vllm/issues/49238) | Decode segfault on NIXL `loadRemoteMD` after prefill pod restart in P/D disaggregation | Open |
| **🟡 Medium** | [#76676](https://github.com/vllm-project/vllm/issues/76676) | Literal `</think>` in tool-call arguments deleted when reasoning parser is active (Qwen3, GLM-4.7, etc.) | Open |
| **🟡 Medium** | [#58147](https://github.com/vllm-project/vllm/issues/58147) | Qwen3 parser converts tool-call markup the model quotes into real tool calls | Open |
| **🟡 Medium** | [#67513](https://github.com/vllm-project/vllm/issues/67513) | When `max_tokens` cuts a tool call, non-streaming parsers disagree on content | Open |
| **🟡 Medium** | [#76426](https://github.com/vllm-project/vllm/issues/76426) | Lazy SimpleCPUOffload copies blocks forever on idle engine since #74537 | Open |
| **🟡 Medium** | [#77096](https://github.com/vllm-project/vllm/issues/77096) | GDN draft model state not rolled back after partial acceptance with `method="draft_model"` | Open |
| **🟡 Medium** | [#70701](https://github.com/vllm-project/vllm/issues/70701) | ExllamaLinearKernel / gptq_gemm: uninitialized shared memory and OOB on `in_features % 32 != 0` | **Closed** |
| **🟡 Medium** | [#70729](https://github.com/vllm-project/vllm/pull/70729) | CPU: weight reload silently serves wrong outputs for unquantized MoE and AMX MLA | **Open PR** |
| **🟡 Medium** | [#77961](https://github.com/vllm-project/vllm/pull/77961) | LFM2.5 tool calls repeated after `<｜tool_call_end｜>` streamed as content | **Open PR** (fixes #77954) |
| **🟡 Medium** | [#77935](https://github.com/vllm-project/vllm/pull/77935) | Step3 structural markers inside `<steptml:parameter>` incorrectly parsed | **Open PR** (fixes #77924) |
| **🟡 Medium** | [#71521](https://github.com/vllm-project/vllm/issues/71521) | `get_device_attribute` caches only first call, returns stale values on ROCm | **Closed** |

---

## 6. What This Means for Application Developers

### Immediate Action Items
1. **Upgrade to v0.36.0** if you serve Qwen4 MoE or use RL post-training pipelines — the release includes the new Qwen4 support and RL framework compatibility work tracked in [#68777](https://github.com/vllm-project/vllm/issues/68777).

2. **Apply PR #77958** if you use DeepSeek-V4/V4.1 tool calling — a regression causes self-closing `<｜DSML｜invoke>` tags to be silently dropped. The fix is open and should land shortly.

3. **Monitor Qwen4-35B-A3B visual understanding** — there is an active correctness bug ([#77749](https://github.com/vllm-project/vllm/issues/77749)) where BF16 inference produces wrong outputs on image inputs. If you rely on this model variant, consider staying on an earlier checkpoint or watching for the fix.

4. **Check `thinking_token_budget` usage** with Qwen3.5 — the `reasoning_end_str` marker can incorrectly leak into the `content` field ([#39697](https://github.com/vllm-project/vllm/issues/39697)), which may corrupt downstream JSON parsing in agentic pipelines.

### Near-Term Opportunities
- **Agentic KV reuse** — The RFCs on session-aware KV hints ([#52113](https://github.com/vllm-project/vllm/issues/52113)) and unified store admission ([#76227](https://github.com/vllm-project/vllm/issues/76227)) are actively discussed. If you run multi-turn or tool-use workloads, participating in these discussions will shape the API.

- **RL training serving** — Adaptive batch admission ([#68546](https://github.com/vllm-project/vllm/issues/68546)) and pinned memory for auxiliary output copies ([#77535](https://github.com/vllm-project/vllm/pull/77535)) are both in flight, targeting vLLM × RL rollout efficiency. Expect lower memory overhead and better throughput for rollout batches.

- **Hot reload on the horizon** — Live engine reconfiguration ([#73184](https://github.com/vllm-project/vllm/issues/73184)) would eliminate multi-minute restart cycles for large models. If you run large deployed models, this will significantly improve operational flexibility.

- **gRPC gateway loopback** — Completion of GrpcLlm for `--remote-generation-url` ([#71356](https://github.com/vllm-project/vllm/issues/71356)) enables stateless sidecar deployments, which is directly relevant if you're building gateway infrastructure around vLLM.

---

*Digest generated from vLLM project data • v0.36.0 release • 2026-12-26*

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

<think>Let me analyze the GitHub data for SGLang to generate a structured digest for 2026-12-26.

Key observations from the data:

1. **Latest Releases**: None in the last 24 hours

2. **Notable Issues**:
- Apple Silicon support roadmap (Q2 2026) - #19137 (31 comments)
- CI Test Failures tracking - #17050 (16 comments)
- Hybrid models cache bug - #51901 (12 comments)
- Intel XPU support RFC - #46520 (11 comments)
- T-Head PPU roadmap - #37519 (10 comments)
- Multiple tool parser bugs (k2_horizon, gpt-oss) - #61614, #61689, #61680
- CUDA graph bug - #37606
- MoE kernel bugs - #51990, #56394
- RTX PRO 6000 Blackwell optimization tracking - #60660
- KV Transfer optimization for PD disaggregation - #60553

3. **Notable PRs**:
- Performance optimization for scheduler D2H copy - #60604
- AMD n-gram speculative decoding fix - #61709
- Diffusion optimization (MOVA) - #61624
- AMD quantization (Llama-3.1-8B o_proj) - #60359
- DeepSeek-V4.1 image support on Ascend NPU - #59860
- GLM-5.4 MXFP4 recipe for MI350X - #61236
- JIT kernel build fixes for CUDA 12.x/13.5 - #49887
- MLU MoE runner and all-to-all backend - #61552
- Multiple bug fixes (k2_v3, pixtral, encoder-decoder, etc.)

4. **Themes**:
- Heavy focus on multi-backend support (AMD, Intel XPU, T-Head, Cambricon MLU, Ascend NPU)


- Active development across multiple model architectures (DeepSeek-V4.1, GLM-5.4, Qwen3-VL)
- Ongoing performance enhancements in scheduling, quantization, and kernel optimization
- Tool calling and reasoning parser refinements

I'll synthesize these insights into a structured overview highlighting the most significant technical developments.
</think>


# SGLang Digest — 2026-12-26

## 1. Today's Highlights

SGLang's ecosystem continues to expand with multi-backend support gaining momentum: MLU (Cambricon) MoE runners landed (#61552), DeepSeek-V4.1 image inputs are now supported on Ascend NPU (#59860), and an Intel XPU RFC (#46520) outlines lookahead expert scheduling with SSD-tier iGPU offload. On the stability front, a critical bug affecting the scheduler's `add_input_logprob_return_values` assertion was reported (#57059), alongside several tool parser regressions that could impact agentic workloads.

---

## 2. Releases & Breaking Changes

No new releases in the last 24 hours. The project remains on the `main` branch baseline.

---

## 3. New Model & Hardware Support

| Area | Item | Details | PR/Issue |
|------|------|---------|----------|
| **NPU (Ascend)** | DeepSeek-V4.1 image inputs | Enables multimodal image requests; works with native BF16 vision path without optional vision operators | [#59860](https://github.com/sgl-project/sglang/pull/59860) |
| **NPU (Ascend)** | DeepSeek-V4.1 decoder tail graphs | Supports bounded replay with prefill context parallelism; stacked PR | [#59816](https://github.com/sgl-project/sglang/pull/59816) |
| **MLU (Cambricon)** | MoE runner + all-to-all backend | Adds unquantized BF16 expert support; applicable to DeepSeek-V3.2, GLM-5.3 | [#61552](https://github.com/sgl-project/sglang/pull/61552) |
| **MLU (Cambricon)** | W8A8 INT8 for KDA projections | Online quantization for GLM-5.3 on Ascend | [#58809](https://github.com/sgl-project/sglang/pull/58809) |
| **AMD (MI350X)** | GLM-5.4 MXFP4 recipe | MXFP4 W4A4 routed experts (GPTQ-calibrated); GLM-5.4 for MI350X | [#61236](https://github.com/sgl-project/sglang/pull/61236) |
| **AMD (MI350X)** | Llama-3.1-8B o_proj BF16 GEMM | Prebuilt kernels for decode batch sizes on gfx942; 1.34–1.55x speedup | [#60359](https://github.com/sgl-project/sglang/pull/60359) |
| **Intel XPU** | RFC: Paged Experts LES + SSD tier | Lookahead Expert Scheduling; iGPU single-GPU MoE offload via SSD | [#46520](https://github.com/sgl-project/sglang/issues/46520) |
| **T-Head PPU** | Roadmap to first-class SAIL support | Zhenwu 810/810E/M890P cards targeted | [#37519](https://github.com/sgl-project/sglang/issues/37519) |
| **Apple Silicon** | Roadmap (Q2 2026) | Initial roadmap posted; contributors requested | [#19137](https://github.com/sgl-project/sglang/issues/19137) |
| **Cambricon MLU** | Backend roadmap | MLU backend support planned | [#45615](https://github.com/sgl-project/sglang/issues/45615) |

---

## 4. Performance & Optimization

| Category | Description | PR/Issue |
|----------|-------------|----------|
| **Scheduler D2H copy** | Reduced host CPU overhead per decode step; eliminated per-step pinned-memory lookups and profiler overhead | [#60604](https://github.com/sgl-project/sglang/pull/60604) |
| **Diffusion (MOVA)** | Fused QK-RoPE, GELU, cross-block norm/residual kernels for dual-tower DiT | [#61624](https://github.com/sgl-project/sglang/pull/61624) |
| **MoE atomics** | Relaxed atomics for `ep_scatter` slot counters (except MUSA backend) | [#60231](https://github.com/sgl-project/sglang/pull/60231) |
| **Prefill/decode decoupling** | Decouples prefill chunk size from decode block size; long-prefill optimization | [#31586](https://github.com/sgl-project/sglang/pull/31586) |
| **JIT kernels** | Fixes build with CUDA 12.x and 13.5 toolkits (missing `<cassert>`, ptx issues) | [#49887](https://github.com/sgl-project/sglang/pull/49887) |
| **Load snapshot** | Added prefill attention pair counts and attention-DP gang decode moments | [#61327](https://github.com/sgl-project/sglang/pull/61327) |
| **RTX PRO 6000 Blackwell** | Tracking kernel settings and serving configs for SM120 variants | [#60660](https://github.com/sgl-project/sglang/issues/60660) |
| **GLM-5.4 pipeline** | Single-GPU pipeline stages can cut the loop region | [#61696](https://github.com/sgl-project/sglang/pull/61696) |
| **DFlash MRoPE** | Multi-RoPE support for multimodal targets (Qwen3-VL) | [#61672](https://github.com/sgl-project/sglang/pull/61672) |

---

## 5. Stability & Regressions

| Severity | Issue | Summary | Fix PR |
|----------|-------|---------|--------|
| **🔴 High** | Scheduler assertion failure (#57059) | `AssertionError` in `add_input_logprob_return_values` when echo+logprobs run in busy chunked-prefill batch (Qwen3.5-4B). Length bookkeeping mismatch. | — |
| **🔴 High** | CUDA graph weak-ref reuse (#37606) | Breakable CUDA graph reuses weak-ref'd break inputs across buckets → wrong greedy output / IMA on prefill. | — |
| **🔴 High** | Hybrid cache token restoration (#51901) | Identical repeat restores 0 tokens when decode crossed Mamba tracking boundary at `--hybrid-cache-checkpoints-level 2`. | — |
| **🔴 High** | MoE dual-stream overwrite (#51990) | Dual-stream MoE blocks read input on one stream while triton runner overwrites it on another. | — |
| **🟠 Medium** | k2_horizon tool calls lost (#61689) | `tool_call_format: "json"` causes many calls to return as plain `content`. | [#61697](https://github.com/sgl-project/sglang/pull/61697) |
| **🟠 Medium** | k2_horizon reasoning empty content (#61680) | Low/medium reasoning effort returns empty `content`; answer buried in `reasoning_content`. | — |
| **🟠 Medium** | gpt-oss parser truncates tool names (#61614) | Tool names with dots (e.g., `weather.get`) are truncated to last segment. | — |
| **🟠 Medium** | MoE kernel drops tail columns (#56394) | `compute_identity_kernel` / `zero_experts_compute_triton` silently drops columns when `hidden_dim % 256 != 0`. | — |
| **🟠 Medium** | Pixtral pixel value mismatch (#61704) | Mistral-common grid vs. HuggingFace `PixtralImageProcessor` causes inconsistent `pixel_values`. | [#61704](https://github.com/sgl-project/sglang/pull/61704) |
| **🟠 Medium** | Auxiliary result corruption (#61703) | Releasing auxiliary result during `maybe_execute_in_parallel` can corrupt CUDA computations. | — |
| **🟡 Low** | Poolside literal wire tags (#61568) | `PoolsideV1Detector` incorrectly splits arguments containing `</arg_value>`. | [#61568](https://github.com/sgl-project/sglang/pull/61568) |
| **🟡 Low** | AMD n-gram sampling (#61709) | Spec decoding ignores temperature/top_p/top_k after first token on MI350X. | [#61709](https://github.com/sgl-project/sglang/pull/61709) |
| **🟡 Low** | Encoder-decoder KV handling (#61428) | Encoder and decoder KV regions incorrectly use decoder-only lengths. | [#61428](https://github.com/sgl-project/sglang/pull/61428) |

**CI Status**: 1 broken, 19 flaky tests on `main` (per #17050).

---

## 6. What This Means for Application Developers

**1. Multi-backend inference is maturing.** With MLU and NPU backends now supporting MoE layers and multimodal inputs, teams running heterogeneous hardware fleets have more viable SGLang deployment paths. The Ascend NPU image support for DeepSeek-V4.1 is particularly relevant for vision-heavy agentic applications.

**2. Blackwell (SM120) optimization is active.** The RTX PRO 6000 Blackwell tracking issue (#60660) signals that kernel tuning for the latest NVIDIA architecture is in progress. If you're running on Blackwell, expect improved defaults soon.

**3. Exercise caution with chunked prefill + logprobs.** The assertion error in #57059 affects echo+logprobs completions in busy chunked-prefill batches. If you rely on `logprobs` or `echo` flags in high-throughput scenarios, validate your workload against the latest `main` or wait for a fix.

**4. Tool-calling parsers have edge cases.** Both `k2_horizon` and `gpt-oss` parsers have reported regressions around dot-separated tool names and JSON format handling. If your agent tooling uses namespaced tools or switches between tool call formats, test carefully or pin to known-good configurations.

**5. Hybrid cache second-turn behavior.** The bug causing the entire prompt to be re-prefilled on the second conversation turn (#52720) impacts latency-sensitive multi-turn agents. Monitor TTFT on follow-up turns if using `--hybrid-cache-checkpoints-level 2`.

**6. AMD ROCm users: watch the quantization path.** The o_proj BF16 GEMM optimization for MI350X (#60359) and GLM-5.4 MXFP4 recipe (#61236) indicate active AMD optimization. If you're running quantized models on MI300X/MI350X, the new prebuilt kernels should yield measurable gains.

---

*End of digest. Data sourced from github.com/sgl-project/sglang at 2026-12-26.*

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

<think>Let me analyze this GitHub data for llama.cpp and generate a structured digest for 2026-12-26.

**Today's Highlights:**
Looking at the releases, I see several SYCL and OpenCL optimizations, a Vulkan fix, and a new 3D convolution kernel. The most impactful seems to be the SYCL XMX enablement completion and the OpenCL Qwen4 optimization.

**Releases:**
- b13718: SYCL Flash Attention kv_rows support
- b13717: SYCL XMX enablement 4/4 - Dense enablement for on-line dequant
- b13716: SYCL CONCAT optimization
- b13714: OpenCL Qwen4 prefill optimization
- b13713: Vulkan bfloat16 fix
- b13712: OpenCL max pooling subgroups
- b13710: OpenCL 3D convolution GMEM kernel
- b13709: SYCL SOFT_MAX local memory fix

**New Model & Hardware Support:**
- Qwen4 optimizations for OpenCL (Adreno GPUs)
- SYCL XMX enablement for Intel GPUs
- Ascend NPU support (from PR #34803)

**Performance & Optimization:**
- SYCL XMX enablement series completed
- OpenCL Qwen4 prefill optimization
- SYCL CONCAT packing optimization
- OpenCL 3D convolution kernel
- Various Vulkan optimizations (Xe2 int8, IQ4_NL shader)
- CPU MoE optimizations

**Stability & Regressions:**
- CUDA illegal memory access with draft-mtp on Qwen4 (Issue #33673)
- Vulkan Qwen4 decode regression on Intel Raptor Lake iGPU (Issue #35715)
- Various other bugs reported


- I'll focus on distilling the key technical insights for infrastructure engineers, highlighting the most significant backend improvements and optimization strategies that impact performance and compatibility.
</think>


# llama.cpp Digest — 2026-12-26

## 1. Today's Highlights

The project continues its multi-backend optimization push, with the **SYCL XMX enablement series reaching completion** (PR #32750, b13717), bringing dense on-line dequantization to Intel GPUs. **OpenCL backend gains a Qwen4-specific prefill path** for Adreno GPUs (b13714), while **Vulkan receives a regression fix** for bfloat16 casting in flash attention (b13713) that restores decode performance on Intel Raptor Lake iGPUs. A new **OpenCL 3D convolution GMEM kernel** (b13710) extends hardware acceleration coverage.

## 2. Releases & Breaking Changes

No new tagged releases today. All commits are on the development branch.

| Commit | Summary | PR |
|--------|---------|-----|
| `b13718` | SYCL: Add `kv_rows` support for `GGML_OP_FLASH_ATTN_EXT` | [#33487](https://github.com/ggml-org/llama.cpp/pull/33487) |
| `b13717` | SYCL: XMX enablement 4/4 — Dense enablement for on-line dequant | [#32750](https://github.com/ggml-org/llama.cpp/pull/32750) |
| `b13716` | SYCL: Pack short rows into one work-group for contiguous CONCAT along dimension 0 | [#35253](https://github.com/ggml-org/llama.cpp/pull/35253) |
| `b13714` | OpenCL: Optimization of Qwen4 prefill and narrow-batch matmuls on Adreno GPUs | [#35464](https://github.com/ggml-org/llama.cpp/pull/35464) |
| `b13713` | Vulkan: Cast `bfloat16_t` to float in `flash_attn_cm1.comp` (fixes #35680) | — |
| `b13712` | OpenCL: Use subgroups for 128-wide max pooling | — |
| `b13710` | OpenCL: Add CONV_3D GMEM bin kernel | [#32269](https://github.com/ggml-org/llama.cpp/pull/32269) |
| `b13709` | SYCL: Fix local memory size in SOFT_MAX | [#35708](https://github.com/ggml-org/llama.cpp/pull/35708) |

**Migration note:** The SYCL `kv_rows` addition (b13718) enables Flash Attention over K/V rows for models using unified KV cache, potentially altering memory allocation patterns on Intel GPUs.

## 3. New Model & Hardware Support

| Backend | Addition | Details |
|---------|----------|---------|
| **SYCL** | XMX (Xe Matrix Extensions) full enablement | Completed 4-part series; enables Intel Data Center GPU Max Series and Arc Pro series with hardware-accelerated matrix operations |
| **OpenCL** | Qwen4 prefill kernels | Targeted optimization for Qwen4 architecture on Adreno 6xx/7xx GPUs |
| **OpenCL** | CONV_3D GMEM kernel | 3D convolution acceleration for GPU inference |
| **Ascend NPU** | CANN/AscendC build support | New PR [#34803](https://github.com/ggml-org/llama.cpp/pull/34803) adds `GGML_OP_GATED_DELTA_NET` (GDN) for Ascend 910B/310P, enabling Qwen3.5 on Huawei NPU |
| **Vulkan** | Intel Xe2 int8 coopmat path expansion | PR [#35916](https://github.com/ggml-org/llama.cpp/pull/35916) lowers threshold for Xe2 `MUL_MAT_ID` vector path |

## 4. Performance & Optimization

**Landed optimizations with measurable impact:**

- **SYCL XMX dense dequant** (b13717): Hardware matrix multiply with on-line dequantization eliminates memory-bound CPU pre-dequant; expected 2–4× speedup on Intel Data Center GPUs for INT4/INT8 inference.
- **OpenCL Qwen4 prefill** (b13714): Dedicated prefill kernels and narrow-batch matmuls targeting Adreno; directly addresses the prefill bottleneck reported in issue #35715 context.
- **SYCL CONCAT packing** (b13718): Reduces work-group count from 8192 → 128 for 8192-row inputs, a **64× reduction** in kernel launches for convolution-heavy workloads.
- **Vulkan IQ4_NL mat-vec** (PR #34352): Dedicated shader replaces generic dequant path; reduces memory bandwidth for one of the more common quantization formats.
- **CPU MoE chunking** (PR #34600): `MUL_MAT_ID` now distributes 16×16 expert chunks via atomic counter, improving multi-thread utilization on hybrid CPUs with mixed core types.

**In-progress optimizations (open PRs):**

- **DFlash2 scheduler separation** (PR #35740): Gives inject/draft phases separate graph slots, enabling graph reuse across speculative decoding steps.
- **Vulkan Xe2 early int8 dispatch** (PR #35916): Moves Xe2 int8 check to device initialization and lowers MUL_MAT_ID threshold for 10 quantization types.
- **Gated Delta Net CPU fusion** (PR #35262): Fuses 4-row × 8-token L1D-tiled SIMD path for GDN models, addressing memory-bandwidth-bound decode.
- **MoE cache split_groups with probe_fits** (PR #33327): Alternative to prior probe-based approach for Vulkan MoE expert caching.

## 5. Stability & Regressions

**High Severity:**

| Issue | Description | Backend | Status |
|-------|-------------|---------|--------|
| [#33673](https://github.com/ggml-org/llama.cpp/issues/33673) | CUDA illegal memory access with draft-MTP depth ≥ 2 on Qwen4-35B-A3B (MTP replay path) | CUDA | Open; 20 comments |
| [#35715](https://github.com/ggml-org/llama.cpp/issues/35715) | Vulkan Qwen4-35B-A3B decode **2.5× slower** on Intel Raptor Lake iGPU since b13151; `GGML_VK_DISABLE_FUSION=1` restores performance | Vulkan | Open; regression introduced ~5 months ago |

**Medium Severity:**

| Issue | Description | Backend | Status |
|-------|-------------|---------|--------|
| [#35752](https://github.com/ggml-org/llama.cpp/issues/35752) | CUDA on Windows reports other processes' VRAM as free; `--fit` overfills GPU | CUDA/Win | Open; 2 comments |
| [#35219](https://github.com/ggml-org/llama.cpp/issues/35219) | Vulkan shaders use 8-bit storage without checking `storageBuffer8BitAccess`; wrong results on Mesa Turnip Adreno 6xx | Vulkan | Open; 8 comments |
| [#24055](https://github.com/ggml-org/llama.cpp/issues/24055) | Context checkpoints always invalidated on hybrid/recurrent models | llama-server | Open; 26 comments |
| [#34922](https://github.com/ggml-org/llama.cpp/issues/34922) | llama-server with `-np 2`: one slot's decode throughput collapses during other slot's long prefill | Server | Open; 4 comments |

**Correctness issues (closed today):**

- [#27922](https://github.com/ggml-org/llama.cpp/issues/27922) — GLM5.3 (flash) support request: **closed as stale** (9 comments, 18 👍)
- [#31510](https://github.com/ggml-org/llama.cpp/issues/31510) — SYCL dual Arc Pro B60 MoE cache stall: **closed as stale**

**Notable fix merged:** PR #33749 (CUDA GDN MMA) skips the MMA prefill path when `keep_rs > 1`, resolving a state snapshot regression.

## 6. What This Means for Application Developers

**For inference infrastructure operators:**
- If running Qwen4 MoE models on **Intel Arc or Data Center GPUs**, the completed XMX enablement (b13717) should yield significant throughput gains; rebuild from current master to pick it up.
- On **Adreno-based Android devices** (Snapdragon), the OpenCL Qwen4 prefill path (b13714) addresses a known prefill bottleneck; test your multimodal or long-context workloads.
- The **Vulkan bfloat16 fix** (b13713) is critical if you run Qwen4 on Intel integrated graphics — verify you are on commit `b13713` or later, as earlier builds have a ~2.5× decode regression.

**For agent/application builders:**
- The **DFlash2 scheduler separation** (PR #35740, in review) will improve performance for speculative decoding use cases by eliminating per-token graph recompilation.
- Session-keyed automatic slot save/restore (PR #29738, still open) remains in flight; its merge will simplify multi-user server deployments with persistent conversation state.
- The **CUDA Windows VRAM accounting bug** (#35752) means Windows CUDA deployments should avoid `--fit` for now; manually manage layer offload with `-ngl`.

**For hardware enablement teams:**
- **Ascend 910B/310P support** via PR #34803 is approaching merge readiness; teams targeting Huawei infrastructure should begin integration testing.
- The **SYCL FP16 Windows build** request (issue #31678, now stale) remains unaddressed; Windows SYCL deployments are currently F32-only.

---

*Digest generated from github.com/ggml-org/llama.cpp activity on 2026-12-26 (UTC).*

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

<think>Let me analyze the GitHub data for Ollama and generate a structured digest for 2026-12-26.

Key observations:
1. No releases in the last 24h
2. 19 issues updated, with several important bugs
3. 50 PRs updated, with some significant changes

Let me categorize the information:

**Today's Highlights:**
- Multiple memory/VRAM reporting bugs being fixed (PR #20886)
- Windows tray app memory issue fixed (PR #20917)
- New CLI features (redesigned terminal, ACP support)
- Context handling improvements
- MLX runner optimizations

**Releases & Breaking Changes:**
- No releases today

**New Model & Hardware Support:**
- Feature requests for Q4XS quantization of Qwen4
- Q4 GGUF build request for DeepSeek v4.1 Flash
- Model download fixes for hf.co models

**Performance & Optimization:**
- PR #20886: Fixed memory undercounting in ollama ps
- PR #20883: Use largest context that fits in memory by default
- PR #20769: MLX runner tokenizer BPE encoding optimization
- PR #20730: CI test speedup (14m38s → 5m23s)
- PR #20917: Stream update downloads to disk (fixes 4.5GB RAM issue)

**Stability & Regressions:**
- VRAM reporting bugs (multiple issues #17251, #19996, #19204)
- Windows autostart path issue (CWE-428)
- Streaming handler goroutine leaks (#17131)
- HF model pull failures (#20912)
- MLX runner panic in PLE lookup (#20175)
- Various parser issues

**What This Means for Application Developers:**
- Better memory reporting
- Improved context handling
- New terminal features
- ACP protocol support
- Bug fixes for common workflows


Now I'll organize this into a structured format suitable for a technical engineering audience, focusing on the most impactful changes and practical implications for development workflows.
</think>


# Ollama Digest — 2026-12-26

## 1. Today's Highlights

Ollama's development activity centers on **memory accounting fixes** and **CLI improvements**. The team closed a long-standing memory undercounting bug in `ollama ps` that affected llama.cpp runners, and resolved a Windows tray app that was buffering entire update installers (~4.5 GB) in RAM. The redesigned `ollama run -x` terminal enters review, along with Agent Client Protocol (ACP) support for Zed-style editor integration.

---

## 2. Releases & Breaking Changes

| Change | Details |
|--------|---------|
| **No new releases** | No tagged versions published in the last 24 hours (last stable: 0.40.26 per issue #20912) |

**Notable in-flight config changes:**
- **PR #20883** — Context loading policy changed: llama.cpp models now load with the largest context that fits in GPU memory by default (up to model maximum), instead of fixed buckets (4k/32k/256k). A new "Auto" setting appears in the UI context slider. ([#20883](https://github.com/ollama/ollama/pull/20883))
- **PR #20920** — `OLLAMA_ORIGINS` and `OLLAMA_REMOTES` now trim whitespace after commas, fixing panics on startup with `"http://a, http://b"`. ([#20920](https://github.com/ollama/ollama/pull/20920))

---

## 3. New Model & Hardware Support

| Item | Description | Link |
|------|-------------|------|
| **Qwen4 Q4XS (~26 GB) GGUF** | Community request for an official quantized build targeting machines with limited VRAM | [#20910](https://github.com/ollama/ollama/issues/20910) |
| **DeepSeek v4.1 Flash Q4 GGUF** | Request to extend platform support beyond Apple MLX to Windows/Linux with standard GPU runners | [#20911](https://github.com/ollama/ollama/issues/20911) |
| **Mistral-5-nano vision mismatch** | Library page advertises image input, but all tags are text-only (no `vision` tag) | [#20782](https://github.com/ollama/ollama/issues/20782) |
| **Inkling 2 Mini GGUF** | Pulled models returning empty 1-token responses due to non-terminal markers in stop list — **fix PR #20922 filed** | [#20908](https://github.com/ollama/ollama/issues/20908) |

---

## 4. Performance & Optimization

### Landed (PRs merged in last 24h)

| PR | Area | Change | Impact |
|----|------|--------|--------|
| **#20886** | `llm` | Fixed `ollama ps` memory undercounting: parser now reads complete log lines and tracks draft model GPU split correctly | Accurate VRAM reporting for llama.cpp models; closes #17951, #19089, #20103, #20154 |
| **#20917** | `app/updater` | Stream update installer directly to disk instead of `io.ReadAll` into RAM | Eliminates 4.5 GB RAM spike on Windows during background updates |
| **#20918** | `llm` | Account for GPU renumbering when llama-server reports CUDA device indices | Scheduler now correctly tracks multi-GPU utilization under `main_gpu` or auto-selection |
| **#20730** | CI | Go test parallelization: slowest job reduced from **14m 38s → 5m 23s** (macOS: 14m 38s → 4m 43s; Linux: 4m 55s → 2m 36s) | Faster CI feedback loop |

### In Progress

| PR | Area | Change |
|----|------|--------|
| **#20883** | `server` | Auto-context: largest feasible context loaded by default |
| **#20769** | `mlxrunner/tokenizer` | `encodeBPEMerge` optimization — current implementation spends most time hashing `left + " " + right` strings; profiling flag raised |
| **#20815** | `feat(cli)` | ACP (Agent Client Protocol) over stdio in `ollama run -x` for Zed/Cursor integration |

---

## 5. Stability & Regressions

### Critical / High Severity

| # | Issue | Severity | Status | Fix PR |
|---|-------|----------|--------|--------|
| **#17131** | Streaming handlers (`generate/chat/push`) **leak goroutines and runner semaphore slots** on client disconnect | **High** | Open | — |
| **#20671** | Windows autostart path **unquoted** (CWE-428) — triggers "How do you want to open this file?" dialog on login if username contains spaces | **High** | Open | — |
| **#20912** | `hf.co` model pulls fail with `http: no Location header in response` after GGUF blob download completes (repos with `mmproj`) | **High** | Open | — |
| **#20914** | Ollama consuming excessive data (user reports, possibly network or caching behavior on Windows) | **Medium** | Open | — |

### Medium / Known

| # | Issue | Status | Notes |
|---|-------|--------|-------|
| **#17251** | `ollama ps` reports ~23 GB vs. actual `rocm-smi` VRAM allocation for mtp-accelerator models | Open | AMD ROCm specific |
| **#19996** | `ollama ps` under-reports model SIZE and shows "100% GPU" for models that spill to RAM (Windows, RTX 5070 Ti) | Closed | Likely addressed by #20886 |
| **#19204** | `size_vram: 0` intermittently reported when buffer size log line is split between pipe reads | Closed | Likely addressed by #20886 |
| **#20175** | MLX runner panic in PLE lookup — "Qwen PLE row ID outside range" | Open | qwen4:35b-a3b on v0.40.21 |
| **#20905** | Model download fails with 401 on Windows 10 (GTX 1070) | Open | qwen3-vl:4b-instruct, qwen3-vl:2b |
| **#20898** | Gemma4 tool calls omit declared tool name in edge cases, breaking client repair logic | Open | |
| **#20782** | Mistral-5-nano library page misrepresents vision capability | Open | |

---

## 6. What This Means for Application Developers

### Immediate Action Items

1. **Memory reporting is now trustworthy** — If you built workarounds for incorrect `ollama ps` size/vram data, PR #20886 has landed. Audit any monitoring dashboards that rely on these metrics.

2. **Windows auto-start users need an update** — The CWE-428 path quoting issue (#20671) will surface for any user with a space in their profile path. No fix is released yet; until then, affected users may need to manually quote the registry entry.

3. **Context is now adaptive by default** — Applications that relied on a fixed 4k/32k/256k context window should retest with PR #20883. Models will now attempt to use the maximum context that fits in GPU memory, potentially changing token budgets and memory pressure profiles.

### New Capabilities to Evaluate

| Feature | PR | Use Case |
|---------|----|----------|
| **ACP over stdio** | #20815 | Integrate Ollama as a coding agent directly into editors (Zed, Cursor); enables native tool-call/diff workflows |
| **Redesigned `ollama run -x`** | #20919 | Quieter terminal, foldable tool steps, project-wide `@` search — improved for agentic CLI usage |
| **New app design** | #20729 | Agent mode now behind a setting; existing chat UX unchanged but running on the agent package |

### Watch Items

- **Goroutine leaks on streaming endpoints (#17131)** — If your application keeps connections open and reconnects frequently, you may be accumulating leaked semaphore slots. Monitor goroutine counts via `curl http://localhost:11434/api/ps` goroutine field if available, or external process monitoring.
- **HuggingFace model pulls with mmproj (#20912)** — If you pull `huggingface.co` models that bundle a vision projection layer, pulls will abort after the main blob finishes. Workaround: pull the base model and projection separately, or wait for a fix.

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

<think>Let me analyze the GitHub data for LiteLLM and create a structured digest for 2026-12-26.

Looking at the data:

**Releases**: None in last 24h

**Issues Analysis** (34 total, top 30 by comment count):
- Most commented issue: #26071 (13 comments) - Support adding skills to private repos with authentication
- Several priority issues around budget management, routing, MCP gateway, observability
- Notable bugs: 
  - Budget reservation issues (#61208)
  - OpenTelemetry callback issues (#45796)
  - Bedrock streaming drops usage (#51456)
  - TextCompletionResponse stream bug (#61595)
  - Various other bugs

**Pull Requests** (500 total, top 20):
- Several provider additions: Bitdeer AI, NEAR AI Cloud
- Guardrail improvements
- UI fixes
- Bug fixes for various components
- New features in progress

Let me structure this into the requested format.

Key themes:
1. Security fix: #61739 - refuse requests from blocked customers
2. New providers being added
3. Budget/billing improvements
4. MCP gateway enhancements
5. Bug fixes around streaming and routing

Let me write the digest.
</think>


# LiteLLM Digest — 2026-12-26

## 1. Today's Highlights

LiteLLM saw no new releases in the past 24 hours, but the community merged **6 pull requests** and **closed 11 issues**. The most notable security fix enforces 403 blocking for customers marked as blocked (previously they could still send requests unless an enterprise callback was enabled). On the feature side, a proposal to auto-attach MCP servers per API key without client-side configuration gained traction, alongside continued work on quota-aware routing and spend-log filtering.

---

## 2. Releases & Breaking Changes

| Change | Description | Reference |
|--------|-------------|-----------|
| **No new releases** | No tagged versions published in the last 24 hours. | — |

**Configuration Changes:**
- `/key/delete` now correctly reports non-existent keys as not found rather than claiming deletion success — existing monitoring scripts relying on the old (over-reporting) behavior should be updated. ([#61599](https://github.com/BerriAI/litellm/issues/61599))

---

## 3. New Model & Hardware Support

| Provider / Model | Status | Notes |
|------------------|--------|-------|
| **Bitdeer AI** | PR open | Adding as JSON-configured OpenAI-compatible provider with pricing for 3 models. ([#36734](https://github.com/BerriAI/litellm/pull/36734)) |
| **NEAR AI Cloud** | PR open | New OpenAI-compatible endpoint support. ([#37583](https://github.com/BerriAI/litellm/pull/37583)) |
| **Vertex AI partner models** (Meta Muse, OpenAI GPT 6.x) | Feature request | Proposal to support via publisher Responses API in `vertex_ai/` provider. ([#51074](https://github.com/BerriAI/litellm/issues/51074)) |
| **GitHub Copilot per-deployment accounts** | PR open | Adds `github_copilot_token_dir` at deployment level to bind bearer tokens to their returned Copilot organization. ([#38506](https://github.com/BerriAI/litellm/pull/38506)) |

---

## 4. Performance & Optimization

| Area | Change | Impact |
|------|--------|--------|
| **Code interpreter session persistence** | Fixed session files being silently lost when sandboxes expired across workers. ([#61745](https://github.com/BerriAI/litellm/pull/61745)) | High availability for long-running code execution workflows |
| **Spend logs filtering** | PR adds `filter_time_by` parameter to `/spend/logs/v2` for endTime-based querying. ([#36689](https://github.com/BerriAI/litellm/pull/36689)) | Enables accurate billing for long-running requests (e.g., 14:30–14:34 windows) |
| **Router credential preservation** | Explicitly blank `api_key`/`api_base` fields in request bodies no longer override deployment-level credentials. ([#60837](https://github.com/BerriAI/litellm/pull/60837)) | Prevents auth failures from misconfigured client payloads |
| **stdin MCP environment preservation** | Editing a stdio MCP server now correctly populates and saves environment variables. ([#36374](https://github.com/BerriAI/litellm/pull/36374)) | Reduces configuration drift in MCP deployments |
| **UUID fallback** | Added `stdlib uuid` fallback for environments lacking `fastuuid` (e.g., Python 3.14, uncommon architectures). ([#37874](https://github.com/BerriAI/litellm/pull/37874)) | Broadens compatibility |

---

## 5. Stability & Regressions

| Severity | Issue | Description | Fix PR? |
|----------|-------|-------------|---------|
| **P1** | [#61673](https://github.com/BerriAI/litellm/issues/61673) | Content filter guardrail silently skips scanning on streaming `/v1/responses` — blocked words and unmasked PII reach clients. | None noted |
| **P2** | [#61208](https://github.com/BerriAI/litellm/issues/61208) | Budget reservation for `/v1/systemone` and `/v1/decisions` is drastically over-estimated, causing false `budget_exceeded` rejections even when real spend is near zero. | None noted |
| **P2** | [#61595](https://github.com/BerriAI/litellm/issues/61595) | `TextCompletionResponse(stream=True)` silently discards user-supplied choices, losing generated text and finish reasons. | None noted |
| **P2** | [#57426](https://github.com/BerriAI/litellm/issues/57426) | Streamed `/v1/messages` with extended thinking merges two upstream responses' thinking blocks into one message, causing next-turn 400 errors. | None noted |
| **P2** | [#61584](https://github.com/BerriAI/litellm/issues/61584) | Bedrock with `websearch_interception` returns empty answer when a turn hits `max_agentic_loops`. | None noted |
| **P2** | [#61694](https://github.com/BerriAI/litellm/issues/61694) | `acompletion()` with `stream=True` and `complete_response=True` raises `MidStreamFallbackError` instead of assembling chunks. | None noted |
| **P3** | [#61524](https://github.com/BerriAI/litellm/issues/61524) | `block_code_execution` guardrail converts `\n` in allowed text to real line breaks, breaking JSON output. | None noted |
| **Regression** | [#61739](https://github.com/BerriAI/litellm/pull/61739) | **FIXED** — Blocked customers could still send requests; now receives 403 during auth. | ✅ Merged |

**Resolved since last period:**
- Admin UI team admin budget edit not persisting ([#61693](https://github.com/BerriAI/litellm/issues/61693))
- Bulk user CSV delimiter detection broken for `|`/`;` delimiters ([#61437](https://github.com/BerriAI/litellm/pull/61437))
- Streaming + guardrail combo failing on hook lookup ([#61423](https://github.com/BerriAI/litellm/pull/61423))
- Bedrock adaptive thinking retries sending invalid fields ([#61419](https://github.com/BerriAI/litellm/pull/61419))

---

## 6. What This Means for Application Developers

**Security:** Deployments should verify the blocked-customer fix is active. If running a version prior to the merge, consider manually checking customer status or upgrading once this PR is released.

**Budgeting:** Teams using `/v1/decisions` or `/v1/systemone` routes with small virtual key budgets should monitor for false `budget_exceeded` errors — the reservation over-estimation could cause request throttling even when actual spend is negligible.

**Streaming correctness:** Two P2 bugs affect streaming paths (`acompletion` with `complete_response=True` and the content filter on `/v1/responses`). Applications relying on assembled responses or content filtering in streaming mode should track these issues and consider synchronous alternatives until fixed.

**MCP Gateway:** The proposed auto-attach feature ([#59906](https://github.com/BerriAI/litellm/issues/59906)) would allow thin OpenAI-compatible clients to receive MCP tools based solely on their API key — eliminating per-client tool configuration. Early adopters should evaluate the security model implications.

**Provider diversity:** Bitdeer AI and NEAR AI Cloud additions expand inference options; the Vertex AI partner model work would unlock additional enterprise models through LiteLLM's standard interface.

---

*Digest generated from GitHub data for BerriAI/litellm, 2026-12-26.*

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

<think>Let me analyze the GitHub data for Unsloth and create a structured digest for 2026-12-26.

Key observations:

**Releases:**
- No releases in last 24h (None)

**Issues (35 total, top 30 shown):**
- Feature requests and bugs across Studio, Desktop, CLI
- Notable: VRAM usage issues, MCP server toggles reset, quantization loading bugs, reasoning effort levels, memory monitoring, goal mode
- Several bugs with high engagement (5 comments): reasoning effort levels, memory/resource monitoring, goal mode

**Pull Requests (500 total, top 20 shown):**
- DeepSeek-V4.1 training optimization (#26777) - layers no longer computed twice when free GPU memory available
- Adafactor with FSDP2 CPU offload now works (#26757)
- Studio improvements: thinking preservation (#26753), LoRA FP8/NVFP4/MXFP4 loading (#26754), text encoder check caching (#26700)
- LoRA on NVFP4/MXFP4 models: rounding fixes (#26644)
- Full finetuning with tensor/expert parallel packing (#26776)
- Mistral training on tool calls fixed (#26768)
- FLUX.3 klein INT8 optimization for RTX 40 (#26695)
- Large picture models load in INT8 on non-compilable PCs (#26771)
- Vision model text training optimization (#26720)
- Various Studio UI fixes

Let me structure this into the required format.
</think>


# Unsloth Digest — 2026-12-26

## 1. Today's Highlights

Unsloth shipped significant training stability fixes today, resolving critical LoRA precision regressions on NVFP4/MXFP4 bases and enabling Adafactor with FSDP2 CPU offload for the first time. Studio gained deeper thinking-preservation support for multi-turn agentic chats, while the desktop app addresses VRAM waste on single-GPU setups.

## 2. Releases & Breaking Changes

| Item | Description |
|------|-------------|
| No new releases today | The 0.1.942-beta release remains current; no version bumps in the last 24 hours. |

**Migration Notes:**
- LoRA adapters trained on FP8/NVFP4/MXFP4 bases will now reload in their original precision rather than being promoted to 16-bit, reducing memory footprint by 2–4× on large models. Verify existing fine-tuned adapters still load correctly after upgrading. ([#26754](https://github.com/unslothai/unsloth/pull/26754))

## 3. New Model & Hardware Support

| Model / Hardware | Detail | PR / Issue |
|------------------|--------|------------|
| **DeepSeek-V4.1** | Gradient checkpointing now correctly respects per-layer flags during training, eliminating spurious recomputation. | [#26777](https://github.com/unslothai/unsloth/pull/26777) |
| **Ling 3.3 Flash (560B hybrid MoE)** | Feature request filed for native multimodal support with 1M-token context. | [#26514](https://github.com/unslothai/unsloth/issues/26514) |
| **Hy4.1-flash (220B-A12B)** | Feature request for Tencent's text+vision model. | [#25808](https://github.com/unslothai/unsloth/issues/25808) |
| **Radeon RX 9000 / AI PRO R9700 (ROCm 7.14)** | New installs now receive PyTorch 2.11 for ROCm 7.14.1, fixing rare incorrect matmul outputs seen on ROCm 7.13. | [#26712](https://github.com/unslothai/unsloth/pull/26712) |
| **ARM64 CUDA Ubuntu (DGX Spark)** | Request filed to add compiled `audio.cpp` for CUDA on ARM64 Ubuntu; currently falls back to CPU-only audio generation. | [#25992](https://github.com/unslothai/unsloth/issues/25992) |

## 4. Performance & Optimization

| Area | Improvement | Numbers |
|------|-------------|---------|
| **FLUX.3 klein INT8 on RTX 40** | Fused kernels now used on 8 GB cards that cannot hold the full model. | ~5.2% faster (9.18 s vs 9.68 s for 1024×1024 @ 16 steps) |
| **Large picture models on non-compilable PCs** | INT8 loading enabled on Windows with Smart App Control, Linux without a C compiler, or "eager" execution mode, avoiding 2× memory cost of 16-bit fallback. | Significant VRAM savings on constrained systems |
| **Vision model text-only fine-tuning** | Studio now loads only the text encoder when fine-tuning on text datasets, skipping unused vision/audio weights. | GPU memory reduction during training |
| **Adafactor + FSDP2 CPU offload** | Resolved device mismatch error; checkpointed resumes now converge identically to uninterrupted runs. | Training now functional |
| **LoRA on NVFP4/MXFP4** | Rounding order fixed so small weight updates no longer vanish. | Correctness fix for fine-grained adaptations |
| **Full fine-tuning with TP/EP + packing** | Packing now correctly applied instead of being silently ignored. | Training speed improvement for MoE models |
| **Mistral tool-call training** | Removed false validation requiring 9-character alphanumeric IDs on all tool calls. | Training proceeds on Nemo, Mixtral 8x22B, Mistral Small 3.2 |

## 5. Stability & Regressions

| Severity | Issue | Status | Fix PR |
|----------|-------|--------|--------|
| **High** | LoRA trained on FP8/NVFP4/MXFP4 reloaded as 16-bit, causing OOM on GPUs where base model fit only in quantized form. | Fixed | [#26754](https://github.com/unslothai/unsloth/pull/26754) |
| **High** | `generate(..., past_key_values=prefix_cache)` raises `ValueError` on Llama/Qwen3/Mistral with transformers 5.24+. | Closed (no PR linked) | — | [#24843](https://github.com/unslothai/unsloth/issues/24843) |
| **Medium** | `llama-server` aborts in `llama_draft_head_is_metal()` with Qwen3.8 MTP + `--split-mode tensor`. | Open | — | [#26547](https://github.com/unslothai/unsloth/issues/26547) |
| **Medium** | Studio VRAM usage elevated even when idle (WebView UI + Python backend). | Open | — | [#21946](https://github.com/unslothai/unsloth/issues/21946) |
| **Medium** | MCP server toggles reset to OFF on every new chat (regression). | Open | — | [#26234](https://github.com/unslothai/unsloth/issues/26234) |
| **Medium** | Model Hub → On Device crashes when cached model has null tags. | Open | — | [#26095](https://github.com/unslothai/unsloth/issues/26095) |
| **Medium** | Studio Remote Access: misleading shutdown errors, missing browser retries, intermittent empty conversation lists. | Open | — | [#24711](https://github.com/unslothai/unsloth/issues/24711) |
| **Low** | Screenshot tool does not capture mouse cursor. | Open | — | [#26162](https://github.com/unslothai/unsloth/issues/26162) |
| **Low** | Favorites drag/reorder only works for first 6 items. | Open | — | [#26659](https://github.com/unslothai/unsloth/issues/26659) |

## 6. What This Means for Application Developers

**Studio & Desktop:**
- Multi-turn agentic workflows (web search, terminal, Python execution) now benefit from persistent thinking across messages for Qwen3.6, Kimi-K2.6, LFM2.5-24B and similar models—agents should re-trace less reasoning on repeated tasks. Verify the `preserve_thinking` toggle behavior if you rely on these models. ([#26753](https://github.com/unslothai/unsloth/pull/26753), [#26693](https://github.com/unslothai/unsloth/pull/26693))
- The MCP server toggle regression ([#26234](https://github.com/unslothai/unsloth/issues/26234)) means tool-enabled chats silently lose MCP access when starting a new conversation. Until patched, explicitly re-enable MCP servers or implement a startup hook to reconfigure them.

**Training:**
- If you fine-tune on NVFP4 or MXFP4 base models, pull the latest version immediately—the rounding fix in [#26644](https://github.com/unslothai/unsloth/pull/26644) means existing LoRAs may have silently dropped small weight updates; consider retraining critical adapters.
- Adafactor + FSDP2 is now a viable optimizer path for memory-constrained multi-GPU fine-tuning. ([#26757](https://github.com/unslothai/unsloth/pull/26757))
- Vision model fine-tuning now consumes significantly less VRAM when operating on text-only datasets. ([#26720](https://github.com/unslothai/unsloth/pull/26720))

**Inference / Serving:**
- Single-GPU desktop users should monitor idle VRAM after upgrading; the WebView backend regression ([#21946](https://github.com/unslothai/unsloth/issues/21946)) is not yet fixed.
- LDGX Spark users on ARM64 CUDA still lack GPU-accelerated audio processing; file an issue or expect CPU-bound audio generation. ([#25992](https://github.com/unslothai/unsloth/issues/25992))

---

*Digest generated from github.com/unslothai/unsloth activity on 2026-12-26.*

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/kouweizhu/agents-radar).*
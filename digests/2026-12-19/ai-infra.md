# AI 基础设施日报 2026-12-19

> 生成时间: 2026-12-19 01:36 UTC | 覆盖项目: 6 个

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## 横向对比

<think>The user wants me to translate the entire English technical report into Simplified Chinese. Let me go through it carefully and translate everything while maintaining the structure, technical accuracy, and natural Chinese technical register.

Key things to remember:
- Keep project names, URLs, version tags, issue numbers as-is
- Preserve all Markdown structure exactly
- Use natural technical Chinese
- Translate the entire report

Let me translate section by section:

**Title and header:**
AI Inference Infrastructure Ecosystem — Cross-Project Digest
AI 推理基础设施生态系统 — 跨项目摘要

Date → 日期
Scope → 范围

**Section 1: Ecosystem Overview**
This is a complex overview paragraph about the state of AI inference infrastructure.

**Section 2: Activity Comparison**
Table with metrics

**Section 3: Model Support Race**
Large comparison table

**Section 4: Performance Frontier**
Multiple sub-tables about KV Cache, Quantization, Speculative Decoding, Distributed Serving

**Section 5: Layer Positioning**
ASCII diagram and observations

**Section 6: Trend Signals**
7 numbered trends

Let me translate now with proper technical Chinese.
</think>


# AI 推理基础设施生态系统 — 跨项目摘要

**日期：** 2026-12-19 | **范围：** vLLM · SGLang · llama.cpp · Ollama · LiteLLM · Unsloth

---

## 1. 生态系统概览

AI 推理基础设施层正处于多向量同步演进阶段。六个项目均在多模态预处理卸载（Vision Transformer CUDA 图、GPU 侧归一化、mm_device_do_normalize）上大力投入；量化路线则呈现分化格局——vLLM 正在以 Humming 替代 Marlin，llama.cpp 持续扩展面向移动 GPU 硅的 INT4/FP8 OpenCL 后端，Unsloth 则修补了其 SwiGLU/GEGLU 内核栈中的三个关键数值错误。在服务编排层，LiteLLM 正在通过 Emissary 自动选择器深化路由器策略，SGLang 正在处理现已积累 490 条评论的 CI 基础设施债务，Ollama 正在加固 Agent 工作负载中的工具调用正确性。综合来看，各推理引擎、本地运行时和网关正在围绕同一组硬核问题——KV Cache 正确性、投机解码可靠性、多后端性能一致性——展开收敛，但各项目在通用性与硬件特定优化之间做出了截然不同的权衡。

---

## 2. 活跃度对比

| 项目 | Issues（open） | PRs（活跃，24h） | Releases（24h） | LTS 状态 |
|---------|:---:|:---:|:---:|:---:|
| **vLLM** | ~30 tracked | 17 top PRs | 0 | — |
| **SGLang** | ~25 tracked | 14 top PRs | 0 | — |
| **llama.cpp** | ~25 tracked | ~50 PRs | 5 builds（b13491→b13465） | Rolling release |
| **Ollama** | 11 issues | 20 top PRs | 0 | Rolling release |
| **LiteLLM** | ~25 tracked | 16+ PRs | 6 releases（dev→LTS） | v1.108.33 |
| **Unsloth** | ~20 tracked | ~20 PRs | 1（v0.1.937-beta） | Beta |

### 观察

- **llama.cpp** 在 PR 绝对数量上领先，这与其作为最广泛硬件矩阵（CUDA、HIP、Vulkan、OpenCL、Metal、Sycl、CANN、纯 CPU）参考后端的定位一致。跨平台的五个构建产物（macOS/iOS + all）反映出自动化的按操作系统发布流水线。
- **LiteLLM** 是唯一拥有正式 LTS 轨道的项目（v1.108.33），对于不愿意承受每个 RC 版本风险的企业级部署至关重要。目前所有镜像均已携带 cosign 证明。
- **vLLM** 和 **SGLang** 过去 24 小时内的 Release 数为零——两者很可能采用周更或双周更的发布节奏。SGLang 的 CI 不稳定性问题（#42752，490 条评论）正在消耗大量社区精力。
- **Unsloth** 随 Connect Apps 和季节主题一起发布了一个功能丰富的 Beta 版本，并附带 100+ 错误修复，反映出其桌面应用导向的发布节奏。

---

## 3. 模型支持竞赛

| 模型 / 架构 | vLLM | SGLang | llama.cpp | Ollama | LiteLLM | Unsloth |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| **Mistral 5 / NemoChonk** | — | — | — | ✅ via PR | — | ✅ preview |
| **Muse Glimmer 1.5** | — | — | ✅ | — | — | ✅ DFlash drafter |
| **Gemma 4（reasoning effort）** | — | — | — | — | ✅ via PR | — |
| **DeepSeek-V4.1** | — | ✅（DSpark fuse） | — | — | — | — |
| **Qwen3.5-VL / GLM-V / Kimi K2.5** | ✅ ViT CUDA graphs | — | — | — | — | — |
| **Qwen3.5 MTP / NextN** | — | ✅ weight loading | — | — | — | — |
| **Inkling 2** | — | ✅ SM120，Blackwell | ✅ Metal（regression） | — | — | — |
| **Claude subscription OAuth** | — | — | — | — | ✅ via PR | — |
| **Mistral-Large-4（multi-LoRA）** | — | ✅ TRL format | — | — | — | — |
| **Intel XPU（Arc Pro B70）** | — | ✅ multi-model | — | — | — | — |
| **AMD gfx1201（R9700）** | ✅ fp8 GEMM | — | — | — | — | ✅ fit badge |
| **AMD gfx942 / MI355X** | — | ✅ fp8 GEMM ext. | — | — | — | — |
| **Ascend NPU（CANN）** | — | — | ✅ GDN op | — | — | — |
| **Qualcomm Adreno 850** | — | — | ✅ OpenCL coopmat + flash attn | — | — | — |
| **Google Copilot Gemini** | — | — | — | — | ✅ token limits fixed | — |

### 领跑者评估

- **SGLang** 在前沿 MoE 模型（DeepSeek-V4.1 配 DSpark 内核融合、多节点 DP Attention）和 AMD MI355X 优化深度上领先。
- **vLLM** 在 Vision Transformer 的多模态 GPU 侧预处理和 Blackwell SM120 支持（Inkling 2）上领先。
- **llama.cpp** 凭借后端广度（Adreno 850、Ascend NPU、Apple Silicon、各厂商 Vulkan）在移动和异构硬件领域占据主导地位。
- **LiteLLM** 在提供商广度上领先——其模型支持很大程度上取决于它能路由到哪些 API 提供商，Gemini reasoning effort 映射和 Claude subscription OAuth 是其独特的补充。
- **Unsloth** 在本地微调与多模态推理的集成、以及 Connect Apps 的桌面角色使用场景上具有窄而强的领先优势。
- **Ollama** 是最简单的一条线：NemoChonk（Mistral 5）支持和 MLX runner 修复是本周期的主要模型新增。

---

## 4. 性能前沿

### KV Cache 与分离式架构
这是整个生态系统中最活跃的优化领域。

| 项目 | 重点 | 关键变更 |
|---|---|---|
| **vLLM** | KV 准入 / 预留会计核算 | 关键 Bugfix（#75724）：统一会计核算逻辑，修复此前导致静默卡死的 bug |
| **vLLM** | 双向 KV 传输 | 拒绝 host-buffer + 双向组合（#75323，已合并） |
| **vLLM** | KV 卸载 | 修复 `--kv-offloading-size` 申请 1.92 倍预期 host 内存的问题（#64035，新增 Prometheus 指标） |
| **SGLang** | KV 驱逐可观测性 | 新增 Prometheus counter 统计 prefix block 驱逐事件 |
| **SGLang** | 预处理缓存 | 为 computer-use agents 缓存截图，每张 4.7 MiB |
| **Unsloth** | NemoChonk KV 大小估算 | 修正 indexer cache、recurrent state 和 MTP sidecar KV 估算 |

### 量化与内核融合
| 项目 | 重点 | 关键变更 |
|---|---|---|
| **vLLM** | Marlin → Humming 迁移 | 路线图跟踪（#65560）；Hopper/Blackwell 架构专用路径 |
| **vLLM** | DSpark RMSNorm + MXFP8 融合 | 为 DeepSeek-V4.1 融合 RMSNorm + MXFP8 量化 |
| **SGLang** | Muse-spark-open 融合 | 在 decode MoE 路径中融合 all-gather + RMSNorm + NVFP4 量化 |
| **SGLang** | MiniMax-M3 稀疏 prefill | FP8 e4m3 稀疏 prefill 在 dense 路径上；8000 tokens 下 1.9 ms |
| **llama.cpp** | OpenCL INT4 / IQ experts | Adreno 850：IQ4_XS/IQ2_XXS/IQ1_M expert 用的 MUL_MAT_ID |
| **llama.cpp** | fp8 partial block 修复 | partial edge block 的 Block-FP8 权重以精确 shape 而非 padding 到 128×128 重复 scale |
| **Unsloth** | INT4 陈旧指针缓存修复 | 关键：`_launch_args` 缓存在重载时未能感知权重变化 |

### 投机解码与 Drafting
| 项目 | 重点 | 关键变更 |
|---|---|---|
| **vLLM** | Qwen3.5 MTP checkpoint bug | 独立 draft checkpoint 重写为 `Qwen3_5MTP` 导致 hidden-size 不匹配 |
| **vLLM** | 量化 draft 模型加载 | `packed_modules_mapping` 缺失于量化配置（#70040） |
| **SGLang** | dLLM CPU-GPU 重叠泛化 | 为 LowConfidence、JointThreshold、Gemma4Renoise 重构可复用的 FDFO 重叠机制 |
| **SGLang** | NextN draft 权重加载 | 仅加载符合条件的 GLM/DeepSeek checkpoint 的索引分片 |
| **llama.cpp** | 量化模型投机解码正确性 | 目标为 Q4_K_M 时贪心输出与 vanilla 存在差异（#25618，45 条评论） |
| **llama.cpp** | X2 Elite OpenCL verify 路径 | Adreno X2 Elite 上 batch 2–10 的投机解码 verify 内核 |
| **Ollama（MLX）** | verification 后置 draft | 在单次验证通过后再生成下一条 draft |

### 分布式服务
| 项目 | 重点 | 关键变更 |
|---|---|---|
| **SGLang** | Pinned-host all-reduce RFC | 在消费级 GPU 上启用 vLLM all-reduce（GeForce P2P 禁用，AMD IOMMU） |
| **SGLang** | 多节点 DP Attention 启动 | 修复 P+4 端口可用性检查（metrics 端口） |
| **vLLM** | P/D 分离 | KV 准入会计核算关键 bug（在生产 P/D 配置下导致卡死） |

---

## 5. 分层定位

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           网关 / 路由层                                      │
│  LiteLLM ── 跨 100+ 提供商路由，全新"Emissary"自动策略                       │
│             cosign 验证镜像，正式 LTS 轨道                                   │
├─────────────────────────────────────────────────────────────────────────────┤
│                           服务引擎层                                         │
│  vLLM ────── P/D 分离、Rust 前端对标、多模态 GPU 侧预处理、Humming 量化、     │
│               Blackwell SM120                                                │
│  SGLang ──── DeepSeek-V4.1 内核融合、DSA 稀疏 prefill 分片、多节点 DP、       │
│               AMD MI355X、Claude subscription OAuth                          │
├─────────────────────────────────────────────────────────────────────────────┤
│                           本地运行时层                                       │
│  llama.cpp ── 最广硬件后端（CUDA/HIP/Vulkan/OpenCL/Metal/Sycl/CANN/CPU），    │
│                Adreno 850 性能、Ascend NPU、量化 SD                          │
│  Ollama ───── NemoChonk MLX、工具调用正确性、非有限参数拒绝、SSE 8 MB 缓冲、   │
│               headless Linux 登录修复                                         │
├─────────────────────────────────────────────────────────────────────────────┤
│                         训练 / 微调层                                        │
│  Unsloth ──── Connect Apps（26 个集成）、100+ bug 修复、NemoChonk preview、    │
│               内核数值正确性（SwiGLU/GEGLU/INT4）、AMD Strix Halo fit badge、  │
│               超大模型 GGUF 导出                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

**关键定位观察：**

- **LiteLLM 纯为网关。** 自身不发起任何推理调用，也无训练组件。其差异化在于提供商多样性、成本追踪和全新 Emissary 自动路由器。面临来自 vLLM 自身多提供商路由能力和 SGLang 网关模式的竞争压力。

- **vLLM 和 SGLang 在服务引擎层直接竞争**，功能集合高度重叠（P/D 分离、投机解码、KV 卸载、ROCm 支持），但架构理念不同。SGLang 的 RadixAttention 和 JS 运行时提供更富有表达力的调度策略；vLLM 的 PagedAttention V2 和连续批处理在超大规模场景下更为成熟。vLLM 的 Rust 前端计划（#44280）意在消除 Python 运行时开销这一差距。

- **llama.cpp 和 Ollama 服务于本地 / 嵌入式运行时场景**，但目标不同：llama.cpp 追求硬件广度和内核级控制（作为 Unsloth、Ollama 及数十个其他项目的后端），Ollama 追求开发者体验和跨平台分发。两者之间的差距正在缩小——Ollama 已支持投机解码和 MLX 上的 NemoChonk，此前这属于 llama.cpp 的专属领域。

- **Unsloth 是唯一一个以训练 / 微调为核心功能的项目。** Connect Apps 功能标志着其向 Agent 工作流的转型，即微调和推理在单一桌面体验中耦合。它不在生产推理负载赛道竞争。

---

## 6. 趋势信号

### 1. Rust 前端不可逆

vLLM（API server）和 SGLang（Python→Rust 路径）均在向 Rust 组件迁移。这是一个系统性转变：Python GIL 管理和 asyncio 复杂度在高并发推理吞吐量下是结构性负担。预计在 12–18 个月内，生产部署将标准化到基于 Rust 的服务引擎。

### 2. KV Cache 正确性是新的内存安全

vLLM KV 准入会计核算 bug（#75724）——静默请求卡死、无错误输出——和 llama.cpp INT4 陈旧指针缓存 bug（#23695）在性质上相似：都属于内存安全级别的 bug，产生静默数据损坏而非崩溃。随着推理系统向多租户场景演进并承载金融或医疗应用，这类 bug 带有法律和声誉风险。团队应在 `/health` 端点中仪表化请求队列深度检查，不要仅依赖 HTTP 200。

### 3. 量化模型上的投机解码在所有项目中均存在问题

三个独立项目在量化目标的投机解码上存在 open bug 或回归：vLLM（#70040、#25618）、llama.cpp（#25618）和 Ollama（MLX draft 稳定性）。根本原因是结构性的——量化模型的 per-tensor 或 per-group scale 与投机验证 pass（假设同质精度）交互不佳。在该问题解决之前，需要投机解码的团队应使用 bf16 draft 和 target 模型，或等待修复合入。

### 4. 移动 / 边缘 GPU 推理正在加速

llama.cpp 在 Adreno 850 上的 OpenCL 工作（coopmat GEMM、片上内存 flash attention、IQ expert 内核、投机解码 verify）和 Unsloth 的 AMD Strix Halo fit-badge 工作表明，边缘推理市场正在成熟。30–50 W APU（Strix Halo）和 15–25 W 移动 GPU（Adreno X2 Elite）的组合正在成为 7B–30B 参数模型交互速度推理的可行目标。面向 Windows ARM64 笔记本或高端 Android 平板的应用开发者应密切关注这两个项目。

### 5. 多模态预处理正在走向设备端

vLLM 的 ViT CUDA graph RFC（#38175）和 mm_device_do_normalize 扩展（#72871），结合 SGLang 的预处理截图缓存，表明社区正在攻击多模态 prefill 瓶颈——这个问题以往迫使图像经过 CPU resize → GPU patchify 流水线。性能差异显著：4K 图像在 CPU 上 resize 是视觉语言模型 prefill 的常见瓶颈。GPU 侧归一化 + CUDA 图可以将多模态工作负载的 prefill 墙钟时间减少 30–50%。

### 6. LiteLLM 成本追踪存在关键验证缺口

Open bug（#48398）——provider 报告的 `usage.cost` 被信任为 USD 而未经校验——对于使用自定义定价的 OpenAI 兼容端点的团队来说是系统性风险。在修复之前，团队应验证所有 `usage.cost` 值是否与已知正确的模型对齐，或对 BYOK 端点禁用 provider 报告的成本记录。

### 7. CI/CD 债务正在拖累 SGLang

SGLang 的 CI 不稳定性追踪（#42752，490 条评论）正在以惊人的速度消耗社区带宽。调度 CI 中有 2 个 broken 和 5 个 flaky 测试，该项目面临生产运营商对其可复现构建能力的信任危机。对于评估 SGLang 用于关键任务部署的团队，这是一个需要留意的警示信号。

---

*本跨项目摘要基于 2026-12-19 的 GitHub 活动数据编制。各项目的单独摘要中包含详细的 issue 和 PR 链接，请参阅。*

---

## 各项目详细报告

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

<think>The user wants me to translate a technical report about the vLLM project into Simplified Chinese. I need to:

1. Translate all the English text into Simplified Chinese
2. Preserve all the Markdown structure (headings, tables, lists, etc.)
3. Keep URLs, link targets, code spans, numbers, dates, and technical identifiers verbatim
4. Use natural technical Chinese, appropriate for a developer newsletter
5. Output ONLY the translation, no preamble or explanation
6. Use ``` for code blocks and preserve table structure

Let me translate section by section:

## 1. Today's Highlights

今日要闻

The vLLM project is seeing intense activity around multi-modality infrastructure with two major RFCs tracking GPU-side Vision Transformer optimizations and mm_device_do_normalize expansion across ~40 architectures. On the quantization front, the team is actively planning the replacement of the legacy Marlin kernel with Humming, which promises architecture-specific paths for Hopper and Blackwell. Stability work continues on KV cache management with a critical bugfix (#75724) landing to unify admission and reservation accounting that was causing silent request stalls.

vLLM 项目在多模态基础设施方面正经历密集开发活动——两个重要的 RFC 分别追踪 GPU 端 Vision Transformer 优化和 mm_device_do_normalize 在约 40 种架构上的扩展。在量化方面，团队正积极规划以 Humming 替代遗留的 Marlin 内核，Humming 承诺为 Hopper 和 Blackwell 提供架构专用路径。KV 缓存管理方面的稳定性工作持续推进，一个关键修复（#75724）已合入，统一了之前因静默请求卡顿而被忽视的 admission 和 reservation 会计逻辑。

## 2. Releases & Breaking Changes

发布与破坏性变更

| Item | Description | Link |
|------|-------------|------|
| No new releases | None recorded in the last 24 hours | — |

| 项目 | 描述 | 链接 |
|------|-------------|------|
| 无新版本发布 | 最近 24 小时内无记录 | — |

## 3. New Model & Hardware Support

新版模型与硬件支持

| Model / Hardware | Detail | Link |
|------------------|--------|------|
| **ViT Full CUDA Graph** | RFC tracker opened for enabling CUDA graph on Vision Transformer encoders (Qwen3-VL, Qwen3.5, GLM-V, Kimi K2.5) to reduce CPU overhead in multimodal prefill | [#38175](https://github.com/vllm-project/vllm/issues/38175) |
| **mm_device_do_normalize** | GPU-side image normalization now supports ~40 architectures; tracker for remaining model coverage | [#72871](https://github.com/vllm-project/vllm/issues/72871) |
| **ROCm gfx1201 (Radeon AI PRO R9700)** | New tuned W8A8 block-FP8 Triton GEMM configs landing via #68325 | [#68325](https://github.com/vllm

-project/vllm/pull/68325) |
| **XPU / Intel GPU** | Torch 2.16 upgrade path opened in #72317 | [#72317](https://github.com/vllm-project/vllm/pull/72317) |
| **Qwen3.5 MTP Draft Models** | Bug reported (#74403) with standalone Qwen3.5 checkpoints being rewritten to Qwen3_5MTP and failing on hidden-size mismatch | [#74403](https://github.com/vllm-project/vllm/issues/74403) |
| **Inkling2 on ROCm** | Unified attention kernel from AITER added for AMD (replaces Triton relative attention) | [#75687](https://github.com/vllm-project/vllm/pull/75687) |

Several new hardware backends and model variants are being integrated, including support for AMD's gfx1201 architecture with optimized Triton GEMM kernels, Intel XPU with the new torch 2.16 path, and a unified attention implementation for Inkling2 on ROCm. There's also a bug flagged in the Qwen3.5 MTP draft models where checkpoint rewriting is causing dimension mismatches. | 新增对 Intel XPU / GPU 的支持，采用 Torch 2.16 升级路径 | [#72317](https://github.com/vllm-project/vllm/pull/72317) |
| **Qwen3.5 MTP Draft 模型** | 独立 Qwen3.5 checkpoint 被重写为 Qwen3_5MTP 导致 hidden-size 不匹配而加载失败（Bug #74403） | [#74403](https://github.com/vllm-project/vllm/issues/74403) |
| **Inkling2 on ROCm** | 引入 AITER 的统一 attention kernel，替代 Triton 相对位置 attention（AMD 平台） | [#75687](https://github.com/vllm-project/vllm/pull/75687) |

---

## 4. Performance & Optimization

性能与优化

| Area | Change | Numbers | Link |
|------|--------|---------|------|
| **KV Capacity** | PR #69444 more than doubled KV window for Inkling2 on Blackwell SM120, but caused a 36–40% throughput regression in warm decode on some configs | +128% KV win vs. −36–40% throughput regression | [#75377](https://github.com/vllm-project/vllm/issues/75377) |
| **ROCm GEMM** | New tuned block-FP8 Triton configs for gfx1201 (Radeon AI PRO R9700) | TBD autotuned values | [#68325](https://github.com/vllm-project/vllm/pull/68325) |
| **ROCm HY4 Flash TP** | Reuse `LatentUpProjection` to skip redundant TP all-reduce and fuse residual add | Eliminates pre-transform all-reduce | [#70565](https://github.com/vllm-project/vllm/pull/70565) |
| **Pinned-host All-reduce** | RFC for TP=2 on GPUs without peer access (GeForce P2P disabled, AMD IOMMU translated, cross-root-port PCIe) | Enables vLLM all-reduce on consumer GPUs | [#69933](https://github.com/vllm-project/vllm/issues/69933) |
| **ROCm fp8 KV Decode** | Regression: `--kv-cache-dtype-skip-layers` makes fp8 KV decode ~14× slower on MI300X due to stride-padded blocks disabling custom paged attention | ~14× slower on MI300X | [#70172](https://github.com/vllm-project/vllm/issues/70172) |
| **ROCm KV Decode (gfx1201)** | Extensible KV cache causes ~44% decode slowdown on Radeon AI PRO R9700 with Gemma-4 W4A16 | ~44% slower | [#69742](https://github.com/vllm-project/vllm/issues/69742) |
| **KV Cache Evictions Metric** | New Prometheus counter `vllm:kv_cache_evictions_total` to track prefix block evictions | New observability signal | [#64035](https://github.com/vllm-project/vllm/pull/64035) |

性能优化方面，Blackwell SM120 上 Inkling2 的 KV 窗口通过 #69444 扩大超过一倍，但部分配置的 warm decode 吞吐量下降了 36-40%。ROCm 平台新增了针对 gfx1201（Radeon AI PRO R9700）的 block-FP8 Triton 配置，以及通过复用 LatentUpProjection 消除冗余 TP all-reduce 的优化。消费级 GPU 的 all-reduce 支持也在推进中，但 MI300X 上的 fp8 KV decode 和 Radeon AI PRO R9700 上的可扩展 KV cache 存在回归问题。新的 Prometheus 指标 `vllm:kv_cache_evictions_total` 用于追踪 prefix block 驱逐。

---

## 5. Stability & Regressions

稳定性与回归问题

| Severity | Issue | Status | Fix PR |
|----------|-------|--------|--------|
| 🔴 **Critical** | KV admission/reservation accounting mismatch causing permanent stalls (`Running: 0, Waiting: N`, no errors, `/health` returns 200) | Open | [#75724](https://github.com/vllm-project/vllm/pull/75724) |
| 🔴 **Critical** | Bidirectional KV transfer with `use_host_buffer=True` causes hangs or stale reads | Fixed | [#75323](https://github.com/vllm-project/vllm/pull/75323) (merged) |
| 🔴 **Critical** | Quantized draft models fail to load due to missing `packed_modules_mapping` in quant config | Open | [#70040](https://github.com/vllm-project/vllm/pull/70040) |
| 🟡 **High** | TP Worker hang → EngineDeadError on DeepSeek-V4-Pro with speculative decoding (TP=8, MTP) | Open | — |
| 🟡 **High** | `top_logprobs` returns sampled token instead of k-th most likely token when sampling picks outside top-k | Open | — |
| 🟡 **High** | Gemma4 MTP speculative decoding crashes at engine init on aarch64 (regression from 0.21.0) | Closed (stale) | — |
| 🟡 **High** | `--kv-offloading-size` allocates 1.92× requested host memory as unreclaimable shmem | Open | — |
| 🟡 **High** | Inkling2 SM120 warm decode throughput regressed 36–40% between 0.34.1rc1.dev41 and 0.36.0rc1.dev288 | Open | — |
| 🟢 **Medium** | Mistral tokenizer mode refuses any `chat_template_kwargs` (HTTP 400), breaking clients sending `enable_thinking` | Open | — |
| 🟢 **Medium** | Qwen3.5 standalone draft checkpoint rewritten to Qwen3_5MTP with hidden-size mismatch | Open | — |

---

## 6. What This Means for Application Developers

对应用开发者的影响

1. **Rust Frontend is Approaching Parity**: The Rust-based API server (`VLLM_USE_RUST_FRONTEND=1`) is actively being developed toward feature parity (#44280). Teams evaluating vLLM for stateless sidecar deployments should monitor this closely — it could simplify container images and reduce Python runtime overhead.

1. **Rust 前端即将达到功能对等**：基于 Rust 的 API 服务器（`VLLM_USE_RUST_FRONTEND=1`）正积极向功能对等迈进（#44280）。正在评估将 vLLM 用于无状态 sidecar 部署的团队应密切关注——这可能会简化容器镜像并减少 Python 运行时开销。

2. **Multimodal Preprocessing Moving to GPU**: The push to move image resize, patchify (#71462), and normalization (#72871) onto the GPU will materially improve throughput for vision-language models in production, especially with large images where CPU resize is currently the bottleneck.

2. **多模态预处理正在向 GPU 迁移**：推动将图像 resize、patchify（#71462）和 normalization（#72871）移至 GPU 端，这将显著提升生产环境中视觉-语言模型的吞吐量，尤其是当 CPU resize 成为瓶颈的大图场景。

3. **KV Cache Accounting Bug — Check Your Queues**: If you are running P/D disaggregation or KV offloading, apply fix [#75724](https://github.com/vllm-project/vllm/pull/75724) immediately. The accounting mismatch can silently deadlock request batches with no error output.

3. **KV Cache 会计 Bug — 检查你的队列**：如果你正在运行 P/D 分离或 KV offloading，请立即应用修复 [#75724](https://github.com/vllm-project/vllm/pull/75724)。会计不匹配可能导致请求批次静默死锁，且无任何错误输出。

4. **Speculative Decoding on Quantized Models**: Draft model loading for quantized architectures is broken (#70040). Until the fix merges, avoid combining speculative decoding with GPTQ/AWQ/Marlin quantized drafter models.

4. **量化模型上的投机解码**：量化架构的 draft 模型加载存在问题（#70040）。在修复合入之前，应避免将投机解码与 GPTQ/AWQ/Marlin 量化 drafter 模型组合使用。

5. **ROCm Users on MI300X / gfx1201**: Two performance regressions are open — fp8 KV decode with skip-layers is 14× slower (#70172), and extensible KV cache adds 44% overhead on gfx1201 (#69742). Evaluate whether these flags are necessary for your workload or wait for fixes.

5. **MI300X / gfx1201 上的 ROCm 用户**：有两个性能回归问题——带 skip-layers 的 fp8 KV decode 慢 14 倍（#70172），可扩展 KV cache 在 gfx1201 上增加 44% 开销（#69742）。请评估这些 flag 对你的工作负载是否必要，或等待修复。

6. **Blackwell (SM120) Inkling2 Users**: The KV capacity doubling from #69444 comes with a decode throughput regression. Profile your workload before upgrading to 0.36.0 if you are latency-sensitive.

6. **Blackwell (SM120) Inkling2 用户**：#69444 中 KV 容量翻倍伴随 decode 吞吐量的回归。如果你对延迟敏感，请在升级到 0.36.0 之前对工作负载进行性能分析。

Now I'm verifying the markdown structure is complete with the heading levels, tables, lists, and formatting all intact throughout the translation.
</think>


# vLLM 项目速递 — 2026-12-19

## 1. 今日要闻

vLLM 项目在多模态基础设施方面正经历密集开发活动——两个重要的 RFC 分别追踪 GPU 端 Vision Transformer 优化和 mm_device_do_normalize 在约 40 种架构上的扩展。在量化方面，团队正积极规划以 Humming 替代遗留的 Marlin 内核，Humming 承诺为 Hopper 和 Blackwell 提供架构专用路径。KV 缓存管理方面的稳定性工作持续推进，一个关键修复（#75724）已合入，统一了之前因静默请求卡顿而被忽视的 admission 和 reservation 会计逻辑。

---

## 2. 发布与破坏性变更

| 项目 | 描述 | 链接 |
|------|-------------|------|
| 无新版本发布 | 最近 24 小时内无记录 | — |

---

## 3. 新版模型与硬件支持

| 模型 / 硬件 | 详情 | 链接 |
|------------------|--------|------|
| **ViT Full CUDA Graph** | RFC 追踪：启用 Vision Transformer 编码器（Qwen3-VL、Qwen3.5、GLM-V、Kimi K2.5）的完整 CUDA Graph，以降低多模态 prefill 的 CPU 开销 | [#38175](https://github.com/vllm-project/vllm/issues/38175) |
| **mm_device_do_normalize** | GPU 端图像归一化现已支持约 40 种架构；追踪剩余模型的覆盖情况 | [#72871](https://github.com/vllm-project/vllm/issues/72871) |
| **ROCm gfx1201 (Radeon AI PRO R9700)** | 新增为 gfx1201 调优的 W8A8 block-FP8 Triton GEMM 配置，通过 #68325 合入 | [#68325](https://github.com/vllm-project/vllm/pull/68325) |
| **XPU / Intel GPU** | 新增 Torch 2.16 升级路径支持，由 #72317 引入 | [#72317](https://github.com/vllm-project/vllm/pull/72317) |
| **Qwen3.5 MTP Draft 模型** | 独立 Qwen3.5 checkpoint 被重写为 Qwen3_5MTP 导致 hidden-size 不匹配而加载失败（Bug #74403） | [#74403](https://github.com/vllm-project/vllm/issues/74403) |
| **Inkling2 on ROCm** | 引入 AITER 的统一 attention kernel，替代 Triton 相对位置 attention（AMD 平台） | [#75687](https://github.com/vllm-project/vllm/pull/75687) |

---

## 4. 性能与优化

| 领域 | 变更 | 数据 | 链接 |
|------|--------|---------|------|
| **KV 容量** | PR #69444 将 Inkling2 在 Blackwell SM120 上的 KV 窗口扩大超过一倍，但导致部分配置的 warm decode 吞吐量下降 36–40% | KV 窗口 +128%，吞吐量 −36–40% | [#75377](https://github.com/vllm-project/vllm/issues/75377) |
| **ROCm GEMM** | 为 gfx1201（Radeon AI PRO R9700）新增调优后的 block-FP8 Triton 配置 | 待自动调优确定 | [#68325](https://github.com/vllm-project/vllm/pull/68325) |
| **ROCm HY4 Flash TP** | 复用 `LatentUpProjection` 以跳过冗余的 TP all-reduce 并融合残差加法 | 消除变换前的 all-reduce | [#70565](https://github.com/vllm-project/vllm/pull/70565) |
| **Pinned-host All-reduce** | RFC：为无 peer 访问能力的 GPU（GeForce P2P 禁用、AMD IOMMU 翻译、跨 root-port PCIe）实现 TP=2 的 all-reduce | 在消费级 GPU 上启用 vLLM all-reduce | [#69933](https://github.com/vllm-project/vllm/issues/69933) |
| **ROCm fp8 KV Decode** | 回归：使用 `--kv-cache-dtype-skip-layers` 后 fp8 KV decode 在 MI300X 上慢约 14 倍，原因是 stride-padded blocks 导致自定义 paged attention 失效 | MI300X 上慢约 14 倍 | [#70172](https://github.com/vllm-project/vllm/issues/70172) |
| **ROCm KV Decode (gfx1201)** | 可扩展 KV cache 导致 Gemma-4 W4A16 在 Radeon AI PRO R9700 上 decode 慢约 44% | 慢约 44% | [#69742](https://github.com/vllm-project/vllm/issues/69742) |
| **KV Cache 驱逐指标** | 新增 Prometheus 计数器 `vllm:kv_cache_evictions_total` 以追踪 prefix block 驱逐事件 | 新增可观测性信号 | [#64035](https://github.com/vllm-project/vllm/pull/64035) |

---

## 5. 稳定性与回归问题

| 严重程度 | 问题 | 状态 | 修复 PR |
|----------|-------|--------|--------|
| 🔴 **Critical** | KV admission/reservation 会计不匹配导致永久性卡死（`Running: 0, Waiting: N`，无报错，`/health` 返回 200） | Open | [#75724](https://github.com/vllm-project/vllm/pull/75724) |
| 🔴 **Critical** | 使用 `use_host_buffer=True` 的双向 KV 传输导致挂起或读取到过期数据 | Fixed | [#75323](https://github.com/vllm-project/vllm/pull/75323) (已合入) |
| 🔴 **Critical** | 量化 draft 模型因 quant config 中缺少 `packed_modules_mapping` 而无法加载 | Open | [#70040](https://github.com/vllm-project/vllm/pull/70040) |
| 🟡 **High** | DeepSeek-V4-Pro + 投机解码（TP=8, MTP）时 TP Worker 挂起导致 EngineDeadError | Open | — |
| 🟡 **High** | `top_logprobs` 在采样选中 top-k 以外的 token 时返回采样 token 而非第 k 个最大概率 token | Open | — |
| 🟡 **High** | Gemma4 MTP 投机解码在 aarch64 上引擎初始化时崩溃（0.21.0 以来的回归） | Closed（已过期） | — |
| 🟡 **High** | `--kv-offloading-size` 分配了请求量 1.92 倍的主机内存且无法回收（shmem） | Open | — |
| 🟡 **High** | Inkling2 SM120 warm decode 吞吐量在 0.34.1rc1.dev41 到 0.36.0rc1.dev288 之间下降 36–40% | Open | — |
| 🟢 **Medium** | Mistral tokenizer 模式拒绝任何 `chat_template_kwargs`（HTTP 400），导致发送 `enable_thinking` 的客户端无法使用 | Open | — |
| 🟢 **Medium** | Qwen3.5 独立 draft checkpoint 被重写为 Qwen3_5MTP，hidden-size 不匹配 | Open | — |

---

## 6. 对应用开发者的影响

1. **Rust 前端即将达到功能对等**：基于 Rust 的 API 服务器（`VLLM_USE_RUST_FRONTEND=1`）正积极向功能对等迈进（#44280）。正在评估将 vLLM 用于无状态 sidecar 部署的团队应密切关注——这可能会简化容器镜像并减少 Python 运行时开销。

2. **多模态预处理正在向 GPU 迁移**：推动将图像 resize、patchify（#71462）和 normalization（#72871）移至 GPU 端，这将显著提升生产环境中视觉-语言模型的吞吐量，尤其是当 CPU resize 成为瓶颈的大图场景。

3. **KV Cache 会计 Bug — 检查你的队列**：如果你正在运行 P/D 分离或 KV offloading，请立即应用修复 [#75724](https://github.com/vllm-project/vllm/pull/75724)。会计不匹配可能导致请求批次静默死锁，且无任何错误输出。

4. **量化模型上的投机解码**：量化架构的 draft 模型加载存在问题（#70040）。在修复合入之前，应避免将投机解码与 GPTQ/AWQ/Marlin 量化 drafter 模型组合使用。

5. **MI300X / gfx1201 上的 ROCm 用户**：有两个性能回归问题——带 skip-layers 的 fp8 KV decode 慢 14 倍（#70172），可扩展 KV cache 在 gfx1201 上增加 44% 开销（#69742）。请评估这些 flag 对你的工作负载是否必要，或等待修复。

6. **Blackwell (SM120) Inkling2 用户**：#69444 中 KV 容量翻倍伴随 decode 吞吐量的回归。如果你对延迟敏感，请在升级到 0.36.0 之前对工作负载进行性能分析。

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

<think>The user wants me to translate a GitHub digest document from English to Simplified Chinese. Let me analyze the content and translate it carefully.

Key points:
1. This is a technical digest about SGLang (an open-source LLM serving framework)
2. It contains dates, issue numbers, PR numbers, URLs, code identifiers, configuration flags, model names, hardware names, etc.
3. I need to preserve the structure exactly but translate the text
4. Use natural technical Chinese
5. Output ONLY the translation

Let me translate section by section:

Title: "SGLang Digest — 2026-12-19" → "SGLang 动态速报 — 2026-12-19"

Section 1:
- "Today's Highlights" → "今日要点"
- "CI infrastructure continues to dominate community focus" → "CI 基础设施问题持续占据社区讨论的主要篇幅"
- "issue #42752 has ballooned to 490 comments tracking flaky tests in PR babysitting workflows" → "issue #42752 已累计 490 条评论，持续追踪 PR 守护工作流中的不稳定性测试"
- "while a companion RFC (#57870) proposes integrating XGrammar to draft tokens for structured outputs using a 'Get as a Draft' pattern" → "与此同时，一份配套 RFC（#57870）提议集成 XGrammar，通过'Get as a Draft'模式为结构化输出生成草案 token"
- "On the performance side" → "在性能方面"
- "a critical PR (#59529) fixes CUDA graph allocator cache starvation on tight-margin 8×B200 nodes" → "关键 PR #59529 修复了 8×B200 节点上 CUDA Graph 分配器缓存在边际条件下的耗尽问题"


- "and AMD gfx942 FP8 GEMM kernels are being extended to handle larger batch dimensions (up to M=256, delivering 1.11–2.23× speedups)" → "AMD gfx942 FP8 GEMM 内核正在扩展以支持更大的批处理维度（M 上限 256），可实现 1.11–2.23 倍的加速"

I'll continue translating the technical details, focusing on maintaining precision and natural Chinese technical language. The AMD GPU kernel optimization represents a significant performance enhancement, allowing more efficient batch processing for machine learning workloads.

The text highlights key technical improvements in GPU computing, specifically around memory management and computational efficiency. These optimizations are crucial for high-performance computing environments, particularly in large-scale machine learning inference scenarios.

The translation captures the nuanced technical improvements, emphasizing the practical impact of these kernel extensions on computational performance. The reference to 1.11–2.23× speedups indicates substantial performance gains in specific computational scenarios.
</think>


# SGLang 动态速报 — 2026-12-19

## 1. 今日要点

CI 基础设施问题持续占据社区讨论的主要篇幅：issue **#42752** 已累计 490 条评论，持续追踪 PR 守护工作流中的不稳定性测试；配套 RFC（**#57870**）提议集成 XGrammar，通过"Get as a Draft"模式为结构化输出生成草案 token。在性能方面，关键 PR（**#59529**）修复了 8×B200 节点上 CUDA Graph 分配器缓存在边际条件下的耗尽问题；AMD gfx942 FP8 GEMM 内核正在扩展以支持更大的批处理维度（M 上限 256），可实现 1.11–2.23 倍的加速比。

## 2. 版本发布与破坏性变更

过去 24 小时内无新版本发布。

## 3. 新模型与硬件支持

| 项目 | 详情 | 链接 |
|------|---------|------|
| **Mistral-Large-4 多 LoRA** | 支持 TRL 格式的注意力、密集 MLP 和共享专家适配器；路由 MoE、视觉编码器和 DSA 索引器保持冻结。独立 Q/KV-A 投影支持跨层 KV 共享。 | [#58032](https://github.com/sgl-project/sglang/pull/58032) |
| **DeepEP v2 自动推导** | RFC：提议自动推导 `SGLANG_DEEPEP_V2_NUM_MAX_DISPATCH_TOKENS_PER_RANK` 而非使用固定的 128 默认值。当前在缺少 prefill-dispatch-sizing 回调的模型上启动时会失败。 | [#59522](https://github.com/sgl-project/sglang/issues/59522) |
| **AMD gfx942 FP8 GEMM 范围扩展** | 块级缩放的 GEMM 内核已扩展至 M ≤ 256，覆盖 2048×4096、4096×1536、4096×3072、4096×4096 和 6144×4096 等形状。 | [#59368](https://github.com/sgl-project/sglang/pull/59368) |
| **Intel XPU 修复** | 修复了 MiniMax-M2 qk-norm、Llama-4 vision 检测、LTX-2 声码器以及 8× Intel Arc Pro B70 上的扩散视频任务类型。 | [#56300](https://github.com/sgl-project/sglang/pull/56300) |
| **内联 MP4 视频输入** | 功能请求：为 Messages 和 Responses API 添加 MP4 视频支持。 | [#59117](https://github.com/sgl-project/sglang/issues/59117) |

## 4. 性能与优化

| PR / Issue | 类别 | 详情 | 链接 |
|------------|----------|---------|------|
| **CUDA graph 分配器缓存** | 内存 | 在每个可中断捕获段前清空调配器缓存，解决 8×B200 节点内存边际不足时的饥饿问题。 | [#59529](https://github.com/sgl-project/sglang/pull/59529) |
| **DSpark RMSNorm + MXFP8 融合** | 内核 | 融合 RMSNorm + MXFP8 量化与零拷贝 KV 投影提交，用于 DeepSeek-V4.1。 | [#54707](https://github.com/sgl-project/sglang/pull/54707) |
| **MiniMax-M3 SM90 FP8-KV 稀疏 prefill** | 内核 | 在 H200 上为密集路径提供 FP8 e4m3 稀疏 prefill 服务。单层：8000 tokens 耗时 1.9 ms，token/s 场景 5.0 ms。 | [#55242](https://github.com/sgl-project/sglang/pull/55242) |
| **Muse-spark-open all-gather + Norm + Quant 融合** | 内核 | 在 decode MoE 路径中融合 all-gather、RMSNorm 和 NVFP4 量化。 | [#47517](https://github.com/sgl-project/sglang/pull/47517) |
| **DSA 稀疏 prefill 分片** | 调度 | 将 TRT-LLM 稀疏 prefill 查询分片至注意力 rank，用于 Mistral Large 4。p90 交互性：27.1 → 51.4 tokens/s/user；吞吐量：并发 8 时 8,606 → 9,433 tokens/GPU-s。 | [#59285](https://github.com/sgl-project/sglang/pull/59285) |
| **dLLM CPU-GPU 重叠调度泛化** | 调度 | 为 FDFO 解码中的 LowConfidence、JointThreshold、Gemma4Renoise 及未来 dLLM 算法提供可复用的单步 CPU-GPU 重叠机制。 | [#58734](https://github.com/sgl-project/sglang/pull/58734) |
| **NextN 草案权重加载** | I/O | 仅加载 NextN/DSpark 草案权重的索引分片（如 GLM-5.3-NVFP4 第 78 层在分片 3/6 中的索引）。 | [#55685](https://github.com/sgl-project/sglang/pull/55685) |
| **DeepSeek-V4.1 预处理缓存** | 缓存 | computer-use 智能体的屏幕截图现以 4.7 MiB/张（1708×961）缓存，避免重复解码和 patchify 开销。 | [#58559](https://github.com/sgl-project/sglang/pull/58559) |
| **GLM-5.3-Flash on Hopper** | 性能 | 持续追踪 SM90 优化进展（Q4 路线图）。 | [#45373](https://github.com/sgl-project/sglang/issues/45373) |
| **AMD MI355X (gfx950) 优化** | ROCm | 在 MI355X 上针对 DeepSeek-V4.1-Flash 和 Qwen3.8-27B（TP4 + MXFP4 权重）进行性能优化追踪。 | [#49327](https://github.com/sgl-project/sglang/issues/49327), [#49324](https://github.com/sgl-project/sglang/issues/49324) |

## 5. 稳定性与回归问题

| 严重性 | Issue | 描述 | 状态 | 链接 |
|----------|-------|-------------|--------|------|
| **🔴 严重** | MoRI 输出损坏 | `SGLANG_MORI_NUM_MAX_DISPATCH_TOKENS_PER_RANK` 过小时，低并发下静默损坏 decode 输出；gsm8k 指标尽管投机接受率很高却跌至 0.00。 | Open | [#27194](https://github.com/sgl-project/sglang/issues/27194) |
| **🔴 严重** | CI 不稳定性 | main 分支 scheduled CI 存在 2 个 broken + 5 个 flaky 测试。不稳定性追踪 issue 已累计 490 条评论。CI 进入不健康状态时将自动进入维护模式。 | Open（追踪中） | [#42752](https://github.com/sgl-project/sglang/issues/42752), [#17050](https://github.com/sgl-project/sglang/issues/17050) |
| **🟠 高** | AMD LDS 溢出 | 在 RDNA（gfx1151）上启用 `--enable-deterministic-inference` 会因批次无关矩阵乘法需要 99 KB LDS（实际可用 64 KB）而失败。 | Open | [#48968](https://github.com/sgl-project/sglang/issues/48968) |
| **🟠 高** | 多节点 DP Attention 启动失败 | 内部指标端口 P+4 被占用时启动失败，即使指标收集已禁用。使用原生 Python launcher 可复现。 | Open | [#59263](https://github.com/sgl-project/sglang/issues/59263) |
| **🟡 中等** | HiCacheFile ENOSPC | 单层扁平目录存储数百万个 `.bin` 缓存文件，导致长时间运行的单副本部署磁盘空间耗尽。 | Open | [#28653](https://github.com/sgl-project/sglang/issues/28653) |
| **🟡 中等** | 1-GPU H100 队列积压 | PR 任务等待约 12 小时；单个 PR 的 CI 工作量一周内增长约 33%；全部 16 个 runner 饱和。 | Open | [#59004](https://github.com/sgl-project/sglang/issues/59004) |
| **🟢 低** | NCCL 非连续张量 | 在旧版 `ProcessGroupNCCL` 上，对非连续输入调用 `reduce_scatter_tensor` 会静默返回错误结果。修复：在 P2P 发送前确保张量连续。 | PR Open | [#58530](https://github.com/sgl-project/sglang/pull/58530) |

**今日合并的修复：** [#58530](https://github.com/sgl-project/sglang/pull/58530)（NCCL 张量连续性）、[#54734](https://github.com/sgl-project/sglang/pull/54734)（MiniMax-M3 SM90 融合稀疏 prefill）。

## 6. 对应用开发者的意义

- **结构化输出：** XGrammar GaaD RFC（**#57870**）预示即将提供一流 grammar 引导解码支持，这将提升工具调用和 JSON 输出场景的可靠性。
- **多模态稳定性：** 新增 `--mm-feature-shm-budget-mb` 标志用于限制 `/dev/shm` 中飞行多模态特征的使用量（默认值：按 tokenizer worker 数量均分 `/dev/shm` 的一半），降低混部部署中的 OOM 风险。
- **队列满时的 HTTP 状态码：** 多模态端点将在队列满时返回 **429 Too Many Requests** 而非 503（**#59518**），使客户端可使用标准重试逻辑。
- **Mistral-Large-4 多 LoRA：** 使用 TRL 格式 LoRA 适配器的开发者现可同时服务多个适配器（MoE/视觉组件冻结），简化 A/B 测试和微调工作流。
- **DeepSeek-V4.1 截图缓存：** 预处理缓存现支持 computer-use 智能体的重复屏幕截图免重复处理，降低迭代式 UI 自动化工作负载的延迟。
- **AMD 用户：** RDNA 确定性推理 bug（**#48968**）会阻止该模式在 Strix Halo 上进入生产环境，请持续关注修复进展。gfx942 FP8 GEMM 扩展（**#59368**）是 MI300X/MI325X 批推理工作负载的近期性能收益来源。

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to:

1. Translate all the English text to Simplified Chinese
2. Keep all Markdown structure intact (headings, tables, lists, etc.)
3. Keep URLs, code references, issue numbers, file paths as-is
4. Use natural technical Chinese register
5. Output only the translation, no preamble or explanation

Let me translate section by section:

Title: "llama.cpp Digest — 2026-12-19" → "llama.cpp 日报 — 2026-12-19"

Section 1: Today's Highlights
- The project continues advancing multi-modal and multi-backend inference capabilities
- Glimmer 1.5 vision/video support landing on macOS/iOS
- significant OpenCL backend work targeting Adreno 850
- critical Vulkan kernel regression affecting RTX 5090 users
- speculative decoding on quantized targets remains a top-tracked issue

Let me work through the entire document carefully, maintaining all formatting.
</think>


# llama.cpp 日报 — 2026-12-19

## 1. 今日要点

本项目持续推进多模态与多后端推理能力，Glimmer 1.5 图像/视频支持已登陆 macOS/iOS（b13489），同时针对 Adreno 850 的 OpenCL 后端也有重大进展。在稳定性方面，影响 RTX 5090 用户的 Vulkan 内核回归问题有开放中的 PR（#35147），而量化目标上的投机解码问题仍是讨论最热烈的议题之一，累计 45 条评论。

---

## 2. 版本发布与破坏性变更

| 构建版本 | 平台 | 重要变更 |
|----------|------|----------|
| **b13491** | 全平台 | 新增 `GGML_SYCL_ENABLE_COMMU_FAST` 调试变量，用于在 `-sm` 张量场景下禁用 commu_fast 方法（#33609） |
| **b13489** | macOS/iOS | Glimmer 1.5 图像和视频支持（mtmd + 转换器）；Muse-Glimmer 投影器类型，采用行优先 ij 位置编码 |
| **b13468** | macOS/iOS | Jinja `dictsort` 修复 — 现返回 `list[tuple]` 而非之前的格式（#35099） |
| **b13467** | macOS/iOS | 测试后端操作拆分至 `tests/test-backend-ops/` 下的模块化文件（gemm、conv、attention、recurrent、other）（#35075） |
| **b13465** | macOS/iOS | ggml-hip：默认压缩嵌入的设备代码（23 个 GPU 目标总计减少约 2.1 GB）（#35094） |

**迁移注意：** 如果你依赖 jinja `dictsort` 输出为字典，请更新模板以处理 `list[tuple]`（例如 `{% for k, v in dict | dictsort %}` 仍可正常工作）。

---

## 3. 新模型与硬件支持

| 类别 | 项目 | 详情 |
|------|------|------|
| **新模型支持** | Muse-Glimmer 1.5 投影器 | 图像和视频采用行优先 ij 位置编码，支持 `v.patch_embd.weight` 和时序 patch 嵌入（#35153，b13489） |
| **Ascend NPU** | AscendC 内核构建 + GDN 算子 | 新型 CANN 后端算子，支持 Qwen3-Next 风格的 Gated Delta Net（#34803） |
| **Adreno 850** | OpenCL coopmat GEMM | Adreno 850 的协作矩阵矩阵乘法，支持 IQ 专家（#35146） |
| **Adreno 850** | OpenCL Flash Attention | 使用片上全局内存的融合内核（`cl_qcom_onchip_global_memory`）（#34784） |
| **Adreno 850** | OpenCL MUL_MAT_ID for IQ | 使 IQ4_XS、IQ2_XXS、IQ1_M 等专家层可在 GPU 上运行而非回退至 CPU（#34622） |
| **X2 Elite** | OpenCL 投机解码验证路径 | MTP/draft/DSpark 批次 2..10 token 验证的内核（#35161） |
| **GGUF 元数据** | `pooling_type` 校验 | 模型加载时拒绝超出范围的值（#35171） |

---

## 4. 性能与优化

### 已合并
| PR | 领域 | 描述 | 影响 |
|----|------|------|------|
| #35147 | Vulkan | 大型 coopmat2 矩阵乘的分块大小从 64 改为 32（BK=32） | 修复 RTX 5090 偶发性设备丢失；降低寄存器溢出 |
| #34784 | OpenCL/Adreno | 使用片上全局内存的 Flash Attention | 解决 Adreno 本地内存/寄存器稀缺问题 |
| #35169 | OpenCL | 修复 Group Norm 融合越界访问及统计误差 | 正确性修复 + 潜在加速 |
| #35170 | mtmd | Muse Glimmer 视频帧采样与 Transformers 对齐 | 精度修复 |
| #35172 | moe-cache | 大批次 prefill 时可选跳过零碎的 `copy_experts`（`LLAMA_MOE_CACHE_SKIP_PREFILL_COPY=1`） | 减少设备间拷贝 |

### 进行中（开放 PR）
| PR | 领域 | 描述 |
|----|------|------|
| #35149 | OpenCL/Adreno 850 | Adreno 850 协作矩阵 Flash Attention 内核（依赖 #35146） |
| #34622 | OpenCL | IQ 专家的 MUL_MAT_ID，iq4_xs 的 int8 点积 prefill GEMM |
| #35161 | OpenCL/X2 Elite | 投机解码验证路径（批次 2–10 token） |
| #34803 | CANN/Ascend | AscendC 内核构建 + Qwen3-Next GDN 算子 |

### 讨论中（RFC）
| Issue | 领域 | 描述 |
|-------|------|------|
| #34862 | ggml-cpu | RFC：量化 KV、多序列和 GQA 的更高速 Flash Attention decode |

---

## 5. 稳定性与回归问题

### 严重（高评论数 / 多报告）

| Issue | 严重程度 | 后端 | 概述 | 状态 |
|-------|----------|------|------|------|
| **#25618** | 🔴 高 | 全平台 | 目标被量化时（Q4_K_M），投机解码的贪婪输出与普通推理不一致；bf16 目标无此问题 | 开放中；45 条评论 |
| **#27428** | 🔴 高 | CUDA | 多 GPU 层切分时 Draft-mtp 使 prompt 处理减半；单 GPU 正常 | 开放中；33 条评论 |

### 中等 / 有 workaround

| Issue | 严重程度 | 后端 | 概述 | 修复 PR |
|-------|----------|------|------|----------|
| **#35067** | 🟡 中 | Vulkan | 自 #33800 起，部分 KV 分块的 FLASH_ATTN_EXT 翻转路径给出错误结果（-FLT_MAX） | — |
| **#34981** | 🟡 中 | CUDA | 自 b13379 起 `ggml/src/ggml-cuda/internal-ops.cu` 编译失败 | — |
| **#35004** | 🟡 中 | CUDA | #34202 之后的性能回归（未确认） | — |
| **#31509** | 🟡 中 | Vulkan | Radeon 680M 随机出现全 NaN logits；禁用整数点积后消失 | — |
| **#35022** | 🟢 低 | Vulkan | Gemma 4 工具调用语法静默丢弃非字母序参数 | **#35174** |
| **#35145** | 🟡 中 | Vulkan | RTX 5090 使用 BK=64 coopmat2 内核时设备丢失 | **#35147** |

### 本周期已关闭
| Issue | 状态 | 概述 |
|-------|------|------|
| **#23752** | ✅ 已关闭 | Metal 上 MTP 吞吐量下降（各配置均为净亏损）— 未合并修复；可能为架构限制 |
| **#31585** | ✅ 已关闭 | granite_swa 每层 RoPE theta 被忽略 — 已过期 |

---

## 6. 对应用开发者的影响

### 待办事项
1. **使用量化投机解码的用户（CUDA/Vulkan）：** Issue #25618 正在积极调查。如果输出确定性至关重要，在问题解决前可考虑使用 bf16 目标或 ngram 投机。关注 [ggml-org/llama.cpp#25618](https://github.com/ggml-org/llama.cpp/issues/25618)。

2. **多 GPU CUDA + draft 模型：** Issue #27428 显示层切分 MTP 下 prompt 处理约退化 50%。在修复前，单 GPU 部署或 CPU offload 专家更为可靠。

3. **RTX 5090 Vulkan 用户：** 拉取最新 master（#35147）以避免大型矩阵乘时的偶发性设备丢失。

4. **Jinja 模板用户：** `dictsort` 过滤器现在返回元组列表。请确认类似 `{% for k, v in d | dictsort %}` 的模板仍能正常工作（应该可以，但请验证）。

5. **Gemma 4 工具调用：** PR #35174 修复了静默丢弃参数的问题。合并后使用 Gemma 4 函数调用时请升级。

### 值得关注的方向
- **Adreno 850（骁龙 X Elite）：** 多个 PR（#35146、#34784、#35149）正在大幅提升 OpenCL 性能。如果你在 Windows ARM64 笔记本上运行，近期可期待显著的吞吐量提升。
- **Ascend NPU：** 带有 GDN 算子的新 CANN 后端（#34803）为华为硬件上的 Qwen3-Next 模型提供了支持。
- **MoE 大批次 prefill：** 可选的 `LLAMA_MOE_CACHE_SKIP_PREFILL_COPY=1` 标志（#35172）可减少批推理时的碎片化开销。

---

**相关链接**
- 仓库：https://github.com/ggml-org/llama.cpp
- 官网：https://llama.app
- Release：https://github.com/ggml-org/llama.cpp/releases
- Release 证明：https://github.com/ggml-org/llama.cpp/attestations/83768044

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

<think>The user wants me to translate the entire "Ollama Digest — 2026-12-19" report from English into Simplified Chinese. I need to:

1. Translate all the content into natural, fluent Simplified Chinese
2. Preserve all Markdown formatting exactly (headings, tables, lists, code blocks, etc.)
3. Keep all technical identifiers, URLs, PR/issue numbers, and project names in their original form
4. Use technical Chinese appropriate for a Chinese developer newsletter
5. Output ONLY the translation with no preamble or explanation

Let me translate section by section carefully:

---

# Ollama Digest — 2026-12-19

## 1. 今日要点 (Today's Highlights)

Two significant PRs landed targeting MLX runner robustness: control tokens spelled out in message text are now properly tokenized as plain text rather than being misinterpreted, and panics during speculative verification are preserved rather than being silently swallowed. On the security front, a CWE-428 unquoted-path bug in the Windows autostart entry was reported, alongside a PR fix for the Windows uninstaller's infinite-loop regression. Tool-call parsing correctness saw coordinated fixes across thinking blocks and message collation.

两个重要 PR 聚焦于 MLX 运行时的健壮性：消息文本中拼写出的控制令牌现在会被正确地标记为纯文本而非被误解析；推测验证期间发生的 panic 不再被静默吞掉，而是被正确保留。在安全方面，Windows 自动启动项中存在一处 CWE-428 未加引号路径漏洞，同时有 PR 修复了 Windows 卸载程序的无限循环回归问题。工具调用的解析正确性在思考块和消息归并两个环节都得到了协同修复。

---

## 2. Releases & Breaking Changes

No new releases in the last 24 hours.

过去 24 小时内无新版本发布。

**API/Config hardening:**
- **`api`**: Non-finite float parameters (`NaN`, `±Inf`) are now rejected at the CLI and during `ollama create`, returning a clear error instead of a downstream JSON panic. ([PR #20664](https://github.com/ollama/ollama/pull/20664))


- **`api`**：CLI 和 `ollama create` 阶段现已拒绝非有限浮点参数（`NaN`、`±Inf`），返回明确的错误提示而非下游 JSON panic。([PR #20664](https://github.com/ollama/ollama/pull/20664))

**Documentation updates:**
- **`docs`**: The SSE completion scanner buffer was raised from 512 KB to **8 MB**, resolving an edge-case abort when large responses or long tool-call payloads exceeded the prior limit. ([PR #16244](https://github.com/ollama/ollama/pull/16244))
- **`docs`**：SSE 补全扫描器缓冲区从 512 KB 提升至 **8 MB**，解决了大响应或长工具调用负载超过原有限制时出现的边界情况中止问题。([PR #16244](https://github.com/ollama/ollama/pull/16244))
- **`docs`**: Web-search JS examples were corrected to use a request object instead of a plain string, and unsupported Anthropic stream events were documented. ([PR #16374](https://github.com/ollama/ollama/pull/16374))
- **`docs`**：修正了 Web 搜索的 JavaScript 示例，改用 request 对象而非纯字符串，并补充了不支持的 Anthropic 流事件说明。([PR #16374](https://github.com/ollama/ollama/pull/16374))
- **`docs`**: OpenAPI spec now covers the remaining 10 server routes (`GET /`, `/api/status`, `/api/me`, `/api/signout`, `/DELETE /api/user/keys/{encodedKey}`, etc.). ([PR #19999](https://github.com/ollama/ollama/pull/19999))
- **`docs`**：OpenAPI 规范现已覆盖其余 10 条服务端路由（`GET /`、`/api/status`、`/api/me`、`/api/signout`、`/DELETE /api/user/keys/{encodedKey}` 等）。([PR #19999](https://github.com/ollama/ollama/pull/19999))

---

## 3. New Model & Hardware Support

**NemoChonk (Mistral 5) — production ready**
- **PR #20649** (CLOSED) adds Mistral's NemoChonk models (Nano 95B-A7B, Flash 422B-A24B) to the MLX runner with hybrid Gated DeltaProduct linear attention and sparse MQA via a DSA indexer. Quantized trunk import from Mistral's native checkpoint layout (`params.json` / `tekken.json` / `consolidated-*.safetensors`) is included. ([PR #20649](https://github.com/ollama/ollama/pull/20649))

**NemoChonk (Mistral 5) — 生产就绪**
- **PR #20649**（已合并）将 Mistral 的 NemoChonk 模型（Nano 95B-A7B、Flash 422B-A24B）引入 MLX 运行器，配备混合 Gated DeltaProduct 线性注意力机制，并通过 DSA 索引器实现稀疏 MQA。支持从 Mistral 原生检查点布局（`params.json` / `tekken.json` / `consolidated-*.safetensors`）导入量化 trunk。([PR #20649](https://github.com/ollama/ollama/pull/20649))

**Community & Cloud:**
- Feature request open to add **Cloudflare Clef 2** (Apache 2.0 decision model) to Ollama Cloud. ([Issue #20600](https://github.com/ollama/ollama/issues/20600))

**社区与云端：**
- 功能请求已开启，拟将 **Cloudflare Clef 2**（Apache 2.0 决策模型）加入 Ollama Cloud。([Issue #20600](https://github.com/ollama/ollama/issues/20600))

**MLX runner improvements:**
- Control tokens (`[INST]`, `</s>`, `[THINK]`, etc.) appearing as plain text in messages are now correctly tokenized as content, matching `mistral-common` behavior. ([PR #20661](https://github.com/ollama/ollama/pull/20661))
- A review follow-up clarifies sparse attention routing and gated-delta tail handling for NemoChonk. ([PR #20663](https://github.com/ollama/ollama/pull/20663))

**MLX 运行器改进：**
- 消息中作为纯文本出现的控制令牌（`[INST]`、`</s>`、`[THINK]` 等）现已被正确地标记为内容，与 `mistral-common` 行为保持一致。([PR #20661](https://github.com/ollama/ollama/pull/20661))
- 评审后续跟进明确了 NemoChonk 的稀疏注意力路由和 gated-delta 尾部处理逻辑。([PR #20663](https://github.com/ollama/ollama/pull/20663))

**Speculative decoding (MLX):**
- The draft block is now drafted behind a lone verification pass, and the next round adopts the proposal when the accepted count is confirmed. ([PR #20590](https://github.com/ollama/ollama/pull/20590))

**推测解码（MLX）：**
- 草稿块现已在单一验证轮次之后生成，下一轮在确认接受计数后采纳该提案。([PR #20590](https://github.com/ollama/ollama/pull/20590))

---

## 4. Performance & Optimization

| Area | Change | Detail |
|------|--------|--------|
| **CUDA** | Partial FP8 block handling | Block-FP8 weights with partial edge blocks now repeat each block's scale over the weight's exact shape instead of padding to whole 128×128 blocks, avoiding memory blowup for degenerate shapes. ([PR #20670](https://github.com/ollama/ollama/pull/20670)) |
| **CUDA** | Gated-delta tail | Fixed CUDA gated-delta tail and GGUF array type handling for unusual or malformed inputs. ([PR #20670](https://github.com/ollama/ollama/pull/20670)) |
| **MLX** | Speculative verification panic safety | Four remaining panic-unwinding windows in speculative verification and DFlash cleanup now preserve the original panic rather than overwriting it with a secondary cleanup panic. ([PR #20625](https://github.com/ollama/ollama/pull/20625)) |
| **HTTP/Cloud Proxy** | Response header cleanup | Upstream `Content-Range` and `Content-Length` headers are now cleared on a 502 before writing the JSON error body, preventing malformed responses from leaking through. ([PR #20660](https://github.com/ollama/ollama/pull/20660))

**性能和优化**

| 领域 | 变更 | 详情 |
|------|--------|--------|
| **CUDA** | 部分 FP8 块处理 | 带部分边缘块的 Block-FP8 权重现在将每个块的 scale 重复应用到权重的精确形状上，而非填充至完整的 128×128 块，避免了畸形形状下的内存暴涨。([PR #20670](https://github.com/ollama/ollama/pull/20670)) |
| **CUDA** | Gated-delta 尾部 | 修复了 CUDA gated-delta 尾部及 GGUF 数组类型在异常或畸形输入下的处理。([PR #20670](https://github.com/ollama/ollama/pull/20670)) |
| **MLX** | 推测验证 panic 安全性 | 推测验证和 DFlash 清理中剩余的四处 panic 展开窗口现已保留原始 panic 而非被二次清理 panic 覆盖。([PR #20625](https://github.com/ollama/ollama/pull/20625)) |
| **HTTP/Cloud Proxy** | 响应头清理 | 上游的 `Content-Range` 和 `Content-Length` 头现已在 502 错误写入 JSON 错误体之前被清除，防止畸形响应泄露。([PR #20660](https://github.com/ollama/ollama/pull/20660)) |

---

## 5. Stability & Regressions

### High Severity

| Issue | Description | Status | Fix PR |
|-------|-------------|--------|--------|
| **CUDA crash on Blackwell (RTX 5060 Laptop)** | Intermittent crash in `fattn-mma-f16.cuh` on `gemma4:12b` multimodal; `OLLAMA_FLASH_ATTENTION=0` does not reliably disable flash attention. | **OPEN** — 1 comment | — |
| **CUDA illegal memory access on DGX Spark** | `nemotron-3-nano:4b` produces HTTP 500 / Xid 31 after initial success on DGX Spark; causal layer unknown. | **OPEN** — 3 comments | — |
| **Qwen3.8:27b-mlx regression on Apple Silicon** | Model broke on 24 GB M5 Pro and M2 Air MacBooks after a recent update; no specific error details yet. | **OPEN** — 2 comments | — |

### 稳定性与回归问题

### 高严重性

| 问题 | 描述 | 状态 | 修复 PR |
|-------|-------------|--------|--------|
| **Blackwell (RTX 5060 Laptop) 上的 CUDA 崩溃** | `gemma4:12b` 多模态模型在 `fattn-mma-f16.cuh` 中偶发崩溃；`OLLAMA_FLASH_ATTENTION=0` 无法可靠禁用 flash attention。 | **OPEN** — 1 条评论 | — |
| **DGX Spark 上的 CUDA 非法内存访问** | `nemotron-3-nano:4b` 在 DGX Spark 上初次成功运行后返回 HTTP 500 / Xid 31；因果层未知。 | **OPEN** — 3 条评论 | — |
| **Apple Silicon 上 Qwen3.8:27b-mlx 回归问题** | 近期更新后该模型在 24 GB M5 Pro 和 M2 Air MacBooks 上无法运行；尚无具体错误信息。 | **OPEN** — 2 条评论 | — |

### Medium Severity

| Issue | Description | Status | Fix PR |
|-------|-------------|--------|--------|
| **Windows autostart CWE-428** | Unquoted path in autostart registry entry causes "How do you want to open this file?" dialog when user profile path contains spaces (e.g., `C:\Users\<surname> <Name>`). | **OPEN** — 2 comments | — |
| **Windows uninstaller infinite loop** | `unins000.exe` repeatedly issues `taskkill` + `timeout 5` hundreds of times due to duplicate `[UninstallRun]` entries lacking `RunOnceId`. | **OPEN** — 0 comments | **PR #20667** ([#20667](https://github.com/ollama/ollama/pull/20667)) |
| **VRAM usage mismatch (ROCm)** | `ollama ps` reports significantly lower VRAM than `rocm-smi` when running with an `mtp-accelerator` model. | **OPEN** — 10 comments | — |
| **Intel UHD Vulkan detection (Windows)** | Intel UHD Graphics iGPU not detected by Ollama's bundled `llama-server.exe` despite Windows Vulkan correctly identifying the device (NUC 12 / Core i5). | **CLOSED** — 7 comments | — |

### 中等严重性

| 问题 | 描述 | 状态 | 修复 PR |
|-------|-------------|--------|--------|
| **Windows 自动启动 CWE-428** | 自动启动注册表项中的路径未加引号，当用户配置文件路径包含空格时（例如 `C:\Users\<姓> <名>`）会弹出"如何打开此文件？"对话框。 | **OPEN** — 2 条评论 | — |
| **Windows 卸载程序无限循环** | `unins000.exe` 因缺少 `RunOnceId` 的重复 `[UninstallRun]` 条目而反复执行 `taskkill` + `timeout 5` 数百次。 | **OPEN** — 0 条评论 | **PR #20667** ([#20667](https://github.com/ollama/ollama/pull/20667)) |
| **VRAM 使用量不匹配（ROCm）** | 使用 `mtp-accelerator` 模型时，`ollama ps` 报告的 VRAM 显著低于 `rocm-smi` 显示的值。 | **OPEN** — 10 条评论 | — |
| **Intel UHD Vulkan 检测（Windows）** | Ollama 打包的 `llama-server.exe` 无法检测到 Intel UHD Graphics 集成显卡，尽管 Windows Vulkan 正确识别了该设备（NUC 12 / Core i5）。 | **CLOSED** — 7 条评论 | — |

### Low Severity / Already Resolved

| Issue | Description | Status |
|-------|-------------|--------|
| **Tool-call drops in message collation** | `collate()` silently dropped `ToolCalls` when merging consecutive assistant messages. | Fix PRs [#20672](https://github.com/ollama/ollama/pull/20672) & [#20643](https://github.com/ollama/ollama/pull/20643) |
| **Tool-call from unfinished thinking text** | A `<tool_call>` example inside Qwen3.5 thinking text was emitted as a structured call when a chunk boundary fell before `</think>

`. | Fix PR [#20673](https://github.com/ollama/ollama/pull/20673) |
| **Headless Linux signin browser launch** | `ollama signin` opened a text browser on headless Linux / SSH sessions. | Fix PR [#20662](https://github.com/ollama/ollama/pull/20662) |

### 低严重性 / 已修复

| 问题 | 描述 | 状态 |
|-------|-------------|--------|
| **消息归并中工具调用丢失** | `collate()` 在归并连续助手消息时静默丢弃了 `ToolCalls`。 | 修复 PR [#20672](https://github.com/ollama/ollama/pull/20672) 和 [#20643](https://github.com/ollama/ollama/pull/20643) |
| **未完成思考文本中的工具调用** | Qwen3.5 思考文本中嵌入的 `<tool_call>` 示例在分块边界恰好落在 `</think>` 之前时被作为结构化调用发出。 | 修复 PR [#20673](https://github.com/ollama/ollama/pull/20673) |
| **无头 Linux signin 时启动浏览器** | `ollama signin` 在无头 Linux / SSH 会话中打开了文本浏览器。 | 修复 PR [#20662](https://github.com/ollama/ollama/pull/20662) |

---

## 6. What This Means for Application Developers

1. **If you run Apple Silicon MLX workloads**: Pull the latest `ollama` binary — NemoChonk (Mistral 5) support is now in `main` and control-token tokenization has been fixed, which resolves a class of subtle parsing regressions with Qwen and Mistral models.

2. **If you use tool-calling with thinking-enabled models**: Coordinate your client to use the updated `ollama` version once PRs [#20673](https://github.com/ollama/ollama/pull/20673) and [#20672](https://github.com/ollama/ollama/pull/20672) land. Chunk-boundary-dependent parsing of tool calls is a correctness issue for multi-turn agents.

3. **If you run on Blackwell (RTX 5060 Laptop) or DGX Spark**: Be aware that `OLLAMA_FLASH_ATTENTION=0` is currently unreliable on these platforms; avoid flash attention until the CUDA kernel fix is released.

4. **If you target Windows**: The autostart CWE-428 issue affects any user with a space in their profile path; as a workaround, avoid installing Ollama under `%LOCALAPPDATA%` for now, or manually quote the registry entry.

5. **If you use `ollama create` with Modelfiles**: Non-finite parameter values (`NaN`, `±Inf`) are now rejected early with a clear error instead of a cryptic downstream JSON panic.

6. **If you are building long-context or large-payload workflows**: The 8 MB SSE scanner buffer means large tool-call responses and long-context completions will no longer silently abort on the server side.

## 6. 对应用开发者的影响

1. **如果你在 Apple Silicon 上运行 MLX 工作负载**：请拉取最新的 `ollama` 二进制文件——NemoChonk (Mistral 5) 支持现已进入 `main` 分支，控制令牌解析也已修复，这将解决 Qwen 和 Mistral 模型上的一类隐式解析回归问题。

2. **如果你在使用带思考能力的模型进行工具调用**：请在 PR [#20673](https://github.com/ollama/ollama/pull/20673) 和 [#20672](https://github.com/ollama/ollama/pull/20672) 合入后协调你的客户端使用更新后的 `ollama` 版本。依赖于分块边界的工具调用解析对于多轮代理而言是一个正确性问题。

3. **如果你在 Blackwell (RTX 5060 Laptop) 或 DGX Spark 上运行**：请注意当前 `OLLAMA_FLASH_ATTENTION=0` 在这些平台上不可靠；在 CUDA kernel 修复发布前请避免使用 flash attention。

4. **如果你面向 Windows 平台**：自动启动 CWE-428 问题影响所有配置文件路径中包含空格的用户；临时解决方案是暂不将 Ollama 安装到 `%LOCALAPPDATA%` 下，或手动修正注册表条目中的引号。

5. **如果你使用 `ollama create` 配合 Modelfile**：非有限参数值（`NaN`、`±Inf`）现在会在早期被拒绝并返回明确的错误提示，而非在下游引发晦涩的 JSON panic。

6. **如果你正在构建长上下文或大负载工作流**：8 MB 的 SSE 扫描器缓冲区意味着大型工具调用响应和长上下文补全不会再在服务端被静默中止。

---

That's the complete translation. Let me format it cleanly without any markdown fences around the whole thing, just pure content as requested.
</think>

# Ollama Digest — 2026-12-19

## 1. 今日要点

两个重要 PR 聚焦于 MLX 运行时的健壮性：消息文本中拼写出的控制令牌现在会被正确地标记为纯文本而非被误解析；推测验证期间发生的 panic 不再被静默吞掉，而是被正确保留。在安全方面，Windows 自动启动项中存在一处 CWE-428 未加引号路径漏洞，同时有 PR 修复了 Windows 卸载程序的无限循环回归问题。工具调用的解析正确性在思考块和消息归并两个环节都得到了协同修复。

---

## 2. 版本发布与破坏性变更

过去 24 小时内无新版本发布。

**API / 配置加固：**
- **`api`**：CLI 和 `ollama create` 阶段现已拒绝非有限浮点参数（`NaN`、`±Inf`），返回明确的错误提示而非下游 JSON panic。([PR #20664](https://github.com/ollama/ollama/pull/20664))

**文档更新：**
- **`docs`**：SSE 补全扫描器缓冲区从 512 KB 提升至 **8 MB**，解决了大响应或长工具调用负载超过原有限制时出现的边界情况中止问题。([PR #16244](https://github.com/ollama/ollama/pull/16244))
- **`docs`**：修正了 Web 搜索的 JavaScript 示例，改用 request 对象而非纯字符串，并补充了不支持的 Anthropic 流事件说明。([PR #16374](https://github.com/ollama/ollama/pull/16374))
- **`docs`**：OpenAPI 规范现已覆盖其余 10 条服务端路由（`GET /`、`/api/status`、`/api/me`、`/api/signout`、`/DELETE /api/user/keys/{encodedKey}` 等）。([PR #19999](https://github.com/ollama/ollama/pull/19999))

---

## 3. 新模型与硬件支持

**NemoChonk (Mistral 5) — 生产就绪**
- **PR #20649**（已合并）将 Mistral 的 NemoChonk 模型（Nano 95B-A7B、Flash 422B-A24B）引入 MLX 运行器，配备混合 Gated DeltaProduct 线性注意力机制，并通过 DSA 索引器实现稀疏 MQA。支持从 Mistral 原生检查点布局（`params.json` / `tekken.json` / `consolidated-*.safetensors`）导入量化 trunk。([PR #20649](https://github.com/ollama/ollama/pull/20649))

**社区与云端：**
- 功能请求已开启，拟将 **Cloudflare Clef 2**（Apache 2.0 决策模型）加入 Ollama Cloud。([Issue #20600](https://github.com/ollama/ollama/issues/20600))

**MLX 运行器改进：**
- 消息中作为纯文本出现的控制令牌（`[INST]`、`</s>`、`[THINK]` 等）现已被正确地标记为内容，与 `mistral-common` 行为保持一致。([PR #20661](https://github.com/ollama/ollama/pull/20661))
- 评审后续跟进明确了 NemoChonk 的稀疏注意力路由和 gated-delta 尾部处理逻辑。([PR #20663](https://github.com/ollama/ollama/pull/20663))

**推测解码（MLX）：**
- 草稿块现已在单一验证轮次之后生成，下一轮在确认接受计数后采纳该提案。([PR #20590](https://github.com/ollama/ollama/pull/20590))

---

## 4. 性能与优化

| 领域 | 变更 | 详情 |
|------|--------|--------|
| **CUDA** | 部分 FP8 块处理 | 带部分边缘块的 Block-FP8 权重现在将每个块的 scale 重复应用到权重的精确形状上，而非填充至完整的 128×128 块，避免了畸形形状下的内存暴涨。([PR #20670](https://github.com/ollama/ollama/pull/20670)) |
| **CUDA** | Gated-delta 尾部 | 修复了 CUDA gated-delta 尾部及 GGUF 数组类型在异常或畸形输入下的处理。([PR #20670](https://github.com/ollama/ollama/pull/20670)) |
| **MLX** | 推测验证 panic 安全性 | 推测验证和 DFlash 清理中剩余的四处 panic 展开窗口现已保留原始 panic 而非被二次清理 panic 覆盖。([PR #20625](https://github.com/ollama/ollama/pull/20625)) |
| **HTTP/Cloud Proxy** | 响应头清理 | 上游的 `Content-Range` 和 `Content-Length` 头现已在 502 错误写入 JSON 错误体之前被清除，防止畸形响应泄露。([PR #20660](https://github.com/ollama/ollama/pull/20660)) |

---

## 5. 稳定性与回归问题

### 高严重性

| 问题 | 描述 | 状态 | 修复 PR |
|-------|-------------|--------|--------|
| **Blackwell (RTX 5060 Laptop) 上的 CUDA 崩溃** | `gemma4:12b` 多模态模型在 `fattn-mma-f16.cuh` 中偶发崩溃；`OLLAMA_FLASH_ATTENTION=0` 无法可靠禁用 flash attention。 | **OPEN** — 1 条评论 | — |
| **DGX Spark 上的 CUDA 非法内存访问** | `nemotron-3-nano:4b` 在 DGX Spark 上初次成功运行后返回 HTTP 500 / Xid 31；因果层未知。 | **OPEN** — 3 条评论 | — |
| **Apple Silicon 上 Qwen3.8:27b-mlx 回归问题** | 近期更新后该模型在 24 GB M5 Pro 和 M2 Air MacBooks 上无法运行；尚无具体错误信息。 | **OPEN** — 2 条评论 | — |

### 中等严重性

| 问题 | 描述 | 状态 | 修复 PR |
|-------|-------------|--------|--------|
| **Windows 自动启动 CWE-428** | 自动启动注册表项中的路径未加引号，当用户配置文件路径包含空格时（例如 `C:\Users\<姓> <名>`）会弹出"如何打开此文件？"对话框。 | **OPEN** — 2 条评论 | — |
| **Windows 卸载程序无限循环** | `unins000.exe` 因缺少 `RunOnceId` 的重复 `[UninstallRun]` 条目而反复执行 `taskkill` + `timeout 5` 数百次。 | **OPEN** — 0 条评论 | **PR #20667** ([#20667](https://github.com/ollama/ollama/pull/20667)) |
| **VRAM 使用量不匹配（ROCm）** | 使用 `mtp-accelerator` 模型时，`ollama ps` 报告的 VRAM 显著低于 `rocm-smi` 显示的值。 | **OPEN** — 10 条评论 | — |
| **Intel UHD Vulkan 检测（Windows）** | Ollama 打包的 `llama-server.exe` 无法检测到 Intel UHD Graphics 集成显卡，尽管 Windows Vulkan 正确识别了该设备（NUC 12 / Core i5）。 | **CLOSED** — 7 条评论 | — |

### 低严重性 / 已修复

| 问题 | 描述 | 状态 |
|-------|-------------|--------|
| **消息归并中工具调用丢失** | `collate()` 在归并连续助手消息时静默丢弃了 `ToolCalls`。 | 修复 PR [#20672](https://github.com/ollama/ollama/pull/20672) 和 [#20643](https://github.com/ollama/ollama/pull/20643) |
| **未完成思考文本中的工具调用** | Qwen3.5 思考文本中嵌入的 `<tool_call>` 示例在分块边界恰好落在 `</think>` 之前时被作为结构化调用发出。 | 修复 PR [#20673](https://github.com/ollama/ollama/pull/20673) |
| **无头 Linux signin 时启动浏览器** | `ollama signin` 在无头 Linux / SSH 会话中打开了文本浏览器。 | 修复 PR [#20662](https://github.com/ollama/ollama/pull/20662) |

---

## 6. 对应用开发者的影响

1. **如果你在 Apple Silicon 上运行 MLX 工作负载**：请拉取最新的 `ollama` 二进制文件——NemoChonk (Mistral 5) 支持现已进入 `main` 分支，控制令牌解析也已修复，这将解决 Qwen 和 Mistral 模型上的一类隐式解析回归问题。

2. **如果你在使用带思考能力的模型进行工具调用**：请在 PR [#20673](https://github.com/ollama/ollama/pull/20673) 和 [#20672](https://github.com/ollama/ollama/pull/20672) 合入后协调你的客户端使用更新后的 `ollama` 版本。依赖于分块边界的工具调用解析对于多轮代理而言是一个正确性问题。

3. **如果你在 Blackwell (RTX 5060 Laptop) 或 DGX Spark 上运行**：请注意当前 `OLLAMA_FLASH_ATTENTION=0` 在这些平台上不可靠；在 CUDA kernel 修复发布前请避免使用 flash attention。

4. **如果你面向 Windows 平台**：自动启动 CWE-428 问题影响所有配置文件路径中包含空格的用户；临时解决方案是暂不将 Ollama 安装到 `%LOCALAPPDATA%` 下，或手动修正注册表条目中的引号。

5. **如果你使用 `ollama create` 配合 Modelfile**：非有限参数值（`NaN`、`±Inf`）现在会在早期被拒绝并返回明确的错误提示，而非在下游引发晦涩的 JSON panic。

6. **如果你正在构建长上下文或大负载工作流**：8 MB 的 SSE 扫描器缓冲区意味着大型工具调用响应和长上下文补全不会再在服务端被静默中止。

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. Let me translate it carefully, following all the rules provided.

Let me go through it section by section:

1. The title/header
2. Section 1: Today's Highlights
3. Section 2: Releases & Breaking Changes
4. Section 3: New Model & Hardware Support
5. Section 4: Performance & Optimization
6. Section 5: Stability & Regressions
7. Section 6: What This Means for Application Developers
8. The footer/digest note

I need to:
- Use natural technical Chinese
- Preserve all formatting (tables, headings, lists, bold, etc.)
- Keep code, URLs, PR numbers, version tags, file paths, API names as-is
- Keep emojis
- Output ONLY the translation, no preamble, no markdown fences

Let me translate:
</think>


# LiteLLM 每日简报 — 2026-12-19

## 1. 今日要点

项目在过去 24 小时内发布了六个版本（v1.116.0-dev.1 至 v1.108.33 LTS），现已全部附带 cosign 镜像签名校验。在 issue 侧，一个严重漏洞（[#48398](https://github.com/BerriAI/litellm/issues/48398)）可能导致 OpenAI 兼容提供商返回的原始 `usage.cost` 值被直接信任为美元，造成高达 **100 万倍的费用超收**。在新功能方面，新的 **Emissary 自动路由策略** 正在评审中，有望实现按请求粒度的成本最优模型选择；同时 **MCP toolsets 现已可在 config.yaml 中声明**，为 GitOps / Terraform 用户提供了原生支持。

---

## 2. 版本发布与破坏性变更

| 版本 | 类型 | 说明 |
|---|---|---|
| [v1.116.0-dev.1](https://github.com/BerriAI/litellm/releases/tag/v1.116.0-dev.1) | dev | 开发快照 |
| [v1.115.0-rc.2](https://github.com/BerriAI/litellm/releases/tag/v1.115.0-rc.2) | rc | 候选发布版 |
| [v1.114.1](https://github.com/BerriAI/litellm/releases/tag/v1.114.1) | stable | — |
| [v1.113.7](https://github.com/BerriAI/litellm/releases/tag/v1.113.7) | stable | — |
| [v1.112.9](https://github.com/BerriAI/litellm/releases/tag/v1.112.9) | stable | — |
| [v1.108.33](https://github.com/BerriAI/litellm/releases/tag/v1.108.33) | **LTS** | 最新长期支持补丁；`ghcr.io/berriai/litellm:lts` 现指向此版本 |

**所有镜像均可通过 cosign 验证来源** — 拉取命令在所有版本标签下保持一致，使用 GitHub Actions OIDC 身份 `project-releaser`。运维团队应在每次拉取时验证容器来源。

**重要配置/行为变更：** PR [#59848](https://github.com/BerriAI/litellm/pull/59848) 从成本对账 UI 标签页中移除了 Azure 和 Vertex AI — 这两个提供商此前一直显示在界面上但需要手动配置文件条目才能使用，实际上无法通过仪表盘操作。本次调整为纯 UI 变更，实际计费逻辑不受影响。

**Terraform 破坏性变更说明：** PR [#59846](https://github.com/BerriAI/litellm/pull/59846) 改变了 Terraform 检测 `max_budget_in_team` 从未设置到设为 `0` 之间的转换逻辑 — 此前两者在存储时等效，导致 `terraform plan` 无法检测出差异。升级后请重新执行一次 plan。

---

## 3. 新模型与硬件支持

| 变更 | 详情 | PR / Issue |
|---|---|---|
| **GitHub Copilot Gemini token 上限** | 四款 Copilot Gemini 模型条目从 `200000` 上调至 `983040` 输入 token，与经审计后的 Copilot Gemini 模型目录保持一致。修复了路由、上下文窗口校验和截断逻辑。 | [#59852](https://github.com/BerriAI/litellm/pull/59852)，[#59847](https://github.com/BerriAI/litellm/pull/59847) |
| **Gemma 4 reasoning effort 映射** | 通过 Gemini API 调用 Gemma 4 时，`reasoning_effort` 参数此前走入了 thinking-budget 路径并收到 400 "Thinking budget is not supported." 错误。现已修复为映射至 thinking 级别。 | [#44820](https://github.com/BerriAI/litellm/pull/44820) |
| **Claude 订阅 OAuth 路由** | 新路由接受 Anthropic 订阅 OAuth Token，并在配置的订阅间自动进行账户故障转移。 | [#59626](https://github.com/BerriAI/litellm/pull/59626)（后被 [#59837](https://github.com/BerriAI/litellm/pull/59837) 取代） |
| **SAP / watsonx / Maritalk / Amazon Nova** | 已迁移至共享 provider 配置路径（提供商统一化第三阶段）。 | [#59792](https://github.com/BerriAI/litellm/pull/59792) |
| **Bedrock application inference profile thinking** | LiteLLM 现可查询 Bedrock 以识别推理 profile ARN 背后的模型，从而正确选择 thinking shape — 避免了仅支持 adaptive 模式模型（如 Haiku 5.5）上的 400 错误。 | [#59012](https://github.com/BerriAI/litellm/pull/59012) |

---

## 4. 性能与优化

| 领域 | 变更 | PR |
|---|---|---|
| **Router — Emissary 策略** | 新增 `routing_strategy: "emissary"` 自动策略：Emissary 的托管路由服务会按请求为管理员的模型组打分，选择其最有把握处理且成本最低的模型，并附带 reasoning-effort 评分。简单请求不再被计费到前沿模型。 | [#59839](https://github.com/BerriAI/litellm/pull/59839) |
| **Redis pipeline — count=None** | Redis 7+ 上以隐式 count 弹出时返回空值。现已修复为返回弹出的元素，并正确处理显式 count（包括零）。 | [#52612](https://github.com/BerriAI/litellm/pull/52612) |
| **Granian worker 韧性** | Granian worker 崩溃（OOM 或原生崩溃）此前会导致整个实例停止服务，现已改为在剩余 worker 继续服务请求的同时替换已崩溃的 worker。 | [#59634](https://github.com/BerriAI/litellm/pull/59634) |
| **MCP OAuth 超时处理** | OAuth 工具/列表路径此前使用硬编码 30s 超时，覆盖了服务端配置的超时值。现已改为尊重配置的超时时长。 | [#59534](https://github.com/BerriAI/litellm/pull/59534) |
| **Claude reasoning/text 交错顺序** | Claude 上的 `/v1/responses` 现保证 thinking 和 text 部分按原始顺序返回（每个部分一个 reasoning 项 + 一个 message），流式和非流式均已修复。重放时不再产生 400 错误。 | [#55789](https://github.com/BerriAI/litellm/pull/55789) |

---

## 5. 稳定性与回归问题

按对生产部署的预估影响程度排序：

### 🔴 严重（立即影响 — 部分问题已有修复 PR）

| # | 问题 | 严重程度 | 状态 | 修复 PR |
|---|---|---|---|---|
| [#48398](https://github.com/BerriAI/litellm/issues/48398) | **提供商返回的 `usage.cost` 被直接信任为美元而未做校验 → OpenAI 兼容提供商上出现 100 万倍费用超收** | **P1** | OPEN | — |
| [#26886](https://github.com/BerriAI/litellm/issues/26886) | **Prisma 重连失败** 导致查询引擎崩溃；代理 Pod 周期性不稳定 | **High** | OPEN | — |
| [#56850](https://github.com/BerriAI/litellm/issues/56850) | 通过 Bedrock Converse 适配器调用 `/v1/messages`，中间断连时按不含缓存命中的估算值计费 | **P2** | OPEN | — |
| [#57987](https://github.com/BerriAI/litellm/issues/57987) | 发往 Bedrock 的 `/v1/messages` 在客户端断连后继续生成（`ANTHROPIC_MESSAGES_MAX_DETACHED_STREAM_DRAINS=0` 无效） | **P2** | OPEN | — |
| [#49567](https://github.com/BerriAI/litellm/issues/49567) | Gemini 图像请求返回 200 OK 但**未写入任何 SpendLogs 行**（静默跳过） | **P1** | OPEN | — |

### 🟠 高（正确性 / 可观测性影响）

| # | 问题 | 严重程度 | 状态 | 修复 PR |
|---|---|---|---|---|
| [#58292](https://github.com/BerriAI/litellm/issues/58292) | 用量页面卡在 12 月 8 日 — 费用已记录但未级联至 UI | **P1** | OPEN | — |
| [#47340](https://github.com/BerriAI/litellm/issues/47340) | 使用内存缓存（无 Redis）时 **TPM 上限从不重置**；窗口不滚动，仅在 `/key/update` 时重置 | **P1** | CLOSED | — |
| [#30081](https://github.com/BerriAI/litellm/issues/30081) | Deployment 自定义定价（`input_cost_per_token: 0`）在 model-cost-map 重新加载后被静默忽略 | **High** | OPEN | — |
| [#59849](https://github.com/BerriAI/litellm/issues/59849) | 回调过滤器拒绝（429 + Retry-After）在 `Router.allm_passthrough_route` 中丢失；转而返回了组名称 | — | **OPEN**（修复 PR [#59849](https://github.com/BerriAI/litellm/pull/59849)） | [#59849](https://github.com/BerriAI/litellm/pull/59849) |

### 🟡 中等（功能缺陷，有 workaround）

| # | 问题 | 概述 |
|---|---|---|
| [#37031](https://github.com/BerriAI/litellm/issues/37031) | MCP auto-execute（`require_approval: "never"`）劫持了来自 Claude Code 的客户端 `tool_use`，导致所有非 MCP 工具报 "Error executing tool" |
| [#46074](https://github.com/BerriAI/litellm/issues/46074) | `/v1/messages` 将强制的 `tool_choice` 原样转发给 Claude Opus/Sonnet 5.5（两者会拒绝），`/chat/completions` 则正确降级处理 |
| [#31950](https://github.com/BerriAI/litellm/issues/31950) | Presidio `output_parse_pii` 在 `message.content` 中恢复了 PII，但从未在 `message.tool_calls[].function.arguments` 中恢复 |
| [#47327](https://github.com/BerriAI/litellm/issues/47327) | `token_counter` 拒绝 `detail: "original"`（有效的 OpenAI 值）的图像；调用前上下文窗口检查记录 ERROR 并跳过 |
| [#53684](https://github.com/BerriAI/litellm/issues/53684) | Gemini/Vertex 工具映射遇到布尔值 JSON Schema 子模式时崩溃（`TypeError: argument of type 'bool' is not iterable`） |
| [#52548](https://github.com/BerriAI/litellm/issues/52548) | 优先级路由组在 `usage-based-routing-v2` 下忽略 deployment 的 `tpm` 上限，在 `rpm` 上限下提前失效 |
| [#45718](https://github.com/BerriAI/litellm/issues/45718) | `routing_strategy: "cost-based-routing"` 导致所有同步 Router 方法在只有一个健康 deployment 时也抛出 `RouterRateLimitError` |

---

## 6. 对应用开发者的影响

1. **验证容器拉取操作。** 每个版本现已携带由 GitHub Actions OIDC 身份锚定的 cosign 证明。请在拉取流水线中加入镜像校验步骤 — 详见各版本说明页的一键命令。

2. **如果您使用 OpenAI 兼容 BYOK 提供商，请审查费用追踪逻辑。** 漏洞 [#48398](https://github.com/BerriAI/litellm/issues/48398) 意味着通过泛用 OpenAI 兼容端点路由时，LiteLLM 可能将费用记录高出 100 万倍。请检查您的 SpendLogs 和 model-cost-map 条目。

3. **关注 Emissary 路由正式上线。** 它可以通过自动将"简单"请求路由至更便宜的模型来显著降低账单成本，并附带可解释的 reasoning。建议先在预发环境观察其行为 — 它改变了 `routing_strategy` 选择的具体语义。

4. **MCP toolsets 现已成为一等公民。** 如果您通过 Terraform 或 GitOps 部署 LiteLLM，现在可以在 `config.yaml` 中直接声明 toolsets，无需再通过 API 逐环境手动配置。这是从配置流水线中消除一个手动步骤的关键改进。（[#59805](https://github.com/BerriAI/litellm/pull/59805)）

5. **使用 GitHub Copilot Gemini 模型的开发者：升级或打补丁。** 这四款模型的 token 上限此前是错误的（`200000` 而非 `983040`），意味着在这些模型上超出上下文长度的请求被静默截断或拒绝。请拉取最新的 cost-map 更新。（[#59852](https://github.com/BerriAI/litellm/pull/59852)）

6. **如果您在 LiteLLM 后面使用 Claude Code 或 Roo Code 且启用了 MCP 工具：** MCP auto-execute 与客户端工具定义之间的交互目前存在问题（[#37031](https://github.com/BerriAI/litellm/issues/37031)）。在修复发布前，请避免在供智能 IDE 客户端使用的 deployment 上对 MCP 工具引用设置 `require_approval: "never"`。

7. **1.108.x LTS 用户：** 回填 [#53422](https://github.com/BerriAI/litellm/pull/53422) 修复了 Gemini 适配器的一个日志回归问题，该问题会压制 spend 记录行 — 如您处于 LTS 轨道且使用 Vertex AI / Google Generative AI，请应用此补丁。

---

*本简报数据源为 BerriAI/litellm GitHub 数据 — 2026-12-19。所有关联的 issues 和 PR 均来自 `BerriAI/litellm` 仓库。*

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

<think>The user wants me to translate an English technical report/digest about Unsloth AI into Simplified Chinese. I need to follow specific rules:

1. Output ONLY the translation - no preamble, no explanation, no markdown fences around the whole output
2. Preserve the Markdown structure exactly: headings, tables, lists, blockquotes, bold/italic, horizontal rules, emoji
3. Keep URLs, link targets, code spans, code blocks, numbers and dates verbatim
4. Keep project names, repository slugs, usernames, version tags, file paths and API/config identifiers in their original form
5. Issue/PR references like #12345 and their link text stay as-is
6. Use natural technical Chinese, the register of a Chinese developer newsletter

Let me translate this carefully:

Title: Unsloth Digest — 2026-12-19

The date should stay as-is.

Let me go through section by section:

## Today's Highlights

Key observations become "主要观察" or keep as is. Let me think about the tone - this is a technical digest/newsletter for developers.

"Key observations" -> "关键观察"

"Unsloth released **v0.1.937-beta** with a major Connect Apps feature bridging 26 integrations (GitHub, Notion, Linear, Google Workspace, Telegram, Xcode, etc.) alongside 11 seasonal themes. The release also ships **100+ bug fixes** spanning training, UI, UX, reload, and inference subsystems, plus performance work on the inference path."

Translation: Unsloth 发布了 **v0.1.937-beta**，带来了 Connect Apps 重磅功能，桥接 26 个集成（GitHub、Notion、Linear、Google Workspace、Telegram、Xcode 等），并附带 11 款节日主题。本次更新还包含 100+ 错误修复，涵盖训练、UI、UX、重新加载和推理子系统，同时对推理路径进行了性能优化。
 
I'll focus on the emerging user-reported issues, translating the technical context precisely. The key challenges involve memory management on AMD's unified-memory APUs, specifically Strix Halo platform. Multiple silent numerical corruption bugs in computational kernels like SwiGLU/GEGLU have been resolved. These kernel issues relate to non-contiguous tensor handling, output validation in `fast_gemv` and `dequantize_nf4` operations, and INT4 quantization weight caching mechanisms.

AMD hardware shows significant expert distribution challenges, particularly on Windows Vulkan backend. Potential performance bottlenecks exist with expert model placements, potentially requiring RAM-locking to maintain throughput. 

The latest release introduces Connect Apps feature, bridging 26 integrations including GitHub, Notion, and Linear, with @mention skills in chat functionality. It offers 11 Christmas/Winter themes and resolves over 100 bug fixes across training, UI/UX, reload, and inference components.

No API or configuration schema changes are reported in this update. Backend switching mechanisms now cache llama.cpp builds locally, preventing redundant re-downloads when transitioning between computational backends like Vulkan and CPU configurations.

Recent model additions include Mistral 5 Nano (7B active), representing a feature request fulfilled and positioned on the open-weights Pareto frontier. The Muse Glimmer 1.5 draft model is now available, automatically leveraging its DFlash drafter on CUDA-capable hardware for improved inference performance.

Additional model support encompasses NemoChonk-Nano-95B-A7B, a mixture-of-experts model with multi-token prediction re-enabled in Auto mode. Hardware support expands to AMD Strix Halo (gfx1151 / RX 8060S), with improvements in BIOS carve-out detection on Vulkan and fit badge memory management for unified-memory accelerated processing units.

Feature requests highlight the Strata engine integration proposal, gathering significant community interest with 9 comments and 18 upvotes. This suggests a potential alternative native streaming and backend integration approach for mixture-of-experts models beyond existing llama.cpp/vLLM/SGL solutions.

Performance optimizations include caching llama.cpp build configurations, enabling seamless backend switching without binary re-downloads. The Muse Glimmer DFlash drafter now intelligently selects hardware-appropriate configurations in Studio Auto mode, optimizing inference efficiency across CUDA-enabled systems.

KV sizing and cache management improvements address complex model deployment challenges, with corrected indexer cache and recurrent state allocation estimates. GGUF export capabilities now support oversized models by leveraging direct file exports, preventing out-of-memory scenarios during large model transitions.

Frontend build tooling sees a security and performance update with Vite 8.3.8, addressing potential file-read vulnerabilities in development environments while maintaining production build integrity.

Performance investigations reveal significant throughput variations on AMD GPU architectures, with expert distribution strategies potentially doubling inference speeds by strategic memory placement.

Critical infrastructure improvements target kernel validation and memory management across SwiGLU/GEGLU computational paths, addressing contiguity and memory overwrite risks in GPU-accelerated computations.

Emerging hardware compatibility challenges highlight ongoing refinement of GPU memory allocation strategies, particularly for advanced processing units requiring nuanced memory carve-out and resource reservation techniques.

System stability efforts focus on resolving attachment handling and model download mechanisms, with targeted patches addressing rendering and resource loading complexities across varied computational environments.

The Qwen4 reasoning model now intelligently manages effort settings, ensuring consistent behavior in vision-based interactions by respecting explicit effort configuration.

Hardware-level performance challenges persist, particularly around memory and inference optimizations for specialized processing units like the R9700 GPU and Metal-based Inkling 2 platform.

The Connect Apps API introduces a sophisticated integration mechanism, enabling seamless interaction across 26 major platforms through an intuitive @mention skill dispatch system.

Computational kernel integrity requires immediate attention. Developers leveraging custom training pipelines or serving quantized models must upgrade to the latest version to prevent potential weight corruption risks on non-contiguous tensor configurations.

AMD unified-memory architectures demand careful expert distribution monitoring, with strategic RAM-locking potentially delivering substantial performance gains.

Backend switching efficiency has been dramatically improved. Continuous integration workflows can now seamlessly transition between Vulkan, CPU, and CUDA computational environments without network download overhead.

Mistral 5 Nano support introduces exciting low-latency deployment possibilities, positioning this 7B active-parameter model as a compelling open-weights solution for performance-critical applications.

Frontend infrastructure sees a critical security update, with Vite upgraded to version 8.3.8 to address a potential dev-server file-read vulnerability.
</think>


# Unsloth Digest — 2026-12-19

## 今日要点

Unsloth 发布了 **v0.1.937-beta**，带来了 Connect Apps 重磅功能，桥接 26 个集成（GitHub、Notion、Linear、Google Workspace、Telegram、Xcode 等），并附带 11 款节日主题。本次更新还包含 100+ 错误修复，涵盖训练、UI、UX、重新加载和推理子系统，同时对推理路径进行了性能优化。在 Issue 侧，AMD 用户持续反馈统一内存 APU（Strix Halo）上的内存管理问题；此外，SwiGLU/GEGLU 内核和 INT4 内核中的多个静默数值损坏 bug 已通过修复关闭。

---

## 版本发布与变更

| 版本 | 变更内容 |
|------|---------|
| **v0.1.937-beta** | Connect Apps（26 个集成）、聊天中 @mention 技能、11 款圣诞/冬季主题、100+ bug 修复（训练/UI/UX/重新加载/推理）、推理加速 |

**迁移注意事项：**
- 未见 API 或配置 schema 变更。
- 后端切换（如 Vulkan ↔ CPU）现在会在本地缓存 llama.cpp 构建产物，避免重复下载——见 [PR #23031](https://github.com/unslothai/unsloth/pull/23031)。

---

## 新增模型与硬件支持

| 模型 / 硬件 | 类型 | 说明 |
|------------|------|------|
| **Mistral 5 Nano**（7B 激活参数） | 功能请求 → 已关闭 | 预览支持已落地；根据 Artificial Analysis 处于开源权重帕累托前沿 |
| **Muse Glimmer 1.5**（`unsloth/Muse-Glimmer-1.5-30B-GGUF`） | Draft 模型 | Auto 模式现已在 CUDA 硬件上启用其 DFlash draft 器——见 [PR #24487](https://github.com/unslothai/unsloth/pull/24487) |
| **NemoChonk-Nano-95B-A7B** | MoE 模型 | MTP 在固定版 llama.cpp 构建上重新在 Auto 中启用——见 [PR #24482](https://github.com/unslothai/unsloth/pull/24482) |
| **AMD Strix Halo**（gfx1151 / RX 8060S） | 硬件 | 修复 Vulkan 上的 BIOS 内存 carve-out 检测；fit 徽章现为统一内存 APU 预留 OS 头留空间——见 [PR #24479](https://github.com/unslothai/unsloth/pull/24479) 和 [PR #23727](https://github.com/unslothai/unsloth/pull/23727) |
| **Apple Metal**（Inkling 2） | 推理后端 | 回归问题：自 llama.cpp b12966 起 decode attention 回退到 CPU（慢 2×–5×）——见 [Issue #24213](https://github.com/unslothai/unsloth/issues/24213) |

**功能请求：**
- **Strata 引擎集成**（[Issue #16626](https://github.com/unslothai/unsloth/issues/16626)）——9 条评论，18 个 👍 — 提议为 MoE 流式推理/AMD 后端提供可选的原生 Strata 集成，作为 llama.cpp/vLLM/SGL 的替代方案。

---

## 性能与优化

### 已合并 / 已关闭
| 优化项 | 领域 | 详情 |
|--------|------|------|
| **llama.cpp 构建缓存** | 后端切换 | [PR #23031](https://github.com/unslothai/unsloth/pull/23031) — 切换计算后端不再重新下载预编译二进制 |
| **Muse Glimmer DFlash draft 器** | Auto 模式 | [PR #24487](https://github.com/unslothai/unsloth/pull/24487) — Studio Auto 现已在 CUDA 上为 Muse Glimmer 1.5 选择 DFlash draft 器（当条件满足时） |
| **NemoChonk 缓存定价修正** | KV 大小 | [PR #24489](https://github.com/unslothai/unsloth/pull/24489) — 修正 indexer 缓存、循环状态和 MTP sidecar KV 分配估算 |
| **超大模型 GGUF 导出** | 内存 | [PR #24471](https://github.com/unslothai/unsloth/pull/24471) — 从模型文件而非卸载权重导出，避免 16 位 checkpoint 超出显存时的 OOM |
| **Vite 8.3.8** | 前端构建 | [PR #24488](https://github.com/unslothai/unsloth/pull/24488) — 修补 dev server 中的文件读取漏洞（≤8.3.6）；生产打包不受影响 |

### 进行中 / 未解决
- **Qwen4-35B-A3B on AMD RX 7900 GRE**：Expert 溢出到 CPU（约 13–34 tok/s）；锁定到 RAM 后约 79 tok/s——见 [Issue #24172](https://github.com/unslothai/unsloth/issues/24172)。
- **Qwen3.8 27B + llama.cpp**：显著性能退化；与 [ggml-org/llama.cpp#33883](https://github.com/ggml-org/llama.cpp/issues/33883) 关联——见 [Issue #21835](https://github.com/unslothai/unsloth/issues/21835)。
- **Inkling 2 on Metal**：自 b12966 起 decode attention 回退到 CPU（慢 2×–5×）——见 [Issue #24213](https://github.com/unslothai/unsloth/issues/24213)。

---

## 稳定性与回归

### 关键（已修复）
| Bug | 严重程度 | 修复 |
|-----|----------|------|
| **SwiGLU / GEGLU 内核连续性损坏** | 🔴 关键 | [Issue #23696](https://github.com/unslothai/unsloth/issues/23696) — `swiglu_*` 和 `geglu_*` 内核在非连续视图上静默损坏数据；已关闭 |
| **`fast_gemv` / `dequantize_nf4` 输出验证缺失** | 🔴 关键 | [Issue #23697](https://github.com/unslothai/unsloth/issues/23697) — 缺少 `out.is_contiguous()` 检查导致 GPU 内存越界写入；已关闭 |
| **INT4 过期指针缓存** | 🔴 关键 | [Issue #23695](https://github.com/unslothai/unsloth/issues/23695) — `_launch_args`/`_fast_args` 缓存未监听 `scale`/`zero_point`/`g_idx` 变更，重新加载后提供过期权重；已关闭 |
| **AMD APU fit 徽章 OOM** | 🟠 高 | [PR #23727](https://github.com/unslothai/unsloth/pull/23727) — 统一内存 APU 上的 fit 徽章现预留 OS 头留空间；修复 [Issue #13947](https://github.com/unslothai/unsloth/issues/13947) |
| **Strix Halo `--fit` 将 iGPU 限制在空闲内存** | 🟠 高 | [PR #24479](https://github.com/unslothai/unsloth/pull/24479) — 尊重 BIOS carve-out，单一 `--fit-target`；修复 [Issue #24472](https://github.com/unslothai/unsloth/issues/24472) |
| **R9700 GPU 内存故障（lora_dropout > 0）** | 🟠 高 | [Issue #22051](https://github.com/unslothai/unsloth/issues/22051) — 影响 AMD R9700（gfx1201）；dropout 0 时正常；仍 open |

### 未解决
| Bug | 严重程度 | 临时方案 |
|-----|----------|---------|
| **自最新桌面版更新后图片/视频附件损坏**（[Issue #24233](https://github.com/unslothai/unsloth/issues/24233)） | 🟠 高 | 无 |
| **模型下载卡住**（[Issue #23474](https://github.com/unslothai/unsloth/issues/23474)） | 🟡 中 | 无 |
| **Qwen4 reasoning 在"Thinking Off"时仍显示**（[PR #24475](https://github.com/unslothai/unsloth/pull/24475)） | 🟡 中 | **已修复** — 现尊重 vision 聊天中的 Effort = Off |
| **Inkling 2 Metal CPU 回退**（[Issue #24213](https://github.com/unslothai/unsloth/issues/24213)） | 🟡 中 | 使用旧版 llama.cpp |
| **AMD R9700 上 LoRA dropout 崩溃**（[Issue #22051](https://github.com/unslothai/unsloth/issues/22051)） | 🟡 中 | 设置 `lora_dropout: 0` |

---

## 对应用开发者的意义

1. **新 Connect Apps API**：26 个应用集成层（GitHub、Notion、Linear、Google Workspace、Telegram、Xcode 等）现已登陆桌面/Studio UI。Agent 可通过 `@mention` 语法触发技能。如有自定义 MCP 工具，暴露为技能即可接入同一调度路径。

2. **数值内核正确性**：三个关键内核 bug（SwiGLU/GEGLU 连续性、`fast_gemv`/`dequantize_nf4` 输出验证、INT4 缓存过期）已修补。如运行自定义训练循环或服务量化模型，请确认使用 **v0.1.937-beta** 或更新版本，以避免非连续张量或权重重新加载后的静默权重损坏。

3. **AMD 统一内存仍需谨慎**：Strix Halo（gfx1151）及同类 APU 的 fit-badge 和 expert 放置问题仍然活跃。目标 Windows AMD Vulkan 时，请监控 expert 分布；将 expert 锁定到 RAM 可获得 2×–6× 吞吐量提升（据 [Issue #24172](https://github.com/unslothai/unsloth/issues/24172)）。

4. **后端切换现已零开销**：计算后端切换时的 llama.cpp 二进制重新下载已被消除（[PR #23031](https://github.com/unslothai/unsloth/pull/23031)）。在 Vulkan ↔ CPU ↔ CUDA 之间切换进行测试的 CI/CD 流水线可无网络开销运行。

5. **Mistral 5 Nano 已获支持**：预览支持已落地；将这款 7B 激活参数模型更新到模型路由逻辑中，作为对延迟敏感部署的强力开源权重候选。

6. **前端依赖已更新**：Vite 升级到 8.3.8（修补 dev-server 文件读取漏洞）。如使用 Studio 前端运行 `npm run dev`，请拉取最新版本——生产构建不受影响。

</details>

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*
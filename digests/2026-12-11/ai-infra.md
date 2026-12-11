# AI 基础设施日报 2026-12-11

> 生成时间: 2026-12-11 11:44 UTC | 覆盖项目: 6 个

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## 横向对比

<think>The user wants me to translate the entire technical report into Simplified Chinese. Let me translate it carefully, maintaining all formatting, technical terms, and structure.

Let me go through section by section:

1. Title and date
2. Section 1: Ecosystem Overview
3. Section 2: Activity Comparison (table)
4. Section 3: Model Support Race (table)
5. Section 4: Performance Frontier (4 subsections)
6. Section 5: Layer Positioning (ASCII diagram and text)
7. Section 6: Trend Signals (2 main sections with a table)

I need to:
- Use natural Chinese technical register
- Preserve all markdown structure exactly
- Keep URLs, numbers, code, identifiers as-is


- Keep project names and version tags in English
- Use appropriate Chinese technical terminology

Now I'm ready to produce the translation.
</think>


# AI 基础设施生态系统报告 — 2026-12-11

---

## 1. 生态系统概览

AI 推理基础设施层正在经历同步的碎片化与整合。三股力量正在并行重塑格局：(1) 硬件多样性已上升为头等工程约束——Intel XPU、AMD MI355X/gfx950、NVIDIA Blackwell、Apple Silicon MLX、Qualcomm NPU，甚至 Mesa Turnip Adreno 均作为已支持或进行中的目标出现在各项目中，这意味着"仅支持 CUDA"已不再是可行的设计假设；(2) 架构前沿正在向混合循环/SSM 模型（Qwen3-Next、DeepSeek V4.1/DSpark、Qwen4）迁移，这些模型打破了传统的 KV-cache 核算逻辑，要求新的 profiling、调度和 kernel 策略；(3) 服务引擎与网关之间的运维边界正在模糊——vLLM 的 GrpcLlm sidecar、SGLang 的会话感知 KV 缓存编排，以及 LiteLLM 的多组路由器，都体现了同一底层驱动力：将路由逻辑推向更接近推理引擎的位置。对于基础设施工程师而言，这意味着平台选型决策如今必须同时考量多后端 kernel 成熟度、KV 缓存模型兼容性以及生产级可观测性——而非仅仅关注单一 NVIDIA 配置下的吞吐量。

---

## 2. 活跃度对比

| 项目 | 公开 Issues | 公开 PRs（总计） | 24 小时内 Releases | 活跃 CI 追踪 | 显著趋势 |
|---|---|---|---|---|---|
| **vLLM** | ~1,200+ | ~500+ | 0（Rust 前端即将转为默认） | — | Kernel 加固；Rust 前端切换 |
| **SGLang** | ~70（展示 30 条） | ~500 | 0 | `/sglang-pr-babysit` workflow + coredump tracker（#26340） | Blackwell/AMD kernel 与 NVIDIA 保持对等 |
| **llama.cpp** | ~3,500+ | ~3,000+ | 7 个构建版本（b13171–b13145） | #17050 中 CI 不稳定 | 每周发版节奏；scheduler 重构；跨后端对等 |
| **Ollama** | ~1,100+ | ~700+ | 0 | — | MLX 优化；macOS 应用加固 |
| **LiteLLM** | ~1,000+ | ~400+ | v1.108.30（LTS），v1.114.0-rc.2 | — | 安全补丁；多 Provider 覆盖 |
| **Unsloth** | ~700+ | ~600+ | v0.1.932-beta | — | 跨厂商 Qwen4 优化；Studio 稳定性 |

**解读：** llama.cpp 在原始发布速度上领先（24 小时内 7 个构建版本），而 vLLM 和 SGLang 是 Blackwell 代际 kernel 工作的最高风险汇聚点。Ollama 和 Unsloth 占据本地/桌面 Runner 细分赛道，LiteLLM 则处于上游作为网关聚合层。六个项目均在活跃发布中，无一项目呈现停滞状态。

---

## 3. 模型支持竞赛

本周期最具影响力的新架构是 **Qwen4**（包含 `qwen4_exp` 架构及其 thinking 控制机制）、**DeepSeek V4.1 / DSpark**（混合 SSM + MoE）以及 **Inkling 2**（Cartesia）。

| 模型 / 架构 | vLLM | SGLang | llama.cpp | Ollama | LiteLLM | Unsloth |
|---|---|---|---|---|---|---|
| **Qwen4（qwen4_exp）** | 🔄 FP8 KV 支持，QSA 稀疏注意力回归问题已追踪 | 🔄 thinking kwargs，贪心非确定性 issue 待解决 | 🔄 FP8 KV（缓存属性），CUDA MTP 崩溃 | 🔄 Inkling 2 Small 已合并 | 🔄 upstream 映射 | 🔄 跨厂商优化已落地 |
| **Qwen3.8-Flash-Next（Qwen3-Next）** | ⚠️ QSA 非确定性（贪心 + 长 prompt） | ✅ Gluon QSA kernels，AMD 提速 1.4–2.75× | ✅ 过期 KV 修复，SWA masking | 🔄 `OLLAMA_KV_CACHE_TYPE` 在 MLX 上被忽略 | 🔄 provider 路由 | 🔄 长 prompt MoE 提速 |
| **DeepSeek V4.1 / DSpark** | — | 🔄 VPP Prefill（8 个 PR 在推进中） | ✅ Prompt 处理、SWA、过期 KV 修复 | — | — | — |
| **Inkling 2（Cartesia）** | 🔄 Inkling 2 on XPU（Arc Pro B60） | — | ✅ SYCL fusions 已合并 | ✅ Inkling 2 Small 已合并 | — | — |
| **PPLX-Decider v1.3** | — | ✅ Protocol-v4 配置，`<|fim_middle|>` 状态 | — | — | — | — |
| **MoE（通用）** | ✅ FlashInfer NVFP4 EP MoE on Blackwell | ✅ NVSwitch 组播用于 dp_attention | ✅ 融合 MoE kernels（Vulkan、CUDA MMVF） | — | — | ✅ Expert Parallel rank 一致性 |
| **Qualcomm NPU / XDNA** | — | — | — | — | — | ✅ HTP + AdrenoCL SDK 已编译 |
| **EXL3 量化** | — | — | — | — | — | 🔄 TabbyAPI ExLlamaV3 失败 |

**领先者评估：** vLLM 在 Blackwell NVFP4 EP MoE 上领先；SGLang 在 AMD Gluon kernel 对等和 NVSwitch collective 集成上领先；llama.cpp 在多后端广度（Metal、Vulkan、SYCL、CUDA、MXFP8 CPU）上领先；Ollama 在零配置本地部署（Apple Silicon）上领先。

---

## 4. 性能前沿

整个生态系统的优化工作围绕四个主题展开：

### KV 缓存架构

混合循环/SSM 浪潮正迫使每个项目重新思考 KV-cache 核算逻辑。vLLM 的 `VLLM_BATCH_INVARIANT=1` 旨在为 RL 训练提供位精确的对数概率；llama.cpp 将缓存查找/填充移入计算图内部以保证 MoE 调度一致性；Ollama 修复了 Qwen 混合架构下 4–8 倍的 VRAM 高估问题；SGLang 的会话感知 KV 缓存编排和 AOT 固定前缀缓存（KV-Cartridges）均旨在消除重复前缀模式的冗余重计算。共同主线：**KV 缓存不再是一个简单的 tensor——它是一种结构化的、模型相关的资源，必须经过 profiling、预算编制和智能复用。**

### 投机解码收敛

FlashInfer 的 Blackwell kernels 正在被接入 SGLang（NVSwitch 组播用于 dp_attention，EAGLE 簇 top-p 采样）和 llama.cpp（Draft context buffer 共享），同时 Unsloth 在所有后端改进了投机解码，Ollama 新增了 `ngram` draft 选项。推理引擎厂商正在将 FlashInfer 确立为 Blackwell kernel 库的事实标准，由此形成了一条值得关注的依赖链。

### 跨厂商 Kernel 对等

AMD MI355X（gfx950）是最受关注的非 NVIDIA 平台。SGLang 的 Gluon HIP kernels 针对滑动窗口 prefill、QSA 稀疏注意力和 VDN-H3 diffusion 均面向该芯片，提速 1.4–2.75×。Intel XPU 已从实验级晋升为 vLLM（一等支持，Inkling 2 支持，UE8M0 FP8 修复）和 SGLang（LoRA 修复，Arc Pro B60 支持）的一等公民。llama.cpp 的 SYCL Inkling 2 移植和 Vulkan 融合 MoE kernels 进一步扩展了非 CUDA 表面。

### 显存与批处理

Unsloth 的 Muon optimizer 备份机制、llama.cpp 的 scheduler 就地增长（消除 LoRA 适配器缓冲重建）、SGLang 的动态 Prefill 上下文并行（Dynamic Prefill Context Parallelism）以及 vLLM 的批不变模式（batch-invariant mode），均针对同一底层问题：**在动态负载形态下高效复用资源，同时不牺牲确定性或正确性。**

---

## 5. 分层定位

每个项目在技术栈中占据独特位置，且边界正在变得更加渗透：

```
┌─────────────────────────────────────────────────────┐
│  网关 / 路由层                                       │
│  LiteLLM（代理、多 provider 路由、费用日志）         │
│  vLLM GrpcLlm（无状态 sidecar）                     │
│  SGLang（原生路由器 + 会话感知 KV 缓存）            │
└─────────────────────────────────────────────────────┘
         ▲                                      ▲
         │                                      │
┌────────┴──────────────────────────────────────┴────┐
│  高性能服务引擎                                       │
│  vLLM（Rust 前端、FlashInfer、Blackwell NVFP4）     │
│  SGLang（dp_attention、NVSwitch、Gluon AMD）        │
└─────────────────────────────────────────────────────┘
         ▲                                      ▲
         │                                      │
┌────────┴──────────────────────────────────────┴────┐
│  本地 / 嵌入式运行时                                 │
│  llama.cpp（独立运行、所有后端、GGUF）               │
│  Ollama（零配置本地 runner、MLX 优先）              │
│  Unsloth（微调 + 推理、跨厂商）                     │
└─────────────────────────────────────────────────────┘
         ▲
         │
┌────────┴───────────────────────────────────────────┐
│  训练 / 微调层                                       │
│  Unsloth（Muon optimizer、fast_lora、RLHF）         │
│  vLLM（批不变模式用于 RL rollouts）                 │
└─────────────────────────────────────────────────────┘
```

**核心差异点：**

- **vLLM vs SGLang：** 两者均为生产级推理服务器，但 vLLM 正向 Rust 原生前端和 Blackwell FlashInfer 集成演进，SGLang 则专注于 dp_attention、动态调度和 AMD Gluon 对等。SGLang 的调度器更强势；vLLM 的后端更为模块化。
- **llama.cpp vs Ollama/Unsloth：** llama.cpp 是引擎；Ollama 和 Unsloth 是有态度的封装层，负责模型发现、UI 和零配置工作流。llama.cpp 的 scheduler 就地增长（#34398）和多后端 Vulkan/Metal/SYCL 支持使其成为两者的底层支柱。
- **LiteLLM 的独特定位：** 这是本集合中唯一作为多云、多 provider 网关运作的项目。其回归问题（orjson CVE、Cloud SQL SAN dot bug）会影响将在 LiteLLM 作为代理运行、底层接入 vLLM、SGLang 或 Ollama 的用户——意味着 LiteLLM 的 bug 可能掩盖或放大底层引擎的 bug。

---

## 6. 趋势信号

### 面向基础设施工程师

**1. 混合架构是新的复杂度面。** Qwen4、DeepSeek V4.1 和 Qwen3-Next 均以 MoE、循环/SSM 和稀疏注意力的混合方式运作，打破了传统的 KV-cache 预算逻辑。每个项目都在事后添加特殊处理 case。部署这些模型时，预期每模型 profiling 将成为强制性的运维步骤，而非一次性设置。

**2. FlashInfer 正在成为 Blackwell kernel 的事实标准。** vLLM 和 SGLang 均在将 FlashInfer 的 NVSwitch 优化 collective 和 NVFP4 量化接入其主推理路径。一次 FlashInfer 上游的回归 bug 现可同时影响两个主要服务引擎。请独立监控 flashinfer-ai/flashinfer 仓库。

**3. Rust 在推理栈中的采用正在加速。** vLLM 的 Rust 前端已接近默认状态，llama.cpp 的 scheduler 正在向 Rust 风格的 ownership 语义重构。SGLang 的 Rust gRPC 层正在启用新的 sidecar 模式。构建自定义推理基础设施的团队应将 Rust 语言能力视为近期必备。

**4. 多后端对等已不可或缺。** Intel XPU、AMD MI355X、NVIDIA Blackwell、Apple Silicon MLX、Qualcomm NPU 和 Mesa Turnip 均出现在各项目中，基础设施团队不能假设 CUDA 兼容性已足够。跨后端 CI 覆盖参差不齐——llama.cpp 领先，vLLM 和 SGLang 在 AMD 上追赶，Ollama 和 Unsloth 以 Apple 为先。

**5. 网关–引擎边界正在消融。** vLLM 的 GrpcLlm、SGLang 的原生路由器和 LiteLLM 的多组路由都在将此前位于独立网关层的逻辑移入服务引擎本身。对于应用开发者，这意味着服务引擎的选择如今携带着此前属于网关层的路由和策略含义。

### 面向应用与 Agent 开发者

| 信号 | 影响 |
|---|---|
| SGLang Qwen4 在 H200 上的非确定性（#56486） | 在贪心解码 bug 修复前，请勿将 `qwen4_exp` 用于缓存或确定性工作负载 |
| Ollama MLX KV 缓存量化被忽略（#19857） | 27B+ 大型 MoE 模型在 24 GB Mac 的 16K 上下文上会 OOM；请规划更小的上下文窗口 |
| LiteLLM orjson CVE 暴露（#57805） | 若运行 LiteLLM 代理，请立即审计 `orjson` 版本；lockfile 解析到的版本存在漏洞 |
| vLLM GPU 图像归一化默认值（#72871） | 若有自定义多模态预处理假设为 CPU 归一化，请在融合 GPU 路径上验证输入 |
| SGLang `/v1/messages` Bedrock 过度计费（#57987） | 使用断连客户端访问 Bedrock Claude 的应用会被按完整生成量计费，不论是否断连；建议强制设置 `max_tokens` 上限作为缓解措施 |
| llama.cpp MoE 磁盘回源缓存（#33248） | 支持在显存受限的单卡环境下运行大型 MoE 模型；适用于边缘部署场景 |

**底线：** 生态系统正快速迈向一个以 Blackwell FlashInfer kernels、混合循环/MoE 架构和跨厂商 kernel 对等为基线的生产推理时代。基础设施团队当前最关键的决策是：(a) 选择哪个服务引擎作为多 GPU 生产工作负载的标准底座；(b) 是采用 LiteLLM 作为网关层还是在原始引擎之上构建自定义路由；(c) 如何在容量规划中纳入新混合模型浪潮的 KV 缓存复杂度。

---

## 各项目详细报告

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

<think>The user wants me to translate an English technical report about vLLM into Simplified Chinese. Let me analyze the content:

1. This appears to be a changelog/release notes section
2. It mentions bug fixes with PR references
3. There's a section "What This Means for Application Developers" with 7 points
4. It contains URLs, code references, version numbers, etc.

I need to:
- Preserve all markdown structure (tables, lists, headings, etc.)
- Keep URLs, code, numbers, references as-is
- Use natural technical Chinese
- Not translate project names, slugs, API names, etc.
- Output only the translation, no preamble or fences

Let me translate section by section:

Table header: "Fixed [#66056]" etc.
- Multimodal profiling size mismatch → 多模态profiling尺寸不匹配
- Streamed Responses error swallowing → 流式响应错误吞没

Section 6: "What This Means for Application Developers"

Let me translate the numbered list:
1. Rust frontend is nearly default → Rust前端即将成为默认选项
   - "If you run `vllm serve`, expect the Rust frontend to flip on by default in an upcoming release. Validate your workloads against `VLLM_USE_RUST_FRONTEND=1` now — track blockers in [#68784](https://github.com/vllm-project/vllm/issues/68784)." → "运行 `vllm serve` 时，预计在即将发布的版本中 Rust 前端将默认启用。请现在就使用 `VLLM_USE_RUST_FRONTEND=1` 验证你的工作负载——追踪阻塞问题请访问 #68784。"

2. Batch-invariant inference is the RL path → 批次无关推理是强化学习路径
   - "`VLLM_BATCH_INVARIANT=1` is now the recommended mode for RL training rollouts where log-probabilities must match the trainer bit-for-bit. The FlashInfer backend (#73632) improves throughput on this path." → "`VLLM_BATCH_INVARIANT=1` 现在是强化学习训练rollout的推荐模式，其中对数概率必须与训练器逐比特匹配。FlashInfer后端 (#73632) 提高了该路径的吞吐量。"

3. Stateless sidecar pattern with GrpcLlm → 使用GrpcLlm的无状态sidecar模式
   - The combination of `--remote-generation-url` and `GrpcLlm` (#71356) creates a `vllm-rs` sidecar that sits in front of an external gateway. This approach is valuable for gateway-loopback deployments where vLLM's Rust frontend acts as a lightweight proxy layer.

4. Watch for the Qwen3.8-Flash-Next quirk → 注意Qwen3.8-Flash-Next的边缘情况
   - When using `Qwen/Qwen3.8-Flash-Next-FP8` with greedy decoding and extended prompts that activate QSA sparse attention (context exceeds `indexer_budget`), the outputs become non-deterministic. Follow #54521 for updates on resolution.

5. GPU-based image normalization is now enabled → 图像归一化已转移至GPU
   - The `mm_device_do_normalize` function operates on GPU by default across roughly 40 vision-capable model architectures (#72871). Custom preprocessing workflows that relied on CPU-side normalization need validation to ensure compatibility with the fused GPU implementation.

6. Intel XPU achieves full support status → Intel XPU现已成为一级目标
   - Inkling 2 integration on XPU (#71263) and the UE8M0 block-FP8 correction (#71145) position Intel GPUs as a practical inference option for production environments, standing alongside CUDA and ROCm capabilities.

7. Reproducible inference RFC under consideration → 可复现推理RFC讨论中
   - For applications requiring deterministic outputs, the RFC at #70917 proposes `SamplingParams(reproducible=True)` as a mechanism to control atomic split-k and in-switch reduction nondeterminism on a per-request basis, and feedback is welcomed.
</think>


## 6. 这对应用开发者意味着什么

1. **Rust 前端即将成为默认选项。** 运行 `vllm serve` 时，预计在即将发布的版本中 Rust 前端将默认启用。请现在就使用 `VLLM_USE_RUST_FRONTEND=1` 验证你的工作负载——追踪阻塞问题请访问 [#68784](https://github.com/vllm-project/vllm/issues/68784)。

2. **批次无关推理是 RL 路径。** `VLLM_BATCH_INVARIANT=1` 现在是 RL 训练 rollout 的推荐模式，其中对数概率必须与训练器逐比特匹配。FlashInfer 后端 (#73632) 提升了该路径的吞吐量。

3. **使用 GrpcLlm 的无状态 Sidecar 模式。** `--remote-generation-url` + `GrpcLlm` 组合 (#71356) 可在外部网关前部署一个 `vllm-rs` sidecar——适用于 gateway-loopback 部署场景，此时你希望让 vLLM 的 Rust 前端作为轻量代理。

4. **注意 Qwen3.8-Flash-Next 的边缘情况。** 如果你使用 `Qwen/Qwen3.8-Flash-Next-FP8` 配合贪心解码和长提示词，且触发了 QSA 稀疏注意力（上下文 > `indexer_budget`），输出具有非确定性。请关注 [#54521](https://github.com/vllm-project/vllm/issues/54521) 等待修复。

5. **图像归一化已迁移至 GPU。** `mm_device_do_normalize` 现已默认在 GPU 上执行，覆盖约 40 个视觉能力架构 (#72871)。如果你有依赖 CPU 端归一化的自定义预处理，请验证你的输入与融合后的 GPU 路径兼容。

6. **Intel XPU 现已是一级目标。** XPU 上的 Inkling 2 支持 (#71263) 和 UE8M0 block-FP8 修复 (#71145) 使 Intel GPU 成为生产级推理的可选目标，与 CUDA 和 ROCm 并列。

7. **可复现推理 RFC。** 如果你的用例需要确定性输出，请参与 [#70917](https://github.com/vllm-project/vllm/issues/70917) 中关于 `SamplingParams(reproducible=True)` 的讨论——RFC 提议了一种机制，可按请求抑制 atomic split-k 和 in-switch 归约的非确定性。

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

<think>The user wants me to translate an English technical report into Simplified Chinese. I need to follow the rules:

1. Output ONLY the translation. No preamble, no explanation, no markdown fences.
2. Preserve the Markdown structure exactly: headings, tables, lists, blockquotes, bold/italic, horizontal rules, emoji.
3. Keep URLs, link targets, code spans, code blocks, numbers and dates verbatim.
4. Keep project names, repository slugs, usernames, version tags, file paths and API/config identifiers in their original form.
5. Issue/PR references like #12345 and their link text stay as-is.
6. Use natural technical Chinese, the register of a Chinese developer newsletter — not a literal word-for-word rendering.

Let me translate this carefully, making it sound natural in Chinese technical writing while preserving all the technical content and structure.
</think>


# SGLang 技术周报 — 2026-12-11

## 今日要闻

SGLang 在 NVIDIA 和 AMD 后端的开发持续加速。在 NVIDIA 侧，两个新 PR 将 FlashInfer 针对 NVSwitch 优化的集合通信操作接入 dp_attention 和 EAGLE 投机解码链路，目标是 GB300/NVLink 拓扑上延迟敏感的解码路径。在 AMD MI355X 侧，一系列 PR（#56299、#56557、#56380）将滑动窗口注意力、QSA 稀疏注意力和 VDN-H3 扩散核迁移至 Gluon HIP 核生态，相比现有 Triton/AITER 实现可带来 1.4–2.75× 的性能提升。与此同时，Rust gRPC API 层新增了流式 KV cache 事件推送和 proto 版本声明功能，使生产环境的部署集成更加可靠。

## 版本发布与破坏性变更

过去 24 小时内无新版本发布。最近的稳定版本仍为 `0.5.x` 系列。本日无破坏性变更。

## 新模型与硬件支持

| 项目 | 详情 | 链接 |
|------|------|------|
| **PPLX-Decider v1.3** | 新增 protocol-v4 checkpoint 支持；支持 `perplexity-ai/pplx-decider-v1.3`，包含新的 decision/joint 配置格式和 `<|fim_middle|>` 状态终止符 | [#53432](https://github.com/sgl-project/sglang/pull/53432) |
| **Qwen4 thinking kwargs（部分）** | OpenAI API 层现已暴露 Qwen4 的 thinking 控件、control-token text 和工具调用错误链路；依赖于上游 PR #55675 和 #55676 | [#55683](https://github.com/sgl-project/sglang/pull/55683) |
| **Intel XPU LoRA** | 修复了 LoRA 微调表（csgmv 启动选项）和 `embed_tokens` LoRA 在 Arc Pro B60 上的问题；同步修复了 NGRAM kernel 对 XPU 的依赖 | [#57278](https://github.com/sgl-project/sglang/pull/57278) |
| **MUSA KV-cache** | 将 MUSA KV-cache 存储路由至 autograd 不透明的 `store_cache` 路径，消除 leaf-cache `requires_grad=True` 的故障模式 | [#50916](https://github.com/sgl-project/sglang/pull/50916) |
| **AMD gfx1250 AITER** | MI45x（gfx1250）AITER 引脚的手动验证路径；追踪 CDNA 与 gfx942/gfx950 引脚的分离情况 | [#47562](https://github.com/sgl-project/sglang/issues/47562) |

## 性能与优化

| PR | 类别 | 描述 | 预期效果 |
|----|------|------|----------|
| [#57274](https://github.com/sgl-project/sglang/pull/57274) | **NVIDIA / NVSwitch** | 将 FlashInfer opt-in 密集 all-gather（NVSwitch 多播）和 BF16 reduce-scatter 接入 `dp_attention.py`；依赖 flashinfer-ai/flashinfer#10747 | 降低 NVSwitch 互联多 GPU 节点上的解码延迟 |
| [#57275](https://github.com/sgl-project/sglang/pull/57275) | **NVIDIA / 投机解码** | 将 FlashInfer cluster top-p 采样接入 EAGLE 验证链（`topk=1`，`threshold_single/acc == 1.0`）；依赖 flashinfer-ai/flashinfer#10746 | 提升 EAGLE 接受率，减少浪费的验证步骤 |
| [#56299](https://github.com/sgl-project/sglang/pull/56299) | **AMD / MI355X** | gfx950 上的滑动窗口 prefill 层改用 FlyDSL extend kernel，替代 Gluon window kernel | gfx950 FP8 prefill **提速 1.4–1.6 倍** |
| [#56557](https://github.com/sgl-project/sglang/pull/56557) | **AMD / MI355X** | Qwen3.8-Flash-Next 的 QSA 稀疏注意力现运行在 gfx950 Gluon kernel 上 | 相比 in-tree Triton/AITER kernel，FP8 KV cache prefill 和 decode **提速 1.4–2.75 倍** |
| [#56380](https://github.com/sgl-project/sglang/pull/56380) | **AMD / ROCm** | VDN-H3 `vdn_delta_factors` 内核移植至 HIP，目标平台 gfx95x | 在 AMD GPU 上启用 VDN-H3 扩散模型 |
| [#55150](https://github.com/sgl-project/sglang/pull/55150) | **NVIDIA / Blackwell** | FlashInfer 融合 NVFP4 sentinel A2A 分发/收尾和 alt-stream FP4 量化重叠，用于 Expert-Parallel MoE decode | 减少 EP 通信和 NVLink 单侧 all-to-all 上的量化开销 |
| [#56644](https://github.com/sgl-project/sglang/pull/56644) | **NVIDIA / DSA（SM90）** | 按活跃 KPool 槽位约束 Hopper TileLang 稀疏注意力，避免在 mask tile 上浪费 CTA 工作 | 缩短短上下文解码场景下的 kernel 空闲周期 |
| [#57164](https://github.com/sgl-project/sglang/pull/57164) | **NVIDIA / DSA（SM90）** | SM90 BF16 NoPE attention 使用 128 线程和 1 个 KV stage（而非默认 256/2） | 提升 GLM-5.3-Flash TP8 大 prefill 场景下的 CTA 驻留率 |
| [#54633](https://github.com/sgl-project/sglang/pull/54633) | **FlashInfer Autotune** | 将 autotune 配置文件获取排除在 CUDA stream pool 之外，并允许 decode profile 回放 | 消除 autotune 期间的 stream pool 扰动；在低延迟 decode 工作负载（如 GB300 上 batch-1 DeepSeek-V4.1-Flash DSpark）上启用 profile 回放 |
| [#42163](https://github.com/sgl-project/sglang/pull/42163) | **分解式部署** | Mooncake 传输现按 bootstrap room 分片，避免单队列瓶颈 | 当 attention TP>1 导致所有 room 映射到同一传输队列时，提升吞吐量 |
| [#55916](https://github.com/sgl-project/sglang/pull/55916) | **跨平台** | 通过 platform hooks 统一 SRT profiling，移除 v1 profiler | 支持 out-of-tree 加速器，降低维护负担 |

**进行中的路线图：**
- **统一内存**（#49944）：单一 GPU 内存区域统一管理全注意力 KV、滑动窗口 KV、循环状态和请求状态——按工作负载动态适配容量。状态：积极开发中。
- **DeepSeek-V4.1 VPP Prefill**（#55816）：通过八个定向 PR 上游化 VPP（Virtual Prefill Parallelism）；基于先前的 VPP 提案和调度器工作。
- **AOT 固定前缀缓存 via KV-Cartridges**（#53151）：RadixAttention 增强，支持对重复前缀模式进行提前（ahead-of-time）KV-cartridge 预注册。
- **会话感知的 KV Cache 编排**（#45189）：拆分为三个可审查的 PR，分别涵盖调度器修复（#54179）、路由器集成和 HiCache。
- **在线代码更新**（#55337）：热更新运行中引擎的模型代码（无需冷启动）的路线图。当前 Qwen3-8B 冷启动约 60 秒，其中 39 秒为进程启动 + PyTorch 初始化。

## 稳定性与回退

| 严重性 | 问题 | 详情 | 修复 PR |
|--------|------|------|----------|
| **🔴 严重** | **Qwen4 greedy 非确定性**（#56486） | 在空闲 H200 上关闭投机解码时，重复 greedy 请求在所有八个测试 prompt 上产生不同输出。影响 `qwen4_exp` 架构。 | — |
| **🔴 严重** | **调度器在 `add_input_logprob_return_values` 中崩溃**（#57059） | 在繁忙的 chunked-prefill 批次中运行 echo+logprobs completion 时触发 `AssertionError`（`len(input_token_logprobs_val) != relevant_tokens_len`），Qwen3.5-4B。 | — |
| **🔴 严重** | **Qwen4VLProcessor 缺少 `_get_num_multimodal_tokens`**（#55490） | 每个带图片的请求都会触发 decode+retokenize 回退日志；多模态 token 计数未正确计算，导致每个多模态请求都有额外开销。 | — |
| **🟡 高** | **QSA 稀疏注意力在 A100 SM80 上崩溃**（#56968） | Qwen4-35B-A3B 在 A100 上：QSA 稀疏注意力落入 FlashAttention CuTe，触发 MLIR `crd2idx` 错误。 | — |
| **🟡 高** | **Mooncake HiCache 备份失败**（#48145） | Qwen3.8-Flash-Next-FP8 的 HiCache 备份失败。 | — |
| **🟡 高** | **音频输入静默丢失**（#55761） | 发送给无音频输入能力的多模态模型的音频部分被静默丢弃（HTTP 200，无音频特征）。对客户端无错误提示。 | — |
| **🟡 高** | **`fused_add_rmsnorm` BF16 输出发散**（#56201） | BF16 精度下输出在 512 token 边界前后发生变化。 | — |
| **🟡 高** | **qwen_vl `"<image>"` 字面量导致请求中止**（#43979） | 消息文本中包含字面量 `"<image>"` 触发 500 错误："Mismatch: More IMAGE tokens found than corresponding data provided." | — |
| **🟢 中** | **融合注意力前 NPU 事件长等待**（#10942） | 使用 Ascend NPU 图时，`FusedInferAttentionScore` 前出现长事件等待。 | — |
| **🟢 中** | **mxfp4 CUTLASS 预处理硬编码 SwiGLU**（#53571） | SM120 CUTLASS 预处理假设 GPT-OSS 逐对 w13 行并硬编码 SwiGLU 标量，可能破坏其他 MoE shape。 | — |
| **🔵 追踪中** | **CI：2 个broken，9 个flaky**（#17050） | `main` 分支定时 CI：2 个 broken 测试，9 个 flaky，911 个近期修复（自动更新于 2026-12-11 10:49 UTC）。 | — |
| **🔵 追踪中** | **AMD PR 测试失败**（#45847） | AMD CI 失败追踪，问题活跃中。 | — |

**CI 基础设施问题追踪：**
- CUDA coredump 收集正常运行（#26340）—— 432 个追踪事件，从 `pr-test.yml` 自动上传。
- `/sglang-pr-babysit` Claude Code 工作流（#42752）正在积极监控 PR 并追踪 flaky 测试。

## 应用开发者需要关注的事项

1. **在 Qwen4 上部署多模态功能的开发者：请验证你的部署。** `_get_num_multimodal_tokens` 回退（#55490）会为每个带图片的请求增加 per-request decode+retokenize 回退开销。在修复合入之前，请监控多模态流量的请求延迟。如果你发现 token 开销异常，这就是已知原因。

2. **如果你依赖贪婪解码的确定性，请注意。** 非确定性 bug（#56486）意味着在 H200 上相同顺序的贪婪请求可能返回不同输出。如果你的应用依赖确定性输出（例如用于缓存、测试或可复现性），目前建议暂缓使用 `qwen4_exp`，或查阅该 issue 获取临时解决方案。

3. **音频多模态用户：请确认你的音频是否被正确处理。** Issue #55761 意味着静默丢弃（HTTP 200）会掩盖音频特征缺失的问题。请通过检查响应 token 数量或多模态 token 分解来验证音频输入是否被识别和处理。

4. **在 AMD MI355X 上运行工作负载的同学：请评估新的 Gluon kernel。** PR #56299 和 #56557 针对 FP8 prefill 和 QSA 稀疏注意力工作负载。如果你在这类硬件上运行 Qwen3.8-Flash-Next 或类似架构，1.4–2.75× 的性能提升值得关注。请留意合入后是否有回退。

5. **对使用 attention DP 的生产 gRPC 部署，health service PR（#45249）很重要。** 目前 kubelet gRPC 探针只能到达一个 DP rank 的端口，另一个端口上 hang 的 rank 对编排器是不可见的。该 PR 新增了 per-rank health service，使编排器能够检测并从 hang rank 中恢复。

6. **Rust server 通过 gRPC 流式推送 KV cache（#54472）** 与正在构建 KV 感知路由器或索引器的同学相关——这些组件目前可能通过 ZMQ/msgpack 消费事件。此改动统一了传输层，简化了客户端集成。

7. **FlashInfer autotune 改进（#54633）** 解决了一个微妙的 CUDA stream-pool 扰动问题，该问题可能在 autotune 期间降低 decode 延迟。如果你在线上环境运行 autotune，或在 profiling 后观察到 decode 延迟不一致，这个修复应该有所帮助。

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to:

1. Translate all the text while keeping the Markdown structure
2. Keep all URLs, issue/PR references, code spans, numbers, dates as-is
3. Keep project names, repository slugs, usernames, version tags, file paths, and API/config identifiers untranslated
4. Use natural technical Chinese suitable for a Chinese developer newsletter

Let me go through the document section by section and translate it carefully.
</think>


# llama.cpp 每日简报 — 2026-12-11

---

## 1. 今日要点

llama.cpp 项目今日继续保持高节奏迭代，Vulkan 和 SYCL 后端持续修固，MoE 推理与 KV 缓存管理领域有深度优化落地。今日重点：调度器增长重构消除了 LoRA 适配器切换时的缓冲区重建开销；Metal 统一内存的冗余 blit 拷贝被消除，MoE offload 速度提升高达 2 倍；DeepSeek V4.1 提示处理路径再获优化，新增 DSpark 模型支持。同时多个正确性问题（Adreno 6xx Vulkan 整数点积、Metal granite-4.0 垃圾输出）正在积极追踪中。

---

## 2. 版本发布与破坏性变更

| 构建号 | 变更内容 | PR |
|---|---|---|
| **b13170** | **RPC 自定义算子修复**：服务端 `supports_op` 不再对基于客户端指针的算子参数做求值，避免后端误识别。 | [#34302](https://github.com/ggml-org/llama.cpp/pull/34302) |
| **b13146** | **MoE 缓存图内集成**：缓存查找与填充现在在计算图内执行，而非作为旁路通道，改善 MoE offload 调度一致性。 | [#33963](https://github.com/ggml-org/llama.cpp/pull/33963) |
| **b13145** | **DeepSeek V4.1 提示处理**：修复多 ubatch SWA 掩码问题，新增 DSpark 模型支持，修复 DSpark stale KV bug。 | [#33578](https://github.com/ggml-org/llama.cpp/pull/33578) |
| **b13144** | **DS V4 hc_pre/hc_post 算子 BF16 支持**：在 CPU 和 CUDA 上落地；CUDA 内核去掉 `_f32` 后缀以简化模板。 | [#34062](https://github.com/ggml-org/llama.cpp/pull/34062) |
| **b13171** | **Vulkan LIGHTNING_INDEXER**：共享内存大小计算精确化；为不支持 fp16 的设备添加 FLOAT16 回退路径。 | [#33937](https://github.com/ggml-org/llama.cpp/pull/33937) |
| **b13159** | **ggml-cpu RVV 点积**：RISC-V Vector 扩展现已加速 F16 和 F8_E4M3 点积运算。 | [#33440](https://github.com/ggml-org/llama.cpp/pull/33440) |
| — | **macOS x64 CI 移除**：release 工作流取消 Intel (x64) macOS 构建任务；arm64 为 macOS 唯一构建目标。 | [#34402](https://github.com/ggml-org/llama.cpp/pull/34402) |

---

## 3. 新模型与硬件支持

- **DeepSeek V4.1 / DSpark**：完整提示处理流水线支持，包括 SWA 掩码和 stale KV 修正。 ([#33578](https://github.com/ggml-org/llama.cpp/pull/33578))
- **Qwen4-35B-A3B (qwen4exp)**：FP8 KV 缓存支持已合并；KV 缓存 scale 从调用点参数改为缓存属性。 ([#33912](https://github.com/ggml-org/llama.cpp/pull/33912))
- **Bilge-9B-base**：144k BPE 词表的土耳其中英双语 Qwen3 架构模型预分词器已加入转换工具。 ([#34397](https://github.com/ggml-org/llama.cpp/pull/34397))
- **Inkling 2 (Cartesia)**：CUDA 融合算子（短卷积、depth mix、loop controller、L2 clip、situ）的 SYCL 移植版已合并。 ([#34401](https://github.com/ggml-org/llama.cpp/pull/34401))
- **Mamba-2 ReplaySSM**：CPU 和 CUDA 后端可选的重放机制，减少解码步骤中的全状态写回。通过 `--use-replayssm` 启用。 ([#33614](https://github.com/ggml-org/llama.cpp/pull/33614))
- **MXFP8 CPU**：x86、ARM 和通用回退加速内核已落地；Blackwell CUDA 原生支持排期中。 ([#26157](https://github.com/ggml-org/llama.cpp/pull/26157))
- **Turnip (Mesa) Adreno 6xx**：整数点积因结果错误被明确禁用；受影响的量化模型回退到浮点路径。 ([#33922](https://github.com/ggml-org/llama.cpp/pull/33922))

---

## 4. 性能与优化

| 领域 | 变更内容 | 影响 | PR |
|---|---|---|---|
| **Metal MoE offload** | 消除统一内存上冗余的 blit 拷贝 | MoE 专家权重传输**提速高达 2 倍**（如 106.3 GiB → gpt-oss-20b 128-token 运行后显著降低） | [#34165](https://github.com/ggml-org/llama.cpp/pull/34165) |
| **Inkling 2 词表填充** | 移除填充词表冗余的 logit 拷贝 | **节省约 390 MB–1.5 GB** 缓冲区（ub=512: 792→402 MiB；ub=2048: 3.1→1.5 GiB） | [#34150](https://github.com/ggml-org/llama.cpp/pull/34150) |
| **Draft 上下文内存** | Draft（MTP/DFlash/Eagle3）与 target 上下文共享计算缓冲区 | 单缓冲区大小按 max(graph₁, graph₂) 分配；消除重复分配 | [#34202](https://github.com/ggml-org/llama.cpp/pull/34202) |
| **调度器增长** | 调度器表在原地增长，而非在 max_nodes 增大时重建 | LoRA 适配器或后端采样器变更不再触发调度器销毁重建 | [#34398](https://github.com/ggml-org/llama.cpp/pull/34398) |
| **Vulkan 融合 MoE** | Gate+up（含 GLU）和 down+multi_add 核融合 | MoE token 生成时减少内核启动开销 | [#33745](https://github.com/ggml-org/llama.cpp/pull/33745) |
| **Vulkan LIGHTNING_INDEXER** | 精确共享内存大小计算；fp16 回退 | 正确性修复 + 为 fp16 能力有限的设备扩展兼容性 | [#33937](https://github.com/ggml-org/llama.cpp/pull/33937) |
| **CUDA F32 MoE 路由器** | 小 batch size 少行 F32 矩阵使用 MMVF | 针对每专家 1 行路由器；避免 Ampere+ 上瓦片低效问题 | [#34348](https://github.com/ggml-org/llama.cpp/pull/34348) |
| **MoE 磁盘回退主机缓存** | 通用缓存层级：GGUF → 主机 RAM → 设备 VRAM | 使大型 MoE 模型可在内存受限环境下运行 | [#33248](https://github.com/ggml-org/llama.cpp/pull/33248) |

---

## 5. 稳定性与回归问题

按影响面 / 用户影响程度排序：

| # | 严重程度 | 问题描述 | 状态 | 相关链接 |
|---|---|---|---|---|
| 1 | **高** | **Metal granite-4.0-1b**：提示 ≥24 token 时 GPU block 3 输出乱码（`@@@@`、`!!!!`）；CPU 回退正确。 | OPEN | [#33854](https://github.com/ggml-org/llama.cpp/issues/33854) |
| 2 | **高** | **CUDA 非法内存访问** on Qwen4-35B-A3B：(a) draft-mtp depth ≥2 触发 fault ([#33673](https://github.com/ggml-org/llama.cpp/issues/33673))，(b) 20K token prefill 开启 `-fa` 时 ([#33871](https://github.com/ggml-org/llama.cpp/issues/33871)) | OPEN | [#33673](https://github.com/ggml-org/llama.cpp/issues/33673), [#33871](https://github.com/ggml-org/llama.cpp/issues/33871) |
| 3 | **中** | **Vulkan i915 多 ubatch 损坏**：>20 s 待处理 GPU 工作积压时提示处理出错；根因与最初异步 / 非异步判断不同。 | OPEN | [#32370](https://github.com/ggml-org/llama.cpp/issues/32370) |
| 4 | **中** | **Vulkan IQ4_XS MUL_MAT_ID 在 gfx906 (Vega 20) 上输出减半**：整数点积路径问题；Q5_K 未受影响。 | CLOSED | [#34142](https://github.com/ggml-org/llama.cpp/issues/34142) |
| 5 | **中** | **Gemma 4 + mmproj + MTP**：HIP（AMD Radeon AI PRO R9700）启动时因 `GGML_ASSERT(ubatch->embd_state)` 中止。 | OPEN | [#30698](https://github.com/ggml-org/llama.cpp/issues/30698) |
| 6 | **中** | **RPC 解码图 prefetch**：`SUPPORTS_OP` prefetch 在解码图上被跳过 → 每个新提示长度约多出 30 次阻塞往返。 | OPEN | [#34266](https://github.com/ggml-org/llama.cpp/issues/34266) |
| 7 | **低** | **SYCL DeltaNet token 乱码**：Arc Pro B70 长提示输出乱码（Qwen3.6、Qwen3.8、Nemotron）。 | CLOSED | [#29183](https://github.com/ggml-org/llama.cpp/issues/29183) |
| 8 | **低** | **llama-imatrix CUDA 大小不一致**：Windows CUDA 13.5 上 Collect 操作报告大小不匹配（360448 vs 90112）。 | OPEN | [#34321](https://github.com/ggml-org/llama.cpp/issues/34321) |

**社区动态**：XDNA 后端功能请求 (#21725) 持续保持活跃，收获 43 条评论 / 42 个 👍 — 强烈表明 AMD XDNA NPU（如 Ryzen AI）是一个高需求的移植目标。

---

## 6. 对应用开发者的实际意义

1. **MoE 部署成本持续下降。** 共享 draft/target 缓冲区、图内 MoE 缓存填充、融合 Vulkan 内核的组合拳显著降低了 VRAM 占用和内核启动开销。如果你正在运行 Mixtral、DeepSeek-V2 或 Qwen4 MoE 系列模型，现在是重新 benchmark 当前 master 分支的好时机。

2. **Apple Silicon 上 Metal MoE 推理吞吐量翻番。** 统一内存 blit 消除是结构性修复而非临时 workaround —— 任何设置了 `--moe-cache-mib` 的 MoE 模型在 M1/M2/M3 Pro/Max/Ultra 上都将受益。

3. **Inkling 2 支持现已覆盖多后端。** 随着 SYCL 融合算子合并，Intel GPU（Arc、Data Center GPU Max）运行 Cartesia 架构可获得与 CUDA 更接近的性能表现。如果你手上有 Arc Pro B60/B70 硬件，多 ubatch 停顿问题（#31510）仍在追踪中，需要留意。

4. **macOS x64 支持即将退出主流舞台。** 如果你在 Intel Mac 上进行分发或测试，请注意 release 二进制包将只提供 arm64 版本。自构建仍可进行，但不再纳入 CI 覆盖范围。

5. **Qwen4-35B-A3B KV 缓存回归路径需关注。** 高 draft-mtp depth 和长 prefill 场景下的 CUDA 非法内存访问问题（#33673、#33871）表明 qwen4exp 图构建器存在边界情况正在排查。在修复落地前，使用该模型时请避免 `--mtp`，或通过调低 `--ubatch` 值作为临时缓解。

6. **调度器变更使动态 LoRA 切换无需重建上下文。** 原地调度器增长（#34398）意味着会话中途切换 LoRA 适配器或调整后端采样器数量不再触发上下文计算图的销毁与重建 —— 对需要在不同任务模式间动态切换的 agentic 流水线是实打实的体验提升。

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

<think>The user wants me to translate the entire technical digest from English into Simplified Chinese. I need to:

1. Translate all headings, body text, and list items
2. Preserve all Markdown structure exactly
3. Keep all URLs, numbers, code references, issue/PR numbers, and technical identifiers as-is
4. Use natural technical Chinese register
5. Output ONLY the translation - no preamble, no explanation, no markdown fences

Let me go through section by section:

Title: "Ollama Digest — 2026-12-11" → "Ollama 动态 — 2026-12-11"

Section 1: "Today's Highlights" → "今日要点"
- Translate the paragraph about MLX optimizations, memory management, etc.

Section 2: "Releases & Breaking Changes" → "版本发布与破坏性变更"
- Table headers and content

Section 3: "New Model & Hardware Support" → "新增模型与硬件支持"
- Feature names, descriptions, statuses, links

Section 4: "Performance & Optimization" → "性能与优化"
- Subsections and table content

Section 5: "Stability & Regressions" → "稳定性与回归问题"
- Bug table with severity indicators

Section 6: "What This Means for Application Developers" → "对应用开发者的意义"
- Takeaway table

Rules section stays at the end.

Let me translate carefully, maintaining the technical register and natural Chinese flow.
</think>


# Ollama 动态 — 2026-12-11

## 1. 今日要点

今天的 Ollama 开发活动主要聚焦于 **Qwen 模型的 MLX（Apple Silicon）优化** 和各类型运行时的**内存管理改进**。三个高优先级 PR 着力解决 Qwen 混合架构 KV 缓存估算和运行时调度竞态问题，同时两个 macOS 应用修复针对卷挂载延迟和登录项处理。

---

## 2. 版本发布与破坏性变更

| 项目 | 详情 | 链接 |
|------|------|------|
| 无新版本 | 过去 24 小时无发布 | — |

---

## 3. 新增模型与硬件支持

| 功能 | 描述 | 状态 | 链接 |
|------|------|------|------|
| **Inkling 2 Small 支持** | 新架构变体（无循环 Mini 版：48 层、48 个 Q 头 / 8 个 KV 头、384 个专家）已注册到模型仓库 | PR 已打开 | [#20371](https://github.com/ollama/ollama/pull/20371) |
| **`draft_ngram` 选项** | 启用 n-gram 推测性解码（`llama-server` 的 `ngram-mod`），可通过 Modelfile 参数或请求级选项配置 | PR 已打开 | [#20375](https://github.com/ollama/ollama/pull/20375) |
| **MXFP8 投影内核** | Qwen4 和 3.8 的 flash next 稀疏注意力（QSA）及投影 Metal 内核 | PR 已打开 | [#20339](https://github.com/ollama/ollama/pull/20339), [#20342](https://github.com/ollama/ollama/pull/20342) |

---

## 4. 性能与优化

### 已合并 / 审查中（PR 列表）

| 优化 | 影响 | 详情 | 链接 |
|------|------|------|------|
| **混合 Qwen KV 缓存估算** | 修复循环/SSM 块 VRAM 4–8 倍的超预估问题 | 对 `qwen35`、`qwen35moe`、`qwen3next` 仅计入持有缓存的层；不再向循环块计 f16 KV 费用 | [#20061](https://github.com/ollama/ollama/pull/20061) |
| **运行时卸载同步** | 消除过时卸载通知过早唤醒调度器的竞态条件 | 每运行时一个 barrier，替代全局 `unloadedCh` | [#20376](https://github.com/ollama/ollama/pull/20376) |
| **MLX PLE 行数据后台预加载** | 防止 Qwen4/3.8 PLE 表分页期间 MLX 线程阻塞 | 使用 `pread` 从已打开的分片文件中读取受限行缓存 | [#20343](https://github.com/ollama/ollama/pull/20343) |
| **元数据并发加载** | 减少模型加载期间的锁竞争 | 在 GGUF 头部解析、VRAM 预测和运行时创建期间释放 `loadedMu` | [#20315](https://github.com/ollama/ollama/pull/20315) |
| **macOS 卷挂载延迟** | 修复 SMB 登录项导致的 App 挂起 | `unregisterSelfFromLoginItem` 启动时不再挂载网络卷 | [#20380](https://github.com/ollama/ollama/pull/20380) |
| **QSA 融合 Metal 内核** | 单次 launch 完成 Qwen4/3.8 flash next 的 query/key/value 投影与门控 | 减少 GPU launch 次数；块选择一次性读取原始每头分数 | [#20342](https://github.com/ollama/ollama/pull/20342) |

### 已报告问题（待调查）

| 问题 | 严重程度 | 具体影响 | 链接 |
|------|----------|----------|------|
| **`--fit` 在 4 GB 显存的 GPU 上多预留 1024 MiB** | 高 | 即使模型能放入显存也会多预留 1024 MiB，导致层溢出到 CPU 生成速度慢 1.6 倍 | [#20114](https://github.com/ollama/ollama/issues/20114) |
| **MLX 运行时忽略 `OLLAMA_KV_CACHE_TYPE`** | 高 | qwen3.8:27b-mlx 在 24 GB Mac 上 16K 上下文时 OOM；KV 始终为 16 位 | [#19857](https://github.com/ollama/ollama/issues/19857) |
| **混合模型 `OLLAMA_NUM_PARALLEL > 1`** | 中 | 每次槽位移动时整个提示词被重新处理（39–50K token，约 250 tok/s） | [#20227](https://github.com/ollama/ollama/issues/20227) |
| **MLX 提示词缓存未复用（inkling-2-mini）** | 中 | MLX 运行时缓存失效 bug；思考 token 泄漏到输出中 | [#20209](https://github.com/ollama/ollama/issues/20209) |

---

## 5. 稳定性与回归问题

| 缺陷 | 严重程度 | 复现步骤 | 修复 PR | 链接 |
|------|----------|----------|---------|------|
| **qwen3.6:35b 思考循环** | 🔴 高 | qwen3.6:35b-nvfp4 在 commit `1b50c6fdc2d4` 处陷入思考循环 | — | [#15880](https://github.com/ollama/ollama/issues/15880) |
| **embeddinggemma 加载失败** | 🔴 高 | 0.40.13→0.40.19 升级后 `embeddinggemma:latest` 因张量数量错误失败（期望 316，实际 314） | — | [#20129](https://github.com/ollama/ollama/issues/20129) |
| **qwen2.5vl:7b 架构错误** | 🔴 高 | 0.40.21 中 `qwen2.5vl:7b` 报 `unknown model architecture: 'qwen25vl'` | — | [#20353](https://github.com/ollama/ollama/issues/20353) |
| **Windows ROCm + MTP + 128K 上下文** | 🔴 高 | Radeon 8060S 上开启推测性解码时 GPU 挂起 / TDR / 蓝屏（`0xc0000409`） | — | [#20292](https://github.com/ollama/ollama/issues/20292) |
| **macOS App 因 SMB 登录项挂起** | 🟠 中 | 启动时主线程阻塞在 `LSSharedFileListItemResolve → NetFSMountURLSync` | 已修复，[#20380](https://github.com/ollama/ollama/pull/20380) | [#20378](https://github.com/ollama/ollama/issues/20378) |
| **macOS 静默回退到空模型目录** | 🟠 中 | 配置的卷挂载在登录后完成时，App 静默使用默认目录 | 已修复，[#20381](https://github.com/ollama/ollama/pull/20381) | [#20379](https://github.com/ollama/ollama/issues/20379) |
| **Codex 压缩返回 HTTP 500（inkling-2-mini）** | 🟡 低 | Ollama 压缩步骤返回 500，但 `/v1/completions` 调用成功 | — | [#20357](https://github.com/ollama/ollama/issues/20357) |

---

## 6. 对应用开发者的意义

| 要点 | 行动建议 |
|------|----------|
| **使用网络卷的 macOS 用户**：一旦 [#20380](https://github.com/ollama/ollama/pull/20380) 和 [#20381](https://github.com/ollama/ollama/pull/20381) 合并，请立即升级。当前 macOS App 在卷挂载延迟场景下不可靠。 | 关注 0.40.x 补丁版本发布 |
| **Apple Silicon MLX 用户**：`OLLAMA_KV_CACHE_TYPE` 对 MLX 运行时无效。在 24 GB Mac 上运行大型 MoE 模型（如 qwen3.8:27b-mlx）时，高上下文长度下会出现 OOM。在 [#19857](https://github.com/ollama/ollama/issues/19857) 修复前，请保持较小的批处理大小和较短的上下文窗口。 | 使用较低上下文（≤16K）或等待 KV 量化支持 |
| **CUDA/ROCm 上的混合 Qwen（Qwen3、Qwen3.5、Qwen3-Next）**：KV 缓存 4–8 倍的 VRAM 超预估会导致不必要的运行时驱逐。如果使用 `keep_alive=-1` 加载了多个模型，请留意意外的卸载行为。PR [#20061](https://github.com/ollama/ollama/pull/20061) 应能解决此问题。 | 监控运行时生命周期日志；等待补丁 |
| **4 GB 显存 GPU 用户**：`--fit` 的 1024 MiB 预留过于保守。绕过 `--fit` 强制所有层加载到 GPU 可获得 1.6 倍加速（见 [#20114](https://github.com/ollama/ollama/issues/20114)）。在修复前，可通过 `OLLAMA_NUM_LAYER` 进行显式层配置。 | 通过显式层配置覆盖 `--fit` 行为 |
| **并行请求处理**：在循环/混合模型的完整提示词重处理问题（[#20227](https://github.com/ollama/ollama/issues/20227)）修复前，避免对混合模型设置 `OLLAMA_NUM_PARALLEL > 1`。单槽位调度对 Qwen3.8 类模型更安全。 | 对混合模型设置 `OLLAMA_NUM_PARALLEL=1` |

---

规则：
- 仅输出翻译内容。不加前言，不加解释，不在整个输出外加 markdown 代码块。
- 严格保留 Markdown 结构：标题、表格（含对齐行）、列表、引用块、加粗/斜体、分隔线、emoji。
- URL、链接目标、代码片段、代码块、数字和日期保持原样。
- 项目名、仓库路径、用户名、版本标签、文件路径和 API/配置标识符不翻译。
- issue/PR 引用如 #12345 及其链接文本保持原样。
- 使用自然的技术中文，符合中文开发者技术通讯的语域——而非逐字硬译。

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

<think>The user wants me to translate the English technical digest about LiteLLM into Simplified Chinese. I need to:

1. Translate all the text content while keeping all Markdown structure
2. Keep all URLs, version numbers, issue references, etc. verbatim
3. Use natural technical Chinese - not literal word-for-word
4. Output ONLY the translation, no preamble or explanation
5. No markdown fences around the whole output

Let me translate section by section:

Title: "LiteLLM Digest — 2026-12-11" → "LiteLLM 日报 — 2026-12-11"

Section 1: "Today's Highlights" → "今日要闻"

Section 2: "Releases & Breaking Changes" → "版本发布与破坏性变更"

Section 3: "New Model & Hardware Support" → "新模型与硬件支持"

Section 4: "Performance & Optimization" → "性能与优化"

Section 5: "Stability & Regressions" → "稳定性与回归问题"

Section 6: "What This Means for Application Developers" → "对应用开发者的影响"

Let me go through each section carefully and translate naturally.

For tables, I'll translate the content but keep the structure.

For the "What This Means" section, I'll translate each numbered point naturally.

I need to be careful with technical terms:
- "breaking changes" → "破坏性变更" or "不兼容变更"
- "regression" → "回归问题" or "回退缺陷"
- "wildcard matching" → "通配符匹配"
- "streaming" → "流式" or keep as "streaming" in some contexts
- "cost" in billing context → "费用" or "计费"
- "rate limiting" → "速率限制"
- "fallback" → "降级" or keep as "fallback"
- "concurrency" → "并发"
- "deployment" → "部署"


- "configuration" → "配置"
- "parameter" → "参数"
- "model group/routing group" → "模型组/路由组"

Now I'll translate the full content naturally.
</think>


# LiteLLM 日报 — 2026-12-11

## 1. 今日要闻

LiteLLM 的发布节奏持续推进，**v1.108.30** 作为当前 LTS 稳定版本，**v1.114.0-rc.2** 预览下一稳定分支。两个与安全相关的问题需要立即关注：v1.112.0 中 native DB 连接池在拒绝 SAN 以点号结尾的 Cloud SQL 证书时会触发全量请求 503，以及 proxy extra 依赖中 `orjson` 存在的五个 CVE（影响 3.10.6 至 3.13.0 版本）。功能方面，router 现在支持一个模型归属多个路由组，Zoom Voice Agent 作为新的 `/v1/realtime` provider 已正式接入。

---

## 2. 版本发布与破坏性变更

| 版本 | 通道 | 说明 |
|---|---|---|
| **v1.108.30** | LTS | `ghcr.io/berriai/litellm:lts` 现已指向此版本。修复了主分支回溯的流式阻断计费回归问题。 |
| **v1.114.0-rc.2** | 候选版 | 接近稳定状态；请使用 release notes 中的 `cosign` 命令验证。 |
| **v1.115.0-dev.1** | 开发版 | cosign 验证命令已同步发布。 |
| **v1.113.2** | 稳定版 | cosign 验证命令已同步发布。 |

> **迁移注意：** 如果你开启了 `store_model_in_db: true` 并修改了任何 `litellm_params` 字段，部署配置会从所有运行中的 pod 中被清除，直到重启才能恢复。详见 [#40761](https://github.com/BerriAI/litellm/issues/40761) — 尚无修复 PR。

---

## 3. 新模型与硬件支持

| 项目 | 详情 | PR / Issue |
|---|---|---|
| **Zoom Voice Agent** on `/v1/realtime` | OpenAI Realtime API 兼容客户端现可通过 LiteLLM 连接 Zoom Voice Agent，使用 LiteLLM 的密钥、预算和消费日志。 | [#57994](https://github.com/BerriAI/litellm/pull/57994) |
| **Ukiyo GPU 租用 MCP 目录预设** | MCP 目录新增 Ukiyo GPU 租用预设；需要 Node.js 24+。 | [#58065](https://github.com/BerriAI/litellm/pull/58065) |
| **Soniox 实时流式语音识别 STT (stt-rt-v5)** | 功能请求：将 `wss://stt-rt.soniox.com/transcribe-websocket` 添加到代理层。 | [#43677](https://github.com/BerriAI/litellm/issues/43677) |

---

## 4. 性能与优化

| 领域 | 变更内容 | PR / Issue |
|---|---|---|
| **Router 通配符匹配** | 通配符模型模式现在必须匹配请求的完整模型名称。此前，较短模式可能静默吞掉较长模型名的后缀。 | [#58067](https://github.com/BerriAI/litellm/pull/58067) |
| **多组模型归属** | 单个部署现可归属多个路由组（如同时属于区域组和成本组），无需重复配置。 | [#57731](https://github.com/BerriAI/litellm/pull/57731) |
| **TLS socket 复用修复** | 升级至 `uvloop 0.24.0`，修复重试连接的 socket fd 被前置重置关闭的问题——此前会导致流式响应冻结或向无关客户端返回 HTTP 500。 | [#57938](https://github.com/BerriAI/litellm/pull/57938) |
| **工具调用参数截断处理** | 工具调用 JSON 在字符串中间被截断时现可正常解析，保留模型在截断点之前发送的所有内容。此前会直接抛出错误。 | [#58041](https://github.com/BerriAI/litellm/pull/58041) |
| **镜像请求工具 schema** | 包含名为 `model` 的工具参数的请求现可正确镜像；主存储 opt-out 也会同步到影子请求。 | [#58001](https://github.com/BerriAI/litellm/pull/58001), [#58000](https://github.com/BerriAI/litellm/pull/58000) |
| **Responses API 成本透明度** | 新增字段暴露流式调用的已记录费用是否使用了 provider 的最终 usage 块，还是部分/估算计数。 | [#57795](https://github.com/BerriAI/litellm/issues/57795) |

---

## 5. 稳定性与回归问题

按运营影响程度排序：

### 🔴 严重
| 问题 | 描述 | 修复 PR |
|---|---|---|
| [#56010](https://github.com/BerriAI/litellm/issues/56010) | **v1.112.0 DB 连接池拒绝 SAN 以点号结尾的 Cloud SQL 证书** → 所有带密钥的请求均返回 `503 no_db_connection`。影响从 1.110.1 升级的路径。 | — |
| [#57805](https://github.com/BerriAI/litellm/issues/57805) | **orjson 3.10.6–3.13.0 存在五个 CVE**（2026-12-10 由 Trail of Bits / OpenAI 披露）— proxy extra 依赖 `orjson>=3.11.6,<4.0`，但 `uv.lock` 解析到 3.13.0。 | — |

### 🟠 高
| 问题 | 描述 | 修复 PR |
|---|---|---|
| [#57689](https://github.com/BerriAI/litellm/issues/57689) | `sync completion(num_retries=N)` 吞掉真实 provider 错误，转而抛出模糊的 `Exception: tenacity import failed`——因为 tenacity 并不在任何安装 extra 中。 | — |
| [#57987](https://github.com/BerriAI/litellm/issues/57987) | `/v1/messages` 路由到 Bedrock Claude 后，在客户端断开连接时仍继续生成至 `max_tokens`；`ANTHROPIC_MESSAGES_MAX_DETACHED_STREAM_DRAINS=0` 无效——完整响应仍会被计费。 | — |
| [#39309](https://github.com/BerriAI/litellm/issues/39309) | 被 `max_parallel_requests` 拒绝的请求仍会消耗 RPM 配额，因为计数器在并发检查**之前**就已递增。 | — |
| [#30079](https://github.com/BerriAI/litellm/issues/30079) | 升级到 1.88.0 后 `/metrics` 端点返回空数据，原因是 307 重定向。 | — |

### 🟡 中
| 问题 | 描述 | 修复 PR |
|---|---|---|
| [#27670](https://github.com/BerriAI/litellm/issues/27670) | 流式模型在 delta 中包含 `reasoning` 字段时（如 Scaleway）崩溃，报 `TypeError: 'async for' requires aiter method, got NoneType`。 | — |
| [#42111](https://github.com/BerriAI/litellm/issues/42111) | `/v1/audio/speech` 对 OpenRouter TTS 模型失败：返回 `Unable to map the custom llm provider=openrouter to a known provider`。 | — |
| [#48362](https://github.com/BerriAI/litellm/issues/48362) | `hosted_vllm/` Responses API 静默丢弃 provider 特定参数（`chat_template_kwargs`、`top_k`、`repetition_penalty` 等）。 | [#48368](https://github.com/BerriAI/litellm/pull/48368) |
| [#58006](https://github.com/BerriAI/litellm/issues/58006) | `bedrock-runtime` Responses API 静默丢弃 AWS OpenAI GPT 模型的 `web_search` → 响应中 `tools: []` 为空。 | — |
| [#57184](https://github.com/BerriAI/litellm/issues/57184) | 通过 GitHub Copilot 使用 Claude Code 自动模式时，代理转发 `safeguards` 字段后返回 400；不转发则返回 200 但无 `safeguard_results`。 | — |
| [#57755](https://github.com/BerriAI/litellm/issues/57755) | 聊天补全路由在 MCP 工具解析阶段丢失 `require_approval`——文档记录的自动执行功能从未触发（v1.113.0–1.114.0-rc.1）。 | — |
| [#57773](https://github.com/BerriAI/litellm/issues/57773) | 周预算窗口硬编码为周一开始；无法配置周六至周五的窗口。 | — |
| [#40761](https://github.com/BerriAI/litellm/issues/40761) | 配置文件中的模型在任意 `litellm_params` 修改后被驱逐，且在 pod 重启前不会恢复。 | — |

### 🟢 提示性 / 低
| 问题 | 描述 | 修复 PR |
|---|---|---|
| [#39719](https://github.com/BerriAI/litellm/issues/39719) | `service_tier` 对 Azure gpt-4.1/4o 系列静默丢弃（`drop_params=true` 时）。 | — |
| [#39724](https://github.com/BerriAI/litellm/issues/39724) | `ollama/` provider 静默重写聊天模板为 Alpaca 风格分隔符，绕过了 Ollama 原生的聊天格式。 | — |
| [#56704](https://github.com/BerriAI/litellm/issues/56704) | Mistral chat 拒绝 `logprobs`、`top_logprobs` 和 `prediction`，尽管 Mistral 文档声明支持。 | — |
| [#40046](https://github.com/BerriAI/litellm/issues/40046) | 五个测试在 Windows 上失败，原因是符号链接权限、POSIX 引号和 POSIX 专有文件模式。 | — |

---

## 6. 对应用开发者的影响

1. **立即补丁优先级：** 如果你使用 v1.112.0+ 且通过 Cloud SQL 认证，请密切关注 [#56010](https://github.com/BerriAI/litellm/issues/56010)——所有带密钥请求返回 503 将导致完全不可用。建议回退至 1.110.1 或等待官方补丁。

2. **orjson CVE 暴露：** proxy extra 对 `orjson` 的依赖未设上限（低于 4.0），但 lockfile 解析到易受攻击的版本。在新的 orjson 版本或 LiteLLM 锁定版本发布前，建议在环境中手动指定 `orjson==3.10.5`，或查阅 [Trail of Bits 披露报告](https://blog.trailofbits.com/2026/12/10/unpatched) 评估影响范围。

3. **Bedrock 流式计费意外：** 如果你使用 `/v1/messages` 配合 Bedrock Claude 模型，且客户端可能在流式传输中途断开连接（如移动端代理），当前配置下无论 `ANTHROPIC_MESSAGES_MAX_DETACHED_STREAM_DRAINS` 如何设置，都会按完整生成量计费。请监控消费日志，并在 [#57987](https://github.com/BerriAI/litellm/issues/57987) 修复前考虑对 `max_tokens` 设置上限。

4. **Router 路由行为变更：** [#58067](https://github.com/BerriAI/litellm/pull/58067) 中的通配符匹配修正是破坏性变更——`gpt-*` 这类模式将不再匹配 `gpt-4o-mini-foo`。如果你的 router 模型组依赖后缀截断行为，请尽快审计配置。

5. **新的多组路由能力：** 借助 [#57731](https://github.com/BerriAI/litellm/pull/57731)，你现在可以将一个部署同时标记为区域组和成本优化组成员而无需重复配置——这对于跨维度路由策略非常有用。

6. **Zoom Realtime 集成：** 已使用 OpenAI Realtime API 客户端的团队现在可以将端点指向 LiteLLM 并使用 Zoom Voice Agent 模型名称，从而获得 LiteLLM 的密钥管理、预算控制和消费日志，且无需修改客户端代码。详见 [#57994](https://github.com/BerriAI/litellm/pull/57994)。

7. **重试机制吞掉原始错误：** 如果你在同步 `litellm.completion()` 调用中使用 `num_retries` 并依赖错误类型/信息进行调试，当前你会得到误导性的 `tenacity import failed` 消息。作为临时方案，可显式安装 `tenacity` 或切换到异步调用，直至 [#57689](https://github.com/BerriAI/litellm/issues/57689) 修复。

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

<think>The user wants me to translate a technical report/digest about Unsloth AI from English to Simplified Chinese. I need to follow the rules provided:

1. Output ONLY the translation. No preamble, no explanation, no markdown fences.
2. Preserve the Markdown structure exactly: headings, tables, lists, blockquotes, bold/italic, horizontal rules, emoji.
3. Keep URLs, link targets, code spans, code blocks, numbers and dates verbatim.
4. Keep project names, repository slugs, usernames, version tags, file paths and API/config identifiers in their original form.
5. Issue/PR references like #12345 and their link text stay as-is.
6. Use natural technical Chinese, the register of a Chinese developer newsletter.

Let me translate this carefully, maintaining all formatting and translating the content into natural technical Chinese.

Let me go through section by section:

# Unsloth Digest — 2026-12-11

# Unsloth Digest — 2026-12-11 (keep date as is)

## 1. Today's Highlights

## 今日要点

The `v0.1.932-beta` release ships cross-vendor Qwen4 optimizations (NVIDIA, AMD, Mac) including improved speculative decoding and faster long-prompt handling for MoE architectures, alongside new **Characters** and **Remote Unsloth** connection features. On the stability front, a critical Vulkan crash on Strix Halo (#22180, 10 comments) and an Auto-context regression blocking multi-model loading (#22358) are both open and unfixed as of this digest; a Windows Multi-GPU power-state regression is also trending (#22281, 4 comments).

`v0.1.932-beta` 版本带来了跨平台 Qwen4 优化（NVIDIA、AMD、Mac），包括改进的投机解码和更快的 MoE 长文本处理能力，同时新增 **Characters** 和 **Remote Unsloth** 连接功能。

Stable方面，Strix Halo 上的 Vulkan 崩溃问题（#22180，10 条评论）和 Auto-context 回归导致多模型加载受阻（#22358）截至本报告时仍处于开放状态且未修复；Windows 多 GPU 电源状态回归也在趋势中（#22281，4 条评论）。

## 2. Releases & Breaking Changes

## 2. 版本与重大变更

| Version | Change Summary | Ref |
|---|---|---|
| `v0.1.932-beta` | Qwen4 cross-vendor optimizations (NVIDIA, AMD, Mac); speculative decoding and long-prompt improvements for MoE; adds **Characters**, **Remote Unsloth**, background tool tasks; faster image & video generation on AMD | [Release notes](https://github.com/unslothai/unsloth/releases) |

| 版本 | 变更摘要 | 参考 |
|---|---|---|
| `v0.1.932-beta` | Qwen4 跨平台优化（NVIDIA、AMD、Mac）；MoE 投机解码和长文本处理改进；新增 **Characters**、**Remote Unsloth**、后台工具任务；AMD 图像和视频生成加速 | [Release notes](https://github.com/unslothai/unsloth/releases) |

**Migration note:** No config file or API breaking changes reported in this cycle. Users of `Studio 2026.12.4` on Strix Halo (Vulkan) should hold off on speculative decoding flags pending the fix for #22180.

**迁移说明：** 本次迭代未报告配置文件或 API 的重大变更。Strix Halo（Vulkan）上的 `Studio 2026.12.4` 用户应暂缓使用投机解码相关参数，等待 #22180 修复。

## 3. New Model & Hardware Support

## 3. 新模型与硬件支持

| Support Area | Detail | Ref |
|---|---|---|
| **Qwen4** | Optimized for NVIDIA, AMD, and Mac across all inference backends; improved speculative decoding; faster long-prompt handling on MoE variants | [#22180](https://github.com/unslothai/unsloth/issues/22180) |
| **Snapdragon NPU** | Community implementation compiles base llama.cpp against Qualcomm HTP + AdrenoCL SDKs; marked "literally finished," seeking maintainer guidance | [#21488](https://github.com/unslothai/unsloth/issues/21488) |
| **EXL3 quantized models** | ExLlamaV3 (tabbyapi) engine loading fails on main; open bug | [#22716](https://github.com/unslothai/unsloth/issues/22716) |

| 支持领域 | 详情 | 参考 |
|---|---|---|
| **Qwen4** | 在所有推理后端（NVIDIA、AMD、Mac）上优化；改进投机解码；MoE 变体长文本处理速度提升 | [#22180](https://github.com/unslothai/unsloth/issues/22180) |
| **Snapdragon NPU** | 社区实现基于 Qualcomm HTP + AdrenoCL SDK 编译 llama.cpp；标记为"实质完成"，等待维护者指导 | [#21488](https://github.com/unslothai/unsloth/issues/21488) |
| **EXL3 量化模型** | ExLlamaV3（tabbyapi）引擎在 main 分支加载失败；问题已提交 | [#22716](https://github.com/unslothai/unsloth/issues/22716) |

## 4. Performance & Optimization

## 4. 性能与优化

### Landed / Merged
### 已合并

| PR | Description | Ref |
|---|---|---|
| #22813 | Muon: backup retried stack before Newton-Schulz to prevent OOM-retry failure | [#22813](https://github.com/unslothai/unsloth/pull/22813) |
| #22816 | Fix host promotion race when eval demotion raises | [#22816](https://github.com/unslothai/unsloth/pull/22816) |
| #22800 | Trim Auto context slightly to retain drafter (Colab L4, Qwen4-35B-A3B UD-IQ4_XS: drafter kept at 0.90 spill ratio) | [#22800](https://github.com/unslothai/unsloth/pull/22800) |
| #22804 | Expert Parallel: rank-agreement before `apply_expert_parallel` sharding | [#22804](https://github.com/unslothai/unsloth/pull/22804) |
| #22705 | Stop downloads overfilling disk; surface "no space left" clearly | [#22705](https://github.com/unslothai/unsloth/pull/22813) |

| PR | 描述 | 参考 |
|---|---|---|
| #22813 | Muon：在 Newton-Schulz 之前备份重试栈，防止 OOM 重试失败 | [#22813](https://github.com/unslothai/unsloth/pull/22813) |
| #22816 | 修复 eval 降级时 host promotion 竞态条件 | [#22816](https://github.com/unslothai/unsloth/pull/22816) |
| #22800 | 略微裁剪 Auto context 以保留 drafter（Colab L4，Qwen4-35B-A3B UD-IQ4_XS：drafter 保持在 0.90 溢出率） | [#22800](https://github.com/unslothai/unsloth/pull/22800) |
| #22804 | Expert Parallel：在 `apply_expert_parallel` 分片前进行 rank 一致性校验 | [#22804](https://github.com/unslothai/unsloth/pull/22804) |
| #22705 | 防止下载撑满磁盘；明确提示"磁盘空间不足" | [#22705](https://github.com/unslothai/unsloth/pull/22813) |

### In Progress
### 进行中

| PR | Description | Ref |
|---|---|---|
| #18742 | Auto-detect recommended context length from tokenized dataset samples | [#18742](https://github.com/unslothai/unsloth/pull/18742) |
| #22788 | Live Monitor page for hardware/model activity (tokens/s, GPU load) | [#22788](https://github.com/unslothai/unsloth/pull/22788) |
| #11808 | Benchmarks page sweeping speculative decoding, KV cache, and RAM offload on loaded GGUF | [#11808](https://github.com/unslothai/unsloth/pull/11808) |

| PR | 描述 | 参考 |
|---|---|---|
| #18742 | 从 tokenized 数据集样本自动检测推荐 context length | [#18742](https://github.com/unslothai/unsloth/pull/18742) |
| #22788 | 实时监控页面，显示硬件/模型活动状态（tokens/s, GPU 负载） | [#22788](https://github.com/unslothai/unsloth/pull/22788) |
| #11808 | 基准测试页面，涵盖投机解码、KV 缓存和已加载 GGUF 的 RAM 卸载 | [#11808](https://github.com/unslothai/unsloth/pull/11808) |

### Known Performance Regressions
### 已知的性能回归

| Issue | Detail | Ref |
|---|---|---|
| **#22281 — Windows Multi-GPU GGUF** | MoE model split across multiple NVIDIA GPUs runs at **~7–9 tok/s** instead of ~90–110 tok/s; GPUs stay in P8 power state (210 MHz core / 405 MHz memory). ~12× slowdown. | [#22281](https://github.com/unslothai/unsloth/issues/22281) |

| Issue | Detail | Ref |
|---|---|---|
| **#22281 — Windows 多 GPU GGUF** | MoE 模型分布在多张 NVIDIA GPU 上，运行速度为 **~7–9 tok/s**，而非 ~90–110 tok/s；GPU 停留在 P8 电源状态（核心 210 MHz / 显存 405 MHz）。约 12 倍性能下降。 | [#22281](https://github.com/unslothai/unsloth/issues/22281) |

## 5. Stability & Regressions

## 5. 稳定性与回归问题

### Critical — Crash / Silent Failure
### 严重 — 崩溃 / 静默失败

| Issue | Severity | Status | Ref |
|---|---|---|---|
| **#22180** — `--spec-draft-type-k q8_0` injected by Studio 2026.12.4 causes 0xC0000005 crash on Strix Halo (gfx1151) Vulkan | 🔴 Critical | OPEN, 10 comments | [#22180](https://github.com/unslothai/unsloth/issues/22180) |
| **#21244** — XPU bf16 FMA in RoPE kernel silently kills training process (exit code 8) on Intel LTS drivers | 🔴 Critical | OPEN, 2 comments | [#21244](https://github.com/unslothai/unsloth/issues/21244) |
| **#22537** — Desktop startup crash loop on Apple M1 during MPS BF16 capability detection | 🔴 Critical | OPEN, 3 comments | [#22537](https://github.com/unslothai/unsloth/issues/22537) |

| Issue | 严重程度 | 状态 | 参考 |
|---|---|---|---|
| **#22180** — Studio 2026.12.4 注入的 `--spec-draft-type-k q8_0` 导致 Strix Halo（gfx1151）Vulkan 崩溃（0xC0000005） | 🔴 严重 | 待处理，10 条评论 | [#22180](https://github.com/unslothai/unsloth/issues/22180) |
| **#21244** — RoPE kernel 中的 XPU bf16 FMA 在 Intel LTS 驱动上静默终止训练进程（exit code 8） | 🔴 严重 | 待处理，2 条评论 | [#21244](https://github.com/unslothai/unsloth/issues/21244) |
| **#22537** — Desktop 在 Apple M1 上启动时崩溃循环，问题发生在 MPS BF16 能力检测阶段 | 🔴 严重 | 待处理，3 条评论 | [#22537](https://github.com/unslothai/unsloth/issues/22537) |

### High — Functional Regression
### 高 — 功能性回归

| Issue | Severity | Status | Ref |
|---|---|---|---|
| **#22358** — `Auto` context length refuses multi-model loading under "Keep multiple models loaded: Always" in 2026.12.5 | 🟠 High | OPEN, 5 comments | [#22358](https://github.com/unslothai/unsloth/issues/22358) |
| **#22281** — Multi-GPU GGUF decode ~12× slower on Windows (see §4) | 🟠 High | OPEN, 4 comments | [#22281](https://github.com/unslothai/unsloth/issues/22281) |

| Issue | 严重程度 | 状态 | 参考 |
|---|---|---|---|
| **#22358** — 2026.12.5 中 `Auto` context length 在"Keep multiple models loaded: Always"模式下拒绝多模型加载 | 🟠 高 | 待处理，5 条评论 | [#22358](https://github.com/unslothai/unsloth/issues/22358) |
| **#22281** — Windows 多 GPU GGUF 解码速度降低约 12 倍（见 §4） | 🟠 高 | 待处理，4 条评论 | [#22281](https://github.com/unslothai/unsloth/issues/22281) |

### Medium / Edge Cases (Selected)
### 中等 / 边界情况（节选）

| Issue | Summary | Ref |
|---|---|---|
| #22399 | Windows AMD Strata exits with CP932 encoding error after loading Qwen4-35B-A3B | [#22399](https://github.com/unslothai/unsloth/issues/22399) |
| #22265 | Strata fails to load Qwen4-35B-A3B-GGUF UD-Q4_K_XL | [#22265](https://github.com/unslothai/unsloth/issues/22265) |
| #22264 | Transformers 5.18 incompatible despite pyproject.toml upper bound | [#22264](https://github.com/unslothai/unsloth/issues/22264) |
| #22638 | Improper `--lora-scaled` formatting breaks llama.cpp compatibility | [#22638](https://github.com/unslothai/unsloth/issues/22638) |
| #21869 | `fast_lora`: parallel block `hidden_states` overwrite, 2D/3D view failures | [#21869](https://github.com/unslothai/unsloth/issues/21869) |

| Issue | 摘要 | 参考 |
|---|---|---|
| #22399 | Windows AMD Strata 加载 Qwen4-35B-A3B 后以 CP932 编码错误退出 | [#22399](https://github.com/unslothai/unsloth/issues/22399) |
| #22265 | Strata 无法加载 Qwen4-35B-A3B-GGUF UD-Q4_K_XL | [#22265](https://github.com/unslothai/unsloth/issues/22265) |
| #22264 | 尽管 pyproject.toml 设置了上限约束，Transformers 5.18 仍不兼容 | [#22264](https://github.com/unslothai/unsloth/issues/22264) |
| #22638 | `--lora-scaled` 格式化不当导致 llama.cpp 兼容性问题 | [#22638](https://github.com/unslothai/unsloth/issues/22638) |
| #21869 | `fast_lora`：并行 block `hidden_states` 覆盖，2D/3D view 失败 | [#21869](https://github.com/unslothai/unsloth/issues/21869) |

### Recently Closed (Positive Signals)
### 近期已关闭（积极信号）

| Issue | Resolution | Ref |
|---|---|---|
| #6305 | Image attachment in vision-capable models fixed | [#6305](https://github.com/unslothai/unsloth/issues/6305) |
| #22306 | Web search not working in Desktop (CLI workaround available) | [#22306](https://github.com/unslothai/unsloth/issues/22306) |
| #21920 | Search conversation tool unavailable unless UI "Tools" option enabled | [#21920](https://github.com/unslothai/unsloth/issues/21920) |

| Issue | 解决方案 | 参考 |
|---|---|---|
| #6305 | 已修复具有视觉能力模型的图片附件功能 | [#6305](https://github.com/unslothai/unsloth/issues/6305) |
| #22306 | Desktop 中 Web 搜索功能已修复（CLI workaround 可用） | [#22306](https://github.com/unslothai/unsloth/issues/22306) |
| #21920 | 搜索会话工具仅在 UI "Tools" 选项启用时可用 | [#21920](https://github.com/unslothai/unsloth/issues/21920) |

## 6. What This Means for Application Developers

## 6. 对应用开发者的影响

1. **Deploy Qwen4 now for production inference** — v0.1.932-beta delivers cross-vendor speedups on MoE long-prompt workloads. If you run GGUF variants, this is a worthwhile upgrade.

1. **现在就部署 Qwen4 用于生产推理** — v0.1.932-beta 为 MoE 长文本工作负载带来了跨平台加速。如果你使用 GGUF 变体，这个升级值得关注。

2. **Avoid multi-GPU GGUF on Windows** until #22281 is resolved. The P8 power-state issue is a ~12× throughput regression; fall back to single-GPU or Linux.

2. **在 #22281 修复前，避免在 Windows 上使用多 GPU GGUF**。P8 电源状态问题会导致约 12 倍的吞吐量下降；建议回退到单 GPU 或使用 Linux。

3. **Hold off on Intel XPU bf16 fine-tuning** — the RoPE kernel silently exits (exit code 8) with no traceback. If XPU training is required, monitor for non-zero exit codes explicitly.

3. **暂缓 Intel XPU bf16 微调** — RoPE kernel 会静默退出（exit code 8）且无任何 traceback。如果必须进行 XPU 训练，请显式监控非零退出码。

4. **Apple M1 users** should not upgrade to the latest beta until #22537 (crash loop on BF16 MPS detection) is patched.

4. **Apple M1 用户**在 #22537（MPS BF16 检测崩溃循环）修复前不应升级到最新 beta 版本。

5. **Multi-model loading with Auto context is broken in 2026.12.5** (#22358). If your workflow relies on keeping multiple GGUF models resident simultaneously, pin to 2026.12.3 or earlier.

5. **2026.12.5 中 Auto context 的多模型加载功能已损坏**（#22358）。如果你的工作流依赖同时保持多个 GGUF 模型在内存中，请锁定到 2026.12.3 或更早版本。

6. **Characters and Remote Unsloth** are new in this release; if you're building multi-user or distributed setups, the Remote Unsloth feature may reduce the need for custom gateway logic.

6. **Characters 和 Remote Unsloth** 是本版本的新功能；如果你的架构涉及多用户或分布式部署，Remote Unsloth 功能可能减少自定义网关逻辑的需求。

7. **Long-running exports are now resilient to page reloads** (PR #22685 landed). If you export large checkpoints, you can safely navigate away from the Export page without losing progress.

7. **长时间运行的导出任务现在已支持页面刷新后恢复**（PR #22685 已合并）。如果你需要导出大型 checkpoint，可以在导出页面进行其他操作而不会丢失进度。

---

Now I need to output this as pure Chinese text with the formatting preserved. Let me compile the full translation.

Let me double-check a few things:
- "digest" - I'll use "日报" or keep it as is in context. Actually, looking at the context, "Unsloth Digest" is a newsletter-style report, so I'll keep it as "Unsloth Digest" in the title.
- "Landed / Merged" - I'll translate as "已合并" (merged)
- "In Progress" - "进行中"
- "Known Performance Regressions" - "已知的性能回归"
- "Critical — Crash / Silent Failure" - "严重 — 崩溃 / 静默失败"
- "High — Functional Regression" - "高 — 功能性回归"
- "Medium / Edge Cases (Selected)" - "中等 / 边界情况（节选）"
- "Recently Closed (Positive Signals)" - "近期已关闭（积极信号）"
- "OPEN" - I'll use "待处理" which is standard in Chinese bug trackers
- "Landed" in PR context - "已合并" or "已入库"
- "sweeping" in the context of benchmarks - it means "covering comprehensively", so "涵盖"
- "Colab L4" - keep as is
- "spill ratio" - "溢出率" or "溢出比"
- "rank-agreement" - "rank 一致性校验" or "节点排名一致性"
- "MoE" - keep as is (mixture of experts)
- "GGUF" - keep as is
- "RoPE" - keep as is
- "XPU" - keep as is
- "MPS" - keep as is
- "Vulkan" - keep as is
- "Strix Halo" - keep as is
- "gfx1151" - keep as is
- "tabbyapi" - keep as is
- "llama.cpp" - keep as is
- "tabbyapi" engine loading fails on main - "在 main 分支加载失败"
- "literally finished" - "实质完成" or "已完全实现"
- "surface" in error message context - "提示" or "显示"
- "hold off on" - "暂缓" or "暂停"
- "fall back to" - "回退到"
- "pin to" - "锁定到"
- "workaround" - "临时解决方案" or "workaround"
- "resilient to" - "支持...后恢复"
- "checkpoint" - "checkpoint" (commonly used in Chinese AI context)

I think I have all the key terms covered. Let me compile the final output.

For the reference URLs, I notice the reference for #22705 points to #22813 which seems like a copy-paste error in the original. I should preserve the original content as-is.

One more check: "#22804 Expert Parallel: rank-agreement before `apply_expert_parallel` sharding" - "Expert Parallel" is likely a feature name, so keep it. "rank-agreement" in distributed training context means ensuring all processes agree on the expert assignment order. "rank" in distributed computing is a standard term meaning "process ID" or "worker ID" - I'll keep it as "rank".

"apply_expert_parallel" - this is a function/API name, keep as-is.

"hidden_states" - this is a model layer output name, keep as-is.

"2D/3D view" - this refers to tensor view operations in PyTorch. "view" in tensor context is a specific operation name, keep as-is.

"fast_lora" - this appears to be a feature or class name, keep as-is.

"CP932" - this is a character encoding (also known as Windows-31J), keep as-is.

"AMD Strata" - Strata is likely the product name, keep as-is.

"Auto context" - "Auto context" (automatic context length detection), keep the term.

"LoRA scaled" or "lora-scaled" - this is a LoRA training parameter, keep as-is.

Alright, I think the translation is solid. Let me output it now.
</think>


# Unsloth Digest — 2026-12-11

## 1. 今日要点

`v0.1.932-beta` 版本带来了跨平台 Qwen4 优化（NVIDIA、AMD、Mac），包括改进的投机解码和更快的 MoE 长文本处理能力，同时新增 **Characters** 和 **Remote Unsloth** 连接功能。稳定性方面，Strix Halo 上的 Vulkan 崩溃问题（#22180，10 条评论）和 Auto-context 回归导致多模型加载受阻（#22358）截至本报告时仍处于开放状态且未修复；Windows 多 GPU 电源状态回归也在趋势中（#22281，4 条评论）。

---

## 2. 版本与重大变更

| 版本 | 变更摘要 | 参考 |
|---|---|---|
| `v0.1.932-beta` | Qwen4 跨平台优化（NVIDIA、AMD、Mac）；MoE 投机解码和长文本处理改进；新增 **Characters**、**Remote Unsloth**、后台工具任务；AMD 图像和视频生成加速 | [Release notes](https://github.com/unslothai/unsloth/releases) |

**迁移说明：** 本次迭代未报告配置文件或 API 的重大变更。Strix Halo（Vulkan）上的 `Studio 2026.12.4` 用户应暂缓使用投机解码相关参数，等待 #22180 修复。

---

## 3. 新模型与硬件支持

| 支持领域 | 详情 | 参考 |
|---|---|---|
| **Qwen4** | 在所有推理后端（NVIDIA、AMD、Mac）上优化；改进投机解码；MoE 变体长文本处理速度提升 | [#22180](https://github.com/unslothai/unsloth/issues/22180) |
| **Snapdragon NPU** | 社区实现基于 Qualcomm HTP + AdrenoCL SDK 编译 llama.cpp；标记为"实质完成"，等待维护者指导 | [#21488](https://github.com/unslothai/unsloth/issues/21488) |
| **EXL3 量化模型** | ExLlamaV3（tabbyapi）引擎在 main 分支加载失败；问题已提交 | [#22716](https://github.com/unslothai/unsloth/issues/22716) |

---

## 4. 性能与优化

### 已合并

| PR | 描述 | 参考 |
|---|---|---|
| #22813 | Muon：在 Newton-Schulz 之前备份重试栈，防止 OOM 重试失败 | [#22813](https://github.com/unslothai/unsloth/pull/22813) |
| #22816 | 修复 eval 降级时 host promotion 竞态条件 | [#22816](https://github.com/unslothai/unsloth/pull/22816) |
| #22800 | 略微裁剪 Auto context 以保留 drafter（Colab L4，Qwen4-35B-A3B UD-IQ4_XS：drafter 保持在 0.90 溢出率） | [#22800](https://github.com/unslothai/unsloth/pull/22800) |
| #22804 | Expert Parallel：在 `apply_expert_parallel` 分片前进行 rank 一致性校验 | [#22804](https://github.com/unslothai/unsloth/pull/22804) |
| #22705 | 防止下载撑满磁盘；明确提示"磁盘空间不足" | [#22705](https://github.com/unslothai/unsloth/pull/22813) |

### 进行中

| PR | 描述 | 参考 |
|---|---|---|
| #18742 | 从 tokenized 数据集样本自动检测推荐 context length | [#18742](https://github.com/unslothai/unsloth/pull/18742) |
| #22788 | 实时监控页面，显示硬件/模型活动状态（tokens/s, GPU 负载） | [#22788](https://github.com/unslothai/unsloth/pull/22788) |
| #11808 | 基准测试页面，涵盖投机解码、KV 缓存和已加载 GGUF 的 RAM 卸载 | [#11808](https://github.com/unslothai/unsloth/pull/11808) |

### 已知的性能回归

| Issue | 详情 | 参考 |
|---|---|---|
| **#22281 — Windows 多 GPU GGUF** | MoE 模型分布在多张 NVIDIA GPU 上，运行速度为 **~7–9 tok/s**，而非 ~90–110 tok/s；GPU 停留在 P8 电源状态（核心 210 MHz / 显存 405 MHz）。约 12 倍性能下降。 | [#22281](https://github.com/unslothai/unsloth/issues/22281) |

---

## 5. 稳定性与回归问题

### 严重 — 崩溃 / 静默失败

| Issue | 严重程度 | 状态 | 参考 |
|---|---|---|---|
| **#22180** — Studio 2026.12.4 注入的 `--spec-draft-type-k q8_0` 导致 Strix Halo（gfx1151）Vulkan 崩溃（0xC0000005） | 🔴 严重 | 待处理，10 条评论 | [#22180](https://github.com/unslothai/unsloth/issues/22180) |
| **#21244** — RoPE kernel 中的 XPU bf16 FMA 在 Intel LTS 驱动上静默终止训练进程（exit code 8） | 🔴 严重 | 待处理，2 条评论 | [#21244](https://github.com/unslothai/unsloth/issues/21244) |
| **#22537** — Desktop 在 Apple M1 上启动时崩溃循环，问题发生在 MPS BF16 能力检测阶段 | 🔴 严重 | 待处理，3 条评论 | [#22537](https://github.com/unslothai/unsloth/issues/22537) |

### 高 — 功能性回归

| Issue | 严重程度 | 状态 | 参考 |
|---|---|---|---|
| **#22358** — 2026.12.5 中 `Auto` context length 在"Keep multiple models loaded: Always"模式下拒绝多模型加载 | 🟠 高 | 待处理，5 条评论 | [#22358](https://github.com/unslothai/unsloth/issues/22358) |
| **#22281** — Windows 多 GPU GGUF 解码速度降低约 12 倍（见 §4） | 🟠 高 | 待处理，4 条评论 | [#22281](https://github.com/unslothai/unsloth/issues/22281) |

### 中等 / 边界情况（节选）

| Issue | 摘要 | 参考 |
|---|---|---|
| #22399 | Windows AMD Strata 加载 Qwen4-35B-A3B 后以 CP932 编码错误退出 | [#22399](https://github.com/unslothai/unsloth/issues/22399) |
| #22265 | Strata 无法加载 Qwen4-35B-A3B-GGUF UD-Q4_K_XL | [#22265](https://github.com/unslothai/unsloth/issues/22265) |
| #22264 | 尽管 pyproject.toml 设置了上限约束，Transformers 5.18 仍不兼容 | [#22264](https://github.com/unslothai/unsloth/issues/22264) |
| #22638 | `--lora-scaled` 格式化不当导致 llama.cpp 兼容性问题 | [#22638](https://github.com/unslothai/unsloth/issues/22638) |
| #21869 | `fast_lora`：并行 block `hidden_states` 覆盖，2D/3D view 失败 | [#21869](https://github.com/unslothai/unsloth/issues/21869) |

### 近期已关闭（积极信号）

| Issue | 解决方案 | 参考 |
|---|---|---|
| #6305 | 已修复具有视觉能力模型的图片附件功能 | [#6305](https://github.com/unslothai/unsloth/issues/6305) |
| #22306 | Desktop 中 Web 搜索功能已修复（CLI workaround 可用） | [#22306](https://github.com/unslothai/unsloth/issues/22306) |
| #21920 | 搜索会话工具仅在 UI "Tools" 选项启用时可用 | [#21920](https://github.com/unslothai/unsloth/issues/21920) |

---

## 6. 对应用开发者的影响

1. **现在就部署 Qwen4 用于生产推理** — v0.1.932-beta 为 MoE 长文本工作负载带来了跨平台加速。如果你使用 GGUF 变体，这个升级值得关注。

2. **在 #22281 修复前，避免在 Windows 上使用多 GPU GGUF**。P8 电源状态问题会导致约 12 倍的吞吐量下降；建议回退到单 GPU 或使用 Linux。

3. **暂缓 Intel XPU bf16 微调** — RoPE kernel 会静默退出（exit code 8）且无任何 traceback。如果必须进行 XPU 训练，请显式监控非零退出码。

4. **Apple M1 用户**在 #22537（MPS BF16 检测崩溃循环）修复前不应升级到最新 beta 版本。

5. **2026.12.5 中 Auto context 的多模型加载功能已损坏**（#22358）。如果你的工作流依赖同时保持多个 GGUF 模型在内存中，请锁定到 2026.12.3 或更早版本。

6. **Characters 和 Remote Unsloth** 是本版本的新功能；如果你的架构涉及多用户或分布式部署，Remote Unsloth 功能可能减少自定义网关逻辑的需求。

7. **长时间运行的导出任务现在已支持页面刷新后恢复**（PR #22685 已合并）。如果你需要导出大型 checkpoint，可以在导出页面进行其他操作而不会丢失进度。

</details>

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*
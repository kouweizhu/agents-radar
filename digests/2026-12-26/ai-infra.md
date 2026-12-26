# AI 基础设施日报 2026-12-26

> 生成时间: 2026-12-26 02:35 UTC | 覆盖项目: 6 个

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## 横向对比

<think>The user wants me to translate the entire English technical report into Simplified Chinese. Let me go through it carefully and translate it while maintaining all the formatting, tables, code references, project names, etc.

I need to:
1. Keep all markdown structure exactly the same
2. Keep URLs, project names, version tags, issue/PR numbers, file paths as-is
3. Use natural technical Chinese register
4. Translate all English text to Simplified Chinese
5. Output ONLY the translation, no preamble or explanation

Let me translate section by section.

Note: For tables, I need to keep the column alignment rows (|:--| etc.) as-is.

Let me translate this carefully.
</think>


# AI Inference Infrastructure — Cross-Project Digest
**日期：** 2026-12-26 | **范围：** vLLM · SGLang · llama.cpp · Ollama · LiteLLM · Unsloth

---

## 1. 生态系统总览

AI 基础设施栈正进入一个整合阶段，多后端支持碎片化是当前最突出的挑战。本次调研覆盖的六个项目共同代表了 Serving、Runtime、Gateway 和 Fine-tuning 的全栈能力——它们都在同步扩展 NVIDIA CUDA 以外的硬件支持，同时为下一代 Agent 化工作负载夯实 KV Cache 基础设施。Qwen4 MoE 是各推理引擎的核心竞争焦点，DeepSeek-V4.1 是多模态与训练优化的试验场，而量化精度战争已从 FP8 转向 NVFP4/MXFP4，成为 MoE 效率的新基准。同时，LiteLLM 的网关层和 Unsloth 的训练层都表明，业界已将 Agent 原生特性——持续推理、工具调用路由、会话级状态——视为一等产品需求，而非事后补丁。

---

## 2. 活跃度对比

| 项目 | 发布（24h） | 更新的 Issue | 更新的 PR | 核心驱动力 |
|---------|:--------------:|:--------------:|:-----------:|------------|
| **vLLM** | **v0.36.0** ✅ | ~20 tracked | ~20 merged | KV Offloading、Qwen4 MoE 跨后端 |
| **SGLang** | 无 | 19 | 50 | 多后端适配、工具解析器 |
| **llama.cpp** | 无（仅 dev） | ~15 | ~15 | SYCL XMX 收尾、Vulkan 修复 |
| **Ollama** | 无 | 19 | 50 | 内存核算、CLI 重构 |
| **LiteLLM** | 无 | 34 | 500 | 安全修复、支出日志、MCP 网关 |
| **Unsloth** | 无 | 35 | 500 | LoRA NVFP4/MXFP4 修复、DeepSeek-V4.1 训练优化 |

**观察：**
- **vLLM** 是今日唯一发布标签版本的项目，承载了最大的跨项目特性增量（Qwen4 MoE、三后端支持、Amazon-FMR Ergo、RL 框架兼容性）。1,055 次提交的发版周期体现了持续的高开发强度。
- **LiteLLM 和 Unsloth** 的原始活动量最高（各 500 个 PR），这与它们作为高层编排和训练层的定位一致——小颗粒贡献在此快速累积。
- **SGLang、Ollama 和 llama.cpp** 处于版本周期中段，以 bug 修复和后端适配为主，暂无新版本发布。

---

## 3. 模型支持竞赛

| 模型 / 架构 | vLLM | SGLang | llama.cpp | Ollama | Unsloth | 领先者 |
|----------------------|:----:|:------:|:---------:|:------:|:-------:|--------|
| **Qwen4 MoE** | ✅ 全覆盖（NVIDIA + ROCm + XPU） | 🟡 部分（MLU） | 🟡 OpenCL prefill 优化 | 🟡 Q4XS 申请已提交 | 🟡 训练优化 | **vLLM** |
| **DeepSeek-V4.1** | 🟡 TP-无关 offloading | ✅ Ascend NPU 图像支持 | 🟡 训练优化 | — | ✅ 梯度检查点修复 | **SGLang / Unsloth** |
| **GLM-5.4** | 🟡 Qwen4 配方 | ✅ MI350X MXFP4 | — | — | — | **SGLang** |
| **Qwen3.5 VL** | 🟡 ViT CUDA Graphs | ✅ DFlash MRoPE | — | — | — | **SGLang** |
| **FLUX.3 klein** | — | — | — | — | ✅ RTX 40 INT8 | **Unsloth** |
| **Ling 3.3 Flash** | — | — | — | — | 🟡 功能申请中 | **Unsloth** |
| **Amazon-FMR Ergo** | ✅ NVIDIA + AMD MI | — | — | — | — | **vLLM** |
| **Molmo2** | ✅ Encoder CUDA Graphs | — | — | — | — | **vLLM** |

**结论：** vLLM 在 Qwen4 MoE 覆盖的硬件广度上领先。SGLang 在异构后端推进上最为激进（Ascend NPU、Cambricon MLU、T-Head PPU、Apple Silicon）。llama.cpp 是唯一通过原生 CANN/AscendC 构建路径提供有意义的 Ascend NPU 支持的项目。Unsloth 是唯一针对 DeepSeek-V4.1 进行训练优化适配的项目。Ollama 的模型支持主要依赖社区驱动的 GGUF 导入，与一等原生集成存在代差。

---

## 4. 性能前沿

### 优化工作的聚焦点

| 优化领域 | 活跃项目 | 强度 |
|---------------------|:---------------:|:---------:|
| **KV Offloading** | vLLM, SGLang | 🔴 关键聚焦点 |
| **量化（NVFP4/MXFP4）** | vLLM, SGLang, Unsloth, llama.cpp | 🔴 活跃推进 |
| **投机 / RL Batching** | vLLM, SGLang | 🟠 高强度 |
| **多后端（ROCm, XPU, MLU, NPU）** | 所有项目 | 🟠 高强度 |
| **CUDA Graph / JIT Kernel** | vLLM, llama.cpp | 🟡 持续推进 |
| **MoE Kernel 效率** | 所有推理引擎 | 🟡 持续推进 |
| **调度器优化** | vLLM, SGLang, llama.cpp | 🟡 持续推进 |
| **会话 / Agent KV 复用** | vLLM | 🟡 早期阶段 RFC |
| **工具调用解析** | vLLM, SGLang, Ollama, LiteLLM | 🟡 持续进行 |
| **本地运行时内存** | Ollama, llama.cpp, Unsloth | 🟡 持续进行 |

### 核心发现

**KV Offloading 是竞争最激烈的赛道。** vLLM 围绕 offloading 的 20+ 开放 issue 和 PR 代表了整个生态系统中集中度最高的优化工作。焦点已从"offloading 能不能用"转向"能不能做到零开销"——TP-无关 Layout、HiSparse 混合模型、Mooncake P2P 点对点传输、holemiss 修复策略同期并行开发。SGLang 落后一步但有可比的 prefill/decode 解耦工作。

**量化进入新阶段。** 从 FP8 向 NVFP4/MXFP4（4位块浮点）的迁移在各推理引擎中同步展开。llama.cpp 的 SYCL XMX 补全使 Intel GPU 能高效运行这些格式。vLLM 的 EPLB 扩展支持 packed MXFP4/NVFP4 后端，扫除了量化路径的最后障碍。SGLang 的 GLM-5.4 MI350X MXFP4 配方表明 AMD 已入局。

**投机解码走向生产。** vLLM 的 RL 框架兼容性工作（P3M、OpenRLHF、veRL）、自适应批次准入、以及调度器 skip-speculative-padding 优化，表明投机解码已从研究走向基础设施。SGLang 的 AMD n-gram spec-dec 修复说明这一趋势延伸到了非 NVIDIA 后端。

**llama.cpp 内核层面工作加速。** 今日 9 次提交包含 SYCL XMX 稠密反量化（Intel 数据中心 GPU 潜在 2–4× 加速）、OpenCL Qwen4 prefill 内核、以及 CONCAT 内核 launch 次数减少 64 倍。这印证了 llama.cpp 作为非 CUDA 硬件默认运行时的定位。

---

## 5. 分层定位

```
┌─────────────────────────────────────────────────────────────────────────┐
│  GATEWAY / 编排层                                                         │
│  LiteLLM ────────────────────────────────────────────────────────────── │
│  抽象 100+ 提供商为 OpenAI 兼容 API；预算、路由、护栏、MCP 网关、可观测性。  │
│  自身不包含推理引擎。                                                      │
│                                                                         │
│  训练 / 微调层                                                            │
│  Unsloth ────────────────────────────────────────────────────────────── │
│  基于 llama.cpp + HuggingFace 的 LoRA/全量微调；Studio UI；多卡 FSDP2；   │
│  NVFP4/MXFP4 适配器训练；Agent 中推理能力的持续保持。                      │
│                                                                         │
│  本地运行时                                                               │
│  Ollama ──────── llama.cpp ───────────────────────────────────────────  │
│  面向终端用户。下载 GGUF 模型，本地运行。Ollama 封装 llama.cpp 提供易用    │
│  API 和 CLI。强调零配置体验。                                             │
│                                                                         │
│  推理引擎（Serving 层）                                                   │
│  vLLM ──────── SGLang ────────────────────────────────────────────────  │
│  高吞吐生产级 Serving。两项目均编译支持 CUDA/SYCL/ROCm/XPU 后端。         │
│  SGLang 额外提供 RadixAttention、DSP、Pipeline DSL。                     │
│  vLLM 聚焦原始吞吐和 offloading；SGLang 聚焦灵活性和 DSL。               │
└─────────────────────────────────────────────────────────────────────────┘
```

| 层级 | 主要项目 | 核心差异化点 |
|-------|-----------------|-------------------|
| **Gateway** | LiteLLM | 提供商抽象、预算管理、可观测性 |
| **训练 / 微调** | Unsloth | 速度（比 HF 快 2–5×）、NVFP4/MXFP4 训练、Studio 用户体验 |
| **本地运行时** | Ollama + llama.cpp | llama.cpp 是引擎；Ollama 是分发层 |
| **推理引擎** | vLLM + SGLang | vLLM = 吞吐和 offloading 深度；SGLang = 灵活性和 DSL |

**决策者关键洞察：** 这些项目并非传统意义上的竞品——它们位于相邻层级且日益相互依赖。Unsloth 微调的 GGUF 模型由 Ollama 部署。LiteLLM 代理 vLLM 和 SGLang 两个后端。llama.cpp 是 Ollama 的底层运行时，也是 Unsloth 训练的基础。某一层的决策会约束或赋能其他层级的能力。

---

## 6. 趋势信号

### 应用与 Agent 开发者值得关注的方向

#### 🔴 高优先级信号

**1. Agent 化 KV 基础设施正在进入生产引擎。**
vLLM 关于会话感知 KV 提示（#52113）和统一存储准入（#76227）的 RFC 并非学术性质——它们直接针对现代 Agent 应用中定义的多轮对话、工具调用、分支推理等工作负载模式。"单轮推理的 KV 缓存"与"50 轮 Agent 追踪的 KV 缓存"之间存在巨大鸿沟，vLLM 正在弥合这一差距。运行长时程 Agent 的团队应密切关注这些 RFC，并考虑提供自身工作负载特征以影响准入 API 的设计方向。

**2. 多后端支持对生产基础设施而言已不再是可选项。**
今日同时可见 AMD ROCm（vLLM、SGLang、llama.cpp）、Intel XPU（vLLM、llama.cpp）、Cambricon MLU（SGLang）、Ascend NPU（SGLang、llama.cpp）和 T-Head PPU（SGLang）的并行开发。仅限 NVIDIA 的基础设施团队应将多后端测试纳入 2026 年的必要项，而非远期规划。硬件多样化的驱动力来自成本（MI350X、Intel 数据中心 GPU）、地域（中国市场 Ascend）和专业化（特定 MoE 模式的 MLU）。

**3. 量化正从 FP8 演进到 NVFP4/MXFP4。**
新一代 MoE 模型（Qwen4 MoE、GLM-5.4、Ling 3.3）围绕 NVFP4 和 MXFP4 精度设计，而非 FP8。所有推理引擎正在竞相支持这些格式。团队应开始将 NVFP4 评估为新部署的标准精度——基于 FP8 的优化工作可能比预期更快过时。

**4. RL 后训练基础设施正在嵌入 Serving 层。**
vLLM 的 RL 框架兼容性工作（P3M、OpenRLHF、veRL）和 rollout 批次自适应准入（#68546）表明，推理 Serving 与训练数据生成之间的边界正在模糊。如果你的基础设施同时承担训练和推理，vLLM 有望成为双重角色的候选方案。

#### 🟠 中优先级信号

**5. 工具调用解析在各层仍然脆弱。**
vLLM（SGLang thinking 预算泄漏、LFM2.5 重复工具体、DeepSeek DSML 自闭合标签）、SGLang（k2_horizon JSON 格式、gpt-oss 点分隔命名、reasoning effort 空内容）和 Ollama（Inkling 2 Mini 停止词表）的工具解析器活跃 bug 数量代表了一个系统性质量问题。任何依赖结构化工具调用的 Agent 应用都应实现健壮的解析降级方案，不应对任何模型或引擎组合输出的标记正确性抱有信心。

**6. 本地和边缘推理的生产级工具链正在成熟。**
Ollama 的内存核算修复（VRAM 报告、更新流式推送）、llama.cpp 的 Intel 数据中心 GPU SYCL XMX 补全、以及 Unsloth 面向不可编译 PC 的 INT8 加载，共同指向一个正在成熟的边缘推理栈。"本地演示"与"本地生产"之间的差距正在快速收窄。

**7. vLLM 热重载和弹性推理接近落地。**
在线引擎重配置（#73184）、CUDA Graph 生命周期管理（#77119）和 gRPC 环回Serving（#71356）的组合，意味着 vLLM 正在接近生产级 Kubernetes 部署所需的弹性Serving能力。这将消除 vLLM 在生产环境中一个最长期的操作痛点。

---

## 汇总表

| 信号 | 影响项目 | 预期时间 | 行动项 |
|--------|------------------|-----|--------|
| Agent KV 复用 API | vLLM | 2026 Q1–Q2 | 参与 RFC 讨论；梳理多轮工作负载特征 |
| NVFP4/MXFP4 成为标准精度 | 所有推理引擎 | 2026 Q1 | 审计现有 FP8 流水线；规划迁移路径 |
| 多后端生产就绪 | 所有项目 | 2026 持续推进 | 将 AMD ROCm / Intel XPU 纳入 CI 矩阵 |
| 工具调用解析稳定性 | vLLM, SGLang, Ollama | 2026 Q1 | 实现客户端工具调用校验 |
| 弹性Serving（vLLM 热重载） | vLLM | 2026 Q1–Q2 | 评估零停机部署可行性 |
| RL Serving 内嵌 vLLM | vLLM | 2026 Q2 | 若运行 RL 训练，评估 rollout 基础设施 |
| Ascend NPU 支持 | SGLang, llama.cpp | 2026 Q1 | 规划中国市场推理栈 |
| 本地推理生产工具链 | Ollama, llama.cpp, Unsloth | 2026 Q1 | 评估端侧 Agent 部署方案 |

---

*跨项目摘要汇编自 github.com/vllm-project/vllm、github.com/sgl-project/sglang、github.com/ggml-org/llama.cpp、github.com/ollama/ollama、github.com/BerriAI/litellm 及 github.com/unslothai/unsloth，时间戳：2026-12-26。*

---

## 各项目详细报告

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

<think>The user wants me to translate the vLLM Daily Digest from English to Simplified Chinese. I need to:

1. Output ONLY the translation, no preamble or explanation
2. Preserve all Markdown structure exactly
3. Keep URLs, numbers, dates, issue references as-is
4. Keep technical terms, project names, version tags in original form
5. Use natural technical Chinese register

Let me translate section by section carefully.
</think>


# vLLM 每日摘要 — 2026-12-26

---

## 1. 今日要闻

v0.36.0 正式发布，包含 1,055 次提交、427 位贡献者（其中 107 位首次贡献），并带来了跨 NVIDIA、AMD ROCm 和 Intel XPU 全后端的 Qwen4 MoE 支持，同时新增 RedHat NVFP4 和 DGX Spark 部署配方。社区持续在 KV 卸载基础设施上发力，多个 PR 致力于实现零开销的 OffloadingConnector 及 Agentic 工作负载的统一存储准入；与此同时，新 RFC（#77119）提议为 Model Runner V2 正式定义 CUDA Graph 生命周期管理，以支持热重载和弹性扩缩容。

---

## 2. 版本发布与破坏性变更

| 版本 | 主要变更 |
|------|----------|
| **v0.36.0** | 1,055 次提交；107 位首次贡献者。Qwen4 MoE 支持（NVIDIA、AMD ROCm、Intel XPU）；Amazon-FMR Ergo 支持；新增 RedHat NVFP4 和 DGX Spark 部署配方（#71659、#71866、#60650、#74366）。 |

*过去 24 小时内无破坏性 API 变更报告。*

---

## 3. 新模型与硬件支持

### 新增模型支持
- **Qwen4 MoE** — 多头专家架构，现已支持所有主流后端（[#71659](https://github.com/vllm-project/vllm/pull/71659)、[#71866](https://github.com/vllm-project/vllm/pull/71866)、[#60650](https://github.com/vllm-project/vllm/pull/60650)、[#74366](https://github.com/vllm-project/vllm/pull/74366)）
- **Amazon-FMR Ergo** — 新增 NVIDIA 和 AMD MI 后端支持
- **GLM-5.3-Flash** — 新增 Hygon BW1100 8× 通道 FP8 W8A8 配方（[#77814](https://github.com/vllm-project/vllm/pull/77814)）
- **Molmo2** — 新增图像编码器 CUDA Graph 支持（[#72510](https://github.com/vllm-project/vllm/pull/72510)）

### 后端 / 硬件更新
| 领域 | 更新内容 |
|------|----------|
| **ROCm** | DeepSeek-V4/V4.1 K Cache Gather 内核改为以 `(workers, requests)` 网格启动，避免 MI350X 上不均匀提示词导致的单 Die 瓶颈（[#77962](https://github.com/vllm-project/vllm/pull/77962)） |
| **Intel XPU** | 已在 Qwen4 MoE 发布说明中明确支持 |
| **Hygon** | BW1100 8× 通道 FP8 W8A8 已加入模型分类（[#77814](https://github.com/vllm-project/vllm/pull/77814)） |

### 量化
- **EPLB for Packed MXFP4 / NVFP4** — 此前被排除在 EPLB 能力声明之外的后端现已启用（[#77417](https://github.com/vllm-project/vllm/pull/77417)）

---

## 4. 性能与优化

### 已合并
| PR | 描述 | 影响 |
|----|------|------|
| [#77962](https://github.com/vllm-project/vllm/pull/77962) | DeepSeek-V4/V4.1 K Cache Gather：workers 优先的网格启动方式 | 消除不均匀提示词在 MI350X 上的 prefill 卡顿 |
| [#77831](https://github.com/vllm-project/vllm/pull/77831) | HiSparse 在 `DeepseekV32Attention` 中每层调用 `finish_kv_update()` | 叠 prefill mirroring 阶段，减少 host mirroring 延迟 |
| [#73567](https://github.com/vllm-project/vllm/pull/73567) | Core：在异步调度下等待进行中的输出而非自我抢占 | 消除异步调度竞争条件下的虚假抢占 |
| [#69887](https://github.com/vllm-project/vllm/pull/69887) | Scheduler：跳过单 token 新提示词及混合批次的投机填充 | 降低投机解码中的算力浪费 |
| [#72510](https://github.com/vllm-project/vllm/pull/72510) | Molmo2 编码器 CUDA Graph 支持 | 支持多模态编码器的全图像跨度图捕获 |
| [#77963](https://github.com/vllm-project/vllm/pull/77963) | Benchmark：FP8 Reshape-and-Cache 基准测试中避免 FP16 中转 | 在 32 GiB 目标设备上减少 64 GiB 的冗余分配 |

### 进行中（开放 RFC / 追踪 Issue）
| Issue | 主题 | 目标 |
|-------|------|------|
| [#77119](https://github.com/vllm-project/vllm/issues/77119) | Model Runner V2 中的 CUDA Graph 生命周期 | 为弹性 EP、热重载、启动校准定义正式的重新捕获 API |
| [#77160](https://github.com/vllm-project/vllm/issues/77160) | OffloadingConnector 零开销 | 空闲 connector 无可测量影响；存储路径无延迟损耗 |
| [#73184](https://github.com/vllm-project/vllm/issues/73184) | 引擎热重配置：热重载与计划热重启 | 消除大模型数分钟的重启耗时 |
| [#52113](https://github.com/vllm-project/vllm/issues/52113) | Agentic 工作负载的会话感知 KV Cache 提示 | 允许应用引导缓存复用（工具等待、分支完成、前缀共享） |
| [#76227](https://github.com/vllm-project/vllm/issues/76227) | Agentic / 多轮工作负载的统一存储准入 | 在多轮轨迹中，准入策略比淘汰策略更关键 |
| [#68546](https://github.com/vllm-project/vllm/issues/68546) | KV 压力下 RL Rollout Batch 的自适应准入 | KV 头量不足时自动拒绝批次 |

### KV 卸载（活跃开发中）
- **TP-agnostic KV 卸载** — 规范布局支持追踪于 [#61886](https://github.com/vllm-project/vllm/issues/61886)；物理布局支持追踪于 [#63718](https://github.com/vllm-project/vllm/issues/63718)
- **HiSparse + KV 卸载** — 混合模型 GPU 淘汰后的前缀缓存（[#73859](https://github.com/vllm-project/vllm/issues/73859)）；D2H Host KV DMA 现使用 CUDA 设备指针（[#77684](https://github.com/vllm-project/vllm/pull/77684)）
- **卸载命中钳制** — Bugfix：确保记录的命中数仅反映 Core 采纳的 token（[#77624](https://github.com/vllm-project/vllm/pull/77624)）
- **解码检查点保留** — 抢占恢复后，解码检查点现可参与完成时存储（[#77526](https://github.com/vllm-project/vllm/pull/77526)）
- **Mooncake P2P** — 模块化架构重构提案，拟将 5,602 行的单体 connector 拆分（[#62243](https://github.com/vllm-project/vllm/issues/62243)）
- **Holemiss** — 可选的 KV 加载失败策略：修复缺失状态而非完整重放（[#65172](https://github.com/vllm-project/vllm/issues/65172)）

---

## 5. 稳定性与回归问题

| 严重度 | Issue | 描述 | 状态 |
|--------|-------|------|------|
| **🔴 高** | [#39697](https://github.com/vllm-project/vllm/issues/39697) | Qwen3.5 `thinking_token_budget` 导致 `reasoning_end_str` 泄漏到 `content` 字段 | 开放 |
| **🔴 高** | [#77749](https://github.com/vllm-project/vllm/issues/77749) | Qwen4-35B-A3B BF16 即使对纯色图像也产生错误的视觉理解 | 开放；Transformers 正常 |
| **🔴 高** | [#77892](https://github.com/vllm-project/vllm/issues/77892) | DeepSeek-V4 丢失自闭合 `<｜DSML｜invoke name="submit"/>` 工具调用 | **修复 PR：** [#77958](https://github.com/vllm-project/vllm/pull/77958) |
| **🔴 高** | [#49238](https://github.com/vllm-project/vllm/issues/49238) | P/D 分解场景下 prefill pod 重启后 decode 端 NIXL `loadRemoteMD` 段错误 | 开放 |
| **🟡 中** | [#76676](https://github.com/vllm-project/vllm/issues/76676) | 推理解析器激活时，工具调用参数中的字面 `</think>` 被删除（Qwen3、GLM-4.7 等） | 开放 |
| **🟡 中** | [#58147](https://github.com/vllm-project/vllm/issues/58147) | Qwen3 解析器将模型引用格式的工具调用标记转换为真正的工具调用 | 开放 |
| **🟡 中** | [#67513](https://github.com/vllm-project/vllm/issues/67513) | `max_tokens` 截断工具调用时，非流式解析器对内容判定不一致 | 开放 |
| **🟡 中** | [#76426](https://github.com/vllm-project/vllm/issues/76426) | Lazy SimpleCPUOffload 自 #74537 起在空闲引擎上持续复制 block | 开放 |
| **🟡 中** | [#77096](https://github.com/vllm-project/vllm/issues/77096) | `method="draft_model"` 部分接受后 GDN 草稿模型状态未回滚 | 开放 |
| **🟡 中** | [#70701](https://github.com/vllm-project/vllm/issues/70701) | ExllamaLinearKernel / gptq_gemm：`in_features % 32 != 0` 时未初始化共享内存及越界 | **已关闭** |
| **🟡 中** | [#70729](https://github.com/vllm-project/vllm/pull/70729) | CPU：权重重载静默返回未量化 MoE 和 AMX MLA 的错误输出 | **开放 PR** |
| **🟡 中** | [#77961](https://github.com/vllm-project/vllm/pull/77961) | LFM2.5 工具调用在 `<｜tool_call_end｜>` 作为内容流式输出后重复 | **开放 PR**（修复 #77954） |
| **🟡 中** | [#77935](https://github.com/vllm-project/vllm/pull/77935) | `<steptml:parameter>` 内的 Step3 结构标记被错误解析 | **开放 PR**（修复 #77924） |
| **🟡 中** | [#71521](https://github.com/vllm-project/vllm/issues/71521) | `get_device_attribute` 仅缓存首次调用，ROCm 上返回过期值 | **已关闭** |

---

## 6. 对应用开发者的影响

### 立即行动项
1. **升级至 v0.36.0** — 如果你服务 Qwen4 MoE 或使用 RL 后训练流程，此版本包含新的 Qwen4 支持和 RL 框架兼容性工作（追踪于 #68777）。

2. **应用 PR #77958** — 若使用 DeepSeek-V4/V4.1 工具调用，存在一个回归问题导致自闭合 `<｜DSML｜invoke>` 标签被静默丢弃。修复 PR 已开放，即将合入。

3. **监控 Qwen4-35B-A3B 视觉理解能力** — 当前存在活跃的正确性 bug（[#77749](https://github.com/vllm-project/vllm/issues/77749)），BF16 推理在图像输入上产生错误输出。若依赖此模型变体，考虑暂用早期 checkpoint 或关注修复进展。

4. **检查 Qwen3.5 的 `thinking_token_budget` 用法** — `reasoning_end_str` 标记可能错误泄漏到 `content` 字段（[#39697](https://github.com/vllm-project/vllm/issues/39697)），可能破坏 Agentic 流程中的下游 JSON 解析。

### 中期机遇
- **Agentic KV 复用** — 会话感知 KV 提示（[#52113](https://github.com/vllm-project/vllm/issues/52113)）和统一存储准入（[#76227](https://github.com/vllm-project/vllm/issues/76227)）的 RFC 正在积极讨论中。如果你运行多轮或工具调用类工作负载，参与这些讨论将影响最终 API 设计。

- **RL 训练 Serving** — 自适应 Batch 准入（[#68546](https://github.com/vllm-project/vllm/issues/68546)）和辅助输出的固定内存拷贝（[#77535](https://github.com/vllm-project/vllm/pull/77535)）均在进行中，目标是提升 vLLM × RL Rollout 效率。RL Rollout Batch 的内存开销和吞吐量预计将改善。

- **热重载渐近成熟** — 引擎热重配置（[#73184](https://github.com/vllm-project/vllm/issues/73184)）将消除大模型数分钟的重启周期。如果你运行大型在线模型，这将显著提升运维灵活性。

- **gRPC 网关回环** — GrpcLlm 补全后（[#71356](https://github.com/vllm-project/vllm/issues/71356)），`--remote-generation-url` 可实现无状态 Sidecar 部署。如果你围绕 vLLM 构建网关基础设施，这直接相关。

---

*摘要基于 vLLM 项目数据生成 • v0.36.0 发布版 • 2026-12-26*

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to translate it naturally while preserving all the Markdown structure, URLs, code references, etc. Let me translate it carefully.
</think>



# SGLang 日报 — 2026-12-26

## 1. 今日要闻

过去 24 小时，SGLang 生态持续扩展，多后端支持成为主要驱动力：MLU（寒武纪）MoE 运行器和 all-to-all 后端已合入 (#61552)，DeepSeek-V4.1 图像输入现已支持 Ascend NPU (#59860)，Intel XPU RFC (#46520) 则规划了基于 SSD 层级的 iGPU offload  lookahead expert 调度方案。稳定性方面，一个影响 scheduler `add_input_logprob_return_values` 断言的关键 bug 被报告 (#57059)，此外多个工具解析器回归问题可能对 agent 工作负载产生影响。

---

## 2. 版本发布与破坏性变更

过去 24 小时内无新版本发布。项目当前基于 `main` 分支。

---

## 3. 新模型与硬件支持

| 领域 | 项目 | 详情 | PR/Issue |
|------|------|---------|----------|
| **NPU (Ascend)** | DeepSeek-V4.1 图像输入 | 启用多模态图像请求；支持原生 BF16 vision path，无需可选 vision 算子 | [#59860](https://github.com/sgl-project/sglang/pull/59860) |
| **NPU (Ascend)** | DeepSeek-V4.1 decoder 尾图 | 支持带 prefill context parallelism 的有限 replay；堆叠式 PR | [#59816](https://github.com/sgl-project/sglang/pull/59816) |
| **MLU (寒武纪)** | MoE runner + all-to-all 后端 | 添加非量化的 BF16 expert 支持；适用于 DeepSeek-V3.2、GLM-5.3 | [#61552](https://github.com/sgl-project/sglang/pull/61552) |
| **MLU (寒武纪)** | KDA projection 的 W8A8 INT8 | Ascend 上 GLM-5.3 的在线量化 | [#58809](https://github.com/sgl-project/sglang/pull/58809) |
| **AMD (MI350X)** | GLM-5.4 MXFP4 配方 | MXFP4 W4A4 路由 expert（GPTQ 校准）；MI350X 上的 GLM-5.4 | [#61236](https://github.com/sgl-project/sglang/pull/61236) |
| **AMD (MI350X)** | Llama-3.1-8B o_proj BF16 GEMM | gfx942 decode batch size 的预编译 kernel；1.34–1.55x 加速 | [#60359](https://github.com/sgl-project/sglang/pull/60359) |
| **Intel XPU** | RFC：分页 Expert LES + SSD 层 | Lookahead Expert Scheduling；通过 SSD 实现 iGPU 单卡 MoE offload | [#46520](https://github.com/sgl-project/sglang/issues/46520) |
| **T-Head PPU** | 一级 SAIL 支持路线图 | 目标设备： Zhenwu 810/810E/M890P | [#37519](https://github.com/sgl-project/sglang/issues/37519) |
| **Apple Silicon** | 路线图（2026 年 Q2） | 初始路线图已发布，欢迎贡献者 | [#19137](https://github.com/sgl-project/sglang/issues/19137) |
| **寒武纪 MLU** | 后端路线图 | 计划支持 MLU 后端 | [#45615](https://github.com/sgl-project/sglang/issues/45615) |

---

## 4. 性能与优化

| 类别 | 描述 | PR/Issue |
|----------|-------------|----------|
| **Scheduler D2H 拷贝** | 降低每次 decode 步的 host CPU 开销；消除每步 pinned memory 查询和 profiler 开销 | [#60604](https://github.com/sgl-project/sglang/pull/60604) |
| **Diffusion (MOVA)** | 双塔 DiT 的 Fused QK-RoPE、GELU、跨块 norm/residual kernel | [#61624](https://github.com/sgl-project/sglang/pull/61624) |
| **MoE 原子操作** | 对 `ep_scatter` slot 计数器放宽原子性约束（MUSA 后端除外） | [#60231](https://github.com/sgl-project/sglang/pull/60231) |
| **Prefill/decode 解耦** | 将 prefill chunk size 与 decode block size 解耦；长 prefill 优化 | [#31586](https://github.com/sgl-project/sglang/pull/31586) |
| **JIT kernel** | 修复 CUDA 12.x 和 13.5 工具链下的编译问题（缺失 `<cassert>`、ptx 问题） | [#49887](https://github.com/sgl-project/sglang/pull/49887) |
| **Load snapshot** | 新增 prefill attention 对数量和 attention-DP gang decode 时刻信息 | [#61327](https://github.com/sgl-project/sglang/pull/61327) |
| **RTX PRO 6000 Blackwell** | 追踪 SM120 变体的 kernel 配置和服务配置 | [#60660](https://github.com/sgl-project/sglang/issues/60660) |
| **GLM-5.4 pipeline** | 单卡 pipeline stages 可裁剪循环区域 | [#61696](https://github.com/sgl-project/sglang/pull/61696) |
| **DFlash MRoPE** | 多模态目标（Qwen3-VL）的 Multi-RoPE 支持 | [#61672](https://github.com/sgl-project/sglang/pull/61672) |

---

## 5. 稳定性与回归问题

| 严重程度 | 问题 | 概述 | 修复 PR |
|----------|-------|---------|--------|
| **🔴 高** | Scheduler 断言失败 (#57059) | 在高负载 chunked-prefill 批次中运行 echo+logprobs 时，`add_input_logprob_return_values` 触发 `AssertionError`（Qwen3.5-4B）。长度计数不匹配。 | — |
| **🔴 高** | CUDA graph 弱引用复用 (#37606) | 可中断 CUDA graph 在 bucket 间复用弱引用中断输入 → greedy 输出错误 / prefill IMA。 | — |
| **🔴 高** | Hybrid cache token 恢复异常 (#51901) | 相同请求在 `--hybrid-cache-checkpoints-level 2` 下，当 decode 跨越 Mamba 追踪边界时恢复 0 个 token。 | — |
| **🔴 高** | MoE 双流覆盖 (#51990) | 双流 MoE block 在一个 stream 上读取输入时，triton runner 在另一个 stream 上覆盖了它。 | — |
| **🟠 中** | k2_horizon 工具调用丢失 (#61689) | `tool_call_format: "json"` 导致大量调用以纯 `content` 返回。 | [#61697](https://github.com/sgl-project/sglang/pull/61697) |
| **🟠 中** | k2_horizon reasoning 内容为空 (#61680) | 低/中等 reasoning effort 返回空的 `content`；答案埋在 `reasoning_content` 中。 | — |
| **🟠 中** | gpt-oss 解析器截断工具名 (#61614) | 带点号的工具名（如 `weather.get`）被截断为最后一段。 | — |
| **🟠 中** | MoE kernel 丢失尾列 (#56394) | `compute_identity_kernel` / `zero_experts_compute_triton` 在 `hidden_dim % 256 != 0` 时静默丢失列。 | — |
| **🟠 中** | Pixtral 像素值不匹配 (#61704) | Mistral-common grid 与 HuggingFace `PixtralImageProcessor` 不一致导致 `pixel_values` 不匹配。 | [#61704](https://github.com/sgl-project/sglang/pull/61704) |
| **🟠 中** | 辅助结果损坏 (#61703) | 在 `maybe_execute_in_parallel` 期间释放辅助结果可能损坏 CUDA 计算。 | — |
| **🟡 低** | Poolside 字面量 wire tag (#61568) | `PoolsideV1Detector` 错误地分割了包含 `</arg_value>` 的参数。 | [#61568](https://github.com/sgl-project/sglang/pull/61568) |
| **🟡 低** | AMD n-gram 采样 (#61709) | Spec decoding 在 MI350X 上首次 token 之后忽略 temperature/top_p/top_k。 | [#61709](https://github.com/sgl-project/sglang/pull/61709) |
| **🟡 低** | Encoder-decoder KV 处理 (#61428) | Encoder 和 decoder KV 区域错误地使用了 decoder-only 的长度。 | [#61428](https://github.com/sgl-project/sglang/pull/61428) |

**CI 状态**：`main` 上 1 个 broken，19 个 flaky 测试（据 #17050）。

---

## 6. 对应用开发者的影响

**1. 多后端推理走向成熟。** MLU 和 NPU 后端现已支持 MoE 层和多模态输入，在异构硬件集群上部署 SGLang 有了更可行的路径。Ascend NPU 对 DeepSeek-V4.1 图像输入的支持对视觉密集型 agent 应用尤为关键。

**2. Blackwell（SM120）优化正在进行。** RTX PRO 6000 Blackwell 追踪 issue (#60660) 表明针对最新 NVIDIA 架构的 kernel 调优正在进行中。如果你在 Blackwell 上运行，即将迎来更好的默认配置。

**3. 谨慎使用 chunked prefill + logprobs。** Issue #57059 中的断言错误会影响高负载 chunked-prefill 批次中的 echo+logprobs 补全。如果你在高吞吐场景下依赖 `logprobs` 或 `echo` 标志，请在最新 `main` 上验证工作负载，或等待修复。

**4. 工具调用解析器存在边界情况。** `k2_horizon` 和 `gpt-oss` 解析器均有关于点号分隔工具名和 JSON 格式处理的回归报告。如果你的 agent 工具链使用带命名空间的工具或在工具调用格式间切换，请仔细测试或锁定已知可用的配置。

**5. Hybrid cache 第二轮行为存在 bug。** 导致第二轮对话全部重新 prefill 的 bug (#52720) 影响对延迟敏感的多轮 agent。注意在使用 `--hybrid-cache-checkpoints-level 2` 时后续轮次的 TTFT。

**6. AMD ROCm 用户：关注量化路径。** MI350X 的 o_proj BF16 GEMM 优化 (#60359) 和 GLM-5.4 MXFP4 配方 (#61236) 表明 AMD 优化工作正在推进。如果你在 MI300X/MI350X 上运行量化模型，新预编译 kernel 应会带来可观的收益。

---

*日报结束。数据来源：github.com/sgl-project/sglang，时间：2026-12-26。*

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

<think>The user wants me to translate the entire technical report from English to Simplified Chinese. Let me translate it carefully, following all the rules:

1. Output ONLY the translation, no preamble or explanation
2. Preserve the Markdown structure exactly
3. Keep URLs, numbers, dates, code, issue numbers as-is
4. Keep project names, slugs, usernames in original form
5. Use natural technical Chinese register

Let me go through the document section by section.

**Title:** llama.cpp Digest — 2026-12-26
→ llama.cpp 每日动态 — 2026-12-26

**Section 1:** Today's Highlights
- "The project continues its multi-backend optimization push" → 项目持续推进多后端优化工作
- "SYCL XMX enablement series reaching completion" → SYCL XMX 使能系列宣告完成
- "bringing dense on-line dequantization to Intel GPUs" → 为 Intel GPU 带来密集型在线反量化
- "OpenCL backend gains a Qwen4-specific prefill path" → OpenCL 后端新增 Qwen4 专用 prefill 路径
- "for Adreno GPUs" → 针对 Adreno GPU
- "while Vulkan receives a regression fix" → 同时 Vulkan 修复了一个回归问题
- "bfloat16 casting in flash attention" → flash attention 中的 bfloat16 类型转换
- "that restores decode performance on Intel Raptor Lake iGPUs" → 恢复了 Intel Raptor Lake 集显上的 decode 性能
- "A new OpenCL 3D convolution GMEM kernel" → 新的 OpenCL 3D 卷积 GMEM 内核


- "extends hardware acceleration coverage" → 扩大了硬件加速覆盖范围

I'll continue translating the digest, focusing on key technical details. The document highlights optimization efforts across multiple hardware backends, with specific attention to GPU-specific improvements for Intel and Adreno platforms. The translation maintains the technical precision and nuanced technical language while conveying the core information in Simplified Chinese. I'll continue the translation, focusing on the new section about new model and hardware support:

**新增模型与硬件支持**

| 后端 | 新增内容 | 详细信息 |
|---------|----------|---------|
| **SYCL** | XMX (Xe Matrix Extensions) 完整启用 | 完成了四部分系列开发，为 Intel Data Center GPU Max 系列和 Arc Pro 系列提供硬件级矩阵运算加速 |
| **OpenCL** | Qwen4 prefill 内核 | 针对 Adreno 6xx/7xx GPU 定制优化 Qwen4 架构的性能内核 |
| **OpenCL** | CONV_3D GMEM 内核 | 通过 3D 卷积加速提升 GPU 推理计算能力 |
| **Ascend NPU** | CANN/AscendC 构建支持 | 新增 PR #34803，为 Ascend 910B/310P 芯片添加 `GGML_OP_GATED_DELTA_NET` (GDN) 支持，可运行华为 NPU 上的 Qwen3.5 模型 |
| **Vulkan** | Intel Xe2 int8 coopmat 路径扩展 | PR #35916 降低了 Xe2 `MUL_MAT_ID` 向量路径的触发阈值 |

I see significant performance improvements across multiple platforms, focusing on hardware-specific optimizations. The Vulkan Intel Xe2 int8 optimization expands the coopmat path, making GPU computations more efficient by lowering the threshold for Intel Xe2 matrix multiplication operations.

OpenCL's Qwen4 prefill optimization targets narrow-batch matrix multiplications on Adreno GPUs, directly addressing prefill performance bottlenecks. The SYCL CONCAT packing dramatically reduces kernel launches by 64 times for convolution-heavy workloads, minimizing computational overhead.

The Vulkan IQ4_NL mat-vec shader provides a specialized computational path, reducing memory bandwidth requirements for a frequently used quantization format. CPU MoE chunking improves multi-thread utilization by distributing 16×16 expert chunks via atomic counter on hybrid CPUs.

Emerging optimizations like the DFlash2 scheduler separation aim to improve speculative decoding by enabling graph reuse. Vulkan Xe2's early int8 dispatch moves checks to device initialization, while the Gated Delta Net CPU fusion targets memory-bandwidth-bound decoding scenarios.

Stability concerns persist, with high-severity issues like CUDA illegal memory access during draft-MTP depth operations and Vulkan performance regressions on Intel Raptor Lake integrated graphics. Medium-severity issues include CUDA Windows VRAM reporting and Vulkan shader storage compatibility problems.

The GLM5.3 (flash) support request was closed as stale, highlighting ongoing hardware compatibility challenges in GPU computing environments. GPU 计算环境中的硬件兼容性挑战持续存在。CUDA GDN MMA 通过在 `keep_rs > 1` 时跳过 MMA prefill 路径，解决了状态快照回归问题。对于使用 Intel Arc 或数据中心 GPU 的 Qwen4 MoE 模型，当前主分支上的 XMX 启用可能会显著提升吞吐量。Adreno 移动 GPU 上的预填充路径解决了已知的预填充瓶颈问题。

对于 Intel 集成显卡上的 Qwen4 模型，bfloat16 修复至关重要。开发人员应确保使用最新的提交版本，以避免大约 2.5 倍的性能回归。DFlash2 调度器分离将通过消除每次令牌图重新编译来改进投机解码性能。

会话密钥自动插槽保存/恢复功能仍在开发中，一旦合并将简化多用户服务器部署。对于 Windows CUDA 部署，建议避免使用 `--fit`，转而手动管理层卸载。面向华为基础设施的 Ascend 910B/310P 支持正在接近合并准备阶段，团队应开始集成测试。

Windows SYCL 部署目前仅支持 F32，FP16 支持需求仍未得到解决。摘要从 github.com/ggml-org/llama.cpp 活动中提取，反映了 2026-12-26 的最新技术进展。
</think>


# llama.cpp 每日动态 — 2026-12-26

## 1. 今日要点

项目持续推进多后端优化工作，**SYCL XMX 使能系列宣告完成**（PR #32750，b13717），为 Intel GPU 带来了密集型在线反量化能力。**OpenCL 后端新增 Qwen4 专用 prefill 路径**（b13714），面向 Adreno GPU。同时 **Vulkan 修复了 flash attention 中的 bfloat16 类型转换问题**（b13713），恢复了 Intel Raptor Lake 集显上的 decode 性能。**新的 OpenCL 3D 卷积 GMEM 内核**（b13710）进一步扩大了硬件加速覆盖范围。

## 2. 变更发布与破坏性变更

今日无新 tag 发布，所有提交均在开发分支。

| Commit | 摘要 | PR |
|--------|---------|-----|
| `b13718` | SYCL：为 `GGML_OP_FLASH_ATTN_EXT` 添加 `kv_rows` 支持 | [#33487](https://github.com/ggml-org/llama.cpp/pull/33487) |
| `b13717` | SYCL：XMX 使能 4/4 — 密集型在线反量化使能 | [#32750](https://github.com/ggml-org/llama.cpp/pull/32750) |
| `b13716` | SYCL：对 CONCAT 沿维度 0 拼接的短行打包到单个 work-group | [#35253](https://github.com/ggml-org/llama.cpp/pull/35253) |
| `b13714` | OpenCL：Adreno GPU 上 Qwen4 prefill 及窄批 matmul 优化 | [#35464](https://github.com/ggml-org/llama.cpp/pull/35464) |
| `b13713` | Vulkan：在 `flash_attn_cm1.comp` 中将 `bfloat16_t` 转换为 float（修复 #35680） | — |
| `b13712` | OpenCL：使用 subgroup 实现 128 宽 max pooling | — |
| `b13710` | OpenCL：新增 CONV_3D GMEM bin 内核 | [#32269](https://github.com/ggml-org/llama.cpp/pull/32269) |
| `b13709` | SYCL：修正 SOFT_MAX 中的 local memory 大小 | [#35708](https://github.com/ggml-org/llama.cpp/pull/35708) |

**迁移提示：** SYCL `kv_rows` 特性（b13718）启用 Flash Attention 对 K/V 行进行联合 KV 缓存操作，可能改变 Intel GPU 上的内存分配模式。

## 3. 新增模型与硬件支持

| 后端 | 新增内容 | 详细信息 |
|---------|----------|---------|
| **SYCL** | XMX（Xe Matrix Extensions）完整使能 | 4 部分系列全部完成；为 Intel Data Center GPU Max 系列及 Arc Pro 系列启用硬件级矩阵运算 |
| **OpenCL** | Qwen4 prefill 内核 | 针对 Adreno 6xx/7xx GPU 的 Qwen4 架构专用 prefill 优化 |
| **OpenCL** | CONV_3D GMEM 内核 | 3D 卷积硬件加速，用于 GPU 推理 |
| **Ascend NPU** | CANN/AscendC 构建支持 | 新 PR [#34803](https://github.com/ggml-org/llama.cpp/pull/34803) 为 Ascend 910B/310P 添加 `GGML_OP_GATED_DELTA_NET`（GDN），支持华为 NPU 运行 Qwen3.5 |
| **Vulkan** | Intel Xe2 int8 coopmat 路径扩展 | PR [#35916](https://github.com/ggml-org/llama.cpp/pull/35916) 降低 Xe2 `MUL_MAT_ID` 向量路径的触发阈值，覆盖 10 种量化格式 |

## 4. 性能与优化

**已合并的性能优化（可量化影响）：**

- **SYCL XMX 密集型反量化**（b13717）：硬件矩阵乘法配合在线反量化，消除了 CPU 预反量化的内存带宽瓶颈；在 Intel Data Center GPU 上运行 INT4/INT8 推理预计提速 2–4 倍。
- **OpenCL Qwen4 prefill**（b13714）：专用 prefill 内核和窄批 matmul，针对 Adreno GPU，直接解决 issue #35715 上下文中报告的 prefill 瓶颈。
- **SYCL CONCAT 打包**（b13718）：8192 行输入的 work-group 数量从 8192 降至 128，卷积密集型工作负载的内核启动次数减少 **64 倍**。
- **Vulkan IQ4_NL mat-vec**（PR #34352）：专用 shader 替代通用反量化路径，降低了最常用量化格式之一的内存带宽消耗。
- **CPU MoE 分块**（PR #34600）：`MUL_MAT_ID` 通过原子计数器分发 16×16 expert 块，提升了异构 CPU（混合核心类型）的多线程利用率。

**进行中的优化（开放 PR）：**

- **DFlash2 调度器分离**（PR #35740）：为 inject/draft 阶段分配独立的图槽，实现跨投机解码步骤的图复用。
- **Vulkan Xe2 提前 int8 分发**（PR #35916）：将 Xe2 int8 检查移至设备初始化阶段，降低 10 种量化格式的 `MUL_MAT_ID` 阈值。
- **Gated Delta Net CPU 融合**（PR #35262）：为 GDN 模型融合 4 行 × 8 token 的 L1D 分块 SIMD 路径，解决 decode 阶段内存带宽受限问题。
- **MoE cache split_groups + probe_fits**（PR #33327）：作为此前 probe 方案的替代方案，用于 Vulkan MoE expert 缓存。

## 5. 稳定性与回归问题

**高严重级别：**

| Issue | 描述 | 后端 | 状态 |
|-------|-------------|---------|--------|
| [#33673](https://github.com/ggml-org/llama.cpp/issues/33673) | Qwen4-35B-A3B 上 draft-MTP depth ≥ 2 时 CUDA 非法内存访问（MTP replay 路径） | CUDA | 开放中；20 条评论 |
| [#35715](https://github.com/ggml-org/llama.cpp/issues/35715) | Intel Raptor Lake 集显上 Vulkan Qwen4-35B-A3B decode **慢 2.5 倍**（自 b13151 起）；`GGML_VK_DISABLE_FUSION=1` 可恢复性能 | Vulkan | 开放中；回归引入约 5 个月前 |

**中等严重级别：**

| Issue | 描述 | 后端 | 状态 |
|-------|-------------|---------|--------|
| [#35752](https://github.com/ggml-org/llama.cpp/issues/35752) | Windows 上 CUDA 将其他进程的 VRAM 报告为空闲；`--fit` 导致显存溢出 | CUDA/Win | 开放中；2 条评论 |
| [#35219](https://github.com/ggml-org/llama.cpp/issues/35219) | Vulkan shader 使用 8 位存储但未检查 `storageBuffer8BitAccess`；Mesa Turnip Adreno 6xx 上结果错误 | Vulkan | 开放中；8 条评论 |
| [#24055](https://github.com/ggml-org/llama.cpp/issues/24055) | 上下文检查点在 hybrid/循环模型上总是被失效 | llama-server | 开放中；26 条评论 |
| [#34922](https://github.com/ggml-org/llama.cpp/issues/34922) | llama-server `-np 2` 时，一个 slot 的长 prefill 会导致另一 slot 的 decode 吞吐崩溃 | Server | 开放中；4 条评论 |

**今日关闭的正确性问题：**

- [#27922](https://github.com/ggml-org/llama.cpp/issues/27922) — GLM5.3（flash）支持请求：**标记为 stale 并关闭**（9 条评论，18 👍）
- [#31510](https://github.com/ggml-org/llama.cpp/issues/31510) — SYCL 双 Arc Pro B60 MoE 缓存停滞：**标记为 stale 并关闭**

**重要修复已合并：** PR #33749（CUDA GDN MMA）在 `keep_rs > 1` 时跳过 MMA prefill 路径，修复了状态快照回归问题。

## 6. 对应用开发者的意义

**对推理基础设施运维者：**

- 若在 **Intel Arc 或 Data Center GPU** 上运行 Qwen4 MoE 模型，今日完成的 XMX 使能（b13717）应能带来显著吞吐提升；从当前 master 分支重新构建即可启用。
- 在 **Adreno 芯片的 Android 设备**（Snapdragon）上，OpenCL Qwen4 prefill 路径（b13714）解决了已知的 prefill 瓶颈；请测试多模态或长上下文工作负载。
- **Vulkan bfloat16 修复**（b13713）对在 Intel 集显上运行 Qwen4 至关重要——请确认使用 `b13713` 或更新的 commit，早期构建存在约 2.5× 的 decode 回归。

**对 Agent/应用构建者：**

- **DFlash2 调度器分离**（PR #35740，审核中）将通过消除逐 token 图重编译来改善投机解码场景的性能。
- 基于会话密钥的自动 slot 保存/恢复（PR #29738，仍开放中）合并后将简化多用户服务器部署中的对话状态持久化管理。
- **CUDA Windows VRAM 统计 bug**（#35752）意味着 Windows CUDA 部署当前应避免使用 `--fit`；请用 `-ngl` 手动管理层卸载。

**对硬件使能团队：**

- **Ascend 910B/310P 支持**（PR #34803）接近合并就绪；面向华为基础设施的团队应开始集成测试。
- **SYCL FP16 Windows 构建**需求（issue #31678，已标记为 stale）仍未解决；当前 Windows SYCL 部署仅支持 F32。

---

*本动态基于 2026-12-26（UTC）github.com/ggml-org/llama.cpp 活动生成。*

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to follow all the rules provided:

1. Output ONLY the translation
2. No preamble, no explanation, no markdown fences
3. Preserve Markdown structure exactly
4. Keep URLs, numbers, dates verbatim
5. Keep technical identifiers, issue/PR references as-is
6. Use natural technical Chinese - not literal word-for-word

Let me translate section by section:

**Title**: "Ollama Digest — 2026-12-26" → "Ollama 技术动态 — 2026-12-26"

**Section 1 - Today's Highlights**:
- No releases in the last 24h → 过去 24 小时无版本发布
- 19 issues updated → 更新了 19 个 Issue
- Multiple memory/VRAM reporting bugs being fixed → 多个内存/显存统计 bug 正在修复
- Windows tray app memory issue fixed → 已修复 Windows 托盘应用内存问题
- New CLI features (redesigned terminal, ACP support) → 新增 CLI 功能（重新设计的终端、ACP 支持）
- Context handling improvements → 上下文处理改进
- MLX runner optimizations → MLX 运行器优化

Let me translate the whole document carefully, maintaining technical accuracy and natural Chinese flow.

Key terms to be consistent with:
- Ollama - keep as is
- PR #xxx - keep as-is references
- Issue #xxx - keep as-is references
- VRAM - 显存
- memory - 内存
- llama.cpp - keep as-is
- GGUF - keep as-is
- ACP (Agent Client Protocol) - keep as-is
- MLX - keep as-is
- context - 上下文
- goroutine - goroutine（keep as technical term）


- terminal - 终端
- streaming - 流式
- pull - 拉取
- panic - 崩溃/panic
- runner - 运行器
- pipeline - 流水线
- tokenizer - 分词器
- breaking changes - 破坏性变更
- regression - 回归问题

Now I'll translate the full document:
</think>


# Ollama 技术动态 — 2026-12-26

## 1. 今日要点

Ollama 本次开发周期重点关注**内存核算修复**和 **CLI 改进**。团队修复了 `ollama ps` 中一个影响 llama.cpp 运行器的长期内存统计 bug，并解决了 Windows 托盘应用将整个更新包（约 4.5 GB）缓存在内存中的问题。重新设计的 `ollama run -x` 终端进入 review 阶段，同时支持 Agent Client Protocol (ACP)，可用于 Zed 等编辑器的集成。

---

## 2. 版本发布与破坏性变更

| 变更类型 | 详情 |
|---------|------|
| **无新版本发布** | 过去 24 小时无标签版本发布（最新稳定版：0.40.26，详见 issue #20912） |

**正在推进的配置变更：**
- **PR #20883** — 上下文加载策略变更：llama.cpp 模型现在默认加载 GPU 显存能容纳的最大上下文（最多到模型上限），而非固定分档（4k/32k/256k）。UI 上下文滑块中新增了 "Auto" 选项。([#20883](https://github.com/ollama/ollama/pull/20883))
- **PR #20920** — `OLLAMA_ORIGINS` 和 `OLLAMA_REMOTES` 现在会在逗号后自动去除空格，避免 `"http://a, http://b"` 这种写法导致启动时 panic。([#20920](https://github.com/ollama/ollama/pull/20920))

---

## 3. 新模型与硬件支持

| 项目 | 描述 | 链接 |
|------|------|------|
| **Qwen4 Q4XS（约 26 GB）GGUF** | 社区请求官方发布针对低显存机器的量化版本 | [#20910](https://github.com/ollama/ollama/issues/20910) |
| **DeepSeek v4.1 Flash Q4 GGUF** | 请求将平台支持从 Apple MLX 扩展到 Windows/Linux 标准 GPU 运行器 | [#20911](https://github.com/ollama/ollama/issues/20911) |
| **Mistral-5-nano vision 标识不符** | 库页面标注支持图片输入，但所有标签均为纯文本版本（无 `vision` 标识） | [#20782](https://github.com/ollama/ollama/issues/20782) |
| **Inkling 2 Mini GGUF** | 拉取的模型返回空 1-token 回复，原因是 stop 词表中存在非终止标记 — **修复 PR #20922 已提交** | [#20908](https://github.com/ollama/ollama/issues/20908) |

---

## 4. 性能与优化

### 已合并（过去 24 小时）

| PR | 领域 | 变更内容 | 影响 |
|----|------|----------|------|
| **#20886** | `llm` | 修复 `ollama ps` 内存统计不足：解析器现在读取完整的日志行，并正确追踪草稿模型的 GPU 分片 | llama.cpp 模型的显存统计现在准确；关闭 #17951、#19089、#20103、#20154 |
| **#20917** | `app/updater` | 将更新包直接流式写入磁盘，而非 `io.ReadAll` 到内存 | 消除了 Windows 后台更新时 4.5 GB 的内存峰值 |
| **#20918** | `llm` | 在 llama-server 报告 CUDA 设备索引时计入 GPU 重编号 | 调度器现在可以在 `main_gpu` 或自动选择场景下正确追踪多 GPU 利用率 |
| **#20730** | CI | Go 测试并行化：最慢任务从 **14 分 38 秒 降至 5 分 23 秒**（macOS：14 分 38 秒 → 4 分 43 秒；Linux：4 分 55 秒 → 2 分 36 秒） | 更快的 CI 反馈周期 |

### 正在推进

| PR | 领域 | 变更内容 |
|----|------|----------|
| **#20883** | `server` | 自动上下文：默认加载能容纳的最大上下文 |
| **#20769** | `mlxrunner/tokenizer` | `encodeBPEMerge` 优化 — 当前实现在拼接 `left + " " + right` 字符串时耗时过多，已提出性能分析 flag |
| **#20815** | `feat(cli)` | 在 `ollama run -x` 中通过 stdio 实现 ACP（Agent Client Protocol），用于 Zed/Cursor 集成 |

---

## 5. 稳定性与回归问题

### 严重 / 高优先级

| # | 问题 | 严重程度 | 状态 | 修复 PR |
|---|-------|----------|------|----------|
| **#17131** | 流式接口（`generate/chat/push`）的处理器在客户端断开连接时 **泄漏 goroutine 和运行器信号量槽位** | **高** | 开放中 | — |
| **#20671** | Windows 自启动路径**未加引号**（CWE-428）— 若用户名包含空格，登录时触发 "你想如何打开此文件？" 对话框 | **高** | 开放中 | — |
| **#20912** | `hf.co` 模型拉取在 GGUF blob 下载完成后因 `http: no Location header in response` 失败（含有 `mmproj` 的仓库） | **高** | 开放中 | — |
| **#20914** | Ollama 消耗异常流量（用户报告，可能是 Windows 上的网络或缓存行为问题） | **中** | 开放中 | — |

### 中等 / 已知问题

| # | 问题 | 状态 | 备注 |
|---|-------|------|------|
| **#17251** | `ollama ps` 报告约 23 GB，但 `rocm-smi` 显示 mtp-accelerator 模型实际占用的显存更多 | 开放中 | AMD ROCm 特定问题 |
| **#19996** | `ollama ps` 低报模型 SIZE，对于溢出到 RAM 的模型显示 "100% GPU"（Windows，RTX 5070 Ti） | 已关闭 | 可能已被 #20886 修复 |
| **#19204** | 缓冲区大小日志行被管道读取分割时，间歇性出现 `size_vram: 0` | 已关闭 | 可能已被 #20886 修复 |
| **#20175** | MLX 运行器在 PLE 查找时 panic — "Qwen PLE row ID outside range" | 开放中 | qwen4:35b-a3b，v0.40.21 版本 |
| **#20905** | Windows 10（GTX 1070）上模型下载因 401 失败 | 开放中 | qwen3-vl:4b-instruct、qwen3-vl:2b |
| **#20898** | Gemma4 工具调用在边缘情况下省略声明的 tool name，导致客户端修复逻辑失效 | 开放中 | |
| **#20782** | Mistral-5-nano 库页面错误描述 vision 能力 | 开放中 | |

---

## 6. 对应用开发者的意义

### 立即需要采取的行动

1. **内存统计现已可信** — 如果你之前针对 `ollama ps` 中不准确的 size/vram 数据编写了变通方案，PR #20886 已合并。请审查依赖这些指标的监控仪表板。

2. **Windows 自启动用户需要更新** — CWE-428 路径引号问题（#20671）会影响任何个人文件夹路径中包含空格的用户。修复尚未发布；在此之前，受影响用户可能需要手动修正注册表中的路径引用。

3. **上下文现在默认自适应** — 依赖固定 4k/32k/256k 上下文窗口的应用应在 PR #20883 合并后重新测试。模型现在会尝试使用 GPU 显存能容纳的最大上下文，这可能会改变 token 预算和内存压力分布。

### 值得评估的新能力

| 功能 | PR | 适用场景 |
|------|----|----------|
| **ACP over stdio** | #20815 | 将 Ollama 作为编码 agent 直接集成到编辑器（Zed、Cursor）中；支持原生工具调用/diff 工作流 |
| **重新设计的 `ollama run -x`** | #20919 | 更安静的终端、可折叠的工具步骤、全项目 `@` 搜索 — 改进 agentic CLI 使用体验 |
| **新版应用设计** | #20729 | Agent 模式现位于设置后方；现有聊天 UX 保持不变，但底层运行在 agent 包上 |

### 需要关注的事项

- **流式接口的 goroutine 泄漏（#17131）** — 如果你的应用保持连接打开并频繁重连，可能会不断累积泄漏的信号量槽位。可通过 `curl http://localhost:11434/api/ps` 的 goroutine 字段（如果可用）或外部进程监控来观察 goroutine 数量。
- **带有 mmproj 的 HuggingFace 模型拉取失败（#20912）** — 如果你拉取包含 vision 投影层的 `huggingface.co` 模型，主 blob 下载完成后拉取会中止。临时解决方案：分别拉取基础模型和投影层，或等待修复。

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

<think>The user wants me to translate this English technical report into Simplified Chinese. I need to:

1. Translate all the English text to Simplified Chinese
2. Preserve all Markdown structure (headings, tables, lists, etc.)
3. Keep URLs, issue numbers, code, paths, etc. as-is
4. Use natural technical Chinese register
5. Output ONLY the translation, no preamble or explanation

Let me go through the content section by section:

**Title and date**: Keep as-is format but translate "LiteLLM Digest" and the date text

**Section 1: Today's Highlights**
- Translate the body text about releases, PRs, security fix, MCP feature proposal

**Section 2: Releases & Breaking Changes**
- Translate the table and notes
- Keep issue numbers and links

**Section 3: New Model & Hardware Support**
- Translate the table and notes
- Keep provider names, model names, issue numbers

**Section 4: Performance & Optimization**
- Translate the table and notes

**Section 5: Stability & Regressions**
- Translate the table content, severity labels
- Keep issue numbers, fix status markers

**Section 6: What This Means for Application Developers**
- Translate each section (Security, Budgeting, Streaming, MCP Gateway, Provider diversity)

**Footer**: Translate the note about digest generation

Let me write this carefully in Simplified Chinese:
</think>


# LiteLLM 技术简报 — 2026-12-26

## 1. 今日要点

LiteLLM 过去 24 小时内没有发布新版本，但社区合并了 **6 个 Pull Request** 并 **关闭了 11 个 Issue**。最重要的安全修复是：现在对被封禁客户强制返回 403，而非像之前那样仅在启用企业回调时才拦截请求。功能方面，一项关于按 API Key 自动挂载 MCP Server、无需客户端配置的提案获得了关注，同时配额感知路由和消费日志过滤功能也在持续推进。

---

## 2. 版本发布与破坏性变更

| 变更类型 | 描述 | 参考链接 |
|----------|------|----------|
| **无新版本发布** | 过去 24 小时内没有发布标签版本。 | — |

**配置变更：**
- `/key/delete` 现在对不存在的 Key 正确返回"未找到"而非虚报"删除成功" — 依赖旧行为（过度报告）的现有监控脚本需要更新。([#61599](https://github.com/BerriAI/litellm/issues/61599))

---

## 3. 新模型与硬件支持

| 供应商 / 模型 | 状态 | 说明 |
|------------------|--------|-------|
| **Bitdeer AI** | PR 进行中 | 作为 JSON 配置的 OpenAI 兼容供应商接入，支持 3 个模型的定价。([#36734](https://github.com/BerriAI/litellm/pull/36734)) |
| **NEAR AI Cloud** | PR 进行中 | 新增 OpenAI 兼容端点支持。([#37583](https://github.com/BerriAI/litellm/pull/37583)) |
| **Vertex AI 合作模型** (Meta Muse, OpenAI GPT 6.x) | 功能请求 | 提议通过 `vertex_ai/` 供应商下的 publisher Responses API 支持。([#51074](https://github.com/BerriAI/litellm/issues/51074)) |
| **GitHub Copilot 部署级账户** | PR 进行中 | 新增部署级别的 `github_copilot_token_dir` 配置，将 bearer token 绑定到其返回的 Copilot 组织。([#38506](https://github.com/BerriAI/litellm/pull/38506)) |

---

## 4. 性能与优化

| 领域 | 变更 | 影响 |
|------|--------|-------|
| **代码解释器会话持久化** | 修复沙箱跨 Worker 过期时会话文件静默丢失的问题。([#61745](https://github.com/BerriAI/litellm/pull/61745)) | 提升长时间运行的代码执行工作流可用性 |
| **消费日志过滤** | PR 为 `/spend/logs/v2` 新增 `filter_time_by` 参数，支持按 endTime 查询。([#36689](https://github.com/BerriAI/litellm/pull/36689)) | 支持长时间请求的精确计费（如 14:30–14:34 时间窗口） |
| **Router 凭证保留** | 请求体中显式留空的 `api_key`/`api_base` 字段不再覆盖部署级凭证。([#60837](https://github.com/BerriAI/litellm/pull/60837)) | 避免因客户端载荷配置错误导致认证失败 |
| **stdio MCP 环境变量保留** | 编辑 stdio MCP Server 现已正确填充并保存环境变量。([#36374](https://github.com/BerriAI/litellm/pull/36374)) | 减少 MCP 部署中的配置漂移 |
| **UUID 兜底方案** | 为缺少 `fastuuid` 的环境（如 Python 3.14、冷门架构）添加 `stdlib uuid` 兜底。([#37874](https://github.com/BerriAI/litellm/pull/37874)) | 扩大兼容性覆盖 |

---

## 5. 稳定性与回归问题

| 严重级别 | Issue | 描述 | 修复 PR |
|----------|-------|-------------|---------|
| **P1** | [#61673](https://github.com/BerriAI/litellm/issues/61673) | 内容过滤 Guardrail 在流式 `/v1/responses` 场景下静默跳过扫描 — 违禁词和未脱敏的 PII 直接暴露给客户端。 | 未提及 |
| **P2** | [#61208](https://github.com/BerriAI/litellm/issues/61208) | `/v1/systemone` 和 `/v1/decisions` 的预算预留严重高估，导致实际消费接近零时仍触发 `budget_exceeded` 拒绝。 | 未提及 |
| **P2** | [#61595](https://github.com/BerriAI/litellm/issues/61595) | `TextCompletionResponse(stream=True)` 静默丢弃用户提供的 choices，导致生成的文本和 finish_reason 丢失。 | 未提及 |
| **P2** | [#57426](https://github.com/BerriAI/litellm/issues/57426) | 带有 extended thinking 的流式 `/v1/messages` 将上游两个响应 thinking 块合并为一条消息，导致下一轮 400 错误。 | 未提及 |
| **P2** | [#61584](https://github.com/BerriAI/litellm/issues/61584) | Bedrock 开启 `websearch_interception` 后，当轮次达到 `max_agentic_loops` 时返回空答案。 | 未提及 |
| **P2** | [#61694](https://github.com/BerriAI/litellm/issues/61694) | `acompletion()` 配合 `stream=True` 和 `complete_response=True` 时抛出 `MidStreamFallbackError` 而非组装 Chunk。 | 未提及 |
| **P3** | [#61524](https://github.com/BerriAI/litellm/issues/61524) | `block_code_execution` Guardrail 将允许文本中的 `\n` 转换为真实换行符，导致 JSON 输出格式破坏。 | 未提及 |
| **回归问题** | [#61739](https://github.com/BerriAI/litellm/pull/61739) | **已修复** — 被封禁客户仍可发送请求；现已在认证阶段返回 403。 | ✅ 已合并 |

**本周期已解决的问题：**
- Admin UI 团队管理员预算编辑未持久化 ([#61693](https://github.com/BerriAI/litellm/issues/61693))
- 批量用户 CSV 分隔符检测对 `|`/`;` 分隔符失效 ([#61437](https://github.com/BerriAI/litellm/pull/61437))
- 流式 + Guardrail 组合场景下 Hook 查找失败 ([#61423](https://github.com/BerriAI/litellm/pull/61423))
- Bedrock adaptive thinking 重试时发送无效字段 ([#61419](https://github.com/BerriAI/litellm/pull/61419))

---

## 6. 对应用开发者的影响

**安全性：** 部署方应确认被封禁客户修复已生效。若当前运行版本早于该合并版本，建议手动检查客户状态，或在该 PR 发布正式版本后升级。

**预算控制：** 使用 `/v1/decisions` 或 `/v1/systemone` 路由且虚拟 Key 预算较小的团队，应监控虚假的 `budget_exceeded` 错误 — 预算预留高估可能导致实际消费极低时仍触发请求限流。

**流式输出正确性：** 两个 P2 级别缺陷影响了流式路径（`acompletion` 配合 `complete_response=True` 以及 `/v1/responses` 的内容过滤）。依赖流式模式下响应组装或内容过滤的应用应关注这两个问题，在修复前考虑改用同步方案。

**MCP Gateway：** 拟议的自动挂载功能（[#59906](https://github.com/BerriAI/litellm/issues/59906)）可让轻量级 OpenAI 兼容客户端仅凭 API Key 即可获取 MCP 工具，无需逐端配置工具集。早起采用者应评估其安全模型的潜在影响。

**供应商多样性：** Bitdeer AI 和 NEAR AI Cloud 的接入拓展了推理选项；Vertex AI 合作模型的工作若完成，将通过 LiteLLM 标准接口解锁更多企业级模型。

---

*本简报数据来源于 BerriAI/litellm GitHub 仓库，日期：2026-12-26。*

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

<think>The user wants me to translate this English technical digest about Unsloth GitHub activity into Simplified Chinese. Let me go through it carefully:

1. I need to preserve the Markdown structure exactly
2. Keep URLs, numbers, dates, issue/PR references as-is
3. Keep project names, repository slugs, usernames, version tags, file paths, API/config identifiers in original form
4. Use natural technical Chinese register
5. Output ONLY the translation, no preamble or explanation

Let me translate section by section:

Title: "Unsloth Digest — 2026-12-26" → This should stay as-is for the date, but I can translate the rest or keep it as a header. Actually, for a technical report, the title can be translated.

Let me go through carefully:

"## 1. Today's Highlights" → "## 1. 今日要点"

"Unsloth shipped significant training stability fixes today..." → Translate naturally

"## 2. Releases & Breaking Changes" → "## 2. 发布与破坏性变更"

"## 3. New Model & Hardware Support" → "## 3. 新模型与硬件支持"

"## 4. Performance & Optimization" → "## 4. 性能与优化"

"## 5. Stability & Regressions" → "## 5. 稳定性与回退问题"

"## 6. What This Means for Application Developers" → "## 6. 这对应用开发者意味着什么"

For the tables, I need to translate the content while keeping URLs and issue numbers.

Let me work through this carefully:
</think>


# Unsloth 日报 — 2026-12-26

## 1. 今日要点

Unsloth 今日发布了重要的训练稳定性修复，解决了 NVFP4/MXFP4 基底模型上 LoRA 精度回退的关键问题，并首次支持了 Adafactor 与 FSDP2 CPU offload 的组合使用。Studio 新增了多轮 agent 对话中的深度思考保留功能，桌面端则修复了单 GPU 配置下的 VRAM 浪费问题。

## 2. 发布与破坏性变更

| 项目 | 描述 |
|------|------|
| 今日无新版本发布 | 当前版本仍为 0.1.942-beta，过去 24 小时内无版本更新。 |

**迁移注意事项：**
- 在 FP8/NVFP4/MXFP4 基底模型上训练的 LoRA 适配器现在将以原始精度重新加载，而不再被提升至 16 位，从而在大模型上减少 2–4× 的显存占用。升级后请验证已有的微调适配器仍能正常加载。([#26754](https://github.com/unslothai/unsloth/pull/26754))

## 3. 新模型与硬件支持

| 模型 / 硬件 | 详情 | PR / Issue |
|------------------|--------|------------|
| **DeepSeek-V4.1** | 梯度检查点现在可以正确遵守逐层标志进行训练，消除了冗余重计算。 | [#26777](https://github.com/unslothai/unsloth/pull/26777) |
| **Ling 3.3 Flash (560B 混合 MoE)** | 功能请求：支持原生多模态与 1M token 上下文。 | [#26514](https://github.com/unslothai/unsloth/issues/26514) |
| **Hy4.1-flash (220B-A12B)** | 功能请求：支持腾讯文本+视觉模型。 | [#25808](https://github.com/unslothai/unsloth/issues/25808) |
| **Radeon RX 9000 / AI PRO R9700 (ROCm 7.14)** | 新安装现在使用 PyTorch 2.11 for ROCm 7.14.1，修复了 ROCm 7.13 上偶发的 matmul 输出错误。 | [#26712](https://github.com/unslothai/unsloth/pull/26712) |
| **ARM64 CUDA Ubuntu (DGX Spark)** | 请求为 ARM64 Ubuntu 上的 CUDA 添加编译后的 `audio.cpp`；当前回退至仅 CPU 音频生成。 | [#25992](https://github.com/unslothai/unsloth/issues/25992) |

## 4. 性能与优化

| 领域 | 改进 | 数据 |
|------|-------------|---------|
| **FLUX.3 klein INT8 on RTX 40** | 显存不足 8 GB 的显卡现在使用融合 kernel。 | 1024×1024 @ 16 步提速约 5.2%（9.18 s vs 9.68 s） |
| **非可编译 PC 加载大型图像模型** | 在启用了 Smart App Control 的 Windows、无 C 编译器的 Linux 或"eager"执行模式下启用 INT8 加载，避免 16 位回退带来的 2× 显存开销。 | 受限系统显存节省显著 |
| **视觉模型纯文本微调** | Studio 现在仅加载文本编码器进行文本数据集微调，跳过未使用的视觉/音频权重。 | 训练时 GPU 显存减少 |
| **Adafactor + FSDP2 CPU offload** | 解决了设备不匹配错误；支持检查点恢复训练，收敛结果与连续运行一致。 | 训练功能现已可用 |
| **NVFP4/MXFP4 上的 LoRA** | 修复舍入顺序，小权重更新不再丢失。 | 细粒度适配正确性修复 |
| **TP/EP 满参微调 + packing** | packing 现在正确应用，不再被静默忽略。 | MoE 模型训练速度提升 |
| **Mistral 工具调用训练** | 移除了对所有工具调用要求 9 字符字母数字 ID 的错误校验。 | Nemo、Mixtral 8x22B、Mistral Small 3.2 训练正常进行 |

## 5. 稳定性与回退问题

| 严重程度 | 问题 | 状态 | 修复 PR |
|----------|-------|--------|--------|
| **高** | FP8/NVFP4/MXFP4 上训练的 LoRA 被重新加载为 16 位，导致基模型以量化形式才能放入的 GPU 上发生 OOM。 | 已修复 | [#26754](https://github.com/unslothai/unsloth/pull/26754) |
| **高** | `generate(..., past_key_values=prefix_cache)` 在 Llama/Qwen3/Mistral + transformers 5.24+ 上抛出 `ValueError`。 | 已关闭（无关联 PR） | — | [#24843](https://github.com/unslothai/unsloth/issues/24843) |
| **中** | `llama-server` 在 Qwen3.8 MTP + `--split-mode tensor` 下于 `llama_draft_head_is_metal()` 中中止。 | 待处理 | — | [#26547](https://github.com/unslothai/unsloth/issues/26547) |
| **中** | Studio 即使在空闲状态下 VRAM 占用也偏高（WebView UI + Python 后端）。 | 待处理 | — | [#21946](https://github.com/unslothai/unsloth/issues/21946) |
| **中** | MCP server 开关在每次新建对话时重置为关闭（回退）。 | 待处理 | — | [#26234](https://github.com/unslothai/unsloth/issues/26234) |
| **中** | Model Hub → On Device 在缓存模型标签为空时崩溃。 | 待处理 | — | [#26095](https://github.com/unslothai/unsloth/issues/26095) |
| **中** | Studio 远程访问：关闭时错误提示误导、缺少浏览器重试机制、对话列表偶发为空。 | 待处理 | — | [#24711](https://github.com/unslothai/unsloth/issues/24711) |
| **低** | 截图工具无法捕获鼠标光标。 | 待处理 | — | [#26162](https://github.com/unslothai/unsloth/issues/26162) |
| **低** | 收藏夹拖拽排序仅对前 6 项生效。 | 待处理 | — | [#26659](https://github.com/unslothai/unsloth/issues/26659) |

## 6. 这对应用开发者意味着什么

**Studio 与桌面端：**
- 多轮 agent 工作流（网页搜索、终端、Python 执行）现在在 Qwen3.6、Kimi-K2.6、LFM2.5-24B 及同类模型上受益于跨消息的持久化思考——agent 在重复任务时将减少冗余推理。依赖这些模型时请确认 `preserve_thinking` 开关的行为符合预期。([#26753](https://github.com/unslothai/unsloth/pull/26753), [#26693](https://github.com/unslothai/unsloth/pull/26693))
- MCP server 开关回退问题（[#26234](https://github.com/unslothai/unsloth/issues/26234)）意味着新建对话时工具启用的聊天会静默失去 MCP 访问。在补丁发布前，请显式重新启用 MCP server 或实现启动钩子来重新配置。

**训练：**
- 若在 NVFP4 或 MXFP4 基底模型上进行微调，请立即拉取最新版本——[#26644](https://github.com/unslothai/unsloth/pull/26644) 中的舍入修复意味着已有 LoRA 可能静默丢失了小权重更新；关键适配器请考虑重新训练。
- Adafactor + FSDP2 现已成为显存受限多 GPU 微调的可选优化器路径。([#26757](https://github.com/unslothai/unsloth/pull/26757))
- 视觉模型在纯文本数据集上微调时现消耗显著更少的 VRAM。([#26720](https://github.com/unslothai/unsloth/pull/26720))

**推理与服务：**
- 单 GPU 桌面用户升级后请监控空闲 VRAM；WebView 后端回退问题（[#21946](https://github.com/unslothai/unsloth/issues/21946)）尚未修复。
- ARM64 CUDA 上的 DGX Spark 用户仍缺少 GPU 加速的音频处理能力；可提交 issue 或预期 CPU 绑定的音频生成。([#25992](https://github.com/unslothai/unsloth/issues/25992))

---

*日报数据来源于 github.com/unslothai/unsloth 于 2026-12-26 的活动。*

</details>

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*
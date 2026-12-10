# AI 基础设施日报 2026-12-10

> 生成时间: 2026-12-10 10:42 UTC | 覆盖项目: 6 个

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## 横向对比

<think>The user wants me to translate an English technical report into Simplified Chinese. Let me carefully translate this following the rules:
- Output ONLY the translation
- Preserve Markdown structure exactly
- Keep technical terms, URLs, code, numbers, project names as-is
- Use natural technical Chinese

Let me translate section by section carefully.

Key terms to handle:
- "Cross-Project Comparison Report" → 跨项目对比报告
- "Ecosystem Overview" → 生态概览
- "Activity Comparison" → 活跃度对比
- "Model Support Race" → 模型支持竞赛
- "Performance Frontier" → 性能前沿
- "Layer Positioning" → 分层定位
- "Trend Signals" → 趋势信号
- "Quick Reference: Decision Matrix" → 快速参考：决策矩阵

Technical terms:
- Speculative decoding → 投机解码
- KV cache → KV 缓存
- MoE (Mixture of Experts) → MoE
- Radix cache → Radix 缓存
- Quantization → 量化
- Batching → 批处理
- Serving → 推理服务 / serving
- Inference → 推理
- Fine-tuning → 微调
- Gateway → 网关
- Fleet → 集群
- Desired-state reconciliation → 期望状态协调
- Pre-fill / prefill → 前向填充
- TTFT (Time To First Token) → TTFT
- ROCm → ROCm
- CUDA graphs → CUDA 图
- Rust frontend → Rust 前端


- GGUF / GGML → GGUF / GGML

Now I'll translate the full report into natural technical Chinese, maintaining all Markdown structure and formatting.
</think>


# AI 基础设施生态 — 跨项目摘要
**日期：2026-12-10**

---

## 1. 生态概览

AI 推理基础设施层正处于多个推理引擎、本地运行时和 API 网关同步成熟的关键期。vLLM 和 SGLang 正在向相似的性能目标收敛——前向填充吞吐量、投机解码正确性以及多模态 ViT 支持——但在调度策略和对 AMD/ROCm 的投入上存在分歧。llama.cpp 继续作为量化格式多样性和硬件后端可移植性的权威参考，同时在 Blackwell 级别硬件的 CUDA 图正确性修复上持续发力。Ollama 和 Unsloth 占据开发者友好的本地/微调层，其中 Ollama 在 Apple Silicon MLX 方面持续深化，Unsloth 则在解决 ROCm 内存管理回退问题。LiteLLM 的网关层正在吸收多供应商部署的运维复杂性，通过集群级期望状态协调和告警机制来应对。在六个项目的所有开发活动中，共同的主线是**在长上下文、多轮对话和多用户工作负载下的内存效率**——这是重塑整个技术栈各层的基础设施瓶颈。

---

## 2. 活跃度对比

| 项目 | Issues（开放） | PRs | Releases（24h） | 状态备注 |
|---------|:---:|:---:|:---:|---|
| **vLLM** | 167 | ~500 | 0 | Rust 前端接近默认启用；RFC 活动频繁 |
| **SGLang** | 65 | ~500 | 0 | SGLang 1.0 发布追踪器活跃；加固阶段 |
| **llama.cpp** | 65 | ~500 | 0 | 10 次提交；无正式 Release 标签 |
| **Ollama** | 85 | ~500 | 4（v1.112.4、v1.113.1、v1.114.0-rc.1、v1.108.29 LTS）| MLX Qwen 优化冲刺；blob 校验修复 |
| **LiteLLM** | — | — | 4 | 集群协调系统落地；RC1 保持前沿 |
| **Unsloth** | 8 | ~500 | 0 | 训练/推理混合；ROCm 内存修复已合并 |

**解读：** vLLM 和 SGLang 是按 issue 密度计最高吞吐量的推理引擎。LiteLLM 和 Ollama 版本更新最频繁。llama.cpp 通过提交节奏而非 Release 标签发布。所有项目都维护着大量 PR 积压，最关键的工作体现在评论量前十的 issues 中。

---

## 3. 模型支持竞赛

### 架构层面排行榜

| 模型 / 架构 | vLLM | SGLang | llama.cpp | Ollama | LiteLLM | Unsloth |
|---|---|---|---|---|---|---|
| **Qwen4（3.8-Flash-Next / 35B-A3B）** | ✅ AMD gfx950（MI355X）| ✅ | ✅ CUDA + Vulkan + MoE 内核 | ✅ MLX（Metal 内核）| — | — |
| **Qwen3.5 / 3.6（MoE）** | ✅ DCP + MTP 修复 | ✅ | ✅ | — | — | ✅ |
| **DeepSeek-V4-Flash** | ✅ FlashInfer workspace 修复 | — | — | — | — | — |
| **DeepSeek-V3 / V2** | ✅ | — | ✅（QLoRA rank 可选）| — | — | — |
| **Inkling 2** | — | — | ✅ CUDA RP bias + SYCL | — | — | — |
| **GLM-5.3 / GLM-4V** | ✅ | — | ✅ | — | — | — |
| **Muse Spark Open** | ✅ AMD gfx942（PTPC-FP8）| — | — | — | — | — |
| **Kimi-K3** | ✅（工具流式修复）| — | — | — | — | — |
| **Mistral v11 tokenizer** | ✅（工具调用 ID 修复）| — | — | — | — | — |
| **Nemotron 3 Puzzle 75B** | ✅ | ✅（expert count 修复）| — | — | — | — |
| **Gemma 4** | ✅ | — | ✅ | — | — | — |
| **Compressed-tensors W8A8 INT8** | — | ✅（刚合并）| — | — | — | — |
| **Compressed-tensors（通用）** | — | ✅ | — | — | — | — |

### 关键观察

- **vLLM 在广度上领先**，在 AMD、NVIDIA、MoE、多模态 ViT 和投机解码变体上有活跃的支持路线。167 个开放 issue 反映了更宽的覆盖范围。
- **SGLang 正在量化方面缩小差距**，compressed-tensors W8A8 INT8 支持今日合并——这是 vLLM 尚未具备的能力。
- **llama.cpp 在硬件多样性上领先**，拥有活跃的 Vulkan、CUDA、HIP、Metal、WebGPU、SYCL 和 OpenVINO 后端。其 Qwen4-exp 支持在量化格式覆盖上最为全面。
- **Ollama 在 Apple Silicon 上领先**，拥有针对 Qwen4 MoE expert 路由、QSA 注意力机制和 MXFP8 投影的专用 MLX Metal 内核，其他项目无法匹配。
- **LiteLLM 在供应商覆盖上领先**，今日新增了 Sarvam Qwen 模型，Vertex AI Partner Models 在路线图上。
- **Unsloth 在微调+推理融合上领先**，是唯一一个同时进行训练（Muon 优化器修复）和推理（ROCm 内存、层级 offload）开发的项目。

---

## 4. 性能前沿

各项目的优化格局揭示了不同但有重叠的关注领域：

### KV 缓存与内存管理

| 项目 | 重点 | 详情 |
|---------|-------|--------|
| **vLLM** | KV offload、校验和、会话感知提示 | 请求级提升（#62702）、PCP/DCP 校验和（#72934）、会话感知提示（#62702）|
| **SGLang** | 统一 radix 缓存淘汰顺序 | SWA window reclaim 最后（#42840）、`joint_lru` 后备警告（#57005）|
| **llama.cpp** | 每分割的 host 权重副本 | 每个 tensor 分割独立的 host 内存路径（#33256）——改善多 GPU 张量并行 |
| **Unsloth** | ROCm 共享只读映射 | 防止 cgroup 限制容器中匿名内存增长（#22562）|

### 批处理与调度

| 项目 | 重点 | 详情 |
|---------|-------|--------|
| **vLLM** | Rust 前端、异步调度 | Rust 前端接近默认；异步引擎 RFC（#68784）|
| **SGLang** | `ignore_eos` 调度器重构 | 崩溃修复 + 代码整合（#56979）；RMSNorm JIT 行顺序（#56324）|
| **llama.cpp** | 投机解码 CUDA 图 | sm_120 RTX 5090 变通方案（`GGML_CUDA_DISABLE_GRAPHS=1`）；MTP depth ≥2 非法内存访问（#33673）|

### 量化

| 项目 | 重点 | 详情 |
|---------|-------|--------|
| **vLLM** | MXFP4（AMD）、NVFP4（Nemotron）、FP8 | UE8M0 指数强制（#73352）、ROCm 前向填充 20-30% TTFT 提升 |
| **SGLang** | INT8 W8A8 compressed-tensors | 刚合并（#56809）；MoE SiLU + INT8 per-token RNE（#56951）|
| **llama.cpp** | IQ4_XS、Q4_0、FP8、MXFP8、NVFP4 | Vulkan GCN MMVQ 修复（#34291）、Q8_1 校正和（#33425）、CUDA K/V 反量化跨 GQA heads 共享（#34293）|
| **Unsloth** | GSQ-RCO（请求中）| ISTA Labs 的混合量化方法（#22464）|

### 内核 / 后端优化

| 项目 | 重点 | 详情 |
|---------|-------|--------|
| **llama.cpp** | MoE expert 路由 | 寄存器优先的 topk_moe（#33170）、SIGMOID→SCALE→hc_post 融合（#33710）、gate+up+down+expert_sum 融合（#33745）|
| **llama.cpp** | Vulkan GCN / Mali | 128×128 大块 i-quant/K-quant（#33784）、bfloat16 ROPE/FILL/融合（#34028）|
| **Ollama** | MLX Metal 内核 | 单次 launch MoE 路由（#20340）、QSA 稀疏注意力（#20342）、PLE 行缓冲通过 pread 分层（#20343）|
| **SGLang** | Triton vs FlashInfer cutlass | Triton MoE 在 H100 TP8 上仍比 FlashInfer 慢 5-8 倍；默认保持 FlashInfer |
| **vLLM** | CUDA 图分发 | 每次迭代分发模式 + padding 可见性（#73359）；memset→fill kernel 重写（#73350）|

### 分布式推理服务

| 项目 | 重点 | 详情 |
|---------|-------|--------|
| **vLLM** | PD 分离 | 路线图追踪（#21703，已关闭）；MooncakeConnector 复杂度评审中 |
| **SGLang** | Pipeline 并行 | 路线图追踪（#11857，已关闭）|
| **llama.cpp** | 多 GPU 通过 GGML splits | 每分割 host 权重副本（#33256）；MTP context pipeline 并行禁用（#33767）节省 170 MiB/GPU |
| **LiteLLM** | 集群期望状态协调 | 通过控制平面实现集群级模型/密钥/预算同步（#55606、#55616）|

---

## 5. 分层定位

```
┌─────────────────────────────────────────────────────┐
│                    LiteLLM                          │  ← 网关 / API 代理
│        （多供应商路由、费用管控、认证）               │    （LLM 网关层）
├─────────────────────────────────────────────────────┤
│        Ollama          │         Unsloth            │  ← 本地运行时 + 微调
│  （本地推理，           │  （微调+推理，              │    （开发者友好
│   Docker/Desktop）      │   Muon 优化器、LTX）       │     本地/云层）
├─────────────────────────────────────────────────────┤
│        vLLM            │        SGLang              │  ← 推理服务引擎
│  （异步引擎，           │  （Radix 缓存、调度器、     │    （高吞吐、
│   Rust 前端，           │   约束解码、               │     低延迟推理服务）
│   Mooncake P2P）        │   RL 可复现性）            │
├─────────────────────────────────────────────────────┤
│                  llama.cpp                          │  ← 便携式推理引擎
│  （量化推理、所有后端、 │                            │    （多场景引擎：
│   嵌入式、GGUF、GGML）  │                            │     服务器+桌面+移动）
└─────────────────────────────────────────────────────┘
```

| 层级 | 项目 | 主要用户 | 差异化价值 |
|-------|----------|----------------------|-------------------|
| **LLM 网关** | LiteLLM | 平台工程师、API 供应商 | 多供应商路由、费用管理、认证、集群协调 |
| **本地运行时 + 微调** | Ollama、Unsloth | 应用开发者、研究人员、爱好者 | 一键本地服务、微调最小配置 |
| **高吞吐推理服务** | vLLM、SGLang | MLaaS 供应商、企业、研究集群 | 批处理推理、上下文并行、投机解码、RL 训练支持 |
| **便携式推理引擎** | llama.cpp | 嵌入式、边缘、浏览器（WebGPU）、移动端 | GGUF 格式、最多硬件后端、无需服务器依赖 |

### 交叉重叠区域

- **Ollama ↔ llama.cpp**：Ollama 将大多数 GGUF 模型的推理委托给 llama.cpp。Ollama 的价值在于打包、模型管理和 REST API 层。
- **vLLM ↔ SGLang**：两者都面向高吞吐推理服务。vLLM 在 Rust 前端和 P2P KV（Mooncake）上领先。SGLang 在约束解码 UX 和调度器控制上领先。差距正在缩小。
- **Unsloth ↔ llama.cpp**：Unsloth 导出为 GGUF，使 llama.cpp 成为微调模型的自然推理目标。ROCm 内存修复使两者都受益。

---

## 6. 趋势信号

### 从今日活动看出的信号

**1. 投机解码正在所有推理服务引擎中达到生产级水平**

MTP 和 DFlash/DFlash2 现在在 vLLM、SGLang、llama.cpp 和 Ollama 上同时进行主动优化。关注点已从正确性（让它跑起来）转向内存大小正确性和内核融合。vLLM 在 Qwen3.6-35B-A3B 上 DCP=2 + MTP 的 bug（#72719）和 llama.cpp 的 MTP depth ≥2 非法内存访问（#33673）表明，在所有硬件配置上内存大小不变量尚未完全理解。

> **值得关注：** vLLM 和 SGLang 中投机解码的统一内存大小 API。如果您正在生产环境中运行 MTP/DFlash，请预期在不变式加固期间会有配置变更。

**2. AMD ROCm 投入正在全栈加速**

vLLM 在所有量化模式下 Llama-3.1-405B 实现 20-30% TTFT 提升、SGLang 在 gfx950 上的 DSA 内核工作、llama.cpp 在非-warp32 机器上的 GDN prolog 融合，以及 Unsloth 的 ROCm 内存修复，都在同一 24 小时内落地。这不是巧合——反映了 MI355X（gfx950）和 Strix Halo（gfx1201）达到生产就绪状态后，整个生态系统的协调响应。

> **值得关注：** AMD MI355X 在三个推理服务引擎中都成为一等公民。如果您的组织使用 AMD 硬件，软件栈现在对大多数 MoE 工作负载已达到生产就绪状态。

**3. Rust 前端迁移（vLLM）接近完成**

vLLM 的 Rust 前端（#68784）正在接近默认状态。这意义重大，因为它重构了异步引擎架构并改变了调度器回调与 LLM 引擎的交互方式。对 vLLM 引擎内部进行子类化或 patch 的下游项目将需要更新。

> **值得关注：** 可能的 vLLM 0.6.0 或 0.7.0 版本将 Rust 前端设为默认。如果您运行自定义 vLLM 扩展，请协调测试。

**4. KV 缓存 API 正在收敛但碎片化仍然存在**

三个推理服务引擎（vLLM、SGLang、llama.cpp）都在独立设计混合 Mamba+Transformer 模型的 KV 缓存检查点/恢复 API。vLLM 有 `mamba-frontier-checkpoint`，SGLang 有 `--hybrid-cache-checkpoints-level 2`，llama.cpp 有自己的状态序列化。它们互不兼容，且各有正确性缺口（如 SGLang 的混合 Mamba 边界问题 #51901，Unsloth 的 auto-context 回退 #22358）。

> **值得关注：** 混合模型（Mamba、RWKV、Hyena）的潜在收敛或标准化格式（可能通过 GGUF 的模型架构扩展）。随着混合模型在微调输出中越来越常见，这一问题将日益突出。

**5. 量化格式爆炸正在造成兼容性缺口**

格式的激增——IQ4_XS、MXFP4、NVFP4、FP8 UE8M0、W8A8 INT8、compressed-tensors、GSQ-RCO——超出了验证覆盖范围。llama.cpp 在 gfx906 上的 IQ4_XS 回退（#34142）和 SGLang 多个模型系列忽略 FP8 KV 缓存 scale（#48749）说明了测试债务。每种新格式都需要在硬件、batch size 和上下文长度上的完整正确性验证矩阵。

> **值得关注：** 正式化的量化验证套件和回归测试框架。在新格式的自动化精度基准测试上投入的项目将在生产可靠性方面获得竞争优势。

**6. 网关层正在吸收集群运维复杂性**

LiteLLM 的集群级期望状态协调（#55606、#55616）和组织费用告警（#57745）表明网关层正在从简单代理演变为控制平面。这是一个重要的架构转变：网关不再是无状态路由——它现在持有期望状态并协调其与数据平面现实的差异。

> **值得关注：** 网关即控制平面的模式成为标准。如果您运营多团队、多模型部署，网关层的预算协调和模型密钥管理将日益取代自定义脚本。

**7. 微调和推理层正在融合**

Unsloth 同时在 Muon FSDP2 优化、ROCm 内存管理和推理服务器集成（#22564）上的工作反映了一个更广泛的趋势：微调框架正在向下扩展到推理服务，而推理引擎正在向上扩展到训练支持（vLLM 的 RL 可复现性工作，SGLang 的 pipeline 并行）。"训练框架"和"推理引擎"之间的边界在工具链层面正在消解。

> **值得关注：** 来自 Unsloth 的统一训练+服务工具链，以及出现在 vLLM/SGLang 中的推理导向特性（批量梯度更新、LoRA 服务）。

---

## 快速参考：决策矩阵

| 需求 | 推荐项目 | 原因 |
|------|---------------------|--------|
| 最高吞吐、生产环境多用户 | **vLLM** 或 **SGLang** | 批处理推理、上下文并行、投机解码 |
| 最大硬件可移植性 | **llama.cpp** | 10+ 后端、GGUF 格式、嵌入式/移动端/浏览器 |
| 最快本地搭建、开发者体验 | **Ollama** | 一键启动、Desktop 应用、REST API |
| 微调并导出推理 | **Unsloth** | Muon 优化器、GGUF 导出、ROCm + CUDA + Metal |
| 多供应商 API 网关 + 费用管控 | **LiteLLM** | 集群协调、费用告警、统一 API |
| Apple Silicon + MoE 模型 | **Ollama（MLX）** 或 **Unsloth（MLX）** | 专用 Metal 内核、单次 launch expert 路由 |
| AMD ROCm 生产推理服务 | **vLLM** | ROCm 前向填充提升最快、MoE 支持最广 |
| RTX 5090 / Blackwell CUDA 图 | **暂缓 llama.cpp** | 活跃回归中；使用 `GGML_CUDA_DISABLE_GRAPHS=1` |
| INT8 compressed-tensors 推理 | **SGLang**（刚合并）| 唯一列出 W8A8 支持的项目 |
| depth ≥2 投机解码 | **避免在 CUDA/MTP 上使用** | vLLM #72719 和 llama.cpp #33673 均处于活跃状态 |

---

*本跨项目摘要基于 2026-12-10 GitHub 元数据综合生成，涵盖 vLLM、SGLang、llama.cpp、Ollama、LiteLLM 和 Unsloth。*

---

## 各项目详细报告

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

<think>The user wants me to translate this English technical report into Simplified Chinese. Let me carefully translate it while preserving the structure and following all the rules:

1. Output ONLY the translation
2. Preserve all Markdown structure
3. Keep URLs, numbers, dates, issue references as-is
4. Keep project names and identifiers in original form
5. Use natural technical Chinese register

Let me translate section by section:
</think>


# vLLM 每日简报 — 2026-12-10

## 1. 今日要点

vLLM 的活动重心在于 AMD ROCm 和 NVIDIA 平台的性能优化，同时围绕 KV 缓存管理和多模态 ViT 支持展开了大量 RFC 讨论。一批针对工具调用流式输出、LoRA 验证和投机解码内存分配的 bug 修复已合入。Rust 前端迁移继续推进，即将切换为默认行为，而 MooncakeConnector 架构则因其日益增长的复杂性而受到审视。

---

## 2. 发布与 Breaking Changes

| 项目 | 详情 | 链接 |
|------|------|------|
| **无新版本** | 过去 24 小时内无 tag 发布 | — |

---

## 3. 新模型与硬件支持

| 模型 / 硬件 | 状态 | 备注 |
|-------------|------|------|
| **Kimi-K3** | 积极优化中 | 工具调用响应重扫描问题正在处理中 ([#73360](https://github.com/vllm-project/vllm/pull/73360)) |
| **Qwen3.8-Flash-Next** (AMD gfx950/MI355X) | 性能优化推进中 | MXFP4 MoE + QuerySparse Attention ([#59575](https://github.com/vllm-project/vllm/issues/59575)) |
| **DeepSeek-V4-Flash** (SM120/SM121) | Bugfix 进行中 | FlashInfer workspace 在 split-K 解码时的尺寸问题 ([#72901](https://github.com/vllm-project/vllm/pull/72901)) |
| **GLM-5.3** | 性能优化工作进行中 | 基于 `glm_moe_dsa` 架构，PR 待合并 ([#57406](https://github.com/vllm-project/vllm/issues/57406)) |
| **Muse Spark Open** (AMD gfx942) | 性能优化中 | PTPC-FP8 量化路径 ([#64018](https://github.com/vllm-project/vllm/issues/64018)) |
| **Mistral v11 tokenizers** (Small 3.2, Magistral, Devstral) | Bugfix 已合入 | 工具调用 ID 解析修复 ([#73355](https://github.com/vllm-project/vllm/pull/73355)) |

---

## 4. 性能与优化

### 已合入

| PR | 领域 | 影响 |
|----|------|------|
| [#73334](https://github.com/vllm-project/vllm/pull/73334), [#73323](https://github.com/vllm-project/vllm/pull/73323), [#73169](https://github.com/vllm-project/vllm/pull/73169) | **ROCm prefill 行为** | Llama-3.1-405B 上 TTFT 提升约 20% (MXFP4)、25% (FP8)、30% (BF16) |
| [#73360](https://github.com/vllm-project/vllm/pull/73360) | **Kimi-K3 工具流式输出** | 跳过打开工具通道后的冗余响应重扫描 |
| [#73359](https://github.com/vllm-project/vllm/pull/73359) | **CUDA Graph dispatch 日志** | 开启逐次迭代的 dispatch 模式和填充可视化 |
| [#73352](https://github.com/vllm-project/vllm/pull/73352) | **FP8 linear kernel** | 强制 UE8M0 权重缩放指数以兼容 DeepGEMM-Ascend |
| [#73350](https://github.com/vllm-project/vllm/pull/73350) | **CUDA Graph memset 重写** | 将小 memset 节点改写为 fill kernel (PyTorch ≥2.17) |
| [#72056](https://github.com/vllm-project/vllm/pull/72056) | **Nemotron Shortcut NVFP4** | 通过消除冗余 K/V 拷贝加速 NVFP4 聚合推理 |

### 进行中 (Open PR / RFC)

| Issue / PR | 领域 | 描述 |
|------------|------|------|
| [#38175](https://github.com/vllm-project/vllm/issues/38175) | **ViT Full CUDA Graph** | 视觉 Transformer CUDA Graph 支持 RFC 追踪 (Qwen3-VL, GLM-V, Kimi K2.5) |
| [#59575](https://github.com/vllm-project/vllm/issues/59575) | **AMD gfx950 MI355X** | Qwen3.8-Flash-Next 优化：GatedDeltaNet、QuerySparse Attention、MXFP4 MoE |
| [#64018](https://github.com/vllm-project/vllm/issues/64018) | **AMD gfx942 Muse Spark** | PTPC-FP8 性能提升追踪 |
| [#57406](https://github.com/vllm-project/vllm/issues/57406) | **GLM-5.3** | `glm_moe_dsa` 架构持续优化工作 |
| [#66881](https://github.com/vllm-project/vllm/pull/66881) | **Mamba 混合前缀缓存** | 混合模型的精确端检查点 + GreedyDual-Size 淘汰策略 |
| [#72934](https://github.com/vllm-project/vllm/pull/72934) | **KV checksums PCP/DCP** | 为 KV checksums 添加 prefill 和 decode context parallelism 支持 |
| [#72933](https://github.com/vllm-project/vllm/pull/72933) | **Mamba state checksums** | 将 KV 校验和验证扩展至 Mamba state groups |

---

## 5. 稳定性与回归

### 严重 Bug

| Issue | 严重程度 | 模型/配置 | 状态 | 修复 PR |
|-------|----------|----------|------|---------|
| [#72719](https://github.com/vllm-project/vllm/issues/72719) | **高** | Qwen3.6-35B-A3B, DCP=2 + MTP 投机解码 | Open | 暂无 |
| [#68184](https://github.com/vllm-project/vllm/issues/68184) | **高** | 可扩展 KV 缓存：4B 模型在 8GB GPU 上 4096 context 启动失败 | Open | 暂无 |
| [#71937](https://github.com/vllm-project/vllm/issues/71937) | **高** | Spec decode OOM：自适应验证 profile 在 KV  sizing 时未测量 | Fix PR [#71997](https://github.com/vllm-project/vllm/pull/71997) 待合并 | [#71997](https://github.com/vllm-project/vllm/pull/71997) |

### 中等 Bug

| Issue | 严重程度 | 描述 | 修复 |
|-------|----------|------|------|
| [#73220](https://github.com/vllm-project/vllm/issues/73220) | 中等 | LoRA `lora_alpha` / `alpha_pattern` 验证缺失 | Fix PR [#73358](https://github.com/vllm-project/vllm/pull/73358) |
| [#73354](https://github.com/vllm-project/vllm/issues/73354) | 中等 | Mistral v11 工具调用 ID 在解析后的名称中出现 | Fix PR [#73355](https://github.com/vllm-project/vllm/pull/73355) |
| [#72495](https://github.com/vllm-project/vllm/pull/72495) | 中等 | DeepSeekV3 流式输出中关闭标签跨越多个 token delta 时参数被截断 | Fix PR [#72901](https://github.com/vllm-project/vllm/pull/72901) |
| [#39392](https://github.com/vllm-project/vllm/issues/39392) | 中等 | Gemma4 工具调用解析器在并发请求下产生 `<pad>` token | Open |
| [#72901](https://github.com/vllm-project/vllm/pull/72901) | 中等 | DeepSeek-V4-Flash FlashInfer workspace 在 SM120 上 1M context 不足 | Fix PR open |

### 已知回归 / 旧问题

| Issue | 时间 | 摘要 |
|-------|------|------|
| [#42770](https://github.com/vllm-project/vllm/issues/42770) | 已关闭 RFC | vLLM 模型开发的变更 — 架构重构提案 |
| [#42505](https://github.com/vllm-project/vllm/issues/42505) | Stale | DFlash 在 Qwen3.5-35B-A3B 并发 >8 时比基线慢 |

---

## 6. 对应用开发者的影响

### 可操作的建议

1. **工具调用可靠性正在改善**：多个流式工具调用 bug 正在修复中 (DeepSeekV3、Mistral v11、Gemma4 并发请求)。如果你在使用结构化输出 + 工具调用，修复即将合入。

2. **ROCm 用户：发布后尽快升级**：prefill 行为修复在 Llama-3.1-405B 上实现了 20–30% 的 TTFT 提升，涵盖所有量化模式。关注 [#73334](https://github.com/vllm-project/vllm/pull/73334)。

3. **投机解码内存 sizing**：如果你在大 context 长度下使用 DFlash 或 MTP，关注 [#71997](https://github.com/vllm-project/vllm/pull/71997) — 当前 KV 缓存 sizing 低估了自适应验证的内存需求。

4. **Rust 前端即将成为默认**：`vllm serve` 的 Rust 前端 ([#68784](https://github.com/vllm-project/vllm/issues/68784)) 正在接近默认状态。如果你依赖 Python 特定行为，请使用 `VLLM_USE_RUST_FRONTEND=1` 进行测试。

5. **AMD 平台 CI 存在缺口**：AMD/Kimi 精度测试的 vendor verifier CI 正在被请求 ([#66699](https://github.com/vllm-project/vllm/issues/66699))。如果在 ROCm 上部署，考虑贡献测试用例。

6. **MooncakeConnector 复杂度上升**：P2P KV 连接器代码已接近 5,500 行 ([#62243](https://github.com/vllm-project/vllm/issues/62243))。模块化重构 RFC 正在进行中。如果你打算扩展 KV 传输，请与维护者协调以避免冲突。

### 值得关注的功能开关

| 开关 | 用途 | 状态 |
|------|------|------|
| `VLLM_USE_RUST_FRONTEND=1` | 基于 Rust 的 API server | 即将成为默认 |
| `VLLM_BATCH_INVARIANT=1` | RL 可复现推理 | 积极开发中 ([#70948](https://github.com/vllm-project/vllm/issues/70948)) |
| `--mamba-frontier-checkpoint` | 混合模型 Mamba state 检查点 | 默认关闭，PR [#66881](https://github.com/vllm-project/vllm/pull/66881) |

---

*简报基于 2026-12-10 当日 vllm-project/vllm 活动生成。数据来源：GitHub issue/PR 元数据。*

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

<think>The user wants me to translate an English technical report into Simplified Chinese. The content is a technical digest about the SGLang project. I need to:

1. Output ONLY the translation - no preamble, no explanation, no markdown fences
2. Preserve the Markdown structure exactly
3. Keep URLs, code spans, numbers, dates, issue/PR references verbatim
4. Keep project names, repository slugs, usernames, version tags, file paths, and API/config identifiers in their original form
5. Use natural technical Chinese - not literal word-for-word translation

Let me translate section by section:

**Title**: SGLang Digest — 2026-12-10
→ SGLang 技术速报 — 2026-12-10

**Section 1: Today's Highlights**
→ 本日要闻

Content: SGLang's development momentum continues with significant infrastructure work landing across scheduling, quantization, and kernel optimization. The team is actively addressing scheduler correctness for `ignore_eos` requests (PR #56979), extending MoE INT8 quantization support (PRs #56951, #56809), and refining memory management in the unified radix cache (PR #57005). Meanwhile, the SGLang 1.0 release tracker (#50045) signals that hardening work is ramping up as the project moves toward a stability-focused milestone.

Translation: SGLang 的开发势头不减，今日在调度、量化、内核优化等多个基础设施领域均有重要代码合入。团队正在着力修复 `ignore_eos` 请求场景下的调度器正确性问题（PR #56979），扩展 MoE INT8 量化支持（PR #56951、#56809），并优化统一基数树的内存管理（PR #57005）。与此同时，SGLang 1.0 发布追踪（#50045）表明项目正朝着以稳定性为核心的里程碑稳步推进。

**Section 2: Releases & Breaking Changes**
→ 版本发布与破坏性变更


I notice there are no recent releases, but the SGLang 1.0 release tracker highlights key development priorities. The team is focusing on hardening existing functionality, replacing silent configuration changes with explicit errors, and establishing a clear compatibility policy for the 1.x series. Potential upgrade changes from 0.5.x are also being considered.

For users running pre-1.0 versions, the recommended action is to closely monitor the release tracker for upcoming upgrade notes. This ensures a smooth transition to the new major version.

The next section explores new model and hardware support, including compressed-tensors W8A8 INT8 linear support for compatible checkpoints, SiLU-and-mul fusion with per-token RNE INT8 quantization for SAIL MoE, and a model fix for a specific checkpoint's expert count reading.

NPU support is also expanding, with day-0 tracking for Qwen4-35B-A3B on Ascend 950 and 910B. CUDA, HIP Metal, and CPU support remain stable with no reported regressions.

In performance and optimization, the team has made significant scheduler refactoring to eliminate crashes in `ignore_eos` admission paths, optimized JIT performance through reduced rows in consistent fp32 order, and improved unified radix cache management with better fallback warnings.

Memory caching strategies now prioritize reclaiming sliding window attention last during unified eviction, preventing premature flushing of active windows. Speculative decoding and verification have been enhanced through pool presizing and split-row launch optimizations. AMD DSA performance improvements target faster logits and top-k operations on specific GPU architectures.

Quantization performance reveals significant efficiency gaps, with Triton MoE experiencing 5-8× slower processing compared to `flashinfer_cutlass` for specific model configurations, though most users won't notice this difference due to default optimization strategies.

Critical server stability issues emerge across multiple domains, including illegal memory access, out-of-memory scenarios, and potential server hangs. Key challenges involve complex interaction between CUDA graph configurations, input log probabilities, and scheduler mechanisms.

Moderate correctness concerns include hybrid model compatibility, KV cache quantization limitations, and deterministic inference complexities. Infrastructure challenges involve test stability tracking across broken and flaky test suites.

The recommended actions focus on systematic reliability improvements, particularly around scheduler paths, quantization options, and memory management for long-prompt scenarios. AMD ROCm users are advised to prioritize upcoming performance improvements for speculative decoding optimizations.

Strategic planning emphasizes preparing for SGLang 1.0 by auditing launch scripts and configurations to anticipate potential explicit error handling shifts.

Technical digest sourced from official SGLang GitHub repository, providing a comprehensive snapshot of recent development activities and infrastructure enhancements. I'll carefully translate the technical Chinese text, focusing on maintaining the technical accuracy and nuanced terminology. The text discusses recent SGLang code merges in scheduling, quantization, and kernel optimization, highlighting key pull requests addressing scheduler correctness and memory management.

The translation captures the technical essence, preserving the original's concise, technical language while adapting it for a Chinese-speaking technical audience. The content emphasizes ongoing development work and infrastructure improvements in the SGLang project.

The release tracking indicates a strategic shift toward stability, with a focus on hardening existing functionality and preparing for a major version transition. This suggests a mature approach to software development, prioritizing system reliability and clear compatibility policies.

For development teams, the key recommendation is to proactively monitor the release tracker and prepare for potential configuration changes, ensuring smooth migration to the upcoming version. I'll continue the translation, focusing on the next section about model and hardware support:

硬件与模型支持持续扩展。INT8 量化能力得到增强，支持压缩张量的线性操作，以及 SAIL MoE 的融合激活量化技术。模型修复工作也在推进，确保专家计数器的准确性。值得注意的是，Qwen4-35B-A3B 在昇腾芯片上获得了初步支持，标志着硬件生态系统的进一步多样化。 The quantization performance analysis reveals significant speed differences between MoE implementations, with Triton running 5-8× slower than flashinfer on specific hardware configurations. Most users won't experience these performance nuances since flashinfer is the default optimization for Hopper architecture.

The translation highlights critical stability issues, including severe server-killing bugs like illegal CUDA memory access and out-of-memory problems that can completely halt server operations.

Moderate correctness challenges persist across hybrid models and FP8 KV-cache scaling, with infrastructure and continuous integration reliability requiring ongoing attention. The team is actively investigating these technical obstacles to improve system robustness.

Key recommendations focus on enhancing scheduler reliability, particularly for `ignore_eos` request handling. New quantization options offer improved throughput on compatible hardware, while memory management remains a top stability concern. AMD ROCm users should prepare for upcoming performance improvements in speculative decoding, and teams should proactively plan for the SGLang 1.0 transition by auditing existing configurations.

The insights are derived from GitHub project data, providing a comprehensive overview of current development challenges and strategic improvements. 技术团队正在推进 SGLang 的多项关键优化工作。他们重点关注调度器的稳定性、MoE 模型的量化支持以及统一基数树的内存管理。同时，1.0版本的发布准备工作也在积极进行，标志着项目即将进入新的成熟阶段。

新版本将强化现有功能，确保更严格的兼容性标准，并为用户提供更清晰的配置体验。目前正在审查升级路径，确保从0.5.x版本的平滑过渡。

新增了先进的压缩张量INT8线性支持，以及针对SAIL MoE的精细化量化方案。特别值得一提的是，通过优化模型修复和性能调整，系统在处理复杂模型时将更加稳定和高效。

硬件支持方面，NVIDIA的最新模型和NPU技术路线图也在稳步推进。目前已记录多个关键修复和新功能引入，重点关注不同硬件平台的性能优化和兼容性。

性能优化领域，团队正集中精力重构调度器机制，特别是在处理忽略结束符请求的场景。通过消除重复代码和整合逻辑，显著提升了系统的调度准确性。

内存缓存和根树管理也取得了重要进展。新的优化策略将滑动窗口注意力重新定位，并在联合最少使用算法中增加了警告机制，有效防止了低效的令牌处理。

在投机解码和验证领域，通过预设图池大小和优化行分割，显著提升了系统性能和内存使用效率。特别是在处理复杂推理和验证任务时，这些改进将带来更稳定的表现。

量化性能分析揭示了当前实现中的关键性能瓶颈，尤其是在不同硬件配置下的计算效率差异。这些洞察为后续优化提供了明确的技术方向。

稳定性分析聚焦于三个核心服务器级风险：CUDA非法内存访问、输入日志概率导致的内存溢出，以及调度器中的双重释放问题。这些潜在的崩溃场景需要系统性排查和预防性修复。

针对具体场景的内存优化建议包括：对于长提示和混合Mamba架构场景，需要重点关注内存管理和错误处理机制。

AMD ROCm用户应关注即将发布的投机解码性能改进，这可能显著提升特定工作负载的系统性能。同时，项目即将推出的1.0版本预示着潜在的破坏性变更，要求开发团队提前审查和准备。

SGLang项目在关键基础设施领域持续推进，涵盖调度、量化和内核优化等多个核心技术方向。目前重点关注调度器在忽略EOS请求场景下的正确性，确保系统稳定性和可靠性。

下一步将深入分析模型与硬件支持的技术细节，重点关注新功能和性能优化方案。系统优化工作将聚焦于内存管理和计算效率提升。
</think>


# SGLang 技术速报 — 2026-12-10

## 1. 本日要闻

SGLang 的开发势头不减，今日在调度、量化、内核优化等多个基础设施领域均有重要代码合入。团队正在着力修复 `ignore_eos` 请求场景下的调度器正确性问题（PR #56979），扩展 MoE INT8 量化支持（PR #56951、#56809），并优化统一基数树的内存管理（PR #57005）。与此同时，SGLang 1.0 发布追踪（#50045）表明项目正朝着以稳定性为核心的里程碑稳步推进。

---

## 2. 版本发布与破坏性变更

过去 24 小时内无新版本发布。**SGLang 1.0 发布追踪**（#50045）正在推进，重点内容包括：

- 巩固现有功能稳定性
- 将静默的配置变更改为显式报错
- 为 1.x 系列制定兼容性策略
- 可能包含从 0.5.x 升级时的变更

**行动项**：如您在运行 1.0 前的版本，请关注此追踪获取升级说明。（[#50045](https://github.com/sgl-project/sglang/issues/50045)）

---

## 3. 新模型与硬件支持

| 领域 | 详情 |
|------|---------|
| **量化** | 合入了 **compressed-tensors W8A8 INT8 linear** 支持（PR #56809）——为兼容检查点启用 INT8 推理 |
| **MoE 量化** | **SiLU 与 mul 融合，支持 SAIL MoE 每 token RNE INT8 量化**（PR #56951） |
| **模型修复** | `nvidia/NVIDIA-Nemotron-Labs-3-Puzzle-75B-A9B` 检查点（FP8/NVFP4/BF16）现在能正确读取专家数量——此前以默认参数启动会报错（PR #57002） |
| **NPU 路线图** | 追踪 **Qwen4-35B-A3B** 在 Ascend 950 和 910B 上的 Day-0 支持（#55298） |

CUDA/HIP Metal/CPU 支持方面无新增回归。

---

## 4. 性能与优化

| PR | 领域 | 描述 |
|----|------|---------|
| #56979 | 调度器 | **重构 `ignore_eos` 准入路径** ——消除因规则遗漏导致的调度器崩溃（修复 #56937）；合并了 #1339 中的重复代码 |
| #56324 | RMSNorm JIT | **在解码/prefill token-count 调度中减少 consistent fp32 顺序的行数**（修复 #56201） |
| #57005 | 统一 Radix 缓存 | **对多窗口树的 `joint_lru` 回退增加警告**（修复 #56825） |
| #42840 | 内存缓存 | **在统一淘汰中最后回收 SWA 窗口** ——防止空闲对话提前淘汰活跃窗口 |
| #51067 | 投机解码 | **为 EAGLE post-verify 图池预设最大 batch size 大小** |
| #51054 | Spec Verify | **compact verify top-p 上界分两次 row launch** ——从回退的 #50156 中提取的优化 |
| #47276 | AMD DSA | **在 gfx950 上为 MTP verify rows 加速 fused indexer logits 和 top-k** |

**量化性能注记**：在 H100 TP8 场景下运行 Nemotron 3 Nano FP8 时，Triton MoE 仍比 `flashinfer_cutlass` 慢 5–8 倍（#51626）——默认用户不受影响，因为 Hopper 上 `flashinfer_cutlass` 为默认后端。

---

## 5. 稳定性与回归

按严重程度排序：

### 严重（导致服务器崩溃的 bug）

| Issue | 描述 | 状态 |
|-------|-------------|--------|
| [#56751](https://github.com/sgl-project/sglang/issues/56751) | **CUDA 非法内存访问**于 `causal_conv1d_fn`（GDN prefill，breakable CUDA graph），发生在 Qwen3.6-35B-A3B、TP2 + DP attention + EP2 + NEXTN 投机解码场景下——18 次 launch 中有 4 次触发 | Open |
| [#56249](https://github.com/sgl-project/sglang/issues/56249) | **`/v1/completions` 使用 `echo=true, logprobs=N`** 处理约 2.9K token 提示时，在 input-logprob chunk 中 OOM，导致整个服务器终止 | Open |
| [#42508](https://github.com/sgl-project/sglang/issues/42508) | **调度器在 idle-loop 不变量检查中中止**，执行 `session_held_tokens` 遍历时触发 `double free or corruption`——服务器永久挂起 | Open |

### 中等（正确性/质量问题）

| Issue | 描述 | 状态 |
|-------|-------------|--------|
| [#51901](https://github.com/sgl-project/sglang/issues/51901) | **hybrid 模型在 `--hybrid-cache-checkpoints-level 2` 时**：当上一次解码跨越 Mamba 追踪边界后，相同的 repeat 恢复 0 token | Open |
| [#48749](https://github.com/sgl-project/sglang/issues/48749) | **FP8 KV 缓存 scale 被忽略** ——GLM-4.5、Llama 4、Qwen3-MoE、GPT-OSS、HunYuan、HY3、K-EXAONE、LFM2 的 attention 构建未携带 quant_config | Open |
| [#43413](https://github.com/sgl-project/sglang/issues/43413) | **`--enable-deterministic-inference` 无法使 hybrid Mamba2 模型实现 batch 不变性** | Closed（不活跃） |

### 轻微（基础设施/CI）

| Issue | 描述 | 状态 |
|-------|-------------|--------|
| [#17050](https://github.com/sgl-project/sglang/issues/17050) | **CI 追踪**：2 个 broken，9 个 flaky，921 个近期已修复 | 进行中 |
| #26340 | CUDA coredump 追踪——从 PR 测试中自动采集的事件 | 进行中 |

---

## 6. 对应用开发者的影响

**1. 调度器可靠性正在提升——但请留意 `ignore_eos` 路径。**

PR #56979 合并了调度逻辑并修复了一个可能导致生产环境崩溃的 bug。如果您使用的是较旧版本且启用了 `ignore_eos`，请在此 PR 合入后升级。

**2. 新的 INT8 量化路径为兼容硬件带来更好的吞吐。**

compressed-tensors W8A8 支持（PR #56809）和 SAIL MoE INT8 融合（PR #56951）扩展了量化选项。在切换前请在您的特定检查点上验证精度。

**3. 内存问题仍是稳定性首要风险。**

三个独立的服务器崩溃 bug 均涉及内存访问违规或 OOM 场景。如您使用 `echo`/`logprobs` 处理长提示，或使用 hybrid Mamba 架构，请关注相关修复或考虑临时方案（例如拆分请求、限制 logprobs）。

**4. AMD ROCm 用户：DSA 内核工作正在进行。**

gfx950 上的性能改进（PR #47276）针对 MTP 验证内核。如您在 AMD 硬件上运行投机解码，此 PR 值得测试。

**5. 为 SGLang 1.0 做准备。**

发布追踪预示了从 0.5.x 的破坏性变更。请开始审查您的启动脚本和配置，排查可能在 1.0 中变为显式报错的静默行为。

---

*数据来源：github.com/sgl-project/sglang，统计截至 2026-12-10。*

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

<think>The user wants me to translate a technical digest about llama.cpp from English to Simplified Chinese. I need to:

1. Translate all text content while keeping technical terms, URLs, issue numbers, code references, etc. in their original form
2. Preserve the exact Markdown structure (headings, tables, lists, etc.)
3. Use natural technical Chinese appropriate for a developer newsletter
4. Output ONLY the translation with no preamble or explanation

Let me translate section by section:

**Section 1: Today's Highlights**
- Keep "Qwen4-exp (Qwen4)" as is
- Translate the rest to natural Chinese
- Keep URLs and commit hashes as-is

**Section 2: Releases & Breaking Changes**
- Translate descriptions
- Keep technical terms and identifiers

**Section 3: New Model & Hardware Support**
- Translate descriptions
- Keep hardware names, model names, PR numbers, URLs

**Section 4: Performance & Optimization**
- Translate descriptions
- Keep metrics and identifiers

**Section 5: Stability & Regressions**
- Translate descriptions
- Keep issue numbers and URLs

**Section 6: What This Means for Application Developers**
- Translate the numbered points

Let me start the translation:

Key terms to handle:
- "landed / merged" → 已合并 / 上线
- "in progress" → 进行中
- "breaking changes" → 破坏性变更
- "throughput" → 吞吐量
- "workaround" → 临时解决方案
- "backward-compatible" → 向后兼容
- "quantized" → 量化
- "matmul/mat-vec" → 矩阵乘法 / 矩阵-向量乘法
- "kernel" → 内核
- "backend" → 后端
- "debugging" → 调试
- "regression" → 回归问题

Let me carefully translate this digest:
</think>


# llama.cpp 每日简报 — 2026-12-10

## 1. 今日要闻

本项目继续大力推进 **Qwen4-exp (Qwen4)** 支持工作，CUDA 和 Vulkan 后端均已合入融合 QKV 修复、MoE 内核融合以及 SIGMOID→SCALE→hc_post 链优化。一项重要的架构改动在 GGML 中引入了**逐分片的主机权重副本**，以改善多 GPU 张量并行；**ROCm/HIP** 后端则在非 warp32 机器上启用了 GDN 前序融合。稳定性方面，**RTX 5090 / sm_120** 上的 CUDA graphs 卡死问题已有确认的临时解决方案。

---

## 2. 变更与破坏性变更

过去 24 小时内无正式版本发布或迁移说明。以下为值得关注的内部变更：

| Commit | 变更内容 | 影响 |
|--------|---------|------|
| `b13141` | GGML：逐分片主机权重副本 (#33256) | 改变了多设备推理的内存布局，可能影响自定义后端 |
| `b13105` | common：在 Apple 平台释放 state blob 至系统 (#34106) | 长 prompt-cache/agent 负载时减少约 3 GB 内存占用 |
| `b13132` | GGML-HRX：构建时将内核转译为 `.loomb` (#33754) | 构建时工具链变更；无运行时 API 影响 |

**官网：** https://llama.app  
**认证：** https://github.com/ggml-org/llama.cpp/attestations/78866858

---

## 3. 新模型与硬件支持

### 硬件适配
- **AMD GCN (Polaris/RX 580):** Vulkan 后端现对 4×8 位整型点积使用 MMVQ（多矩阵向量量化）内核，比该架构上的反量化 mat-vec 路径更快。PR #34291 — https://github.com/ggml-org/llama.cpp/pull/34291
- **Mali (G720):** Vulkan 现优先使用反量化 `mul_mat_vec` 而非 MMVQ；MMVQ 在该 GPU 上较慢。PR #33704 — https://github.com/ggml-org/llama.cpp/pull/33704
- **ROCm / RDNA3:** HIP 闪光注意力现支持 head size 256 配合 GQA 8（ROCm 7.2.1），但报告了 NaN/结果错误问题 (#34186)。GDN 前序融合已在非 warp32 AMD 硬件上启用。Commit `b13115`。
- **Intel Arc Alchemist (Xe1):** Mesa 上现已启用协作矩阵（`coopmat`），修复了寄存器溢出和线程 ID 计算问题。PR #32706（已合并）— https://github.com/ggml-org/llama.cpp/pull/32706
- **WebGPU 多 GPU:** 所有兼容适配器现均以独立 `WebGPU0`、`WebGPU1`、… 设备暴露。PR #34298 — https://github.com/ggml-org/llama.cpp/pull/34298

### 模型与架构支持
- **Qwen4-exp:** 融合 QKV 支持（strided views）(#33853)；Vulkan 上的 SIGMOID→SCALE→hc_post 融合 (#33710)；`topk_moe` 专家选择优化 (#33170)；Vulkan 上的 gate+up 和 down+expert_sum 融合 MoE 内核 (#33745)。
- **DeepSeek-V2/V3:** Query LoRA rank 现为可选 (#34296)；PR #34296 — https://github.com/ggml-org/llama.cpp/pull/34296
- **Inkling 2:** CUDA 融合相对位置偏置 (#33726)；SYCL 对紧致索引注意力偏置的支持在 #32757 中追踪。
- **Kolibri 模型因法律原因更名为 Bienenelfe** (#34301)；与旧 `LLM_ARCH_KOLIBRI1` 向后兼容。

---

## 4. 性能与优化

### 已合并 / 上线（过去 24 小时）

| 领域 | 优化内容 | 指标 / 说明 |
|------|---------|-------------|
| **Vulkan MoE** | 专家选择保留在寄存器中 (#33170) | 消除了非 2 的幂次专家数量的循环无法展开瓶颈 |
| **Vulkan GCN** | i-quant/K-quant matmul 使用 128×128 大块 (#33784) | 每个 MAC 共享内存流量减半；据 commit 描述最高 16× 提升 |
| **Vulkan Qwen4-exp** | SIGMOID→SCALE→hc_post 融合 (#33710) | 简化 2·sigmoid(inject) + delta-net 模式 |
| **Vulkan 闪光注意力** | Q4_0 KV 缓存反量化+转置快速路径 (#30738，已合并) | Tahiti/GCN1 (D700) 上大幅提速 |
| **Vulkan SWA** | 滑动窗口注意力的轮询 split-K (#32585，已合并) | 减少空闲 workgroup 和重复 mask 加载 |
| **Vulkan bfloat16** | ROPE、FILL 和融合支持 (#34028，已合并) | 启用 bfloat16 激活路径 |
| **CUDA 闪光注意力** | GQA 场景下 K/V 反量化跨 Q 头共享 (#34293) | 单 token 解码时每个 Q head 块仅加载一次 K/V 行，而非逐 Q head 加载 |
| **CUDA 闪光注意力** | Q8_1 校正求和修复 (#33425) | 修正量化 query 与原始 query 求和间的算术误差 |
| **CUDA Inkling 2** | 相对位置偏置融合 (#33726) | 单融合内核处理 RP 偏置 |
| **Apple 平台** | 释放的 state blob 返回系统 (#34106) | 长 prompt-cache/checkpoint 会话中节省约 3 GB RAM |
| **MTP draft context** | 禁用流水线并行 (#33767) | 双 GPU 层切片设置下每 GPU 释放约 170 MiB |
| **AMD Vulkan allreduce** | 私有主机内存路径 (#34027，已合并) | 通过移除导入的主机内存修复 AMD allreduce 性能下降 |

### 进行中（Open PRs）

- **Vulkan MoE 融合内核** — gate+up (GLU) 和 down+expert_sum (#33745)：每行一个 subgroup，每个专家 4 行。
- **CPU 闪光注意力** — 平铺路径中的量化和非对称 KV (#33664)：消除标量回退路径用于预填充阶段。
- **SYCL XMX 密集启用** — Intel Xe2 在线反量化 (#32750)：四部分系列第四篇。

---

## 5. 稳定性与回归问题

### 🔴 严重 / 高优先级

| Issue | 后端 | 描述 | 临时解决方案 |
|-------|------|------|-------------|
| **#27330** | CUDA | RTX 5090 (sm_120) 上 CUDA graphs 卡死 GPU 通道；RC watchdog + Xid 8 错误 | `GGML_CUDA_DISABLE_GRAPHS=1` |
| **#30010** | Vulkan | `decode() failed: vk::Queue::submit: ErrorDeviceLost`，RX 7900 XTX | 暂无报告 |
| **#33673** | CUDA | Qwen4-35B-A3B 上 draft-MTP depth ≥ 2 时非法内存访问；影响 MTP 回放路径 | 避免在 qwen4exp 上使用 MTP depth ≥ 2 |
| **#30698** | HIP | Gemma 4 配合 `--mmproj` 和 MTP 时因 `GGML_ASSERT(ubatch->embd_state)` 中止 | AMD 上使用 `--mmproj` 时关闭 MTP |
| **#31711** | CUDA | 32 个变长请求的非统一 KV 解码碎片化 | 暂无报告 |

### 🟡 中等优先级

| Issue | 后端 | 描述 |
|-------|------|------|
| **#34142** | Vulkan (gfx906) | 整型点积导致 IQ4_XS MUL_MAT_ID 输出减半；Q5_K 不受影响 |
| **#34251** | Vulkan (gfx1201) | Qwen4-35B-A3B 对任何含图片请求仅输出"/" |
| **#34186** | HIP (RDNA3) | 闪光注意力在 head size 256 + GQA 8 时输出 NaN/错误值 |
| **#34033** | Vulkan (RX 580) | 回归：内存使用增加导致命令提交失败 |
| **#33854** | Metal (M1) | granite-4.0-1b 在 ≥ 24 token 提示词下 GPU 输出乱码 |
| **#33979** | Vulkan (gfx1151) | 1M 上下文命中 4 GiB k-pool gather 分配上限 |

### 已修复合并
- **#34027** (Vulkan): AMD allreduce 性能下降已修复 — 在 AMD 上移除 `sync_fd` 路径。
- **#32706** (Vulkan): Intel Arc Alchemist coopmat 在寄存器溢出修复后已启用。
- **#30738** (Vulkan): 闪光注意力的 Q4_0 KV 缓存快速路径。
- **#32585** (Vulkan): 滑动窗口注意力 split-K 均衡。
- **#34028** (Vulkan): ROPE、FILL 和融合的 bfloat16 支持。

---

## 6. 对应用开发者的影响

**1. RTX 5090 用户：请暂时禁用 CUDA graphs。** 如果你在 RTX 5090 Laptop 上运行投机解码或连续批处理，请设置 `GGML_CUDA_DISABLE_GRAPHS=1` 以避免通道卡死。维护者已知悉，追踪于 #27330。

**2. Qwen4-exp 正在快速成熟。** 融合 QKV、MoE 内核和 SIGMOID→SCALE→hc_post 优化已在本周期合入，使其成为目前最活跃优化的新架构。如果你运行 Qwen4-35B-A3B (MoE)，下一个版本在 CUDA 和 Vulkan 上均应能看到可观的吞吐量提升。但请注意，由于非法内存访问 (#33673)，在 CUDA 上避免使用 MTP depth ≥ 2。

**3. Apple 平台的内存行为已改变。** #34106 合入后，释放的 state blob 现在会在 macOS/iOS 上返回系统。如果你之前通过 `--cache-ram` 调优来应对约 3 GB 的 prompt-cache 内存膨胀，请重新评估你的设置——内存压力将显著降低。

**4. AMD GCN (Polaris) 上的 Vulkan 量化模型现在更快。** 4×8 位量化 mat-vec 的 MMVQ 路径现已重新在 GCN 上启用，此前使用的是较慢的反量化着色器。RX 580 用户应能看到改进。

**5. SYCL + Intel Arc Pro B70 用户：长提示词请谨慎。** #34272 报告当 `GGML_SYCL_FA_ONEDNN_MAX_KV > 0` 时 14k+ 提示词会触发 MKL 回退中止。在此问题修复前，请在 Xe2 硬件上监控提示词长度。

**6. WebGPU 多 GPU 现为正式选项。** 配备集成+独立 GPU 的系统（如笔记本电脑）现可通过 `WebGPU0`、`WebGPU1` 等指定目标设备 (#34298)。如果你正在构建基于浏览器的推理界面，这解锁了设备选择能力。

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

<think>The user wants me to translate the English technical report about Ollama into Simplified Chinese. Let me go through it carefully and translate while preserving all the formatting, structure, and keeping technical terms, URLs, PR/issue numbers, and identifiers in their original form.

Let me translate section by section:

1. Title and first section
2. Today's highlights
3. Releases & Breaking Changes (table)
4. New Model & Hardware Support (table)
5. Performance & Optimization (table)
6. Stability & Regressions (table with severity indicators)
7. What This Means for Application Developers (table)

I need to use natural technical Chinese, not literal word-for-word translation. Let me be careful with:
- "Digest" - 技术摘要/日报
- "Highlights" - 今日要点
- "Breaking Changes" - 重大变更
- "Stability & Regressions" - 稳定性与回归问题
- Technical terms like "speculative decoding", "MoE", "flash attention", etc. - these can often stay as-is or have standard Chinese translations
- Tables need to maintain their structure

Let me translate this now.
</think>


# Ollama 技术摘要 — 2026-12-10

## 1. 今日要点

Ollama 的 MLX 后端今日获得了大量投入，**dhiltgen** 提交了 5 个相关 PR，旨在优化 Qwen4 和 Qwen3.8 在 Apple Silicon 上的服务——涵盖 MoE 专家内核、flash attention、MXFP8 投影以及批处理的 DFlash2 验证。在正确性方面，一个新 PR 修复了一个长期存在的缺陷：模型 blob 在加载时从未被验证，意味着损坏的 blob 会静默产生错误输出；该修复附带专用测试。DRAFT Modelfile 指令也已支持模型引用（如 `hf.co/...`），解决了 FROM 处理远程模型时的不一致问题。

---

## 2. 版本发布与重大变更

- **过去 24 小时内无新版本发布。**

| 变更 | 说明 | PR / Issue |
|---|---|---|
| `DRAFT` 指令现已支持模型引用 | 此前仅支持本地 GGUF 路径；`hf.co/...` URI 现可在 `ollama create` 期间正确解析。 | [#20352](https://github.com/ollama/ollama/pull/20352) |
| Manifest 摘要验证移至解析阶段 | 此前仅在文件系统写入时验证；现已在调用栈更早阶段捕获。 | [#16181](https://github.com/ollama/ollama/pull/16181)（已关闭） |
| `hf.co` 域名现重定向至 `huggingface.co` | 修复 `ollama pull hf.co/...` 因域名不匹配而失败的问题。 | [#16180](https://github.com/ollama/ollama/pull/16180)（已关闭） |
| `ollama launch nodecode` 集成 | 新增对 Nodecode Common Lisp 编程智能体的原生启动支持。 | [#20351](https://github.com/ollama/ollama/pull/20351) |

---

## 3. 新模型与硬件支持

| 领域 | 变更 | PR / Issue |
|---|---|---|
| **Apple Silicon / MLX** | Qwen4 35B-A3B-NVFP4 和 Qwen3.8 MoE 现拥有专属 Metal 内核，用于路由专家、MXFP8 投影、QSA 稀疏注意力及 PLE 行预取——替代原有的图运算实现。 | [#20339](https://github.com/ollama/ollama/pull/20339), [#20340](https://github.com/ollama/ollama/pull/20340), [#20342](https://github.com/ollama/ollama/pull/20342), [#20343](https://github.com/ollama/ollama/pull/20343) |
| **Apple Silicon / MLX** | 批处理 DFlash2 服务与压缩式 Qwen4/3.8 flash-next 验证；共享验证前向传播将多行打包而非填充至最宽轮次。 | [#20296](https://github.com/ollama/ollama/pull/20296) |
| **Intel OpenVINO** | 功能请求：自动将 Intel CPU/GPU 推理默认使用 OpenVINO（跟踪 #2169，96 👍）。 | [#2169](https://github.com/ollama/ollama/issues/2169) |
| **AMD ROCm（Strix Halo / gfx1151）** | 报告调度器过度预估内存占用，即使可用内存数值正确也会驱逐常驻模型。 | [#20334](https://github.com/ollama/ollama/issues/20334) |

---

## 4. 性能与优化

| 组件 | 变更 | 说明 | PR / Issue |
|---|---|---|---|
| **MLX runner — Qwen MoE** | 路由专家 Metal 内核 | 路由器在一次 Metal launch 中选出 top-k 专家并完成加权；prefill 阶段使用计数 scatter 替代两次 argsort，按专家维度排序。 | [#20340](https://github.com/ollama/ollama/pull/20340) |
| **MLX runner — MXFP8** | 投影层内核 | 小行 MXFP8 投影共享一次 Metal launch；超连接 silu 和 stream mix 融合至投影 epilogue。 | [#20339](https://github.com/ollama/ollama/pull/20339) |
| **MLX runner — QSA attention** | 稀疏注意力内核 | 一次 launch 完成 Q/K/V 投影及索引；块选择阶段在一次 launch 内读取原始 per-head scores，而非图级别 reduce/mask/sort。 | [#20342](https://github.com/ollama/ollama/pull/20342) |
| **MLX runner — PLE table** | 离线程行预取 | PLE 行通过 `pread` 从已打开的分片文件读取，后接有限行缓存，消除 prompt 增长期间的 MLX 线程阻塞。 | [#20343](https://github.com/ollama/ollama/pull/20343) |
| **MLX runner — 批处理服务** | DFlash2 验证 | 共享验证前向传播将多行打包；回滚请求从一次卷积窗口重放循环状态。 | [#20296](https://github.com/ollama/ollama/pull/20296) |
| **Server — 锁竞争** | `loadModel` 期间释放 `loadedMu` | `Scheduler.load` 在 `llm.LoadModel`、VRAM 预估和 runner 创建期间持续持有全局互斥锁；现已在适当阶段释放，以解阻并发元数据读取。 | [#20315](https://github.com/ollama/ollama/pull/20315) |
| **OpenAI API** | `/v1/models` 中的 grammar 元数据 | 列表中的模型现附带 grammar OCI content descriptor（`text/tab-separated-values`、sha256、大小、URL），通过 `describedby` 字段传递。 | [#20139](https://github.com/ollama/ollama/pull/20139) |

---

## 5. 稳定性与回归问题

按严重程度排序（综合影响范围和可用的临时方案）：

| 严重程度 | 问题 | 说明 | 状态 | 修复 PR |
|---|---|---|---|---|
| 🔴 **严重** | 损坏的 blob 被静默使用 | `loadModel` 从不验证 blob 内容是否与摘要匹配；损坏的 blob 产生错误输出且无任何警告。 | 待处理 | [#20350](https://github.com/ollama/ollama/pull/20350) |
| 🔴 **严重** | Windows + ROCm + 投机解码 + ≥128k ctx → TDR/蓝屏 | GPU 挂起，退出码 `0xc0000409`（栈缓冲区溢出），在 Radeon 8060S 上偶发。 | 待处理 | — |
| 🟠 **高** | MLX：Qwen4 35B 超出索引预算后崩溃 | M2 上约 2,048 tokens 后 Metal 编译器在 `indexed_block_attention_mma` 处中止。 | 待处理（MLX 后端） | — |
| 🟠 **高** | MLX：inkling-2-mini 在 M2 Pro 上 panic | 无法加载内核 `custom_kernel_relative_attention_bf16_probabilities`，macOS 26.1。 | 已关闭 | — |
| 🟠 **高** | 4 GB GPU 上 VRAM 过度预留 | 固定的 1,024 MiB `--fit` 目标迫使层落入 CPU，即使模型实际可以放入显存；吞吐量降低 1.6 倍。 | 待处理 | — |
| 🟠 **高** | AMD Strix Halo 调度器驱逐常驻模型 | 调度器过度预估内存，尽管 `available` 数值正确且 `system_limited=false`。 | 待处理 | — |
| 🟡 **中** | Qwen 工具调用解析器拒绝参数中的 NUL | 工具调用参数中字面 `\x00` 导致解析失败并拒绝完整回复。 | 待处理 | [#20320](https://github.com/ollama/ollama/pull/20320) |
| 🟡 **中** | ministral-3b 工具解析器对制表符缩进的代码处理失败 | 编辑制表符缩进文件时返回 HTTP 500 `"invalid character '\t'"`，字符串字面量中包含制表符。 | 待处理 | — |
| 🟡 **中** | `ollama launch chatgpt` 留下过时配置 | 会话结束后 `openai_base_url` 仍残留在 `~/.codex/config.toml` 中，导致 Ollama 离线时 Codex 挂起。 | 待处理 | — |
| 🟢 **低** | 每次提问都重新读取 Preamble | 同一次对话中每轮都重新解析 `system` 提示词。 | 已修复 | — |
| 🟢 **低** | 不完整的 SSE 流未上报错误 | 流在 `done: true` 前关闭，返回部分输出却标记为成功而非错误。 | 待处理 | [#20107](https://github.com/ollama/ollama/pull/20107) |

---

## 6. 对应用开发者的影响

| 要点 | 说明 |
|---|---|
| **MLX 在 Qwen MoE 上的差距正在缩小** | 若你在 Apple Silicon 上运行 Qwen4 或 Qwen3.8，新的 Metal 内核（MoE experts、flash attention、MXFP8 投影、PLE 行预取）应能显著降低延迟和内存压力。关注下一版本以获取这些改进。 |
| **验证模型缓存未被损坏** | Issue [#20349](https://github.com/ollama/ollama/issues/20349) 是一个静默的正确性陷阱：blob 仅在下载时验证，加载时不验证。若你在机器间复制 blob 或存储不可靠，在信任推理输出前请重新拉取完整副本。PR [#20350](https://github.com/ollama/ollama/pull/20350) 正在修复此问题。 |
| **在 Windows ROCm 上避免大上下文 + 投机解码** | 若在 AMD Strix Halo 集显 + Windows 环境下使用 ≥128k 上下文配合 draft 模型，预期会有偶发的 TDR/蓝屏。作为临时方案，使用 CUDA 后端或减小上下文长度。 |
| **DRAFT Modelfile 指令现已支持远程引用** | 你现在可以使用 `DRAFT hf.co/...` 语法将社区 draft 模型附加到社区 GGUF 目标，无需本地副本即可构建投机解码流水线。 |
| **多模型工作负载下关注锁竞争** | PR [#20315](https://github.com/ollama/ollama/pull/20315) 在模型加载和 runner 创建期间放宽了持有的全局 `loadedMu`，应能改善并发请求下的调度响应性。 |
| **Qwen 工具调用的边缘情况** | 模型生成的工具参数中包含 NUL 字符（如二进制文件写入）时，当前会拒绝整个回复。PR [#20320](https://github.com/ollama/ollama/pull/20320) 正在清理 XML 非法控制字符；预计近期修复。 |

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to:

1. Translate the content into Simplified Chinese
2. Preserve the exact Markdown structure (headings, tables, lists, etc.)
3. Keep URLs, version tags, issue numbers, code references as-is
4. Use natural technical Chinese register
5. Output ONLY the translation - no preamble, no explanation, no markdown fences

Let me go through the content section by section and translate it while maintaining the structure and technical accuracy.

Let me translate this carefully:

**Heading**: "LiteLLM Digest — 2026-12-10" → "LiteLLM 技术摘要 — 2026-12-10"

Let me do this section by section...
</think>


# LiteLLM 技术摘要 — 2026-12-10

---

## 1. 今日要点

LiteLLM 在过去 24 小时内发布了四个版本，包括最新的 **v1.114.0-rc.1** 以及稳定版补丁 v1.112.4 和 v1.113.1，同时长期支持版也更新至 **v1.108.29**。社区在以下方面合入了重要的基础设施更新：通过期望状态对齐（PR #55606、#55616）实现全 fleet 模型/密钥管理，以及新增组织级消费阈值邮件告警系统（PR #57745）。在 bug 修复方面，流式请求取消的回归问题（PR #51393，已修复）以及 OpenSSL 3.5.9 → 3.5.10 安全补丁缺失问题（Issue #57415）均已在本窗口内处理完毕。

---

## 2. 版本发布与破坏性变更

| 版本 | 类型 | 说明 |
|---------|------|-------|
| [v1.114.0-rc.1](https://github.com/BerriAI/litellm/releases/tag/v1.114.0-rc.1) | 候选发布版 | 最新预发布版本；请通过 cosign 验签 |
| [v1.113.1](https://github.com/BerriAI/litellm/releases/tag/v1.113.1) | 稳定版补丁 | Bug 修复发布 |
| [v1.112.4](https://github.com/BerriAI/litellm/releases/tag/v1.112.4) | 稳定版补丁 | Bug 修复发布 |
| [v1.108.29](https://github.com/BerriAI/litellm/releases/tag/v1.108.29) | LTS 补丁 | `lts` 标签现已指向此版本；滚动部署应拉取 `ghcr.io/berriai/litellm:lts` |

### 破坏性变更
- **Fleet 团队预算会覆盖手动编辑** — 控制平面 fleet 对齐机制（PR #55606）现已会在 fleet 定义中设置了 `max_budget` 和 `budget_duration` 时覆盖这些字段的值。若团队依赖纯数据平面的预算覆盖，需在升级前检查 fleet 定义。

---

## 3. 新模型与硬件支持

| 模型 / 提供商 | 支持类型 | 详情 |
|------------------|--------------|---------|
| **Sarvam `sarvam/qwen38-27b`** | 成本表已添加 | PR [#57764](https://github.com/BerriAI/litellm/pull/57764) 新增该行；工具调用和 `reasoning_effort` 现已正常工作，消费数据已被追踪 |
| **Vertex AI 合作伙伴模型**（Meta Muse、OpenAI GPT 6.x 等） | 功能请求中 | Issue [#51074](https://github.com/BerriAI/litellm/issues/51074) 提议通过 `vertex_ai/` 提供商下的 publisher Responses API 提供支持 |

本窗口内无新的 CUDA/ROCm/Metal/CPU 后端变更或量化格式添加。

---

## 4. 性能与优化

| 变更 | PR / Issue | 影响 |
|--------|------------|--------|
| **Guardrail 流式处理：O(n²) → O(n)** | [#57748](https://github.com/BerriAI/litellm/pull/57748) | `streaming_end_of_stream_only` guardrail 原本会在每到达一个新 chunk 时重新扫描此前所有 chunk；长流式输出的性能严重退化。修复后仅检查新到达的 chunk。 |
| **客户端断开后的资源清理** | [#50885](https://github.com/BerriAI/litellm/issues/50885)（已修复） | 旧版 `max_parallel_requests` 槽位在客户端断开时泄漏；v3 handler 现已确保释放该槽位。 |
| **流式取消回归问题已修复** | [#51393](https://github.com/BerriAI/litellm/issues/51393)（已修复） | 1.107.0 中的回归问题导致客户端在首个 chunk 到达前断开时流式请求不再被取消；`_aread_first_chunk` 行为已修正。 |
| **Rust DB 连接池 TLS 重构** | [#57043](https://github.com/BerriAI/litellm/pull/57043)、[#57699](https://github.com/BerriAI/litellm/pull/57699) | TLS 配置现已统一在一处读取和初始化；使用 `sslmode=prefer` 的 Unix socket 部署不再出现启动拒绝。 |
| **`litellm_overhead_latency_metric` 排除 guardrail 时间** | [#57343](https://github.com/BerriAI/litellm/issues/57343)（已修复） | 处理开销指标之前错误地包含了 guardrail 执行时间；现已与文档说明行为对齐。 |

---

## 5. 稳定性与回归问题

### 高严重级别
| Issue | 描述 | 状态 |
|-------|-------------|--------|
| [#27955](https://github.com/BerriAI/litellm/issues/27955) | 当客户端在中途取消流式 `/v1/messages` 请求时，Redis 中 `max_parallel_requests` 计数器持续递增——最终所有请求都会被拒绝 | **OPEN** — 6 条评论 |
| [#57133](https://github.com/BerriAI/litellm/issues/57133) | 流式传输的错误响应体以原始字节形式进入异常映射；Gemini 503（内部包装了 429）被报告为 503 而非 429 | **OPEN** — 2 条评论 |
| [#43014](https://github.com/BerriAI/litellm/issues/43014) | Gemini 流式错误完全绕过了异常映射——错误信息返回原始字节 repr，`ContextWindowExceededError` 不会触发 | **OPEN** — 2 条评论 |

### 中等严重级别
| Issue | 描述 | 状态 |
|-------|-------------|--------|
| [#57689](https://github.com/BerriAI/litellm/issues/57689) | `sync completion(num_retries=N)` 将真实 API 错误替换为 `"tenacity import failed"` —— tenacity 并不在任何安装 extra 的依赖中 | **OPEN** — 3 条评论 |
| [#57415](https://github.com/BerriAI/litellm/issues/57415) | Docker 镜像内置 OpenSSL 3.5.9；未采用 3.5.10（2026-12-01 安全补丁） | **OPEN** — 2 条评论 |
| [#54893](https://github.com/BerriAI/litellm/issues/54893) | 清空团队的默认密钥有效期后保存了 `""` 而非 `null`，导致成员密钥创建失败 | **OPEN** — 2 条评论 |
| [#32142](https://github.com/BerriAI/litellm/issues/32142) | 原生 MCP `/mcp` 端点错误地将 `SERVER_ROOT_PATH` 前缀解析为作用域服务器名称，返回 0 个工具 | **OPEN** — 5 条评论 |

### 最近已解决（24 小时内）
| Issue | 描述 | 修复 PR |
|-------|-------------|--------|
| [#43578](https://github.com/BerriAI/litellm/issues/43578) | `_strip_prisma_query_params` 丢弃了 `host` 字段，导致所有通过 Unix socket 连接 Postgres 的部署全部失败 | —（已关闭，修复待合并） |
| [#57343](https://github.com/BerriAI/litellm/issues/57343) | `litellm_overhead_latency_metric` 包含了 guardrail 时间 | —（已关闭，修复已合并） |
| [#50885](https://github.com/BerriAI/litellm/issues/50885) | 客户端断开后清理逻辑泄漏 `max_parallel_requests` 槽位 | —（已关闭） |
| [#51393](https://github.com/BerriAI/litellm/issues/51393) | 客户端提前断开时流式请求未被取消（1.107.0 中的回归问题） | —（已关闭） |
| [#57415](https://github.com/BerriAI/litellm/issues/57415) | Docker 镜像中 OpenSSL 版本滞后 | —（已关闭） |

---

## 6. 对应用开发者的影响

**将代理作为多模型网关使用的部署：**
- 若你通过类型暴露模型（如 `gpt-4.1`）并依赖名称做访问控制，请关注 Issue [#14257](https://github.com/BerriAI/litellm/issues/14257)——模型目前也可以通过其底层类型寻址，可能绕过预期的访问限制。请审查你的访问策略。
- 若你使用 **Claude Code** 并以 LiteLLM 作为后端，Issue [#57184](https://github.com/BerriAI/litellm/issues/57184) 和 [#25427](https://github.com/BerriAI/litellm/issues/25427) 记录了与安全机制和认证的持续兼容性问题。如在用前沿版本，请在最新 RC 上测试你的集成。

**使用流式输出的团队：**
- Guardrail 性能回归问题（O(n²) → O(n) 修复，来自 [#57748](https://github.com/BerriAI/litellm/pull/57748)）对在长流式输出上运行 `streaming_end_of_stream_only` guardrail 的场景至关重要。升级以获取此修复。
- 流式取消回归问题（[#51393](https://github.com/BerriAI/litellm/issues/51393) 已修复）意味着中途请求中止功能现已恢复正常——升级到 1.107.0 之后的版本后，请验证你的超时/断开处理逻辑是否符合预期。

**数据库连接：**
- 若你通过 Unix socket 连接 Postgres 并使用 `sslmode=prefer`，导致代理启动失败的 TLS 握手 bug 已在 [#57699](https://github.com/BerriAI/litellm/pull/57699) 中修复。升级后可解决启动失败问题。

**控制平面 / 多数据平面运维：**
- Fleet 范围的模型和虚拟密钥对齐系统（PR [#55606](https://github.com/BerriAI/litellm/pull/55606)、[#55616](https://github.com/BerriAI/litellm/pull/55616)）即将落地。在数据平面节点上直接编辑的预算和密钥限额将被 fleet 期望状态覆盖。采纳前请审计你的对齐策略。

**消费可视化：**
- 组织级消费阈值邮件告警（PR [#57745](https://github.com/BerriAI/litellm/pull/57745)）提供了新的主动运维能力——部署时请留意 PostgreSQL 迁移需求。

---

*本摘要基于 [BerriAI/litellm](https://github.com/BerriAI/litellm) GitHub 数据生成 — 2026-12-10。*

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

<think>The user wants me to translate a technical report from English to Simplified Chinese. I need to:

1. Translate the content while maintaining the Markdown structure exactly
2. Keep URLs, numbers, dates, code references, issue/PR numbers as-is
3. Keep technical terms, project names, file paths, and identifiers in original form
4. Use natural technical Chinese appropriate for a Chinese developer newsletter
5. Output ONLY the translation, no preamble or explanation

Let me go through the content section by section:

## 3. New Model & Hardware Support

I'll translate the tables and their content. Some terms:
- "In progress" → 进行中
- "Feature request" → 功能请求
- "Bug filed" → 缺陷已提交
- "PR merged" → PR 已合并
- "Snapdragon NPU" → Snapdragon NPU (keep as is)
- "GSQ-RCO quantization" → GSQ-RCO 量化
- "AMD GPU detection" → AMD GPU 检测
- "ROCm memory optimization" → ROCm 内存优化

## 4. Performance & Optimization

- "Area" → 领域/方面
- "Change" → 变更
- "Impact" → 影响
- "Layer offload heuristic" → 层卸载启发式
- "Multi-GPU GGUF on Windows" → Windows 多 GPU GGUF
- "Muon optimizer" → Muon 优化器
- "Max Tokens UI" → 最大 Token 数 UI

## 5. Stability & Regressions

Critical, Medium, Low/Fixed sections with severity levels:
- "Critical" → 严重
- "High" → 高
- "Medium" → 中
- "Low / Fixed" → 低/已修复
- "Open" → 待处理
- "Closed" → 已关闭
- "Closed (fix pending?)" → 已关闭（修复待发布？）
 
I'll translate the developer-focused section, highlighting key takeaways for technical teams. The section provides strategic guidance for developers working with Unsloth AI's ecosystem, emphasizing critical technical considerations across different hardware and deployment scenarios. Key points include GPU compatibility on Windows, memory optimization in containerized environments, and performance nuances across different platforms.

The translation focuses on preserving the technical nuance while adapting the language for a Chinese technical audience, ensuring developers can quickly understand the critical technical recommendations and potential deployment challenges.

Specific technical insights cover Windows NVIDIA GPU build selection, ROCm memory management in containerized settings, performance considerations for multi-GPU Windows GGUF workloads, and UI customization options for multilingual development teams.

Additional technical notes address token generation limits, tokenizer modifications for advanced Qwen models, and emerging mobile deployment possibilities through Qualcomm NPU integration. Key focus areas include llama.cpp build validation, server limit compliance, and strategic hardware deployment approaches.

The guidance suggests careful configuration of server-side parameters, particularly around maximum token length and hardware-specific optimization strategies, with an emphasis on maintaining performance across different hardware platforms.
</think>


## 3. 新模型与硬件支持

| 组件 | 状态 | 说明 | 链接 |
|-----------|--------|-------|------|
| **Snapdragon NPU** | 进行中 | 社区贡献者已基于 Qualcomm HTP 和 AdrenoCL SDK 编译 llama.cpp；正在寻求上游指导 | [#21488](https://github.com/unslothai/unsloth/issues/21488) |
| **GSQ-RCO 量化** | 功能请求 | 来自 ISTA Labs 的混合量化方法；请求在桌面训练页面添加一键支持 | [#22464](https://github.com/unslothai/unsloth/issues/22464) |
| **AMD GPU 检测（gfx1201）** | 缺陷已提交 | 桌面应用无法检测到 Radeon AI PRO R9700（gfx1201） | [#22093](https://github.com/unslothai/unsloth/issues/22093) |
| **ROCm 内存优化** | PR 已合并 | ROCm 上对主机权重的共享只读映射可防止匿名内存增长 | [#22562](https://github.com/unslothai/unsloth/pull/22562) |

---

## 4. 性能与优化

| 领域 | 变更 | 影响 | 链接 |
|------|--------|--------|------|
| **ROCm 内存** | PR #22562：为主机→设备权重拷贝使用共享只读文件映射 | 防止 cgroup 限制容器中的匿名内存增长（例如 LTX-2.5 渲染曾触及上限） | [#22562](https://github.com/unslothai/unsloth/pull/22562) |
| **层卸载启发式** | PR #22565：仅在步骤不会变慢时保留以层为主的方式 | 默认 `UNSLOTH_OFFLOAD_LAYER_MAJOR=auto` 现在更精确地基于实测拷贝停顿门控（>5% 阈值） | [#22565](https://github.com/unslothai/unsloth/pull/22565) |
| **Windows 多 GPU GGUF** | Issue #22281：报告约 12 倍解码减速（7–9 tok/s vs 预期 90–110 tok/s）；GPU 停留在 P8 电源状态 | MoE 模型在 Windows 上跨 NVIDIA GPU 拆分后表现极差；可能是 llama.cpp/Windows GPU 电源管理问题 | [#22281](https://github.com/unslothai/unsloth/issues/22281) |
| **Muon 优化器** | PR #22558：修复了 torch 2.10/2.11 上的 FSDP2 重叠和 8 位动量 | 编译后的 Muon 步骤和分片 8 位动量现已可用，附带回归测试 | [#22558](https://github.com/unslothai/unsloth/pull/22558) |
| **Max Tokens UI** | PR #22564：滑块现在可达 vLLM、llama.cpp、SGLang、Remote Unsloth 报告的 `--max-model-len` | 之前无论服务器容量如何都被限制在 32,768 | [#22564](https://github.com/unslothai/unsloth/pull/22564) |

---

## 5. 稳定性与回归

### 严重

| 问题 | 严重程度 | 描述 | 状态 | 链接 |
|-------|----------|-------------|--------|------|
| llama.cpp GPU 检测回归 | **高** | Windows CUDA 构建 b13029-mix 能检测到 GPU 但无法使用；b12966-mix 正常 | 待处理 | [#21945](https://github.com/unslothai/unsloth/issues/21945) |
| 多 GPU GGUF 解码减速 | **高** | Windows 上 MoE 模型性能回归约 12 倍；GPU 空闲处于 P8 状态 | 待处理 | [#22281](https://github.com/unslothai/unsloth/issues/22281) |
| Auto context 回归 | **高** | 自 2026.12.5 起：使用 "Auto" context 加载 GGUF embedding 模型时同时加载另一模型会因矛盾的内存错误失败 | 待处理 | [#22358](https://github.com/unslothai/unsloth/issues/22358) |

### 中等

| 问题 | 严重程度 | 描述 | 状态 | 链接 |
|-------|----------|-------------|--------|------|
| Qwen4 无法启动 | 中 | Studio 无法启动 Qwen 4 模型 | 已关闭（修复待发布？） | [#21397](https://github.com/unslothai/unsloth/issues/21397) |
| 安装权限错误 | 中 | `uv` venv 创建在 `~/.local/share/uv/python/` 处报 EACCES 失败 | 待处理 | [#22156](https://github.com/unslothai/unsloth/issues/22156) |
| Windows install.ps1 HashMismatch | 中 | v0.1.925-beta 的 Authenticode 哈希不匹配；亦被 Kaspersky 拦截 | 待处理 | [#19908](https://github.com/unslothai/unsloth/issues/19908) |
| tokenizer `local_files_only` 仍查询 Hub | 中 | 非 GGUF 路径绕过了 `local_files_only` 参数 | 已关闭 | [#21969](https://github.com/unslothai/unsloth/issues/21969) |

### 低 / 已修复

| 问题 | 描述 | 状态 | 链接 |
|-------|-------------|--------|------|
| LoRA/合并导出文件夹可见性 | 一级文件夹下的导出模型未出现在 Chat/Library 中 | 已关闭 | [#22426](https://github.com/unslothai/unsloth/issues/22426) |
| `/image` CLI 支持文件名含空格 | 拖拽带空格的文件的文件失败 | 已关闭 | [#22380](https://github.com/unslothai/unsloth/issues/22380) |
| Checkpoint loss 显示 | Stop-and-Save checkpoint 在 Export/list 中不显示 loss | 已关闭 | [#22435](https://github.com/unslothai/unsloth/issues/22435) |
| RawTextDataLoader 拼接 JSONL/CSV | 文档被拼接，仅追加单个 EOS | 待处理 | [#22420](https://github.com/unslothai/unsloth/issues/22420) |
| XML tool 参数转义 | 参数值内部的字面 `</tool_call>` 被解析为结构 | 已关闭 | [#22185](https://github.com/unslothai/unsloth/pull/22185) |

---

## 6. 这对应用开发者意味着什么

| 要点 | 详情 |
|----------|--------|
| **验证 Windows 上的 llama.cpp 构建版本** | 若在 Windows + NVIDIA GPU 环境下部署，避免使用 b13029-mix；坚持用 b12966-mix 或等待 #21945 修复。这会影响 GGUF 推理的可靠性。 |
| **关注容器中 ROCm 内存行为** | PR #22562 解决了在大 cgroup 限制下加载大型 GGUF/safetensor 文件时的内存耗尽风险。合并后如在 ROCm 容器环境中运行请及时更新。 |
| **Windows 多 GPU GGUF 存在已知问题** | 当前 Windows 上 MoE 多 GPU 配置有 12 倍性能下降。在电源管理/llama.cpp 问题解决前，考虑单 GPU 推理或 Linux 多 GPU GGUF 方案。 |
| **Max Tokens 现已尊重服务器限制** | 如连接的自定义 vLLM/SGLang/llama.cpp 后端支持大上下文窗口（>32k），UI 滑块现可正确反映服务器容量（#22564）。 |
| **拼写检查 UI 现可配置** | 非英文操作系统的桌面用户现可独立设置拼写检查语言（#22523），提升多语言团队的使用体验。 |
| **Qwen3.5+ tokenizer 变更** | 预分词器保留修复（#21997）对于依赖 transformers 5.x + Qwen3.5/3.6/3.8 模型的场景很重要——请验证聊天模板输出是否正确。 |
| **Snapdragon NPU 路径正在开启** | Qualcomm NPU 支持的初步工作（#21488）预示着未来移动端边缘部署的可能性；若为 ARM/Qualcomm 硬件构建请关注此方向。 |

---

*本摘要基于 2026-12-10 的 GitHub 活动生成。所有链接指向 `github.com/unslothai/unsloth`.*

</details>

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*
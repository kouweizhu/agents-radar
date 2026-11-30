# AI 基础设施日报 2026-11-30

> 生成时间: 2026-11-30 03:40 UTC | 覆盖项目: 6 个

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## 横向对比

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to:

1. Translate all English text to Simplified Chinese
2. Preserve all Markdown structure exactly
3. Keep all technical identifiers, URLs, issue/PR numbers, file paths as-is
4. Use natural technical Chinese register
5. Output ONLY the translation - no preamble, no explanation, no markdown fences

Let me translate section by section carefully.

The title: "AI Infrastructure Ecosystem — Cross-Project Comparison Report" → "AI 基础设施生态 — 跨项目对比报告"

Let me go through the entire document systematically.

Key terms to be consistent with:
- RL (Reinforcement Learning) - 强化学习
- KV cache - KV 缓存
- MoE (Mixture of Experts) - MoE
- speculative decoding - 投机解码
- quantization - 量化
- batch invariance - 批处理不变性
- multimodal - 多模态
- fine-tuning - 微调
- FSDP - FSDP（Fully Sharded Data Parallel）
- LoRA - LoRA
- CUDA graph - CUDA 图
- backend - 后端
- gateway - 网关
- infrastructure - 基础设施
- serving - 服务推理 / serving
- deployment - 部署
- regression - 性能回退 / 回归
- benchmark - 基准测试
- pipeline - 流程
- fleet - 集群 / 异构集群
- ergonomics - 易用性 / 开发者体验

Let me translate the entire document now.
</think>


# AI 基础设施生态 — 跨项目对比报告
**日期：2026-11-30 | 受众：基础设施工程师与技术决策者**

---

## 1. 生态概览

今日活动反映出整个生态正处于三个截然不同的发展阶段。**引擎层**，vLLM 和 SGLang 正在向 RL 基础设施收敛——批处理不变性、KV 缓存分层和投机解码已是标配，而强化学习容错和 LoRA 后训练支持则是新战场。**运行时层**，llama.cpp 正在应对长期积累的 Vulkan 性能回退问题，同时拓展到需要新型注意力模式（GDN、DSA）的架构（GigaChat 4、Inkling 2）。Ollama 持续致力于降低本地推理的使用门槛，MLX runner 吸收了所有 llama.cpp 向用户暴露的复杂性。LiteLLM 位于**网关层**，弥合 OpenAI 兼容 API 与日益多元的模型格局之间的鸿沟。Unsloth 则锚定**训练/微调**层，在多后端 FSDP2、零拷贝优化器卸载和 QAT 蒸馏等方面展开竞速。六个项目共同呈现的突出主题是：**多模态、多后端、多租户的大规模服务推理**——Blackwell、RDNA4、Intel Xe2、Ascend NPU 和 Apple Silicon 同时出现在活跃开发中。

---

## 2. 活跃度对比

| 项目 | 跟踪中的 Issue | 活跃/Open PR | 24h 内 Release | 公开 Bug（高优先级） | CI 状态 |
|--------|---------|---------|---------|---------|---------|
| **vLLM** | ~20 | ~20 | 0 | 3 个关键（SM120 性能回退、Gemma4 流式输出、Qwen3.5 MTP IMA） | 稳定（无报告） |
| **SGLang** | ~20 | ~20 | 0 | 3 个高优先级（MXFP4 CUTLASS bug、HiCache 挂死、多模态批间污染） | 11 个 broken，16 个 flaky |
| **llama.cpp** | 17 | ~20 | 9 | 2 个高优先级（Vulkan Gemma4 性能回退 50–70%、待修复的 ggml_nbytes 溢出） | 未报告 |
| **Ollama** | 27 | 32 | 0 | 2 个高优先级（Mac 安装器、RTX 5090 Windows 工具调用断开） | 未报告 |
| **LiteLLM** | 10 | 17 | 0 | 2 个高优先级（Azure AI 上下文窗口、Prisma 启动回退） | 未报告 |
| **Unsloth** | 12 | 172（含批量） | 0 | 1 个高优先级（v0.1.925-beta 中 nvfp4 GGUF 回归） | 未报告 |

**要点：** SGLang 当日 CI 债务最高（11 个 broken），其次是 vLLM 稳定但活跃的 Bug 队列。Ollama 和 LiteLLM 均有影响关键路径的回归，会阻断生产部署。llama.cpp 安全修复待发布，同一模型家族还面临 Vulkan 性能危机。

---

## 3. 模型支持竞赛

| 模型 / 架构 | vLLM | SGLang | llama.cpp | Ollama | LiteLLM | Unsloth |
|----------------------|------|--------|-----------|--------|---------|---------|
| **Gemma 4 (MTP)** | ✅ （流式输出有 bug） | ✅ | ✅ （Vulkan 回归） | ✅ （MLX 性能优化中） | ✅ | ✅ |
| **Qwen3（含 VL）** | ✅ ViT 图规划中 | ✅ （可中断 prefill） | ✅ （AVX/AVX-512 算子） | ✅ （工具调用有 bug） | ✅ | ✅ （Ascend） |
| **DeepSeek-V4.1 / V4.1-Flash** | ✅ （SM120 性能 bug） | ✅ （Ascend 优化） | — | — | — | — |
| **Kimi K2.5** | ✅ （ViT 图规划中） | ✅ （可中断 prefill） | — | — | — | — |
| **Inkling 2 Mini** | — | ✅ （MTP） | ✅ （GDN, DSA） | ✅ （MLX） | — | ✅ （TP/EP） |
| **GigaChat 4 (708B MoE, DSA+GDN)** | — | — | ✅ （评审中） | — | — | — |
| **MiniCPM5** | — | — | ✅ （MoE, XML 工具调用） | — | — | — |
| **MiniMax M3 / H3** | ✅ （页表优化） | ✅ （MTP） | — | ✅ （MLX） | — | ✅ （Studio） |
| **GLM-5.3** | — | ✅ （MTP, 可中断） | — | ✅ （MLX） | ✅ | ✅ |
| **Spark 2.5 / DSpark** | — | ✅ | ✅ （draft 支持） | — | — | — |
| **BERT/Sentence Transformers** | — | — | ✅ （dense proj.） | — | — | — |
| **ERNIE-4.5-VL** | — | — | — | — | ✅ | — |

**竞赛结果 — 多模态：** vLLM 和 SGLang 都在为 Qwen3-VL 和 Kimi K2.5 投入 ViT CUDA Graph 捕获，vLLM 采用更架构化的路线，SGLang 则优化现有路径。

**竞赛结果 — MoE：** llama.cpp 覆盖的 MoE 模型范围最广（GigaChat 4、Inkling 2、MiniCPM5），但各后端稳定性参差不齐。SGLang 和 Unsloth 在特定 MoE 目标上表现强劲，后端更干净。

**竞赛结果 — RL 后训练：** vLLM 独树一帜，活跃的 LoRA 用于 RL 后训练工作以及 RL 容错基础设施。Unsloth 覆盖训练侧（FSDP2、QAT 蒸馏）。SGLang 瞄准 RL 推理工作负载的服务性能。

**空白：** 目前没有项目在训练 → 服务推理 → 网关的完整链路中实现同一模型的生产级统一支持。使用 RL 的团队仍需手动组合 Unsloth（训练）+ vLLM（服务推理）+ LiteLLM（网关）。

---

## 4. 性能前沿

优化版图已分裂为四个截然不同的战场：

### KV 缓存与内存分层
**vLLM** 以最成熟的多层策略领先：基于 GDS 的 KV 卸载（#54777）、请求级 KV 提升（#66782）、全 prefill 分块 Mamba 内部 checkpoint 支持（#70469），以及批处理不变性 BMM 填充（#69655）。**SGLang** 竞争激烈：HiSparse（长上下文稀疏服务 roadmap）、Agentic Cache Scheduling（超节点 KV 共享）、FP8 的 HND KV 布局（#53186）。**Ollama** 和 **llama.cpp** 侧重于前缀缓存驱逐正确性，而非分层复杂性。

### 量化与矩阵乘法内核
**vLLM** 最先进：QuACK MXFP8 内核上的 Block-FP8（#70711）、自定义量化 MFU 指标（#65143）、Intel GPU MoE 的 EPLB（#66368）。**llama.cpp** 最普惠：AVX-VNNI Q4_K、AVX-512 VBMI/VNNI IQ2/IQ3（提速 1.15×–2.3×）、Intel Xe2 Vulkan matmul tile clamp。**SGLang** 后端支持最多样化：NVIDIA（HND KV、DFlash、GDN）、AMD（可中断 prefill、MTP 融合）、Ascend NPU（今日 5 个 PR 优化 gate 内核、BF16 保留、压缩 KV 跳过）。

### 分布式服务推理与 RL
**vLLM** 在 RL 基础设施领域主导：LoRA 用于 RL 后训练（#70525）、RL 容错（#69590）、批处理不变性实现零训练-推理失配（#27433，109 条评论——今日生态最高互动量）。**Unsloth** 推进训练：FSDP2 float16 优化（步时间减少 12%–23%）、零拷贝优化器卸载、TP/EP MoE 排序累加保证可复现性。**SGLang** 掌握多 GPU MoE 部分专家卸载（RFC #50336），用于超单卡专家容量的模型。

### 投机解码
**vLLM** 和 **SGLang** 并驾齐驱。vLLM 发布 Qwen3.8 融合 draft 元数据（#58449）和动态 SD 调度可观测性（#54748）。SGLang 推进 DFlash KV 保留（#52082）、通过 Triton 实现 GDN prefill 图捕获（#51815）、AMD 可中断 prefill 图重放（#48875）。**llama.cpp** 在投机解码上缺席——它仍是纯单模型推理引擎。

---

## 5. 各层定位

每个项目在服务推理技术栈中占据独特位置，关键洞察在于**相邻层正在主动侵入彼此领地**：

```
┌──────────────────────────────────────────────────────────────┐
│  网关层                    LiteLLM                            │
│  - 多提供商路由              - /v1/responses, /v1/messages    │
│  - 成本与预算控制            - MCP, A2A, Prometheus           │
│  - 协议转换                 - Rust 网关 + Python 定价路由     │
├──────────────────────────────────────────────────────────────┤
│  服务推理引擎层              vLLM  ↔  SGLang                   │
│  - 批处理推理                - 大多数特性已实现功能对等        │
│  - 投机解码                 - vLLM 在 RL 基础设施领先         │
│  - KV 缓存管理              - SGLang 在多后端优化领先         │
│  - 分布式服务推理            - 双方均瞄准 RL + MoE 工作负载    │
├──────────────────────────────────────────────────────────────┤
│  本地/边缘运行时             Ollama  ↔  llama.cpp               │
│  - 单机推理                  - llama.cpp: 架构覆盖最广        │
│  - 开发者体验                - Ollama: 体验最佳 + MLX runner  │
│  - 多后端支持               - 双方共享后端技术（Ollama 底层    │
│                              使用 llama.cpp 内核）            │
├──────────────────────────────────────────────────────────────┤
│  训练/微调层                 Unsloth                            │
│  - FSDP2, DDP, LoRA         - 多后端（CUDA, ROCm,            │
│  - QAT 蒸馏                  Apple MLX, Ascend）              │
│  - 多 GPU TP/EP             - Studio UI 支撑微调流程          │
└──────────────────────────────────────────────────────────────┘
```

**收敛信号：** vLLM 正在添加 RL 容错和 LoRA-for-RL 特性，模糊了服务引擎与训练流程的边界。Unsloth 正在添加具备服务推理能力的推理路径（Qwen3 Ascend 图解码），侵入服务推理领域。LiteLLM 的 Rust 网关正在吸收原本位于 Python 层的定价逻辑。技术栈正在扁平化。

---

## 6. 趋势信号

### 面向基础设施工程师

| 信号 | 证据 | 影响 |
|--------|----------|-------------|
| **RL 工作负载正在走向生产** | vLLM #70525, #69590, #27433; SGLang dLLM Serving roadmap; Unsloth QAT 蒸馏 | RLHF/DPO 流程将日益通过 vLLM 或 SGLang 运行，而非自定义脚本。需要开始评估服务引擎在 RL 特定指标上的表现（checkpoint 恢复时间、LoRA 热重载、重放安全性）。 |
| **多后端优化已成必选项** | SGLang: 4 个 Ascend 950 PR; llama.cpp: Vulkan RDNA4 危机; Unsloth: Ascend 图解码; Ollama: CUDA + MLX | 任何单一后端都无法通吃。支持多样化硬件集群的平台需要抽象层（LiteLLM 或内部路由），否则将背负沉重的逐后端维护成本。 |
| **Blackwell (SM120) 就绪度滞后** | vLLM: DeepSeek-V4.1-Flash 解码回归; SGLang: MXFP4 CUTLASS 预处理假设 | 生产级 Blackwell 部署在复杂 MoE/投机解码工作负载中应视为实验性。SM120 上 ViT 和 MoE 内核的 CUDA 图捕获正在积极开发中，但尚未达到生产就绪状态。 |
| **批处理不变性是 RL 服务推理的基石** | vLLM #27433（109 条评论——今日生态最高互动），动态 BLOCK_SIZE_M 填充，零失配 RL 配方 | 构建 RL 服务推理基础设施的团队必须将批处理不变性视为训练-推理一致性的必要条件。相关工具链在 vLLM 中成熟最快。 |
| **Vulkan 后端技术债不断累积** | llama.cpp: 自 #28898 以来 Gemma4 性能回退 50–70%，RDNA4 MoE 内存带宽利用率仅 25% | llama.cpp 的 Vulkan 路径显著落后于 CUDA 路径。对于生产级 Vulkan 部署，在 Vulkan 栈稳定之前，考虑将 Metal（Ollama MLX）或 Intel ANV（配合 tile clamp 修复 #33076）作为替代方案。 |
| **多模态正在进入优化阶段** | vLLM ViT CUDA Graph RFC; SGLang 可中断 prefill; Ollama 视频输入; llama.cpp Gemma4 修复 | 多模态（视觉 + 语言）正从"能用"走向"好用"。随着图捕获和批融合落地，视觉模型 prefill 速度在 2–4 个月内预期将有 2–3 倍提升。 |
| **网关安全暴露面持续扩大** | LiteLLM seroval CVE 修复; push URL 校验; MCP OAuth 传播 | 随着 LiteLLM 路由更多流量并暴露更多协议特性（MCP、A2A），其安全暴露面扩大。生产环境应监控依赖更新并考虑锁定 LiteLLM 版本。 |

### 面向技术决策者

1. **如果你正在构建 RL 流程：** 推荐组合 Unsloth（训练）+ vLLM（服务推理）+ LiteLLM（网关）。vLLM 中的批处理不变性和 RL 容错工作使其成为生产 RL 工作负载的最强服务选择。持续关注 SGLang 的 dLLM Serving roadmap，有望成为替代选项。

2. **如果你需要支持多样化硬件：** SGLang 的跨后端优化速度（同一 PR 周期内涵盖 NVIDIA + AMD + Ascend）超越 vLLM，后者主要聚焦 NVIDIA，Intel 支持为辅。如果你的集群异构化程度高，应优先评估 SGLang。

3. **如果你需要单一二进制覆盖最广的模型架构：** llama.cpp 在模型架构多样性上仍无对手（GigaChat 4、Inkling 2、MiniCPM5、Gemma 4、BERT、DSpark）。Vulkan 回归对 Intel/AMD 集显部署构成真实风险；CUDA 和 Metal 路径更为稳定。

4. **如果你追求最佳开发者体验的本地推理：** Ollama 在易用性上持续领先。MLX runner 修复（缓存驱逐、批draft、embedding 截断）直击最常见的开发者痛点。部署在 Windows + 新款 NVIDIA 硬件环境前，需关注 RTX 5090 工具调用断开问题。

5. **如果你预算有限且需要多提供商路由：** LiteLLM 是明确选择，但需注意 Prisma 0.15.0 与 v1.111.0 的不兼容——此刻全新安装将得到一个故障的代理。

---

*跨项目分析综合自 github.com/vllm-project/vllm、github.com/sgl-project/sglang、github.com/ggml-org/llama.cpp、github.com/ollama/ollama、github.com/BerriAI/litellm 及 github.com/unslothai/unsloth，日期：2026-11-30。*

---

## 各项目详细报告

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

<think>The user wants me to translate a technical digest about vLLM from English to Simplified Chinese. I need to:

1. Translate all the content while maintaining the exact Markdown structure
2. Use natural technical Chinese suitable for a Chinese developer newsletter
3. Keep all URLs, numbers, issue/PR references, code, file paths, etc. as-is
4. Preserve all formatting (tables, headings, bold, lists, etc.)

Let me translate section by section:

## 1. Today's Highlights
Today's → 今日
continues advancing → 持续推进
multi-modal and RL-ready infrastructure → 多模态和强化学习就绪的基础设施
ViT Full CUDA Graph RFC → ViT 全量 CUDA Graph RFC
Vision Transformer → 视觉 Transformer（Vision Transformer）
forward passes → 前向传播
Kimi K2.5 → 保持不变
LoRA gaps for RL post-training → RL 后训练的 LoRA 适配能力缺口
verl, SkyRL, TRL → 保持不变
production reinforcement learning pipelines → 生产级强化学习流水线
on the stability front → 稳定性方面
DeepSeek-V4.1-Flash on SM120 → SM120 上的 DeepSeek-V4.1-Flash
extremely low decode throughput → 解码吞吐量极低
--enforce-eager → 保持不变

## 2. Releases & Breaking Changes
No official releases → 近期无正式发布
None in the last 24 hours → 过去 24 小时内无发布
Migration Notes → 迁移注意事项
Envvar reduction → 环境变量精简
configuration parameters → 配置参数
attention backend → Attention 后端
KV cache layout → KV Cache 布局
undocumented envvars → 未文档化的环境变量
Track → 相关链接


## 3. New Model & Hardware Support
Recent announcements focus on vision transformer optimizations and hardware compatibility. The ViT Full CUDA Graph support introduces full CUDA graph optimization for vision models like Qwen3-VL and GLM-V, which should significantly improve forward pass performance. On the hardware side, RTX PRO 6000 Blackwell systems are experiencing critical performance degradation issues, while Intel XPU support is progressing with kernel updates and MoE weight prepacking moving to the weight loading phase.

Legacy model deprecation is underway, with Llama and Qwen2-derived classes being retired in favor of transformer-based architectures for better model loading.
## 4. Performance & Optimization
Batch invariance work is emerging as the highest-priority discussion topic. Dynamic `BLOCK_SIZE_M` selection for batch-invariant BMM operations now uses adaptive sizing—choosing between 16/32/64 for smaller matrices and 128 for larger ones. This optimization particularly benefits decode operations where typical matrix dimensions fall in the 1-64 range.

Several quantization and kernel improvements are also in progress: Block-FP8 MLP integration through QuACK's MXFP8 kernels (SM100/SM103) is being introduced with a new `PassConfig.fuse_gemm_swiglu_quack` option, and custom quantization MFU metrics are being added to `QuantizationConfig.get_weight_byte_size()`.

Memory and KV cache management is seeing multiple enhancements. Mamba internal checkpoints are now supported across all prefill chunks, enabling better state export capabilities. GDS KV offloading is being proposed as a primary offload tier, and KV offload request-level promotions are being implemented through RFC to pin resources at request time.

For speculative decoding, Qwen3.8 fused draft metadata is being added to support QSA side cache, with dynamic SD scheduling now visible through `SpeculativeConfig.__repr__`. RL and fault tolerance work is tracking LoRA support for RL post-training, with the consolidated tracking issue (#70525) being used to monitor remaining gaps and adapter loading.

A fault tolerance RFC outlines a 4-step lifecycle—detect, safe retry, checkpoint recovery, and replay—that integrates K8s/Ray/NVML health checks with endpoints like `/health_generate` and `/fault_tolerance/status`. Critical issues are being addressed, including DeepSeek-V4.1-Flash performance on SM120 (RTX PRO 6000 Blackwell) where CUDA graphs are unusable at `--enforce-eager`, and a high-priority Gemma4 streaming issue where `content` remains empty while `reasoning` outputs the full response. Medium-priority bugs are also being tracked.

High-priority items span GPU architecture limitations (SM75 replay divergence on RTX 2080 Ti), CUDA MPS conflicts on H200 with Qwen3.5-family MTP, and uninitialized shared memory in ExllamaLinearKernel when `in_features` isn't divisible by 32. Recent fixes include clearer error messages for OOM conditions during model loading, proper cleanup of FlashInfer workspaces on teardown, stabilized EPLB expert scale layouts, and corrected Ripple parser tool-call handling.

Additional improvements address special token handling in the Qwen3 reasoning parser, SSE keep-alive mechanisms for long-duration model interactions, and a config dump feature enabling YAML serialization of vLLM settings. SM120 Blackwell support is being prepared for `--enforce-eager` mode, batch invariance work is progressing toward zero train-inference mismatch in RL serving scenarios, and Intel GPU MoE expert placement is adopting usage-based tiering strategies.
</think>


# vLLM 每日简报 — 2026-11-30

## 1. 今日要点

vLLM 在多模态和 RL 就绪基础设施方面持续推进。**#38175 ViT 全量 CUDA Graph RFC**（54 条评论）为 Qwen3-VL、Kimi K2.5 等模型的视觉 Transformer 前向传播制定了完整的 CUDA 图捕获计划，预期将显著减少多模态预填充延迟。同时，**#70525** 跟踪解决 RL 后训练框架（verl、SkyRL、TRL）中的 LoRA 适配能力缺口，这是生产级强化学习流水线的关键阻塞点。稳定性方面，**#56892** 报告了使用 `--enforce-eager` 时，DeepSeek-V4.1-Flash 在 NVIDIA RTX PRO 6000 Blackwell（SM120）上出现的严重解码吞吐量下降问题。

---

## 2. 版本发布与破坏性变更

| 项目 | 详情 | 链接 |
|------|---------|-------|
| **近期无正式发布** | 过去 24 小时内无发布 | — |

**迁移注意事项：**
- **#25700 RFC — 环境变量精简**：正式提议将大量环境变量迁移至规范的配置参数（如 Attention 后端、KV Cache 布局等）。该变更最终将影响依赖未文档化环境变量的部署脚本。跟踪链接：[#25700](https://github.com/vllm-project/vllm/issues/25700)

---

## 3. 新模型与硬件支持

### 视觉 Transformer / 多模态
- **ViT 全量 CUDA Graph 支持（RFC）** — 跟踪 Qwen3-VL、Qwen3.5、GLM-V、Kimi K2.5 等模型中视觉 Transformer 编码器的 CUDA 图捕获。当前 ViT 前向传播会触发大量小 kernel；完整图捕获将显著改善多模态预填充延迟。 | [#38175](https://github.com/vllm-project/vllm/issues/38175)

### 硬件适配
- **SM120 / RTX PRO 6000 Blackwell** — DeepSeek-V4.1-Flash 基准测试正在进行中；然而，**#56892** 报告了严重性能问题（见第 5 节）。
- **Intel XPU** — Kernel 版本升至 **0.1.18**，更新了 MoE/GDN 工作负载的 API。MoE 权重预处理打包已移至 `process_weights_after_loading`。 | [#69826](https://github.com/vllm-project/vllm/pull/69826)

### 架构调整与模型退役
- **退役原生 Llama/Qwen2 模型** — 跟踪议题：弃用 `vllm/model_executor/models/llama.py` 及 Qwen2 派生类，转向基于 Transformers 的顶级 checkpoint 加载。 | [#67937](https://github.com/vllm-project/vllm/issues/67937)

---

## 4. 性能与优化

### Batch Invariance（关键路径）
Batch invariance 工作仍是讨论热度最高的话题（**#27433**：109 条评论）。今日有两个 PR 落地/推进：

| PR | 优化内容 | 影响 |
|----|--------------|--------|
| [#69655](https://github.com/vllm-project/vllm/pull/69655) | 动态选择 batch-invariant BMM 的 `BLOCK_SIZE_M`（`M ≤ 64` 时为 16/32/64，否则为 128） | 减少解码阶段（典型 `M = 1–64`）的被遮盖行数 |
| [#66550](https://github.com/vllm-project/vllm/pull/66550) | 文档：引导用户使用 zero-mismatch-rl 方案进行 RL 训练时的 batch-invariant 服务 | 仅文档更新 |

### Kernel 与量化
- **Block-FP8 MLP 在 QuACK MXFP8 Kernel 上运行（SM100/SM103）** — 新增 `PassConfig.fuse_gemm_swiglu_quack` 选项（默认关闭），在 token 批量 ≥128 时将 MLP 操作路由至 Dao-AILab 的 QuACK kernel（UE8M0 量化）。 | [#70711](https://github.com/vllm-project/vllm/pull/70711)
- **自定义量化的 MFU 指标** — 新增 `QuantizationConfig.get_weight_byte_size()`，使开箱即用（out-of-tree）的量化方法也能获得准确的 MFU 估算。 | [#65143](https://github.com/vllm-project/vllm/pull/65143)
- **Intel GPU MoE 的 EPLB** — 专家放置负载均衡现已基于使用统计而非整体卸载整层的方式，在设备/主机内存间分配路由专家。 | [#66368](https://github.com/vllm-project/vllm/issues/66368)

### 内存与 KV Cache
- **Mamba 内部 Checkpoint 支持所有预填充块** — 将对齐模式的 prefix caching 扩展至每个符合条件的预填充块，允许中间前向递归状态导出。 | [#70469](https://github.com/vllm-project/vllm/pull/70469)
- **GDS KV Offloading RFC** — 提议将 GPUDirect Storage 作为主要卸载层，与 CPU 并列。 | [#54777](https://github.com/vllm-project/vllm/issues/54777)
- **KV Offload 请求级晋升** — RFC 提议在请求时决定晋升并持续 pin 直至加载，消除陈旧预算导致驱逐竞争的时间窗口。 | [#66782](https://github.com/vllm-project/vllm/issues/66782)
- **SimpleCPUOffloadConnector 支持可扩展段** — 此前被阻止；现已对该连接器类型开放。 | [#70698](https://github.com/vllm-project/vllm/pull/70698)

### 投机解码
- **Qwen3.8 QSA 侧缓存的融合草稿元数据** — 启用 `num_speculative_tokens > 1` 时投机解码中跨草稿步骤的元数据复用。 | [#58449](https://github.com/vllm-project/vllm/pull/58449)
- **动态 SD 调度可观测性** — `SpeculativeConfig.__repr__` 现打印解析后的调度信息供调试。 | [#54748](https://github.com/vllm-project/vllm/pull/54748)

### RL 与容错
- **RL 后训练的 LoRA 支持** — 汇总跟踪议题（#70525），涵盖剩余缺口：内存源加载适配器（✅ 已完成）、热重载、多适配器批处理支持等。 | [#70525](https://github.com/vllm-project/vllm/issues/70525)
- **RL 容错 RFC** — 4 步生命周期：检测 → 安全重试 → Checkpoint 恢复 → 回放。集成外部 K8s/Ray/NVML 健康检查与 `/health_generate` 和 `/fault_tolerance/status` 接口。 | [#69590](https://github.com/vllm-project/vllm/issues/69590)

---

## 5. 稳定性与回归问题

### 严重 / P0

| 问题 | 严重性 | 描述 | 临时方案 / 修复状态 |
|-------|----------|-------------|------------------|
| [#56892](https://github.com/vllm-project/vllm/issues/56892) | **严重** | SM120（RTX PRO 6000 Blackwell）上 DeepSeek-V4.1-Flash 使用 `--enforce-eager` 时解码吞吐量极低；CUDA graphs 无法使用。影响 8× GPU 配置。 | 使用 CUDA graphs（若可接受）或等待 SM120 图捕获修复 |
| [#49717](https://github.com/vllm-project/vllm/issues/49717) | **高** | Gemma4 流式输出：`content` 为空，`reasoning` 承载完整输出（当 reasoning 通道保持开启时） | 无临时方案；修复进行中 |

### 高

| 问题 | 严重性 | 描述 | 修复 PR |
|-------|----------|-------------|--------|
| [#61233](https://github.com/vllm-project/vllm/issues/61233) | **高** | SM75（RTX 2080 Ti）上 ≥2 并发序列的完整图回放会导致引擎崩溃；logits 与 PIECEWISE 路径发散 | 暂无 |
| [#69047](https://github.com/vllm-project/vllm/issues/69047) | **高** | H200 上 CUDA MPS 环境下，Qwen3.5 系列 MTP（`method=mtp, k=3`）触发非法内存访问 | 暂无 |
| [#70701](https://github.com/vllm-project/vllm/issues/70701) | **高** | ExllamaLinearKernel 在 `in_features % 32 != 0` 时共享内存未初始化/越界访问 | 暂无 |

### 中等 / 已修复 Bug

| PR | 修复内容 |
|----|-----|
| [#68439](https://github.com/vllm-project/vllm/pull/68439) | 当模型权重导致采样器状态无空间时给出清晰的错误提示（初始化 OOM） |
| [#68531](https://github.com/vllm-project/vllm/pull/68531) | 模型加载阶段 OOM 时给出明确说明，替代 PyTorch 模糊的内存碎片提示 |
| [#63874](https://github.com/vllm-project/vllm/pull/63874) | 引擎关闭时释放 FlashInfer 单侧工作区（资源泄漏） |
| [#70728](https://github.com/vllm-project/vllm/pull/70728) | 稳定化 EPLB Humming 专家缩放布局跨 rank 的一致性 |
| [#70472](https://github.com/vllm-project/vllm/pull/70472) | Ripple 解析器：将围栏代码块中的工具调用示例保留为内容 |
| [#70373](https://github.com/vllm-project/vllm/issues/70373) | Bug：Qwen3 reasoning 解析器在 `skip_special_tokens: true` 时仍在 content 中输出 `<|im_end|>` |

---

## 6. 对应用开发者的意义

### 面向 Agent 与应用开发者
1. **多模态正在提速**：ViT CUDA Graph 工作（#38175）将改善 Qwen3-VL、Kimi K2.5 等模型的图像处理延迟。一旦发布，预期预填充速度将有显著提升。
2. **RL 集成日趋成熟**：若您使用 TRL、verl 或 SkyRL 进行后训练，RL 循环的原生 vLLM 集成已列入优先事项（#70525）。若您目前正在打补丁，请密切关注此议题。
3. **SSE keep-alive 改进待落地**：长思考模型在反向代理后运行时，队列/预填充等待期间面临超时断开风险。[#47647](https://github.com/vllm-project/vllm/issues/47647) 提议发送 keep-alive 注释；目前尚无修复。
4. **Qwen3 reasoning 解析器的工具调用 bug**：使用 `--reasoning-parser qwen3` 且 `enable_thinking: false` 时，`skip_special_tokens` 无法抑制 content 中的特殊 token。临时方案：在修复前手动去除输出中的 `<|im_end|>` 和 `<|endoftext|>`。

### 面向平台 / 基础设施工程师
1. **配置转储功能**：提议新增 `--dump-config` 参数，将解析后的 vLLM 配置序列化为 YAML，便于可复现部署和审计追踪。
2. **SM120 Blackwell 就绪状态**：RTX PRO 6000 Blackwell 上的生产部署应暂缓使用 `--enforce-eager`，直至 SM120 的 CUDA Graph 捕获修复上线（#56892）。
3. **RL 服务的 Batch Invariance**：正在进行的 batch-invariance 工作（跟踪 #27433）是实现 RL 服务零训练-推理不匹配的基石。若您正在使用 vLLM 进行 RLHF/DPO，此工作值得关注。
4. **Intel GPU MoE 的 EPLB**：Intel GPU 上的 MoE 专家放置现采用基于使用量的分层策略，预计将提升该平台混合专家模型的内存效率。

---

*简报生成日期：2026-11-30。数据来源：vllm-project/vllm。*

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

<think>The user wants me to translate the technical report from English to Simplified Chinese. I need to:

1. Translate the content maintaining the Markdown structure
2. Keep all technical terms, URLs, code references, issue numbers as-is
3. Use natural technical Chinese register
4. Output ONLY the translation without any preamble or fences

Let me translate section by section:

# SGLang Digest — 2026-11-30 → # SGLang 每日简报 — 2026-11-30

Let me work through this carefully, maintaining the exact structure and formatting.
</think>


# SGLang 每日简报 — 2026-11-30

## 1. 今日要闻

SGLang 项目呈现多平台并发开发的态势，PR 活动密集覆盖 NVIDIA Blackwell（SM120）、AMD MI355X 和 Ascend NPU 后端。MXFP4 量化在 CUTLASS 预处理路径中存在关键 bug，影响 GPT-OSS 的成对 w13 行；Agentic Cache Scheduling 路线图和 dLLM Serving 路线图均获得重大更新，表明长上下文和扩散模型推理能力正稳步推进。

## 2. 发版与breaking变更

**过去 24 小时内无版本发布。** 项目处于活跃开发中，暂无版本号更新。

## 3. 新模型与硬件支持

| 项目 | 描述 | 链接 |
|------|-------------|------|
| **Kimi-K3 `--language-model-only`** | PR 新增 vision-tower 跳过标志，支持 Kimi-K3 和 Kimi-K3.1 纯文本推理，消除 HBM 浪费和内核预编译开销 | [#52502](https://github.com/sgl-project/sglang/pull/52502) |
| **XPU/Intel LES + SSD Tier** | RFC 提出 Lookahead Expert Scheduling（LES）和 iGPU SSD 分层卸载方案，基于 #42557 的分页专家基础设施扩展 Intel XPU 支持 | [#46520](https://github.com/sgl-project/sglang/issues/46520) |
| **Gluon MegaMoE EP8 MXFP4/EP16 FP8** | 已关闭的 RFC，附带了 Gluon MegaMoE 的 EP8 MXFP4 和 EP16 FP8 专家并行实现代码 | [#41853](https://github.com/sgl-project/sglang/issues/41853) |

## 4. 性能与优化

### 已合入 / 进行中的 PR

| PR | 领域 | 优化内容 | 平台 |
|----|------|--------------|----------|
| [#53186](https://github.com/sgl-project/sglang/pull/53186) | KV布局 | MHA KV写入器和 HiCache 切换至 HND 布局用于 FP8 KV缓存 — SM107 解码内核 L2 读请求减半 | NVIDIA |
| [#53815](https://github.com/sgl-project/sglang/pull/53815) | MoE TopK | Ascend NPU 分发路径跳过未使用的 TopK 记录器掩码 | NPU |
| [#53943](https://github.com/sgl-project/sglang/pull/53943) | trtllm MHA | Blackwell 上滑动窗口层的解码序列长度跳过分裂 | NVIDIA |
| [#53835](https://github.com/sgl-project/sglang/pull/53835) | Attention | Ascend 950 上 DeepSeek-V4.1 跳过未使用的压缩 KV 长度 | NPU |
| [#53836](https://github.com/sgl-project/sglang/pull/53836) | DSpark | Ascend 950 上 `wo_a` 操作数保持 BF16 — 每次调用节省 128 MiB 权重转换临时开销 | NPU |
| [#53837](https://github.com/sgl-project/sglang/pull/53837) | Engram | Ascend 950 门控核融合，连续 BF16 激活 | NPU |
| [#53838](https://github.com/sgl-project/sglang/pull/53838) | MoE HashTopK | 无 Waterfill 负载均衡器时，跳过填充行的双重掩码 | NPU/AMD |
| [#52082](https://github.com/sgl-project/sglang/pull/52082) | DFLASH KV | SM90 上 DFLASH FA4 draft 保留 FP8 KV缓存 | NVIDIA |
| [#51815](https://github.com/sgl-project/sglang/pull/51815) | GDN Prefill | SM90 上 GDN prefill 图捕获优先使用 Triton 而非 FlashInfer | NVIDIA |
| [#53219](https://github.com/sgl-project/sglang/pull/53219) | MiniMax M3 MSA | 使用单一 2-D gather 构建 MSA-v1 页表，而非逐行复制索引 | NVIDIA |
| [#48875](https://github.com/sgl-project/sglang/pull/48875) | GLM-5.3-Flash | AMD 上为缓存前缀 extend 启用可中断 prefill 图回放 | AMD |
| [#44417](https://github.com/sgl-project/sglang/pull/44417) | GLM-5.3-Flash MTP | 减少 MTP 验证中的 DSA k-pool 索引器启动次数（融合 cast/index 内核） | AMD |

### 活跃路线图与 RFC

| Issue | 主题 | 状态 |
|-------|-------|--------|
| [#39499](https://github.com/sgl-project/sglang/issues/39499) | **dLLM Serving** — 块级扩散推理连续生成 | 活跃路线图 |
| [#43098](https://github.com/sgl-project/sglang/issues/43098) | **Agentic Cache Scheduling** — 超节点级 KV 缓存共享（L1 GPU / L2 host） | Q4 路线图 |
| [#50336](https://github.com/sgl-project/sglang/issues/50336) | **多GPU部分专家卸载** 用于大型 MoE 推理 | RFC |

## 5. 稳定性与回归

### 关键 Bug（活跃中）

| Issue | 严重度 | 描述 | 临时方案 / 修复进度 |
|-------|----------|-------------|------------------|
| [#53571](https://github.com/sgl-project/sglang/issues/53571) | **高** | MXFP4 SM120 CUTLASS 预处理假设 GPT-OSS 成对 w13 行并硬编码 SwiGLU 标量 — 对其他架构路由错误 | 修复中 |
| [#53849](https://github.com/sgl-project/sglang/issues/53849) | **高** | 动态 HiCache 存储挂载时，任何 rank 非空闲都会导致健康 rank 在 `_create_sync_groups` 中挂死 | 修复中 |
| [#53818](https://github.com/sgl-project/sglang/issues/53818) | **高** | 原生多模态 `/generate` 批处理在请求ID正确的情况下返回另一张图片的描述 | 修复中 |
| [#53934](https://github.com/sgl-project/sglang/issues/53934) | **中** | ERNIE-4.5-VL 上 `--enable-return-routed-experts` 启动崩溃（config 含 `moe_k` 而非 `num_experts_per_tok`） | 修复中 |
| [#53766](https://github.com/sgl-project/sglang/issues/53766) | **中** | `/v1/completions` 配合 `--completion-template`，suffix 缺失时向 prompt 插入字面量 `"None"` | 修复中 |
| [#53828](https://github.com/sgl-project/sglang/issues/53828) | **中** | 非正数 `--page-size` 绕过校验，启动时崩溃 | 修复中 |

### CI 状态

- `main` 分支 **11 个失败测试**，**16 个不稳定测试**（最近自动更新：2026-11-30 03:10 UTC）
- AMD 夜间基准测试追踪 AMD 特定失败于 [#45847](https://github.com/sgl-project/sglang/issues/45847)
- 近期修复了 914 个测试（基础设施持续改进中）

### 此前活跃 / 现已关闭

| Issue | 主题 | 备注 |
|-------|-------|-------|
| [#53447](https://github.com/sgl-project/sglang/issues/53447) | 格式错误的 `response_format.schema` 返回 HTTP 500 而非 400 | 已关闭 |
| [#41654](https://github.com/sgl-project/sglang/issues/41654) | Mamba 混合模型 `--max-total-tokens` 崩溃 | 已关闭 |
| [#37834](https://github.com/sgl-project/sglang/issues/37834) | `--enable-linear-replayssm` 降低 Mamba 前缀缓存效果 | 已关闭 |

## 6. 对应用开发者的影响

**今日部署？** CI 有 11 个活跃失败用例 — 若稳定性至关重要，避免在大规模提交当天升级。多模态批处理交叉污染 bug（[#53818](https://github.com/sgl-project/sglang/issues/53818)）对生产视觉管线影响严重；在问题解决前，避免在原生 `/generate` 中使用批处理。

**长上下文工作负载：** HiSparse 路线图（[#28874](https://github.com/sgl-project/sglang/issues/28874)）和 Agentic Cache Scheduling（[#43098](https://github.com/sgl-project/sglang/issues/43098)）均针对扩展上下文的内存缩减 — 若计划部署 128K+ 上下文，应密切关注这两个路线图的落地时间。

**AMD/ROCm 用户：** GLM-5.3-Flash 可中断 prefill 修复（[#48875](https://github.com/sgl-project/sglang/pull/48875)）显著改变了 MI355X 上的 agentic 多轮性能；对 AMD 硬件上的生产级 agentic 部署而言，这是重大改进。

**MoE 部署：** 多GPU部分专家卸载 RFC（[#50336](https://github.com/sgl-project/sglang/issues/50336)）解决了大型 MoE 模型的工作集管理问题 — 若所服务模型超出单卡专家容量，此 RFC 值得密切跟进。

**NPU/Ascend 用户：** 今日有 4 个 PR 合入，聚焦 Ascend 950 优化（门控融合、BF16 操作数保留、压缩 KV 长度跳过）— 若使用华为基础设施，上游收益可观。

---

*数据来源：github.com/sgl-project/sglang — 截至 2026-11-30*

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

<think>The user wants me to translate the technical report from English to Simplified Chinese while following specific rules. Let me carefully translate this maintaining all the structure, technical terms, and formatting.

Key things to preserve:
- All Markdown structure (headings, tables, lists, etc.)
- URLs and links
- Issue/PR references (#numbers)
- Code spans and blocks
- Numbers and dates
- Project names and technical identifiers

I need to use natural technical Chinese - not literal word-for-word. Let me translate this carefully.
</think>


# llama.cpp 每日简报 — 2026-11-30

## 1. 今日要点

本日项目为 Anthropic `/v1/messages` API 补齐了计时遥测能力（PR #30244），实现了与 OpenAI Responses 端点一致的延迟元数据。同时，后端性能问题仍是 issue 区的主要焦点：Vulkan 用户反馈 Gemma 4 和 MoE 工作负载在最近的 scaled-MUL_MAT 改动后出现 50–70% 的性能回退，`ggml_nbytes()` 中的整数溢出漏洞修复也在推进中。CPU SIMD 加速持续推进，AVX-VNNI 和 AVX-512 VBMI/VNNI 优化路径已合入，分别覆盖 Q4_K 和 IQ2/IQ3 量化内核。

---

## 2. 发版与变更

| 提交 | 改动 | 影响 |
|------|------|------|
| [`b12855`](https://github.com/ggml-org/llama.cpp/commit/b12855) | Server：在 Anthropic `/v1/messages` 流式/非流式响应中返回 `timings` | API 对齐——消费 Anthropic 响应的客户端现在可以获取延迟元数据 |
| [`b12854`](https://github.com/ggml-org/llama.cpp/commit/b12854) | 在 `llama-cli` 和 `llama-bench` 间共享 KV 缓存参数解析器；`llama-bench` 现支持 `f32` KV 缓存 | 配置兼容——若此前受限于量化缓存，benchmark 结果可能产生差异 |
| [`b12853`](https://github.com/ggml-org/llama.cpp/commit/b12853) | Server：将 `--json-schema` 透传给 Jinja 聊天模板 | 行为变更——schema 约束现在在聊天模板解析阶段强制生效 |

**本日未检测到弃用或迁移通知。**

---

## 3. 新模型与硬件支持

| PR / 提交 | 范围 | 详情 |
|-----------|------|------|
| [`#32767`](https://github.com/ggml-org/llama.cpp/pull/32767) (开放中) | **GigaChat 4** — 708B MoE，激活 41B | 混合架构，结合 **DeepSeek Sparse Attention (DSA)** 与 **Gated DeltaNet (GDN)**，使用截断 SwiGLU；首个对该俄罗斯大语言模型的主流入库支持 |
| [`#31372`](https://github.com/ggml-org/llama.cpp/pull/31372) (开放中) | **Spark2.5 DSpark** draft 支持 | Spark-X2.6 draft 头的转换与推理（复用 Spark2.5 运行时） |
| [`#33280`](https://github.com/ggml-org/llama.cpp/pull/33280) (开放中) | **BERT dense projections** | 支持 `dense_2.weight` 输出投影，用于 Sentence Transformers（如 384→1024 维） |
| [`b12852`](https://github.com/ggml-org/llama.cpp/commit/b12852) | **ROCm HIP sparse flash attention** (GCN) | AMD GPU 新稀疏注意力核函数路径 |
| [`#33240`](https://github.com/ggml-org/llama.cpp/pull/33240) (开放中) | **OpenCL scaled MUL_MAT** | 新增 `ggml_mul_mat_ext` 后处理核函数，支持权重缩放运算 |
| [`#32746`](https://github.com/ggml-org/llama.cpp/pull/32746) (开放中) | **MiniCPM5 XML tool calls** 恢复 | 恢复 MiniCPM5 工具调用解析及 Responses API 客户端工具发现 |

---

## 4. 性能与优化

### 已合入

| PR / 提交 | 领域 | 改进 |
|-----------|------|------|
| [`#33343`](https://github.com/ggml-org/llama.cpp/pull/33343) | **CPU — AVX-VNNI Q4_K GEMM** | 新增 `ggml_gemm_q4_K_8x8_q8_K` 路径，面向 AVX2+VNNI（无 AVX-512）目标；权重解包通过 16 行分块摊销 |
| [`#33331`](https://github.com/ggml-org/llama.cpp/pull/33331) | **CPU — AVX-512 VBMI/VNNI IQ2/IQ3** | IQ2_XXS/XS/S 与 IQ3_XXS/S 相比 AVX2 提速 1.15×–2.3×；结果位级一致 |
| [`#32961`](https://github.com/ggml-org/llama.cpp/pull/32961) | **SYCL — MMQ 重新启用** Q4_0/Q4_1/Q5_0/Q5_1/Q8_0 | 修复 scratch buffer 零初始化 bug；SYCL 上混合精度量化现已正常可用 |
| [`#33154`](https://github.com/ggml-org/llama.cpp/pull/33154) | **SYCL — ESIMD DMMV for IQ3_S** | 重排序单列解码，增加可选 SLM 暂存缓冲区 |
| [`b12846`](https://github.com/ggml-org/llama.cpp/commit/b12846) | **WebGPU — flash attention prefill** | Prefill 核函数吞吐量提升 |
| [`b12845`](https://github.com/ggml-org/llama.cpp/commit/b12845) | **WebGPU — MUL_MAT/MUL_MAT_ID weight scale** | 修复 NVFP4 expert 和 Q8_0 Gemma 4 expert 的回退问题（自 #28898 起被 `supports_op` 拒绝） |

### 进行中

| PR | 领域 | 目标 | 备注 |
|----|------|------|------|
| [`#33076`](https://github.com/ggml-org/llama.cpp/pull/33076) | **Vulkan — Intel Xe2 ANV matmul tile clamp** | Arc Pro B60 / BMG G21 | 大 tile 分发（>64×64）导致计算引擎 stall；ANV 上限制 tile 为 medium 尺寸 |
| [`#33339`](https://github.com/ggml-org/llama.cpp/pull/33339) | **SYCL — Gated DeltaNet pending-token replay** | Intel GPU via SYCL | #31669 后续；将 GDN replay 移入独立流水线，消除投机解码期间的 CPU 回退 |
| [`#33289`](https://github.com/ggml-org/llama.cpp/pull/33289) | **WebGPU — GDN replay split pipeline** | WebGPU 后端 | 将 pending-token replay 从 gated delta net 算子中分离 |
| [`#33264`](https://github.com/ggml-org/llama.cpp/pull/33264) | **安全 — `ggml_nbytes()` 溢出** | 所有后端 | 大型张量（~10¹⁷ 元素）先乘后除导致 `size_t` 环绕；返回灾难性的小值 |

---

## 5. 稳定性与回退

| Issue | 严重程度 | 后端 | 概述 | 修复 PR？ |
|-------|----------|------|------|-----------|
| [**#33263**](https://github.com/ggml-org/llama.cpp/issues/33263) | 🔴 **高** | Vulkan | Gemma 4 `ffn_down_exps` 自 #28898 以来回退到 CPU（scaled MUL_MAT_ID 不支持）；**慢 50–70%** | — |
| [**#33246**](https://github.com/ggml-org/llama.cpp/issues/33246) | 🔴 **高** | Vulkan | Gemma 4 QAT 回退——自 #28898 以来 prefill 降约 60%，decode 降约 37% | — |
| [**#33270**](https://github.com/ggml-org/llama.cpp/issues/33270) | 🟡 **中** | Vulkan | RDNA4 GPU 上 MoE decode 繁忙但显存带宽仅利用约 25%；~50–67 tok/s vs 260–280 tok/s 理论上限 | — |
| [**#30832**](https://github.com/ggml-org/llama.cpp/issues/30832) | 🟡 **中** | Vulkan | 严重 RDNA2 Flash Attention 瓶颈——大上下文模型因严格的 shmem 限制而 stall | — |
| [**#33228**](https://github.com/ggml-org/llama.cpp/issues/33228) | 🟡 **中** | Vulkan | Intel Arc 64B 对齐断言失败（`ggml-vulkan.cpp:6464`），Inkling-2-Mini DSpark drafter | — |
| [**#33040**](https://github.com/ggml-org/llama.cpp/issues/33040) | 🟡 **中** | CUDA | 多卡 MoE：默认切分时所有权重绑定在 device 0；`--n-cpu-moe` 仅卸载 device 0；DS-V4 fused op 绑定在 device 0 | — |
| [**#33263**](https://github.com/ggml-org/llama.cpp/issues/33263) | 🟢 **低** | OpenVINO | B580 + 5700X3D 上 token 生成率低（Issue #27682，待处理） | — |
| [**#28384**](https://github.com/ggml-org/llama.cpp/issues/28384) | 🟢 **低** | SYCL | `test-backend-ops` CONV_2D、CPY、ROLL、FLASH_ATTN_EXT 失败 | — |

**本日关闭的重要 Issue：**
- [#30577](https://github.com/ggml-org/llama.cpp/issues/30577) — llama-server 通过 `--cache-prompt` 引发 VRAM DoS（已关闭）
- [#29498](https://github.com/ggml-org/llama.cpp/issues/29498) — `X-Conversation-Id` 导致无上限的可恢复流会话（已关闭）

---

## 6. 对应用开发者的影响

**1. Anthropic API 兼容性现已完整。** 如果你通过 llama.cpp server 路由 Anthropic 格式的请求，现在可以在流式 delta 事件和最终响应中依赖 `timings` 字段——与 OpenAI 端点完全一致。请更新客户端的计时数据提取逻辑以消费这些字段。

**2. Vulkan 后端在 Gemma 4 和 MoE 模型上存在严重回退。** #28898 的 scaled-MUL_MAT 改动导致 Gemma 4（尤其是 QAT 变体）在 Intel Arc 或 AMD RDNA3/4 GPU 上的 decode 速度慢 50–70%。如果性能是关键指标，在问题解决前请考虑切换到 CUDA 或 CPU 后端。请关注 [#33263](https://github.com/ggml-org/llama.cpp/issues/33263) 和 [#33246](https://github.com/ggml-org/llama.cpp/issues/33246)。

**3. 新的 AVX-VNNI CPU 路径令 Alder Lake 及更新款 Intel 消费级芯片受益。** 在仅支持 AVX2（无 AVX-512）的 CPU 上使用 Q4_K 量化的应用将获得更低的单 token 延迟——无需改代码，重新编译到最新提交即可。

**4. GigaChat 4 即将到来。** 708B MoE + Gated DeltaNet 混合架构正在活跃 review 中（[#32767](https://github.com/ggml-org/llama.cpp/pull/32767)）。如果你需要 GigaChat 支持，请关注此 PR；它引入的 DSA + GDN 混合注意力与现有 MoE 模式差异显著。

**5. `ggml_nbytes()` 整数溢出安全修复待合入。** PR [#33264](https://github.com/ggml-org/llama.cpp/pull/33264) 修复了 GHSA-96jg 的绕过问题。加载具有异常张量维度的 GGUF 文件的应用应在修复合入后优先更新。

**6. WebGPU 正在完善 Gemma 4 支持。** MUL_MAT/MUL_MAT_ID weight-scale 修复（[b12845](https://github.com/ggml-org/llama.cpp/commit/b12845)）重新启用了 WebGPU 上的 NVFP4 和 Q8_0 Gemma 4 expert——如果此前因此被阻塞，请重新测试。

---

*简报基于 2026-11-30 github.com/ggml-org/llama.cpp 活动生成。所有链接均指向 `ggml-org/llama.cpp` 仓库。*

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

<think>The user wants me to translate this Ollama digest from English to Simplified Chinese. Let me translate it carefully while following all the rules:

1. Output ONLY the translation
2. Preserve Markdown structure exactly
3. Keep URLs, numbers, dates, code references verbatim
4. Keep project names, repo slugs, usernames, version tags, file paths, API/config identifiers in original form
5. Use natural technical Chinese register

Let me translate section by section:

---

# Ollama Digest — 2026-11-30

# Ollama 每日简报 — 2026-11-30

## 1. Today's Highlights

## 一、今日要点

Ollama maintainers are advancing the **Inkling 2 Mini CUDA backend** (PR #19909), bringing NVFP4 activation and tensor-core expert routing to NVIDIA GPUs—a significant expansion beyond the existing Metal path. Simultaneously, the **MLX runner** is receiving multiple targeted fixes: cache eviction regression (PR #20023, #19964), Gemma 4 tool-call parsing (PR #20025), and embedding truncation correctness (PR #20031). A **security patch** for two critical CVEs in the `seroval` dependency (CVE-2026-104846, CVE-2026-59940) landed in PR #20010.

Ollama 维护团队正在推进 **Inkling 2 Mini CUDA 后端**（PR #19909），为 NVIDIA GPU 带来 NVFP4 激活和 tensor-core 专家路由机制——这是在现有 Metal 路径上的重大扩展。与此同时，**MLX runner** 正在接收多个针对性修复：缓存逐出回归问题（PR #20023、#19964）、Gemma 4 工具调用解析（PR #20025）以及嵌入截断正确性（PR #20031）。`seroval` 依赖中的两个关键 CVE（CVE-2026-104846、CVE-2026-59940）的**安全补丁**已在 PR #20010 中合入。

## 2. Releases & Breaking Changes

## 二、版本更新与破坏性变更


过去 24 小时内没有新版本发布。

| 项目 | 详情 | 链接 |
|------|---------|------|
| **安全补丁** | `seroval` 升级至 1.6.11，修复 `app/ui/app` 中的 CVE-2026-104846 和 CVE-2026-59940 | [PR #20010](https://github.com/ollama/ollama/pull/20010) |
| **回归问题** | v0.40.18 在 Windows/ROCm 上的 JSON schema 请求出现回归，加载中途失败且响应体为空（HTTP 200） | [Issue #19918](https://github.com/ollama/ollama/issues/19918) |

---

## 3. New Model & Hardware Support

## 三、新模型与硬件支持

| 功能 | 状态 | 详情 | 链接 |
|---------|--------|---------|------|
| **Inkling 2 Mini CUDA 后端** | 进行中 | NVFP4 激活（4-over-6）、SM120/121 CUDA 内核、通过 BF16 tensor cores 实现 MXFP8 专家聚合（qmm_sm80） | [PR #19909](https://github.com/ollama/ollama/pull/19909) |
| **视频输入** | 进行中 | API 中的 `videos` 字段、OpenAI 兼容的 `video_url` 输入、通过 llama-server 实现桌面端附件支持 | [PR #12962](https://github.com/ollama/ollama/pull/12962) |
| **OpenAI `max_completion_tokens`** | 需求提出 | 适配 chat completions 中 `max_tokens` 的弃用趋势 | [Issue #7125](https://github.com/ollama/ollama/issues/7125) |

---

## 4. Performance & Optimization

## 四、性能与优化

| 领域 | 变更 | 影响 | 链接 |
|------|--------|--------|------|
| **MLX 缓存逐出** | 在活跃前缀上保留恢复点 | 修复长对话场景下 8,191 → 19,493 缓存 token 的上限问题 | [PR #20023](https://github.com/ollama/ollama/pull/20023) |
| **MLX 批量草稿** | 共享 DFlash2、MTP、D 的批量提案/回放 | 在并发请求间复用草稿前向传播和词汇投影 | [PR #19769](https://github.com/ollama/ollama/pull/19769) |
| **MLX Inkling 目标验证** | 跨输出瓦片复用专家路由元数据 | 加速 Metal 上的 Inkling 2 Mini 推理 | [PR #20016](https://github.com/ollama/ollama/pull/20016) |
| **MLX Inkling 注意力前导** | 减少线程组同步 | 降低屏障开销（仅查询头：5 → 1；K/V 头：9 → 5） | [PR #19995](https://github.com/ollama/ollama/pull/19995) |
| **Gemma 4 注意力** | 在转置前进行归一化以避免连续缓冲区物化 | 消除 MLX runner 中的布局拷贝 | [PR #20003](https://github.com/ollama/ollama/pull/20003) |
| **Gemma 4 首 token 延迟** | 投机解码路径使用目标模型首 token | 预热后 Gemma 4 MTP 对话的 TTFT 更快 | [Issue #20004](https://github.com/ollama/ollama/issues/20004) |
| **嵌入批量并发** | 限制并发项目数至 llama-server 槽位数 | 防止 tokenization 连接绕过信号量限制 | [PR #20027](https://github.com/ollama/ollama/pull/20027) |

---

## 5. Stability & Regressions

## 五、稳定性与回归问题

按用户影响程度排序：

| 严重程度 | 问题 | 状态 | 链接 |
|----------|-------|--------|------|
| **高** | Mac：非管理员用户"重启以更新"失败（28 条评论） | 开放中 | [Issue #11972](https://github.com/ollama/ollama/issues/11972) |
| **高** | Windows RTX 5090：工具调用期间 Runner 断开连接，HTTP 500 `/tokenize` | 开放中 | [Issue #19439](https://github.com/ollama/ollama/issues/19439) |
| **中** | v0.40.18 ROCm：JSON schema 请求加载中途失败，响应体为空（HTTP 200） | 开放中 | [Issue #19918](https://github.com/ollama/ollama/issues/19918) |
| **中** | MLX：Inkling 2 约 64k tokens 后前缀缓存被完全逐出（回归） | 开放中 | [Issue #19819](https://github.com/ollama/ollama/issues/19819) |
| **中** | MLX：尽管约 17 GiB 空闲内存，历史记录仍被截断至 8,191 tokens | 修复 PR 开放中 | [Issue #19962](https://github.com/ollama/ollama/issues/19962) |
| **中** | Cloud `beam`：带 tools 数组的请求中缺少 tool_calls | 回归测试 PR | [Issue #19804](https://github.com/ollama/ollama/issues/19804), [PR #20014](https://github.com/ollama/ollama/pull/20014) |
| **中** | Qwen3-Coder / OLMo3：后续 system 消息被静默丢弃 | 开放中 | [Issue #19975](https://github.com/ollama/ollama/issues/19975) |
| **低** | phi4-mini：多轮 `tool_calls` 历史记录中 JSON 格式错误 | 开放中 | [Issue #19997](https://github.com/ollama/ollama/issues/19997) |
| **低** | Windows：`ollama ps` 低报模型大小且当溢出至 RAM 时显示 100% GPU | 修复 PR 开放中 | [Issue #19996](https://github.com/ollama/ollama/issues/19996) |
| **低** | MLX：截断时分隔 UTF-8 字符导致嵌入向量变化 | 修复 PR 开放中 | [Issue #20028](https://github.com/ollama/ollama/issues/20028), [PR #20031](https://github.com/ollama/ollama/pull/20031) |

---

## 6. What This Means for Application Developers

## 六、对应用开发者的影响

1. **如果使用 macOS，请立即升级**：v0.40.18 在 Windows/ROCm 上引入了 JSON schema 回归问题；macOS 用户如果依赖结构化输出，在自动更新前应验证工作负载是否正常。

2. **Windows RTX 50 系列上的工具调用可靠性**：如果在配备更新 NVIDIA 硬件的 Windows 上运行 Ollama 且 Agent 使用函数调用，应监控偶发的 HTTP 500 错误，修复尚未合入。

3. **MLX runner 缓存行为**：Apple Silicon 上的长对话会话可能会重 tokenize 超出预期的上下文。PR #20023 和 #19964 正在等待合入；如果现在需要临时方案，可考虑将会话拆分为较短的轮次。

4. **Cloud API `beam` 模型**：如果使用带有 tools 的托管 `beam` 模型，在回归测试（PR #20014）合入且底层问题修复前，`tool_calls` 将为空。

5. **嵌入截断**：如果流水线在 MLX 上通过 `truncate:true` 对多字节文本依赖 `/api/embed`，请在 PR #20031 合入前暂停升级至 v0.40.18。

6. **CLI 语音流式输出**：如果将 Windows 生成的文本通过管道传给 `ollama speech`，当前版本会将段落缓冲到 EOF；PR #20026 修复了这个问题。

7. **社区集成**：Trek（跨平台编码 Agent 运行器）和 Desktop LLM Helper（Windows 热键覆盖层）分别在 PR #20029 和 #20017 中被列为新增集成。</think>



</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

<think>The user wants me to translate a GitHub technical report digest about LiteLLM from English to Simplified Chinese. I need to follow the rules carefully:

1. Output ONLY the translation. No preamble, no explanation, no markdown fences around the whole output.
2. Preserve the Markdown structure exactly: headings, tables (including column alignment rows), lists, blockquotes, bold/italic, horizontal rules, emoji.
3. Keep URLs, link targets, code spans, code blocks, numbers and dates verbatim.
4. Keep project names, repository slugs, usernames, version tags, file paths and API/config identifiers in their original form — do not translate them.
5. Use natural technical Chinese, the register of a Chinese developer newsletter — not a literal word-for-word rendering.

Let me translate this carefully, maintaining the technical Chinese register.

Let me go through section by section:

**LiteLLM Digest — 2026-11-30**

LiteLLM 动态 — 2026-11-30

**1. Today's Highlights**

1. 今日要闻

**2. Releases & Breaking Changes**

2. 版本发布与破坏性变更

**3. New Model & Hardware Support**

3. 新模型与硬件支持

**4. Performance & Optimization**

4. 性能与优化

**5. Stability & Regressions**

5. 稳定性与回归问题

**6. What This Means for Application Developers**

6. 对应用开发者的影响

Let me translate the content:

"A critical bug has surfaced where **Azure AI models exceed context window limits** when routed through LiteLLM Proxy with OpenWebUI (#53716, 11 comments), indicating a parameter translation gap in the `llm translation` layer."

一个关键 bug 已经浮出水面：**Azure AI 模型**通过 LiteLLM Proxy 配合 OpenWebUI 路由时会超出上下文窗口限制（#53716, 11 条评论），表明 `llm translation` 层存在参数转换缺陷。

Meanwhile, the MCP subsystem continues to receive significant investment—three PRs landed to improve OAuth reauthentication propagation, event cursor binding, and callback timeout handling. 

与此同时，MCP 子系统持续获得大量投入——三个 PR 已经合并，改进了 OAuth 再认证传播、事件游标绑定和回调超时处理。Rust 网关正在积累动力，本地定价逻辑现在可以将无法定价的调用路由到 Python，加上 Prometheus 指标集成通过 Rust crate 实现。

Rust 网关通过原生定价逻辑持续优化，现在能够将无法计价的调用路由到 Python，同时通过 Rust crate 集成 Prometheus 指标监控。

在最后 24 小时内没有新的版本发布。

如果使用 Prisma 0.15.0，Proxy 1.111.0 版本存在兼容性问题，缺少 `prisma.builder` 模块导入，这会在配置数据库时阻止系统启动。

目前没有新的版本发布。

如果使用 Prisma 0.15.0，Proxy 1.111.0 版本存在兼容性问题，缺少 `prisma.builder` 模块导入，这会在配置数据库时阻止系统启动。

我会按照用户规则逐段翻译，输出完整内容。
</think>


# LiteLLM 动态 — 2026-11-30

## 1. 今日要闻

一个关键 bug 已经浮出水面：**Azure AI 模型**在通过 LiteLLM Proxy 配合 OpenWebUI 路由时会超出上下文窗口限制（#53716，11 条评论），表明 `llm translation` 层存在参数转换缺陷。与此同时，MCP 子系统持续获得大量投入——三个 PR 落地，改进了 OAuth 再认证传播、事件游标绑定和回调超时处理。Rust 网关正在积累动能，本地定价逻辑现已能够将无法计价的调用路由到 Python，再加上通过 Rust crate 集成 Prometheus 指标。

## 2. 版本发布与破坏性变更

- **过去 24 小时内无新版本发布。**
- **迁移注意事项（可能存在破坏性）：** Proxy **1.111.0** 与 **Prisma 0.15.0** 不兼容，原因是缺少模块导入（`prisma.builder`），导致配置数据库时启动失败（#54951，3 条评论）。已在请求将 #54416 backport 至 1.111.x 分支。**如果你在新环境中执行 `pip install`，请暂时停留在 1.110.3 或手动 patch。**

## 3. 新模型与硬件支持

- **成本表更新** — PR #54742 刷新了跨 Azure AI Foundry、Cloudflare、Databricks、Fireworks、Groq、Voyage、Together、Perplexity、Nebius、Vertex、Bedrock、Mistral、OpenAI、Qwen 和 ai& 的模型注册表。值得注意的变化包括 Databricks 优先级镜像费率修正，以及 Mistral 4 缓存 token 定价（按 Azure 公告，为正常输入成本的 10%）。
- **Bedrock Mantle schema 长度限制** — PR #55112 将工具/结构化输出 schema 中的 `maxLength` 上限设为 10,000 tokens，因为 Bedrock Mantle 现已拒绝更大的值。这直接影响转发到 Bedrock 部署的 MCP 和编辑器工具 schema。
- **Claude Code 工具引用** — Issue #36540（2 条评论，5 👍）指出 `/v1/responses` 转换会丢弃包含 `tool_reference` 的 `tool_result` 块，导致在 OpenAI Responses 路径模型上使用 Claude Code 的工具搜索失效。

## 4. 性能与优化

| PR | 领域 | 描述 |
|----|------|------|
| [#55138](https://github.com/BerriAI/litellm/pull/55138) | 缓存 | `cache_params.namespace` 现已正确传递给 `RedisCache` 以支持原生存储；v1.110.0+ 升级后计数器拆分一次。 |
| [#42737](https://github.com/BerriAI/litellm/pull/42737) | Router | 当 token 限制已配置时，跳过 `/v1/models` 发现轮询，避免冷启动和在缩容至零 GPU 后端上的计费。 |
| [#51839](https://github.com/BerriAI/litellm/pull/51839) | 回调 | 新增 `image_guard` 回调，在命中 vLLM 支持的多模态部署前主动裁剪超大图片载荷（已在上海科技大学 GenAI 平台生产验证）。 |
| [#55077](https://github.com/BerriAI/litellm/pull/55077) | Gateway | 无法计价的调用现在统一路由到 Python（此前仅限有预算约束的调用方）；实现精准消费追踪。 |
| [#55118](https://github.com/BerriAI/litellm/pull/55118) | 可观测性 | Python proxy 指标现在通过 Rust crate 记录以支持 Prometheus 导出。 |
| [#54891](https://github.com/BerriAI/litellm/pull/54891) | CI | Rust 测试 job 超时从 30 分钟延长至 45 分钟，防止过早中断。 |

## 5. 稳定性与回归问题

**高危：**
- [#53716](https://github.com/BerriAI/litellm/issues/53716) — Azure AI 模型通过 OpenWebUI 时抛出 `ContextWindowExceededError`，尽管已设置默认参数。LLM 翻译层疑似设置了冲突的上下文限制。目前尚无修复 PR。
- [#20727](https://github.com/BerriAI/litellm/issues/20727) — Gemini `vertex_ai` 直通在 v1.81.3 回归（v1.81.0 正常）；fallbacks 使用方式有误。自 2 月起持续至今，11 月 30 日仍有更新。

**中危：**
- [#38270](https://github.com/BerriAI/litellm/issues/38270) — `/v1/responses` 在跨多步工具调用工作流中向非 Gemini 提供商泄露 Gemini 思维签名和外部函数调用 ID。
- [#36929](https://github.com/BerriAI/litellm/issues/36929) — Gemini 的 reasoning/thinking 内容在 `reasoning.effort=medium|high` 时泄露到 `/responses` 的 `output_text` 中，破坏严格的 `json_schema` 校验。
- [#38926](https://github.com/BerriAI/litellm/issues/38926) — `stream_options.include_usage=true` 将流式工具调用参数压缩到流末尾一次性发出，改变了客户端可见的 chunk 粒度。

**低危（含修复进展）：**
- [#55121](https://github.com/BerriAI/litellm/pull/55121) — 修复 MCP 目录分页不再以客户端 IP 作为游标键，解决负载均衡场景下的游标不匹配问题。
- [#55123](https://github.com/BerriAI/litellm/pull/55123) — 修复 MCP OAuth 在授权时保留 `offline_access` scope。
- [#54815](https://github.com/BerriAI/litellm/pull/54815) — MCP OAuth 再认证现已作为标准 401 传播到 HTTP 响应。

**近期已关闭（已验证修复）：**
- [#23451](https://github.com/BerriAI/litellm/issues/23451) — UI 登录失败尽管密码设置正确 → **已关闭**。
- [#27492](https://github.com/BerriAI/litellm/issues/27492) — `use_chat_completions_api: true` 在遇到 `reasoning_content` 时丢弃 `content` → **已关闭**。
- [#54964](https://github.com/BerriAI/litellm/pull/54964) — Gateway 现已服务 `/v1/messages` 部署，且 `model_info.mode=chat/completion` → **已合并**。

## 6. 对应用开发者的影响

1. **如果你运行的是数据库连接的 proxy：** 请锁定在 v1.110.3 或等待 Prisma 0.15 backport 再升级。现在执行 `pip install --upgrade` 会得到一个无法启动的 proxy。

2. **如果你在 Bedrock Mantle 上使用复杂工具 schema：** 在 #55112 合并前应用 schema 长度限制补丁（设置 `maxLength ≤ 10000`），否则你的工具调用将静默报错。

3. **如果你在负载均衡器后使用 MCP 服务器：** [#55121](https://github.com/BerriAI/litellm/pull/55121) 中的游标修复移除了客户端 IP 依赖——可用时升级以避免游标不匹配。

4. **如果你跨提供商依赖 `/v1/responses`：** 思维签名泄露（#38270）和 `json_schema` 污染（#36929）意味着来自 Gemini 的响应可能携带非标准字段，导致下游代码或验证器拒绝。建议在补丁可用前主动剥离这些字段。

5. **如果你运行 vLLM 多模态部署：** 新的 `image_guard` 回调（#51839）可在请求到达 GPU worker 前裁剪超大载荷，减少因配置错误请求导致的 OOM 风险。

6. **如果你需要按模型配置出口代理：** 按模型设置 SOCKS5/出站代理的功能请求（#25563，8 👍）仍处于开放状态。当前的临时方案是在进程级别设置全局 `HTTP_PROXY`/`HTTPS_PROXY`。

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

<think>The user wants me to translate an English technical report into Simplified Chinese. I need to follow the rules:
1. Output ONLY the translation. No preamble, no explanation, no markdown fences.
2. Preserve the Markdown structure exactly: headings, tables, lists, blockquotes, bold/italic, horizontal rules, emoji.
3. Keep URLs, link targets, code spans, code blocks, numbers and dates verbatim.
4. Keep project names, repository slugs, usernames, version tags, file paths and API/config identifiers in their original form.
5. Use natural technical Chinese, the register of a Chinese developer newsletter.

Let me translate this carefully, maintaining the technical register and natural Chinese expression.
</think>


# Unsloth 速报 — 2026-11-30

## 1. 今日要点

Unsloth 本日在训练侧投入了大量优化工作，包括 float16 GPU 上的重要 FSDP2 改进和零拷贝 optimizer offload。Studio 侧则以 UI 打磨和 RAG 修复为主。v0.1.925-beta 中引入的 nvfp4 GGUF loader 回归问题正在被追踪。今日无新版本发布。

---

## 2. 版本发布与破坏性变更

过去 24 小时内无新版本发布。

**迁移提醒：** 使用 `nvfp4` GGUF 模型的用户请注意回归问题（见第 5 节）。如受影响，在修复版本发布前可降级至 v0.1.919-beta。

---

## 3. 新模型与硬件支持

| 条目 | 说明 | 链接 |
|------|-------------|------|
| **Qwen3 Ascend 图编译解码** | Qwen3-1.7B 新增可选 `generate_tokens` 入口，支持 Ascend NPU 上 frozen W8A16 基座与 FP32 Q/K/V/O LoRA。已配置 28 层、16 query heads。 | [#20357](https://github.com/unslothai/unsloth/pull/20357) |
| **MiniMax-H3-Image GGUF 在 Apple Silicon 上运行** | 问题报告：Images 目录错误地将 MiniMax-H3-Image GGUF 标记为不支持，但实际可在 Apple Silicon 上成功加载并生成。疑似目录元数据问题，非运行时问题。 | [#20307](https://github.com/unslothai/unsloth/issues/20307) |

---

## 4. 性能与优化

| PR | 变更 | 量化效果 |
|----|--------|-------------------|
| [#20340](https://github.com/unslothai/unsloth/pull/20340) | FSDP2：在 float16 autocast 下将 float32 decoder Linear 分片的 all-gather 降为 float16 | Qwen3-1.7B **s/step 降低 23%**，Qwen3-0.6B **降低 12%**（Kaggle 2× T4），逐比特结果不变 |
| [#20345](https://github.com/unslothai/unsloth/pull/20345) | Studio H3 视频：text encoder 在 int8 GEMM race 期间预取至 page cache | L4 上**冷启动时间降低 17.9%**（308s → 约 253s 端到端） |
| [#20348](https://github.com/unslothai/unsloth/pull/20348) | Optimizer state offload：可选零拷贝梯度步，通过 pinned host state 逐 ring 条目只保留最大单个权重分块 | 降低 peak pinned memory |
| [#20346](https://github.com/unslothai/unsloth/pull/20346) | TP/EP MoE：sorted accumulate 实现 per-token expert combine | 恢复 TP=2、EP=2 下 Inkling-2-Mini 2× T4 的逐比特可复现性 |
| [#20355](https://github.com/unslothai/unsloth/pull/20355) | bitsandbytes 替代版 `MatMul4Bit`：在 non-reentrant checkpointing 下从重算权重取 `dX` | 修复梯度正确性问题，与 unsloth-zoo#3028 中 upstream bitsandbytes 修复对齐 |
| [#20347](https://github.com/unslothai/unsloth/pull/20347) | QAT 蒸馏：可选 `candidate_k` — 对每个 token 的 teacher top-K token id 做 KD | 与 unsloth-zoo#3027 配合使用时可实现更聚焦的知识蒸馏 |

---

## 5. 稳定性与回归问题

| 严重性 | 问题 | 说明 | 状态 |
|----------|-------|-------------|------|
| **🔴 高** | [#20277](https://github.com/unslothai/unsloth/issues/20277) | nvfp4 GGUF tensor 加载回归：`blk.0.attn_qkv.weight` 类型为 `nvfp4`，但缺少必需的 `blk.0.attn_qkv.scale`。v0.1.925-beta 引入，v0.1.919-beta 正常。 | Open，尚无 fix PR |
| **🔴 高** | [#20305](https://github.com/unslothai/unsloth/issues/20305) | Context Length Compaction 缺陷：超长消息轮次可能导致整个对话历史丢失。 | Open |
| **🟡 中** | [#20045](https://github.com/unslothai/unsloth/issues/20045) | Studio MLX model picker 加载了本地未量化 FP16 checkpoint，但运行时应用了 4-bit 量化，导致不匹配。 | Closed |
| **🟡 中** | [#19590](https://github.com/unslothai/unsloth/issues/19590) | Offscreen start：桌面端 Studio 窗口启动时出现在屏幕外。 | Closed |
| **🟡 中** | [#20349](https://github.com/unslothai/unsloth/issues/20349) | Studio RAG 将 PowerPoint 图表中的日期索引为序列号而非可读日期。Fix PR [#20350](https://github.com/unslothai/unsloth/pull/20350) 已合并。 | Closed（fix 已合入） |
| **🟢 低** | [#20155](https://github.com/unslothai/unsloth/issues/20155) | 未加载 image model 时，Studio UI 无法触达原生 chat image swap（`UNSLOTH_CHAT_IMAGE_SWAP=1` 被忽略）。 | Open |
| **🟢 低** | [#20307](https://github.com/unslothai/unsloth/issues/20307) | MiniMax-H3-Image GGUF 目录标注错误（见第 3 节）。 | Open |

---

## 6. 应用开发者须知

**训练基础设施：**
- FSDP2 float16 优化（[#20340](https://github.com/unslothai/unsloth/pull/20340)）对在 T4/V100 集群上做全量微调的用户是显著的 step-time 提升。如使用 `UNSLOTH_PARALLEL=tp=2`，请拉取最新版本——运行结果现已具备确定性。
- 零拷贝 optimizer offload（[#20348](https://github.com/unslothai/unsloth/pull/20348)）降低了 pinned host memory 压力。内存受限场景下可通过 `UNSLOTH_OFFLOAD_OPTIMIZER_STATE_ZERO_COPY=1` 启用测试。
- `MatMul4Bit` 梯度修复（[#20355](https://github.com/unslothai/unsloth/pull/20355)）对于未安装 bitsandbytes 而使用 Unsloth 替代方案的用户值得关注——checkpointing 路径上的梯度正确性此前受影响。

**nvfp4 用户 —— 请立即行动：**
如果你在服务 nvfp4 GGUF 模型，当前 stable（v0.1.925-beta）存在破坏性回归。请降级至 v0.1.919-beta 或等待热修复。

**Studio / 应用层：**
- 时区时间戳功能（[#20284](https://github.com/unslothai/unsloth/issues/20284)、[#20352](https://github.com/unslothai/unsloth/pull/20352)）提升了长时对话的可追溯性，对跨越数小时的 agentic 工作流尤为有用。
- 嵌套侧边栏分区功能（[#19481](https://github.com/unslothai/unsloth/pull/19481)、[#20356](https://github.com/unslothai/unsloth/pull/20356)）改善了多项目管理体验，适用于同时运行大量微调或推理任务的用户。
- PowerPoint RAG 日期解析修复（[#20350](https://github.com/unslothai/unsloth/pull/20350)）解决了包含 Excel 来源图表的文档索引错误——这在企业级幻灯片中很常见。

**硬件多元化：**
- Ascend NPU 对 Qwen3 的支持（[#20357](https://github.com/unslothai/unsloth/pull/20357)）表明 Unsloth 持续向 NVIDIA 以外的后端扩展。正在评估 Ascend 硬件用于推理的团队可以开始通过 opt-in 路径测试。

</details>

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*
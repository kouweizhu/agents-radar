# AI 基础设施日报 2026-12-31

> 生成时间: 2026-12-31 02:59 UTC | 覆盖项目: 6 个

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## 横向对比

<think>The user wants me to translate the English technical report into Simplified Chinese. Let me carefully translate this while preserving all formatting, tables, code spans, URLs, version tags, etc. I need to use natural technical Chinese that reads like a Chinese developer newsletter.

Let me go through section by section and translate carefully.

Key things to remember:
- Keep project names, repo slugs, version tags, file paths, API names as-is
- Keep URLs and numbers verbatim
- Keep emoji
- Preserve table structure exactly
- Use natural technical Chinese register

Let me start translating:
</think>


# AI 推理基础设施 — 2026 年度生态报告
**摘要日期：2026-12-31**

---

## 1. 生态概览

2026 年末，AI 推理基础设施栈正在经历一场显著的**分层与专业化转型**。vLLM 和 SGLang 在高性能推理服务层持续激烈竞争，双方均在 KV 卸载和投机解码上大力投入——但路径已出现明显分化（vLLM 的 `OffloadingConnector` 零开销 RFC vs. SGLang 的 `Engine Snapshot and Replay` 路线图）。llama.cpp 仍是边缘、CPU 和特殊硬件（Hexagon NPU、POWER9、XDNA）的首选便携引擎，其编译时灵活性远超基于 Python 封装的 C++ 推理服务引擎。Ollama 正向生产级多用户服务演进，新增 Redis 限流和自适应上下文调整。LiteLLM 稳坐异构 LLM 集群的网关层。Unsloth 则在训练/微调层占据一席之地，并通过创意工作室扩展发出明确信号——模型制作与模型服务市场的边界已不再清晰。本周期的核心主题是**多模态优先的基础设施**：每个项目要么上线了视觉/音频管线、GPU 端预处理，要么实现了 Agent 上下文管理——这反映了当前生产流量已由多模态、多轮对话负载主导的现实。

---

## 2. 活跃度对比

| 项目 | 开放 Issue | 开放 PR | 24h 内发布 | 社区活跃度 |
|---------|------------|----------|----------------|--------------------|
| **vLLM** | ~1,400 | ~650 | 0 | 高 — 6+ 修复 PR，2+ RFC 活跃中 |
| **SGLang** | ~1,200 | ~600 | 0 | 高 — 20+ PR，4 个关键 Bug 开放 |
| **llama.cpp** | ~850 | ~500 | 0 | 中 — 稳定的提交节奏 |
| **Ollama** | ~650 | ~550 | 0 | 中 — UX 打磨周期 |
| **LiteLLM** | ~1,000 | ~500 | 0 | 高 — 20+ PR，总计 500+ 开放项 |
| **Unsloth** | ~138 | ~500 | 2（beta、signed-files）| 对其体量而言高 — v0.1.944-beta 重大发布 |

**解读：** vLLM 和 SGLang 的 Issue 量最高，反映了其大规模生产部署和广泛的硬件支持覆盖。全部六个项目在过去 24 小时内均无发布，可能是假期效应；各项目均有大量活跃的 PR 队列，预计将在 1 月集中释放为正式版本。

---

## 3. 模型支持竞赛

| 模型 / 架构 | vLLM | SGLang | llama.cpp | Ollama | LiteLLM | Unsloth |
|---------------------|------|--------|-----------|--------|---------|---------|
| **Qwen4-35B-A3B (MTP)** | 🟡 有 Bug（DCP+MTP 损坏）| 🟢 全面支持 | 🟡 MTP 在 b13077 前静默丢弃 | — | 🟢 通过 OpenAI 兼容层 | 🟠 ROCm 回归问题 |
| **Granite Docling V2** | — | — | 🟢 Part 1 已合入 | — | — | — |
| **GLM-5.4 NVFP4** | — | 🟠 在 GB300 上 Decode CUDA Graph 导致输出损坏 | — | — | — | — |
| **DeepSeek-V4 / V4-Pro** | 🟢（KV 卸载工作进行中）| 🟢 SWA 重计算带来 10 倍加速 | — | — | — | — |
| **Mistral Large 4** | 🟢 ROCm MLA prefill indexer | — | — | — | — | — |
| **Cohere ASR / MiniCPM-o** | 🟢 Audio embedding 修复 | — | — | — | — | — |
| **Kling（视频生成）** | — | — | — | — | 🟢 网关层支持 | — |
| **LTX-2.5 / HunyuanImage 2.1** | — | — | — | — | — | 🟢 已接入 Creative Studio |
| **HY4 Flash（DFly2 spec.）** | — | — | 🟢 原生 DFly2 草稿生成 | — | — | — |
| **Apple Silicon（MLX）** | — | 🟡 RFC 活跃中 | 🟡 无原生路径 | 🟡 无 MLX 路径 | — | 🟢 Mac 训练优化 |
| **AMD RDNA4（ROCm）** | 🟢 Custom all-reduce | 🟢 DeepSeek-V4-Pro MI355X 路径 | 🟡 680M 上 Vulkan NaN | — | — | 🟠 非有限 logits 崩溃 |

**覆盖广度冠军：** **vLLM** 在服务层模型覆盖上领先，涵盖约 40 种视觉-语言架构的 multimodal 支持，以及最广泛的 CUDA/ROCm 硬件矩阵。

**微调集成冠军：** **Unsloth**，唯一打通了训练和服务全链路的项目——现已延伸至创意生成层。

**异构网关冠军：** **LiteLLM**，在全部六个项目中唯一提供 Copilot 动态发现和 Kling 视频集成的一线支持。

---

## 4. 性能前沿

优化工作集中在四个主要方向：

### KV 缓存架构（vLLM + SGLang）

vLLM 和 SGLang 都在竞相解决**长上下文 Agent 缓存问题**。两者路径有本质差异：

- **vLLM** 走存储路线：统一存储准入策略、零开销的 `OffloadingConnector` 空闲状态、逐块淘汰生命周期控制。这对缓存淘汰/召回频繁的负载（Agent 式、多轮对话）更有利。
- **SGLang** 走计算路线：SWA 重计算配合 `--enable-swa-recompute`，通过重放最近 5,632 个 token 重建被淘汰的滑动窗口 KV，而非重新 Prefill 整个前缀。在 120K token 提示上首 token 耗时改善达 10 倍，是本摘要周期内最强的单项优化。

**对开发者的建议：** 如果运行长上下文 Agent 负载，SGLang 的 SWA 重计算是近期影响力最大的选择。如果运行高缓存命中率的负载且淘汰频繁，密切关注 vLLM 统一存储准入策略的后续进展。

### 投机解码（llama.cpp + SGLang + vLLM）

三个项目正沿不同方向积极推进投机解码：

| 项目 | 方案 | 状态 |
|---------|----------|--------|
| **llama.cpp** | HY4 Flash 原生 Dragonfly2 草稿生成 | 今日合入 |
| **SGLang** | 自适应投机解码 + 双批次重叠（TBO）| 修复 PR 已合入 |
| **vLLM** | FlashInfer + MTP 在 GB10 上非法内存访问；Triton 后端 workaround | 关键 Bug 开放中 |

**对开发者的建议：** llama.cpp 的 DFly2 路径最具创新性；SGLang 的自适应 TBO 最接近生产就绪；vLLM 的 MTP 路径在 Blackwell 上存在正确性回归，阻止了 Blackwell 部署。

### 边缘量化（llama.cpp + Ollama + Unsloth）

llama.cpp 引入了三种新的亚 2.5 bpw MoE 量化类型（PQ2_0M、PQ1_0、PTQ1_G），面向 CPU 受限环境。Ollama 合入了 TurboQuant KV 缓存（Hadamard 旋转压缩）针对 Python 路径。Unsloth 修复了 INT8 + 张量并行 LoRA 的舍入顺序问题。**亚 2 比特 MoE 量化竞赛**已在三个层面同时展开。

### 算子融合（SGLang + llama.cpp）

SGLang 融合了采样惩罚的 CUDA JIT 核函数（frequency/presence），降低了每步解码的开销。llama.cpp 的 SYCL 路径在 Arc Pro B60 上通过子组内 top_k_rows 排序实现了 **13 倍吞吐提升**。算子融合是对缺乏成熟 CUDA 后端的架构（ARC、RDNA4、DSA）提升效率最高杠杆路径。

---

## 5. 层级定位

| 层级 | 主要项目 | 核心差异化 |
|-------|-----------------|-------------------|
| **高性能推理引擎** | vLLM, SGLang | PagedAttention、投机解码、KV 卸载、多模态预处理 |
| **便携 / 边缘运行时** | llama.cpp | 编译时后端选择（CUDA/ROCm/Vulkan/SYCL/Metal/Hexagon/CPU），无 Python 依赖 |
| **本地桌面 / 工作室运行时** | Ollama, Unsloth | 一键部署、创意工具集成、微调 |
| **多模型网关 / 代理** | LiteLLM | 150+ 提供商抽象、费用管理、回退路由、可观测性 |
| **训练 / 微调** | Unsloth | 动态 4 比特量化、FlashAttention-3、GRPO/KTO/ORPO、DPO、多 GPU |
| **Agent 工具 / 评测** | LiteLLM, vLLM | 工具调用、函数 Schema、Claude Code 计费、OpenTelemetry |

**最重要的层级观察：** "推理引擎"与"网关"之间的边界正在模糊。vLLM 和 SGLang 都在构建可观测性原语（vLLM 的 OpenTelemetry、SGLang 的 Mooncake 计数器），与 LiteLLM 代理层的遥测形成竞争。同样，Ollama 正在加入 Redis 限流和自适应上下文调整——这些特性过去是 vLLM/SGLang 的专属。这表明各项目都在同时向上（网关特性）和向下（内核级优化）扩展，预示着 2027 年将进入一个**水平整合期**。

---

## 6. 趋势信号

### 1. Blackwell 硬件正在打破既有假设

GB10（DGX Spark）和 GB300（Blackwell）正在暴露各项目中的潜在 Bug：
- vLLM：FlashInfer + MTP 在 SM121 上非法内存访问
- SGLang：GLM-5.4 NVFP4 在 GB300 上 Decode CUDA Graph 损坏
- llama.cpp：RTX 5090 在大 tile f32 coopmat2 上 Vulkan device-lost

**行动建议：** 当前在 Blackwell 硬件上部署时，请对照各项目的特定硬件兼容性矩阵进行验证。保守部署应在 1 月补丁周期落地前，禁用 CUDA Graph 和投机解码。

### 2. KV 卸载已升级为一级特性，而非事后补救

vLLM 的统一存储准入 RFC 和 SGLang 的 SWA 重计算代表了两种有效但互不兼容的长上下文缓存管理设计哲学。这场架构辩论的结果将决定未来 2–3 年推理基础设施的形态。两种方案很可能会长期共存：计算优先（SGLang）适合延迟敏感的 Agent 应用，存储优先（vLLM）适合吞吐优先的批处理负载。

### 3. AMD ROCm 在 MI300X 和 MI355X 上接近生产就绪

vLLM 和 SGLang 均拥有活跃且持续改善的 ROCm 路径。在 MI300X 上最成熟的负载包括 vLLM 中 Mistral Large 4 的 prefill indexer，以及 SGLang 中 DeepSeek-V4-Pro 的优化路径。RDNA4（gfx1200/gfx1201）仍在成熟中——vLLM 通过 PCIe P2P 的 custom all-reduce 前景看好，但属于近期新增特性。

**重点关注：** vLLM、SGLang、llama.cpp 三方对 RDNA4 的支持进展将是 2027 年值得追踪的重要里程碑。

### 4. 多模态已是基础设施标配，而非差异化卖点

本摘要覆盖的每个项目现在都有可观的多模态投入：vLLM 的 GPU 端图像归一化、SGLang 的多模型 multimodal 加载、llama.cpp 的 Granite Docling V2、Ollama 的视觉模型修复、Unsloth 的 Creative Studio。差异化维度已从"项目是否支持视觉/音频"转移到"预处理在哪里运行（GPU vs. CPU）"以及"跨模态的上下文窗口如何管理"。

### 5. Agent 缓存调度是下一个主战场

SGLang 的 Agentic Cache Scheduling 路线图和 vLLM 的存储准入 RFC 都瞄准了同一问题：KV 缓存淘汰模式不可预测的多轮对话场景。这正是当前每一个生产级 Agent 应用的负载画像。谁能优雅地解决这个问题，谁就将拿下最高价值的部署场景。

### 6. 微调正在向推理运行时迁移

Unsloth 拓展至 Creative Studio、Ollama 的 `/save` 模型持久化、SGLang 的引擎快照/回放，共同释放了一个信号："我训练了这个"和"我在运行这个"之间的边界正在消解。构建 Agent 系统的开发者应当为这样一个世界做好准备：模型权重在生产环境中常规性地被修改（通过 LoRA、工具调用接地或上下文注入），而非作为静态产物存在。

---

**面向决策者的结论：** 推理基础设施生态健康且竞争激烈，但 Blackwell 硬件的不成熟和 ROCm 缺口对当前部署构成真实的产线风险。对于全新的绿地项目，SGLang 在长上下文多模态服务上提供最强的单一工具性能表现；vLLM 提供最广泛的硬件支持和最清晰的规模化 KV 卸载路径；LiteLLM 仍是多提供商网关整合的正确选择；llama.cpp 是 CPU/边缘/离线场景的唯一可行选项；Unsloth 是使用 HuggingFace 原生训练流程的团队最快的微调路径。

---

## 各项目详细报告

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

<think>The user wants me to translate the vLLM GitHub daily digest from English to Simplified Chinese. Let me go through the content carefully and translate it while maintaining the structure and technical accuracy.

Key points:
1. Preserve all markdown structure (headings, tables, lists, etc.)
2. Keep URLs, issue numbers, technical terms as-is
3. Use natural technical Chinese
4. Don't translate project names, slugs, etc.
5. Output only the translation, no preamble

Let me translate section by section:

Title: "vLLM Digest — 2026-12-31" → "vLLM 日报 — 2026-12-31"

Section 1: Today's Highlights
- "The vLLM project is actively advancing..." 
- GPU端多模态预处理 → GPU端多模态预处理
- KV cache offloading infrastructure → KV缓存卸载基础设施
- RFC → 保持RFC（设计文档请求）
- multimodal → 多模态
- agentic workloads → 智能体工作负载
- speculative decoding → 投机解码

Section 2: Releases & Breaking Changes
- "No new releases in the last 24 hours." → "过去24小时内无新版本发布。"

Section 3: New Model & Hardware Support
- Table with various items
- Need to translate descriptions while keeping the item names
- "Bugfix" → "缺陷修复"
- "enables" → "支持/启用"

Section 4: Performance & Optimization
- "Zero Overhead" → "零开销"
- "RFC tracks effort" → "RFC跟踪相关工作"
- "Unified admission policy" → "统一准入策略"


- "multimodal" → "多模态"
- "prefill indexer" → "预填充索引器"
- "targets" → "面向"
- "Extensible KV (VMM)" → "可扩展KV缓存（VMM）"
- "Observability" → "可观测性"
- "Prometheus counters" → "Prometheus指标"
- "offloading debugging" → "卸载调试"

Section 5: Stability & Regressions
- "Stability" → "稳定性"
- "Regressions" → "回归问题"
- "Summary" → "摘要"
- "Status" → "状态"
- "Open" → "开放/待处理"
- Severity indicators and descriptions need careful translation to convey urgency and technical context appropriately.

Section 6: What This Means for Application Developers
- "What This Means for Application Developers" → "对应用开发者的影响"
- Translate the numbered points about performance improvements, chat/agentic app benefits, and other technical details while preserving the original structure and maintaining clarity for Chinese-speaking developers.
- Preserve code/URL references and API/config identifiers as-is (e.g., `--otlp-traces-endpoint`, `--kv-cache-dtype-skip-layers`, `--kv-cache-dtype`)
- Maintain technical accuracy for terms like "LoRA", "MoE", "specular decoding", "FP8 KV decode", "Mi300X", and other model/component names
- Keep all markdown formatting intact including tables with alignment, blockquotes, lists, and horizontal rules

Now I'll proceed with translating the full content section by section.
</think>


## vLLM 日报 — 2026-12-31

---

### 1. 今日要点

vLLM 项目正在积极推进 **GPU 端多模态预处理** 和 **KV 缓存卸载基础设施** 的建设。热度最高的 RFC（第 72871 号议题）致力于通过融合 GPU 内核将图像归一化操作前移至视觉塔（vision tower）执行，而卸载方向的工作（第 77160、76227、61886 号议题）则聚焦于零开销空闲连接器以及智能体场景的统一存储准入策略。在稳定性方面，FlashInfer + MTP 投机解码在 DGX Spark（第 37754 号议题）和 Qwen3.6-35B-A3B 结构化输出回归（第 72719 号议题）两个问题正在积极排查中。

---

### 2. 版本发布与破坏性变更

过去 24 小时内无新版本发布。暂无破坏性变更公告。

---

### 3. 新模型与硬件支持

| 项目 | 描述 | 链接 |
|------|-------------|------|
| **Cohere ASR（音频）** | 缺陷修复：在分割批次进行编码器下采样时，确保 ASR 片段的末尾帧不被丢弃。 | [#79219](https://github.com/vllm-project/vllm/pull/79219) |
| **MiniCPM-o（音频）** | 缺陷修复：由于注意力掩码步长计算错误，批量填充导致音频嵌入值发生偏移，现已修正。 | [#79220](https://github.com/vllm-project/vllm/pull/79220) |
| **Moondream3** | 缺陷修复：在检查点重新加载时恢复文本和视觉配置（与 transformers 兼容）。 | [#78877](https://github.com/vllm-project/vllm/pull/78877) |
| **AMD RDNA4（ROCm）** | 第 61848 号 PR：在 gfx1200/gfx1201（例如 Radeon AI PRO R9700）上通过 PCIe 点对点启用自定义全归约，替代张量并行组中的 RCCL。 | [#61848](https://github.com/vllm-project/vllm/pull/61848) |
| **FlashInfer 0.7.8.post1** | 依赖升级；要求 `nvidia-cudnn-frontend ≥ 1.34.0`。 | [#78717](https://github.com/vllm-project/vllm/pull/78717) |

---

### 4. 性能与优化

| 类别 | 项目 | 详情 | 链接 |
|----------|------|---------|------|
| **KV 卸载（零开销）** | RFC 跟踪相关工作，目标是将 `OffloadingConnector` 的空闲开销降至可忽略水平。 | 56 条评论；目标：缓存永远未命中时无明显吞吐量影响。 | [#77160](https://github.com/vllm-project/vllm/issues/77160) |
| **KV 卸载（存储准入）** | 面向智能体/多轮场景的统一准入策略；在 CPU 资源扩大 4 倍的条件下回放 Mooncake 240 秒跟踪，验证了前缀命中敏感度。 | 对长时间运行的聊天智能体意义重大。 | [#76227](https://github.com/vllm-project/vllm/issues/76227) |
| **多模态（GPU 归一化）** | `mm_device_do_normalize` 将 uint8 像素缩放+归一化从 API 服务器 CPU 移至 GPU 视觉塔，通过融合内核执行。约 40 种架构受影响；默认开启。 | 评论最多的议题（58 条）。 | [#72871](https://github.com/vllm-project/vllm/issues/72871) |
| **ROCm MLA 预填充** | Mistral Large 4 预填充索引器基于 ShardQ 分片令牌切片在 gfx942 上评测。 | 面向 MI300X FP8 KV 路径。 | [#76636](https://github.com/vllm-project/vllm/pull/76636) |
| **可扩展 KV（VMM）** | 树外平台（如昇腾）现在可以提供 VMM 驱动来实现可扩展 KV 缓存的容量规划与映射生命周期管理。 | 支持自定义加速器集成。 | [#78634](https://github.com/vllm-project/vllm/pull/78634) |
| **Mooncake 可观测性** | EC 调度路径新增 Prometheus 计数器，用于追踪 Store 查询命中与失败（`EmbeddingStoreOperationError`、`OSError`）。 | 提升卸载调试能力。 | [#79091](https://github.com/vllm-project/vllm/pull/79091) |

---

### 5. 稳定性与回归问题

| 严重程度 | 问题 | 摘要 | 状态 | 链接 |
|----------|-------|---------|--------|------|
| 🔴 **高** | FlashInfer + MTP 崩溃 | FlashInfer 后端配合 MTP 投机解码（`num_speculative_tokens=2`）在 NVIDIA GB10（SM121/DGX Spark）GQA 配比为 16 时触发非法内存访问。Triton 后端正常。 | 待解决；暂无修复 PR。 | [#37754](https://github.com/vllm-project/vllm/issues/37754) |
| 🔴 **高** | Qwen3.6-35B 结构化输出异常 | DCP=2 配合 MTP 投机解码时产生 NaN logits；结构化输出请求因"语法拒绝令牌 [0]"失败（HTTP 500）。 | 待解决；正在积极排查（21 条评论）。 | [#72719](https://github.com/vllm-project/vllm/issues/72719) |
| 🟠 **中** | ROCm FP8 KV 解码性能劣化 | MI300X 上使用 `--kv-cache-dtype fp8 --kv-cache-dtype-skip-layers 0` 时解码速度降低约 14 倍；自定义分页注意力因步长填充块被禁用。 | 待解决；ROCm 回归。 | [#70172](https://github.com/vllm-project/vllm/issues/70172) |
| 🟠 **中** | Pooling 吞吐量下降 | H100 上 torch 2.11 起 pooling 工作负载吞吐量下降约 18%（v0.20.0+）。 | 待解决；二分定位至 torch 版本。 | [#52630](https://github.com/vllm-project/vllm/issues/52630) |
| 🟠 **中** | DCP + Ngram 投机解码 | TRITON_MLA 配合 DCP=2 和 ngram 投机解码产生错误的重复草稿令牌；CUDA graphs 在启动时失败。 | 待解决；报告者确认问题存在于 46d586a3f 及 nightly 版本。 | [#73922](https://github.com/vllm-project/vllm/issues/73922) |
| 🟠 **中** | 混合 Mamba 前缀缓存 | 默认前缀缓存保留策略在混合 Mamba 模型上导致 KV 缓存填满并引发抢占（自第 67053 号 PR 起）。 | 待解决。 | [#74863](https://github.com/vllm-project/vllm/issues/74863) |
| 🟡 **低** | 分片加载器截断超限张量 | 分片权重加载器静默截断超大张量（不像张量不足情况会发出警告）。 | 待解决。 | [#74846](https://github.com/vllm-project/vllm/issues/74846) |

**已修复或已就绪的 PR：**
- [#70715](https://github.com/vllm-project/vllm/pull/70715) — ExampleConnector：不再上报负的匹配令牌数。
- [#75396](https://github.com/vllm-project/vllm/pull/75396) — 仅在缓存哈希完全淘汰时才发出 `BlockRemoved` 事件。
- [#59330](https://github.com/vllm-project/vllm/pull/59330) — 预填充/解码切换时保留滑动窗口（NIXL/Mooncake）。
- [#79217](https://github.com/vllm-project/vllm/pull/79217) — 刷新操作淘汰所有密钥时释放保留租约。

---

### 6. 对应用开发者的影响

1. **多模态延迟将改善** — 随着 `mm_device_do_normalize` 的推广，图像预处理从 CPU 移至 GPU 视觉塔，约 40 种视觉语言架构的端到端延迟将有所降低。

2. **长上下文聊天/智能体应用受益** — KV 卸载工作持续推进中。统一存储准入 RFC（第 76227 号议题）直接面向多轮对话场景，运行长时间对话智能体的开发者应密切关注该 RFC 的进展。

3. **目前在 DGX Spark（GB10/SM121）上避免使用 FlashInfer + MTP** — 如需在该硬件上进行投机解码，暂时使用 Triton 注意力后端作为变通方案。

4. **Qwen3.6-35B-A3B 结构化输出问题** — 使用解码上下文并行（DCP=2）配合 MTP 投机解码的场景目前存在故障；请在修复发布前禁用投机解码或避免该配置组合。

5. **Rust 前端用户现已可启用 OpenTelemetry 追踪** — 第 78642 号 PR 完成了导出器的初始化，弥补了 Rust 前端此前缺失追踪能力的问题。

6. **非门控 MoE 的 LoRA 用户**（如 Nemotron-H）在合并第 76064 号 PR 后应验证 LoRA 权重更新是否正确，该 PR 修复了 3D 到 2D 转换中的静默半更新缺陷。

7. **ROCm 用户**应关注 MI300X 上 FP8 KV 解码回归问题（第 70172 号议题），如果使用了 `--kv-cache-dtype-skip-layers`，请考虑暂时禁用该参数作为临时缓解方案。

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

<think>The user wants me to translate a technical report about SGLang into Simplified Chinese. Let me translate this carefully, maintaining all the formatting, tables, and technical content while converting it to natural Chinese technical writing.

Let me go through the document section by section.
</think>




# SGLang 摘要 — 2026-12-31

## 1. 今日要闻

该项目在年末之际处于高强度的优化迭代阶段，多项具体的性能提升已落地，同时在 Blackwell 硬件上有若干正确性 bug 需关注。最关键的是：GLM-5.4 NVFP4 在 GB300 上进行 decode CUDA graph 时，输出在 ~4K token 之后会出现乱码（临时解法：禁用 decode CUDA graph）。功能方面，一份 RFC 提议将 KV cache 事件 schema 与 vLLM 对齐，这将有利于共享基础设施。SGLang 的 Rust 处理器（`rust/sglang-processor`）继续推进 Wave 1 统一计划，将 chat 渲染和 tokenization 合并到 Python、`sglang-server` 和 `sgl-router` 中。

---

## 2. 发布与破坏性变更

**过去 24 小时内无新版本发布。**

现有变更相关的迁移说明：
- **`--enable-dp-attention`** 在 SGLang 1.0 中已移除。该 flag 现仅用于在用户尝试使用时给出友好提示，引导其改用 `--attn-dp-size`。但文档 `docs/docs/advanced_features/server_arguments.mdx` 并未同步更新，13 行 **Options** 列中的可接受值比实际 CLI 代码所支持的更少。([#63379](https://github.com/sgl-project/sglang/issues/63379), [#63235](https://github.com/sgl-project/sglang/issues/63235))

---

## 3. 新模型与硬件支持

| 项目 | 详情 | 参考 |
|---|---|---|
| **Apple Silicon** | RFC 阶段：推进 Torch 托管的 SRT 路径，导出包含整个模型的 MLX 区域；实现 PR 为 [#36164](https://github.com/sgl-project/sglang/pull/36164) | [#32321](https://github.com/sgl-project/sglang/issues/32321) |
| **NPU — 昇腾 910C** | 针对 pi0.5 VLA 推理的融合注意力算子调研（DSpark SWA ring 路径） | [#47834](https://github.com/sgl-project/sglang/issues/47834) |
| **Intel XPU — GGUF** | 跟踪为 Intel GPU 添加 GGUF 量化支持；目标模型：Qwen3.6-27B、Qwen3.8-27B、Qwen3.6-35B-A3B、Gemma4 | [#52458](https://github.com/sgl-project/sglang/issues/52458) |
| **MLU（寒武纪 DSA）** | 为 DeepSeek-V3.2 和 GLM-5.2 在 MLU 硬件上启用投机解码，搭配 DeepSeek Sparse Attention | [#62045](https://github.com/sgl-project/sglang/pull/62045) |
| **SM120（Blackwell）** | 为 MAGI-2 Base diffusion 新增 persistent 3D-TMA BF16 GEMM + SwiGLU7 kernel；bf16x3 projection tile 调优已落地 | [#60848](https://github.com/sgl-project/sglang/pull/60848), [#53261](https://github.com/sgl-project/sglang/pull/53261) |

---

## 4. 性能与优化

| 类别 | 变更 | 影响 | 参考 |
|---|---|---|---|
| **MoE（H100 HBM3）** | Triton down-projection tile 从 32 列调优至 64 列（E=512, N=80 配置） | **fused-expert 延迟中位数降低约 10%** | [#63418](https://github.com/sgl-project/sglang/pull/63418) |
| **DeepSeek-V4 SWA** | 新增 `--enable-swa-recompute`：通过重放最近 5,632 个 token 来重建被驱逐的滑动窗口 KV，而非重新 prefill 完整前缀 | **120K token 提示词：首个 token 时间从 2.21 s 降至 0.21 s（10 倍）** | [#43009](https://github.com/sgl-project/sglang/pull/43009) |
| **量化（Hopper SM90）** | 直接发射 TMA 对齐的列主序 FP32 scale，消除 DeepGEMM 的 layout 转换开销 | 降低 block-FP8 activation 的内存带宽开销 | [#63348](https://github.com/sgl-project/sglang/pull/63348) |
| **DSpark NPU** | 将 fused ring 的 commit-inject layout 合并为单次 Triton launch（替代原来的 11-kernel PyTorch 链） | 减少每请求 SWA ring 路径中的 kernel launch 开销 | [#60196](https://github.com/sgl-project/sglang/pull/60196) |
| **DeepSeek-V4-Pro（MI355X）** | gfx950 attention-block 快速路径 + 针对 DP-attention + EP8 配置调优 wqkv_a / o_proj GEMM | 改善 MI355X 在该配置下的吞吐 | [#60069](https://github.com/sgl-project/sglang/pull/60069) |
| **NPU 投机解码** | 在静态 DSpark target verify graph 中捕获固定 K 的 logprobs（Ascend 平台） | 使 NPU 上的投机接受率计算正确 | [#60528](https://github.com/sgl-project/sglang/pull/60528) |
| **Qwen3 RoPE** | 放宽 prefill QK-norm/RoPE 门控；对负位置进行 clamp 以修复 out-of-distribution 分发失败 | 扩展 Qwen3 prefill 快速路径的有效配置空间 | [#62317](https://github.com/sgl-project/sglang/pull/62317) |
| **Scoring（仅 prefill）** | CPU dummy zeros + 跳过未使用的 input logprob token ID | 减少小模型的 GPU 内存分配和 host 开销 | [#62319](https://github.com/sgl-project/sglang/pull/62319) |
| **Sampling Penalties** | 将 decode 阶段的 sampling penalties（frequency/presence）融合为 CUDA JIT kernel | 启用 penalties 时消除每步 decode 中的非融合 PyTorch 算子 | [#59458](https://github.com/sgl-project/sglang/pull/59458) |
| **自适应投机解码** | 修复两批次重叠（TBO）启用时回退到静态设置的问题；TBO 现可正确与自适应层级组合 | 改善混合负载场景下的投机效率 | [#62662](https://github.com/sgl-project/sglang/pull/62662) |
| **CUDA RoPE** | 在 CUDA RoPE 中正确处理每个 token 的 cache offset（`forward_cuda` 在 kernel 分发前未应用 offset） | 修复拼接 cache 后缩放 rotary 的正确性问题 | [#62429](https://github.com/sgl-project/sglang/pull/62429) |
| **流水线并行（PP）** | 感知负载的 decoder-block 成本表 + 基于模块的成本估算器，实现 PP 均衡分片 | 改善多阶段模型的 PP 分片均衡性 | [#62550](https://github.com/sgl-project/sglang/issues/62550) |

---

## 5. 稳定性与回归

### 🔴 严重（存在临时方案或修复 PR 待合入）

| 严重程度 | 问题 | 临时方案 / 状态 | 参考 |
|---|---|---|---|
| **Decode 输出乱码** | GB300 流水线并行部署 GLM-5.4 NVFP4 时，decode CUDA graph 启用后输出在 ~4K token 之后出现乱码 | 使用 `--disable-decode-cuda-graph` 作为临时方案 | [#61988](https://github.com/sgl-project/sglang/issues/61988) |
| **内存安全** | `IndexerKPool` 双流路径缺少 `record_stream()`——在 `cudaMallocAsync` 场景下导致流序 use-after-free | 待修复，尚无修复 PR | [#63390](https://github.com/sgl-project/sglang/issues/63390) |
| **NCCL 挂起** | `WeightExporter.send_weights_to_remote_instance()` 在循环中途 abort，未向 `load_model_from_remote_instance_by_nccl()` 发送信号，导致 collective 不匹配 | 待修复；PR `#60235` 仅在传输前验证摘要，未处理中途异常 | [#63167](https://github.com/sgl-project/sglang/issues/63167) |

### 🟡 高优先级（正确性 bug，修复 PR 可能存在）

| 问题 | 详情 | 参考 |
|---|---|---|
| **PP + Attention-DP 死锁** | `_pp_finish_shutdown()` 在 `dist.barrier` 处死锁，因为 `_pp_may_launch()` 在暂停的 PP + DP-attention 调度器上短路，绕过了 `shutdown_vote_pending()` | [#63165](https://github.com/sgl-project/sglang/issues/63165) |
| **Gloo collective 死锁** | `agree_on_copy_engine()` 在某个 PP rank 上 `resolve_physical_device_index()` 抛出异常时触发 Gloo 不匹配/死锁 | [#63166](https://github.com/sgl-project/sglang/issues/63166) |
| **FP32LayerNorm 缓存崩溃** | 缓存以 `(data_ptr, _version, device, dtype)` 为 key，在 inference 模式的参数上 `_version` 抛出异常导致崩溃 | 修复 PR： [#63417](https://github.com/sgl-project/sglang/pull/63417) |
| **IQ4_NL 边界检查缺失** | `dequantize_block_iq4_nl` 对有效的 IQ4_NL tensor 缺少元素个数保护（当 `k % 256 != 0` 时） | [#60366](https://github.com/sgl-project/sglang/issues/60366) |
| **Scheduler 崩溃后 exit 0** | Server 以 exit code 0 退出（当作为 PID 1 运行时），scheduler 崩溃无法传播信号） | [#59843](https://github.com/sgl-project/sglang/issues/59843) |
| **Launcher 静默退出** | 本地调度器异常退出时，入口进程 exit 0 或挂起 | 修复 PR： [#63416](https://github.com/sgl-project/sglang/pull/63416) |

### ⚙️ 基础设施

| 问题 | 详情 | 参考 |
|---|---|---|
| **CI 不稳定 / 基础设施故障** | 601 条评论跟踪；报告时 `main` 分支上有 19 个 flaky 测试 + 1 个 broken 测试；CI 主跟踪帖 | [#42752](https://github.com/sgl-project/sglang/issues/42752), [#17050](https://github.com/sgl-project/sglang/issues/17050) |
| **AMD PR 测试失败** | AMD 专用 CI 失败跟踪帖 | [#45847](https://github.com/sgl-project/sglang/issues/45847) |

---

## 6. 对应用开发者的影响

1. **如果你在 GB300 流水线并行上部署 GLM-5.4 NVFP4**：禁用 decode CUDA graph（`--disable-decode-cuda-graph`），直到乱码 bug 被修复。Prefill 不受影响。

2. **如果你在长前缀场景下运行 DeepSeek-V4**：新 flag `--enable-swa-recompute` 能在滑动窗口 KV 被驱逐时，将 120K token 提示词的首 token 延迟从约 2.2 s 降至约 0.2 s。启用前请评估内存压力。

3. **如果你在 Qwen2.5-0.5B、Qwen3 2507 或 Ling-mini-2.0 上使用 tool calling**：`--tool-call-parser` 自动检测会静默失败，tool call 以纯文本形式返回。在 bug（[#48172](https://github.com/sgl-project/sglang/issues/48172)）修复前请显式指定 parser。

4. **如果你在 Hopper 上使用 CUDA graph + 自定义量化**：新的 TMA 对齐 scale 路径（[#63348](https://github.com/sgl-project/sglang/pull/63348)）应自动生效，请在 UE8M0 block-FP8 负载上留意回归。

5. **如果你在 decode 阶段使用 sampling penalties（frequency/presence）**：融合后的 JIT kernel（[#59458](https://github.com/sgl-project/sglang/pull/59458)）应降低每步开销，请在你的 batch size 分布上做 before/after profile。

6. **如果你将 SGLang 作为容器 PID 1 运行**：scheduler 崩溃当前会以 exit 0 退出（[#59843](https://github.com/sgl-project/sglang/issues/59843)），请使用 wrapper init 进程或外部健康检查器来确保可靠重启。

7. **如果你依赖 KV cache 事件给下游消费**：请关注将 SGLang KV cache 事件 schema 与 vLLM 格式对齐的 RFC（[#39991](https://github.com/sgl-project/sglang/issues/39991)）——统一的 schema 将减少共享缓存或分析工具的集成摩擦。

8. **长时间运行的服务器**：Engine Snapshot and Replay 路线图（[#59872](https://github.com/sgl-project/sglang/issues/59872)）旨在实现从挂起/崩溃中事后恢复，无需重新运行完整负载——如果你在运行数小时级别的推理会话，此功能值得关注。

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

<think>The user wants me to translate the entire English technical report into Simplified Chinese. I need to:

1. Translate all headings, body text, and table content
2. Keep all Markdown formatting (tables, lists, bold, etc.)
3. Keep all URLs, code spans, issue/PR numbers, version tags, file paths intact
4. Use natural technical Chinese register
5. Output ONLY the translation, no preamble or explanation

Let me translate section by section:

Title: "llama.cpp Digest — 2026-12-31" → "llama.cpp 每日简报 — 2026-12-31"

Section 1: Today's Highlights
- Granite Docling V2 core support → Granite Docling V2 核心支持
- Dragonfly2 → Dragonfly2（保持英文，这是技术名称）
- speculative drafting → 投机解码
- HY4 Flash → HY4 Flash（保持）
- yield worker →  yield worker（保持）
- Anthropic /v1/messages streaming → Anthropic /v1/messages 流式传输
- PQ2_0M/PQ1_0/PTQ1_G → 保持原样

Section 2: Releases & Breaking Changes - table
Section 3: New Model & Hardware Support - table
Section 4: Performance & Optimization - table
Section 5: Stability & Regressions - table
Section 6: What This Means for Application Developers

Let me translate carefully maintaining the technical accuracy and natural Chinese expression.
</think>


# llama.cpp 每日简报 — 2026-12-31

## 1. 今日要闻

社区今日完成了 Granite Docling V2 的集成工作（b13844），以及针对 HY4 Flash 模型的原生的 Dragonfly2 投机解码草案生成（b13841），显著提升了这些架构的草案生成质量。服务端稳定性修复解决了 Anthropic 流式传输生命周期 bug（b13843）和投机解码 yield worker 唤醒回归问题（b13842）。三个针对 CPU 资源受限场景的新型 MoE 低比特量化类型（PQ2_0M、Q1_0、PTQ1_G）已合入。

---

## 2. 重大更新与破坏性变更

| Commit | 描述 | 备注 |
|--------|------|------|
| [b13844](https://github.com/ggml-org/llama.cpp/commit/b13844) | Granite Docling V2 核心支持（第一部分） | 多 token 多模态文档解析 |
| [b13843](https://github.com/ggml-org/llama.cpp/commit/b13843) | Server：修复 Anthropic /v1/messages 流式传输中 content block 生命周期问题 | 修复流式传输时的静默数据丢失 |
| [b13840](https://github.com/ggml-org/llama.cpp/commit/b13840) | Jinja：处理 indent 过滤器中的负宽度 | `indent()` 过滤器 bug 修复 |
| [b13833](https://github.com/ggml-org/llama.cpp/commit/b13833) | SYCL：合并 fp32 与 fp16 代码路径 | 统一包体，减少二进制体积 |

**今日未检测到 API 破坏性变更。**

---

## 3. 新模型与硬件支持

| 类别 | 项目 | 详情 |
|------|------|------|
| **新模型** | Granite Docling V2 | 500M coarse/fine 支持；文档解析多模态 token |
| **新模型** | Qwen4-35B-A3B | 多 token 预测（MTP）drafter 现已正确识别（需要 build ≥ b13077） |
| **量化** | PQ2_0M（type 144） | 2.25 bpw，组大小 128，per-block 最小偏移量 — 适用于 CPU 上的小型 MoE |
| **量化** | PQ1_0（type 145） | 1.25 bpw，二值符号 per 权重 — 超低比特 CPU 目标 |
| **量化** | PTQ1_G（type 146） | 三元量化，针对小型 MoE 优化 |
| **后端** | Intel Xe2 | Vulkan 矩阵向量运算优化已合入；修复了溢出问题并提升性能 |
| **后端** | Volta（sm_70） | CUDA `kv_rows` Flash Attention 支持已添加（[PR #33803](https://github.com/ggml-org/llama.cpp/pull/33803)） |

---

## 4. 性能与优化

| 领域 | 变更 | 影响 |
|------|------|------|
| **投机解码** | HY4 Flash 原生 DFly2 草案生成（b13841） | 使用目标模型的归一化状态 + 稀疏 MLA 行每块草案生成 5 个 token |
| **投机解码** | Yield worker 唤醒优化（b13842） | 消除投机轮次中冗余的线程唤醒 |
| **SYCL** | 子组排序 top_k_rows（[PR #35256](https://github.com/ggml-org/llama.cpp/pull/35256)） | Arc Pro B60 上 decode 速度提升 **13 倍**；Qwen4-35B-A3B @ 4096 深度提升 +8.0%，@ 32768 提升 +5.9% |
| **SYCL** | 多 GPU fattn-onednn 主机等待移除（[PR #36111](https://github.com/ggml-org/llama.cpp/pull/36111)） | 解锁 tensor-parallel 调度；减少 GPU 串行化等待 |
| **CUDA** | MoE 加权归约向量化（[PR #36363](https://github.com/ggml-org/llama.cpp/pull/36363)） | 16 字节 `int4` 加载/存储；自适应块大小调整 |
| **Vulkan** | Intel Xe2 矩阵向量运算优化（[PR #35859](https://github.com/ggml-org/llama.cpp/pull/35859)） | 修复着色器溢出；n=1 至 n≤8 场景性能提升 |
| **CUDA** | Volta Flash Attention（[PR #33803](https://github.com/ggml-org/llama.cpp/pull/33803)） | V100（sm_70）上启用 `kv_rows` FA |
| **CPU/ARM** | tinyBLAS Arm SVE 上的 F16×F32（[PR #33613](https://github.com/ggml-org/llama.cpp/pull/33613)） | 基于 tile 的点积复用权重/激活加载 |
| **mtmd/yasa2** | YASA2 中直接深度可分离卷积（[PR #36261](https://github.com/ggml-org/llama.cpp/pull/36261)） | 消除 IM2COL 临时缓冲区；编码速度更快 |
| **SYCL** | `GGML_SYCL_DYNAMIC_PRECISION=F16` GEMM 路由（[PR #35498](https://github.com/ggml-org/llama.cpp/pull/35498)） | 在 oneDNN 路径中转换 src1 为 F16；与 `OPT_BY_F16=1` 行为对齐 |

---

## 5. 稳定性与回归问题

| 严重程度 | 问题 | 状态 | 解决方案/修复 |
|----------|------|------|---------------|
| **高** | Vulkan：Radeon 680M 上随机全 NaN logits（[#31509](https://github.com/ggml-org/llama.cpp/issues/31509)） | OPEN | 禁用整数点积运算 |
| **高** | Vulkan：RTX 5090 使用 f32 累加器时设备丢失（[#35145](https://github.com/ggml-org/llama.cpp/issues/35145)） | OPEN | 规避 — 避免大 tile f32 coopmat2 |
| **高** | Qwen4 MTP drafter 在 build < b13077 时被静默丢弃（[#34117](https://github.com/ggml-org/llama.cpp/issues/34117)） | OPEN | 升级到 b13077+；低版本无任何警告 |
| **中** | V100 hybrid GDN 模型 prefill 回归（[#32810](https://github.com/ggml-org/llama.cpp/issues/32810)） | OPEN | 自 v1.0 vs v0.4.1 的回归；Volta FA 配置问题 |
| **中** | Hybrid/循环模型上上下文检查点失效（[#24055](https://github.com/ggml-org/llama.cpp/issues/24055)） | OPEN | 28 条评论，持续存在的问题 |
| **中** | Qwen4-35B-A3B greedy 输出取决于 prompt 批拆分（[#33751](https://github.com/ggml-org/llama.cpp/issues/33751)） | OPEN | 影响 /v1/chat/completions 与 /completion |
| **中** | Intel Arrow Lake-P 上 16k prompt 导致 Vulkan GPU 挂起（[#36246](https://github.com/ggml-org/llama.cpp/issues/36246)） | OPEN | 使用 llama-bench 可复现 |
| **中** | CUDA pool2d_nchw 在 padding > kernel 时越界（[#35313](https://github.com/ggml-org/llama.cpp/issues/35313)） | OPEN | 存在缓冲区溢出风险 |
| **低** | Hexagon NPU：Galaxy S26 Ultra / OnePlus 11 上 Qwen2-VL 7B 损坏（[#36211](https://github.com/ggml-org/llama.cpp/issues/36211)） | OPEN | 影响 v81 和 v73 Hexagon 版本 |
| **低** | HIP：被 mask 的 V 行负值导致 flash attention 输出差异（[#34796](https://github.com/ggml-org/llama.cpp/issues/34796)） | OPEN | 在 gfx1103 上，0 × 负 V = −0 |
| **低** | POWER9 VSX `iq1_s` 量化错误（[#36207](https://github.com/ggml-org/llama.cpp/issues/36207)） | OPEN | 影响 ppc64le 上的 CPU 后端 |

**今日关闭/已解决：**
- SYCL bf16 m=1,k=1 对齐修复（[PR #36010](https://github.com/ggml-org/llama.cpp/pull/36010)）— 原 [#36008](https://github.com/ggml-org/llama.cpp/issues/36008)
- Jinja `replace(old, new, 0)` 无界替换（[#33300](https://github.com/ggml-org/llama.cpp/issues/33300)）— 标记为已关闭
- Server 请求调度负载不足（[#34906](https://github.com/ggml-org/llama.cpp/issues/34906)）— 标记为已关闭

---

## 6. 对应用开发者的意义

1. **面向 AMD Vulkan 的部署**应在 RDNA3/RDNA3.5 硬件上进行充分测试；Radeon 680M NaN 问题和 RTX 5090 设备丢失回归仍未修复。如果稳定性至关重要，考虑切换到 CUDA 或 HIP 后端。

2. **投机解码正在快速成熟** — DFly2 HY4 Flash 草案生成和 yield-worker 改进使投机解码更加高效、资源浪费更少。考虑在 build ≥ b13077 上对 Qwen4 模型启用 `--spec-type draft-mtp`，以获得约 56% 的 decode 速度提升。

3. **Intel GPU 上的 SYCL 用户**应能从 Xe2 矩阵向量运算优化和多 GPU 调度修复中获得显著收益。如果运行多 GPU tensor-parallel，这消除了一个串行化瓶颈。

4. **CPU 仅限的 MoE 部署**新增三个量化选项（PQ2_0M、Q1_0、PTQ1_G），目标为 <2.5 bpw — 这对在内存受限环境中部署小型专家模型非常有用。

5. **使用 Anthropic /v1/messages 流式传输的 Server 运营商**应升级以获取 content block 生命周期修复（b13843），该修复纠正了流式传输期间的静默数据丢失。

6. **使用上下文检查点的用户**应注意 hybrid/循环模型的检查点失效问题（#24055）— 这些架构的检查点恢复可能无法可靠工作。

7. **Intel Arrow Lake-P 上的长上下文 Vulkan** 在 16k prompt 时不稳定；在 GPU 挂起问题解决之前，可考虑减少 prompt 长度或使用 CPU 后端作为备选方案。

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

<think>The user wants me to translate a technical report/digest from English to Simplified Chinese. I need to:

1. Translate the content accurately into Simplified Chinese
2. Preserve all Markdown structure (headings, tables, lists, etc.)
3. Keep URLs, link references, code spans, numbers, dates as-is
4. Keep project names, repository slugs, version tags, file paths, API/config identifiers in original form
5. Use natural technical Chinese register
6. Output ONLY the translation, no preamble or explanation

Let me translate section by section:

Title: "Ollama Digest — 2026-12-31"
- Keep the title as-is essentially, just translate "Digest"

Section 1: Today's Highlights
- Translate naturally, maintain the meaning

Section 2: Releases & Breaking Changes
- Translate technical terms appropriately

Section 3: New Model & Hardware Support
- Table translation

Section 4: Performance & Optimization
- Table translation

Section 5: Stability & Regressions
- Table translation

Section 6: What This Means for Application Developers
- Translate the 6 points

Let me start translating:

---

# Ollama 技术简报 — 2026-12-31

## 1. 今日要闻

2026 年最后一天，Ollama 在用户体验和正确性方面有不少改进。两个 PR 直接提升了模型加载的稳定性：修复了父模型本地缺失时 `/save` 失败的问题（[#21139](https://github.com/ollama/ollama/pull/21139)），以及一个内存自适应的上下文选择器，能根据可用显存动态选择最大的上下文大小，而非硬编码的等级（[#20883](https://github.com/ollama/ollama/pull/20883)）。在 UI 层面，面向阿拉伯语、希伯来语等 RTL 语言的原生渲染支持正在 review 中（[#21102](https://github.com/ollama/ollama/pull/21102)），Windows 更新进度对话框也已合并（[#21142](https://github.com/ollama/ollama/pull/21142)）。此外，修复了 Anthropic SDK 浏览器客户端的 CORS 预检请求回归问题（[#21143](https://github.com/ollama/ollama/pull/21143)）。

## 2. 版本与破坏性变更

- 过去 24 小时内**无新版本发布**。当前最新稳定版仍为 0.40.26；但该版本在多 GPU 配置下引入了 **CUDA OOM 回归问题**（见第 5 节）。
- **CORS 允许列表更新**：PR [#21143](https://github.com/ollama/ollama/pull/21143) 将 Anthropic SDK headers 添加到 CORS 预检允许列表。使用浏览器端 Anthropic SDK 的应用此前在 `/v1/messages` 的 `OPTIONS` 预检请求中失败，现已修复。

## 3. 新模型与硬件支持

| 领域 | 详情 | 链接 |
|------|---------|-------|
| **多文件 GGUF 导入** | 长期未解决的功能请求（#5245，174 👍），支持导入分割的 GGUF 文件。目前尚未有 PR。 | [#5245](https://github.com/ollama/ollama/issues/5245) |
| **KZ22 (.kz) 检查点导入** | 导入 Kestrel KZ22 检查点到现有 GGUF 的功能请求。 | [#20776](https://github.com/ollama/ollama/issues/20776) |
| **Intel Arc 130V (Lunar Lake iGPU) + Vulkan** | Bug：Gemma 4 12B 自 0.40.x 起崩溃，错误为 `ggml_vulkan: device lost`（0.34.4 可正常运行）。 | [#19158](https://github.com/ollama/ollama/issues/19158) |
| **MLX (macOS)** | Flux2-Klein 4B 在 macOS MLX 运行时加载失败（动态库初始化错误）。 | [#16876](https://github.com/ollama/ollama/issues/16876) |

暂无新模型架构或量化格式更新。

## 4. 性能与优化

| PR | 描述 | 状态 |
|----|-------------|--------|
| [#20883](https://github.com/ollama/ollama/pull/20883) | **自适应上下文大小**：新增 `--fit` 参数让 `llama.cpp` 自动选择能放入空闲内存的最大上下文大小，`--fit-ctx` 则设置下限（无工具调用时 4k，含工具时 16k）。替代了原来按显存档位分配（4k/32k/256k）的方式，后者常导致内存浪费或模型被逐出。 | Open |
| [#15090](https://github.com/ollama/ollama/pull/15090) + [#15125](https://github.com/ollama/ollama/pull/15125) | **TurboQuant KV 缓存**集成到新引擎路径。支持 `OLLAMA_KV_CACHE_TYPE=tq3` 和 `tq4`（Hadamard 旋转压缩，来自 Google TurboQuant 论文 arXiv:2504.19874，ICLR 2026）。 | 已合并 |
| [#14804](https://github.com/ollama/ollama/pull/14804) | **Gemma 3 共享嵌入修复**：在统一内存架构上绕过共享嵌入的 CPU 回退，避免不必要的 CPU↔GPU 数据传输。 | 已合并 |

**已知性能回退**：Issue [#21108](https://github.com/ollama/ollama/issues/21108) 报告 0.40.26 中含 DFlash 草稿的大上下文模型有 46/53 层被溢出到 CPU（约 5 倍减速），而视觉投影器仍在 GPU 上。

## 5. 稳定性与回归问题

| 严重程度 | 问题 | 详情 | 修复 PR |
|----------|-------|---------|--------|
| 🔴 **严重** | **#21117** — 0.40.26 CUDA OOM 回归 | GLM 5.3 Flash 在双 RTX 6000 PRO 上报 OOM。相同负载在 0.40.25 上正常。堆栈指向 `ggml-cuda.cu:115`。 | 暂无 |
| 🔴 **严重** | **#20671** — 未加引号的自动启动路径（CWE-428） | Windows 登录项缺少引号，带空格的路径会触发"您想如何打开此文件？"对话框。 | 暂无 |
| 🟠 **高** | **#21108** — DFlash 草稿在 0.40.26 中溢出到 CPU | 大上下文模型（num_ctx 1,006,592）回退到约 5 倍推理减速。 | 暂无 |
| 🟠 **高** | **#5245** — 不支持多文件 GGUF 导入 | 分割模型文件用户受阻（174 👍，116 条评论）。 | 暂无 |
| 🟠 **高** | **#21122** — 截断的工具调用返回 HTTP 500 而非 `finish_reason: "length"` | PR [#21124](https://github.com/ollama/ollama/pull/21124) 修复 OpenAI 端点；原生 API 修复待定。 | [#21124](https://github.com/ollama/ollama/pull/21124) |
| 🟡 **中** | **#17735** — `/save` 对 nemotron MoE 架构报"拉取模型清单：文件不存在" | 修复 PR [#21139](https://github.com/ollama/ollama/pull/21139) 已打开。 | [#21139](https://github.com/ollama/ollama/pull/21139) |
| 🟡 **中** | **#21071** — Gemma 4 工具调用中以 `f`、`t`、`n` 开头的 value 失败 | `repairGemma4RawTerminalStringValue` 跳过特定前缀，导致工具参数格式错误。 | 暂无 |
| 🟡 **中** | **#15925** — safetensor 导入时无量化格式校验 | 无效的量化字符串静默占用磁盘/内存后才失败。 | 暂无 |
| 🟢 **低** | **#16785** — `ollama run xx > file` 将终端转义序列写入文件 | 应在 stdout 非 TTY 时报错。 | 暂无 |
| 🟢 **低** | **#16068** — Z-Image 扩散模型的 `--negative` 提示词被静默丢弃 | 接受参数但从未传递给运行器。 | 暂无 |

**近期合并的修复**：
- [#21139](/ollama/ollama/pull/21139) — `/save` 现在在本地父模型查找返回 404 时从运行中的模型保存，保留对话上下文。
- [#21143](/ollama/ollama/pull/21143) — Anthropic SDK CORS 预检修复。
- [#21102](/ollama/ollama/pull/21102) — RTL 聊天消息和 Markdown 现可正确渲染。

## 6. 对应用开发者的建议

1. **警惕 CUDA 回归问题**：在多 GPU CUDA 配置上运行 0.40.26 且使用大模型时，可能遇到 OOM 崩溃。建议回退到 0.40.25，直到修复发布。请关注 [#21117](https://github.com/ollama/ollama/issues/21117)。

2. **使用 Anthropic 的浏览器代理**：若应用从浏览器跨域请求 Ollama 的 `/v1/messages` 端点，此前预检请求会失败。现已修复，应在下一个补丁版本中包含。

3. **令牌限制下的工具调用**：当前若工具调用被 `max_tokens`/`num_predict` 截断，服务器返回 HTTP 500 而非优雅的 `finish_reason: "length"`。PR [#21124](https://github.com/ollama/ollama/pull/21124) 修复了 OpenAI 兼容端点；原生 API 消费者在修复推送前应添加错误处理。

4. **上下文大小分配更智能**：新的 `--fit` 上下文分配器意味着在高显存（>24 GiB）系统上可能无需手动调优即可运行更高上下文长度。但在显存受限的 GPU 上请监控内存压力。

5. **RTL 语言支持即将到来**：PR [#21102](https://github.com/ollama/ollama/pull/21102) 正在 review 中；若向阿拉伯语、希伯来语或波斯语用户提供 Ollama 聊天 UI，请在合并后测试这些改动。

6. **多文件 GGUF 支持仍未实现**：使用分割文件的量化模型（消费级 GPU 上大模型的常见做法）用户仍需在导入前手动合并文件。这是一个高需求缺口。

---

技术报告已完成翻译。
</think>


# Ollama 技术简报 — 2026-12-31

## 1. 今日要闻

2026 年最后一天，Ollama 在用户体验和正确性方面有不少改进。两个 PR 直接提升了模型加载的稳定性：修复了父模型本地缺失时 `/save` 失败的问题（[#21139](https://github.com/ollama/ollama/pull/21139)），以及一个内存自适应的上下文选择器，能根据可用显存动态选择最大的上下文大小，而非硬编码的等级（[#20883](https://github.com/ollama/ollama/pull/20883)）。在 UI 层面，面向阿拉伯语、希伯来语等 RTL 语言的原生渲染支持正在 review 中（[#21102](https://github.com/ollama/ollama/pull/21102)），Windows 更新进度对话框也已合并（[#21142](https://github.com/ollama/ollama/pull/21142)）。此外，修复了 Anthropic SDK 浏览器客户端的 CORS 预检请求回归问题（[#21143](https://github.com/ollama/ollama/pull/21143)）。

## 2. 版本与破坏性变更

- **过去 24 小时内无新版本发布**。当前最新稳定版仍为 0.40.26；但该版本在多 GPU 配置下引入了 **CUDA OOM 回归问题**（见第 5 节）。
- **CORS 允许列表更新**：PR [#21143](https://github.com/ollama/ollama/pull/21143) 将 Anthropic SDK headers 添加到 CORS 预检允许列表。使用浏览器端 Anthropic SDK 的应用此前在 `/v1/messages` 的 `OPTIONS` 预检请求中失败，现已修复。
- **Modelfile 文档过时**：Issue [#21144](https://github.com/ollama/ollama/issues/21144) 反映 Modelfile 参考文档中 `num_ctx` 和 `seed` 的默认值已过时（默认值现已改为 VRAM 自适应而非固定值）。

## 3. 新模型与硬件支持

| 领域 | 详情 | 链接 |
|------|---------|-------|
| **多文件 GGUF 导入** | 长期未解决的功能请求（#5245，174 👍），支持导入分割的 GGUF 文件。目前尚未有 PR。 | [#5245](https://github.com/ollama/ollama/issues/5245) |
| **KZ22 (.kz) 检查点导入** | 导入 Kestrel KZ22 检查点到现有 GGUF 的功能请求。 | [#20776](https://github.com/ollama/ollama/issues/20776) |
| **Intel Arc 130V (Lunar Lake 集显) + Vulkan** | Bug：Gemma 4 12B 自 0.40.x 起崩溃，错误为 `ggml_vulkan: device lost`（0.34.4 可正常运行）。 | [#19158](https://github.com/ollama/ollama/issues/19158) |
| **MLX (macOS)** | Flux2-Klein 4B 在 macOS MLX 运行时加载失败（动态库初始化错误）。 | [#16876](https://github.com/ollama/ollama/issues/16876) |

暂无新模型架构或量化格式更新。

## 4. 性能与优化

| PR | 描述 | 状态 |
|----|-------------|--------|
| [#20883](https://github.com/ollama/ollama/pull/20883) | **自适应上下文大小**：`llama.cpp --fit` 现在选择能放入空闲内存的最大上下文；`--fit-ctx` 设置下限（无工具调用时 4k，含工具时 16k）。替代了按显存档位分配（4k/32k/256k）的方式，后者常导致内存浪费或模型被逐出。 | Open |
| [#15090](https://github.com/ollama/ollama/pull/15090) + [#15125](https://github.com/ollama/ollama/pull/15125) | **TurboQuant KV 缓存**接入新引擎路径。支持 `OLLAMA_KV_CACHE_TYPE=tq3` 和 `tq4`（Hadamard 旋转压缩，源自 Google TurboQuant 论文 arXiv:2504.19874，ICLR 2026）。 | Merged |
| [#14804](https://github.com/ollama/ollama/pull/14804) | **Gemma 3 共享嵌入修复**：在统一内存架构上绕过共享嵌入的 CPU 回退，避免不必要的 CPU↔GPU 数据传输。 | Merged |

**已知性能回退**：Issue [#21108](https://github.com/ollama/ollama/issues/21108) 报告 0.40.26 中含 DFlash 草稿的大上下文模型有 46/53 层被溢出到 CPU（约 5 倍减速），而视觉投影器仍在 GPU 上。

## 5. 稳定性与回归问题

| 严重程度 | 问题 | 详情 | 修复 PR |
|----------|-------|---------|--------|
| 🔴 **严重** | **#21117** — 0.40.26 CUDA OOM 回归 | GLM 5.3 Flash 在双 RTX 6000 PRO 上报 OOM。相同负载在 0.40.25 上正常。堆栈指向 `ggml-cuda.cu:115`。 | 暂无 |
| 🔴 **严重** | **#20671** — 未加引号的自动启动路径（CWE-428） | Windows 登录项缺少引号，带空格的路径会触发"您想如何打开此文件？"对话框。 | 暂无 |
| 🟠 **高** | **#21108** — DFlash 草稿在 0.40.26 中溢出到 CPU | 大上下文模型（num_ctx 1,006,592）回退到约 5 倍推理减速。 | 暂无 |
| 🟠 **高** | **#5245** — 不支持多文件 GGUF 导入 | 分割模型文件用户受阻（174 👍，116 条评论）。 | 暂无 |
| 🟠 **高** | **#21122** — 截断的工具调用返回 HTTP 500 而非 `finish_reason: "length"` | PR [#21124](https://github.com/ollama/ollama/pull/21124) 修复 OpenAI 端点；原生 API 修复待定。 | [#21124](https://github.com/ollama/ollama/pull/21124) |
| 🟡 **中** | **#17735** — `/save` 对 nemotron MoE 架构报"拉取模型清单：文件不存在" | 修复 PR [#21139](https://github.com/ollama/ollama/pull/21139) 已打开。 | [#21139](https://github.com/ollama/ollama/pull/21139) |
| 🟡 **中** | **#21071** — Gemma 4 工具调用中以 `f`、`t`、`n` 开头的 value 失败 | `repairGemma4RawTerminalStringValue` 跳过特定前缀，导致工具参数格式错误。 | 暂无 |
| 🟡 **中** | **#15925** — safetensor 导入时无量化格式校验 | 无效的量化字符串静默占用磁盘/内存后才失败。 | 暂无 |
| 🟢 **低** | **#16785** — `ollama run xx > file` 将终端转义序列写入文件 | 应在 stdout 非 TTY 时报错。 | 暂无 |
| 🟢 **低** | **#16068** — Z-Image 扩散模型的 `--negative` 提示词被静默丢弃 | 接受参数但从未传递给运行器。 | 暂无 |

**近期合并的修复**：
- [#21139](/ollama/ollama/pull/21139) — `/save` 现在在本地父模型查找返回 404 时从运行中的模型保存，保留对话上下文。
- [#21143](/ollama/ollama/pull/21143) — Anthropic SDK CORS 预检修复。
- [#21102](/ollama/ollama/pull/21102) — RTL 聊天消息和 Markdown 现可正确渲染。

## 6. 对应用开发者的建议

1. **警惕 CUDA 回归问题**：在多 GPU CUDA 配置上运行 0.40.26 且使用大模型时，可能遇到 OOM 崩溃。建议回退到 0.40.25，直到修复发布。请关注 [#21117](https://github.com/ollama/ollama/issues/21117)。

2. **使用 Anthropic 的浏览器代理**：若应用从浏览器跨域请求 Ollama 的 `/v1/messages` 端点，此前预检请求会失败。现已修复，应在下一个补丁版本中包含。

3. **令牌限制下的工具调用**：当前若工具调用被 `max_tokens`/`num_predict` 截断，服务器返回 HTTP 500 而非优雅的 `finish_reason: "length"`。PR [#21124](https://github.com/ollama/ollama/pull/21124) 修复了 OpenAI 兼容端点；原生 API 消费者在修复推送前应添加错误处理。

4. **上下文大小分配更智能**：新的 `--fit` 上下文分配器意味着在高显存（>24 GiB）系统上可能无需手动调优即可运行更高上下文长度。但在显存受限的 GPU 上请监控内存压力。

5. **RTL 语言支持即将到来**：PR [#21102](https://github.com/ollama/ollama/pull/21102) 正在 review 中；若向阿拉伯语、希伯来语或波斯语用户提供 Ollama 聊天 UI，请在合并后测试这些改动。

6. **多文件 GGUF 支持仍未实现**：使用分割文件的量化模型（消费级 GPU 上大模型的常见做法）用户仍需在导入前手动合并文件。这是一个高需求缺口。

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

<think>The user wants me to translate the English technical report about LiteLLM into Simplified Chinese. I need to:

1. Translate all the content while preserving the exact markdown structure
2. Keep all URLs, code, numbers, version tags, file paths, API identifiers in original form
3. Use natural technical Chinese - not a word-for-word translation
4. Output ONLY the translation, no preamble or explanation

Let me translate this carefully section by section, maintaining the format.
</think>


# LiteLLM 每日简报 — 2026-12-31

## 1. 今日要点

两个高严重性回归问题进入视野：P0 级别问题出现在 Messages-to-Chat 桥接层（v1.108.x LTS），会剥离 Claude Code 的计费头信息，导致 OpenAI 兼容上游的 Prompt Caching 失效；P1 级别问题则导致 Usage 页面在大量独立请求标签存在时内存占用超过 10 GB。与此同时，项目新增了 Kling 视频生成的一等支持（first-class support）和 GitHub Copilot 的动态模型发现能力，并修复了一波面向 Bedrock、Gemini 和 MCP 工具的可靠性问题。

---

## 2. 版本发布与 Breaking Changes

| 项目 | 摘要 | 链接 |
|------|------|------|
| **无新版本** | 过去 24 小时内无标签发布。 | — |

**迁移注意事项：**
- **gpt-4o-transcribe 停用** — OpenAI 将于 2027 年 2 月 26 日下线该模型。迁移至 `gpt-transcribe`。LiteLLM 在 `transformation.py` 中仍引用旧 ID，可能在 EOL 前推送修复。 ([#62072](https://github.com/BerriAI/litellm/issues/62072))
- **Claude Code 计费头回归（v1.108.x LTS）** — `/v1/messages` → chat-completions 桥接层在转发前始终移除 `x-anthropic-billing-header`，导致 OpenAI 兼容上游的 Prompt Caching 失效，且无任何配置可禁用该行为。 ([#62572](https://github.com/BerriAI/litellm/issues/62572))

---

## 3. 新模型与硬件支持

| 供应商 | 新增项 | 说明 |
|----------|----------|-------|
| **GitHub Copilot** | 通过 `/models` 端点实现动态模型发现 | 通配符部署（wildcard deployments）现可在启用实时端点发现时为各用户返回其可用的模型列表。支持按用户 OAuth、GitHub App 和共享令牌部署。 ([PR #57439](https://github.com/BerriAI/litellm/pull/57439)) |
| **Kling** | 支持直接文生视频和图生视频 | LiteLLM SDK 和网关现已支持 Kling 开发者密钥进行视频生成。可接受文本提示词、首帧图片或首尾帧图片对。 ([PR #62744](https://github.com/BerriAI/litellm/pull/62744)) |
| **Gemini Realtime** | 上下文窗口压缩 + `goAway` / `toolCallCancellation` 转发 | 启用超过 15 分钟的音频会话和超过 2 分钟的视频会话；将 Google 连接关闭警告和取消信号传递至会话。 ([PR #61596](https://github.com/BerriAI/litellm/pull/61596)) |
| **Gemini (Vertex)** | `generateContent` 日志修复 | 面向非 Gemini 模型（如 Vertex 上的 Claude）的请求现使用正确的调用 ID 记录日志，并触发团队日志回调（如 S3 请求日志）。 ([PR #53392](https://github.com/BerriAI/litellm/pull/53392)) |
| **Cost map** | 2026-12-30 审计已落地 | 新增 39 行 AWS search 定价；新增三个模型：`azure_ai/gpt-6.3-astra`、`oathbreaker/oathbreaker-muse`、`openai/chatgpt-5.6-pro`。 ([PR #62570](https://github.com/BerriAI/litellm/pull/62570)) |

---

## 4. 性能与优化

| 领域 | 变更 | 影响 |
|------|--------|--------|
| **Prompt 压缩** | 单行消息（如压缩后的 JSON）现压缩至目标长度 | 此前单行内容完全绕过压缩逻辑；请求体积远超预算。通过 #56004 内部复现。 ([PR #56234](https://github.com/BerriAI/litellm/pull/56234)) |
| **OpenTelemetry span** | 缓存命中时现设置 `gen_ai.response.cached`；缓存命中时 `gen_ai.request.model` 剥离供应商前缀 | 与 OpenTelemetry GenAI 规范对齐；修复缓存请求的 span 检查。 ([#62290](https://github.com/BerriAI/litellm/issues/62290)) |
| **Redis 背书的速率限制** | 修复多副本间重复计数 in-flight 请求的问题 | 两个共享同一 Redis 的代理副本对相同 in-flight 请求重复计数，导致在恰好达到 `max_parallel_requests` 时产生虚假 429。可用单键场景已修复。 ([#60721](https://github.com/BerriAI/litellm/issues/60721)) |
| **Fallback 延迟追踪** | Fallback 启动时丢弃前一个部署的首 token 时间 | 此前会导致 Fallback 部署的 Prometheus 指标出现负 TTFT（≈ −1s）。 ([PR #60444](https://github.com/BerriAI/litellm/pull/60444)) |
| **Bedrock Guardrail 扫描** | 长 Prompt 在扫描前分块处理 | 避免在 AWS 区域默认文本单元配额下因单个超大批次请求超过限制而产生 429。 ([PR #62761](https://github.com/BerriAI/litellm/pull/62761)) |

---

## 5. 稳定性与回归问题

| 严重等级 | 问题 | 状态 | 修复 PR |
|----------|-------|--------|--------|
| **P0** | Messages-to-Chat 桥接层剥离 Claude Code 计费头，导致 Prompt Caching 失效（v1.108.x 回归） | **Open** | — |
| **P1** | Usage 页面将所有独立标签加载至内存 → 100 万标签时超过 10 GB | **Open** | — |
| **P1** | JSON 定义的 openai-like 提供商在模型不在目录中时丢失工具定义 | **Closed** | — |
| **P2** | 流式 Gemini 调用从未在 SDK 中使用 `fallbacks` | **Open** | — |
| **P2** | `/v1/messages` 上 `thinking.budget_tokens` 未被限制，向 strict 上游发送 400 | **Open** | — |
| **P2** | OpenRouter 404 "no provider" 导致该部署对所有调用者降温 | **Open** | — |
| **P2** | Messages-to-Chat 桥接层对 OpenAI 拒绝的 schema 发送 `strict: true` | **Open** | — |
| **P2** | Prompt 压缩在 `/v1/messages` 上错误识别工具结果为用户请求 | **Open** | — |
| **P2** | 共享同一后端模型字符串的别名间 `max_output_tokens` 泄漏 | **Closed** | — |
| **P2** | 索引重用时 `stream_chunk_builder` 泄漏之前的工具调用字段 | **Closed** | — |
| **P2** | Bedrock Converse 在非 PDF 文档块后跟随缓存点时返回 400 | **Closed** | — |
| **P2** | `custom_openai` 处理器丢失 `prompt_tokens_details.cached_tokens` | **Closed** | — |

---

## 6. 对应用开发者的影响

1. **v1.108.x LTS 上的 Claude Code 用户**：通过 Messages-to-Chat 桥接层路由至 OpenAI 兼容后端时，Prompt Caching 已静默失效。如果你在成本或延迟上依赖缓存优势，请监控你的缓存命中率，并考虑回退至 1.108 之前的版本或等待修复。

2. **使用 Redis 的多副本代理部署**：如果你将 `max_parallel_requests` 设置在预期并发上限，虚假 429 很常见。作为临时方案，将限制降低约 20%，直至 in-flight 计数 bug 被修复。

3. **Gemini Realtime 用户**：长音频/视频会话现可使用上下文窗口压缩。这是超过 15 分钟（音频）或 2 分钟（视频）的 Google 基础设施会话的必要条件。

4. **Kling 视频工作流**：LiteLLM 现已直接支持文生视频和图生视频；你可以通过 LiteLLM 网关整合视频生成调用，与现有的聊天和嵌入调用共用同一入口。

5. **预算/支出追踪**：虚拟密钥上的过期 `BudgetExceededError` 是一个已知问题。如果通过虚拟密钥强制执行支出限制，在假设硬限制生效前请交叉验证 `/key/info`。

6. **GitHub Copilot 集成**：动态模型发现无需再为 Copilot 通配符部署硬编码按用户的模型列表。启用实时端点发现即可为每个调用者暴露真实的可用模型列表。

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to:

1. Translate all the text while preserving the exact Markdown structure
2. Keep URLs, version tags, issue numbers, file paths, etc. as-is
3. Use natural technical Chinese in the register of a Chinese developer newsletter
4. Output ONLY the translation, no preamble, no explanation, no markdown fences

Let me translate section by section:

**Title**: Unsloth Digest — 2026-12-31

**Section 1: Today's Highlights**
- Unsloth v0.1.944-beta 推出了 Creative Studio，一个统一的图像、视频、音频生成界面。针对 AMD RDNA3/ROCm 硬件（18–22% 的提示处理降速，非有限 logits 崩溃）上的 Qwen4-35B-A3B 关键回归问题正在积极跟进，上游 llama.cpp 修复正在进行中。过去 24 小时内已完成多项性能优化，包括 INT8 张量并行 LoRA 训练吞吐量提升 5%。

**Section 2: Releases & Breaking Changes**
Table translation:
- v0.1.944-beta: Unsloth Creative Studio: 统一的图像/视频/音频/语音克隆生成界面，取代了原有的分散生成工具。
- Windows-signed-files: 签名的 .pyd/.dll 包: 解决了 Windows Smart App Control 阻止未签名库的问题（v0.1.943 引入），无需版本升级。

Migration notes:
- AMD ROCm 上的 Qwen4-35B-A3B 用户：若在 RX 7900 GRE 上使用 --fit-target 512，吞吐量为 54–57 tok/s，而 --fit-target 992 约为 75 tok/s。

在修复完成前，建议将 --fit-target 显式设置为 992 作为临时方案。Windows + NVIDIA + Smart App Control 用户如遇 0xc0e90002 错误，需重新运行安装程序或从 signed-files release 中替换相关库。

**Section 3: New Model & Hardware Support**
Table:
- 新 UI 模块: Creative Studio（图像、视频、音频、音乐、语音克隆）: v0.1.944-beta 稳定版
- 模型: LTX-2.5（视频）: 首次启动内存优化（减少 2.5 GB RAM）- #28869
- 模型: HunyuanImage 2.1（完整版，非蒸馏版）: 引导参数现已生效 - #28901
- 硬件: AMD ROCm 7.1/7.2: PyTorch ROCm wheel 下载修复（安装带宽减半）- #28897
- 量化: INT8 + 张量并行: LoRA 注入舍入顺序修正；小规模更新不再被丢弃 - #28858
- 并行: UNSLOTH_PARALLEL=pp=2,cp=2: 上下文并行现已可与流水线并行组合用于 SFT/DPO/KTO/ORPO/GRPO - #28719

**Section 4: Performance & Optimization**
- INT8 + TP LoRA: 张量并行模式下的 LoRA 注入舍入顺序已修正，吞吐量提升约 5%，小规模更新不再丢失。LTX-2.5 首次启动时 VAE 内核编译已转移至辅助进程，内存占用降低约 2.5 GB。Creative Studio 图像预览功能避免了加载图像/视频页面时激活 CUDA 上下文。

Mac 视觉训练中，图像保持训练分辨率（512 px）而非原始尺寸，40 张手机照片和 200 张 1024×768 图像均节省约 1.3 GB。FP8/INT4 合并时，merge_and_unload() 现包含已卸载层的 LoRA（compressed-tensors 0.19+），确保正确性并避免模型质量损失。Windows 上 MoE 专家缓存现已启用。

NemoChonk-Nano-95B 在 Windows + NVIDIA 配置下达到 60 tok/s。ROCm PyTorch 安装消除了重复下载，AMD Linux 设备带宽节省 50%（12.9 GB → 6.6 GB）。流水线并行与上下文并行组合测试持续进行，MoE PP CI 测试运行时间已减少 60%。

**Section 5: Stability & Regressions**

Critical issues 已识别，包括 Qwen4-35B-A3B 在 AMD RDNA3 设备上的提示处理性能下降 18–22%，ROCm 非有限 logits 导致 AMD RDNA4 上的 RADEON AI PRO R9700 崩溃，以及 llama.cpp 更新后 Qwen4-35B-A3B 速度从 49 t/s 降至 18–20 t/s。High 优先级问题包括 v0.1.943-beta 中的更高内存使用率。

Medium 优先级问题涉及 Creative Studio 图像生成 UI 布局损坏，Pascal GPU 上的 CPU 提示处理和 GPU 解码，vision 模型图像附加失败，以及 Windows Smart App Control 阻止未签名的 .pyd 文件。Workarounds 包括使用 signed-files 版本，修复已合并等待发布。

对于上下文长度问题，可通过设置显式上下文长度来避免混合使用自动模型。Qwen4-35B-A3B 在启用自动上下文时产生垃圾输出，可通过禁用自动上下文或更新 llama.cpp 解决。Intel Arc Graphics 安装了仅 CPU 版本的 PyTorch，需手动安装 XPU wheel。

**Section 6: What This Means for Application Developers**

**Inference / Serving**

AMD ROCm 用户应避免在 RDNA3/RDNA4 上部署 Qwen4-35B-A3B 于生产环境，直至修复完成。如必须运行，建议将 --fit-target 显式设置为 992 并禁用投机解码。多 GPU 张量并行中，INT8 + TP 现在正确保留小型 LoRA 更新。

使用 load_in_8bit 配合 UNSLOTH_PARALLEL=tp=2 时，吞吐量预计提高 5%，准确性更高。UNSLOTH_PARALLEL=pp=2,cp=2 在训练中已可用；推理组合仍为实验性阶段，但为更长上下文工作负载做好准备。

**Fine-tuning**

Mac 视觉训练的内存开销已大幅降低——40 张手机照片现使用约 600 MB 而非 1.9 GB，更大的数据集可安全使用。FP8/INT4 检查点与 LoRA 合并时，merge_and_unload() 现已正确应用到卸载层。需验证合并输出与之前运行的对比结果。

**Desktop / Studio**

Creative Studio 提供统一界面处理图像/视频/音频，整合后可降低运维开销。升级至 v0.1.944 后，Windows Smart App Control 用户应重新安装或用签名库替换，防止静默加载失败。加载多模型时避免混用 Auto 上下文模型，需设置显式上下文长度以防止 0.5 GB 计算错误。

数据汇总来自 GitHub 问题跟踪器，包含 138 个开放问题和 500+ 个 PR，链接指向 https://github.com/unslothai/unsloth。
</think>


Unsloth Digest — 2026-12-31

## 1. 今日要点

Unsloth v0.1.944-beta 推出 **Creative Studio**，一个统一的图像、视频、音频和音乐生成界面。**Qwen4-35B-A3B** 在 AMD RDNA3/ROCm 硬件上出现关键回归（提示处理速度下降 18–22%，非有限 logits 导致崩溃），上游 llama.cpp 修复正在进行中。过去 24 小时内已完成多项性能优化，包括 INT8 张量并行 LoRA 训练吞吐量提升 5%。

---

## 2. 版本发布与破坏性变更

| 版本 | 变更 | 说明 |
|---------|--------|-------|
| **v0.1.944-beta** | [Unsloth Creative Studio](https://unsloth.ai/creative) | 统一的图像/视频/音频/语音克隆生成界面。取代原有分散的生成工具。 |
| **Windows-signed-files** | 签名的 `.pyd`/`.dll` 包 | 解决 Windows Smart App Control 阻止未签名库的问题（v0.1.943 引入）。无需版本升级。 |

**迁移注意事项：**
- **AMD ROCm 上的 Qwen4-35B-A3B 用户**：在 RX 7900 GRE 上使用 `--fit-target 512` 时，吞吐量为 54–57 tok/s，而 `--fit-target 992` 约为 75 tok/s（[#24637](https://github.com/unslothai/unsloth/issues/24637)）。上游修复完成前，建议显式设置 `--fit-target` 作为临时方案。
- **Windows + NVIDIA + Smart App Control**：如遇 `0xc0e90002` 错误，请重新运行安装程序或从 [signed-files release](https://github.com/unslothai/unsloth/releases) 中替换库文件。

---

## 3. 新模型与硬件支持

| 类别 | 项目 | 状态 |
|----------|------|--------|
| **新 UI 模块** | Creative Studio（图像、视频、音频、音乐、语音克隆） | v0.1.944-beta 稳定版 |
| **模型** | LTX-2.5（视频） | 首次启动内存优化（减少 2.5 GB RAM）— [#28869](https://github.com/unslothai/unsloth/pull/28869) |
| **模型** | HunyuanImage 2.1（完整版，非蒸馏版） | 引导参数现已生效 — [#28901](https://github.com/unslothai/unsloth/pull/28901) |
| **硬件** | AMD ROCm 7.1/7.2 | PyTorch ROCm wheel 下载修复（安装带宽减半）— [#28897](https://github.com/unslothai/unsloth/pull/28897) |
| **量化** | INT8 + 张量并行 | LoRA 注入舍入顺序修正；小规模更新不再被丢弃 — [#28858](https://github.com/unslothai/unsloth/pull/28858) |
| **并行** | `UNSLOTH_PARALLEL=pp=2,cp=2` | 上下文并行现已可与流水线并行组合用于 SFT/DPO/KTO/ORPO/GRPO — [#28719](https://github.com/unslothai/unsloth/pull/28719) |

---

## 4. 性能与优化

| 优化项 | 详情 | 效果 |
|--------------|--------|--------|
| **INT8 + TP LoRA** | 张量并行模式下 LoRA 注入舍入顺序修正 | **吞吐量 +5%**；小规模更新不再丢失 |
| **LTX-2.5 首次启动 RAM** | VAE 内核编译移至辅助进程，内存减少 | 首次加载时 **RAM 减少约 2.5 GB** |
| **Creative Studio 图像预览** | 图像/视频页面加载时避免激活 CUDA 上下文 | **每次预览节省 VRAM 430–600 MB** |
| **Mac 视觉训练** | 图像保持训练分辨率（512 px）而非原始尺寸 | 40 张手机照片节省 **约 1.3 GB**；200 张 1024×768 图像节省 **约 1.3 GB** |
| **FP8/INT4 合并** | `merge_and_unload()` 现包含已卸载层的 LoRA（compressed-tensors 0.19+）| 正确性修复；避免模型质量静默损失 |
| **MoE Windows 启动** | NemoChonk-Nano-95B 在 Windows + NVIDIA 上现以专家缓存启用方式启动 | 吞吐量 **60 tok/s** 而非 4–25 tok/s |
| **ROCm PyTorch 安装** | 消除 AMD Linux 上重复下载 12.9 GB → 6.6 GB | **带宽节省 50%** |

**进行中：**
- 流水线并行 + 上下文并行组合测试持续推进（[#28719](https://github.com/unslothai/unsloth/pull/28719)）
- MoE PP CI 测试运行时间减少 60% — rest-3 CI 任务不再超时（[#28839](https://github.com/unslothai/unsloth/pull/28839)）

---

## 5. 稳定性与回归问题

### 严重（影响生产工作负载）

| 问题 | 严重程度 | 硬件 | 链接 |
|-------|----------|----------|-------|
| **Qwen4-35B-A3B 提示处理速度下降 18–22%** 于 RX 7900 XT/XTX | 🔴 严重 | AMD RDNA3 (gfx1100) | [#23735](https://github.com/unslothai/unsloth/issues/23735) |
| **ROCm "non-finite logits" 崩溃** 于 RADEON AI PRO R9700 | 🔴 严重 | AMD RDNA4 (gfx1201) | [#24619](https://github.com/unslothai/unsloth/issues/24619) |
| **Qwen4-35B-A3B 速度从 49 t/s 骤降至 18–20 t/s** 在 llama.cpp 更新后 | 🔴 严重 | AMD RX 6800 XT | [#22854](https://github.com/unslothai/unsloth/issues/22854) |

### 高（用户体验下降）

| 问题 | 严重程度 | 链接 |
|-------|----------|------|
| **v0.1.943-beta 中内存使用量增加 + 上下文失败** | 🟠 高 | [#28094](https://github.com/unslothai/unsloth/issues/28094) |
| **图像生成 UI 布局损坏**（默认切换为画廊视图）| 🟠 高 | [#27962](https://github.com/unslothai/unsloth/issues/27962) |
| **提示处理在 CPU 执行而解码在 GPU**（Pascal GPU）| 🟠 高 | [#27960](https://github.com/unslothai/unsloth/issues/27960) |
| **视觉模型图像附加失败**（`gemma-4-26B-A4B` 示例）| 🟠 高 | [#6305](https://github.com/unslothai/unsloth/issues/6305) |

### 中等 / 存在临时解决方案

| 问题 | 链接 | 临时方案 |
|-------|------|------------|
| Windows Smart App Control 阻止未签名 .pyd | [#22805](https://github.com/unslothai/unsloth/issues/22805) | 使用 signed-files 版本（v0.1.944 修复方案）|
| 手动设置 GPU 内存在模型间泄漏 | [#28840](https://github.com/unslothai/unsloth/pull/28840) | 修复已合并，等待发布 |
| Auto 上下文长度模型与其他模型混合加载被拒绝 | [#22358](https://github.com/unslothai/unsloth/issues/22358) | 设置显式上下文长度 |
| Qwen4-35B-A3B 在 `--moe-cache-mib auto` 时输出垃圾内容 | [#22062](https://github.com/unslothai/unsloth/issues/22062) | 禁用 auto 上下文或更新 llama.cpp |
| Intel Arc Graphics 安装了仅 CPU 版 PyTorch | [#28205](https://github.com/unslothai/unsloth/issues/28205) | 手动安装 XPU wheel |

---

## 6. 对应用开发者的影响

### 推理 / 服务部署
- **AMD ROCm 用户**：Qwen4-35B-A3B 回归问题源于 llama.cpp/ROCm 交互的上游层；在修复完成前，避免在 RDNA3/RDNA4 上进行生产部署。如必须运行，请设置显式 `--fit-target 992` 并禁用投机解码。
- **多 GPU 张量并行**：INT8 + TP 现已正确保留小型 LoRA 更新——如使用 `load_in_8bit` 配合 `UNSLOTH_PARALLEL=tp=2`，预期吞吐量提高 5%，准确性问题减少。
- **上下文并行组合**：`UNSLOTH_PARALLEL=pp=2,cp=2` 现可用于训练；推理组合仍为实验性阶段，但表明已为更长上下文工作负载做好准备。

### 微调
- **Mac 视觉训练**：图像数据集的内存开销大幅降低——40 张手机照片现使用约 600 MB 而非 1.9 GB。可在 Apple Silicon 上安全使用更大的数据集。
- **FP8/INT4 检查点 + LoRA 合并**：在大于 GPU 内存的压缩检查点上使用 `merge_and_unload()` 时，LoRA 现已正确应用到卸载层。请将合并后的输出与之前的运行结果进行对比验证。

### 桌面端 / Studio
- **Creative Studio**：新的统一界面处理图像/视频/音频；如您一直在使用独立管道，建议整合以降低运维开销。
- **Windows + Smart App Control**：升级到 v0.1.944 后，请重新安装或用签名库替换，以避免静默加载失败。
- **多模型加载**：避免混合 Auto 上下文模型；设置显式上下文长度以防止 0.5 GB 计算错误。

---

*数据汇总自 GitHub issue 追踪器，138 个开放问题，500+ PR。链接使用 `https://github.com/unslothai/unsloth`.*

</details>

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*
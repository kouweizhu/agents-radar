# AI 基础设施日报 2026-12-28

> 生成时间: 2026-12-28 02:20 UTC | 覆盖项目: 6 个

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## 横向对比

<think>The user wants me to translate the entire English technical report into Simplified Chinese, maintaining the Markdown structure exactly while using natural technical Chinese. Let me translate this carefully, section by section.

Key rules:
- Only output the translation
- Preserve Markdown structure exactly
- Keep URLs, code, numbers, dates, project names, PR references as-is
- Use natural technical Chinese register
- No preamble or explanation

Let me translate section by section:

Title and date:
"AI Inference Infrastructure — Cross-Project Comparison Report"
"AI 推理基础设施——跨项目对比报告"

"Reference date: 2026-12-28"
"参考日期：2026年12月28日"

Section 1: Ecosystem Overview
"AI inference infrastructure stack" - AI 推理基础设施技术栈


"fragmentation and convergence" - 分化与收敛
"CUDA monoculture" - CUDA 一元格局
"Vulkan, SYCL, NPU, mobile platforms" - Vulkan、SYCL、NPU、移动端
"new memory offloading mechanisms" - 新型显存卸载机制

Section 2: Activity Comparison - 活动性对比

Section 3: Model Support Race - 模型支持竞赛

Section 4: Performance Frontier - 性能前沿

Section 5: Layer Positioning - 层级定位

Section 6: Trend Signals - 趋势信号
</think>


# AI 推理基础设施——跨项目对比报告
**参考日期：2026年12月28日**

---

## 1. 生态全景

AI 推理基础设施技术栈正在同时经历分化和收敛。分化体现在不断扩张的硬件矩阵中——Vulkan（llama.cpp）、SYCL（llama.cpp）、Ascend NPU（SGLang、llama.cpp）、Apple Silicon 重构（SGLang、Ollama）以及 Moore Threads MUSA（SGLang），这一切都在表明 CUDA 一元格局正在走向终结。收敛同样清晰可见：在今天所有项目中，**KV Cache 管理是核心工程难题**——会话级缓存提示、分层卸载、固定显存传输、CUDA Graph 生命周期管理以及细粒度淘汰策略，都在各项目中并行推进，跨项目协调极为有限。大模型 Agent 工作负载（多轮工具调用、RL rollout、高并发结构化输出）现已上升为各 Serving 引擎的头等功能需求，而 Rust 重写浪潮（vLLM、SGLang）在保持 Python API 兼容性的同时持续重塑内部架构。与此同时，LiteLLM 作为上层集成与路由层，吸收着所有后端提供商之间各不相同的复杂性。

---

## 2. 活动性对比

| 项目 | 开放 Issue | 开放 PR | 近24 h发布版本 | 主要语言 |
|---------|------------|----------|----------------|-----------------|
| **vLLM** | ~60（根据活动密度估算） | ~500（估算） | **0** | Python + Rust（进行中） |
| **SGLang** | ~60（估算） | ~500（估算） | **0** | Python + C++（Triton） |
| **llama.cpp** | ~50（估算） | ~40（开放 PR） | **11**（b13728–b13738） | C/C++ |
| **Ollama** | ~15（根据活动密度估算） | ~20（开放 PR） | **0** | Go + Python |
| **LiteLLM** | ~25（估算） | ~15（开放 PR） | **0** | Python |
| **Unsloth** | ~10（估算） | ~15（开放 PR） | **0** | Python + TypeScript（Electron） |

**关键观察：**
- **llama.cpp** 以近 24 h 内 11 次提交打 tag 的频率领先发布节奏——这是其 C++ "小步快跑"文化的典型特征。其他项目均处于稳定期，没有标记发布版本。
- **vLLM 和 SGLang** 的 Issue/PR 体量相当，与其作为生产级 Serving 引擎的定位一致。两者都在同时推进 Rust 重写和多模态扩展的复杂度。
- **Ollama、LiteLLM 和 Unsloth** 运作体量较低，反映其作为集成层（Ollama、LiteLLM）或消费级工具（Unsloth）的定位，而非引擎级项目。

---

## 3. 模型支持竞赛

下表标注今日各项目发布了哪些新的模型/架构支持，以及估算的成熟度等级。

| 模型 / 架构 | vLLM | SGLang | llama.cpp | Ollama | LiteLLM | Unsloth |
|---------------------|------|--------|-----------|--------|---------|---------|
| **Qwen4**（35B-A3B，分词器） | 🔶 原生分词器支持（RFC） | — | — | — | — | 🔶 慢速解码回退 |
| **GDN-2 / KDA 线性注意力**（Qwen3-Next、Kimi） | 🟢 支持 PR 已开 | — | — | — | — | — |
| **GLM-5.4**（MXFP8） | — | 🟢 NPU 部署手册 + 落地 | — | — | — | — |
| **Mooncake / NIXL KV 卸载** | 🟢 5 个 PR 已合并 | 🟢 HiCache 流水线优化 | — | — | — | — |
| **LTX-2.5 视频** | — | — | — | — | — | 🟢 Lightricks LoRA 加速 |
| **MiniMax-H3 视频** | — | — | — | — | — | 🟢 宽高比修复 + 内存优化 |
| **Qwen3-VL**（视觉） | 🔶 ViT CUDA Graph（RFC） | — | — | — | — | — |
| **Ascend NPU**（华为） | — | 🟢 GDN 算子 + AscendC 构建 | 🟢 GGML_OP_GDN + AscendC kernel | — | — | — |
| **Snapdragon NPU** | — | — | — | — | — | 🟢 已闭环（htp + AdrenoCL） |
| **RTX 5070 Blackwell** | — | — | — | — | — | 🟢 已确认支持 |
| **EXL3 检查点** | — | — | — | — | — | 🟢 引擎路由 |
| **Kie AI 多协议** | — | — | — | — | 🟢 新提供商（OpenAI/Anthropic/xAI/Gemini） | — |
| **BF16 激活值**（Qwen3.5+） | — | — | 🟢 可选开启标志（b13733） | — | — | — |

**竞赛冠军——硬件多样性：** llama.cpp 在设备覆盖广度上领先（BF16 激活值、LoongArch64 LASX、SYCL 卷积融合、HIP、Vulkan IQ 量化器），但 SGLang 在 NPU 深度上领先（Ascend GDN 算子、多机 950PR/950DT 拓扑）。
**竞赛冠军——新架构：** vLLM 在新颖注意力机制上领先（GDN-2、会话感知 KV 提示），这反映了其作为前沿模型部署首选引擎的定位。
**竞赛冠军——本地/消费级：** Unsloth 在新模型的端到端用户体验上领先（LTX-2.5、MiniMax-H3、骁龙 NPU），优先关注桌面/工作室体验而非原始 Serving 基础设施。

---

## 4. 性能前沿

今日活动揭示了优化工程集中的清晰版图：

| 优化领域 | 活跃项目 | 关键工作 |
|------------------|-----------------|----------|
| **KV Cache 卸载** | vLLM、SGLang、llama.cpp、Ollama | Mooncake 传输偏移量、会话感知提示、TP 无感卸载、固定显存 GPU 读取、零开销连接器 |
| **视觉 CUDA Graph** | vLLM | 多模态模型 ViT 前向传播的全图捕获 |
| **MoE / Expert 路由** | vLLM、SGLang、llama.cpp、Ollama | FP8 融合 MoE（H20）、MoE 尾部列 bug、NPU 融合 GMM+SwiGLU、HIP ARGSORT 路由器 |
| **量化矩阵向量** | llama.cpp、vLLM | Vulkan IQ2/IQ3/IQ4 mmvq 核、BF16 激活值、MoE FP8 配置 |
| **CPU 推理** | llama.cpp、SGLang | AVX2 q4_K_8x4 重打包、分组 split-KV 解码、Nytro 滑动窗口掩码 |
| **调度 / 批处理** | vLLM、SGLang、Ollama | 两阶段撤回（SGLang）、RL rollout 准入（vLLM）、动态上下文大小（Ollama）、优先级队列转储修复（LiteLLM） |
| **流式输出正确性** | vLLM、Ollama、LiteLLM | CUDA Graph 重放保护、UTF-8 Shell 输出、Presidio PII 流式处理、最终 Chunk 上的提供商字段 |
| **Agentic / 多轮** | vLLM、Ollama | 会话感知 KV 提示、转义序列解码、并发工具调用排序 |

**KV 卸载竞赛最为激烈。** 三个引擎级项目（vLLM、SGLang、llama.cpp）正在独立解决同一问题：如何在内存层级（GPU / CPU / SSD / 远程存储）之间保留、传输和淘汰 KV Cache，且开销和正确性回归均最小。vLLM 在架构层面走得最远（会话提示、统一准入、TP 无感布局）。SGLang 的 HiCache 流水线优化是延迟敏感型工作负载最具体、最快见效的近期收益。llama.cpp 的固定显存方案最简单，但可移植性最强。

---

## 5. 层级定位

每个项目在 Serving 技术栈中占据独特的位置。理解层级有助于判断何时选用哪个工具。

```
┌──────────────────────────────────────────────────────────────────────┐
│  应用层 / Agent 层                                                     │
│                                                                      │
│  ┌─────────────┐  ┌──────────────────────────────────────────────┐  │
│  │  Unsloth    │  │  Ollama                                        │  │
│  │  Studio     │  │  （Go API 服务器，本地 + 远程模型）               │  │
│  │  （Electron）│  │                                               │  │
│  └──────┬──────┘  └────────────┬───────────────────────────────────┘  │
│         │                     │                                     │
│  ┌──────▼────────────────────────────────────────────────────────┐  │
│  │  LiteLLM — LLM 网关 / 路由器                                     │  │
│  │  （代理、多提供商路由、认证、可观测性）                             │  │
│  └──────────────────────────┬────────────────────────────────────┘  │
│                             │                                       │
│  ┌──────────────────────────▼────────────────────────────────────┐  │
│  │  Serving 引擎（Python/C++）                                     │  │
│  │                                                              │  │
│  │  ┌─────────────────────┐  ┌──────────────────────────────┐   │  │
│  │  │  vLLM               │  │  SGLang                       │   │  │
│  │  │  （PagedAttention、 │  │  （RadixAttention、前端、      │   │  │
│  │  │   连续批处理、CUDA   │  │   DP/TP/EP、多后端）           │   │  │
│  │  │   Graph、Mooncake） │  │                               │   │  │
│  │  └─────────────────────┘  └──────────────────────────────┘   │  │
│  │                                                              │  │
│  └──────────────────────────┬────────────────────────────────────┘  │
│                             │                                       │
│  ┌──────────────────────────▼────────────────────────────────────┐  │
│  │  本地 / 嵌入式运行时                                              │  │
│  │                                                              │  │
│  │  ┌──────────────────────────────────────────────────────┐   │  │
│  │  │  llama.cpp（ggml）— C/C++，无 Python 依赖，全硬件支持   │   │  │
│  │  │  CUDA / HIP / Vulkan / SYCL / Metal / CPU / NPU       │   │  │
│  │  └──────────────────────────────────────────────────────┘   │  │
│  └──────────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────────────┘
```

| 层级 | 项目 | 特征 |
|-------|----------|----------------|
| **训练 / 微调** | **Unsloth** | LoRA/QLoRA 训练流水线、蒸馏 LoRA 用于视频、Notebook 集成 |
| **消费级 UI / Studio** | **Unsloth Studio** | Electron 应用、图/视频生成 UI、Token 配额、Agentic 工具调用 |
| **本地运行时** | **llama.cpp** | 独立二进制、无 Python 依赖、C++ ggml 后端、全硬件目标 |
| **本地 API 服务器** | **Ollama** | Go 服务器、模型注册表、Docker 友好、消费级用户体验 |
| **生产 Serving 引擎** | **vLLM、SGLang** | 高吞吐、分布式 Serving、PagedAttention / RadixAttention、CUDA Graph、Mooncake |
| **LLM 网关 / 路由器** | **LiteLLM** | 多提供商抽象、认证/预算/限流代理、OpenAI 兼容 API |

**关键洞察：** 网关层（LiteLLM）现在面临着与引擎层相同的挑战——多轮、Agentic、结构化输出——但体现在路由和策略层面（会话预算、回退逻辑、提供商特定的 Schema 限制）。这表明 Agentic 工作负载浪潮正以超出预期的速度向技术栈上游传导。

---

## 6. 趋势信号

### Agent 和应用开发者应关注的方向

#### 信号 1：Agentic 工作负载已上升为产品级维度
所有项目均有 Agent 专项工作在推进中：
- **vLLM**：会话感知 KV 提示、RL rollout 准入、自适应抢占
- **SGLang**：流式工具调用排序、并发请求处理
- **Ollama**：转义序列解码、命名空间工具调用正确性、折叠思考 UI
- **LiteLLM**：会话预算强制执行、`/v1/responses` 协议支持

**含义：** 如果你正在构建使用工具调用、多轮记忆或 RL 管道的 Agent，底层 Serving 基础设施正在主动为你的场景强化可靠性。未来 2–4 周内，Agentic 部署的生产可靠性将有实质性改善。

#### 信号 2：Rust 重写浪潮正在加速 vLLM 的内部复杂性
vLLM 的 Rust 前端（#76842、#77500）以及提议中的 Python KV Cache Manager → Rust 替换（#72875）表明了一场有计划的长程迁移。虽然这提升了内存安全性和性能，但也意味着：
- 依赖 Python 内部 API 的插件作者将面临破坏性变更
- 排查生产问题需要 Rust 级别的堆栈跟踪
- vLLM "Python 优先"的心智模型将逐步转变

**含义：** 持有 vLLM 集成项目的团队应跟踪 Rust 迁移里程碑。KV Cache Manager 重写（#72875）对现有自定义执行器插件的风险最高。

#### 信号 3：硬件多样性已不再是可选项
六个不同的非 CUDA 后端正在各项目中积极开发：
- **Vulkan**（llama.cpp、vLLM RFC）
- **SYCL**（llama.cpp，稳定）
- **Ascend NPU**（SGLang、llama.cpp）
- **Apple Silicon**（SGLang RFC、Ollama）
- **Snapdragon NPU**（Unsloth）
- **Moore Threads MUSA**（SGLang 路线图）

**含义：** 为 2027 年以后规划推理基础设施的团队不能再以 NVIDIA CUDA 作为唯一目标。当前模式是：llama.cpp 以最大硬件可移植性为代价提供更低层级的控制，SGLang 以更深的 NPU 优化见长。现在就评估你的目标硬件矩阵。

#### 信号 4：KV 卸载是 2026 年的性能分水岭
三个项目（vLLM、SGLang、llama.cpp）正在以不同方案独立解决同一问题——跨 GPU/CPU/SSD/远程存储层级迁移 KV Cache。最具体、见效最快的近期收益是：
- SGLang HiCache + Mooncake 流水线（降低 MLA 主机池读取开销）
- vLLM 会话感知 KV 提示（提升 Agentic 跟踪的缓存命中率）
- llama.cpp 固定显存 KV 卸载（消除稀疏注意力场景下的拷贝往返）

**含义：** 如果你运行长上下文或多轮工作负载，未来 2–3 周内落地的 KV 卸载改进在缓存命中场景下可将 TTFT 降低 30–60%。升级前后都做基准测试。

#### 信号 5：Windows 和 AMD 上的多卡推理正处于脆弱状态
今日同时出现了三个影响非标准 GPU 部署的回归问题：
- Unsloth：Windows 双 NVIDIA GGUF 下 12 倍吞吐塌陷（P8 功耗状态）
- llama.cpp：AMD RDNA3 上 Qwen4-35B-A3B 下降 18–22%
- Ollama：自 0.40.25 以来的 VRAM 调度器 bug、Windows CUDA 回归

**含义：** 如果你在 Windows + NVIDIA 或 AMD GPU（ RDNA3/4）上部署，暂保持当前版本，等待修复。回归同时覆盖 NVIDIA 和 AMD、跨越 Windows 和 Linux——这表明多卡编排路径正经历一场此前测试不足的系统性压力测试。

#### 信号 6：BF16 激活值和 FP8 MoE 配置正在 H 系列 GPU 上走向成熟
vLLM（H20 FP8 MoE 调优）、llama.cpp（BF16 激活值可选开启）和 SGLang（Blackwell SM120 性能特征分析）都在为 Hopper/Blackwell 代加固生产优化。这标志着生态已度过 Blackwell 初始适配阶段，正在为这些架构的生产吞吐做优化。

**含义：** 如果你在 H100/H20/B100/B200 上，当前代码库对 FP8 MoE Serving 已达到生产就绪状态。下一个优化前沿是 NPU（Ascend）和 Apple Silicon——而非新的 NVIDIA 架构。

---

*跨项目分析，基于 2026 年 12 月 28 日 vLLM、SGLang、llama.cpp、Ollama、LiteLLM 和 Unsloth 的公开 GitHub 活动综合整理。*

---

## 各项目详细报告

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

<think>The user wants me to translate an English technical report about vLLM into Simplified Chinese. Let me translate this carefully, following all the rules:

1. Output ONLY the translation
2. Preserve the Markdown structure exactly
3. Keep URLs, project names, PR/issue references, code, numbers as-is
4. Use natural technical Chinese - not literal word-for-word

Let me go through this section by section:

**Title**: vLLM 项目日报 — 2026-12-28

**Section 1: Today's Highlights**
- Active → 活跃
- Multi-modal inference infrastructure → 多模态推理基础设施
- KV offloading → KV 卸载
- Full CUDA Graph support → 完整 CUDA Graph 支持
- Vision Transformers → Vision Transformer
- Multi-modal models → 多模态模型
- Multi-turn serving → 多轮服务
- Rust frontend → Rust 前端
- Mooncake KV transfer → Mooncake KV 传输

**Section 2: Releases & Breaking Changes**
- No releases → 无版本发布
- Breaking changes → 重大变更
- Type errors → 类型错误

**Section 3: New Model & Hardware Support**
- Native → 原生
- Vulkan → Vulkan
- Trust-remote-code → trust-remote-code
- sm_110 (Thor) Support → sm_110 (Thor) 支持

**Section 4: Performance & Optimization**
- Landed → 已合并
- In-Flight → 进行中
- CPU → CPU
- FP8 MoE → FP8 MoE

**Section 5: Stability & Regressions**
- High Severity → 高严重性
- Medium Severity → 中等严重性


- Low Severity → 低严重性

Now I'll translate the full report with proper Chinese formatting and technical terminology.
</think>


# vLLM 项目日报 — 2026-12-28

---

## 1. 今日要点

vLLM 社区正在积极推进**多模态推理基础设施**和 **KV 卸载**能力的建设。今日讨论最热烈的 RFC（#38175，82 条评论）是关于 Vision Transformer 完整 CUDA Graph 支持的提案，这有望显著加速 Qwen3-VL、Kimi K2.5 等多模态模型的推理效率。在运维层面，面向 Agent 工作负载的会话感知 KV 缓存提示（#52113）以及持续推进的 OffloadingConnector 零开销优化（#77160）表明项目正朝着生产级多轮服务能力迈进。过去 24 小时内无新版本发布，但当前有大量 PR 聚焦于调度器正确性、Rust 前端功能对等以及 Mooncake KV 传输可靠性等方向。

---

## 2. 版本发布与重大变更

**过去 24 小时内无版本发布。** 项目仍基于 `main` 分支。使用 `ty`（mypy 替代品）强制检查的用户应关注 #72417（"清除 ty 基线"），该议题旨在彻底消除 `vllm/` 和 `tests/` 中的剩余豁免项——这属于**非破坏性但严格程度提升**的变更，可能在下游插件中暴露新的类型错误。

---

## 3. 新模型与硬件支持

### 新功能与模型

| 项目 | 描述 | 链接 |
|------|-------------|------|
| **GDN-2 线性注意力层** | 支持 Gated DeltaNet-2（逐通道 erase/write 门控），用于 Qwen3-Next 及 Qwen3.5；同时覆盖 KDA（Kimi Linear）。目前缺少 `qkv_proj` 集成，欢迎贡献者参与。 | [#77170](https://github.com/vllm-project/vllm/issues/77170) |
| **原生 Qwen4 Tokenizer** | 当前需要 `--trust-remote-code` 标志（因使用自定义 tokenizer）。正在推进原生实现，以消除 Qwen4 部署时对该标志的依赖。 | [#72851](https://github.com/vllm-project/vllm/issues/72851) |
| **Vulkan 后端（RFC）** | 社区 RFC，建议将 Vulkan 作为一等公民后端，以弥补与 `llama.cpp` 在通用硬件上的差距。37 个 👍。状态：早期讨论中。 | [#21182](https://github.com/vllm-project/vllm/issues/21182) |
| **sm_110 (Thor) 支持** | 将 `sm_110` 纳入 SM100 系列构建和运行时门槛的 PR，面向 DeepSeek Thor GPU。 | [#76913](https://github.com/vllm-project/vllm/pull/76913) |
| **XPU 构建扩展** | 构建修复，为 Intel XPU 上的 `spinloop` 和 `fs_io_C` 扩展提供编译支持，解决 torch 运行时库缺失的依赖问题。 | [#78345](https://github.com/vllm-project/vllm/pull/78345) |

---

## 4. 性能与优化

### 已合并 / 进行中的 PR

| PR | 类别 | 详情 |
|----|----------|---------|
| **#78339** | CPU | 为 `CPUBlockTables.gather_block_tables` 中的滑动窗口掩码提供可选的 Nytro C11 分发钩子，通过 `VLLM_CPU_NYTRO_MASK_DIR` 选择，受类型/形状/步幅检查保护。 |
| **#77766** | MoE / FP8 | 为 NVIDIA H20 上运行 Qwen3.8-Flash-Next（TP=4）调优 FP8 `[32,32]` 融合 MoE 配置。当 `N % 64 != 0` 时优化块形状。 |
| **#78249** | KV Connector / Mooncake | 跨相同层几何结构复用 Mooncake 传输偏移量，消除长提示词场景下数千个块重复计算偏移的问题。 |
| **#52440** | CUDA Graph / MRv2 | 在 CUDA Graph 回放前守卫注意力元数据地址，防止地址变化时的非法内存访问。 |

### RFC 与提案

| Issue | 焦点 | 要点 |
|-------|-------|------------|
| **#38175** | ViT 完整 CUDA Graph | 为多模态模型（Qwen3-VL、Kimi K2.5、GLM-V）中的 Vision Transformer 前向传播捕获 CUDA Graph，降低多模态边界处的 CPU 开销。 |
| **#77119** | ModelRunner V2 中 CUDA Graph 生命周期 | 建议将 CUDA Graph 重新捕获视为一等公民的生命周期事件，支持弹性 EP、热重载和多校准运行。 |
| **#68546** | RL Rollout 准入控制 | RL  rollout 批次在 KV 压力下的自适应准入——与 vLLM × RL 流水线相关。 |
| **#71666** | 细粒度并行 | 允许 TP/PCP/DCP 尺寸按层变化（如 Helix attention 的 TP rank 少于 MLP）。 |

### 内存与 KV 卸载

- **#77160** — 跟踪 OffloadingConnector 零开销：目标是空闲且无缓存命中时影响接近零。
- **#76227** — 统一存储准入 RFC：在多轮/Agent 轨迹上，准入策略比驱逐策略更关键；在 4× CPU tier 的 Mooncake 轨迹上评估。
- **#61886** — 面向 `canonical_layout=true` 的 TP 无感知 KV 卸载跟踪器，支持跨 TP 尺寸的 KV 共享。
- **#68903** — 支持 **Mooncake Store SSD 卸载**跨编码器图像嵌入，避免从 SSD 或共享 Store 内存恢复时的重计算。

---

## 5. 稳定性与回归

### 高严重性

| Issue | 描述 | 状态 |
|-------|-------------|--------|
| **#77749** | **Qwen4-35B-A3B BF16 视觉理解结果错误**，即使在纯色图像上也是如此，而 Transformers 运行正常。影响 `0.36.0rc1.dev591` 和 `0.36.0rc1.dev832`。 | **Open**，6 条评论 |
| **#36802** | **Tesla T4 共享内存耗尽**：Triton 报 `OutOfResources: shared memory, Required: 81920, Hardware limit: 65536`。变通方案：减小块大小或 `num_stages`。 | **Open**，9 条评论 |
| **#78218** | **P2P KV 卸载查找滞后 bug**：迟到的查找答案被应用到下一轮，而该轮次的获取请求永远得不到服务（对称 P2P，仅 CPU 可复现）。 | **Open**，5 条评论 |

### 中等严重性

| Issue | 描述 | 修复 PR？ |
|-------|-------------|---------|
| **#78323** / **#78346** | 调度器 bug：将 KV 加载调度到其阻塞的异步加载之前。仅在 `kv_load_failure_policy="recompute"` 时触发。 | 修复 PR：#78346 |
| **#75621** | `merge_attn_states` 后端（Triton vs. torch 回退）在双空分区和 NaN/-inf LSE 对上存在分歧。 | 尚无修复 PR |
| **#44575** | Triton 统一注意力滑动窗口循环在窗口起始未对齐 tile 时多迭代一个 tile。 | 尚无修复 PR |
| **#78335** / **#78337** | KV 卸载文件系统 worker 在空闲后仍持有最后一个可调用对象，使传输任务保持存活。 | 修复 PR：#78337 |
| **#75510** / **#75512** | 使用 `VLLM_USE_EXPERIMENTAL_PARSER_CONTEXT=1` 时，空/失败生成导致 `ParsableContext` 崩溃。 | 修复 PR：#75512 |
| **#77692** | FlashAttention 2 DCP 上下文中，当分块 prefill 包含长提示词块 + 新提示词时崩溃或返回错误 logprobs。 | 尚无修复 PR |

### 低严重性 / 杂项

| Issue | 描述 |
|-------|-------------|
| **#72417** | `ty`（mypy 替代品）强制检查清理——可能在插件中暴露新的类型错误。 |
| **#78218** | 调度器 `schedule` 方法中的调度风险点（#77706）。 |

---

## 6. 对应用开发者的意义

### 立即采取的行动

1. **多模态服务团队（Qwen3-VL、Kimi K2.5、GLM-V）**：密切关注 #38175。完整的 ViT CUDA Graph 支持将实质性降低视觉密集型工作负载的 prefill 延迟。订阅该 RFC 以影响设计方向。

2. **Agent / 多轮部署场景**：会话感知 KV 提示 RFC（#52113）和统一存储准入工作（#76227）直接相关。如果您运行长 system/tool 前缀或子 Agent 模式，这些变更可能解锁显著的 prefix-cache 命中率提升。请考虑向作者提供轨迹数据。

3. **生产环境中使用 V1 且长提示词（100k+ tokens）的用户**：#57413 记录了一个生产案例，移除 `max_num_partial_prefills` 后导致 TTFT 回归。如果您有遥测数据，作者正在征集以恢复该配置项。

4. **Vulkan 兴趣群体**：如果在非 NVIDIA 硬件上部署，Vulkan RFC（#21182）是表达需求的地方。虽处于早期阶段，但社区兴趣浓厚。

### 持续关注

- **Rust 前端功能对等**：LoRA 按需解析（#76842）和 trace 回放 `/inference/v1/generate`（#77500）正在合并——Rust 前端用户应测试这些功能。
- **Mooncake KV 卸载**：今日多条 PR 提升了正确性（#78247、#78042）和性能（#78249）。如果您运行 Mooncake，这些 PR 合并后值得 backport。
- **RL 服务**：RL rollout 准入 RFC（#68546）是 vLLM × RL 流水线目前最具体的设计——强化学习基础设施团队应积极参与。

### 已知的临时应对方案

- **Qwen4 视觉模型 BF16 精度问题**：在 #77749 解决前，使用 Transformers 或等待修复。不要在生产环境中部署 `Qwen4-35B-A3B` BF16 模式。
- **Tesla T4 共享内存**：遇到 Triton 内核 OOM 时，减小块大小或 `num_stages`。
- **FlashAttention 2 + 分块 prefill + DCP**：在 #77692 修复前，避免在同一 DCP 上下文中混合长提示词分块 prefill 与新提示词。

---

*日报数据来源：vLLM GitHub，2026-12-28。所有链接指向 `https://github.com/vllm-project/vllm`。*

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. Let me carefully translate this while following all the rules:

1. Output ONLY the translation - no preamble or explanation
2. Preserve Markdown structure exactly
3. Keep URLs, code spans, numbers, dates verbatim
4. Keep project names, repository slugs, usernames, version tags, file paths, API/config identifiers in original form
5. Use natural technical Chinese register

Let me translate section by section:

**Title**: SGLang Daily Digest — 2026-12-28

**Today's Highlights**: 
SGLang 今天的发展活动以多后端稳定性为核心。一项关键的调度器重构（#62264）简化了 KV 启动阶段和两阶段回缩，而影响 Blackwell（SM120）、ROCm（gfx1200）和 Apple Silicon MPS 的多个 bug 已报告并正在处理中。HiCache/Mooncake 管道优化（#61156）进入 review 阶段，MLA 主机池的延迟优化有望带来收益。

Wait, let me reconsider the register. This should be natural technical Chinese for a Chinese developer newsletter. Let me translate more carefully:

**SGLang 每日简报 — 2026-12-28**

**今日要点**

SGLang 今日的开发活动以多后端稳定性为核心。一项关键的调度器重构（#62264）简化了 KV 启动阶段和两阶段回缩逻辑，同时影响 Blackwell（SM120）、ROCm（gfx1200）和 Apple Silicon MPS 的多个 bug 已报告并正在处理中。HiCache/Mooncake 管道优化（#61156）进入评审阶段，MLA 主机池的延迟优化有望带来收益。

Let me continue with the rest of the content carefully, maintaining the technical Chinese register and preserving all markdown structure.
</think>


# SGLang 每日简报 — 2026-12-28

## 今日要点

SGLang 今日的开发活动以多后端稳定性为核心。一项关键的调度器重构（#62264）简化了 KV 启动阶段和两阶段回缩逻辑，同时影响 Blackwell（SM120）、ROCm（gfx1200）和 Apple Silicon MPS 的多个 bug 已报告并正在处理中。HiCache/Mooncake 管道优化（#61156）进入评审阶段，MLA 主机池的延迟优化有望带来收益。

---

## Releases & Breaking Changes

过去 24 小时内无版本发布。

---

## New Model & Hardware Support

| 范围 | 详情 | PR/Issue |
|-------|--------|----------|
| **NPU** | 新增 GLM-5.4 MXFP8  cookbook 配方及部署教程，覆盖 Ascend 950PR 和 950DT（单机 TP8、双机 1P1D、共置 TP16） | [#61387](https://github.com/sgl-project/sglang/pull/61387), [#61384](https://github.com/sgl-project/sglang/pull/61384) |
| **NPU** | Docker、CI 和 release workflow 中的 kernel tag 统一升至 `2026.12.0.post11` | [#62273](https://github.com/sgl-project/sglang/pull/62273) |
| **Apple Silicon** | RFC 提议采用 Torch 托管的 SRT 路径，通过导出的 whole-model MLX 区域实现 Apple Silicon serving 重构 | [#32321](https://github.com/sgl-project/sglang/issues/32321) |
| **Moore Threads (MUSA)** | 路线图 issue 仍开放，尚未支持 MUSA GPU 一级接入 | [#16565](https://github.com/sgl-project/sglang/issues/16565) |
| **Cambricon MLU** | 后端支持路线图追踪中 | [#45615](https://github.com/sgl-project/sglang/issues/45615) |

---

## Performance & Optimization

### 已合入 / 评审中

| 领域 | 描述 | PR/Issue | 影响 |
|------|-------------|----------|--------|
| **HiCache + Mooncake** | 管道原生 Mooncake KV 和索引读取，重叠 MLA 主机池延迟 | [#61156](https://github.com/sgl-project/sglang/pull/61156) | 减少缓存命中时每批次读取开销 |
| **Scheduler** | 简化 KV 启动阶段和两阶段回缩；由 `ChainAllocator.storage` 合出统一 `(plan, sized)` | [#62264](https://github.com/sgl-project/sglang/pull/62264) | 降低跨阶段协调开销 |
| **NPU DSpark** | 将 ring commit-inject layout 熔合为单次 Triton launch（11-kernel PyTorch 链 → 1 kernel） | [#60196](https://github.com/sgl-project/sglang/pull/60196) | SWA ring 路径延迟显著降低 |
| **AMD Muse Spark** | 在 engine 初始化时预编译 `_align_scatter_kernel`，消除 ROCm 上首次请求 9 秒以上的卡顿 | [#62271](https://github.com/sgl-project/sglang/pull/62271) | 消除 serving 时的编译卡顿 |
| **Ascend MoE** | 当 NZ weights 可用时，将 A3 W8A8 GMM、SwiGLU 和量化熔合为单一 kernel | [#53666](https://github.com/sgl-project/sglang/pull/53666) | Ascend NPU 吞吐量提升 |
| **Intel BF16 GEMM** | 对 Xeon CPU 上的 `Qwen3-VL-Embedding-2B` 采用 L2 感知的均衡 2D 分区 | [#61208](https://github.com/sgl-project/sglang/pull/61208) | CPU 推理的 embedding 性能优化 |
| **Memory Pool** | 将 DSA compress-tail buffers 分配在 KV memory-saver 区域下，防止潜在泄漏 | [#52538](https://github.com/sgl-project/sglang/pull/52538) | 可靠性提升 |

### 追踪中 / 进行中

| 领域 | 描述 | Issue |
|------|-------------|-------|
| **Blackwell SM120** | RTX PRO 6000 Blackwell 性能表征；识别不同 GPU 变体的 kernel 设置和服务配置 | [#60660](https://github.com/sgl-project/sglang/issues/60660) |
| **HiCache Linker** | Load-back 和 backup 性能优化追踪 | [#53712](https://github.com/sgl-project/sglang/issues/53712) |
| **Prefetch SSD KV** | RFC：将 SSD KV 读取从 batch forward 移至 request-queue 阶段 | [#45128](https://github.com/sgl-project/sglang/issues/45128) |
| **Diffusion Cold Start** | 目标：将 diffusion 模型的冷启动从约 80s 降至约 20s | [#51383](https://github.com/sgl-project/sglang/issues/51383) |

---

## Stability & Regressions

### 高严重性

| Bug | 描述 | Issue | 修复 PR |
|-----|-------------|-------|--------|
| **KDA Prefill Deadlock** | KDA prefill kernel 中的竞态条件导致死锁 | [#61960](https://github.com/sgl-project/sglang/issues/61960) | — |
| **GLM-5.4 NVFP4 + PP + CUDA Graph** | GB300 pipeline-parallel 场景下，开启 decode CUDA graphs 后上下文超过约 4K 时输出乱码；eager decode 正常 | [#61988](https://github.com/sgl-project/sglang/issues/61988) | — |
| **DP Attention Hang** | 当一个 rank 回放 prefill CUDA graph 而另一 rank 对接近 `--cuda-graph-max-seq-len-prefill` 的 prompts 运行时 eager 时，服务器挂起 | [#62047](https://github.com/sgl-project/sglang/issues/62047) | — |

### 中等严重性

| Bug | 描述 | Issue | 修复 PR |
|-----|-------------|-------|--------|
| **Apple Silicon KV Aliasing** | MPS 上 KV buffer 错误别名，导致贪婪请求重复写入前一步 decode 的槽位 | [#59145](https://github.com/sgl-project/sglang/pull/59145) | 开放中 |
| **NGRAM OOM** | 首次 11 个请求同时 decode 且使用 `--speculative-algorithm NGRAM` 时服务器 OOM 退出 | [#62188](https://github.com/sgl-project/sglang/issues/62188) | — |
| **MoE Tail Columns Dropped** | `zero_experts_compute_triton` 在 `hidden_dim % 256 != 0` 时静默丢弃尾列 | [#56394](https://github.com/sgl-project/sglang/issues/56394) | — |
| **Compressed-Tensors FP8 Restore** | compressed-tensors 的 per-channel FP8 weights 在 weight update 前无法正确恢复 | [#61260](https://github.com/sgl-project/sglang/pull/61260) | 开放中 |
| **AMD Bit-Exactness** | `test_glm_fp32_weights_bit_exact_on_rocm` 在 gfx1200 上大批量时失败 | [#58802](https://github.com/sgl-project/sglang/issues/58802) | — |

### 较低严重性 / 次要

| Bug | 描述 | Issue |
|-----|-------------|-------|
| **Scheduler Quadratic Work** | `ignore_eos` 请求的 prefill 准入具有二次复杂度 | [#62087](https://github.com/sgl-project/sglang/issues/62087) |
| **Router Sequence Counting** | `/v1/completions` passthrough 中，`sgl-router` 将 text batch 计为一个序列 | [#62086](https://github.com/sgl-project/sglang/issues/62086) |
| **Streaming ID Mismatch** | 流式 `/v1/completions` 可能将一个 prompt 的 ID 与另一 prompt 的 routed experts 配对 | [#62105](https://github.com/sgl-project/sglang/issues/62105) |
| **DSpark Non-Determinism** | 验证步骤中未遵守确定性推理 seed | [#62230](https://github.com/sgl-project/sglang/pull/62230) | 开放中 |

---

## What This Means for Application Developers

1. **Blackwell 用户**：若在 pipeline-parallel GB300 部署中遇到长上下文输出乱码，可在 #61988 修复前通过禁用 decode CUDA graphs（`--disable-decode-cuda-graph`）作为临时方案。

2. **Apple Silicon 部署者**：KV 别名 bug（#59145）影响 MPS 推理；若观察到贪婪请求重复输出错误结果，修复 PR #59145 等待合入中。

3. **AMD ROCm 运维者**：Muse Spark 编译卡顿修复（#62271）即将合入，将消除新 prompt-length 类别首次请求时 9 秒以上的延迟。

4. **NPU 运维者**：Ascend 950PR/950DT 用户现已可参照新的 GLM-5.4 MXFP8  cookbook 配方进行生产部署。

5. **多节点 TP/PP 用户**：调度器重构（#62264）和 weight-cache barrier timeout 修复（#58991）提升了大规模部署的可靠性；使用 remote instance loading 时请确保 NCCL timeout 配置合理。

6. **HiCache 用户**：若使用 `write_back` 策略，请注意 #46952 中记录的已知调度器阻塞行为；即将到来的 HiCache/Mooncake 管道优化（#61156）将进一步降低延迟。

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to:

1. Translate all the text while preserving the Markdown structure
2. Keep URLs, PR numbers, code, technical terms, and identifiers in their original form
3. Use natural technical Chinese appropriate for a developer newsletter
4. Output only the translation, no preamble or explanation

Let me translate section by section:

**1. Today's Highlights**
- "The project continues aggressive backend optimization with two significant performance-focused releases" - 项目持续推进激进的后端优化，本日有两个重要的性能向版本发布
- "opt-in BF16 activation path" - 可选的BF16激活路径
- "landed in b13733" - 已合入b13733
- "for Qwen3.5+ models on compatible hardware" - 在支持硬件上支持Qwen3.5及更新模型
- "Meanwhile" - 与此同时
- "SYCL backend saw its third consecutive daily fix" - SYCL后端迎来了连续第三个每日修复
- "addressing non-contiguous tensor inputs" - 解决非连续张量输入问题
- "Vulkan gained missing IQ2/IQ3 quantized matvec kernels" - Vulkan新增了缺失的IQ2/IQ3量化矩阵向量积内核

**2. Releases & Breaking Changes**
- "No CLI/API breaking changes reported in the last 24h" - 过去24小时内无CLI/API层面的破坏性变更报告

**3. New Model & Hardware Support**
- "hardware support" - 硬件支持
- "Ascend NPU" - Ascend NPU（昇腾NPU）
- "kernel build support" - 内核构建支持
- "enables Qwen3.5's gated delta net layers on Huawei NPUs" - 实现了在华为昇腾NPU上运行Qwen3.5的门控Delta网络层


- "AVX2-equivalent SIMD" - 等效于AVX2的SIMD
- "repack kernels" - 重打包内核
- "avoids per-subblock nibble shuffles" - 避免逐子块半字节混洗
- "unpacks 6-bit scales/mins in 256-bit SIMD" - 在256位SIMD中解包6位缩放因子和最小值
- "up to ~2× speedup" - 最高约2倍加速
- "Westmere-era AVX2 CPUs" - Westmere时代的AVX2处理器
- "strided batched GEMM for MUL_MAT broadcast" - MUL_MAT广播的跨步批处理GEMM
- "eliminates per-matrix cublasGemmEx calls" - 消除逐矩阵的cublasGemmEx调用
- "when batch pointers lack 16-byte alignment" - 当批处理指针缺乏16字节对齐时
- "skinny BF16/F16/F32 matrices with few columns" - 列数较少的窄BF16/F16/F32矩阵
- "MMVF (4 bytes/thread)" - MMVF（每线程4字节）
- "to address underutilization on narrow matrices" - 解决窄矩阵上的利用不足问题
- "Refactored MMVQ kernel configuration system" - 重构了MMVQ内核配置系统
- "Template-parameter system for per-architecture, per-quant-type, per-batch-size tuning" - 针对不同架构、量化类型和批处理大小的模板参数调整系统
- "eases future kernel optimization PRs" - 简化后续内核优化PR的提交流程
- "Conv window fusion for recurrent layers" - 循环层的卷积窗口融合
- "when state is cache-resident" - 当状态驻留缓存时
- "Processes 32–64 token chunks" - 处理32-64个token块
- "instead of stepping token-by-token" - 而非逐token逐步处理
- "fused CONCAT + CPY + SSM_CONV + SILU" - 融合操作：CONCAT + CPY + SSM_CONV + SILU
- "Same-device tensor copies via memcpy" - 通过memcpy实现同设备张量复制
- "instead of backend round-trip" - 而非后端往返
- "Grouped split-KV decode kernel" - 分组split-KV解码内核
- "Seven Q heads in Qwen2.5-7B previously read/converted the same KV head seven times" - Qwen2.5-7B的7个Q头此前需读取/转换同一KV头7次
- "now shared" - 现已共享

**5. Stability & Regressions**
- "Severity" - 严重程度
- "Issue" - 问题
- "Backend" - 后端
- "Status" - 状态
- "Notes" - 备注
- "Regression" - 性能回退
- "since mid-2026" - 自2026年中
- "appears specific to" - 似乎特定于
- "Segfault during speculative decoding" - 推测解码期间的段错误
- "with Llama-3.1-405B + 8B draft" - 配合Llama-3.1-405B + 8B草稿模型
- "Crashes only when both models are on the same device" - 仅当两模型在同一设备时触发
- "affects" - 影响
- "root cause likely" - 根本原因可能是
- "quantized integer path" - 量化整数路径
- "affects many quant types" - 影响多种量化类型
- "illegal memory access" - 非法内存访问
- "on sm_89" - 在sm_89架构上
- "Reproduced on" - 在以下版本上复现
- "Garbage output at long context" - 长上下文下输出乱码
- "Immediate EOS on first token" - 首个token后立即生成EOS
- "Corruption in prefill" - 预填充阶段的损坏
- "Flash attention output shrinks" - Flash attention输出数值萎缩
- "with large ubatch" - 使用大批次时
- "half-precision accumulator" - 半精度累加器

**6. What This Means for Application Developers**
- "Takeaway" - 要点
- "Detail" - 详情
- "Upgrade CUDA builds if on nvcc ≤12.6" - 若使用nvcc ≤12.6，请升级CUDA构建
- "The unroll bug workaround" - unroll bug变通方案
- "Affects GEMM kernel correctness" - 影响GEMM内核正确性
- "on older toolchains" - 在旧工具链上
- "Recompile or use pre-built binaries" - 重新编译或使用预编译二进制
- "built with CUDA ≥12.8" - 使用CUDA ≥12.8编译
- "BF16 activations are available" - BF16激活可用
- "for Qwen3.5+" - 面向Qwen3.5及更新版本
- "Pass --act-type bf16 to llama-cli/llama-server" - 向llama-cli/llama-server传入--act-type bf16
- "on BF16-capable GPUs" - 在支持BF16的GPU上
- "Expected throughput improvement" - 预期吞吐量提升
- "with maintained accuracy" - 精度保持
- "AVX2 CPU users benefit from new q4_K repack" - AVX2 CPU用户受益于新的q4_K重打包
- "If running quantized models on pre-AVX512 x86-64" - 若在pre-AVX512 x86-64上运行量化模型
- "e.g., older Xeon Scalable, Ryzen 1000/2000 series" - 例如老款Xeon Scalable、Ryzen 1000/2000系列
- "The new kernels provide substantial GEMM speedups" - 新内核提供显著的GEMM加速
- "Avoid speculative decoding with very large models on mixed CPU/GPU" - 避免在CPU/GPU混合环境下对超大模型使用推测解码
- "remains unfixed" - 仍未修复
- "Vulkan users on Adreno 6xx" - Adreno 6xx上的Vulkan用户
- "test before production" - 生产前请测试
- "Wrong results from unverified 8-bit storage usage" - 未经检验的8位存储使用导致结果错误
- "Verify outputs against a CPU or CUDA baseline" - 请与CPU或CUDA基准对照验证输出
- "SYCL backend is stabilizing" - SYCL后端正在趋于稳定
- "Three consecutive fixes for non-contiguous tensor handling" - 连续三个修复解决了非连续张量处理问题
- "Intel GPU users should see improved reliability" - Intel GPU用户将看到可靠性提升
- "Server API" - Server API
- "allow missing type in assistant messages" - 允许assistant消息中缺少type字段
- "improving OpenAI-compatible API robustness" - 提升OpenAI兼容API的健壮性

Now translating the entire document carefully into Simplified Chinese.
</think>


# llama.cpp Digest — 2026-12-28

## 1. 今日要点

项目持续推进激进的后端优化，本日有两个重要的性能向版本发布：一项**可选的 BF16 激活路径**（`--act-type bf16`）已在 b13733 合入，适用于 Qwen3.5/Qwen3.5-MoE 及更新模型；另一个**CUDA nvcc ≤12.6 unroll 变通方案**（b13734）修复了旧版编译器中的 unroll bug，影响了 GEMM 内核的正确性。与此同时，SYCL 后端迎来了连续第三个每日修复，解决了 ARGMAX/CROSS_ENTROPY_LOSS 操作中的非连续张量输入问题，而 Vulkan 也补齐了 IQ2/IQ3 量化矩阵向量积的内核实现。

---

## 2. 版本发布与破坏性变更

| Commit | 变更 | PR |
|--------|------|-----|
| `b13733` | **BF16 激活可选支持**（`--act-type bf16`）：面向 Qwen3.5/Qwen3.5-MoE 及未来模型；需设备具备原生 BF16 支持 | [#33975](https://github.com/ggml-org/llama.cpp/pull/33975) |
| `b13734` | **CUDA nvcc ≤12.6 unroll 变通方案**：在 `if constexpr` 和 `#pragma unroll` 之间插入 `(void)0;` 空语句，防止 cudafe++ 错误地省略循环展开指令 | [#36042](https://github.com/ggml-org/llama.cpp/pull/36042) |
| `b13735` | 采样热路径优化：在可行时直接从 logits 取 top-k 候选，避免不必要的 logits 复制 | [#32458](https://github.com/ggml-org/llama.cpp/pull/32458) |
| `b13729` | Vulkan：新增 IQ2_XXS、IQ2_XS、IQ2_S、IQ3_XXS、IQ3_S、IQ4_NL 的 `mmvq` 内核 | [#34121](https://github.com/ggml-org/llama.cpp/pull/34121) |

过去 24 小时内无 CLI/API 层面的破坏性变更报告。

---

## 3. 新模型与硬件支持

| 类别 | 详情 |
|------|------|
| **BF16 激活** | 新增 `--act-type bf16` 标志位（llama 二进制）；当前面向在兼容硬件上运行的 Qwen3.5 和 Qwen3.5-MoE 架构 |
| **Ascend NPU** | PR [#34803](https://github.com/ggml-org/llama.cpp/pull/34803) 新增 AscendC 内核构建支持及 GDN（`GGML_OP_GATED_DELTA_NET`）算子——现已可在华为 Ascend 910B/310P 上运行 Qwen3.5 的门控 Delta 网络层 |
| **LoongArch64 LASX** | 为 loongarch64 架构新增等效于 AVX2 的 SIMD 重打包内核，支持 Q4_0、Q4_1、Q4_K、IQ4_NL、IQ4_XS、MXFP4、NVFP4（[#32056](https://github.com/ggml-org/llama.cpp/pull/32056)） |
| **OLMoE** | PR [#36088](https://github.com/ggml-org/llama.cpp/pull/36088) 修复模型转换过程中 `rms_norm_eps` 和 `clip_qkv` 的处理逻辑 |

---

## 4. 性能与优化

### 已合入（过去 24h 合并）

| 领域 | 优化内容 | 效果 | PR |
|------|---------|------|-----|
| **CPU（AVX2）** | 新增 `q4_K_8x4` 和 `q8_K_4x4` 重打包内核，面向非 AVX512 的 x86-64 平台 | 避免逐子块半字节混洗；在 256 位 SIMD 中解包 6 位缩放因子和最小值；在 Westmere 时代 AVX2 CPU 上最高可达 **~2 倍加速** | [#35890](https://github.com/ggml-org/llama.cpp/pull/35890) |
| **CUDA GEMM** | MUL_MAT 广播的跨步批处理 GEMM | 当批处理指针缺乏 16 字节对齐时，不再为每个矩阵单独调用 `cublasGemmEx` | [#35989](https://github.com/ggml-org/llama.cpp/pull/35989) |
| **CUDA GEMM** | 列数较少的窄 BF16/F16/F32 矩阵专用 `mul_mat` 内核 | 使用 MMVF（每线程 4 字节）解决窄矩阵上的 GPU 利用不足问题 | [#36014](https://github.com/ggml-org/llama.cpp/pull/36014) |
| **CUDA（配置）** | 重构 MMVQ 内核配置系统 | 引入模板参数系统，按架构、量化类型、批处理大小分别调优——便于后续内核优化 PR 的提交 | [#36068](https://github.com/ggml-org/llama.cpp/pull/36068) |
| **SYCL** | 循环层（Qwen3.5+）的卷积窗口融合，当状态驻留缓存时生效 | 处理 32–64 个 token 块而非逐 token 逐步处理；融合 CONCAT + CPY + SSM_CONV + SILU | [#35866](https://github.com/ggml-org/llama.cpp/pull/35866) |
| **SYCL** | 同设备张量复制改用 `memcpy` | 避免后端往返开销 | [#35865](https://github.com/ggml-org/llama.cpp/pull/35865) |
| **CPU GQA** | F16 KV 在 ggml-cpu 上的分组 split-KV 解码内核 | Qwen2.5-7B 的 7 个 Q 头此前需读取/转换同一 KV 头 7 次，现已共享 | [#35128](https://github.com/ggml-org/llama.cpp/pull/35128) |

### 进行中（open PRs）

- **Vulkan i915 20s 超时修复**（[#32516](https://github.com/ggml-org/llama.cpp/pull/32516)）：针对旧款 Intel 集成显卡上 DRM_I915_REQUEST_TIMEOUT 取消导致的输出损坏问题，使用 `flops_cap` 限制提交时长。
- **CUDA KV pinned memory**（[#35384](https://github.com/ggml-org/llama.cpp/pull/35384)）：将稀疏注意力 K/V 保留在 `--kv-offload-dir` 的 pinned memory 中，GPU 直接原地读取，避免一次往返拷贝。
- **HIP/Hexagon ARGSORT**（[#35017](https://github.com/ggml-org/llama.cpp/pull/35017)）：使用 HVX 的双调排序作为非 2 的幂行数回退方案——对 MoE 路由器性能有显著影响。

---

## 5. 稳定性与回退

| 严重程度 | 问题 | 后端 | 状态 | 备注 |
|----------|------|------|------|------|
| **🔴 严重** | [#23577](https://github.com/ggml-org/llama.cpp/issues/23577) — Qwen3.6 27B 使用 MTP 时，长对话后输出重复的 `////` token | CUDA | 开放中（36 条评论） | 自 2026 年中开始出现性能回退；似乎仅影响 IQ4_XS 量化 |
| **🔴 严重** | [#9949](https://github.com/ggml-org/llama.cpp/issues/9949) — Llama-3.1-405B + 8B 草稿模型使用推测解码时出现段错误 | CUDA/CPU | 开放中（18 条评论） | 405B 单独运行无问题；仅在草稿模型与主模型共置时触发段错误 |
| **🟠 高** | [#31509](https://github.com/ggml-org/llama.cpp/issues/31509) — Vulkan：Radeon 680M（RADV REMBR）随机出现全 NaN logits，禁用整数点积后恢复 | Vulkan | 开放中（10 条评论） | 影响 b10343 以来的构建版本；根本原因可能在量化整数路径 |
| **🟠 高** | [#35219](https://github.com/ggml-org/llama.cpp/issues/35219) — Vulkan shader 使用 8 位存储但未检查 `storageBuffer8BitAccess`，在 Adreno 6xx（Turnip）上结果错误 | Vulkan | 开放中（9 条评论） | Turnip 仅在 a7xx 以上版本暴露该特性；影响多种量化类型 |
| **🟠 高** | [#36037](https://github.com/ggml-org/llama.cpp/issues/36037) — sm_89 上 `launch_fattn<128,1,8,__half2,__half2>` 出现 CUDA Xid 13 / 非法内存访问，nemotron_h_moe 触发 | CUDA | 开放中（3 条评论） | CUDA 12.4 和 13.5 上均可复现；影响 flash attention 内核调度 |
| **🟡 中** | [#30884](https://github.com/ggml-org/llama.cpp/issues/30884) — gfx1201（RDNA4）长上下文时 flash attention 输出乱码，首个 token 后立即生成 EOS | HIP | 开放中（9 条评论） | 预填充阶段损坏；head_dim 256（Qwen3.8-27B） |
| **🟡 中** | [#35562](https://github.com/ggml-org/llama.cpp/issues/35562) — 长上下文大批次（ubatch）时 CUDA flash attention 输出数值萎缩 | CUDA | 开放中（4 条评论） | Muse Glimmer 1.5 30B IQ4_XS 受影响；Qwen4 35B-A3B 几乎不受影响 |
| **🟢 已修复** | [#29418](https://github.com/ggml-org/llama.cpp/issues/29418) — 使用 tensor split 的 MTP 时 vulkan.cpp 中触发 `GGML_ASSERT(neq0 == HSK)` | Vulkan | **已关闭** | — |
| **🟢 已修复** | [#34186](https://github.com/ggml-org/llama.cpp/issues/34186) — RDNA3 上 head size 256 + GQA 8 时 HIP flash attention 输出 NaN | HIP | **已关闭** | — |
| **🟢 已修复** | [#35537](https://github.com/ggml-org/llama.cpp/issues/35537) — SYCL：多个算子在非连续输入上中止或结果错误 | SYCL | **已关闭**（已合并 [#35770](https://github.com/ggml-org/llama.cpp/pull/35770)） | 影响 ARGMAX、CROSS_ENTROPY_LOSS、ARGSORT 及多个一元算子 |

---

## 6. 对应用开发者的建议

| 要点 | 详情 |
|------|------|
| **若使用 nvcc ≤12.6，请升级 CUDA 构建** | b13734 中的 unroll bug 变通方案影响了旧版工具链上的 GEMM 内核正确性；请重新编译或使用以 CUDA ≥12.8 构建的预编译二进制 |
| **Qwen3.5+ 可使用 BF16 激活** | 在支持 BF16 的 GPU（CUDA Ampere+、ROCm CDNA2+）上运行时，向 llama-cli/llama-server 传入 `--act-type bf16`；预期可在保持精度的同时提升吞吐量 |
| **AVX2 CPU 用户受益于新的 q4_K 重打包** | 若在 pre-AVX512 x86-64 平台（如老款 Xeon Scalable、Ryzen 1000/2000 系列）上运行量化模型，[#35890](https://github.com/ggml-org/llama.cpp/pull/35890) 中的新内核可为 Q4_K 带来显著的 GEMM 加速 |
| **避免在 CPU/GPU 混合环境下对超大模型使用推测解码** | [#9949](https://github.com/ggml-org/llama.cpp/issues/9949) 仍未修复；405B + 8B 草稿模型组合会崩溃 |
| **Adreno 6xx 上的 Vulkan 用户：生产前请测试** | 未经检验的 8 位存储使用导致结果错误（[#35219](https://github.com/ggml-org/llama.cpp/issues/35219)）；请与 CPU 或 CUDA 基准对照验证输出 |
| **SYCL 后端正在趋于稳定** | 连续三个修复解决了非连续张量处理问题（[#35716](https://github.com/ggml-org/llama.cpp/pull/35716)、[#35866](https://github.com/ggml-org/llama.cpp/pull/35866)、[#35770](https://github.com/ggml-org/llama.cpp/pull/35770)）；Intel GPU 用户将看到可靠性提升 |
| **Server API**：assistant 消息允许缺少 `type` 字段 | PR [#32150](https://github.com/ggml-org/llama.cpp/pull/32150) 增强了对可选 `role` type 字段缺失情况的容错处理，提升了 OpenAI 兼容 API 的健壮性 |

---

*本 Digest 基于 2026-12-28 [ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp) 的公开 GitHub 活动生成。*

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

<think>The user wants me to translate a GitHub digest report for Ollama from English into Simplified Chinese. Let me follow the detailed style guide and translate all the content carefully.

Key rules to follow:
1. Output ONLY the translation - no preamble, no explanation, no markdown fences
2. Preserve Markdown structure exactly: headings, tables, lists, etc.
3. Keep URLs, numbers, dates, code spans, version tags verbatim
4. Keep project names, repository slugs, issue numbers as-is
5. Use natural technical Chinese - the register of a Chinese developer newsletter

Let me translate section by section:

Title: "Ollama Digest — 2026-12-28"
→ "Ollama 速报 — 2026-12-28"

Section 1: "Today's Highlights"
→ "今日要点"

Section 2: "Releases & Breaking Changes"
→ "版本发布与重大变更"

Section 3: "New Model & Hardware Support"
→ "新模型与硬件支持"

Section 4: "Performance & Optimization"
→ "性能与优化"

Section 5: "Stability & Regressions"
→ "稳定性与回归问题"

Section 6: "What This Means for Application Developers"
→ "对应用开发者的影响"

Let me now translate all the content carefully, maintaining the table structures and list formats.

For the tables, I need to translate content while keeping:
- Column headers
- URLs and issue numbers
- Status markers

Let me go through each section:

---

# Ollama Digest — 2026-12-28
→ # Ollama 速报 — 2026-12-28

## 1. Today's Highlights
→ ## 1. 今日要点

Ollama's activity on Dec 28 is dominated by three converging themes: ongoing hardening of tool-calling pipelines (escape-sequence decoding, grammar-constrained output for Gemma 4, concurrent tool-call ordering), scheduler and memory-management fixes for multi-model deployments, and the rollout of a refreshed app UI with agent mode behind a setting. No new releases were tagged in the last 24 hours.


→ 12月28日的开发活动围绕三个主题展开：持续强化 tool-calling 管道（转义序列解码、Gemma 4 语法约束输出、并发 tool-call 排序）、多模型部署的调度器和内存管理修复，以及在设置项后推出全新代理模式的 app UI。过去24小时内没有新的版本发布。

## 2. Releases & Breaking Changes
→ ## 2. 版本发布与重大变更

No releases tagged in the last 24 h. The following merged/in-progress PRs introduce behavioral changes worth noting:

过去24小时内没有新的版本发布。以下已合并或进行中的 PR 引入了值得关注的行为变更：

| Change | PR | Status |
|---|---|---|
| Prompt truncation now emits a `prompt_truncated` flag in API responses and a stderr warning in `ollama run` | [#20745](https://github.com/ollama/ollama/pull/20745) | OPEN |
| Models now receive the largest context that fits in memory by default, up to their maximum, instead of fixed 4k/32k/256k buckets | [#20883](https://github.com/ollama/ollama/pull/20883) | OPEN |
| `ollama run -x` uses a custom renderer that redraws only changed rows and handles streaming more efficiently | [#20987](https://github.com/ollama/ollama/pull/20987) | OPEN |
| Sensitive URLs, query strings, and home folders are redacted from server logs | [#20951](https://github.com/ollama/ollama/pull/20951) | OPEN |

| 变更内容 | PR | 状态 |
|---|---|---|
| Prompt 截断现在会在 API 响应中返回 `prompt_truncated` 标志，并在 `ollama run` 的 stderr 中输出警告 | [#20745](https://github.com/ollama/ollama/pull/20745) | OPEN |
| 模型现在默认获得在内存中能容纳的最大上下文（不超过其上限），而不是固定的 4k/32k/256k 分档 | [#20883](https://github.com/ollama/ollama/pull/20883) | OPEN |
| `ollama run -x` 使用自定义渲染器，仅重绘发生变化的行，streaming 处理效率更高 | [#20987](https://github.com/ollama/ollama/pull/20987) | OPEN |
| 服务器日志中对敏感 URL、查询字符串和用户目录进行脱敏处理 | [#20951](https://github.com/ollama/ollama/pull/20951) | OPEN |

## 3. New Model & Hardware Support
→ ## 3. 新模型与硬件支持

| Area | Detail | Ref |
|---|---|---|
| Vision models | Feature request for LLaMA 3.2 Vision (multi-modal) is now **closed** — indicating support is live or imminent | [#6972](https://github.com/ollama/ollama/issues/6972) |
| GPU — AMD ROCm | Radeon 890M (gfx1150, iGPU) continues to produce garbage output or GPU page faults on 0.40.6–0.40.7; working on 0.33.3. No fix PR yet. | [#19290](https://github.com/ollama/ollama/issues/19290) |
| GPU — NVIDIA Blackwell | RTX 50-series (Blackwell) running Typhoon OCR 1.5 3B produces deterministic degenerate output (`@` repeated). CPU and other vision models on same GPU work fine. | [#17687](https://github.com/ollama/ollama/issues/17687) |
| GPU — NVIDIA Laptop | RTX 3080 Ti Laptop (16 GB, sm_86) crashes with `CUDA error: an illegal memory access` on `muse-glimmer-1.5:30b` (IQ3_S) in 0.40.25 | [#20761](https://github.com/ollama/ollama/issues/20761) |
| Windows CUDA | Larger models crash on warmup with `0xc0000409` / `CUDA error: shared object initialization failed` after auto-update to 0.40.25 (regression from 0.40.21) | [#20755](https://github.com/ollama/ollama/issues/20755) |

| 领域 | 详情 | 参考 |
|---|---|---|
| 视觉模型 | LLaMA 3.2 Vision（多模态）功能请求已**关闭**——意味着支持已上线或即将上线 | [#6972](https://github.com/ollama/ollama/issues/6972) |
| GPU — AMD ROCm | Radeon 890M（gfx1150，集成显卡）在 0.40.6–0.40.7 上持续出现乱码或 GPU 页错误；0.33.3 版本正常。尚无修复 PR。 | [#19290](https://github.com/ollama/ollama/issues/19290) |
| GPU — NVIDIA Blackwell | RTX 50 系列（Blackwell）在运行 Typhoon OCR 1.5 3B 时产生确定的退化输出（重复 `@`）。同 GPU 上的 CPU 模式和视觉模型正常工作。 | [#17687](https://github.com/ollama/ollama/issues/17687) |
| GPU — NVIDIA 笔记本 | RTX 3080 Ti 笔记本（16 GB，sm_86）在 0.40.25 上运行 `muse-glimmer-1.5:30b`（IQ3_S）时崩溃，错误为 `CUDA error: an illegal memory access` | [#20761](https://github.com/ollama/ollama/issues/20761) |
| Windows CUDA | 大模型在预热阶段崩溃，出现 `0xc0000409` / `CUDA error: shared object initialization failed`，自动更新至 0.40.25 后触发（从 0.40.21 回归） | [#20755](https://github.com/ollama/ollama/issues/20755) |

## 4. Performance & Optimization
→ ## 4. 性能与优化

| Work Item | Detail | PR / Issue |
|---|---|---|
| **Dynamic context sizing** | `llama-server` now auto-selects the largest context that fits in VRAM, unloading other models if needed before failing. Replaces fixed VRAM-tier defaults. | [#20883](https://github.com/ollama/ollama/pull/20883) |
| **Small-GPU memory headroom** | Fixed `--fit` keeping only 1024 MiB free on a 4 GiB card, causing models to split across CPU/GPU. Now scales proportionally. | [#20116](https://github.com/ollama/ollama/pull/20116) |
| **MLX tokenizer BPE hashing** | `encodeBPEMerge` was hashing every merge candidate and reverse entry redundantly; fix in progress to eliminate per-token overhead. | [#20769](https://github.com/ollama/ollama/issues/20769) |
| **Embedding batch concurrency cap** | `/api/embed` now limits in-flight items to the runner's slot count so tokenization is also bounded by the semaphore. | [#20027](https://github.com/ollama/ollama/pull/20027) |
| **Registry connection health** | HTTP/2 pooled connections to the model registry now trigger a ping after 30 s of silence; unresponsive connections are retired so `ollama pull` doesn't hang. | [#19998](https://github.com/ollama/ollama/pull/19998) |
| **Prompt-cache invalidation fix** | Muse Glimmer's renderer injects `Current date: YYYY-MM-DD` in every prompt, busting KV-cache at midnight. PR strips the line when the system message already states the date. | [#20984](https://github.com/ollama/ollama/pull/20984) |
| **UTF-8 shell output** | Agent live-preview no longer shows replacement characters when a multibyte UTF-8 character is split across pipe-read chunks. | [#20985](https://github.com/ollama/ollama/pull/20985) |

| 工作项 | 详情 | PR / Issue |
|---|---|---|
| **动态上下文分片** | `llama-server` 现在自动选择 VRAM 能容纳的最大上下文，必要时卸载其他模型再失败。替代了固定的 VRAM 分层默认值。 | [#20883](https://github.com/ollama/ollama/pull/20883) |
| **小显存 GPU 内存余量** | 修复了 `--fit` 在 4 GiB 显卡上仅保留 1024 MiB 空闲的问题，导致模型被迫跨 CPU/GPU 分配。现在按比例缩放。 | [#20116](https://github.com/ollama/ollama/pull/20116) |
| **MLX tokenizer BPE 哈希** | `encodeBPEMerge` 对每个合并候选项和反向条目进行冗余哈希；正在修复以消除每 token 的开销。 | [#20769](https://github.com/ollama/ollama/issues/20769) |
| **Embedding 批并发上限** | `/api/embed` 现在限制在途请求数不超过 runner 的 slot 数，使 tokenization 也受信号量约束。 | [#20027](https://github.com/ollama/ollama/pull/20027) |
| **注册表连接健康检查** | 对模型注册表的 HTTP/2 连接池在静默 30 秒后触发 ping；无响应连接被回收，避免 `ollama pull` 挂起。 | [#19998](https://github.com/ollama/ollama/pull/19998) |
| **Prompt 缓存失效修复** | Muse Glimmer 的渲染器在每个 prompt 中注入 `Current date: YYYY-MM-DD`，导致午夜时 KV 缓存失效。PR 在系统消息已声明日期时删除该行。 | [#20984](https://github.com/ollama/ollama/pull/20984) |
| **UTF-8 Shell 输出** | Agent 实时预览不再在多字节 UTF-8 字符跨 pipe 读取块拆分时显示替换字符。 | [#20985](https://github.com/ollama/ollama/pull/20985) |

## 5. Stability & Regressions
→ ## 5. 稳定性与回归问题

| Severity | Issue | Status | Fix PR |
|---|---|---|---|
| 🔴 High | **Windows CUDA regression** — larger models crash on warmup (`0xc0000409`) since 0.40.25. Affects users auto-updated from 0.40.21. | [Issue #20755](https://github.com/ollama/ollama/issues/20755) | — |
| 🔴 High | **VRAM scheduler bug** — freed VRAM is invisible while another model stays loaded, causing eviction of `keep_alive: -1` models even when both would fit. Reproducible 3/3. | [Issue #20961](https://github.com/ollama/ollama/issues/20961) | — |
| 🔴 High | **RTX 3080 Ti Laptop crash** — `muse-glimmer-1.5:30b` (IQ3_S) hits illegal memory access on CUDA 13 bundled backend. | [Issue #20761](https://github.com/ollama/ollama/issues/20761) | — |
| 🟠 Medium | **MLX prefix-cache structured-output divergence** — cached prefix yields worse structured output than fresh evaluation for vision requests. | [Issue #20858](https://github.com/ollama/ollama/issues/20858) | — |
| 🟠 Medium | **Go SDK `ThinkValue` pass-by-value** — encoding a `ThinkValue` as a value (not pointer) in a map produces `{"Value":false}` instead of `false`, rejected by `ChatRequest`. | [Issue #20983](https://github.com/ollama/ollama/issues/20983) | [#20986](https://github.com/ollama/ollama/pull/20986) |
| 🟡 Low | **LFM2 escape sequences** — `\n` and other Python-style escapes in tool-call arguments arrive as two-character literal sequences. | [Issue #20962](https://github.com/ollama/ollama/issues/20962) | [#20963](https://github.com/ollama/ollama/pull/20963) |
| 🟡 Low | **DeepSeek V4.1 parser quadratic rescan** — streaming tool calls cause the parser to copy and re-scan the entire DSML block on each chunk. | [Issue #20957](https://github.com/ollama/ollama/issues/20957) | — |
| 🟡 Low | **Glimmer tool-call drops under concurrency** — namespaced tool calls disappear at implicit assistant-message boundaries under concurrent load. | [Issue #20965](https://github.com/ollama/ollama/issues/20965) | — |

| 严重程度 | 问题 | 状态 | 修复 PR |
|---|---|---|---|
| 🔴 高 | **Windows CUDA 回归** — 自 0.40.25 起大模型在预热阶段崩溃（`0xc0000409`）。影响从 0.40.21 自动更新的用户。 | [Issue #20755](https://github.com/ollama/ollama/issues/20755) | — |
| 🔴 高 | **VRAM 调度器 bug** — 释放的 VRAM 在另一模型保持加载时不可见，导致 `keep_alive: -1` 模型被驱逐，即使两者本可共存。可稳定复现（3/3）。 | [Issue #20961](https://github.com/ollama/ollama/issues/20961) | — |
| 🔴 高 | **RTX 3080 Ti 笔记本崩溃** — `muse-glimmer-1.5:30b`（IQ3_S）在 CUDA 13 捆绑后端上触发非法内存访问。 | [Issue #20761](https://github.com/ollama/ollama/issues/20761) | — |
| 🟠 中 | **MLX 前缀缓存结构化输出偏差** — 缓存的前缀在视觉请求中产生比全新推理更差的结构化输出。 | [Issue #20858](https://github.com/ollama/ollama/issues/20858) | — |
| 🟠 中 | **Go SDK `ThinkValue` 值传递问题** — 将 `ThinkValue` 以值（而非指针）编码到 map 中产生 `{"Value":false}` 而非 `false`，被 `ChatRequest` 拒绝。 | [Issue #20983](https://github.com/ollama/ollama/issues/20983) | [#20986](https://github.com/ollama/ollama/pull/20986) |
| 🟡 低 | **LFM2 转义序列** — tool-call 参数中的 `\n` 等 Python 风格转义序列被作为两字符字面量序列传递。 | [Issue #20962](https://github.com/ollama/ollama/issues/20962) | [#20963](https://github.com/ollama/ollama/pull/20963) |
| 🟡 低 | **DeepSeek V4.1 解析器二次重扫描** — streaming tool-call 导致解析器在每个 chunk 上复制并重新扫描整个 DSML 块。 | [Issue #20957](https://github.com/ollama/ollama/issues/20957) | — |
| 🟡 低 | **Glimmer 并发下 tool-call 丢失** — 带命名空间的 tool-call 在并发负载下的隐式 assistant 消息边界处消失。 | [Issue #20965](https://github.com/ollama/ollama/issues/20965) | — |

## 6. What This Means for Application Developers
→ ## 6. 对应用开发者的影响

1. **Structured-output reliability is improving.** Fixes for escape-sequence decoding (#20963), Go SDK `ThinkValue` marshaling (#20986), and Gemma 4 grammar-constrained tool calls (#20239) collectively reduce silent failures in agent pipelines that rely on tool calling.

2. **Context handling is getting smarter.** The dynamic context-sizing PR (#20883) means inference workloads that previously required manual `--ctx` tuning may now Just Work on multi-model servers. Monitor for the new `prompt_truncated` warning in `ollama run` (#20745) to detect when truncation occurs.

3. **Multi-model deployments need scrutiny on Windows.** The CUDA regression (#20755) and the VRAM scheduler bug (#20961) both cause unexpected model eviction on Windows. Until patched, consider pinning to 0.40.21 on Windows if you run multiple models concurrently, or explicitly manage `keep_alive` timeouts.

4. **Monitor your model registry pull latency.** The HTTP/2 health-check fix (#19998) should eliminate `ollama pull` hangs on stale connections, but if you run air-gapped or high-latency networks, pull operations may now fail faster and require retry logic.

5. **Agent-mode UI is landing.** The new app design (#20729) exposes agent capabilities behind a settings toggle. If you embed the Ollama app or wrap its CLI, expect changed rendering behavior for long streaming responses (#20987) and different UX flows for file/command workflows.

1. **结构化输出可靠性正在提升。** 转义序列解码修复（#20963）、Go SDK `ThinkValue` 序列化修复（#20986）以及 Gemma 4 语法约束 tool-call（#20239）共同降低了依赖 tool-calling 的 agent 管道中的静默失败率。

2. **上下文处理正在变得更智能。** 动态上下文分片 PR（#20883）意味着此前需要手动调整 `--ctx` 的推理工作负载在多模型服务器上现在可能自动正常运行。注意在 `ollama run`（#20745）中监控新增的 `prompt_truncated` 警告，以检测截断何时发生。

3. **Windows 上的多模型部署需要审视。** CUDA 回归（#20755）和 VRAM 调度器 bug（#20961）都会在 Windows 上导致意外的模型驱逐。在补丁发布前，如果你在 Windows 上并发运行多个模型，可考虑固定使用 0.40.21，或显式管理 `keep_alive` 超时。

4. **关注模型注册表 pull 延迟。** HTTP/2 健康检查修复（#19998）应该能消除陈旧连接上 `ollama pull` 挂起的问题，但如果你的网络处于隔离环境或高延迟，pull 操作可能更快失败，需要重试逻辑。

5. **Agent 模式 UI 即将上线。** 全新的 app 设计（#20729）将 agent 能力通过设置开关暴露。如果你嵌入 Ollama app 或封装其 CLI，需留意长 streaming 响应渲染行为的变化（#20987）以及文件/命令工作流的不同 UX 流程。</think>



</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

<think>The user wants me to translate an English technical report (a LiteLLM GitHub digest) into Simplified Chinese. Let me translate it carefully, following all the rules:

1. Output ONLY the translation - no preamble, no explanation, no markdown fences
2. Preserve the Markdown structure exactly
3. Keep URLs, links, numbers, dates verbatim
4. Keep project names, repo slugs, usernames, version tags, file paths, API/config identifiers in original form
5. Use natural technical Chinese, register of a Chinese developer newsletter

Let me translate section by section:

Title: "LiteLLM Digest — 2026-12-28" → "LiteLLM 每日简报 — 2026-12-28"

Let me go through carefully...
</think>


# LiteLLM 每日简报 — 2026-12-28

## 今日要闻

今天有两个高影响力的 bug 影响了路由层：一是**会话预算检查读取了错误的会话 ID**——当 `x-litellm-session-id`（请求头）与 body 元数据中的 session 不一致时触发（PR #62003）；二是**调度器在所有部署同时不可用时，会一次性倾倒整个优先级队列**（Issue #61470）。此外，还新增了一个 **Kie AI 多协议 provider**（`kie/*`），支持 OpenAI Responses、Anthropic Messages、xAI Responses 和 Gemini Chat Completions，一个 API key 即可覆盖。

---

## 发布版本与重大变更

| 变更类型 | 详情 | 链接 |
|---------|------|------|
| **暂无新版本** | 最近 24 小时内无发布 | — |

---

## 新模型与硬件支持

| Provider / Model | 新增内容 | 链接 |
|------------------|----------|------|
| **Kie AI（`kie/*`）** | 全新一等原生 provider；覆盖 OpenAI Responses、Anthropic Messages、xAI Responses 和 Gemini Chat Completions。支持在 JSON provider 配置中使用前缀通配符。 | [PR #62011](https://github.com/BerriAI/litellm/pull/62011) |
| **Amazon Bedrock Mantle** | 工具 schema 中 `maxLength` 或 `maxItems` 超过 10 000 时，现在会在日志中给出警告并静默截断至 10 000，而非直接返回 400 错误。 | [PR #62007](https://github.com/BerriAI/litellm/pull/62007) |
| **成本映射字段** | 新增 `bedrock_supports_converse_tool_max_items_above_10000` 标识到模型成本映射表中（目前暂无运行时效果）。 | [PR #62010](https://github.com/BerriAI/litellm/pull/62010) |

---

## 性能与优化

| 领域 | 描述 | 链接 |
|------|------|------|
| **MCP 内存泄漏** | 每个打开的 `/mcp` 会话都会深拷贝所有 MCP server 配置，并在会话过期前（最多 30 分钟/每个调用方 100 个会话）持续持有。这导致内存随 `会话数 × 服务数` 线性增长。 | [Issue #60553](https://github.com/BerriAI/litellm/issues/60553) |
| **OTEL 缓存 token** | 建议按 GenAI 语义约定将 `cache_creation_input_tokens` / `cache_read_input_tokens` 作为 OTEL span 属性导出。 | [Issue #43992](https://github.com/BerriAI/litellm/issues/43992) |
| **Windows pip install** | 正在修复中：将 6 个文件名过长的 Admin UI 文件从 wheel 中排除，恢复 Windows 上的 `pip install`。 | [PR #61924](https://github.com/BerriAI/litellm/pull/61924) |
| **Vertex MP3 关键字** | 正在修复中：不再将 MP3 的关键字截断为恰好 30 分钟。 | [PR #61970](https://github.com/BerriAI/litellm/pull/61970) |

---

## 稳定性与回归问题

### P1 — 严重 / 正在发生的回归

| 问题 | 描述 | 修复 PR |
|------|------|---------|
| **Presidio 流式 PII 丢失** | 在 `mode: pre_call` + `output_parse_pii: true` 的条件下，流式请求会生成无法编号的占位符（如 `<EMAIL_ADDRESS_1>`），后续恢复步骤无法匹配，导致 PII 在响应中永久泄漏。非流式请求不受影响。 | — |
| **会话预算绕过** | `/v1/responses` 和 `/v1/messages` 在 `x-litellm-session-id`（请求头）与 body 中的 `session_id` 不一致时，会忽略按会话的预算限制——消费计入请求头中的会话，而预算检查读取的是 body 中的会话。 | [PR #62003](https://github.com/BerriAI/litellm/pull/62003) |
| **Bedrock 断连时的缓存计费** | 通过 Bedrock Converse 使用 `/v1/messages` 时，中途断连会按缓存盲估计费，而非按实际用量计费。 | [Issue #56850](https://github.com/BerriAI/litellm/issues/56850) |

### P2 — 高优先级 / 功能性缺陷

| 问题 | 描述 | 修复 PR |
|------|------|---------|
| **调度器优先级反转** | 没有可用部署时，调度器会一次性释放整个队列而非按优先级顺序释放，导致恢复时产生请求风暴。 | — |
| **提示压缩误伤 tool result** | 在 `/v1/messages` 中，系统假定最后一个 `role: user` 消息是用户的查询；但工具调用之后，系统选中的实际上是 tool result，导致压缩上下文混乱，并可能截断真实请求。 | [Issue #61880](https://github.com/BerriAI/litellm/issues/61880) |
| **流式回退乒乓效应** | 一次失败的流式请求恢复后，会忘记之前尝试过的回退目标，导致路由器在最多 `max_fallbacks` 次内反复循环同样的失败目标。 | [Issue #60105](https://github.com/BerriAI/litellm/issues/60105) |
| **速率限制硬编码 `num_retries=0`** | 当 `optional_pre_call_checks=["enforce_model_rate_limits"]` 时，RPM/TPM 限制会抛出 `RateLimitError(num_retries=0)`，覆盖路由器的重试预算，导致直接暴露 429 而非尝试同组其他部署。 | [Issue #60098](https://github.com/BerriAI/litellm/issues/60098) |
| **`/v1/responses` 对符合规范的 assistant 历史消息返回 500** | 带有类型化 content parts（`output_text` 等）的 assistant 消息被以 HTTP 500 拒绝，尽管这正是 Responses API 返回并接受回放的格式。 | [Issue #47918](https://github.com/BerriAI/litellm/issues/47918) |
| **部署重新准入时未做健康探查** | 冷却时间到期后，部署以全权重重新准入，不经过健康检查；仍在失败的部署会立即承接一波请求，然后再次冷却。 | [Issue #60981](https://github.com/BerriAI/litellm/issues/60981) |
| **流式最终 chunk 上的 provider 字段被丢弃** | `impact` 等 provider 特定的顶层字段在非流式响应中保留，但在流式客户端中被丢弃。 | [Issue #46613](https://github.com/BerriAI/litellm/issues/46613) |
| **OpenRouter 404 导致所有调用方的部署降温** | 单个 OpenRouter 无法服务的请求会导致整个调用方池的部署降温，而非仅影响该调用方。 | [Issue #61835](https://github.com/BerriAI/litellm/issues/61835) |
| **预算限制窗口在 key 更新后未刷新** | 通过 UI 或 `/key/update` 编辑 `max_budget` / `budget_duration` 不会刷新现有的 `budget_limits` 数组条目；认证层继续使用旧的窗口进行限制。 | [Issue #38634](https://github.com/BerriAI/litellm/issues/38634) |

### 已关闭（近期修复）

| 问题 | 结论 | 链接 |
|------|------|------|
| Proxy 即使 YAML 有效也加载空模型列表 | 已关闭——可能已修复 | [Issue #51933](https://github.com/BerriAI/litellm/issues/51933) |
| `litellm/utils.py` 中的 `ModelNotMappedError` | 已关闭 | [Issue #59701](https://github.com/BerriAI/litellm/issues/59701) |
| 带 provider 前缀的回退 key 在每次请求时被跳过 | 已关闭（修复已合并） | [PR #60103](https://github.com/BerriAI/litellm/issues/60103) |
| 包含 `/` 的 request ID 在消费日志中返回 404 | 已关闭 | [Issue #53493](https://github.com/BerriAI/litellm/issues/53493) |
| 异步 OIDC token 重用了失败的元数据请求 | 已关闭 | [Issue #53944](https://github.com/BerriAI/litellm/issues/53944) |
| 消息服务故障测试与 worker 状态隔离 | 已合并 | [PR #61947](https://github.com/BerriAI/litellm/pull/61947) |

---

## 对应用开发者的影响

1. **检查你的流式 PII 保护逻辑。** 如果在流式端点上使用 Presidio 且启用了 `output_parse_pii: true`，当前版本会在响应中泄漏被掩码的值。请在补丁发布前禁用流式保护或将 `output_parse_pii` 关闭。

2. **确保 session ID 一致性。** 如果在 `/v1/messages` 或 `/v1/responses` 上使用按会话预算，同时通过请求头传递 `x-litellm-session-id` 与 body 元数据分开，预算执行可能失效。在 PR #62003 合入前，请密切监控消费情况。

3. **Bedrock schema 大小有上限。** 如果在 Bedrock 上使用严格的结构化输出 schema，请确保没有任何 `maxLength` 或 `maxItems` 超过 10 000。库现在会静默截断，但依赖精确值的下游逻辑可能产生意外行为。

4. **MCP 服务数量会影响内存。** 每个活跃的 MCP 客户端会话都会深拷贝完整的服务注册表。如果并发会话多且 MCP 服务多，内存占用会大幅增长——请提前规划或关注 Issue #60553 的修复进展。

5. **路由器回退机制在故障下表现脆弱。** 硬编码的重试次数、遗忘的回退目标、以及无探查的部署重新准入组合在一起，意味着一个降级的模型组可能在全吞吐量和反复的 429/500 之间振荡。如需高可用，请考虑配置显式多部署回退并启用健康检查。

6. **新 provider 已可用。** Kie AI（`kie/*`）现为 LiteLLM 一等原生目标——如果你从一个端点消费多种协议族，它会非常有用。

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. Let me carefully translate this following the rules provided:

1. Output ONLY the translation, no preamble or explanation
2. Preserve the Markdown structure exactly
3. Keep URLs, links, code spans, numbers, dates verbatim
4. Keep project names, slugs, usernames, version tags, file paths as-is
5. Use natural technical Chinese, the register of a Chinese developer newsletter

Let me translate section by section:

---

# Unsloth Digest — 2026-12-28

# Unsloth 每日简报 — 2026-12-28

---

## 1. Today's Highlights


Now translating the highlights section about Studio's recent improvements - the token-limit quota system for accounts, the collapsed-think UI for reasoning models, and the faster LTX-2.5 video rendering via Lightricks distilled LoRA.

Studio 还推出了一系列图片和视频处理功能，包括多文件模型的并行下载、图像编辑工具栏、以及图片合并功能。稳定性方面，一个关键的 KV 缓存槽 bug 在模型重载时会导致完整预填充，目前已累计 12 条评论且问题在升级中，同时还有一批涉及 AMD GPU 跨 RDNA3 和 RDNA4 架构、ROCm 和 Windows 平台的回归问题在多个 issue 中积累。 最近没有正式发布，但有两个值得注意的行为变化。第一个是账户 token 配额系统，现在在设置中提供了可选的每日、每周、每月 token 限制，达到限制后会阻止新调用直到窗口重置。第二个是 LoRA 作用域修复，防止了一个 LoRA 的设置泄露到后续请求中。

现在看到的是新的模型和硬件支持部分，列出了几个重要的更新：Snapdragon NPU 通过 llama.cpp fork 得到了支持，LTX-2.5 现在可以使用 Lightricks 蒸馏 LoRA 实现 2-4 倍的速度提升，MiniMax-H3 视频的宽高比问题已修复，EXL3 检查点现在被 Studio 识别并路由到 ExLlamaV3 引擎，RTX 5070 Blackwell 也得到了确认支持。

现在看性能优化部分，包括视频吞吐量的提升、内存使用的改进，以及各种分辨率下的性能数据。

LTX-2.5 视频处理通过 Lightricks 蒸馏 LoRA 实现了 2-4 倍的速度提升，MiniMax-H3 在 Linux 上释放了额外的 2 GB 内存用于保持文本编码器的驻留，Qwen 图像编辑在较低分辨率下不再进行不必要的上采样。

视频页面加载延迟缩短了 1.5-4 秒，多文件图像模型的并行下载功能仍在开发中，Qwen-4-35B 在 AMD Windows 上的性能有显著差异，取决于不同的 fit-target 参数设置。

双 NVIDIA GPU 的 MoE 模型在 Windows 上的吞吐量出现了约 12 倍的回归，GPU 卡在 P8 电源状态，这导致了显著的性能下降。

现在看到的是 RDNA3 架构上的另一个回归问题，以及 CUDA 上的 Qwen 模型在 Windows 11 双显卡配置下的性能下降，这两个都是需要关注的高优先级问题。

接下来要整理稳定性相关的 issue，按照严重程度和社区反馈量来排序，其中 KV 缓存槽未能在空闲时持久化的问题最为关键。

还有一个 Windows 系统级的稳定性问题，以及 ROCm 内核在 RDNA3 和 RDNA4 架构上的不稳定性需要特别关注。

现在看到的是 AMD GPU 检测问题和多后端通信错误，这些会影响模型加载和工具调用功能。

接下来要处理的是量化配置和 JSON Schema 选择的问题，特别是针对 Muse Glimmer 和 NemoChonk 模型的兼容性问题。

然后还有 RTF 文件中的隐藏文本需要清理，最后总结一下最近修复的几个关键问题。

现在进入应用开发者指南部分，首先强调 KV 缓存回归是需要优先关注的问题。

如果使用 Studio Desktop 运行长对话智能体，模型重载时会重新编码完整上下文，所以在中间会话期间避免触发重载或在上游实现自己的提示缓存层。接下来要说明 Windows 多 GPU 推理目前在生产环境中基本不可用。

双 NVIDIA GPU 的 GGUF MoE 模型吞吐量下降了约 12 倍，建议改用 Linux 或暂时整合到单 GPU 服务。AMD ROCm 部署应该锁定 llama.cpp 的特定构建版本，因为 RDNA3 和 RDNA4 都有活跃的内核不稳定性问题，建议测试 b13121-mix 标签并在修复前避免升级到 b13171。

现在看令牌配额系统的商业模式潜力，Studio 提供的每日/每周/每月限制可以作为多租户 SaaS 的内置消费控制机制，无需外部代理。还有关于视频生成可行性的内容需要继续处理。

LTX-2.5 配合 Lightricks 蒸馏 LoRA 在有能力的硬件上能实现亚秒级延迟的全链路视频生成，这对构建实时视频流水线的开发者来说是个不错的集成方案。图片编辑和多模态 RAG 功能的改进让工作室更加适合生产环境，包括就地图片编辑工具栏和 RTF 隐藏文本排除等特性。 现在我需要整理这个翻译的剩余部分并确保格式一致。整个文档包含了关于性能修复、bug修复和新功能的详细信息，我需要验证markdown结构、表格格式和列表项都正确保留了。让我逐个部分检查翻译的一致性，确保技术术语和项目名称在整个文档中保持统一。 现在我在逐句验证这段翻译，确保技术术语和项目名称保持一致，同时检查整体流畅度。关键是要确保代码片段和引用保持原样，同时让中文表达更加自然流畅。 Looking at the table data for the new model and hardware support section, I need to ensure the formatting is clean with proper Chinese syntax. Let me also verify the table in section 5 where I'm tracking critical issues, making sure the severity ratings and issue descriptions are properly formatted in Chinese.

Checking the code reference to confirm it's pointing to the right issue number.

Now I'm reviewing the performance optimization table across different models and configurations — RTX 5070 Blackwell is showing support there, but I need to verify how it's listed in the model support section to ensure consistency. The table shows RTX 5070 Blackwell with CUDA 13.3 support noted, but I'm trying to determine whether this is a new feature or just a confirmation of existing support.

Looking at the issue title, it appears to be confirming compatibility rather than adding new functionality, so I should adjust the translation to reflect that — changing "新增支持" to "已确认支持" would be more accurate. Let me also verify the other entries in the table to make sure they're consistent.

For "Snapdragon NPU", I'm keeping the English product name as requested. Similarly, "LoRA" should stay in English since it's a standard ML term.

Now I need to review the performance table to see if there are any other translation issues, starting with the latency improvements across different page types. I'm working through the translation for the GPU performance regression details, particularly around the RX 7900 GRE benchmarks where I need to preserve the exact token-per-second figures and clarify the parameter settings. I'm working through the technical details of the Qwen4-35B-A3B regression on RDNA3, noting that it involves a specific build tag and the interaction between libllama and CUDA-pin on ROCm, which is a complex hardware-software dependency issue. Now I'm translating the severity rankings and the first critical issue about KV cache persistence during idle auto-unload in Studio Desktop. 现在我在处理第三个高优先级问题——llama-server 在使用 Qwen3.8 MTP 和张量分割模式时中止的情况。接下来要处理 AMD GPU 检测失败的问题，特别是 gfx1201 架构在 Unsloth Desktop 中的兼容性问题。

然后是关于 Basalt 后端的多轮代理工具调用中出现的间歇性通信错误，以及 Blackwell 架构上 4 位图像模型与量化状态相关的失败问题。

现在看到的是 JSON Schema 分支选择的问题，特别是在处理 `anyOf` 和 `additionalProperties` 时的错误行为。

接下来要处理的是 RTF 文件中的隐藏文本问题——Studio 错误地索引了从 LibreOffice 保存的 RTF 文件中的隐藏分发指令。

现在看到的是最近修复的几个问题，包括自定义模型设置的自动加载、Qwen 图像模型的设备显示、精度处理的改进，以及视频模型文件的重新检查机制。

然后是三个关键的开发者行动建议：首先，KV 缓存回归是最高优先级，因为模型重载会重新编码完整上下文，建议避免在会话中触发重载或实现上游提示缓存；其次，Windows 多 GPU 推理目前基本不可用，因为吞吐量下降了约 12 倍，建议使用 Linux 或单 GPU 部署直到问题解决；最后，AMD GPU 的问题还在继续。

对于 ROCm 部署，应该锁定在 b13121-mix 标签并避免升级到 b13171 直到问题得到解决。令牌配额系统为多租户 SaaS 提供了内置的消费控制能力。LTX-2.5 现在可以在有能力的硬件上实现实时视频生成，Lightricks 蒸馏 LoRA 是关键集成点。图片编辑和多模态 RAG 的改进使产品更加成熟，升级到最新的夜间版本可以获得这些改进。

我已经验证了所有关键部分：标题、七个主要部分、三个表格、四个代码块、链接和项目名称。现在需要确保格式的一致性——表格单元格间距、项目符号和编号列表，以及中文标点符号的使用。

在技术文档中，我应该用中文引号「」代替英文引号""，对于"LoRA"这样的专业术语保持英文形式是正确的。

现在我来整理最终的输出，确保格式和内容都符合要求。
</think>


# Unsloth 每日简报 — 2026-12-28

## 1. 今日要点

Studio 本次密集更新了一波 UI/UX 及后端改进：账户 Token 限额配额系统（[#27396](https://github.com/unslothai/unsloth/pull/27396)，已合并）、推理模型的收起思考 UI（[#26125](https://github.com/unslothai/unsloth/pull/26125)，已合并）、通过 Lightricks 蒸馏 LoRA 实现更快的 LTX-2.5 视频渲染（[#27578](https://github.com/unslothai/unsloth/pull/27578)，开放中），以及多文件图片模型的并行下载（[#21768](https://github.com/unslothai/unsloth/issues/21768)，开放中）。稳定性方面，一个导致模型重载时完整预填充的 KV Cache 槽位 Bug 已积累 12 条评论，事态正在升级，同时一批 AMD GPU 回归问题——涉及 RDNA3 和 RDNA4、ROCm 和 Windows 多条路径——正在多个 Issue 中持续堆积。

---

## 2. 版本发布与破坏性变更

过去 24 小时无正式版本发布。以下两项行为变更值得下游用户关注：

- **账户 Token 配额**（`#27396` — 已合并）：Studio 现在在 **Settings → Account** 下提供可选的每日 / 每周 / 每月 Token 限额。达到限额后，Studio 将阻止新请求直至窗口重置或允许覆盖回复。默认关闭，启用前不影响现有行为。[PR #27396](https://github.com/unslothai/unsloth/pull/27396)
- **LoRA 作用域修复**（`#27572` — 已合并）：为一个图片请求加载的 LoRA 不再在没有显式 LoRA 字段时泄漏为后续所有请求的默认值。之前的会话级遗留行为已被消除。[PR #27572](https://github.com/unslothai/unsloth/pull/27572)

---

## 3. 新模型与硬件支持

| 项目 | 详情 | 链接 |
|---|---|---|
| **Snapdragon NPU** | 已关闭 — 功能请求已通过针对 Qualcomm HTP + AdrenoCL SDK 编译的 llama.cpp 分支实现落地。完整的 NPU 路径尚未使用 AdrenoCL，但基础设施已就位。 | [#21488](https://github.com/unslothai/unsloth/issues/21488) |
| **LTX-2.5 + Lightricks 蒸馏 LoRA** | 完整的 LTX-2.5 视频模型现可使用官方 Lightricks 附加 LoRA，采用半分辨率步进 + 升频管线，可实现 **2–4 倍**吞吐量提升。 | [#27578](https://github.com/unslothai/unsloth/pull/27578) |
| **MiniMax-H3 视频** | 宽高比保留修复：未指定显式尺寸时，生成的片段现在继承起始照片的宽高比。 | [#27597](https://github.com/unslothai/unsloth/pull/27597) |
| **EXL3 检查点接受** | Studio 现已识别 EXL3 检查点并将其路由至 ExLlamaV3 引擎。加载时增加了防护逻辑，防止 vLLM / SGLang 误接 EXL3。 | [#21263](https://github.com/unslothai/unsloth/issues/21263) |
| **RTX 5070 Blackwell** | 已确认支持作为 CUDA 目标（RTX 5070 + bitsandbytes 4-bit）。 | [#24790](https://github.com/unslothai/unsloth/issues/24790) |

---

## 4. 性能与优化

| 类别 | 详情 | 链接 |
|---|---|---|
| **LTX-2.5 视频吞吐量** | 使用 Lightricks 蒸馏 LoRA：**2–4 倍提速**（全步进 → 半步进 + 升频管线）。 | [#27578](https://github.com/unslothai/unsloth/pull/27578) |
| **MiniMax-H3 Linux 端 RAM** | 片段完成后在 32 GB 机器上额外释放 **2 GB**；腾出的空间用于保持更多文本编码器常驻内存。 | [#27609](https://github.com/unslothai/unsloth/pull/27609) |
| **Qwen-Image-Edit 分辨率 < 1024 px** | 低于 100 万像素的编辑不再回退至上采样；场景几何得到保留。步进耗时降低约 25%。 | [#27580](https://github.com/unslothai/unsloth/pull/27580) |
| **视频页加载延迟** | 模型选择器 / 加载器响应**提前 1.5–4 s**（首次启动最长达 5.5 s），原因是配套文件发现已改为并行化。 | [#27598](https://github.com/unslothai/unsloth/pull/27598) |
| **多文件图片模型下载** | 功能请求：改为并行下载模型组件文件，而非串行获取；尚未实现。 | [#21768](https://github.com/unslothai/unsloth/issues/21768) |
| **Qwen4-35B-A3B Windows + AMD 解码** | RX 7900 GRE 默认 `--fit-target 512` 达到 **54–57 tok/s**；升至 `--fit-target 992` 后可达约 75 tok/s。与之前构建版本存在回归。 | [#24637](https://github.com/unslothai/unsloth/issues/24637) |
| **Windows 多 GPU GGUF 解码** | MoE 模型拆分至双 NVIDIA GPU 后解码速度为 **7–9 tok/s**，而非预期的 90–110 tok/s——**约 12 倍回归**。观察到 GPU 卡在 P8 电源状态（核心 210 MHz / 显存 405 MHz）。 | [#22281](https://github.com/unslothai/unsloth/issues/22281) |
| **Qwen4-35B-A3B RDNA3 提示处理** | 自 `b13121-mix-3cb2ae4` 起 RX 7900 XT/XTX（gfx1100）出现 **−18 至 −22% 回归**；已定位至 `libllama × CUDA-pin` 在 ROCm 上的交互问题。 | [#23735](https://github.com/unslothai/unsloth/issues/23735) |
| **Qwen4-35B CUDA 解码** | 双 NVIDIA CUDA 13.3 环境下 `b13171` 解码缓慢——与上述 ROCm 回归独立。 | [#23585](https://github.com/unslothai/unsloth/issues/23585) |

---

## 5. 稳定性与回归

按严重程度和评论量（社区影响代理指标）排序：

### 🔴 严重

| # | 严重程度 | 问题 | 链接 |
|---|---|---|---|
| 1 | 严重 | **KV Cache 槽位在空闲自动卸载时未持久化**：长对话在每次模型重载时都重新执行完整预填充。KV 仅在空闲自动卸载时保存，而非在活跃会话中。12 条评论，2 个 👍。 | [#9037](https://github.com/unslothai/unsloth/issues/9037) |
| 2 | 严重 | **Windows 多 GPU GGUF 吞吐量约 12 倍回归**：双 NVIDIA GPU 在生成期间停留在 P8 电源状态。 | [#22281](https://github.com/unslothai/unsloth/issues/22281) |
| 3 | 严重 | **Qwen4-35B-A3B RDNA3 提示处理 −18–22% 回归** 自 `b13121-mix` 起。 | [#23735](https://github.com/unslothai/unsloth/issues/23735) |

### 🟠 高

| # | 严重程度 | 问题 | 链接 |
|---|---|---|---|
| 4 | 高 | **QLoRA 在 gfx1200（RX 9060 XT，RDNA4）上因 `HIP error: illegal memory access` 中止**：三个融合内核触发错误；原生 PyTorch/PEFT 无该架构的 SDPA 内核。 | [#18403](https://github.com/unslothai/unsloth/issues/18403) |
| 5 | 高 | **Qwen4-35B CUDA b13171 解码回归**（双 NVIDIA，Windows 11）。 | [#23585](https://github.com/unslothai/unsloth/issues/23585) |
| 6 | 高 | **Studio 在 QLoRA 训练期间导致 Windows 系统冻结（崩溃）**。 | [#27081](https://github.com/unslothai/unsloth/issues/27081) |
| 7 | 高 | **`llama-server` 在 `llama_draft_head_is_metal()` 中中止**：Qwen3.8 MTP + `--split-mode tensor`（`b13683-mix`）。 | [#26547](https://github.com/unslothai/unsloth/issues/26547) |

### 🟡 中

| # | 严重程度 | 问题 | 链接 |
|---|---|---|---|
| 8 | 中 | **AMD GPU 未被检测到**（gfx1201），Unsloth Desktop 中。 | [#22093](https://github.com/unslothai/unsloth/issues/22093) |
| 9 | 中 | **间歇性「与 custom/vllm 通信错误」**：使用 Basalt 后端的多轮 Agentic 工具调用期间触发。 | [#27193](https://github.com/unslothai/unsloth/issues/27193) |
| 10 | 中 | **bitsandbytes 4-bit 图形模型失败**，RTX 5070 Blackwell 上出现 `quant_state is required`。 | [#24790](https://github.com/unslothai/unsloth/issues/24790) |
| 11 | 中 | **LoRA 工具调用错误选择 JSON Schema 分支**：涉及 `anyOf` + `additionalProperties` 嵌套结构，跨 Qwen、Muse Glimmer、NemoChonk。 | [#27194](https://github.com/unslothai/unsloth/issues/27194) |
| 12 | 中 | **RTF 隐藏文本被纳入 RAG 正文**：Studio 索引了从 LibreOffice 保存的 RTF 中的隐藏分发指令。 | [#27606](https://github.com/unslothai/unsloth/pull/27606) |

### 本周期已修复 / 关闭
- 自定义模型设置（上下文长度、KV Cache 量化）现在在自动加载时正确生效 — [#7477](https://github.com/unslothai/unsloth/issues/7477)
- Qwen-Image-2.1 Safetensors 现正确出现在「本地模型」下 — [#15735](https://github.com/unslothai/unsloth/issues/15735)
- 「恢复这些设置」不再影响后续加载模型的精度 — [#27608](https://github.com/unslothai/unsloth/pull/27608)
- 磁盘上的视频模型配套文件现在在点击「重新加载」时重新校验 — [#27600](https://github.com/unslothai/unsloth/pull/27600)

---

## 6. 对应用开发者的实际意义

**1. KV Cache 回归是最高优先级关注项。** 如果你在 Studio Desktop 上运行长对话式 Agent，模型重载将重新编码完整上下文。在修复上线前，避免在会话中途触发重载，或在上游自行实现提示缓存层。请关注 [#9037](https://github.com/unslothai/unsloth/issues/9037) 的修复版本动态。

**2. Windows 多 GPU 推理当前基本不可用。** ~12 倍的吞吐量崩溃（GPU 持续停留在 P8 状态）影响所有在 Windows 上使用 GGUF MoE 模型跨双 NVIDIA GPU 分片部署的生产环境。请切换至该拓扑的 Linux 环境，或暂时合并至单 GPU Serving，直至 [#22281](https://github.com/unslothai/unsloth/issues/22281) 解决。

**3. AMD ROCm 部署应锁定 llama.cpp 构建版本。** Qwen4-35B-A3B 在 RDNA3 上的回归以及 QLoRA 在 RDNA4 上的 `HIP error` 均表明当前构建版本中 ROCm 内核存在活跃的不稳定性。如果你使用 gfx1100 或 gfx1200，请明确将构建版本固定为 `b13121-mix` 标签后再升级；`b13171` 在回归原因查明前不要使用。

**4. Token 配额系统为 B2B 计费模式解锁了新路径。** Studio 现已原生暴露每日 / 每周 / 每月消费限额，基于 Studio 构建多租户 SaaS 的 ISV 可在不借助外部代理的情况下实施消费上限管控。这是一项一等公民特性，而非临时方案。详见 [PR #27396](https://github.com/unslothai/unsloth/pull/27396)。

**5. LTX-2.5 现已可用于实时视频生成。** Lightricks 蒸馏 LoRA 路径（2–4 倍提速）使全 LTX-2.5 片段在具备条件的硬件上实现亚秒级延迟成为可能。构建实时视频流水线的开发者应集成此路径——代价是蒸馏附加 LoRA 相比全步进渲染有微小的质量差异。

**6. 图片编辑与多模态 RAG 现在更接近生产就绪。** 就地图片编辑工具栏（[#26402](https://github.com/unslothai/unsloth/issues/26402)）、RTF 隐藏文本排除（[#27606](https://github.com/unslothai/unsloth/pull/27606)）以及收起思考 UI（[#26125](https://github.com/unslothai/unsloth/pull/26125)）减少了用户可见场景中模型输出令人意外的触发面。如果你依赖多模态文档摄取或图片对话功能，请升级至下一版每日构建。

</details>

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*
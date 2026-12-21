# AI 基础设施日报 2026-12-21

> 生成时间: 2026-12-21 01:31 UTC | 覆盖项目: 6 个

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## 横向对比

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to follow the rules provided:
- Output ONLY the translation. No preamble, no explanation, no markdown fences around the whole output.
- Preserve the Markdown structure exactly: headings, tables (including column alignment rows), lists, blockquotes, bold/italic, horizontal rules, emoji.
- Keep URLs, link targets, code spans, code blocks, numbers and dates verbatim.
- Keep project names, repository slugs, usernames, version tags, file paths and API/config identifiers in their original form — do not translate them.
- Use natural technical Chinese, the register of a Chinese developer newsletter — not a literal word-for-word rendering.

Let me translate this carefully, section by section.
</think>


# AI 推理基础设施 — 生态系统摘要
## 2026-12-21 跨项目对比报告

---

## 1. 生态系统概览

AI 推理基础设施层正处于收敛与分化并行的阶段。收敛体现在服务端：多模态 ViT 集成、MoE 专家缓存和 ROCm AMD 支持在同一天内成为 vLLM、SGLang 和 Unsloth 的共同焦点。分化体现在定位上：llama.cpp 深化移动端和嵌入式硬件故事（Adreno 850 OpenCL、Hexagon NPU），Ollama 发布了一个聚焦正确性和用户体验的版本，LiteLLM 修复企业级代理稳定性问题，而 Unsloth 则在微调框架和推理运行时两个身份之间进一步分化。本周期最重要的结构性变化是 **RL 后训练作为一类正式负载** 在 vLLM、SGLang 和 Unsloth 中同步出现——不仅是作为推理引擎，更是作为训练时的推理底层，这模糊了推理与微调之间的界限，并将定义 2027 年的架构决策方向。

---

## 2. 活跃度对比

| 项目 | Issue（24h Δ） | PR（24h Δ） | Release | 状态概要 |
|---------|---------------:|------------:|----------|---------------|
| **vLLM** | +88（评论数前 30） | +500（评论数前 20） | **0** | 活跃；v0.35.0 RC1 开发中 |
| **SGLang** | +25 | +100 | **0** | 活跃；CI 追踪帖 501 条评论（不稳定测试） |
| **llama.cpp** | +21 | +132 | **0** | 活跃；master 分支 10 次提交，约 20 个 open PR |
| **Ollama** | +21 | +50 | **0** | 聚焦正确性；合并 2 个 PR，4 个关键 bug open |
| **LiteLLM** | +44 | — | **0** | 企业级代理；2 个 P1 事件（Admin UI + Bedrock 排序） |
| **Unsloth** | +35 | +132 | **0** | 双模式（推理+微调）；推理相关 PR 占主导 |

> **注：** 六个项目在过去 24 小时内均未发布任何 tag 版本，暗示协调性的周度冻结或发布节奏变化。vLLM 和 SGLang 的 CI 活跃度均处于高位（SGLang 的不稳定测试追踪帖达 501 条评论，是即将进行质量冲刺的先行指标）。

---

## 3. 模型支持竞赛

| 模型 / 架构 | vLLM | SGLang | llama.cpp | Ollama | Unsloth |
|---------------------|:----:|:------:|:---------:|:------:|:-------:|
| **Qwen4-35B-A3B (FP8/Humming)** | 🚀 完整 CUDA Graph 捕获 | 🚀 HC combine + RMSNorm 融合 | 🟡 仅 HF 支持 | 🟡 CUDA 推理 | 🚀 图内 MoE 缓存（+9–23%） |
| **Qwen3-VL / Kimi K2.5（多模态）** | 🚀 ViT CUDA Graph RFC（#76042, #76041） | 🟡 RFC 阶段 | 🟡 HF 支持 | 🟡 HF 支持 | 🟡 HF 支持 |
| **DeepSeek V4.1（MoE, 稀疏 MLA）** | 🟡 TP8 prefill 内核, PCP/DCP 路线图 | 🟡 DP attention 修复已合并 | 🟡 HF 支持 | 🟡 HF 支持 | 🟡 HF 支持 |
| **Mistral 5 NemoChonk / Nano** | 🚀 ROCm gfx942 支持 PR | 🟡 — | 🟡 — | 🟡 — | 🚀 图内 MoE 缓存（NemoChonk） |
| **Quark（混合滑动窗口）** | 🟡 — | 🟡 — | 🚀 **新增**：16 层混合，local + global | 🟡 — | 🟡 — |
| **Gemma 4 31B** | 🟡 — | 🟡 — | 🟡 — | 🚀 ROCm gfx1150 修复已合并 | 🟡 — |
| **Muse Glimmer 1.5（多模态）** | 🟡 SM120 + DFlash-2 spec dec | 🟡 — | 🟡 — | 🚀 回归修复（b13514） | 🟡 — |
| **Nemotron-H / Nemotron-H-MoE** | 🟡 — | 🟡 — | 🟡 循环状态缓存量化（PR） | 🟡 — | 🟡 — |
| **Step-3.5/3.7 Flash** | 🟡 — | 🚀 CPU 启用（已关闭 PR） | 🟡 — | 🟡 — | 🟡 — |
| **GLM-5.3 Flash（MTP + prefill CP）** | 🟡 — | 🟡 — | 🟡 — | 🟡 — | 🟡 — |

**各层级模型排行榜：**
- **顶级前沿模型**：**vLLM** 在广度上领先（ViT、MoE、RL、PCP/DCP），但 **SGLang** 在 DeepSeek 和 Mistral 上以更快的融合路径和弹性 EP 缩小差距。
- **多模态视觉-语言模型**：**vLLM** 是唯一一个有结构化 ViT CUDA Graph RFC 的项目；其他项目均依赖 HuggingFace 集成路径。
- **原生 CPU/移动端推理**：**llama.cpp** 在 Adreno 850 OpenCL、Hexagon NPU 和 POWER10 MMA 内核上独占鳌头——这是其他项目均未涉足的领域。
- **本地桌面 / 消费级 GPU**：**Ollama** 和 **Unsloth** 在用户体验和易用性部署上领先；Ollama 的 VRAM 预检查和 Unsloth 的 MoE 缓存都是推理专项的胜出点。

---

## 4. 性能前沿

今日活动揭示了五个不同的优化向量，每个集中在不同项目中：

### 4.1 MoE 专家缓存
| 项目 | 技术方案 | 收益 |
|---------|-----------|------|
| **vLLM** | THP + hugetlbfs KV 卸载，async EPLB | 内存容量，非吞吐量 |
| **Unsloth** | mmap 加载专家的图内 MoE 缓存查找 | **decode 吞吐 +9–23%** |
| **llama.cpp** | 模型加载时 MoE 缓存预热 | 消除首次请求 TTFT 惩罚 |
| **SGLang** | 弹性 EP 专家预加载 | 防止 EP 缩容时 10–30s 停顿 |

### 4.2 多模态 ViT 集成
**vLLM** 是唯一一个在视觉编码器的 CUDA Graph 捕获上投入的项目，这在架构上意义重大，因为当前 ViT 开销主导着多模态 prefill 延迟。如果 vLLM 实现完整的 Graph 捕获，相比 SGLang、Ollama 和 Unsloth 基于 HuggingFace 的推理路径，可能建立 2–3 倍的 prefill 优势。

### 4.3 量化内核
| 项目 | 重点 | 详情 |
|---------|-------|--------|
| **vLLM** | Marlin → Humming 替换 | Hopper/Blackwell 架构专项路径 |
| **SGLang** | AMD block-FP8 MoE tiles（gfx1151） | RDNA 3.5 的 Triton 调优 |
| **Unsloth** | CPU FP4 点积（4 行，NVFP4 权重） | CPU prefill +22–28% |
| **llama.cpp** | IQ2_S 重量化到 Q8_0 用于 MMQ | CUDA 上 MMQ 正确性修复 |

### 4.4 分布式服务（TP/EP/CP）
| 项目 | 技术方案 | 影响 |
|---------|-----------|--------|
| **vLLM** | TP+EP 重叠调度，PCP/DCP 路线图 | 恢复 GPU 墙钟时间 37–39% |
| **SGLang** | TP+EP 重叠（DBO 调度），prefill CP | 目标相同，调度不同 |
| **SGLang** | PCIe IPC AllGather 用于小规模 TP gather | DeepSeek 小规模通信延迟降低 |
| **vLLM** | FlashInfer 批次无关内核 | Bit-for-bit RL logprob 匹配 |

### 4.5 ROCm / AMD GPU
四个推理引擎（vLLM、SGLang、llama.cpp、Ollama）同步投入 AMD 优化——这是一个值得注意的生态系统信号，表明 ROCm 已越过可行性阈值：

| 项目 | AMD 重点 | 状态 |
|---------|-----------|--------|
| **vLLM** | MI355X（gfx950）Qwen3.8-Flash-Next，ROCm UMBP 可观测性 | 进行中 |
| **SGLang** | gfx1151 block-FP8 MoE tiles，MOSS RMSNorm 融合 | PR 已合并 |
| **llama.cpp** | Mistral 5 Nano FlashAttention bug（ROCm） | Bug open |
| **Ollama** | Gemma 4 31B ROCm gfx1150 崩溃 | 修复已合并 |

---

## 5. 层级定位

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         APPLICATION LAYER                                │
│   Agent 应用、多模态管道、RL 训练循环                                     │
├─────────────────────────────────────────────────────────────────────────┤
│  GATEWAY / 编排                │  TRAINING / 微调                        │
│  LiteLLM（代理，多后端）        │  Unsloth（微调）                        │
│  SGLang（路由，批处理）         │  vLLM（RL 后训练推理）                   │
├─────────────────────────────────────────────────────────────────────────┤
│                         INFERENCE RUNTIMES                               │
│                                                                          │
│  LOCAL DESKTOP/MOBILE        │  DATA CENTER / CLOUD                     │
│  Ollama                      │  vLLM                                     │
│  llama.cpp                   │  SGLang                                   │
│  Unsloth                     │                                           │
│                                                                          │
│  LOW-LEVEL KERNEL BACKENDS                                                   │
│  CUDA / HIP / Metal / OpenCL / Vulkan / CPU / NPU / Hexagon              │
└─────────────────────────────────────────────────────────────────────────┘
```

**定位要点：**

| 维度 | 领先者 | 差异化因素 |
|-----------|--------|----------------|
| **抽象层次** | **LiteLLM** — 最高（全代理、多提供商、认证、预算、OTel） | 控制力最弱，企业功能最全 |
| **服务性能** | **vLLM** — PCP/DCP、async EPLB、ViT CUDA graphs | 内核级控制最深入；运维复杂度最高 |
| **多 Agent 延迟** | **SGLang** — TP+EP 重叠、prefill CP、推理停止序列修复 | 多轮 Agent 工作负载最优 |
| **嵌入式 / 移动端** | **llama.cpp** — Adreno 850、Hexagon、POWER10、WebGPU | 唯一面向 <5W TDP 推理的项目 |
| **本地消费级 UX** | **Ollama** — 单二进制、VRAM 检查、Apple Silicon MLX | 入门门槛最低 |
| **微调 + 推理** | **Unsloth** — 唯一同时具备两者；MoE 缓存适用于两阶段 | 身份风险：两种模式硬件需求不同 |

**收敛风险：** vLLM、SGLang 和 Unsloth 正在争夺同一"高性能数据中心推理"细分市场，LiteLLM 与 SGLang 在"企业级网关"细分市场竞争。llama.cpp 和 Ollama 占据互不重叠的细分市场（嵌入式 vs. 本地桌面）。

---

## 6. 趋势信号

### 信号 1：RL 后训练正在成为一类正式的推理工作负载

vLLM 的 FlashInfer 批次无关内核工作（#70948）和 LoRA for RL 后训练（#70525）不仅仅是服务功能——它们针对的是 **RL 管道内的推理阶段**（verl、TRL、ROLL）。Unsloth 的图内 MoE 缓存和 SGLang 的批次无关 logprob 匹配服务同一趋势。含义：推理引擎将越来越多地需要提供 **logprob 精度保证** 和 **可检查点的正向状态**，而传统服务负载不需要这些。

> **关注点：** 如果 vLLM 落地 RL 后训练集成（LoRA 适配器 + 批次无关内核），在多 GPU 设置上可能取代 Unsloth 成为 RL 训练时推理的首选。

### 信号 2：AMD ROCm 已越过可行性阈值

历史上首次，**所有四个推理引擎**（vLLM、SGLang、llama.cpp、Ollama）在同一发布周期内同步投入 ROCm 优化。这不是巧合——反映了 AMD MI300X/MI355X 部署的商业压力以及非 CUDA 计算在监管和能源经济上的考量。生态系统开始将 ROCm 作为第一梯队目标。

> **关注点：** 如果 ROCm 内核与 CUDA 的 parity 在 2027 年从当前的约 70% 达到 90%，GPU 市场格局将发生有意义的变化。llama.cpp 的 ROCm 工作（Mistral 5 FlashAttention bug、Qwen4-35B 加载）是先行指标。

### 信号 3：ViT CUDA Graph 捕获将重塑多模态推理的经济性

vLLM 的 RFC——将视觉 Transformer 前向传播捕获到 CUDA graph 中（消除逐 token 内核启动开销）——是视觉-语言模型可用的最高杠杆优化。如果干净落地，vLLM 将建立其他推理引擎无法轻易复制的 VL 推理结构性优势。

> **关注点：** 追踪 #58122、#76042、#76041。如果 RFC 验证稳定，预计 SGLang 在 2–4 周内会追求类似路径。

### 信号 4：LiteLLM 企业代理在重压下出现裂痕

单个 24 小时窗口内两个同时发生的 P1 事件（1.114.0 中破碎的 Admin UI、自 v1.106.2 起静默损坏的 Bedrock 排序）表明 LiteLLM 的代码库正在积累结构性脆弱性。如果 LiteLLM 无法稳定其发布节奏，企业代理市场可能会加大对替代方案的兴趣。

> **关注点：** Bedrock 排序 bug（#48545）自 v1.106.2 起损坏——P1 功能 6+ 个月的回归是测试覆盖率缺口的信号。SGLang 兴起的 `/v1/rerank` 端点是潜在替代。

### 信号 5：llama.cpp 的移动端/嵌入式战略具有结构性差异

当其他所有项目瞄准数据中心或消费级 GPU 推理时，llama.cpp 继续投入 Adreno 850 OpenCL、Hexagon NPU、POWER10 MMA 和 Arc Alchemist 上的 Vulkan。这使其成为 **唯一面向 <15W 包络的推理引擎**——随着端侧 AI 从手机走向 AR/VR 头显和 IoT，这个细分市场将变得至关重要。

> **关注点：** Unsloth FP4 点积带来的 22–28% CPU prefill 提升直接与 llama.cpp 的移动路径在 NVFP4 权重上竞争。两个项目从相反方向收敛到同一优化目标。

### 信号 6：推理模型正在对停止序列语义进行压力测试

SGLang 的三个已合并 PR——修复推理模型中的停止序列处理（报告、推理阶段跳过、锚定裁剪）——处理了由在答案前输出思维块的新模型类别引入的全新正确性 bug。随着推理模型采用加速，Agent 循环、停止字符串检测和 token 流之间的交互将成为所有推理引擎持续的正确性表面。

> **关注点：** vLLM 的 `Chat/Responses top_logprobs` bug（#72314）和 SGLang 的非流式停止字符串片段问题（#58215）关联同一底层问题：包含推理内容的流式响应比经典聊天模型需要更精密的停止序列逻辑。

---

*基于 2026-12-21 vLLM、SGLang、llama.cpp、Ollama、LiteLLM 和 Unsloth GitHub 活动进行的跨项目综合分析。*

---

## 各项目详细报告

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to:

1. Translate all the text content to Simplified Chinese
2. Preserve the Markdown structure exactly
3. Keep all technical terms, URLs, issue/PR numbers, code, etc. in their original form
4. Use natural technical Chinese register

Let me go through and translate this carefully, section by section.

Key things to translate:
- All headings
- All body text
- All table content
- All list items
- All notes and warnings
- Keep all code, URLs, numbers, identifiers as-is

Let me translate:

# vLLM Project Digest — 2026-12-21

---

## 1. Today's Highlights

The vLLM project continues its heavy investment in multi-modality and quantization infrastructure. The ViT full CUDA Graph RFC (#38175, 73 comments) is advancing rapidly with new PRs enabling capture for BAGEL (#76042) and Bailing V3 VL (#76041). The Marlin→Humming quantization replacement tracker (#65560) signals a significant kernel modernization across NVIDIA architectures. On the AMD side, MI355X (gfx950) performance work for Qwen3.8-Flash-Next is maturing (#59575), while the FlashInfer batch-invariant kernel integration for RL workloads (#70948) moves toward bit-for-bit logprob matching.

---

## 2. Releases & Breaking Changes

| Item | Details | Reference |
|------|---------|-----------|
| **No releases in last 24h** | — | — |

> **Note:** v0.35.0 RC1 (`0.35.0rc1.dev983`) is in active development. Users on nightly builds should monitor regression signals.

---

## 3. New Model & Hardware Support

### Hardware Enablement

| Hardware | Status | Details |
|----------|--------|---------|
| **AMD MI355X (gfx950)** | In Progress | Qwen3.8-Flash-Next with MXFP4 MoE, QuerySparse Attention; tracker #59575 |


| **AMD MI300X/MI325X (gfx942)** | In Progress | Mistral 5 NemoChonk Nano (95B/7B active, MXFP4); ROCm support PR #75802 |
| **NVIDIA SM120 (RTX PRO 6000 Blackwell)** | Landing | Qwen4-35B-A3B optimization (#75862): coalesced-K QSA, Humming MoE, GEMM tuning, batch invariance |
| **Intel CI** | CI Fixes | JSON rendering fix for reasoning tests |

I need to reconsider the structure here. The original has a main heading, a sub-heading about highlights, and then sections covering releases, new model support, hardware enablement, and more. Let me reorganize this properly so the translation flows naturally and captures the intended meaning without redundancy.

For the model support section, I'm looking at a table that lists different vision-language models like Qwen3-VL, BAGEL, Bailing V3 VL, and others, along with their current support status and relevant comments. The table shows which models have active development or PRs, their architecture details, and any associated issue or PR numbers for tracking purposes.

I should add the missing entries from the next thinking: Muse-Glimmer-1.5 with its SM120 and DFlash-2 speculative decoding specs, and then move into the performance section. The performance improvements cover kernel optimizations like ViT CUDA Graph for reducing multimodal encoder overhead, quantization updates replacing Marlin with Humming for better performance across NVIDIA architectures, and Qwen4 model optimizations for Blackwell GPUs with coalesced-K QSA and other enhancements. 3.8-Flash-Next with MXFP4 MoE, QuerySparse Attention; tracker #59575 |
| **AMD MI300X/MI325X (gfx942)** | In Progress | Mistral 5 NemoChonk Nano (95B/7B active, MXFP4); ROCm support PR #75802 |
| **NVIDIA SM120 (RTX PRO 6000 Blackwell)** | Landing | Qwen4-35B-A3B optimization (#75862): coalesced-K QSA, Humming MoE, GEMM tuning, batch invariance |
| **Intel CI** | CI Fixes | JSON rendering fix for reasoning tests (#75411) |

### 模型支持

| 模型 | 支持级别 | 备注 |
|-------|---------------|-------|
| **Qwen3-VL / Qwen3.5 / Kimi K2.5** | ViT CUDA Graph RFC进行中 | #38175 — 追踪Vision Transformer的完整图捕获 |
| **BAGEL** | PR已开 | ViT完整CUDA Graph支持 (#76042) |
| **Bailing V3 VL** | PR已开 | `mm_processor`优化 (#76041) |
| **Mistral 5 NemoChonk Nano** | PR已开 | ROCm gfx942支持 (#75802) |
| **Phi4Flash** | RFC | V1后端适配中 (#23957) |
| **DeepSeek-V4 / ERNIE 5.5 / DSA系列** | RFC | 稀疏注意力Transformer后端 (#72770) |
| **Muse-Glimmer-1.5** | PR已开 | SM120 + DFlash-2投机解码 (#75863) |

## 4. 性能与优化

### 内核与后端改进

| 类别 | 变更 | 影响 | PR/Issue |
|----------|--------|--------|----------|
| **ViT CUDA Graph** | 固定分辨率CLIP/SigLIP塔的完整图捕获 | 消除多模态编码器的内核启动开销 | #58122, #76042, #76041 |
| **量化 (NVIDIA)** | Marlin → Humming替换追踪器 | 覆盖Hopper/Blackwell的INT4/INT8 GPTQ/AWQ、FP8、MXFP8、MXFP4、NVFP4、MXFP6 | #65560 |
| **Qwen4-35B-A3B (SM120)** | Coalesced-K QSA、融合GEMM、HC调优、批不变性 | RTX PRO 6000 Blackwell上的主要收益 | #75862 |
| **Qwen4Exp (Split-K QSA)** | 预

留WorkspaceManager用于部分输出 | 修复不断增长的前缀批次的OOM问题 | #74773 |
| **DeepSeek V4.1 (SM80)** | Flash TP8的可选前缀内核 | 减少重复索引键评分的开销；消除丢弃分数的物化 | #76072 |
| **FlashInfer批不变性** | RL rollout logprob匹配 | 位对位训练器对齐 | #70948 |
| **PCIE IPC AllGather** | FlashInfer `PcieIpcAllGatherWorkspace`集成到`CudaCommunicator` | 减少小型张量并行的延迟 | #65359 |

我注意到几个关键的性能优化正在进行中。预分配工作区管理器解决了前缀批次的内存溢出问题，而Flash TP8的可选前缀内核则通过消除不必要的分数物化来提高效率。FlashInfer的批不变性集成确保了强化学习训练中的精确对齐。

对于硬件加速，RDNA架构的手写HIP内核在gfx115x上实现了显著的加速，而AITER稀疏MLA优化则通过跳过序列长度的D2H同步来消除阻塞。GDN混合批次的融合MTP解码和Mooncake KV连接器的生产者流水线并行支持进一步扩展了稀疏模型的部署能力。

内存层级方面，我正在推进透明大页和hugetlbfs后端的实现，以改进CPU主层的性能。同时，通过动态负载均衡调度和异步EPLB机制来优化张量并行与专家并行的重叠执行。

在稳定性方面，Qwen3.8的泰语正字法问题是高优先级，需要在根因查明前暂停生产部署。PP=4结合NCCL的n-gram投机解码也出现了引擎停止生成令牌的问题，正在调查H200 SM90上的具体表现。

此外，Responses API中的`top_logprobs`参数会将采样的令牌错误地报告为k-th最可能的令牌，需要修复以确保准确性。HTTP 200状态码返回的"abort"响应也存在逻辑问题需要处理。

Mistral Large 4的Responses API在使用`--tokenizer-mode mistral`标准格式时会失败，这是一个确认的bug。对于Transformers v5的测试覆盖率缺失和LoRA在强化学习后训练中的应用，需要通过多个RFC和子问题来推进解决方案。

NixlPushMode的可靠性问题已被列入路线图计划解决。对于应用开发者来说，多模态部署的用户应该密切关注ViT CUDA Graph的PR，特别是当延迟成为瓶颈时。

RL训练流程中的FlashInfer批不变性内核集成接近生产就绪状态，如果需要推理和训练之间的逐位logprob匹配，应该参与RFC验证用例。AMD ROCm用户需要关注#59575和#75802以获取MI355X和MI300X/MI325X支持的最新进展。

量化迁移方面，当Marlin到Humming的替换合并时需要验证精度，特别是对于Hopper/Blackwell架构上的INT4/INT8 GPTQ/AWQ工作负载。Nixl连接器改进和KV卸载后端的新选项（如`thp`和`hugetlbfs`）将改善大上下文工作负载的性能。结构化输出与推理功能的改进也需要关注。

对于泰语输出和多模态支持，应在根因查明前避免生产使用，投机解码与流水线并行配置的结合也需要谨慎处理。
</think>


# vLLM 项目日报 — 2026-12-21

---

## 1. 今日要点

vLLM 项目持续深耕多模态和量化基础设施。ViT 完整 CUDA Graph RFC（#38175，73 条评论）正快速推进，新的 PR 已为 BAGEL（#76042）和 Bailing V3 VL（#76041）启用了图捕获能力。Marlin→Humming 量化替换追踪器（#65560）预示着跨 NVIDIA 架构的重大内核现代化。在 AMD 一侧，Qwen3.8-Flash-Next 在 MI355X（gfx950）上的性能优化工作日趋成熟（#59575），而 FlashInfer 批不变性内核集成（#70948）为 RL 工作负载实现逐位 logprob 匹配的目标正在接近。

---

## 2. 发布与重大变更

| 项目 | 详情 | 参考 |
|------|---------|-----------|
| **过去 24 小时内无发布** | — | — |

> **注意：** v0.35.0 RC1（`0.35.0rc1.dev983`）正在积极开发中。使用 nightly 构建的用户应密切关注回归信号。

---

## 3. 新模型与硬件支持

### 硬件赋能

| 硬件 | 状态 | 详情 |
|----------|--------|---------|
| **AMD MI355X（gfx950）** | 进行中 | Qwen3.8-Flash-Next with MXFP4 MoE、QuerySparse Attention；tracker #59575 |
| **AMD MI300X/MI325X（gfx942）** | 进行中 | Mistral 5 NemoChonk Nano（95B/7B 活跃参数，MXFP4）；ROCm 支持 PR #75802 |
| **NVIDIA SM120（RTX PRO 6000 Blackwell）** | 落地中 | Qwen4-35B-A3B 优化（#75862）：coalesced-K QSA、Humming MoE、GEMM 调优、batch invariance |
| **Intel CI** | CI 修复 | 推理测试的 JSON 渲染修复（#75411） |

### 模型支持

| 模型 | 支持级别 | 备注 |
|-------|---------------|-------|
| **Qwen3-VL / Qwen3.5 / Kimi K2.5** | ViT CUDA Graph RFC 进行中 | #38175 — 追踪 Vision Transformer 的完整图捕获 |
| **BAGEL** | PR 已开 | 通过 `--compilation-config` 实现 ViT 完整 CUDA Graph（#76042） |
| **Bailing V3 VL** | PR 已开 | `mm_device_do_normalize` 支持（#76041） |
| **Mistral 5 NemoChonk Nano** | PR 已开 | ROCm gfx942 支持（#75802） |
| **Phi4Flash** | RFC | 需要 V1 后端移植；自定义 Mamba 层适配（#23957） |
| **DeepSeek-V4 / ERNIE 5.5 / DSA 系列** | RFC | 稀疏/压缩注意力 transformers 后端（#72770） |
| **Muse-Glimmer-1.5** | PR 已开 | SM120 + DFlash-2 投机解码，NVFP4 lm_head（#75863） |

---

## 4. 性能与优化

### 内核与后端改进

| 类别 | 变更 | 影响 | PR/Issue |
|----------|--------|--------|----------|
| **ViT CUDA Graph** | 固定分辨率 CLIP/SigLIP tower 的完整图捕获 | 消除多模态编码器的内核启动开销 | #58122、#76042、#76041 |
| **量化（NVIDIA）** | Marlin → Humming 替换追踪器 | 覆盖 Hopper/Blackwell 的 INT4/INT8 GPTQ/AWQ、FP8、MXFP8、MXFP4、NVFP4、MXFP6 | #65560 |
| **Qwen4-35B-A3B（SM120）** | Coalesced-K QSA、融合 GEMM、HC 调优、batch invariance | RTX PRO 6000 Blackwell 上的旗舰级收益 | #75862 |
| **Qwen4Exp（Split-K QSA）** | 为部分输出预置 WorkspaceManager | 修复不断增长的前缀批次的 OOM | #74773 |
| **DeepSeek V4.1（SM80）** | Flash TP8 的可选前缀内核 | 减少重复索引键评分开销；消除丢弃分数的物化 | #76072 |
| **FlashInfer 批不变性** | RL rollout logprob 匹配 | 逐位训练器对齐 | #70948 |
| **PCIE IPC AllGather** | FlashInfer `PcieIpcAllGatherWorkspace` 接入 `CudaCommunicator` | 减少小规模 TP all-gather 延迟（DeepSeek-V4.1 Engram/compressor/drafter） | #65359 |
| **Triton eager attention** | 缓存 K/V view 重推导修复 | 消除每次 attention 调用后的冗余 transpose/split | #64572 |
| **ROCm RDNA WMMA** | 手写 HIP 内核用于 W4A16 MoE GEMM1（gfx115x） | 前缀阶段比 Triton 快 1.5 倍 | #69480 |
| **AITER 稀疏 MLA（ROCm）** | 跳过 `seq_lens` D2H 同步到元数据 key | 消除每次 decode 步骤的阻塞拷贝 | #58710 |
| **GDN 混合批次** | spec-prefix 切片用于融合 CUDA MTP decode | 启用混合批次上的融合 MTP + gated RMSNorm | #71075 |
| **Mooncake KV Connector** | HiSparse host-pool 导入的 Producer PP > 1 | 流水线并行稀疏 MLA 前缀器 → PP=1 HiSparse 解码器 | #70358 |

### 内存与卸载

| 功能 | 状态 | 详情 |
|---------|--------|----------|
| **THP 后端** | PR 已开 | CPU 主层的透明大页（`madvise MADV_HUGEPAGE`）；`cpu_memory_backend: "thp"` | #74138 |
| **hugetlbfs 后端** | PR 已开 | CPU 层的可写 hugetlbfs 挂载选项 | #75105 |
| **外部 KV 内存** | RFC | `update_state_after_alloc` 字节分配回调，用于弹性分配器 | #75953 |

### 调度与并行化

| 功能 | 状态 | 详情 |
|---------|--------|---------|
| **PCP size kernel** | Bugfix PR | 修复 rank 本地前缀行的内核 block table 大小（#75453） |
| **TP+EP 重叠** | PR 已开 | `TP>1, EP>1, DP=1` 前缀的 DBO 调度；恢复约 37–39% GPU 墙钟时间 | #72854 |
| **Async EPLB** | PR 已开 | 每层 futures + 显式 runner 状态替换 12 个共享可变字段 | #67020、#67019 |

---

## 5. 稳定性与回归

### 关键 / 高严重性

| Bug | 严重性 | 描述 | 临时方案 / 修复 |
|-----|----------|-------------|------------------|
| **Qwen3.8 泰语正字法损坏** | 高 | 与相同 QSA 预算下 clean llama.cpp 相比，输出系统性畸变；每 1000 token 缺陷 12–18 处 | 根因调查中（#54739） |
| **PP=4 + NCCL + ngram 投机解码** | 高 | 引擎停止产 token → `RPC call to take_draft_token_ids timed out` | 调查中；影响 H200 SM90 上的 Qwen3.6-35B-A3B（#74711） |
| **P/D 前缀 shutdown** | 中 | 非 admitted 请求返回 HTTP 200 "abort"；缺失 remote_block_ids 时 decode 引擎退出 | 调查中；NIXL pull mode P/D、wide-EP（#75317） |
| **Responses API `top_logprobs`** | 中 | 当采样选中 top-k 之外时，列出采样的 token 而非 k-th 最可能的 token | 修复进行中（#72314） |
| **Mistral Large 4 Responses API** | 中 | 标准 Responses 格式下 `--tokenizer-mode mistral` 的 `POST /v1/responses` 失败 | Bug 已确认（#64789） |

### 中等严重性 / 已知问题

| 问题 | 状态 | 备注 |
|-------|----------|-------|
| **Transformers v5 测试覆盖率** | 追踪中 | 部分测试跳过/上限；子 issue 追踪各失败项（#38379） |
| **RL 后训练的 LoRA** | RFC 进行中 | 从 3 个先前 issue 识别出 8 个缺口；每个条目有负责人（#70525） |
| **NixlPushMode 可靠性** | 路线图 | 为编排层就绪性规划增强功能清单（#48633） |
| **`--index-strategy` 文档不符** | Doc bug | pip 安装路径中该选项不存在（#39462） |

---

## 6. 对应用开发者的意义

### 立即行动项

1. **多模态部署（Qwen3-VL、Kimi K2.5、BAGEL、Bailing V3 VL）：** 关注 ViT CUDA Graph PR（#58122、#76042、#76041）。如果延迟受限，可在合并后通过 `--compilation-config '{"cudagraph_forward": true}'` 评估启用图捕获。

2. **RL 训练流水线（verl、TRL、ROLL 等）：** FlashInfer 批不变性内核集成（#70948）接近生产就绪。如果你依赖推理和训练之间的逐位 logprob 匹配，请参与 RFC 验证你的用例。

3. **AMD ROCm 用户：** MI355X 上的 Qwen3.8-Flash-Next 支持日趋成熟。如果在 gfx950 上运行 MXFP4 MoE 模型，请跟踪 #59575 的上游进展。等待 Mistral 5 NemoChonk 的 MI300X/MI325X 用户应跟踪 #75802。

4. **量化迁移：** Marlin→Humming 替换（#65560）落地时需要验证。Humming 在 Hopper/Blackwell 上的架构特定路径应能提升性能，但请为 INT4/INT8 GPTQ/AWQ 工作负载验证精度。

### 近期关注事项

- **Nixl connector 改进**（#72414、#48633）：如果运行在编排器后的 P/D 部署，即将推出的可靠性修复将减少边缘情况下的卡顿。
- **KV 卸载后端**：新的 `thp` 和 `hugetlbfs` 选项（#74138、#75105）提升了 CPU 主层在大上下文工作负载上的性能。合并后评估。
- **带推理的结构化输出**：#66230（从缓存模板填充未约束的位掩码行）降低了"思考"token 的语法开销。

### 密切监控

- **Qwen3.8-Flash-Next 泰语输出**（#54739）：如果泰语输出质量至关重要，在根因查明前避免生产使用。
- **投机解码 + PP=4**（#74711）：在 NCCL 传输问题解决前，避免在 H200 上使用此配置。

---

## 快速链接

| 资源 | 链接 |
|----------|-----|
| 主仓库 | https://github.com/vllm-project/vllm |
| Issue 追踪器 | https://github.com/vllm-project/vllm/issues |
| 讨论（RFC） | https://github.com/vllm-project/vllm/discussions |
| vLLM 文档 | https://docs.vllm.ai/ |
| Nightly 构建 | `pip install vllm --pre --index-url https://wheels.vllm.ai/nightly` |

---

*日报基于 2026-12-21 的 GitHub 活动生成。所有 issue/PR 编号均指向 `vllm-project/vllm` 仓库。*

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to:

1. Output ONLY the translation - no preamble, no explanation, no markdown fences
2. Preserve the Markdown structure exactly: headings, tables, lists, blockquotes, bold/italic, horizontal rules, emoji
3. Keep URLs, link targets, code spans, code blocks, numbers and dates verbatim
4. Keep project names, repository slugs, usernames, version tags, file paths and API/config identifiers in their original form
5. Use natural technical Chinese - not literal word-for-word

Let me translate this carefully:

---

# SGLang Digest — 2026-12-21

## 1. Today's Highlights

The SGLang project continues active development across multiple fronts: a critical fix for DeepSeek's shared expert duplication under CUDA graph replay landed (#59985), AMD ROCm upstreaming work is accelerating with new Triton fusion paths (#57935, #56322), and the CI infrastructure is under heavy babysitting with 501 comments on the flaky test tracker (#42752). Three bug-fix PRs related to stop-sequence handling in reasoning models were merged, resolving long-standing issues with agent loop fidelity.

---

The translation should be natural Chinese technical writing. Let me work through this section by section:

"Today's Highlights" - "今日要点"

"SGLang project continues active development across multiple fronts" - "SGLang 项目在多个方向上持续活跃开发"

"critical fix for DeepSeek's shared expert duplication under CUDA graph replay landed" - "修复了 DeepSeek 在 CUDA Graph 重放时共享专家重复计算的关键问题"

"AMD ROCm upstreaming work is accelerating with new Triton fusion paths" - "AMD ROCm 上游推进工作正在加速，新的 Triton 融合内核陆续提交"


"CI infrastructure is under heavy babysitting with 501 comments on the flaky test tracker" - "CI 基础设施需要持续人工介入，flaky test 追踪 issue 已积累 501 条评论"

"Three bug-fix PRs related to stop-sequence handling in reasoning models were merged" - "三个与推理模型 stop-sequence 处理相关的 bug 修复 PR 已合并"

"resolving long-standing issues with agent loop fidelity" - "解决了 agent 循环忠实度方面的长期问题"

---

Let me continue with the full translation now.
</think>


# SGLang 技术速报 — 2026-12-21

## 1. 今日要点

SGLang 项目在多个方向上持续推进：DeepSeek 在 CUDA Graph 重放时共享专家重复计算的关键修复已合并 (#59985)，AMD ROCm 上游推进工作加速，新 Triton 融合内核陆续提交 (#57935, #56322)，CI 基础设施处于高维护状态，flaky test 追踪 issue 已积累 501 条评论 (#42752)。三个与推理模型 stop-sequence 处理相关的 bug 修复 PR 已合并，解决了 agent 循环忠实度的长期问题。

## 2. 版本发布与破坏性变更

- **近 24 小时内无新版本发布。**
- 未宣布任何破坏性变更。

## 3. 新模型与硬件支持

| 项目 | 描述 | PR/Issue |
|------|-------------|----------|
| **Step-3.5/3.7 Flash on Intel Xeon** | 在 CPU 上启用 `stepfun-ai/Step-3.5-Flash`、`-FP8`、`Step-3.7-Flash`、`-FP8`，包括 288 专家 MoE 支持。 | [#56379](https://github.com/sgl-project/sglang/pull/56379)（已关闭） |
| **DeepSeek chat prefix completion** | SGLang 现已支持官方 DeepSeek API 的写法（最终 assistant 消息上 `"prefix": true`）。 | [#59665](https://github.com/sgl-project/sglang/pull/59665) |
| **AMD RDNA3/RDN4 (gfx1100/gfx1201)** | CI 和上游推进计划已确立；ROCm 多卡支持持续扩展。 | [#46900](https://github.com/sgl-project/sglang/issues/46900) |
| **gfx1151 (Ryzen AI MAX 395) diffusion 路径** | 为 RDNA 3.5 新增 Triton 密集注意力 prefill 内核；消除非连续张量开销。 | [#46515](https://github.com/sgl-project/sglang/pull/46515) |

## 4. 性能与优化

| 优化项 | 详情 | PR/Issue |
|--------------|---------|----------|
| **DeepSeek 共享专家去重** | 修复了 DP attention + CUDA Graph 重放场景下共享专家的重复计算问题。影响 DeepSeek-V4.1-Flash-1017。 | [#59985](https://github.com/sgl-project/sglang/pull/59985) |
| **Qwen4 HC combine + RMSNorm 融合（H20）** | 将 BF16 残差写入与逐分支 RMSNorm 融合，消除冗余内存访问；Qwen4-35B-A3B-FP8 每 decode 步 79 个融合操作。 | [#59262](https://github.com/sgl-project/sglang/pull/59262) |
| **CPU MXFP4 W4A8 快速路径** | 为 Intel Xeon 上的 MXFP4 量化权重新增 AMX-INT8 计算路径，峰值吞吐相比现有 W4A16 BF16 路径翻倍。 | [#57155](https://github.com/sgl-project/sglang/pull/57155) |
| **AMD gfx1151 block-FP8 MoE tiles** | 为 Radeon 8060S 上的 256 专家 Qwen4-35B-A3B-FP8 decode 调优 Triton tile 配置。 | [#57935](https://github.com/sgl-project/sglang/pull/57935) |
| **AMD MOSS RMSNorm 位精确融合** | 将 CUDA 融合移植到 HIP；消除 gfx1151 上约 3% 的端到端延迟回退。 | [#56322](https://github.com/sgl-project/sglang/pull/56322) |
| **AMD SiLU-mul 融合** | 在 ROCm 上启用 `fused_silu_mul_bitexact`，用于 Qwen-Image 2.1 FFN 路径。 | [#44037](https://github.com/sgl-project/sglang/pull/44037) |
| **弹性 EP 专家预热** | 在退役节点 drain 期间预热孤立专家，避免 DeepSeek-V3 缩容（EP40→32）时出现 10–30 秒卡顿。 | [#58126](https://github.com/sgl-project/sglang/pull/58126) |
| **调试回放工具** | 新增 `debug_utils` 支持单卡 prefill/decode 步骤的录制与回放，便于定位不确定性来源。 | [#59978](https://github.com/sgl-project/sglang/pull/59978) |

## 5. 稳定性与回退

| 严重程度 | 问题 | 状态 | 修复 PR |
|----------|-----|--------|--------|
| **🔴 高** | DeepSeek-V4.1-Flash 长输出漂移（CUDA Graph + DP attention 下共享专家重复计算） | Open | [#59985](https://github.com/sgl-project/sglang/pull/59985) |
| **🔴 高** | Qwen3-VL 多张大图并发时 scheduler OOM（每个 batch 一次 ViT forward） | Open | [#55738](https://github.com/sgl-project/sglang/issues/55738) |
| **🟠 中** | ROCm Phi-3-mini-4k-instruct 使用 `aiter` attention 后端时输出无意义（MI300X 上 Triton 后端正常） | Open | [#59561](https://github.com/sgl-project/sglang/issues/59561) |
| **🟠 中** | FlashInfer prefill 非分割不变量：radix-cache 命中或 chunked prefill 导致 Qwen3.5 混合 GDN 模型 greedy 输出翻转 | Open | [#46259](https://github.com/sgl-project/sglang/issues/46259) |
| **🟠 中** | GLM-5.3-Flash MTP + prefill CP 在 `cp_interleave_input_ids` 中崩溃（prompt pad 到更大 bucket 时） | Open | [#56122](https://github.com/sgl-project/sglang/issues/56122) |
| **🟠 中** | DeepSeek-V4.1-Flash pre_from_prev + CP8：`moe_fused_gate` 中 MoE router `input_ids` shape 不匹配 | Open | [#52215](https://github.com/sgl-project/sglang/issues/52215) |
| **🟡 低** | 非流式 flush 在强制流间隔时可能吐出 stop-string 片段 | Open | [#58215](https://github.com/sgl-project/sglang/pull/58215) |
| **🟡 低** | DSpark FlashInfer softmax q>1.0 触发无条件拒绝 | Open（不活跃） | — |
| **✅ 已修复** | Anthropic 端点 stop sequence 报告、reasoning 阶段跳过与 trim 锚定 | 已合并 | [#33153](https://github.com/sgl-project/sglang/pull/33153)、[#33152](https://github.com/sgl-project/sglang/pull/33152)、[#33151](https://github.com/sgl-project/sglang/pull/33151) |

**CI 健康状况**：CI 追踪 issue（#17050，2026-12-21 01:28 UTC 更新）报告 `main` 分支上 **1 个 broken、19 个 flaky、978 个 recently fixed** 测试。专用 flaky test 追踪 issue（#42752）已积累 501 条评论，`/sglang-pr-babysit` Claude Code 工作流正在运行中。

## 6. 对应用开发者的建议

1. **推理模型 agent 循环可靠性提升。** 三个已合并的 PR 修复了模型在 thinking 块中输出时 stop-sequence 的处理——reasoning 阶段字面引用的 stop strings 不再导致请求过早终止，且 `stop_sequence` 现已正确报告给调用方。推荐所有 agent 部署场景升级。

2. **DeepSeek-V4.1-Flash 部署应测试生成漂移。** 若在使用 DP attention + CUDA Graph，请在该 PR (#59985) 合入后尽快应用。共享专家重复计算 bug 可能在多轮长对话中静默破坏输出。

3. **AMD GPU 用户：ROCm 支持正在快速成熟。** gfx1151 和 gfx1100/gfx1201 的新 Triton 内核正在陆续提交；如使用 Ryzen AI MAX 395 或 MI300X，与 CUDA 的性能差距正在缩小。HostShmAllreduce RFC（#59387）旨在填补 PCIe 多卡场景的最后短板。

4. **多图 Qwen3-VL 工作负载：限制并发。** Issue #55738 表明在单请求中批量处理多张大图会导致 scheduler OOM。在修复上线前，请将大图请求串行处理或设置显式并发限制。

5. **Intel Xeon CPU 推理现已支持 Step 模型与 MXFP4 量化。** 如需 CPU-only 服务，新增的 W4A8 INT8 路径（#57155）为 MXFP4 量化 MoE 模型提供显著更高的吞吐。

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

<think>The user wants me to translate a technical digest about llama.cpp from English to Simplified Chinese. Let me translate this carefully, maintaining the structure, tables, formatting, and technical terminology while ensuring natural Chinese technical writing.

Let me go through it section by section:

1. Title and date
2. Section 1 - Today's Highlights
3. Section 2 - Releases & Breaking Changes (table)
4. Section 3 - New Model & Hardware Support (table)
5. Section 4 - Performance & Optimization (tables)
6. Section 5 - Stability & Regressions (table)
7. Section 6 - What This Means for Application Developers (table)
8. Footer

Key terms to handle:
- "digest" → 摘要/简报
- "Highlights" → 今日要闻
- "Releases & Breaking Changes" → 发版与变更
- "landed" (landed PRs) → 已合并/已上线
- "in review" → 审核中/PR 阶段
- "Correctness" → 正确性问题
- "Performance Regression" → 性能回退
- "Crash" → 崩溃
- "backend" → 后端
- "kernel" → 内核/核函数
- "prefill" → 预填充
- "TTFT" → TTFT（首 Token 耗时）
- "MoE" → MoE（混合专家）
- "quantization" → 量化
- "re-quantize" → 重量化
- "attention scores" → 注意力分数
- "fused ops" → 融合算子
- "GQA" → GQA（分组查询注意力）
- "sliding-window" → 滑动窗口
- "RMSNorm" → RMSNorm


- "Flash Attention" → Flash Attention
- "speculative decoding" → 投机解码
- "MTP" → MTP（多 Token 预测）
- "ubatch" → 微批次
- "workgroup" → 工作组
- "tile" → 分块/瓦片
- "llama.cpp" → llama.cpp (keep as-is)

I'll maintain the table structure, horizontal rules, bold text, emoji indicators, and URLs exactly as they are in the source material.
</think>


# llama.cpp 简报 — 2026-12-21

## 1. 今日要闻

llama.cpp 在过去 24 小时内完成了针对 OpenCL 和 CUDA 后端的大量后端优化，包括面向 Adreno 850 的 int8 注意力分数核函数以及融合残差加法的运算。新增了 **Quark** 模型架构（QuarkForCausalLM），采用混合滑动窗口/全局注意力设计；一项 MoE 缓存预热功能正在审核中，有望消除专家缓存部署中首请求的 TTFT 延迟。

---

## 2. 发版与变更

| 提交 | 变更 | 影响 |
|--------|--------|--------|
| `b13559` | **模型：Quark (QuarkForCausalLM)** — 16 层混合架构：12 层局部层（滑动窗口 256 + 门控短距卷积）+ 4 层全局 GQA 层 | 新模型支持 |
| `b13551` | **CUDA：MMQ MMA 路径中加载时将 IQ2_S 重量化至 Q8_0** — 使用 c=2 的精确最大子块重打包 | IQ2_S 在多查询路径上的精度改善 |
| `b13550` | **CUDA：简化 MMVQ 内核启动** — grid/block 维度统一计算一次，多 Token MoE 路径共享融合检查 | 可维护性改进；无行为变更 |

**无破坏性 API 变更**。

---

## 3. 新模型与硬件支持

| 模型 / 架构 | 后端 | 说明 |
|---------------------|---------|-------|
| **Quark / QuarkForCausalLM** | CPU/OpenCL/CUDA | 16 层混合架构：12 层局部（窗口-256 滑动注意力 + 门控卷积）+ 4 层全局 GQA 层 |
| **Nemotron-H / Nemotron-H-MoE** | CUDA | 递归状态缓存量化（`-cts`）支持，位于 PR [#35344](https://github.com/ggml-org/llama.cpp/pull/35344) — 将 `#35257` 的紧凑缓存扩展至 Mamba-2 混合架构 |

**OpenCL Adreno 850** 编译器版本解析现已支持 changelist 格式的驱动字符串（如 `"OpenCL 3.0 QUALCOMM build: 900.0 Compiler 7327125/3"`），不再强制要求 `E17.xx` 格式（`b13555`）。

**Hexagon NPU** 现已接入 ggml 工具链清单，用于 SDK/容器选择，实现工具链与构建脚本之间的元数据发现和编译器验证共享（`b13552`）。

---

## 4. 性能与优化

### 已合并（过去 24 小时）

| 提交 | 领域 | 优化 | 详情 |
|--------|------|-------------|---------|
| `b13558` | OpenCL | Int8 注意力分数 | Head 512，共享 score 工作在 Head 256 上，面向 **Adreno 850** |
| `b13557` | OpenCL | 门控 delta net + Mamba2 ssm_scan | 分块预填充、递归缓存融合、行折叠 |
| `b13554` | OpenCL | RMSNorm 融合 | 将残差加法融合入后续 RMS_NORM — 每个 transformer block 从两次内核调用合并为一次 |
| `b13556` | OpenCL | Q4_0 转置 | 恢复 bin 内核权重时使用 32 位转置 |
| `b13550` | CUDA | MMVQ 内核 | 简化启动代码，多 Token MoE 路径共享融合检查 |
| `b13551` | CUDA | IQ2_S 重量化 | MMQ MMA 路径加载时重量化至 Q8_0 |
| `b13549` | 模型 | GPT-NeoX 默认值 | 默认激活函数改为 GELU_ERF；保存/加载隐藏激活函数元数据 |

### 审核中（PR）

| PR | 领域 | 优化 | 预期影响 |
|----|------|-------------|-----------------|
| [#35301](https://github.com/ggml-org/llama.cpp/pull/35301) | MoE 缓存 | 模型加载时缓存预热 | 消除专家缓存场景下长提示的首请求 TTFT 惩罚 |
| [#33815](https://github.com/ggml-org/llama.cpp/pull/33815) | CUDA/HIP | FlashAttention 分块内使用 FP32 累加 | 正确性修复 — 防止半精度累加停滞 |
| [#34982](https://github.com/ggml-org/llama.cpp/pull/34982) | CUDA | Hopper 扩展小-k MMVQ | Q4/Q5/Q6_K 融合运算下 token 生成加速 1.01–1.34× |
| [#35270](https://github.com/ggml-org/llama.cpp/pull/35270) | LLM | 注意力掩码填充优化 | 消除 2048-token 批次上约 7ms 的 CPU 开销 |
| [#34423](https://github.com/ggml-org/llama.cpp/pull/34423) | Vulkan | Arc Alchemist dGPU Xe flash attention | 在 DG2 独立显卡上启用 coopmat 预填充路径 |
| [#34845](https://github.com/ggml-org/llama.cpp/pull/34845) | Metal | Apple M5 MMA 上界 | 将小行数 MMA 阈值从 16 提升至 32 行（Q4/Q8_K） |
| [#35323](https://github.com/ggml-org/llama.cpp/pull/35323) | CPU (POWER10) | Q4_K MMA 内核 | `xvi8ger4pp` 实现 8×4 重打包；ppc64le 上首个重打包 Q4_K 路径 |

---

## 5. 稳定性与回退

| 严重级别 | 问题 | 后端 | 状态 |
|----------|-------|---------|--------|
| 🔴 **正确性** | Mistral 5 Nano Flash Attention 在 ROCm 上 ubatch 64 后多倾斜（multi-tilt）bug — 结果错误 | HIP/ROCm | 开启中 [#35129](https://github.com/ggml-org/llama.cpp/issues/35129) |
| 🔴 **正确性** | AMD RDNA3 Vulkan 上 coopmat1 flash attention：被遮罩 KV 单元格 V 为负时输出改变 1 个 fp16 尾数位（`0 × −0 = −0`） | Vulkan | 开启中 [#34760](https://github.com/ggml-org/llama.cpp/issues/34760) |
| 🟠 **崩溃** | CUDA 上 `--spec-type draft-mtp` 深度 ≥ 2 运行 Qwen4-35B-A3B (qwen4exp) 时非法内存访问 | CUDA | 开启中 [#33673](https://github.com/ggml-org/llama.cpp/issues/33673) |
| 🟠 **性能回退** | MTP 模型使用 `--spec-type draft-mtp` 时 HIP 预填充吞吐量下降约 80%（Vulkan 无此问题） | HIP | 开启中 [#31495](https://github.com/ggml-org/llama.cpp/issues/31495) |
| 🟠 **性能回退** | 自 b12211 起 aarch64 CPU 上多模态提示处理慢约 3.5 倍（F16 mmproj） | CPU (arm64) | 开启中 [#32712](https://github.com/ggml-org/llama.cpp/issues/32712) |
| 🟡 **正确性** | SYCL bf16 GEMV 缺少 F16 快速路径链 → Qwen4-A3B ple_conv1d 减速高达 1319 倍 | SYCL | 开启中 [#34322](https://github.com/ggml-org/llama.cpp/issues/34322) |
| 🟡 **正确性** | Vulkan (RADV gfx1100)：Qwen4-35B-A3B IQ3_S + `--ple` 输出退化为 `'0000...'` 乱码 | Vulkan | 开启中 [#34525](https://github.com/ggml-org/llama.cpp/issues/34525) |
| 🟡 **正确性** | DFlash2 + `--split-mode tensor` 在后端元数据（backend-meta）图分配时 GGML_ASSERT 崩溃 | 全 GPU | 开启中 [#28777](https://github.com/ggml-org/llama.cpp/issues/28777) |

**已修复关闭：**
- `#27725` — CUDA 内存泄漏（2026-12-21 关闭）
- `#29811` — Qwen3.8 flash + MTP 启动时断言（2026-12-21 关闭）

---

## 6. 应用开发者须知

| 要点 | 说明 |
|----------|--------|
| **MoE 部署应开启缓存预热** | PR #35301 的缓存预热功能将显著改善使用 `--moe-cache-mib` 时首请求的 TTFT。如需禁用，请关注环境变量 `LLAMA_MOE_CACHE_WARMUP=0`。 |
| **移动端 OpenCL 性能提升** | Adreno 850 用户（骁龙 X Elite）将受益于 int8 注意力核函数以及融合的 delta-net / Mamba2 运算。编译器版本解析修复确保新驱动也能运行这些优化。 |
| **当前应避免 HIP + MTP 组合** | 在 HIP/ROCm 上使用 MTP 的投机解码存在约 80% 的预填充性能回退。CUDA 和 Vulkan 路径不受影响；多卡 ROCm 机器建议回退至 CUDA，直到 #31495 修复。 |
| **arm64 多模态推理存在性能问题** | 在 Apple Silicon 或 aarch64 服务器上运行视觉语言模型时，b12211+ 版本对图文混合工作负载有影响。请跟踪 #32712 修复进展，或暂时回退到 b12211 之前版本用于多模态场景。 |
| **Qwen4-expert 模型量化选择需谨慎** | MMQ CUDA 路径上 IQ2_S 现已重量化至 Q8_0 以保证正确性，但 Vulkan RADV 在 RDNA3 上 IQ3_S + `--ple` 仍有问题。生产环境 Qwen4 部署建议选用 Q4_K 或 Q8_0，直到 #34525 修复。 |
| **POWER10 用户获得 Q4_K 加速** | ppc64le 平台新的 Q4_K MMA 内核提供了首个重打包路径，预计将显著改善 POWER 架构 GGUF 工作负载的提示处理性能。 |

---

*本简报数据来源于 ggml-org/llama.cpp master 分支，2026-12-21。*

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

<think>The user wants me to translate the technical report from English to Simplified Chinese. I need to:

1. Translate all the English text to Simplified Chinese
2. Keep all formatting (Markdown structure, tables, headings, lists, etc.)
3. Keep URLs, code references, issue numbers, version tags, etc. as-is
4. Use natural technical Chinese register
5. Output ONLY the translation, no preamble or explanation

Let me translate section by section carefully.

Key technical terms to handle:
- "Digest" - 简报/摘要
- "Highlights" - 今日要点
- "Breaking Changes" - 破坏性变更
- "Releases" - 发布版本
- "Model & Hardware Support" - 模型与硬件支持
- "Performance & Optimization" - 性能与优化
- "Stability & Regressions" - 稳定性与回归问题
- "Critical/High/Medium/Low" severity levels
- "embedding normalization" - 向量归一化
- "fsync" - fsync（保持英文，这是系统调用名）
- "blob" - blob（保持英文，这是技术术语）
- "GPU" - GPU（保持英文）
- "VRAM" - VRAM（保持英文）
- "OOM" - OOM（内存不足）
- "crash" - 崩溃
- "segfault" - 段错误/segfault
- "regression" - 回归
- "flash attention" - Flash Attention（可保留英文）
- "llama.cpp" - llama.cpp（保持）
- "HIP graphs" - HIP 图
- "ROCm" - ROCm（保持）
- "Metal" - Metal（保持）
- "Apple Silicon" - Apple Silicon（保持）
- "Blackwell" - Blackwell（保持）
- "Pascal" - Pascal（保持）


- "Gemma 4 31B" - Gemma 4 31B（保持型号名）
- "qwen3:32b" - qwen3:32b（保持型号名）
- "Muse Glimmer 1.5" - Muse Glimmer 1.5（保持）
- "CWE-428" - CWE-428（安全标准编号，保持）
- "FHS" - FHS（文件系统层次标准，保持）

Now I'll translate the content carefully.
</think>


# Ollama 简报 — 2026-12-21

## 1. 今日要点

今日有两个正确性缺陷以 PR 形式合入：一个是向量归一化静默失败——float32 累加溢出导致 scale=0，进而返回全零向量（[#20720](https://github.com/ollama/ollama/pull/20720)）；另一个是音频转录在片段边界处插入多余的空格（[#20722](https://github.com/ollama/ollama/pull/20722)）。同时，llama.cpp 升级至 b13514 解决了 Muse Glimmer 1.5 在 RTX 4090 上的图像描述回归问题（[#20713](https://github.com/ollama/ollama/pull/20713)），一项有针对性的 ROCm 修复禁用了 gfx1150 上 Gemma 4 31B 的 HIP 图以防止段错误（[#20702](https://github.com/ollama/ollama/pull/20702)）。过去 24 小时内无新版本发布。

---

## 2. 发布版本与破坏性变更

| 项目 | 详情 | 链接 |
|------|--------|------|
| **无新版本** | 过去 24 小时内无发布。最近稳定版仍为 v0.40.25（main 分支位于 `8a71c43b`）。 | — |

**今日无 API 或配置层面的破坏性变更。**

---

## 3. 新模型与硬件支持

| 类别 | 项目 | 状态 | 链接 |
|----------|------|--------|------|
| **新集成** | `kin` — AGPL-3.0 许可的 macOS 菜单栏助手，支持本地 Ollama、网络 Ollama 及 OpenAI 兼容后端 | PR 已合入 | [#20725](https://github.com/ollama/ollama/pull/20725) |
| **新集成** | `SideNote Pro` — Windows 桌面应用，通过本地 Ollama 提供文本改写/翻译/摘要功能 | PR 已合入 | [#20718](https://github.com/ollama/ollama/pull/20718) |
| **模型请求** | Terminus 1（1.7B，`spark2_5` 架构，32K–1M 上下文，7 种印度语言） | 开放请求 | [#20528](https://github.com/ollama/ollama/issues/20528) |
| **功能请求** | 通过集成 sdcpp 后端（借鉴 llamacpp 设计）原生支持文生图 | 开放请求 | [#20717](https://github.com/ollama/ollama/issues/20717) |

**今日无新增 CUDA/ROCm/Metal 后端或量化格式。**

---

## 4. 性能与优化

| PR | 领域 | 变更内容 | 链接 |
|----|------|--------|------|
| #20726 | VRAM 预加载 | 在预加载 vision-text 和 vision-ocr 模型前增加 VRAM 驻留检查，防止 8 GiB GPU 预算不足时 OOM（例如 Qwen 3.6 27B 需要 17.5 GiB） | [#20726](https://github.com/ollama/ollama/pull/20726) |
| #20174 | GPU 调度 | 将 VRAM 回收操作限定于当前退役的 GPU，防止在另一块卡上的释放操作错误唤醒已排队等待仍被占用目标的加载任务 | [#20174](https://github.com/ollama/ollama/pull/20174) |
| #20640 | MLX / Apple Silicon | 在软驱逐时保留可复用的对齐预填充检查点，减少批量对齐模型（例如 Inkling 2）的冗余重计算 | [#20640](https://github.com/ollama/ollama/pull/20640) |
| #20714 | OpenAI 兼容性 | 在 `/v1/responses` 输入组装时去重字符串拼接——512 个 256 字节片段先前分配约 34 MiB；现改为收集至单一缓冲区 | [#20714](https://github.com/ollama/ollama/pull/20714) |
| #20723 | 内存 | 移除 HarmonyParser 中未使用的 `lifetimeAcc` 缓冲区——此前每个请求的流式输出都在此累积第二份完整副本 | [#20723](https://github.com/ollama/ollama/pull/20723) |
| #20703 | 指标 | 在计时指标中保留亚毫秒精度（此前被 `Duration.Milliseconds()` 截断） | [#20703](https://github.com/ollama/ollama/pull/20703) |
| #20709 | 上传可靠性 | 防止重试已被 registry 接受的 blob 上传分块，避免网络抖动时出现 404 `BLOB_UPLOAD_INVALID` 错误 | [#20709](https://github.com/ollama/ollama/pull/20709) |

---

## 5. 稳定性与回归问题

按估计严重程度排序：

### 严重（正确性 / 数据完整性）
| # | 问题 | 严重程度 | 修复 PR | 链接 |
|---|-------|----------|--------|------|
| 1 | **向量归一化静默返回零向量** — float32 累加溢出导致 scale=0，返回全零向量但 HTTP 状态仍为 200 | 严重 | [#20720](https://github.com/ollama/ollama/pull/20720)（已合入） | [#20719](https://github.com/ollama/ollama/issues/20719) |
| 2 | **Blob/清单写入缺少 `fsync`** — rename 前未调用 fsync，掉电后遗留 0 字节文件，导致删除和 GC 失败；新版写入器已调用 `tmp.Sync()` | 严重 | — | [#20704](https://github.com/ollama/ollama/issues/20704) |
| 3 | **损坏的 blob 无法检测或修复** — `ollama pull` 报告成功但摘要错误；`systemctl restart` 无法修复 | 高 | — | [#17520](https://github.com/ollama/ollama/issues/17520) |

### 高（崩溃 / 可靠性）
| # | 问题 | 严重程度 | 修复 PR | 链接 |
|---|-------|----------|--------|------|
| 4 | **Muse Glimmer 1.5 图像请求在 RTX 4090 上返回 HTTP 500 / token 重复**（llama.cpp b13494 投影层回归） | 高 | [#20713](https://github.com/ollama/ollama/pull/20713)（已合入，升级至 b13514） | [#20712](https://github.com/ollama/ollama/issues/20712) |
| 5 | **Gemma 4 31B 在 AMD Radeon 890M（gfx1150，ROCm）上段错误** — 偶发；`OLLAMA_FLASH_ATTENTION=0` 未可靠禁用 | 高 | [#20702](https://github.com/ollama/ollama/pull/20702)（已合入） | [#20691](https://github.com/ollama/ollama/issues/20691) |
| 6 | **RTX 5060 Laptop 上 `fattn-mma-f16.cuh` CUDA 崩溃** — Blackwell + CUDA；`OLLAMA_FLASH_ATTENTION=0` 未被正确处理 | 高 | — | [#20655](https://github.com/ollama/ollama/issues/20655) |
| 7 | **qwen3:32b 在 GTX 1060（Pascal sm_61）上报错** — 升级至 0.40.23 后失效；0.40.22 正常 | 高 | — | [#20619](https://github.com/ollama/ollama/issues/20619) |

### 中（正确性 / 用户体验）
| # | 问题 | 严重程度 | 修复 PR | 链接 |
|---|-------|----------|--------|------|
| 8 | **MLX runner 内存泄漏** — 前缀缓存快照被换出但永不回收；M5 Ultra 256 GB 上每个不同提示词增长约 0.6 GiB | 中 | — | [#19891](https://github.com/ollama/ollama/issues/19891) |
| 9 | **Windows 自动启动路径未加引号（CWE-428）** — 配置文件中路径含空格时触发"你想要如何打开此文件？" | 中 | — | [#20671](https://github.com/ollama/ollama/issues/20671) |
| 10 | **Windows 静默更新后启动应用** — `winget`/UniGetUI 自动启动 `ollama app.exe`，即使 Ollama 此前处于关闭状态 | 中 | [#20716](https://github.com/ollama/ollama/pull/20716)（已合入） | [#20715](https://github.com/ollama/ollama/issues/20715) |
| 11 | **音频转录在标点符号前添加空格** — 片段边界处 | 中 | [#20722](https://github.com/ollama/ollama/pull/20722)（已合入） | [#20721](https://github.com/ollama/ollama/issues/20721) |
| 12 | **0.35.1 中 gl-ocr 回归** — HTML 表格输出被替换为纯文本 / 循环输出 | 中 | — | [#18810](https://github.com/ollama/ollama/issues/18810) |
| 13 | **GLM 字符串参数内容丢失** — `<arg_value>` 内不匹配的标签被丢弃 | 中 | — | [#18663](https://github.com/ollama/ollama/pull/18663) |

### 低（增强 / 用户体验）
| # | 问题 | 概述 | 链接 |
|---|-------|---------|------|
| 14 | Windows GPU 发现过程中在探测启动时闪烁控制台窗口 | [#18954](https://github.com/ollama/ollama/issues/18954) |
| 15 | Linux 模型存储应遵循 FHS 放在 `/usr/local/ollama` 而非 `/usr/share/ollama` | [#8297](https://github.com/ollama/ollama/issues/8297) |
| 16 | 安装体积臃肿（CUDA v13）；请求优化打包布局 | [#12268](https://github.com/ollama/ollama/issues/12268) |
| 17 | 服务端运行错误在 app goroutine 中被静默吞掉 | [#19179](https://github.com/ollama/ollama/pull/19179) |
| 18 | 瞬态后缀移除后 Gemma 4 31b 缓存 token 归零 | [#20078](https://github.com/ollama/ollama/issues/20078) |

---

## 6. 对应用开发者的影响

1. **若你使用嵌入端点（`/api/embed`）处理高幅度向量**，请确认响应并非全零。#20719 中的缺陷影响产生幅度 > ~√MaxFloat32（约 4.3×10¹⁸）的模型；待修复版本发布后升级，或在客户端添加归一化作为防护措施。

2. **在 Blackwell（RTX 5060 Laptop）上**，`OLLAMA_FLASH_ATTENTION=0` 当前无法正确禁用 Flash Attention（[#20655](https://github.com/ollama/ollama/issues/20655)）。在修复发布前，避免在此硬件上使用 GPU 加速推理，或测试非 CUDA 后端。

3. **在 AMD ROCm（gfx1150）上使用 Gemma 4 31B**，偶发段错误已由 #20702 解决；下次发布后请更新。对于在 RTX 4090 Windows 上运行多模态模型的用户，Muse Glimmer 1.5 回归问题已在当前 main 分支中修复。

4. **对于无 UPS 保护的生产环境部署**，请注意 blob 写入缺少 fsync（[#20704](https://github.com/ollama/ollama/issues/20704)）——掉电可能导致损坏的模型 blob 残留，重启和重新拉取均无法恢复。需在外部单独监控磁盘 I/O 完整性直至该问题修复。

5. **在 Apple Silicon 上运行且提示词多样性较高的场景**，MLX 前缀缓存内存泄漏（[#19891](https://github.com/ollama/ollama/issues/19891)）每个不同提示词可消耗约 0.6 GiB 内存。在问题解决前，请设置显式驱逐策略或定期重启 runner。

6. **对于 Windows 部署**，两个安装程序问题已修复（通过 #20716 修复 [#20715](https://github.com/ollama/ollama/issues/20715)；#20671）。在下次发布前，优选非静默安装方式以实现受控发布。

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. Let me analyze the content and translate it while following the rules:

1. Output ONLY the translation, no preamble or explanation
2. Preserve Markdown structure exactly
3. Keep URLs, link targets, code spans, numbers, dates verbatim
4. Keep project names, repository slugs, usernames, version tags, file paths, API/config identifiers in original form
5. Use natural technical Chinese - not literal word-for-word

Let me translate this carefully section by section.

Key terms to translate:
- LiteLLM - keep as-is
- Digest - 文摘
- Highlights - 今日要闻
- Releases & Breaking Changes - 发布与破坏性变更
- New Model & Hardware Support - 新模型与硬件支持
- Performance & Optimization - 性能与优化
- Stability & Regressions - 稳定性与回归问题
- What This Means for Application Developers - 对应用开发者的影响

Let me translate the full content:
</think>


# LiteLLM 文摘 — 2026-12-21

## 1. 今日要闻

**两个 P1 级别问题需要立即处理：** `litellm==1.114.0` 的 PyPI 包中 Admin UI 组件完全缺失（`_experimental/out` 目录不存在），导致基于 pip 安装的部署中 `/ui` 返回 404（[#59341](https://github.com/BerriAI/litellm/issues/59341)）。此外，自 v1.106.2 起，带有 `model_id` + `base_model` 的 Bedrock 重排序部署在启动时被静默跳过，原因是 `_PricingModelInfo` 拒绝了 `mode='rerank'`（[#48545](https://github.com/BerriAI/litellm/issues/48545)）。好消息是，几个高评论量的 issue 在过去 24 小时内得到解决——包括长期困扰的内存持续增长问题（[#12685](https://github.com/BerriAI/litellm/issues/12685)，61 条评论）以及导致 Vertex AI Claude 提示缓存命中率下降约 40% 的回归问题（[#59899](https://github.com/BerriAI/litellm/issues/59899)）。

---

## 2. 发布与破坏性变更

| 项目 | 详情 | 链接 |
|------|------|------|
| **无新版本** | 过去 24 小时内无版本发布。 | — |

**迁移注意事项：**
- 若通过 pip 升级到 `1.114.0` 且依赖 Admin UI，请**回退到 1.113.5** 或等待热修复版本。该 wheel 包缺少 `litellm/proxy/_experimental/out/`。
- 修复了 Databricks Grok 多轮对话中 reasoning 块导致的崩溃问题。PR #59892 修复了自 #58720 引入的回归。

---

## 3. 新模型与硬件支持

| 提供商 / 模型 | 状态 | 备注 |
|------------------|--------|-------|
| **Anthropic `output_config.format`** | GA 迁移进行中 | PR [#21635](https://github.com/BerriAI/litellm/pull/21635) 将 `output_format` 迁移至 `output_config.format`；beta header 已不再需要。 |
| **Azure `gpt-6.3-astra`** | 元数据缺失 | 尽管 OpenAI 目录声明支持，但 Azure 成本表条目中缺少音频输入模态（[#60021](https://github.com/BerriAI/litellm/issues/60021)）。 |
| **Bedrock `xai.grok-4.6/4.7`, `moonshotai.kimi-k3`** | 配合 `drop_params=True` 使用时异常 | Temperature 参数被错误转发导致请求被拒绝；成本表条目需要添加 `supports_native_tools` 标记（[#49366](https://github.com/BerriAI/litellm/issues/49366)）。 |

---

## 4. 性能与优化

| 领域 | 变更 | 影响 |
|------|--------|-------|
| **OTel v1 span 生命周期** | 修复合入：后置钩子中的 span 写入问题 | 消除了预调用钩子拒绝场景下 "already-ended span" 错误（[#55684](https://github.com/BerriAI/litellm/issues/55684)）。 |
| **Router 并行槽位过期处理** | PR [#53086](https://github.com/BerriAI/litellm/pull/53086) 在调用飞行期间保持 `max_parallel_requests` 计数器有效 | 防止第一批仍在执行时第二批提前混入。 |
| **成本表离线支持** | PR [#60125](https://github.com/BerriAI/litellm/pull/60125) 为 `LITELLM_MODEL_COST_MAP_URL` 添加 `file://` URL 支持 | 运维人员可在零出站网络访问环境下锁定成本表。 |
| **每部署出站代理** | PR [#51036](https://github.com/BerriAI/litellm/pull/51036) 引入 `litellm_params.outbound_proxy` | 支持为每个部署配置 `http://`、`https://`、`socks5://`、`socks5h://` 或 `'direct'` 专用出口路由。 |

---

## 5. 稳定性与回归问题

### P1 — 严重
| 问题 | 描述 | 修复 PR |
|-------|-------------|--------|
| [#59341](https://github.com/BerriAI/litellm/issues/59341) | **Admin UI 从 1.114.0 PyPI wheel 中缺失** — `/ui` 返回 404。 | 暂无 |
| [#48545](https://github.com/BerriAI/litellm/issues/48545) | **Bedrock 重排序部署从未创建** 自 v1.106.2 起 — `_PricingModelInfo` 拒绝 `mode='rerank'`。 | 暂无 |

### P2 — 高
| 问题 | 描述 | 修复 PR |
|-------|-------------|--------|
| [#59899](https://github.com/BerriAI/litellm/issues/59899) | **Vertex AI Claude `/v1/messages` 提示缓存命中率约低 40%** — 请求体 JSON key 顺序导致 `messages` 排在 `system`/`tools` 之前。 | 已合入 |
| [#12685](https://github.com/BerriAI/litellm/issues/12685) | **内存占用随时间持续增长** — 直到代理重启前内存永不释放。 | 已关闭（根因已处理） |
| [#37031](https://github.com/BerriAI/litellm/issues/37031) | **MCP 自动执行 `require_approval: "never"` 劫持 Claude Code 工具调用**，导致所有非 MCP 工具报错 "Error executing tool"。 | 暂无 |
| [#59922](https://github.com/BerriAI/litellm/issues/59922) | **升级到 1.114.1 后出现多个错误** — `AttributeError: 'NoneType' object has no attribute '__aiter__'` 和 Responses API 路径上的 `RateLimitError`。 | 暂无 |
| [#48637](https://github.com/BerriAI/litellm/issues/48637) | **Databricks 仅工具响应导致 `resolve_reasoning_and_content` 崩溃** with `KeyError: content`。 | 已关闭 |
| [#60039](https://github.com/BerriAI/litellm/issues/60039) | **Anthropic 批量透传成本始终为 $0** 在 pip 安装环境下 — `litellm/enterprise` 缺失，钩子未注册。 | 暂无 |
| [#56326](https://github.com/BerriAI/litellm/issues/56326) | **用户代理活动中的每用户使用量统计将每个请求按标签重复计数** — 花费被虚高数倍。 | 暂无 |
| [#60024](https://github.com/BerriAI/litellm/issues/60024) | **模型表"成本"列对按使用时长计费的模型显示 '-'** — 忽略了 `input_cost_per_second`。 | 已关闭 |
| [#60017](https://github.com/BerriAI/litellm/issues/60017) | **Azure `/v1/realtime/transcription_sessions` 构建了已废弃的预览 URL** — GA 后返回 404。 | 暂无 |

### 值得关注的 P3 / 功能请求
| 问题 | 描述 | 备注 |
|-------|-------------|-------|
| [#59956](https://github.com/BerriAI/litellm/issues/59956) | **A2A 代理终端用户身份** — JWT 签名者与令牌交换需要与 MCP 服务器对齐。 | 增强功能 |
| [#48569](https://github.com/BerriAI/litellm/issues/48569) | **跳过 MCP 工具的主动列举** 适用于委托 OAuth 服务器，避免启动时预期内的 401。 | 增强功能 |
| [#48540](https://github.com/BerriAI/litellm/issues/48540) | **将 `role_mappings` 应用于 Microsoft Entra ID SSO 登录**。 | 增强功能 |

---

## 6. 对应用开发者的影响

1. **若使用 Admin UI，请避免使用 `1.114.0`。** 如已升级，在 wheel 打包问题修复前请锁定到 `1.113.5`。

2. **Bedrock 重排序用户：你们的部署已静默损坏。** 自 v1.106.2 起，使用推理配置（`model_id`）+ `base_model` 的重排序模型在启动时被跳过，但标准日志中没有任何可见错误。若依赖 Bedrock 重排序，请检查 `/model/info` 中的部署数量。

3. **MCP + Claude Code 用户：请勿将 MCP 工具与客户端 `tool_use` 混用。** 当 MCP 工具设置了 `require_approval: "never"` 时，网关的自动执行循环会消费客户端自身的工具调用，导致所有非 MCP 工具失败。请将代理客户端置于独立路由或等待修复。

4. **Vertex AI Claude 用户：提示缓存命中率下降。** 多轮对话中约 40% 的缓存未命中问题源于 JSON key 顺序错误。修复已合入，下次发布后缓存效率预计将明显提升。

5. **私有化部署用户：成本表现在可从本地文件加载。** `LITELLM_MODEL_COST_MAP_URL` 的新增 `file://` URL 支持意味着离线 LiteLLM 代理不再需要出站网络访问即可维护准确的定价信息。

6. **Router 用户高并发场景：`max_parallel_requests` 过期修复待合入。** 若你路由大批量并行请求，请关注 PR [#53086](https://github.com/BerriAI/litellm/pull/53086) 的合入情况——它将防止第二批请求在第一批仍在飞行时被错误调度。

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

<think>The user wants me to translate an English technical report about Unsloth AI into Simplified Chinese. I need to follow the rules provided:

1. Output ONLY the translation. No preamble, no explanation, no markdown fences.
2. Preserve the Markdown structure exactly: headings, tables, lists, blockquotes, bold/italic, horizontal rules, emoji.
3. Keep URLs, link targets, code spans, code blocks, numbers and dates verbatim.
4. Keep project names, repository slugs, usernames, version tags, file paths and API/config identifiers in their original form.
5. Issue/PR references like #12345 and their link text stay as-is.
6. Use natural technical Chinese, the register of a Chinese developer newsletter.

Let me translate this carefully while maintaining all the structure and technical accuracy.
</think>


# Unsloth Digest — 2026-12-21

## 1. 今日要点

今日有三个针对 CUDA 和 Metal 推理吞吐量的性能关键 PR 合并：针对 mmap 加载专家的图中 MoE 缓存查找（**+9–23% 解码吞吐量**）、针对 NVFP4 权重的 4 行 CPU FP4 点积（**+22–28% CPU 预填充**），以及修复 GeForce 卡上 CUDA keepalive 导致 **3–4 倍解码回退** 的 PR。项目同时合并了两个高影响正确性 Bug 修复——Metal 内存估算器对 ~11.5 GB 的高估，以及 SFTTrainer 中层主梯度累积静默失效——此外还有一系列 Studio UI 和 Agent 工具链改进。

---

## 2. Releases 与破坏性变更

| 项目 | 描述 | 链接 |
|------|-------------|------|
| 无新 release | 过去 24 小时内无 tag release | — |

**已知发布问题：** 自 `v0.1.935` 起 Docker 镜像未再发布，原因是 CI 流水线中 `pip shim selfcheck` 在 `uv 0.13.17` 新增的 `--tls-ca-store` 标志处失败（[#24582](https://github.com/unslothai/unsloth/issues/24582)）。

---

## 3. 新模型与硬件支持

| 类别 | 详情 | 备注 |
|----------|--------|-------|
| **ROCm (gfx1201)** | R9700 (AMD AI PRO R9700 32 GB) 已加入支持列表 | 报告存在"非有限 logits"问题调查中（[#24619](https://github.com/unslothai/unsloth/issues/24619)） |
| **自定义模型 logo** | 自定义 OpenAI 兼容模型 ID 的 Provider logo 现已可解析 | PR [#24734](https://github.com/unslothai/unsloth/pull/24734) |
| **MLX TTS** | LFM3-Audio-2B 和 Omni 现已在 MLX 上支持 TTS（此前仅有 STT） | PR [#24726](https://github.com/unslothai/unsloth/pull/24726) |

---

## 4. 性能与优化

| PR | 变更 | 指标 | 链接 |
|----|--------|--------|------|
| #24733 | CUDA 上 mmap 加载专家的图中 MoE 缓存查找（NemoChonk、Qwen4） | **+9–23% 解码吞吐量** | [PR #24733](https://github.com/unslothai/unsloth/pull/24733) |
| #24731 | CPU NVFP4 权重的 4 行 CPU FP4 点积（`GGML_CPU_FP4_ROWS4=2`） | **+22–28% CPU 预填充** | [PR #24731](https://github.com/unslothai/unsloth/pull/24731) |
| #24735 | 将 `GGML_CUDA_KEEPALIVE=1` 限制仅在 GeForce 卡上启用 | 修复非 GeForce CUDA（如 RTX PRO 6000 Blackwell）上 **3–4 倍解码回退** | [PR #24735](https://github.com/unslothai/unsloth/pull/24735) |
| #24729 | LoRA 未改动 embeddings 时保留 Metal lazy-embedding 折扣 | Apple Silicon 上的显存节省 | [PR #24729](https://github.com/unslothai/unsloth/pull/24729) |
| #24691 (open) | SFTTrainer 中层主梯度累积静默失效 | `_INSTANCE_OK` 检查缺失 `_save_optimizer_and_scheduler` | [Issue #24691](https://github.com/unslothai/unsloth/issues/24691) |
| #24685 (fixed) | Metal 内存估算器对 Qwen4-35B-A3B 上 22 MB LoRA 高估约 11.52 GB | 已通过 [PR #24729](https://github.com/unslothai/unsloth/pull/24729) 修复 | [Issue #24685](https://github.com/unslothai/unsloth/issues/24685) |

---

## 5. 稳定性与回退

### 严重（高级别 / 面向用户的崩溃或数据丢失）

| Issue | 严重性 | 状态 | 修复 PR | 链接 |
|-------|----------|--------|--------|------|
| CUDA keepalive 在 GeForce 卡（RTX PRO 6000）上导致 3–4 倍解码回退 | 🔴 严重 | Open（修复已合并） | [#24735](https://github.com/unslothai/unsloth/pull/24735) | [#24671](https://github.com/unslothai/unsloth/issues/24671) |
| SFTTrainer 中层主梯度累积静默失效——optimizer/scheduler 状态未保存 | 🔴 严重 | Open | [#24695](https://github.com/unslothai/unsloth/pull/24695)（draft） | [#24691](https://github.com/unslothai/unsloth/issues/24691) |
| `train_on_responses_only` 在 Qwen4 上误将真实 `</think>` 识别为伪造，丢弃 100% thinking 行 | 🔴 严重 | Open | — | [#24690](https://github.com/unslothai/unsloth/issues/24690) |

### 中等（功能降级，有 workaround）

| Issue | 严重性 | 状态 | 链接 |
|-------|----------|--------|------|
| Windows+AMD 上 Qwen4-35B-A3B 仅 13–34 tok/s（RAM expert 锁定不生效） | 🟡 中等 | Open | [#24172](https://github.com/unslothai/unsloth/issues/24172) |
| ROCm `llama.cpp` 加载 Qwen4-35B-A3B（Q6/Q8）报错 | 🟡 中等 | Open | [#24597](https://github.com/unslothai/unsloth/issues/24597) |
| ROCm gfx1201 上 Qwen4-35B-A3B 出现"非有限 logits" | 🟡 中等 | Open | [#24619](https://github.com/unslothai/unsloth/issues/24619) |
| Windows block_swap 双重计算 host 缓冲区导致 96 GB RAM 上不必要的磁盘溢出 | 🟡 中等 | Open | [#24692](https://github.com/unslothai/unsloth/issues/24692) |
| `diffusion_sd_controls.py` 中 `slerp` 在相同/共线列上产生 NaN 像素 | 🟡 中等 | Closed（修复待定？） | [#24544](https://github.com/unslothai/unsloth/issues/24544) |

### 低（UX / 装饰性 / 次要）

| Issue | 严重性 | 状态 | 链接 |
|-------|----------|--------|------|
| Desktop app 在 splash screen 处冻结（WebKit 渲染器，Ubuntu 26.04） | 🟢 低 | Open | [#24580](https://github.com/unslothai/unsloth/issues/24580) |
| AppImage 在 Arch/CachyOS 上 SIGTRAP 崩溃循环（缺少 `libayatana-appindicator`） | 🟢 低 | Open | [#24651](https://github.com/unslothai/unsloth/issues/24651) |
| `set_download_speed_limit_mbps(False)` 静默清除限速而非报错 | 🟢 低 | Closed | [#24632](https://github.com/unslothai/unsloth/issues/24632) |

---

## 6. 对应用开发者的影响

1. **在非 GeForce 卡上使用 CUDA 时谨慎部署。** `v0.1.939-beta` 引入的 CUDA keepalive 默认值在专业/数据中心 GPU（如 RTX PRO 6000 Blackwell）上导致严重解码回退。修复已合并但尚未 release；如使用该版本，在下一补丁前设置 `GGML_CUDA_KEEPALIVE=0`。

2. **CUDA 上 MoE 模型推理速度提升。** 如使用 mmap 加载专家的方式服务 Qwen4 类或 NemoChonk MoE 模型，无需修改配置即可预期 **+9–23% tok/s**（PR #24733）。

3. **CPU 预填充 NVFP4 量化用户立即受益。** 设置 `GGML_CPU_FP4_ROWS4=2`（Studio 中默认启用）在 NVFP4 权重上可实现 **+22–28% 预填充加速**。

4. **检查微调保存结果。** 如使用 Unsloth SFTTrainer 并启用层主梯度累积，请验证 optimizer 和 scheduler 状态是否实际被持久化——当前 `v0.1.939-beta` 静默跳过保存（[#24691](https://github.com/unslothai/unsloth/issues/24691)）。

5. **Apple Silicon + LoRA 用户在挂载适配器前更新。** Qwen4-35B-A3B 上 LoRA 适配器的内存估算器偏差约 11.5 GB；修复已合并于 [#24729](https://github.com/unslothai/unsloth/pull/24729)。

6. **Agent 工具链持续扩展。** Studio 现已开放 agent 健康监控、支持 Hermes 和 OpenClaw 网关 Worker，并在生成过程中支持朗读（[#24600](https://github.com/unslothai/unsloth/issues/24600)）——对基于 Studio 构建语音优先或多 Agent 应用具有参考价值。

</details>

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*
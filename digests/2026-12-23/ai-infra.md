# AI 基础设施日报 2026-12-23

> 生成时间: 2026-12-23 02:50 UTC | 覆盖项目: 6 个

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## 横向对比

<think>The user wants me to translate the English technical report into Simplified Chinese. Let me translate it carefully, maintaining the structure, technical terms, and using natural technical Chinese.

Let me go through section by section:

1. Title and opening overview
2. Ecosystem Overview
3. Activity Comparison - table
4. Model Support Race - table
5. Performance Frontier - multiple tables
6. Layer Positioning - ASCII diagram
7. Trend Signals - numbered sections with sub-points
8. Closing note

Key terms to translate consistently:
- PagedAttention → PagedAttention
- KV cache → KV Cache / KV 缓存


- speculative decoding → 投机解码 / 推测解码
- gradient checkpointing → 梯度检查点
- continuous batching → 连续批处理
- tensor parallelism → 张量并行
- LoRA → LoRA
- fine-tuning → 微调
- inference server → 推理服务 / 推理引擎
- multimodal → 多模态
- CUDA graph → CUDA Graph
- kernel fusion → 内核融合
- continuous batching → 持续批处理
- continuous batching → 持续批处理
- throughput → 吞吐量
- latency → 延迟
- tail latency → 尾延迟
- concurrent → 并发
- framework → 框架
- backend → 后端
- frontend → 前端
- pipeline → 流水线 / 管道
- benchmark → 基准测试
- regression → 回归
- crash → 崩溃
- bug → Bug / 缺陷
- PR → PR / 拉取请求
- issue → Issue / 问题

Now I'm mapping out the remaining Chinese translations for these technical terms, making sure to handle loanwords appropriately and maintain consistency across the documentation.
</think>


# AI 基础设施生态文摘 — 2026-12-23

## 1. 生态总览

AI 推理基础设施层正在经历同步整合与分化。服务引擎层——以 vLLM 和 SGLang 为核心——正在收敛到共同的技术方向：基于 Rust 的 KV 缓存基础设施、NVLink/FABRIC 跨 GPU KV 共享，以及视觉编码器的 CUDA Graph 支持。在其下方，便携式运行时层（llama.cpp）持续扩展跨硬件后端支持，模型家族也在壮大；LiteLLM 则吸收了日益多样化的提供商特性（DeepSeek token 计数、Bedrock 签名思考、MCP OAuth），作为网关层已成必需。微调工具链（Unsloth）正在加强与本地运行时的集成。贯穿所有层次的主线是：**量化多 GPU 服务与 Agent 工作负载**正在驱动大部分架构层面的投入。

---

## 2. 活跃度对比

| 项目 | 仓库 | 发布 (24h) | 活跃 Issue | 活跃 PR | 主版本 |
|---------|------------|:--------------:|:-------------:|:----------:|:-------------:|
| **vLLM** | vllm-project/vllm | 0 | 250 | 20+ | 0.34.x |
| **SGLang** | sgl-project/sglang | 0 | 21 | 50 | 1.0.1 |
| **llama.cpp** | ggml-org/llama.cpp | 8 commits | 62 | 380 | ~b13638 |
| **Ollama** | ollama/ollama | 0 | 133 | 500 | 0.5.x |
| **LiteLLM** | BerriAI/litellm | 1 (v1.115.0) | 133 | 500 | 1.115.x |
| **Unsloth** | unslothai/unsloth | 0 | 62 | 380 | Studio / 2025.x |

**观察：**

- llama.cpp 和 LiteLLM 的待合并 PR 待处理量最大（各 380+），分别反映了广泛的后端多样性和提供商集成的复杂度。
- SGLang 的 v1.0.1 里程碑（2,256 个 PR、485 位贡献者）标志着项目已从实验阶段跨入生产级别。
- vLLM 250 个 open issue 相对于 20 个活跃 PR 的比例偏高，说明要么缺陷报告量较大，要么存在大量设计层面的讨论（113 条评论的 Batch Invariant Feature RFC 是 issue 活跃度的主要来源）。

---

## 3. 模型支持竞速

| 模型 / 架构 | vLLM | SGLang | llama.cpp | Ollama | Unsloth |
|---------------------|:----:|:------:|:---------:|:------:|:-------:|
| **Qwen4-35B-A3B** | ⚠️ 崩溃 (ROCm) | ✅ 首发日支持 | ✅ 已修复 (b13638) | ✅ 首发日支持 | ⚠️ 崩溃 (ROCm) |
| **Mistral-Large-4** | — | ✅ 首发日支持 | — | — | — |
| **Molmo2** | ✅ ViT CUDA Graph | — | — | — | — |
| **Granite4 Vision** | ✅ ViT CUDA Graph | — | — | — | — |
| **SenseNova Loop** | — | — | ✅ 已集成 | — | — |
| **DiffusionGemma** | — | — | ✅ CLI 工具 | — | — |
| **Muse Glimmer (KV SWA)** | — | — | ✅ | — | — |
| **DeepSeek R1 / V4.1** | ✅ ROCm fused | ✅ NPU 优化 | — | — | — |
| **Qwen-Image-2.1** | — | — | — | — | ✅ int8 T4 (1.47×) |
| **Ling 3.x VL** | — | — | ✅ Per-layer attn | — | — |
| **Nemotron-H** | — | ✅ Intel Xeon | — | — | — |

**领先者：** SGLang 和 Ollama 均实现了 Qwen4-35B-A3B 的首发日支持。llama.cpp 于今日修复了该模型的输出乱码问题。vLLM 和 Unsloth 存在相同的 ROCm 非有限值 logits 问题，表明可能存在共享的上游根因——来自 llama.cpp 内核变更。

---

## 4. 性能前沿

优化工作集中在生态系统中四个不同的方向：

### KV 缓存基础设施

| 项目 | 举措 | 目标 |
|---------|-----------|------|
| **vLLM** | Python KV Cache Manager 替换为 Rust (#72875) | 减少长上下文、高并发场景下的 GIL 竞争 |
| **vLLM** | 张量并行无关的 KV offloading (#61886) | 允许多规格 KV 池在张量并行分片间共享基础设施 |
| **SGLang** | NVLink peer KV page sharing (#49474) | 跨进程边界的超节点级 KV 共享 |
| **SGLang** | FABRIC-backed KV pools (#52439) | DSA/plain MHA 的固定内存分配；peer reader 的前置依赖 |
| **SGLang** | Nemotron-decision KV page sharing (#60574) | 将决策 QA 的行数从 235,264 减少至约 4,096 |
| **SGLang** | DFlash CPU 投机解码 (#60722) | 将草稿验证卸载到 CPU，释放 GPU 算力 |
| **Ollama** | 并行请求默认 `--kv-unified` (#20398) | 消除非连续 KV 槽位导致的 43% 吞吐量损失 |

### 内核融合与量化

| 项目 | 目标 | 效果 |
|---------|--------|--------|
| **vLLM** | DeepSeek-V4.1 RoPE + KV insert 融合内核 (ROCm MI355X) | 单内核启动；消除 q 回读开销 |
| **llama.cpp** | Hexagon GDN F16 精度改进 | Qwen3.6-35B Q4_0 MMLU: 79.54 → 83.19 |
| **llama.cpp** | Vulkan subgroup reduction for Gated DeltaNet | 恢复编译器内联失效导致的性能损失 |
| **llama.cpp** | Split-K / EVEN_K 用于 w8a8 triton matmul | 在 SM89 (RTX 4090 / L40S) 上启用 FP8，无需 DeepGEMM |
| **vLLM** | LoRA 内核 adapter-slot 过滤 | 跳过非目标 (slot, slice) 对的计算 |
| **llama.cpp** | Turing 8 列 K-quant CUDA MMQ | 在 SM75 上支持 K ≥ 4096 的 Q4_K / Q5_K / Q6_K |

### 批处理与调度

| 项目 | 举措 | 链接 |
|---------|-----------|------|
| **vLLM** | Batch Invariant Feature RFC (#27433) | 确定性批处理 + 性能优化（113 条评论） |
| **SGLang** | MegaMoE decode 持久化 top-k 归约 | 消除静态 grid launch 引入的逐步解码延迟 |
| **llama.cpp** | OpenCL KV cache shift CPY 内核 | 量化模型 K-cache shift 提速 4 倍 |

### 微调显存

| 项目 | 举措 | 指标 |
|---------|-----------|--------|
| **Unsloth** | 梯度检查点重试逻辑 (#25180) | Qwen3.5-2B @ 2048 ctx 可在 10.57 GB 显存下训练；步速提升 2–6% |
| **Unsloth** | Metal 显存估算器修复 (#24685) | 消除 Qwen4-35B 约 11.5 GB 的高估 |

---

## 5. 层级定位

```
┌─────────────────────────────────────────────────────────────────┐
│  微调 / 训练                                                     │
│  ┌────────────────────────────┐                                  │
│  │  Unsloth                   │  本地 GPU 上的 LoRA / DPO / QAT  │
│  └────────────────────────────┘  梯度检查点、fp8-int4 加速       │
└─────────────────────────────────────────────────────────────────┘
┌─────────────────────────────────────────────────────────────────┐
│  网关 / 编排层                                                   │
│  ┌────────────────────────────┐                                  │
│  │  LiteLLM                   │  多提供商代理，成本管控           │
│  └────────────────────────────┘  MCP 网关，认证，批量执行         │
└─────────────────────────────────────────────────────────────────┘
┌─────────────────────────────────────────────────────────────────┐
│  本地运行时 / 嵌入式推理                                         │
│  ┌──────────────┐  ┌──────────────────────────────────────────┐ │
│  │  Ollama      │  │  llama.cpp                               │ │
│  │  (面向用户   │  │  (llama.cpp 引擎 + 多后端)               │ │
│  │   的封装层)  │  │  CUDA / HIP / ROCm / Vulkan / Metal /    │ │
│  └──────────────┘  │  OpenCL / CPU / NPU / Hexagon / SYCL     │ │
│                    └──────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
┌─────────────────────────────────────────────────────────────────┐
│  推理服务器 / 服务引擎                                           │
│  ┌──────────────────────────┐  ┌────────────────────────────┐   │
│  │  vLLM                    │  │  SGLang                    │   │
│  │  PagedAttention v3,      │  │  RadixAttention,           │   │
│  │  投机解码,               │  │  持续批处理,                │   │
│  │  张量并行,               │  │  树注意力,                  │   │
│  │  Mooncake 集成           │  │  前端 DSL,                 │   │
│  │                          │  │  分离式 prefill            │   │
│  └──────────────────────────┘  └────────────────────────────┘   │
│           ↑                              ↑                       │
│    [重叠趋势增强]                [KV 基础设施趋同]               │
└─────────────────────────────────────────────────────────────────┘
```

**重叠区域：**

- **vLLM vs. SGLang**：两者在生产推理服务器部署上直接竞争。在 Rust KV 基础设施、TP 无关的 offloading 和视觉编码器 CUDA Graph 支持上的趋同，表明驱动路线图的是同一类工作负载（长上下文、多模态、多 GPU）。SGLang 的前端表达力与 vLLM 的原始引擎性能仍是核心差异化。
- **llama.cpp vs. Ollama**：llama.cpp 提供引擎，Ollama 提供产品。Ollama 的 PR 体量（500）相对 llama.cpp（380）更重，反映的是集成与用户体验层面的工作量，而非原始引擎开发。
- **Unsloth vs. llama.cpp / Ollama**：Unsloth 在 llama.cpp 后端之上进行微调（通过 llama.cpp 集成），而非替代它们。微调输出回流到本地运行时。

---

## 6. 趋势信号

### 给基础设施工程师

**1. ROCm 在生产环境仍是风险项。**
所有支持 ROCm 的项目（vLLM、SGLang、llama.cpp、Ollama、Unsloth）都存在活跃的回归或未修复的崩溃。Qwen4-35B-A3B 非有限值 logits 问题同时影响 vLLM 和 Unsloth，说明很可能存在共享的上游根因。针对 AMD MI300/MI350 系列或消费级 RDNA3/RDNA4 的团队，应在夜间构建版本上验证，并为 CUDA 或 CPU 回退路径做好准备。

**2. 视觉编码器 CUDA Graph 是新的焦点战场。**
Molmo2（vLLM）、Granite4 Vision（vLLM）和 Qwen3-VL（SGLang）均需要 ViT 编码器的图捕获。这是一个需要数月努力的领域，将陆续落地各大引擎。如果你在构建多模态视觉语言服务基础设施，部署工具链中需要支持引擎特定的图捕获配置。

**3. Rust KV 基础设施即将在 vLLM 落地，SGLang 紧随其后（通过 FABRIC）。**
将 Python 编写的 KV 缓存管理器替换为 Rust（#72875）是 PagedAttention 以来最具分量的架构变更。其目标是在 32K–128K+ 上下文区间——Python GIL 竞争和内存碎片化问题最为严重的场景——降低开销。SGLang 的 FABRIC-backed pools（#52439）解决的是多 GPU 角度的同一问题。两者都将减少长上下文工作负载的内存浪费和尾延迟。

**4. 投机解码正在各后端分化。**
SGLang 的 DFlash2 CPU 支持、Ollama 的自适应 SD 路线图，以及 vLLM 的 Mooncake SSD offloading，代表了延迟-显存权衡空间中的不同定位点。目前尚无收敛迹象；选型取决于 GPU 余量、提示词长度分布以及可接受的草稿质量。

**5. 并发解码吞吐是跨层共性问题。**
Ollama 并行请求下 43% 的吞吐量下降（非连续 KV 槽位）、SGLang 并发负载下的 StagingAllocator 死锁，以及 vLLM KV offloading 加载失败恢复问题，都指向同一根本原因：**并发访问下的有状态缓存管理问题**。从顺序处理迁移到批并行请求处理时，这类 bug 具有普遍性。

### 给应用层 / Agent 开发者

**1. 工具调用保真度在提升但尚未完全可靠。**
vLLM、Ollama 和 SGLang 均存在未修复的工具调用正确性 bug（调用丢失、文本缺失、解析失败）。如果你在构建 Agent 流水线，应在应用层实现重试逻辑和输入校验——不要假设工具调用每次都会正确发出。

**2. 原生 Agent 运行时正在进入本地运行时。**
Ollama 的原生 Agent 运行时（`ollama run -x`）和 Unsloth 的 Studio Agent 功能代表了一个新类别：**嵌入本地推理基础设施的常驻个人 Agent**。这是对开发者需求的直接回应——在本地硬件上实现类似 Claude Desktop 的体验。预计 2026 年这一能力将在所有主流运行时中扩展。

**3. LiteLLM 的 MCP 网关正在成为事实标准的 MCP 代理方案。**
撇开 OAuth 刷新循环 bug 不谈（#59504），LiteLLM 的 MCP 会话处理（并发上游订阅转发、RFC 8693 token 交换中的资源指示符）已领先大多数竞品。如果你通过 LiteLLM 代理路由 MCP 工具调用，请密切关注 OAuth 修复，并在修复前避免建立长生命周期 MCP 会话。

**4. Token 计费精度在改善，但因提供商而异。**
DeepSeek R1 的 token 计数已在 LiteLLM 中得到修正（PR #60331）。如果你有针对 DeepSeek 部署的成本对账流水线，请重新校验 token 数量与提供商账单的一致性。此案例提醒：提供商报告的 token 数与模型内部计数在大语言文本上可能存在显著差异。

**5. Unsloth 梯度检查点改进解锁了新的硬件目标群体。**
Qwen3.5-2B @ 2048 上下文现可在 10.57 GB 显存下训练（此前需约 16 GB），意味着更广泛的消费级 GPU 和 Apple Silicon 配置可用于 LoRA 训练。如果你在为终端用户构建微调流水线，这将显著扩大兼容硬件的覆盖范围。

---

*跨项目综合文摘，基于 2026-12-23 vLLM、SGLang、llama.cpp、Ollama、LiteLLM 和 Unsloth 的 GitHub 活动数据生成。*

---

## 各项目详细报告

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to:

1. Translate all the text content while preserving the Markdown structure
2. Keep all URLs, numbers, dates, issue/PR references, code identifiers, file paths, etc. as-is
3. Use natural technical Chinese appropriate for a Chinese developer newsletter
4. Output ONLY the translation with no preamble or explanation

Let me translate section by section:

Title: "vLLM Project Digest — 2026-12-23"
→ "vLLM 项目速报 — 2026-12-23"

Let me go through the entire document carefully and translate it properly.
</think>


# vLLM 项目速报 — 2026-12-23

## 1. 今日要点

vLLM 项目在多模态和推理基础设施方面展现出强劲活力。DeepSeek-V4.1 在 ROCm 上完成了一项重要的性能优化——在 MI355X 上将 query RoPE 应用和 KV 插入融合为单次 kernel 调用，显著降低了注意力层的开销。社区仍在就使用 Rust 替换 Python KV Cache Manager 展开 RFC 讨论，以应对长上下文/高并发场景。此外，多项 bug 修复涵盖了 KV offloading 的边界情况，包括 DFlash 块处理和异步加载失败恢复。

---

## 2. 版本发布与破坏性变更

| 项目 | 描述 |
|------|------|
| **无新版本发布** | 过去 24 小时内未发布任何版本。 |

---

## 3. 新增模型与硬件支持

### 多模态 / 视觉模型
| PR / Issue | 描述 | 链接 |
|------------|------|------|
| **#72510** | 为 **Molmo2** 视觉模型添加了 encoder CUDA Graph 支持（#38175 的一部分）。在 graph capture 期间处理完整图像跨度的特殊 token 和带填充的 pooling 行。 | [PR #72510](https://github.com/vllm-project/vllm/pull/72510) |
| **#74973** | **Granite4 Vision** 的 ViT encoder CUDA Graph 支持（基于 SigLIP，27 层 encoder + QFormer projector）。 | [PR #74973](https://github.com/vllm-project/vllm/pull/74973) |
| **#75875** | **ColModernVBERT** 和 **ColUltraVBERT** 支持 `mm_device_do_normalize` — 将图像归一化从 CPU 移至 GPU 融合 kernel。 | [PR #75875](https://github.com/vllm-project/vllm/pull/75875) |
| **#72851** | **Qwen4 原生 tokenizer** 功能请求 — 消除对 `--trust-remote-code` 的依赖。 | [Issue #72851](https://github.com/vllm-project/vllm/issues/72851) |

### 硬件后端
| PR / Issue | 描述 | 链接 |
|------------|------|------|
| **#76101** | **[ROCm][性能]** MI355X 上 DeepSeek-V4.1-Flash decode 优化：融合 `wq_b_rope` kernel 将 query RoPE 应用、e4m3 类型转换和 KV 行插入合并为单次 launch。 | [PR #76101](https://github.com/vllm-project/vllm/pull/76101) |
| **#76507** | Hopper (SM90) 上 BF16 **Nemotron Shortcut** 支持，针对 Blackwell 的 SDSA 和 GDP 路径。 | [PR #76507](https://github.com/vllm-project/vllm/pull/76507) |

### 量化与注意力
| PR / Issue | 描述 | 链接 |
|------------|------|------|
| **#72770** | RFC 跟踪 transformers 后端中 **稀疏和压缩注意力** 支持，覆盖 ERNIE 5.5、DeepSeek-V4 系列和 DSA/mHC 模型。 | [Issue #72770](https://github.com/vllm-project/vllm/issues/72770) |
| **#74849** | 为 `w8a8_triton_block_scaled_mm` 添加 **Split-K、SWAP_AB 和 EVEN_K** 支持，针对无 DeepGEMM/CUTLASS 的 FP8 线性操作（SM89 RTX 4090/L20/L40S）。 | [PR #74849](https://github.com/vllm-project/vllm/pull/74849) |
| **#77009** | Bug 修复：跳过不支持的头维度 `head_size` 和 `kv_lora_rank` 的 FLASHMLA dense 后端（如 head_size=320 的 Mistral-Small-4-119B）。 | [PR #77009](https://github.com/vllm-project/vllm/pull/77009) |

---

## 4. 性能与优化

### 已合入 / 进行中

| 类别 | 项目 | 详情 | 链接 |
|------|------|------|------|
| **ROCm Kernels** | DeepSeek-V4.1 RoPE 融合 | 单 kernel 融合 RoPE + KV 插入；消除 MI355X decode 路径中独立的 query 回读。 | [PR #76101](https://github.com/vllm-project/vllm/pull/76101) |
| **LoRA** | 跳过无关 adapter/slice 对 | LoRA kernel 之前会处理每个 (slot, slice) 对，即使 adapter 在该位置没有权重；PR #76976 添加了过滤逻辑以避免冗余计算。 | [PR #76976](https://github.com/vllm-project/vllm/pull/76976) |
| **量化 Kernel** | w8a8 triton Split-K | 在老旧 GPU 架构上实现更快的 FP8 矩阵乘法；解决了带 mask 的 K 循环加载问题，并增加了 SWAP_AB/EVEN_K 选项。 | [PR #74849](https://github.com/vllm-project/vllm/pull/74849) |
| **NIXL / KV Connector** | 前缀缓存 trim 修复 | 修复了 `_apply_prefix_caching` 中 `list[-0:]` 在 decode 需要零块时错误返回完整列表而非空列表的问题。 | [PR #76807](https://github.com/vllm-project/vllm/pull/76807) |
| **Prefill Kernel** | Hopper 上的 Nemotron Shortcut BF16 | Hopper 上的 dense BF16 选择 + 单 split FlashAttention 4（用于 prefill/decode 的 SDSA 路径）。 | [PR #76507](https://github.com/vllm-project/vllm/pull/76507) |
| **Mooncake Store** | SSD offloading（进行中） | 通过共享 Store 内存或 SSD 复用跨 encoder 图像 embedding；保留现有的 encoder-to-prefill 传递路径。 | [PR #68903](https://github.com/vllm-project/vllm/pull/68903) |

### RFC 与设计讨论

| Issue | 描述 | 链接 |
|-------|------|------|
| **#72875** | **使用 Rust 替换 Python KV Cache Manager** — 目标是 32K–128K+ 长上下文、高并发和混合 KV 布局（DeepSeek-V4/V4.1-Flash）。 | [Issue #72875](https://github.com/vllm-project/vllm/issues/72875) |
| **#73184** | **引擎热重载** — 热更新和计划性热重启，避免完整重启带来的开销（权重加载、KV profiling、torch.compile、自动调优、CUDA graph capture）。 | [Issue #73184](https://github.com/vllm-project/vllm/issues/73184) |
| **#38175** | **ViT Full CUDA Graph** 追踪 — 为多模态模型（Qwen3-VL、Kimi K2.5 等）启用视觉 Transformer encoder 的 CUDA graph。 | [Issue #38175](https://github.com/vllm-project/vllm/issues/38175) |
| **#27433** | **Batch Invariant Feature** — 113 条评论的 RFC，涵盖批处理确定性和 ThinkingMachines.ai 方法的性能优化。 | [Issue #27433](https://github.com/vllm-project/vllm/issues/27433) |

---

## 5. 稳定性与回退

### 关键缺陷

| 严重级别 | Issue / PR | 描述 | 状态 | 链接 |
|----------|------------|------|------|------|
| 🔴 **严重** | **#72363** | 在不支持 AVX-512 的 CPU 上，EngineCore 在 warmup 阶段因 `SIGILL`（非法指令）崩溃（v0.34.0，Model Runner V2）。 | **待处理** | [Issue #72363](https://github.com/vllm-project/vllm/issues/72363) |
| 🔴 **严重** | **#76426** | `Lazy SimpleCPUOffload` 在空闲引擎上持续复制 block（自 PR #74537 起）— 导致内存无限增长。 | **待处理** | [Issue #76426](https://github.com/vllm-project/vllm/issues/76426) |
| 🟠 **高** | **#77009** | FLASHMLA dense 后端在 Hopper (SM90) 上因 `kv_lora_rank=256`、`qk_rope_head_dim=64` 在 warmup 期间崩溃。 | 修复 PR **#77009** 已合并 | [PR #77009](https://github.com/vllm-project/vllm/pull/77009) |
| 🟠 **高** | **#71521** | `csrc/cuda_utils_kernels.cu` 中的 `get_device_attribute` 仅缓存首次调用，ROCm 上后续查询返回过期值。 | **待处理** | [Issue #71521](https://github.com/vllm-project/vllm/issues/71521) |

### 正确性缺陷

| Issue / PR | 描述 | 状态 | 链接 |
|------------|------|------|------|
| **#72314** | 当采样结果落在 top-k 之外时，chat/responses API 中 `top_logprobs` 返回的是采样 token 而非第 k 大的 token。 | **待处理** | [Issue #72314](https://github.com/vllm-project/vllm/issues/72314) |
| **#76896** | Apertus 流式工具解析器泄露部分后缀且错误处理 content delta。 | 修复 PR **#76896** | [PR #76896](https://github.com/vllm-project/vllm/pull/76896) |
| **#71168** | Kimi K2 工具解析器在 EOF 处丢弃截断的工具头。 | 修复 PR **#71168** | [PR #71168](https://github.com/vllm-project/vllm/pull/71168) |
| **#76239** | config 中 `num_attention_heads=0` 在验证前导致 `ZeroDivisionError`。 | 修复 PR **#76239** | [PR #76239](https://github.com/vllm-project/vllm/pull/76239) |

### KV 基础设施修复（近期）

| PR | 描述 | 链接 |
|----|------|------|
| **#77058** | 外部 KV 加载时将未读取的 DFlash 块置为空。 | [PR #77058](https://github.com/vllm-project/vllm/pull/77058) |
| **#77000** | 当加载失败释放 `kv_load_failure_policy="recompute"` 下的块时，清除 KV fetch 阶段。 | [PR #77000](https://github.com/vllm-project/vllm/pull/77000) |
| **#77017** | 异步 KV offload 加载失败时重置 store triggers。 | [PR #77017](https://github.com/vllm-project/vllm/pull/77017) |
| **#76999** | ROCm: 在计算 extensible KV cache 大小时计入 page tables（修复 `hipMemGetInfo` VRAM 少算问题）。 | [PR #76999](https://github.com/vllm-project/vllm/pull/76999) |

---

## 6. 对应用开发者的影响

### 立即需要关注的事项

1. **如果在不支持 AVX-512 的 CPU 上运行 vLLM** — 请避免在 Model Runner V2 上使用 v0.34.0；warmup 阶段将因 `SIGILL` 崩溃。请关注 [#72363](https://github.com/vllm-project/vllm/issues/72363) 以获取 backport 或临时解决方案。

2. **如果使用 SimpleCPUOffload 进行 KV offloading** — 当前 main 分支存在回退，导致空闲引擎上块复制无上限（自 #74537 起）。在 [#76426](https://github.com/vllm-project/vllm/issues/76426) 修复前，请勿在生产环境部署。

3. **如果在 Hopper 上服务 Mistral-Small-4-119B (2603) 并使用 FP8 KV cache** — FLASHMLA dense 后端在 warmup 期间崩溃；修复在 [#77009](https://github.com/vllm-project/vllm/pull/77009) — 合入后请及时更新。

### 近期可期待的性能提升

- **MI355X 上的 ROCm 用户** — PR #76101 合入后，DeepSeek-V4.1 模型的 decode 延迟将因融合 RoPE + KV insert kernel 而降低。
- **LoRA 用户** — 跳过无关 adapter 对后，内核开销将减少（#76976）。
- **Molmo2 / Granite4 Vision 用户** — ViT encoder 的 CUDA graph 支持将降低 encoder 开销。

### 基础设施规划

- **RL 框架集成者**: 请关注 [#68777](https://github.com/vllm-project/vllm/issues/68777) — 项目正在追踪上游修复，以消除对 RL 后训练框架 monkey-patch 依赖。
- **长上下文部署**: Rust KV cache manager 提案（#72875）和引擎热重载（#73184）尚在早期阶段，但值得追踪以规划 32K+ 上下文场景的未来延迟优化。
- **环境变量**: 一个 RFC（#25700）计划用规范的配置选项替代大量 `VLLM_*` 环境变量，这将要求重度配置部署进行迁移。

---

*数据来源：github.com/vllm-project/vllm 于 2026-12-23 的活动记录。所有链接均指向 vllm-project/vllm 仓库。*

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

<think>The user wants me to translate a technical digest about SGLang (an open-source LLM serving framework) from English to Simplified Chinese. I need to:

1. Translate the content while maintaining the Markdown structure exactly
2. Keep URLs, version tags, issue numbers, and technical identifiers as-is
3. Use natural technical Chinese appropriate for a developer newsletter
4. Output only the translation, no preamble or explanation

Let me translate section by section:

Title: "SGLang Digest — 2026-12-23" → "SGLang 速报 — 2026-12-23"

Section 1: Today's Highlights
- "Today's Highlights" → "今日要点"
- "day-0 support" → "发布首日即支持" or keep as "day-0 support" (technical term)
- "unsynchronized staging-handler bug" → "同步缺失的 staging-handler bug"
- "200× performance regression" → "200 倍性能回退"
- Need to translate naturally while keeping technical terms

Section 2: Releases & Breaking Changes - keep version numbers, translate descriptions

Section 3: New Model & Hardware Support - translate descriptions, keep model names, keep URLs

Section 4: Performance & Optimization - translate descriptions, keep PR numbers and URLs

Section 5: Stability & Regressions - translate severity levels appropriately in Chinese context

Section 6: What This Means for Application Developers - translate into natural Chinese

Let me do this carefully:

**Title:**
# SGLang 速报 — 2026-12-23

**Section 1:**
## 1. 今日要点

SGLang v1.0.1 正式发布，整合了来自 485 位贡献者的 2,256 个 PR，新增 Qwen4-35B-A3B 和 Mistral-Large-4 的发布首日支持。

There's a critical unsynchronized staging-handler bug causing server crashes and deadlocks, plus a 200× performance regression in FP4 KV cache decoding that needs attention.

Several performance optimizations are coming through: NVLink peer KV page sharing, persistent top-k reduce for MegaMoE, and QSA cache sharding for Qwen3.8 are all landing, which should meaningfully improve multi-GPU and hybrid-attention workloads.

## 2. 版本与破坏性变更

| 版本 | 说明 |
|------|------|
| **v1.0.1** | 里程碑版本；2,256 PR，485 位贡献者。changelog 中未提供迁移说明。 |

过去 24 小时内无 API 破坏性变更。

## 3. 新模型与硬件支持

| 模型 | 类型 | 说明 |
|------|------|------|
| **Qwen4-35B-A3B** | LLM / VLM | 发布首日支持已上线；[参考指南](https://docs.sglang.io/cookbook/autoregressive/Qwen/Qwen4-35B-A3B)。Blackwell 性能跟踪进行中（[#57311](https://github.com/sgl-project/sglang/issues/57311)）。NPU（Ascend 950/910B）路线图见 [#55298](https://github.com/sgl-project/sglang/issues/55298)。 |
| **Mistral-Large-4** | LLM / VLM | 发布首日支持已上线。 |

**硬件与后端进展：**

- **CPU / DFLASH**：PR [#60722](https://github.com/sgl-project/sglang/pull/60722) 为 DFLASH 后端添加了投机解码支持，可在 CPU 上进行草稿验证。
- **NPU (Ascend)**：HiSparse 启用的 GLM-5.3-w8a8 PCP 精度用例已完成（[#60751](https://github.com/sgl-project/sglang/pull/60751)）。通过设备端保留机制消除了 DeepSeek V4.1 的序列长度回读问题（[#60182](https://github.com/sgl-project/sglang/pull/60182)）。Qwen4-35B-A3B 在 Ascend 950/910B 上的首日支持路线图见 [#55298](https://github.com/sgl-project/sglang/issues/55298)。
- **Intel Xeon**：Nemotron-H 模型正在启用中，包括 Mamba CPU 内核和 conv-state 支持（[#48308](https://github.com/sgl-project/sglang/pull/48308)）。
- **ROCm**：Qwen3.8-Flash-Next-FP8 在 HiCache 饱和时出现调度器断言问题（[#60277](https://github.com/sgl-project/sglang/issues/60277)），自 nightly 20261217 起出现回归。
- **Cambricon MLU**：后端路线图见 [#45615](https://github.com/sgl-project/sglang/issues/45615)。

## 4. 性能与优化

| PR / Issue | 领域 | 说明 |
|------------|------|------|
| [#49474](https://github.com/sgl-project/sglang/pull/49474) | 内存 / NVLink | 通过 NVLink 读取对端 KV 页面 — 支持通过 FABRIC 句柄跨进程在超节点范围内共享 KV。 |
| [#39832](https://github.com/sgl-project/sglang/pull/39832) | 解码 / MoE | MegaMoE 持久化 top-k 归约，消除静态网格启动带来的逐步解码延迟开销。 |
| [#60574](https://github.com/sgl-project/sglang/pull/60574) | 注意力 | Nemotron_decision：在 FA4 读取中共享完整状态 KV 页面，将 56×32 token 问题中每 K/V 张量的行数从 235,264 减少至约 4,096。 |
| [#55533](https://github.com/sgl-project/sglang/pull/55533) | 投机解码 | QSA/MTP：跳过未使用的草稿扩展行，避免在 Qwen4-Exp 上进行 PLE/FP4-dim 同步。 |
| [#43527](https://github.com/sgl-project/sglang/pull/43527) | 缓存 | Qwen3.8 混合模型 QSA 缓存分片 — 在 KV-head 副本组内对原始 K/V 和压缩索引键进行分区。 |
| [#52439](https://github.com/sgl-project/sglang/pull/52439) | 内存池 | 使用固定 FABRIC 分配为 DSA 和普通 MHA KV 池提供支持（#49474 中对端读取器的前置条件）。 |
| [#60623](https://github.com/sgl-project/sglang/pull/60623) | 前填充内核 | LFM3 门控卷积前填充：通过流式传输更大的每 CTA 块而非固定 256 token 段来提升 GPU 利用率。 |
| [#60182](https://github.com/sgl-project/sglang/pull/60182) | NPU | DeepSeek V4.1：将重放序列长度保留在 NPU 设备上以跳过 CPU 回读。 |
| [#60750](https://github.com/sgl-project/sglang/pull/60750) | 注意力 | 混合 GDN 的线性注意力 ReSink-Skip 边界重建（Qwen3.5/3.6/3.8 门控 DeltaNet）。 |
| [#60655](https://github.com/sgl-project/sglang/pull/60655) | 流水线并行 | PP 通信流和阶段容量状态在解聚角色切换后重新进入 `init_pp_loop_state` 时保持一致。 |

## 5. 稳定性与回退

按严重程度和活跃度排序：

| # | 严重程度 | 说明 | 状态 |
|---|----------|------|------|
| [#60084](https://github.com/sgl-project/sglang/issues/60084) | **严重** | StagingAllocator 环形死锁和 `AttributeError` 崩溃 — `_handle_staging_req` 与 `unregister_decode_req` 未同步。 | 开放；昨日有活动。 |
| [#55477](https://github.com/sgl-project/sglang/issues/55477) | **严重** | FP4 MX-Block16 KV 缓存解码速度**约慢 200 倍**于 BF16，原因是每次读取都对整个池进行反量化。 | 开放。 |
| [#60277](https://github.com/sgl-project/sglang/issues/60277) | **高** | ROCm：Qwen3.8-Flash-Next-FP8 + HiCache 在 KV 池饱和时触发调度器断言（自 nightly 20261217 起出现回归）。 | 开放；尚未在 main 分支复现。 |
| [#57059](https://github.com/sgl-project/sglang/issues/57059) | **高** | 繁忙的分块前填充批次中进行 `echo+logprobs` 补全时，`add_input_logprob_return_values` 出现 `AssertionError`（长度不匹配），涉及 Qwen3.5-4B。 | 开放。 |
| [#56249](https://github.com/sgl-project/sglang/issues/56249) | **高** | 单个约 2.9K token 提示词的 `/v1/completions` 调用在设置 `echo=true, logprobs=N` 时导致 OOM 并杀死服务器。 | 开放。 |
| [#57699](https://github.com/sgl-project/sglang/issues/57699) | **中** | `row_parallel_weight_loader` 静默丢弃超过 `tp_size × shard_size` 的行。 | 开放。 |
| [#60578](https://github.com/sgl-project/sglang/issues/60578) | **中** | Regex/EBNF xgrammar 将 EOS 提前匹配为字面量 `<|im_end|>`。 | 开放。 |
| [#60649](https://github.com/sgl-project/sglang/issues/60649) | **中** | `apply_rotary_emb_cpu` 在缓存为空时触发 SIGSEGV — cos/sin 查找前缺少边界检查（已在 [#60749](https://github.com/sgl-project/sglang/pull/60749) 中修复）。 | 修复 PR 已合并。 |
| [#58440](https://github.com/sgl-project/sglang/issues/58440) | **中** | DeepSeek-V4.1-Flash-1214 BOS 敏感型短上下文在非思维类提示词下出现崩溃。 | 开放。 |
| [#59869](https://github.com/sgl-project/sglang/pull/59869) | **低** | KDA CuTeDSL 验证：`--enable-linear-replayssm-spec` 下后 SiLU 激活舍入不一致。 | 修复 PR 已打开。 |

**CI / 基础设施：** 不稳定测试追踪（[#42752](https://github.com/sgl-project/sglang/issues/42752)，555 条评论）和 CI 失败追踪（[#17050](https://github.com/sgl-project/sglang/issues/17050)，16 条评论，1 个破坏 + 19 个不稳定测试）保持活跃。CUDA 核心转储收集持续进行（[#26340](https://github.com/sgl-project/sglang/issues/26340)，437 条评论）。

## 6. 对应用开发者的意义

- **部署 Qwen4-35B-A3B 或 Mistral-Large-4？** 两款模型现已提供发布首日支持，部署配置可在 SGLang 文档中获取。
- **运行长上下文或混合注意力工作负载？** QSA 缓存分片 PR (#43527) 直接优化 Qwen3.8 混合模型，ReSink-Skip 工作 (#60750) 解决了 Gated DeltaNet 变体中的前缀驱逐问题。这些改进预计将在下一个次版本发布。
- **多节点 / 超节点设置：** NVLink 对端 KV 页面读取器 (#49474) 和 FABRIC 支持的内存池 (#52439) 是跨 GPU 高效 KV 共享的前提条件 — 如果运行跨多节点的分

解聚前填充/解码或张量并行工作负载，请密切关注这些 PR 的合并状态。
- **目前应避免使用 FP4 KV 缓存：** Issue #55477 中 200 倍的回归问题尚未修复，会严重影响生产环境的吞吐量。
- **投机解码用户：** 自适应 SD 路线图（[#23705](https://github.com/sgl-project/sglang/issues/23705)）旨在解决 Agent 类和混合工作负载中接受率不稳定的问题；当前实现可能在不同请求类型间表现出性能波动。
- **Intel Xeon 推理：** Nemotron-H 启用工作（#48308）正在推进中 — 如果目标是 CPU 仅部署，建议在 nightly 构建版本上进行测试。
</think>


# SGLang 速报 — 2026-12-23

## 1. 今日要点

SGLang v1.0.1 正式发布，整合了来自 **485 位贡献者** 的 **2,256 个 PR**，新增 Qwen4-35B-A3B 和 Mistral-Large-4 的发布首日支持。一个关键的 **同步缺失的 staging-handler bug**（Issue #60084）正在被追踪，该问题会导致服务器崩溃和死锁；同时还有 FP4 KV 缓存解码 **约 200 倍性能回退**的问题（Issue #55477）。在优化方面，针对 NVLink 对端 KV 页面共享（#49474）、MegaMoE 持久化 top-k 归约（#39832）以及 Qwen3.8 QSA 缓存分片（#43527）的 PR 正在推进，彰显出多 GPU 和混合注意力工作负载的基础设施投入。

---

## 2. 版本与破坏性变更

| 版本 | 说明 |
|------|------|
| **v1.0.1** | 里程碑版本；2,256 PR，485 位贡献者。changelog 中未提供迁移说明。 |

过去 24 小时内无 API 破坏性变更。

---

## 3. 新模型与硬件支持

| 模型 | 类型 | 说明 |
|------|------|------|
| **Qwen4-35B-A3B** | LLM / VLM | 发布首日支持已上线；[参考指南](https://docs.sglang.io/cookbook/autoregressive/Qwen/Qwen4-35B-A3B)。Blackwell 性能跟踪进行中（[#57311](https://github.com/sgl-project/sglang/issues/57311)）。NPU（Ascend 950/910B）路线图见 [#55298](https://github.com/sgl-project/sglang/issues/55298)。 |
| **Mistral-Large-4** | LLM / VLM | 发布首日支持已上线。 |

**硬件与后端进展：**

- **CPU / DFLASH**：PR [#60722](https://github.com/sgl-project/sglang/pull/60722) 为 DFLASH 后端添加了投机解码支持 — 可在 CPU 上进行草稿验证。
- **NPU (Ascend)**：启用 HiSparse 的 GLM-5.3-w8a8 PCP 精度用例（[#60751](https://github.com/sgl-project/sglang/pull/60751)）。DeepSeek V4.1 通过设备端保留消除序列长度 CPU 回读（[#60182](https://github.com/sgl-project/sglang/pull/60182)）。Qwen4-35B-A3B 在 Ascend 950/910B 上的首日支持路线图见 [#55298](https://github.com/sgl-project/sglang/issues/55298)。
- **Intel Xeon**：Nemotron-H 模型启用中，包括 Mamba CPU 内核和 conv-state 支持（[#48308](https://github.com/sgl-project/sglang/pull/48308)）。
- **ROCm**：Qwen3.8-Flash-Next-FP8 HiCache 饱和时调度器断言回归，报告于 [#60277](https://github.com/sgl-project/sglang/issues/60277)（nightly 20261217 起）。
- **Cambricon MLU**：后端路线图见 [#45615](https://github.com/sgl-project/sglang/issues/45615)。

---

## 4. 性能与优化

| PR / Issue | 领域 | 说明 |
|------------|------|------|
| [#49474](https://github.com/sgl-project/sglang/pull/49474) | 内存 / NVLink | NVLink 对端 KV 页面读取 — 支持通过 FABRIC 句柄跨进程在超节点范围内共享 KV。 |
| [#39832](https://github.com/sgl-project/sglang/pull/39832) | 解码 / MoE | MegaMoE 持久化 top-k 归约，消除静态网格启动带来的逐步解码延迟开销。 |
| [#60574](https://github.com/sgl-project/sglang/pull/60574) | 注意力 | Nemotron_decision：在 FA4 读取中共享完整状态 KV 页面，将 56×32 token 问题中每 K/V 张量的行数从 235,264 减少至约 4,096。 |
| [#55533](https://github.com/sgl-project/sglang/pull/55533) | 投机解码 | QSA/MTP：跳过未使用的草稿扩展行，避免在 Qwen4-Exp 上进行 PLE/FP4-dim 同步。 |
| [#43527](https://github.com/sgl-project/sglang/pull/43527) | 缓存 | Qwen3.8 混合模型 QSA 缓存分片 — 在 KV-head 副本组内对原始 K/V 和压缩索引键进行分区。 |
| [#52439](https://github.com/sgl-project/sglang/pull/52439) | 内存池 | 使用固定 FABRIC 分配为 DSA 和普通 MHA KV 池提供支持（#49474 中对端读取器的前置条件）。 |
| [#60623](https://github.com/sgl-project/sglang/pull/60623) | 前填充内核 | LFM3 门控卷积前填充：通过流式传输更大的每 CTA 块而非固定 256 token 段来提升 GPU 利用率。 |
| [#60182](https://github.com/sgl-project/sglang/pull/60182) | NPU | DeepSeek V4.1：将重放序列长度保留在 NPU 设备上以跳过 CPU 回读。 |
| [#60750](https://github.com/sgl-project/sglang/pull/60750) | 注意力 | 混合 GDN 的线性注意力 ReSink-Skip 边界重建（Qwen3.5/3.6/3.8 门控 DeltaNet）。 |
| [#60655](https://github.com/sgl-project/sglang/pull/60655) | 流水线并行 | PP 通信流和阶段容量状态在解聚角色切换后重新进入 `init_pp_loop_state` 时保持一致。 |

---

## 5. 稳定性与回退

按严重程度和活跃度排序：

| # | 严重程度 | 说明 | 状态 |
|---|----------|------|------|
| [#60084](https://github.com/sgl-project/sglang/issues/60084) | **严重** | StagingAllocator 环形死锁和 `AttributeError` 崩溃 — `_handle_staging_req` 与 `unregister_decode_req` 未同步。 | 开放；昨日有活动。 |
| [#55477](https://github.com/sgl-project/sglang/issues/55477) | **严重** | FP4 MX-Block16 KV 缓存解码速度**约慢 200 倍**于 BF16，原因是每次读取都对整个池进行反量化。 | 开放。 |
| [#60277](https://github.com/sgl-project/sglang/issues/60277) | **高** | ROCm：Qwen3.8-Flash-Next-FP8 + HiCache 在 KV 池饱和时触发调度器断言（自 nightly 20261217 起出现回归）。 | 开放；尚未在 main 分支复现。 |
| [#57059](https://github.com/sgl-project/sglang/issues/57059) | **高** | 繁忙的分块前填充批次中进行 `echo+logprobs` 补全时，`add_input_logprob_return_values` 出现 `AssertionError`（长度不匹配，Qwen3.5-4B）。 | 开放。 |
| [#56249](https://github.com/sgl-project/sglang/issues/56249) | **高** | 单个约 2.9K token 提示词的 `/v1/completions` 调用在设置 `echo=true, logprobs=N` 时导致 OOM 并杀死服务器。 | 开放。 |
| [#57699](https://github.com/sgl-project/sglang/issues/57699) | **中** | `row_parallel_weight_loader` 静默丢弃超过 `tp_size × shard_size` 的行。 | 开放。 |
| [#60578](https://github.com/sgl-project/sglang/issues/60578) | **中** | Regex/EBNF xgrammar 将 EOS 提前匹配为字面量 `<\|im_end\|>`。 | 开放。 |
| [#60649](https://github.com/sgl-project/sglang/issues/60649) | **中** | `apply_rotary_emb_cpu` 在缓存为空时触发 SIGSEGV — cos/sin 查找前缺少边界检查（已在 [#60749](https://github.com/sgl-project/sglang/pull/60749) 中修复）。 | 修复 PR 已合并。 |
| [#58440](https://github.com/sgl-project/sglang/issues/58440) | **中** | DeepSeek-V4.1-Flash-1214 BOS 敏感型短上下文在非思维类提示词下崩溃。 | 开放。 |
| [#59869](https://github.com/sgl-project/sglang/pull/59869) | **低** | KDA CuTeDSL 验证：`--enable-linear-replayssm-spec` 下后 SiLU 激活舍入不一致。 | 修复 PR 待审。 |

**CI / 基础设施：** 不稳定测试追踪（[#42752](https://github.com/sgl-project/sglang/issues/42752)，555 条评论）和 CI 失败追踪（[#17050](https://github.com/sgl-project/sglang/issues/17050)，16 条评论，1 个破坏 + 19 个不稳定测试）保持活跃。CUDA 核心转储收集持续进行（[#26340](https://github.com/sgl-project/sglang/issues/26340)，437 条评论）。

---

## 6. 对应用开发者的意义

- **部署 Qwen4-35B-A3B 或 Mistral-Large-4？** 两款模型现已提供发布首日支持，部署配置可在 SGLang 文档中获取。
- **运行长上下文或混合注意力工作负载？** QSA 缓存分片 PR（#43527）直接利好 Qwen3.8 混合模型，ReSink-Skip 工作（#60750）解决了 Gated DeltaNet 变体中的前缀驱逐问题。这些改进预计将在下一个次版本发布。
- **多节点 / 超节点设置：** NVLink 对端 KV 页面读取器（#49474）和 FABRIC 后端内存池（#52439）是跨 GPU 高效 KV 共享的前提条件 — 如果你运行的是跨多节点的分解放置或张量并行工作负载，请密切关注这些 PR 的合并进度。
- **目前应避免使用 FP4 KV 缓存** — 如果对延迟敏感的话：Issue #55477 中的 200 倍回归问题尚未修复，会严重影响生产环境吞吐量。
- **投机解码用户：** 自适应 SD 路线图（[#23705](https://github.com/sgl-project/sglang/issues/23705)）旨在解决 Agent 类和混合工作负载中接受率不稳定的问题；当前实现在不同请求类型间可能表现出性能波动。
- **Intel Xeon 推理：** Nemotron-H 启用工作（#48308）正在推进中 — 如果你的目标是 CPU 仅部署，建议在 nightly 构建版本上进行测试。

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

<think>The user wants me to translate this technical report from English to Simplified Chinese. They've given me detailed rules about how to handle the translation. Let me translate it carefully, maintaining the structure and using natural technical Chinese.

Key things to remember:
- Output ONLY the translation
- Preserve all Markdown structure
- Keep URLs, numbers, dates, code, identifiers as-is
- Use natural technical Chinese register
- Don't translate project names, slugs, issue numbers, etc.

Let me translate section by section:

Title: llama.cpp Digest — 2026-12-23

Section 1: Today's Highlights
Section 2: Releases & Breaking Changes
Section 3: New Model & Hardware Support
Section 4: Performance & Optimization
Section 5: Stability & Regressions
Section 6: What This Means for Application Developers

I need to maintain the exact formatting - tables, lists, bold, etc. Let me do this carefully.
</think>


# llama.cpp 每日简报 — 2026-12-23

## 1. 今日要点

Vulkan 今日变动最为活跃，FP8 KV Flash Attention 实现原生支持并新增小 K 矩阵乘法路径，CUDA 和 HIP 则进行了定向后端优化。社区正在积极排查 RDNA1、RDNA3 和 Intel Arc B70 上的性能回退问题，多个相关 issue 已标记为 stale，维护者正在逐步处理积压。

---

## 2. 发行版本与破坏性变更

今日无新 tag 发行。以下提交已合入 master（构建版本 `b13611`–`b13638`）：

| 提交 | 变更 | 备注 |
|--------|--------|-------|
| [`b13636`](https://github.com/ggml-org/llama.cpp/commit/b13636) | **Vulkan：FP8 KV Flash Attention**，在支持的 GPU 上启用原生 fp8 矩阵加速 | 在 AMD 上启用 fp8；放宽 flip 路径的精度要求 |
| [`b13637`](https://github.com/ggml-org/llama.cpp/commit/b13637) | Vulkan：小 K 矩阵的新 mul_mat 路径 | 小列形状保持在当前路径；要求张量对齐 |
| [`b13638`](https://github.com/ggml-org/llama.cpp/commit/b13638) | CUDA/SYCL：`OUT_PROD` 配合转置的 src1（单列） | 修复 depth-mix 场景下 cuBLAS 的对齐假设 |
| [`b13630`](https://github.com/ggml-org/llama.cpp/commit/b13630) | Llama Chat UI：设置持久化到 `~/.config/llama/ui.json` | 跨 CSRF 保护的服务重启后设置可保留 |

---

## 3. 新模型与硬件支持

| PR/提交 | 范围 | 详情 |
|-----------|-------|--------|
| [`#32588`](https://github.com/ggml-org/llama.cpp/pull/32588) | **模型** | 官方集成 SenseNova Loop（由模型作者提供） |
| [`#24423`](https://github.com/ggml-org/llama.cpp/pull/24423) | **模型** | DiffusionGemma：`llama-diffusion-cli` 支持实时可视化 |
| [`#35154`](https://github.com/ggml-org/llama.cpp/pull/35154) | **模型** | Muse Glimmer KV 缓存 SWA 类型，通过 `--cache-type-k-swa` / `--cache-type-v-swa` |
| [`#35606`](https://github.com/ggml-org/llama.cpp/pull/35606) | **模型** | 支持从配置读取逐层注意力模式（如 Ling 3.x VL） |
| [`#29058`](https://github.com/ggml-org/llama.cpp/issues/29058) | **量化** | 功能请求：Prism PQ2_0（type 142）和 PTQ1_0（type 143），用于 Ternary-Bonsai-2 |
| [`#34899`](https://github.com/ggml-org/llama.cpp/pull/34899) | **后端** | ggml-cuda：新 **HGGC 后端**（阿里 ACBLAS/HGGC 运行时集成） |
| [`b13614`](https://github.com/ggml-org/llama.cpp/commit/b13614) | **OpenCL** | Adreno kernel 库搜索优先查找后端二进制文件所在目录 |

---

## 4. 性能与优化

### 已合入

- **Vulkan subgroup reduction**（[`#35618`](https://github.com/ggml-org/llama.cpp/pull/35618)）：在 `GATED_DELTA_NET` 中每个 token 只做一次 subgroup reduction——当 NV 编译器未能内联时恢复性能；使用 Kimi-Linear-48B-A3B IQ1_M 测试。
- **Adreno 850 上 OpenCL IQ MoE**（[`#35589`](https://github.com/ggml-org/llama.cpp/pull/35589)）：协同矩阵乘法 prefill GEMM + 重构 iq1_m / iq2 `MUL_MAT_ID` GEMV。
- **OpenCL KV 缓存位移**（[`#35030`](https://github.com/ggml-org/llama.cpp/pull/35030) — 已关闭）：F32→q8_0/q4_0 CPY 内核 + `kernel_fwht` 中的 32 位行运算——位移加速最高 **4 倍**。
- **Hexagon GDN 精度**（[`#34902`](https://github.com/ggml-org/llama.cpp/pull/34902)）：更高精度的 GDN F16 输出——Qwen3.6-35B-A3B Q4_0 MMLU：**79.54 → 83.19**（对比 FP16 HMX 参考值 83.20），`--hex-oplower 1, a8w8`。
- **Turing 上的 CUDA MMQ**（[`#35643`](https://github.com/ggml-org/llama.cpp/pull/35643)）：SM75 上 8 列 K 量化矩阵乘法的少量行 MMQ（Q4_K、Q5_K、Q6_K）；要求 K ≥ 4096。
- **HIP NVFP4**（[`#35594`](https://github.com/ggml-org/llama.cpp/pull/35594)）：在 gfx906 上跨展开的 MMVQ 列重用权重解码。
- **Vulkan Intel B70**（[`b13623`](https://github.com/ggml-org/llama.cpp/commit/b13623)）：Flash Attention tile-size 修复和 Linux Intel B70 上的寄存器溢出优化。

### 进行中 / 讨论中

| Issue/PR | 主题 | 详情 |
|----------|-------|--------|
| [`#34862`](https://github.com/ggml-org/llama.cpp/issues/34862) | **RFC** | 量化 KV、多序列和 GQA 的 CPU Flash Attention 解码加速方案 |
| [`#34753`](https://github.com/ggml-org/llama.cpp/issues/34753) | **回退** | `#34421` 的 `dequant_cache` 无条件启用——在 AMD RDNA1（gfx1013）上导致 Qwen4 prefill **回退 −5% 至 −9%** |
| [`#30039`](https://github.com/ggml-org/llama.cpp/issues/30039) | **回退** | Vulkan 在 GDN 混合模型上 RDNA1（gfx1010）b10455–b11429 期间 prompt 处理性能**回退约 45%** |

---

## 5. 稳定性与回退

### 高优先级

| Issue | 后端 | 摘要 | 状态 |
|-------|---------|---------|--------|
| [`#28777`](https://github.com/ggml-org/llama.cpp/issues/28777) | Meta | **DFlash2 + `--split-mode tensor` 时 GGML_ASSERT 崩溃**，位于 `ggml-backend-meta.cpp`；`--split-mode layer` 正常 | OPEN |
| [`#33817`](https://github.com/ggml-org/llama.cpp/issues/33817) | Vulkan | **MoE 缓存分配失败**，当缓存超出 Vulkan 分配限制时 | OPEN |
| [`#34833`](https://github.com/ggml-org/llama.cpp/issues/34833) | Vulkan | **Adreno 740 流水线创建失败**，所有量化着色器族均受影响（驱动 1.3.128）；F16 路径正常 | OPEN |
| [`#32370`](https://github.com/ggml-org/llama.cpp/issues/32370) | Vulkan | **i915 多 ubatch prompt 数据损坏**，GPU 排队超过 20 秒时 | OPEN |

### 中优先级

| Issue | 后端 | 摘要 | 状态 |
|-------|---------|---------|--------|
| [`#34186`](https://github.com/ggml-org/llama.cpp/issues/34186) | HIP | RDNA3（ROCm 7.2.1）上 head-size 256 + GQA 8 的 Flash Attention NaN / 错误值 | **已关闭** |
| [`#35067`](https://github.com/ggml-org/llama.cpp/issues/35067) | Vulkan | `#33800` 之后 `coopmat1` FA flip 路径对部分 KV tile 返回 `-FLT_MAX` | 已关闭 |
| [`#35054`](https://github.com/ggml-org/llama.cpp/issues/35054) | Vulkan | CMake 4.5.1 / Python 3.14.10 **编译失败** | 已关闭 |
| [`#35175`](https://github.com/ggml-org/llama.cpp/issues/35175) | CUDA | b13496 之后 SM_61（Pascal）fused RMSNorm→q8_1 **"too many resources requested for launch"** | 已关闭 |

### 低优先级 / 归档

- [`#31068`](https://github.com/ggml-org/llama.cpp/issues/31068)：Arc B70 上 SYCL XMX-ESIMD MoE 回退约 35%（stale，8 条评论）
- [`#31509`](https://github.com/ggml-org/llama.cpp/issues/31509)：Radeon 680M 上 Vulkan 全 NaN logits（禁用 integer dot 后消失）
- [`#33882`](https://github.com/ggml-org/llama.cpp/issues/33882)：gfx1152 上 Qwen4-35B-A3B-Q4_K_M 输出乱码（**已关闭**）

---

## 6. 对应用开发者的意义

**推理服务与网关** — [`#33939`](https://github.com/ggml-org/llama.cpp/pull/33939) 中新增的 `--models-cache-scan` / `--no-models-cache-scan` 标志为外部模型管理器提供了对自动发现的显式控制，适用于多租户部署场景。Llama Chat 设置现在可跨重启持久化，改善了嵌入式 UI 的用户体验。

**硬件专项建议：**
- **AMD RDNA1 用户**：在使用 GDN 混合模型时避免 Vulkan 方案；在约 45% prefill 回退问题解决前，考虑 CUDA 或 CPU 作为备选。
- **Intel Arc B70（Battlemage）**：SYCL XMX-ESIMD 路径 MoE 回退约 35%；建议使用 fallback 路径或等待修复。
- **高通 Adreno 740/850**：OpenCL 路径正在积极优化中；Adreno 740（驱动 1.3.128）量化着色器流水线创建已损坏——使用 F16 或等待驱动更新。
- **Apple Silicon / ANE**：ANE 后端路线图讨论（[`#10453`](https://github.com/ggml-org/llama.cpp/issues/10453)）仍活跃，共 46 👍；尚未实现。

**量化用户**：使用 Qwen4 或 Muse Glimmer 等混合 SWA 架构时，新的 `--cache-type-k-swa` / `--cache-type-v-swa` 标志支持逐层 KV 缓存类型选择，可能显著节省显存。

**SDK / 集成团队**：SenseNova Loop 模型集成和 DiffusionGemma 支持表明支持的架构类型在持续扩展——建议为这些新格式增加模型加载测试覆盖率。

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese while preserving the Markdown structure exactly. Let me translate this carefully, maintaining all the formatting, tables, and technical terms.

Key points to remember:
1. Output ONLY the translation, no preamble or explanation
2. Preserve all Markdown structure
3. Keep URLs, numbers, dates, code, etc. as-is
4. Keep project names, slugs, version tags, etc. in original form
5. Use natural technical Chinese register

Let me translate section by section:
</think>


# Ollama 每日简报 — 2026-12-23

## 1. 今日要点

Ollama 的 MLX runner 收到了一项针对性修复，解决了 DFlash2 前缀缓存失效问题——此前滑动窗口边界回溯时会丢弃整个前缀缓存，强制重新预填充（PR #20828）。与此同时，llama.cpp 后端在并发解码吞吐量方面正受到审查——当 `OLLAMA_NUM_PARALLEL > 1` 时，由于 KV 缓存槽不连续，解码吞吐量下降了约 43%，目前已提议将 `kv-unified` 作为默认值来缓解这一问题。在 Windows 桌面端，一个与"应用"标签页相关的控制台闪烁回归问题已被修复（PR #20824）。

---

## 2. 版本发布与破坏性变更

**过去 24 小时内无新版本发布。** 当前 PR 窗口内无 API 或配置模式变更。

---

## 3. 新模型与硬件支持

| 项目 | 详情 | 参考 |
|------|------|------|
| Blackwell (RTX 5060 笔记本) | CUDA 后端确认可用；`fattn-mma-f16.cuh` 闪存注意力路径在此 GPU 上导致偶发性崩溃 | [#20655](https://github.com/ollama/ollama/issues/20655) |
| Mistral 5 Nano / Flash | 库页面错误标注支持多模态输入；所有已发布的标签均为纯文本版本 | [#20782](https://github.com/ollama/ollama/issues/20782) |
| DFlash2 推理模型（如 `qwen4:35b-a3b-dflash2-nvfp4`） | MLX runner 快照恢复修复已合并；修复了实时 KV 对齐失败时的前缀缓存匹配问题 | [PR #20828](https://github.com/ollama/ollama/pull/20828) |

---

## 4. 性能与优化

| 问题 | 发现 | 状态 |
|-------|---------|--------|
| **并发解码吞吐量** | 当 `OLLAMA_NUM_PARALLEL=4` 且序列槽不连续时，解码吞吐量下降约 43%。根本原因：捆绑的 llama-server 缺少统一 KV 缓存。建议：当 `OLLAMA_NUM_PARALLEL > 1` 时默认启用 `--kv-unified`。 | 待处理 — [#20398](https://github.com/ollama/ollama/issues/20398) |
| **Go CI 测试耗时** | macOS 任务：**15 分 21 秒 → 4 分 21 秒**（−71%）；macOS race 检测：**13 分 32 秒 → 6 分 28 秒**（−52%）；Windows：**7 分 11 秒 → 3 分 19 秒**（−54%）。 | 已合并 — [PR #20730](https://github.com/ollama/ollama/pull/20730) |
| **DFlash2 前缀缓存（MLX）** | 滑动窗口回溯后丢弃整个前缀缓存，强制完整重新预填充。 | 修复已合并 — [PR #20828](https://github.com/ollama/ollama/pull/20828) |
| **Glimmer 工具调用流式输出阻塞** | 不完整或格式错误的工具调用会阻塞答案输出，直到流结束。 | 修复已合并 — [PR #20827](https://github.com/ollama/ollama/pull/20827) |
| **MLX runner 上下文损坏** | 并发请求（`OLLAMA_NUM_PARALLEL=4`）到 `qwen4:35b-a3b-nvfp4` 时产生乱码上下文；单请求场景不受影响。 | 待处理 — [#20402](https://github.com/ollama/ollama/issues/20402) |

---

## 5. 稳定性与回归问题

按严重程度排序：

🔴 **严重**

| 问题 | 描述 | 修复 PR |
|-------|-------------|--------|
| RTX 5060 (Blackwell) 上 CUDA 崩溃 | `fattn-mma-f16.cuh` 触发偶发性崩溃；`OLLAMA_FLASH_ATTENTION=0` 无法可靠禁用闪存注意力。 | 暂无 |
| 提示缓存超出系统内存 | llama.cpp runner 配置不可访问；在大型查找表的 CPU 后端上，`use_mmap: true` 被忽略（始终使用 `--load-mode dio`），导致完整的宿主机侧读取。 | 暂无 |

🟠 **高优先级**

| 问题 | 描述 | 修复 PR |
|-------|-------------|--------|
| `template.collate()` 丢弃后续连续助手消息中的 `ToolCalls` | 仅保留首条消息的工具调用，其余均被静默丢弃。 | 暂无 |
| `/v1/responses` 在轮次包含工具调用时丢弃助手文本（流式与非流式） | `ToResponse` 仅在无工具调用时构建消息，丢弃伴随的文本。 | 暂无 |
| 并发解码吞吐量下降（43%） | 并行负载下 KV 槽不连续导致吞吐量大幅下降。 | 建议修复 — [#20398](https://github.com/ollama/ollama/issues/20398) |
| "应用"标签页在 Windows 上控制台闪烁 | 打开"应用"标签页时，GUI 进程会弹出可见的 `powershell.exe` 窗口。 | 修复已合并 — [PR #20824](https://github.com/ollama/ollama/pull/20824) |

🟡 **中优先级**

| 问题 | 描述 | 修复 PR |
|-------|-------------|--------|
| macOS Claude Desktop "连接"按钮状态未持久化 | 按钮在重启后回退为"连接"状态，尽管集成已成功。 | 修复已合并 — [PR #20825](https://github.com/ollama/ollama/pull/20825) |
| `gemma4` 渲染器在工具 schema `array<object>` 内部项中丢弃 `pattern`、`enum`、`description` | 模型无法获取 JSON schema 约束，导致工具调用参数无效。 | 修复已合并 — [PR #20822](https://github.com/ollama/ollama/pull/20822) |
| `gemma4` 工具调用在闭合括号前出现额外 `<|"|>` 时被丢弃 | 解析器在 29 个格式错误的工具调用序列中有 24 个失败。 | 暂无 |
| Linux ROCm/CUDA 集成显卡 `use_mmap: true` 被忽略 | 始终使用 `--load-mode dio`，为大模型导致不必要的宿主机内存分配。 | 暂无 |
| 嵌入 API 静默接受负数 `dimensions` | 返回完整向量并返回 HTTP 200，而非拒绝无效输入。 | 暂无 |
| Qwen3-Embedding NFC 归一化不匹配 | 非 NFC 字符串产生的嵌入与参考分词器不一致。 | 暂无 |

---

## 6. 对应用开发者的影响

**Blackwell (RTX 5060 笔记本) 部署：** 不要依赖 `OLLAMA_FLASH_ATTENTION=0` 作为 `fattn-mma-f16.cuh` 崩溃的临时解决方案；请关注后续更新。如果闪存注意力导致您的负载不稳定，考虑回退到 pre-Blackwell CUDA 运行时直到修复发布。

**高吞吐推理服务器：** 如果您运行 `OLLAMA_NUM_PARALLEL > 1`，KV 槽不连续导致的 43% 解码吞吐量回退是一个重要问题。请跟踪 [#20398](https://github.com/ollama/ollama/issues/20398) 以获取 `kv-unified` 默认启用的进展；在此期间，您可以尝试在 llama-server 启动时手动添加 `--kv-unified` 参数。

**使用工具调用的 Agent 工作流：** 有两个 bug 影响多轮对话中的工具调用保真度。`template.collate()` bug 意味着后续连续助手消息会完全丢失其工具调用——如果您的 agent 快速连续调用工具，则需注意这个问题。`/v1/responses` 文本丢弃 bug 意味着任何伴随工具调用的助手文本对于 OpenAI 兼容 API 消费者都会丢失。

**MLX (Apple Silicon) 用户使用投机解码：** 如果您使用 DFlash2 推理模型（`qwen4:35b-a3b-dflash2-*`），[PR #20828](https://github.com/ollama/ollama/pull/20828) 中的快照恢复修复消除了滑动窗口回溯后不必要的重新预填充，这应该会显著改善长对话的延迟。

**CI/CD 流水线：** macOS 上 Go 测试套件耗时已削减约三分之二；如果您以 Ollama 内部测试时间作为门控，请更新您的 SLA 基线。

**原生 Agent 运行时（`ollama run -x`）：** 实验性原生 agent 功能已合并（[PR #20443](https://github.com/ollama/ollama/pull/20443)），聊天以 JSON 格式保存/加载（`/save`、`/load`）已在 [PR #20819](https://github.com/ollama/ollama/pull/20819) 中落地。如果您正在构建 agentic 包装器，请关注此功能以获取第一手支持信息。

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

<think>The user wants me to translate this English technical report into Simplified Chinese. I need to translate it while preserving the structure exactly, keeping technical terms, URLs, version numbers, issue numbers, etc. as-is. Let me translate this carefully, maintaining the natural technical Chinese register.

Let me go through this section by section:

# LiteLLM Digest — 2026-12-23
-> # LiteLLM 每日简报 — 2026-12-23

## 1. Today's Highlights
-> ## 1. 今日要闻

LiteLLM v1.115.0 shipped with Docker image signature verification via cosign, establishing a verifiable supply-chain artifact. The most pressing open issue is a **+46% CPU regression** across recent releases (#59919), while a **memory leak in MCP sessions** (#60553) — where deep copies of all server configs persist per open session — is also gaining traction. Token counting for DeepSeek R1 models was corrected in PR #60331, and a critical MCP OAuth refresh loop bug (#59504) awaits a fix.
-> LiteLLM v1.115.0 通过 cosign 实现了 Docker 镜像签名验证，建立了可验证的软件供应链工件。当务之急是近期版本中 **+46% 的 CPU 回归问题**（#59919），同时 **MCP 会话内存泄漏**（#60553）也引起关注——每个活跃会话都持久化了一份所有服务器配置的深拷贝。DeepSeek R1 模型的 token 计数已在 PR #60331 中修正，而 MCP OAuth 刷新循环的关键 bug（#59504）仍在等待修复。

## 2. Releases & Breaking Changes
-> ## 2. 版本发布与破坏性变更


V1.115.0 brings Docker image signing through cosign, and operators pulling the container image should verify its signature before production deployment. No API or configuration schema changes were introduced in this release.
-> 运营人员在生产环境部署前应验证镜像签名。该版本未对 API 或配置模式进行任何变更。

## 3. New Model & Hardware Support
-> ## 3. 新模型与硬件支持

LiteLLM now handles DeepSeek R1 models with proper token counting using the native tokenizer instead of cl100k_base, achieving roughly 1.8× accuracy on Chinese text. Bedrock Claude models (Fable 5.1/5.2, Opus 5.6, Sonnet 5.6) have fixed token counting endpoints that were previously returning 404 errors. The system also detects non-Claude Bedrock ARNs and strips signed thinking to prevent 400 errors. A feature request is open to add image editing and generation endpoints to batch jobs.

## 4. Performance & Optimization
-> ## 4. 性能与优化

DeepSeek R1 token counting switched to the bundled V3 tokenizer, improving accuracy on non-English content by roughly 1.8× and aligning billable token counts with the provider's actual counts. Streaming latency metrics for Claude-thinking streams now correctly record at the first real token instead of empty reasoning keepalive chunks, which previously caused 38-second pauses to report around 2 seconds. Team model lookups batch-read deployments once rather than per-tag, reducing overhead from ~25ms to a single pass for teams with large model collections. MCP upstream subscription listeners initialize concurrently instead of sequentially, eliminating 18-50 second startup blocks on multi-server setups. Redis cache entries now respect the configured TTL instead of expiring at the in-memory TTL duration.

## 5. Stability & Regressions
-> ## 5. 稳定性与回归

A significant CPU regression of +46% per request emerged between v1.105.1 and v1.114.1 on single worker instances with stubbed upstreams, which remains unresolved. MCP sessions are leaking memory because each active connection deep-copies all server configs, scaling as sessions × servers. The MCP OAuth refresh mechanism has an infinite 401 loop where successful responses lack actual credentials. Several medium-priority issues are being tracked: function.strict validation gets silently dropped, streaming cost headers report incorrect amounts while logs show the right values, Bedrock ultrafast service tiers are silently downgraded, and verbose output exposes raw api_key values.

The response cache double-counts prompt-cache tokens, Vertex pass-through requests log zero spend, and various parsing attempts fail on long strings. A low-severity issue involves OTel histogram buckets using millisecond resolution for second-valued durations.

For immediate action, deployments on v1.105.1 through v1.114.1 experiencing CPU issues should hold upgrades pending resolution of issue #59919. MCP session memory usage scales multiplicatively with the number of active sessions and server configurations, so memory monitoring becomes critical at scale.

Batch and image workloads currently lack support for image generation endpoints in the batch executor. Token billing accuracy has improved for DeepSeek R1 deployments, though any reconciliation scripts depending on specific token counts may need adjustment. Streaming latency metrics using the `gen_ai.server.time_to_first_token` histogram require review after the fix in PR #60801—historical data from the past three days likely underreports latency for Claude streams. OTel histogram metrics remain unreliable for long-running requests due to mismatched bucket granularity, suggesting custom Views or alternative instrumentation would provide better visibility into sub-minute latency patterns.

Security considerations include avoiding `litellm.set_verbose = True` in production environments, as it exposes raw API keys and control characters to stdout.

The digest is generated from GitHub data for BerriAI/litellm on 2026-12-23, with all issue and PR links pointing to the canonical repository.
</think>


# LiteLLM 每日简报 — 2026-12-23

---

## 1. 今日要闻

LiteLLM v1.115.0 通过 cosign 实现了 Docker 镜像签名验证，建立了可验证的软件供应链工件。当务之急是近期版本中 **+46% 的 CPU 回归问题**（#59919），同时 **MCP 会话内存泄漏**（#60553）也引起关注——每个活跃会话都持久化了一份所有服务器配置的深拷贝。DeepSeek R1 模型的 token 计数已在 PR #60331 中修正，而 MCP OAuth 刷新循环的关键 bug（#59504）仍在等待修复。

---

## 2. 版本发布与破坏性变更

| 版本 | 变更 | 链接 |
|------|------|------|
| **v1.115.0** | Docker 镜像现通过 cosign 签名；可使用嵌入式证书身份进行验证 | [Release](https://github.com/BerriAI/litellm/releases/tag/v1.115.0) |

**迁移注意：** 拉取 `ghcr.io/berriai/litellm:v1.115.0` 的运维人员在生产部署前应验证镜像签名。本版本无 API 或配置 schema 变更。

---

## 3. 新模型与硬件支持

| 模型 / 后端 | 详情 | 链接 |
|-------------|------|------|
| **DeepSeek R1 / R1-0528** | Token 计数现使用 DeepSeek 自有 tokenizer，不再使用 cl100k_base（中文文本精度提升约 1.8 倍） | [PR #60331](https://github.com/BerriAI/litellm/pull/60331) |
| **Bedrock Claude Fable 5.1/5.2、Opus 5.6、Sonnet 5.6** | `count_tokens` 接口现已可用（此前因 cost map 中缺少 `token_count_model` 返回 404） | [Issue #60296](https://github.com/BerriAI/litellm/issues/60296) |
| **Bedrock application inference profile ARN** | LiteLLM 现可检测非 Claude ARN 并剥离 signed thinking，避免在 Claude 与非 Claude 模型间路由时出现 400 错误 | [PR #60421](https://github.com/BerriAI/litellm/pull/60421) |
| **批处理任务中的图像编辑/生成** | 建议为批处理目标添加 `/v1/images/edits` 和 `/v1/images/generations`；目前尚未实现 | [Issue #60583](https://github.com/BerriAI/litellm/issues/60583) |

---

## 4. 性能与优化

| 领域 | 变更 | 影响 | 链接 |
|------|------|------|------|
| **DeepSeek R1 token 计数** | 切换至打包的 DeepSeek V3 tokenizer | 非英文文本精度提升约 1.8 倍；计费 token 数与提供商对齐 | [PR #60331](https://github.com/BerriAI/litellm/pull/60331) |
| **流式响应 — 首 token 耗时** | 修复 Prometheus 指标，在首个真实 token 处记录，而非空的 reasoning keepalive chunk 处 | 暂停 38 秒的 Claude-thinking 流此前报告约 2 秒 | [PR #60801](https://github.com/BerriAI/litellm/pull/60801) |
| **团队模型查找** | 一次批量读取部署配置，而非按 tag 逐次查询 | 2000 个 tag 模型的团队：约 25 ms → 单次遍历 | [PR #59637](https://github.com/BerriAI/litellm/pull/59637) |
| **MCP 上游订阅启动** | 并发（而非串行）初始化监听器 | 消除多服务器 MCP 配置下 18–50 秒的启动阻塞 | [PR #50109](https://github.com/BerriAI/litellm/pull/50109) |
| **DualCache Redis TTL** | `default_redis_ttl` 现已在写入时真正生效（此前被静默忽略） | Redis 条目不再以内存 TTL 时长过期 | [PR #60676](https://github.com/BerriAI/litellm/pull/60676)，[PR #59888](https://github.com/BerriAI/litellm/pull/59888) |

---

## 5. 稳定性与回归

| 严重性 | 问题 | 状态 | 链接 |
|--------|------|------|------|
| 🔴 **高** | **CPU 回归：v1.105.1 → v1.114.1 单请求 CPU 增长 +46%**（单 worker、OpenAI 兼容上游、桩测试） | **待处理** — 尚无修复 PR | [Issue #59919](https://github.com/BerriAI/litellm/issues/59919) |
| 🔴 **高** | **MCP 会话内存泄漏**：每个活跃 `/mcp` 会话深拷贝所有服务器配置；内存增长 = 会话数 × 服务器数 | **待处理** | [Issue #60553](https://github.com/BerriAI/litellm/issues/60553) |
| 🔴 **高** | **MCP OAuth 刷新循环**：DCR 流程在上游凭证缺失/撤销时返回 200，导致无限 401 循环 | **待处理** | [Issue #59504](https://github.com/BerriAI/litellm/issues/59504) |
| 🟡 **中** | `function.strict: true` 在 OpenAI 格式 tools 发送至 Anthropic 时被静默丢弃 | **已关闭** | [Issue #51230](https://github.com/BerriAI/litellm/issues/51230) |
| 🟡 **中** | 流式响应 cost header 返回固定值（基数为零），而 spend log 记录正确值 | **待处理** | [Issue #46364](https://github.com/BerriAI/litellm/issues/46364) |
| 🟡 **中** | Bedrock Runtime 适配器丢弃 `service_tier="ultrafast"`；静默降级或拒绝请求 | **待处理** | [Issue #60746](https://github.com/BerriAI/litellm/issues/60746) |
| 🟡 **中** | 安全：`print_verbose` 将 api_key 明文写入 stdout（未脱敏） | **待处理** | [Issue #34705](https://github.com/BerriAI/litellm/issues/34705) |
| 🟡 **中** | 响应缓存命中在 Prometheus 中将 prompt-cache token 重复计数 | **已关闭** | [Issue #51909](https://github.com/BerriAI/litellm/issues/51909) |
| 🟡 **中** | Vertex 直通 `/decisions` 请求日志中 token 和费用均为 0 | **已关闭** | [Issue #60573](https://github.com/BerriAI/litellm/issues/60573) |
| 🟢 **低** | 在 chat 直通路由上先尝试 `ast.literal_eval` 再尝试 JSON | **待处理** | [Issue #43488](https://github.com/BerriAI/litellm/issues/43488) |
| 🟢 **低** | OTel GenAI 直方图使用 SDK 默认（毫秒级）桶；以秒为单位的耗时数据被压入同一桶 | **已关闭** | [Issue #44558](https://github.com/BerriAI/litellm/issues/44558) |

---

## 6. 对应用开发者的影响

**立即行动：**
- 如果你使用 v1.105.1–v1.114.1 且在意单请求 CPU，请在 #59919 解决前暂停升级，或用实际负载进行基准测试。

**MCP 用户 — 关注内存：**
- 每个持有 `/mcp` 会话的客户端都持有一份服务器配置列表的完整深拷贝。100 个会话 × 20 台服务器的配置会急剧膨胀。在活跃部署上密切监控 RSS 占用；考虑调优会话空闲超时设置。

**批处理与图像工作负载：**
- 图像生成/编辑批处理目标尚未支持（#60583）；如果你的 `/v1/images/*` 请求通过 LiteLLM 批处理执行器路由，请提前规划。

**Token 计费精度：**
- DeepSeek R1 部署的 token 计数现已正确。如果你的计费对账脚本或 cost 缓存以 token 数为键，请确认其与新行为一致。

**监控与可观测性：**
- 使用 `gen_ai.server.time_to_first_token` 的流式延迟仪表盘在 PR #60801 修复后需要重新评估——过去约 3 天的历史数据对 Claude 流可能存在低估。
- OTel 直方图指标在长耗时请求场景下不可靠（桶刻度为毫秒而耗时为秒）；对于分秒级延迟分析，考虑自定义 Views 或其他插桩方案。

**安全暴露面：**
- 生产环境不要启用 `litellm.set_verbose = True`；api_key 和控制字符会泄漏至 stdout（#34705）。

---

*本简报数据来源为 BerriAI/litellm GitHub 仓库，生成日期：2026-12-23。所有 issue/PR 链接指向官方仓库。*

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

<think>The user wants me to translate this English technical report into Simplified Chinese. Let me carefully translate it while following all the rules:

1. Output ONLY the translation - no preamble, no explanation, no markdown fences
2. Preserve Markdown structure exactly
3. Keep URLs, numbers, dates, code, project names, issue/PR references verbatim
4. Use natural technical Chinese register

Let me translate section by section:

**Title and Date**
"Unsloth Digest — 2026-12-23" → "Unsloth 技术速报 — 2026-12-23"

**Today's Highlights**
- AMD ROCm continues to be problematic... → AMD ROCm 在本周期仍是主要痛点，Qwen4-35B-A3B 在多个代际 GPU（gfx1100、gfx1151、gfx1201）上产生非有限值 logits，并自近期 llama.cpp 提交后在 RDNA3 上出现了 18–22% 的 prompt 处理回归。
- On the positive side... → 好消息是，一个梯度检查点重构今天合并，使子 11 GB GPU 上的微调成为可能，步时间减少 2–6%，且 Studio 中的 Unsloth Agent 功能上线，支持常驻本地 agent 工作流。

**Releases & Breaking Changes**
- No new releases... → 最近 24 小时无新版本发布。无破坏性变更。

**New Model & Hardware Support**
Table content...

**Performance & Optimization**
Table content...

**Stability & Regressions**
Table content...

**What This Means for Application Developers**
Bullets...

Let me write this out carefully in proper Simplified Chinese with correct technical terminology:

- fine-tuning → 微调
- gradient checkpointing → 梯度检查点
- logits → logits（保持英文，在中文技术语境中常用）


- LoRA → LoRA
- VRAM → VRAM
- GPU → GPU
- decode/decode → 解码
- prefill → prefill（填充阶段）
- attention masks → 注意力掩码
- quantization → 量化
- export → 导出
- inference → 推理
- training → 训练
- regression → 回归
- OOM → OOM（内存溢出）
- stall → 卡死/停滞
- memory → 内存
- speed → 速度

I'll continue translating the key technical terms, maintaining consistency and technical precision in the Simplified Chinese translation. 内存估计在 Metal 平台上存在显著偏差，特别是在处理 Qwen4-35B-A3B 模型时。系统内存从 43 GB 急剧膨胀至 57 GB，而 VRAM 仅占用 9 GB，造成资源分配严重不均衡。性能回归问题同样令人关注，特别是在多 GPU 环境中，Qwen4-35B 模型在 NVIDIA 平台和 CUDA 13.3 环境下出现了严重的解码速度下降问题。
</think>


# Unsloth 技术速报 — 2026-12-23

## 今日要点

AMD ROCm 仍是本周期的主要痛点。Qwen4-35B-A3B 在多代际 GPU（gfx1100、gfx1151、gfx1201）上持续出现非有限值 logits，自近期某个 llama.cpp 提交以来 RDNA3 上的 prompt 处理还出现了 18–22% 的性能回归。好消息是，梯度检查点重构今天合并，使子 11 GB GPU 上微调成为可能，步时间降低 2–6%；Studio 的 Unsloth Agent 功能也同步上线，支持常驻本地 agent 工作流。

## 版本发布与破坏性变更

过去 24 小时无新版本发布。无破坏性变更。

## 新模型与硬件支持

| 项目 | 详情 | PR/Issue |
|------|--------|----------|
| **MiniMax-H3-Image on AMD** | 2048×2048 渲染现在可在 Radeon RX 9060 XT（31 GB RAM）上完成，不再在文本编码器阶段无限卡死 | [PR #25151](https://github.com/unslothai/unsloth/pull/25151) |
| **Qwen4 Mac 长 prompt prefill** | 系统内存充裕时读取 prompt 速度提升 12–16%；以约 3 GB 峰值内存为代价 | [PR #25179](https://github.com/unslothai/unsloth/pull/25179) |
| **Qwen-Image-2.1 Tesla T4 int8** | 首图延迟从约 126 s 降至约 86 s（1.47×），通过自动 int8 加载实现 | [PR #25017](https://github.com/unslothai/unsloth/pull/25017) |
| **Unsloth Agent** | Studio 中常驻的个人 agent，支持定时任务、记忆、Telegram 集成及 Claude Desktop 桥接 | [PR #23523](https://github.com/unslothai/unsloth/pull/23523) |

## 性能与优化

**微调内存与吞吐量**

| 变更 | 指标 | PR |
|--------|--------|----|
| 梯度检查点重试逻辑 | Qwen3.5-2B 在 2048 ctx 下现可在 10.57 GB VRAM 上训练（此前 OOM）；峰值 5.6 GB | [PR #25180](https://github.com/unslothai/unsloth/pull/25180) |
| 梯度检查点——层拟合策略 | 当仅部分层可放入 VRAM 时，每步时间减少 2–6% | [PR #25180](https://github.com/unslothai/unsloth/pull/25180) |
| Metal 内存估算器 | 高估幅度从约 11.52 GB 降至 Qwen4-35B-A3B + 22 MB LoRA 的准确值 | [Issue #24685](https://github.com/unslothai/unsloth/issues/24685) |

**训练正确性**

| 变更 | 详情 | PR |
|--------|--------|----|
| NaN loss 传播修复 | 单步 NaN 不再污染后续所有已记录 loss（影响 T4 / RTX 20 上的 float16） | [PR #25183](https://github.com/unslothai/unsloth/pull/25183) |
| DPO 注意力掩码（Gemma 3 / PaliGemma） | TRL ≤ 0.23.1 为 Gemma 3 丢弃了 `token_type_ids`；TRL 0.24.0 在 transformers 5 上破坏了 PaliGemma；二者均已修复 | [PR #25190](https://github.com/unslothai/unsloth/pull/25190) |
| transformers 5 上的 fp8-int4 QAT 导出 | `save_pretrained_torchao` 现可输出 safetensors，不再因 `Unsupported tensor type: Int4PreshuffledTensor` 失败 | [PR #25185](https://github.com/unslothai/unsloth/pull/25185) |

## 稳定性与回归

**严重——AMD ROCm**

| 级别 | 问题 | 详情 | 链接 |
|----------|-------|---------|------|
| 🔴 严重 | 非有限值 logits（Qwen4-35B-A3B） | Radeon AI PRO R9700（gfx1201）重置 slots；投机解码也无法缓解 | [Issue #24619](https://github.com/unslothai/unsloth/issues/24619) |
| 🔴 严重 | Prompt 处理回归 | RX 7900 XTX/XT（gfx1100）自 b13121-mix 起速度下降 18–22%；已定位到 `libllama × CUDA-pin` 交互层 | [Issue #23735](https://github.com/unslothai/unsloth/issues/23735) |
| 🟠 高 | GGUF 崩溃（Inkling-2-Mini） | Strix Halo APU（gfx1151）上约 100 tokens 后 `llama-server` 以 `0xC0000409 / 0xC0000374` 退出 | [Issue #20480](https://github.com/unslothai/unsloth/issues/20480) |
| 🟠 高 | Strix Halo APU 内存规划 | `--fit on` 在 64 GB APU 上规划 52 GiB；系统 RAM 从 43 GB 膨胀至 57 GB，而 VRAM 闲置 9 GB | [Issue #18316](https://github.com/unslothai/unsloth/issues/18316) |
| 🟠 高 | 解码速度回归 | Qwen4-35B 在双 NVIDIA / CUDA 13.3 环境下 b13171 解码缓慢 | [Issue #23585](https://github.com/unslothai/unsloth/issues/23585) |

**中等 / 其他后端**

| 级别 | 问题 | 详情 | 链接 |
|----------|-------|---------|------|
| 🟡 中等 | Vulkan 推理失败 | Studio 中 Qwen3-14B GGUF 在 Intel Arc A770 上产生非有限值 logits | [Issue #24771](https://github.com/unslothai/unsloth/issues/24771) |
| 🟡 中等 | 长对话 tokenization 卡顿 | 每条新消息前有 60–90 s 延迟，历史消息重新 tokenization；随对话长度增长 | [Issue #21257](https://github.com/unslothai/unsloth/issues/21257) |
| 🟡 中等 | Studio 启动画面冻结（WebKit） | Ubuntu / X11 + NVIDIA CUDA 环境下桌面版卡死在启动画面 | [Issue #24580](https://github.com/unslothai/unsloth/issues/24580) |

**近期关闭（修复已上线）**

| 修复 | 详情 | 链接 |
|-----|-------------|------|
| `fast_dequantize` / `fast_gemv` 缓存过期 | NF4 plan 缓存未检测 `offset`、`state2`、`code` 和 `absmax.data_ptr()` 变更 | [Issue #24822](https://github.com/unslothai/unsloth/issues/24822) |
| `AdamW4bit._load_dense()` stride 损坏 | `exp_avg` / `exp_avg_sq` 的非连续 stride 破坏了 `step()` 的正确性 | [Issue #24825](https://github.com/unslothai/unsloth/issues/24825) |
| `remote_moe_shims` 权重过期 | 仅检查了 `experts[0]`，后续 expert 返回了过期权重 | [Issue #24824](https://github.com/unslothai/unsloth/issues/24824) |
| `--lora-scaled` 格式不兼容 | 参数格式错误导致 llama.cpp 兼容性问题 | [Issue #22638](https://github.com/unslothai/unsloth/issues/22638) |

## 对应用开发者的影响

1. **AMD ROCm 用户——Qwen4-35B-A3B 暂缓。** 非有限值 logits 问题在 gfx1100–gfx1201 上均处于活跃状态，投机解码也无法绕过，目前无有效 workaround。今日若需在 ROCm 上运行 Qwen4，建议降级至更小量化版本，或持续关注 [Issue #24619](https://github.com/unslothai/unsloth/issues/24619) 等待修复。

2. **显存受限场景下的微调现已可行。** [PR #25180](https://github.com/unslothai/unsloth/pull/25180) 中的梯度检查点重试逻辑消除了 10–11 GB 显卡上子 3B 模型的 OOM 死亡循环。在假设需要更大显卡之前，可先评估是否能提升上下文长度。

3. **Unsloth Agent 已可用于本地 agent 流水线。** Studio agent 附带定时任务、记忆和 Telegram 桥接能力，若你正在构建人在环或通知驱动的 Unsloth 上层工作流，现在可以集成。

4. **在 Apple Silicon 上挂载大模型 LoRA 时注意 Metal 内存估算。** 约 11.5 GB 的高估问题已部分修复，但在认定显存有余裕前请实测确认实际 VRAM 占用。

5. **若使用 DPO + 视觉模型或 fp8-int4 QAT，请锁定 transformers 版本。** TRL 兼容性窗口极窄（Gemma 3 DPO 需 ≤ 0.23.1，PaliGemma 在 transformers 5 上需 ≥ 0.24.0），导出路径在版本边界处存在分歧。

</details>

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*
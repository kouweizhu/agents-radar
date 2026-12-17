# AI 基础设施日报 2026-12-17

> 生成时间: 2026-12-17 02:44 UTC | 覆盖项目: 6 个

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## 横向对比

<think>The user wants me to translate the English technical report into Simplified Chinese. Let me carefully translate this while following the rules:

1. Output ONLY the translation - no preamble, no explanation, no markdown fences
2. Preserve the Markdown structure exactly
3. Keep URLs, code spans, numbers, dates, project names, issue/PR references as-is
4. Use natural technical Chinese register

Let me translate section by section carefully.

**Key terms to translate consistently:**
- inference engine → 推理引擎
- serving → 推理服务 / 服务
- KV cache → KV 缓存
- distributed serving → 分布式推理服务
- disaggregated → 解耦
- prefill/decode → Prefill/Decode（keep as-is usually, but in Chinese context can say 预填充/解码）
- CUDA graph → CUDA Graph（keep as-is）
- multimodal → 多模态
- fine-tuning → 微调
- training → 训练
- speculative decoding → 投机解码
- gateway → 网关
- routing → 路由
- quantization → 量化
- kernel → 内核/核函数
- deployment → 部署
- framework → 框架
- release → 发布
- issue/PR → Issue/PR（keep as-is）
- batch/batching → 批处理
- memory management → 内存管理
- cost tracking → 成本追踪
- provider → 提供商
- model support → 模型支持
- optimization → 优化
- performance → 性能

Let me translate the entire document now.
</think>


# AI Infrastructure 生态系统 — 跨项目对比报告

## 2026-12-17

---

## 1. 生态系统总览

截至该日期，AI 推理生态系统呈现出清晰的**双速架构**：高性能数据中心推理引擎（vLLM、SGLang）正竞相支持 Blackwell SM120、NVFP4 KV 缓存和解耦 Prefill/Decode 方案，而轻量级本地运行时层（llama.cpp、Ollama）则在为消费级 GPU 和纯 CPU 环境打磨 FP8 量化路径和内存映射优化。在网关层，LiteLLM 持续吸收不断扩张的提供商差异，同时与成本追踪中的回归问题搏斗。与此同时，Unsloth 是本组中唯一向栈的上层移动（RL 微调方向）的项目，释放出一个信号：工具链生态正在将训练与推理视为统一管线，而非相互独立的学科。

---

## 2. 活跃度对比

| 项目 | Issues（统计窗口内） | PRs（统计窗口内） | Releases（过去 24 h） | 发布节奏信号 |
|---------|:----------------------:|:-------------------:|:--------------------:|:----------------------:|
| **vLLM** | 177（展示前 30 条） | 500（展示前 20 条） | **0** | 静默期；筹备下一版本 |
| **SGLang** | 71（展示前 30 条） | 500（展示前 20 条） | **0** | 静默期；筹备下一版本 |
| **llama.cpp** | 51（展示前 30 条） | 426（展示前 20 条） | **5**（v1.2.0 + b13393–b13401） | **最快** — 24 h 内发布 5 个版本 |
| **Ollama** | 38（展示前 30 条） | 425（展示前 20 条） | **0** | 静默期 |
| **LiteLLM** | 47（展示前 30 条） | 425（展示前 20 条） | **4**（v1.112.8、v1.114.0、v1.115.0-rc.1、v1.108.32 LTS） | **活跃** — 并行维护 stable + RC + LTS 三条线 |
| **Unsloth** | 54（展示前 30 条） | 426（展示前 20 条） | **0** | 静默期 |

**观察：**

- **llama.cpp 发布频率最高**，以绝对优势领先（5 个构建/24h），这与其单二进制分发模式一致——补丁修复直接以 commit SHA 形式发版。
- **LiteLLM 是唯一并行维护多条发布线的项目**（stable + RC + LTS），这反映了其生产级代理用户群体无法承受频繁的破坏性变更。
- **vLLM 和 SGLang** 的 Issue/PR 数量完全相同（177/500），可能表明两个项目的社区规模相近，或者数据窗口恰好捕获了同步的活动峰值。
- **除 llama.cpp 和 LiteLLM 外所有项目**均处于静默发布窗口，暗示内部可能在准备版本发布流程或年末冲刺。

---

## 3. 模型支持竞赛

### 各项目支持的模型

| 模型 / 架构 | vLLM | SGLang | llama.cpp | Ollama | Unsloth |
|---------------------|:----:|:------:|:---------:|:------:|:-------:|
| **Gemma 4**（NVFP4 KV、MoE） | ✅ | — | — | — | ✅（ROCm） |
| **DeepSeek V4 / V4.1** | ✅（SM120） | ✅（MI355X） | — | — | — |
| **Qwen4 MoE / Qwen4.1 / Qwen3.8** | ✅ | ✅ | ✅（Qwen4exp） | — | — |
| **GLM-5.3** | — | ✅（CPU + kernel） | — | — | — |
| **Mistral-Large-4**（multi-LoRA） | — | ✅ | — | — | — |
| **RWKV_WKV7** | — | — | ✅（WebGPU） | — | — |
| **Cohere Transcribe 2.0** | — | — | ✅ | — | — |
| **Nemotron 3.5 Decision 8B** | — | — | ✅ | — | — |
| **SpacemiT IME2** | — | — | ✅（CPU） | — | — |
| **Clef 2** | — | — | ✅ | ✅（已申请） | — |
| **MolmoWeb2** | — | — | — | ✅ | — |
| **LTX-2.5** | — | — | — | — | ✅ |
| **Qwen3-VL / Kimi K2.5** | ✅（RFC） | — | — | — | — |

### 评估

**vLLM** 在前沿架构支持上最为领先，活跃推进 NVFP4 KV 缓存（Blackwell SM100/SM103 上的 Gemma 4）、SM120 上的 DeepSeek V4.1，以及 Qwen3-VL/Kimi K2.5 ViT CUDA Graph 的开放 RFC。**SGLang** 紧随其后，在多后端覆盖（Intel CPU、AMD MI355X、昇腾 NPU、XPU）上表现强劲，但模型广度较窄。**llama.cpp** 覆盖的模型*跨度*最大，但优化深度较浅，适用于 CPU/嵌入式场景。**Ollama** 和 **Unsloth** 的模型覆盖面最窄，但服务于差异化的定位层（简单本地部署和微调）。

**值得关注的是：** 当前没有任何项目在正式发布版本中提供 Qwen4-VL 或任何 Qwen4 多模态变体的一类支持（first-class support）。生态圈正在向多模态方向收敛，但尚未为最新模型族的多模态变体提供稳定支持。

---

## 4. 性能前沿

### 优化工作集中领域

| 优化领域 | vLLM | SGLang | llama.cpp | Ollama | LiteLLM | Unsloth |
|--------------------|:----:|:------:|:---------:|:------:|:-------:|:-------:|
| **KV 缓存** | NVFP4、block-FP8、自适应混合精度、session hints | HiCache 回写、PD 增量传输、前缀保留 | MoE 图内缓存查找 | MLX 缓存状态评估 | — | Prompt 缓存预热 |
| **量化** | Block-FP8 CUTLASS（SM100）、lm_head 在线量化 | MI355X 上的 MXFP4、XPU 上的 FP8 | FP8 类型转换（AMD gfx942）、Q8_0 Flash Attention | — | — | — |
| **CUDA / HIP Graph** | ViT 全图 RFC、Gemma 4 图优化 | 多项评分图的保留 | Vulkan 后处理融合 | — | — | — |
| **批处理 / Prefill** | Per-layer TP/PCP/DCP、运行时引擎动态重配置 | AsyncPP 输出环消除、分块 Prefill | MADV_POPULATE_READ 模型加载 | 空闲内存缩放 | 路由同步流连接释放 | ROCm 输入批处理 |
| **分布式推理服务** | PD 解耦、Mooncake P/D 交接、NIXL KV 连接器 | PD 解耦、水位标记保留 | — | — | — | — |
| **投机解码** | — | DSpark、XPress、自适应 SD 路线图（3 种方案在研） | — | — | — | — |
| **核函数** | FlashInfer、CUTLASS、EPLB 协方差 | KDA decode（Intel CPU）、融合 sigmoid（Intel） | Vulkan Intel xe_fa、OpenCL Adreno、tinyBLAS Arm SVE | — | — | Gemma-4 MoE scale-reduce（ROCm） |
| **Embedding / RAG** | — | HiCache 多模型键 | — | — | Vertex AI 修复、Perplexity 修复 | 5.9–7.9× 重 Embedding 加速 |
| **内存管理** | — | 外部链接器 evict-before-schedule | MMQ 调优、MAP_POPULATE 移除 | MLX Metal 资源耗尽修复 | 动态限流器 v3 | Hermes 内存持久化 |

### 集中度汇总

**KV 缓存** 是整个生态圈竞争最激烈的优化层面。所有项目都在从不同维度改造 KV 缓存的存储方式（FP8/NVFP4/混合精度）、传输方式（PD 解耦、NIXL、增量传输）或保留机制（HiCache、session hints、prompt 缓存预热）。这反映出一个普遍共识：对于长上下文和 agent 类工作负载，KV 层是内存带宽和容量的主要瓶颈。

**核函数级优化** 集中在数据中心引擎（vLLM、SGLang）和 llama.cpp，Blackwell SM120 和 AMD RDNA4 是当前投入最多的硬件目标。Ollama 和 LiteLLM 位于核函数层之上，不自主开发核函数。

---

## 5. 分层定位

### 推理引擎层（数据中心）

| | vLLM | SGLang |
|---|---|---|
| **主要角色** | Paged Attention 推理引擎 | 路由 + 解耦推理服务运行时 |
| **目标部署场景** | Kubernetes、裸机 GPU 集群 | 多租户端点、前缀缓存网关 |
| **差异化能力** | Per-layer TP/PCP/DCP、运行时引擎动态重配置 | AsyncPP、PD 解耦、DSpark/XPress 投机解码 |
| **Rust 前端** | 进行中（#44280） | 不适用 |
| **分布式推理服务** | NIXL、Mooncake、HandoffPlanner | PD 解耦、水位状态交接 |

### 本地运行时层

| | llama.cpp | Ollama | Unsloth |
|---|---|---|---|
| **主要角色** | 跨平台推理库 | 一键本地模型服务 | 微调 + 本地推理 |
| **目标部署场景** | 嵌入式、纯 CPU、消费级 GPU、WebGPU | macOS/Linux 开发者与终端用户 | 进行领域适配的研究人员和实践者 |
| **差异化能力** | 支持最多后端（CUDA、HIP、Metal、Vulkan、SYCL、CPU、WebGPU、RPC、PPU） | 零配置模型管理、MLX Runner | GRPO 强化学习训练、内置奖励函数、5.9–7.9× 重 Embedding |
| **训练能力** | 无 | 无 | ✅ GRPO + 内置 reward |
| **量化深度** | 最深（k-quants、IQ、FP8、NVFP4、MXFP4） | 中等（通过 llama.cpp 支持 Q4/Q5/Q8） | 中等（通过 llama.cpp 支持 Q4/Q8） |

### 网关 / 路由层

| | LiteLLM |
|---|---|
| **主要角色** | 统一 LLM API 代理，提供提供商抽象 |
| **目标部署场景** | 内部 AI 网关、多提供商成本路由 |
| **差异化能力** | 100+ 提供商支持、支出追踪、防护栏、密钥管理 |
| **今日动态** | 4 个版本发布、OSS 遥测、cosign Docker 验证、凭据 Secret Manager 集成 |

### 定位图

```
                    高可定制性 / 低抽象层级
                              ▲
                              │
  llama.cpp ────────── Unsloth ────────── vLLM ────────── SGLang
  （库，全部后端）         （训练）          （引擎）     （路由+解耦）
                              │
                              │
                    低可定制性 / 高抽象层级
                              │
                         LiteLLM
                     （网关/路由）
                              │
                         Ollama
                    （零配置本地服务）
```

**关键洞察：** 本地运行时层正在发生分化。**llama.cpp** 正在成为所有其他项目依赖的通用推理底层（Ollama、Unsloth，甚至 SGLang 的降级路径都将核函数委托给它），而 **Unsloth** 则独特定位在训练和推理的统一工具链中。如果 Unsloth 的 GRPO 训练走向成熟，它将成为本组中唯一一个无需外部工具即可提供完整 fine-tune→serve 闭环的项目。

---

## 6. 趋势信号

### 1. ROCm 已成为全栈一等公民

每个项目今天都展示了 AMD ROCm 相关的活动：vLLM 的 gfx1151/gfx1201 页面级混合精度 KV 缓存（#75099）、SGLang 的 MI355X 优化和 FP8 类型转换修复（#52767）、llama.cpp 的 RDNA3/RDNA4 输入批处理默认值，以及 Unsloth 在 RDNA4 上对 Gemma-4 MoE 的 scale-reduce 优化。"CUDA-only 即默认假设"的时代已经结束。基础设施工程师应将 ROCm 视为任何新部署规划的必选目标，尤其是在 Blackwell 价格高企和供货紧张的背景下。

### 2. 解耦 Prefill/Decode 正快速走向成熟

vLLM 的 HandoffPlanner、NIXL KV 连接器以及与 Mooncake 的流水线并行集成，加上 SGLang 的 PD 解耦（保留水位标记）和 XPU 增量 KV 传输，表明解耦推理服务正从 RFC 阶段走向生产就绪。最关键的未解决问题（SGLang #58834：窗口空洞后 PD 解码复用 KV 缓存较少）需要在这种架构正式稳定前得到解决，但趋势已经明朗。基于前缀缓存构建应用的开发者，应为未来请求跨越多个物理节点的场景做好准备。

### 3. 投机解码正在分裂为多种方案

vLLM 尚未实现投机解码。SGLang 则有 DSpark、XPress（因果）和自适应 SD 路线图（3 种活跃方案）并存。这种分裂意味着团队无法使用同一模型轻松地在推理引擎之间比较投机解码性能。基础设施决策者应在选定具体方案前，要求各项目提供 benchmark 对等数据，因为接受率和延迟特征差异显著。

### 4. 强化学习微调正在进入生态工具链

Unsloth 的 GRPO 训练（含内置 reward）是这六个项目中唯一的基于强化学习的微调能力。这是一个重要信号：工具链生态正在将训练和推理视为统一管线。如果 llama.cpp 或 vLLM 添加 RLHF/GRPO 训练路径，将代表重大的竞争格局变化。应用开发者应关注 GRPO 训练支持是否从 Unsloth 的实验阶段扩展出来。

### 5. 多模态是下一个主要前沿 — 但尚未稳定

vLLM 的 ViT CUDA Graph RFC（#38175，71 条评论）和 SGLang 的 GLM-5.3-Flash 图像渲染工作，是最清晰的信号，表明下一代模型浪潮（Qwen3-VL、Kimi K2.5、Granite Vision、DeepSeek-OCR）正在为推理引擎中的一类多模态支持创造压力。然而，截至目前没有任何项目在正式发布版本中为最新视觉语言模型提供稳定的多模态支持。有多模态规划的团队应预期不稳定期，并直接参与 RFC 讨论。

### 6. 多提供商场景下的成本追踪是日益突出的痛点

LiteLLM 活跃的成本追踪回归问题（Bedrock 低估 #13245、Nebius 偏差 10 倍 #41782、Usage UI 自 12 月 8 日冻结 #58292）说明，多提供商网关中的成本归属是脆弱的。随着组织同时在 vLLM、SGLang 和 LiteLLM 上运行推理，缺乏统一的成本核算标准正成为运营风险。平台工程师应实现独立的支出验证，而非仅依赖 LiteLLM 内置的追踪机制。

### 7. 内存管理创新正在向 OS/内核层转移

llama.cpp 的 `MADV_POPULATE_READ` 模型加载（3 倍加速）、Unsloth 的 Hermes 跨会话内存持久化，以及 SGLang 的 HiCache 回写配合驱逐排名，都代表新一代超越推理核函数层面的内存优化。这些变化利用了 OS 层面的原语（`madvise`、`mmap`、`MADV_POPULATE_READ`），这些原语此前并不属于推理引擎的设计边界。这是一个成熟的信号：行业正在从纯粹的内核级优化走向与操作系统的协同设计。

---

*跨项目数据来源于截至 2026-12-17 23:59 UTC 的 GitHub Issue/PR 活动统计窗口。Release 数量反映主分支上的标签发布版本和 betabuild。*

---

## 各项目详细报告

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to translate the content while maintaining the Markdown structure exactly, preserving URLs, issue/PR references, code blocks, etc.

Let me translate this carefully, maintaining the professional technical Chinese register.
</think>


# vLLM 每日简报 — 2026-12-17

## 1. 今日要点

vLLM 项目正在推进多模态和分布式推理能力，其中关于 ViT 完整 CUDA Graph 支持的新 RFC（用于 Qwen3-VL、Kimi K2.5 等多模态模型）获得了社区的广泛关注（71 条评论）。一项重要 PR 已合入，添加了**每层 TP/PCP/DCP 并行组**支持（#71466），统一了细粒度并行配置方案。在性能方面，针对 SM100 的 Block-FP8 CUTLASS 内核优化展示了 Qwen3.6-27B-FP8 在 B300 上的 decode tok/s 提升 **21–24%**（#75107）。

## 2. 版本更新与破坏性变更

- **过去 24 小时内无新版本发布。**
- **quantization_config.lm_head 已合入**（#69574）：在线量化现已支持通过 `--quantization-config.lm_head` 和 `draft_lm_head` 标志对 `lm_head` 层进行量化。这解决了带宽受限 GPU 上的一个主要瓶颈——即使在使用量化权重的情况下，语言模型头层的逐 token 开销仍然很高。迁移用户应验证 `--hf-overrides` 对 `lm_head` dtype 的行为。
- **Humming-kernels 升级至 0.1.21.post1**（#74834）：显著降低了每次 Humming 线性调用的主机开销。使用自定义 CUDA 扩展的用户建议重新编译。

## 3. 新模型与硬件支持

| 项目 | 详情 | 参考链接 |
|------|---------|-----------|
| **Gemma 4 NVFP4 KV Cache** | 在 SM100/SM103 上通过 FlashInfer 后端支持 `head_dim=512` 的 NVFP4 KV Cache，包含 MTP 完整 CUDA Graph 支持 | [#62117](https://github.com/vllm-project/vllm/pull/62117) |
| **Nemotron 3.5 ASR 流式推理** | 新增 600M 参数多语言流式 ASR 模型（`nvidia/nemotron-3.5-asr-streaming-0.6b`）支持请求 | [#47455](https://github.com/vllm-project/vllm/issues/47455) |
| **ROCm 页面级混合精度 KV Cache** | gfx1151（MI350）和 gfx1201（RDNA4）的页面级混合精度 KV Cache + 自适应注意力；在相同物理显存下获得更多逻辑 token 槽位 | [#75099](https://github.com/vllm-project/vllm/pull/75099) |
| **SM120（Blackwell）DeepSeek-V4.1** | 8× RTX PRO 6000 实测可行配置，1M 上下文已验证 | [#56700](https://github.com/vllm-project/vllm/issues/56700) |
| **ERNIE 5.5 / DeepSeek-V4 稀疏注意力** | 关于 transformers 后端支持稀疏和压缩注意力模型（ERNIE 5.5、DeepSeek-V4 系列、DSA/mHC）的 RFC | [#72770](https://github.com/vllm-project/vllm/issues/72770) |

## 4. 性能与优化

### 已合入
- **SM100 Block-FP8 CUTLASS 非 swap-AB Tile 优化**（#75107）：对于 `16 < M ≤ 64` 的情况，消除了冗余权重 tile 读取。在 B300 上的 Qwen3.6-27B-FP8 实测 decode tok/s 提升 **21–24%**。  
  → 对 decode 密集型 Blackwell 部署有直接收益。

- **ROCm 稀疏 MLA Prefill FP8 查询优化**（#72447）：修复了 `q_data_type` 处理逻辑，使 CuTe DSL 接收 FP8 查询而非 BF16，从而在使用 `use_prefill_query_quantization=true` 时支持缓存上下文的复用。

- **EPLB 协方差策略**（#73582）：基于激活时序协方差的专家放置均衡算法，降低 MoE 模型峰值显存压力；功能可选启用。

### 进行中（RFC / Active PR）
- **每层 TP/PCP/DCP 并行组**（#71466）：统一整合了 ShardQ、Query 复制和 DCP 配置，减少标志位重复，简化每层并行覆盖配置。

- **调度器中的 Mooncake P/D 交接规划**（#74775/#74409）：将 prefill/decoder KV 传输规划移入 `HandoffPlanner`，使 NIXL 成为首个 `KVHandoffConnector`，为 pipeline 并行 Mooncake 部署做准备。

- **长 Prefill Decode 饥饿问题修复**（#62574）：调查 2× GB10 上 4×98k prefill 在 OOM 边界处的表现；影响文档长度混合的共享办公场景。

- **Triton Top-K 内核离群值 Gather 优化**（#61998）：提议改进 `_topk_topp_kernel` Top-K 分支的 pivot 选择策略，当前对前 8192 个 logit 采用高斯拟合，导致 6–10% 的行回退到全词表搜索。

- **CUDA Graph 捕获尺寸调优**（#62556）：Qwen-3.8-Flash-Next 配方讨论；更大的捕获尺寸可能消除 eager 模式 GDN 的主机开销。

## 5. 稳定性与回归问题

| 严重程度 | 问题 | 详情 | 临时方案 / 修复 |
|----------|-------|---------|------------------|
| **高** | TP=2 在 ROCm gfx1201（AMD R9700）上死锁 | #40980：双 R9700（RDNA4）TP=2 时 GPU 100% 占用但推理阻塞。已在 v0.19.1+rocm721 和 v0.19.2rc1 上复现。 | 无临时方案；ROCm 团队已介入 |
| **高** | DeepSeek-V4 输出乱码 | #43416：使用 `--enable-prefix-caching --trust-remote-code` 在 v0.21.0 上输出乱码 | 已关闭；可能在后续版本中修复 |
| **中** | DSv4.1 SM120 自适应校验被拒绝 | #63343：`enable_adaptive_verification` 在 SM120 上被拒绝——设备查询长度检查仅限 SM90/SM100 | 使用 SM90/SM100 或禁用自适应校验 |
| **中** | 稀疏 MLA A100 崩溃 | #66960：启用 `use_sparse=True` 的模型（DeepSeek-V3.2、GLM-5.x）在 SM80 上 Triton 回退移除后引擎初始化时硬性失败 | 使用 SM90+ 或禁用稀疏 MLA 路径 |
| **低** | 关闭时 drain 未中止请求 | #64991：到达 `--shutdown-timeout` 的请求未收到最终 chunk；进程挂起 | 仅支持优雅重启；修复 PR 待合入 |

## 6. 对应用开发者的影响

1. **Blackwell 部署**：如果在 RTX PRO 6000（SM120）上运行，Block-FP8 CUTLASS 修复（#75107）对 decode 工作负载有直接吞吐量提升。注意 SM120 的 `enable_adaptive_verification` 限制（#63343）。

2. **多模态服务**：ViT CUDA Graph RFC（#38175）针对的是已知瓶颈——将 ViT 前向传播从 eager 模式迁移到图捕获模式，可显著提升 Qwen3-VL、Kimi K2.5 等架构的吞吐量。

3. **Rust 前端**：Rust 前端特性对齐路线图（#44280）正在推进；使用 `VLLM_USE_RUST_FRONTEND=1` 的团队应关注功能差距，尤其是 gRPC 集成相关（#71356）。

4. ** Agent 工作负载**：会话感知 KV Cache 提示 RFC（#52113）和 KV 提示信封（#53421）尚处于早期阶段，但预示着未来将提供一等 API，让编排器（Dynamo 等）能够影响缓存保留和释放策略。

5. **MoE / Expert 并行**：EPLB 协方差策略（#73582）与每层 TP 组（#71466）共同实现更高效的多专家服务——与 DeepSeek-V4、Qwen3-MoE 和 Mixture-of-Depths 架构相关。

6. **分布式服务**：KV 连接器工作（NIXL pipeline 并行 decode #74735、Mooncake 交接规划 #74775）正在成熟；评估 disaggregated prefill/decode 的团队应使用最新 main 分支进行测试。

---

*简报汇总自 177 个 issue 和 500 个 PR（统计窗口：2026-12-16 00:00 – 2026-12-17 23:59 UTC）。*

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

<think>The user wants me to translate the English technical digest into Simplified Chinese. Let me go through the entire document and translate it while following all the rules:

1. Output ONLY the translation - no preamble or explanation
2. Preserve the Markdown structure exactly
3. Keep URLs, code spans, numbers, dates, project names, issue/PR references as-is
4. Use natural technical Chinese

Let me translate section by section:

## 1. Today's Highlights / 今日亮点

## 2. Releases & Breaking Changes / 版本发布与破坏性变更

## 3. New Model & Hardware Support / 新模型与硬件支持

## 4. Performance & Optimization / 性能与优化

## 5. Stability & Regressions / 稳定性与回归问题

## 6. What This Means for Application Developers / 对应用开发者的启示

Let me translate carefully, maintaining the table structures and all formatting.
</think>


# SGLang Digest — 2026-12-17

## 1. 今日亮点

SGLang 的开发持续聚焦于多后端稳定性强化和高级服务能力建设。今日最值得关注的动态集中在以下几个方面：AMD/ROCm 稳定性（一个关于 RDNA 上 hisparse KV-cache warp 宽度的 bug，以及一个确定性推理的 LDS 溢出问题）、进行中的 PD 分离 RFC 工作（版本化线格式、传输接口），以及一份在 Blackwell RTX PRO 6000 上验证 DeepSeek-V4.1-Flash 的现场测试报告（仅 PCIe）。过去 24 小时内无新版本发布，但有 500 个 PR 和 71 个 Issue 产生了活动。

---

## 2. 版本发布与破坏性变更

| 项目 | 详情 |
|------|--------|
| **无** | 过去 24 小时内无版本发布。 |

---

## 3. 新模型与硬件支持

| 模型 / 硬件 | PR / Issue | 摘要 |
|-----------------|------------|---------|
| **GLM-5.3-Flash** (Intel CPU) | [#58749](https://github.com/sgl-project/sglang/pull/58749), [#54917](https://github.com/sgl-project/sglang/pull/54917), [#54628](https://github.com/sgl-project/sglang/pull/54628) | 用于 GLM-5.3-Flash 图片对话的 Rust processor 渲染；sigmoid 激活融合进 AVX-512 的 `fused_rmsnorm_gated_cpu`；Intel CPU 上的 KDA decode 和 target verify。 |
| **DeepSeek-V4.1-Flash** (AMD MI355X / gfx950) | [#49327](https://github.com/sgl-project/sglang/issues/49327) | 在 AMD MI355X 上使用 DSpark 投机解码进行 TP4 图文推理的活跃优化追踪。 |
| **Qwen3.8-27B** (AMD MI355X / gfx950) | [#49324](https://github.com/sgl-project/sglang/issues/49324) | 在 AMD gfx950 上运行 MXFP4 量化 Qwen3.8-27B 的性能优化追踪。 |
| **Mistral-Large-4** (多 LoRA) | [#58032](https://github.com/sgl-project/sglang/pull/58032) | 多 LoRA 服务落地：支持 TRL recipe、冻结路由 MoE、NVFP4 与 FP8 checkpoint、CUDA graph、chunked prefill、radix cache 和 DSpark。 |
| **Ascend NPU** | [#56267](https://github.com/sgl-project/sglang/issues/56267), [#58422](https://github.com/sgl-project/sglang/pull/58422) | 建立 Ascend NPU 开发能力的 RFC；NUMA 到设备的自动亲和性插件已合并。 |
| **Intel XPU** (分离) | [#50829](https://github.com/sgl-project/sglang/pull/50829) | XPU 上的 PD 增量 KV 传输（`--disaggregation-decode-enable-radix-cache` 报告 `decode_prefix_len` 以跳过已缓存的前缀页）。 |
| **Cambricon MLU** | [#45615](https://github.com/sgl-project/sglang/issues/45615) | MLU 后端支持的路线图 Issue 已开启。 |

---

## 4. 性能与优化

| 领域 | PR / Issue | 详情 |
|------|------------|--------|
| **AsyncPP 4/9** (prefill) | [#56605](https://github.com/sgl-project/sglang/pull/56605) | PP prefill 现在跳过本地输出环；默认开启，消除了流水线中的额外 allreduce。 |
| **Mooncake HiCache** | [#55543](https://github.com/sgl-project/sglang/pull/55543) | 混合 SWA 模型在 Mooncake 上使用统一 L3 key 存储，将对象数量减半（每个 chunk 的 K+V 合并，而非按 TP rank 单独存储）。 |
| **HiCache 回写命中计数** | [#57434](https://github.com/sgl-project/sglang/pull/57434) | 修复 `_inc_hit_count_and_check` 在 `write_back` 策略下触发的逻辑，使 SLRU/LFU 驱逐等级计算准确。 |
| **CUDA graph 清理** | [#56483](https://github.com/sgl-project/sglang/pull/56483) | 在清理时重置可中断 CUDA graph，并在最后一个持有者释放后释放共享 graph pool；修复 PyTorch 在 pool 复用时 `use_count > 0` 的断言。 |
| **Multi-Item Scoring CUDA graph** | [#50616](https://github.com/sgl-project/sglang/pull/50616) | `--enable-mis` 不再全局禁用可中断 prefill CUDA graph；小 batch 高并发的 `/v1/score` 工作负载重新获得 graph 加速。 |
| **FlashInfer 自动调优** | [#58848](https://github.com/sgl-project/sglang/pull/58848) | FlashInfer managed（v2）自动调优存储扩展至 SM110（Thor）和 SM12x（RTX PRO 6000、RTX 5090、GB10）。 |
| **XPress 投机解码** | [#46539](https://github.com/sgl-project/sglang/pull/46539) | 新增因果 XPress 投机解码方案（开放 PR）。 |
| **自适应投机解码** | [#23705](https://github.com/sgl-project/sglang/issues/23705) | 根据每个请求的接受模式动态调整投机深度的路线图；面向 agentic 和混合工作负载。 |
| **PD 分离水印** | [#56416](https://github.com/sgl-project/sglang/pull/56416) | 通过在 prefill→decode 交接时保持水印状态，使 Aaronson–Gumbel 和 SynthID 能够在分离式 PD 上工作。 |

---

## 5. 稳定性与回归问题

| 严重程度 | Issue | 详情 | 状态 |
|----------|-------|--------|--------|
| **🔴 高** | [#58514](https://github.com/sgl-project/sglang/issues/58514) | **[AMD] Bug** — `hisparse` KV-cache kernel 在所有 ROCm 目标上硬编码 `WARP_SIZE=64`；在 RDNA（wave64）上会导致两个 token 被写入同一个设备 buffer 槽位。 | OPEN |
| **🔴 高** | [#48968](https://github.com/sgl-project/sglang/issues/48968) | **[AMD] Bug** — `--enable-deterministic-inference` 在 gfx1151（Strix Halo）上崩溃：batch 不变的 matmul Triton kernel 需要 99 KB LDS，但 RDNA 只有 64 KB 可用。 | OPEN |
| **🟡 中** | [#58834](https://github.com/sgl-project/sglang/issues/58834) | PD decode 在窗口空洞后复用的 KV cache 变少；窗口起始位置的全注意力 KV 被重新从 prefill 发送，而非从 cache 提供服务。 | OPEN |
| **🟡 中** | [#58652](https://github.com/sgl-project/sglang/issues/58652) | `Qwen25Detector` / `TrinityDetector` 在非流式输出时静默丢弃空工具调用 `("", [])`，在流式输出时若前导换行符被省略则从普通助手文本中剥离 `</tool_call>`。 | OPEN |
| **🟡 中** | [#58599](https://github.com/sgl-project/sglang/issues/58599) | `/metrics` 中缺少 retraction 和 eviction 计数器，直到首次事件触发。 | OPEN |
| **🟡 中** | [#56396](https://github.com/sgl-project/sglang/issues/56396) | External linker 在 `prefetch` 模式下在请求被调度前就驱逐了回读 KV 页，导致一旦队列+L3 容量超过设备池，预取几乎完全失效。 | OPEN |
| **🟡 中** | [#52767](https://github.com/sgl-project/sglang/pull/52767) | **[AMD] 修复** — gfx942 FP8 cast 将指数为 15 的 `e4m3fnuz` 值写为溢出（存储为 128）；补丁使其与 PyTorch 的 `e4m3fnuz` 语义一致。 | OPEN PR |
| **🟡 中** | [#58375](https://github.com/sgl-project/sglang/pull/58375) | **[XPU] 修复** — XPU 上 FP8 MoE 在设置 `gemm1_limit` 而未设置 `gemm1_alpha` 时触发断言；为 DeepSeek-V4 添加无 alpha 的 SwiGLU clamp 路径。 | OPEN PR |
| **🟢 低** | [#44895](https://github.com/sgl-project/sglang/issues/44895) | Gemma4 `input_embeds` 请求导致 target prefill 崩溃，exclusivity 错误 — 已关闭非活跃。 | CLOSED |
| **CI 基础设施** | [#42752](https://github.com/sgl-project/sglang/issues/42752) | 持续进行：PR Test Base/Extra 运行中的不稳定测试和 CI 基础设施故障追踪；486 条评论。 | OPEN |
| **CI 基础设施** | [#26340](https://github.com/sgl-project/sglang/issues/26340) | 从 `pr-test.yml` 自动收集的 CUDA coredump 事件；436 条评论。 | OPEN |
| **CI 基础设施** | [#17050](https://github.com/sgl-project/sglang/issues/17050) | CI 测试失败追踪：0 个 broken，5 个 flaky，894 个近期已修复（截至 2026-12-17 02:27 UTC）。 | OPEN |

---

## 6. 对应用开发者的启示

| 要点 | 详情 |
|----------|--------|
| **XGrammar 驱动的结构化输出** | RFC [#57870](https://github.com/sgl-project/sglang/issues/57870) 提议使用 XGrammar 实现引导生成（"Grammar as a Device"）；这将取代当前的约束解码路径，提升工具调用和 JSON schema 校验的正确性。 |
| **多 LoRA 在 Mistral-Large-4 上已可用于生产** | PR [#58032](https://github.com/sgl-project/sglang/pull/58032) 落地了完整的多 LoRA 支持（TRL recipe、NVFP4/FP8、DSpark、radix cache）；运行 LoRA adapter 的团队应测试新代码路径。 |
| **Intel CPU 后端 GLM-5.3-Flash 逐步成熟** | 三个 PR 落地了 Intel CPU 上 GLM-5.3-Flash 的 KDA decode、融合 sigmoid kernel 和 Rust processor 渲染——这是纯 CPU 部署场景下的可行替代方案。 |
| **警惕 AMD RDNA 回归问题** | 两个 AMD RDNA 目标上的 bug（#58514、#48968）处于开放未修复状态；在 Strix Halo 上避免使用 `--enable-deterministic-inference`，在 RDNA 上的 hisparse attention 也建议等待补丁落地后再使用。 |
| **CUDA graph pool 复用问题已修复** | 如果你曾遇到重复重启服务器时的 PyTorch 断言失败，PR [#56483](https://github.com/sgl-project/sglang/pull/56483) 应该解决了这个问题。 |
| **追踪开销降低** | PR [#54795](https://github.com/sgl-project/sglang/pull/54795) 停止对 `/health` 和 `/health_generate` 探测的追踪，消除了可观测性流水线中的噪音。 |
| **AsyncPP 现为默认开启** | PP prefill 中输出环消除（PR [#56605](https://github.com/sgl-project/sglang/pull/56605)）已默认开启；如果使用自定义 PP 配置，请验证流水线并行工作负载的正确性。 |
| **PD 分离水印对安全至关重要** | 如果在分离式 prefill/decode 上使用 Aaronson–Gumbel 或 SynthID，PR [#56416](https://github.com/sgl-project/sglang/pull/56416) 对于保持水印状态跨交接点的一致性是必需的。 |

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to:
1. Translate all the text content while preserving the structure
2. Keep all markdown formatting, tables, code, links, etc.
3. Keep technical terms, version numbers, issue numbers, and URLs as-is
4. Use natural technical Chinese register
5. Output ONLY the translation, no preamble or explanation

Let me translate section by section while maintaining the exact markdown structure.

Key things to translate:
- Headings
- Body text (using natural Chinese technical register)
- Table headers and content
- List items
- Bold/italic text where it makes sense in Chinese

Things to keep as-is:
- URLs
- Issue/PR numbers and links
- Version numbers
- File paths
- Code snippets
- Repository slugs

Let me do this translation carefully.
</think>


# llama.cpp 技术周报 — 2026-12-17

## 1. 今日要闻

**llama.cpp v1.2.0 正式发布**，新增对 Clef-2、Cohere Transcribe 2.0、NVIDIA Nemotron 3.5 Decision 8B BF16 以及 Spark 2.5 的 DSpark draft 支持。本次发布还将 Kolibri 重命名为 Bienenelfe，并大幅改进了 MoE 缓存机制，包括图内专家查找、流水线式直接 I/O 以及在 decode 阶段复用 prefill 临时内存。

在性能优化方面，一个新的 PR (#34869) 通过在 Linux 上使用 `MADV_POPULATE_READ`，实现了 Qwen4 35B A3B Q8 在 24GB 内存系统上的模型加载速度提升 **3 倍**（10 分钟 → 3 分钟）。此外 Vulkan 引入了运行时内核生成式结尾融合（generated epilogue fusion）。

---

## 2. 版本发布与破坏性变更

| 版本 | 提交 | 主要变更 |
|------|------|----------|
| **v1.2.0** | b13401 | Clef-2、Cohere Transcribe 2.0、Nemotron 3.5 Decision 8B BF16、DSpark drafts、MoE 图内专家查找 + 流水线 I/O、Kolibri → Bienenelfe 重命名 |
| b13400 | — | OpenCL Adreno 二进制内核获取扩展至 Android ARM64 |
| b13394 | — | `test-backend-tensor` 改为不依赖 system-ggml |

过去 24 小时内无破坏性 API 变更报告。

---

## 3. 新模型与硬件支持

| 类别 | 项目 | 详情 |
|------|------|------|
| **模型** | RWKV_WKV7 | WebGPU 支持已合并 (#33281) — head size 64/128 时保持 recurrent scan 在 GPU 上执行 |
| **模型** | Qwen4exp | QSA K/V 行列表优化：现为每 2 个 token 一个行列表，而非 8 个 (#34959) |
| **模型** | SpacemiT IME2 | CPU 后端加速 F8_E4M3 权重，通过 i8xi8 内核重打包实现 (#34390) |
| **硬件** | PPU 后端 | 新增 PPU 后端，复用 CUDA 代码 (#34899) |
| **硬件** | Adreno 850 | OpenCL 性能优化：GEMM 期间保持 Q4_K 为明文布局 (#34520) |
| **硬件** | ARM Mali | Mali-G715 的 Vulkan coopmat/MMQ 调优 (#34771) |
| **硬件** | 昇腾 NPU | CANN/AscendC 构建支持 + GDN 算子 (#34803) |
| **后端** | WebGPU | 多适配器暴露为独立设备（`WebGPU0`、`WebGPU1`…）(#34298) |
| **后端** | RPC | 并发权重上传至分片端点 (#34444) |

---

## 4. 性能与优化

**内存与加载：**
- **PR #34869**：Linux 上的 `MADV_POPULATE_READ` 使超限模型的加载时间减少约 3 倍（24GB RAM 上 Qwen4 35B Q8：10 分钟 → 3 分钟），显著改善 TTFT
- **PR #28055**：移除 Linux 上阻塞式的 `MAP_POPULATE`，不再强制立即完整加载

**内核工作：**
| 领域 | 变更 | PR |
|------|------|-----|
| Vulkan | 生成式结尾融合 — 元素级运算通过 Shaderc 在运行时融合 | #13393 |
| Vulkan | Intel xe_fa prefill 内核现支持去量化 K/V | #13392 |
| CUDA | 修复 one-column MUL_MAT_ID mat-vec 越界问题（超出 expert 行） | #13398 |
| OpenCL | 修复融合 `group_norm_mul_add` + 添加批处理测试覆盖 | #13397 |
| OpenCL | Adreno A7x Flash Attention 修复 | #13396 |
| OpenCL | 部分 set_tensor 写入 q8_0 处理正确 | #13399 |
| CUDA | 支持非连续输入的 argmax/cross-entropy | #34591 |
| CPU | Arm SVE 上的 tinyBLAS F16×F32 分发 | #33613 |

**量化与算子：**
- WebGPU：MMVQ 工作组规模调优（V100 上最高约 2 倍加速）
- Qwen4exp：2 token K/V 行列表共享减少内存占用

---

## 5. 稳定性与回退

**高优先级（活跃回退）：**

| Issue | 后端 | 状态 | 详情 |
|-------|------|------|------|
| [#27428](https://github.com/ggml-org/llama.cpp/issues/27428) | CUDA | 进行中 | draft-mtp 在多 GPU 层切分下将 prompt 处理速度减半（单 GPU 正常）— 32 条评论 |
| [#33673](https://github.com/ggml-org/llama.cpp/issues/33673) | CUDA | 进行中 | Qwen4-35B-A3B 上 draft-mtp depth ≥2 时非法内存访问 — 17 条评论 |
| [#33941](https://github.com/ggml-org/llama.cpp/issues/33941) | SYCL | 进行中 | Arc Pro B60/B70 上 oneDNN BF16 GEMM 非确定性；贪心输出每次运行不同 |
| [#32712](https://github.com/ggml-org/llama.cpp/issues/32712) | CPU (aarch64) | 进行中 | 多模态 prompt 处理自 b12211 以来慢约 3.5 倍（F16 mmproj 回退） |
| [#32245](https://github.com/ggml-org/llama.cpp/issues/32245) | CUDA | 进行中 | v1.0.0 相比 v0.8.0 在 V100（sm_70）上 prefill 显著回退 |

**中等优先级：**

| Issue | 后端 | 状态 | 详情 |
|-------|------|------|------|
| [#28721](https://github.com/ggml-org/llama.cpp/issues/28721) | Vulkan | 进行中 | 64k context 时 decode 吞吐在 Intel Arc B70（Xe2）上崩溃约 8 倍；RDNA3 不受影响 |
| [#33546](https://github.com/ggml-org/llama.cpp/issues/33546) | Metal | 进行中 | M4 长 context 时 head size 256 的 FA vec decode 慢约 2.3 倍 |
| [#31421](https://github.com/ggml-org/llama.cpp/issues/31421) | CPU | 进行中 | 自 #30637 以来，MoE 缓存命中率在 one token slots 时降至 0.6% |
| [#34326](https://github.com/ggml-org/llama.cpp/issues/34326) | SYCL | 进行中 | Arc Pro B70 上 mid-prefill 在 260,096 tokens 时中止 — ubatch 启动中的整数溢出 |

**近期已关闭：**
- #24066（Vulkan 性能下降）— 已关闭
- #27638（Intel Arc B580 上 Flash Attention O(N²) 劣化）— 已关闭
- #30892（SYCL 密集 Qwen3.8-27B 上 F16 NaN）— 已关闭

---

## 6. 对应用开发者的建议

**生产环境影响：**

1. **使用投机解码的多 GPU CUDA 用户**：draft-mtp 回退问题（#27428、#33673）会严重影响多 GPU 配置下 Qwen4 等架构的 prompt 处理吞吐量。如需在多 GPU 上使用 MTP/draft 特性，建议单 GPU 部署或等待修复后再升级。

2. **SYCL 确定性**：需要跨运行获得比特级一致推理结果的应用（可复现性、测试），在 #33941 解决前应避免在 MoE 模型上使用 SYCL 后端。

3. **Intel Arc B580/B70 上的 Vulkan**：长 context 工作负载（64k+ tokens）会出现严重吞吐崩溃。在这些硬件上建议使用 SYCL 后端。

4. **内存受限系统的模型加载**：`MADV_POPULATE_READ` 变更大幅改善了超限模型的加载速度——在内存余量不足的系统上，冷启动可快 3 倍以上。

**积极方面：**

- v1.2.0 的 MoE 缓存改进将惠及 Qwen4 MoE 及类似专家架构
- Vulkan 的生成式结尾融合实现了更激进的运行时算子融合
- 多模态修复（#34947）提升了 Kimi、Granite Vision 和 DeepSeek-OCR 模型的稳定性
- WebGPU 多适配器支持更好地利用了笔记本电脑/多 GPU 台式机的资源

**升级建议：** 如使用多 GPU 上的投机解码，请等待 draft-mtp CUDA 修复；否则 v1.2.0 可安全采用，其中包含的多模态和 Vulkan 改进值得升级。

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

<think>The user wants me to translate this English technical report about Ollama into Simplified Chinese. I need to follow the rules:

1. Output ONLY the translation, no preamble or explanation
2. Preserve the Markdown structure exactly
3. Keep URLs, link targets, code spans, numbers, dates verbatim
4. Keep project names, repository slugs, usernames, version tags, file paths and API/config identifiers in their original form
5. Issue/PR references stay as-is
6. Use natural technical Chinese, the register of a Chinese developer newsletter

Let me translate section by section:

Title: "Ollama Digest — 2026-12-17" → "Ollama 每日简报 — 2026-12-17"

## Today's Highlights

The project saw intense activity around MLX runner stability on Apple Silicon, with three related issues filed in 24 hours covering Metal resource exhaustion, KV-cache quantization, and persistent cache state evaluation. Meanwhile, a llama.cpp version bump to b13396 landed alongside several tool-calling fixes for Qwen and Gemma4 models, and the team is making progress on comprehensive API documentation via OpenAPI specs.

→ Ollama 项目今日在 MLX runner 的 Apple Silicon 稳定性方面活动频繁，24 小时内提交了三个相关 issue，涉及 Metal 资源耗尽、KV-cache 量化以及持久化缓存状态评估。同时 llama.cpp 版本升级至 b13396，并附带多个 Qwen 和 Gemma4 模型的工具调用修复，团队还在通过 OpenAPI 规范推进全面的 API 文档建设。

## Releases & Breaking Changes

No new releases in the last 24 hours.

→ 过去 24 小时内无新版本发布。

Notes: The `llama.cpp` dependency was updated from b13085 → b13396 (PR #20602), bringing upstream fixes but also exposing new edge cases (see Stability section).

注：`llama.cpp` 依赖从 b13085 升级至 b13396（PR #20602），引入了上游修复但也暴露了新的边界情况（参见稳定性章节）。

## New Model & Hardware Support

| Model / Capability | Details | Link |
|--------------------|---------|------------|
| **Clef 2** | Request filed to add Cloudflare's decision model (Apache 2.0) to Ollama Cloud | [#20600](https://github.com/ollama/ollama/issues/20600) |
| **MolmoWeb2 browser actions** | New renderer support for preserving browser action markup as assistant text during agent replay | [#20604](https://github.com/ollama/ollama/pull/20604) |
| **KV-cache quantization (MLX)** | PR #20606 proposes evaluating persistent cache state during pipelined decoding to enable Q8_0 KV-cache on Apple Silicon | [#20606](https://github.com/ollama/ollama/pull/20606) |

Ollama Cloud 收到在平台中添加 Cloudflare 决策模型（Apache 2.0 许可）的请求。同时新增 MolmoWeb2 浏览器操作渲染器支持，在智能体重放时保留浏览器操作标记为助手文本。此外，PR #20606 建议在流水线解码期间评估持久化缓存状态，以在 Apple Silicon 上启用 Q8_0 KV-cache。

**Gaps / Watch Items:**
- MLX runner continues to ignore `OLLAMA_KV_CACHE_TYPE`; `qwen3.8:27b-mlx` OOMs at 16K on 24 GB Macs ([#19857](https://github.com/ollama/ollama/issues/19857))
- `inkling-2-mini:26b-a5b-iq4_NL` fails to load on 8 GB VRAM (RTX 5060) during KV-cache allocation ([#20582](https://github.com/ollama/ollama/issues/20582))

注意：MLX runner 继续忽略 `OLLAMA_KV_CACHE_TYPE` 环境变量，`qwen3.8:27b-mlx` 在 24GB Mac 上 16K 上下文时发生 OOM（#19857）。此外，`inkling-2-mini:26b-a5b-iq4_NL` 在 8GB VRAM 的 RTX 5060 上 KV-cache 分配阶段加载失败（#20582）。

## Performance & Optimization

| Optimization | Impact | PR / Issue |
|--------------|--------|------------|
| **MLX persistent cache evaluation** | Fixes Metal resource exhaustion on long DeepSeek V4.1 generations; prevents unevaluated cache roots from retaining GPU memory | [#20606](https://github.com/ollama/ollama/pull/20606) |
| **llama-server free-memory scaling** | Scales `--fit` free-memory target proportionally on small GPUs; `qwen2.5-coder:7b-q3_K_M` improved from 8.5 → 13.1 tok/s on 4 GiB cards by loading all 29 layers vs. 22/29 | [#20116](https://github.com/ollama/ollama/pull/20116) |
| **macOS swap pressure accounting** | Includes OS lifetime swap-out increases in MLX memory pressure, fixing underreporting when compressed pages are evicted | [#19897](https://github.com/ollama/ollama/pull/19897) |
| **Tool-call name resolution** | OpenAI converter now resolves `tool_call_id` → `name` from preceding calls, fixing silent mismatches in multi-turn tool conversations | [#20587](https://github.com/ollama/ollama/pull/20587) |

The MLX persistent cache evaluation addresses Metal resource exhaustion during extended DeepSeek V4.1 inference sessions by ensuring unevaluated cache roots don't hold onto GPU memory. The llama-server free-memory scaling optimization adjusts the `--fit` target proportionally for smaller GPUs, enabling `qwen2.5-coder:7b-q3_K_M` to achieve 8.5 to 13.1 tok/s on 4 GiB cards by loading all 29 layers instead of 22. The macOS swap pressure accounting now factors in OS-level swap-out increases to properly track MLX memory pressure when compressed pages get evicted. Additionally, the OpenAI converter now properly resolves `tool_call_id` to `name` from earlier calls in the conversation, eliminating silent mismatches during multi-turn tool interactions.

## Stability & Regressions

### Critical / High Severity

The llama.cpp b13085 update introduces a critical regression: intermittent GPF in `std::regex` when using `--fit` on Qwen4-35B-A3B, plus NULL deref in `libcuda` with two or more GPU layers. MLX also faces severe issues with Metal resource exhaustion panic during extended DeepSeek V4.1 generation and cache restore failures on large prompt prefilling with qwen4_moe. Cloud model JSON reply schema handling diverges between qwen3-coder:480b-cloud and local qwen3-coder:30b, while the OpenAI reasoning effort parameter at "xhigh" gets rewritten to "max" and causes HTTP 500 errors on Qwen4 GGUF models with the llamacpp runner.

### Medium Severity

Gemma4 has parsing failures in tool calls when models write extra content before closing brackets.  The renderer also strips schema details like `pattern` and `enum`/`description` from array object properties. The `/api/generate` endpoint returns HTTP 500 with EOF errors when prompts request tool_call XML in qwen3.5:9b. Fine-tuned Qwen3.5 variants generating JSON tool calls for MolmoWeb 2 hit 500 errors. Model loading sometimes hangs indefinitely at the "Loading..." stage with six reported occurrences.

### Low Severity / Community

Long MLX requests evict both thinking-mode histories before disk saves complete, causing the next think toggle to re-read the full prompt. The `ollama launch opencode` command fails due to V2 session database incompatibility in CLI/Desktop setups. Phone number verification breaks for international numbers on ollama.com.

## What This Means for Application Developers

### 1. MLX Runner Instability on Apple Silicon
Three related issues (#20605, #20594, #20576) emerged today, all affecting long-context inference with DeepSeek V4.1 and Qwen4 MoE models. The fix in PR #20606 is still pending review. For production deployments, I should monitor memory pressure closely or reduce context windows until this merges.

### 2. Tool Calling Reliability Depends on Model Family
Gemma4 models have two active bugs (#20578, #20580) that break response parsing and schema enforcement. Qwen3.5 models with JSON tool calls (like MolmoWeb 2) should work after PR #20597 merges, but XML tool calls remain unreliable (#14986 was only recently closed). I need to add response validation and fallback handling to any pipeline depending on structured outputs.

### 3. Small GPU Users: Watch PR #20116
The llama-server `--fit` memory scaling optimization should significantly boost throughput on 4–6 GiB cards by keeping full models on GPU rather than splitting across CPU/GPU. This could be a meaningful performance gain once it merges.

### 4. OpenAI Compatibility Layer: Restrict reasoning_effort Values
Setting `"xhigh"` on Qwen4 GGUF models through `/v1/chat/completions` currently triggers HTTP 500 errors (#20598). I should stick with `"high"`, `"medium"`, or `"low"` until this gets fixed.

### 5. API Docs Improving Soon
PRs #20387–#20394 are consolidating OpenAPI specs across OpenAI, Anthropic, audio, web search, and native endpoints. I should regenerate client SDKs after these merge to get full OpenAPI coverage.</think>



</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

<think>The user wants me to translate the entire English technical report into Simplified Chinese while preserving all the formatting, tables, links, and technical terms exactly as specified in the rules.

Let me translate this carefully, maintaining the structure and making it read naturally in Chinese technical documentation style.

Key points:
- Keep all Markdown structure
- Keep URLs, version numbers, issue numbers as-is
- Don't translate project names like LiteLLM, BerriAI, etc.
- Use natural Chinese technical writing
- Preserve tables with their alignment
- Keep all formatting marks

Let me go through section by section.
</think>


# LiteLLM 技术周报 — 2026-12-17

## 今日要闻

LiteLLM 过去 24 小时内发布了四个版本（v1.112.8、v1.114.0、v1.115.0-rc.1、LTS v1.108.32），所有版本现已强制要求对 Docker 镜像进行 cosign 验证。今日报告了一个 **严重的内存泄漏** 问题（v1.113.1 proxy worker 每个请求泄漏 28–72 KiB 匿名 RSS），以及一个支出追踪回归问题（Usage 界面自 12 月 8 日起数据冻结）。正面消息是今日合并了七个 PR，其中包括凭证密钥管理器集成、默认开启的 OSS 遥测功能，以及 Vertex AI 和 Perplexity 的嵌入向量修正。

---

## 版本发布与破坏性变更

| 版本 | 类型 | 说明 |
|---------|------|-------|
| [v1.115.0-rc.1](https://github.com/BerriAI/litellm/releases/tag/v1.115.0-rc.1) | 候选发布版 | 下一个次版本的第一个 RC |
| [v1.114.0](https://github.com/BerriAI/litellm/releases/tag/v1.114.0) | 稳定版 | 当前稳定版 |
| [v1.112.8](https://github.com/BerriAI/litellm/releases/tag/v1.112.8) | 稳定版 | 补丁版本 |
| [v1.108.32](https://github.com/BerriAI/litellm/releases/tag/v1.108.32) | **长期支持版** | 最新 LTS 标签（`ghcr.io/berriai/litellm:lts`） |

**所有版本现已强制要求对 Docker 镜像进行 cosign 验证：**
```bash
cosign verify \
  --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  ghcr.io/berriai/litellm:<tag>
```

**今日合并的破坏性变更 PR：**
- [#59336](https://github.com/BerriAI/litellm/pull/59336) `feat(proxy)!` — 存储在管理后台或 `/credentials` 端点中的凭证现在可以包含 `os.environ/<NAME>` 占位符，在运行时由密钥管理器解析。现有明文凭证不受影响；这是密钥管理的可选增强功能。
- [#58106](https://github.com/BerriAI/litellm/pull/58106) `fix(vertex_ai)!` — `vertex_ai/gemini-embedding-2` 现为每个输入返回 **一条嵌入向量**，而非将其合并为一条。依赖合并输出的调用方将看到格式变化。

---

## 新模型与硬件支持

今日无新增模型系列或硬件后端。以下提供商的相关行为得到了修正：

| 提供商 | 修复内容 | PR |
|----------|-----|-----|
| Vertex AI | `gemini-embedding-2` 现为每个输入返回一条向量；批量输入不再静默合并 | [#58106](https://github.com/BerriAI/litellm/pull/58106) |
| Fireworks | `/v1/messages`、`generateContent` 和 Interactions 端点现返回 FireRouter 模型及 trace header | [#59339](https://github.com/BerriAI/litellm/pull/59339) |
| Perplexity | `encoding_format="base64_binary"` 嵌入向量现正确返回（之前被解码为 int8）；`encoding_format=float` 不再转发（不支持，会导致 400） | [#56904](https://github.com/BerriAI/litellm/pull/56904)，[#56889](https://github.com/BerriAI/litellm/pull/56889) |
| Runway | 1792×1024 和 1024×1792 图像尺寸现已映射到 gen4 支持的宽高比 | [#56901](https://github.com/BerriAI/litellm/pull/56901) |
| Hyperbolic | 默认 API base 已从废弃的 `api.hyperbolic.xyz/v1` 更新至 `api.hyperbolic.ai/inference/v1` | [#56894](https://github.com/BerriAI/litellm/pull/56894) |
| Groq | 语音转录中的 `timestamp_granularities` 现已正确转发 | [#56907](https://github.com/BerriAI/litellm/pull/56907) |

---

## 性能与优化

| 领域 | 变更内容 | PR |
|------|---------|-----|
| **Router 同步流式请求** | 在读取完成前对同步 Router 流调用 `close()` 时，现可立即释放提供商连接，而非在流对象生命周期内持续占用 | [#57512](https://github.com/BerriAI/litellm/pull/57512) |
| **动态速率限制器 v3** | 使用数据库的 Proxy 在启动及此后每 30 秒无缓存命中时，不再打印 "Internal Error: Cache cannot be empty" 日志 | [#57518](https://github.com/BerriAI/litellm/pull/57518) |
| **Fireworks 重排序** | 重排序 `instruction` 参数现按 Fireworks API 文档正确发送为 `task` 字段；分数现正确反映指令内容 | [#56900](https://github.com/BerriAI/litellm/pull/56900) |
| **Base64 附件日志记录** | 新增可选配置 `litellm_settings.strip_base64_files_from_logs`，可从所有内置日志器中移除文件/图像/音频/视频部分（此前仅 SQS/S3 v2 支持） | [#58709](https://github.com/BerriAI/litellm/pull/58709) |

---

## 稳定性与回归问题

### 🔴 P1 — 生产环境严重级别

| 问题 | 描述 | 链接 |
|-------|-------------|------|
| v1.113.1 内存泄漏 | Proxy worker 在修复前次泄漏后仍泄漏约 28–72 KiB/请求的匿名 RSS；根因为 anon_mmap + 堆增长，尚未解决 | [#58546](https://github.com/BerriAI/litellm/issues/58546) |
| Usage 界面数据冻结 | Usage 页面停留在 12 月 8 日的统计数据；成本已记录但未级联至界面 | [#58292](https://github.com/BerriAI/litellm/issues/58292) |
| Prisma 断连重连 | 定期发生的 Prisma 查询引擎崩溃导致 proxy 不稳定 | [#26886](https://github.com/BerriAI/litellm/issues/26886) |

### 🟠 P2 — 重要级别

| 问题 | 描述 | 提供商 | 链接 |
|-------|-------------|----------|------|
| `function.strict: true` 被丢弃 | OpenAI 格式的 `strict` 工具参数在路由至 Anthropic 时被静默丢弃 | OpenAI→Anthropic | [#51230](https://github.com/BerriAI/litellm/issues/51230) |
| Gemini 间歇性 503/连接错误 | 流式 `streamGenerateContent` 在首个 chunk 前中断时不重试；`num_retries` 配置始终不生效 | Gemini/Vertex AI | [#45457](https://github.com/BerriAI/litellm/issues/45457) |
| Bedrock 支出漏计 | 非流式 Bedrock 调用在客户端中途断连时支出成本漏计 | AWS Bedrock | [#13245](https://github.com/BerriAI/litellm/issues/13245) |
| Nebius 成本偏差 10 倍 | Nebius 成本追踪显示约 $250 而实际约 $2,500 | Nebius | [#41782](https://github.com/BerriAI/litellm/issues/41782) |
| JSON-RPC `id` 字段被剥离 | `pass_through_endpoints` 从 JSON-RPC 2.0 请求体中移除 `id`，导致上游响应路由失败 | 所有提供商 | [#49479](https://github.com/BerriAI/litellm/issues/49479) *（已关闭，修复中？）* |
| Headroom guardrail 无效 | Headroom 压缩在上下文窗口预检查拒绝请求之后才应用，因此 headroom 永远无法挽救超长提示词 | 核心模块 | [#46923](https://github.com/BerriAI/litellm/issues/46923) |

### 🟡 近期关闭（修复已上线）

| 问题 | 修复上线 | PR |
|-------|-----------|-----|
| Perplexity base64_binary 嵌入向量被解码为 int8 | 现返回打包后的 base64 字符串 | [#56904](https://github.com/BerriAI/litellm/pull/56904) |
| Runway 自定义 api_base：轮询发往错误主机导致 401 | 轮询现使用配置的基础地址 | [#57228](https://github.com/BerriAI/litellm/pull/57228) |
| MiniMax TTS 错误返回为 500 | 现返回提供商的真实错误码（401/429/400） | [#56913](https://github.com/BerriAI/litellm/pull/56913) |
| DeepSeek 思考模式缺少 `reasoning_content` | Assistant 消息现包含该字段 | [#31439](https://github.com/BerriAI/litellm/issues/31439) *（已关闭）* |

---

## 对应用开发者的影响

1. **如果你使用 Bedrock 或 Nebius 进行成本追踪**：请暂缓升级，直至 [#13245](https://github.com/BerriAI/litellm/issues/13245) 和 [#41782](https://github.com/BerriAI/litellm/issues/41782) 解决。当前支出数据不可靠。

2. **如果你使用 Vertex AI 嵌入向量**：请验证你的索引流程——批量嵌入输入现在每个字符串生成一条向量，而非合并为单条向量（[#58106](https://github.com/BerriAI/litellm/pull/58106)）。这是正确性修复，但如果你的代码基于合并输出构建，则会构成破坏性变更。

3. **如果你使用 Anthropic 工具的严格模式**：Anthropic 目标上的 `function.strict: true` 被静默忽略（[#51230](https://github.com/BerriAI/litellm/issues/51230)）。你的 schema 约束未被执行；在补丁发布前建议自行添加显式校验。

4. **如果你在 Kubernetes 中使用 Prisma 运行 LiteLLM**：断连重连崩溃问题（[#26886](https://github.com/BerriAI/litellm/issues/26886)）仍在持续。请监控 Pod 周期性不稳定情况。

5. **如果你使用 JSON-RPC 透传端点**：`id` 字段被剥离的 bug（[#49479](https://github.com/BerriAI/litellm/issues/49479)）会破坏 JSON-RPC 2.0 响应关联。如果你通过透传端点管理批处理任务，请仔细测试或锁定回归前的版本。

6. **如果你需要密钥管理**：新的 `os.environ/<NAME>` 凭证占位符（[#59336](https://github.com/BerriAI/litellm/pull/59336)）支持在不将密钥嵌入配置文件的情况下集成 vault/密钥管理器。通过在管理后台更新凭证值来启用该功能。

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

<think>The user wants me to translate the technical report from English to Simplified Chinese. I need to:

1. Output ONLY the translation - no preamble, no explanation, no markdown fences around the whole output
2. Preserve the Markdown structure exactly: headings, tables (including column alignment rows), lists, blockquotes, bold/italic, horizontal rules, emoji
3. Keep URLs, link targets, code spans, code blocks, numbers and dates verbatim
4. Keep project names, repository slugs, usernames, version tags, file paths and API/config identifiers in their original form
5. Issue/PR references like #12345 and their link text stay as-is
6. Use natural technical Chinese, the register of a Chinese developer newsletter

Let me carefully translate this while maintaining the structure and technical accuracy.

Title: "Unsloth Digest — 2026-12-17"
Date: 2026-12-17 stays the same

Let me translate section by section:

"Today's Highlights" → 今日要闻

"Releases & Breaking Changes" → 版本与破坏性变更

"New Model & Hardware Support" → 新模型与硬件支持

"Performance & Optimization" → 性能与优化

"Stability & Regressions" → 稳定性与回归问题

"What This Means for Application Developers" → 对应用开发者的启示

I need to be careful with technical terms and maintain consistency throughout.
</think>


# Unsloth Digest — 2026-12-17

## 今日要闻

Unsloth 团队本周合并了一轮 ROCm 优化冲刺，在单块 RDNA3/RDNA4 GPU 上默认启用了输入批处理（input batching）和 Gemma-4 MoE scale-reduce，直接回应了 RX 7900 硬件上报告的前缀处理（prefill）回归问题。Studio 同步上线了首个 GRPO（强化学习）训练路径，内置奖励函数库，为平台的 RL 微调工作流铺平了道路。在向量检索方面，大型文档集合的重新索引速度提升 **5.91×–7.88×**，这对 RAG 密集型智能体是重大利好。

---

## 版本与破坏性变更

| 变更 | 详情 | PR/Issue |
|--------|----------|----------|
| **过去 24h 无新版本** | — | — |
| **CLI 配置标志覆盖 bug** | 当配置文件使用相反的源类型时，`--local-dataset` / `--dataset` 标志被忽略，违反了文档中声明的覆盖行为 | [#23857](https://github.com/unslothai/unsloth/issues/23857) |
| **Hermes 记忆持久化** | `unsloth start hermes` 现在链接用户的记忆、SOUL.md 和技能列表，而非无状态运行；新记忆在会话间持久保存 | [#23994](https://github.com/unslothai/unsloth/pull/23994) |
| **GGUF 模型 ID 归一化** | 加载的 GGUF 量化模型无论量化命名如何，都获得一致的唯一 ID，修复了 `opencode run --continue` 时的 "Model not found" 错误 | [#23995](https://github.com/unslothai/unsloth/pull/23995) |
| **训练后 Accelerate autocast 未关闭** (已修复) | BF16/FP16 训练后 `autocast` 被永久包裹在 `model.forward` 上，导致保存模型的推理结果错误；在 `trainer.train()` 清理阶段修复 | [#24066](https://github.com/unslothai/unsloth/pull/24066) |

---

## 新模型与硬件支持

| 领域 | 更新内容 | 来源 |
|------|----------|----------|
| **训练** | **GRPO 强化学习** — Studio 现支持 GRPO 训练类型，内置固定奖励函数库（第一阶段）；此前仅支持 SFT/CPT/embedding/decision | [#24049](https://github.com/unslothai/unsloth/pull/24049) |
| **ROCm / RDNA** | **ROCm 输入批处理** (`GGML_CUDA_INPUT_BATCH=1`) 在单块 RDNA3.0（gfx1100/gfx1103）和 RDNA4（gfx1200/gfx1201）GPU 上默认启用 | [#24076](https://github.com/unslothai/unsloth/pull/24076) |
| **ROCm / RDNA** | **Gemma-4 MoE scale-reduce** 在单块 RDNA3.0/RDNA4 GPU 上默认启用 | [#24076](https://github.com/unslothai/unsloth/pull/24076) |
| **LLM** | **模型默认配置可编辑** — 用户现在可以在模型中心直接编辑并保存模型的默认运行设置，无需先加载（与 LM Studio 的 UI 功能对标） | [#24072](https://github.com/unslothai/unsloth/pull/24072) |
| **视频** | **LTX-2.5 Gemma 4 prompts** 现为每个 Gemma 4 prompt 添加 `<bos>` token，与参考编码器行为保持一致 | [#24069](https://github.com/unslothai/unsloth/pull/24069) |
| **Embedding** | **离线 HF 快照扫描** — 缓存的 HuggingFace 快照在离线状态下现可扫描 remote-code consent，解决了离线环境下启动失败的问题 | [#24075](https://github.com/unslothai/unsloth/pull/24075) |

---

## 性能与优化

| 工作负载 | 变更 | 速度提升 / 指标 | PR/Issue |
|----------|--------|------------------|----------|
| **重新Embedding（PwrAgent，9,099 文档）** | EmbeddingGemma 重新索引 | **提速 5.91×**（2h 08m → 21m 39s） | [#24058](https://github.com/unslothai/unsloth/pull/24058) |
| **重新Embedding（BGE-small，4,517 文档）** | BGE-small checkpoint | **提速 7.88×** | [#24058](https://github.com/unslothai/unsloth/pull/24058) |
| **RDNA3 前缀处理（Qwen MoE + GDN hybrid）** | `ggml_cuda_shexp_stream_plan` CUDA-only 代码路径 + HIP 上的 GDN-conv alloc-deps | **长前缀处理提升约 27% / 12%**（两个针对性修复提案） | [#23729](https://github.com/unslothai/unsloth/issues/23729) |
| **RDNA3 提示词处理（Qwen4-35B-A3B）** | ROCm 输入批处理 + scale-reduce 默认启用 | **回归恢复 −18–22%**（RX 7900 XTX/XT） | [#23735](https://github.com/unslothai/unsloth/issues/23735), [#24076](https://github.com/unslothai/unsloth/pull/24076) |
| **LLM 多卡 keepalive** | llama.cpp build 13171 keepalive 在多卡场景下的性能回归 | **6 卡配置性能恢复** | [#23928](https://github.com/unslothai/unsloth/issues/23928) |
| **Prompt cache 预热** | API 连接在压缩（compaction）之间保留热前缀缓存，而非重新读取完整对话 | 减少长对话中的冗余前缀处理 | [#23918](https://github.com/unslothai/unsloth/pull/23918) |
| **Tab 运行设置同步** | Temperature / search / tool / Deep Research 的变更在 Studio 各 Tab 下一条消息前同步 | UX 延迟降低 | [#24061](https://github.com/unslothai/unsloth/pull/24061) |

---

## 稳定性与回归问题

| 严重级别 | 问题 | 状态 | 修复 PR |
|----------|-------|--------|----------|
| 🔴 **高** | **长对话前缀处理重算** — 模型重载后，Studio/Desktop 因 KV slot cache 仅在空闲自动卸载时保存，导致完整 KV 前缀重新计算，延长对话中产生数分钟延迟 | OPEN | — | [#9037](https://github.com/unslothai/unsloth/issues/9037) |
| 🔴 **高** | **Studio 服务端挂起** — 后端在执行终端工具调用时无响应；健康检查超时，watchdog 杀死后端进程 | OPEN | — | [#21801](https://github.com/unslothai/unsloth/issues/21801) |
| 🟠 **中** | **Qwen4-35B Windows 双卡解码回归** on llama.cpp b13171 | OPEN | — | [#23585](https://github.com/unslothai/unsloth/issues/23585) |
| 🟠 **中** | **停止生成后 CPU 持续满载** — 工具调用失败后渲染器陷入重试循环；HF 下载 worker 每隔约 10s 重启；CPU 持续 ~85% | OPEN | — | [#23861](https://github.com/unslothai/unsloth/issues/23861) |
| 🟠 **中** | **Linux Desktop v0.1.934-beta WebKitNetworkProcess 崩溃** — libsoup 相关；内置浏览器挂起 | OPEN | — | [#23656](https://github.com/unslothai/unsloth/issues/23656) |
| 🟠 **中** | **Monitor tokens/s 数据不匹配** — UI 显示 40–60 t/s，但日志实际 >120 t/s，或无数据点记录 | OPEN | — | [#23886](https://github.com/unslothai/unsloth/issues/23886) |
| 🟡 **低** | **Windows AMD Smart App Control 阻止 hipInfo.exe** — venv 中未签名的 hipInfo.exe 每次更新都触发应用控制 | OPEN | #23694 | [#23694](https://github.com/unslothai/unsloth/pull/23694) |
| ✅ **已解决** | Apple M1 启动时 MPS BF16 能力检测崩溃循环 | CLOSED | — | [#22537](https://github.com/unslothai/unsloth/issues/22537) |
| ✅ **已解决** | llama.cpp build 13171 多卡 keepalive 导致性能下降 | CLOSED | — | [#23928](https://github.com/unslothai/unsloth/issues/23928) |
| ✅ **已解决** | 训练后 Accelerate autocast 未从 model 关闭 | CLOSED | #24066 | [#24066](https://github.com/unslothai/unsloth/pull/24066) |

---

## 对应用开发者的启示

1. **长对话智能体立竿见影。** Prompt cache 预热修复（[#23918](https://github.com/unslothai/unsloth/pull/23918)）意味着基于 API 的智能体在每次压缩回合后不再重新编码完整对话历史。如果你将 Unsloth Studio 作为后端并暴露 OpenAI 兼容端点，这是对话式智能体直接的延迟收益。

2. **RAG 流水线获得重新索引的重大提速。** 5.9–7.9× 重新 Embedding 提速（[#24058](https://github.com/unslothai/unsloth/pull/24058)）适用于对缺失 Embedding 的已保存 chunk 进行重新索引——这对于生产环境 RAG 系统的增量文档入库至关重要。评估是否需要升级你的流水线以利用这一改进。

3. **RL 微调现已可在 Studio 中使用。** 内置奖励函数的 GRPO 训练（[#24049](https://github.com/unslothai/unsloth/pull/24049)）第一阶段已上线。面向智能体对齐或任务特定奖励信号的团队可以在不引入外部 RL 库的情况下开始实验。

4. **RDNA3/RDNA4 上的 AMD GPU 用户应能感受到显著更快的推理速度。** 输入批处理和 scale-reduce 默认启用（[#24076](https://github.com/unslothai/unsloth/pull/24076)）直接回应了 RX 7900 硬件上报告的 18–22% 前缀处理回归。如果你通过 ROCm 运行 Unsloth，值得在你的工作负载中进行验证。

5. **如果你构建有状态的会话，请关注长对话前缀处理问题（#9037）。** 在模型重载后延长对话重新执行完整前缀处理的 bug 目前开放且讨论活跃。作为临时缓解方案，避免在会话中途触发模型重载，或关注空闲自动卸载的时机。

6. **CLI 配置标志覆盖 bug（#23857）会破坏脚本。** 当传递 `--local-dataset` 但配置文件指定了 Hub 数据集（或反之）时，CLI 标志被忽略。修复前，请确保你的配置文件和 CLI 标志使用相同的数据集源类型。

</details>

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*
# AI 基础设施日报 2027-01-02

> 生成时间: 2027-01-02 02:52 UTC | 覆盖项目: 6 个

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## 横向对比

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to:

1. Translate all the text content into Simplified Chinese
2. Keep all Markdown structure intact (headings, tables, lists, blockquotes, etc.)
3. Keep URLs, numbers, dates, project names, issue/PR references as-is
4. Use natural technical Chinese register
5. Output ONLY the translation, no preamble or explanation

Let me go through the report section by section and translate it.
</think>


# AI 推理基础设施——跨项目对比报告
**日期：** 2027-01-02 | **范围：** vLLM · SGLang · llama.cpp · Ollama · LiteLLM · Unsloth

---

## 1. 生态全景

2027 年 1 月 2 日的 AI 推理基础设施生态呈现成熟但高度活跃的演进态势。六个项目共同覆盖了完整的服务栈——从底层 CUDA/OpenCL 内核（llama.cpp）和生产级推理引擎（vLLM、SGLang），到开箱即用的本地运行时（Ollama）和网关/抽象层（LiteLLM），再到底层微调框架（Unsloth）。今日活动揭示了三大主线：**NVIDIA Blackwell（SM120）和 AMD RDNA4 的硬件专属优化**、**面向智能体多轮工作负载的 KV 缓存架构重构**、以及**跨复杂后端场景下的正确性回归问题**。整个生态正在加速分化——一边是企业级分布式推理服务（vLLM、SGLang、LiteLLM），另一边是轻量级本地/跨平台运行时（llama.cpp、Ollama、Unsloth），其中 llama.cpp 作为两路演进方向的共同底座，战略地位尤为关键。

---

## 2. 活跃度对比

| 项目 | Issues（总量） | PRs（总量） | 24 h 内发布版本 | 当前重点 |
|---------|---------------|-------------|-----------------|--------------|
| **vLLM** | 81（展示 top 30） | 500（展示 top 20） | **无** | KV offload RFC、Blackwell 内核、Rust 前端对齐 |
| **SGLang** | 40（展示 top 20） | 50（展示 top 20） | **无** | Agentic cache、动态批处理、SM120 QSA 优化 |
| **llama.cpp** | ~60+（展示 top 30） | 403（展示 top 20） | **无**（12 次提交） | MXFP4 向量化、CUDA/OpenCL 内核调优、GELU 修正 |
| **Ollama** | ~20+（展示 top 20） | ~50（展示 top 20） | **无**（3 次提交） | llama.cpp 同步升级、CLI 体验、桌面 Linux 应用 |
| **LiteLLM** | ~40+（活跃） | ~60+（活跃） | **LTS 热修复**（v1.108.1，21 个修复） | Redis 动态通道、Responses API 桥接、Nytro 加速、多 worker 协调 |
| **Unsloth** | ~60（展示 top 30） | 403（展示 top 20） | **无** | GRPO 缺陷修复、Qwen4 上下文扩展、MiniMax-H3 视频、多 GPU 训练 |

**要点：** 过去 24 小时内没有任何项目发布语义化版本号更新。整个生态处于密集开发周期。LiteLLM 是唯一一个维护 LTS 热修复节奏的项目；其余项目的最新变更均位于 `main` 分支。PR 体量（vLLM 以 500 条领跑）反映了各项目维护的后端和内核数量之庞大。

---

## 3. 模型支持竞赛

| 模型 / 架构 | vLLM | SGLang | llama.cpp | Ollama | LiteLLM | Unsloth |
|---------------------|------|--------|-----------|--------|---------|---------|
| **Qwen4**（35B-A3B，65K ctx） | — | — | — | Via llama.cpp | Via gateway | ✅ 原生支持 |
| **DeepSeek-V4** | — | ✅ HiCache SWA | — | Via llama.cpp | Via gateway | — |
| **DeepSeek-V3 / MoE** | ✅ KV offload + TP | ✅ DSA（gfx950） | ✅ 40-expert topk | Via llama.cpp | Via gateway | — |
| **Cosmos** | ✅ 新模型支持 | — | — | Via llama.cpp | Via gateway | — |
| **MiniMax-H3**（视频） | — | — | — | Via llama.cpp | Via gateway | ✅ 视频 + GGUF |
| **Inkling 2** | ✅ Attention 修复 | ✅ RPB 优化 | ✅ Hadamard 支持 | Via llama.cpp | Via gateway | — |
| **Gemma 4** | — | — | ✅ Hadamard | Via llama.cpp | Via gateway | — |
| **Gemma 3** | — | ✅ 上下文并行 | — | Via llama.cpp | Via gateway | ✅ 上下文并行 |
| **CogVLM** | — | — | ✅ 转换修复 | Via llama.cpp | Via gateway | — |
| **Mistral-Nemo-Chonk** | ✅ Rust 前端 | ✅ gfx950 DSA | — | Via llama.cpp | Via gateway | — |
| **Ling**（1M token ctx） | ✅ CSA block cap 修复 | — | — | Via llama.cpp | Via gateway | — |
| **NemoChonk-Flash-422B** | ✅ Mistral 原生 | — | — | Via llama.cpp | Via gateway | — |

**竞速领先者：** llama.cpp——作为通用 GGUF 运行时，它是 Ollama 和 LiteLLM 几乎所有模型的执行底座，无需任何直接工程投入即可受益。**vLLM 和 SGLang 在 Blackwell（SM120）优化和智能体 KV 管理上正面竞争**，SGLang 在原地 KV 读取（已落地，吞吐量提升 3–4%）上领先，vLLM 在 KV offloading 广度（多个并发 RFC）上占优。**Unsloth 是唯一支持视频生成**（MiniMax-H3）的项目，也是唯一一个专注于微调而非推理服务的框架。

---

## 4. 性能前沿

今日的性能优化工作集中于五个前沿阵地：

### KV 缓存架构（vLLM · SGLang）
两款旗舰引擎均在 KV 缓存架构上深度投入。vLLM 有三条并发 RFC（#76227、#74139、#67816），涵盖统一存储准入策略、生命周期契约和通用 DRAM offload 后端。SGLang 正在推进面向超节点级 GPU-host KV 共享的智能体缓存调度。两者的共同判断是：**智能体和多轮工作负载需要感知工作负载特性的 KV 缓存分层**（GPU L1 → 主机 DRAM L2 → 磁盘 L3），而非简单的 LRU 淘汰策略。

### Blackwell GPU 内核竞速（vLLM · SGLang）
- **vLLM**：ROCm W4A16 prefill 在 gfx12x（RDNA4）上最高达 3.6× 加速；CUDA Graph 对 SM120 的 capture 修复。
- **SGLang**：QSA BF16 原地 KV 读取在 RTX PRO 6000 Blackwell（SM120）上实现 +3.08–3.80% 吞吐量；dsv41 prefill_k_slots 内核融合。
- **llama.cpp**：MXFP4 MMQ 向量化（warp 级 128 位加载）、Q4_K/Q5_K MoE MMQ 内核、sm_75 DP4A 自动检测（GTX 16xx/MX 系列上 prefill 加速约 3×）。
- **Unsloth**：Qwen4-35B 上下文从 32K 翻倍至 65K，在 8 GB 消费级显卡上无吞吐损失。

### 量化（llama.cpp · vLLM）
llama.cpp 在量化多样性上领先（MXFP4、Q4_K、Q5_K、IQ 系列、FP8），并根据硬件选择对应内核实现。vLLM 侧重于 offload 感知的量化布局。两者的设计思路正在趋同：**量化必须与 offloading、批处理策略联合设计**，而非视为训后一步。

### 分布式协调（LiteLLM · SGLang · Unsloth）
- **LiteLLM**：Redis 支撑的动态通道，支持加权聊天并发共享和可选的副本隔离——数据中最复杂的多 worker 协调工作。
- **SGLang**：ReqToTokenPool 批处理行绑定，以快速路径消除全新鲜/全复用场景下的逐请求 KV 查找开销。
- **Unsloth**：多 GPU PyTorch compile once-once 优化；跨 16 GB 显卡的显存借用；UNSLOTH_PARALLEL=auto 现已支持 T4 卡。

### CPU 热路径加速（LiteLLM）
LiteLLM 的可选 Nytro 加速模块——面向余弦相似度、最近排名延迟百分位数、Gnani PCM16 重采样的 Intel Xeon Gold 6448H 优化——是今日数据中唯一的显式 CPU 向量化工作。零导入开销的设计（通过 `LITELLM_DISABLE_NYTRO=1` 禁用）为可选硬件加速树立了良好典范。

---

## 5. 分层定位

| 层级 | 项目 | 职责 |
|-------|----------|------|
| **内核 / 量化运行时** | llama.cpp | 最底层：CUDA/ROCm/OpenCL/Vulkan/Metal 内核，GGUF 加载，量化，Flash Attention。是一切其他项目的底座。 |
| **生产推理引擎** | vLLM、SGLang | 高吞吐服务，支持 TP/PP/SP、投机解码、Paged Attention、KV Offloading。目标：数据中心 GPU 集群。 |
| **本地 / 跨平台运行时** | Ollama | 开箱即用的二进制分发、CLI、TUI、桌面应用（macOS/Windows/Linux）。内嵌 llama.cpp。目标：笔记本/桌面环境下的开发者和终端用户。 |
| **网关 / 抽象层** | LiteLLM | 多 provider 路由、Responses ↔ Chat Completions 桥接、Redis 通道协调、可观测性。目标：将推理基础设施标准化的工程团队。 |
| **微调框架** | Unsloth | 低显存 LoRA/QLoRA 训练、GRPO/ORPO 训练、视频生成微调。目标：在消费级 GPU 上定制模型的从业者。 |

**关键洞察：** llama.cpp 占据独一无二的战略位置——它同时是 Ollama（消费层）的执行引擎、vLLM CUDA 路径的内核来源，以及 LiteLLM OpenAI 兼容路由的兜底后端。llama.cpp 的任何变更（例如今日的 GELU 精度修复、MXFP4 向量化，或 Ollama 中 llama.cpp 同步至 b13895）都会层层传导至所有上层项目。这使得 llama.cpp 成为整个生态中**杠杆效应最高的单一项目**。

---

## 6. 趋势信号

### 1. 智能体工作负载正在重塑 KV 缓存设计
vLLM 三条并发 RFC（#76227、#74139、#67816）与 SGLang 的智能体缓存调度（#43098）同时针对多轮前缀复用、准入控制和 GPU-host 分层——这是最清晰的信号。**推理引擎不再为单次补全优化**——它们正在为长时程智能体会话工程化，其中前缀复用、KV offloading 和内存层级管理主导吞吐量。构建对话或智能体系统的应用开发者，应为 2027 年上下文窗口管理和计费方式的重大变化做好准备。

### 2. Blackwell（SM120）优化正在加速
三个项目（vLLM、SGLang、llama.cpp）正在积极针对 RTX PRO 6000 Blackwell 优化。工作覆盖 CUDA 内核、原地 KV 读取、W4A16 反量化及量化布局。这是领先指标：**Blackwell 将成为 2027 年推理的标准数据中心 GPU**，率先交付调优内核的项目将拿下部署份额。llama.cpp 中的 sm_75 DP4A 自动检测表明，优化工作同步覆盖了旧架构。

### 3. 多 Worker 协调正在下沉至推理引擎
LiteLLM 的 Redis 动态通道和 SGLang 的 ReqToTokenPool 从不同角度解决同一问题：**如何在没有中心瓶颈的前提下协调多 worker 吞吐量**。这是对"每 GPU 一进程"模型的重大突破。预计该模式将成为所有处理 >10 并发请求的生产部署的标准。

### 4. 正确性回归的复杂度正在上升
今日的回归问题涵盖 CUDA Graph capture 崩溃（#67488）、GRPO 训练中的 LoRA 适配器路由（Unsloth）、Responses API 角色编码（LiteLLM）、以及投机解码的非确定性（SGLang）。共同特征：**回归发生在多个复杂特性的交叉地带**（LoRA + fast_inference + GRPO；投机解码 + 权重绑定；Responses 桥接 + ChatGPT plan）。随着各项目增加更多可配置项，每个 bug 的影响范围都在扩大。运维人员应将推理引擎升级视为与应用代码同等重要的回归测试对象。

### 5. llama.cpp 仍是通用底座
Ollama 直接依赖 llama.cpp（今日同步至 b13895），意味着 llama.cpp 的每一项优化——Prompt 缓存、MXFP4 向量化、GELU 精度修复、sm_75 DP4A 检测——都自动传导至增长最快的本地推理 UI。llama.cpp → Ollama → LiteLLM（通过 OpenAI 兼容）→ 生产部署这条链路，已构成一条可信的完整推理栈。评估推理基础设施的团队，应先找准自己在这条光谱上的位置。

### 6. Unsloth 的微调聚焦标志着闭环形成
Unsloth 是唯一专注于训练端的项目，今日活动（GRPO 缺陷修复、Qwen4 上下文扩展、MiniMax-H3 视频微调）表明**模型服务与模型定制之间的鸿沟正在收窄**。随着推理成本下降，任务化微调的边际价值上升。Unsloth 在受限硬件（T4、8 GB 显卡）上的显存借用和多 GPU 工作表明，微调正在从企业专属走向个人从业者可及。

---

*跨项目分析数据来源：vLLM、SGLang、llama.cpp、Ollama、LiteLLM、Unsloth 的 GitHub 数据，2027-01-02。各项目独立摘要提供了完整的 PR/Issue 引用编号。*

---

## 各项目详细报告

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese while following specific rules. Let me translate this carefully, maintaining the structure and technical terminology.

Key points to remember:
- Output ONLY the translation, no preamble
- Preserve all Markdown structure
- Keep URLs, code, numbers, dates verbatim
- Keep project names, slugs, issue numbers as-is
- Use natural technical Chinese

Let me translate section by section.
</think>


# vLLM 项目日报 — 2027-01-02

---

## 1. 今日要闻

vLLM 项目正从多个方向同步推进 KV Offload 基础设施：三项 RFC 同时进行，分别聚焦统一存储准入（#76227）、生命周期契约（#74139）和通用卸载后端（#67816）。性能侧，ROCm W4A16 在 gfx12x GPU 上的 prefill 加速最高达 3.6 倍（#79637），与此同时 Ampere 上的 Qwen3-30B BF16 MoE 批量不变性调优也在进行中（#79537）。多个关键的调度器和卸载 bugfix 已合入，包括音视频编码器缓存死锁修复（#79523）和异步 KV 加载节流修复（#79344）。

---

## 2. 版本发布与破坏性变更

**过去 24 小时内无新版本发布。** 但以下破坏性变更值得关注：

- **#79639** — cuDNN SDPA 禁用范围现限定在 worker 调用级别，而非导入时。之前 `from vllm import LLLM` 会切换进程级的 PyTorch 标志，现已修正。若在同一进程中混用训练器和 vLLM，请评估下游影响。
  - PR: https://github.com/vllm-project/vllm/pull/79639
  - 修复: #74787

---

## 3. 新增模型与硬件支持

| 类别 | 详情 | 参考 |
|------|------|------|
| **新模型** | Cosmos VLM 模型接入（待公开发布） | #79413 |
| **Rust Frontend** | 通过新的 `mistral` 渲染器支持 Mistral 原生 checkpoint（如 `mistralai/NemoChonk-Flash-422B-A24B-Preview`） | #75673 |
| **ROCm** | gfx12x（RDNA4）离散 GPU 的 W4A16 prefill 优化 | #79637 |
| **Ampere (SM80)** | Qwen3-30B BF16 MoE 在 Ampere 上的批量不变性调优进行中 | #79537 |
| **上下文扩展** | Ling CSA 融合路径 block 上限提升，支持 1M token 上下文 | #79499 |

---

## 4. 性能与优化

| 领域 | 描述 | PR / Issue |
|------|------|-------------|
| **ROCm W4A16** | gfx12x 上 prefill 提速最高 3.6 倍，通过即时 W4→FP8 反量化实现 | #79637 |
| **KV Offload (Triton)** | 降低 `swap_blocks_batch` 中 CUDA launch 和 H2D staging 开销，消除冗余描述符分配与事件 | #79640 |
| **Inkling 2** | 降低分段 CUDA 图中 attention prologue 开销（已合入） | #79623 |
| **批量不变性 MoE** | Qwen3-30B BF16 在 Ampere 上的批量不变性调优；修复 SM80 的 `_get_tuned_matmul_arch_family()` | #79537 |
| **DeepSeek MLA** | RoPE+KV-cache 融合在 -O2 级别启用，配合 LayerName 提升 | #78585 |
| **快照驱逐** | WIP: 基于策略分配优先级的快照驱逐顺序（#79646，堆叠于 #79260 之上） | #79646 |
| **基准测试** | 在 `benchmark_rope.py` 中新增 `torch.compile` 基准 | #78406 |

---

## 5. 稳定性与回退问题

| 严重程度 | Issue | 描述 | 状态 |
|----------|-------|------|------|
| **高** | #67488 | RTX PRO 6000 Blackwell（SM120）上 Qwen3.6-27B-FP8 + LoRA CUDA 图捕获时内存越界访问（Xid 31） | Open |
| **高** | #61052 | NVIDIA vGPU 上 CPU KV offload 崩溃，`cuMemcpyBatchAsync` 错误 | Open |
| **中** | #79523 | 音视频中音频编码器缓存死锁（修复 PR 已合入） | 已修复（#79523） |
| **中** | #79344 | 节流异步 KV 加载导致调度器中本地请求饥饿（修复 PR 待审） | 修复 PR: #79344 |
| **中** | #73786 | 跨分片张量键重复时静默选择胜出方，导致结果错误 | Open |
| **中** | #77096 | 推测解码中 GDN 草稿模型状态在部分接受后未回滚 | Open |
| **低** | #79515 | `vllm bench sweep serve --resume` 在工作负载参数变更后仍报告缓存测量结果 | Open |

---

## 6. 应用开发者需要关注的事项

**智能体与多轮对话场景：**
- KV offloading RFC（#76227, #74727）旨在改善智能体场景下的前缀复用和准入控制，预计重复 prompt 场景下 TTFT 将有提升。
- 混合模型（全注意力 + 滑动窗口）的多轮前缀缓存持续完善中（#79508, #53786）。

**RL / 推测解码用户：**
- RL rollout batch 的自适应准入（#68546）将提升 RL 训练负载下的 KV cache 利用效率。
- GDN 草稿回滚修复（#77096）即将合入，请关注上游进展。

**多模态部署：**
- 视频 + 音频复用场景的死锁已修复（#79523）。若使用 `use_audio_in_video=True`，合入后请及时更新。
- Rust frontend gRPC 多模态能力差距在 #66093 跟踪；Mistral 渲染器支持已添加（#75673）。

**ROCm / AMD 用户：**
- RDNA4 GPU 上 W4A16 prefill 收益显著（3.6 倍），请验证 `--rdna-hybrid-w4a16-prefill-dequant` 配置。

**调度器 / OOM 问题：**
- 异步 KV 加载节流修复（#79344）应能缓解使用 offload 时本地请求被阻塞的问题，请在混有本地/远程 KV 的负载上测试。

---

*数据来源：vLLM GitHub（2027-01-02）。所有链接指向 `https://github.com/vllm-project/vllm`。

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

<think>The user wants me to translate the SGLang Digest from English to Simplified Chinese. I need to:
1. Translate all the text content to natural technical Chinese
2. Keep all Markdown structure intact (headings, tables, lists, etc.)
3. Keep URLs, code, numbers, issue references as-is
4. Keep project names, repository slugs, etc. in original form
5. Output ONLY the translation with no preamble or fences

Let me carefully translate each section while maintaining the technical accuracy and natural Chinese expression.

I'll go through section by section:

# SGLang Digest — 2027-01-02
→ SGLang 每日简报 — 2027-01-02

## 1. Today's Highlights
→ ## 1. 今日要闻

The SGLang community is advancing multi-layer cache hierarchies and Blackwell GPU support. The **Agentic Cache Scheduling** roadmap (#43098) reached 8 comments as contributors align on supernode-wide KV cache sharing across GPU (L1) and host (L2) tiers. On the hardware side, a new PR (#64007) delivers **3–4% throughput gains on SM120** (RTX PRO 6000 Blackwell) by reading BF16 KV in-place during QSA target verification. Meanwhile, the CI health tracker (#17050) reports 1 broken and 19 flaky tests in the past 24 hours.
→ SGLang 社区正在推进多层缓存架构和 Blackwell GPU 支持。**Agentic Cache Scheduling** 路线图 (#43098) 已获得 8 条评论，贡献者们正在就 GPU (L1) 和主机 (L2) 层之间的超节点级 KV 缓存共享方案达成共识。

在硬件方面，一个新的 PR (#64007) 通过在 QSA 目标验证期间原位读取 BF16 KV，为 SM120 (RTX PRO 6000 Blackwell) 带来了 **3–4% 的吞吐量提升**。与此同时，CI 健康状态追踪器 (#17050) 显示过去 24 小时内有 1 个测试失败、19 个测试不稳定。

---

## 2. Releases & Breaking Changes
→ ## 2. 版本发布与破坏性变更

Let me continue with the tables and other sections...

| Item | Description | Link |
|------|-------------|------|
| No new releases | No tagged releases in the last 24 h. | — |

**Migration Notes:** No breaking changes noted. Users of `--enable-deterministic-inference` with NGRAM speculative decoding should be aware of the non-determinism bug (#50395) until a fix lands.

**迁移注意事项：** 无破坏性变更。使用 `--enable-deterministic-inference` 配合 NGRAM 投机解码的用户请注意非确定性问题 (#50395)，待修复上线前请谨慎使用。

---

## 3. New Model & Hardware Support
→ ## 3. 新模型与硬件支持

Let me continue with the table...

| Category | Details | Link |
|----------|---------|------|
| **Model** | `Qwen3.8-Flash-Next` unified memory support for compressed QSA and MTP (including speculative decoding variants) | [#54731](https://github.com/sgl-project/sglang/pull/54731) |
| **Model** | `MAGI-2` block-sparse video attention (SSA2) to handle 226,800 video tokens at 1280×720/25 fps without dense self-attention | [#61263](https://github.com/sgl-project/sglang/pull/61263) |
| **Hardware** | **RTX PRO 6000 Blackwell (SM120)** — kernel optimization and serving configuration tracking; in-place BF16 KV read yields 3.08 % (concurrency 8) to 3.80 % (concurrency 16) throughput gain | [#64007](https://github.com/sgl-project/sglang/pull/64007), [#60660](https://github.com/sgl-project/sglang/issues/60660) |
| **Hardware** | **AMD gfx950** — DSA indexer fused into one AITER kernel for Mistral-Large-4 (already landed on gfx942) | [#64022](https://github.com/sgl-project/sglang/pull/64022) |
| **Hardware** | **Cambricon MLU** backend roadmap opened (early-stage support request) | [#45615](https://github.com/sgl-project/sglang/issues/45615) |
| **Quantization** | Engram E8M0 scale decoding in a single int32 buffer (avoids PyTorch float conversion overhead) | [#53702](https://github.com/sgl-project/sglang/pull/53702) |

**类别** | **详情** | **链接**
|----------|---------|------|
| **模型** | `Qwen3.8-Flash-Next` 统一内存支持，含压缩 QSA 和 MTP（包括投机解码变体） | [#54731](https://github.com/sgl-project/sglang/pull/54731) |
| **模型** | `MAGI-2` 分块稀疏视频注意力 (SSA2)，支持 1280×720/25 fps 下 226,800 个视频 token，无需密集自注意力 | [#61263](https://github.com/sgl-project/sglang/pull/61263) |
| **硬件** | **RTX PRO 6000 Blackwell (SM120)** — 内核优化与服务配置追踪；原位读取 BF16 KV 在并发 8 时提升 3.08%、并发 16 时提升 3.80% | [#64007](https://github.com/sgl-project/sglang/pull/64007), [#60660](https://github.com/sgl-project/sglang/issues/60660) |
| **硬件** | **AMD gfx950** — Mistral-Large-4 的 DSA 索引器融合为单个 AITER 内核（已在 gfx942 上线） | [#64022](https://github.com/sgl-project/sglang/pull/64022) |
| **硬件** | **Cambricon MLU** 后端路线图已开启（早期支持需求） | [#45615](https://github.com/sgl-project/sglang/issues/45615) |
| **量化** | Engram E8M0 尺度解码使用单一 int32 缓冲区（避免 PyTorch float 转换开销） | [#53702](https://github.com/sgl-project/sglang/pull/53702) |

---

## 4. Performance & Optimization
→ ## 4. 性能与优化

| PR | Area | Improvement | Link |
|----|------|-------------|------|
| #64007 | QSA BF16 KV in-place read on SM120 | **+3.08 %** @ concurrency 8, **+3.80 %** @ concurrency 16 | [PR](https://github.com/sgl-project/sglang/pull/64007) |
| #64022 | AMD Mistral-Large-4 DSA indexer on gfx950 | Single AITER kernel replaces many small launches (44 layers) | [PR](https://github.com/sgl-project/sglang/pull/64022) |
| #64024 | ReqToTokenPool batch row binding | Eliminates per-request `holds_kv` lookups; fast paths for empty/single/all-fresh/all-reuse batches | [PR](https://github.com/sgl-project/sglang/pull/64024) |
| #64023 | AsyncDynamicbatchTokenizer drain | Removes unnecessary `asyncio.wait_for` overhead on queued backlogs | [PR](https://github.com/sgl-project/sglang/pull/64023) |
| #61115 | dsv41 prefill_k_slots | Fused single chunked Triton kernel (no intermediate index vectors) | [PR](https://github.com/sgl-project/sglang/pull/61115) |
| #63871 | Diffusion MLP CuTe-DSL fusion | BF16+SwiGLU fusion extended to SM90/SM100/SM120 across FLUX.2/HiDream/MiniMax-H3 | [PR](https://github.com/sgl-project/sglang/pull/63871) |
| #53702 | Engram E8M0 scale decode | Single int32 buffer removes tensor shift and temp allocation | [PR](https://github.com/sgl-project/sglang/pull/53702) |
| #61659 | Diffusion FP8 GEMM backend selection on SM90 | Static, bias-free projections enter CUTLASS-backed tuning | [PR](https://github.com/sgl-project/sglang/pull/61659) |
| #62641 | Sampling renorm_triton boundary | Aligns `top_p`/`top_k ≤ 0` semantics with CUDA reference (#60041) | [PR](https://github.com/sgl-project/sglang/pull/62641) |

**PR** | **领域** | **改进** | **链接**
|----|------|-------------|------|
| #64007 | SM120 QSA BF16 KV 原位读取 | **+3.08%** @ 并发 8，**+3.80%** @ 并发 16 | [PR](https://github.com/sgl-project/sglang/pull/64007) |
| #64022 | AMD Mistral-Large-4 gfx950 DSA 索引器 | 单个 AITER 内核替换多个小 launch（44 层） | [PR](https://github.com/sgl-project/sglang/pull/64022) |
| #64024 | ReqToTokenPool 批量行绑定 | 消除逐请求 `holds_kv` 查询；空/单个/全新鲜/全复用批次均有快速路径 | [PR](https://github.com/sgl-project/sglang/pull/64024) |
| #64023 | AsyncDynamicbatchTokenizer 排空 | 移除排队积压时不必要的 `asyncio.wait_for` 开销 | [PR](https://github.com/sgl-project/sglang/pull/64023) |
| #61115 | dsv41 prefill_k_slots | 融合为单一分块 Triton 内核（无中间索引向量） | [PR](https://github.com/sgl-project/sglang/pull/61115) |
| #63871 | Diffusion MLP CuTe-DSL 融合 | BF16+SwiGLU 融合扩展至 SM90/SM100/SM120，覆盖 FLUX.2/HiDream/MiniMax-H3 | [PR](https://github.com/sgl-project/sglang/pull/63871) |
| #53702 | Engram E8M0 尺度解码 | 单一 int32 缓冲区移除 tensor 移位和临时分配 | [PR](https://github.com/sgl-project/sglang/pull/53702) |
| #61659 | SM90 Diffusion FP8 GEMM 后端选择 | 静态无偏置投影进入 CUTLASS 调优后端 | [PR](https://github.com/sgl-project/sglang/pull/61659) |
| #62641 | Sampling renorm_triton 边界 | 统一 `top_p`/`top_k ≤ 0` 语义与 CUDA 参考实现 (#60041) | [PR](https://github.com/sgl-project/sglang/pull/62641) |

---

## 5. Stability & Regressions
→ ## 5. 稳定性与回退问题

**High Severity**
→ **高严重性**

| # | Issue | Impact | Fix PR |
|---|-------|--------|--------|
| #63914 | `/pause_generation` in-place during prefill crashes pipeline-parallel (`--pp-size 2`) server with memory pool leak | Server exits after prefill finishes | — |
| #64012 | DeepSeek-V4.1 on Hygon HCU (`--enable-cp-cache-layer-split` in 1P1D) produces silent wrong output (repetition/drift); disabling the flag breaks PD handshake | Silent correctness corruption | — |

**#** | **问题** | **影响** | **修复 PR**
|---|-------|--------|--------|
| #63914 | Prefill 期间 in-place 执行 `/pause_generation` 导致流水线并行 (`--pp-size 2`) 服务器崩溃并引发内存池泄漏 | Prefill 完成后服务器退出 | — |
| #64012 | Hygon HCU 上 DeepSeek-V4.1（1P1D 模式下开启 `--enable-cp-cache-layer-split`）静默产生错误输出（重复/漂移）；关闭该参数则 PD 握手破裂 | 静默正确性损坏 | — |

**Medium Severity**
→ **中严重性**

| # | Issue | Impact | Fix PR |
|---|-------|--------|--------|
| #42548 | DeepSeek-V4 HiCache SWA host pool is sized from the small device pool, causing idle prefixes to miss the host tier prematurely | Suboptimal cache utilization | — |
| #50395 | NGRAM speculative decoding is non-deterministic even with `--enable-deterministic-inference` | Determinism guarantee broken | — |
| #64067 | `command-a-plus` fails without TRT-LLM MoE backend: "bias is required for non-softmax routing" | Model cannot start on non-TRT-LLM backends | — |
| #63815 | `Qwen2ForCausalLM.set_embed_and_head()` double-deletes tied embedding weight, crashes speculative decoding startup | Speculative decoding broken for Qwen2 variants | — |
| #64060 | `ShardedStateLoader` calls `process_weights_after_loading` before loading saved tensors, breaking NVFP4 MoE sharded state reload | Checkpoint reload fails for quantized MoE | — |
| #63904 | Shared-memory cleanup worker exits on feature demotion failure, abandoning queued removals | Memory leak / stale entries | — |
| #58647 | FA3 CUDA graph capture crashes at startup on `head_dim=64` models (e.g., EXAONE-4.0-1.2B) | Server fails to start on affected models | — |

**#** | **问题** | **影响** | **修复 PR**
|---|-------|--------|--------|
| #42548 | DeepSeek-V4 HiCache SWA 主机池大小由小型设备池决定，导致空闲前缀过早错过主机层 | 缓存利用率不理想 | — |
| #50395 | NGRAM 投机解码即使在 `--enable-deterministic-inference` 下仍非确定 | 确定性强保证失效 | — |
| #64067 | 缺少 TRT-LLM MoE 后端时 `command-a-plus` 启动失败："非 softmax 路由需要 bias" | 模型无法在非 TRT-LLM 后端上启动 | — |
| #63815 | `Qwen2ForCausalLM.set_embed_and_head()` 双重删除绑定的 embedding 权重，投机解码启动时崩溃 | Qwen2 变体投机解码不可用 | — |
| #64060 | `ShardedStateLoader` 在加载保存的 tensor 之前调用 `process_weights_after_loading`，破坏 NVFP4 MoE 分片状态重加载 | 量化 MoE 检查点重加载失败 | — |
| #63904 | 共享内存清理 worker 在特性降级失败时退出，抛弃排队中的移除任务 | 内存泄漏/陈旧条目 | — |
| #58647 | FA3 CUDA Graph 捕获在 `head_dim=64` 模型（如 EXAONE-4.0-1.2B）启动时崩溃 | 受影响模型服务器启动失败 | — |

**Low Severity / CI**
→ **低严重性 / CI**

| # | Issue | Impact |
|---|-------|--------|
| #17050 | CI tracker: **1 broken, 19 flaky** tests on `main` (auto-updated 2027-01-02 02:36 UTC) | Ongoing test instability |
| #45847 | AMD PR test failure tracker | AMD CI regression |
| #55394 | No pip-installable SGLang on RDNA iGPU (gfx1151/Strix Halo) — CUDA torch pin + CDNA-only srt_hip extras | Installation gap for a specific AMD platform |

**#** | **问题** | **影响**
|---|-------|--------|
| #17050 | CI 追踪：**1 个测试失败、19 个测试不稳定**，位于 `main` 分支（自动更新于 2027-01-02 02:36 UTC） | 持续测试不稳定 |
| #45847 | AMD PR 测试失败追踪器 | AMD CI 回归 |
| #55394 | RDNA iGPU (gfx1151/Strix Halo) 无法通过 pip 安装 SGLang — CUDA torch 锁定 + 仅 CDNA 的 srt_hip extras | 特定 AMD 平台安装缺口 |

**Closed (Resolved)**
→ **已关闭（已解决）**

| # | Resolution |
|---|------------|
| #47420 | Benchmark `--dataset-name random` no longer silently downloads ShareGPT on offline networks |
| #47868 | SMG PowerOfTwoPolicy now correctly tracks in-flight requests in regular HTTP routing |
| #47932 | `expert_distribution_recorder` fixed for `flashinfer_trtllm` (BYPASSED TopK now records correctly) |
| #63752 | Ling-3.3-flash-mxfp4 preset now requires `--ep-size 4 --moe-runner-backend flashinfer_mxfp4` |
| #42488 | HiCache eviction continues after a failed file unlink (previously one undeletable page blocked all later evictions) |
| #55804 | Speculative decoding raises a clear error when `topk`/`draft_tokens` are set without `--speculative-num-steps` |

**#** | **解决方案**
|---|------------|
| #47420 | 离线网络环境下 benchmark `--dataset-name random` 不再静默下载 ShareGPT |
| #47868 | SMG PowerOfTwoPolicy 现能正确追踪普通 HTTP 路由中的在飞请求 |
| #47932 | `flashinfer_trtllm` 的 `expert_distribution_recorder` 已修复（BYPASSED TopK 现能正确记录） |
| #63752 | Ling-3.3-flash-mxfp4 预设现需 `--ep-size 4 --moe-runner-backend flashinfer_mxfp4` |
| #42488 | HiCache 驱逐在文件 unlink 失败后继续执行（此前单个不可删除页面会阻塞所有后续驱逐） |
| #55804 | 投机解码在设置了 `topk`/`draft_tokens` 但未设置 `--speculative-num-steps` 时会给出明确错误提示 |

---

## 6. What This Means for Application Developers
→ ## 6. 对应用开发者的启示

1. **Blackwell (SM120) deployments** — If you are running on RTX PRO 6000 Blackwell, the in-place BF16 KV read landed in #64007 gives a free ~3–4 % throughput boost. Monitor the full SM120 optimization roadmap at [#60660](https://github.com/sgl-project/sglang/issues/60660) for upcoming kernel settings.

1. **Blackwell (SM120) 部署** — 若您在 RTX PRO 6000 Blackwell 上运行，#64007 中的 BF16 KV 原位读取已上线，可免费获得约 3–4% 的吞吐量提升。请关注 [#60660](https://github.com/sgl-project/sglang/issues/60660) 中的完整 SM120 优化路线图，以了解后续内核配置。

2. **Agentic / multi-engine serving** — The Agentic Cache Scheduling roadmap (#43098) is moving toward **supernode-wide KV cache sharing** between GPU (L1) and host (L2) tiers. Early adopters should track the implementation in #54368 to understand configuration requirements and memory fraction implications.

2. **Agentic / 多引擎服务** — Agentic Cache Scheduling 路线图 (#43098) 正在推进 **超节点级 KV 缓存共享**，跨越 GPU (L1) 和主机 (L2) 层。早期采用者应关注 #54368 中的实现进展，以了解配置要求和内存占比的影响。

3. **Speculative decoding users** — Two regressions affect speculative paths: Qwen2 embedding weight double-delete (#63815) and NGRAM non-determinism (#50395). If you rely on deterministic inference, avoid NGRAM until a fix ships. If you use Qwen2 with speculative decoding, check the linked issue before upgrading.

3. **投机解码用户** — 两条回退问题影响投机路径：Qwen2 embedding 权重双重删除 (#63815) 和 NGRAM 非确定性 (#50395)。若您依赖确定性推理，请在修复上线前避免使用 NGRAM。若您将 Qwen2 与投机解码配合使用，请在升级前查阅相关 issue。

4. **Pipeline-parallel deployments** — Avoid issuing `/pause_generation` with `mode: "in_place"` during active prefill when running with `--pp-size > 1` (#63914). A fix is not yet merged.

4. **流水线并行部署** — 在活跃 prefill 期间，避免在 `--pp-size > 1` 的配置下使用 `mode: "in_place"` 执行 `/pause_generation` (#63914)。修复尚未合入。

5. **DeepSeek-V4 with HiCache** — The SWA host pool sizing bug (#42548) means idle prefixes exhaust the host tier earlier than expected. Monitor your L3 hit rates; a fix for pool sizing is pending.

5. **DeepSeek-V4 配合 HiCache** — SWA 主机池 sizing bug (#42548) 导致空闲前缀比预期更早耗尽主机层。请监控您的 L3 命中率；池大小修复待上线。

6. **CI / contributor note** — The project has 19 flaky tests and 1 broken test on `main`. If you are submitting PRs, expect occasional red runs and watch the tracker (#17050) for re-stablization status.

6. **CI / 贡献者提示** — 项目在 `main` 分支上有 19 个不稳定测试和 1 个失败测试。如果您正在提交 PR，请做好偶发红色构建的心理准备，并关注追踪器 (#17050) 的稳定化进展。

---

That's the complete translation. Let me output it now.
</think>


# SGLang 每日简报 — 2027-01-02

## 1. 今日要闻

SGLang 社区正在推进多层缓存架构和 Blackwell GPU 支持。**Agentic Cache Scheduling** 路线图 (#43098) 已获得 8 条评论，贡献者们正在就 GPU (L1) 和主机 (L2) 层之间的超节点级 KV 缓存共享方案达成共识。硬件方面，一个新的 PR (#64007) 通过在 QSA 目标验证期间原位读取 BF16 KV，为 SM120 (RTX PRO 6000 Blackwell) 带来了 **3–4% 的吞吐量提升**。与此同时，CI 健康状态追踪器 (#17050) 显示过去 24 小时内有 1 个测试失败、19 个测试不稳定。

---

## 2. 版本发布与破坏性变更

| 项目 | 描述 | 链接 |
|------|-------------|------|
| 无新版本 | 过去 24 小时无标签版本发布。 | — |

**迁移注意事项：** 无破坏性变更。使用 `--enable-deterministic-inference` 配合 NGRAM 投机解码的用户请注意非确定性 bug (#50395)，待修复上线前请谨慎使用。

---

## 3. 新模型与硬件支持

| 类别 | 详情 | 链接 |
|----------|---------|------|
| **模型** | `Qwen3.8-Flash-Next` 统一内存支持，含压缩 QSA 和 MTP（包括投机解码变体） | [#54731](https://github.com/sgl-project/sglang/pull/54731) |
| **模型** | `MAGI-2` 分块稀疏视频注意力 (SSA2)，支持 1280×720/25 fps 下 226,800 个视频 token，无需密集自注意力 | [#61263](https://github.com/sgl-project/sglang/pull/61263) |
| **硬件** | **RTX PRO 6000 Blackwell (SM120)** — 内核优化与服务配置追踪；原位读取 BF16 KV 在并发 8 时提升 3.08%、并发 16 时提升 3.80% | [#64007](https://github.com/sgl-project/sglang/pull/64007), [#60660](https://github.com/sgl-project/sglang/issues/60660) |
| **硬件** | **AMD gfx950** — Mistral-Large-4 的 DSA 索引器融合为单个 AITER 内核（已在 gfx942 上线） | [#64022](https://github.com/sgl-project/sglang/pull/64022) |
| **硬件** | **Cambricon MLU** 后端路线图已开启（早期支持需求） | [#45615](https://github.com/sgl-project/sglang/issues/45615) |
| **量化** | Engram E8M0 尺度解码使用单一 int32 缓冲区（避免 PyTorch float 转换开销） | [#53702](https://github.com/sgl-project/sglang/pull/53702) |

---

## 4. 性能与优化

| PR | 领域 | 改进 | 链接 |
|----|------|-------------|------|
| #64007 | SM120 QSA BF16 KV 原位读取 | **+3.08%** @ 并发 8，**+3.80%** @ 并发 16 | [PR](https://github.com/sgl-project/sglang/pull/64007) |
| #64022 | AMD Mistral-Large-4 gfx950 DSA 索引器 | 单个 AITER 内核替换多个小 launch（44 层） | [PR](https://github.com/sgl-project/sglang/pull/64022) |
| #64024 | ReqToTokenPool 批量行绑定 | 消除逐请求 `holds_kv` 查询；空/单个/全新鲜/全复用批次均有快速路径 | [PR](https://github.com/sgl-project/sglang/pull/64024) |
| #64023 | AsyncDynamicbatchTokenizer 排空 | 移除排队积压时不必要的 `asyncio.wait_for` 开销 | [PR](https://github.com/sgl-project/sglang/pull/64023) |
| #61115 | dsv41 prefill_k_slots | 融合为单一分块 Triton 内核（无中间索引向量） | [PR](https://github.com/sgl-project/sglang/pull/61115) |
| #63871 | Diffusion MLP CuTe-DSL 融合 | BF16+SwiGLU 融合扩展至 SM90/SM100/SM120，覆盖 FLUX.2/HiDream/MiniMax-H3 | [PR](https://github.com/sgl-project/sglang/pull/63871) |
| #53702 | Engram E8M0 尺度解码 | 单一 int32 缓冲区移除 tensor 移位和临时分配 | [PR](https://github.com/sgl-project/sglang/pull/53702) |
| #61659 | SM90 Diffusion FP8 GEMM 后端选择 | 静态无偏置投影进入 CUTLASS 调优后端 | [PR](https://github.com/sgl-project/sglang/pull/61659) |
| #62641 | Sampling renorm_triton 边界 | 统一 `top_p`/`top_k ≤ 0` 语义与 CUDA 参考实现 (#60041) | [PR](https://github.com/sgl-project/sglang/pull/62641) |

---

## 5. 稳定性与回退问题

**高严重性**

| # | 问题 | 影响 | 修复 PR |
|---|-------|--------|--------|
| #63914 | Prefill 期间 in-place 执行 `/pause_generation` 导致流水线并行 (`--pp-size 2`) 服务器崩溃并引发内存池泄漏 | Prefill 完成后服务器退出 | — |
| #64012 | Hygon HCU 上 DeepSeek-V4.1（1P1D 模式下开启 `--enable-cp-cache-layer-split`）静默产生错误输出（重复/漂移）；关闭该参数则 PD 握手破裂 | 静默正确性损坏 | — |

**中严重性**

| # | 问题 | 影响 | 修复 PR |
|---|-------|--------|--------|
| #42548 | DeepSeek-V4 HiCache SWA 主机池大小由小型设备池决定，导致空闲前缀过早错过主机层 | 缓存利用率不理想 | — |
| #50395 | NGRAM 投机解码即使在 `--enable-deterministic-inference` 下仍非确定 | 确定性强保证失效 | — |
| #64067 | 缺少 TRT-LLM MoE 后端时 `command-a-plus` 启动失败："非 softmax 路由需要 bias" | 模型无法在非 TRT-LLM 后端上启动 | — |
| #63815 | `Qwen2ForCausalLM.set_embed_and_head()` 双重删除绑定的 embedding 权重，投机解码启动时崩溃 | Qwen2 变体投机解码不可用 | — |
| #64060 | `ShardedStateLoader` 在加载保存的 tensor 之前调用 `process_weights_after_loading`，破坏 NVFP4 MoE 分片状态重加载 | 量化 MoE 检查点重加载失败 | — |
| #63904 | 共享内存清理 worker 在特性降级失败时退出，抛弃排队中的移除任务 | 内存泄漏/陈旧条目 | — |
| #58647 | FA3 CUDA Graph 捕获在 `head_dim=64` 模型（如 EXAONE-4.0-1.2B）启动时崩溃 | 受影响模型服务器启动失败 | — |

**低严重性 / CI**

| # | 问题 | 影响 |
|---|-------|--------|
| #17050 | CI 追踪：**1 个测试失败、19 个测试不稳定**，位于 `main` 分支（自动更新于 2027-01-02 02:36 UTC） | 持续测试不稳定 |
| #45847 | AMD PR 测试失败追踪器 | AMD CI 回归 |
| #55394 | RDNA iGPU (gfx1151/Strix Halo) 无法通过 pip 安装 SGLang — CUDA torch 锁定 + 仅 CDNA 的 srt_hip extras | 特定 AMD 平台安装缺口 |

**已关闭（已解决）**

| # | 解决方案 |
|---|------------|
| #47420 | 离线网络环境下 benchmark `--dataset-name random` 不再静默下载 ShareGPT |
| #47868 | SMG PowerOfTwoPolicy 现能正确追踪普通 HTTP 路由中的在飞请求 |
| #47932 | `flashinfer_trtllm` 的 `expert_distribution_recorder` 已修复（BYPASSED TopK 现能正确记录） |
| #63752 | Ling-3.3-flash-mxfp4 预设现需 `--ep-size 4 --moe-runner-backend flashinfer_mxfp4` |
| #42488 | HiCache 驱逐在文件 unlink 失败后继续执行（此前单个不可删除页面会阻塞所有后续驱逐） |
| #55804 | 投机解码在设置了 `topk`/`draft_tokens` 但未设置 `--speculative-num-steps` 时会给出明确错误提示 |

---

## 6. 对应用开发者的启示

1. **Blackwell (SM120) 部署** — 若您在 RTX PRO 6000 Blackwell 上运行，#64007 中的 BF16 KV 原位读取已上线，可免费获得约 3–4% 的吞吐量提升。请关注 [#60660](https://github.com/sgl-project/sglang/issues/60660) 中的完整 SM120 优化路线图，以了解后续内核配置。

2. **Agentic / 多引擎服务** — Agentic Cache Scheduling 路线图 (#43098) 正在推进 **超节点级 KV 缓存共享**，跨越 GPU (L1) 和主机 (L2) 层。早期采用者应关注 #54368 中的实现进展，以了解配置要求和内存占比的影响。

3. **投机解码用户** — 两条回退问题影响投机路径：Qwen2 embedding 权重双重删除 (#63815) 和 NGRAM 非确定性 (#50395)。若您依赖确定性推理，请在修复上线前避免使用 NGRAM。若您将 Qwen2 与投机解码配合使用，请在升级前查阅相关 issue。

4. **流水线并行部署** — 在活跃 prefill 期间，避免在 `--pp-size > 1` 的配置下使用 `mode: "in_place"` 执行 `/pause_generation` (#63914)。修复尚未合入。

5. **DeepSeek-V4 配合 HiCache** — SWA 主机池 sizing bug (#42548) 导致空闲前缀比预期更早耗尽主机层。请监控您的 L3 命中率；池大小修复待上线。

6. **CI / 贡献者提示** — 项目在 `main` 分支上有 19 个不稳定测试和 1 个失败测试。如果您正在提交 PR，请做好偶发红色构建的心理准备，并关注追踪器 (#17050) 的稳定化进展。

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

<think>The user wants me to translate an English technical report about llama.cpp into Simplified Chinese. I need to:

1. Translate all the text content while keeping technical terms, code references, URLs, etc. as-is
2. Use natural technical Chinese appropriate for a Chinese developer newsletter
3. Preserve the exact Markdown structure
4. Output only the translation, no preamble or explanation

Let me carefully translate this piece by piece:

Title: "llama.cpp Digest — 2027-01-02" → "llama.cpp 速报 — 2027-01-02"

Let me go through section by section:

**Today's Highlights** → **今日要闻**

**The past 24 hours brought significant backend optimizations across CUDA and Vulkan, with notable work on MXFP4 quantization vectorization and a critical GELU accuracy fix. Jinja templating received several refinements for correct UTF-8 handling, and OpenCL continues to see Adreno-specific performance work.**

过去 24 小时中，CUDA 和 Vulkan 后端均有大量优化，包括 MXFP4 量化向量化工作以及一项关键的 GELU 精度修复。Jinja 模板引擎也针对 UTF-8 正确处理进行了多项改进，OpenCL 方面则继续推进针对 Adreno 的性能优化工作。

**Releases & Breaking Changes** → **版本更新与破坏性变更**

The table content needs careful translation with technical accuracy. Let me work through the commit descriptions:

| Commit | Change | Impact |
|--------|--------|--------|
| [b13895](https://github.com/ggml-org/llama.cpp/commit/b13895) | `chat`: pass `add_generation_prompt` to Jinja when `false` | Template authors can now explicitly control prompt injection behavior |


| [b13893](https://github.com/ggml-org/llama.cpp/commit/b13893) | `jinja`: unify string `default` filter with `default_value` | kwargs and undefined fallbacks now work consistently on strings |
| [b13888](https://github.com/ggml-org/llama.cpp/commit/b13888) | `jinja`: count characters instead of bytes in `length`, `index`, `slice`, loops | Fixes multibyte character handling; aligns with Python/Jinja2 behavior |
| [b13884](https://github.com/ggml-org/llama.cpp/commit/b13884) | `vulkan`: remove hand-written rms_norm fusions | Codegen now handles all fusion cases; shader variants and pipeline configurations consolidated |

The next table shows version updates without semantic bumps. Build attestations are available on the official site for integrity verification.

New model and hardware support is being added across multiple backends. CogVLM conversion is being fixed due to missing KV head metadata after a recent refactor. Gemma4 and Inkling2 are getting support for the prism.hadamard v1 online input rotation through the load_hparams_hadamard parameter. CUDA MoE is getting fused top-k kernel support for models with 40 experts.

For CUDA on Pascal architecture (sm_61), an int8 K.Q kernel for flash attention tile is being added where FP32 FMAs are replaced with int8×int8 DP4A operations. Older CUDA versions (pre-SM80) are getting a fix for __bfloat1622float2 undefined behavior on the GTX 1650/TU117, which is being replaced with an architecture-independent __bfloat162float() function. Non-contiguous I64 copies are also being supported in CUDA.

On the performance and optimization front, MXFP4 MMQ vectorization is being improved by enabling warp writes for the full block_fp4_mmq structure with 128-bit loads and 32-bit packed stores. Other optimizations span CUDA, Vulkan, OpenCL for Adreno, Metal/WebGPU, and general improvements like fixing the GELU accuracy issue using the 1+erf cancellation approach for better precision in negative regions.

For x values below -5.54, the code switches to `erfcf(-x)` instead of the standard `1.0f+erff(x)` formulation, which allows representing values down to -38.6 rather than just -5.54. Inkling 2's flash attention optimization uploads only cell and token positions as F32 data, letting the kernel compute clamped distances per key on-the-fly and avoiding dense I32 matrix allocations.

There are several open issues of varying severity. A high-priority CUDA flash attention regression causes output to shrink during long context processing with large batches. A medium-priority Vulkan regression on the RX 580 stems from increased memory usage causing command submission failures. Intel Arc combined with llama-server prevents D3cold suspend, keeping idle power around 46W. Level Zero encounters OOM errors on certain devices, while a PEG/streaming tool_call parser bug truncates string arguments at context lengths above 100k. An undecodable image bug permanently breaks sessions with opaque failures, though Jinja template error test parity has been resolved.

Several fixes landed this cycle: Metal and WebGPU view offsets plus BF16 accumulation resolved 11 test failures on M4 Pro. OpenCL's q4_0 strided MUL_MAT wrong results issue is patched. The `__bfloat1622float2` undefined behavior on pre-SM80 hardware is fixed.

For application developers, Jinja templates now handle multibyte characters correctly with character-based semantics matching Python/Jinja2 behavior—byte-oriented code will need adjustment. Pascal (sm_61) users should rebuild with the latest version to get significantly faster flash attention, though long-context tasks may still encounter accuracy issues documented in the tracking issue. GTX 16xx and MX450/MX550 owners can expect roughly 3× prefill speedup improvements. -03-22 (last commit): 1
- 2025-03-22 (last commit): 1

总计：12 commits，2025-03-22

---

**llama.cpp 速报 — 2027-01-02**

## 今日要闻

过去 24 小时中，CUDA 和 Vulkan 后端均进行了大量优化，包括 MXFP4 量化向量化工作以及一项关键的 GELU 精度修复。Jinja 模板引擎也针对 UTF-8 正确处理进行了多项改进，OpenCL 方面则继续推进针对 Adreno 的性能优化工作。

## 版本更新与破坏性变更

过去 24 小时共提交 12 个 commit，版本号保持不变。构建完整性证明见 ggml.org/llama.cpp/attestations。

| Commit | 变更 | 影响 |
|--------|------|------|
| [b13895](https://github.com/ggml-org/llama.cpp/commit/b13895) | `chat`: 当 `add_generation_prompt` 为 `false` 时向 Jinja 传递该参数 | 模板作者现在可以显式控制是否注入提示词 |
| [b13893](https://github.com/ggml-org/llama.cpp/commit/b13893) | `jinja`: 统一字符串 `default` 过滤器与 `default_value` | kwargs 和 undefined 回退值在字符串上现在行为一致 |
| [b13888](https://github.com/ggml-org/llama.cpp/commit/b13888) | `jinja`: 在 `length`、`index`、`slice`、循环中按字符而非字节计数 | 修复多字节字符处理；与 Python/Jinja2 行为对齐 |
| [b13884](https://github.com/ggml-org/llama.cpp/commit/b13884) | `vulkan`: 移除手写的 rms_norm 融合 | 代码生成现在覆盖所有 RMS_NORM 融合场景；相关着色器变体和管线已移除 |

此时间窗口内无语义版本更新。构建完整性证明见 `ggml.org/llama.cpp/attestations`。

## 新模型与硬件支持

| PR | 描述 |
|----|------|
| [#36549](https://github.com/ggml-org/llama.cpp/pull/36549) | **CogVLM**: 修复 #22597 重构后因缺少 `num_key_value_heads` 键导致的转换失败 |
| [#36538](https://github.com/ggml-org/llama.cpp/pull/36538) | **Gemma4 / Inkling2 Loop**: 通过 `load_hparams_hadamard` 启用 prism.hadamard v1 在线输入旋转 |
| [#35734](https://github.com/ggml-org/llama.cpp/pull/35734) | **CUDA MoE**: 为 40 专家模型启用融合 top-k 内核（原上限为 22） |
| [#34201](https://github.com/ggml-org/llama.cpp/pull/34201) | **CUDA Pascal (sm_61)**: 添加 flash-attention 分块的 int8 K.Q 内核；将 FP32 FMA 替换为 int8×int8 DP4A |
| [#36222](https://github.com/ggml-org/llama.cpp/pull/36222) | **CUDA SM80 以下**: 修复 GTX 1650 / TU117 上 `__bfloat1622float2` 未定义问题 — 替换为与架构无关的 `__bfloat162float()` |
| [#35454](https://github.com/ggml-org/llama.cpp/pull/35454) | **CUDA**: 在 `ggml_cuda_cpy` 中支持非连续 I64 复制（修复 #34680） |

## 性能与优化

### CUDA

| PR | 优化项 | 详情 |
|----|--------|------|
| [#36546](https://github.com/ggml-org/llama.cpp/pull/36546) | MXFP4 MMQ 向量化 | 每 warp 写入完整 `block_fp4_mmq`（256 值），使用 128 位加载 + 32 位打包存储；每 64 值 18 次 warp shuffle |
| [#36172](https://github.com/ggml-org/llama.cpp/commit/b13894) | MXFP4 MMVQ/MMQ | MXFP4 采用对齐 32 位加载 — 提升张量核 GPU 上的吞吐量 |
| [#36253](https://github.com/ggml-org/llama.cpp/commit/b13887) | `get_rows` | 当行数 ≤32 时每线程处理一个值；适用于 HIP 和 CUDA |
| [#36297](https://github.com/ggml-org/llama.cpp/commit/b13886) | Q4_K / Q5_K MoE MMQ | 针对混合专家模型中专家层的新内核 |
| [#36369](https://github.com/ggml-org/llama.cpp/commit/b13882) | Q8_1 分块缩放 | 用 FP32（而非 F16）乘以缩放系数，无 MMA；避免 K-量化中 F16 下溢 |
| [#36184](https://github.com/ggml-org/llama.cpp/issues/36184) | sm_75 检测 | 自动检测 GTX 16xx / MX450 / MX550（无张量核）→ 使用 DP4A MMQ 内核；用户报告 **约 3 倍预填充加速** |

### Vulkan

| PR | 优化项 | 详情 |
|----|--------|------|
| [#36411](https://github.com/ggml-org/llama.cpp/commit/b13883) | Intel matmul split-k | 在 Intel GPU 上扩展 split-k 使用；提升大矩阵吞吐量 |

### OpenCL（Adreno）

| PR | 优化项 | 详情 |
|----|--------|------|
| [#36537](https://github.com/ggml-org/llama.cpp/pull/36537) | q8_0 GEMM 分块 | 在 Adreno 840（>3072 行）和 X2（>4096 行）上分块大权重行调度以保持峰值吞吐量 |
| [#36531](https://github.com/ggml-org/llama.cpp/pull/36531) | q4_0 MUL_MAT 跨步 src1 | 修复 src1 非连续时结果错误（由 `test_mul_mat_strided_b` 发现） |
| [#36527](https://github.com/ggml-org/llama.cpp/pull/36527) | 内核中的 32 位除法 | 除法前将 `get_global_id()`/`get_group_id()` 转换为 `int`；消除 Adreno 740 上模拟的 64 位运算 |
| [#36356](https://github.com/ggml-org/llama.cpp/pull/36356) | `cl_khr_3d_image_writes` pragma | 在较旧的 Adreno 650 编译器（E031.37）上启用 `flash_attn_repack.cl` |
| [#35913](https://github.com/ggml-org/llama.cpp/pull/35913) | 每内核程序拆分 | 完成 Adreno 642L 的拆分；解决含 subgroup 运算的编译器失败 |
| [#35589](https://github.com/ggml-org/llama.cpp/pull/35589) | Adreno 850 上的 IQ MoE | Coopmat 预填充 GEMM + 优化的 iq1_m / iq2 MUL_MAT_ID GEMV |

### Metal / WebGPU

| PR | 优化项 | 详情 |
|----|--------|------|
| [#36359](https://github.com/ggml-org/llama.cpp/pull/36359) | Metal BF16 注意力 | 选择向量加载还是 MMA 加载前检查 F16 行对齐；用 FP32 累加 |
| [#36359](https://github.com/ggml-org/llama.cpp/pull/36359) | WebGPU 视图偏移 | 使用 vec4 加载前验证两个输入 |

### 其他

| PR | 优化项 | 详情 |
|----|--------|------|
| [#35117](https://github.com/ggml-org/llama.cpp/pull/35117) | **GELU 精度修复** | 修复 1+erf 抵消：对于 x < -5.54，使用 `erfcf(-x)` 而非 `1.0f+erff(x)`；真值现在可表示到 -38.6 而非 -5.54 |
| [#36551](https://github.com/ggml-org/llama.cpp/pull/36551) | Inkling 2 flash attention | 仅将 cell/token 位置以 F32 上传；内核对每个 key 求取钳位距离 — 消除密集 I32 [n_kv, n_tokens] 矩阵分配 |

## 稳定性与回归

| Issue | 严重性 | 状态 | 修复 PR |
|-------|--------|------|---------|
| [#35562](https://github.com/ggml-org/llama.cpp/issues/35562) CUDA flash attention 长上下文 + 大 ubatch 时输出收缩（半精度累加器） | **高** | 开放 | — |
| [#34033](https://github.com/ggml-org/llama.cpp/issues/34033) RX 580 Vulkan 回归：内存增加导致命令提交失败 | **中** | 开放 | — |
| [#36453](https://github.com/ggml-org/llama.cpp/issues/36453) llama-server 导致 Intel Arc 无法进入 D3cold 挂起（空闲约 46 W） | **中** | 开放 | — |
| [#36434](https://github.com/ggml-org/llama.cpp/issues/36434) level_zero 在设备上 OOM：`UR_RESULT_ERROR_OUT_OF_DEVICE_MEMORY` | **中** | 开放 | — |
| [#36491](https://github.com/ggml-org/llama.cpp/issues/36491) PEG/流式 tool_call 解析器在上下文 ~100k+ 时截断字符串参数的首字符 | **中** | 开放 | — |
| [#36458](https://github.com/ggml-org/llama.cpp/issues/36458) 不可解码的图片永久终止会话（不透明失败） | **中** | 开放 | — |
| [#36439](https://github.com/ggml-org/llama.cpp/pull/36439) | Jinja 模板错误测试与 Python 对齐 | 已合并 | — |
| [#36184](https://github.com/ggml-org/llama.cpp/issues/36184) | 无张量核的 sm_75 使用了错误的 MMQ 内核（慢约 3 倍） | 开放 | 待合并 |

**本窗口内已修复：**
- [#36359](https://github.com/ggml-org/llama.cpp/pull/36359) Metal/WebGPU 视图偏移 + BF16 累加（M4 Pro 上 11 个测试失败）
- [#36531](https://github.com/ggml-org/llama.cpp/pull/36531) OpenCL q4_0 跨步 MUL_MAT 结果错误
- [#36222](https://github.com/ggml-org/llama.cpp/pull/36222) SM80 以下 `__bfloat1622float2` 未定义

## 对应用开发者的意义

1. **Jinja 模板作者**：如果对非 ASCII 文本使用 `default` 过滤器或字符串切片，请仔细测试 — 字符级语义现在与 Python/Jinja2 对齐，对于字节导向的代码这是行为变更。

2. **Pascal (sm_61) 用户**：重新编译到最新版本后 flash attention 将显著加快（约达 int8 加速比）。如果长上下文任务遇到精度问题，请查阅 [#35562](https://github.com/ggml-org/llama.cpp/issues/35562) 中的临时解决方案。

3. **GTX 16xx / MX450 / MX550 用户**：sm_75 自动检测改进（[#36184](https://github.com/ggml-org/llama.cpp/issues/36184)）正在等待合并，但预计将通过选择 DP4A 而非 MMA 内核实现约 3 倍预填充加速。

4. **Intel Arc + Vulkan**：电源管理回归问题已开启；如果空闲功耗至关重要，请关注当前临时解决方案（监控 [#36453](https://github.com/ggml-org/llama.cpp/issues/36453)）。

5. **移动端 Adreno（Android/WebGL）**：OpenCL 中的分块和除法优化应能提升最新骁龙硬件上大模型的持续吞吐量。

6. **CogVLM 用户**：如果在近期 master 上遇到转换错误，[#36549](https://github.com/ggml-org/llama.cpp/pull/36549) 解决了缺失的 KV 头元数据问题。

7. **MoE 模型运维者**：40 专家融合 top-k CUDA 内核（[#35734](https://github.com/ggml-org/llama.cpp/pull/35734)）现已支持 DeepSeek-V3 等大规模专家数架构的充分利用。

---
*数据来源：github.com/ggml-org/llama.cpp | 2027-01-02*</think>



</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

<think>The user wants me to translate an English technical report into Simplified Chinese. The report is about Ollama project daily digest. I need to follow the rules:
- Output ONLY the translation, no preamble
- Preserve Markdown structure exactly
- Keep URLs, code, numbers, dates verbatim
- Keep project names, slugs, usernames, version tags, file paths, API/config identifiers in original form
- Use natural technical Chinese, not literal word-for-word

Let me translate this carefully, maintaining the structure and making it read naturally in Chinese technical prose.

Key things to translate:
- Headings
- Table content
- Lists
- Blockquotes (none here)
- Bold/italic (keep bold text bold)
- Emoji indicators

Things to keep as-is:
- URLs
- Issue/PR numbers
- Version numbers
- File paths
- Code spans
- Technical identifiers

Let me go through section by section:

# Ollama Digest — 2027-01-02
→ # Ollama 每日简报 — 2027-01-02

## Today's Highlights
→ ## 今日要闻

The Ollama project saw heavy activity across inference robustness, CLI ergonomics, and ecosystem tooling. The standout change is a **llama.cpp bump to b13895** (from b13665) which delivers improved prompt caching across batch sizes and faster CUDA prompt processing — a meaningful throughput win for production deployments. In parallel, a memory leak on Apple Silicon (#20153) and a heap growth bug under short text-only requests remain open, while two CLI parsing bugs (--keepalive plain numbers, parseSourceSuffix cloud stripping) landed as fix PRs today.
→ Ollama 项目今日在推理稳定性、CLI 交互体验和生态工具方面均十分活跃。最值得关注的变化是 **llama.cpp 升级至 b13895**（从 b13665 起），该版本改进了批处理场景下的提示词缓存机制，并加速了 CUDA 提示词摄入——对生产部署而言是显著的吞吐量提升。与此同时，Apple Silicon 上的内存泄漏（#20153）和短文本请求下的堆内存增长问题仍未解决，而两个 CLI 解析 bug（--keepalive 纯数字参数、parseSourceSuffix 云端后缀处理）已作为修复 PR 提交。


## Releases & Breaking Changes
→ ## 版本发布与破坏性变更

| Item | Details | Link |
|------|---------|------|
| No official release | No tagged releases in the last 24 h | — |
| **llama.cpp bump → b13895** | Reuses computation graphs across batches → better prompt caching; faster CUDA prompt ingest. Also includes MSVC string delimiter cleanup in LICENSES.txt. | [#21242](https://github.com/ollama/ollama/pull/21242) · [#21243](https://github.com/ollama/ollama/pull/21243) |
| **CLI: --keepalive accepts plain seconds** | `ollama run <model> --keepalive -1` and `--keepalive 3600` now work (previously required unit suffix). Aligns CLI with `OLLAMA_KEEP_ALIVE` env var. | [#21224](https://github.com/ollama/ollama/pull/21224) (fixes [#21223](https://github.com/ollama/ollama/issues/21223)) |
| **CLI: TUI no longer stalls on startup** | Bubble Tea v1 was querying terminal background color on every invocation, causing 5-second stalls in terminals that don't respond. | [#21238](https://github.com/ollama/ollama/pull/21238) (fixes [#15597](https://github.com/ollama/ollama/issues/15597)) |
| **modelref: preserve bare `-cloud` suffix** | `gpt-oss:20b-cloud` normalizes correctly; bare `modelname:-cloud` no longer strips to trailing colon. | [#21241](https://github.com/ollama/ollama/pull/21241) (fixes [#21239](https://github.com/ollama/ollama/issues/21239)) |

The CLI now handles `--keepalive` parameters more flexibly, accepting plain numeric values without requiring explicit time unit suffixes. The TUI startup performance issue has been resolved by removing the unnecessary terminal background color query that was causing delays in unresponsive terminals. Model references with `-cloud` suffixes are now preserved correctly during normalization.

Community integrations continue expanding across platforms: a Linux desktop app with system tray support is in development, Quock provides a privacy-focused Ollama client for iOS/iPad/Mac, and Caspian offers a desktop and CLI solution with persistent project memory across model switches.

No changes to officially supported model architectures, quantization formats, or GPU backends in this cycle. The **#21222** performance improvement refactors `specialTokens.overlapsContent` using a prefix trie and `bytes.IndexByte` instead of O(n·m) string operations, achieving 16×–179× speedup with no heap allocations. This optimization targets a hot path in `llamaServerRunner.segmentedPrompt`, reducing CPU overhead for extended conversations. The **#21242** update to llama.cpp b13895 enables computation graph reuse across varying batch sizes and accelerates CUDA prompt ingestion, improving prompt-cache hit rates in multi-user and streaming scenarios.

A critical memory leak on Apple Silicon causes unbounded heap growth with mmproj models during short text-only `/api/chat` requests, forcing users to restart the server as a workaround. Windows NVIDIA 1080Ti systems experience crashes during GPU detection on startup, while AMD RX 6800 XT users encounter similar access violation issues.

Model downloads from hf.co repositories with mmproj files fail after GGUF blobs complete downloading due to missing Location headers. Anthropic compatibility layer incorrectly reorders system messages within the messages array, breaking prefix cache for Claude Code tool workflows. Truncated tool calls hitting max_tokens boundaries return HTTP 500 errors instead of proper finish_reason responses.

Several other issues affect model management and request handling: PruneSplitModelDirs runs despite OLLAMA_NOPRUNE being set, thinking blocks hitting num_ctx boundaries silently abort, and certain CLI parameters like --keepalive and parseSourceSuffix had bugs that have now been fixed. For teams deploying Ollama, the llama.cpp b13895 upgrade is the most impactful change, particularly for multi-user scenarios on NVIDIA GPUs where the graph-reuse improvement should significantly boost throughput. Apple Silicon deployments using mmproj models face production risks from unbounded heap growth during long-running server instances, making periodic restarts or observability monitoring essential until a fix arrives. Claude Code users relying on Anthropic compatibility should monitor prefix-cache behavior given the system message hoisting issue. Networks with post-quantum TLS restrictions may experience `ollama pull` timeouts that the retry logic in #20978 should eventually resolve once merged. CLI scripts no longer need workarounds for `--keepalive` after the parameter handling fix in #21224. Linux packaging efforts are bringing desktop app and tray icon parity with other platforms through #20442, introducing new `.deb`/tarball entry points with auto-update capabilities.
</think>


# Ollama 每日简报 — 2027-01-02

## 今日要闻

Ollama 项目今日在推理稳定性、CLI 交互体验和生态工具方面均十分活跃。最值得关注的变化是 **llama.cpp 升级至 b13895**（从 b13665 起），该版本改进了批处理场景下的提示词缓存机制，并加速了 CUDA 提示词摄入——对生产部署而言是显著的吞吐量提升。与此同时，Apple Silicon 上的内存泄漏（#20153）和短文本请求下的堆内存增长问题仍未解决，而两个 CLI 解析 bug（--keepalive 纯数字参数、parseSourceSuffix 云端后缀处理）已作为修复 PR 提交。

---

## 版本发布与破坏性变更

| 项目 | 详情 | 链接 |
|------|---------|------|
| 无官方版本发布 | 过去 24 小时无 tag 版本 | — |
| **llama.cpp 升级至 b13895** | 跨批次复用计算图 → 提示词缓存效果更好；CUDA 提示词摄入更快。同步清理了 LICENSES.txt 中的 MSVC 字符串分隔符。 | [#21242](https://github.com/ollama/ollama/pull/21242) · [#21243](https://github.com/ollama/ollama/pull/21243) |
| **CLI：--keepalive 现在接受纯秒数** | `ollama run <model> --keepalive -1` 和 `--keepalive 3600` 现已可用（此前必须带时间单位后缀）。CLI 用法与 `OLLAMA_KEEP_ALIVE` 环境变量对齐。 | [#21224](https://github.com/ollama/ollama/pull/21224)（修复 [#21223](https://github.com/ollama/ollama/issues/21223)） |
| **CLI：TUI 启动不再卡顿** | Bubble Tea v1 每次调用都查询终端背景色，导致在不响应此查询的终端上出现 5 秒卡顿。 | [#21238](https://github.com/ollama/ollama/pull/21238)（修复 [#15597](https://github.com/ollama/ollama/issues/15597)） |
| **modelref：保留裸 `-cloud` 后缀** | `gpt-oss:20b-cloud` 现在可以正确标准化；裸的 `modelname:-cloud` 不再被错误截断为末尾冒号。 | [#21241](https://github.com/ollama/ollama/pull/21241)（修复 [#21239](https://github.com/ollama/ollama/issues/21239)） |

---

## 新增模型与硬件支持

| 领域 | 详情 | 链接 |
|------|---------|------|
| **社区桌面应用：Linux** | `app/cmd/app` 现已支持 Linux（GTK/WebKitGTK），包含系统托盘图标、`ollama tray` 及 `.deb`/tarball 打包。 | [#20442](https://github.com/ollama/ollama/pull/20442) |
| **社区应用：Quock（iOS/iPad/Mac）** | 注重隐私的开源 Ollama 客户端；小模型在本地离线运行，大模型路由至 Ollama Cloud。 | [#21240](https://github.com/ollama/ollama/pull/21240) |
| **社区应用：Caspian** | 桌面应用 + CLI（Apache-2.0），具备跨模型切换保持的项目记忆功能。 | [#21233](https://github.com/ollama/ollama/pull/21233) |
| **可观测性：tokencity** | MIT 许可的代理工具，将每个 token 的内存带宽、KV 缓存和 GPU 活动在 Apple Silicon 上可视化为一座 3D 城市。 | [#21232](https://github.com/ollama/ollama/pull/21232) |

*本轮无官方支持的模型架构、量化格式或 GPU 后端变更。*

---

## 性能与优化

| PR / Issue | 变更 | 影响 |
|------------|--------|------|
| **#21222** *（待处理，性能）* | `specialTokens.overlapsContent` 从 O(n·m) 字符串拼接重构为 **前缀 trie + `bytes.IndexByte`**。基准测试显示 **16×–179× 加速**，零堆分配。 | `llamaServerRunner.segmentedPrompt` 调用链上的热路径；降低长对话场景下的 CPU 开销。 |
| **#21242** *（已合并）* | llama.cpp 从 b13665 升级至 **b13895**。计算图可在批次大小变化时复用；CUDA 提示词摄入更快。 | 多用户/流式场景下更好的提示词缓存命中率；NVIDIA 后端吞吐量提升。 |
| **#20978** *（待处理）* | 当包含后量子密钥共享（`X25519MLKEM768` 等）的 ClientHello 因静默超时失败时，服务端重试使用经典（非 PQ）曲线重新握手。 | 解决在丢弃 PQ 握手 ClientHello 的网络环境下 `ollama pull` 出现的 `net/http: TLS handshake timeout` 问题——影响受限网络环境下的拉取操作。 |
| **#20153** *（待处理，bug）* | Apple Silicon 上，短纯文本 `/api/chat` 请求配合 mmproj 模型时，Runner 堆内存无界增长。两次请求之间内存未释放。 | macOS 用户运行多轮对话时的高危内存泄漏；临时方案：重启服务。 |

---

## 稳定性与回归问题

| 严重性 | Issue | 描述 | 链接 |
|----------|-------|-------------|------|
| 🔴 **严重** | `#20153` | Apple Silicon 上 mmproj 模型在短文本 `/api/chat` 请求下 Runner 堆内存无界增长 → 系统 swap。 | [Issue](https://github.com/ollama/ollama/issues/20153) |
| 🔴 **严重** | `#16957` | NVIDIA 1080Ti：Windows 11、CUDA 12.4 环境下 `ollama.exe` 在 GPU 发现/启动期间崩溃，报 `0xc0000005`（访问冲突）。14 条评论，尚未解决。 | [Issue](https://github.com/ollama/ollama/issues/16957) |
| 🟠 **高** | `#18557` | AMD RX 6800 XT（Vulkan）：加载任意模型均报 `0xc0000005` 崩溃。CPU 推理正常。疑似与 `#18494` 相关。 | [Issue](https://github.com/ollama/ollama/issues/18557) |
| 🟠 **高** | `#20912` | `hf.co` 模型（含 mmproj 的仓库）在 GGUF blob 下载完成后拉取中止，报 `http: no Location header in response`。 | [Issue](https://github.com/ollama/ollama/issues/20912) |
| 🟡 **中** | `#18431` | Anthropic 兼容端点将 `messages` 数组内的 `system` 角色消息提升到顶部系统块 → 破坏 Claude Code 工作流的前缀缓存。 | [Issue](https://github.com/ollama/ollama/issues/18431) |
| 🟡 **中** | `#21122` | 截断的工具调用（max_tokens 在参数中途触发）返回 HTTP 500 而非 `finish_reason: "length"`。 | [Issue](https://github.com/ollama/ollama/issues/21122) |
| 🟡 **中** | `#21197` | 即使设置了 `OLLAMA_NOPRUNE`，启动时仍会调用 `PruneSplitModelDirs()` —— 违反了共享模型目录的预期行为。 | [Issue](https://github.com/ollama/ollama/issues/21197) |
| 🟡 **中** | `#21003` | 当 thinking 触及 `num_ctx` 边界时，`ollama run` 静默中止且无任何输出。 | [Issue](https://github.com/ollama/ollama/issues/21003) |
| 🟢 **低** | `#21223` | `--keepalive` 拒绝纯数字（已由 [#21224](https://github.com/ollama/ollama/pull/21224) 修复）。 | [Issue](https://github.com/ollama/ollama/issues/21223) |
| 🟢 **低** | `#21239** | `parseSourceSuffix` 错误处理裸 `-cloud` 后缀（已由 [#21241](https://github.com/ollama/ollama/pull/21241) 修复）。 | [Issue](https://github.com/ollama/ollama/issues/21239) |

---

## 对应用开发者的意义

1. **升级以获取提示词缓存和 CUDA 收益。** llama.cpp b13895 升级是对吞吐量影响最大的单项变更。如果你在 NVIDIA GPU 上运行多用户或高并发工作负载，重新跑一下吞吐量基准测试——图复用改进在提示词密集场景（RAG、少样本、长系统提示词）应该肉眼可见。

2. **Apple Silicon 用户使用 mmproj 模型时需监控内存。** 短聊天请求下无界堆增长是生产环境的风险。在修复上线前，考虑定期重启服务，或通过 `tokencity` 可观测代理监控 `process.memory`。

3. **Claude Code / Anthropic 兼容用户注意前缀缓存行为。** 位于 `messages` 数组内的 system 消息正在被提升，这将破坏 Claude Code 工具结果追踪模式的前缀缓存预期。请关注 [#18431](https://github.com/ollama/ollama/issues/18431) 的进展。

4. **TLS/企业防火墙用户注意拉取失败。** 特定网络上的 PQ TLS 握手回归问题现已被 [#20978](https://github.com/ollama/ollama/pull/20978) 中的重试逻辑解决。如果 `ollama pull` 在受限网络超时，该 PR 合并后将解除阻塞。

5. **CLI 脚本用户：`--keepalive` 现已支持纯秒数。** 如果你的部署脚本有针对此前 `time.ParseDuration` 要求的变通方案，[#21224](https://github.com/ollama/ollama/pull/21224) 合并后不再需要。

6. **Linux 桌面集成即将落地。** Linux GTK 应用和系统托盘图标（[#20442](https://github.com/ollama/ollama/pull/20442)）将带来与 macOS/Windows 对齐的体验。如果你为 Linux 发行版打包 Ollama，预计将新增 `.deb`/tarball 入口点并支持自动更新。

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. Let me carefully translate this, maintaining all the Markdown structure, tables, links, and technical accuracy while using natural Chinese technical language.

Let me go through it section by section:

1. Title and date
2. Today's Highlights - key observations paragraph
3. Releases & Breaking Changes table
4. New Model & Hardware Support table
5. Performance & Optimization table
6. Stability & Regressions table
7. What This Means for Application Developers (numbered list)

I need to:
- Preserve all links and references
- Keep technical terms like PR numbers, version numbers, API names
- Use natural Chinese technical register
- Keep table structure with proper formatting
- Maintain bold, italic formatting
- Keep URLs and IDs intact

Let me translate this carefully.
</think>


# LiteLLM 每日简报 — 2027-01-02

## 今日要点

LiteLLM 项目正在推进分布式请求协调方面的重大基础设施工作：三个新 PR 引入了基于 Redis 的动态通道（dynamic lanes）机制，支持跨别名加权共享聊天并发数以及可选的副本隔离（replica fencing），这将显著改善多工作进程部署场景。与此同时，一个 **P0 级回归问题**（#62985）出现在 Chat-to-Responses 桥接层，导致系统消息和开发者消息的角色编码错误，使用 Responses API 的 OpenAI ChatGPT 计划用户将遭遇请求失败——这需要运维团队立即关注。性能方面，面向 CPU 热路径的可选 Nytro 加速（余弦相似度、延迟百分位数计算、音频重采样）提案已经提出。

---

## 发布与破坏性变更

| 项目 | 描述 | 链接 |
|------|------|------|
| v1.108.1（热修复） | LTS 分支 lts/1.108.x 合并了 21 个主线修复以及 2 个前置依赖，包括 prompt cache 最小值取整、只读副本连接参数修复和热修复基础设施更新 | [#50136](https://github.com/BerriAI/litellm/pull/50136) |
| 无新发布 | 过去 24 小时内无稳定版本发布 | — |

---

## 新模型与硬件支持

| 供应商 / 模型 | 变更内容 | 链接 |
|----------------|----------|------|
| Butler | 新增作为 decisions 和 rerank 的提供商（集成 Cicero 决策模型） | [#50338](https://github.com/BerriAI/litellm/pull/50338) |
| API Route | 通过 OpenAI 兼容工作流注册新提供商 | [#40024](https://github.com/BerriAI/litellm/pull/40024) |
| Cisco AI Defense | 脱敏处理对齐；guardrail 现在会将掩码文本回写到聊天请求中 | [#60151](https://github.com/BerriAI/litellm/pull/60151) |
| Bedrock `responses/*` 模型 | 修复 Chat-to-Responses 桥接层中 Converse 格式 `tool_choice` 的映射问题 | [#62881](https://github.com/BerriAI/litellm/issues/62881) |
| Vertex AI `batchEmbedContents` | 按回复块逐个校验（拒绝格式错误的批次，保留成功批次的计费记录） | [#63045](https://github.com/BerriAI/litellm/pull/63045) |

---

## 性能与优化

| 领域 | 详情 | 链接 |
|------|------|------|
| CPU 热路径加速 | 为 Intel Xeon Gold 6448H 上的余弦相似度、最近秩延迟百分位数和 Gnani PCM16 音频重采样提供可选的 Nytro 加速；通过 `LITELLM_DISABLE_NYTRO=1` 禁用时零导入开销 | [#62902](https://github.com/BerriAI/litellm/issues/62902) |
| 流式上游连接清理 | 当 SSE keepalive 打开的流被客户端断开抛弃时，代理现在会取消进行中的上游调用 | [#58363](https://github.com/BerriAI/litellm/pull/58363) |
| Prompt cache 最小值取整 | Gemini 价格更新将 cache minimum 写成了浮点数（4096.0）；代码现在返回整数以避免测试崩溃 | [#63044](https://github.com/BerriAI/litellm/pull/63044) |
| OpenTelemetry 跨度处理 | 不再触碰已关闭的服务端跨度，消除每个被拒绝请求约 7 条"跨度已结束"的冗余警告 | [#55850](https://github.com/BerriAI/litellm/pull/55850) |
| 动态通道协调 | 基于 Redis 跨工作进程共享聊天别名的限流；加权通道准入 | [#63048](https://github.com/BerriAI/litellm/pull/63048), [#63047](https://github.com/BerriAI/litellm/pull/63047) |
| 副本隔离 | 在准入或续期动态通道任务前，可选要求副本确认和 Redis 写入许可 | [#63030](https://github.com/BerriAI/litellm/pull/63049) |

---

## 稳定性与回归问题

| 严重级别 | 问题 | 描述 | 状态 | 链接 |
|----------|-------|-------------|--------|------|
| **P0 — 回归** | Chat-to-Responses 角色编码错误 | 系统消息和开发者消息以 `role: "system"` 的 input item 形式发送，而非 `instructions`；ChatGPT 计划路由返回 400 拒绝 | 待处理 | [#62985](https://github.com/BerriAI/litellm/issues/62985) |
| **P2** | 基于延迟的路由饥饿问题 | 短调用方超时（通过 header 或 body 设置）会给最快部署添加数千秒的延迟惩罚，使其失去路由调度资格 | 待处理 | [#63009](https://github.com/BerriAI/litellm/issues/63009) |
| **P2** | Messages-to-Chat `strict: true` 直通 | 桥接层对 OpenAI 会忽略（或拒绝）自由形式对象/映射的 JSON schema 仍发送 `strict: true` | 待处理 | [#62539](https://github.com/BerriAI/litellm/issues/62539) |
| **P2** | 流式 usage chunk 字段丢失 | 流最后一块 usage 中提供商特定的顶层字段未转发给客户端 | 待处理 | [#46613](https://github.com/BerriAI/litellm/issues/46613) |
| **P2** | `target_storage` 文件 ID 不匹配 | 上传到托管存储的文件从未以 LiteLLM 引用的 ID 到达提供商，导致 `async_pre_call_hook` 无法注入内联字节流 | 待处理 | [#59785](https://github.com/BerriAI/litellm/issues/59785) |
| **P2** | 认证注册表锁死锁风险 | 认证注册表加载时的模块级 `asyncio.Lock` 无超时机制；若扫描期间数据库截止期到期，等待将无上限 | 待处理 | [#62877](https://github.com/BerriAI/litellm/issues/62877) |
| **P2 — 已修复** | 流式 content_filter 绕过 | 返回空 HTTP 200 且 `finish_reason: content_filter` 会绕过 `content_policy_fallbacks` | 已关闭 | [#62878](https://github.com/BerriAI/litellm/issues/62878) |
| **P2 — 已修复** | 同步流式 MidStreamFallbackError | 上游在 `finish_reason` 后关闭连接但不终止分块响应体；已在获取完整响应的调用方上引发 `MidStreamFallbackError` | 已关闭 | [#62887](https://github.com/BerriAI/litellm/issues/62887) |
| **P3** | LLM-as-judge 无限递归 | guardrails 列表为空时触发无限递归；judge 现已跳过自身调用 | 待处理（修复见 [#55662](https://github.com/BerriAI/litellm/pull/55662)） | [#55662](https://github.com/BerriAI/litellm/pull/55662) |

---

## 对应用开发者的实际影响

1. **Responses API 用户——立即行动。** 如果你正通过 Responses 桥接层将 Chat Completions 路由至 OpenAI 的 ChatGPT 计划端点，错误的角色编码将导致请求失败。请密切关注 #62985，或考虑在补丁发布前回退至前置版本。LTS 分支 lts/1.108.x 的热修复可能已覆盖此问题。

2. **多工作进程部署应评估新的通道原语。** 基于 Redis 的动态通道（#63048、#63047）和可选的副本隔离（#63049）支持跨进程的一致并发共享和写入租约安全——这对于依赖聊天别名的高吞吐量代理集群尤为重要。

3. **基于延迟的路由存在超时敏感性缺陷。** 使用 `latency-based-routing` 且客户端超时较短时，会观察到路由坍缩至单一部署。在 #63009 修复前，建议回退至加权轮询或简单的基于负载的路由策略。

4. **工具调用的 token 计数可能被低估。** 若你依赖 `token_counter` 进行预算或可观测性，且你的函数 schema 中 `enum` 类型未显式指定 `type`，则 token 计数会偏低（修复已于 #62929 关闭）。

5. **图像批处理支持已在路线图上。** #60583 提议将 LiteLLM 执行的批处理任务扩展至 `/v1/images/edits` 和 `/v1/images/generations`，从而在相同 API 接口下统一多模态批处理工作流。

6. **使用 Lakera v2 的 Guardrail 运营者可获得更细粒度的控制。** #62876 提议支持按工具结果配置扫描规则，以及 Lakera 出错时的 fail-open 行为。

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

<think>The user wants me to translate this technical digest about Unsloth from English to Simplified Chinese. I need to:

1. Translate all the English text to natural Simplified Chinese
2. Preserve the exact Markdown structure (headings, tables, lists, blockquotes, etc.)
3. Keep technical terms, URLs, issue numbers, code identifiers, version numbers, file paths as-is
4. Use natural technical Chinese register - not word-for-word

Let me translate section by section:

**Title**: Unsloth Digest — 2027-01-02 → Unsloth 速报 — 2027年1月2日

**Section 1: Today's Highlights**
- Unsloth closed multiple high-impact regressions affecting inference stability and training correctness → Unsloth 修复了多个严重影响推理稳定性和训练正确性的回归问题
- a critical GRPO bug causing answers to originate from the LoRA adapter instead of the base model when using `fast_inference=True` requires retraining → 一个严重的 GRPO bug（在使用 `fast_inference=True` 时，生成的回答实际来自 LoRA 适配器而非基础模型）需要重新训练
- and a MiniMax-H3 video download race condition on Windows that silently discarded completed generations was resolved → 修复了 Windows 上 MiniMax-H3 视频下载的竞态条件，该问题会导致已完成的生成任务被静默丢弃
- On the performance side → 在性能方面
- Qwen4-35B now achieves 65K token context on 8 GB NVIDIA cards at the same throughput → Qwen4-35B 现已在 8 GB NVIDIA 显卡上实现 65K token 上下文，且吞吐量保持不变
- and context parallelism training for Gemma 3/2 is now functional on flex-attention-capable GPUs → Gemma 3/2 的上下文并行训练现已可在支持 flex attention 的 GPU 上正常运行


- No new releases published in the last 24 hours → 过去 24 小时内无新版本发布

**⚠️ Breaking / Action Required:**
- **GRPO `fast_inference` correctness regression** — PR [#29653](https://github.com/unslothai/unsloth/pull/29653): Anyone who ran GRPO with `fast_inference = True` and a custom `rollout_func` (or TRL's `OpenEnv` helper) on releases 2025.12.2 or newer must retrain. Every answer in those runs came from the LoRA adapter, not the base model. The fix is landed and verified.

使用 releases 2025.12.2 或更新版本且启用了 `fast_inference = True` 和自定义 `rollout_func`（或 TRL 的 `OpenEnv` 辅助函数）的用户必须重新训练。所有生成的回答都来自 LoRA 适配器而非基础模型，修复已合并并验证。

**Config Validation Improvement:**
- PR [#29651](https://github.com/unslothai/unsloth/pull/29651): Duplicate keys in YAML/JSON training configs are now reported before validation discards earlier values. Merge inheritance and explicit overrides continue to work correctly.

PR [#29651](https://github.com/unslothai/unsloth/pull/29651): YAML/JSON 训练配置文件中的重复键现在会在验证丢弃先前值之前报告。合并继承和显式覆盖继续正常工作。

**Table section**: I'll translate the table with model support details including context expansion for Qwen4 on 8GB RTX cards, MiniMax-H3 file naming flexibility, merged safetensors support, INT8 attention for AMD cards, context parallelism for Gemma models, and Vulkan GPU probing. The table includes Category, Details, and PR/Issue columns with links to relevant pull requests and issues. Qwen4-35B 在 8GB RTX 30/40/50 显卡上现在支持 65,536 tokens 的上下文长度（之前限制为 32,768），无论是原生 Linux 还是 Windows 环境都保持读写速度不变。MiniMax-H3 GGUF 文件的命名规范得到改进，现在能正确识别非标准格式的文件名（如 `MiniMax-H3-FL2VA-Q4_K_M.gguf` 或 `minimax-h3-ref2va-...`），适用于 Video 和 Chat 页面。

合并 safetensors 文件中带有 `model.diffusion_model.` 前缀的层名称现在能被正确加载。AMD RX 7900 和 RX 9000 显卡在 Windows 上也能使用 Studio 的 INT8 attention 内核进行图像模型加速，这项功能之前仅在 Linux 上可用。Gemma 3 和 Gemma 2 在支持 flex attention 的 GPU 上通过 `UNSLOTH_PARALLEL="cp=2"` 实现了 Ulysses 上下文并行训练。Studio Images 现在能正确保存和调用 Vulkan 设置来探测 llama.cpp 的 Vulkan GPU。

性能方面，Linux 上 16GB RTX 40 显卡使用改进的 llama.cpp 后 Qwen4 写入速度提升了 1.04 倍，即使是 63K token 的超长提示也能避免之前的 0.84 倍性能下降。gpt-oss 20B 模型现在能在两块 T4 显卡上训练而不会 OOM，小型 Gemma 模型的训练速度也提升了 10%。

使用 `device_map="balanced"` 或 `"auto"` 跨多 GPU 分割模型时，在 PyTorch 2.7–2.13 上只需编译一次。16GB 显卡会将未使用的聊天内存借给模型使用，而带时间标记的显卡会逐字节保留其特定的启动配置。

针对 8GB 显卡提出了一个功能提案，通过保持 SDXL U-Net 常驻内存并选择性地启用 int8 U-Net 来优化显存使用，预计可节省约 2.7GB VRAM 并获得 1.55 倍的速度提升。

严重问题包括 GRPO 的 `fast_inference=True` 模式下答案实际来自 LoRA 而非基础模型，需要重新训练；以及 2025-12-30 更新后在 RTX 3060 上出现的严重速度回归问题。

此外还有多个中等严重度的问题：MiniMax-H3 GGUF 视频下载在生成完成时因连接被强制关闭而失败；Windows 11 台式机上的显存占用过高且无法处理中大型上下文；自动上下文拒绝功能与其他模型冲突导致卸载问题；Qwen4-35B 在双 NVIDIA CUDA 13.3 环境下的解码速度缓慢；以及 Studio 0.1.941 对超大模型强制使用 mmap 导致 Windows iGPU 上的解码性能从约 22 tok/s 骤降至约 3 tok/s。Tesla V100S 上的 Inkling-2-Mini GGUF 输出也出现 NaN 值。这些问题目前正在调查或已修复中。

对于应用开发者来说，需要立即重新训练使用 `fast_inference=True` 的 GRPO 模型，MiniMax-H3 视频生成在 Windows 上现已可用，Qwen4-35B 在受限 GPU 上现在支持 65K 上下文，多 GPU 训练更加稳定可靠，配置验证也更加严格，但 RTX 3060 和 Windows iGPU 上的回归问题仍需持续关注。

现在准备整理最终版本，确保使用正确的简体中文并维持原始 Markdown 格式不变。
</think>


# Unsloth 速报 — 2027年1月2日

---

## 1. 今日要点

Unsloth 修复了多个严重影响推理稳定性和训练正确性的回归问题：使用 `fast_inference=True` 时 GRPO 存在一个严重 bug，生成的回答实际来自 LoRA 适配器而非基础模型，需要重新训练；Windows 上 MiniMax-H3 视频下载存在竞态条件，会导致已完成的生成任务被静默丢弃，现已修复。性能方面，Qwen4-35B 现已在 8 GB NVIDIA 显卡上实现 65K token 上下文，吞吐量保持不变；Gemma 3/2 的上下文并行训练现已可在支持 flex attention 的 GPU 上正常运行。

---

## 2. 版本更新与破坏性变更

过去 24 小时内无新版本发布。

**⚠️ 破坏性变更 / 需立即处理：**
- **GRPO `fast_inference` 正确性回归** — PR [#29653](https://github.com/unslothai/unsloth/pull/29653)：凡在 2025.12.2 及更新版本中使用 `fast_inference = True` 且配合自定义 `rollout_func`（或 TRL 的 `OpenEnv` 辅助函数）运行过 GRPO 的用户，必须重新训练。在这些运行中，所有回答均来自 LoRA 适配器而非基础模型。修复已合并并验证通过。

**配置校验改进：**
- PR [#29651](https://github.com/unslothai/unsloth/pull/29651)：YAML/JSON 训练配置文件中的重复键现在会在校验丢弃先前值之前报告。合并继承和显式覆盖机制继续正常工作。

---

## 3. 新增模型与硬件支持

| 类别 | 详情 | PR / Issue |
|---|---|---|
| **Qwen4 上下文扩展** | Qwen4-35B-A3B 在 8 GB RTX 30/40/50 显卡上现已支持 65,536 tokens 上下文（原为 32,768），原生 Linux 和 Windows 平台读写速度均不变。 | [#29622](https://github.com/unslothai/unsloth/pull/29622) |
| **MiniMax-H3 GGUF 文件名灵活性** | 非标准命名的文件（如 `MiniMax-H3-FL2VA-Q4_K_M.gguf`、`minimax-h3-ref2va-...`）现已在 Video 和 Chat 页面正确识别。 | [#29638](https://github.com/unslothai/unsloth/pull/29638)、[#29654](https://github.com/unslothai/unsloth/pull/29654) |
| **MiniMax-H3 merged safetensors** | 层名带有 `model.diffusion_model.` 前缀的文件现已正确加载。 | [#29643](https://github.com/unslothai/unsloth/pull/29643) |
| **AMD 显卡 INT8 attention（Windows）** | RX 7900 和 RX 9000 显卡在 Windows 上现已试用 Studio 的 INT8 attention 内核（此前仅支持 Linux）。 | [#29641](https://github.com/unslothai/unsloth/pull/29641) |
| **Gemma 3/2 上下文并行** | Ulysses 上下文并行（`UNSLOTH_PARALLEL="cp=2"`）现已在 flex attention GPU 上支持 Gemma 3 和 Gemma 2 的训练。 | [#29648](https://github.com/unslothai/unsloth/pull/29648) |
| **Vulkan GPU 探测** | Studio Images 现已正确遵守已保存的 Vulkan 设置并正确探测 llama.cpp Vulkan GPU（修复了 VM virtio-gpu 场景）。 | [#29321](https://github.com/unslothai/unsloth/pull/29321) |

---

## 4. 性能与优化

| 工作项 | 指标 / 详情 | PR |
|---|---|---|
| **Qwen4 写入速度**（Linux，16 GB RTX 40） | 使用新版 llama.cpp 写入速度提升 1.04 倍，后续调整进一步避免了超长（63K token）提示下 0.84× 的速度下降。 | [#29645](https://github.com/unslothai/unsloth/pull/29645) |
| **T4 上 `UNSLOTH_PARALLEL=auto`** | gpt-oss 20B 现可在两块 T4 上训练而不再 OOM；小规模 Gemma 模型加速最高达 10%。 | [#29637](https://github.com/unslothai/unsloth/pull/29637) |
| **多 GPU PyTorch compile** | 使用 `device_map="balanced"` 或 `"auto"` 跨 GPU 分割的模型在 PyTorch 2.7–2.13 上仅编译一次（此前每个 hook 均独立编译）。 | [#29596](https://github.com/unslothai/unsloth/pull/29596) |
| **NemoChonk 内存借出** | 16 GB 显卡将未使用的 chat memory 借给模型使用；带时间标记的显卡逐字节保留其特定的启动配置。 | [#29646](https://github.com/unslothai/unsloth/pull/29646) |
| **SDXL U-Net 常驻**（功能请求） | 提议在 8 GB 显卡上保持 SDXL U-Net 常驻，配合可选的 int8 U-Net，可节省约 2.7 GB VRAM 并获得约 1.55× 加速。 | [#19499](https://github.com/unslothai/unsloth/issues/19499) |

---

## 5. 稳定性与回归问题

| 严重程度 | 描述 | 状态 | 链接 |
|---|---|---|---|
| **🔴 严重 — 训练** | GRPO `fast_inference=True` 回答来自 LoRA 而非基础模型。所有受影响运行必须重新训练。 | 修复已合并 | [#29653](https://github.com/unslothai/unsloth/pull/29653) |
| **🔴 高 — 推理** | RTX 3060 在 2025-12-30 更新后出现严重速度回归（Qwen4-35B 解码性能大幅下降）。 | 调查中 | [#28774](https://github.com/unslothai/unsloth/issues/28774) |
| **🔴 高 — 推理** | MiniMax-H3 GGUF 视频下载每次生成完成后均因 `WinError 10054` 失败（sd-server 强制关闭连接）。 | 修复已合并 | [#29619](https://github.com/unslothai/unsloth/issues/29619)、[#29649](https://github.com/unslothai/unsloth/pull/29649) |
| **🟡 中 — 推理** | 回归：Studio 0.1.941 对 Windows iGPU 上超大模型强制使用 `mmap`，导致解码从约 22 tok/s 降至约 3 tok/s；显式 `--load-mode none` 被覆盖。 | 调查中 | [#25647](https://github.com/unslothai/unsloth/issues/25647) |
| **🟡 中 — 内存** | Windows 11 台式机整体内存占用更高，中/大上下文加载失败（v0.1.943-beta）。 | 调查中 | [#28094](https://github.com/unslothai/unsloth/issues/28094) |
| **🟡 中 — 推理** | 自动上下文拒绝功能在"保持多个模型加载：始终"模式下与其他模型一同被卸载而非卸载当前模型。 | 调查中 | [#22358](https://github.com/unslothai/unsloth/issues/22358) |
| **🟡 中 — 推理** | Qwen4-35B 在双 NVIDIA CUDA 13.3 环境下解码速度缓慢（b13171 llama.cpp fork）。 | 调查中 | [#23585](https://github.com/unslothai/unsloth/issues/23585) |
| **🟢 低 — 正确性** | Inkling-2-Mini GGUF 在 Tesla V100S（sm_70）上输出 NaN；CPU 推理正常。 | 调查中 | [#19013](https://github.com/unslothai/unsloth/issues/19013) |

---

## 6. 对应用开发者的影响

1. **立即重新训练 GRPO 模型。** 如果你在 2025 年 12 月之后使用 `fast_inference=True` 进行了微调，生成的行为输出不可靠。请拉取最新代码并重新训练；修复已在当前主分支中。

2. **MiniMax-H3 视频生成现已可在 Windows 上正常使用。** 修复了生成完成后因竞态条件导致视频静默丢失的问题。轮询视频结果的客户端应在所有部署更新前优雅处理瞬态连接关闭。

3. **Qwen4-35B 在受限显卡上现支持 65K 上下文。** 如果你在 8 GB 消费级显卡上提供 Qwen4-35B 服务，现在可以开放 65K 上下文窗口而无需牺牲吞吐量。请审查你的上下文大小限制和 KV cache 分配。

4. **多 GPU 训练更加稳健。** `UNSLOTH_PARALLEL=auto` 现已支持 T4 和此前会 OOM 或回退到次优策略的模型（gpt-oss 20B、Gemma 系列）。如果你在小 GPU 集群上运行分布式训练，请检查你的并行化设置。

5. **配置校验更加严格。** YAML 训练配置文件中的重复键现在会产生明确的错误提示，而非静默丢弃前面的值。升级前请审查现有配置文件。

6. **关注 RTX 3060 和 Windows iGPU 的回归问题。** 如果你在较旧的 NVIDIA 或集成显卡上有 Windows 部署，请在任何更新后密切监控吞吐量；mmap 强制覆盖和速度回归问题尚未解决。

</details>

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*
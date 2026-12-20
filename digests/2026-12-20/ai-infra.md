# AI 基础设施日报 2026-12-20

> 生成时间: 2026-12-20 01:22 UTC | 覆盖项目: 6 个

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## 横向对比

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to:
1. Translate the content while preserving all markdown structure
2. Keep technical terms, project names, URLs, version numbers, PR/issue references as-is
3. Use natural technical Chinese suitable for a developer newsletter
4. Output ONLY the translation, no preamble or explanation
5. No markdown fences around the whole output

Let me carefully translate this report section by section, maintaining the exact structure.
</think>


# AI 基础设施生态系统 —— 跨项目对比报告

## 2026-12-20

---

## 1. 生态系统总览

当前的 AI 推理基础设施格局正经历快速成熟与多元化。高层推理引擎 vLLM 与 SGLang 在 KV 卸载、投机解码、MoE 调度等优化方向上日趋收敛，同时保持着各自鲜明的架构理念：vLLM 的 Python/Rust 混合前端侧重于广泛的硬件支持和可调试性，而 SGLang 则更深入地掌控调度层控制和 Ulysses/TensorParallel 流水线化。往下一层，llama.cpp 继续扮演可移植参考实现的角色，如今已具备高级量化格式和多后端 Vulkan/ROCm/Metal/CUDA 对等支持。Ollama 和 Unsloth 则各据一隅：Ollama 是面向开发者的本地运行时，强项在于消费级 GPU 覆盖；Unsloth 则是针对 Apple Silicon 和新兴 AMD 硬件优化的微调与轻量推理技术栈。LiteLLM 镇守网关层，提供跨数十家服务商的协议转换和成本管理。今日的共同主线是**硬件多元化加速**——AMD CDNA3/RDNA4、Intel XPU/Arc、Blackwell SM100、Qualcomm Adreno 的支持正在同步扩展，驱动力来自 GPU 供应约束和对异构集群日益增长的需求。

---

## 2. 活跃度对比

| 项目 | 活跃 Issue（24h） | 活跃 PR（24h） | 发布版本（24h） | 备注 |
|--------|:-------------------:|:----------------:|:----------------:|---------|
| **vLLM** | ~63 个 Issue | ~10 个 PR 在审/已合并 | 无 | KV 卸载和 Rust 前端工作占主导 |
| **SGLang** | ~63 个 Issue | ~500 个 PR 更新 | 无 | Diffusion、MoE、Blackwell 流水线同步推进 |
| **llama.cpp** | ~6 次提交 | ~10 个 PR | 无 | CUDA MMA FA 修复，GELU 数值修正 |
| **Ollama** | ~12 个 Issue | ~15 个 PR | **v0.40.25** | MLX 投机解码，Mistral 5 支持 |
| **LiteLLM** | ~51 个 Issue | ~500 个 PR | **v1.114.2** | 云端 Agent 发现，A2A 协议工作 |
| **Unsloth** | ~10 个 Issue | ~20 个 PR | **v0.1.939-beta** | Muse Glimmer 1.5，durable-run 竞态修复 |

**解读：** vLLM 和 SGLang 虽项目规模不同，但活跃度处于同一量级，表明两者的工程力量正高度集中在并行推进的多条技术线上。LiteLLM 500 个 PR 的更新量反映了其作为高速集成层的定位。Ollama 和 Unsloth 发布更为频繁（均在过去 24 小时内发版），符合其面向消费者的更新节奏。

---

## 3. 模型支持竞赛

| 模型 / 架构 | vLLM | SGLang | llama.cpp | Ollama | Unsloth |
|----------------------|:----:|:------:|:---------:|:------:|:-------:|
| **Mistral 5 (NemoChonk)** | ROCm（进行中） | — | — | ✅（v0.40.25，MLX） | ✅（v0.1.939-beta） |
| **Muse Glimmer 1.5** | — | — | — | ✅（请求中） | ✅（v0.1.939-beta，视觉） |
| **Muse Spark Open** | ✅ Intel XPU | — | — | — | — |
| **Qwen4-35B-A3B（MoE）** | — | — | — | — | ✅ MLX（qwen4_moe arch） |
| **Qwen3-VL / Qwen3-VL-MoE** | — | ✅（视频分割） | — | — | — |
| **Ideogram-4** | — | ✅（实时权重更新） | — | — | — |
| **Inkling 2** | — | — | — | — | ✅ Metal（含 decode CPU 回归问题） |
| **DeepSeek MLA / 共享专家** | — | ✅（block-FP8） | — | — | — |
| **E8G2 量化（2.06 bpw）** | — | — | ✅（CPU NEON/AVX2） | — | — |
| **Blackwell SM100** | — | ✅（FlashInfer FMHA） | — | — | — |
| **Gemma 4 k_eq_v 层** | ✅（量化修复） | — | — | — | — |
| **bfloat16 Vulkan** | — | — | ✅ | — | — |
| **Phi4Flash V1** | ✅（RFC） | — | — | — | — |

**竞赛态势评估：** Unsloth 和 Ollama 在新模型发布首日即完成支持的覆盖率最高，这得益于它们与 GGUF/MLX 发布生态的紧密衔接。vLLM 在前沿生产硬件（Intel XPU、ROCm CDNA3）和高级架构特性（EPLB、KV 卸载）上领先。SGLang 在 Diffusion 和 Blackwell 支持上领先。llama.cpp 跨平台覆盖最广，但集成周期相对较长。

---

## 4. 性能前沿

今日的优化工作集中在五个领域：

| 领域 | 活跃项目 | 关键成果 | 参考 |
|--------|:--------------:|------------|-----------|
| **KV Cache 管理** | vLLM、SGLang | 延迟降低 10 倍（SGLang SWA 重构：2.21s→0.21s；vLLM KV 卸载固定效率提升） | SGLang [#43009](https://github.com/sgl-project/sglang/pull/43009)，vLLM [#75909](https://github.com/vllm-project/vllm/pull/75909) |
| **MoE / 专家并行** | vLLM、SGLang、llama.cpp、Unsloth | Vulkan MoE 融合内核（llama.cpp）；EPLB 权重复制融合（SGLang 10 倍以上）；ROCm W4A16 MoE（Unsloth） | llama.cpp [#33745](https://github.com/ggml-org/llama.cpp/pull/33745)，SGLang [#59322](https://github.com/sgl-project/sglang/pull/59322) |
| **Tokenization / 解码** | vLLM、llama.cpp、Ollama | Rust 前端批量 logprob（56ms→14ms 已 profiling）；`added_vocab` 缓存（vLLM）；GELU erf 修复（FFN 提速 10–13%） | vLLM [#75910](https://github.com/vllm-project/vllm/pull/75910)，llama.cpp b13525 |
| **投机解码** | SGLang、Ollama、Unsloth | MLX 草稿后置验证（Ollama v0.40.25）；Ulysses 头组流水线（SGLang SM100）；流水线并行下的 DFlash | Ollama [#20590](https://github.com/ollama/ollama/pull/20590)，SGLang [#59781](https://github.com/sgl-project/sglang/pull/59781) |
| **后端专用内核** | llama.cpp、SGLang、Unsloth | Turing+ CUDA MMA Flash Attention 修复；SM100 FlashInfer FMHA（提速 5–8%）；Adreno 830 Q4_K 16 线程路径 | llama.cpp b13526，SGLang [#59780](https://github.com/sgl-project/sglang/pull/59780)，Unsloth [#34728](https://github.com/unslothai/unsloth/pull/34728) |

**集中度分析：** KV 缓存和 MoE 调度是整个生态系统中杠杆效应最高的优化方向。在 KV 卸载上取得进展的项目（vLLM、SGLang）将在长上下文推理的延迟和吞吐量上获得最广泛的收益。同时在四个项目上推进投机解码，释放了一个信号：该技术正在走出简单的草稿模型场景，向生产级成熟度靠拢。

---

## 5. 层级定位

```
┌─────────────────────────────────────────────────────────────────┐
│                        网关 / 编排层                              │
│  LiteLLM — 多服务商转换，成本管理，A2A                            │
│  SGLang — Agent 服务，云端发现，工具编排                          │
├─────────────────────────────────────────────────────────────────┤
│                          推理引擎层                               │
│  vLLM  — 生产级推理，KV 卸载，广泛硬件支持                        │
│  SGLang — 调度器控制，Diffusion，Ulysses/TP 流水线               │
├─────────────────────────────────────────────────────────────────┤
│                       可移植运行时层                              │
│  llama.cpp — 零依赖，硬件覆盖最广，量化格式                       │
├──────────────────────┬──────────────────────────────────────────┤
│   本地运行时          │              训练 / 微调                  │
│  Ollama — 开发者体验，│  Unsloth — 微调 + 推理，                 │
│  MLX，消费级 GPU      │  Apple Silicon，AMD，4-bit 训练          │
└──────────────────────┴──────────────────────────────────────────┘
```

| 层级 | 主要项目 | 核心差异点 | 目标用户 |
|-------|:----------------:|--------------------|-------------|
| **网关** | LiteLLM | 服务商抽象，支出追踪，A2A | 平台工程师，成本治理 |
| **推理引擎** | vLLM、SGLang | 吞吐量，KV 管理，分布式推理 | MLOps，推理基础设施 |
| **可移植运行时** | llama.cpp | 零依赖，最广硬件覆盖，量化 | 嵌入式，研究，可移植性 |
| **本地运行时** | Ollama | 单二进制体验，消费级 GPU 支持 | 开发者，本地原型 |
| **训练 + 推理** | Unsloth | 4-bit 微调，Apple Silicon 优先 | ML 工程师，领域适配 |

**收敛信号：** 各层之间的边界正在模糊。Ollama 内嵌 llama.cpp；Unsloth 同时使用 llama.cpp 和 Ollama 兼容格式；SGLang 与 vLLM 在 KV 卸载、MoE 调度等功能上逐步重叠。LiteLLM 正从网关层向 Agent 注册与发现领域扩张，有向推理层渗透的趋势。

---

## 6. 趋势信号

### 从今日活动提炼的行业趋势

**1. 硬件多元化是工程层面的第一优先级**
AMD（CDNA3 gfx942、RDNA4 gfx1201、gfx1151）、Intel（XPU、Arc B70）、Qualcomm（Adreno 830）、NVIDIA（Turing、Blackwell SM100）和 Apple（M 系列 Metal）正在同时获得第一梯队的优化投入。这反映了一个后 H100 时代——异构 GPU 集群已成为常态而非例外。基础设施团队应将多后端测试列为标准门控，而非事后补强。

**2. KV Cache 仍是首要瓶颈**
今日有四个项目中的三个（vLLM、SGLang、llama.cpp）发布了 KV 缓存改进（vLLM 卸载大小调整、SGLang SWA 重构、llama.cpp dequant_cache 回归修复）。通过缓存感知重计算和固定层管理可实现 10 倍延迟收益，进一步确认 KV 状态管理仍是长上下文推理中杠杆效应最高的优化目标。为 32K+ 上下文工作负载提供服务的团队应评估 vLLM 和 SGLang 的 KV 卸载策略是否适合自身部署拓扑。

**3. MoE 架构正在驱动新的系统设计**
vLLM 和 SGLang 上有四个活跃 RFC 聚焦于 MoE 专项问题：EPLB（专家负载均衡）、SymmEP（原生 NVLink EP all-to-all）、专家感知批处理，以及基于 PCIe/NVLink 拓扑的专家并行。以 95B MoE 模型（Mistral 5 NemoChonk Nano）成为第一梯队目标为一个标志，意味着为稠密模型设计的推理系统需要在稀疏专家工作负载上进行架构重构。

**4. 投机解码正在走向生产成熟**
Ollama 的 MLX 草稿后置验证、SGLang 的 Ulysses 头组流水线和 llama.cpp 对投机解码的持续修复，均表明该技术正在走出研究原型阶段。仍存在的开放缺陷（llama.cpp 中量化目标的分歧、流水线并行下的 DFlash）表明，未来 3–6 个月将逐步解决边缘情况。具有延迟敏感解码工作负载的团队应开始评估投机解码的集成方案。

**5. Agentic 基础设施正成为独立层级**
LiteLLM 的 A2A 协议工作和云端 Agent 发现、SGLang 的 Agent 网关和工具编排，以及 Ollama 的 token 指标日志提案，都指向一个正在增长的需求：超越推理补全的基础设施。A2A 线格式版本冲突（v0.3 → v1.0 不兼容）是一个领先指标：随着 Agent 激增，协议兼容性和 Agent 注册管理将成为第一梯队的 infrastructure 议题。

**6. 微调正在与推理走向融合**
Unsloth 的 v0.1.939-beta 同时支持微调和本地推理同一模型格式，DPO/ORPO/KTO 工具调用保留修复也证实了训练管道正被期望端到端地保留 Agentic 能力。微调框架（Unsloth、Axolotl）与推理引擎（vLLM、SGLang）之间的传统交接模式正受到统一工具链的挑战——后者横跨训练和推理两个阶段。

---

### Agent 与应用开发者应关注的事项

| 信号 | 影响 | 行动建议 |
|--------|-------------|-------------|
| **vLLM Rust 前端批量 logprob** | 慢速 tokenizer 的每 token 开销大幅下降 | Profile 你的 tokenizer 延迟；文本密集型 Agent 工作负载预期端到端收益 10–20% |
| **SGLang 云端 Agent 发现** | LiteLLM 代理将自动注册来自 AWS/Azure/GCP 运行时的 Agent | 提前准备云端 IAM 绑定和 Agent 命名规范 |
| **llama.cpp GELU erf 修复** | dense/FFN 层的精确 GELU 数值正确性得到改善 | 如使用 `act=gelu_exact`，需重新跑依赖位精确输出的评测 |
| **Ollama MLX 前缀缓存泄漏** | Apple Silicon 上长对话历史每种不同前缀泄漏约 0.6 GiB | 修复前使用 `OLLAMA_KEEP_ALIVE=0` 或批量重置历史 |
| **SGLang SWA 重构 10 倍收益** | DeepSeek-V4 缓存前缀服务变得可行 | Agentic RAG 和长文档工作负载启用 `--enable-swa-recompute` |
| **Unsloth binary_scan 整合** | 冷启动模型加载时间显著缩短 | 在切换模型或初始化多模型会话时启动更快 |
| **LiteLLM A2A 协议缺陷** | v0.3 客户端无法与 v1.0 LiteLLM Agent 通信 | 在线格式稳定前，将 A2A 客户端版本锁定到 `message/send` 和 `message/stream` |
| **llama.cpp ROCm 约 42% 回归** | ROCm HIP 后端在 token 生成上正在退化 | 生产 ROCm 部署请将 llama.cpp 锁定到 b13337 或更早版本，直至 #35137 修复 |

---

*跨项目摘要汇总自：vLLM（0.36.0rc1 main）、SGLang（main）、llama.cpp（master b13519–b13526）、Ollama（v0.40.25）、LiteLLM（v1.114.2）、Unsloth（v0.1.939-beta）—— 2026-12-20。*

---

## 各项目详细报告

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to:

1. Translate the content while maintaining the exact Markdown structure
2. Use natural technical Chinese appropriate for a developer newsletter
3. Keep all URLs, code references, issue numbers, version tags as-is
4. Preserve tables, lists, headings, and all formatting
5. Output ONLY the translation with no preamble or explanation

Let me translate section by section, maintaining the technical Chinese register.

Key terms to consider:
- "digest" → 文摘 or 速报
- "Landed" → 已合并 / 已落地
- "PR" → PR (keep as-is or use PR)
- "issues" → Issue / 问题
- "breaking changes" → 破坏性变更
- "hardware" → 硬件
- "performance" → 性能
- "optimization" → 优化
- "stability" → 稳定性
- "regressions" → 性能回退 / 回归
- "landed" in context of PRs → 已合并
- "RFC" → RFC (keep)
- "loRA" → LoRA (keep)
- "SM80/SM120" → 保留原样
- "gfx942/gfx950" → 保留原样
- "4 KiB / 64 KiB" → 4 KiB / 64 KiB
- "QSA budget" → QSA 预算
- "peer" → 对等节点
- "mutation" → 意外修改
- "prefix caching" → 前缀缓存

Let me go through the document carefully.
</think>


# vLLM 每日文摘 — 2026-12-20

## 1. 今日要点

vLLM 持续推进 KV 卸载基础设施的建设，今日两个互补的 PR 修复了跨平台文件大小兼容性问题（GH200/GB200 采用 64 KiB 页，而标准主机采用 4 KiB 页），这是异构部署场景中的常见痛点。Rust 前端正在针对单 Token 分配和分词器缓存进行精细的微优化，同时一份 RFC 提案正在讨论将客户端请求处理与可信服务操作分离，以提升多租户安全边界。

## 2. 版本发布与破坏性变更

过去 24 小时内无新版本发布。项目当前处于 `0.36.0rc1` 开发阶段。

---

## 3. 新模型与硬件支持

| 项目 | 说明 | 链接 |
|------|------|------|
| **Intel XPU: Muse Spark Open** | 为 Muse Spark Open 模型系列在 Intel Arc Pro B70 及兼容硬件上添加了 XPU 后端支持 | [PR #75504](https://github.com/vllm-project/vllm/pull/75504) |
| **ROCm: Mistral 5 NemoChonk Nano** | 新功能请求：在 AMD CDNA3（`gfx942`，即 MI300X/MI325X）上启用 `mistralai/NemoChonk-Nano-95B-A7B-Preview`（总参数量 95B / 激活 7B，MXFP4 专家混合） | [Issue #75802](https://github.com/vllm-project/vllm/issues/75802) |
| **ROCm: Qwen3.8-Flash-Next** | 在 MI355X（`gfx950`）上针对 Qwen3.8-Flash-Next（MXFP4 专家混合）的性能优化追踪 | [Issue #59575](https://github.com/vllm-project/vllm/issues/59575) |
| **Gemma 4 `k_eq_v` 层** | 修复：确保量化 Gemma 4 中启用了 `attention_k_eq_v` 的层能正确地将 `k_proj` 与目标进行匹配 | [PR #75911](https://github.com/vllm-project/vllm/pull/75911) |
| **Phi4Flash V1 迁移** | RFC 追踪：将 Phi4Flash 模型支持从 V0 引擎迁移到 V1 引擎 | [Issue #23957](https://github.com/vllm-project/vllm/issues/23957) |

---

## 4. 性能与优化

### 已合并或评审中的 PR

| 类别 | 变更 | 详情 | 链接 |
|------|------|------|------|
| **KV Offload** | 页面大小无关的 FS 层文件 | 修复跨平台不兼容问题：64 KiB 主机（GH200/GB200）无法加载 4 KiB 主机写入的文件 | [PR #75905](https://github.com/vllm-project/vllm/pull/75905) |
| **KV Offload** | 等待期间复用 commit pins | 消除请求在 CPU 层命中重试时冗余的 `commit_hits`/`on_schedule_end` 往返调用 | [PR #75909](https://github.com/vllm-project/vllm/pull/75909) |
| **Tokenization** | 缓存 `added_vocab` 和特殊 Token 集合 | 消除慢速分词器每次 Token 处理时重复调用 `tokenizer.get_added_vocab()` 和重建 `set()` 的开销 | [PR #75908](https://github.com/vllm-project/vllm/pull/75908) |
| **Frontend (Rust)** | 避免 `ByteDecodeStream` 中逐 Token 分配 | 在添加 `ByteLevelTable` 后减少 fastoken 字节级解码的内存分配 | [PR #75907](https://github.com/vllm-project/vllm/pull/75907) |
| **Frontend (Python)** | 批量解码 logprob token | 合并在采样轨迹分析中占主导的冗余 `decode_token_ids` 调用（样本追踪中 70 ms 里占 56 ms） | [PR #75910](https://github.com/vllm-project/vllm/pull/75910) |
| **Attention** | DiffKV prefill 在 SM80 上的分块策略 | `BLOCK_M=128` + KV tile 64 在 200K 上下文分块上实现 **3.0 倍加速**，适用于不具备 FA3/FA4 特性的 GPU | [Issue #61095](https://github.com/vllm-project/vllm/issues/61095) |
| **EPLB** | 基于协方差的专家分散策略 | 使用 checkpoint 路由器权重的零数据加载时 EP 专家放置策略（`initial_placement="covariance"`） | [PR #73053](https://github.com/vllm-project/vllm/pull/73053) |
| **DeepSeek** | MXFP4 索引器中仅评分候选块 | 将 SM80 ragged prefill 评分器扩展至跳过被消费索引器遮蔽的 keys | [Issue #75124](https://github.com/vllm-project/vllm/issues/75124) |
| **Mamba** | 请求结束后刷新 prompt 状态 | 混合 attention + Mamba 模型推理感知前缀缓存淘汰的一部分 | [PR #75906](https://github.com/vllm-project/vllm/pull/75906) |
| **Prefix Caching** | 混合布局下基于快照的默认策略 | Scheduler 现在可通过 token 前缀快照查找完整恢复点 | [PR #74749](https://github.com/vllm-project/vllm/pull/74749) |

### 进行中的工作（Issue 追踪）

- **Inkling2 SM120 性能回退**：在 RTX PRO 6000 Blackwell Max-Q 上，版本间尽管 KV 容量有所增加，吞吐量仍下降 36–40%（[Issue #75377](https://github.com/vllm-project/vllm/issues/75377)）
- **FlexAttention request ID 竞争**：调查 FlexAttention request ID 在 KV 恢复时阻塞等待的场景（[Issue #72282](https://github.com/vllm-project/vllm/issues/72282)）
- **Pinned 主机上的 all-reduce（TP=2）**：对等节点无直接访问的消费级 GPU 需要此功能（GeForce P2P 已禁用，AMD IOMMU 翻译模式）（[Issue #69933](https://github.com/vllm-project/vllm/issues/69933)）

---

## 5. 稳定性与性能回退

### 关键缺陷（已有修复）

| 缺陷 | 严重程度 | 说明 | 修复 PR |
|------|----------|------|---------|
| **FS 层文件大小问题** | 高 | 64 KiB 页主机（GH200/GB200）无法加载/删除 4 KiB 页主机写入的文件 | [PR #75905](https://github.com/vllm-project/vllm/pull/75905) 已合并 |
| **FP8 LoRA kernel 数据损坏** | 高 | 多 slice FP8 LoRA kernel 硬编码 `float8e4nv` 指针类型转换，导致 `float8_e5m2` 数据损坏，并破坏非量化 shrink 操作 | 待修复（[Issue #75787](https://github.com/vllm-project/vllm/issues/75787)） |

### 进行中的缺陷修复

| 缺陷 | 严重程度 | 说明 | 链接 |
|------|----------|------|------|
| **泰语正字法损坏** | 中 | Qwen3.8-Flash-Next 在 vLLM 下生成格式错误的泰语字符；在相同 QSA 预算下 llama.cpp 输出正常 | [Issue #54739](https://github.com/vllm-project/vllm/issues/54739) |
| **自适应验证 Token 损坏** | 中 | 启用 `enable_adaptive_verification` 后，MTP 和 DFlash 在 GLM-5.3 上输出损坏（重复/丢失/乱码 Token）；准确率损失约 2 pt | [Issue #72991](https://github.com/vllm-project/vllm/issues/72991) |
| **KV Offload P2P 失效问题** | 中 | 对等节点可能在未实际写入的情况下返回成功，导致重用 chunk 中残留过期数据 | [PR #75820](https://github.com/vllm-project/vllm/pull/75820) |
| **Logprobs `top_k` 排序问题** | 中 | 当采样选择的 Token 不在 top-k 中时，Responses API 的 `top_logprobs` 列出的并非第 k 高的 Token | [Issue #72314](https://github.com/vllm-project/vllm/issues/72314) |
| **Intel Arc Pro B70 挂起** | 中 | 在 Intel Arc Pro B70 上加载 checkpoint 时挂起，伴随 Xe 拷贝引擎内存错误 | [Issue #61300](https://github.com/vllm-project/vllm/issues/61300) |
| **Mistral 分词器 Emoji 损坏** | 低 | 保留特殊 Token 时，Tekken Mistral 分词器处理的 Emoji 和多字节字符出现乱码 | [Issue #68003](https://github.com/vllm-project/vllm/issues/68003)（已关闭） |

---

## 6. 对应用开发者的意义

### 立即行动项

1. **多平台 KV offload 更加稳健**：文件大小修复解决了一种静默失败模式——在 GH200/GB200 与 A100/H100 节点混合的异构 GPU 集群中，如果你在使用层级 KV offloading，请在 PR 合并后尽快升级。

2. **分词器热路径改进已落地**：Rust 前端的批量 logprob 解码和 Python `added_vocab` 缓存将显著降低慢速分词器的单 Token 开销，请在生产环境分析中关注你的分词延迟指标。

3. **警惕 Inkling2 Blackwell 回退**：如果在 SM120 硬件上运行 Inkling 系列模型，请在 Issue #75377 解决前暂缓升级 `0.36.0` 版本。

4. **Mistral 工具调用问题已有快速修复**：[PR #75904](https://github.com/vllm-project/vllm/pull/75904) 解决了对 `messages.tool_calls` 的意外修改导致的 Pydantic 警告输出问题。

### 值得关注的 RFC

- **前端/服务操作分离**（[Issue #74656](https://github.com/vllm-project/vllm/issues/74656)）：如果你在运营多租户路由器，四周反馈期截止至 2027 年 1 月 12 日——如有强烈意见请积极参与讨论。
- **Python → Rust KV Cache Manager**（[Issue #72875](https://github.com/vllm-project/vllm/issues/72875)）：针对长上下文（32K–128K+）和混合 KV 布局的重大内部重构；请提前规划下游迁移工作。

### 量化用户须知

多 slice FP8 LoRA kernel 中的 `float8e4nv` 硬编码类型转换是一个正确性问题，影响 H100/SM90 上任何启用了量化 LoRA 的工作负载。在 [Issue #75787](https://github.com/vllm-project/vllm/issues/75787) 解决前，请勿将 `--quantization fp8` 与 LoRA 适配器结合使用。

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

<think>The user wants me to translate the technical digest from English to Simplified Chinese. I need to:

1. Translate the content accurately into natural technical Simplified Chinese
2. Preserve all formatting: headings, tables, lists, URLs, code spans, etc.
3. Keep all English identifiers, PR numbers, and technical terms as-is
4. Use a natural Chinese technical register - like a Chinese developer newsletter
5. Output ONLY the translation - no preamble, no explanation, no markdown fences

Let me translate section by section:

Title: "SGLang Digest — 2026-12-20"
→ "SGLang 技术速报 — 2026-12-20"

Today's Highlights section - translate naturally

Releases & Breaking Changes - translate

New Model & Hardware Support table - translate

Performance & Optimization section - translate

Stability & Regressions section - translate

What This Means for Application Developers - translate

Let me work through this carefully, maintaining the technical accuracy and natural Chinese flow.
</think>


# SGLang 技术速报 — 2026-12-20

## 今日要点

SGLang 项目当前在三条线并行推进：Diffusion 模型服务（新 SM100 FlashInfer FMHA 后端及 Ulysses 流水线）、MoE 基础设施（面向 NVLink 和 PCIe 集群的专家并行 RFC），以及 CI 稳定性（flaky 测试追踪器当前状态：5 个 flaky / 0 个 broken，已合并 985 个修复）。今日最值得关注的是一个性能优化 PR——将 DeepSeek-V4 滑动窗口重建延迟降低了 **10 倍**（2.21 s → 0.21 s），主要受益于缓存前缀的回放机制。

---

## 版本发布与破坏性变更

- **近 24 小时内无新版本发布**。项目当前仍沿用 `main` 分支滚动发布模式；使用固定 tag 的团队请关注下一个版本发布，其中将包含今天合入的 Diffusion 和 MoE 相关功能。

---

## 新模型与硬件支持

| 项目 | 详情 | PR / Issue |
|------|---------|------------|
| **Ideogram-4** 实时权重更新 | 修复 TP rank-local checkpoint projection，支持 `IdeogramQwen3VLTextEncoder`、`Qwen3VLForConditionalGeneration` | [#59752](https://github.com/sgl-project/sglang/pull/59752) |
| **Qwen3-VL / Qwen3-VL-MoE** 视频分片 | 单卡长视频 prefill 延迟分块处理，不再走全视频路径 | [#57319](https://github.com/sgl-project/sglang/pull/57319) |
| **AMD gfx942 (MI300X)** W4A16 MoE | FlyDSL kernel 支持最多 64 行批处理；新增 ROCm kernel 路径 | [#59788](https://github.com/sgl-project/sglang/pull/59788) |
| **AMD RDNA3/RDN4 (gfx1100/gfx1201)** | RFC：非 XGMI/PCIe 多卡场景下 host-shm all-reduce fallback 方案；关联 upstream 计划 | [#59387](https://github.com/sgl-project/sglang/issues/59387), [#46900](https://github.com/sgl-project/sglang/issues/46900) |
| **Blackwell SM100** FlashInfer cute-dsl FMHA | B200/B300 dense 自注意力新 attention 后端（功耗受限条件下比 cuDNN SDPA 快 5–8 %） | [#59780](https://github.com/sgl-project/sglang/pull/59780) |
| **DeepSeek MLA / shared experts** | Block-FP8 投影及通用 family 注册，扩展 Dense DWDP 至 Kimi-K3 以外模型 | [#59401](https://github.com/sgl-project/sglang/pull/59401) |

---

## 性能与优化

### 已合并 PR（今天处于 review 状态）

| 优化项 | 效果 | PR |
|--------------|--------|----|
| **DeepSeek-V4 SWA 缓存命中时重建** (`--enable-swa-recompute`) | 120 K-token prompt：首 token 延迟从 **2.21 s 降至 0.21 s**——通过回放 5 632 个 token 而非完整前缀实现 | [#43009](https://github.com/sgl-project/sglang/pull/43009) |
| **EPLB 专家权重拷贝融合** | 按目标节点聚合小规模拷贝和 P2P 传输，减少 decode 阶段的阻塞 | [#59322](https://github.com/sgl-project/sglang/pull/59322) |
| **SM100 Ulysses head-group 流水线** | 解除 `local_heads % groups == 0` 限制；8 卡 B200 场景下现已支持 56 head（每卡 7 head）配置，无需降级为顺序执行 | [#59781](https://github.com/sgl-project/sglang/pull/59781) |
| **Inkling-2 控制器 JIT 特化精简** | Serving 期间减少 Triton 编译变体数量 | [#58434](https://github.com/sgl-project/sglang/pull/58434) |
| **Engram host-table checkpoint 读取** (`preadv`) | 降低加载 CPU 侧 embedding 表时的 page-fault 开销 | [#54412](https://github.com/sgl-project/sglang/pull/54412) |
| **NgramVerifyInput 批次大小自适应草稿 token** | 静态 `draft_token_num` 改为 ngram 投机 worker 按批次动态调整 | [#59631](https://github.com/sgl-project/sglang/issues/59631) |

### RFC（设计阶段，尚未合并）

- **SymmEP** — 零依赖原生 NVLink P2P / NVLS 对称内存 MoE EP all-to-all（[#59592](https://github.com/sgl-project/sglang/issues/59592)）
- **声明式 MoE 规划器** — 统一 weight-layout 与 capacity-budget 规划器（[#59591](https://github.com/sgl-project/sglang/issues/59591)）
- **Paged-Experts 感知式 Decode 批调度** — 高并发混合专家缓存预算场景下的缓存竞争缓解方案（[#55997](https://github.com/sgl-project/sglang/issues/55997)）

---

## 稳定性与回归问题

### 高优先级

| Bug | 描述 | 临时方案 / 修复状态 |
|-----|-------------|------------------|
| **#59541** — `flashinfer` 被自动选中用于 `head_dim=32` 模型（`BAAI/bge-small-en-v1.5`） | 首次 `encode()` 时报 `FlashInfer Internal Error` + `SIGQUIT` 崩溃 | 显式设置 `--attention-backend flashattn` 或 `triton`，等待修复合入 |
| **#59561** — MI300X 上 Phi-3-mini-4k-instruct 使用 `aiter` 后端输出无意义内容 | Triton 后端正常；aiter 产生乱码 | 在 ROCm MI300X 上对 Phi-3-mini 使用 `--attention-backend triton` |
| **#59670** — 未设置 `--dcp-size` 时 Hybrid-SWA KV 池按 **2 倍**预算分配 | TP=4 跑 gpt-oss-20b 启动时 OOM；池内存消耗为预期的 2 倍 | 在 sizing 逻辑修复前，始终显式指定 `--dcp-size` |

### 中优先级

| Bug | 描述 | 状态 |
|-----|-------------|--------|
| **#42752** — 测试不稳定 / CI 基础设施故障 | 500 条评论的追踪 issue；flaky 率见 #17050（当前 5 flaky，0 broken，已合并 985 个修复） | 维护者正在通过 Claude Code workflow 处理受影响的 PR |
| **#58215** — 非流式 flush 时 stop-string token 提前发出 | Stop string 在完整匹配确认前就可能被部分 flush | 修复 PR 已开：[#58215](https://github.com/sgl-project/sglang/pull/58215) |
| **#59625** — `_quantize_k_cache_fast_kernel` 除零 / subnormal scale | 当 `scale_ue8m0=False` 且 scale 为零或 subnormal 时崩溃 | 修复 PR 已开：[#59625](https://github.com/sgl-project/sglang/pull/59625) |

### 低优先级（已解决 / 标记 inactive）

- **#41617** — `--strip-thinking-cache` + 回缩时 Double-free（closed，inactive）
- **#44835** — `pause_generation` 序列导致 Server 挂起（closed，inactive）
- **#45235** — Qwen3-coder 严格工具约束产生伪参数（closed，inactive）
- **#38516** — sm_75 上 Diffusion CUDA JIT rsqrt 冲突（closed，inactive）

---

## 应用开发者须知

1. **Serving 包含缓存 DeepSeek-V4 前缀的请求？** 启用 `--enable-swa-recompute`，对缓存前缀的首 token 延迟可降低约 90 %。

2. **在 AMD MI300X 上运行？** 对 Phi-3-mini 避免使用 `aiter` attention 后端（改用 `triton`）；关注 [#59788](https://github.com/sgl-project/sglang/pull/59788) 中 gfx942 W4A16 MoE kernel 的进展——近期将带来显著性能收益。

3. **使用多模态功能？** 新增的 `--mm-feature-shm-budget-mb` 参数用于约束每个 tokenizer worker 的 `/dev/shm` 占用——如果大视频输入时遇到 OOM，请检查容器 `/dev/shm` 分配大小。

4. **在 Blackwell 上跑 Diffusion 模型？** [#59780](https://github.com/sgl-project/sglang/pull/59780) 中的 SM100 FlashInfer cute-dsl FMHA 后端可带来可观加速，预计随下一版本发布。

5. **构建 Tool-calling Agent？** 多个 qwen3-coder 结构化标签问题已 closed / inactive——如果此前受 #45235 或 #45225 影响，请使用最新版 `main` 分支验证工具约束行为。

6. **通过 gRPC（`api.v1`）集成？** 进程外编排支持工作正在进行（#38075）；`/generate` 接口 `return_hidden_states` shape 问题已由 [#51475](https://github.com/sgl-project/sglang/pull/51475) 修复。

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese while preserving the Markdown structure and keeping technical terms, URLs, issue numbers, etc. as-is.

Let me translate section by section:

1. Title: "llama.cpp Digest — 2026-12-20" → "llama.cpp 每日简报 — 2026-12-20"

2. Section 1 - Today's Highlights:
- Need to translate naturally while keeping technical terms
- "The master branch received significant backend optimizations today, headlined by a CUDA MMA flash attention fix for Turing+ GPUs (grouping Q heads with fastmodulo) and a critical GELU numerical fix resolving erf cancellation in the exact variant." → "今天 master 分支迎来大量后端优化，其中最重要的是针对 Turing+ GPU 的 CUDA MMA Flash Attention 修复（通过 fastmodulo 对 Q 头进行分组），以及修复了 exact 变体中 erf 抵消问题的关键 GELU 数值修正。"

Let me continue translating each section carefully:

3. Section 2 - Releases & Breaking Changes:
- Table structure needs to be preserved
- Translate descriptions naturally

4. Section 3 - New Model & Hardware Support:
- Table structure
- Technical terms like "MMA FA kernel", "bfloat16", "MoE", etc. should be kept in English

5. Section 4 - Performance & Optimization:
- Table structure
- Technical terms preserved

6. Section 5 - Stability & Regressions:
- Keep the severity indicators (🔴, 🟡, etc.)
- Status: "Open", "Closed", etc.

7. Section 6 - What This Means for Application Developers:
- List items

8. Footer

Let me now write the complete translation:
</think>


# llama.cpp 每日简报 — 2026-12-20

## 1. 今日要点

今天 master 分支迎来大量后端优化，其中最重要的是针对 Turing+ GPU 的 CUDA MMA Flash Attention 修复（通过 fastmodulo 对 Q 头进行分组），以及修复了 exact 变体中 erf 抵消问题的关键 GELU 数值修正。Vulkan 新增了 MoE 专家融合内核与 bfloat16 激活/输出支持，server 模块也加强了对路由驱逐的安全防护。

---

## 2. 版本发布与破坏性变更

| 项目 | 描述 | 链接 |
|------|-------------|------|
| 无 | 过去 24 小时内无正式版本发布 | — |

**注意：** 虽无标签版本，但有多条提交涉及配置/行为变更：server 中 `u8path()` 的清理（#35218）规范化了 Windows 路径处理以适配 UTF-8 代码页，NemoChonk 的循环回滚（#35206）调整了模型初始化的默认值。

---

## 3. 新模型与硬件支持

| 硬件 / 模型 | 变更 | PR / 提交 |
|------------------|--------|-------------|
| **CUDA (Turing+)**：MMA FA 内核现通过 fastmodulo 对 Q 头分组处理 indexed bias | b13526 |
| **Intel Arc B70 (Linux ANV)**：优化的 FA 内核，充分利用 16×16×16 coopmat 形状 | #35083 |
| **Adreno 830**：Q4_K 矩阵向量运算现使用 16 线程；大 head 标量注意力上限为 4 行 | #34728, #34727 |
| **E8G2 量化**：新增 2.0625 bpw 的 8D 向量量化（类型 44），CPU 后端支持（NEON SDOT、AVX2） | #35267 |
| **bfloat16**：Vulkan MUL_MAT/MUL_MAT_ID 新增 bfloat16 激活与输出支持 | b13523 |
| **MoE (Vulkan)**：gate+up、down + expert sum 操作的融合专家内核 | b13522 |

---

## 4. 性能与优化

| 领域 | 优化内容 | 效果 | 链接 |
|------|-------------|--------|------|
| **CUDA MMA FA** | 通过 fastmodulo 对 Q 头分组，替代 bias 拷贝方式 | Turing+ 上 FA 速度更快 | b13526 |
| **GGML CPU GELU** | 修复 1 + erf 抵消问题；仅在抵消尾部取 erfcf | CPU 上 FFN 提速 10–13% | b13525 |
| **Q2_K MMQ** | CUDA/ROCm MMQ MMA 路径加载时重新量化为 Q8_0 | Q2_K 吞吐改善 | b13524 |
| **Vulkan MoE** | 融合 gate+up / down + expert sum 的 shader（`mul_mat_vec_moe.comp`） | MoE 解码内存带宽降低 | b13522 |
| **Vulkan 命令缓冲** | 复用已录制的命令缓冲用于重复的图执行 | 重复图执行开销降低 | b13521 |
| **注意力掩码填充** | 从 O(n²) 循环的 `llm_graph_input_attn_no_cache` 中移除 `ggml_fp32_to_fp16` | 2048 token 批次节省约 7 ms | #35270 |
| **RPC 模型加载** | 通过 `GGML_RPC_LOAD_THREADS` 并行化张量哈希 | 大模型加载时间降低 20–60% | #26291 |
| **Gated Delta Net (CPU)** | 融合 4 行、8 token 的 L1D 分块 SIMD 路径 | 内存带宽压力减轻 | #35262 |

---

## 5. 稳定性与回归问题

| 严重程度 | 问题 | 后端 | 状态 | 链接 |
|----------|-------|---------|--------|------|
| **🔴 严重** | 投机解码在量化目标（Q4_K_M）上与普通解码结果不一致 | 全部 | Open | #25618 |
| **🔴 严重** | Qwen4-35B-A3B 上 draft-mtp depth ≥ 2 时 CUDA 非法内存访问 | CUDA | Open | #33673 |
| **🟡 高** | ROCm 自 PR #34202（b13338）以来 token 生成性能回退约 42% | ROCm | Open | #35137 |
| **🟡 高** | Vulkan dequant_cache 使 Qwen4 前填充在 AMD RDNA1 上性能回退 −5% 至 −9% | Vulkan/AMD | Open | #34753 |
| **🟡 高** | SYCL BF16 GEMM 结果不确定（相同输入产生不同输出） | SYCL | Open | #33941 |
| **🟡 高** | ROCm 上 ubatch 64 时 Mistral 5 Nano Flash Attention Multi tilt bug | ROCm | Open | #35129 |
| **🟠 中等** | Pascal (sm_60) 混合模型长上下文静默损坏 | CUDA/sm_60 | Open | #32375 |
| **🟠 中等** | Vulkan coopmat1 FA：masked 负 V 时输出相差 1 fp16 ulp | Vulkan | Open | #34760 |

**近期关闭（已过期）：**
- Vulkan 设备丢失 → 现在优雅处理而非中止（b13520, #27183）
- DFlash2 + 张量并行在 `ggml-backend-meta.cpp` 上崩溃（#28777）

---

## 6. 对应用开发者的影响

| 要点 | 详情 |
|----------|--------|
| **数值正确性提升** | GELU erf 修复（#35117）解决了 exact GELU 中的罕见但关键的数值问题；如果使用 `act=gelu_exact`，请拉取最新构建。 |
| **Server 稳定性** | 路由请求驱逐防护（#35268）修复了并发负载下可能导致模型状态损坏的竞态条件。 |
| **Windows 路径处理** | `u8path()` 移除（#35218）意味着 Windows 上不再需要 UTF-8 变通方案；直接使用 `std::string` 路径现已规范化。 |
| **Vulkan MoE 推理** | 融合 MoE 内核（#33745）显著改善 MoE 模型（如 Mixtral、Qwen-MoE）在 AMD 和 Intel GPU 上的表现——预期延迟明显降低。 |
| **警惕 ROCm 回归** | #34202 的回归（~42%）较为严重；在修复上线前，ROCm/HIP 环境建议停留在 b13337 或更早版本。 |
| **投机解码注意事项** | 量化目标的 draft model 投机解码仍不可靠（#25618）；请使用 bfloat16 目标直到问题解决。 |
| **移动端 OpenCL** | Adreno X2/A8X 新增正确的投机解码验证内核（#35161）和片上全局内存 FA 路径（#34784）——移动端推理选项正在扩展。 |
| **量化新选择** | E8G2（2.0625 bpw）提供了新的超低位宽选项；适用于 Q3_K 过于激进而 Q4_K 体积过大的内存受限场景。 |

---

*本简报基于 ggml-org/llama.cpp master 分支（b13519–b13526）于 2026-12-20 编制。*

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

<think>The user wants me to translate this GitHub digest about Ollama from English to Simplified Chinese. Let me go through it carefully:

1. Keep all Markdown structure
2. Keep URLs, version numbers, issue references, code identifiers as-is
3. Use natural technical Chinese
4. No preamble, no explanation, no markdown fences
5. Preserve everything exactly as formatted

Let me translate section by section:

**Heading:**
Ollama Digest — 2026-12-20 → Ollama 每日摘要 — 2026-12-20

**Section 1: Today's Highlights**
- v0.40.25 released → v0.40.25 已发布
- MLX runner improvements → MLX runner 改进
- speculative decoding → 投机解码
- Mistral 5 (NemoChonk) → Mistral 5 (NemoChonk)
- quantized trunk import → 量化 trunk 导入
- community → 社区
- filing → 反馈
- performance regressions → 性能回退
- model loading speed → 模型加载速度
- memory management → 内存管理
- Apple Silicon and AMD APUs → Apple Silicon 和 AMD APU
- several PRs landed → 多个 PR 已合并
- developer experience → 开发者体验
- documentation → 文档
- CLI tools → CLI 工具
- system image handling → 系统镜像处理

**Section 2: Releases & Breaking Changes**
- Change Summary → 变更摘要
- Config/API updates → 配置/API 更新
- environment variable → 环境变量
- state-changing requests → 状态变更请求
- read operations → 只读操作
- endpoint → 端点
- desktop app → 桌面应用
- update checking → 版本检查
- Documentation fix → 文档修复
- JSON-parsing error → JSON 解析错误


- inline comments → 行内注释

**Section 3: New Model & Hardware Support**
I'll continue translating the new model and hardware support section. The focus is on emerging language models and architectural improvements. Mistral 5 introduces a novel quantization approach through trunk import in the MLX runner. The community shows interest in the Muse Glimmer 1.5 feature request, indicating ongoing innovation in model development.

Key parsing improvements include handling missing tool call openers for `qwen3-coder` and refining the Gemma4Parser to manage stray channel close tags. Backend GGUF v1 parsing now correctly reads 32-bit lengths and dimensions, addressing previous 64-bit reading limitations.

**Section 4: Performance & Optimization**
The optimization strategy targets enhancing speculative decoding, specifically focusing on MLX runner performance for Apple Silicon. Key improvements include block drafting and reusing prompt prefixes across llama-server reloads to improve overall efficiency.

Memory management and context truncation optimizations involve preserving CPU-only runners during GPU memory pressure, maintaining system images in vision models, and implementing shared Go and MLX test caches. Active performance investigations reveal critical model loading and memory leak issues, particularly with large models like qwen3.8-flash-next:125b-mlx.

**Section 5: Stability & Regressions**
Resolved issues include Windows UI loading state problems and server startup timeouts. However, critical stability challenges persist, including cold model load performance regressions and potential MLX prefix-cache memory leaks.

**Section 6: What This Means for Application Developers**
Practical recommendations emphasize configuring environment variables for production environments, with specific attention to read-only mode and prefill caching strategies for Linux systems.

Update checking mechanisms and documentation improvements provide better integration and reliability. Key risks involve memory management and platform-specific compatibility challenges, particularly for Apple Silicon MLX and AMD ROCm users.

Feature proposals like per-request token metrics logging represent potential future improvements in observability and performance tracking.

---

### Ollama 每日摘要 — 2026-12-20

#### 1. 今日要点

v0.40.25 版本引入 MLX runner 的重要增强，包括投机解码优化和 Mistral 5 (NemoChonk) 的初步支持。社区持续关注 Apple Silicon 和 AMD APU 平台上的性能回退问题，同时多个 PR 完善了开发者工具链。

#### 2. 版本发布与变更

**最新版本：v0.40.25**
- MLX runner 投机解码改进：验证节点后直接起草下一 block
- 新增 NemoChonk (Mistral 5) 支持，通过 `mlxrunner` 导入量化 trunk
- 修复 GGUF v1 文件解析（32位长度和维度读取）

**配置/API 更新：**
- `OLLAMA_READ_ONLY` 环境变量：拒绝状态变更请求，仅允许推理和只读操作
- `POST /api/v1/update/check` 端点：桌面应用版本检查

**文档修复：**
- 修正多处 API 和配置示例，移除 JSON 中的行内注释

#### 3. 新模型与硬件支持

**新模型：**
- **Mistral 5 (NemoChonk)** — MLX runner 量化 trunk 导入
- **Muse Glimmer 1.5** — 社区功能请求

**解析器改进：**
- `qwen3-coder` 工具调用解析优化
- `Gemma4Parser` 标签处理修复

#### 4. 性能与优化

**已合并改进：**
- 投机解码优化
- 模型加载性能提升
- 内存管理改进
- 上下文截断优化

**活跃问题：**
- 模型加载速度回退
- 内存泄漏风险

#### 5. 稳定性与回归

**已关闭：**
- Windows UI 加载状态问题
- 服务器启动超时

**活跃问题：**
- 冷模型加载性能下降
- MLX 缓存内存泄漏
- MacBook 兼容性
- AMD GPU 崩溃问题

#### 6. 应用开发者注意事项

**建议：**
- 生产环境设置 `OLLAMA_READ_ONLY=true`
- Linux 启用 `OLLAMA_PREFILL_CACHE=1`
- 桌面应用集成 `POST /api/v1/update/check`

**风险提示：**
- Apple Silicon MLX 内存问题
- AMD ROCm 稳定性风险
- 大模型动态加载延迟

**功能提议：**
- 令牌级性能指标监控（#19455） I notice several critical issues affecting large language model deployment and system stability. Apple Silicon MLX users experience significant memory challenges with specific model configurations, particularly on memory-constrained machines. The proposed workaround involves strategically unloading models using `OLLAMA_KEEP_ALIVE=0` to mitigate memory pressure. AMD ROCm platform users face additional complications with the gemma4:31b model, which crashes on gfx1150 (Radeon 890M), recommending platform version pinning. High-throughput servers encounter notable model loading performance regressions, especially when dynamically swapping large mixture-of-experts models.

Potential innovations include implementing per-request token metrics logging, which would provide native performance insights without requiring custom instrumentation.
</think>


## Ollama 每日摘要 — 2026-12-20

---

### 1. 今日要点

Ollama 发布 **v0.40.25**，MLX runner 带来投机解码增强，并初步支持 Mistral 5（NemoChonk），可通过量化 trunk 导入。社区正在积极反馈 Apple Silicon 和 AMD APU 上的模型加载速度回退和内存管理问题，同时多个 PR 落地，改善了开发者体验、文档、CLI 工具和系统镜像处理。

---

### 2. 版本发布与重大变更

| 版本 | 变更摘要 | PR |
|---------|----------------|-----|
| **v0.40.25** | MLX runner：投机解码现已在单一验证节点后起草下一 block。新增 NemoChonk (Mistral 5) 支持，通过 `mlxrunner` 支持量化 trunk 导入。 | [#20590](https://github.com/ollama/ollama/pull/20590), [#20649](https://github.com/ollama/ollama/pull/20649) |

**Config/API 更新（今日合并）：**
- 新增环境变量 `OLLAMA_READ_ONLY`，拒绝状态变更请求（pull、push、create、copy、delete、blob upload、signout），仅允许推理、embeddings 和只读操作。 | [#20692](https://github.com/ollama/ollama/pull/20692)
- 新增端点 `POST /api/v1/update/check`，用于桌面应用的版本检查。 | [#20695](https://github.com/ollama/ollama/pull/20695)

**文档修复：** 修正了多处 API 和配置示例——尤其是聊天历史+工具示例中的 JSON 解析错误，移除了行内的 `//` 注释。 | [#20698](https://github.com/ollama/ollama/pull/20698)

---

### 3. 新模型与硬件支持

**新模型支持：**
- **Mistral 5 (NemoChonk)** — 通过 MLX runner 中的量化 trunk 导入新增支持。 | [#20649](https://github.com/ollama/ollama/pull/20649)
- **Muse Glimmer 1.5** — 功能请求已提交；社区表示关注。 | [#20679](https://github.com/ollama/ollama/issues/20679)

**解析器改进：**
- `qwen3-coder` 工具调用现可接受缺失 `<tool_call>` 起始标签的响应。 | [#19764](https://github.com/ollama/ollama/pull/19764)
- `Gemma4Parser` 现正确丢弃孤立的 `<channel|>` 闭合标签。 | [#19574](https://github.com/ollama/ollama/pull/19574)

**后端：**
- 修复 GGUF v1 解析以正确读取 32 位长度和维度（此前因读取 64 位导致 v1 文件解析失败）。 | [#20689](https://github.com/ollama/ollama/pull/20689)

---

### 4. 性能与优化

**进行中 / 已合并：**
| 领域 | 变更 | 参考 |
|------|--------|-----------|
| **投机解码** | MLX runner 在单一验证节点后起草下一 block（提升 Apple Silicon MLX 工作负载的吞吐）。 | [#20590](https://github.com/ollama/ollama/pull/20590) |
| **模型加载** | 新增 `OLLAMA_PREFILL_CACHE=1` 标志（Linux），在 llama-server 重载时复用 prompt 前缀，避免重复 prefill 开销。 | [#17953](https://github.com/ollama/ollama/pull/17953) |
| **内存管理** | 离散 GPU VRAM 驱逐时，现保护 CPU-only runner（修复了 GPU 内存压力下的虚假驱逐问题）。 | [#20313](https://github.com/ollama/ollama/pull/20313) |
| **上下文截断** | vision 模型在 prompt 截断时保留系统镜像。 | [#20059](https://github.com/ollama/ollama/pull/20059) |
| **CI 缓存** | 推送至 main 时填充共享的 Go 和 MLX 测试缓存。 | [#20591](https://github.com/ollama/ollama/pull/20591) |

**性能问题调查中：**
| 问题 | 详情 | 严重度 |
|-------|--------|----------|
| **冷启动模型加载回退** | `qwen3.5:122b-a10b`（81.4 GB GGUF）加载时间从 ~20–29 s（v0.40.19）翻倍至 ~50–51 s（v0.40.21）。已在 DGX Spark 上使用 direct-IO loader 复现。 | 高 |
| **MLX 前缀缓存内存泄漏** | M5 Ultra 256 GB 上 `qwen3.8-flash-next:125b-mlx` 每条不同 prompt 增长约 0.6 GiB；分页缓存条目永不驱逐。 | 高 |

---

### 5. 稳定性与回归

**已关闭（今日解决）：**
| 问题 | 摘要 | 解决方案 |
|-------|---------|------------|
| [#13377](https://github.com/ollama/ollama/issues/13377) | 设置 `OLLAMA_HOST` 时 Windows 桌面 UI 卡在加载状态 | 已关闭 |
| [#18123](https://github.com/ollama/ollama/issues/18123) | 回归：等待 llama-server 启动超时（virtio-gpu，DRM 原生上下文） | 已关闭 — 在 0.32.10 回归，已由 0.40.x 修复 |

**开放中（活跃 Bug）：**
| 问题 | 摘要 | 严重度 |
|-------|---------|----------|
| [#20219](https://github.com/ollama/ollama/issues/20219) | **冷启动模型加载 2× 变慢**（v0.40.21 vs v0.40.19，direct-IO loader，DGX Spark） | **严重** |
| [#19891](https://github.com/ollama/ollama/issues/19891) | **MLX 前缀缓存泄漏** — 0.6 GiB/条 prompt，永不在 Apple Silicon 上驱逐 | **高** |
| [#20669](https://github.com/ollama/ollama/issues/20669) | 最近更新后 `qwen3.8:27b-mlx` 在 24 GB MacBook（M5 Pro / M2 Air）上无法运行 | **高** |
| [#20691](https://github.com/ollama/ollama/issues/20691) | `gemma4:31b` 在 AMD Radeon 890M（gfx1150，ROCm）上 SIGSEGV 崩溃 | **高** |
| [#20435](https://github.com/ollama/ollama/issues/20435) | AMD APU（Radeon 890M，32 GB 共享内存）无可强制执行的统一物理内存预算 | 中 |
| [#19623](https://github.com/ollama/ollama/issues/19623) | 压缩操作保留摘要结果但无匹配调用——导致"no matching call"错误 | 中 |

---

### 6. 对应用开发者的影响

**✅ 已落地的改进，可以直接使用：**
- 若运行公开暴露的 Ollama 监听器，可设置 `OLLAMA_READ_ONLY=true` 以在无需外部代理的情况下禁用模型管理操作。
- 在 Linux 上设置 `OLLAMA_PREFILL_CACHE=1`，可减少具有相同系统 prompt 和工具定义的重复 agent 请求延迟。
- 在桌面集成应用中使用 `POST /api/v1/update/check` 来展示版本更新通知。
- 更新的文档示例现已可直接复制粘贴使用。

**⚠️ 需要规划应对的活跃风险：**
- **Apple Silicon MLX 用户：** 在内存受限机器上避免对 `qwen3.8-flash-next:125b-mlx` 使用长对话历史——缓存条目会泄漏。作为临时方案，可考虑 `OLLAMA_KEEP_ALIVE=0` 强制在请求间隔卸载模型。
- **AMD ROCm 用户：** `gemma4:31b` 在 gfx1150（Radeon 890M）上崩溃。在问题解决前避免此组合，或回退到较旧版本的 Ollama。
- **高吞吐服务：** v0.40.21+ 的冷启动模型加载回退会显著影响频繁加载/卸载大型 MoE 模型（如 `qwen3.5:122b`）的服务。如依赖动态模型切换，请监控加载时间。

**🔮值得关注的功能提议：**
- Per-request token metrics logging 提案（[#19455](https://github.com/ollama/ollama/issues/19455)）——若落地，运维人员将无需自定义插桩即可获得原生 prompt 处理吞吐和缓存 token 比例的可视性。

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

<think>The user wants me to translate an English technical report about LiteLLM into Simplified Chinese. Let me go through it carefully:

1. This is a GitHub daily digest for the LiteLLM project
2. I need to preserve the exact Markdown structure including tables, headings, lists, etc.
3. I should not translate URLs, issue numbers, version tags, repository names, file paths, or API identifiers
4. I should use natural technical Chinese register
5. Output ONLY the translation, no preamble or explanation

Let me translate section by section:

**Title**: "LiteLLM Daily Digest — 2026-12-20" → "LiteLLM 每日简报 — 2026-12-20"

**Section 1: Today's Highlights**
- v1.114.2 released with cosign verification instructions → v1.114.2 发布，新增 cosign 签名验证说明
- LiteLLM v1.114.2 → 保持不变
- Active Issues (51 total, top 30 shown) → 活跃 Issue（共计 51 条，展示前 30 条）
- Several LLM translation bugs → 多项 LLM 翻译层 bug（工具丢失、严格模式、reasoning_effort 等）
- A2A protocol implementation issues → A2A 协议实现问题（线缆格式版本不匹配、JSON-RPC 错误处理）
- MCP server configuration bugs → MCP 服务器配置 bug
- Health probe causing context eviction → 健康检查导致上下文驱逐
- Spend/budget issues → 费用与预算问题
- Observability/OTel issues → 可观测性与 OTel 问题
- New provider requests (Maple Proxy) → 新增 provider 请求（Maple Proxy）


- Rate limit and AttributeError issues → 速率限制与 AttributeError 问题

The Active Pull Requests section shows 500 total items with 20 displayed. The main development work includes cloud agent discovery across AWS, Azure, and GCP platforms, team management deadlock fixes, UI improvements for MCP server sharing, and scan process management optimizations. I'll translate the rest of the digest following these same principles.

For the releases section, v1.114.2 introduces cosign verification support for the container image. A critical migration issue affects Vertex AI users upgrading to v1.114.1, causing AttributeError failures related to async iteration and 429 rate limit errors—this is resolved in v1.114.2. The Maple Proxy provider is being requested as a new OpenAI-compatible integration, which would support enclave-attested local deployments. The router startup optimization addresses performance issues with model discovery and key indexing. #59820**: Bedrock Converse 在交错流中发出重复的 toolResult ID
- [#44814](https://github.com/BerriAI/litellm/issues/44814): LLM 翻译 | `reasoning_effort` 向 Gemini/Gemma-4 发送错误的预算（模型拒绝）
- [#44392](https://github.com/BerriAI/litellm/issues/44392): LLM 翻译 | 流式工具调用名称/ID 仅从最后一个片段重建
- [#49867](https://github.com/BerriAI/litellm/issues/49867): Agent 网关 | A2A 端点转发 0.3 线缆名称给 1.0 代理 → 完全拒绝
- [#49869](https://github.com/BerriAI/litellm/issues/49869): Agent 网关 | A2A JSON-RPC 错误返回 HTTP 400，破坏符合规范的客户端
- [#52517](https://github.com/BerriAI/litellm/issues/52517): 支出/预算 | 通话后拒绝消除已知提供商成本，报告 `$0`
- [#58561](https://github.com/BerriAI/litellm/issues/58561): 支出/预算 | `/model/new` 静默删除 `model_info` 定价 → 按 `$0` 计费
- [#59778](https://github.com/BerriAI/litellm/issues/59778): 平台 | 路由器启动 O(n²)（部署 × 成本图大小）

## 5. 对应用开发者的影响

如果使用 JSON 定义的提供商或通过目录路由工具，工具可能无法真正到达模型。P1 漏洞（[#48145](https://github.com/BerriAI/litellm/issues/48145)）会在非目录模型上静默丢弃它们——如果依赖工具使用，添加显式请求验证。

在将 A2A 1.0 客户端连接到 LiteLLM 代理时，由于线缆格式和 HTTP 状态错误（[#49867](https://github.com/BerriAI/litellm/issues/49867)、[#49869](https://github.com/BerriAI/litellm/issues/49869)），除 `message/send` 和 `message/stream` 外的所有内容都会被完全拒绝。在修复上线前，坚持使用这两种方法或通过版本检查进行限制。

9-PR 云发现管道（AWS AgentCore、Azure Foundry、GCP）功能完整且正在审查中。运行多云部署时，LiteLLM 将能够自动注册发现的代理——计划配置以包含云身份绑定。

两个漏洞（[#52517](https://github.com/BerriAI/litellm/issues/52517)、[#58561](https://github.com/BerriAI/litellm/issues/58561)）导致代理报告 `$0` 成本。在解决这些问题之前，如果费用治理至关重要，请使用独立的客户端费用核算。

对于具有 200K 以上上下文窗口的模型，现有健康检查实现可能会驱逐 KV 缓存状态。在修复上线之前，考虑不发出推理调用的存活检查（例如数据库 ping、不涉及模型路由的 `/health`）。
</think>


# LiteLLM 每日简报 — 2026-12-20

## 1. 今日要点

LiteLLM v1.114.2 发布，新增 cosign 签名验证支持。与此同时，社区持续报告一批 LLM 翻译层边缘 case——尤其是工具传递、严格模式强制执行，以及 Anthropic→OpenAI 标志翻译等问题。一个大型新功能分支（9+ PR）正在落地云端 Agent 发现功能，支持 AWS、Azure 和 GCP，使代理能够从云运行时自动发现并注册 Agent。

---

## 2. 版本发布与破坏性变更

| 版本 | 变更 | 说明 |
|---------|--------|-------|
| **v1.114.2** | 补丁版本 | 新增 cosign 签名验证；[`ghcr.io/berriai/litellm:v1.114.2`](https://github.com/BerriAI/litellm/releases/tag/v1.114.2) |

**迁移注意事项：**
- Issue [#59922](https://github.com/BerriAI/litellm/issues/59922)：从 v1.114.1 升级到 v1.114.2 时，Vertex AI 用户可能出现 `AttributeError: 'NoneType' object has no attribute '__aiter__'`；建议升级至 v1.114.2。

---

## 3. 新模型与硬件支持

| Provider / Model | 支持类型 | Issue/PR |
|------------------|--------------|----------|
| **Maple Proxy** | 新增 provider 请求（OpenAI 兼容） | [#58962](https://github.com/BerriAI/litellm/issues/58962) — 支持 `maple/<model>` 前缀，用于飞地认证本地部署 |

过去 24 小时内无新模型加入；当前工作重心仍是现有集成的 provider 对等性和 bug 修复。

---

## 4. 性能与优化

| 领域 | 变更 | 影响 | PR/Issue |
|------|--------|--------|----------|
| **Router 启动** | `find_key` 每次 `register_model` 后重建大小写不敏感的索引（O(deployments × model_cost 大小)） | 大规模部署时启动缓慢 | [#59778](https://github.com/BerriAI/litellm/issues/59778) — 修复进行中 |
| **云端 Agent 发现** | 扫描进程在独立 OS 进程中运行，与模型流量隔离 | 不影响推理延迟 | [#59107](https://github.com/BerriAI/litellm/pull/59107) |
| **云端 Agent 发现** | 扫描受内存和墙钟时间限制；始终清理 | 资源边界可预期 | [#59100](https://github.com/BerriAI/litellm/pull/59100) |
| **并发团队创建** | 共享 user 行上的死锁修复 | 批量团队配置期间消除偶发 500 错误 | [#60038](https://github.com/BerriAI/litellm/pull/60038) |

---

## 5. 稳定性与回归问题

> **P1 — 当前影响用户**

| Issue | 严重性 | 描述 | 临时方案 | 修复 PR？ |
|-------|----------|-------------|------------|---------|
| [#48145](https://github.com/BerriAI/litellm/issues/48145) | **P1** | JSON 定义的 openai-like providers 在模型不在目录中时丢失 `tools`（v1.81→v1.106 的回归） | 显式定义为 `openai/` 并配 custom base URL | 无 |
| [#59922](https://github.com/BerriAI/litellm/issues/59922) | **P1** | v1.114.1 AttributeError `__aiter__` + Vertex AI 429 升级后触发 | 升级至 v1.114.2 | v1.114.2 中已修复 |
| [#49930](https://github.com/BerriAI/litellm/issues/49930) | **P2** | 健康检查在接近 262K token 限制时驱逐长会话上下文 | 禁用健康检查或降低频率 | 无 |

> **P2 — 中等影响**

| Issue | 领域 | 描述 |
|-------|---------|-------------|
| [#44979](https://github.com/BerriAI/litellm/issues/44979) | LLM 翻译 | Anthropic → OpenAI 翻译时丢弃 `tool_result.is_error` |
| [#51230](https://github.com/BerriAI/litellm/issues/51230) | LLM 翻译 | Anthropic 目标上静默丢弃 `function.strict: true` |
| [#59820](https://github.com/BerriAI/litellm/issues/59820) | LLM 翻译 | Bedrock Converse 在交错流中发出重复的 toolResult ID |
| [#44814](https://github.com/BerriAI/litellm/issues/44814) | LLM 翻译 | `reasoning_effort` 向 Gemini/Gemma-4 发送错误的预算（模型拒绝） |
| [#44392](https://github.com/BerriAI/litellm/issues/44392) | LLM 翻译 | 流式工具调用名称/ID 仅从最后一个片段重建 |
| [#49867](https://github.com/BerriAI/litellm/issues/49867) | Agent 网关 | A2A 端点转发 0.3 线缆格式名称给 1.0 代理 → 完全拒绝 |
| [#49869](https://github.com/BerriAI/litellm/issues/49869) | Agent 网关 | A2A JSON-RPC 错误返回 HTTP 400，破坏符合规范的客户端 |
| [#52517](https://github.com/BerriAI/litellm/issues/52517) | 费用/预算 | 通话后拒绝消除已知 provider 成本，报告 `$0` |
| [#58561](https://github.com/BerriAI/litellm/issues/58561) | 费用/预算 | `/model/new` 静默删除 `model_info` 定价 → 按 `$0` 计费 |
| [#59778](https://github.com/BerriAI/litellm/issues/59778) | 平台 | Router 启动 O(n²)（部署数 × cost map 大小） |

---

## 6. 对应用开发者的实际影响

1. **工具调用可靠性因 provider 而异。** 如果使用 JSON 定义的 providers 或通过目录路由工具，务必验证 `tools` 是否真正到达模型。P1 bug（[#48145](https://github.com/BerriAI/litellm/issues/48145)）会在非目录模型上静默丢弃工具——如依赖工具调用，请添加显式请求校验。

2. **A2A Agent 需要协议版本对齐。** 如果用 A2A 1.0 客户端对接 LiteLLM proxy，由于线缆格式和 HTTP 状态 bug（[#49867](https://github.com/BerriAI/litellm/issues/49867)、[#49869](https://github.com/BerriAI/litellm/issues/49869)），除 `message/send` 和 `message/stream` 外的所有请求都会被完全拒绝。修复上线前，请仅使用这两种方法或前置版本检查。

3. **云端 Agent 发现日趋成熟。** 9 个 PR 的云发现管道（AWS AgentCore、Azure Foundry、GCP）功能已完整，正在 review 中。如果你运行多云部署，这将允许 LiteLLM 自动注册发现的 Agent——请提前规划包含云身份绑定的配置。

4. **预算追踪存在静默失败模式。** 两个 bug（[#52517](https://github.com/BerriAI/litellm/issues/52517)、[#58561](https://github.com/BerriAI/litellm/issues/58561)）导致 proxy 在本应成功的调用上报告 `$0` 费用。如果费用治理是关键需求，请在修复前接入独立的客户端计费逻辑。

5. **健康检查对长上下文会话有危害。** 在 200K+ 上下文窗口的模型上，现有健康检查实现可能驱逐 KV 缓存状态。修复上线前，请考虑不触发推理的健康检查方式（如数据库 ping、绕过模型路由的 `/health`）。

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

<think>The user wants me to translate an English technical report (a digest) into Simplified Chinese. The rules are clear:
- Output ONLY the translation, no preamble or explanation
- Preserve the Markdown structure exactly
- Keep URLs, numbers, dates, code spans, file paths, API identifiers as-is
- Keep issue/PR references like #12345 as-is
- Use natural technical Chinese register

Let me translate this carefully, section by section.

Key terminology to use consistently:
- "digest" - 文摘/技术周报
- "releases" - 发布
- "breaking changes" - 重大变更
- "regression" - 回归（缺陷）
- "landed/merged" - 已合并
- "t/s" - tokens/s or tokens/秒
- "MoE" - MoE（混合专家）
- "vision model" - 视觉模型
- "context window" - 上下文窗口
- "llama.cpp" - 保持不变
- "ROCm" - 保持不变
- "Metal" - 保持不变
- "GGUF" - 保持不变
- "fine-tuning" - 微调
- "DPO/ORPO/KTO" - 保持不变（训练方法名）
- "tool_calls" - 保持不变
- "binary scan" - 二进制扫描
- "cold-start" - 冷启动
- "runtime" - 运行时
- "kernel" - 内核
- "agentic" - Agent 式/自主智能体
- "benchmarking" - 基准测试
- "prebuilt" - 预编译版本
- "Vulkan" - 保持不变
- "RDNA4" - 保持不变
- "Apple Silicon" - 保持不变

Let me translate:
</think>


# Unsloth 技术文摘 — 2026-12-20

## 1. 今日要闻

Unsloth v0.1.939-beta 正式支持 **Meta Muse Glimmer 1.5**，这是一款 30B 视觉模型，上下文窗口可达 100 万+ token，同时带来了 **Mistral 5 NemoChonk Nano**（95B MoE / 活跃参数 6.7B）。基础设施层面，一项重大 PR（#24613）将所有二进制扫描和探测统一收敛到单一 `binary_scan` 路径，消除了每次库加载时的冗余读取；此外 Linux Strix Halo（gfx1151）上现在保留 ROCm llama.cpp 预编译版本，不再回退到 Vulkan。与此同时，社区正在积极排查 Qwen4-35B-A3B 在更新后于 AMD 和 NVIDIA GPU 上出现的大面积速度回归问题。

---

## 2. 发布与重大变更

| 版本 | 变更内容 | 链接 |
|---------|--------|------|
| **v0.1.939-beta** | 支持 Muse Glimmer 1.5（30B 视觉模型，1M+ ctx）；支持 Mistral 5 NemoChonk Nano（95B MoE，活跃参数 6.7B） | [Release](https://unsloth.ai/docs/models/muse-glimmer) |

过去 24 小时内**无重大配置或 API 变更**。durable-run 竞态修复（#24608 / #24606）解决了并发消息发送时静默回退到旧版流式输出的问题，避免了运行状态不一致。

---

## 3. 新模型与硬件支持

| 模型 / 架构 | 格式 | 后端 | 说明 |
|---|---|---|---|
| **Meta Muse Glimmer 1.5**（30B） | Unsloth / GGUF | CUDA / ROCm / Metal / CPU | 视觉模型，上下文窗口 1M+ token |
| **Mistral 5 NemoChonk Nano**（95B MoE） | Unsloth / GGUF | CUDA / ROCm / CPU | 活跃参数 6.7B |
| **Qwen4-35B-A3B-MLX**（qwen4_moe） | MLX（4-bit） | Apple Silicon / Metal | MLX 运行时现已支持 `qwen4_moe` 架构（#21543，已关闭） |
| **Radeon AI PRO R9700**（gfx1201） | GGUF | ROCm（Linux） | llama.cpp 挂起问题已修复；Strix Halo（gfx1151）Linux 版按 #24612 保留 ROCm 预编译版本 |
| **Inkling 2** | GGUF | Metal | #24213 正在修复 decode attention 回退到 CPU 的问题 |

---

## 4. 性能与优化

### 已合并
- **#24613** — *binary_scan 统一化*：所有库探测和标记读取现在经由单一扫描器处理，带有按二进制版本缓存机制。消除了每次加载周期中的 O(n) 冗余读取。对**冷启动延迟影响显著**。
- **#24612** — Strix Halo（gfx1151）Linux 保留 ROCm llama.cpp 预编译版本，不再强制使用 Vulkan。在当前预编译版本上实测更快。
- **#24525 / #24569** — 模型选择器支持任意边缘/角落拖拽调整大小；大小选项已在 Settings → Appearance 中以滑块形式暴露。
- **#24591** — `slerp` 变分噪声现对退化的 `(c, w)` 列逐列进行守卫，防止变分种子中出现 NaN / 除零。
- **#24589** — `mm_packing` 中的边界标签掩码现在对零长度文档进行守卫。

### 进行中 / 待处理
- **#24608 / #24606** — Durable-run 入场竞态：修复当 `userMessageId` 尚未持久化时静默回退到旧版流式输出的问题。
- **#24593** — Data Recipes 载荷中的嵌套 NumPy 数组现序列化为 JSON（修复 `Object of type ndarray is not JSON serializable`）。
- **#24585** — DPO/ORPO/KTO 训练现在保留 `tool_calls` 在 chosen/rejected 对中；此前两侧都使用相同文本训练 → 零损失。

### 量化数据

| 场景 | 优化前 | 优化后 | 问题 |
|---|---|---|---|
| Qwen4-35B-A3B（IQ3_XXS）在 RX 6800 XT 上 | 49 t/s | 18–20 t/s | #22854 — llama.cpp 回归 |
| Qwen4-35B-A3B 在 RTX 3060 上 | 70 t/s | 20 t/s | #22937 — 更新后回归 |
| Inkling 2 在 Metal 上（decode attention） | GPU | CPU 回退（慢 2×–5×） | #24213，自 llama.cpp b12966 起 |
| Muse Glimmer 1.5 AA 智能评分 | — | **31** | #24469 — 40B 以下开源权重排名第一 |

---

## 5. 稳定性与回归缺陷

| 严重度 | 问题 | 描述 | 状态 / 临时方案 |
|---|---|---|---|
| 🔴 **高** | #22854 | Qwen4-35B-A3B 在 RX 6800 XT 上速度下降 2.5×（llama.cpp 更新后） | 排查中 |
| 🔴 **高** | #22937 | RTX 3060 更新后速度下降 3.5×（70→20 t/s） | 排查中 |
| 🟠 **中** | #22062 | Qwen4-35B-A3B 使用 `--moe-cache-mib auto` 时输出垃圾 `'/////'`；16GB GPU 上上下文被误计算至 905k | 待处理 |
| 🟠 **中** | #24213 | Inkling 2 decode attention 在 Metal 上回退到 CPU（慢 2×–5×），自 b12966 起 | 待处理 |
| 🟠 **中** | #24172 | Windows + AMD：专家锁定到 RAM 后 Qwen4-35B-A3B 仅 13–34 t/s（应为 79 t/s） | 待处理 |
| 🟠 **中** | #24514 | Studio 安装程序在 nvidia-smi 截断非 ASCII 进程路径时抛出 `UnicodeDecodeError` | 已关闭 |
| 🟡 **低** | #21521 | 系统提示词中的 `{{$time}}` 强制每条消息重新处理完整提示 | 已关闭 |
| 🟡 **低** | #24518 | 二进制扫描器重构以减少冗余读取 | 已合并（#24613） |

**今日修复的 PR：** #24612、#24525、#24605、#24603、#24610、#24607、#24604、#24601、#17726。

---

## 6. 对应用开发者的启示

1. **视觉 Agent 有了更强力的本地方案。** Muse Glimmer 1.5 的 100 万+ token 上下文支持长代码库和多页截图处理，无需调用云端服务，适合文档密集型的编码与研究工作流，值得做基准测试。

2. **警惕 AMD RDNA4（gfx1201）上的 ROCm 回归。** 多项 issue（#22093、#21520、#24172）记录了 Radeon AI PRO R9700 在 Windows 和 Linux 下的挂起与低吞吐问题。Linux Strix Halo（gfx1151）路径现已稳定；gfx1201 支持仍在完善中。

3. **Inkling 2 在 Metal 上性能下降。** 自 llama.cpp b12966 起 decode attention 回退到 CPU，表明内核兼容性存在缺口。在 Apple Silicon 上运行 Inkling 2 时，修复上线前预计生成速度慢 2–5 倍。

4. **Durable-run 竞态问题已修复。** 若你依赖 Studio 的 chat-run API 实现多轮 Agent 式并发消息发送流程，旧的流式输出静默回退问题现已解决。请确认你的运行是否正确使用了 `POST /api/inference/chat-runs`。

5. **DPO/ORPO/KTO 微调现已正确处理 tool_calls。** 此前，仅在 tool_calls 存在差异的训练对会产生零损失。若你在微调具有工具调用能力的 Agent 模型，请重新审视可能受影响的已有对齐实验并重新运行。

6. **二进制扫描统一化改善冷启动。** `binary_scan` 重构（#24613）减少了模型加载期间的冗余库探测。在切换模型或同一会话使用多后端时，启动速度应有明显提升。

---

*数据来源：github.com/unslothai/unsloth — 2026-12-20*

</details>

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*
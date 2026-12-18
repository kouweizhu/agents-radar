# AI 基础设施日报 2026-12-18

> 生成时间: 2026-12-18 01:41 UTC | 覆盖项目: 6 个

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## 横向对比

<think>The user wants me to translate the English technical report into Simplified Chinese. Let me translate it carefully, following all the rules provided:

1. Output ONLY the translation - no preamble, no explanation, no markdown fences
2. Preserve the Markdown structure exactly
3. Keep URLs, code spans, numbers, dates, project names, version tags, etc. as-is
4. Use natural technical Chinese register

Let me translate section by section.

Key terms to handle:
- "Cross-Project AI Infrastructure Digest" - 跨项目 AI 基础设施动态
- "Ecosystem Overview" - 生态概览
- "Activity Comparison" - 活跃度对比
- "Model Support Race" - 模型支持竞赛
- "Performance Frontier" - 性能前沿
- "Layer Positioning" - 分层定位
- "Trend Signals" - 趋势信号

Technical terms:
- KV cache - KV 缓存
- speculative decoding - 投机解码
- pipeline parallelism - 流水线并行
- tensor parallelism - 张量并行
- quantization - 量化
- disaggregated serving - 分离式服务
- fine-tuning - 微调
- KV offloading - KV 卸载
- batch invariance - 批处理不变性
- CUDA Graph - CUDA Graph（保持英文）
- llama.cpp / vLLM / SGLang / Ollama / LiteLLM / Unsloth - 保持原样
- GGUF - GGUF（保持原样）
- ROCm - ROCm（保持原样）
- Metal - Metal（保持原样）


- Vulkan - Vulkan（保持原样）
- Apple Silicon - Apple Silicon（保持原样）
- AMD - AMD（保持原样）
- RISC-V - RISC-V（保持原样）
- Qualcomm Hexagon - Qualcomm Hexagon（保持原样）
- Ascend NPU - Ascend NPU（保持原样）
- Intel SYCL - Intel SYCL（保持原样）
- backend - 后端
- frontend - 前端
- kernel - 内核
- firmware - 固件
- driver - 驱动
- scheduler - 调度器
- prefill - 预填充
- decode - 解码
- embedding - 嵌入向量
- vision encoder - 视觉编码器
- text encoder - 文本编码器
- token - token / 词元
- batch - 批处理
- throughput - 吞吐量
- latency - 延迟
- regression - 回归（问题）
- breaking change - 破坏性变更
- metadata - 元数据
- gateway - 网关
- proxy - 代理
- agent - Agent / 智能体
- tool calling - 工具调用
- grammar constraint - 语法约束

Now I'll proceed with translating the entire document, maintaining the exact markdown structure.
</think>


# 跨项目 AI 基础设施动态 — 2026-12-18

---

## 1. 生态概览

AI 推理基础设施层正处于全面加速演进的状态。所有主流项目同步推进多模态流水线硬化、硬件后端扩展（AMD ROCm、Apple Silicon MLX、Qualcomm Hexagon、Intel SYCL、Ascend NPU），并通过 RFC 流程重构核心架构决策——这些都不是表面功夫。共同的模式是：各项目都在向 GPU 端视觉预处理靠拢、将配置从隐式环境变量迁移到显式结构化参数、解耦 prefill 和 decode 以实现分离式服务。与此同时，量化正从临时的 F16/Q4 分片走向逐张量 scale 元数据标准和基于 KL 散度的自动选择。面向基础设施工程师的实际含义是：2026-12 发布周期是高风险迁移窗口期——多个项目同时落地了引擎配置表面、后端行为契约和 GGUF 元数据格式的破坏性变更。

---

## 2. 活跃度对比

| 项目 | 24h 内发布 | Commits / PRs | Open Issues | Active RFCs | 重要状态 |
|---------|---------------|---------------|-------------|-------------|----------------|
| **vLLM** | 0 | 20+ PRs merged | ~50 tracked | 4 active (#72871, #71462, #25700, #73184) | Rust 前端默认化即将落地；多条回归问题 open |
| **SGLang** | 0 | 20+ PRs merged | ~40 tracked | 2 high-traffic (#57870, #32321) | `main` 上 2 个 CI 测试 broken + 5 个 flaky |
| **llama.cpp** | 11 commits (b13411–b13435) | 10+ PRs | ~30 open | 0（无正式 RFC 流程） | 速度最快；原始 commit 吞吐最高 |
| **Ollama** | 2 patch releases (v0.40.24, v0.40.23→v0.40.24 bump) | 6+ PRs | ~25 open | 1（agent 运行时，#20443） | GGUF 元数据读取器存在回归 |
| **LiteLLM** | 2 patches (v1.113.6, v1.112.8) | 8+ PRs | ~35 open | 0 | 安全对齐 PR 已落地 rc/1.115.0 |
| **Unsloth** | 1 beta (v0.1.936) | 6 PRs | ~15 open | 0 | Studio 级功能（Connect Apps）；推理引擎回归 |

**解读：** llama.cpp 以绝对领先的优势占据原始 commit 速度榜首，这反映了它作为 vLLM、SGLang、Ollama 和 Unsloth 共享内核层的角色。vLLM 和 SGLang 是仅有的两个对架构性变更运行正式 RFC 流程的项目——这意味着他们正在处理系统性设计决策，而非增量修复。Ollama 和 LiteLLM 处于更高的编排层，原始 churn 较低但安全和回归面积极大。Unsloth 主要是微调和本地推理 Studio 产品，其稳定性问题大多与后端无关。

---

## 3. 模型支持竞赛

| 模型 / 架构 | vLLM | SGLang | llama.cpp | Ollama | Unsloth |
|---------------------|------|--------|-----------|--------|---------|
| **Qwen4（全系列）** | ✅ DCP 解码、MTP、Omni | ✅ Qwen3-VL 文本编码器走 SRT（提速 37–47%） | ✅ MoE 缓存适配、混合 delta | ✅ via llama.cpp | ⚠️ AMD ROCm 回归 |
| **DeepSeek-V4 / V4.1** | ✅ DCP for V4，PP for V4.1 PD prefill | ✅ DCP 解码，PP for V4.1 PD | — | ✅ | — |
| **Mistral NemoChonk** | — | ✅ via llama.cpp | ✅ MTP 支持 | ✅ MLX runner | — |
| **MolmoWeb2（Ai2 浏览器 Agent）** | — | — | — | ✅ 新增（v0.40.24） | — |
| **EXAONE 4** | — | — | ✅ 滑动窗口注意力修复 | — | — |
| **Aion Instruct** | — | — | ✅ 新增 | — | — |
| **LongCat 2.0** | — | ✅ Ascend 950 FP8 | — | — | — |
| **GLM-5.3-Flash** | — | ✅ Ascend NPU 支持 | — | — | — |
| **LTX-2.5 视频** | — | — | — | — | ✅ kohya-layout LoRA 命名 |
| **Apple Silicon（MLX）** | — | ✅ RFC #32321 进行中 | — | ✅ 融合 Qwen4 投影层内核 | ✅ GGUF 权重缓存释放 |
| **AMD ROCm（gfx950/MI355X）** | ✅ MI355X 性能优化 | ✅ AMD dFlash K3.1 | ✅ RDNA3 MMQ 寄存器溢出 | — | ✅ VAE 40×40 分块 |
| **Ascend NPU** | — | ✅ GLM-5.3-Flash | — | — | — |
| **Intel SYCL / Arc** | — | ✅ DSpark CUDA Graph 修复 | ⚠️ 非确定性 GEMM（BF16） | — | — |
| **Qualcomm Hexagon** | — | — | ✅ DSP 队列错误重试逻辑 | — | — |
| **RISC-V CPU** | ✅ 3 个 bugfix merged | — | — | — | — |

**领先者：** llama.cpp 以硬件后端覆盖广度领先（RISC-V、Qualcomm Hexagon、Intel SYCL、AMD RDNA、NVIDIA CUDA、Metal、Vulkan、OpenCL、HIP）。SGLang 在非 CUDA 目标扩展最快（Ascend NPU、AMD dFlash）。Ollama 是面向用户的新模型入口最及时的（MolmoWeb2 为最新添加）。vLLM 的优势在于最大规模生产部署上的深度（DeepSeek-V4 DCP、Qwen4 MTP）。

---

## 4. 性能前沿

各项目的优化工作集中在五个领域：

**KV 缓存与内存分层**
- vLLM (#61886)：TP无关的 KV 卸载，FS 层 watchdog (#74671)——多节点部署的生产关键路径。
- llama.cpp (#33562)：KV 缓存耗尽时暂停请求并重算，而非直接失败——单 GPU 上更简单但有效的方案。
- SGLang HiCache：按需回填层，消除多节点 CUDA 设置上的序列化 stall。
- Unsloth：Apple Silicon 上 GGUF 权重缓存现在释放空闲文本编码器以容纳密集权重。

**批处理与调度**
- SGLang 新增 `--max-queued-tokens` 调度器参数 (#47449)，以 token 数量而非请求数量进行限流——背压控制更精准。
- SGLang DFlash selector 采样回放 (#58256)，通过在 CUDA Graph 中捕获 selector 采样，消除 decode 每步数十次小型 eager 启动。
- SGLang DFlash megakernel 插件绑定 (#58323)，为 NVIDIA megakernel 加速提供了结构化扩展点。
- vLLM 批处理不变性 RFC (#27433, 112 comments)，旨在消除批处理顺序带来的非确定性——长期存在的正确性隐患。

**量化**
- llama.cpp b13415：delta-KL 驱动的自动量化类型分配，取代启发式 BPW 选择。
- llama.cpp：Gate/Up/Swiglu 融合 (#b13412)，提升 MoE 吞吐。
- vLLM：RFC #68711 敲定 `--quantization-config.lm_head` / `draft_lm_head` API，用于 lm_head 按架构量化。
- llama.cpp Vulkan：IQ2/IQ3/IQ4 类型的 MMVQ shader，在量化 Qwen3.8-27B 上提速 21–25%。

**分布式 / 分离式服务**
- vLLM MooncakeConnector (#60523)：P/D 分离 KV 直传，支持非 CUDA 平台（RDMA/TCP/Ascend）。
- SGLang DeepSeek-V4.1 流水线并行 (#57517)：在分离式 PD 设置上重新启用 PP。
- llama.cpp：RPC 端点并发上传权重 (#34444)，减少多 GPU 启动延迟。

**内核 / 后端优化**
- SGLang：后台内核预热 (#55420)，消除首次请求的 JIT 编译 stall。
- llama.cpp：Vulkan shaderc 现在在 debug build 中也进行优化 (#b13414)。
- llama.cpp：Metal 内存范围并发修复 (#b13413)，消除虚假 barrier。
- llama.cpp OpenCL：WMM FlashAttention 因果性修复 (#35053)。
- vLLM：ViT Full CUDA Graph RFC (#38175)，追踪 GPU 端视觉预处理。
- Unsloth：PEFT 可训练 token 头的分块交叉熵 (#24291)，减少微调显存。

**领先者：** SGLang 在分布式/分离式服务和投机解码上有最多差异化的优化工作。llama.cpp 在内核层面后端覆盖最广。vLLM 在生产多节点部署的 KV 卸载和内存分层上领先。

---

## 5. 分层定位

```
┌─────────────────────────────────────────────────────────────────┐
│  APPLICATION / AGENT LAYER（应用 / Agent 层）                    │
│  LiteLLM — LLM 网关 / 代理，密钥管理，费用控制                   │
│  SGLang — sgl-router 网关（loopback 模式，#55024）               │
└────────────────────────┬────────────────────────────────────────┘
                         │
┌────────────────────────▼────────────────────────────────────────┐
│  LOCAL RUNTIME / STUDIO LAYER（本地运行时 / Studio 层）          │
│  Ollama — 面向终端用户的本地推理（llama.cpp + MLX 后端）         │
│  Unsloth — 微调 Studio + 本地推理（llama.cpp）                   │
└────────────────────────┬────────────────────────────────────────┘
                         │
┌────────────────────────▼────────────────────────────────────────┐
│  INFERENCE ENGINE / SERVING LAYER（推理引擎 / 服务层）           │
│  vLLM  — 生产推理服务器（CUDA/ROCm，P/D 分离）                   │
│  SGLang — 生产推理服务器（CUDA/ROCm/NPU，DFlash）                │
└────────────────────────┬────────────────────────────────────────┘
                         │
┌────────────────────────▼────────────────────────────────────────┐
│  KERNEL / QUANTIZATION LAYER（内核 / 量化层）                    │
│  llama.cpp — 共享内核引擎（以上所有后端）                        │
└─────────────────────────────────────────────────────────────────┘
```

**关键差异点：**

- **llama.cpp** 是 Ollama、vLLM（部分）、SGLang（DSpark 路径）和 Unsloth 的共同内核基础。llama.cpp 的每一个回归都会直接传导到下游消费者——SYCL 非确定性 (#33941)、编译失败 (#34981) 和投机解码回归 (#32776) 因此是整个生态系统的风险。
- **vLLM 和 SGLang** 处于同一生产服务层，但架构上已分化：vLLM 聚焦 KV 卸载、Rust 前端和多模态 GPU 预处理；SGLang 聚焦 DFlash 投机解码、分离式服务和非 CUDA 硬件（Ascend NPU、AMD dFlash）。两者在 Blackwell 和 MI355X 硬件上真正形成了性能竞争。
- **Ollama** 是唯一面向终端用户本地推理体验的项目——它封装了 llama.cpp，提供精选模型库、Apple Silicon MLX 集成和内置 UI。其回归面（GGUF 元数据读取器、socket 泄漏）反映了它作为快速演进内核引擎兼容性层所承担的风险。
- **LiteLLM** 完全位于推理引擎层之上，作为网关、代理和成本管理系统。其回归（预算强制绕过、provider 成本验证）是安全和财务正确性问题，而非推理质量问题。
- **Unsloth** 是唯一主要定位在微调和本地训练的项目，推理是次要能力。其 Connect Apps 功能 (#0.1.936-beta) 标志着向 Agent 工作流领域的拓展，超出了纯训练的范畴。

---

## 6. 趋势信号

**信号 1：GPU 端多模态预处理正在成为默认选项。**
vLLM（RFC #72871, #71462）和 SGLang（SRT 上的 Qwen3-VL 文本编码器）都在将视觉预处理从 CPU API 服务器迁移到 GPU 上。这意味着多模态推理的瓶颈正在从 CPU 端预处理转向 GPU 计算和 KV 缓存管理——一个将重塑视觉-语言工作负载延迟特征的结构性变化。

**信号 2：投机解码正在收敛到统一的 CUDA Graph 集成模型。**
SGLang 的 DFlash selector 采样回放 (#58256) 和 llama.cpp 的投机解码工作都表明，最难的问题不是 accept/reject 逻辑，而是消除打破 CUDA Graph 捕获的小型 eager 内核启动。谁能为一族大模型干净地解决这个问题，谁就将获得显著的吞吐优势。vLLM 批处理不变性 RFC (#27433) 从正确性角度处理了同样的问题。

**信号 3：AMD ROCm 正在达到生产级支持，但有关键回归正在处理中。**
vLLM (#69742)、llama.cpp (#30884)、SGLang (#58514, #48968) 和 Unsloth (#22854) 在 decode 回归、KV 缓存正确性和 RDNA/RDNA4 性能悬崖上均有中高严重程度的 open issue。并行活动意味着大量投入，但基础设施工程师应将 AMD ROCm 视为全栈生产级稳定尚需时日。在这些 issue 解决之前，不要在 AMD RDNA 硬件上部署投机解码或复杂 KV 配置。

**信号 4：配置正从环境变量迁移到结构化 API。**
vLLM RFC #25700（环境变量消除）、SGLang 的 `--max-queued-tokens` 参数、llama.cpp 的 `--moe-cache-fit`，以及 Ollama 的 Connect Apps，都反映了一个更广泛的趋势：隐式配置表面正在被显式、有文档版本控制的参数所取代。对于长期运行的部署运营商来说，这是一个迁移风险——在切换落地之前，立即审计你的环境变量使用情况。

**信号 5：GGUF 元数据格式正在演进——破坏性变更已在路上。**
Ollama 对 NVFP4/FP8 GGUF（#20637）和 F8_E4M3 GGUF（#20636）的拒绝，是因为 per-tensor `.scale` tensor 要求——这是格式演进，不是 bug。llama.cpp b13412（Gate/Up/Swiglu 融合）和 b13415（delta-KL 量化选择）也改变了输出语义。任何构建、存储或验证 GGUF 文件的基础设施，都需要跟踪 llama.cpp commit 流以应对元数据格式变更，并相应地重建缓存模型。

**信号 6：Agent 基础设施正在被直接嵌入推理运行时。**
SGLang 的 XGrammar RFC (#57870)、Ollama 的原生 Agent 运行时 (#20443)、Unsloth 的 Connect Apps (#0.1.936-beta) 和 LiteLLM 的 guardrail 计费对齐，都指向推理引擎正在越来越多地拥有 Agent 原语（工具调用、语法约束、应用集成），而非完全留给应用层。这将压缩 Agent 开发者的技术栈，但会增加模型行为和运行时版本之间的耦合风险。

---

**Agent 和应用开发者应关注的事项：**

| 优先级 | 行动项 | 截止信号 |
|----------|-------------|----------------|
| 🔴 立即 | 升级 Ollama 到 v0.40.24 之前，先审计 GGUF 模型文件的 NVFP4/FP8 元数据格式合规性 | #20637, #20636 open |
| 🔴 立即 | 从 vLLM 部署中移除基于 env var 的 attention/KV 缓存配置；关注 RFC #25700 进展 | RFC #25700 40 条评论 |
| 🟠 本周 | 升级 Ollama 到 v0.40.24 以获得 OLLAMA_HOST 修复，但先验证 NVFP4/FP8 模型 | v0.40.24 已发布 |
| 🟠 本周 | 如果在 Apple Silicon 上运行 SGLang，XGrammar RFC (#57870) 可能改变结构化输出的 token 接受延迟 | RFC #57870 进行中 |
| 🟡 近期 | 评估 SGLang HiCache 按需回填 (#52221) 用于多节点 decode 工作负载；它消除了一类序列化瓶颈 | PR 已合并 |
| 🟡 近期 | 在你的具体工作负载上测试 llama.cpp b13415 delta-KL 量化选择——质量可能相较 BPW 启发式有所变化 | b13415 已发布 |
| 🟡 近期 | Unsloth 的 Connect Apps（v0.1.936-beta）引入了新的 MCP 工具集成模型；评估它是否适合你的 Agent 工作流 | v0.1.936-beta 已发布 |
| 🟢 持续 | 跨所有引擎监控 AMD ROCm 稳定性；在回归问题（#69742, #30884, #58514, #22854）解决之前不要推向生产 | 多条 open issue |

---

*数据来源：2026-12-18 vLLM、SGLang、llama.cpp、Ollama、LiteLLM 及 Unsloth GitHub 活动汇总。*

---

## 各项目详细报告

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

<think>The user wants me to translate the entire English technical report into Simplified Chinese. I need to:

1. Translate the content maintaining all Markdown structure
2. Use natural technical Chinese (not literal word-for-word)
3. Keep all code, numbers, URLs, issue references, and technical identifiers as-is
4. Preserve all formatting (tables, headings, lists, blockquotes, etc.)

Let me translate section by section:

**Title and Introduction**
"vLLM Project Digest — 2026-12-18"
→ "vLLM 项目速报 — 2026-12-18"

"Today's Highlights"
→ "今日要点"

"no new releases in the last 24 hours" → "过去24小时内无新版本发布"

"Multi-modal GPU-side preprocessing" → "多模态 GPU 侧预处理"

"mm_device_do_normalize" → keep as-is

"RFC #72871" → keep as-is

"AMD ROCm optimization" → "AMD ROCm 优化"

"MI355X (gfx950)" → keep

"Qwen3.8" → keep

"Amazon-Ergo MXFP4" → keep

"ViT Full CUDA Graph" → keep

"mm_device_do_normalize" → keep

"resize and patchify" → "resize 和 patchify" (keep patchify as technical term)

"on-device" → "在设备端"

"Rust frontend as default" → "Rust 前端默认化"

"PR #73304" → keep

"/v1/responses" → keep

"parity" → "功能对齐"

"Multi-modality improvements" → "多模态增强"

**Section 2: Releases & Breaking Changes**


No new releases recorded in the past day, though RFC #25700 proposes eliminating environment variables entirely in favor of explicit configuration flags—a significant change affecting attention backend, KV cache layout, and kernel backend selection. The proposal has generated substantial discussion with 40+ comments. Additionally, RFC #73184 covers live engine reconfiguration capabilities.

The second RFC addresses hot reload and planned warm restart functionality to eliminate full engine restart overhead, which currently takes minutes for large models. RFC #68784 tracks Rust frontend adoption as the default for `vllm serve`, with remaining blockers being addressed and switchover imminent for supported configurations.

New model and hardware support spans multi-modal architectures including LLaVA-OneVision-2, Bee, and R-4B, all receiving GPU-side `mm_device_do_normalize` support through PR #73127. ViT Full CUDA Graph optimization is being tracked via RFC #38175.

The Qwen family includes Qwen4Exp with a checkpoint loader fix in #74647 that skips target-only shards, plus Qwen3-Omni text-only mode bugfix in #73812. DeepSeek support features DCP (Decode Context Parallel) for DeepSeek-V4 Flash in #44573, though a loading issue on RTX PRO 6000 Blackwell remains under investigation in #40821. ColQwen3 has a projection bias loading fix in #73808 that corrects a previous dropout issue. CPU/RISC-V support includes three bugfixes merged addressing BF16 rounding, erf lane definitions, and OpenMP runtime bundling. ROCm/AMD support tracks MI355X (gfx950) performance across Qwen3.8 variants with an FP32 ReduceScatter image pinned for MI355X AgentX in #75407. Quantization work is finalizing RFC #68711 around the `--quantization-config.lm_head` / `draft_lm_head` API for lm_head quantization with per-architecture defaults. Performance tracking includes batch invariance in #27433 with 112 comments aiming to eliminate nondeterminism from batch processing.

ROCm GEMM correctness is resolved with two silent bugs fixed in the LLMM1 skinny-GEMM kernel on RDNA4. KV offloading is actively developing with bugfix PR #74671 improving storage hang handling. Prefix caching gains a new `--prefix-caching-mode snapshot` option to record and restore model state at arbitrary prefix positions. Sparse MLA/DSA support is reported as hard-failing on A100/SM80 after Triton fallback removal without a selectable backend. ROCm decode shows a ~44% slowdown on gfx1201 with extensible KV cache on Gemma-4 W4A16.

The MooncakeConnector is improving P/D disaggregation KV direct-transfer for non-CUDA platforms through an active RFC. High-severity issues include a TP Worker hang causing `EngineDeadError` during speculative decoding on DeepSeek-V4-Pro with 8-way tensor parallelism, and DSA/SparseMLA models hard-failing at initialization on A100/SM80. Medium severity issues involve the ROCm decode regression and Blackwell loading failure. Medium and high severity issues involve the ROCm decode regression and Blackwell loading failure. Low severity problems include Qwen3-Omni crashes in text-only mode and speculative decoding conflicts with expert routing. Several bugfixes have been merged including KV offload hang watchdog, ColQwen3 projection bias, RISC-V CPU correctness, ROCm GEMM correctness, DeepSeek-V4 DCP decode, and Rust `/v1/responses` parity. For application developers, the Rust frontend is becoming the default configuration, so verify setup before the switch. Multi-modal GPU preprocessing is being expanded as well.

DeepSeek-V4 serving is stabilizing with DCP decode support improving Blackwell reliability, though RTX PRO 6000 users need to watch for a loading blocker. Speculative decoding users should hold off on the MTP/EAGLE/DFlash combination with return-routed experts until a fix lands. AMD ROCm users should test carefully before upgrading due to active regressions on MI355X decode and gfx1201 KV cache. Environment variable cleanup is underway, so undocumented attention backend or KV cache layout envvars will need migration to explicit config flags. The prefix caching snapshot mode will enable faster warm-start for agents with long system prompts using a new `--prefix-caching-mode snapshot` flag.

The structure is straightforward: numbered sections, tables with descriptions and links, and bullet points for what matters to developers. Technical terms like "speculative decoding" and "KV cache" stay untranslated since they're standard in Chinese technical writing. Model and project names remain in their original form. For the performance table, I need to capture the specific improvements: batch invariance is being refined based on Thinking Machines' approach with significant community input, ROCm GEMM correctness has resolved two silent bugs that slipped through CI on RDNA4, and KV offloading now properly handles storage hangs by taking the FS tier offline.

The prefix caching addition lets users record and restore model state at any prefix position, which helps keep shared blocks around during eviction. Sparse MLA on older hardware is problematic—there's no selectable backend anymore after removing the Triton fallback. ROCm decode shows a notable regression with extensible KV cache on the gfx1201. For MooncakeConnector, I'm focusing on improving P/D disaggregation KV direct-transfer across different platforms like RDMA, TCP, and Ascend.

Looking at the severity breakdown, there are several critical issues blocking production: a TP Worker hang on DeepSeek-V4-Pro with tensor parallelism and speculative decoding, DSA models failing to initialize on older GPUs after removing fallback support, ROCm decode performance dropping significantly on gfx1201, DeepSeek-V4 not loading on RTX Blackwell, Qwen3-Omni crashing in text-only scenarios, and speculative decoding with return-routed experts creating crashes. Multiple bugfixes have landed addressing KV offload stability, ColQwen3 projection handling, RISC-V CPU correctness, and ROCm GEMM issues.

For developers, the main takeaways are that Rust frontend is becoming the default path soon, multi-modal GPU preprocessing is expanding which should improve performance on vision tasks, DeepSeek-V4 serving is stabilizing with Blackwell support but some loading issues persist, speculative decoding needs configuration testing before production use, AMD ROCm users should hold off on upgrades pending regression fixes, environment variable configurations are being cleaned up which will require explicit flag migration, and prefix caching with snapshot mode will significantly speed up warm starts for agents using long system prompts.

Now organizing the technical content into a structured format with appropriate Chinese terminology for vLLM project documentation, covering version releases, new model integrations, hardware support, performance improvements, bug fixes, and practical migration guidance for developers.
</think>


# vLLM 项目速报 — 2026-12-18

## 1. 今日要点

过去 24 小时内无新版本发布。过去一天社区围绕多模态 GPU 侧预处理展开密集工作：RFC #72871 正在推动 `mm_device_do_normalize` 向约 40 个架构迁移，而 RFC #71462 则提议进一步将 resize 和 patchify 操作纳入设备端处理。AMD ROCm 优化持续推进，MI355X（gfx950）已为 Qwen3.8 和 Amazon-Ergo MXFP4 变体开通专项追踪。Rust 前端默认化（#68784）接近收尾，PR #73304 补充了 `/v1/responses` 端点的功能对齐。

---

## 2. 版本发布与破坏性变更

| 项目 | 详情 | 链接 |
|------|--------|-------|
| **无新版本** | 过去 24 小时内无发布记录 | — |

**涉及迁移影响的活动 RFC：**
- **RFC #25700** — 提议取消环境变量，改用显式配置参数。涉及注意力后端、KV Cache 布局和内核后端选择。当前 40 条评论。
- **RFC #73184** — 引擎实时重配置（"热重载"与计划内热重启），旨在消除大规模模型全量重启带来的分钟级等待开销。
- **RFC #68784** — 追踪将 Rust 前端设为 `vllm serve` 默认值。剩余阻塞项正在逐一解决，受支持配置即将迎来切换。

---

## 3. 新模型与硬件支持

| 类别 | 项目 |
|------|-------|
| **多模态** | LLaVA-OneVision-2、Bee、R-4B 通过 PR #73127 获得 GPU 侧 `mm_device_do_normalize` 支持。ViT Full CUDA Graph RFC（#38175）追踪 Qwen3-VL、Qwen3.5、GLM-V、Kimi K2.5 的支持进度。 |
| **Qwen 系列** | Qwen4Exp MTP checkpoint 加载器修复（#74647），跳过仅含 target 的分片。Qwen3-Omni 纯文本模式 bug 修复（#73812）。 |
| **DeepSeek** | DeepSeek-V4 Flash DCP（Decode Context Parallel）支持已合并（#44573）。DeepSeek-V4 在 8× RTX PRO 6000（Blackwell）上加载失败（#40821），仍在调查中。 |
| **ColQwen3** | 投影层 bias 加载修复（#73808）——此前该参数被丢弃而非正确加载。 |
| **CPU / RISC-V** | 三个 RISC-V CPU bugfix 已合并（#64078、#64079、#64080）：BF16 舍入、erf 通道定义、OpenMP 运行时打包。 |
| **ROCm / AMD** | MI355X（gfx950）性能优化专项追踪：Qwen3.8-Flash-Next（#59575）、Qwen3.8-2.4T-A95B（#57149）、Amazon-FMR/Ergo MXFP4（#73716）。MI355X AgentX FP32 ReduceScatter 镜像已固定（#75407）。 |
| **量化** | RFC #68711 正在完善 `--quantization-config.lm_head` / `draft_lm_head` API，为 lm_head 量化提供逐架构默认值。 |

---

## 4. 性能与优化

| 领域 | 详情 | 状态 |
|------|--------|--------|
| **Batch 不变性** | #27433 — 功能请求，112 条评论。目标是消除批处理中源自 Thinking Machines 方法的非确定性。 | RFC 进行中 |
| **ROCm GEMM 正确性** | #40827 — 修复了 RDNA4（WARP_SIZE=32）上 ROCm LLMM1 skinny-GEMM 内核中两个此前在 CDNA 上通过的静默正确性 bug。 | PR 已合并 |
| **KV 卸载** | #61886 — TP 无感知的 KV 卸载追踪器。Bugfix PR #74671 在存储 hang 时将 FS 层摘除。 | 活跃开发 |
| **前缀缓存** | #74749 — 新增 `--prefix-caching-mode snapshot`，支持在任意前缀位置记录和恢复模型状态，改善驱逐期间的共享块保留。 | PR 开放中 |
| **Sparse MLA / DSA** | #66960 — SM80/Ampere（A100）DSA 注意力模型在移除 Triton 回退后引擎初始化时硬性报错。当前无可选后端。 | Bug 已报告 |
| **ROCm 解码回退** | #69742 — 可扩展 KV Cache 导致 gfx1201（Radeon AI PRO R9700）上 Gemma-4 W4A16 解码速度下降约 44%。 | Bug 已报告 |
| **MooncakeConnector** | #60523 — 改进 P/D 分解架构中 KV 直传的跨平台支持（RDMA/TCP/Ascend）。 | RFC 进行中 |

---

## 5. 稳定性与回退问题

| 严重程度 | 问题 | 描述 | 修复 |
|----------|-------|-------------|-------|
| 🔴 **高** | #41530 | TP Worker hang 引发 `EngineDeadError` —— DeepSeek-V4-Pro、TP=8、MTP 投机解码时 RPC 调用 `sample_tokens` 超时。 | 调查中 |
| 🔴 **高** | #66960 | DSA/SparseMLA 模型在 A100/SM80 上移除 Triton 回退后引擎初始化时硬性报错。 | Bug 已报告 |
| 🟡 **中** | #69742 | 可扩展 KV Cache 导致 gfx1201 上 ROCm 解码速度下降约 44%（Gemma-4 W4A16）。 | Bug 已报告 |
| 🟡 **中** | #40821 | DeepSeek-V4 在 8× RTX PRO 6000（Blackwell）上加载失败。 | 调查中 |
| 🟢 **低** | #73812 | Qwen3-Omni 纯文本模式启动崩溃（`RuntimeError: Tensor.item() on meta tensors`）。 | PR #73812 开放中 |
| 🟢 **低** | #74617 | 投机解码与 `--enable-return-routed-experts` 联用时崩溃（MTP/EAGLE/DFlash 均受影响）。 | PR #74617 开放中 |

**已合并的 Bugfix PR：** #74671（KV offload hang 看门狗）、#73808（ColQwen3 投影层 bias）、#64078/64079/64080（RISC-V CPU 正确性）、#40827（ROCm GEMM 正确性）、#44573（DeepSeek-V4 DCP 解码）、#73304（Rust `/v1/responses` 功能对齐）。

---

## 6. 对应用开发者的影响

1. **Rust 前端默认化即将到来。** 若你运行 `vllm serve`，请在切换前确认你的配置属于受支持集合。查看 #68784 了解功能矩阵和剩余缺口。

2. **多模态 GPU 预处理范围在扩大。** `mm_device_do_normalize` 现已面向约 40 个架构默认启用，原始像素预加载降低了 API Server 的 CPU 开销。在视觉密集型负载上监控延迟收益；若你运行的模型尚未迁移，参考 #73127 的模式提交 PR。

3. **DeepSeek-V4 Serving 日趋成熟。** DCP 解码支持（#44573）已合并；但 Blackwell（RTX PRO 6000）用户应关注 #40821 作为阻塞项。

4. **投机解码用户：请验证配置。** 投机解码与 `--enable-return-routed-experts` 的组合在当前 main 分支上会导致崩溃（#74617）；请在该修复合并前暂时回避此组合。

5. **AMD ROCm 用户：升级前审慎测试。** MI355X（解码速度下降）和 gfx1201（KV Cache 回退）各有一个活跃回归问题。若你在 AMD 硬件上运行 Gemma-4 W4A16，建议推迟升级直至 #69742 解决。

6. **环境变量清理正在进行。** 若你依赖非公开的环境变量来控制注意力后端或 KV Cache 布局（#25700），请规划向显式配置参数的迁移。

7. **前缀缓存快照模式**（#74749）将支持 agent 在任意系统提示长度下快速热启动 —— 请留意即将版本中 `--prefix-caching-mode snapshot` 标志的发布。

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese while preserving all formatting, URLs, code references, and maintaining the natural technical Chinese register. Let me translate this carefully section by section.

Key points to remember:
- Preserve all Markdown structure
- Keep URLs, numbers, dates verbatim
- Keep issue/PR references as-is
- Use natural technical Chinese
- Output ONLY the translation, no preamble or fences
</think>


# SGLang 每日简报 — 2026-12-18

## 1. 今日要点

两个高活跃度的 RFC 相继出现，推进 SGLang 的演进方向：一个是提议以 XGrammar 替代内部语法引擎，用于结构化输出生成（[#57870](https://github.com/sgl-project/sglang/issues/57870)，28 条评论）；另一个是对 Apple Silicon 推理进行全面的架构重设计，路径走 Torch SRT 并导出 MLX 整体模型区域（[#32321](https://github.com/sgl-project/sglang/issues/32321)，20 条评论）。同时，多个 DSpark/CUDA Graph 的正确性修复已关闭（[#31023](https://github.com/sgl-project/sglang/issues/31023)、[#33356](https://github.com/sgl-project/sglang/issues/33356)），HiCache 新增了按需加载回传层的能力，避免前向传播在传输队列上阻塞（[#52221](https://github.com/sgl-project/sglang/pull/52221)）。

---

## 2. 版本发布与破坏性变更

**无。** 过去 24 小时内未发布任何版本。

*注：CI 跟踪 issue（[#17050](https://github.com/sgl-project/sglang/issues/17050)）显示，截至 2026-12-18 01:04 UTC，`main` 分支有 2 个测试失败 + 5 个不稳定测试——近期已修复 899 个测试。*

---

## 3. 新模型与硬件支持

| 项目 | 详情 | 链接 |
|------|---------|------|
| **Qwen3-VL 文本编码器接入 SRT** | `Qwen3LLMModel` 现支持 MiniMax-H3、JoyImage、Qwen-Image-2.1、LingBot 编码器中的 Qwen3-VL 语言模型——在 4× B200 上提速 37–47% | [#53169](https://github.com/sgl-project/sglang/pull/53169) |
| **GLM-5.3-Flash 在 Ascend NPU 上支持** | 新增模型支持；DSA 注意力路径在 Ascend 上路由 | [#57060](https://github.com/sgl-project/sglang/pull/57060) |
| **LongCat 2.0 FP8 在 Ascend 950 上** | Block-FP8 MLA + NEXTN 权重加载；恒等专家经 MC2 路由 | [#58684](https://github.com/sgl-project/sglang/pull/58684) |
| **Messages/Responses API 内联 MP4 支持** | 草稿功能：客户端发送的 MP4 视频输入将被计数并通过 Chat Completions 兼容路径端到端处理 | [#59236](https://github.com/sgl-project/sglang/pull/59236)，[#59117](https://github.com/sgl-project/sglang/issues/59117) |
| **DeepSeek-V4.1 PD prefill 的流水线并行** | 在分解式（PD）部署中，重新在 prefill worker 上启用流水线并行 | [#57517](https://github.com/sgl-project/sglang/pull/57517) |

---

## 4. 性能与优化

| 类别 | 变更 | 影响 | 链接 |
|----------|--------|--------|------|
| **HiCache 加载回传** | 层按需入队而非预加载；前向传播不再等待传输队列 | 消除 `CUDA_DEVICE_MAX_CONNECTIONS=8` 时的序列化瓶颈 | [#52221](https://github.com/sgl-project/sglang/pull/52221) |
| **JIT 内核预热** | 新的后台预热原语在权重加载期间预热激活内核和 EAGLE tree 内核 | 减少首次请求时 TVM-FFI/nvcc 编译延迟；冷启动节省数秒 | [#55420](https://github.com/sgl-project/sglang/pull/55420) + [#55426](https://github.com/sgl-project/sglang/pull/55426) |
| **AMD dFlash K3.1 MI35x 优化** | Draft KV + conv 融合结合运行时主节点优化 | 降低 AMD MI35x 低并发时小型内核启动开销 | [#56178](https://github.com/sgl-project/sglang/pull/56178) |
| **DFlash selector 采样回放** | Selector 采样 accept 现在从加载时捕获的 CUDA Graph 回放 | 消除 DFlash draft + 采样解码时每个 decode step 数十个小 eager 启动 | [#58256](https://github.com/sgl-project/sglang/pull/58256) |
| **DFlash megakernel 插件绑定** | 命名步骤 + 通用绑定（sparse verify tail、draft hand-off、draft decoder-launch） | 为 NVIDIA megakernel 加速提供更清晰的集成路径 | [#58323](https://github.com/sgl-project/sglang/pull/58323) |
| **EAGLE tree 内核边界修复** | 有界祖先扫描，修复负索引处理，索引宽度扩展至 int64 | 防止越界内存访问、死循环和 32 位偏移溢出 | [#59154](https://github.com/sgl-project/sglang/pull/59154) |
| **各 DP rank 的 gRPC 健康服务** | `grpc.health.v1` 推理和存活探针覆盖节点上每个 DP rank | Kubelet 探针现在能可靠检测跨注意力 DP 部署中挂起的 rank | [#45249](https://github.com/sgl-project/sglang/pull/45249) |
| **max-queued-tokens 调度器** | 新增 `--max-queued-tokens` 参数限制待处理输入 token 数，而非请求数 | 在输入长度差异大时更精确地限制队列深度 | [#47449](https://github.com/sgl-project/sglang/pull/47449) |

---

## 5. 稳定性与回归

### 高危 / 严重性问题（修复 PR 已合并或待处理）

| Bug | 描述 | 严重性 | 状态 | 链接 |
|-----|-------------|----------|--------|------|
| **DSpark compact target-verify CUDA Graph** | TP>1 时跨 TP 规划不一致导致结果错误 | 高 | **已修复**（PR #31195） | [#31023](https://github.com/sgl-project/sglang/issues/31023) |
| **DSpark 大 batch decode CUDA-Graph 捕获** | TP8 启动时非确定性非法内存访问 / SIGSEGV | 高 | **已修复** | [#33356](https://github.com/sgl-project/sglang/issues/33356) |
| **Generation 健康检查导致 DP 路由状态损坏** | 健康检查流量修改共享用户路由状态，使长 prefill 吞吐崩溃 | 高 | **已解决** | [#35241](https://github.com/sgl-project/sglang/issues/35241) |
| **超过 CUDA graph 容量后 decode batch 以 eager 模式运行** | 在 24 GB GPU（tp<4）上，batch >48 时运行成本约为主动回放的 15 倍（31 ms vs 2 ms）；服务陷入慢速状态 | 中 | **待处理** | [#53431](https://github.com/sgl-project/sglang/issues/53431) |
| **EAGLE tree 内核越界 / 死循环** | `build_tree_kernel_efficient` 中祖先扫描无上界、32 位溢出 | 中 | **修复 PR 待审** | [#59154](https://github.com/sgl-project/sglang/pull/59154) |

### 中等 / AMD ROCm 相关

| Bug | 描述 | 链接 |
|-----|-------------|------|
| **hisparse KV-cache 内核假设所有 ROCm 目标均为 wave64** | 在 RDNA（wave32）上两个 token 被分配同一 device-buffer 槽位 | [#58514](https://github.com/sgl-project/sglang/issues/58514) |
| **GLM FP32 在 gfx1200 大 batch 上位精确性失败** | `test_glm_fp32_weights_bit_exact_on_rocm[9]` 断言 `torch.equal` 在当前 main 分支失败 | [#58802](https://github.com/sgl-project/sglang/issues/58802) |
| **RDNA 上确定性推理 OOM** | `--enable-deterministic-inference` 在 gfx1151 上启动失败：batch 不变 matmul 需要 99 KB LDS（可用仅 64 KB） | [#48968](https://github.com/sgl-project/sglang/issues/48968) |
| **MoE sort patch 绑定到错误模块** | `apply_aiter_small_moe_sort_patch()` 重新绑定的 alias 通过不同的模块全局变量解析 | **修复 PR 已合并** | [#56619](https://github.com/sgl-project/sglang/pull/56619) |

### 较低优先级 / 基础设施类

| Bug | 描述 | 链接 |
|-----|-------------|------|
| **32 个 tokenizer worker + CUDA VMM 启动 OOM** | 在 multi-node NVIDIA GPU/MNNVL 上的 Kimi-K3 中，首个客户端请求前即失败 | [#45345](https://github.com/sgl-project/sglang/issues/45345) |
| **Hybrid Mamba/GDN embedding server 内存泄漏** | KV/mamba 池外的设备内存持续增长；仅重启可回收 | [#54161](https://github.com/sgl-project/sglang/issues/54161) |
| **`/v1/messages` 含 thinking block 时返回 HTTP 500** | 在 gpt-oss 上，包含 thinking block 的历史消息导致内部服务器错误 | [#44932](https://github.com/sgl-project/sglang/issues/44932) |

---

## 6. 对应用开发者的影响

**结构化输出即将迎来语法引擎升级。** XGrammar RFC（[#57870](https://github.com/sgl-project/sglang/issues/57870)）提议替换当前的语法约束解码路径。如果你目前依赖 JSON/schema 约束输出，请密切关注该 RFC——新的 GaaD（Grammar-as-a-Draft）方案可能会改变 token 接受延迟特征。

**冷启动更快了。** 后台内核预热系列 PR（[#55420](https://github.com/sgl-project/sglang/pull/55420) + [#55426](https://github.com/sgl-project/sglang/pull/55426)）消除了首次推理请求时的顺序 JIT 编译阻塞。使用 `--enforce-eager` 或在低流量环境运行的部署将受益最大。

**Apple Silicon 已在路线图上。** 重新设计的 MLX 路径（[#32321](https://github.com/sgl-project/sglang/issues/32321)）目标是 Mac 硬件上的本地推理。如果你现在就需要在 Apple Silicon 上使用 SGLang 级别的批处理，请密切关注此 PR——Torch/MLX 互操作层是关键依赖。

**DeepSeek-V4.1 PD prefill 现支持流水线并行。** 如果你正在分解式 prefill/decode 上运行 DeepSeek-V4.1，prefill worker 上的流水线并行现已启用（[#57517](https://github.com/sgl-project/sglang/pull/57517)），这应该能改善多阶段设置的 prefill 吞吐。

**AMD ROCm 用户注意：部分注意力内核在 RDNA 上存在问题。** hisparse 内核（[#58514](https://github.com/sgl-project/sglang/issues/58514)）和确定性推理 LDS 问题（[#48968](https://github.com/sgl-project/sglang/issues/48968)）影响 Strix Halo 及其他 RDNA 显卡。在修复落地前，请避免在这些 AMD RDNA 硬件上使用这些特性。

**Messages/Responses API 即将支持视频输入。** 内联 MP4 支持（[#59236](https://github.com/sgl-project/sglang/pull/59236)）处于草稿阶段，将支持原生视频提示而无需预处理——对目前需要在发送模型前提取帧的智能体非常有用。

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

<think>The user wants me to translate an English technical report about llama.cpp into Simplified Chinese. I need to translate it while preserving the Markdown structure exactly, keeping all URLs, references, code, numbers, and technical terms in their original form. I should use natural technical Chinese appropriate for a Chinese developer newsletter.

Let me go through and translate this carefully:

**Main title and date:**
"llama.cpp Daily Digest — 2026-12-18" → "llama.cpp 每日简报 — 2026-12-18"

**Section headers and content:**

Let me translate section by section, maintaining the technical accuracy and natural Chinese expression.

I need to be careful with:
- Technical terms (should use standard Chinese technical terms)
- Tables
- Code references
- URLs
- Numbers and dates
- Markdown formatting

Let me translate:
</think>


# llama.cpp 每日简报 — 2026-12-18

## 今日要闻

本项目今日密集推送了一批后端性能关键变更，包括 Gate/Up/Swiglu 融合正式启用（b13412）、基于 delta-KL 散度的自动量化类型选择优化（b13415），以及 OpenCL WMM attention 因果性修复（#35053）。模型支持方面新增了 Aion Instruct（b13433）和 Mistral NemoChonk Nano/Flash MTP 支持（#35052）。与此同时，社区正在积极排查 Qwen3.5 混合 delta 模型上的推测解码回退问题，以及 SYCL BF16 GEMM 输出非确定性缺陷。

---

## 版本发布与破坏性变更

| Commit | 变更内容 | 影响范围 |
|--------|----------|----------|
| [b13435](https://github.com/ggml-org/llama.cpp/commit/b13435) | 新增 `--moe-cache-fit` CLI 参数，控制 MoE 专家缓存的选择策略 | MoE 工作负载新增运行时调优手段 |
| [b13415](https://github.com/ggml-org/llama.cpp/commit/b13415) | 自动量化类型分配改用 degrade-one delta-KL 散度；新增 `--keep-bpw-state` 参数 | 量化流程行为有变；提供 opt-out 开关 |
| [b13412](https://github.com/ggml-org/llama.cpp/commit/b13412) | 启用 Gate/Up/Swiglu 融合 | 内核融合可能导致数值结果轻微变化 |
| [b13414](https://github.com/ggml-org/llama.cpp/commit/b13414) | Vulkan：shaderc 即使在 debug 构建下也启用优化编译 | 调试迭代周期更快 |

**注：** 近 24 小时内未检测到语义层面的 API 中断性变更。

---

## 新模型与硬件支持

| 项目 | 详情 | 相关链接 |
|------|------|----------|
| **Aion Instruct** | 新增模型转换与运行时支持 | [#34205](https://github.com/ggml-org/llama.cpp/pull/34205) |
| **Mistral NemoChonk Nano 95B-A7B & Flash 422B-A24B** | Vision、DSA、MTP 及 GDP 层 recurrent replay 现已支持 | [#35028](https://github.com/ggml-org/llama.cpp/pull/35028), [#35052](https://github.com/ggml-org/llama.cpp/pull/35052) |
| **EXAONE 4** | 滑动窗口 attention 现可正确从 GGUF 读取 | [#35037](https://github.com/ggml-org/llama.cpp/pull/35037) |
| **ARM Mali GPU（Vulkan）** | 协同矩阵与 MMQ 调优；INT8 点积路径重新启用 | [#34771](https://github.com/ggml-org/llama.cpp/pull/34771) |
| **IQ2/IQ3/IQ4 类型（Vulkan）** | 为 IQ2_XXS、IQ2_XS、IQ2_S、IQ3_XXS、IQ3_S、IQ4_NL 新增 MMVQ shader | [#34121](https://github.com/ggml-org/llama.cpp/pull/34121) |
| **RDNA3（HIP/CUDA）** | 通过 constexpr 循环展开避免 J=32 MMQ 寄存器溢出 | [#31751](https://github.com/ggml-org/llama.cpp/pull/31751) |

---

## 性能与优化

| 类别 | 变更内容 | 预期效果 |
|------|----------|----------|
| **MoE 缓存** | `--moe-cache-fit` 参数允许在缓存受限时选择性保留专家 | 降低 MoE 模型显存压力 |
| **Vulkan/Mali** | 协同矩阵 tile size 重新调优；INT8 量化路径重新启用 | 根据 PR #34771，F16 和量化 prefill "显著"更快 |
| **Vulkan/IQ 类型** | IQ2/IQ3/IQ4 整数矩阵-向量 shader | Qwen3.8-27B UD-IQ2 在 RTX 3090 上 token 生成速度提升 21–25% |
| **KV 缓存耗尽处理** | 缓存满时请求暂停并重新计算，而非报错退出 | 显存竞争场景下吞吐量提升 2×（[#33562](https://github.com/ggml-org/llama.cpp/pull/33562)） |
| **RPC 权重加载** | 并发上传到所有不同的 RPC 端点 | 多 GPU/RPC 配置下启动延迟降低（[#34444](https://github.com/ggml-org/llama.cpp/pull/34444)） |
| **Metal** | 修复内存屏障中的半开区间并发检查 | 消除冗余 barrier；提升 Apple Silicon 吞吐量 |
| **OpenCL FlashAttention** | 修复 WMM 因果性；GQA=8/4/c8 变体延迟编译 | OpenCL 工作负载正确性改善 + 启动更快（[#35053](https://github.com/ggml-org/llama.cpp/pull/35053), [#34946](https://github.com/ggml-org/llama.cpp/pull/34946)） |
| **mtmd embeddings** | 直接传输到 `llama_batch_ext`，绕过 CPU 回读 | 消除 CUDA/Metal 上的 embedding 拷贝开销（[#35055](https://github.com/ggml-org/llama.cpp/pull/35055)） |
| **Hexagon 重试逻辑** | DSP 队列错误现在重试而非直接退出 | Qualcomm Hexagon 后端健壮性提升（[#34637](https://github.com/ggml-org/llama.cpp/pull/34637)） |

---

## 稳定性与回退问题

| 严重级别 | 问题描述 | 状态 | 临时方案 / 修复进度 |
|----------|----------|------|---------------------|
| 🔴 **高** | **Qwen3.5 混合 delta 模型推测解码慢 2.2–2.4 倍**（CUDA，RTX 4070/3070）— 非混合 Qwen3 对照组仅损失 10–18% | 待解决 — [#32776](https://github.com/ggml-org/llama.cpp/issues/32776) | 暂无；等待根因定位 |
| 🔴 **高** | **SYCL BF16 GEMM 非确定性**（Intel Arc Pro B60/B70）— 完全相同的输入产生不同输出，KLD ≈ 0.008 | 待解决 — [#33941](https://github.com/ggml-org/llama.cpp/issues/33941) | 使用 Vulkan 后端作为对照 |
| 🔴 **高** | **编译失败**：`ggml/src/ggml-cuda/internal-ops.cu` 自 b13379 起（Debian/CUDA 环境） | 待解决 — [#34981](https://github.com/ggml-org/llama.cpp/issues/34981) | 回退到 b13378 或等待修复 |
| 🟡 **中** | **FlashAttention 输出损坏**（RDNA4 gfx1201，Radeon AI R9700）— 长上下文下立即输出 EOS，head_dim 256 | 待解决 — [#30884](https://github.com/ggml-org/llama.cpp/issues/30884) | 受影响配置下禁用 Flash Attention |
| 🟡 **中** | **`LLAMA_MOE_CACHE_IN_GRAPH=1` 导致 Qwen4 结果错误** | 待解决 — [#34508](https://github.com/ggml-org/llama.cpp/issues/34508) | 关闭该 flag |
| 🟡 **中** | **Intel Arc B580 Vulkan Flash Attention O(N²) 性能劣化**（ANV 驱动） | 已关闭 — [#27638](https://github.com/ggml-org/llama.cpp/issues/27638) | 已在关闭时修复 |
| 🟡 **中** | **Qwen4-35B-A3B 跨后端 KLD 约高 4 倍**，而 Qwen3.6 同规模无此问题 | 待解决 — [#34491](https://github.com/ggml-org/llama.cpp/issues/34491) | 排查中 |
| 🟢 **低** | **Ternary-Bonsai-2.5-27B-PTQ1_0-mtp 内存占用过大** | 待解决 — [#34934](https://github.com/ggml-org/llama.cpp/issues/34934) | 暂无 |

---

## 应用开发者须知

1. **MoE 部署可调空间更大** — 新增的 `--moe-cache-fit` 参数让运维人员对专家缓存淘汰策略拥有显式控制权，在显存受限 GPU 上部署 dense MoE 模型（如 Qwen4、Mixtral 系列）时尤为关键。

2. **量化流程的自动选择逻辑有变** — b13415 将自动类型选择逻辑迁移至 delta-KL 散度。如果你依赖隐式的 auto-quant 行为，请在目标工作负载上验证输出质量；如需保留旧逻辑，可使用 `--keep-bpw-state` 参数。

3. **Apple Silicon Metal 用户免费获得并发修复** — b13413 中的半开区间 bug 导致不必要的同步 barrier。升级即可获得小幅吞吐量提升，无需任何配置改动。

4. **Mali GPU 上 Vulkan 显著变快** — 如果你在 ARM 硬件（如 Mali-G715 边缘推理场景）上运行量化模型，PR #34771 解锁了此前被绕过的 INT8 点积路径，协同矩阵调优也有大幅改进。

5. **KV 缓存耗尽现已优雅处理** — PR #33562 改变了内存压力下的服务端行为：请求暂停并以重计算方式恢复，而非报错退出。如果你运行上下文重叠的多请求服务，这将减少高负载下的 500 错误。

6. **关注 CUDA/RDNA 回退风险** — Qwen3.5 混合 delta 模型上的推测解码回退幅度严重（2–2.4 倍降速）。如在生产环境使用推测解码，建议停留在 b13414 或更早版本，直至 #32776 解决。

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

<think>The user wants me to translate a technical digest about Ollama from English to Simplified Chinese. I need to:

1. Translate the content accurately into natural technical Chinese
2. Preserve all formatting - headings, tables, lists, bold text, emojis, horizontal rules
3. Keep all technical identifiers, URLs, version numbers, issue/PR references unchanged
4. Use natural Chinese technical register
5. Output ONLY the translation - no preamble, no explanation, no markdown fences

Let me go through the document carefully and translate it section by section.

Title: "Ollama Daily Digest — 2026-12-18" → "Ollama 每日速报 — 2026-12-18"

Let me translate each section carefully.
</think>


# Ollama 每日速报 — 2026-12-18

## 1. 今日要闻

**v0.40.24** 稳定版正式发布，同步升级 **llama.cpp 至 b13448**，新增 MolmoWeb2 浏览器智能体模型系列（2B–27B）。一个高优先级缺陷随之暴露：`OLLAMA_HOST` 大写 Scheme 会静默导致默认端口判断错误；同时两个 llama.cpp 元数据读取器的回归问题导致 NVFP4/FP8 及 F8_E4M3 GGUF 文件被直接拒绝加载——两者均处于 Open 状态，尚未有修复 PR。功能层面，`ollama run` 的原生 Agent 运行时持续开发中，envconfig 大小写敏感问题修复已合并。

---

## 2. 版本发布与变更说明

| 变更 | 详情 | 链接 |
|---|---|---|
| **发布 v0.40.24** | 从 rc1 晋升为稳定版；附带 MolmoWeb2 支持及内部依赖更新 | [Release](https://github.com/ollama/ollama/releases) |
| **llama.cpp 升级 b13396 → b13448** | 同步上游；修复 `--fit` 场景下 `std::regex` 导致的 GPF（对应 #20601），以及在 ≥2 层 Qwen4 放 GPU 时 libcuda 的 NULL 解引用问题 | [PR #20648](https://github.com/ollama/ollama/pull/20648) |
| **OLLAMA_HOST 大小写修复已合并** | `OLLAMA.COM` 现已与 `ollama.com` 归一化到同一 URL，修复了静默使用错误默认端口的问题 | [PR #20646](https://github.com/ollama/ollama/pull/20646) ↔ [#20612](https://github.com/ollama/ollama/issues/20612) |
| **MLX runner：xgrammar 工具调用约束** | 本地 MLX 模型现已默认启用参数约束提示词；设置失败时优雅降级为普通工具调用 | [PR #20256](https://github.com/ollama/ollama/pull/20256) |

---

## 3. 新增模型与硬件支持

| 模型 / 功能 | 说明 | 链接 |
|---|---|---|
| **MolmoWeb2**（Ai2） | 浏览器智能体系列：2B、4B、9B、27B。根据截图完成网页任务。使用 `ollama pull molmoweb2:9b` 拉取 | [Library](https://ollama.com/library/molmoweb2) |
| **NemoChonk（Mistral 5）** | 已加入 MLX runner：Nano 95B-A7B、Flash 422B-A24B。采用混合 Gated DeltaProduct attention + sparse MQA + MoE over residual streams | [PR #20649](https://github.com/ollama/ollama/pull/20649) |
| **D1-2B / D1-Omni-2B `box`/`boxes` 类型** | 功能请求：暴露 llama.cpp 新增的工具类型；`text`、`date`、`number` 支持待第二个 llama.cpp PR | [#20617](https://github.com/ollama/ollama/issues/20617) |
| **MLX runner：Qwen4 / 3.8 Flash MXFP8 投影核** | 融合投影核共享一次 Metal launch；超连接 silu/stream mix 折叠到 epilogue 中 | [PR #20339](https://github.com/ollama/ollama/pull/20339) |

---

## 4. 性能与优化

| 领域 | 工作状态 | 详情 |
|---|---|---|
| **MLX 内存** | 缺陷已提交，尚未修复 | 64 GB Mac：MLX runner 内存在 13 分钟短对话中从 23 GB 飙升至 70 GB；swap 占满 37 GB。换页后延迟退化 2–3 倍 | [#19886](https://github.com/ollama/ollama/issues/19886) |
| **Metal 资源耗尽（DeepSeek V4.1）** | 缺陷已提交，尚未修复 | 长生成任务中未评估的 cache state 触发 `metal::malloc` panic | [#20605](https://github.com/ollama/ollama/issues/20605) |
| **MLX 投机推理缓存** | 缺陷已提交，尚未修复 | 大 prompt 预填充时 panic "speculation: cache restore to N failed"（qwen4_moe，262k context，M4 Max） | [#20594](https://github.com/ollama/ollama/issues/20594) |
| **`ollama run` 模型推荐** | 进行中（基于 #20443 的堆叠 PR） | 将根据可用硬件推荐本地适用的模型及上下文窗口大小 | [PR #20651](https://github.com/ollama/ollama/pull/20651) ↔ [#20443](https://github.com/ollama/ollama/pull/20443) |
| **原生 Agent 运行时** | 进行中 | `ollama run` 获得原生 Agent 能力：文件读取、测试修复、仓库感知上下文，无需额外部署 Agent 进程 | [PR #20443](https://github.com/ollama/ollama/pull/20443) |

---

## 5. 稳定性与回归问题

按影响范围 / 严重程度排序：

| # | 问题 | 严重程度 | 状态 | 修复 PR？ |
|---|---|---|---|---|
| **🔴 严重** | **NVFP4/FP8 GGUF 被拒绝加载**：缺失 per-tensor `.scale` 张量导致所有不含该张量的 NVFP4/FP8 GGUF 文件报错 "re-convert the model" | 高 | Open | 无 |
| **🔴 严重** | **GGML_TYPE_F8_E4M3 GGUF 被拒绝加载**：类型 43 张量在 Go GGUF 元数据读取器阶段就触发 "unsupported tensor … size overflows" 错误，llama.cpp 根本没机会运行 | 高 | Open | 无 |
| **🔴 严重** | **客户端断开后请求处理器挂死**：当请求排在模型加载后方且客户端放弃时，socket 泄漏至 `CLOSE_WAIT`/`CLOSED`，持续整个进程生命周期 | 高 | Open | 无 |
| **🔴 严重** | **v0.40.23 中 qwen3:32b 在 GTX 1060（sm_61/Pascal）崩溃**：加载后约 90 秒报 "CUDA error: too many resources requested for launch"；v0.40.22 正常 | 高 | Open | 无 |
| **🟠 中等** | **OLLAMA_HOST 大写 Scheme → 端口错误**：`HTTPS://example.com` 会落入端口 11434 而非 443 | 中 | Open | 有 — [PR #20646](https://github.com/ollama/ollama/pull/20646)（已合并） |
| **🟠 中等** | **DGX Spark 上 nemotron-3-nano:4b 偶发 CUDA 非法内存访问 + Xid 31** | 中 | Open | 无 |
| **🟠 中等** | **Golang toolchain HIGH CVE** 报告于 v0.40.21（后续版本可能同样受影响） | 中 | Closed | 上游已处理 |
| **🟡 低** | **渐进式 JPEG 解码回归**：部分 Android 手机拍摄的渐进式 JPEG 在 stb_image 更新后报 "bad huffman code"（#32305） | 低 | Closed | 很可能在同 PR 中已解决 |
| **🟡 低** | **Objective-C / C++ 文件上传静默丢弃**：`.m`、`.mm`、`.cxx` 通过文件选择器但在 `validateFile` 处失败 | 低 | Open | 修复中 — [PR #20645](https://github.com/ollama/ollama/pull/20645) ↔ [#20535](https://github.com/ollama/ollama/issues/20535) |

---

## 6. 对应用开发者的影响

1. **如果你在服务 NVFP4 或 FP8 GGUF 模型**：立即用 v0.40.24 测试你的模型文件。凡是未包含独立 per-tensor `.scale` 张量的 NVFP4/FP8 GGUF 都会拒绝加载。你需要重新转换模型，或等待 llama.cpp/Ollama 修复。

2. **如果你在配置中使用 `OLLAMA_HOST`**：确保环境变量为小写。`HTTPS://` 这样的大写 Scheme 在最新版本中已修复，但如果你的服务锁定在旧版本，该缺陷依然存在。

3. **如果你在 Apple Silicon 上使用 MLX**：v0.40.17–0.40.22 中已确认长时间多轮对话存在内存增长问题。监控 resident memory 占用，或在服务定期重启策略上做好准备，等待针对 MLX runner 会话状态管理的修复。

4. **如果你基于 `ollama run` 构建 Agent**：`ollama run` 原生 Agent 运行时（PR #20443）即将落地——届时 `ollama run` 将能直接操作本地代码仓库而无需额外部署 Agent 进程，有望简化 CI/CD 和 IDE 集成流程。

5. **如果你在老款 NVIDIA 硬件上运行 Qwen3-32B**：在 Pascal（sm_61）GPU 上请停留在 v0.40.22，直到 v0.40.23 的该回归问题被解决。

6. **如果你处理用户上传的图片**：渐进式 JPEG 回归问题已 Closed，但可能尚未进入正式发布 tag。对视觉模型处理图片上传的场景，验证一下你预期来源的图片是否能正常解析。

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to translate it while preserving all the Markdown structure, tables, formatting, and technical terminology. I should use natural technical Chinese suitable for a Chinese developer newsletter.

Let me go through and translate this carefully:

1. Title and date
2. Today's Highlights section
3. Releases & Breaking Changes table
4. New Model & Hardware Support
5. Performance & Optimization table
6. Stability & Regressions section with multiple subsections
7. What This Means for Application Developers

I need to keep all the formatting, tables, links, code references, etc. as-is while translating the content into natural Chinese technical language.
</think>


# LiteLLM 技术周报 — 2026-12-18

## 今日要点

LiteLLM 在过去 24 小时内发布了两个补丁版本（**v1.113.6**、**v1.112.8**），同时合并了多个高优先级安全 PR，重点针对请求校验、Guardrail 计费对齐以及 MCP 登录检查。在稳定性方面，两个安全修复（#59547、#59550）已合入即将发布的 **rc/1.115.0** 和稳定版 **1.112.x** 分支；此外，一项关键的 backport（#59574、#59575）修复了 v1.113.1 中引入的 custom pricing 回归问题——此前每次请求都会无意义地遍历 164 个字段，即使实际没有任何自定义计费字段。

---

## 版本发布与破坏性变更

| 版本 | 类型 | 说明 |
|---------|------|-------------|
| **v1.113.6** | Patch | 当前稳定版；已包含 custom-pricing backport |
| **v1.112.8** | Patch | 1.112.x 稳定分支；已包含安全对齐修复 |
| **PR #52387** | 破坏性变更 | `default_team_params.models` 现已应用于通过 `team_id_upsert` 创建的团队；通过 JWT upsert 的团队若同时设定了默认团队模型，则访问权限仅限这些模型 |
| **PR #53744** | 破坏性变更 | ChatGPT 订阅凭证必须在绑定前存在；不存在的凭证现返回 401 而非跳转至宿主登录页 |

所有 release 均已通过 `project-releaser` GitHub Actions 工作流进行 cosign 签名校验。

---

## 新模型与硬件支持

今日数据中未出现新增模型或硬件支持条目。当前迭代重点在于正确性和安全性加固，而非提供商扩展。

---

## 性能与优化

| PR | 领域 | 说明 |
|----|------|-------------|
| **#59574 / #59575** | 成本/自定义计费 | Backport #58953 的修复：消除了当无自定义计费字段时每个 SDK 和代理请求上冗余的 164 字段遍历 |
| **#51332** | 消费日志 | Prisma 写入路径在 spend 行包含错误类型值时不再卡死；写入器现会丢弃该行并继续执行，而非无限重试 |
| **#59568** | Ollama 集成 | 修复添加 deployment 时错误调用默认 Ollama server 的问题（该 deployment 本身已有独立的 `api_base`）；此为 #59333/#51561 引入的回归 |
| **#59317** | Router / 别名重写 | 修复 v1.114.0 中的回归：此前 `model_group_alias` 映射到非 model-group 的 cost-map 目标时会报 400 错误；别名现可正确保留 |

---

## 稳定性与回归

### 严重 — 修复 PR 已就绪

| Issue/PR | 严重级别 | 说明 |
|----------|----------|-------------|
| **#59547** (rc/1.115.0) | P1 安全 | 对齐请求校验、Guardrail 计费、消费日志和 MCP 登录校验——代理现在仅对实际处理的请求体记录 Guardrail 失败时的计费，并一致性地校验请求体 |
| **#59550** (stable/1.112.x) | P1 安全 | 上述安全对齐 backport 至 1.112.x |
| **#59574 / #59575** | P1 回归 | 1.113.x 和 1.114.x 上 custom pricing 检查回归已修复 |
| **#59568** | P1 回归 | Ollama deployment 添加回归已修复 |

### 高 — 待处理 Issue

| Issue | 严重级别 | 说明 |
|-------|----------|-------------|
| **#26672** | 高 | 自 v1.82.3 起，key/user 的 `max_budget` 预算执行被绕过，尽管消费已超出限制 |
| **#48398** | 高 | Provider 返回的 `usage.cost` 被直接信任为美元金额而未经校验 → 使用 OpenAI 兼容第三方 provider 时存在潜在 100 万倍计费超收风险 |
| **#27954** | 高 | 持续负载下内存持续增长，最终导致 Pod 崩溃 |
| **#26886** | 高 | Prisma 重连失败导致代理周期性不稳定 |

### 中 — 待处理 Issue

| Issue | 说明 |
|-------|-------------|
| **#27735** | 虚拟 key 的 `BudgetExceededError` 使用了过时的 spend 数据，而 `/key/info` 显示 spend 低于 `max_budget` |
| **#21312** | 失败的请求未计入 RPM 限制，允许绕过限流 |
| **#34238** | Redis 计数器 miss 后，per-pod 备用 spend 数据陈旧，可绕过终端用户预算限制 |
| **#50434** | Gemini 请求偶发 503 或 `APIConnectionError` 错误 |
| **#42172** | 使用第三方 `api_base` 时，Anthropic provider 收到的是客户端的 OAuth token 而非配置的 `api_key` |
| **#37031** | MCP auto-execute 在 `require_approval: "never"` 模式下劫持了 Claude Code 等代理客户端的客户端 `tool_use` |

---

## 对应用开发者的影响

1. **如使用自定义计费功能，请立即升级至 v1.113.6 或 v1.112.8** — v1.113.1 的回归问题导致每次调用都在无声地执行 164 字段遍历，性能损耗显著。如你运行在中间版本，请参见 backport PR #59574/#59575 进行 cherry-pick。

2. **rc/1.115.0 即将带来安全加固** — 若你使用代理认证/Webhook 集成，请在 RC 发布后进行测试。相关变更对齐了 Guardrail 计费及 MCP 登录校验与代理实际处理的请求体。

3. **v1.82.3 以来预算执行存在已知缺陷** — 若对消费控制有严格需求，请关注 #26672 和 #34238 的修复进展。在此之前，建议在高价值部署场景中叠加应用层防护。

4. **Ollama 用户通过 UI/API 添加 deployment** — 升级后请确认 `OLLAMA_API_BASE` 备用端点未被错误触发；v1.113.6+ 已通过 #59568 修复此问题。

5. **Snowflake / Gemini 用户** — 间歇性故障（#30762、#50434）仍未修复；建议实现指数退避重试作为临时方案。

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

<think>The user wants me to translate an English technical report into Simplified Chinese. Let me carefully translate this following the rules provided.

Key points:
1. Output ONLY the translation, no preamble
2. Preserve Markdown structure exactly
3. Keep URLs, version tags, issue references as-is
4. Use natural technical Chinese
5. Don't translate project names, repository slugs, etc.

Let me translate section by section:

Title: "Unsloth Digest — 2026-12-18" → "Unsloth 每日摘要 — 2026-12-18"

Section 1: "Today's Highlights"
"Connect Apps" → "连接应用"
"Christmas Themes" → "圣诞主题"
"holiday themes" → "节日主题"
"26 tools" → "26 款工具"
"apple silicon" → "Apple Silicon"
"text encoders" → "文本编码器"
"weight cache" → "权重缓存"
"MoE" → keep as is (MoE)
"dense weight" → "密集权重"
"throughput" → "吞吐量"

Section 2: Tables need careful translation
- "Change" → "变更"
- "Notes" → "备注"
- "Breaking Changes" → "破坏性变更"
- "LLAMA_MOE_LAYER_MAJOR_RESERVE_MIB=448" → keep as-is
- "UD-Q4_K_XL" → keep as-is
- "llama.cpp auto sizing" → "llama.cpp 自动估算"
- "Migration guide" → "迁移指南"
- "backward-compatible" → "向后兼容"

Section 3:
- "New Model & Hardware Support" → "新增模型与硬件支持"
- "Inference engines" → "推理引擎"
- "oMLX" and "Splash" → keep as-is
- "GGUF weight cache" → "GGUF 权重缓存"


- "Metal" → keep as-is
- "VAE tile cap" → "VAE 瓦片上限"
- "decode parallelism" → "解码并行度"
- "LoRA" → keep as-is
- "kohya-layout" → keep as-is
- "NPU" → keep as-is
- "Strix Halo" → keep as-is
- "VRAM" → "显存"

Section 4: Performance metrics and optimization strategies
- "24 GB CUDA memory headroom" → "24 GB CUDA 显存余量"
- "Qwen4" → keep as-is
- "Qwen-Image" → keep as-is
- "t/s" → "tok/s" or keep as-is
- "OOM" → "显存溢出"
- "chunked cross-entropy" → "分块交叉熵"
- "PEFT trainable-token LM heads" → "PEFT 可训练词元语言模型头"
- "SSD offloading" → "SSD 卸载"
- "forward passes" → "前向传播"

Section 5: Troubleshooting and stability considerations
- "Stability & Regressions" → "稳定性与回归问题"
- "Known limitation" → "已知限制"
- "regression" → "回归"
- "vision collator" → "视觉校对器"
- "NumPy" → keep as-is
- "torch" → keep as-is
- "Monitor page" → "监控页面"
- "tok/s mismatch" → "tok/s 数据不匹配"
- "UI" → keep as-is
- "expert weights" → keep as-is
- "Linux" → keep as-is
- "WebKit" → keep as-is
- "Qwen3-TTS CustomVoice GGUF" → keep as-is
- "text_conditioning_mode" → keep as-is
- "OAuth client" → "OAuth 客户端"
- "MCP Blender" → keep as-is

Section 6: Practical guidance for developers
- "What This Means for Application Developers" → "这对应用开发者意味着什么"
- "first-class" → "一等公民"
- "MCP" → keep as-is
- "per-chat app enablement remembered" → "记住每对话的应用启用状态"
- "tool-permission model" → "工具权限模型"
- "memory tuning" → "显存调优"
- "batch sizes" → "批大小"
- "context lengths" → "上下文长度"
- "unified-memory Macs" → "统一内存 Mac"
- "capacity planning" → "容量规划"
- "autoscale triggers" → "自动扩缩容触发器"
- "log parsing" → "日志解析"
- "polling interval bug" → "轮询间隔 bug"
- "VAE tile cap" → "VAE 瓦片上限"
- "macOS" → keep as-is
- "Community LoRA naming" → "社区 LoRA 命名"
- "fine-tuning export pipeline" → "微调导出流水线"
- "diffusers" → keep as-is

Now I need to verify these translations are accurate and appropriate for a Chinese developer audience.
</think>


# Unsloth 每日摘要 — 2026-12-18

## 1. 今日要点

Unsloth Studio v0.1.936-beta 发布了**连接应用（Connect Apps）**，可将 26 款工具（GitHub、Notion、Linear、Google Workspace、Telegram 等）直接接入聊天，并附带节日主题。在底层，团队正在优化 Apple Silicon 上 GGUF 加载的内存管理（释放闲置的文本编码器以为密集权重腾出缓存空间），以及重新调整 Qwen4 MoE 在 24 GB CUDA 显卡上的层优先预留大小，两项改进均旨在提升受限硬件的吞吐量。

---

## 2. 版本发布与破坏性变更

| 版本 | 变更 | 备注 |
|---------|--------|-------|
| **v0.1.936-beta** | 连接应用 + 节日主题 | 26 款应用集成；11 套季节主题。 |
| — | 移除 `LLAMA_MOE_LAYER_MAJOR_RESERVE_MIB=448` 硬编码 | Studio 现已信任 llama.cpp 对 Qwen4-35B-A3B UD-Q4_K_XL DFlash 在 24 GB 显卡上的自动估算。受影响群体为手动设置此环境变量的用户。 |

未发布迁移指南；层优先变更属于增量改动，向后兼容（llama.cpp 自动估算接管）。

---

## 3. 新增模型与硬件支持

| 领域 | 变更 | 详情 |
|------|--------|-------|
| **推理引擎** | 已提交 **oMLX** 和 **Splash**（基于 MLX，Apple Silicon）的功能请求 | [#21528](https://github.com/unslothai/unsloth/issues/21528) — 尚未实现。 |
| **macOS Metal** | GGUF 权重缓存现可在 Apple Silicon 上释放闲置的文本编码器，为密集权重腾出缓存空间 | [#24290](https://github.com/unslothai/unsloth/pull/24290) |
| **ROCm** | Qwen-Image-2.1 VAE 瓦片上限在 16 GB+ ROCm 显卡上从 32×32 提升至 40×40 | [#24289](https://github.com/unslothai/unsloth/pull/24289) — 提升 RX 9060 XT 上的解码并行度。 |
| **LTX-2.5 视频 LoRA** | 现已识别 kohya-layout 命名（`lora_unet_*`） | [#24265](https://github.com/unslothai/unsloth/pull/24265) |
| **NPU（Strix Halo）** | 在已有 GPU 模型的情况下向 NPU 加载第二个模型现可干净地失败，而非静默运行 | [#23749](https://github.com/unslothai/unsloth/issues/23749) — 已知限制；尚无修复。 |

---

## 4. 性能与优化

| PR / Issue | 指标 | 优化前 → 优化后 | 范围 |
|------------|--------|----------------|-------|
| [#24290](https://github.com/unslothai/unsloth/pull/24290) | Apple Silicon 统一内存利用率 | 文本编码器持续占用 → 权重缓存需要空间时释放 | M 系列设备上的 GGUF 加载 |
| [#24293](https://github.com/unslothai/unsloth/pull/24293) | 24 GB CUDA Qwen4-35B-A3B 显存余量 | 修复 448 MiB 层优先预留 → llama.cpp 自动估算 | Qwen4 MoE，CUDA |
| [#24289](https://github.com/unslothai/unsloth/pull/24289) | Qwen-Image-2.1 VAE 解码瓦片 | 32×32 上限 → 16 GB+ ROCm 显卡上 40×40 | RX 9060 XT，ROCm |
| [#24288](https://github.com/unslothai/unsloth/pull/24288) | 15 GiB 主机上 LTX-2.5 Stage 1 编码耗时 | 516–999 s → 待定（Stage 1 完成后释放驻留连接器主机拷贝） | RX 9060 XT，ROCm |
| [#22854](https://github.com/unslothai/unsloth/issues/22854) | RX 6800 XT 上 Qwen4-35B-A3B（IQ3_XXS） | **49 tok/s → 18–20 tok/s**，llama.cpp 更新后出现 | llama.cpp 回归，AMD ROCm |

**进行中：**

- 微调前向传播期间，对 PEFT 可训练词元 LM head 使用分块交叉熵以降低显存占用（[#24291](https://github.com/unslothai/unsloth/pull/24291)）。
- 将训练权重 SSD 卸载以防止显存不足的系统 OOM（[#23922](https://github.com/unslothai/unsloth/issues/23922)）。

---

## 5. 稳定性与回归问题

| 严重性 | 问题 | 状态 | 修复 PR |
|----------|-------|--------|--------|
| 🔴 高 | **AMD ROCm 上 Qwen4-35B 速度回归** — RX 6800 XT 上 49 tok/s → 18–20 tok/s，llama.cpp 更新后出现 | OPEN | — |
| 🔴 高 | **视觉校对器在 NumPy/torch 图像上崩溃**；prompt/completion 行中的图像丢失 `with_format("torch")` 格式 | CLOSED | [#24085](https://github.com/unslothai/unsloth/issues/24085)（未关联明确修复 PR） |
| 🟠 中 | **监控页面 tok/s 数据不匹配** — UI 显示 40–60 tok/s，日志报告 120+ tok/s，或完全不显示数据 | CLOSED | — |
| 🟠 中 | **Windows + AMD：Qwen4-35B 运行在 13–34 tok/s**，因为 expert 权重未锁定在 RAM 中（锁定后 79 tok/s） | OPEN | — |
| 🟠 中 | **内置浏览器在 Linux v0.1.934-beta 上卡死**（WebKitNetworkProcess 在 libsoup 中崩溃） | CLOSED | — |
| 🟠 中 | **Qwen3-TTS CustomVoice GGUF** — `text_conditioning_mode` 阻塞语音生成 | CLOSED | — |
| 🟡 低 | **ltx-2.5 驻留连接器主机拷贝**在显存较少的 ROCm 主机上未被释放（Stage 1 耗时 6–11 分钟） | OPEN | [#24288](https://github.com/unslothai/unsloth/pull/24288) 进行中 |
| 🟡 低 | **MCP Blender 集成** 虽成功配置但静默失败 | CLOSED | — |
| 🟡 低 | **OAuth 客户端变更** 在正常使用的账户流程中途使其登出 | CLOSED | [#24270](https://github.com/unslothai/unsloth/pull/24270) |

---

## 6. 这对应用开发者意味着什么

1. **应用集成已成为一等公民。** 26 款应用现可通过 MCP 连接，且每个对话的应用启用状态会被记住——请据此规划你的工具权限模型。

2. **内存调优正从手动转向自动。** 24 GB 显卡上 MoE 层优先硬编码的移除意味着开发者无需再设置 `LLAMA_MOE_LAYER_MAJOR_RESERVE_MIB`；llama.cpp 将自动估算。升级时请审计所有现有的环境变量 hack。

3. **Apple Silicon GGUF 用户获得更好的密度。** 权重缓存需要空间时释放闲置文本编码器，使统一内存 Mac 有更多空间存放主模型权重——考虑重新评估此前导致 OOM 的批大小或上下文长度。

4. **当前构建中监控 tok/s 不可靠。** 若你使用 Unsloth 监控进行容量规划或自动扩缩容触发，请注意 UI 报告的吞吐量在部分引擎上可能约为实际值的一半。在轮询间隔 bug 修复前，回退到日志解析。

5. **ROCm 图像解码正在改善。** 16 GB+ AMD 显卡上 40×40 VAE 瓦片上限将显著降低 Qwen-Image-2.1 解码延迟；如果你的服务涉及 ROCm 上的图像生成，请在修复合并后进行基准测试。

6. **社区 LoRA 命名值得关注。** kohya-layout LTX-2.5 视频 LoRA（`lora_unet_*`）现已可正确加载——如果你分发 LoRA，请将微调导出流水线更新为使用标准的 diffusers 命名。

---

*数据来源：`github.com/unslothai/unsloth`，采集于 2026-12-18。*

</details>

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*
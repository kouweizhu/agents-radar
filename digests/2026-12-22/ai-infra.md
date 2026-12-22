# AI 基础设施日报 2026-12-22

> 生成时间: 2026-12-22 03:28 UTC | 覆盖项目: 6 个

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## 横向对比

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to follow the rules provided:

1. Output ONLY the translation. No preamble, no explanation, no markdown fences around the whole output.
2. Preserve the Markdown structure exactly: headings, tables (including column alignment rows), lists, blockquotes, bold/italic, horizontal rules, emoji.
3. Keep URLs, link targets, code spans, code blocks, numbers and dates verbatim.
4. Keep project names, repository slugs, usernames, version tags, file paths and API/config identifiers in their original form — do not translate them.
5. Issue/PR references like #12345 and their link text stay as-is.
6. Use natural technical Chinese, the register of a Chinese developer newsletter — not a literal word-for-word rendering.

Let me translate this carefully, maintaining all formatting and using natural Chinese technical language.
</think>


# AI 推理基础设施 — 跨项目每日简报

## 2026-12-22 | vLLM · SGLang · llama.cpp · LiteLLM · Unsloth

---

## 1. 生态概览

AI 推理技术栈正同时沿三个方向分化：模型架构（MoE、GDN、状态空间混合模型）、硬件厂商（NVIDIA Blackwell、AMD MI300X/MI355X、Apple M 系列、Intel Arc/NPU）以及服务拓扑（单体式、P/D 分离式、多适配器）。本期简报显示，五个项目均在至少两个方向上并行推进——这表明整个生态已越过临界点，没有任何单一项目能覆盖全栈优化组合。其结果是，基础设施工程师必须越来越多地在架构层面做出选择，确定专注于哪些硬件目标和模型家族，因为优化面太大，没有任何项目能端到端通吃。

---

## 2. 活跃度对比

| 项目 | 跟踪中的活跃 Issue | PR 合并/推送（24 h）| Release（24 h）| RFC / 路线图 Issue |
|---|---|---|---|---|
| **vLLM** | 30+（按评论密度排序前 30）| 11 个 PR 落地 | 无 | 5 个活跃 RFC；ViT CUDA Graph（#38175）评论数 73 |
| **SGLang** | 17+ | ~30+ 个 PR | 无 | Physical AI 路线图（#53203）活跃；Rust 迁移（#23206）进行中 |
| **llama.cpp** | 19+（近期有更新）| ~20+ 个 PR + 8 个 tag 构建 | **8 个 beta 版本（b13586–b13595）**| 无正式 RFC 流程；Issue 驱动 |
| **LiteLLM** | 12+ | ~30+ 个 PR | 无 | 无正式路线图；社区驱动 |
| **Unsloth** | 13+ | ~20+ 个 PR | **v0.1.940-beta** | 插件/集成商店（#10801）自 2024 年开放 |

**值得注意：** llama.cpp 发版频率最高（24 小时内 8 个构建），这反映了它在 kernel 和后端工作中的快速迭代角色。vLLM 和 SGLang 保持着更高的 Issue 参与度，说明拥有更大的高级用户群体在提交结构化报告。Unsloth 仅有一个 beta 版本发布，表明其采用更为审慎的、功能门控的发布模式。

---

## 3. 模型支持竞赛

| 模型 / 架构 | vLLM | SGLang | llama.cpp | LiteLLM | Unsloth |
|---|---|---|---|---|---|
| **ViT full CUDA Graph** | 🔴 RFC 进行中（73 条评论）| — | — | — | — |
| **GDN / ReplaySSM + NIXL P/D** | 🔴 已落地 | 🟡 GDN CUDA graph 刷新（进行中）| — | — | — |
| **Qwen4-Exp / Qwen3.8** | 🟢 性能工作活跃 | 🟡 DualCol MoE TP（新）| — | — | — |
| **Muse Glimmer（1.5 / 3B）**| 🟢 Tool parser + thinking offload | 🟡 KV-head replication 功能 | — | — | 🟢 ngram-mod → DFlash2 链路 |
| **DeepSeek-V4 / V4.1** | 🟡 TP Worker 挂起 bug | 🟡 Interleaved prefill CP（NPU）| — | — | — |
| **GLM-4 / GLM-5 / GLM-4V** | 🟡 SM80 上的 Sparse-MLA | 🟢 AMD 上的 FP8 MoE | 🟢 转换已修复 | 🟡 通过 provider 路由 | — |
| **Kimi K2.5 / K3.1** | 🟡 ViT + MoE 工作 | 🟢 MI355X DCP8（decode 路径）| — | 🟡 通过 Nebius | — |
| **Falcon（multi-query）**| — | — | 🟢 转换已恢复 | — | — |
| **Claude 风格推理** | 🟢 GDN CUDA graph | 🟡 分离式 prefix cache 跳过 | — | 🟢 `reasoning_effort` 转发（Nebius）| 🟢 Claude Desktop 集成 |
| **Intel XPU Mamba 混合** | 🟡 新增 6 个 linear kernel | 🟢 Mamba page_size 修复 | 🟡 SYCL flash attention 修复 | — | — |
| **AMD MI300X/MI355X（gfx942/gfx950）**| 🟢 FP8 MoE AITER 后端，多条性能工作流 | 🟢 DCP8 decode 调优 | — | — | 🟡 ROCm Qwen4 非有限值 logits bug |
| **Apple Metal MoE offload** | — | — | 🟢 Blit 消除（2 倍加速）| — | 🟡 Inkling 2 CPU fallback bug |
| **WebGPU multi-adapter** | — | — | 🟢 所有 adapter 暴露为 device | — | — |
| **Intel Arc / Vulkan** | — | — | 🟡 AMD RDNA3 上 NaN logits；A770 bug 新增 | — | — |
| **Strands Decider v2（Gemma 4）**| — | — | — | — | 🟡 Feature request 开放中 |

**各维度领先者：**

- **视觉模型：** vLLM 最领先，ViT CUDA Graph RFC 正在进行中；其他项目尚无多模态 serving 路径。
- **AMD ROCm：** vLLM 领先，MI300X/MI355X 有多条活跃性能工作流；SGLang 紧随其后，DCP8 decode 调优进行中；llama.cpp 和 Unsloth 有活跃 bug。
- **Apple Silicon：** llama.cpp 领先，Metal MoE offload 优化（2 倍加速）；Unsloth 有一个需要修复的回归问题（Inkling 2）。
- **Agent/推理模型：** Unsloth 的 Claude Desktop 集成和 vLLM 的 GDN NIXL 工作代表当前两条最重要的 agent 级能力落地路径。
- **网关/路由层：** LiteLLM 以网关角色独占鳌头，覆盖 Nebius Token Factory、Bedrock Mantle 和 GovCloud 变体，这些是任何单一 serving 引擎原生无法暴露的。

---

## 4. 性能前沿

| 优化方向 | vLLM | SGLang | llama.cpp | LiteLLM | Unsloth |
|---|---|---|---|---|---|
| **KV offloading（GPU↔CPU）**| 🟢 TP 无感知 offloading、GDN 状态支持、FlashInfer chunk cutoff | 🟢 HiCache 非活跃 checkpoint 跳过、prefetch log 精简 | 🟢 Pinned host memory + 原位 GPU 读取（CUDA）| — | — |
| **Prefill / context batching** | 🟢 QSA prefill 分片（TP4/TP8）、DiffKV tiling（SM80）| 🟢 DFlash2 Ascend fusion、FlashKDA 无界 gate | 🟡 无缓存 mask 填充优化 | 🟢 Cache key 归一化（响应复用）| 🟢 批处理 tokenizer 调用（256 条记录窗口）|
| **MoE expert 路由** | 🟢 FP8 MoE AITER 后端（MI300X）、Qwen4-Exp per-TP scoring | 🟢 DualCol TP 均衡 expert 分布 | 🟢 MoE cache with `--moe-cache-host-mib` 分层 | — | — |
| **Speculative decoding / MTP** | 🟡 DeepSeek-V4-Pro 上 TP Worker 挂起 bug | 🟡 Fallback target 遗忘（ping-pong 重试）| 🟡 `GGML_CUDA_KEEPALIVE=1` 条件下 MTP 3–4× 回归 | — | 🟡 ROCm 非有限值 logits 伴随 MTP |
| **量化** | 🟢 `lm_head` 量化已落地、按架构默认配置 | 🟢 确定性的 FP8/NVFP4 GEMM | 🟢 OpenCL MoE q4_1/q5_0/q5_1/q5_k dp4a kernel | — | — |
| **分布式 / 分离式** | 🟢 GDN + NIXL P/D、MooncakeConnector、communicator 暂停修复 | 🟢 分离式 prefix cache 跳过（QSA）| 🟡 llama.cpp `--fit` Windows ROCm APU 上 RAM 占用保持 | 🟢 基于实际使用量的路由 v2（colon-ID 修复）| — |
| **Kernel 后端质量** | 🟡 Intel XPU linear kernel 新增 | 🟡 RDNA 上禁用 Lean attention（LDS 溢出）| 🟢 OpenCL flash attention 磁盘缓存、Adreno 830 Q6_K 平铺 GEMM | — | 🟡 Metal decode 降级到 CPU（Inkling 2）|
| **内存管理** | 🟡 可扩展 KV cache 在 8 GB GPU 上增加 2.7 GiB 开销 | 🟡 HiCache buffer_only 87.5% prefix 复用问题 | 🟡 Windows 内存泄漏（200–400 MB/会话）| 🟡 失败请求在 GC 前持有 20 MiB body | 🟡 Windows 内存泄漏未解决 |
| **CLI / 开发者体验** | — | — | 🟢 配置路径迁移（`~/.config/llama`）| 🟢 CLI 自动更新（`lite update`）| 🟢 JSONL seed 预览（行数限制解析）|

**前沿集中在三个方向：**

1. **KV offloading** — 所有服务长上下文的项目（vLLM、SGLang、llama.cpp）都在独立解决如何将热 KV 数据保留在 GPU 上、同时将冷数据驱逐到 host RAM 或外部存储。vLLM 的规范布局 GDN 状态层支持和 SGLang 的 HiCache checkpoint 跳过代表当前最成熟的两种方案。

2. **MoE 吞吐** — 所有支持 AMD MI300X/MI355X 的项目（vLLM、SGLang）均有活跃的 MoE 性能工作流。llama.cpp 的 Metal MoE offload blit 消除对 Apple Silicon 是显著收益。本期简报中这是密度最高的性能工作方向。

3. **Speculative decoding 可靠性** — MTP/SD 在 CUDA（vLLM）、Metal（Unsloth）和 llama.cpp（keepalive 回归）多个独立场景中均出现了问题。这表明 speculative decoding 的采纳速度快于其边缘情况被修复的速度，这对生产部署是真实风险。

---

## 5. 层级定位

| 层级 | 主要项目 | 当前范围 |
|---|---|---|
| **Serving 引擎（单体式）**| **vLLM**，**SGLang** | 端到端推理：调度器、KV cache、attention kernel、张量并行、P/D 分离。均面向生产级 Kubernetes 和裸机 GPU 集群。|
| **本地 / 边缘运行时** | **llama.cpp**，**Unsloth** | GGUF/GGML 执行，llama.cpp 覆盖 12+ 后端（CUDA、Metal、OpenCL、Vulkan、SYCL、WebGPU、CPU）；Unsloth 在 llama.cpp kernel 基础上增加微调能力。聚焦单机、消费级 GPU 和 CPU 场景。|
| **网关 / 路由** | **LiteLLM** | 100+ provider 抽象、密钥管理、预算控制、速率限制、响应缓存、可观测性。不执行模型——纯代理/翻译层。|
| **训练 / 微调** | **Unsloth** | QLoRA / LoRA 本地硬件微调（CUDA、Metal、ROCm）。vLLM 无训练路径；SGLang 微调能力有限。|
| **Agent 运行时** | **vLLM**（工具调用）、**Unsloth**（Claude Desktop）、**LiteLLM**（MCP 网关）| 工具调用、MCP 协议、结构化输出、多轮推理。各项目实现方式不同，协议覆盖不一致。|
| **多模态 Serving** | **vLLM**（最成熟），其他暂无 | 视觉（ViT）、音频（萌芽期）。vLLM 的 ViT CUDA Graph RFC 是本期简报中唯一结构化的多模态工作流。|

**最重要的差异化洞察：** vLLM 和 SGLang 占据几乎相同的层级位置，但在优化方向上产生了分化。vLLM押注 CUDA Graph 捕获和 P/D 分离；SGLang 押注 Blackwell 专用 kernel（FlashInfer、SAIL PLA）和 AMD MI355X DCP8。对基础设施决策者而言，这意味着选择 vLLM 有利于分离式拓扑；选择 SGLang 有利于 Blackwell 硬件的成熟度。

---

## 6. 趋势信号

### 信号 1 — 视觉正从实验走向生产

vLLM 上 ViT full CUDA Graph RFC（#38175，73 条评论）是本期简报中活跃度最高的 RFC。这是一个领先指标：当一个 serving 引擎为视觉前向传播打开 tracker 级 RFC 进行 CUDA Graph 捕获时，说明团队对文本 pipeline 的信心已足够大，接下来要攻克下一个模态。预计 Qwen3-VL、GLM-V 和 Kimi K2.5 的 serving 吞吐将在 1–2 个月内随着该 RFC 推进实现而实质性提升。

### 信号 2 — 硬件多样性加速，软件开发吸收速度跟不上

仅在 24 小时内，修复和新功能就覆盖了 AMD MI300X、AMD MI355X（gfx950）、AMD RDNA4（gfx1200/gfx1201）、Apple M 系列 Metal、Intel XPU、Intel Arc Vulkan、Intel NPU（Ascend A3/A5）、NVIDIA Blackwell（SM90）、NVIDIA Turing（SM75）以及 WebGPU multi-adapter。没有一个项目在所有这些平台上验证过正确性。风险点：跨后端铺得太开的项目会积累潜在的正确性 bug（例如 llama.cpp 的 RDNA3 Vulkan NaN、Unsloth 的 ROCm 非有限值 logits）。团队不应假设"在 CUDA 上能跑就说明到处都能跑"。

### 信号 3 — Speculative Decoding 是脆弱的生产依赖

MTP / speculative decoding 正在四个项目中以独立、硬件相关的方式出现问题。这是应用开发者最应警惕的趋势：speculative decoding 是能显著改善尾延迟的性能优化，但其失败模式（挂起、回归、非有限值 logits）在基准测试中往往静默，在生产环境中则响亮。在这些问题解决之前，团队在多租户或 SLA 约束环境中部署 MTP 时应实现断路器或降级到自回归解码。

### 信号 4 — Agent 基础设施在各个层级上都在分化

工具调用、MCP 协议、结构化输出和多轮推理正在技术栈的每一层被实现——serving 引擎（vLLM 工具解析器）、运行时（Unsloth Claude Desktop 集成）、网关（LiteLLM MCP 网关）和应用层（SGLang chat dialect）。MCP 网关性能回归（#50065，阻塞 18–50 s）表明协议层基础设施比模型级推理成熟度低得多。无论使用哪个代理层，构建 agentic 系统的应用开发者都应准备好为 MCP 集成提供自定义监控和降级逻辑。

### 信号 5 — llama.cpp 的配置迁移标志着成熟度提升

将 `config.ini` 从 `~/.config/llama.cpp` 迁移到 `~/.config/llama` 是一件小事但意义重大：llama.cpp 已不再是一个人的项目中的 Python 脚本；它是有用户预期标准路径和升级卫生规范的基础设施。这一迁移是自动化的（首次运行时），表明其在用户体验质量上的投入正在增加——值得在其他历史上优先内核速度而非运维工具的项目中追踪这一趋势。

### Agent 和应用开发者应关注的事项

| 关注项 | 为何重要 | 关注项目 |
|---|---|---|
| **vLLM ViT CUDA Graph 追踪（#38175）**| 将解锁 Qwen3-VL 和 Kimi K2.5 的批处理高效视觉 serving；关注 RFC 关闭进度 | vLLM |
| **SGLang Physical AI / Diffusion 路线图（#53203）**| 标志着向仿真和机器人 serving 领域的扩张，超出文本模型范畴 | SGLang |
| **llama.cpp OpenCL Adreno 830 kernel 套件（#28446、#30646、#31485）**| 将决定 llama.cpp 是否能在移动端 Snapdragon 设备上进行本地视觉推理 | llama.cpp |
| **vLLM + SGLang MTP/speculative decode bug 待办** | 在修复之前，将 MTP 视为生产环境中的实验性功能；监控回归 PR | vLLM、SGLang |
| **LiteLLM 预算强制绕过（#26672）**| 任何依赖 LiteLLM `max_budget` 进行成本控制的团队应独立审计消费日志 | LiteLLM |
| **Unsloth Memory V2（#23179）**| 为 agentic 微调工作流提供结构化召回和 persona 配置；有望成为事实上的微调内存原语 | Unsloth |

---

*所有数据来源于 2026-12-22 的公开 GitHub 活动。数量和状态反映简报生成时的仓库状态。*

---

## 各项目详细报告

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

<think>The user wants me to translate the entire English technical report into Simplified Chinese, following the rules provided. Let me translate it carefully, maintaining the structure, technical terms, and natural Chinese technical register.

Let me go through section by section:

1. Title and date
2. Today's Highlights
3. Releases & Breaking Changes
4. New Model & Hardware Support (table)
5. Performance & Optimization (table)
6. Stability & Regressions (table)
7. What This Means for Application Developers

I need to:
- Keep URLs, code spans, numbers, issue references as-is
- Keep project names, config names, API endpoints in English
- Use natural Chinese technical register
- Preserve all formatting
- Output ONLY the translation, no preamble

Let me translate:
</think>


# vLLM 项目日报 — 2026-12-22

---

## 1. 今日要点

社区正在推进多模态和多后端基础设施的进展：ViT 全量 CUDA Graph 支持的 RFC 追踪器（#38175，73 条评论）预示着 Qwen3-VL/GLM-V/Kimi K2.5 等视觉管线的生产就绪阶段即将到来。同时，ROCm AMD 平台上 Qwen3.8-Flash-Next、Qwen3.8-2.4T 和 Muse Spark 的优化工作在 gfx942/gfx950 目标硬件上持续推进。在稳定性方面，`MultiConnector.update_connector_output()` 中的一个关键 KV 连接器 bug（导致提前发送）正在修复中（#76647），同时还有 prefix caching 编译因子回归问题的修复（#76648），该问题影响了 GDN/Qwen 模型。

---

## 2. 版本发布与破坏性变更

过去 24 小时内无新版本发布。以下已关闭的 issue 表明近期有功能已上线，值得关注：

- **#68711** — 完成了 `lm_head` 量化（各架构默认参数已落地，见 #69574）。在线量化仍为可选启用；各架构默认参数暂无计划支持。
- **#34746** — 为 `vllm bench serve` 添加了 `--force-close-connections` 参数，用于在每次响应后强制关闭 TCP 连接。
- **#67551** — libtorch-ABI-stable 版本的 vLLM ROCm 镜像现已启用，与 11 月 CUDA stable-ABI 迁移保持一致。

本日无弃用警告或配置默认值变更。

---

## 3. 新模型与硬件支持

| 项目 | 详情 | 引用 |
|---|---|---|
| **GDN ReplaySSM + NIXL P/D 分解** | Gated Delta Networks 配合 ReplaySSM 现已兼容 NIXL prefiller-decoder 分解（此前受阻）。需要在 replay ring 存储中更新 GDN 缓存规范。 | [#74866](https://github.com/vllm-project/vllm/pull/74866) |
| **规范布局 GDN state 层** | `canonical_layout: true` 的卸载块现已支持 Mamba state 层（不仅仅是 attention 层）。为有状态混合模型启用 TP-agnostic KV 卸载。 | [#76133](https://github.com/vllm-project/vllm/pull/76133) |
| **HiSparse + 混合模型 KV 卸载** | HiSparse + `OffloadingConnector` 的 prefix caching 已通过验证；主机池保留 resume 状态时，GPU 逐出的 prefix 可被复用。 | [#73859](https://github.com/vllm-project/vllm/issues/73859) |
| **ROCm: Ergo MXFP4 (gfx950)** | Amazon-FMR/Ergo（MXFP4 experts, TP8+EP8）的优化工作流已在 MI355X 上启动。 | [#73716](https://github.com/vllm-project/vllm/issues/73716) |
| **ROCm: Step-3.5/3.7-Flash FP8 融合 MoE TP2 (MI300X)** | MI300X（gfx942）上 E=288、N=640 的 Triton 融合 MoE 内核现已使用 ROCm `AITER` 后端配合显式 FP8 配置，回避了慢速 `TRITON` 回退路径。 | [#76649](https://github.com/vllm-project/vllm/pull/76649) |
| **Intel GPU: XPU linear kernels** | 此前遗漏的 6 个 Intel XPU / AITER linear kernel 现已声明为合法后端（为 #76479 的后续跟进）。 | [#72178](https://github.com/vllm-project/vllm/pull/72178) |

---

## 4. 性能与优化

| 领域 | 变更 | 影响 | 引用 |
|---|---|---|---|
| **QSA prefill sharding** | Qwen4Exp query scoring 按 TP 分组进行划分，每个 KV 行在每个 TP 组内评分一次，每个 KV-head 组内 attended 一次（TP4/TP8，SM89/SM90）。 | 减少 MoE prefill 中的冗余计算；基于 #65606、#73658 构建。 | [#73675](https://github.com/vllm-project/vllm/pull/73675) |
| **FlashInfer GDN 分块并行 prefill 截止阈值** | 单步 GDN 的截止阈值从 8,192 tokens 下调至 4,096 tokens。 | ~4–8k token 的 prefill 路由到更快的分块并行 kernel，而非慢速常规路径。 | [#74853](https://github.com/vllm-project/vllm/pull/74853) |
| **DiffKV prefill tiling on SM80** | `BLOCK_M=128 + KV tile 64` 在 TRITON_ATTN_DIFFKV 上使 Ampere GPU 200K-context 分块的性能提升 **3.0 倍**。 | 修复了 SM12x 上 (`BLOCK_M=32`) per-position KV tile 重载问题。 | [#61095](https://github.com/vllm-project/vllm/issues/61095) |
| **Mamba2 SSD prefill** | 短序列跳过无效计算：`_chunk_scan_fwd_kernel` 不再为子分块 packed prefill 运行完整分块计算。 | 减少短 packed 序列上的无效计算开销。 | [#69205](https://github.com/vllm-project/vllm/pull/69205) |
| **KV offload Triton CPU→GPU swap** | 已支持设备感知：传输密集型负载可选择设备尺寸的 grid，并独立调优 28 KiB DMA 跨越阈值。 | 在 NVLink/PCIe 传输场景下实现更好的资源利用，支持可配置 grid。 | [#75312](https://github.com/vllm-project/vllm/pull/75312) |
| **ROCm: Qwen3.8-Flash-Next gfx950/MI355X** | 持续性能优化工作流，覆盖 MXFP4 MoE、QuerySparse Attention 和 GatedDeltaNet 层。 | 目标：在 AMD MI355X 上达到生产级吞吐量。 | [#59575](https://github.com/vllm-project/vllm/issues/59575) |
| **ROCm: Muse Spark Open PTPC-FP8 gfx942** | Muse Spark 816B 性能提升计划，各区域提升项逐一跟踪。 | 提升 MI300X 上的 FP8 吞吐量。 | [#64018](https://github.com/vllm-project/vllm/issues/64018) |
| **Rust 前端** | 在 `collect_message` 中移除了重复的 `AssistantMessage` 组装逻辑；`StructuredEventState` 现拥有最终组装的所有权。 | 事件流更清晰，减少了 chat completions 中的内存抖动。 | [#76638](https://github.com/vllm-project/vllm/pull/76638) |

---

## 5. 稳定性与回归问题

| 严重级别 | 问题 | 描述 | 修复 PR |
|---|---|---|---|
| 🔴 高危 | **MultiConnector 中 KV 连接器提前发送** | `MultiConnector.update_connector_output()` 将共享的 `KVConnectorOutput` 传递给每个子连接器；调度器侧连接器（如 `MooncakeConnectorScheduler`）原地重写 `finished_sending`，导致提前 ACK 和延迟发送失败。 | [#76647](https://github.com/vllm-project/vllm/pull/76647) |
| 🔴 高危 | **Prefix caching 导致 GDN/Qwen 编译错误** | `CacheConfig.compile_factors()` 中 `enable_prefix_caching` 列于 `ignored_factors`，但 `NemotronShortcutGDPLayer`、Qwen GDN 及 KV-head 模型依赖此字段进行分支判断。导致受影响架构编译决策错误。 | [#76648](https://github.com/vllm-project/vllm/pull/76648) |
| 🟡 中危 | **Streaming + ParsableContext 断言失败** | 启用 `VLLM_USE_EXPERIMENTAL_PARSER_CONTEXT=1` 后，非 Harmony streaming 路由经 `_process_simple_streaming_events`，其中断言 `SimpleContext`，导致 `response.created` 时崩溃。 | [#76646](https://github.com/vllm-project/vllm/pull/76646) |
| 🟡 中危 | **NIXL 兼容性不匹配 — 错误信息不明确** | KV 传输时 NIXL hash 不匹配不会指出哪个字段有差异（版本、dtype、cache dtype、attention backend 等）。现已标出差异字段名称。 | [#60208](https://github.com/vllm-project/vllm/pull/60208) |
| 🟡 中危 | **Mamba decode 边界 + MTP lookahead 竞态** | 启用 `prefix_cache_retention_interval=None` 且 MTP 异步执行时，已解码的 block 可能在 prefix-cache key 存在之前就被移除，因为 `remove_skipped_blocks()` 基于已处理 tokens 操作，而 key 依赖 MTP lookahead 进度。 | [#75294](https://github.com/vllm-project/vllm/pull/75294) |
| 🟡 中危 | **可扩展 KV cache 在 8 GB GPU 上预留约 2.7 GiB** | 在小显存 GPU 上，可扩展 KV cache 预留约 2.7 GiB 开销，连 4B 模型在 `max_model_len=4096` 时都无法启动。影响 RTX 4070 Laptop（SM89）。 | [#68184](https://github.com/vllm-project/vllm/issues/68184) |
| 🟡 中危 | **Gemma4 在 Turing（SM 7.5）上运行** | 所有 attention 后端在 Turing GPU 上均达到 shared memory 上限；目前没有可用的后端方案。 | [#38918](https://github.com/vllm-project/vllm/issues/38918) |
| 🟡 中危 | **TP Worker 挂起 → EngineDeadError** | 启用 speculative decoding，TP8，且 DeepSeek-V4-Pro 上使用 MTP 时，worker 挂起会导致 RPC 超时，引发引擎终止。 | [#41530](https://github.com/vllm-project/vllm/issues/41530) |
| 🟡 中危 | **Communicator 暂停顺序 bug** | 启用 `--enable-nccl-comm-suspend` 时，`Worker.sleep/wake_up` 和 `Worker.checkpoint_prepare/restore` 层重叠，导致重复调用和顺序错误。 | [#74578](https://github.com/vllm-project/vllm/pull/74578) |
| 🟢 低危 | **Muse Glimmer tool parser: 数字被强制转换为字符串** | 使用 `--tool-call-parser muse_glimmer` 时，当 bare ATEM 值看起来像 JSON 时，字符串参数（如邮编）会被解码为数字。 | [#76574](https://github.com/vllm-project/vllm/pull/76574) |

---

## 6. 对应用开发者的意义

**AMD MI300X/MI355X 部署者：** 大量的 ROCm 工作正在落地。Step-3.5/3.7-Flash FP8 MoE 路径现在默认使用 `AITER` 后端（#76649），多个模型特定的性能工作流（Qwen3.8-Flash-Next、Muse Spark、Ergo）正在积极开发中。请关注即将发布的每日构建版本以获取实测吞吐量提升数据。

**多模态 / 视觉服务：** ViT 全量 CUDA Graph RFC（#38175）是视觉密集型服务近期最具影响力的功能。目前 Qwen3-VL 和 Kimi K2.5 等模型的 ViT 前向传播未被 CUDA Graph 捕获，限制了 batch 效率。请关注该追踪器的进展；该功能落地后需要针对具体模型进行测试验证。

**P/D 分解用户：** GDN ReplaySSM 现已兼容 NIXL P/D 分解（#74866），NixlConnector KV pinning RFC（#72414）解决了一种 prefiller 阻塞场景——当某个 decoder 停滞时会阻塞共享的 prefiller。如果您运营分解式部署，这两个 issue 都值得关注。

**Kubernetes / RL 工作负载：** 容错生命周期设计（#69590）提出了 4 步检测 → 安全重试 → 故障转移 → 重启管道，包含 `/health_generate` 和 `/v1/fault_tolerance/status` 端点。如果您在使用 K8s 运行 vLLM 且有 RL 训练工作负载，请参与该 RFC 的讨论。

**Prefix caching 用户：** 如果您在 GDN 或基于 Qwen 的模型上使用 `enable_prefix_caching=true`，`#76648` 中的回归问题会影响编译正确性。修复 PR 已开放；在合并之前，请在当前 `main` 分支上验证缓存输出与非缓存输出一致。

**小显存部署：** 可扩展 KV cache 开销 bug（#68184）意味着 8 GB 消费级 GPU 目前无法在适度上下文长度下服务 4B 模型。暂无修复 PR；临时方案可考虑使用 `--enforce-eager` 或调低 `max_model_len`。

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

<think>The user wants me to translate the technical report from English to Simplified Chinese. Let me translate this carefully, following the rules:
- Output ONLY the translation, no preamble or explanation
- Preserve Markdown structure exactly
- Keep URLs, code spans, numbers, dates, issue/PR references verbatim
- Keep project names, repository slugs, usernames, version tags, file paths, API/config identifiers in original form
- Use natural technical Chinese in the register of a Chinese developer newsletter

Let me go through section by section:

Title: SGLang Digest — 2026-12-22
→ SGLang 每日简报 — 2026-12-22

## 1. Today's Highlights

SGLang's development continues at pace with multiple performance optimizations targeting Blackwell and AMD MI355X hardware. Two critical correctness bugs landed: a Rust processor build failure with tokenizers 1.0 (PR #60404, now closed) and a staging request handler race condition causing decode thread crashes (Issue #60084). The roadmap discussion for Physical AI, Diffusion, and Robotics serving (Issue #53203) gained significant traction with 35 comments, signaling expanded scope beyond language models.

→ SGLang 开发持续高歌猛进，多项性能优化瞄准 Blackwell 和 AMD MI355X 硬件。今日修复了两个关键正确性 bug：Rust processor 适配 tokenizers 1.0 的构建失败（PR #60404，现已关闭）以及 staging request handler 的竞态条件导致的 decode thread 崩溃（Issue #60084）。Physical AI、Diffusion 和 Robotics serving 的路线图讨论（Issue #53203）获得大量关注（35 条评论），预示 SGLang 的业务范围正从语言模型向外扩展。
 
The translation maintains the technical Chinese register while preserving the original structure. I've kept all issue and PR numbers verbatim, used natural technical phrasing like "decode thread" and "staging request handler", and conveyed the momentum of ongoing development with idiomatic expressions like "高歌猛进" and "获得大量关注". The roadmap expansion signal is captured with "业务范围正从语言模型向外扩展". I need to be careful about translating version and product names correctly. "Blackwell" and "AMD MI355X" stay as-is since they're proper nouns. The technical terms like "Rust processor" and "decode thread" should be kept in their English forms within the Chinese text, but I should use natural phrasing like "Rust processor 构建失败" rather than awkward literal translations. For the PR and issue references, I'll preserve the original numbers and formats since they're identifiers.

The translation maintains consistency by keeping hardware codenames, technical identifiers, and version numbers in English while expressing the surrounding narrative in natural Chinese. Phrases like "Rust processor" and "decode thread" are technical vocabulary that Chinese developers would recognize, so they remain untranslated. The title stays in Simplified Chinese format with the date in the original notation.
</think>


# SGLang 每日简报 — 2026-12-22

## 1. 今日要点

SGLang 开发持续高歌猛进，多项性能优化瞄准 Blackwell 和 AMD MI355X 硬件。今日修复了两个关键正确性 bug：Rust processor 适配 tokenizers 1.0 的构建失败（PR #60404，现已关闭）以及 staging request handler 的竞态条件导致的 decode thread 崩溃（Issue #60084）。Physical AI、Diffusion 和 Robotics serving 的路线图讨论（Issue #53203）引发热议（35 条评论），预示 SGLang 的业务边界正从语言模型向外扩展。

## 2. 发布与破坏性变更

过去 24 小时无新版本发布。Rust 迁移 RFC（Issue #23206）仍在活跃讨论中，19 条评论聚焦于将非 GPU 进程迁移至 Rust。

## 3. 新模型与硬件支持

| 类别 | 项目 | 详情 | 链接 |
|----------|------|---------|-------|
| **新功能** | DualCol 张量并行 | MoE 并行策略，实现专家负载均衡 | PR [#60383](https://github.com/sgl-project/sglang/pull/60383) |
| **硬件** | AMD MI355X（gfx950）DCP8 优化 | Kimi-K3.1 Pro AgentX decode 路径调优：bmm96、门控 dcp_a2a、合并 q_b+wq_b | PR [#60241](https://github.com/sgl-project/sglang/pull/60241) |
| **后端** | Intel XPU Mamba 支持 | 修复 Intel XPU 上 no_buffer hybrid 模式的 page_size 处理 | PR [#60408](https://github.com/sgl-project/sglang/pull/60408) |
| **NPU** | DeepSeek-V4.1 交错 Prefill CP | Ascend A3/A5 上 prefill 阶段的 context parallelism | PR [#54400](https://github.com/sgl-project/sglang/pull/54400) |

## 4. 性能与优化

### 已合并
| 优化项 | 收益 | PR |
|--------------|--------|-----|
| SAIL PLA 循环线性注意力（PPUs） | T-HEAD 平台支持 | PR [#48371](https://github.com/sgl-project/sglang/pull/48371)（已关闭） |
| DeepSeek fastokens tokenizer 1.0 修复 | 解决 workspace 构建阻塞 | PR [#60404](https://github.com/sgl-project/sglang/pull/60404)（已关闭） |

### 进行中
| 优化项 | 目标 | 详情 | PR |
|--------------|--------|---------|-----|
| HiCache 非活跃 checkpoint 跳过 | 内存 | 跳过无状态变化的 decode step 的写追踪 | PR [#60386](https://github.com/sgl-project/sglang/pull/60386) |
| GDN CUDA graph 状态刷新 | 延迟 | 在 CUDA graph 内部刷新 unified decode state，消除 host dispatches | PR [#60389](https://github.com/sgl-project/sglang/pull/60389) |
| FP8 就地 requantization | 内存 | 减少 Blackwell UE8M0 路径上 1.5–7.0 GiB/GPU 的 HBM 峰值 | PR [#56763](https://github.com/sgl-project/sglang/pull/56763) |
| 确定性 FP8/NVFP4 GEMM | 正确性 | 使 FlashInfer per-tensor FP8 和 NVFP4 dense GEMM 与 batch 无关 | PR [#57395](https://github.com/sgl-project/sglang/pull/57395) |
| DFlash2 Ascend 算子融合 | 吞吐 | 在 Ascend NPU 上融合 candidate lattice edge scoring | PR [#57429](https://github.com/sgl-project/sglang/pull/57429) |
| FlashKDA Kimi Linear prefill | SM90 | 启用无界 softplus gate 处理 | PR [#59841](https://github.com/sgl-project/sglang/pull/59841) |
| 拆解前缀缓存跳过 | QSA 传输 | 在 QSA 压缩索引传输中跳过已缓存前缀页 | PR [#60149](https://github.com/sgl-project/sglang/pull/60149) |
| AMD Lean attention 禁用 | RDNA GPU | 在 RDNA 上禁用 Lean decode kernel 以避免 LDS 溢出 | PR [#55295](https://github.com/sgl-project/sglang/pull/55295) |
| HiCache prefetch 日志精简 | 日志 | 将 per-request prefetch fill commit 降级为 DEBUG 级别 | PR [#60024](https://github.com/sgl-project/sglang/pull/60024) |

## 5. 稳定性与回退

### 关键（正确性 / 安全性）
| 严重性 | 问题 | 描述 | 状态 |
|----------|-------|-------------|--------|
| **🔴 高** | #60084 | STAGING_REQ handler 竞态：decode_thread 与主线程操作未同步，导致 AttributeError 崩溃和 StagingAllocator 环形死锁 | [Open](https://github.com/sgl-project/sglang/issues/60084) |
| **🔴 高** | #60224 | `get_cutlass_w4a8_moe_mm_data` 未做校验：盲目的 int32 转换和越界写入（类型混淆） | [Open](https://github.com/sgl-project/sglang/issues/60224) |
| **🔴 高** | #57699 | `row_parallel_weight_loader` 静默丢弃超出 tp_size × shard size 的行 | [Open](https://github.com/sgl-project/sglang/issues/57699) |

### 中等（功能性）
| 严重性 | 问题 | 描述 | 状态 |
|----------|-------|-------------|--------|
| 🟡 | #59561 | Phi-3-mini-4k-instruct 在 aiter 后端返回不连贯文本（Triton 后端正常） | [Open](https://github.com/sgl-project/sglang/issues/59561) |
| 🟡 | #60263 | LTX-2 split RoPE Triton 算子对不支持的输入布局返回错误结果 | [Open](https://github.com/sgl-project/sglang/issues/60263) |
| 🟡 | #39597 | 启用 FlashInfer autotune 后贪婪解码不可复现（DFLASH） | [Open](https://github.com/sgl-project/sglang/issues/39597) |
| 🟡 | #60215 | sgl-router 以 HTTP 400 拒绝 Anthropic `tool_addition` 块 | [Open](https://github.com/sgl-project/sglang/issues/60215) |
| 🟡 | #60399 | sgl-router 对 passthrough 的 token-ID 补全提示按 JSON 字节数估算大小 | [Open](https://github.com/sgl-project/sglang/issues/60399) |
| 🟡 | #59884 | 调度器 sibling 在 NO_TOKEN 时被拒绝后，leader 发布前缀后仍保持锁定状态 | [Open](https://github.com/sgl-project/sglang/issues/59884) |
| 🟡 | #57725 | HiCache buffer_only：网格对齐的 GDN/Mamba checkpoint 限制了外部存储前缀复用（87.5% → 99.8%） | [Open](https://github.com/sgl-project/sglang/issues/57725) |

### CI / 基础设施
| 严重性 | 问题 | 详情 |
|----------|-------|---------|
| 🟠 | #17050 | main 分支 1 个 broken 测试、19 个 flaky 测试；近期已修复 973 个 |
| 🟠 | #42752 | 持续追踪 PR 测试 flaky 问题，通过 Claude Code 工作流（539 条评论） |

## 6. 对应用开发者的影响

**紧急行动项：**
- **生产环境避免在 aiter 后端使用 Phi-3-mini** — 在 Issue #59561 修复前，请切换至 Triton attention 后端
- **在 Blackwell 上使用 ModelOpt FP8 或 NVFP4 时，不要启用 `--enable-deterministic-inference`** — 在 PR #57395 合入前，输出仍为非确定性
- **若使用 hybrid GDN/full-attention 模型加外部存储，请关注 HiCache 前缀复用下降问题**（Issue #57725）

**战略性关注：**
- **Physical AI 路线图正在推进**：Physical AI serving、simulation 和 post-training 技术栈讨论（Issue #53203）预示 SGLang 正向文本 LLM 之外的领域（机器人学、具身 AI）扩展——请将其纳入长期基础设施规划
- **Rust 迁移进行中**：非 GPU 进程 Rust 迁移（Issue #23206）最终将改善启动时间并降低 Python 依赖开销
- **新 MoE 并行方案可用**：DualCol 张量并行（PR #60383）一旦合入，将嘉惠专家密集型模型部署

**NPU / AMD 用户：**
- Ascend NPU 支持日趋成熟，DSpark 和 DFlash2 优化正在落地
- AMD MI355X decode 瓶颈已通过 PR #60241 解决

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to:

1. Translate all text content while preserving the Markdown structure
2. Keep URLs, PR numbers, code references, file paths, config names, and version tags in their original English form
3. Use natural technical Chinese register - not literal word-for-word
4. Output ONLY the translation, no preamble or explanation
5. No markdown fences around the whole output

Let me translate section by section:

## 1. Today's Highlights
OpenCL 后端今日迎来了重要的内核改进，Q4_0/Q8_0 视图现在通过 dequant-to-f16 路径进行路由，flash attention 程序也支持磁盘缓存。WebGPU 现在会将所有兼容的适配器作为独立设备暴露出来，适用于多 GPU 系统。Metal 则优化了在统一内存上避免冗余 blit 拷贝的操作（MoE 卸载速度提升至 2 倍）。

## 2. Releases & Breaking Changes
Table to translate...

## 3. New Model & Hardware Support
- **WebGPU 多适配器支持：** 所有兼容的适配器现在都作为独立的 `WebGPU0`、`WebGPU1` 等设备暴露出来——这使得独显+集显组合和多 GPU 桌面系统得以支持。([#34298](https://github.com/ggml-org/llama.cpp/pull/34298))
- **OpenCL Adreno 7xx 分类：** 710、720、722、725、732、735、753 已加入 A7x 列表；修复了这些芯片上 GEMV escape 错误编译的问题。

</think>


# llama.cpp 日报 — 2026-12-22

## 1. 今日要闻

OpenCL 后端今日有多项重要内核改进落地：Q4_0/Q8_0 视图现已通过 dequant-to-f16 路径进行路由，flash attention 程序也支持磁盘缓存。WebGPU 现在会将所有兼容的适配器作为独立设备暴露出来，支持多 GPU 系统。Metal 则优化了在统一内存上避免冗余 blit 拷贝的操作（MoE 卸载速度提升至 2 倍）。

## 2. 版本发布与破坏性变更

| Build | 变更内容 | 说明 |
|-------|---------|------|
| **b13595** | OpenCL：MUL_MAT 中将 Q4_0 和 Q8_0 视图路由到 dequant-to-f16 路径 | [#35441](https://github.com/ggml-org/llama.cpp/pull/35441) |
| **b13594** | OpenCL：Q4_0 和 Q8_0 get_tensor 中遵循 view_src | [#35439](https://github.com/ggml-org/llama.cpp/pull/35439) |
| **b13593** | OpenCL：为 MoE q4_1/q5_0/q5_1/q5_k 添加 dp4a 二进制内核 host 端实现 | [#33640](https://github.com/ggml-org/llama.cpp/pull/33640) |
| **b13591** | OpenCL：将 flash attention 程序缓存到磁盘 | [#31484](https://github.com/ggml-org/llama.cpp/pull/31484) |
| **b13589** | WebGPU：将所有兼容适配器作为独立设备暴露 | [#34298](https://github.com/ggml-org/llama.cpp/pull/34298) |
| **b13588** | 配置重组：用户配置迁移至 `~/.config/llama`，应用数据迁移至 `~/.llama` | [#35229](https://github.com/ggml-org/llama.cpp/pull/35229) |
| **b13586** | 重构 chat 解析器为 `common_chat_dialect`，支持 reasoning effort 上限 | [#35332](https://github.com/ggml-org/llama.cpp/pull/35332) |

**配置迁移注意事项：** 首次运行时会将 `config.ini` 从 `~/.config/llama.cpp` 迁移到 `~/.config/llama`。请确保依赖此路径的工具链已同步更新。

## 3. 新模型与硬件支持

- **WebGPU 多适配器：** 所有兼容的适配器现在都作为独立的 `WebGPU0`、`WebGPU1` 等设备暴露出来——这使得独显+集显组合和多 GPU 桌面系统得以支持。（[#34298](https://github.com/ggml-org/llama.cpp/pull/34298)）
- **OpenCL Adreno 7xx 分类：** 710、720、722、725、732、735、753 已加入 A7x 列表；修复了这些芯片上 GEMV escape 错误编译的问题。（[#35470](https://github.com/ggml-org/llama.cpp/pull/35470)）
- **Falcon multi-query 模型转换：** 恢复了对 `multi_query: true` Falcon 模型的单 KV head 处理逻辑（tiiuae/falcon-7b）。（[#35478](https://github.com/ggml-org/llama.cpp/pull/35478)）
- **GLM-4 转换：** 修复了 HF 格式 GLM-4 权重转换时的 RMS norm epsilon 和上下文长度。（[#33780](https://github.com/ggml-org/llama.cpp/pull/33780)）

## 4. 性能与优化

| 领域 | 优化内容 | 效果 | PR |
|------|---------|------|-----|
| **Metal MoE 卸载** | 在统一内存上避免冗余 blit 拷贝 | 专家卸载速度提升至 2 倍 | [#34165](https://github.com/ggml-org/llama.cpp/pull/34165) |
| **OpenCL flash attention** | 程序磁盘缓存 | 消除重复编译开销 | [#31484](https://github.com/ggml-org/llama.cpp/pull/31484) |
| **OpenCL Q4_0/Q8_0** | 视图路由到 dequant-to-f16 路径 | 正确性 + 性能双提升 | [#35441](https://github.com/ggml-org/llama.cpp/pull/35441) |
| **MoE 缓存** | `--moe-cache-host-mib` 支持 pinned RAM 层 | 有可用主机内存时避免 SSD 抖动 | [#35485](https://github.com/ggml-org/llama.cpp/pull/35485) |
| **KV 卸载** | 将 K/V 保留在 pinned memory 中原地读取（CUDA） | 减少传输开销 | [#35384](https://github.com/ggml-org/llama.cpp/pull/35384) |
| **无缓存 attention** | 优化 attention mask 填充 | 每个 mask 仅需一次转换 | [#35270](https://github.com/ggml-org/llama.cpp/pull/35270) |
| **OpenCL KV cache shift** | 新增 F32→q8_0/q4_0 CPY 内核，32 位行运算 | shift 操作提速至 4 倍 | [#35030](https://github.com/ggml-org/llama.cpp/pull/35030) |
| **SYCL flash attention** | 在 mask scan 中包装 sequence index | 正确性修复 | [#35355](https://github.com/ggml-org/llama.cpp/pull/35355) |

**进行中的工作：**
- OpenCL：Adreno 830 的 QK normalization + RoPE 融合（[#28446](https://github.com/ggml-org/llama.cpp/pull/28446)）
- OpenCL：Adreno 窄权重 q4_0 的 trans-weight GEMM（[#30646](https://github.com/ggml-org/llama.cpp/pull/30646)）
- OpenCL：Adreno 830 Q6_K 瓦片 GEMM work-group 修复（[#31485](https://github.com/ggml-org/llama.cpp/pull/31485)）

## 5. 稳定性与回归问题

**高严重性：**

| 问题 | 后端 | 描述 | 状态 |
|------|------|------|------|
| [#33871](https://github.com/ggml-org/llama.cpp/issues/33871) | CUDA | Qwen4-35B-A3B 在约 2 万 token prefill 时开启 `-fa` 导致非法内存访问 | 进行中；2026-12-22 更新 |
| [#35175](https://github.com/ggml-org/llama.cpp/issues/35175) | CUDA | b13496 后在 Pascal (sm_61) 上 fused RMSNorm→q8_1 内核报错"Too many resources requested for launch"；b12991 正常 | 进行中 |
| [#34949](https://github.com/ggml-org/llama.cpp/issues/34949) | CUDA | Pascal 上类似的 RMSNorm 资源错误 | 已关闭；修复待发布 |

**中等严重性：**

| 问题 | 后端 | 描述 | 状态 |
|------|------|------|------|
| [#34760](https://github.com/ggml-org/llama.cpp/issues/34760) | Vulkan | AMD RDNA3 上 flash attention 出现 NaN：masked V 单元格负值产生 −0（FP16 差 1 ULP） | 进行中 |
| [#31509](https://github.com/ggml-org/llama.cpp/issues/31509) | Vulkan | Radeon 680M 上随机出现全 NaN logits；禁用 integer dot product 后正常 | 进行中 |
| [#34519](https://github.com/ggml-org/llama.cpp/issues/34519) | Vulkan | AMD Vega 集显在 head size 256 时标量 flash attention 寄存器溢出（慢约 30 倍） | 进行中 |
| [#27428](https://github.com/ggml-org/llama.cpp/issues/27428) | CUDA | Draft-MTP 在多 GPU 层切分下使 prompt 处理减半 | 进行中 |
| [#34598](https://github.com/ggml-org/llama.cpp/issues/34598) | CUDA | Qwen4exp 配合 `-sm tensor` 在 #34164 后降至约 10 t/s（depthwise conv 被移到 CPU） | 进行中 |

**已关闭的重要修复：**
- [#34981](https://github.com/ggml-org/llama.cpp/issues/34981) CUDA 在 `internal-ops.cu` 中编译错误（已修复）
- [#35211](https://github.com/ggml-org/llama.cpp/issues/35211) Muse-Glimmer 在 `--reasoning off` 时仍进行 thinking（已修复）

## 6. 对应用开发者的建议

**立即行动：**
1. **运行 MoE 模型的 Metal 用户** — 更新到最新构建，专家卸载吞吐量可提升约 2 倍。
2. **多 GPU 系统的 WebGPU 用户** — 现在可以进行显式设备选择；在 `WebGPU0`/`WebGPU1` 间测试工作负载以找到最优放置方案。
3. **Adreno 730/740/750/830 上的 OpenCL 用户** — 确保使用最新构建以获得正确的内核选择。
4. **配置迁移** — 如果你有脚本解析 `~/.config/llama.cpp`，请将路径更新为 `~/.config/llama`。

**需要关注的问题：**
- 使用 `--split-mode tensor` 在 CUDA 上运行 Qwen4-exp 时，建议暂定在 b13118 或更早版本，直到 [#34598](https://github.com/ggml-org/llama.cpp/issues/34598) 解决。
- CUDA Pascal (sm_61) 用户：在回归问题确认修复前，避免使用 fused RMSNorm 路径（[#35175](https://github.com/ggml-org/llama.cpp/issues/35175)）。
- Vulkan AMD 用户请关注 [#34760](https://github.com/ggml-org/llama.cpp/issues/34760) 和 [#31509](https://github.com/ggml-org/llama.cpp/issues/31509) 的修复进展。

**长期趋势：**
- 支持磁盘缓存 MoE 专家并允许配置 RAM 层级的努力（[#35485](https://github.com/ggml-org/llama.cpp/pull/35485)）表明，对超出 GPU+RAM 合计容量的模型的支持正在走向成熟——这对大型 MoE 部署具有参考价值。
- Chat dialect 重构支持 reasoning effort 上限，表明团队持续投资于 agent 级控制能力建设。

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

<think>The user wants me to translate the English technical report about Ollama GitHub data into Simplified Chinese. I need to:

1. Translate all the text content while keeping the Markdown structure
2. Keep all technical terms, URLs, issue numbers, version tags, etc. in their original form
3. Use natural technical Chinese suitable for a Chinese developer newsletter
4. Output ONLY the translation, no preamble or explanation

Let me translate section by section:

Title: "Ollama Digest — 2026-12-22" → "Ollama 动态 — 2026-12-22"

Section 1: Today's Highlights
- Need to translate naturally, keeping the technical context

Section 2: Releases & Breaking Changes
- Translate the table content
- Note the regression details

Section 3: New Model & Hardware Support
- Translate the table, keeping technical terms

Section 4: Performance & Optimization
- Translate the table and details

Section 5: Stability & Regressions
- Translate the tables and descriptions

Section 6: What This Means for Application Developers
- Translate the takeaways

Let me go through and translate carefully:
</think>


# Ollama 动态 — 2026-12-22

## 1. 今日要点

Ollama 社区正在积极修复 CUDA 后端的稳定性问题——v0.40.25 在 Windows 上引入了回归，导致大型模型在预热阶段崩溃（#20755）。此外，一个新的 MLX 分词器热路径已经合并（#20737, #20770），通过将基于字符串的 BPE 合并查找切换为 token ID 对查找，大幅缩短了编码时间。与此同时，桌面应用正在逐步完善文件附件处理能力，支持 Windows 编码的文本和 Word 文档（#20775, #20767）。

---

## 2. 版本发布与破坏性变更

| 项目 | 详情 |
|------|------|
| **无新版本发布** | 过去 24 小时内无标签版本发布。 |

**回归警告：** 从 **0.40.21 → 0.40.25** 自动更新后，Windows 上大型模型在加载时会出现崩溃，触发 `0xc0000409` / `"CUDA error: shared object initialization failed"`，错误来自 `cudaFuncSetAttribute(..., cudaFuncAttributeMaxDynamicSharedMemorySize, ...)`。该问题追踪于 [#20755](https://github.com/ollama/ollama/issues/20755)，尚无修复 PR。

---

## 3. 新模型与硬件支持

| 类别 | 项目 | Issue / PR | 状态 |
|----------|------|----------|--------|
| **MLX 引擎** | 支持 **Strands Decider v2**（基于 Gemma 4，2B–31B） | [#20738](https://github.com/ollama/ollama/issues/20738) | 公开功能请求 |
| **量化格式** | 支持导入 **KZ22 (.kz) 检查点**，可恢复到现有 GGUF | [#20776](https://github.com/ollama/ollama/issues/20776) | 公开功能请求 |
| **macOS / Metal** | MLX runner 现可**在无 NVIDIA GPU 时优雅拒绝** CUDA 启动，避免卸载时隐藏的 panic | [#20777](https://github.com/ollama/ollama/pull/20777) | 已合并 |
| **Windows / CUDA** | 集成测试现可在无 NVIDIA GPU 的 Windows 主机上**跳过 CUDA 设备错误** | [#20778](https://github.com/ollama/ollama/pull/20778) | 开放中 |

---

## 4. 性能与优化

| 组件 | 变更 | 影响 | PR / Issue |
|-----------|--------|--------|------------|
| **Go 分词器** | 移至 `tokenizer/` 根目录；共享 4 MiB piece 缓存；按 rank 提前合并字节对；使用 `encoding/json` 替代词汇表加载 | 显著提速（PR 正文中有基准测试） | [#20737](https://github.com/ollama/ollama/pull/20737) |
| **MLX BPE 编码** | 将基于字符串的合并查找（`left + " " + right` → hash）替换为 **token ID 对查找** | 消除每次合并步骤的冗余哈希开销 | [#20770](https://github.com/ollama/ollama/pull/20770) |
| **MLX 前缀缓存** | 重构 BPE 编码路径，避免将合并后的 span 哈希到 `Reverse` 以及将每个剩余 token 哈希到 map | 降低每个 token 的开销 | [#20770](https://github.com/ollama/ollama/pull/20770) |
| **Go 测试套件** | 移除真实超时/sleep，跳过 fsync，复用 fake 脚本，阻止 `mlx` 卸载时崩溃 | **最慢任务：17m 29s → 2m 42s；总 runner 时间：46m 46s → 7m 17s** | [#20730](https://github.com/ollama/ollama/pull/20730) |
| **下载层** | 协调共享 tensor blob 的并发下载，避免重复写入临时文件 | 减少冗余网络请求 | [#20781](https://github.com/ollama/ollama/pull/20781) |
| **VRAM 调度器** | 保护 `waitForVRAMRecovery` 防止 **uint64 下溢**——当空闲内存跌破预卸载基线时 | 正确性修复 | [#20779](https://github.com/ollama/ollama/pull/20779) |
| **长度失败上报** | 现在在上报长度失败时显示 `eval_count` 和请求的 `num_predict`；在读取部分响应前等待流式回调完成 | 更好的可观测性 | [#20762](https://github.com/ollama/ollama/pull/20762) |

---

## 5. 稳定性与回归

按严重程度排序：

### 🔴 高危 — 崩溃 / 数据丢失

| # | 问题 | 严重程度 | 说明 | 修复 PR |
|---|-------|----------|-------|--------|
| #20755 | **回归问题**：模型加载时崩溃，报 `0xc0000409` / CUDA shared-object 初始化失败（0.40.25，Windows） | **严重** | 影响大型模型；0.40.21 的回归 | 尚无 |
| #20761 | `muse-glimmer-1.5:30b`（IQ3_S）在 RTX 3080 Ti Laptop（sm_86）上崩溃，非法内存访问 | **高** | CUDA 13 后端；涉及 `cuda_v12` | 尚无 |
| #20655 | `fattn-mma-f16.cuh` 中 CUDA 崩溃（RTX 5060 Laptop，Blackwell）；`OLLAMA_FLASH_ATTENTION=0` 无法可靠禁用 flash attention | **高** | OEM 稳定版驱动 | 尚无 |
| #19891 | MLX runner：`qwen3.8-flash-next:125b-mlx` 的前缀缓存快照被换出但从未驱逐；**内存随不同提示词增长约 0.6 GiB** | **高** | macOS 27.2.1，M5 Ultra 256 GB | 尚无 |
| #20740 | 桌面应用：重命名对话会**擦除附件内容**（文件名保留，字节变为空） | **高** | 影响图片和文件附件 | 尚无 |

### 🟠 中危 — 正确性 / UX 缺陷

| # | 问题 | 严重程度 | 说明 | 修复 PR |
|---|-------|----------|-------|--------|
| #20773 | 保存为 **UTF-16 或 Windows-1252 的文本文件**被替换为 `[Binary file]` 占位符 | **中** | 影响常见 Windows 导出格式；PR #20775 已修复 | [开放中 #20775](https://github.com/ollama/ollama/pull/20775) |
| #20767 | **`.docx` 附件从未被读取**；模型收到 `[Binary file]` | **中** | 文件通过验证但服务端无提取逻辑 | 尚无 |
| #20743 | `HarmonyParser` 在 `lifetimeAcc` 中保留了整个流式输出的**未使用副本** | **中** | 每个响应浪费内存 | 尚无 |
| #20751 | Linux ROCm/CUDA iGPU：`use_mmap: true` **被忽略**，始终使用 `--load-mode dio` | **中** | 破坏大型 CPU 常驻 tensor 工作流 | 尚无 |
| #17638 | **工具调用被拒绝**：Ollama 拒绝了其自有的 `gpt-oss:20b` 模型生成的工具调用 | **中** | HTTP 500 "tool call 解析错误" | 尚无 |
| #20764 | 编辑消息时**替换同名附件**为第一个文件 | **中** | 多个 `image.png` 附件损坏 | 尚无 |
| #20753 | 在提示开头按 **Ctrl+K** 会从占位符中切掉一个字母并插入换行符 | **低-中** | UI 缺陷 | 尚无 |

### 🟢 低危 — 功能请求 / UX

| # | 项目 | PR |
|---|------|----|
| #20204 | 在桌面应用聊天 UI 中显示生成吞吐量（tokens/sec） | — |
| #20782 | `mistral-5-nano` 库页面宣传 vision 但所有标签均为纯文本 | — |
| #20744 | 在文档中优先推荐开源编程智能体 | — |
| #20208 | 在代理/隧道常见问题示例中添加认证警告 | — |

---

## 6. 对应用开发者的意义

| 领域 | 要点 |
|------|------|
| **Windows / CUDA 部署** | **目前请勿使用 0.40.25** 运行 Windows NVIDIA GPU 上的大型模型——Flash Attention 内核初始化时 `cudaFuncSetAttribute` 的回归正在破坏模型预热。请继续使用 0.40.21 或等待补丁。 |
| **MLX 用户（macOS Apple Silicon）** | 分词器重构（#20737, #20770）应在提示编码方面带来明显提速。如果你在高上下文、多样化提示的工作负载中运行 `qwen3.8-flash-next`，请关注 #19891——每个提示约 0.6 GiB 的泄漏会在长时间会话中耗尽内存。 |
| **桌面应用文件附件** | UTF-16 和 Windows-1252 文本文件将在 PR #20775 合并后正确解码。`.docx` 附件仍需服务端提取——如果你的应用依赖 Word 文档输入，请关注 [#20767](https://github.com/ollama/ollama/issues/20767) 的进展。 |
| **gpt-oss / Qwen 模型的工具调用** | 工具调用参数中的 NUL 字节会导致解析失败（#20397, #17638）。如果你使用这些模型生成工具调用，NUL 字节处理修复已在 PR [#20397](https://github.com/ollama/ollama/pull/20397) 中。 |
| **CI / 测试流水线** | Go 测试套件加速（从约 47 分钟降至约 7 分钟）意味着更快的反馈循环，并显著降低 runner 成本。 |
| **VRAM 调度** | `waitForVRAMRecovery` 中的 uint64 下溢保护（#20779）防止了在低内存 GPU 上的一类调度边缘情况 panic——如果你在紧张 VRAM 预算或多人模型配置下运行，这一点值得关注。 |

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. Let me carefully translate this following all the rules provided.

Key things to remember:
- Output ONLY the translation, no preamble
- Preserve Markdown structure exactly
- Keep URLs, version tags, issue/PR numbers, file paths as-is
- Use natural technical Chinese register
- Keep all tables with their formatting
- Don't translate project names, slugs, etc.

Let me translate section by section:

**Title:**
# LiteLLM 每日摘要 — 2026-12-22

**Section 1:**
## 1. 今日要点

Two P1 bugs demand immediate attention → 两个 P1 级漏洞需要立即关注

"budget enforcement for per-key and per-user `max_budget` is being bypassed" → per-key 和 per-user `max_budget` 的预算强制执行被绕过

"v1.82.3 (24 comments, no fix PR yet)" → v1.82.3（24 条评论，尚无修复 PR）

"and a v1.108.0 MCP gateway regression" → 以及 v1.108.0 MCP 网关的回归问题

"is causing `tools/list` calls to block 18–50 seconds on legacy subscription listeners" → 导致 `tools/list` 调用在旧版订阅监听器上阻塞 18–50 秒

"On the positive side" → 正面来看

"token-count fix for Bedrock Mantle Claude deployments landed as duplicate PRs" → Bedrock Mantle Claude 部署的 token-count 修复以重复 PR 的形式合并

"the Nebius provider was re-routed to Token Factory" → Nebius provider 被重新路由到 Token Factory

"with `reasoning_effort` forwarding enabled" → 并启用了 `reasoning_effort` 转发


Now I need to handle the section on releases and breaking changes. No new releases were tagged in the last 24 hours, but there are open PRs with changes that haven't shipped yet — these should be flagged as breaking changes. I should mention the specific PR numbers and what they modify so readers know what to expect.

For the token counting issue with Bedrock Mantle Claude, that's a significant change that will affect cost accounting accuracy. The SQS health check modification is also notable since it changes how `/health` behaves in SQS deployments. The Postgres login refusal now returns 503 instead of 401, which preserves spend logs instead of losing them, and the response cache optimization that allows requests with identical content to share a cache entry across different message field orderings is a performance improvement.

There's also a known regression in v1.114.0 where the Admin UI is missing from PyPI wheels, leaving `/ui` returning 404 — this should be highlighted as a breaking change users need to be aware of. Now I'm moving into the new model and hardware support section to document what providers and models are being added.

Looking at the provider updates, Nebius is being rerouted from AI Studio to Token Factory with proper `reasoning_effort` parameter forwarding, while Bedrock Mantle Claude deployments now correctly route `count_tokens` to Mantle for the newer models. There's also work on Bedrock GovCloud and India regions to remove the `between_tools` flag. I'm also noting a bug where `/v1/messages/count_tokens` returns 404 for certain Bedrock models due to missing cost map entries. Then there's a performance section covering response caching improvements.

Response caching now deduplicates requests that are semantically identical but have message fields in different orders, and usage-based routing has been fixed to handle deployment IDs containing colons properly. The MLflow logging regression is being addressed, and I'm checking on the Argilla logging situation.

Looking at the stability issues, there are several P1 problems without fix PRs yet — budget enforcement is being bypassed in v1.82.3, MCP tools listing is blocking in v1.108.0, and the Admin UI is missing from PyPI in v1.114.0. For P2 issues, some already have fixes while others don't, including tool message translation problems and finish reason reporting that needs attention. I'm continuing through the list of issues and fixes. There's a regression with response cache keys lacking separators, which could cause collisions when field values concatenate. The Activity tab for auto-router is also broken—it filters by strategy name instead of the correct `model_group` field. Now I'm moving into what this means for developers, starting with deployment considerations.

For budget enforcement, teams should stay on v1.82.2 or earlier until the bypass issue is resolved. The Admin UI problem in v1.114.0 can be avoided by downgrading to 1.113.5 or waiting for a patch. Upgrading to 1.114.1 is worth considering for teams using Bedrock Mantle Claude models to get accurate token counts, or if clients send requests with varying message field orders to benefit from cache normalization. Nebius users should verify their requests reach Token Factory after the upgrade. The MCP gateway remains fragile in v1.108.0+ for certain workflows, and there are multiple independent bugs affecting router retry logic that warrant careful consideration.

I should also account for the SQS health check behavior change in PR #60406, which may cause `/health` to return different statuses than before—alerting rules need updating to match. For the technical Chinese translation, I'll use standard IT terminology like "服务网关" for gateway, "推送" for push, "补丁" for patch, and keep model names and API identifiers as-is.
</think>


# LiteLLM 每日摘要 — 2026-12-22

## 1. 今日要点

两个 P1 级漏洞需要立即关注：v1.82.3 中 per-key 和 per-user `max_budget` 的预算强制执行被绕过（24 条评论，尚无修复 PR）（[#26672](https://github.com/BerriAI/litellm/issues/26672)），以及 v1.108.0 MCP 网关的回归问题导致 `tools/list` 调用在旧版订阅监听器上阻塞 18–50 秒（[#50065](https://github.com/BerriAI/litellm/issues/50065)）。正面来看，Bedrock Mantle Claude 部署的 token-count 修复以重复 PR 的形式合并（[#59049](https://github.com/BerriAI/litellm/pull/59049)、[#60438](https://github.com/BerriAI/litellm/pull/60438)），Nebius provider 已重新路由至 Token Factory，并启用了 `reasoning_effort` 参数转发（[#60439](https://github.com/BerriAI/litellm/pull/60439)）。

## 2. 发布与破坏性变更

过去 24 小时内无新版本 tag。以下为已合并但尚未发布的 PR 中包含的变更：

| 变更内容 | PR | 影响 |
|---|---|---|
| `count_tokens` 现在直接向 Mantle 请求 Bedrock Mantle Claude 部署的 token 数（修正计费准确性） | [#59049](https://github.com/BerriAI/litellm/pull/59049)、[#60438](https://github.com/BerriAI/litellm/pull/60438) | **破坏性**：影响成本核算逻辑 |
| SQS 健康检查现于投递失败时报告 unhealthy（此前始终返回 healthy） | [#60406](https://github.com/BerriAI/litellm/pull/60406) | 改变 SQS 部署下 `/health` 的行为 |
| Postgres 登录拒绝现返回 503（调用方可重试）并保留 spend logs，不再返回 401 + 日志丢失 | [#60440](https://github.com/BerriAI/litellm/pull/60440) | 改变数据库不可用时的错误语义 |
| 响应缓存现支持不同顺序请求键共享缓存条目 | [#59061](https://github.com/BerriAI/litellm/pull/59061) | 减少客户端以不同消息顺序发送语义等价请求时的冗余开销 |

**⚠️ 已知回归：** `litellm==1.114.0` 的 PyPI wheel 不包含 Admin UI 资源包 — `litellm/proxy/_experimental/out/` 目录缺失，导致 `/ui` 返回 404（[#59341](https://github.com/BerriAI/litellm/issues/59341)）。

## 3. 新模型与硬件支持

| Provider / 模型 | 变更 | PR / Issue |
|---|---|---|
| **Nebius** — 全系列模型 | 从 AI Studio 重新路由至 **Token Factory** 端点；`reasoning_effort` 参数现已正确转发 | [#60439](https://github.com/BerriAI/litellm/pull/60439) |
| **Bedrock Mantle** — Claude 部署 | `count_tokens` 现正确路由至 Mantle，适用于 Fable 5.1、Fable 5.2、Opus 5.6、Sonnet 5.6 | [#59049](https://github.com/BerriAI/litellm/pull/59049)、[#60438](https://github.com/BerriAI/litellm/pull/60438) |
| **Bedrock GovCloud & India** — Sonnet 5.6 | 移除 `between_tools`（thinking 模式）标志；此前这些区域会返回不明确的 Bedrock 400 | [#60394](https://github.com/BerriAI/litellm/pull/60394) |

**Bug 注记：** `/v1/messages/count_tokens` 对 Bedrock Claude Fable 5.1/5.2、Opus 5.6、Sonnet 5.6 返回 404，原因是 cost map 缺少对应的 `token_count_model` 条目（[#60296](https://github.com/BerriAI/litellm/issues/60296)）。

## 4. 性能与优化

| 领域 | 详情 | PR |
|---|---|---|
| **响应缓存** | 内容相同但消息字段顺序不同的请求现共享缓存条目，消除冗余模型调用 | [#59061](https://github.com/BerriAI/litellm/pull/59061) |
| **按用量路由 v2** | ID 中包含冒号的部署（如 `azure:eu`）现已正常接收流量 — 此前接收量为零 | [#60403](https://github.com/BerriAI/litellm/pull/60403) |
| **CLI 自动更新** | `lite` 现支持后台每日自动升级，并提供按需 `lite update` 命令 | [#55536](https://github.com/BerriAI/litellm/pull/55536) |
| **MLflow 日志** | 修复回归问题：MLflow logger 曾从共享请求数据中剥离 `tools`、`tool_choice` 和 `user`，导致下游 logger 数据缺失 | [#60411](https://github.com/BerriAI/litellm/pull/60411) |
| **Argilla 日志** | 分数采样率和配置的批量大小现已正确生效（此前被忽略） | [#60412](https://github.com/BerriAI/litellm/pull/60412) |

## 5. 稳定性与回归问题

**P1 — 生产级影响，尚无修复 PR：**

- **预算强制执行被绕过**（v1.82.3）：超出限额后 per-key 和 per-user 的 `max_budget` 约束失效 — [#26672](https://github.com/BerriAI/litellm/issues/26672)
- **MCP `tools/list` 阻塞 18–50 秒**（v1.108.0）：旧版订阅监听器在收到 `notifications/initialized` 后卡住 — [#50065](https://github.com/BerriAI/litellm/issues/50065)
- **Admin UI 不在 PyPI 包中**（v1.114.0）：pip 安装的 proxy 上 `/ui` 返回 404 — [#59341](https://github.com/BerriAI/litellm/issues/59341)

**P2 — 重要正确性/性能问题，其中数项已有修复 PR：**

| Issue | 严重性 | 修复 PR |
|---|---|---|
| 翻译 Anthropic → OpenAI 工具消息时丢失 `tool_result.is_error` | 正确性 | — |
| provider 故障（network_error、abort、MALFORMED_FUNCTION_CALL）的 `finish_reason` 报告为 `"stop"` 而非失败状态 | 正确性 | — |
| Router 流式回退恢复时忘记已尝试过的目标，在达到 `max_fallbacks` 前反复 ping-pong | 可靠性 | [#60105](https://github.com/BerriAI/litellm/issues/60105) |
| `enforce_model_rate_limits` 硬编码 `num_retries=0`，RPM/TPM 耗尽时无法回退至健康的同组部署 | 可靠性 | [#60098](https://github.com/BerriAI/litellm/issues/60098) |
| Anthropic 流式请求在 `num_retries=0` 时忽略 `context_window_fallback` | 可靠性 | [#60100](https://github.com/BerriAI/litellm/issues/60100) |
| Guardrail 拦截在重试时不生效（无状态拦截被重试） | 可靠性 | [#60095](https://github.com/BerriAI/litellm/issues/60095) |
| `LATENCY_BUCKETS` 在 0.1s 与 0.5s 之间存在缺口，使 P95 膨胀至 ~4 倍，触发误报性能问题告警 | 可观测性 | [#54682](https://github.com/BerriAI/litellm/issues/54682) |
| 失败的 proxy 调用在 GC 前持有完整请求体 — 20 MiB body 时每 16 次失败增长 1 GiB | 内存 | [#52278](https://github.com/BerriAI/litellm/issues/52278) |
| 响应缓存 key 字段间缺少分隔符 — 字段值拼接时可能发生碰撞 | 正确性 | [#59079](https://github.com/BerriAI/litellm/issues/59079) |
| Auto-router Activity 标签页始终为空 — 以 strategy name 而非 `model_group` 过滤 | 可观测性 | [#60217](https://github.com/BerriAI/litellm/issues/60217) |

## 6. 对应用开发者的影响

**立即部署：**
- 如依赖 `max_budget` 进行成本控制，在 [#26672](https://github.com/BerriAI/litellm/issues/26672) 修复前保持 v1.82.2 或更早版本。
- 使用 Admin UI 的用户应避免 v1.114.0 — 回退至 1.113.5 或等待补丁。

**评估升级以获取：**
- 使用 **Bedrock Mantle Claude** 模型的团队：token-count 修复（[#59049](https://github.com/BerriAI/litellm/pull/59049)）将使你的用量报告与 Mantle 实际计费对齐。
- 客户端以不同顺序发送等价请求的应用：缓存 key 归一化修复（[#59061](https://github.com/BerriAI/litellm/pull/59061)）将减少冗余开销。
- 使用 **Nebius** 的用户：升级至此修复后验证请求是否已到达 Token Factory。

**密切关注：**
- MCP 网关在 v1.108.0+ 对发送旧版 `notifications/initialized` 的客户端（如 Open WebUI）稳定性仍然脆弱。如你管理 MCP 集成，请密切监控 `tools/list` 延迟。
- Router 重试逻辑当前有多个独立 bug 在处理中（context window fallback、rate-limit 硬编码、回退目标遗忘）。如你运行带回退的复杂多部署路由，在部署任何 1.114.x 版本前对重试行为进行压力测试。
- [#60406](https://github.com/BerriAI/litellm/pull/60406) 中的 SQS 健康检查行为变更意味着 `/health` 可能在以前通过的地方开始返回 unhealthy — 请相应更新告警规则。

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to:

1. Translate all the text while preserving the exact markdown structure
2. Keep URLs, issue/PR numbers, code references, and technical identifiers in their original form
3. Use natural technical Chinese suitable for a developer newsletter
4. Output ONLY the translation - no preamble or explanation
5. No markdown fences around the output

Let me translate section by section:

Title: "Unsloth AI Digest — 2026-12-22" → "Unsloth AI 技术速报 — 2026-12-22"

Section 1: Today's Highlights
- Translate naturally while keeping technical terms
- "auto-compaction improvements" → 自动压缩优化
- "graceful recovery" → 优雅恢复
- "Claude Desktop and Claude CLI integration" → Claude Desktop 与 Claude CLI 集成

Section 2: Releases & Breaking Changes - Table
- Keep version numbers, URLs as-is
- Translate descriptions naturally

Section 3: New Model & Hardware Support - Table
- Keep hardware codenames (gfx1200, gfx1201, etc.)
- Translate status and descriptions
- "Active bug" → 活跃问题
- "Open request" → 开放请求
- "New bug" → 新问题

Section 4: Performance & Optimization
- Subsections: Landed/Merged and In Progress
- Keep PR numbers and technical terms

Section 5: Stability & Regressions - Table
- Keep issue numbers
- Translate severity levels:
  - 🔴 High → 🔴 高
  - 🟡 Medium → 🟡 中
  - 🟢 Low → 🟢 低
- Translate status: Open/Closed appropriately
- Translate issue descriptions naturally

Section 6: What This Means for Application Developers - Table


- Keep technical terms and PR/issue numbers
- Translate implications and action items

I'll proceed with translating each section, maintaining the structure and technical accuracy while adapting to natural Chinese technical language.
</think>


# Unsloth AI 技术速报 — 2026-12-22

## 1. 今日要闻

Unsloth 发布 **v0.1.940-beta**，带来重大自动压缩优化升级，支持在运行中的工具调用、文件编辑和推理会话之间进行优雅恢复。本次版本还新增了 **Claude Desktop 与 Claude CLI 集成**，可连接 Unsloth 本地模型。与此同时，社区正积极处理 AMD GPU 稳定性问题——ROCm（gfx1200/gfx1201）和 Windows ROCm APU 上出现多个问题，另有一份关于 Windows 内存泄漏导致 Drive C 空间持续增长的报告有待解决。

---

## 2. 版本发布与重大变更

| 版本 | 变更概要 | 链接 |
|---------|----------------|------|
| **v0.1.940-beta** | 自动压缩阈值现可配置；支持在工具调用、文件编辑和推理过程中优雅恢复；Claude Desktop 与 Claude CLI 现可连接 Unsloth 本地模型 | [Release](https://github.com/unslothai/unsloth/releases) |

> **注意：** 摘要中的紧凑标签"More accurate + adjustable Auto-comp"似为截断文本。完整说明有待上游文档更新。

---

## 3. 新模型与硬件支持

| 类别 | 项目 | 状态 | 链接 |
|----------|------|--------|------|
| **新集成** | Claude Desktop / Claude CLI → 通过 Unsloth 连接本地模型 | v0.1.940-beta 新增 | [#14487](https://github.com/unslothai/unsloth/issues/14487) |
| **AMD ROCm (gfx1201)** | Qwen4-35B-A3B — 在 Radeon AI PRO R9700 上出现非有限值 logits | 活跃问题 | [#24619](https://github.com/unslothai/unsloth/issues/24619) |
| **AMD RDNA4 (gfx1200)** | QLoRA 在 RX 9060 XT 上以 `HIP error: illegal memory access` 中止 | 活跃问题 | [#18403](https://github.com/unslothai/unsloth/issues/18403) |
| **AMD Strix Halo** | 在 AMD Ryzen AI MAX+ 395 上原生支持 HRX-Loom 推理引擎的功能请求 | 开放请求 | [#24596](https://github.com/unslothai/unsloth/issues/24596) |
| **Intel Arc A770** | Qwen3-14B GGUF 在 Vulkan 推理时出现可复现的失败 | 新问题 | [#24771](https://github.com/unslothai/unsloth/issues/24771) |
| **Windows ROCm APU** | llama.cpp `--fit` 应在分页 WDDM 堆上保持在 RAM 内 | PR 审核中 | [#18352](https://github.com/unslothai/unsloth/pull/18352) |

---

## 4. 性能与优化

### 已合并
- **JSONL 种子预览优化** — Studio 现将 pandas 解析限制在请求的行数范围内，而非加载整个文件。修复了 10 行预览却扫描整个 JSONL 上传文件的问题。 ([#24872](https://github.com/unslothai/unsloth/pull/24872))
- **批量快速分词器调用** — `RawTextDataLoader` 现每次最多批处理 256 条记录或 256,000 字符，替代逐条调用分词器。 ([#24871](https://github.com/unslothai/unsloth/pull/24871))
- **修复 text-only 加载的过时分片索引问题** — 防止模型文件更新后因旧分片索引未清除导致解码器权重缺失。 ([#24870](https://github.com/unslothai/unsloth/pull/24870))
- **CUDA 上 ngram-mod → DFlash2 链式调用** — Muse Glimmer 1.5 30B 现使用 `--spec-type ngram-mod,draft-dflash` 并调优匹配参数，以获得更好的投机解码效果。 ([#24842](https://github.com/unslothai/unsloth/pull/24842))
- **BT.709 色彩矩阵支持** — 视频播放现正确读取 BT.709 色彩标签，修复了 MiniMax-H3 片段中高达 23 级的饱和度色彩错误。 ([#24900](https://github.com/unslothai/unsloth/pull/24900))

### 进行中
- **原生 Memory V2** — Studio 的结构化记忆、人物设定档案和记忆管理 UI。 ([#23179](https://github.com/unslothai/unsloth/pull/23179))
- **AMD APU 上的 FLUX.3 FP8** — 修复在 AMD APU 上与聊天模型同时加载图像模型时的 fit-check 失败问题。 ([#22602](https://github.com/unslothai/unsloth/pull/22602))
- **OpenUI 原生生成式 UI** — 视觉输出（图表、表单、计算器）的声明式渲染（实验性功能，可选开启）。 ([#22531](https://github.com/unslothai/unsloth/pull/22531))

---

## 5. 稳定性与性能回退

按严重程度和社区关注度排序：

| 严重程度 | 问题 | 详情 | 状态 | 链接 |
|----------|-------|---------|--------|------|
| **🔴 高** | Windows 内存泄漏 | Drive C 每个会话丢失 200–400 MB，无自动清理机制 | 开放（8 条评论） | [#14487](https://github.com/unslothai/unsloth/issues/14487) |
| **🔴 高** | ROCm 非有限值 logits | Qwen4-35B-A3B 在 R9700 (gfx1201) 上投机解码时崩溃 | 开放（6 条评论） | [#24619](https://github.com/unslothai/unsloth/issues/24619) |
| **🔴 高** | QLoRA HIP 错误 | RX 9060 XT (gfx1200) 融合内核中出现 `illegal memory access` | 开放（6 条评论） | [#18403](https://github.com/unslothai/unsloth/issues/18403) |
| **🟡 中** | 长对话分词延迟 | 因每次新消息都重新统计整个历史记录，导致约 180 条消息的对话在生成前等待 60–90 秒 | 开放（3 条评论） | [#21257](https://github.com/unslothai/unsloth/issues/21257) |
| **🟡 中** | Metal 解码回退 CPU | Inkling 2 解码注意力在 macOS Metal 上回退到 CPU（慢 2–5 倍），自 llama.cpp b12966 起 | 已关闭（修复中） | [#24213](https://github.com/unslothai/unsloth/issues/24213) |
| **🟡 中** | Windows MTP 回退 | `GGML_CUDA_KEEPALIVE=1` 导致投机解码吞吐量下降 3–4 倍 | 已关闭（修复中） | [#24671](https://github.com/unslothai/unsloth/issues/24671) |
| **🟡 中** | 梯度累积静默禁用 | SFTTrainer 上逐层梯度累积因 `_INSTANCE_OK` 缺少 `_save_optimizer_and_scheduler` 而被禁用 | 已关闭（修复中） | [#24691](https://github.com/unslothai/unsloth/issues/24691) |
| **🟡 中** | Windows block_swap 重复计数 | 存在分页文件时主机缓冲区重复计数；96 GB 内存系统上 `_host_reserve` 无上限导致不必要的磁盘溢出 | 已关闭（修复中） | [#24692](https://github.com/unslothai/unsloth/issues/24692) |
| **🟢 低** | API 系统角色顺序 | 聊天补全 API 将系统角色消息置于末尾而非开头 | 开放（3 条评论） | [#24554](https://github.com/unslothai/unsloth/issues/24554) |
| **🟢 低** | Intel A770 Vulkan 失败 | Qwen3-14B GGUF 在 Vulkan 推理时出现非有限值 logits | 新问题（1 条评论） | [#24771](https://github.com/unslothai/unsloth/issues/24771) |

---

## 6. 对应用开发者的影响

| 领域 | 影响 | 建议操作 |
|------|-------------|--------|
| **Windows 桌面用户** | 内存泄漏问题（每会话 200–400 MB）尚未解决；长时间运行时需监控 Drive C 空间。 | 关注 [#14487](https://github.com/unslothai/unsloth/issues/14487)；在修复前考虑定期重启应用。 |
| **AMD ROCm 部署** | Qwen4-35B-A3B 和 QLoRA 微调在 RDNA4/ROCm 6.x 硬件上存在活跃问题。投机解码在这些配置上不可靠。 | 在 [#24619](https://github.com/unslothai/unsloth/issues/24619) 和 [#18403](https://github.com/unslothai/unsloth/issues/18403) 解决前，避免在 gfx1200/gfx1201 上使用 MTP 投机解码。 |
| **长对话 Agent** | 每次新消息都重新统计 token 数，导致大型历史记录出现 60–90 秒的前置等待，直接影响 Agent 响应速度。 | 关注 [#21257](https://github.com/unslothai/unsloth/issues/21257)；考虑使用提示截断或会话分割作为临时方案。 |
| **聊天 API 消费者** | 系统角色消息可能以错误顺序注入聊天补全 API 调用中。 | 验证 API 响应中的消息顺序；关注 [#24554](https://github.com/unslothai/unsloth/issues/24554)。 |
| **Windows/CUDA 投机解码** | `GGML_CUDA_KEEPALIVE=1` 默认配置导致 MTP 吞吐量下降 3–4 倍。 | 暂时禁用 `GGML_CUDA_KEEPALIVE` 或等待 [#24671](https://github.com/unslothai/unsloth/issues/24671) 修复。 |
| **新功能机会** | Claude Desktop/CLI 现可路由到本地 Unsloth 模型；OpenUI 原生生成式 UI 已实验性可用。 | 评估 Claude Desktop 集成用于混合云/本地工作流；通过 [#22531](https://github.com/unslothai/unsloth/pull/22531) 试用 OpenUI 渲染。 |
| **微调工作负载** | SFTTrainer 上的梯度累积可能被静默禁用；优化器状态未正确保存。 | 在训练日志中验证 `layer_major_gradient_accumulation` 行为；参见 [#24691](https://github.com/unslothai/unsloth/issues/24691)。 |

---

*本速报基于 github.com/unslothai/unsloth 2026-12-22 的活动数据生成。*

</details>

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*
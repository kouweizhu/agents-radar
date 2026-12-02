# AI 基础设施日报 2026-12-03

> 生成时间: 2026-12-02 17:47 UTC | 覆盖项目: 6 个

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## 横向对比

<think>The user wants me to translate the entire English technical report into Simplified Chinese, maintaining the Markdown structure exactly while using natural technical Chinese register. Let me translate this carefully, preserving all formatting, tables, code references, project names, version numbers, etc.
</think>


# AI Infrastructure 生态系统 — 跨项目对比报告
**日期：** 2026-12-03 | **覆盖范围：** vLLM · SGLang · llama.cpp · Ollama · LiteLLM · Unsloth

---

## 1. 生态系统总览

AI 推理基础设施层正在三个方向上同步推进稳定化：**Blackwell 世代 NVIDIA 硬件适配**（RTX PRO 6000 SM120、GB200/GD200）、**AMD ROCm 支持深度增强**（MI350/MI355、gfx950、gfx1150/gfx1151 APU），以及向 **Rust 服务前端**（vLLM 的 `vllm serve`、llama.cpp 的 Rust server）的悄然架构迁移。活跃度最高依然是纯推理引擎（vLLM 拥有 500 个 open PR），但 llama.cpp 广泛的后端多样性和 LiteLLM 的网关定位赋予了它们独特且不可替代的角色。在全部六个项目中，**稳定债**是主导主题：随着功能面扩张速度快于稳定化迭代周期，主动 Crash 回归、内存泄漏和 OOM 路径正在成倍增加。

---

## 2. 活跃度对比

| 项目 | Open Issues | Open PRs | 24h 内 Releases | 发布节奏 |
|---------|:-----------:|:--------:|:--------------:|:---------------:|
| **vLLM** | 204 | 500 | 0 | 约双周发版 |
| **SGLang** | 15 | 50 | 0 | 约每周发版 |
| **llama.cpp** | ~240+ | 386 | 10 次提交 | 滚动发布 |
| **Ollama** | 15 | 50 | 0 | 约双周发版 |
| **LiteLLM** | 20 | 50 | 3（rc + 稳定版 + LTS） | 约每日发版 |
| **Unsloth** | 33 | 386 | 0 | 滚动发布 |

**关键观察：**

- **vLLM** 的 open 工作量最大（500 个 PR）。PR 与 issue 的比例（约 2.5×）反映了活跃的功能开发，而非仅仅是缺陷修复的忙碌。
- **llama.cpp** 和 **Unsloth** 均承载约 386 个 open PR，但 llama.cpp 的 PR 覆盖范围更广（12+ 后端、数十种架构）。Unsloth 的 PR 偏向微调集成而非内核开发。
- **LiteLLM** 是该组中发布最频繁的，同时维护 stable 和 LTS 两条分支。新增的 v1.108.22 LTS 锚点标志着生产环境稳定化已趋于成熟。
- **SGLang** 和 **Ollama** 的 open issue 数量相对精简，这可能意味着其用户群在问题上报上不够积极，或者 issue 分流工作较为激进。但 SGLang 的 CI 不稳定性（1 broken、7 flaky）是一个质量信号隐患。

---

## 3. 模型支持竞赛

| 模型 / 架构 | vLLM | SGLang | llama.cpp | Ollama | LiteLLM | Unsloth |
|---------------------|:----:|:------:|:---------:|:------:|:-------:|:-------:|
| **DeepSeek-V4-Pro** | 🔴 存在问题（hang） | — | — | — | 通过 proxy（有问题） | — |
| **Inkling 2 / DFlash** | ✅ ROCm | ✅ 不适用 | ✅ 支持 DFlash | 🔴 存在问题（空响应） | 通过 proxy | — |
| **Qwen3-Next** | — | — | — | — | — | ✅ Expert parallel |
| **Mixtral（expert parallel）** | — | — | — | — | 通过 proxy | ✅ vLLM EP |
| **GLM-5.3/5.4** | 🔴 ROCm 问题 | — | ✅ GLM5-Next | — | ✅ Baseten | — |
| **Gemma 4** | — | — | — | ✅ Tool calls | 通过 proxy | — |
| **MiniCPM-V 4.6** | ✅ 已修复 | — | — | — | 通过 proxy | — |
| **Nemotron 3.5 ASR** | ✅ 已申请支持 | — | — | — | — | — |
| **Amazon-FMR/Ergo** | — | — | ✅ GGUF | — | — | — |
| **Olala（Mamba-3 MIMO）** | — | — | ✅ 新增 | — | — | — |
| **Mistral Multimodal Embed** | — | — | — | ✅ 已申请支持 | — | — |

**竞赛排行榜：**

- **NVIDIA Blackwell 覆盖最佳：** vLLM（MI350 上 nvfp4 per-token、RTX PRO 6000 SM120）和 SGLang（今日 7 个协同 SM100/SM120 PR）
- **AMD ROCm 覆盖最佳：** llama.cpp（最广泛的后端）、vLLM（MI355X、MI350）、SGLang（QSA FP8）
- **新架构支持最佳：** llama.cpp（GLM5-Next、Olala、SVE ARM 路径）
- **微调支持最佳：** Unsloth（Mixtral EP、Qwen3-Next EP、FSDP2 frozen embeddings、CPU GGUF LoRA）
- **Agentic/网关支持最佳：** LiteLLM（模型多样性最多、tool calling、Teams、guardrails）

**今日最大 Gap：** DeepSeek-V4-Pro 在 vLLM 上（多节点 hang）和通过 LiteLLM proxy（Azure AI — context window 报错）上均存在问题，是目前最难稳定部署的模型。

---

## 4. 性能前沿

| 优化方向 | 涉及项目 | 今日重点工作 |
|-------------------|----------------|-------------------|
| **KV Cache 优化** | vLLM、SGLang、llama.cpp | vLLM：FlashInfer + ROCm KV view 缓存；llama.cpp：Q2_0M KV 量化提案 |
| **投机解码（Speculative Decoding）** | vLLM、SGLang、llama.cpp | vLLM：Gated DeltaNet 的 ReplaySSM；llama.cpp：GLM5-Next DFlash；SGLang：DSpark 插件运行时 |
| **低精度量化** | vLLM、llama.cpp、Unsloth | vLLM：MI350 上 NVFP4 per-token；llama.cpp：float4 向量化（+5.9%）；Unsloth：int8 LoRA sm75 |
| **分布式 / 多卡** | vLLM、SGLang、Unsloth | vLLM：DeepEP + float16 修复；SGLang：自适应 prefill 预算；Unsloth：GGUF 并行路由修复 |
| **内存管理** | vLLM、Ollama、Unsloth | vLLM：可扩展 KV cache OOM（bug）；Ollama：VRAM 核算修复；Unsloth：GGUF offload 自动容量调整 |
| **注意力内核** | vLLM、llama.cpp、SGLang | vLLM：FlashInfer 内核在调用点打包；llama.cpp：Vulkan soft_max 行级优化 |
| **MoE / Expert 路由** | vLLM、SGLang、Unsloth | vLLM：EPLB offload 提案；SGLang：Vulkan MoE 子群比特排序；Unsloth：packed expert 缩放修复 |
| **Agentic / 流式** | SGLang、Ollama、LiteLLM | SGLang：gRPC KV cache 流式传输；Ollama：SSE 错误传播；LiteLLM：llm_as_a_judge 递归修复 |
| **后端多样性** | llama.cpp、Unsloth | llama.cpp：SVE i8mm ARM、Metal GET_ROWS、SYCL OUT_PROD；Unsloth：ExLlamaV3 + Strata 引擎 |

**投入最集中的方向：** 今日最清晰的投资向量是 **投机解码 + KV Cache 协同设计** — 团队同时在草稿接受率（DFlash、Gated DeltaNet、ReplaySSM）、KV 复用（view 缓存、cartography）和内存布局（NVFP4 per-token、Q2_0M KV）上发力。这一汇聚表明，未来 6–12 个月，长上下文 agentic 工作负载的端到端延迟将迎来显著改善。

---

## 5. 分层定位

```
┌─────────────────────────────────────────────────────┐
│              APPLICATION / AGENT LAYER              │
│         (tool use, multi-turn, RAG pipelines)       │
└──────────────────────┬──────────────────────────────┘
                       │ HTTP / SSE / gRPC
┌──────────────────────▼──────────────────────────────┐
│           GATEWAY / ORCHESTRATION LAYER             │
│  LiteLLM (proxy, Teams, guardrails, cost control)   │
│  Ollama (local desktop/server, UX-focused)          │
└──────────────────────┬──────────────────────────────┘
                       │  OpenAI-compatible / custom API
┌──────────────────────▼──────────────────────────────┐
│              INFERENCE ENGINE LAYER                 │
│  vLLM     — high-throughput TP/PP/SP, Rust frontend │
│  SGLang   — scheduler control, Blackwell optimized  │
│  llama.cpp — widest backend diversity, OSS embedded │
└──────────────────────┬──────────────────────────────┘
                       │  CUDA / HIP / SYCL / Vulkan / Metal
┌──────────────────────▼──────────────────────────────┐
│           TRAINING / FINE-TUNING LAYER              │
│  Unsloth  — DDP/FSDP2, LoRA, GRPO, GGUF training   │
└─────────────────────────────────────────────────────┘
```

**关键定位说明：**

- **vLLM** 是云端部署的默认生产推理引擎（TP/PP/SP、FlashAttention、投机解码）。其 Rust 前端推进预示着一个平台稳定性的拐点。
- **SGLang** 占据 vLLM 之上的细分定位：更紧密的调度器控制、Blackwell 优先开发，以及树解码、约束解码等 agentic 原语，使其成为复杂 agent 工作负载的首选。
- **llama.cpp** 是唯一一个在单一代码库中拥有一流 CUDA、HIP、SYCL、Vulkan、Metal、CPU 和 XPU 支持的引擎。它是边缘和嵌入式推理的确定性解决方案。
- **LiteLLM** 是组织管理层：它不运行推理，但提供了生产团队在大规模运营多模型提供商时所需的路由、Teams、guardrails 和成本管理能力。
- **Ollama** 面向希望获得零配置本地推理体验的开发者。其 Desktop 应用和 Docker 集成使其成为非基础设施工程师的入门层。
- **Unsloth** 是该组中唯一专注于训练 / 微调循环的项目。它与 vLLM（expert parallel）和 GGUF 的紧密集成，使其成为上述推理引擎的训练伴侣。

---

## 6. 趋势信号

### 信号 1：Blackwell 是新的主战场
vLLM 和 SGLang 都在竞相稳定 SM100/SM120（B200/GB200）。今日数据显示 SGLang 有 7 个协同 PR 处理 FP8 KV cache、Triton 分发和 DeepEP 在 Blackwell 上的兼容性。vLLM 在 NVFP4 量化和 Rust 前端上有并行工作。**在 B200 硬件上部署的基础设施团队应预期不稳定状态将持续至 2026 年 Q1**，并应保持到 H200/A100 的回退路径。

### 信号 2：AMD ROCm 差距正在缩小 — 但稳定性鸿沟仍在
vLLM 在 MI355X 上新增了 Inkling 2 Small，llama.cpp 有广泛的 ROCm 覆盖，SGLang 新增了 QSA FP8 复用优化。然而，Ollama（890M/8060S 崩溃）和 Unsloth（llama-server ROCm hang）都表明，AMD APU 和 RDNA 3.5 集显有尚未测试的内存管理路径。**以 AMD MI350/MI355 为目标的部署是可行的；以 AMD APU（笔记本、台式机）为目标的部署应等待。**

### 信号 3：Rust 前端不可逆转
vLLM 的 Rust 前端正在推进默认化（#68784）。llama.cpp 的 Rust server 已可用于生产环境 gRPC KV cache 流式传输。这反映了一个更广泛的行业趋势：Python 前端无法满足现代 agentic 工作负载在每秒多请求并发率下对延迟和并发性的要求。**工程团队现在应审查其仅使用 Python 的 vLLM 集成。**

### 信号 4：投机解码正在成熟为生产级原语
DFlash、Gated DeltaNet、ReplaySSM 和 DSpark 均在 2026 年活跃。整个生态系统正在从"投机解码作为研究特性"转向"投机解码作为可配置的生产旋钮"。**团队应在长上下文工作负载上评估 DFlash（TP=1 时接受率表现强劲），在部署多卡 spec decode 前关注 SGLang 中 TP>1 接受率崩溃的 bug。**

### 信号 5：KV Cache 架构正在积极重新设计
今日三条独立线索 — vLLM 的可扩展 KV cache OOM bug、llama.cpp 的 Q2_0M KV 量化提案，以及 SGLang 的 KV-Cartridge AOT 前缀缓存提案 — 都指向同一个底层压力：当前的 PagedAttention/KV cache 设计是长上下文和多轮 agentic 工作负载的瓶颈。**预计 2026 年 KV cache API 将发生重大变化，对前缀缓存、内存预算和多轮 serving 都有影响。**

### 信号 6：微调与推理正在收敛
Unsloth 通过 vLLM（Mixtral、Qwen3-Next）提供 expert parallel 支持，以及 GGUF 在 CPU 后端的训练支持，表明训练/推理的边界正在模糊。现在对 MoE 模型进行微调的团队有了一条直接路径，可以使用相同的工具链来 serving 这些模型。**ML 团队应将 Unsloth 和 vLLM 视为一个统一的训练-serving 技术栈，而非独立工具。**

### Agent / 应用开发者应关注的事项

| 关注项 | 涉及项目 | 原因 |
|------------|----------|-----|
| vLLM Rust 前端默认化 | vLLM | 将影响 Python 回调模式及异步引擎 API |
| SGLang 1.0 发布 | SGLang | 稳定版发布，可能有相对 0.5.x 的破坏性变更 |
| KV cache 重新设计 | vLLM、SGLang、llama.cpp | API 变更将影响前缀缓存和多轮内存预算 |
| DeepSeek-V4-Pro 稳定性 | vLLM、LiteLLM | 目前在两个平台上均有问题；预计 1–2 周内修复 |
| AMD APU 稳定性 | Ollama、Unsloth | gfx1150/gfx1151 的 ROCm 内存管理缺口；避免生产使用 |
| RTX 5090 CUDA 修复 | llama.cpp | 37–40% prefill 加速待内核修复；影响所有 llama.cpp 后端 |
| llm_as_a_judge 递归问题 | LiteLLM | 严重 OOM bug；立即审查 guardrail 配置 |
| LiteLLM LTS v1.108.22 | LiteLLM | 新的 LTS 锚点；从 1.107.x 迁移以获取 MCP OAuth 修复 |

---

*跨项目数据来源于 GitHub 公开 API：vllm-project/vllm、sgl-project/sglang、ggml-org/llama.cpp、ollama/ollama、BerriAI/litellm、unslothai/unsloth — 2026-12-03。*

---

## 各项目详细报告

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

<think>The user wants me to translate an English technical report about vLLM into Simplified Chinese. Let me analyze the content and translate it while following the rules:

1. Output ONLY the translation
2. Preserve the Markdown structure exactly
3. Keep URLs, numbers, dates, code spans, project names, etc. verbatim
4. Use natural technical Chinese register

Let me translate this carefully, section by section:

Title: "vLLM Daily Digest — 2026-12-03" → "vLLM 每日简报 — 2026-12-03"

Let me go through each section carefully.

Note: I need to be careful with technical terms, project names, and maintain the exact structure. Let me translate this properly.
</think>


# vLLM 每日简报 — 2026-12-03

## 1. 今日要闻

vLLM 开发在多个方向持续加速：一个关键的 **Rust 前端上线追踪 issue** (#68784) 表明，基于 Rust 的 `vllm serve` 路径已接近生产默认状态，团队已明确列出剩余的阻塞项。在硬件方面，AMD ROCm 支持正在快速成熟——Inkling 2 Small 已登陆 MI355X (#67685)，而 `nvfp4_per_token` 量化现已为 MI350 上的 MiniMaxM3.1 Flash 启用 (#70882)。与此同时，社区正在应对两个重大的正确性回退：DeepSeek-V4-Pro 在大规模部署时的分布式卡死 (#53894，跨版本重现) 以及 Qwen3.5 GDN 预填充吞吐回退约 1.9 倍 + 内存膨胀 (#53787)。

---

## 2. Releases 与 Breaking Changes

过去 24 小时内无新 release。

**追踪中的 Issue（旗舰级 API 变更）：**
- **#68784** — [Rust 前端作为默认选项](https://github.com/vllm-project/vllm/issues/68784)：维护者已发布明确的追踪 issue，列出了在 `vllm serve` 默认切换到 Rust 引擎路径之前仍需解决的阻塞项。应用运维人员应密切关注；对于暂不支持的配置将保留基于配置的 opt-out 选项。
- **#14289** — [向 AsyncLLMEngine 传入 Chat 输入](https://github.com/vllm-project/vllm/issues/14289)：异步引擎仍未提供与同步 `LLM` 类 `.chat()` 方法等价的一等公民接口。被标记为 stale 而关闭，但底层需求仍未被满足。使用异步推理流水线的团队仍需手动构造 `ChatPromptTemplate` 输入。
- **#71120** — [CI：将 Transformers 版本升级到 v5.25.1](https://github.com/vllm-project/vllm/pull/71120)：依赖升级已合并，同步到 CI 流水线。预计将对 HuggingFace 后端部署的模型兼容性产生影响。

---

## 3. 新模型与硬件支持

**NVIDIA：**
- **#47455** — [支持 NVIDIA Nemotron 3.5 ASR Streaming](https://github.com/vllm-project/vllm/issues/47455)：针对 `nemotron-3.5-asr-streaming-0.6b`（一个 600M 参数的多语言流式 ASR 模型，基于 OpenMDW-1.1 许可）的功能请求。尚无 PR；需要 ASR 推理的团队应关注此 issue。

**AMD (ROCm)：**
- **#67685** — [在 ROCm 上添加 Inkling 2 Small 支持 (MI355X/gfx950)](https://github.com/vllm-project/vllm/pull/67685)：Thinking Machines 的 Inkling 2 Small 及其 DSpark 推测器现已获得完整的 ROCm 支持，使用全 MXFP8 checkpoint 实现。现在 AMD 支持已与 NVIDIA 的 #67325 对齐。
- **#70882** — [ROCm：在 MI350 上支持 `nvfp4_per_token` 量化](https://github.com/vllm-project/vllm/pull/70882)：通过 Triton 模拟在 AMD MI350 上启用 per-token NVFP4 量化，默认用于 `MiniMaxAI/MiniMaxM3.1-Flash`。这是在 AMD 硬件上进行低精度 MoE 推理的具体验证。
- **#71364** — [AMD：DSV4.1Flash — 在 AITER MegaMoE 中融合 shared expert](https://github.com/vllm-project/vllm/pull/71364)：DeepSeek-V4.1-Flash 的 shared expert 现已融合到 AITER MegaMoE 调用路径中，消除了 AMD 上单独的 FP8 expert 计算步骤。

**Intel (XPU)：**
- **#69091** — [Recipes 工具：启用 Intel Arc Pro B70](https://github.com/vllm-project/vllm/pull/69091)：vLLM Recipes 工具现已获得 Intel Arc Pro B70 的一等公民支持，具备自动硬件检测、GPU 感知的并行 layout 扫描和运行时调优——这是面向 CPU/XPU 生产用户的重要一步。

**多模态：**
- **#70878** — [MiniCPM-V 4.6 bugfix](https://github.com/vllm-project/vllm/pull/70878)：修复了 MiniCPM-V 图像处理器中的 `slice_mode`、`scale_resolution` 和 `use_image_id` 处理；该 bug 同时影响 4.6 和 4.7 版本。

---

## 4. 性能与优化

**Kernel 与编译：**
- **#25179** — [自定义融合 kernel 追踪](https://github.com/vllm-project/vllm/issues/25179)：活跃的 RFC 追踪，旨在添加新融合 kernel 以支持正交量化 + 融合以及量化 KV cache。这是下一代 KV cache 格式和混合精度流水线的根基性工作。
- **#68243** — [在声明的调用点加载 FlashInfer kernel 包](https://github.com/vllm-project/vllm/pull/68243)：FlashInfer 0.7.6+ 现可从磁盘加载用户提供的 kernel。无需重新编译即可实现动态 kernel 选择。

**推测解码：**
- **#69775** — [ReplaySSM：为更快的 Gated DeltaNet 推测解码缓存 SSM 输入](https://github.com/vllm-project/vllm/pull/69775)：将 GDN 推测解码 kernel 移植到 main 分支上的 ReplaySSM 接口，使 Gated DeltaNet 草案阶段的 SSM 状态复用成为可能。
- **#66101** — [超越 GB10 的 NVFP4 草案 LM-head 验证](https://github.com/vllm-project/vllm/issues/66101)：建议将草案专用 LM-head 量化验证从 Blackwell/GB10 扩展到包括 Blackwell 模型矩阵及其他 GPU 代际。

**注意力与 KV Cache：**
- **#66972** — [为 FlashInfer 和 ROCm 共享 KV view 缓存](https://github.com/vllm-project/vllm/pull/66972)：重构 FlashInfer K/V 写视图缓存，使其生命周期与 ROCm 现有缓存通过 `AttentionImplBase._cached_kv_views()` 共享。
- **#66963** — [按 tensor 缓存 DiffKV K/V cache views](https://github.com/vllm-project/vllm/pull/66963)：通过在 eager attention 调用时缓存 per-tensor 的 packed-write 和 canonicalized read views，消除了 `FlashAttentionDiffKVImpl` 中重复的视图派生开销。

**长预填充与调度：**
- **#62574** — [2× GB10 上的长预填充导致 decode 饥饿](https://github.com/vllm-project/vllm/issues/62574)：在 2× DGX Spark GB10 节点对上，100k-token 的预填充会反复饿死并发的短请求，即使启用了预填充/decode 交错调度。在 DeepSeek-V4-Flash-0731 (MoE + sparse MLA) 上可复现。
- **#53787** — [Qwen3.5 GDN 约 1.9 倍预填充回退 + 约 1.15 GiB 额外内存](https://github.com/vllm-project/vllm/issues/53787)：在同一硬件、相同权重、相同参数下，确认了两个独立于 dev19754 的回退。仍标记为 stale。

**MoE 与 Offload：**
- **#66368** — [EPLB：按使用量在设备内存和主机内存间路由 MoE expert](https://github.com/vllm-project/vllm/issues/66368)：提议以 EPLB 槽层级替代整层 offload 顺序，基于实时路由统计将高使用量的 expert 保存在 VRAM 中。

---

## 5. 稳定性与回退

按严重程度和用户影响排序：

**🔴 Critical — 分布式推理卡死：**
- **#53894** — [DeepSeek-V4-Pro 在 2 节点 × 16 张 H100 上卡死](https://github.com/vllm-project/vllm/issues/53894)：v0.28.0 在初始化完成后无限期卡死，无错误输出；v0.25.0 在相同硬件上正常工作。影响多节点 TP 部署。尚无修复 PR。

**🔴 Critical — 流水线并行崩溃：**
- **#70755** — [PP=4 时 EngineCore 因 `RuntimeError("unexpected error")` 崩溃](https://github.com/vllm-project/vllm/issues/70755)：在 8× H200 + DeepSeek-V2-Lite-Chat nightly build 上可复现。临时解决方案：降低流水线并行度。

**🟠 High — 内存 / KV Cache：**
- **#68184** — [Extensible KV cache 在 8 GB GPU 上保留约 2.7 GiB 空闲空间](https://github.com/vllm-project/vllm/issues/68184)：一个 4B 模型（Dory 4B NVFP4，权重 3.27 GiB）在 RTX 4070 Laptop 上以 `max_model_len=4096` 启动失败，原因是 extensible KV cache 过度分配。影响小显存部署。
- **#53334** — [TurboQuant KV cache：混合模型初始化失败 + fp16 zero-point 溢出](https://github.com/vllm-project/vllm/issues/53334)：在 GB10 (sm121) 上使用 TurboQuant preset 时出现两个 bug——混合模型初始化失败，以及大 value 异常值导致的 fp16 zero-point 溢出。

**🟡 Medium — Spec Decode 正确性：**
- **#66387** — [TP > 1 时 DFlash acceptance 率崩溃](https://github.com/vllm-project/vllm/issues/66387)：DFlash drafter 在 TP=1 时正常工作，但在更高张量并行度下 acceptance 率降至接近零。影响 XiaomiMiMo/MiMo-V2.6-Flash-MOPD。影响多 GPU spec decode 部署。

**🟡 Medium — ROCm：**
- **#53943** — [GLM-5.3-Flash on ROCm (gfx950)：`SparseAttnIndexerKpool.forward_hip()` 缺少 `gate_score`](https://github.com/vllm-project/vllm/issues/53943)：ROCm 移植的 GLM-5.3-Flash 在稀疏注意力索引器中遇到缺少 gate_score 的问题；平台保护目前隐藏了这个缺口。

**🟢 已合并 / 审查中的修复：**
- **#69978** — [在启动 worker 前解决自动 NUMA 绑定](https://github.com/vllm-project/vllm/pull/69978)：修复 #67851——并发 worker 启动曾与 NUMA 绑定配置存在竞态条件。
- **#71371** — [跨 `previous_response_id` 保留显式系统输入项](https://github.com/vllm-project/vllm/pull/71371)：修复 #37727 引入的回退——Responses API 延续请求中的系统消息曾被静默丢弃。
- **#71039** — [Rust 前端：在 tokenize 后的 prompt 中匹配渲染后的视频标记](https://github.com/vllm-project/vllm/pull/71039)：修复通过 Rust gRPC 发送 Nemotron 聊天模板 + 原始视频时的 400 错误。
- **#71365** — [Parser：将未闭合工具区域文本泄漏到 content](https://github.com/vllm-project/vllm/pull/71365)：防止当生成在工具调用中途被截断时整个 assistant 回复被吞掉。
- **#71372** — [Recipes：在配置转换器中保留长 dotted list-append 标志](https://github.com/vllm-project/vllm/pull/71372)：修复将长 dotted CLI 标志转换为配置时输出无效 YAML 的问题。

---

## 6. 对应用开发者的启示

**1. 关注 Rust 前端切换**
Rust 前端即将成为 `vllm serve` 的默认选项。如果你依赖 Python 特定的 hooks、回调模式或尚未移植的仪表化工具，现在正是审计的时机（#68784 列出了剩余差距）。预计在即将发布的版本中，旧 Python 引擎路径将会有弃用路径。

**2. 多节点 DeepSeek 部署 — 避开 v0.28.0**
如果你在多个节点或流水线并行度 > 1 的情况下运行 DeepSeek-V4-Pro 或 DeepSeek-V2-Lite-Chat，v0.28.0 和近期的 nightly build 都有严重的卡死或崩溃风险。在修复上线前 (#53894, #70755)，这些工作负载应继续使用 v0.25.0。

**3. 小显存 GPU — 关注 Extensible KV Cache**
Extensible KV cache（现为默认值）似乎在受限 GPU 上过度分配。如果你正在消费级或移动级 GPU（如 RTX 4070 级别）上部署紧凑模型，即使 `max_model_len` 较小，也可能遇到启动 OOM。建议显式设置 `--disable-extensible-kv-cache` 或降低 `gpu_memory_utilization`。

**4. 推测解码 + 多 GPU = 验证 Acceptance 率**
当前 DFlash 推测解码在 TP > 1 时 acceptance 率接近零 (#66387)。如果你在多 GPU 上运行 spec decode，请在部署配置中验证草案 acceptance 率——你可能正在进行无收益的推测计算。

**5. AMD MI350 用户 — NVFP4 Per-Token 现已可用**
对于使用 AMD Instinct MI350 的团队，`nvfp4_per_token` 量化现已开箱即用，支持 MiniMax M3.1 Flash (#70882)。这为 AMD 上的低精度 MoE 推理开辟了具有竞争力的吞吐路径。测试你的自定义 MoE 模型与新的 ROCm 量化路径。

**6. Intel Arc Pro B70 — 通过 Recipes 工具实现自动化调优**
Intel Arc Pro B70 (XPU) 部署现已受益于自动化硬件检测和并行 layout 扫描 (#69091)。如果你在 Intel 独立显卡上运行 vLLM，Recipes 工具现在可以处理自动调优而非手动配置。

**7. 结构化输出 / JSON Schema — 即将变更**
两个活跃的 RFC (#58697, #53916) 正在塑造结构化输出处理和文本水印的未来。对于构建依赖 JSON 模式或约束解码的 agentic 管道的团队，应追踪这些讨论以了解即将到来的 API 变更。

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to:

1. Translate the content while preserving all markdown structure
2. Keep URLs, issue numbers, PR numbers, code identifiers, etc. as-is
3. Use natural technical Chinese appropriate for a Chinese developer newsletter
4. Output ONLY the translation, no preamble or explanation

Let me translate section by section:

Title: "SGLang Daily Digest — 2026-12-03"
→ "SGLang 每日简报 — 2026-12-03"

Section 1: "Today's Highlights"
→ "今日要点"

Content: The key change here is "NVIDIA Blackwell (SM100/SM120) hardening" - I should translate "hardening" as 强化/稳定性加固. "Seven coordinated PRs" → 七项协同PR. "FP8 KV cache" → FP8 KV缓存. "Triton kernel dispatch" → Triton核函数调度. "DeepEP compatibility" → DeepEP兼容性. "B200 hardware" → B200硬件.

Section 2: "Releases & Breaking Changes"
→ "版本发布与破坏性变更"

"No new releases published in the last 24 hours."
→ "过去24小时无新版本发布。"

Warning section: "Upcoming" → "即将发布". "SGLang 1.0 Release Tracker" stays. "stability-focused release" → 稳定性导向版本. "hardening" → 稳定性加固. "explicit error messaging for silent config changes" → 对静默配置变更显式报错. "1.x compatibility policy" → 1.x 兼容性策略. "Upgrading from 0.5.x may require changes" → 从0.5.x升级可能需要改动代码。
 
I'll focus on translating the hardware and model details precisely. NVIDIA RTX PRO 6000 (SM120) requires accurate technical terminology. For KV-Cartridges (AOT Prefix Caching), I'll use "KV-Cartridge（AOT前缀缓存）" to maintain technical accuracy. The link details will remain unchanged, preserving the original repository context.

The performance optimization table highlights critical technical configurations. NVFP4 Beam serving on Blackwell desktop GPU represents a significant hardware advancement. Qwen Sparse Attention optimization with 96 same-input pairs per forward demonstrates sophisticated performance engineering. AMD QSA FP8 reuse emerges as a key strategic technique, with dynamic FP8 input reuse across attention and indexer projections.

The adaptive prefill budgeting represents an experimental approach to scheduler optimization. Plugin runtime binding through DSpark for speculative decoding and gRPC KV cache streaming in the Rust server showcase advanced architectural innovations. Agentic Cache Scheduling across multi-engine supernodes indicates a sophisticated distributed computing strategy.

Critical issues include high-severity problems with FP8 KV + FA4 on SM100 at warmup, and FP8 E5M2 KV combined with trtllm_mha on SM100 causing system failures. DeepEP + float16 crashes during CUDA graph capture represent additional high-impact technical challenges requiring immediate attention.

Medium-severity issues involve Triton attention for NGRAM tree speculative drafts, Mamba conv-state dtype mismatches, and BF16-only kernel default configurations with float16 models. These represent targeted technical refinements addressing specific hardware and computational nuances.

Open bug investigations focus on HiCache file storage cross-dtype reuse, potential CUDA illegal memory access scenarios, and macOS CPU device failures. The KV-indexer read-write lock read guard starvation and FlashInfer JIT compilation challenges require systematic diagnostic approaches.

The high-severity HiCache storage issue presents critical risks, potentially generating garbage data when serving FP16 KV to BF16 models. CUDA memory access problems emerge specifically in QSA extend scenarios with 8 concurrent operations, though CUDA_LAUNCH_BLOCKING=1 offers a temporary mitigation strategy.

macOS CPU device runtime errors stem from lscpu unavailability, disrupting get_cpu_ids_by_node functionality. FlashInfer's JIT compilation introduces performance overhead during initial prefixed requests. KV-indexer synchronization challenges involve read guard contention during extended prefix queries.

CI status reveals 1 broken test, 7 flaky tests, and recently resolved 929 tests, with ongoing tracking through specific issue references.

Application developers on NVIDIA B200/H200 must ensure `--dtype bf16` compatibility with DeepEP, avoiding problematic `--attention-backend fa4` FP8 KV cache combinations. Startup configurations now explicitly prevent incompatible settings, blocking invalid configurations at initialization.

Agentic streaming workloads can leverage correct `stream_reasoning=False` behavior with the gpt-oss reasoning parser. Unknown reasoning parser inputs will trigger explicit HTTP 400 errors, improving error handling precision.

SGLang 1.0 migration requires careful review of upgrade documentation before transitioning from 0.5.x versions. Multi-engine and super-node architectures are preparing for advanced KV cache sharing capabilities through the Agentic Cache Scheduling roadmap.

The translation aims to provide clear, contextually accurate technical guidance in Simplified Chinese.
</think>


# SGLang 每日简报 — 2026-12-03

## 1. 今日要点

SGLang 的开发重心继续放在 **NVIDIA Blackwell（SM100/SM120）硬件稳定性加固**上，提交了七项协同 PR，涵盖 FP8 KV 缓存、Triton 核函数调度以及 B200 硬件上 DeepEP 的兼容性处理。社区正在积极跟进 CI 可靠性问题（报告了 1 个 broken、7 个 flaky 测试），同时 SGLang 1.0 稳定性版本追踪帖已有 22 条评论，表明升级准备工作已进入活跃阶段。**通过 KV-Cartridge 实现 AOT 固定前缀缓存**的新功能提案，预示着 RadixCache 架构将迎来演进。

---

## 2. 版本发布与破坏性变更

过去 24 小时无新版本发布。

> ⚠️ **即将发布：** SGLang 1.0 版本追踪（[#50045](https://github.com/sgl-project/sglang/issues/50045)）显示这将是一个 **以稳定性为核心的版本**，包含系统加固、静默配置变更的显式报错，以及正式的 1.x 兼容性策略。从 0.5.x 升级可能需要改动代码。

---

## 3. 新增模型与硬件支持

| 类别 | 项目 | 详情 | 链接 |
|----------|------|---------|-------|
| **硬件** | NVIDIA RTX PRO 6000（SM120） | RTX PRO 6000 上的 NVFP4 Beam 服务现已启用 | [PR #52910](https://github.com/sgl-project/sglang/pull/52910) |
| **硬件** | Intel XPU | Intel XPU 支持的每周整合提交 | [PR #54196](https://github.com/sgl-project/sglang/pull/54196) |
| **量化** | W8A8 int8（SM100/SM120） | 在 CUTLASS 无法分派的场景下添加了 Triton 回退 | [PR #54769](https://github.com/sgl-project/sglang/pull/54769) |
| **模型** | Inkling2 | 在启动时拒绝非 FA4 注意力后端 | [PR #53367](https://github.com/sgl-project/sglang/pull/53367) |
| **功能** | KV-Cartridge（AOT 前缀缓存） | 在 RadixAttention 中实现持久化、命名式 KV 缓存条目的提案 | [Issue #53151](https://github.com/sgl-project/sglang/issues/53151) |

---

## 4. 性能与优化

| 优化项 | 作用域 | 影响 | PR/Issue |
|--------------|-------|--------|----------|
| **AMD QSA FP8 复用** | Qwen Sparse Attention | 在注意力层和索引投影层复用动态 FP8 输入；确认每个 forward 有 96 对相同输入 | [PR #54761](https://github.com/sgl-project/sglang/pull/54761) |
| **自适应 prefill 预算** | 调度器 | 可选的实验性 prefill/decode 节拍控制 | [PR #50858](https://github.com/sgl-project/sglang/pull/50858) |
| **DSpark 插件运行时绑定** | 投机解码 | 将 DSpark 轮次绑定到 NVIDIA 插件运行时（参照 K3.1 先例） | [PR #54361](https://github.com/sgl-project/sglang/pull/54361) |
| **gRPC KV 缓存流式传输** | Rust Server | 通过 gRPC 流式传输 KV 缓存事件（替代独立的 ZMQ+msgpack 传输） | [PR #54472](https://github.com/sgl-project/sglang/pull/54472) |
| **代理缓存调度** | 多引擎超节点 | 超节点级别的 KV 缓存共享（L1 GPU / L2 主机） | [Issue #43098](https://github.com/sgl-project/sglang/issues/43098) |

---

## 5. 稳定性与回退问题

### 已合并/已提交的关键修复

| 严重程度 | 问题 | 修复 PR | 摘要 |
|----------|-------|---------|---------|
| 🔴 **高** | FP8 KV + FA4 在 SM100 上预热时崩溃 | [PR #54768](https://github.com/sgl-project/sglang/pull/54768) | 在 B200 上拒绝 `fp8_e4m3`/`fp8_e5m2` KV 缓存配合 FA4 prefill |
| 🔴 **高** | FP8 E5M2 KV + trtllm_mha 在 SM100 上崩溃 | [PR #54767](https://github.com/sgl-project/sglang/pull/54767) | trtllm-gen FMHA 不支持 E5M2 K/V 变体，现已在启动时被拦截 |
| 🔴 **高** | DeepEP + float16 在 CUDA Graph 捕获阶段崩溃 | [PR #54766](https://github.com/sgl-project/sglang/pull/54766) | `--moe-a2a-backend deepep` 现已与 `--dtype float16` 不兼容，启动时被拒绝 |
| 🟡 **中** | NGRAM 树形投机草稿的 Triton 注意力 | [PR #54771](https://github.com/sgl-project/sglang/pull/54771) | 修复了 B200 上使用 `--speculative-algorithm NGRAM` 时的启动 ValueError |
| 🟡 **中** | Mamba conv-state dtype 不匹配 | [PR #54770](https://github.com/sgl-project/sglang/pull/54770) | Conv state dtype 现已默认 float16 模型的 float16 |
| 🟡 **中** | float16 模型使用仅 BF16 内核默认值 | [PR #54765](https://github.com/sgl-project/sglang/pull/54765) | 在 SM100 上为 float16 跳过 trtllm MoE/MLA 默认值 |

### 正在调查中的未修复 Bug

| 严重程度 | 问题 | 影响 | 链接 |
|----------|-------|--------|------|
| 🔴 **高** | HiCache 文件存储跨 dtype 重用 | fp16 KV 被用于 bf16 模型时静默返回脏数据 | [#51045](https://github.com/sgl-project/sglang/issues/51045) |
| 🔴 **高** | CUDA 非法内存访问（QSA extend，8 并发） | H20 TP8 崩溃；临时方案 `CUDA_LAUNCH_BLOCKING=1` | [#37633](https://github.com/sgl-project/sglang/issues/37633) |
| 🟡 **中** | macOS `--device cpu` 报 RuntimeError | lscpu 不可用；`get_cpu_ids_by_node` 崩溃 | [#50915](https://github.com/sgl-project/sglang/issues/50915) |
| 🟡 **中** | FlashInfer 在首次带前缀请求时 JIT 编译 | pip 安装版本约 4.5 秒延迟 | [#46803](https://github.com/sgl-project/sglang/issues/46803) |
| 🟡 **中** | KV-indexer RwLock 读锁饥饿 | 前缀查询持有锁进行全量扫描，导致 apply 饥饿 | [#52575](https://github.com/sgl-project/sglang/issues/52575) |
| 🟢 **低** | Kimi-K3 工具调用配合 minLength/maxLength | 字符串参数中的 `<|close|>` 被截断 | [#54694](https://github.com/sgl-project/sglang/issues/54694) |

### CI 状态

- **Broken：** 1 个测试
- **Flaky：** 7 个测试
- **近期修复：** 929 个测试
- 追踪中：[#17050](https://github.com/sgl-project/sglang/issues/17050)、[#42752](https://github.com/sgl-project/sglang/issues/42752)

---

## 6. 对应用开发者的影响

**对于部署在 NVIDIA B200/H200 上的生产环境：**
- 使用 DeepEP（`--moe-a2a-backend deepep`）时务必指定 `--dtype bf16`；float16 现已在启动时被拦截。
- 避免在 SM100 上将 `--attention-backend fa4` 与 FP8 KV 缓存组合使用——现在启动时就会显式失败，而非运行中途崩溃。
- 如果使用 `trtllm_mha` 作为 decode attention，`--kv-cache-dtype fp8_e5m2` 在 SM100 上不支持。

**对于代理/流式推理工作负载：**
- `stream_reasoning=False` 标志现可与 `gpt-oss` reasoning parser 正常配合工作（[PR #54763](https://github.com/sgl-project/sglang/pull/54763)）。
- 在 `/separate_reasoning` 端点上，未知的 `reasoning_parser` 值现在返回 HTTP 400 而非 500（[PR #54762](https://github.com/sgl-project/sglang/pull/54762)）。

**对于正在评估 SGLang 1.0 的用户：**
- 即将发布的 1.0 版本将引入与 0.5.x 的破坏性变更。迁移前请查阅 [#50045](https://github.com/sgl-project/sglang/issues/50045) 中的升级说明。

**对于多引擎/超节点场景：**
- 代理缓存调度路线图（[#43098](https://github.com/sgl-project/sglang/issues/43098)）目标是在引擎间实现 KV 缓存共享，这将显著提升多代理编排效率。

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

<think>The user wants me to translate an English technical report (llama.cpp digest for 2026-12-03) into Simplified Chinese. I need to:

1. Translate all the text while keeping technical terms, code, URLs, issue numbers, and project names in their original form
2. Preserve the exact Markdown structure including headings, tables, lists, etc.
3. Use natural technical Chinese register
4. Output ONLY the translation with no preamble or explanation

Let me translate section by section:

**Main Title and Date:**
"llama.cpp Digest — 2026-12-03" → "llama.cpp 速报 — 2026-12-03"

**Today's Highlights:**
"Today's Highlights" → "今日要闻"
"The llama.cpp project continues its rapid pace with backend optimizations across CUDA, Vulkan, and Hexagon. Most notably, a critical server-side fix eliminates redundant token re-verification during speculative decoding replay, while the GLM5-Next model integration adds support for DFlash speculative decoding—a significant addition for production inference workloads." → "llama.cpp 项目保持快速迭代节奏，跨 CUDA、Vulkan 和 Hexagon 后端持续优化。值得注意的是，一项关键的服务端修复消除了投机解码回放时冗余的 token 重新验证，GLM5-Next 模型集成新增了对 DFlash 投机解码的支持——这对生产推理工作负载意义重大。"

**Releases & Breaking Changes:**
"Releases & Breaking Changes" → "版本发布与破坏性变更"
"No new tagged releases in the last 24 hours. All changes landed on master." → "过去 24 小时内无新标签版本发布。所有变更已合入 master 分支。"


I'll carefully handle the model architecture translation, focusing on precise technical terminology while maintaining readability for the Chinese developer audience.

I'll continue translating the model support section, ensuring technical accuracy and maintaining the original information's essence. The translation will preserve key details about emerging AI model architectures, particularly the innovative hybrid approaches like Mamba-3 MIMO and Olala.

The translation will highlight the technical nuances of these advanced neural network architectures, emphasizing their computational strategies and unique structural approaches.

Specific technical details include novel methods like DFlash speculative decoding, expert tensor configurations, and state space modeling techniques that represent cutting-edge developments in neural network design.

Performance optimizations span multiple hardware platforms, targeting computational efficiency across CUDA, Vulkan, and specialized hardware architectures. Key improvements focus on grid-stride loop refinements, vectorization techniques, and targeted performance enhancements for specific GPU generations and quantization methods.

Emerging approaches explore memory optimization strategies, including new quantization formats like Q2_0M for KV cache, with significant performance gains ranging from 5% to 40% on cutting-edge hardware configurations.

The Vulkan platform shows particular attention to addressing critical performance regressions and hardware-specific bottlenecks, with collaborative efforts targeting complex computational challenges in modern GPU architectures.

I'll map out the key performance and backend development challenges across different hardware platforms, highlighting critical optimization needs for CUDA, SYCL, Vulkan, and specialized hardware configurations. The focus remains on resolving computational constraints and improving overall system efficiency through targeted technical interventions.

Specific areas of concern include memory management, inference performance, and strategic model architecture support, with a particular emphasis on emerging computational techniques like DFlash speculative decoding and quantization approaches.

The translation will emphasize the technical nuances of these backend improvements, ensuring precise language that captures the sophisticated computational strategies being developed across these platforms.
</think>


# llama.cpp 速报 — 2026-12-03

## 今日要闻

llama.cpp 项目保持快速迭代节奏，跨 CUDA、Vulkan 和 Hexagon 后端持续优化。值得注意的是，一项关键的服务端修复消除了投机解码回放时冗余的 token 重新验证，GLM5-Next 模型集成新增了对 DFlash 投机解码的支持——这对生产推理工作负载意义重大。

## 版本发布与破坏性变更

| Commit | 变更 | 影响 |
|--------|------|------|
| [b12926](https://github.com/ggml-org/llama.cpp/pull/33373) | Server: 温度为 0 时跳过草案 token 回放的重新验证 | 降低投机解码期间的 CPU 开销；**如果此前的接受逻辑依赖重新验证，可能影响输出结果** |
| [b12921](https://github.com/ggml-org/llama.cpp/pull/33305) | llama: decision model API 重构 | 非重叠版本的 API；需验证与现有应用的兼容性 |

过去 24 小时内无新标签版本发布。所有变更已合入 master 分支。

## 新模型与硬件支持

| 模型 / 架构 | 详情 | PR |
|------|---------|-----|
| **GLM5-Next** | 新增 DFlash 投机解码支持；记录 `layer_inp` 隐藏状态 | [#33554](https://github.com/ggml-org/llama.cpp/pull/33554) |
| **Olala (Mamba-3 MIMO)** | 新模型：Mamba-3 MIMO + 差分 TPA + 潜变量 MoE 混合架构；仅使用现有 GGML 算子 | [#33432](https://github.com/ggml-org/llama.cpp/pull/33432) |
| **Amazon-FMR/Ergo** | GGUF 支持已对照 transformers 参考实现验证 | [#33485](https://github.com/ggml-org/llama.cpp/pull/33485)（已关闭） |
| **SVE i8mm (ARM)** | VL128/VL256 SVE 系统上 `q8_0 × q8_0` 点积的新 SIMD 路径 | [#33545](https://github.com/ggml-org/llama.cpp/pull/33545) |

## 性能与优化

### 已合入（24h）

| 领域 | 优化 | 效果 |
|------|-------------|--------|
| **CUDA (k_get_rows)** | 修复 grid-stride loop 步长（原为每次迭代处理 2 个元素，步长应为 `2×gridDim.y×blockDim.x`） | 正确性修复 |
| **CUDA (Inkling 2 depth_mix)** | float4 加载/存储向量化 | 吞吐量 +5.6–5.9%（RTX 5070 Ti） |
| **CUDA (mmvq Pascal DP4A)** | nwarps 配置优化 | 旧硬件性能提升 |
| **Hexagon (IQ2_XSS)** | Grid gather 优化 | 改善 2-bit 量化解码 |
| **Vulkan (soft_max/sum_rows)** | 短行（≤8 列）每行一个线程；使用 fastdiv | 减少 shared memory 开销 |
| **SYCL (flash attention)** | 将 K-type 验证扩展到 V-type | 与 #24403 的 CUDA 修复保持一致 |

### 进行中（Open PRs）

| 领域 | PR | 描述 |
|------|-----|-------------|
| Vulkan | [#33500](https://github.com/ggml-org/llama.cpp/pull/33500) | Inkling 2 短卷积链的 fused compute shader |
| Vulkan | [#33412](https://github.com/ggml-org/llama.cpp/pull/33412) | Generated epilogue fusion（elementwise、rope、store 算子） |
| Vulkan | [#33170](https://github.com/ggml-org/llama.cpp/pull/33170) | MoE top-k expert 选择子 subgroup bitonic sort |
| CUDA | [#33507](https://github.com/ggml-org/llama.cpp/pull/33507) | Inkling 2 depth_mix float4 向量化（见上方已合入数据） |
| CUDA | [#33475](https://github.com/ggml-org/llama.cpp/pull/33475) | SIGMOID_BACK kernel |
| SYCL | [#33544](https://github.com/ggml-org/llama.cpp/pull/33544) | OUT_PROD 中非连续 F32 src0 |
| Metal | [#31378](https://github.com/ggml-org/llama.cpp/pull/31378) | GET_ROWS_BACK kernel |
| CPU | [#33543](https://github.com/ggml-org/llama.cpp/pull/33543) | SVE128 q4_K_q8_K 与 NEON 的奇偶校验修复 |
| KV Cache | [#33243](https://github.com/ggml-org/llama.cpp/pull/33243) | Q2_0M 量化提案（CPU + Vulkan） |

## 稳定性与回归

### 严重（活跃中）

| Issue | 后端 | 严重程度 | 状态 |
|-------|---------|----------|--------|
| [#24066](https://github.com/ggml-org/llama.cpp/issues/24066) Vulkan 最新构建性能下降 | Vulkan | **高** | Open（49 条评论）；已标记为 stale |
| [#19482](https://github.com/ggml-org/llama.cpp/issues/19482) ROCm 加载大模型时卡死 | ROCm | **高** | Open（16 条评论） |
| [#30794](https://github.com/ggml-org/llama.cpp/issues/30794) RPC worker 上 DeepSeek V4 输出退化 | RPC | **高** | Open（9 条评论） |
| [#33494](https://github.com/ggml-org/llama.cpp/issues/33494) SYCL: Gemma 4 expert tensor 问题（b12808→b12888） | SYCL | **中高** | Open（2 条评论） |

### 中等（活跃中）

| Issue | 后端 | 描述 | 是否有 PR 修复 |
|-------|---------|-------------|-----------------|
| [#30784](https://github.com/ggml-org/llama.cpp/issues/30784) CUDA FA stream-k block count 在 RTX 5090 上不是 ntiles_dst 的倍数 | CUDA | prefill 慢 10–13%；修复后预期提升 37–40% | 无 |
| [#33274](https://github.com/ggml-org/llama.cpp/issues/33274) Qwen3.8 27B + MTP + tensor split 启动崩溃 | CPU/SYCL | ggml-backend-meta.cpp:1171 处断言失败 | 无 |
| [#32994](https://github.com/ggml-org/llama.cpp/issues/32994) Hexagon Q/K RMS_NORM 在 HOSTBUF=1 时读取错误数据 | Hexagon | Qwen3.5 输出垃圾；HOSTBUF=0 正常 | 无 |
| [#33401](https://github.com/ggml-org/llama.cpp/issues/33401) Inkling 2 Mini 在 Strix Halo 上 Vulkan 性能问题 | Vulkan | 性能问题报告 | 无 |
| [#30005](https://github.com/ggml-org/llama.cpp/issues/30005) Qwen4exp 在 tensor split 下 indexer cache 加倍 | SYCL | 每个 GPU 额外占用约 400 MiB VRAM | 无 |

### 近期关闭

| Issue | 解决方案 |
|-------|------------|
| [#24295](https://github.com/ggml-org/llama.cpp/issues/24295) Responses API 丢弃 namespace/web_search 工具 | 已关闭 |
| [#33126](https://github.com/ggml-org/llama.cpp/issues/33126) v1.1.0 MTP 接受率减半（Gemma 4） | 已关闭 |
| [#33526](https://github.com/ggml-org/llama.cpp/issues/33526) Qwen3-ASR 使用 embd 注入输出垃圾 | 已关闭 |

## 对应用开发者的意义

### 待办事项

1. **如果使用 MTP 投机解码**：b12926 对温度为 0 时跳过重新验证的修改可能改变接受行为。更新后请测试关键推理路径。

2. **如果在 Vulkan 上运行**：密切关注 [#24066](https://github.com/ggml-org/llama.cpp/issues/24066)。已报告的回归影响最新构建；修复尚未合入。

3. **如果在 ROCm 上部署**：大模型加载卡死问题仍为 open（[#19482](https://github.com/ggml-org/llama.cpp/issues/19482)）。生产环境考虑使用 CUDA/CPU 后端分阶段加载模型。

4. **如果服务 GLM5-Next**：b12954 新增的 DFlash 支持开启了投机解码优化。上生产前请对照参考实现验证输出。

### 积极信号

- **内存效率提升**：mtmd no_realloc 强制执行（[#33377](https://github.com/ggml-org/llama.cpp/pull/33377)）将减少长期运行服务器的内存碎片。
- **后端生态扩展**：Metal、SYCL 和 Vulkan 后端持续投入，提供更多部署灵活性。
- **Inkling 2 优化落地**：depth_mix 向量化在现代 CUDA 硬件上带来可衡量的性能提升。

### 关注列表

- SYCL expert tensor 定位回归（b12808→b12888）影响 Arc Pro B70 部署
- RTX 5090 CUDA flash attention 需修复 kernel（修复后预期提升 37–40%）

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

<think>The user wants me to translate this English technical report into Simplified Chinese. Let me carefully translate it following the rules:

1. Output ONLY the translation, no preamble or explanation
2. Preserve Markdown structure exactly
3. Keep URLs, numbers, dates, project names, issue/PR references as-is
4. Use natural technical Chinese register

Let me translate section by section:

**Ollama Digest — 2026-12-03** → **Ollama 技术简报 — 2026-12-03**

**1. Today's Highlights** → **1. 今日要点**

**The Ollama project saw intense activity on tooling robustness, with PRs addressing SSE error propagation, VRAM accounting fixes, and UI responsiveness improvements landing alongside several new community integrations. A critical macOS M4 Pro MLX performance regression (v0.40.17) remains open, while the Inkling 2 architecture continues to surface parser edge cases. Docker users gained a consolidated PR pathway for model pre-loading at container startup.**

Ollama 项目今日在工具健壮性方面活动频繁，多个 PR 涉及 SSE 错误传播、VRAM 统计修复和 UI 响应优化，同时新增了多个社区集成。macOS M4 Pro MLX 性能回退问题（v0.40.17）仍处于开放状态，Inkling 2 架构继续暴露出解析器的边界问题。Docker 用户获得了在容器启动时预加载模型的统一 PR 方案。

**2. Releases & Breaking Changes** → **2. 发布与变更**

**No new releases published in the last 24 hours. The latest stable release remains **v0.40.19** (per referenced commit `05414188`).**

过去 24 小时内无新版本发布。最新的稳定版本仍为 **v0.40.19**（基于引用提交 `05414188`）。

**3. New Model & Hardware Support** → **3. 新模型与硬件支持**


The Inkling 2 Mini GGUF variant has a regression where it loads but produces empty responses, and the Mistral Multimodal Embed 1B model is being tracked for community integration support.

Several PRs are addressing parsing issues with Gemma 4's tool calling capabilities. On the backend, there are performance concerns with ROCm on Windows showing elevated RAM usage on RX 7800 XT cards, and macOS MLX is experiencing performance degradation for the Qwen 3.8 27b model in version 0.40.17.

The performance and optimization section highlights key improvements: VRAM accounting and GPU splitting fixes, chat sidebar rendering optimizations through batched loading (improving load times from 1,670ms to under first row for 10k synthetic conversations), and addressing Inkling 2's prefix caching issues that were recomputing up to 2k tokens per turn.

For stability, there are critical regressions affecting M4 Pro MLX performance on Qwen 3.8 27b in v0.40.17 and elevated host RAM consumption on Windows ROCm RX 7800 XT after GPU offloading in v0.40.18. Medium-severity issues include Windows API chat failures with long prompts exceeding 70k characters, and the Inkling 2 Mini GGUF loading with empty responses.

For application developers, the SSE and tool calling stability improvements through PRs #19936 and #20093 enhance mid-stream error propagation and add missing tool_name fields in API chat responses, reducing silent failures and improving Gemini compatibility. Docker model pre-loading addresses a persistent container initialization limitation. Tokenizer consistency fixes on Apple Silicon address tokenization issues for Llama 2 and related models on MLX backends, which is relevant for embeddings and token counts. VRAM accounting improvements in PR #19632 enhance ollama ps accuracy for MoE/draft models and GPU memory reporting.

The Windows PowerShell redirect fix explains UTF-8 encoding issues when redirecting output in PowerShell 5.1, recommending `[Console]::OutputEncoding = [System.Text.Encoding]::UTF8` or using `Out-File -Encoding UTF8`. Community integrations are expanding with nine new additions today, including tools like Kenma, almyty, Atlara, and Pi plugin, supporting prompt rewriting, agent frameworks, and desktop clients.
</think>


# Ollama 技术简报 — 2026-12-03

## 1. 今日要点

Ollama 项目今日在工具健壮性方面活动频繁，多个 PR 涉及 SSE 错误传播、VRAM 统计修复和 UI 响应优化，同时新增了多个社区集成。macOS M4 Pro MLX 性能回退问题（v0.40.17）仍处于开放状态，Inkling 2 架构继续暴露出解析器的边界问题。Docker 用户获得了在容器启动时预加载模型的统一 PR 方案。

## 2. 发布与破坏性变更

过去 24 小时内无新版本发布。最新的稳定版本仍为 **v0.40.19**（基于引用提交 `05414188`）。

## 3. 新模型与硬件支持

| 项目 | 描述 | 链接 |
|------|-------------|------|
| Inkling 2 Mini (GGUF) | 支持问题反馈：模型可加载但返回空响应（回退） | [#20074](https://github.com/ollama/ollama/issues/20074) |
| Mistral Multimodal Embed 1B (Clipstral) | 社区模型请求；Apache-2.0 双编码器，支持文本/图片/视频 | [#20040](https://github.com/ollama/ollama/issues/20040) |
| Gemma 4 工具调用解析 | 活跃 PR：处理带括号的参数及格式错误的调用 | [#20046](https://github.com/ollama/ollama/pull/20046), [#20025](https://github.com/ollama/ollama/pull/20025) |

**架构 / 后端说明：**

- **ROCm / Windows**：RX 7800 XT 上高主机内存占用问题在 v0.40.18 中仍未解决（[#19899](https://github.com/ollama/ollama/issues/19899)）
- **macOS MLX**：M4 Pro 上 Qwen 3.8 27b 性能回退，v0.40.17 起出现（[#19866](https://github.com/ollama/ollama/issues/19866)）

## 4. 性能与优化

| PR | 领域 | 详情 |
|----|------|---------|
| [#19632](https://github.com/ollama/ollama/pull/19632) | **VRAM 统计与 GPU 分片** | 移植上游修复，改善 draft/MoE 内存统计准确性及 `ollama ps` 中的 GPU 分片 |
| [#20090](https://github.com/ollama/ollama/pull/20090) | **聊天侧边栏渲染** | 批量渲染：初始 50 行，滚动时 +50 行；10k 条合成聊天平均加载时间 **1,670ms → <首行显示** |
| [#19818](https://github.com/ollama/ollama/issues/19818) | **Inkling 2 前缀缓存** | 每轮最多重算 2k token，原因是 prefill 批次拆分错位 |
| [#19910](https://github.com/ollama/ollama/pull/19910) | **MLX 分词器 Prepend 归一化** | 修复 Llama 2、TinyLlama、CodeLlama、Phi-3 分词器缺少前导 `▁` 的问题 |

## 5. 稳定性与回退

**🔴 高严重性**

| 问题 | 描述 | 状态 |
|-------|-------------|--------|
| [#19866](https://github.com/ollama/ollama/issues/19866) | 严重性能回退：macOS M4 Pro MLX Qwen 3.8 27b (v0.40.17) | OPEN，10 条评论 |
| [#19899](https://github.com/ollama/ollama/issues/19899) | Windows ROCm RX 7800 XT 100% GPU 卸载后主机内存占用过高 (v0.40.18) | OPEN，4 条评论 |

**🟡 中等严重性**

| 问题 | 描述 | 状态 | 修复 PR |
|-------|-------------|--------|--------|
| [#19696](https://github.com/ollama/ollama/issues/19696) | Windows `/api/chat` 长提示词（>70k 字符）约 19 秒后返回 500 "chat prompt error" | OPEN | — |
| [#20074](https://github.com/ollama/ollama/issues/20074) | Inkling 2 Mini (GGUF) 可加载但返回空响应 | CLOSED | — |
| [#1749](https://github.com/ollama/ollama/issues/1749) | Seed 参数不能可靠工作（重启后仍存在） | CLOSED | — |

**🟢 低严重性（新增）**

| 问题 | 描述 |
|-------|-------------|
| [#20079](https://github.com/ollama/ollama/issues/20079) | Inkling 2 解析器拒绝包含 `__` 的工具名称（影响 Home Assistant 集成） |
| [#20078](https://github.com/ollama/ollama/issues/20078) | Gemma4:31b 在短暂后缀移除后报告零缓存 token |
| [#20097](https://github.com/ollama/ollama/issues/20097) | CLI `/set nohistory` 仍会在内存中缓冲提示词 |
| [#20096](https://github.com/ollama/ollama/issues/20096) | Desktop ModelPicker 在 `cloudDisabled` 过滤前向 ollama.com 发送查询 |

## 6. 对应用开发者的影响

**SSE 与工具调用稳定性改进**
PR [#19936](https://github.com/ollama/ollama/pull/19936) 和 [#20093](https://github.com/ollama/ollama/pull/20093) 改进了流式错误传播及 `/api/chat` 工具结果中缺失的 `tool_name` 字段。如果你运行基于函数调用的 agent 工作流，这些变更将减少静默失败并改善 Gemini 兼容性。

**Docker 模型预加载**
Issue [#3369](https://github.com/ollama/ollama/issues/3369) 追踪的是 Docker 用户长期痛点：无法在不启动服务的情况下于容器启动时嵌入或拉取模型。持续关注，此问题解决后将大幅简化生产部署。

**Apple Silicon 分词器一致性**
修复 [#19910](https://github.com/ollama/ollama/pull/19910) 修正了 Llama 2、TinyLlama、CodeLlama 和 Phi-3 在 MLX 后端上的分词问题。如果你在 Apple Silicon 上观察到不一致的 embedding 或 token 计数，使用最新提交重建即可解决。

**VRAM 统计**
PR [#19632](https://github.com/ollama/ollama/pull/19632) 中的 VRAM 修复提升了 MoE/draft 模型及 GPU 分片场景下 `ollama ps` 的准确性。合并后更新即可获得多 GPU 配置下可靠的内存报告。

**Windows PowerShell 重定向**
文档 PR [#20094](https://github.com/ollama/ollama/pull/20094) 解释了 PowerShell 5.1 重定向输出时 UTF-8 乱码问题。如果你需要在 Windows 上记录 Ollama 输出，请使用 `[Console]::OutputEncoding = [System.Text.Encoding]::UTF8` 或通过 `Out-File -Encoding UTF8` 重定向。

**社区集成持续壮大**
今日新增九个社区集成（Kenma、almyty、Atlara、Atlara Code、Pi 插件等）。生态系统在提示词改写、agent 框架和桌面客户端领域持续扩展。

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to follow the rules:
- Output ONLY the translation, no preamble or explanation
- Preserve the Markdown structure exactly
- Keep URLs, numbers, dates, version tags, etc. as-is
- Use natural technical Chinese
- Keep issue/PR references as-is

Let me translate this carefully, maintaining the structure and using appropriate technical Chinese terminology.

Key translations to consider:
- "LiteLLM Daily Digest" → "LiteLLM 每日简报"
- "Today's Highlights" → "今日要点"
- "Releases & Breaking Changes" → "版本发布与破坏性变更"
- "New Model & Hardware Support" → "新增模型与硬件支持"
- "Performance & Optimization" → "性能与优化"
- "Stability & Regressions" → "稳定性与回归问题"
- "What This Means for Application Developers" → "对应用开发者的影响"

Let me translate the full document now.
</think>


# LiteLLM 每日简报 — 2026-12-03

---

## 1. 今日要点

本期 LiteLLM 发布了两个稳定版本（新 LTS v1.108.22 和 v1.112.0）以及 v1.113.0-rc.1 候选版，OAuth 凭证刷新协调机制已 backport 到两个稳定分支，以防止多副本代理集群因令牌失效而卡死。对运维人员而言最关键的是：guardrail 回归问题 #55581——带有 `default_on: true` 的 `llm_as_a_judge` 钩子会在自身的 judge 调用上无限递归，RSS 增长约 1 GB/s，直至 OOM 杀死进程，使用该模式的部署需立即禁用或打补丁。

---

## 2. 版本发布与破坏性变更

| 版本 | 类型 | 说明 |
|---------|------|-------|
| [v1.113.0-rc.1](https://github.com/BerriAI/litellm/releases/tag/v1.113.0-rc.1) | 候选版 | 预发布测试版，请勿用于生产环境 |
| [v1.112.0](https://github.com/BerriAI/litellm/releases/tag/v1.112.0) | 稳定版 | 最新主线稳定版 |
| [v1.108.22](https://github.com/BerriAI/litellm/releases/tag/v1.108.22) | **LTS** | 新的 LTS 锚点；拉取 `ghcr.io/berriai/litellm:lts` 以跟踪 |

### Backport 补丁已合入
- [#55730](https://github.com/BerriAI/litellm/pull/55730) — MCP OAuth 凭证刷新、dead-grant 隔离、托管重认证 → **stable/1.112.x**
- [#55731](https://github.com/BerriAI/litellm/pull/55731) — 同上 → **lts/1.108.x**

> **迁移注意事项：** 在 1.112.x 和 1.108.x 上运行的多副本代理部署需重启所有副本以使 OAuth 生命周期修复生效；否则副本在令牌轮换后可能持有过期令牌。

---

## 3. 新增模型与硬件支持

| 模型 / 供应商 | 端点 / 后端 | 说明 |
|------------------|--------------------|-------|
| `gemini/gemini-4-live` | Chat + Translate | 通过 [#55746](https://github.com/BerriAI/litellm/pull/55746) 添加 |
| `gemini/gemini-4-live-translate` | Chat | 同上 PR |
| `azure/gpt-6.1-terra` | Chat + 工具调用 | 已添加一级成本追踪（[#55521](https://github.com/BerriAI/litellm/pull/55521)）；`reasoning_effort: none` 现已接受（[#55750](https://github.com/BerriAI/litellm/pull/55750)） |
| `azure/gpt-6.2-sol` | Chat | 已添加一级成本追踪；已添加工具调用用例 |
| `baseten/glm-5.4` | — | 成本映射更新（[#55690](https://github.com/BerriAI/litellm/pull/55690)） |
| `fal_ai/veed/reframe` | 视频转视频 | 新的 Fal 端点，定价 $0.008333/秒（[#55748](https://github.com/BerriAI/litellm/pull/55748)） |
| Perplexity 网络搜索 | Chat | 功能标志已启用，待 #55310 合并（[#55690](https://github.com/BerriAI/litellm/pull/55690)） |
| Bedrock Qwen3 Next US | 输入 | 成本映射更新（[#55690](https://github.com/BerriAI/litellm/pull/55690)） |

---

## 4. 性能与优化

### 已合入
- **嵌入请求的零重试限制现已生效**（[#44806](https://github.com/BerriAI/litellm/pull/44806)）— 嵌入调用的 `max_retries=0` 现在在同步和异步路径中均被遵守；正数限制和默认行为不变。
- **向量存储文件属性保留**（[#44616](https://github.com/BerriAI/litellm/pull/44616)）— 文件元数据中的数字和布尔类型自定义属性现在在创建/更新时被保留；内部隐藏参数仍会被剥离。
- **Claude Code 自动模式分类器修复**（[#55757](https://github.com/BerriAI/litellm/pull/55757)）— 用户审批现在保留在自动模式分类器的对话记录中而非被剥离，修复了长会话上的命令阻塞问题。
- **类型清理**（[#55751](https://github.com/BerriAI/litellm/pull/55751)）— 清除了 15 个文件中 21 个 basedpyright `Any` 错误；759 个仍待设计决策。

### 进行中
- **健康感知的模型元数据聚合**（[#55523](https://github.com/BerriAI/litellm/issues/55523)）— 功能请求：当后台健康检查启用时，可选择性地将不健康的部署排除在元数据聚合之外。
- **批量添加团队成员**（[#55612](https://github.com/BerriAI/litellm/pull/55612)）— UI 现支持 CSV 上传或粘贴邮件列表以批量注册团队成员，并可设置共享角色和预算。

---

## 5. 稳定性与回归问题

### 🔴 严重（活跃 — 尚无修复 PR）
| 问题 | 描述 | 严重程度 |
|-------|-------------|----------|
| [#55581](https://github.com/BerriAI/litellm/issues/55581) | `llm_as_a_judge` guardrail 带有 `default_on: true` 时会在自身 judge 调用上递归 → RSS 增长约 1 GB/s → OOM 杀死。一次请求即可触发。 | **严重** |
| [#53716](https://github.com/BerriAI/litellm/issues/53716) | 通过 LiteLLM Proxy + OpenWebUI 的 Azure AI 模型抛出 `ContextWindowExceededError`，尽管默认模型参数正确（18 条评论） | 高 |

### 🟠 高（活跃或近期关闭）
| 问题 | 描述 | 修复 PR |
|-------|-------------|--------|
| [#37031](https://github.com/BerriAI/litellm/issues/37031) | MCP 自动执行（`require_approval: "never"`）劫持了代理客户端的客户端 `tool_use`（Claude Code），导致所有非 MCP 工具失效 | — |
| [#48589](https://github.com/BerriAI/litellm/issues/48589) | 同步 `Router.completion` 使用 Redis + rpm/tpm 限制时，每次调用打开一个新 Redis 连接且从不关闭 | — |
| [#41431](https://github.com/BerriAI/litellm/issues/41431) | 密钥级别的 `opted_out_global_guardrails` 在密钥属于团队时被静默忽略 | — |
| [#25323](https://github.com/BerriAI/litellm/issues/25323) | `least_busy.py` 缺陷抑制了对某些接口的流量 → 长期零请求 | — |
| [#39180](https://github.com/BerriAI/litellm/issues/39180) | `ValkeySemanticCache` 使用 `redis-py >= 5` 时因过时的驼峰式 `indexDefinition` 导入而在导入时崩溃（影响 1.94.0–1.99.0） | — |

### 🟡 中等（近期关闭）
| 问题 | 描述 | 状态 |
|-------|-------------|--------|
| [#55461](https://github.com/BerriAI/litellm/issues/55461) | Bedrock Converse 从工具 schema 中丢弃 `null` 值 | **已关闭** |
| [#48589](https://github.com/BerriAI/litellm/issues/48589) | 使用 RPM/TPM 限制时 Redis 连接泄漏 | 活跃 |
| [#54855](https://github.com/BerriAI/litellm/issues/54855) | `/v1/responses` 与 Claude 5.x 一起使用时，重放时 thinking/text 块顺序错乱 → Claude 拒绝对话 | 活跃 |
| [#54315](https://github.com/BerriAI/litellm/issues/54315) | `litellm/llms/ollama/chat/transformation.py` 中的 `JSONDecodeError` | 活跃 |
| [#54172](https://github.com/BerriAI/litellm/issues/54172) | Bedrock Converse 进程级 `bedrock_tool_name_mappings` 在不同请求和 API 密钥间重写工具名称 | 活跃 |
| [#51456](https://github.com/BerriAI/litellm/issues/51456) | Bedrock Llama 原生流式传输丢弃提供商的 `prompt_token_count`，导致提示词 token 计数偏低 | 活跃 |
| [#55522](https://github.com/BerriAI/litellm/issues/55522) | `token_counter` 将 Gemini 思考签名计入 `tool_call_id`，导致有效请求被 `enable_pre_call_checks` 拒绝 | 活跃 |
| [#55604](https://github.com/BerriAI/litellm/issues/55604) | 禁用词文件中的空行添加了空关键词 → 所有文本被拒绝 | 活跃 |
| [#55730](https://github.com/BerriAI/litellm/pull/55730) | MCP OAuth 凭证刷新协调机制 backport 到 1.112.x | **已合并** |
| [#55731](https://github.com/BerriAI/litellm/pull/55731) | MCP OAuth 凭证刷新协调机制 backport 到 1.108.x（LTS） | **已合并** |

---

## 6. 对应用开发者的影响

1. **立即检查 `llm_as_a_judge` guardrail 配置。** 如果你在 pre-call `llm_as_a_judge` 钩子上使用了 `default_on: true`，请在补丁发布前将其禁用或改为 `default_on: false`——当前行为在有任何流量时都会导致 OOM kill。

2. **多副本 LTS/1.112.x 用户：重启所有 Pod。** OAuth 凭证刷新 backport（[#55730](https://github.com/BerriAI/litellm/pull/55730)、[#55731](https://github.com/BerriAI/litellm/pull/55731)）修复了多副本部署中静默的令牌过期问题。需要滚动重启才能激活。

3. **嵌入调用方：验证重试行为。** 如果你依赖的是之前的错误行为（即无论 `max_retries` 如何嵌入请求始终重试），请确认新的行为（零重试生效）不会破坏你的错误处理逻辑。

4. **Claude Code + MCP 用户：测试你的工具链。** 问题 [#37031](https://github.com/BerriAI/litellm/issues/37031) 表明 MCP 自动执行模式可能会遮蔽代理客户端发送的非 MCP 工具。如果你在 LiteLLM 后运行 Claude Code 并配置了任何 MCP 工具，请在假设功能完整前测试所有工具路径。

5. **Azure AI + OpenWebUI 用户：关注上下文窗口错误。** 问题 [#53716](https://github.com/BerriAI/litellm/issues/53716) 讨论活跃（18 条评论），可能需要在模型配置中显式设置 `max_tokens` 或 `context_window` 参数覆盖，直至问题解决。

6. **使用 `redis-py >= 5` 的 ValkeySemanticCache 用户：避免 1.94.0–1.99.0。** 升级到更新版本，或如果你依赖 Valkey 缓存，请将 `redis-py` 固定在 `< 5`。

---

*本简报基于 BerriAI/litellm 的 GitHub 数据生成 — 2026-12-03*

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to:
1. Translate all the content while maintaining the Markdown structure
2. Keep all URLs, issue numbers, repository slugs, etc. as-is
3. Use natural technical Chinese register
4. Output ONLY the translation, no preamble or explanation
5. Keep markdown fences if any (there are none at the outer level)
6. Preserve tables, headings, lists, etc.

Let me translate section by section:

**Title:** "Unsloth Digest — 2026-12-03" → "Unsloth 技术简报 — 2026-12-03"

Let me go through carefully and translate all English text while keeping technical terms, URLs, and code identifiers in their original form.

Key translations needed:
- "Today's Highlights" → "今日要点"
- "Releases & Breaking Changes" → "版本发布与破坏性变更"
- "New Model & Hardware Support" → "新模型与硬件支持"
- "Performance & Optimization" → "性能与优化"
- "Stability & Regressions" → "稳定性与回归问题"
- "What This Means for Application Developers" → "对应用开发者的影响"
- "Ranked by severity" → "按严重程度排序"
- Various technical terms need careful handling

Let me translate this carefully:
</think>


# Unsloth 技术简报 — 2026-12-03

## 1. 今日要点

Unsloth 今天在 GGUF packed-layer 处理和多专家模型支持方面有大量后端工作落地，包括 GGUF 权重上的 CPU LoRA 训练、FSDP2 冻结嵌入改进，以及通过 vLLM 扩展 Mixtral 和 Qwen3-Next 的专家并行支持。在稳定性方面，多位 AMD ROCm 用户报告 llama-server 在 RDNA 3.5 集显（890M）和 APU（8060S）上崩溃约 100 tokens 后出现故障，暗示 ROCm 后端可能存在内存管理缺陷，需要针对性修复。

---

## 2. 版本发布与破坏性变更

| 项目 | 详情 | 链接 |
|------|---------|------|
| **无新版本** | 过去 24 小时内无标签发布。 | — |

**值得关注的已合并 PR：**
- #20418：Studio 现在下载 Windows MXC 运行时时会遵循 npm registry 镜像配置，修复了无法访问 `registry.npmjs.org` 的离线/气隙环境问题。（2026-12-02 合并）

---

## 3. 新模型与硬件支持

| 模型 / 架构 | 后端 | 说明 |
|---------------------|---------|-------|
| **Mixtral**（通过专家并行） | vLLM（`fast_inference = True`） | 修复 `block_sparse_moe` 专家重建后，现在支持专家并行（`UNSLOTH_EP_SIZE`）。 | [#20828](https://github.com/unslothai/unsloth/pull/20828) |
| **Qwen3-Next**（通过专家并行） | vLLM（`fast_inference = True`） | 修正单共享权重处理后，现在支持专家并行。 | [#20828](https://github.com/unslothai/unsloth/pull/20828) |
| **GGUF packed 模型** | CPU | `gguf_packed = True` 现在支持通过 transformers GGUF quantizer hooks 在 CPU 后端进行 LoRA 训练。 | [#20820](https://github.com/unslothai/unsloth/pull/20820) |
| **AMD gfx950**（MI350/MI355） | ROCm MoE fallback | LDS 缓冲区计数现在会考虑 gfx950 上 160 KiB LDS vs. gfx1151 的差异；影响 `UNSLOTH_MOE_DISABLE_AUTOTUNE` 配置适配。 | [#20857](https://github.com/unslothai/unsloth/pull/20857) |
| **ExLlamaV3 & Strata** | Studio | 引擎注册表重构新增两个超越 vLLM/SGLang 的自托管推理引擎。 | [#20627](https://github.com/unslothai/unsloth/pull/20627) |

---

## 4. 性能与优化

| 类别 | 变更 | 影响 | 链接 |
|----------|--------|--------|------|
| **GGUF offload** | `offload_layers = "auto"` 现在从 GGUF 头部获取层分布尺寸，而非将整个模型加载到 GPU。 | 避免大 GGUF 文件在需要部分 offload 时 OOM。 | [#20830](https://github.com/unslothai/unsloth/pull/20830) |
| **并行路由** | 修复 `UNSLOTH_PARALLEL=auto`，使 `gguf_file` 在使用 `offload_layers` 时路由到 DDP 而非 FSDP2（后者在 `shard_model` 时失败）。 | 解决多 GPU 场景下 GGUF 层流式加载时的崩溃问题。 | [#20861](https://github.com/unslothai/unsloth/pull/20861) |
| **FSDP2 冻结嵌入** | 部分 CPU offload 下，冻结的 `embed_tokens` / `lm_head` 不再保留在根单元，避免训练步骤中的 held gather。 | 降低含非绑定头的模型的主机内存峰值，缩短步延迟。 | [#20854](https://github.com/unslothai/unsloth/pull/20854) |
| **GGUF packed 专家缩放** | `GgufExpertParam.packed_grouped_mm` 现在在分组 GEMM 前对每个专家应用 `.scale`，保持 fp16 乘积在合理范围内。 | 修复 packed 专家 fp16 MoE 训练时的数值溢出风险。 | [#20860](https://github.com/unslothai/unsloth/pull/20860) |
| **int8 LoRA sm75** | sm75 输入梯度行块大小现在从 `_free_device_bytes` 计算，并遵循 `torch.cuda.set_per_process_memory_fraction`。 | 改善老旧 GPU（T4、V100）上 int8 LoRA 的内存调度。 | [#20859](https://github.com/unslothai/unsloth/pull/20859) |
| **Studio 图像批处理** | 现在仅在该 GPU 系列的离线 G2c 质量判定为安全时才启用竞速端点的批处理收益。 | 确保批处理加速仅在经过验证安全的环境激活；适用于约 7 个系列/卡型对（RTX 3090/4090/5090、Ada、B200 等）。 | [#20831](https://github.com/unslothai/unsloth/pull/20831) |
| **HunyuanImage-2.1** | DiT 处理前移除填充的文本列；全零的 ByT5 字形行（无字形文本时）不再通过 transformer 块处理。 | 减少文本密集型提示的计算和内存开销。 | [#20850](https://github.com/unslothai/unsloth/pull/20850) |
| **AsyncGRPO 恢复** | 跳过逻辑现在在重新生成前丢弃已训练组，防止提示被重复训练。 | 修正中断 GRPO 运行时的正确性问题并节省时钟时间。 | [#20862](https://github.com/unslothai/unsloth/pull/20862) |

---

## 5. 稳定性与回归问题

> 按严重程度排序（S1 → 崩溃/死锁，S2 → 结果错误，S3 → 体验降级）。

| 严重程度 | 问题 | 环境 | 状态 | 修复 PR |
|----------|-------|-------------|--------|--------|
| **S1** | llama-server 在 AMD Radeon 890M（gfx1150）和 8060S（gfx1151）上约 100 tokens 后崩溃（退出码 `0xC0000374` / `0xC0000409`）。 | Windows，ROCm 7.1/7.14，Unsloth Desktop v0.1.926-beta | 开放中 | — |
| **S1** | `Inkling-2-Mini-DFlash2-GGUF:BF16` 模型加载失败，"llama-server failed to start"——可能是 GGUF 有效性或内存问题。 | Unsloth Desktop，BF16 GGUF | 开放中 | — |
| **S1** | Unsloth 在长时间运行中杀死自己的后端进程，自我崩溃。 | Unsloth Desktop | 开放中 | — |
| **S2** | Studio 为多块推理 GGUF 模型在内容中留下 `</think>` 定界符和推理文本，破坏 Deep Research 规划功能。 | Studio（WSL2 Ubuntu 24.04，GGUF） | 开放中 | — |
| **S2** | "Full access" 沙箱逃逸：切换执行环境为 Full Access 后未生效；命令仍在沙箱中运行。 | Unsloth Desktop | 开放中 | — |
| **S3** | Windows 11 ARM64（RTX Spark N1X）上 GPU 未被检测到，原因是 Smart App Control 阻止了 NumPy 的 `_umath_linalg.pyd`。 | Windows 11 ARM64，Unsloth Desktop | 开放中 | — |
| **S3** | Linux 桌面在本地模型推理时 UI 交互冻结（thinking 状态、工具调用）。 | Linux 桌面，本地 GGUF | 开放中 | — |
| **S3** | 最近更新后 Inkling 2 Mini 在 Vulkan/AMD 780M 上性能大幅下降。 | Debian 13，AMD 780M，Vulkan，llama.cpp b12858 | 开放中 | — |

---

## 6. 对应用开发者的影响

**推理与服务团队：**
- 如果你使用 Mixtral 或 Qwen3-Next 配合专家并行 vLLM，[#20828](https://github.com/unslothai/unsloth/pull/20828) 的修复已上线；请验证 MoE 路由现在是否正确。
- 新的引擎注册表（[#20627](https://github.com/unslothai/unsloth/pull/20627)）意味着 ExLlamaV3 和 Strata 在 Studio 中成为一等公民——如果需要 vLLM/SGLang 之外的替代推理后端，这将非常有用。
- 使用多 GPU 的 GGUF 用户应确认 `offload_layers` 现在正确路由到 DDP 而非 FSDP2，消除了 shard-model 失败的一类问题。

**微调团队：**
- GGUF packed 权重的 CPU 后端 LoRA（[#20820](https://github.com/unslothai/unsloth/pull/20820)）实现了无 GPU 的低内存微调工作流。
- FSDP2 中的冻结嵌入处理（[#20854](https://github.com/unslothai/unsloth/pull/20854)）减轻了含非绑定头的模型的主机内存压力——与嵌入密集型架构相关。
- packed 专家的 fp16 MoE 训练不再有溢出风险（[#20860](https://github.com/unslothai/unsloth/pull/20860)）。

**桌面/Agent 开发者：**
- AMD ROCm 崩溃问题（gfx1150/gfx1151）目前活跃且未修复；在修复发布前请避免在这些 APU 上使用 Unsloth Desktop。
- Smart App Control 阻止 Windows ARM64 上的 NumPy（[#20702](https://github.com/unslothai/unsloth/issues/20702)）是实际部署中的阻碍；考虑禁用它或使用非 PPL 签名的 Python 环境。
- 远程 Unsloth 连接（[#20450](https://github.com/unslothai/unsloth/pull/20450)）现在在远程实例上执行工具——适用于 HTTPS 后的分布式 Agent 设置。

**RAG / Agent 工作流构建者：**
- `SKILL.md` 的 `user-invocable: false` 支持（[#20655](https://github.com/unslothai/unsloth/issues/20655)）让你可以暴露 Agent 专用技能而不在 @ 菜单中显示——这对生产 Agent 应用的清晰 UX 很重要。
- 工具临时文件现在保存在项目文件夹外（[#20839](https://github.com/unslothai/unsloth/pull/20839)），防止 Agent 驱动项目工作流中的 Git 噪音。

</details>

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*
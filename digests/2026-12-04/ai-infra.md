# AI 基础设施日报 2026-12-04

> 生成时间: 2026-12-03 21:44 UTC | 覆盖项目: 6 个

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## 横向对比

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to:

1. Translate the content accurately into natural technical Chinese
2. Preserve all Markdown structure exactly
3. Keep all technical identifiers, URLs, issue numbers, code references as-is
4. Use the register of a Chinese developer newsletter

Let me go through the document carefully and translate it section by section.
</think>


# AI 基础设施生态 —— 跨项目对比报告

## 2026-12-04

---

## 1. 生态全景

AI 推理基础设施生态正处于横向扩张与纵向深化的并行推进期。横向上，主流服务引擎（vLLM、SGLang）竞相拓展硬件支持版图——AMD ROCm、NVIDIA Blackwell/Rubin、Intel XPU、华为昇腾、T-Head PPU——而本地运行时（llama.cpp、Ollama）则将后端多样性延伸至移动和边缘场景。纵向上，各项目在技术栈中上下渗透：vLLM 面向 gRPC render service 的新版 Rust 前端剑指网关层，LiteLLM 的防护栏和路由功能占据 API 代理层，Unsloth 则将 Studio 打造成从训练到推理的完整闭环。当下最核心的共同趋势是**量化成为首要的性能杠杆**——每个项目都有 INT4/FP8/NVFP4/MXFP4 核函数的活跃开发，vLLM 的 Marlin→Humming 迁移则标志着整个领域正经历一轮代际级内核重构。

---

## 2. 活跃度对比

| 项目 | 24h 内更新的 Issues | 24h 内更新的 PRs | 24h 内的 Release | 1.0 / 重大里程碑 |
|---------|---------------------|-------------------|----------------|-----------------------|
| **vLLM** | ~20（参与度高，65 条评论的路线图议题） | ~20 | 无 | Q4 2026 路线图 SIG（#61024）；Rust 前端能力对齐跟踪（#44280） |
| **SGLang** | ~21 | ~46 | 无 | SGLang 1.0 稳定性发版跟踪已启动（#50045） |
| **llama.cpp** | ~21 | ~46 | 10 次提交（b12969–b12946） | 无正式 1.0；滚动发布，CI 完备 |
| **Ollama** | ~21 | ~46 | 无（v1.108.24 LTS 近期发布） | LTS 维护通道；v1.108 分支 |
| **LiteLLM** | ~18 | ~40+ | v1.108.24（LTS） | Okta agent 绑定工作流（#55555–#55558、#53610–#53612） |
| **Unsloth** | ~12 | ~10 | 无 | 无正式版本里程碑；Studio + 训练集成持续推进 |

**小结：** llama.cpp 和 Ollama 按提交量领先发布节奏；SGLang 和 vLLM 在战略复杂度上领先——拥有正式的 1.0 路线图。LiteLLM 是今日唯一正式发版的项目。Unsloth 活跃度最低，但项目范围也更聚焦（Studio + 训练）。

---

## 3. 模型支持竞赛

### 各项目新增模型支持情况

| 模型 / 架构 | vLLM | SGLang | llama.cpp | Ollama | Unsloth |
|---------------------|------|--------|-----------|--------|---------|
| **Qwen4** | ✅（RFC，#33626） | ✅ | ✅（b12969） | — | — |
| **Ergo（1.1T/55B MoE）** | ✅（#71117） | — | — | — | — |
| **DeepSeek-V4.1** | ✅ FP8 KV Cache（#67560） | — | ✅（b12952 内存优化） | — | — |
| **GLM-5.3-Flash** | ✅（Hopper 上，#45373） | ✅ EAGLE on AMD（#54755） | — | — | — |
| **Muse-Spark（Open-816B）** | ✅（#64018，MI300X） | ✅ trtllm_mha 快 12%（#51865） | — | — | — |
| **Inkling-2-Mini** | — | ✅（#51865） | — | ✅（DGX Spark，OOM） | ✅ GGUF 崩溃（#20480） |
| **molmo3** | — | ✅ 服务端 grounding（#20131） | — | ✅ 服务端 + MLX（#20126） | — |
| **Ming-Image-0.2-Design-Layer** | — | ✅（#54998） | — | — | — |
| **Granite Docling V2 2B** | — | — | ✅ mtmd（#33607） | — | — |
| **Perplexity-embed-v1-0.6b** | — | ✅（#19526） | — | — | — |

**领先者：** vLLM 在新前沿模型的覆盖上最广。SGLang 在 NVIDIA 优化模型和多模态方面竞争力极强。llama.cpp 在 GGUF 模型广度和本地/边缘部署场景领先。Ollama 部署最简便，但新架构上稳定性回归问题最多。

---

## 4. 性能前沿

### 优化工作集中点

| 领域 | 领先项目 | 核心工作 |
|--------|----------------|----------|
| **KV Cache 量化（FP8/NVFP4）** | vLLM | DeepSeek-V4.1 FP8 KV（ROCm 上 Sparse MLA，#67560）；按架构独立量化 lm_head（#69574）；直接 reload 支持在线量化（#71471） |
| **投机解码** | vLLM | SoloSpec 自投机 + 树形草稿 + LiLiCorr 相关器（#71391、#71382、#71379）——架构层面最为超前 |
| **Context-Parallel / TP 扩展** | SGLang | MiniMax-M3.1 TP2 token 分片 residual、eager verify 切分、CP indexer 切分（#51602、#51604、#51597） |
| **Vulkan 量化 KV** | llama.cpp | xe_fa 核函数现已支持 Intel Xe 上的量化 KV Cache（#33636、b12946） |
| **Metal / Apple Silicon** | Ollama + Unsloth | Inkling 2 Mini Metal 加速（Ollama #20127）；MLX 非活跃对话 cache 持久化（Ollama #19745） |
| **量化内核（INT4/FP8）** | vLLM | Marlin→Humming 迁移跟踪（#65560）——覆盖 Hopper/Blackwell 上的 INT4/INT8/FP8/MXFP4/NVFP4/MXFP6 |
| **MoE 内存优化** | llama.cpp | DeepSeek4 indexer mask 精简；Laguna/AfMoE 内存带宽优化；MoE cache 复用（~3.8 GB） |
| **小显存 GPU 内存扩展** | Ollama | `--fit` 启发式比例缩放（#20116）——4 GB 显存下 1.6 倍加速 |
| **Flash Attention（Vulkan/Metal）** | llama.cpp | bf16 K/V + kv_rows 部分 chunk 修复（#33608）；ANV PP 回归尚未解决（#27638） |
| **AMD ROCm 优化** | vLLM + SGLang | 两方均活跃：vLLM HiSparse（#60358）、RoPE+KV fusion（#71456）、DeepSeek FP8 MLA；SGLang MiniMax-M3.1 TP4 FP8 GEMM（#54983） |

**各维度性能领先者：**
- **NVIDIA 生产级服务** → vLLM（量化覆盖最广、SoloSpec、P/D 分离）
- **Context-Parallel 扩展** → SGLang（MiniMax-M3.1 TP2 工作领先）
- **本地 / 边缘推理** → llama.cpp（Vulkan xe_fa 量化 KV、Hexagon、SYCL、OpenCL 后端覆盖最广）
- **一键部署** → Ollama（体验最佳，但稳定性回归是隐患）
- **训练 + 服务一体化** → Unsloth（Studio UI + GGUF 导出 + llama-server + GRPO/DPO 闭环，市面独此一家）

---

## 5. 分层定位

### 各项目在技术栈中的位置

```
┌──────────────────────────────────────────────────────────────┐
│  网关 / 路由层                                                │
│  LiteLLM — API 代理、密钥管理、防护栏、流量路由                │
├──────────────────────────────────────────────────────────────┤
│  分离式服务 / 编排层                                          │
│  vLLM — 通过 MooncakeConnector 实现 P/D 分离                 │
│  SGLang — 通过 Miles hooks 实现 GPU weight delta decode      │
├──────────────────────────────────────────────────────────────┤
│  推理引擎（核心）                                             │
│  vLLM — CUDA 原生、生产级、Rust 前端逐步成熟                  │
│  SGLang — RADAR 调度器、基于树结构的投机解码                  │
│  llama.cpp — 跨后端（CPU/Vulkan/Metal/CUDA/ROCm/SYCL）       │
├──────────────────────────────────────────────────────────────┤
│  本地 / 边缘运行时                                            │
│  OOmama — 单文件、开箱即用、macOS/Windows 原生               │
├──────────────────────────────────────────────────────────────┤
│  训练 + 微调 + 服务（一体化）                                 │
│  Unsloth — Studio UI、GGUF 导出、llama-server、GRPO/DPO      │
└──────────────────────────────────────────────────────────────┘
```

**各层核心差异：**

- **网关层**：LiteLLM 主导代理层。vLLM 正通过新版 Rust gRPC sidecar（`vllm.Render` / `GrpcLlm`）向该领域渗透。代理层竞争压力将持续增加。
- **引擎层**：vLLM 和 SGLang 在 NVIDIA 上正面竞争；SGLang 调度原语更优（RADAR），vLLM 量化覆盖更广。llama.cpp 则占据"任意平台运行"的市场。
- **本地运行时**：Ollama 是消费级首选；llama.cpp 是开发者/嵌入式首选。二者差距正在缩小——llama.cpp 的 server 组件已越来越具备生产级品质。
- **训练层**：Unsloth 独一无二地提供从微调（GRPO/DPO）到服务（llama-server）的 Studio UI 闭环。其他项目在该层均无直接竞争。

---

## 6. 趋势信号

### 从今日动态提炼的行业趋势

**1. 量化内核正处于重写期**
vLLM 的 Marlin→Humming 迁移（#65560）是本季度生态内最重要的内核变更。它标志着为 Ampere 架构打造的 INT4/FP8 内核路径需要全面重写才能在 Hopper 和 Blackwell 上高效运行。使用 AWQ/GPTQ 量化模型的 agent/应用开发者应密切关注——迁移到 Humming 需要对模型重新量化，且可能引入新的正确性或性能边界问题。

**2. 投机解码正在分裂为多种架构竞争**
三种差异化路线已同时上线：
- **自投机（SoloSpec，vLLM）**：单一模型通过 LoRA 适配器自行生成草稿
- **树形草稿（SGLang、vLLM）**：显式树结构配合最长接受路径选择
- **DSpark/自动草稿（Ollama、Unsloth）**：运行时自动选择轻量级辅助模型

各方案取舍分明。自投机无需单独的草稿模型，但需要微调。树形草稿吞吐接受率高，但调度复杂度大。DSpark 部署最简单，但在消费级 GPU 上可能导致吞吐退化（Unsloth #21204）。预计 2027 年会收敛至统一 API。

**3. AMD ROCm 不再是配角**
vLLM（#67560、#60358、#71456）和 SGLang（#54983、#54755）均在 MI300X 和 MI355X 上有大量活跃的 ROCm 优化工作。llama.cpp 也有 ROCm 上的 GGUF（#54526）和 AMD Metal shader（#33629）。ROCm 从"能用"到"认真优化"的转变是今日最值得关注的变化之一。持有 AMD 硬件的组织在接下来 1–2 个发布周期内将看到可观的吞吐提升。

**4. P/D 分离正在走向成熟**
vLLM 的 MooncakeConnector（#60523）和 SGLang 的 GPU weight delta decode（#42210）代表了 prefill/decode 分离推理的两种趋同方案——节点间传递 KV cache delta 而非完整激活值。这对于长上下文 MoE 模型至关重要——这类场景中 prefill 时间占比极大。"研究可用"到"生产就绪"的 P/D 分离差距正在收窄。

**5. MCP 正在打破 Agent 工具栈**
LiteLLM 的严重 bug（#37031）——MCP auto-execute 静默替换所有非 MCP 工具——影响了任何经由 LiteLLM 且启用了 MCP 工具的 agent 工作流。这是生产级 agent 部署的系统性风险。修复进展将受到高度关注；其根本问题（服务端工具注入覆盖客户端决策）反映了 MCP 规范中一个基础性的设计张力。

**6. 小显存 GPU 正在获得一等公民待遇**
Ollama 的 `--fit` 比例缩放（#20116）和 vLLM 的 batch invariance FP32 logprobs（#70920）都在解决资源受限场景下不成比例的痛点——这些问题此前只在数据中心 GPU 上被处理过。面向商品级 GPU（RTX 4070、集显、NPU）的服务化趋势，正在驱动内存比例调度方面的工程投入。

---

### Agent 和应用开发者关注事项

| 关注事项 | 项目 | 时间线 | 行动建议 |
|-----------|---------|----------|--------|
| **Marlin→Humming 迁移** | vLLM | 2027 Q1 | Humming 就绪后对 INT4/AWQ 模型重新量化；与当前基线对比验证 |
| **SoloSpec 自投机解码** | vLLM | 活跃开发中 | 评估其用于无独立草稿模型的延迟敏感型单一模型部署场景 |
| **SGLang 1.0 兼容性策略** | SGLang | 活跃进行 | 1.0 发布时查阅升级说明；静默错误配置将升级为显式报错 |
| **LiteLLM MCP 劫持修复** | LiteLLM | 严重，尚无修复 | 审查所有经由 LiteLLM + MCP 路由的 Claude Code / agentic 客户端 |
| **已发布镜像中的 CVE-2025-4565** | LiteLLM | 尚无修复 | 固定使用已知良好镜像 tag，或从源码重新构建 |
| **ROCm 堆损坏** | vLLM + Unsloth | 存在中的 bug | 在问题解决前，避免在 AMD Windows 上进行生产级服务 |
| **DGX Spark 回归** | Ollama | 活跃，严重 | 生产 GB10 部署暂用 0.34.4 |
| **MoE cache 复用（-ub 8192 下 ~3.8 GB）** | llama.cpp | 合并中 | MoE decode 工作负载预期内存带宽下降 |
| **Intel XPU bf16** | Unsloth | 已损坏 | bf16 微调禁用 XPU；仅使用 ROCm 或 CUDA |
| **P/D 分离生产就绪度** | vLLM + SGLang | 2027 年 | 跟踪长上下文 MoE 工作负载是否受益；开始架构评估 |

---

*跨项目摘要，编译自 vLLM、SGLang、llama.cpp、Ollama、LiteLLM 和 Unsloth 的 GitHub 活动数据 —— 2026-12-04。*

---

## 各项目详细报告

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

<think>The user wants me to translate a technical report/digest about the vLLM project from English to Simplified Chinese. Let me translate this carefully, following all the rules:

1. Output ONLY the translation - no preamble, no explanation, no markdown fences
2. Preserve all Markdown structure exactly - headings, tables, lists, etc.
3. Keep URLs, numbers, dates, code spans, etc. verbatim
4. Keep project names, repository slugs, usernames, version tags, file paths, API/config identifiers in original form
5. Use natural technical Chinese, register of a Chinese developer newsletter

Let me go through and translate this carefully:

**Title:** vLLM Project Digest — 2026-12-04
→ vLLM 项目动态 — 2026-12-04

**Section 1: Today's Highlights**
Let me translate the paragraph:
"The vLLM community is advancing Rust frontend parity with a new gRPC-based render service for stateless sidecar deployments (#71356), while SoloSpec speculative decoding lands its tree-drafting architecture (#71391, #71382) enabling self-speculative decoding with trained draft adapters. On the hardware side, AMD ROCm gains momentum with DeepSeek-V4.1 FP8 KV cache support for Sparse MLA (#67560) and HiSparse enablement (#60358), alongside NVIDIA SM107/Rubin build fixes (#71444) and a pending Marlin→Humming quantization replacement tracker (#65560)."

vLLM 社区正在推进 Rust 前端的功能对齐工作，新增了基于 gRPC 的 render 服务以支持无状态 sidecar 部署模式（#71356），同时 SoloSpec 投机解码的树状 drafting 架构已落地（#71391, #71382），实现了基于训练草案适配器的自投机解码。在硬件层面，AMD ROCm 生态持续发力，新增了 DeepSeek-V4.1 FP8 KV 缓存对 Sparse MLA 的支持（#67560）以及 HiSparse 的启用（#60358），同时修复了 NVIDIA SM107/Rubin 的构建问题（#71444），并开启了 Marlin→Humming 量化替换的追踪工作（#65560）。


→ vLLM 社区正在推进 Rust 前端的功能对齐工作，新增了基于 gRPC 的 render 服务以支持无状态 sidecar 部署模式（#71356），同时 SoloSpec 投机解码的树状 drafting 架构已落地（#71391, #71382），实现了基于训练草案适配器的自投机解码。在硬件层面，AMD ROCm 生态持续发力，新增了 DeepSeek-V4.1 FP8 KV 缓存对 Sparse MLA 的支持（#67560）以及 HiSparse 的启用（#60358），同时修复了 NVIDIA SM107/Rubin 的构建问题（#71444），并开启了 Marlin→Humming 量化替换的追踪工作（#65560）。

vLLM 社区正在推进 Rust 前端的功能对齐工作，新增了基于 gRPC 的 render 服务以支持无状态 sidecar 部署模式（#71356），同时 SoloSpec 投机解码的树状 drafting 架构已落地（#71391, #71382），实现了基于训练草案适配器的自投机解码。在硬件层面，AMD ROCm 生态持续发力，新增了 DeepSeek-V4.1 FP8 KV 缓存对 Sparse MLA 的支持（#67560）以及 HiSparse 的启用（#60358），同时修复了 NVIDIA SM107/Rubin 的构建问题（#71444），并开启了 Marlin→Humming 量化替换的追踪工作（#65560）。

The table shows model and hardware support details. **Ergo** is a 1.1T total model with 55B active MoE architecture supporting up to 1M context, paired with a DSpark draft model. NVIDIA's **Rubin (SM107)** has resolved build system issues for SM107-only configurations. AMD platforms include optimizations for **gfx950 / MI355X** targeting Qwen3.8-Flash-Next Quark-MF performance.

Additional hardware support covers **gfx942 / Muse Spark** with PTPC-FP8 optimization for the 816B model on MI300X, and **HiSparse on ROCm** for sparse attention patterns across AMD GPUs. Performance optimizations are being implemented, including an **EPLB pipeline hang fix** addressing startup hangs when pipeline stages contain no MoE layers.

The **DeepSeek-V4.1 FP8 KV Cache** optimization for ROCm enables FP8 KV cache support for sparse MLA mono kernels on gfx950 hardware. **ROCm indexer gather despecialization** reduces specialization overhead in MLA sparse kernels on gfx942/gfx950. **Batch invariance FP32 logprobs** ensures consistent FP32 accumulation in the sampler to meet on-policy RL zero-gap requirements. **SoloSpec tree drafting** implements multi-path speculative decoding using a TreeFlash tree head with longest-accepted-path selection.

Additional optimizations include **SoloSpec LiLiCorr correlator** for scoring inter-slot token transitions, **RoPE + KV-cache fusion** for standard RoPE models on ROCm Transformers backend, **Direct reload for online quantization** to eliminate layerwise reload overhead in online-quantized engines, and **Per-arch lm_head quantization** to allow independent quantization targets for verifier/drafter configurations in speculative decoding.

An active RFC outlines replacing SM80-era Marlin kernels with Humming, which would cover INT4/INT8/FP8/MXFP4/NVFP4/MXFP6 across Hopper and Blackwell architectures. Another initiative tracks full CUDA graph capture for multimodal ViT encoders in models like Qwen3-VL, Kimi K2.5, and GLM-V. The Q4 2026 roadmap organized by SIG covers quantization, RL, P/D disaggregation, and multi-modality work.

Looking at stability and regressions, there are three high severity issues: a GLM-5.3-Flash long-decode degeneration problem on B300 when using W4A16 quantization, a Nemotron-3.5-Lightquake NVFP4 regression showing approximately 16% decode slowdown on DGX Spark across recent versions, and a long-prefill decode starvation issue on 100k-token prefill with 2× GB10 TP=2. Medium severity problems include a Gemma4 w4a16 checkpoint load failure with hidden size mismatch and an FP8 NaN issue from per-call unit scales.

Additional medium severity bugs involve sparse MLA initialization failures on SM80 after removing Triton fallback, a BF16 precision deviation in ROCm FlexAttention, and a batch invariance FP32 accumulation issue in the sampler that creates train-inference gaps for on-policy RL. Several fixes were merged including the EPLB MoE-less stage hang, ROCm CI kernel recorder build, and CUDA kernel arch list declarations.

The Rust frontend is progressing rapidly with the new `vllm.Render` gRPC service and `GrpcLlm` sidecar mode enabling low-overhead, stateless deployments for gateway architectures. The Ergo model support adds a 55B-active MoE with DSpark draft adapter suitable for high-throughput text generation at extreme context lengths. SoloSpec self-speculative decoding is also being introduced. Direct weight reload optimization reduces quantization overhead, which matters for RL training loops with frequent adapter updates. The Marlin→Humming migration requires monitoring since it affects all quantization paths for INT4/INT8 GPTQ/AWQ models. There are also stability concerns to address.

Developers should avoid GLM-5.3-Flash with W4A16 quantization on B300 until the long-decode degeneration is resolved, and GB10/SM121 users need to pin to v0.28.x or use different quantization formats given the unfixed Nemotron-3.5-Lightning NVFP4 regression. A100 users with DeepSeek-V3.2/GLM-5.x face DSA sparse attention model initialization failures and should track fixes or migrate to H100/H200. For RL and fine-tuning, batch invariance fixes ensure on-policy RL trainers have zero train-inference mismatch, while LoRA for RL improvements are being tracked for upcoming releases. /FP8/MXFP4/NVFP4/MXFP6 across Hopper/Blackwell architectures.

The community is also addressing CUDA graph capture for multimodal vision encoders across Qwen3-VL, Kimi K2.5, and GLM-V models, with Q4 2026 roadmap priorities set for quantization, reinforcement learning, P/D disaggregation, and multi-modality work. Several high-severity issues are being tracked, including GLM-5.3-Flash long-decode degeneration on B300 hardware and other critical stability concerns.

Additional performance regressions have emerged across NVIDIA GB10/SM121 platforms, with approximately 16% decode slowdowns affecting DGX Spark configurations in recent versions. Decode starvation during long prefill sequences on 2× GB10 TP=2 setups and various checkpoint loading failures with Gemma4 w4a16 are also under active investigation. Medium-severity issues involve FP8 numerical precision problems from per-call unit scaling, sparse-MLA initialization failures on older architectures, and FlexAttention precision deviations that need resolution.

Several medium-severity problems remain open, including a batch invariance bug affecting FP32 accumulation that creates train-inference discrepancies for on-policy RL training. The community has already merged fixes addressing EPLB pipeline hangs, ROCm CI kernel recording, and CUDA kernel architecture declarations. Developers should be aware that the Rust frontend is progressing rapidly with new gRPC-based services enabling stateless deployment patterns.

The new `vllm.Render` service and `GrpcLlm` sidecar mode reduce overhead for gateway deployments. Ergo support adds a 55B-active MoE with DSpark draft adapter optimized for high-throughput scenarios at extreme context lengths. SoloSpec's self-speculative decoding capability eliminates the need for separate draft models, potentially offering better latency. Direct weight reload reduces quantization overhead critical for RL training loops, while the Marlin→Humming migration warrants monitoring due to its impact across all quantization paths.

Developers should avoid GLM-5.3-Flash with W4A16 quantization on B300 until the long-decode degeneration issue is resolved, and GB10/SM121 users should pin to v0.28.x given the unresolved Nemotron-3.5-Lightning NVFP4 regression. For A100 users with DeepSeek-V3.2 or GLM-5.x models, the DSA sparse attention initialization failures require tracking fixes or migrating to H100/H200. Batch invariance improvements are particularly important for on-policy RL trainers to ensure zero train-inference gap, and the LoRA for RL initiative should see improved stability for adapter hot-swapping during training in upcoming releases.
</think>


# vLLM 项目动态 — 2026-12-04

## 1. 今日要闻

vLLM 社区正在推进 Rust 前端的功能对齐工作，新增了基于 gRPC 的 render 服务以支持无状态 sidecar 部署模式（#71356），同时 SoloSpec 投机解码的树状 drafting 架构已落地（#71391, #71382），实现了基于训练草案适配器的自投机解码。在硬件层面，AMD ROCm 生态持续发力，新增了 DeepSeek-V4.1 FP8 KV 缓存对 Sparse MLA 的支持（#67560）以及 HiSparse 的启用（#60358），同时修复了 NVIDIA SM107/Rubin 的构建问题（#71444），并开启了 Marlin→Humming 量化替换的追踪工作（#65560）。

---

## 2. 版本发布与破坏性变更

| 项目 | 说明 | 链接 |
|------|-------------|------|
| 无新版本发布 | 过去 24 小时内无官方版本发布 | — |

---

## 3. 新增模型与硬件支持

| 模型 / 硬件 | 详情 | 链接 |
|-----------------|---------|------|
| **Ergo** (Amazon-FMR) | 总参 1.1T / 活跃 55B 的 MoE 模型，上下文最高 1M，配有 DSpark draft 模型 | [#71117](https://github.com/vllm-project/vllm/pull/71117) |
| **NVIDIA Rubin (SM107)** | 构建系统修复，使 SM107-only 构建可在 Rubin 架构上正常工作 | [#71444](https://github.com/vllm-project/vllm/pull/71444) |
| **AMD gfx950 / MI355X** | Qwen3.8-Flash-Next Quark-MXFP4 性能优化工作（持续追踪中） | [#59575](https://github.com/vllm-project/vllm/issues/59575) |
| **AMD gfx942 / Muse Spark** | Muse-Spark-Open-816B 在 MI300X 上的 PTPC-FP8 优化 | [#64018](https://github.com/vllm-project/vllm/issues/64018) |
| **ROCm HiSparse** | 在 AMD GPU 上启用稀疏注意力模式的功能支持 | [#60358](https://github.com/vllm-project/vllm/pull/60358) |

---

## 4. 性能与优化

### 已合并 / 审核中的 PR

| 优化项 | 影响范围 | 链接 |
|-------------|--------|------|
| **EPLB 流水线卡死修复** | 修复了流水线 stage 中不含 MoE 层时启动卡死的问题 | [#66013](https://github.com/vllm-project/vllm/pull/66013) |
| **DeepSeek-V4.1 FP8 KV Cache (ROCm)** | 在 gfx950 上为 Sparse MLA 单核开启 FP8 KV 缓存 | [#67560](https://github.com/vllm-project/vllm/pull/67560) |
| **ROCm indexer gather 去特化** | 通过减少特化开销优化 gfx942/gfx950 MLA 稀疏核 | [#71149](https://github.com/vllm-project/vllm/pull/71149) |
| **Batch invariance FP32 logprobs** | 确保 sampler 中 FP32 累加精确；满足 on-policy RL 零间隙要求的关键修复 | [#70920](https://github.com/vllm-project/vllm/pull/70920) |
| **SoloSpec 树状 drafting** | TreeFlash 树头支持多路径投机解码，以最长接受路径为选择依据 | [#71391](https://github.com/vllm-project/vllm/pull/71391) |
| **SoloSpec LiLiCorr 相关器** | 对槽间 token 转移进行打分以生成连贯的 draft 路径 | [#71382](https://github.com/vllm-project/vllm/pull/71382) |
| **RoPE + KV-cache 融合 (ROCm)** | 为 Transformers 后端的标准 RoPE 模型启用融合核 | [#71456](https://github.com/vllm-project/vllm/pull/71456) |
| **在线量化的直接重载** | 阶段一消除在线量化引擎的重载层开销 | [#71471](https://github.com/vllm-project/vllm/pull/71471) |
| **Per-arch lm_head 量化** | 允许为投机解码中的 verifier/drafter 单独设置量化目标 | [#69574](https://github.com/vllm-project/vllm/pull/69574) |

### 进行中的 RFC 与路线图

| 举措 | 范围 | 链接 |
|-----------|-------|------|
| **Marlin → Humming 迁移** | 以 Humming 全面替换 SM80 时代的 Marlin 内核，覆盖 Hopper/Blackwell 上的 INT4/INT8/FP8/MXFP4/NVFP4/MXFP6 | [#65560](https://github.com/vllm-project/vllm/issues/65560) |
| **ViT 完整 CUDA Graph** | 追踪多模态 ViT 编码器（Qwen3-VL、Kimi K2.5、GLM-V）的完整 CUDA Graph 捕获 | [#38175](https://github.com/vllm-project/vllm/issues/38175) |
| **2026 年 Q4 路线图** | SIG 组织编制的量化、RL、P/D 分解与多模态路线图 | [#61024](https://github.com/vllm-project/vllm/issues/61024) |

---

## 5. 稳定性与回归问题

### 高严重性

| 问题 | 描述 | 状态 | 链接 |
|-------|-------------|--------|------|
| **GLM-5.3-Flash 长解码退化** | W4A16 量化模型在 B300 上经累积推理解码后出现输出损坏 | 待解决，42 条评论 | [#56868](https://github.com/vllm-project/vllm/issues/56868) |
| **Nemotron-3.5-Lightning NVFP4 回归** | DGX Spark (GB10/SM121) 上 decode 速度下降约 16%，v0.29.0 和 v0.30.0 及 nightly 均受影响 | 待解决，13 条评论 | [#59770](https://github.com/vllm-project/vllm/issues/59770) |
| **长 prefill 解码饥饿** | 100k token 的 prefill 在 2× GB10 TP=2 配置下持续饿死并发短请求 | 待解决，13 条评论 | [#62574](https://github.com/vllm-project/vllm/issues/62574) |

### 中严重性

| 问题 | 描述 | 状态 | 链接 |
|-------|-------------|--------|------|
| **Gemma4 w4a16 checkpoint 加载失败** | 加载量化 checkpoint 时隐藏层维度不匹配（期望 3840，实际 256） | 待解决，8 条评论 | [#71394](https://github.com/vllm-project/vllm/issues/71394) |
| **per-call unit scales 导致 FP8 NaN** | `ChannelWiseTorchFP8ScaledMMLinearKernel` 传入新鲜的 `torch.ones(1)` scale，在 GB10 上引发 NaN | 待解决，修复 PR 待审 | [#61890](https://github.com/vllm-project/vllm/pull/61890) |
| **Sparse-MLA A100 初始化失败** | DeepSeek-V3.2/GLM-5.x DSA 模型移除 Triton fallback 后在 SM80 上硬性启动失败 | 待解决，7 条评论 | [#66960](https://github.com/vllm-project/vllm/issues/66960) |
| **ROCm FlexAttention BF16 偏差** | gfx950 上 paged FlexAttention 与 contiguous 路径存在 BF16 1 ULP 偏差 | 待解决，7 条评论 | [#66460](https://github.com/vllm-project/vllm/issues/66460) |

### 今日已修复

| 修复 | 描述 | 链接 |
|-----|-------------|------|
| **EPLB MoE-less stage 卡死** | 修复流水线 stage 不含 MoE 层时的启动卡死问题 | [#66013](https://github.com/vllm-project/vllm/pull/66013) |
| **ROCm CI kernel recorder 构建** | ROCm 10.1 SDK 与 AMD Docker 构建中 kernel recorder 的兼容性修复 | [#71664](https://github.com/vllm-project/vllm/pull/71664) |
| **CUDA kernel arch list 声明** | 清理可选 CUDA 内核的分编译器 arch 列表 | [#71625](https://github.com/vllm-project/vllm/pull/71625) |

---

## 6. 对应用开发者的影响

**部署与服务化：**
- **Rust 前端正在快速推进** — 全新的 `vllm.Render` gRPC 服务和 `GrpcLlm` sidecar 模式（#71356）支持无状态、低开销部署，非常适合网关架构。如果你将 vLLM 置于路由器后方，这将显著降低往返延迟。
- **Ergo 模型支持**（#71117）新增了一个 55B 活跃 MoE 并配备 DSpark draft 适配器，适用于超长上下文（1M tokens）的高吞吐文本生成场景。

**性能调优：**
- **SoloSpec 自投机解码**（#71379, #71391, #71382）允许单一模型通过轻量 LoRA 适配器为自己生成 draft，有望在延迟敏感型应用中省去独立 draft 模型的开销。
- **直接权重重载**（#71471）降低了量化重载开销——对 RL 训练循环中反复更新适配器的场景尤为重要。
- **关注 Marlin→Humming 迁移**（#65560）：如果你使用 INT4/INT8 GPTQ/AWQ 量化模型，这是一项影响所有量化路径的基础内核替换工程。

**稳定性关注：**
- **B300 硬件上避免使用 GLM-5.3-Flash + W4A16 量化**（#56868），直至长解码退化问题修复。
- **GB10/SM121 用户**：Nemotron-3.5-Lightning NVFP4 回归（#59770）仍未修复；建议暂时回退至 v0.28.x 或换用其他量化格式。
- **A100 + DeepSeek-V3.2/GLM-5.x 用户**：DSA 稀疏注意力模型当前无法初始化（#66960）——请追踪修复进度，或切换至 H100/H200。

**RL 与微调：**
- **Batch invariance 修复**（#70920）确保使用 vLLM 算子的 on-policy RL 训练器获得训练-推理零间隙——这对 reward model 对齐至关重要。
- **RL LoRA 改进**（#70525）正在追踪适配器生命周期中剩余的缺口；后续版本将改善训练期间适配器热切换的稳定性。

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. Let me translate it carefully, maintaining the structure, technical accuracy, and natural Chinese technical register.

Let me go through the document section by section:

1. Title and date
2. Today's Highlights
3. Releases & Breaking Changes
4. New Model & Hardware Support
5. Performance & Optimization
6. What This Means for Application Developers
7. Rules

I need to:
- Preserve all Markdown structure
- Keep technical terms, URLs, code references as-is
- Use natural Chinese technical register
- Keep tables with their formatting
- Preserve emoji

Let me translate carefully:
</think>


## SGLang 日报 — 2026-12-04

---

### 1. 今日要闻

SGLang 正在加速推进 1.0 稳定版发布，1.0 路线图追踪 Issue（[#50045](https://github.com/sgl-project/sglang/issues/50045)）已成为社区焦点。该版本将把静默的配置错误改为显式报错，并正式确立 1.x 兼容性策略。与此同时，项目持续扩展硬件生态：新增华为 Ascend 310P 实验性后端支持（[#54960](https://github.com/sgl-project/sglang/issues/54960)），并有 Intel XPU 接入 RFC（[#46520](https://github.com/sgl-project/sglang/issues/46520)）。内核层面，团队同时在 NVIDIA TP2 和 AMD MI35x TP4 上针对 MiniMax-M3.1 进行性能优化。

---

### 2. 版本发布与破坏性变更

过去 24 小时内无新版本发布。

**即将发布：** [SGLang 1.0 发布追踪](https://github.com/sgl-project/sglang/issues/50045) 是本次稳定版发布的核心锚点。主要目标包括：强化现有功能、将静默的配置不匹配改为显式报错（直接指出问题所在的具体配置项），以及为 1.x 系列制定正式的兼容性策略。使用 0.5.x 版本的开发者请密切关注此 Issue 以获取升级注意事项。

---

### 3. 新模型与硬件支持

| 类别 | 项目 | PR/Issue | 说明 |
|---|---|---|---|
| **文生图** | `inclusionAI/Ming-Image-0.2-Design-Layer` | [#54998](https://github.com/sgl-project/sglang/pull/54998) | 在 0.1 版本基础上新增角色绑定与边界框引导的 RGBA 图层分解功能 |
| **Embedding** | `perplexity-ai/pplx-embed-v1-0.6b`（PPLXQwen3Model 架构） | [#19526](https://github.com/sgl-project/sglang/pull/19526) | 需配合 `--trust-remote-code` 使用 |
| **后端** | 华为 Ascend 310P3（Atlas 300I Duo）实验性支持 | [#54960](https://github.com/sgl-project/sglang/issues/54960) | 新的实验性 NPU 后端，作用域与 sglang-omni#4876 保持一致 |
| **量化** | ROCm（HIP）上的 GGUF 支持 | [#54526](https://github.com/sgl-project/sglang/pull/54526) | 在 AMD GPU 上启用 dense 和 MoE GGUF 推理；包含 MI300 的 CI 测试覆盖 |
| **路线图** | T-Head SAIL（镇武 810 / 810E / M890P） | [#37519](https://github.com/sgl-project/sglang/issues/37519) | 阿里巴巴 PPU 架构纳入主线代码库的推进路线图 |
| **路线图** | Intel XPU（含 LES + SSD tier 用于 iGPU MoE 卸载） | [#46520](https://github.com/sgl-project/sglang/issues/46520) | RFC 以 paged-experts（[#42557](https://github.com/sgl-project/sglang/pull/42557)）的接口层为基础，为 XPU 接入预留扩展位 |

**CI / 基础设施注意事项：** 自 2026-11-22 起[夜间 Docker 镜像持续发布失败](https://github.com/sgl-project/sglang/issues/53341)，原因是自托管 Runner `moirai-a10-runner-0` 和 `labubu` 处于离线状态。所有依赖这些 Runner 的构建任务（Docker 构建、内核相关）均处于排队等待状态，需等待 Runner 恢复后方可继续。

---

### 4. 性能与优化

| 优化方向 | 描述 | 相关链接 |
|---|---|---|
| **DFlash2 候选选取** | 在 SM100 上对草稿候选选取进行融合实现（从 lm_head 取 top-K、跨 rank 合并、K×K lattice 选取），在支持的硬件上默认启用 | [#50621](https://github.com/sgl-project/sglang/pull/50621) |
| **MiniMax-M3.1 TP2** | Token 分片的残差连接优化，适用于大规模 TP2 场景：避免每层对完整序列做 all-reduce 后再逐行 RMSNorm | [#51602](https://github.com/sgl-project/sglang/pull/51602) |
| **MiniMax-M3.1 TP2** | 上下文并行的 MSA-v1 解码索引在两个 attention rank 间切分 | [#51597](https://github.com/sgl-project/sglang/pull/51597) |
| **MiniMax-M3.1 TP2** | Eager verify 接受路径在 TP2 组内分片；保持 verify logits 为 vocab 分片以消除全词表 all-gather | [#51604](https://github.com/sgl-project/sglang/pull/51604) |
| **GLM-5.3-Flash on Hopper** | SM90 性能优化追踪 | [#45373](https://github.com/sgl-project/sglang/issues/45373) |
| **AMD MI35x FP8 GEMM** | 将 MiniMax-M3.1 TP4 shape 纳入 gfx950 small-M FP8 GEMM（Hyperloom） | [#54983](https://github.com/sgl-project/sglang/pull/54983) |
| **GLM-5.3 EAGLE on AMD** | 在 gfx950 ROCm 上支持 EAGLE 草稿树（topk > 1） | [#54755](https://github.com/sgl-project/sglang/pull/54755) |
| **Muse-Spark trtllm_mha** | 在 H200（TP8/EP8、FP8 KV、DFLASH）上比默认 fa3 约快 12% | [#51865](https://github.com/sgl-project/sglang/issues/51865)（已关闭） |
| **GPU weight delta decode** | 通过 SGLang Hooks 暴露 Miles GPU-delta 更新机制，支持原地权重更新 | [#42210](https://github.com/sgl-project/sglang/pull/42210) |
| **NVFP4 Beam on SM120** | 在 RTX PRO 6000 Blackwell（SM120）上支持 NVFP4 Beam（此前因 trtllm-gen SM100 限制被阻断） | [#52910](https://github.com/sgl-project/sglang/pull/52910) |

---

### 5. 稳定性与回归问题

**🔴 高优先级 — 尚未有修复 PR 的活跃 bug：**

1. **[EAGLE/EAGLE3 在 OPT 模型上崩溃](https://github.com/sgl-project/sglang/issues/54854)**（`'OPTModel' object has no attribute 'embed_tokens'`）— OPT 模型运行时投机解码失败，暂无修复 PR。

2. **[flashmla 后端在非 MLA 模型上崩溃](https://github.com/sgl-project/sglang/issues/54851)**（`'ModelConfig' object has no attribute 'kv_lora_rank'`）— 在非 MLA 模型上使用 `--attention-backend flashmla` 会触发崩溃，暂无修复 PR。

3. **[设备内存泄漏（混合 Mamba/GDN）](https://github.com/sgl-project/sglang/issues/54161)** — 除 KV/Mamba 池外的 GPU 显存持续增长（v0.5.23），仅重启进程可回收，暂无最小复现用例。

**🟡 中优先级 — CI / 测试回归：**

4. **[test_tree_attention.py 在 main 分支失败](https://github.com/sgl-project/sglang/issues/55026)** — `FlashAttentionBackend` 缺少 `device_capability` 属性（`test_fa4_verify_fallback`，stage `base-b`，1-gpu-large），由 #37952 引入。

5. **[CUDA coredump 追踪](https://github.com/sgl-project/sglang/issues/26340)** — CI 已记录 411 起 coredump 事件，暂无新增系统性问题的迹象。

6. **[AMD 确定性推理启动失败](https://github.com/sgl-project/sglang/issues/48968)** — `--enable-deterministic-inference` 在 gfx1151（Strix Halo）上需要约 99 KB LDS，超过 64 KB 上限，影响 batch 不变 matmul 路径。

**CI 基础设施：**

- [Flaky tests / CI 基础设施故障](https://github.com/sgl-project/sglang/issues/42752) — 325 条评论，通过 `/sglang-pr-babysit` Claude Code 工作流持续监控，是对 #17050 的补充。
- [CI 测试失败追踪](https://github.com/sgl-project/sglang/issues/17050) — 截至 2026-12-03 20:52 UTC，报告了 5 个失败用例、8 个 flaky 用例和 928 个近期修复的用例。
- [AMD CI 失败追踪](https://github.com/sgl-project/sglang/issues/45847) — `test_fp8_moe_triton_runner_with_aiter` 在 AMD 上持续失败。

---

### 6. 对应用开发者的影响

**升级到 1.0 的路径：** 如果你当前使用 0.5.x，请密切关注 [#50045](https://github.com/sgl-project/sglang/issues/50045) 中的升级注意事项。1.0 版本明确为强化稳定版——它会将静默的配置错误改为硬报错，因此一些此前"碰巧能用"的配置在 1.0 下可能会显式抛出异常。

**新的服务目标：** 华为 Ascend 310P 实验性后端（[#54960](https://github.com/sgl-project/sglang/issues/54960)）和 ROCm GGUF 支持（[#54526](https://github.com/sgl-project/sglang/pull/54526)）将 SGLang 拓展到了非 NVIDIA 基础设施领域，适用于 AMD ROCm 和华为昇腾部署场景。

**正在推进的性能提升：** 如果你正在运行 MiniMax-M3.1，多个 PR（#51602、#51604、#51597）正针对 TP2 解码效率进行优化。这些尚未合入，建议先记录当前吞吐量，待合并后重新 benchmark。

**通过 gRPC 访问 KV cache：** PR [#54472](https://github.com/sgl-project/sglang/pull/54472) 新增了 gRPC 流式 KV cache 事件推送，无需额外部署独立的 ZMQ/msgpack 传输层即可为 KV 感知路由器和索引器提供数据，简化了多服务架构。

**临时规避方案：** 使用 `--attention-backend flashmla` 时，请避免在非 MLA 模型上使用，直至 [#54851](https://github.com/sgl-project/sglang/issues/54851) 修复。在 OPT 模型上使用 EAGLE 投机解码时，请暂时停用，直至 [#54854](https://github.com/sgl-project/sglang/issues/54854) 解决。

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

<think>The user wants me to translate the entire English technical digest into Simplified Chinese. Let me translate it carefully, following all the rules:

1. Output ONLY the translation, no preamble or fences
2. Preserve the exact Markdown structure
3. Keep URLs, code, numbers, dates, issue references verbatim
4. Keep project names, slugs, usernames, version tags, file paths as-is
5. Use natural technical Chinese register

Let me go through section by section.
</think>


# llama.cpp 技术简报 — 2026-12-04

## 1. 今日要闻

llama.cpp 项目今日在 Vulkan 和 Metal 后端均有重大优化进展。Vulkan 已为 Intel Xe 闪存注意力内核添加了量化 KV 缓存支持。Qwen4 模型支持已随最新构建版本上线，同时修复了服务器组件中一个关键的 CORS 回归问题。DeepSeek4 MoE 架构的内存占用优化持续推进，OpenVINO 后端也已更新至 2026.5 版本。

---

## 2. 发布与破坏性变更

| Commit | 变更内容 | 说明 |
|--------|---------|------|
| [b12969](https://github.com/ggml-org/llama.cpp/commit/b12969) | **Qwen4 模型支持** | 与 HuggingFace 贡献者合作完成 |
| [b12963](https://github.com/ggml-org/llama.cpp/commit/b12963) | **服务器 CORS 修复** | 修复了浏览器拒绝接受 `--cors-origins` 包含多个值时报错的问题；此前 `Access-Control-Allow-Origin` 头部发送的是逗号分隔的列表 |
| [b12948](https://github.com/ggml-org/llama.cpp/commit/b12948) | **OpenVINO 更新至 OV 2026.5** | 包含 CI 修复、模型支持扩展及 mtmd 支持；translate recurrent cache replay graphs |

*今日无 API 破坏性变更报告。*

---

## 3. 新模型与硬件支持

### 新增模型
- **Qwen4** — 完整支持已在 b12969 中添加 ([#33626](https://github.com/ggml-org/llama.cpp/issues/33626))
- **Granite Docling V2 2B** — 通过 mtmd 实现 GGUF 转换和多模态推理，见 [#33607](https://github.com/ggml-org/llama.cpp/pull/33607)
- **Spark2.5 DSpark drafts** — 在 [#31372](https://github.com/ggml-org/llama.cpp/pull/31372) 中提供转换和推理支持

### 后端与硬件更新

| 后端 | 更新内容 | PR/Commit |
|------|---------|-----------|
| **Vulkan** | Intel Xe 闪存注意力内核支持量化 KV 缓存 | [#33636](https://github.com/ggml-org/llama.cpp/pull/33636) |
| **Vulkan** | Flash Attention 中 KV rows 支持（Xe、RDNA4） | [b12946](https://github.com/ggml-org/llama.cpp/commit/b12946) |
| **Metal** | bf16 K/V 支持，FA kv_rows 部分块修复 | [#33608](https://github.com/ggml-org/llama.cpp/pull/33608) |
| **Metal** | IM2COL_3D 内核新增 | [#30400](https://github.com/ggml-org/llama.cpp/pull/30400) |
| **Metal** | AMD 着色器编译器 CONCAT 和 TIMESTEP_EMBEDDING 变通方案 | [#33629](https://github.com/ggml-org/llama.cpp/pull/33629) |
| **Hexagon** | conv2d_dw 5x5 性能优化，采用 DMA 双缓冲 | [b12966](https://github.com/ggml-org/llama.cpp/commit/b12966) |
| **CUDA** | 新增内部算子 | [b12957](https://github.com/ggml-org/llama.cpp/commit/b12957) |
| **SYCL** | ESIMD DMMV 优化，用于重排序的 IQ3_S 单列解码 | [#33154](https://github.com/ggml-org/llama.cpp/pull/33154) |
| **OpenCL** | 后端拆分为多文件（进行中） | [#29354](https://github.com/ggml-org/llama.cpp/pull/29354) |

---

## 4. 性能与优化

### 内存优化
- **DeepSeek4** — 通过 [#33495](https://github.com/ggml-org/llama.cpp/commit/b12952) 减少索引候选掩码内存占用（由 Claude Opus 5.5 协助）
- **Laguna/AfMoE** — 将 `inp_out_ids` 裁剪移至末层 `attn_o_proj` 之前，以降低内存带宽需求（[b12962](https://github.com/ggml-org/llama.cpp/commit/b12962))
- **MoE 缓存** — PR [#33473](https://github.com/ggml-org/llama.cpp/pull/33473) 探索在 prefill 阶段复用大块临时内存作为 decode 阶段 MoE 缓存（`-ub 8192` 时约节省 3.8 GB，对应 Qwen3.8）

### 内核与计算优化

| 优化项 | 影响范围 | 详情 |
|--------|---------|------|
| **Vulkan xe_fa** | 量化 KV 现已使用优化路径 | 此前回退到标量路径；影响 `-ctk q8_0 -ctv q8_0` 配置 |
| **Metal kv_rows** | 修复部分块处理逻辑 | 填充缓冲区之前在复制缓存列而非聚合行 |
| **CUDA RDNA3** | 减少寄存器溢出 | J=32 时 MMQ 内核现使用 `#pragma unroll 1`（[#31751](https://github.com/ggml-org/llama.cpp/pull/31751)） |
| **CUDA FlashAttn** | K/V 暂存遍数减半 | D256 双列 RDNA 分块：`nbatch_K` 由 64 增至 128（[#31761](https://github.com/ggml-org/llama.cpp/pull/31761)） |
| **Hexagon 5x5 卷积** | DMA 双缓冲 | 支持 f16/f32 混合类型及通用 dma_pipeline |

### GGML 内部算子
- 无函数体的自定义算子（`fun == NULL`）现被视为内部算子；通过 userdata 字符串标识，由各后端分发调度（[b12950](https://github.com/ggml-org/llama.cpp/commit/b12950)）

---

## 5. 稳定性与回归问题

### 严重 / 高优先级

| 问题 | 后端 | 状态 | 变通方案 / 修复情况 |
|------|------|------|-------------------|
| [Flash Attention PP 阶段 O(N²) 退化 + 设备丢失](https://github.com/ggml-org/llama.cpp/issues/27638) | Vulkan/ANV | **待处理** | 无变通方案；影响 Intel Arc B580 + Mesa 26.1.2 |
| [Metal 开启 `--spec-type draft-dflash2` 后提示处理速度降低约 3%](https://github.com/ggml-org/llama.cpp/issues/33399) | Metal | **待处理** | b12845 以来回归；不使用 draft 时不受影响 |
| [SYCL 在 Xe3 (Panther Lake) 解码时挂起](https://github.com/ggml-org/llama.cpp/issues/31547) | SYCL | **待处理** | 设置 `GGML_SYCL_USE_ASYNC_MEM_OP=0` |
| [Windows 上 ggml-hrx 清理时死锁](https://github.com/ggml-org/llama.cpp/issues/33580) | CPU/All | **待处理**（2 条评论） | 影响 Windows 上所有二进制程序 |

### 中等优先级

| 问题 | 后端 | 状态 | 备注 |
|------|------|------|------|
| [Qwen4/DeepSeek4 启用 embeddings → abort](https://github.com/ggml-org/llama.cpp/issues/32036) | CPU/Metal | **待处理** | `n_embd_out = hc_mult * n_embd` 不匹配 |
| [Qwen3、Olmo2 等 attention_bias=true 检查点加载失败](https://github.com/ggml-org/llama.cpp/issues/33594) | CPU | **待处理**（今日） | 转换过程中未创建 `attn_output.bias` |
| [Vulkan 64B 对齐断言错误，Inkling-2-Mini DSpark](https://github.com/ggml-org/llama.cpp/issues/33228) | Vulkan | **待处理** | 需配合 drafter 使用 `-ngld 99` |
| [DeepSeek-V2/V3 转换忽略 topk_method、rope_interleave](https://github.com/ggml-org/llama.cpp/issues/33501) | CPU | **待处理**（今日） | Sigmoid 门控和 YaRN 缩放问题 |

### 今日已修复 / 已关闭
- [离线构建失败，需访问 HuggingFace](https://github.com/ggml-org/llama.cpp/issues/23156) — **已关闭**
- [OpenCL q8_0 KV 缓存状态恢复](https://github.com/ggml-org/llama.cpp/issues/29798) — **已关闭**（已过期）
- [AMX Clef GET_ROWS 缓冲区 abort](https://github.com/ggml-org/llama.cpp/issues/33304) — **已关闭**
- [RPC alloc_size 缓存条目过期](https://github.com/ggml-org/llama.cpp/pull/33611) — **已关闭**（修复已合并）

---

## 6. 对应用开发者的影响

### 立即行动项
1. **CORS 服务器修复** — 若使用 `llama-server` 配置了多个 `--cors-origins`，请升级至 b12963+ 版本，否则浏览器将拒绝请求。
2. **Intel Vulkan 用户** — 量化 KV 缓存现已使用优化的 Xe 闪存注意力内核；使用 `-ctk q8_0 -ctv q8_0` 配置时预期可获得更高吞吐量。
3. **Metal bf16 用户** — kv_rows 部分块修复解决了长上下文场景下的正确性问题。

### 功能机会
- **多模态扩展** — Granite Docling V2 2B 支持现已可用，可通过 mtmd 实现文档切片工作流。
- **推测解码** — Spark2.5 DSpark drafts 提供了新的 draft 模型选项；Metal 用户应关注 draft-dflash2 的性能回归情况。
- **OpenVINO 升级** — OV 2026.5 为集成显卡推理带来了改进。

### 值得关注的事项
- **Xe3 上的 SYCL** — 在挂起问题解决前，请设置 `GGML_SYCL_USE_ASYNC_MEM_OP=0`。
- **AMD RDNA3/4 用户** — CUDA Flash Attention 暂存优化（[#31761](https://github.com/ggml-org/llama.cpp/pull/31761)）可能为 ROCm 类似优化提供参考。
- **Qwen4 生产使用** — 请验证 embeddings 启用模式；参见 [#32036](https://github.com/ggml-org/llama.cpp/issues/32036)。

---

*本简报基于 [ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp) GitHub 数据生成 — 2026-12-04*

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

<think>The user wants me to translate the entire technical digest from English to Simplified Chinese. I need to:

1. Translate all the text while preserving the Markdown structure
2. Keep URLs, issue numbers, version tags, and technical identifiers as-is
3. Use natural technical Chinese register
4. Output ONLY the translation, no preamble or explanation
5. No markdown fences around the output

Let me translate section by section carefully:

Title: "Ollama Digest — 2026-12-04"
→ "Ollama 要闻 — 2026-12-04"

Section 1: Today's Highlights
→ 第一部分：今日要闻

Key terms to consider:
- "Ollama" stays as-is
- "PR" and "Issue" references stay as-is
- Version numbers stay as-is
- GPU terminology: VRAM stays, but I should use proper Chinese GPU terminology
- "release" → 发布
- "breaking changes" → 破坏性变更
- "performance" → 性能
- "stability" → 稳定性
- "regression" → 回归
- "bug" → 缺陷/问题
- "PR" can stay or be translated as PR depending on context
- "issue" → issue/问题

Let me translate each section:

"**Today's Highlights**"
→ "**今日要闻**"

"Ollama development remains highly active with no new releases in the past 24 hours, but 46 PRs and 21 issues were updated. The most significant work centers on GPU memory management: a new PR scales `llama-server`'s free-memory target for small VRAM cards (fixing a 1.6× slowdown on 4 GB GPUs), while CUDA support for the RTX Pro 6000 "Blackwell" architecture (sm120) landed. Several critical stability bugs affecting DGX Spark systems and Apple Silicon MLX runners remain open."
→ "过去24小时内虽无新版本发布，但仍有46个PR和21个issue得到更新，开发活跃度依然高企。

工作重心落在GPU显存管理上：新PR针对小显存显卡调整了`llama-server`的空闲内存目标（修复了4 GB显卡上1.6倍的性能下降），同时RTX Pro 6000"Blackwell"架构(sm120)的CUDA支持也已并入主线。DGX Spark系统和Apple Silicon MLX运行器的多个严重稳定性缺陷仍在处理中。"

"**2. Releases & Breaking Changes**"
→ "**2. 发布与破坏性变更**"

"No releases published in the last 24 hours."
→ "过去24小时内无版本发布。"

"**Migration notes / known config changes:**"
→ "**迁移说明 / 已知配置变更：**"

"Boolean environment variable parsing now falls back to defaults on invalid values (`yes`, `on`, `enabled` etc.) instead of silently defaulting to `true` — PR [#14563](https://github.com/ollama/ollama/pull/14563) (backported)."
→ "布尔型环境变量解析现对无效值（`yes`、`on`、`enabled`等）回退至默认值，而非静默默认为`true`——PR [#14563](https://github.com/ollama/ollama/pull/14563)（已反向移植）。"

"The `/api/show` endpoint now exposes a `licenses` array; the legacy `license` field is deprecated — PR [#20125](https://github.com/ollama/ollama/pull/20125)."
→ "`/api/show`端点现返回`licenses`数组；旧版`license`字段已弃用——PR [#20125](https://github.com/ollama/ollama/pull/20125)。"

"**3. New Model & Hardware Support**"
→ "**3. 新模型与硬件支持**"

Table translation needed. Let me translate each row carefully:

"RTX Pro 6000 Blackwell" stays as-is (product name)

"CUDA Windows-on-ARM64 preset updated with `sm120` compute; confirmed working locally"
→ "CUDA Windows-on-ARM64预设已更新sm120计算支持；本地验证可用"

"molmo3" stays as-is (model name)

"Server-side grounding support landed; MLX backend support also merged"
→ "服务端 grounding 支持已并入；MLX后端支持亦已合并"

"Intel IGPU (Vulkan default OOB)" → "Intel核显（Vulkan开箱即用默认）"

"Vulkan made the default for Intel IGPU when: Ultra Series 1+ (MTL+), driver ≥ 32.0.101.9150 (Win) or ≥ 26.3 (Linux Mesa), DGPU absent"
→ "以下条件下Vulkan现为Intel核显的默认选项：Ultra Series 1+ (MTL+)、驱动版本Win≥32.0.101.9150或Linux Mesa≥26.3、无独立显卡"

"**4. Performance & Optimization**"
→ "**4. 性能与优化**"

"**Memory management — small GPUs** *(High impact, fix in progress)*"
→ "**显存管理——小显存显卡** *（影响重大，修复进行中）*"

"The `--fit` heuristic in `llama.cpp` reserves a fixed 1024 MiB free, consuming 25% of a 4 GiB card even when models fully fit VRAM. A new PR scales this target proportionally to available VRAM. Benchmarks show `qwen2.5-coder:7b-instruct-q3_K_M` at ctx 4096 improves from **8.5 tok/s** (22/29 GPU layers) to **13.1 tok/s** (all 29 layers)."
→ "`llama.cpp`中的`--fit`启发式算法预留固定的1024 MiB空闲显存，即便模型完全能装入VRAM也会占用4 GiB显卡的25%。新PR按可用显存比例缩放该目标。基准测试显示`qwen2.5-coder:7b-instruct-q3_K_M`在ctx 4096下从**8.5 tok/s**（22/29 GPU层）提升至**13.1 tok/s**（全部29层）。"

"→ PR [#20116](https://github.com/ollama/ollama/pull/20116) fixes [#20114](https://github.com/ollama/ollama/issues/20114)"
→ "→ PR [#20116](https://github.com/ollama/ollama/pull/20116) 修复 [#20114](https://github.com/ollama/ollama/issues/20114)"

"**MLX runner — inactive conversation cache persistence**"
→ "**MLX runner——非活跃对话缓存持久化**"

"Conversation checkpoints are now saved asynchronously and restored after memory reclamation or runner restart, with bounded staging and graceful shutdown draining."
→ "对话检查点现以异步方式保存，在内存回收或runner重启后恢复，暂存区有上限，关机时优雅排空。"

"→ PR [#19745](https://github.com/ollama/ollama/pull/19745)"
→ "→ PR [#19745](https://github.com/ollama/ollama/pull/19745)"

"**Inkling 2 Mini — Metal speed-up**"
→ "**Inkling 2 Mini——Metal加速**"

"Generation folds small convolutions into attention output, expert sum, and K/V inputs; router top-k runs in a single launch; expert decode is tuned per GPU; top-k sampling uses a 4-bit scoring pass plus exact product for leading candidates."
→ "生成阶段将小卷积融合进attention输出、专家求和及K/V输入；router top-k单次kernel启动完成；专家解码按GPU逐个调优；top-k采样采用4位评分遍加精确乘积处理候选者。"

"→ PR [#20127](https://github.com/ollama/ollama/pull/20127)"
→ "→ PR [#20127](https://github.com/ollama/ollama/pull/20127)"

"**MLX runner — prefix-cache eviction bug** *(regression)*"
→ "**MLX runner——前缀缓存驱逐缺陷** *（回归）*"

"On M5 Ultra (256 GB), `qwen3.8-flash-next:125b-mlx` leaks ~0.6 GiB per distinct prompt due to prefix-cache snapshots being paged out but never evicted."
→ "在M5 Ultra（256 GB）上，`qwen3.8-flash-next:125b-mlx`因前缀缓存快照被换出但从未驱逐，每个不同提示词泄漏约0.6 GiB。"

"→ Issue [#19891](https://github.com/ollama/ollama/issues/19891)"
→ "→ Issue [#19891](https://github.com/ollama/ollama/issues/19891)"

"**5. Stability & Regressions**"
→ "**5. 稳定性与回归**"

Table headers:
- Severity → 严重程度
- Issue → 问题
- Details → 详情
- Link → 链接

Severity levels:
- 🔴 Critical → 🔴 严重
- 🟠 High → 🟠 高
- 🟡 Medium → 🟡 中

"**DGX Spark OOM / system freeze**"
→ "**DGX Spark OOM / 系统冻结**"

"`inkling-2-mini` on DGX Spark (GB10) renders the machine unresponsive, requiring hard reboot. Upgrade 0.34.4 → 0.40.18 also destabilizes multiple models."
→ "DGX Spark (GB10) 上运行 `inkling-2-mini` 导致机器无响应，需强制重启。0.34.4→0.40.18的升级也让多个模型稳定性下降。"

"**qwen3.8:27b-mtp_q8 VRAM regression**"
→ "**qwen3.8:27b-mtp_q8 VRAM回归**"

"v0.40.2 uses **127 GB VRAM** vs 51 GB before the upgrade (Windows 11); fixed by reverting to prior version."
→ "v0.40.2占用**127 GB VRAM**，而升级前仅需51 GB（Windows 11）；降级至旧版本后问题解决。"

"**embeddinggemma load failure**"
→ "**embeddinggemma加载失败**"

"0.40.19 returns HTTP 500: wrong tensor count (expected 316, got 314)."
→ "0.40.19返回HTTP 500：张量数量不符（预期316，实际314）。"

"**MLX runner subprocess leak**"
→ "**MLX runner子进程泄漏**"

"Scheduler-replaced MLX runners never exit; orphaned processes hold 99–145 GB until macOS kills them (0.40.19)."
→ "调度器替换的MLX runner永不退出；孤儿进程持有99–145 GB内存直到macOS将其终止（0.40.19）。"

"**CUDA multi-GPU filter regression**"
→ "**CUDA多GPU过滤器回归**"

"With `CUDA_VISIBLE_DEVICES` set on RTX 4090 + RTX 5090 host, the 5090 is discovered then dropped as "didn't fully initialize", forcing CPU-only inference (0.40.18)."
→ "在RTX 4090 + RTX 5090主机上设置`CUDA_VISIBLE_DEVICES`后，5090被识别后随即以"未完全初始化"丢弃，强制降级至CPU推理（0.40.18）。"

"**macOS update not working**"
→ "**macOS更新功能失效**"

""Restart to update" fails to trigger the update cycle (last week)."
→ ""重启以更新"未能触发更新流程（上一次失败为上周）。"

"**Windows /api/chat 500 on long prompts**"
→ "**Windows /api/chat 长提示词返回500**"

"~19 s after request start on prompts ≥70 k characters, WSARecv reset; immediate resend succeeds."
→ "请求发出约19秒后（提示词≥70 k字符时）WSARecv重置；立即重发可成功。"

"**`ollama ps` size misreporting**"
→ "**`ollama ps`大小误报**"

"On Windows + RTX 5070 Ti, model sizes and VRAM percentages are underreported even when models spill to CPU."
→ "Windows + RTX 5070 Ti环境下，即便模型已溢出至CPU，模型大小和VRAM百分比仍被低估。"

"**gemma4 image OCR fails on Windows**"
→ "**gemma4 Windows图像OCR失败**"

"JPEG attachments not recognized in multimodal requests."
→ "多模态请求中的JPEG附件无法被识别。"

"**6. What This Means for Application Developers**"
→ "**6. 对应用开发者的启示**"

"1. **Small-VRAM GPU users (≤4 GB):** A fix is pending that should eliminate the 1.6× generation slowdown caused by unnecessary CPU offloading. Monitor [#20116](https://github.com/ollama/ollama/pull/20116) for the backport."
→ "1. **小显存显卡用户（≤4 GB）：** 修复方案正在推进，有望消除因不必要的CPU卸载导致的1.6倍生成速度下降。请关注 [#20116](https://github.com/ollama/ollama/pull/20116) 的反向移植进度。"

"2. **DGX Spark / GB10 owners:** Current Ollama versions (0.40.x) are unstable on this hardware for MoE models like `inkling-2-mini`. If stability is critical, stay on 0.34.4 until the regression is identified."
→ "2. **DGX Spark / GB10 用户：** 当前Ollama版本（0.40.x）在该硬件上运行MoE模型（如`inkling-2-mini`）时不稳定。如对稳定性有严格要求，建议暂留0.34.4直至回归原因查明。"

"3. **Apple Silicon (MLX) users:** If you are running long conversation chains with `qwen3.8-flash-next` or similar, expect unbounded memory growth. Until [#19891](https://github.com/ollama/ollama/issues/19891) is resolved, periodically restart the Ollama process."
→ "3. **Apple Silicon（MLX）用户：** 若使用`qwen3.8-flash-next`等模型运行长对话链，内存将持续增长无上限。在[#19891](https://github.com/ollama/ollama/issues/19891)修复前，建议定期重启Ollama进程。"

"4. **Intel IGPU on Linux/Windows:** If you have an Ultra Series 1+ iGPU, Vulkan is now the default OOB backend — verify workloads perform as expected and file regressions against [#19568](https://github.com/ollama/ollama/pull/19568) if needed."
→ "4. **Linux / Windows上的Intel核显：** 若使用Ultra Series 1+核显，Vulkan现为开箱即用的默认后端——请验证工作负载性能符合预期，如遇回归请向[#19568](https://github.com/ollama/ollama/pull/19568)反馈。"

"5. **Avoid `embeddinggemma:latest` on 0.40.19** — use 0.40.13 or earlier until the tensor-count mismatch is fixed ([#20129](https://github.com/ollama/ollama/issues/20129))."
→ "5. **0.40.19版本请勿使用`embeddinggemma:latest`**——请使用0.40.13或更早版本，直至张量数量不匹配问题修复（[#20129](https://github.com/ollama/ollama/issues/20129)）。"

"6. **Long-prompt Windows API users:** The ~19 s timeout on prompts >70 k tokens causes intermittent 500s; implement client-side retry logic as a workaround for now ([#19696](https://github.com/ollama/ollama/issues/19696))."
→ "6. **Windows长提示词API用户：** 提示词>70 k tokens时的约19秒超时导致间歇性500错误；建议目前先在客户端实现重试逻辑作为临时方案（[#19696](https://github.com/ollama/ollama/issues/19696)）。"

Now let me compile the full translation ensuring proper formatting throughout.
</think>


# Ollama 要闻 — 2026-12-04

## 1. 今日要闻

过去24小时内虽无新版本发布，但仍有46个PR和21个issue得到更新，开发活跃度依然高企。工作重心落在GPU显存管理上：新PR针对小显存显卡调整了`llama-server`的空闲内存目标（修复了4 GB显卡上1.6倍的性能下降），同时RTX Pro 6000"Blackwell"架构(sm120)的CUDA支持也已并入主线。DGX Spark系统和Apple Silicon MLX运行器的多个严重稳定性缺陷仍在处理中。

## 2. 发布与破坏性变更

过去24小时内无版本发布。

**迁移说明 / 已知配置变更：**
- 布尔型环境变量解析现对无效值（`yes`、`on`、`enabled`等）回退至默认值，而非静默默认为`true`——PR [#14563](https://github.com/ollama/ollama/pull/14563)（已反向移植）。
- `/api/show`端点现返回`licenses`数组；旧版`license`字段已弃用——PR [#20125](https://github.com/ollama/ollama/pull/20125)。

---

## 3. 新模型与硬件支持

| 项目 | 详情 | PR / Issue |
|------|---------|------------|
| **RTX Pro 6000 Blackwell** | CUDA Windows-on-ARM64预设已更新sm120计算支持；本地验证可用 | [#20138](https://github.com/ollama/ollama/pull/20138) |
| **molmo3** | 服务端 grounding 支持已并入；MLX后端支持亦已合并 | [#20131](https://github.com/ollama/ollama/pull/20131), [#20126](https://github.com/ollama/ollama/pull/20126) |
| **Intel核显（Vulkan开箱即用默认）** | 以下条件下Vulkan现为Intel核显的默认选项：Ultra Series 1+ (MTL+)、驱动版本Win≥32.0.101.9150或Linux Mesa≥26.3、无独立显卡 | [#19568](https://github.com/ollama/ollama/pull/19568) |

---

## 4. 性能与优化

**显存管理——小显存显卡** *（影响重大，修复进行中）*
`llama.cpp`中的`--fit`启发式算法预留固定的1024 MiB空闲显存，即便模型完全能装入VRAM也会占用4 GiB显卡的25%。新PR按可用显存比例缩放该目标。基准测试显示`qwen2.5-coder:7b-instruct-q3_K_M`在ctx 4096下从**8.5 tok/s**（22/29 GPU层）提升至**13.1 tok/s**（全部29层）。
→ PR [#20116](https://github.com/ollama/ollama/pull/20116) 修复 [#20114](https://github.com/ollama/ollama/issues/20114)

**MLX runner——非活跃对话缓存持久化**
对话检查点现以异步方式保存，在内存回收或runner重启后恢复，暂存区有上限，关机时优雅排空。
→ PR [#19745](https://github.com/ollama/ollama/pull/19745)

**Inkling 2 Mini——Metal加速**
生成阶段将小卷积融合进attention输出、专家求和及K/V输入；router top-k单次kernel启动完成；专家解码按GPU逐个调优；top-k采样采用4位评分遍加精确乘积处理候选者。
→ PR [#20127](https://github.com/ollama/ollama/pull/20127)

**MLX runner——前缀缓存驱逐缺陷** *（回归）*
在M5 Ultra（256 GB）上，`qwen3.8-flash-next:125b-mlx`因前缀缓存快照被换出但从未驱逐，每个不同提示词泄漏约0.6 GiB。
→ Issue [#19891](https://github.com/ollama/ollama/issues/19891)

---

## 5. 稳定性与回归

| 严重程度 | 问题 | 详情 | 链接 |
|----------|-------|---------|------|
| 🔴 严重 | **DGX Spark OOM / 系统冻结** | DGX Spark (GB10) 上运行 `inkling-2-mini` 导致机器无响应，需强制重启。0.34.4→0.40.18的升级也让多个模型稳定性下降。 | [#19879](https://github.com/ollama/ollama/issues/19879), [#19927](https://github.com/ollama/ollama/issues/19927) |
| 🔴 严重 | **qwen3.8:27b-mtp_q8 VRAM回归** | v0.40.2占用**127 GB VRAM**，而升级前仅需51 GB（Windows 11）；降级至旧版本后问题解决。 | [#19833](https://github.com/ollama/ollama/issues/19833) |
| 🔴 严重 | **embeddinggemma加载失败** | 0.40.19返回HTTP 500：张量数量不符（预期316，实际314）。 | [#20129](https://github.com/ollama/ollama/issues/20129) |
| 🟠 高 | **MLX runner子进程泄漏** | 调度器替换的MLX runner永不退出；孤儿进程持有99–145 GB内存直到macOS将其终止（0.40.19）。 | [#20130](https://github.com/ollama/ollama/issues/20130) |
| 🟠 高 | **CUDA多GPU过滤器回归** | 在RTX 4090 + RTX 5090主机上设置`CUDA_VISIBLE_DEVICES`后，5090被识别后随即以"未完全初始化"丢弃，强制降级至CPU推理（0.40.18）。 | [#19921](https://github.com/ollama/ollama/issues/19921) |
| 🟠 高 | **macOS更新功能失效** | "重启以更新"未能触发更新流程（上一次失败为上周）。 | [#20119](https://github.com/ollama/ollama/issues/20119) |
| 🟡 中 | **Windows /api/chat 长提示词返回500** | 请求发出约19秒后（提示词≥70 k字符时）WSARecv重置；立即重发可成功。 | [#19696](https://github.com/ollama/ollama/issues/19696) |
| 🟡 中 | **`ollama ps`大小误报** | Windows + RTX 5070 Ti环境下，即便模型已溢出至CPU，模型大小和VRAM百分比仍被低估。 | [#19996](https://github.com/ollama/ollama/issues/19996) |
| 🟡 中 | **gemma4 Windows图像OCR失败** | 多模态请求中的JPEG附件无法被识别。 | [#16532](https://github.com/ollama/ollama/issues/16532) |

---

## 6. 对应用开发者的启示

1. **小显存显卡用户（≤4 GB）：** 修复方案正在推进，有望消除因不必要的CPU卸载导致的1.6倍生成速度下降。请关注 [#20116](https://github.com/ollama/ollama/pull/20116) 的反向移植进度。

2. **DGX Spark / GB10 用户：** 当前Ollama版本（0.40.x）在该硬件上运行MoE模型（如`inkling-2-mini`）时不稳定。如对稳定性有严格要求，建议暂留0.34.4直至回归原因查明。

3. **Apple Silicon（MLX）用户：** 若使用`qwen3.8-flash-next`等模型运行长对话链，内存将持续增长无上限。在[#19891](https://github.com/ollama/ollama/issues/19891)修复前，建议定期重启Ollama进程。

4. **Linux / Windows上的Intel核显：** 若使用Ultra Series 1+核显，Vulkan现为开箱即用的默认后端——请验证工作负载性能符合预期，如遇回归请向[#19568](https://github.com/ollama/ollama/pull/19568)反馈。

5. **0.40.19版本请勿使用`embeddinggemma:latest`**——请使用0.40.13或更早版本，直至张量数量不匹配问题修复（[#20129](https://github.com/ollama/ollama/issues/20129)）。

6. **Windows长提示词API用户：** 提示词>70 k tokens时的约19秒超时导致间歇性500错误；建议目前先在客户端实现重试逻辑作为临时方案（[#19696](https://github.com/ollama/ollama/issues/19696)）。

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

<think>The user wants me to translate the entire English technical report into Simplified Chinese. I need to:

1. Output ONLY the translation - no preamble, no explanation, no markdown fences
2. Preserve the Markdown structure exactly: headings, tables, lists, blockquotes, bold/italic, horizontal rules, emoji
3. Keep URLs, link targets, code spans, code blocks, numbers, dates verbatim
4. Keep project names, repository slugs, usernames, version tags, file paths, API/config identifiers in original form
5. Use natural technical Chinese register - not literal word-for-word

Let me translate this carefully while maintaining the structure and technical accuracy.

Key terms to handle:
- LiteLLM - keep as is
- LTS (Long Term Support) - 长效支持 (LTS) or just keep LTS
- MCP - keep as MCP
- Claude Code - keep as is
- CVE-2025-4565 - keep as is
- protobuf - keep as is
- grpcio-status - keep as is
- google-generativeai - keep as is
- OpenAI-compatible providers - OpenAI 兼容供应商
- CA certificates - CA 证书
- Claude Code - Claude Code
- OTel (OpenTelemetry) - OTel
- OpenWebUI - keep as is
- SSE (Server-Sent Events) - SSE
- Okta - keep as is (it's a product name)
- Azure - keep as is
- Bedrock - keep as is (AWS Bedrock)
- Vertex AI - keep as is
- DeepSeek - keep as is
- HuggingFace - keep as is
- Goose - keep as is (it's a product name)
- OCI Cohere - OCI Cohere

Let me translate section by section:
</think>


# LiteLLM 每日简报 — 2026-12-04

---

## 1. 今日要闻

LiteLLM 发布了 **v1.108.24 (LTS)** 作为最新的长效支持补丁版，`lts` 镜像标签现已指向此版本。在 issue 侧，讨论最活跃的帖子 (#37031，11 条评论) 揭露了一个**关键的 MCP 自动执行回归问题**：当 `require_approval: "never"` 时，Claude Code 等代理客户端的非 MCP 工具将全部失效——这对于多工具工作流来说是高严重性的行为级破坏。此外，发布镜像中内置的 **`protobuf 5.29.6` 存在 CVE-2025-4565 漏洞**，属于无界递归类型，由于 `grpcio-status` 和 `google-generativeai` 的版本锁定，升级路径受阻。

---

## 2. 版本发布与破坏性变更

| 版本 | 类型 | 说明 |
|---------|------|-------|
| **v1.108.24** | LTS 补丁 | 通过 `ghcr.io/berriai/litellm:lts` 获取 — LTS 标签现已指向此版本。包含 1.108 LTS 至今所有补丁。 |
| **配置行为变更** | 配置行为 | 通过 `litellm.completion()` 传递的 `ssl_verify` 在 OpenAI 兼容供应商中会被静默移至 `extra_body`，导致自定义 CA 证书无法应用于 TLS 连接 (#38178)。目前无修复；影响 `openai`、`hosted_vllm`、`openai_compatible` 供应商。 |
| **配置行为** | 防护栏配置 | 当 key 隶属于 team 时，key 级别的 `opted_out_global_guardrails` 会被静默忽略 (#41431)。至少自 v1.108.x 起出现回归；修复尚未合入。 |

---

## 3. 新模型与硬件支持

| 领域 | 详情 | PR / Issue |
|------|--------|------------|
| **OCI Cohere** | 修复了数组类型的工具参数和引用解析；解决了 Goose 等 OCI 代理的两个破坏点 (#55867)。 | PR #55867 |
| **Bedrock Claude** | 对于 Bedrock Claude 模型及更早的 Anthropic 风格请求（如 Opus 4.1），防护参数现已正确地在 `drop_params` 下丢弃 (#54180)。 | PR #54180 |
| **Azure AI** | 五个 Azure AI 模型的弃用日期已更新至最新 Azure 日期 (#56098)。 | PR #56098 |
| **Vertex AI DeepSeek** | 为 `vertex_ai/deepseek-ai/deepseek-v4.1-flash-1017-maas` 添加了成本映射行——注意：`max_output_tokens` 设置为完整的上下文窗口 (1,048,576)，导致所有限制输出的请求返回 HTTP 400 (#55999)。 | Issue #55999 |

---

## 4. 性能与优化

| 变更 | 影响 | PR / Issue |
|--------|--------|------------|
| **最少负载路由修复** | 通过 ComplexityRouter、模型别名或通配符的调用现在会按部署的实际 group 名称统计，防止负载虚假地集中在空闲部署上 (#54171)。 | PR #54171 |
| **自定义分词器灵活性** | `custom_tokenizer` 现支持传入纯 HuggingFace repo ID 或部分映射；此前必须提供完整映射，否则返回 500。加载期间也会返回 503 并附带分词器名称 (#55362)。 | PR #55362 |
| **OTel v2 指标读取器** | 导出间隔被硬编码为 5 秒，忽略 `OTEL_METRIC_EXPORT_INTERVAL` 环境变量——配合累积直方图，每分钟会重新发送全部序列 12 次，无论实际流量大小 (#38052)。暂无修复。 | Issue #38052 |
| **MCP 工具搜索冷启动** | `/mcp/proxy search_tools` 在冷启动语义搜索约 412 个工具 / 11 个 MCP 服务器期间因硬编码的 30 秒网关超时返回 504 (#54715)。 | Issue #54715 |
| **ComplexityRouter 嵌入** | 构建语义编码器时未设置 `max_input_chars`，会对整个用户提示词进行嵌入，无论长度 (#55736)。 | Issue #55736 |

---

## 5. 稳定性与回归问题（按严重程度排序）

### 🔴 严重
| # | 描述 | 严重程度 | 修复 PR? |
|---|-------------|----------|---------|
| #37031 | MCP 自动执行 (`require_approval: "never"`) 劫持了代理客户端（Claude Code 等）发起的客户端 `tool_use`，导致所有非 MCP 工具以 "Error executing tool" 失败。 | 严重 — 破坏代理多工具工作流 | 无 |
| #55854 | 发布镜像中内置 `protobuf 5.29.6`（CVE-2025-4565，无界递归漏洞）。升级被锁定的 `grpcio-status 1.71.2` 和 `google-generativeai` 阻塞。 | 安全 — 影响所有容器部署 | 无 |

### 🟠 高危
| # | 描述 | 严重程度 | 修复 PR? |
|---|-------------|----------|---------|
| #41431 | 当 key 隶属于 team 时，key 级别的 `opted_out_global_guardrails` 被忽略。 | 高危 — team 作用域 key 的防护栏绕过 | 无 |
| #55999 | Vertex AI `deepseek-v4.1-flash-1017-maas` 成本映射将 `max_output_tokens` 设为 1048576，导致所有受限请求返回 400。 | 高危 — 该部署的生产环境破坏 | 无 |
| #29142 | 跨终端用户预算泄露：缓存的 `UserAPIKeyAuth` 在共享单个虚拟 key 的请求间保留 `end_user_max_budget`（OpenWebUI 典型模式）。 | 高危 — 预算执行失败 | 无 |

### 🟡 中等
| # | 描述 | 严重程度 | 修复 PR? |
|---|-------------|----------|---------|
| #54595 | Native Messages SSE 流在未发送 `message_stop` 就结束时，记录为成功而非失败。 | 中等 — 消费日志显示虚假成功 | 无 |
| #40006 | 带 `cache_read_input_token_cost` 的 `custom_cost_per_token` 对 Anthropic cache-read 令牌重复计费。 | 中等 — 费用多算 | 无 |
| #55486 | 未设置 `store_model_in_db` 时，代理重启后数据库防护栏静默失效。 | 中等 — 静默策略绕过 | 无 |
| #55919 | Router 注册模型后，Responses API 拒绝 `reasoning.effort`（若模型 ID 不在成本映射中）。 | 中等 — 参数处理不一致 | 已关闭 (#55919) |
| #51389 | 共享 YAML `model_info` 别名导致跨模型元数据污染和错误的消费计算。 | 中等 — 消费日志损坏 | 无 |

---

## 6. 对应用开发者的影响

1. **MCP + 代理客户端用户 — 立即行动**：如果你通过 LiteLLM 将 Claude Code 或类似代理客户端与 MCP 工具路由并设置 `require_approval: "never"`，预期**所有非 MCP 工具将失效**。请关注 #37031 的修复进展；临时方案是避免在同一请求中混用客户端工具与服务器端 MCP 自动执行。

2. **容器安全审查**：当前发布的所有 LiteLLM 镜像都捆绑了受 CVE-2025-4565 影响的 `protobuf 5.29.6`。如果你拉取 `ghcr.io/berriai/litellm`（非 LTS 标签），则运行的是已知存在漏洞的二进制。请关注 #55854 的进展。

3. **Team 预算执行**：隶属于 team 的虚拟 key **不会**遵守 `opted_out_global_guardrails`，且可能不强制执行在组织、标签或项目级别设置的 per-model 预算 (#41431, #56069)。在修复上线前，请通过直接日志验证预算执行情况，而非仅依赖代理层保证。

4. **自定义分词器路径**：如果你使用自定义 HuggingFace 分词器进行令牌计数，API 现已支持仅传入 repo ID 即可完成配置，并增加了分词器加载期间的优雅 503 处理 (#55362)。

5. **Okta 代理集成**：一系列 PR (#53612, #53611, #53610, #55555–#55558, #51255) 在仪表板中实现了 Okta 代理绑定的第一方支持，并为 Okta actor 令牌强制执行委托链验证。如果你使用基于 Okta 的 LiteLLM 代理认证，这些变更增强了安全性，但可能需要重新授权现有会话。

6. **OCI Cohere 用户**：#55867 中的工具结果和数组参数修复解决了 Goose 等 OCI 代理的两个破坏点 — 合入后升级即可恢复功能。

---

*简报数据来源：2026-12-04 GitHub BerriAI/litellm 仓库。所有 issue/PR 链接均指向 `https://github.com/BerriAI/litellm`。*

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

<think>The user wants me to translate the English technical digest into Simplified Chinese. I need to:

1. Translate all text content while keeping the exact markdown structure
2. Preserve all URLs, code references, issue numbers, version tags
3. Use natural technical Chinese register
4. Output ONLY the translation, no preamble or explanation
5. Keep tables, lists, headings, emojis exactly as they are

Let me translate section by section carefully.

The document is about "Unsloth Daily Digest" - a technical report. I need to use appropriate Chinese technical terminology.

Let me go through it carefully:

- "Daily Digest" → 每日简报 or 每日动态
- "Today's Highlights" → 今日要点 or 今日重点
- "Releases & Breaking Changes" → 发布与重大变更
- "New Model & Hardware Support" → 新模型与硬件支持
- "Performance & Optimization" → 性能与优化
- "Stability & Regressions" → 稳定性与回归问题
- "What This Means for Application Developers" → 对应用开发者的影响

I need to maintain the professional technical Chinese register throughout.
</think>


# Unsloth 每日简报 — 2026年12月4日

## 1. 今日要点

过去24小时内无新版本发布，但项目正积极对训练和推理管线进行多硬件后端层面的稳定性加固。当前重点关注：AMD ROCm 在 Windows 上的稳定性问题（#20432/#20480 中 llama-server 的堆损坏）、Intel XPU bf16 的静默失败（#21244），以及近期 PR 中合入的异步检查点、GRPO 工具循环和 GGUF 适配器重载等边界情况修复。发现一个值得注意的性能回归：在 RTX 4070（12 GB）上对 Inkling 2 Mini 开启自动 DSpark 推测解码后，吞吐量反而比关闭时低约 50%（#21204）。

---

## 2. 发布与重大变更

| 项目 | 摘要 | 链接 |
|------|------|------|
| **暂无新版本** | — | — |

**迁移说明 / 正在弃用的功能：**
- **ROCm torch 持久化（#20461）**：安装程序现将 `rocm_torch_requested: true` 写入磁盘，使 `UNSLOTH_FORCE_ROCM_TORCH` 和 ROCm 索引配置在 `unsloth studio update`、修复及重装后保持有效。此前 torch 在每次运行时都会重新安装为 CUDA 版本。 ([PR #20461](https://github.com/unslothai/unsloth/pull/20461))

---

## 3. 新模型与硬件支持

| 组件 | 详情 | 链接 |
|------|------|------|
| **AMD RDNA 3.5 集成显卡 (gfx1150)** | ROCm 后端现已支持 Radeon 890M，桌面应用使用 HIP 7.14.60850。 | [#20432](https://github.com/unslothai/unsloth/issues/20432) |
| **AMD RDNA 3.5 APU Strix Halo (gfx1151)** | ROCm 7.1 后端，目标设备为 Radeon 8060S，共享内存 ≥110 GB。 | [#20480](https://github.com/unslothai/unsloth/issues/20480) |
| **Inkling-2-Mini-GGUF** | 通过 llama.cpp（b12858-mix）在 Windows/ROCm 上提供一等公民支持。 | [#20480](https://github.com/unslothai/unsloth/issues/20480) |
| **Qwen3.8-Flash-Next** | 正在修正其索引器缓存的 KV 缓存估算（Studio VRAM 估算值约低 20%）。 | [#21269](https://github.com/unslothai/unsloth/pull/21269) |
| **Intel XPU bf16** | 对 Intel LTS 驱动的 RoPE 内核提供初步（存在 bug）支持；在首次前向传播时以退出码 8 崩溃。 | [#21244](https://github.com/unslothai/unsloth/issues/21244) |

---

## 4. 性能与优化

| 类别 | 详情 | 数据 | 链接 |
|------|------|------|------|
| **推测解码** | 在 RTX 4070（12 GB）上为 Inkling 2 Mini 自动启用 DSpark 后，8k 上下文、Q8 KV 缓存下吞吐量下降约 50%。临时方案：设为 `None`。 | 基准约 100 tok/s，开启 DSpark 后显著更慢 | [#21204](https://github.com/unslothai/unsloth/issues/21204) |
| **Qwen3.8-Flash-Next KV 缓存** | Studio 对原生 262,144 token 的 VRAM 估算约少了 1.5 GiB（20%），原因是遗漏了索引器 key 缓存。修复正在 review 中。 | 少估 1.5 GiB | [#21269](https://github.com/unslothai/unsloth/pull/21269) |
| **后端 CI 分片** | `rest-3` pytest 步骤持续触发 2100 秒超时；正在将三分之一测试拆分到新的分片以避免超时。 | 每次运行 1560–2097 秒 | [#21272](https://github.com/unslothai/unsloth/pull/21272) |
| **FP8 per-row 量化** | `is_compiling` 检查此前是进程级别的，导致后台 `torch.compile` 运行期间走慢路径。现在改为按线程独立判断。 | — | [#21270](https://github.com/unslothai/unsloth/pull/21270) |
| **UNSLOTH_PARALLEL=auto + NVFP4/MXFP4** | 低比特加载在自动并行化下被错误地按 16 位而非 FP4 尺寸处理。 | — | [#20765](https://github.com/unslothai/unsloth/pull/20765) |

---

## 5. 稳定性与回归问题

按严重程度排序：

### 🔴 严重 — 活跃崩溃、静默数据丢失风险

| # | 问题 | 严重程度 | 链接 |
|---|------|----------|------|
| 1 | **llama-server 堆损坏（0xC0000374）** — AMD Radeon 890M + ROCm 环境下，v0.1.926-beta 桌面版和 llama-server 均在生成约 100 个 token 后崩溃。 | 崩溃 / 堆损坏 | [#20432](https://github.com/unslothai/unsloth/issues/20432) |
| 2 | **Inkling-2-Mini-GGUF 崩溃（0xC0000409 / 0xC0000374）** — AMD 8060S + ROCm 7.1 环境下，生成约 100 个 token 后崩溃。 | 崩溃 | [#20480](https://github.com/unslothai/unsloth/issues/20480) |
| 3 | **Intel XPU bf16 RoPE FMA 静默终止训练**（退出码 8），首次前向传播即崩溃，无 traceback 或事件日志。 | 静默失败 | [#21244](https://github.com/unslothai/unsloth/issues/21244) |

### 🟠 高 — 功能性回归或正确性缺陷

| # | 问题 | 详情 | 链接 |
|---|------|------|------|
| 4 | **GGUF LoRA `from_pretrained` 加载失败** | 在 GGUF 基座上训练的 LoRA 无法通过 `FastLanguageModel.from_pretrained("lora_model")` 重新加载，因为基仓库只包含 GGUF 文件。 | [#21256](https://github.com/unslothai/unsloth/pull/21256) |
| 5 | **DSpark 自动启用导致吞吐量下降** | 在 12 GB 显存的消费级 GPU 上，推测解码误触发；需手动覆盖为 `None`。 | [#21204](https://github.com/unslothai/unsloth/issues/21204) |
| 6 | **Qwen3.8-27B-NVFP4 分词器正则不匹配** | 使用了 Qwen2 预分词正则（`\p{L}+`）而非 Qwen3.5 规范（`[\p{L}\p{M}]+`），导致组合标记被拆分。 | [#21115](https://github.com/unslothai/unsloth/issues/21115) |

### 🟡 中 — 用户体验 / 界面 / 边界情况

| # | 问题 | 详情 | 链接 |
|---|------|------|------|
| 7 | **MCP 延迟加载在复杂 JSON schema 的 GGUF 模型上失败**。 | [#21010](https://github.com/unslothai/unsloth/issues/21010) |
| 8 | **长对话 token 计数卡顿** — 在每条新消息前需 60–90 秒暂停以重新对完整历史进行 token 计数。 | [#21257](https://github.com/unslothai/unsloth/issues/21257) |
| 9 | **MCP 工具调用期间思维推理被停用**（特指 Memory 访问）。 | [#21056](https://github.com/unslothai/unsloth/issues/21056) |
| 10 | **模型加载前上下文长度 UI 不可操作** — 在已保存上下文超出 VRAM 时无法进行 OOM 恢复。 | [#21171](https://github.com/unslothai/unsloth/issues/21171) |
| 11 | **vLLM/SGLang 接受 EXL3 检查点但卸载后失败**；ExLlamaV3 接受 bitsandbytes/FP8/compressed-tensors。 | [#21263](https://github.com/unslothai/unsloth/issues/21263), [#21262](https://github.com/unslothai/unsloth/issues/21262) |

**正在 review 或已合并的修复 PR：**
- 异步检查点：在早期停止轮转前等待后台写入完成 ([#20759](https://github.com/unslothai/unsloth/pull/20759))
- GRPO 工具循环：在专家并行共置 vLLM 下保持 step 内 rank 一致性 ([#20761](https://github.com/unslothai/unsloth/pull/20761))
- Windows ROCm：在 conv3d 预构建子进程退出前排空 GPU ([#20757](https://github.com/unslothai/unsloth/pull/20757))
- GGUF 导出：量化失败时删除中间临时文件 ([#19168](https://github.com/unslothai/unsloth/pull/19168))

---

## 6. 对应用开发者的影响

### 推理 / 服务部署
- **生产环境避免在 Windows 上使用 ROCm** 部署 llama-server，直到堆损坏问题（#20432/#20480）解决。如需 AMD RDNA 3.5 集成显卡/APU 支持，两种崩溃均在生成约 100 个 token 后稳定复现，包括桌面应用和原生 llama-server。
- **在消费级 NVIDIA GPU**（RTX 4070 12 GB 档位）**上对 Inkling 2 Mini 关闭 DSpark**。在运行设置中将 `speculative_decoding` 设为 `"none"`，直到自动选择逻辑修复。
- **GGUF 适配器重载**（对基于 GGUF 基座训练的 LoRA 目录执行 `from_pretrained`）当前损坏。临时方案：在 GGUF 文件旁边保留基模型的 FP16/BF16 检查点，或显式通过基模型路径重载。
- **长对话用户体验** — 包含 180+ 条消息的对话在每条新消息前会额外增加 60–90 秒延迟。这是客户端问题，服务器端推理仍保持高速（约 100 tok/s）。在持久化聊天应用中需将此纳入体验设计考量。

### 训练 / 微调
- **Intel XPU 当前无法用于 bf16 微调**。在当前 LTS 驱动下，RoPE 内核在首次前向传播时静默崩溃（退出码 8）。训练任务请继续使用 CUDA 或 ROCm。
- **异步检查点 + 早停**：在使用 `UNSLOTH_ASYNC_CHECKPOINT=1` 且 `save_total_limit == 1` 时，早停期间的异步写入竞态条件正在修复中（[#20759](https://github.com/unslothai/unsloth/pull/20759)）。如依赖异步检查点功能，请确认已更新至最新 commit。
- **含工具的 GRPO + 专家并行**：当工具调用轮数不一致时，各 rank 可能失去同步。这是多 rank RL 工作流在工具使用场景下的正确性问题。

### 基础设施 / 工具链
- **ROCm torch 持久化** 现已支持跨更新和安装保持有效。在混合硬件环境下，如通过 `UNSLOTH_FORCE_ROCM_TORCH` 强制使用 ROCm，请在运行 `unsloth studio update` 后验证该标志仍生效。
- **Studio 对 Qwen3.8-Flash-Next 的 VRAM 估算** 正在向上修正约 1.5 GiB。如您根据 Studio 估算值手动设置了上下文长度，请在修复上线后重新评估。
- **Qwen3.8-27B-NVFP4 分词器** 与 Qwen3.5 规范存在正则不匹配。如在 Unsloth 外部进行任何预处理或词汇敏感型处理，请暂时对齐到 Qwen2 正则（`\p{L}+`），直到模型权重使用正确预分词器重新生成。

</details>

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*
# AI 基础设施日报 2026-12-01

> 生成时间: 2026-12-01 11:08 UTC | 覆盖项目: 6 个

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## 横向对比

<think>The user wants me to translate the English technical report into Simplified Chinese. Let me carefully translate this following the rules:

1. Output ONLY the translation, no preamble or explanation
2. Preserve Markdown structure exactly
3. Keep URLs, code spans, numbers, dates, project names, issue/PR references as-is
4. Use natural technical Chinese, register of a Chinese developer newsletter

Let me translate section by section:

Title: AI Inference Infrastructure — Cross-Project Comparison Report
Date: 2026-12-01 | Scope: vLLM · SGLang · llama.cpp · LiteLLM · Unsloth

Section 1: Ecosystem Overview

"three converging forces" → 三个交汇的力量
"deepening focus on RL post-training infrastructure" → 对 RL 后训练基础设施的关注持续深化
"accelerating diversification of accelerator backends" → 加速的加速器后端多样化
"hardening of security and reliability surfaces" → 安全与可靠性保障的加固
"locked in a performance race" → 处于性能竞赛中
"RL-specific features" → RL 专用特性
"weight reload, fault tolerance, LoRA gaps" → 权重热重载、容错、LoRA 间隙
"consolidating quantization backends" → 统一量化后端
"proxy layers are now high-value targets" → 代理层已成为高价值攻击目标
"Local Studio UI" → Local Studio UI（保持英文）
"fighting stability regressions" → 与稳定性回退问题搏斗

Section 2: Activity Comparison

Observations:
- "lockstep on release cadence" → 同步的发布节奏
- "reflecting its role as a multi-backend compilation target" → 反映了其作为多后端编译目标的定位
- "reflecting its narrower scope" → 反映了其更窄的范畴


- "proxy role" → 代理角色
- "gap for enterprise operators" → 企业运营商的缺口

Section 3: Model Support Race

"Winner by breadth" → 广度之冠
"Winner by NVIDIA depth" → NVIDIA 深度之冠
"Winner by edge coverage" → 边缘覆盖之冠
"Winner by RL/training integration" → RL/训练集成之冠

Section 4: Performance Frontier

"Chunked prefill / scheduling" → 分块预填充/调度
"Quantization kernels" → 量化内核
"Multi-backend kernels" → 多后端内核
"Distributed / multi-GPU" → 分布式/多 GPU
"Goodput / SLO tracking" → 好请求/SLO 追踪
"Memory offload" → 内存卸载
"Rust / performance-critical paths" → Rust/性能关键路径
"Agentic / RL workloads" → Agentic/RL 工作负载

Section 5: Layer Positioning

"Complementary positioning" → 互补定位
"direct competitors" → 直接竞争对手
"differentiated by" → 差异化在于
"Full spectrum" → 全光谱
"AI Gateway / Proxy" → AI 网关/代理
"Fine-tuning / Training" → 微调/训练
"Local Studio UI" → Local Studio UI（保持英文）
"Quantization toolchain" → 量化工具链
"Multi-modal preprocessor" → 多模态预处理器

"Serving engine (GPU)" → GPU 服务引擎
"Severing engine (multi-backend)" → 多后端服务引擎
"Runtime (CPU/GPU/Edge)" → 运行时（CPU/GPU/边缘）
"Quantization toolchain" → 量化工具链
"Multi-modal preprocessor" → 多模态预处理器

The positioning framework shows clear separation between GPU-focused serving engines, multi-backend support, and runtime flexibility across hardware targets. The toolchain and preprocessor components suggest a modular approach to handling different model types and quantization strategies.

Section 6: Trend Signals

6.1 RL Infrastructure Is the Next Competitive Battlefield
"competitive battlefield" → 竞争主战场
"race to close the gap" → 竞相填补差距
"RL post-training" → RL 后训练
"inference serving and RL post-training" → 推理服务与 RL 后训练之间
"weight reload, fault tolerance, LoRA for RL" → 权重热重载、容错、RL 专用 LoRA
"framework patch tracking" → 框架补丁追踪
"physical AI serving roadmap" → 物理 AI 服务路线图
"world models" → 世界模型
"agentic pipelines" → Agentic 管道
"in-place or through a snapshot API" → 原地重载还是快照 API 方式
"RL-trained adapters" → RL 微调的适配器

6.2 Multi-Accelerator Diversification Is Accelerating
"structural shift" → 结构性转变
"NVIDIA-only era" → NVIDIA 独占时代
"heterogeneous hardware or China-market exposure" → 异构硬件或中国市场暴露度
"toolchain decisions" → 工具链选型决策
"future-proofing exercise" → 面向未来的准备工作

6.3 Rust Adoption Is Growing at the Performance-Critical Layer
"approaching default status" → 接近默认状态
"complete Rust FIPS crypto stack" → 完整的 Rust FIPS 密码学栈
"JWT verification, SigV4 hashing, Redis TLS" → JWT 验证、SigV4 哈希、Redis TLS
"six stacked PRs" → 六个堆叠的 PR
"hot paths" → 热路径
"migration of hot paths" → 热路径迁移
"memory management, crypto, scheduling" → 内存管理、密码学、调度
"FIPS compliance" → FIPS 合规性

6.4 Quantization Consolidation Is Underway
"Marlin→Humming equivalent" → Marlin→Humming 等效方案
"convergence on a smaller set" → 向更少格式的收敛
"well-optimized quantization formats" → 经过充分优化的量化格式
"fragmentation is decreasing" → 碎片化正在减少
"standardizing on one format now" → 现在就标准化到一种格式
"easier upgrade path" → 更平滑的升级路径

6.5 Goodput SLOs Are Becoming a First-Class Concern
"first native goodput SLO implementation" → 首个原生 goodput SLO 实现
"native goodput SLO metric" → 原生 goodput SLO 指标
"from research to production SLAs" → 从研究到生产 SLA
"vendor-specific metrics diverge" → 厂商特定指标的分化
"standardize on a goodput definition" → 标准化 goodput 定义
"within an SLO window with valid output" → 在 SLA 时间窗口内返回有效输出

6.6 Security Surface Is Expanding in Gateway Layers
"proxy layers carry secrets" → 代理层承载密钥
"attack surfaces" → 攻击面
"key exfiltration incident" → 密钥泄露事件
"reminder" → 警示
"secret management integrations" → 密钥管理集成
"bare environment variables" → 裸环境变量

6.7 Multi-Modal Is Expanding Beyond Vision
"continuous modality streams" → 连续模态流
"fundamentally different KV cache and scheduling requirements" → 本质上不同的 KV cache 和调度需求
"video, audio, SVG rendering" → 视频、音频、SVG 渲染

6.8 Agentic Workloads Are Driving KV Cache Innovation
"session-aware hints" → 会话感知提示
"direct weight reload for RL" → RL 专用直接权重热重载
"context-aware sparse LM head" → 上下文感知稀疏 LM 头
"goodput SLOs" → goodput SLO
"multi-turn, tool-calling, and memory-persistent agentic sessions" → 多轮对话、工具调用和记忆持久化的 Agentic 会话
"cache reuse and session continuity" → 缓存复用与会话连续性
"exposed" → 暴露

Closing paragraph:
"This report synthesizes data from..." → "本报告综合了来自以下仓库..."
"for the 2026-12-01 window" → "2026年12月1日窗口期内的数据"

Let me translate the full document now.
</think>


# AI Inference Infrastructure — Cross-Project Comparison Report
**Date:** 2026-12-01 | **Scope:** vLLM · SGLang · llama.cpp · LiteLLM · Unsloth

---

## 1. Ecosystem Overview

2026年12月1日的 AI 推理基础设施生态正被**三股交汇的力量**所塑造：对 RL 后训练基础设施的关注持续深化，加速的加速器后端多样化趋势，以及代理层安全与可靠性保障的加固。**vLLM 和 SGLang** 在 GPU 服务层展开性能竞赛，两家都在将 RL 专用特性（权重热重载、容错、LoRA 间隙）作为生产级推理的下一个前沿阵地。**llama.cpp** 保持着作为唯一覆盖从服务器 GPU 到边缘 DSP（Hexagon）全谱系推理运行时的地位，同时通过统一的 Rust 量化管道整合量化后端。**LiteLLM** 正在引入 Rust FIPS 密码学组件以满足企业合规需求，而 v1.94.0 上的密钥泄露事件警示我们，代理层已成为高价值攻击目标。**Unsloth** 位于训练/微调层，通过 Studio UI 向多实例编排方向扩展，同时仍在与 AMD ROCm 栈的稳定性回退问题搏斗。

---

## 2. Activity Comparison

| Project | Issues (open total) | PRs (open total) | Releases (24 h) | Release Hash / Version | Notable CI State |
|---------|---------------------|------------------|-----------------|------------------------|------------------|
| **vLLM** | 113 | 500 | **0** | — | 0 broken / 18 flaky on `main` |
| **SGLang** | ~40 | 500 | **0** | — | 0 broken / 18 flaky on `main` |
| **llama.cpp** | ~70 | 500 | **8 build hashes** | `b12867`–`b12894` | No formal CI tracker; community-driven |
| **LiteLLM** | 67 | 500 | **0** | — | No formal CI tracker; proxy-level |
| **Unsloth** | ~50 | 20 | **1 beta** | v0.1.926-beta | No formal CI tracker; Studio UI |

**观察：**
- **vLLM 和 SGLang** 按 issue 量来看活跃度最高，且在发布节奏上保持同步（今日均无 tag）。两者的 CI 状态稳定，仅有 flaky 测试。
- **llama.cpp** 单日发布 8 个 build hash，这反映了它作为多后端编译目标的定位，而非服务端进程。没有正式的 release 打标规范。
- **Unsloth** 的 open PR 数量最少，反映了其更窄的范畴（微调 + Studio UI），但今日发布了唯一的 tag release（beta）。
- **LiteLLM** 鉴于其代理角色，携带最高的安全敏感暴露面，缺乏正式的发布节奏是企业运营商的一个缺口。

---

## 3. Model Support Race

| Model / Architecture | vLLM | SGLang | llama.cpp | LiteLLM | Unsloth |
|----------------------|------|--------|-----------|---------|---------|
| **Jina Embeddings v3** | ✅ (Transformers backend, PR #71035) | — | — | — | — |
| **Nemotron Decision 8B** | — | ✅ (`/v1/systemone`, PR #51364) | — | — | — |
| **Nemotron Diffusion** | ✅ (PR #69796) | — | — | — | — |
| **Kimi K3.1 (Ascend NPU)** | — | ✅ (PR #51689) | — | — | — |
| **Qwen2-Audio (packed varlen encoder)** | ✅ (PR #66820) | — | — | — | — |
| **GLM-5.3** | ✅ (performance tracking, #57406) | ✅ (FlashInfer MLA crash fix) | — | — | — |
| **DeepSeek-V4.1 (DSpark)** | — | ✅ (AMD MI355X hooks, PR #53528) | ✅ (Spark 2.5 DSpark, PR #31372) | — | — |
| **Baidu Unlimited-SVG (multimodal SVG)** | — | — | ✅ (PR #33436) | — | — |
| **Apertus v1.5** | — | — | ✅ (PR #32880) | — | — |
| **FLUX.3 (VAE decode on AMD)** | — | ✅ (MI355X sharding, PR #54411) | — | — | — |
| **MiniMax-H3-Image** | — | — | — | — | ✅ (PR #20334) |
| **deAPI (new provider)** | — | — | — | ✅ (PR #53093) | — |
| **Lunomi (new provider)** | — | — | — | ✅ (PR #55120) | — |
| **Prism PQ2.0 / PTQ1.0 quantization** | — | — | ✅ (RFC #29058) | — | — |

**广度之冠：** llama.cpp 在原始模型数量上领先（任何可转换为 GGUF 的模型），但 SGLang 在多模态和 non-NVIDIA 后端的新架构支持上领先。

**NVIDIA 深度之冠：** vLLM 在前沿 CUDA/FlashInfer 优化（HY4 Flash 的 PCP、SiLU 块级量化、编码器 CUDA Graph）上领先。

**边缘覆盖之冠：** llama.cpp 是唯一拥有活跃 Hexagon（DSP）、Vulkan、Sycl 和 HIP 后端的项目，使其成为设备端推理的事实运行时。

**RL/训练集成之冠：** vLLM 走在最前，拥有活跃的权重热重载 RFC（#54477）、容错 RFC（#69590）、LoRA 间隙 RFC（#70525）和 RL 框架补丁追踪 RFC（#68777）。

---

## 4. Performance Frontier

| Optimization Domain | vLLM | SGLang | llama.cpp | LiteLLM | Unsloth |
|---------------------|------|--------|-----------|---------|---------|
| **KV cache estimation** | ✅ Session-aware hints RFC (#52113) | ✅ Quantized KPool index cache (INT8/FP8, PR #53662) | — | — | ✅ KV slot persistence fix (#20486) |
| **Chunked prefill / scheduling** | ✅ PCP for HY4 Flash (PR #71040) | ✅ QSA direct paged FP8 prefill (PR #53258) | — | — | — |
| **Quantization kernels** | ✅ SiLU block quant (PR #71037), MXFP8 (PR #69947), Marlin→Humming (#65560) | ✅ AMD MXFP8 prefill kernels (PR #53023), DP MoE MXFP8 (PR #51269) | ✅ Online FWHT-32 (Hexagon, b12870), MXFP4 on gfx942 (PR #64084) | — | — |
| **Multi-backend kernels** | ✅ CUDA only | ✅ AMD MI355X, Ascend NPU, ROCm | ✅ Vulkan, Metal, SYCL, HIP, OpenCL, Hexagon | — | ✅ AMD ROCm |
| **Distributed / multi-GPU** | ✅ GPU splitting (PR #19632) | ✅ AMD DSpark hooks, verify heads | ✅ HIP MoE chunked MMVQ (#33434) | — | — |
| **Goodput / SLO tracking** | — | ✅ `sglang:num_good_requests_total` + `--goodput-slo` (PR #45643) | — | — | — |
| **Memory offload** | ✅ Fine-grained CPU hits, lazy offload (PR #71032) | ✅ Bounded PUT staging + aligned batching (PR #66154) | — | — | ✅ Best-weight restore + disk spill (#20425) |
| **Rust / performance-critical paths** | ✅ Rust frontend as default (#68784) | — | ✅ Rust model catalog (#55482, #55483) | ✅ Rust FIPS crypto stack (6 PRs) | — |
| **Agentic / RL workloads** | ✅ Weight reload (#54477), fault tolerance RFC (#69590), LoRA gaps (#70525) | ✅ dLLM serving roadmap (#39499), physical AI serving (#53203) | — | — | ✅ Memory + Personalization (v0.1.926-beta) |

**关键观察：** KV cache 和调度优化域是今日跨项目最活跃的主题。vLLM 和 SGLang 独立解决分块预填充调度问题，而 llama.cpp 和 SGLang 同时在 AMD 后端推进量化内核。只有 SGLang 引入了原生 goodput SLO 指标——这是 vLLM 和 LiteLLM 应关注的缺口。

---

## 5. Layer Positioning

| Layer | vLLM | SGLang | llama.cpp | LiteLLM | Unsloth |
|-------|------|--------|-----------|---------|---------|
| **Serving engine (GPU)** | ✅ Primary | ✅ Primary | — | — | — |
| **Serving engine (multi-backend)** | — | ✅ AMD, NPU, ROCm, CUDA | — | — | — |
| **Runtime (CPU/GPU/Edge)** | — | — | ✅ Full spectrum | — | — |
| **AI Gateway / Proxy** | — | — | — | ✅ Primary | — |
| **Fine-tuning / Training** | ✅ RL post-training infrastructure | — | — | — | ✅ Primary |
| **Local Studio UI** | — | — | — | — | ✅ Primary |
| **Quantization toolchain** | ✅ Marlin→Humming | ✅ MXFP8 kernels | ✅ Native GGUF quantization + Prism RFC | — | — |
| **Multi-modal preprocessor** | ✅ Lightweight Render API RFC (#56172) | ✅ Encoder CUDA graphs, VAE decode | ✅ CONV_2D/3D Vulkan kernels | — | — |

**互补定位：**

- **vLLM** 和 **SGLang** 在 GPU 服务层直接竞争，差异化在于 vLLM 在 CUDA/FlashInfer 优化上的深度，以及 SGLang 在 AMD/NPU 后端广度和 RL 基础设施上的布局。
- **llama.cpp** 服务于不同的市场细分：设备端、边缘和 CPU 优先的推理场景——在此场景下启动时间、二进制体积和跨平台可移植性比峰值 GPU 吞吐更重要。
- **LiteLLM** 作为网关架于两个服务引擎之上，提供多提供商抽象、成本追踪和密钥管理。其 Rust FIPS 投资表明了企业级定位。
- **Unsloth** 位于服务层之下，专注于训练/微调循环，Studio UI 弥合了 Python 脚本和 GUI 工作流之间的鸿沟。其多实例 API 链接功能（PR #18310–#18312）预示着未来的编排角色。

**没有任何单一项目覆盖全栈。** 大多数生产级流水线至少组合两个：例如 **LiteLLM**（网关）→ **vLLM** 或 **SGLang**（服务）→ **Unsloth**（微调）。llama.cpp 通常在边缘/离线场景下替代服务引擎。

---

## 6. Trend Signals

### 6.1 RL Infrastructure Is the Next Competitive Battlefield

vLLM 和 SGLang 正在竞相填补推理服务与 RL 后训练之间的差距。vLLM 拥有活跃的权重热重载 RFC（#54477）、容错 RFC（#69590）、RL 专用 LoRA RFC（#70525）和 RL 框架补丁追踪 RFC（#68777）。SGLang 的物理 AI 服务路线图（#53203）瞄准相同的工作负载（dVLA、世界模型）。**构建 Agentic 管道的应用开发者应密切关注这些 RFC**——它们建立的抽象（例如权重是原地重载还是通过快照 API 方式）将决定 RL 微调适配器如何在生产环境部署。

### 6.2 Multi-Accelerator Diversification Is Accelerating

SGLang 现在活跃支持 AMD MI355X、Ascend NPU（Kimi K3.1）和 ROCm。llama.cpp 为 Hexagon DSP、Vulkan、Metal、SYCL、HIP 和 OpenCL 交付内核。Unsloth 正在推进 Ascend NPU 支持（#10772）和 AMD XDNA NPU 支持（#18501）。这是从 NVIDIA 独占时代向**结构性转变**。**拥有异构硬件或中国市场暴露度的团队应将多后端支持纳入今天的工具链选型决策**，而非作为面向未来的准备工作。

### 6.3 Rust Adoption Is Growing at the Performance-Critical Layer

- vLLM 的 Rust 前端正接近默认状态（#68784）。
- LiteLLM 正在构建完整的 Rust FIPS 密码学栈（JWT 验证、SigV4 哈希、Redis TLS），由六个堆叠的 PR 承载。
- llama.cpp 正在将模型目录查询移植到 Rust（#55482, #55483）。
- 这代表了热路径（内存管理、密码学、调度）从 Python 向 Rust 的更广泛迁移，以追求安全性、性能和 FIPS 合规性。**有 FIPS 需求的企业应跟踪 LiteLLM 的 Rust 工作；在 vLLM 上的团队应在 Rust 前端成为默认之前测试这条路径。**

### 6.4 Quantization Consolidation Is Underway

llama.cpp 的 Marlin→Humming 等效方案（Prism PQ2.0/PTQ1.0）、vLLM 的 Humming 迁移（#65560）以及 SGLang 的 MXFP8 内核工作都指向**向更少优化良好的量化格式的收敛**（INT4/INT8 GPTQ/AWQ、FP8、MXFP8、MXFP4、NVFP4、MXFP6）。**现在就在一种格式上标准化的团队将在未来 6–12 个月拥有更平滑的升级路径。**

### 6.5 Goodput SLOs Are Becoming a First-Class Concern

SGLang 的 `--goodput-slo` 标志和 `sglang:num_good_requests_total` 指标（PR #45643）是这些项目中首个原生 goodput SLO 实现。随着推理服务从研究走向生产 SLA，**我们预期 vLLM 和 LiteLLM 引入类似构造**。应用开发者应在厂商特定指标分化之前标准化 goodput 定义（例如，在 SLA 时间窗口内返回有效输出的请求）。

### 6.6 Security Surface Is Expanding in Gateway Layers

LiteLLM 在 v1.94.0 上的密钥泄露事件（#55188）警示我们，代理层承载密钥且是攻击面。同时进行的 Rust FIPS 投资标志着安全加固阶段的到来。**运营商应轮换凭证、审查 env-var 密钥使用，并优先使用密钥管理集成而非裸环境变量。**

### 6.7 Multi-Modal Is Expanding Beyond Vision

今日数据显示跨**视频**（vLLM 编码器 CUDA Graph 用于平铺图像模型、SGLang 的 FLUX.3 VAE decode、vLLM 视频标记匹配）、**音频**（vLLM 打包 varlen 编码器、llama.cpp Qwen4exp PLE 卷积图简化）和 **SVG 重绘**（llama.cpp Unlimited-SVG 转换）的活动。前沿正从图像描述走向**连续模态流**（视频、音频、SVG 渲染），这些具有本质上不同的 KV cache 和调度需求。

### 6.8 Agentic Workloads Are Driving KV Cache Innovation

今日有五个活跃 RFC 瞄准 Agentic 专用 KV cache 行为：vLLM 的会话感知提示（#52113）、RL 专用直接权重热重载（#54477）、容错（#69590），SGLang 的上下文感知稀疏 LM 头（#67220），以及 SGLang 的 goodput SLO（#45643）。**推理引擎 API 表面正在被重新设计以适配多轮对话、工具调用和记忆持久化的 Agentic 会话**——而非仅仅是单轮补全。构建 Agent 的应用开发者应跟踪这些 RFC，因为它们将改变缓存复用与会话连续性的暴露方式。

---

*本报告综合了来自 github.com/vllm-project/vllm、github.com/sgl-project/sglang、github.com/ggml-org/llama.cpp、github.com/BerriAI/litellm 和 github.com/unslothai/unsloth 的数据，对应 2026 年 12 月 1日窗口期。*

---

## 各项目详细报告

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

<think>The user wants me to translate an English technical report about vLLM into Simplified Chinese. Let me carefully translate this while following the rules:

1. Output ONLY the translation, no preamble or explanation
2. Preserve Markdown structure exactly
3. Keep URLs, numbers, dates, code, identifiers as-is
4. Keep project names, issue/PR references as-is
5. Use natural technical Chinese register

Let me translate section by section:

Title: "vLLM Project Digest — 2026-12-01" → "vLLM 项目摘要 — 2026-12-01"

## 1. Today's Highlights
- "RL infrastructure hardening" → "RL 基础设施强化"
- "Rust frontend migration" → "Rust 前端迁移"
- "quantization backend consolidation" → "量化后端整合"
- "monkey patches" → "猴子补丁" or keep as "monkey patches" (technical term)
- "tracked RFCs" → "追踪中的 RFC"
- "tracking" → context dependent

Let me go through this carefully:

"vLLM's focus today is split across **RL infrastructure hardening**, **Rust frontend migration**, and **quantization backend consolidation**. The community is addressing long-standing monkey patches in RL frameworks (verl, TRL, etc.) via tracked RFCs, while a major PR (#30960) is migrating static analysis from mypy to `ty`. Quantization work continues with Marlin→Humming migration tracked (#65560) and new kernel optimizations landing for SM100/SM103 (#69947)."

→

"vLLM 今日的工作重点分散在 **RL 基础设施强化**、**Rust 前端迁移** 和 **量化后端整合** 三个方向。社区正在通过追踪中的 RFC 解决 RL 框架（verl、TRL 等）中长期存在的 monkey patch 问题，同时一个重大 PR（#30960）正在将静态分析工具从 mypy 迁移到 `ty`。量化工作持续推进中，Marlin→Humming 迁移已纳入追踪（#65560），SM100/SM103（#69947）上也有新的内核优化落地。"

---

## 2. Releases & Breaking Changes

**No new releases in the last 24 hours.** However, two tracked changes carry migration implications:

| Item | Description | Reference |
|------|-------------|-----------|
| Rust frontend as default | `vllm serve` will default to Rust frontend for supported configs; watch #68784 for the flip date | [#68784](https://github.com/vllm-project/vllm/issues/68784) |
| mypy → `ty` migration | Static analysis tooling is shifting to astral-sh's `ty`; all `mypy` references will be replaced | [#30960](https://github.com/vllm-project/vllm/pull/30960) |

---

## 3. New Model & Hardware Support

| Category | Change | Details |
|----------|--------|---------|
| **Model Migration** | Llama/Qwen2 native → Transformers backend | Tracking retirement of `vllm/model_executor/models/llama.py` custom backends; see #67937 |
| **New Model** | Jina Embeddings v3 on Transformers backend | PR #71035 serves `jinaai/jina-embeddings-v3-hf` via Transformers modeling backend |
| **New Model** | Nemotron Labs Diffusion → Transformers backend | PR #69796 migrates custom diffusion model off native backend (−145 LOC net) |
| **ROCm** | Muse Spark MXFP4 on gfx942 (MI300X/MI325X) | PR #64084 enables Muse Spark Open 816B on AMD hardware via AITER Triton W4A16 kernels |
| **ROCm** | Kimi-K3 decode kernels with online FP8 linears | PR #67499 runs K3's specialized decode path with bf16 copies on ROCm |
| **Video** | Encoder CUDA graphs for tiled image models | PR #71036 restores opt-in CUDA graph capture for Transformers-backed image models |
| **Audio** | Packed varlen encoder for fixed-window audio (Qwen2-Audio) | PR #66820 removes padding-driven overhead in audio encoding |

---

## 4. Performance & Optimization

| PR / Issue | Area | Claim |
|------------|------|-------|
| [#71040](https://github.com/vllm-project/vllm/pull/71040) | Prefill Context Parallelism (PCP) | Enables PCP for HY4 Flash on NVIDIA — supports NONE, PIECEWISE, FULL_DECODE_ONLY, FULL_AND_PIECEWISE with chunked prefill and CUDA graphs |
| [#71037](https://github.com/vllm-project/vllm/pull/71037) | SiLU block quant kernel | Reduces block-level sync barriers and shared memory footprint in `silu_and_mul_per_block_quant_kernel` for decode workloads |
| [#69947](https://github.com/vllm-project/vllm/pull/69947) | Nemotron + MXFP8 | Five bug fixes; adds opt-in ordered MXFP8 expert reduction on SM100/SM103 |
| [#68845](https://github.com/vllm-project/vllm/pull/68845) | KV Offload | Coalesces adjacent KV load ranges from same cache tier, reducing per-chunk Python scheduler overhead |
| [#71032](https://github.com/vllm-project/vllm/pull/71032) | CPU KV Offload | Enables fine-grained CPU prefix hits with lazy `SimpleCPUOffloadConnector` (previously only eager offload had this) |
| [#66154](https://github.com/vllm-project/vllm/pull/66154) | KV Offload | Opt-in bounded PUT staging and group-correct batching for tiered offload configurations |
| [#57406](https://github.com/vllm-project/vllm/issues/57406) | GLM-5.3 | Follow-up optimization targeting CUDA work for GLM-5.3's `glm_moe_dsa` architecture |
| [#65560](https://github.com/vllm-project/vllm/issues/65560) | Quantization | Marlin → Humming migration: Humming now covers INT4/INT8 GPTQ/AWQ, FP8, MXFP8, MXFP4, NVFP4, MXFP6 for dense and MoE layers on Hopper/Blackwell |

**Active RFCs with performance implications:**
- **Batch Invariant optimization** (#27433, 109 comments): Tracking remaining work for batch-invariant inference to reduce non-determinism overhead.
- **Context-Aware Sparse LM Head** (#67220): Proposes sparse vocabulary projection for spec decode drafter steps on bandwidth-bound GPUs (e.g., DGX Spark GB10 at 273 GB/s).
- **Session-Aware KV Cache Hints** (#52113): Agentic-aware cache reuse hints from the application layer.
- **Direct Weight Reload for RL Training** (#54477): Validated on 17 flagship families; eliminates post-load processing on reload.

---

## 5. Stability & Regressions

| Issue | Severity | Description | Fix PR? |
|-------|----------|-------------|---------|
| [#39677](https://github.com/vllm-project/vllm/issues/39677) | **High** | Qwen3 structured generation constraints cause model capability regression (NaN/"!" tokens on simple Y/N prompts) | None reported |
| [#52568](https://github.com/vllm-project/vllm/issues/52568) | **Medium** | Qwen3.5-9B hybrid-GDN + dynamic LoRA on H20 produces NaN output for long sequences — suspected Punica Triton kernel bug | None reported |
| [#62574](https://github.com/vllm-project/vllm/issues/62574) | **Medium** | Long-prefill decode starvation survives prefill/decode interleaving on 2× DGX Spark GB10; 4×98k-prefill OOM boundary identified | None reported |
| [#66460](https://github.com/vllm-project/vllm/issues/66460) | **Low** | ROCm FlexAttention paged-mask lookup produces BF16 output differing by 1 ULP vs. contiguous FlexAttention on gfx950 | None reported |
| [#59457](https://github.com/vllm-project/vllm/issues/59457) | **Low** | W4A8 quantized model produces garbled output on ARM CPU | None reported |

**Bugfixes landed today:**
- [#71041](https://github.com/vllm-project/vllm/pull/71041): Preserves Decode KV compute metrics in P/D serving (cold 256-token request now correctly records Decode histogram).
- [#71039](https://github.com/vllm-project/vllm/pull/71039): Rust frontend now accepts `<video>` marker in tokenized prompts for Nemotron video (fixes `placeholder token <SPECIAL_30> was not found`).
- [#63951](https://github.com/vllm-project/vllm/pull/63951): Skips encoder CUDA graph capture when model disables all modalities (Qwen3-VL video pruning edge case).

---

## 6. What This Means for Application Developers

### RL / Training Framework Integrators
- Monitor [#68777](https://github.com/vllm-project/vllm/issues/68777) for the ongoing removal of monkey patches. If you maintain a downstream RL framework, track the upstream APIs being added.
- LoRA gaps for RL are being closed systematically (#70525); expect stable LoRA adapter reloading APIs soon.
- Fault tolerance RFC (#69590) will add `/health_generate`, `/fault_tolerance/status`, and coordinated retry lifecycle — design your orchestrator to leverage these.

### Gateway / Router Operators
- RFC [#65502](https://github.com/vllm-project/vllm/issues/65502) proposes first-class token ID forwarding on `/v1/chat`, `/v1/messages`, and `/v1/responses` routes. This eliminates double-tokenization at ingress when using vLLM's renderer.
- Session-aware KV hints (#52113, #53421) are approaching implementation — agentic applications will be able to hint cache reuse explicitly.

### Multi-Modal Developers
- Encoder CUDA graphs for tiled image models restored (#71036); verify your multimodal pipeline re-enables this if previously disabled.
- Lightweight Render API RFC (#56172) aims to offload heavy multimodal preprocessing from vLLM's critical path — watch for reduced end-to-end latency on image/video inputs.

### Quantization Users
- Plan migration from Marlin to Humming (#65560) for new deployments on Hopper/Blackwell — Marlin has no architecture-specific paths for newer GPUs.
- SiLU block quant kernel improvements (#71037) will benefit INT4/INT8 deployments during decode-heavy workloads.

### General
- The Rust frontend is approaching default status (#68784). If you rely on Python-specific behavior, test against the Rust path before the switch.
- Consider adopting the new `LLM.reload_weights()` API (#70725) for in-place weight updates without engine restart — useful for iterative fine-tuning loops.</think>



</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

<think>The user wants me to translate a technical report/digest about SGLang from English to Simplified Chinese. Let me carefully translate this while following all the rules:

1. Output ONLY the translation - no preamble, no explanation, no markdown fences
2. Preserve the Markdown structure exactly
3. Keep URLs, issue/PR numbers, code, technical terms as-is
4. Use natural technical Chinese

Let me translate section by section:

**Title:**
SGLang Daily Digest — 2026-12-01
→ SGLang 每日简报 — 2026-12-01

**Section 1: Today's Highlights**
- "multi-backend hardening" → 多后端加固
- "AMD (DeepSeek-V4.1 DSpark performance hooks, SwiGLU MXFP8 kernels, FLUX.3 VAE decode BF16 sharding)" → AMD（DeepSeek-V4.1 DSpark 性能钩子、SwiGLU MXFP8 内核、FLUX.3 VAE 解码 BF16 分片）
- "Ascend/NPU (Kimi K3.1 decode context parallelism, shared-expert fusion, quantized KPool index cache)" → Ascend/NPU（Kimi K3.1 解码上下文并行、共享专家融合、量化 KPool 索引缓存）
- "flaky CI remains the top issue by comment volume (320+ on #42752)" → CI 不稳定仍以评论量居首（#42752 有 320+ 条评论）
- "Gemma4 reasoning parser regression" → Gemma4 推理解析器回归问题
- "flex_attention sliding window collapse" → flex_attention 滑动窗口崩溃

Let me continue translating carefully...

**Section 2: Releases & Breaking Changes**


- "No releases tagged in the last 24 hours" → 过去 24 小时内无标签发布
- "CI tracker" → CI 追踪器
- "Users on nightly builds should expect intermittent failures" → 使用每日构建版的用户应预期偶发失败

**Section 3: New Model & Hardware Support**
- "Nemotron Decision 8B" → keep as-is (it's a model name)
- "BF16 and NVFP4 support via `/v1/systemone` and `/v1/decisions`; LoRA support in PR #51365" → 通过 `/v1/systemone` 和 `/v1/decisions` 接口支持 BF16 和 NVFP4；PR #51365 包含 LoRA 支持

Kimi K3.1 在 Ascend NPU 上启用了解码上下文并行性，并通过评分 Lightning Indexer 绑定实现 Index-K 分片。MLU 后端处于 RFC 阶段，考虑支持 MLU 加速器。Intel XPU + LES 提出了 Lookahead Expert Scheduling 和单 GPU MoE 卸载的 SSD 分层方案。

对于 cuDNN Attention Backend，长期目标是集成 NVIDIA 维护的 cuDNN 分页注意力 API。

在性能方面，FLUX.3 VAE 解码在 AMD MI355X 上通过分片 GroupNorm + 注意力和 BF16 解码，在 8× MI355X 上处理 2048×2048 分辨率时，从 364ms 降至约 100ms 以内。QSA Direct Paged FP8 Prefill 采用批元数据缓存和 MQA 缩放融合，通过预热机制针对 Qwen3.8 和 QSA 分块预填充开销进行优化。AMD DSpark 针对低并发 MI355X 场景，在图内验证头钩子和批量解码轮复制方面进行了优化。

AMD DSV4.1 SwiGLU MXFP8 Prefill 内核使用 Indexer top-k 和 MXFP8 量化内核以提升预填充吞吐量。AMD DP MoE MXFP8 在全收集前对路由的 MXFP8 行进行聚集，将有效载荷减半并消除重复计算。NPU Shared-Expert Fusion 建立了跨所有 A2A 后端的Ascend 门控合同，路由专家附加共享列。NPU 量化 KPool 索引缓存为 INT8 提供每行 FP16 缩放支持。

MiniMax-M3 Vision Patch Embedding 采用 Conv3dLayer 路径以避免动态补丁数量的 MIOpen 算法缓存抖动。Goodput SLO Metrics 添加了新的 `sglang:num_good_requests_total` 计数器和 `--goodput-slo` 标志用于延迟 SLO 跟踪。

dLLM（Block Diffusion）Serving 从 #14199 继续推进，全序列模型获得基线兼容性，优先修复崩溃和错误结果。Physical AI/Robotics Serving 建立统一堆栈，支持 SGLang Diffusion 的 multimodal_gen、miles_diffusion 和 miles，用于 dVLA、WAM 和交互式世界模型。AMD Q4 2026 Roadmap 包括 Helios 机架规模、MI45x、Ryzen AI Halo 等。

稳定性方面存在多个关键问题：多tokenizer模式下的跨客户端token泄露、flex_attention滑动窗口大小处理不当、Gemma4推理解析器回复处理异常、CUDA图批大小列表为空时的错误处理不明确，以及Baichuan2-13B-Base模型的ALiBi机制存在缺陷。

此外还有FlashInfer MLA预填充在特定张量形状下崩溃、flash_attn供应商依赖版本落后于上游、ModelOpt NVFP4 MoE在预热阶段崩溃、AMD MLA注意力内核在ragged批次处理中产生NaN，以及chunked-prefill与spec解码组合导致的饥饿问题。已修复的问题包括Grayscale JPEG解码异常、int64候选token的自适应步骤处理和Qwen3.5文本MIS MRoPE位置同步。

现在需要评估关键风险：多tokenizer模式存在token泄露漏洞，生产环境中应避免使用；flex_attention的滑动窗口在Gemma-3上会产生无声的输出损坏；Nemotron Decision 8B已升级为首要支持模型，可通过`/v1/systemone`或`/v1/decisions`端点访问；Goodput SLO追踪现已内置于平台中。

NPU支持正在快速发展，Kimi K3.1、量化KV缓存和共享专家融合都在快速迭代；MI355X上的FLUX.3 VAE性能提升至3-4倍，DeepSeek-V4.1预填充内核和验证头也已上线，可考虑用于扩散和MoE工作负载；CI虽然存在不稳定性但整体运行稳定，0个崩溃18个不稳定；如遇LSE/oaccum溢出问题可能需要手动同步FlashInfer。

消化器数据来源于2026-12-01的sgl-project/sglang GitHub，所有关联的问题和PR都可在`https://github.com/sgl-project/sglang/...`点击查看。现在开始逐步翻译整个文档，确保使用自然的中文技术术语而非逐字翻译。
</think>


# SGLang 每日简报 — 2026-12-01

## 1. 今日要点

SGLang 社区近期重点集中在多后端加固：AMD 侧（DeepSeek-V4.1 DSpark 性能钩子、SwiGLU MXFP8 内核、FLUX.3 VAE 解码 BF16 分片）和 Ascend/NPU 侧（Kimi K3.1 解码上下文并行、共享专家融合、量化 KPool 索引缓存）均有大量 PR 活动。与此同时，不稳定的 CI 仍是评论量最高的话题（#42752 有 320+ 条评论），今日还出现了多个正确性问题，包括 Gemma4 推理解析器回归和 flex_attention 滑动窗口塌陷。

---

## 2. 发布与 Breaking Changes

过去 24 小时内无标签发布。

> **注意：** CI 追踪器（#17050）显示 `main` 分支当前有 0 个 broken 测试、18 个 flaky 测试（截至 2026-12-01 10:26 UTC）。使用 nightly 构建的用户应预期偶发失败。

---

## 3. 新模型与硬件支持

| 项目 | 详情 | 链接 |
|------|---------|-------|
| **Nemotron Decision 8B** | 通过 `/v1/systemone` 和 `/v1/decisions` 接口支持 BF16 和 NVFP4；LoRA 支持在配套 PR #51365 中 | [#51364](https://github.com/sgl-project/sglang/pull/51364) |
| **Kimi K3.1**（Ascend NPU）| 启用解码上下文并行；Scored Lightning Indexer 绑定用于 Index-K 分片 | [#51689](https://github.com/sgl-project/sglang/pull/51689) |
| **Cambricon MLU 后端** | 已提交路线图；正在评估 MLU 加速器后端支持 | [#45615](https://github.com/sgl-project/sglang/issues/45615) |
| **Intel XPU + LES** | RFC 提出 Lookahead Expert Scheduling 和 SSD 分层，用于 iGPU 单卡 MoE 卸载 | [#46520](https://github.com/sgl-project/sglang/issues/46520) |
| **cuDNN Attention Backend** | 长期工作项；目标接入 NVIDIA 维护的 cuDNN 分页注意力 API | [#2272](https://github.com/sgl-project/sglang/issues/2272) |

---

## 4. 性能与优化

### 已合并 / 审核中

- **AMD MI355X 上的 FLUX.3 VAE 解码** — Sharded GroupNorm + attention，BF16 解码：在 8× MI355X、2048×2048 分辨率、单个请求总耗时 4.26s 的条件下达到 **364 ms → 约 <100 ms**。([#54411](https://github.com/sgl-project/sglang/pull/54411))
- **QSA Direct Paged FP8 Prefill** — 批元数据缓存、MQA scale fusion、prefill 预热，目标为 Qwen3.8 / QSA chunked-prefill 开销优化。([#53258](https://github.com/sgl-project/sglang/pull/53258))
- **AMD DSpark（DeepSeek-V4.1）** — 图内 verify head 钩子 + 批量解码轮复制，针对 MI355X 低并发场景优化。([#53528](https://github.com/sgl-project/sglang/pull/53528))
- **AMD DSV4.1 SwiGLU MXFP8 Prefill Kernels** — Indexer top-k、MXFP8 量化内核，目标提升 prefill 吞吐。([#53023](https://github.com/sgl-project/sglang/pull/53023))
- **AMD DP MoE MXFP8** — 在 all-gather 前 gather 路由后的 MXFP8 行，减半 payload 并消除重复计算。([#51269](https://github.com/sgl-project/sglang/pull/51269))
- **NPU Shared-Expert Fusion** — Ascend gate 返回路由 expert 时附加共享列；PR 建立了跨所有 A2A 后端的协议契约。([#49341](https://github.com/sgl-project/sglang/pull/49341))
- **NPU Quantized KPool Index Cache** — INT8（每行 FP16 scale）和 FP8（每行 FP32 + Hadamard 旋转）KPool 索引缓存 + HiCache，面向 Ascend/GLM-5.3-Flash。([#53662](https://github.com/sgl-project/sglang/pull/53662))
- **MiniMax-M3 Vision Patch Embedding** — 在 ROCm 上使用 Conv3dLayer 路径，避免动态 patch 数量导致的 MIOpen 算法缓存抖动。([#54357](https://github.com/sgl-project/sglang/pull/54357))
- **Goodput SLO Metrics** — 新增 `sglang:num_good_requests_total` 计数器和 `--goodput-slo` 参数，用于延迟 SLO 追踪。([#45643](https://github.com/sgl-project/sglang/pull/45643))

### 活跃路线图

- **dLLM（Block Diffusion）Serving** — 接续 #14199；全序列模型获得基线兼容性；优先修复崩溃和错误结果问题。([#39499](https://github.com/sgl-project/sglang/issues/39499))
- **Physical AI / 机器人 Serving** — 统一 SGLang Diffusion（`multimodal_gen`）、`miles_diffusion`、`miles` 技术栈，覆盖 dVLA、WAM 和交互式世界模型。([#53203](https://github.com/sgl-project/sglang/issues/53203))
- **AMD Q4 2026 路线图** — Helios 机架规模、MI45x（gfx1250）、Ryzen AI Halo（gfx1151/1152）、单核调度。([#46462](https://github.com/sgl-project/sglang/issues/46462))

---

## 5. 稳定性与回归问题

按严重程度排序：

| 严重程度 | Issue | 概述 | 状态 |
|----------|-------|---------|--------|
| 🔴 **高** | [#49903](https://github.com/sgl-project/sglang/issues/49903) | 多 tokenizer 模式下**跨客户端 token 泄露**——重复的 `rid` 状态合并导致 | OPEN |
| 🔴 **高** | [#54291](https://github.com/sgl-project/sglang/issues/54291) | **flex_attention 静默忽略 `sliding_window_size`** — 超过窗口后输出塌陷（Gemma-3） | OPEN |
| 🔴 **高** | [#54358](https://github.com/sgl-project/sglang/issues/54358) | **Gemma4 推理解析器** — 不带 `<|channel>` 的回复被完整返回为 `reasoning_content`；工具调用未解析 | OPEN |
| 🟡 **中** | [#54287](https://github.com/sgl-project/sglang/issues/54287) | 空 decode CUDA graph batch-size 列表在参数解析阶段抛出无意义的 `max()` 错误 | OPEN |
| 🟡 **中** | [#54290](https://github.com/sgl-project/sglang/issues/54290) | **Baichuan2-13B-Base 在 CUDA 默认注意力选择下静默丢失 ALiBi** | OPEN |
| 🟡 **中** | [#54350](https://github.com/sgl-project/sglang/issues/54350) | FlashInfer MLA prefill 在零宽 `q_rope` 且 GLM-5.3-Flash 在 SM89 上运行时崩溃 | OPEN |
| 🟡 **中** | [#54052](https://github.com/sgl-project/sglang/issues/54052) | vendored flash_attn 落后上游：缺少 #3169 的 32 位 LSE/oaccum offsets 和 #3173 的 `_clamp_local_window` | OPEN |
| 🟡 **中** | [#48108](https://github.com/sgl-project/sglang/issues/48108) | ModelOpt NVFP4 MoE 在 warmup 时因 `AttributeError 'g1_scale_c'` 在 Blackwell 上崩溃 | OPEN |
| 🟢 **已修复** | [#48967](https://github.com/sgl-project/sglang/issues/48967) | AMD decode attention MLA 形状 Triton 在 ragged batch 上返回 NaN（gfx1151） | CLOSED |
| 🟢 **已修复** | [#32549](https://github.com/sgl-project/sglang/issues/32549) | chunked-prefill + spec decode 组合下 decode 饿死到约每 24 秒 1 个 batch | CLOSED（inactive） |
| 🟢 **已修复** | [#53327](https://github.com/sgl-project/sglang/issues/53327) | nvJPEG 解码灰度 JPEG 保持 1 通道导致 Gemma-4 scheduler 崩溃 | CLOSED |

> **已有修复 PR：** #53285 修复了 speculative verify 中 `adaptive steps=0` 时的 int64 candidates 问题；#46755 同步了 Qwen3.5 text MIS MRoPE 位置；#52755 改进了 HiCache/Mooncake warmup 错误提示。

---

## 6. 对应用开发者的影响

| 要点 | 说明 |
|----------|--------|
| **不要在生产环境使用多 tokenizer 模式** | 多 tokenizer 设置下的 token 泄露 bug（#49903）仍未修复；在该问题修复前，避免多租户 per-user tokenizer 配置。 |
| **在 Gemma-3 上避免 flex_attention 与 `sliding_window_size` 组合使用** | 输出损坏是静默的——建议在应用层实现验证，或固定使用 FlashInfer/causal attention 路径。 |
| **Nemotron Decision 8B 现为一级支持模型** | 使用 `/v1/systemone` 或 `/v1/decisions` 接口；LoRA 支持在配套 PR（#51365）中。 |
| **Goodput SLO 追踪现已原生支持** | 设置 `--goodput-slo` 并查询 `/metrics` 中的 `sglang:num_good_requests_total`——无需再手动关联直方图数据。 |
| **NPU（Ascend）支持快速成熟** | Kimi K3.1、量化 KV 缓存和共享专家融合均在推进中；在 Ascend 硬件上的团队可评估 NPU nightly 版本。 |
| **AMD MI355X 性能持续提升** | FLUX.3 VAE 解码经过分片/BF16 优化后提速 3–4 倍；DeepSeek-V4.1 prefill 内核和 verify heads 正在落地——考虑将 AMD 用于 diffusion 和 MoE 工作负载。 |
| **CI 不稳定但整体稳定** | `main` 分支有 0 个 broken、18 个 flaky——如果 PR 遇到 CI 失败，先参考 #42752 排查，不要急于归咎于自身改动。 |
| **vendored flash_attn 可能需要手动同步** | 如遇到 infllm_v2 上的 LSE/oaccum 溢出或窗口 clamp 问题，在上游 #3169/#3173 合入 SGLang 之前可能需要手动 pin FlashInfer。 |

---

*本简报数据来源为 sgl-project/sglang GitHub 仓库，截至 2026-12-01。所有关联的 issue 和 PR 均可通过 `https://github.com/sgl-project/sglang/...` 点击访问。*

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

<think>The user wants me to translate the technical digest from English to Simplified Chinese. Let me translate this carefully, following the rules provided:

1. Output ONLY the translation - no preamble, no explanation, no markdown fences
2. Preserve the Markdown structure exactly
3. Keep URLs, links, numbers, dates verbatim
4. Keep project names, repository slugs, usernames, version tags, file paths, API/config identifiers in original form
5. Use natural technical Chinese, like a Chinese developer newsletter

Let me translate section by section:

**Title**: llama.cpp Digest — 2026-12-01
→ llama.cpp 技术速报 — 2026-12-01

**Section 1: Today's Highlights**
llama.cpp land continues active multi-backend work → llama.cpp 持续推进多后端工作
Vulkan gains a GDN (Gated Delta Net) replay pipeline split → Vulkan 新增 GDN（Gated Delta Net）replay 流水线拆分
SYCL receives matching GDN replay support → SYCL 同步获得 GDN replay 支持
On the backend performance front → 在后端性能方面
Hexagon online FWHT-32/Quant Scales path → Hexagon 在线 FWHT-32/Quant Scales 路径
Three regressions → 三个回归问题

**Section 2: Releases & Breaking Changes**
No new tagged releases today → 今日无新标签版本
The `b12894` build hash includes... → build hash `b12894` 包含...

**Section 3: New Model & Hardware Support**
Table translation...
"New conversion" → "新增转换"
"Baidu/Unlimited-SVG (MoE ~3.3B total / ~0.5B active, DeepSeek-OCR-derived multimodal SVG redrawer)" → "百度/Unlimited-SVG（MoE，总参约 3.3B / 激活参约 0.5B，基于 DeepSeek-OCR 的多模态 SVG 重绘模型）"


"New model support" → "新增模型支持"
"Quantization" → "量化支持"
"Vulkan GDN Replay" → "Vulkan GDN Replay"
"hex" → "新增模型支持"

I'll continue translating the performance and optimization sections, focusing on nuanced Chinese technical terminology. The translation will maintain the precise technical language while adapting to natural Chinese expression. Key areas include backend optimizations, hardware-specific improvements, and performance enhancements across different GPU architectures.

The performance table highlights strategic optimizations across various hardware platforms. Notable improvements include targeted optimizations for Vulkan, CUDA, and Metal backends, with a significant 43% aggregate throughput gain on AMD RX 9070 XT. Backend-specific enhancements cover memory management, quantization, and specialized hardware acceleration techniques.

Stability and regression tracking reveals critical backend challenges. High-priority issues span Vulkan and SYCL backends, with significant performance degradation and device compatibility concerns. Specific problems include potential device loss, performance drops, and multi-token processing slowdowns across different hardware generations.

For application developers, key recommendations focus on strategic backend selection. Vulkan AMD RDNA2/3/4 users should await resolution of a Flash Attention bottleneck. Intel Arc B580 SYCL users should avoid production deployments until critical launch and performance issues are fully addressed.

Emerging optimization opportunities include thread count management, MoE cache group splitting for memory-constrained environments, and in-flight speculative decoding improvements that promise meaningful latency reductions. A recent Jinja template bug fix is also available for template users relying on advanced string indexing techniques.
</think>


# llama.cpp 技术速报 — 2026-12-01

## 1. 今日要闻

llama.cpp 多后端工作持续推进：Vulkan 新增 GDN（Gated Delta Net）replay 流水线拆分并修复了大偏移 ROLL 操作的问题，SYCL 同步获得对应的 GDN replay 支持。在后端性能方面，Vulkan CONV_2D/3D 优化通道和 Hexagon 在线 FWHT-32/Quant Scales 路径值得关注。三个回归问题（Gemini 4 QAT Vulkan、Nemotron 3.5 Bolt Vulkan prefill、Intel Arc B580 内存回归）仍在跟踪中。

## 2. 版本与变更

今日无新标签版本发布。`b12894` build hash 包含了 Vulkan 大偏移 ROLL 修复，是当前的最新提交。

- **b12894** — [Vulkan: fix large ROLL shifts (#32876)](https://github.com/ggml-org/llama.cpp/pull/32876)
- **b12893** — [webgpu: split the GDN replay into a separate pipeline (#33289)](https://github.com/ggml-org/llama.cpp/pull/33289)

## 3. 新模型与硬件支持

| 类别 | 详情 | PR / Commit |
|---|---|---|
| **新增转换** | 百度/Unlimited-SVG（MoE，总参约 3.3B / 激活参约 0.5B，基于 DeepSeek-OCR 的多模态 SVG 重绘模型） | [#33436](https://github.com/ggml-org/llama.cpp/pull/33436) |
| **新增模型支持** | Apertus v1.5（8B & 70B 文本版） | [#32880](https://github.com/ggml-org/llama.cpp/pull/32880) |
| **新增模型支持** | Spark 2.5 DSpark draft | [#31372](https://github.com/ggml-org/llama.cpp/pull/31372) |
| **量化支持** | Prism PQ2_0（type 142）/ PTQ1_0（type 143）— 功能请求已提交 | [#29058](https://github.com/ggml-org/llama.cpp/issues/29058) |
| **SYCL 后端** | 新增 GDN Replay 支持 | [b12887](https://github.com/ggml-org/llama.cpp/compare/b12886...b12887) |
| **Hexagon 后端** | 在线 FWHT-32 旋转 + F8_E4M3 + 将 RMS norm 融合到 matmul 中 | [b12870](https://github.com/ggml-org/llama.cpp/compare/b12869...b12870) |

## 4. 性能与优化

| 领域 | 变更 | 影响 | PR |
|---|---|---|---|
| **CUDA (kv_rows)** | 优化 f16 转换，仅处理实际使用的 K/V 数据 | 减少对未使用槽位的冗余转换 | [#33427](https://github.com/ggml-org/llama.cpp/pull/33427) |
| **Vulkan CONV_2D/3D** | 提升扩散类视觉模型的性能 | 视觉模型吞吐量改善 | [b12868](https://github.com/ggml-org/llama.cpp/compare/b12867...b12868) |
| **Vulkan Adreno (Q4_0)** | 使用 `VK_QCOM_cooperative_matrix_conversion` 扩展的 TiledK-first 激活布局 | Qualcomm GPU 新 matmul 路径 | [#33390](https://github.com/ggml-org/llama.cpp/pull/33390) |
| **Vulkan FlashAttention** | 对超过 tile 行数的 GQA 批次启用 split-K | 提升 GQA 利用率 | [#32097](https://github.com/ggml-org/llama.cpp/pull/32097) |
| **Vulkan mul_mat_vecq** | 将 K-quants 去量化提到列循环外 | RX 9070 XT @ np=8 实测聚合吞吐 +43% | [#31022](https://github.com/ggml-org/llama.cpp/pull/31022) |
| **Metal MoE** | 修复跳过 MoE 槽位时权重缩放偏移问题（避免 `0 * +inf` → NaN） | 正确性与稳定性 | [#33430](https://github.com/ggml-org/llama.cpp/pull/33430) |
| **Qwen4exp PLE conv** | 移除冗余 `ggml_cont`；将 `n_seqs` 折叠到 channel 轴 | 图简化，可能提速 | [#33380](https://github.com/ggml-org/llama.cpp/pull/33380) |
| **Mamba-2 SSM (RVV)** | 在 SSM scan 中跨行复用 B/C | 减少冗余加载和 `vsetvl` 调用 | [#33435](https://github.com/ggml-org/llama.cpp/pull/33435) |
| **HIP RDNA2 MoE** | 为 64+ expert 的 MUL_MAT_ID 添加 token-chunked MMVQ | AMD 上更好地支持稀疏 MoE | [#33434](https://github.com/ggml-org/llama.cpp/pull/33434) |

## 5. 稳定性与回归问题

按评论活跃度/严重程度排序：

| # | 问题 | 后端 | 严重程度 | 状态 | 修复 PR |
|---|---|---|---|---|---|
| [1](#27638) | Flash Attention 回退到 SCALAR 路径 → O(N²) PP 性能下降 + 设备丢失 | Vulkan/ANV | **高** — 设备丢失 | 已关闭（未合并修复） | — |
| [2](#33369) | ~6.2 GiB 权重驻留在 CPU buffer 中，尽管设置了 `-ngl 99`；自 #28898 以来 prompt 处理慢 5 倍 | Vulkan | **高** | 待处理 | — |
| [3](#33246) | Gemma 4 QAT：自 #28898 以来 prefill 下降约 60%，decode 下降约 37% | Vulkan | **高** | 已关闭 | — |
| [4](#33249) | Nemotron 3.5 Bolt 74B A9B 在 RX 7900 XTX 上的 prefill 回归 | Vulkan | **高** | 已关闭 | — |
| [5](#30301) | SYCL RMS_NORM 在 Arc Pro B60 上报 `UR_RESULT_ERROR_UNSUPPORTED_FEATURE` | SYCL | **中** | 待处理 | — |
| [6](#28384) | test-backend-ops 失败：CONV_2D、CPY、ROLL、FLASH_ATTN_EXT | SYCL | **中** | 待处理 | — |
| [7](#33084) | SYCL 多 token 处理在 ~1.0.0-dev 后慢了 2× | SYCL | **中** | 待处理 | — |
| [8](#3957) | GGUF 端序无法自描述 — 长期存在的设计缺陷 | Core | **功能增强** | 待处理 | — |

## 6. 应用开发者须知

1. **AMD RDNA2/3/4 Vulkan 用户**：Flash Attention 瓶颈问题（#30832）仍未解决。在 strict shmem bypass 合入之前，运行大上下文模型时性能可能不理想。

2. **Intel Arc B580 SYCL 用户**：在 RMS_NORM 启动失败（#30301）和 FFN 融合性能下降（#30478）修复之前，生产环境建议避免使用 SYCL 构建。

3. **混合 CPU（Arrow Lake、Lunar Lake）部署**：高核心数 CPU 在未启用 SMT 的情况下，默认线程数仍限制为 4（#28625）。在修复合入前，请显式传入 `-t <core_count>`。

4. **MoE 模型运营商**：MoE 缓存组拆分 PR（#33296）使得可以加载之前在内存受限设备上因单层缓存 bank 过大而失败的模型。

5. **投机解码**：自适应节点选择（#33429）和 ngram 后缀草稿（#33352）正在推进中；采用这些方案有望为延迟敏感的 agent 带来显著延迟降低。

6. **Jinja 模板用户**：负索引字符串 bug 已在 b12867 中修复 — 若你依赖使用 `str[-N]` 模式的模板逻辑，请更新版本。

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

<think>We need to output a translation of the above English technical report into Simplified Chinese. The user wants a translation, preserving the markdown structure. The translation should be natural Chinese technical language, not a literal word-for-word translation.

We need to be careful about:

- Preserve headings, tables, lists, blockquotes, bold/italic, horizontal rules, emoji. Since the original content includes Chinese characters? It does not. It's English. We'll translate to Chinese.

- Keep URLs, link targets, link text (issue numbers, etc.) unchanged.

- Keep project names, repository slugs, usernames, version tags, file paths, API/config identifiers unchanged. So things like "ollama", "GLM-4.7-flash", "Ollama 0.4.17", etc. Must be preserved.

- Use natural technical Chinese. Use Chinese punctuation (full-width punctuation) as appropriate, but we can also keep English punctuation where needed. The guidelines: "Use natural technical Chinese, the register of a Chinese developer newsletter — not a literal word-for-word rendering."

We need to translate the English text into Chinese. The structure includes headings, bullet lists, tables.

We should preserve the table formatting: e.g., Markdown tables with three columns (Item, Detail, Link). The header row and alignment row need to be preserved. Also preserve list formatting.

We must ensure the Chinese text is appropriate, but keep English code and IDs.

We need to be careful with line breaks: preserve line breaks between sections.

We should preserve the footnotes with link definitions at the end.

One nuance: In the Chinese translation, we need to translate headings like "Today's Highlights" to something like "今日要点". Similarly "Releases & Breaking Changes" to "版本发布与破坏性变更". "New Model & Hardware Support" to "新模型与硬件支持". "Performance & Optimization" to "性能与优化". "Stability & Regressions" to "稳定性与回归问题". "What This Means for Application Developers" to "对应用开发者的影响". We need to keep consistent Chinese punctuation.

We must ensure we translate the bullet points and table content. For the bullet points with PR numbers and descriptions, we need to translate the description while preserving the PR numbers and links.

We also need to preserve the link definitions at the end: we need to keep them in English? Probably we need to keep the URLs and link text unchanged.

The translation must be in Simplified Chinese (as specified). Keep everything else unchanged.

We must not include any extra text. Just the translation.

Thus the final output will be a Markdown document with Chinese headings, Chinese bullet points, Chinese table content.

We need to carefully translate each sentence.

Let's go through each section and translate.

We'll use Chinese punctuation: "：" for colon after headings? Actually Chinese headings often don't have colon. Keep the same heading structure.

The headings are like "### 1. Today's Highlights". We'll translate to "### 1. 今日要点". For sections, we need to translate "## 2. Releases & Breaking Changes" to "## 2. 版本发布与破坏性变更". "## 3. New Model & Hardware Support" -> "## 3. 新模型与硬件支持". "## 4. Performance & Optimization" -> "## 4. 性能与优化". "## 5. Stability & Regressions" -> "## 5. 稳定性与回归问题". "## 6. What This Means for Application Developers" -> "## 6. 对应用开发者的影响".

Now for the bullet points, we translate each English phrase into Chinese, preserving the English technical terms and identifiers. For example:

- **Memory regressions surface**: Ollama 0.4.17 reintroduced an out‑of‑memory issue for models that loaded cleanly under 0.40.15, and the 4.19 release fails to start `glm-4.7-flash:latest` with an unknown‑architecture error.

We translate to: "**内存回退问题**：Ollama 0.4.17 重新引入了内存溢出问题，导致在 0.40.15 版本下能正常加载的模型现在失败，同时 4.19 版本在启动 `glm-4.7-flash:latest` 时因未知模型架构而报错。"

- **MLX runner gets a batch of optimizations**: New PRs add proper stop‑sequence handling, persistent conversation caches, smarter eviction, and Metal‑accelerated batched‑verification, improving Apple‑Silicon workloads.

Translate: "**MLX Runner 获得批量优化**：多个 PR 新增了正确的停止序列处理、持久化对话缓存、智能驱逐以及 Metal 加速的批量验证，提升了 Apple Silicon 工作负载的性能。"

- **VRAM accounting & GPU‑splitting fixes land**: The CUDA/ROCm backend now reports GPU memory more accurately, enabling better multi‑GPU scheduling.

Translate: "**VRAM 计量与 GPU 分割修复落地**：CUDA/ROCm 后端现在能更准确地报告 GPU 内存，从而实现更好的多 GPU 调度。"

Now the tables.

First table: "Releases & Breaking Changes". The header row: "| Item | Detail | Link |". Keep unchanged. The rows:

- **No new releases** in the last 24 h – we need to translate "No new releases in the last 24h". Chinese: "过去 24 小时内无新版本发布". Keep link cell as "–".

- **Breaking change** – `glm-4.7-flash:latest` incompatible with 4.19 – Chinese: "破坏性变更 – `glm-4.7-flash:latest` 与 4.19 不兼容". The detail column: "Model fails to load with “unknown model architecture”. Avoid upgrading until a fix is available." Chinese: "模型加载失败，报错“未知模型架构”。请暂缓升级，等待修复。"

- **Breaking change** – OOM regression in 0.4.17 – Chinese: "破坏性变更 – 0.4.17 中的内存溢出回归". Detail: "Models that worked under 0.40.15 now hit out‑of‑memory errors." Chinese: "在 0.40.15 版本下能正常工作的模型现在会出现内存溢出错误。"

Now the table for "New Model & Hardware Support". Header: "| Area | What’s new | Link |". Rows:

- **Model request**: Proposal to add **Mistral Multimodal Embed 1B (Clipstral)** – Apache‑2.0, 1.24 B dual‑encoder for text/image/video embedding. Chinese: "模型请求：提议添加 **Mistral Multimodal Embed 1B (Clipstral)** – Apache‑2.0，1.24 B 双编码器，用于文本/图像/视频嵌入。"

- **Hybrid‑Qwen support**: KV‑cache estimator for `qwen35`, `qwen35moe`, `qwen3next` → better memory planning on CUDA/ROCm. Chinese: "混合 Qwen 支持：为 `qwen35`、`qwen35moe`、`qwen3next` 提供 KV 缓存估算器，以在 CUDA/ROCm 上实现更好的内存规划。"

- **VRAM / GPU‑splitting**: Fixes VRAM accounting and GPU‑splitting logic for multi‑GPU CUDA/ROCm workloads. Chinese: "VRAM / GPU 分割：修复了多 GPU CUDA/ROCm 工作负载的 VRAM 计量和 GPU 分割逻辑。"

- **Metal (Apple Silicon)**: Speed‑up for batched Inkling target verification on Metal (NVFP4/MXFP8 expert routing). Chinese: "Metal（Apple Silicon）：在 Metal 上加速批量 Inkling 目标验证（NVFP4/MXFP8 专家路由）。"

- **MLX runner**: Honor stop sequences, persist inactive conversation caches, smarter eviction, configurable cache‑hard‑limit (requested). Chinese: "MLX Runner：支持停止序列、持久化非活跃对话缓存、智能驱逐、可配置的缓存硬限制（已请求）。"

Now the "Performance & Optimization" table. Header: "| PR | Impact | Link |". Rows:

- **KV‑cache estimation for hybrid Qwen** – reduces unnecessary model eviction by accounting for recurrent block layers. Chinese: "为混合 Qwen 提供 KV 缓存估算 – 通过考虑循环块层来减少不必要的模型驱逐。"

- **VRAM accounting & GPU‑splitting fix** – accurate memory reporting, improved multi‑GPU load distribution. Chinese: "VRAM 计量与 GPU 分割修复 – 更准确的内存报告，提升多 GPU 负载分配。"

- **MLX runner: honor stop sequences** – generation now stops at the first stop string. Chinese: "MLX Runner：遵守停止序列 – 生成现在在首次出现停止字符串时即停止。"

- **MLX runner: exclude persistent cache growth from snapshotWorkspace** – checks `pendingHistoryBytes` against `ramTarget`. Chinese: "MLX Runner：在 snapshotWorkspace 中排除持久缓存增长 – 用 `pendingHistoryBytes` 与 `ramTarget` 对比。"

- **MLX runner: persist inactive conversation caches** – saves/restores checkpoints across memory reclaim or model switch. Chinese: "MLX Runner：持久化非活跃对话缓存 – 在内存回收或模型切换时保存/恢复检查点。"

- **MLX runner: stabilize cache & decoder unit tests** – removes fixed deadlines, isolates memory‑pressure effects. Chinese: "MLX Runner：稳定化缓存和译码器单元测试 – 移除固定超时，隔离内存压力影响。"

- **Progressive Qwen tool‑call argument streaming** – opt‑in `stream_tool_calls` on `/api/chat`. Chinese: "渐进式 Qwen 工具调用参数流式处理 – 在 `/api/chat` 上可选开启 `stream_tool_calls`。"

- **Metal: batched Inkling target verification** – reuse expert‑route metadata, shared NVFP4 plan, tiled MXFP8 dispatch. Chinese: "Metal：批量 Inkling 目标验证 – 重用专家路由元数据、共享 NVFP4 计划、分块 MXFP8 分发。"

- **Gemma 4 parser fixes** – return error on malformed tool calls, repair missing `}` in arrays. Chinese: "Gemma 4 解析器修复 – 对格式错误的工具调用返回错误，修复数组中缺失的 `}`。"

- **LFM2 tool‑list rendering** – duplicates system prompt per tool (performance bug). Chinese: "LFM2 工具列表渲染 – 为每个工具重复系统提示（性能 bug）。"

- **Update chat‑completions compatibility matrix** – clarifies log‑prob & keep_alive support. Chinese: "更新 chat‑completions 兼容性矩阵 – 明确 log‑prob 与 keep_alive 支持情况。"

- **CLI improvements** – `ollama --version` stays local when server unreachable, show model workflow in help. Chinese: "CLI 改进 – `ollama --version` 在服务器不可达时保持本地输出，帮助信息中展示模型工作流。"

- **Docs updates** – Cloud Messages API key auth, systemd setup corrections. Chinese: "文档更新 – Cloud Messages API 密钥认证、systemd 配置修正。"

- **Launch: respect `PI_CODING_AGENT_DIR` for Pi** – aligns Ollama config with Pi’s active directory. Chinese: "启动：尊重 Pi 的 `PI_CODING_AGENT_DIR` – 使 Ollama 配置与 Pi 的活动目录对齐。"

Now the "Stability & Regressions" table. Header: "| Severity | Issue | Status / Fix PR | Link |". Rows:

- **Critical** | OOM regression in 0.4.17 – models fail to load that worked under 0.40.15. | Investigating; no fix PR yet. | [#19851][issue-19851] | Chinese: "严重 | 0.4.17 中的内存溢出回归 – 在 0.40.15 版本下能正常加载的模型现在失败。 | 正在调查中，暂无修复 PR。"

- **Critical** | `glm-4.7-flash:latest` crashes on 4.19 (“unknown model architecture”). | Investigating; no fix PR yet. | [#20047][issue-20047] | Chinese: "严重 | `glm-4.7-flash:latest` 在 4.19 上崩溃（“未知模型架构”）。 | 正在调查中，暂无修复 PR。"

- **High** | MLX runner over‑evicts saved history on macOS – only first 8191 tokens retained despite free memory. | PR [#19964][pr-19964] addresses eviction logic; further validation in [#19962][issue-19962]. | Chinese: "高 | MLX Runner 在 macOS 上过度驱逐已保存的历史 – 尽管有空闲内存，仍仅保留前 8191 个 token。 | PR [#19964] 修复了驱逐逻辑；进一步验证见 [#19962]。"

- **High** | LFM2 renderer duplicates system prompt per tool – O(n²) copying with many tools. | Reported in [#20065][issue-20065]; no fix PR yet. | Chinese: "高 | LFM2 渲染器为每个工具重复系统提示 – 工具数量多时为 O(n²) 复制。 | 已在 [#20065] 报告，暂无修复 PR。"

- **Medium** | Context‑window lookup fails for model references ending in `:latest:local`. | Reported in [#20021][issue-20021]; fix under review. | Chinese: "中 | 对以 `:latest:local` 结尾的模型引用进行上下文窗口查找时失败。 | 已在 [#20021] 报告，修复正在审查中。"

- **Medium** | macOS UI: Claude Code “Connect” button persists after restart; missing model selector. | Reported in [#19836][issue-19836]; low‑impact UI issue. | Chinese: "中 | macOS UI：Claude Code “Connect” 按钮在重启后仍然保持；缺少模型选择器。 | 已在 [#19836] 报告，为低影响 UI 问题。"

- **Low** | Gemma 4 parser silently drops malformed tool calls. | Fixed by [#20046][pr-20046] & [#20049][pr-20049] (merged). | Chinese: "低 | Gemma 4 解析器静默丢弃格式错误的工具调用。 | 已通过 [#20046] 与 [#20049] 合并修复。"

- **Low** | MLX runner test race (`TestAdmissionReclaimsIdleHistory`) – intermittent failure on macOS CI. | Fixed by [#20052][pr-20052] (merged). | Chinese: "低 | MLX Runner 测试竞争条件（`TestAdmissionReclaimsIdleHistory`）– 在 macOS CI 上偶发失败。 | 已通过 [#20052] 合并修复。"

- **Low** | Request for configurable hard limit on MLX cache memory (darwin). | Feature request in [#20041][issue-20041]; not yet implemented. | Chinese: "低 | 请求在 MLX 缓存内存上设置可配置硬限制（darwin）。 | 已在 [#20041] 提出功能请求，尚未实现。"

- **Low** | Linux auto‑update request. | Not a bug, future feature request in [#13940][issue-13940]. | Chinese: "低 | Linux 自动更新请求。 | 非 bug，属未来功能请求，见 [#13940]。"

Now the "What This Means for Application Developers" section. It's a bullet list.

- **Avoid rolling to 0.4.17 or 4.19** if you depend on `glm-4.7-flash:latest` or large models that previously loaded under 0.40.15; watch for upcoming patches.

Chinese: "**暂缓升级至 0.4.17 或 4.19** – 如果您依赖 `glm-4.7-flash:latest` 或之前在 0.40.15 下能加载的大模型，请等待即将发布的补丁。"

- **On Apple Silicon**, the latest MLX runner changes improve memory handling, but the over‑eviction bug (#19962) can silently truncate conversation history – consider limiting context size or monitoring memory until the fix is merged.

Chinese: "**在 Apple Silicon 上**，最新的 MLX Runner 改动改善了内存管理，但过度驱逐 bug（#19962）可能导致对话历史被静默截断——在修复合并前，请考虑限制上下文大小或监控内存使用。"

- **Multi‑GPU CUDA/ROCm users** will see more accurate VRAM reporting and better model placement after #19632 lands, so scheduling decisions should become more reliable.

Chinese: "**多 GPU CUDA/ROCm 用户** 在 #19632 合并后将获得更准确的 VRAM 报告和更佳的模型放置，调度决策会更加可靠。"

- **Tool‑centric agents** (Qwen, Gemma 4) benefit from progressive argument streaming and improved parser error handling, reducing silent failures in production pipelines.

Chinese: "**以工具为中心的代理**（Qwen、Gemma 4）受益于渐进式参数流式处理和改进的解析器错误处理，生产流水线中的静默失败将减少。"

- **If you use many tools with the LFM2 renderer**, be aware of the O(n²) prompt‑copying regression (#20065); you may need to limit the number of declared tools or defer the upgrade until a fix is available.

Chinese: "**如果您在 LFM2 渲染器中使用大量工具**，请注意 O(n²) 提示复制的回归问题（#20065）；可能需要限制声明的工具数量或推迟升级，直至修复可用。"

- **Linux operators** can expect a future auto‑update mechanism, but it isn’t shipped yet – keep using your existing update workflow.

Chinese: "**Linux 运维人员** 可以期待未来的自动更新机制，但目前尚未上线——请继续使用现有的更新流程。"

Now the link definitions at the bottom need to be kept unchanged. They are in English, but we preserve them.

The output should be just the translated markdown document.

We must ensure we keep the correct bullet list markers (**, -, etc.) and table alignment rows (|---|). We need to preserve the three dashes row for tables.

Make sure the Chinese punctuation is used where appropriate, but keep numbers, IDs unchanged.

Now we need to assemble the translation.

Potential pitfalls:

- In tables, we must ensure there are no stray spaces causing alignment issues. The translation can have Chinese characters in the cells; that is fine.

- Keep the horizontal rule lines `---` as they are.

- Preserve the `**` bold markers for headings.

- Ensure each section heading has a blank line after it? In the original there is a blank line after each heading? The markdown shows blank line after each heading line. We'll preserve.

- The link definitions at the bottom: keep them unchanged.

Now proceed to produce the final answer.
</think>


## 1. 今日要点

- **内存回退问题**：Ollama 0.4.17 重新引入了内存溢出问题，导致在 0.40.15 版本下能正常加载的模型现在失败，同时 4.19 版本在启动 `glm-4.7-flash:latest` 时因未知模型架构而报错。  
- **MLX Runner 获得批量优化**：多个 PR 新增了正确的停止序列处理、持久化对话缓存、智能驱逐以及 Metal 加速的批量验证，提升了 Apple Silicon 工作负载的性能。  
- **VRAM 计量与 GPU 分割修复落地**：CUDA/ROCm 后端现在能更准确地报告 GPU 内存，从而实现更好的多 GPU 调度。

---

## 2. 版本发布与破坏性变更

| 项目 | 详情 | 链接 |
|------|------|------|
| **过去 24 小时内无新版本发布** | – | – |
| **破坏性变更** – `glm-4.7-flash:latest` 与 4.19 不兼容 | 模型加载失败，报错“未知模型架构”。请暂缓升级，等待修复。 | [#20047][issue-20047] |
| **破坏性变更** – 0.4.17 中的内存溢出回归 | 在 0.40.15 版本下能正常工作的模型现在会出现内存溢出错误。 | [#19851][issue-19851] |

---

## 3. 新模型与硬件支持

| 领域 | 新增内容 | 链接 |
|------|----------|------|
| **模型请求** | 提议添加 **Mistral Multimodal Embed 1B (Clipstral)** – Apache‑2.0，1.24 B 双编码器，用于文本/图像/视频嵌入。 | [#20040][issue-20040] |
| **混合 Qwen 支持** | 为 `qwen35`、`qwen35moe`、`qwen3next` 提供 KV 缓存估算器，以在 CUDA/ROCm 上实现更好的内存规划。 | [#20061][pr-20061] |
| **VRAM / GPU 分割** | 修复了多 GPU CUDA/ROCm 工作负载的 VRAM 计量和 GPU 分割逻辑。 | [#19632][pr-19632] |
| **Metal（Apple Silicon）** | 在 Metal 上加速批量 Inkling 目标验证（NVFP4/MXFP8 专家路由）。 | [#20016][pr-20016] |
| **MLX Runner** | 支持停止序列、持久化非活跃对话缓存、智能驱逐、可配置的缓存硬限制（已请求）。 | [#20051][pr-20051], [#19745][pr-19745], [#19964][pr-19964], [#20041][issue-20041] |

---

## 4. 性能与优化

| PR | 影响 | 链接 |
|----|------|------|
| **为混合 Qwen 提供 KV 缓存估算** – 通过考虑循环块层来减少不必要的模型驱逐。 | 更好内存规划，适用于 CUDA/ROCm。 | [#20061][pr-20061] |
| **VRAM 计量与 GPU 分割修复** – 更准确的内存报告，提升多 GPU 负载分配。 | 多 GPU 环境调度更可靠。 | [#19632][pr-19632] |
| **MLX Runner：遵守停止序列** – 生成现在在首次出现停止字符串时即停止。 | 输出更干净，无多余 token。 | [#20051][pr-20051] |
| **MLX Runner：在 snapshotWorkspace 中排除持久缓存增长** – 用 `pendingHistoryBytes` 与 `ramTarget` 对比。 | 防止对话历史被过度驱逐。 | [#19964][pr-19964] |
| **MLX Runner：持久化非活跃对话缓存** – 在内存回收或模型切换时保存/恢复检查点。 | 减少重新加载延迟。 | [#19745][pr-19745] |
| **MLX Runner：稳定化缓存和译码器单元测试** – 移除固定超时，隔离内存压力影响。 | CI 更可靠，性能表现更一致。 | [#20053][pr-20053] |
| **渐进式 Qwen 工具调用参数流式处理** – 在 `/api/chat` 上可选开启 `stream_tool_calls`。 | 工具调用感知流式延迟降低。 | [#17658][pr-17658] |
| **Metal：批量 Inkling 目标验证** – 重用专家路由元数据、共享 NVFP4 计划、分块 MXFP8 分发。 | Apple Silicon 吞吐提升。 | [#20016][pr-20016] |
| **Gemma 4 解析器修复** – 对格式错误的工具调用返回错误，修复数组中缺失的 `}`。 | 减少工具调用静默失败。 | [#20046][pr-20046], [#20049][pr-20049] |
| **LFM2 工具列表渲染** – 为每个工具重复系统提示（性能 bug）。 | 大量工具时出现 O(n²) 复制性能下降。 | [#20065][issue-20065] |
| **更新 chat‑completions 兼容性矩阵** – 明确 log‑prob 与 keep_alive 支持情况。 | 开发者对 API 能力有更清晰认知。 | [#20042][issue-20042] |
| **CLI 改进** – `ollama --version` 在服务器不可达时保持本地输出，帮助信息中展示模型工作流。 | 诊断更便捷，入门更友好。 | [#16716][pr-16716], [#20064][pr-20064] |
| **文档更新** – Cloud Messages API 密钥认证、systemd 配置修正。 | 减少配置错误。 | [#20063][pr-20063], [#20060][pr-20060] |
| **启动：尊重 Pi 的 `PI_CODING_AGENT_DIR`** – 使 Ollama 配置与 Pi 的活动目录对齐。 | Pi 集成更顺畅。 | [#20062][pr-20062] |

---

## 5. 稳定性与回归问题

| 严重性 | 问题 | 状态 / 修复 PR | 链接 |
|--------|------|----------------|------|
| **严重** | 0.4.17 中的内存溢出回归 – 在 0.40.15 版本下能正常加载的模型现在失败。 | 正在调查中，暂无修复 PR。 | [#19851][issue-19851] |
| **严重** | `glm-4.7-flash:latest` 在 4.19 上崩溃（“未知模型架构”）。 | 正在调查中，暂无修复 PR。 | [#20047][issue-20047] |
| **高** | MLX Runner 在 macOS 上过度驱逐已保存的历史 – 尽管有空闲内存，仍仅保留前 8191 个 token。 | PR [#19964] 修复了驱逐逻辑；进一步验证见 [#19962]。 | [#19964][pr-19964], [#19962][issue-19962] |
| **高** | LFM2 渲染器为每个工具重复系统提示 – 工具数量多时为 O(n²) 复制。 | 已在 [#20065] 报告，暂无修复 PR。 | [#20065][issue-20065] |
| **中** | 对以 `:latest:local` 结尾的模型引用进行上下文窗口查找时失败。 | 已在 [#20021] 报告，修复正在审查中。 | [#20021][issue-20021] |
| **中** | macOS UI：Claude Code “Connect” 按钮在重启后仍然保持；缺少模型选择器。 | 已在 [#19836] 报告，为低影响 UI 问题。 | [#19836][issue-19836] |
| **低** | Gemma 4 解析器静默丢弃格式错误的工具调用。 | 已通过 [#20046] 与 [#20049] 合并修复。 | [#20046][pr-20046], [#20049][pr-20049] |
| **低** | MLX Runner 测试竞争条件（`TestAdmissionReclaimsIdleHistory`）– 在 macOS CI 上偶发失败。 | 已通过 [#20052] 合并修复。 | [#20052][pr-20052] |
| **低** | 请求在 MLX 缓存内存上设置可配置硬限制（darwin）。 | 已在 [#20041] 提出功能请求，尚未实现。 | [#20041][issue-20041] |
| **低** | Linux 自动更新请求。 | 非 bug，属未来功能请求，见 [#13940]。 | [#13940][issue-13940] |

---

## 6. 对应用开发者的影响

- **暂缓升级至 0.4.17 或 4.19** – 如果您依赖 `glm-4.7-flash:latest` 或之前在 0.40.15 下能加载的大模型，请等待即将发布的补丁。  
- **在 Apple Silicon 上**，最新的 MLX Runner 改动改善了内存管理，但过度驱逐 bug（#19962）可能导致对话历史被静默截断——在修复合并前，请考虑限制上下文大小或监控内存使用。  
- **多 GPU CUDA/ROCm 用户** 在 #19632 合并后将获得更准确的 VRAM 报告和更佳的模型放置，调度决策会更加可靠。  
- **以工具为中心的代理**（Qwen、Gemma 4）受益于渐进式参数流式处理和改进的解析器错误处理，生产流水线中的静默失败将减少。  
- **如果您在 LFM2 渲染器中使用大量工具**，请注意 O(n²) 提示复制的回归问题（#20065）；可能需要限制声明的工具数量或推迟升级，直至修复可用。  
- **Linux 运维人员** 可以期待未来的自动更新机制，但目前尚未上线——请继续使用现有的更新流程。

---

[issue-19851]: https://github.com/ollama/ollama/issues/19851
[issue-20047]: https://github.com/ollama/ollama/issues/20047
[issue-19962]: https://github.com/ollama/ollama/issues/19962
[issue-20065]: https://github.com/ollama/ollama/issues/20065
[issue-20021]: https://github.com/ollama/ollama/issues/20021
[issue-19836]: https://github.com/ollama/ollama/issues/19836
[issue-20040]: https://github.com/ollama/ollama/issues/20040
[issue-20041]: https://github.com/ollama/ollama/issues/20041
[issue-20042]: https://github.com/ollama/ollama/issues/20042
[issue-13940]: https://github.com/ollama/ollama/issues/13940

[pr-20061]: https://github.com/ollama/ollama/pull/20061
[pr-19632]: https://github.com/ollama/ollama/pull/19632
[pr-20051]: https://github.com/ollama/ollama/pull/20051
[pr-19964]: https://github.com/ollama/ollama/pull/19964
[pr-19745]: https://github.com/ollama/ollama/pull/19745
[pr-20053]: https://github.com/ollama/ollama/pull/20053
[pr-17658]: https://github.com/ollama/ollama/pull/17658
[pr-20016]: https://github.com/ollama/ollama/pull/20016
[pr-20046]: https://github.com/ollama/ollama/pull/20046
[pr-20049]: https://github.com/ollama/ollama/pull/20049
[pr-20052]: https://github.com/ollama/ollama/pull/20052
[pr-20054]: https://github.com/ollama/ollama/pull/20054
[pr-20064]: https://github.com/ollama/ollama/pull/20064
[pr-16716]: https://github.com/ollama/ollama/pull/16716
[pr-20066]: https://github.com/ollama/ollama/pull/20066
[pr-20063]: https://github.com/ollama/ollama/pull/20063
[pr-20060]: https://github.com/ollama/ollama/pull/20060
[pr-20062]: https://github.com/ollama/ollama/pull/20062
[pr-20041]: https://github.com/ollama/ollama/pull/20041
[pr-20065]: https://github.com/ollama/ollama/pull/20065

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to:

1. Translate all the text while keeping technical terms, code, URLs, issue numbers, etc. in their original form
2. Maintain the exact Markdown structure
3. Use natural technical Chinese register
4. Output ONLY the translation with no preamble or explanation

Let me translate section by section:

**Title**: LiteLLM Digest — 2026-12-01 → 保持英文标题

**Section 1: Today's Highlights**
- Security alert → 安全警报
- API keys stored in → 存储在...中的 API 密钥
- exfiltrated → 被窃取
- Docker deployments → Docker 部署
- treat this as critical → 视为严重问题
- rotate credentials immediately → 立即轮换凭据
- Breaking change in flight → 正在进行的重大变更
- crashes on startup → 启动时崩溃
- operators on v1.94.0 → v1.94.0 运营者
- backport → 移植修复
- holds at → 保持使用
- Active development → 活跃开发中
- push on Rust FIPS crypto compliance → 推进 Rust FIPS 加密合规性
- stacked → 堆叠（PR 堆积/关联）
- Model Armor enforcement → Model Armor 执行

**Section 2: Releases & Breaking Changes**
- No new releases → 无新版本发布
- Breaking change → 重大变更
- Incompatibility → 不兼容
- crashes on startup → 启动时崩溃
- pin Prisma → 固定 Prisma 版本
- wait for the backport → 等待移植修复
- Docker compose file → Docker compose 文件（保持英文）

**Section 3: New Model & Hardware Support**
- New provider added → 新增提供商
- billed at exact provider cost → 按提供商实际费用计费


- Windows ARM64 → Windows ARM64（保持英文）
- Feature requested → 功能请求
- Price correction → 价格修正
- promotion ended → 促销结束

**Section 4: Performance & Optimization**
- Performance & Optimization → 性能与优化
- Reuses compiled token rates → 重用编译后的 token 费率
- reduces per-call overhead → 降低单次调用开销
- Rust-based lookup → 基于 Rust 的查询
- ports ... to Rust → 移植到 Rust
- decrypts Redis TLS client key → 解密 Redis TLS 客户端密钥
- bumps aws-lc-rs → 升级 aws-lc-rs
- makes metrics sidecar probes configurable → 使指标边车探针可配置
- a crashed sidecar no longer pulls a healthy proxy pod out of rotation → 崩溃的边车不再将健康的代理 pod 移出轮换

**Section 5: Stability & Regressions**
- Ranked by severity → 按严重程度排序
- Active / Unresolved → 活跃 / 未解决
- Recently Closed / Resolved → 最近关闭 / 已解决
- API keys in ANTHROPIC_API_KEY env var exfiltrated → 存储在 ANTHROPIC_API_KEY 环境变量中的 API 密钥被窃取
- throws ContextWindowExceededError → 抛出 ContextWindowExceededError
- despite correct default params → 尽管默认参数正确
- silently rewritten as floats → 被静默重写为浮点数
- before forwarding to provider → 在转发给提供商之前
- crashes on startup → 启动时崩溃
- blocks the event loop → 阻塞事件循环
- timing out liveness probes → 导致存活探针超时
- killing pods → 杀死 pod
- Provider-specific usage fields leak → 提供商特定 usage 字段泄漏
- response shape depends on → 响应结构取决于
- Redis-backed rate counters → 基于 Redis 的速率计数器
- become permanent → 变为永久性
- after increment/expiry interruption → 在递增/过期中断后
- silently moved to extra_body → 静默移动到 extra_body
- custom CA certs never applied → 自定义 CA 证书从未生效
- Interrupted streaming logged partial spend → 中断的流记录了部分消耗
- Interrupted streaming logged partial spend → 中断的流记录了部分消耗
- Missing US/EU Data Zone prices → 缺少美国/欧盟数据区域价格
- Missing cache input token cost → 缺少缓存输入 token 费用
- despite Converse API supporting it → 尽管 Converse API 支持它
- non_root image missing /app/enterprise → non_root 镜像缺少 /app/enterprise
- causing "Managed files hook not found" on /v1/files → 导致 /v1/files 上出现"Managed files hook not found"

**Section 6: What This Means for Application Developers**
- What This Means for Application Developers → 对应用开发者的意义
- Rotate credentials if on v1.94.0 → 如果使用 v1.94.0，请轮换凭据
- The reported key exfiltration is still under investigation → 报告的密钥窃取仍在调查中
- treating it as a real compromise → 将其视为真实的安全事件
- rotating any keys that lived in → 轮换存储在...中的任何密钥
- Pin Prisma or delay 1.111.x upgrades → 固定 Prisma 版本或延迟升级到 1.111.x
- If you run the database-backed proxy → 如果你运行数据库后端代理
- the combination is broken → 该组合无法正常工作
- either pin prisma<0.15 in your requirements → 要么在 requirements 中固定 prisma<0.15
- or wait for the backport → 要么等待移植修复
- Watch for ssl_verify bypass → 注意 ssl_verify 绕过
- custom CA certificates → 自定义 CA 证书
- passed via ssl_verify → 通过 ssl_verify 传递
- silently ignored → 被静默忽略
- if you rely on corporate TLS inspection or mTLS → 如果你依赖企业 TLS 检查或 mTLS
- your connections may not be validating certificates as expected → 你的连接可能没有按预期验证证书
- Streaming spend logging is still imperfect → 流式消耗日志记录仍然不完美
- Interrupted streams now log partial spend correctly → 中断的流现在可以正确记录部分消耗
- but this is a reminder that → 但这提醒我们
- client disconnects can lead to spend discrepancies → 客户端断开连接可能导致消耗差异
- vs. provider bills → 与提供商账单相比
- If accurate spend tracking is critical → 如果准确的消耗跟踪很关键
- consider logging at the provider level independently → 考虑在提供商级别独立记录
- New providers available for pilot → 新提供商可供试点
- if you have workloads on those platforms → 如果你在这些平台上有工作负载
- the integration surface is now available in proxy mode → 集成接口现在在代理模式下可用
- Model Armor for Gemini streams incoming → Gemini 流的 Model Armor 即将推出
- Teams using Gemini with LiteLLM's safety features → 使用 Gemini 和 LiteLLM 安全功能的团队
- should test against this change → 应该针对此变更进行测试
- before it merges to stable → 在其合并到稳定版之前
- Digest generated from GitHub data → 摘要从 GitHub 数据生成
- for BerriAI/litellm → 针对 BerriAI/litellm
- 2026-12-01 → 2026-12-01（保持原样）

Let me now put together the full translation:

---

# LiteLLM Digest — 2026-12-01

---

## 1. 今日要点

**安全警报：** Issue [#55188](https://github.com/BerriAI/litellm/issues/55188) 报告存储在 `ANTHROPIC_API_KEY` 环境变量中的 API 密钥在 LiteLLM Proxy v1.94.0 Docker 部署中被窃取。此问题正在积极调查中；v1.94.0 上且密钥存储在环境变量中的运营商应将其视为严重问题并立即轮换凭据。

**重大变更进行中：** PR [#54951](https://github.com/BerriAI/litellm/issues/54951) 请求将修复移植到 1.111.x 分支。1.111.0 版本在 Prisma 0.15.0 上无法启动（`No module named 'prisma.builder'`）。使用数据库后端代理的运营商必须固定 Prisma 版本或等待移植修复才能继续。

**活跃开发：** Rust FIPS 加密合规性正在推进——六个堆叠的 PR（#54422、#54429、#54430、#54431、#55477、#55487）涉及 JWT 验证、SigV4 哈希、Redis TLS 和原生 Gemini 流的 Model Armor 执行。

---

## 2. 版本与重大变更

| 项目 | 详情 | 链接 |
|------|------|------|
| **无新版本** | 过去 24 小时内未发布 | — |
| **Prisma 0.15 不兼容** | 1.111.0 启动时崩溃，提示 `No module named 'prisma.builder'`；已请求将 #54416 移植到 1.111.x | [#54951](https://github.com/BerriAI/litellm/issues/54951) |
| **Docker 镜像大小减少** | PR #51382 已合并——镜像大小减少约 50%；后续 #55481 添加正确的文件所有权 | [#51382](https://github.com/BerriAI/litellm/pull/51382), [#55481](https://github.com/BerriAI/litellm/pull/55481) |

---

## 3. 新模型与硬件支持

| 提供商 | 变更 | 详情 |
|--------|------|------|
| **deAPI** | 新增提供商 | PR [#53093](https://github.com/BerriAI/litellm/pull/53093) — 通过 OpenAI 兼容接口支持聊天、嵌入、图像、音频、视频；按提供商实际费用计费 |
| **Lunomi** | 新增提供商 | PR [#55120](https://github.com/BerriAI/litellm/pull/55120) — OpenAI 兼容，包含成本映射行 |
| **Windows ARM64** | 功能请求 | Issue [#37455](https://github.com/BerriAI/litellm/issues/37455) — 请求提供原生 `win_arm64` 轮子，补充现有的 `win_amd64` |
| **GPT-5.6-sol** | 价格修正 | PR [#55425](https://github.com/BerriAI/litellm/pull/55425) — OpenAI 的促销已于 2026-11-30 结束；输入 $4→$5，输出 $20→$30 每百万 token |

---

## 4. 性能与优化

| PR | 领域 | 摘要 |
|----|------|------|
| [#55426](https://github.com/BerriAI/litellm/pull/55426) **（已合并）** | 定价 | 在 SDK 调用中重用编译后的 token 费率 — 降低单次调用开销 |
| [#55483](https://github.com/BerriAI/litellm/pull/55483) | 模型目录 | 用于目录专用模型信息的基于 Rust 的查询（与 #55482 堆叠） |
| [#55482](https://github.com/BerriAI/litellm/pull/55482) | 模型目录 | 将 `get_model_info` 移植到 Rust，用于目录专用行 |
| [#54431](https://github.com/BerriAI/litellm/pull/54431) | Redis / FIPS | 在 AWS-LC FIPS 模块内解密 Redis TLS 客户端密钥（与 #55477 堆叠） |
| [#55477](https://github.com/BerriAI/litellm/pull/55477) | Rust / FIPS | 升级 `aws-lc-rs` 1.17 → 1.19；将 FIPS 构建移至 AWS-LC FIPS 4.x 模块 |
| [#55480](https://github.com/BerriAI/litellm/pull/55480) | Helm | 使指标边车探针可配置；崩溃的边车不再将健康的代理 pod 移出轮换 |

---

## 5. 稳定性与回归

按严重程度排序：

### 🔴 严重 — 活跃 / 未解决

| # | 问题 | 严重程度 | 状态 | 修复 PR |
|---|-------|----------|--------|--------|
| #55188 | v1.94.0 Docker 上存储在 `ANTHROPIC_API_KEY` 环境变量中的 API 密钥被窃取 | **严重** | 开放 | — |
| #53716 | Azure AI 模型通过 OpenWebUI 抛出 `ContextWindowExceededError`，尽管默认参数正确 | **高** | 开放 | — |
| #47947 | 大于 64 位的 JSON 整数在转发给提供商前被静默重写为浮点数（例如 `maximum: 12345678901234567890123` 变成 `1.2345678901234568e+22`） | **高** | 开放 | — |

### 🟠 高 — 活跃 / 未解决

| # | 问题 | 严重程度 | 状态 | 修复 PR |
|---|-------|----------|--------|--------|
| #54951 | 1.111.0 + Prisma 0.15 → 启动时崩溃（`No module named 'prisma.builder'`） | **高** | 开放 | 请求移植 #54416 |
| #26193 | `tiktoken.encode()` 阻塞事件循环，导致存活探针超时并杀死 pod | **高** | 开放（过时） | — |
| #38967 | 提供商特定的 `usage` 字段泄漏到响应体中 — 响应结构取决于哪个部署处理了请求 | **高** | 开放 | — |
| #38987 | 基于 Redis 的速率计数器在递增/过期中断后可能变为永久性 | **高** | 开放（过时） | — |
| #38178 | `ssl_verify` 对 OpenAI 兼容提供商静默移动到 `extra_body`；自定义 CA 证书从未应用于 TLS | **高** | 开放（过时） | — |

### 🟡 中 — 最近关闭 / 已解决

| # | 问题 | 解决方案 |
|---|-------|----------|
| #46499 | 中断的流记录了部分消耗而不是完整的提供商计费用量 | 已关闭 |
| #53787 | 缺少 `azure_ai/Microsoft-Decision-1.1` 的美国/欧盟数据区域价格 | 已关闭 |
| #55103 | 缺少 Mistral 4 的缓存输入 token 费用 | 已关闭 |
| #37980 | Bedrock 适配器拒绝 `tool_choice="any"`，尽管 Converse API 支持它 | 已关闭 |
| #38183 | `non_root` 镜像缺少 `/app/enterprise` 导致 `/v1/files` 上出现"Managed files hook not found" | 已关闭 |

---

## 6. 对应用开发者的意义

1. **如果使用 v1.94.0，请轮换凭据** — 报告的密钥窃取仍在调查中，但将其视为真实的安全事件并轮换存储在该版本 `ANTHROPIC_API_KEY`（或任何 `*_API_KEY` 环境变量）中的任何密钥是安全的做法。

2. **固定 Prisma 版本或延迟 1.111.x 升级** — 如果你运行数据库后端代理，1.111.0 + Prisma 0.15 的组合无法正常工作。要么在 requirements 中固定 `prisma<0.15`，要么等待移植修复。

3. **注意 ssl_verify 绕过** — 通过 `ssl_verify` 传递给 OpenAI 兼容端点的自定义 CA 证书被静默忽略。如果依赖企业 TLS 检查或 mTLS，你的连接可能没有按预期验证证书。跟踪 [#38178](https://github.com/BerriAI/litellm/issues/38178)。

4. **流式消耗日志记录仍然不完美** — 中断的流现在可以正确记录部分消耗（#46499 已关闭），但这提醒我们客户端断开连接可能导致与提供商账单之间的消耗差异。如果准确的消耗跟踪很关键，考虑在提供商级别独立记录。

5. **新提供商可供试点** — deAPI（#53093）和 Lunomi（#55120）是新添加的 OpenAI 兼容提供商。如果你在这些平台上有工作负载，集成接口现在在代理模式下可用。

6. **Gemini 流的 Model Armor 即将推出** — PR [#55487](https://github.com/BerriAI/litellm/pull/55487) 在原生 Gemini 流式响应上执行 Model Armor。使用 Gemini 和 LiteLLM 安全功能的团队应该针对此变更进行测试，然后才能升级。

---

*摘要从 GitHub 数据生成，针对 [BerriAI/litellm](https://github.com/BerriAI/litellm) — 2026-12-01*
</think>


# LiteLLM Digest — 2026-12-01

---

## 1. 今日要点

**安全警报：** Issue [#55188](https://github.com/BerriAI/litellm/issues/55188) 报告存储在 `ANTHROPIC_API_KEY` 环境变量中的 API 密钥在 LiteLLM Proxy v1.94.0 Docker 部署中被窃取。此问题正在积极调查中；v1.94.0 上且密钥存储在环境变量中的运营者应将其视为严重问题并立即轮换凭据。

**重大变更进行中：** PR [#54951](https://github.com/BerriAI/litellm/issues/54951) 请求将修复移植到 1.111.x 分支。1.111.0 版本在 Prisma 0.15.0 上启动时崩溃（`No module named 'prisma.builder'`）。使用数据库后端代理的运营者必须固定 Prisma 版本或保持使用 1.110.3 直到移植修复完成。

**活跃开发中：** Rust FIPS 加密合规性正在大力推进——六个关联 PR（#54422、#54429、#54430、#54431、#55477、#55487）涉及 JWT 验证、SigV4 哈希、Redis TLS 客户端密钥解密以及对原生 Gemini 流的 Model Armor 执行。

---

## 2. 版本与重大变更

| 项目 | 详情 | 链接 |
|------|--------|--------|
| **无新版本发布** | 过去 24 小时内无版本标签 | — |
| **Prisma 0.15 不兼容** | 1.111.0 启动时崩溃，报 `No module named 'prisma.builder'`；已请求将 #54416 移植到 1.111.x | [#54951](https://github.com/BerriAI/litellm/issues/54951) |
| **Dockerfile 体积缩减** | PR #51382 已合并——镜像体积减少约 50%；后续 #55481 添加正确的文件所有权 | [#51382](https://github.com/BerriAI/litellm/pull/51382), [#55481](https://github.com/BerriAI/litellm/pull/55481) |

---

## 3. 新模型与硬件支持

| 提供商 | 变更 | 详情 |
|----------|--------|---------|
| **deAPI** | 新增提供商 | PR [#53093](https://github.com/BerriAI/litellm/pull/53093) — 覆盖聊天、嵌入、图像、音频、视频的 OpenAI 兼容接口；按提供商实际费用计费 |
| **Lunomi** | 新增提供商 | PR [#55120](https://github.com/BerriAI/litellm/pull/55120) — OpenAI 兼容，已添加成本映射行 |
| **Windows ARM64** | 功能请求 | Issue [#37455](https://github.com/BerriAI/litellm/issues/37455) — 请求新增 `win_arm64` 原生轮子，补充现有的 `win_amd64` |
| **GPT-5.6-sol** | 价格修正 | PR [#55425](https://github.com/BerriAI/litellm/pull/55425) — OpenAI 促销已于 2026-11-30 结束；输入 $4→$5，输出 $20→$30 每百万 token |

---

## 4. 性能与优化

| PR | 领域 | 摘要 |
|----|------|---------|
| [#55426](https://github.com/BerriAI/litellm/pull/55426) **（已合并）** | 定价 | 在 SDK 调用中重用编译后的 token 费率 — 降低单次调用开销 |
| [#55483](https://github.com/BerriAI/litellm/pull/55483) | 模型目录 | 基于 Rust 实现目录专用模型信息的查询（与 #55482 关联） |
| [#55482](https://github.com/BerriAI/litellm/pull/55482) | 模型目录 | 将 `get_model_info` 移植到 Rust，用于目录专用行 |
| [#54431](https://github.com/BerriAI/litellm/pull/54431) | Redis / FIPS | 在 AWS-LC FIPS 模块内解密 Redis TLS 客户端密钥（关联 #55477） |
| [#55477](https://github.com/BerriAI/litellm/pull/55477) | Rust / FIPS | 升级 `aws-lc-rs` 1.17 → 1.19；将 FIPS 构建迁移至 AWS-LC FIPS 4.x 模块 |
| [#55480](https://github.com/BerriAI/litellm/pull/55480) | Helm | 使指标边车探针可配置；崩溃的边车不再将健康的代理 pod 移出轮换 |

---

## 5. 稳定性与回归

按严重程度排序：

### 🔴 严重 — 活跃 / 未解决

| # | 问题 | 严重程度 | 状态 | 修复 PR |
|---|-------|----------|--------|--------|
| #55188 | v1.94.0 Docker 上存储在 `ANTHROPIC_API_KEY` 环境变量中的 API 密钥被窃取 | **严重** | OPEN | — |
| #53716 | Azure AI 模型通过 OpenWebUI 抛出 `ContextWindowExceededError`，尽管默认参数正确 | **高** | OPEN | — |
| #47947 | 大于 64 位的 JSON 整数在转发给提供商前被静默重写为浮点数（例如 `maximum: 12345678901234567890123` 变成 `1.2345678901234568e+22`） | **高** | OPEN | — |

### 🟠 高 — 活跃 / 未解决

| # | 问题 | 严重程度 | 状态 | 修复 PR |
|---|-------|----------|--------|--------|
| #54951 | 1.111.0 + Prisma 0.15 → 启动时崩溃（`No module named 'prisma.builder'`） | **高** | OPEN | 请求移植 #54416 |
| #26193 | `tiktoken.encode()` 阻塞事件循环，导致存活探针超时并杀死 pod | **高** | OPEN（过时） | — |
| #38967 | 提供商特定的 `usage` 字段泄漏到响应体 — 响应结构取决于哪个部署处理了请求 | **高** | OPEN | — |
| #38987 | 基于 Redis 的速率计数器在递增/过期中断后可能变为永久性 | **高** | OPEN（过时） | — |
| #38178 | `ssl_verify` 对 OpenAI 兼容提供商静默迁移至 `extra_body`；自定义 CA 证书从未应用于 TLS | **高** | OPEN（过时） | — |

### 🟡 中 — 最近关闭 / 已解决

| # | 问题 | 解决方案 |
|---|-------|------------|
| #46499 | 中断的流记录了部分消耗而非完整提供商账单用量 | CLOSED |
| #53787 | 缺少 `azure_ai/Microsoft-Decision-1.1` 的美国/欧盟数据区域定价 | CLOSED |
| #55103 | 缺少 Mistral 4 缓存输入 token 费用 | CLOSED |
| #37980 | Bedrock 适配器拒绝 `tool_choice="any"`，尽管 Converse API 支持此参数 | CLOSED |
| #38183 | `non_root` 镜像缺少 `/app/enterprise`，导致 `/v1/files` 上出现"Managed files hook not found" | CLOSED |

---

## 6. 对应用开发者的意义

1. **如果使用 v1.94.0，请轮换凭据** — 报告的密钥窃取仍在调查中，但将其视为真实安全事件并轮换存储在该版本 `ANTHROPIC_API_KEY`（或任何 `*_API_KEY` 环境变量）中的任何密钥是安全的做法。

2. **固定 Prisma 版本或延迟 1.111.x 升级** — 如果你运行数据库后端代理，1.111.0 + Prisma 0.15 的组合无法正常工作。要么在 requirements 中固定 `prisma<0.15`，要么等待移植修复。

3. **注意 ssl_verify 绕过** — 通过 `ssl_verify` 传递给 OpenAI 兼容端点的自定义 CA 证书被静默忽略。如果依赖企业 TLS 检查或 mTLS，你的连接可能没有按预期验证证书。跟踪 [#38178](https://github.com/BerriAI/litellm/issues/38178)。

4. **流式消耗日志记录仍有缺陷** — 中断的流现在可以正确记录部分消耗（#46499 已关闭），但这提醒我们客户端断开连接可能导致与提供商账单之间的消耗差异。如果准确的消耗跟踪很关键，考虑在提供商级别独立记录。

5. **新提供商可供试点** — deAPI（#53093）和 Lunomi（#55120）是新添加的 OpenAI 兼容提供商。如果你在这些平台上有工作负载，集成接口现在在代理模式下可用。

6. **Gemini 流的 Model Armor 即将推出** — PR [#55487](https://github.com/BerriAI/litellm/pull/55487) 在原生 Gemini 流式响应上执行 Model Armor。使用 Gemini 和 LiteLLM 安全功能的团队应该针对此变更进行测试，然后再合并到稳定版。

---

*摘要从 GitHub 数据生成，针对 [BerriAI/litellm](https://github.com/BerriAI/litellm) — 2026-12-01*

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

<think>The user wants me to translate the English technical digest into Simplified Chinese. I need to:

1. Translate all the text content while preserving the Markdown structure
2. Keep URLs, link targets, code spans, numbers, dates, issue references as-is
3. Keep project names, repository slugs, version tags, API identifiers in original form
4. Use natural technical Chinese in the register of a Chinese developer newsletter
5. Output ONLY the translation with no preamble or explanation

Let me go through the document carefully and translate it section by section.

The document is a digest/report about the Unsloth project, so I need to translate technical terminology appropriately:

- "Digest" → 文摘
- "Highlights" → 今日要闻
- "Releases & Breaking Changes" → 版本更新与重大变更
- "New Model & Hardware Support" → 新模型与硬件支持
- "Performance & Optimization" → 性能与优化
- "Stability & Regressions" → 稳定性与回归问题
- "Takeaway" → 要点
- "Device" → 设备
- "Feature" → 功能
- "Bug" → 缺陷/问题
- "PR" → PR (pull request, keep as-is)
- "Issue" → Issue
- "closed" → 已关闭
- "open" → 待处理
- "merged" → 已合并

Let me translate the whole thing:
</think>


# Unsloth 文摘 — 2026-12-01

## 1. 今日要闻

Unsloth 发布了 **v0.1.926-beta**，带来了 Memory 与 Personalization 功能，涉及 200 多次提交。Studio 平台持续修复关键问题：两个 PR 已合并，分别解决了大上下文会话期间 KV 缓存数据丢失风险，以及压缩检查点导出时权重损坏的问题。同时，大量 AMD/ROCm 回归问题仍在 open 状态——包括 RX 7900 XTX GPU 复位、MI300X 步幅断言以及 Strix Halo 内存统计错误——本周期尚未发布补丁。

---

## 2. 版本更新与重大变更

| 版本 | 变更 | 备注 |
|---------|--------|-------|
| **v0.1.926-beta** | Memory + Personalization | 可在聊天中切换个人或项目记忆范围；聊天偏好、上下文压缩和模型设置现可跨会话持久化。包含 200+ 项更新。 |

**迁移提示：** 新的记忆子系统对每个作用域的存储 token 上限硬编码为 2,048。拥有大量个人知识库的用户可能需要重新调整提示工程策略。参见 [#20487](https://github.com/unslothai/unsloth/issues/20487)。

---

## 3. 新模型与硬件支持

| 领域 | 详情 | 状态 | 引用 |
|------|--------|--------|-----|
| **Ascend NPU（华为）** | RFC 提案：为 HiSilicon Ascend NPU 后端添加微调支持 | RFC / 讨论中 | [#10772](https://github.com/unslothai/unsloth/issues/10772) |
| **AMD XDNA NPU** | 请求扩展支持旧款 Ryzen AI 100/200 系列（XDNA 1） | 待处理功能请求 | [#18501](https://github.com/unslothai/unsloth/issues/18501) |
| **AMD RX 9060 XT（RDNA4）** | QLoRA 训练在融合内核中中止，报 `HIP error: illegal memory access`；原生 PyTorch/PEFT 因缺少该架构的 SDPA 内核而无法运行 | 活跃缺陷 | [#18403](https://github.com/unslothai/unsloth/issues/18403) |
| **AMD Strix Halo（gfx1151）** | 在 Linux 和 Windows 上，内存规划在 BIOS UMA 划分后错误计算设备 VRAM | 活跃缺陷 | [#18316](https://github.com/unslothai/unsloth/issues/18316), [#19768](https://github.com/unslothai/unsloth/issues/19768) |
| **MiniMax-H3-Image GGUF** | 新增 hyvid 头 GGUFs 作为图像模型的支持 | PR 已合并 | [#20334](https://github.com/unslothai/unsloth/pull/20334) |
| **Strata 引擎** | 提出可选的原生 Strata 推理集成方案（MoE 流式 / AMD） | 待处理功能请求，+15 👍 | [#16626](https://github.com/unslothai/unsloth/issues/16626) |
| **Studio UI 多 GPU** | 路线图项目——当前 UI 仅支持单 GPU；Python 脚本中可通过 `device_map` 实现，但 GUI 尚未支持 | 路线图上 | [#5764](https://github.com/unslothai/unsloth/issues/5764) |

---

## 4. 性能与优化

| 类别 | 详情 | PR / Issue |
|----------|--------|------------|
| **大窗口下 KV 槽位持久化** | 当 KV 估算值超过 10 GiB 上限时，`save_slots_for_resume` 会跳过保存，即使实际槽位文件可以容纳。PR #20486 修正为以实际槽位大小而非完整上下文窗口来定价。 | [#20486](https://github.com/unslothai/unsloth/pull/20486) |
| **防止检查点权重损坏** | 压缩检查点导出现在先将 16 位权重暂存到临时目录，再将选定格式写入目标位置，避免对现有权重的意外覆盖。 | [#20423](https://github.com/unslothai/unsloth/pull/20423)（已合并） |
| **大模型微调后最佳权重恢复** | 早停机制在内存快照超限时可能保存较晚的权重。PR #20425 引入了大模型最佳权重快照的磁盘溢出机制，并在最终保存前恢复。 | [#20425](https://github.com/unslothai/unsloth/pull/20425) |
| **GGUF 模型扫描器漂移** | 本地模型扫描器（`/api/models/local`、`/v1/models`）与 Model Hub 扫描器产生分歧；只有 Hub 正确过滤了空文件或零字节的 GGUF 分片。 | [#19602](https://github.com/unslothai/unsloth/pull/19602) |
| **MLX base64 图片修复** | 不带 `data:` 前缀的原始 base64 `image_url` 在 transformers 和 MLX 模型上被静默忽略（GGUF 正常）。现已规范化为 data URL。 | [#20445](https://github.com/unslothai/unsloth/pull/20445)（已合并） |

---

## 5. 稳定性与回归问题

> 按严重程度和社区关注度排序。

| 严重程度 | 问题 | 详情 | 引用 |
|----------|-------|---------|-----|
| 🔴 **高** | RX 9060 XT（RDNA4）上 QLoRA 崩溃 | 三个融合内核报 `HIP error: illegal memory access`。该架构尚无 PyTorch SDPA 内核，训练已阻塞。 | [#18403](https://github.com/unslothai/unsloth/issues/18403) |
| 🔴 **高** | 长对话预填充回归 | 模型重载后，长对话会重新执行完整预填充，因为 KV 槽位状态仅在空闲自动卸载时保存。破坏对话连续性。 | [#9037](https://github.com/unslothai/unsloth/issues/9037) |
| 🔴 **高** | AMD RX 7900 XTX 训练挂起 | 通过 Studio 的 QLoRA 触发底层 AMDGPU VM fault → GPU 复位（gfx1100）。更新程序刷新后可复现。 | [#11498](https://github.com/unslothai/unsloth/issues/11498) |
| 🔴 **高** | ROCm 7.14 / MI300X 步幅断言 | `_scaled_dot_product_flash_attention_backward` 在 gfx942 上触发步幅断言，强制回退到 MATH 模式。 | [#17548](https://github.com/unslothai/unsloth/issues/17548) |
| 🟡 **中** | AMD 890M（ROCm）上 llama-server 崩溃 | 在 gfx1150 iGPU + ROCm 后端上以退出码 `0xC0000374` / `3221226356` 崩溃。 | [#20432](https://github.com/unslothai/unsloth/issues/20432) |
| 🟡 **中** | Strix Halo 上 Inkling-2-Mini-GGUF 崩溃 | 在 gfx1151 + ROCm 7.1 上生成约 100 个 token 后崩溃，报 `0xC0000409` / `0xC0000374`。 | [#20480](https://github.com/unslothai/unsloth/issues/20480) |
| 🟡 **中** | 上下文压缩数据丢失 | 压缩模式下极长的单条消息可能导致整个对话丢失。 | [#20305](https://github.com/unslothai/unsloth/issues/20305) |
| 🟡 **中** | Qwen3.8-Flash-Next UD 3.1 投机解码接受率下降 | 生产温度下投机解码接受率从约 74% 降至 56–66%，原因是 MTP 头与新版 UD 3.1 GGUF 不匹配。 | [#17402](https://github.com/unslothai/unsloth/issues/17402)（已关闭——根因已确认，暂无修复 PR） |
| 🟢 **低** | Linux 桌面 UI 冻结 | 本地模型会话中点击"思考中"状态、工具调用或已用工具元素时偶发冻结。 | [#20376](https://github.com/unslothai/unsloth/issues/20376) |

**本周期已合并的修复 PR：** [#20486](https://github.com/unslothai/unsloth/pull/20486)、[#20423](https://github.com/unslothai/unsloth/pull/20423)、[#20453](https://github.com/unslothai/unsloth/pull/20453)、[#20419](https://github.com/unslothai/unsloth/pull/20419)、[#20445](https://github.com/unslothai/unsloth/pull/20445)、[#20435](https://github.com/unslothai/unsloth/pull/20435)、[#20488](https://github.com/unslothai/unsloth/pull/20488)。

---

## 6. 对应用开发者的影响

| 要点 | 详情 |
|----------|--------|
| **记忆持久化已成为 Studio 一等公民** | v0.1.926-beta 的 Memory + Personalization 切换意味着现在可以构建跨会话保持上下文的智能体，无需手动重新注入。在提示设计中需考虑每个作用域 2,048 token 的上限。 |
| **关联实例 API 即将上线** | PR 栈 [#18310](https://github.com/unslothai/unsloth/pull/18310)–[#18312](https://github.com/unslothai/unsloth/pull/18312) 实现了将远程模型作为 `@name/model` 通过单一 API key 提供服务。运行多机推理集群时，这将大幅简化模型路由。 |
| **AMD ROCm 支持当前存在多处阻塞性问题** | 若目标平台为 RX 7900 XTX、RX 9060 XT、MI300X 或 Strix Halo APU 变体，当前的生产级训练或推理存在崩溃风险。请关注 [#18403](https://github.com/unslothai/unsloth/issues/18403) 和 [#11498](https://github.com/unslothai/unsloth/issues/11498) 获取修复时间表。 |
| **图像生成现已支持跨设备分发** | PR [#18332](https://github.com/unslothai/unsloth/pull/18332) 在 Studio Images 页面新增了跨设备图像生成功能。可构建将视觉任务分发到算力充沛的关联 GPU、而 UI 保留在轻量级机器上的流水线。 |
| **长上下文聊天体验正在改善** | [#20486](https://github.com/unslothai/unsloth/pull/20486) 中的 KV 槽位持久化修复直接惠及维护超长对话历史的智能体——模型重载后，可恢复的槽位不再被清空。 |
| **密切关注 Ascend NPU RFC** | 华为 Ascend 支持（[#10772](https://github.com/unslothai/unsloth/issues/10772)）将打通 Unsloth 微调在中国主流 AI 数据中心加速器上的运行。若你在该生态中运营，现在参与可以影响实现方案。 |
| **多 GPU UI 仍在路线图上** | 依赖 Studio GUI 进行多卡 LoRA 的开发者目前需使用 Python 脚本 + `device_map` 方案绕过。UI 路径跟踪于 [#5764](https://github.com/unslothai/unsloth/issues/5764)。 |

---

*数据来源：github.com/unslothai/unsloth · 数据窗口：2026-11-30 00:00 – 2026-12-01 23:59 UTC*

</details>

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*
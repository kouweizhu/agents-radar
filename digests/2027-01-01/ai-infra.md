# AI 基础设施日报 2027-01-01

> 生成时间: 2027-01-01 03:08 UTC | 覆盖项目: 6 个

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## 横向对比

<think>The user wants me to translate the English technical report into Simplified Chinese, following very specific rules about preserving formatting while translating naturally into technical Chinese.

Let me translate this carefully, maintaining all the Markdown structure, tables, headings, etc., while using natural technical Chinese.
</think>


# AI 基础设施生态系统 — 跨项目对比报告

**日期：** 2027-01-01 | **受众：** 基础设施工程师、技术决策者

---

## 1. 生态系统概览

AI 推理技术栈正沿着成本-延迟的前沿分化为两条路径。一方面，vLLM 和 SGLang 正在向生产级 disaggregated serving 收敛，两者在基于 Rust 的 KV 缓存管理器、投机解码和 Blackwell GPU 支持上持续发力。另一方面，llama.cpp 作为事实上的本地运行时，持续扩展其跨硬件后端的覆盖范围，Ollama 则在其之上构建了面向开发者体验的抽象层。LiteLLM 占据网关层，在规模化场景下解决定价不一致和 API 翻译缺陷问题。Unsloth 则是一个异类——从微调向上游延伸到 Agent 编排，模糊了训练工具和运行时的边界。没有任何一个项目覆盖完整技术栈；这是一个各有所长的组合式生态。

---

## 2. 活动度对比

| 项目 | 公开 Issue 总数 | 公开 PR 总数 | 24h 内 Release | 活跃 Severity-1 Issue |
|---------|------------------:|---------------:|:--------------:|:-----------------------:|
| **vLLM** | 98 | High (500+) | None | 2（MTP crash、PyTorch Inductor fusion） |
| **SGLang** | 60 | High (500+) | None | 3（DeepSeek-V4.1 crash、SM120、Dockerfile Pillow） |
| **llama.cpp** | 24 | High (500+) | v1.3.0 + 8 次提交 | 2（DFlash-2 CUDA crash、POWER9 quant bug） |
| **Ollama** | 24 | Medium (50) | None | 2（scheduler 死锁、CUDA OOM 回归） |
| **LiteLLM** | 30 | Medium (50) | None | 2（A2A JSON-RPC errors、Router streaming callbacks） |
| **Unsloth** | 67 | Medium (20) | v0.1.945-beta | 2（RTX 3060 回归、mmap 强制加载） |

**要点分析：**
- **vLLM 和 SGLang 的活动量遥遥领先** — 两者均有 500+ 个公开 PR，反映出内核层和架构层创新的迭代速度。
- **llama.cpp 今天发版最多** — v1.3.0 加 8 次后端提交，说明更小的团队可以通过聚焦运行时层保持高机动性。
- **关键回归问题普遍存在** — 每个项目都至少有一个未解决的 Severity-1 bug，CUDA/ROCm 内存问题和 Blackwell 兼容性是最常见的故障模式。

---

## 3. 模型支持版图

| 模型 / 架构 | vLLM | SGLang | llama.cpp | Ollama | LiteLLM | Unsloth |
|----------------------|:----:|:------:|:---------:|:------:|:-------:|:-------:|
| **Qwen3 / Qwen3.5** | ✅ V1 移植进行中 | ✅ Streaming + tool parsing | ✅ GGUF 支持 | ✅ 修复 context 截断问题 | ✅ OpenAI 兼容 | ✅ Qwen4 优化已上线 |
| **DeepSeek-V4 / V4.1** | ✅ 跟踪中 | ✅ 基线 + crash 修复 | ✅ GGUF | ✅ OpenAI 兼容 | ✅ OpenAI 兼容 | — |
| **GLM-5.4** | ✅ mm_device_do_normalize | — | ✅ v1.3.0 | — | ✅ OpenAI 兼容 | — |
| **MiniCPM-o 5.5** | — | — | ✅ v1.3.0 | — | — | — |
| **Gemma 4 / Phi4Flash** | ✅ V0→V1 迁移 | — | ✅ | ✅ OpenAI 兼容 | ✅ OpenAI 兼容 | ✅ Gemma 4 Mac 修复 |
| **MoE（非均匀 Expert）** | ✅ TP-agnostic KV offloading | — | ✅ 每层独立 `n_expert_arr` | ✅ MoE Expert 缓存 | — | — |
| **多模态视觉（Qwen3-VL、GLM-V、Kimi）** | ✅ ViT CUDA Graph（RFC 进行中） | — | — | ✅ Multimodal | ✅ OpenAI 兼容 | ✅ Studio Image/Video/Audio |
| **Diffusion（MAGI-2、HiDream、Wan）** | — | ✅ Blackwell + Sol-Attn2 | — | — | — | ✅ Wan 2.2 UniPC sampler |
| **Blackwell（SM120 / B300 / RTX PRO）** | — | ✅ 活跃优化中 | — | — | — | — |
| **定制/企业模型（Maple、ModelPop）** | — | — | — | — | ✅ LiteLLM 路由 | — |
| **HY4 Flash DFly2** | — | — | ✅ v1.3.0 + sparse KV | — | — | — |

**谁在领跑：**
- **llama.cpp 在广度上领先** — v1.3.0 以最少的内核变更新增了最广泛的模型列表。
- **vLLM 在多模态推理基础设施上领先** — ViT CUDA Graph RFC 和 `mm_device_do_normalize` GPU 路径瞄准的是生产级多模态 serving。
- **SGLang 在 Diffusion 场景的 Blackwell 支持上领先** — Sol-Attn2 带来 30–38% 的延迟收益，对生成式工作负载意义重大。
- **Ollama 在开发者体验上领先** — Mac context 修复和自动 MoE Expert 缓存零配置需求，以可访问性换取极致吞吐。
- **Unsloth 是唯一横跨微调到 Agent 流水线的项目** — 其 Creative Studio 和 Agent 框架与 serving 引擎不在同一维度，无法直接对比。

---

## 4. 性能前沿

| 优化方向 | 领先项目 | 今日关键进展 |
|--------------------|--------------------|----------------|
| **KV 缓存（主机/GPU 分层）** | vLLM, SGLang, llama.cpp | vLLM: zero-overhead OffloadingConnector（RFC）；SGLang: Unified Memory arena（RFC）；llama.cpp: 磁盘回写的 MoE 主机层（v1.3.0） |
| **投机解码** | vLLM, SGLang, llama.cpp | vLLM: MTP crash 阻塞生产环境（回归）；SGLang: EAGLE copy 优化 + DFlash 复用；llama.cpp: DFlash-2 长 prompt CUDA crash |
| **Blackwell GPU / SM120** | SGLang | Sol-Attn2（延迟降低 30–38%）、MAGI-2 CUDA bf16x3 gate、非对称 Split-KV、NVLink EP2/4/8 解锁 |
| **量化（kernel 级别）** | vLLM, llama.cpp | llama.cpp: Q8_1 FP32 scale 乘法、Q6_K HIP batch limit、Q4_K/Q5_K MoE MMQ CUDA kernel；vLLM: NVFP4 MoE 修复 |
| **Disaggregated Serving（P/D 分离）** | vLLM, SGLang | vLLM: 延迟 KV 分配 + 晚期 decode DP 放置（RFC）；SGLang: PD 调度正确性（handoff 阶段） |
| **Rust 前端 / KV 缓存管理器** | vLLM | 原型替换 Python `BlockPool`，面向 32K–128K+ 长上下文场景 |
| **多模态 Prefill** | vLLM | ViT CUDA Graph，消除 Qwen3-VL、GLM-V、Kimi K2.5 中 CPU 瓶颈 |
| **Agent 工具调用** | vLLM, Ollama, SGLang | vLLM: gRPC 前端；Ollama: 工具 ID 数值精度修复；SGLang: Rust 前端 streaming tool parsing |
| **本地运行时（多后端）** | llama.cpp, Ollama | llama.cpp: OpenCL GQA-2 加速、HIP RDNA 3.5 Q6_K 修复；Ollama: GPU 后端按请求粒度采样 |
| **Agent 编排** | Unsloth | 原生 Supervisor + Subagent 委托，支持定时任务和记忆管理 |
| **上下文自动适配** | Ollama, llama.cpp | Ollama: `--fit` 自动选择最大可用 context；llama.cpp: 每层独立 Expert 数量配置 |

**性能前沿呈现三个竞争方向：**

1. **长上下文 KV 管理**（主机-GPU 分层、 Rust 重写、磁盘回写缓存）— vLLM 和 SGLang 走得最远。
2. **Blackwell 原生内核**（Sol-Attn2、ViT CUDA Graph、FP8/FP4 量化）— SGLang 在 Diffusion 上领先；vLLM 在文本上领先。
3. **本地运行时效率**（llama.cpp 多后端 kernel 库、Ollama 零配置优化）— 这些服务于与服务器场景本质上不同的部署模式。

---

## 5. 层级定位

| 层级 | 项目 | 当前状态 |
|----------|----------|-------|
| **推理引擎 / Serving 服务器** | vLLM, SGLang | Rust KV 管理器、disaggregated serving、Blackwell 内核、投机解码、多模态 prefill |
| **本地运行时 / 嵌入式推理** | llama.cpp, Ollama | llama.cpp: 10+ 后端（CUDA/Metal/ROCm/SYCL/OpenCL/Vulkan），v1.3.0 发版；Ollama: 一键部署、GPU 采样、MoE Expert 缓存 |
| **LLM 网关 / 代理** | LiteLLM | OpenAI 兼容转换、定价归一化、Responses API 合规、A2A Agent 网关 |
| **微调框架** | Unsloth | Qwen4/Phi4/Gemma4 优化、Creative Studio、多 Agent 编排 |
| **Agent 框架** | Unsloth（通过 Studio） | 原生 Supervisor + Subagent，支持工具调用和定时任务 |

**各层级关键差异：**

- **vLLM 和 SGLang 在同一层级直接竞争**（生产级 GPU serving），但取舍不同：vLLM 采用更广、成熟度更高，Rust 前端更完善；SGLang 在 Blackwell Diffusion 和混合 SWA KV 管理上故事更强。
- **llama.cpp 和 Ollama 是共生的，而非竞争** — llama.cpp 是引擎（Ollama 内部调用它），Ollama 是产品。Ollama 的自动 MoE 缓存和 context 自动适配是 UX 层决策，在 llama.cpp 中需要用户手动实现。
- **LiteLLM 是 vLLM/Ollama/任何 OpenAI 兼容后端之上的路由和转换层**。其价值在于多供应商成本管理，而非底层推理性能。
- **Unsloth 的定位独特** — 用 Unsloth 微调，通过 Studio 本地部署，再进一步编排 Agent。它是这份报告中唯一横跨训练 → 推理 → 编排全流程的项目。

---

## 6. 趋势信号

### 信号 1：Rust 正在渗透每一层
vLLM 的 Rust KV Cache Manager（#72882）、Rust 前端 streaming（#44757）以及 Ollama 的 Go 底层都在将 Python 挤出热路径。基于这些项目构建应用开发的团队应预期：配置接口将趋于稳定，但内部架构会持续快速演进。

### 信号 2：Blackwell 是蛮荒之地
SGLang 是唯一在做活跃 Blackwell（SM120/B300）优化的项目，但即使如此，它也有一个阻塞基本可用性的 Issue（#60660）。任何在 RTX PRO 6000 或 B300 上部署的团队都应密切关注 SGLang 的 PR 链——Blackwell 支持在整个生态中比 Ampere/Hopper 成熟度落后 3–6 个月。

### 信号 3：投机解码在生产环境中处于不稳定状态
vLLM 的 MTP crash（#40756）、llama.cpp 的 DFlash-2 crash（#36051）、SGLang 的 EAGLE 挂起（#35822）都在影响当前的生产部署。投机解码在上述任何一个引擎中都不适合在生产环境使用，除非经过审慎的架构选择和版本锁定。

### 信号 4：工具调用正确性已成为一等公民需求
vLLM 的 doom-loop bug（#50989）、Ollama 的数值精度修复（#21174）和 LiteLLM 的 A2A 错误封装 bug（#49869）都表明，结构化工具调用——曾经只是一个新特性——现在已是生产级需求。不能正确处理工具调用边缘场景的项目，将失去企业用户给更严谨的实现。

### 信号 5：内存是新的瓶颈，而非算力
每个项目都在 KV 缓存管理上投入（主机分层、磁盘回写缓存、逐层 page size、统一内存 arena）。随着上下文窗口增长到 128K+，且模型走向混合架构（全注意力 + 滑动窗口 + 循环层），内存层级比原始算力更受约束。基础设施团队应优先关注内存带宽和主机-GPU 传输流水线。

### 信号 6：Agent 抽象正在下沉到运行时层
Unsloth Agent（#23523）和 vLLM 的 gRPC 前端（#71356）都表明，未来的推理部署将是 Agent 原生的——不只是提供文本服务，而是在 serving 层内管理工具调用、对话状态和定时任务。构建 Agent 系统的开发者应在拼装独立编排框架之前评估这些能力。

---

**面向基础设施团队的行动项：**

1. 在回归 PR 落地之前，对每个引擎的投机解码使用已知稳定的配置并锁定版本。
2. 对 Blackwell Diffusion 工作负载评估 SGLang 的 Sol-Attn2；对多模态文本 serving 评估 vLLM 的 ViT CUDA Graph。
3. 持续关注 vLLM Rust KV Cache Manager（#72882）——它将改变长上下文部署的运维模式。
4. 对于多供应商路由，LiteLLM 的定价和 Responses API 修复正在成熟；A2A 网关 bug（#49869）需持续跟进。
5. 对于本地部署，Ollama v0.40.26 存在大模型上的 CUDA OOM 回归——建议停在 v0.40.25 或等待补丁。

---

## 各项目详细报告

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. Let me translate it carefully while following all the rules:

1. Output ONLY the translation - no preamble, no explanation, no markdown fences
2. Preserve the Markdown structure exactly
3. Keep URLs, code spans, numbers, dates verbatim
4. Keep project names, PR references, etc. in original form
5. Use natural technical Chinese register

Let me translate section by section.
</think>


# vLLM 每日简报 — 2027-01-01

## 今日要点

过去 24 小时内没有官方版本发布，但项目在 KV offloading、Rust 前端和多模态优化等核心基础设施上持续推进。高流量的 RFC 预示着即将到来的架构调整：Rust KV Cache Manager 替换（#72875）、引擎热重载（#73184）和 batch 不变性保证（#27433）都在积聚势能，评论数各达 35 至 121 条。

---

## 版本与破坏性变更

| 项目 | 详情 |
|------|------|
| **无版本发布** | 过去 24 小时内无版本发布。 |

---

## 新模型与硬件支持

| 类别 | 项目 | 说明 |
|------|------|------|
| **视觉** | ViT 完整 CUDA Graph（#38175） | RFC 跟踪：为 Qwen3-VL、GLM-V、Kimi K2.5 等视觉 Transformer 编码器启用 CUDA graph，在多模态 prefill 阶段消除 CPU 开销。 |
| **量化** | NVFP4 MoE 激活缩放修复（#45320） | Bugfix PR，修复 `ModelOptNvFp4FusedMoE` 在 expert 未收到任何路由 token 时缺少 `input_scale` 的问题。修复 #45212、#70648。 |
| **硬件（AMD）** | ROCm DSpark draft attention at TP4（#79475） | AMD 在滑动窗口 attention 上的新 kernel 路径，面向 speculative decoding，目标平台为 Strix Halo / gfx12。 |
| **硬件（AMD）** | Replicated shared expert at TP4/EP4（#79406） | 在 AMD 上修复分阶段 token 分片 MoE 的性能问题，消除冗余 all-gather 集合操作。 |
| **硬件（AMD）** | AMD Strix Halo CI 上游化（#66915） | 为 AMD Ryzen AI Halo（Strix Halo）平台争取上游 CI 支持。 |
| **模型** | Phi4Flash V1 移植（#23957） | "Good first issue"，将 Phi4Flash 从 V0 迁移到 V1 架构；V0 弃用在即。 |

---

## 性能与优化

| 重点领域 | PR / Issue | 描述 |
|------------|------------|-------------|
| **KV Offloading** | #77160 | RFC：目标是当 `OffloadingConnector` 处于空闲状态时实现零开销——目前 cache miss 时存在可测量的延迟开销。 |
| **混合前缀缓存** | #79260 | 新 PR 将混合模型的前缀作为快照缓存，允许在部分驱逐后跨层类型复用。 |
| **Rust KV Cache Manager** | #72882 | 原型 PR，用 Rust 替换 Python `BlockPool`/`KVCacheCoordinator`，面向长上下文（32K–128K+）和多组混合布局。 |
| **大页 KV 分配器** | #64401 | RFC 提议为混合模型使用按组 page size，而非当前统一的字节对齐方式。 |
| **Spec decode tree hooks** | #71940 | MRv2 核心 hooks，允许 speculator 构建 token 树；支持更激进的 speculation 并行度。 |
| **MTP draft prefill 剪枝** | #63195 | 可选模式，仅为采样的行计算 MTP draft attention，在仍写入完整 KV 的同时减少浪费的计算。 |
| **Disagg P/D 调度** | #74409 | 将 prefiller-decoder 交接规划移入调度器，确保 disaggregated serving 的正确性。 |
| **输出中的逐 token 值** | #74077 | 可选功能，向完成输出添加逐 token 置信度/embedding 值，面向 ASR 和 CTC 解码器。 |
| **Rust 前端 tracing** | #44757 | RFC 为 Rust 和 Python 前端添加 OpenTelemetry tracing 对齐。 |

---

## 稳定性与回归问题

| 严重级别 | Issue / PR | 描述 | 有修复 PR？ |
|----------|------------|-------------|-----------|
| 🔴 **高** | #40756 | MTP speculative decoding 崩溃——长序列上发生非法内存访问（Qwen3.6-27B-FP8, v0.19.1）。影响开启 `num_spec_tokens > 1` 的生产环境。 | — |
| 🔴 **高** | #27699 | PyTorch Inductor 无法融合 sequence parallelism + async TP 环境下的逐点操作。阻塞了大型 TP 部署中使用 torch.compile 的用户。 | — |
| 🟡 **中** | #79408 | 在非 MLA 模型上使用 `--attention-backend FLASHINFER_MLA_SPARSE` 时崩溃，报 `AttributeError` 而非清晰的"backend 不支持"提示。 | — |
| 🟡 **中** | #79309 | 在 `--mm-encoder-only` 模式下使用 `--pipeline-parallel-size 2` 启动时崩溃：`DefaultModelState` 缺少 `encoder_runner` 属性。 | — |
| 🟡 **中** | #50989 | Qwen 3.* 模型在严格 tool-calling 模式下，当工具没有参数时会陷入无限循环。 | — |
| 🟡 **中** | #73537 | Rust 前端 Qwen4/Qwen3-Coder 工具解析器错误地将字符串参数内的 tool-call 标记识别为普通内容。 | — |
| 🟡 **中** | #73786 | 跨分片的重复 tensor key 在存在分歧时会被静默解析。存在静默权重损坏风险。 | — |
| 🟢 **低** | #79479 | `is_device_capability_family(120)` 在 AMD gfx12 GPU 上错误返回 true；添加了 `Platform.is_cuda_capability_family` 包装器。 | #79479 |
| 🟢 **低** | #77856 | KV offload 调度器在更长的重试尚未解决前就过早提交了较短的 cache hit。 | #77856 |
| 🟢 **低** | #78679 | 保留 Mamba decode state 时重复减去了过时的 in-flight token 数。 | #78679 |
| 🟢 **低** | #79364 | KVCR 弹性事件在传输失败时未对内存进行隔离。 | #79364 |
| 🟢 **低** | #62650 | 失败的 NIXL 提交可能因异步 IO 在 `release_xfer_handle` 时未保证完成而逃逸出 S3/Azure 上的 offload 层。 | #62650 |
| 🟢 **低** | #75402 | #53073 中意外丢弃的四个 KV offload 测试已在此恢复。 | #75402 |

---

## 对应用开发者的意义

1. **Rust 前端正在获得生产级功能。** 流式 Qwen Coder 工具参数（#66198）、OpenTelemetry tracing（#44757）和 Rust KV Cache Manager（#72882）均在积极开发中。如果你依赖 Rust 前端做低延迟 agent 开发，未来 1–2 个月内将迎来显著的延迟和可观测性改进。

2. **KV offloading 正在走向生产就绪。** "零开销空闲连接器"RFC（#77160）和改进的重试逻辑（#77856）瞄准了 offloading 始终开启但非始终活跃的生产部署场景。这对使用 `--cpu-offload-gb` 或 disaggregated serving 的用户至关重要。

3. **多模态 serving 正在提速。** ViT CUDA graph 支持（#38175）和 `mm_device_do_normalize` GPU 归一化（#72871）正在削减多模态流水线中的 CPU 瓶颈。如果你正在 serving Qwen3-VL、GLM-V 或 Kimi K2.5，这些变更将提升 prefill 吞吐量。

4. **关注 V0 弃用。** Phi4Flash（#23957）是最新一个被标记为需要 V0→V1 迁移的模型。如果你正在运行仅支持 V0 的旧模型，请开始规划升级——V0 的停用指日可待。

5. **Speculative decoding 用户：警惕崩溃。** MTP 长序列崩溃（#40756）影响 FP8 量化的 Qwen3.6 模型。在修复发布前，避免在这些配置上使用 `num_spec_tokens > 1`。

6. **Qwen3 工具调用：对于无参数的 tool，避免严格模式。** 无限循环 bug（#50989）尚未修复；变通方案是为此类工具 schema 禁用 `--reasoning-parser` 严格模式。

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

<think>The user wants me to translate the English technical digest into Simplified Chinese. I need to:

1. Translate all the content while preserving the structure exactly
2. Use natural technical Chinese register
3. Keep all Markdown structure (headings, tables, lists, etc.)
4. Keep URLs, issue/PR numbers, file paths, etc. verbatim
5. Output only the translation with no preamble or explanation

Let me translate section by section:

Title: "SGLang Digest — 2027-01-01"
→ "SGLang 技术速报 — 2027-01-01"

Section 1: Today's Highlights
English: "SGLang's community is advancing memory efficiency and Blackwell GPU support simultaneously."
Chinese: "SGLang 社区正在同时推进内存效率和 Blackwell GPU 支持。"

English: "The NVFP4 KV cache for hybrid SWA models is maturing, while multiple PRs target Blackwell (RTX PRO 6000, B300) with Sol-Attn2 and CUDA kernel fusions for diffusion models."
Chinese: "混合 SWA 模型的 NVFP4 KV 缓存正在走向成熟，同时多个 PR 针对 Blackwell（RTX PRO 6000、B300）上的扩散模型，引入 Sol-Attn2 和 CUDA 内核融合优化。"

English: "On the infrastructure side, CI stability remains the most active discussion with 602 comments tracking flaky tests, and a new RFC proposes consolidating the fragmented model-loading interfaces."
Chinese: "在基础设施方面，CI 稳定性仍是最活跃的讨论话题，602 条评论追踪不稳定的测试，同时一个新的 RFC 提议整合碎片化的模型加载接口。"

Now I'm working through the releases and breaking changes section, translating the table headers and entries while preserving the original formatting and technical terms. The table shows no recent releases in the last 24 hours, and I'm capturing the migration notes about the Pillow constraint warning in the Dockerfile. 现在继续处理剩余的硬件和平台支持项，包括 Cambricon MLU 后端、Ascend NPU multimodal 支持，以及 DeepSeek-V4 的相关内容，这些都在各自的开发阶段或路线规划中。

对于扩散模型的支持，我在列出 NVIDIA HuggingFace 上的在线模型需要支持的情况，以及 MAGI-2 的可选 1080p 输出功能和 Sol-Attn2 的相关实验性实现。

接下来要处理性能与优化部分，涵盖已合并或正在审查的 PR，其中 MAGI-2 在 Blackwell 架构上通过直接 NVLink 配置和 CUDA bf16x3 门控实现了显著的性能提升。

MAGI-2 和 MiniMax-H3 在 4× B300 上分别达到 30% 和 38% 的请求时间减少。NVFP4 KV 缓存在混合 SWA 模型中修复了 Float4_e2m1fn_x2 的实现错误，使其能够正常工作。

混合 SWA KV 池为 MLA/DSA 交错架构提供了原生支持，比如 12 层 Full DSA 加上 30 层 SWA MLA 的组合。EAGLE 投机解码通过将每步 CUDA 图输出直接复制到最终表来优化内存。

DFlash 消除了每次草稿前向传播中的填充内核启动开销，通过复用非填充 token 计数和缓存标量张量分配。KDA CuTeDSL 在紧凑的 ragged 验证中启用了融合的 CuTeDSL 验证内核。

对于 Cambricon MLU 后端，在 eager 模式下直接调用符合条件的自定义操作可以减少 NPU 上的调度开销。在 Nomas 的扩散主干上，应用了 Hopper FA3 BCG、位精确 QKV Norm+RoPE+pack 和 SP≥2 打包 QKV A2A 等 SM90 优化。

当跨并发用户批处理编辑时，停止图像混合以防止混叠问题。同时还在进行的工作包括统一内存架构，将全注意力 KV、滑动窗口 KV 和递归状态统一到单一 GPU 内存区域中。

此外还有 PD 分离功能，通过延迟解码 KV 分配和后期解码 DP 放置来减少预填充队列等待时间。对于循环变换器的流水线并行处理，正在探索解循环并按层工作量分割的方法。

还有一个统一模型加载接口的 RFC，旨在整合 Raw、Snapshot、VMM 和实时更新等多种加载路径。稳定性方面，DeepSeek-V4.1 在处理 `items_offset_list` 为空的多模态嵌入时会导致调度器崩溃，影响所有 TP/EP 工作进程。RTX 50 系列显卡使用 CUDA 13 轮子无法运行任何模型。Dockerfile 中的 Pillow 升级允许 13.x 版本，尽管存在约束限制。

NGRAM 投机解码在启用确定性推理时会产生非确定性结果。HiCache SWA 主机池从小设备池大小调整，导致空闲前缀过早耗尽主机层。混合 Mamba 和 EAGLE 的 KV 缓存大小调整错误会错误地归咎于静态内存分数分配。

Vendored flash_attn 缺少上游修复，可能导致正确性问题。调度器在处理忽略 EOS 的请求时充入完整计算资源，即使 KV 内存已释放。EAGLE 投机解码在 Ampere 架构上挂起，阻止该架构用户使用投机解码功能。CI 状态显示 1 个损坏、19 个不稳定。

CI 状态有 910 个最近修复的测试，不稳定测试追踪保持活跃。Blackwell 支持正在快速成熟，对于 RTX PRO 6000 或 B300 GPU 用户应关注 #60660 和 Sol-Attn2 PR，扩散工作负载可获得显著延迟改进。

用户需验证 CUDA 轮子和 SM 版本兼容性，SM120 在当前 CUDA 13 轮子下需要特殊处理。扩散服务已成为一流工作负载，多个 PR 优化了 HiDream-O1 和 MAGI-2 的冷启动、批处理正确性和工作进程启动。EAGLE 投机解码在 Ampere 上不稳定，生产环境应避免使用。基础镜像需固定以防 Pillow 版本不匹配。

统一内存 RFC 将改变 KV、滑动窗口注意力和循环状态的内存分配方式，需要监控迁移说明。摘要生成自 2027 年 1 月 1 日的 github.com/sgl-project/sglang 数据。
</think>


# SGLang 技术速报 — 2027-01-01

## 1. 今日要点

SGLang 社区正在同步推进内存效率优化和 Blackwell GPU 支持。混合 SWA 模型的 NVFP4 KV 缓存正走向成熟，同时多个 PR 针对 Blackwell（RTX PRO 6000、B300）上的扩散模型，引入了 Sol-Attn2 和 CUDA 内核融合等优化。在基础设施层面，CI 稳定性仍是最活跃的讨论话题——602 条评论追踪不稳定的测试；一个新的 RFC 提议整合碎片化的模型加载接口。

---

## 2. 版本发布与破坏性变更

| 项目 | 描述 | 链接 |
|------|-------------|------|
| 无新版本发布 | 过去 24 小时内无标签版本。 | — |

**迁移注意事项：**
- **Pillow 版本约束警告**：公共 Dockerfile 可能会解析到 Pillow 13.x，尽管依赖中声明了 `pillow<13`（#50989）。锁定精确镜像版本的用户请审计其基础层。
- **SM120（RTX 50 系列 Blackwell）兼容性**：CUDA 13 轮子开箱即不支持 SM120（#49209）。详见 #60660 获取当前可用配置。

---

## 3. 新模型与硬件支持

| 功能 | 详情 | 状态 | 链接 |
|---------|--------|--------|------|
| **RTX PRO 6000 Blackwell（SM120）** | 正在进行性能特征分析；内核设置和内存默认值因 PCIe 拓扑而异 | 活跃追踪 | [#60660](https://github.com/sgl-project/sglang/issues/60660) |
| **Cambricon MLU 后端** | MLU（NPU）后端集成的路线图已开启 | RFC | [#45615](https://github.com/sgl-project/sglang/issues/45615) |
| **Ascend NPU 多模态** | Ascend NPU 模型支持及服务功能的 Q4 2026 路线图 | 活跃 | [#43519](https://github.com/sgl-project/sglang/issues/43519) |
| **DeepSeek-V4 dLLM 服务** | 承接 #14199；全序列模型获得基线兼容性；优先修复崩溃再推进新功能 | 路线图 | [#39499](https://github.com/sgl-project/sglang/issues/39499) |
| **Diffusion: omni-dreams** | 将支持来自 NVIDIA HuggingFace 的在线模型 | TODO | [#27214](https://github.com/sgl-project/sglang/issues/27214) |
| **MAGI-2 1080p Preview 优化** | 使用现有 Preview refiner 权重添加可选 1080p 输出 | PR 开放中 | [#63521](https://github.com/sgl-project/sglang/pull/63521) |
| **Sol-Attn2 for Blackwell** | MAGI-2 和 MiniMax-H3 在 Blackwell GPU 上的实验性注意力后端 | PR 开放中 | [#63541](https://github.com/sgl-project/sglang/pull/63541) |

---

## 4. 性能与优化

### 已合并 / 审核中（PR）

| 范围 | 优化 | 影响 | 链接 |
|-------|-------------|--------|------|
| **MAGI-2 / Blackwell** | Direct NVLink EP2/4/8、CUDA bf16x3 gate 和 MoE workspace、非对称 Split-KV、Blackwell Refiner/VAE 解锁 | 4 个专注提交，零新增环境变量，保持 `quality="exact"` | [#63622](https://github.com/sgl-project/sglang/pull/63622) |
| **MAGI-2 / Blackwell** | Sol-Attn2：MAGI-2 T2VA 请求时间减少 **30%**，MiniMax-H3 在 4× B300 上减少 **38%** | 显著的延迟收益 | [#63541](https://github.com/sgl-project/sglang/pull/63541) |
| **NVFP4 KV 缓存** | 修复混合 SWA 模型中 Float4_e2m1fn_x2 的 `fill_cuda` NotImplementedError | 为 HyV4-flash 等类似架构启用 NVFP4 | [#49928](https://github.com/sgl-project/sglang/pull/49928) |
| **混合 SWA KV 池** | 面向 MLA/DSA 交错架构的原生 `SWAKVPool`（例如 12 层 Full DSA + 30 层 SWA MLA） | 更清晰的混合模型内存管理 | [#54153](https://github.com/sgl-project/sglang/pull/54153) |
| **EAGLE 投机解码** | 将每步 CUDA 图输出直接复制到最终表，避免重复拷贝 | 减少投机采样中的内存带宽浪费 | [#63581](https://github.com/sgl-project/sglang/pull/63581) |
| **DFlash** | 跨草稿前向传播复用非填充 token 计数；缓存标量张量分配 | 消除每草稿前向传播中的填充内核启动 | [#63583](https://github.com/sgl-project/sglang/pull/63583) |
| **KDA CuTeDSL** | 为 Kimi-K3（69 层 KDA）的紧凑 ragged 验证启用融合 CuTeDSL verify 内核 | 避免回退到更慢的内核路径 | [#61283](https://github.com/sgl-project/sglang/pull/61283) |
| **MLU 运行时** | 在 Cambricon MLU 后端的 eager 模式下直接调用符合条件的自定义算子 | 减少 NPU 上的调度开销 | [#63595](https://github.com/sgl-project/sglang/pull/63595) |
| **Diffusion / Nomas** | Hopper FA3 BCG、位精确 QKV Norm+RoPE+pack、SP≥2 打包 QKV A2A | Nomas 扩散主干的 SM90 优化 | [#61808](https://github.com/sgl-project/sglang/pull/61808) |
| **Diffusion / HiDream** | 跨并发用户批量编辑时停止图像混合 | 启用批处理时的正确性修复 | [#63725](https://github.com/sgl-project/sglang/pull/63725) |

### 进行中（Issues）

| 领域 | 描述 | 链接 |
|------|-------------|------|
| **统一内存** | 全注意力 KV、滑动窗口 KV、循环状态共用单一 GPU 内存区域，消除固定分区 | [#49944](https://github.com/sgl-project/sglang/issues/49944) |
| **PD 分离** | 延迟解码 KV 分配 + 后期解码 DP 放置，减少预填充队列等待时间 | [#58699](https://github.com/sgl-project/sglang/issues/58699) |
| **循环变换器的 PP Prefill** | 展开循环并按层工作分割，用于流水线并行 | [#61394](https://github.com/sgl-project/sglang/issues/61394) |
| **收敛模型加载接口** | RFC：统一 Raw、Snapshot、VMM 和实时更新加载路径 | [#62349](https://github.com/sgl-project/sglang/issues/62349) |

---

## 5. 稳定性与回归

| 严重性 | 问题 | 影响 | 修复 PR？ |
|----------|-------|--------|---------|
| 🔴 **高** | DeepSeek-V4.1 多模态 embedding 路径中 `items_offset_list` 为 `None` 时调度器崩溃——所有 TP/EP worker 连带宕机 | 并发中止流下容器重启 | 暂无（#47218） |
| 🔴 **高** | SM120（RTX 50 系列）使用 CUDA 13 轮子无法开箱运行任何模型 | 阻止 Blackwell 消费级 GPU 使用 | #60660 追踪中 |
| 🔴 **高** | Dockerfile 升级 Pillow 后允许 13.x 尽管存在 `pillow<13` 约束——运行时破坏风险 | 生产镜像中意外 Pillow 版本 | 暂无（#50989） |
| 🟡 **中** | `--enable-deterministic-inference` 下 NGRAM 投机解码非确定性 | 破坏可重现性保证 | 暂无（#50395） |
| 🟡 **中** | HiCache SWA 主机池按小设备池大小扩容——空闲前缀前缀过早耗尽主机层 | DeepSeek-V4 场景下主机内存浪费、缓存效能降低 | 暂无（#42548） |
| 🟡 **中** | 混合 Mamba + EAGLE：KV 缓存大小错误将问题归咎于 `--mem-fraction-static` 而实际是 Mamba 状态缓存的锅 | 误导性错误信息，无法正确配置 | 暂无（#47830） |
| 🟡 **中** | Vendored flash_attn 缺少上游修复：#3169 之前的 32 位 LSE/oaccum 偏移量及 `_clamp_local_window`（#3173） | 受影响内核的潜在正确性问题 | 暂无（#54052） |
| 🟢 **低** | #56979 后调度器对 `ignore_eos` 请求全额计费，关闭队列时 KV 内存已释放 | 混合负载下吞吐量次优 | 暂无（#63689） |
| 🟢 **低** | EAGLE 投机解码在 Ampere（2× A2，TP=2）的 `tree_speculative_sampling_target_only` 中挂起 | 阻止 Ampere 用户使用投机解码 | 暂无（#35822） |

**CI 状态**：1 个 broken、19 个 flaky、910 个 recently fixed（#17050）。不稳定性测试追踪保持活跃，使用 Claude Code babysit 工作流维护（#42752）。

---

## 6. 应用开发者须知

| 要点 | 详情 |
|----------|--------|
| **Blackwell 支持快速成熟** | 若目标是 RTX PRO 6000 或 B300 GPU，请关注 #60660 和 Sol-Attn2 PR #63541——扩散工作负载可获得 30–38% 的延迟改进。 |
| **验证 CUDA 轮子和 SM 版本** | SM120（RTX 50 系列）需要当前 CUDA 13 轮子以外的特殊处理。不要假设开箱即用兼容性。 |
| **扩散服务已成为一等公民** | 本轮多个 PR 瞄准扩散冷启动、批处理正确性（#63725）和 worker 启动（#62070）。若服务 HiDream-O1 或 MAGI-2，请测试最新 `main`。 |
| **Ampere 上投机解码不稳定** | EAGLE 投机解码在 Ampere（A2、A100 等）上挂起。在 #35822 解决前，生产环境应避免使用。 |
| **固定基础镜像版本** | Dockerfile 中的 Pillow 版本不匹配（#50989）意味着自动构建镜像可能意外损坏。请锁定到已知可用的摘要（digest）。 |
| **关注统一内存 RFC** | 长期统一内存工作（#49944）将改变 KV、滑动窗口注意力和循环状态之间的内存分配方式——请留意迁移说明。 |

---

*数据来源：github.com/sgl-project/sglang，截至 2027-01-01。*

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to:
1. Translate the content into natural, fluent Simplified Chinese
2. Preserve all formatting, structure, tables, links, code references
3. Keep technical terms, project names, version numbers, URLs, PR/issue references in their original form
4. Use professional Chinese technical register

Let me translate section by section.
</think>




# llama.cpp 资讯速览 — 2027-01-01

## 1. 今日要点

v1.3.0 正式发布，新增大量模型支持（Aion Instruct、GLM-5.4、MiniCPM-o 5.5、Granite Docling V2、Glimmer 1.5、HY4 Flash DFly2），同时对 MoE 缓存进行了重大改造：新增磁盘后备主机层、预热机制及自动适配功能。性能方面，OpenCL 闪存注意力在 GQA-2 场景（head size 128）下实现了显著加速（PR #36408），另有多个后端专用内核优化正在 review 中。

---

## 2. 发布版本与重大变更

| 构建 | 内容 |
|---|---|
| **v1.3.0** | 新增 Aion Instruct、Quark、Mistral NemoChonk Nano/Flash、GLM-5.4、MiniCPM-o 5.5、Granite Docling V2、Glimmer 1.5、HY4 Flash DFly2 模型支持。引入 BF16 激活、稀疏 KV 卸载，以及磁盘后备 MoE 主机缓存层（含预热与自动适配）。 |
| b13877 | OpenCL：加速 GQA-2 场景下 head size 128 的解码闪存注意力。 [#36408](https://github.com/ggml-org/llama.cpp/pull/36408) |
| b13876 | SYCL：在每个分组的 K/V 行列表末尾停止 DPAS FA 内核。 [#36074](https://github.com/ggml-org/llama.cpp/pull/36074) |
| b13875 | Jinja：支持 `le` 测试及过滤器中的比较别名。 [#36435](https://github.com/ggml-org/llama.cpp/pull/36435) |
| b13868 | Jinja：在 `sort`、`min`、`max`、`unique`、`sum`、`join`、`map` 中将 `attribute=none` 视为未设置。 [#36424](https://github.com/ggml-org/llama.cpp/pull/36424) |

**迁移提示：** Jinja 数组过滤器对 `none` 属性的处理方式变更是行为级更新——依赖此前静默忽略行为的下游模板可能需要调整。

---

## 3. 新模型与硬件支持

- **Aion Instruct、Quark、Mistral NemoChonk Nano/Flash** — v1.3.0 新增支持的模型系列。
- **GLM-5.4、MiniCPM-o 5.5、Granite Docling V2、Muse Glimmer 1.5、HY4 Flash DFly2** — 均为 v1.3.0 新增。
- **逐层专家数量（`n_expert_arr`）** — PR #33735 引入了非均匀剪枝 MoE GGUF 模型支持，各层可拥有不同的路由专家数量（如 Ergo 1.0 Compact）。 [[PR #33735](https://github.com/ggml-org/llama.cpp/pull/33735)]
- **MongrelKV v1/v2** — PR #36268 在 libllama 中添加了与线格式无关的稀疏层 KV 及混合循环状态 API，并配套 llama-server 接口。 [[PR #36268](https://github.com/ggml-org/llama.cpp/pull/36268)]
- **Adreno X1E 投机解码** — OpenCL 现已通过 QCOM dp4a GEMM 库支持 2–31 token 批次的投机解码。 [[PR #36245](https://github.com/ggml-org/llama.cpp/pull/36245)]

---

## 4. 性能与优化

| PR | 领域 | 变更 |
|---|---|---|
| [#36297](https://github.com/ggml-org/llama.cpp/pull/36297) | **CUDA MMQ** | Q4_K/Q5_K MoE expert `MUL_MAT_ID` 新内核，加速提示处理——当 token 分散在多个 expert 时避免共享内存拷贝开销。 |
| [#36369](https://github.com/ggml-org/llama.cpp/pull/36369) | **CUDA K-quant** | 修复精度损失：非 MMA 设备上以 FP32 而非 FP16 乘以 Q8_1 分块 scale。解决 [#36151](https://github.com/ggml-org/llama.cpp/issues/36151)。 |
| [#36035](https://github.com/ggml-org/llama.cpp/pull/36035) | **Metal 4** | `kernel_mul_mm_tensor` / `kernel_mul_mm_tensor_direct` 添加 Split-K 分区 + FP32 归约，改善网格未填满场景下的利用效率。 |
| [#36466](https://github.com/ggml-org/llama.cpp/pull/36466) | **HIP / RDNA 3.5** | Q6_K MMQ 批处理上限提升至 512，修复 `ne11 > 1024` 时约 21.5% 的 prefill 性能回退（Phi-4-mini Q6_K 上观测到）。 |
| [#36461](https://github.com/ggml-org/llama.cpp/pull/36461) | **Vulkan** | 在 `mul_mm` 循环中保持 f16 累加器紧凑存储——消除 AMD Renoir 集成显卡上的寄存器溢出开销。 |
| [#36470](https://github.com/ggml-org/llama.cpp/pull/36470) | **Jinja** | `title()` 现遵循 Python `str.title()` 语义（非字母字符后跟字母→大写），修复 `"a-b"` → `"A-B"` 问题。 |
| [#36357](https://github.com/ggml-org/llama.cpp/pull/36357) | **OpenCL / Adreno A6x** | Bug 修复：q4_0 GEMM 输出现通过父缓冲区写入，修复 Adreno 619 上的静默数据丢失。 |
| [#35954](https://github.com/ggml-org/llama.cpp/issues/35954) | **SYCL / Arc Pro B70** | 进行中：为 Arc Pro B70 上的 Qwen4 MoE 推理规划优化方案。 |

---

## 5. 稳定性与回退问题

**严重 — 硬崩溃，暂无修复 PR：**
- **#36051 / #35476** — Muse Glimmer 1.5 30B + DFlash-2 drafter 在大提示词（74K–190K tokens）prefill 阶段触发 CUDA 非法内存访问。在官方 Windows b13714/b13723 及本地 Linux 构建上均可复现；关闭 drafter 后 0/40 次故障。 [[#36051](https://github.com/ggml-org/llama.cpp/issues/36051)] [[#35476](https://github.com/ggml-org/llama.cpp/issues/35476)]
- **#28777** — DFlash2 + `--split-mode tensor` 在图分配阶段触发 `GGML_ASSERT`（位于 `ggml-backend-meta.cpp`）。使用 `--split-mode layer` 正常。 [[#28777](https://github.com/ggml-org/llama.cpp/issues/28777)]

**高优先级 — 输出错误：**
- **#33751** — Qwen4-35B-A3B 贪婪输出在 `/v1/chat/completions` 中依赖于提示批分割方式，但在 `/completion` 中无此问题；非 chat parser 导致。 [[#33751](https://github.com/ggml-org/llama.cpp/issues/33751)]
- **#36207** — POWER9 VSX `ggml_vec_dot_iq1_s_q8_K` 计算错误，导致所有 GPU 后端在 IQ1_S MUL_MAT 上失败。 [[#36207](https://github.com/ggml-org/llama.cpp/issues/36207)]

**中优先级 — 性能回退：**
- **#33084** — 自 ~v1.0.0-dev 起，SYCL 多 token 处理在 Linux x86_64 上慢约 2 倍。 [[#33084](https://github.com/ggml-org/llama.cpp/issues/33084)]
- **#32399** — Intel Docker 镜像升级后（IGC 2.42.6 / NEO 26.40），SYCL 32K token MoE 提示处理在 Arc Pro B65 上慢约 15%。 [[#32399](https://github.com/ggml-org/llama.cpp/issues/32399)]

**低优先级 — 静默异常：**
- **#36187** — 共享 GPU 显存接近满时，CUDA 在 Windows 上保存对话时崩溃。 [[#36187](https://github.com/ggml-org/llama.cpp/issues/36187)]
- **#33039** — Windows ROCm 10.0 发布 zip 缺少 ROCm 库，导致静默降级为 CPU 推理而非给出明确错误提示。 [[#33039](https://github.com/ggml-org/llama.cpp/issues/33039)]

---

## 6. 对应用开发者的影响

- **如果你在 CUDA 上运行 MoE 模型：** PR #36297 的 Q4_K/Q5_K expert 新 MMQ 内核合并后将显著改善 prefill 吞吐，请持续关注。
- **如果你在 Apple Silicon 上使用 Metal 4：** Split-K 优化（PR #36035）将改善此前 GPU 利用不足的小批量高上下文场景的推理效率。
- **如果你在 llama-server 中使用 Jinja 模板：** `title()` 和数组过滤器 `none` 属性处理变更为行为更新——请审查使用了这些过滤器的模板。
- **如果你在多卡 tensor-parallel 环境下使用 DFlash-2 投机解码：** 在 #28777 修复前请勿使用 `--split-mode tensor`，暂时改用 `--split-mode layer`。
- **如果你在 CUDA 上运行 Muse Glimmer + DFlash-2：** 大提示词工作流目前存在安全风险（CUDA 非法内存访问）。在回归问题修复前，生产环境请勿使用该组合。
- **如果你要评估 HY4 Flash DFly2 模型：** v1.3.0 为推荐基准版本——早期构建缺少所需的稀疏 KV 卸载支持。
- **如果你在 Intel Arc 上使用 SYCL：** Arc Pro B70 优化工作（#35954）表明 Qwen4 MoE 吞吐将有实质性提升——可评估当前状态或等待相关 PR 序列合入。

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to:

1. Output ONLY the translation - no preamble, no explanation, no markdown fences
2. Preserve the Markdown structure exactly
3. Keep URLs, numbers, dates, project names, etc. verbatim
4. Use natural technical Chinese

Let me translate section by section:

Title: "Ollama Digest — 2027-01-01" → "Ollama 技术速报 — 2027-01-01"

Section 1: Today's Highlights
"Highlights" → "今日要闻"
Need to translate the paragraph naturally

Section 2: Releases & Breaking Changes
Table headers and content
"No new release" → "今日无新版本发布"
"Tool-call number handling" → "工具调用数值处理"
"Context auto-sizing" → "上下文自动调整"

Section 3: New Model & Hardware Support
Table with changes

Section 4: Performance & Optimization
Tables with "Landed or Merged" and "Open Work"

Section 5: Stability & Regressions
Critical, High, Medium sections

Section 6: What This Means for Application Developers
Bullet points about implications

Let me translate this carefully:
</think>


# Ollama 技术速报 — 2027-01-01

## 1. 今日要闻

Ollama 维护团队在 2026 年年末完成了一系列可靠性修复：PR #21151 解决了长期存在的模型加载竞态问题——当发起加载的客户端在另一请求等待同一模型时断开连接，模型加载会意外中止。与此同时，工具调用参数中的数值精度问题（历史上一直是静默数据损坏的来源）现已通过 OpenAI 兼容端点和本地模型解析器的全链路修复得到解决（PR #21174、#20970、#21051）。桌面应用在 macOS 和 Windows 上的更新基础设施也经历了全面重构，确保原地升级稳定可靠，并正确恢复窗口状态。

---

## 2. 版本更新与破坏性变更

| 变更类型 | 详情 | 参考 |
|---------|------|------|
| **无新版本** | 过去 24 小时内无版本发布 | — |
| 工具调用数值处理 | Go SDK 调用方现在接收 `json.Number` 而非 `float64` 作为工具参数和 schema；若调用方对这些值执行算术运算，必须相应适配 | [PR #21174](https://github.com/ollama/ollama/pull/21174) |
| 上下文自动调整 | 默认上下文分配现在使用 llama.cpp 的 `--fit` 参数选择可用内存能容纳的最大上下文，替代旧的固定档位（4k/32k/256k） | [PR #20883](https://github.com/ollama/ollama/pull/20883) |

---

## 3. 新模型与硬件支持

| 领域 | 变更 | 说明 |
|------|------|------|
| **MoE 专家缓存** | PR #21038 启用当 MoE 模型无法完整加载到 GPU 时自动在 RAM 中缓存常用专家 | 单块独立 CUDA GPU、单一请求槽位；无需 Modelfile 配置变更 |
| **视觉模型上下文处理** | PR #21113 修复视觉模型上下文填满时响应截断问题；`chatPrompt` 现预留答案空间 | 修复 #16851 引入的回归；影响 `qwen3.5` 等多模态模型 |
| **Inkling2 工具名称** | PR #20082 接受包含 `__` 的工具名称（如 Home Assistant 的 `media_player__HassMediaPause`） | 此前截断逻辑会拒绝有效工具名称 |
| **Kitty 图形协议** | PR #21147 扩展 `kittyTerminal()` 检测以包含 `TERM=xterm-witty` / `TERM_PROGRAM=witty` | 启用 Witty 终端内联图像 |

今日无新硬件后端支持公告。

---

## 4. 性能与优化

### 已合并

| 优化项 | 影响 | 参考 |
|--------|------|------|
| **GPU 后端采样（每请求）** | 消除每解码步骤将完整词表 logits 拷贝至 CPU（约 Qwen3 每个槽位 151k × 4 字节） | [PR #21145](https://github.com/ollama/ollama/pull/21145)（开放中，待合并） |
| **MoE 专家自动缓存** | 将注意力层保留在 GPU 上，同时将路由专家缓存在主机 RAM 中；降低受限 GPU 上文本生成的延迟 | [PR #21038](https://github.com/ollama/ollama/pull/21038) |
| **自适应上下文调整** | 使用 llama.cpp `--fit` 在首次模型加载时用最大可用上下文填满内存 | [PR #20883](https://github.com/ollama/ollama/pull/20883) |
| **共享流式代码路径** | 补全和对话现在共享请求/流逻辑；tokenize/detokenize 共享请求代码 | [PR #21179](https://github.com/ollama/ollama/pull/21179) |
| **Windows 安装程序验证** | Windows 更新期间新增进度 UI；服务器在准备阶段继续运行 | [PR #21076](https://github.com/ollama/ollama/pull/21076) |

### 进行中

| 优化项 | 状态 | 参考 |
|--------|------|------|
| **调度器死锁修复** | 待 review；驱逐目标被并发请求复活时导致待处理加载永久阻塞 | [Issue #17408](https://github.com/ollama/ollama/issues/17408) |
| **`ignore_eos` 基准测试** | 服务基准测试中固定 token 生成的特性请求 | [Issue #21109](https://github.com/ollama/ollama/issues/21109) |
| **短语循环重复检测** | 当前 token 重复检查无法捕获多 token 循环；建议增强 `llm/llama_server.go` | [Issue #21164](https://github.com/ollama/ollama/issues/21164) |

---

## 5. 稳定性与回归问题

### 严重 — 进行中

| 问题 | 严重级别 | 描述 | 临时方案 | 修复 PR |
|------|----------|------|----------|--------|
| **驱逐时调度器死锁** | 🔴 严重 | 当驱逐目标被并发请求复活时，待处理加载永久阻塞（在 0.31.1 上可复现，main 分支逻辑未变） | 避免在内存压力下加载模型 | — |
| **CUDA OOM 回归** | 🔴 严重 | GLM 5.3 Flash 在 RTX 6000 PRO 上从 0.40.25 升级到 0.40.26 后 OOM | 回退至 0.40.25 | — |

### 高优先级 — 进行中

| 问题 | 严重级别 | 描述 | 修复 PR |
|------|----------|------|---------|
| **RX 9070 ROCm 回归** | 🟠 高 | Windows 10 上 0.24.0 → 0.30.6 后约 53 tok/s 大幅下降；影响 gfx1201 | — |
| **Arc 130V `ggml_vulkan: device lost`** | 🟠 高 | 自 0.40.x 起 gemma4:12b 在 Intel Arc 130V 集显上崩溃；0.34.4 正常 | — |
| **客户端断开时模型加载中止** | 🟠 高 | 加载绑定到发起请求的上下文；即使另一客户端等待同一模型也会中止 | [PR #21151](https://github.com/ollama/ollama/pull/21151)（2027-01-01 合并） |
| **Token 重复限制错误** | 🟠 高 | 某些提示词触发 `Error: prediction aborted, token repeat limit reached` | — |

### 中优先级 — 进行中或近期关闭

| 问题 | 状态 | 描述 | 修复 PR |
|------|------|------|---------|
| **falcon3:10b 空响应** | 开放中 | 随机返回空响应；疑似结构化输出问题 | — |
| **Windows 上 OLLAMA_MODELS** | 已关闭 | Windows 上环境变量不生效 | — |
| **工具调用数值精度（Go API）** | 已关闭 | 64 位整数静默取整；影响 ID 和金融数据 | [PR #21174](https://github.com/ollama/ollama/pull/21174) |
| **DeepSeek V4.1 解析器精度** | 已关闭 | 大整数工具参数丢失精度 | [PR #20452](https://github.com/ollama/ollama/pull/20452) |
| **模型选择器中 UTF-8 退格** | 已关闭 | 非 ASCII 字符退格在过滤器中留下无效 UTF-8 | [PR #21162](https://github.com/ollama/ollama/pull/21162) |

---

## 6. 对应用开发者的影响

**今日落地的可靠性改进：**

- 模型加载对客户端断连的抗性增强；在代理层或不稳定连接环境下运行长推理任务的 Agent 不再会遭遇意外的模型驱逐循环。 ([PR #21151](https://github.com/ollama/ollama/pull/21151))

**工具调用数据完整性已修复：**

- 如果你的 Agent 依赖工具结果中的数字 ID（如数据库记录查询、金融计算），静默取整漏洞现已关闭。如果你使用 Go SDK，请确认下游代码能正确处理 `json.Number`。 ([PR #21174](https://github.com/ollama/ollama/pull/21174))

**内存利用率自动提升：**

- 单 GPU 配置下的 MoE 模型现在无需配置变更即可在主机 RAM 中自动缓存常用专家，降低活跃工作负载的每 token 延迟。上下文分配也将自动调整以填满可用 VRAM。 ([PR #21038](https://github.com/ollama/ollama/pull/21038), [PR #20883](https://github.com/ollama/ollama/pull/20883))

**注意以下回归问题：**

- 如果你在 Windows 上使用 AMD RX 9070（gfx1201）配合 ROCm，相比 0.24.0，0.30.x 的吞吐量显著下降。在问题解决前建议保持在 0.24.0。 ([Issue #16624](https://github.com/ollama/ollama/issues/16624))
- 如果你在 NVIDIA 混合 GPU 配置上运行，0.40.26 的 CUDA OOM 回归影响 GLM 及类似大模型；如受影响请锁定 0.40.25。 ([Issue #21117](https://github.com/ollama/ollama/issues/21117))
- 内存压力下的调度器死锁对多租户或高并发部署影响严重；密切监控内存余量。 ([Issue #17408](https://github.com/ollama/ollama/issues/17408))

**桌面应用用户体验改善：**

- macOS 和 Windows 用户将在更新期间看到规范的进度 UI，应用重启后将恢复之前的窗口状态（打开的聊天、设置等）。 ([PR #21072](https://github.com/ollama/ollama/pull/21072), [PR #21076](https://github.com/ollama/ollama/pull/21076), [PR #21172](https://github.com/ollama/ollama/pull/21172))

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to:

1. Translate the content accurately while maintaining the Markdown structure
2. Use natural technical Chinese appropriate for a Chinese developer newsletter
3. Keep URLs, code spans, issue/PR references, numbers, dates as-is
4. Preserve all Markdown formatting (headings, tables, lists, etc.)
5. Output ONLY the translation, no preamble or explanation

Let me translate section by section:

**Title:** LiteLLM Daily Digest — 2027-01-01

**Section 1: Today's Highlights**
- The community is resolving token accounting edge cases
- Two bugs involving cache_creation_tokens
- Feature request for wildcard-based custom provider discovery
- A2A agent gateway bug

**Section 2: Releases & Breaking Changes**
- No new releases
- Table of recently merged changes

**Section 3: New Model & Hardware Support**
- ModelPop AI, xAI Grok 5 Beta, Maple Proxy

**Section 4: Performance & Optimization**
- Tool search / deferred tool loading
- Named shadow eval API

**Section 5: Stability & Regressions**
- Multiple tables of issues by severity

**Section 6: What This Means for Application Developers**
- 5 numbered points

Let me translate carefully:
</think>


# LiteLLM 每日简报 — 2027-01-01

## 1. 今日要闻

LiteLLM 社区正在积极修复 Responses API 中的 token 计费边界情况——两个涉及 `cache_creation_tokens` 错误上报的 bug 被提交，且修复 PR（#62927）在 24 小时内已提交。同时，自定义 Provider 模型发现的通配符支持（#20064）仍在持续引发讨论（12 条评论，13 个 👍），反映出社区对静态 `config.yaml` 条目之外更灵活模型路由方案的强烈需求。此外，Proxy 的 A2A Agent 网关存在一个正确性问题（#49869）：JSON-RPC 错误会泄漏 HTTP 400 状态码，而非遵循 JSON-RPC 2.0 规范返回错误信封。

---

## 2. 版本发布与破坏性变更

**过去 24 小时内无新版本发布。** 但以下近期合并的变更可能会影响运行旧版本的部署：

| PR | 描述 | 风险 |
|----|------|------|
| [#62914](https://github.com/BerriAI/litellm/pull/62914) | 修正 Grok 5 Beta 批量调用和图像输入费率，与 xAI 官方定价对齐 | 低 — 仅涉及定价 |
| [#59016](https://github.com/BerriAI/litellm/pull/59016) | 将缓存分区和 SpendLogs 账本拆分回退至 `rc/1.114.0`；缓存键格式改为 `hash:hash` | 中 — 改变缓存键格式 |
| [#37691](https://github.com/BerriAI/litellm/pull/37691) | 将配置的 DB 连接参数应用到只读副本 URL（此前会被忽略） | 低 — 提升可靠性 |

---

## 3. 新模型与硬件支持

| PR / Issue | 模型 / Provider | 说明 |
|------------|------------------|------|
| [#57040](https://github.com/BerriAI/litellm/pull/57040) | **ModelPop AI** (`modelpop.dev/v1`) | 新增 `openai_like` Provider；遵循 12 文件最小 Provider 结构 |
| [#62928](https://github.com/BerriAI/litellm/pull/62928) | **xAI Grok 5 Beta** | 新增显式批量费率；移除图像 token 费率（xAI 无独立图像费率） |
| [#58962](https://github.com/BerriAI/litellm/issues/58962) | **Maple Proxy** | 特性请求：为一站式本地飞地证明 Proxy 添加原生 `maple/<model>` 支持 |

---

## 4. 性能与优化

过去 24 小时内无性能相关的 PR 或 Issue 提交。以下积压项目仍与优化工作相关：

- **#40567** — 对原生不支持的工具搜索/延迟加载工具进行支持（积压中，功能增强）
- **#62590** — PUT/GET 幂等的命名影子评估 API，支持可选的 `config.yaml` 声明（P3，工程量较大）

---

## 5. 稳定性与回归问题

按严重程度和时效性排序：

### 严重 / 高优先级

| Issue | 标题 | 优先级 | 状态 | 修复 PR |
|-------|------|--------|------|---------|
| [#49869](https://github.com/BerriAI/litellm/issues/49869) | A2A 网关对 JSON-RPC 错误返回 HTTP 400 而非 200 加错误对象 | P2 | Open | — |
| [#42757](https://github.com/BerriAI/litellm/issues/42757) | Router：`fetch_stream()` 在 Gemini/Vertex 延迟流上失败时跳过 failure callbacks 和冷却机制 | P2 | Open | — |
| [#52589](https://github.com/BerriAI/litellm/issues/52589) | Responses 流断开时本地 token 价格估算会将未缓存的 Provider 用量计为已缓存 | P2 | Open | — |

### 中等优先级（近期更新）

| Issue | 标题 | 优先级 | 状态 | 修复 PR |
|-------|------|--------|------|---------|
| [#62875](https://github.com/BerriAI/litellm/issues/62875) | Responses usage 转换忽略 `cache_creation_tokens` — 缓存写入上报为 0 | P2 | Open | [#62927](https://github.com/BerriAI/litellm/pull/62927) |
| [#62868](https://github.com/BerriAI/litellm/issues/62868) | `cache_control` 未转换为 Azure Chat / Bedrock Mantle GPT-5.6+ 的 `prompt_cache_breakpoint` | P2 | Open | — |
| [#62870](https://github.com/BerriAI/litellm/issues/62870) | 请求级 `additional_drop_params` 覆盖而非合并部署级配置 | P2 | Open | — |
| [#62869](https://github.com/BerriAI/litellm/issues/62869) | Chat-to-Responses 桥接对标准 base64 文件块发送空的 `input_file` | P2 | Open | — |
| [#62539](https://github.com/BerriAI/litellm/issues/62539) | Messages-to-Chat 桥接对 OpenAI 拒绝的 schema 发送 `strict: true` | P2 | Open | — |
| [#31734](https://github.com/BerriAI/litellm/issues/31734) | SSO 用户计数功能异常（用户得到负数计数，其他用户无法登录） | Bug | Open | — |
| [#49215](https://github.com/BerriAI/litellm/issues/49215) | "团队内用户消费" 在 Spend Logs 被保留策略清理后统计不足 | P2 | Open | — |

### 已关闭（不再活跃）

| Issue | 标题 | 解决方案 |
|-------|------|----------|
| [#61880](https://github.com/BerriAI/litellm/issues/61880) | Prompt 压缩在 `/v1/messages` 上将 tool_result 视为用户请求处理 | Closed |
| [#62363](https://github.com/BerriAI/litellm/issues/62363) | `stream_chunk_builder` 在复用工具调用索引时泄漏之前的参数 | Closed |
| [#62656](https://github.com/BerriAI/litellm/issues/62656) | Responses 桥接在模型发出前序消息时丢弃函数调用 | Closed |
| [#60970](https://github.com/BerriAI/litellm/issues/60970) | `artifacts_enabled: false` 仍列出内置 Artifacts MCP 工具 | Closed |

---

## 6. 对应用开发者的影响

1. **Responses API 使用者应关注 token 计费准确性。** 两个 bug（#62875、#52589）影响 Responses 端点中的缓存 token 上报。如果你依赖 `prompt_tokens_details.cached_tokens` 或从 Responses 流获取成本数据，请在升级后验证用量报告。

2. **A2A Agent 网关调用方应兼容 JSON-RPC 规范错误信封。** 如果你正在基于 LiteLLM 的 `/a2a/{agent_id}` 端点构建 A2A 客户端，请在补丁发布前妥善处理带有 JSON-RPC 错误体的 `HTTP 400` 响应（见 #49869）。

3. **DB 只读副本的连接池配置可能失效。** 如果你为只读副本 URL 配置了连接池限制但观察到连接数无界增长，#37691（已合并）的修复将解决此问题。

4. **通配符自定义 Provider 路由正在评估中。** #20064 中的特性请求提议在 `model_list` 中使用 `my-custom-service/*` 这样的条目。如果你运行多租户或按需路由场景，这将省去预先注册每个模型变体的麻烦。

5. **新 Provider 集成即将到来。** ModelPop AI 支持（#57040）和 Maple Proxy 集成（#58962）正在推进中，将进一步扩大 LiteLLM 可原生管理的 OpenAI 兼容后端范围。

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

<think>用户要求将英文技术报告翻译成简体中文。我需要：

1. 翻译所有标题和正文内容
2. 保持 Markdown 结构不变
3. 保留所有链接、代码引用、项目名称等
4. 使用自然的技术中文表达
5. 输出只有翻译结果，不添加任何解释或说明

让我逐段翻译：

标题和日期需要翻译为中文

### 1. 今日要闻 -> 保持英文日期格式

### 2. 发布与重大变更

### 3. 新模型与硬件支持

### 4. 性能与优化

### 5. 稳定性与回归问题

### 6. 对应用开发者的意义

内容翻译时注意：
- 技术术语保持一致
- "Unsloth" 保持原样
- PR/Issue 编号保持原样
- URL 保持原样
- 数字和日期保持原样
- 使用中文标点符号

开始翻译：
</think>


## Unsloth 技术简报 - 2027-01-01

### 1. 今日要闻

Unsloth v0.1.945-beta 携 350+ 项 Creative Studio 改进和更广泛的 Qwen4 GPU 性能优化发布。一个里程碑式的 PR（#23523）引入了 **Unsloth Agent**，为平台带来了本地多智能体编排、计划任务和记忆功能。稳定性仍是关注重点，Windows/AMD 内存余量处理和强制 `mmap` 加载导致的严重吞吐量下降问题仍在修复中。

### 2. 发布与重大变更

*   **v0.1.945-beta：Creative Studio 修复 + Qwen4 提速**
    *   这是 Unsloth Creative Studio 的重要更新，修复了 350+ 问题。模型首次运行时启动更快，用户在图片/视频/音频页面的工作内容会被保存，Qwen4 在更多 GPU 配置上的性能得到提升。
    *   [发布详情](https://github.com/unslothai/unsloth)

### 3. 新模型与硬件支持

*   **Qwen4 性能提升：** 最新测试版明确针对 Qwen4 进行了优化，改进了其在各种 GPU 配置上的加载和推理效率。
*   **Mac 上下文分配修复：** 一个关键修复（PR #29308）解决了 Mac 硬件上"刚好能装下"的模型上下文极低的问题（例如 Gemma 4 26B 在 24GB Mac 上仅有 768 个 token）。这大大提升了大型模型在 Apple Silicon 上的可用性。
    *   [PR #29308](https://github.com/unslothai/unsloth/pull/29308)
*   **Wan 2.2 采样器更新：** 通过 Wan 生成的视频片段现使用 `UniPC` 采样器，使 Studio 输出质量与模型原生结果保持一致，与之前的 Euler 采样器相比，亮度和对比度准确性有所提升。
    *   [PR #29331](https://github.com/unslothai/unsloth/pull/29331)

### 4. 性能与优化

*   **Unsloth Agent（重大功能）：** PR #23523 引入了原生多智能体框架。一个始终在线的 Supervisor 智能体可以将任务委托给本地 Subagents，充分利用 Studio 的工具和本地模型。这是工作流自动化的重要一步。
    *   [PR #23523](https://github.com/unslothai/unsloth/pull/23523)
*   **空闲轮询优化：** 一项重构（PR #29111）显著降低了 Unsloth 打开但空闲时的数据库和 API 活动，减少了不必要的开销。
    *   [PR #29111](https://github.com/unslothai/unsloth/pull/29111)
*   **云端定价透明化：** PR #29316 扩展了使用面板，展示超过 1650 个云端模型的真实成本，用 OpenRouter、Vercel 或 xAI 的实际计费替代了之前的估算费用。
    *   [PR #29316](https://github.com/unslothai/unsloth/pull/29316)

### 5. 稳定性与回归问题

*   **⚠️ 严重：RTX 3060（Windows）速度回退：** Issue #28774 报告了 2025/12/30 更新后严重的速度回退。Qwen4-35B-A3B 解码速度大幅下降。
    *   [Issue #28774](https://github.com/unslothai/unsloth/issues/28774)
*   **⚠️ 严重：强制 mmap 加载（Windows 集显）：** Issue #25647 详细描述了 v0.1.940 到 v0.1.941 的回归问题：应用覆盖用户设置强制对超尺寸模型使用 `mmap`，导致解码速度从约 22 tok/s 降至约 3 tok/s。
    *   [Issue #25647](https://github.com/unslothai/unsloth/issues/25647)
*   **高危：Windows 内存泄漏：** Issue #14487 报告 Drive C 每次使用后丢失 200-400 MB，且无法清除残留数据。
    *   [Issue #14487](https://github.com/unslothai/unsloth/issues/14487)
*   **高危：AMD/Windows 内存余量缺陷：** Issue #28293 发现一个缺陷：将 Linux 修复方案移植到 Windows 时引入的不必要 4 GB 内存余量，迫使 Qwen4-35B-A3B 进入更慢的加载模式，速度降低 2-3 倍。
    *   [Issue #28293](https://github.com/unslothai/unsloth/issues/28293)
*   **中危：语音模型显存管理：** Issue #28297 报告在聊天模型后加载语音模型会占满显存，导致 Qwen4 从 92-96 tok/s 降至 20-22 tok/s。
    *   [Issue #28297](https://github.com/unslothai/unsloth/issues/28297)

### 6. 对应用开发者的意义

*   **多智能体架构：** **Unsloth Agent**（PR #23523）的引入标志着平台正向支持复杂多智能体工作流方向发展。构建自动化或编排系统的开发者应评估此功能在任务委托和记忆状态管理方面的潜力。
*   **平台稳定性隐患：** 关于 NVIDIA/AMD Windows 桌面配置的速度回退报告（特别是强制 `mmap` 问题）表明，桌面配置上的推理可靠性仍在成熟阶段。在 Windows 工作站部署时，需注意 0.1.941+ 版本线的已知问题。
*   **Apple Silicon 就绪度提升：** Mac 上下文分配修复使大型模型（如 26B+）在显存受限的 Mac 上可用性大幅提升，扩大了 Unsloth Studio 的可行部署目标范围。
*   **成本可观测性：** 新的云端定价集成提供了更好的成本追踪功能，对于通过网关向外部提供商路由请求的应用至关重要。

</details>

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*
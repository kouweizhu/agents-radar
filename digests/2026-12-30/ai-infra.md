# AI 基础设施日报 2026-12-30

> 生成时间: 2026-12-30 02:57 UTC | 覆盖项目: 6 个

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## 横向对比

<think>The user wants me to translate this technical report from English to Simplified Chinese. I need to output ONLY the translation, no preamble, no explanation, no markdown fences around the whole output. I should preserve all Markdown structure, tables, formatting, URLs, code spans, etc.

Let me translate this carefully, maintaining the technical register and natural Chinese expression.

Key things to note:
- Technical terms should be translated naturally
- URLs, code, issue numbers stay as-is
- Tables need to be translated
- Headings translated
- Keep all formatting
- Use natural technical Chinese

Let me go through it section by section.
</think>


# AI 推理基础设施 — 跨项目文摘
**参考日期：** 2026-12-30 | **范围：** vLLM · SGLang · llama.cpp · Ollama · LiteLLM · Unsloth

---

## 1. 生态系统概览

AI 推理基础设施层正在所有主要项目中同步推进加固与扩展。**KV 缓存基础设施成为各方竞争的焦点** — vLLM、SGLang 和 llama.cpp 都在为 agentic 和 RL 工作负载大举投入多层级、上下文并行、TP 无感知的 KV 管理，而 SGLang 的统一内存路线图表明其目标已超越静态池分配。在硬件方面，**对 AMD RDNA4 和 Blackwell（SM120）的支持正在各 GPU 内核项目中加速推进**，llama.cpp 在 Strix Halo 上启用 Windows CI，vLLM 在 GB10 上交付了 MXFP8/NVFP4 KV 布局。与此同时，OpenAI 发布 **o3-mini 并将其设为 ChatGPT 免费档**，这拉高了所有自托管部署的竞争基线，使每 token 效率和基础设施成本成为 2027 年必须优先考虑的核心指标。

---

## 2. 活跃度对比

| 项目 | 开放 Issues | 开放 PRs（估算）| 24 小时内发布 | 活跃的严重级-1 bug |
|---------|:-----------:|:------------------:|:---------------:|:----------------------:|
| **vLLM** | ~1,500+ | ~800+ | None | 2 个严重回归 |
| **SGLang** | ~1,300+ | ~600+ | None | 3 个严重回归 |
| **llama.cpp** | ~2,800+ | ~1,100+ | **10 次提交**（3 个安全/加固相关）| 2 个严重回归 |
| **Ollama** | ~900+ | ~400+ | None | 1 个高危（死锁）|
| **LiteLLM** | ~1,100+ | ~500+ | **v1.116.0 stable + v1.117.0-rc.1** | 2 个 P1（内存、预算绕过）|
| **Unsloth** | ~400+ | ~200+ | None | 3 个严重训练正确性 bug |
| **总计** | **~8,000+** | **~3,600+** | **~13 次发布/提交** | **~13 个严重/待处理** |

> **解读：** llama.cpp 按原始数量最为活跃，这与其作为通用 GGUF 推理底座的定位一致。vLLM 和 SGLang 合计贡献了约 1,400 个开放 issue — 其主体来自多后端（CUDA/HIP/SYCL/Metal/Vulkan）的维护负担。LiteLLM 的两个 P1 bug（Redis 故障时的预算绕过、Usage 页面内存飙升）和 Unsloth 的三个训练正确性 bug 是整个生态系统中运营影响最大的开放回归。

---

## 3. 模型支持竞赛

### 最近 48 小时内的发布

| 模型 / 架构 | vLLM | SGLang | llama.cpp | Ollama | LiteLLM | Unsloth |
|---------------------|:----:|:------:|:---------:|:------:|:-------:|:-------:|
| **DeepSeek-V4.1 / V4.1-Flash (SM120/Blackwell)** | ✅ MXFP8 + NVFP4 KV | — | — | MLX 去重 | — | — |
| **DeepSeek-V4.1 (ROCm / MI300X)** | ✅ MXFP8 wo_a 融合 | — | — | — | — | — |
| **GLM-5.4 / GLM-5.3 (LoopLM)** | — | ⚠️ CP 交叉插值崩溃 | — | — | — | — |
| **Qwen4-35B-A3B 单kernel** | ✅ 仅 MI300X | — | — | — | — | — |
| **Qwen4 原生 tokenizer** | ✅ 无需 `--trust-remote-code` | — | — | — | — | — |
| **Kimi-K3 tool choices (strict/forced/none)** | — | ✅ | — | — | — | — |
| **Ascend NPU MXFP4 KV 缓存 (A5)** | — | ✅ 可选开启，400 B/token | — | — | — | — |
| **Ascend NPU Unlimited-OCR-2** | — | ✅ | — | — | — | — |
| **Granite Speech + Voxtral（音频）** | — | — | — | — | — | ✅ |
| **Raon-1-nano (Krafton, 3.1B)** | — | — | ✅ HF→GGUF | — | — | — |
| **EXAONE 4.5 tokenizer (NFC)** | — | — | ✅ | — | — | — |
| **Spark2.6 chat template** | — | — | ✅ | — | — | — |
| **AMD RX 9070 / RDNA4 (gfx1201)** | ✅（ROCm）| — | — | ❌ 段错误 | — | ⚠️ 调查中 |
| **RTX PRO 6000 / GB10 (SM120)** | ✅ NVFP4 KV | 🗓 跟踪中 | — | — | — | — |
| **AMD gfx1100 / gfx942 (ROCm)** | ✅ MoE 内核 | — | ✅ MFMA 移植 | — | — | ⚠️ Stride 断言 |

### 竞赛态势评估

| 维度 | 领先者 | 差距 |
|----------|--------|-----|
| Blackwell / SM120 支持 | **vLLM**（GB10 上 MXFP8 + NVFP4 KV）| SGLang 跟踪中；llama.cpp 尚无 SM120 后端 |
| AMD ROCm MoE 优化 | **vLLM** + **SGLang**（并驾齐驱 — 本周期均交付多个 gfx12x 内核）| llama.cpp 的 MFMA 移植尚处早期 |
| Agentic / tool-use API | **SGLang**（Kimi-K3，Poolside tool 降级）| vLLM 和 Ollama 均有基础 function-calling；SGLang 在 strict/forced 模式上领先 |
| Ascend NPU | **SGLang**（MXFP4 KV + MegaGate + OCR-2）| Ollama 有基础 NPU 支持；vLLM 和 llama.cpp 无 NPU 路径 |
| 音频模型训练 | **Unsloth**（Granite Speech，Voxtral）| vLLM 和 SGLang 仅聚焦推理 |
| GGUF / CPU 推理 | **llama.cpp**（绝对主导）| Ollama 封装 llama.cpp 提供 GGUF；Unsloth 将其作为后端 |
| 多后端（CPU+GPU+NPU）** | **llama.cpp**（CUDA、HIP、Metal、Vulkan、OpenCL、SYCL、Hexagon、HGGC、HRX）| vLLM（CUDA + HIP）；SGLang（CUDA + HIP + NPU）；Ollama（CUDA + Metal）|

---

## 4. 性能前沿

### 优化工作集中的方向

| 维度 | 参与项目 | 本周期主要焦点 |
|-----------|---------------|--------------------------|
| **KV 缓存基础设施** | vLLM、SGLang、Ollama | 统一多层级池、TP 无感知布局、跨 GPU 共享的规范 KV |
| **MoE 内核优化** | vLLM（ROCm）、SGLang（ROCm）、llama.cpp（HIP）| 自适应行平铺、分组对齐反量化、单次 launch 融合、MegaGate |
| **量化** | vLLM、llama.cpp、Ollama、Unsloth | IQ2/IQ3 DC 偏置修复（llama.cpp）、W4A16 快速路径（vLLM）、MXFP4 KV（SGLang/vLLM）、xFormers 梯度正确性（Unsloth）|
| **投机 / 草稿解码** | vLLM、llama.cpp、Ollama、SGLang | 提前退出后缀扫描（vLLM）、MTP depth ≥ 2 bug（llama.cpp）、DFlash 跳过（llama.cpp）、KV 损坏（SGLang）|
| **调度器 / 批处理** | vLLM、SGLang、Ollama、LiteLLM | Prefill 间隔时序（vLLM）、PD 分解（SGLang）、事件循环整合（Ollama）、语义缓存去重（LiteLLM）|
| **Flash Attention** | vLLM、llama.cpp | FlashInfer 0.7.8.post1 升级（vLLM）；长上下文下半精度累加器回归（llama.cpp）|
| **上下文窗口 / 显存预算** | Ollama、vLLM | 动态上下文大小（Ollama）；可扩展 KV 预留开销（vLLM）|
| **分布式服务** | vLLM、SGLang | Mooncake EC 生产者暂停（vLLM）、PD 角色切换前缀缓存同步（SGLang）、TP 无感知 KV 卸载（vLLM）|

### 本周期量化收益

| 项目 | 优化项 | 测得提升 |
|---------|-------------|---------------------|
| **vLLM** | ROCm 自适应行平铺（gfx12x）| 消除小专家批次上浪费的 WMMA 行 |
| **vLLM** | `prefill_schedule_interval` 移出数据并行区域 | decode-only 连续执行后消除 N-1 步等待 |
| **SGLang** | 多轮视频预处理缓存 | 跨对话轮次移除冗余 MP4 解码+重采样 |
| **llama.cpp** | HIP `get_rows` 每值单线程（MI100）| LFM2.5 + top-k 采样吞吐量 +15–23% |
| **llama.cpp** | CUDA 小 K MMVQ 循环开销 | 短序列每核函数开销降低 |
| **Ollama** | 小显存 GPU 层分配扩展 | 4 GiB 显卡上从 22 层提至 29 层，tok/s 从 8.5 升至 13.1 |
| **Ollama** | 动态上下文默认值 | gemma4:e4b 在 8 GB GPU 上现使用完整 131k 上下文 |
| **LiteLLM** | 语义缓存去重 | 重复 Qdrant/Redis/Valkey 缓存命中延迟降低 2–4 s |

---

## 5. 层定位

每个项目在 AI 基础设施栈中占据不同的层级，直接竞争极少，但存在有意义的集成摩擦点。

```
┌─────────────────────────────────────────────────────────────┐
│  网关 / 路由层                                              │
│  LiteLLM（代理、多提供商路由、预算、观测）                    │
│  SGLang（前端：OpenAI 兼容 + MCP tool calls）                │
├─────────────────────────────────────────────────────────────┤
│  推理引擎层                                                 │
│  vLLM        — CUDA 优先，高吞吐，分布式 KV                  │
│  SGLang      — RadixDB + PD 分解，tool 解析                 │
│  llama.cpp   — 通用 GGUF 运行时，全后端，CLI/server         │
│  Ollama      — 面向 llama.cpp + vLLM 的终端用户 UX 封装      │
├─────────────────────────────────────────────────────────────┤
│  训练 / 微调层                                              │
│  Unsloth     — QLoRA / LoRA / GRPO / DecisionTrainer        │
│  （llama.cpp 部分：仅推理）                                  │
│  （vLLM 部分：仅投机解码）                                   │
└─────────────────────────────────────────────────────────────┘
```

### 定位对比

| 维度 | vLLM | SGLang | llama.cpp | Ollama | LiteLLM | Unsloth |
|-----------|------|--------|----------|--------|---------|---------|
| **主要角色** | 生产级 LLM 服务 | Agentic 服务 + tool 路由 | 通用 GGUF 运行时 | 终端用户本地服务 | API 网关 + 路由 | 微调 |
| **核心差异化** | PagedAttention，分布式 KV | RadixDB，MCP，PD 分解 | 全后端支持，CLI 简洁 | 零配置 UX | 多提供商，预算，观测 | 速度 + 显存效率 |
| **目标部署** | 数据中心 / 多卡 | 数据中心 / 多卡 | 笔记本到数据中心 | 笔记本到工作站 | 云 / 多云 | 单节点 GPU |
| **量化支持** | AWQ、GPTQ、FP8、MXFP4、NVFP4 | 与 vLLM 类似 | 完整 IQ / Q4 / Q5 / Q8 系列 | 通过 llama.cpp 支持 GGUF | 直通 | 通过 DynamicFrozen 实现 4 位 / 5 位 |
| **Agentic 原语** | Tool calls（基础）| MCP，tool choice strict/forced，poolside 解析 | 通过 server 脚手架支持 | 基础 function calls | Tool 路由，降级 | 不适用 |
| **多后端** | CUDA、HIP | CUDA、HIP、NPU | CUDA、HIP、Metal、Vulkan、OpenCL、SYCL、Hexagon、HGGC | CUDA、Metal | 直通 | CUDA、ROCm、Metal |

### 集成摩擦点

- **Ollama ↔ llama.cpp：** Ollama 将 GGUF 推理委托给 llama.cpp，但维护自己的模型注册表和调度器，形成了两个并行的 KV 缓存管理路径。VRAM 预测 bug（[#19463](https://github.com/ollama/ollama/issues/19463)）在混合模型上高估 KV 4–8 倍，正反映了这种分离。
- **vLLM ↔ SGLang：** SGLang 将 vLLM 作为引擎嵌入，但额外添加了 RadixDB 前缀缓存和独立的 PD 分解控制面。vLLM 的 KV 布局变更（规范布局 PR #76133）需要 SGLang 做相应适配。
- **LiteLLM ↔ 所有推理引擎：** LiteLLM 的 Rust 消费计数器架构（[#62379](https://github.com/BerriAI/litellm/issues/62379)）绕过了推理引擎自身的预算追踪逻辑，造成双重执行问题：LiteLLM 在 Redis 故障时的预算绕过可能导致超支，即便底层引擎自身也执行了限制。

---

## 6. 趋势信号

### 1. KV 缓存架构成为新战场
三个项目同时在重新设计 KV 缓存层。vLLM 的会话感知提示（#52113）、SGLang 的混合 SWA 池配合 DP 宿主机（#61881）、llama.cpp 的 DFlash 草稿缓冲区重新设计（#33537），都指向同一个现实：随着上下文窗口扩展到 1M+ token，agentic 流水线跨数百轮复用前缀，静态的按模型 KV 分配模式已难以为继。**2027 年有望出现跨当前推理引擎（vLLM）与服务框架（SGLang）边界的统一多层级 KV 架构。**

### 2. AMD ROCm 不再是二等公民
本周期 vLLM 贡献了五个 ROCm 专项 PR，SGLang 在 MoE 上有重要进展，llama.cpp 完成首个 CDNA MFMA 移植。触发因素是 MI300X 和 RDNA4 栈在性价比和显存容量（MI300X 192 GiB HBM3）上对 CUDA 形成了有力竞争。**基础设施团队应在 2027 年预算中对 AMD GPU 评估给予一席之地** — 不是作为 CUDA 的替代品，而是作为长上下文和 MoE 工作负载的补充层级。

### 3. 训练正确性 bug 的迭代速度快于推理 bug
Unsloth 在一天内修复了三个严重的训练正确性 bug（xFormers dropout 梯度不匹配、DecisionTrainer checkpoint 顺序、MoE LoRA 正则排除）。这些比推理回归更危险，因为它们产生的是静默出错的模型，而非明显的报错。**使用 Unsloth 的微调团队应在生产使用前对 adapter 进行三 bug 审计。**

### 4. Agentic 基础设施正在收敛到标准原语
SGLang 的 tool-choice 降级（forced / strict / none）、vLLM 的 tool 解析器重复字符串修复，以及 LiteLLM 的 Responses API 自定义 tool 支持，共同表明行业正在向一套共享的词汇表收敛，用于结构化 agentic 输出。`tool_choice` schema 和 OpenAI Responses API 正成为事实标准。**构建 agentic 系统的应用开发者应采用 OpenAI Responses API 形状**，而非提供商特定格式，以降低迁移成本。

### 5. 安全加固正在加速
llama.cpp 的 0600 模式 prompt 缓存文件、LiteLLM 的 cosign 签名容器镜像，以及 Ollama 的 blob 完整性验证缺口（Issue #20349）共同发出信号：行业正全面向生产级加固迈进。**尚未对容器供应链和模型 blob 完整性进行审计的部署，应将此列为 P1 审计项。**

### 6. 多后端支持的成本在当前迭代速度下难以为继
vLLM、SGLang 和 llama.cpp 均同时维护 4–9 个 GPU 后端。结果是后端特定的回归源源不断（HIP Clang 24 编译、Vulkan Adreno 830 上 SPIR-V、Metal 融合分配器、sm_89 上 CUDA Xid 13、Hexagon HMX 错误输出）。**随着维护者筋疲力尽，行业可能会看到后端收敛到 CUDA + 一个替代方案（很可能是 HIP 或 SYCL）。**

---

*文摘基于 2026-12-30 GitHub 活动编制。Issue 和 PR 数量为仪表盘可见数据的估算值。实时追踪请访问各项目 issue 追踪器。*

---

## 各项目详细报告

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to:

1. Translate all the text content into Simplified Chinese
2. Keep all markdown structure intact (headings, tables, lists, etc.)
3. Keep URLs, link targets, code spans, code blocks, numbers, dates as-is
4. Keep issue/PR references (#12345) and link text as-is
5. Keep project names, repository slugs, usernames, version tags, file paths, API/config identifiers in their original form
6. Use natural technical Chinese register - not literal word-for-word

Let me translate section by section:

**Title:** vLLM Project Digest — 2026-12-30
→ vLLM 项目简报 — 2026-12-30

**Section 1:** Today's Highlights
→ 今日要闻

Content: The vLLM community is advancing multi-tier KV cache infrastructure for agentic and RL workloads, with three concurrent RFCs (#52113, #76227, #61886) targeting unified admission, TP-agnostic offloading, and session-aware hints. On the performance side, ROCm kernel work dominates — five PRs landed targeting RDNA4/gfx12x MoE and GEMM paths — while a critical FlashInfer dependency upgrade to 0.7.8.post1 is pending. The team also continues tightening the Rust frontend parity with Python, adding direct BF16/FP16 image preprocessing and OpenTelemetry tracing RFCs.

→ vLLM 社区正在推进面向 agentic 和 RL 工作负载的多层 KV 缓存基础设施，三个并发 RFC（#52113、#76227、#61886）分别聚焦统一准入、TP 无感知卸载和会话感知提示。在性能方面，ROCm 内核工作占据主导——本期共有五个 PR 落地，聚焦 RDNA4/gfx12x 的 MoE 和 GEMM 路径——与此同时，一个关键的 FlashInfer 依赖升级（0.7.8.post1）正在推进中。团队也在持续缩小 Rust 前端与 Python 的功能差距，新增了直接使用 BF16/FP16 的图像预处理以及 OpenTelemetry 链路追踪 RFC。
 
I'll focus on the project's latest developments, highlighting key releases and breaking changes. The latest updates include significant upgrades to FlashInfer and deprecation of certain video loader backends, indicating ongoing refinement of the project's infrastructure and dependencies.

Specific highlights include a pending FlashInfer upgrade to version 0.7.8.post1, which requires a corresponding nvidia-cudnn-frontend update, and the deprecation of the VLLM_VIDEO_LOADER_BACKEND environment variable in favor of a more flexible configuration approach through --media-io-kwargs.

The development team is also working on enhancing model support, with notable progress on the Qwen4 model now supporting native tokenizer functionality.

Emerging model and hardware support encompasses several advanced AI technologies, including DeepSeek-V4.1 implementations across different architectures, specialized kernels for RDNA4 GPU architectures, and innovative approaches like Gated DeltaNet in canonical layout.

Performance optimization efforts are actively progressing, with ongoing work focused on improving ROCm MoE kernels and addressing critical stability concerns like KV cache reservation challenges on constrained GPU environments.

The project is strategically advancing infrastructure for agentic and RL workloads, with multiple concurrent RFCs targeting key areas like KV cache management, AMD GPU performance, and dependency management.

I'll carefully translate the table headers and structure to maintain technical precision, focusing on the nuanced details of model and hardware support across different architectural platforms.

The key insights reveal significant progress in specialized model support, particularly for DeepSeek-V4.1 variants and emerging GPU architectures like RDNA4. These developments demonstrate enhanced performance optimization strategies, with a strong emphasis on memory-efficient kernel implementations and cross-platform compatibility.

The translation preserves technical accuracy while highlighting the intricate relationships between model configurations, hardware platforms, and performance characteristics. I'll continue the thought about performance and optimization improvements:

Performance optimizations focus on enhancing computational efficiency across various system components. Key initiatives target kernel improvements for different GPU architectures, scheduling refinements, and frontend processing enhancements. The work involves strategic modifications to reduce computational overhead, improve memory management, and optimize computational pathways for diverse hardware platforms.

Specific optimization areas include RDNA4 GPU kernel improvements, MoE optimizations, speculative decoding enhancements, and Rust frontend processing refinements. These efforts aim to streamline computational workflows, minimize latency, and maximize hardware utilization across different computational environments. 关键问题包括小模型在显存受限 GPU 上的初始化挑战，以及 DGX Spark 平台原生引擎的唤醒稳定性。开发团队正在积极处理这些高严重性问题，同时关注线性 APC 的正确性回归。

其他低严重性事项涉及设备能力读取、工具解析和测试稳定性问题。

vLLM 在 AMD 平台上展现出显著的性能提升潜力，特别是在 MI300X 和 RDNA4 显卡的 MoE 模型批处理吞吐量方面。开发者需要关注 FlashInfer 和 cuDNN 的依赖升级，及时迁移视频加载器后端配置。DeepSeek-V4.1 与 Blackwell 的组合现在已获得正式支持，为视觉输入处理带来更低的延迟和更高效的资源利用。

在长期上下文和 agentic 应用场景中，团队正在构建统一的多层 KV 缓存管理方案。同时，存在一个已知问题：在配备可扩展 KV 缓存的消费级 GPU 上，小型模型在大上下文长度时可能遇到启动阻碍。
</think>


# vLLM 项目简报 — 2026-12-30

## 1. 今日要闻

vLLM 社区正在推进面向 agentic 和 RL 工作负载的多层 KV 缓存基础设施，三个并发 RFC（#52113、#76227、#61886）分别聚焦统一准入、TP 无感知卸载和会话感知提示。在性能方面，ROCm 内核工作占据主导——本期共有五个 PR 落地，聚焦 RDNA4/gfx12x 的 MoE 和 GEMM 路径——与此同时，一个关键的 FlashInfer 依赖升级（0.7.8.post1）正在推进中。团队也在持续缩小 Rust 前端与 Python 的功能差距，新增了直接使用 BF16/FP16 的图像预处理以及 OpenTelemetry 链路追踪 RFC。

---

## 2. Releases & Breaking Changes

| 条目 | 描述 | 链接 |
|------|-------------|------|
| **FlashInfer 0.7.8.post1**（待合入） | 升级 `flashinfer-python` 并要求 `nvidia-cudnn-frontend>=1.34.0`；解除下游消费者阻塞 | [PR #78717](https://github.com/vllm-project/vllm/pull/78717) |
| **`VLLM_VIDEO_LOADER_BACKEND` 已废弃** | 环境变量替换为 `--media-io-kwargs '{"media": {"video": {"video_backend": "..."}}}'`；属于 #25700 环境变量迁移计划 | [PR #78880](https://github.com/vllm-project/vllm/pull/78880) |
| **Qwen4 原生 tokenizer** | Qwen4 模型现无需 `--trust-remote-code` 即可运行；已关闭视为功能完成 | [Issue #72851](https://github.com/vllm-project/vllm/issues/72851) |

---

## 3. 新模型与硬件支持

| 模型 / 硬件 | 详情 | 链接 |
|-----------------|--------|------|
| **DeepSeek-V4.1 (SM120/Blackwell)** | RTX PRO 5000/6000 和 GB10 现已启用 inline MXFP8 和 NVFP4 KV cache 布局 | [PR #75464](https://github.com/vllm-project/vllm/pull/75464) |
| **DeepSeek-V4.1 ROCm (MI300X)** | 通过 AITER 的 MXFP8 epilogue 实现 `wo_a` 融合，用于注意力输出投影 | [PR #78344](https://github.com/vllm-project/vllm/pull/78344) |
| **Qwen4-35B-A3B `--monokernel` on MI300X** | 单核融合推理路径现已支持 gfx942（此前仅 MI355X） | [PR #76085](https://github.com/vllm-project/vllm/pull/76085) |
| **RDNA4 Triton WMMA GEMM** | 为 gfx1201 中等批量非量化 prefill 新增 `128x128x64` 静态 Triton WMMA kernel | [PR #74854](https://github.com/vllm-project/vllm/pull/74854) |
| **Gated DeltaNet (GDN) 规范布局** | 跨 TP 边界的 state 层现可按 canonical KV 布局存储，实现 TP 无感知共享 | [PR #76133](https://github.com/vllm-project/vllm/pull/76133) |
| **`mm_device_do_normalize`** | 约 40 种视觉语言架构现已使用融合 kernel 在 GPU 端执行图像归一化（默认开启） | [Issue #72871](https://github.com/vllm-project/vllm/issues/72871) |

---

## 4. 性能与优化

### 已合入 / 就绪的 PR

| PR | 领域 | 优化内容 |
|----|------|-------------|
| [#74827](https://github.com/vllm-project/vllm/pull/74827) | ROCm MoE | gfx12x 对称 int4 GPTQ MoE 自适应行分块 kernel；消除浪费的 WMMA 行 |
| [#74496](https://github.com/vllm-project/vllm/pull/74496) | ROCm MoE | `fused_moe_kernel_gptq_awq` 中 group 对齐的 int4 W4A16 快速路径；当 `BLOCK_SIZE_K == group_size` 时消除逐元素反量化开销 |
| [#74856](https://github.com/vllm-project/vllm/pull/74856) | ROCm MoE | RDNA4 MXFP4 tile 选择现可感知 batch 大小；避免小 expert batch 时的 64 行 tile padding |
| [#72115](https://github.com/vllm-project/vllm/pull/72115) | Spec Decode | early-exit 后缀扫描的 grid 上界限定为实际 batch 序列长度，而非 `max_model_len` |
| [#75229](https://github.com/vllm-project/vllm/pull/75229) | MRV2 | warm-up 路径扩展覆盖 FP32 logits 原生 `_gumbel_sample_kernel` 特化（此前被 FlashInfer 融合采样器旁路） |
| [#77896](https://github.com/vllm-project/vllm/pull/77896) | Rust Frontend | Qwen 系列图像处理器现直接写入 BF16/FP16 tensor，消除 u8→f32→BF16 额外转换 |
| [#78896](https://github.com/vllm-project/vllm/pull/78896) | Scheduler | `prefill_schedule_interval` 计时移至数据并行区域外；消除纯 decode 阶段后 prefill 前的 N-1 步等待 |
| [#78808](https://github.com/vllm-project/vllm/pull/78808) | Mooncake EC | 生产者等待图像编码完成时暂停，而非无限阻塞，释放消费者槽位 |

### 进行中的 RFC 与工作

| 条目 | 领域 | 描述 |
|------|------|-------------|
| [#27433](https://github.com/vllm-project/vllm/issues/27433) | 确定性 | Batch 不变特性与性能优化——120 条评论 |
| [#77160](https://github.com/vllm-project/vllm/issues/77160) | KV Offload | 零开销 `OffloadingConnector` 目标：空闲 connector 无可测量影响 |
| [#61886](https://github.com/vllm-project/vllm/issues/61886) | KV Offload | TP 无感知 KV 卸载，`canonical_layout=true`（需要帮助） |
| [#75952](https://github.com/vllm-project/vllm/issues/75952) | 量化 | 验证跨 GPU UltraQuant strided KV 写入；head_dim=256 时每 head 单 warp 启动 |
| [#68546](https://github.com/vllm-project/vllm/issues/68546) | RL Rollouts | KV 压力下 RL rollout batch 自适应准入 |
| [#71632](https://github.com/vllm-project/vllm/issues/71632) | EPLB | 网络成本感知的 expert 放置与拓扑感知迁移 |

---

## 5. 稳定性与回归

| 严重性 | 问题 | 影响 | 修复 PR |
|----------|-------|--------|--------|
| **高** | [#68184](https://github.com/vllm-project/vllm/issues/68184) — 可扩展 KV 缓存在 8 GB GPU 上预留约 2.7 GiB，导致 4B 模型在 `max_model_len=4096` 时无法启动 | 小模型在显存受限 GPU 上无法初始化 | — |
| **高** | [#50011](https://github.com/vllm-project/vllm/issues/50011) — 睡眠模式 `wake_up` 在 DGX Spark (GB10) 原生模式下崩溃 `EngineCore`；sleep level 1 正常，wake 时杀死引擎 | GB10 统一内存系统崩溃 | — |
| **中** | [#70726](https://github.com/vllm-project/vllm/issues/70726) — Kimi Linear APC 在零缓存命中时产生不同贪婪 token；调度器分裂行为与 KDA 内部 checkpoint 能力相关 | 正确性回归，v0.32.0 | 已关闭 |
| **中** | [#29440](https://github.com/vllm-project/vllm/issues/29440) — `torch.compile` 缓存在单元测试间复用，导致 PyTorch CI 测试失败 | CI 不稳定 | — |
| **中** | [#78837](https://github.com/vllm-project/vllm/pull/78837) — Tool Parser 重复字符串参数在 PoolsideV1 流式输出中消费错误 | Tool 调用解析损坏 | PR 待审 |
| **低** | [#74359](https://github.com/vllm-project/vllm/issues/74359) — 设备能力从 NVML device 0 读取，而非运行模型的 GPU | 多 GPU 异构系统 | — |
| **低** | [#78900](https://github.com/vllm-project/vllm/pull/78900) — Mooncake late-abandon 测试不稳定 | CI 间歇性失败 | PR 待审 |

---

## 6. 对应用开发者的意义

| 要点 | 详情 |
|----------|--------|
| **AMD 平台多模态推理预期提速** | 本期五个 ROCm PR 均聚焦 RDNA4 和 gfx12x MoE/GEMM 路径；若你在 MI300X 或 RDNA4 卡上运行 vLLM，MoE 模型的批量吞吐在合入后应有明显改善。 |
| **依赖告警：FlashInfer + cuDNN** | 待合入的 FlashInfer 0.7.8.post1 升级要求 `nvidia-cudnn-frontend>=1.34.0`。若你锁定依赖项，下次升级 vLLM 时请同步更新 cuDNN 以避免运行时冲突。 |
| **迁移掉 `VLLM_VIDEO_LOADER_BACKEND`** | 该环境变量已废弃；请迁移至 `--media-io-kwargs`。这是 #25700 整体计划的一部分，旨在消除全局环境变量转向显式配置。 |
| **DeepSeek-V4.1 + Blackwell 现为官方支持组合** | 若你在 RTX PRO 5000/6000 或 GB10 上运行 DeepSeek-V4.1，inline MXFP8 和 NVFP4 KV 布局已启用——KV cache 显存占用更低，FlashInfer kernel 利用率更好。 |
| **Rust 前端正在缩小差距** | Rust 前端图像预处理现已直接写入 wire dtype（BF16/FP16），移除了冗余转换路径。若你使用 `vllm-rs` 作为 sidecar，视觉输入延迟应有所降低。 |
| **KV 卸载正走向生产就绪** | 多个 RFC（#52113、#76227、#61886）正在汇聚为统一的 agentic 和多轮工作负载多层 KV 缓存管理方案。若你运行长上下文或 agentic 应用，这一技术栈将对前缀复用和 CPU 层准入策略产生影响。 |
| **显存受限 GPU 上的已知问题（4B 模型，8 GB）** | 若在配备可扩展 KV 缓存的消费级 GPU 上部署小模型，请注意约 2.7 GiB 的预留开销会在合理上下文长度时阻止启动。请关注后续修复或临时缓解方案。 |

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. Let me translate this carefully, maintaining all the formatting, tables, links, and technical terminology while converting to natural Chinese technical writing.

Key points:
- Preserve markdown structure exactly
- Keep URLs, links, issue numbers, repo names as-is
- Use natural Chinese technical register
- Don't translate project names like SGLang, GLM-5.4, etc.
- Keep numbers and dates verbatim

Let me translate section by section.
</think>


# SGLang Digest — 2026-12-30

## 1. 今日要闻

SGLang 在多后端支持方面持续发力，**Ascend NPU MXFP4 KV cache**（#62780）和 **AMD ROCm MoE 优化**（#61415）等重要 PR 相继合入。与此同时，动态共享 KV 内存池统一方案（#49944）路线图也在稳步推进中。在稳定性方面，**PD 角色切换时的 prefix cache 同步回归问题**（#63074）在当天被发现并修复，而 CI 健康度专项（#17050）显示近期已修复 919 个测试用例，当前仅有 1 个 broken 和 19 个 flaky。

## 2. Release 与 Breaking Changes

过去 24 小时无新版本发布。`SGLANG_JIT_DEEPGEMM_FAST_WARMUP` 环境变量的行为在 **#47397**（已关闭/不活跃）中得到澄清：在 DeepSeek-V4.1 上，该选项将 warmup 时间从约 30 分钟缩短至 3 分钟以内（chunked prefill 16K 场景），运行时精度无可见损失，确认可在后续版本中默认启用。

## 3. 新模型与硬件支持

| 项目 | 描述 | 链接 |
|------|-------------|------|
| Ascend A5 MXFP4 KV cache | 可选开启 `--kv-cache-dtype mxfp4`，将每 token KV 从 1,152 字节压缩至约 400 字节（适用于 GLM-5.3 等 512 latent + 64 RoPE 元素配置） | [#62780](https://github.com/sgl-project/sglang/pull/62780) |
| Unlimited-OCR-2 on Ascend NPU | 在 Ascend 硬件上全面支持 Unlimited-OCR-2 视觉模型 | [#58735](https://github.com/sgl-project/sglang/pull/58735) |
| RTX PRO 6000 Blackwell (SM120) | 性能跟踪 issue，目标明确 SM120 平台上的正确内核配置和服务默认参数 | [#60660](https://github.com/sgl-project/sglang/issues/60660) |
| GLM-5.4（glm_loop / LoopLM）| 上线首日即获支持，但 **#62559** 报告了并发 prefill + attention CP（`--attn-cp-size 8 --cp-strategy interleave`）场景下的关键 scatter/gather 越界崩溃 | [#62559](https://github.com/sgl-project/sglang/issues/62559) |
| Kimi-K3 tool choices | forced、strict、none 三种 `tool_choice` 模式现已正确 lower 至 xgrammar 标签（此前仅支持 auto）| [#63030](https://github.com/sgl-project/sglang/pull/63030) |
| T-Head PPUs | 新增文档，覆盖 17 个模型的安装、快速启动和部署最佳实践 | [#56670](https://github.com/sgl-project/sglang/pull/56670) |

## 4. 性能与优化

**Kernel 与显存**

| PR | 领域 | 详情 |
|----|------|-------|
| [#61881](https://github.com/sgl-project/sglang/pull/61881) | 显存池 | Hybrid SWA KV pool、PD SWA 准入、KV-events DP host — 重大池化统一工作 |
| [#61415](https://github.com/sgl-project/sglang/pull/61415) | AMD ROCm / gfx950 | One-launch MoE front + striped shared-expert fusion，EP 模式下针对 GLM-5.3-Flash FP8，目标将 kernel 启动次数压缩至更少 |
| [#62828](https://github.com/sgl-project/sglang/pull/62828) | 多模态 | 固定分辨率多摄像头预处理快通道（如 540×960 + 2×360×640，6–30 Hz 机器人控制循环场景）|
| [#62831](https://github.com/sgl-project/sglang/pull/62831) | 多模态 | 多轮对话视频预处理缓存，基于 `MediaArtifactCacheMixin`，避免跨轮重复解码/resample MP4 |
| [#61681](https://github.com/sgl-project/sglang/pull/61681) | Ascend NPU MoE | AscendOps 中可选启用 DeepGEMM MegaGate 与 shared-expert MegaMoE（保持 CANN 为默认）|
| [#56728](https://github.com/sgl-project/sglang/pull/56728) | SM100 / FlashInfer | elastic-EP joiner 跳过 solo warmup forward，避免不必要的 autotune 开销 |

**KV Cache 与 PD 分离**

- **#60553**（Roadmap）：PD 分离架构下的 KV Transfer 优化——长缓存前缀、少量新生 token 的长上下文请求受益最大，旨在减少传输瓶颈。
- **#52732**：DeepSeek-V4.1 CP8 + Mooncake 外部 KV 存储放大问题修复——通过 per-pool 共享和 SWA replay 消除压缩 KV/indexer 页面的浪费。
- **#62550**：均衡 PP 的 block 成本校准——基于工作负载感知的 decoder block 成本表，以及基于模块的成本估算器开发中。

## 5. 稳定性与回归

| 严重度 | Issue | 描述 | 链接 |
|----------|-------|-------------|------|
| 🔴 **Critical** | #62559 | GLM-5.4（`glm_loop`）在并发 prefill + attention CP（interleaved 策略）下触发 CUDA scatter/gather 越界崩溃 | [#62559](https://github.com/sgl-project/sglang/issues/62559) |
| 🔴 **Critical** | #62646 | 投机解码：draft tree 的分支被错误地用另一个分支的 draft KV cache 扩展 | [#62646](https://github.com/sgl-project/sglang/issues/62646) |
| 🔴 **Critical** | #61889 | Scheduler 在 `--enable-mixed-chunk` 下 logprobs 请求被撤回时抛出 `AssertionError` | [#61889](https://github.com/sgl-project/sglang/issues/61889) |
| 🟡 **High** | #62786 | GLM47 在 JSON tool 参数中错误重写数字标识符（如 `12345678E123` → `1.2345678e+130`）| [#62786](https://github.com/sgl-project/sglang/issues/62786) |
| 🟡 **High** | #62328 | `/v1/messages/count_tokens` 对含 786 张图像的请求仅返回 19 tokens——image tokens 被排除 | [#62328](https://github.com/sgl-project/sglang/issues/62328) |
| 🟡 **High** | #59010 | FlashAttention3 在 H100 上 q_len 从 9 变为 10 时 BF16 注意力输出结果发生跳变（head_dim=64）| [#59010](https://github.com/sgl-project/sglang/issues/59010) |
| 🟠 **Medium** | #54161 | 混合 Mamba/GDN embedding 服务中，KV/Mamba pool 以外的设备显存持续增长（v0.5.23），仅重启可释放 | [#54161](https://github.com/sgl-project/sglang/issues/54161) |
| 🟠 **Medium** | #61904 | Shared-memory cleanup worker 在 feature demotion 失败后退出，丢弃队列中的待删除任务 | [#61904](https://github.com/sgl-project/sglang/issues/61904) |

**今日修复**

- **#63074** 修复了 PD 角色切换时 prefix cache disable 状态同步问题——此前从 prefill 切换到 decode 模式时，decode 请求仍会使用过期的 prefix cache 条目。
- **#61054** 修正了投机解码 `max_running_requests` 在 ≥80 GB GPU 上的默认值（此前无条件上限为 48，现已正确按显存扩展）。

**CI 健康度**（#17050）：1 个 broken，19 个 flaky，**近期已修复 919 个**——在 #42752 跟踪的 flaky 测试大规模排查专项推动下，测试套件正处于强劲恢复态势。

## 6. 对应用开发者的影响

- **Kimi-K3 工具调用型 Agent**：PR #63030 修复了一个静默错误——此前 `tool_choice="required"` 和 `strict: true` 曾被错误地强制执行而非正确 lower。更新后请验证工具调用路径是否仍产生预期的结构化输出。
- **多模态/视频 Pipeline**：`MediaArtifactCacheMixin`（#62831）消除了多轮视频问答中的冗余 MP4 解码和 resample。若你在每轮对话中重新发送视频 artifact，服务端延迟将显著下降。
- **Ascend NPU 用户**：A5 上的 MXFP4 KV cache（#62780）是长上下文工作负载的可选显存节省方案。在生产环境启用前，请先用你的模型验证精度。
- **GLM-5.4 / LoopLM 用户**：在 #62559 修复前，请勿在并发 prefill 场景下使用 `--enable-prefill-cp --attn-cp-size 8 --cp-strategy interleave` 配置组合，该崩溃由此触发。
- **大显存 GPU 上的投机解码**：`max_running_requests` 默认上限修复（#61054）后，≥80 GB 显卡上现在可以正确突破 48 的限制，树结构投机工作负载的批利用率将有所提升。
- **PD 分离部署**：请在生产环境执行 PD 角色切换前拉取 #63074 的修复；prefix cache 不一致会导致错误的 KV 复用，引发静默的质量下降。

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to:

1. Output ONLY the translation - no preamble, no explanation, no markdown fences around the whole output
2. Preserve the Markdown structure exactly
3. Keep URLs, link targets, code spans, code blocks, numbers, dates verbatim
4. Keep project names, repository slugs, usernames, version tags, file paths, and API/config identifiers in their original form
5. Keep issue/PR references as-is
6. Use natural technical Chinese in the register of a Chinese developer newsletter

Let me translate this carefully:

# llama.cpp Digest — 2026-12-30

## Today's Highlights

The project shipped several hardening releases focused on security and correctness: disk prompt cache files now use mode 0600 to prevent unauthorized access, and IQ2/IQ3 quantizers are being fixed to balance sign distribution of exact zeros to eliminate systematic DC bias on MXFP4 models. On the hardware side, HIP received a wmma-to-mfma kernel port for CDNA and Windows CI was enabled for the HRX backend on Strix Halo and Radeon R9700.

## Releases & Breaking Changes

| Commit | Change |
|--------|--------|
| [#36133](https://github.com/ggml-org/llama.cpp/pull/36133) | Server: use `/completion` media marker in `/apply-template` prompts |
| [#35700](https://github.com/ggml-org/llama.cpp/pull/35700) | **Security:** Server creates disk prompt cache files with mode 0600 |
| [#36206](https://github.com/ggml-org/llama.cpp/pull/36206) | Jinja template engine: `loop.changed` added |


| [#35863](https://github.com/ggml-org/llama.cpp/pull/35863) | Spark2.6 chat template added with `reasoning_effort` instructions |

**Note:** No breaking API changes reported in the last 24 hours.

I'll focus on the Spark2.6 chat template introduction, which brings enhanced reasoning capabilities to the system. The new template includes instructions for adjusting reasoning effort, providing more dynamic interaction options for users. Importantly, no significant API modifications have been detected in the recent updates.

The next section highlights model and hardware support expansions. A novel model from Krafton, the Raon-1-nano (3.1B), has been successfully integrated, enabling seamless conversion between Hugging Face and GGUF formats. Additionally, advanced tokenizer support for EXAONE 3.x has been refined, with specific adjustments for transformers version 5.

On the hardware optimization front, significant strides have been made. The HIP backend has undergone substantial improvements, with CUDA's WMMA MMQ-few kernel successfully ported to CDNA MFMA. The HRX backend has expanded its Windows compatibility, now supporting Strix Halo and Radeon R9700 platforms. Parallel development in SYCL has introduced user-friendly binary release scripts for Ubuntu and Windows environments, streamlining deployment processes.

Performance optimizations continue to drive technical enhancements. Critical improvements include CUDA's small-K MMVQ loop overhead reduction and server-side speculative decoding strategies for DFlash prefill batches. The HIP/CUDA `get_rows` operation has been particularly refined, delivering up to 23% performance boost on MI100 with small row configurations.

Memory efficiency and encoding speed are further improved through MobileNetV5's direct depthwise convolution technique in multi-texture/multi-device scenarios. Vulkan introduces an innovative int8 MMQ shader targeting compact matrix operations, specifically optimized for smaller matrix dimensions between 4 and 16.

Two significant technical investigations are underway: addressing DFlash draft buffer memory management and establishing batch invariance to mitigate output variations. The team is actively resolving critical stability and regression challenges, with a focus on CUDA and Hexagon NPU backends.

Specifically, multiple high-priority issues have emerged around CUDA's memory access, speculative decoding, and long-context inference scenarios. The team is systematically addressing these complex technical constraints, prioritizing GPU-related stability challenges.

Correctness bugs are being methodically tackled, including quantization mapping errors and backend-specific implementation issues. Notably, the Metal fusion allocator and OpenCL matrix multiplication challenges are being addressed through targeted pull requests.

Additional concerns include vision-language model compatibility on mobile hardware and Vulkan compute pipeline limitations. The team is actively investigating these cross-platform integration challenges.

Quantization model users on specific model architectures will benefit from upcoming bug fixes, particularly those with high exact-zero weight percentages. CUDA users engaging in speculative decoding with certain model families should exercise caution, awaiting resolution of current memory access complexities.

Server-side security enhancements are being implemented, with prompt cache file permissions being hardened to ensure stricter access controls. Users relying on custom cache paths or shared storage configurations should verify their deployment's alignment with these new security measures.

SYCL users on Intel Arc platforms can anticipate more streamlined binary deployment through newly introduced install and uninstall scripts. HIP/ROCm users on MI100 and MI200 systems will experience notable performance improvements in sampling-heavy workloads, with expected gains ranging from 15-23%.

Long-context inference scenarios on CUDA platforms might encounter potential output truncation issues, necessitating careful management of context size and potential batch size reductions. Comprehensive tracking of these technical nuances is available through the project's dedicated GitHub issue dashboard.

Technical translation continues with project name preservation and model-specific documentation, maintaining precise terminology while adapting linguistic expressions to accommodate technical communication requirements.
</think>


# llama.cpp 每日简报 — 2026-12-30

## 今日要闻

本次发布以安全性与正确性加固为主：磁盘提示缓存文件现在使用 0600 权限以防止未授权访问，IQ2/IQ3 量化器正在修复中——对精确零值重新平衡符号分布，以消除 MXFP4 模型上的系统性 DC 偏差。在硬件方面，HIP 后端完成了 CUDA WMMA 到 CDNA MFMA 的内核移植，HRX 后端在 Strix Halo 和 Radeon R9700 上启用了 Windows CI。

## Releases 与 Breaking Changes

| Commit | 变更内容 |
|--------|---------|
| [#36133](https://github.com/ggml-org/llama.cpp/pull/36133) | Server: 在 `/apply-template` 提示词中使用 `/completion` 媒体标记 |
| [#35700](https://github.com/ggml-org/llama.cpp/pull/35700) | **安全性：** Server 以 mode 0600 创建磁盘提示缓存文件 |
| [#36206](https://github.com/ggml-org/llama.cpp/pull/36206) | Jinja 模板引擎：新增 `loop.changed` |
| [#35863](https://github.com/ggml-org/llama.cpp/pull/35863) | 新增 Spark2.6 聊天模板，含 `reasoning_effort` 指令 |

**注：** 过去 24 小时内无 Breaking API 变更。

## 新模型与硬件支持

| 领域 | 详情 |
|------|---------|
| **新模型** | Raon-1-nano (3.1B, Krafton) — HF 转 GGUF 转换与推理已合并 ([#32200](https://github.com/ggml-org/llama.cpp/pull/32200)) |
| **新 Tokenizer** | EXAONE 4.5 / K-EXAONE NFC 归一化器支持 ([#36256](https://github.com/ggml-org/llama.cpp/pull/36256)) |
| **转换修复** | EXAONE 3.x 转换适配 transformers 5 ([#36255](https://github.com/ggml-org/llama.cpp/pull/36255)) |
| **HIP 后端** | WMMA MMQ-few 内核从 CUDA 移植至 CDNA MFMA ([#33411](https://github.com/ggml-org/llama.cpp/pull/33411)) |
| **HRX 后端** | 在 Strix Halo 和 Radeon R9700 上启用 Windows CI ([#35735](https://github.com/ggml-org/llama.cpp/pull/35735)) |
| **SYCL** | 新增 Ubuntu 与 Windows 的二进制发布安装/卸载脚本 ([#36210](https://github.com/ggml-org/llama.cpp/pull/36210)) |

## 性能与优化

| PR | 后端 | 影响 |
|----|---------|--------|
| [#36163](https://github.com/ggml-org/llama.cpp/pull/36163) | CUDA | 消除 small-K MMVQ 中不必要的循环开销 |
| [#36112](https://github.com/ggml-org/llama.cpp/pull/36112) | Server | 投机解码：对受 SWA 约束的 DFlash prefill batch 跳过处理 |
| [#36253](https://github.com/ggml-org/llama.cpp/pull/36253) | HIP/CUDA | `get_rows` 对 rows ≤ 32 采用每值一线程 — LFM2.5 (MI100, top-k=0) 吞吐量提升最高 **+23%** |
| [#36115](https://github.com/ggml-org/llama.cpp/pull/36115) | mtmd | MobileNetV5/YASA2 中使用直接 depthwise 卷积（内存效率 + 编码提速） |
| [#35933](https://github.com/ggml-org/llama.cpp/pull/35933) | Vulkan | 面向小 N (4–16) 的新型 int8 MMQ shader，通过 coopmat2 优化 |

**进行中的工作：**
- DFlash draft buffer 内存膨胀修复 — 在 `n_ubatch=512`、`n_draft_max=15` 时预留约 599 MiB ([#33537](https://github.com/ggml-org/llama.cpp/pull/33537))
- Batch 不变性支持，消除 batch size 导致的输出差异 ([#32081](https://github.com/ggml-org/llama.cpp/pull/32081))

## 稳定性与回归

**严重（正在发生的回归，无修复方案）：**

| Issue | 后端 | 严重度 | 状态 |
|-------|---------|----------|--------|
| [#33673](https://github.com/ggml-org/llama.cpp/issues/33673) CUDA 在 Qwen4-35B-A3B 上使用 `draft-mtp` depth ≥ 2 时 illegal memory access | CUDA | **严重** | Open, 25 条评论 |
| [#35562](https://github.com/ggml-org/llama.cpp/issues/35562) Flash attention 在长上下文 + 大 ubatch 时输出收缩（半精度累加器） | CUDA | **高** | Open |
| [#36037](https://github.com/ggml-org/llama.cpp/issues/36037) Xid 13 / `launch_fattn<128,1,8,__half2,__half2>` illegal memory access (sm_89) | CUDA | **高** | Open |
| [#36109](https://github.com/ggml-org/llama.cpp/issues/36109) Hexagon HMX Qwen2.5-Coder-3B Q4_0 输出错误（回归） | Hexagon NPU | **高** | Open |

**已有修复 PR 的正确性 Bug：**

| Bug | 后端 | 修复 PR |
|-----|---------|--------|
| IQ2/IQ3 精确零值映射到 +1，导致 MXFP4 上的 DC 偏差 | CPU | [#36225](https://github.com/ggml-org/llama.cpp/pull/36225) |
| Metal fusion allocator — 两个 live tensor 被分配同一块内存 | Metal | [#35978](https://github.com/ggml-org/llama.cpp/pull/35978) (已合并) |
| OpenCL f16 MUL_MAT 单列时结果错误（132 ≤ ne00 ≤ 256） | OpenCL | [#36201](https://github.com/ggml-org/llama.cpp/pull/36201) |
| HIP Clang 24 编译失败于 `mma.cuh` | HIP | 待合并 |

**其他值得关注的问题：**
- [#35179](https://github.com/ggml-org/llama.cpp/issues/35179) — IQ2/IQ3 系统性正偏差（16 条评论，修复 PR 已提交）
- [#36211](https://github.com/ggml-org/llama.cpp/issues/36211) — Qwen2-VL 在 Galaxy S26 Ultra / OnePlus 11 上异常（Hexagon NPU）
- [#28635](https://github.com/ggml-org/llama.cpp/issues/28635) — Vulkan `vkCreateComputePipelines` 在 Adreno 830 上失败（SPIR-V shader 编译问题）

## 对应用开发者的建议

1. **使用 MXFP4 模型的用户（如 DeepSeek-V4.1-Flash 等）：** IQ2/IQ3 DC 偏差 bug（[#35179](https://github.com/ggml-org/llama.cpp/issues/35179)，修复见 [#36225](https://github.com/ggml-org/llama.cpp/pull/36225)）即将修复——这些模型约有 11.6% 的精确零值权重此前在持续累积系统性正误差。

2. **CUDA + 投机解码 / MTP：** Qwen4 系列上 draft depth ≥ 2 时的 illegal memory access bug（[#33673](https://github.com/ggml-org/llama.cpp/issues/33673)）仍未解决。在修复发布前，请避免在 Qwen4 模型上使用 `--spec-type draft-mtp`。

3. **llama-server 安全性加固：** 提示缓存文件现已采用 0600 权限——如你使用了自定义缓存路径或共享存储，请确认部署配置与此变更兼容。

4. **SYCL 用户（Intel Arc）：** SYCL 安装/卸载脚本（[#36210](https://github.com/ggml-org/llama.cpp/pull/36210)）简化了 Ubuntu 和 Windows 上的二进制部署流程。

5. **HIP/ROCm MI100/MI200 用户：** `get_rows` 优化（[#36253](https://github.com/ggml-org/llama.cpp/pull/36253)）为采样密集型工作负载带来可观收益；预计提升 15–23%。

6. **CUDA 长上下文推理：** Flash attention 在大 ubatch + 长上下文下的回归（[#35562](https://github.com/ggml-org/llama.cpp/issues/35562)）影响 Muse Glimmer 30B。如遇长提示词下输出截断，可尝试减小 ubatch size 或等待修复。

---

*数据来源：github.com/ggml-org/llama.cpp，采集于 2026-12-30。实时追踪请查阅 [项目 issue 面板](https://github.com/ggml-org/llama.cpp/issues)。*

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

<think>The user wants me to translate the English technical digest about Ollama into Simplified Chinese. I need to:

1. Translate the entire content while preserving the Markdown structure
2. Keep all URLs, issue/PR numbers, code references, and technical identifiers in their original form
3. Use natural technical Chinese register
4. Output ONLY the translation with no preamble or fences

Let me go through this carefully and translate it section by section.

Let me work through each section:

**Title and date**: "Ollama Digest — 2026-12-30" → "Ollama 速报 — 2026年12月30日"

**Section 1 - Today's Highlights**: Translate naturally
- "The Ollama desktop app is seeing a major refactor of its update subsystem" → "Ollama 桌面应用正在对其更新子系统进行大规模重构"
- "atomic bundle swaps" → "原子化 bundle 替换"
- "certificate verification" → "证书验证"
- "stalled-download bounds" → "下载停滞边界"
- "graceful shutdown coordination" → "优雅停机协调"
- "inference side" → "推理侧"
- "scheduler event-loop architecture" → "调度器事件循环架构"
- "load-queue" → "加载队列"
- "runner references" → "runner 引用"
- "keep-alive deadlines" → "保活截止时间"
- "goroutine" → keep as is or translate contextually
- "reducing contention under concurrent request pressure" → "降低并发请求压力下的竞争"

Let me continue with all sections carefully, maintaining the technical register and natural Chinese flow.

Let me be very careful about:
- Technical terms: GPU, VRAM, RAM, KV cache, API, runner, scheduler, blob, etc.
- Keep all #numbers, URLs, PR references exactly as-is
- Preserve all table structures


- Keep all bold/italic formatting
- Preserve horizontal rules

Let me translate now:

---

# Ollama 速报 — 2026年12月30日

## 1. 今日要闻

Ollama 桌面应用正在对其更新子系统进行大规模重构。今日共有六个 PR（PR #21072–#21077）合并——重构了 macOS 和 Windows 上的完整更新生命周期，包括原子化 bundle 替换、证书验证、下载停滞边界检测，以及优雅停机协调机制。推理侧方面，新的调度器事件循环架构（PR #20771）将加载队列、runner 引用和保活截止时间整合到单一 goroutine 中，降低了并发请求压力下的竞争。

---

## 2. 版本发布与重大变更

| 项目 | 详情 | 链接 |
|---|---|---|
| 无新增正式版本 | 过去24小时内无版本合并 | — |

**进行中的 API 变更：** PR #20838 在 OpenAI 兼容的 `/v1/responses` 端点中新增了对 `custom` 工具的支持，为没有声明参数的

工具返回 `custom_tool_call`（纯文本）负载而非 `function_call`（JSON）。Codex 的 `apply_patch` 等客户端依赖于此格式。在该 PR 合并后请进行测试。

---

## 3. 新模型与硬件支持

| 项目 | 详情 | 链接 |
|---|---|---|
| DeepSeek V4.1 MLX 注意力优化 | 注意力历史现在缓存在 cache K-slot 中，避免了对每个请求的重复存储。 |
| DeepSeek V4.1 MLX 注意力优化 | Attention history stored once in cache K-slot instead of duplicated as K+V on every request, reducing per-request memory overhead on Apple Silicon | [PR #21050](https://github.com/ollama/ollama/pull/21050) |
| AMD Radeon RX 9070 (gfx1201, RDNA4, 16 GB) 分片卸载 | 在使用 Q4_K_M 量化加载模型时，在 `ggml_backend_tensor_set` 阶段触发 segfault——问题编号 #16261；尚未解决 | [Issue #16261](https://github.com/ollama/ollama/issues/16261) |
| `qwen3.6:35b-a3b` 内存核算 | 调度器在 15 GB 内存系统上错误地报告该 16.6 GiB 模型可用内存不足——正在调查中 | [Issue #15650](https://github.com/ollama/ollama/issues/15650) |

---

## 4. 性能与优化

DeepSeek V4.1 在 Apple Silicon 后端上通过注意力历史去重优化消除了每个请求的冗余完整张量副本。AMD Radeon RX 9070 在 Q4_K_M 量化模型加载时仍存在 segfault 问题。调度器在 15 GB 内存系统上对 16.6 GiB 模型的内存报告有误。

| 类别 | 详情 | 链接 |
|---|---|---|
| **上下文窗口默认值** | PR #20883 实现了动态上下文调整：8 GB GPU 上 `gemma4:e4b` 现在默认使用完整 131k 上下文而非被限制在 4k。调度器现在选择能在可用 VRAM 中容纳的最大上下文，而非离散桶（4k / 32k / 256k）。 | [PR #20883](https://github.com/ollama/ollama/pull/20883) |
| **小显存 GPU 层分配** | PR #20116 按比例调整 llama.cpp 的 `--fit` 可用内存目标。在 4 GiB 显存的卡上，`qwen2.5-coder:7b-instruct-q3_K_M` 从 22/29 层 GPU 分配（8.5 tok/s）提升到全部 29 层（13.1 tok/s）。修复 #20114。 | [PR #20116](https://github.com/ollama/ollama/pull/20116) |
| **MLX runner 内存** | DeepSeek V4.1 注意力历史去重消除 Apple Silicon 后端上每个请求的冗余完整张量副本。 | [PR #21050](https://github.com/ollama/ollama/pull/21050) |
| **并发解码吞吐量** | Issue #20398 记录了当 3+ 并发请求占用非连续 KV-cache 槽位且未使用 `--kv-unified` 时，吞吐量下降约 43%。提出了默认启用 `--kv-unified`（当 `OLLAMA_NUM_PARALLEL > 1` 时）的修复方案。 | [Issue #20398](https://github.com/ollama/ollama/issues/20398) |
| **调度器内部通道** | PR #21088 修复了一个死锁：当 `OLLAMA_MAX_QUEUE=0` 时调度器完成/过期通道变为无缓冲通道，导致完成请求在发布过期事件时阻塞，使后续工作的卸载路径陷入停顿。 | [PR #21088](https://github.com/ollama/ollama/pull/21088) |
| **基准测试报告** | PR #21090 阻止慢速 CSV/benchstat 输出阻塞 chat worker——收集器同步调用 `report` 导致结果通道填满并停滞请求发放。 | [PR #21090](https://github.com/ollama/ollama/pull/21090) |
| **冷启动模型加载回归（0.40.21 vs 0.40.19）** | Issue #20219 报告从 0.40.19 升级到 0.40.21 后，冷启动 81 GB MoE 模型从 20–29 秒变为 50–51 秒（约 2 倍减速）。疑似 direct-IO loader 回归。 | [Issue #20219](https://github.com/ollama/ollama/issues/20219) |

---

## 5. 稳定性与回归

| 严重程度 | 问题 | 详情 | 链接 |
|---|---|---|---|
| 🔴 高 | **调度器死锁** | 如果驱逐目标在错误时机收到并发请求，pending 状态的模型加载请求会永久阻塞。影响包括 0.31.1 在内的所有版本；main 分支逻辑未变更。 | [Issue #17408](https://github.com/ollama/ollama/issues/17408) |
| 🔴 高 | **VRAM 预测对混合模型 KV cache 高估 4–8 倍** | `PredictServerVRAM` 始终按 f16 计费 KV cache，忽略 `OLLAMA_KV_CACHE_TYPE` 设置，并对递归/SSM-block 架构（Qwen3.5/3.8、Qwen3-Next）高估 4–8 倍。导致 `keep_alive=-1` 的 runner 被过早驱逐。 | [Issue #19463](https://github.com/ollama/ollama/issues/19463) |
| 🟠 中 | **损坏的 blob 被静默用于推理** | `loadModel` / `scheduleRunner` 从不验证 blob 的 SHA-256 摘要。损坏的 blob 产生静默错误的推理结果——与 #17520/#17537 修复的下载路径问题不同。 | [Issue #20349](https://github.com/ollama/ollama/issues/20349) |
| 🟠 中 | **容器内内存检测** | 在有内存限制的容器内运行时，Ollama 从宿主机读取 `/proc/meminfo` 中的 `MemAvailable` 而非尊重 cgroup 限制，导致模型加载决策错误。 | [Issue #15474](https://github.com/ollama/ollama/issues/15474) |
| 🟠 中 | **`OLLAMA_GPU_OVERHEAD` 被忽略** | 设置 `OLLAMA_GPU_OVERHEAD` 对通过 llama-server runner 运行

的模型（通过 `--fit` 分配层）无效，即预留的 VRAM 缓冲空间未生效。 | [Issue #18679](https://github.com/ollama/ollama/issues/18679) |
| 🟡 低 | **Mac 桌面更新管理权限提升** | 即使提供了有效凭证，非管理员 Mac 账户的"Restart to update"静默失败。 | [Issue #11972](https://github.com/ollama/ollama/issues/11972) |
| 🟡 低 | **MLX runner 内存增长** | 在 64 GB Mac 上，MLX runner 历史记录在约 13 分钟内从 23 GB 增长至 70 GB（swap 从 4.6 GB 增至 37 GB），导致延迟出现异常增长。 |
| 🟡 低 | **CWE-428：Windows 自动启动路径未加引号** | 包含空格的路径（如 `C:\Users\<surname> <Name>\...`）在 Windows 登录时弹出"如何打开此文件？"对话框。 | [Issue #20671](https://github.com/ollama/ollama/issues/20671) |
| ✅ 已修复 | **首次加载时侧边栏动画** | PR #20991、#20193、#19286 均修复了首次加载时侧边栏弹出的动画问题——今日已合并。 | [PR #20991](https://github.com/ollama/ollama/pull/20991) |
| ✅ 已修复 | **VRAM 使用量不匹配（`ollama ps` vs `rocm-smi`）** | 当 mtp-accelerator 模型活跃时，`ollama ps` 报告的 VRAM 低于实际硬件分配。 | [Issue #17251](https://github.com/ollama/ollama/issues/17251) |
| ✅ 已修复 | **终端 Markdown 渲染** | 关于终端 markdown 渲染功能请求（如通过 glow/mdcat）已关闭——状态不明。 | [Issue #5452](https://github.com/ollama/ollama/issues/5452) |

---

## 6. 应用开发者须知

- **调度器变更（PRs #20771、#21088）：** 负载队列和保活截止时间迁移至单一事件循环后，重载部署的尾部延迟应该会有所下降。请在这些 PR 发布版本中上线后观察效果。

- **动态上下文默认值（PR #20883）：** 像 `gemma4:e4b` 这样的模型在受限 GPU 上现在会默认使用更大的上下文窗口。如果应用对 `num_ctx` 值有硬编码的内存预算限制，可能需要重新调整这些阈值——调度器现在会选择最大可能的上下文而非从固定桶中选取。

- **OpenAI Responses API 自定义工具（PR #20838）：** 如果通过 `/v1/responses` 集成 Ollama 并使用外部工具，响应格式从 `function_call`（JSON）变更为 `custom_tool_call`（纯文本）。升级前请更新解析逻辑。

- **Blob 完整性（Issue #20349）：** 当前在加载时不会验证缓存模型 blob 是否与声明的摘要匹配。在生产环境中部署时，应将 blob 存储视为不可信的——建议在任何存储损坏事件后重新哈希文件或重新拉取模型。

- **macOS 更新流程（issue #11972、PRs #21072–#21077）：** 正在进行中的桌面应用更新重构改善了 macOS 后台下载和管理权限提升流程的可靠性。如果依赖托管 Mac 环境中的自动更新功能，这应该能解决多个长期存在的升级失败问题。

- **混合架构 VRAM 核算（Issue #19463）：** 如果运行 Qwen3.5/3.8 或类似的递归/SSM 模型，`ollama ps` 的 VRAM 估算可能偏差 4–8 倍，导致 runner 过早被驱逐。在修复前，建议显式设置 `OLLAMA_KV_CACHE_TYPE=q8_0`，并通过 `nvidia-smi` 或 `rocm-smi` 监控实际 VRAM，而非依赖 `ollama ps` 的数据。</think>



</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

<think>The user wants me to translate this English technical report about LiteLLM into Simplified Chinese. I need to:

1. Output ONLY the translation - no preamble, no explanation, no markdown fences
2. Preserve all Markdown structure exactly
3. Keep URLs, code spans, numbers, dates verbatim
4. Keep project names, repository slugs, usernames, version tags, file paths, API/config identifiers in their original form
5. Use natural technical Chinese - not literal word-for-word

Let me translate this carefully, section by section.
</think>


# LiteLLM 每日简报 — 2026-12-30

---

## 1. 今日要点

v1.117.0-rc.1 和 v1.116.0 稳定版在过去 24 小时内相继发布，两者均已针对 `ghcr.io/berriai/litellm` 容器镜像仓库启用完整的 **cosign 镜像签名校验**。问题单方面，两个 **P1 级别** 缺陷同时出现：Usage 页面在存在大量不同 request tag 时内存占用可达 **10+ GB**，以及 `model_capabilities.py` 中 Rust 层存在内存泄漏，每次 `model_cost_map_reload` 增加 **35–45 MB**，足以导致 2 Gi 内存的 Pod 发生 OOM。积极的方面，aiohttp 传输层卡顿（对已停止后端 40–137 秒超时）已在 PR 阶段修复，语义缓存层也进行了针对性优化，将 Qdrant/Redis/Valkey 语义缓存的重复请求延迟削减了 2–4 秒。

---

## 2. 版本发布与破坏性变更

| 版本 | 类型 | 说明 |
|---|---|---|
| `v1.117.0-rc.1` | 候选发布 | 最新 RC；带 cosign 签名的 Docker 镜像：`ghcr.io/berriai/litellm:v1.117.0-rc.1` |
| `v1.116.0` | 稳定版 | cosign 签名镜像：`ghcr.io/berriai/litellm:v1.116.0` |
| `v1.108.36` | 长期支持版 | `lts` 标签始终追踪最新的 LTS 补丁；拉取 `ghcr.io/berriai/litellm:lts` 获取最新长期支持版本 |

**过去 24 小时内无迁移说明或废弃警告。**

---

## 3. 新增模型与硬件支持

| 项目 | 详情 | 参考 |
|---|---|---|
| **LM Studio 上下文限制** | LiteLLM 现在从 LM Studio 原生 API 读取当前激活的上下文窗口限制，而非依赖静态配置，解决了使用自定义实例 ID 时误识别的问题。 | [#49597](https://github.com/BerriAI/litellm/pull/49597) |
| **Claude Code / Codex MCP 注册** | 新增 `lite configure mcp` CLI 命令，一键将所有网关 MCP 服务器注册到 Claude Code 和 Codex，无需逐用户手动配置。 | [#59019](https://github.com/BerriAI/litellm/pull/59019) |
| **Replicate data URI 图片处理** | Recraft V4 Styles 等 Replicate 模型将生成完毕的图片以内联 data URI（而非下载链接）的形式返回。LiteLLM 现已同时处理两种格式；此前此类请求会返回 500，计费 $0。 | [#62444](https://github.com/BerriAI/litellm/pull/62444) |
| **Gemini / Vertex Omni 健康检查** | Omni 仅限模型（Gemini/Vertex）现在通过 **Interactions API** 进行健康探测，而非发起 chat 调用，避免在实际服务流量时将部署标记为不健康。 | [#58965](https://github.com/BerriAI/litellm/pull/58965) |

---

## 4. 性能与优化

| 领域 | 变更 | 影响 | 参考 |
|---|---|---|---|
| **语义缓存延迟** | 移除对请求 logprobs 的流式响应中每个 reply 的 logprob 存储（此前造成缓存条目膨胀）。 | Qdrant / Redis / Valkey 语义缓存重复请求延迟降低 2–4 秒 | [#62465](https://github.com/BerriAI/litellm/pull/62465) |
| **Bedrock Prompt Cache 稳定性** | 修复了系统提示词末尾变化或多 Agent 轮次切换时 GPT-6.2 prompt cache 失效的问题。 | 避免系统提示词小幅变更导致 prompt cache 丢失 | [#62466](https://github.com/BerriAI/litellm/pull/62466) |
| **Rust model_capabilities LRU 泄漏** | `_capabilities` LRU 缓存将历史的 `litellm.model_cost` 字典固定在内存中。周期性的 `model_cost_map_reload` 导致每次加载增加 35–45 MB，最终 OOM。 | 重载场景下内存占用稳定；修复进行中（P1） | [#62262](https://github.com/BerriAI/litellm/issues/62262) |
| **Usage 页面内存** | 四个端点无限制加载 `LiteLLM_DailyTagSpend` 中所有不同 tag，在大量不同 tag（30 天内 1 M 个不同 tag 实测）时造成 10+ GB 内存峰值。 | 修复进行中（P1） | [#62360](https://github.com/BerriAI/litellm/issues/62360) |
| **Router 事件循环 / fallback 流** | 丢弃的 fallback 流未清理事件循环，导致后续调用 `asyncio.get_event_loop().run_until_complete()` 的调用方出错。 | 提升 async SDK 用户的稳定性 | [#62456](https://github.com/BerriAI/litellm/pull/62456) |
| **aiohttp 传输层卡顿** | 过期的 DNS 缓存 + request_timeout 覆盖 connect timeout，导致对已停止后端的请求卡顿 40–137 秒。`DISABLE_AIOHTTP_TRANSPORT=True` 可在 0.09 秒内返回；`AIOHTTP_TTL_DNS_CACHE=0` 可在 1.2 秒内返回。 | 临时方案已可用；修复进行中 | [#47481](https://github.com/BerriAI/litellm/issues/47481) |

---

## 5. 稳定性与回归问题

> 按严重程度排序（P1 → P3）。标注 ✅ 的表示对应修复 PR 已开放。

### P1 — 严重（修复进行中）

| # | 问题 | 严重程度 | 状态 |
|---|---|---|---|
| #62360 | **Usage 页面内存飙升** — 加载 `LiteLLM_DailyTagSpend` 时无限制，在大量不同 tag 存在时（实测 1 M 个不同 tag / 30 天，v1.115.1）可消耗 **10+ GB**。 | P1 | 修复进行中 |
| #62379 | **Redis 错误时 Rust 预算计数器绕过预算** — Redis 不可达时，Rust 计费计数器引擎即使在 `fail_closed_budget_enforcement: false` 条件下也会删除本地内存计数器，导致 Redis 故障期间顺序和并发请求均可绕过 `max_budget` 限制。 | P1 | 修复进行中 |

### P2 — 高（修复进行中或近期已关闭）

| # | 问题 | 严重程度 | 状态 |
|---|---|---|---|
| #62262 | **Rust LRU 内存泄漏** — `_capabilities` LRU 固定所有历史 `model_cost` 字典；每次 `model_cost_map_reload` 增加约 35–45 MB → 2 Gi Pod OOMKills。 | P1（影响范围：小） | 修复进行中 |
| #47481 | **aiohttp 传输层卡顿 40–137 秒** — 过期 DNS 缓存 + timeout 覆盖导致对已停止后端长时间卡顿。 | P2 | 临时方案：`DISABLE_AIOHTTP_TRANSPORT=True` 或 `AIOHTTP_TTL_DNS_CACHE=0`；修复进行中 |
| #51404 | **Gemini `generateContent` 路由从不冷却失败部署** — 原生路由收到 429 后会重试，但从不将部署标记为不可用，导致后续请求仍会路由至此。 | P2 | 修复进行中 |
| #62018 | **`thinking.budget_tokens` 未做钳制** — 客户端发送的值原样转发；严格的 Anthropic 兼容上游返回 400，导致 Claude Code 降级为非流式。 | P2 | 修复进行中 |
| #62290 | **OpenTelemetry span 未设置 `gen_ai.response.cached`** — 缓存命中仅记录为 `litellm.cache_hit`；`gen_ai.request.model` 仅在缓存命中时添加 provider 前缀，违反 GenAI 规范。 | P2 | 修复进行中 |
| #62343 | **Bedrock AgentCore 搜索丢失 filter** — `search_domain_filter`、`filters` 对象（`domainFilter`、`publishedDateFilter`）以及 `country`/`userLocation` 被静默丢弃。 | P2（影响范围：小） | 修复进行中 |
| #62216 | **Bedrock Invoke/Converse 丢弃 `output_config.task_budget`** — 对 Bedrock 发送 `task_budget`（beta）参数导致返回 400。 | P2（影响范围：小） | 修复进行中 |
| #62295 | **MCP 工具调用在 SIGTERM 时丢失响应** — MCP `tools/call` 进行中请求无论 `GRACEFUL_SHUTDOWN_TIMEOUT` 设置如何都永远收不到结果。 | P2（影响范围：小） | 修复进行中 |
| #59635 | **`output_config.effort` 忽略调用级别/部署级别的 `drop_params`** — 仅检查全局 `litellm.drop_params`。 | P2 | 修复进行中 |
| #62232（SQS） | **SQS 记录器在发送完成前删除事件** — 异步发送失败时，日志事件丢失且不会重试。 | P2（影响范围：小） | 修复进行中 |
| #62019 | **Anthropic `tool_result` shape 不一致** — `content` 为字符串或单元素列表时产生不同 shape 的 `tool_result`，破坏 prompt cache prefix。 | P2 | 修复进行中 |
| #40405 | **单部署 + fallbacks 场景下主部署永不冷却** — 60 秒故障期间每次请求重试 3 次（5–6 秒）才使用 fallback。 | P2（较旧） | 已知设计限制 |
| #62457 | **Responses WebSocket 预算检查使用了错误的预算字段** — 别名命名与计费模型同名时，即使预算充足也返回"Budget exceeded"。 | P2 | 修复进行中 |
| #62458 | **Router 在无密钥请求后将 caller-key 分组冷却** — 无密钥请求冷却了整个分组，导致持有效密钥的调用方收到 429。 | P2 | 修复进行中 |
| #62268 | **缓存条目年龄未暴露** — 无法获知缓存响应的存活时间；功能请求为 `response._hidden_params["cache_age"]` + `x-litellm-cache-age` 响应头。 | P3 | 功能请求（开放中） |
| #62042 | **Customer Management 免费套餐达到限额后未拒绝请求** — 第六个客户组织收到 200 但未被追踪。 | P3 | 功能请求（开放中） |

### P3 — 中等 / 增强需求

| # | 问题 | 摘要 |
|---|---|---|
| #18686 | 新模型、提供商和端点的社区需求汇总中心 |
| #44555 | 功能：按团队设定月度 Token 用量预算（每个租户每月 1 M Token） |
| #41499 | 将 `SpendLogs.metadata` 中的 `model_map_information` 设为可选——当前约占每行数据的 65% |
| #55712 | 在一次 `/guardrails/apply_guardrail` 调用中应用请求指定的 guardrail 列表 |
| #62072 | **`gpt-4o-transcribe` 停用公告** — OpenAI 将于 **2027-02-26** 废弃此模型；建议替换为 `gpt-transcribe` |

---

## 6. 对应用开发者的影响

**需要考虑的即时行动：**

1. **使用 cosign 锁定容器镜像版本。** `v1.116.0` 和 `v1.117.0-rc.1` 均附带了 SLSA 合规的 cosign 签名。如果你的部署流水线尚未验证容器镜像，现在是将上方版本说明中的校验步骤纳入流水线的好时机。

2. **评估 P1 Usage 页面内存问题。** 如果你运行了 LiteLLM UI 且 tag 空间基数较高（大量不同的 `request_tag` 值），请密切关注代理 Pod 的内存使用。四个受影响端点（`GET /spend/daily` 等）无条件加载所有不同 tag。临时缓解措施：限制底层查询返回的时间范围或基数。

3. **如果你使用 Redis 后端计费强制且为多 Pod 部署，请监控预算绕过风险。** Rust 计费计数器在 Redis 连接失败时会静默丢弃内存状态（`fail_closed_budget_enforcement: false` 为默认行为）。修复上线前，考虑将 `fail_closed_budget_enforcement: true` 或在高价值预算场景下增加外部审计层。

4. **如果你使用 LM Studio 后端，上下文窗口自动检测修复**（[#49597](https://github.com/BerriAI/litellm/pull/49597)）应能消除一类因限制值误报导致的"上下文窗口超限"错误。建议对现有 LM Studio 部署进行一次快速验证。

5. **如果你使用 Replicate 图片模型（Recraft 等），data URI 处理**（[#62444](https://github.com/BerriAI/litellm/pull/62444)）修复了一种静默失败模式——请求返回 500、计费 $0，但提供商仍对重试进行了计费。在依赖 Replicate 图片生成功能前，确认已升级至 ≥v1.116.0。

6. **Claude Code / Codex 用户：** 新的 `lite configure mcp` 命令（[#59019](https://github.com/BerriAI/litellm/pull/59019)）可自动化跨团队的 MCP 服务器注册，省去此前每个开发者需要手动配置每个网关服务器的繁琐步骤。

7. **持续关注 `gpt-4o-transcribe` 停用计划**（[#62072](https://github.com/BerriAI/litellm/issues/62072)）——OpenAI 将于 2027-02-26 废弃此模型。请在此日期之前将转录调用路径中所有硬编码的模型名更新为 `gpt-transcribe`。

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

<think>The user wants me to translate the entire English technical report into Simplified Chinese while preserving the Markdown structure exactly. Let me carefully translate this following all the rules specified.

Key points to remember:
1. Output ONLY the translation - no preamble or explanation
2. No markdown fences around the whole output
3. Preserve all Markdown structure: headings, tables, lists, blockquotes, bold/italic, horizontal rules, emoji
4. Keep URLs, link targets, code spans, code blocks, numbers, dates verbatim
5. Keep project names, repository slugs, usernames, version tags, file paths, API/config identifiers in original form
6. Use natural technical Chinese register - not literal word-for-word

Let me translate section by section:

Title:
Unsloth Daily Digest — 2026-12-30
=>
Unsloth 每日摘要 — 2026-12-30

Section 1: Today's Highlights
今天要点

Content:
The Unsloth team closed out 2026 with a significant batch of training and inference bug fixes. The most impactful changes address a critical xFormers attention dropout gradient mismatch that silently corrupted training runs, a MoE LoRA regex bug that accidentally trained excluded expert layers, and several UI/state management fixes in Studio that prevent stale model references across multi-window setups. Desktop app stability on Linux/X11 with WebKit also saw targeted patches.

Unsloth 团队在 2026 年底发布了一批重要的训练和推理修复。最具影响力的变更修复了一个关键的 xFormers attention dropout 梯度不匹配问题——该问题会静默破坏训练运行；以及一个 MoE LoRA 正则表达式 bug，会意外训练被排除的专家层；还有 Studio 中的一系列 UI/状态管理修复，防止多窗口场景下的过期模型引用。Linux/X11 + WebKit 环境下的桌面应用稳定性也进行了针对性修补。

Section 2: Releases & Breaking Changes


发布了最新版本 0.4.3，解决了之前版本中的多个问题并引入了性能优化。目前没有发现破坏性变更，开发团队继续在 `main` 分支上进行开发工作。

几个 PR（例如 #28352）明确针对修复 `main` 分支上损坏的 CI 测试，暗示可能在未来推出潜在版本。

音频模型支持得到显著扩展。Studio 现在可以正确使用音频标记和标签来训练和聊天 **Granite Speech** 和 **Voxtral** 模型。对于 AMD RDNA4 GPU，正在调查与 HIP 非法内存访问相关的 bug，特别是 RX 9060 型号。

多个图形处理单元（gfx1200、gfx1201）存在检测和性能问题。ROCm 7.14/MI300X 平台也面临挑战，在 gfx942 架构上使用融合核时出现步幅断言，需要 MATH 后备方案。

性能优化方面，通过在服务器空闲期间预加载图像和视频库，显著改善了首次图像生成的延迟。多模型内存管理也得到改进。

Token 使用现在可以正确保存和计算，特别是在深度研究报告中。Qwen3-4B 报告新增了 9,010 个 token，解决了之前的计数问题。GRPO 奖励评分逻辑得到优化，可以正确评估数值结果。

Windows 多 GPU 场景下的 MoE 模型性能出现严重瓶颈。目前运行速度远低于预期，约 7-9 tok/s，这可能与 GPU 电源状态有关。AMD RDNA3 前置解码也面临挑战。

AMD 平台尤其困难，Qwen4-35B-A3B 在 Windows + AMD RX 7900 GRE 上仅达到 54-57 tok/s，尽管有进一步优化空间。

训练正确性存在严重风险。关键问题包括 xFormers attention dropout 的梯度不匹配、DecisionTrainer 计算不完整，以及 MoE LoRA 正则表达式意外包含排除层。这些问题可能导致模型训练结果不准确。

多窗口状态管理也存在重大隐患。图像模型设置可能错误共享，聊天页面可能意外卸载模型。桌面应用在 Ubuntu 上出现启动冻结，在长对话中出现严重性能问题。

这些问题需要立即关注和修复，以确保系统的稳定性和可靠性。

技术债务方面存在多个中等级别问题：Windows 远程访问性能不佳，提示处理效率低下。用户需要立即行动，特别是使用 xFormers attention dropout 的用户。

关键风险包括 MoE 模型正则表达式可能意外训练专家层。Studio 多窗口和 API 部署中发现了严重的竞态条件，可能导致生成请求使用错误的模型。Token 计数统计现在可以准确记录深度研究报告的用量，为未来的计费系统奠定基础。

对于 AMD ROCm 用户来说，情况并不乐观。多个问题影响了 RDNA3/4 和 MI300X 硬件的稳定性。用户需要密切关注 #18403 和 #17548 这两个关键 issue，因为这些硬件平台存在潜在的崩溃和性能下降风险。

Windows 多 GPU GGUF 用户也面临挑战。MoE GGUF 模型在多 GPU 环境中出现严重的性能下降，尽管这可能是上游系统问题。团队正在积极调查，用户应关注 #22281 以获取最新进展。
</think>


# Unsloth 每日摘要 — 2026-12-30

## 1. 今天要点

Unsloth 团队在 2026 年底发布了一批重要的训练和推理修复。最具影响力的变更修复了一个关键的 xFormers attention dropout 梯度不匹配问题——该问题会静默破坏训练运行；以及一个 MoE LoRA 正则表达式 bug，会意外训练被排除的专家层；还有 Studio 中的一系列 UI/状态管理修复，防止多窗口场景下的过期模型引用。Linux/X11 + WebKit 环境下的桌面应用稳定性也进行了针对性修补。

---

## 2. Releases & Breaking Changes

| 项目 | 描述 | 链接 |
|------|-------------|------|
| **无新版本** | 过去 24 小时无标签版本发布；开发工作在 `main` 分支持续进行 | — |

**注意：** 多个 PR（如 #28352）明确针对修复 `main` 分支上损坏的 CI 测试，暗示可能即将发布版本。

---

## 3. 新模型与硬件支持

| 类别 | 详情 | 链接 |
|----------|--------|------|
| **音频模型** | Studio 现支持使用正确的音频 token 和标签训练和聊天 **Granite Speech** 和 **Voxtral** 模型 | [#28347](https://github.com/unslothai/unsloth/pull/28347) |
| **AMD RDNA4** | 正在调查 RX 9060 XT (gfx1200) 的 HIP 非法内存访问问题，QLoRA 下融合内核触发 | [#18403](https://github.com/unslothai/unsloth/issues/18403) |
| **AMD gfx1201** | 桌面应用无法检测 RX 9060 (gfx1201) — 调查进行中 | [#22093](https://github.com/unslothai/unsloth/issues/22093) |
| **ROCm 7.14 / MI300X** | gfx942 上 `_scaled_dot_product_flash_attention_backward` 出现步幅断言，需回退到 MATH 模式 | [#17548](https://github.com/unslothai/unsloth/issues/17548) |

---

## 4. 性能与优化

| 领域 | 变更 | 数据 / 详情 | 链接 |
|------|--------|-------------------|------|
| **首图延迟** | 图像/视频库现在在服务器空闲时自我导入，适用于过去 14 天内使用过多模态模型的机器 | 首次生成不再等待库导入 | [#28353](https://github.com/unslothai/unsloth/pull/28353) |
| **多模型内存** | 修复了「保持多个模型加载」功能在无 PyTorch 机器上每张图多计约 8 GB 的问题 | 每张图模型不再过度占用内存 | [#28342](https://github.com/unslothai/unsloth/pull/28342) |
| **Token 计费** | 深度研究报告的 token 使用量现正确保存和统计，记在生成报告的模型名下 | 测试：Qwen3-4B 报告新增 **9,010 tokens**（此前记录为 0） | [#28358](https://github.com/unslothai/unsloth/pull/28358) |
| **GRPO 奖励评分** | 数值奖励现在计算实际值（如 `3^16 = 43046721`）而非指数 | `3^16` 回复现正确得分 `1` | [#28291](https://github.com/unslothai/unsloth/pull/28291) |
| **Windows 多 GPU GGUF** | 跨多 NVIDIA GPU 分割的 MoE 模型运行在 **~7–9 tok/s** 而非预期的 90–110 tok/s；GPU 停留在 P8 功耗状态 | 根因调查中；可能无法由 Unsloth 直接修复 | [#22281](https://github.com/unslothai/unsloth/issues/22281) |
| **AMD RDNA3 prefill** | 针对 gfx1100 上共享专家流规划和 GDN-conv 分配依赖的两项修复 | 长 prefill 开销从 27%/12% 降低 | [#23729](https://github.com/unslothai/unsloth/issues/23729) |
| **Qwen4-35B-A3B (ROCm)** | Windows + AMD RX 7900 GRE 在默认 `--fit-target 512` 下运行 **54–57 tok/s**；在 `--fit-target 992` 下可达 ~75 tok/s | ROCm 上量化加载同样失败 | [#24637](https://github.com/unslothai/unsloth/issues/24637), [#24597](https://github.com/unslothai/unsloth/issues/24597) |

---

## 5. 稳定性与回归问题

按严重程度排序：

| 严重程度 | 问题 | 状态 | 链接 |
|----------|-------|--------|------|
| 🔴 **严重 — 训练正确性** | xFormers attention dropout 在前向和反向传播中丢弃不同权重；梯度与 loss 无关 | **已修复** 于 `#28321` | [#28321](https://github.com/unslothai/unsloth/pull/28321) |
| 🔴 **严重 — 训练正确性** | DecisionTrainer `compute_metrics` 遗漏了最后一个短批次的答案；`load_best_model_at_end` 可能选中错误检查点 | **已修复** 于 `#28341` | [#28341](https://github.com/unslothai/unsloth/pull/28341) |
| 🔴 **严重 — 训练正确性** | MoE LoRA 正则表达式排除专家后仍会训练这些层，改变被排除的权重，浪费内存，产生错误的适配器 | **已修复** 于 `#28302` | [#28302](https://github.com/unslothai/unsloth/pull/28302) |
| 🟠 **高危 — 多窗口状态** | Studio 图像/视频模型选择泄漏过期设置到其他窗口和设备；生成使用了错误模型和错误设置 | **已修复** 于 `#28367` | [#28367](https://github.com/unslothai/unsloth/pull/28367) |
| 🟠 **高危 — 多窗口状态** | 聊天页面未检测到其他窗口/设备/API 卸载了聊天模型，导致「无模型加载」错误 | **已修复** 于 `#28344` | [#28344](https://github.com/unslothai/unsloth/pull/28344) |
| 🟠 **高危 — 桌面崩溃** | 桌面应用在 Ubuntu + WebKit 渲染器 (Tauri) 上卡在启动画面 | 待解决 | [#24580](https://github.com/unslothai/unsloth/issues/24580) |
| 🟠 **高危 — UI 卡顿** | 桌面应用在超长对话中卡顿；WebKitWebProcess 达到 ~100% CPU | 待解决 | [#27739](https://github.com/unslothai/unsloth/issues/27739) |
| 🟡 **中危 — 提示处理** | 在 Pascal GPU (llama.cpp b13729) 上提示处理在 CPU 运行而解码在 GPU | 待解决 | [#27960](https://github.com/unslothai/unsloth/issues/27960) |
| 🟡 **中危 — 远程访问** | Studio 远程访问显示误导性关闭错误、缺少浏览器重试、VPN 下偶发空对话列表 | 待解决 | [#24711](https://github.com/unslothai/unsloth/issues/24711) |

---

## 6. 对应用开发者的意义

### 训练流水线 — 需立即行动

如果你在使用 Unsloth 时启用了 xFormers attention dropout，**请立即更新**。当前 `main` 分支包含一个静默的正确性 bug，梯度与 loss 方向不一致。同样，如果你用带 `target_modules` 正则表达式排除的 MoE 模型（如 GPT-OSS、Qwen3-MoE）进行微调，请验证你的适配器不包含本应排除的专家层（`#28302`）。

### Studio 多窗口 / API 部署

一批 PR（#28367、#28344、#28344、#28370）修复了 Studio 从多浏览器窗口或通过 REST API 访问时的竞态条件。如果你将 Studio 作为共享推理服务器运行，这些修复可防止生成请求静默使用错误模型或过期配置。

### Token 计费

深度研究报告现正确计入账户 token 总量（`#28358`）。如果你基于 Studio 的 token 计数构建了计费或用量追踪，请回填或核对历史数据。

### AMD ROCm 用户

多个开放 issue 针对 RDNA3/4 和 MI300X 硬件上的 ROCm 7.1–7.14。如果你正在 AMD GPU 上运行 Unsloth 的 llama.cpp 分支，预期可能出现崩溃（HIP 非法内存访问）或性能下降。团队正在积极调查；请关注 [#18403](https://github.com/unslothai/unsloth/issues/18403) 和 [#17548](https://github.com/unslothai/unsloth/issues/17548)。

### Windows 多 GPU GGUF

如果你在 Windows 多 NVIDIA GPU 上分割 MoE GGUF 模型并发现约 90% 吞吐量下降，这似乎是电源管理问题（GPU 停留在 P8 空闲状态）—— 可能在上游 llama.cpp 或 Windows CUDA 栈，而非 Unsloth 直接问题（[#22281](https://github.com/unslothai/unsloth/issues/22281)）。

</details>

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*
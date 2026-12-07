# AI 基础设施日报 2026-12-07

> 生成时间: 2026-12-07 03:45 UTC | 覆盖项目: 6 个

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## 横向对比

<think>The user wants me to translate the entire technical report from English to Simplified Chinese. I need to:

1. Translate all text content naturally into Chinese
2. Preserve all Markdown structure (headings, tables, lists, code blocks, etc.)
3. Keep all technical identifiers, URLs, issue numbers, code references unchanged
4. Use natural technical Chinese register

Let me work through this section by section.
</think>


# 跨项目 AI 基础设施动态 — 2026-12-07

---

## 1. 生态全景

AI 推理技术栈正在经历激烈的架构分化与收敛并行的阶段。各项目正沿着硬件和部署维度加速专业化——vLLM 与 SGLang 争夺分布式 prefill/decode 分离的前沿阵地，而 llama.cpp 则坚守"推理无处不在"的理念，支持范围横跨高通、英特尔、AMD 等多种 NPU 芯片。与此同时，Ollama 专注开发者体验，Unsloth 则打通了从微调到推理的完整闭环。今天的共同主线是**量化格式的快速扩张**（FP8、NVFP4、W8A8、MXFP8、block-FP8）以及**多模态正确性**——两者都表明生态已从概念验证走向生产级管道，输出保真度和硬件效率已成为刚性需求。

---

## 2. 活跃度对比

| 项目 | Issues（活跃） | PRs（合并/活跃） | Releases（24h） | CI 状态 | 重点方向 |
|---------|:--------------:|:-------------------:|:--------------:|:---------:|:---------------:|
| **vLLM** | 17 | 14 | 0 | ⚠️ DGX GB10 回归问题 | MoE、P/D 分离、XPU |
| **SGLang** | 23 | 32 | 0 | ✅ 健康（0 broken，929 fixed） | 多模态、DeepSeek-V4.1、NPU |
| **llama.cpp** | 8+ | 15+ | 10 commits | 未知 | 后端优化、Qwen4、AArch64 |
| **Ollama** | 23 | 32 | 0 | 未知 | MLX 稳定性、结构化输出 |
| **Unsloth** | 5+ | 11+ | 0（v0.1.929-beta） | 已加入回归检查 | 微调、llama.cpp 兼容 |

**观察：**

- **SGLang 和 Ollama 并列** PR 吞吐量第一（各 32 个），但 SGLang 的 PR 体量明显更大——涉及 DeepSeek-V4.1 VPP 上游、Rust API 技术栈、NPU 内存分配器、diffusion 内核缓存等。Ollama 的 PR 更为细碎（thinking 恢复、空格边界处理、slot 转发等）。
- **vLLM 的活跃度显著低于** SGLang（PR 数 14 vs 32），这可能反映了 vLLM 更保守的合并节奏，以及当前正专注于颠覆性的 V1 引擎重设计。
- **llama.cpp** 按提交数仍是最高产（24 小时内 10 个 commits），与其作为众多项目底层依赖的角色一致。
- **Unsloth** 是唯一一家在 CI 中主动投入回归测试流程的项目（diffusion-mini、CPU 检查），这与其微调定位相符——在微调场景下正确性回归的代价远高于推理服务场景。

---

## 3. 模型支持竞速

| 模型 / 架构 | vLLM | SGLang | llama.cpp | Ollama | Unsloth |
|---------------------|:----:|:------:|:---------:|:------:|:-------:|
| **Qwen4-35B-A3B（NVFP4/BF16）** | ✅ 深度优化 | ✅ 与 DeepSeek-V4.1 协同优化 | ✅ 融合内核 | ⚠️ 有 bug（metal malloc OOM） | ⚠️ llama.cpp 兼容性问题 |
| **DeepSeek-V4.1** | 🟡 Mooncake 权重传输 | ✅ PD prefill CP + BCG | 🟡 Streaming 修复已合入 | — | 🟡 Indexer 已优化 |
| **GLM-5.3 / GLM-5.3-Flash** | — | ✅ AMD MI355X 配方 | — | — | — |
| **Kimi-K2.5 / Kimi-K3** | — | ✅ 位精确预处理 | — | — | — |
| **Qwen-VL（patch layout）** | — | ✅ 重构版 layout | — | — | — |
| **inkling-2 系列** | — | — | ✅ WeMM-Video 编码器 | ⚠️ 缓存复用失效 | — |
| **Gemma 4（31B MTP）** | — | 🟡 Frozen-KV MTP 崩溃 | — | — | — |
| **FLUX.3 Klein** | — | — | — | — | ✅ AMD gfx1151 W8A8 |
| **qwen4_moe** | ✅ MoE 融合内核 | — | ✅ N-gram PLE 表支持 | — | ⚠️ MLX 不支持 |
| **Basalt 引擎** | — | — | — | — | 🟡 功能请求中 |

### 各项目优势领域

| 维度 | 领先者 | 跟随者 |
|-----------|--------|--------|
| **MoE 生产规模** | **vLLM**（DP/EP slot 同步、MegaMoE、KV offload） | SGLang（DP 负载均衡） |
| **DeepSeek-V4 系列** | **SGLang**（VPP 上游、prefill CP + BCG、SM90 FP8 decode） | vLLM（Mooncake 权重传输） |
| **多模态正确性** | **SGLang**（24h 内完成 Kimi-K2.5/K3、GLM-4/5、Qwen-VL 位精确预处理） | Ollama（media marker 修复） |
| **NPU 芯片多样性** | **Unsloth**（高通 HTP + AdrenoCL 概念验证） | SGLang（Ascend 950、Intel HiCache） |
| **XPU（英特尔数据中心 GPU）** | **vLLM**（pyzes NUMA 绑定、wheel 发布流程） | SGLang（Intel HiCache 统一内存） |
| **Mac / MLX** | **Ollama**（thinking 恢复、parallel slot KV cache） | Unsloth（qwen4_moe MLX 缺口） |
| **Apple Silicon Metal** | — | **Ollama**（MLX 主战场）、llama.cpp（Metal 后端） |
| **AMD ROCm / RDNA** | **llama.cpp**（W8A8、HIP DPP 归约） | SGLang（MI355X GLM-5.3）、Unsloth（gfx1151 W8A8） |

---

## 4. 性能前沿

各项目的优化工作集中于五个明确的压力点，揭示了社区对下一轮边际收益来源的共识：

### KV Cache — 竞争最激烈的战场

| 项目 | 方案 | 影响 |
|---------|----------|--------|
| **vLLM** | 通过 MooncakeConnector KV 直传实现 P/D 分离；Infinia 对象存储 offload 分层；GDN 延迟状态存储（RFC） | 消除 P→D 传输瓶颈；扩展有效内存 |
| **SGLang** | FlashAttention KV cache 转置缓存；LPM 最长前缀缓存（`peek-lpm`）；跨 LoRA adapter 的 Vision encoder 复用 | 减少每轮 forward 的冗余操作；提升前缀命中率 |
| **vLLM** | Gemma 4 KV 去重（每 head/token 仅保留一行 V） | Decode 内存减少约 37.5% |
| **SGLang** | DeepSeek-V4.1 分块 indexer 在 `torch.compile` 下运行 | 防止 32K+ token OOM |
| **Ollama** | Parallel slot KV cache 持久化（id_slot 转发） | 消除每次 slot 切换 2.5–4 分钟的重新处理 |

### 量化 — 扩张中缺乏收敛

| 项目 | 格式 | 目标 |
|---------|--------|--------|
| **vLLM** | Block-FP8、NVFP4、MXFP8（B12x） | Qwen4Exp、DeepSeek-V3.2、SM90/SM12x 上的 MoE |
| **SGLang** | NVFP4、W8A8、BF16 | Qwen4-35B-A3B、FLUX.3 Klein |
| **llama.cpp** | FP8（F8_E4M3）、Q4_0/Q4_1/Q5_1、Q8_0 KV | 广泛模型覆盖、CPU 推理 |
| **Unsloth** | AMD gfx1151 W8A8 | FLUX.3 Klein（16.0 GiB vs 23.3 GiB bf16） |
| **llama.cpp** | AArch64 NEON 量化内核 | ARM CPU 移动端推理 |

> **风险：** 生态围绕量化格式正在分化，缺乏通用互换格式。FP8 至少有三种变体（block-FP8、MXFP8、per-block FP8），各项目处理方式不一。在不同运行时之间迁移 GGUF/AWQ 权重时会产生摩擦。

### 批处理与调度

| 项目 | 创新点 | 意义 |
|---------|-----------|--------------|
| **vLLM** | PEEK 调度策略（集群感知准入） | 自 Ray Serve 以来首个生产级集群感知调度器 |
| **vLLM** | 基于 prefill-token 感知的 DP 负载均衡 | 取代了 MoE+EP 工作负载下基于请求数的朴素路由 |
| **SGLang** | `lpm` 最长前缀匹配前缀缓存 | 前缀哈希树；共享前缀按树而非按请求检查一次 |
| **vLLang** | A100 批次无关矩阵乘法调优 | **回归问题** — SM_86 缺少调优配置；decode 慢 2–3 倍 |
| **SGLang** | ranking 等待队列时跳过 prompt 复制 | 消除每次调度轮次的 2 次完整 prompt 复制 |

### 分布式服务

| 项目 | 功能 | 状态 |
|---------|--------|--------|
| **vLLM** | RL 工作负载容错（4 步生命周期） | RFC 阶段，但预示着生产级加固方向 |
| **vLLM** | Mooncake 单边 RDMA/TCP 权重传输 | 内置 `WeightTransferConfig(backend="mooncake")` |
| **SGLang** | PD 分离共享协议统一 | 追踪中；多个分歧协议并行推进 |
| **vLLM** | Context Parallelism 路线图追踪 | 活跃中；尚未合并 |
| **SGLang** | 通过 gRPC 传递 KV cache events | 消除 KV 感知路由的 ZMQ+msgpack sidecar |

### 内核融合

| 项目 | 融合内容 | 目标 |
|---------|--------|--------|
| **llama.cpp** | 3 步 SIGMOID→SCALE→DSV4_HC_POST | Qwen4Exp CUDA decode |
| **llama.cpp** | GDN conv state + prologue 链 | Qwen3.5/3.6/4 CUDA |
| **llama.cpp** | im2col 加速（small IC×KH×KW） | Vision 模型 CUDA 后端 |
| **vLLM** | FlashInfer MLA eager decode 路径 | 减少 step 关键路径上的 host 开销 |
| **SGLang** | NPU 融合 clipped INT8 MoE 激活 | Ascend A3 W4A8/W8A8 MoE |
| **SGLang** | NPU attention 消除 4 次 host-device 同步 | Ascend prefill/decode 开销削减 |

---

## 5. 分层定位

```
┌─────────────────────────────────────────────────────────────────┐
│                        APPLICATION LAYER                        │
│   Agent 框架、RAG、多模态管道、结构化输出                       │
└──────────────────────┬──────────────────────────────────────────┘
                       │ 调用
┌──────────────────────▼──────────────────────────────────────────┐
│                    GATEWAY / PROXY LAYER                        │
│  LiteLLM  ·  SGLang router  ·  Ollama server                   │
│  - 多云抽象                                                       │
│  - 限速、认证、费用追踪                                          │
│  - 模型路由与降级                                                │
│  - MCP 工具调用                                                  │
└──────────────────────┬──────────────────────────────────────────┘
                       │ 转发调用 / 流式返回
┌──────────────────────▼──────────────────────────────────────────┐
│                  SERVING ENGINE LAYER                            │
│                                                                  │
│   vLLM ────────────── SGLang ────────────── llama.cpp           │
│   PyTorch+CUDA        RadixAttention       Portable C++         │
│   P/D disagg.         前缀缓存            "推理无处不在"        │
│   MoE EP/DP           多模态              后端无关              │
│   XPU 支持            Rust API 技术栈     Qwen4、WeMM-Video     │
│   KV offload          DeepSeek-V4.1       AArch64 NEON          │
│                       NPU（Ascend）                              │
└──────────────────────┬──────────────────────────────────────────┘
                       │ 编排 / 调用
┌──────────────────────▼──────────────────────────────────────────┐
│                  FINE-TUNING / TRAINING LAYER                    │
│                                                                  │
│   Unsloth ─────────────────────────────────────────────────────  │
│   LoRA/QLoRA/DoRA 微调                                          │
│   GRPO + TRL 1.2–1.14 支持                                      │
│   llama.cpp 兼容的 GGUF 导出                                     │
│   NPU（高通 HTP 概念验证）                                       │
│   Live Studio UI（监控、聊天、评测）                              │
└─────────────────────────────────────────────────────────────────┘
```

| 层级 | 主要项目 | 核心差异化 |
|-------|------------------|--------------------|
| **Gateway** | LiteLLM、SGLang router、Ollama server | LiteLLM：多云抽象。SGLang：RadixAttention 路由。Ollama：开发者体验 |
| **Serving（GPU 集群）** | vLLM、SGLang | vLLM：原生吞吐 + 分离架构。SGLang：多模态 + 前缀缓存 + RL 工具支持 |
| **Serving（可移植）** | llama.cpp | 单二进制、覆盖所有硬件目标、无 Python 依赖 |
| **Fine-tuning** | Unsloth | 端到端：微调 → 导出 → 通过 llama.cpp GGUF 推理 |
| **本地运行时** | Ollama、llama.cpp | Ollama：托管体验。llama.cpp：程序化控制 |

**关键定位洞察：** SGLang 和 vLLM 已不再只是"推理服务器"——两者都在向** Agent 服务平台**演进，内置工具调用、前缀缓存、投机解码、RL 容错和多模态管道。服务引擎与 Agent 框架之间的边界正在基础设施层消融。

---

## 6. 趋势信号

### 应用开发者应关注的重点

#### 🔴 高优先级信号

**1. P/D 分离已具备生产条件（vLLM + SGLang）**
MooncakeConnector KV 直传（vLLM #60523）、容错生命周期（vLLM #69590）以及 SGLang 的 prefill CP + BCG 路由组合，意味着 **prefill-decode 分离不再是实验性技术**。在 128K+ 长上下文多节点场景下服务的团队，应评估此方案以获得 20–40% 的吞吐提升。代价是运维复杂度和高速网络互连需求（推荐 RoCE）。

**2. 量化格式碎片化带来可移植性风险**
vLLM、SGLang、llama.cpp 和 Unsloth 各自实现了自己的量化路径（block-FP8、MXFP8、NVFP4、W8A8、Q8_0），**模型权重正日益与运行时绑定**。在一个系统中导出为 `qwen4-35b-nvfp4` 的模型，迁移到另一系统可能需要重新导出。团队应在跨项目共享时统一使用一种互换格式（AWQ 或 GPTQ），将运行时特定格式仅用于生产优化阶段。

**3. MLX 生态在新架构上存在缺口**
Qwen4 MoE 模型在 Ollama MLX 和 Unsloth MLX 上同时不可用。鉴于苹果 M4 Max 和 M4 Ultra 正越来越多地用于本地推理，这是**苹果芯片故事在最强大开源权重模型上的真实缺口**。请关注 [#21543](https://github.com/unslothai/unsloth/issues/21543)（Unsloth）和 Ollama 上游 MLX 依赖的进展。

#### 🟠 中优先级信号

**4. 调度策略多样性正在增长**
vLLM 的 PEEK 和 LPM 策略（scheduling-policy `peek`、`peek-lpm`）代表了一类全新的集群感知、前缀感知调度，彻底改变了多租户推理集群的 GPU 时间分配方式。这与 SGLang 现有的 `peek` 实现遥相呼应。**运行多租户推理的团队应针对这些策略重新跑基准测试**——对于突发性、混合长度的工作负载，吞吐增益可能非常显著。

**5. NPU 支持正从多个方向涌现**
SGLang（Ascend 950 + NPU 内存分配器）、vLLM（Intel XPU + NUMA 绑定）和 Unsloth（高通 HTP 概念验证）都在非 CUDA/NPUs 上投入。，这对于**成本敏感的部署场景**意义重大——H100/H200 的定价令许多团队望而却步。Intel XPU 路径最成熟（有 wheel 发布流程和 NUMA 绑定），其次是 Ascend。高通 NPU 处于最早阶段。规划 2026 年硬件预算的团队应评估这些替代方案。

**6. 结构化输出正确性仍在成熟期**
Ollama 的无限空格 bug（#20234）和 SGLang 的 `["string", "null"]` 标点 bug（#20223）在同一 24 小时窗口内双双浮出水面。如果你在生产中使用 `response_format: { type: "json_object" }` 或 grammar 约束解码，**请审查输出的 JSON 格式是否合规**——特别是在基于 Llama.cpp 的后端和 MLX 运行时上。

#### 🟡 前瞻性信号

**7. Rust 组件正在向上渗透**
SGLang 的 Rust API 技术栈、vLLM 的 Rust 限速器（在 LiteLLM 中）以及 llama.cpp 的 C++ 核心，共同预示着** Rust 将长期占据延迟敏感的推理路径**。构建高吞吐代理的应用开发者应审视自身服务代码是否为瓶颈——而不是推理引擎。

**8. Agent 工作负载正在重塑基础设施**
工具调用（poolside parser 修复、Anthropic 命名工具）、thinking token 恢复、MCP server 集成和 RL 容错在所有项目中趋同，表明**主要工作负载正从对话补全转向自主 Agent**。今天的基础设施决策应考虑多轮、工具调用、长时域会话场景——在这些场景中，前缀缓存命中率和投机解码接受率直接决定成本。

**9. Diffusion 推理进入服务技术栈**
SGLang 的 diffusion 缓存（内核 + 字节码持久化，冷启动 101.8s → 60.1s）和 Unsloth 在 AMD APU 上对 FLUX.3 的 W8A8 优化，标志着**图生成正式进入生产服务领域**。如果你的产品同时包含实时图像生成和 LLM 推理，结合延迟和 VRAM 预算在当前硬件上已变得可控——但需要精细的协同调度。

---

*跨项目动态汇编自 github.com/vllm-project/vllm、github.com/sgl-project/sglang、github.com/ggml-org/llama.cpp、github.com/ollama/ollama 及 github.com/unslothai/unsloth 于 2026-12-07 的活动记录。所有 issue 和 PR 引用均指向各规范上游仓库。*

---

## 各项目详细报告

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to:

1. Translate the content accurately while preserving all Markdown structure
2. Use natural technical Chinese register
3. Keep all URLs, code, numbers, issue references unchanged
4. Keep project names, repository slugs, usernames, etc. in original form
5. Only output the translation, no preamble or explanation
6. No markdown fences around the output

Let me translate section by section:

Title: "vLLM Project Digest — 2026-12-07" → "vLLM 项目速报 — 2026-12-07"

Let me go through each section carefully with proper technical Chinese terminology:

- "Highlights" → "今日要闻"
- "Releases & Breaking Changes" → "版本发布与破坏性变更"
- "New Model & Hardware Support" → "新模型与硬件支持"
- "Performance & Optimization" → "性能与优化"
- "Stability & Regressions" → "稳定性与回归问题"
- "What This Means for Application Developers" → "对应用开发者的实际影响"

I need to be careful with technical terms:
- "KV direct-transfer" → "KV 直传"
- "fault tolerance" → "容错"
- "scheduling policy" → "调度策略"
- "prefix caching" → "前缀缓存"
- "MoE" → "MoE" (keep as-is)
- "batch-invariant" → "批次不变"
- "sm_120" → "sm_120" (keep as-is)
- "NVFP4" → "NVFP4" (keep as-is)
- "DGX Spark GB10" → "DGX Spark GB10" (keep as-is)


- "RTX 5090" → "RTX 5090" (keep as-is)

Now I'll proceed with the full translation, maintaining natural Chinese technical writing style while preserving all formatting and technical precision.
</think>


# vLLM 项目速报 — 2026-12-07

## 1. 今日要闻

vLLM 社区正在积极推进**多平面解聚与 RL 容错能力**：关于改进 MooncakeConnector P/D KV 直传的 RFC 讨论（Issue #60523，24 条评论）以及 RL 工作负载 4 步容错生命周期的提案（Issue #69590），标志着分布式推理的生产就绪性正在提升。在调度领域，两个叠加的 PR（#72311、#72116）引入了 `--scheduling-policy peek` 和 `peek-lpm`，为 V1 引擎带来了集群感知的准入控制和最长前缀匹配前缀缓存。与此同时，DGX Spark GB10 平台暴露出两个关键问题——引擎启动时的内存崩溃（Issue #56824）和长预填充 decode 饥饿（Issue #62574）——需要在 NVIDIA GB10 架构上部署的团队密切关注。

---

## 2. 版本发布与破坏性变更

过去 24 小时内无新版本发布。项目仍基于 `main` 分支的夜间构建（`v0.35.0rc1.dev283+gd4d531388`）。

**迁移注意**：Model Runner v1→v2 迁移（Issue #41286）正在进行中，密集模型（Qwen3-0.6B、OPT-125M）作为首批 CI 测试目标，之后再支持 MoE 模型。

---

## 3. 新模型与硬件支持

| 类别 | 项目 | 详情 | 参考 |
|------|------|------|------|
| **XPU (Intel)** | `ZesXPUPlatform` + NUMA 亲和 | Level Zero Sysman（`pyzes`）后端用于 Intel GPU 平台发现；自动 NUMA 亲和多插槽系统 | [PR #72311](https://github.com/vllm-project/vllm/pull/72311) |
| **XPU** | Wheel 发布流水线 | `vllm-xpu-kernels` 现已发布至 `wheels.vllm.ai/xpu`；统一索引 | [PR #71211](https://github.com/vllm-project/vllm/pull/71211) |
| **XPU** | Qwen3.5 分块 FP8 序列并行 | 分块 FP8（128×128）检查点的融合 all-gather/reduce-scatter GEMM | [PR #70557](https://github.com/vllm-project/vllm/pull/70557) |
| **MoE** | MegaMoE 检查点格式统一 | Qwen4Exp 跨 SM90/SM12x 的统一分块 FP8 加载 | [PR #69722](https://github.com/vllm-project/vllm/pull/69722) |
| **MoE** | SM90 FlashInfer MegaMoE eager 前向 | 主机侧工作区、共享专家、NVFP4 专家支持 | [PR #70629](https://github.com/vllm-project/vllm/pull/70629) |
| **SM12x** | MXFP8 量化激活 | B12x MXFP8 线性层现对所有行数使用 MXFP8 激活 | [PR #70536](https://github.com/vllm-project/vllm/pull/70536) |
| **KV Offload** | Infinia 对象存储层 | 通过 NIXL 后端的 DDN Infinia 二级存储 | [PR #71244](https://github.com/vllm-project/vllm/pull/71244) |
| **Weight Transfer** | Mooncake 单边 RDMA/TCP | 预填充解聚部署的内置 `WeightTransferConfig(backend="mooncake")` | [PR #71858](https://github.com/vllm-project/vllm/pull/71858) |

---

## 4. 性能与优化

### 已合并
- **FlashAttention KV 缓存转置缓存**（[PR #61129](https://github.com/vllm-project/vllm/pull/61129)）：缓存 `kv_cache.transpose(1,2).split(head_size, dim=-1)`，以 `data_ptr()` 为键，消除每次 `forward()` 调用的冗余视图操作。
- **FlashInferMLA eager decode 路径**（[PR #72327](https://github.com/vllm-project/vllm/pull/72327)）：通过 FlashInfer prepared runner 路由 eager 混合预填充+decode，减少步关键路径上的主机开销。
- **预填充 token 感知的 DP 负载均衡**（[PR #72218](https://github.com/vllm-project/vllm/pull/72218)）：`--data-parallel-lb-mode prefill_tokens` 替代严格的请求数路由，在 MoE Expert Parallelism 下混合长度（2K–128K prompt）工作负载中提升吞吐量。

### 进行中 / RFC
- **PEEK 调度策略**（[PR #72311](https://github.com/vllm-project/vllm/pull/72311)）：集群感知的准入顺序（Xie et al., 2026, arXiv:2607.02525），对应 SGLang `peek` 策略的 vLLM 实现。
- **最长前缀匹配前缀缓存**（[PR #72116](https://github.com/vllm-project/vllm/pull/72116)）：`peek-lpm` 构建待处理 block hash 树；每个共享前缀仅检查一次，而非每个请求检查一次。
- **Gemma 4 KV 去重**（[Issue #68778](https://github.com/vllm-project/vllm/issues/68778)）：Global 层从 K 计算 V 但 vLLM 同时缓存两者；每个 head/token 只存一行可将 decode 内存减少约 37.5%。
- **A100 批次不变 matmul 调优**（[Issue #71487](https://github.com/vllm-project/vllm/issues/71487)）：SM 8.0 缺少调优的 Triton 配置——当前 128×128×64 默认值导致 decode 慢 2–3 倍。社区正在征集调优配置或通用回退方案。
- **延迟 GDN 状态存储**（[Issue #71747](https://github.com/vllm-project/vllm/issues/71747)）：使用投机解码时，Gated DeltaNet 层可写一次并在下一步回放接受的 token，减少冗余状态写入。
- **跨 LoRA 适配器复用 Vision Encoder**（[Issue #72069](https://github.com/vllm-project/vllm/issues/72069)）：当前 encoder 缓存 key 包含适配器名称；纯语言 LoRA 可共享缓存的 tower 输出。
- **部分块前缀缓存作为默认值**（[Issue #69082](https://github.com/vllm-project/vllm/issues/69082)）：混合模型需要不同块大小；块级哈希向下取整命中——RFC 提议为状态组提供更细粒度的检查点。

---

## 5. 稳定性与回归问题

| 严重程度 | 问题 | 描述 | 临时方案 / 状态 |
|----------|------|------|-----------------|
| **🔴 严重** | [Issue #56824](https://github.com/vllm-project/vllm/issues/56824) | DGX Spark GB10（统一内存）引擎启动时主机内存崩溃——尽管有 22 GiB 可用仍报 `NV_ERR_NO_MEMORY`。影响 Qwen4Exp + NVFP4 on aarch64。 | 调查中；可能是统一内存分配路径的 bug |
| **🔴 严重** | [Issue #62574](https://github.com/vllm-project/vllm/issues/62574) | 长预填充（100k token）重复饿死并发短请求，在 2× DGX Spark GB10 上。预填充/decode 交织无法恢复。 | 在 TP=2 over RoCE 上可复现；也观察到预填充 OOM 边界 |
| **🔴 严重** | [Issue #71311](https://github.com/vllm-project/vllm/issues/71311) | 当一个 TP worker 在集合 RPC 中抛出异常时，`MultiprocExecutor` 在启动时永远挂起。影响 RTX PRO 6000 Blackwell (sm 120)，TP=8，DeepSeek-V3.2-NVFP4。 | 在 v0.32.0–main (2026-12-01) 可复现 |
| **🟠 高** | [Issue #71487](https://github.com/vllm-project/vllm/issues/71487) | A100（SM 8.0）上 `VLLM_BATCH_INVARIANT=1`：无调优 matmul 配置，decode 比关闭批次不变慢 2–3 倍。 | 需要 SM_86 系列的调优 Triton 配置 |
| **🟠 高** | [Issue #71480](https://github.com/vllm-project/vllm/issues/71480) | SM120（RTX 5090 / RTX PRO 6000）融合 MoE 后端和配置碎片化——6 条重叠路径，无明确默认值。 | RFC 提议统一后端矩阵 |
| **🟠 高** | [Issue #72074](https://github.com/vllm-project/vllm/issues/72074) | 2× RTX 5060 Ti 16 GB（sm_120）上 Qwen4-35B-A3B NVFP4 TP2：decode warmup 时非法内存访问（`qsa_select_paged_decode`）。 | v0.35.0rc1 夜间构建可复现；可能是 sm_120 kernel bug |
| **🟠 高** | [Issue #69047](https://github.com/vllm-project/vllm/issues/69047) | CUDA MPS 下两个引擎共享一个 H200 时，Qwen3.5 MTP (k=3) 非法内存访问。 | v0.33.0；CUDA MPS GPU 共享路径可能缺少隔离 |
| **🟡 中** | [Issue #71515](https://github.com/vllm-project/vllm/issues/71515) | EAGLE-3 draft 词汇表（32k 子集）静默失败于被剪枝集合之外的 token；无用户警告。 | 特性请求：诊断警告 |
| **🟡 中** | [Issue #71275](https://github.com/vllm-project/vllm/issues/71275) | V1 EAGLE-3 投机解码在非英语/领域不匹配的 XGrammar 结构化输出下缺少 realized-τ 的熔断器。 | 自适应提前退出的 RFC |
| **🟡 中** | [PR #72324](https://github.com/vllm-project/vllm/pull/72324) | **Bugfix（开放）**：`--tool-call-parser poolside_v1` 在非流式模式下，当字符串包含 `</tool_call>` 字面量时丢失 tool-call 参数。 | 针对 #72306 的修复 PR |
| **🟡 中** | [PR #70743](https://github.com/vllm-project/vllm/pull/70743) | **Bugfix（开放）**：带前缀缓存的 Hybrid Mamba/GDN 模型中，Mamba 分配预测器低估了外部命中块。 | #70742 的修复 |

---

## 6. 对应用开发者的实际影响

### 紧急行动项

1. **在 A100 上避免 `VLLM_BATCH_INVARIANT=1`**：直到调优的 Triton 配置落地（[Issue #71487](https://github.com/vllm-project/vllm/issues/71487)）。2–3 倍的 decode 回归对延迟敏感型服务影响显著。

2. **DGX Spark GB10 用户**：推迟 Qwen4Exp NVFP4 部署，直至主机内存崩溃 bug（[Issue #56824](https://github.com/vllm-project/vllm/issues/56824)）修复。如必须运行，密切监控 `MemAvailable` 并考虑降低 `--gpu-memory-utilization`。

3. **多引擎 GPU 共享**：CUDA MPS + MTP 非法内存访问（[Issue #69047](https://github.com/vllm-project/vllm/issues/69047)）表明在使用 k>1 投机解码时应避免在 MPS 下共享 H200/H100。

### 值得关注的新能力

- **PEEK 调度**（`--scheduling-policy peek`）和 **LPM 前缀缓存**（`peek-lpm`）即将合并（[PR #72311](https://github.com/vllm-project/vllm/pull/72311)、[PR #72116](https://github.com/vllm-project/vllm/pull/72116)），将提升突发性、混合长度工作负载的吞吐量——合并后值得用你的服务栈进行基准测试。

- **RL 容错生命周期**（[Issue #69590](https://github.com/vllm-project/vllm/issues/69590)）虽处于 RFC 阶段，但表明 vLLM 正在为生产级 RL 训练循环的检查点和副本健康检测进行加固。

- **Mooncake weight transfer 后端**（[PR #71858](https://github.com/vllm-project/vllm/pull/71858)）将简化依赖 RDMA/TCP 权重流传输的预填充解聚部署——无需再维护自定义连接器。

### Intel XPU 路径

Intel GPU 支持正在快速成熟：pyzes NUMA 亲和（[PR #69845](https://github.com/vllm-project/vllm/pull/69845)）和 wheel 发布流水线（[PR #71211](https://github.com/vllm-project/vllm/pull/71211)）使 XPU 部署更具可复现性。Intel Data Center GPU Max 系列用户应评估最新的夜间构建。

---

*本速报基于 2026-12-07 的 vLLM 项目活动生成。实时动态请关注 [github.com/vllm-project/vllm/compare](https://github.com/vllm-project/vllm/compare)。*

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

<think>The user wants me to translate the English technical digest into Simplified Chinese. Let me carefully translate the entire content while following the rules:

1. Output ONLY the translation
2. Preserve the Markdown structure exactly
3. Keep URLs, code spans, numbers, dates, project names, slugs, version tags, file paths, API/config identifiers verbatim
4. Keep issue/PR references as-is
5. Use natural technical Chinese register

Let me translate section by section carefully.

**1. Today's Highlights**
- CI infrastructure is healthy - translate this naturally
- DeepSeek-V4.1 prefill VPP - keep technical terms
- multimodal correctness PRs - keep English terms that are standard in Chinese technical context

**2. Releases & Breaking Changes**
- Translate migration notes naturally

**3. New Model & Hardware Support**
- Keep all technical terms like TP4/EP1, FP8, BF16, etc.
- Keep URLs and numbers

**4. Performance & Optimization**
- Keep all PR numbers and technical terms

**5. Stability & Regressions**
- Keep the severity indicators and technical descriptions

**6. What This Means for Application Developers**
- Translate takeaways naturally

Let me now produce the translation:
</think>


# SGLang 每日简报 — 2026-12-07

---

## 1. 今日要点

CI 基础设施状态良好——追踪 issue 报告 `main` 分支上**0 个broken、3 个flaky、929 个近期修复**的测试。模型支持方面，两条重要能力线正在并行推进：**Qwen4-35B-A3B 在 Ascend 950 上的 Day-0 bring-up**（issue #55298）以及 **DeepSeek-V4.1 prefill VPP 主线上游化**（PR #55816）。同时，一批多模态正确性 PR 已合入，聚焦 Kimi-K2.5/K3、GLM-4/5 系列和 Qwen-VL 的逐像素精确图像预处理（PRs #55535, #55648, #55706），旨在消除与上游 checkpoint processor 之间的舍入和缩放差异。

---

## 2. 版本发布与破坏性变更

过去 24 小时无新版本发布。

> **迁移注意事项：** `/update_weights_from_disk` 端点存在参数声明但未使用的问题（#42544，标记为 inactive）。四个参数（`is_async`、`keep_pause`、`token_step`）已在 `docs/docs/advanced_features/sglang_for_rl.mdx` 中声明和文档化，但无任何代码路径读取它们——`num_paused_requests` 始终为 0。若你依赖异步权重更新，请在使用当前 `main` 分支时验证实际行为。

---

## 3. 新模型与硬件支持

| 项目 | 详情 | 链接 |
|------|------|------|
| **Qwen4-35B-A3B** | 在 **Ascend 950（`arch35`）上 Day-0 支持与优化**，FP8 块级量化与 BF16，非 MTP 与 MTP 模式。已开启路线图追踪 issue。 | [#55298](https://github.com/sgl-project/sglang/issues/55298) |
| **DeepSeek-V4.1 Prefill VPP** | 上游化路线图：DeepSeek-V4.1 各层因层结构不均匀，需要 VPP（可变 prefill 并行度）支持。 | [#55816](https://github.com/sgl-project/sglang/issues/55816) |
| **DeepSeek-V4.1 PD Prefill CP** | 配合 Humming 和 `--moe-a2a-backend nodmat`，启用 prefill context parallelism（CP）、有界解码器重放以及可中断 CUDA Graph（BCG）联合调度。 | [#51749](https://github.com/sgl-project/sglang/pull/51749) |
| **AMD MI355X GLM-5.3-Flash** | 文档 PR 更新 MI355X AgentX 配方为 TP4/EP1，`amd/GLM-5.3-Flash-Quark-MXFP4`，单 kernel + BF16 KV，中/高并发下 ReplaySSM。 | [#55864](https://github.com/sgl-project/sglang/pull/55864) |
| **Intel XPU HiCache** | 在 Intel XPU 上支持统一内存分层缓存（`--enable-unified-memory --enable-hierarchical-cache`），此前代码假定为 CUDA 环境。 | [#48600](https://github.com/sgl-project/sglang/pull/48600) |
| **MLX（Apple Silicon）** | 功能请求：为 `/update_weights_from_disk` 添加原生 MLX 支持，使 Apple Silicon rollout worker 能够热切换 RL 策略 checkpoint。 | [#55253](https://github.com/sgl-project/sglang/issues/55253) |

**其他活跃硬件线：** AMD RDNA3/RDNA4（gfx1100/gfx1201）CI 上游化方案（#46900）；Ascend NPU 内存分配器与注意力同步修复（#54006、#54005）；NPU 融合 INT8 MoE 激活（#53474）。

---

## 4. 性能与优化

| PR | 描述 | 影响 |
|----|------|------|
| [#55611](https://github.com/sgl-project/sglang/pull/55611) | 多模态：将缓存的 CPU 特征通过 `/dev/shm` 硬链接传给调度器，避免为每个请求分配新的共享内存段 | 减少缓存图像场景（Kimi-K2.5/K3、Qwen-VL 系列）的每请求开销 |
| [#54923](https://github.com/sgl-project/sglang/pull/54923) | 调度器：在 `lpm`、`hrrn`、`shortest-prefill-first`、`uniboost` 调度策略下，排列等待队列时跳过 prompt 复制操作 | 每次调度遍历每个请求时消除两次完整 prompt 复制 |
| [#55269](https://github.com/sgl-project/sglang/pull/55269) | DeepSeek-V4.1：在 SM90 上启用 FP8 解码 index scoring——未掩码的 verify 行共享 K tile；普通请求缓存扩展后的 K | 在 SM90 解码路径上为 DeepSeek-V4.1 启用 FP8 |
| [#55582](https://github.com/sgl-project/sglang/pull/55582) | Diffusion：在冷启动间保留编译后的 kernel 和 Python 字节码 | MiniMax-H3（1×B200）首次去噪步骤耗时 **101.8 → 60.1 s**；仅 kernel 部分：**72.3 s** |
| [#54006](https://github.com/sgl-project/sglang/pull/54006) | NPU：在 `NPUPagedTokenToKVPoolAllocator` 中避免分配器同步与冗余解码操作 | 降低 Ascend NPU 上的 host-device 同步开销 |
| [#54005](https://github.com/sgl-project/sglang/pull/54005) | NPU attention：在 `AscendAttnBackend.init_forward_metadata()` 中消除冗余同步——已去除四次 host-device 同步和过大 gather 操作 | 降低 Ascend 上的 prefill/decode 开销 |
| [#53474](https://github.com/sgl-project/sglang/pull/53474) | NPU：在 Ascend A3 上融合裁剪后的 INT8 MoE 激活（clip-before-SiLU SwiGLU + 按行动态量化） | 在非 arch35 Ascend 设备上启用 W4A8/W8A8 MoE |
| [#47477](https://github.com/sgl-project/sglang/pull/47477) | AMD diffusion：在 gfx942 上使用 AITER 单序列批路径 | 在 AMD RDNA3 上启用分组 kernel 路径 |
| [#48426](https://github.com/sgl-project/sglang/pull/48426) | 确定性：将 MQA-logits 分块大小计算与空闲内存解耦——空闲内存因运行而异导致分块非确定性 | 修复稀疏注意力 indexer（DeepSeek-V3.2、GLM-5、DeepSeek-V4）的非确定性问题 |

---

## 5. 稳定性与回归

按影响范围评估严重程度：

| 严重度 | 问题 | 描述 | 状态 |
|--------|------|------|------|
| 🔴 **高** | [#38202](https://github.com/sgl-project/sglang/issues/38202) | DFLASH/DSPARK draft KV pool 使用 `tp_size` 而非 `attn_tp_size` → **Kimi-K3 DP attention 场景下 OOM** | Closed（inactive） |
| 🔴 **高** | [#41579](https://github.com/sgl-project/sglang/issues/41579) | Hybrid-SWA + radix cache 准入产生活锁：SWA 前缀锁钉住了已完成请求未裁剪的最后一个 chunk → **调度器停止准入、GPU 空闲、无日志输出**（MiMo-V2.6-Flash） | Closed（inactive） |
| 🟡 **中** | [#39684](https://github.com/sgl-project/sglang/issues/39684) | `sgl-deep-gemm 0.2.0`：SM90 weight-scale 变换返回一个非拥有型别名（#32188 的后续） | Closed（inactive） |
| 🟡 **中** | [#36711](https://github.com/sgl-project/sglang/issues/36711) | GLM-5.3-Flash 在 `--moe-runner-backend flashinfer_trtllm` 下启动崩溃——`IndexError index 288 out of bounds` | Closed（inactive） |
| 🟡 **中** | [#41609](https://github.com/sgl-project/sglang/issues/41609) | GLM-5.3-Flash-NVFP4 teacher-forced logprobs 在 SM100 上相较 v0.5.20 有漂移（2026-09-18..09-21 之后）——疑似 KDA 融合门控问题（#39688） | Closed（inactive） |
| 🟡 **中** | [#48594](https://github.com/sgl-project/sglang/pull/48594) | Gemma-4 31B 在 `--attention-backend fa4` 下使用 frozen-KV MTP draft 时，长 prompt 触发非法内存访问崩溃；draft 接受长度塌缩至约 1.01 | Open（修复 PR 已存在） |
| 🟡 **中** | [#55738](https://github.com/sgl-project/sglang/issues/55738) | Qwen3-VL 系列：多张高分辨率图像在同一 ViT forward 中编码 → **OOM 导致服务崩溃** | Open |
| 🟡 **中** | [#55761](https://github.com/sgl-project/sglang/issues/55761) | 发送给非音频多模态模型的音频部分被**静默丢弃**（HTTP 200，无音频特征） | Open |
| 🟡 **中** | [#55769](https://github.com/sgl-project/sglang/issues/55769) | Qwen4 `--mamba-ssm-dtype bfloat16` 静默将 GDN prefill 从 FlashInfer 切换为 Triton（SM90）——无日志行 | Open |
| 🟢 **低** | [#42146](https://github.com/sgl-project/sglang/issues/42146) | SM120 上 DeepSeek-V4：设置 `SGLANG_FP8_PAGED_MQA_LOGITS_TORCH=True` 意外禁用了 C4 indexer 的 row-chunk 规划器（128k 上下文多消耗 3.3–3.8 GiB） | Closed（inactive） |
| 🟢 **低** | [#39271](https://github.com/sgl-project/sglang/issues/39271) | DP scheduler rank 在接近 KV 容量取消请求后可能永久停止处理新请求 | Closed（inactive） |
| 🟢 **低** | [#39568](https://github.com/sgl-project/sglang/issues/39568) | Kimi-K3 cookbook 镜像（sglang 0.5.16）在 4×GB200 NVL72 上 TP16 首次解码步骤挂起——权重加载和 autotune 均成功 | Closed（inactive） |

> **CI 状态：** 活跃追踪 issue（#17050）显示 0 broken、3 flaky、929 recently fixed。AMD GPU 测试有独立失败追踪（#45847），跟踪 `test_fp8_moe_triton_runner_with_aiter`。

---

## 6. 对应用开发者的启示

| 要点 | 详情 |
|------|------|
| **多模态正确性修复正在合入** | 若你使用 Kimi-K2.5/K3、GLM-4/5 或 Qwen-VL 的视觉能力，图像预处理正在与上游 checkpoint processor 对齐。逐像素一致性将消除 agent pipeline 中的下游质量差异。 |
| **DeepSeek-V4.1 生产路径日趋成熟** | SM90 上 FP8 解码 scoring（#55269）和 PD prefill CP + BCG（#51749）均在 review 中。规模化运行 DeepSeek-V4.1 的团队应密切关注——这两项将解锁更好的 tensor parallelism 效率和 prefill 吞吐。 |
| **音频输入：请做好兜底** | Bug #55761 意味着发送给非音频模型的音频会静默消失并返回 HTTP 200。在发送多模态 payload 前，请先通过 `/get_model_info` 验证模型能力。 |
| **Gemma-4 投机解码风险** | `fa4` 后端下 frozen-KV MTP draft 在长 prompt 上会崩溃（#48594，修复待合入）。在 PR 合入前，生产环境请避免此配置。 |
| **Rust API 栈已稳定** | 15 个 PR 组成的 Rust API 栈（#51333）已全部合入。若你使用 gRPC 路径，新的 `use_remaining_context` 字段（#44123）允许你请求完整上下文填充响应而不受 token 限制约束。 |
| **gRPC 上的 KV cache 事件流** | PR #54472 将调度器 KV cache 事件以类型化 gRPC stream 形式提供，消除了 KV 感知路由对独立 ZMQ + msgpack 传输通道的依赖。 |
| **Diffusion 冷启动大幅加速** | 启用 kernel 和字节码缓存后，B200 硬件上首次去噪步骤耗时从约 102s 降至约 60s（#55582）。请更新容器 entrypoint 以保留 `/tmp` 跨重启不丢失。 |

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

<think>I need to translate this English technical report into Simplified Chinese, following all the rules provided. Let me carefully translate each section while maintaining:

1. The exact markdown structure (headings, tables, lists, etc.)
2. Technical terms that should remain in English (project names, URLs, version tags, etc.)
3. The natural technical Chinese register
4. All formatting elements

Let me go through it section by section.
</think>


# llama.cpp 每日简报 — 2026-12-07

## 1. 今日要闻

llama.cpp 项目保持高频迭代节奏，后端优化方面取得重要进展。**b13042** 是今日最具影响力的变更，它将 MoE 专家的张量锁定在页内存中，在启用 MoE 缓存并使用 `-lm auto` 时消除了主机到设备的数据传输瓶颈。同时，SYCL 后端正在引入 XMX（AMX）兼容层支持（b13039），CUDA 后端也获得了多项针对 Qwen4 变体的融合内核优化，包括 3 算子 SIGMOID→SCALE→DSV4_HC_POST 融合以及小卷积窗口 im2col 加速。

## 2. 版本发布与破坏性变更

| Commit | 描述 | 影响 |
|--------|------|------|
| [b13042](https://github.com/ggml-org/llama.cpp/releases/tag/b13042) | 启用 MoE 缓存时锁定主机专家（`-lm auto`）（#33612） | **性能** — 消除 mmap 专家权重冗余的 host→device 拷贝 |
| [b13041](https://github.com/ggml-org/llama.cpp/releases/tag/b13041) | server：修复模板丢失媒体标记的问题（#33933） | **Bugfix** — 多模态模板现在正确保留媒体标记 |
| [b13040](https://github.com/ggml-org/llama.cpp/releases/tag/b13040) | server：添加 Anthropic 命名工具支持（#33931） | **功能** — 支持 Anthropic 工具定义中的 `name` 字段 |

近 24 小时内未检测到破坏性 API 或配置变更。

## 3. 新模型与硬件支持

### 新硬件后端
- **SYCL XMX/AMX 兼容层 (1/4)** — b13039 (#32728) 引入了 Intel GPU 后端 XMX 启用的第一阶段支持。这为在支持的 Intel 加速器上启用 AMX tile 矩阵乘法运算奠定了基础。

### 模型架构支持
- **Qwen4 (qwen4exp) 合并 n-gram PLE 表** — PR #33849 新增对 NVIDIA ModelOptimizer 导出的支持，将 n-gram PLE 表存储为单一合并张量，修复了 NVFP4 导出的转换失败问题。
- **WeMM-Video 音频编码器** — PR #32829 添加了 `wemm_audio` 架构支持，用于腾讯的 WeMM-Video 多模态模型。
- **inkling2_loop 层拆分** — PR #33058 修复了循环架构的张量加载问题，这些架构在 cache slot 间共享 alias 权重层。

### 后端专项改进

| 后端 | 变更 |
|------|------|
| **Hexagon** | 融合 MUL_MAT_NX 中混合量化类型支持 (#33861, b13032) |
| **HIP** | warp_prefix_inclusive_sum 的 DPP 路径 (#32867, b13035) |
| **AMD ROCm** | 通过融合内核改善 Qwen4 变体性能 |

## 4. 性能与优化

### 已合并优化（近 24 小时）

| 类别 | Commit/PR | 详情 |
|------|-----------|------|
| **MoE 内存** | b13042 (#33612) | 锁定 mmap 专家张量页面；避免冗余 host→device 拷贝 |
| **CUDA 卷积** | b13037 (#33791) | IC×KH×KW 较小时 im2col 加速 |
| **Qwen4 融合** | b13036 (#33707) | qwen4exp 的 3 算子 SIGMOID→SCALE→DSV4_HC_POST 链融合 |
| **CUDA 跳过逻辑** | b13033 (#33618) | MUL_MAT_ID 和 ADD_ID 中跳过 id=-1 的 slot；避免无效计算 |
| **HIP 归约** | b13035 (#32867) | AMD GPU 的 DPP 方式 warp_prefix_inclusive_sum |

### 评审中的优化 PR

| PR | 描述 | 预期收益 |
|----|------|----------|
| #33868 | CUDA 融合 GDN conv state 和 prologue 链 | 减少 Qwen3.5/3.6/4 GDN 层内存带宽 |
| #33426 | 将 RMSNorm 和 SwiGLU 预量化到 scheduler scratch | 避免 F32 写入 + 独立量化 kernel 启动 |
| #33440 | 为 F16 和 F8_E4M3 添加 RVV 点积 | 加速 RISC-V 量化推理 |
| #33679 | AArch64 NEON 量化内核 | 加速 ARM CPU 量化路径 |
| #33682 | Q8_0 K/V cache 的稀疏 flash attention decode | K/V cache 为 Q8_0 时启用 MMA 内核 |

## 5. 稳定性与回退

### 活跃 Issues（按活跃度排序）

| Issue | 严重程度 | 描述 | 状态 |
|-------|----------|------|------|
| [#30010](https://github.com/ggml-org/llama.cpp/issues/30010) | **高** | AMD RX 7900 XTX 上 Vulkan Eval bug（ErrorDeviceLost） | OPEN — 16 条评论 |
| [#17611](https://github.com/ggml-org/llama.cpp/issues/17611) | 中 | NUMA 系统上 llama-bench 默认线程数错误 | OPEN — 14 条评论 |
| [#27725](https://github.com/ggml-org/llama.cpp/issues/27725) | 中 | CUDA 后端内存泄漏 | OPEN — 12 条评论 |
| [#33673](https://github.com/ggml-org/llama.cpp/issues/33673) | 中 | Qwen4 MTP depth ≥2 时 CUDA 非法内存访问 | OPEN — 8 条评论 |

### 近期关闭的 Issues

| Issue | 描述 | 解决方案 |
|-------|------|----------|
| [#30794](https://github.com/ggml-org/llama.cpp/issues/30794) | 长 prompt 后 RPC DeepSeek V4 token 退化 | CLOSED |
| [#33763](https://github.com/ggml-org/llama.cpp/issues/33763) | Vulkan（Intel UHD）上 Qwen4-35B-A3B 无输出 | CLOSED |
| [#33883](https://github.com/ggml-org/llama.cpp/issues/33883) | Qwen3.8 27B 性能回退 50-66%（v1.0 vs v0.9） | CLOSED |
| [#33827](https://github.com/ggml-org/llama.cpp/issues/33827) | Vulkan gfx1151（Strix Halo）运行 Qwen4 崩溃 | CLOSED — 临时方案：`GGML_VK_DISABLE_COOPMAT=1` |

### 持续关注问题
- **SYCL q4_0/q4_1/q5_1 NaN/inf 问题** — #33634 仍在调查；修复在 PR #33906（将 sycl-id-queries-range 提升为 size_t）
- **Metal granite-4.0-1b 垃圾输出** — #33854 报告 M1 上 prompt 在 GPU 处理超过 24 token 后出现 token 损坏

## 6. 对应用开发者的意义

### 可操作建议

1. **MoE 模型在 CUDA 上运行**：如果你使用 `-lm auto` 运行 Mixtral/MoE 变体，升级到 b13042 应能显著提升吞吐量，因为消除了冗余的 host→device 专家权重传输。

2. **Anthropic 工具使用**：b13040 为 Anthropic API 格式添加了命名工具支持。如果你正在做代理或构建 Anthropic 兼容端点，请更新集成以利用命名工具。

3. **Qwen4 生产环境**：多个融合 CUDA 内核正在为 qwen4exp 合并。如果你使用 ROCm，请监控是否有回退；一个性能回退 issue（#33883）已关闭，但其根本原因可能影响其他配置。

4. **AMD Strix Halo 上的 Vulkan**：如果你在 AMD Strix Halo（gfx1151）上使用 Vulkan，请设置 `GGML_VK_DISABLE_COOPMAT=1` 作为临时方案，直到 coopmat 崩溃问题解决。

5. **Intel GPU 上的 SYCL**：XMX 兼容层仍处于早期阶段（1/4）。如果你在 Intel Data Center GPU Max 系列上，需要稳定性则暂避免在生产环境使用 SYCL。

6. **多模态（llama-server）**：媒体标记修复（b13041）对于使用 server 媒体上传功能的多模态模型很重要——模板现在应正确保留标记。

---

*简报数据来源于 2026-12-07 github.com/ggml-org/llama.cpp 活动记录。*

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

<think>The user wants me to translate the English technical digest about Ollama into Simplified Chinese. I need to:

1. Translate all English text to Simplified Chinese
2. Preserve all Markdown structure exactly (headings, tables, lists, blockquotes, etc.)
3. Keep URLs, issue/PR numbers, code spans, file paths, API/config identifiers in original form
4. Use natural technical Chinese appropriate for a developer newsletter
5. Output ONLY the translation - no preamble, no fences

Let me work through this carefully, section by section.

**Title:**
"Ollama Digest — 2026-12-07" → "Ollama 每日简报 — 2026-12-07"

**Section 1: Today's Highlights**

Original:
"Ollama's 24-hour window shows intense focus on MLX runner stability and structured output correctness. Multiple PRs landed addressing MLX grammars emitting unbounded whitespace (#20235), thinking token recovery on normal EOS (#20231), and parallel slot affinity (#20228). On the issue side, a regression in cold model load times (~2x slower in 0.40.21 vs 0.40.19) and a memory leak pattern where llama3.3 re-runs fail after the first invocation are drawing significant community attention."

Translation:
"过去24小时里，Ollama 的工作重心明显集中在 MLX Runner 的稳定性和结构化输出的正确性上。多条 PR 合并解决了 MLX 语法生成器输出无界空白符（#20235）、正常停止时思考 token 的恢复（#20231）以及并行槽位亲和性（#20228）的问题。在 issue 侧，冷启动模型加载出现回归（0.40.21 比 0.40.19 慢约 2 倍），以及 llama3.3 在首次推理后重新运行时会因内存泄漏而失败，这两个问题正在引起社区的强烈关注。"
 
**Section 2: Releases & Breaking Changes**

The release table shows no new versions in the last 24 hours, though there are two regressions to monitor. The cold load performance issue affects version 0.40.21 when loading large MoE models—taking roughly 50 seconds versus 20-29 seconds on the DGX Spark with an 81 GB model like qwen3.5. The second regression involves the macOS Homebrew installer silently restricting to MLX-only models.

Homebrew v4.19 introduced a silent restriction to MLX-only models, whereas the DMG installation remains unaffected.

**Section 3: New Model & Hardware Support**

The FP8 tensor format is being evaluated for future implementation across text models and MOE architectures like Qwen3-Coder-Next-FP8. Qwen4 cloud hosting is also being discussed as a community feature request.

The next thinking continues with Vulkan performance issues on older AMD hardware—specifically the RX 5700 XT shows roughly 13× slower prompt processing compared to upstream llama.cpp, with generation around 17% slower, likely stemming from driver or scheduler limitations. On macOS 26.1, there's a crash occurring with `inkling-2-mini` due to failed loading of `custom_kernel_relative_attention_bf16_probabilities` on M2 Pro chips.

**Section 4: Performance & Optimization**

Several changes have landed recently addressing GPU overhead calculations and performance bottlenecks. A key fix bounds whitespace in MLX JSON schema grammars to prevent models from generating excessive whitespace tokens during structured output, which reduces latency by approximately 50 seconds on affected operations.

Slot affinity has been improved to maintain conversation KV cache across parallel requests on hybrid and SWA models, eliminating full prompt re-processing when switching between slots. Web search result content is now bounded to prevent large payloads from overflowing model context windows.

Looking at the regression data, cold load times on version 0.40.21 show roughly double the latency compared to 0.40.19 for large MoE models, and Vulkan performance on the RX 5700 XT reveals a significant gap between current implementation and upstream benchmarks—40 tokens/s versus approximately 540 tokens/s. MLX JSON whitespace handling has been improved through the #20235 fix, addressing the ~50 second latency penalty on unbounded runs. Parallel slot prompt re-processing on hybrid models also needs attention.

The parallel slot issue causes 39-50k tokens to be re-processed at 250 tokens/s, adding 2.5-4 minutes per turn, though a fix is available in #20228. There's also a specific problem with MLX inkling-2-mini where the prompt cache fails to reuse, forcing full re-processing on each turn despite other MLX models working correctly.

Looking at stability issues, the most critical is a memory leak with llama3.3 where the model demands 39.4 GiB but only 30 GiB is available on re-runs, indicating GPU memory isn't being properly released after inference. The MLX runner on qwen4:35b-a3b-nvfp4 is also experiencing crashes with resource limit exceeded errors during extended agentic workflows.

A separate regression in version 0.40.21 causes cold model loading to take roughly twice as long for large MoE models. There's also a compatibility issue where llama-server crashes with illegal instruction exceptions on certain x86 processors when loading qwen3.8:27b. Qwen4 models appear to be incorrectly categorizing entire responses as thinking content when generation ends without the proper closing tag, which has an associated fix available. Additionally, there's a problem with structured output involving `["string", "null"]` field formatting.

The Homebrew Ollama installer version 4.19 has silently restricted itself to MLX-only models on macOS, which wasn't the intended behavior. The desktop app is dropping the thinking toggle parameter before it reaches the `/api/chat` endpoint, and web search results are occasionally exceeding local model context limits, triggering HTTP 400 errors despite an available fix. Several correctness issues have been resolved, including thinking token recovery on normal EOS, bounded MLX JSON whitespace handling, and proper id_slot forwarding to llama-server for parallel processing.

For developers working with Apple Silicon, the MLX runner has improved but still has rough edges—particularly with `inkling-2-mini` showing problems with cache reuse and kernel loading, and `qwen4:35b-a3b-nvfp4` exhausting metal memory allocations during extended agentic tasks. It's advisable to monitor these closely and implement periodic checkpoint restarts to prevent long single sessions from failing.

When running `OLLAMA_NUM_PARALLEL` greater than 1 with MoE or sliding window models, the slot affinity fix ensures conversation KV cache persists across parallel requests, eliminating the 2.5–4 minute re-processing overhead previously required on each slot switch.

MLX grammars had a bug causing ~50 second delays in JSON-constrained responses—the fix reduces this significantly. Desktop-integrated agents benefit from Web Search now respecting context limits, preventing massive results from overflowing the model's context window.

For long-running inference servers, the `llama3.3` memory leak on re-runs suggests GPU memory accumulates across sessions, so monitor for OOM errors on subsequent runs of large models. Production MoE serving infrastructure should wait on the ~2× cold load regression fix before upgrading. Developers exposing Ollama via ngrok or Cloudflare Tunnel should review updated authentication documentation to understand unauthenticated local API exposure risks.
</think>


# Ollama 每日简报 — 2026-12-07

## 1. 今日要点

过去 24 小时里，Ollama 的工作重心明显集中在 MLX Runner 的稳定性和结构化输出的正确性上。多条 PR 合并解决了 MLX 语法生成器输出无界空白符（#20235）、正常停止时思考 token 的恢复（#20231）以及并行槽位亲和性（#20228）的问题。在 issue 侧，冷启动模型加载出现回归（0.40.21 比 0.40.19 慢约 2 倍），以及 llama3.3 在首次推理后重新运行时会因内存泄漏而失败，这两个问题正在引起社区的强烈关注。

---

## 2. 版本发布与破坏性变更

| 项目 | 详情 |
|------|---------|
| **无新版本发布** | 过去 24 小时内未发布任何版本。 |

**需关注的活动回归：**

- **#20219** — 冷模型加载在 0.40.21 版本中比 0.40.19 慢约 2 倍（MoE 模型，direct-IO 加载器，81 GB MoE 模型：约 50 秒对比约 20-29 秒）。影响 `qwen3.5:122b-a10b`，测试环境为 DGX Spark。尚无修复 PR。追踪链接：[#20219](https://github.com/ollama/ollama/issues/20219)
- **#20232** — macOS Homebrew 安装程序（`brew install ollama`）自 v4.19 起静默限制为仅 MLX 模型。DMG 安装包不受影响。Bug 链接：[#20232](https://github.com/ollama/ollama/issues/20232)

---

## 3. 新模型与硬件支持

| 主题 | 状态 | 链接 |
|-------|--------|-------|
| **FP8（F8_E4M3）张量类型** | 功能请求已提交；询问是否计划支持文本模型和 MOE 架构（如 Qwen3-Coder-Next-FP8）。 | [#14156](https://github.com/ollama/ollama/issues/14156) |
| **Qwen4 云托管请求** | 社区请求在 Ollama Cloud 上托管 `qwen4:35b-a3b`；Qwen 模型在 `qwen3.5:397b` 下架后目前云端无可用模型。 | [#20220](https://github.com/ollama/ollama/issues/20220) |
| **RDNA1（Radeon RX 5700 XT）上的 Vulkan** | 回归：提示词处理比上游 llama.cpp Vulkan 慢约 13 倍（40 vs 约 540 tok/s）。生成速度慢约 17%。可能为驱动或调度器问题。 | [#19747](https://github.com/ollama/ollama/issues/19747) |
| **macOS 26.1 上的 MLX** | `inkling-2-mini` 在 M2 Pro 上加载时因 `custom_kernel_relative_attention_bf16_probabilities` 失败而 panic。 | [#19900](https://github.com/ollama/ollama/issues/19900) |

---

## 4. 性能与优化

### 已合并

| PR | 变更内容 | 影响 |
|----|--------|--------|
| **#18680** *（已合并）* | 将 `OLLAMA_GPU_OVERHEAD` 纳入 llama-server 容量目标计算。 | 当 `num_gpu=-1` 时，`OLLAMA_GPU_OVERHEAD` 现对 llama-server Runner 生效。 |
| **#20235** | 限制 MLX JSON Schema 语法中的空白符（`max_whitespace_cnt`）。 | 防止模型在结构化输出时生成数千个空白 token；受影响调用的延迟降低约 50 秒。PR：[#20235](https://github.com/ollama/ollama/pull/20235) |
| **#20228** | 将 `id_slot` 转发给 llama-server 以处理并行请求。 | 并行槽位现可保留对话 KV 缓存于 hybrid/SWA 模型上；避免槽位切换时重新处理完整提示词。PR：[#20228](https://github.com/ollama/ollama/pull/20228) |
| **#20226** | 限制 `web_search` 结果内容发送给本地模型。 | 防止 1 MB+ 的搜索结果溢出模型上下文窗口。PR：[#20226](https://github.com/ollama/ollama/pull/20226) |

### 进行中 / 待处理

| Issue / PR | 描述 | 数据 |
|----------|-------------|---------|
| **#20219** | 大型 MoE 模型冷启动加载回归，0.40.21 vs 0.40.19。 | 慢约 2 倍（50 秒 vs 20-29 秒）。 |
| **#19747** | RX 5700 XT 上 Vulkan 提示词吞吐。 | 40 tok/s vs 上游约 540 tok/s（差距约 13 倍）。 |
| **#20234/#20235** | MLX JSON 空白符限制。 | 无界运行时延迟约 50 秒；#20235 已修复。 |
| **#20227/#20228** | Hybrid 模型并行槽位提示词重新处理。 | 每次槽位切换重新处理 39-50k token，以 250 tok/s 计算耗时 2.5–4 分钟。#20228 已修复。 |
| **#20209** | MLX inkling-2-mini 提示词缓存从不复用。 | 每次都完整重新处理；其他 MLX 模型正常。 |

---

## 5. 稳定性与回归问题

按预估严重程度排序：

| 严重程度 | Issue | 描述 | 修复 PR |
|----------|-------|-------------|--------|
| 🔴 高 | **#13556** | `llama3.3` 重新运行时报 OOM："模型需要 39.4 GiB 但仅有 30 GiB 可用。" 首次推理后 GPU 内存未释放。16 条评论。 | — |
| 🔴 高 | **#20216** | MLX Runner 在使用 `qwen4:35b-a3b-nvfp4` 进行长时间 agent 任务时 panic，报 `[metal::malloc] Resource limit (499000) exceeded`。 | — |
| 🔴 高 | **#20219** | 大型 MoE 模型冷启动加载回归，0.40.21 中慢约 2 倍。 | — |
| 🟠 中 | **#20212** | 部分 x86 CPU 上 `llama-server` 加载 `qwen3.8:27b` 时崩溃，报 `EXCEPTION Illegal Instruction`。 | — |
| 🟠 中 | **#20230** | Qwen4 生成结束时若缺少 `</think>` 标签，整段回复被标记为 `thinking`。 | [#20231](https://github.com/ollama/ollama/pull/20231) |
| 🟠 中 | **#20223** | 结构化输出时含 `["string", "null"]` 字段会输出多余 JSON 标点符号而非值。 | — |
| 🟠 中 | **#20232** | Homebrew Ollama 自 v4.19 起静默限制 macOS 为仅 MLX 模型。 | — |
| 🟡 低 | **#20221** | Desktop 应用中 thinking 开关（`think: false`）在到达 `/api/chat` 前被丢弃。 | — |
| 🟡 低 | **#20225** | Web Search 结果超出本地模型上下文限制 → macOS Desktop 报 HTTP 400。 | [#20226](https://github.com/ollama/ollama/pull/20226) |

**今日已修复的正确性问题：**
- [#20231](https://github.com/ollama/ollama/pull/20231) — 正常停止时恢复未闭合的思考块（修复 #20230）
- [#20235](https://github.com/ollama/ollama/pull/20235) — 限制 MLX JSON 空白符（修复 #20234）
- [#20228](https://github.com/ollama/ollama/pull/20228) — 将 id_slot 转发给 llama-server（修复 #20227）
- [#20226](https://github.com/ollama/ollama/pull/20226) — 限制 web_search 内容（修复 #20225）

---

## 6. 对应用开发者的影响

1. **MLX Runner 在 Apple Silicon 上仍在完善中，但已取得进展。** `inkling-2-mini`（缓存复用、内核加载）和 `qwen4:35b-a3b-nvfp4`（metal malloc 耗尽）的持续问题表明，MLX 后端在 agent 型工作负载中仍需谨慎监控。避免单次超长会话，或实现定期检查点重启。

2. **Hybrid/SWA 模型的并行推理现已正确保留 KV 缓存。** 如果你在 `OLLAMA_NUM_PARALLEL > 1` 条件下运行 MoE 或滑动窗口模型，[#20228](https://github.com/ollama/ollama/pull/20228) 中的修复消除了每次槽位切换时完整提示词的重新处理，避免了 2.5–4 分钟的等待。

3. **MLX 结构化输出延迟已降低。** MLX 语法生成器中的无界空白符 bug 会给 JSON 约束响应增加约 50 秒延迟。如果你对 MLX 模型使用 `format: "json"`，#[20235](https://github.com/ollama/ollama/pull/20235) 中的修复意味着显著的改善。

4. **Ollama Desktop 中的 Web Search 现已尊重上下文限制。** 如果你在构建 Desktop 集成的 agent，[#20226](https://github.com/ollama/ollama/pull/20226) 中的修复可防止大型搜索结果溢出模型上下文窗口导致 HTTP 400。

5. **大型模型重新运行存在内存管理回归——请测试你的重新运行模式。** `llama3.3` 重新运行时的内存泄漏（#13556）表明，长时间运行的推理服务器可能在多个会话间累积 GPU 内存。如果你观察到大型模型的第二次及后续运行报 OOM，这是一个已知待修复的问题。

6. **大型 MoE 部署升级时请谨慎。** 0.40.21 中约 2 倍的冷启动加载回归（#[20219](https://github.com/ollama/ollama/issues/20219)）影响 80+ GB GGUF 模型上的 direct-IO 加载器。在问题解决前，建议生产 MoE 服务基础设施暂缓升级。

7. **认证相关警告现已写入文档。** PR [#20210](https://github.com/ollama/ollama/pull/20210) 在代理和隧道 FAQ 示例中添加了明确的访问控制警告。如果你要通过 ngrok 或 Cloudflare Tunnel 暴露 Ollama，请查阅更新后的文档，确保了解本地 API 的无认证暴露风险。

---

*简报结束。数据来源为 github.com/ollama/ollama 于 2026-12-07 的活动记录。*

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

<think>The user wants me to translate the entire English technical digest into Simplified Chinese. I need to:

1. Translate all headings, body text, and table content
2. Keep all Markdown structure intact
3. Keep URLs, issue numbers, version tags, code, etc. as-is
4. Use natural technical Chinese register
5. Output ONLY the translation, no fences, no preamble

Let me translate section by section carefully.

**Section 1: Today's Highlights**
- "Today's Highlights" → "今日要闻"
- "A **proxy throughput regression** between v1.110.3 and v1.112.1 has surfaced" → "v1.110.3 和 v1.112.1 之间出现**代理吞吐量回退**"
- "at 60 req/s with a 1-second upstream" → "在上游响应时间 1 秒、60 req/s 的条件下"
- "median latency rises from 1.01 s to 1.68 s (+0.67 s overhead per call)" → "中位延迟从 1.01 秒升至 1.68 秒（每次调用额外增加 0.67 秒）"
- "The regression is not present at 30 req/s, suggesting contention in the request-handling path rather than a pure throughput ceiling." → "在 30 req/s 时未出现此问题，说明瓶颈在请求处理路径的竞争，而非单纯的吞吐量上限。"
- "Meanwhile, the PR queue shows healthy activity on search-provider expansion (Querit, Autom) and a fix for the duplicate `/v1/models` entries bug." → "与此同时，PR 队列中搜索提供商扩展（Querit、Autom）和 `/v1/models` 重复条目 bug 修复工作进展顺利。"

**Section 2: Releases & Breaking Changes**


I'll focus on the release information, noting no new releases in the past 24 hours and warning about potential regressions between specific stable versions.

The release section highlights stability concerns, emphasizing the need to carefully review release notes before upgrading to prevent unexpected compatibility issues.

**Section 3: New Model & Hardware Support**
I'll map OutrCore's model details, converting token limits and ensuring OpenAI compatibility for the Qwen3.8-27b model.

Key updates include 0G Private Computer as a new named provider supporting chat, responses, and embeddings. Sarvam AI is expanding its feature set with audio endpoints for speech-to-text and text-to-speech capabilities. DeepSeek has enhanced its tool offerings with fetch and proxy route capabilities. LM Studio now supports more flexible JSON object response formats, while Bedrock's Responses API introduces system prompt caching to optimize performance.

**Section 4: Performance & Optimization**
Performance improvements focus on reducing unnecessary overhead. The rate-limiter now intelligently skips call management when no limits are configured, minimizing idle system processing. OutrCore model entries aim to improve cost tracking accuracy.

A significant fix addresses duplicate `/v1/models` entries when multiple load-balanced deployments share a model name, ensuring more consistent routing. A new dot-notation key removal method correctly handles escaped dots, resolving silent configuration cleaning failures.

**Known Performance Issue**
A critical regression in v1.112.1 introduces substantial latency, adding approximately 0.67 seconds per request at 60 requests per second. This performance degradation was not present in the previous v1.110.3 version, with no current fix available. Additionally, a medium-severity issue involves MCP stdio event-loop CPU pinning during request cancellation.

**Stability Concerns**
Two key stability risks exist: in-memory spend buffers may be silently dropped during proxy shutdown, and the main spend queue risks losing dequeued batches when database writes fail without Redis fallback. These issues primarily affect configurations with in-memory tracking and no distributed logging infrastructure.

**Medium-Severity Issues**
Bedrock Converse silently drops reasoning effort for non-standard models, while a streaming conversion leaves problematic stream options in upstream requests. Model listing endpoints can return duplicate entries when deployments share naming conventions. Specific model token reporting also shows locally estimated values instead of provider-reported metrics.

**Recent Resolution**
An authorization proxy leak has been closed, resolving a potential security vulnerability where proxy headers were inadvertently forwarded upstream. Additional issues related to OpenTelemetry and legacy schema references are being addressed.

**Recommended Actions**
Avoid upgrading to v1.112.1 for high-concurrency deployments, and carefully review spend logging configurations to prevent potential data loss during proxy restarts.

**New Capability Evaluation**
Multiple search provider integrations are expanding, including Querit, Autom, 0G Private Computer, and DeepSeek tools. LM Studio now offers enhanced JSON output support, while MCP servers gain a kill switch and time-to-first-token timeout configuration. These updates provide more flexible deployment options for complex AI infrastructure.

**Emerging System Risks**
MCP stdio cancellation can cause CPU looping issues, and DeepSeek streaming with Headroom compression requires attention. Bedrock's reasoning effort for third-party models needs careful monitoring to ensure consistent performance across different model configurations.

**Incident Response Priorities**
Critical focus areas include preventing 100% CPU loops during request cancellations, managing DeepSeek streaming compatibility, and implementing robust model reasoning tracking. System administrators should prioritize these areas to maintain stable AI service deployments.

**Technical Context**
Digest generated from GitHub data for BerriAI/litellm on 2026-12-07, highlighting potential infrastructure and performance challenges.
</think>


# LiteLLM Digest — 2026-12-07

---

## 1. 今日要闻

v1.110.3 和 v1.112.1 之间出现**代理吞吐量回退**：在上游响应时间 1 秒、60 req/s 的条件下，中位延迟从 1.01 秒升至 1.68 秒（每次调用额外增加 0.67 秒）。在 30 req/s 时未出现此问题，说明瓶颈在请求处理路径的竞争，而非单纯的吞吐量上限。与此同时，PR 队列中搜索提供商扩展（Querit、Autom）和 `/v1/models` 重复条目 bug 修复工作进展顺利。

---

## 2. Releases 与破坏性变更

| 项目 | 详情 | 状态 |
|------|--------|--------|
| **过去 24 小时内无新 release** | — | — |

> **注意：** 多个 bug 均涉及特定稳定版本之间的回退（v1.81.0 → v1.81.3，v1.110.3 → v1.112.1）。如果你使用固定稳定版路线，升级前请查看 [releases 页面](https://github.com/BerriAI/litellm/releases)。

---

## 3. 新模型与硬件支持

| 提供商 / 模型 | 更新内容 | PR / Issue |
|------------------|------------|------------|
| **OutrCore** | 在模型定价和上下文窗口映射中加入 `outrcore/qwen/qwen3.8-27b`（输入 262k / 输出 131k，OpenAI 兼容） | [#56609](https://github.com/BerriAI/litellm/pull/56609) |
| **0G Private Computer** | 新增命名提供商；`0g/<model>` 现可用于 chat、responses 和 embeddings 端点 | [#52499](https://github.com/BerriAI/litellm/pull/52499) |
| **Sarvam AI** | 功能请求：新增 Saaras（STT）和 Bulbul（TTS）音频端点 | [#52452](https://github.com/BerriAI/litellm/issues/52452) |
| **DeepSeek** | 新增 `Fetch` 工具和代理路由（补充现有 Search 工具） | [#50618](https://github.com/BerriAI/litellm/pull/50618) |
| **LM Studio** | `response_format: "json_object"` 现以 JSON schema 形式发送，不再因 HTTP 400 而失败 | [#56796](https://github.com/BerriAI/litellm/pull/56796) |
| **Bedrock（Responses API）** | 原生 Responses 部署现缓存系统提示，减少每轮调用开销 | [#56634](https://github.com/BerriAI/litellm/pull/56634) |

---

## 4. 性能与优化

| 变更 | 说明 | PR |
|--------|-------------|-----|
| **速率限制器热路径跳过** | 当某个 key/team/部署未配置任何限制时，Rust 速率限制器现在完全跳过调用前后的记账操作，消除无限制路由的空转开销 | [#56719](https://github.com/BerriAI/litellm/pull/56719) |
| **OutrCore 模型条目** | 为 Qwen3.8B-on-OutrCore 添加定价上下文，支持精确成本追踪 | [#56609](https://github.com/BerriAI/litellm/pull/56609) |
| **去重 `/v1/models` 重复条目** | 修复多个负载均衡部署共用 `model_name` 时在模型列表中产生重复条目的 funnel 问题；新增回归测试 | [#56675](https://github.com/BerriAI/litellm/pull/56675) |
| **点号路径键值删除** | `delete_nested_value` 现正确处理路径中转义的点号（`\.`），修复清理配置时的静默无操作 | [#56677](https://github.com/BerriAI/litellm/pull/56677) |

> ⚠️ **已知回退：** [#56532](https://github.com/BerriAI/litellm/issues/56532) — 代理 v1.112.1 在 60 req/s 时每次调用增加约 0.67 秒延迟（相比 v1.110.3 的 1.01 秒升至 1.68 秒）。30 req/s 时未出现。目前尚无修复 PR。

---

## 5. 稳定性与回退

### 高危 / 高严重性

| # | 问题 | 严重性 | 说明 |
|---|-------|----------|-------|
| [#56532](https://github.com/BerriAI/litellm/issues/56532) | **吞吐量回退 v1.110.3 → v1.112.1**：60 req/s 时每次调用增加 0.67 秒 | **高** | Open；尚无修复 PR；疑似处理路径竞争 |
| [#46657](https://github.com/BerriAI/litellm/issues/46657) | **MCP stdio 事件循环在请求取消后 CPU 飙至 100%**；服务器进程泄漏（v1.104.0–v1.105.1） | **高** | Open；影响使用 stdio 后端的 `/mcp/<server>` 端点 |
| [#34805](https://github.com/BerriAI/litellm/issues/34805) | **代理关闭时 in-memory spend 缓冲静默丢失** | **高** | Open；`update_spend` 调用已调度但优雅关闭时丢失 |
| [#35531](https://github.com/BerriAI/litellm/issues/35531) | **主 in-memory spend 队列在 DB 写入失败时丢失已出队批次**（无 Redis 兜底） | **高** | Open；影响 `use_spend_logs_ledger=false` 时的花费准确性 |

### 中等严重性

| # | 问题 | 严重性 | 说明 |
|---|-------|----------|-------|
| [#34105](https://github.com/BerriAI/litellm/issues/34105) | Bedrock Converse 对非 Anthropic/Nova2/GPT-OSS 模型（如 Qwen3）的 `reasoning_effort` 静默丢弃 | 中 | Open |
| [#40068](https://github.com/BerriAI/litellm/issues/40068) | Headroom CCR 流式转换在 `stream_options` 中遗留上游请求 → DeepSeek 400 | 中 | Open |
| [#56669](https://github.com/BerriAI/litellm/issues/56669) | 多个负载均衡部署共用 `model_name` 时 `/v1/models` 返回重复条目 | 中 | 修复 PR 已开：[#56675](https://github.com/BerriAI/litellm/pull/56675) |
| [#56514](https://github.com/BerriAI/litellm/issues/56514) | Codestral FIM 流式返回本地估算 token 数而非 Mistral 返回的实际 usage | 中 | Open |
| [#56003](https://github.com/BerriAI/litellm/issues/56003) | 提示压缩后单行消息未被截断；请求仍超出压缩目标 | 中 | Open |

### 最近已修复（过去 24 小时内 Closed）

| # | 问题 | 修复 |
|---|-------|-----|
| [#20727](https://github.com/BerriAI/litellm/issues/20727) | Gemini `vertex_ai` 直通模式在 v1.81.3 中损坏（相比 v1.81.0 的回退） | Closed |
| [#32202](https://github.com/BerriAI/litellm/issues/32202) | `forward_headers: true` 将代理 `Authorization` 泄漏至上游且未剥离 `x-pass-` 前缀 | Closed |
| [#29583](https://github.com/BerriAI/litellm/issues/29583) | 升级到 1.87.0 后 OpenTelemetry 报错（字段映射问题） | Closed |
| [#26695](https://github.com/BerriAI/litellm/pull/26695) | MCP 工具 schema 中遗留的 `$ref` 在 Anthropic/Fireworks 上解析失败 | Merged |

---

## 6. 对应用开发者的影响

### 立即行动

1. **避免在 v1.112.1 上运行高并发工作负载**（单 worker ≥60 req/s）。吞吐量回退显著。请关注 [#56532](https://github.com/BerriAI/litellm/issues/56532) 的修复进展。

2. **审计 spend 日志配置。** 如果你依赖 in-memory spend 追踪（`use_spend_logs_ledger=false` 且无 Redis），代理重启时预算写入可能静默丢失——参见 [#34805](https://github.com/BerriAI/litellm/issues/34805) 和 [#35531](https://github.com/BerriAI/litellm/issues/35531)。考虑启用 ledger 或 Redis 缓冲作为防护。

3. **检查你的 `/v1/models` 响应。** 如果你有多个负载均衡部署共用 `model_name`，重复条目 bug 已在 [#56675](https://github.com/BerriAI/litellm/pull/56675) 中修复（待合并）；在修复上线前，如果你依赖模型列表做路由或前端展示，请自行做去重逻辑验证。

### 值得关注的新能力

| 能力 | 意义 |
|------------|----------------|
| **Querit 和 Autom 搜索提供商** | 无需自定义适配器代码即可实现多提供商搜索兜底（[#56799](https://github.com/BerriAI/litellm/pull/56799)、[#51040](https://github.com/BerriAI/litellm/pull/51040)） |
| **0G Private Computer** | 通过命名提供商简写访问 TEE 支持的模型 |
| **DeepSeek Fetch 工具** | 结构化网页抓取配合现有搜索，减少对外部 fetch 封装的需求 |
| **OutrCore Qwen3.8B** | 新型高性价比开源权重端点，含精确定价元数据 |
| **MCP 服务器终止开关** | 管理员无需重启即可禁用 MCP 服务器，适用于故障响应（[#56540](https://github.com/BerriAI/litellm/pull/56540)） |
| **TTFT 超时可配置** | 将首 token 超时与流空闲超时分离，实现更精确的 SLO 控制（[#50176](https://github.com/BerriAI/litellm/issues/50176)） |

### 持续监控的风险

- **MCP stdio 取消（CPU 100% 循环）** — 如果你的 agent 使用基于 stdio 的 MCP 服务器且客户端可能在请求中途取消，事件循环可能卡死。在修复发布前，避免取消此类请求。
- **Headroom CCR + DeepSeek 流式** — 如果你在 Headroom 压缩后接入 DeepSeek，流式请求会 400，直到 [#40068](https://github.com/BerriAI/litellm/issues/40068) 修复。
- **Bedrock 第三方模型的 `reasoning_effort`** — 如果你通过 Bedrock Converse 路由 Qwen3 等模型并使用 reasoning effort 提示，这些提示会被静默丢弃。

---

*Digest 基于 [BerriAI/litellm](https://github.com/BerriAI/litellm) GitHub 数据生成 — 2026-12-07*

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to:

1. Translate all the English text into natural Simplified Chinese
2. Preserve the Markdown structure exactly
3. Keep URLs, links, code spans, numbers, dates, version tags, etc. as-is
4. Use natural technical Chinese appropriate for a developer newsletter
5. Output ONLY the translation, no preamble or explanation

Let me translate section by section:

**Title**: Unsloth Digest — 2026-12-07

**Section 1**: Today's Highlights
- Two high-severity llama.cpp compatibility issues surfaced today: a regression in the latest b13029-mix build causing GPU detection failures on Windows/CUDA (#21945), and an unresolved nvfp4 quantization bug from v0.1.925-beta onward (#20277). On the positive side, a substantial PR landed for Live monitor redesign with corrected CPU readings and proportional resizing (#21942), and Snapdragon NPU support via llama.cpp + Qualcomm HTP/AdrenoCL SDK has been successfully built, seeking integration guidance (#21488).

**Section 2**: Releases & Breaking Changes
- No new releases - Latest stable remains v0.1.929-beta (desktop); package 2026.12.3
- llama.cpp version conflict - b13029-mix breaks GPU detection on Windows/CUDA; b12966-mix works
- nvfp4 scale regression - v0.1.925-beta broke nvfp4 GGUF loading (missing attn_qkv.scale); v0.1.919-beta worked

**Section 3**: New Model & Hardware Support
- Snapdragon NPU - Experimental build complete - Compiled llama.cpp against Qualcomm HTP + AdrenoCL SDK; awaiting upstream guidance
- NPU (general) - Feature request under discussion - Community interest in Intel/Qualcomm NPUs; closed as future work


- qwen4_moe encounters runtime issues on macOS due to missing architecture support in the MLX runtime, preventing proper model loading for unsloth/Qwen4-35B-A3B-MLX-4bit variants
- DeepSeek-V4.1 indexer optimization focuses on chunked query scoring within torch.compile to mitigate memory constraints at large context windows (32K+ tokens)
- FLUX.3 Klein implementation shows W8A8 int8 performance on AMD gfx1151 (Strix Halo), achieving comparable speeds to bf16 precision while significantly reducing memory footprint from 23.3 GiB to 16.0 GiB peak usage
- Basalt engine on Windows offers potential inference acceleration beyond llama.cpp, though currently limited to experimental features
- Multi-Token Prediction for Apple Silicon lacks MTPLX implementation, restricting available speedup techniques to CUDA-based approaches (~1.4×–2.2×)

Performance and optimization efforts span multiple components: Live Monitor redesign corrects CPU metric reporting and introduces swap monitoring with unified single-row display; LoRA merge operations leverage FP8 base dequantization with stochastic rounding to resolve type promotion errors during adapter integration; DeepSeek-V4.1 indexer adopts chunked query strategies under torch.compile to handle large context windows efficiently.

FLUX.3 Klein on AMD gfx1151 achieves W8A8 int8 optimization reducing peak memory from 23.3 GiB to 16.0 GiB while maintaining performance parity with bf16 through Triton 3.8 enhancements. Windows Vulkan AMD stability improves with crash retry mechanism using checkpoint fallback, while Dynamic RoPE cache restoration prevents frequency misuse during batch overflow. New CPU regression testing in diffusion workflows and GRPO tool fixes in vLLM server mode (addressing cross-sample history issues) round out recent stability improvements.

Packed varlen operations now handle floor-safe annotations correctly for torch 2.6 compatibility, and bf16 stochastic rounding supports traced operations even when Generator recording isn't available. AMD APU memory allocation now uses GTT pool pricing for image/video workloads on Linux APUs, while ROCm VRAM handling gracefully declines context-free KFD readings without requiring openable KFD render nodes.

Critical issues include GPU detection failures on Windows/CUDA with RTX 3090 at b13029-mix, and missing scale tensors in nvfp4 GGUF models since v0.1.925-beta.

Qwen models show degraded performance with newer llama.cpp versions, while `{{$time}}` in system prompts causes unnecessary reprocessing and tool calling incorrectly nudges the model to continue. Background chat pauses at approval gates in automatic mode have been fixed, as has Blender MCP startup failure from MCP SDK incompatibility in v0.1.915-beta. Windows 11 ARM64 GPU detection fails due to Smart App Control blocking NumPy `.pyd` files, and PCI-E lane count misdetection remains unresolved.

DNS errors occasionally occur during web searches. Windows/CUDA users should hold at b12966-mix until the b13029 regression is resolved, while nvfp4 model users need to revert to v0.1.919-beta or wait for a patch. Apple Silicon MLX users currently lack access to qwen4_moe functionality, though LoRA fine-tuning on FP8 bases now operates correctly. Background approval gates have been fixed.

DeepSeek-V4.1's context scaling is more stable, and NPU inference is emerging as a future consideration. I'll now format the complete translation with proper technical Chinese and maintain the original structure.
</think>


# Unsloth Digest — 2026-12-07

## 1. 今日要点

两条高危 llama.cpp 兼容性问题今天浮出水面：最新版 b13029-mix 在 Windows/CUDA 上引发 GPU 检测故障 ([#21945](https://github.com/unslothai/unsloth/issues/21945))，以及 v0.1.925-beta 以来未解决的 nvfp4 量化缺陷 ([#20277](https://github.com/unslothai/unsloth/issues/20277))。积极的一面是，Live monitor 重新设计的重要 PR 已合并，修正了 CPU 读数并支持比例缩放 ([#21942](https://github.com/unslothai/unsloth/pull/21942))，且通过 llama.cpp + Qualcomm HTP/AdrenoCL SDK 成功构建了 Snapdragon NPU 支持，正在寻求集成指导 ([#21488](https://github.com/unslothai/unsloth/issues/21488))。

---

## 2. 版本发布与破坏性变更

| 项目 | 详情 | 链接 |
|------|--------|------|
| **暂无新版本** | 桌面端最新稳定版仍为 v0.1.929-beta；包版本 2026.12.3 | — |
| **llama.cpp 版本冲突** | b13029-mix 导致 Windows/CUDA GPU 检测异常；b12966-mix 正常 | [#21945](https://github.com/unslothai/unsloth/issues/21945) |
| **nvfp4 scale 回归** | v0.1.925-beta 破坏 nvfp4 GGUF 加载（缺失 `attn_qkv.scale`）；v0.1.919-beta 正常 | [#20277](https://github.com/unslothai/unsloth/issues/20277) |

---

## 3. 新模型与硬件支持

| 类别 | 支持状态 | 备注 |
|----------|----------------------------|-------|
| **Snapdragon NPU** | 实验性构建完成 | 已针对 Qualcomm HTP + AdrenoCL SDK 编译 llama.cpp；等待上游指导 ([#21488](https://github.com/unslothai/unsloth/issues/21488)) |
| **NPU（通用）** | 功能需求讨论中 | 社区对 Intel/Qualcomm NPU 有需求；已关闭，列入未来规划 ([#1794](https://github.com/unslothai/unsloth/issues/1794)) |
| **qwen4_moe** | **MLX 运行时缺失支持** | `unsloth/Qwen4-35B-A3B-MLX-4bit` 在 macOS 上加载失败，原因是缺少该架构支持 ([#21543](https://github.com/unslothai/unsloth/issues/21543)) |
| **DeepSeek-V4.1** | 索引器优化 PR 进行中 | 在 `torch.compile` 下采用分块查询评分，避免 32K+ 上下文时的 OOM ([#21943](https://github.com/unslothai/unsloth/pull/21943)) |
| **FLUX.3 Klein** | AMD gfx1151 (Strix Halo) 上的 W8A8 int8 | 现已与 bf16 速度持平，峰值显存 16.0 GiB（bf16 为 23.3 GiB）；Triton 3.8 的 8-warp rotq 优化 ([#21940](https://github.com/unslothai/unsloth/pull/21940)) |
| **Basalt 引擎** | 功能需求 | 社区请求在 Windows 上使用 Basalt 推理引擎，速度优于 llama.cpp ([#21630](https://github.com/unslothai/unsloth/issues/21630)) |
| **MTP on Apple Silicon** | 功能需求 | 多 Token 预测加速（约 1.4×–2.2×）目前仅支持 CUDA；已请求 MTPLX 移植 ([#20796](https://github.com/unslothai/unsloth/issues/20796)) |

---

## 4. 性能与优化

| 领域 | 变更 | 影响 |
|--------|--------|--------|
| **Live Monitor (Studio)** | 重新设计布局，修正 CPU 读数，新增 Swap 行，支持比例缩放 | UI 准确性提升；所有仪表统一为单行样式 ([#21942](https://github.com/unslothai/unsloth/pull/21942)) |
| **LoRA merge（非 Studio）** | FP8 基模型去量化 + 随机舍入可选优化，用于 `merge_and_unload` | 修复基模型使用 `FP8Linear`/`FbgemmFp8Linear` 时的 `RuntimeError: Promotion for Float8 Types` ([#21931](https://github.com/unslothai/unsloth/pull/21931)) |
| **DeepSeek-V4.1 索引器** | 在 `torch.compile` 下采用分块查询评分 | 防止 32K token 时约 1 GiB/层 OOM，64K 时约 4 GiB，128K 时约 16 GiB ([#21943](https://github.com/unslothai/unsloth/pull/21943)) |
| **AMD gfx1151 (Strix Halo)** | FLUX.3 Klein 的 W8A8 int8 | 峰值显存 16.0 GiB（bf16 为 23.3 GiB）；Triton 3.8 优化实现与 bf16 同速 ([#21940](https://github.com/unslothai/unsloth/pull/21940)) |
| **Windows Vulkan AMD** | 首次访问违规时以 `--ctx-checkpoints 0` 重试崩溃 | 单次重试机制避免离散 AMD 显卡 + Vulkan 的持续启动失败 ([#21930](https://github.com/unslothai/unsloth/pull/21930)) |
| **Dynamic RoPE 缓存** | 修正 auto-fit 梯度测量期间的缓存恢复逻辑 | 防止批次超出原始上下文限制时错误复用频率 ([#20186](https://github.com/unslothai/unsloth/pull/20186)) |
| **Diffusion CI** | 新增 `studio-diffusion-mini` 工作流用于 CPU 回归检查 | 将 `diffusion mini verdict` 标记为 Studio 推理 PR 的必检项 ([#21935](https://github.com/unslothai/unsloth/pull/21935)) |
| **GRPO 工具（TRL 1.2–1.14）** | vLLM 服务模式下的工具调用历史修正 | 防止 `num_generations > 1` 时跨样本历史污染 ([#20747](https://github.com/unslothai/unsloth/pull/20747)) |
| **Packed varlen ops** | torch 2.6 兼容性 floor-safe 注解 | 修复 `test_registered_ops_use_floor_safe_annotations` 失败 ([#21944](https://github.com/unslothai/unsloth/pull/21944)) |
| **bf16 随机舍入** | 在无法记录 Generator 的 torch 上实现追踪舍入步骤 | 修复 `test_bnb_stand_in_traced_step_uses_the_live_weight_and_no_kernel_under_functorch` ([#21939](https://github.com/unslothai/unsloth/pull/21939)) |
| **AMD APU 内存** | Linux AMD APU 上图像/视频模型使用 GTT 池定价 | 修复 Strix Halo / gfx1151 上"常驻多个模型"失败 ([#20625](https://github.com/unslothai/unsloth/pull/20625)) |
| **AMD ROCm VRAM** | 在无可打开 KFD render node 时拒绝上下文无关的 KFD 读数 | 防止在受限 AMD 容器中错误规划模型常驻 ([#16148](https://github.com/unslothai/unsloth/pull/16148)) |

---

## 5. 稳定性与回归问题

| 严重程度 | 问题 | 状态 | 修复 PR |
|----------|-------|--------|--------|
| **Critical** | llama.cpp b13029-mix：Windows/CUDA 上 GPU 检测到但不可用（RTX 3090）；回退到 CPU | Open，0 条评论 ([#21945](https://github.com/unslothai/unsloth/issues/21945)) | 无 |
| **Critical** | v0.1.925-beta 以来 nvfp4 GGUF 加载失败：缺失 `attn_qkv.scale` tensor | Open，2 条评论 ([#20277](https://github.com/unslothai/unsloth/issues/20277)) | 无 |
| **High** | 新版 llama.cpp 导致 Qwen4/Qwen3.8B-27B 性能下降 | Open，0 条评论 ([#21835](https://github.com/unslothai/unsloth/issues/21835)) | 无 |
| **High** | system prompt 中的 `{{$time}}` 导致每条消息都完整重处理 prompt | 已关闭（已修复） ([#21521](https://github.com/unslothai/unsloth/issues/21521)) | — |
| **Medium** | 工具调用引导 prompt 模型"继续" | Open，2 条评论 ([#21660](https://github.com/unslothai/unsloth/issues/21660)) | 无 |
| **Medium** | "自动运行"模式下后台对话在审批门处暂停 | 已关闭（已修复） ([#20630](https://github.com/unslothai/unsloth/issues/20630)) | [#20825](https://github.com/unslothai/unsloth/pull/20825) |
| **Medium** | v0.1.915-beta 中 Blender MCP 因 MCP SDK 2.3.0 不兼容启动失败 | 已关闭 ([#16878](https://github.com/unslothai/unsloth/issues/16878)) | 应已解决 |
| **Low** | Windows 11 ARM64：Smart App Control 阻止 NumPy `.pyd` 导致 GPU 未检测 | Open，2 条评论 ([#20702](https://github.com/unslothai/unsloth/issues/20702)) | 无 |
| **Low** | GPU 选择中 PCI-E 通道数误检测 | Open，1 条评论 ([#20565](https://github.com/unslothai/unsloth/issues/20565)) | 无 |
| **Low** | 网页搜索偶发 DNS 错误 | Open，0 条评论 ([#21892](https://github.com/unslothai/unsloth/issues/21892)) | 无 |

---

## 6. 对应用开发者的意义

1. **Windows/CUDA 用户暂缓更新 llama.cpp。** 如果依赖桌面应用的 GPU 推理，请保持 b12966-mix 版本，直至 b13029 回归问题 ([#21945](https://github.com/unslothai/unsloth/issues/21945)) 被修复。请关注该 issue 以获取热修复信息。

2. **当前 beta 版本的 nvfp4 量化模型无法正常使用。** 如果通过 Unsloth 提供 nvfp4 GGUF 文件，请回退到 v0.1.919-beta 或等待补丁。症状为加载时报 `tensor 'blk.0.attn_qkv.weight' of type nvfp4 requires a weight scale` ([#20277](https://github.com/unslothai/unsloth/issues/20277))。

3. **Apple Silicon MLX 用户暂无法使用 qwen4_moe。** 如果需要在 macOS 上运行 Qwen4 MoE 模型，当前的 MLX 运行时捆绑包不支持该架构。请关注 [#21543](https://github.com/unslothai/unsloth/issues/21543) 获取上游 MLX 更新。

4. **FP8 基模型上的 LoRA 微调现已正常工作。** [#21931](https://github.com/unslothai/unsloth/pull/21931) 中的 `merge_and_unload` 修复解决了将适配器合并到 FP8 基模型时的类型提升错误——重新启用了一个此前静默失败的工作流。

5. **后台审批门已修复。** 如果在"自动运行"模式下运行多聊天工作流，后台对话现在可以正确遵守已记忆的工具授权，无需切换标签页 ([#20825](https://github.com/unslothai/unsloth/pull/20825))。

6. **DeepSeek-V4.1 上下文扩展更稳定。** 分块索引器在 `torch.compile` 下进行长上下文推理时防止 OOM——如果以 32K+ 上下文提供 DeepSeek-V4.1，这是一个重要的稳定性改进。

7. **NPU 推理即将到来。** 社区成员已通过 llama.cpp + Qualcomm HTP 演示了可用的 Snapdragon NPU 构建。这表明在 CUDA/ROCm/Metal 之外，异构加速可能在未来版本中落地 ([#21488](https://github.com/unslothai/unsloth/issues/21488))。

</details>

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*
# AI 基础设施日报 2026-12-27

> 生成时间: 2026-12-27 01:51 UTC | 覆盖项目: 6 个

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## 横向对比

<think>The user wants me to translate the entire technical report from English to Simplified Chinese. I need to maintain all the structure, tables, formatting, and keep all technical identifiers as-is. I should use natural technical Chinese, the register of a Chinese developer newsletter.

Let me translate section by section carefully.

Key terms to handle:
- "Ecosystem Overview" → 生态概览
- "Activity Comparison" → 活动对比
- "Model Support Race" → 模型支持竞赛
- "Performance Frontier" → 性能前沿
- "Layer Positioning" → 层级定位
- "Trend Signals" → 趋势信号

Let me work through this carefully.
</think>


# AI Infrastructure 生态周报 — 2026-12-27

---

## 1. 生态概览

AI 推理技术栈正处于深化与扩展并行的时期：头部开源推理引擎（vLLM、SGLang）正大力投入 KV Cache 基础设施和多模态能力建设，而更广泛的生态正在向消费级和边缘硬件延伸（llama.cpp 的 Vulkan、Ollama/Unsloth 的 ROCm、Intel Xe2 的 SYCL）。网关层（LiteLLM、Ollama）正在走向生产级可观测性和多 Agent 工具调用能力。与此同时，微调工具链（Unsloth）正在追赶推理引擎的分布式训练能力，弥补了此前需要手工编排才能填补的空白。

---

## 2. 活动对比

| 项目 | 层级 | Issues（过去 24h） | PRs（追踪总量） | Releases（过去 24h） | 主要语言 |
|---------|-------|:-----------------:|:-------------------:|:-------------------:|------------------|
| **vLLM** | 推理引擎 | 128（追踪总量） | 500（追踪总量） | 无 | Python + CUDA C++ |
| **SGLang** | 推理引擎 | 20+（每日） | 450+ | 无 | Python + CUDA C++ |
| **llama.cpp** | 本地运行时 / 引擎 | 60+ | 500+ | **8 次提交** | C/CUDA/SYCL/Vulkan/Metal |
| **Ollama** | 本地运行时 + 网关 | 21 | 451 | 无 | Go + CUDA/HIP/Metal |
| **LiteLLM** | 网关 / 代理 | 21 | 451 | 无 | Python |
| **Unsloth** | 微调框架 | 64 | 500+ | 无 | Python + CUDA |

**观察：**
- llama.cpp 是过去 24 小时内唯一发布 Releases 的项目，反映出其横跨 8+ 后端目标的快速迭代节奏。
- SGLang、Ollama 和 LiteLLM 的 Issue/PR 体量几乎一致，说明三者的社区规模和维护速度相近。
- Unsloth 的 Issue 数量较高（64 个）但 PR 相对较少，这反映出训练导向的项目面临更多用户报告的边界情况，PR 接受吞吐量相对受限。

---

## 3. 模型支持竞赛

| 模型 / 架构 | vLLM | SGLang | llama.cpp | Ollama | Unsloth | 备注 |
|---------------------|:----:|:------:|:---------:|:------:|:-------:|-------|
| **Qwen4（MoE、MTP）** | ✓（RFC） | ✓ | ✓ | ✓（GGUF） | ✓ | 全生态覆盖 |
| **DeepSeek-V4.1 / R3** | ✓ | ✓ | — | — | — | 引擎层聚焦 |
| **Gemma 4（MTP）** | — | — | ✓ | ✓（ROCm） | ✓ | 显存优化成为趋势 |
| **Kimi K2.5 / GLM-V（ViT）** | ✓（RFC，CUDA graphs） | ✓（FlashInfer DFlash） | — | — | — | 多模态 ViT 是 vLLM 与 SGLang 的竞速场 |
| **EXAONE 4.0** | — | ✓（推理标记） | ✓（MTP） | — | — | 韩语 / 推理方向 |
| **Olmicro（Gated DeltaNet）** | — | — | ✓（新增） | — | — | 新型架构；llama.cpp 率先支持 |
| **Inkling-2（AMD MoE）** | — | ✓（gfx950 调优） | — | — | — | SGLang 领先 AMD RDNA 4 |
| **Cambricon MLU** | — | ✓（路线图） | — | — | — | 国产芯片 |
| **Qualcomm Hexagon（TTS）** | — | — | ✓（新算子） | — | — | DSP 上的端侧 TTS |
| **Apple Silicon（MLX）** | — | ✓（路线图） | — | — | ✓ | Unsloth 领先 Apple GPU 训练 |

**各维度胜出者：**
- **多模态视觉**：vLLM 在 ViT CUDA Graph 捕获上领先；SGLang 在 FlashInfer 集成上领先。
- **新架构**：llama.cpp 在上游速度上胜出（Olmicro、Hexagon TTS、K-EXAONE MTP）。
- **AMD GPU**：SGLang 在 RDNA 4 / gfx950 调优 MoE 分发表上领先。
- **微调**：Unsloth 是本批次中唯一具备多卡训练专用能力（FSDP2 + GRPO）的项目。
- **推理 / 思考模型**：SGLang 和 llama.cpp 均支持 MTP；LiteLLM 刚刚修复了 DeepSeek V4.1 思考 token 计数的相关问题。

---

## 4. 性能前沿

整个生态的优化工作集中于五个不同的方向：

### KV Cache 与卸载（vLLM、SGLang）
这是目前最活跃的性能前沿。vLLM 正在推进零开销 KV 卸载（空闲连接器无任何可测量开销）、统一存储准入策略以支持 Agent 多轮对话场景，以及在查询时做出请求级晋升决策。SGLang 正在重构 KV rank pool 以获得更清晰的生命周期管理，并新增 DFlash 设备端计划重建功能以消除主机往返开销。两者的方向趋同于同一个洞察：KV Cache 管理已不再是一个内存问题，而是一个调度与预取问题。

### 投机解码（vLLM、SGLang、llama.cpp）
SGLang 在此方向走得最远，实现了 EAGLE 拒绝采样以支持采样树上的随机 RL 工作负载，以及对采样 EAGLE 树进行树块验证——这使得在非确定性接受模式下运行成为可能。llama.cpp 正在修复 MTP 草稿模式在 GB10（DGX Spark）上的崩溃问题以及 GLM-5.4 上 DFlash2 的相关问题。vLLM 的 ngram Triton scan 优化则是另一条路线，瞄准的是解码吞吐而非延迟。

### 跨后端内核优化（llama.cpp 主导）
llama.cpp 以其他项目无法匹敌的速度为各后端发布内核优化：Xe2 的 SYCL DPAS + XMX ESIMD、Vulkan 子组归约、Metal half4x4 反量化、CUDA MoE 列跳过，以及 Hexagon PAD_REFLECT_1D。这种广度反映了 llama.cpp 作为所有硬件后端参考实现的角色。代价则是覆盖面——每个后端都要自行承担正确性维护的负担。

### 分布式训练（Unsloth、SGLang）
Unsloth 修复了多副本设置中导致静默发散的梯度平均 bug，FSDP2 + GRPO 现在已可在 ≥2 GPU 上脱离 vLLM 独立运行。SGLang 的权重缓存守护进程将 Qwen3-235B FP8 加载时间从约 306–327 s 降至 <1 s（通过 CUDA IPC）。训练与服务的边界正在模糊：Unsloth 本质上是一个附加了训练能力的推理引擎，而 vLLM 和 SGLang 都在发布需要训练侧兼容性的功能（LoRA、MoE+LoRA），LoRA dtype 不匹配和 MoE+LoRA 热身崩溃属于双方共享的 bug。

### 路由与网关可靠性（LiteLLM、Ollama）
LiteLLM 的 `usage-based-routing-v2` 存在两个 P2 级问题：TPM 计数器仅在请求完成时更新（并发请求均看到过期计数），以及冷却恢复接入缺少探测机制。这在高吞吐部署场景中是系统性风险。Ollama 的自适应上下文大小（默认取最大可用上下文）和并发吞吐修复相对更稳定，但在 ≥3 并行槽位时仍有边界情况。

---

## 5. 层级定位

```
┌─────────────────────────────────────────────────────────────┐
│  应用层                                                      │
│  Agent 框架、评测套件、用户界面                               │
├─────────────────────────────────────────────────────────────┤
│  网关 / 代理              ← LiteLLM，Ollama（网关模式）      │
│  - 多模型路由、认证、限流、可观测性                           │
├─────────────────────────────────────────────────────────────┤
│  推理引擎                 ← vLLM、SGLang                    │
│  - PagedAttention、调度、投机解码、多模态、                   │
│    分布式推理                                      │
├─────────────────────────────────────────────────────────────┤
│  本地 / 嵌入式运行时      ← llama.cpp、Ollama（本地）        │
│  - CPU/GPU/APU/iGPU/NPU/Metal/Vulkan/SYCL 后端               │
│  - GGUF 模型可移植性                                       │
├─────────────────────────────────────────────────────────────┤
│  训练 / 微调              ← Unsloth                         │
│  - QLORA、DPO、GRPO、FSDP2、多卡分布式                       │
│  - LoRA + MoE 训练                                        │
└─────────────────────────────────────────────────────────────┘
```

**核心区分：**

- **vLLM vs SGLang**：同为推理引擎；vLLM 在内存效率和 Rust 前端对标上领先，SGLang 在投机解码广度和 FlashInfer 集成上领先。两者正趋于功能对等。
- **llama.cpp vs Ollama**：llama.cpp 是一个可嵌入的库 / 运行时；Ollama 是一个自带完整工具链的产品化方案（开箱即用安装器 + API 服务器）。两者共享 GGUF 模型格式但在扩展性上分化。
- **LiteLLM vs Ollama**：均为 API 网关，但 LiteLLM 主要充当外部提供商（OpenAI、Anthropic、Bedrock）的代理 / 路由层，而 Ollama 主要管理本地模型服务。LiteLLM 的强项是提供商抽象；Ollama 的强项是零配置本地部署。
- **Unsloth vs 其他**：Unsloth 是本批次中唯一的训练层项目。它瞄准的是微调而非推理，但其 LoRA + MoE 训练工作与 vLLM/SGLang 服务形成了严格的兼容性要求（LoRA dtype 不匹配、MoE+LoRA 热身崩溃均为共享 bug）。

---

## 6. 趋势信号

### 1. 多模态视觉正在成为一等公民
本期有两个 RFC（vLLM #38175 关于 ViT CUDA graphs；SGLang #33487 关于 FlashInfer MLA kv_rows）表明 ViT 前向传播正在接受与 LLM 解码同等力度的优化审视。预计多模态在 2027 年上半年将在 vLLM 和 SGLang 上达到生产可用状态。

### 2. KV 卸载正在变得零成本
vLLM 的"零开销 OffloadingConnector"（#77160）、SGLang 的 KV rank pool（#61990）以及 llama.cpp 的 MoE 缓存算子（#34984）三方趋同，标志着业界已解决分层 KV 存储的热路径开销问题。这使得在普通硬件上运行百万级 Token 上下文的 Agent 工作负载成为可能。

### 3. Rust 前端是 vLLM 的下一个可靠性门槛
Rust 前端（#44280）是 SGLang 对标项目上评论最多的路线图项。一旦落地，将消除 Python GIL 作为高并发 API 服务器工作负载的瓶颈。密切关注 parity 里程碑公告。

### 4. 投机解码正在收敛到基于树结构的拒绝采样
SGLang 的 EAGLE 拒绝采样（#59809）和树块验证（#59810）是目前最成熟的随机投机解码实现。如果在生产环境中验证稳定，预计该模式将在 2027 年传播到 vLLM 和 llama.cpp。

### 5. NVIDIA 以外的硬件后端多样性正在加速
- **Intel Xe2**（SYCL DPAS + Panther Lake / Wildcat Lake 上的 XMX ESIMD）是目前最强的新后端故事。
- **AMD RDNA 4**（Vulkan 优化、MoE 列跳过、使用 `__expf` 的 softmax）正在获得实质性关注。
- **Qualcomm Hexagon**（通过 llama.cpp 在 DSP 上运行 TTS 算子）标志着向端侧推理的推进。
- **Vulkan**（llama.cpp）正在以子组归约和标量 MUL_MAT_ID 赋能非 CUDA 的通用硬件部署。

### 6. LiteLLM 路由可靠性缺口是生产风险
`usage-based-routing-v2` 上的两个 P2（过期 TPM 计数器 + 无探测的冷却恢复接入）意味着依赖 LiteLLM 内置限流功能的部署在高并发突发负载下可能面临无法控制的成本超支。团队应审查其 LiteLLM 版本，在两个问题修复前考虑设置显式 TPM 缓冲或熔断器。

### 7. Agent 工具调用正在产生新的协议需求
Ollama 的 ACP/MCP 集成（#20815、#20891）、LiteLLM 的并行工具结果排序（#20473）以及思考模型的 token 计量缺口，都在表明整个生态正在紧急适配多轮 Agent 管道。工具调用流式处理的边界情况（孤立结果、畸形 Unicode、畸形工具名）表明这些集成在生产环境中仍较脆弱。

---

**基础设施工程师未来 30 天应关注的事项：**

1. vLLM Rust 前端 parity 里程碑公告
2. SGLang EAGLE 拒绝采样合并及稳定性报告
3. llama.cpp SYCL Xe2 DPAS 在真实工作负载（非微基准）上的验证
4. LiteLLM `usage-based-routing-v2` TPM 过期计数器修复
5. Ollama 自适应上下文大小推广对多模型部署的影响
6. Unsloth Windows QLORA 崩溃解决及 FSDP2+GRPO 稳定性报告

---

## 各项目详细报告

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

<think>The user wants me to translate the English technical report about vLLM into Simplified Chinese. I need to:

1. Translate all the text content while keeping technical terminology accurate
2. Preserve all Markdown formatting exactly
3. Keep URLs, numbers, code references, issue/PR numbers as-is
4. Use natural Chinese technical register
5. Output ONLY the translation, no preamble or explanation

Let me go through the document and translate it carefully.

Key technical terms to handle:
- vLLM - keep as-is
- Batch Invariant Feature - 批处理不变性特性
- CUDA Graph/CUDA Graph Support - CUDA图/CUDA图支持
- ViT (Vision Transformer) - keep as-is or use 视觉Transformer
- multimodal - 多模态
- LoRA - keep as-is (it's a common acronym in Chinese ML communities)
- MoE (Mixture of Experts) - 混合专家模型 or 混合专家
- KV Cache - 键值缓存 or KV缓存
- offloading - 卸载
- disaggregation - 解耦 or 分解
- Triton - keep as-is (kernel compiler)
- ROCm - keep as-is
- Vulkan - keep as-is
- FP8/MXFP4 - keep as-is (common in Chinese)
- prefix caching - 前缀缓存
- speculative decoding - 投机解码
- kernel - 内核/核函数
- backend - 后端
- frontend - 前端
- API - keep as-is
- RFC (Request for Comments) - 技术提案/设计提案
- observability - 可观测性
- LM head - 语言模型头
- embedding - 嵌入

Let me translate the document now:
</think>


# vLLM 项目日报 — 2026-12-27

## 1. 今日要点

vLLM 社区正在积极推进多模态和推理优化相关工作。讨论热度最高的 issue（#27433，115条评论）阐述了**批处理不变性**在实际服务中实现确定性 LLM 的后续工作。一项重要的技术提案（#38175）提出为 Qwen3-VL 和 Kimi K2.5 等多模态模型中的 **Vision Transformer 实现完整 CUDA 图捕获**，旨在提升生产环境中 ViT 前向传播的效率。同时，Rust 前端 parity 路线图（#44280）持续获得关注，团队正朝着用 Rust 重写 Python API Server 进程的方向推进。

---

## 2. 版本发布与破坏性变更

过去24小时内无新版本发布。不过，多项**环境变量迁移至 CLI 参数**的工作正在进行中（依据提案 #25700）：

- **PR #78162**：`VLLM_MAX_AUDIO_PREPROCESS_WORKERS` → `--max-audio-preprocess-workers`（[#78162](https://github.com/vllm-project/vllm/pull/78162)）

应用开发者应关注这些迁移动向，团队正在从全局环境变量逐步转向显式配置选项。

---

## 3. 新模型与硬件支持

### 多模态 / 视觉
- **RFC #38175**：为 ViT 编码器（Qwen3-VL、GLM-V、Kimi K2.5）提供完整 CUDA 图支持的跟踪 Issue — 目标是显著提升多模态推理吞吐量（[#38175](https://github.com/vllm-project/vllm/issues/38175)）

### 硬件与后端
- **PR #72700**：通过 `vmm_ipc` 支持 XPU（Intel GPU）权重缓存后端，将 Fast Start 权重缓存从 CUDA/ROCm 扩展至 Intel 平台（[#72700](https://github.com/vllm-project/vllm/pull/72700)）
- **RFC #21182**：Vulkan 支持正在积极讨论中 — 若实现，将支持消费级硬件（非 CUDA）的部署场景（[#21182](https://github.com/vllm-project/vllm/issues/21182)）

### 量化
- **PR #77588**：ROCm MXFP4 token embedding 与 LM head 加载，支持 Quark 导出格式（[#77588](https://github.com/vllm-project/vllm/pull/77588)）
- **Bug #51884**（已关闭）：sm120（RTX 5090）上的 FP8 block-scaled weights 现已正常工作 — DeepGEMM "Unknown SF transformation" 问题已修复

---

## 4. 性能与优化

### KV 缓存与卸载
| 主题 | Issue/PR | 详情 |
|------|----------|------|
| 零开销卸载 | #77160 | 目标：空闲状态的 `OffloadingConnector` 应无任何可测量的性能影响 |
| 统一存储准入 | #76227 | 改善 agentic/多轮工作负载；在 Mooncake 追踪场景下以 4 倍 CPU 层验证 |
| 前向传播前提交加载 | #72410 | `transfer_async` 围栏提前复制操作；在无同步加载的步骤中降低延迟 |
| 请求级 KV 提升 | #66782 | 在查询时决定提升策略并持续 pin 直到加载完成 — 避免陈旧预算问题 |

### 调度器与吞吐
- **PR #72049**：Ngram GPU Triton scan 优化，含 right-to-left 早退出与投机解码动态网格（[#72049](https://github.com/vllm-project/vllm/pull/72049)）
- **PR #75980**：DeepSeek-V4.1 单核内核在 MI300X（gfx942）上的优化 — 1–3 并发请求场景下解码速度提升（[#75980](https://github.com/vllm-project/vllm/pull/75980)）
- **PR #77580**：ROCm DP8×EP8 MoE 融合 — 在 MI355X 上将 AITER MXFP8 MoE 作为单次融合 EP launch 运行（每 rank）（[#77580](https://github.com/vllm-project/vllm/pull/77580)）

### 内核正确性
- **PR #52243**：`fused_add_rms_norm` 与原生舍入行为对齐 — 向量化路径和通用路径现已统一 FP32 累加行为（[#52243](https://github.com/vllm-project/vllm/pull/52243)）
- **PR #78157**：ROCm attention scale 修复，适用于 `VLLM_ROCM_SHUFFLE_KV_CACHE_LAYOUT=1` 下的 shuffled-layout 解码（[#78157](https://github.com/vllm-project/vllm/pull/78157)）

---

## 5. 稳定性与回归问题

### 高严重级别

| Bug | Issue | 描述 | 修复 PR |
|-----|-------|------|---------|
| Mamba-2 Triton 崩溃 | #37431 | SM121（DGX Spark）上 `cudaErrorIllegalInstruction`，不设 `CUDA_LAUNCH_BLOCKING=1` 则必现 | — |
| MoE + LoRA 启动崩溃 | #78126 → #78129 | 预热阶段 `AssertionError: Unsupported lhs dtype fp8e4nv` | #78129 |
| LoRA dtype 不匹配 | #78130 → #78154 | 显式指定 `--lora-dtype` 时引擎触发 bare `AssertionError` 崩溃 | #78154 |

### 中等严重级别

| Bug | Issue | 描述 |
|-----|-------|------|
| DeepSeek tool-call 参数截断 | #78051 | 含 tool-call 标记的字符串参数在 Python 前端被截断 |
| GDN draft 状态回滚 | #77096 | 部分接受后 draft 模型状态未回滚 |
| P/D 解耦 segfault | #49238 | Prefill pod 重启后 NIXL `loadRemoteMD` 解码时发生 segfault |
| 调度器死锁 | #53130 | 调度器停止准入请求；延迟积压队列持续增长 |
| HiSparse + KV 卸载 | #73859 | HiSparse 与 OffloadingConnector 组合时前缀缓存失效（正在跟踪，修复进行中） |

### 已合并的 Bugfix（12月27日）
- **#75588**：`/v1/messages` 上已中止的生成现在正确返回 `api_error`（[#75588](https://github.com/vllm-project/vllm/pull/75588)）
- **#75362**：关闭截止时间到达的请求返回可重试错误（[#75362](https://github.com/vllm-project/vllm/pull/75362)）
- **#70498**：Claude Code 计费头共享 text block 时保留系统提示词（[#70498](https://github.com/vllm-project/vllm/pull/70498)）
- **#72273**：计费头在渲染器读取前已正确剥离（[#72273](https://github.com/vllm-project/vllm/pull/72273)）
- **#78138**：LoRA resolver 现在忽略 repo 列表中的空格（[#78138](https://github.com/vllm-project/vllm/pull/78138)）
- **#78156**：KV 缓存预热在 null-block 模式下不再受物理容量上限限制（[#78156](https://github.com/vllm-project/vllm/pull/78156)）

---

## 6. 对应用开发者的意义

### 立即行动项
1. **如果你在使用 Triton 运行 LoRA + FP8 MoE 模型**：请在 PR #78129 合并后升级 — 当前版本在预热阶段会崩溃。
2. **如果你使用 Anthropic `/v1/messages` 接口**：PR #75588 确保中止的请求现在返回正确错误，而非静默失败。
3. **如果你运行 P/D 解耦部署**：请关注 pod 重启时的解码 segfault（#49238）— 修复前可能需要临时规避方案。

### 战略性观察
- **Rust 前端（#44280）**正在推进中；有低延迟服务需求的团队应跟踪 parity 里程碑。
- **KV 卸载**正趋于生产就绪，包括零开销目标（#77160）和统一准入机制（#76227）— 对长上下文和 agentic 工作负载具有重要意义。
- **Vulkan 支持（#21182）**正在讨论中；若实现，将极大地拓展 CUDA/ROCm 以外的部署选项。
- **批处理不变性（#27433）**目标是为服务提供确定性保证 — 对可复现评估和特定生产需求至关重要。

### 监控建议
- **可观测性**：PR #78161 为 traces 新增了 queue/prefill/decode 子 span — 合并后升级，以在 SkyWalking 等工具中获得更精细的请求级诊断能力。

---

*日报结束。数据来源：2026-12-27 的 github.com/vllm-project/vllm。*

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to:

1. Translate the content naturally into Chinese technical register
2. Keep all Markdown structure intact
3. Keep all URLs, issue numbers, code identifiers, etc. as-is
4. Preserve formatting like bold, tables, lists
5. Output only the translation, no preamble or explanation
6. Use natural technical Chinese suitable for a Chinese developer newsletter

Let me translate section by section carefully.

Key terms to translate consistently:
- "hot roadmap items" - 热门路线图议题
- "speculative decoding" - 投机解码
- "kernel" - 内核/算子 (depending on context)
- "branch" - 分支
- "Lora" - LoRA (keep as-is)
- "MLA" - MLA (keep as-is)
- "MoE" - MoE (keep as-is)
- "FlashInfer" - FlashInfer (keep as-is)
- "KV cache" - KV 缓存
- "draft tree" - 草稿树
- "rejection sampling" - 拒绝采样
- "OOB" - 越界 (or keep OOB)
- "backend" - 后端
- "pipeline" - 流水线
- "workload" - 负载/工作负载
- "deployment" - 部署
- "benchmark" - 基准测试
- "throughput" - 吞吐量
- "arithmetic intensity" - 算术强度
- "memory pool" - 内存池
- "opt-in" - 可选启用/可配置
- "gated by" - 由...控制/通过...门控
- "stacked on" - 依赖/堆叠于
- "target" - 目标
- "fix" - 修复
- "bug" - 缺陷/问题


- "breaking change" - 破坏性变更
- "landed/merged" - 已合并
- "open PR" - 进行中的 PR

Now I'll translate the full document section by section.
</think>


# SGLang 技术简报 — 2026-12-27

## 1. 今日要闻

过去 24 小时内社区集中完成了大量算子层面的稳定性修复：3 个 CPU 索引缺陷（未校验 `dim`、`out_cache_loc` 越界、`bmm_cpu` 形状）以及一个 `get_cutlass_w4a8_moe_mm_data` 类型混淆/越界写入问题均已合入修复。同时，投机解码持续获得深度投入——EAGLE 草稿树的拒绝采样（#59809）以及采样树上的树块验证（#59810）均以开放 PR 状态推进，标志着随机强化学习和 agent 类工作负载将是 2027 年的首要优化方向。

---

## 2. 发布与破坏性变更

**过去 24 小时内无新版本发布。** 项目仍基于当前 `main` 分支的快照。使用固定版本号的团队应持续关注 `sglang` PyPI / Docker 镜像标签，等待即将发布的新稳定版本。

---

## 3. 新模型与硬件支持

| 领域 | 项目 | 详情 | 链接 |
|------|------|---------|------|
| **NPU** | Ascend DSpark 解码图内存池共享 | 降低目标模型和草稿模型共用内存池时的开销（8×A2 NPU）；基于 #55901 叠加 | [#59147](https://github.com/sgl-project/sglang/pull/59147) |
| **AMD** | gfx950 MoE 调优表（512 token MXFP4/MXFP8） | 更新了行块尺寸从 32→64，与 Inkling-2-Small TP8 调优表对齐 | [#58965](https://github.com/sgl-project/sglang/pull/58965) |
| **AMD** | gfx950 1024 行融合 MoE 调优（block_m=64） | 单卡回放性能中性；待完成端到端验证 | [#60162](https://github.com/sgl-project/sglang/pull/60162) |
| **AMD** | BF16 专家并行合并（可选启用） | 在 gfx950 小 batch 专家合并中消除不必要的 FP32 转换 | [#58964](https://github.com/sgl-project/sglang/pull/58964) |
| **AMD** | DSpark 分片 vocab 上的块验证 | HIP 路径下避免在树块验证时进行全 logits 收集；通过 `SGLANG_INKLING2_DSPARK_SHARDED_VERIFY` 控制 | [#61673](https://github.com/sgl-project/sglang/pull/61673) |
| **Apple Silicon** | 通过 Torch 原生 SRT 路径导出 MLX 全量模型 | 活跃 RFC/路线图（#32321），实现 PR #36164 推进中；目标 M 系列 MPS 路径 | [#32321](https://github.com/sgl-project/sglang/issues/32321) |
| **T-Head 平头哥** | 一等公民 SAIL 支持（ZHENWU 810/810E/M890P） | 早期路线图（#37519）；尚无实现 PR | [#37519](https://github.com/sgl-project/sglang/issues/37519) |
| **Cambricon 寒武纪 MLU** | MLU 后端支持路线图 | 活跃 RFC（#45615） | [#45615](https://github.com/sgl-project/sglang/issues/45615) |
| **Intel XPU** | XPU 周度使能整合 | 跨 oneAPI 后端的广泛对齐工作 | [#60285](https://github.com/sgl-project/sglang/pull/60285) |

---

## 4. 性能与优化

### 已合并

| 类别 | 变更 | 影响 | 链接 |
|----------|--------|--------|------|
| **Diffusion** | Vidu-S3 条件 KV 缓存、零拷贝 StepKV BCG、跨块 norm+量化 | 针对 `ViduS3DenseBackbone` 和 `ViduS3DenseRefiner` 的 Triton + PyTorch 优化 | [#61861](https://github.com/sgl-project/sglang/pull/61861) |
| **多模态 OCR** | 每层注意力压缩 5 个 GEMM；裁剪 DASH 元数据；图优化视觉编码器 | Unlimited-OCR-2 注意力投影层算术强度提升约 5 倍 | [#61097](https://github.com/sgl-project/sglang/pull/61097) |
| **KV 缓存** | 在 `KVStorage` 上注册 rank 级 KV 池；迁移消费者 | 更清晰的内存池生命周期管理；支持 disaggregated 场景下按 rank 复用 KV | [#61990](https://github.com/sgl-project/sglang/pull/61990) |
| **FlashInfer** | Glimmer DFlash 设备端计划重建以应对图重放 | 消除计划/索引重建时的 host 往返；通过 `SGLANG_OPT_DFLASH_FA2_DEVICE_PLAN=1` 可选启用 | [#60718](https://github.com/sgl-project/sglang/pull/60718) |
| **CPU** | TP head padding 与权重量化块对齐 | 修复了非互素 `head_dim`/`block_n` 下块量化 checkpoint 的 padding 计算错误（之前会过度 padding） | [#61995](https://github.com/sgl-project/sglang/pull/61995) |

### 进行中（开放 PR）

| 类别 | 变更 | 目标 | 链接 |
|----------|--------|--------|------|
| **投机解码** | EAGLE 采样树的拒绝采样（topk > 1） | 强化学习 rollout、开放域服务 | [#59809](https://github.com/sgl-project/sglang/pull/59809) |
| **投机解码** | 采样 EAGLE 树上的树 HSD 块验证 | 同上工作负载；依赖 #59809 | [#59810](https://github.com/sgl-project/sglang/pull/59810) |
| **Rust Server** | 每个 DP rank 的 gRPC health/liveness 探针 | Kubernetes 友好部署 | [#45249](https://github.com/sgl-project/sglang/pull/45249) |

### 路线图（长期项目）

- **dLLM Serving**（#39499，37 条评论）：#14199 推进中的块扩散工作持续推进；修复崩溃/错误结果优先于新功能。
- **Weight Cache Daemon**（#33522，35 条评论）：第一阶段已发布（#27139）；后量化权重通过 CUDA IPC 提供，将 Qwen3-235B FP8 的加载时间从约 306–327 秒降至 1 秒以内。
- **自适应投机解码**（#23705，20 条评论）：解决混合/agent 类工作负载中不稳定的接受率问题——在深度投机（冗余计算）和浅层投机（吞吐量浪费）之间动态切换。
- **仅 Prefill 评分 API**（#15344，5 条评论）：Mixed ChunkPrefill 优化路线图，聚焦 prefill 密集型流水线中的 GPU 利用率。

---

## 5. 稳定性与回归

**严重（SIGKILL / 首次非贪婪请求即崩溃）：**
- **#43412** — 使用 pip 安装包时，投机解码在首次非贪婪请求时服务器崩溃，原因是 FlashInfer verify-sampling JIT 与打包的 CCCL 和系统 CUDA 13 不兼容。**状态：已关闭**（未明确关联修复 PR；可能通过依赖版本锁定解决）。

**安全 / 内存安全（均已关闭）：**
| 问题 | 严重性 | 缺陷描述 | 链接 |
|-------|----------|-----|------|
| #60224 | **高** | `get_cutlass_w4a8_moe_mm_data`：无校验 → 盲目 int32 转换 + 3×num_experts 越界写入调用方缓冲区 | [#60224](https://github.com/sgl-project/sglang/issues/60224) |
| #57735 | **高** | `grammar/bitmask_ops`：忽略行步长（静默内存损坏）、有符号 int32 溢出、未防护的越界索引、float64 num_warps=64 启动崩溃 | [#57735](https://github.com/sgl-project/sglang/issues/57735) |
| #61255 | **中** | `fused_k_indexer_norm_rope_store`：`out_cache_loc` 越界写入，向缓存区后超出整页 | [#61255](https://github.com/sgl-project/sglang/issues/61255) |
| #60743 | **中** | CPU `shm_allgather`：未校验索引维度（CWE-787） | [#60743](https://github.com/sgl-project/sglang/issues/60743) |
| #60683 | **中** | CPU `bmm_cpu`：缺少第三维校验 | [#60683](https://github.com/sgl-project/sglang/issues/60683) |
| #53455 | **中** | `decode_reasoning_state`：对客户端提供的 `encrypted_content` 的 `zlib.decompress` 无上限（可能无限解压） | [#53455](https://github.com/sgl-project/sglang/pull/53455)（修复 PR） |
| #61996 | **中** | 流式自定义工具输入：畸形 `\uXXXX` 转义序列绕过校验，引发未捕获异常 | [#61996](https://github.com/sgl-project/sglang/pull/61996)（修复 PR） |

**正确性（ML/KV 路径）：**
- **#35291**（已关闭）：MLA + fp8 KV 在 `fa3`/`flashinfer_mla` 上每层对整个 per-layer KV 池做全量反量化，在 DeepSeek-R1/8×H200 上单步解码消耗 43.7% 时间。可能通过算子重写已解决。
- **#61715**（开放中）：吸收式 MLA KV-B LoRA 中间结果忽略 `SGLANG_OPT_LORA_OVERLAP_MAIN_ALLOC` —— LoRA 用户请留意此问题。

**CI / 基础设施：**
- **#17050**（开放中）：截至 2026-12-27 01:00 UTC，`main` 分支上有 1 个失败 + 19 个不稳定测试；近期已修复 948 个。持续追踪中。
- **#61991**（已关闭）：#61144 与 #59215 之间的合并冲突导致 `test_paired_shm_cache.py` 线往返测试失效——已解决。

---

## 6. 对应用开发者的影响

| 要点 | 说明 |
|----------|--------|
| **使用投机解码时请核查 FlashInfer 版本** | #43412 表明打包 CCCL 与系统 CUDA 不匹配会在采样（T > 0）请求时导致服务器崩溃。在生产环境启用投机解码前，请锁定 pip 环境或确保 CUDA toolkit 版本对齐。 |
| **LoRA + MLA + 吸收式 KV：检查 overlap 标志** | #61715 仍在开放中——如果你在吸收式 MLA 模型上依赖 `SGLANG_OPT_LORA_OVERLAP_MAIN_ALLOC`，实际行为可能与预期不符。请监控中间结果分配情况。 |
| **工具输入中的 Unicode 转义需要合法** | #61996 加强了对流式自定义工具 `input` 字符串的校验。如果你的 agent 流水线通过原始字符串格式化构造工具调用，请确保 `\uXXXX` 格式合法；畸形转义序列现在将返回客户端错误而非服务器端未捕获异常。 |
| **Engine 关闭现已正确释放资源** | #52715（开放中）解决了 `Engine.shutdown()` 向调度器发送 SIGKILL 的问题。此 PR 合入后，离线/Engine 用户将获得正确的清理流程——建议在当前工作流中测试。 |
| **gRPC 健康探针将感知每个 DP rank** | #45249 在每个 DP rank 上添加了 `grpc.health.v1`。如果你目前的多 rank 部署在 kubelet 探针后仅有一个 rank 被健康检查；此 PR 合入后，所有 rank 均将被覆盖。 |
| **AMD gfx950 用户：下个版本 MoE 性能有望提升** | #58965 和 #58964 的调优工作针对 Inkling-2 MoE 形状；PR 合入后可通新增的可选标志启用 BF16 专家并行合并。 |
| **Diffusion / Vidu-S3：零拷贝 KV 路径即将合入** | #61861 为 Vidu-S3 引入了跨块 norm+量化及零拷贝 StepKV。Diffusion 流水线开发者请关注合入时间，以便对生成任务进行吞吐量基准测试。 |

---

*本简报基于 sgl-project/sglang 仓库 2026-12-27 的公开 GitHub 活动生成。所有关联的 issue 和 PR 均可公开访问。*

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

<think>The user wants me to translate the entire English technical report into Simplified Chinese. I need to:

1. Translate all the text content to Simplified Chinese
2. Keep all Markdown structure intact (headings, tables, lists, etc.)
3. Keep all technical terms, URLs, issue numbers, code references, etc. in their original form
4. Use natural technical Chinese register
5. Output ONLY the translation, no preamble or explanation

Let me translate section by section:

**Title:** llama.cpp 动态 — 2026-12-27

**Today's Highlights:** 今天要点

**First paragraph:** Some active multi-backend work... → llama.cpp 项目本周多后端工作活跃：SYCL 新增 Intel Xe2 DPAS 内核并扩展了平台支持（Panther Lake / Wildcat Lake），Vulkan 通过子组归约和标量 MUL_MAT_ID shader 进行优化，CUDA/HIP 持续改进 softmax 和 MoE 列跳过逻辑。在模型方面，K-EXAONE 的 MTP（多 Token 预测）支持已落地，新增 Olmicro 混合 Gated DeltaNet + NoPE 架构支持。

**Releases & Breaking Changes:** 发布与变更

**gguf-py note:** This needs to be natural - gguf-py 的模型卡元数据容错能力提升

Let me go through each section carefully, translating to natural Simplified Chinese technical register.

Note: I need to be careful with technical terms:
- "backend" → 后端
- "kernel" → 内核/核函数 (context-dependent)
- "commit" → 提交
- "PR" → PR (keep as-is or use PR)
- "issue" → Issue/问题
- "merge" → 合并
- "branch" → 分支
- "hotfix" → 热修复


- "softmax" → softmax (keep as-is, common in Chinese)
- "MMA" → MMA
- "MoE" → MoE
- "MTP" → MTP
- "flash attention" → Flash Attention
- "GQA" → GQA
- "KV cache" → KV 缓存
- "drafter" → draft 模型/草稿模型
- "speculative decoding" → 投机解码

I'll continue translating with precision and maintain technical consistency across different sections of the document. I'll continue the rewrite, focusing on the new section while maintaining the style and context:

Vulkan 在 AMD 平台上正在增强 MoE 效率。针对小型专家模型，其提示处理性能提升了 17%，新增的标量 MUL_MAT_ID 路径对于 Qwen4 类 MoE 部署在 AMD APU 和 dGPU 上具有直接的实际意义。

5. 路由器中的内存测量存在低估问题。`--models-memory-margin` 功能未计入草稿模型内存，可能在投机解码激活时导致内存溢出（OOM），尽管相关 Issue #31351 已标记为过时，但问题仍未解决。

6. Granite 模型推理成本降低。Granite 模型中残差缩放为 1.0f 时现已跳过，减少了每层冗余的乘加运算。

规则：
- 仅输出翻译内容。不添加任何前言、解释，不在输出外层使用 markdown 代码块包裹。
- 严格保留 Markdown 结构：标题、表格（包括列对齐行）、列表、引用、粗体/斜体、分隔线、emoji。
- URL、链接目标、代码片段、代码块、数字和日期保持原样。
- 项目名、仓库路径、用户名、版本标签、文件路径和 API/配置标识符保持原样，不翻译。
- 像 #12345 这样的 Issue/PR 引用及其链接文本保持原样。
- 使用自然的技术中文，符合中文开发者通讯的语域——不是逐字直译。

I'm focusing on precise translation guidelines that maintain technical accuracy while preserving the original document's structure and nuance. The key is creating a translation that feels native to Chinese technical communication without literal word-for-word rendering.
</think>


# llama.cpp 动态 — 2026-12-27

## 今天要点

llama.cpp 项目本周多后端工作活跃：SYCL 新增 Intel Xe2 DPAS 内核并扩展了平台支持（Panther Lake / Wildcat Lake），Vulkan 通过子组归约和标量 MUL_MAT_ID shader 进行优化，CUDA/HIP 持续改进 softmax 和 MoE 列跳过逻辑。在模型方面，K-EXAONE 的 MTP（多 Token 预测）支持已落地，新增 Olmicro 混合 Gated DeltaNet + NoPE 架构支持。

---

## 发布与变更

| 提交 | 描述 | 链接 |
|------|------|------|
| b13725 | 修复 `--moe-cache-fit` 过早放弃的问题 — 增加重试次数并每次尝试后延长缩减时间 | [PR #35961](https://github.com/ggml-org/llama.cpp/pull/35961) |
| b13724 | SYCL DPAS 内核：Xe2 平台 head size 128 的 F16 KV 解码 | [PR #35447](https://github.com/ggml-org/llama.cpp/pull/35447) |
| b13721 | SYCL XMX ESIMD 内核扩展至 Panther Lake 和 Wildcat Lake | [PR #35073](https://github.com/ggml-org/llama.cpp/pull/35073) |
| b13718 | SYCL `GGML_OP_FLASH_ATTN_EXT` 支持 `kv_rows` 参数 | [PR #33487](https://github.com/ggml-org/llama.cpp/pull/33487) |

**gguf-py**：格式错误的模型卡元数据不再中断转换流程 — 加载器现在会记录并跳过无法读取/解析的 YAML frontmatter，与现有的 `load_generation_config` 柔性失败行为保持一致。([PR #36001](https://github.com/ggml-org/llama.cpp/pull/36001))

---

## 新模型与硬件支持

| 模型 / 架构 | 后端 | 说明 |
|-------------|------|------|
| **Olmicro** (`OlmicroForCausalLM`) — allenai/olmicro-{275m,450m,810m,1.4b,2.7b} | 全平台 | 混合 Gated DeltaNet + NoPE 注意力（4:1 比例）；每层四个 norm，不绑定输出权重；GGUF 保留 AllenAI 的布局 | [PR #36004](https://github.com/ggml-org/llama.cpp/pull/36004) |
| **K-EXAONE** | 全平台 | MTP 层现已可用，支持 `--spec-type draft-mtp`；张量已在 GGUF 中存在，无需重新转换 | [PR #36005](https://github.com/ggml-org/llama.cpp/pull/36005) |
| **EXAONE 4.0 / EXAONE Deep** | Jinja 自动解析器 | 现在可检测推理标记（`<thought>`），正确提取 `reasoning_content` | [PR #35104](https://github.com/ggml-org/llama.cpp/pull/35104) |
| **Intel Panther Lake & Wildcat Lake** | SYCL | 启用 XMX ESIMD 内核 | [PR #35073](https://github.com/ggml-org/llama.cpp/pull/35073) |
| **AMD RDNA 4**（AI PRO R9700） | CUDA/HIP | 通过 `__expf` 和跳过全 K/V 块的逐元素边界检查实现更快的 softmax | [PR #35996](https://github.com/ggml-org/llama.cpp/pull/35996) |
| **Qualcomm Hexagon** | HVX | 新增 `PAD_REFLECT_1D` 和 `CONV_TRANSPOSE_1D` 算子 — 使 Kokoro-82M TTS 图可完全在 DSP 上运行 | [PR #36003](https://github.com/ggml-org/llama.cpp/pull/36003) |

---

## 性能与优化

### CUDA / HIP

- **MMA attention 中更快的 softmax**：在全 K/V 块上跳过逐元素边界检查；使用 `__expf` 替代 `exp`。在 AMD AI PRO R9700（RDNA 4）上以 Qwen4-35B-A3B mmproj（1120×1600 随机噪声输入）为基准测试。([PR #35996](https://github.com/ggml-org/llama.cpp/pull/35996))
- **MoE 列跳过**：MoE 层中并非所有 J 列都需要 — 循环现已提前退出，减少冗余计算。([PR #35995](https://github.com/ggml-org/llama.cpp/pull/35995))
- **MUL_MAT 跨 dim 3 广播的步长批 GEMM**：当批指针在大型批次时未 16 字节对齐（对比 vLLM 分析 Qwen4-35B-A3B 多用户 prefill 时发现）会严重降速，现已修复。([PR #35989](https://github.com/ggml-org/llama.cpp/pull/35989))

### SYCL / Intel

- **Xe2 平台 F16 KV 解码的 DPAS 内核**：跨多达 16 个 query head 共享 key/value 加载（相比之前的 tile 内核的 8 个），针对单 Token 解码场景。([PR #35447](https://github.com/ggml-org/llama.cpp/pull/35447))
- **`TIMESTEP_EMBEDDING` 填充修复**：启动范围现正覆盖 `(dim + 1) / 2` 个 lane（针对奇数 dim），消除了当 `dim / 2` 为 256 的倍数时的静默零填充失败。([PR #35998](https://github.com/ggml-org/llama.cpp/pull/35998))

### Vulkan

- **GATED_DELTA_NET 中的子组归约**：将两个顺序求和归约合并为每个 Token 一次子组归约，提升状态更新效率。([提交 b13723](https://github.com/ggml-org/llama.cpp/commit/b13723))
- **标量 MUL_MAT_ID shader 优化**：专家块中的空列现被跳过 — 对拥有大量小型专家的模型（如 Qwen4 有 256 个专家，每个 Token 路由到 8 个）尤为重要。([PR #35994](https://github.com/ggml-org/llama.cpp/pull/35994))
- **小型专家模型的更快的 prompt 处理**：在类 AMD Strix Halo 芯片上，专家数量多的模型吞吐量提升高达 **17%**。([PR #35907](https://github.com/ggml-org/llama.cpp/pull/35907))
- **MoE 缓存查找/填充/预留算子**：从主机端拷贝迁移到三个内部 Vulkan 算子，减少 MoE 层的图碎片化。([PR #34984](https://github.com/ggml-org/llama.cpp/pull/34984))
- **通过 TOP_K 路径实现 ARGMAX**：将 `argmax` 路由至 `top_k` shader（对大行远更高效）；使 DSpark drafter 和 min-p 采样受益。([PR #35992](https://github.com/ggml-org/llama.cpp/pull/35992))

### Metal

- **q6_K 和 q8_0（rt == 2）的 half4x4 反量化**：使用 `simdgroup_half8x8` A fragment 累加至 `simdgroup_float8x8`，减少 9–16 个 `src1` 行情况下的寄存器压力。([PR #35953](https://github.com/ggml-org/llama.cpp/pull/35953))

### OpenCL

- **Conv3D_GMEM 缓冲区创建**：现已通过 `backend_ctx->create_buffer_with_properties` 路由，移除对 OpenCL 3.0 `clCreateBufferWithProperties` 的直接引用。([PR #35899](https://github.com/ggml-org/llama.cpp/pull/35899))
- **`GGML_OPENCL_USE_ADRENO_KERNELS=OFF` 构建修复**：解决自 #35464 以来缺失的内核声明导致构建失败的问题。([PR #36000](https://github.com/ggml-org/llama.cpp/pull/36000))

---

## 稳定性与回归

| 严重性 | 问题 | 后端 | 状态 |
|--------|------|------|------|
| 🔴 **高** | **量化 KV、GQA、多序列场景下 Flash Attention 解码**：RFC 提出 CPU 后端 flash attention 解码路径的重大改进方案。10 条评论。 | CPU | [Issue #34862](https://github.com/ggml-org/llama.cpp/issues/34862) |
| 🔴 **高** | **Draft-MTP 在 0 Token 生成时崩溃**：请求生成 0 个 Token 后，MTP draft 图中 `kpool` 输入缓冲区超出 token-id 输入边界。在 NVIDIA GB10（DGX Spark）上复现。 | CUDA | [Issue #35474](https://github.com/ggml-org/llama.cpp/issues/35474) |
| 🔴 **高** | **GLM-5.4 + draft-dflash2 abort**：使用 `--spec-type draft-dflash2` 的首次请求报"layer input tensor is null"。 | CUDA | [Issue #35931](https://github.com/ggml-org/llama.cpp/issues/35931) |
| 🟡 **中** | **Metal FA vec 解码在 M4 长上下文时慢 2.3 倍**：head size 256 的回归问题，自 #29075 引入。6 条评论。 | Metal | [Issue #33546](https://github.com/ggml-org/llama.cpp/issues/33546) |
| 🟡 **中** | **CPU 线程池的伪共享 + split-KV FA 解码**：已识别出 6 处需要缓存行填充修复的位置。 | CPU | [Issue #35870](https://github.com/ggml-org/llama.cpp/issues/35870) |
| 🟡 **中** | **SYCL 在 Qwen3.5/3.6 上吞吐量回归约 18%**：`07ba74b` 和 `b9fcf77` 之间 Arrow Lake iGPU 的回归。 | SYCL | [Issue #33632](https://github.com/ggml-org/llama.cpp/issues/33632) |
| 🟡 **中** | **Muse Glimmer 1.5 + draft-dflash2 CUDA 非法内存访问**：RTX 4060 Ti 上高接受率投机解码爆发后中途崩溃。 | CUDA | [Issue #35476](https://github.com/ggml-org/llama.cpp/issues/35476) |
| 🟡 **中** | **并行 slot 解码停滞**：使用 `-np 2` 时，一个 slot 的解码吞吐量崩溃至 <1 t/s，而另一个 slot 正在 prefill 长 prompt。 | llama-server | [Issue #34922](https://github.com/ggml-org/llama.cpp/issues/34922) |
| 🟢 **低** | **SYCL MoE 缓存直接 I/O 以 EFAULT 失败**：回退至 mmap；存在 workaround。 | SYCL | [Issue #35829](https://github.com/ggml-org/llama.cpp/issues/35829) |
| 🟢 **低** | **Vulkan Mali coopmat prefill 性能劣化**：在 Mali-G925 上 `VK_KHR_cooperative_matrix` 使 prefill 慢约 2.4 倍；`GGML_VULKAN_DISABLE_COOPMAT=1` 可恢复 2.36 倍性能。 | Vulkan | [Issue #30006](https://github.com/ggml-org/llama.cpp/issues/30006)（*已标记为过时*） |

**今日合并的 bug 修复**：CUDA pool2d warp 内核越界读取修复 ([PR #35336](https://github.com/ggml-org/llama.cpp/pull/35336))，OpenCL Conv3D_GMEM 缓冲区属性调用修复 ([PR #35899](https://github.com/ggml-org/llama.cpp/pull/35899))。

---

## 对应用开发者的意义

1. **多 slot 推理在混合负载场景下尚不稳定**：当一个 slot prefill 与另一 slot 的 decode 竞争时，使用 `--np 2` 或更高并行度会出现解码停滞问题（[Issue #34922](https://github.com/ggml-org/llama.cpp/issues/34922)）。在使用异构请求长度的生产部署中应密切关注吞吐量。建议将长 prompt slot 隔离处理。

2. **新架构上的投机解码尚不稳定**：DFlash2 和 MTP drafter 在 Qwen4、GLM-5.4 和 Muse Glimmer 上出现崩溃 — 这些都是目前能力最强的模型系列。依赖 drafter 降低延迟的应用应暂定使用经过验证的稳定模型/drafter 组合，直至缓冲区越界修复版本发布。

3. **Intel Xe2 上的 SYCL 日趋成熟**：Xe2 平台 F16 KV 解码的 DPAS 内核以及 Panther/Wildcat Lake 上的 XMX ESIMD 支持，标志着 Intel 最新集成和独立 GPU 单 Token 解码性能的实质性提升。面向 Intel AI PC 或数据中心 Xe2 硅的团队应重新基准测试。

4. **AMD 平台 Vulkan MoE 效率持续提升**：小型专家模型 17% 的 prompt 处理增益和新的标量 MUL_MAT_ID 路径，对 AMD APU 和 dGPU 上的 Qwen4 类 MoE 部署有直接的实际意义。

5. **路由器内存测量低估问题**：`--models-memory-margin` 功能未计入 draft 模型内存，在投机解码激活时可能导致 OOM（[Issue #31351](https://github.com/ggml-org/llama.cpp/issues/31351)，已标记过时但未修复）。

6. **Granite 模型推理成本下降**：Granite 模型中残差缩放为 1.0f 的情况现已跳过，减少了每层的冗余乘加运算。

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

<think>The user wants me to translate the English technical digest into Simplified Chinese. Let me go through the content carefully and translate it while following the rules:

1. Output ONLY the translation - no preamble, no explanation, no markdown fences
2. Preserve Markdown structure exactly - headings, tables, lists, blockquotes, formatting
3. Keep URLs, numbers, dates, code, identifiers as-is
4. Keep issue/PR references as-is
5. Use natural technical Chinese register

Let me translate section by section:

# Ollama Digest — 2026-12-27

"摘要" could work, but "技术日报" or just keeping "Digest" as "快讯" might be better. Let me think about this context - this is a developer's digest/newsletter format. "快讯" works well.

## 1. Today's Highlights
"今日要点" or "今日速览"

## 2. Releases & Breaking Changes
"版本发布与重大变更"

## 3. New Model & Hardware Support
"新增模型与硬件支持"

## 4. Performance & Optimization
"性能与优化"

## 5. Stability & Regressions
"稳定性与回归问题"

## 6. What This Means for Application Developers
"这对应用开发者意味着什么"

Let me translate the content now, making sure to use natural Chinese technical register.

For the tables, I need to be careful with the structure. Let me translate each cell content while keeping the table structure.

Key terminology choices:
- "VRAM" - keep as VRAM or use "显存"
- "throughput" - 吞吐量
- "concurrent requests" - 并发请求
- "KV cache" - KV 缓存
- "prefix caching" - 前缀缓存
- "context sizing" - 上下文大小分配
- "regression" - 回归问题
- "bug" - 缺陷/问题
- "PR" - PR (pull request)
- "issue" - issue (工单)


- "model pull" - 模型拉取
- "blob" - BLOB (binary large object)
- "mmproj" - mmproj (多模态投影器文件)
- "llama-server" - llama-server
- "SSE" - SSE (Server-Sent Events)
- "HIP graphs" - HIP graphs
- "ROCm" - ROCm
- "gfx1150" - gfx1150
- "MLX" - MLX
- "prefill" - 预填充
- "checkpoint" - 检查点
- "tool calls" - 工具调用
- "structured output" - 结构化输出
- "vision requests" - 视觉请求
- "thinking models" - 思考模型
- "token accounting" - Token 计数

I'm working through the terminology conversions for technical components in this AI/ML context, mapping English technical terms to their Chinese equivalents while preserving the precision needed for a technical newsletter.
</think>


# Ollama 快讯 — 2026-12-27

## 1. 今日要点

Ollama 项目今日在内存管理和推理稳定性方面有大量后端开发工作。一项重要 PR 落地了基于可用内存自动分配上下文大小的功能（#20883），同时并发请求性能问题正在调查中，可能通过启用 KV 缓存统一来解决（#20398）。macOS 应用迎来重大改版，在设置开关后集成了 Agent 能力（#20729）。

---

## 2. 版本发布与重大变更

**过去 24 小时内无新版本发布。** 根据工单引用，项目仍停留在 0.40.26 版本。

---

## 3. 新增模型与硬件支持

| 项目 | 详情 | 参考 |
|------|---------|-----------|
| **Mistral 5 云端模型** | 功能请求：在 Ollama Cloud 上托管 Mistral 5 Nano 和 Flash；两者均为开放权重模型，且在网络安全任务上表现优异 | [#20793](https://github.com/ollama/ollama/issues/20793) |
| **Qwen4 Q4XS GGUF** | 社区请求：提供约 26 GB 的 GGUF 量化版本，以在内存受限的硬件上本地运行 | [#20910](https://github.com/ollama/ollama/issues/20910) |
| **Gemma 4 31B on ROCm gfx1150** | 单 GPU Linux ROCm 环境下禁用 HIP graphs，以缓解间歇性段错误 | [PR #20702](https://github.com/ollama/ollama/pull/20702) |
| **MLX 前缀缓存** | 软驱逐期间保留预填充检查点，以在批次边界间维持缓存有效性 | [#20640](https://github.com/ollama/ollama/pull/20640) |

---

## 4. 性能与优化

### 已合并 / 审核中

| 优化项 | 影响 | PR |
|--------------|--------|-----|
| **自适应上下文分配** | 默认情况下，模型现在会加载可在可用内存中容纳的最大上下文（至其上限），必要时卸载其他模型以腾出空间。取代了此前仅基于显存的固定 4k/32k/256k 阈值策略 | [#20883](https://github.com/ollama/ollama/pull/20883) |
| **OpenAI 并行工具结果配对** | 修复了多工具并行执行时的结果顺序问题；名称查找仅限前序调用范围 | [#20473](https://github.com/ollama/ollama/pull/20473) |
| **Agent Client Protocol (ACP) over stdio** | 使 Zed 等编辑器可通过 `ollama run -x --acp` 将 Ollama 用作编码 Agent | [#20815](https://github.com/ollama/ollama/pull/20815) |
| **MCP 服务器集成** | MCP 服务器配置一次即可跨会话复用；按需发现工具 | [#20891](https://github.com/ollama/ollama/pull/20891) |
| **重试格式错误的工具调用** | Agent 对无效工具调用最多自动重试 2 次，无需用户干预 | [#20941](https://github.com/ollama/ollama/pull/20941) |

### 调查中

| 问题 | 发现 | 参考 |
|-------|---------|-----------|
| **并发请求吞吐量** | 当并发槽位非连续时，3 个以上并行请求的解码吞吐量下降约 43%；建议修复方案是在 `OLLAMA_NUM_PARALLEL > 1` 时默认启用 `--kv-unified` | [#20398](https://github.com/ollama/ollama/issues/20398) |
| **SSE 错误传播** | llama-server 流式推理中途的失败（语法异常、GPU OOM）此前未向客户端暴露；修复方案是将错误作为 SSE 数据载荷传播 | [#19936](https://github.com/ollama/ollama/pull/19936) |

---

## 5. 稳定性与回归问题

### 高严重性

| 缺陷 | 描述 | 状态 |
|-----|-------------|--------|
| **显存报告数据不一致** | `ollama ps` 报告的显存使用量与 `rocm-smi` 不符（#17251），且当模型溢出至内存时仍显示"100% GPU"导致 SIZE 被低估（#19996、#19204） | 多条工单开放中；暂无修复 PR |
| **GLM-OCR 回归问题** | 自 0.35.1 起，glm-ocr 输出的不再是 HTML 表格而是纯文本，且循环至 16384 token 上限（#18810、#20938）；影响 Windows RTX 5060 Ti | 调查中 |
| **从 hf.co 拉取模型失败** | 拉取包含 mmproj 文件的模型时，BLOB 下载完成后报错 `http: no Location header in response` | 修复 PR [#20939](https://github.com/ollama/ollama/pull/20939) 开放中 |
| **GCC 15 编译失败** | llama-mmap.h 缺少 `#include <cstdint>` 导致 uint32_t 错误 | [#19714](https://github.com/ollama/ollama/issues/19714) 已关闭 |

### 中等严重性

| 缺陷 | 描述 | 参考 |
|-----|-------------|-----------|
| **`ollama create --combine` 忽略 `--draft-quantize`** | 命令报成功但静默丢弃了该参数 | [#20928](https://github.com/ollama/ollama/issues/20928) |
| **MLX 前缀缓存不一致** | 视觉请求从缓存前缀服务时，结构化输出与全新推理结果不同（更差） | [#20858](https://github.com/ollama/ollama/issues/20858) |
| **Gemma 4 工具调用格式问题** | 工具调用有时省略声明的工具名（如输出 `call:python3` 而非 `terminal`） | [#20898](https://github.com/ollama/ollama/issues/20898) |
| **FunctionGemma 分块边界数据损坏** | 数据以单个大块到达时，工具调用间的正文内容会被丢弃 | [#20885](https://github.com/ollama/ollama/pull/20885) |

### 低严重性 / 功能缺口

| 项目 | 描述 | 参考 |
|------|-------------|-----------|
| **`launch pi` 缺少模型提示** | CLI 不再提示下载缺失的模型 | [#20936](https://github.com/ollama/ollama/issues/20936) |
| **思考 Token 数未暴露** | API 不报告思考模型的推理 Token 用量 | [#19093](https://github.com/ollama/ollama/issues/19093) |
| **`tool_choice` 被忽略** | 强制工具选择返回纯文本；设为 "none" 仍会调用工具 | [#17921](https://github.com/ollama/ollama/issues/17921) |
| **卸载工具 schema 膨胀** | Token 估算包含未在提示中出现的延迟工具 schema | [#20786](https://github.com/ollama/ollama/pull/20786) |

---

## 6. 这对应用开发者意味着什么

### 立即行动项

1. **如果使用并行推理（`OLLAMA_NUM_PARALLEL > 1`）**：请监控吞吐量异常。3 个以上并发请求时约 43% 的解码吞吐量下降可能正在影响你的工作负载。在默认行为变更前，可考虑设置 `OLLAMA_KV_UNIFIED=1` 作为临时方案。

2. **如果从 hf.co 拉取含有多模态投影器的模型**：当前 0.40.26 版本存在回归；包含 mmproj 的模型会在下载至 100% 时失败。请关注 PR #20939 的修复进展，或使用替代下载方式。

3. **如果运行 GLM-OCR**：从 0.35.1 升级至 0.40.26 会引入回归问题。对于生产级 OCR 工作负载，0.34.0 版本行为更为可靠，直至回归问题解决。

### 为即将到来的变更做准备

| 变更 | 所需行动 |
|--------|-----------------|
| **自适应上下文加载** | 依赖可预测上下文大小的应用可能看到行为变化；请在接近内存限制的模型上进行测试 |
| **macOS 应用 Agent 模式** | 新版应用在设置后暴露了 Agent 能力；本地文件/命令访问的 UI 集成现已受开关控制 |
| **ACP/MCP 集成** | Zed 等编辑器将能够把 Ollama 用作完整的编码 Agent；请为大量工具调用场景做好准备 |
| **思考模型的 Token 计数** | 客户端应预期 `completion_tokens` 包含推理 Token；请相应调整计费/用量追踪逻辑 |

---

*数据来源：github.com/ollama/ollama，截至 2026-12-27。工单及 PR 数量反映过去 24 小时内的活动。*

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

<think>The user wants me to translate the technical report into Simplified Chinese. I need to:

1. Translate the content maintaining all formatting (headings, tables, lists, etc.)
2. Keep all technical terms, URLs, code, numbers, version tags as-is
3. Use natural technical Chinese register
4. No markdown fences, no preamble, just the translation

Let me translate section by section:

Title: "LiteLLM Digest — 2026-12-27"

Section 1: Today's Highlights
- A significant batch of regression and correctness fixes landed overnight - 一批重要的回归修复和正确性修复昨夜上线
- primarily targeting - 主要针对
- streaming, guardrail, and routing subsystems - 流式输出、安全护栏和路由子系统
- usage-based routing v2 - 基于使用量的路由 v2
- susceptible to TPM overruns and uncooperative cooldown readmission - 容易出现 TPM 超限和冷却恢复不协作的问题
- sustained throughput instability under bursty multi-request workloads - 在突发多请求工作负载下导致持续吞吐量不稳定
- OCSF audit trail feature proposal - OCSF 审计追踪功能提案
- auth failures and budget denials - 认证失败和预算拒绝

Section 2: Releases & Breaking Changes
- No new releases - 无新版本发布
- tagged versions - 标签版本
- The `stale` label - "stale" 标签
- long-running PRs - 长期未处理的 PR
- pending closure or rework - 即将关闭或重新处理
- Teams pinning to specific commits - 锁定特定 commit 的团队
- audit those areas - 审查这些领域
- responses bridge - 响应桥接层
- Gemini text signatures - Gemini 文本签名
- UI test timing - UI 测试时序


- DeepSeek V4.1 shows a token counting adjustment where hidden thinking prompts are excluded from calculations when thinking is disabled, impacting billing precision and Anthropic count endpoint compatibility. Token Kiosk is a new provider integration with OpenAI-compatible endpoint support through `TOKEN_KIOSK` enum and configuration class. Claude Opus 5.6 with Bedrock inference profile ARN fixes a regression where tool conversations were failing.

Router performance improvements include team deployment affinity so team keys correctly return to their pinned deployment after rate-limit failover, DeepSeek V4.1 token counting corrections that eliminate ~25-token overcount per request when thinking is disabled, and context window fallback handling for `/v1/messages` streams to prevent false-positive success metrics. Guardrails now run on cached streamed responses to restore compliance pipeline for cached replies. Presidio masking handles escaped line breaks to prevent SSN, phone, Visa, and IPv4 leakage.

The dashboard UI configuration discovery now sends cookies to fix authentication behind Cloudflare Access and IAP/oauth2-proxy. Critical severity issues include a 500 error on `/user/daily/activity/aggregated` for ranges 30+ days when using pgbouncer mode with `database_disable_prepared_statements: true`, and a P1 issue where `anthropic/<model>` with a third-party `api_base` receives the client's OAuth token instead of the deployment's `api_key` regardless of `forward_llm_provider_auth_headers`.

The router's `usage-based-routing-v2` has two P2 problems: concurrent in-flight requests all see the same stale token counter since TPM counts only update at request completion, and cooldown expiration re-admits deployments at full weight without a probe, allowing still-failing deployments to absorb request bursts immediately. ChatGPT provider streaming fails with a "Stream must be set to true" error for database-registered models when `STORE_MODEL_IN_DB=True` is enabled.

Orphaned `tool_result` messages from history truncation in long agentic sessions trigger 500 errors on `gemini/` and `vertex_ai/gemini-*` endpoints. OpenRouter's 404 responses (no compatible endpoint) cool down the entire deployment rather than just the affected request, causing broader impact than necessary.

The `/v1/messages` endpoint drops `tool_reference` results when routed to OpenAI-compatible chat models, leaving Claude Code's ToolSearch feature empty. There's a feature request for OCSF security event logging across Splunk HEC, Sentinel, and S3 sinks, plus unused budget rollover capabilities for API keys. Proactive routing around low subscription capacity before hitting 429 errors is another requested feature with configurable reserves.

Guardrail bypass on cached responses has been patched—pull the latest image to restore PII masking, which was a compliance gap introduced in #61726. Claude Code users on `/v1/messages` may experience unreliable tool behavior until #61828 and #61835 are patched, as deferred tool loading and OpenRouter 404s incorrectly propagate through the Responses bridge and router cooldown logic. TPM limits remain unreliable under concurrent load with `usage-based-routing-v2` since all concurrent requests see the pre-request counter value, allowing deployments to exceed limits unexpectedly and cause bill spikes. DeepSeek V4.1 billing accuracy has improved with token counting fixes that reduce overcount by ~25 tokens per request when thinking is disabled, though reconciling past discrepancies may be necessary. An Anthropic custom `api_base` token leakage risk exists at P1 priority, so avoid using custom `api_base` with the `anthropic/` prefix in production until #42172 is resolved—client OAuth tokens may be forwarded to third-party endpoints. Enterprise observability improvements are planned with OCSF event logging features.

The OCSF feature would integrate LiteLLM's audit trail with Splunk, Azure Sentinel, and S3-native SIEM tools for auth failures and policy blocks, with a PR expected early next year. The digest was generated from GitHub data in the BerriAI/litellm repository as of 2026-12-27. The Chinese translation needs to use natural technical terminology: "regression fixes" as 回归修复, "overnight" as 昨夜, "streaming" as 流式输出, "guardrail" as 安全护栏, "routing subsystems" as 路由子系统, "usage-based routing v2" as 基于使用量的路由 v2, "TPM overruns" as TPM 超限, "cooldown readmission" as 冷却恢复, "sustained throughput instability" as 持续吞吐量不稳定, "bursty multi-request workloads" as 突发多请求工作负载, "OCSF audit trail" as OCSF 审计追踪, "auth failures" as 认证失败, and "budget denials" as 预算拒绝.
</think>


# LiteLLM 每日简报 — 2026-12-27

## 1. 今日要闻

昨夜有一批重要的回归修复和正确性修正上线，主要针对流式输出、安全护栏和路由子系统。路由器的基于使用量路由 v2 被两条独立 issue 标记为存在 TPM 超限和冷却恢复不协作的问题——两者叠加可能在突发多请求工作负载下导致持续的吞吐量不稳定。企业用户请注意，一条新的功能提案建议为认证失败和预算拒绝事件增加 OCSF 审计追踪能力。

---

## 2. 版本发布与破坏性变更

| 项目 | 描述 | 链接 |
|------|------|------|
| **无新版本** | 过去 24 小时内无新标签版本发布 | — |

> **注意：** 有三条从 2026-09-27 起长期未处理的 PR（#43427、#43435、#43437）已被标记为 `stale`，即将关闭或要求重新提交。使用固定 commit 的团队应审查这些领域（响应桥接层、Gemini 文本签名、UI 测试时序）。

---

## 3. 新模型与硬件支持

| 提供方 / 模型 | 类型 | 说明 | PR / Issue |
|---------------|------|------|------------|
| **Token Kiosk**（`agent-router.gaib.ai/v1`） | 新集成提供方 | 新增 OpenAI 兼容端点；创建 `TOKEN_KIOSK` 枚举和配置类 | [#58047](https://github.com/BerriAI/litellm/pull/58047) |
| **Claude Opus 5.6 + Bedrock 推理配置 ARN** | Bug 修复（回归） | 工具对话此前因 400 报错而中止；现已修复 | [#61870](https://github.com/BerriAI/litellm/pull/61870) |
| **DeepSeek V4.1** | Token 计数修正 | 关闭 thinking 时，隐藏的 thinking prompt 不再计入 token 数；影响计费准确性和 Anthropic count 端点兼容性 | [#61873](https://github.com/BerriAI/litellm/pull/61873) |

---

## 4. 性能与优化

| 领域 | 变更 | 影响 | PR / Issue |
|------|------|------|------------|
| **路由器 — 团队部署亲和性** | 团队密钥在速率限制故障转移后正确返回其固定部署，避免在混合共享/团队分组中漂移 | 修复了密钥漂移和跨团队意外路由问题 | [#61871](https://github.com/BerriAI/litellm/pull/61871) |
| **Token 计数 — DeepSeek V4.1** | 设置 `thinking: off` 时，隐藏的 thinking prompt 不再计入 token 数 | 精确计费；消除每个请求约 25 个 token 的重复计数 | [#61873](https://github.com/BerriAI/litellm/pull/61873) |
| **流式输出 — 上下文窗口回退** | `/v1/messages` 流式响应上的失败回退不再被记录为成功 | 更清晰的监控；避免假阳性成功指标 | [#61868](https://github.com/BerriAI/litellm/pull/61868) |
| **安全护栏 — 缓存完成响应** | 交付后安全护栏和 Presidio PII 脱敏现在在缓存的流式响应上也会执行 | 恢复缓存回复的合规管道 | [#61874](https://github.com/BerriAI/litellm/pull/61874) |
| **Presidio 脱敏 — 转义换行符** | 内容过滤器中位于 `\n` 转义序列后的值现在也会被脱敏 | 修复了转义换行后 SSN、电话、Visa 卡号和 IPv4 地址泄露问题 | [#61872](https://github.com/BerriAI/litellm/pull/61872) |
| **控制台 — 同源 Cookie** | UI 配置发现现在会发送 Cookie，修复了 Cloudflare Access / IAP / oauth2-proxy 环境下的认证问题 | 企业 SSO 环境下的控制台现在可以正常加载 | [#59207](https://github.com/BerriAI/litellm/pull/59207) |

---

## 5. 稳定性与回归问题

| 严重级别 | Issue | 描述 | 状态 | 修复 PR |
|----------|-------|------|------|---------|
| **P0** | [#61803](https://github.com/BerriAI/litellm/issues/61803) | 当 `database_disable_prepared_statements: true`（pgbouncer 模式）时，`/user/daily/activity/aggregated` 对 ≥30 天范围返回 500；在 1.114.0 中引入 | **已关闭** | — |
| **P1** | [#42172](https://github.com/BerriAI/litellm/issues/42172) | `anthropic/<model>` 配合第三方 `api_base` 时，无论 `forward_llm_provider_auth_headers` 设置如何，都会收到客户端的 OAuth token 而非部署的 `api_key` | 开放 | — |
| **P2** | [#60826](https://github.com/BerriAI/litellm/issues/60826) | `usage-based-routing-v2` 的 TPM 计数器仅在请求完成时更新——并发进行中的请求都看到相同的（旧）计数，可能导致部署超出 TPM 限制 | 开放 | — |
| **P2** | [#60981](https://github.com/BerriAI/litellm/issues/60981) | 部署冷却到期后以全权重重新接入，无探测；仍在故障的部署会立即吸收一波请求后才再次冷却 | 开放 | — |
| **P2** | [#28044](https://github.com/BerriAI/litellm/issues/28044) | ChatGPT 提供方对数据库注册模型（`STORE_MODEL_IN_DB=True`）流式输出失败，报错"Stream must be set to true"；YAML 注册的模型正常工作 | 开放 | — |
| **P2** | [#46467](https://github.com/BerriAI/litellm/issues/46467) | 在长时 Agent 会话中历史截断后，孤立的 `tool_result` 消息导致 `gemini/` 和 `vertex_ai/gemini-*` 抛出未处理的 500 | 开放 | — |
| **P2** | [#61835](https://github.com/BerriAI/litellm/issues/61835) | OpenRouter 返回 404（无可用兼容端点）导致该部署对所有调用方降温，而非仅影响当前请求 | 开放 | — |
| **P2** | [#61828](https://github.com/BerriAI/litellm/issues/61828) | `/v1/messages` 到 OpenAI 兼容聊天模型时丢弃 `tool_reference` 结果；Claude Code 的 ToolSearch 显示为空 | 开放 | — |
| **P3** | [#60995](https://github.com/BerriAI/litellm/issues/60995) | **功能需求** — OCSF 安全事件日志记录（认证失败、安全护栏阻止、预算/速率限制拒绝），通过 Splunk HEC、Sentinel 和 S3 sink 输出 | 开放（功能） | — |
| **P3** | [#61415](https://github.com/BerriAI/litellm/issues/61415) | **功能需求** — API 密钥未使用预算结转（`budget_rollover`） | 开放（功能） | — |
| **P3** | [#61602](https://github.com/BerriAI/litellm/issues/61602) | **功能需求** — 在收到 429 前主动绕开订阅容量不足的路由，提供可配置的预留量 | 开放（功能） | — |

> **行动项：** `usage-based-routing-v2` 同时出现两条 P2 问题（#60826、#60981），表明路由器行为存在系统性缺陷。依赖 TPM/RPM 限制的团队应密切关注，并在补丁发布前考虑禁用 v2。

---

## 6. 对应用开发者的影响

1. **缓存响应的安全护栏绕过已修复** — 如果你通过 LiteLLM 提供缓存完成响应，请拉取最新镜像以恢复 PII 脱敏。这是 #61726 引入的合规漏洞。

2. **Claude Code 用户注意 `/v1/messages` 工具结果问题** — #61828 和 #61835 表明延迟工具加载和 OpenRouter 404 会通过响应桥接层和路由器冷却逻辑错误传播。在补丁发布前，工具行为可能不可靠。

3. **并发负载下 TPM 限制不可靠** — 在使用 `usage-based-routing-v2` 时，如果你的部署 TPM 限制为 10 万，且你有 10 个并发长时请求，这 10 个请求都会看到请求前的计数器值，没有任何请求会触发限制。这可能导致意外的账单超支。

4. **DeepSeek V4.1 计费现已准确** — 此前关闭 thinking 时每个请求的 token 计数约高 25 个。请核销过去几周的相关计费差异。

5. **Anthropic 配合自定义 `api_base` 存在 token 泄露风险** — #42172 评级为 P1；在问题解决前，生产环境应避免将 `anthropic/` 前缀与自定义 `api_base` 配合使用，客户端 OAuth token 可能被转发至第三方端点。

6. **企业可观测性路线图** — OCSF 事件日志功能（#60995）将使 LiteLLM 的审计追踪能力与 Splunk、Azure Sentinel 和 S3 原生 SIEM 接入对齐，支持认证失败和策略阻止事件的采集。预计新年后会有相关 PR。

---

*数据来源：GitHub · BerriAI/litellm · 2026-12-27*

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to:

1. Output ONLY the translation - no preamble, no explanation, no markdown fences
2. Preserve the Markdown structure exactly
3. Keep URLs, code spans, numbers, dates, issue references verbatim
4. Keep project names, repository slugs, usernames, version tags, file paths, API/config identifiers in original form
5. Use natural technical Chinese register

Let me translate section by section:

**Unsloth Digest — 2026-12-27**
→ Unsloth 每日简报 — 2026年12月27日

**1. Today's Highlights**
→ 1. 今日要点

**The Unsloth team closed several long-running stability fixes today, including a critical Gemma 4 MTP memory reservation regression and improvements to gradient handling in multi-GPU FSDP2 training. A new sd.cpp pin lands a 25–35% speedup for image generation on CPU-only systems (Ryzen AI Max+ 395). On the open side, security researchers continue to track a sandbox bypass vulnerability (#4818) in Unsloth Studio's terminal tool, and a QLORA training crash on Windows (#27081) was reported.**
→ 今天 Unsloth 团队关闭了多个长期悬而未决的稳定性修复，包括一个关键的 Gemma 4 MTP 内存预留回归问题，以及多 GPU FSDP2 训练中的梯度处理改进。sd.cpp 版本更新后，在纯 CPU 系统（Ryzen AI Max+ 395）上的图像生成速度提升 25–35%。在未解决问题方面，安全研究人员仍在追踪 Unsloth Studio 终端工具中的一个沙箱逃逸漏洞（#4818），同时收到了一个 QLORA 训练在 Windows 上崩溃的报告（#27081）。


→ 2. 版本发布与重大变更

**No new releases published in the last 24 h.**
→ 过去 24 小时内无新版本发布。

**3. New Model & Hardware Support**
→ 3. 新模型与硬件支持

**Multi-GPU training:** `int8` by pipeline stage name, and FP8/NVFP4 MoE models with expert + context parallel now accepted → 多 GPU 训练现已支持按流水线阶段名称指定 `int8`，以及接受 FP8/NVFP4 MoE 模型与专家+上下文并行。

**FSDP2 + GRPO:** GRPO training without vLLM on ≥2 GPUs with `FastModel`/`FastVisionModel` (Gemma 4, Qwen3.5, Qwen4) now works — previously crashed at first training step → 在 ≥2 GPU 上使用 `FastModel`/`FastVisionModel`（Gemma 4、Qwen3.5、Qwen4）进行 GRPO 训练现已可用，无需 vLLM，之前的版本在首次训练步骤时会崩溃。

**Vulkan MTP paging:** `UNSLOTH_SPILL_MTP_PAGING_OFF=1` now functional on Vulkan (ROCm) for Qwen4 → Vulkan MTP 分页：Qwen4 的 `UNSLOTH_SPELL_MTP_PAGING_OFF=1` 现已在 Vulkan (ROCm) 上正常运行。

**4. Performance & Optimization**
→ 4. 性能与优化

**Gemma 4 MTP memory:** Studio now accounts for hand-picked MTP draft length and micro-batch when reserving VRAM; previously over-reserved, preventing 24 GB cards from loading → Studio 现在在预留 VRAM 时会考虑手动选择的 MTP draft 长度和微批次大小；之前过度预留，导致 24 GB 显存的显卡无法加载。

**Gradient averaging:** Parallel training (pipeline/tensor + data parallel) now averages replicas' gradients once per optimizer step instead of once per weight; expert-parallel gradients also corrected → 梯度平均化：并行训练（流水线/张量 + 数据并行）现在每个优化器步骤对副本梯度进行一次平均，而不是每个权重一次；专家并行的梯度也已修正。

**offload_layers ordering:** Trial phase that picks the faster gradient-accumulation order now respects grouped micro-batch execution → offload_layers 排序：选择更快梯度累积顺序的试验阶段现在遵循分组微批次执行。

**CPU image decode:** sd.cpp pin improves picture generation on GPU-less systems by ~25–35% → CPU 图像解码：sd.cpp 版本更新可

在无 GPU 系统上改善图像生成约 25–35%。

**Audio training data prep:** Unified loop for CSM, Orpheus, Spark-TTS, OuteTTS, and Whisper data preparation — replaces drifted copies → 音频训练数据准备：统一 CSM、Orpheus、Spark-TTS、OuteTTS 和 Whisper 数据准备的循环——替换了分散的副本。

**Model/LoRA resolution:** `FastLanguageModel` and `FastModel` now share one path for repo/precision/LoRA-base resolution → 模型/LoRA 解析：`FastLanguageModel` 和 `FastModel` 现在共享一条 repo/precision/LoRA-base 解析路径。

**5. Stability & Regressions**
→ 5. 稳定性与回归

Issues requiring attention across different impact levels. Windows QLORA training freeze affects users (#27081), while sandbox bypass in Studio terminal tool needs immediate action (#4818) as it allows unauthorized commands like `sudo` and `chmod`. Vision model image attachments have compatibility issues (#6305), and there's a long-standing mmap RuntimeError in input embedding offloading (#570). Load button leaves slower fallback path after re-load (#27274), and MCP server toggles keep resetting in new chats (#26234). Gemma 4 MTP memory over-reservation is resolved (#27270), FSDP2 + GRPO multi-GPU crashes are being investigated (#27272), and LoKr streaming test has a regression on Windows/Radeon (#27273). Windows QLORA users need monitoring due to potential resource deadlock, and Studio terminal sandbox isolation shouldn't be relied upon since bypass is confirmed (#4818). Vision model workflows require validation after the attachment regression (#6305) in v0.1.464-beta/2026.6.7, multi-GPU training is more stable with FSDP2 (#27272), gradient averaging (#27268), and MoE fixes (#27245), CPU-only image generation has improved performance (#27251), and vLLM backend has flakiness issues (#27193).
</think>


# Unsloth 每日简报 — 2026年12月27日

## 1. 今日要点

今天 Unsloth 团队关闭了多个长期悬而未决的稳定性修复，包括一个关键的 Gemma 4 MTP 内存预留回归问题，以及多 GPU FSDP2 训练中的梯度处理改进。sd.cpp 版本更新后，在纯 CPU 系统（Ryzen AI Max+ 395）上的图像生成速度提升 25–35%。在未解决问题方面，安全研究人员仍在追踪 Unsloth Studio 终端工具中的一个沙箱逃逸漏洞（#4818），同时收到了一个 QLORA 训练在 Windows 上崩溃的报告（#27081）。

---

## 2. 版本发布与重大变更

| 项目 | 详情 | 链接 |
|------|------|------|
| **sd.cpp 版本锁定更新** | 从 `master-982-0518b34-u9a9d80d` 更新至 `master-982-0518b34-ua1f8282` — 无 GPU 时图片解码速度提升 2–3 倍（Ryzen AI Max+ 395 上 1024×1024 FLUX.2 klein 4B：从 38s 降至 51s） | [#27251](https://github.com/unslothai/unsloth/pull/27251) |

**过去 24 小时内无新版本发布。**

---

## 3. 新模型与硬件支持

| 类别 | 详情 | 链接 |
|------|------|------|
| **多 GPU 训练** | 支持按流水线阶段名称指定 `int8`，以及支持 FP8/NVFP4 MoE 模型与专家+上下文并行 | [#27245](https://github.com/unslothai/unsloth/pull/27245) |
| **FSDP2 + GRPO** | 在 ≥2 GPU 上使用 `FastModel`/`FastVisionModel`（Gemma 4、Qwen3.5、Qwen4）进行 GRPO 训练现已可用，无需 vLLM — 之前在首次训练步骤时崩溃 | [#27272](https://github.com/unslothai/unsloth/pull/27272) |
| **Vulkan MTP 分页** | `UNSLOTH_SPILL_MTP_PAGING_OFF=1` 现已在 Vulkan（ROCm）上对 Qwen4 正常工作 | [#27093](https://github.com/unslothai/unsloth/pull/27093) |

---

## 4. 性能与优化

| 领域 | 变更 | 影响 | 链接 |
|------|------|------|------|
| **Gemma 4 MTP 内存** | Studio 现已根据手选 MTP draft 长度和微批次大小预留 VRAM；之前过度预留，导致 24 GB 显存的显卡无法加载 | 扩展受限 GPU 上的长上下文支持 | [#27270](https://github.com/unslothai/unsloth/pull/27270) |
| **梯度平均** | 并行训练（流水线/张量 + 数据并行）现在每个优化器步骤对副本梯度进行一次平均，而不是每个权重一次；专家并行梯度也已修正 | 修复多副本设置中的训练发散问题 | [#27268](https://github.com/unslothai/unsloth/pull/27268) |
| **offload_layers 排序** | 选择更快梯度累积顺序的试验阶段现已遵循分组微批次执行 | 优化大模型的内存/分块规划 | [#27265](https://github.com/unslothai/unsloth/pull/27265) |
| **CPU 图像解码** | sd.cpp 版本更新在无 GPU 系统上改善图片生成约 25–35% | APU/集显上 diffusion 加速 | [#27251](https://github.com/unslothai/unsloth/pull/27251) |
| **音频训练数据准备** | 统一 CSM、Orpheus、Spark-TTS、OuteTTS 和 Whisper 数据准备的循环 — 替换了分散的副本 | 减少 bug，便于维护 | [#26063](https://github.com/unslothai/unsloth/pull/26063) |
| **模型/LoRA 解析** | `FastLanguageModel` 和 `FastModel` 现共享一条 repo/precision/LoRA-base 解析路径 | 一致性修复 | [#26062](https://github.com/unslothai/unsloth/pull/26062) |

---

## 5. 稳定性与回归

| 严重性 | 问题 | 状态 | 链接 |
|--------|------|------|------|
| 🔴 **高** | Windows QLORA 训练期间系统冻结（#27081）— 2026-12-26 报告，调查进行中 | Open | [#27081](https://github.com/unslothai/unsloth/issues/27081) |
| 🔴 **高** | Studio 终端工具中的沙箱逃逸 — 允许从聊天中执行特权命令（`sudo`/`chmod`）；已被报告者确认 | Open（自 2026 年 4 月起） | [#4818](https://github.com/unslothai/unsloth/issues/4818) |
| 🟠 **中** | 视觉模型图片附件失败，报"无法接受图片"错误，使用最新版 v0.1.464-beta / 2026.6.7 | Open | [#6305](https://github.com/unslothai/unsloth/issues/6305) |
| 🟠 **中** | 输入嵌入 disk offloading 期间 `mmap` RuntimeError — 长期问题（2024 年 5 月起） | Open | [#570](https://github.com/unslothai/unsloth/issues/570) |
| 🟡 **低** | 重新加载后 Load 按钮保留过时的较慢 fallback 图片/视频模型路径 | Open | [#27274](https://github.com/unslothai/unsloth/pull/27274) |
| 🟡 **低** | MCP 服务器开关在每次新聊天时重置为 OFF（回归） | Open | [#26234](https://github.com/unslothai/unsloth/issues/26234) |

**近期修复：**
- Gemma 4 MTP 内存过度预留 → [#27270](https://github.com/unslothai/unsloth/pull/27270)（已关闭）
- FSDP2 + GRPO 多 GPU 崩溃 → [#27272](https://github.com/unslothai/unsloth/pull/27272)（Open，进行中）
- LoKr 流式测试在 Windows/Radeon 上的回归 → [#27273](https://github.com/unslothai/unsloth/pull/27273)（Open）

---

## 6. 对应用开发者的意义

| 要点 | 详情 |
|------|------|
| **关注 Windows QLORA 用户** | 崩溃报告（#27081）表明多 GPU Windows 配置可能存在资源死锁 — 在问题解决前避免在该平台推送 QLORA 工作流。 |
| **不要依赖 Studio 终端沙箱做隔离** | 已确认的逃逸（#4818）意味着任何使用 Studio 终端执行作为代理工具链的系统都应视为不可信。需自行实现进程隔离。 |
| **视觉模型工作流需验证** | v0.1.464-beta/2026.6.7 中的图片附件回归（#6305）意味着使用 `gemma-*` 或类似视觉能力 GGUF 模型的多模态管道可能静默失败。若依赖此功能请锁定到已知正常版本。 |
| **多 GPU 训练更加稳健** | FSDP2（#27272）、梯度平均（#27268）和 MoE + 上下文并行（#27245）的一系列修复显著提升了分布式训练的可靠性 — 生产微调任务应减少静默发散问题。 |
| **纯 CPU 图像生成改善** | 若在 APU 或集显上运行 Unsloth Studio，sd.cpp 更新无需任何配置更改即可为 diffusion 任务带来显著延迟下降。 |
| **注意 vLLM 后端不稳定性** | 多轮 agent 调用期间偶发"与 custom/vllm 通信错误"（#27193）表明推理网关可能存在竞态条件 — 为工具调用 agent 实现带退避的重试逻辑。 |

</details>

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*
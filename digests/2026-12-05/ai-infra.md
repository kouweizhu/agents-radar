# AI 基础设施日报 2026-12-05

> 生成时间: 2026-12-05 03:47 UTC | 覆盖项目: 6 个

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## 横向对比

<think>The user wants me to translate the entire English technical report into Simplified Chinese. Let me go through it carefully, translating all the content while preserving the Markdown structure, tables, and keeping technical terms, project names, issue numbers, etc. in their original form.

Let me translate section by section:

1. Title and heading
2. Section 1: Ecosystem Overview
3. Section 2: Activity Comparison (table)
4. Section 3: Model Support Race (table)
5. Section 4: Performance Frontier (with subsections and mini-table)
6. Section 5: Layer Positioning (table)
7. Section 6: Trend Signals (with numbered subsections)

I need to use natural technical Chinese, not literal translation. Let me be careful with:
- "Cross-Project Comparison Report" → 跨项目对比报告
- "Ecosystem Overview" → 生态概览
- "Activity Comparison" → 活跃度对比
- "Model Support Race" → 模型支持竞赛
- "Performance Frontier" → 性能前沿
- "Layer Positioning" → 层级定位
- "Trend Signals" → 趋势信号

For tables, I need to translate the content but keep technical terms and identifiers as-is.

Let me start translating...
</think>


# 跨项目对比报告 — 2026-12-05

## 1. 生态概览

AI推理基础设施生态正处于激烈的整合阶段。过去48小时内，六个追踪项目中有三个发布了重大版本或里程碑——SGLang v1.0.0、llama.cpp v1.1.1和LiteLLM v1.112.2——这标志着生产级推理引擎的"2025质量基准"已被重新定义。Qwen4 35B-A3B是这一周期的标志性模型，vLLM、SGLang、llama.cpp和Ollama都实现了同日或准同日的支持。战略分界线正在转移：从"哪个引擎能跑这个模型"转向"哪个引擎能在给定硬件和延迟预算下跑这个模型"，答案越来越取决于KV缓存架构（HiCache、FlashInfer、分层卸载）、投机解码路径（MTP、DFlash、GDN、ReplaySSM）以及硬件代际特定的量化路径（NVFP4、MXFP4、QSA）。在此基础上构建应用的开发者面对的是一个能力更强但也更碎片化的底层。

---

## 2. 活跃度对比

| 项目 | Issues（近24小时） | PRs（近24小时） | Releases（近24小时） | 值得注意的标记 |
|---------|:-----------------:|:--------------:|:-------------------:|---------------|
| **vLLM** | ~12 高活跃度 | ~18 高活跃度 | 无 | P0死锁问题未关闭；Rust前端对齐；ViT完整CUDA图 RFC |
| **SGLang** | ~15 高活跃度 | ~22 高活跃度 | **v1.0.0**（破坏性变更） | 1个critical bug，1个安全公告；CI不稳定（1个broken） |
| **llama.cpp** | ~20 高活跃度 | ~14 高活跃度 | **v1.1.1**（功能） | 2个critical bug活跃中；FreeTPU后端已落地 |
| **Ollama** | ~8 高活跃度 | ~7 高活跃度 | 无 | Qwen4上MLX runner不稳定；内存泄漏 |
| **LiteLLM** | ~20 高活跃度 | ~14 高活跃度 | **v1.112.2**（补丁）+ RC + LTS | vLLM流式指标丢失；token计数器修复 |
| **Unsloth** | ~40 总计 | ~20 总计 | **v0.1.928–0.1.929-beta** | Qwen4 GA；Windows GPU卸载修复在review中 |

**要点：** llama.cpp和Unsloth在团队规模相对较小的情况下维持了最高的综合issue+PR吞吐量，说明要么社区贡献活跃，要么某些情况下bug量偏高。vLLM和SGLang都存在P0级回归问题；llama.cpp和Ollama在新的模型架构上都呈现出类似的硬件相关不稳定性模式。

---

## 3. 模型支持竞赛

| 模型 / 架构 | vLLM | SGLang | llama.cpp | Ollama | Unsloth | LiteLLM |
|---------------------|:----:|:------:|:---------:|:------:|:-------:|:-------:|
| **Qwen4 35B-A3B**（MoE，1M上下文） | ✅（2026-12-04） | ✅ Day-0（2026-12-05） | ✅ v1.1.1 | ✅（不稳定） | ✅ GA | ✅（通过provider路由） |
| **NVIDIA Nemotron 3.5 ASR** | ✅ 流式 | — | — | — | — | — |
| **Kimi K3**（SP + PP） | ✅ PP2+ | — | — | — | — | — |
| **HY4 MXFP4** | ✅（配方） | — | — | — | — | — |
| **Amazon-FMR/Ergo**（1.1T MoE） | — | — | ✅ v1.1.1 | — | — | — |
| **GLM 5.3** | 优化跟踪中 | 优化跟踪中 | — | — | — | — |
| **Qwen4VL** | — | ✅（processor bug开放中） | — | — | — | ✅ |
| **DeepSeek-V4 / V4.1** | ✅（FlashMLA回归） | — | ✅（RPC修复已关闭） | — | ✅（sha256已记录） | ✅ |
| **MiniCPM5 MoE** | — | — | ✅ v1.1.1 | — | — | — |
| **Gemma 4 vision** | — | 修复已落地 | — | — | ✅（text encoder常驻） | ✅ |
| **Inkling 2 Mini** | — | — | — | 缓慢（issue） | ✅（Metal加速） | ✅ |
| **LTX-2.5** | — | — | — | — | ✅（VAE修复） | — |

**领先者：** SGLang实现了Qwen4-35B-A3B最快的Day-0支持，并在投机解码多样性上领先（GDN、ReplaySSM、DFlash、MTP均处于积极优化中）。llama.cpp在广度上领先（跨CPU、GPU、NPU、DSP的最多模型族）。vLLM在分布式服务深度上领先（context parallelism、分层KV卸载、EP感知调度器）。

---

## 4. 性能前沿

各项目的优化工作集中在四个主要方向：

### KV缓存架构
这是最活跃的主战场。每个项目都在解决同一个问题的变体——如何在请求间和多轮对话中把正确的token保留在快速内存中。

| 项目 | 重点 | 状态 |
|---------|-------|--------|
| **SGLang** | HiCache FastFile（并行前缀探测、超大buffer流式写入、FP4 KV支持） | 多个PR在进行中 |
| **vLLM** | 分层KV卸载升级bug、context parallelism（PCP/DCP）、前缀缓存batch不变性 | Bug修复和RFC活跃中 |
| **Unsloth** | 中间循环工具参数压缩、Windows GPU卸载下的context checkpoint | PRs在review中 |
| **llama.cpp** | Pool spans + attention scopes（决策模型batch API） | v1.1.1已发布 |

### 投机解码
MTP（多Token预测）和DFlash变体正在成熟，但在新架构上仍然脆弱：

- **vLLM**：Qwen4 MTP eh_proj优化（通过PR #33702，预填充提速9-10%）
- **llama.cpp**：MTP draft context pipeline parallelism修复（#33767）——禁用了不必要的buffer分配（2-GPU上约170 MiB）
- **SGLang**：GDN ReplaySSM融合验证 + tiled commit；DFlash2 batch drafting在PR中
- **Ollama**：MLX batch drafting + recurrent replay（DFlash2、MTP、DSpark）在PR #19769中
- **Unsloth**：工具结果压缩在中途工具调用时保持缓存前缀

### 新硬件上的量化
Blackwell（SM120/NVFP4）和Strix Halo（GFX1151/OCTAVE KV）代际正在驱动新的量化路径：

- **vLLM**：SM120上Qwen4的NVFP4 QSA；GFX1151上ROCm OCTAVE KV
- **SGLang**：HiCache FP4 KV cache；SM90上Marlin MXFP4 MoE runner
- **llama.cpp**：FreeTPU后端初始版；Hexagon DSV4_HC_COMB；OpenVINO Q2_0；Vulkan RDNA3/4 FlashAttention
- **Unsloth**：LTX-2.5 VAE float32激活修复，适用于低内存主机

### MoE优化
专家路由正在被重新架构，以重叠量化与GEMM操作：

- **SGLang**：延迟finalize + 融合top-k，重叠FP8/NVFP4量化与router GEMM（#55440、#55496）
- **vLLM**：DeepGEMM MegaMoE生产路径用于Kimi K3（TP8/PP2/EP8）
- **llama.cpp**：Adreno 850上OpenCL dp4a MoE GEMM

---

## 5. 层级定位

| 层级 | 项目 | 主要角色 | 核心差异化 |
|-------|----------|--------------|---------------------|
| **分布式推理服务器** | **vLLM**，**SGLang** | 多GPU/多节点模型服务，含调度、KV卸载、投机解码 | vLLM：Rust前端、分布式context parallelism。SGLang：HiCache、GDN/ReplaySSM、多模态 |
| **本地/嵌入式运行时** | **llama.cpp**，**Ollama**，**Unsloth** | CPU、GPU、NPU、DSP上的单机或边缘推理 | llama.cpp：最广的硬件覆盖（CPU/GPU/NPU/Hexagon/FreeTPU/Vulkan/OpenCL/SYCL）。Ollama：开发者体验和macOS Metal。Unsloth：消费级GPU上的微调+推理 |
| **LLM网关 / 代理** | **LiteLLM** | 多provider抽象、成本追踪、可观测性、提示工程 | OpenAI兼容API表面，100+ provider支持，带复合索引的spend日志 |
| **训练 / 微调** | **Unsloth** | 量化解码上的LoRA/QLoRA微调 | 直接在GGUF权重上做LoRA，训练用的Dynamic GGUFs |

**层级渗透趋势：**

- **SGLang → vLLM领地：** SGLang的Rust前端（RFC #65502 token forwarding、#65503 render/derender）和gRPC LLM（#71356）是网关层功能，缩小了vLLM的差异化空间。
- **llama.cpp → 训练：** Unsloth的LoRA-on-GGUF训练是一种混合模式，模糊了推理运行时和微调框架之间的界限。
- **LiteLLM → 服务：** LiteLLM在vLLM上的流式指标丢失（#56372）反映了在代理层做可观测性时无法触及引擎内部的固有风险。

---

## 6. 趋势信号

### 给基础设施工程师

**1. 硬件代际碎片化正在加速。**
NVFP4 on Blackwell（SM120）、OCTAVE KV on Strix Halo（GFX1151）、Hexagon DSV4_HC_COMB on Qualcomm、FreeTPU on 嵌入式DSP、OpenVINO Q2_0 on Intel NPU的同步启用，意味着推理栈现在必须为量化、attention和MoE路由维护硬件特定的kernel路径。团队应该预期相比2024年增加2-4倍的kernel维护工作量。

**2. Rust前端正在达到生产就绪状态。**
vLLM（issue #44280）和SGLang（多个PRs）都在向Rust-based服务端路径收敛。性能和启动时间的优势是真实的，但迁移引入了双轨维护期，Python和Rust API可能暂时分化。

**3. KV缓存bug正在成为新的内存泄漏。**
这一周期影响最大的bug不是崩溃，而是缓存行为中的正确性问题——前缀缓存batch不变性、分层卸载升级、Ollama Cloud上的prompt cache drop，以及`{{$time}}`破坏llama-server缓存。这些都很微妙，只在特定请求模式下才能复现，并且可能悄无声息地破坏LLM输出或抬高延迟。

**4. MoE模型上的投机解码已接近生产就绪但尚未达到生产安全级别。**
MTP、DFlash、GDN和ReplaySSM在各项目中都在积极优化，但关键bug仍然存在：Qwen4上draft-mtp的CUDA非法内存访问（#33673）、M2超过2048 tokens后崩溃，以及Mamba + DFlash前缀缓存bug。团队不应在没有针对具体模型版本和引擎版本进行回归测试的情况下，将MoE模型的投机解码部署到生产环境。

### 给应用 / Agent开发者

**1. 模型选择正在变成硬件路径选择。**
Qwen4-35B-A3B可以在vLLM（分布式、fp8、NVFP4）、SGLang（投机解码、HiCache）、llama.cpp（本地、任意硬件）、Ollama（macOS Metal）或Unsloth（微调）上运行。正确的选择取决于你的部署目标、延迟预算以及是否需要分布式服务。不要以为"支持Qwen4"就意味着"在你的环境下支持Qwen4"。

**2. 多provider网关中的token计数仍然脆弱。**
LiteLLM今天修复了两个token计数器bug（embedding pre-call、Gemini tool_call签名），但模式依然存在——在一个provider上正确，在另一个上就坏了。如果你在多个后端上使用`enable_pre_call_checks: true`，请按provider独立验证limit。

**3. Llama-server和Unsloth Studio的prompt缓存对动态系统提示失效。**
系统提示中每轮变化的变量（`{{$time}}`、`{{$now}}`）会破坏KV缓存并强制完整重新预填充。在运行时修复落地之前，请将时间敏感内容移到用户轮次或通过工具调用嵌入。

**4. OpenAI兼容API表面正在扩展到Responses和Messages。**
SGLang（#65502 token forwarding、#65503 render/derender）和LiteLLM都在投资`/v1/messages`和`/v1/responses`的API对齐。如果你在构建面向OpenAI较新端点的agent框架，生态正在追赶——但要注意路由特定的bug（如LiteLLM的`x-litellm-tags` header行为变更）。

**5. 能量遥测正在成为一等 profiling 维度。**
llama-bench新的基于RAPL的能量遥测（#31872）标志着从纯吞吐量基准测试向每token能耗profiling的转变——这对于GPU功耗是约束的移动、边缘和电池供电部署至关重要。

---

*本跨项目分析综合了vLLM、SGLang、llama.cpp、Ollama、LiteLLM和Unsloth在2026-12-05的活动。所有引用的issues和PRs均来自各项目的公开GitHub仓库。*

---

## 各项目详细报告

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

<think>The user wants me to translate the vLLM technical report digest from English to Simplified Chinese. I need to:

1. Translate all headings, body text, and table content
2. Preserve all Markdown formatting exactly
3. Keep all URLs, issue/PR numbers, code identifiers, and technical terms in their original form
4. Use natural, professional Chinese technical writing style
5. Output ONLY the translation, no preamble or explanation
6. No markdown fences around the whole output

Let me translate section by section:

**Key terms to translate consistently:**
- vLLM Project Digest → vLLM 项目摘要
- Today's Highlights → 今日要点
- Releases & Breaking Changes → 版本发布与重大变更
- New Model & Hardware Support → 新模型与硬件支持
- Performance & Optimization → 性能与优化
- Stability & Regressions → 稳定性与回归问题
- What This Means for Application Developers → 对应用开发者的启示
- Critical → 严重
- Moderate → 中等
- P0/P1 severity levels → I should keep these or translate as 严重程度 P0/P1

**Table headers:**
- Category → 类别
- Item → 项目
- Details → 详情
- PR/Issue → PR/Issue
- Optimization → 优化项
- Description → 描述
- Link → 链接
- Issue → 问题
- Impact → 影响
- Severity → 严重程度
- Bug → 缺陷
- Environment → 环境
- Status → 状态
- Area → 领域
- Insight → 洞察

**Technical terms translation:**
- FlashInfer batch-invariant kernels → FlashInfer 批次无关内核
- Non-blocking → 非阻塞
- Fast path → 快速路径
- Prefix caching → 前缀缓存
- Deadlock → 死锁
- Regression → 回归


- Streaming → 流式
- RL rollout → RL rollout（强化学习 rollout，保留英文）
- KV cache → KV 缓存
- Sequence parallelism → 序列并行
- Pipeline parallelism →流水线并行
- Expert parallelism → 专家并行
- Tensor parallelism → 张量并行
- Context parallelism → 上下文并行
- KV offload → KV 卸载
- Prefix cache → 前缀缓存
- Assertion failure → 断言失败
- GPU memory leak → GPU 内存泄漏
- Scheduler → 调度器
- Gateway → 网关
- Sidecar → Sidecar（服务网格术语，保留英文）
- YAML → YAML（配置文件格式，保留英文）
- gRPC → gRPC
- e2e → e2e（端到端，保留英文）
- JIT compilation → JIT 编译
- MXFP4 → MXFP4（量化格式，保留英文）
- MoE → MoE（混合专家，保留英文）
- V1 engine → V1 引擎
- Python API server → Python API Server
- CUDA → CUDA
- RoCEv2 → RoCEv2

Now I'm going through the document section by section to translate it into Simplified Chinese.
</think>


# vLLM 项目摘要 — 2026-12-05

## 1. 今日要点

vLLM 社区正在推进 Rust 前端的特性对齐和视觉模型 ViT 优化工作。围绕上下文并行和 RL 容错机制有大量 RFC 活动。V1 引擎在并发 fp8 + 前缀缓存工作负载下存在一个严重的死锁问题，目前仍未解决。同时，面向 Blackwell（SM120）NVFP4 和 ROCm gfx1151 Octave KV 的新硬件适配已作为开放 PR 落地。

---

## 2. 版本发布与重大变更

过去 24 小时内无版本发布。

---

## 3. 新模型与硬件支持

| 类别 | 项目 | 详情 | PR/Issue |
|----------|------|---------|----------|
| **模型** | NVIDIA Nemotron 3.5 ASR Streaming | 6 亿参数多语言流式 ASR 模型；OpenMDW-1.1 协议 | [#47455](https://github.com/vllm-project/vllm/issues/47455) |
| **模型** | Kimi K3 序列并行 + PP | 支持 SP 与 PP2+ 拓扑组合；DeepGEMM MegaMoE 生产路径（TP8/PP2/EP8） | [#54347](https://github.com/vllm-project/vllm/pull/54347) |
| **量化** | HY4 MXFP4 部署配方 | Compressed-tensors MXFP4 W4A16 MoE 支持；Inferact/Hy4-MXFP4 checkpoint | [#71822](https://github.com/vllm-project/vllm/pull/71822) |
| **硬件** | SM120（RTX 5090）上的 NVFP4 QSA | 在 Blackwell 架构上使用 `--kv-cache-dtype nvfp4` 启用 `Qwen4` 服务；FlashInfer SM120 reader | [#72026](https://github.com/vllm-project/vllm/pull/72026) |
| **硬件** | GFX1151（Strix Halo）上的 ROCm OCTAVE KV | 将 Octave KV 从 gfx942/gfx1100 扩展至 RDNA3.5 gfx1151 | [#65696](https://github.com/vllm-project/vllm/pull/65696) |
| **优化** | GLM 5.3 性能优化 | GLM-5.2 优化的后续工作；CUDA 和内存层面改进 | [#57406](https://github.com/vllm-project/vllm/issues/57406) |

---

## 4. 性能与优化

### 已合入 / 审核中

| 优化项 | 描述 | 链接 |
|--------------|-------------|----------|
| **FlashInfer 批次无关内核** | RL rollout 需要比特级一致的 log probabilities；FlashInfer 现已提供 `batch_invariant=True` 的批次无关内核；Kimi-K3.1 为首个端到端示例 | [#70948](https://github.com/vllm-project/vllm/issues/70948) |
| **大 prompt_logprobs 非阻塞处理** | 16k–32k token 提示词配合 `prompt_logprobs=20` 或全词表（`-1`）时会阻塞 asyncio 事件循环；现已移至后台执行 | [#71206](https://github.com/vllm-project/vllm/pull/71206) |
| **CPU 频率/存在惩罚快速路径** | 当 `repetition_penalty == 1.0` 时跳过 token 收集、ID 过滤和去重逻辑 | [#70576](https://github.com/vllm-project/vllm/pull/70576) |
| **FlashInfer 单侧工作区清理** | 在 EP 通信器销毁时释放 FlashInfer all-to-all 资源；防止 GPU 显存泄漏 | [#63874](https://github.com/vllm-project/vllm/pull/63874) |
| **零 JIT 编译推进** | 模型级去 JIT 化；DeepSeek V4 后续跟踪见 [#49349](https://github.com/vllm-project/vllm/issues/49349) | 跟踪中 |

### 性能问题

| 问题 | 影响 | 链接 |
|-------|--------|----------|
| **ShmTensorArena write_tensor 在关键路径上复制数据** | `MessageQueue.enqueue` 同步复制大张量（如 prompt_embeds），当 `--enable-shm-tensor-arena` 启用时会导致所有运行中请求阻塞 | [#71938](https://github.com/vllm-project/vllm/issues/71938) |
| **Mamba + DFlash 前缀缓存分块 bug** | `_mamba_block_aligned_split` 使用缓存块大小（64）而非 Mamba 块大小（4544）；导致混合 Mamba 模型默认前缀缓存命中率为 0% | [#68779](https://github.com/vllm-project/vllm/issues/68779) |

---

## 5. 稳定性与回归问题

### 严重

| 严重程度 | 缺陷 | 环境 | 状态 | 链接 |
|----------|-----|-------------|--------|------|
| **P0** | V1 引擎在并发 fp8 + 前缀缓存 + Qwen3.5 场景下死锁 | H100, CUDA 12, Python 3.12 | 待解决 | [#37729](https://github.com/vllm-project/vllm/issues/37729) |
| **P0** | DeepSeek-V4 上 FlashMLA 断言失败 | v0.26.0 回归（v0.25.0 正常） | 待解决，2026-12-05 更新 | [#49922](https://github.com/vllm-project/vllm/issues/49922) |
| **P1** | Qwen3.8-Flash-Next 在 100k+ token 前缀时 TP4+EP 配置下挂死 GB10（sm121） | DGX Spark 类型节点，GB10，RoCEv2 | 待解决 | [#54629](https://github.com/vllm-project/vllm/issues/54629) |

### 中等

| 缺陷 | 描述 | 链接 |
|-----|-------------|----------|
| **分层 KV 卸载晋升 bug** | 每个等待中的请求都被晋升，导致主存 DRAM 池被填满 | [#49902](https://github.com/vllm-project/vllm/issues/49902)（已关闭，过期） |
| **前缀缓存批次不一致** | V1 模式下首个请求与后续相同请求在 temperature=0 时结果不同 | [#40896](https://github.com/vllm-project/vllm/issues/40896) |
| **调度器在中止的 KV 传输上触发断言** | 异步连接器为已释放请求报告时，`_update_from_kv_xfer_finished` 中出现 `assert req_id in self.requests` | [#43226](https://github.com/vllm-project/vllm/issues/43226) |
| **流式会话逐出死锁** | 在 `running` 状态外持有的 KV 块会在块耗尽时导致死锁 | [#68999](https://github.com/vllm-project/vllm/pull/68999)（修复 PR 开放中） |

---

## 6. 对应用开发者的启示

| 领域 | 洞察 | 参考 |
|------|---------|-----------|
| **Rust 前端** | Rust 前端（`VLLM_USE_RUST_FRONTEND=1`）正接近与 Python API Server 的功能对等；正在试用的团队应关注 [#44280](https://github.com/vllm-project/vllm/issues/44280) 中的差异 | [#44280](https://github.com/vllm-project/vllm/issues/44280) |
| **Render/Derender 网关集成** | `vllm.Render`（gRPC）和 `Render.DerenderStream`（completions/Responses）日趋成熟；支持本地 render sidecar 配合 token forwarding 部署 | [#65503](https://github.com/vllm-project/vllm/issues/65503), [#67652](https://github.com/vllm-project/vllm/issues/67652) |
| **Token forwarding RFC** | 提议在 `/v1/chat`、`/v1/messages`、`/v1/responses` 路由上原生支持 forwarded token IDs；可让网关绕过重新 tokenize 流程直接路由前缀缓存 | [#65502](https://github.com/vllm-project/vllm/issues/65502) |
| **配置持久化** | 提议新增 `--dump-config` 参数将解析后的 vLLM serve 配置序列化为 YAML 以确保可复现性 | [#70265](https://github.com/vllm-project/vllm/issues/70265) |
| **RL 容错机制** | RL 工作负载的 4 步生命周期（detect → safe retry → checkpoint → migrate）正在标准化；与分布式训练集群相关 | [#69590](https://github.com/vllm-project/vllm/issues/69590) |
| **环境变量膨胀担忧** | 社区 RFC 提议限制环境变量使用，倾向于显式配置；建议生产部署使用 `--config` YAML 文件而非环境变量 | [#25700](https://github.com/vllm-project/vllm/issues/25700) |
| **上下文并行** | PCP/DCP 特性对齐路线图正在推进；使用多节点部署的团队应关注剩余差异 | [#71273](https://github.com/vllm-project/vllm/issues/71273) |

---

*摘要基于 2026-12-05 vllm-project/vllm 仓库活动生成。所有 issue/PR 链接指向上游仓库。*

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

<think>The user wants me to translate an English technical report about SGLang (an open-source LLM inference framework) into Simplified Chinese. I need to:

1. Only output the translation - no preamble, no explanation, no markdown fences
2. Preserve the exact Markdown structure (headings, tables, lists, etc.)
3. Keep URLs, code spans, numbers, dates verbatim
4. Keep project names, repository slugs, usernames, version tags, file paths, API/config identifiers in original form
5. Use natural technical Chinese register - not literal word-for-word

Let me translate this carefully section by section, maintaining the technical precision and the Chinese developer newsletter tone.

Let me go through it:

## 1. Today's Highlights

SGLang has reached **v1.0.0**, marking the stable 1.x line with stricter compatibility guarantees — unsupported settings are now rejected rather than silently adjusted. The project continues aggressive optimization work across MoE inference, speculative decoding (GDN/ReplaySSM), and HiCache storage, alongside expanded hardware support for AMD MI355X and Ascend NPU backends.

翻译：
## 1. 今日要闻

SGLang 正式发布 **v1.0.0**，标志着 1.x 稳定分支上线，并引入了更严格的兼容性保障——不再支持的设置将在启动时直接报错，而非静默调整。项目持续在 MoE 推理、投机解码（GDN/ReplaySSM）和 HiCache 存储方面推进深度优化，同时扩大了对 AMD MI355X 和 Ascend NPU 后端的支持。

---

## 2. Releases & Breaking Changes

| Version | Summary | Reference |
|---------|---------|-----------|
| **v1.0.0** | Major stable release; consolidates 0.5 series capabilities. Unsupported settings are now rejected at startup rather than adjusted/ignored. Projects using non-conformant configurations should audit startup flags before upgrading. 

| **v1.0.0** | 重大稳定版发布；整合了 0.5 系列的核心能力。不再支持的设置现在会在启动时直接报错，而非调整或忽略。使用不符合规范的配置的项目应在升级前检查启动参数。 | [#release](https://github.com/sgl-project/sglang/releases/tag/v1.0.0) |

---

## 3. New Model & Hardware Support

SGLang v1.0.0 introduces broader model coverage and hardware flexibility. Qwen4-35B-A3B receives day-one optimization for Ascend 950 architecture, with FP8 and BF16 quantization variants alongside MTP support. AMD MI355X deployments now have updated MXFP4 deployment guides for Qwen3.8-Flash-Next. ROCm support expands through HIP VMM weight-cache functionality for AMD GPUs. The project also establishes a roadmap for Physical AI integration across SGLang Diffusion, miles_diffusion, and miles components for vision-language-action policies.

Performance optimizations target both inference speed and hardware efficiency. The fast-processor CUDA pool reduces per-call overhead by approximately 1 ms on H200 by eliminating three cudaMalloc/cudaFree operations per invocation. QSA FP8 indexing implements fused tcgen05 scoring with exact top-512 selection to minimize FP32 score matrix write/read cycles on SM100. The tcgen05 decode scoring kernel on SM100 splits compressed key scoring across the batch to handle larger agentic inference workloads.

ReplaySSM verification fuses target verification for hybrid GatedDeltaNet models like Qwen4-35B-A3B-FP8, cutting Triton kernel launch latency. MoE processing gains deferred finalization and fused top-k operations that enable routing overlap with FP8/NVFP4 quantization, delegating small-M GEMM operations to cuBLAS. Activation quantization for FP8/NVFP4 moves off the critical path in Qwen2MoeSparseMoeBlock.

Memory efficiency improves with Qwen4-Exp reducing mamba_full_memory_ratio to 0.4, which on B300 with Qwen4-35B-A3B-FP8 releases approximately 3.86 GB by lowering SSM/conv cache allocation and boosting prefix cache hit rates to 82.9%. HiCache FastFile parallel prefix probes eliminate NFS metadata round-trip delays during uncached existence checks, while chunked oversized buffer_only restores prevent can_fit_prefetch_host failures on UMA GPUs like GB10. Token-scaled FP4 KV cache support adds MHATokenToKVPoolFP4Host for nvfp4, fp4_mx_block16, and fp4_e4m3_block16 layouts. Decode CUDA graph ceiling increases to 128 for 20–35 GiB GPUs.

Marlin MXFP4 MoE runner on SM90 fixes cutlass_sm90 W4A16 fallback, using flashinfer_mxfp4 for GptOssForCausalLM instead. GLM-5.3-Flash on Hopper remains in active tracking with Q4 kernel optimizations pending, while MLLM Q4 2026 focuses on processor refactor and preprocessor caching for embeddings.

Several high-severity issues require attention: Qwen3-MoE silently runs with uninitialized experts when load_weights skips fused-expert checkpoints from transformers 5 layout without logging errors, and CUDA initialization holds context on idle GPUs (~47 W extra per H100), requiring CUDA_DISABLE_PERF_BOOST to be set before launch. Qwen4VLProcessor's missing _get_num_multimodal_tokens causes redundant preprocessing that triggers decode+retokenize on every image request, while GGUF quantization lacks post-load validation in GGUFLinearMethod and GGUFMoEMethod. HiCache L3 prefetch stalls under CP with fast_file since storage_hit stays at zero while writes accumulate, and fast_file reuses space reserved by pending writes, causing data corruption during concurrent prefetch writes. MoE top-k sigmoid routes to expert 0 with weights exceeding 1.0 when sigmoid + correction_bias <= -1.0f, and EAGLE/NEXTN crashes without --speculative-num-draft-tokens due to max() comparing None with int. Streaming ASR counts HTTP errors as empty transcriptions since the SSE stream reader ignores HTTP status, and /v1/responses rejects max_output_tokens=1 by subtracting 2 from user-provided values. CI shows 1 broken and 14 flaky tests on main, with nightly Docker publishing resumed after the Nov 22-Dec 4 runner outage. A security note flags stop_regex evaluation on the scheduler thread allowing crafted regex to block all decoding—private advisory GHSA-m7xv-579r-jpwr has been filed.

Developers upgrading to v1.0.0 should proceed cautiously since non-standard flags or settings SGLang previously tolerated now fail fast. GPU power efficiency is a concern with idle GPUs keeping boost clocks active at around 47 W extra per H100; setting CUDA_DISABLE_PERF_BOOST before launch or pinning the process to specific devices mitigates this. For multimodal workloads on non-zero GPU IDs, PR #55504 addresses a regression where JPEG/video decode opened CUDA contexts on GPU 0 even with --base-gpu-id N specified. AMD MI355X deployment now has documented MXFP4 recipes in PR #55406 for Qwen3.8-Flash-Next, while HiCache fast_file users should monitor storage_hit metrics to detect stuck values at 0 indicating the known prefetch stall issue. Qwen3-MoE users on transformers 5 should avoid the current main branch due to silent garbage output from fused-expert checkpoints; converting to non-fused layout or waiting for a fix is recommended.
</think>


# SGLang Digest — 2026-12-05

## 1. 今日要闻

SGLang 正式发布 **v1.0.0**，标志着 1.x 稳定分支上线，并引入了更严格的兼容性保障——不再支持的设置将在启动时直接报错，而非静默调整。项目持续在 MoE 推理、投机解码（GDN/ReplaySSM）和 HiCache 存储方面推进深度优化，同时扩大了对 AMD MI355X 和 Ascend NPU 后端的支持。

---

## 2. 版本变更与破坏性更新

| 版本 | 概要 | 参考 |
|---------|---------|-----------|
| **v1.0.0** | 重大稳定版发布；整合了 0.5 系列的核心能力。不再支持的设置现在会在启动时直接报错，而非调整或忽略。使用不符合规范的配置的项目应在升级前检查启动参数。 | [#release](https://github.com/sgl-project/sglang/releases/tag/v1.0.0) |

---

## 3. 新模型与硬件支持

| 模型 / 硬件 | 详情 | 参考 |
|------------------|---------|-----------|
| **Qwen4-35B-A3B** | 首发即支持并优化，以 Ascend 950 (`arch35`) 为目标，包含 FP8 块量化及 BF16 变体，含/不含 MTP 均可。 | [#55298](https://github.com/sgl-project/sglang/issues/55298) |
| **AMD MI355X** |  Cookbook 更新，新增 Qwen3.8-Flash-Next 的 MXFP4 部署方案，使用 v1.0.0 镜像配方。 | [#55406](https://github.com/sgl-project/sglang/pull/55406) |
| **ROCm / HIP VMM** | 权重缓存现已支持 HIP VMM，可用于 AMD GPU，补全了现有的 CUDA VMM 路径。 | [#54956](https://github.com/sgl-project/sglang/pull/54956) |
| **Physical AI 技术栈** | 路线图议题已开启，规划统一 SGLang Diffusion、miles_diffusion 和 miles 的 serving/simulation/post-training 全链路，涵盖视觉-语言-动作策略（dVLA）及世界动作模型（WAM）。 | [#53203](https://github.com/sgl-project/sglang/issues/53203) |

---

## 4. 性能优化

### 已合入或评审中（PR）

| 优化项 | 影响 | 参考 |
|-------------|--------|-----------|
| **Fast-processor CUDA 池复用** | H200 上每次 GPU 调用约省 1 ms（1600×1200 JPEG p50 从 27.3 ms 降至 26.3 ms）；消除每次调用 3 对 `cudaMalloc`/`cudaFree`。 | [#55516](https://github.com/sgl-project/sglang/pull/55516) |
| **QSA FP8 indexer：融合 tcgen05 打分 + 精确取 top-512** | 减少 Prefill 块选择时每层的 FP32 打分矩阵写/读开销，针对 SM100。 | [#55099](https://github.com/sgl-project/sglang/pull/55099) |
| **QSA FP8 indexer：tcgen05 decode 打分** | SM100 内核将 batch 的压缩 key 打分拆分，可处理最高 250k token 的 agentic batch。 | [#55098](https://github.com/sgl-project/sglang/pull/55098) |
| **GDN ReplaySSM：验证融合 + 平铺提交** | 对混合 GatedDeltaNet 模型（Qwen4-35B-A3B-FP8）融合目标验证；降低 Triton 启动延迟和多 kernel 开销。 | [#55489](https://github.com/sgl-project/sglang/pull/55489) |
| **MoE：延迟 finalize + 融合 top-k finalize** | 解锁 FP8/NVFP4 量化下的路由重叠；SM100 上小-M GEMM 卸载给 cuBLAS。 | [#55496](https://github.com/sgl-project/sglang/pull/55496) |
| **MoE：激活量化与 router GEMM 重叠** | 使 `Qwen2MoeSparseMoeBlock` 中的激活量化脱离关键路径。 | [#55440](https://github.com/sgl-project/sglang/pull/55440) |
| **Qwen4-Exp：将 `mamba_full_memory_ratio` 默认值降至 0.4** | B300 上 Qwen4-35B-A3B-FP8 可释放约 3.86 GB（降低 SSM/conv 缓存）；前缀缓存命中率提升至 82.9%。 | [#55441](https://github.com/sgl-project/sglang/pull/55441) |
| **HiCache：FastFile 并行前缀探测** | 解决未缓存命中检查时 NFS 元数据往返的瓶颈。 | [#55391](https://github.com/sgl-project/sglang/pull/55391) |
| **HiCache：分块 oversized buffer_only 恢复** | 防止大存储命中在 UMA GPU（如 GB10）上触发 `can_fit_prefetch_host` 失败。 | [#54882](https://github.com/sgl-project/sglang/pull/54882) |
| **HiCache：token 级 FP4 KV cache 支持** | 新增 `MHATokenToKVPoolFP4Host`，支持 `nvfp4`、`fp4_mx_block16`、`fp4_e4m3_block16` 布局。 | [#55481](https://github.com/sgl-project/sglang/pull/55481) |
| **Decode CUDA graph 上限提升至 128** | 针对 20–35 GiB GPU（A10、RTX 4090、RTX 5090）且 `tp_size < 4`；此前上限为 48。 | [#53433](https://github.com/sgl-project/sglang/pull/53433) |
| **SM90 Marlin MXFP4 MoE runner** | 修复回退到 `cutlass_sm90` W4A16 分组 GEMM 的问题；SM90 现使用 `flashinfer_mxfp4` 处理 `GptOssForCausalLM`。 | [#54712](https://github.com/sgl-project/sglang/pull/54712) |

### 仍在追踪中

| 领域 | 重点 | 参考 |
|------|-------|-----------|
| **GLM-5.3-Flash on Hopper (SM90)** | 性能优化追踪；属于 Q4 内核路线图。 | [#45373](https://github.com/sgl-project/sglang/issues/45373) |
| **MLLM 路线图 Q4 2026** | Processor 重构、tokenspace processor、预处理缓存以复用 embedding。 | [#43314](https://github.com/sgl-project/sglang/issues/43314) |

---

## 5. 稳定性与回归

| 严重性 | 问题 | 详情 | 修复 PR |
|----------|-------|---------|--------|
| **高** | Qwen3-MoE 静默运行未初始化 expert | `load_weights` 跳过 transformers 5 格式的 fused-expert 权重；无报错但生成垃圾输出。 | — |
| **高** | 导入时 CUDA 初始化导致空闲 GPU 保持 Boost 时钟 | 主进程在空闲 GPU 上持有 CUDA 上下文（每块 H100 多耗约 47 W）；须在启动前设置 `CUDA_DISABLE_PERF_BOOST`。 | — |
| **高** | Qwen4VLProcessor：每张图片请求都触发 decode+retokenize 回退 | 缺少 `_get_num_multimodal_tokens` 实现导致冗余预处理。 | [#55515](https://github.com/sgl-project/sglang/pull/55515) |
| **中** | GGUF 量化缺少 weight-type/byte-length 校验 | `GGUFLinearMethod`/`GGUFMoEMethod` 的加载后校验不完整。 | — |
| **中** | HiCache CP 下 `fast_file` L3 预取卡死 | `storage_hit` 始终为 0 而写入持续堆积；请求须重试满上限才放行。 | — |
| **中** | HiCache `fast_file` 复用待写入预留空间 | 导致并发预取写入时数据损坏。 | — |
| **中** | MoE top-k sigmoid 权重 >1.0 时路由到 expert 0 | 条件 `sigmoid + correction_bias <= -1.0f` 触发错误路由。 | — |
| **中** | EAGLE/NEXTN 无 `--speculative-num-draft-tokens` 时崩溃 | `compute_num_reserved_tokens` 中 `max()` 比较 `None` 与 `int`。 | — |
| **低** | 流式 ASR 将 HTTP 错误计为空转录 | SSE 流读取器忽略 HTTP 状态；空字符串被喂入 WER/延迟统计。 | — |
| **低** | `/v1/responses` 拒绝 `max_output_tokens=1` | 从用户提供的值中减去了 2。 | — |
| **信息** | CI：main 分支 1 个 broken、14 个 flaky | 夜间 Docker 镜像发布已恢复（11 月 22 日至 12 月 4 日 runner 故障期间暂停）。 | — |

**安全提示：** `stop_regex` 在 scheduler 线程求值，恶意构造的正则可阻塞所有解码——已提交私有咨询 GHSA-m7xv-579r-jpwr。

---

## 6. 对应用开发者的建议

- **谨慎升级到 v1.0.0。** 如果你依赖 SGLang 此前容忍的非标准 flags 或设置，现在会直接 fail-fast。请先在预发环境验证。

- **GPU 功耗问题：** 如果 SGLang 运行在有多块 GPU 且部分空闲的环境下，请注意导入时的 CUDA 上下文初始化会导致这些 GPU 持续保持 Boost 时钟。启动前设置 `CUDA_DISABLE_PERF_BOOST`，或通过 `--base-gpu-id` 将进程绑定到指定 GPU。

- **多模态场景下 GPU 亲和性：** PR [#55504](https://github.com/sgl-project/sglang/pull/55504) 修复了一个回归：即使指定了 `--base-gpu-id N`，JPEG/视频 decode 仍会在 GPU 0 上打开 CUDA 上下文。如果你在做多模态 serving 并对 GPU 亲和性有要求，请确认已包含此修复（或手动合入该 PR）。

- **AMD MI355X 部署有据可查。** 新增的 cookbook 条目（[#55406](https://github.com/sgl-project/sglang/pull/55406)）提供了经测试的 v1.0.0 镜像配方，适用于 Qwen3.8-Flash-Next 的 MXFP4 部署。

- **HiCache fast_file 用户注意：** L3 预取存在多个 bug，可能导致间歇性缓存未命中或预取缓慢。请关注 `storage_hit` 指标——若持续为 0 即为已知问题。

- **Qwen3-MoE + transformers 5 用户：** 当前 main 分支存在已知问题：fused-expert 权重会被静默跳过，模型看似运行但输出全为垃圾。请等待修复，或将权重转换为非 fused 格式。

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese while preserving the exact Markdown structure and formatting. Let me translate this carefully, keeping technical terms, URLs, code references, and project names as-is while producing natural technical Chinese.

Let me go through section by section:

1. Title and date
2. Today's Highlights
3. Releases & Breaking Changes (table)
4. New Model & Hardware Support (table)
5. Performance & Optimization (table)
6. Stability & Regressions (table)
7. What This Means for Application Developers (numbered list)
8. Footer note

I need to maintain:
- Markdown structure exactly
- Tables including alignment rows
- Lists
- Blockquotes
- Bold/italic formatting
- Emoji
- Horizontal rules
- URLs and links
- Code spans (#33702, etc.)
- Numbers and dates
- Project names, version tags, etc.

Technical Chinese conventions:
- "llama.cpp" stays as-is
- "issue" → "Issue" stays or use "工单" / "问题"
- "pull request" → "PR" is commonly used
- "backend" → "后端"
- "prefill" stays or use "预填充"
- "decode" → "解码"
- "speculative decoding" → "推测解码"
- "throughput" → "吞吐量"
- "latency" → "延迟"
- "regression" → "性能回退" or "回归"
- "benchmark" → "基准测试"
- "memory" → "内存"
- "GPU" stays as-is
- "CPU" stays as-is
- "FlashAttention" stays as-is
- "MoE" stays as-is
- "MTP" stays as-is
- "RDNA2/3/4" stays as-is
- "Hexagon" stays as-is


- "Vulkan" stays as-is
- "OpenVINO" stays as-is
- "SYCL" stays as-is
- "Metal" stays as-is
- "CUDA" stays as-is
- "NPU" stays as-is
- "OpenCL" stays as-is
- "FreeTPU" stays as-is

Now let me translate this carefully.
</think>


# llama.cpp 周报 — 2026-12-05

## 今日要点

项目发布了 **v1.1.1**，新增支持 Qwen4-35B-A3B、Amazon-FMR/Ergo（1.1T MoE）和 MiniCPM5 MoE。Decision-model 批处理 API 已重构为 **Pool Spans 和 Attention Scopes**，Hexagon 后端获得了大量 FlashAttention 和 DSV4_HC_COMB 优化。同时，Qwen4 MTP 的 eh_proj 计算已合并（PR #33702），Qwen4-35B-A3B 上 **Prefill 吞吐量提升 9-10%**。

---

## 版本发布与破坏性变更

| 变更 | 详情 | 链接 |
|--------|---------|------|
| **v1.1.1 发布** | Decision-model 批处理 API 重构为 pool spans + attention scopes；`llama-server` 内置 shell 支持后台任务；新增 Qwen4-35B-A3B、Amazon-FMR/Ergo、clef-omni、Apertus v1.5、MiniCPM5 MoE 支持 | [#33741](https://github.com/ggml-org/llama.cpp/pull/33741) |
| 移除服务端旧版 `mmproj_model` 加载方式 | 废弃基于事件的多模态投影模型加载路径 | [b12991](https://github.com/ggml-org/llama.cpp/commit/b12991) |
| MTP draft context pipeline parallelism 禁用 | 避免 layer-parallel 场景下不必要的缓冲区分配（2-GPU 配置约节省 170 MiB） | [#33767](https://github.com/ggml-org/llama.cpp/pull/33767) |
| Media marking 改为 jinja bitmask 方式 | `get_media_marker(use_global: true|false)` 重构，用于多模态模板 | [b13000](https://github.com/ggml-org/llama.cpp/commit/b13000) |

---

## 新模型与硬件支持

| 类别 | 项目 |
|----------|-------|
| **新模型** | Qwen4-35B-A3B、Amazon-FMR/Ergo (1.1T MoE)、clef-omni、Apertus v1.5 text、MiniCPM5 MoE、Llama-Guard-4-12B（全-RoPE 布局已修复） |
| **OpenVINO 后端** | Q2_0 量化、Bonsai 2 支持、NPU host gather 默认可用；Nemotron Lightning 与 LFM3 文本推理支持 | [#33702](https://github.com/ggml-org/llama.cpp/pull/33702) |
| **Hexagon 后端** | DSV4_HC_COMB 算子（带 DMA pipeline）；FlashAttention 优化；W8A8 有符号矩阵使用 `hmx_qf32_to_i32_zp128 + xor 0x80` 重缩放 |
| **FreeTPU 后端** | 初始 `ggml-freetpu` 后端已合并（目前仅支持 F32 MUL_MAT；量化支持后续跟进） | [#33715](https://github.com/ggml-org/llama.cpp/pull/33715) |
| **CPU** | F8_E4M3 × F32 点积的 SVE gather 路径；f8_e4m3 拆分为通用 + 架构专用 kernel | [#33516](https://github.com/ggml-org/llama.cpp/pull/33516), [#33714](https://github.com/ggml-org/llama.cpp/pull/33714) |
| **Vulkan** | Flash Attention flip shader 针对 RDNA3/4 大 ubatch 调优 | [b12994](https://github.com/ggml-org/llama.cpp/commit/b12994) |
| **OpenCL** | f16 fill kernel（有助于 Qwen4-35B-A3B-UD-Q4_K_XL 启用 FA）；Adreno 850 上 dp4a MoE GEMM | [#33678](https://github.com/ggml-org/llama.cpp/pull/33678), [#30181](https://github.com/ggml-org/llama.cpp/pull/30181) |

---

## 性能与优化

| 领域 | 工作 | 效果 |
|------|------|--------|
| **Qwen4 MTP prefill** | 将 eh_proj 合并为单次 matmul，跨所有 streams 和 tokens | 启用 MTP 的 Qwen4-35B-A3B **Prefill 速度提升 9-10%** |
| **Hexagon HVX** | DSV4_HC_COMB 算子；FP16 GLU epilogue；`hmx_qf32_to_i32_zp128` 有符号矩阵重缩放；L1D 中 32×64 W8A8 1g/2g GLU tile 优化 | 高通 Hexagon 设备吞吐量提升 |
| **Vulkan RDNA3/4** | Flash Attention flip shader 针对大 ubatch 调优 | AMD RDNA3/4 GPU 吞吐量改善 |
| **llama-bench** | 可选的 RAPL 功耗/功率遥测（`-e`, `--energy`） | Linux 平台功耗测量，便于移动/嵌入式性能分析 | [#31872](https://github.com/ggml-org/llama.cpp/pull/31872) |
| **ggml-cpu 内存** | Linux 上报告 `MemAvailable` 而非总内存 | UMA 系统（AMD AI Max+ 395、NVIDIA DGX Spark）内存报告更准确 | [#33755](https://github.com/ggml-org/llama.cpp/pull/33755) |
| **Sampling (CPU)** | 全词表候选惩罚避免哈希查找 | 使用 repetition/presence penalty 时 token 生成速度更快 | [#33509](https://github.com/ggml-org/llama.cpp/pull/33509) |
| **SYCL MUL_MAT** | MUL_MAT 和 MUL_MAT_ID 支持权重缩放 | Intel Xe 平台上带缩放的 expert 路由 | [#33385](https://github.com/ggml-org/llama.cpp/pull/33385) |

---

## 稳定性与性能回退

| 严重程度 | 问题 | 状态 | 链接 |
|----------|-------|--------|------|
| 🔴 **高** | **SYCL 内存溢出**：Arc B580 上 `--fit` 未计算完整内存使用量，导致运行时溢出 | 进行中，24 条评论 | [#27595](https://github.com/ggml-org/llama.cpp/issues/27595) |
| 🔴 **高** | **CUDA 非法内存访问**：Qwen4-35B-A3B 上 `draft-mtp` depth ≥ 2 时触发（MTP replay 路径） | 进行中，6 条评论 | [#33673](https://github.com/ggml-org/llama.cpp/issues/33673) |
| 🟡 **中** | **Vulkan 设备丢失**：RX 6900 XT (Vulkan0) | 进行中，7 条评论，12 👍 | [#27076](https://github.com/ggml-org/llama.cpp/issues/27076) |
| 🟡 **中** | **qwen4exp + draft-mtp abort**：`llm_graph_input_kpool::set_input` 中 `GGML_ASSERT(buffer)` 失败 | 进行中，7 条评论 | [#30860](https://github.com/ggml-org/llama.cpp/issues/30860) |
| 🟡 **中** | **AMD CDNA2 编译失败**：MI210 (gfx90a) | 进行中，11 条评论 | [#30869](https://github.com/ggml-org/llama.cpp/issues/30869) |
| 🟡 **中** | **Vulkan RDNA2 FlashAttention 瓶颈**：大上下文 attention 严格 shmem 限制下严重减速 | 进行中，4 条评论 | [#30832](https://github.com/ggml-org/llama.cpp/issues/30832) |
| 🟡 **中** | **Gemma4 解码 ~5% 性能回退**：Arc B580 (Vulkan) 自 #29622 起 | 已沉寂，4 条评论 | [#30018](https://github.com/ggml-org/llama.cpp/issues/30018) |
| 🟢 **低** | **Metal prompt 处理 ~3% 变慢**：启用 `draft-dflash2` 自 #30139 起 | 已修复关闭 | [#33399](https://github.com/ggml-org/llama.cpp/issues/33399) |
| 🟢 **低** | **Lazy-mode 回归**：Vulkan AMD iGPU 上 qwen4exp 的 pp512 自动减半 | 已关闭 | [#28160](https://github.com/ggml-org/llama.cpp/issues/28160) |
| 🟢 **低** | **RPC DeepSeek V4 损坏**：两个 RPC worker 长提示词后损坏 | 已修复关闭 | [#30794](https://github.com/ggml-org/llama.cpp/issues/30794) |

---

## 对应用开发者的建议

1. **Qwen4-35B-A3B 已可在 llama.cpp 中投入生产。** v1.1.1 版本正式支持该 MoE 架构。如果配合投机解码（MTP）使用，中途合并的 eh_proj 优化（PR #33702）预计在下个版本带来约 10% 的 Prefill 吞吐量提升。

2. **Hexagon 后端正在加速。** 如果你面向高通 Snapdragon/NXP SoC，DSV4_HC_COMB 和 FlashAttention 优化应该会带来显著的延迟改善。团队正在积极调优 HVX 到标量转换以及 ddr_spad 使用。

3. **警惕 AMD RDNA2 上的 Vulkan 回归。** FlashAttention shmem 限制问题（#30832）在 RX 6600 XT 级别硬件的大上下文模型上会造成严重减速。如果你在 RDNA2 上运行，请保持使用 #30832 之前的版本直到修复发布。

4. **Intel Arc 上的 SYCL 用户：目前请避免使用 `--fit`。** 内存计算 bug（#27595）正在积极讨论中（24 条评论）但尚未确认。如果你使用 SYCL 在 Arc B580 上运行，请密切监控内存使用。

5. **OpenVINO/NPU 的新量化选项。** Q2_0 现在已在 OpenVINO 上支持，NPU host gather 默认可用。如果你面向 Intel NPU 或较旧的集成显卡，低比特量化现在更加可行。

6. **llama-server 支持后台 shell 任务。** 新的 `--shell` 后台任务功能使得更复杂的服务端工具集成无需阻塞推理槽位。

7. **llama-bench 现在可以追踪能耗。** 如果你正在优化电池供电或嵌入式部署，使用 `llama-bench -e` 来关联吞吐量与实际插座功率消耗。

---

*本报告基于 github.com/ggml-org/llama.cpp 2026-12-05 的活动数据生成。*

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese while preserving the Markdown structure exactly and using natural technical Chinese. Let me translate this carefully, maintaining all formatting, links, and technical terminology.

Key points to remember:
1. Keep URLs, link targets, code spans, code blocks, numbers and dates verbatim
2. Keep project names, repository slugs, usernames, version tags, file paths and API/config identifiers in their original form
3. Issue/PR references like #12345 and their link text stay as-is
4. Use natural technical Chinese
5. Preserve all Markdown structure exactly
6. Output ONLY the translation, no preamble

Let me translate section by section:
</think>


# Ollama 每日简报 — 2026-12-05

## 今日要点

今天的 Ollama 活动主要围绕 Qwen 4 模型在 MLX 运行时的稳定性问题以及 OpenAI 兼容端点的持续修复。`qwen4:35b-a3b` 在苹果芯片上的多次 panic 和崩溃，以及 macOS 上嵌入端点的回归问题，是生产部署中最紧迫的议题。与此同时，MLX 运行时批量草稿生成（#19769）和停止序列处理（#20051）的 PR 表明并发请求吞吐量即将迎来改进。

---

## 版本发布与破坏性变更

**过去 24 小时内无新版本发布。** 当前稳定版本系列仍为 **0.40.x**。

| 项目 | 详情 | 链接 |
|------|------|------|
| 回归问题（待解决） | macOS 上 `/api/embed` 在长文本输入时崩溃，`qwen3-embedding:0.6b`，自 0.30.6 起（从 0.24.0 回归） | [#16582](https://github.com/ollama/ollama/issues/16582) |
| 回归问题（待解决） | 0.40.19 上 `embeddinggemma` 加载失败：张量数量错误（预期 316，实际 314） | [#20129](https://github.com/ollama/ollama/issues/20129) |
| 回归问题（待解决） | Windows/ROCm 0.40.18 上 JSON schema 请求中途失败，返回空 HTTP 200 | [#19918](https://github.com/ollama/ollama/issues/19918) |
| 回归问题（待解决） | macOS Metal 上短纯文本 `/api/chat` 请求时运行时代码堆内存无限增长 | [#20153](https://github.com/ollama/ollama/issues/20153) |

**注意：** #16582、#20129 和 #19918 目前尚无关联的修复 PR。

---

## 新模型与硬件支持

| 模型 / 硬件 | 状态 | 说明 | 链接 |
|-----------------|--------|-------|------|
| **Qwen 4 (qwen4:35b-a3b)** | 运行时问题待解决 | MLX 上存在 PLE 查询 panic、M2 在 2048 tokens 后崩溃、宿主机内存统计错误 | [#20175](https://github.com/ollama/ollama/issues/20175), [#20173](https://github.com/ollama/ollama/issues/20173), [#20177](https://github.com/ollama/ollama/issues/20177) |
| **Qwen 3.5 + YaRN** | 回归问题已提交 | 用户请求降级到旧版模型修订版；YaRN 在 0.40.15+ 中现已强制启用 | [#20134](https://github.com/ollama/ollama/issues/20134) |
| **AMD Ryzen NPU** | 功能请求（147 个 👍） | 长期需求，Linux 和 Windows NPU 支持；上游驱动已存在 | [#5186](https://github.com/ollama/ollama/issues/5186) |
| **Inkling 2 Mini** | 回归问题 | 在 16 GB 显存的 GPU 上加载失败：DFlash 草稿模型和视觉投影器未被纳入内存适配计算 | [#20166](https://github.com/ollama/ollama/issues/20166) |
| **MLX 量化变体 (nvfp4)** | 32 GB Mac 上加载失败 | 运行时将宿主机端 PLE 表计入显存，错误拒绝有效加载 | [#20177](https://github.com/ollama/ollama/issues/20177) |

---

## 性能与优化

### 已合并上线

| PR | 描述 | 影响 |
|----|-------------|--------|
| [#20127](https://github.com/ollama/ollama/pull/20127) | Inkling 2 Mini 在 Metal 上的加速 — 折叠卷积、专家解码调优、4 位评分通道 | Metal 上吞吐量显著提升 |
| [#19745](https://github.com/ollama/ollama/pull/19745) | 持久化非活跃对话缓存（MLX） | 内存回收后更快的热重启 |
| [#20076](https://github.com/ollama/ollama/pull/20076) | 新增 `OLLAMA_MLX_CACHE_LIMIT` 环境变量用于 prompt/前缀缓存控制 | 有界内存占用；可选细粒度控制 |
| [#20157](https://github.com/ollama/ollama/pull/20157) | EmbeddingGemma 2：修复图片 280 token 预算限制 | 与参考实现对齐 |
| [#16882](https://github.com/ollama/ollama/pull/16882) | 动态扩展嵌入批次以处理长输入 | 解决大批量嵌入请求时的 OOM 问题 |

### 进行中（开放 PR）

| PR | 描述 | 目标收益 |
|----|-------------|----------------|
| [#19769](https://github.com/ollama/ollama/pull/19769) | MLX 运行时：批量草稿生成 + 循环回放（DFlash2、MTP、DSpark） | 提升并发请求吞吐量 |
| [#20051](https://github.com/ollama/ollama/pull/20051) | MLX 运行时：正确响应停止序列 | 正确的生成终止行为 |
| [#20188](https://github.com/ollama/ollama/pull/20188) | 将 `num_thread` 上限设为 CPU 核心数 | 防止单请求耗尽线程资源 |
| [#20187](https://github.com/ollama/ollama/pull/20187) | Qwen 4 35B-A3B 在 16 GB CUDA 上启用 `draft_num_predict 2`：代码场景 +27%、聊天场景 +13%（对比关闭 MTP） | 受限显存下的实测吞吐量提升 |

---

## 稳定性与回归问题

按生产部署优先级排序：

| 严重程度 | 问题 | 详情 | 有修复 PR？ |
|----------|-------|---------|-----------|
| **严重** | MLX 运行时 PLE 查询 panic | `qwen4:35b-a3b` 在 prompt 处理期间因 PLE 行 ID 越界而 panic | 无 |
| **严重** | 运行时代码堆内存无限增长 | macOS Metal：短文本聊天请求持续增长直到触发交换；内存未回收 | 无 |
| **高** | macOS 上嵌入端点崩溃 | macOS Metal 上 `qwen3-embedding:0.6b` 的长文本 `/api/embed` 请求使 `llama-server` 崩溃，0.30.6+ | 无 |
| **高** | M2 在上下文超出预算后崩溃 | `qwen4:35b-a3b-nvfp4` 在上下文超过 2048 tokens 时 Metal 编译器在 `indexed_block_attention_mma` 上中止 | 无 |
| **高** | `embeddinggemma` 张量不匹配 | 0.40.19 上加载失败，张量数量错误 | 无 |
| **中** | JSON schema 回归（Windows/ROCm） | 0.40.18+ 上请求中途失败，返回空 HTTP 200 | 无 |
| **中** | Cloud prompt 缓存失效 | Ollama Cloud 上并发会话的缓存未命中间歇性发生 | 无 |
| **低** | `ollama ps` 低报 CPU 内存 | 存在多个 `CPU_Mapped` 缓冲区时，`ollama ps` 报告偏低 | 无（仅涉及报告） |

---

## 对应用开发者的启示

1. **今日暂勿在苹果芯片上使用 `qwen4:35b-a3b`** — MLX 运行时存在活跃的 panic 和崩溃问题。若需在 Mac 上使用 Qwen 4，请等待针对 PLE 查询 panic（#20175）和 Metal 编译器中止（#20173）的修复。

2. **macOS 上的嵌入端点尚不稳定** — 若在 macOS Metal 上使用嵌入模型配合 `/api/embed`，在升级至 0.24.0 以上版本前请充分测试。#16582 中的回归问题仍未解决。

3. **监控 Metal 聊天工作负载的内存使用** — 代码堆无限增长问题（#20153）意味着 macOS 上长期运行的聊天服务最终将触发交换。建议实现周期性的运行时重启或监控 `ollama ps` 的内存增长趋势。

4. **OpenAI 兼容的 `/v1/responses` 端点修复已在推进中** — PR #20184 和 #20182 修复了工具调用和推理流中的文本丢失问题。若你正在使用 Responses API 配合会输出思考过程或调用工具的模型，这些修复是必要的。

5. **`OLLAMA_MLX_CACHE_LIMIT` 环境变量现已可用** — 若在 macOS 上同时运行 MLX 工作负载和其他内存密集型应用，请设置此变量以限制 prompt 缓存，防止 OOM 情况。

6. **显存受限时考虑使用 CUDA 运行 `qwen4:35b-a3b`** — 在 16 GB 显存的卡上，`draft_num_predict 2` 配置可带来可观的性能提升，且当前构建下模型可将专家卸载到 RAM，Windows 上运行良好。

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to translate it while preserving the Markdown structure, keeping technical terms and references as-is, and using natural technical Chinese register.

Let me translate this carefully, maintaining all the formatting, tables, and structure.
</think>


# LiteLLM 每日简报 — 2026-12-05

## 1. 今日要点

LiteLLM 今日发布了两个稳定版本（v1.112.2、LTS v1.108.25）以及一个 RC 版本（v1.113.0-rc.2），涉及 token 计数、供应商路由和 MCP 网关的修复均已合入。今天最值得关注的回归问题是 **vLLM 流式响应指标丢失 bug**（issue #56372，OPEN），即启用流式响应时，vLLM 的 `--enable-per-request-metrics` 会静默丢弃每个请求的性能数据，导致可观测性不完整。积极的一面是，影响 Gemini 工具调用签名和 embedding 预检的两个长期 token 计数器 bug 已通过 PR #55659/#56178 和 #54477/#56183 关闭。

---

## 2. 版本发布与破坏性变更

| 版本 | 类型 | 说明 |
|------|------|------|
| [v1.113.0-rc.2](https://github.com/BerriAI/litellm/releases/tag/v1.113.0-rc.2) | RC | 下一功能版本；请参阅发布说明进行 cosign 验证 |
| [v1.112.2](https://github.com/BerriAI/litellm/releases/tag/v1.112.2) | 稳定版 | 补丁版本；请进行 cosign 验证 |
| [v1.108.25](https://github.com/BerriAI/litellm/releases/tag/v1.108.25) | LTS | 最新 LTS 标签；拉取 `ghcr.io/berriai/litellm:lts` |

**⚠️ 破坏性变更 / 不兼容变更（PR #56317）：** 当 `metadata` 不存在时，`x-litellm-tags` 请求头中的标签现在会与 `/v1/messages` 和 `/v1/responses` 路由中 body 级别的标签合并。之前请求头中的标签会被静默丢弃，导致路由、消费日志和标签使用丢失该数据。依赖旧有静默丢弃行为的客户端应审查其标签传播逻辑。

**迁移说明：** `x-litellm-tags` 请求头合并行为现在与聊天补全的现有行为一致。无需更改配置，但请验证下游标签消费者是否存在重复计数的情况。

---

## 3. 新模型与硬件支持

| 新增项 | 详情 |
|--------|------|
| **Cloudflare Workers AI 图像生成** | Flux 和 Leonardo 系列模型现已通过 `POST /v1/images/generations` 访问，模型路径为 `cloudflare/@cf/black-forest-labs/flux-1-schnell`（PR [#55828](https://github.com/BerriAI/litellm/pull/55828)，已关闭）。 |
| **Mistral `model_length` finish_reason** | LiteLLM 现已正确映射 Mistral 的 `finish_reason: "model_length"`，不再错误地别名化为 `"stop"`（issue [#55758](https://github.com/BerriAI/litellm/issues/55758)，已关闭）。这会影响上下文窗口耗尽时的截断检测和可观测性。 |
| **Fal.ai 直通路由** | 集成测试已更新，为队列结算测试中的 `/fal_ai` 授权（PR [#56408](https://github.com/BerriAI/litellm/pull/56408)，OPEN）。完整直连支持正在趋于稳定。 |

---

## 4. 性能与优化

| 领域 | 变更 | 影响 |
|------|------|------|
| **消费日志索引** | PR [#56230](https://github.com/BerriAI/litellm/pull/56230) 为消费日志添加了 `(user, start_time)` 复合索引，在启动后后台构建。 | 大幅加速预算时间窗口查询和按用户过滤的日志分页；消除按用户查询消费记录时的全表扫描。 |
| **Token 计数 — embedding 预检** | PR [#56183](https://github.com/BerriAI/litellm/pull/56183) 对 embedding token 进行计数时不引入聊天格式的开销。PR [#54477](https://github.com/BerriAI/litellm/pull/54477) 修复了分词边界问题（此前每 1024 字符会在单词中间错误切分）。 | 恰好达到 `max_input_tokens` 限制的 embedding 输入（例如 `text-embedding-3-small` 的 8192 token）不再被错误拒绝。此前会多计 4–115 个 token。 |
| **Token 计数 — Gemini tool_call_id** | PRs [#55659](https://github.com/BerriAI/litellm/pull/55659) 和 [#56178](https://github.com/BerriAI/litellm/pull/56178) 在计数前去除 `__thought__<base64>` 签名。 | 启用 `enable_pre_call_checks: true` 时，符合模型上下文限制的 Gemini 工具调用对话现在可以正常完成。 |
| **提示压缩** | PR [#56234](https://github.com/BerriAI/litellm/pull/56234)（#56004 的内部拷贝）现在将单行消息和大型工具结果截断至压缩目标大小，而非直接透传。 | 启用压缩后，最小化 JSON 工具结果和长单行消息不再超出目标大小预算。 |
| **类型检查规范化** | PR [#56008](https://github.com/BerriAI/litellm/pull/56008) 清除了约 60 处跨 24 个文件的 pyright `Any` 错误。 | 提升了代理和 Python 客户端中类型相关 bug 的发现能力。 |
| **成本路由重构** | PRs [#56393](https://github.com/BerriAI/litellm/pull/56393)、[#56403](https://github.com/BerriAI/litellm/pull/56403)、[#56405](https://github.com/BerriAI/litellm/pull/56405) 通过专用路由分发 A2A、MCP 和 Search 调用类型的 `completion_cost`。 | 内部重组；对最终用户无计费变更，但为每种调用类型的成本扩展性奠定基础。 |

---

## 5. 稳定性与回归问题

按预期用户影响排序：

### 🔴 高严重性（OPEN，未修复）

| 问题 | 描述 | 链接 |
|------|------|------|
| vLLM 流式响应指标丢失 | 使用 vLLM 的 `--enable-per-request-metrics` 时，非流式响应中会保留原生 `metrics` 对象，但 **在流式 Chat Completions 中会被静默丢弃**。依赖每个请求 vLLM 指标的监控流水线将收到不完整的数据。 | [#56372](https://github.com/BerriAI/litellm/issues/56372) |
| Inkling-2-Mini TTFT 回归 | 通过 LiteLLM 调用 `Inkling-2-Mini` TTFT 为 45–55 秒，而直连 Strata WebGUI 低于 5 秒。可能是提示词格式化或路由延迟问题。 | [#55154](https://github.com/BerriAI/litellm/issues/55154) |
| Vertex AI 提示缓存效果不佳 | 通过 `vertex_ai/` 模型路由的 Claude Code 流量缓存命中率低于等效的 `bedrock/converse/` 部署。两个平台的缓存写入均成功，但 Vertex 的读取效果更差。 | [#56268](https://github.com/BerriAI/litellm/issues/56268) |

### 🟡 中等严重性（OPEN 或近期关闭）

| 问题 | 描述 | 链接 |
|------|------|------|
| MCP 工具搜索 500 错误 | 以 form-encoded 方式发送请求体（例如 `curl -d`）时，`GET /mcp-rest/tools/list` 返回 500 "Stream consumed"，应返回 415。修复 PR [#56398](https://github.com/BerriAI/litellm/pull/56398) 处于 OPEN 状态。 | [#54411](https://github.com/BerriAI/litellm/issues/54411) |
| Vertex Claude 的 `/v1/messages` — 工具循环时缓存未命中 | LiteLLM 在 Vertex `/v1/messages` 路由中将 `messages` 发送在 `system`/`tools` 之前，导致多轮工具调用对话的提示缓存未命中。 | [#50070](https://github.com/BerriAI/litellm/issues/50070) |
| Bedrock Mantle temperature 未被丢弃 | 尽管 `drop_params: true`，`temperature` 仍被转发至 Bedrock Mantle，导致 Daybreak Blue 返回 HTTP 400。 | [#53959](https://github.com/BerriAI/litellm/issues/53959) |
| Mistral Vibe Allowance 绕过 | 在 Mistral 2026-12-01 策略变更后，直通端点导致 10 倍计费，因为 LiteLLM 的测试框架不符合 Vibe Allowance 的资格要求。 | [#56342](https://github.com/BerriAI/litellm/issues/56342) |
| OpenTelemetry 对非 dict 响应调用 `.get()` | `set_attributes` 在 `DecisionsResponse`、`MCP CallToolResult` 和列表对象上调用 `.get()` 而不检查支持情况，导致追踪 enrichment 失败。 | [#48719](https://github.com/BerriAI/litellm/issues/48719) |
| 最低延迟路由：tpm=0 被视为无限制 | `or` 链中的零值 TPM/RPM 被视为"无限制"而非"已禁用"，导致路由决策错误。 | [#39744](https://github.com/BerriAI/litellm/issues/39744) |

### 🟢 已修复 / 已关闭（值得注意）

| 问题 | 修复 | 链接 |
|------|------|------|
| DecisionsResponse 脱敏后被替换为 dict | 脱敏操作现在保留原有类型；此前回调收到的是 `{'text': 'redacted-by-litellm'}` 作为 DecisionsResponse 的替代，而正确的行为是返回一个脱敏后的 ModelResponse 对象。 | [#55987](https://github.com/BerriAI/litellm/issues/55987) |
| LoggingWorker 事件循环切换导致任务滞留 | Worker 任务和队列现在在生成新事件循环前被正确取消；防止了多线程 Worker 池中的任务滞留问题。 | [#36548](https://github.com/BerriAI/litellm/issues/36548) |
| Anthropic clear_thinking edit 导致拒绝 | 当 LiteLLM 禁用扩展思考时，现在也会同时丢弃上下文管理 edit；此前 Anthropic 会因 edit 返回 400，触发坏思考重试循环。 | PR [#55928](https://github.com/BerriAI/litellm/pull/55928) |
| generateContent 路由的护栏绕过 | 自 v1.110.0 起，Google `generateContent` 路由的非流式响应跳过了 post-call 护栏检查；PR [#55732](https://github.com/BerriAI/litellm/pull/55732) 恢复了检查。 | [#55732](https://github.com/BerriAI/litellm/pull/55732) |
| Gemini cachedContents.create 计费为 $0 | `cachedContents.create` 之前未被追踪；现在从 `usageMetadata.totalTokenCount` 计价。 | PR [#56399](https://github.com/BerriAI/litellm/pull/56399) |
| 流式断开连接 → Pod NotReady | 禁用 token 计数器后仍会在上游 SSE 断开连接时运行同步 chunk 组装，导致 kubelet readiness 探测超时。 | [#54819](https://github.com/BerriAI/litellm/issues/54819) |

---

## 6. 对应用开发者的影响

**如果你在生产环境中运行 LiteLLM：**

1. **审查 vLLM 流式响应的可观测性** — 如果你在 vLLM 后端使用 `--enable-per-request-metrics` 且依赖流式响应中的每个请求指标，这些指标目前会丢失。请关注 [#56372](https://github.com/BerriAI/litellm/issues/56372) 以获取修复，并在修复上线前将对指标敏感的工作负载回退到非流式补全。

2. **Embedding 预检现已准确** — 如果你曾对 embedding 输入被错误拒绝（特别是在 token 限制附近）添加过临时处理手段，可以移除它们。v1.112.2+ 配合 PRs [#54477](https://github.com/BerriAI/litellm/pull/54477) 和 [#56183](https://github.com/BerriAI/litellm/pull/56183) 已修复计数逻辑。

3. **MCP 工具调用路由：使用正确的 Content-Type** — `POST /mcp-rest/tools/call` 必须接收 `Content-Type: application/json`。发送 form-encoded 请求体（使用 `curl -d` 时很常见）在 PR [#56398](https://github.com/BerriAI/litellm/pull/56398) 合入前会返回 500。请更新工具链中相关的 curl 调用示例。

4. **注意 `/v1/messages` 和 `/v1/responses` 的标签路由** — 如果你使用 `x-litellm-tags` 请求头进行路由、消费归属或基于标签的访问控制，这些标签现在会正确传播到 Messages 和 Responses 端点。请确认下游系统若此前在为静默丢弃打补丁，是否会出现标签重复计数。

5. **启用预检的 Gemini 工具调用对话** — 如果你在 Gemini 工具调用模型上使用 `enable_pre_call_checks: true`，符合上下文窗口限制的多轮对话不再被错误拒绝。请升级 LiteLLM 以获得此修复。

6. **考虑升级到 v1.112.2** — LTS 跟踪版本为 v1.108.25，但如果你需要 embedding/Gemini token 计数器和标签请求头合并的修复，v1.112.2 是应该瞄定的稳定版本。

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

<think>The user wants me to translate an English technical report/digest about Unsloth AI into Simplified Chinese. I need to:

1. Output ONLY the translation - no preamble, no explanation, no markdown fences
2. Preserve the Markdown structure exactly
3. Keep URLs, link targets, code spans, numbers, dates verbatim
4. Keep project names, repository slugs, usernames, version tags, file paths, API/config identifiers in original form
5. Use natural technical Chinese appropriate for a Chinese developer newsletter

Let me translate section by section:

Title: "Unsloth Digest — 2026-12-05" → "Unsloth Digest — 2026-12-05" (keep date as-is, but the whole title could stay)

Let me go through carefully:

---

# Unsloth Digest — 2026-12-05

# Unsloth 每日简报 — 2026-12-05

## 1. Today's Highlights

## 一、本日要闻

Unsloth shipped **v0.1.928–0.1.929-beta** bringing **Qwen4 35B-A3B** into general availability — a 35B MoE (3B active) model with vision and 1M context that runs locally at ~9.3 GB VRAM via Dynamic GGUFs. On the bug front, two high-impact issues landed simultaneously: long-chat prefill is being re-worked across multiple PRs (#9037, #21522, #21523) and a Windows GPU-offload regression causing Qwen4 to re-read the entire chat on every turn now has a fix in review (#21354).

Unsloth 发布了 **v0.1.928–0.1.929-beta**，**Qwen4 35B-A3B** 正式发布——这是一款 35B MoE 模型（激活参数 3B），具备视觉能力与 1M 上下文，可通过 Dynamic GGUFs 在本地运行，VRAM 占用约 9.3 GB。

On the bug front, two high-impact issues landed simultaneously: long-chat prefill is being re-worked across multiple PRs (#9037, #21522, #21523) and a Windows GPU-offload regression causing Qwen4 to re-read the entire chat on every turn now has a fix in review (#21354).

Bug 方面有两个高影响力问题同时出现：长对话 prefill 问题正在通过多个 PR（#9037、#21522、#21523）重新处理；Windows GPU 卸载回归导致 Qwen4 每次回复都重新读取整个对话，现已有修复方案在 review 中（#21354）。

---

## 2. Releases & Breaking Changes

## 二、版本发布与破坏性变更

| Version | Summary | Ref |
|---------|---------|-----|
| **v0.1.929-beta** | Qwen4 35B-A3B GA; LoRA training on GGUFs; two new inference engines | [Release](https://github.com/unslothai/unsloth/releases) |
| **v0.1.928-beta** | Qwen4 35B-A3B preview (same feature set as .929) | [Release](https://github.com/unslothai/unsloth/releases) |

| 版本 | 变更摘要 | 参考链接 |
|----------|-------|------|
| **v0.1.929-beta** | Qwen4 35B-A3B 正式版；支持在 GGUF 上进行 LoRA 训练；新增两个推理引擎 | [Release](https://github.com/unslothai/unsloth/releases) |
| **v0.1.928-beta** | Qwen4 35B-A3B 预览版（功能集与 .929 相同） | [Release](https://github.com/unslothai/unsloth/releases) |

---

I'm translating the technical digest about Unsloth v0.1.928-0.1.929-beta releases, focusing on the Qwen4 35B-A3B model features, bug fixes, and version changes. The translation maintains the original structure and technical terminology while converting to Simplified Chinese. 版本 0.1.928-beta 的变更日志显示 Qwen4 35B-A3B 的功能集与正式版保持一致，同时记录了新推理引擎的添加。

在模型与硬件支持方面，Qwen4 35B-A3B 作为一款混合专家模型具备视觉和多模态能力，支持百万级上下文窗口，可通过动态 GGUF 量化在消费级 GPU 上运行，显存需求约为 9.3 GB。

现在新增了对 macOS 原生推理引擎的扩展支持，引入了 oMLX 和 Splash 等新选项，同时在特定 AMD 显卡上进行了兼容性优化，包括对 Radeon AI PRO R9700 的修复和 Windows 平台上的新支持。

性能方面取得了显著进展，特别是在 Windows 平台上通过上下文检查点缓存机制解决了长时间对话中的预填充问题，使得响应延迟大幅下降。

现在处理工具调用结果时能够保持缓存的键值前缀，通过压缩工具参数避免了重复处理大量 token，同时在图像生成模型中优化了文本编码器的资源管理，通过将编码器卸载到 GPU 上，使得更大规模的模型能够在有限的显存中运行。

此外，ROCm 相关的 torch 配置现在被持久化保存，消除了在混合 NVIDIA 和 AMD 环境中重复安装 torch 的需要，修复了批处理和单独编码时嵌入向量的不一致问题。

在处理上下文扩展时，需要确保训练好的 RoPE 缩放因子在序列长度超过最大位置嵌入时不至于退化。

稳定性方面发现了多个问题需要处理。长对话场景下模型重载后会重新进行完整的预填充，且 KV 缓存槽只在空闲自动卸载时被保存，存在高严重性风险。

AMD 显卡驱动版本不兼容导致 Qwen4-35B-A3B GGUF 在热身阶段挂起，虽然在较新的驱动版本上正常运行。动态系统提示如时间变量会频繁改变提示头内容，破坏了 llama-server 的前缀缓存机制，导致每次都重新处理整个对话。推理模式下调用 MCP 工具时会被禁用，部分配置下 Qwen4 无法正常启动。

llama.cpp Vulkan 编译版本在加载特定 GGUF 文件时出现崩溃问题，内存访问工具在推理过程中行为异常。Gemini 3 模型虽然启用了惩罚参数但无效，GGUF 模型在处理复杂 JSON 工具模式时懒加载失败，Linux 安装程序错误地选择了 cargo 安装的 uv 二进制文件。

对于应用开发者来说，Qwen4 已可在本地部署。

35B-A3B MoE 通过动态 GGUFs 能在 9.3 GB 显存下运行，适合消费级 GPU。不过在 Windows 上使用完整 GPU 卸载时，由于当前版本每次回复都重新读取整个对话，需要等待 #21354 修复。提示词缓存在动态系统提示下容易失效，比如 `{{$time}}` 这类变量每秒都会刷新缓存。

长时间对话中模型重载会触发昂贵的重新预填充，如果启用了空闲超时的自动卸载功能，在长会话中会出现延迟问题。多轮 agent 循环需要特别注意这些问题。

工具调用工作流也在不断改进中。针对工具结果压缩和 MCP 懒加载的修复措施正在解决 token 重新处理的症状问题。对于重度依赖工具调用的 agent 系统，应该持续关注后续版本更新。macOS 上的推理引擎选项在逐步扩展。

oMLX/Splash 功能请求的出现表明 Apple Silicon 上对非 llama.cpp 推理的需求在增长。同时安装程序的鲁棒性也在改善，uv 检测修复和 ROCm-torch 持久化功能减少了在混合或非标准 Python 环境中的静默失败问题。

这份摘要是根据 2026-12-05 的 GitHub 数据生成的。

所有链接的问题/PR 都反映了当天的情况。

现在需要验证 Markdown 表格格式是否保持一致。表格标题行使用 `|---------|---------|---------|` 格式，但第二行包含了对齐说明。Markdown 解析器通常能识别这种语法，保持表格结构清晰。

确保标题层级正确：文档标题使用 `#`，主要章节用 `##`，表格标题行用 `|` 分隔。第三级标题仅在第五部分的子列表中出现过一次。继续检查其他表格的一致性...

第四部分有三个表格，都遵循相同的格式规范。性能与优化表格中的第四项"Qwen-Image-2.1 text encoder residency"需要确认列宽设置是否统一。稳定性与回归问题表格包含两行数据，格式正确。最后一项表格也已验证完毕。

现在需要完成第五部分的最后一部分。内容涵盖了macOS推理选项的扩展，oMLX/Splash功能请求的出现表明Apple Silicon平台上非llama.cpp推理方案的需求在增长。Unsloth Studio的引擎生态系统正在不断丰富。

同时，Unsloth在安装程序鲁棒性方面持续改进，uv检测修复和ROCm-torch持久化机制减少了在混合或非标准Python环境中出现静默失败的可能性。这对向多样化开发者机器发布Unsloth产品的团队尤为重要。

摘要基于2026年12月5日的GitHub数据生成，所有问题/PR链接都反映当天活动情况。检查标题格式一致性时，注意到"Today's Highlights"应使用"一、本日要闻"的标准中文格式，"Releases & Breaking Changes"应为"二、版本发布与破坏性变更"，"New Model & Hardware Support"需调整为"三、新模型与硬件支持"，"Performance & Optimization"应为"四、性能与优化"，以保持整体格式统一。

继续处理剩余标题："Stability & Regressions"对应"五、稳定性与回归问题"，"What This Means for Application Developers"对应"六、对应用开发者的启示"，最后是"Disclaimer"对应"免责声明"。确认所有格式后即可输出最终版本。
</think>


# Unsloth 每日简报 — 2026-12-05

## 一、本日要闻

Unsloth 发布了 **v0.1.928–0.1.929-beta**，**Qwen4 35B-A3B** 正式开放——这是一款 35B MoE 模型（激活参数 3B），具备视觉能力与 1M 上下文，可通过 Dynamic GGUFs 在本地运行，VRAM 占用约 9.3 GB。Bug 方面有两个高影响力问题同时出现：长对话 prefill 问题正在通过多个 PR（#9037、#21522、#21523）重新处理；Windows GPU 卸载回归导致 Qwen4 每次回复都重新读取整个对话，现已有修复方案在 review 中（#21354）。

---

## 二、版本发布与破坏性变更

| 版本 | 变更摘要 | 参考链接 |
|---------|---------|-----|
| **v0.1.929-beta** | Qwen4 35B-A3B 正式版；支持在 GGUF 上进行 LoRA 训练；新增两个推理引擎 | [Release](https://github.com/unslothai/unsloth/releases) |
| **v0.1.928-beta** | Qwen4 35B-A3B 预览版（功能集与 .929 相同） | [Release](https://github.com/unslothai/unsloth/releases) |

本期无破坏性 API/配置变更。

---

## 三、新模型与硬件支持

| 模型 / 格式 | 详情 | 参考 |
|----------------|---------|-----|
| **Qwen4 35B-A3B**（MoE，激活参数 3B） | 视觉 + 1M 上下文；Dynamic GGUF 量化；VRAM 下限约 9.3 GB | [Docs](https://unsloth.ai/docs/models/qwen4) |
| **Dynamic GGUFs** | 支持 Qwen4 的磁盘级量化格式，实现可变比特率打包 | — |
| **LoRA on GGUF** | 微调流程扩展，可直接在量化 GGUF 权重上训练 | — |
| **oMLX / Splash**（功能请求） | 社区请求在 macOS 上支持基于 MLX 的推理引擎 | [#21528](https://github.com/unslothai/unsloth/issues/21528) |
| **Radeon AI PRO R9700**（gfx1201） | Qwen4 GGUF 在该显卡上启动时挂起；Strix Halo（gfx1151）正常 | [#21520](https://github.com/unslothai/unsloth/issues/21520) |
| **Native Windows Strata** | Draft PR：在 Windows 上启用 Strata v0.2 引擎管理，支持 Qwen4 GGUFs | [#21525](https://github.com/unslothai/unsloth/pull/21525) |

---

## 四、性能与优化

| 变更 | 影响 | PR / Issue |
|--------|--------|------------|
| **Windows GPU 卸载——Qwen4 上下文检查点** | 修复 Radeon AI PRO R9700 首 token 延迟升高 12 倍；对话历史跨轮次缓存，不再每次从零读取 | [#21354](https://github.com/unslothai/unsloth/pull/21354) |
| **Windows 2048-token 分块 prompt 加载** | 加速长上下文场景下的 prompt 摄入 | [#21354](https://github.com/unslothai/unsloth/pull/21354) |
| **循环中工具参数压缩** | 在工具结果压缩时保留缓存的 KV 前缀；避免 40–100K token 重新处理 | [#21527](https://github.com/unslothai/unsloth/pull/21527)（修复 #21522） |
| **Qwen-Image-2.1 文本编码器常驻** | 重新上线，仅空闲时使用 CUTLASS 优化；L4 上每轮文生图节省约 0.17 秒 | [#21515](https://github.com/unslothai/unsloth/pull/21515) |
| **Wan 2.2 5B bf16 文本编码器映射** | 通过将文本编码器映射至 GPU，使 12.9 GB T4 可加载（此前 OOM） | [#21516](https://github.com/unslothai/unsloth/pull/21516) |
| **LTX-2.5 VAE float32 激活修复** | 修正低显存主机（T4/V100）的 fused 解码路径；此前的 bf16 hook 导致解码错误 | [#21529](https://github.com/unslothai/unsloth/pull/21529) |
| **安装程序保留 `UNSLOTH_FORCE_ROCM_TORCH=1`** | 消除混合 NVIDIA+AMD 主机上重复安装 torch 的开销 | [#20461](https://github.com/unslothai/unsloth/pull/20461) |
| **FastSentenceTransformer CLS padding side 保留** | 修复批处理与单独编码时 gte-v1.5、arctic-embed-m-v2.0 的 CLS-pool 嵌入漂移 | [#21296](https://github.com/unslothai/unsloth/pull/21296) |
| **上下文扩展时 Linear RoPE 因子合成** | 防止训练好的 4.0 线性缩放在 seq > max_position_embeddings 时退化为 2.0 | [#21295](https://github.com/unslothai/unsloth/pull/21295) |

---

## 五、稳定性与回归问题

按严重程度排序（基于用户影响评估）：

| 严重度 | Issue | 描述 | 状态 | 修复 PR |
|----------|-------|-------------|--------|--------|
| 🔴 高 | **#9037** | 长对话在模型重载后重新执行完整 prefill；KV 槽仅在空闲自动卸载时保存 | OPEN | — |
| 🔴 高 | **#21520** | Qwen4-35B-A3B GGUF 在 Radeon AI PRO R9700（gfx1201）预热阶段挂起；Strix Halo（gfx1151）正常 | OPEN | — |
| 🔴 高 | **#21521** | 系统提示中的 `{{$time}}` / `{{$now}}` 每秒改变 prompt 头部 → 破坏 llama-server 前缀缓存；每次强制完整重新处理 | OPEN | [#21530](https://github.com/unslothai/unsloth/pull/21530)（文档） |
| 🟠 中 | **#21056** | MCP 工具调用（Memory access）期间推理模式被停用 | OPEN | — |
| 🟠 中 | **#21397** | 部分配置下 Qwen4 无法启动 | OPEN | — |
| 🟠 中 | **#21380** | llama.cpp Vulkan 构建在 AMD Strix Halo 上加载 qwen4exp GGUF 时崩溃（0xC0000005） | OPEN | — |
| 🟡 低 | **#21372** | Gemini 3 模型：penalty 参数未启用（INVALID_ARGUMENT） | OPEN | — |
| 🟡 低 | **#21010** | 复杂 JSON 工具 schema 的 MCP 懒加载在 GGUF 模型上失败 | OPEN | — |
| 🟡 低 | **#21474** | Linux 安装程序错误选用 cargo 安装的 `uv` 二进制；修复已合并 | OPEN | [#21518](https://github.com/unslothai/unsloth/pull/21518) |

---

## 六、对应用开发者的启示

1. **Qwen4 已可用于本地部署。** 35B-A3B MoE 通过 Dynamic GGUFs 在 9.3 GB VRAM 下运行，是消费级 GPU 的实用尺寸。如果你在 Windows 上使用完整 GPU 卸载，请留意 #21354 修复的合并；当前构建每次回复都重新读取整个对话。

2. **提示词缓存在动态系统提示下非常脆弱。** 类似 `{{$time}}` 的变量会每秒刷新 llama-server KV 缓存，导致每条消息都强制完整 prefill。在运行时修复上线前，尽量避免在系统提示中使用时间敏感变量，或将其移至用户/助手轮次。

3. **多轮 agent 循环需要关注。** KV 持久化 bug（#9037）意味着长对话中的模型重载会触发昂贵的重新预填充。如果你使用带空闲超时的自动卸载（idle timeout）运行 Unsloth Studio，在长会话中会出现延迟劣化，直至该修复合并。

4. **工具调用工作流正在加固中。** 工具结果压缩（#21527）和 MCP 懒加载（#21010）的修复正在针对"40K–100K token 重新处理"症状进行改进。如果你的 agent 高度依赖工具调用，请关注后续版本发布。

5. **macOS 推理选项正在扩展。** oMLX/Splash 功能请求（#21528）表明 Apple Silicon 上对非 llama.cpp 推理的需求在增长。如果你的目标平台包括 macOS，引擎可选项正在增多。

6. **安装程序健壮性持续改善。** `uv` 检测修复（#21518）和 ROCm-torch 持久化（#20461）减少了在混合或非标准 Python 环境中的静默失败——如果你向多样化开发者机器发布基于 Unsloth 的产品，这与此相关。

---

*本简报数据来源为 2026-12-05 的 GitHub 数据。所有链接的 issues/PR 均反映当日活动情况。*

</details>

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*
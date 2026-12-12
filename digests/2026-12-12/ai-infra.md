# AI 基础设施日报 2026-12-12

> 生成时间: 2026-12-12 11:57 UTC | 覆盖项目: 6 个

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## 横向对比

<think>The user wants me to translate the entire English technical report into Simplified Chinese. I need to:

1. Translate all the content while preserving the Markdown structure exactly
2. Keep all URLs, issue/PR references, code spans, numbers, dates, project names, repository slugs, version tags, file paths, API/config identifiers as-is
3. Use natural technical Chinese in the register of a Chinese developer newsletter
4. Output ONLY the translation - no preamble, no explanation, no markdown fences

Let me go through section by section and translate it carefully.

Key terms to handle:
- "Blackwell" - keep as is or transliterate
- "SM120/SM121" - keep as-is (hardware codenames)
- "llama.cpp" - keep as-is
- "ROCm" - keep as-is (AMD's ROCm platform)
- "MLX" - keep as-is (Apple's ML framework)
- "NVFP4", "MXFP4", "PTQ1.0" - keep as-is (quantization formats)
- "EAGLE", "MTP", "DFlash2" - keep as-is (speculative decoding methods)
- "HiCache" - keep as-is
- "PD" (prefill-disaggregation) - keep as-is
- "LoRA" - keep as-is
- "KV cache" - 键值缓存
- "speculative decoding" - 推测解码
- "fine-tuning" - 微调
- "gateway" - 网关
- "multi-GPU" - 多GPU
- "tensor parallel" - 张量并行
- "disaggregation" - 解耦
- "MoE" - 混合专家
- "GGUF" - keep as-is
- "RTX 5090" - keep as-is
- "MI350X" - keep as-is
- "RDNA4" - keep as-is

Now I'll proceed with the translation, section by section.
</think>


# AI 基础设施生态系统 — 跨项目摘要
## 2026-12-12

---

## 1. 生态系统总览

今日活动体现出基础设施层正处于积极整合与差异化竞争阶段。六个主要项目——vLLM、SGLang、llama.cpp、Ollama、LiteLLM 和 Unsloth——共同覆盖了从裸机内核到微调管线的完整推理服务栈，没有任何单一项目在所有层级上占主导。本周的核心张力是**正确性 vs. 性能**：SGLang 披露了其 PD 传输后端的严重认证绕过漏洞，Unsloth 引入了导致消费级 GPU 吞吐量减半的打包回归问题，而 vLLM 仍在修复 Qwen3 非确定性缺陷，该缺陷会在贪婪模式下静默产生错误输出。量化多样性持续加速——PTQ1_0、NVFP4、MXFP4 和 INT4 混合精度同时在四个项目中活跃推进，而 Blackwell / Ada Lovelace 代际（SM120/SM121）正在推动新一轮尚未稳定的新内核工作。

---

## 2. 活动量对比

| 项目 | 发布次数（24 h） | 追踪中的关键 Issue | 已审核的关键 PR | 核心层级 |
|---------|:---------------:|:------------------:|:----------------:|:--------------|
| **vLLM** | 0 | 10 | 11 | 推理引擎 |
| **SGLang** | 0 | 15 | 13 | 推理引擎 + 编排层 |
| **llama.cpp** | 0 | 11 | 13 | 本地运行时（CPU/GPU/边缘） |
| **Ollama** | 0 | 11 | 50 | 本地运行时（MLX/NVIDIA） |
| **LiteLLM** | 3 | 30 | 26 | LLM 网关 / 代理 |
| **Unsloth** | 2 | 30 | 16 | 微调框架 |

**分析：**
- **LiteLLM 和 Unsloth 按 Issue 量计最活跃**，这反映出它们作为上游引擎高层抽象的角色定位。其 Issue 数代表的是采用广度，而非引擎成熟度。
- **Ollama 的 PR 数量最高**（50 个），尽管追踪的 Issue 更少，表明其 MLX 内核贡献和模型注册工作流持续稳定且解决迅速。
- **vLLM 和 SGLang 保持较低的 Issue 量但单 Issue 评论密度更高**，这与其作为底层引擎的定位一致——Issue 需要更深入的技术调查（如 vLLM 非确定性缺陷的 56 条评论串，SGLang CUDA 核心转储追踪器的 435 条评论）。
- **过去 24 小时内没有项目发布稳定版本**，这比较罕见。生态系统在 Qwen4 / SM120 功能冲刺后似乎正处于稳定化阶段。

---

## 3. 模型支持竞争态势

下表映射各项目当前活跃支持的模型/架构：

| 模型 / 架构 | vLLM | SGLang | llama.cpp | Ollama | LiteLLM | Unsloth |
|---------------------|:----:|:------:|:---------:|:------:|:-------:|:-------:|
| **Qwen4 MoE（Qwen4-35B-A3B 等）** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅（GGUF）|
| **Inkling 2（Mini/MiniMax）** | ✅（视觉偏置）| — | — | ✅ Small | — | — |
| **Qwen4Exp / Qwen3.8-27B** | ✅（ROCm）| — | ✅ | — | — | — |
| **DeepSeekV4-Flash** | ✅（有缺陷）| — | — | — | — | — |
| **GLM-5.3-Flash** | ✅（HiSparse 缺陷）| — | — | — | — | — |
| **MXFP4 / NVFP4 / NVFP4-E4M3** | ✅ SM120 | ✅（AMD DSA）| ✅ SM120 CUTLASS | ✅ MLX | — | ✅ 按专家粒度 |
| **PTQ1.0（1.75 b/w 三进制）** | — | — | ✅ | — | — | — |
| **IBM zDNN（SystemZ）** | — | — | ✅ mmap | — | — | — |
| **LTX-2.5 视频模型** | — | — | — | — | — | ✅（编译）|
| **Kimi-K3.1（DSA）** | — | ✅ MXFP4 | — | — | — | — |
| **Azure MAI-Image-2.5** | — | — | — | — | ✅ | — |
| **ExLlamaV3 / tabbyapi EXL3** | — | — | — | — | — | ❌ 已损坏 |
| **Nanbeige-4.3-3B** | — | — | — | — | — | 📋 已申请 |

**各领域领跑者：**
- **Blackwell SM120（RTX 5090 / RTX PRO 6000）：** vLLM 和 llama.cpp 领先；SGLang 正在补充配置；Ollama MLX 支持面向 Apple 平台，不适用。
- **AMD ROCm（MI350X / 7900 XTX / gfx1100）：** SGLang 以 MXFP4 KV 编码器领先；llama.cpp 以 RDNA 闪光注意力领先；Unsloth 以 Triton AdamW 领先（45 倍提速）。
- **Apple Silicon（MLX）：** Ollama 拥有最全面的 Qwen4 MoE 内核套件；Unsloth 跟进 GGUF 训练。
- **量化多样性：** llama.cpp 占据实验前沿（PTQ1.0、zDNN、新 SM120 CUTLASS）；vLLM 正在整合生产级 NVFP4；Unsloth 正在添加按专家粒度 NVFP4 回退。
- **视觉 / 多模态：** SGLang 在 Hopper 上以 Qwen-VL 整图注意力领先；Ollama 在本地视觉通过 mmproj 领先；vLLM 正在交付 GPU 端 normalize/resize。

---

## 4. 性能前沿

性能优化工作集中在五个前沿领域：

### 4.1 KV 缓存架构
这是跨所有项目最活跃的优化层级：

| 项目 | 重点 | 状态 |
|---------|-------|--------|
| vLLM | Agentic 工作负载的场景感知 KV 缓存提示 | RFC [#52113](https://github.com/vllm-project/vllm/issues/52113) |
| SGLang | HiCache 的 GPU 分页暂存，KV move 内核 int64 修复 | PR [#56252](https://github.com/sgl-project/sglang/pull/56252)，[#57331](https://github.com/sgl-project/sglang/pull/57331) |
| llama.cpp | 磁盘缓存（服务端持久化 KV） | PR [#32303](https://github.com/ggml-org/llama.cpp/pull/32303) |
| Ollama | 统一 KV 缓存标志（`--kv-unified`）用于并发请求 | Issue [#20398](https://github.com/ollama/ollama/issues/20398) |
| SGLang | MoE 物理专家池缓存去重 | PR [#33130](https://github.com/sgl-project/sglang/pull/33130) |

### 4.2 推测解码 / Draft 模型
三个项目正以不同架构策略同时开发 SD 路径：

| 项目 | 方案 | 状态 |
|---------|----------|--------|
| vLLM | Spec decode 闭式捷径，NVFP4 draft 语言模型头 | PR [#73417](https://github.com/vllm-project/vllm/pull/73417)，[#66101](https://github.com/vllm-project/vllm/issues/66101) |
| SGLang | EAGLE/MTP + 混合 GDN（静默损坏，#57460） | 已知缺陷 |
| llama.cpp | Draft-MTP 多 GPU 层分割回归（#27428） | 已知缺陷 |
| SGLang | 推测 token map 自动 profiling | PR [#56395](https://github.com/sgl-project/sglang/pull/56395) |
| vLLM | 保持 top logprobs 批次不变性 | PR [#68446](https://github.com/vllm-project/vllm/pull/68446) |

**结论：** 推测解码是当前最脆弱的优化面。三个引擎均存在未修复的回归；EAGLE/MTP/draft-MTP 使用者在生产环境中应验证输出正确性，不应假设接受率改善会自动转化为吞吐量收益。

### 4.3 按硬件目标分类的内核优化

| 目标 | 相关项目 | 核心工作 |
|--------|----------|----------|
| **Blackwell SM120/SM121** | vLLM，SGLang，llama.cpp | MoE 后端整合，SMEM 银行冲突消除，CUTLASS W4A4 内核 |
| **AMD ROCm MI350X/MI355X** | SGLang，llama.cpp，Unsloth | MXFP4 KV 编码器（减少 39%），RDNA 闪光注意力，Triton AdamW（45 倍） |
| **Apple Silicon MLX** | Ollama，Unsloth | Qwen4 MoE 专家内核，计数 scatter 路由，NVFP4 PLE |
| **CPU（x86 AVX2/AVX512）** | llama.cpp | 无 AVX512-BF16 的 BF16 点积，平铺 VNNI 微内核（提升 19%），Octave KV 3-bit |
| **Intel XPU/SYCL** | llama.cpp | Lightning indexer XMX 优化，BF16 批量 MUL_MAT 回退（未解决） |

### 4.4 分布式服务

| 项目 | 特性 | 状态 |
|---------|--------|--------|
| SGLang | PD 解耦（大规模下现为默认） | RFC 路线图 |
| SGLang | HiCache 上的 DCP/DP-attention | 路线图 |
| vLLM | GrpcLlm 网关回环 sidecar | PR [#71356](https://github.com/vllm-project/vllm/issues/71356) |
| LiteLLM | 语义路由层构建去重 | PR 已合并 |
| vLLM | 环境变量整合以改善部署卫生 | RFC [#25700](https://github.com/vllm-project/vllm/issues/25700) |

---

## 5. 层级定位

六个项目在服务层级中占据不同位置，存在部分重叠：

```
┌─────────────────────────────────────────────────────┐
│  微调 / 训练                                          │
│  Unsloth  ──► Qwen4/GGUF LoRA 训练                    │
│               AMD ROCm Triton 内核                     │
│               Decision Trainer                        │
├─────────────────────────────────────────────────────┤
│  LLM 网关 / 代理                                       │
│  LiteLLM  ──► 50+ 提供方抽象                          │
│               MCP 工具路由 + 认证                      │
│               语义路由、预算、观测能力                  │
├─────────────────────────────────────────────────────┤
│  编排层                                               │
│  SGLang  ──► PD 解耦，推测解码                        │
│              HiCache，多模态服务                       │
│              物理 AI / 机器人路线图                    │
│              PD + EAGLE + 混合 GDN（已损坏）           │
├─────────────────────────────────────────────────────┤
│  推理引擎（裸机）                                      │
│  vLLM  ──► Blackwell SM12x，NVFP4，环境变量清理        │
│            Agentic 场景感知 KV 提示，LoRA 锁泄漏        │
│  llama.cpp  ──► CPU/GPU/边缘，zDNN，AMD ROCm          │
│                 PTQ1.0，磁盘缓存，多 GPU MTP           │
├─────────────────────────────────────────────────────┤
│  本地运行时                                           │
│  Ollama  ──► MLX（Apple），NVIDIA CUDA，Qwen4 MoE    │
│              Inkling 2 Small，并发 KV 问题             │
│  llama.cpp ──► 同时占据本地/边缘层级                   │
└─────────────────────────────────────────────────────┘
```

**重叠区域与竞争动态：**
- **llama.cpp vs Ollama：** 两者均服务于本地/边缘场景，但 llama.cpp 定位更底层（服务端二进制、GGUF 权重、自定义后端），Ollama 则在其后封装了更友好的 API 并集成了 MLX。Ollama 每周 50 个 PR 而 llama.cpp 仅 13 个，表明前者更侧重便利性功能的快速迭代。
- **vLLM vs SGLang：** 两者均为生产级推理引擎。vLLM 更底层、更保守；SGLang 在编排层面（PD 解耦、HiCache、推测解码）增加了更多能力，代价是更大的攻击面（今日两个严重缺陷，vLLM 为零）。
- **Unsloth vs LiteLLM：** 无直接竞争——Unsloth 是微调工具，LiteLLM 是网关。但两者按 Issue 量计均最活跃，反映出它们作为整合层吸收上游复杂性的定位。

---

## 6. 趋势信号

### 6.1 多 GPU 与分布式服务成为新的主战场
三个项目正同时推进 PD 解耦（SGLang）、GrpcLlm sidecar（vLLM）和张量并行感知的 KV 卸载（vLLM、SGLang）。多 GPU 协调的复杂性正在产生最严重的缺陷：SGLang 的静默输出损坏（#57460）、vLLM 的非确定性（#54521）、以及 llama.cpp 的多 GPU MTP 回归（#27428）。**应用开发者应将多 GPU 服务视为需要主动正确性验证的场景**，而不只是吞吐量基准测试。

### 6.2 消费级 GPU 市场份额驱动开发优先级
SM120 / RTX 5090 / RTX PRO 6000 代际（2026 年 Q4 发布）产生的活跃内核工作超过了企业级 H100/H200 堆栈。三个项目（vLLM、SGLang、llama.cpp）正竞相为该硬件整合融合 MoE 后端。与此同时，**AMD RDNA4 和 ROCm MI350X 正在获得一等公民支持**，跨所有以 GPU 为中心的项目，这源于其与 NVIDIA Blackwell 的成本差异。如果您正在为 2027 年推理集群做硬件采购决策，ROCm 软件成熟度轨迹是一个有意义的参考信号。

### 6.3 推测解码正在走向成熟但仍脆弱
EAGLE、MTP 和 DFlash2 均已在 vLLM、SGLang 和 llama.cpp 的生产环境中使用，但三个项目今天都存在未修复的正确性回归。闭式 spec decode 捷径（vLLM，#73417）和自动 profiling token map（SGLang，#56395）代表了下一波可靠性工作的方向。**在生产环境部署推测解码前，务必配备输出验证工具**，直至这些回归关闭。

### 6.4 量化正在快速分化
量化格局正在四个位宽方案上分化，各有不同权衡：
- **NVFP4-E4M3**（vLLM Blackwell、SGLang AMD、Unsloth 按专家）
- **MXFP4 / MXFP8**（SGLang AMD DSA、Ollama MLX、Unsloth）
- **PTQ1.0**（llama.cpp，1.75 b/w 三进制）
- **INT4 / IQ / Q4_0 / Q8_0**（所有项目，基线）

应用开发者面临的风险是，**以专有格式（NVFP4、MXFP4）量化的模型权重无法跨引擎迁移**，在权重层面形成供应商锁定。关注社区推进量化格式互通标准的努力。

### 6.5 MCP 与 Agentic 基础设施正在成熟
LiteLLM 的 MCP 工具列表缓存修复（消除每次搜索 18–50 秒延迟）、DCR 桥 OAuth 指纹修复，以及 vLLM 针对 agentic 工作负载的场景感知 KV 缓存提示（#52113），共同发出信号：**agentic 服务层正从实验阶段走向生产阶段**。如果您正在构建多轮 agent 系统，各项目现已提供基础设施原语，但配置复杂性（认证、缓存、工具路由）需要专门的运维投入。

### 6.6 安全暴露面随编排复杂性扩大
SGLang 的 Mori PD 后端认证绕过（#57486）提醒我们：**每个新的服务原语（PD 解耦、GrpcLlm sidecar、DCR 桥）都会引入新的认证暴露面**。LiteLLM 的并发 Anthropic 认证头问题（#57486）和跨所有 LiteLLM 镜像的 protobuf CVE-2025-4565 进一步强调，当今最严重的风险在网关和编排层，而非推理引擎本身。

---

*综合整理自 github.com/vllm-project/vllm、github.com/sgl-project/sglang、github.com/ggml-org/llama.cpp、github.com/ollama/ollama、github.com/BerriAI/litellm 及 github.com/unslothai/unsloth 于 2026-12-12 的活动数据。*

---

## 各项目详细报告

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

<think>The user wants me to translate an English technical report about vLLM (a machine learning inference engine) into Simplified Chinese. The report is a "Daily Digest" covering GitHub activity on 2026-12-12.

Key rules:
- Output ONLY the translation. No preamble, no explanation, no markdown fences around the whole output.
- Preserve the Markdown structure exactly: headings, tables, lists, blockquotes, bold/italic, horizontal rules, emoji.
- Keep URLs, link targets, code spans, code blocks, numbers and dates verbatim.
- Keep project names, repository slugs, usernames, version tags, file paths and API/config identifiers in their original form.
- Use natural technical Chinese, the register of a Chinese developer newsletter — not a literal word-for-word rendering.

Let me translate this carefully, maintaining the technical register and natural Chinese expression.

Let me go through section by section:

**Title:** vLLM Daily Digest — 2026-12-12
-> vLLM 每日简报 — 2026-12-12

**Section 1: Today's Highlights**
The vLLM community is actively addressing a **critical non-determinism bug** in Qwen3.8-Flash-Next's greedy decoding when prompt length approaches the `indexer_budget` threshold on Blackwell hardware (GB10/SM121), now at 56 comments. On the feature side, the GrpcLlm sidecar for gateway loopback serving is nearing completion, and the project is pushing forward on consolidating SM120 (RTX 5090 / RTX PRO 6000) fused-MoE backends as part of the Q4 2026 kernel consolidation roadmap.

vLLM 社区正在积极处理 Qwen3.8-Flash-Next 在贪婪解码中的一个**关键非确定性 bug**——当提示词长度接近 Blackwell 硬件（GB10/SM121）上的 `indexer_budget` 阈值时会出现该问题，目前已有 56 条评论。在功能方面，用于网关回环服务的 GrpcLlm sidecar 即将完成，项目正推进统一 SM120（RTX 5090 / RTX PRO 6000）fused-MoE 后端的工作，作为 2026 Q4 内核整合路线图的一部分。

**Section 2: Releases & Breaking Changes**

I'll focus on the key points from this section. The project has no new releases in the past 24 hours, and continues to track changes on the main branch. An important update involves bumping the NIXL dependency to version 1.6.0 across various connector requirement files.

**Section 3: New Model & Hardware Support**

Multiple emerging hardware platforms and models are being integrated. Key developments include support for Inkling 2 on SM12x architectures, with vision linear bias kernels now merged. Qwen4Exp on gfx1100 for AMD ROCm is in progress, requiring rebase. The team is actively discussing consolidation of SM120 / RTX 5090 / RTX PRO 6000 platforms, with an ongoing discussion on RFC. There's also a request for upstream CI coverage for AMD Strix Halo, with an open RFC.

GPU-based image normalization is expanding across 40 architectures, with development actively progressing. A new approach for GPU-based resize and patchify is being considered to replace CPU bottlenecks, with an open RFC. Additionally, PyTorch's limited ABI support for extension wheels is being discussed, with an open RFC to maintain.

Performance optimizations are emerging, including closed-form shortcuts for speculative decoding that reduce overhead in pruned-vocabulary draft scenarios. Kernel improvements like eliminating shared memory bank conflicts for even expert counts are being explored, targeting throughput gains in small-batch Mixture of Experts computations.

The development landscape shows promising advancements in FlashInfer batch-invariant kernels, with tracker status and Kimi-K3.1 as the first end-to-end example. Key KV offload optimization caps primary cache usage to prevent starvation. Emerging performance strategies include leveraging activation sparsity in Ergo and exploring novel approaches like Octave KV for AMD ROCm, targeting long-prompt workload optimization.

Emerging hardware-specific optimizations are emerging, particularly around SM120 Fused-MoE backend defaults for RTX 5090 and RTX PRO 6000. Experimental NVFP4 draft LM-head validation is expanding to Blackwell models. A critical async scheduler improvement involves waiting for output from the previous step before scheduling the next, preventing potential race conditions.

Stability challenges are surfacing, with critical issues like non-deterministic behavior in Qwen3.8-Flash-Next decoding on Blackwell hardware and incorrect output generation for DeepSeekV4-Flash after a specific pull request.

The most significant problem involves greedy decoding producing multiple different completions when prompt exceeds indexer budget on GB10/SM121, stemming from a quality-based switching mechanism.

I notice another critical issue with engine shutdown, where cancellation of the output handler after engine teardown triggers an unintended traceback. For medium-severity bugs, the prompt cache is currently dropped in beam search responses, and batch invariance breaks top logprobs calculations, with these problems linked to specific GitHub pull requests.

The next set of issues involves attention splitting across tensor parallel ranks, causing numerical divergence when different workers use incompatible attention implementations. Prefix caching has also degraded to 0% due to alignment mode checkpointing, which potentially lands in request-unique token regions. Additionally, a high sparse offloading issue is emerging with only indexer groups being offloaded.

I'm tracking potential memory and lock management problems, including a virtual address leak in CUDA memory allocation and lock accumulation when loading different LoRA models. An XPU-specific decoding failure with DeepFlash2 is also noted, particularly in float16 mode.

For application developers, immediate actions involve avoiding long prompts on Blackwell hardware with a specific model to prevent potential decoding inconsistencies. I'll pause the translation to provide more precise context for this critical guidance.

The next thinking continues the translation, focusing on beam search users and RL pipeline considerations. Beam search developers should delay updates until a specific pull request is resolved, as prompt cache hit reporting currently has limitations. Meanwhile, RL/reward modeling pipelines are seeing progress in FlashInfer batch-invariant kernel integration, which promises improved throughput for rollout log probability collection.

Emerging hardware and deployment improvements are on the horizon. Upcoming benefits include potential throughput gains for Mixture of Experts models on consumer-grade Blackwell hardware, along with new GrpcLlm capabilities for stateless serving architectures. Long-context multimodal applications stand to gain significantly from removing CPU-based image input processing bottlenecks.

Developers should remain cautious about production deployments. Key ongoing considerations involve carefully selecting configuration parameters, validating cache performance for hybrid architectures, and potentially using BF16 as a workaround for XPU spec decoding.

The digest was generated from vLLM GitHub activity on 2026-12-12, with all issue and pull request links pointing to the official vLLM GitHub repository. I'll carefully translate the table format while preserving its technical details and structure. The table tracks different optimization efforts across various components, focusing on implementation status and associated pull requests. Each entry provides a concise overview of specific technical improvements, with direct links to related GitHub discussions for further context.

The translation maintains the original table's precise layout, including hardware specifications, optimization types, and current implementation stages. Technical terms are rendered in their appropriate Chinese equivalents, ensuring clarity and accuracy for a Chinese-speaking technical audience. 继续解决 Blackwell 硬件上提示词长度接近 `indexer_budget` 阈值时的关键非确定性 bug，目前已有 56 条评论。在功能方面，用于网关回环服务的 GrpcLlm sidecar 即将完成，项目正在推进统一 SM120（RTX 5090 / RTX PRO 6000）fused-MoE 后端的工作，作为 2026 年第四季度内核整合路线图的一部分。

## 2. 最新发布与重大变更

过去 24 小时内没有新的版本发布。项目继续在 `main` 分支上追踪变更。

| 项目 | 详情 | 链接 |
|------|---------|-------|
| NIXL 依赖升级 | NIXL 更新至 **v1.6.0**，涉及所有连接器需求文件（`kv_connectors.txt`、`kv_connectors_cu12.txt`、`rubin-prerelease.txt`） | [#73741](https://github.com/vllm-project/vllm/pull/73741) |

---

## 3. 新模型与硬件支持

| 模型 / 硬件 | 描述 | 状态 | 链接 |
|-----------------|-------------|--------|-------|
| **Inkling 2**（Vision Linear Bias）| SM12x（RTX 5090、RTX PRO 6000、D GX Spark）内核现已通过 `linear_k_groups` / `_SM120Linear` 包含 vision linear bias | PR 已合并 | [#71803](https://github.com/vllm-project/vllm/pull/71803) |
| **Qwen4Exp** on gfx1100 (ROCm) | AMD ROCm 上 fused HyperConnection `combine_and_mix` 内核路径 | 进行中（需 rebase） | [#60657](https://github.com/vllm-project/vllm/pull/60657) |
| **SM120 / RTX 5090 / RTX PRO 6000** | RFC：将 6 个重叠的 fused-MoE 后端路径统一为默认配置 | 讨论中 | [#71480](https://github.com/vllm/

The RFC focuses on consolidating overlapping fused-MoE backend paths for RTX 5090 and RTX PRO 6000 hardware. Key discussions involve streamlining kernel configurations and addressing potential redundancies in the current implementation.

I'm exploring CI coverage for AMD Strix Halo and investigating GPU-based image normalization strategies across multiple architectures. The current approach involves enabling GPU-side image processing to reduce CPU bottlenecks, with an ongoing RFC for resize and patchify techniques.

I'm evaluating PyTorch's limited ABI support for extension wheels, seeking to decouple the dependency from specific torch versions and simplify deployment strategies.

Performance optimizations are emerging, including closed-form shortcuts for speculative decoding that reduce overhead in pruned-vocabulary scenarios. Kernel improvements like eliminating shared memory bank conflicts aim to enhance small-batch mixture-of-experts throughput on specialized hardware.

The development landscape shows promising batch-invariant kernel approaches, with RL-compatible attention tracking in progress. Key focus areas include KV offload caching strategies and emerging sparsity exploitation techniques for complex model architectures.

Emerging optimization paths target advanced hardware configurations, exploring quantization and kernel consolidation strategies for next-generation GPU architectures. Potential improvements include reducing kernel path complexity and validating quantization methods across different hardware generations.

A critical async scheduler enhancement involves managing in-flight output dependencies to prevent race conditions during request processing, ensuring more robust concurrent task handling.

Key issues involve deterministic decoding challenges with specific model configurations, particularly on Blackwell hardware platforms. Correctness problems emerge during inline system message handling, potentially causing unexpected model behavior.

Performance and stability concerns highlight intricate synchronization and memory management complexities in distributed model inference systems.

Specific technical challenges include cache management problems in beam search scenarios, batch invariant processing inconsistencies, and tensor parallelism distribution issues across computational ranks.

Prefix caching mechanisms demonstrate fragile behavior under certain model alignment conditions, with potential cache hit rate degradation to zero percent. Hybrid model configurations introduce additional complexity around memory state retention and KV connector interactions.

Emerging problems involve memory allocation tracking, lock management during model inference, and platform-specific performance limitations on Intel GPU architectures.

Developers should implement strategic workarounds for Blackwell hardware, avoiding specific prompt length thresholds during greedy decoding scenarios. Pending software updates require careful version management, particularly for beam search and rollout log probability collection workflows.

Key optimization opportunities include potential throughput improvements for mixture-of-experts models on Blackwell hardware, particularly for consumer-grade graphics processors like RTX 5090 and RTX PRO 6000. Stateless serving architecture enhancements are anticipated through GrpcLlm capabilities, which could streamline multi-tenant deployment strategies.

Long-context multimodal application performance stands to benefit from eliminating CPU-based image processing bottlenecks, promising more efficient document understanding and vision-language model integrations.

Critical architectural considerations involve carefully navigating environment variable configurations, validating prefix caching performance, and maintaining compatibility across hybrid Mamba/attention model implementations.

Technical workarounds for Intel GPU platforms include leveraging BF16 precision in DFlash2 spec decoding scenarios to mitigate potential precision-related rendering challenges.
</think>


vLLM 每日简报 — 2026-12-12

## 1. 今日要点

vLLM 社区正在积极处理 Qwen3.8-Flash-Next 在贪婪解码中的一个**关键非确定性 bug**——当提示词长度接近 Blackwell 硬件（GB10/SM121）上的 `indexer_budget` 阈值时会出现该问题，目前已有 56 条评论。在功能方面，用于网关回环服务的 GrpcLlm sidecar 即将完成，项目正推进统一 SM120（RTX 5090 / RTX PRO 6000）fused-MoE 后端的工作，作为 2026 Q4 内核整合路线图的一部分。

---

## 2. 最新发布与重大变更

**过去 24 小时内没有新的版本发布。** 项目继续在 `main` 分支上追踪变更。

| 项目 | 详情 | 链接 |
|------|---------|-------|
| NIXL 依赖升级 | NIXL 更新至 **v1.6.0**，涉及所有连接器需求文件（`kv_connectors.txt`、`kv_connectors_cu12.txt`、`rubin-prerelease.txt`） | [#73741](https://github.com/vllm-project/vllm/pull/73741) |

---

## 3. 新模型与硬件支持

| 模型 / 硬件 | 描述 | 状态 | 链接 |
|-----------------|-------------|--------|-------|
| **Inkling 2**（Vision Linear Bias）| SM12x（RTX 5090、RTX PRO 6000、DGX Spark）内核现已通过 `linear_k_groups` / `_SM120Linear` 包含 vision linear bias | PR 已合并 | [#71803](https://github.com/vllm-project/vllm/pull/71803) |
| **Qwen4Exp** on gfx1100 (ROCm) | AMD ROCm 上 fused HyperConnection `combine_and_mix` 内核路径 | 进行中（需 rebase） | [#60657](https://github.com/vllm-project/vllm/pull/60657) |
| **SM120 / RTX 5090 / RTX PRO 6000** | RFC：将 6 个重叠的 fused-MoE 后端路径统一为默认配置 | 讨论中 | [#71480](https://github.com/vllm-project/vllm/issues/71480) |
| **AMD Strix Halo** | 请求为 AMD Ryzen AI Halo（对标 DGX Spark）增加上游 CI 覆盖 | RFC 进行中 | [#66915](https://github.com/vllm-project/vllm/issues/66915) |
| **`mm_device_do_normalize`** | GPU 端图像归一化现已默认启用，覆盖 **40 个架构**；已开设 tracker 推动更广泛模型支持 | 积极开发中 | [#72871](https://github.com/vllm-project/vllm/issues/72871) |
| **`mm_device_do_resize`** | RFC：统一 GPU 端 resize + patchify 以替代 CPU 瓶颈 | RFC 进行中 | [#71462](https://github.com/vllm-project/vllm/issues/71462) |
| **libtorch-ABI-stable wheels** | 扩展 wheels 的 PyTorch limited ABI 支持，不绑定特定 torch 版本 | RFC（保持开放） | [#26946](https://github.com/vllm-project/vllm/issues/26946) |

---

## 4. 性能与优化

### 已合并 / 待上线
| 优化 | 影响 | 链接 |
|-------------|--------|-------|
| **Spec Decode：闭式快捷路径** | rejection sampling 中超出 `draft_vocab_size` 的 block 走闭式计算，减少剪枝词汇量 EAGLE/MTP draft 器的开销 | [#73417](https://github.com/vllm-project/vllm/pull/73417) |
| **MoE align 内核：消除 SMEM bank conflicts** | 偶数 expert 数量（8、16、32、64）的 batch 消除 bank conflict | SM12x 小 batch MoE 吞吐提升 | [#72289](https://github.com/vllm-project/vllm/pull/72289) |
| **FlashInfer batch-invariant 内核** | RL 兼容 batch-invariant attention tracker；Kimi-K3.1 作为首个端到端示例 | Tracker 进行中 | [#70948](https://github.com/vllm-project/vllm/issues/70948) |
| **KV Offload：按 stores 上限 primary cache 使用量** | 防止长请求 stores 在层级 KV offload 中饿死 promotions | [#72869](https://github.com/vllm-project/vllm/pull/72869) |

### 进行中 / RFC
| 优化 | 详情 | 链接 |
|-------------|--------|-------|
| **Ergo 激活稀疏性** | 利用 ReLU/ReLU² 的零通道稀疏性优化 MoE FFN down-projection | [#73735](https://github.com/vllm-project/vllm/pull/73735) |
| **Octave KV**（AMD ROCm 3-bit KV cache）| 面向 AMD RX 7900 XTX 长提示词工作负载的原生 3-bit KV 量化 | [#59773](https://github.com/vllm-project/vllm/issues/59773) |
| **SM120 Fused-MoE 默认值整合** | 统一 RTX 5090 / RTX PRO 6000 的 6 条重叠后端路径；包含基准测试矩阵 | [#71480](https://github.com/vllm-project/vllm/issues/71480) |
| **NVFP4 draft LM-head 验证** | 将 draft-only LM-head 量化评估扩展到 Blackwell 模型矩阵（Memra 结果） | [#66101](https://github.com/vllm-project/vllm/issues/66101) |

### 调度器改进
| 变更 | 描述 | 链接 |
|--------|-------------|-------|
| **等待 in-flight 输出** | 异步调度器现等待 step N 输出后再调度 N+1，防止已完成请求在竞态中自我抢占 | [#73567](https://github.com/vllm-project/vllm/pull/73567) |

---

## 5. 稳定性与回归问题

### 🔴 严重
| Bug | 描述 | 严重程度 | 链接 |
|-----|-------------|----------|-------|
| **Qwen3.8-Flash-Next 非确定性** | 贪婪解码（`temperature=0`）在提示词超出 `indexer_budget` 时返回 5 种不同补全结果；GB10/SM121 上 QSA dense→sparse 切换导致 | **高** | [#54521](https://github.com/vllm-project/vllm/issues/54521) |
| **DeepSeekV4-Flash 输出错误** | PR #46025 后通过 `chat_template` 的内联系统消息产生错误输出（`preserved in-place` 逻辑问题） | **高** | [#46710](https://github.com/vllm-project/vllm/issues/46710) |
| **优雅关闭时 EngineDeadError traceback** | `AsyncLLM.shutdown` 在 engine teardown 后取消 `output_handler`，记录虚假 traceback | 中 | [#48745](https://github.com/vllm-project/vllm/issues/48745) |

### 🟡 中等
| Bug | 描述 | 修复 PR | 链接 |
|-----|-------------|--------|-------|
| **Beam search 中提示词缓存丢失** | `--enable-prompt-tokens-details` 在 beam search 响应中缺少 `usage.prompt_tokens_details` | [#73839](https://github.com/vllm-project/vllm/pull/73839) | [#73838](https://github.com/vllm-project/vllm/issues/73838) |
| **Batch invariance 破坏 top logprobs** | `VLLM_BATCH_INVARIANT=1` 时，请求的 top logprobs 受其他请求 `logprobs` 数量影响；`torch.topk` 对相同值排序不同 | [#68446](https://github.com/vllm-project/vllm/pull/68446) | — |
| **TRTLLM attention 在 TP ranks 间分裂** | Rank-local FlashInfer probe 在一个 worker 选 TRTLLM 而 peer 选 native FlashInfer，导致数值分歧 | [#73652](https://github.com/vllm-project/vllm/pull/73652) | [#73649](https://github.com/vllm-project/vllm/issues/73649) |
| **Hybrid 模型前缀缓存降至 0%** | `mamba_cache_mode="align"` 只在 block 边界保留最后一个 Mamba 状态检查点；align-mode 检查点落在请求独有 token 时缓存降至 0% | 进行中 | [#45238](https://github.com/vllm-project/vllm/issues/45238) |
| **GLM-5.3-Flash HiSparse offloading** | HiSparse 启用时 `OffloadingConnector` 只 offload indexer 组；KDA/mamba 状态留在 GPU，导致前缀缓存命中丢失 | 进行中 | [#72828](https://github.com/vllm-project/vllm/issues/72828) |
| **CuMemAllocator trim VA 泄漏** | `CuMemAllocator._trim()` 释放物理内存但不追踪 trimmed handles 直到 pool teardown，导致 VA 泄漏 | [#73836](https://github.com/vllm-project/vllm/pull/73836) | [#73820](https://github.com/vllm-project/vllm/issues/73820) |
| **LoRA 锁泄漏** | `lora_resolver_lock` `defaultdict(Lock)` 条目从不删除；每个见过的 LoRA 名称都累积一个锁 | [#73837](https://github.com/vllm-project/vllm/pull/73837) | [#67478](https://github.com/vllm-project/vllm/issues/67478) |
| **DFlash2 在 XPU 上 0% acceptance** | DFlash2 draft 在 XPU 上 `--dtype float16` 时 acceptance 为 0%；bf16 正常；Qwen3.8-27B + incoai/Qwen3.8-27B-DFlash2 | 进行中 | [#55250](https://github.com/vllm-project/vllm/issues/55250) |

---

## 6. 对应用开发者的影响

### 立即行动项
1. **Blackwell（SM121/GB10）+ Qwen3.8-Flash-Next 用户**：在 #54521 解决前，避免让提示词长度跨越 `indexer_budget` 阈值进行贪婪解码。如果对确定性有严格要求，将提示词保持在稀疏注意力切换点以下。

2. **Beam search 用户**：如果依赖 `usage.prompt_tokens_details`，请暂缓更新直到 #73839 合入——当前 beam search 模式下提示词缓存命中报告已丢失。

3. **RL / reward modeling 流水线**：FlashInfer batch-invariant 内核集成（#70948）正在推进，这将提升 rollout log 概率采集的吞吐，在需要批次间 bit-exact 可重现性的场景下尤为重要。

### 即将受益的功能
- **RTX 5090 / Blackwell SM12x**：MoE 后端整合（#71480）与 SMEM bank conflict 消除（#72289）将为消费级 Blackwell 硬件上的 MoE 模型（Mixtral、DBRX、Qwen-MoE）带来可观的吞吐提升。
- **Gateway / sidecar 部署**：GrpcLlm（#71356）完成后将支持 `vllm-rs` 前端位于外部 gateway 后的无状态模式，简化多租户服务架构。
- **长上下文多模态应用**：GPU 端 resize（#71462）与归一化（#72871）将移除高分辨率图像输入的 CPU 瓶颈，直接惠及文档理解和视觉语言工作负载。

### 持续关注事项
- **环境变量**：限制 envvars 的 RFC（#25700）预示未来配置迁移；生产部署请勿依赖未文档化的 envvars。
- **Hybrid Mamba/attention 模型**：前缀缓存行为（#45238、#72828）在此类架构上仍不稳定；在特定提示词分布下验证缓存命中率后再依赖复用。
- **XPU（Intel GPU）用户**：DFlash2 spec decoding 在 XPU 上使用 FP16 有问题（#55250）；请使用 BF16 作为临时方案。

---

*简报数据来源：vLLM GitHub 2026-12-12 活动记录。所有 issue/PR 链接指向 `github.com/vllm-project/vllm`。*

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

<think>The user wants me to translate the entire English technical report into Simplified Chinese. I need to:

1. Translate all the text while preserving the Markdown structure exactly
2. Keep URLs, code spans, numbers, dates, issue/PR references as-is
3. Keep project names, repository slugs, usernames, version tags, file paths, API/config identifiers in original form
4. Use natural technical Chinese - not literal word-for-word
5. Output ONLY the translation - no preamble, no explanation, no markdown fences

Let me go through the document carefully and translate it.

Key terms to be consistent with:
- SGLang (keep as-is)
- GitHub (keep as-is)
- pull request / PR (PR is common in Chinese tech)
- issue (issue)
- prefill-decode / PD disaggregation (预填充-解码分离/PD分离)
- hopper (Hopper)
- CUDA (CUDA)
- Triton (Triton)
- EAGLE/MTP (EAGLE/MTP)
- Mamba (Mamba)
- MXFP4 (MXFP4)
- KV cache (KV缓存)
- CUDA coredump (CUDA core dump)
- flaky tests (flaky测试/不稳定测试)
- benchmark (benchmark/基准测试)
- queueing time (排队时间)
- latency SLO (延迟SLO)
- MoE/Mixture of Experts (MoE/混合专家)
- hybrid GDN (混合GDN)
- tensor-parallel/TP (张量并行/TP)
- pipeline-parallel/PP (流水线并行/PP)
- speculative decoding (投机解码)
- HiCache (HiCache)
- Mori (Mori)
- RTX PRO 5000 (RTX PRO 5000)
- SM120 (SM120)


- RTX PRO 6000 (RTX PRO 6000)
- RTX 5090 (RTX 5090)
- Qwen3.6-35B-A3B (Qwen3.6-35B-A3B)
- Qwen3.8-Flash-Next (Qwen3.8-Flash-Next)
- NVFP4 (NVFP4)
- MiniMax-H3 (MiniMax-H3)
- Qwen2.5-VL (Qwen2.5-VL)
- Qwen3-VL (Qwen3-VL)
- Kimi-K3.1 (Kimi-K3.1)
- CUDA graphs (CUDA graphs)
- DSA (DSA)
- ROCm (ROCm)
- MI350X/MI355X (MI350X/MI355X)
- DFLASH (DFLASH)
- FA3 (FA3)
- TP2+EP2 (TP2+EP2)
- K-Cartridges (KV-Cartridges)
- AOT (AOT)
- Qwen (Qwen)
- Cos (continue with remaining terms)
- mos3-LiDAR (Cosmos3-LiDAR)
- AxialRoPE (AxialRoPE)
- L2-norm (L2-norm)
- PCIe (PCIe)
- DMA (DMA)
- NVLink (NVLink)
- Mooncake (Mooncake)
- block-FP8 (block-FP8)
- FP8 (FP8)
- E=256, N=512, K=2048, top-k=8 (these are config parameters, keep as-is)
- Semaphore (Semaphore)
- --speculative-token-map (keep as-is)
- --linear-attn-verify-backend triton (keep as-is)
- --hybrid-cache-checkpoints-level 2 (keep as-is)
- v3.8.0 (keep as-is)

Now I need to translate the full document. Let me work through it section by section.
</think>


# SGLang Digest — 2026-12-12

## 1. 今日要点

今天披露了一个 Mori 预填充-解码传输后端的关键安全漏洞：预填充节点 socket 接受无认证的控制消息——使用 PD 分离的团队应优先打补丁。与此同时，AMD ROCm 获得了 MXFP4 隐式 KV 编码器，为 DSA 模型带来约 39% 的存储缩减；benchmark 工具也终于修复了客户端排队时间未纳入延迟 SLO 计量的问题。

---

## 2. 发版与破坏性变更

过去 24 小时内无发版。

---

## 3. 新模型与硬件支持

| 领域 | 详情 | 链接 |
|------|------|------|
| **AMD ROCm** | MXFP4 隐式 KV 编码器 + MI350X/MI355X DSA 模型（如 Kimi-K3.1）的 Triton 稀疏 MLA 读取器 — 将隐式 KV 压缩至 **~400 B/token/layer（约 39% 缩减）** | [PR #54178](https://github.com/sgl-project/sglang/pull/54178) |
| **NVIDIA SM120** | RTX PRO 5000 72GB 的新版 Triton 3.8.0 block-FP8 配置（E=256, N=512, K=2048, top-k=8） | [PR #57498](https://github.com/sgl-project/sglang/pull/57498) |
| **Diffusion** | FA3（Hopper）上的 MiniMax-H3 和 Qwen2.5-VL 全注意力层整图视觉注意力 — window 层 **1.5–1.8× 加速** | [PR #55584](https://github.com/sgl-project/sglang/pull/55584) |
| **投机解码** | `--speculative-token-map` 现可从一次 profiling 运行的自动生成（EAGLE/NEXTN/DFLASH） | [PR #56395](https://github.com/sgl-project/sglang/pull/56395) |

---

## 4. 性能与优化

### 已合入 / 审核中

| 优化项 | 影响 | 链接 |
|-------|------|------|
| **KV move kernel 偏移量扩展至 int64** | 修复 KV pool 超过 2 GiB 时在大配置下崩溃的问题 | [PR #57331](https://github.com/sgl-project/sglang/pull/57331) |
| **HiCache 的 GPU page staging** | 新的 page-unified direct-linker 分层机制 | [PR #56252](https://github.com/sgl-project/sglang/pull/56252) |
| **Cosmos3-LiDAR 注意力融合** | 将 QK L2-norm、AxialRoPE 和 circular pad 融合为单一 kernel | [PR #56315](https://github.com/sgl-project/sglang/pull/56315) |
| **Diffusion TP2 PCIe copy-engine push** | 在非 NVLink 主机上通过 DMA 推送对端 partial 而非 SM peer read | [PR #55589](https://github.com/sgl-project/sglang/pull/55589) |
| **统一的 LogitsLayout 契约** | 重构分片 LM-head 处理逻辑；split-accept 设计的第 4 步 | [PR #56903](https://github.com/sgl-project/sglang/pull/56903) |
| **Mamba 状态驱逐保护** | 防止在混合 GDN 模型（提示长度非 64 对齐）上持续解码时因重复驱逐 Mamba checkpoint 而引发静默损坏 | [PR #55741](https://github.com/sgl-project/sglang/pull/55741) |
| **ViT CUDA graph 输出拷贝** | 修复 Qwen3-VL 等模型的 graph replay 时输出在下次执行被覆盖的问题 | [PR #57363](https://github.com/sgl-project/sglang/pull/57363) |
| **Benchmark additive queue_time** | TTFT/E2E/goodput SLO 现在正确包含客户端排队等待时间 | [PR #57335](https://github.com/sgl-project/sglang/pull/57335) |

### 进行中的 Roadmap

- **PD 分离** — 现已在大规模场景下成为默认选项；Q4 roadmap 涵盖完整 TP/PP/CP/DCP/DP-attention、HiCache 和投机解码功能对齐。 [Issue #43699](https://github.com/sgl-project/sglang/issues/43699)
- **Physical AI / 机器人 Serving** — 统一 `multimodal_gen`、`miles_diffusion`、`miles` 技术栈以支持 dVLA、WAM 和交互式世界模型。 [Issue #53203](https://github.com/sgl-project/sglang/issues/53203)
- **在线代码更新** — 热更新编辑到运行中的引擎，消除 Qwen3-8B 上约 60 秒的冷启动。 [Issue #55337](https://github.com/sgl-project/sglang/issues/55337)

---

## 5. 稳定性与回归问题

### 🔴 关键 — 今日新披露 / 可利用性未知
| 问题 | 描述 | 链接 |
|-----|------|------|
| **Mori PD 传输后端 — 无认证控制消息** | 预填充节点 socket 接受无限的 REGISTER/TRANSFER 消息且无认证，使 PD 传输路径面临无认证注入风险。 | [Issue #57486](https://github.com/sgl-project/sglang/issues/57486) |

### 🔴 静默正确性损坏
| 问题 | 描述 | 链接 |
|-----|------|------|
| **PD 分离 + EAGLE/MTP + 混合 GDN 导致静默输出乱码** | 每个 token 都是错的，但请求返回 200 且草案接受率高——在 Mooncake/NVLink 上可复现。 | [Issue #57460](https://github.com/sgl-project/sglang/issues/57460) |

### 🟡 崩溃 / CUDA 错误
| 问题 | 描述 | 链接 |
|-----|------|------|
| **Qwen3.6-35B-A3B TP2 + EP2 + NEXTN — `causal_conv1d_fn` CUDA 非法内存访问** | 负载下导致服务端崩溃；18 个 launch 中有 4 个受影响。 | [Issue #56751](https://github.com/sgl-project/sglang/issues/56751) |
| **EP2（TP2+EP2）在 Qwen3.8-Flash-Next NVFP4（RTX PRO 6000，sm_120）上崩溃** | 张量并行 kernel 非法内存访问。 | [Issue #44291](https://github.com/sgl-project/sglang/issues/44291) |
| **HiCache Mamba 状态驱逐损坏混合模型** | 当 decode 跨过 `--hybrid-cache-checkpoints-level 2` 的 Mamba 追踪边界时，相同重复请求恢复 0 token。 | [Issue #51901](https://github.com/sgl-project/sglang/issues/51901) |

### 🟡 指标 / 基准测试缺陷
| 问题 | 描述 | 链接 |
|-----|------|------|
| **Benchmark 未将客户端排队计入 TTFT/E2E/goodput** | Semaphore 等信号量等待对 SLO 计量器不可见；开环负载下延迟被低估。修复待 PR #57335 合入。 | [Issue #57332](https://github.com/sgl-project/sglang/issues/57332) |
| **SM120 MTP 配方缺少 `--linear-attn-verify-backend triton`** | 禁用了无损 GDN ring，在 RTX PRO 6000 / RTX 5090 上牺牲约 12% KV pool。 | [Issue #57333](https://github.com/sgl-project/sglang/issues/57333) |

### CI / 基础设施
- **Flaky 测试 & CI 基础设施故障** — 定时 main 分支运行中 2 个 broken、9 个 flaky、903 个近期已修复。 [Issue #42752](https://github.com/sgl-project/sglang/issues/42752)、[Issue #17050](https://github.com/sgl-project/sglang/issues/17050)
- CUDA coredump 自动采集持续高量（435 个追踪事件）。 [Issue #26340](https://github.com/sgl-project/sglang/issues/26340)

---

## 6. 对应用开发者的影响

| 要点 | 详情 |
|------|------|
| **需要安全补丁** | 若运行 PD 分离（现已是大规模场景的默认选项），请关注 Mori 后端认证问题的修复 #57486——在补丁发布前，将预填充节点 socket 视为潜在暴露面。 |
| **验证混合 GDN + PD + 投机解码组合** | 静默输出损坏 bug（#57460）意味着请求返回 200 但产出垃圾结果。若你运行此组合（Qwen3.5 类混合模型 + PD 分离 + EAGLE/MTP），请在信任结果前验证输出。 |
| **排队时间现已可见** | PR #57335 合入后，benchmark 数字将反映包含客户端背压的真实端到端延迟——负载下 TTFT/E2E 数值会更高但更准确。 |
| **AMD MI350X/MI355X 用户现在即可受益** | MXFP4 KV 编码器（约 39% 缩减）正在审核中，可通过 PR #54178 提前测试 DSA 模型。 |
| **冷启动迭代仍有约 60 秒** | 在线代码更新 roadmap（#55337）尚未合入——开发 GPU 上的迭代仍需支付完整冷启动代价。 |
| **RTX PRO 5000 72GB 现已有调优 MoE 内核** | 若你在 SM120 硬件上运行，PR #57498 补全了缺失的 block-FP8 Triton 配置——预计对 256-expert MoE 模型有吞吐量提升。 |

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

<think>The user wants me to translate an English technical report into Simplified Chinese. Let me translate this carefully, following all the rules:

1. Output ONLY the translation, no preamble or explanation
2. Preserve the Markdown structure exactly
3. Keep URLs, links, code, numbers, dates as-is
4. Keep project names, repository slugs, etc. in original form
5. Use natural technical Chinese register

Let me go through and translate section by section:

**Section 1: Today's Highlights**
- Focus on translating naturally
- Multi-GPU/speculative decoding → 多GPU/投机解码
- disk cache → 磁盘缓存
- IBM zDNN memory-mapped backend → IBM zDNN 内存映射后端
- BF16, VNNI, AMD RDNA flash attention → keep as technical terms

**Section 2: Releases**
- Simple translation

**Section 3: New Model & Hardware Support**
- Table translation
- Keep technical terms and PR numbers

**Section 4: Performance & Optimization**
- Table translation

**Section 5: Stability & Regressions**
- Table translation
- Keep issue numbers and status

**Section 6: What This Means for Application Developers**
- Several bullet points to translate
- Draft-MTP (speculative decoding) → Draft-MTP（投机解码）
- layer-split → 层切分
- single-GPU → 单GPU
- Disk cache → 磁盘缓存
- SYCL users on Intel Arc B580 → Intel Arc B580 上的 SYCL 用户
- MoE models → MoE 模型
- BF16 state-space model → BF16 状态空间模型
- Vulkan/AMD RDNA users → Vulkan/AMD RDNA 用户
- flash-attention → Flash Attention
- quantization experiments → 量化实验
- PTQ1_0 → PTQ1_0
- 1.75 b/w → 1.75 b/w


I'll focus on maintaining the technical Chinese newsletter style while translating the project overview. The goal is to create a translation that feels natural to Chinese developers, preserving technical precision and the original document's structure.

I'll concentrate on the technical nuances of multi-GPU and speculative decoding technologies, ensuring the translation captures the essence of hardware acceleration and inference optimization. The key will be accurately representing complex technical concepts while keeping the language concise and professional.

The translation needs to reflect the technical depth of the original English report, particularly around CUDA configurations and model inference strategies. I'll prioritize maintaining the technical accuracy of terms like draft-MTP and layer-split configurations.

For the server-side persistent KV cache implementation, I'll emphasize the performance improvements in reducing computational overhead during model inference sessions. The key focus will be on how this feature streamlines repeated processing tasks.

The new IBM zDNN memory-mapped backend represents a significant architectural advancement, demonstrating substantial memory efficiency gains through its innovative weight mapping approach. The BF16 convolution depthwise implementation on Vulkan further optimizes computational performance by eliminating CPU fallback mechanisms.

The performance optimization strategy highlights disk cache mechanisms, with special attention to BF16 dot product operations on CPU architectures lacking AVX512-BF16 instruction support. This targeted optimization reduces unnecessary computational conversions and enhances overall processing efficiency.

Flash attention on AMD RDNA GPUs introduces critical shared memory staging capabilities, particularly benefiting larger head size configurations beyond 256 elements. The CUDA implementation focusing on quantized key-value representations in tile kernels promises accelerated decoding through direct quantized memory access.

Emerging techniques like VNNI microkernel optimizations on CPU platforms show promising throughput improvements, especially for quantized inference models like IQ2_XXS on Microsoft Visual C++ compilers.

Advanced memory management strategies are emerging, including zero-copy host-mapped GPU pathways for sparse attention computations and physical expert bank deduplication across model layers. These innovations aim to optimize memory utilization in large language models.

Emerging backend support for IBM zSeries systems now enables memory-mapped weights, potentially reducing memory overhead by approximately 2.45 times. The zDNN backend (#34478) represents a significant breakthrough in efficient model deployment.

Performance optimizations focus on addressing critical CUDA memory access challenges, particularly during token prefill and multi-GPU configurations. These improvements target high-severity stability issues like illegal memory access and prefill performance regressions on V100 (sm_70) architectures.

Emerging optimization strategies include SYCL backend enhancements for Intel Arc platforms, addressing BF16 batch matrix multiplication limitations and potential model crash scenarios. The innovations span Vulkan vision encoder improvements and AMD RX 580 memory management refinements.

Key implementation priorities include resolving multi-GPU layer-split configurations for speculative decoding, preparing for imminent disk cache deployment, and recommending single-GPU strategies for more reliable speculative decode workloads. Special caution is advised for Intel Arc B580 users to avoid MoE models until compatibility challenges are fully addressed.

Promising technical developments include upcoming BF16 support for state-space models and anticipated performance gains in Flash Attention implementations for Vulkan and AMD RDNA platforms, with PTQ1_0 emerging as a compelling ultra-low bit-width quantization solution.
</think>


# llama.cpp 动态速报 — 2026-12-12

## 1. 今日要闻

本周项目在多 GPU / 投机解码稳定性方面非常活跃——多个 issue 报告了 Draft-MTP 与 CUDA 非法内存访问以及多 GPU 层切分相关的回归问题。功能方面，磁盘缓存实现（#32303）持续推进，新的 IBM zDNN 内存映射后端 PR 已提交，针对 BF16、VNNI 和 AMD RDNA Flash Attention 的多项内核优化正在评审中。

## 2. 版本发布与破坏性变更

- **本周无新版本发布**（最新稳定版仍为 `1.1.0-dev` / `1.1.1`）。

## 3. 新模型与硬件支持

| 项目 | 描述 | PR/Issue |
|------|-------------|----------|
| **PTQ1.0 量化** | group size 128 的三元量化，1.75 比特/权重，与现有 TQ1_0 不同 | [#29672](https://github.com/ggml-org/llama.cpp/pull/29672) |
| **SM120 CUTLASS MoE prefill** | 通过 CUTLASS W4A4 内核在 NVIDIA H100/H200 上实验性支持 NVFP4/MXFP4 | [#26704](https://github.com/ggml-org/llama.cpp/pull/26704) |
| **IBM zDNN mmap 支持** | IBM zSeries 的新 GGML 后端现已支持内存映射权重，减少约 2.45× 内存占用 | [#34478](https://github.com/ggml-org/llama.cpp/pull/34478) |
| **Vulkan BF16 conv_2d_dw** | Vulkan 上的深度可分离卷积现在支持 bfloat16，移除了 CPU 回退路径 | [#34476](https://github.com/ggml-org/llama.cpp/pull/34476) |

## 4. 性能与优化

| 领域 | 改动 | 影响 | PR/Issue |
|------|--------|--------|----------|
| **磁盘缓存** | 服务器端持久化 KV 缓存，支持运行期哈希 | 跨会话减少重复 prefill 开销 | [#32303](https://github.com/ggml-org/llama.cpp/pull/32303) |
| **BF16 点积（CPU）** | 在无 AVX512-BF16 的 x86 平台上为 BF16 GEMM 保留 F32 激活值 | 消除冗余的 F32↔BF16 转换 | [#31878](https://github.com/ggml-org/llama.cpp/pull/31878) |
| **AMD RDNA Flash Attention** | 在 AMD RDNA 上启用 KV 共享内存暂存（标量路径） | head size ≥ 256 时吞吐量大幅提升 | [#28507](https://github.com/ggml-org/llama.cpp/pull/28507) |
| **CUDA q4_0/q8_0 K/V tile 内核** | Tile 内核现在直接读取量化 KV，无需完整反量化 | 低精度 KV 缓存时解码速度更快 | [#31234](https://github.com/ggml-org/llama.cpp/pull/31234) |
| **VNNI 微内核（CPU）** | 在 tiled VNNI 路径中广播权重和 scale | MSVC 上 IQ2_XXS 吞吐量提升 19% | [#34472](https://github.com/ggml-org/llama.cpp/pull/34472) |
| **稀疏 KV 卸载** | 稀疏注意力主 KV 的零拷贝主机映射 GPU 路径 | 降低稀疏 MoE 模型的 VRAM 压力 | [#33774](https://github.com/ggml-org/llama.cpp/pull/33774) |
| **MoE 缓存去重** | 跨循环 MoE 层去重物理专家 banks | 循环架构的缓存命中率更高 | [#33130](https://github.com/ggml-org/llama.cpp/pull/33130) |
| **SYCL lightning indexer** | lightning indexer 的 XMX 和向量内核优化 | Intel GPU 上 top-k 路径更快 | [#31313](https://github.com/ggml-org/llama.cpp/pull/31313) |

## 5. 稳定性与回归问题

| 严重性 | 问题 | 详情 | 状态 | PR 修复 |
|----------|-------|--------|--------|--------|
| 🔴 高 | [#27428](https://github.com/ggml-org/llama.cpp/issues/27428) | Draft-MTP 在 **多 GPU 层切分** 上 prompt 吞吐量减半（单 GPU 正常） | OPEN | — |
| 🔴 高 | [#33673](https://github.com/ggml-org/llama.cpp/issues/33673) | Qwen4-35B-A3B 上 draft-MTP depth ≥ 2 时 CUDA 非法内存访问 | OPEN | — |
| 🔴 高 | [#33871](https://github.com/ggml-org/llama.cpp/issues/33871) | Qwen4-35B-A3B 上 Flash Attn 在约 20K token prefill 时 CUDA 非法内存访问 | OPEN | — |
| 🔴 高 | [#34470](https://github.com/ggml-org/llama.cpp/issues/34470) | 32 GB RAM / 64 GB VRAM 系统上 `--cpu-moe` 崩溃 | OPEN | [#34471](https://github.com/ggml-org/llama.cpp/pull/34471) 已合并 |
| 🟠 中 | [#32810](https://github.com/ggml-org/llama.cpp/issues/32810) | V100 (sm_70) 混合 GDN 模型 prefill 回归：v1.0 中 FATTN 配置使 nbatch_V2 减半 vs 0.4.1 | OPEN | — |
| 🟠 中 | [#32245](https://github.com/ggml-org/llama.cpp/issues/32245) | V100 上 v1.0.0 对比 v0.8.0 prefill 性能大幅下降 | OPEN | — |
| 🟠 中 | [#33940](https://github.com/ggml-org/llama.cpp/issues/33940) | SYCL BF16 批处理 MUL_MAT 回退到逐切片 GEMM → Arc 上约 5 t/s | OPEN | — |
| 🟠 中 | [#34214](https://github.com/ggml-org/llama.cpp/issues/34214) | Arc B580 自 b13039 起所有 MoE 模型崩溃（XMX 兼容层） | OPEN | — |
| 🟠 中 | [#33970](https://github.com/ggml-org/llama.cpp/issues/33970) | `--cache-ram` 在内存紧张机器上逐出 mmap 的 MoE experts → 延迟从秒级增至分钟级 | CLOSED | — |
| 🟡 低 | [#31836](https://github.com/ggml-org/llama.cpp/issues/31836) | Vulkan GLM-OCR 视觉编码器在 Intel Arc A380 上输出乱码 | OPEN | — |
| 🟡 低 | [#34033](https://github.com/ggml-org/llama.cpp/issues/34033) | RX 580 上 Vulkan 回归：内存使用增加导致命令提交失败 | OPEN | — |

## 6. 对应用开发者的意义

在 **多 GPU CUDA 部署** 上，draft-MTP（投机解码）在层切分配置下存在 **严重的 prefill 回归问题**（#27428）。在问题解决前，单 GPU 部署是投机解码工作负载的更可靠选择。

**磁盘缓存即将落地（#32303）** 将为带重复 prompt 前缀的聊天/补全 API 带来巨大收益——缓存前缀可实现近乎零 prefill 延迟，无需重新加载模型。

**Intel Arc B580 上的 SYCL 用户** 应暂避 MoE 模型，直到 XMX 兼容层回归（#34214）问题解决。BF16 状态空间模型支持（#34215）正在推进，将支持在 CUDA 上以 BF16 运行 Qwen4 的 gated-delta-net 层。

**Vulkan/AMD RDNA 用户** 可以期待 Flash Attention 共享内存暂存启用（#28507）带来的显著性能提升。

对于 **量化实验**，PTQ1_0（#29672）提供了极低比特率选项（1.75 b/w），适合内存受限的边缘部署场景。

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

<think>The user wants me to translate the technical report into Simplified Chinese while preserving all the formatting, structure, and technical terms. Let me carefully translate this maintaining all the markdown structure and technical accuracy.

Key points to remember:
1. Only output the translation, no preamble or explanation
2. No markdown fences around the whole output
3. Preserve all Markdown structure exactly
4. Keep URLs, links, numbers, dates, issue/PR numbers verbatim
5. Keep technical identifiers untranslated
6. Use natural technical Chinese register

Let me translate section by section:

**Ollama Digest — 2026-12-12** → Ollama 每日动态 — 2026-12-12

Let me work through this carefully, maintaining the tone of a Chinese developer newsletter.
</think>


# Ollama 每日动态 — 2026-12-12

## 1. 今日要点

过去 24 小时内，Ollama 项目在 Qwen4/3.8 MoE 架构的 MLX Runner 优化上投入了大量工作，多个 Metal 内核 PR 相继落地。捆绑的 llama-server 发现了严重的性能回退：非连续 KV Cache 槽位下并发请求的吞吐量下降约 43%，修复工作正在进行中。影响设备序号分配和 Qwen 工具调用解析的两个正确性 bug 已提交或合并 PR 修复。

---

## 2. 版本发布与破坏性变更

过去 24 小时内无新版本发布。无破坏性变更。

---

## 3. 新模型与硬件支持

| 项目 | 详情 | 链接 |
|------|------|------|
| **Inkling 2 Small** | 新架构注册：48 层、48 查询头/8 KV 头、384 个专家，Mini 的无循环变体 | [PR #20371](https://github.com/ollama/ollama/pull/20371) |
| **Qwen4 MoE on Metal** | 路由专家内核重构，不再使用 stock graph；prefill 路由改用 counting scatter 替代两次 argsort | [PR #20340](https://github.com/ollama/ollama/pull/20340) |
| **Qwen4/3.8 闪注** | QSA 融合内核用于稀疏注意力；块选择在一个 launch 中读取原始的逐头索引分数 | [PR #20342](https://github.com/ollama/ollama/pull/20342) |
| **Qwen4/3.8 MXFP8 投影** | 投影层的 Metal 内核；超连接 silu/mix 折叠到 epilogue 中 | [PR #20339](https://github.com/ollama/ollama/pull/20339) |
| **MLX 上的 NVFP4 PLE** | Apple Silicon 支持 NVFP4 PLE (n-venue) 量化；现已正确校验 33.4 GiB 需求 | [Issue #20177](https://github.com/ollama/ollama/issues/20177) |

---

## 4. 性能与优化

### 已合并 / 审核中

| PR | 领域 | 变更内容 |
|----|------|----------|
| [PR #20340](https://github.com/ollama/ollama/pull/20340) | MLX MoE 路由 | 单次 launch 完成专家选择；prefill 路由使用 counting scatter |
| [PR #20342](https://github.com/ollama/ollama/pull/20342) | MLX 注意力 | QSA 融合内核用于 Qwen4/3.8 稀疏注意力 |
| [PR #20339](https://github.com/ollama/ollama/pull/20339) | MLX 投影层 | 共享专家 launch 的 MXFP8 投影内核 |
| [PR #20385](https://github.com/ollama/ollama/pull/20385) | 测试 | synctest 替代基于定时器的 checkpoint 校验；消除 flaky deadline |

### 新建 Issue

- **[Issue #20398](https://github.com/ollama/ollama/issues/20398)** — 3 路以上并发请求时，当 KV 槽位非连续，解码吞吐量下降约 **43%**。根本原因：捆绑的 llama-server 缺少统一 KV Cache。建议：`OLLAMA_NUM_PARALLEL > 1` 时默认启用 `--kv-unified`。尚无 PR；高优先级。
- **[Issue #20402](https://github.com/ollama/ollama/issues/20402)** — Apple Silicon 上 MLX Runner：`OLLAMA_NUM_PARALLEL=4` 运行 Qwen4:35b 时上下文损坏。单请求推理不受影响。疑似与 NVFP4 内存核算变更相关。
- **[Issue #20177](https://github.com/ollama/ollama/issues/20177)** — MLX Runner 错误统计了驻留主机的 Qwen4 PLE 表，拒绝本可装入 32 GB Mac 的模型。

---

## 5. 稳定性与回退

### 严重 / 高

| 严重程度 | 问题 | 状态 | 修复 PR |
|----------|------|------|----------|
| **高** | [过滤伪设备后设备索引递增](https://github.com/ollama/ollama/issues/18772) — 跳过 BLAS 伪设备时 CUDA 计算能力与 PCI 元数据映射到错误的 GPU | Open | [PR #18773](https://github.com/ollama/ollama/pull/18773) |
| **中** | [MLX 并发上下文损坏](https://github.com/ollama/ollama/issues/20402) — Qwen4/3.8 并行请求时输出乱码 | Open | — |
| **中** | [KV Cache 吞吐量回退](https://github.com/ollama/ollama/issues/20398) — 非连续槽位下吞吐量损失约 43% | Open | — |
| **中** | [qwen2.5vl:7b 模型加载失败](https://github.com/ollama/ollama/issues/20353) — `unknown model architecture: qwen25vl`，由 mmproj 不匹配导致 | **已关闭** | 上游修复已合并 |

### 中 / 低

| 问题 | 状态 | 备注 |
|------|------|------|
| [Qwen 工具调用含 NUL 字节被拒绝](https://github.com/ollama/ollama/pull/20397) | PR 已开 | 修复保留工具调用参数中的 NUL 字节 |
| [macOS 应用回退到空的默认模型目录](https://github.com/ollama/ollama/issues/20379) | Open | 卷在登录后挂载导致静默回退 |
| [Web 搜索在额度耗尽时返回空 body](https://github.com/ollama/ollama/issues/16045) | Open | 客户端收到 200 OK 但 `content-length: 0` |
| [iGPU 内存上限为可用系统 RAM](https://github.com/ollama/ollama/pull/19670) | Open | 修正集成显卡内存核算 |

### 已解决（值得注意）

| 问题 | 处理结果 |
|------|----------|
| [Nemotron v2 MoE 崩溃](https://github.com/ollama/ollama/pull/13607) | 拉取上游 llama.cpp 修复；解决 500 ISE |

---

## 6. 对应用开发者的影响

1. **并发调优**：如果 `OLLAMA_NUM_PARALLEL > 1` 时观察到吞吐量下降，请监控非连续槽位使用情况。在 [`--kv-unified`](https://github.com/ollama/ollama/issues/20398) 默认启用之前，考虑显式设置该参数。

2. **Apple Silicon MLX 工作负载**：Qwen4/3.8 MoE 改进幅度很大但仍在完善中。这些模型在并发请求场景下可能出现上下文损坏或内存核算错误。在并发上下文 bug 修复前，在 32 GB 机器上使用 Qwen4:35b 时建议设置 `OLLAMA_NUM_PARALLEL=1`。

3. **Qwen 工具调用**：如果你的 agent 依赖 Qwen 函数调用来处理参数中的二进制数据，[PR #20397](https://github.com/ollama/ollama/pull/20397) 即将合并，将解除这类场景的限制。

4. **macOS 应用用户**：如果模型存储在登录后才挂载的卷上，当前构建会静默回退到默认（空）目录。请在卷延迟挂载后监控 `/api/tags` 并重启 Ollama。

5. **GPU 序号假设**：如果在存在 BLAS 伪设备的多 GPU 环境中运行，近期的变更可能导致 GPU 索引错位。在 [PR #18773](https://github.com/ollama/ollama/pull/18773) 合并前，请验证 CUDA 设备序号与 `nvidia-smi` 输出一致。

6. **OpenAPI 规范**：`ChatStreamEvent` schema 在最终流式响应块中缺少 `usage` 字段（[Issue #14680](https://github.com/ollama/ollama/issues/14680)）。解析流式响应的客户端需手动处理额外字段；规范更新待定。

---

*动态报告基于 2026-12-12 github.com/ollama/ollama 活动生成。*

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to:

1. Translate all the content into Simplified Chinese
2. Keep all Markdown structure (headings, tables, lists, etc.)
3. Keep URLs, code, version numbers, issue references as-is
4. Use natural technical Chinese register
5. Output ONLY the translation, no preamble or explanation

Let me translate section by section carefully:

**Title:** LiteLLM Daily Digest — 2026-12-12

**Section 1: Today's Highlights**

Three releases shipped in the last 24 hours → 过去 24 小时内发布了三个版本
Three releases shipped in the last 24 hours (v1.113.3, v1.112.5, v1.114.0-rc.3), while the community continued surfacing regressions: a **protobuf CVE** (CVE-2025-4565, unbounded recursion in pure-Python backend) affects every published LiteLLM image to date, and an **MCP `tools/list` latency regression** introduced in v1.108.0 is blocking legacy clients for 18–50 seconds. On the positive side, MCP tool-list caching is landing as a fix PR, and the DCR bridge OAuth fingerprinting bug (causing intermittent 403s on token refresh) has a fix in review.

Let me translate this naturally:

过去 24 小时内发布了三个版本（v1.113.3、v1.112.5、v1.114.0-rc.3），与此同时社区持续暴露各类回退问题：**protobuf CVE**（CVE-2025-4565，纯 Python 后端中的无界递归漏洞）影响了迄今为止发布的所有 LiteLLM 镜像，而 **MCP `tools/list` 延迟回退**（在 v1.108.0 中引入）导致遗留客户端被阻塞 18–50 秒。好消息是，MCP 工具列表缓存修复 PR 已提交，DCR bridge OAuth 指纹缺陷（导致令牌刷新时偶发 403）的修复也正在 review 中。
</think>


# LiteLLM 每日简报 — 2026-12-12

## 1. 今日要点

过去 24 小时内发布了三个版本（v1.113.3、v1.112.5、v1.114.0-rc.3），与此同时社区持续暴露各类回退问题：**protobuf CVE**（CVE-2025-4565，纯 Python 后端中的无界递归漏洞）影响了迄今为止发布的所有 LiteLLM 镜像，而 **MCP `tools/list` 延迟回退**（在 v1.108.0 中引入）导致遗留客户端被阻塞 18–50 秒。好消息是，MCP 工具列表缓存修复 PR 已提交，DCR bridge OAuth 指纹缺陷（导致令牌刷新时偶发 403）的修复也正在 review 中。

---

## 2. 版本发布与破坏性变更

| 版本 | 类型 | 说明 |
|---------|------|-------|
| **v1.114.0-rc.3** | RC | 预发布候选版；升级前请在代理配置上测试 |
| **v1.113.3** | 稳定版 | 补丁发布；使用 cosign 验证 |
| **v1.112.5** | 稳定版 | 补丁发布 |

**迁移注意事项：**
- `LITELLM_MCP_TOOLS_LIST_CACHE_TTL` 现已在 `mcp_tool_search` 和代理 search/call 路径中生效（修复了 #58156，PR #58181）——如果您依赖始终实时的工具列表，可能需要调低 TTL。
- `dcr_bridge` 会话现在使用密封的 OAuth principal 而非轮换的令牌 envelope 进行指纹识别（PR #58094）——升级后现有会话将失效；客户端需要重新认证。

镜像验证：
```bash
cosign verify \
  --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  ghcr.io/berriai/litellm:v1.113.3
```

---

## 3. 新模型与硬件支持

| 模型 / 提供商 | 功能 | PR / Issue |
|-----------------|---------|------------|
| **AI Stupid Level**（`aistupidlevel/` 提供商）| JSON 配置的 OpenAI 兼容提供商，无需自定义 `api_base` workaround | PR #47336 |
| **Azure AI Foundry MAI-Image-2.5** | 通过 `/mai/v1/images/generations` 和 `/mai/v1/images/edits` 支持图像生成与编辑；已注册 `azure_ai/MAI-Image-2.5`、`MAI-Image-2.5-Flash`、`MAI-Image-2e` | PR #29688 |
| **opencode_go/step-5、zai/glm-5.4、zai/glm-5-turbo** | 已加入成本映射表；现支持 `reasoning_effort` 参数 | PR #58096（修复了 #58076）|
| **Vercel AI Gateway extraction models** | 新增 extraction 端点支持；此前作为未知提供商被拒绝 | PR #58153（修复了 #58136）|
| **WildEdge** | OpenTelemetry v2 可观测性预设 | Issue #52290 |

---

## 4. 性能与优化

| 领域 | 变更 | 影响 |
|------|--------|--------|
| **MCP 工具列表缓存** | `mcp_tool_search` 和代理 search/call 现已遵循 `LITELLM_MCP_TOOLS_LIST_CACHE_TTL`；此前每次搜索都会重新列出所有上游工具（每服务器 2–7 秒，11 台服务器 = 每次搜索约 22–77 秒）| **高** — 多 MCP 服务器部署的每次请求延迟尖峰将被消除 |
| **语义路由层构建去重** | 冷启动取消不再触发重复构建和 embedding 调用（应用了 AutoRouter 中的共享构建任务模式）| 减少计算浪费和启动延迟 |
| **Langfuse OTEL 属性长度上限** | `OTEL_SPAN_ATTRIBUTE_VALUE_LENGTH_LIMIT` 现已应用于 `langfuse.observation.input/output`；防止编码代理 trace 中出现数 MB 的载荷 | 减少自托管 Langfuse 的 OTLP 载荷大小 |
| **Gemini 多模态 function 响应** | 修复了转换逻辑，将 `media` 部分嵌套在 `function_response.parts` 而非同级 `inline_data` 下 | 多模态工具结果正确性修复 |
| **Router `fetch_stream` 失败回调** | Gemini/Vertex 延迟流的 `fetch_stream()` 失败现触发失败回调和冷却期 | 正确恢复熔断行为 |

---

## 5. 稳定性与回退问题

### 🔴 关键 / P1

| 问题 | 严重级别 | 状态 | 修复 PR |
|-------|----------|--------|--------|
| **MCP `tools/list` 在遗留订阅监听器上阻塞 18–50 秒**（v1.108.0 升级后）| P1 | Open | — |
| **JSON 定义的 openai 类提供商若模型不在目录中默认丢失 tools** | P1 | Open | — |
| **Anthropic `/model` 配合第三方 `api_base` 收到客户端 OAuth token 而非部署的 `api_key`**（涉及安全影响）| P1 | Open | — |
| **Azure Responses API（`/openai/responses`）绕过路由器直接路由到 `api.openai.com`** | P1 | Open | — |
| **MCP dcr_bridge 中继臂违反 RFC 9207** — 上游重定向 `iss` 与网关提供的 issuer 不匹配 | P1 | Open | PR #58094（review 中）|

### 🟠 高优先级 / P2

| 问题 | 严重级别 | 状态 | 修复 PR |
|-------|----------|--------|--------|
| **所有已发布镜像中的 Protobuf 5.29.6** — 受 CVE-2025-4565 影响（无界递归）；`grpcio-status` 1.71.2 和 `google-generativeai` 的 pin 阻塞了升级路径 | P2 | Open | — |
| **max_budget 允许 11 次调用而预算只够 9 次**（11 × $0.0004512 = $0.0049632 vs $0.0045 限额）| P2 | Open | — |
| **`/v1/messages` 发送到 Bedrock 后在客户端断开时继续生成**（`ANTHROPIC_MESSAGES_MAX_DETACHED_STREAM_DRAINS=0` 无效）| P2 | Open | — |
| **`/v1/messages` 在 Anthropic → OpenAI 转换时丢失 `is_error` 标志**（工具结果错误位丢失）| P2 | Open | — |
| **MCP 工具执行失败丢失 `is_error` 标志** — 未传播到 Anthropic `tool_result` 消息 | P2 | Open | — |
| **Router `fetch_stream` 对 Gemini/Vertex 延迟流跳过失败回调和冷却期** | P2 | Open | — |
| **Sticky session 不生效** — Router 总是将请求发送到不同端点 | P2 | Open | — |
| **Gemini 请求偶发失败，出现 503 或 `APIConnectionError`** | P2 | Open | — |
| **Redis 启动竞态** — 协调 Redis 仅在启动时探测一次；失败后各 Pod 的预算独立运行无期限 | P2 | Open | — |
| **Azure AI 模型通过 OpenWebUI 时超出上下文窗口限制** 尽管使用默认参数 | P2 | Open | — |
| **Anthropic 响应缺少 usage 对象** 触发重试并返回 HTTP 500 | P2 | Open | — |
| **仅支持 A2A 1.0 的上游代理** — `GetTask` 降级到 0.3 并返回 HTTP 500 | P2 | Open | — |
| **Vertex AI `agent_engine` 静默丢弃 image/file/audio 内容部分**（HTTP 200，但返回伪造答案）| P2 | Open | — |

### ✅ 今日关闭

| 问题 | 状态 | 摘要 |
|-------|--------|-------|
| #51452 `ModelNotMappedError` | Closed | — |
| #42111 `/v1/audio/speech` 在 OpenRouter 上失败 | Closed | — |

---

## 6. 对应用开发者的影响

### 立即行动项

1. **需要安全补丁** — 所有已发布的 LiteLLM 镜像使用 protobuf 5.29.6（CVE-2025-4565）。如果您直接运行 `ghcr.io/berriai/litellm`，请关注补丁版本发布，或在依赖链解除阻塞后使用 `protobuf>=6.31.1` 重新构建镜像。

2. **v1.108.0+ 上的 MCP 用户且使用遗留 SDK** — `tools/list` 对发送 `notifications/initialized` 且协议为 2026 年前版本（如 Open WebUI）的客户端极慢。建议降级到 v1.106.6 或等待修复。

3. **Azure Responses API 用户** — 通过 LiteLLM 使用 Responses 端点（`/openai/responses`）时请勿使用官方 Azure OpenAI 客户端，因为它会绕过路由器直接调用 OpenAI。请改用 LiteLLM 的原生 `azure_ai/` 模型名称。

4. **有令牌预算的多租户团队** — P2 超支 bug 意味着预算限制并不精确；小额预算可能超出约 10%。请通过 `SpendLog` 追踪消费，不要将 `max_budget` 作为关键计费流程中的硬性上限。

5. **MCP 工具列表缓存** — 如果您有多个 MCP 服务器，PR #58181 合并后适当设置 `LITELLM_MCP_TOOLS_LIST_CACHE_TTL` 将大幅降低 `mcp_tool_search` 延迟。

### 功能机会

- **WildEdge OTEL 预设**（PR #52290）— 如果您使用 WildEdge.dev 进行可观测性，现可将 LiteLLM traces 直接接入。
- **决策模型 Guardrail 优化**（P3 功能，#52255）— 提议仅对新消息进行筛选；如果长对话延迟是痛点，请关注此 issue。
- **团队月度令牌预算**（P3 功能，#44555）— 如果您需要独立于模型价格的配额，请追踪此功能。

---

*简报基于 2026-12-12 github.com/BerriAI/litellm 的活动生成。所有 issue/PR 链接均指向 BerriAI/litellm 仓库。*

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

<think>The user wants me to translate a technical digest report from English to Simplified Chinese. Let me carefully translate this following the rules:

1. Output ONLY the translation - no preamble or explanation
2. Preserve Markdown structure exactly
3. Keep URLs, link targets, code spans, numbers, dates verbatim
4. Keep project names, repository slugs, usernames, version tags, file paths and API/config identifiers in their original form
5. Use natural technical Chinese register

Let me translate section by section:

---

# Unsloth Digest — 2026-12-12

## 1. 今日要闻

## 2. Releases & Breaking Changes

## 3. New Model & Hardware Support

## 4. Performance & Optimization

### Landed (merged PRs)

### Open (in review)

## 5. Stability & Regressions

## 6. What This Means for Application Developers

Let me translate carefully:

---

# Unsloth Digest — 2026-12-12

# Unsloth 速报 — 2026-12-12

## 1. Today's Highlights

## 1. 今日要闻

Unsloth released v0.1.934-beta patching Qwen4 regressions introduced by the llama.cpp bundling in v0.1.933-beta. Multiple users report severe speed regressions on consumer GPUs (RTX 3060, RX 6800 XT) after the latest desktop update, with throughput dropping 2–3×. On the PR side, core training work landed for ROCm 8-bit AdamW (7 ms vs 320 ms per step on Qwen3-1.7B on a 7900 XTX), FP8 expert retention on sm80/sm86 hardware, and a partial revert of the Qwen4 expert-cache spill logic.


Unsloth 发布了 v0.1.934-beta，修复了 v0.1.933-beta 中因捆绑 llama.cpp 而引入的 Qwen4 回归问题。多位用户报告最新桌面版更新后在消费级 GPU（RTX 3060、RX 6800 XT）上出现严重性能下降，吞吐量下降 2–3 倍。PR 方面，ROCm 8 位 AdamW 核心训练工作已完成（Qwen3-1.7B 在 7900 XTX 上每步从 320ms 降至 7ms）、sm80/sm86 硬件上的 FP8 专家保留机制，以及对 Qwen4 专家缓存溢出逻辑的部分回滚。

## 2. 发布与破坏性变更

## 2. 发布与破坏性变更

| 版本 | Tag | 摘要 | 链接 |
|---------|-----|---------|------|
| v0.1.934-beta | patch | Qwen4 修复 + Monitor（跟进 933 的回归问题） | [#22854](https://github.com/unslothai/unsloth/issues/22854) |
| v0.1.933-beta | minor | Qwen4 GGUF 训练在 22GB T4 上提速 1.4 倍；实时 Monitor；角色语音和 10 个新角色；Mac 上 Qwen4 提速 72% | [发布说明](https://unsloth.ai/docs/get-started/fine-tuning-llms-guide/gguf-training) |

| 版本 | Tag | 摘要 | 链接 |
|---------|-----|---------|------|
| v0.1.934-beta | patch | Qwen4 修复 + Monitor（跟进 933 的回归问题） | [#22854](https://github.com/unslothai/unsloth/issues/22854) |
| v0.1.933-beta | minor | Qwen4 GGUF 训练在 22GB T4 上提速 1.4 倍；实时 Monitor；角色语音和 10 个新角色；Mac 上 Qwen4 提速 72% | [发布说明](https://unsloth.ai/docs/get-started/fine-tuning-llms-guide/gguf-training) |

**升级注意：** v0.1.933 捆绑的新版 llama.cpp 运行时是导致持续速度回归的根本原因。v0.1.934 部分解决了这些问题。遭遇 2–3 倍吞吐量下降的桌面用户应升级到 0.1.934。

## 3. 新模型与硬件支持

## 3. 新模型与硬件支持

| 模型 / 格式 | 变更 | 说明 |
|----------------|---------|---------|
| **Qwen4（全量 GGUF）** | 核心开发重点；GGUF 训练现已支持 Kaggle 双 T4；Mac（Metal）上提速 72% | [发布说明](https://unsloth.ai/docs/get-started/fine-tuning-llms-guide/gguf-training) |
| **Qwen4（所有尺寸，GGUF）** | 核心开发重点；GGUF 训练现已支持 Kaggle 双 T4；Mac（Metal）上提速 72% | [发布说明](https://unsloth.ai/docs/get-started/fine-tuning-llms-guide/gguf-training) |
| **Nanbeige/Nanbeige4.3-3B-GGUF** | 社区请求支持一级模型 | [#23053](https://github.com/unslothai/unsloth/issues/23053) |
| **Tesla P4（sm_61 / Pascal）** | 确认与现代 PyTorch 技术栈不兼容；需要遗留技术栈和手动固定版本 | [#3868](https://github.com/unslothai/unsloth/issues/3868) |
| **ROCm（AMD gfx1100 / 7900 XTX）** | 8 位/32 位 AdamW 现通过 Unsloth 的 Triton 内核而非 bitsandbytes 运行 | [#23102](https://github.com/unslothai/unsloth/pull/23102) |

## 4. 性能与优化

## 4. 性能与优化

### Landed (merged PRs)

### 已合并 PR

| PR | 领域 | 详情 |
|----|------|--------|
| [#23102](https://github.com/unslothai/unsloth/pull/23102) | ROCm 优化器 | gfx1100 上 8 位/32 位 AdamW：Qwen3-1.7B 每步 **~320ms → 7ms**（17.4M 参数，392 LoRA r16 权重） |
| [#23098](https://github.com/unslothai/unsloth/pull/23098) | TP/EP | 不均匀专家分割（如 128 专家 + ep=3）现在仅构建本地填充分片而非零拷贝拼接 |
| [#23082](https://github.com/unslothai/unsloth/pull/23082) | Qwen4 内存 | 溢出 Qwen4 加载时，以专家缓存换取 Auto 上下文；后被 [#23100](https://github.com/unslothai/unsloth/pull/23100) 部分回滚 |
| [#23107](https://github.com/unslothai/unsloth/pull/23107) | 反量化缓存 | 自动模式关闭时清空 NF4 反量化缓存预算，即使缓存为空 |
| [#23104](https://github.com/unslothai/unsloth/pull/23104) | LTX-2.5 视频 | 空闲批次编译现遵循 `video_batch.max_rows()` 并释放输入克隆 |
| [#23106](https://github.com/unslothai/unsloth/pull/23106) | ROCm TP | 张量并行复制去噪器分片前共享映射权重 |
| [#23093](https://github.com/unslothai/unsloth/pull/23093) | FSDP2 + PP | FSDP2 与流水线并行：新形状评估期间不再丢失累积梯度（torch 2.12+） |
| [#23096](https://github.com/unslothai/unsloth/pull/23096) | QAT NVFP4 | torchao < 0.18 时在 `torch.compile` 下为每专家 NVFP4 提供回退 |

### Open (in review)

### 评审中

| PR | 领域 | 详情 |
|----|------|--------|
| [#23114](https://github.com/unslothai/unsloth/pull/23114) | FP8 训练 UI | 将 `UNSLOTH_FP8_EXPERTS_KEEP_SM80` 公开为 Studio 训练请求字段 |
| [#23109](https://github.com/unslothai/unsloth/pull/23109) | FP8 torch.compile | 显式将块大小传递给 `FP8BlockQuantLinear`（torch 2.10 `torch.compile` 追踪需要） |
| [#23113](https://github.com/unslothai/unsloth/pull/23113) | TP 训练 | 数据并行 > 1 训练中，在 `all_gather_into_tensor` 前分离指标 |
| [#23100](https://github.com/unslothai/unsloth/pull/23100) | Qwen4 缓存 | 专家缓存无法启动时跳过溢出 Qwen4 的缓存共享上限 |
| [#23108](https://github.com/unslothai/unsloth/pull/23108) | NF4 偏置 | 在四舍五入前在 NF4 行 GEMV 内添加偏置（消除 fp16 上的独立偏置操作） |

## 5. 稳定性与回归

## 5. 稳定性与回归

| # | 严重程度 | 问题 | 状态 | 修复 PR |
|---|----------|-------|--------|--------|
| 🔴 | **严重** | Qwen4-35B-A3B (IQ3_XXS) 在 RX 6800 XT 上吞吐量从 **49 t/s 降至 18–20 t/s**，源于 0.1.933 中 llama.cpp 更新 | OPEN | v0.1.934-beta（部分） |
| 🔴 | **严重** | 12/11 更新后 RTX 3060 速度从 **70 t/s 降至 20 t/s** | OPEN | v0.1.934-beta（部分） |
| 🟠 | **高** | Windows 多 GPU GGUF 解码 **约慢 12 倍**：GPU 困在 P8（210 MHz） | OPEN | — |
| 🟠 | **高** | ExLlamaV3（tabbyapi）引擎加载 EXL3 量化模型失败 | CLOSED | — |
| 🟡 | **中** | AMD QLoRA 训练后 Qwen4-35B-A3B GGUF 合并导出在 PLE/ngram 嵌入张量映射上失败 | OPEN | — |
| 🟡 | **中** | Windows AMD：加载 Qwen4-35B-A3B 后 Strata 引擎因 CP932 编码错误退出 | OPEN | — |
| 🟡 | **中** | 某些 `audio.cpp` 模型的 VRAM 估算过高，导致小模型无法加载 | OPEN | — |
| 🟡 | **中** | OpenAI 兼容流中每条消息的服务器时序指标缺失 | OPEN PR | [#23110](https://github.com/unslothai/unsloth/pull/23110) |
| 🟢 | **低** | 对话回忆块在每条新消息时使提示前缀缓存失效 | OPEN | — |
| 🟢 | **低** | 计划任务超时，提示"模型耗时过长"（提示有效） | CLOSED | — |

## 6. 对应用开发者的意义

## 6. 对应用开发者的意义

1. **消费级 AMD/NVIDIA 桌面用户：立即升级到 0.1.934。** 0.1.933 中捆绑的 llama.cpp 导致 RX 6800 XT 和 RTX 3060 吞吐量下降 2–3 倍。若因稳定性需要锁定旧版桌面版，请持续关注相关 issue——回归影响范围可能超出这两款显卡。

2. **ROCm 用户在 8 位 AdamW 上获得约 45 倍的优化器提速**（AMD 7000 系列 gfx1100）。在 AMD GPU 上运行 LoRA 微调时，[#23102](https://github.com/unslothai/unsloth/pull/23102) 将纳入下一版本，大幅缩短训练时间。

3. **Windows 上多 GPU GGUF 现已损坏**（MoE 模型，[#22281](https://github.com/unslothai/unsloth/issues/22281)）：预期 7–9 tok/s 而非 90–110 tok/s，因 GPU 电源状态节流。当前 Windows 多 GPU GGUF 服务需等待修复或考虑 Linux。

4. **ExLlamaV3（tabbyapi）引擎用户应避免 EXL3 量化模型**——加载当前失败（[#22716](https://github.com/unslothai/unsloth/issues/22716)，已关闭）。

5. **值得关注的特性请求：** Decision Trainer 周期性检查点保存（[#22904](https://github.com/unslothai/unsloth/issues/22904)）、引擎管理 UX 改进（[#22088](https://github.com/unslothai/unsloth/issues/22088)）和自定义连接提供商增强（[#22852](https://github.com/unslothai/unsloth/issues/22852)）表明市场对 Unsloth 作为多提供商网关的需求不断增长。</think>



</details>

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*
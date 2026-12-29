# AI 基础设施日报 2026-12-29

> 生成时间: 2026-12-29 04:22 UTC | 覆盖项目: 6 个

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## 横向对比

<think>The user wants me to translate the English technical report into Simplified Chinese. Let me go through it carefully, maintaining the structure, technical terms, and natural Chinese technical register.

Let me translate section by section, keeping the technical terminology accurate and the tone natural for a Chinese developer audience.

Key considerations:
1. Keep all code references, issue numbers, project names as-is
2. Use natural technical Chinese register
3. Maintain all markdown structure including tables
4. Keep emojis
5. No markdown fences around the output
6. Preserve all links, numbers, dates verbatim

Let me translate carefully:

**Title:**
AI 基础设施生态系统周报 — 2026-12-29

**Section 1: Ecosystem Overview**
The current section discusses how the AI inference infrastructure is converging on a multi-tier memory hierarchy for cost reduction, with KV cache offloading and CPU/NVRAM tiering emerging as primary research frontiers across vLLM and SGLang.

Quantization is accelerating beyond INT8 into more granular formats like MXFP4, FP4, and IQ variants with hardware-specific kernels on Rubin, RDNA, and AMD gfx950. The Rust frontend rewrite in vLLM and the bitsandbytes-free 4-bit inference path in Unsloth signal a broader shift toward eliminating fragile Python-layer bottlenecks. Meanwhile, the LiteLLM and Ollama layers continue consolidating the API gateway and local runtime stories, with LiteLLM patching credential-handling regressions and Ollama shipping a 70% ROCm package reduction alongside CUDA machine-code pre-compilation—changes that materially reduce deployment friction for GPU operators.

**Section 2: Activity Comparison**
Now I'm looking at the activity comparison across projects, starting with vLLM which has 141 issues with 27 in flight, and around 20 PRs in review with 6+ merged. SGLang shows around 36 issues with 3 active RFCs and roughly 12 PRs in review with 4+ merged, while llama.cpp has about 50 issues with 6 marked as high-severity.

Generating comparison table... 现在看各项目支持的模型，DeepSeek-V4.1-Flash在vLLM和SGLang上都有支持，分别有BF16后备和gfx950优化，BitNet b1.58 2B4T只在llama.cpp上可用，Qwen3.8-27B在vLLM和SGLang上支持但后者有吞吐量崩溃问题。看起来vLLM在分布式服务方面领先，SGLang在AMD ROCm优化上有优势。

llama.cpp在模型格式覆盖范围最广，Ollama在开发者多模态工作流上最强。性能优化主要集中在五个方向：KV缓存多层级管理、量化与硬件特定内核、分离式服务、减少冷启动时间和Agent工具调用正确性。KV缓存多层级是当前最关键的优化方向。

vLLM在offloading架构上领先，SGLang在AMD/HiCache上领先，但两者都在解决PD分离时KV传输延迟超过10毫秒的问题。AMD ROCm的差距正在缩小，量化方案也在分化成多个方向，不再统一。现在进入安全层面的分析。
</think>


# AI 基础设施生态系统周报 — 2026-12-29

---

## 1. 生态系统概览

当前 AI 推理基础设施层正围绕多级内存层次结构加速收敛，KV 缓存卸载和 CPU/NVRAM 分层作为成本削减的主要手段，同时出现在 vLLM 和 SGLang 的核心议程上。量化正在从 INT8 向 MXFP4、FP4 和 IQ 变体演进，针对 Rubin、RDNA 和 AMD gfx950 等不同硬件架构推出专用内核。vLLM 的 Rust 前端重写以及 Unsloth 绕过 bitsandbytes 的 4-bit 推理路径，共同揭示了行业对消除脆弱 Python 层瓶颈的广泛诉求。同时，LiteLLM 和 Ollama 层继续巩固各自的 API 网关和本地运行时定位——LiteLLM 在修补凭证处理相关的回归问题，Ollama 则在实现 ROCm 包体积缩减 70% 和 CUDA 机器码预编译的同时，大幅降低了 GPU 运维侧的部署门槛。

---

## 2. 活跃度横向对比

| 项目 | Issues（总计 / 进行中） | PRs Merged（24h） | Releases（24h） | CI 健康度 |
|---------|--------------------------|-----------------|----------------|-----------|
| **vLLM** | 141 / 27 in top-30 | ~20 个 PR 在审，约 6 个已合入 | 无 | ⚠️ `torch.compile` 缓存复用存在不稳定性（#29440） |
| **SGLang** | ~36 / 3 个活跃 RFC | ~12 个 PR 在审，约 4 个已合入 | 无 | 🔴 1 个 broken，19 个 flaky（#17050） |
| **llama.cpp** | ~50 / 6 个高危 | ~15 个 PR 在审，约 9 个已合入 | 9 次提交（无 tag） | ⚠️ AMD Vulkan / Intel Arc 回归问题待解 |
| **Ollama** | ~51 / 4 个 critical | ~18 个 PR 在审，约 6 个已合入 | 无 | ⚠️ 0.40.21 冷启动性能回退已确认 |
| **LiteLLM** | ~51 / 2 个 critical | ~20+ 个 PR 在审，约 10 个已合入 | `rc/1.117.0` 进行中 | ⚠️ v1.114.1 回归问题待解 |
| **Unsloth** | ~40 / 3 个 critical | ~14 个 PR 在审，约 6 个已合入 | v0.1.943-beta | ⚠️ RTX 3060 / P100 回归问题待解 |

**要点：** 本期周报涉及的所有项目均存在至少一个活跃的回归或 critical 问题。SGLang 在 CI 追踪上最为规范（明确披露了 broken/flaky 计数），而 Ollama 和 LiteLLM 则因凭证处理和计费逻辑漏洞而拥有最大的潜在影响面。

---

## 3. 模型支持竞赛

| 模型 / 架构 | vLLM | SGLang | llama.cpp | Ollama | Unsloth |
|---------------------|------|--------|----------|--------|---------|
| **DeepSeek-V4.1-Flash** | ✅ MXFP4 BF16 fallback、DeepGEMM fusion | ✅ gfx950 MXFP8 fusion（gfx950） | ✅ Prompt prefix reuse 修复 | — | — |
| **DeepSeek-V4.1** | ✅ RDNA 逆 RoPE 修复 | ✅ PD transfer 插件 | — | — | — |
| **BitNet b1.58 2B4T** | — | — | ✅ PR #36177 | — | — |
| **MiniCPM-o 5.5** | — | — | ✅ #b13762 | — | — |
| **Qwen3.8-27B** | ✅ KV offloading、HiSparse | ✅ AMD MXFP8 fusion | ⚠️ >80K 上下文处吞吐量崩溃（#27623） | — | — |
| **Gemma 4（tool calls）** | — | — | — | ✅ 语法约束生成 | — |
| **GLM-5.4 NVFP4** | — | ⚠️ 解码 CUDA graph 损坏（#61988） | — | — | — |
| **Nemotron-3.5-transcribe-30B** | — | — | — | ⚠️ TP 不支持（#19515） | — |
| **Ergo ReLU² MXFP4（Hopper）** | ✅ FlashInfer MoE-EP | — | — | — | — |
| **NemoChonk（Mistral 5 Nano）** | — | — | — | ✅ 图片输入修复 | — |
| **Muse Glimmer 1.5 4q** | — | — | — | — | ⚠️ P100 上吞吐量损失 50% |

**领跑者：** vLLM 在前沿分布式服务（MoE-EP、RDNA、多级 KV）上领先，SGLang 在 AMD ROCm 优化上领先，llama.cpp 在模型格式覆盖广度上领先（BitNet、MiniCPM），Ollama 在面向开发者的多模态工作流上领先。

---

## 4. 性能前沿

优化工作集中在五个方向：

### A. KV Cache 多级分层（vLLM、SGLang）
两个项目同时围绕 CPU/NVRAM 卸载构建 admissions 框架，作为长上下文 agentic 工作负载降本的主要杠杆。vLLM 在 `OffloadingConnector` 零开销设计和会话感知 KV hints 上领先；SGLang 的 HiCache 在节点间预取和 SWA 混合池的 admissions 策略上领先。此方向是本期周报评论量最高的议题簇——仅批处理不变性一个议题就积累了 119+ 条评论。

### B. 量化 + 硬件专用内核（全项目）
- **MXFP4 / FP4**：vLLM（BF16 CPU fallback、FlashInfer fusion、Rubin 上 DeepGEMM），SGLang（SM120 上 NVFP4），llama.cpp（CUDA MXFP4 对齐加载、IQ2/IQ3 bias 修复），Unsloth（绕过 bitsandbytes 的 4-bit 方案）。
- **AMD gfx950**：SGLang 内核 fusion 最为深入（MXFP8 + wo_b fusion、q_norm fusion、RM SNorm），面向 MI355X 专门调优。
- **Vulkan / Intel Arc**：llama.cpp 的 ARGMAX 锦标赛重写和 PTQ1_0 矩阵乘是本期 Vulkan 改进中幅度最大的。

### C. 分离式服务 — PD 拆分（vLLM、SGLang）
两个项目均已制定 2026 年 Q4 的预填充/解码分离路线图。SGLang 有 KV 传输后端的树外插件系统；vLLM 有 NixlConnector 追踪。生产级 PD 分离，端到端 KV 传输延迟低于 10 ms，仍是未解决的目标。

### D. 冷启动削减（Ollama、Unsloth、llama.cpp）
- Ollama：将 CUDA 内核预编译为机器码 → ~50 s → CUDA 13 下接近瞬时。
- Ollama：将 ROCm 包从 1,039 MiB 精简至 319 MiB。
- llama.cpp：为超出 RAM 的模型添加 MoE 主机端磁盘缓存。
- Unsloth：将 NumPy 导入延迟到 draft head 构建完成。
- vLLM：Rust 前端降低构建时依赖年龄要求。

### E. Agentic / 工具调用正确性（Ollama、LiteLLM）
- Ollama：Gemma 4 思维链在 num_ctx 处中止（#21003），工具调用洪泛（#19672）。
- LiteLLM：Presidio PII 恢复工具参数时失效（#31950），批量成本结算 bug（#59059），Azure/Grok 推理 token 双计费（#62012）。

---

## 5. 分层定位

| 层级 | 项目 | 职责 |
|-------|----------|------|
| **Serving Engine**（底层推理运行时） | **vLLM**、**SGLang**、**llama.cpp** | KV 缓存管理、CUDA graph 执行、量化内核、TP/PP/SP、分布式服务。竞争最为激烈：vLLM 在 offloading 架构上领先，SGLang 在 AMD/HiCache 上领先，llama.cpp 在硬件覆盖广度上领先（Vulkan、OpenCL、ROCm、Metal、NPU、Hexagon）。 |
| **Local Runtime**（开发者友好部署） | **Ollama**、**Unsloth** | 单二进制部署、GGUF 支持、CLI/Studio UI、微调。Ollama 是生产级本地服务器；Unsloth 额外提供创意 Studio UI 和训练管线。两者均基于 llama.cpp 引擎构建上层。 |
| **Gateway / Proxy**（路由、认证、可观测性） | **LiteLLM** | 多后端抽象、费用追踪、PII 保护、MCP、团队/组织管理、OpenAI 兼容 API。 |
| **Fine-Tuning / Training** | **Unsloth** | 在消费级和数据中心 GPU 上进行 LoRA/QLoRA 微调。在本期周报中独树一帜。 |

**生态系统流向**：典型生产架构可能是 LiteLLM（认证、计费、路由）→ SGLang 或 vLLM（推理引擎）→ llama.cpp（非 NVIDIA 硬件降级）→ Ollama（本地开发者工作流）。Unsloth 则运行在上游，将微调后的权重反馈回推理层。

---

## 6. 趋势信号

### 信号 1：Rust 前端重写正在成为标配
vLLM 的 Rust 前端现已要求 Rust 1.101，强制执行最低 Cargo 发布年龄约束，特性对齐已进入收尾阶段（Phi-3.5-vision 分词对齐完成，Inkling 2 预处理修复）。这预示着"纯 Python 推理引擎"的路线正在被行业视为构建可复现性和冷启动性能的负债。预计 Rust 重写将在未来 1–2 个 minor 版本内以 stable 姿态落地。

**关注：** vLLM 特性对齐追踪（#44280）——"全模型切换 Rust"里程碑。

### 信号 2：KV 缓存分层是下一个 10 倍成本杠杆
vLLM（#52113、#76227、#60523）和 SGLang（HiCache 系列）正在各自构建 CPU/NVRAM 准入框架，允许通过将冷 KV 卸载至更廉价的层级来实现 4–8 倍的并发请求吞吐量提升。商业逻辑清晰：H100 单卡批处理密度提升 4 倍，直接摊薄硬件成本。核心未解难题是 PD 分离场景下亚 10 ms 级 KV 传输延迟。

**关注：** SGLang HiCache 节点间预取 admissions（#61538–#61543）和 vLLM 会话感知 KV hints（#52113）——两者一旦收敛，将定义下一代生产推理标准。

### 信号 3：Agentic 工作负载正在倒逼新 API
三个独立项目正在添加会话感知、上下文恢复和工具调用原语——这些能力是原始 `/chat/completions` API 先天无法承载的：vLLM 的会话感知 KV hints、Ollama 面向 IDE 集成的 Agent Client Protocol stdio 模式，以及 LiteLLM 的 MCP 扩缩容问题。业界正在逐渐认识到"万物无状态 HTTP"范式对多轮 agentic 会话的不适配。

**关注：** SGLang 的会话图 / KV-events 抽象（#39991）——若形成标准，有望成为"推理领域的 WebSocket"。

### 信号 4：AMD ROCm 正在真正缩小差距
SGLang 在 gfx950（MI355X）上针对 DeepSeek-V4.1 的 MXFP8 内核 fusion，以及 Ollama 将 ROCm 包缩减 70%，都是实打实的进展，而非愿景。生产级内核、小体积发行版加上插件后端系统（SGLang #62626）的组合，使 AMD MI300X/MI355X 成为日趋庞大的模型类别中 H100 的可信替代方案。剩余差距在于解码路径上的 CUDA graph 对齐（SGLang #61988，llama.cpp #30884）。

**关注：** SGLang 的 ROCm 插件架构（#62626）——支持树外内核后端，意味着 AMD 可以绕过上游 PR 周期自行发布优化内核。

### 信号 5：量化正在分化而非收敛
"直接用 INT8"的时代已经落幕。本期周报显示，至少有五种活跃的量化格式各有不同的硬件亲和性：MXFP4（NVIDIA Hopper/Rubin）、FP4（NVIDIA Blackwell SM120）、IQ2/IQ3（llama.cpp，MXFP4 模型下损坏）、BF16 fallback（vLLM CPU 路径）、Q5_K / Q4_K（llama.cpp Vulkan）。模型部署者如今需要格式 × 硬件 × 场景矩阵，而非简单配方。

**关注：** llama.cpp 中 IQ2/IQ3 零偏置 bug（#35179）——影响零比例高的模型；DeepSeek-V4.1 类架构在修复前切勿使用 IQ2/IQ3。

### 信号 6：安全暴露面随部署规模同步扩张
LiteLLM 的 Azure Entra 凭证泄露（#62096）、Ollama 暴露在公网的 175k 实例（#14003）以及 Ollama Windows 自动启动路径未加引号（#20671），根源如出一辙：这些工具以"零认证"方式发布，如今却被大量缺乏安全经验的团队大规模部署。未来 12 个月，强制认证、TLS 和审计日志将从可选项变为默认配置。

**关注：** LiteLLM responses API 认证强制和 Ollama API key 设计——这些决策将定义数千个生产部署的安全基线。

---

*跨项目分析 — AI 基础设施生态系统周报 — 2026-12-29*

---

## 各项目详细报告

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

<think>The user wants me to translate the entire GitHub data digest from English to Simplified Chinese. I need to:

1. Output ONLY the translation - no preamble, no explanation, no markdown fences around the whole output
2. Preserve the Markdown structure exactly - headings, tables, lists, blockquotes, bold/italic, horizontal rules, emoji
3. Keep URLs, link targets, code spans, code blocks, numbers, dates verbatim
4. Keep project names, repository slugs, usernames, version tags, file paths, API/config identifiers in their original form
5. Issue/PR references like #12345 stay as-is
6. Use natural technical Chinese - the register of a Chinese developer newsletter

Let me translate section by section carefully:

**Title**: vLLM Project Digest — 2026-12-29
→ vLLM 项目日报 — 2026-12-29

**Section 1: Today's Highlights**
Translate naturally while keeping technical terms, issue numbers, and URLs intact.

**Section 2: Releases & Breaking Changes**
Table - translate descriptions but keep identifiers, version numbers, issue numbers.

**Section 3: New Model & Hardware Support**
Table - translate descriptions, keep technical terms.

**Section 4: Performance & Optimization**
Table - translate descriptions, keep technical terms, issue numbers.

**Section 5: Stability & Regressions**
Tables with severity indicators - translate descriptions, keep everything else.

**Section 6: What This Means for Application Developers**
Translate paragraphs, keep all technical identifiers, issue numbers, URLs.

Let me translate carefully:
</think>


# vLLM 项目日报 — 2026-12-29

## 1. 今日要点

vLLM 社区正在推进多层级 KV 缓存基础设施，多个 RFC 聚焦于 agent 和 RL 工作负载场景，同时 Rust 前端持续推进功能对等工作，包括将工具链升级到 Rust 1.101 以及依赖项清理。围绕 MXFP4 MoE 在 FlashInfer/CuTeDSL 上的加载以及 DeepSeek-V4.1 在 ROCm RDNA 上的解码，修复了若干关键 bug；此外，OffloadingConnector 空闲时的开销消除工作也在持续进行中。

## 2. 版本发布与破坏性变更

| 项目 | 描述 | 链接 |
|------|-------------|------|
| **暂无新版本** | 过去 24 小时内无 vLLM 版本发布。 | — |

**迁移注意事项：**
- **Rust 工具链升级**：Rust 前端现已要求 Rust 1.101（从 1.95 升级）。如果使用 `VLLM_USE_RUST_FRONTEND=1` 运行，请确保构建环境已更新。新项目现在可以利用 Cargo 1.100+ 的最低发布时长保护机制来提升依赖新鲜度的安全性。 (`#77627`, `#77628`)
- **Cargo 依赖最低存留期**：新 crate 版本在发布至少 7 天后才会被 vLLM 接受，这将增强 CI 和开发者机器对被篡改发布的抵御能力。 (`#77628`)

## 3. 新模型与硬件支持

| 功能 | 范围 | 链接 |
|---------|-------|------|
| **CPU 上的 MXFP4 MoE BF16 回退** | 为无 AMX 指令集的 CPU 上的 GPT-OSS MXFP4 MoE 权重添加 BF16 回退机制，替代当前的 `NotImplementedError`。针对 `vllm/model_executor/layers/quantization/modelopt.py`。 | `#61346` |
| **DeepSeek-V4 共享专家融合到 Rubin MegaMoE** | 在 SM107（Rubin）上，将 DeepSeek-V4 的共享专家与 FlashInfer 的 MegaMoE 内核中的路由专家一起融合，与 DeepGEMM 在 SM100 上的行为保持一致。 | `#75612` |
| **Hopper 上的 FlashInfer MoE-EP 支持 Ergo ReLU² MXFP4** | 将 `--moe-backend flashinfer_moe_ep_cutedsl` 扩展为支持 Ergo 的 ReLU² 激活 MXFP4 专家在 Hopper（SM90/SM100）上运行。 | `#72017` |
| **ROCm RDNA 逆 RoPE 修复** | 修正 DeepSeek-V4.1 在 gfx1151（RDNA 3.5）上解码时逆 RoPE 的应用逻辑，修复了输出退化的问题。 | `#78650` |
| **HiSparse 与 KV 分层解耦** | 移除后端耦合，使稀疏注意力后端不再依赖 KV 驻留决策，从而支持灵活的混合部署。 | `#77100` |

## 4. 性能与优化

| 领域 | 工作 | 详情 | 链接 |
|------|------|---------|------|
| **OffloadingConnector 零开销** | RFC 与跟踪 | 目标：空闲连接器无任何可测量的延迟影响；KV 存储/加载吞吐保持不变。正在调查 `--enable-lora --offload-group-size` 下 `_lora_expand` 崩溃问题。 | `#77160` |
| **混合 Mamba 前缀缓存** | 性能分析 | `mamba_cache_mode="align"` 在 Nemotron-3.5-Lightning-30B 无缓存命中的情况下引入 11–16% 的吞吐惩罚，原因是每组 block-table 操作和对齐内核未纳入 CUDA graph。 | `#60008` |
| **MooncakeConnector 改进** | RFC | 聚焦于 P/D 分解传输抽象（RDMA/TCP/Ascend direct）和非 CUDA 平台的共享专家内核集成。 | `#60523` |
| **会话感知 KV 提示** | RFC | Agent 工作负载已知未来的 KV 重用模式；RFC 提议将这些信息暴露给推理引擎以实现更智能的预取和保留。 | `#52113` |
| **统一存储准入** | RFC | 在多轮/agent 场景下，CPU 层准入策略比驱逐策略更为重要。在 4× CPU/GPU KV 配比、240 秒 Mooncake 轨迹上进行了基准测试。 | `#76227` |
| **批次无关调度** | RFC + 跟踪 | 跟踪 Thinking Machines 博客方案中确定性批次处理的剩余工作。 | `#27433` |
| **RL rollout 自适应准入** | RFC | 在 KV 压力下对有限 RL rollout 批次进行自动准入，支持 vLLM × RL 路线图。 | `#68546` |
| **缓存感知等待 QoS** | 功能 | 可选的 V1 策略，在长上下文竞争场景下改善缓存预热的 TTFT，支持协作式预填充抢占。 | `#53277` |
| **网络成本感知 EPLB** | RFC | 使 MoE 专家负载均衡拓扑感知，减少 EP rank 间权重迁移时的网络开销。 | `#71632` |

## 5. 稳定性与回退问题

**关键 — 修复已合并：**

| 严重级别 | 问题 | 状态 | 链接 |
|----------|-------|--------|------|
| 🔴 崩溃 / 正确性 | MXFP4 专家在 SM100/SM103 上的 FlashInfer CuTeDSL MegaMoE 中加载时崩溃（`AttributeError: 'NoneType' on w1/w3`）。 | **已在 `#78472` 中修复**（已关闭） | `#78472` |

**高优先级 — 已登记/调查中：**

| 严重级别 | 问题 | 状态 | 链接 |
|----------|-------|--------|------|
| 🔴 崩溃 | `--enable-lora` 与 `--offload-group-size` 组合在 RTX 4080 上启动时导致 `_lora_expand` 非法内存访问。 | 开放，可复现 | `#78469` |
| 🔴 正确性 | DeepSeek-V4.1 在 ROCm RDNA 上产生退化解码输出（重复/无意义 token）。逆 RoPE 报告已融合但实际未应用。 | 修复 PR `#78650` 开放中 | `#78650` |
| 🟠 正确性 | `OffloadingConnector` 存储已释放和重用的 R-SWA 块 — RSWAManager 在请求运行期间释放了解码块，导致数据损坏。 | 开放 | `#72341` |
| 🟠 正确性 | 设备算力（计算能力）无论模型实际运行在哪个 GPU 上，都从 NVML 设备 0 读取。在多 GPU 异构系统（如 GB300 + RTX PRO 4000）上引发问题。 | 开放 | `#74359` |
| 🟠 正确性 | ModelOpt NVFP4 MoE：检测到 w1/w3 全局 scale 不匹配，发出警告但仍被使用——静默产生错误输出。 | 开放 | `#54974` |
| 🟠 正确性 | 缺失的 MoE 专家静默加载；权重跟踪仅查看模块参数，不追踪动态专家。 | 开放 | `#72375` |
| 🟡 CI / 构建 | `torch.compile` 缓存跨 unittests 重用，导致 PyTorch CI 上 `test_basic_correctness.py`  flaky。 | 开放 | `#29440` |
| 🟡 KV Offload | 当 CPU 空间不可用时晋升被永久禁用，导致不必要的重计算。修复 PR `#77147` 和 `#77510` 开放中。 | 修复 PR 开放中 | `#77147`, `#77510` |

## 6. 对应用开发者的意义

**异构 GPU 池的部署者**（例如 GB300/RTX PRO 混合系统）应注意问题 `#74359`——在修复发布前应避免依赖自动设备算力检测；可能需要显式指定设备。

**同时使用 LoRA 与权重卸载的用户**（`--enable-lora --offload-group-size`）应等待 `#78469` 解决后再使用该组合；该崩溃发生在引擎启动阶段，会阻塞服务初始化。

**Agent / 多轮应用开发者**：KV 卸载 RFC（`#52113`、`#76227`、`#60523`）正朝着生产就绪方向发展，适用于 CPU 层 KV 重用场景。如果你有共享系统/工具前缀的工作负载，或工具调用后恢复的子 agent，即将在 `TieringAdmissionPolicy` 框架（`#60000`）和会话感知提示中看到直接改善 TTFT 的功能。

**RL/agent 训练流水线**：自适应准入 RFC（`#68546`）和 RL 路线图集成（`#58990`）表明 vLLM 正在成为一流的 rollout 引擎。如果你运行同步 rollout 批次，请关注这些线程以了解集成节点。

**Rust 前端采用者**：功能对等跟踪（`#44280`）持续推进；Phi-3.5-vision 图像 tokenization 现已与 HuggingFace 行为对齐（`#78086`），Inkling 2 图像预处理也已修复（`#78085`）。Rust 前端仍处于实验阶段，但正在快速成熟。

**多模态（文本 + 图像）工作负载（V1/MRV2）**：`MultiModalBudget` 中模态集排序（`#77194`）提升了不同 hash seed 运行间的可复现性——这对于基准测试和评估流水线具有重要意义。

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

<think>The user wants me to translate a technical digest from English to Simplified Chinese. I need to:
1. Output only the translation, no preamble or explanation
2. Preserve the markdown structure exactly
3. Keep URLs, links, numbers, dates, code references verbatim
4. Keep project names, slugs, usernames, etc. as-is
5. Use natural technical Chinese register

Let me translate section by section, maintaining the structure.

Key technical terms to translate consistently:
- SGLang (keep as SGLang)
- Digest (摘要/文摘)
- Releases & Breaking Changes (版本与重大变更)
- Model & Hardware Support (模型与硬件支持)
- Performance & Optimization (性能与优化)
- Stability & Regressions (稳定性与回退)
- CI health (CI 健康状态)
- Backend (后端)
- Kernel (内核)
- CUDA graph (CUDA 图)
- FP4/MXFP8/NVFP4 (keep as-is)
- KV cache (KV 缓存)
- HiCache (keep)
- PD disaggregation (PD 分离)
- Prefill-decode (预填充-解码)
- MoE (专家混合, but keep MoE)
- Streaming (流式)
- Routing (路由)
- AMD ROCm (keep)
- MI355X (keep)
- gfx950 (keep)
- SM120 (keep)
- NPU (keep)
- MegaMoE (keep)
- DeepSeek-V4.1 (keep)
- GLM-5.4 (keep)
- fp8/fp4 (keep)
- BF16 (keep)
- FlashAttention (keep)
- RadixCache (keep)
- MambaPool (keep)
- SWA (保持SWA或"滑动窗口注意力")
- LoRA (keep)
- AOT (提前编译)


- OOM (内存溢出)

Now I'll translate the content carefully.
</think>


# SGLang 文摘 — 2026-12-29

## 1. 今日要点

SGLang 项目正在推进多后端优化，AMD ROCm 上针对 DeepSeek-V4.1（gfx950）的内核融合工作取得了重大进展，同时新增了 ROCm 内核后端的插件架构。在基础设施方面，HiCache 持续完善，混合 SWA KV 池和点对点预取准入功能正在积极开发中，而 PD（预填充-解码）分离的 Q4 2026 路线图现已正式纳入跟踪。CI 健康状态仍需关注，目前报告了 19 个不稳定测试。

---

## 2. 版本与重大变更

过去 24 小时内无新版本发布。

- **迁移注意：** 如果在混合线性注意力模型上使用 `--kv-canary`，之前的崩溃问题（`HybridLinearKVPool` 缺少 attacher）现已关闭（#54867）。如果遇到此问题，请确保使用最新提交版本。

---

## 3. 新模型与硬件支持

| 类别 | 详情 | PR/Issue |
|----------|---------|----------|
| **ROCm / AMD** | 针对 MI355X（gfx950）的 DeepSeek-V4.1-Flash 和 Qwen3.8-27B 优化，使用 MXFP4/MXFP8 量化 | #49327, #49324 |
| **NVIDIA SM120** | 批量稀疏解码（qsa 路径）的 FP4 KV 池原地读取 | #62407 |
| **NPU（昇腾 arch22）** | MegaMoE BF16 权重和 A2/A3 芯片的草稿调度修复 | #62263 |
| **插件架构** | ROCm 新增内核插件系统，支持树外前向后端 | #62626 |
| **视频输入** | Messages 和 Responses API 支持内联 MP4 视频（已合并） | #59117 |
| **PD 传输后端** | 通过 SRT 插件支持树外 KV 传输后端 | #62650 |

---

## 4. 性能与优化

| 领域 | 工作内容 | 影响 | PR |
|------|------|--------|----|
| **AMD MXFP8 融合** | 在 gfx950 上将量化融合到注意力核和 `wo_a`；从 `wo_a` BMM 直接发射 `wo_b` MXFP8 输入 | 减少每层冗余的 HBM 读写 | #60417, #61186 |
| **AMD q_norm 融合** | 在 gfx950 上将 `q_norm` 融合到 K norm-RoPE-store 启动 | 减少内核启动开销 | #60418 |
| **HiCache SWA KV 池** | 混合 SWA KV 池，带 PD SWA 准入和 DP 主机 KV 事件 | 分离阶段间更好的内存利用率 | #61881 |
| **HiCache 主机淘汰** | 原地修剪页面不足时仅存在于主机的完整 KV 叶节点；完成后修剪窗口外的 SWA 槽位 | 减少内存碎片 | #60103, #61489 |
| **MambaPool 零拷贝** | 以页面粒度检查 HiCache Mamba 布局的零拷贝步幅 | 启用更多后端（NIXL）的零拷贝 | #62707 |
| **KV/Mamba 容量协调** | 预取淘汰前对齐 KV 和 Mamba 容量 | 防止过度分配 | #61541 |
| **请求解压缩** | Rust 服务端解压缩时限制排队压缩体的内存 | 防止启用 `SGLANG_ENABLE_REQUEST_DECOMPRESSION` 时的内存峰值 | #49934 |

---

## 5. 稳定性与回退

### 严重 / 高优先级
| Issue | 描述 | 状态 | 链接 |
|-------|-------------|--------|------|
| **GLM-5.4 NVFP4 解码损坏** | GB300 上使用解码 CUDA 图的流水线并行解码在约 4K 上下文后输出乱码；使用 `--disable-decode-cuda-graph` 可正常工作 | 开放 | #61988 |
| **AMD MLA fp8 KV 退化** | MI355X 上使用 fp8 KV 缓存时，`SGLANG_AITER_MLA_PERSIST=0` 条件下 DeepSeek-V2-Lite-Chat 输出随请求递减而退化 | 开放 | #51278 |
| **流式补全路由缺陷** | 流式模式下，一个提示词的 ID 可能与另一个提示词的路由专家配对 | 开放 | #62105 |

### 中等优先级（近期已修复）
| Issue | 描述 | 修复 PR |
|-------|-------------|--------|
| **DeepSeek-V4.1 DSPARK OOM** | 无限制的 `SparsePrefillWorkspace` 分配导致 TP 组崩溃 | —（已关闭）|
| **FlashAttention 解码 CUDA 图崩溃** | 启动时 `head_dim=64` 模型报错 `scheduler_metadata must have shape` | —（已关闭）|
| **HiCache RadixCache 崩溃** | `'RadixCache' object has no attribute 'hicache_storage_pass_prefix_keys'` | —（已关闭）|
| **RMSNorm float32 崩溃** | `forward_cuda` 缺少 dtype 守卫 | —（已关闭）|
| **共享内存清理工作线程** | 特性降级失败时退出并放弃排队的清理任务 | —（开放）|

### CI 健康状态
- **CI 跟踪：** #17050 报告截至 2026-12-29 03:45 UTC 有 **1 个失败、19 个不稳定** 测试
- **不稳定测试跟踪：** #42752 继续跟踪 CI 失败问题，目前有 593 条评论
- **AMD PR 测试：** 专用失败跟踪器 #45847

---

## 6. 对应用开发者的意义

1. **DeepSeek-V4.1 在 AMD MI355X 上日趋成熟** — MXFP8 内核融合工作（#60417、#61186、#60418）显著降低了显存带宽压力。如果你在 gfx950 硬件上运行 DeepSeek-V4.1，这些 PR 即将合入，应该会提升解码吞吐量。

2. **HiCache 外部预取正在进入生产阶段** — 三部曲系列（#61538 → #61542 → #61543）为 Mooncake 或其他共享存储后端的外部预取场景添加了点对点传输和准入控制。如果你使用 HiCache L3，容量管理将变得更加健壮。

3. **PD 分离已成为大规模部署的默认选项** — Q4 路线图（#43699）确认这是推荐的部署模式。如果你尚未测试，传输后端的插件系统（#62650）使自定义后端集成更加便捷。

4. **在当前版本上避免在混合线性注意力模型上使用 `--kv-canary`** — 如果遇到崩溃，修复方案正在等待中，但可能尚未包含在正式发布版本中。

5. **关注 GLM-5.4 NVFP4 解码缺陷（#61988）** — 如果使用解码 CUDA 图运行 GLM-5.4，请禁用该功能（`--disable-decode-cuda-graph`），直至问题解决。

6. **流式模式下的路由正确性问题（#62105）** — 如果在流式模式下使用带路由专家的 MoE 模型，请注意专家路由可能与请求 ID 不匹配的已知正确性缺陷。

---

*数据来源：2026-12-29 github.com/sgl-project/sglang 活动记录*

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

<think>The user wants me to translate the technical digest from English to Simplified Chinese. I need to:

1. Translate all the content into natural, fluent Simplified Chinese
2. Preserve the Markdown structure exactly
3. Keep URLs, issue/PR numbers, technical terms, and identifiers in their original form
4. Use technical Chinese register appropriate for a Chinese developer newsletter
5. Output ONLY the translation with no preamble or explanation

Let me translate section by section:

**Title and date**: "llama.cpp Digest — 2026-12-29" → "llama.cpp 摘要 — 2026年12月29日"

**Section 1 - Today's Highlights**:
- Need to translate into natural Chinese technical writing
- Keep URLs as-is (they'll be in the original format anyway)

**Section 2 - Releases & Breaking Changes**:
- Translate the descriptions naturally
- Keep commit hashes, commit numbers, and URLs intact

**Section 3 - New Model & Hardware Support**:
- Translate descriptions
- Keep model names and identifiers

**Section 4 - Performance & Optimization**:
- GPU backend improvements table
- Memory & Cache section

**Section 5 - Stability & Regressions**:
- High severity issues
- Medium severity issues
- Recently closed issues

**Section 6 - What This Means for Application Developers**:
- Four subsections about production deployments, model authors, server operators, and quantization users

Let me translate this carefully, maintaining the technical register and natural flow in Chinese.

Key considerations:
- "GPU idle time" → GPU 空闲时间
- "memory bandwidth pressure" → 内存带宽压力
- "quantized MoE models" → 量化 MoE 模型
- "long-context/RAG scenarios" → 长上下文/RAG 场景
- "multimodal pipelines" → 多模态流水线
- "pure routing service" → 纯路由服务


- "Systematic positive bias" → 系统性正向偏移
- "output corruption" → 输出损坏

I'll translate the key technical terms precisely, ensuring the nuanced technical language is accurately conveyed in Chinese. The goal is to maintain the original technical meaning while adapting to natural Chinese technical writing conventions. Specific technical terminology requires careful consideration to preserve the original intent and technical accuracy.

Key technical terms like GPU memory bandwidth, quantization models, and routing service will be translated to maintain their precise technical significance. The translation strategy focuses on capturing the subtleties of technical language while ensuring clarity and accuracy.
</think>


# llama.cpp 摘要 — 2026年12月29日

## 1. 今日要点

llama.cpp 今日在 GPU 后端优化方面取得重要进展：重写了 Vulkan ARGMAX 实现，改用 TOP_K 锦标赛算法以提升 GPU 利用率；同时为量化 MoE MMQ 添加了 CUDA 流水线支持。模型支持方面新增 Microsoft BitNet b1.58 2B4T 和 MiniCPM-o 5.5（文本+视觉），此外还修复了影响所有后端的 RoPE 幅度因子在 K-shift 场景下的重应用 bug。

---

## 2. 版本更新与破坏性变更

| 提交 | 变更 | 影响 |
|------|------|------|
| [b13759](https://github.com/ggml-org/llama.cpp/commit/b13759) | `llama serve` 现可无模型启动，支持 `--models-preset` 或 `-hf` 指定预设仓库 | **破坏性变更**：独立路由模式行为改变；运维人员需测试服务启动脚本 |
| [b13789](https://github.com/ggml-org/llama.cpp/commit/b13789) | 修复 K-shift 时 RoPE 幅度因子的重复应用问题 | **Bug 修复**：修正了深层上下文场景下导致数值漂移的注意力缩放问题 |

---

## 3. 新模型与硬件支持

- **Microsoft BitNet b1.58 2B4T** — PR [#36177](https://github.com/ggml-org/llama.cpp/pull/36177) 添加了对 `BitNetForCausalLM` 的完整支持，从 `bitnet.hidden_activation` 读取 FFN 激活函数，转换器同时支持 Microsoft 两种检查点格式
- **MiniCPM-o 5.5（文本+视觉）** — 提交 [b13762](https://github.com/ggml-org/llama.cpp/commit/b13762) 添加了 GGUF 张量名称映射、投影器类型及文本/视觉转换器，以支持多模态推理
- **PLaMo 2 SSM 修复** — 提交 [b13755](https://github.com/ggml-org/llama.cpp/commit/b13755) 对 SSM 输出投影输入进行缩放，防止 F16/量化权重下出现 NaN（数值超过 1e10 时）
- **CANN 9.3 RMSNorm** — PR [#36173](https://github.com/ggml-org/llama.cpp/pull/36173) 修复了华为昇腾后端对 `rstd` 张量形状的要求（4-D rank）

---

## 4. 性能与优化

### GPU 后端改进

| 领域 | 变更 | 详情 |
|------|------|------|
| **Vulkan ARGMAX** | 重写为 TOP_K 锦标赛算法 | 减少 Intel Arc GPU 空闲时间；PR [#35403](https://github.com/ggml-org/llama.cpp/pull/35403) |
| **Vulkan q5_K** | 减少去量化加载次数，扩大加载宽度 | m≥2560、k≥2048 时矩阵-向量运算提速 17–28%；Qwen3.5-4B Q5_K_M: 41.8→46.9 t/s；PR [#35586](https://github.com/ggml-org/llama.cpp/pull/35586) |
| **Vulkan PTQ1_0** | 添加完整矩阵乘法支持 | PR [#34758](https://github.com/ggml-org/llama.cpp/pull/34758) |
| **CUDA MXFP4** | MMVQ/MMQ 使用对齐的 32 位加载 | 消除 `vec_dot_mxfp4_q8_1` 中每个 block 18 倍的字节加载开销；PR [#36172](https://github.com/ggml-org/llama.cpp/pull/36172) |
| **CUDA MoE** | 跳过 MMQ 中不必要的 J 列 | 减少部分填充块中冗余计算；PR [#35995](https://github.com/ggml-org/llama.cpp/pull/35995) |
| **CUDA Flash Attn** | SM100 GQA 4 调优 | ≥8192 填充 KV 行时优先使用 MMA；PR [#35713](https://github.com/ggml-org/llama.cpp/pull/35713) |
| **Metal MoE 缓存** | 直写共享槽位 I/O | 在统一内存 Apple 硬件上绕过 CPU 拷贝；PR [#36132](https://github.com/ggml-org/llama.cpp/pull/36132) |

### 内存与缓存

- **磁盘回填 MoE 主机缓存** — 提交 [b13758](https://github.com/ggml-org/llama.cpp/commit/b13758) 新增 `moe-cache-host-mib` 参数，用于超出 RAM 容量的模型
- **集成 GPU 上的 MoE 缓存** — PR [#36149](https://github.com/ggml-org/llama.cpp/pull/36149) 当模型超出系统内存时在 iGPU 上自动分配缓存大小
- **KV-cache SWA 全模式修复** — 提交 [b13791](https://github.com/ggml-org/llama.cpp/commit/b13791) 确保 `--swa-full` 下 slot 保存/恢复正确工作

---

## 5. 稳定性与回退

### 高优先级（活跃中，>15 条评论）

| Issue | 后端 | 描述 |
|-------|------|------|
| [#30010](https://github.com/ggml-org/llama.cpp/issues/30010) | Vulkan | AMD RX 7900 XTX 上 `vk::Queue::submit: ErrorDeviceLost`（28 条评论） |
| [#33673](https://github.com/ggml-org/llama.cpp/issues/33673) | CUDA | Qwen4-35B-A3B 上 draft-MTP depth ≥2 时非法内存访问（23 条评论） |
| [#27623](https://github.com/ggml-org/llama.cpp/issues/27623) | CUDA | Qwen3.8-27B 混合 Gated DeltaNet 在 context >80K 时吞吐量骤降 25 倍（18 条评论） |
| [#35179](https://github.com/ggml-org/llama.cpp/issues/35179) | 量化 | IQ2/IQ3 将所有精确零值映射为 +1，导致 MXFP4 类模型（如 DeepSeek-V4.1-Flash）产生直流偏置（15 条评论） |

### 中优先级（5–14 条评论）

| Issue | 后端 | 描述 |
|-------|------|------|
| [#30884](https://github.com/ggml-org/llama.cpp/issues/30884) | Vulkan (RDNA4) | gfx1201 (R9700) 长上下文场景下 Flash attention 输出乱码，立即生成 EOS（10 条评论） |
| [#35219](https://github.com/ggml-org/llama.cpp/issues/35219) | Vulkan | 未检查 `storageBuffer8BitAccess` 就使用 8 位存储，Adreno 6xx/5xx 受影响（10 条评论） |
| [#35543](https://github.com/ggml-org/llama.cpp/issues/35543) | OpenCL | Adreno 750 上 K=260 时 F16×F32 MUL_MAT 非确定性错误（9 条评论） |

### 最近关闭

| Issue | 解决方案 |
|-------|----------|
| [#30944](https://github.com/ggml-org/llama.cpp/issues/30944) | DeepSeek-V4.1-Flash 提示前缀复用导致的 Engram n-gram 历史损坏 |
| [#35119](https://github.com/ggml-org/llama.cpp/issues/35119) | Vulkan+ZenDNN 链接器错误 "failed to set dynamic section sizes" |

---

## 6. 对应用开发者的影响

**生产环境部署：**
- 若在 CUDA 上运行量化 MoE 模型（Mixtral、Qwen-MoE），请测试提交 [b13760](https://github.com/ggml-org/llama.cpp/commit/b13760) 中的新流水线 MMQ 路径——预期内存带宽压力将降低
- Intel Arc B 系列 Vulkan 用户应监控长上下文/RAG 场景下的输出损坏（issue [#31828](https://github.com/ggml-org/llama.cpp/issues/31828) 仍未解决）

**模型开发者：**
- BitNet b1.58 2B4T 现可通过 llama.cpp 转换器直接运行
- MiniCPM-o 5.5 多模态模型现已支持文本+视觉流水线

**服务端运维：**
- `llama serve` 现可作为纯路由服务启动，无需加载默认模型
- 服务端空闲槽位缓存行为已变更——若依赖提示缓存行为，请查阅 PR [#33177](https://github.com/ggml-org/llama.cpp/pull/33177)
- PR [#36167](https://github.com/ggml-org/llama.cpp/pull/36167) 使 `top_logprobs: 0` 时也返回 token logprob——请相应更新 API 预期

**量化方案用户：**
- 高零权重比例的模型（MXFP4/E2M1）在 IQ2/IQ3 格式下可能存在系统性正向偏移——在 [#35179](https://github.com/ggml-org/llama.cpp/issues/35179) 解决前，请避免在 DeepSeek-V4.1-Flash 类模型上使用这些格式

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

<think>The user wants me to translate the entire English technical report into Simplified Chinese, following specific rules about preserving formatting and technical terms. Let me translate this carefully, maintaining the structure, tables, and technical accuracy.

Let me go through this section by section:

1. Title: "Ollama Digest — 2026-12-29"
2. Section 1: Today's Highlights
3. Section 2: Releases & Breaking Changes (table)
4. Section 3: New Model & Hardware Support (table)
5. Section 4: Performance & Optimization (table)
6. Section 5: Stability & Regressions (table)
7. Section 6: What This Means for Application Developers

I need to maintain:
- Headings
- Tables (including alignment rows)
- Lists
- Blockquotes
- Bold/italic
- Horizontal rules
- Emoji
- URLs and link references
- Code spans, code blocks
- Numbers and dates
- Project names, repository slugs, usernames, version tags, file paths, API/config identifiers

Technical terms like "CUDA", "ROCm", "VRAM", "API", "JIT", "MoE" should be kept in English. Chinese technical content should use natural, fluent technical Chinese.

Let me translate:
</think>


# Ollama 每日简报 — 2026-12-29

---

## 1. 今日要点

年末将至，Ollama 的开发节奏仍然保持高频。今天有三个重要的构建和分发变更上线：CUDA 内核现以预编译机器码形式打包（Linux 安装包体积缩减约 343 MB，首次加载 CUDA 13 的耗时从约 50 秒降至即开即用）；Linux ROCm 包从约 1,039 MiB 缩减至约 319 MiB（剔除了未使用的 rocSOLVER）；默认上下文分配策略改为"在内存允许范围内取最大上下文大小"，而非原先固定的 VRAM 分层方案。Issue 方面，0.40.21 相比 0.40.19 对大尺寸 MoE 模型存在约 2 倍的冷启动性能回退，以及 `keep_alive: -1` 模型场景下的 VRAM 计数静默 bug，均持续引发关注。

---

## 2. 发布版本与破坏性变更

| 领域 | 详情 |
|---|---|
| **分发** | **CUDA 内核以机器码形式打包**（PR #21027）。Linux x64 下载体积缩减约 343 MB；Windows 安装包缩减约 287 MB。RTX 4060 Ti 上 CUDA 13 首次启动从约 50 秒降至近即时。 |
| **分发** | **ROCm 包裁剪**（PR #21028）。hipBLAS 在构建时不包含 solver 函数；`librocsolver` 不再打包。Linux ROCm 压缩后大小：**1,039 MiB → 319 MiB**。llama3.2:1b 和 nomic-embed-text（gfx1100）实测推理速度无变化。 |
| **构建** | GCC 15 编译失败：`llama-mmap.h` 缺少 `#include <cstdint>`（Issue #19714）— **已关闭**。 |

> 过去 24 小时内**无新版本标签**发布。

---

## 3. 新模型与硬件支持

| 变更内容 | 相关 PR / Issue |
|---|---|
| **NemoChonk（Mistral 5 Nano）图像输入**已在 GGUF 和 MLX 后端同时支持。已发布的镜像缺少视觉编码器；下一次发版将重新构建。 | PR #21015 |
| **Gemma 4 工具调用语法约束**在 llama.cpp 和 MLX 上均已实现，稳定了工具使用格式的输出。 | PR #20239 |
| **OpenClaw 视觉模型降级修复**：`ollama launch openclaw` 在 `/api/tags` 未返回 `capabilities` 时会查询 `/api/show`，修复了"模型不支持图像"的误报。 | PR #21029（修复 #20945） |
| **Valo 集成支持**作为公开需求落地（Issue #20999）—— 支持 Ollama 模型与 Claude Code/Codex 在同一项目中并行运行于 Windows/macOS/Linux。 | Issue #20999 |

---

## 4. 性能与优化

| 主题 | 详情 | 相关 PR / Issue |
|---|---|---|
| **消除 CUDA 首次运行 JIT 编译** | 内核以预编译机器码形式打包，不再依赖 PTX 或 CUDA 12 双包方案。CUDA 13 首次加载 → 亚秒级。 | PR #21027 |
| **ROCm 包体积** | 移除未使用的 rocSOLVER 后缩减约 70%（1,039 → 319 MiB）。 | PR #21028 |
| **动态上下文分配** | 模型默认获取内存允许的最大上下文（不超过其最大值），必要时卸载其他模型。之前使用固定分层（4k/32k/256k）。 | PR #20883 |
| **CLI 渲染器重构**（`ollama run -x`） | 仅写入发生变化的行；按键响应延迟 0.2 ms（原来 6–11 ms）；流式输出期间调整窗口大小不再导致行重复。 | PR #20987 |
| **工具参数流式传输** | 避免在每个分块时重新复制整个未完成的 JSON——64 KiB 的参数若以 16 字节分块传输，之前会累计分配约 145 MB 内存。 | PR #21026 |
| **WebP → PNG 转码** | 有损 WebP 图像现在先绘制到 `image.RGBA` 再编码，走快速 PNG 路径，避免了逐像素 16 位写入。 | PR #20901 |
| **冷启动回退** | 0.40.21 加载 `qwen3.5:122b-a10b`（81 GB MoE）耗时约 50–51 秒，而 0.40.19 仅需约 20–29 秒。在 DGX Spark 上使用 direct-IO 加载器复现。 | Issue #20219 |

---

## 5. 稳定性与回归问题

按严重程度和社区影响排序：

🔴 **严重 / 安全类**

| Issue | 摘要 | 链接 |
|---|---|---|
| CWE-428 Windows 自动启动路径未加引号 | 注册表自动启动项的可执行文件路径缺少引号。个人文件夹路径中包含空格的用户在登录时会收到"您希望如何打开此文件？"的提示。 | [#20671](https://github.com/ollama/ollama/issues/20671) |
| 17.5 万台公开暴露的 Ollama 服务器 | 2026 年一项研究识别出全球 130 个国家共 17.5 万台暴露在互联网的 Ollama 实例。用户正在呼吁 TLS 证书签名和 API 密钥认证。 | [#14003](https://github.com/ollama/ollama/issues/14003) |
| 模型加载时从不校验 blob 完整性 | `loadModel`/`scheduleRunner` 不检查 blob 校验和；损坏的 blob 会静默产出错误结果。与已知的下载路径问题（#17520/#17537）独立。 | [#20349](https://github.com/ollama/ollama/issues/20349) |

🔴 **高危 — 用户可见的正确性问题**

| Issue | 摘要 | 链接 |
|---|---|---|
| AMD 显卡 Vulkan 崩溃 0xc0000005（多款型号） | 在 AMD RX 6800 XT（驱动 32.0.21045.5002）和 RX 6750 XT 上，通过 Vulkan 加载任何模型时触发访问违规（access violation）。纯 transformer 和混合 SSM+transformer 模型均受影响。CPU 推理正常。 | [#18557](https://github.com/ollama/ollama/issues/18557), [#18494](https://github.com/ollama/ollama/issues/18494) |
| `keep_alive: -1` 场景下的 VRAM 计数 bug | 模型卸载后，在仍有其他模型保持加载的状态下，调度器无法感知已释放的 VRAM。下一次加载以过时的 VRAM 数据为依据，即使 `keep_alive: -1` 的模型也会被驱逐。在 0.40.26 上可复现 3/3 次。 | [#20961](https://github.com/ollama/ollama/issues/20961) |
| Gemma4 思维过程无法终止 / 空内容 | `gemma4:12b` 在短文本 GSM8K 问题上陷入推理循环，返回空的 `content` 且 `finish_reason: "length"`，即使 `max_tokens: 8192` 仍如此。 | [#19967](https://github.com/ollama/ollama/issues/19967) |
| 思维模型达到 `num_ctx` 时静默中止 | `ollama run` 在思维模型触及 `num_ctx` 时静默中止，输出为空。在 Apple M5 上可复现。 | [#21003](https://github.com/ollama/ollama/issues/21003) |

🟡 **中危 — 生态 / 集成类**

| Issue | 摘要 | 链接 |
|---|---|---|
| CUDA + ROCm 后端冲突 | 同一机器同时存在 NVIDIA 和 AMD GPU 时，Ollama 始终选择 NVIDIA，随后回退到 CPU（将负载按 50/50 分摊给小显存的 NVIDIA 集显），而不是为 AMD 启用 ROCm。 | [#20989](https://github.com/ollama/ollama/issues/20989) |
| 0.40.21 冷启动慢约 2 倍 | 与 0.40.19 相比，81 GB MoE 模型在 DGX Spark 上的冷启动出现回退。 | [#20219](https://github.com/ollama/ollama/issues/20219) |
| 云模型工具调用泛滥 | `mimo-v2.6-pro:cloud` 在 agent 会话中发出数百次几乎相同的工具调用。 | [#19672](https://github.com/ollama/ollama/issues/19672) |
| 模型输出未转义导致 XML 语法错误 | 模型输出中包含 `<` 或 `>` 字符时会导致 Ollama API 响应格式错误。 | [#15574](https://github.com/ollama/ollama/issues/15574) |

---

## 6. 对应用开发者的建议

**部署 CUDA 13 升级前请谨慎验证。** PR #21027 消除 JIT 编译的举措总体上是利好（冷启动更快、包体更小），但 0.40.21 对大尺寸 MoE 模型的 2 倍冷启动回退（Issue #20219）是另一个独立问题——如果你在 DGX Spark 或类似设备上运行多 GB 级别模型，请在升级推理栈前完成测试。

**用户名含空格且使用 Windows 自动启动的用户请注意 UX 问题。** 未加引号的路径问题（#20671）意味着 Windows shell 会在登录时弹出文件打开对话框。可手动在注册表中为路径加上引号作为临时缓解，直至官方修复发布。

**通过 OpenAI 兼容端点集成的中间件开发者：** 今日有三个 PR 提升了兼容性规范：`/v1/responses` 在达到 `max_output_tokens` 时正确报告 `status: "incomplete"`（#20514），在搜索阶段强制执行 `max_output_tokens`（#20831），以及网络搜索后正确计算提示词 token 数（#20163）。如果你依赖 usage 报告进行上下文管理，请对照新的行为核对你的 token 计量逻辑。

**CLI 工具开发者**应注意：`ollama run -x` 有了新的渲染器和 Agent Client Protocol（ACP）stdio 模式（#20815），支持深度 IDE 集成（如 Zed）。在涉及窗口大小变化的边界情况下，旧版流式行为可能有所变化。

**安全态势提醒：** 在原生认证机制落地之前（#14003），面对 17.5 万台暴露实例这一风险信号，如果你的 Ollama 实例有网络可达性，请通过防火墙规则或反向代理加以保护。

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

<think>The user wants me to translate the provided English technical report into Simplified Chinese. Let me carefully translate this while preserving all formatting, tables, links, and technical terms.

Key things to remember:
- Output ONLY the translation, no preamble or explanation
- Keep Markdown structure exactly
- Preserve URLs, issue numbers, code, etc.
- Use natural technical Chinese register
- Keep project names, slugs, versions as-is
- Issue numbers like #12345 stay as-is
</think>


# LiteLLM 摘要 — 2026-12-29

## 1. 今日要点

LiteLLM 团队今天处理两个高风险问题：一个是**关键级别的 Azure Entra 凭证泄漏回归**，影响 Chat-to-Responses 网桥（对使用 Entra 认证的 Azure 部署有影响）；另一个是 **Azure/Grok 的成本计算错误**，推理 token 被按补全 token 计费。平台层面，代理新增了将团队的密钥移动到不同组织的能力，同时上线了两个新的 OpenAI 兼容提供商（CoreThink Inference、Pareto Inference）。

## 2. 版本发布与破坏性变更

| # | 摘要 | 链接 |
|---|---------|------|
| — | 过去 24 小时内无新的稳定版本发布。`rc/1.117.0` 正在推进中，包含已 backport 的修复。 | — |

**在 flight 版本重要变更：** Chat-to-Responses 网桥现在会将 `extra_body` 中的 `azure_ad_token` 剥离后再转发给 Azure。如果你通过 Responses API 使用 Microsoft Entra 认证的 Azure OpenAI，请在该版本发布后尽快升级到最新的 `rc/1.117.0`。参见 PR #62234 和 #62226。

## 3. 新模型与硬件支持

| 提供商 | 新增项 | 说明 |
|----------|----------|-------|
| **CoreThink Inference** | 新增一级支持提供商（`coreThink/<model>`） | OpenAI 兼容端点 `inference.corethink.ai`；按响应报告成本。PR #62232。 |
| **Pareto Inference** | 新增一级支持提供商（`pareto/<model>`） | OpenAI 兼容；替换了之前的 draft PR。PR #53131。 |
| **Maple Proxy** | 功能请求：支持一级提供商 | 本地部署的 OpenAI 兼容代理，支持证明机制。Issue #58962（4 条评论）。 |
| **ARM64 Docker** | Bug 报告：`v1.83.14-stable` 镜像包含 amd64 二进制文件 | 在原生 ARM Linux 上无法运行，需要 x86 模拟。Issue #47887。 |

## 4. 性能与优化

| # | 摘要 | 影响 | 链接 |
|---|---------|--------|------|
| #57993 | 团队内用户级Spend现在从预先聚合的每日团队总量加载，不再逐条汇总请求日志。 | 大规模代理的仪表盘加载时间显著缩短。 | [PR #57993](https://github.com/BerriAI/litellm/pull/57993) |
| #59176 | MCP `/mcp` 请求每次调用对服务器配置重复序列化 4 次，并在 `CatalogSnapshots` 中深度拷贝所有服务器。配置 30 个 MCP 服务器时，CPU 使用率比 v1.104.x 高出一倍。 | CPU 开销随服务器数量线性增长；性能分析指向 `litellm/proxy/mcp_serve…`。 | [Issue #59176](https://github.com/BerriAI/litellm/issues/59176) |
| #59769 | **v1.114.1 存在严重性能回归** — 请求延迟增加，吞吐量急剧下降。回滚到 v1.113.x 可恢复正常。 | 正在调查的活跃回归问题；根因未明。 | [Issue #59769](https://github.com/BerriAI/litellm/issues/59769) |
| #62010 (隐含) | OpenTelemetry v2 根 span 现在在懒加载路由首次请求时正确命名。 | 分布式追踪更清晰；首次请求的 span 现在携带路由元数据。 | [PR #62210](https://github.com/BerriAI/litellm/pull/62210) |

## 5. 稳定性与回归

### 关键级别（p0–p1）

| # | 摘要 | 修复 PR | 链接 |
|---|---------|--------|------|
| #62096 | **Chat-to-Responses 网桥在 #62046 后将 `azure_ad_token` 转发到 `extra_body` 中给 Azure**，导致 Entra 认证调用返回 HTTP 400。 | #62234 / #62226 | [Issue #62096](https://github.com/BerriAI/litellm/issues/62096) |
| #59176 | MCP 成本随服务器数量线性增长，原因是重复序列化和深度拷贝。 | — | [Issue #59176](https://github.com/BerriAI/litellm/issues/59176) |

### 高优先级（p2）

| # | 摘要 | 修复 PR | 链接 |
|---|---------|--------|------|
| #62012 | **Azure/Grok 成本计算错误**：Grok 4.6 在 `completion_tokens` 之外报告推理 token，但 `generic_cost_per_token` 将 `max(0, completion - reasoning)` 按文本计费，然后对每个推理 token 再次按输出费率计费。 | — | [Issue #62012](https://github.com/BerriAI/litellm/issues/62012) |
| #59059 | `CheckBatchCost` 在未记录成本的情况下就淘汰了直通的托管批次（解码后的托管 ID 中缺少 model_id）。 | — | [Issue #59059](https://github.com/BerriAI/litellm/issues/59059) |
| #49638 | Presidio `pre_call` 掩码在 `stream=true` 时降级为无编号 token，导致 `output_parse_pii` 在 `/chat/completions` 流上永远无法还原原始值。 | — | [Issue #49638](https://github.com/BerriAI/litellm/issues/49638) |
| #31950 | Presidio `output_parse_pii: true` 可以还原 `message.content` 中的 PII，但无法还原 `message.tool_calls[].function.arguments` 中的 PII。 | — | [Issue #31950](https://github.com/BerriAI/litellm/issues/31950) |
| #59769 | v1.114.1 存在严重延迟/吞吐量回归（见性能部分）。 | — | [Issue #59769](https://github.com/BerriAI/litellm/issues/59769) |
| #60981 | 部署冷却时间到期且无健康探针时会被完全重新接纳，导致仍处于故障状态的部署立即接受一波失败的请求，然后再次进入冷却。 | — | [Issue #60981](https://github.com/BerriAI/litellm/issues/60981) |

### 中低优先级（p2–p3）

| # | 摘要 | 修复 PR | 链接 |
|---|---------|--------|------|
| #49366 | Bedrock Converse 向 Grok 4.6/4.7 和 Kimi K3 发送 `temperature`，即使设置了 `drop_params=True`，这些模型也会拒绝（它们的 cost-map 条目缺少 `supports_temperature`）。 | — | [Issue #49366](https://github.com/BerriAI/litellm/issues/49366) |
| #62037 | `str.isdigit()` 对 Unicode 上标数字（`²`）返回 `True`，导致仅用 `.isdigit()` 保护后接 `int()` 转换时抛出未处理的 `ValueError`。 | — | [Issue #62037](https://github.com/BerriAI/litellm/issues/62037) |
| #53338 | Vertex Gemini 图像路由每次请求都重建 Google 凭证并获取新的 OAuth token（`VertexBase` 实例级缓存问题）。 | — | [Issue #53338](https://github.com/BerriAI/litellm/issues/53338) |
| #59368 | 同步 Anthropic 流先记录第一条 `message_delta` 的输出计数；异步流则记录最后一条 — 导致 `usage` 报告不一致。 | — | [Issue #59368](https://github.com/BerriAI/litellm/issues/59368) |
| #62041 | 通过 Authelia ForwardAuth 访问管理后台 UI 时失败 — `/litellm/.well-known/litellm-ui-config` 缺少 session cookie 返回 HTTP 401。 | — | [Issue #62041](https://github.com/BerriAI/litellm/issues/62041) |
| #47887 | ARM64 Docker 镜像包含 amd64 二进制文件（在原生 ARM Linux 上报 `exec format error`）。 | — | [Issue #47887](https://github.com/BerriAI/litellm/issues/47887) |
| #62032 | **SQS 日志器在发送完成前就从内存队列中移除事件** — 发送失败时日志永久丢失，无重试机制。 | — | [Issue #62032](https://github.com/BerriAI/litellm/issues/62032) |
| #61447 | Bedrock Converse 在对话中途路由 Claude Code 会话时，将 Kimi/GLM 自己的推理内容作为普通答案文本发回。 | — | [Issue #61447](https://github.com/BerriAI/litellm/issues/61447) |
| #62019 | Anthropic `tool_result` 的 shape 随 `content` 是字符串还是单元素列表而变化，破坏了 prompt 缓存前缀匹配。 | — | [Issue #62019](https://github.com/BerriAI/litellm/issues/62019) |
| #21540 | **安全**：空的 `models` 列表授予全部访问权限；空的 `mcp_servers` 列表则不授予任何权限 — 默认行为相反，存在风险。 | — | [Issue #21540](https://github.com/BerriAI/litellm/issues/21540) |

## 6. 对应用开发者的影响

1. **如果你使用 Azure OpenAI + Entra 认证 + Responses API**：请在 `rc/1.117.0` 正式发布后立即升级。当前主分支存在回归问题，Entra token 被转发到请求体中，导致 400 错误。

2. **如果你路由到 Azure/Grok 模型**：当前的费用计算是错误的 — 推理 token 被双重计费。请通过提供商侧日志手动追踪成本，或等待修复上线。

3. **如果你在流式场景下使用 Presidio PII 保护**：流式 `pre_call` 掩码使用无编号占位符，`output_parse_pii` 无法还原。建议对敏感 PII 场景回退到非流式模式。

4. **如果你管理多个团队/组织**：代理现在可以正确地将团队的密钥移动到重新分配的目标组织 — 后续计费将路由到新组织。

5. **如果你在 Authelia/Traefik 后面运行管理后台 UI**：`/litellm/.well-known/litellm-ui-config` 端点需要 session cookie，请确保 ForwardAuth 中间件放行这个特定请求。

6. **如果你依赖 MCP 工具**：MCP 调用开销随配置的服务器数量增长。如果你有超过 ~20 台服务器，请监控 `/mcp` 延迟；修复跟踪在 #59176。

7. **如果你当前使用 v1.114.1 且遇到延迟飙升**：请回滚到 v1.113.x。回归问题已确认，正在调查中（#59769）。

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

<think>The user wants me to translate a technical report/digest from English to Simplified Chinese. I need to:

1. Translate the content accurately into natural technical Chinese
2. Preserve all markdown structure exactly
3. Keep URLs, code references, version numbers, PR/issue numbers as-is
4. Use the register of a Chinese developer newsletter

Let me translate section by section:

Title: "Unsloth Digest — 2026-12-29" → "Unsloth 每日速报 — 2026-12-29"

Let me work through this carefully, maintaining the technical accuracy and natural Chinese expression.
</think>


# Unsloth 每日速报 — 2026-12-29

## 1. 今日要点

Unsloth v0.1.943-beta 发布了 **Unsloth Dynamic v3.5**，将 Images、Video 和 Audio 统一为单一创意工作室，并重构了用户界面。同时，一系列性能优化 PR 也已合并：LoRA 训练启动时间缩短 1–5 秒，配合 dropout 重新计算层后训练速度提升 4–6%；A100 和 T4 上的 4-bit 推理不再依赖 bitsandbytes，性能明显提升。在 Studio 方面，修复了 GGUF 模型加载时无需等待 Hugging Face 的问题、聊天搜索范围不再受"最近 200 条"限制的问题，以及 strided 旋转位置编码中 cos/sin 表的错误结果问题。

---

## 2. 版本发布与破坏性变更

| 版本 | 变更 | 备注 |
|---------|--------|-------|
| **v0.1.943-beta** | Unsloth Dynamic v3.5 + 统一创意工作室（Images, Video, Audio） | 界面重构；Images/Video/Audio 合为统一工作室。在 NVIDIA、AMD 和 Windows 上均更快。 |
| **PR #27915** | NumPy 导入延迟至 draft head 构建时执行 | 修复了 Studio 工具沙箱测试中跨 Linux/macOS/Windows 的 `ModuleNotFoundError: No module named 'numpy'` 问题。 |

未检测到 24 小时窗口内的废弃公告或迁移指引。

---

## 3. 新模型与硬件支持

| 领域 | 详情 | 来源 |
|------|--------|--------|
| **Audio GPU 选择** | 音频模型支持显式 GPU 索引指定（`gpu:0`、`cuda:1`、`hip:1`、`xpu:1`） | [PR #26312](https://github.com/unslothai/unsloth/pull/26312) |
| **图像编辑 API** | Studio 后端新增 OpenAI 兼容的 `POST /v1/images/edits` 端点 | [PR #25381](https://github.com/unslothai/unsloth/pull/25381) |
| **语音听写** | 听写语言下拉菜单新增捷克语（`cs`）；支持本地 STT 模型路径 | [Issue #27448](https://github.com/unslothai/unsloth/issues/27448) |
| **macOS** | 请求仅菜单栏模式（隐藏 Dock 图标）—— 功能请求中 | [Issue #24614](https://github.com/unslothai/unsloth/issues/24614) |

**尚未解决**：Nemotron-3.5-transcribe-30B 在 CUDA 上的张量并行仍不支持（[Issue #19515](https://github.com/unslothai/unsloth/issues/19515)，3 条评论）。

---

## 4. 性能与优化

### 已合并或即将合并

| PR | 优化内容 | 量化收益 |
|----|-------------|-----------------|
| [#27922](https://github.com/unslothai/unsloth/pull/27922) | LoRA 训练启动延迟优化（梯度检查点 + dropout 重新计算） | 提前 1–5 秒启动；重训练层吞吐量提升 4–6% |
| [#27918](https://github.com/unslothai/unsloth/pull/27918) | 4-bit 推理无 bitsandbytes（A100 批处理、T4 首 token） | A100（4–16 并发提示）吞吐量约提升 1.4 倍；T4 首 token 更快 |
| [#27912](https://github.com/unslothai/unsloth/pull/27912) | GGUF 模型加载：本地已有模型跳过 Hugging Face 检查 | 每次加载节省约 0.5 秒；网络不稳定时最多节省约 10 分钟 |
| [#27923](https://github.com/unslothai/unsloth/pull/27923) | RoPE：strided cos/sin 表的正反向计算修正 | 正确性修复（此前存在静默错误值） |
| [#27919](https://github.com/unslothai/unsloth/pull/27919) | 网页连接超时缩短 | 10 秒连接 + 静默读取限制，替代约 60 秒卡顿 |

### 进行中的工作

| PR | 领域 |
|----|------|
| [#27901](https://github.com/unslothai/unsloth/pull/27901) | 聊天搜索扩展至所有历史记录，不再限于最近 200 条 |
| [#27833](https://github.com/unslothai/unsloth/pull/27833) | 完整捕获宽表 Python 输出的所有列（不再捏造数据） |
| [#27821](https://github.com/unslothai/unsloth/pull/27821) + [#27836](https://github.com/unslothai/unsloth/pull/27836) | Deep Research 读取完整文件及所有匹配段落 |
| [#27887](https://github.com/unslothai/unsloth/pull/27887) | Side chat 读取"Chat with files"附加的文件 |
| [#27830](https://github.com/unslothai/unsloth/pull/27830) | 解析网页页脚的营业时间、电话、邮箱 |
| [#27854](https://github.com/unslothai/unsloth/pull/27854) | 模型加载期间发起的新聊天使用该模型的 system prompt |
| [#27853](https://github.com/unslothai/unsloth/pull/27853) | 模型加载期间修改的设置归属于该模型 |

---

## 5. 稳定性与回归问题

**高优先级**

| Issue | 严重程度 | 状态 | 修复 PR |
|-------|----------|--------|--------|
| 速度回退：RTX 3060 从 70 t/s 降至 20 t/s（2025/11/12 更新后）([#22937](https://github.com/unslothai/unsloth/issues/22937)) | **高** — 消费级 GPU 吞吐量损失 3 倍 | OPEN | 无 |
| Muse Glimmer 1.5 4q 在 Tesla P100 上 token/s 下降 50%（最新更新后）([#27884](https://github.com/unslothai/unsloth/issues/27884)) | **高** — Kepler 旧显卡上的回归 | OPEN | 无 |
| Qwen-Image-2.1 int8：图片任务间 RAM 未释放，排队任务逐步变慢（[#27904](https://github.com/unslothai/unsloth/issues/27904)) | **高** — 图片管线内存泄漏 | OPEN | 无 |

**中优先级**

| Issue | 严重程度 | 状态 | 修复 PR |
|-------|----------|--------|--------|
| 桌面应用在启动画面冻结 —— WebKit 渲染器（Ubuntu 26.04）（[#24580](https://github.com/unslothai/unsloth/issues/24580)) | 中 | OPEN | 无 |
| 桌面应用卡顿 —— 长对话后 WebKitWebProcess CPU 占用约 100%（[#27739](https://github.com/unslothai/unsloth/issues/27739)) | 中 | OPEN | 无 |
| Windows Smart App Control 阻止未签名的 `libtorchaudio.pyd`（[#22805](https://github.com/unslothai/unsloth/issues/22805)) | 中 | CLOSED | 无 |
| 多轮 agentic 工具调用时 `Error communicating with custom/vllm`（[#27193](https://github.com/unslothai/unsloth/issues/27193)) | 中 | CLOSED | 无 |
| Context Length Compaction 在超长轮次时丢失整个对话（[#20305](https://github.com/unslothai/unsloth/issues/20305)) | 中 | OPEN | 无 |

**低优先级 / 已关闭**

| Issue | 状态 | 备注 |
|-------|--------|------|
| MCP server 开关在每次新聊天时重置为关闭（[#26234](https://github.com/unslothai/unsloth/issues/26234)) | CLOSED | — |
| 工具调用审批竞态条件导致生成挂起（[#26651](https://github.com/unslothai/unsloth/issues/26651)) | CLOSED | — |
| 图像模型 bnb-4bit `quant_state is required` 错误（[#24790](https://github.com/unslothai/unsloth/issues/24790)) | CLOSED | — |
| 浏览器面板在加载失败后卡住（WebView2 "already exists"）（[#27150](https://github.com/unslothai/unsloth/issues/27150)) | CLOSED | — |

---

## 6. 对应用开发者的影响

**可立即利用的性能提升**
- 若使用 4-bit 量化推理，v0.1.943 中的无 bitsandbytes 路径在 A100 和 T4 上实测更快——无需改动代码，更新版本即可。
- GGUF 模型加载现对磁盘缓存模型大幅降低成本；若有预加载模型的逻辑，每次模型切换预计减少约 0.5 秒延迟。
- LoRA 微调流水线同时受益于更快的启动（1–5 秒）和 dropout 层 4–6% 的 epoch 吞吐量提升。

**Studio 可靠性改进**
- 聊天历史搜索现覆盖所有对话，不再仅限于最新 200 条——在 Unsloth 之上构建搜索增强型 UI 现已完全可行。
- Side chat 现在能正确读取附加文件，Deep Research 读取完整文档；若有文档检索工作流，这一修复填补了一个静默的准确性缺口。
- Strided RoPE 表计算现已修正（修复了任何使用转置或切片旋转缓存的部署中的静默正确性 bug）。

**行动项**
- **RTX 3060 和 Tesla P100 用户**：当前 beta 版存在性能回退——在生产工作负载升级前，请关注上游修复进展。
- **Windows 部署**：v0.1.943 已解决 `libtorchaudio.pyd` 被 Smart App Control 拦截的问题；升级以解除签名应用强制执行限制。
- **长时间运行的 agentic 流水线**：MCP 服务器状态和工具确认竞态条件已修复——升级以减少静默工具访问失败。
- **图像生成工作负载**：Qwen-Image-2.1 int8 内存泄漏问题仍开放——若在重复图像任务中遇到 OOM，建议暂时锁定上一版本或密切监控内存使用。

</details>

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*
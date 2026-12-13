# AI 基础设施日报 2026-12-13

> 生成时间: 2026-12-13 09:45 UTC | 覆盖项目: 6 个

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## 横向对比

<think>The user wants me to translate the entire English technical report into Simplified Chinese, maintaining all formatting exactly. Let me produce a high-quality translation that reads naturally to Chinese developers.
</think>


# 跨项目生态系统对比报告 — 2026-12-13

---

## 1. 生态系统概览

AI推理基础设施生态正处于一个激烈的成熟期——**正确性加固**的步伐已经超越了新功能的推出速度。今天五个项目中有四个（vLLM、SGLang、llama.cpp、Ollama）没有发布任何标记版本，说明在经历了Q4快速的功能扩张之后，各项目正在协调进入一轮稳定化周期——尤其是投机解码（speculative decoding）、KV卸载（KV offloading）和多模态流水线。LiteLLM和Unsloth是例外：LiteLLM发布了稳定版更新（v1.113.4），同时还在应对依赖项CVE和关键的SDK导入bug；Unsloth则推送了一个包含Qwen4支持和GGUF训练加速的beta版本。本周最显著的跨项目信号，是各方同时向**混合稀疏-稠密架构**（Nemotron Shortcut、DeepSeek MegaMoE、HiSparse）推进，并为每种架构定制内核，以及业界逐渐形成共识：**前缀缓存正确性**和**内存池大小调优**是这些引擎在支撑长时间跨度的Agent工作负载之前的最后一公里可靠性问题。

---

## 2. 活跃度对比

| 项目 | Issues（活跃） | PRs（活跃） | Releases（24 h） | 要点 |
|---|---|---|---|---|
| **vLLM** | 139 | 500+ | **0** | KV卸载为主（8+ PRs）；Nemotron Shortcut落地 |
| **SGLang** | ~80 | ~150 | **0** | 投机解码CUDA Graph重构；PD拆解路线图 |
| **llama.cpp** | ~70 | ~120 | **0** | 解析器模糊测试浪潮；MXFP4 AVX2优化 |
| **Ollama** | ~50 | ~50 | **0** | InferHunt解析器修复（一位贡献者10+ PRs）；Linux桌面应用 |
| **LiteLLM** | ~30 | ~40 | **1**（v1.113.4 稳定版 + LTS） | 安全补丁，change-request引擎走向成熟 |
| **Unsloth** | ~20 | ~15 | **1**（v0.1.934-beta） | GGUF训练T4加速1.4×；Snapdragon NPU支持 |

**解读：** vLLM和SGLang在提交量上保持着最高的绝对工程吞吐量，与其作为前沿模型架构主要研究载体的定位一致。Ollama和llama.cpp呈现出另一种模式——贡献者多元化，以大量小型、聚焦正确性的PR为主。LiteLLM今天的单一稳定版背后掩盖了orjson CVE应对带来的大量变更。Unsloth的beta发布节奏反映了其作为训练框架的独特定位，与推理引擎的发布模型截然不同。

---

## 3. 模型支持竞赛

| 模型 / 架构 | vLLM | SGLang | llama.cpp | Ollama | Unsloth |
|---|---|---|---|---|---|
| **Nemotron Shortcut（FP16 GDP + NVFP4）** | ✅ 已发布 | — | — | ✅ Gemma4 + Bolt | — |
| **DeepSeek-V4 / V4.1** | ✅ DeepGEMM MegaMoE | ✅ SWA重建 + mHC overlap | — | ✅ Tool-call解析器 | — |
| **GLM-5.3 / HiSparse** | ⚠️ 前缀缓存回归 | ⚠️ 混合DSA/KDA池（WIP） | — | — | — |
| **Qwen3.5 / 4 MoE（XPU/MLX）** | ✅ XPU SP fused AG-GEMM | ✅ MLX DFlash2 | — | — | — |
| **Qwen4-35B-A3B（qwen4exp）** | ✅ 支持已落地 | ✅ 完整支持 | ⚠️ 多处回归 | ⚠️ Thinking分割bug | ⚠️ 乱码输出 IQ4_XS |
| **Qwen3-VL（视频）** | — | ✅ 帧组编码 | — | ⚠️ Thinking解析器bug | — |
| **Mellum2-12B（NPU）** | — | ✅ 昇腾NPU后端 | — | — | — |
| **Apertus v1.5（多模态）** | — | — | ✅ 审查中 | — | — |
| **PTQ1_0 三元量化** | — | — | ✅ 审查中 | — | — |
| **Snapdragon NPU** | — | — | — | — | ✅ 已完成 |
| **Inkling-2-Mini** | — | — | — | — | ⚠️ 上下文窗口回归 |

**竞赛评估：** vLLM在**Hopper/Blackwell MoE优化**上领先（DeepGEMM、NVFP4 Marlin、Nemotron GDP状态）。SGLang在**投机解码CUDA Graph正确性**和**NPU支持**（Mellum2）上领先。llama.cpp在**CPU端量化多样性**上领先（PTQ1.0、MXFP4）。Ollama在**开发者体验广度**上领先，但在新模型的正确性上落后。Unsloth在**量化模型微调速度**上领先，但在Qwen4上正与多处回归搏斗。

---

## 4. 性能前沿

当今的优化版图围绕四个截然不同的主战场展开：

### KV Cache管理（vLLM + SGLang）
两个引擎正在收敛到同一个命题：**分层KV存储是解决受限内存下长上下文工作负载负载的唯一路径**。vLLM的努力更为成熟（RD2H、预取、自动调优、规范加载路径、错误隔离——6+ PRs），SGLang正在追赶，其PD拆解路线图亦在列。本项目中一个关键的公开bug影响两者：**混合注意力模式下前缀缓存正确性**——目前在vLLM的GLM-5.3 HiSparse和SGLang的DSA混合模型中均存在问题，仍在调查中。

### 投机解码内核（vLLM + SGLang）
这是整个生态系统中技术含量最高的优化线索。SGLang的DFlash目标-验证CUDA Graph录制（#57673）最为新颖——它通过将贪心接受决策直接编码进图结构中，消除了图后贪心内核。vLLM的Nemotron Shortcut FP16 GDP状态和Marlin NVFP4路由专家解决了一个互补的瓶颈：**草稿模型的显存带宽降低**。llama.cpp没有投机解码；Ollama在MLX上有DFlash2，但存在温度相关回归。

### 量化内核（llama.cpp + vLLM + Unsloth）
三条不同战线：llama.cpp的**MXFP4 AVX2 6.25× 反量化加速**是头条——这表明CPU端量化推理仍有大量优化空间。vLLM的**Marlin内核用于NVFP4路由专家**（含LoRA支持）瞄准Blackwell数据中心部署。Unsloth的**GGUF训练T4加速1.4×**弥合了预算硬件上量化模型微调的速度差距。

### 内存与批处理（SGLang主导）
SGLang拥有最活跃的内存管理线索：`req_to_token`池双重计数修复（#56213）、CUDA graph上限状态吸收（已关闭）、图上限以上解码批次（#53431）、扩散层停放。这是一项基础性工作——修复这些bug能有效提升KV cache容量，消除在轻负载下不可见但在生产并发下具有破坏性的病态慢状态。

### 分布式服务（LiteLLM + vLLM）
LiteLLM的Redis Stream复制（#54061）和vLLM的Mooncake RD2H KV传输（#72612）代表了多区域/多节点服务的两种不同方案。LiteLLM解决元数据一致性；vLLM解决计算到存储的带宽问题。两者目前均未达到生产就绪状态。

---

## 5. 层级定位

| 层级 | 项目 | 定位 |
|---|---|---|
| **训练 / 微调** | **Unsloth** | 独家。聚焦量化模型上的梯度计算权重更新；以硬件支持广度（CUDA、ROCm、Apple Silicon、XPU，现已支持Snapdragon NPU）差异化。其他所有项目均将训练视为范围之外。 |
| **本地推理运行时** | **llama.cpp**, **Ollama** | llama.cpp：底层ggml图执行，多后端（CUDA、Vulkan、HIP、SYCL、Metal、CPU）。Ollama：带opinionated封装的友好开发体验，一键模型管理，桌面集成。 |
| **推理服务引擎** | **vLLM**, **SGLang** | 两者均面向高吞吐生产推理。vLLM更保守，在Hopper/Blackwell上更经实战验证；SGLang在投机解码和拆解服务上更激进。关键差异点：SGLang有Rust gRPC API，支持KV cache事件流（#54472）；vLLM没有。 |
| **LLM网关 / 代理** | **LiteLLM** | 独家。坐落于任意推理端点（vLLM、SGLang、Ollama、OpenAI、Vertex等）之前，提供路由、负载均衡、费用追踪，并正在通过change-request引擎向Agent工作流编排演进。 |
| **CLI / 开发者工具** | **Ollama**, **Unsloth** | Ollama面向最终用户的模型消费；Unsloth面向做权重更新的ML工程师。两者均在向桌面集成迈进（Ollama Linux桌面应用、Unsloth Studio）。 |

**重叠风险：** vLLM和SGLang正在日益重叠。SGLang的Rust gRPC服务器和KV事件流直接与vLLM的OpenAI兼容API竞争。两者现在均支持相同的投机解码算法、KV卸载和多模态流水线。差异化正在收窄至：**SGLang = 更多功能、更快的实验迭代；vLLM = 更广的算子基底、更慢但更稳定的发布节奏。**

---

## 6. 趋势信号

### 信号1：混合稀疏-稠密架构是下一个硬骨头
**Nemotron Shortcut（GDP状态）**、**DeepSeek MegaMoE（DeepGEMM）**、**GLM HiSparse（混合注意力）**和**Qwen4稀疏注意力**同时出现在各个项目中，标志着业界已经超越纯稠密Transformer。这一基础设施影响是严峻的：每种架构都需要针对注意力（稠密 vs. 滑动窗口 vs. KDA）、量化（标准 vs. 路由专家）和KV cache管理（全层 vs. 分层）定制内核路径。**Agent开发者应为每种模型做特定验证做准备，而不仅仅是架构无关的提示词工程。**

### 信号2：投机解码即将达到生产就绪状态
经过两年的实验性支持，投机解码的正确性终于开始被系统性地解决：SGLang的CUDA Graph录制消除了最后一个延迟捕获开销，vLLM的Nemotron GDP状态降低了草稿模型显存占用，Ollama的MLX DFlash2在Apple Silicon上运行。剩余障碍是**混合模型组合**（投机 + Mamba = SGLang中的静默数据损坏）和**温度相关回归**（Ollama DFlash2在temp 0.2时）。预计稠密模型的投机解码在1-2个发布周期内将达到生产就绪。

### 信号3：长尾后端问题尚未解决
llama.cpp的70+个活跃issues横跨AMD Strix Halo上的Vulkan崩溃、Intel Arc B580上的SYCL崩溃、RDNA3上HIP flash attention NaN、CUDA Q8_1正确性修复——全部同时活跃。Ollama面临goroutine泄漏、macOS共享内存shape错误和tool-call解析器损坏。这反映了一个根本性的架构张力：**"运行在任何地方"的抽象层，同时也在阻止对任何一个目标的深度优化。** 在非NVIDIA硬件上运行生产推理的团队应与上游项目保持密切联系，并为变通方案预留预算。

### 信号4：LiteLLM的Change-Request引擎预示着网关商品化
LiteLLM的change-request引擎（提案版本管理、审批流程、Agent编辑签名Webhook）走向成熟，表明LLM网关层正在从**简单代理**演变为**Agent工作流编排器**。这是一个重要的战略转变：LiteLLM的竞争不再仅仅围绕路由正确性，而是围绕AI生成变更的**治理和可审计性**。在Agent化流水线中使用LiteLLM的组织应将change-request功能视为合规机制来评估。

### 信号5：安全暴露面在扩大
今天的两个独立安全事件——**LiteLLM代理extra中的orjson CVE**和**Ollama流式处理程序中的goroutine泄漏攻击面**——说明推理基础设施的攻击面正在从模型提取扩大到**资源耗尽和供应链依赖攻击**。orjson CVE尤其值得警惕：它影响的是大多数运营商从未审计过的间接依赖。**从安全姿态角度，应将推理基础设施视为应用基础设施来对待。**

### Agent / 应用开发者行动建议

| 周期 | 行动 |
|---|---|
| **立即** | 在LiteLLM部署中修补orjson。在goroutine泄漏（#17131）修复前，避免在不受信任的网络环境中使用Ollama流式端点。每次Ollama更新后明确测试tool-call路径，鉴于当前解析器正处于高变动期。 |
| **短期（2–4周）** | 对需要KV事件可见性的生产Agent流水线，评估SGLang的Rust gRPC API。对于逼近主机内存限制的长上下文工作负载，关注vLLM KV卸载修复。测试DeepSeek-V4 SWA重计算标志（`--enable-swa-recompute`）以获得10×前缀缓存命中延迟改善。 |
| **中期（1–2个季度）** | 为混合模型验证（Nemotron Shortcut、HiSparse、MoE）预留工程时间，因为这些架构在微调checkpoint中正在成为主流。关注llama.cpp的PTQ1.0三元量化走向成熟——以每权重1.75比特的压缩率，它将使此前在边缘硬件上无法运行的模型成为可能。现在Snapdragon NPU支持已完成，评估Unsloth v0.1.934+用于Apple Silicon上的GGUF微调。 |
| **长期（2个季度以上）** | 为vLLM/SGLang收敛做规划。如果你目前是架构无关的，未来标准化的选择依据将越来越多地取决于生态系统因素（团队熟悉度、托管服务支持、微调集成），而非原始功能差异。 |

---

## 各项目详细报告

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to translate it naturally while preserving the Markdown structure, URLs, code references, etc. Let me translate this carefully, maintaining the technical register and natural Chinese expression.
</think>


# vLLM 项目日报 — 2026-12-13

## 1. 今日要点

KV offloading 依旧是 vLLM 项目的主战场：一条新的 Mooncake RD2H（Remote Device-to-Host）KV 传输路径的 PR 已合入（#72612），一个 offloading 错误隔离的 PR 也已就绪（#73139），而 `--kv-offloading-size` 内存超分配这一顽固 bug（#53042，6 条评论）仍在活跃讨论中。在模型侧，面向 Hopper/Blackwell 部署的 FP16 Nemotron Shortcut GDP 状态支持（#73935）和 NVFP4 路由专家 Marlin 内核（#73391）均已发布 PR。过去 24 小时内无版本发布。

---

## 2. 版本发布与破坏性变更

| 项目 | 详情 |
|---|---|
| **无** | 过去 24 小时无版本标签。 |

---

## 3. 新模型与硬件支持

| 范围 | 项目 | 说明 | PR / Issue |
|---|---|---|---|
| **Nemotron Shortcut** | FP16 Gated DeltaProduct（GDP）循环状态，Hopper & Blackwell | 每个循环状态元素存储量减半；基于 #73425 构建 | [#73935](https://github.com/vllm-project/vllm/pull/73935) |
| **Nemotron Shortcut** | NVFP4 路由专家 via Marlin 内核（启用 LoRA 支持） | NVFP4 上 MoE LoRA 的必要条件；使用 CuTe-DSL 截断 ReLU² | [#73391](https://github.com/vllm-project/vllm/pull/73391) |
| **Nemotron Shortcut** | 直接从 patch grid 构建图像提示 token IDs | 避免冗余的文本 tokenization；128 帧视频预处理提速 16% | [#71738](https://github.com/vllm-project/vllm/pull/71738) |
| **DeepSeek-V3.2 / GLM-5.x** | NVFP4 和 BF16 专家的 DeepGEMM MegaMoE | NVFP4 权重不再在 GB200 上回退到 all2all；与数据+专家并行 decode 相关 | [#72923](https://github.com/vllm-project/vllm/pull/72923) |
| **Qwen 3.5 MoE（XPU）** | MoE 的序列并行与融合 AG-GEMM/GEMM-RS | 移除每层全 token 残差流的 all-reduce | [#73110](https://github.com/vllm-project/vllm/pull/73110) |
| **GLM-5.3（HiSparse）** | 混合模型下 prefix-cache 命中回归修复调查中 | OffloadingConnector 仅 offload indexer 组；KDA/Mamba 状态保留在 GPU | [#72828](https://github.com/vllm-project/vllm/issues/72828) |
| **ROCm（gfx1201）** | Unified-attention LDS 限制修复 backport | v0.25.0 回归；AITER kernel 超出了 LDS 限制 | [#48723](https://github.com/vllm-project/vllm/issues/48723) |

---

## 4. 性能与优化

| 类别 | 说明 | 数据 | PR / Issue |
|---|---|---|---|
| **KV Offload — RD2H** | 新的 Mooncake Remote Device-to-Host KV 传输路径 | `kv_offload` 目录下约 63 行净增量 | [#72612](https://github.com/vllm-project/vllm/pull/72612) |
| **KV Offload — 错误隔离** | 致命复制引擎错误（如 NIXL TimeoutError）现被隔离在 worker 层，不再冒泡到 coordinator | 分布式部署的纵深防御 | [#73139](https://github.com/vllm-project/vllm/pull/73139) |
| **KV Offload — 加载截止自动调优** | 在 worker 初始化时按 GPU 自动调优 DMA/Triton 加载截止阈值（可选） | 替换原来在单张 H100 上调优的两个常量 | [#66511](https://github.com/vllm-project/vllm/pull/66511) |
| **KV Offload — 规范加载路径** | 按 fragment 大小选择 CPU→GPU 加载路径；避免对小传输使用错误路径 | 修复 #57342 | [#66510](https://github.com/vllm-project/vllm/pull/66510) |
| **KV Offload — 预取** | 在 forward pass 之前提交异步加载，而非从 `post_forward` 中触发 | `transfer_async` 在提交时对已在队列中的 GPU 工作加栅栏 | [#72410](https://github.com/vllm-project/vllm/pull/72410) |
| **KV Offload — 读写调度** | 存储读取不再在慢速层级后台写入之后排队等待 | 大幅提升读取速度，不影响写入 | [#73165](https://github.com/vllm-project/vllm/pull/73165) |
| **KV Offload — 检查点重建** | 在 CRIU 进程检查点之间重建原生 CPU KV 层；修复大 GLM/Kimi 配置下 ghost-file 限制导致的 OOM | 大缓存此前会复现 capture 失败 | [#69973](https://github.com/vllm-project/vllm/pull/69973) |
| **CUDA Graph 捕获** | 讨论：1,024 token 默认捕获大小在 B300（Qwen3.8-Flash-Next）上导致慢速 eager prefill | Triton/FLA GDN 后端上 TTFT 回归约 30 ms | [#62556](https://github.com/vllm-project/vllm/issues/62556) |
| **Prefix caching** | `--prefix-match-unit` 恢复了混合模型下的 prefix 命中，但在 Triton/FLA GDN 后端上 TTFT 增加约 30 ms | 单卡 L40 测量；混合注意力与全注意力对比 | [#67674](https://github.com/vllm-project/vllm/issues/67674) |
| **DeepSeek-V4 推测解码** | DeepGEMM MegaMoE 消除 GB200 上 NVFP4 专家在数据+专家并行 decode 中的 all2all gather 开销 | MoE 专家吞吐量提升 | [#72923](https://github.com/vllm-project/vllm/pull/72923) |
| **Rust vs. PyTorch 预处理** | Rust 版多模态预处理与 PyTorch 的基准测试跟踪 | 跟踪 Issue；尚无数据 | [#47601](https://github.com/vllm-project/vllm/issues/47601) |

---

## 5. 稳定性与回归

按评论量排序（评论量作为严重性/紧迫性的代理指标）：

| 严重性 | Issue | 说明 | 状态 | 修复 PR |
|---|---|---|---|---|
| 🔴 **高** | [#71356](https://github.com/vllm-project/vllm/issues/71356) | GrpcLlm `--remote-generation-url` 对 gateway loopback serving 支持不完整 | Open，44 条评论 | — |
| 🔴 **高** | [#61698](https://github.com/vllm-project/vllm/issues/61698) | ROCm BYOG 需要可复现的 eval/benchmark 以进行性能敏感 PR review | Open，32 条评论 | — |
| 🔴 **高** | [#72828](https://github.com/vllm-project/vllm/issues/72828) | GLM-5.3-Flash HiSparse 混合模型丢失 prefix-cache 命中（indexer offload，但 KDA/Mamba 保留在 GPU） | Open，8 条评论 | — |
| 🟠 **中** | [#53042](https://github.com/vllm-project/vllm/issues/53042) | `--kv-offloading-size N` 实际分配了 **1.92× N** 的主机内存作为不可回收 shmem → 4 节点 GB200 上 OOMKill | Open，6 条评论 | — |
| 🟠 **中** | [#43226](https://github.com/vllm-project/vllm/issues/43226) | EngineCore 崩溃：async KV connector 为已 abort 请求上报传输完成时，assert `req_id in self.requests` 在 `Scheduler._update_from_kv_xfer_finished` 中触发 | Open，9 条评论 | — |
| 🟠 **中** | [#49210](https://github.com/vllm-project/vllm/issues/49210) | MTP 推测解码 + xgrammar 结构化输出在 v0.25.1 上出现 EngineCore 活锁（100% CPU，无崩溃） | Open，8 条评论 | — |
| 🟠 **中** | [#65907](https://github.com/vllm-project/vllm/issues/65907) | DeepSeek-V4.1 + DSpark 推测解码在 `--gpu-memory-utilization=0.97` 时启动 OOM（v0.32.0 正常） | Open，5 条评论 | — |
| 🟠 **中** | [#69047](https://github.com/vllm-project/vllm/issues/69047) | Qwen3.5 家族 MTP（k=3）在 CUDA MPS 下两引擎共用一张 H200 时出现非法内存访问（v0.33.0） | Open，7 条评论 | — |
| 🟡 **低** | [#49546](https://github.com/vllm-project/vllm/issues/49546) | Marlin W4A8-FP8 在 GB10/sm_121a 上静默损坏输出；temp=0 时出现重复 `</think>` 循环 | Open，7 条评论 | — |
| 🟡 **低** | [#49125](https://github.com/vllm-project/vllm/issues/49125) | 全块晋升后已失效的部分 prefix-cache 哈希被复活（纯 Python，无 CUDA 依赖） | Open，6 条评论 | — |
| 🟡 **低** | [#72417](https://github.com/vllm-project/vllm/issues/72417) | Chore：将 `ty`（ruff type-checker）基线逐步降没，以强制执行除 `import-not-found` 外的所有规则 | Open，13 条评论 | — |
| ✅ **已解决** | [#73977](https://github.com/vllm-project/vllm/pull/73977) | Bugfix：不要按比例 RoPE 因子缩放 `max_model_len` | 同日提交 PR | Self |
| ✅ **已解决** | [#69570](https://github.com/vllm-project/vllm/pull/69570) | MultiConnector 对 `finished_recving` 去重；scheduler 对未跟踪请求加防护（#53049） | PR 开放 | — |
| ✅ **已解决** | [#69465](https://github.com/vllm-project/vllm/pull/69465) | 修复 DCP ShardQ 在 GLM-5.3 上 DCP == TP 时崩溃（共享 indexer 层） | PR 开放 | — |

---

## 6. 对应用开发者的影响

1. **使用 `--remote-generation-url` 的 gateway 运维方**：GrpcLlm sidecar 路径（#71356，44 条评论）仍不完整。若你依赖 vLLM 作为前端连接外部推理 gateway，在 loopback 路径定型之前不建议在生产环境部署，相关能力仍在快速迭代中。

2. **Blackwell 上的 DeepSeek-V4 / GLM-5.x MoE 用户**：DeepGEMM MegaMoE PR（#72923）专门针对 GB200 上 NVFP4 和 BF16 专家路径进行了优化。如果你运行 `nvidia/GLM-5.3-NVFP4` 或 DeepSeek-V3.2 MoE 且采用数据+专家并行 decode，该变更一旦合入将显著降低 all2all 开销。

3. **混合注意力+Mamba 模型运维方**：GLM-5.3-Flash 在 HiSparse 配置下的 prefix caching 已损坏（#72828）—— KDA/Mamba 状态未随 indexer 一起 offload，多轮对话的 prefix 复用失效。在将 nightly 版本升级到生产 KDA 工作负载之前，请密切关注此 issue 的进展。

4. **XPU（Intel）+ Qwen 3.5 MoE**：MoE 融合 AG-GEMM 的序列并行（#73110）消除了 MoE 层每层一次的 all-reduce。如果你使用的是 Intel Data Center GPU（Ponte Vecchio 或更新型号），此变更将降低内存带宽压力。

5. **Nemotron Shortcut 用户**：今日两条 PR 同时落地—— FP16 GDP 状态（#73935）将 Hopper/Blackwell 上的循环状态显存减半，Marlin 后端 NVFP4 专家（#73391）解除了 NVFP4 权重上 LoRA 微调的阻碍。建议两条 PR 均合入 main 后再升级。

6. **KV offloading 部署方**：1.92× 主机内存超分配 bug（#53042）仍未修复。如果你在线上主机的 `--kv-offloading-size` 上设置了较大值，实质上你的池预算被砍了一半，大规模部署下可能触发 OOMKill。请务必监控 `shm` 使用量，或将 `offloading-size` 控制在可用主机内存的约 52% 以内，直至该 bug 修复。

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

<think>The user wants me to translate the English technical report about SGLang into Simplified Chinese. I need to translate it naturally while preserving all the formatting, links, and technical terms exactly as specified.

Let me translate section by section:

1. Title: "SGLang Daily Digest — 2026-12-13" → "SGLang 每日摘要 — 2026-12-13"

2. Section 1: Today's Highlights - translate naturally

3. Section 2: Releases & Breaking Changes - keep tables, translate descriptions

4. Section 3: New Model & Hardware Support - translate model names only if they're Chinese brand names, keep technical names

5. Section 4: Performance & Optimization - translate technical descriptions naturally

6. Section 5: Stability & Regressions - translate descriptions naturally

7. Section 6: What This Means for Application Developers - translate takeaways naturally

Let me proceed with the translation:
</think>


# SGLang 每日摘要 — 2026-12-13

## 1. 今日要闻

SGLang 正在积极推进投机解码性能优化，两个新的 PR 聚焦于 CUDA Graph 优化：**#57673** 提出将贪心接受和 KDA 提交直接记录到目标验证图中，以消除图后置的 eager kernel；与此同时 **#51067** / **#51057** 配合工作，预先调整 EAGLE 后期验证图池大小并提升键值上界，从而减少延迟捕获带来的开销。在正确性方面，**#56213** 正在修复一个关键的内存分配 bug——`req_to_token` 池的分配曾被计入 KV cache 规模测量前的可用内存中，造成重复计算；而 **#57588** 修复了 macOS Apple Silicon 上多模态请求的共享内存 shape 错误。PD  disaggregation 路线图（**#43699**）仍是核心架构主题，现已延伸至 **#43533** 对混合 DSA/KDA 模型的支持。

---

## 2. 版本发布与破坏性变更

| 项目 | 描述 | 链接 |
|------|------|------|
| 无新标签版本 | 最近 24 小时内无发布 | — |

---

## 3. 新模型与硬件支持

| 模型 / 硬件 | 详情 | 链接 |
|-------------|------|------|
| **JetBrains Mellum2-12B-A2.5B**（Base/Thinking） | 新增 Ascend NPU 后端支持 `mellum`；处理每层 YaRN RoPE 和滑动窗口层，无 attention sink（Qwen3-MoE 风格，64 个专家，top-8，共享专家）。 | [#57667](https://github.com/sgl-project/sglang/pull/57667) |
| **DeepSeek-V4** SWA 驱逐重建 | 新增 `--enable-swa-recompute` 标志，通过重放最近 5,632 个 token 重建被驱逐的滑动窗口 KV，而非完整前缀重填（120K token 提示词：TTFT **2.21s → 0.21s**）。 | [#43009](https://github.com/sgl-project/sglang/pull/43009) |
| **NVIDIA H20** MoE（E=128, N=768） | Bug 报告：BF16 fused-MoE Triton 配置在该 shape 下缺失；H20 仅配备 FP8，导致回退失败。 | [#55722](https://github.com/sgl-project/sglang/issues/55722) |

---

## 4. 性能与优化

| 类别 | 变更 | 影响 | 链接 |
|------|------|------|------|
| **投机解码（DFlash）** | 将贪心接受 + KDA 提交记录到目标验证 CUDA graph 中；取代延迟图捕获方案。 | 消除图后置的 eager kernel 开销；降低解码步延迟。 | [#57673](https://github.com/sgl-project/sglang/pull/57673) |
| **EAGLE 后期验证图** | 按最大 batch 规模预分配图池；通过环境变量提升键值上界。 | 减少高并发下的延迟捕获 stall。 | [#51067](https://github.com/sgl-project/sglang/pull/51067), [#51057](https://github.com/sgl-project/sglang/pull/51057) |
| **DeepSeek-V4.1 on Hopper** | 目标验证时重叠 mHC 统计计算与 fuse 解码后注意力。 | 提升 MoE + 混合子层模型的解码吞吐。 | [#57566](https://github.com/sgl-project/sglang/pull/57566) |
| **带种子的 Top-K 采样** | 从 Gumbel/hash 采样中剔除被遮罩（不可能胜出）的 token；仅在可行词表子集上计算。 | 大词表（152K+）下更低的 CPU 开销。 | [#57672](https://github.com/sgl-project/sglang/pull/57672) |
| **SSE 流式 + Tokenizer** | 缓存解析后的工具 schema，优化 `serving_chat.py`、`sse_utils.py` 热路径。 | 高并发下每个 token 的 Python CPU 开销降低。 | [#57495](https://github.com/sgl-project/sglang/pull/57495) |
| **长视频 Qwen3-VL** | 当嵌入缓存无法容纳完整视频时，按帧组编码。 | 多模态长视频推理避免缓存未命中时的 OOM。 | [#57313](https://github.com/sgl-project/sglang/pull/57313) |
| **内存池（关键修复）** | 在 KV cache 规模测量**之前**预留 `req_to_token` 池内存，防止双重计数空闲内存。 | 高并发下防止 KV cache 分配不足和 OOM。 | [#56213](https://github.com/sgl-project/sglang/pull/56213) |
| **AMD gfx950（Hyperloom）** | 优化 NVFP4 验证索引评分器（LDS 使用、寄存器压力）。 | 提升 AMD 上投机验证的占用率和降低延迟。 | [#54877](https://github.com/sgl-project/sglang/pull/54877) |
| **Diffusion 内存停放** | `--performance-mode memory` 停放期间将永久层保持在设备上。 | 消除永久层每次使用的 host 传输。 | [#57558](https://github.com/sgl-project/sglang/pull/57558) |
| **HiCache + 权重更新** | 每次权重更新时同步迁移 HiCache L3 和 linker 存储键。 | 正确性修复：防止 `update_weights_*` 后读取过期缓存。 | [#53138](https://github.com/sgl-project/sglang/pull/53138) |
| **VLM DP 编码器预热** | 启动时预热每个 DP 副本和每个数据并行编码器 rank（不仅是 rank 0）。 | 修复 `--mm-enable-dp-encoder` 场景下多副本 VLM 部署的冷启动失败。 | [#57317](https://github.com/sgl-project/sglang/pull/57317) |

---

## 5. 稳定性与回归

| 严重程度 | Bug / 问题 | 影响 | 状态 | 链接 |
|----------|-------------|------|------|------|
| 🔴 **Critical** | **macOS Apple Silicon**：所有多模态（图片/视频）请求因 shape 错误 `[1104, 1176]` 对大小 1302528 无效而失败。共享内存接收方错误计算了页面对齐段中的 tensor。 | macOS 上图片/视频请求 100% 失败。 | Open | [#57588](https://github.com/sgl-project/sglang/issues/57588) |
| 🔴 **Critical** | **`cache_locs` 投机解码**：多个 bug 于 `speculative/cache_locs.py`——有符号 `int32` 偏移量溢出（CUDA IMA）当表元素 >2³¹ 时、topk>128 截断、strided view bug、空 batch 崩溃、Triton 3.3.0 编译错误。 | 大 KV 表下崩溃或静默数据损坏。 | Open | [#57599](https://github.com/sgl-project/sglang/issues/57599) |
| 🔴 **Critical** | **`req_to_token` 池双重计数**：内存分配器先测量可用内存，然后在 KV cache 规模测量**之前**从其中分配 `req_to_token`，实际缩小了 KV 池。 | 高并发下即使 GPU 内存充足也会 OOM。 | PR open | [#56213](https://github.com/sgl-project/sglang/pull/56213) |
| 🟠 **High** | **PD disaggregation + EAGLE + Mamba 混合**：静默输出损坏——每个 token 都错误，但请求返回 200 且草稿接受率高。 | 静默正确性失败；生产环境中难以察觉。 | Open | [#57460](https://github.com/sgl-project/sglang/issues/57460) |
| 🟠 **High** | **Cohere Command 4 非流式解析器**：静默丢弃后续 action 块。 | 解析器正确性回归。 | Open | [#57611](https://github.com/sgl-project/sglang/issues/57611) |
| 🟠 **High** | **ResponseParser 流式**：跨 SSE chunk 过早提交更短的相互重叠的分隔符，损坏 `body` 字段。 | 多 chunk 分隔符场景下流式字段损坏。 | Open | [#57614](https://github.com/sgl-project/sglang/issues/57614) |
| 🟠 **High** | **负数 `speculative_num_draft_tokens`**：tensor 分配阶段 Engine 启动崩溃。 | 负数 spec 值下启动失败。 | Open | [#57618](https://github.com/sgl-project/sglang/issues/57618) |
| 🟡 **Medium** | **CUDA graph 容量吸收态**：`max_running_requests`（4096）和 `cuda_graph_max_bs`（32）独立推导；跨 graph 容量边界进入吸收态慢速（31ms vs 2ms 每步）。 | 24GB GPU 上持续性能退化。 | Closed | [#33483](https://github.com/sgl-project/sglang/issues/33483) |
| 🟡 **Medium** | **Decode batch 超出 CUDA graph 容量**：在 TP<4 配置下，decode batch >48 以约 15 倍代价 eager 运行，请求消耗慢于到达。 | 负载下吞吐崩溃。 | Open | [#53431](https://github.com/sgl-project/sglang/issues/53431) |
| 🟡 **Medium** | **ROCm 上 Kimi-K2.5/K3**：图像预处理回退到 CPU（1080p 下 57ms，4K 下 181–299ms），原因是 `mm.resize_rgb` 缺少 ROCm 编译版本。 | AMD 上 VLM 严重延迟回归。 | Fixed | [#56165](https://github.com/sgl-project/sglang/pull/56165) |
| 🟡 **Medium** | **Gemma 4 FA4 图片 masks**：在全注意力层忽略 `sliding_layers_only`，安装错误的窗口 mask。 | 图片区域 mask 错误。 | Closed | [#51861](https://github.com/sgl-project/sglang/issues/51861) |
| 🟢 **Low** | **TokenizerManager pause/continue 竞态**：控制请求在首个生成请求之前发送时挂起（循环未启动）。 | 特定路由编排模式下的死锁。 | Fixed | [#57502](https://github.com/sgl-project/sglang/pull/57502) |

**CI 健康状态**：Flaky 测试追踪 issue **#42752**（395 条评论）持续占据主导；**#17050** 报告截至 2026-12-13 09:44 UTC，0 个破坏、9 个 flaky、941 个近期修复。AMD PR 测试失败追踪于 **#45847**。

---

## 6. 对应用开发者的影响

| 要点 | 详情 |
|------|------|
| **macOS 多模态已损坏** | 任何在 Apple Silicon 上使用图片/视频输入的 agentic 应用将立即失败。关注 [#57588](https://github.com/sgl-project/sglang/issues/57588) 的临时解决方案；在此问题修复前请勿在 macOS 上部署多模态工作负载。 |
| **大规模投机解码部署存在风险** | `cache_locs.py` 的 int32 溢出在表条目 >20 亿时触发 CUDA IMA。若您运行高并发投机解码（特别是使用 LoRA adapter 产生多个逻辑表时），您正处于风险中。持续关注 [#57599](https://github.com/sgl-project/sglang/issues/57599)。 |
| **PD disaggregation + Mamba 混合模型产生静默损坏** | 若您在 prefill-decode disaggregation 下对任何含 Mamba 的模型（如混合 GDN 架构）运行 EAGLE/MTP，输出将静默错误。请勿在生产环境中使用此组合，直至 [#57460](https://github.com/sgl-project/sglang/issues/57460) 解决。 |
| **内存池规模测量存在潜在 bug** | 若您在内存上限附近运行（使用大上下文窗口或高 `max_running_requests` 时很常见），[#56213](https://github.com/sgl-project/sglang/pull/56213) 的修复将提升您有效的 KV cache 容量。请在该 PR 合入后尽快更新。 |
| **DeepSeek-V4 SWA 重计算带来显著 TTFT 提升** | 使用 `--enable-swa-recompute` 后，长提示词的缓存命中延迟下降约 10 倍。若您使用前缀缓存服务 DeepSeek-V4，这是一个高价值的升级。 |
| **SSE 流式正在优化中** | 若您运行高吞吐的 OpenAI 兼容流式端点，[#57495](https://github.com/sgl-project/sglang/pull/57495) 中的热路径优化将降低大规模下的 CPU 开销——合入后请监控是否有回归。 |
| **Rust gRPC API 日趋成熟** | Proto 版本上报（[#56837](https://github.com/sgl-project/sglang/pull/56837)）和 KV cache 事件流（[#54472](https://github.com/sgl-project/sglang/pull/54472)）使 Rust server 更适用于生产路由和可观测性。 |
| **VLM 冷启动修复对多副本部署很重要** | 若您在使用 `--mm-enable-dp-encoder` 的条件下运行 VLM DP 副本，请确保部署包含 [#57317](https://github.com/sgl-project/sglang/pull/57317)，以避免非 rank-0 副本上的冷启动失败。 |

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

<think>The user wants me to translate a technical digest about llama.cpp GitHub activity from English to Simplified Chinese. Let me go through the content carefully and translate it while following the rules:

1. Output ONLY the translation, no preamble or explanation
2. Preserve Markdown structure exactly
3. Keep URLs, numbers, dates, issue/PR references verbatim
4. Keep project names, slugs, usernames, version tags, file paths, API/config identifiers in original form
5. Use natural technical Chinese register - not literal word-for-word

Let me translate section by section:

**1. Today's Highlights**

"Today's Highlights" → "今日要点"

"Vulkan backend stability remains the primary concern with two long-running issues (#25664, #25207) seeing renewed activity—both involving AMD Strix Halo hardware and kernel 7.x." → "Vulkan 后端稳定性仍是首要问题，两个长期存在的问题（#25664、#25207）出现新的进展——均涉及 AMD Strix Halo 硬件和 7.x 内核。"

"A significant PR landed today (#34575) delivers up to **6.25× speedup** for MXFP4 dequantization using AVX2 SIMD, and a major test infrastructure improvement (#34539) cuts server test time by 70% on Apple Silicon." → "今日有一个重要 PR (#34575) 合并入主干，使用 AVX2 SIMD 实现 MXFP4 反量化最高 **6.25 倍加速**；同时测试基础设施改进 (#34539) 将 Apple Silicon 上的服务器测试时间缩短了 70%。"

"Several correctness issues were closed as stale, including a hybrid model state corruption bug (#29002) and a CUDA gpt-oss-120b NaN regression (#30951)." → "多个正确性问题被标记为 stale 并关闭，包括混合模型状态损坏 bug (#29002) 和 CUDA gpt-oss-120b NaN 回归问题 (#30951)。"


---

**2. Releases & Breaking Changes**

过去 24 小时内没有发布版本。项目仍处于预发布构建阶段（版本字符串为 `1.1.1-dev (build 13185)` 等）。需要注意的是，`/v1/models` 接口即将变更，路由器模式下将返回分配的 `n_ctx` 而非 `n_ctx_train`。如果监控系统或客户端逻辑依赖此字段，需在下一版本发布前验证兼容性。

---

**3. New Model & Hardware Support**

| 功能 | PR/Issue | 状态 |
|---|---|---|
| **Apertus v1.5** 多模态（图像 + 音频）支持 | [#33438](https://github.com/ggml-org/llama.cpp/pull/33438) | 进行中——新增 8B 和 70B 变体 |
| **PTQ1_0** 三进制量化（组大小 128） | [#29672](https://github.com/ggml-org/llama.cpp/pull/29672) | 进行中——1.75 比特/权重，基数 3 编码 |
| **Qwen4-35B-A3B** (qwen4exp) | 多处问题 | 活跃的回归问题处理 |
| **Nemotron Labs Dory** 模型支持 | [#31780](https://github.com/ggml-org/llama.cpp/issues/31780) | 进行中——尚未支持 |
| **Intel Arc Pro B70** (BMG-G31, Xe2) SYCL | [#34272](https://github.com/ggml-org/llama.cpp/issues/34272) | 问题调查中 |
| **AMD RDNA3** 头大小 256 HIP flash attention | [#34186](https://github.com/ggml-org/llama.cpp/issues/34186) | Bug——GQA 8 时 NaN/错误值 |

**4. Performance & Optimization**

### Landed / Merged

- **MXFP4 AVX2 反量化** — PR [#34575](https://github.com/ggml-org/llama.cpp/pull/34575)：使用 SIMD 查表和运行时 CPU 检测，32768 blocks 下实现最高 **6.25 倍加速**。保留标量回退实现。

- **Softmax 融合** — PR [#26468](https://github.com/ggml-org/llama.cpp/pull/26468)：将 `soft_max` 扫描融合为更少的遍次，减少注意力分数 softmax、MoE 专家路由和采样器 logits 的内存访问。

- **CPU 分块 flash attention 支持量化 K/V** — PR [#33664](https://github.com/ggml-org/llama.cpp/pull/33664)：消除预填充阶段对量化或混合类型 K/V 的标量回退（此前仅支持 F16/F32）。

- **Server 测试复用** — PR [#34539](https://github.com/ggml-org/llama.cpp/pull/34539)：跨 pytest 运行复用 server 实例，测试耗时降低 **69%**（例如 test_rerank 从 33.6s 降至 10.2s）。

- **内存映射优化** — PR [#34541](https://github.com/ggml-org/llama.cpp/pull/34541)：对 mmap 加载的模型文件中的内部未使用区域执行 unmap，降低 RSS 和虚拟地址空间占用。

### 正在进行

- **CUDA Q4_0/Q8_0 K/V 分块 kernel** — PR [#31234](https://github.com/ggml-org/llama.cpp/pull/31234)：分块 kernel 现在直接读取量化 K/V 并即时反量化。

- **SYCL Lightning Indexer** — PR [#31313](https://github.com/ggml-org/llama.cpp/pull/31313)：Intel Arc 上的 XMX 和向量化优化，针对 `max(q·k, 0) × w` 操作。

- **MUL_MAT 的 BF16 写路径** — PR [#33024](https://github.com/ggml-org/llama.cpp/pull/33024)：BF16 激活流水线的下一步（完成读写闭环）。

- **MoE cache split_groups（Vulkan）** — PR [#33327](https://github.com/ggml-org/llama.cpp/pull/33327)：Vulkan 后端的替代方案（对应 #31139）。

---

## 5. 稳定性与回归

### 高严重性（活跃的崩溃/阻塞问题）

| 问题 | 后端 | 硬件 | 状态 |
|---|---|---|---|
| **`ggml_backend_meta_get_split_state` 栈溢出** with `--split-mode tensor` | Meta | CUDA (Qwen4exp) | [#34355](https://github.com/ggml-org/llama.cpp/issues/34355) — 进行中 |
| **Flash attention 中 `cudaStreamSynchronize` 非法内存访问** | CUDA | Qwen3.6-35B MoE | [#26609](https://github.com/ggml-org/llama.cpp/issues/26609) — 已关闭（stale） |
| **SYCL Arc B580 所有 MoE 模型崩溃**，自 b13039 起 | SYCL | Intel Arc B580 | [#34214](https://github.com/ggml-org/llama.cpp/issues/34214) — 进行中 |
| **`--cpu-moe` 崩溃** on 32 GB RAM / 64 GB VRAM iGPU system | Vulkan | AMD 890M (Linux) | [#34470](https://github.com/ggml-org/llama.cpp/issues/34470) — 进行中 |

### 中等严重性（正确性/性能）

| 问题 | 后端 | 影响 | 状态 |
|---|---|---|---|
| **Linux 7.x 内核上的 Vulkan `DeviceLostError`** | Vulkan | AMD Strix Halo | [#25664](https://github.com/ggml-org/llama.cpp/issues/25664) — 已关闭（stale） |
| **Vulkan Flash Attention 大幅性能下降** | Vulkan | AMD Strix Halo | [#25207](https://github.com/ggml-org/llama.cpp/issues/25207) — 已关闭（stale） |
| **SYCL oneDNN BF16 非确定性** | SYCL | Intel Arc Pro B60/B70 | [#33941](https://github.com/ggml-org/llama.cpp/issues/33941) — 进行中 |
| **GQA 8 头大小 256 时 HIP flash attention NaN** | HIP | AMD RDNA3 | [#34186](https://github.com/ggml-org/llama.cpp/issues/34186) — 进行中 |
| **Vulkan 推测解码中 `GGML_ASSERT` 失败** | Vulkan | Tensor split | [#29418](https://github.com/ggml-org/llama.cpp/issues/29418) — 进行中 |
| **AMD GPU VRAM 驱逐导致性能下降** | Vulkan | Intel dGPU (Windows) | [#25646](https://github.com/ggml-org/llama.cpp/issues/25646) — 进行中 |

### 已合并修复
- **CUDA Q8_1 修正求和** — PR [#31247](https://github.com/ggml-org/llama.cpp/pull/31247)：使用与整数点积一致的量化输入值。
- **Jinja INT64_MIN 溢出** — PR [#34468](https://github.com/ggml-org/llama.cpp/pull/34468)：显式处理 `-INT64_MIN` 避免有符号溢出。
- **Grammar 局部 UTF-8 匹配** — PR [#34573](https://github.com/ggml-org/llama.cpp/pull/34573)：修复对否定字符类中有效局部匹配的误拒。
- **DeepSeek PEG 解析器** — PR [#34400](https://github.com/ggml-org/llama.cpp/pull/34400)：修复 `--reasoning-format none` 时的失败。

---

## 6. 对应用开发者的建议

**在 Vulkan/AMD 上部署需谨慎。** 在 AMD GPU（特别是 Strix Halo 或 RDNA3）配合 Linux 内核 7.x 运行时，有两个未解决的长期稳定性问题需要注意。Vulkan Flash Attention 的性能回

归相当显著（超过 20%），目前可用 `-fa off` 作为临时方案。

**Qwen4-35B-A3B 尚未达到生产就绪状态。** 多个问题正在跨后端追踪正确性和确定性问题，若对可复现性有严格要求，建议暂缓使用此模型或确保能够在相同构建和后端环境下比对输出。

**SYCL 用户在 Intel Arc B580 上应避开 MoE 模型**，直到 #34214 得到解决，该崩溃是确定性的。Intel Arc Pro B60/B70 用户若需要位级一致的输出，也应留意 oneDNN BF16 GEMM 的非

确定性行为（#33941）。

**AVX2 MXFP4 优化预示着量化性能的重大提升。** 在配备 AVX2 的 CPU（Skylake 及更新代 Xeon，或 AMD Zen 2+）上运行工作负载时，#34575 中 5-6 倍的反量化加速一旦合并，将显著改善 MXFP4 模型的延迟表现。

**留意 `/v1/models` API 的变更**——即将发布的服务器版本将把上下文长度字段从 `n_ctx_train` 切换为分配的 `n_ctx`，如果系统依赖此字段进行容量规划或路由决策，需要相应调整逻辑。
</think>


# llama.cpp Digest — 2026-12-13

## 1. 今日要点

Vulkan 后端稳定性仍是首要问题，两个长期存在的问题（#25664、#25207）出现新的进展——均涉及 AMD Strix Halo 硬件和 7.x 内核。今日有一个重要 PR (#34575) 合并入主干，使用 AVX2 SIMD 实现 MXFP4 反量化最高 **6.25 倍加速**；同时测试基础设施改进 (#34539) 将 Apple Silicon 上的服务器测试时间缩短了 70%。多个正确性问题被标记为 stale 并关闭，包括混合模型状态损坏 bug (#29002) 和 CUDA gpt-oss-120b NaN 回归问题 (#30951)。

---

## 2. Releases 与重大变更

**过去 24 小时内无 Release。** 项目仍处于预发布构建阶段（版本字符串如 `1.1.1-dev (build 13185)`）。

- **API 注意：** PR #34276 将 `/v1/models` 改为报告服务器实例在路由模式下 *已分配的* `n_ctx` 而非 `n_ctx_train`。如果你的监控或客户端逻辑解析此字段，请验证与即将到来的变更的兼容性。

---

## 3. 新模型与硬件支持

| 功能 | PR/Issue | 状态 |
|---|---|---|
| **Apertus v1.5** 多模态（图像 + 音频） | [#33438](https://github.com/ggml-org/llama.cpp/pull/33438) | Open — 新增 8B 和 70B 变体 |
| **PTQ1_0** 三进制量化（组大小 128） | [#29672](https://github.com/ggml-org/llama.cpp/pull/29672) | Open — 1.75 比特/权重，基数 3 编码 |
| **Qwen4-35B-A3B** (qwen4exp) | 多个 issue | 活跃回归处理中 |
| **Nemotron Labs Dory** 模型支持 | [#31780](https://github.com/ggml-org/llama.cpp/issues/31780) | Open — 暂不支持 |
| **Intel Arc Pro B70** (BMG-G31, Xe2) SYCL | [#34272](https://github.com/ggml-org/llama.cpp/issues/34272) | Bug 调查中 |
| **AMD RDNA3** 头大小 256 HIP flash attention | [#34186](https://github.com/ggml-org/llama.cpp/issues/34186) | Bug — GQA 8 时 NaN/错误值 |

---

## 4. 性能与优化

### 已合并

- **MXFP4 AVX2 反量化** — PR [#34575](https://github.com/ggml-org/llama.cpp/pull/34575)：使用 SIMD 查表配合运行时 CPU 检测，32768 blocks 下最高 **6.25 倍加速**。保留标量回退。
- **Softmax 融合** — PR [#26468](https://github.com/ggml-org/llama.cpp/pull/26468)：将 `soft_max` 扫描融合为更少遍次，减少注意力分数 softmax、MoE 专家路由和采样器 logits 的内存流量。
- **CPU 分块 flash attention 配合量化 KV** — PR [#33664](https://github.com/ggml-org/llama.cpp/pull/33664)：消除预填充阶段对量化或混合类型 KV 的标量回退（此前仅支持 F16/F32）。
- **Server 测试复用** — PR [#34539](https://github.com/ggml-org/llama.cpp/pull/34539)：跨 pytest 运行复用 server 实例——测试耗时降低 **69%**（例如 test_rerank：33.6s → 10.2s）。
- **内存映射区域释放优化** — PR [#34541](https://github.com/ggml-org/llama.cpp/pull/34541)：释放 mmap 模型文件中内部未使用区域的映射，减少 RSS 和虚拟地址空间占用。

### 进行中

- **CUDA Q4_0/Q8_0 KV 分块 kernel** — PR [#31234](https://github.com/ggml-org/llama.cpp/pull/31234)：分块 kernel 现在直接读取量化 KV 并即时反量化。
- **SYCL Lightning Indexer** — PR [#31313](https://github.com/ggml-org/llama.cpp/pull/31313)：Intel Arc 上 `max(q·k, 0) × w` 的 XMX 和向量化优化。
- **MUL_MAT 的 BF16 写路径** — PR [#33024](https://github.com/ggml-org/llama.cpp/pull/33024)：BF16 激活流水线的下一步（完成读写闭环）。
- **MoE cache split_groups（Vulkan）** — PR [#33327](https://github.com/ggml-org/llama.cpp/pull/33327)：Vulkan 后端替代方案（对应 #31139）。

---

## 5. 稳定性与回归

### 高严重性（活跃崩溃/阻塞）

| Issue | Backend | Hardware | Status |
|---|---|---|---|
| **`ggml_backend_meta_get_split_state` 栈溢出**，配合 `--split-mode tensor` | Meta | CUDA (Qwen4exp) | [#34355](https://github.com/ggml-org/llama.cpp/issues/34355) — Open |
| Flash attention 中 **`cudaStreamSynchronize` 非法内存访问** | CUDA | Qwen3.6-35B MoE | [#26609](https://github.com/ggml-org/llama.cpp/issues/26609) — Closed (stale) |
| **SYCL Arc B580** 所有 MoE 模型崩溃，自 b13039 起 | SYCL | Intel Arc B580 | [#34214](https://github.com/ggml-org/llama.cpp/issues/34214) — Open |
| **`--cpu-moe` 崩溃**，32 GB 内存 + 64 GB 显存 iGPU 系统 | Vulkan | AMD 890M (Linux) | [#34470](https://github.com/ggml-org/llama.cpp/issues/34470) — Open |

### 中等严重性（正确性 / 性能）

| Issue | Backend | Impact | Status |
|---|---|---|---|
| **Vulkan `DeviceLostError`**，Linux 7.x 内核 | Vulkan | AMD Strix Halo | [#25664](https://github.com/ggml-org/llama.cpp/issues/25664) — Closed (stale) |
| **Vulkan Flash Attention 大幅性能下降** | Vulkan | AMD Strix Halo | [#25207](https://github.com/ggml-org/llama.cpp/issues/25207) — Closed (stale) |
| **SYCL oneDNN BF16 非确定性** | SYCL | Intel Arc Pro B60/B70 | [#33941](https://github.com/ggml-org/llama.cpp/issues/33941) — Open |
| **HIP flash attention NaN**，头大小 256，GQA 8 | HIP | AMD RDNA3 | [#34186](https://github.com/ggml-org/llama.cpp/issues/34186) — Open |
| Vulkan 推测解码中 **`GGML_ASSERT` 失败** | Vulkan | Tensor split | [#29418](https://github.com/ggml-org/llama.cpp/issues/29418) — Open |
| **AMD GPU VRAM 驱逐** 导致性能下降 | Vulkan | Intel dGPU (Windows) | [#25646](https://github.com/ggml-org/llama.cpp/issues/25646) — Open |

### 已合并修复
- **CUDA Q8_1 修正求和** — PR [#31247](https://github.com/ggml-org/llama.cpp/pull/31247)：使用与整数点积一致的量化输入值。
- **Jinja INT64_MIN 溢出** — PR [#34468](https://github.com/ggml-org/llama.cpp/pull/34468)：显式处理 `-INT64_MIN` 避免有符号整数溢出。
- **Grammar 局部 UTF-8 匹配** — PR [#34573](https://github.com/ggml-org/llama.cpp/pull/34573)：修复对否定字符类中有效局部匹配的误拒。
- **DeepSeek PEG 解析器** — PR [#34400](https://github.com/ggml-org/llama.cpp/pull/34400)：修复 `--reasoning-format none` 时的失败。

---

## 6. 对应用开发者的建议

**在 Vulkan/AMD 上部署需谨慎。** 在 AMD GPU（特别是 Strix Halo 或 RDNA3）配合 Linux 7.x 内核运行时，有两个长期稳定性问题仍待解决。Vulkan Flash Attention 的性能回归相当显著（超过 20%）。目前可用 `-fa off` 作为临时方案。

**Qwen4-35B-A3B 尚未达到生产就绪状态。** 多个 issue 正在跨后端追踪正确性和确定性问题。若对可复现性有严格要求，建议暂缓使用此模型，或确保能够在相同构建版本和后端环境下比对输出。

**SYCL 用户在 Intel Arc B580 上应避免使用 MoE 模型**，直到 #34214 解决。该崩溃以确定性的方式发生。Intel Arc Pro B60/B70 用户若要求逐位一致的输出，也应留意 oneDNN BF16 GEMM 的非确定性（#33941）。

**AVX2 MXFP4 优化是未来量化性能的重要信号。** 如果你在配备 AVX2 的 CPU（如 Skylake 及更新代 Xeon，或 AMD Zen 2+）上运行工作负载，#34575 中 5-6 倍的反量化加速一旦合并进入主干，将为 MXFP4 模型带来显著的延迟改善。

**关注 `/v1/models` API 变更**——下一个 server release 将把上下文长度字段从 `n_ctx_train` 切换为已分配的 `n_ctx`。如果你的监控系统依赖此字段进行容量规划或负载路由，请提前更新相关逻辑以确保兼容性。

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to:

1. Output ONLY the translation - no preamble, no explanation, no markdown fences
2. Preserve the Markdown structure exactly
3. Keep URLs, numbers, dates, issue references verbatim
4. Keep project names, repository slugs, usernames, version tags, file paths, API/config identifiers in original form
5. Use natural technical Chinese - not literal word-for-word

Let me translate section by section:

Title: "Ollama Digest — 2026-12-13" → "Ollama 每日简报 — 2026-12-13"

Section 1: Today's Highlights
- "The Ollama project is experiencing a surge of parser-level bug fixes discovered through systematic fuzzing (branded "InferHunt")" → "Ollama 项目正经历一波由系统性模糊测试发现的解析器级别 bug 修复潮（品牌化称为 "InferHunt"）"
- "with contributor xixi-box landing a wave of PRs" → "贡献者 xixi-box 提交了一大批 PR"
- "fixing precision loss, panics, and silent data corruption" → "修复精度丢失、程序崩溃和静默数据损坏问题"
- "across DeepSeek, Qwen3-VL, OLMo3, FunctionGemma, Cohere, and Glimmer parsers" → "涉及 DeepSeek、Qwen3-VL、OLMo3、FunctionGemma、Cohere 和 Glimmer 等解析器"
- "A new Linux desktop application PR (#20442) proposes GTK/WebKitGTK packaging of the existing React UI" → "新的 Linux 桌面应用 PR (#20442) 提议使用 GTK/WebKitGTK 打包现有的 React UI"


- "while upstream work on multi-modal image ordering (#20465) and Apple Silicon optimization (#20342) continues" → "同时多模态图像排序 (#20465) 和 Apple Silicon 优化 (#20342) 的上游工作仍在推进中"

Section 2: Releases & Breaking Changes
- "No releases" → "无发布"
- "No new versions tagged in the last 24 hours." → "过去 24 小时内无新版本标签。"
- "Migration note" → "迁移说明"
- "No config or API changes documented today." → "今日无配置或 API 变更记录。"
- "The parser fixes landing as PRs are additive correctness corrections" → "作为 PR 提交的解析器修复是累加的正确性修正"
- "with no behavioral breaking changes expected." → "预计不会产生行为上的破坏性变更。"

Section 3: New Model & Hardware Support
- "New Model & Hardware Support" → "新模型与硬件支持"
- "Gemma 4 + Nemotron Bolt" → "Gemma 4 + Nemotron Bolt"
- "New renderer selection for Gemma 4 with Nemotron Bolt models" → "Gemma 4 配合 Nemotron Bolt 模型的新渲染器选择"
- "per-layer 8-bit promotion on quantized imports" → "量化导入时的逐层 8 位提升"
- "shared projection kept at source precision" → "共享投影保持源精度"
- "unused shared KV weights skipped" → "跳过未使用的共享 KV 权重"
- "Qwen4-35B-A3B" → "Qwen4-35B-A3B"
- "Official library model noted; still affected by thinking/content split bug" → "官方库模型已记录；仍受思维/内容分割 bug 影响"
- "at `</think>

` markers mid-reasoning" → "在推理中途的 `</think>` 标记处"
- "mlxrunner (Apple Silicon)" → "mlxrunner（Apple Silicon）"
- "QSA fused Metal kernels merged" → "QSA 融合 Metal 内核已合并"
- "one launch for Q/K/V + indexer projections" → "一次启动完成 Q/K/V + 索引器投影"
- "norms, rotation, layout" → "归一化、旋转、布局"
- "one for attention output gating" → "一次用于注意力输出门控"
- "block selection reads raw per-head indexer scores without reducing/masking/sorting on graph" → "块选择读取原始的每头索引器分数，无需在图上做归约/掩码/排序"
- "DeepSeek V4.1" → "DeepSeek V4.1"
- "Tool-call parser fix for large integer arguments" → "大整型参数的函数调用解析器修复"
- "integer precision preserved via explicit type handling in JSON unmarshal" → "通过 JSON 反序列化时的显式类型处理保留整数精度"
- "Linux desktop app" → "Linux 桌面应用"
- "Proposal to port the React UI to GTK/WebKitGTK" → "提议将 React UI 移植到 GTK/WebKitGTK"
- "system tray support" → "系统托盘支持"
- "not yet merged" → "尚未合并"

Section 4: Performance & Optimization
- "MLX DFlash2 (Apple Silicon)" → "MLX DFlash2（Apple Silicon）"
- "Regression alert" → "回归警告"
- "At temperature 0.2, qwen4:35b-a3b-dflash2-nvfp4 decodes no faster" → "在 temperature=0.2 时，qwen4:35b-a3b-dflash2-nvfp4 解码速度没有提升"
- "or slightly slower than plain qwen4" → "甚至略慢于普通 qwen4"
- "clearly faster at temp=0 and default sampling" → "在 temp=0 和默认采样下明显更快"
- "Root cause unclear" → "根本原因尚不明确"
- "draft trimming at low non-zero temperature insufficient" → "低非零温度下的草稿裁剪不足"
- "Metal kernels (Qwen4/3.8)" → "Metal 内核（Qwen4/3.8）"
- "Optimization landed" → "优化已落地"
- "QSA fused kernels" → "QSA 融合内核"
- "Multi-modal image ordering" → "多模态图像排序"
- "Bug fix in progress" → "Bug 修复进行中"
- "llama-server path sends image parts after text" → "llama-server 路径在文本后发送图像部分"
- "rest of Ollama puts `[img-N]` markers before text" → "Ollama 其

他部分在文本前放置 `[img-N]` 标记"
- "vision models expect this order" → "视觉模型期望此顺序"
- "Proposed fix aligns llama-server behavior" → "提议的修复对齐 llama-server 行为"
- "iGPU memory cap" → "集成 GPU 内存上限"
- "Fix in progress" → "修复进行中"
- "availableMemoryForGPU/availableMemoryForLoad incorrectly cap" → "availableMemoryForGPU/availableMemoryForLoad 错误地限制了"
- "integrated GPU free memory at free system RAM" → "集成 GPU 空闲内存以空闲系统 RAM 为上限"
- "for APUs with firmware carve-outs" → "对于具有固件保留区的 APU"
- "Corrects allocation headroom on AMD APUs" → "修正 AMD APU 上的分配余量"

Section 5

稳定性与回归

按严重程度排序。流式处理器在高/中严重性级别存在关键问题：客户端断开连接时流式处理器会泄漏 goroutine 和运行器信号量槽，原因是 GenerateHandler、PushHandler、ChatHandler 和 handleNativeChat 使用无缓冲通道和裸阻塞发送，断开连接的客户端从不消费，导致负载下资源耗尽。OLMo3 解析器在有效工具调用的带引号字典键（包含冒号）时会 panic。FunctionGemma 解析器在包含换行符前的 `}` 的多行字符串参数上也会 panic。

Ollama 拒绝自己模型生成的工具调用，返回 HTTP 500 错误，错误信息为"error parsing tool call"，使用的是 `gpt-oss:20b` 模型。OLMo3 在工具调用的字符串参数中静默损坏多字节 UTF-8。FunctionGemma 解析器在散文和多个调用共享单个块时会损坏下一个工具名称。DeepSeek V4.1 在大于 2^53 的整型工具参数中丢失精度。Qwen3-VL 思考解析器在 `think=false` 时在 `thinking` 字段返回答案。Template `collate()` 在连续助手消息中丢弃工具调用，只保留第一条消息的工具调用。Cohere 解析器在空助手预填充后将答案误分类为思考。DeepSeek3 解析器在工具结果后将最终答案误分类为思考。Glimmer 在隐式助手消息边界处静默丢弃命名空间工具调用。Nemotron 工具调用在不完整的工具调用块后失败，导致 XML 解析失败并返回 HTTP 500 错误。

Qwen4 思考/内容分割在推理中途的第一个 `</think>` 处出现问题，多文件 GGUF 导入不受支持。Windows 自动更新在已终止的控制台中留下安装程序，导致 `taskkill.exe` 错误对话框。AMD APU 上的组合内存预算无法强制执行。

对于应用开发者来说，需要验证工具调用可靠性——如果依赖这些模型的函数调用或代理循环，由于涉及多个模型系列的解析器 bug 正在积极修复，应该在拉取新版本时监控回归情况，并明确测试工具调用路径。流式客户端应处理 goroutine 泄漏，因为对 `/api/generate`、`/api/chat` 或 `/api/push` 的断开连接可能导致 goroutine 和运行器槽泄漏，在修复落地前应确保客户端实现正确的连接清理。

MLX 用户应避免在 DFlash2 中使用低非零温度，对于 Apple Silicon M3/M4 上的 qwen4:35b-a3b-dflash2-nvfp4，建议使用 `temperature=0` 或模型的默认采样而非低非零温度，因为草稿裁剪效果不佳。多模态图像和文本提示在视觉模型上的修复即将到来，如果观察到视觉性能下降，可能是由 llama-server 图像排序修复引起的。Linux 桌面集成即将推出，#20442 的 Linux 桌面应用提案暗示正在开发基于本机 GTK 托盘的 Ollama 体验，值得关注。检查 `/api/status` 以获取有效设置。

PR #20374 将通过 API 直接暴露有效的 `OLLAMA_NUM_PARALLEL`、`OLLAMA_CONTEXT_LENGTH` 等参数，消除了解析启动日志的需要，特别是在日志访问困难的 Windows 上非常有用。
</think>

# Ollama 每日简报 — 2026-12-13

## 1. 今日要闻

Ollama 项目正经历一波由系统性模糊测试发现的解析器级别 bug 修复潮（品牌化称为 "InferHunt"），贡献者 **xixi-box** 提交了一大批 PR，修复 DeepSeek、Qwen3-VL、OLMo3、FunctionGemma、Cohere 和 Glimmer 解析器中的精度丢失、程序崩溃和静默数据损坏问题。新的 Linux 桌面应用 PR (#20442) 提议使用 GTK/WebKitGTK 打包现有的 React UI，而多模态图像排序 (#20465) 和 Apple Silicon 优化 (#20342) 的上游工作仍在推进中。

---

## 2. 版本发布与破坏性变更

| 项目 | 详情 |
|------|---------|
| **无发布** | 过去 24 小时内无新版本标签。 |

> **迁移注意事项：** 今日无配置或 API 变更记录。PR 中落地的解析器修复属于累加的正确性修正，预计不会产生行为上的破坏性变更。

---

## 3. 新模型与硬件支持

| 类别 | 详情 | PR/Issue |
|----------|---------|----------|
| **Gemma 4 + Nemotron Bolt** | Gemma 4 配合 Nemotron Bolt 模型的新渲染器选项；量化导入时逐层执行 8 位提升，共享投影保持源精度，未使用的共享 KV 权重跳过 | [#20464](https://github.com/ollama/ollama/pull/20464) |
| **Qwen4-35B-A3B** | 官方库模型已收录；仍受思维/内容分割 bug 影响（见 §5），在推理中途的 `</think>` 标记处出现内容错误归类 | [#20440](https://github.com/ollama/ollama/issues/20440) |
| **mlxrunner（Apple Silicon）** | Qwen4 和 3.8 的 QSA 融合 Metal 内核已合并——源自 flash-next 稀疏注意力优化 | [#20342](https://github.com/ollama/ollama/pull/20342) |
| **DeepSeek V4.1** | 大整型参数（`> 2^53`）的工具调用解析器修复；通过 JSON 反序列化时的显式类型处理保留整数精度 | [#20460](https://github.com/ollama/ollama/pull/20460) |
| **Linux 桌面应用** | 提议将 React UI 移植到 GTK/WebKitGTK 并支持系统托盘——尚未合并 | [#20442](https://github.com/ollama/ollama/pull/20442) |

---

## 4. 性能与优化

| 领域 | 变更 | 详情 | PR/Issue |
|------|--------|---------|----------|
| **MLX DFlash2（Apple Silicon）** | **回归警告** | 在 temperature=0.2 时，qwen4:35b-a3b-dflash2-nvfp4 解码速度不比普通 qwen4 快（或略慢）。在 temp=0 和默认采样下明显更快。根本原因不明——低非零温度下的草稿裁剪效果不足 | [#20425](https://github.com/ollama/ollama/issues/20425) |
| **Metal 内核（Qwen4/3.8）** | 优化已落地 | QSA 融合内核：一次 launch 完成 Q/K/V + 索引器投影（归一化、旋转、布局），一次用于注意力输出门控；块选择读取原始的每头索引器分数，无需在图上做归约/掩码/排序 | [#20342](https://github.com/ollama/ollama/pull/20342) |
| **多模态图像排序** | Bug 修复进行中 | llama-server 路径在文本后发送图像部分；Ollama 其他部分在文本前放置 `[img-N]` 标记（视觉模型期望此顺序）。提议的修复对齐 llama-server 行为 | [#20465](https://github.com/ollama/ollama/pull/20465) |
| **集成 GPU 内存上限** | 修复进行中 | `availableMemoryForGPU`/`availableMemoryForLoad` 对具有固件保留区的 AMD APU，错误地将集成 GPU 空闲内存上限设为空闲系统 RAM。修正 AMD APU 上的分配余量 | [#19670](https://github.com/ollama/ollama/pull/19670) |

---

## 5. 稳定性与回归

按严重程度排序：

### 🔴 严重 / 高

| # | 问题 | 严重程度 | 修复 PR |
|---|-------|----------|--------|
| **#17131** | **流式处理器在客户端断开连接时泄漏 goroutine 和 runner 信号量槽**。`GenerateHandler`、`PushHandler`、`ChatHandler`、`handleNativeChat` 使用无缓冲通道配合裸阻塞发送——断开的客户端从不消费，导致负载下资源耗尽 | **高** | 暂无 |
| **#20449** | **OLMo3 解析器在带冒号引号字典键的有效工具调用输入上 panic**（如 `headers={":path":"/"}`）。`strings.Index(part, ":")` 与键值分隔符冲突 | [#20453](https://github.com/ollama/ollama/pull/20453) |
| **#20447** | **FunctionGemma 解析器在包含换行符前 `}` 的多行字符串参数上 panic**。调用正则缺少 `(?s)` 标志，导致字符串内的转义 `}` 提前终止参数 | [#20450](https://github.com/ollama/ollama/pull/20450) |

### 🟠 中等

| # | 问题 | 严重程度 | 修复 PR |
|---|-------|----------|--------|
| **#17638** | **Ollama 拒绝自己模型生成的工具调用** —— HTTP 500 "error parsing tool call"，使用 `gpt-oss:20b` | 中等 | 暂无 |
| **#20444** | **OLMo3 静默损坏工具调用字符串参数中的多字节 UTF-8**（如 `café` → `caf\xc3`）。每个多字节字符的最后一个字节被丢弃，无错误报告 | [#20446](https://github.com/ollama/ollama/pull/20446) |
| **#20454** | **FunctionGemma 解析器在散文和多个调用共享单个 chunk 时损坏下一个工具名** | [#20458](https://github.com/ollama/ollama/pull/20458) |
| **#20452** | **DeepSeek V4.1 丢失大于 2^53 的整型工具参数精度**——`json.Unmarshal` 路由经过 `float64` | [#20460](https://github.com/ollama/ollama/pull/20460) |
| **#20445** | **Qwen3-VL 思维解析器在 `think=false` 时在 `thinking` 字段返回答案** | [#20461](https://github.com/ollama/ollama/pull/20461) |
| **#20462** | **模板 `collate()` 丢弃连续助手消息中的 `ToolCalls`** —— 仅保留第一条消息的工具调用 | [#20463](https://github.com/ollama/ollama/pull/20463) |
| **#20456** | **Cohere 解析器在空助手预填充后将答案误分类为思维** | [#20459](https://github.com/ollama/ollama/pull/20459) |
| **#20448** | **DeepSeek3 解析器在工具结果后将最终答案误分类为思维** | 暂无 |
| **#20451** | **Glimmer 在隐式助手消息边界静默丢弃命名空间工具调用** | [#20457](https://github.com/ollama/ollama/pull/20457) |
| **#20455** | **Nemotron 工具调用在不完整推理块之后完整调用时失败** —— XML 解析失败并返回 HTTP 500 | [#20455](https://github.com/ollama/ollama/pull/20455) |

### 🟡 低

| # | 问题 | 严重程度 | 修复 PR |
|---|-------|----------|--------|
| **#20440** | **Qwen4 思维/内容分割** —— 推理中途的第一个 `</think>` 标记处出现内容错误归类 | 暂无 |
| **#5245** | 不支持多文件 GGUF 导入（长期未解决，115 条评论，169 👍） | 暂无 |
| **#19840** | **Windows 自动更新** 在已终止的控制台中留下安装程序 → `taskkill.exe` 错误弹窗 | 暂无 |
| **#20435** | AMD APU 共享系统内存上无可强制的组合内存预算 | 暂无 |

---

## 6. 对应用开发者的启示

| 要点 | 详情 |
|----------|--------|
| **如使用函数调用模型，需验证工具调用的可靠性** | 涉及 DeepSeek V4.1、Qwen3-VL、OLMo3、FunctionGemma、Cohere、Glimmer 和 Nemotron 等模型系列的大量解析器 bug 正在积极修复中。如果你依赖这些模型的结构化输出或 Agent 循环，在拉取新构建版本时需监控回归情况，并对工具调用路径进行显式测试。 |
| **流式客户端应处理 goroutine 泄漏** | Issue #17131 表明，丢弃到 `/api/generate`、`/api/chat` 或 `/api/push` 的连接会泄漏 goroutine 并耗尽 runner 槽位。在修复落地之前，请确保你的客户端实现了正确的连接清理机制，并考虑对不受信任的客户端使用带退避的重试逻辑，而非长连接流式传输。 |
| **MLX 用户：避免在 DFlash2 中使用低非零温度** | 在 Apple Silicon M3/M4 上运行 qwen4:35b-a3b-dflash2-nvfp4 时，请使用 `temperature=0` 或模型的默认采样，而非低非零温度（如 0.2），因为草稿裁剪在该场景下效果不佳。 |
| **图像+文本提示的多模态模型** | 修复即将落地（#20465），以对齐 llama-server 图像排序与 Ollama 整体行为。如果你观察到视觉性能下降，这可能是原因所在。 |
| **Linux 桌面集成即将到来** | Linux 桌面应用提案（#20442）表明正在讨论基于 GTK 托盘的原生 Ollama 体验——如果你在 Linux 工作站上部署 Ollama，值得关注。 |
| **通过 `/api/status` 检查实际生效的配置** | PR #20374 将通过 API 直接暴露有效（actual）的 `OLLAMA_NUM_PARALLEL`、`OLLAMA_CONTEXT_LENGTH` 等参数，无需再解析启动日志——在日志访问不便的 Windows 上尤其有用。 |

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

<think>The user wants me to translate the English technical report about LiteLLM into Simplified Chinese. Let me carefully translate this while following the rules:

1. Output ONLY the translation. No preamble, no explanation, no markdown fences.
2. Preserve the Markdown structure exactly
3. Keep URLs, version tags, issue numbers, file paths, etc. verbatim
4. Use natural technical Chinese register

Let me translate section by section:

---

# LiteLLM Digest — 2026-12-13

# LiteLLM 每日简报 — 2026-12-13

## 1. Today's Highlights

## 一、今日要闻

Two P1 security/operational bugs landed simultaneously: the `proxy` extra's pinned `orjson` dependency is affected by **five CVEs (3.10.6–3.13.0)** disclosed by Trail of Bits on Dec 10, and `litellm.Router()` throws a `ModuleNotFoundError` for `redis` on SDK-only installs because `router_pod_sessions.py` imports `redis.exceptions` at module load time. Both require immediate attention from operators on main. On the features front, the **change-request engine** (PRs #57846, #57845, #57872, #58352) is maturing rapidly, adding proposal versioning, approval flows, and signed webhooks for agent edits — suggesting a controlled rollout is imminent.

两个 P1 级安全与运维漏洞同时出现：proxy 额外依赖中固定的 `orjson` 版本受到 Trail of Bits 于 12 月 10 日披露的**五个 CVE（CVE-3.10.6 至 CVE-3.13.0）**影响；同时，`litellm.Router()` 在仅安装 SDK 的环境下会因 `router_pod_sessions.py` 在模块加载时导入 `redis.exceptions` 而抛出 `ModuleNotFoundError`。两个问题均需 main 分支上的运维人员立即处理。

Now I'm looking at the new change-request engine features across several PRs that are introducing proposal versioning, approval workflows, and signed webhooks for agent modifications. The dashboard is adding fleet mode management capabilities to help manage deployments more effectively.

There are five MCP-related issues being tracked, including OAuth authentication problems with padding errors, auto-execution failures after the first interaction round, and stateful session issues tied to token refresh. Additionally, there are feature requests for internationalization support in the web interface and per-team managed settings for the Claude Code Gateway.

The release history shows v1.113.4 as the latest stable version, with v1.108.31 available as a long-term support option, while v1.115.0-dev.2 represents the current development build. I'm noting that orjson updates to a patched version are needed. No new model or hardware support has been added recently—all recent work has been on the proxy, SDK, and UI layers. Looking at performance improvements, the SDK Router's synchronous `completion()` method now respects `total_timeout` constraints without allowing retries that would exceed the timeout window.

Additionally, multi-region request log metadata is now replicated across Redis Streams, ensuring shared keys and team allocations are correctly tracked for spend and budget calculations. There are a couple of critical issues requiring immediate attention: the proxy's orjson dependency has five CVEs affecting versions 3.10.6 through 3.13.0, with the uv.lock currently resolving to the vulnerable 3.13.0 release, and there's a `ModuleNotFoundError` when initializing `litellm.Router()` on SDK-only installs due to a module-level import of `redis.exceptions` in the routing logic.

The usage dashboard appears frozen on December 8th data—calls are logged with costs but the UI isn't updating. Beyond these critical items, I'm seeing several degraded functionality issues: JSON-RPC 2.0 request bodies are losing their `id` fields through the proxy's pass-through endpoints, MCP auto-execution halts after the first tool call, and Mistral's embeddings API is rejecting the `output_dimension` parameter that LiteLLM forwards to it. System messages inserted mid-conversation are also breaking Gemini and Vertex prompt caching, causing `cache_read_input_tokens` to reset to zero on subsequent turns.

I'm also tracking a Presidio issue where `output_parse_pii: true` restores PII in message content but leaves tool call arguments unprocessed, and stateful MCP sessions are failing with 403 errors after OAuth token refreshes due to session owner fingerprint mismatches. A few fixes have landed recently—the MCP OAuth callback now validates the state cookie before attempting decryption, and key grants are properly respected when the last server profile gets removed.

For development teams, the most urgent action is updating orjson immediately if running the proxy, since the CVE chain affects versions 3.10.6 through 3.13.0. Manually pinning `orjson>=3.14.0` can buy time until the next LiteLLM release, or track the fix through issue #57805. Additionally, `Router()` calls should be avoided in SDK-only contexts until issue #58247 is resolved, as module imports fail without Redis available—consider `litellm.HookConfig` or direct `litellm.completion()` calls with a model list instead. For MCP workflows using chained tools, the current `v1.113.x` release has limitations with multi-turn tool execution that teams should be aware of.
</think>


# LiteLLM 每日简报 — 2026-12-13

## 一、今日要闻

两个 P1 级安全与运维漏洞同时出现：proxy 额外依赖中固定的 `orjson` 版本受到 Trail of Bits 于 12 月 10 日披露的**五个 CVE（CVE-3.10.6 至 CVE-3.13.0）**影响；同时，`litellm.Router()` 在仅安装 SDK 的环境下会因 `router_pod_sessions.py` 在模块加载时导入 `redis.exceptions` 而抛出 `ModuleNotFoundError`。两个问题均需 main 分支上的运维人员立即处理。功能方面，**change-request 引擎**（PR #57846、#57845、#57872、#58352）正在快速成熟，新增了提案版本管理、审批流程和用于 agent 编辑的签名 Webhook——表明受控发布已近在眼前。

---

## 二、版本发布与破坏性变更

| 版本 | 频道 | 说明 |
|---------|---------|-------|
| `v1.113.4` | **Stable** | 最新生产版本。验证：`ghcr.io/berriai/litellm:v1.113.4` |
| `v1.112.6` | Stable | 补丁版本。 |
| `v1.108.31` | **LTS** | `lts` 标签现已指向此版本。拉取 `ghcr.io/berriai/litellm:lts` 以锁定。 |
| `v1.115.0-dev.2` | Dev | 预发布版本；不可用于生产。 |

**行动项：** 若你使用 `litellm[proxy]` 或 Docker `proxy` 额外依赖，请在修复 PR 合并后更新 `orjson` 至补丁版本。LiteLLM 尚未发布针对这些 CVE 的修复版本——请关注 [#57805](https://github.com/BerriAI/litellm/issues/57805) 追踪进展。

---

## 三、新模型与硬件支持

过去 24 小时内无新模型或硬件支持加入。所有活动均集中在 proxy、SDK 和 UI 层。

---

## 四、性能与优化

| PR | 领域 | 变更 |
|----|------|--------|
| [#57408](https://github.com/BerriAI/litellm/pull/57408) | SDK `Router` | 同步 `Router.completion()` 现在不会启动任何无法在 `total_timeout` 内完成的重试/回退；届时直接抛出最后一个错误（与 proxy 行为一致）。流式调用保持不设上限。 |
| [#54061](https://github.com/BerriAI/litellm/pull/54061) | 多地域 | 请求日志元数据现已通过 Redis Streams 跨地域复制，使共享密钥/团队/用户的消费和预算在区域间正确归类。 |

---

## 五、稳定性与回归问题

### 🔴 P1 — 需立即处理

| # | 问题 | 严重级别 | 修复 PR |
|---|-------|----------|--------|
| [#57805](https://github.com/BerriAI/litellm/issues/57805) | proxy 额外依赖受五个 CVE 影响，`orjson 3.10.6–3.13.0` 均存在漏洞。`uv.lock` 解析至 3.13.0（存在漏洞）。 | Critical | — |
| [#58247](https://github.com/BerriAI/litellm/issues/58247) | 仅安装 SDK 时 `litellm.Router()` 抛出 `ModuleNotFoundError: No module named 'redis'`。`router_pod_sessions.py` 在模块级别导入 `redis.exceptions`。 | Critical | — |
| [#58292](https://github.com/BerriAI/litellm/issues/58292) | 用量页面卡在 12 月 8 日的统计数据上——日志显示调用已计费但数据未流入 UI。影响 `main-latest` Docker 镜像。 | High | — |

### 🟠 P2 — 功能降级

| # | 问题 | 概述 |
|---|-------|---------|
| [#49479](https://github.com/BerriAI/litellm/issues/49479) | `pass_through_endpoints` 会剥离 JSON-RPC 2.0 请求体中的 `id` 字段，导致通过 proxy 转发的任何 JSON-RPC 载荷无法正确关联响应。 |
| [#58366](https://github.com/BerriAI/litellm/issues/58366) | MCP 自动执行在第一次工具调用后停止——同一请求中的第二个工具调用被直接返回给客户端而未执行。#57755 的后续。 |
| [#58229](https://github.com/BerriAI/litellm/issues/58229) | Mistral embeddings API 拒绝 `output_dimension` 参数；LiteLLM 照常转发但上游返回错误。 |
| [#42104](https://github.com/BerriAI/litellm/issues/42104) | 对话中途在 `messages` 中插入 `system` 消息会破坏 Gemini/Vertex 的提示缓存（`cache_read_input_tokens: 0`）。 |
| [#31950](https://github.com/BerriAI/litellm/issues/31950) | Presidio `output_parse_pii: true` 恢复了 `message.content` 中的 PII，但 `message.tool_calls[].function.arguments` 中的内容从未被处理。 |
| [#58082](https://github.com/BerriAI/litellm/issues/58082) | MCP 有状态会话在 dcr_bridge OAuth 令牌刷新后返回 403，原因是会话所有者指纹不匹配。 |

### 已落地的修复

| # | 问题 | 变更 |
|---|-------|--------|
| [#58123](https://github.com/BerriAI/litellm/pull/58123) | MCP OAuth 回调现已在解密前检查 state cookie 是否存在（修复 #57882）。 |
| [#58403](https://github.com/BerriAI/litellm/pull/58403) | 当最后一个服务器配置被移除时，现已正确尊重密钥的授权——此前会回退至服务器默认凭证。 |

---

## 六、对应用开发者的影响

1. **立即修补 `orjson`**：若你运行 proxy，Trail of Bits 于 12 月 10 日披露的 CVE 链影响了从 3.10.6 到 3.13.0 的每一个 `orjson` 版本。在 LiteLLM 新版本发布前，可手动指定 `orjson>=3.14.0`，或关注 [#57805](https://github.com/BerriAI/litellm/issues/57805) 等待官方修复。

2. **在仅 SDK 环境下避免使用 `Router()`**：直到 [#58247](https://github.com/BerriAI/litellm/issues/58247) 修复前，SDK-only 环境中导入 `Router()` 会因缺失 `redis` 模块而失败。如需无 Redis 的路由能力，可使用 `litellm.HookConfig` 或直接调用 `litellm.completion()` 并指定模型列表。

3. **MCP 工具链调用用户需注意**：多轮工具执行（#58366）会在第一轮后停止；模型的第二次工具调用会被直接返回给客户端而不执行。若你依赖单请求中的链式 MCP 工具，请暂时避开当前 `v1.113.x` 版本，或持续关注修复进展。

4. **多地域运营商应评估 PR [#54061](https://github.com/BerriAI/litellm/pull/54061)**：跨地域的 Redis Stream 请求日志元数据复制可防止共享密钥和团队在区域间产生预算超支。请在各数据平面启用 `store_model_in_db=true` 并配置 Redis Stream 下游接收。

5. **JSON-RPC 2.0 直通用户**（如通过 `pass_through_endpoints` 路由的自定义工具），其请求 `id` 字段会被剥离，导致无法将响应与请求关联。在 #49479 修复前，该路径尚不适用于生产环境的 JSON-RPC 工作负载。

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

<think>The user wants me to translate the technical digest from English to Simplified Chinese while following the rules:
- Output ONLY the translation
- Preserve the Markdown structure exactly
- Keep URLs, links, numbers, dates verbatim
- Keep project names, version tags, issue/PR references in their original form
- Use natural technical Chinese register

Let me translate this carefully section by section.
</think>


# Unsloth Digest — 2026-12-13

---

## 1. 今日要点

Unsloth 发布了 **v0.1.934-beta**，包含 Qwen4 修复和全新 Monitor 功能，并针对 GGUF 训练进行了优化，在 Kaggle T4 GPU 上实现了 **1.4 倍加速**。社区贡献者提交了三个高影响力 PR：修复 Windows Smart App Control 拦截问题（通过延迟 torchaudio 导入）、解决 DPO/KTO 分片模型崩溃，以及修正 OLLama 模板中的 token 错误。与此同时，Qwen4 GGUF 量化在 AMD RX 6800 XT 和 NVIDIA RTX 3060 上出现速度回退的两份报告正在持续发酵，各有 10+ 条评论。

---

## 2. 版本发布与破坏性变更

| 版本 | 变更内容 | 影响范围 |
|---------|--------|--------|
| **v0.1.934-beta** | Qwen4 修复 + Monitor 功能 | [Release](https://github.com/unslothai/unsloth/releases) |

**迁移注意事项：**
- 遇到 Windows 上更新卡顿时，建议在重新运行安装程序前清除 `%LOCALAPPDATA%\Unsloth` 缓存（issue [#23086](https://github.com/unslothai/unsloth/issues/23086)）。

---

## 3. 新模型与硬件支持

| 组件 | 状态 | 详情 |
|-----------|--------|---------|
| **Snapdragon NPU** | ✅ 已关闭 | 已在 Qualcomm HTP + AdrenoCL SDK 上完成编译（issue [#21488](https://github.com/unslothai/unsloth/issues/21488)） |
| **Qwen4 (qwen4exp)** | ⚠️ 活跃开发中 | GGUF 导出已修复分片布局的 n-gram 表问题（PR [#22983](https://github.com/unslothai/unsloth/pull/22983)）；乱码 bug 已提交（issue [#23140](https://github.com/unslothai/unsloth/issues/23140)） |
| **Qwen3.8-27B tokenizer** | 🐛 Bug | 前置 tokenizer 正则使用了 Qwen2 模式而非 Qwen3.5+（issue [#21115](https://github.com/unslothai/unsloth/issues/21115)） |
| **Inkling-2-Mini** | 🐛 回退 | v0.1.934-beta 更新后上下文窗口缩短（issue [#23177](https://github.com/unslothai/unsloth/issues/23177)） |

---

## 4. 性能与优化

### 已合并改进

| PR | 描述 | 链接 |
|----|-------------|------|
| Kaggle T4 GGUF 训练 | Qwen4 GGUF 训练在 22 GB GPU 上提速 1.4 倍 | [Release notes](https://unsloth.ai/docs/get-started/fine-tuning-llms-guide/gguf-training) |
| DPO/KTO 分片缓存 | 修复分片模型预计算引用中的 `RuntimeError: .numpy() is not supported for tensor subclasses` | [PR #23274](https://github.com/unslothai/unsloth/pull/23274) |
| EP 检查点恢复 | 解码 AdamW4bit rank state 以支持 torch AdamW（修复 `KeyError: 'exp_avg'`） | [PR #23262](https://github.com/unslothai/unsloth/pull/23262)（已关闭） |
| Studio 缓存调度 | 修复 verdicts 存储、Wan 解码 tile 计划及编译池 | [PR #23247](https://github.com/unslothai/unsloth/pull/23247) |

### 进行中

| PR | 描述 | 链接 |
|----|-------------|------|
| MoE LoRA 定位 | 正则作用域 `shared_expert` 错误启用了 routed-expert LoRA | [PR #23149](https://github.com/unslothai/unsloth/pull/23149) |
| GRPO 微批次评分 | 将 PrefixGrouper 微批次扩展至批次窗口 | [PR #20391](https://github.com/unslothai/unsloth/pull/20391) |
| OpenAI 计时指标 | 在流式响应中保留服务端计时信息 | [PR #23110](https://github.com/unslothai/unsloth/pull/23110) |

---

## 5. 稳定性与回退问题

| 严重程度 | 问题 | 详情 | 修复 PR |
|----------|-------|---------|--------|
| 🔴 高 | **RTX 3060 速度回退** | 更新至 12/11 版本后从 70 t/s 降至 20 t/s | — |
| 🔴 高 | **Qwen4-35B-A3B 速度下降**（AMD RX 6800 XT） | 更新 llama.cpp 后从 49 t/s 降至 18–20 t/s | — |
| 🔴 高 | **Qwen4 输出乱码** | IQ4_XS 和 Q3_K_XL 量化下 token 1 损坏 | — |
| 🟡 中 | **Windows Smart App Control** | 拦截未签名 `libtorchaudio.pyd` | [PR #23273](https://github.com/unslothai/unsloth/pull/23273) |
| 🟡 中 | **上下文窗口回退** | Inkling-2-Mini 在 v0.1.934-beta 后窗口缩短 | — |
| 🟡 中 | **Discord 登录白屏** | Windows 桌面浏览器面板问题 | — |
| 🟢 低 | **GGUF 更新进度条** | 旧文件拷贝后卡在 100% | [PR #23215](https://github.com/unslothai/unsloth/pull/23215) |
| 🟢 低 | **Ollama Llama 3.1 模板** | 漂移的 `<|eot_id|>` token | [PR #23196](https://github.com/unslothai/unsloth/pull/23196) |

---

## 6. 对应用开发者的影响

1. **Qwen4 生产用户：暂缓升级 0.1.934-beta** — 目前有两份活跃报告称 AMD 和 NVIDIA GPU 上的吞吐量出现显著回退（2.5–3.5 倍降速）。若需要稳定性，请在确认回退根因前锁定已知正常的 GGUF 量化版本。

2. **Windows Desktop 用户：PR #23273 合并后尽快升级** — torchaudio 导入延迟方案解决了 Smart App Control 弹窗拦截 Studio 启动的问题。目前尚无变通方案。

3. **在分片模型上使用 DPO/KTO 的微调用户：请谨慎测试** — 预计算引用缓存修复（PR #23274）解决了使用 `UNSLOTH_TP_SIZE` 或 `UNSLOTH_FSDP2=1` 时第 1 步崩溃的问题。升级路径需要此修复才能继续训练。

4. **LLM 网关运营商：关注计时指标变化** — PR #23110 确保服务端计时在 OpenAI 兼容流式响应中被保留；若你依赖每个请求的延迟数据，请审查可观测性管道。

5. **Studio LAN/远程用户：VPN 感知重启即将落地** — PR #20372 支持 VPN 启动后优雅地重新绑定网络接口，减少远程部署中的卡顿会话。

6. **知识库构建者：检查日文 ruby 注音处理** — 两个 PR（[#23202](https://github.com/unslothai/unsloth/pull/23202)、[#22957](https://github.com/unslothai/unsloth/issues/22957)）修复了 RAG 段落中的 ruby 注音损坏问题；修复合并后请重新索引受影响文档。

---

*Digest 数据来源：GitHub，2026-12-13。所有链接指向 `github.com/unslothai/unsloth`。

</details>

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*
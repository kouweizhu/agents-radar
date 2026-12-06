# AI 基础设施日报 2026-12-06

> 生成时间: 2026-12-06 03:26 UTC | 覆盖项目: 6 个

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## 横向对比

<think>The user wants me to translate the English technical report into Simplified Chinese, maintaining the exact Markdown structure, preserving all technical identifiers, URLs, issue numbers, etc., and using natural technical Chinese register.

Let me translate this carefully, section by section.
</think>




# AI 推理基础设施生态 — 跨项目横向对比

**Digest 日期：** 2026-12-06 | **覆盖范围：** vLLM · SGLang · llama.cpp · Ollama · LiteLLM · Unsloth

---

## 1. 生态全景

AI 推理服务基础设施层正沿三个方向同步加速：**模型架构快速迭代**（Qwen4、DeepSeek-V4、Inkling 2 Mini、Gemma 4）、**硬件平台持续扩张**（Blackwell SM120、AMD RDNA3/4、Intel Xe3/XPU、Qualcomm HTP NPU）以及**量化精度持续下探**（MXFP4、NVFP4、FP4、IQ3_S、QAT）。今日最活跃的主题是 **MTP（Multi-Token Prediction，多token预测）在各引擎上的全面收敛**——Gemma 4 之后，行业已形成共识：投机解码是基础能力，毋庸置疑。同期，KV 缓存抽象正在经历一场"诸侯割据"：每个项目都在独立发明各自的 prefix-sharing、层级缓存和 CPU offload 策略，尚无统一接口，这对多引擎联合部署构成了移植性风险。

---

## 2. 活跃度对比

| 项目 | Issues（总数 / 今日新增） | PRs（总数 / 今日新增） | Releases（最近 24h） | 发布节奏信号 |
|---------|----------------------------|--------------------------|---------------------|------------------------|
| **vLLM** | 61 | 100 | **无** | 稳定期；等待 v0.6.0 分支切分 |
| **SGLang** | 47 | 290 | **无** | 活跃；1.0 稳定化进行中 |
| **llama.cpp** | ~30 | ~290 | **8 次 master 提交**（b13004–b13023） | 滚动发布；今日无正式版本号 |
| **Ollama** | ~30+ | ~300+ | **v0.40.22** | 快速迭代；RC 到 stable <24h |
| **LiteLLM** | ~15 | ~20 | **v1.114.0-dev.2（dev）· v1.108.26（LTS）** | 双轨并行；LTS 提供稳定性锚点 |
| **Unsloth** | 30 | 290 | **无** | Beta 节奏；Desktop 与 Python 双线并行 |

**观察：** SGLang、llama.cpp、Ollama、Unsloth 四家各自积压约 290 个 PR，积压压力相近。vLLM 的 issue 数量更低，反映其贡献模式更偏精选式。LiteLLM 今日活跃度偏低，系其代理/网关层定位使然。Ollama 是今日唯一发布带版本号 Release 的项目，保持着面向消费者的快速迭代节奏。

---

## 3. 模型支持竞速

| 模型 / 架构 | vLLM | SGLang | llama.cpp | Ollama | Unsloth |
|---------------------|------|--------|-----------|--------|---------|
| **Qwen4-35B-A3B**（MTP，MoE） | 🔶 ROCm 上游推进中（fused GDN，monokernel） | 🔶 SM120 原生 KV 记录（MXFP8 SWA，FP4） | ✅ CUDA/ROCm 推进中（MTP 修复今日合入） | ✅ v0.40.22 已发布 | 🔶 多个加载/启动问题尚待解决 |
| **DeepSeek-V4.1** | — | ✅ SM80（A100/A800）RFC + SM120 NVFP4 配方 | — | — | — |
| **Qwen3.8-Flash-Next** | 🔴 非确定性 bug（QSA 边界问题） | ✅ Bit-exact 预处理修复已合入 | — | ✅ v0.40.22 已发布 | 🔶 qwen4_moe MLX 支持 PR 待合入 |
| **Inkling 2 Mini** | — | — | — | ✅ v0.40.22 中 Metal 加速 | — |
| **Gemma 4** | ✅ KV 缩减（value 数量减少 37.5%） | ✅ FlashInfer DECODER_BIDIRECTIONAL 修复已合入 | ✅ Vulkan FFN down 回退逻辑修复 | — | — |
| **Qwen4-35B-A3B（MTP）** | ✅ ROCm（MTP 继承量化配置） | ✅ MXFP4 Expert Serving on SM90+SM120 | ✅ Fused QKV + eh_proj matmul | — | ✅ Context-first Auto 规划（目标 262K context） |
| **Dion3（NorDion2）** | — | — | — | — | ✅ 训练优化器支持 PR 待合入 |
| **Qwen3-Embedding** | — | — | — | 🔴 NFC 归一化缺失（非拉丁语言受影响） | — |
| **OutrCore**（开放兼容） | — | — | — | — | ✅ 已定价并收录至 LiteLLM 目录 |

**Qwen4 支持竞速结论：** SGLang 在 Blackwell（SM120）上领先，拥有 MXFP8 SWA 和 FP4 压缩缓存服务等原生支持。vLLM 在 ROCm AMD 平台领先。Ollama 在发布速度上领先（已随 v0.40.22 出货）。Unsloth 在 Qwen4 上落后最多，多个启动阻塞问题尚未解决。llama.cpp 在 MTP 正确性上领先（今日修复已合入，其他项目仍有 open bug）。

**新兴战场 — 多模态 Bit-exactness：** SGLang 今日关闭了两个预处理正确性 bug（Qwen-VL、Kimi-K2.5/K3）。随着视觉-语言模型进入生产关键路径，这一维度正在成为新的差异化因素。

---

## 4. 性能前沿

优化工作集中在五个领域，各项目在不同领域各自领先：

### KV 缓存架构

| 项目 | 方案 | 状态 |
|---------|----------|--------|
| **vLLM** | `peek-lpm` 调度策略（最长前缀匹配重排序） | PR #72116 待合入 |
| **SGLang** | 层级 HiCache（FP4 token-scaled，L3 host）+ 混合缓存 second-turn re-prefill bug | Bug 尚待处理 |
| **llama.cpp** | Ring-buffer 解码图，消除 2× 全窗口 K/V 拷贝 | PR #21722 已合入 |
| **Ollama** | VRAM 预测修正（混合模型多估 4–8 倍，GPU 开销被忽略） | PR #20189/#20190 待合入 |
| **Unsloth** | KV 缓存缩容前先转为 q8_0；推理模型每槽位最低 32K | PR #21720 已合入 |

**领先者：** llama.cpp 在内存拷贝效率上领先；vLLM 在调度策略精细度上领先；Ollama 在 VRAM 计量正确性上领先。

### 量化与显存压缩

| 项目 | 工作 | 指标 |
|---------|------|--------|
| **Unsloth** | GGUF int8 LoRA base（q8_0 打包） | Qwen3-4B Q4_K_M 上 **峰值显存降低 29%** |
| **Unsloth** | NVFP4 QAT 单次反向去量化 | LoRA 单步 **提速 21%** |
| **Unsloth** | bitsandbytes fused 4-bit on RTX 5090（sm_120） | batch=8 时 **提速 6.6%** |
| **llama.cpp** | IQ3_S plain imatrix weight（无 magnitude 项） | KL 散度更优 |
| **SGLang** | SM90+SM120 上的 MXFP4 Expert Serving | Blackwell MoE 路径已打通 |
| **vLLM** | 全 attention 后端 KV-Cache 提取 | 功能开发中 |
| **Ollama** | MLX runner cache 持久化到 SSD | 冷启动耗时降低 |

**领先者：** Unsloth 在训练/微调工作负载的量化优化上独占鳌头。vLLM 在生产推理量化（compressed-tensors、MoE NaN 修复）上领先。

### 投机解码

| 项目 | 状态 |
|---------|--------|
| **llama.cpp** | 🔴 严重：Qwen4-35B 上 `draft-mtp depth ≥ 2` 非法内存访问；量化 target 上的投机解码存在非确定性 |
| **vLLM** | 🔴 严重：Qwen3.8-Flash-Next 在 QSA 边界处的非确定性；DFlash block_size 损坏 bug |
| **SGLang** | ✅ DFlash 输出损坏修复（确保 `num_speculative_tokens >= block_size`） |
| **Unsloth** | ✅ MTP fused QKV + eh_proj matmul 今日已合入 |

**领先者：** SGLang 今日拥有最干净的投机解码实现。llama.cpp 与 vLLM 在该路径上均存在 open 正确性 bug。

### 硬件专项内核

| 目标 | 活跃项目 |
|--------|----------------|
| **Blackwell SM120** | SGLang（MXFP8 SWA、FP4、W8A16 GEMV、CustomAllReduceV2）· Unsloth（sm_120 bitsandbytes fused 4-bit） |
| **AMD ROCm（MI300/MI350）** | vLLM（Qwen4Exp fused GDN，monokernel）· llama.cpp（Hexagon Gated Delta Net HMX） |
| **AMD RDNA3/4** | vLLM（Qwen4Exp upstreaming）· llama.cpp（Vulkan vision encoder）· Unsloth（ROCm bnb_shim crash） |
| **Intel XPU（Xe3/B380）** | vLLM（Qwen4Exp gate lift for Arc Pro B70）· Unsloth（gradient checkpointing TDR bug） |
| **Qualcomm HTP NPU** | Unsloth（contributor 招募中） |
| **Hexagon DSP** | llama.cpp（Gated Delta Net HVX 微内核） |

**领先者：** llama.cpp 在硬件覆盖广度上无出其右（x86、ARM、SVE、I8MM、Vulkan、CUDA、HIP、Hexagon DSP、FreeTPU 均有覆盖）。SGLang 在 Blackwell 专项内核上领先。

### 分布式Serving

| 项目 | 工作内容 |
|---------|--------|
| **SGLang** | CustomAllReduceV2 push 算法，通过 PCIe P2P 实现 tensor-parallel all-reduce |
| **vLLM** | KV Connector NIXL opt-in 固定 host buffer；零 token 跳过时 free encoder cache 命中 |
| **llama.cpp** | MoE-cache 流水线 direct I/O 读取（512 MiB staging 替换为细粒度流水线化） |
| **Ollama** | 多 GPU 调度器 device-name 不匹配导致过早 eviction |

**领先者：** SGLang 在分布式 Serving 精细度上领先。Ollama 落后明显（多 GPU 计量 bug 尚待处理）。

---

## 5. 层级定位

各项目在 Serving 技术栈中占据不同层级，直接竞争有限，但集成摩擦正在累积：

```
┌─────────────────────────────────────────────────────────────┐
│  网关 / 路由层                                              │
│  LiteLLM — 多 provider 代理、成本追踪、重试、              │
│  工具调用转换、模型路由                                     │
└─────────────────────────────────────────────────────────────┘
        ↕  OpenAI-compatible API
┌─────────────────────────────────────────────────────────────┐
│  推理Serving引擎（生产级）                                  │
│  vLLM  — PagedAttention、投机解码、prefix cache             │
│  SGLang — Radix scheduler、HiCache、多节点、flashinfer       │
└─────────────────────────────────────────────────────────────┘
        ↕  OpenAI-compatible / 定制协议
┌─────────────────────────────────────────────────────────────┐
│  本地 / 边缘运行层                                          │
│  Ollama  — 零配置本地Serving、MLX runner、Docker             │
│  llama.cpp — 便携式 C/C++/CUDA/ROCm/Vulkan 计算引擎         │
└─────────────────────────────────────────────────────────────┘
        ↕  GGUF / 模型权重
┌─────────────────────────────────────────────────────────────┐
│  训练与微调层                                               │
│  Unsloth — LoRA/QLoRA微调、量化、MoE优化                    │
└─────────────────────────────────────────────────────────────┘
        ↕  模型权重
┌─────────────────────────────────────────────────────────────┐
│  内核 / 算子层                                              │
│  llama.cpp — GGML/ggml-tensor 计算图，全后端                │
└─────────────────────────────────────────────────────────────┘
```

**核心差异对照：**

| 层级 | 项目 | 差异化定位 |
|-------|---------|-----------------|
| 网关 | **LiteLLM** | Provider 抽象、费用追踪、LLM 协议转换（Gemini→Anthropic 等） |
| Serving | **vLLM** | PagedAttention、continuous batching、块级 KV 管理 |
| Serving | **SGLang** | 高级调度（peek-lpm、HiCache）、多节点、FlashInfer 后端 |
| 本地运行时 | **Ollama** | 开发者体验、零配置、跨平台二进制、MLX runner |
| 本地运行时 | **llama.cpp** | 极致可移植性、硬件覆盖广、无 Python 依赖 |
| 训练 | **Unsloth** | 训练优化量化（QAT、NVFP4）、fused kernel 技巧 |
| 内核算子 | **llama.cpp** | 便携式计算底层，Ollama、Unsloth 等项目的基石 |

**集成摩擦点：** Ollama 以 llama.cpp 和 vLLM 作为后端，这意味着任一上游引擎的 bug 都可能传导为 Ollama 的回归。`ollama/llama.cpp` 分支的存在导致上游修复与 Ollama 发版之间存在时滞。

---

## 6. 趋势信号

### 面向基础设施工程师

**1. MTP（多token预测）正在成为基础设施级别的能力。**
所有引擎都在向 MTP 作为默认投机解码路径收敛。这意味着基础设施团队必须理解 MTP 的正确性约束：KV 缓存边界效应（vLLM 的 QSA bug）、深度限制（llama.cpp 的 depth ≥ 2 crash）以及 draft-target 对齐问题（llama.cpp 的量化交互）。应将 MTP 视为一项有独立验证矩阵的生产特性，而非开箱即用的提速手段。

**2. KV 缓存抽象的碎片化正在成为部署风险。**
vLLM、SGLang、Ollama、Unsloth 各自独立发明了不兼容的 prefix-sharing、层级缓存和 offload 策略。如果你正在运行多引擎联合部署（例如 LiteLLM 路由到 vLLM 和 SGLang），缓存状态在不同引擎间无法迁移。标准化最终可能来自 vLLM prefix caching RFC 或 PEKK-LPM 工作，但今天尚无统一接口。密切关注 vLLM `peek-lpm` PR（#72116）的进展——如果它干净合入，有望成为事实标准。

**3. Blackwell（SM120）优化正在提速。**
SGLang 今日 Push 了五个 SM120 专项 PR（MXFP8 SWA、FP4、W8A16 GEMV、CustomAllReduceV2、DeepSeek-V4.1 配方）。Unsloth 已交付 sm_120 bitsandbytes fused decode。如果你正在规划 Blackwell 部署，SGLang 是最值得关注的推理引擎；vLLM 的 Blackwell 故事仍在展开中（图模式 TTFT 25% 回归问题尚待处理）。

**4. 多 GPU 场景下 VRAM 计量正确性是生产级阻塞问题。**
Ollama 的多 GPU 调度器 bug（device-name 不匹配、KV 多估 4–8 倍、忽略 `OLLAMA_GPU_OVERHEAD`）只是冰山一角：模型的真实 KV 显存占用与预测值之间存在偏差，尤其在 hybrid/SSM 架构上更为突出。vLLM 和 SGLang 同样受影响（SGLang 的 Inkling conv-state KV 过度预留）。在各引擎彻底修复之前，所有引擎的多 GPU 调度在非标准注意力模式模型上都是不可靠的。

### 面向应用与 Agent 开发者

**5. 量化 target 上的投机解码尚未达到生产级安全性。**
llama.cpp 的 #25618 已确认：启用投机解码时，bf16 与 Q4_K_M target 上的贪婪输出存在差异。如果你的应用要求字节级一致的输出来满足可复现性审计，应在所有引擎上禁用投机解码或使用 bf16 target，直至该问题在各引擎上全面解决。

**6. Strix Halo（gfx1151）上的 ROCm 在多用户场景下存在安全风险。**
Ollama 的跨请求 KV 状态泄露不仅是正确性问题，更涉及数据机密性。任何存在用户 A 上下文可能出现在用户 B 响应中的 Agent 流水线，在该问题修复之前都应避免在 Strix Halo 上使用 ROCm。同一模式在 qwen3.5 系列 hybrid-GDN 模型上同样存在。

**7. 工具调用集成路径在跨 provider 场景下十分脆弱。**
LiteLLM 新增的两个 `gradient_ai` bug（工具调用被拒绝、max_retries 破坏 HTTP client）以及 NVIDIA NIM `thinking_blocks` 回放失败表明，provider 特定的行为差异在网关层会被放大。如果你正在构建带有工具调用功能的 Agent 应用，需要为 provider API 更新和 LiteLLM 适配维护做好长期准备。

**8. Qwen4 的 reasoning effort 等级现已可透传给终端用户。**
Ollama 在 v0.40.22 中已实装 Qwen4 reasoning effort 等级透传，vLLM 的 gRPC LLM 网关工作（#71356）也指向通过 OpenAI-compatible 端点暴露此类控制的路径。应用开发者现在可以考虑将推理深度/effort 作为可调参数暴露给用户，供其在延迟与质量之间权衡。

**9. 微调到Serving的 gap 正在收窄。**
Unsloth 的 Qwen4 context-first Auto 规划以 262K token 为目标，以及其 NVFP4 QAT 带来的 21% 提速释放了一个信号：微调与 Serving 正在围绕 Qwen4 级别架构协同演进。如果你正在量化 base 模型（Q4_K_M、NVFP4）上进行微调，Unsloth 现已提供了一条从训练到Serving的可行路径——显存节省与推理速度兼得。

---

*以上跨项目综合分析基于 2026-12-06 各项目独立 Digest。所有 issue/PR 链接均指向对应项目仓库。*

---

## 各项目详细报告

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

<think>The user wants me to translate the technical report from English to Simplified Chinese. I need to translate it while:
1. Preserving the Markdown structure exactly
2. Keeping URLs, numbers, issue references, etc. verbatim
3. Using natural technical Chinese
4. Not adding any preamble or explanation

Let me carefully translate this report.
</think>


# vLLM 项目日报 — 2026-12-06

## 1. 今日要点

一个关键的 **非确定性 bug** 影响了 Qwen3.8-Flash-Next 的贪婪解码，引发了 52 条评论——当提示词长度超过 `indexer_budget` 时，Qwen Sparse Attention 的 top-k 选择与持久化 KV-cache 状态之间存在竞态条件。与此同时，针对 Qwen4-35B-A3B 的 ROCm 上游工作持续推进，三个堆叠的 PR（#71967、#71973、#72099）添加了融合 GDN 内核和单核模式支持，还有一项新的 **peek-LPM 调度策略**（#72116）进入评审阶段，承诺为缓存型 KV 请求提供更优的排序。

---

## 2. 版本发布与破坏性变更

| 项目 | 描述 |
|------|------|
| **无** | 过去 24 小时内无版本发布。 |

**迁移注意事项：** 死代码清理活动（#72092）移除了未使用的模型代码路径——使用自定义算子的开发者更新后应检查是否存在断裂的导入。

---

## 3. 新模型与硬件支持

| 类别 | 项目 | PR/Issue | 状态 |
|------|------|----------|------|
| **ROCm / Qwen4Exp** | MTP draft 现可继承目标模型的 `--quantization-config`（AMD） | [#71967](https://github.com/vllm-project/vllm/pull/71967) | Open |
| **ROCm / Qwen4Exp** | `--monokernel` 参数用于单内核融合路径 | Follow-up to [#71973](https://github.com/vllm-project/vllm/pull/71973) | Open |
| **ROCm / Qwen4Exp** | 前缀缓存下的融合 GDN prefill | [#72099](https://github.com/vllm-project/vllm/pull/72099) | Open |
| **XPU / Qwen4Exp** | Qwen4Exp 门控在 Intel Arc Pro B70 上已解除（14 个非 XPU 特定项） | [#54595](https://github.com/vllm-project/vllm/issues/54595) | Open |
| **XPU / Qwen3.5** | 序列并行与融合 all-gather/reduce-scatter GEMM | [#61644](https://github.com/vllm-project/vllm/pull/61644) | Open，需 rebase |
| **Intel GPU** | 构建时对不支持的架构跳过 DeepGEMM/DeepSelect/FlashKDA 源码获取 | [#68039](https://github.com/vllm-project/vllm/pull/68039) | Open |
| **KV Connector / NIXL** | 可选的 pinned host buffer，采用流有序块拷贝 | [#70672](https://github.com/vllm-project/vllm/pull/70672) | Open |
| **投机解码** | DFlash draft `block_size` 强制执行（当 `num_speculative_tokens < block_size` 时静默损坏输出） | [#72100](https://github.com/vllm-project/vllm/issues/72100) | Open |

---

## 4. 性能与优化

| 主题 | 详情 | PR/Issue | 影响 |
|------|------|----------|------|
| **调度策略** | `--scheduling-policy peek-lpm` — 基于最长前缀匹配重排序，优先处理缓存型 KV 请求（PEEK 论文，arXiv:2607.02525） | [#72116](https://github.com/vllm-project/vllm/pull/72116) | 缓存工作负载延迟 ↓ |
| **图模式 TTFT** | 图模式 TTFT 比 eager 模式差约 25%（Qwen3-30B-A3B，TP4，4090D） | [#45709](https://github.com/vllm-project/vllm/issues/45709) | Open — 需调研 |
| **Batch Invariance A100** | SM 8.0 缺少调优的 matmul 配置 → 解码慢 2–3 倍 | [#71487](https://github.com/vllm-project/vllm/issues/71487) | Open |
| **长 Prefill 饥饿** | 100k-token prefill 导致 2× GB10 上并发 decode 饥饿；4×98k prefill 时 OOM | [#62574](https://github.com/vllm-project/vllm/issues/62574) | Open |
| **KV Hint 保留** | RFC：尽力而为的 CPU offload，遵循 per-request `KvHintsEnvelope` 提示 | [#69888](https://github.com/vllm-project/vllm/issues/69888) | RFC 阶段 |
| **Gemma 4 KV Cache** | 全局层 KV 仅存储一次（`attention_k_eq_v`）→ 全局 KV 值减少 37.5% | [#68778](https://github.com/vllm-project/vllm/issues/68778) | RFC 阶段 |
| **Looped LLMs** | Dory 1.0 风格架构的 per-loop KV cache 分配 | [#71427](https://github.com/vllm-project/vllm/issues/71427) | RFC 阶段 |
| **Encoder 重用** | GPU 缓存未命中后重用 CPU 编码（跳过冗余 ViT 前向） | [#71228](https://github.com/vllm-project/vllm/pull/71228) | Open |
| **KV-Cache 提取** | 从所有注意力后端（FlashAttention、FlashInfer、AiterFlashAttention…）提取 KV-Cache 更新 | [#32335](https://github.com/vllm-project/vllm/issues/32335) | 功能进行中 |

---

## 5. 稳定性与回归

| 严重程度 | Bug | Issue | 临时方案 / 修复 |
|----------|-----|-------|-----------------|
| 🔴 **严重** | **Qwen3.8-Flash-Next 非确定性**：当 `prompt_len > indexer_budget` 时，`temperature=0` 的贪婪解码返回不同 token（QSA top-k 边界） | [#54521](https://github.com/vllm-project/vllm/issues/54521) | 无临时方案；避免 QSA 边界或使用 `temperature > 0` |
| 🔴 **严重** | **DGX Spark GB10 启动 OOM**：引擎耗尽 host 内存——尽管约有 22 GiB 可用仍报 `NV_ERR_NO_MEMORY` | [#56824](https://github.com/vllm-project/vllm/issues/56824) | 暂无 |
| 🟠 **高** | **内存剖析断言中止**：每当可用内存增长时启动就会失败，破坏了文档中记录的 GPU 共租模式 | [#56830](https://github.com/vllm-project/vllm/issues/56830) | 暂无 |
| 🟠 **高** | **Compressed-tensors NVFP4 MoE NaN**：`input_global_scale=0` 的 experts 在 FlashInfer/Cutlass 上产生 NaN | [#70648](https://github.com/vllm-project/vllm/issues/70648) | 避免零 scale experts 使用 NVFP4 MoE |
| 🟠 **高** | **Qwen4-35B-A3B NVFP4 TP2 非法内存访问**：`qsa_select_paged_decode` 于 RTX 5060 Ti (sm_120) 上 | [#72074](https://github.com/vllm-project/vllm/issues/72074) | 暂无 |
| 🟡 **中等** | **DFlash 投机解码输出损坏**：静默忽略 draft 的训练 `block_size` | [#72100](https://github.com/vllm-project/vllm/issues/72100) | 确保 `num_speculative_tokens >= draft block_size` |
| 🟡 **中等** | **前缀缓存改变贪婪输出**：启用前缀缓存后，Inkling 2 Mini 图像请求产生不同结果 | [#70266](https://github.com/vllm-project/vllm/issues/70266) | 对 Inkling 确定性问题禁用前缀缓存 |
| 🟡 **中等** | **Inkling conv-state KV 过度预留**：报告/准入 KV 容量约为实际使用的 4 倍 | [#69715](https://github.com/vllm-project/vllm/issues/69715) | 手动监控实际 KV 使用情况 |
| 🟡 **中等** | **TP MoE expert 路由分歧**：Inductor 自动调优跨 rank 分歧，导致不同 expert 选择 | [#61053](https://github.com/vllm-project/vllm/issues/61053) | Open |
| 🟢 **低** | **缺少 description 的 MCP tools 被拒绝**：`vllm serve --tool-server` 对可选 description 的 MCP tools 崩溃 | [#71381](https://github.com/vllm-project/vllm/pull/71381) | Fix PR open |
| 🟢 **低** | **FA3 崩溃：kv_cache_dtype_skip_layers + FP8 KV cache** | [#65891](https://github.com/vllm-project/vllm/pull/65891) | Fix PR open |

---

## 6. 对应用开发者的影响

1. **确定性要求**：若需要在 Qwen3.8-Flash-Next 上对相同提示词获得字节级一致的输出，应避免提示词长度超过 Qwen Sparse Attention `indexer_budget` 阈值的场景（在 `temperature=0` 时）。这对于可复现的 Agent 流水线是一个正确性阻塞问题。

2. **ROCm 用户**：Qwen4-35B-A3B 在 AMD 上的上游工作正在快速推进——预计下个版本将合并融合 GDN prefill 内核和单核模式。在 MI300/MI350 上运行的用户请关注 #71967/#72099 的合并状态。

3. **Intel XPU 部署**：Qwen4Exp 门控已证明可在非 XPU 特定代码中移除（#54595）。Intel Arc Pro B70 用户可测试解锁路径，但尚未合并。

4. **配置导出**：正在推进 `--dump-config` 参数（#70265）——不久后将能捕获完整解析后的配置，包括 vLLM 填充的默认值，用于可复现性审计。

5. **调度升级**：新的 `peek-lpm` 策略（#72116）有望显著降低共享系统提示的多轮对话的 TTFT——合并后请关注基准测试结果。

6. **Bug 修复即将合并**：两个低严重性修复已就绪：缺少 description 的 MCP tools 现已接受（#71381），`VLLM_MAX_STOP_STRINGS` 默认值提升至 8（#71380）——合并后均可安全采用。

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

<think>The user wants me to translate the entire SGLang digest from English to Simplified Chinese. I need to:

1. Translate all the text content while preserving the markdown structure
2. Keep all technical identifiers, URLs, version numbers, issue numbers as-is
3. Use natural technical Chinese suitable for a developer newsletter
4. Output ONLY the translation, no preamble or explanation

Let me translate section by section:

**Title:** SGLang Digest — 2026-12-06
→ SGLang 技术速报 — 2026-12-06

**Section 1: Today's Highlights**
- SGLang 1.0 准备工作持续推进，hardening 工作正在进行中 (#50045)
- 项目在 Blackwell (SM120) 内核上取得了重要进展，包括 DeepSeek-V4.1 的 FP4/MXFP8 原生 KV 缓存服务和小-M GEMV 优化
- 多模态预处理正确性方面针对 Qwen-VL 和 Kimi-K2.5/K3 进行了两处位级精确修复
- NPU 后端获得了流管理集中化和 fused top-1 logprob 优化

**Section 2: Releases & Breaking Changes**
- 最近 24 小时内无新版本发布。SGLang 1.0 版本跟踪 (#50045) 正在活跃中——该版本聚焦于稳定性加固，将静默的配置变更替换为显式错误，并定义了 1.x 兼容性策略。从 0.5.x 升级可能需要改动；请参阅该 issue 中的升级说明。

**Section 3: New Model & Hardware Support**
- DeepSeek-V4.1 on SM80 (A100/A800)
- DeepSeek-V4.1 native KV records (SM120)
- Qwen4-35B-A3B on Ascend 950
- Cambricon MLU Backend
- AMD RDNA3/RDNA4 (gfx1100/gfx1201)


- NPU Stream Centralization
- DeepSeek-V4.1-Flash NVFP4 Recipe

**Section 4: Performance & Optimization**
- **[SM120] Small-M W8A16 GEMV** for 32×32 block-FP8 linears | Faster inference on small-batch scenarios
- **[SM120] CustomAllReduceV2** push algorithms over PCIe P2P | Improved tensor-parallel all-reduce on PCIe-only nodes
- MXFP4 expert serving for NVFP4 DeepSeek-V4.1 on SM90 & SM120
- **[NPU] Fused top-1 logprob** avoids iterative merges | Faster logprob computation on Ascend backends
- **HiCache token-scaled FP4 KV caches** (`MHATokenToKVPoolFP4Host`) | Unblocks HiCache L2 host for FP4 quantized caches
- FlashInfer respects `DECODER_BIDIRECTIONAL` in extend attention | Fixes mask mismatch vs. Triton/FlashAttention for Gemma4, HRM, DLLM
- **Bit-exact Qwen-VL image preprocessing** on CUDA | Eliminates 20–26% pixel value mismatches; no TTFT regression
- **Bit-exact Kimi-K2.5/K3** image/video preprocessing | All 188 test cases now match checkpoint processors
- Compute non-deterministic logprobs via `F.log_softmax` | Aligns all logprob paths; previously caused correctness divergence
- PyTorch sampler `topk(max_top_k)` shortcut for sampling mask | Avoids full-vocabulary sort on 151K-token vocab with top-k 50

**Section 5: Stability & Regressions**

The sampler optimization bypasses expensive full-vocabulary sorts by using top-k shortcuts, which significantly speeds up sampling when working with large vocabularies. FlashInfer now properly handles bidirectional masking in extend attention for transformer variants like Gemma4 and HRM. Qwen-VL and Kimi-K2.5/K3 preprocessing achieve bit-exact image and video handling across all 188 test cases. The logprob computation has been refactored to use `F.log_softmax`, ensuring consistency across all sampling paths and eliminating previous correctness divergences.

Several critical issues are affecting stability: DeepSeek-V4 encounters deadlock when hierarchical cache is enabled under concurrent long prefills, and Qwen3.5/Qwen3.8 with hybrid cache checkpoints experience full prompt re-prefilling on second turns, causing roughly 50% TTFT degradation. Hybrid-SWA also triggers OOM errors during HTTP 500 responses when max running requests is configured, even with available KV pool space.

Additional medium-severity issues include transposed weight handling in multimodal generation, missing token counting in Qwen4VLProcessor, key collisions in HiCache pipeline stages, tool definition dropping with `tool_choice="required"`, and an empty image_paths acceptance bug in diffusion benchmarks. AMD FP8 MoE Triton tests are also failing.

CI health shows 1 broken test and 6 flaky tests out of 931 recently fixed. For users transitioning to 1.0, configuration auditing is critical since silent misconfigurations will become explicit errors. DeepSeek-V4.1 serving capabilities are improving with Blackwell support.

When using DeepSeek-V4 with hierarchical cache, sticking to write_back mode or disabling HiCache prevents deadlock issues. Multi-turn chat performance with Qwen3.5 and Qwen3.8 on hybrid cache needs monitoring due to potential second-turn re-prefilling penalties. NPU backend development is progressing, particularly around Ascend 950 support for Qwen4-35B-A3B with stream management improvements. Qwen-VL and Kimi-K2.5/K3 now have GPU-bit-exact multimodal preprocessing, so re-evaluating served models with these updates is recommended. Router retry logic has been fixed to correctly skip retry backoff when no untried worker remains.
</think>


# SGLang 技术速报 — 2026-12-06

## 1. 今日要闻

SGLang 1.0 准备工作持续推进，hardening 工作正在进行中 (#50045)。同时项目在 Blackwell (SM120) 内核上取得重要进展，包括 DeepSeek-V4.1 的 FP4/MXFP8 原生 KV 缓存服务和小-M GEMV 优化。多模态预处理正确性方面针对 Qwen-VL 和 Kimi-K2.5/K3 进行了两处位级精确修复。NPU 后端获得流管理集中化和 fused top-1 logprob 优化。

---

## 2. 版本发布与破坏性变更

- **最近 24 小时内无新版本发布。** SGLang 1.0 版本跟踪 (#50045) 正在活跃中——该版本聚焦于稳定性加固，将静默的配置变更替换为显式错误，并定义了 1.x 兼容性策略。从 0.5.x 升级可能需要改动；请参阅该 issue 中的升级说明。

---

## 3. 新模型与硬件支持

| 项目 | 描述 | 链接 |
|------|-------------|------|
| **DeepSeek-V4.1 on SM80 (A100/A800)** | 通过 out-of-tree 插件提供服务的 RFC，与参考实现对齐 (GSM8K 97.5%) | [#54418](https://github.com/sgl-project/sglang/issues/54418) |
| **DeepSeek-V4.1 原生 KV 记录 (SM120)** | 在 Blackwell 上原生服务 MXFP8 SWA 和 FP4 压缩缓存 | [#55715](https://github.com/sgl-project/sglang/pull/55715) |
| **Qwen4-35B-A3B on Ascend 950** | 面向 `arch35` 上 FP8 分块量化 & BF16、MTP & Non-MTP 的 Day-0 bring-up 跟踪 | [#55298](https://github.com/sgl-project/sglang/issues/55298) |
| **Cambricon MLU 后端** | MLU 后端支持路线图 | [#45615](https://github.com/sgl-project/sglang/issues/45615) |
| **AMD RDNA3/RDNA4 (gfx1100/gfx1201)** | 主分支上的 CI 和上游计划 | [#46900](https://github.com/sgl-project/sglang/issues/46900) |
| **NPU 流集中化** | Ascend 流管理重构至 `stream_management.py` | [#36072](https://github.com/sgl-project/sglang/pull/36072) |
| **DeepSeek-V4.1-Flash NVFP4 配方** | RTX PRO 6000 单请求服务 cookbook | [#55716](https://github.com/sgl-project/sglang/pull/55716) |

---

## 4. 性能与优化

| PR | 变更 | 影响 |
|----|--------|--------|
| [#55714](https://github.com/sgl-project/sglang/pull/55714) | **[SM120] 小-M W8A16 GEMV** 用于 32×32 分块 FP8 线性层 | 提升小 batch 场景推理速度 |
| [#55713](https://github.com/sgl-project/sglang/pull/55713) | **[SM120] CustomAllReduceV2** 通过 PCIe P2P 推送算法 | 改善 PCIe-only 节点上的张量并行 all-reduce |
| [#55712](https://github.com/sgl-project/sglang/pull/55712) | SM90 & SM120 上 NVFP4 DeepSeek-V4.1 的 MXFP4 expert 服务 | 支持在混合 Blackwell/Ampere 环境下服务 draft 模型 |
| [#55711](https://github.com/sgl-project/sglang/pull/55711) | **[NPU] Fused top-1 logprob** 避免迭代合并 | 加速 Ascend 后端的 logprob 计算 |
| [#55481](https://github.com/sgl-project/sglang/pull/55481) | **HiCache token 缩放 FP4 KV 缓存** (`MHATokenToKVPoolFP4Host`) | 为 FP4 量化缓存解锁 HiCache L2 host |
| [#45056](https://github.com/sgl-project/sglang/pull/45056) | FlashInfer 在 extend attention 中遵循 `DECODER_BIDIRECTIONAL` | 修复 vs. Triton/FlashAttention 的 mask 不匹配问题（Gemma4、HRM、DLLM） |
| [#55512](https://github.com/sgl-project/sglang/pull/55512) | **CUDA 上位级精确 Qwen-VL 图像预处理** | 消除 20–26% 的像素值偏差；TTFT 无回退 |
| [#55535](https://github.com/sgl-project/sglang/pull/55535) | **位级精确 Kimi-K2.5/K3** 图像/视频预处理 | 全部 188 个测试用例现与 checkpoint processors 对齐 |
| [#53941](https://github.com/sgl-project/sglang/pull/53941) | 通过 `F.log_softmax` 计算非确定性 logprob | 统一所有 logprob 路径；此前导致正确性分歧 |
| [#54904](https://github.com/sgl-project/sglang/issues/54904) | PyTorch sampler `topk(max_top_k)` 采样掩码捷径 | 在 151K token 词表、top-k 50 场景下避免全词表排序 |

---

## 5. 稳定性与回归

### 活跃 Bug（按严重程度排序）

| Issue | 严重程度 | 描述 | 链接 |
|-------|----------|-------------|------|
| **HiCache write_through 死锁** | 🔴 高危 | DeepSeek-V4 启用 `--enable-hierarchical-cache` 时，在并发长 prefill 下跨 TP rank 死锁；scheduler 和 detokenizer 静默，/health 返回 503 | [#42465](https://github.com/sgl-project/sglang/issues/42465) *（已关闭，待处理）* |
| **混合缓存第二轮 re-prefill** | 🔴 高危 | Qwen3.5/Qwen3.8 启用 `--hybrid-cache-checkpoints-level 2` 时第二轮聊天重新 prefill 整个 prompt；TTFT 惩罚约 50% | [#52720](https://github.com/sgl-project/sglang/issues/52720) |
| **Hybrid-SWA HTTP 500 时 OOM** | 🔴 高危 | 设置 `--max-running-requests` 且关闭 radix cache 时请求失败，报 `retract_decode: aborted … due to OOM`，即使 KV pool 近空 | [#54466](https://github.com/sgl-project/sglang/issues/54466) |
| **FP8 转置权重 Bug** | 🟡 中危 | `multimodal_gen` 的 `WeightsUpdater` 处理转置 FP8 线性权重时出错 | [#55635](https://github.com/sgl-project/sglang/issues/55635) |
| **Qwen4VLProcessor 缺少 token 计数** | 🟡 中危 | 每个含图像请求都记录 decode+retokenize 回退；`_get_num_multimodal_tokens` 缺失 | [#55490](https://github.com/sgl-project/sglang/issues/55490) |
| **HiCache HF3FS/EIC L3 键冲突** | 🟡 中危 | Pipeline 各 stage 共享存储键，互相加载对方的 KV 至 HiCache L3 | [#55639](https://github.com/sgl-project/sglang/issues/55639) |
| **tool_choice="required" 丢弃旧定义** | 🟡 中危 | 使用 `#/definitions/...` JSON Schema 引用的工具在语法编译时失败 | [#55707](https://github.com/sgl-project/sglang/issues/55707) |
| **Diffusion 空 image_paths 被接受** | 🟡 中危 | Benchmark manifest 接受空 `image_paths` 字符串，将目录作为条件图像发送 | [#55695](https://github.com/sgl-project/sglang/issues/55695) *（修复在 [#55698](https://github.com/sgl-project/sglang/pull/55698)）* |
| **AMD FP8 MoE Triton 测试失败** | 🟢 低危 | AMD CI 上 `test_fp8_moe_triton_runner_with_aiter` 失败 | [#45847](https://github.com/sgl-project/sglang/issues/45847) |

### CI 健康状况

CI 跟踪 (#17050)：截至 2026-12-06 03:07 UTC，**1 broken, 6 flaky, 931 recently fixed**。

---

## 6. 应用开发者须知

| 要点 | 详情 |
|----------|--------|
| **1.0 即将发布 — 审核你的配置** | 1.0 版本将把静默的误配置改为显式报错。从 0.5.x 升级前，请查阅 [#50045](https://github.com/sgl-project/sglang/issues/50045) 中的升级说明并审核启动参数。 |
| **DeepSeek-V4.1 服务日趋成熟** | Blackwell 原生 MXFP8 SWA 和 FP4 压缩缓存 (#55715) 以及 RTX PRO 6000 配方 (#55716) 降低了高效服务 DeepSeek-V4.1 的门槛。 |
| **避免在 DeepSeek-V4 上使用 HiCache write_through** | 若使用 DeepSeek-V4 配合 hierarchical cache，请坚持 `write_back` 或禁用 HiCache，直至死锁 Bug (#42465) 修复。 |
| **混合缓存在第二轮对话存在惩罚** | 若使用 Qwen3.5 或 Qwen3.8 的混合缓存，第二轮对话会重新 prefill。监控多轮聊天场景的 TTFT；修复方案正在处理中。 |
| **NPU 后端持续进步** | Qwen4-35B-A3B 在 Ascend 950 上的支持 (#55298) 正在进行中；流管理已集中化 (#36072)，应能提升 NPU 可靠性。 |
| **多模态预处理现已位级精确** | Qwen-VL 和 Kimi-K2.5/K3 图像预处理现已 GPU 位级精确 (#55512, #55535)。若你在 served 多模态模型中发现精度漂移，请用这些 patch 重新评估。 |
| **路由器重试逻辑已修复** | 路由器现已正确地在无可用未试 worker 时跳过重试退避 (#55699)。如果你运行单 worker 或 PD-pair 部署，在修复版本上请求处理将更快。 |

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

<think>The user wants me to translate the English technical report about llama.cpp into Simplified Chinese. I need to:

1. Translate all the content into natural Simplified Chinese
2. Keep all Markdown structure intact (headings, tables, lists, etc.)
3. Keep URLs, PR/issue numbers, code references, and technical identifiers as-is
4. Use natural technical Chinese register
5. Output ONLY the translation, no preamble or explanation
6. No markdown fences around the whole output

Let me translate section by section:

Title: "llama.cpp Digest — 2026-12-06" → "llama.cpp 每日简报 — 2026-12-06"

Section 1: Today's Highlights
- Hexagon DSP received significant attention... → Hexagon DSP 获得大量关注...
- Vulkan backend saw vision encoder improvements... → Vulkan 后端在 AMD RDNA3/4 上实现了视觉编码器优化
- Qwen4Exp's MTP... → Qwen4Exp 的 MTP（多词元预测）流水线...
- On the stability front... → 在稳定性方面...

Section 2: Releases & Breaking Changes
- No new version tags released → 未发布新版本标签
- All commits land on the `master` branch → 所有提交均进入 `master` 分支

Section 3: New Model & Hardware Support
- Various hardware support items

Section 4: Performance & Optimization
- Table with optimizations

Section 5: Stability & Regressions
- Table with issues

Section 6: What This Means for Application Developers
- 6 numbered points

Footer: Generated from...

Let me translate carefully, maintaining the technical register and natural Chinese expression.
</think>


# llama.cpp 每日简报 — 2026-12-06

## 1. 今日要点

Hexagon DSP 获得了大量关注，Gated Delta Net 进行了重大优化（b13023），Vulkan 后端在 AMD RDNA3/4 上实现了视觉编码器优化。Qwen4Exp 的 MTP（Multi-Token Prediction）流水线收到两笔互补提交，分别修复了 hidden input 归一化和 fuse 了所有 stream 上的 eh_proj matmul。在稳定性方面，Qwen4-35B-A3B 上 draft-mtp depth ≥ 2 时存在 CUDA 非法内存访问 bug，目前正在积极调查中。

---

## 2. 提交与变更

| Commit | 描述 |
|--------|------|
| [b13023](https://github.com/ggml-org/llama.cpp/commit/b13023) | Hexagon: 使用 ping-pong、VTCM bank 填充和 Wave 4 HVX 微内核优化 Gated Delta Net HMX 预填充 |
| [b13019](https://github.com/ggml-org/llama.cpp/commit/b13019) | ggml-et: 修复了 softmax 和 ssm_scan 中的内联汇编 clobber/约束问题（解除了 AVX-only 构建的阻塞） |
| [b13016](https://github.com/ggml-org/llama.cpp/commit/b13016) | ggml-cpu: 修复了非 AVX x86 目标上 f8_e4m3 点积的 `-Werror=unused-variable` 警告 |

**未发布新版本标签。** 所有提交均进入 `master` 分支。

---

## 3. 新模型与硬件支持

| 领域 | 变更 | PR/Issue |
|------|------|----------|
| **Qwen4Exp** | `build_layer_attn` 中现已正确处理带有 strided views 的 fused QKV | [#33853](https://github.com/ggml-org/llama.cpp/pull/33853) |
| **Qwen4Exp** | 转换脚本现已支持合并的（ModelOpt）n-gram PLE 表 | [#33849](https://github.com/ggml-org/llama.cpp/pull/33849) |
| **Hexagon** | 一级 Gated Delta Net 支持（HMX + HVX） | [b13023](https://github.com/ggml-org/llama.cpp/commit/b13023) |
| **Vulkan / AMD RDNA3/4** | 视觉编码器 matmul 内核扩展支持新的 head-width 除数 | [#33800](https://github.com/ggml-org/llama.cpp/commit/b13017) |
| **Intel SVE** | 为 Q5_K×8 重打包 gemv 添加了 256-bit SVE + I8MM 路径 | [#31736](https://github.com/ggml-org/llama.cpp/commit/b13018) |
| **FreeTPU** | 新增 `ggml-freetpu` 加速器后端（F32 MUL_MAT，仅支持 v0.2.0 libfreetpu） | [#33715](https://github.com/ggml-org/llama.cpp/pull/33715) |
| **IQ3_S** | 现使用 plain imatrix 权重（无 magnitude 项）以获得更好的 KL 散度 | [#33852](https://github.com/ggml-org/llama.cpp/pull/33852) |

---

## 4. 性能与优化

| 后端 | 优化 | 影响 | PR/Commit |
|---------|-------------|--------|-----------|
| **Vulkan** | Top-K MoE 专家选择：编译期边界使 `probs[]` 保留在寄存器中，消除每次迭代的有效性检查 | 寄存器 vs. 本地内存溢出 | [#33170](https://github.com/ggml-org/llama.cpp/pull/33170) |
| **CUDA** | F8_E4M3 权重的 few-row MMQ（Ada 和 Ampere） | 低 batch 下 int4/fp8 吞吐提升 | [#33584](https://github.com/ggml-org/llama.cpp/commit/b13007) |
| **Vulkan / RDNA3** | 将 magic bias 累加重构回仅 wave64（之前应用于所有 RDNA3 设备） | RDNA3.5 上提示处理速度提升约 9% | [#33651](https://github.com/ggml-org/llama.cpp/pull/33651) |
| **HIP/ROCm** | 使用 8 MiB 暂存缓冲区进行分阶段上传，避免大模型加载时过度分配固定内存 | 大幅降低 mmap 权重加载时的 OOM 风险 | [#33482](https://github.com/ggml-org/llama.cpp/pull/33482) |
| **Qwen4Exp MTP** | `nextn.hnorm` 现对完整 `hc*n_embd` 宽度应用；`eh_proj` fuse 为跨所有 stream 和 token 的单一 matmul | 减少投机解码中的归一化开销 | [#33778](https://github.com/ggml-org/llama.cpp/commit/b13005), [#33702](https://github.com/ggml-org/llama.cpp/commit/b13004) |
| **CUDA / Volta** | Sparse FlashAttention（`n_kv_max` 路径用于 DSA 层）现已启用 Volta | 消除 V100 GPU 上的 dense KV-cache 回退 | [#33848](https://github.com/ggml-org/llama.cpp/pull/33848) |
| **MoE Cache** | 上传专家的流水线式直接 I/O 读取；用更细粒度的流水线替代 512 MiB 暂存区 | 大型专家 MoE 模型的 I/O 停顿减少 | [#33698](https://github.com/ggml-org/llama.cpp/pull/33698) |

---

## 5. 稳定性与回归

| 严重性 | 问题 | 状态 | 临时方案 / 修复 |
|----------|-------|--------|------------------|
| 🔴 **严重** | **#33673** — Qwen4-35B-A3B（`qwen4exp`）上 `draft-mtp` depth ≥ 2 时 CUDA 非法内存访问，MTP replay 路径 | **OPEN**，2026-12-04 报告 | 无；在该模型上避免 depth ≥ 2 |
| 🔴 **严重** | **#25618** — 目标模型量化时投机解码（draft-mtp / draft-dspark）产生与普通推理不同的贪心输出（Q4_K_M），但与 bf16 目标一致 | **OPEN**，44 条评论，积极调查中 | 如需确定性投机解码输出，使用 bf16 目标 |
| 🟠 **高** | **#29811** — Qwen 3.8 Flash + MTP 启动时 assert | **OPEN**，22 条评论 | — |
| 🟠 **高** | **#24055** — 混合/循环模型上上下文检查点始终失效 | **OPEN**，22 条评论 | — |
| 🟡 **中等** | **#28158** — Vulkan AMD gfx1150 上 DFlash/MTP 发出越界 token（`n_vocab`） | **CLOSED** | 已在之前 commit 中修复 |
| 🟡 **中等** | **#30794** — RPC：两个 RPC worker 场景下长提示后 DeepSeek V4 输出退化为重复 token | **CLOSED** | 已修复 |
| 🟡 **中等** | **#33263** — Vulkan：Gemma 4 `ffn_down_exps` 自 #28898 以回退到 CPU（慢 50–70%） | **CLOSED** | 已修复 |

---

## 6. 对应用开发者的意义

1. **Qwen4Exp 推理正在快速成熟。** MTP 归一化修复和 eh_proj fuse 在同一 24 小时内完成，表明对投机解码流水线的集中优化。正在运行 Qwen4-35B-A3B + MTP 的用户，一旦这些 commit 进入 release 版本，将看到可观的延迟改善。

2. **在 Qwen4-35B-A3B + CUDA 上避免使用 `draft-mtp depth ≥ 2`。** 在 #33673 解决之前，非法内存访问将导致崩溃。Depth=1 已验证可用。

3. **AMD RDNA3/4 上的 Vulkan 用户** 应能看到视觉编码器吞吐改善，以及 magic-bias 重构（#33651）带来的约 9% 提示处理加速，请拉取最新 master。

4. **HIP/ROCm 部署** 受益于分阶段上传修复（#33482）—— 之前因固定内存过度分配而导致 OOM 的大型模型加载现在应能可靠完成。

5. **FreeTPU 后端仍为实验性**（`ggml-freetpu`，仅支持 F32 MUL_MAT）。请勿将其用于生产工作负载；量化支持尚待实现。

6. **投机解码 + 量化的相互作用**（#25618）仍是一个悬而未决的正确性问题。如果需要确定性输出，在问题解决前请使用 bf16 目标而非 Q4_K_M。

---

*数据来源：`ggml-org/llama.cpp` GitHub 数据 — 2026-12-06*

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

<think>The user wants me to translate an English technical report about Ollama into Simplified Chinese. I need to follow specific rules:

1. Output ONLY the translation, no preamble or explanation
2. Preserve Markdown structure exactly
3. Keep URLs, version tags, issue numbers, etc. verbatim
4. Keep project names, repository slugs in original form
5. Use natural technical Chinese register

Let me translate section by section carefully.

**Title:** Ollama Digest — 2026-12-06

**Section 1: Today's Highlights**
Ollama cut **v0.40.22** (from rc0), landing Qwen4's reasoning effort levels and a Metal-side speedup for Inkling 2 Mini. The most urgent active theme in the issue tracker is **VRAM accounting correctness**: a cluster of bugs causes multi-GPU scheduling errors, hybrid-model KV-cache over-prediction (4–8×), and environment variables like `OLLAMA_GPU_OVERHEAD` silently failing to reach the llama-server backend. A critical ROCm cross-request state leak on Strix Halo (gfx1151) also remains open, with the same symptom appearing in qwen3.5-family hybrid GDN models.

Let me translate this:
- "cut" → 发布
- "landing" → 带来了
- "reasoning effort levels" → 推理努力级别
- "Metal-side speedup" → Metal 端加速
- "the most urgent active theme" → 当前最紧迫的活跃主题
- "VRAM accounting correctness" → VRAM 记账准确性
- "a cluster of bugs" → 一系列 bug


- "multi-GPU scheduling errors" → 多 GPU 调度错误
- "KV-cache over-prediction" → KV 缓存过预估
- "environment variables" → 环境变量
- "silently failing" → 静默失效
- "cross-request state leak" → 跨请求状态泄漏
- "critical" → 严重的
- "symptom" → 症状

**Section 2: Releases & Breaking Changes**

Let me work through the table and notes:

- "Version" → 版本
- "Change Summary" → 变更摘要
- "PR / Issue" → PR / Issue
- "v0.40.22" → v0.40.22 (keep as-is)
- "Qwen4 reasoning effort level advertising" → Qwen4 推理努力级别宣传
- "Inkling 2 Mini speed-up on Metal" → Inkling 2 Mini 在 Metal 上加速
- "MLX runner now persists inactive conversation caches" → MLX runner 现在会持久化非活跃对话缓存
- "embeddinggemma:latest regression" → embeddinggemma:latest 回归问题

Now I'm identifying the core issue: after upgrading from 0.40.13 to 0.40.19, the model fails to load because of a tensor count mismatch—it expects 316 tensors but only finds 314. This causes an HTTP 500 error on every `/api/embed` call. The migration path is to downgrade to 0.40.13 if you're relying on embeddinggemma for embeddings, since the fix hasn't been merged yet.

**Section 3: New Model & Hardware Support**

Looking at the support matrix across different models and hardware platforms. Qwen4 has shipped reasoning effort levels, and Inkling 2 Mini got speedups on Metal. However, there are critical issues: ROCm on Strix Halo has KV state bleeding between requests, wrong outputs when prompts exceed ~4k tokens, and MLX runner problems with inkling-2-mini where the prompt cache never reuses cached entries and `think=false` leaks hidden tokens into output. Qwen3-Embedding is also missing NFC normalization, which causes different embeddings for inputs outside Unicode NFC.

**Section 4: Performance & Optimization**

The MLX runner now persists inactive conversation checkpoints to SSD to reduce cold-start latency on Apple Silicon. There's also a fix for stuck-runner leaks where `Process.Kill()` now properly terminates the entire process tree instead of just the direct child.

**Section 5: Stability & Regressions**

Several critical bugs are being addressed: ROCm KV state bleeds on Strix Halo causing request contamination, wrong outputs above 4k tokens, and Qwen3.5-family GDN state leaks that expose prior-prompt text on warm runners. CUDA illegal memory access crashes are being fixed on DGX Spark during large prefill with head-size-256 models.

**Section 6: What This Means for Application Developers**

The guidance is to avoid ROCm + Strix Halo for multi-user or agentic workloads until the KV state bleed is fixed.

Multi-GPU VRAM scheduling is unreliable in the current release candidate, so I'm recommending downgrade for embeddinggemma deployments and careful regression testing for MLX runner improvements on Apple Silicon. CUDA illegal memory access on GB10 hardware needs monitoring, and CLI image-path parsing fixes are being tracked.

The translation needs careful attention to preserve natural technical Chinese while maintaining all markdown structure, URLs, and issue numbers exactly as they appear. I'm working through the digest section by section, keeping the technical terminology consistent and ensuring the tone matches Chinese developer documentation standards.
</think>


## Ollama 速报 — 2026-12-06

---

### 1. 今日要点

Ollama 发布了 **v0.40.22**（从 rc0 升入正式版），带来了 Qwen4 的推理努力级别支持，以及 Inkling 2 Mini 在 Metal 上的加速。Issue 追踪区当前最紧迫的主题是 **VRAM 记账准确性**：一系列 bug 导致多 GPU 调度错误、混合模型 KV 缓存过预估（4–8 倍），以及 `OLLAMA_GPU_OVERHEAD` 等环境变量静默失效、无法传入 llama-server 后端。Strix Halo（gfx1151）上存在一个严重的 ROCm 跨请求状态泄漏问题，目前仍未修复，同样的症状也出现在 qwen3.5 系列混合 GDN 模型中。

---

### 2. 版本变更与破坏性变化

| 版本 | 变更摘要 | PR / Issue |
|---|---|---|
| **v0.40.22** | Qwen4 推理努力级别宣告；Inkling 2 Mini 在 Metal 上加速；MLX runner 现已持久化非活跃对话缓存（PR #19745） | [#20178][pr-20178] [#20127][pr-20127] |
| **embeddinggemma:latest** **回归** | 从 0.40.13 升级到 0.40.19 后，模型加载失败：`wrong number of tensors; expected 316, got 314`。每次 `/api/embed` 调用均返回 HTTP 500。 | [#20129][iss-20129] |

> **迁移注意：** 如您依赖 `embeddinggemma` 做嵌入，请回退至 0.40.13。修复补丁尚未合并。

---

### 3. 新模型与硬件支持

| 领域 | 详情 | 状态 |
|---|---|---|
| **Qwen4** | 通过 renderers 宣告推理努力级别 | 已在 v0.40.22 发布 |
| **Inkling 2 Mini** | 在 Metal（MLX runner）上实现加速，PR #20127 | 已在 v0.40.22 发布 |
| **ROCm / Strix Halo (gfx1151)** | KV 状态跨顺序请求泄漏（请求 N 的响应中混入请求 N−1 的内容） | **未解决 bug** — [#17847][iss-17847], [#18528][iss-18528] |
| **ROCm / Strix Halo** | 超过约 4k token 的提示词输出错误（同一机器上 Vulkan 和 CPU 均正常） | **未解决 bug** — [#17895][iss-17895] |
| **MLX / inkling-2-mini** | 提示词缓存从不复用；`think=false` 导致隐藏 token 泄漏到输出中 | **未解决 bug** — [#20209][iss-20209] |
| **Qwen3-Embedding** | 缺少 NFC 归一化——不在 Unicode NFC 范围内的输入会生成不同的嵌入（孟加拉语、印地语、旁遮普语、带变音符号的拉丁字母受影响） | **未解决 bug** — [#20191][iss-20191] |

---

### 4. 性能与优化

| 类别 | 详情 | PR / Issue |
|---|---|---|
| **MLX 缓存持久化** | 非活跃对话检查点现已持久化至 SSD，降低 Apple Silicon 冷启动延迟 | [PR #19745][pr-19745]（已合并） |
| **MLX runner 终止修复** | 修复了 stuck-runner 泄漏：`Process.Kill()` 现在终止整个进程树，而非仅终止直接子进程 | [#20197][pr-20197] → [#20207][pr-20207] |
| **VRAM 记账（多 GPU）** | 多 GPU 调度器读取 discovery 设备名（如 `CUDA1`），而 llama-server 日志中的映射键名不同（如 `CUDA0`），导致 evicted 容量计算错误 | [#18349][iss-18349]；修复见 [#20189][pr-20189] |
| **VRAM 预估（混合模型）** | `PredictServerVRAM` 对循环/SSM-block 架构（Qwen3.5/3.8、Qwen3-Next）的 KV 缓存过预估 4–8 倍；未读取 `OLLAMA_KV_CACHE_TYPE` | [#19463][iss-19463]；修复进行中，见 [#20190][pr-20190] |
| **`OLLAMA_GPU_OVERHEAD` → llama-server** | 该环境变量从未到达 llama-server 的 `--fit` 步骤，导致层放置逻辑完全忽略它 | [#18679][iss-18679]；修复见 [#20190][pr-20190] |
| **iGPU 显存上限** | `availableMemoryForGPU` / `availableMemoryForLoad` 将 iGPU 限制在空闲系统 RAM 以内，即使独立 iGPU 有专用 VRAM 也如此 | [#19670][pr-19670]（未解决） |
| **默认 `--fit` 目标值** | 1024 MiB 空闲 VRAM 目标 = 4 GB 显存的 25%，导致明明可以全量放入 VRAM 的模型被迫将层溢出到 CPU（慢 1.6 倍） | [#20114][iss-20114] |
| **cuBLAS 累积精度（Qwen2-VL）** | 强制 fp32 累积以修复 DGX Spark 上的确定性乱码解码（`'?'×31`）| [#18070][pr-18070]（未解决） |

---

### 5. 稳定性与回归问题

**🔴 严重 — 状态/正确性泄漏**

| Bug | 描述 | 严重级别 | 修复 PR |
|---|---|---|---|
| ROCm KV 状态泄漏 | Strix Halo（gfx1151）上，请求 N 的响应中混入请求 N−1 的内容 | **严重** | — |
| ROCm 4k+ token 输出错误 | 长提示词在 gfx1151 上产生错误的模型输出；Vulkan/CPU 正常 | **严重** | — |
| Qwen3.5 系列 GDN 状态泄漏 | 混合 GDN 模型（qwen3.6:35b-a3b、qwen3.8:27b）在温热 ROCm runner 上泄漏上一轮提示词文本 | **严重** | — |
| CUDA 非法内存访问 | GB10（DGX Spark）在使用 head-size-256 模型（qwen3-coder-next:q4_K_M）进行大批量 prefill 时必然崩溃 | **严重** | — |

**🟠 高危 — 内存/调度**

| Bug | 描述 | 严重级别 | 修复 PR |
|---|---|---|---|
| VRAM 预估过估 4–8 倍 | 混合模型（循环/SSM）即使设置了 `keep_alive=-1` 也被提前 evicted | 高 | [#20190][pr-20190] |
| 多 GPU 记账键名不匹配 | 设备名键名错误导致已加载模型被提前 evicted | 高 | [#20189][pr-20189] |
| `OLLAMA_GPU_OVERHEAD` 被忽略 | llama-server 层放置逻辑忽略该环境变量 | 高 | [#20190][pr-20190] |
| qwen3.8:27b-mtp_q8 VRAM 回归 | 升级到 0.40.2 后 VRAM 从 51 GB 跳至 127 GB（回退后恢复） | 高 | — |
| embeddinggemma 张量数量错误 | 0.40.19 破坏了加载流程，张量数量不匹配（期望 316，实际 314） | 高 | — |
| 模型被分散到小显存 GPU | Gemma 4 31b 被分配到 3090+4060 组合，即使仅 3090 就完全放得下 | 中 | — |

**🟡 中等 — 平台/体验**

| Bug | 描述 | 严重级别 | 修复 PR |
|---|---|---|---|
| Windows CUDA 发现崩溃 | `ggml-cuda.dll` 在 RTX 4060 Laptop GPU 发现阶段以 `0xc0000005` 崩溃 | 中 | — |
| Windows 阻止睡眠失效 | Ollama server 在运行期间无法阻止 Windows 进入睡眠 | 中 | [#20203][pr-20203] |
| Qwen4 横向图片误读 | MLX 和 GGUF runner 均误读宽大于高的图片；正方形/纵向正常 | 中 | — |
| inkling-2-mini 提示词缓存泄漏 | MLX 上 `think=false` 导致隐藏 token 泄漏到输出 | 中 | — |
| 模型输出未转义 | 模型输出中的原始 `<` / `>` 导致 API 响应中出现 XML 语法错误 | 低 | — |

---

### 6. 对应用开发者的影响

1. **在多用户/代理类工作负载中避免使用 ROCm + Strix Halo（gfx1151）。** 跨请求 KV 状态泄漏是数据机密性问题——温热 runner 上的响应会被先前请求污染。在修复上线前，请在请求之间轮转 runner，或回退到 Vulkan/CPU。

2. **当前 RC 版本的多 GPU VRAM 调度不可靠。** 如您在多 GPU 环境（尤其是 3090+4060 这样的异构组合）中运行，请注意 `OLLAMA_GPU_OVERHEAD` 被静默忽略、`--fit` 目标在小显存显卡上过于保守，以及设备名不匹配可能导致调度器过早 evict 已加载模型。请密切关注 `ollama ps` 的输出。

3. **`embeddinggemma` 部署请回退至 0.40.13。** v0.40.19 的回归导致所有 `/api/embed` 调用返回 500。请关注 [#20129][iss-20129] 跟踪修复进展。

4. **MLX runner 改进正在落地，但尚未稳定。** 新增的对话缓存持久化降低了冷启动延迟，但 inkling-2-mini 的提示词缓存不复用和隐藏 token 泄漏等当前 open bugs 表明，在生产级 Apple Silicon 部署之前需要对 MLX runner 进行充分的回归测试。

5. **关注 GB10（DGX Spark）上的 CUDA 非法内存访问。** 如您正在评估 Blackwell 硬件，针对 head-size-256 模型（如 qwen3-coder-next）进行大批量 prefill 会必然崩溃。请关注 [#17596][iss-17596]。

6. **CLI 图片路径解析正在修复**（[#20202][pr-20202]）——如果您的流水线涉及拖拽文件名含空格或特殊字符的图片文件进入 CLI，已识别出相关回归，修复补丁已开放。

---

*数据来源于 github.com/ollama/ollama，截至 2026-12-06。PR 链接均指向 `ollama/ollama` 仓库。*

[pr-20178]: https://github.com/ollama/ollama/pull/20178
[pr-20127]: https://github.com/ollama/ollama/pull/20127
[pr-19745]: https://github.com/ollama/ollama/pull/19745
[pr-20197]: https://github.com/ollama/ollama/pull/20197
[pr-20207]: https://github.com/ollama/ollama/pull/20207
[pr-20189]: https://github.com/ollama/ollama/pull/20189
[pr-20190]: https://github.com/ollama/ollama/pull/20190
[pr-19670]: https://github.com/ollama/ollama/pull/19670
[pr-18070]: https://github.com/ollama/ollama/pull/18070
[pr-20203]: https://github.com/ollama/ollama/pull/20203
[pr-20202]: https://github.com/ollama/ollama/pull/20202
[iss-20129]: https://github.com/ollama/ollama/issues/20129
[iss-17847]: https://github.com/ollama/ollama/issues/17847
[iss-18528]: https://github.com/ollama/ollama/issues/18528
[iss-17895]: https://github.com/ollama/ollama/issues/17895
[iss-20191]: https://github.com/ollama/ollama/issues/20191
[iss-19463]: https://github.com/ollama/ollama/issues/19463
[iss-18679]: https://github.com/ollama/ollama/issues/18679
[iss-20114]: https://github.com/ollama/ollama/issues/20114
[iss-17596]: https://github.com/ollama/ollama/issues/17596
[iss-18349]: https://github.com/ollama/ollama/issues/18349
[iss-20209]: https://github.com/ollama/ollama/issues/20209

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

<think>The user wants me to translate a GitHub daily digest for LiteLLM from English to Simplified Chinese. Let me go through it carefully and translate it naturally while preserving all formatting.

Key things to remember:
- Output ONLY the translation, no preamble or explanation
- Preserve Markdown structure exactly
- Keep URLs, version tags, issue numbers, etc. as-is
- Use natural technical Chinese register

Let me translate section by section:

Title: "LiteLLM Daily Digest — 2026-12-06" → "LiteLLM 每日简报 — 2026-12-06"

Section 1: Today's Highlights
- LiteLLM 今日开发重点集中在两个方向...
- "drop_params=True" should stay as-is
- "Retry-After" headers stay as-is
- "CancelledError" stays as-is

Section 2: Releases & Breaking Changes
- "LTS" stays as-is
- "cosign" stays as-is
- "SLSA provenance" could stay or translate
- "OIDC" stays as-is
- "dev" stays as-is
- The Docker image reference stays as-is

Section 3: New Model & Hardware Support
- "OutrCore" stays as-is
- "OpenAI-compatible" stays
- Context/token limits keep as numbers
- "$0.05/1M input" format stays

Section 4: Performance & Optimization
- "thundering-herd" - translate to Chinese idiom
- "SSE parser" stays
- "OutrCore" stays
- "event:name" stays

Section 5: Stability & Regressions
- Keep all emoji and status indicators
- Keep issue numbers and PR numbers
- Translate descriptions naturally

Section 6: What This Means for Application Developers
- Translate naturally
- Keep code/config values as-is
- Translate the narrative explanation

Let me go through this carefully...
</think>


# LiteLLM 每日简报 — 2026-12-06

---

## 1. 今日要点

LiteLLM 今日开发工作集中在两个方向。其一，针对 **gradient_ai**（DigitalOcean 无服务器推理）新报了数个 issue，表明该供应商集成在实际生产场景中完全不可用——它拒绝 `tools`/`tool_choice` 参数，甚至在底层 HTTP 客户端层也处理不了 `max_retries`。其二，团队正在加强代理的流式输出和错误传播路径：一条 PR 确保 `Retry-After` 响应头在从 guardrail/限流器的 HTTP 异常转换为 OpenAI 错误格式时不会丢失，另一条则确保 `CancelledError` 分支仍能为非流式调用写入失败日志。

---

## 2. 版本发布与破坏性变更

| 版本 | 通道 | 说明 |
|---|---|---|
| `v1.114.0-dev.2` | dev | Docker 镜像现已内置 **cosign 签名校验**（通过 GitHub Actions OIDC 实现 SLSA 溯源）。拉取方式：`ghcr.io/berriai/litellm:v1.114.0-dev.2`，验证方法见发布说明。 |
| `v1.108.26` | **LTS** | 最新长期支持补丁。`lts` 标签始终指向此版本；拉取 `ghcr.io/berriai/litellm:lts` 以锁定 LTS 版本。 |

今日无废弃通知或配置 schema 变更。

---

## 3. 新模型与硬件支持

- **OutrCore** — LiteLLM 现已内置 OutrCore OpenAI 兼容端点（`outrcore/qwen/qwen3.8-27b`）的定价和上下文窗口信息。上下文长度：262,144 输入 / 131,072 输出 tokens；定价：$0.05/百万输入，$0.012/百万缓存读取，$1.25/百万输出。  
  PR [#56609](https://github.com/BerriAI/litellm/pull/56609)

今日无 CUDA/ROCm/Metal 相关变更。

---

## 4. 性能与优化

| 变更 | 影响 | PR / Issue |
|---|---|---|
| **Spend 投递并发上限设为每表 2 个批次** | 当多个代理 Pod 共享同一个 Postgres 数据库时，并发 spend 写入曾无上限，可能在数据库层面造成饱和。已将该修复回推至 stable 分支，通过限制并行度防止扩容时的数据库写风暴。 | [#56511](https://github.com/BerriAI/litellm/pull/56511) |
| **流式 SSE 解析器现在接受 `event:name` 格式（冒号后无空格）** | 部分供应商发出的 SSE 行采用紧凑格式（`event:name` 而非 `event: name`），导致在存在重试或降级的情况下 `/v1/messages` 流式传输静默失败，整个响应在末尾一次性吐出。 | [#56487](https://github.com/BerriAI/litellm/pull/56487) |
| **OutrCore 定价元数据** | 现在开箱即用即可对 OutrCore 进行 token 计数和成本追踪，无需手动覆盖价格。 | [#56609](https://github.com/BerriAI/litellm/pull/56609) |

---

## 5. 稳定性与回归

### 🔴 高严重性

| Issue | 描述 | 状态 | 修复 PR |
|---|---|---|---|
| [#56585](https://github.com/BerriAI/litellm/issues/56585) | **gradient_ai 拒绝 `tools`、`tool_choice` 等参数** — 每次工具调用请求都抛出 `UnsupportedParamsError`。`drop_params=True` 会静默剥离 tools，导致调用方完全感知不到失败。 | **待处理** | — |
| [#56582](https://github.com/BerriAI/litellm/issues/56582) | **gradient_ai 对 `max_retries` 参数报错** — 即便裸 completions 请求也返回 HTTP 400，原因是底层 HTTP 客户端将参数透传至 DigitalOcean API，后者直接拒绝。 | **待处理** | — |
| [#56500](https://github.com/BerriAI/litellm/issues/56500) | **nvidia_nim 在回放时转发 `thinking_blocks` 导致 NVIDIA 返回 422** — Claude Code 多轮循环中，一旦模型在同一轮次发出 `thinking` 和工具调用，LiteLLM 会将签名后的 thinking block 保留在 assistant 轮次中，导致重放请求被拒绝。 | **待处理** | — |
| [#56426](https://github.com/BerriAI/litellm/issues/56426) | **DashScope 异步任务状态轮询在 Wan 2.7 和 Wan 3.0 上失效** — 错误的 `X-DashScope-Async` 请求头导致任务状态查询失败，视频生成进度追踪随之中断。 | **待处理** | — |

### 🟡 中等严重性

| Issue | 描述 | 状态 | 修复 PR |
|---|---|---|---|
| [#53345](https://github.com/BerriAI/litellm/issues/53345) | **Gemini → Anthropic 翻译丢失并行的 `functionCall` 部分并重复 tool result ID** — 包含两个 `functionCall` 部分的请求在调用同一函数时，部分调用会被丢弃，在 Bedrock/Vertex 上生成格式错误的 `tool_result` ID。 | **待处理** | — |
| [#30772](https://github.com/BerriAI/litellm/issues/30772) | **`POST /config/reload` 在 `litellm-database:main-stable` 镜像上返回 404** — 数据库模式代理变体似乎缺少该端点。 | **待处理**（积压已久） | — |
| [#39547](https://github.com/BerriAI/litellm/issues/39547) | **ECS 分裂部署：通过 `/model/new` 添加的模型永远无法到达 gateway-only 进程** — `STORE_MODEL_IN_DB=true` 仅在后端容器设置，导致 gateway 的内存版 `Router` 无法感知新增模型。 | **待处理**（积压已久） | — |
| [#56372](https://github.com/BerriAI/litellm/issues/56372) | **vLLM 流式 Chat Completions 丢失 per-request 性能指标** — 非流式模式下 `metrics` 对象被保留，但流式模式下被静默丢弃。 | **已关闭**（2026-12-05） | — |
| [#56437](https://github.com/BerriAI/litellm/issues/56437) | **Snowflake 流式输出上报的是 LiteLLM 的 token 估算值而非 Snowflake 实际用量** — 流式模式下 Snowflake Cortex（非 Claude 模型）的 spend 和预算追踪不准确。 | **已关闭**（2026-12-05） | — |

### 🟢 低严重性 / 已关闭

| Issue | 描述 | 状态 |
|---|---|---|
| [#56268](https://github.com/BerriAI/litellm/issues/56268) | **Vertex AI Claude 上的 Prompt Cache 利用率低于直接调用** — 缓存写入成功，但读取命中率不如等效的 Bedrock 调用。 | **已关闭** |
| [#50070](https://github.com/BerriAI/litellm/issues/50070) | **`/v1/messages` 对 Vertex Claude 在 `system`/`tools` 之前发送 `messages`**，导致多轮工具循环中 prompt 缓存失效。 | **已关闭** |
| [#56342](https://github.com/BerriAI/litellm/issues/56342) | **Mistral 直通端点阻止 Vibe 配额使用**（Mistral 12 月 1 日政策变更后）。 | **已关闭** |
| [#47687](https://github.com/BerriAI/litellm/issues/47687) | **Bedrock Claude 5 `json_schema` 模式且未开启 thinking 时返回空的 `content_filtered` 回复**（Opus/Sonnet 5.5）。 | **已关闭** |
| [#55522](https://github.com/BerriAI/litellm/issues/55522) | **`token_counter` 将 Gemini 的 thinking 签名计入 `tool_call_id`**，导致开启 `enable_pre_call_checks` 的合法请求被错误拒绝。 | **已关闭** |

---

## 6. 对应用开发者的影响

1. **当前请勿在生产环境的工具调用场景中使用 `gradient_ai`。** 该集成目前有两个相互独立的故障点（`tools` 参数拒绝和 HTTP 层的 `max_retries` 问题）。如果需要接入 DigitalOcean 无服务器推理，请关注 [#56582](https://github.com/BerriAI/litellm/issues/56582) 和 [#56585](https://github.com/BerriAI/litellm/issues/56585) 的修复进展；临时可将 `drop_params=True` 作为权宜之计，但需要注意 tools 会被静默移除。

2. **通过 `nvidia_nim` 代理的 Claude Code 多轮循环将在模型同时输出 `thinking` 和工具调用时失败**（[#56500](https://github.com/BerriAI/litellm/issues/56500)）。如果正通过 LiteLLM 将 Claude Code 代理到 NVIDIA NIM 端点，回放轮次将收到 422 错误。在修复上线前，请降级至非 thinking 模型或直接调用 NVIDIA API。

3. **Wan 2.7 和 Wan 3.0 的 DashScope 视频生成状态轮询已损坏**（[#56426](https://github.com/BerriAI/litellm/issues/56426)）。如果依赖异步视频任务状态追踪，header 不匹配会导致状态查询静默失败。可临时绕过 LiteLLM 的异步封装层直接轮询 DashScope API。

4. **ECS 多服务部署注意**：如果正在使用官方 Terraform 模块运行独立 gateway 和 backend 服务，通过 `/model/new` 新增的模型在 gateway 容器中不会生效，直至重启 gateway 或回推修复（[#39547](https://github.com/BerriAI/litellm/issues/39547)）。临时解决方案：将 `STORE_MODEL_IN_DB=true` 也配置到 gateway 容器上。

5. **建议升级至 `v1.108.26`（LTS）**。如果你的多 Pod Postgres 后端代理曾在扩容时出现数据库写入压力，spend 投递并发限制修复（[#56511](https://github.com/BerriAI/litellm/pull/56511)）将直接改善该问题。

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to:

1. Translate all the English text to Simplified Chinese
2. Preserve the Markdown structure exactly
3. Keep URLs, links, issue/PR references, version tags, etc. as-is
4. Use natural technical Chinese register

Let me go through the document section by section and translate it.

The digest is about Unsloth project on 2026-12-06.

Let me translate:

---

# Unsloth 日报 — 2026-12-06

## 1. 今日要点

Unsloth 开发重心放在 **Qwen4 (Qwen4-35B-A3B) 稳定性强化**：团队已将 KV cache 压缩到 q8_0 后再缩小上下文，并针对推理模型设置了每槽 32K 的下限，同时实现了以上下文优先的 Auto 规划，目标 262K tokens。与此同时，社区正积极申请新的推理引擎集成（Strata、Basalt、oMLX、Splash），而 ROCm 和 Windows 路径仍在持续暴露兼容性问题，需要持续补丁修复。

## 2. 发布与Breaking Changes

| 项目 | 详情 |
|------|---------|
| **无新版本** | 过去 24 小时内无正式版本发布。 |

**迁移说明：** 今日无相关说明。当前稳定版本为 Desktop v0.1.926-beta 和 Python 2026.12.3，用户无需变更。

---

## 3. 新模型与硬件支持

| 类别 | 项目 | Issue/PR | 状态 |
|----------|------|----------|--------|
| **架构** | `qwen4_moe` — `unsloth/Qwen4-35B-A3B-MLX-4bit` 的 MLX 运行时支持 | [#21543](https://github.com/unslothai/unsloth/issues/21543) | Open |
| **架构** | `qwen4_moe` — llama.cpp 打包集成（多个加载问题） | [#21397](https://github.com/unslothai/unsloth/issues/21397), [#21711](https://github.com/unslothai/unsloth/issues/21711) | Open |
| **后端** | AMD ROCm: `bnb_shim` 重复加载 `libamdhip64.so` 导致中止 | [#21763](https://github.com/unslothai/unsloth/issues/21763) | Open (12月6日) |
| **后端** | Qualcomm HTP NPU 加速 — 实现方案已存在，寻求贡献者 | [#21488](https://github.com/unslothai/unsloth/issues/21488) | Open |
| **推理引擎** | 原生 **Strata** 引擎集成，用于 AMD MoE 流式推理 | [#16626](https://github.com/unslothai/unsloth/issues/16626) | Open |

The community is actively exploring native inference engine integration for AMD MoE streaming, with a focus on Strata, Basalt, and Apple Silicon support. Qualcomm HTP NPU acceleration is also on the roadmap, with an existing implementation seeking additional contributors.

| **推理引擎** | macOS Apple Silicon 的 **oMLX** 和 **Splash** 支持 | [#21528](https://github.com/unslothai/unsloth/issues/21528) | Open |
| **推理引擎** | **Basalt** 引擎（Windows 平台）| [#21630](https://github.com/unslothai/unsloth/issues/21630) | Open |
| **优化器** | Dion3 (NorDion2) 优化器训练支持 | [#21628](https://github.com/unslothai/unsloth/issues/21628) | Open |
| **硬件** | XPU: Arc B390 (Xe3) 梯度检查点 → TDR → DEVICE_LOST | [#21552](https://github.com/unslothai/unsloth/issues/21552) | 已关闭（后续跟进中）|
| **硬件** | AMD Radeon 780M Vulkan 性能回退（更新后）| [#20518](https://github.com/unslothai/unsloth/issues/20518) | Open |

---

## 4. 性能与优化

### 已合并的 PR

| PR | 描述 | 指标 |
|----|-------------|--------|
| [#21723](https://github.com/unslothai/unsloth/pull/21723) | GGUF int8 LoRA base：将打包的 GGUF 块卸载到主机内存，同时以 int8 编码供训练使用 | **峰值 VRAM 降低 29%**（Qwen3-4B Q4_K_M）|
| [#21765](https://github.com/unslothai/unsloth/pull/21765) | bitsandbytes 4 位融合解码（GeForce sm_120 / RTX 5090，5–8 行）| **吞吐量提升 6.6%**（batch 8）|
| [#21762](https://github.com/unslothai/unsloth/pull/21762) | NVFP4 QAT：单次反向去量化 + 每张量单次 amax 读取 | **LoRA 步

我注意到这个性能优化报告涵盖了多个创新技术。团队正在探索更高效的模型压缩和推理策略，通过精细的内存管理和计算优化来提升性能。关键创新包括 GGUF int8 LoRA base、4位融合解码和 NVFP4 QAT，这些技术能显著降低计算开销。

The next thinking continues the performance optimization discussion by highlighting the reduction in memory copies during token processing and improvements in context management for large language models.

内存管理和模型优化技术持续演进。针对推理模型的 KV 缓存压缩和上下文预算管理取得重要进展，同时在 DDP 场景下恢复了半 Gram 加速性能。MoE 推理优化通过精准定位 Triton 内核，显著降低了不必要的预热开销。

NVFP4 QAT 和 bitsandbytes 技术为特定硬件平台带来了显著性能提升。RTX 5090 上的 LoRA 步骤性能提升超过 21%，QLoRA 推理工作负载在 batch 5-8 场景下吞吐量明显改善。这些优化对于大规模语言模型的部署具有重要意义。

Windows CUDA 上的 MoE 内存溢出管理得到改进，通过将数据固定在主机 RAM 避免了内存映射的半速回退问题。这为跨平台推理引擎的性能优化提供了新的解决方案。

系统存在多个关键和高度优先级的问题。主要挑战包括 AMD ROCm 路径完全阻塞、XPU 设备丢失风险，以及长时间对话场景下的完全预填充问题。这些问题严重影响推理系统的稳定性和性能。

时间变量和推理引擎加载失败是额外的高优先级问题。特别是在 AMD 平台和特定模型如 Qwen4 中，GPU 检测和内存分配存在持续性挑战。

性能回退和内存管理问题需要进一步调查。Windows 和大规模模型的自动内存映射策略仍存在技术瓶颈。

系统存在多个优先级较低的问题，包括文档格式误判和用户界面交互限制。这些问题虽然不紧急，但可能影响用户体验和开发流程。

Qwen4 MoE 架构在生产环境中仍面临多个独立报告证实的挑战。模型启动失败、GPU 检测异常和内存分割问题是当前主要风险点。建议开发团队预留额外验证时间，特别关注"寻找适配的 GPU 层分割"这一潜在挂起场景。

系统提示中的 `{{$time}}` 指令会导致推理缓存在运行时失效，强制每次都重新处理完整提示前缀。这一细节对依赖缓存推理性能的应用至关重要。

AMD 平台用户需谨慎处理 ROCm 相关变更。当前 `bnb_shim` 二次加载中止问题属于新发现且未修复，建议维持现有版本并密切监控后续补丁。

对于量化 GGUF 基底的 LoRA 微调场景，近期合并的内存优化方案显著降低了显存占用，为更大批量训练提供了可能性。

RTX 5090 用户可立即体验推理性能提升，特别是 QLoRA 工作负载在批次大小 5-8 场景下将获得实质性性能增益。

针对特定推理引擎，强烈建议积极与社区互动，反馈使用需求。社区对 Strata、Basalt、oMLX 和 Splash 等新引擎有明显需求，团队对这些高互动量的请求响应积极。

Windows CUDA 平台 MoE 推理性能将迎来优化。通过改进的主机内存溢出管理机制，可以有效规避半速回退问题，提升跨平台深度学习推理效率。

本报告基于 2026-12-06 GitHub 数据生成，所有问题和技术细节均指向 `github.com/unslothai/unsloth` 仓库。

关键翻译调整聚焦于精确技术术语和本地化表达：上下文压缩、内存溢出、推理引擎和预填充等核心概念在中文技术语境中需要准确对应。保留原始引用格式和 Markdown 结构，确保技术文档的准确性和一致性。
</think>


# Unsloth 日报 — 2026-12-06

## 1. 今日要点

Unsloth 开发重心放在 **Qwen4 (Qwen4-35B-A3B) 稳定性强化**：团队已将 KV cache 压缩到 q8_0 后再缩小上下文，并针对推理模型设置了每槽 32K 的下限，同时实现了以上下文优先的 Auto 规划，目标 262K tokens。与此同时，社区正积极申请新的推理引擎集成（Strata、Basalt、oMLX、Splash），而 ROCm 和 Windows 路径仍在持续暴露兼容性问题，需要持续补丁修复。

## 2. 发布与Breaking Changes

| 项目 | 详情 |
|------|---------|
| **无新版本** | 过去 24 小时内无正式版本发布。 |

**迁移说明：** 今日无相关说明。当前稳定版本为 Desktop v0.1.926-beta 和 Python 2026.12.3，用户无需变更。

---

## 3. 新模型与硬件支持

| 类别 | 项目 | Issue/PR | 状态 |
|----------|------|----------|--------|
| **架构** | `qwen4_moe` — `unsloth/Qwen4-35B-A3B-MLX-4bit` 的 MLX 运行时支持 | [#21543](https://github.com/unslothai/unsloth/issues/21543) | Open |
| **架构** | `qwen4_moe` — llama.cpp 打包集成（多个加载问题） | [#21397](https://github.com/unslothai/unsloth/issues/21397), [#21711](https://github.com/unslothai/unsloth/issues/21711) | Open |
| **后端** | AMD ROCm: `bnb_shim` 重复加载 `libamdhip64.so` 导致中止 | [#21763](https://github.com/unslothai/unsloth/issues/21763) | Open（12月6日）|
| **后端** | Qualcomm HTP NPU 加速 — 实现方案已存在，寻求贡献者 | [#21488](https://github.com/unslothai/unsloth/issues/21488) | Open |
| **推理引擎** | 原生 **Strata** 引擎集成，用于 AMD MoE 流式推理 | [#16626](https://github.com/unslothai/unsloth/issues/16626) ⭐ 18 👍 | Open |
| **推理引擎** | **Basalt** 引擎（Windows 平台）| [#21630](https://github.com/unslothai/unsloth/issues/21630) | Open |
| **推理引擎** | macOS Apple Silicon 的 **oMLX** 和 **Splash** | [#21528](https://github.com/unslothai/unsloth/issues/21528) | Open |
| **优化器** | Dion3（NorDion2）优化器训练支持 | [#21628](https://github.com/unslothai/unsloth/issues/21628) | Open |
| **硬件** | XPU: Arc B390（Xe3）梯度检查点 → TDR → DEVICE_LOST | [#21552](https://github.com/unslothai/unsloth/issues/21552) | 已关闭（后续跟进中）|
| **硬件** | AMD Radeon 780M Vulkan 性能回退（更新后）| [#20518](https://github.com/unslothai/unsloth/issues/20518) | Open |

---

## 4. 性能与优化

### 已合并的 PR

| PR | 描述 | 指标 |
|----|-------------|--------|
| [#21723](https://github.com/unslothai/unsloth/pull/21723) | GGUF int8 LoRA base：将打包的 GGUF 块卸载到主机内存，同时以 int8 编码供训练使用 | **峰值 VRAM 降低 29%**（Qwen3-4B Q4_K_M）|
| [#21765](https://github.com/unslothai/unsloth/pull/21765) | bitsandbytes 4 位融合解码（GeForce sm_120 / RTX 5090，5–8 行）| **吞吐量提升 6.6%**（batch 8）|
| [#21762](https://github.com/unslothai/unsloth/pull/21762) | NVFP4 QAT：单次反向去量化 + 每张量单次 amax 读取 | **LoRA 步进速度提升 21%** |
| [#21729](https://github.com/unslothai/unsloth/pull/21729) | Muon half-Gram：DDP 副本仅需一次同步并保留内核 | 恢复 L4/A100 在 DDP 下的 half-Gram 加速效果 |
| [#21722](https://github.com/unslothai/unsloth/pull/21722) | 通用解码图：将完整滑动窗口 K/V 写入实现为环形缓冲区 | 消除每 token 步两次完整窗口 K/V 拷贝 |
| [#21720](https://github.com/unslothai/unsloth/pull/21720) | Studio：在压缩上下文前将 KV cache 压缩到 q8_0；推理模型保留每槽 32K 下限 | 改善上下文预算管理 |
| [#21751](https://github.com/unslothai/unsloth/pull/21751) | Studio：当主机内存有剩余空间时，将溢出的 MoE 固定在 Windows CUDA 主机端 | 避免 Windows 下半速内存映射溢出 |

### 进行中（待合并的 PR）

| PR | 描述 | 目标 |
|----|-------------|--------|
| [#21759](https://github.com/unslothai/unsloth/pull/21759) | Qwen4 Auto：上下文优先规划，目标 262,144 tokens；溢出 ubatch 提升时遵循专家缓存空间 | Qwen4-35B-A3B |
| [#21761](https://github.com/unslothai/unsloth/pull/21761) | MoE 预热仅限 Triton MoE 内核位置（专家 LoRA 转换 dtype）| 减少不必要的预热开销 |
| [#21767](https://github.com/unslothai/unsloth/pull/21767) | Studio 后端 CI：序列化 INT8 CUTLASS 竞态时序测试 | 测试可靠性修复 |
| [#21758](https://github.com/unslothai/unsloth/pull/21758) | MiniMax-H3：当较长请求将其降级到 CPU 卸载时，取消编译驻留的 bf16 去噪器 | 内存管理 |
| [#21753](https://github.com/unslothai/unsloth/pull/21753) | vLLM 合并同步：携带 root/shared 持久缓冲区并跳过未更改的缓冲区 | Adapter 重加载正确性 |

---

## 5. 稳定性与回归问题

| 严重级别 | Issue | 描述 | 修复 PR |
|----------|-------|-------------|--------|
| 🔴 **Critical** | [#21763](https://github.com/unslothai/unsloth/issues/21763) | ROCm：`bnb_shim` 因重复加载 `libamdhip64.so` 而中止 — 完全阻断 AMD ROCm 路径 | — |
| 🔴 **Critical** | [#21552](https://github.com/unslothai/unsloth/issues/21552) | XPU Arc B390（Xe3）：梯度检查点触发 GPU 分页错误 → TDR → DEVICE_LOST | 已关闭；需要后续跟进 |
| 🟠 **High** | [#9037](https://github.com/unslothai/unsloth/issues/9037) | 长对话在模型重载后重新进行完整 prefill — KV 槽仅在空闲自动卸载时保存 | — |
| 🟠 **High** | [#21521](https://github.com/unslothai/unsloth/issues/21521) | 系统提示中的 `{{$time}}` 强制每次消息都重新处理完整提示（使 token 30 处的 KV cache 失效）| — |
| 🟠 **High** | [#21663](https://github.com/unslothai/unsloth/issues/21663) | `ik_llama.cpp` 引擎无法加载任何模型 — 未知参数错误 | — |
| 🟠 **High** | [#21554](https://github.com/unslothai/unsloth/issues/21554) | Qwen4 启动崩溃：AMD Ryzen AI 上显示"Your GPU not detected!" | — |
| 🟠 **High** | [#21711](https://github.com/unslothai/unsloth/issues/21711) | Qwen4 持续停在"Finding a GPU layer split that fits in memory" | — |
| 🟡 **Medium** | [#20518](https://github.com/unslothai/unsloth/issues/20518) | AMD Radeon 780M Vulkan：近期更新后出现严重性能回退 | — |
| 🟡 **Medium** | [#18805](https://github.com/unslothai/unsloth/issues/18805) | Windows Strix Halo：修复 carve-out 后 `host-shortfall` 检查仍强制使用 mmap | — |
| 🟡 **Medium** | [#21549](https://github.com/unslothai/unsloth/issues/21549) | Auto/mmap 导致 Unsloth 忽略 Qwen4-31B-A3B 的 RAM | — |
| 🟢 **Low** | [#21605](https://github.com/unslothai/unsloth/issues/21605) | 误报：带引号的 Python heredoc 内 dot 命令被拦截 | — |
| 🟢 **Low** | [#21169](https://github.com/unslothai/unsloth/issues/21169) | 错误提示在失焦时自动消失；不支持悬停暂停或复制 | — |

---

## 6. 对应用开发者的意义

### 可操作的要点

1. **Qwen4 MoE 在生产环境仍不够成熟。** 多份独立报告确认 Qwen4-35B-A3B 存在启动失败、GPU 检测异常和内存分割问题。如果你要部署该架构，请预留额外的验证时间，并监控是否出现"Finding a GPU layer split"卡住的情况。待 [#21759](https://github.com/unslothai/unsloth/pull/21759)（KV-stepping 和上下文优先 Auto）合并后，情况应会显著改善。

2. **避免在系统提示中使用 `{{$time}}`。** 该变量会导致 KV cache 无法复用，强制每次对话轮次都重新 prefill 完整前缀。如果你的应用依赖缓存前缀来降低延迟，请将时间相关变量从静态提示部分剥离。

3. **ROCm 用户需留意不稳定性。** `bnb_shim` 重复加载中止问题（[#21763](https://github.com/unslothai/unsloth/issues/21763)）刚刚报告，尚未修复。ROCm 环境建议保持当前版本并关注紧急补丁。

4. **GGUF int8 LoRA 训练显存现已大幅降低。** [#21723](https://github.com/unslothai/unsloth/pull/21723) 已合并，在 Qwen3-4B Q4_K_M 上峰值 VRAM 降低 29%。如果你在量化 GGUF base 上做 LoRA 微调，该变更已生效，可腾出空间增大 batch size。

5. **RTX 5090 用户立即受益。** bitsandbytes 4 位融合解码路径（[#21765](https://github.com/unslothai/unsloth/pull/21765)）已在 sm_120 上线，batch 5–8 时 QLoRA 推理吞吐量提升 6.6%，无需任何配置变更。

6. **新推理引擎已在路线图上。** 社区对 Strata（AMD MoE）、Basalt（Windows）、oMLX/Splash（macOS）的需求强烈。如果你的技术栈依赖特定引擎，建议在这些 issue 下表态优先级 — 团队对高 👍 数的请求响应积极。

7. **Windows MoE 内存管理已改善。** 固定主机 RAM 溢出逻辑（[#21751](https://github.com/unslothai/unsloth/pull/21751)）可防止 RAM 充足时仍使用半速内存映射回退。该 PR 合并后升级将实质改善 Windows CUDA 上的 MoE 解码吞吐。

---

*本日报基于 2026-12-06 的 GitHub 数据生成。所有 issue/PR 链接均指向 `github.com/unslothai/unsloth`。*

</details>

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*
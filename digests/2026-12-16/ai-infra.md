# AI 基础设施日报 2026-12-16

> 生成时间: 2026-12-15 16:11 UTC | 覆盖项目: 6 个

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## 横向对比

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to:

1. Translate all text content while preserving the Markdown structure
2. Keep all technical identifiers, URLs, version numbers, issue/PR numbers as-is
3. Use natural technical Chinese register
4. Output ONLY the translation, no preamble or explanation
5. No markdown fences around the output

Let me translate section by section carefully, maintaining all formatting.

Key things to translate:
- All prose text
- Table content (headers, cell content)
- List items
- Section headings
- Bold/italic text
- Horizontal rules

Things to keep as-is:
- URLs
- Version numbers (v0.40.23-rc0, b13159, etc.)
- Issue/PR numbers (#12345)
- Project names (llama.cpp, Ollama, etc.)
- Repository slugs
- API endpoints
- Code blocks
- Emoji
- Table formatting

Let me do this carefully.
</think>


# AI 基础设施生态系统动态 — 2026-12-16
## 跨项目对比报告

---

## 1. 生态系统总览

AI 推理技术栈正在经历一次收敛事件：四个主导层级（llama.cpp 作为标准运行时、Ollama 作为本地部署界面、LiteLLM 作为网关/抽象层、Unsloth 作为微调与快速推理工作室）同时在加固对 **Qwen4-35B-A3B** 和 **DeepSeek-V4.1-Flash-1214** 的支持，这标志着上述两个模型已成为当前生产级 MoE 部署的参考架构。所有四个项目的主要压力都集中在 **显存效率** 上——具体而言是 KV cache 容量规划、MoE 专家卸载层级，以及多卡 tensor-split 显存核算方面——其驱动因素是目前前沿 MoE 模型的上下文窗口已普遍达到 128K–1M， expert 层数达到 8–16 层。与此同时，一股次级正确性问题浪潮正沿着各硬件后端蔓延：Metal、SYCL、Vulkan 和 ROCm 均存在与上述模型架构相关的活跃回归问题，这表明投机解码、n-gram 草稿表和 IQ 量化三者的组合正在暴露各 GPU 厂商内核实现中的潜在边界问题。

---

## 2. 活跃度对比

| 指标 | llama.cpp | Ollama | LiteLLM | Unsloth |
|--------|-----------|--------|---------|---------|
| **Issues（总计 / 24h）** | 133 | ~50 | 133 | ~40 |
| **PRs（总计 / 24h）** | 50 | ~20 | 500+ | ~30 |
| **Releases（24h）** | 9 次提交打标签 | 1 个 RC（v0.40.23-rc0） | 2 个稳定版（v1.113.5、v1.112.7） | 1 个 beta（v0.1.935） |
| **回归 bug（开放中）** | 8 | 5 | 6 | 5 |
| **正确性回归** | CUDA 非法内存访问、SYCL MoE 崩溃、OpenCL 因果标记错误 | Tool+JSON 冲突、MLX 内存泄漏、显存过预估 | 100 万倍费用超额计费、Bedrock 流式断开 | Qwen4 输出乱码、nvfp4 scale 缺失 |
| **主要回归触发源** | llama.cpp upstream b13159+ | llama.cpp v0.1.933+ | v1.106+（tool 丢失）、v1.110+（超时） | llama.cpp 捆绑更新 |

**关键发现：** llama.cpp 是所有下游项目回归的触发源。llama.cpp 的单次更新（b13159，面向 Qwen4 的 KV cache 变更）同时引发了 Unsloth、Ollama 的回归，并可能波及 LiteLLM 的 OpenAI 兼容后端。这在生态系统中形成了一个单点脆弱性——基础设施团队应将每一次 llama.cpp 提交视为潜在的集成回归风险。

---

## 3. 模型支持竞速

| 模型 / 架构 | llama.cpp | Ollama | LiteLLM | Unsloth |
|---------------------|-----------|--------|---------|---------|
| **Qwen4-35B-A3B (qwen4exp)** | Staging（DFlash2 转换器 + 词表导出中，PR 中） | MLX Staging（Qwen4/Qwen3.8 flash-next PLE rows） | NVIDIA NIM 支持中（PR #58738） | **⚠️ 阻塞 — 输出乱码回归** |
| **DeepSeek-V4.1-Flash-1214** | 全面支持（提交链完整） | 原生支持 | Fireworks + Baseten 支持中（PR #58736、#58755） | **✅ 已发布 v0.1.935-beta** |
| **Qwen4-Moe (MLX)** | N/A | Staging | N/A | ❌ 暂未支持 |
| **Koi provider** | N/A | N/A | **✅ 刚刚添加（PR #58606）** | N/A |
| **Inkling-2-Mini** | N/A | N/A | N/A | ⚠️ 上下文回归 v0.1.934 |
| **Terminus-1 (1.7B)** | N/A | Feature request 开放中 | N/A | N/A |

**竞速结果：** DeepSeek-V4.1-Flash-1214 在发布后 24 小时内即获得全部四个项目的全面支持，Unsloth 的集成最为迅速，LiteLLM 则添加了 Fireworks 和 Baseten 的成本映射行。Qwen4-35B-A3B 是下一个争夺焦点——该模型的正确性 bug 当前正同时阻塞多个层级的生产级使用。

---

## 4. 性能前沿

四个项目的优化工作集中在四条明确的路线上：

**A. KV Cache 效率**（投入最大）
- llama.cpp：专家缓存共享（Unsloth 上下文 PR #23698）、MoE CPU 卸载（PR #33473）、磁盘级主机缓存层级（PR #33248）
- Ollama：内存 rejuvenation 端点（PR #20502），运行时堆内存压缩，无需重新加载
- Unsloth：KV step 专家缓存共享，优先于 0.75 fallback（PR #23698），显存受限 GPU 上 q8_0 KV 精度用于专家缓存
- LiteLLM：`encode/decode` 与 `token_counter` 的 token 编码对齐（PR #58797）

**B. 量化内核选型**（llama.cpp 驱动，向下层联）
- llama.cpp：Vulkan GCN 大型 MMQ tile 门控（PR #34365）、IQ1/IQ2 整数点积路由（PR #34096）、AMD GCN n-first 量化矩阵乘（b13304）
- Unsloth：同样受 llama.cpp 后端变更影响——RX 6800 XT 上速度从 49 t/s 降至 18 t/s 的回归与量化内核变更相关
- Ollama：MLX runner 改进，针对 Qwen4 IQ 处理

**C. 投机解码**（范围窄但关键）
- llama.cpp：DSpark 草稿采样器移除（b13334）、DFlash2 词表导出（PR #34791）、带索引偏置的 MMA flash attention（PR #33995）
- Ollama：Qwen4 状态隔离，用于并发投机请求（PR #20466）
- Unsloth：qwen4exp DFlash2 正确性 bug 是主要阻塞项

**D. 后端专用内核调优**
- CUDA：BF16 rope 融合（b13332）、HC_PRE 内联计算（b13302）、MUL_MAT_ID 连续平铺（PR #34805）、MoE 缓存 MMQ 启用（PR #34173）
- Metal：KV 行 gather 修复，针对非 16 对齐的 head size（b13335）
- Vulkan：AMD RDNA 标量 flash attention（PR #34153 中 1.76×–2.20× 加速）、IQ 量化路由（PR #34096）
- SYCL：BF16 批量 MUL_MAT 性能问题——回退到 oneDNN 按 slice 执行（~5 t/s vs ~65 t/s）
- ROCm：大型模型加载挂起（长期 issue #19482）

---

## 5. 层级定位

四个项目在推理技术栈中占据不同、且大部分不重叠的层级：

```
┌──────────────────────────────────────────────────────┐
│  LITE LLM — API 网关 / 多提供商抽象层                │  ← OpenAI 兼容，500+ PRs
├──────────────────────────────────────────────────────┤
│  OLLAMA — 本地部署 / Studio                          │  ← 用户侧，跨平台
├──────────────────────────────────────────────────────┤
│  UNSLOTH — 微调 + 快速推理工作室                     │  ← 训练+推理混合体
├──────────────────────────────────────────────────────┤
│  LLAMA.CPP — 标准运行时 / 推理引擎                   │  ← 硬件内核，基础层
└──────────────────────────────────────────────────────┘
```

**llama.cpp** 仍然是基础推理引擎。它掌控内核层——Metal shader、CUDA 融合、Vulkan 矩阵乘、SYCL GEMM、OpenCL 原子操作均在此定义。它是唯一一个只提供**纯运行时**、无服务器、无 API、无 UI 的项目。本报告中的所有其他项目均将其作为库依赖。

**Ollama** 将 llama.cpp（及其他后端）封装为对开发者友好的部署层。其价值在于模型仓库、服务器进程、`/v1/chat/completions` 端点以及 Studio UI。内存 rejuvenation 端点（PR #20502）和 runner 重用优化（PR #20438）是其主要差异化特性——两者都是影响生产长期运行服务器运维效率的功能。

**LiteLLM** 处于 API 网关层，在各提供商之间进行翻译（OpenAI、Azure、Bedrock、Vertex、Anthropic，以及新增的 Koi）。其 24 小时内 500+ 的 PR 数量反映了它作为集成枢纽的角色。此处最关键的风险是成本跟踪的正确性（100 万倍超额计费 bug）以及 tool-call 与结构化输出之间的互操作性正确性。

**Unsloth** 是本组中唯一同时拥有训练和推理能力的项目。微调工作流生成的 GGUF 模型被所有其他项目消费。其 v0.1.935-beta 的 composer 重构（包含 Assistants、多模型支持和 Telegram agent 集成）表明它正在向 AI 应用开发环境转型，而非单纯的推理引擎。

**依赖链：** Unsloth（微调）→ llama.cpp（运行时）→ Ollama（部署）/ LiteLLM（网关）→ 应用。

---

## 6. 趋势信号

### 给基础设施工程师

1. **MoE 专家管理是下一个显存瓶颈。** llama.cpp 和 Ollama 的多个独立 PR 都在解决 MoE CPU 卸载、磁盘级专家缓存和 KV-cache 专家共享问题。随着 100B+ 参数 MoE 模型成为默认生产架构，单卡固定显存预算将迫使应用层感知专家路由模式。团队应当对每个专家的 KV cache 消耗进行插桩，并在部署层验证其是否考虑了专家热点的显存差异。

2. **投机解码正在走向生产，但尚不稳定。** DFlash2、DSpark 和 MTP 草稿方案在 llama.cpp、Ollama 和 Unsloth 中分别处于不同的生产就绪状态。Qwen4-35B-A3B 上的正确性回归——从 token 1 开始的输出乱码、非法内存访问、草稿器静默丢弃——表明草稿架构、量化格式和 KV cache 管理之间的交互尚未被完全表征。在生产部署前，应将投机解码视为需要专项 QA 验证的功能。

3. **每一次 llama.cpp 提交都是整个技术栈的回归风险。** b13159（Qwen4 KV cache 变更）引发的级联回归同时影响了 Unsloth、Ollama，并可能波及 LiteLLM。在多层级运营的团队应考虑绑定到经过测试的 llama.cpp 发布标签而非跟踪 master，并为特定的模型 × 后端 × 量化组合建立集成测试套件。

4. **Intel GPU（SYCL/Vulkan/OpenCL）属于高风险后端。** 该生态在 Arc B580、Arc B570 和 PVC 上对 SYCL；在 Adreno 上对 OpenCL；在 RDNA1 上对 Vulkan 均存在活跃的正确性 bug。如果你的部署包含 Intel 独立显卡或集成显卡，预期吞吐会更低，并在信任结果之前先用已知的正确 CPU 基线对照验证 MoE 和 BF16 工作负载。

### 给应用开发者

5. **模型上下文长度协商需要防御性编码。** Ollama 的 `/v1/models` 端点对未加载模型不提供 `context_length`，而 LiteLLM 对未注册模型的 tool 定义默认会丢弃工具。自动从 API 响应中检测上下文限制或推断模型能力的应用，应当对已知模型硬编码预期上下文长度，或实现显式的功能发现机制。

6. **费用跟踪需要独立校验。** LiteLLM 100 万倍费用超额计费 bug（[#48398](https://github.com/BerriAI/litellm/issues/48398)）表明提供商报告的使用量费用并不总是以 USD 计价，也并不总是准确的。依据提供商报告成本进行自动预算或计费的应用，应使用本地 token 计数器与已发布的每 token 定价进行交叉验证。

7. **长期运行服务器需要周期性内存回收。** Ollama 的新 `/api/rejuvenate` 端点（PR #20502）和 llama.cpp 的分时调度器上下文分配（PR #31274）均针对持久推理进程中的内存碎片问题。对于 7×24 场景，应将周期性 rejuvenation 步骤集成到健康检查周期中。

8. **DeepSeek-V4.1-Flash-1214 的集成速度是生态系统响应能力的基准。** 该模型在一次发布周期内即获得了全部四个项目的全面支持——这是比以往任何模型都快的集成速度。应用开发者应将新开源权重模型"发布日"作为集成测试的触发点，而非等待单一项目的稳定版发布。

---

*跨项目分析综合了 2026-12-16 日 llama.cpp、Ollama、LiteLLM 和 Unsloth 的 GitHub 活动数据。所有链接均指向各项目仓库。*

---

## 各项目详细报告

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

⚠️ 摘要生成失败。

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

⚠️ 摘要生成失败。

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

<think>The user wants me to translate an English technical report (a daily digest for a GitHub project called llama.cpp) into Simplified Chinese. Let me translate this carefully, following all the rules:

1. Output ONLY the translation - no preamble, no explanation, no markdown fences around the whole output
2. Preserve the Markdown structure exactly: headings, tables, lists, blockquotes, bold/italic, horizontal rules, emoji
3. Keep URLs, link targets, code spans, code blocks, numbers and dates verbatim
4. Keep project names, repository slugs, usernames, version tags, file paths and API/config identifiers in their original form
5. Issue/PR references like #12345 and their link text stay as-is
6. Use natural technical Chinese, the register of a Chinese developer newsletter

Let me translate section by section:

**Title:**
# llama.cpp Daily Digest — 2026-12-16
→
# llama.cpp 每日简报 — 2026-12-16

**Section 1: Today's Highlights**
The llama.cpp project continues its rapid cadence with significant backend-specific fixes and optimizations. Metal receives a critical fix for KV row gather operations with non-16-byte-aligned head sizes (b13335), while CUDA and Vulkan both land fusion and kernel selection improvements targeting BF16 and quantized workloads. Notably, speculative decoding sees continued refinement with the removal of legacy draft sampler paths for Markov-context DSpark drafts (b13334), and Qwen4 DFlash2 support progresses through conversion tooling (PR #34791 stacked with #33695).

→
## 1. 今日要点

llama.cpp 项目保持快节奏开发节奏，多项后端专项修复和优化持续推进。Metal 迎来关键修复，解决 KV 行 gather 操作在头大小不以 16 字节对齐时的兼容性问题（b13335），CUDA 和 Vulkan 则在 BF16 及量化算子融合方面取得进展。值得特别关注的是，投机解码方向持续深耕：Markov 上下文 DSpark 草案中已移除遗留的 draft sampler 路径（b13334），Qwen4 DFlash2 支持也在推进中，相关转换工具链（PR #34791 与 #33695 联合审查）。

**Section 2: Releases & Breaking Changes**

表格需要保留格式，包括列对齐等。

b13334 和 b13333 分别涉及 DSpark 草案行为变更和 SYCL 后端的激活函数实现统一。RPC 端新增 `SUPPORTS_OP` 命令以优化单操作通信，避免图序列化开销。

迁移提醒指出，使用 Markov 上下文 DSpark 草案的应用在更新后应验证 `--spec-type draft-dspark` 的行为。

Qwen4 DFlash2 集成已进入后期阶段，词汇表导出修复（PR #34791）和 Qwen4-35B-A3B 支持（PR #33695）均已提交。硬件后端方面，Metal 修复了头大小不为 16 倍数时的 FA kv_rows gather 操作。

CUDA 在 rms_norm_mul_rope 中实现了 BF16 rope 与 F32 cast 的融合计算，Vulkan 针对 AMD RDNA 优化了标量 FLASH_ATTN_EXT（性能提升 1.76×–2.20×），SYCL 统一了激活函数的类型转换逻辑，OpenCL 则修复了因果推断中的 is_causal 推断问题。性能方面已落地的优化包括 AMD RDNA 非协作矩阵场景下的 Vulkan 标量 flash attention（提速 1.76×–2.20×）。

Vulkan 还针对 AMD GCN 优化了 n-first 量化矩阵乘法以加速 prompt 处理，CUDA 则通过 BF16 rope 融合减少了内核启动开销，并通过 HC_PRE 权重内联计算消除了额外的内核调度。正在审查的性能优化提案涵盖 Vulkan 的 AMD RDNA 标量 flash attention、CUDA 的 MMA FA 内核（Q-head 分组，9% 提速）以及 GCN 的大型 MMQ tile gating 等方向。

此外还在推进 IQ1/IQ2 量化路由、CUDA 的 MMQ tile 连续性优化、MoE 缓存的 MUL_MAT_ID 优化和小 K 场景的 K-quant mat-vec 处理。内存和调度层面则通过调度器上下文分时分配和 MoE 专家的磁盘缓存层来改进资源利用。

在稳定性方面发现了几个需要关注的问题：CUDA 上 Qwen4-35B-A3B 在 draft-mtp 深度大于等于 2 时出现非法内存访问，qwen4exp 在 406K token 提示词下自 b13159 以来出现精确召回率下降，SYCL iGPU 的 MoE 模型在 `/v1/completions` 接口的日志概率返回存在非确定性，oneDNN BF16 GEMM 计算结果不确定，Vulkan flash attention 在掩码 KV 单元格 V 为负数时输出偏差一个 fp16 单位。

此外，Intel Arc B580 上的 MoE 模型在 b13039 之后的版本中发生崩溃，Arc 的 BF16 批量矩阵乘法因回退到逐片 oneDNN GEMM 导致性能从约 65 t/s 降至约 5 t/s，Vulkan 在 32GB RAM / 64GB VRAM 配置下使用 CPU MoE 时崩溃，CUDA 在张量分割模式下出现堆栈溢出。

GLM5 的 DFlash 草案规范也会中止。

对于应用开发者，我需要提醒几个关键问题：MoE 模型在 SYCL 后端上的 `/v1/completions` 接口的日志概率结果具有非确定性；Qwen4-35B-A3B 在启用 draft-mtp 时需要确保构建版本不低于 b13077；AMD RDNA 上的 Vulkan 标量 flash attention 优化正处于审查阶段，建议在长上下文工作负载中评估其性能表现；CUDA 多 GPU 张量分割在 qwen4exp 上存在已知问题。

MoE 相关的专家缓存优化是当前开发的核心方向，包括主机和设备内存层级管理以及大规模专家池的 MMQ 启用。Qwen4 DFlash2 的上游合并即将完成，使用 Qwen4 投机解码的团队应密切关注转换工具链的进展。Intel GPU 生态系统的错误修复工作正在积极进行中。

几个正确性问题已针对 Arc B580、B570 和 PVC 进行了登记，在 Intel 硬件上部署前应在当前主分支上进行测试。

这份摘要基于 2026-12-16 的活动生成，所有链接均指向 ggml-org/llama.cpp 仓库。
</think>


# llama.cpp 每日简报 — 2026-12-16

## 1. 今日要点

llama.cpp 项目保持快节奏开发节奏，多项后端专项修复和优化持续推进。Metal 迎来关键修复，解决 KV 行 gather 操作在头大小不以 16 字节对齐时的兼容性问题（b13335），CUDA 和 Vulkan 则在 BF16 及量化算子融合方面取得进展。值得特别关注的是，投机解码方向持续深耕：Markov 上下文 DSpark 草案中已移除遗留的 draft sampler 路径（b13334），Qwen4 DFlash2 支持也在推进中，相关转换工具链（PR #34791 与 #33695 联合审查）。

## 2. 变更与破坏性变更

| Commit | 变更内容 | 影响范围 |
|--------|---------|----------|
| [b13334](https://github.com/ggml-org/llama.cpp/commit/b13334) | 移除 Markov 上下文 DSpark 草案的 draft sampler；保留 sampled DSpark 回读 | DSpark 模式下的投机解码行为变更 |
| [b13333](https://github.com/ggml-org/llama.cpp/commit/b13333) | SYCL：统一 sigmoid/hardsigmoid/silu/hardswish 转换逻辑，消除重复舍入 | 测试后端算子兼容性修复 |
| [b13331](https://github.com/ggml-org/llama.cpp/commit/b13331) | RPC：新增 `SUPPORTS_OP` 单算子命令，替代基于图的序列化方案 | RPC 后端效率提升 |

**迁移注意事项：** 使用 Markov 上下文 DSpark 草案的应用在更新后应验证 `--spec-type draft-dspark` 的行为。该变更移除了贪心投机路径的 draw chain。

## 3. 新模型与硬件支持

### Qwen4 DFlash2 集成（进行中）
- **[PR #34791](https://github.com/ggml-org/llama.cpp/pull/34791)** — 修复 Qwen4 DFlash draft 词汇表导出（仅限转换工具）
- **[PR #33695](https://github.com/ggml-org/llama.cpp/pull/33695)** — Qwen4-35B-A3B DFlash2 支持及转换路径（叠加于 #34791，目标是 `master` 分支）

### 硬件后端更新

| 后端 | Commit/PR | 变更内容 |
|------|-----------|----------|
| **Metal** | [b13335](https://github.com/ggml-org/llama.cpp/commit/b13335) | 修复头大小不以 16 为倍数时 FA kv_rows gather 的问题 |
| **CUDA** | [b13332](https://github.com/ggml-org/llama.cpp/commit/b13332) | 在 `rms_norm_mul_rope` 中融合 BF16 rope 与 F32 cast；新增 freq factors 测试覆盖 |
| **CUDA** | [b13302](https://github.com/ggml-org/llama.cpp/commit/b13302) | 在 `hc_pre` 内核内部计算 `hc_pre` 权重链（MUL→ADD→SIGMOID→SCALE，仅 F32） |
| **Vulkan** | [b13304](https://github.com/ggml-org/llama.cpp/commit/b13304) | AMD GCN n-first 量化 matmul，加速 prompt 处理 |
| **Vulkan** | [PR #34153](https://github.com/ggml-org/llama.cpp/pull/34153) | 为离散 AMD RDNA 优化标量 `FLASH_ATTN_EXT`（测试后端性能提升 1.76×–2.20×） |
| **SYCL** | [b13333](https://github.com/ggml-org/llama.cpp/commit/b13333) | 修复 test-backend-ops 中 sigmoid/hardsigmoid/silu/hardswish 实现 |
| **OpenCL** | [b13327](https://github.com/ggml-org/llama.cpp/commit/b13327) | 不再在 `ggml_cl_flash_attn_prefill_bin` 中推断 `is_causal` |

## 4. 性能与优化

### 已落地优化（已提交）

| 优化项 | 位置 | 预期收益 |
|--------|------|----------|
| **Vulkan 标量 flash attention** | AMD RDNA（非 coopmat） | Prompt 处理提速 1.76×–2.20× |
| **AMD GCN n-first 量化 matmul** | Vulkan | 量化模型 prompt 处理加速 |
| **BF16 rope 融合** | CUDA `rms_norm_mul_rope` | 减少内核启动开销，算子融合计算 |
| **HC_PRE 权重内联计算** | CUDA DSV4_HC_PRE | 消除权重链的独立内核调用 |

### 审查中 PR（性能关键）

| PR | 领域 | 描述 |
|----|------|------|
| **[#34153](https://github.com/ggml-org/llama.cpp/pull/34153)** | Vulkan | 离散 AMD RDNA GPU 标量 flash_attn 优化 |
| **[#33995](https://github.com/ggml-org/llama.cpp/pull/33995)** | CUDA | Turing+ 架构 Indexed Bias MMA FA 内核（4k 长度 prefill 提升 9%） |
| **[#34365](https://github.com/ggml-org/llama.cpp/pull/34365)** | Vulkan | GCN 大型 MMQ tile 按 shape 自适应门控（IQ/K 量化自适应选路） |
| **[#34096](https://github.com/ggml-org/llama.cpp/pull/34096)** | Vulkan | IQ1/IQ2 量化路由至整数点积 matmul（DG2 优化） |
| **[#34805](https://github.com/ggml-org/llama.cpp/pull/34805)** | CUDA | 按 expert 保持 MUL_MAT_ID tile 连续性（改善 MMQ/MMF 缓存复用） |
| **[#34173](https://github.com/ggml-org/llama.cpp/pull/34173)** | CUDA | MoE 缓存场景 MUL_MAT_ID 优化（expert 数量 > 6,143 时启用少行 MMQ） |
| **[#34261](https://github.com/ggml-org/llama.cpp/pull/34261)** | Vulkan | 小 K 值 K-quant mat-vec 场景利用空闲线程组（减少线程资源浪费） |

### 内存与调度改进

- **[PR #31274](https://github.com/ggml-org/llama.cpp/pull/31274)** — 调度器上下文通过分时分配节省主机内存
- **[PR #33248](https://github.com/ggml-org/llama.cpp/pull/33248)** — 为 MoE 路由 expert 增加磁盘回退主机缓存（`GGUF → 主机缓存 → 设备缓存` 三级层次）

## 5. 稳定性与回归

### 严重（调查中）

| Issue | 平台 | 描述 | 评论数 |
|-------|------|------|--------|
| **[#33673](https://github.com/ggml-org/llama.cpp/issues/33673)** | CUDA | Qwen4-35B-A3B 在 draft-mtp depth ≥ 2 时非法内存访问 | 16 |
| **[#34698](https://github.com/ggml-org/llama.cpp/issues/34698)** | CUDA | 自 b13159 起 qwen4exp 在 406K token prompt 上精确召回率错误 | 2 |

### 高优先级（正确性/语义）

| Issue | 平台 | 描述 | 评论数 |
|-------|------|------|--------|
| **[#31206](https://github.com/ggml-org/llama.cpp/issues/31206)** | SYCL iGPU | `/v1/completions` 相同请求 logprobs 非确定性（MoE） | 16 |
| **[#33941](https://github.com/ggml-org/llama.cpp/issues/33941)** | SYCL | oneDNN BF16 GEMM 非确定性（相同输入产生不同输出） | 5 |
| **[#34760](https://github.com/ggml-org/llama.cpp/issues/34760)** | Vulkan | Flash attention 输出因 masked KV cell V 为负值而偏差 1 fp16 ulp | 2 |

### 值得关注的 Bug 报告（后端专项）

| Issue | 平台 | 描述 | 评论数 |
|-------|------|------|--------|
| **[#34214](https://github.com/ggml-org/llama.cpp/issues/34214)** | SYCL (Arc B580) | 自 b13039 起所有 MoE 模型 `ggml_sycl_op_mul_mat` 崩溃 | 6 |
| **[#33940](https://github.com/ggml-org/llama.cpp/issues/33940)** | SYCL (Arc) | BF16 批量 MUL_MAT 回退至逐片 oneDNN GEMM（约 5 t/s vs ~65 t/s） | 6 |
| **[#34470](https://github.com/ggml-org/llama.cpp/issues/34470)** | Vulkan (iGPU) | `--cpu-moe` 在 32GB RAM / 64GB VRAM 系统上崩溃 | 7 |
| **[#34355](https://github.com/ggml-org/llama.cpp/issues/34355)** | CUDA | `--split-mode tensor` 在 meta backend 中触发栈溢出 | 4 |
| **[#34800](https://github.com/ggml-org/llama.cpp/issues/34800)** | OpenCL (Adreno) | f16/q8_0/q4_0 KV 的 Flash attention 因编译器崩溃被禁用 | 2 |

### 长期搁置/Wontfix 追踪

- **[#30093](https://github.com/ggml-org/llama.cpp/issues/30093)** — GLM5 + `--spec-type draft-dflash` abort（`t_layer_inp` 未设置）— 搁置
- **[#30944](https://github.com/ggml-org/llama.cpp/issues/30944)** — DeepSeek-V4.1-Flash prompt 前缀复用导致数据损坏 — 搁置

## 6. 对应用开发者的意义

### 立即行动项

1. **SYCL + MoE 用户：** 生产环境中避免对 `/v1/completions` 使用 `logprobs`——结果非确定性。关注 [issue #31206](https://github.com/ggml-org/llama.cpp/issues/31206) 进展。

2. **Qwen4-35B-A3B 投机解码场景：** 若使用 `--spec-type draft-mtp`，请确保构建版本 ≥ b13077。早期构建会静默丢弃内嵌 MTP drafter（[issue #34117](https://github.com/ggml-org/llama.cpp/issues/34117)）。

3. **AMD RDNA Vulkan 用户：** 标量 flash attention 优化（[PR #34153](https://github.com/ggml-org/llama.cpp/pull/34153)）正在审查中——如有长上下文工作负载，请进行基准测试。

4. **CUDA 多卡 tensor 分割：** 在 qwen4exp 上避免使用 `--split-mode tensor`——已知会触发 meta backend 栈溢出（[issue #34355](https://github.com/ggml-org/llama.cpp/issues/34355)）。

### 战略要点

- **MoE + Expert 缓存** 仍是开发热点：PRs [#33248](https://github.com/ggml-org/llama.cpp/pull/33248)、[#34173](https://github.com/ggml-org/llama.cpp/pull/34173) 和 [#33473](https://github.com/ggml-org/llama.cpp/pull/33473) 共同解决大规模 expert 池的主机/设备内存层级和 MMQ 启用问题。

- **Qwen4 DFlash2** 接近上游合并就绪状态。使用 Qwen4 投机解码的团队应关注 [PR #33695](https://github.com/ggml-org/llama.cpp/pull/33695) 的转换工具链完成进度。

- **Intel GPU 生态**（SYCL/OpenCL/Vulkan）处于活跃 bug 清理期。多个正确性问题已登记针对 Arc B580/B570 和 PVC。在 Intel 硬件上部署前应在当前 master 分支进行测试。

---

*简报数据来源：ggml-org/llama.cpp 仓库 2026-12-16 活动记录。所有链接指向 https://github.com/ggml-org/llama.cpp。*

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

<think>The user wants me to translate the English technical digest into Simplified Chinese. I need to:
1. Translate all the text content
2. Keep all markdown structure, tables, headings, etc.
3. Keep URLs, issue numbers, version tags, API paths as-is
4. Use natural technical Chinese register
5. Output ONLY the translation with no preamble

Let me translate section by section.
</think>


# Ollama 技术周报 — 2026年12月16日

---

## 1. 今日要点

Ollama v0.40.23-rc0 发布了文档更新和 MLX 运行时的改进。与此同时，社区合并了大量基础设施相关的工作，包括修复了结构化输出格式与工具调用并行使用的问题、面向长时间运行服务器的新内存回收接口，以及上下文/保活时间控制的 UI 改进。一个影响混合架构模型（SSM/循环架构，如 Qwen3.5/3.8）的关键显存预测 bug 仍未修复，KV 缓存被高估了 4–8 倍。

---

## 2. 版本发布与变更

| 版本 | 类型 | 说明 |
|---------|------|-------|
| [v0.40.23-rc0](https://github.com/ollama/ollama/releases/tag/v0.40.23) | 候选发布版 | 新增文档；MLX 运行时针对 Qwen4 和 3.8 flash-next PLE 行的暂存改进 |

**迁移注意事项：**
- **2026 年 12 月 17 日**：Claude Desktop 18.x 将弃用 Ollama 托管配置中的 `chatTabEnabled` 键。PR [#20273](https://github.com/ollama/ollama/pull/20273) 会在此截止日期前将配置迁移到 `desktopHome`。使用 `ollama launch claude-desktop` 的部署应尽快更新。

---

## 3. 新模型与硬件支持

| 类别 | 项目 | 详情 |
|----------|------|---------|
| **MLX 后端** | Qwen4 集成 | PR [#20343](https://github.com/ollama/ollama/pull/20343)：Qwen4 和 3.8 flash-next PLE 行的暂存数据现已从 MLX 线程卸载到宿主机文件 |
| **MLX 后端** | NVFP4 PLE 支持 | Qwen4 35B-a3b-nvfp4 的加载检查现已正确将 NVFP4 PLE（n-gram）表排除在宿主机内存统计之外（[#20177](https://github.com/ollama/ollama/issues/20177)） |
| **新模型请求** | Terminus 1 (1.7B) | Spark2.5 架构，32k 上下文（最高 1M），多语言支持（英语 + 印地语族语言）（[#20528](https://github.com/ollama/ollama/issues/20528)） |
| **功能请求** | MoE CPU 卸载 | llama.cpp PR #15077 支持部分 MoE 专家卸载到 CPU；社区请求通过 `OLLAMA_MOE_OFFLOAD` 策略宏集成（[#11772](https://github.com/ollama/ollama/issues/11772)，74 👍） |

---

## 4. 性能与优化

### 已合并

| PR | 领域 | 说明 |
|----|------|-------|
| [#20502](https://github.com/ollama/ollama/pull/20502) | 内存 | 新增 `POST /api/rejuvenate` 接口，可在不重新加载模型的情况下对进程堆进行内存整理（限速） |
| [#20438](https://github.com/ollama/ollama/pull/20438) | 调度 | 当新请求的 `num_ctx` 被现有上下文覆盖时（如请求 2048 而运行时已加载 8192），现可复用已有运行实例 |
| [#20466](https://github.com/ollama/ollama/pull/20466) | MLX | 修复 Qwen4 在 `OLLAMA_NUM_PARALLEL > 1` 时的并发请求状态隔离问题 |

### 进行中 / 待处理

| Issue | 领域 | 影响 |
|-------|------|-------|
| [#19463](https://github.com/ollama/ollama/issues/19463) | 显存预测 | **KV 缓存预测偏高 4–8 倍**，影响混合/SSM 架构；无论 `OLLAMA_KV_CACHE_TYPE` 如何设置均按 f16 计费；导致 `keep_alive=-1` 运行实例被提前驱逐 |
| [#19747](https://github.com/ollama/ollama/issues/19747) | Vulkan (RDNA1) | RX 5700 XT 提示词处理速度比上游 llama.cpp Vulkan 慢约 13 倍；生成阶段慢约 17% |
| [#19891](https://github.com/ollama/ollama/issues/19891) | MLX 内存 | qwen3.8-flash-next 的前缀缓存快照每个不同提示词增长约 0.6 GiB（永不释放） |
| [#20517](https://github.com/ollama/ollama/issues/20517) | MLX 前缀缓存 | DFlash2 模型在回溯超过 draft 滑动窗口时丢弃整个前缀缓存 |

---

## 5. 稳定性与回归问题

| 严重程度 | 问题 | 状态 | 修复 PR |
|----------|-------|--------|--------|
| **高** | 混合模型显存预测偏高（[#19463](https://github.com/ollama/ollama/issues/19463)） | 待修复 | — |
| **中** | 工具调用 + 结构化输出语法冲突（[#20531](https://github.com/ollama/ollama/issues/20531)） | 待修复 | [#20533](https://github.com/ollama/ollama/pull/20533)（修复已提交） |
| **中** | MLX 运行时内存泄漏（qwen3.8-flash-next 前缀缓存）（[#19891](https://github.com/ollama/ollama/issues/19891)） | 待修复 | — |
| **中** | RDNA1 GPU Vulkan 性能回退（[#19747](https://github.com/ollama/ollama/issues/19747)） | 待修复 | — |
| **低** | 模型加载无限挂起（[#20469](https://github.com/ollama/ollama/issues/20469)） | 待修复 | — |
| **低** | AMD Ryzen AI MAX+ GPU 回退到 CPU（[#20481](https://github.com/ollama/ollama/issues/20481)） | 待修复 | — |
| **低** | OpenAI 流式 usage 报告子毫秒评估的吞吐量为零（[#20509](https://github.com/ollama/ollama/issues/20509)） | 待修复 | — |

---

## 6. 对应用开发者的实际意义

### 可操作的建议

1. **工具调用 + 结构化输出**：如果你的应用将函数调用与 JSON schema 输出结合使用，请在升级前验证行为。PR [#20533](https://github.com/ollama/ollama/pull/20533) 解决了这一冲突；升级到 0.40.23 前请进行测试。

2. **内存管理**：`/api/rejuvenate` 接口（PR [#20502](https://github.com/ollama/ollama/pull/20502)）支持在不重新加载模型的情况下周期性回收堆内存。对于 7×24 小时运行的推理服务，可考虑将其集成到健康检查周期中。

3. **上下文窗口优化**：PR [#20438](https://github.com/ollama/ollama/pull/20438) 改善了不同上下文大小间的运行实例复用。请求上下文长度多变的应用应会看到更少的模型重新加载。

4. **混合架构用户（Qwen3.5/3.8）**：密切关注显存使用情况。KV 缓存预测偏高 4–8 倍的 bug（[#19463](https://github.com/ollama/ollama/issues/19463)）可能导致 `keep_alive=-1` 运行实例被意外驱逐。可将 `OLLAMA_KV_CACHE_TYPE` 显式设置为 fp16 作为临时解决方案。

5. **Apple Silicon MLX**：前缀缓存行为因模型类型而异。Qwen4 变体和 DFlash2 模型表现出不同的驱逐特性；在生产使用前请测试长对话场景。

6. **Claude Desktop 集成**：如果使用 `ollama launch claude-desktop`，请在 12 月 17 日前应用 PR [#20273](https://github.com/ollama/ollama/pull/20273)，以避免与 Claude Desktop 18.x 的配置兼容性问题。

7. **社区集成**：新增两个集成——[Halfdesk](https://github.com/ollama/ollama/pull/20540)（桌面应用工作流构建器）和 [Model Bridge](https://github.com/ollama/ollama/pull/20534)（面向 Windows/macOS/Linux 的 Claude Code/Desktop 网关）。

---

*本技术周报基于 2026 年 12 月 16 日 GitHub 活动生成。所有链接均指向 github.com/ollama/ollama。*

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to:

1. Output ONLY the translation - no preamble, no explanation, no markdown fences
2. Preserve the Markdown structure exactly
3. Keep URLs, numbers, dates, code, version tags, etc. verbatim
4. Keep project names, repo slugs, etc. in original form
5. Use natural technical Chinese - not literal word-for-word

Let me translate this carefully:

# LiteLLM Daily Digest — 2026-12-16

## 1. Today's Highlights

LiteLLM released **v1.113.5** and **v1.112.7** with Cosign verification support for container images. Critical stability fixes landed for JWT auth (JWKS staleness during refresh), OpenTelemetry v2 context propagation, and Presidio PII streaming. A severe cost-tracking regression was identified where provider-reported `usage.cost` is trusted as USD without validation, potentially causing 1,000,000× overbilling on OpenAI-compatible backends.

# LiteLLM 每日摘要 — 2026-12-16

## 1. 今日要闻

LiteLLM 发布 **v1.113.5** 和 **v1.112.7**，新增容器镜像 Cosign 签名验证。JWT 认证（JWKS 刷新期间的过期问题）、OpenTelemetry v2 上下文传播、Presidio PII 流式处理的关键稳定性修复均已上线。同时发现一个严重的计费回归问题：provider 返回的 `usage.cost` 被直接信任为美元金额而未做校验，可能导致 OpenAI 兼容后端产生高达 1,000,000 倍的过度计费。

---

## 2. Releases & Breaking Changes

| Version | Status | Key Notes |
|---------|--------|-----------|
| **v1.113.5** | Current | Cosign verification added for `ghcr.io/berriai/litellm:v1.113.5` |
| **v1.112.7** | Previous | Same Cosign verification support |

---

## 2. 版本发布与破坏性变更

| 版本 | 状态 | 关键说明 |
|---------|--------|-----------|
| **v1.113.5** | 当前版本 | 新增 `ghcr.io/berriai/litellm:v1.113.5` 的 Cosign 签名验证 |
| **v1.112.7** | 上一版本 | 同样新增了 Cosign 签名验证支持 |

**迁移注意事项：**
- Python 3.15 兼容性已修复（[#46178](https://github.com/BerriAI/litellm/pull/46178)）— `sre_*` 模块导入已替换
- OTel v2 现已正确遵循 `OTEL_IGNORE_CONTEXT_PROPAGATION` 配置（[#58687](https://github.com/BerriAI/litellm/pull/58687)）

---

## 3. New Model & Hardware Support

| Provider | Model(s) | Details |
|----------|----------|---------|
| **Koi** | All Koi models | New OpenAI-compatible pay-as-you-go provider added ([PR #58606](https://github.com/BerriAI/litellm/pull/58606)) |
| **Fireworks** | DeepSeek V4.1 Flash 1214 | Standard, US, and Ultra-fast router rows added ([PR #58736](https://github.com/BerriAI/litellm/pull/58736)) |
| **Baseten** | deepseek-ai/DeepSeek-V4.1-Flash-1214 | New snapshot added to cost map ([PR #58755](https://github.com/BerriAI/litellm/pull/58755)) |
| **NVIDIA NIM** | qwen/qwen4-35b-a3b | 1,048,576 token context, image input, tools, structured output ([PR #58738](https://github.com/BerriAI/litellm/pull/58738)) |
| **Azure AI** | FW-Kimi-K3.1-Pro | Added missing row; tts-1 retirement moved to 2027-01-20 ([PR #57238](https://github.com/BerriAI/litellm/pull/57238)) |

---

## 3. 新模型与硬件支持

| 供应商 | 模型 | 详情 |
|----------|----------|---------|
| **Koi** | 全部 Koi 模型 | 新增 OpenAI 兼容的按量付费供应商（[PR #58606](https://github.com/BerriAI/litellm/pull/58606)） |
| **Fireworks** | DeepSeek V4.1 Flash 1214 | 新增 Standard、US、Ultra-fast 三种路由行（[PR #58736](https://github.com/BerriAI/litellm/pull/58736)） |
| **Baseten** | deepseek-ai/DeepSeek-V4.1-Flash-1214 | 成本映射表新增该快照（[PR #58755](https://github.com/BerriAI/litellm/pull/58755)） |
| **NVIDIA NIM** | qwen/qwen4-35b-a3b | 1,048,576 token 上下文，支持图片输入、工具调用、结构化输出（[PR #58738](https://github.com/BerriAI/litellm/pull/58738)） |
| **Azure AI** | FW-Kimi-K3.1-Pro | 补录缺失行；tts-1 停用时间延至 2027-01-20（[PR #57238](https://github.com/BerriAI/litellm/pull/57238)） |

---

## 4. Performance & Optimization

| Area | Change | PR |
|------|--------|-----|
| **JWT Auth** | Serve stale JWKS copy while another request refreshes — eliminates IdP stall propagation | [#58165](https://github.com/BerriAI/litellm/pull/58165) |
| **MCP Sessions** | Added lease/termination helpers for session management; prevents race conditions on listing reads | [#57825](https://github.com/BerriAI/litellm/pull/57825) |
| **Presidio PII** | Streaming output now processes chunks incrementally instead of buffering entire stream | [#58800](https://github.com/BerriAI/litellm/pull/58800) |
| **Token Encoding** | `litellm.encode/decode` now use same encoding as `token_counter` for OpenAI models | [#58797](https://github.com/BerriAI/litellm/pull/58797) |
| **TTS Headers** | Client headers now forwarded to OpenAI-compatible TTS backends on `/v1/audio/speech` | [#58793](https://github.com/BerriAI/litellm/pull/58793) |
| **Router Cooldowns** | ChatGPT/Codex 429 responses now honor `x-codex-*-reset-after-seconds` headers and body `resets_in_seconds` | [#58794](https://github.com/BerriAI/litellm/pull/58794), [#58798](https://github.com/BerriAI/litellm/pull/58798) |

---

## 4. 性能与优化

| 领域 | 变更内容 | PR |
|------|--------|-----|
| **JWT 认证** | 在一个请求刷新 JWKS 时提供过期副本服务 — 消除身份提供商卡顿传导 | [#58165](https://github.com/BerriAI/litellm/pull/58165) |
| **MCP 会话** | 新增会话租约/终止辅助函数；避免列表读取时的竞态条件 | [#57825](https://github.com/BerriAI/litellm/pull/57825) |
| **Presidio PII** | 流式输出现改为增量处理分块，而非缓冲整个流 | [#58800](https://github.com/BerriAI/litellm/pull/58800) |
| **Token 编码** | `litellm.encode/decode` 对 OpenAI 模型现在使用与 `token_counter` 相同的编码方式 | [#58797](https://github.com/BerriAI/litellm/pull/58797) |
| **TTS 请求头** | 客户端请求头现转发至 OpenAI 兼容 TTS 后端的 `/v1/audio/speech` 端点 | [#58793](https://github.com/BerriAI/litellm/pull/58793) |
| **路由器冷却机制** | ChatGPT/Codex 429 响应现遵循 `x-codex-*-reset-after-seconds` 请求头和响应体中的 `resets_in_seconds` | [#58794](https://github.com/BerriAI/litellm/pull/58794), [#58798](https://github.com/BerriAI/litellm/pull/58798) |

---

## 5. Stability & Regressions

### Critical (P1)
| Issue | Description | Status | Link |
|-------|-------------|--------|------|
| **Cost Overbilling** | Provider-reported `usage.cost` trusted as USD without validation → 1,000,000× overbilling on OpenAI-compatible backends | Open | [#48398](https://github.com/BerriAI/litellm/issues/48398) |
| **Tool Loss** | JSON-defined OpenAI-like providers lose tools by default if model not in catalog (v1.106 regression) | Open | [#48145](https://github.com/BerriAI/litellm/issues/48145) |
| **Detached Streaming** | `/v1/messages` to Bedrock keeps generating after client disconnects; `ANTHROPIC_MESSAGES_MAX_DETACHED_STREAM_DRAINS=0` has no effect | Open | [#57987](https://github.com/BerriAI/litellm/issues/57987) |

### High Priority
| Issue | Description | Status | Link |
|-------|-------------|--------|------|
| **Health Checks** | Gateway fails hard when hosts are offline (HomeLab use case) | Open | [#34281](https://github.com/BerriAI/litellm/issues/34281) |
| **Timeout Errors** | Frequent `APITimeoutError` since v1.110 | Open | [#58751](https://github.com/BerriAI/litellm/issues/58751) |
| **TTS Voice Param** | `/v1/audio/speech` fails for Qwen3-TTS — `voice` mandatory, custom params stripped | Open | [#20078](https://github.com/BerriAI/litellm/issues/20078) |
| **Bedrock Spend Tracking** | Incomplete spend tracking for non-streaming Bedrock calls when client disconnects | Open | [#13245](https://github.com/BerriAI/litellm/issues/13245) |

### Medium Priority
| Issue | Description | Status | Fix PR |
|-------|-------------|--------|--------|
| **Anthropic Whitespace** | Whitespace-only system messages rejected by Anthropic | Closed | — |
| **PII Unmasking** | Presidio `output_parse_pii` doesn't restore placeholders in `tool_calls[].function.arguments` | Open | — |
| **Token Count Underreporting** | Bedrock `CountTokens` unsupported for Claude Opus/Sonnet 5 → understated counts | Closed | — |
| **OCR + OTel** | `/v1/ocr` returned HTTP 500 with OpenTelemetry tracing + output guardrail | Closed | [#55526](https://github.com/BerriAI/litellm/pull/55526) |
| **Budget Reset** | Multi-window budget reset leaves stale spend after DB commit | Open | — |
| **Anthropic Tool Args** | Double-encoded `tool_call.arguments` causes hash errors | Open | [#42839](https://github.com/BerriAI/litellm/pull/42839) |

---

## 5. 稳定性与回归问题

### 严重（P1）
| 问题 | 描述 | 状态 | 链接 |
|-------|-------------|--------|------|
| **计费过度** | Provider 返回的 `usage.cost` 被直接信任为美元金额而未做校验 → OpenAI 兼容后端可能产生 1,000,000 倍过度计费 | 待处理 | [#48398](https://github.com/BerriAI/litellm/issues/48398) |
| **工具丢失** | JSON 定义的 OpenAI 类 provider，若模型不在目录中则默认丢失工具（v1.106 回归） | 待处理 | [#48145](https://github.com/BerriAI/litellm/issues/48145) |
| **流式断开持续生成** | 发往 Bedrock 的 `/v1/messages` 在客户端断开后继续生成；`ANTHROPIC_MESSAGES_MAX_DETACHED_STREAM_DRAINS=0` 无效 | 待处理 | [#57987](https://github.com/BerriAI/litellm/issues/57987) |

### 高优先级
| 问题 | 描述 | 状态 | 链接 |
|-------|-------------|--------|------|
| **健康检查** | 网关在宿主机离线时直接失败（HomeLab 场景） | 待处理 | [#34281](https://github.com/BerriAI/litellm/issues/34281) |
| **超时错误** | v1.110 以来频繁出现 `APITimeoutError` | 待处理 | [#58751](https://github.com/BerriAI/litellm/issues/58751) |
| **TTS Voice 参数** | Qwen3-TTS 的 `/v1/audio/speech` 请求失败 — `voice` 为必填但自定义参数被剥离 | 待处理 | [#20078](https://github.com/BerriAI/litellm/issues/20078) |
| **Bedrock 支出追踪** | 非流式 Bedrock 调用在客户端断开时支出追踪不完整 | 待处理 | [#13245](https://github.com/BerriAI/litellm/issues/13245) |

### 中等优先级
| 问题 | 描述 | 状态 | 修复 PR |
|-------|-------------|--------|--------|
| **Anthropic 空白消息** | 仅含空白字符的系统消息被 Anthropic 拒绝 | 已关闭 | — |
| **PII 还原失败** | Presidio `output_parse_pii` 未还原 `tool_calls[].function.arguments` 中的占位符 | 待处理 | — |
| **Token 计数低估** | Bedrock `CountTokens` 不支持 Claude Opus/Sonnet 5 → 计数偏低 | 已关闭 | — |
| **OCR + OTel** | 开启 OpenTelemetry 追踪且使用输出护栏时，`/v1/ocr` 返回 HTTP 500 | 已关闭 | [#55526](https://github.com/BerriAI/litellm/pull/55526) |
| **预算重置** | 多窗口预算重置后数据库提交遗留陈旧支出记录 | 待处理 | — |
| **Anthropic 工具参数双重编码** | `tool_call.arguments` 被双重编码导致哈希错误 | 待处理 | [#42839](https://github.com/BerriAI/litellm/pull/42839) |

---

## 6. What This Means for Application Developers

**1. Cost Tracking Vigilance Required**
The 1,000,000× overbilling bug ([#48398](https://github.com/BerriAI/litellm/issues/48398)) affects OpenAI-compatible backends where the provider reports `usage.cost`. If you're using custom or third-party endpoints, validate cost calculations independently until this is patched.

**2. Bedrock Streaming Disconnect Handling**
If using Bedrock Claude models with streaming, be aware that requests may continue generating after client disconnection ([#57987](https://github.com/BerriAI/litellm/issues/57987)). Implement client-side timeout guards.

**3. Tool Use with Custom Providers**
When using JSON-defined providers, ensure models are registered in the LiteLLM catalog or explicitly set the provider type to `openai` to preserve tool definitions ([#48145](https://github.com/BerriAI/litellm/issues/48145)).

**4. New Provider Available**
Koi is now a supported pay-as-you-go provider for open-weight models, offering an alternative to existing options ([PR #58606](https://github.com/BerriAI/litellm/pull/58606)).

**5. Python 3.15 Support**
Projects targeting Python 3.15 can now use LiteLLM after the `sre_*` import removal ([PR #46178](https://github.com/BerriAI/litellm/pull/46178)).

---

*Digest generated from GitHub data for BerriAI/litellm • 2026-12-16*

---

## 6. 对应用开发者的影响

**1. 需警惕计费追踪**
1,000,000 倍过度计费缺陷（[#48398](https://github.com/BerriAI/litellm/issues/48398)）影响返回 `usage.cost` 的 OpenAI 兼容后端。若使用自定义或第三方端点，在此问题修复前请自行独立校验计费结果。

**2. Bedrock 流式断开处理**
使用 Bedrock Claude 模型进行流式调用时，请注意请求可能在客户端断开后继续生成（[#57987](https://github.com/BerriAI/litellm/issues/57987)）。建议在客户端实现超时保护机制。

**3. 自定义 Provider 的工具调用**
使用 JSON 定义的 provider 时，确保模型已在 LiteLLM 目录中注册，或显式设置 provider 类型为 `openai`，以保留工具定义（[#48145](https://github.com/BerriAI/litellm/issues/48145)）。

**4. 新增供应商**
Koi 现已作为按量付费供应商支持开放权重模型，提供了一个新的选择（[PR #58606](https://github.com/BerriAI/litellm/pull/58606)）。

**5. Python 3.15 支持**
在 `sre_*` 导入移除后（[PR #46178](https://github.com/BerriAI/litellm/pull/46178)），面向 Python 3.15 的项目现已可使用 LiteLLM。

---

*本摘要基于 BerriAI/litellm GitHub 数据生成 • 2026-12-16*</think>



</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

<think>The user wants me to translate this technical digest from English to Simplified Chinese. I need to:

1. Translate all the text content while keeping technical terms, code, version numbers, URLs, issue numbers etc. in their original form
2. Preserve the Markdown structure exactly
3. Use natural technical Chinese suitable for a developer newsletter
4. No preamble, no explanation, no markdown fences

Let me go through this section by section.

Title: "Unsloth Daily Digest — 2026-12-16" → "Unsloth 每日摘要 — 2026-12-16"

Section 1: "Today's Highlights"
- v0.1.935-beta ships DeepSeek-V4.1-Flash-1214 fast inference with automatic MoE + engram offloading → v0.1.935-beta 新增 DeepSeek-V4.1-Flash-1214 快速推理，支持 MoE + engram 自动卸载
- redesigned composer `+` menu → 重新设计的 composer `+` 菜单
- speed regressions on Qwen4-35B-A3B → Qwen4-35B-A3B 速度回退
- spans multiple GPU vendors and backends → 波及多个 GPU 厂商和后端
- KV-cache expert share allocation → KV-cache expert 分片分配
- Windows CUDA VRAM accounting → Windows CUDA VRAM 记账

Section 2: "Releases & Breaking Changes"
Table content needs translation. Let me work through it:

| Version | Change | Notes |
|---------|--------|-------|
| **v0.1.935-beta** | New composer `+` menu with search, custom ordering, in-chat image generation, Assistants, and multi-model support | [Release notes](https://unsloth.ai/docs/models/deepseek-v4.1-flash) |


| **v0.1.934-beta** | WebKitNetworkProcess crash on Linux AppImage bundled libsoup | Open bug — [Issue #23656](https://github.com/unslothai/unsloth/issues/23656) |

版本 | 变更 | 备注 |
|---------|---------|-------|
| **v0.1.935-beta** | 全新的 composer `+` 菜单，支持搜索、自定义排序、聊天内图像生成、助手功能和多模型支持 | [发布说明](https://unsloth.ai/docs/models/deepseek-v4.1-flash) |
| **v0.1.934-beta** | Linux AppImage 环境下 WebKitNetworkProcess 进程崩溃，libsoup 组件问题 | 待修复 — [Issue #23656](https://github.com/unslothai/unsloth/issues/23656) |

迁移提示：升级至 v0.1.935-beta 后，Qwen4-35B-A3B 在 AMD (ROCm) 和 NVIDIA (CUDA) 平台上的性能可能因 llama.cpp 后端变更而出现显著差异。对于推理延迟敏感的场景，建议锁定已知稳定的构建版本。

新增支持：DeepSeek-V4.1-Flash-1214 在 CUDA 环境和 MoE 自动卸载机制下已验证支持 FP16 和 INT4 (engram) 量化。Qwen4-35B-A3B 架构在 CUDA、ROCm 和 Vulkan 后端上支持 IQ3_XXS 和 Q4_K_XL 量化，但存在已知正确性回退问题。MLX Metal 运行时暂不支持 qwen4_moe 架构，导致 macOS 上的 Qwen4-35B-A3B-MLX 无法使用。

Splash 引擎支持已在 feature request 中排队。Inkling-2-Mini 在 Studio 环境中可用，但上下文窗口在 v0.1.934-beta 后有所缩减。

性能方面，通过调整 KV 步骤的 expert cache 分片分配策略，优先处理弱链接expert 缓存而非回退到 0.75 阈值，这在 GPU 内存受限的场景下效果显著。

q8_0 的 KV 精度用于 expert 缓存。同时修复了 Windows CUDA 自动适配中桌面 VRAM 占用的计算问题，消除了 2,048 MiB 的估算偏差。MiniMax-H3-Image 的额外引用也通过 DiT 行数得到纠正，解决了多图编辑时的内存估算问题。

Llama.cpp 更新后出现了性能下降——RX 6800 XT 的吞吐量从 49 t/s 降至 18–20 t/s，RTX 3060 在 11/12/2025 更新后从约 70 t/s 降至 20 t/s。稳定性方面，Qwen4-35B-A3B 的 IQ4_XS 和 Q3_K_XL 量化出现严重问题。

WebKitNetworkProcess 在 Linux v0.1.934-beta 中崩溃，原因与 AppImage 捆绑的 libsoup 有关。Strix Halo Vulkan 上的 `--spec-draft-type-k q8_0` 参数在生成中期引发 0xC0000005 错误。AMD ROCm GPU 探测失败导致上下文从 1M 压缩至 8K。Python 执行在 Windows Studio 环境中也遇到问题。

`/v1/models` 接口在冷启动时对未加载模型缺少 `context_length` 字段。

对于依赖 Qwen4-35B-A3B 的应用，需要锁定到已知正常的 llama.cpp 版本或推迟 v0.1.935-beta 升级，因为存在 token 乱码和 nvfp4 缩放问题。Windows CUDA 部署中 v0.1.935-beta 的 VRAM 计算可能存在偏差，应用需重新评估预留空间。

macOS MLX 用户应使用 llama.cpp/CUDA 后端或等待更新。API 消费者在冷启动时需要热模型加载以获取 `context_length` 字段。Studio 的 Telegram 代理和计划任务功能适合长时间无人值守的 agent 工作流。
</think>


# Unsloth 每日摘要 — 2026-12-16

## 1. 今日要点

v0.1.935-beta 新增 DeepSeek-V4.1-Flash-1214 快速推理支持，自动进行 MoE + engram 卸载，并带来了重新设计的 composer `+` 菜单。然而，团队正在积极应对 **Qwen4-35B-A3B 的速度回退问题**（IQ3_XXS），RX 6800 XT 上的吞吐量从约 49 t/s 骤降至 18–20 t/s，原因是捆绑的 llama.cpp 更新——问题波及多个 GPU 厂商和后端。已有多个 PR 在推进中，旨在解决 KV-cache expert 分片分配和 Windows CUDA VRAM 记账问题。

---

## 2. 版本发布与破坏性变更

| 版本 | 变更 | 备注 |
|---------|---------|-------|
| **v0.1.935-beta** | 全新 composer `+` 菜单，支持搜索、自定义排序、聊天内图像生成、Assistants 和多模型支持 | [发布说明](https://unsloth.ai/docs/models/deepseek-v4.1-flash) |
| **v0.1.934-beta** | Linux AppImage 捆绑 libsoup 导致 WebKitNetworkProcess 崩溃 | 待修复 — [Issue #23656](https://github.com/unslothai/unsloth/issues/23656) |

> **迁移注意：** 在 AMD (ROCm) 或 NVIDIA (CUDA) 上运行 Qwen4-35B-A3B 的系统，由于 llama.cpp 后端修订，推吐量可能发生显著变化。如推理延迟敏感，建议锁定到已知正常的构建版本。

---

## 3. 新模型与硬件支持

| 模型 / 架构 | 后端 | 量化方式 | 状态 |
|--------------|---------|--------------|--------|
| **DeepSeek-V4.1-Flash-1214** | CUDA / MoE 自动卸载 | FP16 / INT4 (engram) | ✅ v0.1.935-beta |
| **Qwen4-35B-A3B** (`qwen4exp`) | CUDA, ROCm, Vulkan | IQ3_XXS, Q4_K_XL, IQ4_XS | ⚠️ 正确性回退进行中 — [Issue #23140](https://github.com/unslothai/unsloth/issues/23140) |
| **Qwen4-35B-A3B-MLX** | Metal (macOS) | 4-bit | ❌ MLX 运行时尚未支持 `qwen4_moe` 架构 — [Issue #21543](https://github.com/unslothai/unsloth/issues/21543) |
| **oMLX / Splash 引擎** | Metal (macOS) | — | 🔜 功能请求开放 — [Issue #21528](https://github.com/unslothai/unsloth/issues/21528) |
| **Inkling-2-Mini** | Studio | — | ⚠️ v0.1.934-beta 后上下文窗口缩短 — [Issue #23177](https://github.com/unslothai/unsloth/issues/23177) |

---

## 4. 性能与优化

### 已合入 / 进行中

| PR | 描述 | 影响 |
|----|-------------|--------|
| [#23698](https://github.com/unslothai/unsloth/pull/23698) | KV step 在回退到 0.75 之前已达到 weak-link expert cache share（RTX 3090 PCIe 3 x4） | 针对 GPU 内存受限场景；expert cache 使用 q8_0 KV 精度 |
| [#23675](https://github.com/unslothai/unsloth/pull/23675) | Windows CUDA 自动适配中计入桌面 VRAM 占用 | 修复忙时 Windows 桌面上 2,048 MiB 的预留缺口；防止共享内存溢出 |
| [#23677](https://github.com/unslothai/unsloth/pull/23677) | 按 DiT 行数修正 MiniMax-H3-Image 额外引用成本 | 修复 66–70 GB 估算值 → 24 GB 显卡多图编辑时精确内存规划 |
| [#23519](https://github.com/unslothai/unsloth/pull/23519) | Windows 上 CUDA VRAM 预留（前置版本） | 2,048 MiB 预留已合入基线 |

### 观察到的回退

| Issue | 环境 | 实际值 | 预期值 |
|-------|-------------|----------|----------|
| [#22854](https://github.com/unslothai/unsloth/issues/22854) | RX 6800 XT, llama.cpp 更新后 → v0.1.933-beta | 18–20 t/s | ~49 t/s |
| [#22937](https://github.com/unslothai/unsloth/issues/22937) | RTX 3060, 2025/11/12 更新后 | 20 t/s | ~70 t/s |
| [#23585](https://github.com/unslothai/unsloth/issues/23585) | 双 NVIDIA, CUDA 13.3, b13171 | 解码缓慢 | 基线水平 |

---

## 5. 稳定性与回退

按严重程度排序：

| 严重度 | Issue | 详情 | 修复 PR |
|----------|-------|---------|--------|
| 🔴 **严重** | [#23140](https://github.com/unslothai/unsloth/issues/23140) — Qwen4-35B-A3B 从 token 1 起输出乱码 | Vulkan 和上游 ROCm/HIP 上均可复现，IQ4_XS 和 Q3_K_XL 均受影响 | 暂无 |
| 🔴 **严重** | [#20277](https://github.com/unslothai/unsloth/issues/20277) — `nvfp4` 张量缺少 weight scale | v0.1.925-beta 后模型加载失败；需重新转换 | 暂无 |
| 🔴 **严重** | [#23656](https://github.com/unslothai/unsloth/issues/23656) — Linux v0.1.934-beta WebKitNetworkProcess 崩溃 | AppImage 捆绑 libsoup 崩溃；浏览器挂起 | 暂无 |
| 🟠 **高** | [#22180](https://github.com/unslothai/unsloth/issues/22180) — Strix Halo Vulkan 上 `--spec-draft-type-k q8_0` 崩溃 | 生成中途 0xC0000005 | 已关闭 |
| 🟠 **高** | [#23525](https://github.com/unslothai/unsloth/issues/23525) — AMD ROCm GPU 探测失败导致上下文大小设为 host RAM | Qwen4-35B-A3B 上下文在 2× R9700 上从 1M 压缩至 8K | 已关闭 |
| 🟡 **中** | [#23646](https://github.com/unslothai/unsloth/issues/23646) — Python 执行："Failed to set cwd to temp dir" | Windows / Studio 环境 | 待修复 |
| 🟡 **中** | [#23596](https://github.com/unslothai/unsloth/issues/23596) — `/v1/models` 对未加载模型省略 `context_length` | 冷启动时 OpenAI 客户端上下文窗口大小判断错误 | 待修复 |

---

## 6. 对应用开发者的影响

**1. Qwen4-35B-A3B 用户在升级前应充分测试。** `qwen4exp` 架构正在出现正确性 bug（从 token 1 起输出乱码）和严重的推吐量回退，波及 NVIDIA 和 AMD 后端。如你的流程依赖此模型，请锁定到已知正常的 llama.cpp 构建，或暂缓升级 v0.1.935-beta，直至 nvfp4 scale 和乱码输出 bug 得到修复。

**2. Windows CUDA 部署需关注 VRAM 记账。** PR [#23675](https://github.com/unslothai/unsloth/pull/23675) 正在修复繁忙 Windows 桌面上 VRAM 消耗的系统性低估问题。手动设置 `--ctx-size` 或管理多模型并发的应用，应在更新后重新评估内存余量。

**3. macOS MLX 用户暂时无法使用 Qwen4 MoE。** `qwen4_moe` 架构尚未在捆绑的 MLX 运行时中得到支持（[#21543](https://github.com/unslothai/unsloth/issues/21543)）。如需在 Apple Silicon 上推理 Qwen4-35B-A3B，MLX 目前不可行；请使用 llama.cpp/CUDA 后端或等待支持更新。

**4. Studio API 消费者：检查冷启动时的 `/v1/models` 响应。** 未加载模型的 `context_length` 字段会被省略（[#23596](https://github.com/unslothai/unsloth/issues/23596)），导致 OpenAI 兼容客户端错误配置上下文窗口。在 API 调用前进行一次模型预热加载可缓解此问题。

**5. 定时任务和 Agent 工作流有新能力可用。** PR [#23523](https://github.com/unslothai/unsloth/pull/23523) 引入了 **Unsloth Claw**，一个集成 Telegram 的个人 Agent，支持定时任务和记忆功能。如你在 Unsloth Studio 上构建 Agent 化流程，这一模式值得评估，适用于长时间无人值守的工作流。

</details>

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*
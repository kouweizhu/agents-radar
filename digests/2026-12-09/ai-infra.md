# AI 基础设施日报 2026-12-09

> 生成时间: 2026-12-09 07:03 UTC | 覆盖项目: 6 个

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## 横向对比

<think>The user wants me to translate a technical report from English to Simplified Chinese. Let me carefully translate this while maintaining the Markdown structure, tables, and technical accuracy.

Let me go through it section by section:

1. Title and header
2. Section 1: Ecosystem Overview
3. Section 2: Activity Comparison (with a table)
4. Section 3: Model Support Race (with tables)
5. Section 4: Performance Frontier (with subsections and tables)
6. Section 5: Layer Positioning (with ASCII art diagram and table)
7. Section 6: Trend Signals (with subsections and a table)

I need to:
- Use natural technical Chinese
- Preserve all Markdown formatting
- Keep code, URLs, version numbers, project names as-is
- Maintain the newsletter/register of a Chinese developer publication

Let me translate section by section carefully.
</think>


# AI 基础设施生态系统 — 跨项目综合报告
## 2026-12-09

---

## 1. 生态系统全景

AI 推理技术栈正在两个维度上同时分化：硬件多样性和服务拓扑。在硬件维度，本期报告涉及的活跃平台涵盖了 NVIDIA（Hopper、Blackwell、RTX 5090/SM120）、AMD（MI355X、gfx950、gfx942、gfx1201）、Intel（XPU、Arc Alchemist、Hexagon）、Apple Silicon（MLX、Metal），甚至包括 T-Head PPU 和 Imagination PowerVR 等小众目标——这种广度在 18 个月前是不可想象的。在服务拓扑维度，生态系统正在分层为专用推理服务器（vLLM、SGLang）、本地运行时（llama.cpp、Ollama）、训练加速器（Unsloth）以及网关/抽象层（LiteLLM），各层在优化方向上投入的侧重点截然不同。今天最值得关注的信号是：**KV 缓存已成为各方角力的主战场**——每个项目都在积极重新设计缓存、复用或淘汰策略，这反映出上下文窗口利用率已成为真实场景下 Agent 部署的瓶颈所在。

---

## 2. 各项目活跃度对比

| 项目 | 问题（活跃 / 总计） | PR 合并数（24h） | 版本发布 | 严重程度重点 |
|---------|------------------------|-----------------|----------|----------------|
| **vLLM** | 4 个活跃关键 bug | 约 6 个落地，2+ 个待合入 | v0.35.0 于 12 月 8 日落地 | Blackwell / Gemini 2.5 Pro；DeepSeek V4 Flash 回归问题 |
| **SGLang** | 24+ 个追踪，2 个关键 | 约 10 个落地 | 无 | 统一内存 PD 损坏；Qwen4 确定性 |
| **llama.cpp** | 6+ 个活跃 | 约 12+ 个落地 | b13084–b13097（10 次提交） | Metal MoE 卸载；PowerVR Vulkan；Qwen4 回归问题 |
| **Ollama** | 22 个活跃，3 个关键 | 约 20 个可见 | 无 | MLX 加固；流式输出二次复杂度修复 |
| **LiteLLM** | 约 10 个追踪，2 个安全 | 约 15+ 个合并 | v1.113.0 + v1.108.28 LTS | OpenSSL 补丁；DB TLS 重构 |
| **Unsloth** | 8+ 个活跃，3 个高优先级 | 约 8 个落地 | v0.1.931-beta | Qwen4 MTP 更新；视频降噪器优化 |

**观察：**
- **提交频率最高**：llama.cpp（10 次提交，覆盖面广）和 Ollama（20+ 个 PR，集中于 MLX + API 层）
- **关键 bug 最多**：vLLM 和 SGLang 均有正在处理中的静默数据损坏问题（vLLM 的 CuMem wake_up 竞态；SGLang 的统一内存 KV 写入失败）
- **仅有 LTS 通道的项目**：LiteLLM（v1.108.28 LTS）和 Unsloth（目前仅 Beta 版）
- **零发布的项目**：SGLang 和 Ollama 过去 24 小时内均未发布版本

---

## 3. 模型支持竞赛

| 模型 / 架构 | vLLM | SGLang | llama.cpp | Ollama | Unsloth |
|---------------------|------|--------|-----------|--------|---------|
| **Qwen4-35B-A3B (qwen4exp)** | ✅ 进行中 | ✅ 进行中 | ✅ b13088（GDN 融合） | ✅ MLX 自定义核函数 | ✅ MTP 已更新（v0.1.931） |
| **DeepSeek V4 Flash** | ⚠️ `deepgemm-src` 在 sm_80 上断言失败 | ✅ Benchmark 已添加 | ❌ 未追踪 | ❌ 未追踪 | ❌ 未追踪 |
| **Kimi K3 / K3.1 Pro** | ✅ v0.35.0 已优化 | ✅ Marker bug 已建 | ❌ 未追踪 | ❌ 未追踪 | ❌ 未追踪 |
| **GLM-5.3 / GLM-zephyr** | ❌ 未追踪 | ❌ 未追踪 | ✅ b13088 融合 HC | ❌ 未追踪 | ❌ 未追踪 |
| **Inkling 2 / 2-mini** | ❌ 未追踪 | ❌ 未追踪 | ❌ 未追踪 | ✅ MLX 多行 | ❌ 未追踪 |
| **Moonshot Kimi-v2** | ✅ 多模态合入修复 | ❌ 未追踪 | ❌ 未追踪 | ❌ 未追踪 | ❌ 未追踪 |
| **DeepSeek V3.2** | ⚠️ 8-DP H200 上 OOM | ✅ FP8/FP4 KV 配方 | ❌ 未追踪 | ❌ 未追踪 | ❌ 未追踪 |
| **gpt-oss-20b** | ❌ 未追踪 | ❌ 未追踪 | ❌ 未追踪 | ✅ 在 v0.40 中修复 | ❌ 未追踪 |
| **Gemma4:26b** | ❌ 未追踪 | ❌ 未追踪 | ❌ 未追踪 | ⚠️ 特殊 Token bug | ❌ 未追踪 |
| **ministral-3b / granite-4.0** | ✅ DCP+MTP 组合下 NaN logits | ❌ 未追踪 | ✅ Metal/hexagon 修复 | ❌ 未追踪 | ❌ 未追踪 |

**模型覆盖排行榜：**

| 排名 | 项目 | 优势 |
|------|---------|----------|
| 🥇 | **llama.cpp** | 模型覆盖最广；新模型支持响应最快；单日内完成 Qwen4 和 GLM-5.3 融合 |
| 🥈 | **vLLM** | DeepSeek V4 Flash、Kimi K3.1、Qwen3.8-Flash-Next、DeepSeek V3.2 DP |
| 🥉 | **Ollama** | Inkling 2 mini、gpt-oss、MLX 版 Qwen4、ministral-3 |
| 4 | **SGLang** | T-Head PPU 路线图、AOT KV-Cartridge 前缀缓存 |
| 5 | **Unsloth** | Qwen4 MTP 训练、MiniMax-H3-Image int8 |

**核心结论**：llama.cpp 在新模型支持上响应最快，vLLM 在分布式推理（DP/PP）上领先，SGLang 在前缀缓存架构上有优势，Ollama 和 Unsloth 侧重于面向开发者的集成而非模型覆盖广度。

---

## 4. 性能前沿

性能投入集中在四个方向，按活跃度排序：

### 4.1 KV 缓存架构（🔥 最热）

| 项目 | 投入方向 |
|---------|-----------|
| **vLLM** | Session 感知的 KV 缓存提示 RFC（#52113）、MTP 前缀缓存命中率分析 |
| **SGLang** | 通过 KV-Cartridge 实现 AOT Pinned Prefix Caching（#53151）、radix 淘汰策略修复 |
| **llama.cpp** | FP8 keys + FP4 values 混合量化（#54780）、qwen4exp 的 QSA KV 映射文件 |
| **Ollama** | 二分查找聊天截断（#20301）、`/api/ps` 缓存大小上报 |

### 4.2 量化 — KV 缓存 + 权重（🔥 热门）

| 项目 | 侧重点 |
|---------|-------|
| **vLLM** | DeepSeek-V4 FP8 W8A8、MoE 后端在 Blackwell SM120 上的统一 |
| **SGLang** | MoE 的 128-tile Marlin 填充、FP8/FP4 KV 缓存配方、Qwen4Exp 单核 SWA |
| **llama.cpp** | PowerVR Vulkan（实验性）、AMD RADV 提示词处理 9% 提升、AArch64 NEON Q5_K/Q6_K 提速 2.24 倍 |
| **Unsloth** | 非融合核的 GGUF LoRA int8、gfx1151 上 MiniMax-H3-Image int8（Windows 下 1.27 倍） |

### 4.3 分布式 / 分解式服务

| 项目 | 侧重点 |
|---------|--------|
| **vLLM** | DeepSeek V3.2 DP OOM 修复（8 节点）、KV Connector 引擎 ID 同步、CuMem 分配器竞态 |
| **SGLang** | PP 早期 prefill 阶段排队、T-Head PPU 支持路线图、Agent 缓存调度 |
| **llama.cpp** | 缓冲区释放时 RPC 图 UID 失效、多 GPU 规划修复 |
| **Unsloth** | 超出主机内存的 GGUF 层磁盘分层 |

### 4.4 内核 / 后端优化

| 项目 | 侧重点 |
|---------|--------|
| **llama.cpp** | Metal MoE 卸载提速 2 倍、Intel Arc 上 Vulkan coopmat、Hexagon bf16 修复、AArch64 NEON 提速 2.24 倍 |
| **SGLang** | CuTe DSL GDN 解码向量化、pre-Hopper 的 QSA Triton 后备、HIP 上融合 GDN |
| **Ollama** | Qwen4 的 MLX 自定义 Metal 核函数、DFlash2 批处理服务、GPU 看门狗恢复 |
| **Unsloth** | 视频降噪器 3.95→2.73 秒/步、Windows RTX 5070 Ti 上 PolyStrata MoE |

### 4.5 流式输出 & API 效率（Ollama 特有，但值得关注）

Ollama 修复了流式输出路径中**三次二次复杂度回归**（工具调用参数、响应文本、工具调用扫描），并将测试套件运行时间从 72 秒缩短到 15 秒。这代表了在一个通常侧重硬件加速的项目中难得一见的算法复杂度治理。

---

## 5. 层级定位

六个项目各自占据推理技术栈的不同层级，在边界处存在一定重叠：

```
┌─────────────────────────────────────────────────────────┐
│  网关 / 抽象层                                          │
│  LiteLLM — 多模型路由、成本控制、认证                   │
│  ┌───────────────────────────────────────────────────┐  │
│  │  本地运行时层                                      │  │
│  │  Ollama — 开发者友好、以 MLX 为先                 │  │
│  │  llama.cpp — 跨平台、硬件无关                     │  │
│  │  ┌─────────────────────────────────────────────┐  │  │
│  │  │  推理服务器层                                │  │  │
│  │  │  vLLM — 高吞吐、分布式、                   │  │  │
│  │  │         NVIDIA / Blackwell 优先             │  │  │
│  │  │  SGLang — RadixCache、前缀缓存、            │  │  │
│  │  │             结构化输出                       │  │  │
│  │  │  ┌───────────────────────────────────────┐  │  │  │
│  │  │  │  训练 / 微调层                         │  │  │  │
│  │  │  │  Unsloth — QLoRA、GGUF LoRA、MTP      │  │  │  │
│  │  │  └───────────────────────────────────────┘  │  │  │
│  │  └─────────────────────────────────────────────┘  │  │
│  └───────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────┘
```

| 层级 | 主要项目 | 竞争边界 |
|-------|-----------------|---------------------|
| **网关层** | LiteLLM | 多模型路由、成本管理、认证；与 PortKey、Helicone 等竞争 |
| **本地运行时层** | Ollama、llama.cpp | Ollama 侧重开发者体验 + MLX；llama.cpp 侧重可移植性 + 硬件广度 |
| **推理服务器层** | vLLM、SGLang | vLLM 在 NVIDIA/大 GPU 优化上领先；SGLang 在前缀缓存和结构化输出上领先 |
| **训练 / 微调层** | Unsloth | QLoRA/LoRA 微调；GGUF LoRA int8 工作在其他项目中无对应实现 |

**值得注意的重叠区域：**
- **llama.cpp ↔ Ollama**：Ollama 将 llama.cpp 作为后端嵌入；今天的 Metal 优化（#34165）同时影响两者
- **vLLM ↔ SGLang**：两者在数据中心推理工作负载上直接竞争；差异化在于 vLLM 的 NVIDIA 深度 vs SGLang 的 RadixCache 架构
- **Unsloth ↔ llama.cpp**：Unsloth 微调的 GGUF 模型流入 llama.cpp 进行推理——存在流水线依赖关系
- **LiteLLM ↔ vLLM/SGLang**：LiteLLM 可以代理到 vLLM 或 SGLang 后端；并非直接竞争

---

## 6. 趋势信号

### 信号 1：KV 缓存成为新的内存层级
整个生态系统同时在 KV 层重新设计缓存——前缀缓存、会话复用、FP4/FP8 混合量化、AOT Cartridge。这反映出从**单轮推理向多轮 Agent 推理**的转变，其中上下文复用已成为吞吐量的主导因素。基础设施工程师应将 KV 缓存设计视为容量规划中的头等大事。

### 信号 2：硬件多样性加速突破 NVIDIA 边界
本期报告在单一时间窗口内涵盖了 AMD MI355X、T-Head PPU、Intel XPU、PowerVR Vulkan、Apple Metal/MLX 和 ARM NEON 的活动。对于边缘/嵌入式场景，NVIDIA 优先的时代已经结束；NVIDIA 仍主导数据中心。**应用开发者应预期支持多个后端**并为后端抽象进行架构设计。

### 信号 3：静默数据损坏成为最高风险
vLLM（CuMem 分配器竞态）和 SGLang（统一内存 KV 写入失败）都存在 bug，会产生外观正确但内容实际有误的输出。这类问题比崩溃更难检测，代表了一种新型的生产风险。**在生产环境中运行 vLLM 或 SGLang 的团队应审查这些特定配置**并实现输出校验层。

### 信号 4：投机解码走向成熟但仍脆弱
MTP（Multi-Token Prediction）已在 vLLM、llama.cpp、Ollama 和 Unsloth 的 Qwen4 上落地——但每个实现都有独立 bug（vLLM：DCP+MTP 组合下 NaN logits；llama.cpp：draft-mtp ≥2 时非法内存访问；Ollama：Windows ROCm TDR）。**投机解码与新架构交互的复杂性意味着，保守部署应在 Q1 2026 补丁落地前在 Qwen4 上禁用投机解码**。

### 信号 5：微调和推理在 GGUF 上汇聚
Unsloth 的 GGUF LoRA int8 工作、llama.cpp 的 GGUF 工具链（moe-cache-tune.py、KV 映射）以及 vLLM 对 Qwen4 GGUF 的支持，共同释放出一个信号：**GGUF 生态系统正在成为训练（Unsloth）和推理（所有引擎）之间的桥梁**。GGUF 有望成为量化模型在各层之间交换的标准格式。

### 信号 6：安全补丁已进入持续交付模式
LiteLLM 在发布后数小时内发布了 OpenSSL 补丁（CVE），Unsloth 修复了 Studio 网页搜索中的 API 密钥泄露问题。当网关和开发者工具层成为生产部署目标后，**安全审查压力正在增加**。团队应立即更新 LiteLLM Docker 镜像。

### Agent / 应用开发者应关注的事项

| 关注项 | 原因 | 时间线 |
|-----------|-----|----------|
| **vLLM v0.35.x on Blackwell** | 首次全面支持 Kimi K3.1 Pro + DeepSeek V4 Flash；重大模型新增 | 1–2 周 |
| **SGLang RadixCache AOT KV-Cartridges** | 可能消除已知提示词模板的 Agent 流水线中重复 prefill 开销 | 2–4 周 |
| **llama.cpp Qwen4 回归问题** | qwen4exp 在 Windows/16GB 显存上存在多个问题；暂缓生产更新 | 1–2 周 |
| **SGLang Agentic Cache Scheduling** | 多轮 KV 复用路线图；有望显著降低 Agent 延迟 | 1–3 个月 |
| **Unsloth Intel XPU bf16 训练** | 阻止了在 Intel Arc/BGP 上进行微调；修复 PR 正在 review 中 | 2–4 周 |
| **Ollama 流式输出二次复杂度修复** | 三次流式路径线性复杂度修复；对高频 Agent 循环意义重大 | 下一版本 |
| **LiteLLM OpenSSL 3.5.10** | Docker 镜像中的安全补丁；立即更新 | 立即 |
| **SGLang 上 AMD MI355X ROCm** | Muse Spark SWA PR 合入后预期有显著吞吐提升 | 2–4 周 |

---

## 各项目详细报告

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

<think>` 块内发出导致非流式解析失败。工具调用可靠性至关重要时，优先选择流式模式或禁用 `--reasoning-parser qwen3`。

5. **前缀缓存 + MTP**：MTP 会意外降低前缀缓存命中率，需要在依赖共享前缀的工作负载吞吐量估算中考虑这一因素。

### 近中期机会

6. **AMD ROCm 部署**：Qwen3.8-Flash-Next 在 MI355X 和 Muse 上的优化正在进行中，这些改进将显著提升吞吐量表现。

建议在这些 PR 合并后重新进行基准测试。

7. **RTX 5090 / SM120**：融合 MoE 后端的整合工作将简化配置并可能提升性能，在 Blackwell 桌面 GPU 上运行 MoE 模型时应关注这一进展。

8. **Agentic KV 重用**：会话感知的 KV 缓存建议 RFC 可以大幅降低多轮 Agentic 管道的延迟，欢迎贡献用例需求。

9. **自由线程 Python (3.14t)**：安装路径正在改善，GIL-free 服务场景的早期采用者应持续关注进展。
</think>


### 🟡 已知问题

| 问题 | 描述 | 状态 |
| - | - | - |
| **sm_80 上 DeepSeek-V4 Flash** | `deepgemm-src` 断言失败导致 `CausalLMMatrix::kernel` 初始化中止。 | Open; #40851 |
| **DCP + MTP NaN logits** | Qwen3.6-35B 上投机解码 + 多 token 预测组合产生 NaN logits，导致输出截断。 | Open; #72719 |
| **Qwen3.5-35B-A3B-FP8 推理区发出 XML tool-call 标记** | 非流式解析器解析失败。 | Open; #39056 |
| **流式 tool_calls 空 type 字段** | 最后一个流式块包含非空 `tool_calls`，但 `type` 字段为空 → 验证错误。 | Open; #38603 |
| **CuMem 分配器 wake_up 竞态** | `CuMemAllocator.wake_up()` 中 `is_asleep` 在主机备份副本完成前被清除。 | PR pending; #64465 |
| **H200 上模型加载 OOM** | DeepSeek V3.2 DP 在 8 DP rank 时因 "No available memory for cache blocks" 失败。 | PR pending; #72722 |

### 🟢 已修复问题

- KV Connector 引擎 ID 在 PCP rank 间同步（#62916）
- NVIDIA 机密计算下 CPU offload 时序问题（#71308）
- 聊天合并中多模态 embedding 大小校验（#72237）

---

## 6. 对应用开发者的影响

### 立即行动项

1. **Blackwell + AMD MI355X 用户**：v0.35.0 为 Kimi K3.1 Pro 提供了一流支持，包含专门优化。建议这些目标用户升级。

2. **A100/A800 (sm_80) DeepSeek-V4 Flash 用户**：当前 nightly 镜像初始化失败。在 `deepgemm-src` 断言问题解决前（#40851），避免将 `--remote-generation-url` 与 DeepSeek-V4 Flash 配合使用。

3. **结构化输出 + 投机解码组合**：Qwen3.6-35B 上 DCP + MTP 组合会产生 NaN logits（#72719）。在生产环境中避免此特定配置，直至补丁发布。

4. **Qwen 模型工具调用**：`<think>` 块内发出 XML tool-call 标记导致非流式解析失败（#39056）。当工具调用可靠性至关重要时，优先使用流式模式或禁用 `--reasoning-parser qwen3`。

5. **前缀缓存 + MTP**：MTP 会意外降低前缀缓存命中率（#38182）——在使用共享前缀的工作负载进行吞吐量估算时需考虑此因素。

### 近中期机会

6. **AMD ROCm 部署**：MI355X 上 Qwen3.8-Flash-Next 和 gfx942 上 Muse Spark 的主动优化（#59575、#64018）表明显著吞吐量提升将在数周内落地。待这些 PR 合并后重新测试基准。

7. **RTX 5090 / SM120**：融合 MoE 后端整合工作（#71480）将简化配置并可能提升性能——如在 Blackwell 桌面 GPU 上运行 MoE 模型，请跟踪此 RFC。

8. **Agentic KV 重用**：会话感知 KV 缓存建议 RFC（#52113）可大幅降低多轮 agentic 管道的延迟。欢迎贡献用例需求。

9. **自由线程 Python (3.14t)**：安装路径正在改善（#28762）。早期采用者应关注 GIL-free 服务场景的进展。

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese while preserving the Markdown structure, URLs, code references, and technical terms exactly as they are. I need to translate only the narrative text, not technical identifiers.

Let me translate this carefully, maintaining the technical register appropriate for a Chinese developer newsletter.
</think>


# SGLang 日报 — 2026-12-09

## 1. 今日要点

CI 基础设施仍在持续优化中，CUDA 核心转储追踪器（#26340，424 条评论）和不稳定测试监控工作流（#42752，348 条评论）推动了持续集成的改进。功能层面，社区正在推进面向 MoE 架构的专家感知解码批处理、FP8/FP4 混合 KV 缓存方案，以及宏大的 Physical AI/机器人服务路线图。与此同时，新的 Rust 迁移 RFC 预示着长期基础设施层面的演进方向。

---

## 2. 版本发布与破坏性变更

过去 24 小时内无新版本发布。

---

## 3. 新模型与硬件支持

| 项目 | 描述 | 链接 |
|------|-------------|------|
| **T-Head PPU（镇武 810/810E/M890P）** | 为阿里巴巴自研加速器开放了 SGLang 一线支持路线图，目标在近期发布周期内完成上游适配。 | [#37519](https://github.com/sgl-project/sglang/issues/37519) |
| **FP8 keys + FP4 values KV 缓存** | 提出混合量化 KV 缓存方案（FP8 keys，FP4 values），在最小精度损失下降低内存占用。 | [#54780](https://github.com/sgl-project/sglang/issues/54780) |
| **DeepSeek-V4-Pro on AMD MI35x** | 新增 DeepSeek-V4-Pro 在 AMD MI355X 上的夜间基准测试，扩大 ROCm 服务覆盖范围。 | [PR #55634](https://github.com/sgl-project/sglang/pull/55634) |
| **Intel XPU 权重缓存守护进程** | 权重缓存守护进程（亚秒级热重启）现已支持 Intel XPU，可在 Intel GPU 上实现服务器快速重启。 | [PR #54966](https://github.com/sgl-project/sglang/pull/54966) |

---

## 4. 性能与优化

| 类别 | 变更 | 详情 | 链接 |
|----------|--------|---------|------|
| **KV Cache / Prefix** | 通过 KV-Cartridges 实现 AOT 固定前缀缓存 | 提案将已知提示前缀作为持久化"数据盒"预填充到 `RadixCache`，减少重复 prefill 开销。 | [#53151](https://github.com/sgl-project/sglang/issues/53151) |
| **MoE 量化** | GPTQ/AutoRound Marlin 的 128-tile 中间填充 | 将中间 GEMM 维度填充至 128 的倍数，启用更宽的 kernel，减少 MoE 层的 kernel 启动开销。 | [PR #56585](https://github.com/sgl-project/sglang/pull/56585) |
| **Attention** | QSA CUDA Triton 回退 + 零归一化保护 | 为缺少 `flash_attn` 的 pre-Hopper GPU（SM89/L20）添加 Triton decode 路径，修复稀疏注意力后端上的非法内存访问。 | [PR #56583](https://github.com/sgl-project/sglang/pull/56583) |
| **Attention** | 向量化 CuTe DSL GDN decode kernel | 新增 BF16/FP16 state pool 支持；为门控差分网络向量化 decode 路径。 | [PR #52095](https://github.com/sgl-project/sglang/pull/52095) |
| **PP / Disagg** | PP 早期 prefill 阶段排队 | 在 forward 完成后立即将 prefill 阶段最后一个 KV chunk 排队，重叠通信与计算。 | [PR #56597](https://github.com/sgl-project/sglang/pull/56597) |
| **AMD GPU** | HIP 上的 GDN 融合 decode projection | 在 ROCm 上启用融合 GDN decode projection + Conv1D，此前仅支持 CUDA。 | [PR #41677](https://github.com/sgl-project/sglang/pull/41677) |
| **AMD GPU** | Muse Spark gfx950 单 kernel SWA 验证 | 将 2-kernel split-KV + reduce 路径合并为单 kernel，将 MI355X 上每个 step 的额外 kernel 调用减少 46 次。 | [PR #56478](https://github.com/sgl-project/sglang/pull/56478) |
| **Router GEMM** | MiniMax-M3 tiny GEMM 行数上限 | 将 tiny GEMM 路径的行数上限设为可调参数，避免小 batch size 下 cuBLAS split-K 开销，每 decode step 节省一次 kernel 启动。 | [PR #56184](https://github.com/sgl-project/sglang/pull/56184) |

---

## 5. 稳定性与回归

| 严重程度 | 问题 | 描述 | 状态 | 链接 |
|----------|-------|-------------|--------|------|
| **🔴 严重** | Unified-memory PD KV 写入错误 | 使用 `--enable-unified-memory` 时，prefill 将 KV 注册为一个 Mooncake 区域；当 decode 以不同 attention TP size 运行时，`send_kvcache_slice` 静默成功但实际未写入 KV，导致静默数据损坏。 | 新增，open | [#56527](https://github.com/sgl-project/sglang/issues/56527) |
| **🔴 严重** | Qwen4 greedy 输出发散 | 在空闲 H200 上关闭投机解码后，重复 greedy 请求在全部 8 个测试 prompt 上产生不同输出，表明存在非确定性行为。 | 新增，open | [#56486](https://github.com/sgl-project/sglang/issues/56486) |
| **🟠 高** | FP4 KV 缓存精确召回率下降 | `fp4_mx_block16` 在 32k 上下文长度下精确召回率严重下降（10/32 正确 vs. BF16 的 32/32），表明混合精度 KV 缓存存在正确性回归。 | Open | [#56197](https://github.com/sgl-project/sglang/issues/56197) |
| **🟠 高** | LoRA torch-native decode CUDA graph 损坏 | 异构秩 LoRA 适配器（`r < max_lora_rank`）因内存池布局错误产生损坏输出；修复 PR 已就绪。 | 修复 PR open | [PR #56598](https://github.com/sgl-project/sglang/pull/56598), [#56520](https://github.com/sgl-project/sglang/issues/56520) |
| **🟡 中** | HiCache 权重重载后 KV 陈旧 | v1.0.0 中 `update_weights_from_disk(flush_cache=True)` 仍会重新加载陈旧的 KV 条目，而非真正刷新缓存。 | Open | [#56109](https://github.com/sgl-project/sglang/issues/56109) |
| **🟡 中** | Radix 驱逐策略忽略优先级标记 | `--schedule-low-priority-values-first` 在 `radix_eviction_policy=priority` 时被忽略，导致最高优先级前缀被优先驱逐。 | Open | [#52423](https://github.com/sgl-project/sglang/issues/52423) |
| **🟡 中** | 确定性推理 + repetition penalty 崩溃 | `--enable-deterministic-inference` 配合 `repetition_penalty` 在 granite-4.0-h 上引发 `InternalTorchDynamoError`，错误发生在 `apply_scaling_penalties` 中。 | 已关闭（长期无活动） | [#43061](https://github.com/sgl-project/sglang/issues/43061) |
| **🟢 低** | Kimi-K3 marker 被从 answer body 中剥离 | `--reasoning-parser kimi_k3` 从整个 answer 中剥离 channel marker，而非仅剥离框架 marker，导致包含 `<|close|>response<|>` 字符串的 JSON 输出被破坏。 | Open | [#52612](https://github.com/sgl-project/sglang/issues/52612) |

---

## 6. 对应用开发者的影响

| 领域 | 影响 |
|------|-------------|
| **可靠性** | 严重的 unified-memory PD bug（#56527）可在多-TP decode 配置下静默损坏答案；在修复上线前，避免在混用 attention TP size 时使用 `--enable-unified-memory`。 |
| **确定性** | Qwen4 在 H200 上表现出非确定性 greedy 输出（#56486）；如需可复现性，建议暂缓 Qwen4 部署或密切关注修复进展。 |
| **内存** | FP4 KV 缓存（#56197）目前在长上下文上召回率严重下降；BF16 或 FP8 仍是生产环境的安全选择，直至问题解决。 |
| **LoRA** | 如使用异构秩 LoRA 适配器配合 `--lora-backend torch_native`，请立即应用 [PR #56598](https://github.com/sgl-project/sglang/pull/56598) 中的修复，以避免输出损坏。 |
| **CI / 运维** | CI 不稳定测试追踪器（#42752）和 CUDA 核心转储监控（#26340）表明基础设施正在积极投入；未来数周内 CI 静默失败预计减少，崩溃诊断质量将提升。 |
| **路线图** | Physical AI / 机器人服务路线图（#53203）预示 SGLang 将扩展至 LLM 文本服务之外；具身 AI 领域的早期采用者建议参与设计讨论。 |
| **量化** | 混合 FP8/FP4 KV 缓存方案（#54780）和 128-tile Marlin 填充（#56585）表明内存高效 MoE 服务持续获得投入；请关注稳定功能版本的发布。 |

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

<think>The user wants me to translate this llama.cpp daily digest from English to Simplified Chinese. I need to:

1. Translate all the content while preserving the exact Markdown structure
2. Keep URLs, issue numbers, code spans, file paths, etc. in their original form
3. Use natural technical Chinese register
4. Output ONLY the translation, no preamble or fences

Let me work through this section by section.

**Title**: llama.cpp Daily Digest — 2026-12-09
= llama.cpp 每日摘要 — 2026年12月9日

**Today's Highlights** → 今日要点

**Paragraph**: 
"llama.cpp 项目持续快速推进后端多样化，今日最值得关注的更新是 PowerVR GPU 的实验性 Vulkan 支持（b13097）和 SYCL XMX 类型支持的重大进展（b13093）。在服务器端，一个关键修复确保了模型加载期间 stop 请求能够被正确响应（b13091），同时新增的下载进度通知系统帮助路由客户端追踪模型获取进度。Apple Metal 获得了一个内存优化，在统一内存硬件上实现了最高 2 倍的 MoE 卸载加速。

**Releases & Breaking Changes** → 发布与重大变更

**Table headers**: Commit, Description, Link → 提交, 描述, 链接

**b13091 row**:
- **Server: keep stop request during model load** → **服务器：模型加载期间保留 stop 请求**
- "Previously, a stop request made while the model was loading would be lost, causing the server to hang indefinitely. This is now fixed." → "此前，模型加载期间发送的 stop 请求会丢失，导致服务器无限挂起。此问题现已修复。"

**b13095 row**:
- **RPC: invalidate cached graph UIDs on client buffer free** → **RPC：客户端 buffer 释放时清除缓存图 UID**


- "Server and client had different cached graph strategies. Server properly discarded cached graphs on FREE_BUFFER, but client retained stale UIDs, leading to compute failures during subsequent operations." → "服务器和客户端的缓存图策略存在不一致。服务器在 FREE_BUFFER 时正确丢弃了缓存图，但客户端保留了过期的 UID，导致后续操作时计算失败。"

**b13084 row**:
- **Server: notify download progress for router clients** → **服务器：向路由客户端通知下载进度**
- "当模型实例在加载过程中下载文件（例如 draft-mtp 模型）时，进度现在会报告给路由客户端，而不是显示为冻结状态。" → "When a model instance downloads files (e.g., draft-mtp models) during loading, progress is now reported to router clients instead of appearing frozen."

**New Model & Hardware Support** → 新型号与硬件支持

**PowerVR GPUs (Experimental)** section explores Vulkan backend capabilities for Imagination Technologies PowerVR GPUs. Key limitations include enforcing 64 SGS due to 128 SGS support gaps in specific f16-aligned flash attention shaders, and skipping operations like GGML_OP_CONCAT and asynchronous submissions that trigger driver complications.

**SYCL XMX Enablement 2/4** continues type support work for Intel XMX (Xe Matrix Extensions) in the SYCL backend, building on previous collaborative infrastructure development. The CUDA Inkling 2 Loop-Controller in b13089 optimizes input reading through in-place operations and advanced prefetching strategies for initial token blocks.

Qwen4 and qwen4exp recurrent layers receive significant optimizations through b13088, which fuses GDN (gated delta net) convolution state and prologue chains. This consolidates tensor operations across Qwen3.5/3.6, Qwen4, and qwen4exp model variants, reducing computational overhead.

The performance table highlights Metal's memory optimization, eliminating redundant tensor copy operations for Mixture of Experts models on unified memory systems. Key performance metrics include GGML-CPU chunk size rounding fixes, WebGPU CUMSUM corrections, and Hexagon qf32 branch handling improvements.

Notable open PRs showcase substantial performance gains: AArch64 NEON quantization kernels demonstrate up to 2.24x throughput on TSV110, Vulkan Intel support enables coopmat on Arc Alchemist graphics, and CUDA optimizes hyperconnection weight fusion.

Additional performance work includes Vulkan RADV driver improvements, sigmoid-scale-hyperconnection fusion for DeepSeek and GLM models, and ARM dotprod Q5_0 4x4 repack optimizations. Tooling enhancements like moe-cache-tune.py and QSA K/V cache mapping provide infrastructure improvements, while recent stability fixes address memory management issues with RAM-limited systems.

The Vulkan workaround for RX 9070 XT and SYCL F16 NaN handling offer targeted solutions for specific hardware configurations. Active debugging continues on Metal output corruption, CUDA memory access, ROCm allocation, and greedy output inconsistencies across different batching scenarios.

The Vulkan memory eviction problem on Windows AMD Strix Halo APUs and server prompt cache contamination under concurrent load represent critical stability concerns requiring immediate attention.
</think>


# llama.cpp 每日摘要 — 2026年12月9日

## 今日要点

llama.cpp 项目持续快速推进后端多样化，今日最值得关注的更新是 **PowerVR GPU 的实验性 Vulkan 支持**（b13097）和 **SYCL XMX 类型支持的重大进展**（b13093）。在服务器端，一个关键修复确保了模型加载期间 stop 请求能够被正确响应（b13091），同时新增的下载进度通知系统帮助路由客户端追踪模型获取进度。Apple Metal 获得了一个内存优化，在统一内存硬件上实现了 **最高 2 倍的 MoE 卸载加速**。

---

## 发布与重大变更

| 提交 | 描述 | 链接 |
|--------|-------------|------|
| `b13091` | **服务器：模型加载期间保留 stop 请求** — 此前，模型加载期间发送的 stop 请求会丢失，导致服务器无限挂起。此问题现已修复。 | [#33901](https://github.com/ggml-org/llama.cpp/pull/33901) |
| `b13095` | **RPC：客户端 buffer 释放时清除缓存图 UID** — 服务器已在 `FREE_BUFFER` 时丢弃缓存图，但客户端仍保留了过期的 UID，导致后续操作计算失败。 | [#34054](https://github.com/ggml-org/llama.cpp/pull/34054) |
| `b13084` | **服务器：向路由客户端通知下载进度** — 当模型实例在加载过程中下载文件（如 draft-mtp 模型）时，进度现在会报告给路由客户端，而非显示为冻结。 | [#33835](https://github.com/ggml-org/llama.cpp/pull/33835) |

---

## 新型号与硬件支持

**PowerVR GPU（实验性）** — b13097 为 Imagination Technologies PowerVR GPU 引入了 Vulkan 后端支持。关键限制：
- 由于部分 f16 对齐的 flash attention shader 缺少 128 SGS 支持，强制使用 64 SGS（SIMD 组大小）
- 跳过 `GGML_OP_CONCAT` 和会触发驱动问题的异步提交

**SYCL XMX 启用 2/4** — b13093 为 SYCL 后端的 Intel XMX（Xe Matrix Extensions）完成了类型支持，接续 #32730 的工作。剩余部分（#32733）共享核心基础设施。

**CUDA Inkling 2 循环控制器** — b13089 为 Inkling 2 循环控制器输入添加了就地读取支持，并从 token 0 块开始优化预取。

**Qwen4/qwen4exp 循环层** — b13088 为 Qwen3.5/3.6、Qwen4 和 qwen4exp 融合了 GDN（gated delta net）卷积状态和前导链，将 CONCAT、store 和卷积操作整合在一起。

---

## 性能与优化

### 今日合并

| 领域 | 变更 | 影响 | 链接 |
|------|--------|--------|------|
| **Metal（Apple）** | 统一内存上避免冗余 blit 拷贝 | **MoE 卸载最高加速 2 倍** — 消除每次生成时数千次冗余的 `ggml_metal_set_tensor_async`/`ggml_metal_get_tensor_async` 调用；gpt-oss-20b 128-token 运行显示有 106.3 GiB 不必要的 expert 权重传输 | [#34165](https://github.com/ggml-org/llama.cpp/pull/34165) |
| **GGML-CPU** | MUL_MAT 块大小取整到偶数 | 修复了 NUMA 或低块大小场景下 `num_rows_per_vec` 为奇数时 matmul 失败的问题 | [#33541](https://github.com/ggml-org/llama.cpp/pull/33541) |
| **WebGPU** | CUMSUM 使用行步长，在多 dispatch 维度之外索引 | 修复多维张量运算的正确性问题 | [#34005](https://github.com/ggml-org/llama.cpp/pull/34005) |
| **Hexagon** | 避免 hvx_copy 中 qf32 分支 PHI 错误编译 | 修复 HEXAGON_Tools 21.0.04 下的错误代码生成 | [#34016](https://github.com/ggml-org/llama.cpp/pull/34016) |

### 待合并 PR（值得关注的）

| 领域 | 变更 | 报告收益 | 链接 |
|------|--------|---------------|------|
| **AArch64 NEON** | Q4_K、Q5_K、Q6_K、Q8_K 的新量化内核 | TSV110 上 **最高 2.24 倍吞吐量**，测试工具 test-quantize-perf | [#33679](https://github.com/ggml-org/llama.cpp/pull/33679) |
| **Vulkan（Intel）** | Arc Alchemist dGPU 上启用 coopmat | 寄存器溢出修复后启用协作矩阵路径；Xe1 coopmat 之前因速度较慢而禁用 | [#32706](https://github.com/ggml-org/llama.cpp/pull/32706) |
| **CUDA** | 融合超连接 pre/post 权重 | GLM-5.3-Flash 每个 token 减少 180 次 kernel 启动到 1 次 | [#34052](https://github.com/ggml-org/llama.cpp/pull/34052)（已关闭） |
| **Vulkan（AMD）** | RADV：RDNA3 上禁用 cm1 MMQ 魔法偏差 | RADV 上最多 9% 提示处理提升（对比 AMD 闭源驱动） | [#33651](https://github.com/ggml-org/llama.cpp/pull/33651) |
| **DeepSeek4 / GLM-5.3** | 融合 `SIGMOID → SCALE → HC_POST` 链 | 重新启用自 #31028 以来因新版层模式而中断的 HC 融合 | [#33710](https://github.com/ggml-org/llama.cpp/pull/33710)（已关闭） |
| **ARM dotprod** | Q5_0 4x4 重打包内核 | 防止 ARM 上 Q5_0 张量回退到标量 vec_dot 路径 | [#34177](https://github.com/ggml-org/llama.cpp/pull/34177) |

### 脚本与工具

| 工具 | 增强 | 链接 |
|------|-------------|------|
| `moe-cache-tune.py` | 现支持 `--ple` 和 `--shard` 参数 | [#34176](https://github.com/ggml-org/llama.cpp/pull/34176) |
| **QSA K/V 缓存** | 通过 `LLAMA_KV_MMAP_DIR` 映射到稀疏文件，用于 Qwen4exp | 大上下文场景下全 KV 卸载的替代方案 | [#34174](https://github.com/ggml-org/llama.cpp/pull/34174) |

---

## 稳定性与回归

### 今日修复

| 问题 | 严重性 | 描述 | 修复 |
|-------|----------|-------------|-----|
| **#33970**（已关闭）| 高 | `--cache-ram` 在内存紧张机器上驱逐了 mmap 的 `--n-cpu-moe` expert，导致请求从秒级变为分钟级 | 已合并修复；默认 8192 MiB 行为已纠正 |

### 可用变通方案

| 问题 | 严重性 | 描述 | 变通方案 |
|-------|----------|-------------|------------|
| **#34131**（已关闭）| 高 | RX 9070 XT（gfx1201）Vulkan 在 AMD 驱动 32.0.32029.2010 上 coopmat 输出乱码 | `GGML_VK_DISABLE_COOPMAT=1` |
| **#30892**（已关闭）| 中 | SYCL F16：密集 Qwen3.8-27B Q4_K_M 输出 NaN；融合 GEMM off 可修复 | 对受影响的 Intel Arc Pro B70 禁用融合 GEMM |

### 活跃问题

| 问题 | 严重性 | 描述 | 链接 |
|-------|----------|-------------|------|
| **#33854** | 高 | Metal：granite-4.0-1b 在提示词 ≥24 token 时输出乱码（`@@@@`/`!!!!`）；第 3 块 GPU batch 是触发条件。CPU 输出正确 | [#33854](https://github.com/ggml-org/llama.cpp/issues/33854) |
| **#33673** | 高 | CUDA：Qwen4-35B-A3B（qwen4exp）上 draft-mtp 深度 ≥2 时非法内存访问，MTP 回放路径 | [#33673](https://github.com/ggml-org/llama.cpp/issues/33673) |
| **#34093** | 中 | ROCm：7900XTX + 32GB RAM 加载 Qwen4 35B A3B 时无法分配 buffer | [#34093](https://github.com/ggml-org/llama.cpp/issues/34093) |
| **#33751** | 中 | Qwen4-35B-A3B 贪婪输出取决于提示词批分割（`-ub`）；`/v1/chat/completions` 与 `/completion` 结果不同 | [#33751](https://github.com/ggml-org/llama.cpp/issues/33751) |
| **#32124** | 中 | Windows AMD Strix Halo（APU）Vulkan：空闲权重约 1.5 秒内从 device-local 内存中被驱逐 | [#32124](https://github.com/ggml-org/llama.cpp/issues/32124) |
| **#27148** | 中 | 服务器提示词缓存在并发负载下将无关对话内容恢复到新的 slot 中 | [#27148](https://github.com/ggml-org/llama.cpp/issues/27148) |

---

## 对应用开发者的意义

1. **Apple Silicon MoE 部署获得显著提升** — Metal 内存优化（PR #34165）消除了统一内存硬件（M 系列芯片）上 MoE 模型冗余的张量拷贝操作。如果你在使用 `--moe-cache-mib` 运行 MoE 模型，预期延迟和内存带宽使用将大幅降低。

2. **Qwen4exp 支持日趋成熟** — GDN 卷积状态融合（b13088）和新的 `LLAMA_KV_MMAP_DIR` 选项（#34174）表明项目持续投资于 Qwen4 和 qwen4exp 支持。对于大上下文应用，映射的 K/V 缓存提供了超越设备内存限制的路径。

3. **PowerVR 现已可通过 Vulkan 访问** — 虽然是实验性支持，但 Imagination Technologies PowerVR GPU（常见于嵌入式/IoT 设备）现在可以通过 Vulkan 运行 llama.cpp 工作负载。早期采用者应谨慎测试并报告问题。

4. **Stop 请求处理已改进** — b13091 中的修复解决了模型加载时停止会导致服务器挂起的长期问题。如果你使用动态模型加载并支持取消，这是必升版本。

5. **Intel Arc Alchemist 可用 coopmat** — Vulkan 协作矩阵路径现已启用在 Intel Arc Alchemist dGPU（Xe1）上，这应该能提升这些设备上的矩阵乘法性能。

6. **关注 Qwen4 回归问题** — 多个活跃问题（#33673、#33751、#34093）涉及 Qwen4-35B-A3B 和 qwen4exp。如果你在运行这些模型，更新生产系统前请充分测试。

---

*摘要基于提交范围 b13084–b13097 生成。近24小时活动：10 次提交、30+ 问题更新、233 个 PR。*

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

<think>The user wants me to translate a technical digest about Ollama from English to Simplified Chinese. I need to:

1. Translate all the content while preserving the exact Markdown structure
2. Use natural technical Chinese, suitable for a Chinese developer newsletter
3. Keep all URLs, link references, code spans, numbers, dates, and identifiers as-is
4. Not wrap the output in markdown fences

Let me translate section by section, maintaining the technical terminology and natural flow.

Key technical terms to consider:
- Ollama (keep as is - it's the product name)
- MLX (keep as is - Apple Silicon ML framework)
- KV cache (keep as is or use 中文术语)
- ROCm (keep as is - AMD ROCm)
- Metal (keep as is - Apple GPU framework)
- DFlash2 (keep as is)
- OpenVINO (keep as is - Intel technology)
- Prometheus (keep as is)
- Strix Halo (keep as is - AMD product)
- VRAM (keep as is or use 显存)
- iGPU (keep as is or use 集成GPU)
- GPU hang/TDR (keep as is with explanation)
- BSOD (keep as is - Blue Screen of Death)
- OOM (keep as is or use 内存溢出)
- PLE tables (keep as is)
- MXFP8 (keep as is)
- QSA sparse attention (keep as is)
- Metal kernels (keep as is)

Let me translate carefully, maintaining the professional technical tone.
</think>


# Ollama 每日简报 — 2026-12-09

## 1. 今日要点

Ollama 今天的开发重点集中在 **MLX runner 在 Apple Silicon 上的稳定性增强**（图片尺寸校验、GPU 看门狗恢复、Metal kernel 回退机制），以及 **API 层效率优化**——针对流式响应路径中的二次时间复杂度字符串操作。社区 PR 正在修复聊天历史截断和 `/api/tags` 磁盘 I/O 的性能回退问题，AMD Strix Halo VRAM 检测修复也处于 review 阶段。

---

## 2. 版本发布与变更

| 项目 | 详情 |
|------|------|
| **暂无新版本** | 过去 24 小时无版本标签。 |
| **gpt-oss 回归问题（已修复）** | 自 0.40.19 起，`gpt-oss:20b` 在 macOS (Apple Silicon) 上加载失败，报 `unknown model architecture: 'gptoss'`。已在 [#20267](https://github.com/ollama/ollama/pull/20267) 中关闭。 |

---

## 3. 新模型与硬件支持

| 类别 | 项目 | 说明 |
|------|------|------|
| **Apple Silicon / MLX** | `inkling-2-mini` 多行验证与 DFlash2 草稿 | PR [#20294](https://github.com/ollama/ollama/pull/20294)：两阶段头评分支持最多 32 行；早期提交机制支持最多 4 个并发请求。 |
| **Apple Silicon / MLX** | Qwen4 自定义 Metal 内核 | PR [#20296](https://github.com/ollama/ollama/pull/20296)：新增超连接粘合层、MoE 路由/专家、MXFP8 投影、共享专家、QSA 稀疏注意力内核；批量 DFlash2 服务，显存缓存有界。 |
| **AMD / ROCm** | Strix Halo iGPU 显存修复 | PR [#19670](https://github.com/ollama/ollama/pull/19670)：移除错误的 host 可用内存上限，避免 0.30+ 容器部署中 VRAM 检测回退（见 [#16462](https://github.com/ollama/ollama/issues/16462)）。 |
| **决策模型** | 决策模型的并行度支持 | PR [#20309](https://github.com/ollama/ollama/pull/20309)：为 `/v1/systemone` 请求启用配置的并行槽位；新增调度器对 decision、completion、embedding 和 MLX 并行度的覆盖。 |
| **推理后端** | Intel OpenVINO 加速（功能请求） | [#2169](https://github.com/ollama/ollama/issues/2169)（95 👍，51 评论）——请求自动检测并使用 OpenVINO 加速 Intel CPU/GPU；暂无 PR。 |

---

## 4. 性能与优化

| 领域 | 改动 | 影响 | PR / Issue |
|------|------|------|------------|
| **Go 测试套件** | 移除实时等待，跳过 fsync，复用 fake 脚本 | **约 72s → 15s**（5 倍提速） | [#20259](https://github.com/ollama/ollama/pull/20259) |
| **流式工具调用参数** | 用 `strings.Builder` 替代 `+=` 拼接 | 大型工具调用（如文件写入）的 **二次复杂度 → 线性复杂度** | [#20306](https://github.com/ollama/ollama/pull/20306) |
| **流式响应文本** | 在 `ResponsesStreamConverter` 中使用 `strings.Builder` | 长推理/响应块的 **二次复杂度 → 线性复杂度** | [#20305](https://github.com/ollama/ollama/pull/20305) |
| **工具调用解析** | 流式工具调用的增量扫描 | 工具调用长度的 **二次复杂度 → 线性复杂度** | [#20307](https://github.com/ollama/ollama/pull/20307) |
| **GGUF 数组字符串** | 复用 8 字节缓冲区而非逐字符串分配 | 大型 tokenizer 数组加载时减少堆内存抖动 | [#20303](https://github.com/ollama/ollama/pull/20303) |
| **MLX `FromValues`** | 小端主机上单次 `memmove` | 消除双重拷贝：逐元素编码 + 库函数拷贝 | [#20304](https://github.com/ollama/ollama/pull/20304) |
| **`/api/tags`** | 未变更 manifest 复用缓存行 | 消除每次调用的 SHA-256 校验、配置读取、模板解析 | [#20302](https://github.com/ollama/ollama/pull/20302)（修复 [#20300](https://github.com/ollama/ollama/issues/20300)） |
| **聊天历史截断** | 二分查找替代线性丢弃检查 | 100 条消息的 `num_ctx=4096` 场景：**93 → 7** 次 `/tokenize` 调用 | [#20301](https://github.com/ollama/ollama/pull/20301)（修复 [#20299](https://github.com/ollama/ollama/issues/20299)） |
| **`/api/ps`** | 每个模型新增 `size_cache` 字段 | 向客户端暴露 KV cache 与循环状态的内存占用 | [#20150](https://github.com/ollama/ollama/pull/20150) |
| **MLX runner** | `DecodeImage` 在分配前预检头部 | 防止恶意图片头部的 GB 级内存分配 | [#20293](https://github.com/ollama/ollama/pull/20293) |
| **MLX runner** | 从中断的 GPU 命令缓冲区恢复 | 防止 macOS GPU 看门狗超时导致的 panic；飞行中的请求返回错误 | [#20291](https://github.com/ollama/ollama/pull/20291) |
| **MLX runner** | 首次 eval 前验证 Metal kernel | 避免 kernel 构建失败导致的 panic；回退到标准计算图 | [#20280](https://github.com/ollama/ollama/pull/20280) |
| **投机解码** | Qwen4 35B 草稿模型性能 | RTX 4070 Ti SUPER 上 `draft_num_predict=2` 相比关闭 MTP：**代码场景 +27% / 对话场景 +13%** 吞吐 | [#20187](https://github.com/ollama/ollama/issues/20187) |

---

## 5. 稳定性与回退问题

**严重 / 优先级 1：**

| Issue | 描述 | 状态 |
|-------|------|------|
| [#20292](https://github.com/ollama/ollama/issues/20292) | Windows + ROCm（gfx1151 / Radeon 8060S）：启用投机解码且 `num_ctx ≥ 128k` 时 GPU 挂起、TDR、蓝屏死机；runner 以 `0xc0000409` 退出 | **待处理** — 暂无 PR |
| [#20266](https://github.com/ollama/ollama/issues/20266) | `ministral-3:3b` 工具解析器在处理 tab 缩进代码编辑（如 Go、Makefile、Python）时返回 HTTP 500 | **待处理** — 暂无 PR |
| [#15931](https://github.com/ollama/ollama/issues/15931) | Gemma4:26b 将特殊 token（如 `<|channel>`）按原样分词，而非合并为单一 token | **待处理** — 暂无 PR |

**高 / 优先级 2：**

| Issue | 描述 | 临时方案 / 修复 |
|-------|------|------------------|
| [#20166](https://github.com/ollama/ollama/issues/20166) | `inkling-2-mini` 在 16 GB GPU 上 OOM：内存适配计算未计入 DFlash 草稿（约 1.63 GB）和视觉投影仪（612 MiB） | 暂无修复 |
| [#20177](https://github.com/ollama/ollama/issues/20177) | MLX runner 将 Qwen4 PLE 表的 host 内存计入 GPU 内存；`qwen4:35b-a3b-nvfp4` 在 32 GB Mac 上被拒绝 | 暂无修复 |
| [#20295](https://github.com/ollama/ollama/issues/20295) | 512 MiB 固定开销导致 `qwen4:35b-a3b-nvfp4` 在 36 GB Mac 上失败（需要 33.4 GiB；扣减开销后仅剩 27.6 GiB） | 与 [#20177](https://github.com/ollama/ollama/issues/20177) 相关；暂无修复 |
| [#19900](https://github.com/ollama/ollama/issues/19900) | M2 Pro 上 MLX `inkling-2-mini` panic：`Unable to load kernel custom_kernel_relative_attention_bf16_probabilities` | PR [#20280](https://github.com/ollama/ollama/pull/20280) 的 kernel 构建校验可能提前捕获问题 |
| [#19187](https://github.com/ollama/ollama/issues/19187) | 请求中未包含的工具的函数调用被静默丢弃（空响应但 `eval_count > 0`） | 暂无修复 |

**中 / 优先级 3：**

| Issue | 描述 | 修复 |
|-------|------|------|
| [#20253](https://github.com/ollama/ollama/issues/20253) | qwen4 35b 切换 `think` 层级时 KV cache 不复用 | 暂无修复 |
| [#19997](https://github.com/ollama/ollama/issues/19997) | `phi4-mini` 多轮 `tool_calls` 历史中产生格式错误的 JSON（缺少 `}` 和 `,`） | PR [#20297](https://github.com/ollama/ollama/pull/20297) 修复了历史模板 |
| [#17034](https://github.com/ollama/ollama/issues/17034) | 格式错误的 `WWW-Authenticate` 头导致注册表认证时 panic（slice 越界） | **已关闭** — 已修复 |
| [#20267](https://github.com/ollama/ollama/issues/20267) | 自 0.40.19 起 `gpt-oss` 无法加载 | **已关闭** — 已修复 |
| [#20272](https://github.com/ollama/ollama/issues/20272) | Ollama.com 模型页面筛选条件不匹配（Popular vs Local） | **已关闭** |

---

## 6. 对应用开发者的影响

### 立即可采取的行动

1. **大规模流式工具调用**：如果你的 Agent 发送大型工具调用负载（如文件写入、批量操作），[#20306](https://github.com/ollama/ollama/pull/20306) 和 [#20307](https://github.com/ollama/ollama/pull/20307) 中的二次字符串分配问题修复将带来显著收益。这些改动将在下一版本中发布——如果你有对延迟敏感的 Agent 循环，请关注更新。

2. **`/api/tags` 开销**：高频调用者（如轮询模型列表的 UI）将从 [#20302](https://github.com/ollama/ollama/pull/20302) 的行缓存中受益。如果你目前对这类调用做了限流或批处理，可以考虑放宽限制。

3. **聊天历史性能**：对于长对话线程，一旦 [#20301](https://github.com/ollama/ollama/pull/20301) 发版，截断场景的延迟将大幅改善——100 条消息的上下文从最多 93 次往返降至 7 次。

4. **macOS GPU 看门狗**：Apple Silicon 上的 MLX 用户在长预填充操作后将获得更好的稳定性——[#20291](https://github.com/ollama/ollama/pull/20291) 实现了优雅错误返回而非 runner panic。

5. **可观测性缺口**：`/metrics` 端点请求（[#3144](https://github.com/ollama/ollama/issues/3144)，121 👍）仍未被采纳。如果你今天需要 Prometheus 兼容的指标，需要使用 sidecar 或自定义埋点。

### 关注列表

- **AMD Strix Halo 容器部署**：如果你在 Strix Halo 系统上的容器中运行 Ollama，[#19670](https://github.com/ollama/ollama/pull/19670) 的 VRAM 检测修复即将发布——请关注下一个支持 ROCm 的版本。
- **Apple Silicon 上的 Qwen4**：内存统计问题（[#20177](https://github.com/ollama/ollama/issues/20177)、[#20295](https://github.com/ollama/ollama/issues/20295)）可能阻止 `qwen4:35b` 变体在 32–36 GB Mac 上运行，需等待修复。
- **Windows + ROCm 上的投机解码**：在 Radeon 8060S/gfx1151 上使用草稿模型时，避免设置 `num_ctx ≥ 128k`，直到 [#20292](https://github.com/ollama/ollama/issues/20292) 修复。

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to follow the rules:

1. Output ONLY the translation - no preamble, no explanation, no markdown fences
2. Preserve the Markdown structure exactly: headings, tables (including column alignment rows), lists, blockquotes, bold/italic, horizontal rules, emoji
3. Keep URLs, link targets, code spans, code blocks, numbers and dates verbatim
4. Keep project names, repository slugs, usernames, version tags, file paths and API/config identifiers in their original form
5. Issue/PR references like #12345 and their link text stay as-is
6. Use natural technical Chinese, the register of a Chinese developer newsletter

Let me translate this carefully:

**Title:** LiteLLM Digest — 2026-12-09

**Section 1:** 
- LiteLLM v1.113.0 shipped → LiteLLM v1.113.0 发布
- fast-tracked → 快速推进
- Valkey semantic cache import crashes with redis-py ≥5 → Valkey 语义缓存导入在 redis-py ≥5 下崩溃
- broken Hyperbolic inference endpoints → Hyperbolic 推理端点故障

**Section 2:**
- Releases & Breaking Changes → 版本与破坏性变更
- Notes → 说明
- Migration notes → 迁移说明
- affects Bedrock and S3 → 影响 Bedrock 和 S3

**Section 3:**
- New Model & Hardware Support → 新模型与硬件支持
- OpenAI-compatible relay → OpenAI 兼容中继

**Section 4:**
- Performance & Optimization → 性能与优化
- Impact → 影响
- Connection pooling → 连接池


- Billing stability → 计费稳定性

**Section 5:**
- Stability & Regressions → 稳定性与回归问题
- Critical / Security → 严重 / 安全
- High / Correctness → 高 / 正确性
- Medium / Open → 中 / 待处理

**Section 6:**
- What This Means for Application Developers → 对应用开发者的影响
- Pull the updated Docker image immediately → 立即拉取更新后的 Docker 镜像
- Validate → 验证
- monitor → 关注

I notice the translation needs careful attention to technical terminology and maintaining the original structure. Key focus is preserving the technical nuances while adapting to natural Chinese technical language.
</think>


# LiteLLM 速报 — 2026-12-09

## 1. 今日要点

LiteLLM v1.113.0 正式发布，同时 OpenSSL 3.5.10 安全补丁（3.5.9 → 3.5.10）正在被快速合并进 Docker 镜像。团队同时在修复多个高影响力问题：RunwayML 轮询错误地使用了 API base、Redis-py ≥5 时 Valkey 语义缓存导入崩溃、Hyperbolic 推理端点失效。数据库 TLS 解析正在向 Rust 统一迁移，一个破坏性变更是当 schema 不明确为 `public` 时拒绝进行原生授权查询。

## 2. 版本与破坏性变更

| 版本 | 类型 | 说明 |
|---------|------|-------|
| **v1.113.0** | 最新版 | 标准发布 |
| **v1.108.28** | LTS | 最新 LTS 版；`ghcr.io/berriai/litellm:lts` 现指向此版本 |
| OpenSSL 3.5.10 | 安全补丁 | [PR #57428](https://github.com/BerriAI/litellm/pull/57428) 将 Docker 构建中的版本从 3.5.9 升级 |
| **数据库破坏性变更** | Schema 歧义 | [PR #57429](https://github.com/BerriAI/litellm/pull/57429) 当 schema 未明确为 `public` 时拒绝原生授权查询；使用默认搜索路径的现有配置需要迁移 |
| **FIPS 破坏性变更** | SigV4 HMAC | [PR #57378](https://github.com/BerriAI/litellm/pull/57378) 强制 botocore 的 SigV4 在 AWS-LC FIPS 模块内计算 HMAC；影响 `fips_mode` 下的 Bedrock 和 S3 调用 |

**迁移注意事项：**
- 如果你的数据库连接依赖隐式 schema 解析来查询 keys/teams/budgets，请在连接 URL 中添加 `?search_path=public`，或确保角色的默认 schema 为 `public`。
- 在生产 FIPS 环境合并 [PRs #57376](https://github.com/BerriAI/litellm/pull/57376)/[#57378](https://github.com/BerriAI/litellm/pull/57378) 后，请使用 AWS 后端进行验证测试。

## 3. 新模型与硬件支持

| 提供商 | 模型 | 说明 |
|----------|--------|-------|
| **CloudWise MaaS** | Zhipu GLM、DeepSeek、Moonshot Kimi、Alibaba Qwen | OpenAI 兼容中继；base: `https://api-us...` — [PR #57137](https://github.com/BerriAI/litellm/pull/57137) |
| **Modelry** | `deepseek-chat`、`deepseek-reasoner` | 原生提供商，端点 `https://api.tokenaimodels.com/v1` — [PR #56674](https://github.com/BerriAI/litellm/pull/56674) |
| **0G Private Computer** | 多模型（含 TEE 托管） | OpenAI 兼容端点 — [PR #52499](https://github.com/BerriAI/litellm/pull/52499) |

**Embedding 修复：** `encoding_format='float'` 现作为空操作被接受，适用于 Triton 和 Databricks — [PR #57322](https://github.com/BerriAI/litellm/pull/57322)。

## 4. 性能与优化

| 领域 | 变更 | 影响 |
|------|--------|--------|
| **计费引擎** | 拆分 `shared/utils.py`（1523 行 → 7 个文件），`cost_per_token` 拆分为命名步骤 | 计费逻辑不变；提升了可维护性和计费路径的可追溯性 — [PR #57394](https://github.com/BerriAI/litellm/pull/57394)、[PR #57375](https://github.com/BerriAI/litellm/pull/57375) |
| **数据库 TLS** | 重写统一至 Rust；统一处理 libpq 和 Prisma SSL 参数；sslmode=allow 正确映射为 prefer 给 sqlx | 消除了当 `?host=` 指向不可解析地址时的 TLS 误检测 — [PR #57043](https://github.com/BerriAI/litellm/pull/57043)、[PR #57427](https://github.com/BerriAI/litellm/pull/57427) |
| **数据库连接池** | 每个原生仓储操作现均在单一事务中运行；修复了 PgBouncer/Supavisor 因 prepare/execute 分离导致的 401 错误 | 提升了连接池器下的稳定性 — [PR #56466](https://github.com/BerriAI/litellm/pull/56466) |
| **客户端证书处理** | PKCS#12 身份凭证从 URL 全量读取至 Rust | 代理和 Rust 网关共用单一信任源 — [PR #57419](https://github.com/BerriAI/litellm/pull/57419) |

## 5. 稳定性与回归

**严重 / 安全**
| 问题 | 严重程度 | 状态 | 修复 PR |
|-------|----------|--------|--------|
| OpenSSL 3.5.9 → 3.5.10（CVE） | 严重 | 进行中 | [#57428](https://github.com/BerriAI/litellm/pull/57428) |
| FIPS 模式下 SigV4 HMAC 在 FIPS 模块外计算 | 高 | 进行中 | [#57376](https://github.com/BerriAI/litellm/pull/57376)、[#57378](https://github.com/BerriAI/litellm/pull/57378) |

**高 / 正确性**
| 问题 | 严重程度 | 状态 | 修复 PR |
|-------|----------|--------|--------|
| redis-py ≥5 时 ValkeySemanticCache 崩溃（camelCase 导入） | 高 | **已关闭** | 已在近期版本中修复 |
| Hyperbolic 调用返回 404（旧默认 api_base 已废弃） | 高 | **已关闭** | 已修复 |
| RunwayML 轮询硬编码 `api.dev.runwayml.com` | 中 | **已关闭** | 已修复 |
| 轮询后每次 retrieve 都计费（成本轮询器问题） | 中 | **已关闭** | 已修复 |
| Responses/Messages API 上 `silent_model` 导致 500 | 中 | **已关闭** | 已修复 |
| 重启后 DB guardrails 静默失效（store_model_in_db=false） | 中 | **已关闭** | 已修复 |
| Anthropic advisor 迭代按执行器费率计价 | 中 | **已关闭** | 已修复 |

**中 / 待处理**
| 问题 | 严重程度 | 状态 | 说明 |
|-------|----------|--------|-------|
| 路径穿越 `..` 双编码绕过直通路由 | 中 | 进行中 | [PR #57396](https://github.com/BerriAI/litellm/pull/57396) 审核中 |
| 流式回调中 `model_id` 为空 → TPM 计数器卡顿 | 中 | 进行中 | [#40292](https://github.com/BerriAI/litellm/issues/40292) |
| Bedrock 直通返回 HTTP 200 但 body 为空 | 中 | 进行中 | [#40131](https://github.com/BerriAI/litellm/issues/40131) |

**值得注意：** 流式错误响应体以原始字节形式进入异常映射（Gemini 503 包装 429 被报告为 503）— [Issue #57133](https://github.com/BerriAI/litellm/issues/57133)。

## 6. 对应用开发者的影响

1. **在 [PR #57428](https://github.com/BerriAI/litellm/pull/57428) 合并后立即更新 Docker 镜像** — 其中包含容器中 OpenSSL 的安全补丁版本。

2. **升级前验证数据库 schema 配置**。如果你使用原生授权（team/key/budget 查询）且数据库搜索路径中有多个 schema，请在连接 URL 添加 `?search_path=public`，否则可能遇到 401。先在预发环境测试。

3. **新提供商扩展了模型选择**：CloudWise MaaS 和 Modelry 提供了两条额外的 DeepSeek 和其他中国大模型访问路径，无需自定义 `openai_like` 配置。

4. **Guardrail 回归问题已修复** — Valkey 缓存导入崩溃和数据库 guardrail 持久化问题已在近期发布周期中关闭。如果你之前因 redis-py ≥5 或重启后 guardrail 行为异常被阻塞，请重新测试。

5. **流式处理正确性**：多个流式边缘情况（空 delta、错误体解码、Responses→Chat 桥接）正在追踪和处理中。如果你大量依赖自定义回调的流式调用，请关注相关 issue。

6. **FIPS 环境**：`fips_mode` 下的 SigV4 签名变更是破坏性的 — 在升级生产 FIPS 环境前，确保有覆盖 AWS/Bedrock 调用的测试用例。

---

*本速报数据来源于 BerriAI/litellm GitHub 仓库，2026-12-09。*

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

<think>The user wants me to translate the English Unsloth digest into Simplified Chinese. I need to:

1. Translate the content maintaining the Markdown structure exactly
2. Keep all technical identifiers, URLs, issue numbers, version tags as-is
3. Use natural technical Chinese register
4. Preserve tables, lists, headings, emoji, etc.
5. Output ONLY the translation with no additional commentary

Let me translate section by section:

---

# Unsloth Digest — 2026-12-09

→ # Unsloth 速览 — 2026-12-09

---

## 1. Today's Highlights

→ ## 1. 今日要点

Unsloth shipped **v0.1.931-beta** with updated Qwen4 MTP (Multi-Token Prediction) weights, now enabling 3-token speculative drafting on NVIDIA and AMD GPUs alongside improved GPU residency in Auto mode. The team also merged critical fixes for GGUF multi-GPU planning, XPU bf16 training aborts on Intel hardware, and a security patch preventing API key leakage in web search queries.

→ Unsloth 发布了 **v0.1.931-beta**，更新了 Qwen4 MTP（Multi-Token Prediction，多token预测）权重，现已在 NVIDIA 和 AMD GPU 上启用 3-token 推测解码，同时改进了 Auto 模式下的 GPU 显存驻留策略。团队还合并了 GGUF 多 GPU 规划、Intel 硬件 XPU bf16 训练中断的关键修复，以及防止 API 密钥泄露到网络搜索的安全补丁。

---

## 2. Releases & Breaking Changes

→ ## 2. 版本更新与破坏性变更

| Version | Change | Notes |
|---------|--------|-------|
| **v0.1.931-beta** | Qwen4 MTP weight update | Re-uploaded all [Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) quantizations with new MTP layer; 3-token drafting now active on NVIDIA/AMD |


|---------|--------|-------|
| **v0.1.931-beta** | Qwen4 MTP 权重更新 | 所有 [Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) 量化版本均已重新上传，新增 MTP 层；3-token 推测解码现已在 NVIDIA/AMD 上激活 |
| **llama.cpp bump** | `b13019` → `b13042` | Broke Qwen4-35B-A3B on Windows (see §5); users on v0.1.930-beta should wait for hotfix |
| **llama.cpp 升级** | `b13019` → `b13042` | 导致 Qwen4-35B-A3B 在 Windows 上出现问题（见 §5）；v0.1.930-beta 用户应等待热修复版本 |

**Migration Notes:**
- No config/schema changes announced, but GGUF users on 16 GB VRAM Windows setups should monitor for the `/////` garbage output regression (#22062).

**迁移说明：**
- 暂未宣布配置/模式变更，但使用 16 GB 显存 Windows 设备的 GGUF 用户应留意 `/////` 垃圾输出回归问题（#22062）。

---

## 3. New Model & Hardware Support

→ ## 3. 新模型与硬件支持

| Item | Detail | Links |
|------|--------|-------|
| **Qwen4-35B-A3B GGUF** | Updated MTP weights; all quantization tiers re-uploaded | [#21790](https://github.com/unslothai/unsloth/issues/21790) |
| **vLLM on Apple Silicon** | Studio can now install and run vLLM via `vllm

-metal` on Mac | [#19025](https://github.com/unslothai/unsloth/pull/19025) |
| **PolyStrata (Strata)** | Hybrid MoE acceleration for Qwen4 on Windows RTX 5070 Ti; backend now installable on Windows (previously Linux-only) | [#22192](https://github.com/unslothai/unsloth/issues/22192), [#21388](https://github.com/unslothai/unsloth/issues/21388) |
| **MiniMax-H3-Image** | Auto-selects int8 W8A8 on AMD gfx1151 (Strix Halo) | [#22348](https://github.com/unslothai/unsloth/pull/22348) |
| **Intel Mac (x86)** | Regression: DMG fails to launch on Intel macOS — filed | [#22230](https://github.com/unslothai/unsloth/issues/22230) |

Qwen4-35B-A3B GGUF 已更新 MTP 权重，所有量化等级重新上传。vLLM 现可通过 Studio 的 `vllm-metal` 在 Mac 上运行。PolyStrata 为 Windows RTX 5070 Ti 上的 Qwen4 提供混合 MoE 加速，后端现已支持 Windows 安装。

此外，MiniMax-H3-Image 在 AMD gfx1151 (Strix Halo) 上自动选择 int8 W8A8 量化。Intel Mac (x86) 版本存在回归问题，DMG 无法启动。

Performance optimizations show significant improvements across multiple dimensions. Wan video denoiser keeps denoiser resident on source GPU during CFG-parallel replica, achieving 3.95 → 2.73 s/step on two-card setups. MiniMax-H3-Image int8 W8A8 on gfx1151 delivers 1.20× Linux / 1.27× Windows speedups versus bf16 baselines. GGUF LoRA int8 base now extends to non-fused kernels with Auto support on sm_75, enabling W8A8 on packed GGUF LoRA outside fused paths. The adamw_4bit_unsloth optimizer reduces the ~0.001 eval-loss gap compared to fp32 AdamW by applying 8-bit blockwise quantization to embedding/lm_head moments. GGUF tokenizer preview directly reads the model's own tokenizer to resolve loading failures across all GGUF models.

Pending work includes PR #22277 for sizing packed GGUF layers at byte boundaries to improve multi-GPU device maps, and #22340 for using disk tiers when GGUF offload exceeds host RAM capacity.

Two default serving slots are planned when MoE expert weights spill to host RAM to reduce idle VRAM waste. Several high-severity issues remain open: Qwen4-35B-A3B produces garbage output with `/////` characters when using `--moe-cache-mib auto` on 16 GB GPUs (v0.1.930/llama.cpp b13042 regression), and Qwen3-235B-A22B load failures on v0.1.930-beta Windows systems are still being investigated.

Medium-severity concerns include model reload conflicts returning HTTP 409 errors, stale cancellation events causing subsequent loads to fail with "Model load cancelled" messages, and GPU memory access faults on AMD R9700 systems when dropout is enabled.

Windows environments experience a 12× slowdown in multi-GPU GGUF decoding as GPUs remain in P8 power states, while the Studio application crashes with 0xC0000005 on Strix Halo Vulkan. Intel Mac DMG fails to launch entirely, and the device list doesn't properly display already-downloaded models. Transformers 5.18 introduces incompatibilities despite version constraints in pyproject.toml.

Intel XPU bf16 training is blocked because the required LLVM FMA instruction isn't available on LTS drivers. For application developers, Qwen4 inference is faster but unstable on Windows—the MTP update enables 3-token drafting with better GPU residency, though the llama.cpp update breaks Qwen4-35B-A3B GGUF on 16 GB Windows GPUs. Production deployments on Windows should remain on v0.1.929-beta until the garbage output bug is fixed.

Multi-GPU GGUF decoding on Windows shows roughly 12× slower performance than expected due to power management or driver issues affecting MoE GGUF splits across NVIDIA GPUs. Apple Silicon vLLM is now viable through vllm-metal integration in Studio, which handles continuous batching better for high-throughput scenarios. Studio's security patch prevents API key leakage in web search queries—update immediately if running with web search enabled. Intel XPU training remains blocked by the bf16 FMA abort on LTS drivers, which needs to be resolved for fine-tuning on Intel Arc or BGP hardware.

GGUF LoRA int8 now applies more broadly to non-fused kernels, improving memory efficiency across sm_75+ architectures when fine-tuning packed GGUF models with custom adapters. Verify that custom quantization pipelines remain compatible with these changes.
</think>


# Unsloth 速览 — 2026-12-09

## 1. 今日要点

Unsloth 发布了 **v0.1.931-beta**，更新了 Qwen4 MTP（Multi-Token Prediction，多 token 预测）权重，现已在 NVIDIA 和 AMD GPU 上启用 3-token 推测解码，同时改进了 Auto 模式下的 GPU 显存驻留策略。团队还合并了 GGUF 多 GPU 规划、Intel 硬件 XPU bf16 训练中断的关键修复，以及防止 API 密钥泄露到网络搜索的安全补丁。

---

## 2. 版本更新与破坏性变更

| 版本 | 变更 | 备注 |
|---------|--------|-------|
| **v0.1.931-beta** | Qwen4 MTP 权重更新 | 所有 [Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) 量化版本均已重新上传，新增 MTP 层；3-token 推测解码现已在 NVIDIA/AMD 上激活 |
| **llama.cpp 升级** | `b13019` → `b13042` | 导致 Qwen4-35B-A3B 在 Windows 上出现问题（见 §5）；v0.1.930-beta 用户应等待热修复版本 |

**迁移说明：**

- 暂未宣布配置/模式变更，但使用 16 GB 显存 Windows 设备的 GGUF 用户应留意 `/////` 垃圾输出回归问题（#22062）。

---

## 3. 新模型与硬件支持

| 项目 | 详情 | 链接 |
|------|--------|-------|
| **Qwen4-35B-A3B GGUF** | MTP 权重更新；所有量化等级重新上传 | [#21790](https://github.com/unslothai/unsloth/issues/21790) |
| **Apple Silicon 上的 vLLM** | Studio 现可通过 `vllm-metal` 在 Mac 上安装并运行 vLLM | [#19025](https://github.com/unslothai/unsloth/pull/19025) |
| **PolyStrata (Strata)** | Windows RTX 5070 Ti 上 Qwen4 的混合 MoE 加速；后端现已可在 Windows 上安装（此前仅支持 Linux） | [#22192](https://github.com/unslothai/unsloth/issues/22192), [#21388](https://github.com/unslothai/unsloth/issues/21388) |
| **MiniMax-H3-Image** | 在 AMD gfx1151 (Strix Halo) 上自动选择 int8 W8A8 | [#22348](https://github.com/unslothai/unsloth/pull/22348) |
| **Intel Mac (x86)** | 回归问题：DMG 无法在 Intel macOS 上启动 — 已提交 | [#22230](https://github.com/unslothai/unsloth/issues/22230) |

---

## 4. 性能与优化

### 已合并的 PR

| PR | 优化项 | 效果 |
|----|--------------|--------|
| [#22351](https://github.com/unslothai/unsloth/pull/22351) | Wan 视频降噪器：CFG 并行副本期间在源 GPU 保留降噪器权重 | **3.95 → 2.73 s/step**（双卡） |
| [#22348](https://github.com/unslothai/unsloth/pull/22348) | MiniMax-H3-Image int8 W8A8 on gfx1151 | **Linux 1.20× / Windows 1.27×** vs bf16 |
| [#22267](https://github.com/unslothai/unsloth/pull/22267) | GGUF LoRA int8 基底：扩展至非融合内核；sm_75 上启用 Auto | 在融合路径外实现 packed GGUF LoRA 的 W8A8 |
| [#22225](https://github.com/unslothai/unsloth/pull/22225) | `adamw_4bit_unsloth`：embedding/lm_head 动量使用 8-bit 分块量化 | 消除了与 fp32 AdamW 约 0.001 的 eval-loss 差距 |
| [#22296](https://github.com/unslothai/unsloth/pull/22296) | GGUF 分词器预览：直接读取模型自带的分词器 | 修复所有 GGUF 模型的"无法加载分词器"问题 |

### 进行中的 PR

| PR | 目标 |
|----|------|
| [#22277](https://github.com/unslothai/unsloth/pull/22277) | 按 GGUF 字节边界对齐 packed GGUF 层，以实现精确的多 GPU 设备映射 |
| [#22340](https://github.com/unslothai/unsloth/pull/22340) | GGUF 卸载：超出主机内存的层使用磁盘层级 |
| [#22344](https://github.com/unslothai/unsloth/pull/22344) | MoE 专家权重溢出至主机内存时使用两个默认服务槽（减少空闲显存浪费） |

---

## 5. 稳定性与回归问题

**🔴 高严重性**

| 问题 | 描述 | 状态 |
|-------|-------------|--------|
| [#22062](https://github.com/unslothai/unsloth/issues/22062) | Qwen4-35B-A3B (IQ4_XS) 在 `--moe-cache-mib auto` 下输出垃圾字符 `/////`；Auto 上下文在 16 GB GPU 上最多误计算至 905k | **待解决** — v0.1.930/llama.cpp b13042 回归 |
| [#22198](https://github.com/unslothai/unsloth/issues/22198) | Qwen3-235B-A22B (UD-Q4_K_XL, 262K ctx) 在 v0.1.930-beta Windows 上加载失败，提示"服务器意外停止" | **待解决** — 后端被判定为无响应而终止 |
| [#22200](https://github.com/unslothai/unsloth/issues/22200) | Qwen4-35B-A3B-GGUF 加载错误（国内用户报告，附日志） | **待解决** |

**🟠 中等严重性**

| 问题 | 描述 | 状态 |
|-------|-------------|--------|
| [#22178](https://github.com/unslothai/unsloth/issues/22178) | 卸载后重新加载模型返回 HTTP 409 Conflict，需重启应用 | **已关闭** — 修复可能已在开发中 |
| [#22228](https://github.com/unslothai/unsloth/issues/22228) | 卸载后残留 `_cancel_event`，导致下一次 Engram 加载失败，提示 409 "模型加载已取消" | **待解决** |
| [#22051](https://github.com/unslothai/unsloth/issues/22051) | AMD R9700 (gfx1201) 在 `lora_dropout > 0` 时训练中途触发 GPU 内存访问错误；dropout=0 时正常 | **待解决** — 可能为 ROCm 内核问题 |
| [#22180](https://github.com/unslothai/unsloth/issues/22180) | Studio 2026.12.4 注入 `--spec-draft-type-k q8_0`，导致 Strix Halo Vulkan 崩溃 (0xC0000005) | **待解决** |
| [#22281](https://github.com/unslothai/unsloth/issues/22281) | Windows 多 GPU GGUF MoE 解码速度约慢 12 倍：GPU 持续处于 P8 功耗状态 | **待解决** — Windows 电源管理交互问题 |
| [#21353](https://github.com/unslothai/unsloth/pull/21353) | **Intel XPU bf16 训练中断**：`llvm.fma.bf16` 需要 `SPV_INTEL_bfloat16_arithmetic`，LTS 驱动不支持 | **Open PR** — 修复正在 review 中 |

**🟡 低严重性 / 已记录**

| 问题 | 描述 | 状态 |
|-------|-------------|--------|
| [#22230](https://github.com/unslothai/unsloth/issues/22230) | Mac DMG 在 Intel macOS 上无法启动 | **待解决** |
| [#22251](https://github.com/unslothai/unsloth/issues/22251) | 设备列表不显示已下载的模型 | **待解决** |
| [#22264](https://github.com/unslothai/unsloth/issues/22264) | `transformers==5.18` 不兼容，尽管 pyproject.toml 设置了上限 | **待解决** — 需同步 pip 分支 |

---

## 6. 对应用开发者的影响

1. **Qwen4 在 Windows 上推理更快但不稳定。** MTP 更新带来了 3-token 推测解码和改进的 GPU 显存驻留策略，但 b13042 版 llama.cpp 的升级导致 16 GB 显存 Windows 机器上的 Qwen4-35B-A3B GGUF 出现回归问题。如果你在 Windows 上生产环境使用 Qwen4 部署服务，请在垃圾输出 bug 修复前保持 v0.1.929-beta 版本。

2. **Windows 多 GPU GGUF 需要监控。** Windows 多 GPU 设置下的解码速度约慢 12 倍（#22281），暗示存在电源管理或驱动交互问题。如果你在 Windows 上跨 NVIDIA GPU 运行 MoE GGUF 分片，请 benchmark 吞吐量并关注 P 态节流情况。

3. **Apple Silicon vLLM 现已成为一等公民。** vllm-metal 集成（#19025）意味着 Studio 用户在 M 系列 Mac 上可以使用 vLLM 的连续批处理。在 llama.cpp 默认配置受限的高吞吐量服务场景中评估这一选项。

4. **安全修复已合并 — 请更新 Studio。** PR [#22278](https://github.com/unslothai/unsloth/pull/22278) 防止 API 密钥和密码泄露到网络搜索查询中。如果你在启用网络搜索的情况下运行 Unsloth Studio，请确保部署拉取最新的后端。

5. **Intel XPU 训练受驱动限制阻断。** Intel XPU 上 bf16 FMA 中断（#21353）意味着目前无法在 Intel Arc/BGP 硬件上进行微调。如果你有 Intel XPU 基础设施，请关注该修复 PR。

6. **GGUF LoRA int8 适用范围更广。** 非融合内核路径上的 int8 LoRA 基底扩展（#22267）提升了在更多 GPU 架构（sm_75+）上 packed GGUF 模型 LoRA 微调的内存效率。如果你依赖自定义 LoRA 适配器，请验证量化流程是否兼容。

</details>

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*
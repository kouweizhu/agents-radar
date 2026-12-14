# AI 基础设施日报 2026-12-14

> 生成时间: 2026-12-14 10:09 UTC | 覆盖项目: 6 个

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## 横向对比

<think>The user wants me to translate the entire technical report into Simplified Chinese, following specific rules about preserving formatting, keeping technical terms in original form, and using natural technical Chinese register.

Let me translate section by section, maintaining all the structure.

Key points to remember:
- Keep all Markdown structure
- Preserve tables exactly
- Keep URLs, issue numbers, code references as-is
- Keep project names (vLLM, SGLang, llama.cpp, Ollama, LiteLLM, Unsloth)
- Use natural technical Chinese
- No markdown fences around the output
- Output ONLY the translation
</think>


# AI 推理基础设施 — 跨项目摘要
## 2026年12月14日

---

## 1. 生态系统概览

AI 推理基础设施栈当前同时面临三大挑战：服务日益多元化的架构（MoE、混合 Mamba-MLA、多模态 VL、扩散模型）、在 Blackwell 和 RDNA4 芯片上最大化每美元吞吐量、以及加强多租户部署以抵御资源泄漏和正确性 bug。今日动态呈现出一条清晰的分界线：**云规模推理引擎**（vLLM、SGLang）追求激进的 kernel 融合和投机解码，而**本地/端侧运行时**（llama.cpp、Ollama、Unsloth）则在收紧内存核算并补齐硬件支持短板。LiteLLM 作为网关层消化各 provider 的更迭变化，其打包基础设施正在经历一次重大重构。过去 24 小时内所有项目均无 release 落地，均处于向下一稳定版冲刺的开发周期中。

---

## 2. 活动对比

| 项目 | Open Issues | Open PRs（估算） | Releases（24h） | 活跃方向 |
|---------|------------|----------------|----------------|---------------|
| **vLLM** | ~500+（高增速） | ~500 进行中 | **0** | Rust 前端对齐、多模态 CUDA Graphs、KV 卸载、Blackwell SM120 bug |
| **SGLang** | 中高 | ~100–200 | **0** | Physical AI 路线图、DeepSeek-V4 投机解码、L3 路由、语法硬化 |
| **llama.cpp** | ~100–200 | ~150 | **0** | SYCL 稳定性、Vulkan dispatch、Mamba-2 ReplaySSM、HIP bf16 GEMV |
| **Ollama** | 中低 | ~50–80 | **0** | 视频多模态、MLX 内存边界、流式泄漏、桌面应用 |
| **LiteLLM** | 中低 | ~80–120 | **0** | 通用 SDK 打包、per-deployment token 上限、provider 发现边界 |
| **Unsloth** | 中低 | ~40–60 | **0** | ROCm 编码、GGUF 导出 AMD、前端预算、MLX 投机解码修复 |

**要点：** vLLM 和 SGLang 的 issue/PR 体量遥遥领先，反映了其云部署用户群体的规模以及支撑前沿架构的复杂性。llama.cpp、Ollama 和 Unsloth 体量较小但在特定硬件和正确性修复上非常活跃。LiteLLM 的活动量反映了一个日趋成熟的企业级网关生态。

---

## 3. 模型支持竞赛

| 模型 / 架构 | vLLM | SGLang | llama.cpp | Ollama | Unsloth | 备注 |
|---------------------|------|--------|-----------|--------|---------|-------|
| **DeepSeek V4.1** | 🔄 接近完成 | 🔄 活跃中 | — | — | — | vLLM 中 GVR2 kernel 仍开放；SGLang 中有 NPU decode cache |
| **GLM-5.3-Flash**（混合 MLA+KDA/Mamba） | ✅ P/D into HiSparse | 🔄 mhc_pre freeze | — | — | — | vLLM 中 prefix-cache 关键修复 |
| **Qwen4 / Qwen3.8** | 🔄 ViT CUDA Graph WIP | 🔄 Hy4 即将支持 | 🔄 QSA + hyper-connection | 🔄 MXFP8 on MLX | 🔄 AMD 上速度回退 | 竞争最激烈：6 个项目中有 4 个在同时推进 |
| **Mamba-2** | — | — | ✅ ReplaySSM（CPU+CUDA） | — | — | 仅 llama.cpp；ReplaySSM 减少解码步状态写入 |
| **Granite Docling V2** | — | — | ✅ 多模态 GGUF | — | — | 仅 llama.cpp；文档布局 + OCR |
| **PaddleOCR-VL** | ✅ Encoder CUDA Graphs | — | — | — | — | 仅 vLLM；大幅降低 TTFT |
| **MiniMax-H3-Image** | — | — | — | — | ✅ ROCm 编码 195s→0.6s | 仅 Unsloth；ROCm 专项突破 |
| **Gemma4 + Nemotron Bolt** | — | — | — | ✅ Nemotron 渲染器 | — | 仅 Ollama |
| **Vidu S3 Mini** | — | ✅ Avatar + Editing | — | — | — | 仅 SGLang；扩散模型服务 |
| **Step-3.5/3.7-Flash** | — | ✅ Intel Xeon | — | — | — | 仅 SGLang；288-expert MoE |

**模型覆盖排行榜：**
1. **vLLM** — 前沿模型覆盖最广（DeepSeek V4.1、GLM-5.3、Qwen3-VL、Kimi K2.5、PaddleOCR-VL）
2. **SGLang** — 投机解码 + 扩散模型领域最强（DSpark、Vidu S3、Hy4）
3. **llama.cpp** — 通过 GGUF 实现最广泛模型兼容，多模态和 Mamba-2 领先
4. **Ollama** — 聚焦本地多模态（视频、Gemma4），强调 Apple Silicon
5. **Unsloth** — 专注训练/微调；MiniMax-H3-Image 编码是唯一的 ROCm 亮点

---

## 4. 性能前沿

今日优化工作集中在四个领域，各有明确的领先者：

### KV 缓存与内存管理

| 项目 | 重点 | 详情 |
|---------|-------|--------|
| **vLLM** | KVCacheCoordinator 热路径 | 消除 V1 调度器 `allocate_slots` / `get_num_blocks_to_allocate` 中的临时 list 分配（[#74222](https://github.com/vllm-project/vllm/pull/74222)） |
| **vLLM** | TP 无感知卸载 | 只读查询 + 精确 key commit 模式；消除晋升竞态条件（[#73187](https://github.com/vllm-project/vllm/pull/73187)） |
| **SGLang** | L3 TTFT 感知调度 | 自适应基于负载的路由，在集群层面共享 L3 KV 缓存（[#56952](https://github.com/sgl-project/sglang/pull/56952)） |
| **Ollama** | MLX 缓存边界 | 新增 `OLLAMA_MLX_CACHE_LIMIT` 环境变量限制 prompt/prefix 缓存在 Apple Silicon 上的内存占用（[#20076](https://github.com/ollama/ollama/pull/20076)） |
| **Unsloth** | ROCm f16 KV 保留 | 对 Qwen4 >64K tokens 在 ROCm 上保留 f16 KV 缓存而非慢速 q8_0 decode（[#22924](https://github.com/unslothai/unsloth/pull/22924)） |

### 投机解码与 Drafting

| 项目 | 重点 | 详情 |
|---------|-------|--------|
| **SGLang** | Early-verify + draft-block attention 融合 | 单个融合 Triton kernel 取代 DSpark 每步的多次小 launch（[#56495](https://github.com/sgl-project/sglang/pull/56495)） |
| **SGLang** | Per-slot 采样参数解析 | 单次 Triton launch 替代 DSpark/LiLiCorr/Domino 中 per-request 循环（[#56517](https://github.com/sgl-project/sglang/pull/56517)） |
| **Unsloth** | MLX DFlash drafter prompt context | 修复缓存命中时因缺少上下文保留而导致的多轮接受率下降（[#23459](https://github.com/unslothai/unsloth/pull/23459)） |
| **vLLM** | DFlash2 水印 | 将双键 Gumbel-max 水印扩展到 DFlash2 drafter（[#68688](https://github.com/vllm-project/vllm/pull/68688)） |

### Kernel 融合与后端专项优化

| 项目 | 后端 | 重点 | 效果 |
|---------|---------|-------|--------|
| **llama.cpp** | CUDA | BF16 RMS_NORM 3 blocks/SM | 中等行数模型（Llama 3.2 3B、Qwen 2.5 7B）并行度提升 3× |
| **llama.cpp** | CUDA | 在 MMA flash attention 中融合 q8_0/q4_0/f8_e4m3 KV 反量化 | 消除独立的反量化 scratch 阶段 |
| **llama.cpp** | Vulkan | fused-snake grid dispatch 修复 | 解决 RADV 上 >65K channel 张量的 `test-backend-ops` 崩溃 |
| **Unsloth** | ROCm/HIP | Patch embed matmul vs Conv3d for MiniMax-H3-Image | RX 7900 XTX 冷编码从 195s 降至 0.6s |
| **SGLang** | SM103a（GB300） | TMA HC-mix + Sinkhorn kernel | 针对 `M ≤ 256` token 数量，每步 122 次调用 |
| **vLLM** | CUDA | MiniMax-M3 MSA buffer 大小修复 | 在典型 batch size 下回收 1–2 GiB GPU 显存 |
| **llama.cpp** | HIP | IQ2/IQ3 符号反转 via SWAR | 用 mask expansion + XOR 替代逐字节比较/减法 |

### 分布式服务与批处理

| 项目 | 重点 | 详情 |
|---------|-------|--------|
| **vLLM** | DP 负载均衡 | EP=8 下混合长度 MoE 工作负载的 prefill-token-aware 模式（[#72218](https://github.com/vllm-project/vllm/pull/72218)） |
| **SGLang** | Prefill chunk 共享 | 调度器中相关请求间的内存/计算共享 |
| **SGLang** | 自适应 L3 路由 | 集群级负载均衡，支持 TTFT 感知（[#56952](https://github.com/sgl-project/sglang/pull/56952)） |
| **LiteLLM** | Per-deployment token 预算 | Router 中每个 deployment 的 `max_output_tokens_cap`（[#48772](https://github.com/BerriAI/litellm/pull/48772)） |
| **LiteLLM** | 有界 provider 发现 | 页面截止时间 + 凭证刷新边界（[#58507](https://github.com/BerriAI/litellm/pull/58507)） |

---

## 5. 层级定位

```
┌─────────────────────────────────────────────────────────────────┐
│  网关 / 编排层                                                    │
│  LiteLLM — provider 抽象、路由、可观测性、                         │
│            成本管理、多后端代理                                     │
├─────────────────────────────────────────────────────────────────┤
│  云规模推理引擎                                                   │
│  vLLM  — 生产级 PagedAttention KV 缓存、                         │
│           投机解码、多模态、TP/PP/EP                              │
│  SGLang — Radix tree 缓存、DSpark 投机解码、                     │
│           L3 分布式路由、扩散模型服务                               │
├──────────────────────┬──────────────────────────────────────────┤
│  本地 / 端侧运行时     │  训练与微调                               │
│  llama.cpp — GGUF、  │  Unsloth — QLoRA, DPO/KTO/GRPO,          │
│  便携、CPU/GPU、      │        RoSA、MoE experts、MLX、ROCm      │
│  全量化格式           ├──────────────────────────────────────────┤
│  Ollama  — 桌面端、   │  Ollama  — 本地服务器、MLX runner、       │
│  macOS/Windows/Linux  │         多模态 GGUF、桌面应用              │
└──────────────────────┴──────────────────────────────────────────┘
```

**定位要点：**

- **vLLM 与 SGLang** 功能集正在收敛（均在做投机解码、多模态、分布式服务），但在架构上分化明显：vLLM 的 Rust 前端重写 + PagedAttention KV 缓存 vs. SGLang 的 Radix tree + L3 路由层。性能差距取决于工作负载类型——SGLang 的 L3 路由在多节点部署中占优，vLLM 的 KV 管理在单节点密度上占优。

- **llama.cpp 与 Ollama** 服务于不同的权衡：llama.cpp 是可移植的参考实现，拥有最广泛的量化覆盖和硬件覆盖（CPU、Vulkan、HIP、Sycl、CUDA、Metal），而 Ollama 为本地部署提供开箱即用的开发者体验。随着 Ollama 逐步采用 llama.cpp 的 kernel，两者之间的差距正在缩小。

- **Unsloth** 占据一个独特的层级，作为唯一的训练/微调专注项目，位于所有推理引擎的下游。其 ROCm 编码突破和 Apple Silicon MLX 工作使其成为在 AMD 和 Mac 硬件上进行微调的首选。

- **LiteLLM** 是唯一的纯网关/中间件项目，通过 provider 抽象和可观测性而非推理执行来创造价值。通用 SDK wheel 重构（[#58472](https://github.com/BerriAI/litellm/pull/58472)、[#58469](https://github.com/BerriAI/litellm/pull/58469)）预示着企业级采纳正在增长，要求更好的打包规范。

---

## 6. 趋势信号

### 🔴 短期关注（≤ 2 周）

**Blackwell SM120 在 vLLM 和 llama.cpp 中均存在不稳定问题。** 两个项目均报告了 RTX PRO 5000（SM120）上的 CUDA 非法内存访问关键 bug：vLLM 中 FP8 量化模型的 Xid 13 错误和 llama.cpp 中的 NVFP4 崩溃。该硬件属于全新品类，预计需要 2–4 周稳定期。部署 Blackwell 级 GPU 的基础设施团队应暂缓生产流量，等待 patch release 上线。

**AMD ROCm 后端是当前生态系统中风险最高的路径。** 三个项目（llama.cpp、Unsloth、SGLang）同时追踪 ROCm 回归问题：RDNA4（gfx1201）上的崩溃、Qwen3.8-27B 上 18× 的冷 prefill 减速、Qwen4 在 RX 6800 XT 上约 60% 的吞吐量回退。如果你的技术栈中有 AMD GPU 推理，这些 bug 均会波及。

**Ollama 流式处理器 goroutine 泄漏。** 长时间运行的 Ollama 服务器在客户端断开时会累积泄漏的 goroutine 和信号量槽位，影响多用户部署，当前 workaround 是重启。

### 🟠 中期关注（1–3 个月）

**vLLM 的 Rust 前端对齐进入冲刺阶段。** Issue #44280（69 条评论）是最活跃的追踪项，表明社区大量投入。对齐完成后，vLLM 的服务启动时间和内存占用将显著改善，项目对非 Python 贡献者的门槛也将降低。

**SGLang 的 Physical AI 服务路线图（#53203）** 预示着扩散模型和机器人仿真将成为 SGLang 栈的一等公民服务对象，而非仅仅是文本/LM 推理。这将 SGLang 的目标市场从语言扩展到具身 AI 基础设施。

**投机解码正在走向生产成熟。** SGLang 的 DSpark early-verify 融合（[#56495](https://github.com/sgl-project/sglang/pull/56495)）和 per-slot 采样（[#56517](https://github.com/sgl-project/sglang/pull/56517)）代表了下一代投机解码 kernel，从正确性优先走向吞吐量优化。vLLM 的 DFlash2 水印扩展（[#68688](https://github.com/vllm-project/vllm/pull/68688)）呈现同一趋势。这些特性进入稳定版后，DeepSeek 级 MoE 模型的吞吐量预计提升 1.5–3×。

**LiteLLM 的打包重构是破坏性变更。** 向通用 SDK wheel + 匹配原生运行时的迁移（[#58472](https://github.com/BerriAI/litellm/pull/58472)、[#58469](https://github.com/BerriAI/litellm/pull/58469)）要求 CI pipeline 中升级 `uv`。在自动化部署中使用 LiteLLM 的团队应在采用下一版本前规划一次升级周期。

**llama.cpp 中 Mamba-2 ReplaySSM** 可能改变循环模型的解码效率基准线。通过对循环状态做 checkpoint 而非全量状态写入，ReplaySSM 将 Mamba-2 架构的解码步开销降低了目前尚未量化但意义可观的幅度。待 PR 合入后关注 benchmark 数据。

### 🟡 结构性趋势（3–12 个月）

| 趋势 | 证据 | 影响 |
|-------|----------|-------|
| **多模态已成标配** | 6 个项目均在发 VL、视频或文档理解特性 | 到 2026 年中，不支持视觉的基础设施项目将面临采纳阻力 |
| **内存优化是新的速度优化** | KV 卸载、缓存边界、buffer 大小、prefix-cache 修复占据性能工作主流 | 瓶颈正从计算转向内存层次结构管理 |
| **分布式服务走向路由层** | SGLang L3、vLLM TP 无感知卸载、LiteLLM per-deployment 上限 | 多节点推理部署正从实验走向生产 |
| **量化正确性是活态问题** | Qwen4-35B-A3B 后端分歧（llama.cpp）、Muse-Glimmer NVFP4 崩溃、IQ3_S 退化 | 即使是经过充分测试的量化格式，在前沿模型规模下也暴露出了后端专项的边界情况 |
| **Apple Silicon MLX 正在成为一等目标** | Ollama MXFP8 projection 融合、Unsloth MLX spec decode 修复、Ollama 缓存限制 | "本地 M4/M5 Mac 推理"用例正从玩家级别走向生产级 |
| **安全硬化已成体系** | vLLM OpenCV 隔离、Lark 语法边界、Prometheus 归一化；LiteLLM cache-control 修复 | AI API 服务器正在采用标准 Web 服务安全姿态 |

---

*综合 vLLM、SGLang、llama.cpp、Ollama、LiteLLM 及 Unsloth 各项目摘要整理，截至 2026年12月14日。*

---

## 各项目详细报告

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

<think>The user wants me to translate the entire technical digest from English to Simplified Chinese. I need to:

1. Translate all headings, body text, and table content
2. Preserve the Markdown structure (tables, lists, headings, etc.)
3. Keep URLs, issue/PR numbers, version tags, and technical identifiers in their original form
4. Use natural technical Chinese register
5. Output ONLY the translation, no preamble or explanation

Let me go through this carefully section by section.

Key technical terms to handle properly:
- "vLLM" stays as "vLLM"
- "release" - 发布版本
- "breaking changes" - 破坏性变更
- "multimodal" - 多模态
- "CUDA graph" - CUDA Graph
- "ViT" - ViT (视觉Transformer)
- "speculative decoding" - 投机解码
- "KV cache" - KV Cache
- "prefix caching" - 前缀缓存
- "MoE" - MoE (混合专家)
- "LoRA" - LoRA
- "RL" - RL (强化学习)
- "TTFT" - TTFT (首 Token 时间)
- "OOM" - OOM (内存溢出)
- "gfx1201" - gfx1201 (AMD GPU 架构代号)
- "RTX PRO 5000 (SM120)" - RTX PRO 5000 (SM120)
- "Blackwell" - Blackwell
- "Hopper" - Hopper
- "RDNA4" - RDNA4
- "MI325X" - MI325X
- "DGX Spark" - DGX Spark
- "aarch64" - aarch64
- "PaddleOCR-VL" - PaddleOCR-VL


- "DeepSeek V4.1" - DeepSeek V4.1
- "GLM-5.3-Flash" - GLM-5.3-Flash
- "Qwen3-VL / Qwen3.5 / Kimi K2.5" - Qwen3-VL / Qwen3.5 / Kimi K2.5
- "Muse-Glimmer-30B" - Muse-Glimmer-30B
- "Qwen3.8-27B" - Qwen3.8-27B

Now I'll proceed with translating each section while maintaining the Markdown formatting and keeping all technical identifiers in their original form.
</think>


# vLLM 项目速报 — 2026-12-14

## 1. 今日要点

vLLM 开发热度不减，三条主线并行推进：(1) 通过 ViT CUDA Graph 支持和 PaddleOCR-VL 优化深化多模态能力，(2) 推进 Rust 前端与 Python API Server 的功能对等，(3) 修复 Blackwell 硬件 (SM120) 上的关键内存分配问题。过去 24 小时内无新版本发布，当前在途 PR 超 500 个，版本迭代持续加速。

## 2. 版本发布与破坏性变更

- **无** — 过去 24 小时内无版本发布。
- **迁移提示**：Rust 前端（`VLLM_USE_RUST_FRONTEND=1`）仍为实验阶段；功能对等工作（[#44280](https://github.com/vllm-project/vllm/issues/44280)）正在进行中，尚未完全对齐 Python API Server。计划在生产环境中评估该功能的团队需密切关注路线图进展。

## 3. 新增模型与硬件支持

| 模型 / 架构 | 类别 | 说明 |
|---|---|---|
| **GLM-5.3-Flash**（MLA+KDA 混合 Mamba） | 多模态、混合 Mamba | NIXL P/D  disaggregation 现已支持接入 HiSparse 解码器；详见 PR [#69008](https://github.com/vllm-project/vllm/pull/69008)。修复了 HiSparse + OffloadingConnector 组合下前缀缓存命中丢失问题（[#72828](https://github.com/vllm-project/vllm/issues/72828)）。 |
| **DeepSeek V4.1** | MoE、DeepSeek V4 系列 | Kernel 集成接近完成；GVR2 kernel 仍在跟进中（[#57448](https://github.com/vllm-project/vllm/issues/57448)）。Hopper 架构上基于 compact KV cache 的原生 FlashMLA 提案进入 RFC 阶段（[#72338](https://github.com/vllm-project/vllm/issues/72338)）。 |
| **PaddleOCR-VL** | 多模态 | Encoder 现已支持 CUDA Graph 捕获，降低交互式 OCR 的 TTFT；PR [#74223](https://github.com/vllm-project/vllm/pull/74223)（相关追踪 [#38175](https://github.com/vllm-project/vllm/issues/38175)）。 |
| **Qwen3-VL / Qwen3.5 / Kimi K2.5** | 多模态、视觉 | ViT 全链路 CUDA Graph 支持追踪于 [#38175](https://github.com/vllm-project/vllm/issues/38175)；生产级视觉编码器前向推理目前受小 kernel 频繁 launch 制约，CUDA Graph 是关键优化方向。 |
| **NVIDIA RTX PRO 5000 (SM120 / Blackwell)** | 硬件 | 正在排查的 bug：FP8 量化模型在持续负载下触发 Xid 13 非法内存访问（[#55571](https://github.com/vllm-project/vllm/issues/55571)）；Muse-Glimmer-30B NVFP4 在多进程 GPU 负载下崩溃（[#70273](https://github.com/vllm-project/vllm/issues/70273)）。SM103（GB300）上 FlashInfer autotune 卡死问题同样在排查中（[#58031](https://github.com/vllm-project/vllm/issues/58031)）。 |
| **AMD RDNA4 (gfx1201)** | 硬件、ROCm | 冷启动长上下文 prefill 比热启动慢约 18 倍，Qwen3.8-27B GDN 模型（[#72840](https://github.com/vllm-project/vllm/issues/72840)）。QuickReduce BF16→FP16 cast 导致 DSpark 投机解码接受率崩溃（[#73166](https://github.com/vllm-project/vllm/issues/73166)）。 |
| **ARM CPU (aarch64)** | 硬件、CPU | W4A8 量化 GPT-OSS-20B 在 ARM 架构上输出乱码；正在排查（[#59457](https://github.com/vllm-project/vllm/issues/59457)）。 |

## 4. 性能与优化

**已合并或处于 review 阶段（PRs）：**

- **KVCacheCoordinator 热路径专项优化** — PR [#74222](https://github.com/vllm-project/vllm/pull/74222) 消除 V1 调度器中 `allocate_slots` 和 `get_num_blocks_to_allocate` 路径的冗余 per-request/per-step 分发及临时列表分配。目标场景为 V1 Engine 负载下已 profile 到的热点路径。
- **MiniMax-M3 MSA buffer 大小修正** — PR [#74242](https://github.com/vllm-project/vllm/pull/74242) 修复 `unified_scores_buffer` 按 1M 上下文硬编码（`MAX_K_TILES = 8192`），在常规 batch size 下节省 1–2 GiB GPU 显存。
- **top_k_per_row 无输出排序的确定性** — PR [#74070](https://github.com/vllm-project/vllm/pull/69008) 修复 Sparse MLA 在 k-th 位置 logits 平局时索引顺序的不确定性，关闭了 [#67192](https://github.com/vllm-project/vllm/issues/67192)。
- **DP 负载均衡——prefill-token 感知** — PR [#72218](https://github.com/vllm-project/vllm/pull/72218) 新增 `--data-parallel-lb-mode prefill_tokens`，在 MoE Expert Parallelism（`DP=8, EP=8`）混合长度负载（2K–128K prompt）下解决请求数均衡导致的前置阻塞问题。
- **DFlash2 双键 Gumbel-max 水印** — PR [#68688](https://github.com/vllm-project/vllm/pull/68688) 将水印支持扩展至 DFlash2 drafter。
- **KV Offload 只读查找 + 精确 key commit** — PR [#73187](https://github.com/vllm-project/vllm/pull/73187) 重构 offloading 逻辑，将 promotion 副作用移入 `commit_hits`，使查找过程仅做发现、消除竞态条件。

**RFC / 设计阶段：**

- **ViT 全链路 CUDA Graph**（[#38175](https://github.com/vllm-project/vllm/issues/38175)）— 59 条评论的追踪帖，目标在 Qwen3-VL、Kimi K2.5、GLM-V 等视觉编码器上启用 CUDA Graph 捕获。当前每次前向推理 launch 大量小 kernel，量产吞吐量严重受限。
- **BYOG（Bring-Your-Own-GPU）可复现评测**（[#61698](https://github.com/vllm-project/vllm/issues/61698)）— PR 级性能与精度回归评测 RFC，旨在减少 reviewer 反复要求"端到端数据"的情况。
- **模型优化 PR 快速通道合并**（[#59665](https://github.com/vllm-project/vllm/issues/59665)）— 建议通过 LLM 生成 GPU kernel 加速前沿模型优化 PR 的合并流程，解决 reviewer 人力瓶颈。
- **UltraQuant scale 常数**（[#67176](https://github.com/vllm-project/vllm/issues/67176)）— RFC 提议将 UE8M0 的 scale 常数从 `c=0.156` 改为 `c≈0.2`，承诺在不增加开销的前提下将 KV 量化 KL 散度降低 40–56%。

## 5. 稳定性与回归问题

| 严重度 | 问题 | 模型 / 场景 | 状态 |
|---|---|---|---|
| 🔴 **严重** | **RTX PRO 5000 (SM120) Xid 13 — CUDA 非法内存访问** | FP8 量化模型持续负载 | 临时方案：`VLLM_DISABLE_KERNELS=FlashInferFP8ScaledMMLinearKernel` 或 `--enforce-eager`（[#55571](https://github.com/vllm-project/vllm/issues/55571)） |
| 🔴 **严重** | **DeepSeek-V4.1 + DSpark 启动时 OOM** | DeepSeek-V4.1-Flash，`--gpu-memory-utilization=0.97` | v0.33.0 引入回归；投机解码 CUDA Graph 分配未被内存分析器计入（[#65907](https://github.com/vllm-project/vllm/issues/65907)） |
| 🔴 **严重** | **Muse-Glimmer NVFP4 非法内存访问** | RTX PRO 5000 Blackwell，多进程 GPU 共享 | 正在排查；影响 v0.34.0（[#70273](https://github.com/vllm-project/vllm/issues/70273)） |
| 🟠 **高** | **Gemma4 MTP 投机解码引擎初始化崩溃** | Gemma4-26B，FP8，aarch64 DGX Spark | v0.21.0 引入回归；引擎初始化时报"a and b must have same reduction dim"（[#48848](https://github.com/vllm-project/vllm/issues/48848)） |
| 🟠 **高** | **HiSparse 前缀缓存命中丢失** | GLM-5.3-Flash 混合模型，OffloadingConnector | OffloadingConnector 仅 offload indexer 组；KDA/Mamba 状态保留在 GPU（[#72828](https://github.com/vllm-project/vllm/issues/72828)） |
| 🟠 **高** | **ROCm RDNA4 冷启动 prefill 慢 18 倍** | Qwen3.8-27B GDN，gfx1201 | 冷启动长上下文 prefill 约 400 tok/s，热启动正常（[#72840](https://github.com/vllm-project/vllm/issues/72840)） |
| 🟠 **高** | **QuickReduce 导致 DSpark 接受率崩溃** | MI325X，BF16 + 投机解码 | 平均接受 token 数从 6.7 降至 1.4；吞吐量损失 71%（[#73166](https://github.com/vllm-project/vllm/issues/73166)） |
| 🟡 **中** | **ngram_gpu 投机解码 HTTP 500** | 并发结构化输出请求，xgrammar | 已关闭；修复进度追踪中（[#52620](https://github.com/vllm-project/vllm/issues/52620)） |
| 🟡 **中** | **LMCache P/D receiver KV-cache 命中发散** | LMCache P/D receiver | 报告完整的 KV-cache 命中，但解码从 token 0 即开始发散（[#52617](https://github.com/vllm-project/vllm/issues/52617)） |

**以下关键问题的修复 PR 已开放：** [#68229](https://github.com/vllm-project/vllm/pull/68229)（pooling 多模态内容截断）、[#67832](https://github.com/vllm-project/vllm/pull/67832)（spec decode K=1 draft token 计数）、[#61547](https://github.com/vllm-project/vllm/pull/61547)（reset_prefix_cache 后的 prompt logprobs）、[#72568](https://github.com/vllm-project/vllm/pull/72568)（thinking budget 嵌套推理 token）、[#74224](https://github.com/vllm-project/vllm/pull/74224)（非整型 prompt_logprob_token_ids 校验）。

## 6. 对应用开发者的意义

**当前部署多模态模型：**
- PaddleOCR-VL 部署在 PR [#74223](https://github.com/vllm-project/vllm/pull/74223) 合并后将显著降低 TTFT。Qwen3-VL 和 Kimi K2.5 用户请关注 [#38175](https://github.com/vllm-project/vllm/issues/38175) 中 ViT CUDA Graph 支持的时间表——当前生产配置受小 kernel launch 开销制约严重。
- GLM-5.3-Flash 等 MLA+Mamba 混合模型用户，请使用最新 nightly 或 cherry-pick [#69008](https://github.com/vllm-project/vllm/pull/69008)，以启用 NIXL P/D 到 HiSparse 解码器的 disaggregation 支持。

**Blackwell (SM120) 用户：**
- 在 [#55571](https://github.com/vllm-project/vllm/issues/55571) 解决前，避免在 RTX PRO 5000 上使用 FP8 量化；`VLLM_DISABLE_KERNELS=FlashInferFP8ScaledMMLinearKernel` 临时方案会完全禁用 FlashInfer FP8 路径，吞吐量大幅下降。
- Muse-Glimmer NVFP4 用户请密切关注 [#70273](https://github.com/vllm-project/vllm/issues/70273)；多进程 GPU 共享会触发非法内存访问。

**使用投机解码的用户：**
- DeepSeek-V4.1 + DSpark 用户在 v0.33.0 上应回退至 v0.32.0，或等待 [#65907](https://github.com/vllm-project/vllm/issues/65907) 中内存分析器修复。
- ROCm MI325X 用户在运行 DSpark 时应禁用 QuickReduce，直至 [#73166](https://github.com/vllm-project/vllm/issues/73166) 解决。

**LoRA 用于 RL 训练：**
- 若将 vLLM 与 verl、SkyRL 或 TRL 集成进行 RL 后训练，请跟踪 [#70525](https://github.com/vllm-project/vllm/issues/70525)，本周期将补齐剩余的 LoRA 能力缺口。当前需通过 patch vLLM 内部实现来 workaround。

**KV offloading 与前缀缓存：**
- TP-agnostic KV offloading（[#61886](https://github.com/vllm-project/vllm/issues/61886)）和 OffloadingConnector 布局支持（[#63718](https://github.com/vllm-project/vllm/issues/63718)）正在推进。如您运行混合 TP 配置，现在是参与测试并提供布局验证数据的最佳时机。

**安全加固：**
- 三个安全相关 PR 已合并：OpenCV 视频解码现隔离在子进程中运行（[#60612](https://github.com/vllm-project/vllm/pull/60612)），Lark 语法解析限制在 64 KiB 内（[#68339](https://github.com/vllm-project/vllm/pull/68339)），Prometheus HTTP 方法标签规范化（[#71562](https://github.com/vllm-project/vllm/pull/71562)）。如您的 vLLM API Server 面向不可信输入开放，这些变更将有效缩减攻击面。

---

*数据来源：github.com/vllm-project/vllm，2026-12-14。本速报反映公开 issue/PR 元数据中可见的活动。*

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

<think>The user wants me to translate the technical report from English to Simplified Chinese. I need to:

1. Output ONLY the translation - no preamble, no explanation, no markdown fences
2. Preserve the Markdown structure exactly
3. Keep URLs, numbers, dates, code references, issue/PR numbers verbatim
4. Keep project names, repository slugs, usernames, version tags, file paths in original form
5. Use natural technical Chinese - not literal word-for-word

Let me translate this carefully, maintaining the professional tone and technical accuracy expected in a Chinese developer newsletter.

Key terms to translate consistently:
- Digest → 文摘
- Highlights → 今日要点
- Releases → 版本发布
- Breaking Changes → 破坏性变更
- New Model & Hardware Support → 新增模型与硬件支持
- Performance & Optimization → 性能与优化
- Stability & Regressions → 稳定性与回归问题
- Critical/High/Medium severity → 严重/高危/中等
- Bug → 缺陷/问题
- Scheduler → 调度器
- speculative decoding → 投机解码
- kernel fusion → 内核融合
- radix caching → 基数树缓存
- TMA → 保持TMA
- MoE → MoE (Mixture of Experts)
- NPU → NPU
- KV pool → KV池
- prefill → prefill (填充阶段)
- decode → decode (解码阶段)
- prefix caching → 前缀缓存
- chunk sharing → 分块共享

Let me do the translation:
</think>


# SGLang 文摘 — 2026-12-14

## 今日要点

SGLang 的开发节奏依然紧凑，基础设施和性能方面均有重要进展。最大的亮点是 **Physical AI 服务**（物理AI服务）的综合路线图（#53203），目标是在单一技术栈中统一 diffusion、机器人仿真和后训练。在性能方面，DeepSeek-V4 投机解码正在接受针对性的内核融合优化（#56495、#56517），同时新增了针对 NVIDIA GB300 的 SM103a TMA 内核（#56577）。一个导致服务器挂起的调度器关键缺陷（#42508）已经浮出水面，同时 grammar 位运算模块也存在多个正确性问题。

---

## 版本发布与破坏性变更

**过去 24 小时内无版本发布。** 项目仍沿用 `main` 分支的每日构建节奏。

---

## 新增模型与硬件支持

### 模型

| 模型 | 支持类型 | 说明 | PR/Issue |
|-------|-------------|-------|----------|
| **Hy4** | 新增（即将支持） | 视觉-语言模型，支持 mRoPE、FP8 量化、Hunyuan 推理/工具解析器 | [#51672](https://github.com/sgl-project/sglang/pull/51672) |
| **Step-3.5/3.7-Flash** | CPU 适配 | Intel Xeon 支持，288专家 MoE 模板 | [#56379](https://github.com/sgl-project/sglang/pull/56379) |
| **Vidu S3 Mini** | 新增端到端测试 | Avatar 和 Editing 服务测试已添加 | [#56317](https://github.com/sgl-project/sglang/pull/56317) |
| **DeepSeek-V4.1** | NPU 解码缓存 | Ascend NPU 分布式场景下启用基数树缓存 | [#57049](https://github.com/sgl-project/sglang/pull/57049) |

### 硬件后端

| 硬件 | 状态 | 详情 | PR/Issue |
|----------|--------|---------|----------|
| **AMD RDNA3/RDNA4** | 路线图 | 计划支持消费级 Radeon（gfx1100–gfx1201） | [#30599](https://github.com/sgl-project/sglang/issues/30599) |
| **T-Head PPU** | 路线图 | 计划为一阶段支持 Zhenwu 810/810E/M890P | [#37519](https://github.com/sgl-project/sglang/issues/37519) |
| **Cambricon MLU** | 路线图 | 提议支持 MLU 后端 | [#45615](https://github.com/sgl-project/sglang/issues/45615) |
| **NPU（Ascend）** | 活跃中 | 解码基数树缓存、DSpark 优化 | 多项 PR |

---

## 性能与优化

### 内核与 CUDA 工作

| 优化 | 目标 | 影响 | PR |
|--------------|--------|--------|-----|
| **DSpark early-verify + draft-block attention 融合** | DeepSeek-V4 | 减少每步的多次小规模 Triton 调用 | [#56495](https://github.com/sgl-project/sglang/pull/56495) |
| **DSpark per-slot sampling 参数解析** | DSpark、LiLiCorr、Domino | 一次 Triton 调用替代逐请求循环 | [#56517](https://github.com/sgl-project/sglang/pull/56517) |
| **SM103a TMA HC-mix + Sinkhorn 内核** | NVIDIA GB300 | 针对 `M ≤ 256` token 数量优化，122次调用/步 | [#56577](https://github.com/sgl-project/sglang/pull/56577) |
| **Triton TMA 描述符缓存扩展至 512** | MoE 内核 | 提升 TMA 复用率 | [#58009](https://github.com/sgl-project/sglang/pull/58009) |
| **Prefill 分块共享** | 调度器 | 相关请求间的内存和计算共享 | [#54949](https://github.com/sgl-project/sglang/pull/54949) |
| **自适应 TTFT 感知的 L3 调度** | 路由器 | 共享 L3 KV 下的集群级负载均衡 | [#56952](https://github.com/sgl-project/sglang/pull/56952) |

### 量化与内存

| 领域 | 详情 | PR |
|------|---------|-----|
| **Vidu S3 文本编码器常驻修复** | 当分片可容纳时保留 T5Gemma 在 GPU 上；恢复 6.49s → 6.12s（2×RTX PRO 6000） | [#57968](https://github.com/sgl-project/sglang/pull/57968) |
| **SM120 MTP 配方 GDN 修复** | 缺失 `--linear-attn-verify-backend triton` 导致约 12% KV 池损耗 | [#57333](https://github.com/sgl-project/sglang/issues/57333) |

---

## 稳定性与回归问题

### 严重级别

| 缺陷 | 描述 | 严重程度 | 状态 | Issue |
|-----|-------------|----------|--------|-------|
| **调度器 double-free/内存损坏** | `session_held_tokens` 遍历触发 abort，服务器永久挂起 | **严重** | 待处理 | [#42508](https://github.com/sgl-project/sglang/issues/42508) |
| **Grammar bitmask_ops 内存损坏** | 忽略行步长、有符号 int32 溢出、越界索引、float64 num_warps 崩溃 | **严重** | 待处理 | [#57735](https://github.com/sgl-project/sglang/issues/57735) |

### 高危级别

| 缺陷 | 描述 | 状态 | Issue |
|-----|-------------|--------|-------|
| **Hybrid GDN 基数树缓存 logprob 漂移** | 重复分支评分产生错误的 selected-logprob | 待处理 | [#41351](https://github.com/sgl-project/sglang/issues/41351) |
| **DeepGEMM MoE 布局依赖空闲 GPU 内存** | `_estimate_masked_standard_layout_peak_bytes` 预算不确定 | 待处理 | [#57965](https://github.com/sgl-project/sglang/issues/57965) |
| **HiCache buffer_only 检查点边界** | 对齐 Grid 的 GDN/Mamba 检查点限制了外部存储前缀复用（87.5% → 99.8%） | 待处理 | [#57725](https://github.com/sgl-project/sglang/issues/57725) |

### 中等级别 / 近期修复

| 缺陷 | 描述 | 状态 | Issue |
|-----|-------------|--------|-------|
| **EPD EmbeddingPool 槽位复用竞争** | 高并发请求下槽位过早复用 | **已修复** | [#56684](https://github.com/sgl-project/sglang/pull/56684) |
| **Qwen4-35B QSA 稀疏注意力 MLIR 错误** | 在 A100 SM80 上回退到 FlashAttention CuTe | 已关闭 | [#56968](https://github.com/sgl-project/sglang/issues/56968) |
| **GLM-5.3-Flash mhc_pre 编译冻结** | prefill CP/PP 下约 15 秒冻结 | 待处理 | [#56409](https://github.com/sgl-project/sglang/issues/56409) |

### CI 基础设施

CI 健康状况仍面临压力。脆弱性追踪器（#42752）显示 `main` 分支定时 CI **0 个损坏、5 个不稳定、933 个近期修复**。当前活跃的追踪项：

| CI 领域 | Issue |
|---------|-------|
| NVIDIA PR 测试（Base/Extra） | [#42752](https://github.com/sgl-project/sglang/issues/42752) |
| AMD PR 测试 | [#45847](https://github.com/sgl-project/sglang/issues/45847) |
| 常规 CI 失败 | [#17050](https://github.com/sgl-project/sglang/issues/17050) |

---

## 对应用开发者的实际意义

### 立即行动项

1. **如果运行调度器密集型工作负载**：监控 double free or corruption 导致的挂起（#42508）。目前尚无修复 PR；在解决之前，避免高并发多轮对话场景。

2. **如果使用 grammar/结构化输出**：bitmask_ops 缺陷（#57735）影响所有约束解码。在修复上线前，生产环境请勿使用 bitmask grammar。

3. **如果在 SM120（RTX PRO 6000/RTX 5090）上**：MTP cookbook 配方缺失 `--linear-attn-verify-backend triton`，导致约 12% KV 内存效率损失（#57333）。建议手动添加该参数。

### 近期值得关注

| 领域 | 关注点 | 原因 |
|------|---------------|----------------|
| **DeepSeek-V4 投机解码** | #56495、#56417、#51371 | 合并后将显著提升 DeepSeek 部署的吞吐量 |
| **Hy4 模型支持** | #51672 | 新一代前沿 VL 模型，将支持 DFly 投机解码 |
| **自适应 L3 路由** | #56952 | 面向前缀密集型 agent 工作负载的多 GPU 负载均衡改进 |
| **Prefill 分块共享** | #54949 | 降低相关批次请求的内存压力 |

### 战略观察

**Physical AI 路线图**（#53203）标志着 SGLang 的野心正从文本/LM 服务扩展到机器人和仿真领域——这是一项长期押注，但基础设施团队应关注以进行容量规划。

---

*文摘数据来源于 2026-12-14 的 `sgl-project/sglang` GitHub 数据。*

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to translate it naturally while preserving all formatting, URLs, code, numbers, and technical terms.

Let me translate this carefully, maintaining the technical register and natural Chinese expression.
</think>


# llama.cpp 每日简报 — 2026-12-14

---

## 1. 今日要点

社区正在积极修复 SYCL 和 Vulkan 后端的稳定性问题，AMD 硬件上出现了多个崩溃和回归报告。优化方面，CUDA RMS_NORM 改进已合并（中行列使用 3 倍块/SM），Vulkan 融合蛇形调度 bug 已修复，同时 Mamba-2 ReplaySSM 正在审核中，即将支持 CPU 和 CUDA 后端。

---

## 2. 版本发布与破坏性变更

| 项目 | 详情 | 链接 |
|------|--------|------|
| 过去 24 小时内无新版本发布 | — | — |

---

## 3. 新模型与硬件支持

| 功能 | 后端 | 说明 |
|---------|---------|-------|
| **Granite Docling V2**（2B & 500M） | mtmd、转换工具 | GGUF 转换支持 + 多模态推理（`mtmd`）；包含视觉连接器和文档分块功能 | [#33607](https://github.com/ggml-org/llama.cpp/pull/33607) |
| **Mamba-2 ReplaySSM** | CPU、CUDA | 基于检查点的循环状态机制，避免大多数解码步骤的完整状态写入；通过 `--use-replayssm` 启用 | [#33614](https://github.com/ggml-org/llama.cpp/pull/33614) |
| **非对齐向量 MUL_MAT_ID** | Vulkan | 修复了仅支持向量对齐的缓冲区上 `test-backend-ops` 断言崩溃问题 | [#34679](https://github.com/ggml-org/llama.cpp/pull/34679) |
| **BF16 GEMV + 置换张量** | SYCL | 修复 issue #34322；所有单元测试用例均已通过 | [#34671](https://github.com/ggml-org/llama.cpp/pull/34671) |
| **HIP 质量检查** | CI | 从 GitHub 托管运行器迁移至 AMD devlab 运行器 | [#34677](https://github.com/ggml-org/llama.cpp/pull/34677) |
| **大端 GGUF 转换脚本** | 转换工具 | `convert_hf_to_gguf.py --bigendian` 中 BF16 字节序处理有误 | [#34670](https://github.com/ggml-org/llama.cpp/pull/34670) |

---

## 4. 性能与优化

| 优化项 | 后端 | 效果 | 链接 |
|-------------|---------|--------|------|
| **CUDA BF16 RMS_NORM**（行数 2049–4096） | CUDA | 改用 512 线程块 → 每 SM 可容纳 3 个块（之前 1024 线程块仅能容纳 1 个）；受益模型包括 Llama 3.2 3B、Qwen2.5 7B、Llama 3 8B | [#33137](https://github.com/ggml-org/llama.cpp/pull/33137) |
| **MMA  flash attention 中融合 q8_0/q4_0/f8_e4m3 KV 反量化** | CUDA | 消除 MMA 内核前单独的额外反量化计算过程 | [#31802](https://github.com/ggml-org/llama.cpp/pull/31802) |
| **Vulkan 融合蛇形网格调度** | Vulkan | 修复了通道数超过 65535 的张量上 work-group 数量断言错误；现使用平面元素网格 + fastdiv | [#34678](https://github.com/ggml-org/llama.cpp/pull/34678) |
| **SYCL 多 token MoE MMVQ**（`ne12 ≤ 8`） | SYCL | 此前的 MoE MMVQ 仅支持单 token；推测解码/MTP 批次现已使用快速路径（已关闭） | [#33903](https://github.com/ggml-org/llama.cpp/pull/33903) |
| **HIP IQ2/IQ3 符号取反 SWAR 优化** | HIP | 用掩码扩展 + XOR 替代逐字节比较/减法；与现有向量路径共享代码 | [#33207](https://github.com/ggml-org/llama.cpp/pull/33207) |
| **GGML-CUDA 头文件解耦** | CUDA | 减少内核实例化膨胀；优化 GB10 tile 顺序；共享 FlashAttention 辅助函数 | [#34513](https://github.com/ggml-org/llama.cpp/pull/34513) |
| **CUDA 单列 MUL_MAT_ID 越界写入修复** | CUDA | 修复 MoE 模型中 K 块较小时向 expert 行之后写入的越界问题 | [#32159](https://github.com/ggml-org/llama.cpp/pull/32159) |
| **Vulkan RDNA3 解码 +16%**（提案） | Vulkan | 融合 qwen4exp 超连接 + delta-net 前导；目前处于实现阶段 | [#34187](https://github.com/ggml-org/llama.cpp/issues/34187) |
| **Vulkan 稀疏 Flash Attention**（提案） | Vulkan | 面向 Qwen4 QSA；可降低 prompt 批次的内存带宽消耗 | [#33836](https://github.com/ggml-org/llama.cpp/issues/33836) |

---

## 5. 稳定性与回归问题

### 🔴 严重（崩溃 / 正确性问题）

| 问题 | 后端 | 严重程度 | 详情 | 链接 |
|-------|---------|----------|---------|------|
| SYCL Arc A770 堆损坏 | SYCL / Xe-HPG | **崩溃** | 分组 MoE XMX GEMM 触发"双重释放或损坏"错误；build 13151，qwen4exp 模型 | [#34314](https://github.com/ggml-org/llama.cpp/issues/34314) |
| SYCL 260,096 token 处预填充中断 | SYCL / Arc Pro B70 | **崩溃** | 固定 token 数 = `127 × 2048`；ubatch 分块命中 id 查询启动中的整数溢出 | [#34326](https://github.com/ggml-org/llama.cpp/issues/34326) |
| Qwen4-35B-A3B 各后端输出不一致 | Vulkan / ROCm / CUDA | **正确性** | 与 Qwen3.6 相比 KL 散度约高 4 倍；非 Vulkan 特异性问题 | [#34491](https://github.com/ggml-org/llama.cpp/issues/34491) |
| Vulkan Qwen4-35B-A3B IQ3_S 退化 | Vulkan / RADV | **正确性** | 简单 prompt 即退化为连续 `'0000...'` 或 `'/'` 输出；ROCm 上正常 | [#34525](https://github.com/ggml-org/llama.cpp/issues/34525) |
| `LLAMA_MOE_CACHE_IN_GRAPH=1` 破坏 Qwen4 输出 | CUDA | **正确性** | Windows RTX 3060 上输出错误；非后端特异性问题 | [#34508](https://github.com/ggml-org/llama.cpp/issues/34508) |
| Ling 3.x VL GGUFs 重复循环 | HIP / gfx1151 | **正确性** | RoPE 旋转使用相邻对；模型使用分离对 → 长上下文时输出重复 | [#33079](https://github.com/ggml-org/llama.cpp/issues/33079) |

### 🟠 高优先级（性能回归 / 资源问题）

| 问题 | 后端 | 影响 | 链接 |
|-------|---------|--------|------|
| CUDA q8_0 KV 缓存时计算缓冲区多占 64 MiB | CUDA | 6 GB GPU（RTX 3060 Laptop）OOM；#34030 引入 | [#34308](https://github.com/ggml-org/llama.cpp/issues/34308) |
| AMD 780M Vulkan DeviceLostError | Vulkan | 自 b10369 起失败；b10362 及之前版本正常 | [#31402](https://github.com/ggml-org/llama.cpp/issues/31402) |
| Qwen4-35B-A3B ROCm 内存分配失败 | HIP | 7900 XTX + 32 GB 内存上无法分配 ROCm 缓冲区 | [#34093](https://github.com/ggml-org/llama.cpp/issues/34093) |
| aarch64 多模态 mmd 速度自 b12211 下降 3.5× | CPU | 纯文本场景不受影响；仅 F16 mmproj 变体受影响 | [#32712](https://github.com/ggml-org/llama.cpp/issues/32712) |
| 推测解码返回 logprob 0.0（p=1.0） | server | 启用推测解码后每个 token 的 logprob 均为零 | [#27972](https://github.com/ggml-org/llama.cpp/issues/27972) |
| Vulkan Vega iGPU 标量 flash attention 慢 30× | Vulkan | head size 256、KV 长度超 1k 时发生寄存器溢出 | [#34519](https://github.com/ggml-org/llama.cpp/issues/34519) |
| Arc Pro B70 SYCL Gemma 4 expert 张量落 CPU（b12808–b12888） | SYCL / Arc Pro B70 | prompt 处理速度慢 10 倍 | [#33494](https://github.com/ggml-org/llama.cpp/issues/33494) |

### 🟡 中等（外观问题 / 边界情况）

| 问题 | 后端 | 详情 | 链接 |
|-------|---------|--------|------|
| ggml-cpu RVV vec_dot 结果错误 | CPU / RISC-V | VLEN 512/1024 下 6 种量化类型失败 | [#34484](https://github.com/ggml-org/llama.cpp/issues/34484) |
| Radeon 890M Vulkan tg128 回归约 18% | Vulkan | b10830 与 b12387 之间回归（现已关闭） | [#32290](https://github.com/ggml-org/llama.cpp/issues/32290) |
| Vulkan 加载 FP8 KV 缓存时 abort | Vulkan | `cache_k` 视图无法对 f8_e4m3 执行 `SET_ROWS` 操作 | [#32315](https://github.com/ggml-org/llama.cpp/issues/32315) |

---

## 6. 对应用开发者的建议

| 建议 | 说明 |
|----------|--------|
| **MoE / 多 token 工作负载暂避 SYCL on Intel Arc** | Arc A770 在分组 MoE XMX GEMM 中崩溃；Arc Pro B70 在约 260k token 处中断。若运行 qwen4exp 或类似架构，目前建议使用 CUDA 或 HIP 后端。 |
| **Qwen4-35B-A3B 正确性跨后端不一致** | Vulkan、ROCm、CUDA 之间的输出差异显著（与 Qwen3.6 相比 KL 散度高 4 倍）。在根本原因查明前，避免跨后端部署高风险推理任务。 |
| **不要启用 `LLAMA_MOE_CACHE_IN_GRAPH`** | 当前会在 Qwen4 上破坏输出。修复尚未合并。 |
| **低显存 GPU 使用 CUDA + q8_0 KV 缓存请升级至最新版** | #34030 引入的回归增加了约 64 MiB 开销；若使用 6–8 GB 显存的显卡，可能会 OOM。请监控显存使用情况，直至 #34308 得到修复。 |
| **Mamba-2 ReplaySSM 即将合并** | PR 已开放；若运行 Mamba-2 模型，请关注 `--use-replayssm` 参数，该功能可降低解码步骤开销。 |
| **Granite Docling V2 支持即将到来** | 若需通过 llama.cpp 实现文档 OCR/布局理解，2B 和 500M 变体正在集成中。 |
| **Vulkan RDNA3 用户：潜在 +16% 解码加速可期** | 已有关于融合 Qwen4-Exp 超连接的提案；该优化尚未合并，但对 AMD 集显用户来说是重要的性能目标。 |

---

*简报结束 — 基于 2026-12-14 的 GitHub 活动生成。*

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

<think>The user wants me to translate an English technical report into Simplified Chinese. The report is about Ollama daily digest for 2026-12-14. I need to:

1. Output ONLY the translation - no preamble, no explanation, no markdown fences
2. Preserve the Markdown structure exactly
3. Keep URLs, numbers, dates, project names, etc. verbatim
4. Use natural technical Chinese - not literal word-for-word

Let me translate this carefully section by section:

---

# Ollama Daily Digest — 2026-12-14

## 1. Today's Highlights

Ollama saw heavy development activity focused on MLX runner memory management for Apple Silicon and multi-modal model support. A critical goroutine/channel leak in streaming handlers was surfaced, while the team merged video input support for local multimodal GGUF models and landed fixes for KV cache reuse when switching model thinking levels. Linux desktop app scaffolding arrived alongside continued hardening of the Windows installer.

Ollama 今日开发活动密集，主要集中在 Apple Silicon MLX 运行时的内存管理以及多模态模型支持方面。团队发现了一个流式处理器中的关键 goroutine/通道泄漏问题，同时合并了本地多模态 GGUF 模型的视频输入支持，并修复了切换模型思考层级时的 KV 缓存复用问题。Linux 桌面应用脚手架代码已上线，Windows 安装程序的加固工作也在持续推进。

---

## 2. Releases & Breaking Changes

**No new releases in the last 24 hours.** The following PRs landed with behavior changes:

**过去 24 小时内无新版本发布。** 以下 PR 已合并，包含行为变更：

| PR | Change | Impact |
|----|--------|--------|
| [#20037](https://github.com/ollama/ollama/pull/20037) | Normalize default tags after parsing model sources in `cmd/launch` | Fixes launch integrations using fallback context limits when explicit default tags are combined with source suffixes (e.g., `ornith:latest:local`) |

The leak in the streaming handlers needs immediate attention. A critical goroutine and channel leak was discovered in streaming handlers, which the team addressed by merging video input support for local multimodal GGUF models and implementing fixes for KV cache reuse during model thinking level switches. The Linux desktop app scaffolding has been completed while the Windows installer continues to receive hardening improvements.

In the past 24 hours, no new releases were published. However, several PRs have been merged that introduce behavior changes. For instance, PR #20037 normalizes default tags after parsing model sources in `cmd/launch`, addressing launch integration issues where fallback context limits were being used incorrectly when explicit default tags were combined with source suffixes like `ornith:latest:local`. The next thinking reveals further infrastructure improvements focusing on advanced model handling and system optimization. Specific highlights include video input support, Linux desktop app development, template JSON handling, chat history management, and thinking feature toggles. These enhancements suggest a comprehensive approach to refining Ollama's core functionality and user experience.

Key technical work involves parallel tool result pairing, streaming error propagation, and memory optimization for MLX runners. The development team is systematically addressing complex technical challenges, particularly around model memory allocation, streaming error handling, and platform-specific optimizations.

The latest pull requests demonstrate targeted fixes across multiple system components, addressing model loading, thinking parameters, and memory management challenges.

Gemma4 和 Nemotron Bolt 模型现已支持，通过聊天模板选择 Nemotron 渲染器，并在量化导入时将每层嵌入提升至 8 位，同时保持共享投影精度。Qwen4 和 Qwen3.8 在 Apple Silicon MLX 上进行了优化，通过融合 MXFP8 投影内核和小行 Metal 启动的超连接 silu 和流混合，减少了解码绑定的内核启动开销。Linux 桌面应用正在推进中，采用了 GTK/WebKitGTK 移植的 React UI。

Windows 安装程序现在允许用户选择自定义安装位置。MLX 运行时引入了 `OLLAMA_MLX_CACHE_LIMIT` 环境变量来限制 macOS 上的提示和前缀缓存，防止在主机内存压力下无限增长。对于关键问题，团队正在处理流式处理程序中的 goroutine 和信号量泄漏问题，这会影响长时间运行的服务器和间歇性客户端。

服务器面临 goroutine 和信号量泄漏问题，`GenerateHandler`、`PushHandler`、`ChatHandler` 和 `handleNativeChat` 使用无缓冲通道进行阻塞发送。当客户端断开连接时，goroutine 和信号量会滞留，导致运行槽逐渐耗尽。需要监控内存使用情况，特别是 macOS 上 32 GB 设备的内存压力。

`qwen4:35b-a3b-nvfp4` 模型在 32 GB Mac（M5）上拒绝加载，尽管 MLX 运行时不加载 NVFP4 PLE（n-placeholder）表，但加载检查错误地计算了内存需求。应用层应添加校验和以确保关键模型的正确性。

团队正在调查模型加载卡住的问题，同时处理内存管理中的错误计算。损坏的 blob 可能在磁盘上产生静默错误，需要在加载后进行完整性检查。

对于 Qwen 模型，思考参数验证不够严格——传递未记录的值会静默回退到默认值，应在发送请求前验证 `/api/show` 广告的 `think` 列表。视频输入现在可用于本地多模态模型，但需要确认部署后端（Metal/CUDA 需要，CPU 会拒绝）。

Apple Silicon MLX 用户面临更严格的内存核算。`OLLAMA_MLX_CACHE_LIMIT` 环境变量为多模型工作负载提供明确的缓存限制，在内存受限的 32 GB Mac 上尤为重要。

Windows 安装程序现在允许自定义安装位置，用户可以在交互式安装中选择。部署脚本需要相应更新以支持这一新功能。

Ollama Daily Digest 摘要已结束。数据来源于 2026-12-14 的 github.com/ollama/ollama。
</think>


# Ollama 每日简报 — 2026-12-14

## 1. 今日要闻

Ollama 今日开发活动密集，主要集中在 Apple Silicon MLX 运行时的内存管理以及多模态模型支持方面。团队发现了一个流式处理器中的关键 goroutine/通道泄漏问题，同时合并了本地多模态 GGUF 模型的视频输入支持，并修复了切换模型思考层级时的 KV 缓存复用问题。Linux 桌面应用脚手架代码已上线，Windows 安装程序的加固工作也在持续推进。

---

## 2. 版本发布与破坏性变更

**过去 24 小时内无新版本发布。** 以下 PR 已合并，包含行为变更：

| PR | 变更 | 影响 |
|----|--------|--------|
| [#20037](https://github.com/ollama/ollama/pull/20037) | 在 `cmd/launch` 中解析模型源后标准化默认标签 | 修复了显式默认标签与源后缀组合时（如 `ornith:latest:local`）使用回退上下文限制的 launch 集成问题 |
| [#20464](https://github.com/ollama/ollama/pull/20464) | Gemma4：支持 Nemotron Bolt 渲染器 | 变更聊天模板选择逻辑；在量化导入时将每层嵌入提升至 8 位，同时保留共享投影精度 |
| [#20473](https://github.com/ollama/ollama/pull/20473) | 在 OpenAI 兼容层中将并行工具结果与前置调用配对 | 修复了 ID 重用导致早期工具结果被重命名的问题；影响 `/v1/chat/completions` 流式响应 |
| [#20471](https://github.com/ollama/ollama/pull/20471) | 功能令牌指标日志记录器 | 为令牌级仪表化新增遥测接口 |

---

## 3. 新模型与硬件支持

### 模型与渲染

- **多模态 GGUF 模型的视频输入** — [#12962](https://github.com/ollama/ollama/pull/12962) 已合并，API 新增原生 `videos` 字段，OpenAI 兼容接口支持内联 `video_url`，桌面端支持文件附件上传。不支持的后端（CPU、非 Metal）在推理前会拒绝视频请求。实现中所有渲染器共享一套规范化标签预处理流程。

- **Gemma4 + Nemotron Bolt** — [#20464](https://github.com/ollama/ollama/pull/20464) 从聊天模板中选择 Nemotron 渲染器，支持在文本与工具结果混合后继续模型回合，并在量化导入时将每层嵌入提升至 8 位，同时保留共享投影精度。

- **Apple Silicon MLX 上的 Qwen4 / Qwen3.8** — [#20339](https://github.com/ollama/ollama/pull/20339) 为小行 Metal 启动场景融合了 MXFP8 投影内核，将超连接 silu 和流混合折叠进投影尾函数，并对接共享专家内核。该 PR 独立于 [#20296](https://github.com/ollama/ollama/issues/20296)。

### 桌面端与平台

- **Linux 桌面应用** — [#20442](https://github.com/ollama/ollama/pull/20442) 提议采用 GTK/WebKitGTK 移植的 React UI 方案，并附带系统托盘图标。当前处于提案阶段，正在征询维护者意见。

- **Windows 安装路径选择器** — [#20472](https://github.com/ollama/ollama/pull/20472) 移除 `app/ollama.iss` 中的 `DisableDirPage=yes`，恢复交互式 `OllamaSetup.exe` 安装时的目标位置向导页。

### 量化与后端

- **MLX 运行时：`OLLAMA_MLX_CACHE_LIMIT`** — [#20076](https://github.com/ollama/ollama/pull/20076) 引入一个可选环境变量（字节数），用于限制 macOS 上的提示缓存和前缀缓存大小。在该平台上内存监控总是成功通过，否则缓存在主机内存压力下会无限增长。

---

## 4. 性能与优化

| PR / Issue | 领域 | 详情 |
|------------|------|---------|
| [#20339](https://github.com/ollama/ollama/pull/20339) | MLX / Metal | MXFP8 投影融合、小行 Metal 启动的超连接尾函数折叠；解码绑定的启动次数减少 → Qwen4/3.8 内核启动开销降低 |
| [#19964](https://github.com/ollama/ollama/pull/19964) | MLX 内存 | 将持久缓存增长从 `snapshotWorkspace` 中排除；验证 `pendingHistoryBytes` 是否按 `ramTarget` 检查，确保模拟的差一字节不足不会触发惰性历史驱逐 |
| [#19848](https://github.com/ollama/ollama/issues/19848) | Linux cgroups | 有限 cgroup 剩余空间按主机内存边界限制；对应 llama.cpp [#32811](https://github.com/ggml-org/llama.cpp/pull/32811)，解决超大提示缓存保存问题 |
| [#20407](https://github.com/ollama/ollama/pull/20407) | 服务器 `/v1/completions` | 跳过已废弃的额外 tokenize 调用；对 [#20298](https://github.com/ollama/ollama/issues/20298) 的部分修复 |
| [#19936](https://github.com/ollama/ollama/pull/19936) | SSE 错误传播 | 将 llama-server 流式 SSE 错误和不完整流传播给调用方（修复 [#19918](https://github.com/ollama/ollama/issues/19918)、[#19934](https://github.com/ollama/ollama/issues/19934)） |

---

## 5. 稳定性与回归问题

### 严重

- **[#20253](https://github.com/ollama/ollama/issues/20253) — qwen4 35b 切换思考层级时 KV 缓存不复用** *(已关闭)*  
  每次 `think` 参数变更都会触发缓存失效。Issue 中未明确解决方案状态，请查看关联的 PR。

- **[#17131](https://github.com/ollama/ollama/issues/17131) — 客户端断开连接时流式处理器泄漏 goroutine 和运行时装载槽** *(进行中，5 条评论)*  
  `GenerateHandler`、`PushHandler`、`ChatHandler` 和 `handleNativeChat` 使用无缓冲通道进行裸阻塞发送。客户端断开连接后 goroutine 和装载槽会孤立挂起。目前尚无修复 PR。

### 高优先级

- **[#20469](https://github.com/ollama/ollama/issues/20469) — 模型加载卡住（无限显示"Loading..."）** *(进行中，4 条评论)*  
  提供了复现步骤和截图，正在调查中。

- **[#20177](https://github.com/ollama/ollama/issues/20177) — MLX 运行时内存检查误将 Qwen4 35b PLE 表计入主机内存** *(进行中，3 条评论)*  
  `qwen4:35b-a3b-nvfp4` 在 32 GB Mac（M5）上拒绝加载，提示"模型需要 33.4 GiB 但仅有 24.5 GiB 可用"。MLX 运行时实际上不加载 NVFP4 PLE（n-placeholder）表，但加载检查错误地将其计入。

- **[#20349](https://github.com/ollama/ollama/issues/20349) — 损坏的 blob 在加载时静默返回错误输出** *(进行中，1 条评论)*  
  与之前的下载路径问题（[#17520](https://github.com/ollama/ollama/issues/17520)、[#17537](https://github.com/ollama/ollama/issues/17537) 不同）：`loadModel` / `scheduleRunner` 从不验证 blob 完整性，因此损坏的缓存 blob 会静默产生错误答案。

- **[#18632](https://github.com/ollama/ollama/issues/18632) — qwen3.8 `think: "high"` 静默回退为默认值（`medium`）** *(进行中，5 条评论)*  
  `/api/chat` 接受未在文档中说明的 `think` 值而不报错，并回退到 `medium`。模型的顶级 `xhigh` 在当前 API 下无法访问。

### 中优先级

- **[#20212](https://github.com/ollama/ollama/issues/20212) — 终端中 qwen3.8:27b 报 `Illegal Instruction` 崩溃** *(进行中，1 条评论)*  
  `llama-server` 在 Windows 上以 `0xc000001d` 退出；可能为 AVX-512 或 SIMD 不兼容问题。

- **[#19976](https://github.com/ollama/ollama/issues/19976) — HF 子串匹配拉取了错误的 GGUF 文件（`Q2_0` → `PQ2_0`）** *(已关闭)*  
  `hf.co/…:Q2_0` 下载了 `Ternary-Bonsai-2.5-27B-PQ2_0.gguf`，原因是子串匹配。可能已由近期 HF 导入变更解决。

### 低优先级 / 界面问题

- **[#20475](https://github.com/ollama/ollama/issues/20475) — 桌面应用缺少"关于"区域和更新检查器** *(进行中)*
- **[#20474](https://github.com/ollama/ollama/issues/20474) — CI 缓存碎片化：66 条记录，共 10.97 GB 全在 PR 引用上** *(进行中)*
- **[#20470](https://github.com/ollama/ollama/issues/20470) — eolaudit 发现已废弃的 Go 模块版本** *(进行中)*  
  `charmbracelet/bubbletea` 和 `lipgloss` 锁定到了已废弃的版本。

---

## 6. 对应用开发者的影响

**1. 流式处理器泄漏需密切关注。** 如果将 Ollama 作为长期运行的服务器且客户端连接间歇性断开，[#17131] 中的 goroutine/装载槽泄漏会导致运行时装载槽逐渐耗尽。在修复上线前请监控 goroutine 数量，必要时考虑定期重启进程。

**2. Qwen 模型的 think 参数校验较松。** 向 `qwen3.8` 或 `qwen4` 传入未记录在案的 `think` 值会静默回退到默认值。在发送请求前请根据 `/api/show` 返回的 `think` 列表做校验。

**3. 视频输入现已支持本地多模态模型。** 如果通过 Ollama 提供多模态 GGUF 模型服务，可以传入 `video_url` 或使用桌面端附件。请确认部署的后端类型（需要 Metal/CUDA；CPU 会返回明确错误）。

**4. Apple Silicon MLX 用户：内存核算更严格了。** [#20076](https://github.com/ollama/ollama/pull/20076) 中的 `OLLAMA_MLX_CACHE_LIMIT` 环境变量提供了明确的缓存上限。在内存受限的 32 GB Mac 上运行多模型工作负载时，建议设置此参数。

**5. Windows 安装程序现支持自定义路径。** 如果通过 `OllamaSetup.exe` 部署 Ollama，用户现在可以在交互式安装中选择安装位置。请相应更新部署脚本。

**6. 模型加载后请检查 blob 完整性。** [#20349] 中的静默损坏问题意味着磁盘上损坏的 blob 可能在不报任何错误的情况下产生错误输出。如果对正确性要求较高，请在应用层补充校验和验证。

---

*简报结束。数据来源：2026-12-14 github.com/ollama/ollama。*

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

<think>The user wants me to translate the entire English technical report into Simplified Chinese. I need to:

1. Translate all text content while preserving the Markdown structure
2. Keep all technical terms, URLs, code references, issue numbers, and identifiers in their original form
3. Use natural technical Chinese appropriate for a developer newsletter
4. Output ONLY the translation, no preamble or explanation

Let me translate section by section:

**Section 1: Today's Highlights**
- Keep as is in structure, translate the narrative

**Section 2: Releases & Breaking Changes**
- Translate the paragraphs
- Keep all PR numbers and URLs
- Keep the code/formatted text like `feat(packaging)!` as-is

**Section 3: New Model & Hardware Support**
- Translate table descriptions
- Keep URLs and PR references

**Section 4: Performance & Optimization**
- Translate descriptions

**Section 5: Stability & Regressions**
- Translate descriptions, keep identifiers

**Section 6: What This Means for Application Developers**
- Translate the narrative

Let me work through this carefully, maintaining the exact markdown structure including tables with their alignment rows (|---|).

Key technical terms to consider:
- OpenAI-compatible → OpenAI 兼容
- Chat Completions / Responses API → Chat Completions / Responses API (keep these English as they're API names)
- streaming → 流式
- deployment → 部署
- health check → 健康检查
- queue latency → 队列延迟
- budget → 预算/配额
- breaking change → 破坏性变更
- SDK → SDK
- wheel → wheel (Python package term, usually kept in English)
- latency → 延迟
- metric → 指标
- guardrail → 护栏（功能）/ guardrail


- routing → 路由
- cache → 缓存
- permission → 权限
- bug → 缺陷
- issue → Issue（问题）
- PR → PR（Pull Request）

Now I'll translate the full report:
</think>


# LiteLLM 每日简报 — 2026-12-14

---

## 1. 今日要闻

LiteLLM 工程团队正深入推进打包基础设施改造，计划将原生运行时独立为一个独立的 wheel，并启用跨平台通用 SDK 分发。在稳定性方面，多个高影响缺陷已修复——包括 DeepSeek 400 错误（Headroom CCR 流式处理）、Bedrock `reasoning_effort` 丢失，以及缓存控制权限绕过——与此同时，新功能工作正在推进路由器的令牌配额限制和仪表板按项目粒度的请求日志记录。

---

## 2. 版本发布与破坏性变更

**过去 24 小时内无新版本发布。** 不过，有三个开放中的 PR 预示着即将到来的重大打包模型变更：

- **#58472** — `feat(packaging)!`: Ship universal SDK wheels with a matching native runtime. 两个 SDK 包现在依赖同一个原生运行时，支持单一 wheel 发布覆盖所有支持的平台。*（对于通过名称安装预发布版本且使用旧版 `uv` 的用户而言属于破坏性变更；需升级 `uv` 或固定相同版本的 `litellm-core`。）*  
  → https://github.com/BerriAI/litellm/pull/58472

- **#58469** — `feat(packaging)`: Build a standalone native runtime from locked sources. Rust 扩展工作区和模型目录现打包为独立源码归档，可通过 Maturin 在检出的代码库外重新构建。  
  → https://github.com/BerriAI/litellm/pull/58469

- **#58538** — `refactor(test)`: Check the Windows SDK wheel and its declared runtime together — 为将 SDK 和 Rust 扩展拆分为两个独立 wheel 做铺垫。  
  → https://github.com/BerriAI/litellm/pull/58538

- **#58544** — `refactor(packaging)`: Give the standalone distribution build its own CI workflow and name.  
  → https://github.com/BerriAI/litellm/pull/58544

---

## 3. 新模型与硬件支持

| 项目 | 说明 | PR / Issue |
|------|-------------|------------|
| **The Grid AI** | 新增 OpenAI 兼容提供商；支持 Chat Completions 和 Responses API，覆盖 17 种模型，并按模型在成本映射表中配置单价。 | #39907 → https://github.com/BerriAI/litellm/pull/39907 |
| **Bourse** | 新增 OpenAI 兼容提供商（以 11–58% 低于官方定价转售闲置 AI 算力）。现已通过标准 `/v1/chat/completions` 直通可用。 | #41035 → https://github.com/BerriAI/litellm/issues/41035 |
| **vLLM 基于健康的路由** | 可选的每部署 `GET /health` 端点检查，用于路由决策，避免在健康探测时产生令牌生成开销。 | #58482 → https://github.com/BerriAI/litellm/issues/58482 |
| **Bedrock batch `vpcConfig`** | 允许在 `config.yaml` 的 Bedrock batch 模型定义中配置 `subnetIds` 和 `securityGroupIds`，支持私有子网批量作业。 | #58055 → https://github.com/BerriAI/litellm/issues/58055 |
| **vLLM `agent_message` 转换** | 可选的 Responses `agent_message` → Chat 映射，支持通过 `hosted_vllm` 和 `custom_openai` 对接自托管后端。 | #56798 → https://github.com/BerriAI/litellm/issues/56798 |
| **缺失的 OpenAI 参数** | 新增 5 个缺失的 Chat Completion 参数到 `OPENAI_CHAT_COMPLETION_PARAMS`：`store`、`prompt_cache_key`、`prompt_cache_retention`、`safety_identifier`、`verbosity`。 | #21360 → https://github.com/BerriAI/litellm/pull/21360 |

---

## 4. 性能与优化

| 领域 | 变更 | 说明 |
|------|--------|---------|
| **路由器令牌配额** | **新增** — 每部署 `max_output_tokens_cap` | 对每个部署的输出令牌设置硬上限；约束 vLLM 前端部署的队列延迟和 KV 缓存/队列内存。 | #48772 → https://github.com/BerriAI/litellm/pull/48772 |
| **Provider 发现** | Provider 读取增加边界和页面截止时间 | Worker 在超时前终止停滞的读取；在清理未完成时拒绝新的读取器。凭证刷新现已有界。 | #58507 → https://github.com/BerriAI/litellm/pull/58507 |
| **Datadog 指标** | `litellm.overhead.latency` 独立发出 | `litellm_overhead_time_ms`（请求时间 − LLM API 时间）现作为一等 Datadog 指标发出。 | #28548 → https://github.com/BerriAI/litellm/pull/28548 |
| **流式成本日志** | 新功能：暴露日志记录的成本是否使用了 Provider 最终用量 | 有助于在客户端提前断开或流中断时调试计费差异。 | #57795 → https://github.com/BerriAI/litellm/issues/57795 |
| **MCP 客户端超时** | 可选的每服务器超时重置，触发条件为 `notifications/progress` | 每次上游进度通知重置调用超时，由 `max_total_timeout` 限制总时长。 | #57786 → https://github.com/BerriAI/litellm/issues/57786 |
| **护栏开销** | **已修复** — `litellm_overhead_latency_metric` 现排除护栏时间 | 此前错误地包含了护栏执行时间；已修复以符合文档描述的行为。 | #57343 → https://github.com/BerriAI/litellm/issues/57343 |

---

## 5. 稳定性与回归问题

### 已关闭（已修复）
| 严重程度 | Issue | 摘要 | PR |
|----------|-------|---------|----|
| **高** | #40068 | Headroom CCR 流式转换在上游请求中遗留了 `stream_options` → DeepSeek 400 错误。 | —（已关闭，无关联 PR） |
| **高** | #58423 | 缓存控制权限检查在出错时静默吞掉异常，让请求直接通过。 | —（已关闭） |
| **高** | #34105 | Bedrock Converse 对非 Anthropic/Nova2/GPT-OSS 模型（如 Qwen3）的 `reasoning_effort` 进行静默丢弃。 | —（已关闭） |
| **中** | #57343 | `litellm_overhead_latency_metric` 包含了护栏时间，与文档描述不符。 | —（已关闭） |
| **中** | #58454 | 流式 Responses 和 text completions 过早释放了 `max_parallel_requests` 槽位。 | —（已关闭） |
| **中** | #41265 | Presidio 护栏在 `/v1/chat/completions` 和 `/v1/messages` 的对话历史中从未扫描工具调用参数。 | —（已关闭） |
| **中** | #40104 | `sensitive_data_masker` 无法屏蔽复数字段名（如 `passwords`、`secrets`）。 | —（已关闭） |
| **中** | #40128 | 缓存键因 Python 字典插入顺序不同而变化 → 相同请求可能未命中缓存。 | —（已关闭） |
| **中** | #41097 | Aporia 护栏在 4 种判决结果中有 3 种未修改地转发原始内容。 | —（已关闭） |
| **中** | #40120 | `HiddenParamsAsyncIteratorWrapper` 在流式 `/v1/responses` 时跳过容器所有权记录。 | —（已关闭） |
| **中** | #49860 | Vertex AI `gemini-4-argon` 显式上下文缓存返回 HTTP 400。 | #49860 → https://github.com/BerriAI/litellm/pull/49860 |
| **低** | #58434 | 在一个 Router 上设置 `default_fallbacks` 污染了其他路由器的重试行为。 | —（已关闭） |

### 开放中（进行中）
| 严重程度 | Issue | 摘要 | 持续时间 |
|----------|-------|---------|-----|
| **高** | #34281 | 在 HomeLab 场景下主机离线时健康检查硬性失败；需要优雅降级。 | 145 天 |
| **中** | #26097 | 自托管安装因 `prisma generate` 未获许可而失败。 | 238 天 |
| **中** | #40654 | Responses-to-Chat 桥接在流式和非流式结果中丢弃了原始 `reasoning_text`。 | 95 天 |
| **中** | #41049 | DeepSeek V4.1 Flash 在流式响应中缺少 `reasoning_content`。 | 91 天 |
| **低** | #30008 | v1.87.1 中自定义脱敏标签（`keyword_redaction_tag`、`pattern_redaction_format`）不生效。 | 188 天 |

---

## 6. 对应用开发者的影响

**部署与路由：**
- 如果你运营 vLLM 后端部署，即将推出的每部署 `max_output_tokens_cap` 将允许你比当前提供商级限制更精确地约束队列延迟和内存。
- 新的 `GET /health` 路由选项避免了健康探测时的令牌生成开销——如果你运行大规模集群且频繁执行健康检查，这会很有帮助。

**可靠性：**
- 两个影响流式 Responses/text completions 的缺陷已关闭：槽位过早释放（#58454）和 Headroom CCR 导致 DeepSeek 400 错误（#40068）。如果你在这些路径上使用流式处理，请确认你的错误率已恢复正常。
- 缓存控制权限绕过（#58423）是一个安全相关的缺陷；如果你依赖缓存控制头，请确认你的部署已更新到最近的补丁版本。

**成本与可观测性：**
- `litellm.overhead.latency` 现作为独立 Datadog 指标发出（#28548）——无需手动计算即可更方便地关联延迟分解。
- 流式成本日志现已暴露日志记录的成本是否使用了 Provider 最终用量块（#57795）——可用于审计中断流上的计费差异。

**打包 / 升级规划：**
- 即将到来的通用 SDK wheel 变更（#58472）对使用旧版 `uv` 的 CI 流水线属于破坏性变更。请通知你的 DevOps 团队；在采用下一个版本前升级 `uv`。

**新提供商：**
- The Grid AI 和 Bourse 现已作为 LiteLLM 提供商可用，拓展了在 OpenAI 兼容端点上以低于官方定价 11–58% 的成本优化推理选项。

---

*简报数据来源于 `BerriAI/litellm` GitHub 仓库 — 2026-12-14。*

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. Let me translate it carefully, maintaining all the formatting, tables, markdown structure, and technical accuracy. I need to use natural technical Chinese that's appropriate for a Chinese developer newsletter.

Let me go through this systematically:

1. Title and date
2. Section 1: Today's Highlights
3. Section 2: Releases & Breaking Changes
4. Section 3: New Model & Hardware Support (table)
5. Section 4: Performance & Optimization (table)
6. Section 5: Stability & Regressions (with emoji indicators)
7. Section 6: What This Means for Application Developers (numbered list)
8. End note

I need to be careful with:
- Technical terms (keep many in English or use established Chinese equivalents)
- Tables - preserve formatting
- Emoji - keep them
- URLs and issue references - keep as-is
- Bold text - preserve
- Code-like text (like #22854, PR #23451, etc.) - keep as-is

Let me translate:
</think>


# Unsloth Digest — 2026-12-14

---

## 1. 今日要闻

过去 24 小时内未发布正式版本，但开发活动在三个方向上十分密集：ROCm/HIP 性能回退（影响 Qwen4 及可能在 AMD 硬件上运行的其他模型，Issue #22854，13 条评论）、一批涉及训练稳定性和前端性能预算的修复合并，以及作曲家"+"菜单和 Hyprland/wlroots 合成器远程桌面入口支持的 UI 工作。

---

## 2. 版本发布与破坏性变更

**过去 24 小时无版本发布。** 项目当前运行于 `main` 分支，桌面版最新测试版约为 v0.1.933–v0.1.934。本日无迁移说明或弃用通知。

---

## 3. 新模型与硬件支持

| 主题 | 详情 | 链接 |
|---|---|---|
| **AMD gfx1201（RDNA 4？）GPU 检测** | Unsloth Desktop 无法识别 gfx1201 架构的 AMD GPU；可能是 ROCm/设备枚举环节的问题 | [#22093](https://github.com/unslothai/unsloth/issues/22093) |
| **旧款 AMD XDNA NPU（Ryzen AI 100/200）** | 功能请求：扩展 NPU 支持至 AMD Ryzen AI 100/200 系列（XDNA 1）；当前仅支持 XDNA 2+ | [#18501](https://github.com/unslothai/unsloth/issues/18501) |
| **AMD ONNX Runtime GenAI（OGA）混合执行** | 请求在现有 FastFlowLM（Q4NX）和 llama.cpp（GGUF）后端之外新增 ONNX Runtime GenAI，作为 AMD Ryzen AI 的第三种后端选项 | [#20835](https://github.com/unslothai/unsloth/issues/20835) |
| **MiniMax-H3-Image on ROCm** | Vision patch embed 改为在 HIP 上以 matmul 方式执行（原为 Conv3d 路径），首次编码从 **195 s 降至 0.6 s**（RX 7900 XTX） | [PR #23451](https://github.com/unslothai/unsloth/pull/23451) |
| **Qwen4 f16 KV cache on ROCm** | 新 PR：在 Qwen4 resident plan 达到 64K tokens 后保留 f16 KV cache，避免使用没有快速 HIP kernel 的 q8_0 KV 解码 | [PR #22924](https://github.com/unslothai/unsloth/pull/22924) |

---

## 4. 性能与优化

| 领域 | 详情 | 影响 | 链接 |
|---|---|---|---|
| **MiniMax-H3-Image 编码（ROCm）** | Patch embed 在 HIP 上改为 matmul 而非 Conv3d | 冷编码：**195 s → 0.6 s**（RX 7900 XTX） | [PR #23451](https://github.com/unslothai/unsloth/pull/23451) |
| **MiniMax-H3 Ref2VA 阶段化** | 仅将实际读取的参考帧发送给 sd.cpp，而非将所有解码帧以 base64 PNG 形式发送 | 阶段化 **2.6× 提速**，内存减半 | [PR #23449](https://github.com/unslothai/unsloth/pull/23449) |
| **前端启动预算** | 延迟加载页面英文字符串；main 分支已超出启动预算 16.3 KB | 启动 JS 重新回到 1241.9 KB 预算以内 | [PR #23437](https://github.com/unslothai/unsloth/pull/23437) |
| **LTX-2.5 VAE tile 解码** | 在离散 NVIDIA 显卡上按一个 fp32 波段进行价格分级的 VAE 解码，而非全 clip | 降低瓦片解码的 GPU 显存压力 | [PR #23476](https://github.com/unslothai/unsloth/pull/23476) |
| **Xet 下载断点续传** | 大型 GGUF 文件通过 Xet 下载时，现在能扛住网络抖动而不从头开始 | 慢速/不稳定网络连接下的可靠性提升 | [PR #23478](https://github.com/unslothai/unsloth/pull/23478) |
| **MLX 投机解码器 prompt 上下文** | DFlash 解码器在缓存命中时现在保留其 prompt features，修复了后续轮次 accept 率下降问题 | MLX 上的正确性 + 吞吐提升 | [PR #23459](https://github.com/unslothai/unsloth/pull/23459) |
| **Qwen4-35B-A3B 速度回退（AMD）** | llama.cpp 更新后，RX 6800 XT 上 IQ3_XXS 量化吞吐从 **49 t/s 降至 18–20 t/s** | 约 60% 吞吐回退 | [#22854](https://github.com/unslothai/unsloth/issues/22854) |
| **Inkling-2-Mini Vulkan 性能回退** | AMD Radeon 780M Vulkan 后端在近期更新后出现大幅性能损失 | AMD 集显 Vulkan 性能下降 | [#20518](https://github.com/unslothai/unsloth/issues/20518) |

---

## 5. 稳定性与回退

**按严重程度排序（估算用户影响面）：**

🔴 **严重 — 性能回退（AMD）**
- **Qwen4-35B-A3B（IQ3_XXS）在 RX 6800 XT 上吞吐减半**：捆绑的 llama.cpp 更新后，从 49 t/s 降至约 18–20 t/s。影响所有在 AMD 上运行量化 Qwen4 GGUF 模型的用户。目前尚未有关联修复 PR。
- **llama-server 在 AMD ROCm 上崩溃**（Radeon 890M，gfx1150），退出码 `0xC0000374` — HIP 后端内存损坏或堆错误。影响 Unsloth Desktop v0.1.926-beta。
  - [#20432](https://github.com/unslothai/unsloth/issues/20432) — Radeon 890M，Windows ROCm
  - [#20480](https://github.com/unslothai/unsloth/issues/20480) — Radeon 8060S（gfx1151），约 100 tokens 后崩溃

🟠 **高危 — 正确性缺陷**
- **长对话 KV cache 丢失**：模型重载后，对话会重新执行完整 prefill，因为 KV slot 仅在 idle 自动卸载时保存，重载时未保存（[#9037](https://github.com/unslothai/unsloth/issues/9037)，10 条评论）。
- **上下文长度压缩导致对话历史丢失**：超长消息轮次可能抹掉整个聊天历史（[#20305](https://github.com/unslothai/unsloth/issues/20305)）。
- **AMD QLoRA 训练后的 Qwen4-35B-A3B GGUF 合并导出失败**：训练成功后张量映射错误（PLE/ngram embedding）（[#22973](https://github.com/unslothai/unsloth/issues/22973)）。
- **对话回忆块使 Connections 上 prompt-prefix 缓存失效**：每条新消息都会移动该块，破坏 prompt 缓存复用（[#22817](https://github.com/unslothai/unsloth/issues/22817)）。

🟡 **中等 — 可用性 / 边缘情况**
- **弹出媒体时取消替换模型的生成中任务**（[#23301](https://github.com/unslothai/unsloth/issues/23301)）。
- **Windows 桌面浏览器面板中 Discord 登录白页**（[#23208](https://github.com/unslothai/unsloth/issues/23208)）— *已关闭*，修复进行中。
- **Windows Smart App Control 阻止未签名 `libtorchaudio.pyd`**（[#22805](https://github.com/unslothai/unsloth/issues/22805)）。
- **audio.cpp 模型的 VRAM 估算严重偏高**，导致小模型无法加载（[#22815](https://github.com/unslothai/unsloth/issues/22815)）。
- **Pi 会话导入静默反转多个图片附件**（[#23348](https://github.com/unslothai/unsloth/issues/23348)）。
- **EPUB 页码泄露至知识库文本**（[#23239](https://github.com/unslothai/unsloth/pull/23239)）— *修复已合并*。

---

## 6. 对应用开发者的启示

**面向推理基础设施工程师：**

1. **AMD ROCm 是当前风险最高的后端。** Qwen4 吞吐回退（#22854）、ROCm llama-server 崩溃（#20432、#20480）与量化 KV 缺少快速 HIP kernel（#22924）三者叠加，意味着在 AMD RDNA 3+ 硬件上生产部署前应审慎验证。如你在 AMD 上运行 Qwen4 GGUF 模型，建议锁定 llama.cpp 版本直至问题解决。

2. **MiniMax-H3 图像编码路径在 ROCm 上获得了巨大优化**（195 s → 0.6 s）。如你在 AMD 硬件上提供 MiniMax-H3-Image 服务，PR #23451 代表了近 300 倍的冷编码改善，合并至稳定版后值得升级。

3. **Xet 下载断点续传修复**（#23478）对跨 WAN 拉取大型 GGUF 文件的部署流水线意义重大——此前一次网络抖动即可导致 33 GB 下载从头再来。

4. **MLX 投机解码有正确性修复**（#23459）：Apple Silicon 用户注意，DFlash 解码器因缓存命中时未保留 prompt 上下文，导致多轮后 accept 率下降。此修复合并至稳定版后 Apple Silicon 推理用户应尽快升级。

5. **GRPO/RLOO 训练现在默认将内存中的策略快照为参考模型**（PR #23475），与 DPO/KTO 行为对齐。如你在单一进程内链式执行 SFT → GRPO，参考模型现将默认正确。

6. **前端 bundle 体积重回预算以内**（#23437），这意味着 PR CI 流水线将恢复通过——这是对贡献者的体验改善，不涉及生产环境。

7. **对于 AMD+NVIDIA 混合多卡 setups**，GPU 选择目前尚不支持用户手动配置（#21383）。如果你的 AMD 集显比 NVIDIA 独显有更多可用显存，Unsloth Studio 仍可能选错设备。请关注此 ticket 以获取手动 GPU 覆盖功能进展。

---

*本 digest 数据来源：github.com/unslothai/unsloth，数据日期：2026-12-14。*

</details>

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*
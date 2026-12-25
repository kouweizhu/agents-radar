# AI 基础设施日报 2026-12-25

> 生成时间: 2026-12-25 02:44 UTC | 覆盖项目: 6 个

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## 横向对比

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to:

1. Translate all text content to Simplified Chinese
2. Keep all Markdown structure intact (headings, tables, lists, blockquotes, horizontal rules, bold/italic, emoji)
3. Keep all technical identifiers as-is (project names, repo slugs, version numbers, issue/PR numbers, URLs, etc.)
4. Use natural technical Chinese register - not literal word-for-word
5. Output ONLY the translation - no preamble, no explanation, no markdown fences

Let me translate this carefully, maintaining the structure and using appropriate Chinese technical terminology.

Key terms to translate:
- "Cross-Project Digest" → "跨项目摘要"
- "Ecosystem Overview" → "生态概览"
- "Activity Comparison" → "活跃度对比"
- "Model Support Race" → "模型支持竞赛"
- "Performance Frontier" → "性能前沿"
- "Layer Positioning" → "层级定位"
- "Trend Signals" → "趋势信号"
- "Infrastructure Engineers" → "基础设施工程师"
- "Technical Decision-Makers" → "技术决策者"

Let me go through it section by section.
</think>


# AI 基础设施生态圈 — 跨项目摘要

## 2026-12-25

---

## 1. 生态概览

AI 推理基础设施栈正在同时经历分化与收敛：硬件后端覆盖范围急剧扩张（NVIDIA Blackwell、AMD RDNA4、Intel Xe2、Apple MLX、Ascend NPU、RISC-V、Haiku OS），而两条主线却将整个生态推向收敛——**多模态 Agent 化Serving**（视觉-语言-动作模型、工具调用、引擎热重载）和**多级 KV 内存分层架构**（offloading、PD 分离、投机解码）。本期摘要覆盖的五个项目代表了栈的四个不同层级，LiteLLM 则以路由网关的身份运行在所有项目之上。生产推理引擎层正在上演 vLLM 与 SGLang 的正面交锋，而 llama.cpp 作为跨设备参考运行时仍保持着无可替代的广度。

---

## 2. 活跃度对比

| 项目 | Issues（总计） | PRs（总计） | 24h 内发布 | 核心关注领域 |
|------|---------------|-------------|-----------|-------------|
| **vLLM** | 154 | 500+ | 无 | ViT CUDA Graph、KV offloading、Rust 前端对齐 |
| **SGLang** | 71 | 500+ | 无 | PD 分离（AMD）、Physical AI、Apple Silicon 重构 |
| **llama.cpp** | 14 | 500+ | **10 次提交** | OpenCL GMEM 内核、Sycl Xe2 DPAS、Haiku OS 支持 |
| **Ollama** | 75 | 500+ | **v0.40.26** | 上下文自动适配、MLX 优化、MCP/Agent stdio 协议 |
| **Unsloth** | ~50 | 500+ | **v0.1.942-beta** | RDNA4 GRPO、NVFP4 FSDP2 修复、Git-in-Chat UI |
| **LiteLLM** | 75 | 500+ | **v1.114.3、v1.115.1** | Postgres 健康检查、BeatAPI provider、Rust 成本计算库 |

**观察：**
- **llama.cpp** 按提交量是最活跃的项目（24h 内 10 次提交），这反映了它需要维护的硬件平台覆盖面极广。
- **vLLM** 积压的 Issue 最多（154 个），与其企业级采纳量和多模态硬件支持广度相称。
- **SGLang** Issue 数最低（71 个），但路线图推进极为激进（Physical AI、Apple Silicon），说明 Issue 流转很快，或大量工作分流到了 vLLM 侧。
- **Ollama** 是唯一一个在后端改进同时维护 UI 产品的项目，工程资源因此被分散。

---

## 3. 模型支持竞赛

### 按架构 / 系列

| 模型系列 | vLLM | SGLang | llama.cpp | Ollama | Unsloth |
|---------|------|--------|-----------|--------|---------|
| **Qwen4** | ✅ 原生 tokenizer（RFC） | ✅ TP8/CP8（D4.1） | — | — | — |
| **Qwen3-VL** | ✅ M-RoPE 修复待合入 | ✅ D4.1 CP8 | — | — | — |
| **DeepSeek-V4.1** | ✅ | ✅ CP 解码稳定化 | — | — | — |
| **GLM-5.4/5.3** | — | ✅ FP8（H20 上线问题） | — | — | — |
| **Mistral 5 Nano** | ✅ ROCm R9700 | — | — | — | — |
| **Mistral 5 Flash** | — | — | ✅ GGUF + MXFP4（需求） | — | — |
| **Nemotron 3.5 ASR** | ✅ Streaming | — | — | — | — |
| **ERNIE 5.5** | — | — | ✅ 刚合入 | — | — |
| **Dory2.0** | — | — | — | ✅ 需求中 | — |
| **Kimi K3 / K2.5** | ✅ PDL 竞态修复 | — | — | — | — |
| **LTX Video** | — | — | — | — | ✅ RX 9000 优化 |
| **Gemma 4** | — | — | — | ✅ Grammar 约束 | — |

### 分项冠军

| 类别 | 领先者 | 优势所在 |
|------|--------|---------|
| NVIDIA 生产级 | **vLLM** | Rust 前端对齐、KV offloading 成熟度 |
| AMD 生产级 | **SGLang** | AMD 上 PD 分离、Mooncake 集成 |
| 多模态（视觉） | **vLLM** | ViT CUDA Graph RFC，mm_device_do_normalize 覆盖 40+ 架构 |
| Agentic / 工具调用 | **SGLang + Ollama** | Glimmer parser 修复、MCP stdio 协议 |
| 本地 / 边缘运行时 | **llama.cpp** | 硬件覆盖无出其右，10+ 后端 |
| 微调 | **Unsloth** | GRPO 加速、RDNA4 LoRA 正确性 |
| 企业级网关 | **LiteLLM** | BeatAPI、多 provider 路由 |
| Apple Silicon | **Ollama** | MLX runner + prompt cache 修复 |

---

## 4. 性能前沿

整个生态的优化工作聚焦在五个方向上：

### KV 内存（全项目）

- **vLLM**：请求级 promotion（#66782）、TP 无感知 offloading（#61886）、hugetlbfs CPU 层（#75105）、零开销 idle connector（#77160）
- **SGLang**：HiCache OOM 回退（活跃 bug #60581）、VLM 动态 VRAM 上界修复（修复后增长从 +9.29 GiB → +23.7 MiB）
- **llama.cpp**：Q4_0 KV cache 回退（Vulkan，#25596）；CUDA sparse FA 解码 PR 中（#34075）
- **Ollama**：MLX DFlash2 前缀缓存修复（#20517）、按 GPU 内存自动适配上下文（#20883）

### 量化（vLLM、SGLang、llama.cpp）

- **NVFP4**：vLLQ MoE 激活尺度缺失修复（#45320）；SGLang 在线权重量化（#55912）峰值显存降低 2×；llama.cpp TQ1_G 三值（type 144）
- **FP8**：vLLM RTX PRO 5000 调优（#74607）；SGLang SM90 FP8 KV 直通路径（#60897）
- **IQ4/IQ3**：llama.cpp IQ2/IQ3 零值映射到 `+1` 的 DC 偏置问题（#35179）

### 分布式 Serving（vLLM、SGLang）

- **Prefill-Decode 分离**：SGLang 在 AMD 侧领先（GLM-5.x DSA DCP on MI355X，#58640）；vLLM gRPC 环回（#71356）
- **角色切换**：SGLang 设备端 PD 角色间权重重分片（#57874）
- **延迟 Decode**：SGLang 晚期 DP 放置以减少 prefill 队列等待（#58699）

### 内核优化（全项目）

- **Blackwell（SM120）**：vLLM 投机解码校验；SGLang 跟踪（#60660）
- **AMD RDNA4**：Unsloth GRPO 加速 1.3–4×（#26192）；vLLM M-RoPE + RMSNorm 融合（#77432）；SGLang GLM-5.3 MXFP4 MoE 路由加速 1.14–2.83×（#60639）
- **Intel Xe2（Sycl）**：llama.cpp DPAS F16-KV + 重分块 Q8_0 解码（#32486）；K/V staging 与计算 overlap（#34832）
- **ViT**：vLLM 全链路 CUDA Graph RFC（多模态模型，#38175，76 条评论——本期摘要互动量最高）

### 投机解码（vLLM、SGLang、llama.cpp、Ollama）

- **vLLM**：MoE 数据并行异步动态 SD（#77699）；DFlash-2 滑动窗口 bug（#75894，1M 上下文时失效）
- **SGLang**：在线权重量化（#55912）；NextN draft 权重索引（#55685）
- **llama.cpp**：Qwen35 MoE 上 DSpark/DFlash temp-0 输出恒等式失效（#31472，状态 stale）
- **Ollama**：MLX DFlash2 前缀缓存修复（#20517）

---

## 5. 层级定位

每个项目在 Serving 栈中占据独特的位置：

```
┌─────────────────────────────────────────────────┐
│  Gateway / Routing Layer                        │
│  LiteLLM  (multi-provider OpenAI-compatible)    │
└────────────────────┬────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────┐
│  Production Inference Engines (cloud, GPU)      │
│  vLLM        vs.        SGLang                  │
│  (Rust frontend,        (Multimodal, PD disagg, │
│   KV offloading,         Physical AI, Apple Si)  │
│   enterprise stability)                         │
└────────────────────┬────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────┐
│  Local / Edge Runtime (all devices)             │
│  llama.cpp  (reference runtime, all backends)   │
│  Ollama     (API + UX wrapper over llama.cpp)   │
└────────────────────┬────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────┐
│  Training / Fine-tuning Layer                   │
│  Unsloth    (GRPO, FSDP2, AMD RDNA4, MLX)      │
└─────────────────────────────────────────────────┘
```

**核心差异：**

| 维度 | vLLM | SGLang | llama.cpp | Ollama | Unsloth |
|------|------|--------|-----------|--------|---------|
| **目标用户** | 基础设施工程师、云厂商 | 基础设施工程师、多模态应用开发者 | 开发者、嵌入式、学术研究 | 终端用户、本地部署 | 微调从业者 |
| **部署方式** | Kubernetes、云 VM | Kubernetes、云 VM | 任意设备 | 本地桌面 | 本地 GPU 工作站 |
| **可定制性** | 插件式 KV connector | 后端脚本 | 后端编译 | Modelfile | Unsloth Zoo |
| **多模态** | 发展期（ViT CUDA Graph） | 强势（PD 分离、多模态） | 有限（图像/音频） | 中等（工具调用） | 中等（视觉模型） |
| **Rust 组件** | 前端对齐 RFC（进行中） | — | — | — | — |
| **Apple Silicon** | — | RFC（#32321） | ✅ Metal | ✅ MLX runner | — |
| **Windows** | ✅ | ✅ | ✅ Vulkan | ✅ Desktop app | ✅ Desktop app（被误报） |

---

## 6. 趋势信号

### 给基础设施工程师和技术决策者的建议

**1. 多模态已不再是实验性特性——它已经成为生产基础设施。**
vLLM（ViT CUDA Graph RFC，mm_device_do_normalize 覆盖 40+ 架构）和 SGLang（Physical AI / 机器人路线图，#53203）都在为视觉-语言-动作模型构建系统性支持。在 2026 年赢得多模态的推理引擎，将主导整个 Agentic Serving 层。

**2. AMD ROCm 的故事正在到达临界点。**
R9700 上的 Mistral 5 Nano（vLLM）、MI355X 上的 GLM-5.x DCP（SGLang）以及 Unsloth 对 RDNA4 LoRA/GRPO 正确性的集中修复，共同表明 AMD 硬件已不再是二等公民。有 GPU 采购限制的团队应将 AMD 评估为 vLLM/SGLang 的可行目标——ROCm 路径现已可用于 prefill 和 decode 工作负载。

**3. KV 内存分离是推理优化的下一个主战场。**
每个项目都在向多级 KV 管理收敛：vLLM 的 OffloadingConnector、SGLang 的 HiCache、llama.cpp 的 q4_0 KV cache、Ollama 的上下文自动适配。经济驱动因素很明确——256K+ 上下文窗口使 KV 内存成为瓶颈所在。各引擎间性能差异将主要取决于 offloading 成熟度。

**4. Rust 正在进入推理 Serving 的热路径。**
vLLM 的 Rust 前端路线图（#44280）目标是与 Python 引擎功能对齐，LiteLLM 的成本路由（#61178）现在也委托给 Rust crate。架构模式已经清晰——延迟关键路径用 Rust，编排层用 Python。

**5. Apple Silicon 作为正经推理目标正在加速。**
SGLang 的 Apple Silicon 重构（经 Torch SRT 使用 MLX，#32321）和 Ollama 的 MLX runner + prompt cache 修复代表两条独立推进路线。对于没有独立 GPU 的本地推理场景，Apple M 系列芯片的统一内存正在成为一个可信的选项，尤其在微调（Unsloth MLX）和本地 Serving（Ollama）场景下。

**6. 投机解码在走向成熟，但正确性缺口依然存在。**
DSpark 和 DFlash 已在多个引擎中落地，但正确性 bug 仍在出现：vLLM DFlash-2 在 1M 上下文（#75894）、llama.cpp MoE 上 temp-0 输出恒等式（#31472）、Ollama MLX DFlash2 前缀缓存（#20517）。依赖投机解码的团队应在生产部署前对长上下文场景下的输出质量进行专项审计。

**7. Windows 是最脆弱的桌面平台。**
误报木马（Unsloth `0.1.941` 被标记）、Smart App Control DLL 拦截（Unsloth）、未加引号的启动路径（Ollama，CWE-428）、强制 mmap 分页回退（Unsloth `0.1.941` 解码速度降 7×）——这些问题说明 Windows 桌面部署需要专项工程投入。如果你的应用面向 Windows 用户，需要在 Windows Defender、Smart App Control 和 Windows on ARM 上分别安排验证周期。

**8. LiteLLM 多 provider 层正在走向稳定，但凭证安全仍是隐患。**
LiteLLM 的新 provider（BeatAPI、SerpWiz、BetterToken）和 Rust 成本路由标志着一个成熟网关产品的成型，但通过 `api_base` 覆盖窃取凭证的风险（#31467）尚未解决。所有经 LiteLLM 路由敏感流量的团队应施加网络出站控制，并在用户提供的请求参数中避免暴露凭证。

---

*跨项目摘要来源：github.com/vllm-project/vllm · github.com/sgl-project/sglang · github.com/ggml-org/llama.cpp · github.com/ollama/ollama · github.com/BerriAI/litellm · github.com/unslothai/unsloth · 2026-12-25*

---

## 各项目详细报告

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

<think>The user wants me to translate this English technical report about the vLLM project into Simplified Chinese. I need to:

1. Translate the content accurately while maintaining the markdown structure
2. Use natural technical Chinese suitable for a Chinese developer newsletter
3. Keep all technical terms, URLs, issue numbers, and identifiers in their original form
4. Preserve the formatting (tables, lists, headings, bold text, etc.)
5. Output only the translation without any preamble or fences

Let me translate section by section:

Title: vLLM Project Digest — 2026-12-25

Section 1: Today's Highlights
Section 2: Releases & Breaking Changes
Section 3: New Model & Hardware Support
Section 4: Performance & Optimization
Section 5: Stability & Regressions
Section 6: What This Means for Application Developers

I'll translate each section carefully, using appropriate Chinese technical terminology. Key terms to translate consistently:
- CUDA Graph → CUDA Graph (keep as-is for technical term)
- multimodal → 多模态
- inference → 推理
- RFC (Request for Comments) → RFC（设计提案）
- serving → 服务部署 / Serving
- bug → 缺陷 / 问题
- regression → 回归问题
- release → 版本
- breaking changes → 破坏性变更
- hardware → 硬件
- quantization → 量化
- architecture → 架构
- performance → 性能
- optimization → 优化
- stability → 稳定性
- severity → 严重程度
- actionable takeaways → 可操作建议
- hot reload → 热重载
- warm restart → 热重启
- speculative decoding → 投机解码
- KV offloading → KV 卸载
- tensor parallelism → 张量并行
- prefix caching → 前缀缓存
- structured output → 结构化输出

Let me translate now:
</think>


# vLLM 项目简报 — 2026-12-25

## 1. 今日要点

vLLM 社区正在积极推进多模态和推理可靠性方面的进展。一项重要的 RFC（设计提案 #38175）提出为视觉 Transformer 提供完整的 CUDA Graph 支持，这有望显著加速多模态 LLM 在 Qwen3-VL、Kimi K2.5 等模型上的服务部署效率。在稳定性方面，有两个缺陷需要关注：Qwen4-35B 配合 FP8+NVFP4 KV 时出现的 **CUDA 非法内存访问**（#74789），以及 #74537 引入的 **Lazy SimpleCPUOffload 块复制死循环**（#76426）。同时，ROCm 支持持续完善，新增了 Radeon AI PRO R9700 上 Mistral 5 Nano 的支持（#77314）以及融合 M-RoPE/RMSNorm 内核的优化（#77432）。

---

## 2. 版本发布与破坏性变更

| 项目 | 描述 | 链接 |
|------|-------------|------|
| **暂无新版本** | 过去 24 小时内无官方版本发布 | — |

**迁移说明：** 无需报告。未检测到 API 或配置层面的破坏性变更。

---

## 3. 新模型与硬件支持

### 新模型支持
| 模型 | 详情 | 链接 |
|-------|---------|------|
| **NVIDIA Nemotron 3.5 ASR Streaming** (0.6B) | 多语言流式语音识别，OpenMDW-1.1 许可证 | [#47455](https://github.com/vllm-project/vllm/issues/47455) |
| **Mistral 5 Nano** (95B A7B) | MoE 模型，现已通过 MXFP4 内核在 ROCm 平台支持 | [#77314](https://github.com/vllm-project/vllm/pull/77314) |
| **Qwen4** | 原生 tokenizer 实现进行中（将消除 `--trust-remote-code` 的需求） | [#72851](https://github.com/vllm-project/vllm/issues/72851) |

### 硬件与后端更新
| 组件 | 变更 | 链接 |
|-----------|--------|------|
| **ROCm RDNA Attention** | 为 `ROCM_RDNA_ATTN` 后端添加 KV 连接器支持 | [#77632](https://github.com/vllm-project/vllm/pull/77632) |
| **RTX PRO 5000 72GB** | 针对 Blackwell 架构（Gemma 4 26B）的 FP8 Triton MoE tile 调优 | [#74607](https://github.com/vllm-project/vllm/pull/74607) |
| **RTX PRO 6000 Blackwell** | DFlash-2 投机解码验证（SM120） | [#75894](https://github.com/vllm-project/vllm/issues/75894) |
| **hugetlbfs 后端** | KV 卸载的新型可选 CPU 内存后端 | [#75105](https://github.com/vllm-project/vllm/pull/75105) |

### 量化与架构
- **NVFP4 MoE 激活缩放因子**：修复缺失激活 scale 和拒绝缺失权重 scale 的问题 [#45320](https://github.com/vllm-project/vllm/pull/45320)
- **mm_device_do_normalize**：约 40 个架构现已默认启用 GPU 端图像归一化 [#72871](https://github.com/vllm-project/vllm/issues/72871)

---

## 4. 性能与优化

### 已合入 / 评审中
| 优化 | 影响 | 链接 |
|--------------|--------|------|
| **DiffKV prefill tiling SM80** | 200K 上下文分块配合 GQA-16 在 BLOCK_M=128、KV tile=64 时提速 3.0 倍 | [#61095](https://github.com/vllm-project/vllm/issues/61095) |
| **Triton/FLA GDN 原地 state cache** | 消除 prefill 步骤的复制出/复制回操作（FlashInfer 路径已合入） | [#74026](https://github.com/vllm-project/vllm/pull/74026) |
| **ROCm M-RoPE + RMSNorm 融合** | 在 HY4.1 Flash Attention 中将两次 RMSNorm 调用与旋转位置编码融合 | [#77432](https://github.com/vllm-project/vllm/pull/77432) |
| **FP8 Triton tile 调优（RTX PRO 5000）** | 更小的 M tile 配合四个 warp 在 768–2,048 token prefill 时降低延迟 | [#74607](https://github.com/vllm-project/vllm/pull/74607) |
| **MoE 数据并行异步动态 SD** | 启用投机解码在数据并行 MoE 上的异步调度 | [#77699](https://github.com/vllm-project/vllm/pull/77699) |

### RFC 阶段（高影响力潜力）
| RFC | 描述 | 链接 |
|-----|-------------|------|
| **ViT 完整 CUDA Graph** | 将视觉 Transformer 的完整前向传播捕获到 CUDA graph 中 | [#38175](https://github.com/vllm-project/vllm/issues/38175) |
| **引擎热重配置** | 热重载和计划性热重启，避免完全重启引擎（节省数分钟等待时间） | [#73184](https://github.com/vllm-project/vllm/issues/73184) |
| **FlashInfer PCIe IPC 自动启用** | 在仅 PCIe 的单节点主机上为小张量并行消息启用 CUDA-IPC all-reduce | [#71638](https://github.com/vllm-project/vllm/issues/71638) |
| **OffloadingConnector 零开销** | 空闲连接器应无任何可测量的吞吐影响 | [#77160](https://github.com/vllm-project/vllm/issues/77160) |

### 强化学习与高级特性
| 领域 | 更新 | 链接 |
|------|--------|------|
| **Weight Checker 架构** | RL 功能对齐的 P0/P1/P2 路线图（#74114）；Python/Rust 对齐修复 | [#77481](https://github.com/vllm-project/vllm/pull/77481) |
| **RL rollout 批次自适应准入** | KV 压力下的批次自动准入 | [#68546](https://github.com/vllm-project/vllm/issues/68546) |
| **共享 Gumbel 噪声** | DSpark 和 DFlash 可共享目标模型的采样序列 | [#77536](https://github.com/vllm-project/vllm/pull/77536) |

---

## 5. 稳定性与回归问题

### 活跃缺陷（按严重程度排序）

| 严重程度 | 问题 | 影响 | 修复 PR？ |
|----------|-------|--------|---------|
| **🔴 严重** | Qwen4-35B-A3B-FP8 + nvfp4 KV + MTP + SimpleCPUOffloadConnector 上的 CUDA 非法内存访问（Xid 13/43） | 所有 TP rank 崩溃；受影响的 4×RTX 5090 32GB | 暂无 |
| **🔴 严重** | 自 #74537 以来 Lazy SimpleCPUOffload 在引擎空闲时持续复制块 | 内存泄漏 / 无限复制 | 暂无 |
| **🟠 高** | API server 在 SIGTERM 后继续接收请求，在完全关闭前返回 500 | Kubernetes 环境下的生产可靠性 | 暂无 |
| **🟠 高** | DFlash-2 投机解码：1M 上下文时 KV 容量下降 14.2× → 约 2×（禁用滑动窗口驱逐后） | 长上下文场景失效 | 暂无 |
| **🟠 高** | #64687 后 Qwen3.6-35B-A3B MXFP4 在长 json_schema 输出中丢弃更多 items（Intel Arc Pro B70） | 结构化输出正确性 | 暂无 |
| **🟡 中** | Kimi K3 中 RecoverSSM 刷新与 KDA 验证之间的 PDL 竞态 | K3 模型正确性问题 | [#77681](https://github.com/vllm-project/vllm/pull/77681) |
| **🟡 中** | Qwen3-VL M-RoPE 位置在裁剪视频分块处理中处理错误 | 多模态正确性 | [#75854](https://github.com/vllm-project/vllm/pull/75854) |
| **🟡 中** | Mooncake 编码器缓存生产者在零 item 模态限制时宕机 | EC 连接器正确性 | [#77611](https://github.com/vllm-project/vllm/pull/77611) |

### 追踪问题
| 问题 | 主题 | 链接 |
|-------|-------|------|
| TP 无感知 KV 卸载 | 跨 TP 的 KV 共享 | [#61886](https://github.com/vllm-project/vllm/issues/61886) |
| OffloadingConnector 布局支持 | 物理布局兼容性 | [#63718](https://github.com/vllm-project/vllm/issues/63718) |
| HiSparse + KV 卸载 | 混合模型前缀缓存 | [#73859](https://github.com/vllm-project/vllm/issues/73859) |

---

## 6. 对应用开发者的实际意义

### 可操作建议

1. **多模态服务部署正在提速。** ViT CUDA Graph RFC（#38175）目标是生产级视觉编码性能。如果你在运行 Qwen3-VL、GLM-V 或 Kimi K2.5，请密切关注此提案——视觉 Transformer 3 倍提速将对视觉-语言工作负载的端到端延迟产生实质性改善。

2. **在当前构建版本上避免 Qwen4-35B-A3B 配合 FP8 + NVFP4 KV + MTP。** CUDA 非法内存访问（#74789）会影响所有张量并行的 rank。在生产部署前等待修复或使用其他量化配置。

3. **ROCm 部署路径日趋成熟。** Mistral 5 Nano 现已在 Radeon AI PRO R9700 上运行（#77314），RDNA attention 后端现已支持 KV 连接器（#77632）。如果你使用 AMD 硬件，ROCm 支持正在获得功能对齐。

4. **MoE 模型的结构化输出需要验证。** Qwen3.6-35B-A3B MXFP4 在长 JSON schema 输出中显示正确性问题（#70127）。如果你使用 MoE 架构，请彻底测试结构化生成流程。

5. **gRPC sidecar 模式正在稳定。** 面向 loopback 网关服务的 GrpcLlm（#71356）正在完善中。这使得前端 sidecar 无状态部署成为可能。

6. **KV 卸载持续扩展。** 随着统一存储准入（#76227）、hugetlbfs CPU 后端（#75105）和零开销空闲连接器目标（#77160）的推进，多层 KV 缓存在长上下文和 agentic 工作负载上正变得更加可靠。

7. **看门狗容错机制正在改进。** 新的看门狗重构（#76093）将实现独立于 dump_dir 设置的挂起检测，提升生产环境可靠性。

---

*简报数据来源：github.com/vllm-project/vllm · 2026-12-25*

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to:

1. Translate all the text content while preserving the Markdown structure exactly
2. Keep all URLs, code spans, numbers, dates, project names, issue/PR references as-is
3. Use natural technical Chinese appropriate for a Chinese developer newsletter
4. Output ONLY the translation with no preamble or explanation

Let me translate section by section:

Title: SGLang Digest — 2026-12-25 → SGLang 速报 — 2026-12-25

Section 1: Today's Highlights
- SGLang's development continues to accelerate across three fronts... → SGLang 的开发在三个方向上持续加速...
- Physical AI/Robotics roadmap → Physical AI / 机器人技术路线图
- Apple Silicon serving redesign → Apple Silicon 服务重构
- Multiple critical bug fixes landed → 多项关键 bug 修复已合并
- HiCache OOM regression → HiCache OOM 回退
- KV transfer corruption → KV 传输损坏

Section 2: Releases & Breaking Changes
- None → 无
- No new releases → 近 24 小时内无新版本发布

Section 3: New Model & Hardware Support
- Hardware support table → 硬件支持表格
- GLM-5.4-FP8 launch failure → GLM-5.4-FP8 启动失败
- DeepSeek-V4 / V4.1 → DeepSeek-V4 / V4.1
- GLM-5.3 MXFP4 → GLM-5.3 MXFP4
- RTX PRO 6000 Blackwell (SM120) → RTX PRO 6000 Blackwell (SM120)


- gfx1250 (MI45x) → gfx1250 (MI45x)
- NPU (Ascend) → NPU (Ascend)

Section 4: Performance & Optimization
- Landed / In Review → 已合并 / 审核中
- HiSparse JIT top-k v2 → HiSparse JIT top-k v2
- FlashInfer autotune replay → FlashInfer 自动调优回放
- FLA gated-norm statistics skip → FLA gated-norm 统计跳过
- GLM-5.3 MLA q

_b_proj fold → GLM-5.3 MLA q_b_proj 融合
- FP8 KV direct path (SM90) → FP8 KV 直通路径 (SM90)
- NextN draft weight indexing → NextN 草稿权重索引
- Online weight quantization → 在线权重量化
- VLM dynamic VRAM bound → VLM 动态 VRAM 边界
- GLM-5.x DSA DCP on ROCm Mooncake → GLM-5.x DSA DCP on ROCm Mooncake
- PD role switching → PD 角色切换
- Deferred decode KV allocation → 延迟解码 KV 分配
- KV Transfer optimization → KV 传输优化
- Physical AI / Robotics stack → Physical AI / 机器人技术栈

Section 5 covers stability and regression tracking with critical issues like HiCache OOM, GLM-5.4-FP8 launch failures, and GDN fused decode assertions, alongside high-priority items such as MoE tail-column silent drops and RMSNorm crashes. Medium-priority concerns include CI reliability and NCCL deadlocks in HiCache. Section 6 outlines immediate action items and near-term opportunities for developers to address.

The remaining sections focus on Slack integration issues and implementation guidance for developers to prioritize fixes and plan ahead. Technical terminology should remain in English where appropriate—terms like Physical AI, Robotics, HiCache, Apple Silicon, and MLX are well-established in Chinese technical documentation. Code and config options like `--ignore_eos` and `--dtype float32` stay as-is, as do technical phrases that are commonly used untranslated such as "silent drop," "forward_cuda," and "dequantize." When translating titles and headings, I'll aim for natural phrasing that maintains clarity in Chinese rather than literal translation.
</think>


# SGLang 速报 — 2026-12-25

## 1. 今日要点

SGLang 的开发在三个方向上持续加速：(1) 一个重大的 **Physical AI / 机器人技术路线图** 正在成形，将 LLM 推理与 SGLang Diffusion 统一起来，用于 flow-matching 视觉-语言-动作模型；(2) **Apple Silicon 服务重构**（通过 Torch 拥有的 SRT 路径集成 MLX）已有 24 条评论，表明上游侧有认真的推进意向；(3) 多项关键 bug 修复已合并——包括 `ignore_eos` 场景下的 HiCache OOM 回退，以及 `ZmqEventPublisher` 中的 KV 传输损坏路径。过去 24 小时内未发布新版本。

---

## 2. 版本发布与破坏性变更

**无。** 近 24 小时内无新版本发布。最近的稳定版仍为 v1.0.1（在此时间窗口之前发布）。

---

## 3. 新模型与硬件支持

| 模型 / 硬件 | 详情 | PR / Issue |
|---|---|---|
| **GLM-5.4-FP8** | 8×H20 96 GB（4 台服务器集群）启动失败——调查中 ([#61355](https://github.com/sgl-project/sglang/issues/61355)) | Bug 报告 |
| **DeepSeek-V4 / V4.1** | CP decode attention TP 路径已稳定；CUDA graph capture 大小已在 TP8/CP8 + DSpark 场景下记录 ([#52800](https://github.com/sgl-project/sglang/pull/52800)) | PR |
| **GLM-5.3 MXFP4** | AMD MI355X bring-up 进行中；gfx942 MoE expert 路由加速（1.14–2.83×），通过 `SGLANG_ROCM_SMALLM_MOE_GFX942=1` 启用 ([#60639](https://github.com/sgl-project/sglang/pull/60639)) | PR |
| **RTX PRO 6000 Blackwell (SM120)** | 性能跟踪 issue 已开；kernel 配置和内存默认值评估中 ([#60660](https://github.com/sgl-project/sglang/issues/60660)) | 跟踪 issue |
| **gfx1250 (MI45x)** | AITER pin 就绪状态跟踪；独立的 ROCm Docker stage 已验证 ([#47562](https://github.com/sgl-project/sglang/issues/47562)) | Issue |
| **NPU (Ascend)** | Q4 2026 多模态工作流跟踪；模型支持和服务功能进行中 ([#43519](https://github.com/sgl-project/sglang/issues/43519)) | 路线图 |

---

## 4. 性能与优化

### 已合并 / 审核中

| 优化项 | 范围 | 影响 | PR |
|---|---|---|---|
| **HiSparse JIT top-k v2** | 解码期间保留逻辑 token indices，绕过 fused top-k physical-slot 路径 | 降低 swap-in 场景下的解码步延迟 | [#56328](https://github.com/sgl-project/sglang/pull/56328) |
| **FlashInfer autotune replay** | 新增 `--flashinfer-autotune-mode tune/replay/off` flag；预热缓存就绪时跳过启动 dummy tuning | 冷启动时节省数秒至约 1 分钟 | [#57032](https://github.com/sgl-project/sglang/pull/57032) |
| **FLA gated-norm 统计跳过** | Triton `fla/layernorm_gated.py` 在 SRT 无 backward pass 时跳过未使用的 FP32 mean/rstd 写入 | 降低 kernel 开销 | [#60278](https://github.com/sgl-project/sglang/pull/60278) |
| **GLM-5.3 MLA q_b_proj fold** | SM107 MLA decode：W_UK 融合进 q_b_proj | NVIDIA Hopper 吞吐提升 | [#57330](https://github.com/sgl-project/sglang/pull/57330) |
| **FP8 KV 直通路径 (SM90)** | 在 Ampere/Ada 上对 QSA cached prefill 和 decode 可选启用 FP8 KV | 长上下文负载下减轻内存带宽压力 | [#60897](https://github.com/sgl-project/sglang/pull/60897) |
| **NextN 草稿权重索引** | 仅加载索引分片中的权重，避免对 DeepSeek/GLM 草稿模型进行全分片扫描 | 降低模型加载时间和预热期间峰值内存 | [#55685](https://github.com/sgl-project/sglang/pull/55685) |
| **在线权重量化** | 在逻辑参数完成后即开始量化，而非先物化完整 BF16 | 加载期间峰值 RAM/VRAM 降低 2×+ | [#55912](https://github.com/sgl-project/sglang/pull/55912) |
| **VLM 动态 VRAM 边界** | 高并发 VLM serving：GPU 0 内存在 97.9 GiB 卡上从增长 +9.29 GiB 降至剩余约 23.7 MiB | 对 96 并发 8 轮 1080p 会话至关重要 | [#61148](https://github.com/sgl-project/sglang/pull/61148) |
| **GLM-5.x DSA DCP on ROCm Mooncake** | PP4 prefill → TP4 + DCP4 decode，通过 Mooncake 在 AMD MI355X 上实现 | AMD 上首个 PD disaggregation 路径 | [#58640](https://github.com/sgl-project/sglang/pull/58640) |

### 进行中（路线图 / RFC）

- **PD 角色切换与 GPU 上权重重分片**：在两个 MoE 形状之间动态切换 prefill/decode 角色 ([#57874](https://github.com/sgl-project/sglang/pull/57874))
- **延迟解码 KV 分配**：DP 延迟放置和路由器级交接，降低 prefill 队列等待时间 ([#58699](https://github.com/sgl-project/sglang/issues/58699))
- **PD disaggregation 中的 KV 传输优化**：长缓存前缀负载受益于 KV 准备延迟的减少 ([#60553](https://github.com/sgl-project/sglang/issues/60553)
- **Physical AI / 机器人技术栈**：通过 SGLang Diffusion（`multimodal_gen`）和 `miles_diffusion` 统一服务自回归机器人策略和 VLM 规划器 ([#53203](https://github.com/sgl-project/sglang/issues/53203))

---

## 5. 稳定性与回退

按崩溃范围和 workaround 可用性排序：

### 🔴 严重（崩溃 / 数据损坏）

| Bug | 描述 | Workaround | Issue |
|---|---|---|---|
| **HiCache 在 `ignore_eos` 下 OOM** | 运行中的请求在已完成请求的 KV 仍在备份到 host 时被中止并触发 OOM | 未发现 | [#60581](https://github.com/sgl-project/sglang/issues/60581) |
| **GLM-5.4-FP8 启动失败** | 4 台服务器 × 8×H20 无法启动服务；调查中 | 无 | [#61355](https://github.com/sgl-project/sglang/issues/61355) |
| **GDN fused decode 断言失败** | 在 Qwen3.5 hybrid embedding server v1.0.0+ 首次使用时触发 `AssertionError: conv_state_indices.shape == (batch,)` | 无 | [#61178](https://github.com/sgl-project/sglang/issues/61178) |
| **`fused_k_indexer_norm_rope_store` OOB 写** | 超范围的 `out_cache_loc` 向 KV cache 后多写了一个完整 page；kernel-contract bug | 无 | [#61255](https://github.com/sgl-project/sglang/issues/61255) |
| **`hash_topk` 静默错误路由** | 超范围的 `input_id` 读取超过 `tid2eid` 表大小；静默的 expert 路由错误 | 无 | [#61250](https://github.com/sgl-project/sglang/issues/61250) |
| **`ZmqEventPublisher` 端口损坏** | `offset_endpoint_port` 损坏临时端口 0 并误判包含 "inproc" 的 TCP host | 无 | [#61299](https://github.com/sgl-project/sglang/issues/61299) |

### 🟠 高（正确性 / 性能退化）

| Bug | 描述 | Workaround | Issue |
|---|---|---|---|
| **MoE 尾列静默丢失** | `zero_experts_compute_triton` 在 `hidden_dim % 256 != 0` 时静默丢失列 | 无 | [#56394](https://github.com/sgl-project/sglang/issues/56394) |
| **`RMSNorm.forward_cuda` 在 FP32 下崩溃** | 默认路径缺少 dtype guard，使用 `--dtype float32` 时崩溃 | 避免使用 `--dtype float32` | [#61294](https://github.com/sgl-project/sglang/issues/61294) |
| **FP4 MX KV cache 慢 200×** | `fp4_mx_block16` KV cache 解码比 BF16 慢约 200×，因为每次读取都要对整个 pool 反量化 | 回退到 BF16 | [#55477](https://github.com/sgl-project/sglang/issues/55477) |
| **LFM2 工具调用解析器丢失连字符** | 含连字符的工具名（如 `get-weather`）产生空回复 | 工具名不使用连字符 | [#60422](https://github.com/sgl-project/sglang/issues/60422) |
| **MiniCPM-V Resampler OOM** | 2D pos-embed 缓存增长到 `max_h × max_w × embed_dim`；宽-后-高图像序列需要约 29 GiB 并 OOM | 按尺寸顺序处理图像 | [#58823](https://github.com/sgl-project/sglang/issues/58823) |
| **DeepSeek-V4.1 Flash CP8 shape 不匹配** | CP8 prefill 期间 Vision MoE router `input_ids` shape 与 `moe_fused_gate` 不匹配 | 对受影响模型禁用 CP8 | [#52215](https://github.com/sgl-project/sglang/issues/52215) |

### 🟡 中等（Flakes / UX）

| Bug | 描述 | Issue |
|---|---|---|
| **CI：1 broken, 19 flaky** | Main 分支 scheduled CI 正在经历回退；近期修复了 955 个测试 | [#17050](https://github.com/sgl-project/sglang/issues/17050) |
| **HiCache 中 NCCL 死锁** | TP>1 时条件 `all_reduce` 在 `writing_check` 中导致死锁；已修复关闭 | [#26921](https://github.com/sgl-project/sglang/issues/26921) |
| **Slack 邀请链接失效** | 公开 Slack 邀请链接（`slack.sglang.ai`）不可访问；内部 Hyperbolic 限制 | [#3929](https://github.com/sgl-project/sglang/issues/3929), [#60941](https://github.com/sgl-project/sglang/issues/60941) |

---

## 6. 这对应用开发者意味着什么

### 立即行动项

1. **不要使用 `--dtype float32`** 运行当前 `main` 分支——dtype guard bug 会导致服务器崩溃 ([#61294](https://github.com/sgl-project/sglang/issues/61294))。

2. **在使用 `--tool-call-parser lfm2` 时避免工具名含连字符**——解析器会静默丢弃它们，导致 agent 收到空响应 ([#60422](https://github.com/sgl-project/sglang/issues/60422))。

3. **处理 MiniCPM-V/o 的 VLM 图像时按尺寸顺序**——防止 Resampler position-embedding 缓存无限增长 ([#58823](https://github.com/sgl-project/sglang/issues/58823))。

4. **如果使用 HiCache 且启用了 `ignore_eos`**，密切监控内存；请求中止和 host KV 备份之间的竞争条件即使在有冗余空间时也可能触发 OOM ([#60581](https://github.com/sgl-project/sglang/issues/60581))。

### 近期机遇

5. **FlashInfer 用户**：PR [#57032](https://github.com/sgl-project/sglang/pull/57032) 中的新 `--flashinfer-autotune-mode replay` flag 将消除启动时 1 分钟的 tuning pass——合并后计划采用。

6. **Apple Silicon 路线图**：RFC [#32321](https://github.com/sgl-project/sglang/issues/32321) 描述了通过 Torch/MLX 互操作性在 M 系列芯片上运行 SGLang serving 的路径。如需 Apple Silicon 支持，请参与 RFC 讨论。

7. **AMD 上的 PD disaggregation**：GLM-5.x DSA DCP on MI355X via Mooncake ([#58640](https://github.com/sgl-project/sglang/pull/58640)) 接近 merge 就绪状态；运行 AMD GPU 且使用 disaggregated serving 的团队应跟踪此 PR。

8. **Physical AI 栈**：路线图 [#53203](https://github.com/sgl-project/sglang/issues/53203) 旨在在单一栈中服务 vision-language-action 策略和 VLM 规划器。机器人领域的早期采用者应关注进展。

9. **Blackwell (SM120)**：RTX PRO 6000 Blackwell 性能跟踪 issue ([#60660](https://github.com/sgl-project/sglang/issues/60660)) 将产出推荐 kernel flags；不要假设 Ampere/Ada 默认值可以移植。

---

*速报基于 2026-12-25 的 GitHub 活动生成。所有链接指向 `github.com/sgl-project/sglang`.*

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

<think>The user wants me to translate the English technical digest into Simplified Chinese. I need to:

1. Translate the content to natural Simplified Chinese
2. Keep all Markdown structure intact
3. Keep URLs, numbers, version tags, PR numbers, etc. in their original form
4. Use natural technical Chinese register
5. Output ONLY the translation, no preamble or explanation

Let me translate section by section:

**Title**: llama.cpp 资讯摘要 — 2026-12-25

**Section 1: Today's Highlights**
The project shipped 10 commits in 24 hours, focusing on backend optimization across SYCL, OpenCL, and CPU. Most impactful is Haiku OS build support, OpenCL GMEM kernels for Flash Attention/MatMul/Conv3D, and open PRs for WebGPU/SYCL/CUDA Flash Attention improvements.

**Section 2: Releases & Breaking Changes**
- b13708: SYCL DPAS flash attention F16-KV + re-tiled Q8_0 decode on Xe2
- b13707: server reads videos via vllm-d3 in /v1/systemone
- b13702: Haiku build support
- b13700: server embeddings pool span API

No breaking API changes. /v1/systemone now supports video input via vllm-d3.

**Section 3: New Model & Hardware Support**
- ERNIE 5.5 model support
- TQ1_G ternary quantization (type id 144) — CPU, Metal, CUDA
- IQ4_NL for LIGHTNING_INDEXER (Metal)
- Haiku OS
- OpenCL: F32 POOL_2D
- OpenCL: Q8_0 get rows

**Section 4: Performance & Optimization**
Landed and in-progress optimizations.

**Section 5: Stability & Regressions**


I'll analyze the critical issues across different platforms. Five key problems emerge: Qwen3 30B A3B Q4_K_M crashes on Windows Vulkan, context checkpoint invalidation on CUDA hybrid models, significant performance regression on Intel iGPU, zero-quantization mapping bug affecting all platforms, and SYCL FA MKL fallback issues on Arc Pro B70. Additionally, iGPU CPU-resident layers consume device memory through Vulkan host buffers.

**Section 6: What This Means for Application Developers**
Developers should prioritize understanding these platform-specific challenges, focusing on crash prevention, performance optimization, and memory management across different hardware configurations.

Emerging capabilities include native Haiku OS support, video input processing in system interfaces, ERNIE 5.5 model validation, WebGPU Flash Attention stabilization, Vulkan performance workarounds, batch image handling improvements, and API robustness enhancements for error handling.

I'll carefully verify the Markdown table translation, maintaining precise technical terminology and structural integrity.

| 分类 | 项目 | PR/Issue |
|----------|------|----------|
| **新增模型** | ERNIE 5.5 架构支持（取代 #31925） | [#33875](https://github.com/ggml-org/llama.cpp/pull/33875) |
| **新增量化** | TQ1_G 三进制量化（type id 144）— CPU、Metal、CUDA | [#35832](https://github.com/ggml-org/llama.cpp/pull/35832) |
| **新增量化** | IQ4_NL（Metal，LIGH TNING_INDEXER） | [#35826](https://github.com/ggml-org/llama.cpp/pull/35826) |
| **新增系统** | Haiku 操作系统构建支持 | [#33168](https://github.com/ggml-org/llama.cpp/pull/33168) |
| **后端** | OpenCL F32 POOL_2D 支持 | [#35763](https://github.com/ggml-org/llama.cpp/pull/35763) |
| **后端** | OpenCL Q8_0 get rows | [#32204](https://github.com/ggml-org/llama.cpp/pull/32204) |

技术细节涉及多种量化方法和系统架构支持，展示了模型和推理框架的广泛兼容性。

性能优化方面，关注特定硬件平台的指令集优化，如 Intel Xe2 架构的 NEON SIMD 指令和 RISC-V 向量扩展，以提升计算效率。

内存管理中，通过连续步长和语言特定的文本分割策略，优化多模态模型处理和语言识别性能。

开放拉取请求项目涵盖多个硬件平台的优化方案，包括 CUDA、SYCL、WebGPU 等加速库的深度优化，涉及稀疏注意力、内存管理和数值稳定性等关键技术挑战。

稳定性方面，关注跨平台性能回归和内存问题，特别是在 Vulkan、CUDA 和 SYCL 后端的关键问题，如上下文失效、性能下降、量化错误和内存管理异常。

多模态和 API 相关修复重点解决了图像批处理、工具调用标记和 HTTP 错误处理，提升了系统的鲁棒性和错误容错能力。
</think>


# llama.cpp 资讯摘要 — 2026-12-25

## 1. 今日要闻

llama.cpp 过去 24 小时提交了 10 个 commit，集中在 SYCL、OpenCL 和 CPU 后端的优化。最值得关注的是新增 Haiku 操作系统构建支持，以及 OpenCL 获得了 Flash Attention、MatMul 和 Conv3D 的专用 GMEM 内核。当前还有多个针对 WebGPU、SYCL 和 CUDA Flash Attention 的 PR 在审。

---

## 2. 重要发布与兼容性变更

| Commit | 描述 | PR |
|--------|-------------|-----|
| **b13708** | SYCL DPAS Flash Attention：Xe2 上 F16-KV 及重新分块 Q8_0 解码路径 | [#32486](https://github.com/ggml-org/llama.cpp/pull/32486) |
| **b13707** | server：通过 vllm-d3 在 /v1/systemone 中读取视频 | [#35240](https://github.com/ggml-org/llama.cpp/pull/35240) |
| **b13702** | 构建：新增 Haiku 操作系统支持 | [#33168](https://github.com/ggml-org/llama.cpp/pull/33168) |
| **b13699** | server：新增 embeddings pool span API | [#34451](https://github.com/ggml-org/llama.cpp/pull/34451) |

**说明：**

- 今日无破坏性 API 变更。
- `/v1/systemone` 端点现通过 vllm-d3 支持视频输入。

---

## 3. 新增模型与硬件支持

| 分类 | 项目 | PR/Issue |
|----------|------|----------|
| **新增模型** | ERNIE 5.5 架构支持（取代 #31925） | [#33875](https://github.com/ggml-org/llama.cpp/pull/33875) |
| **新增量化** | TQ1_G 三进制量化（type id 144）— CPU、Metal、CUDA | [#35832](https://github.com/ggml-org/llama.cpp/pull/35832) |
| **新增量化** | IQ4_NL（LIGHTNING_INDEXER，Metal） | [#35826](https://github.com/ggml-org/llama.cpp/pull/35826) |
| **新增系统** | Haiku 操作系统构建支持 | [#33168](https://github.com/ggml-org/llama.cpp/pull/33168) |
| **后端** | OpenCL：F32 POOL_2D 支持 | [#35763](https://github.com/ggml-org/llama.cpp/pull/35763) |
| **后端** | OpenCL：Q8_0 get rows | [#32204](https://github.com/ggml-org/llama.cpp/pull/32204) |

---

## 4. 性能与优化

### 已合并（Commits）

| Commit | 优化内容 | 影响 |
|--------|--------------|--------|
| **b13708** | SYCL DPAS FA：Xe2 上 F16-KV + 重新分块的 Q8_0 解码 | Intel Arc Pro B 系列吞吐量提升 |
| **b13704** | CPU/NEON：q4_K_q8_K 路径使用 FMA（i8mm） | GCC/Clang 结果一致性，与 SVE 性能对齐 |
| **b13703** | CPU/RVV：q8_0/q8_1 量化使用显式 RMM 舍入 | 不受调用方 FPCR 状态影响，与标量参考实现对齐 |
| **b13700** | mtmd：pixtral im2col 连续步长 | 降低视觉模型内存开销 |
| **b13701** | mtmd：CJK、梵文、阿拉伯语长句切分 | 多语言文本分词更准确 |

### 待合并 PR（进行中）

| PR | 描述 | 后端 |
|----|-------------|---------|
| [#34075](https://github.com/ggml-org/llama.cpp/pull/34075) | 稀疏 Flash Attention 解码（q4_0 K/V 缓存） | CUDA |
| [#34832](https://github.com/ggml-org/llama.cpp/pull/34832) | DPAS 解码 FA 中 K/V staging 与计算重叠 | SYCL |
| [#33487](https://github.com/ggml-org/llama.cpp/pull/33487) | GGML_OP_FLASH_ATTN_EXT 的 `kv_rows` 支持 | SYCL |
| [#35064](https://github.com/ggml-org/llama.cpp/pull/35064) | Flash Attention F16 溢出修复（L4 实测） | WebGPU |
| [#32302](https://github.com/ggml-org/llama.cpp/pull/32302) | OpenCL Flash Attention GMEM 内核 | OpenCL |
| [#32286](https://github.com/ggml-org/llama.cpp/pull/32286) | OpenCL MUL_MAT GMEM 内核 | OpenCL |
| [#33435](https://github.com/ggml-org/llama.cpp/pull/33435) | RVV Mamba-2 SSM：跨行复用 B/C | CPU（RISC-V） |

---

## 5. 稳定性与性能回退

### 活跃 Issues（按互动量排序）

| # | 严重度 | 问题 | 平台 | 状态 |
|---|----------|-------|----------|--------|
| [#13164](https://github.com/ggml-org/llama.cpp/issues/13164) | **高** | Qwen3 30B A3B Q4_K_M 推理后崩溃（37 条评论） | Windows Vulkan | 已关闭 |
| [#24055](https://github.com/ggml-org/llama.cpp/issues/24055) | **高** | hybrid/recurrent 模型上下文检查点失效（25 条评论） | Linux CUDA | 开放 |
| [#35715](https://github.com/ggml-org/llama.cpp/issues/35715) | **中** | Qwen4-35B-A3B 解码自 b13151 以来慢 2.5 倍，设置 `GGML_VK_DISABLE_FUSION=1` 可缓解 | Intel iGPU Vulkan | 开放 |
| [#35179](https://github.com/ggml-org/llama.cpp/issues/35179) | **中** | IQ2/IQ3 量化将零映射为 +1，导致 MXFP4 模型直流偏置 | 全平台 | 开放 |
| [#34272](https://github.com/ggml-org/llama.cpp/issues/34272) | **中** | SYCL FA MKL 后备在 14k 提示词时 abort（`GGML_SYCL_FA_ONEDNN_MAX_KV > 0`） | Arc Pro B70（Xe2） | 开放 |
| [#31538](https://github.com/ggml-org/llama.cpp/issues/31538) | **中** | iGPU CPU驻留层使用 Vulkan host buffer，占用设备内存 | Windows | 开放 |
| [#35537](https://github.com/ggml-org/llama.cpp/issues/35537) | **低** | SYCL：多个 op 在非连续输入时 abort | SYCL | 开放 |

### 已沉寂/关闭项目

- [#31472](https://github.com/ggml-org/llama.cpp/issues/31472)：dflash/dspark 导致 Qwen35 MoE 在 temp=0 时输出身份失效 — 已沉寂
- [#31704](https://github.com/ggml-org/llama.cpp/issues/31704)：已取消的长 embedding 未释放 — 已沉寂
- [#32853](https://github.com/ggml-org/llama.cpp/issues/32853)：Qwen3-Coder 工具调用标记误触发 — 已沉寂

---

## 6. 对应用开发者的意义

1. **Haiku 支持**：Haiku OS 开发者现在可以在原生环境中构建和运行 llama.cpp，适用于边缘/嵌入式轻量推理场景。

2. **System One 视频输入**：`/v1/systemone` 端点现已支持通过 vllm-d3 处理视频输入。构建多模态 agent 时可测试视频用例。

3. **ERNIE 5.5 支持**：百度的 ERNIE 5.5 模型正在上游合入。面向中文大语言模型的应用应验证兼容性。

4. **WebGPU Flash Attention 修复**：通过 WebGPU 在 NVIDIA L4 上运行时，Flash Attention 中的 NaN logits 问题已在 PR [#35064](https://github.com/ggml-org/llama.cpp/pull/35064) 中修复。合并后预期稳定性提升。

5. **Vulkan 性能警告**：Intel iGPU 用户运行 Qwen4-35B-A3B 时，建议设置 `GGML_VK_DISABLE_FUSION=1` 作为临时方案，直至 b13151 以来的 2.5 倍性能回退问题修复。

6. **批量图像处理**：PR [#35838](https://github.com/ggml-org/llama.cpp/pull/35838) 确保不同尺寸图像不会在 mtmd 中被混入同一批次。确认你的多模态 pipeline 没有意外混合宽高比。

7. **API 健壮性**：PR [#35839](https://github.com/ggml-org/llama.cpp/pull/35839) 修复了当 `reasoning_content`、`name` 或 tool call ID 为 null 时 HTTP 500 错误。如果你将此作为特殊情况处理，可更新客户端代码。

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

<think>The user wants me to translate the English technical report about Ollama GitHub data into Simplified Chinese. I need to:

1. Translate the content while maintaining the Markdown structure exactly
2. Keep URLs, link targets, code spans, code blocks, numbers, dates, project names, version tags, file paths, API/config identifiers, issue/PR references as-is
3. Use natural technical Chinese - not a literal word-for-word translation
4. Output ONLY the translation - no preamble, no explanation, no markdown fences

Let me translate section by section:

Title: "Ollama Digest — 2026-12-25" → "Ollama 技术周报 — 2026-12-25" (keeping the date and Ollama as-is)

"Today's Highlights" → "本周要点"

"Release Notes" section needs careful translation - maintaining the technical accuracy while making it natural in Chinese.

Let me go through the entire document carefully:

---

**Ollama Digest — 2026-12-25**

→ **Ollama 技术周报 — 2026-12-25**

**Today's Highlights**

→ **本周要点**

Ollama v0.40.26 shipped with improved tool-calling reliability for Muse Glimmer models and faster streaming via the OpenAI-compatible API, while the project continues advancing memory management: a PR is in flight to default models to the largest GPU-memory-fitting context, and a fix for VRAM undercounting in `ollama ps` (#20886) addresses a long-standing discrepancy with `rocm-smi` and other monitoring tools.

→ Ollama v0.40.26 发布，主要改进了 Muse Glimmer 模型工具调用的稳定性，同时通过 OpenAI 兼容 API 实现了更快的流式输出。项目在内存管理方面也在持续推进：一项 PR 正在推进模型默认使用最大可用 GPU 显存对应的上下文大小的改进，而 `ollama ps` 中 VRAM 少算的问题修复（#20886）也解决了一个长期与 `rocm-smi` 等监控工具数值不一致的问题。
 
---

**Releases & Breaking Changes**

→ **版本发布与行为变更**

I'm translating the version information into Chinese while maintaining the technical details. The version 0.40.26 includes tool-calling improvements for Muse Glimmer 1.0/1.5, maintains prompt cache during client edits in Claude Code on MLX runner, and enhances streaming performance through the OpenAI-compatible endpoint.

For configuration changes, the system is implementing automatic context sizing that fits GPU memory instead of fixed bucket values (4k/32k/256k), with a new UI slider for "Auto" context adjustment and memory accounting for Windows environments.

**New Model & Hardware Support**

The Dory2.0 architecture now supports NVIDIA-Nemotron-Labs-Dory2.0-4B, a looping hybrid Gated-Delta-Product LM with 1–4 elastic latent loops and 256K context capability.

**Performance & Optimization**

Tokenizer efficiency has improved by moving from `mlxrunner/tokenizer` to `tokenizer/`, with BPE encoding optimization reducing per-warm-chat bytes by 95% and per-warm-code-prompt bytes by 98.8%.

Cold chat latency p99 improved from 60 µs to 46 µs. CI test parallelization and caching significantly reduced execution times across platforms—macOS builds dropped from 15m 21s to 3m 52s, macOS race conditions improved from 13m 32s to 5m 31s, and Windows builds went from 7m 11s to 3m 20s. The Glimmer parser now avoids rescanning whitespace after quoted end tags like `<|eom|>`, keeping long-call tests responsive. Grammar constraints for Gemma 4 tool calls enforce bare keys and quoted strings to prevent parser failures. Concurrent decode throughput shows a ~43% performance drop when using non-contiguous KV slots.

Several stability issues are being addressed. The `ollama ps` command was double-counting VRAM across main, draft, and sliding-window weights—a fix (#20886) now properly counts per-device and includes projector weights. Chat endpoints with images and `[img-` substrings were returning HTTP 400 errors, which appears resolved in v0.40.26. The llama.cpp runner was exhausting system memory on CPU backends through prompt cache overflow, now fixed. Windows autostart paths need quoting to prevent file-opening dialogs when user paths contain spaces, a CWE-428 issue still open.

The MLX runner was discarding the entire prefix cache whenever rewinding beyond the draft's sliding window, affecting DFlash2 models by roughly 2048 tokens. Glimmer streams were terminating silently mid-generation without proper `finish_reason` or `[DONE]` signals when the parser encountered errors, now resolved. The `ollama run` command was unnecessarily pulling models even when a `Modelfile` already pointed to a local GGUF file, still being addressed. The `/v1/systemone` endpoint is rejecting empty states for non-vllm-d3 encodings like clef, awaiting a fix.

For teams integrating tool-calling, the v0.40.26 release combined with parser fixes should stabilize Muse Glimmer and Gemma 4 workflows. The upcoming context memory auto-sizing will let the UI automatically determine optimal context allocation, so applications currently managing fixed context sizes need review. Memory monitoring gets more reliable with the VRAM fix, making capacity planning more trustworthy on multi-GPU and mixed-backend setups. MLX workloads see gains from tokenizer allocation improvements and DFlash2 prefix-cache fixes, while faster CI indicates better test coverage. Windows deployments should apply the autostart path workaround immediately given the CWE-428 vulnerability. The new MCP and Agent stdio protocol support positions `ollama run -x` as a viable agent runtime for integration pipelines.
</think>


# Ollama 技术周报 — 2026-12-25

## 本周要点

Ollama v0.40.26 发布，主要改进了 Muse Glimmer 模型工具调用的稳定性，同时通过 OpenAI 兼容 API 实现了更快的流式输出。项目在内存管理方面也在持续推进：一项 PR 正在推进模型默认使用最大可用 GPU 显存对应的上下文大小的改进，而 `ollama ps` 中 VRAM 少算的问题修复（#20886）也解决了一个长期与 `rocm-smi` 等监控工具数值不一致的问题。

---

## 版本发布与行为变更

| 版本 | 变更概述 | 链接 |
|---------|---------|------|
| **v0.40.26** | 改进 Muse Glimmer 1.0/1.5 工具调用的可靠性；Claude Code 在 MLX runner 中编辑 prompt 时保留 prompt cache；通过 OpenAI 兼容端点加速长回复的流式输出 | [Release](https://github.com/ollama/ollama/releases/tag/v0.40.26) |

**配置 / 行为变更（进行中的 PR）：**

- **#20883** — 模型默认加载时自动适配 GPU 显存可容纳的最大上下文大小（取代原有的 4k/32k/256k 固定档位）；UI 新增 "Auto" 上下文滑块；Windows 版本会考虑其他程序占用的显存。
- **#20887** — `ollama serve` 将从 `server.json` 的 `env` 字段读取环境变量，减少各启动器之间的重复配置。

---

## 新模型与硬件支持

| 项目 | 详情 | 链接 |
|------|--------|------|
| **Dory2.0 (dory2 架构)** | 请求支持 NVIDIA-Nemotron-Labs-Dory2.0-4B（循环混合 Gated-Delta-Product LM，1-4 个弹性隐式循环，256K 上下文）。Ollama 0.40.x 目前无法加载该模型。 | [#20873](https://github.com/ollama/ollama/issues/20873) |

---

## 性能与优化

| 类别 | 改进内容 | 数据 | 链接 |
|----------|--------|---------|------|
| **分词器** | 从 `mlxrunner/tokenizer` 迁移至 `tokenizer/`；优化 BPE 编码 | 暖启动聊天减少 95% 的字节处理量，暖启动代码提示减少 98.8%；冷启动聊天 p99：60 µs → 46 µs | [#20737](https://github.com/ollama/ollama/pull/20737) |
| **CI / 测试** | Go 测试套件并行化与缓存优化 | macOS：15 分 21 秒 → 3 分 52 秒；macOS 竞态：13 分 32 秒 → 5 分 31 秒；Windows：7 分 11 秒 → 3 分 20 秒 | [#20730](https://github.com/ollama/ollama/pull/20730) |
| **Glimmer 解析器** | 避免在引号闭合标签（tool 参数内的 `<|eom|>`）后重复扫描空白字符 | 长调用测试（512 KiB 尾部空白）从超过 15 秒降至正常 | [#20889](https://github.com/ollama/ollama/pull/20889) |
| **Glimmer 工具调用** | Gemma 4 通过 grammar 约束强制使用裸键名或字符串字面量，匹配其聊天模板，消除解析器丢包 | — | [#20239](https://github.com/ollama/ollama/pull/20239) |
| **并发解码吞吐** | PR #20398 报告 `OLLAMA_NUM_PARALLEL > 1` 时非连续 KV 槽导致约 43% 的吞吐下降；建议将 `--kv-unified` 设为默认值 | — | [#20398](https://github.com/ollama/ollama/issues/20398) |

---

## 稳定性与回归问题

| 严重度 | 问题描述 | 状态 | 链接 |
|----------|-------|--------|------|
| 🔴 **高** | `ollama ps` 报告的 VRAM 数值不正确（main + draft + sliding-window 权重被重复计算）；修复 PR #20886 按设备分别计数并纳入 projector 权重 | **进行中**（修复 PR 已存在） | [#17251](https://github.com/ollama/ollama/issues/17251) / [#20886](https://github.com/ollama/ollama/pull/20886) |
| 🔴 **高** | `/api/chat` 请求中图片与消息文本同时存在且文本包含 `[img-` 子串时返回 HTTP 400 "Failed to tokenize prompt" | **已关闭**（v0.40.26？） | [#19911](https://github.com/ollama/ollama/issues/19911) |
| 🔴 **高** | llama.cpp runner：prompt cache 在 CPU 后端上超出可用系统内存 | **已关闭** | [#20818](https://github.com/ollama/ollama/issues/20818) |
| 🟡 **中** | Windows 开机自启路径未加引号（CWE-428）；若用户路径含空格则会在登录时触发"如何打开此文件"对话框 | **进行中** | [#20671](https://github.com/ollama/ollama/issues/20671) |
| 🟡 **中** | MLX runner：DFlash2 模型在任何回溯超出 draft sliding window（约 2048 token）的操作时丢弃全部前缀缓存 | **已关闭** | [#20517](https://github.com/ollama/ollama/issues/20517) |
| 🟡 **中** | Glimmer 在生成中途解析器异常时静默终止流式输出，缺少 `finish_reason` 或 `[DONE]` | **已关闭** | [#19792](https://github.com/ollama/ollama/issues/19792) |
| 🟡 **中** | `ollama run` 在 `Modelfile` 已指向本地 GGUF 的情况下仍尝试拉取模型 | **进行中** | [#14593](https://github.com/ollama/ollama/issues/14593) |
| 🟢 **低** | `/v1/systemone` 对非 vllm-d3 编码（如 clef 等）的空状态请求返回拒绝 | **进行中** | [#20867](https://github.com/ollama/ollama/issues/20867) |

---

## 对应用开发者的影响

1. **工具调用可靠性正在提升** — v0.40.26 以及 PR #20239、#20889 瞄准了 Glimmer 解析器丢包问题。使用 Muse Glimmer 或 Gemma 4 配合工具调用的团队应关注其 agent 循环是否趋于稳定。

2. **上下文内存自动适配即将上线** — #20883 合并后，"Auto" 滑块将自动选择最优上下文大小。如果当前代码中硬编码了上下文尺寸，请重新评估。

3. **内存可观测性升级** — VRAM 少算问题修复（#20886）使 `ollama ps` 可作为多卡或混合后端（ROCm + CUDA）节点的可靠容量规划依据。

4. **MLX（Apple Silicon）工作负载** — 分词器内存分配优化与 DFlash2 前缀缓存修复（#20517）直接惠及 macOS 推理场景。CI 提速 3 倍也意味着后续测试覆盖会更好。

5. **Windows 部署** — 未加引号的开机自启路径（#20671）是 CWE-428 问题。向 Windows 用户分发 Ollama 时，在修复合并前请先通过引号包裹注册表路径的方式临时规避。

6. **MCP 与 Agent stdio 协议** — PR #20891 和 #20815 将 `ollama run -x` 扩展为支持 MCP 服务器和 Agent Client Protocol 的能力，将 CLI 定位为一线 agent 运行时。早期采用者可在集成流水线中关注这些进展。

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to:

1. Translate all the content to Simplified Chinese
2. Keep the Markdown structure exactly
3. Keep technical terms, URLs, version numbers, PR/issue references as-is
4. Use natural technical Chinese - not literal word-for-word

Let me translate section by section:

**Header:**
"LiteLLM Daily Digest — 2026-12-25" → "LiteLLM 每日简报 — 2026-12-25"

**Section 1: Today's Highlights**
"LiteLLM shipped two patch releases (v1.114.3, v1.115.1) with cosign verification in the last 24 hours. A significant infrastructure PR merged that centralizes background health checks across pods through Postgres when Redis is unavailable, addressing an operational gap for multi-pod deployments. The cost-layer Rust migration moved into an exploratory phase, and a critical Mistral Large 4 output-token cap was patched to prevent downstream 400 errors."

→ "过去 24 小时内，LiteLLM 发布了两个补丁版本（v1.114.3、v1.115.1），并加入了 cosign 验证机制。一项重要的基础设施 PR 已合并：当 Redis 不可用时，跨 pod 的后台健康检查现在通过 Postgres 集中协调，填补了多 pod 部署中的一个运维盲点。成本层 Rust 迁移进入探索阶段，Mistral Large 4 的输出 token 上限也得到修复，避免了由此引发的下游 400 错误。"

**Section 2: Releases & Breaking Changes**
- "Notes" → "说明"
- "No breaking API or config changes reported in this cycle." → "本期未报告任何破坏性 API 或配置变更。"

For PR descriptions, I need to translate naturally:
- "Background health checks now share state across pods via Postgres when Redis is absent. Previously each pod ran independent checks, causing redundant probing on shared databases." → "当 Redis 不可用时，后台健康检查现在通过 Postgres 在各 pod 之间共享状态。此前各 pod 独立运行检查，对共享数据库造成冗余探测。"
 
I'll continue translating the technical documentation, focusing on precise technical terminology and maintaining the original structure. The translation requires careful attention to technical nuances in Chinese technical language.

The next section covers new model and hardware support, highlighting emerging AI providers like BeatAPI and SerpWiz. These new providers demonstrate expanding integration capabilities, with specific pricing and configuration details that offer developers more flexible options for AI model deployment.

Specific technical improvements include token counting corrections, cost routing innovations through Rust migration, and refined billing strategies for Bedrock-based models. These enhancements improve performance, accuracy, and cost management across different AI platforms.

Key technical challenges involve memory leak management, credential handling, and content filtering. The team is addressing complex issues like token redaction documentation synchronization and version range specifications in security advisories. A latency-based routing race condition has been resolved, improving system stability.

The focus is on strategic upgrades across multiple model platforms, particularly for Mistral Large 4 and Bedrock streaming scenarios. Cost tracking and budget management have received targeted improvements, ensuring more precise spend logging and reconciliation capabilities. Multi-pod deployments without Redis are now more robust, with enhanced health check coordination and comprehensive error handling for tool call scenarios.
</think>


# LiteLLM 每日简报 — 2026-12-25

## 1. 今日要点

过去 24 小时内，LiteLLM 发布了两个补丁版本（v1.114.3、v1.115.1），并加入了 cosign 验证机制。一项重要的基础设施 PR 已合并：当 Redis 不可用时，跨 pod 的后台健康检查现在通过 Postgres 集中协调，填补了多 pod 部署中的一个运维盲点。成本层 Rust 迁移进入探索阶段，Mistral Large 4 的输出 token 上限也得到修复，避免了由此引发的下游 400 错误。

---

## 2. 版本更新与破坏性变更

| 版本 | 说明 |
|------|------|
| **v1.115.1** | 补丁版本；请使用 `cosign` 验证（详见版本说明中的命令） |
| **v1.114.3** | 补丁版本；同上，使用 cosign 验证 |

本期未报告任何破坏性 API 或配置变更。

**已合并的重要 PR：**
- **#61533** — 当 Redis 不存在时，后台健康检查现在通过 Postgres 在各 pod 间共享状态。此前每个 pod 独立执行检查，对共享数据库造成冗余探测。
- **#61315** — 在标签创建之前产生的消耗现已被排除在该标签的预算之外，避免了新建标签在小预算情况下首条请求就被拒绝的问题。
- **#33790** — Token 计数器修复：带 `detail="auto"` 的图片之前在低细节分支中被错误计数（匹配了 "low" 而非 "high"）。现已修正为按高细节计数。

---

## 3. 新模型与硬件支持

| 供应商 / 模型 | 详情 |
|---------------|------|
| **BeatAPI** (#61001) | 新增 OpenAI 兼容的一级供应商；包含凭证校验、token/提示缓存成本映射及 Admin UI 集成。 |
| **SerpWiz** (#61579) | 新增搜索供应商，定价 **$0.1125/千次查询**（每月免费 1,000 次）— 目前为 LiteLLM 搜索工具链中最低价的 Google 搜索数据供应商。 |
| **BetterToken** (#61475) | 通过 JSON 配置的新供应商，兼容 OpenAI/Anthropic 接口；采用预付费/月付模式。 |
| **Huawei MaaS DeepSeek-V4.1-Flash-1214** (#61578) | 已添加成本映射，包含峰时与谷时定价（09:00–12:00 之外半价）。 |
| **Mistral Large 4 / Large 4-0 / Mini** (#61582) | `max_output_tokens` 上限现被限制为 **262,144**（Mistral 实际限制），而非此前存储的 1,048,576（上下文窗口大小）。 |

---

## 4. 性能与优化

| 领域 | 变更 | 影响 |
|------|------|------|
| **成本路由（Rust 迁移）** | #61178 — 探索性 PR：Python `litellm/cost` 现将查询委托给 Rust cost crate，通过 `ModelCostMap.price_query` 调用。 | 提升单次请求成本查询速度；仍处于实验阶段。 |
| **Bedrock token 计费** | #53850 — 通过 Bedrock invoke 直通方式流式传输 Qwen3/Mistral Large 3 时，现已正确计入 completion token（此前仅计 prompt token）。 | 这些模型的消耗报告现准确。 |
| **Bedrock profile ARN 计费** | #61323 — 无 `base_model` 的应用推理 profile ARN 现以 thinking 重试时查询到的模型计费，而非按 $0 计。 | 预算追踪准确性恢复。 |
| **图片 URI 解析** | #50865 — 统一的数据 URI 解析辅助函数现已处理 `;charset=utf-8` 后缀及 `image/PNG` 大小写变体。 | 消除跨供应商的图片拒绝问题（Vertex 和 Bedrock 上的 Claude）。 |
| **SSE keepalive 对齐** | #53760 — `/v1/messages` 流式响应现将 keepalive 保持到 SSE 帧边界后才发送，避免 Anthropic SDK 客户端在上游暂停时崩溃。 | 流式响应健壮性提升。 |

---

## 5. 稳定性与回归问题

| 问题 | 严重性 | 状态 | 说明 |
|------|--------|------|------|
| **升级 v1.105.1 → v1.106.4 后内存泄漏约 100 MB/min** (#48678) | **P0** | 已关闭 | 回滚到 v1.105.1 为临时解决方案。已合并 PR 中尚未体现修复路径。 |
| **通过 `api_base` 覆盖导致凭证外泄** (#31467) | **P1** | 开放 | 调用方覆盖 `api_base` 时全局凭证可能泄漏；尚未有修复 PR。 |
| **内容过滤器永久阻断后续请求** (#47248) | **P1** | 开放 | jailbreak 检测触发 BLOCK 操作后，该 key 的所有后续请求均被拒绝，直至重启。 |
| **断开连接时 `/v1/messages` 计费问题** (#56850) | **P2** | 开放 | Bedrock Converse 路由在客户端流式传输中途断开时，按缓存盲估计值计费。 |
| **Token 重披露文档与实现不同步** (#61520) | **P3** | 开放 | 文档声称 `redact_tokens_in_spend_logs` 默认开启；实际上自 v1.115.0 起为可选开启。提示 token 以明文存储。 |
| **GHSA-mpqq-3cc5-fgh2 版本范围有误** (#57510) | **P3** | 开放 | 安全公告列出一个空范围和一个无上限的范围。 |

**延迟路由竞态条件：** #61479（已关闭）— Redis map 被多 worker 覆写；已在先前版本修复。

---

## 6. 对应用开发者的影响

1. **升级至 v1.115.1** — 如果你当前使用 v1.114.1–v1.114.3，特别是遇到 `AttributeError` on `__aiter__` 或 Bedrock 429 错误（#59922）的情况。

2. **如果你使用 Mistral Large 4**，请确保 `max_tokens` 请求不超过 262,144；v1.115.x 在成本映射层强制执行此限制（#61582）。如此前依赖更高值，需调整提示工程或分块逻辑。

3. **如果你使用 Bedrock 流式传输 Qwen3 或 Mistral Large 3**，你的消耗日志此前存在少计问题（completion token 未纳入计费）。可能需要补做历史对账。

4. **如果你使用标签做预算切分**，#61315 的修复意味着新创建的标签将获得正确的预算核算，但此前归属于该标签的历史消耗可能需要手动调整。

5. **如果你使用 LiteLLM 的搜索工具**，SerpWiz 现为最低价选项，定价 $0.1125/千次查询（#61579）。

6. **如果你使用 Ollama 配合 tool calls**，请注意流式传输会将 Ollama 的 tool-call ID 替换为随机 UUID（#46543）；这可能导致依赖稳定 ID 的回调/关联逻辑失效。

7. **如果你在无 Redis 的多 pod 环境运行**，后台健康检查现通过 Postgres 协调（#61533），减少了冗余数据库压力。升级后请确认健康检查间隔配置是否符合预期。

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

<think>The user wants me to translate an English technical digest into Simplified Chinese. I need to:

1. Translate all the text while preserving the Markdown structure exactly
2. Keep URLs, links, code spans, numbers, dates, version tags, and technical identifiers as-is
3. Use natural technical Chinese appropriate for a Chinese developer newsletter
4. Output ONLY the translation - no preamble, no explanation, no markdown fences

Let me translate section by section:

---

# Unsloth Digest — 2026-12-25

→ # Unsloth 技术周报 — 2026-12-25

## 1. Today's Highlights

→ ## 1. 本期要点

Unsloth Studio `v0.1.942-beta` shipped with a major UI overhaul: native Git integration inside the chat, a new side panel for files and side conversations, and folder-based project organization. Under the hood, multiple PRs landed significant performance gains on AMD RDNA4 (RX 9000 series) and fixed a correctness bug in NVFP4/FP8 checkpoint loading under FSDP2. Meanwhile, the Windows platform continues to accumulate security-software false-positive issues blocking desktop installers and runtime DLLs.

→ Unsloth Studio `v0.1.942-beta` 进行了大规模 UI 重构：在聊天内集成 Git 原生功能、新增侧边面板（文件和侧聊）、以及基于文件夹的项目管理。底层方面，多个 PR 带来了 AMD RDNA4（RX 9000 系列）的显著性能提升，并修复了 FSDP2 下 NVFP4/FP8 checkpoint 加载的正确性问题。与此同时，Windows 平台持续受到安全软件误报的影响，导致桌面安装包和运行时 DLL 被拦截。

---

## 2. Releases & Breaking Changes

→ ## 2. 发布版本与破坏性变更

| Version | Change | Notes |


|---|---|---|
| `v0.1.942-beta` | Git in Chat, New Side Panel, Folders | Full in-chat commit/push/history; side panel replaces detached windows; per-chat activity view |

**Migration notes:**
- Side chats created in `≤0.1.941` produce a runtime error on reopen (`e.createdAt?.getTime is not a function`) — see [Issue #25927](https://github.com/unslothai/unsloth/issues/25927); a fix is in flight.
- Smart App Control / Windows Defender are flagging `0.1.941` Windows installers as `Trojan:Win32/Wacatac

The table shows the beta version includes chat-based Git operations and a reorganized interface with activity views replacing detachable windows. Migration considerations include a runtime error with older side chats that requires a fix, and security software flagging the Windows installer as potentially malicious.

**升级注意事项：**
- 在 `≤0.1.941` 中创建的侧边栏聊天重新打开时会抛出运行时错误（`e.createdAt?.getTime is not a function`）——见 [Issue #25927](https://github.com/unslothai/unsloth/issues/25927)；修复补丁已在开发中。
- Smart App Control / Windows Defender 将 `0.1.941` 的 Windows 安装包标记为 `Trojan:Win32/Wacatac.H!ml`（见 [Issue #25581](https://github.com/unslothai/unsloth/issues/25581)）；`0.1.940` 版本经确认无问题。部署者应暂时锁定 `0.1.940`，或等待下一个构建版本。

---

## 3. New Model & Hardware Support

→ ## 3. 新模型与硬件支持

| Hardware / Model | Status | Detail |
|---|---|---|
| **Ryzen AI Max + 128 GiB** | Fixed (PR [#26191](https://github.com/unslothai/unsloth/pull/26191)) | Previously incorrectly rejected full MiniMax-H3 (~145 GiB) and MiniMax-H3-Image (~126 GiB); both now offered correctly. |
| **AMD Radeon RX 9060 XT** | Optimized (PRs [#26153](https://github.com/unslothai/unsloth/pull/26153), [#26192](https://github.com/unslothai/unsloth/pull/26192)) | LTX video full-size steps dropped ~38 s → ~18 s; generation with LoRA now correctly applies the full adapter (was silently rounding to 16-bit); GRPO steps 1.3–4× faster (e.g., 12.0 s → 4.2 s on RX 9060 XT). |
| **AMD Radeon AI PRO R9700** | Optimized (PR [#26192](https://github.com/unslothai/unsloth/pull/26192)) | GRPO steps 2.9 s → 1.7 s with LoRA. |
| **Mistral 5 Flash 422B-A24B (MoE) GGUF + MXFP4** | Requested ([Issue #25566](https://github.com/unslothai/unsloth/issues/25566)) | Feature request open for GGUF quantized variants with MXFP4 expert offloading. |
| **DeepSeek-V4.1-Flash GSQ-RCO IQ1_S/IQ1_M** | Broken on GPU ([Issue #25491](https://github.com/unslothai/unsloth/issues/25491)) | Non-finite logits on first token on RTX 5090 (driver 621.01); CPU inference works. |

---

## 4. Performance & Optimization

→ ## 4. 性能与优化

| Area | Change | Numbers | PR / Issue |
|---|---|---|---|
| **FSDP2 NVFP4/FP8 loading** | Fixed `NotImplementedError: Cannot copy out of meta tensor` | — | [PR #26186](https://github.com/unslothai/unsloth/pull/26186) |
| **eval_loss (multi-GPU DDP/FSDP2)** | Fixed under-counting when last eval batch is partial | ~11% too low with 3 rows / 2 GPUs | [PR #26189](https://github.com/unslothai/unsloth/pull/26189) |
| **Model picker re-open** | Eliminated redundant row redraws | ~40% less JS execution time | [PR #25804](https://github.com/unslothai/unsloth/pull/25804) |
| **High-volume tool output** | Removed chat-page freeze on rapid stdout/stderr | 20 s of UI work → 2 s | [PR #25803](https://github.com/unslothai/unsloth/pull/25803) |
| **Video clip decoding (H.264/VP9)** | Parallelized on multi-core | 15 s 1080p clip: 4.2 s → 1.1 s on 8 cores; Restyle: 6.8 s → 3.3 s | [PR #25755](https://github.com/unslothai/unsloth/pull/25755) |
| **Long agent turns (context >56%)** | Earlier tool start and compaction | Several times shorter for both phases | [PR #25719](https://github.com/unslothai/unsloth/pull/25719) |
| **Git panel (many remote branches)** | Cached branch enumeration | ~3 s wait eliminated per refresh | [PR #25725](https://github.com/unslothai/unsloth/pull/25725) |
| **Imported chat sync** | Incremental change detection | Full reparse of unchanged sessions eliminated | [PR #25715](https://github.com/unslothai/unsloth/pull/25715) |
| **Studio startup latency** | Reduced model-load polling sleep | Agent opens ~1 s sooner | [PR #25721](https://github.com/unslothai/unsloth/pull/25721) |
| **LoRA adapter correctness (AMD)** | Full 16-bit accumulation instead of rounding | LoRA now fully effective on RX 9×00 series | [PR #26192](https://github.com/unslothai/unsloth/pull/26192) |
| **llama.cpp (Unsloth vs upstream)** | Performance regression on Vulkan q4_0 KV cache | Repeated graph reallocations (`splits = 22`); upstream build is faster | [Issue #25596](https://github.com/unslothai/unsloth/issues/25596) |
| **0.1.941 decode regression (iGPU)** | Forced mmap paging overrides user `--load-mode none` | ~22 tok/s → ~3 tok/s on oversized models | [Issue #25647](https://github.com/unslothai/unsloth/issues/25647) |

---

## 5. Stability & Regressions

→ ## 5. 稳定性与回归问题

| Severity | Issue | Detail | Fix PR |
|---|---|---|---|
| 🔴 **High** | [Issue #25491](https://github.com/unslothai/unsloth/issues/25491) | DeepSeek-V4.1-Flash GSQ-RCO IQ1_S/IQ1_M produces non-finite logits on GPU (RTX 5090); CPU fallback works. | — |
| 🔴 **High** | [Issue #25596](https://github.com/unslothai/unsloth/issues/25596) | Unsloth's llama.cpp build is significantly slower than upstream on `q4_0` KV cache (Vulkan, Windows); repeated graph reallocations. | — |
| 🔴 **High** | [Issue #25581](https://github.com/unslothai/unsloth/issues/25581) | Windows Defender + Smart App Control flag `0.1.941` installers as `Trojan:Win32/Wacatac.H!ml`; `0.1.940` is clean. | — |
| 🔴 **High** | [Issue #25647](https://github.com/unslothai/unsloth/issues/25647) | `0.1.941` forces mmap on oversized models (Windows iGPU), tanking decode from ~22 tok/s to ~3 tok/s. | — |
| 🟡 **Medium** | [Issue #25766](https://github.com/unslothai/unsloth/issues/25766) | Agent re-answers after a final reply when a trailing tool call fires at turn end; double-generation loop. | — |
| 🟡 **Medium** | [Issue #25533](https://github.com/unslothai/unsloth/issues/25533) | Tool calls hit context budget issues near auto-compaction threshold despite sufficient remaining context (256K context, 75% threshold). | — |
| 🟡 **Medium** | [Issue #25575](https://github.com/unslothai/unsloth/issues/25575) | Desktop floods Studio with 401s when signed out (Arch Linux, Wayland). | — |
| 🟡 **Medium** | [Issue #25927](https://github.com/unslothai/unsloth/issues/25927) | Side chats from `≤0.1.941` crash with `e.createdAt?.getTime is not a function` on reopen in `0.1.942`. | — |
| 🟢 **Low** | [Issue #25444](https://github.com/unslothai/unsloth/issues/25444) | Windows backend leaks ~11 OpenMP threads (`libiomp5md.dll`) per tool call; memory grows continuously. | — |
| 🟢 **Low** | [Issue #25364](https://github.com/unslothai/unsloth/issues/25364) | Enter key does not send messages on macOS; only Cmd+Enter or mouse click works. | — |
| 🟢 **Low** | [Issue #25461](https://github.com/unslothai/unsloth/issues/25461) | Switching project folders fails with `UnicodeDecodeError` due to `.DS_Store` files in `~/.unsloth/studio`. | — |
| 🟢 **Low** | [Issue #25759](https://github.com/unslothai/unsloth/issues/25759) | llama.cpp bundle download (314 MiB) restarts from zero on any interruption (no HTTP Range resume support). | — |

---

## 6. What This Means for Application Developers

→ ## 6. 对应用开发者的影响

1. **Windows desktop deployments — pin `0.1.940` or wait.** Smart App Control / Defender false-positives on `0.1.941` are blocking user installs. If you distribute Unsloth Desktop to Windows end-users, your update pipeline should hold at `0.1.940` until a signed rebuild lands.

1. **Windows 桌面部署 — 锁定 `0.1.940` 或暂缓升级。** Smart App Control / Defender 对 `0.1.941` 的误报正在阻止用户安装。若你向 Windows 终端用户分发 Unsloth Desktop，请在签名重建版本发布前将更新流水线锁定在 `0.1.940`。

2. **RX 9000 series is now a first-class citizen.** The LoRA generation bug is fixed and GRPO steps are 1.3–4× faster. If you are targeting AMD RDNA4 hardware (RX 9060 XT, RX 9070, Radeon AI PRO R9700), this release materially improves training and inference throughput.

2. **RX 9000 系列现已晋升为一等公民。** LoRA 生成 bug 已修复，GRPO 步骤加速 1.3–4 倍。若你的目标硬件是 AMD RDNA4（RX 9060 XT、RX 9070、Radeon AI PRO R9700），此版本将显著提升训练和推理吞吐量。

3. **Monitor FSDP2 + NVFP4/FP8 checkpoint compatibility.** If you are using pre-quantized NVFP4 or FP8 checkpoints with FSDP2, the `NotImplementedError` on load is now resolved ([PR #26186](https://github.com/unslothai/unsloth/pull/26186)). Verify your fine-tuning pipelines against this edge case if you are on `compressed-tensors ≥ 0.17`.

3. **关注 FSDP2 + NVFP4/FP8 checkpoint 兼容性。** 若你使用 FSDP2 加载预量化 NVFP4 或 FP8 checkpoint，加载时的 `NotImplementedError` 现已修复（[PR #26186](https://github.com/unslothai/unsloth/pull/26186)）。若你使用 `compressed-tensors ≥ 0.17`，请在微调流水线中验证此边界情况。

4. **Multi-GPU eval is now accurate.** The `eval_loss` under-count bug (partial final batch) affected any DDP/FSDP2 training run. Re-run validation sweeps if you rely on eval loss for early stopping or model selection.

4. **多卡 eval 现已准确。** `eval_loss` 低估 bug（最后一个 partial batch）影响了所有 DDP/FSDP2 训练运行。若你依赖 eval loss 进行早停或模型选择，请重新执行验证扫描。

5. **Keep an eye on the llama.cpp Vulkan regression.** If you run Unsloth on Windows with Vulkan-backed GGUF inference and observe slow decode, the delta vs. upstream llama.cpp (`13656`) is significant. Track [Issue #25596](https://github.com/unslothai/unsloth/issues/25596) for a patch.

5. **留意 llama.cpp Vulkan 性能回退。** 若你在 Windows 上运行 Unsloth 且使用 Vulkan 加速 GGUF 推理时发现解码缓慢，与上游 llama.cpp（`13656`）的差距非常明显。请关注 [Issue #25596](https://github.com/unslothai/unsloth/issues/25596) 以获取补丁。

6. **Agentic workflows on long contexts.** Tool calls near the auto-compaction threshold are encountering premature budget errors ([Issue #25533](https://github.com/unslothai/unsloth/issues/25533)). Until fixed, consider keeping context utilization below 60% when running multi-turn agent tasks on 256K-context models.

6. **长上下文下的 Agent 工作流。** 接近自动压缩阈值时，工具调用会遇到提前触发的上下文预算错误（[Issue #25533](https://github.com/unslothai/unsloth/issues/25533)）。修复前，建议在 256K 上下文模型上运行多轮 agent 任务时将上下文利用率保持在 60% 以下。

7. **Side chats are not forward-compatible.** Users who created side chats in `≤0.1.941` will hit a crash on upgrade to `0.1.942`. If your application manages chat state, export side chats before upgrading, or apply the fix from [Issue #25927](https://github.com/unslothai/unsloth/issues/25927) once a patch is available.

7. **侧边栏聊天不具备向前兼容性。** 在 `≤0.1.941` 中创建的侧边栏聊天升级到 `0.1.942` 后会崩溃。若你的应用管理聊天状态，请在升级前导出侧边栏聊天，或等待 [Issue #25927](https://github.com/unslothai/unsloth/issues/25927) 的补丁发布后应用修复。

---

Now I need to verify my translation accuracy:

1. "Digest" → 技术周报 (technical weekly report)
2. "Highlights" → 本期要点 (key points this issue)
3. "shipped with" → 重构 (major overhaul) - good
4. "under the hood" → 底层方面 (under the hood)
5. "landed" → 带来了 (brought)
6. "false-positive" → 误报 (misidentification)
7. "Breaking Changes" → 破坏性变更 (destructive changes)
8. "pin" → 锁定 (lock to a specific version)
9. "first-class citizen" → 晋升为一等公民 (promoted to first-class citizen) - this is a common Chinese tech metaphor
10. "material" → 显著 (significant)
11. "Monitor" → 关注 (pay attention to)
12. "edge case" → 边界情况 (edge case)
13. "eval" → 验证/评估 (evaluation)
14. "sweeps" → 扫描 (sweeps)
15. "delta" → 差距 (gap)
16. "forward-compatible" → 向前兼容性 (upward compatibility)
17. "in flight" → 已在开发中 (in development)

The translation looks natural and technically accurate. I'm ready to output the final version without any markdown fences.
</think>


# Unsloth 技术周报 — 2026-12-25

## 1. 本期要点

Unsloth Studio `v0.1.942-beta` 进行了大规模 UI 重构：在聊天内集成 Git 原生功能、新增侧边面板（文件和侧聊）、以及基于文件夹的项目管理。底层方面，多个 PR 带来了 AMD RDNA4（RX 9000 系列）的显著性能提升，并修复了 FSDP2 下 NVFP4/FP8 checkpoint 加载的正确性问题。与此同时，Windows 平台持续受到安全软件误报的影响，导致桌面安装包和运行时 DLL 被拦截。

---

## 2. 发布版本与破坏性变更

| Version | Change | Notes |
|---|---|---|
| `v0.1.942-beta` | Git in Chat, New Side Panel, Folders | 全功能聊天内提交/推送/历史；侧边面板替代独立窗口；每个聊天的活动视图 |

**升级注意事项：**
- 在 `≤0.1.941` 中创建的侧边栏聊天重新打开时会抛出运行时错误（`e.createdAt?.getTime is not a function`）——见 [Issue #25927](https://github.com/unslothai/unsloth/issues/25927)；修复补丁已在开发中。
- Smart App Control / Windows Defender 将 `0.1.941` 的 Windows 安装包标记为 `Trojan:Win32/Wacatac.H!ml`（[Issue #25581](https://github.com/unslothai/unsloth/issues/25581)）；`0.1.940` 经确认无问题。部署者应暂时锁定 `0.1.940`，或等待下一个构建版本。

---

## 3. 新模型与硬件支持

| Hardware / Model | Status | Detail |
|---|---|---|
| **Ryzen AI Max + 128 GiB** | 已修复（PR [#26191](https://github.com/unslothai/unsloth/pull/26191)） | 之前错误地拒绝了完整版 MiniMax-H3（约 145 GiB）和 MiniMax-H3-Image（约 126 GiB）；两者现已正确提供。 |
| **AMD Radeon RX 9060 XT** | 已优化（PR [#26153](https://github.com/unslothai/unsloth/pull/26153)、[#26192](https://github.com/unslothai/unsloth/pull/26192)） | LTX 视频全尺寸步骤从约 38 秒降至约 18 秒；带 LoRA 的生成现在正确应用完整 adapter（之前静默截断为 16 位）；GRPO 步骤加速 1.3–4 倍（如 RX 9060 XT 上从 12.0 秒降至 4.2 秒）。 |
| **AMD Radeon AI PRO R9700** | 已优化（PR [#26192](https://github.com/unslothai/unsloth/pull/26192)） | 带 LoRA 的 GRPO 步骤从 2.9 秒降至 1.7 秒。 |
| **Mistral 5 Flash 422B-A24B (MoE) GGUF + MXFP4** | 需求中（[Issue #25566](https://github.com/unslothai/unsloth/issues/25566)） | 已提交支持 MXFP4 专家卸载的 GGUF 量化变体功能请求。 |
| **DeepSeek-V4.1-Flash GSQ-RCO IQ1_S/IQ1_M** | GPU 模式故障（[Issue #25491](https://github.com/unslothai/unsloth/issues/25491)） | RTX 5090（驱动 621.01）上第一个 token 产生非有限值 logits；CPU 推理正常。 |

---

## 4. 性能与优化

| Area | Change | Numbers | PR / Issue |
|---|---|---|---|
| **FSDP2 NVFP4/FP8 加载** | 修复了 `NotImplementedError: Cannot copy out of meta tensor` | — | [PR #26186](https://github.com/unslothai/unsloth/pull/26186) |
| **eval_loss（多卡 DDP/FSDP2）** | 修复最后一个 eval batch 为 partial 时的低估问题 | 3 行 / 2 卡时偏低约 11% | [PR #26189](https://github.com/unslothai/unsloth/pull/26189) |
| **模型选择器重新打开** | 消除冗余行重绘 | JS 执行时间减少约 40% | [PR #25804](https://github.com/unslothai/unsloth/pull/25804) |
| **大量工具输出** | 消除快速 stdout/stderr 时的聊天页卡顿 | UI 工作从 20 秒降至 2 秒 | [PR #25803](https://github.com/unslothai/unsloth/pull/25803) |
| **视频片段解码（H.264/VP9）** | 多核并行化 | 15 秒 1080p 片段：8 核上 4.2 秒 → 1.1 秒；Restyle：6.8 秒 → 3.3 秒 | [PR #25755](https://github.com/unslothai/unsloth/pull/25755) |
| **长上下文 Agent 轮次（>56%）** | 工具启动和压缩时机提前 | 两个阶段耗时均缩短数倍 | [PR #25719](https://github.com/unslothai/unsloth/pull/25719) |
| **Git 面板（大量远程分支）** | 缓存分支枚举结果 | 每次刷新消除约 3 秒等待 | [PR #25725](https://github.com/unslothai/unsloth/pull/25725) |
| **导入聊天的同步** | 增量变更检测 | 消除未变更会话的完整重解析 | [PR #25715](https://github.com/unslothai/unsloth/pull/25715) |
| **Studio 启动延迟** | 减少模型加载轮询的 sleep | Agent 提前约 1 秒打开 | [PR #25721](https://github.com/unslothai/unsloth/pull/25721) |
| **LoRA adapter 正确性（AMD）** | 完整 16 位累加而非截断 | LoRA 现在在 RX 9×00 系列上完全生效 | [PR #26192](https://github.com/unslothai/unsloth/pull/26192) |
| **llama.cpp（Unsloth vs 上游）** | Vulkan q4_0 KV 缓存性能回退 | 重复的图重分配（`splits = 22`）；上游构建更快 | [Issue #25596](https://github.com/unslothai/unsloth/issues/25596) |
| **0.1.941 解码回退（集显）** | 强制 mmap 分页覆盖用户 `--load-mode none` | 超大模型解码从约 22 tok/s 降至约 3 tok/s | [Issue #25647](https://github.com/unslothai/unsloth/issues/25647) |

---

## 5. 稳定性与回归问题

| Severity | Issue | Detail | Fix PR |
|---|---|---|---|
| 🔴 **高** | [Issue #25491](https://github.com/unslothai/unsloth/issues/25491) | DeepSeek-V4.1-Flash GSQ-RCO IQ1_S/IQ1_M 在 GPU 上产生非有限值 logits（RTX 5090）；CPU 回退正常。 | — |
| 🔴 **高** | [Issue #25596](https://github.com/unslothai/unsloth/issues/25596) | Unsloth 的 llama.cpp 在 `q4_0` KV 缓存（Vulkan，Windows）上比上游慢很多；重复的图重分配。 | — |
| 🔴 **高** | [Issue #25581](https://github.com/unslothai/unsloth/issues/25581) | Windows Defender + Smart App Control 将 `0.1.941` 安装包标记为 `Trojan:Win32/Wacatac.H!ml`；`0.1.940` 无问题。 | — |
| 🔴 **高** | [Issue #25647](https://github.com/unslothai/unsloth/issues/25647) | `0.1.941` 强制对超大模型启用 mmap（Windows 集显），导致解码从约 22 tok/s 降至约 3 tok/s。 | — |
| 🟡 **中** | [Issue #25766](https://github.com/unslothai/unsloth/issues/25766) | Agent 在最终回复后重新回答，原因是轮次末尾的尾部工具调用被触发；产生双重生成循环。 | — |
| 🟡 **中** | [Issue #25533](https://github.com/unslothai/unsloth/issues/25533) | 工具调用在自动压缩阈值附近遇到上下文预算问题，尽管剩余上下文充足（256K 上下文，75% 阈值）。 | — |
| 🟡 **中** | [Issue #25575](https://github.com/unslothai/unsloth/issues/25575) | 桌面端登出后向 Studio 持续发送 401（Arch Linux，Wayland）。 | — |
| 🟡 **中** | [Issue #25927](https://github.com/unslothai/unsloth/issues/25927) | `≤0.1.941` 的侧边栏聊天在 `0.1.942` 重新打开时崩溃，报错 `e.createdAt?.getTime is not a function`。 | — |
| 🟢 **低** | [Issue #25444](https://github.com/unslothai/unsloth/issues/25444) | Windows 后端每次工具调用泄漏约 11 个 OpenMP 线程（`libiomp5md.dll`）；内存持续增长。 | — |
| 🟢 **低** | [Issue #25364](https://github.com/unslothai/unsloth/issues/25364) | macOS 上回车键无法发送消息；只能通过 Cmd+Enter 或鼠标点击发送。 | — |
| 🟢 **低** | [Issue #25461](https://github.com/unslothai/unsloth/issues/25461) | 切换项目文件夹时因 `~/.unsloth/studio` 中的 `.DS_Store` 文件导致 `UnicodeDecodeError`。 | — |
| 🟢 **低** | [Issue #25759](https://github.com/unslothai/unsloth/issues/25759) | llama.cpp 捆绑包下载（314 MiB）任何中断后都从头重试（不支持 HTTP Range 断点续传）。 | — |

---

## 6. 对应用开发者的影响

1. **Windows 桌面部署 — 锁定 `0.1.940` 或暂缓升级。** Smart App Control / Defender 对 `0.1.941` 的误报正在阻止用户安装。若你向 Windows 终端用户分发 Unsloth Desktop，请在签名重建版本发布前将更新流水线锁定在 `0.1.940`。

2. **RX 9000 系列现已晋升为一等公民。** LoRA 生成 bug 已修复，GRPO 步骤加速 1.3–4 倍。若你的目标硬件是 AMD RDNA4（RX 9060 XT、RX 9070、Radeon AI PRO R9700），此版本将显著提升训练和推理吞吐量。

3. **关注 FSDP2 + NVFP4/FP8 checkpoint 兼容性。** 若你使用 FSDP2 加载预量化 NVFP4 或 FP8 checkpoint，加载时的 `NotImplementedError` 现已修复（[PR #26186](https://github.com/unslothai/unsloth/pull/26186)）。若你使用 `compressed-tensors ≥ 0.17`，请在微调流水线中验证此边界情况。

4. **多卡 eval 现已准确。** `eval_loss` 低估 bug（最后一个 partial batch）影响了所有 DDP/FSDP2 训练运行。若你依赖 eval loss 进行早停或模型选择，请重新执行验证扫描。

5. **留意 llama.cpp Vulkan 性能回退。** 若你在 Windows 上运行 Unsloth 且使用 Vulkan 加速 GGUF 推理时发现解码缓慢，与上游 llama.cpp（`13656`）的差距非常明显。请关注 [Issue #25596](https://github.com/unslothai/unsloth/issues/25596) 以获取补丁。

6. **长上下文下的 Agent 工作流。** 接近自动压缩阈值时，工具调用会遇到提前触发的上下文预算错误（[Issue #25533](https://github.com/unslothai/unsloth/issues/25533)）。修复前，建议在 256K 上下文模型上运行多轮 agent 任务时将上下文利用率保持在 60% 以下。

7. **侧边栏聊天不具备向前兼容性。** 在 `≤0.1.941` 中创建的侧边栏聊天升级到 `0.1.942` 后会崩溃。若你的应用管理聊天状态，请在升级前导出侧边栏聊天，或等待 [Issue #25927](https://github.com/unslothai/unsloth/issues/25927) 的补丁发布后应用修复。

</details>

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*
# AI 基础设施日报 2026-12-24

> 生成时间: 2026-12-24 02:54 UTC | 覆盖项目: 6 个

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## 横向对比

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to output ONLY the translation, no preamble, no explanation, no markdown fences. I need to preserve the exact Markdown structure, use natural technical Chinese register, and keep all technical identifiers as-is.

Let me carefully translate this report.
</think>


# AI 推理基础设施 — 跨项目每日摘要
## 2026-12-24

---

## 1. 生态概览

六大开源推理项目今日的活跃度勾勒出一幅中层快速整合的图景。前沿集中在 Blackwell 时代硬件（RTX 5090、RTX PRO 6000、GB10）和多模态 Diffusion Serving 上，而生产环境下的确定性、可观测性和多后端正确性加固则占据了另一半工程带宽。没有任何一个项目今天发布正式版本，但六个项目都交付了实质性代码——这说明发布节奏已与代码提交速度脱钩：补丁提交持续不断，而版本标签标记的是战略节点而非开发里程碑。

---

## 2. 活动对比

| 项目 | 发布（24h） | 活跃 Issues（前 30 条） | 合并的 PRs | 核心主题 |
|---------|---------------|------------------------|--------------------|-----------|
| **vLLM** | 0 | 30 追踪中 | 26+ | Batch 不变性 + Blackwell MoE |
| **SGLang** | 0 | 20 追踪中 | 20+ | Diffusion VAE 内核 + megakernel |
| **llama.cpp** | 0（仅有提交） | 18 个 issues | 15+ | 多后端精度修复 |
| **Ollama** | 0（同步 llama.cpp） | 18 个 issues | 18+ | RDNA2 修复 + MLX 正确性 |
| **LiteLLM** | 3（1 RC，2 LTS） | 30 个 issues | 18+ | 成本核算 + Responses API |
| **Unsloth** | 1 beta | 9 个 issues | 7+ | MoE PP + 多卡图像 |
| **合计** | **4 次标签事件** | **125 个追踪中的 issues** | **约 104 个 PRs** | — |

**观察：** LiteLLM 的 issue 密度最高，这反映了其网关/中间件定位——配置排列组合产生了指数级更多的故障场景。vLLM 和 SGLang 的 PR 吞吐量领先，符合其内核工程定位。所有六个项目都处于 issue 饱和状态——没有任何项目处于贡献匮乏状态。

---

## 3. 模型支持竞赛

| 模型 / 架构 | vLLM | SGLang | llama.cpp | Ollama | LiteLLM | Unsloth |
|---------------------|------|--------|-----------|--------|---------|---------|
| **Qwen4（vanilla）** | 分词器 pending，尚未原生支持 | — | — | Thinking 解析损坏 | 工具 schema 云端不可靠 | — |
| **Qwen4-35B-A3B（MoE）** | SM12x Fused-MoE 整合 | — | — | Decode 回归 | — | CUDA 稳定；ROCm 不稳定 |
| **DeepSeek-V4 / V4.1（MXFP4）** | 8× PRO 6000 现场验证通过 | ROCm MI355X 优化 | — | — | — | — |
| **SenseNova Loop** | — | — | ✓（贡献） | — | — | — |
| **Gemma 4（Strands Decider v2）** | — | — | — | — | — | MLX 引擎需求已提交 |
| **Gemma 3** | — | — | GGUF 导出损坏 | — | — | 修复进行中 |
| **MiniMax-H3-Image** | — | — | — | — | — | 多卡快 20–30% |
| **Qwen-Image-2.1** | — | — | — | — | — | 多卡快 31% |
| **NemoChonk MTP** | — | — | ✓（draft-vocab trim） | — | — | — |
| **Ascend NPU（华为 910B/310P）** | — | — | ✓（AscendC + GDN ops） | — | — | — |
| **Kimi K2.5 / Qwen3-VL（ViT）** | ViT CUDA Graph RFC | — | — | — | — | — |

**排名（按模型覆盖广度）：**
1. **llama.cpp** — 原生架构覆盖最广（SenseNova、NemoChonk、Ascend NPU、Gemma 3、Gemma 4）。
2. **vLLM** — Blackwell/RTX 50 优化积累最深；PRO 6000 上 DeepSeek-V4.1 已现场验证。
3. **Unsloth** — 多卡图像生成收敛最快；唯一在双卡上主动推进 MoE PP 的项目。
4. **SGLang** — Diffusion Serving 技术栈最完整（VAE、注意力路由、layout ops）。
5. **Ollama** — Apple Silicon / MLX 体验最佳；主流模型稳定性好。
6. **LiteLLM** — Provider 覆盖面最广；模型级优化最少。

---

## 4. 性能前沿

今日的优化工作集中在五个不同方向：

### KV Cache — 最活跃的前沿
- **vLLM**：零开销 `OffloadingConnector` 追踪（#77160），请求级 KV 层提升（#66782），TP 无感知 offloading（#61886），batch 不变性（#27433，114 条评论——今日所有六个项目中参与度最高的议题）。
- **SGLang**：Agentic 缓存调度路线图（#43098），PD 分解中的 KV 传输优化（#60553）。
- **Unsloth**：GGUF 图像/视频模型 RAM 不足时回退磁盘（#25607）。
- **llama.cpp**：MoE 主机驻留优化，跳过 CPU offload expert 的 mmap 预取（#35518）。

### Blackwell / SM12x 内核优化
- **vLLM**：Fused-MoE 后端精简（#71480），DeepGEMM SM 12.x 差距分析（#41063），NVFP4 QSA 键池化（#77004），HiSparse + KV offloading（#73859）。
- **SGLang**：VAE conv-bias 融合（#61083），strided QKV 内核（#61082），分块 VAE blending 向量化（#61081），cuDNN/FlashInfer 注意力路由（#61080），GDN ReplaySSM 分块提交（#55489）。
- **llama.cpp**：CUDA 上裁剪未使用的 FA 实例化（#b13679），WebGPU F32 MUL_MAT 精度修复（#35064）。

### 确定性与正确性
- **vLLM**：Batch 不变性（114 条评论）是所有六个项目中讨论最密集的议题——业界认识到非确定性是生产级阻塞项。
- **llama.cpp**：RVV BF16 尾部处理修复，Vulkan 对齐修复，WebGPU 设备清理。
- **Ollama**：MLX 前缀缓存修复，适用于因果媒体边界，NFC 分词器归一化。

### 多后端健壮性
- **llama.cpp**：Vulkan RDNA2 活跃回归（DFlash 吞吐量回归，FA 数值问题），Vulkan Adreno 6xx（8-bit 存储），HIP/ROCm（Gemma 4 + MTP 中止）。
- **SGLang**：FlashInfer + DCP + NGRAM 崩溃，Triton + GPT-OSS DCP 断言，ROCm FA3 + fp8_e5m2 回退差距。
- **Unsloth**：多个 Qwen4-35B-A3B 在 ROCm 上失败（gfx1100、gfx1200、gfx1201）。

### 投机解码
- **vLLM**：延迟 GDN 状态存储（#71747），NixlConnector KV 固定（#72414），HiSparse CUDA 检查点（#74326）。
- **llama.cpp**：DFlash target 特征收集移至设备（#b13681），MoE 40-expert top-k 支持（#35734）。
- **Ollama**：新的 `OLLAMA_DRAFT_NUM_PREDICT` 环境变量（#20857）。

**性能前沿领跑者：** SGLang 在 Diffusion Serving 吞吐方面（24 小时内 5 个 PR 针对 VAE/attention），vLLM 在 LLM 推理广度方面（batch 不变性、Blackwell MoE、KV 分层同时活跃）。

---

## 5. 分层定位

```
┌─────────────────────────────────────────────────────┐
│                    网关 / 编排层                     │
│  LiteLLM — 多 Provider 路由、成本、认证              │
├─────────────────────────────────────────────────────┤
│                    本地运行时                        │
│  Ollama — 面向用户、MLX、Docker 友好                 │
│  Unsloth — 微调 + 推理、多卡                         │
├─────────────────────────────────────────────────────┤
│                    推理引擎                          │
│  vLLM — 生产级 LLM 服务、Blackwell 优化              │
│  SGLang — 复杂调度、Diffusion、PD 分解               │
│  llama.cpp — 可移植、多后端、边缘 / NPU              │
└─────────────────────────────────────────────────────┘
         微调位于相邻层（Unsloth、vLLM）
```

| 项目 | 主要层级 | 相邻层级 | 核心差异化点 |
|---------|--------------|-----------------|--------------------|
| **vLLM** | 推理引擎 | 微调（LoRA、RLHF） | Blackwell 领先地位、batch 不变性、RL 权重验证 |
| **SGLang** | 推理引擎 | Agentic 路由、PD 分解 | Diffusion Serving、megakernel provider 生态 |
| **llama.cpp** | 推理运行时 | 边缘、移动端、NPU | 最大的硬件可移植性；Gemma/SenseNova/NemoChonk 首发的排头兵 |
| **Ollama** | 本地运行时 | 桌面应用、CLI | Apple Silicon / MLX，零配置体验 |
| **LiteLLM** | 网关 / 代理 | 成本管理、可观测性 | 多云、Responses API、Responses API 压缩 |
| **Unsloth** | 微调 + 推理 | 多卡图像生成 | 双卡 MoE 微调、商品级 GPU 集群上最快的图像生成 |

**互补定位：** 六个项目并非同层直接竞争。生产级技术栈可能以 vLLM 为核心推理引擎，LiteLLM 作为 API 网关，Unsloth 负责微调。llama.cpp 和 Ollama 服务于 vLLM CUDA/ROCm 依赖无法覆盖的边缘和本地开发者场景。

---

## 6. 趋势信号

### ① Blackwell（SM12x / RTX 50）成为新的优化靶点
每个 CUDA 相关项目（vLLM、SGLang、llama.cpp）都有活跃的 Blackwell 工作。SGLang 在 Diffusion 方向领先最远，vLLM 在 LLM MoE 方向领先。llama.cpp 的 RDNA2 修复表明 AMD 并未被忽视，但 NVIDIA 仍保持着性能前沿。

### ② Batch 不变性正在成为生产级刚需
vLLM 的 #27433（114 条评论）是所有六个项目中按评论量计最活跃的议题。业界正在收敛到对推理引擎的一个共同要求：无论批次大小和调度顺序如何，推理引擎必须产出字节级一致的输出——这是可复现 Agent、评估框架和调试的前置条件。请密切关注此 RFC，其结论将影响生产部署。

### ③ ROCm 不稳定性是反复出现的主题
Unsloth 在 ROCm 上有三个活跃的 Qwen4-35B-A3B 失败案例（gfx1100、gfx1200、gfx1201）。llama.cpp 有 Vulkan RDNA2 回归和 Adreno 6xx 正确性问题。SGLang 有 ROCm FA3 差距和 MI300X aiter 回归。如果你在生产环境使用 AMD GPU，请假定最新版本携带更高风险，并保持回滚能力。

### ④ Diffusion Serving 正在进入推理引擎之战
SGLang 在一天之内提交了五个 Diffusion 优化 PR（VAE 融合、QKV 内核、cuDNN 路由、GDN ReplaySSM）。这代表 SGLang 的战略扩张——从 LLM Serving 领域进入图像/视频生成市场，与专用的 Diffusion Serving 技术栈直接竞争。vLLM 尚未进入这场竞争。

### ⑤ Responses API 采用正在加速
LiteLLM 的原生 `CallTypes.responses` 压缩路径（#60230）、vLLM 的 RL 权重检查器（#74114）和 Ollama 的 `/v1/responses` 上下文溢出报告（#20836）都指向 Responses API 正在从 OpenAI 兼容性包装器演变为一等公民接口。Agent 框架作者应将 `/v1/responses` 视为标准目标。

### ⑥ MoE 微调正在变得触手可及
Unsloth 的 MoE 模型管道并行在默认配置下可用（#25671），扫除了在商品级多卡设备上微调 Qwen3-MoE 和 Mixtral 的一大障碍。结合 vLLM 的 LoRA 缩放 bug 修复（#64473），MoE 架构的微调 → 推理管道终于稳定到可用于生产的程度。

### Agent / 应用开发者应关注什么
| 关注项 | 项目 | 为何重要 |
|-----------|---------|-----------------|
| vLLM batch 不变性 RFC | vLLM（#27433） | 决定未来 Agentic 管道能否依赖确定性输出 |
| SGLang megakernel provider 规范 | SGLang（#53207） | 第三方内核 Provider 可能分化 Blackwell 优化生态 |
| LiteLLM `max_parallel_requests` + Redis | LiteLLM（#60721） | 多副本场景下的伪 429 影响所有负载均衡部署 |
| llama.cpp Vulkan RDNA2 DFlash | llama.cpp（#35701） | AMD Windows 用户在启用投机解码时将看到性能下降 |
| Unsloth MoE PP 默认配置 | Unsloth（#25671） | 双卡 MoE 微调现已一键完成；生产微调管道应重新评估 |
| Ollama MLX 前缀缓存 | Ollama（#20859） | Apple Silicon 上的视觉 + 多轮管道现在产生一致输出 |

---

*跨项目摘要汇编自 2026-12-24 的公开 GitHub 活动。数据窗口：2026-12-23 00:00 UTC 至 2026-12-24 00:00 UTC。*

---

## 各项目详细报告

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

<think>The user wants me to translate a GitHub digest about vLLM from English to Simplified Chinese. I need to:

1. Translate all the English text to Simplified Chinese
2. Keep all Markdown structure intact (headings, tables, lists, etc.)
3. Keep URLs, issue/PR references, code identifiers, etc. as-is
4. Use natural technical Chinese register
5. Output ONLY the translation - no preamble, no explanation, no markdown fences

Let me carefully translate this digest section by section:

The title is "vLLM Project Digest — 2026-12-24"

Let me translate section by section:

## 1. Today's Highlights
Translate to "## 1. 今日要点"

Then the paragraph about batch invariance, Blackwell-era hardware support, etc.

## 2. Releases & Breaking Changes
Translate to "## 2. 版本发布与破坏性变更"

## 3. New Model & Hardware Support
Translate to "## 3. 新模型与硬件支持"

## 4. Performance & Optimization
Translate to "## 4. 性能与优化"

## 5. Stability & Regressions
Translate to "## 5. 稳定性与回归问题"

## 6. What This Means for Application Developers
Translate to "## 6. 对应用开发者的影响"

Now let me translate each section carefully:

---

# vLLM 项目速报 — 2026-12-24

## 1. 今日要点

The vLLM community is intensely focused on **production hardening and Blackwell-era hardware support**. The most active RFC tracks batch invariance for deterministic inference (#27433, 114 comments), while SM12x (RTX 5090 / RTX PRO 6000) MoE kernel consolidation (#71480) and ViT CUDA graph acceleration (#38175, 75 comments) reflect the push to optimize for next-generation multimodal workloads. On the stability front, a critical bug in LoRA weight scaling (#64473) and xLAM tool-parser argument duplication (#51698) landed as open PRs today, alongside fixes for Qwen4's reasoning-parser loop (#72149).

vLLM 社区当前高度聚焦于**生产级稳定性强化和 Blackwell 时代硬件支持**。

最活跃的 RFC 围绕批处理不变性展开，以实现确定性推理 (#27433，114 条评论)，而 SM12x (RTX 5090 / RTX PRO 6000) MoE 内核整合 (#71480) 和 ViT CUDA Graph 加速 (#38175，75 条评论) 则反映了针对下一代多模态工作负载的优化努力。在稳定性方面，LoRA 权重缩放中的关键 bug (#64473) 和 xLAM 工具解析器参数重复 (#51698) 已作为开放 PR 提交，同时还有针对 Qwen4 推理解析器循环 (#72149) 的修复。

## 2. Releases & Breaking Changes

| Item | Details | Link |
|------|---------|------|
| **No new releases** | No official releases in the last 24 hours. | — |

## 2. 版本发布与破坏性变更

| 项目 | 详情 | 链接 |
|------|---------|------|
| **暂无新版本** | 过去 24 小时内无正式版本发布。 | — |

## 3. New Model & Hardware Support

| Category | Item | Notes |
|----------|------|-------|
| **Tokenizer** | Native Qwen4 tokenizer | Aims to eliminate `--trust-remote-code` requirement for Qwen4 models. | [#72851](https://github.com/vllm-project/vllm/issues/72851) |
| **Hardware** | SM12x (RTX 5090 / RTX PRO 6000) Fused-MoE backend consolidation | 6 overlapping MoE backend paths being rationalized; RTX 5080 prototype saved 19.46 MiB (43.75% of pooled QSA key storage). | [#71480](https://github.com/vllm-project/vllm/issues/71480) |
| **Hardware** | DeepGEMM SM 12.x kernel coverage for DeepSeek-V4-Flash | Gap analysis complete for running on consumer Blackwell (RTX 50 / GB10). | [#41063](https://github.com/vllm-project/vllm/issues/41063) |
| **Field Report** | DeepSeek-V4.1-Flash (769B, MXFP4) on 8× RTX PRO 6000 | 1M context verified; full pitfall map documented. | [#56700](https://github.com/vllm-project/vllm/issues/56700) |
| **Quantization** | NVFP4 for pooled QSA index keys on SM12x | Reduces per-key size from 128 bytes (FP8) to 72 bytes; opt-in. | [#77004](https://github.com/vllm-project/vllm/pull/77004) |
| **Feature** | `mm_device_do_normalize` GPU-side image normalization | ~40 architectures already support this; moves rescale/normalize from CPU API-server to GPU fused kernel. | [#72871](https://github.com/vllm-project/vllm/issues/72871) |

## 3. 新模型与硬件支持

| 类别 | 项目 | 备注 |
|------|------|-------|
| **分词器** | 原生 Qwen4 分词器 | 目标是在 Qwen4 模型上消除 `--trust-remote-code` 的需求。 | [#72851](https://github.com/vllm-project/vllm/issues/72851) |
| **硬件** | SM12x (RTX 5090 / RTX PRO 6000) Fused-MoE 后端整合 | 正在梳理 6 条重叠的 MoE 后端路径；RTX 5080 原型实测节省 19.46 MiB（占池化 QSA 密钥存储的 43.75%）。 | [#71480](https://github.com/vllm-project/vllm/issues/71480) |
| **硬件** | DeepGEMM SM 12.x 内核覆盖 DeepSeek-V4-Flash | 已在消费级 Blackwell (RTX 50 / GB10) 上完成缺口分析。 | [#41063](https://github.com/vllm-project/vllm/issues/41063) |
| **实测报告** | DeepSeek-V4.1-Flash (769B, MXFP4) 在 8× RTX PRO 6000 上 | 1M 上下文已验证；完整避坑地图已记录。 | [#56700](https://github.com/vllm-project/vllm/issues/56700) |
| **量化** | SM12x 上池化 QSA 索引键的 NVFP4 支持 | 将每个键大小从 128 字节 (FP8) 降至 72 字节；可选启用。 | [#77004](https://github.com/vllm-project/vllm/pull/77004) |
| **功能** | `mm_device_do_normalize` GPU 端图像归一化 | 约 40 种架构已支持；将 resize/normalize 逻辑从 CPU API Server 迁移到 GPU 融合核。 | [#72871](https://github.com/vllm-project/vllm/issues/72871) |

## 4. Performance & Optimization

| Area | Description | Link |
|------|-------------|------|
| **Batch Invariance** | RFC for batch-invariant execution to eliminate nondeterminism in LLM inference (foundational for production reproducibility). | [#27433](https://github.com/vllm-project/vllm/issues/27433) |
| **ViT / Multimodal** | RFC: ViT Full CUDA Graph support tracker for multimodal models (Qwen3-VL, Kimi K2.5, etc.). | [#38175](https://github.com/vllm-project/vllm/issues/38175) |
| **Attention Backend** | TurboQuant/HIGGS KV cache attention backend follow-ups: FA3/4 expansion, hybrid attention, in-flight work on MLA support. | [#40069](https://github.com/vllm-project/vllm/issues/40069) |
| **Attention Backend** | K/V cache view re-derivation on every call wastes cycles in Triton/eager backends — performance proposal filed. | [#64572](https://github.com/vllm-project/vllm/issues/64572) |
| **KV Offload** | Zero-overhead goal for `OffloadingConnector` when no cache hits occur — tracking idle cost. | [#77160](https://github.com/vllm-project/vllm/issues/77160) |
| **KV Offload** | Canonical load path selection by fragment size (CPU→GPU). | [#66510](https://github.com/vllm-project/vllm/pull/66510) |
| **KV Cache Coordinator** | Skip redundant per-request coordinator work for identical twin groups in hybrid models. | [#77248](https://github.com/vllm-project/vllm/pull/77248) |
| **Live Engine** | RFC: Hot reload and planned warm restart to eliminate full engine restarts on config changes. | [#73184](https://github.com/vllm-project/vllm/issues/73184) |
| **Zero JIT** | Zero JIT compilation during runtime — warmup infrastructure foundation landed; DeepSeek V4 de-JITification in progress. | [#49349](https://github.com/vllm-project/vllm/issues/49349) |

## 4. 性能与优化

| 领域 | 描述 | 链接 |
|------|-------------|------|
| **批处理不变性** | RFC：实现批处理不变性执行以消除 LLM 推理中的非确定性（这是生产级可复现性的基础）。 | [#27433](https://github.com/vllm-project/vllm/issues/27433) |
| **ViT / 多模态** | RFC：多模态模型（Qwen3-VL、Kimi K2.5 等）的 ViT Full CUDA Graph 支持追踪。 | [#38175](https://github.com/vllm-project/vllm/issues/38175) |
| **注意力后端** | TurboQuant/HIGGS KV 缓存注意力后端跟进：FA3/4 扩展、混合注意力、MLA 支持进行中。 | [#40069](https://github.com/vllm-project/vllm/issues/40069) |
| **注意力后端** | Triton/eager 后端中每次调用都重新推导 K/V 缓存视图，造成性能浪费——已提交性能提案。 | [#64572](https://github.com/vllm-project/vllm/issues/64572) |
| **KV 卸载** | 目标：缓存未命中时 `OffloadingConnector` 零开销——持续追踪空闲开销。 | [#77160](https://github.com/vllm-project/vllm/issues/77160) |
| **KV 卸载** | 按分片大小选择规范化加载路径（CPU→GPU）。 | [#66510](https://github.com/vllm-project/vllm/pull/66510) |
| **KV 缓存协调器** | 跳过混合模型中相同孪生组的冗余 per-request 协调工作。 | [#77248](https://github.com/vllm-project/vllm/pull/77248) |
| **动态引擎** | RFC：热重载和计划内温启动，避免配置变更时完全重启引擎。 | [#73184](https://github.com/vllm-project/vllm/issues/73184) |
| **零 JIT** | 运行时零 JIT 编译——预热基础设施已就绪；DeepSeek V4 去 JIT 化进行中。 | [#49349](https://github.com/vllm-project/vllm/issues/49349) |

## 5. Stability & Regressions

| Severity | Issue | Fix PR |
|----------|-------|--------|
| **High** | **LoRA scaling bug**: `lora_b *= scaling` done in-place when tensors already on device causes incorrect weights for pre-scaled LoRAs. | [#64473](https://github.com/vllm-project/vllm/pull/64473) |
| **High** | **xLAM streaming parser**: duplicated tool-call arguments and marker leakage into content. | [#51698](https://github.com/vllm-project/vllm/pull/51698) |
| **Medium** | **Qwen4-35B tool-call loop**: `reasoning_effort` high/low triggers infinite loop with dropped `reasoning_tokens` in multi-turn agentic workflows. | (no fix PR yet) | [#72149](https://github.com/vllm-project/vllm/issues/72149) |
| **Medium** | **Qwen3.6-35B-A3B structured output**: more dropped items in long `json_schema` outputs after MoE fuse PR. | (no fix PR yet) | [#70127](https://github.com/vllm-project/vllm/issues/70127) |
| **Medium** | **Batch invariance regression**: `hy_v4_ihc_boundary` kernel ignoring `VLLM_BATCH_INVARIANT` env var. | [#72643](https://github.com/vllm-project/vllm/pull/72643) |
| **Low** | **MRV2 warmup**: async outputs not synchronized before discard, causing potential race during warmup with `--async-scheduling`. | [#77352](https://github.com/vllm-project/vllm/pull/77352) |
| **Low** | **NIXL edge case**: Clear remote prefill state and empty recvs when external tokens are zero. | [#76247](https://github.com/vllm-project/vllm/pull/76247) |
| **Low** | **Responses API**: `previous_response_id` drops `function_call` outputs from stored context. | (no fix PR yet) | [#43244](https://github.com/vllm-project/vllm/issues/43244) |

## 5. 稳定性与回归问题

| 严重程度 | 问题 | 修复 PR |
|----------|-------|--------|
| **高** | **LoRA 缩放 bug**：当张量已在设备上时原地执行 `lora_b *= scaling`，导致预缩放 LoRA 的权重计算错误。 | [#64473](https://github.com/vllm-project/vllm/pull/64473) |
| **高** | **xLAM 流式解析器**：工具调用参数重复，标记物泄露到内容中。 | [#51698](https://github.com/vllm-project/vllm/pull/51698) |
| **中** | **Qwen4-35B 工具调用循环**：多轮 agent 工作流中高/低 `reasoning_effort` 触发无限循环，`reasoning_tokens` 丢失。 | （暂无修复 PR） | [#72149](https://github.com/vllm-project/vllm/issues/72149) |
| **中** | **Qwen3.6-35B-A3B 结构化输出**：MoE 融合 PR 后，长 `json_schema` 输出中丢失项增多。 | （暂无修复 PR） | [#70127](https://github.com/vllm-project/vllm/issues/70127) |
| **中** | **批处理不变性回归**：`hy_v4_ihc_boundary` 内核忽略 `VLLM_BATCH_INVARIANT` 环境变量。 | [#72643](https://github.com/vllm-project/vllm/pull/72643) |
| **低** | **MRV2 预热**：异步输出在丢弃前未同步，配合 `--async-scheduling` 预热时可能产生竞态。 | [#77352](https://github.com/vllm-project/vllm/pull/77352) |
| **低** | **NIXL 边界情况**：外部 token 为零时清除远程 prefill 状态和空接收。 | [#76247](https://github.com/vllm-project/vllm/pull/76247) |
| **低** | **Responses API**：`previous_response_id` 导致存储上下文中的 `function_call` 输出丢失。 | （暂无修复 PR） | [#43244](https://github.com/vllm-project/vllm/issues/43244) |

## 6. What This Means for Application Developers

| Takeaway | Detail |
|----------|--------|
| **Deterministic inference is closer** | The batch invariance RFC (#27433) is the most-discussed item in the project. If you need reproducible outputs for agents or evaluation pipelines, monitor this track. |
| **Blackwell (RTX 50xx) support is maturing fast** | SM12x Fused-MoE backends are being rationalized (#71480), DeepGEMM gaps are being closed (#41063), and NVFP4 QSA keys (#77004) cut memory by ~44%. If you're on RTX 5090 or RTX PRO 6000, the next release should yield significant gains. |
| **DeepSeek-V4 / V4.1 support is now field-validated** | The 1M context run on 8× RTX PRO 6000 (#56700) provides a working configuration playbook — useful if you're deploying these models at scale. |
| **Watch for LoRA regressions if using pre-scaled adapters** | PR #64473 fixes an in-place scaling bug that silently corrupts weights when your LoRA tensors are already on the target device and dtype. Test your adapters after upgrading. |
| **Tool-calling with xLAM parsers needs re-validation** | PR #51698 fixes argument duplication in streaming mode. If you rely on xLAM tool parsers, ensure your streaming and non-streaming outputs are consistent post-fix. |
| **KV offloading is becoming zero-cost when idle** | The project is measuring and eliminating overhead for `OffloadingConnector` with no hits (#77160). This makes it safer to always enable tiered KV offload. |
| **gRPC sidecar loopback is now a first-class pattern** | `GrpcLlm` (#71356) lets `vllm-rs` act as a stateless frontend sidecar, which is relevant if you're building multi-tenant gateways or chaining vLLM instances. |

## 6. 对应用开发者的影响

| 要点 | 详情 |
|----------|--------|
| **确定性推理更近了** | 批处理不变性 RFC (#27433) 是本项目讨论度最高的内容。如果你需要 agent 或评估流水线输出一致，密切关注此追踪。 |
| **Blackwell (RTX 50xx) 支持快速成熟** | SM12x Fused-MoE 后端正在整合 (#71480)，DeepGEMM 缺口正在填补 (#41063)，NVFP4 QSA 密钥 (#77004) 减少约 44% 内存。如果你在用 RTX 5090 或 RTX PRO 6000，下一个版本应有显著收益。 |
| **DeepSeek-V4 / V4.1 支持已通过实战验证** | 在 8× RTX PRO 6000 上运行 1M 上下文 (#56700) 提供了可用的配置手册——如果你在大规模部署这些模型，此信息很有价值。 |
| **使用预缩放适配器时警惕 LoRA 回归** | PR #64473 修复了一个原地缩放 bug——当 LoRA 张量已在目标设备和 dtype 上时，静默破坏权重。升级后请重新测试你的适配器。 |
| **xLAM 解析器的工具调用需要重新验证** | PR #51698 修复了流式模式下的参数重复问题。如果你依赖 xLAM 工具解析器，请确保修复后流式和非流式输出保持一致。 |
| **KV 卸载在空闲时正趋向零开销** | 项目正在测量并消除无命中时 `OffloadingConnector` 的开销 (#77160)。这使得始终启用分层 KV 卸载更加安全。 |
| **gRPC sidecar 循环已成为一等公民模式** | `GrpcLlm` (#71356) 让 `vllm-rs` 作为无状态前端 sidecar 运行，如果你正在构建多租户网关或链接 vLLM 实例，这很实用。 |

Now I'll output the full translated document.
</think>


# vLLM 项目速报 — 2026-12-24

## 1. 今日要点

vLLM 社区当前高度聚焦于**生产级稳定性强化和 Blackwell 时代硬件支持**。最活跃的 RFC 围绕批处理不变性展开，以实现确定性推理 (#27433，114 条评论)，而 SM12x (RTX 5090 / RTX PRO 6000) MoE 内核整合 (#71480) 和 ViT CUDA Graph 加速 (#38175，75 条评论) 则反映了针对下一代多模态工作负载的优化努力。在稳定性方面，LoRA 权重缩放中的一个关键 bug (#64473) 和 xLAM 工具解析器参数重复 (#51698) 今天作为开放 PR 提交，同时还有针对 Qwen4 推理解析器循环 (#72149) 的修复。

---

## 2. 版本发布与破坏性变更

| 项目 | 详情 | 链接 |
|------|---------|------|
| **暂无新版本** | 过去 24 小时内无正式版本发布。 | — |

---

## 3. 新模型与硬件支持

| 类别 | 项目 | 备注 |
|----------|------|-------|
| **分词器** | 原生 Qwen4 分词器 | 目标是在 Qwen4 模型上消除 `--trust-remote-code` 的需求。 | [#72851](https://github.com/vllm-project/vllm/issues/72851) |
| **硬件** | SM12x (RTX 5090 / RTX PRO 6000) Fused-MoE 后端整合 | 正在梳理 6 条重叠的 MoE 后端路径；RTX 5080 原型实测节省 19.46 MiB（占池化 QSA 密钥存储的 43.75%）。 | [#71480](https://github.com/vllm-project/vllm/issues/71480) |
| **硬件** | DeepGEMM SM 12.x 内核覆盖 DeepSeek-V4-Flash | 已在消费级 Blackwell (RTX 50 / GB10) 上完成缺口分析。 | [#41063](https://github.com/vllm-project/vllm/issues/41063) |
| **实测报告** | DeepSeek-V4.1-Flash (769B, MXFP4) 在 8× RTX PRO 6000 上 | 1M 上下文已验证；完整避坑地图已记录。 | [#56700](https://github.com/vllm-project/vllm/issues/56700) |
| **量化** | SM12x 上池化 QSA 索引键的 NVFP4 支持 | 将每个键大小从 128 字节 (FP8) 降至 72 字节；可选启用。 | [#77004](https://github.com/vllm-project/vllm/pull/77004) |
| **功能** | `mm_device_do_normalize` GPU 端图像归一化 | 约 40 种架构已支持；将 resize/normalize 逻辑从 CPU API Server 迁移到 GPU 融合核。 | [#72871](https://github.com/vllm-project/vllm/issues/72871) |

---

## 4. 性能与优化

| 领域 | 描述 | 链接 |
|------|-------------|------|
| **批处理不变性** | RFC：实现批处理不变性执行以消除 LLM 推理中的非确定性（这是生产级可复现性的基础）。 | [#27433](https://github.com/vllm-project/vllm/issues/27433) |
| **ViT / 多模态** | RFC：多模态模型（Qwen3-VL、Kimi K2.5 等）的 ViT Full CUDA Graph 支持追踪。 | [#38175](https://github.com/vllm-project/vllm/issues/38175) |
| **注意力后端** | TurboQuant/HIGGS KV 缓存注意力后端跟进：FA3/4 扩展、混合注意力、MLA 支持进行中。 | [#40069](https://github.com/vllm-project/vllm/issues/40069) |
| **注意力后端** | Triton/eager 后端中每次调用都重新推导 K/V 缓存视图，造成性能浪费——已提交性能提案。 | [#64572](https://github.com/vllm-project/vllm/issues/64572) |
| **KV 卸载** | 目标：缓存未命中时 `OffloadingConnector` 零开销——持续追踪空闲开销。 | [#77160](https://github.com/vllm-project/vllm/issues/77160) |
| **KV 卸载** | 按分片大小选择规范化加载路径（CPU→GPU）。 | [#66510](https://github.com/vllm-project/vllm/pull/66510) |
| **KV 缓存协调器** | 跳过混合模型中相同孪生组的冗余 per-request 协调工作。 | [#77248](https://github.com/vllm-project/vllm/pull/77248) |
| **动态引擎** | RFC：热重载和计划内温启动，避免配置变更时完全重启引擎。 | [#73184](https://github.com/vllm-project/vllm/issues/73184) |
| **零 JIT** | 运行时零 JIT 编译——预热基础设施已就绪；DeepSeek V4 去 JIT 化进行中。 | [#49349](https://github.com/vllm-project/vllm/issues/49349) |

---

## 5. 稳定性与回归问题

| 严重程度 | 问题 | 修复 PR |
|----------|-------|--------|
| **高** | **LoRA 缩放 bug**：当张量已在设备上时原地执行 `lora_b *= scaling`，导致预缩放 LoRA 的权重计算错误。 | [#64473](https://github.com/vllm-project/vllm/pull/64473) |
| **高** | **xLAM 流式解析器**：工具调用参数重复，标记物泄露到内容中。 | [#51698](https://github.com/vllm-project/vllm/pull/51698) |
| **中** | **Qwen4-35B 工具调用循环**：多轮 agent 工作流中高/低 `reasoning_effort` 触发无限循环，`reasoning_tokens` 丢失。 | （暂无修复 PR） | [#72149](https://github.com/vllm-project/vllm/issues/72149) |
| **中** | **Qwen3.6-35B-A3B 结构化输出**：MoE 融合 PR 后，长 `json_schema` 输出中丢失项增多。 | （暂无修复 PR） | [#70127](https://github.com/vllm-project/vllm/issues/70127) |
| **中** | **批处理不变性回归**：`hy_v4_ihc_boundary` 内核忽略 `VLLM_BATCH_INVARIANT` 环境变量。 | [#72643](https://github.com/vllm-project/vllm/pull/72643) |
| **低** | **MRV2 预热**：异步输出在丢弃前未同步，配合 `--async-scheduling` 预热时可能产生竞态。 | [#77352](https://github.com/vllm-project/vllm/pull/77352) |
| **低** | **NIXL 边界情况**：外部 token 为零时清除远程 prefill 状态和空接收。 | [#76247](https://github.com/vllm-project/vllm/pull/76247) |
| **低** | **Responses API**：`previous_response_id` 导致存储上下文中的 `function_call` 输出丢失。 | （暂无修复 PR） | [#43244](https://github.com/vllm-project/vllm/issues/43244) |

---

## 6. 对应用开发者的影响

| 要点 | 详情 |
|----------|--------|
| **确定性推理更近了** | 批处理不变性 RFC (#27433) 是本项目讨论度最高的内容。如果你需要 agent 或评估流水线输出一致，密切关注此追踪。 |
| **Blackwell (RTX 50xx) 支持快速成熟** | SM12x Fused-MoE 后端正在整合 (#71480)，DeepGEMM 缺口正在填补 (#41063)，NVFP4 QSA 密钥 (#77004) 减少约 44% 内存。如果你在用 RTX 5090 或 RTX PRO 6000，下一个版本应有显著收益。 |
| **DeepSeek-V4 / V4.1 支持已通过实战验证** | 在 8× RTX PRO 6000 上运行 1M 上下文 (#56700) 提供了可用的配置手册——如果你在大规模部署这些模型，此信息很有价值。 |
| **使用预缩放适配器时警惕 LoRA 回归** | PR #64473 修复了一个原地缩放 bug——当 LoRA 张量已在目标设备和 dtype 上时，静默破坏权重。升级后请重新测试你的适配器。 |
| **xLAM 解析器的工具调用需要重新验证** | PR #51698 修复了流式模式下的参数重复问题。如果你依赖 xLAM 工具解析器，请确保修复后流式和非流式输出保持一致。 |
| **KV 卸载在空闲时正趋向零开销** | 项目正在测量并消除无命中时 `OffloadingConnector` 的开销 (#77160)。这使得始终启用分层 KV 卸载更加安全。 |
| **gRPC sidecar 循环已成为一等公民模式** | `GrpcLlm` (#71356) 让 `vllm-rs` 作为无状态前端 sidecar 运行，如果你正在构建多租户网关或链接 vLLM 实例，这很实用。 |

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

<think>The user wants me to translate the English technical digest into Simplified Chinese, maintaining all formatting, tables, code, links, etc. Let me translate this carefully, keeping the technical terminology accurate and using natural Chinese technical writing style.
</think>


# SGLang 每日简报 — 2026-12-24

## 1. 今日要点

SGLang 项目在扩散模型优化方面活动频繁，今日有三个 PR 落地，聚焦 Blackwell GPU 上的 KL VAE 解码器性能优化，涵盖 conv-bias 融合、分块 QKV 复制内核以及向量化分块混合（#61083、#61082、#61081）。与此同时，megakernel 外部提供商框架正通过多个关联 RFC PR 推进（#53207、#53208、#53209），并有新的 Ascend NPU 技能开发计划正在成形（#56267）。稳定性工作持续进行，CI 追踪显示 1 个 broken 测试和 19 个 flaky 测试，对标 957 个近期已修复的问题。

---

## 2. 版本发布与破坏性变更

- **暂无** — 过去 24 小时内无新版本 tag。

---

## 3. 新模型与硬件支持

| 项目 | 描述 | 链接 |
|------|------|------|
| **Ascend NPU 技能** | RFC 提案，旨在规范化 SGLang NPU 开发，包括草案 PR 和基线提交，目标硬件为 Ascend | [#56267](https://github.com/sgl-project/sglang/issues/56267) |
| **ViT Patch 限制** | 多模态请求新增按请求和 prefill batch 配置 patch 限制的功能，解决异构图像尺寸的显存核算问题 | [#31326](https://github.com/sgl-project/sglang/pull/31326) |
| **SANA-Sprint 0.6B（已关闭）** | 为 Sana Sprint 0.6B（原生地支持 1–4 步推理、1024px）提出的 SGLang-Diffusion 原生支持提案现已不活跃 | [#43671](https://github.com/sgl-project/sglang/issues/43671) |

---

## 4. 性能与优化

| PR | 范围 | 详情 |
|----|------|------|
| [#61083](https://github.com/sgl-project/sglang/pull/61083) | **Diffusion VAE** | 融合 KL VAE conv-bias 与 GroupNorm+SiLU；目标平台为 NVIDIA SM100+ 上的 FLUX.2、FLUX.1、Z-Image、SD3、MOSS-Image |
| [#61082](https://github.com/sgl-project/sglang/pull/61082) | **Diffusion Layout** | 为分块 QKV 连续复制提供位精确的 Triton 内核，支持 CUDA/Blackwell SM100 |
| [#61081](https://github.com/sgl-project/sglang/pull/61081) | **Diffusion VAE** | 向量化 KL VAE 中的分块重叠混合（Z-Image、FLUX.1/2、SD3），替换 Python `for` 循环 |
| [#61080](https://github.com/sgl-project/sglang/pull/61080) | **Diffusion Attention** | 通过 `DYNAMIC_CUDNN_SDPA` / `FLASHINFER_CUTE_DSL` 将带掩码的 varlen attention 路由至 cuDNN 和 FlashInfer 后端 |
| [#55489](https://github.com/sgl-project/sglang/pull/55489) | **NVIDIA GDN 投机解码** | CUDA verify conv、ReplaySSM 分块提交与 verify 融合，面向混合 GDN 模型（Qwen4-35B-A3B、ReplaySSM NEXTN）|
| [#54949](https://github.com/sgl-project/sglang/pull/54949) | **调度器** | prefill 分块共享 + 按类/年龄上限的最短 prefill 优先调度 |
| [#51166](https://github.com/sgl-project/sglang/pull/51166) | **PD 分离** | 当 sgl-router 路由到本地时，允许解码服务器本地处理短请求的 prefill，减少跨服务器 KV 传输 |
| [#43098](https://github.com/sgl-project/sglang/issues/43098) | **Agentic Cache** | 超级节点级 KV 缓存共享路线图（GPU 驻留 L1、主机驻留 L2），跨引擎共享 |
| [#60553](https://github.com/sgl-project/sglang/issues/60553) | **KV 传输** | 多轮/agentic 工作负载中 PD 分离架构下 KV 传输优化路线图，缩短关键路径延迟 |
| [#53207](https://github.com/sgl-project/sglang/pull/53207) + [#53209](https://github.com/sgl-project/sglang/pull/53209) | **Megakernel 框架** | 外部提供商安装/分发和 attention-DP cohort 快照；为 NVIDIA provider 规范扩展做准备 |

---

## 5. 稳定性与回归

**🔴 严重 — 启动时或请求处理中崩溃**

| 问题 | 描述 | 临时方案 / 修复 |
|-------|---------|------------------|
| [#60965](https://github.com/sgl-project/sglang/issues/60965) | FlashInfer + DCP size 2 + NGRAM 在 MLA 模型上因 query shape 错误崩溃 | 无临时方案；该组合未在启动时做校验 |
| [#60165](https://github.com/sgl-project/sglang/issues/60165) | `muse_glimmer 1.5` + DFLASH 在 TP2（SM120）上 CUDA graph 捕获时挂死，服务器始终不可用 | 暂时禁用 DFLASH 作为临时方案 |
| [#60841](https://github.com/sgl-project/sglang/issues/60841) | `_dcp_lse_combine_kernel` 从零权重空分块（`lse = -inf`）传播 NaN | 无公开临时方案 |
| [#56122](https://github.com/sgl-project/sglang/issues/56122) | GLM-5.3-Flash MTP + prefill CP 在 `cp_interleave_input_ids` 中崩溃，当 prompt pad 到更大 bucket 时 | 无公开临时方案 |

**🟠 高 — 正确性 / 行为缺陷**

| 问题 | 描述 | 链接 |
|-------|-------------|------|
| [#60581](https://github.com/sgl-project/sglang/issues/60581) | HiCache：`ignore_eos` 请求在已完成请求的 KV 仍向主机备份时被中止并报 OOM | [#60581](https://github.com/sgl-project/sglang/issues/60581) |
| [#60935](https://github.com/sgl-project/sglang/issues/60935) | HiCache HF3FS：页面被驱逐并重用后读操作可能命中另一 key 的页面 | [#60935](https://github.com/sgl-project/sglang/issues/60935) |
| [#60422](https://github.com/sgl-project/sglang/issues/60422) | LFM2 工具调用解析器当工具名或参数含连字符时返回空回复 | [#60422](https://github.com/sgl-project/sglang/issues/60422) |
| [#59832](https://github.com/sgl-project/sglang/issues/59832) | FA3 + fp8_e5m2 Triton 回退未考虑 split prefill/decode 后端 | [#59832](https://github.com/sgl-project/sglang/issues/59832) |
| [#52423](https://github.com/sgl-project/sglang/issues/52423) | `radix_eviction_policy=priority` 忽略 `--schedule-low-priority-values-first`，导致高优先级前缀被优先驱逐 | [#52423](https://github.com/sgl-project/sglang/issues/52423) |
| [#59733](https://github.com/sgl-project/sglang/issues/59733) | GPT-OSS + DCP size 2 on Triton：断言失败 "layer 0 writes window sub-pool swa, but attention backend bundled write ids for []" | [#59733](https://github.com/sgl-project/sglang/issues/59733) |
| [#59561](https://github.com/sgl-project/sglang/issues/59561) | Phi-3-mini-4k-instruct 在 MI300X 上使用 aiter attention 后端时输出不连贯文本（Triton 正常）| [#59561](https://github.com/sgl-project/sglang/issues/59561) |

**CI 状态**（追踪于 [#17050](https://github.com/sgl-project/sglang/issues/17050)）：截至 2026-12-24 02:03 UTC，1 个 broken 测试，19 个 flaky 测试，957 个近期已修复。

---

## 6. 对应用开发者的影响

1. **Blackwell 上的扩散模型Serving将显著提速** — 如果你在 SM100+ GPU 上运行 FLUX.1/2、Z-Image 或 SD3，#61083/#61081/#61080 中的 VAE 解码器优化应能降低图像生成延迟并提升吞吐量。请关注这些改动在下一版本中的合入。

2. **调度器中的 prefill 分块共享**（#54949）将通过跨请求复用 prefill 分块来改善混合长度工作负载的吞吐，减少冗余计算。

3. **在 Phi-3-mini 上使用 ROCm 请谨慎**（#59561）— 若在 MI300X 上使用 aiter attention，建议回退到 Triton 后端直至该 bug 修复。

4. **含连字符的工具调用解析存在缺陷**（#60422）— 若你的 agent 工具名或参数中包含连字符，LFM2 解析器会静默丢弃。请暂时使用下划线替代作为临时方案。

5. **DCP + FlashInfer + NGRAM 是不受支持的组合**（#60965）— 在 MLA 模型上避免此组合，直至启动时添加了校验。

6. **Rust server TLS 指标现已暴露**（#60895）— 若你使用 `--enable-ssl`，现在可以通过指标端点监控证书过期和重载情况。

7. **Slack 仍为私有**（#3929）— 外部贡献者无法加入 SGLang Slack；讨论请继续在 GitHub 上进行。

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

<think>The user wants me to translate this English technical report about llama.cpp into Simplified Chinese. Let me translate it carefully, following all the rules:

1. Output ONLY the translation, no preamble or explanation
2. Preserve the Markdown structure exactly
3. Keep URLs, code, numbers, dates, issue/PR references as-is
4. Keep project names, repository slugs, usernames in original form
5. Use natural technical Chinese register

Let me translate section by section:
</think>


# llama.cpp 每日简报 — 2026-12-24

---

## 1. 今日要点

今日提交了一批聚焦于 CUDA、Vulkan、WebGPU 和 OpenCL 后端的优化，重点降低编译开销并修复 Flash Attention 路径中的精度问题。一个重要的新 PR 为 NemoChonk MTP 引入了 draft-vocab 裁剪支持，同时 CUDA MoE 专家选择路径新增了对 40 专家模型的支持。多个关键正确性修复也已合并，包括 WebGPU 退出时设备清理以及 Android OpenCL 驱动兼容性修复。

---

## 2. 发布版本与破坏性变更

| Commit | 摘要 | 备注 |
|--------|---------|-------|
| [b13675](https://github.com/ggml-org/llama.cpp/commit/b13675) | Jinja: `string replace` 支持 `count` 参数 | 支持负数替换次数；新增精确长度预留。由 Claude Opus 5.6 联合贡献 |

**今日无新 release 标签。** 所有变更均回退至现有 master 分支。

---

## 3. 新模型与硬件支持

| PR/Commit | 描述 | 链接 |
|-----------|-------------|-------|
| [#35744](https://github.com/ggml-org/llama.cpp/pull/35744) | **NemoChonk MTP draft-vocab 裁剪支持** — 为独立 NemoChonk MTP draft GGUFs（`--spec-type draft-mtp`）添加可选的 `d2t` 裁剪 draft-vocabulary 支持。支持 262,144 token 的 Tekken 词表。 | [PR #35744](https://github.com/ggml-org/llama.cpp/pull/35744) |
| [#34803](https://github.com/ggml-org/llama.cpp/pull/34803) | **Ascend NPU 支持** — AscendC 内核构建支持及 GDN 算子实现，面向 Ascend 910B/310P，使 GDN 模型（如 Qwen3.5）可在华为 NPU 硬件上运行。 | [PR #34803](https://github.com/ggml-org/llama.cpp/pull/34803) |
| [#32588](https://github.com/ggml-org/llama.cpp/pull/32588) | **SenseNova Loop 支持** — SenseNova 团队官方贡献，为该模型架构添加一级支持。 | [PR #32588](https://github.com/ggml-org/llama.cpp/pull/32588) |
| [#35734](https://github.com/ggml-org/llama.cpp/pull/35734) | **CUDA MoE top-k 支持 40 专家** — 为 40 专家模型（非 2 的幂次）启用融合 CUDA MoE top-k 内核。解决 [#35711](https://github.com/ggml-org/llama.cpp/issues/35711) | [PR #35734](https://github.com/ggml-org/llama.cpp/pull/35734) |

---

## 4. 性能与优化

| Commit/PR | 领域 | 变更 | 影响 |
|-----------|------|--------|--------|
| [b13679](https://github.com/ggml-org/llama.cpp/commit/b13679) | **CUDA** | 裁剪未使用的 `ncols2` FA 实例化，针对非主流 head size | 降低 CUDA 编译时间；仅保留活跃的 DKQ 变体组合（head size 40–96 对应的 1、2、4、8 组合） |
| [b13680](https://github.com/ggml-org/llama.cpp/commit/b13680) | **Hexagon GDN** | F16 输出路径中 QF16 加法结果上的扩展乘法 | Qualcomm Hexagon 后端的 GDN 内核优化 |
| [b13681](https://github.com/ggml-org/llama.cpp/commit/b13681) | **DFlash** | 在 target device 上收集 DFlash target features | 投机解码优化——将 target feature 收集移至 GPU |
| [#35718](https://github.com/ggml-org/llama.cpp/commit/b13676) | **Vulkan** | 保留未使用的 FA shared arrays 16 字节对齐 | 修复 `coopmat` 加载/存储的未对齐问题；防止 FA 内核中的未定义行为 |
| [#35518](https://github.com/ggml-org/llama.cpp/pull/35518) | **MoE host-resident 优化** | 当 MoE experts 驻留于 host 时跳过启动 `mmap` 预取 | 降低 MoE 模型（CPU-offload 专家）的加载延迟 |
| [#35064](https://github.com/ggml-org/llama.cpp/pull/35064) | **WebGPU FA** | 在点积前对 Q 进行缩放以避免 f16 溢出 | 修复 NVIDIA L4 上 Flash Attention 的 NaN logits（在 Qwen2.5 1.5B 上观察到） |
| [#35549](https://github.com/ggml-org/llama.cpp/pull/35549) | **WebGPU** | 通过 `CopyBufferToBuffer` 实现 `cpy_tensor` 设备到设备拷贝 | 消除同 GPU 张量拷贝的 CPU 往返；对 wllama 多模态工作负载意义重大 |
| [#35727](https://github.com/ggml-org/llama.cpp/pull/35727) | **WebGPU GLU** | 原位分割 GLU 支持 | 修复 CI 中的 Dawn "Writable storage buffer binding aliasing" 中止 |
| [#35743](https://github.com/ggml-org/llama.cpp/pull/35743) | **RVV BF16** | 保留 RVV BF16 点积累加器尾部状态 | 修复 RISC-V Vector Extension 上 VLEN 256、长度 65 时的正确性问题 |

---

## 5. 稳定性与回归

**严重（当前存在的回归）：**

| Issue | 后端 | 描述 | 严重度 |
|-------|---------|-------------|----------|
| [#35701](https://github.com/ggml-org/llama.cpp/issues/35701) | **Vulkan RDNA2** | Codegen 导致 DFlash2 接受率骤降（75.4% → 65.2%，−16.7 tok/s），而无 draft 场景性能提升（+2.3–5.8%）。由 `codegen` 或 `graph_replay` 引入回归。影响 RX 6800 XT / RADV。 | **高** — 投机解码吞吐量显著下降 |
| [#28777](https://github.com/ggml-org/llama.cpp/issues/28777) | **Tensor-parallel** | DFlash2 + `--split-mode tensor` 在图分配阶段触发 `GGML_ASSERT`（位于 `ggml-backend-meta.cpp`）崩溃。使用 `--split-mode layer` 则正常。 | **高** — 阻断 TP + 投机解码组合 |
| [#30698](https://github.com/ggml-org/llama.cpp/issues/30698) | **HIP/ROCm** | Gemma 4 配合 `--mmproj` 和 MTP（`-md`）启动时因 `GGML_ASSERT(ubatch->embd_state)` 中止。AMD Radeon AI PRO R9700 + ROCm 10.1。 | **高** — 阻断 AMD 上多模态投机解码 |
| [#34760](https://github.com/ggml-org/llama.cpp/issues/34760) | **Vulkan RDNA3** | Flash Attention 在 masked KV cell V 为负时产生错误结果（1 fp16 ulp 误差）。影响 AMD RDNA3/RDNA3.5（0 × 负数 = −0 bug）。 | **中** — 数值正确性问题 |
| [#31509](https://github.com/ggml-org/llama.cpp/issues/31509) | **Vulkan** | AMD Radeon 680M（RADV REMBRANDT）上随机出现全 NaN logits。禁用整数点积后消失。 | **中** — 影响集成 AMD GPU |
| [#35219](https://github.com/ggml-org/llama.cpp/issues/35219) | **Vulkan** | Shader 在未检查 `storageBuffer8BitAccess` 的情况下使用 8 位存储，导致 Mesa Turnip / Adreno 6xx 上结果错误。 | **中** — 移动端 Vulkan 多数量化类型受影响 |

**近期已修复的问题：**

| Commit | 修复内容 |
|--------|-----|
| [b13677](https://github.com/ggml-org/llama.cpp/commit/b13677) | 修复旧版 Android 驱动上 OpenCL 启动崩溃 |
| [b13673](https://github.com/ggml-org/llama.cpp/commit/b13673) | WebGPU：此前仅第一个设备在退出时被销毁——现已为每个设备注册退出处理器 |
| [b13672](https://github.com/ggml-org/llama.cpp/commit/b13672) | WebGPU F32 MUL_MAT 精度：小 K 在 f32 而非 f16 中计算，避免相消误差 |
| [b13671](https://github:///llama.cpp/commit/b13671) | Server：mtmd embeddings 现直接使用 `llama_batch_ext`；在编码下一个前释放前一 batch |

---

## 6. 对应用开发者的意义

### 对于 LLM 网关 / 服务基础设施
- **MoE 模型运营商**：[#33248](https://github.com/ggml-org/llama.cpp/pull/33248) 中的 host 缓存 PR 正在成熟——在 GGUF 文件和 GPU 设备缓存之间新增 host RAM 层，将显著改善大型 MoE 模型的专家加载延迟。
- **投机解码**：设备端 DFlash target feature 收集（[b13681](https://github.com/ggml-org/llama.cpp/commit/b13681)）应能提升 draft 验证吞吐量；但 Vulkan RDNA2 回归（[#35701](https://github.com/ggml-org/llama.cpp/issues/35701)）意味着 AMD GPU 用户在问题解决前应避免在 DFlash 中使用 codegen。

### 对于边缘 / 移动端部署
- **Android OpenCL**：[b13677](https://github.com/ggml-org/llama.cpp/commit/b13677) 中的修复解决了旧版 Android 驱动的启动崩溃——如果之前因此回退版本，现在可以安全升级。
- **Adreno 6xx（Vulkan）**：当前版本由于未检查 `storageBuffer8BitAccess`（[#35219](https://github.com/ggml-org/llama.cpp/issues/35219)）会在大多数量化类型上产生错误结果。在此问题修复前，请避免在这些设备上使用 Vulkan 后端。

### 对于多 GPU / TP 工作负载
- **Tensor-parallel + DFlash**：[#28777](https://github.com/ggml-org/llama.cpp/issues/28777) 中的崩溃阻断了此组合。使用 `--split-mode layer` 作为临时方案。

### 对于工具调用 / Agent 流水线
- **Qwen3 工具解析**：语法自动解析器现已正确强制 `parallel_tool_calls=false`（[#35741](https://github.com/ggml-org/llama.cpp/pull/35741)），修复了之前允许多个调用而实际只应允许一个的正确性问题。使用严格工具 schema 的 Qwen3 应用将看到可靠性提升。

---

*简报数据来源：ggml-org/llama.cpp master 分支。数据窗口：2026-12-23 00:00 UTC → 2026-12-24 00:00 UTC。*

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

<think>The user wants me to translate the provided English technical report into Simplified Chinese. I need to translate the content while:

1. Outputting ONLY the translation, no preamble or explanation
2. Preserving the Markdown structure exactly
3. Keeping URLs, links, numbers, dates, code, technical identifiers verbatim
4. Using natural technical Chinese register
5. Not translating project names, repo slugs, usernames, version tags, file paths, API/config identifiers

Let me go through the document and translate it section by section.

The document is an "Ollama Digest" for a specific date. I need to translate the headings, tables, lists, and body text while maintaining the formatting.

Let me translate:

# Ollama Digest — 2026-12-24
→ # Ollama 动态速报 — 2026-12-24

## Today's Highlights
→ ## 今日要点

Then the paragraph:
"Ollama's development activity centers on three fronts: a **critical llama.cpp update** (#20866) landing RDNA2 prompt-speed fixes alongside the usual upstream merge, a **notable macOS/MLX PR sprint** resolving prefix-cache correctness and tokenizer normalization issues, and **ongoing stability work** targeting Flash Attention crashes on Blackwell (RTX 5060) and VRAM over-prediction bugs affecting hybrid architectures like Qwen3.5/3.8."
→ "Ollama 本次开发活动聚焦三条主线：一是 **llama.cpp 关键更新** (#20866)，合并上游代码的同时落地了 RDNA2 提示词加速修复；二是 **macOS/MLX PR 集中冲刺**，解决了前缀缓存正确性和分词器规范化问题；三是 **稳定性持续改进**，瞄准 Blackwell（RTX 5060）上 Flash Attention 崩溃以及影响 Qwen3.5/3.8 等混合架构的 VRAM 高估 bug。"
 
I'll continue translating the document, focusing on maintaining the Markdown structure and technical precision. The next section involves translating the "Releases & Breaking Changes" table, which contains detailed version information about the llama.cpp synchronization. I'll carefully map the English terms to their corresponding Chinese technical terminology, ensuring accurate representation of the technical details.

The llama.cpp synchronization update introduces significant performance improvements for AMD Windows users, particularly those with newer GPU generations. The Go test CI speedup is substantial, dramatically reducing test execution times across different platforms. The macOS MLX CI optimization provides more targeted testing, saving development time for CLI-focused changes. The Windows Go test suite expansion demonstrates a commitment to comprehensive platform support.

These updates reflect a focused approach to performance optimization, cross-platform compatibility, and development efficiency.

Emerging developments include support for innovative model architectures like Strands Decider v2 with Gemma 4 variants, improving MLX/Apple Silicon integration through prefix-cache and tokenizer fixes. These enhancements address nuanced technical challenges in model inference and computational efficiency.

Performance optimizations target critical areas like prompt throughput, with the RDNA2 fix promising substantial latency reduction for AMD Windows users. Memory and VRAM prediction challenges are being systematically addressed, indicating a proactive approach to computational resource management.

Speculative decoding introduces a new configuration variable offering more granular control over draft depth, enhancing model inference flexibility. The development team is actively addressing critical stability issues, with particular focus on CUDA crashes affecting the latest RTX GPU platforms.

Medium-severity challenges involve vision request handling, document processing limitations, and platform-specific encoding complexities. These nuanced technical hurdles underscore the intricate landscape of machine learning runtime environments.

The development team has successfully resolved several tool-calling parsing challenges, improving middleware robustness and fallback mechanisms for complex model interactions.
</think>


# Ollama 动态速报 — 2026-12-24

## 今日要点

Ollama 本次开发活动聚焦三条主线：一是 **llama.cpp 关键更新** (#20866)，合并上游代码的同时落地了 RDNA2 提示词加速修复；二是 **macOS/MLX PR 集中冲刺**，解决了前缀缓存正确性和分词器规范化问题；三是 **稳定性持续改进**，瞄准 Blackwell（RTX 5060）上 Flash Attention 崩溃以及影响 Qwen3.5/3.8 等混合架构的 VRAM 高估 bug。

---

## 发布与重大变更

| 项目 | 详情 |
|------|------|
| **llama.cpp 同步** | PR [#20866](https://github.com/ollama/ollama/pull/20866) 将 llama.cpp 从 `b13494` 升级至 `b13665`。包含 **RDNA2（AMD）Windows 驱动提示词处理速度的关键修复** —— 在 Windows 上使用 RX 7000 系列或更新 RDNA3/4 显卡的用户应能看到显著吞吐量提升。 |
| **Go 测试 CI 加速** | PR [#20730](https://github.com/ollama/ollama/pull/20730) 缩短 CI 耗时：macOS 从 15m 21s 降至 3m 52s；macOS race 从 13m 32s 降至 5m 31s；Windows 从 7m 11s 降至 3m 20s。功能无变化。 |
| **macOS MLX CI 选择性跳过** | PR [#20861](https://github.com/ollama/ollama/pull/20861) 当 PR 仅修改 agent/chat TUI/cmd/task 文件时，跳过独立的 MLX runner 测试，为纯 CLI 改动节省约 15 分钟 macOS CI 时间。 |
| **Windows 全量 Go 测试** | PR [#20864](https://github.com/ollama/ollama/pull/20864) 在 Windows CI 中扩展完整 Go 测试套件，提升该平台回归测试覆盖率。 |

*过去 24 小时内无新版本 tag 发布。*

---

## 新模型与硬件支持

| 类别 | 项目 | 说明 |
|----------|------|-------|
| **MLX Engine** | Issue [#20738](https://github.com/ollama/ollama/issues/20738) — 请求支持 **Strands Decider v2**（基于 Gemma 4，1B–31B checkpoint） | v1（Qwen3.5 2B）已在 library 中。v2 新增五个基于 Gemma-4 的 checkpoint，规格从 E2B 到 31B。 |
| **MMX/Apple Silicon** | PR [#20859](https://github.com/ollama/ollama/pull/20859) — 修复因果媒体边界跨越时的前缀缓存复用 | 防止视觉前缀的 KV 状态被错误复用于不同媒体类型，避免 MLX 上结构化输出出现分歧（如 Muse Glimmer 1.5）。 |
| **MLX 分词器** | PR [#20862](https://github.com/ollama/ollama/pull/20862) — 在提示词分段边界保持 Unicode NFC 归一化 | 修复当提示词将基字符与组合变音符号拆分时产生的分词分歧（例如 `cafe` + `\u0301 noir` 在 Qwen3-0.6B 上产生错误 token ID）。 |

---

## 性能与优化

| 领域 | 变更 | 影响 |
|------|--------|--------|
| **提示词吞吐** | llama.cpp RDNA2 修复 (#20866) | AMD Windows 上提示词处理延迟 **降低超过 50%**；影响所有在 RDNA2+ 上使用 ROCm 的模型。 |
| **内存** | Issue [#20818](https://github.com/ollama/ollama/issues/20818) — llama.cpp runner 配置不可访问；提示词缓存超出可用系统内存（CPU 模式，4B 模型，8K 上下文） | **回归问题**：默认设置下 CPU 推理可能 OOM。影响 Docker/Linux CPU 部署。 |
| **VRAM 预估** | Issue [#19463](https://github.com/ollama/ollama/issues/19463) — 混合（递归/SSM）模型的 KV 缓存被高估 **4–8 倍**，始终按 f16 计费，忽略 `OLLAMA_KV_CACHE_TYPE` | 导致 `keep_alive=-1` 的 runner 被提前驱逐。即使内存看似充足也会发生。影响 Qwen3.5/3.8 及 Qwen3-Next 类架构。尚无修复 PR。 |
| **投机解码** | PR [#20857](https://github.com/ollama/ollama/pull/20857) — 新增 `OLLAMA_DRAFT_NUM_PREDICT` 环境变量（默认 4，0 禁用） | 添加全局默认控制以调节 draft 深度，与其他 runner 环境变量风格一致。对应功能请求 [#20844](https://github.com/ollama/ollama/issues/20844)。 |

---

## 稳定性与回归问题

按运维严重程度排序：

| 严重度 | 问题 | 描述 | 修复状态 |
|----------|-------|-------------|------------|
| 🔴 **严重** | [#20655](https://github.com/ollama/ollama/issues/20655) | **RTX 5060 Laptop（Blackwell）** 上 `fattn-mma-f16.cuh` CUDA 崩溃；`OLLAMA_FLASH_ATTENTION=0` 无法可靠禁用 Flash Attention | 尚无修复 PR。`OLLAMA_FLASH_ATTENTION=0` 作为临时方案也不可靠。 |
| 🔴 **严重** | [#19463](https://github.com/ollama/ollama/issues/19463) | 混合模型的 KV 缓存被高估 4–8 倍，即使 `keep_alive=-1` 也会驱逐 runner | 尚无修复 PR。临时缓解：减少并发模型数量或禁用混合架构。 |
| 🟠 **高** | [#12362](https://github.com/ollama/ollama/issues/12362) | **云端模型**（`qwen3-coder:480b-cloud`）忽略 JSON reply schema；本地模型对应版本正常 | 尚无修复 PR。影响依赖云端变体结构化输出的用户。 |
| 🟠 **高** | [#20854](https://github.com/ollama/ollama/issues/20854) | Qwen4-Exp：整个回复被标记为推理内容；`</think>` 被当作特殊 token 处理，导致 `--hidethinking` 失效 | 尚无修复 PR。 |
| 🟠 **高** | [#20671](https://github.com/ollama/ollama/issues/20671) | **CWE-428** — Windows 自动启动路径未加引号，导致登录时弹出"您希望如何打开此文件"提示 | 尚无修复 PR。影响路径含空格的用户。 |
| 🟡 **中** | [#20858](https://github.com/ollama/ollama/issues/20858) | MLX 前缀缓存：从缓存前缀提供服务的视觉请求产生不同（更差）的结构化输出 | 修复 PR [#20859](https://github.com/ollama/ollama/pull/20859) 已合并。影响 Apple Silicon 上的 Muse Glimmer 1.5。 |
| 🟡 **中** | [#20767](https://github.com/ollama/ollama/issues/20767) | 桌面端：附件 `.docx` 文件发送为 `[Binary file]` —— 未提取 Word 内容 | 尚无修复 PR。 |
| 🟡 **中** | [#20773](https://github.com/ollama/ollama/issues/20773) | 桌面端：保存为 UTF-16 或 Windows-1252 的 `.txt`/`.csv` 发送为 `[Binary file]` | 尚无修复 PR。影响常见 Windows 生成文件。 |
| 🟢 **低** | [#20818](https://github.com/ollama/ollama/issues/20818) | llama.cpp runner 配置不可访问 + CPU 上提示词缓存 OOM | 尚无修复 PR。影响大上下文场景下的 CPU/Docker 用户。 |

**近期已修复的问题：**

- PR [#20855](https://github.com/ollama/ollama/pull/20855) — 重写 Muse Glimmer 工具调用解析器；修复参数中引用模型标签时工具调用失败的问题。
- PR [#20836](https://github.com/ollama/ollama/pull/20836) + [#20853](https://github.com/ollama/ollama/pull/20853) — 中间件现在为 `/v1/responses` 报告 `context_length_exceeded`（本地和云端均适用），替换原有泛型错误/null 码。
- PR [#15011](https://github.com/ollama/ollama/pull/15011) — Qwen3.5 工具调用 XML 解析失败时回退到内容字段。

---

## 对应用开发者的实际意义

### 可操作建议

1. **AMD Windows 用户** — 更新拉取最新版 llama.cpp `b13665`。在 RDNA2+ 上运行 ROCm 应能看到提示词处理显著加速。

2. **Apple Silicon / MLX** — 已合并的前缀缓存修复 (#20859) 和 NFC 分词器修复 (#20862) 改善了多轮对话和分段提示的正确性。如果视觉模型（尤其是 Muse Glimmer）出现结构化输出不一致，重启服务即可加载修复。

3. **RTX 5060 Laptop 用户** — 避免使用 `OLLAMA_FLASH_ATTENTION=1`（或接受崩溃）。Blackwell 支持若为关键需求，请关注 #20655 动态。

4. **混合架构注意事项** — 使用 Qwen3.5/3.8 或类似 SSM/递归模型且有多个并发会话时，需密切监控 VRAM。高估 bug 可能在内存看似充足时导致 runner 被意外驱逐。作为临时缓解，可降低 `OLLAMA_NUM_PARALLEL`。

5. **结构化输出** — 依赖 JSON schema 强制约束的云端模型用户 (#12362)，建议回退到本地 GGUF 变体，schema 保真度更可靠。

6. **上下文溢出处理** — `/v1/responses` 中间件改进 (#20836, #20853) 使客户端现在可以可靠地检测和处理 `context_length_exceeded`。如果基于 OpenAI 兼容端点构建长对话系统，retry 逻辑现在应能正常工作。

7. **文档** — Issue [#20843](https://github.com/ollama/ollama/issues/20843) 指出 CLI 文档薄弱；Modelfile DRAFT 路径文档也正在澄清 (#20856)。这些不会导致功能问题，但可能节省调试时间。

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

<think>The user wants me to translate the entire technical report from English to Simplified Chinese. I need to preserve all the Markdown structure, tables, formatting, and keep all technical identifiers (version numbers, issue numbers, URLs, code) in their original form. The translation should be in natural technical Chinese suitable for a Chinese developer newsletter.

Let me translate section by section carefully:

1. Title and date
2. Today's Highlights
3. Releases & Breaking Changes (table)
4. New Model & Hardware Support (table)
5. Performance & Optimization (table)
6. Stability & Regressions section with multiple tables and lists
7. What This Means for Application Developers (numbered list)

I need to ensure proper Chinese terminology:
- LiteLLM - keep as-is
- PyPI - keep as-is
- API - keep as-is
- SDK - keep as-is
- OpenAI - keep as-is
- Claude - keep as-is
- Claude Code - keep as-is
- Azure - keep as-is
- Bedrock - keep as-is
- Ollama - keep as-is
- Gemini - keep as-is
- LangSmith - keep as-is
- Literal AI - keep as-is
- Octen - keep as-is
- Redis - keep as-is
- ARN - keep as-is
- vLLM - keep as-is
- Trivy - keep as-is
- Kubernetes terms - keep as-is
- MCP - keep as-is
- OTel - keep as-is
- CUDA/ROCm/Metal - keep as-is
- Terraform - keep as-is
- Vertex AI - keep as-is
- Langfuse - keep as-is
- OpenTelemetry - translate conceptually or keep as-is

Let me translate this carefully maintaining the exact structure.
</think>


# LiteLLM 每日简报 — 2026-12-24

## 今日要点

发版列车持续推进，**v1.116.0-rc.1** 已发布，同时 **LTS** 版本更新至 **v1.108.35**，修复了成本核算、MCP 路由和部署管理中的多个回归问题。两个 P1 级缺陷仍处于开放状态：JSON 定义 provider 的工具透传回归（#48145）以及数据库波动时 spend 日志静默丢失（#61012）。社区在过去 24 小时内合并了 18 个 PR，涵盖 Ollama API 密钥认证、Azure Storage 冷启动延迟、Gemini 流式错误处理以及 Responses API 压缩原生路径。

---

## 发版与破坏性变更

| 版本 | 类型 | 备注 |
|---------|------|-------|
| [v1.116.0-rc.1](https://github.com/BerriAI/litellm/releases/tag/v1.116.0-rc.1) | RC | 候选发布；请使用 cosign 验证 |
| [v1.108.35](https://github.com/BerriAI/litellm/releases/tag/v1.108.35) | LTS | 最新 LTS 补丁；`ghcr.io/berriai/litellm:lts` 现已指向此版本 |
| [v1.108.34](https://github.com/BerriAI/litellm/releases/tag/v1.108.34) | LTS | 前一个 LTS；已被 1.108.35 取代 |

**今日未宣布重大 API/配置迁移。** 但使用 v1.114.0 的团队应立即升级——该版本的 PyPI wheel 未包含 Admin UI 包（`_experimental/out` 目录缺失），导致 `/ui` 返回 404（[#59341](https://github.com/BerriAI/litellm/issues/59341)）。

---

## 新模型与硬件支持

| 供应商 | 新增内容 | 备注 |
|----------|----------|-------|
| **Octen** | 搜索 provider（Web Search / Web Search Premier） | [#57472](https://github.com/BerriAI/litellm/pull/57472) — 成本从 cost map 中追踪 |
| **Ollama** | 凭证表单支持可选的 API Key | [#61007](https://github.com/BerriAI/litellm/pull/61007) — 启用 Ollama Cloud 及受密钥保护的自托管服务 |
| **Bedrock** | 调用模型字符串中的 ARN 路由 | [#51247](https://github.com/BerriAI/litellm/pull/51247) — 支持推理配置文件、预置模型、通过 ARN 访问的自定义模型 |
| **Responses API** | `litellm.compress()` 中的原生 `CallTypes.responses` / `CallTypes.aresponses` | [#60230](https://github.com/BerriAI/litellm/pull/60230) — OpenAI Agents SDK 历史互操作 |

今日无新增硬件后端（CUDA/ROCm/Metal）或量化格式。

---

## 性能与优化

| 领域 | 变更 | 影响 |
|------|--------|-------|
| **Azure Storage 冷启动** | 每个请求/轮次仅等待一次 30s 登录，而非每次读取都等待 | [#60743](https://github.com/BerriAI/litellm/pull/60743) — 消除了登录失败时 5 轮后约 150s 的卡顿 |
| **Gemini 流式错误** | 首个事件为错误时，停止记录客户端断开连接及预估 spend 行 | [#61274](https://github.com/BerriAI/litellm/pull/61274) — 消除了虚假的 $0.00 失败行 |
| **Literal AI 同步调用** | 异步上传不再阻塞同步 LiteLLM 调用 | [#61279](https://github.com/BerriAI/litellm/pull/61279) — 消除了慢速/恢复中的上传导致的最多 19s 卡顿 |
| **长上下文 / 12h 批处理缓存定价** | 部署设置统一缓存价格时保留继承的批处理费率 | [#61267](https://github.com/BerriAI/litellm/pull/61267) — 修复了 >272k token 提示词或 12h 缓存的低估费问题 |
| **LangSmith 批量导出** | 等待所有运行入队后再发送批次 | [#61290](https://github.com/BerriAI/litellm/pull/61290) — 消除了慢速机器上不稳定的测试失败 |

---

## 稳定性与回归

### 🔴 P1 — 严重（除非注明否则修复 PR 已存在）

| 问题 | 描述 | PR / 状态 |
|-------|-------------|-------------|
| [#48145](https://github.com/BerriAI/litellm/issues/48145) | JSON 定义的 openai-like provider 在模型不在 catalog 中时丢失 `tools`（v1.106 回归） | OPEN — 尚无修复 PR |
| [#61012](https://github.com/BerriAI/litellm/issues/61012) | 启用 `allow_requests_on_db_unavailable: true` 时，代理静默丢弃 spend 日志且就绪状态反复跳动 | OPEN — 尚无修复 PR |
| [#59341](https://github.com/BerriAI/litellm/issues/59341) | **v1.114.0 PyPI wheel 缺失 Admin UI** — `/ui` 返回 404 | CLOSED — 可能已在 1.108.35 中修复 |

### 🟠 P2 — 中等（除非注明否则修复 PR 已存在）

| 问题 | 描述 | PR / 状态 |
|-------|-------------|-------------|
| [#37031](https://github.com/BerriAI/litellm/issues/37031) | MCP 自动执行（`require_approval: "never"`）劫持 Claude Code 的客户端 `tool_use`，导致所有非 MCP 工具失效 | OPEN |
| [#60721](https://github.com/BerriAI/litellm/issues/60721) | 两台代理副本共享 Redis 时，`max_parallel_requests` 在未达限制时就返回 429（本地副本同步失步） | OPEN |
| [#44392](https://github.com/BerriAI/litellm/issues/44392) | 流式工具调用名称/id 仅从最后一个分片重建 — 部分 token 被丢弃 | OPEN |
| [#60554](https://github.com/BerriAI/litellm/issues/60554) | 上游 relay 返回虚假的 `input_tokens: 0` 覆盖有效计数 → spend 记录为 $0.00 | OPEN |
| [#60738](https://github.com/BerriAI/litellm/issues/60738) | 冷却机制在负载下将最后一个健康部署下线（如 vLLM 队列满时返回 503） | OPEN |
| [#60970](https://github.com/BerriAI/litellm/issues/60970) | `artifacts_enabled: false` 仍通过 `/mcp-rest/tools/list` 暴露内置 MCP 工具 | OPEN |
| [#60871](https://github.com/BerriAI/litellm/issues/60871) | `disabled_non_admin_personal_key_creation` 配合 `allowed_user_roles: ["proxy_admin"]` 将 proxy_admin 挡在 Playground 门外 | OPEN |
| [#60296](https://github.com/BerriAI/litellm/issues/60296) | Bedrock Claude Fable 5.1/5.2、Opus 5.6、Sonnet 5.6 的 `count_tokens` 返回 404（cost map 中无 `token_count_model`） | CLOSED |
| [#60742](https://github.com/BerriAI/litellm/issues/60742) | Azure Flex 对 GPT-6 Astra Responses 使用 Standard 费率（应为 Flex 费率，2×） | CLOSED |
| [#60746](https://github.com/BerriAI/litellm/issues/60746) | Bedrock Runtime 在 OpenAI 兼容模型上丢弃 `service_tier="ultrafast"` | CLOSED |
| [#60641](https://github.com/BerriAI/litellm/issues/60641) | 空的有序回退将 provider 的 401 掩盖为可重试的 429 | CLOSED |
| [#30081](https://github.com/BerriAI/litellm/issues/30081) | 部署的 `input_cost_per_token: 0` 在 model-cost-map 重载后被静默忽略 | CLOSED |
| [#14457](https://github.com/BerriAI/litellm/issues/14457) | 流式传输提前终止时 usage 数据丢失 — 计费缺口和配额追踪不完整 | CLOSED |

### 🟡 已关闭的重要事项

- **MCP tools/list 延迟**（[#50065](https://github.com/BerriAI/litellm/issues/50065)）— 遗留订阅监听器在 `notifications/initialized` 后出现 18–50s 阻塞 — 已在 v1.108.x 中修复。
- **安全事件**（[#24518](https://github.com/BerriAI/litellm/issues/24518)）— Trivy 供应链攻击已控制；所有受影响包已删除；当前版本安全。
- **JSON 日志性能**（[#40247](https://github.com/BerriAI/litellm/issues/40247)）— 修复了对未变更字符串的冗余密钥扫描。

---

## 对应用开发者的影响

1. **升级至 v1.108.35（LTS）或 v1.116.0-rc.1** — 如果你使用 `/ui`、长提示词的成本追踪或在 Redis 多副本部署。v1.114.0 中的 Admin UI 回归是内部工具的硬阻断。

2. **在多副本 Redis 部署中避免使用 `max_parallel_requests`** — 当前行为会在未达配置限制时就产生虚假 429。请关注 [#60721](https://github.com/BerriAI/litellm/issues/60721) 的修复进展。

3. **如果你使用 MCP 工具自动执行配合 Claude Code 或类似的智能体客户端**，当前行为会破坏同一请求中的非 MCP 工具。临时方案：将 `require_approval` 设为阻塞策略，或避免在同一请求中混用 MCP 工具引用和客户端 `tool_use` 调用（[#37031](https://github.com/BerriAI/litellm/issues/37031)）。

4. **如果你运行带有 ARN、推理配置文件或预置模型的 Bedrock 部署**，请测试你的调用路径 — ARN 路由支持现已在 [#51247](https://github.com/BerriAI/litellm/pull/51247) 中明确添加。

5. **Guardrail 用户**：Cisco AI Defense 扫描现已覆盖 Responses API 回复中自定义工具的输入（[#61213](https://github.com/BerriAI/litellm/pull/61213)）。

6. **流式响应的成本归属**：如果你依赖流式响应中的 `usage` 元数据进行计费，请在客户端断开前验证提供商是否发送了最终分片 — 否则 usage 数据将丢失（[#14457](https://github.com/BerriAI/litellm/issues/14457)）。

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

<think>The user wants me to translate an English technical digest about Unsloth into Simplified Chinese. I need to follow the rules provided:

1. Output ONLY the translation - no preamble, no explanation, no markdown fences
2. Preserve the Markdown structure exactly
3. Keep URLs, links, code spans, numbers, dates verbatim
4. Keep project names, repository slugs, usernames, version tags, file paths, API/config identifiers in original form
5. Use natural technical Chinese register

Let me translate section by section:

**Title:**
# Unsloth Digest — 2026-12-24
→
# Unsloth 技术速报 — 2026-12-24

**Section 1: Today's Highlights**
Unsloth v0.1.941-beta shipped with a major UI overhaul: native Git integration within chat, a new side panel for files and concurrent chats, and folder-based project organization. On the infrastructure side, pipeline parallelism for MoE fine-tuning over two GPUs is now stable with default settings, and significant multi-GPU acceleration landed for image generation workloads (MiniMax-H3-Image ~20% faster, Qwen-Image-2.1 ~30% faster on dual T4 setups). However, AMD ROCm users face escalating instability with Qwen4-35B-A3B across multiple GPU generations, with hanging, non-finite logits, and double-digit throughput regressions reported.

→
## 1. 今日要点

Unsloth v0.1.941-beta 带来了重大 UI 改版：聊天中直接集成 Git、新增侧边栏（文件管理、并行对话）、以及基于文件夹的项目组织。基础设施层面，MoE 模型双卡微调的流水线并行已默认启用且运行稳定，图像生成的多卡加速也显著落地（MiniMax-H3-Image 提速约 20%，Qwen-Image-2.1 双 T4 配置提速约 30%）。


不过 AMD ROCm 用户在 Qwen4-35B-A3B 上遇到了越来越严重的稳定性问题，涵盖多个 GPU 代际，出现了模型卡死、非有限值 logits 以及吞吐量两位数百分比的性能下降。

**Section 2: Releases & Breaking Changes**
The new beta release also includes significant improvements to multi-GPU training workflows. Pipeline parallelism for MoE fine-tuning across two GPUs is now stable and enabled by default, eliminating the need for manual configuration. Image generation workloads benefit from substantial multi-GPU acceleration, with MiniMax-H3-Image showing roughly 20% speed improvement and Qwen-Image-2.1 achieving approximately 30% faster processing on dual T4 configurations. However, stability concerns remain for AMD ROCm users running Qwen4-35B-A3B, where issues like GPU hangs, non-finite logits, and significant throughput degradation have been reported across multiple GPU generations.

On the breaking changes front, v0.1.941-beta appears to be primarily a UI update with Git-in-Chat functionality and a new activity panel for unified chat history. No major breaking changes have been documented for the CLI or Python packages, though the GGUF image/video models now gracefully fall back to disk-based loading when system RAM is insufficient rather than refusing to start or crashing with out-of-memory errors.

Pipeline parallelism for MoE fine-tuning has also been stabilized—previously requiring disabled gradient checkpointing and block compile while forcing 16-bit precision, but now functioning with default settings across Qwen3-MoE and Mixtral models.

New model and hardware support includes Qwen4-35B-A3B in GGUF format with Q6_K_XL and Q8 quantization on ROCm, though stability issues persist. AMD's latest RX 9060 XT uses the gfx1200 architecture with QLoRA functionality but crashes in fused kernels, while the Ryzen AI Max on Windows has resolved its image generation performance bottleneck.

RTX Spark on CUDA now supports Krea-2-Turbo INT8, and multi-GPU configurations with paired T4s handle MiniMax-H3-Image effectively. No major quantization format updates have been announced.

Performance improvements show MiniMax-H3-Image achieving roughly 21% speedup on dual T4 setups, cutting first picture generation from 57s down to 47s.

Qwen-Image-2.1 INT8 parallel generation hits approximately 31% faster on dual T4 cards, with 4-picture 1024×1024 batches completing in 73s instead of 50s. Ryzen AI Max on Windows no longer experiences the 1.8× performance penalty after downloads. Krea-2-Turbo INT8 on RTX Spark reduces picture generation from 20.8s to 16.5s while eliminating quality drift. AMD PyTorch Linux embedding operations see 2.6×–50× speedups by removing OpenBLAS dependency. MoE fine-tuning pipeline parallelism now functions reliably across multiple GPUs with default settings.

Several stability issues persist, particularly non-finite logits causing slot resets on ROCm R9700 and gfx1201 systems that completely break Qwen4-35B-A3B inference, and GPU hangs occurring on every run with R9700 using GGUF quantization.

Lower-priority crashes include llama.cpp assertion failures during vision model context rollback on gfx1100 with multi-GPU tensor splitting, a throughput regression of 18–22% on RX 7900 XTX/XT systems with the same model, slow decode performance on CUDA Windows setups, and illegal memory access errors in fused kernels on RDNA4 architecture.

The ROCm instability cluster spanning multiple GPU architectures suggests fundamental issues in Unsloth's llama.cpp fork's AMD backend, particularly around mixed-precision handling in Qwen4-family MoE and attention computations. For Studio/Desktop users, the v0.1.941-beta Git-in-Chat feature represents a significant workflow improvement for prompt engineering, allowing prompt history browsing without leaving the conversation interface.

On multi-GPU configurations like 2× T4, batch image generation with MiniMax-H3-Image and Qwen-Image-2.1 shows substantial performance gains—batching requests rather than processing images sequentially yields better throughput. For model serving deployments using Unsloth's llama.cpp fork, the current recommendation is to avoid Qwen4-35B-A3B on AMD ROCm until non-finite logit and hang issues are resolved, though the same model functions properly on NVIDIA CUDA. On ROCm gfx1100 systems, the 18-22% prompt processing regression appears to be an active performance issue rather than a configuration problem, so pinning to an older llama.cpp build may be necessary for throughput-sensitive applications. AMD Linux Studio users benefit from dramatically improved document search embedding speed (up to 50×) through PyTorch wheel fixes and simply need to update their installations. MoE fine-tuning workflows gain pipeline parallelism support over two GPUs with default settings enabled by setting `UNSLOTH_PARALLEL=pp=2` in their configs. For API or custom frontend integrations, the learned-memory cap remains hardcoded at 2 KB per scope, so applications relying on persistent persona memory should account for this constraint or watch for truncation events. MCP server imports no longer proactively contact remote servers before display, which reduces startup latency and minimizes unnecessary network requests.
</think>


# Unsloth 技术速报 — 2026-12-24

## 1. 今日要点

Unsloth v0.1.941-beta 带来了重大 UI 改版：聊天中直接集成 Git、新增侧边栏（文件管理、并行对话）以及基于文件夹的项目组织。基础设施层面，MoE 模型双卡微调的流水线并行已默认启用且运行稳定，图像生成的多卡加速也显著落地（MiniMax-H3-Image 提速约 20%，Qwen-Image-2.1 双 T4 配置提速约 30%）。然而，AMD ROCm 用户在 Qwen4-35B-A3B 上遇到了越来越严重的稳定性问题，涵盖多个 GPU 代际，出现了模型卡死、非有限值 logits 以及吞吐量两位数百分比的性能下降。

## 2. 版本发布与破坏性变更

| 版本 | 组件 | 摘要 | 链接 |
|---------|-----------|---------|------|
| **v0.1.941-beta** | Studio/Desktop | 聊天内集成 Git、全新侧边栏（文件、变更记录、并行对话）、统一聊天历史的 Activity 视图 | — |
| **v0.1.941-beta** | CLI/Python | 未发现破坏性变更 | — |

**值得关注的合并 PR：**
- **#25607** — GGUF 图像/视频模型在空闲内存不足时，现改为回退到磁盘加载，而非直接拒绝启动或触发 OOM 被杀。影响 MiniMax-H3 视频（~34 GiB RAM 需求在低内存系统上得到绕过）。
- **#25671** — MoE 微调的流水线并行（`UNSLOTH_PARALLEL=pp=2`）现已支持默认设置（梯度检查点、block compile、4-bit）。此前需要同时关闭 GC 和 block compile 并强制 16-bit 才能运行。

## 3. 新模型与硬件支持

| 模型 / 架构 | 后端 | 备注 |
|---------------------|---------|-------|
| Qwen4-35B-A3B（GGUF，Q6_K_XL，Q8） | **ROCm**（Radeon AI PRO R9700，gfx1201） | *见稳定性一节 — 目前不稳定* |
| Qwen4-35B-A3B | **ROCm**（RX 7900 XT/XTX，gfx1100） | *见稳定性一节 — 提示处理性能回退* |
| RX 9060 XT（gfx1200，RDNA4） | **ROCm** | QLoRA 功能正常但融合内核中崩溃；变通方案：使用 plain PyTorch/PEFT（关闭 SDPA 内核） |
| Ryzen AI Max（Strix Halo，gfx1151） | Windows | 图像生成性能问题已修复（下载后首次 1.8× 减速已消除） |
| RTX Spark | CUDA | Krea-2-Turbo INT8 质量和速度修正 |
| MiniMax-H3-Image | 多卡（2× T4，2× 16 GB） | 并行批量图像生成加速 |

**未宣布新的一阶量化格式。**

## 4. 性能与优化

### 已落地（合并的 PR）

| 优化 | 平台 | 指标 | 链接 |
|-------------|----------|--------|------|
| MiniMax-H3-Image 双 T4 多图处理 | CUDA（2× Tesla T4 16 GB） | 首图：57s → 47s（提速约 21%）；后续图片 1.21×–1.31× 加速 | [#25675](https://github.com/unslothai/unsloth/pull/25675) |
| Qwen-Image-2.1 双 T4 INT8 并行生成 | CUDA（2× Tesla T4 16 GB） | 4 张图（1024×1024，8 步）：73s → 50s（提速约 31%）；4 并发用户：74s → 62s | [#25676](https://github.com/unslothai/unsloth/pull/25676) |
| Ryzen AI Max Windows 图像性能 | Windows + Strix Halo | 下载后首次图像会话不再出现 1.8× 减速 | [#25674](https://github.com/unslothai/unsloth/pull/25674) |
| RTX Spark Krea-2-Turbo INT8 | CUDA（RTX Spark） | 单图：20.8s → 16.5s；与 16-bit 的质量漂移已消除 | [#25603](https://github.com/unslothai/unsloth/pull/25603) |
| AMD PyTorch Linux 文档搜索嵌入加速 | ROCm（AMD PyTorch wheel） | 提速 2.6×–50×（矩阵乘法不再回退到 OpenBLAS） | [#25654](https://github.com/unslothai/unsloth/pull/25654) |
| MoE 微调流水线并行 | 多卡（2× GPU） | 默认设置现已可用；支持 4-bit 训练 | [#25671](https://github.com/unslothai/unsloth/pull/25671) |

### 进行中（待合并的 PR）
- **#25654** — AMD PyTorch Linux 嵌入优化已在 review 中（见上；近期可能合并）
- **#25685** — 并行下载测试竞态条件修复（Backend CI）

## 5. 稳定性与回归问题

按严重程度和影响面排序：

| 严重度 | 问题 | 平台 | 影响 | 状态 | 链接 |
|----------|-------|----------|--------|--------|------|
| 🔴 **严重** | 非有限值 logits 导致 slot 重置 | ROCm（R9700，gfx1201） | Qwen4-35B-A3B 推理完全失败 | OPEN，14 条评论 | [#24619](https://github.com/unslothai/unsloth/issues/24619) |
| 🔴 **严重** | GPU 卡死 / 无响应 | ROCm（R9700，gfx1201） | Qwen4-35B-A3B GGUF（Q6_K_XL）在 Radeon AI PRO R9700 上每次运行必卡 | OPEN，4 条评论 | [#21520](https://github.com/unslothai/unsloth/issues/21520) |
| 🔴 **严重** | llama.cpp 崩溃（`GGML_ASSERT(bcj.nodes[i])`） | ROCm（gfx1100，2 卡 tensor split） | Vision（mtmd）图像解码在上下文回滚时崩溃 | OPEN，3 条评论 | [#24663](https://github.com/unslothai/unsloth/issues/24663) |
| 🟠 **高** | Qwen4-35B-A3B 提示处理性能回退 | ROCm（RX 7900 XTX/XT，gfx1100） | 吞吐量自 b13121-mix-3cb2ae4 以来下降 18–22% | OPEN，10 条评论 | [#23735](https://github.com/unslothai/unsloth/issues/23735) |
| 🟠 **高** | 解码速度慢 | CUDA（b13171，Windows，双 NVIDIA） | Qwen4-35B-A3B 解码性能下降 | OPEN，6 条评论 | [#23585](https://github.com/unslothai/unsloth/issues/23585) |
| 🟠 **高** | QLoRA HIP 非法内存访问 | ROCm（RX 9060 XT，gfx1200） | 3 个融合内核中失败；plain PyTorch/PEFT 可用 | OPEN，7 条评论 | [#18403](https://github.com/unslothai/unsloth/issues/18403) |
| 🟡 **中等** | Gemma 3 GGUF 导出聊天 token 损坏（MLX/CPU） | Apple MLX，CPU | `<start_of_turn>` 被存为普通 token；模型回复格式错误 | CLOSED，修复中 | [#24930](https://github.com/unslothai/unsloth/issues/24930) |
| 🟡 **中等** | 编译后模型忽略 `past_key_values` | CUDA（Qwen3.5，Gemma 3，Granite） | Logits 错误，无报错，手动 decode step 输出不正确 | CLOSED，修复中 | [#24844](https://github.com/unslothai/unsloth/issues/24844) |

**注：** ROCm 不稳定问题群（gfx1100、gfx1200、gfx1201）指向 Unsloth llama.cpp fork 的 ROCm 后端存在系统性问题，可能与 Qwen4 家族 MoE 和 attention 内核中的混合精度处理有关。今日数据中未发现对应的修复 PR。

## 6. 对应用开发者的影响

**如果你使用 Unsloth Studio/Desktop：**
- v0.1.941-beta 的 Git-in-Chat 功能对提示工程工作流有显著改进——现在可以在不离开对话的情况下提交和浏览历史记录。
- 在双卡配置（如 2× T4）下，MiniMax-H3-Image 和 Qwen-Image-2.1 的批量图像生成速度大幅提升——建议优先使用批量请求而非顺序单图调用。

**如果你通过 Unsloth 的 llama.cpp fork 提供模型服务：**
- **在 AMD ROCm 上暂勿使用 Qwen4-35B-A3B**，直到非有限值 logits 和卡死问题解决。同模型在 NVIDIA CUDA 上正常工作。
- 在 ROCm gfx1100（RDNA3）上，18–22% 的提示处理性能回退是当前活跃的回归问题，而非配置问题——如果吞吐量是关键指标，考虑降级到较旧的 llama.cpp 构建版本。
- AMD Linux + Unsloth Studio 用户，文档搜索嵌入速度已大幅改善（最高 50×），仅需更新即可，无需其他操作。

**如果你微调 MoE 模型：**
- 双卡流水线并行现已支持默认设置，不再需要关闭梯度检查点和 block compile。设置 `UNSLOTH_PARALLEL=pp=2` 并更新你的配置。

**如果你通过 API 或自定义前端集成：**
- learned-memory 上限仍硬编码为每个作用域 2 KB（[#24898](https://github.com/unslothai/unsloth/issues/24898)）——如果依赖持久化人设记忆，请规划截断处理方案。
- MCP server 导入不再在显示前主动联系服务器（[#25684](https://github.com/unslothai/unsloth/pull/25684)），改善了启动时间并减少了不必要的网络请求。

</details>

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*
# Hugging Face 热门模型周报 2026-12-28

> 数据来源: [Hugging Face Hub](https://huggingface.co/) | 共 30 个模型 | 生成时间: 2026-12-28 02:20 UTC

---

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to:

1. Translate all the English text to Simplified Chinese
2. Keep all markdown structure exactly the same
3. Keep URLs, project names, usernames, version tags, etc. in their original form
4. Use natural technical Chinese register
5. Output ONLY the translation without any preamble or markdown fences

Let me translate section by section:

Title: "Hugging Face Trending Models Digest" → "Hugging Face 趋势模型周报"

Date: Keep as is

Section 1: "Today's Highlights" → "今日要点"

Section 2: "Trending Models" → "趋势模型"

Subsection headers:
- "Language Models (LLMs, chat models, instruction-tuned)" → "语言模型（LLM、对话模型、指令微调）"
- "Multimodal & Generation (image, video, audio, text-to-X)" → "多模态与生成模型（图像、视频、音频、文生X）"
- "Specialized Models (code, math, medical, embeddings)" → "专业领域模型（代码、数学、医疗、嵌入）"
- "Fine-tunes & Quantizations (community fine-tunes, GGUF, AWQ)" → "微调与量化版本（社区微调、GGUF、AWQ）"

Section 3: "Ecosystem Signal" → "生态信号"

Section 4: "Worth Exploring" → "值得关注"

Let me translate the content now, keeping the technical terms and making it natural Chinese:

The summary section needs careful translation - it's a key part of each table row. Let me translate each one:

1. Qwen4-35B-A3B: "Qwen最新的MoE 35B模型，激活参数3B，兼具强大的多模态能力，Apache-2.0许可。本周凭借卓越的参数效率比和广泛的社区采用成为焦点。

DeepSeek-V4.1-Flash-1214在保持成本效益的同时提供了强大的视觉-语言性能。Neutrino-2采用循环架构支持扩展推理过程，特别适合复杂逻辑推理任务。NVIDIA的Nemotron-Labs-Cascade-3-30B-A3B作为企业级MoE模型具备多语言支持能力。LoyalAI/loyal-6gb的轻量化设计使其成为本地部署的理想选择。

LTX-2.5作为本周表现最出色的模型，在生产质量上处于行业领先地位。Muse-Glimmer-1.5-30B通过开源可访问性和多模态推理能力获得关注。Flux-3-image-klein-comfy在ComfyUI工作流中展现出对细节的精确把控。FLiTo利用高斯溅射和MLX优化实

现设备端3D资产生成。Ideogram-4.6-dev-Comfy在图像内文本渲染方面表现突出。Minimax-h3_Singularity_V3融合音频和视频合成能力。ZONOS3-Small以紧凑的3B参数设计支持多种模态交互。

ActionMeshV2将视频转换为4D内容，生成动态3D网格。Neutts-mini-1具备语音克隆和多语言文本转语音功能。针对诗歌任务的daughter-eim1提供细粒度的逐token语言分析。TinyASR针对嵌入式应用进行优化。Qwen4-35B-A3B-GGUF凭借超过4600万下载量成为最受欢迎的量化版本。AtomicChat的Qwen4-35B-A3B-Uncensored移除了安全限制以满足创意需求。ISTA-DASLab的GSQ和RCO量化技术以低内存占

用实现高质量输出。Muse-Glimmer-1.5-30B的GGUF版本让消费者硬件也能运行30B视觉模型。AtomicChat的Muse-Glimmer-1.5-30B-Uncensored采用imatrix校准提升输出质量。ISTA-DASLab采用混合精度优化在质量和效率间取得平衡。DeepSeek-V4.1-Flash-1214通过先进校准减少内存需求。NemoChonk-Nano-95B-A7B-Preview被量化后在消费级GPU上实现高效运行。NVIDIA的Llama.cpp优化方案使4B参数模型适合边缘部署。

本周数据显示几个关键变化正在重塑模型生态。Qwen4已成为开源权重模型的主流选择，三个变体在下载量上占据领先地位，其中五个版本覆盖基础模型、去审查版本和量化形态。

GGUF变体获得了大量采用（unsloth 4600万、AtomicChat 1900万），表明量化已从边缘需求演变为开源模型的主要分发形式。视频生成领域正在快速突破——LTX-2.5的17718个点赞创下本周最高互动量，Minimax singularity也获得739K下载量。尽管图像生成仍是主流应用场景，但视频生成正逐渐成为生成式AI的新前沿。

社区推动的"去审查"变体迅速扩展，AtomicChat等平台提供了大量选择，反映出对无过滤模型的持续需求。ISTA-DASLab采用GSQ和RCO等先进量化技术，显示出压缩方法的专业化趋势。值得关注的资源包括LTX-2.5等高互动模型。

Qwen4-35B-A3B-GGUF凭借4600万下载量成为最热门的量化版本，Unsloth的优化使其在本地部署中几乎无损。FLiTo则代表了3D资产生成的范式转变，其高斯溅射方法在Apple Silicon上表现出色。
</think>


Hugging Face 趋势模型周报

**日期：2025年12月28日**

---

### 1. 今日要点

Qwen4 系列模型本周在趋势榜单上占据主导地位，其中基础模型 **Qwen4-35B-A3B** 获得近12,000个点赞和超过567K次下载。视频生成领域持续升温，**Lightricks/LTX-2.5**（17,618个点赞）和 **DataifyResearch/Minimax-h3_Singularity_V3**（近740K次下载）便是明证。围绕 Qwen4 和 Muse-Glimmer 的社区量化工作同样引发巨大关注，部分 GGUF 变体的下载量甚至突破700万至4600万次。AtomicChat 推出的"无审查"变体持续涌现，标志着创意与研究应用对无过滤语言模型的需求正在增长。

---

### 2. 趋势模型

#### 🧠 语言模型（LLM、对话模型、指令微调）

| 模型 | 作者 | 点赞 | 下载 | 摘要 |
| :--- | :--- | ---: | ---: | :--- |
| [Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) | Qwen | 11,987 | 567,520 | Qwen 最新 MoE 模型，总参数量35B，激活参数3B，具备强大的多模态能力，采用 Apache-2.0 许可。凭借卓越的参数效率比和广泛的社区采用成为本周焦点。 |
| [deepseek-ai/DeepSeek-V4.1-Flash-1214](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214) | deepseek-ai | 5,332 | 235,891 | DeepSeek 优化版视觉语言模型，支持文本和图像输入的快速推理。凭借成本效益和强大的推理能力获得关注。 |
| [FermionResearch/Neutrino-2](https://huggingface.co/FermionResearch/Neutrino-2) | FermionResearch | 632 | 12,050 | 专注于推理的模型，采用循环架构支持扩展思考过程。其多步逻辑推理任务设计引人注目。 |
| [nvidia/Nemotron-Labs-Cascade-3-30B-A3B](https://huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B) | nvidia | 1,232 | 22,136 | NVIDIA 企业级 30B MoE 模型，针对多语言对话 AI 优化。 |
| [LoyalAI/loyal-6gb](https://huggingface.co/LoyalAI/loyal-6gb) | LoyalAI | 1,144 | 535,811 | 采用三值权重表示的6GB量化模型，追求极致效率。因本地部署能力和工具调用功能广受欢迎。 |

#### 🎨 多模态与生成模型（图像、视频、音频、文生X）

| 模型 | 作者 | 点赞 | 下载 | 摘要 |
| :--- | :--- | ---: | ---: | :--- |
| [Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5) | Lightricks | 17,618 | 3,776,294 | 单文件扩散模型，支持图生视频、文生视频和视频风格转换。本周表现最佳，点赞数领先，工业级生产质量。 |
| [meta-models/Muse-Glimmer-1.5-30B](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B) | meta-models | 2,194 | 83,905 | Meta 推出的视觉语言模型，专注于图像相关创意对话任务。因其多模态推理能力和开放可访问性受到关注。 |
| [black-forest-labs/flux-3-image-klein-comfy](https://huggingface.co/black-forest-labs/flux-3-image-klein-comfy) | black-forest-labs | 6,070 | 1,174,928 | 针对 ComfyUI 工作流优化的 Flux-3 变体，擅长图像生成和编辑。在数字艺术家中因精细控制能力而流行。 |
| [apple/FLiTo](https://huggingface.co/apple/FLiTo) | apple | 1,116 | 102,513 | Apple 的图生3D模型，采用高斯泼溅和 MLX 优化。专注于单图设备端3D资产生成。 |
| [ideogram-ai/Ideogram-4.6-dev-Comfy](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev-Comfy) | ideogram-ai | 1,903 | 613,972 | Ideogram 的图生图模型，针对 ComfyUI 集成优化。在生成图像中的文字渲染方面表现优异。 |
| [DataifyResearch/Minimax-h3_Singularity_V3](https://huggingface.co/DataifyResearch/Minimax-h3_Singularity_V3) | DataifyResearch | 507 | 739,053 | Minimax 视频生成模型，支持音视频合成和参考视频转换。 |
| [Zyphra/ZONOS3-Small](https://huggingface.co/Zyphra/ZONOS3-Small) | Zyphra | 277 | 91,850 | 任意模态到任意模态的多模态模型，支持文生音频。紧凑的3B参数设计，适合多用途设备端部署。 |
| [facebook/ActionMeshV2](https://huggingface.co/facebook/ActionMeshV2) | facebook | 381 | 2,868 | Meta 的视频转4D转换模型，可从视频输入生成动态3D网格。 |
| [neuphonic/neutts-mini-1](https://huggingface.co/neuphonic/neutts-mini-1) | neuphonic | 455 | 9,539 | 轻量级文本转语音模型，支持语音克隆和多语言，设备端推理优化。 |

#### 🔧 专业领域模型（代码、数学、医疗、嵌入）

| 模型 | 作者 | 点赞 | 下载 | 摘要 |
| :--- | :--- | ---: | ---: | :--- |
| [Sauers/daughter-eim1](https://huggingface.co/Sauers/daughter-eim1) | Sauers | 270 | 2,932 | 字符级诗歌模型，设计用于可解释性研究。因其细粒度的 token 级语言生成分析而独特。 |
| [TelegramMessenger/TinyASR](https://huggingface.co/TelegramMessenger/TinyASR) | TelegramMessenger | 652 | 0 | 超紧凑自动语音识别模型，面向嵌入式应用场景。 |

#### 📦 微调与量化版本（社区微调、GGUF、AWQ）

| 模型 | 作者 | 点赞 | 下载 | 摘要 |
| :--- | :--- | ---: | ---: | :--- |
| [unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) | unsloth | 4,952 | 46,486,217 | Unsloth 高优化版 Qwen4-35B GGUF 量化，下载量达4600万——本周下载量最高的模型。 |
| [AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF) | AtomicChat | 5,143 | 19,971,665 | 移除内容限制的 Qwen4 无审查版 GGUF，在创意写作和研究应用中广受欢迎。 |
| [ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF) | ISTA-DASLab | 2,883 | 7,684,527 | 采用 GSQ 和 RCO 技术的先进混合精度量化，以低内存占用保持高质量。 |
| [unsloth/Muse-Glimmer-1.5-30B-GGUF](https://huggingface.co/unsloth/Muse-Glimmer-1.5-30B-GGUF) | unsloth | 1,087 | 3,765,139 | Unsloth 对 Meta Muse-Glimmer 30B 视觉模型的 GGUF 转换，使消费级硬件运行成为可能。 |
| [AtomicChat/Muse-Glimmer-1.5-30B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Muse-Glimmer-1.5-30B-Uncensored-GGUF) | AtomicChat | 1,254 | 4,688,284 | 无审查视觉语言 GGUF 变体，采用 imatrix 校准提升输出质量。 |
| [ISTA-DASLab/Muse-Glimmer-1.5-30B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Muse-Glimmer-1.5-30B-GSQ-RCO-GGUF) | ISTA-DASLab | 601 | 1,166,392 | GSQ/RCO 量化版 Muse-Glimmer，混合精度优化平衡质量与效率。 |
| [ISTA-DASLab/DeepSeek-V4.1-Flash-1214-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/DeepSeek-V4.1-Flash-1214-GSQ-RCO-GGUF) | ISTA-DASLab | 361 | 2,319,254 | 采用先进校准技术的量化版 DeepSeek 视觉语言模型，降低内存需求。 |
| [ISTA-DASLab/NemoChonk-Nano-95B-A7B-Preview-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/NemoChonk-Nano-95B-A7B-Preview-GSQ-RCO-GGUF) | ISTA-DASLab | 306 | 528,057 | Mistral NemoChonk 量化版，可在消费级 GPU 上部署，保持强大多语言能力。 |
| [nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF](https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF) | nvidia | 468 | 122,439 | NVIDIA Llama.cpp 优化版 4B 参数模型，适合边缘部署和高效推理。 |

---

### 3. 生态信号

本周趋势数据显示模型生态正在发生几个决定性的转变。**Qwen4** 已崛起为开源权重模型的主导家族，三个变体在下载量上占据领先位置，共五个条目涵盖基础版、无审查版和量化形态。GGUF 变体的海量下载（unsloth 4600万，AtomicChat 1900万）表明量化不再是边缘需求——它已成为开源模型的主要消费模式。

**视频生成** 正经历明显的爆发时刻。LTX-2.5 的17,618个点赞代表了任何模型的最高互动量，而 Minimax singularity 模型尽管关注度较低，却展示了739K的下载量。图像转视频、视频转视频和音视频能力的融合，标志着生成式 AI 的前沿正从图像生成向视频生成演进。

社区驱动的"无审查"变体正在激增，尤其是来自 AtomicChat 的贡献，表明尽管存在许可模糊问题，市场对无过滤模型的需求依然旺盛。ISTA-DASLab 使用 GSQ/RCO 技术对头部模型进行系统化量化，显示出压缩方法正从标准 GPTQ/AWQ 方案向更先进的技术演进。

---

### 4. 值得关注

1. [**Lightricks/LTX-2.5**](https://huggingface.co/Lightricks/LTX-2.5) — 本周互动量最高的模型，代表了单文件扩散视频生成的当前最优水平。其在图生视频、文生视频和视频转视频任务上的多功能性，使其成为创意 AI 实践者的必备之选。

2. [**unsloth/Qwen4-35B-A3B-GGUF**](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) — 下载量达4600万，是当前最强的开源多模态模型之一的标准量化版本。Unsloth 的优化确保在大幅降低内存占用的同时几乎无损，适合本地部署。

3. [**apple/FLiTo**](https://huggingface.co/apple/FLiTo) — Apple 的高斯泼溅图生3D方法代表了与网格法完全不同的范式。其 MLX 优化使其成为在 Apple Silicon 上探索高效3D资产生成的研究者们的宝贵工具。

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*
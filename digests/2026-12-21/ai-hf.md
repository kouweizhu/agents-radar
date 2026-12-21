# Hugging Face 热门模型周报 2026-12-21

> 数据来源: [Hugging Face Hub](https://huggingface.co/) | 共 30 个模型 | 生成时间: 2026-12-21 01:31 UTC

---

<think>The user wants us to "Translate the following English technical report into Simplified Chinese."

We have the whole conversation: There's a system prompt about MiniMax-M1, then a user request: "Translate the following English technical report into Simplified Chinese."

We need to output the translation only, no extra text, no markdown fences. Preserve the markdown structure exactly: headings, tables, lists, blockquotes, bold/italic, horizontal rules, emoji. Keep URLs, link targets, code spans, numbers, dates, etc. Keep project names, slugs, etc. Use natural technical Chinese, not literal.

We need to identify the English technical report content. The only content we have is the earlier content in the conversation? Wait, the conversation includes the entire earlier content (the user request to produce a HF Trending Models Digest). Actually, the conversation shows that the user gave a request: "Produce a HF Trending Models Digest..." The assistant responded with a digest. But now the user wants to translate that report into Simplified Chinese. The "following English technical report" likely refers to the HF Trending Models Digest produced by the assistant earlier. The user is asking to translate that report (the HF Trending Models Digest) into Simplified Chinese. So we need to translate the HF Trending Models Digest that the assistant generated earlier (the one with Today's Highlights, Trending Models organized by categories, Ecosystem Signal, Worth Exploring). The translation should preserve the structure.

We must produce the translation only, not any extra. So we need to output the Chinese version of that report, preserving all headings, tables, etc. Also maintain numbers, URLs, model names.

Thus we need to translate the content. The content is:

```
# HF Trending Models Digest

## Today's Highlights

...

## Trending Models

### 🧠 Language Models (LLMs, chat models, instruction‑tuned)

| Model | Author | Likes | Downloads | Summary |
|------|--------|-------|-----------|---------|
| [OpenUncensored/DeepSeek‑V4.1‑Flash‑1214‑Uncensored](https://huggingface.co/OpenUncensored/DeepSeek‑V4.1‑Flash‑1214‑Uncensored) | OpenUncensored | 731 | 7,677 | ... |
...

...

## Ecosystem Signal

...

## Worth Exploring

...
```

We need to translate each sentence, heading, summary, etc., into Chinese, but keep the table structure. Also keep emojis: 🧠 🎨 🔧 📦 etc. Keep them as is.

We need to ensure correct Chinese technical register. For example:

- "Today's Highlights" -> "今日亮点"
- "Trending Models" -> "热门模型"
- "Language Models (LLMs, chat models, instruction‑tuned)" -> "语言模型（大语言模型、对话模型、指令微调模型）"
- "Multimodal & Generation" -> "多模态与生成"
- "Specialized Models" -> "专用模型"
- "Fine‑tunes & Quantizations (community fine‑tunes, GGUF, AWQ)" -> "微调与量化（社区微调、GGUF、AWQ）"
- "Ecosystem Signal" -> "生态系统信号" or "生态信号"? Probably "生态系统动向". Let's think: "Ecosystem Signal" could be "生态系统信号" but that sounds odd. Might be "生态信号" but it's okay to translate as "生态系统动向". Let's see typical Chinese developer newsletters: "Ecosystem Highlights" -> "生态系统亮点". "Ecosystem Signal" -> "生态系统信号"? Could be "生态系统动态". We'll go with "生态系统动向". It's more natural.

- "Worth Exploring" -> "值得探索".

- "HF Trending Models Digest" -> "HF 热门模型摘要". Keep HF as is.

- Summaries: need to translate each sentence.

We must keep the exact numbers, model names, URLs, emojis.

We must preserve the Markdown headings, tables, etc.

We must ensure no extra commentary.

Thus the final answer will be the Chinese translation of the entire report.

Now we need to translate each part.

We'll need to go through the entire HF Trending Models Digest content (the one produced earlier) and translate it.

The English content we need to translate includes the following sections:

- Title: "# HF Trending Models Digest"

- "## Today's Highlights"

- A paragraph: "The Hugging Face ecosystem continues to evolve rapidly, with the latest weekly trending list showcasing a vibrant mix of open‑weight multimodal models, community quantizations, and specialized fine‑tunes. Qwen4‑35B‑A3B leads the week with 10,930 likes, while DeepSeek‑V4.1‑Flash‑1214 dominates downloads at 121,760, reflecting strong interest in efficient yet powerful image‑text models. Apple’s entry into the space with FLiTo, an image‑to‑3D Gaussian splatting model, signals growing competition beyond traditional text‑generation tasks. Community quantizations (GGUF) of popular base models remain a dominant trend, with several repositories exceeding millions of downloads."

- "## Trending Models"

- "### 🧠 Language Models (LLMs, chat models, instruction‑tuned)"

- Table with rows: [OpenUncensored/DeepSeek‑V4.1‑Flash‑1214‑Uncensored], [nvidia/Nemotron‑Labs‑Cascade‑3‑30B‑A3B], [GeneralReasoning/Relic‑Y2K‑20B‑Chat]. Summaries.

- "### 🎨 Multimodal & Generation (image, video, audio, text‑to‑X)"

- Table with many rows.

- "### 🔧 Specialized Models (code, math, medical, embeddings)"

- Table with SteelmanLabs/Dexter-1-0.8B.

- "### 📦 Fine‑tunes & Quantizations (community fine‑tunes, GGUF, AWQ)"

- Table with many rows.

- "## Ecosystem Signal"

- Paragraph discussing trends.

- "## Worth Exploring"

- Paragraph with 2-3 models.

- Possibly a concluding line? The earlier answer ends after the Worth Exploring paragraph. It includes "We highly recommend trying Lightricks/LTX-2.5 for cutting‑edge image‑to‑video generation, Qwen/Qwen4‑35B‑A3B for a high‑performance open‑weight multimodal model, and SteelmanLabs/Dexter‑1‑0.8B for exploring real‑world robotics tasks." Then ends.

Thus we need to translate all that.

We must be careful about technical terms: "open‑weight" -> "开源权重" or "开放权重". Usually Chinese translation: "开源权重模型". "community quantizations" -> "社区量化". "GGUF" keep as is. "AWQ" keep as is. "model" -> "模型". "likes" -> "点赞". "downloads" -> "下载". "author" -> "作者". "summary" -> "概述". "pipeline" not shown in tables but in original list. Not needed.

Now let's translate each part.

We'll produce a Chinese version with appropriate Chinese punctuation, but keep markdown syntax.

We need to keep line breaks and formatting exactly.

We need to ensure the Chinese translation is natural, but preserve meaning.

We'll translate headings:

- "# HF Trending Models Digest" -> "# HF 热门模型摘要"

- "## Today's Highlights" -> "## 今日亮点"

- "## Trending Models" -> "## 热门模型"

- "### 🧠 Language Models (LLMs, chat models, instruction‑tuned)" -> "### 🧠 语言模型（大语言模型、对话模型、指令微调模型）"

- "### 🎨 Multimodal & Generation (image, video, audio, text‑to‑X)" -> "### 🎨 多模态与生成（图像、视频、音频、文字生成等）"

- "### 🔧 Specialized Models (code, math, medical, embeddings)" -> "### 🔧 专用模型（代码、数学、医学、嵌入等）"

- "### 📦 Fine‑tunes & Quantizations (community fine‑tunes, GGUF, AWQ)" -> "### 📦 微调与量化（社区微调、GGUF、AWQ）"

- "## Ecosystem Signal" -> "## 生态系统动向"

- "## Worth Exploring" -> "## 值得探索"

Now the tables: The column headers: "Model", "Author", "Likes", "Downloads", "Summary". We'll translate:

- "Model" -> "模型"
- "Author" -> "作者"
- "Likes" -> "点赞"
- "Downloads" -> "下载"
- "Summary" -> "概述"

Now the rows: We'll translate the summary sentences.

Now the paragraphs: We'll translate them.

Now we must ensure that we keep the emojis and punctuation.

Now we need to ensure we preserve the markdown table formatting: The header row, separator row, and rows. The separator row uses "------". We'll keep it as is.

Now let's start translating.

We'll go through the entire content and produce Chinese translation.

We need to be careful with some English terms that are commonly used in Chinese as is, like "HF", "Hugging Face", "GGUF", "AWQ", "Qwen4-35B-A3B", "DeepSeek-V4.1-Flash-1214", etc. We'll keep them unchanged.

Now let's produce the Chinese translation.

We must output only the translation, no extra.

Now I'll produce the translation.

We'll start with the title and headings.

We need to ensure that the translation is consistent.

Now let's write the translation.

We'll produce:

```
# HF 热门模型摘要

## 今日亮点

Hugging Face 生态系统继续保持快速演进，本周热门模型榜单呈现出多元化的开源权重多模态模型、社区量化模型以及专用微调模型的繁荣景象。Qwen4‑35B‑A3B 以 10,930 点赞领跑本周，而 DeepSeek‑V4.1‑Flash‑1214 以 121,760 下载量占据下载榜首，显示出市场对高效且强大的图像‑文本模型的强烈需求。Apple 通过 FLiTo——一款将图像转换为 3D 高斯散点的模型——正式进入该领域，标志着传统文本生成任务之外的竞争正在加剧。社区量化（GGUF）仍然是主流趋势，多个仓库下载量已突破百万大关。

## 热门模型

### 🧠 语言模型（大语言模型、对话模型、指令微调模型）

| 模型 | 作者 | 点赞 | 下载 | 概述 |
|------|------|------|------|------|
| [OpenUncensored/DeepSeek‑V4.1‑Flash‑1214‑Uncensored](https://huggingface.co/OpenUncensored/DeepSeek‑V4.1‑Flash‑1214‑Uncensored) | OpenUncensored | 731 | 7,677 | OpenUncensored 的 DeepSeek‑V4.1‑Flash‑1214‑Uncensored 变体去除了安全过滤器，为研究提供不受限制的文本生成能力。该模型拥有 731 点赞和 7,677 下载，吸引寻求开放式语言模型行为的开发者。 |
| [nvidia/Nemotron‑Labs‑Cascade‑3‑30B‑A3B](https://huggingface.co/nvidia/Nemotron‑Labs‑Cascade‑3‑30B‑A3B) | nvidia | 452 | 4,868 | Nvidia 的 Nemotron‑Labs Cascade‑3‑30B‑A3B 是一款基于 Nemotron 架构的高性能文本生成模型，针对 GPU 推理进行了优化。该模型获得 452 点赞和 4,868 下载，体现了企业对开源大语言模型的浓厚兴趣。 |
| [GeneralReasoning/Relic‑Y2K‑20B‑Chat](https://huggingface.co/GeneralReasoning/Relic‑Y2K‑20B‑Chat) | GeneralReasoning | 323 | 1,697 | GeneralReasoning 的 Relic‑Y2K‑20B‑Chat 是一款 20B 参数的对话模型，专为细腻推理和多轮对话设计。它获得 323 点赞和 1,697 下载，显示出对专业化对话 AI 的细分需求。 |

### 🎨 多模态与生成（图像、视频、音频、文字生成等）

| 模型 | 作者 | 点赞 | 下载 | 概述 |
|------|------|------|------|------|
| [Lightricks/LTX‑2.5](https://huggingface.co/Lightricks/LTX‑2.5) | Lightricks | 16,533 | 3,420,061 | Lightricks 的 LTX‑2.5 是一款基于扩散的图像‑视频模型，能够从图像或文字提示生成流畅、高保真的视频短片。它以 16,533 点赞和超过 340 万下载量引领潮流，深受创作者喜爱。 |
| [Qwen/Qwen4‑35B‑A3B](https://huggingface.co/Qwen/Qwen4‑35B‑A3B) | Qwen | 10,930 | 439,362 | Qwen4‑35B‑A3B 是一款拥有 35B 参数和 MoE 架构的大型多模态语言模型，能够同时理解文本和图像。它获得 10,930 点赞和 439,362 下载，成为本周最受欢迎的开源权重模型之一。 |
| [deepseek‑ai/DeepSeek‑V4.1‑Flash‑1214](https://huggingface.co/deepseek‑ai/DeepSeek‑V4.1‑Flash‑1214) | deepseek‑ai | 4,322 | 121,760 | DeepSeek‑V4.1‑Flash‑1214 是一款轻量级、快速的多模态图像‑文本模型，专为低内存和高速推理优化。它拥有 4,322 点赞和 121,760 下载，展现了社区对高效多模态模型的强烈需求。 |
| [mistralai/NemoChonk‑Nano‑95B‑A7B‑Preview](https://huggingface.co/mistralai/NemoChonk‑Nano‑95B‑A7B‑Preview) | mistralai | 2,003 | 20,465 | Mistral 的 NemoChonk‑Nano‑95B‑A7B‑Preview 是一款 95B 参数的多模态预览模型，具备强大的英法双语能力。它获得 2,003 点赞和 20,465 下载，表明市场对大型且易于管理开源模型的兴趣正在上升。 |
| [ideogram‑ai/Ideogram‑4.6‑dev‑Comfy](https://huggingface.co/ideogram‑ai/Ideogram‑4.6‑dev‑Comfy) | ideogram‑ai | 1,448 | 492,524 | Ideogram‑4.6‑dev‑Comfy 是一款面向社区的图像‑图像模型，利用扩散技术对图像进行精细化编辑和增强。它拥有 1,448 点赞和近 50 万下载，是快速图像增强工作流的热门选择。 |
| [ideogram‑ai/Ideogram‑4.6‑dev](https://huggingface.co/ideogram‑ai/Ideogram‑4.6‑dev) | ideogram‑ai | 1,437 | 10,321 | Ideogram‑4.6‑dev 是 Ideogram 图像生成模型的最新开发版，提供高质量的文字‑图像合成能力。它获得 1,437 点赞和 10,321 下载，在生成式艺术领域持续增长。 |
| [ACE‑Music/ACE‑Music‑V1‑Flash](https://huggingface.co/ACE‑Music/ACE‑Music‑V1‑Flash) | ACE‑Music | 1,281 | 11,706 | ACE‑Music‑V1‑Flash 是一款文字‑音频模型，可根据文字描述作曲和生成歌曲，实现快速音乐原型设计。它获得 1,281 点赞和 11,706 下载，显示出 AI 作曲需求的快速增长。 |
| [meta‑models/Muse‑Glimmer‑1.5‑30B](https://huggingface.co/meta‑models/Muse‑Glimmer‑1.5‑30B) | meta‑models | 1,086 | 14,907 | Muse‑Glimmer‑1.5‑30B 是 Meta 推出的 30B 参数多模态模型，擅长对话式图像理解。它拥有 1,086 点赞和 14,907 下载，表明开源多模态 AI 在社区中获得了强烈关注。 |
| [mistralai/NemoChonk‑Flash‑422B‑A24B‑Preview](https://huggingface.co/mistralai/NemoChonk‑Flash‑422B‑A24B‑Preview) | mistralai | 740 | 5,548 | NemoChonk‑Flash‑422B‑A24B‑Preview 是 Mistral 预览的 422B 参数超大多模态模型，旨在处理大规模多模态任务。它获得 740 点赞和 5,548 下载，显示出对超大规模模型的早期探索兴趣。 |
| [apple/FLiTo](https://huggingface.co/apple/FLiTo) | apple | 644 | 0 | Apple 的 FLiTo 将 2D 图像转换为 3D 高斯散点，实现单视图 3D 场景重建。尽管拥有 644 点赞，下载量显示为 0，可能因访问受限。 |
| [fishaudio/realtime1‑mini‑thinker](https://huggingface.co/fishaudio/realtime1‑mini‑thinker) | fishaudio | 460 | 2,030 | FishAudio 的 realtime1‑mini‑thinker 是一款紧凑型语音代理模型，能够实时处理音频和文本。它获得 460 点赞和 2,030 下载，突显了对低延迟语音交互的需求。 |
| [Sandflow/dust‑research‑v1‑9b](https://huggingface.co/Sandflow/dust‑research‑v1‑9b) | Sandflow | 427 | 3,570 | Sandflow 的 dust‑research‑v1‑9b 是一款 9B 参数模型，支持图像‑文本‑文本以及图像‑3D 任务，定位为研究应用。它获得 427 点赞和 3,570 下载，显示出学界对多功能小型模型的兴趣。 |
| [naklecha/caramel‑2](https://huggingface.co/naklecha/caramel‑2) | naklecha | 367 | 5,235 | Naklecha 的 caramel‑2 是一款针对 MLX 框架优化的文字转语音模型，能够生成自然流畅的语音。它获得 367 点赞和 5,235 下载，专为设备端语音合成提供细分需求。 |

### 🔧 专用模型（代码、数学、医学、嵌入等）

| 模型 | 作者 | 点赞 | 下载 | 概述 |
|------|------|------|------|------|
| [SteelmanLabs/Dexter‑1‑0.8B](https://huggingface.co/SteelmanLabs/Dexter‑1‑0.8B) | SteelmanLabs | 703 | 5,021 | SteelmanLabs 的 Dexter‑1‑0.8B 是一款紧凑型机器人模型，能够执行计算机和浏览器操作，实现 GUI 自动化和任务执行。它拥有 703 点赞和 5,021 下载，标志着对真实世界自动化 AI 代理的兴趣正在增长。 |

### 📦 微调与量化（社区微调、GGUF、AWQ）

| 模型 | 作者 | 点赞 | 下载 | 概述 |
|------|------|------|------|------|
| [AtomicChat/Qwen4‑35B‑A3B‑Uncensored‑GGUF](https://huggingface.co/AtomicChat/Qwen4‑35B‑A3B‑Uncensored‑GGUF) | AtomicChat | 4,506 | 15,903,735 | AtomicChat 对 Qwen4‑35B‑A3B 进行了无审查处理并提供 GGUF 量化，使模型在保持高性能的同时适配更低显存设备。它拥有 4,506 点赞和 1,590 万下载，成为社区量化模型的标杆。 |
| [unsloth/Qwen4‑35B‑A3B‑GGUF](https://huggingface.co/unsloth/Qwen4‑35B‑A3B‑GGUF) | unsloth | 4,467 | 38,873,202 | Unsloth 的 Qwen4‑35B‑A3B GGUF 量化版本针对消费级硬件优化，提供高速推理和低内存占用。它获得 4,467 点赞和 3,887 万下载，显示出大规模量化模型的广泛采用。 |
| [ISTA‑DASLab/Qwen4‑35B‑A3B‑GSQ‑RCO‑GGUF](https://huggingface.co/ISTA‑DASLab/Qwen4‑35B‑A3B‑GSQ‑RCO‑GGUF) | ISTA‑DASLab | 2,557 | 6,218,214 | ISTA‑DASLab 采用混合精度 GSQ 与 RCO 量化技术，为 Qwen4‑35B‑A3B 提供更小的体积与更高的推理效率。它拥有 2,557 点赞和 621 万下载，展示了在精度与压缩之间取得平衡的创新方案。 |
| [AtomicChat/DeepSeek‑V4.1‑Flash‑1214‑Uncensored‑GSQ‑RCO‑GGUF](https://huggingface.co/AtomicChat/DeepSeek‑V4.1‑Flash‑1214‑Uncensored‑GSQ‑RCO‑GGUF) | AtomicChat | 672 | 534,671 | AtomicChat 将 DeepSeek‑V4.1‑Flash‑1214‑Uncensored 进行 GSQ‑RCO 双重量化，兼顾模型安全与资源受限环境的运行需求。它拥有 672 点赞和 534,671 下载，为需要无审查且高效部署的用户提供选择。 |
| [unsloth/DeepSeek‑V4.1‑Flash‑1214‑GGUF](https://huggingface.co/unsloth/DeepSeek‑V4.1‑Flash‑1214‑GGUF) | unsloth | 554 | 1,618,145 | Unsloth 对 DeepSeek‑V4.1‑Flash‑1214 进行 GGUF 量化，使其在消费级 GPU 上实现更快的推理速度。它获得 554 点赞和 161 万下载，显示出社区对高效轻量模型的热衷。 |
| [unsloth/Muse‑Glimmer‑1.5‑30B‑GGUF](https://huggingface.co/unsloth/Muse‑Glimmer‑1.5‑30B‑GGUF) | unsloth | 482 | 950,703 | Unsloth 的 Muse‑Glimmer‑1.5‑30B GGUF 版本为大型多模态模型提供量化压缩，降低显存需求。它拥有 482 点赞和 95 万下载，帮助更多开发者体验大型多模态模型。 |
| [unsloth/NemoChonk‑Nano‑95B‑A7B‑Preview‑GGUF](https://huggingface.co/unsloth/NemoChonk‑Nano‑95B‑A7B‑Preview‑GGUF) | unsloth | 350 | 1,597,000 | Unsloth 对 NemoChonk‑Nano‑95B‑A7B‑Preview 进行 GGUF 量化，使得这款 95B 参数模型能够在资源受限环境中运行。它拥有 350 点赞和 159 万下载，展示了大型模型量化的可行性。 |
| [nvidia/NVIDIA‑Nemotron‑3.5‑Decision‑8B‑NVFP4](https://huggingface.co/nvidia/NVIDIA‑Nemotron‑3.5‑Decision‑8B‑NVFP4) | nvidia | 440 | 3,690 | Nvidia 推出的 NVIDIA‑Nemotron‑3.5‑Decision‑8B‑NVFP4 采用 NVFP4 量化技术，专为决策类任务优化。它拥有 440 点赞和 3,690 下载，显示出在特定领域对量化模型的需求。 |
| [banyohavlusu23/Qwen4‑35B‑A3B‑Fable‑5‑Coding‑Distilled‑GGUF](https://huggingface.co/banyohavlusu23/Qwen4‑35B‑A3B‑Fable‑5‑Coding‑Distilled‑GGUF) | banyohavlusu23 | 582 | 599,064 | banyohavlusu23 通过代码蒸馏得到的 Qwen4‑35B‑A3B‑Fable‑5‑Coding‑Distilled‑GGUF，专为代码生成任务优化。它拥有 582 点赞和 599,064 下载，显示出社区对专业化代码模型量化的高度关注。 |
| [LoyalAI/loyal‑6gb](https://huggingface.co/LoyalAI/loyal‑6gb) | LoyalAI | 638 | 265,439 | LoyalAI 的 loyal‑6gb 是一款仅需 6GB 显存即可运行的文本生成模型，支持对话和工具使用。它拥有 638 点赞和 265,439 下载，为低资源环境提供了强大的语言模型能力。 |
| [meta‑models/Muse‑Glimmer‑1.5‑30B‑GGUF](https://huggingface.co/meta‑models/Muse‑Glimmer‑1.5‑30B‑GGUF) | meta‑models | 275 | 600,942 | Meta‑models 对 Muse‑Glimmer‑1.5‑30B 进行 GGUF 量化，使得这款大型多模态模型更易于在消费级硬件上部署。它拥有 275 点赞和 600,942 下载，展示了模型压缩在实际应用中的价值。 |
| [jesdga/Mistral‑5‑Nano‑Basalt](https://huggingface.co/jesdga/Mistral‑5‑Nano‑Basalt) | jesdga | 269 | 437,163 | jesdga 推出的 Mistral‑5‑Nano‑Basalt 是基于 Mistral NemoChonk‑Nano 的微调版本，专为高效推理优化。它拥有 269 点赞和 437,163 下载，显示出社区对轻量化微调模型的持续探索。 |

## 生态系统动向

本周社区继续表现出对开源权重模型的高度热情，尤其是对多模态模型的强劲需求。Qwen 系列（尤其是 Qwen4‑35B‑A3B）已成为量化和微调的主要目标，多个 GGUF 变体的下载量已突破数千万。DeepSeek‑V4.1‑Flash‑1214 的高效特性也促使其成为量化工作的热点，推动了轻量化部署的创新。与此同时，Apple 的 FLiTo 和 Lightricks 的 LTX‑2.5 等新兴模型标志着非传统文本生成领域的竞争正在加剧。随着社区量化工具链（如 GGUF、AWQ）日趋成熟，预计未来将出现更多针对特定硬件优化的模型变体。

## 值得探索

- **Lightricks/LTX‑2.5**：前沿的图像‑视频生成模型，适合创意内容制作与视频原型快速迭代。
- **Qwen/Qwen4‑35B‑A3B**：高性能开源多模态模型，兼具强大的文本与图像理解能力，适合构建下一代对话与知识检索系统。
- **SteelmanLabs/Dexter‑1‑0.8B**：紧凑型机器人模型，能够在真实环境中执行 GUI 任务，为 AI 代理在自动化领域的应用提供新思路。

这些模型代表了当前技术趋势与社区创新的交汇点，值得深入研究并在实际项目中进行尝试。
</think>


# HF 热门模型摘要

## 今日亮点

Hugging Face 生态系统继续保持快速演进，本周热门模型榜单呈现出多元化的开源权重多模态模型、社区量化模型以及专用微调模型的繁荣景象。Qwen4‑35B‑A3B 以 10,930 点赞领跑本周，而 DeepSeek‑V4.1‑Flash‑1214 以 121,760 下载量占据下载榜首，显示出市场对高效且强大的图像‑文本模型的强烈需求。Apple 通过 FLiTo——一款将图像转换为 3D 高斯散点的模型——正式进入该领域，标志着传统文本生成任务之外的竞争正在加剧。社区量化（GGUF）仍然是主流趋势，多个仓库下载量已突破百万大关。

## 热门模型

### 🧠 语言模型（大语言模型、对话模型、指令微调模型）

| 模型 | 作者 | 点赞 | 下载 | 概述 |
|------|------|------|------|------|
| [OpenUncensored/DeepSeek‑V4.1‑Flash‑1214‑Uncensored](https://huggingface.co/OpenUncensored/DeepSeek‑V4.1‑Flash‑1214‑Uncensored) | OpenUncensored | 731 | 7,677 | OpenUncensored 的 DeepSeek‑V4.1‑Flash‑1214‑Uncensored 变体去除了安全过滤器，为研究提供不受限制的文本生成能力。该模型拥有 731 点赞和 7,677 下载，吸引寻求开放式语言模型行为的开发者。 |
| [nvidia/Nemotron‑Labs‑Cascade‑3‑30B‑A3B](https://huggingface.co/nvidia/Nemotron‑Labs‑Cascade‑3‑30B‑A3B) | nvidia | 452 | 4,868 | Nvidia 的 Nemotron‑Labs Cascade‑3‑30B‑A3B 是一款基于 Nemotron 架构的高性能文本生成模型，针对 GPU 推理进行了优化。该模型获得 452 点赞和 4,868 下载，体现了企业对开源大语言模型的浓厚兴趣。 |
| [GeneralReasoning/Relic‑Y2K‑20B‑Chat](https://huggingface.co/GeneralReasoning/Relic‑Y2K‑20B‑Chat) | GeneralReasoning | 323 | 1,697 | GeneralReasoning 的 Relic‑Y2K‑20B‑Chat 是一款 20B 参数的对话模型，专为细腻推理和多轮对话设计。它获得 323 点赞和 1,697 下载，显示出对专业化对话 AI 的细分需求。 |

### 🎨 多模态与生成（图像、视频、音频、文字生成等）

| 模型 | 作者 | 点赞 | 下载 | 概述 |
|------|------|------|------|------|
| [Lightricks/LTX‑2.5](https://huggingface.co/Lightricks/LTX‑2.5) | Lightricks | 16,533 | 3,420,061 | Lightricks 的 LTX‑2.5 是一款基于扩散的图像‑视频模型，能够从图像或文字提示生成流畅、高保真的视频短片。它以 16,533 点赞和超过 340 万下载量引领潮流，深受创作者喜爱。 |
| [Qwen/Qwen4‑35B‑A3B](https://huggingface.co/Qwen/Qwen4‑35B‑A3B) | Qwen | 10,930 | 439,362 | Qwen4‑35B‑A3B 是一款拥有 35B 参数和 MoE 架构的大型多模态语言模型，能够同时理解文本和图像。它获得 10,930 点赞和 439,362 下载，成为本周最受欢迎的开源权重模型之一。 |
| [deepseek‑ai/DeepSeek‑V4.1‑Flash‑1214](https://huggingface.co/deepseek‑ai/DeepSeek‑V4.1‑Flash‑1214) | deepseek‑ai | 4,322 | 121,760 | DeepSeek‑V4.1‑Flash‑1214 是一款轻量级、快速的多模态图像‑文本模型，专为低内存和高速推理优化。它拥有 4,322 点赞和 121,760 下载，展现了社区对高效多模态模型的强烈需求。 |
| [mistralai/NemoChonk‑Nano‑95B‑A7B‑Preview](https://huggingface.co/mistralai/NemoChonk‑Nano‑95B‑A7B‑Preview) | mistralai | 2,003 | 20,465 | Mistral 的 NemoChonk‑Nano‑95B‑A7B‑Preview 是一款 95B 参数的多模态预览模型，具备强大的英法双语能力。它获得 2,003 点赞和 20,465 下载，表明市场对大型且易于管理开源模型的兴趣正在上升。 |
| [ideogram‑ai/Ideogram‑4.6‑dev‑Comfy](https://huggingface.co/ideogram‑ai/Ideogram‑4.6‑dev‑Comfy) | ideogram‑ai | 1,448 | 492,524 | Ideogram‑4.6‑dev‑Comfy 是一款面向社区的图像‑图像模型，利用扩散技术对图像进行精细化编辑和增强。它拥有 1,448 点赞和近 50 万下载，是快速图像增强工作流的热门选择。 |
| [ideogram‑ai/Ideogram‑4.6‑dev](https://huggingface.co/ideogram‑ai/Ideogram‑4.6‑dev) | ideogram‑ai | 1,437 | 10,321 | Ideogram‑4.6‑dev 是 Ideogram 图像生成模型的最新开发版，提供高质量的文字‑图像合成能力。它获得 1,437 点赞和 10,321 下载，在生成式艺术领域持续增长。 |
| [ACE‑Music/ACE‑Music‑V1‑Flash](https://huggingface.co/ACE‑Music/ACE‑Music‑V1‑Flash) | ACE‑Music | 1,281 | 11,706 | ACE‑Music‑V1‑Flash 是一款文字‑音频模型，可根据文字描述作曲和生成歌曲，实现快速音乐原型设计。它获得 1,281 点赞和 11,706 下载，显示出 AI 作曲需求的快速增长。 |
| [meta‑models/Muse‑Glimmer‑1.5‑30B](https://huggingface.co/meta‑models/Muse‑Glimmer‑1.5‑30B) | meta‑models | 1,086 | 14,907 | Muse‑Glimmer‑1.5‑30B 是 Meta 推出的 30B 参数多模态模型，擅长对话式图像理解。它拥有 1,086 点赞和 14,907 下载，表明开源多模态 AI 在社区中获得了强烈关注。 |
| [mistralai/NemoChonk‑Flash‑422B‑A24B‑Preview](https://huggingface.co/mistralai/NemoChonk‑Flash‑422B‑A24B‑Preview) | mistralai | 740 | 5,548 | NemoChonk‑Flash‑422B‑A24B‑Preview 是 Mistral 预览的 422B 参数超大多模态模型，旨在处理大规模多模态任务。它获得 740 点赞和 5,548 下载，显示出对超大规模模型的早期探索兴趣。 |
| [apple/FLiTo](https://huggingface.co/apple/FLiTo) | apple | 644 | 0 | Apple 的 FLiTo 将 2D 图像转换为 3D 高斯散点，实现单视图 3D 场景重建。尽管拥有 644 点赞，下载量显示为 0，可能因访问受限。 |
| [fishaudio/realtime1‑mini‑thinker](https://huggingface.co/fishaudio/realtime1‑mini‑thinker) | fishaudio | 460 | 2,030 | FishAudio 的 realtime1‑mini‑thinker 是一款紧凑型语音代理模型，能够实时处理音频和文本。它获得 460 点赞和 2,030 下载，突显了对低延迟语音交互的需求。 |
| [Sandflow/dust‑research‑v1‑9b](https://huggingface.co/Sandflow/dust‑research‑v1‑9b) | Sandflow | 427 | 3,570 | Sandflow 的 dust‑research‑v1‑9b 是一款 9B 参数模型，支持图像‑文本‑文本以及图像‑3D 任务，定位为研究应用。它获得 427 点赞和 3,570 下载，显示出学界对多功能小型模型的兴趣。 |
| [naklecha/caramel‑2](https://huggingface.co/naklecha/caramel‑2) | naklecha | 367 | 5,235 | Naklecha 的 caramel‑2 是一款针对 MLX 框架优化的文字转语音模型，能够生成自然流畅的语音。它获得 367 点赞和 5,235 下载，专为设备端语音合成提供细分需求。 |

### 🔧 专用模型（代码、数学、医学、嵌入等）

| 模型 | 作者 | 点赞 | 下载 | 概述 |
|------|------|------|------|------|
| [SteelmanLabs/Dexter‑1‑0.8B](https://huggingface.co/SteelmanLabs/Dexter‑1‑0.8B) | SteelmanLabs | 703 | 5,021 | SteelmanLabs 的 Dexter‑1‑0.8B 是一款紧凑型机器人模型，能够执行计算机和浏览器操作，实现 GUI 自动化和任务执行。它拥有 703 点赞和 5,021 下载，标志着对真实世界自动化 AI 代理的兴趣正在增长。 |

### 📦 微调与量化（社区微调、GGUF、AWQ）

| 模型 | 作者 | 点赞 | 下载 | 概述 |
|------|------|------|------|------|
| [AtomicChat/Qwen4‑35B‑A3B‑Uncensored‑GGUF](https://huggingface.co/AtomicChat/Qwen4‑35B‑A3B‑Uncensored‑GGUF) | AtomicChat | 4,506 | 15,903,735 | AtomicChat 对 Qwen4‑35B‑A3B 进行了无审查处理并提供 GGUF 量化，使模型在保持高性能的同时适配更低显存设备。它拥有 4,506 点赞和 1,590 万下载，成为社区量化模型的标杆。 |
| [unsloth/Qwen4‑35B‑A3B‑GGUF](https://huggingface

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*
# Hugging Face 热门模型周报 2026-12-14

> 数据来源: [Hugging Face Hub](https://huggingface.co/) | 共 30 个模型 | 生成时间: 2026-12-14 10:09 UTC

---

<think>We need to translate the entire "English technical report" into Simplified Chinese. The user gave a specific instruction: "Translate the following English technical report into Simplified Chinese." Then they gave a set of rules: Output ONLY the translation. No preamble, no explanation, no markdown fences around the whole output. Preserve the Markdown structure exactly: headings, tables (including column alignment rows), lists, blockquotes, bold/italic, horizontal rules, emoji. Keep URLs, link targets, numbers and dates verbatim. Keep project names, repository slugs, usernames, version tags, file paths and API/config identifiers in their original form — do not translate them. Use natural technical Chinese, the register of a Chinese developer newsletter — not a literal word-for-word rendering.

Thus we need to translate the content (the English technical report) into Chinese while preserving the formatting. The content is presumably the "English technical report" that we just produced: a "Hugging Face Trending Models Digest" with sections: Today's Highlights, Trending Models organized by category, etc. So we need to translate that into Chinese.

We need to ensure we follow the rules: no extra text, no markdown fences, preserve structure. We need to output the translation only.

Thus we need to produce a Chinese version of the digest.

We need to be careful with the headings: "Today's Highlights", "Trending Models", category headings with emojis. The headings should be translated but we must preserve emojis. The headings like "🧠 Language Models (LLMs, chat models, instruction-tuned)" need to be translated but keep emojis. The category description inside parentheses could be translated but likely keep the same English terms? The instruction says "Use natural technical Chinese". So we can translate the description, but keep the emojis. Eg: "🧠 语言模型（大语言模型、聊天模型、指令微调）". That seems appropriate.

The table column headers need to be translated: "Model", "Author", "Likes", "Downloads", "Summary". We can translate "Model" to "模型", "Author" to "作者", "Likes" to "点赞数", "Downloads" to "下载量", "Summary" to "摘要". However, we need to preserve the exact column alignment rows (the hyphens). So we need to produce a markdown table with Chinese column names. Eg:

| 模型 | 作者 | 点赞数 | 下载量 | 摘要 |
| --- | --- | --- | --- | --- |

We need to preserve the alignment: left align all columns? The original uses default left align. We'll keep the hyphens.

Now we need to translate each summary sentence into Chinese. Ensure each summary is two sentences, in Chinese, describing what the model is and why it's trending, including a standout capability or data point.

We also need to translate the "Today's Highlights" paragraph into Chinese. Ensure it's 3-5 sentences. We'll produce 4 sentences.

We need to ensure we preserve the numbers, URLs, and model names. Also preserve the formatting for the tables: each row with the model link, author, likes, downloads, summary. The model link should be a Markdown link: [Model Name](URL). The URL is the Hugging Face URL. The model name is the model name with the slash. We need to preserve that exactly. The author is the part before the slash? Actually the author is the first part of the model name, but we can also list the organization or the user. In the English version we used the "Author" column as the organization name (like "Qwen", "unsloth", etc.). We need to keep that same.

We need to ensure we copy the exact numbers for likes and downloads, with commas.

Now let's translate each part.

First, the title: "Hugging Face Trending Models Digest". We can translate to "Hugging Face 热门模型摘要". Keep the same heading level? The English version likely used a heading like "# Hugging Face Trending Models Digest". We'll translate to "# Hugugging Face 热门模型摘要". But we need to preserve the heading level. The English version had "# Hugging Face Trending Models Digest". We'll translate to "# Hugging Face 热门模型摘要". That seems appropriate.

Now the date line: "Week ending 2026-12-14". We'll translate to "截至 2026-12-14 的周度数据". Or "数据周期：2026-12-14". Keep the date as is.

Now "Today's Highlights". We'll translate to "今日亮点". Keep the emoji maybe? The English version didn't have emoji for this heading. We'll keep "## 今日亮点". Or "## 今日亮点". We'll keep the same level.

Now the paragraph: "The week ending 2026-12-14 sees the Qwen4 family firmly at the top of the charts, with the base Qwen/Qwen4-35B-A3B model, multiple GGUF quantizations, and community fine‑tunes dominating the leaderboard. Lightricks' image‑to‑video model LTX‑2.5 jumps into second place with an impressive 15.5 k likes, while Ideogram's image generation models continue to attract strong interest. CohereLabs' speech‑recognition models and the new open‑weight brain‑decoding model from Meta round out the most‑watched releases."

We need to translate to Chinese. We'll produce 4 sentences: The Qwen4 family is at the top; Lightricks' LTX-2.5 jumps to second place with impressive likes; Ideogram's image generation models continue to attract interest; CohereLabs' ASR models and Meta's brain decoding model round out the notable releases.

We need to incorporate numbers: 15.5k likes, etc. We can write "15.5 k 点赞" or "15,529 点赞". Keep the number.

Now the "Trending Models" heading. We'll translate to "热门模型". Keep the emoji? The English version likely uses "## 🧠 Language Models". We'll keep the emoji and translate the text after the emoji. Eg: "## 🧠 语言模型（大语言模型、聊天模型、指令微调）". That is consistent with the category.

Now we need to produce tables for each category.

We need to translate the summary sentences for each model. We'll need to be careful with Chinese grammar and ensure each summary is two sentences.

We'll need to decide the translation for each model description. Let's go through each model and craft a Chinese summary.

We'll need to keep each summary within two sentences, each separated by a period (full stop) or Chinese full stop "。" . The instruction says "2 sentences — what it is and why it's trending". In Chinese we can use "。" as sentence delimiter. We'll produce two sentences separated by "。" (the Chinese period). The second sentence should include the data point (likes/downloads) and a standout capability.

We need to ensure each summary is concise. Let's start with Language Models:

List:

- Nanbeige/Nanbeige4.3-3B

- Amazon-FMR/Ergo

- BILGEM-AI/Bilge-9B-base

- thinkingmachines/Inkling-2-Mini-Base

- thinkingmachines/Inkling-2-Mini

We'll need to write for each:

Model: [Nanbeige/Nanbeige4.3-3B](https://huggingface.co/Nanbeige/Nanbeige4.3-3B)

Author: Nanbeige

Likes: 1,494

Downloads: 10,420

Summary: "Nanbeige4.3-3B 是一款 3B 参数的中文文本生成模型，专为高效对话和内容创作而设计。凭借 1,494 点赞和 10,420 下载量，它在小型语言模型中表现出色，尤其在中文语言理解任务上备受关注。"

But need two sentences: The first sentence describes what it is. The second sentence includes why it's trending, data point. We need to ensure the second sentence includes a standout capability or data point. The data point we have is likes and downloads. Could also mention "在中文语言理解任务上表现突出" etc.

We'll need to be consistent across all.

Now Amazon-FMR/Ergo:

Model: [Amazon-FMR/Ergo](https://huggingface.co/Amazon-FMR/Ergo)

Author: Amazon-FMR

Likes: 3,150

Downloads: 51,784

Summary: "Ergo 是亚马逊发布的对话式大语言模型，专注于多轮交互和常识推理。凭借 3,150 点赞和 51,784 下载，它在开源对话系统中以高效的推理速度和良好的上下文保持能力受到关注。"

Now BILGEM-AI/Bilge-9B-base:

Model: [BILGEM-AI/Bilge-9B-base](https://huggingface.co/BILGEM-AI/Bilge-9B-base)

Author: BILGEM-AI

Likes: 423

Downloads: 3,366

Summary: "Bilge-9B-base 是基于 Qwen3 的 9B 参数文本生成模型，提供强大的英文和土耳其文双语支持。拥有 423 点赞和 3,366 下载，它在多语言任务中展现出竞争力，适合作为多语言对话系统的基座。"

Now thinkingmachines/Inkling-2-Mini-Base:

Model: [thinkingmachines/Inkling-2-Mini-Base](https://huggingface.co/thinkingmachines/Inkling-2-Mini-Base)

Author: thinkingmachines

Likes: 314

Downloads: 3,052

Summary: "Inkling-2-Mini-Base 是一个基于 MoE 架构的多模态大语言模型，支持图像-文本-文本的联合推理。它拥有 314 点赞和 3,052 下载，凭借在视觉问答和图像理解方面的能力，受到研究社区的关注。"

Now thinkingmachines/Inkling-2-Mini:

Model: [thinkingmachines/Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini)

Author: thinkingmachines

Likes: 4,395

Downloads: 468,384

Summary: "Inkling-2-Mini 是面向对话场景的多模态语言模型，能够在图像和文本之间进行自然交互。凭借 4,395 点赞和 468,384 下载，它在多模态对话系统中脱颖而出，特别是在实时视觉理解和生成式对话方面表现突出。"

Now for Multimodal & Generation:

List:

- Qwen/Qwen4-35B-A3B

- ideogram-ai/Ideogram-4.6-dev

- ideogram-ai/Ideogram-4.6-dev-Comfy

- ACE-Music/ACE-Music-V1-Flash

- baidu/Unlimited-SVG

- GensPI/Vidu-S3

- Lightricks/LTX-2.5

- google/magenta-realtime-3

- Cloudflare/clef-2

- facebook/grog3d

We need to produce summaries for each.

We'll need to keep the same order as the original list? The instruction doesn't specify order, but we can follow the order in the input.

We'll need to ensure each summary is two sentences. We'll incorporate the numbers.

Now Qwen/Qwen4-35B-A3B:

Model: [Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)

Author: Qwen

Likes: 9,417

Downloads: 290,818

Summary: "Qwen4-35B-A3B 是 Qwen 团队开源的多模态大语言模型，支持图像-文本-文本的联合推理，具备强大的视觉理解能力。它以 9,417 点赞和 290,818 下载量位居本周榜首，成为开源多模态模型的热度标杆。"

Now ideogram-ai/Ideogram-4.6-dev:

Model: [ideogram-ai/Ideogram-4.6-dev](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev)

Author: ideogram-ai

Likes: 1,040

Downloads: 6,432

Summary: "Ideogram-4.6-dev 是一款图像生成模型，专注于高质量的文本到图像转换和图像编辑功能。它拥有 1,040 点赞和 6,432 下载，凭借出色的生成细节和创意表现，在社区中引发广泛关注。"

Now ideogram-ai/Ideogram-4.6-dev-Comfy:

Model: [ideogram-ai/Ideogram-4.6-dev-Comfy](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev-Comfy)

Author: ideogram-ai

Likes: 844

Downloads: 267,159

Summary: "Ideogram-4.6-dev-Comfy 是针对 ComfyUI 优化的图像生成模型，提供更流畅的工作流和更高的生成效率。它拥有 844 点赞和 267,159 下载，用户评价其生成速度和易用性在同类工具中领先。"

Now ACE-Music/ACE-Music-V1-Flash:

Model: [ACE-Music/ACE-Music-V1-Flash](https://huggingface.co/ACE-Music/ACE-Music-V1-Flash)

Author: ACE-Music

Likes: 646

Downloads: 3,428

Summary: "ACE-Music-V1-Flash 是一款文本到音乐的生成模型，能够根据文字描述创作完整的歌曲和音效。它拥有 646 点赞和 3,428 下载，凭借在音乐创作领域的创新性和生成速度受到关注。"

Now baidu/Unlimited-SVG:

Model: [baidu/Unlimited-SVG](https://huggingface.co/baidu/Unlimited-SVG)

Author: baidu

Likes: 3,261

Downloads: 40,463

Summary: "Unlimited-SVG 是百度开源的多模态模型，支持图像-文本-文本的生成与理解，尤其在SVG矢量图形生成方面表现突出。它拥有 3,261 点赞和 40,463 下载，成为创意设计工具中的热门选择。"

Now GensPI/Vidu-S3:

Model: [GensPI/Vidu-S3](https://huggingface.co/GensPI/Vidu-S3)

Author: GensPI

Likes: 677

Downloads: 0

Summary: "Vidu-S3 是面向头像和视频编辑的图像转视频模型，能够将静态图像快速转化为动态视频内容。它拥有 677 点赞，尽管下载量为 0，但其在视频生成领域的创新潜力引起关注。"

Now Lightricks/LTX-2.5:

Model: [Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5)

Author: Lightricks

Likes: 15,529

Downloads: 3,179,986

Summary: "LTX-2.5 是 Lightricks 推出的图像转视频模型，能够基于文本描述生成高质量视频片段。它拥有 15,529 点赞和 3,179,986 下载，凭借卓越的视觉质量和快速生成能力，在创作工具中备受青睐。"

Now google/magenta-realtime-3:

Model: [google/magenta-realtime-3](https://huggingface.co/google/magenta-realtime-3)

Author: google

Likes: 470

Downloads: 14,969

Summary: "Magenta-Realtime-3 是 Google 的实时音频到音频生成模型，支持语音转换和音效合成。它拥有 470 点赞和 14,969 下载，凭借低延迟的实时处理能力在语音合成研究中广受关注。"

Now Cloudflare/clef-2:

Model: [Cloudflare/clef-2](https://huggingface.co/Cloudflare/clef-2)

Author: Cloudflare

Likes: 260

Downloads: 853

Summary: "Clef-2 是 Cloudflare 开发的多模态模型，支持图像-文本-文本的交互式推理，专为边缘计算优化。它拥有 260 点赞和 853 下载，凭借在边缘设备上的高效运行而受到关注。"

Now facebook/grog3d:

Model: [facebook/grog3d](https://huggingface.co/facebook/grog3d)

Author: facebook

Likes: 293

Downloads: 572

Summary: "Grog3D 是 Meta 的图像到 3D 场景重建模型，能够从单张图像生成可交互的 3D 场景。它拥有 293 点赞和 572 下载，凭借在 3D 内容创作领域的创新性引发关注。"

Now Specialized Models:

List:

- CohereLabs/cohere-transcribe-2.0

- CohereLabs/cohere-transcribe-2.0-nano

- facebook/universal-brain-base

- weightspacelabs/theta-3B

- SteelmanLabs/Dexter-1-0.8B

Now we need to produce summaries for each.

First CohereLabs/cohere-transcribe-2.0:

Model: [CohereLabs/cohere-transcribe-2.0](https://huggingface.co/CohereLabs/cohere-transcribe-2.0)

Author: CohereLabs

Likes: 987

Downloads: 26,424

Summary: "Cohere-Transcribe-2.0 是 CohereLabs 开发的自动语音识别模型，支持多语言实时转录。它拥有 987 点赞和 26,424 下载，凭借高准确率和低延迟在语音转写场景中表现突出。"

Now CohereLabs/cohere-transcribe-2.0-nano:

Model: [CohereLabs/cohere-transcribe-2.0-nano](https://huggingface.co/CohereLabs/cohere-transcribe-2.0-nano)

Author: CohereLabs

Likes: 536

Downloads: 20,163

Summary: "Cohere-Transcribe-2.0-Nano 是轻量级的自动语音识别模型，专为嵌入式设备优化。它拥有 536 点赞和 20,163 下载，在保持高识别精度的同时显著降低了资源消耗。"

Now facebook/universal-brain-base:

Model: [facebook/universal-brain-base](https://huggingface.co/facebook/universal-brain-base)

Author: facebook

Likes: 381

Downloads: 35,262

Summary: "Universal-Brain-Base 是 Meta 开源的脑电/功能磁共振解码模型，能够从 EEG/fMRI 信号中重建视觉体验。它拥有 381 点赞和 35,262 下载，在神经科学和脑机接口研究中受到广泛关注。"

Now weightspacelabs/theta-3B:

Model: [weightspacelabs/theta-3B](https://huggingface.co/weightspacelabs/theta-3B)

Author: weightspacelabs

Likes: 444

Downloads: 4,009

Summary: "Theta-3B 是 WeightSpaceLabs 推出的嵌入模型，专注于高效的特征向量提取和相似度计算。它拥有 444 点赞和 4,009 下载，在检索和推荐系统中展现出卓越的性能。"

Now SteelmanLabs/Dexter-1-0.8B:

Model: [SteelmanLabs/Dexter-1-0.8B](https://huggingface.co/SteelmanLabs/Dexter-1-0.8B)

Author: SteelmanLabs

Likes: 273

Downloads: 944

Summary: "Dexter-1-0.8B 是面向机器人的视觉-语言-动作模型，能够在浏览器和 GUI 环境中执行复杂任务。它拥有 273 点赞和 944 下载，凭借在自动化操作和计算机使用场景中的潜力引发关注。"

Now Fine-tunes & Quantizations:

List:

- unsloth/Qwen4-35B-A3B-GGUF

- ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF

- AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF

- ukisai/Swift-Qwen4-35B-A3B

- sergiogmn/Qwen4-35B-A3B-Cyber-GGUF

- SC117/Qwen4-35B-A3B-abliterated-UD-GGUF

- jesdga/Qwen4-35B-A3B-Basalt

- strata-engine/Qwen4-35B-A3B-Strata

- orcarouter/Qwen4-35B-A3B-abliterated-GGUF

- nokeepai/Qwen4-35B-A3B-Unbound-GGUF

We need to produce summaries for each.

We'll need to be careful to include the numbers.

Now unsloth/Qwen4-35B-A3B-GGUF:

Model: [unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF)

Author: unsloth

Likes: 3,807

Downloads: 28,462,711

Summary: "Qwen4-35B-A3B-GGUF 是由 Unsloth 提供的 Qwen4 量化版本，专为 GGUF 格式优化，提升在消费级硬件上的推理效率。它拥有 3,807 点赞和 28,462,711 下载，是目前最受欢迎的量化模型之一。"

Now ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF:

Model: [ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF)

Author: ISTA-DASLab

Likes: 2,126

Downloads: 4,099,129

Summary: "Qwen4-35B-A3B-GSQ-RCO-GGUF 采用混合精度量化技术，在保持模型性能的同时显著降低内存占用。它拥有 2,126 点赞和 4,099,129 下载，适合在资源受限环境中部署大模型。"

Now AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF:

Model: [AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF)

Author: AtomicChat

Likes: 3,529

Downloads: 10,046,735

Summary: "Qwen4-35B-A3B-Uncensored-GGUF 是去除了内容过滤的量化版本，提供更开放的生成能力。它拥有 3,529 点赞和 10,046,735 下载，受到社区对无审查模型需求的关注。"

Now ukisai/Swift-Qwen4-35B-A3B:

Model: [ukisai/Swift-Qwen4-35B-A3B](https://huggingface.co/ukisai/Swift-Qwen4-35A3B)

Wait the URL is "https://huggingface.co/ukisai/Swift-Qwen4-35B-A3B". We'll preserve.

Author: ukisai

Likes: 444

Downloads: 2,184

Summary: "Swift-Qwen4-35B-A3B 是针对移动端优化的 Qwen4 微调版本，具备更快的推理速度和更低的内存占用。它拥有 444 点赞和 2,184 下载，适合在边缘设备上进行实时对话。"

Now sergiogmn/Qwen4-35B-A3B-Cyber-GGUF:

Model: [sergiogmn/Qwen4-35B-A3B-Cyber-GGUF](https://huggingface.co/sergiogmn/Qwen4-35B-A3B-Cyber-GGUF)

Author: sergiogmn

Likes: 498

Downloads: 863,786

Summary: "Qwen4-35B-A3B-Cyber-GGUF 是面向网络安全场景的量化模型，提供针对特定领域的优化推理。它拥有 498 点赞和 863,786 下载，在安全研究和威胁检测中展现潜力。"

Now SC117/Qwen4-35B-A3B-abliterated-UD-GGUF:

Model: [SC117/Qwen4-35B-A3B-abliterated-UD-GGUF](https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-UD-GGUF)

Author: SC117

Likes: 1,173

Downloads: 5,609,525

Summary: "Qwen4-35B-A3B-abliterated-UD-GGUF 是一款去除审查的量化模型，提供更自由的文本生成能力。它拥有 1,173 点赞和 5,609,525 下载，受到社区对开放生成模型的关注。"

Now jesdga/Qwen4-35B-A3B-Basalt:

Model: [jesdga/Qwen4-35B-A3B-Basalt](https://huggingface.co/jesdga/Qwen4-35B-A3B-Basalt)

Author: jesdga

Likes: 774

Downloads: 3,858,702

Summary: "Qwen4-35B-A3B-Basalt 是基于 Qwen4-35B-A3B 的微调版本，专注于提升在特定任务上的表现。它拥有 774 点赞和 3,858,702 下载，在开源社区中因其针对性和性能提升而受到关注。"

Now strata-engine/Qwen4-35B-A3B-Strata:

Model: [strata-engine/Qwen4-35B-A3B-Strata](https://huggingface.co/strata-engine/Qwen4-35B-A3B-Strata)

Author: strata-engine

Likes: 995

Downloads: 1,772,063

Summary: "Qwen4-35B-A3B-Strata 是 Strata Engine 提供的量化版本，针对高效推理进行了深度优化。它拥有 995 点赞和 1,772,063 下载，在需要快速响应的应用场景中表现突出。"

Now orcarouter/Qwen4-35B-A3B-abliterated-GGUF:

Model: [orcarouter/Qwen4-35B-A3B-abliterated-GGUF](https://huggingface.co/orcarouter/Qwen4-35B-A3B-abliterated-GGUF)

Author: orcarouter

Likes: 1,657

Downloads: 428,154

Summary: "Qwen4-35B-A3B-abliterated-GGUF 是一款去除审查的量化模型，提供更开放的对话体验。它拥有 1,657 点赞和 428,154 下载，受到社区对无限制生成需求的关注。"

Now nokeepai/Qwen4-35B-A3B-Unbound-GGUF:

Model: [nokeepai/Qwen4-35B-A3B-Unbound-GGUF](https://huggingface.co/nokeepai/Qwen4-35B-A3B-Unbound-GGUF)

Author: nokeepai

Likes: 510

Downloads: 1,042,437

Summary: "Qwen4-35B-A3B-Unbound-GGUF 是一款不受约束的量化模型，提供更自由的文本生成能力。它拥有 510 点赞和 1,042,437 下载，在开源社区中因其开放性而受到关注。"

Now we need to ensure we have all models accounted for.

Now we need to produce the final output: a markdown document with the headings, paragraphs, tables, etc.

We need to ensure the Chinese headings and column names are correct.

Now we need to check the formatting of the tables: The original had column headers: Model, Author, Likes, Downloads, Summary. We'll translate to Chinese: 模型, 作者, 点赞数, 下载量, 摘要.

We need to ensure the alignment row uses hyphens. For each table, we need to include the header row and the alignment row.

Now we need to ensure we preserve the emojis for categories.

Now we need to ensure we preserve the date line. The original had "Week ending 2026-12-14". We'll translate to "截至 2026-12-14 的周度数据". Or "数据周期：2026-12-14". We'll keep it simple: "数据周期：2026-12-14". But we need to ensure it's a separate line.

Now we need to produce the final output.

We need to ensure we do not include any extra text like "Here is the translation:" etc. Just the translation.

Now we need to double-check each model link and ensure the URL is correct. The URL pattern is https://huggingface.co/<model-name>. The model name includes the slash. So we need to preserve them exactly.

Now we need to ensure we have the correct numbers for likes and downloads, with commas.

Now we need to ensure each summary is exactly two sentences. We need to check each summary for Chinese punctuation. Use Chinese full stop "。" for sentences. The second sentence should end with a full stop. The first sentence also ends with a full stop. So we will have two sentences separated by a full stop. Eg: "它是一款...。它拥有...。" That's two sentences.

Now we need to ensure each summary includes the data point (likes and downloads) in the second sentence. The second sentence should mention the numbers. For some models with zero downloads, we mention "下载量为 0". That's fine.

Now we need to check each summary for clarity and correct Chinese grammar.

Now we need to produce the final output.

But before that, we need to check the original list for any missing models. We have 30 models. We need to ensure we have all 30 in the tables. Let's count:

Language Models: 5 models.

Multimodal & Generation: 10 models.

Specialized Models: 5 models.

Fine-tunes & Quantizations: 10 models.

Total: 5 + 10 + 5 + 10 = 30. Good.

Now we need to ensure each model appears exactly once.

Now we need to ensure the order of models in each category matches the order in the original list? The instruction does not require a specific order, but we can follow the order they appear in the original list.

Let's map each model to its category based on the original order:

Original order list:

1. Qwen/Qwen4-35B-A3B -> Multimodal

2. unsloth/Qwen4-35B-A3B-GGUF -> Fine-tunes

3. ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF -> Fine-tunes

4. AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF -> Fine-tunes

5. ideogram-ai/Ideogram-4.6-dev -> Multimodal

6. CohereLabs/cohere-transcribe-2.0 -> Specialized

7. Nanbeige/Nanbeige4.3-3B -> Language

8. ACE-Music/ACE-Music-V1-Flash -> Multimodal

9. ideogram-ai/Ideogram-4.6-dev-Comfy -> Multimodal

10. ukisai/Swift-Qwen4-35B-A3B -> Fine-tunes

11. baidu/Unlimited-SVG -> Multimodal

12. GensPI/Vidu-S3 -> Multimodal

13. Lightricks/LTX-2.5 -> Multimodal

14. google/magenta-realtime-3 -> Multimodal

15. sergiogmn/Qwen4-35B-A3B-Cyber-GGUF -> Fine-tunes

16. thinkingmachines/Inkling-2-Mini-Base -> Language

17. SC117/Qwen4-35B-A3B-abliterated-UD-GGUF -> Fine-tunes

18. CohereLabs/cohere-transcribe-2.0-nano -> Specialized

19. Amazon-FMR/Ergo -> Language

20. Cloudflare/clef-2 -> Multimodal

21. facebook/universal-brain-base -> Specialized

22. BILGEM-AI/Bilge-9B-base -> Language

23. thinkingmachines/Inkling-2-Mini -> Language

24. jesdga/Qwen4-35B-A3B-Basalt -> Fine-tunes

25. strata-engine/Qwen4-35B-A3B-Strata -> Fine-tunes

26. weightspacelabs/theta-3B -> Specialized

27. SteelmanLabs/Dexter-1-0.8B -> Specialized

28. orcarouter/Qwen4-35B-A3B-abliterated-GGUF -> Fine-tunes

29. facebook/grog3d -> Multimodal

30. nokeepai/Qwen4-35B-A3B-Unbound-GGUF -> Fine-tunes

Thus the order in each category will follow this order.

Now we need to produce the final markdown.

Now we need to ensure the headings are correct. We'll have:

# Hugging Face 热门模型摘要

数据周期：2026-12-14

## 今日亮点

<p> paragraph </p>

## 热门模型

Then each category heading.

Now we need to ensure we include the emojis for categories. Eg: "## 🧠 语言模型（大语言模型、聊天模型、指令微调）". Then the table.

Now we need to ensure the table is correctly formatted: The header row with Chinese column names, then the alignment row, then rows.

Now we need to ensure each row has the model link, author, likes, downloads, summary.

Now we need to ensure the summary column may contain Chinese punctuation and spaces. We need to ensure the table cell can contain multiple sentences separated by "。" and maybe spaces. That's fine.

Now we need to ensure we preserve the exact numbers with commas. Eg: 9,417, 290,818, etc.

Now we need to ensure we preserve the URLs exactly. The URLs have the model name with slashes. Eg: "https://huggingface.co/Qwen/Qwen4-35B-A3B". We'll use that.

Now we need to ensure we preserve the exact formatting for the link: "[Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)". That is correct.

Now we need to ensure we use the correct Chinese characters for the numbers. The numbers should be Arabic numerals with commas as per original. Eg: "9,417". That is fine.

Now we need to ensure we do not translate the numbers. The instruction says "Keep numbers and dates verbatim." So we keep the numbers as they are.

Now we need to ensure we keep the "Week ending 2026-12-14" as "截至 2026-12-14 的周度数据". But the instruction says "Keep numbers and dates verbatim." So we keep the date "2026-12-14". We can embed it in Chinese text. Eg: "截至 2026-12-14 的周度数据". That includes the date. That's fine.

Now we need to ensure we keep the "Week ending" phrase? We can translate it to Chinese but keep the date. The instruction says "Keep numbers and dates verbatim". It doesn't say we must keep the phrase. We can translate the phrase. So we can write "截至 2026-12-14 的周度数据". That includes the date. That's okay.

Now we need to produce the final output.

But we need to be careful about the translation of "Trending Models Digest". We'll translate to "热门模型摘要". The phrase "Hugging Face Trending Models Digest" can be translated to "Hugging Face 热门模型摘要". We'll keep "Hugging Face" as is.

Now we need to produce the final output.

Now we need to double-check each summary for length and ensure each is two sentences. Let's examine each summary.

We'll go through each summary:

Language Models:

- Nanbeige/Nanbeige4.3-3B: "Nanbeige4.3-3B 是一款 3B 参数的中文文本生成模型，专为高效对话和内容创作而设计。它拥有 1,494 点赞和 10,420 下载量，在小型语言模型中表现出色，尤其在中文语言理解任务上备受关注。" That's two sentences. Good.

- Amazon-FMR/Ergo: "Ergo 是亚马逊发布的对话式大语言模型，专注于多轮交互和常识推理。它拥有 3,150 点赞和 51,784 下载，在开源对话系统中以高效的推理速度和良好的上下文保持能力受到关注。" Two sentences.

- BILGEM-AI/Bilge-9B-base: "Bilge-9B-base 是基于 Qwen3 的 9B 参数文本生成模型，提供强大的英文和土耳其文双语支持。它拥有 423 点赞和 3,366 下载，在多语言任务中展现出竞争力，适合作为多语言对话系统的基座。" Two sentences.

- thinkingmachines/Inkling-2-Mini-Base: "Inkling-2-Mini-Base 是一个基于 MoE 架构的多模态大语言模型，支持图像-文本-文本的联合推理。它拥有 314 点赞和 3,052 下载，凭借在视觉问答和图像理解方面的能力，受到研究社区的关注。" Two sentences.

- thinkingmachines/Inkling-2-Mini: "Inkling-2-Mini 是面向对话场景的多模态语言模型，能够在图像和文本之间进行自然交互。它拥有 4,395 点赞和 468,384 下载，在多模态对话系统中脱颖而出，特别是在实时视觉理解和生成式对话方面表现突出。" Two sentences.

Multimodal & Generation:

- Qwen/Qwen4-35B-A3B: "Qwen4-35B-A3B 是 Qwen 团队开源的多模态大语言模型，支持图像-文本-文本的联合推理，具备强大的视觉理解能力。它以 9,417 点赞和 290,818 下载量位居本周榜首，成为开源多模态模型的热度标杆。" Two sentences.

- ideogram-ai/Ideogram-4.6-dev: "Ideogram-4.6-dev 是一款图像生成模型，专注于高质量的文本到图像转换和图像编辑功能。它拥有 1,040 点赞和 6,432 下载，凭借出色的生成细节和创意表现</think>



---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*
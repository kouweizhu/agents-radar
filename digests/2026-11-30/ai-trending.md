# AI 开源趋势日报 2026-11-30

> 数据来源: GitHub Trending + GitHub Search API | 生成时间: 2026-11-30 03:40 UTC

---

<think>The user wants me to translate this entire English technical report into Simplified Chinese. I need to:

1. Translate all the text while maintaining the exact Markdown structure
2. Keep URLs, link targets, code spans, code blocks, numbers, dates, project names, repository slugs, usernames, version tags, file paths, API/config identifiers as-is
3. Use natural technical Chinese in the register of a Chinese developer newsletter
4. Output ONLY the translation - no preamble, no explanation, no markdown fences

Let me carefully translate this piece by piece, section by section.

This is a long report about AI open source trends. Let me translate it carefully while maintaining all formatting and technical accuracy.

Key terms to translate consistently:
- Open Source Trends Report → 开源趋势报告
- AI Infrastructure → AI 基础设施
- AI Agents / Workflows → AI 代理 / 工作流
- AI Applications → AI 应用
- LLMs / Training → 大语言模型 / 训练
- RAG / Knowledge → RAG / 知识库
- Trend Signal Analysis → 趋势信号分析
- Community Hot Spots → 社区热点
- Language → 语言/编程语言
- Stars → 星标数/Stars (keeping as-is or translating to 星标)
- Summary → 概要/概述
- Trending → 热门趋势

I need to be careful with:
- Project names: keep as-is
- URLs: keep as-is
- Numbers: keep as-is
- Technical terms like RAG, LLM, MCP, API, AST, ANN, etc.
- Chinese punctuation for Chinese text

Let me translate section by section.
</think>


# AI 开源趋势报告
**日期：** 2026-11-30 | **来源：** GitHub Trending + AI 主题搜索

---

## 1. 今日亮点

AI 开源生态正在经历一场决定性的转向：**以代理（Agent）为原生工具**和**上下文基础设施**。今天的 trending 榜单上，扩展 AI 编码代理（Claude Code、Cursor、Codex）的专业化技能包项目占据了主导地位——BugHunter（红队/漏洞挖掘模式）、Superpowers（代理开发方法论）和 Stitch-Skills（MCP 兼容的代理技能库）。代理技能作为一等抽象概念的出现，标志着在原始 LLM API 调用之上的成熟化演进，朝着可复用、可组合的 AI 工作流方向发展。与此同时，轻量化训练工具如 **MiniMind**（2 小时训练 64M 参数模型）正在让模型实验民主化，而 RAG 和向量数据库项目持续积累着庞大的星标数——Milvus（46.7K ⭐）、Qdrant（35.8K ⭐）和 RAGFlow（94.9K ⭐）——这表明生产级检索系统仍然是关键的基础设施需求。

---

## 2. 各分类顶尖项目

### 🔧 AI 基础设施

| 项目 | 语言 | Stars（总计 / 今日增量） | 概要 |
| :--- | :--- | ---: | :--- |
| [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | TypeScript | 213,077 | 知识基础设施 API，整合 550+ 数据源，提供搜索、抓取和代理数据访问能力。面向实时网络数据的生产级 AI 系统的基础层。 |
| [ollama/ollama](https://github.com/ollama/ollama) | Go | 188,553 | 本地 LLM 运行时，可即时部署 Inkling、Kimi、GLM、MiniMax、DeepSeek、Qwen、Gemma 等模型。本地 AI 推理的事实标准。 |
| [open-compass/opencompass](https://github.com/open-compass/opencompass) | Python | 7,655 | 全面的 LLM 评测平台，支持 100+ 数据集，覆盖推理、编程、安全和长上下文能力。对标前沿模型的关键基准工具。 |
| [openvinotoolkit/openvino](https://github.com/openvinotoolkit/openvino) | C++ | — | 英特尔用于优化和部署 AI 推理的 toolkit，跨 CPU、GPU 和边缘设备运行。大规模生产模型部署的必备工具。 |
| [CopilotKit/CopilotKit](https://github.com/CopilotKit/CopilotKit) | TypeScript | 39,054 | AI 代理和生成式 UI 的前端技术栈，支持 React/Angular/Mobile 集成。AG-UI Protocol（代理-前端通信协议）的缔造者。 |

---

### 🤖 AI 代理 / 工作流

| 项目 | 语言 | Stars（总计 / 今日增量） | 概要 |
| :--- | :--- | ---: | :--- |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | Python | 267,044 | 一个能够自我适应和成长的自进化代理。星标数最高的代理项目，代表着社区对代理式 AI 的愿景。 |
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | Python | 115,950 | 赋予 AI 代理全网视野——Twitter、Reddit、YouTube、GitHub、Bilibili、小红书——通过单一 CLI 接口，零 API 费用。 |
| [browser-use/browser-use](https://github.com/browser-use/browser-use) | Python | 122,367 | 开源浏览器代理基础设施，使 LLM 能够与 Web 界面交互。弥合代理推理与真实网络任务之间的鸿沟。 |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | JavaScript | 85,562 | AI 求职代理，根据简历评估职位、生成 ATS 友好简历并追踪申请进度。在 Codex/Claude Code 本地运行。 |
| [obra/superpowers](https://github.com/obra/superpowers) | Shell | 826 (+826) | 代理技能框架和软件开发方法论。从零构建 AI 增强开发工作流的 trending 方法论。 |
| [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills) | TypeScript | 332 (+332) | Stitch MCP 服务器的 Agent Skills 库，兼容 Antigravity、Gemini CLI、Claude Code 和 Cursor。Google 在技能标准化上的赌注。 |

---

### 📦 AI 应用

| 项目 | 语言 | Stars（总计 / 今日增量） | 概要 |
| :--- | :--- | ---: | :--- |
| [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | Python | 1,221 (+1,221) | Claude Code 漏洞挖掘与红队技能包：85 项技能、16 条斜杠命令、681 个跨 24 个类别的漏洞模式。爆炸式出道。 |
| [zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip) | Python | 557 (+557) | 开源版 OpusClip，AI 视频剪辑工具——自动生成短视频、字幕、封面和 TikTok/YouTube Shorts 平台适配文案。 |
| [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | Python | 75,383 | LLM 驱动的多市场股票分析系统，整合实时新闻、决策仪表盘和自动化通知。散户交易者的免费定时运行方案。 |
| [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) | Python | 146,615 | 根据主题/关键词生成 HD 短视频的 AI 工作流。146K 星标反映了自动化视频内容创作的巨大需求。 |
| [paperclipai/paperclip](https://github.com/paperclipai/paperclip) | TypeScript | 118,236 | 在工作场景中管理 AI 代理的开源平台。正在成为团队级 AI 代理编排的标准方案。 |

---

### 🧠 大语言模型 / 训练

| 项目 | 语言 | Stars（总计 / 今日增量） | 概要 |
| :--- | :--- | ---: | :--- |
| [jingyaogong/minimind](https://github.com/jingyaogong/minimind) | Python | 73,096 / 353 (+353) | 从零训练一个 64M 参数的 LLM，仅需 2 小时。让 LLM 训练对任何拥有消费级硬件的开发者都触手可及的开创性教育项目。 |
| [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch) | Jupyter Notebook | 109,304 | 用 PyTorch 从零逐步实现类 ChatGPT 的 LLM。理解 Transformer 架构的权威学习资源。 |
| [huggingface/transformers](https://github.com/huggingface/transformers) | Python | 169,397 | 文本、视觉、语音和多模态领域 SOTA 模型的定义框架。开 AI 生态系统的基石库。 |
| [pytorch/pytorch](https://github.com/pytorch/pytorch) | Python | 105,756 | 带 GPU 加速的张量和动态神经网络库。驱动大多数 AI 研究和生产系统的主流深度学习框架。 |
| [acon96/home-llm](https://github.com/acon96/home-llm) | Python | 1,506 | Home Assistant 与本地 LLM 集成的智能家居控制方案。面向 IoT 生态的隐私优先 AI 嵌入方案。 |

---

### 🔍 RAG / 知识库

| 项目 | 语言 | Stars（总计 / 今日增量） | 概要 |
| :--- | :--- | ---: | :--- |
| [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | Go | 94,912 | 面向代理的 RAG 引擎，进化为上下文基础设施。深度文档理解加上 94K 星标，使其成为社区首选的 RAG 平台。 |
| [milvus-io/milvus](https://github.com/milvus-io/milvus) | Go | 46,756 | 高性能、云原生的向量数据库，支持可扩展的 ANN 检索。企业级 embedding 存储的生产标准。 |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | Python | 155,059 | 将代码库、文档、SQL schema 和 PDF 转化为可查询的知识图谱，通过确定性 AST 解析实现。无需向量存储。 |
| [mem0ai/mem0](https://github.com/mem0ai/mem0) | Python | 69,643 | AI 代理的记忆层——持久化上下文，压缩并重新注入相关历史记录。长周期代理工作流的关键组件。 |
| [qdrant/qdrant](https://github.com/qdrant/qdrant) | Rust | 35,765 | 面向下一代 AI 的闪电般快速的向量数据库和搜索引擎。基于 Rust 实现极致性能；提供云服务。 |
| [topoteretes/cognee](https://github.com/topoteretes/cognee) | Python | 33,725 | 开源 AI 记忆平台，通过小模型实现代理的持久化长期记忆。轻量级替代重量级 RAG 管线的方案。 |
| [StarTrail-org/LEANN](https://github.com/StarTrail-org/LEANN) | Python | 13,846 | **MLsys2026 最佳论文**——RAG 存储节省 97%，快速、准确、100% 隐私保护的个人设备执行。新兴研究突破。 |

---

## 3. 趋势信号分析

今天的数据揭示了**三大汇聚性宏趋势**，正在重塑 AI 开源版图：

**1. 代理技能成为一等抽象。** 技能包项目的爆发——Claude-BugHunter（85 项技能）、Superpowers（框架）、Stitch-Skills（MCP 标准）和 Last30Days-Skill（研究综述）——表明社区正在将**可复用的代理能力**标准化，而非构建一次性 prompt。这与软件库的演进如出一辙：代理现在有了包生态系统。Google 通过 Stitch-Skills 的介入以及 Cursor 的正式插件规范，意味着大厂正在竞相定义技能/插件标准。

**2. 上下文基础设施成为新的瓶颈。** RAGFlow（94.9K ⭐）、Graphify 的知识图谱（155K ⭐）以及 Mem0（69.6K ⭐）和 Cognee（33.7K ⭐）等记忆平台之所以爆发，是因为单靠 LLM 远远不够。真正的挑战是**长时程代理记忆**——跨会话的存储、压缩和检索。LEANN 论文的个人设备端 RAG 存储节省 97% 的成果，预示着一波隐私优先、本地上下文 AI 应用的即将到来。

**3. 模型训练民主化。** MiniMind 的"2 小时训练 64M LLM"（73K ⭐，今日 +353）和 TinyLLaMA 运动表明，模型训练复杂度正在快速下降。叠加 Ollama 本地运行时的霸主地位（188.5K ⭐），**本地化、微调、任务专用模型**的基础设施正在成熟——这使得企业能够拥有自己的智能而非租用 API。

---

## 4. 社区热点

- **[hermes-agent](https://github.com/NousResearch/hermes-agent)（267K ⭐）** — 星标数最高的代理项目；关注 NousResearch 在 2027 年如何演进自进化代理架构。

- **[firecrawl/firecrawl](https://github.com/firecrawl/firecrawl)（213K ⭐，今日 +655）** — 知识基础设施是被严重低估的类别。Firecrawl 的 550+ 数据源统一 API 正在成为代理应用的数据层。

- **[browser-use](https://github.com/browser-use/browser-use)（122K ⭐）** — Web 交互仍然是关键的未解难题。Browser-use 是赋予代理真实浏览器能力的主要开源解决方案。

- **[StarTrail-org/LEANN](https://github.com/StarTrail-org/LEANN)（13.8K ⭐）** — MLsys2026 最佳论文。个人设备端 RAG 存储节省 97% 的成果，可能催生新一代隐私保护、离线可用的 AI 应用。

- **[Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify)（155K ⭐）** — 知识图谱正在超越向量搜索，成为代码库 RAG 的首选范式。基于确定性 AST 解析、无需向量存储的方案代表着根本性的架构转变。

- **代理技能生态（Superpowers、Stitch-Skills、Claude-BugHunter）** — 技能是 AI 代理的新 npm 包。在技能开发和标准化领域的早期入局者将塑造下一波代理工具浪潮。

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*
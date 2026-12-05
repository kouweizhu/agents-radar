# AI 开源趋势日报 2026-12-05

> 数据来源: GitHub Trending + GitHub Search API | 生成时间: 2026-12-05 03:47 UTC

---

<think>The user wants me to translate the entire AI Open Source Trends Report from English to Simplified Chinese. I need to:

1. Translate all text content to natural Simplified Chinese
2. Preserve all Markdown structure exactly (headings, tables, lists, blockquotes, bold/italic, horizontal rules, emoji)
3. Keep URLs, link targets, code spans, code blocks, numbers, dates, project names, repository slugs, usernames, version tags, file paths, API/config identifiers in their original form
4. Keep issue/PR references as-is
5. Use natural technical Chinese register
6. Output ONLY the translation - no preamble, no explanation, no markdown fences

Let me carefully translate this report section by section.

Key terms I need to handle consistently:
- "AI" → "AI" (commonly used as-is in Chinese tech)
- "LLM" → "LLM" (commonly used as-is)
- "RAG" → "RAG" (commonly used as-is)
- "agent" → "智能体" or keep as "agent" depending on context
- "framework" → "框架"
- "tool" → "工具"
- "repository" → "仓库"
- "star" → "星标" or "★"
- "trending" → "热门趋势"
- "category" → "类别"
- "infrastructure" → "基础设施"
- "workflow" → "工作流"
- "application" → "应用"
- "training" → "训练"
- "retrieval" → "检索"
- "open-source" → "开源"
- "runtime" → "运行时"
- "backend" → "后端"
- "frontend" → "前端"
- "stack" → "技术栈"
- "scaffold" → "脚手架"
- "ecosystem" → "生态"

Now I'm organizing the structure and translating each section systematically. I need to handle the report metadata, all section headings, the trend analysis content, the tables with their formatting, the signal analysis, community highlights, and preserve all the code and technical references exactly as they appear.
</think>


# AI 开源趋势报告 — 2026年12月5日

## 1. 今日速览

今日 AI 开源生态呈现出明确的趋势：**以智能体为核心的工具链和垂直应用正在崛起**。最突出的信号是围绕 MCP（Model Context Protocol）构建的编码智能体的大量涌现——`ChromeDevTools/chrome-devtools-mcp`（今日 +158 ★）和 `cursor/plugins`（今日 +279 ★）均致力于将智能体与 IDE 进行深度集成，这标志着 MCP 正迅速成为工具增强型智能体的事实标准。The Sys Dev Foundation 的 `OpenUI`（今日 +231 ★）提出了一套**生成式 UI 的开放标准**，这是一个新兴但影响深远的方向——LLM 在此框架下产出组件树而非原始 HTML。在攻击性安全领域，`BitterSecurity/Decepticon`（今日 +28 ★）是一款自主化红队智能体，提示 AI 智能体正在被积极地武器化。与此同时，**金融 AI** 持续吸引着大量社区关注——`TauricResearch/TradingAgents` 同时出现在今日趋势榜（今日 +215 ★）和话题搜索中（总计 125,204 ★），同属该领域的还有 `HKUDS/Vibe-Trading` 等项目。

---

## 2. 各类别头部项目

### 🔧 AI 基础设施

| 项目 | 语言 | 星标数（总计 / 今日） | 概述 |
| :--- | :--- | ---: | :--- |
| [open-webui/open-webui](https://github.com/open-webui/open-webui) | Svelte | 160,253 | 针对 Ollama 及 OpenAI 兼容端点打造的用户友好型 Web UI，现已成为自托管 LLM 部署的事实参考前端。其庞大的星标数反映出社区对本地化 AI 访问、无供应商锁定的强烈需求。 |
| [ollama/ollama](https://github.com/ollama/ollama) | Go | 189,142 | 标准本地模型运行时，支持数十种开源权重模型（DeepSeek、Qwen、Gemma 等），一条 CLI 即可运行。在本地 LLM 运动中持续扮演核心角色，开发节奏快且稳定。 |
| [langchain-ai/langchain](https://github.com/langchain-ai/langchain) | Python | 150,397 | 智能体工程平台，提供链式调用、工具和记忆的可组合原语。尽管生态存在碎片化问题，它仍是 LLM 应用开发中被引用最多的脚手架。 |
| [langgenius/dify](https://github.com/langgenius/dify) | Python | 162,433 | 面向 RAG 管道和智能体应用的视觉化工件流工作室，支持云端或私有化部署。为没有专职 MLOps 团队的中小型团队弥合了原型与生产环境之间的鸿沟。 |
| [CopilotKit/CopilotKit](https://github.com/CopilotKit/CopilotKit) | TypeScript | 39,137 | 面向智能体和生成式 UI 的前端技术栈，包含 AG-UI 协议。提供 React/Angular/Slack 集成方案，使开发者能将 AI 副驾直接嵌入现有产品。 |
| [browser-use/browser-use](https://github.com/browser-use/browser-use) | Python | 122,767 | 用于部署自主控制浏览器之 LLM 智能体的开源基础设施。支撑多步骤网页任务的端到端自动化——这是智能体化工作流的关键基础能力。 |
| [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | TypeScript | —（158 今日） | 将 Chrome 开发者工具通过 MCP 协议暴露给编码智能体的 MCP 服务器。代表了正在壮大的 MCP 生态——IDE 和调试工具正被作为智能体工具接入工作流。 |
| [cursor/plugins](https://github.com/cursor/plugins) | TypeScript | —（279 今日） | Cursor 官方插件规范及参考实现。标志着 AI 增强型 IDE 正在成为可扩展平台，而非独立产品。 |

### 🤖 AI 智能体 / 工作流

| 项目 | 语言 | 星标数（总计 / 今日） | 概述 |
| :--- | :--- | ---: | :--- |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | Python | 268,393 | 一款随用户交互而持续进化的自适应智能体，由 Nous Research 团队构建。其顶格的星标数表明社区对跨会话积累学习能力的智能体有强烈诉求。 |
| [TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents) | TypeScript | 125,204（+215 今日） | 面向智能体化金融的研究级框架——自主智能体负责收集市场数据、运行分析并生成交易信号。连接了学术 AI 研究与量化金融工作流之间的鸿沟。 |
| [Significant-Gravitas/AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) | Python | 188,279 | 引发智能体浪潮的开创性自主智能体项目；现已成熟，具备团队式专家智能体，覆盖研究、内容和运营等场景。在星标数和社区影响力上持续领跑。 |
| [Codewhale-hq/Codewhale](https://github.com/codewhale-hq/Codewhale) | Rust | 41,211 | 开源 Rust 编码智能体，支持多智能体舰队、MCP/插件体系及操作系统沙箱。其 Rust 实现瞄准了 Python 开销难以接受的高性能智能体工作负载。 |
| [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | Python | 39,637 | 香港大学数据科学实验室推出的个人交易智能体框架，强调零售交易者的快速上手。 |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | JavaScript | 86,520 | AI 求职智能体，根据用户简历对岗位进行评分，生成 ATS 优化简历并追踪申请进度——一个解决真实痛点的垂直智能体应用。 |
| [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) | Python | —（28 今日） | 面向攻击性安全运营的自主化红队智能体。其登上趋势榜表明，智能体的自主能力正被积极应用于安全研究领域，而非仅停留在防御性工具。 |

### 📦 AI 应用

| 项目 | 语言 | 星标数（总计 / 今日） | 概述 |
| :--- | :--- | ---: | :--- |
| [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) | Python | 147,578 | 根据主题或关键词自动生成 HD 短视频的 LLM 工作流工具。展示了 AI 生成多媒体内容在营销和社交媒体场景中的商业可行性。 |
| [PaddlePaddle/PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) | Python | 93,803 | 生产级 OCR 工具包，支持 100+ 语言的 PDF 和图片结构化转换，是文档密集型 AI 流水线的必备基础设施。 |
| [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | TypeScript | 216,901 | 专为 AI 智能体打造的网络爬取与数据提取基础设施，提供托管云服务和 Apache-2.0 协议下的自托管爬虫。"Alexandria" 知识库功能使其区别于通用爬虫工具。 |
| [Shubhamsaboo/awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps) | Python | 146,900 | 收录 100+ 开源 AI 智能体和 RAG 应用的精选合集，是寻求起点或架构参考的开发者最全面的资源库。 |
| [HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor) | Python | 65,624 | 基于 LLM 的终身个性化教学智能体，突破静态课件局限，提供自适应学习体验。代表了 AI 教育应用的新类别。 |
| [thesysdev/openui](https://github.com/thesysdev/openui) | TypeScript | —（231 今日） | 生成式 UI 的开放标准，LLM 在此产出结构化组件树而非 HTML 字符串。这是 AI 原生前端开发的一个新兴但可能颠覆现有范式的方向。 |

### 🧠 LLM / 训练

| 项目 | 语言 | 星标数（总计 / 今日） | 概述 |
| :--- | :--- | ---: :--- | :--- |
| [huggingface/transformers](https://github.com/huggingface/transformers) | Python | 169,629 | 覆盖文本、视觉、语音和多模态任务的最权威模型定义框架。仍是开源 ML 生态的基石。 |
| [tensorflow/tensorflow](https://github.com/tensorflow/tensorflow) | C++ | 201,372 | Google 开源 ML 框架，支撑从移动端到云端最广泛的部署场景。在企业级生产部署中仍是事实标准。 |
| [pytorch/pytorch](https://github.com/pytorch/pytorch) | Python | 105,971 | Meta 的动态神经网络框架，支持 GPU 加速——是研究原型和日益增多的生产工作负载的主导选择。 |
| [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch) | Jupyter Notebook | 109,564 | 从零开始手把手构建 ChatGPT 级别 LLM 的里程碑级教程，用 PyTorch 实现。GitHub 上星标最多的 AI 学习资源，反映出开发者对深入理解 Transformer 内部机制的巨大需求。 |
| [open-compass/opencompass](https://github.com/open-compass/opencompass) | Python | 7,675 | 全面 LLM 评测平台，对 100+ 模型（OpenAI、Anthropic、DeepSeek、Qwen 等）就知识、推理、编程、安全等维度进行基准测试。是社区客观比较模型进展的关键工具。 |
| [skyzh/tiny-llm](https://github.com/skyzh/tiny-llm) | Python | 5,835 | 面向 Apple Silicon 构建类 vLLM 推理系统的教程项目（使用 Qwen）。面向希望在不引入生产级框架复杂度的情况下理解 LLM 推理内部原理的系统工程师。 |

### 🔍 RAG / 知识

| 项目 | 语言 | 星标数（总计 / 今日） | 概述 |
| :--- | :--- | ---: | :--- |
| [run-llama/llama_index](https://github.com/run-llama/llama_index) | Python | 53,137 | 构建私有数据 LLM 应用的主导文档处理与检索增强生成框架。其插件生态覆盖所有主流向量存储和 LLM API。 |
| [milvus-io/milvus](https://github.com/milvus-io/milvus) | Go | 46,810 | 为规模化近似最近邻搜索打造的高性能云原生向量数据库，支持数十亿向量横向扩展。 |
| [qdrant/qdrant](https://github.com/qdrant/qdrant) | Rust | 35,886 | 面向下一代 AI 的 Rust 向量数据库与搜索引擎，提供托管云服务。以强大的过滤能力和密集嵌入工作负载上的速度著称。 |
| [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | Go | 95,175 | 面向智能体的 RAG 引擎，已演进为 AI 应用的上下文基础设施。其"深度文档"理解方法超越分块级检索，捕捉文档语义全貌。 |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | Python | 157,141 | 将代码库、文档、SQL 结构、PDF 转化为可查询知识图谱——以结构化图遍历取代向量检索，获取更丰富、更确定的上下文。 |
| [mem0ai/mem0](https://github.com/mem0ai/mem0) | Python | 70,067 | AI 智能体的记忆层——跨会话持久化、生产就绪的上下文基础设施。设计为任何智能体框架的即插即用组件。 |
| [topoteretes/cognee](https://github.com/topoteretes/cognee) | Python | 33,842 | 面向智能体的开源记忆平台，使用小模型压缩和持久化长期记忆，零成本。是智能体跨会话积累知识这一需求增长的产物。 |
| [paradedb/paradedb](https://github.com/paradedb/paradedb) | Rust | 9,590 | 在 Postgres 上提供全文检索和向量检索能力的扩展，同时支持结构化数据——使团队无需额外引入独立向量数据库即可获得 RAG 能力。 |

---

## 3. 趋势信号解读

**编码智能体和 MCP 的采用是今日最显著的趋势信号。** `ChromeDevTools/chrome-devtools-mcp`、`cursor/plugins` 以及更广泛的 MCP 生态项目的同时出现，表明 Model Context Protocol 已跨越早期实验阶段，进入了主流标准行列。开发者正将 MCP 服务器作为暴露工具、数据源和 IDE 能力给 LLM 智能体的默认方式——这与 REST API 成为 Web 服务集成默认方式如出一辙。

**生成式 UI 正在成为一个独立的赛道。** `OpenUI`（今日 +231 ★）和 CopilotKit/AG-UI 的工作代表了一个根本性转变：LLM 不再生成 HTML 或 React 代码字符串，而是产出结构化组件树并原生渲染。如果能解决 LLM 生成前端过程中长期存在的可靠性和样式问题，AI 原生 UI 将从hack走向工程化，这是值得持续关注的方向。

**金融 AI 智能体获得了不成比例的社区关注。** `TradingAgents`（趋势榜 +215 ★，总计 125k ★）、`Vibe-Trading`（39k）以及更广泛的量化 AI 集群（Qlib、OpenBB、股票分析相关项目）构成了一个连贯的生态。这既反映了阿尔法生成的高商业价值，也得益于可靠市场数据 API 的可获得性，使得实验性交易智能体的构建具有可操作性。

**记忆和上下文基础设施正在走向成熟。** `mem0`、`cognee`、`claude-mem` 和知识图谱项目（`Graphify`、`OpenViking`）共同发出一个信号：社区已认识到持久化、结构化的记忆对于有实用价值的智能体是不可或缺的——而非亡羊补牢的附件。这是从一次性 LLM 调用向持续性智能体系统演进的健康架构演进。

---

## 4. 社区关注焦点

- **[ollama/ollama](https://github.com/ollama/ollama)** — 本地 LLM 运行时是大多数智能体实验的基石。深度支持 DeepSeek、Qwen 等数十种模型，是从提示词到运行模型最低门槛的路径。关注其即将推出的模型管理和量化特性。

- **[CopilotKit/CopilotKit](https://github.com/CopilotKit/CopilotKit) + [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp)** — MCP 是决定智能体是玩具还是工具的集成层。这两个仓库代表了 MCP 生态的两极（前端 UI 和浏览器调试），它们建立的模式将向整个智能体工具链蔓延。

- **[Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify)** — 基于代码库的知识图谱是向量 RAG 的有力替代方案，因为它保留了确定性的关系上下文。随着智能体被应用于更大规模的工程任务，基于图的检索将与基于嵌入的方案展开日益激烈的竞争。

- **[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)** — 以 268k ★ 位居 GitHub 星标数最高的 AI 智能体项目。其自适应增长架构标志着智能体正从静态的"提问-响应"模式向跨时间积累能力的系统演进——这将是更广泛智能体生态的未来方向。

- **[paradedb/paradedb](https://github.com/paradedb/paradedb)** — 将向量检索嵌入 Postgres，消除了已运行关系型数据库的团队额外引入向量数据库的负担。如果性能基准测试持续改善，中等规模 RAG 工作负载的大多数场景可能不再需要独立的向量数据库。

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*
# AI 开源趋势日报 2026-12-28

> 数据来源: GitHub Trending + GitHub Search API | 生成时间: 2026-12-28 02:20 UTC

---

<think>The user wants me to translate the English technical report into Simplified Chinese. Let me translate it carefully, following all the rules:

1. Output ONLY the translation. No preamble, no explanation, no markdown fences.
2. Preserve the Markdown structure exactly.
3. Keep URLs, project names, slugs, etc. verbatim.
4. Use natural technical Chinese.

Let me go through the report section by section.

The report has:
- Title
- Step 1 — Filtering
- Step 2 — Categorized Top Projects
  - 1. Today's Highlights
  - 🔧 AI Infrastructure table
  - 🤖 AI Agents / Workflows table
  - 📦 AI Applications table
  - 🧠 LLMs / Training table
  - 🔍 RAG / Knowledge table
- 3. Trend Signal Analysis
- 4. Community Hot Spots

Let me translate each section carefully.


Now I'm working through the title and introduction, translating "AI Open Source Trends Report" to "AI 开源趋势报告" and "2026-12-28" stays as-is, then moving into the filtering step where I need to convert "Filtering" to "筛选" and translate the excluded items from the trending list, including the OS rebuild initiative and LinkedIn content related references.

The next section covers today's standout performers, starting with how Agent-Reach made an explosive entrance to the trending list by providing any AI agent with free web browsing capabilities across major platforms, while also noting the convergence of three independent projects addressing the same data processing bottleneck.

Then there's a subsection highlighting infrastructure work — tools like pi-web and Moltskin-Browser that are building out the execution environments agents need to operate in, which signals a growing focus on where and how agents actually run.

Now I'm looking at a table of AI infrastructure projects, starting with open-webui, an open-source web interface built with Svelte that provides a unified way to access local AI models through Ollama and other backends. Looking at MinerU's capabilities, it transforms various document formats into structured markdown and JSON that can be directly consumed by language models. Google's demolab repository provides a collection of skills and prompts for building Gemini demonstrations, showing their commitment to open-source AI development. There's also Moltskin-Browser, which appears to be an infrastructure component for AI systems.

Now I'm reviewing a table of AI agent projects and workflows, starting with ECC, which optimizes agent harness performance across multiple coding assistants like Claude Code and Codex.

Continuing with NousResearch's hermes-agent, an adaptive framework that grows its capabilities over time and represents their flagship open-source agent work. Agent-Reach is emerging as a powerful tool that gives AI agents structured web browsing across major platforms without API costs, and it's gaining significant traction with strong engagement metrics.

Firecrawl handles web knowledge infrastructure by connecting agents to live content and structured knowledge bases, essentially serving as the information backbone for autonomous agents. CopilotKit provides the frontend infrastructure for AI agents with its AG-UI Protocol standard, enabling seamless integration with React, Angular, and mobile platforms. CowAgent implements a multi-agent architecture that plans, executes tools, and continuously improves through memory systems.

Nanobot offers a lightweight, portable personal agent designed for easy deployment across different environments, while pi-web adds a graphical interface to the coding agent for better accessibility.

Looking at the emerging trends, lusor-ai/lusor is building cloud infrastructure for deploying iOS and Android devices at scale specifically for agent testing and execution, particularly targeting mobile agent use cases. Beyond these frameworks, there's significant activity in end-user applications — automated video generation tools like MoneyPrinterTurbo that produce complete HD videos from topics, and AI job search agents like career-ops that handle everything from resume tailoring to interview prep.

The application layer is expanding rapidly with domain-specific agents for finance and content creation. Daily stock analysis platforms now deliver real-time intelligence across multiple markets with zero-cost scheduling, while vibe-based trading agents are reframing asset trading as an autonomous workflow rather than a traditional automated bot. PowerPoint generation tools can create entire decks with charts, animations, and AI-narrated speaker notes, and new AI news services are emerging that generate personalized briefings with bilingual support.

The foundation layer is anchored by transformer models and AI agents that specialize across research, content, sales, and operations — these bridges between LLM capabilities and autonomous task execution are seeing massive community adoption with nearly 190k stars. Meanwhile, evaluation frameworks are consolidating around comprehensive benchmarks that cover knowledge, reasoning, coding, and long-context understanding across dozens of leading models.

For retrieval and knowledge management, knowledge graphs are proving more effective than vector stores for handling complex codebase queries, while lightweight semantic search tools are gaining traction for production RAG systems, and specialized libraries are emerging for Java-based deployments.

The real breakout this week is agent web-browsing — three independent projects tackling the same fundamental pipeline of ingesting live web content, parsing unstructured data, and feeding it to language models.

Beyond that, the community is shifting focus toward agent execution environments: tools like browser sandboxes, GUI wrappers for CLI agents, and cloud infrastructure for testing agents across devices are all gaining traction, reflecting a broader industry move toward giving agents real browser-level capabilities to browse, interact, and execute tasks autonomously.

On the infrastructure side, two platforms have emerged as the dominant open-source application layer, while newer approaches using knowledge graphs and reasoning-based retrieval are challenging the embedding-dependent paradigm that RAG currently relies on — the ecosystem is starting to question its own foundations. The top project by momentum is Panniantong's Agent-Reach, which is gaining traction for enabling agents to access web content without relying on paid APIs.

Looking at the most impactful contributors: Graphify's knowledge graph approach to retrieval is gaining credibility with over 165k stars and is worth exploring for code-intelligence products; open-webui has become the standard interface for local model ecosystems with a plugin architecture that makes it valuable to contribute to; NVIDIA's Warp framework is smaller but notable for bridging differentiable simulation with machine learning training; and dify is emerging as the fastest route to production with strong community support.

Now I'm identifying the remaining two projects to round out the analysis, making sure to use natural Chinese technical language throughout rather than direct translations.
</think>


# AI 开源趋势报告 — 2026-12-28

## 第一步 — 筛选

**从 trending 列表中排除（非 AI 项目）：**
- `HeyPuter/everything` — 通用操作系统重构计划
- `sergebulaev/linkedin-skills` — LinkedIn 内容工具（非 AI 核心）
- `google/or-tools` — 经典运筹学

其余 10 个 trending 项目均与 AI 相关。在 80 个话题列表中，`tensorflow`、`pytorch`、`keras`、`scikit-learn`、`ultralytics`、`supervision`、`tesseract`、`face_recognition`、`Developer-Y/cs-video-courses`、`microsoft/ML-For-Beginners`、`microsoft/AI-For-Beginners` 和 `rasbt/LLMs-from-scratch` 归入 ML 基础类。`ollama`、`huggingface/transformers`、`dify`、`AutoGPT`、`firecrawl`、`ECC` 根据主要功能归入 AI 基础设施或 Agent 类。

---

## 第二步 — 分类项目清单

### 1. 今日亮点

**Agent-Reach** 以 **+1,913 stars** 的单日增量引爆 trending 列表——本次快照中最高的单日信号——它提供了一套 CLI，让任意 AI Agent 能够零费用地读取和搜索 Twitter、Reddit、YouTube、GitHub、Bilibili 和小红书。这意味着新一波 **Agent 网页浏览基础设施** 的到来，绕过了昂贵的有版权搜索 API。与此同时，**MinerU**（+963）和 **crawl4ai**（89,500 总计）也在解决同一个瓶颈：把非结构化的网页和文档内容转化为 LLM 可消费的格式。三个独立项目在同一条 Pipeline（浏览 → 解析 → 注入 → 查询）上汇聚，说明这正是社区正在竞速填补的基础设施缺口。在应用层面，**pi-web**（+200）为 pi 编码 Agent 带来网页 UI，**Moltskin-Browser**（+227）将反检测浏览器封装为 AI Agent 的运行时原语——两者都指向 **Agent 执行环境** 作为一个新兴的子类别。

---

### 🔧 AI 基础设施

| 项目 | 语言 | Stars（总计 / 今日） | 简介 |
| :--- | :--- | ---: | :--- |
| [open-webui/open-webui](https://github.com/open-webui/open-webui) | Svelte | 162,274 | 统一接入 Ollama、OpenAI API 等后端的用户友好型网页界面，已成为自托管部署的事实标准本地 AI 前端。 |
| [langchain-ai/langchain](https://github.com/langchain-ai/langchain) | Python | 151,264 | 主导性的 Agent 工程框架，提供 Chains、Tools、Memory 和 RAG 原语，涵盖数十家 LLM 提供商。 |
| [langgenius/dify](https://github.com/langgenius/dify) | Python | 163,842 | 协作式 LLM 应用工作台，用于在生产环境中构建、部署和迭代 RAG Pipeline 与 Agent 工作流。 |
| [ollama/ollama](https://github.com/ollama/ollama) | Go | 191,642 | 本地模型运行时，已成为开发者在任意机器上快速启动 Llama、DeepSeek、Qwen、Gemma 等数十种开放权重模型的标准方案。 |
| [crawl4ai](https://github.com/unclecode/crawl4ai) | Python | 89,500 | 专为 LLM 消费设计的开源 AI 原生网页爬虫，可提取并结构化网页内容；亦提供托管 API（每月 1,000 免费额度）。 |
| [opendatalab/MinerU](https://github.com/opendatalab/MinerU) | Python | 963（+963 今日） | 将 PDF、Office 文档和复杂文档直接转化为 LLM 可消费的 markdown/JSON，用于 Agent 化 RAG Pipeline。 |
| [google-gemini/demolab](https://github.com/google-gemini/demolab) | JavaScript | 504（+504 今日） | Google 用于构建和复现 Gemini 模型演示的技能、提示词和脚本库——标志着对 Gemini 开源生态的深化投入。 |
| [yushui2022/Moltskin-Browser](https://github.com/yushui2022/Moltskin-Browser) | Python | 227（+227 今日） | 内置隔离配置和代理支持的抗检测 Chromium 分支，专为 AI Agent（Claude、GPT、Codex、MCP）打造的本地运行时环境。 |

---

### 🤖 AI Agent / 工作流

| 项目 | 语言 | Stars（总计 / 今日） | 简介 |
| :--- | :--- | ---: | :--- |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | JavaScript | 330,479 | Agent 工具链性能优化系统，为 Claude Code、Codex、Cursor 等平台增加技能、本能、Memory、安全和研发优先工作流。 |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | Python | 276,714 | 自适应 Agent 框架，随时间积累能力； NousResearch 的旗舰项目，也是 star 数最高的 Agent 项目之一。 |
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | Python | 126,902（+1,913 今日） | 通过单一 CLI 让 AI Agent 结构化浏览 Twitter、Reddit、YouTube、GitHub、Bilibili、小红书——零 API 费用；今日 star 增量最大。 |
| [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | TypeScript | 224,640 | Web 知识基础设施，连接 Agent 与实时网页内容和 Alexandria 结构化知识库；定位为 Agent 的"大脑营养"。 |
| [CopilotKit/CopilotKit](https://github.com/CopilotKit/CopilotKit) | TypeScript | 39,426 | 面向 Agent 和生成式 UI 的前端技术栈，包含 AG-UI Protocol 标准；桥接 App 内 Agent 动作与 React、Angular 及移动端前端。 |
| [zhayujie/CowAgent](https://github.com/zhayujie/CowAgent) | Python | 48,545 | 开源个人 AI 助手，采用多 Agent、多模型、多渠道架构；可规划任务、调用工具，并通过 Memory 自我演进。 |
| [HKUDS/nanobot](https://github.com/HKUDS/nanobot) | Python | 51,038 | 香港大学数据科学实验室出品的轻量级开源个人 Agent；设计注重可移植性和跨环境易部署性。 |
| [agegr/pi-web](https://github.com/github.com/agegr/pi-web) | TypeScript | 200（+200 今日） | pi 编码 Agent 的网页 UI，将命令行 Agent 带入了浏览器交互时代；反映出市场对 CLI Agent 图形界面的强烈需求。 |
| [lusor-ai/lusor](https://github.com/lusor-ai/lusor) | TypeScript | 58（+58 今日） | 在云端大规模部署真实 iOS 和 Android 设备用于 Agent 测试和执行的平台——瞄准移动端 Agent 场景。 |

---

### 📦 AI 应用

| 项目 | 语言 | Stars（总计 / 今日） | 简介 |
| :--- | :--- | ---: | :--- |
| [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) | Python | 151,075 | LLM 驱动的自动化高清短视频生成器——输入主题或关键词，即可产出包含文案、配音和视觉素材的完整视频。 |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | JavaScript | 91,065 | 开源 AI 求职 Agent，可根据简历对岗位评分、定制简历和求职信、准备面试并追踪申请进度——运行于 Claude Code 或 Codex。 |
| [0x0funky/agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge) | Python | 770（+770 今日） | 将自然语言请求转化为 2D 游戏美术资源的 Agent 技能——角色、动画、地图均可生成，现已支持搭建完整可玩的网页游戏。 |
| [Thysrael/Horizon](https://github.com/Thysrael/Horizon) | Python | 1,579（+1,579 今日） | 个人 AI 新闻雷达，生成中英双语每日简报；以消费级易用性和强劲的早期增长势头值得关注。 |
| [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | Python | 78,880 | 多市场股票智能平台，由 LLM 驱动：实时行情、资讯、决策看板、自动推送——零成本定时运行。 |
| [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | Python | 44,324 | 香港大学数据科学实验室出品的个人交易 Agent；将股票/资产交易重新定位为 Agent 工作流而非传统 Bot。 |
| [hugohe3/ppt-master](https://github.com/hugohe3/ppt-master) | Python | 87,249 | 从文档或主题生成原生 PowerPoint 演示文稿的 AI——包含原生形状、图表、动画和 AI 旁白。 |

---

### 🧠 大模型 / 训练

| 项目 | 语言 | Stars（总计 / 今日） | 简介 |
| :--- | :--- | ---: | :--- |
| [huggingface/transformers](https://github.com/huggingface/transformers) | Python | 170,423 | 覆盖文本、视觉、音频和多模态领域 SOTA 模型的事实标准模型定义库——同时支持推理和训练。 |
| [Significant-Gravitas/AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) | Python | 188,779 | 组建专业 Agent 团队分别负责研究、内容、销售和运营；桥接 LLM API 与自主任务执行之间的鸿沟。 |
| [f/prompts.chat](https://github.com/f/prompts.chat) | MDX | 181,674 | 社区提示词仓库（原 Awesome ChatGPT Prompts），支持自托管；是提示词工程生态的权威资源。 |
| [open-compass/opencompass](https://github.com/open-compass/opencompass) | Python | 7,725 | 全方位 LLM 评测平台，覆盖 100+ 数据集，涉及知识、推理、代码、长上下文和安全维度——支持 DeepSeek、Qwen、GLM 等主流模型。 |
| [galilai-group/stable-pretraining](https://github.com/galilai-group/stable-pretraining) | Python | 417 | 面向基础模型和世界模型的轻量可扩展预训练库，重点解决大规模训练的复现性问题。 |

---

### 🔍 RAG / 知识管理

| 项目 | 语言 | Stars（总计 / 今日） | 简介 |
| :--- | :--- | ---: | :--- |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | Python | 165,627 | 将代码库、文档、SQL Schema 和 PDF 转化为可查询的知识图谱——使用确定性 AST 解析，以图谱边替代向量存储进行 RAG。 |
| [open-webui/open-webui](https://github.com/open-webui/open-webui) | Svelte | 162,274 | 同时列入基础设施类；是本地 Ollama 部署的首选 RAG 用户界面。 |
| [langchain-ai/langgraph](https://github.com/langchain-ai/langgraph) | Python | 46,878 | 在 LangChain 之上构建有状态的多 Agent 工作流——复杂 RAG 和 Agent 场景的生产级编排方案。 |
| [milvus-io/milvus](https://github.com/milvus-io/milvus) | Go | 46,961 | 云原生向量数据库，专为大规模高性能 ANN 检索构建；是生产级 RAG 向量存储的首选。 |
| [meilisearch/meilisearch](https://github.com/meilisearch/meilisearch) | Rust | 60,347 | 超高速搜索 API，具备 AI 驱动的混合搜索（关键词 + 语义）能力——越来越多地被用作支持向量功能的轻量级搜索替代方案。 |
| [VectifyAI/PageIndex](https://github.com/VectifyAI/PageIndex) | Python | 41,433 | 完全抛弃向量存储、依赖推理式 RAG 的文档索引方案——是对嵌入依赖型架构的一次激进赌注。 |
| [topoteretes/cognee](https://github.com/topoteretes/cognee) | Python | 34,232 | Agent 的 AI Memory 层——管理结构化知识、压缩上下文、跨会话检索相关信息，实现 Agent 的持续记忆能力。 |
| [langchain4j/langchain4j](https://github.com/langchain4j/langchain4j) | Java | 13,570 | Java/JVM 生态的 LLM 应用、RAG 和 Agent 库——原生集成 Quarkus 和 Spring Boot，填补企业 Java 领域的空缺。 |
| [neuml/txtai](https://github.com/neuml/txtai) | Python | 13,911 | 一体化 AI 框架，融合语义搜索、LLM 编排和语言模型工作流——是 Python 原生的多合一 RAG 方案。 |

---

## 3. 趋势信号分析

**Agent 网页浏览是今日的突破性主题。** 三个独立项目——Agent-Reach（+1,913）、crawl4ai（89,500 总计）和 MinerU（+963）——都在瞄准同一条 Pipeline：摄入实时网页、解析非结构化内容、输送给 LLM。Agent-Reach 惊人的 +1,913 单日 star 增量是本次快照中最强的社区信号。这不是模型能力的故事，而是 **Agent 化 I/O 问题**——让 Agent 能够感知互联网并在没有昂贵专有 API 的情况下与之交互。

第二个明确信号是 **Agent 执行环境** 正在成为一个独立子类别。Moltskin-Browser（Agent 反检测浏览器）、pi-web（编码 Agent GUI）和 lusor-ai/lusor（Agent 云端移动设备）同日登场。社区不再满足于返回 JSON 的 Agent 框架——它需要 **运行时沙箱**，让 Agent 以浏览器级保真度浏览、点击、输入和执行。这直接映射了行业在前沿模型工具调用能力提升后向 Agent 计算转型的大趋势。

在基础设施层面，**open-webui**（162k ⭐）和 **dify**（163k ⭐）正在汇聚为两个主导的开源应用平台，而 **Graphify** 的知识图谱替代向量方案和 **PageIndex** 的无向量 RAG 代表了嵌入依赖型检索领域的一场新兴但意义深远的反主流运动。RAG 生态正在开始质疑自身的基础。

---

## 4. 社区热点项目

- **[Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach)** — 今日动量最高的项目。如果你在构建需要网页访问能力的 Agent，这个零 API 费用的 CLI（覆盖 Twitter、Reddit、YouTube、GitHub、Bilibili、小红书）是目前最快的上手路径。关注其 MCP Server 集成和更广泛的信源覆盖。
- **[Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify)** — 确定性 AST 解析 + 知识图谱 RAG 消除了代码库检索中依赖语义搜索导致的幻觉问题。以 165k stars 的体量，它已跨越主流可信度的门槛；值得在任意代码智能产品中与向量存储 RAG 进行对比评估。
- **[open-webui/open-webui](https://github.com/open-webui/open-webui)** — 已成为整个本地/开放模型生态的 UI 事实标准层。其插件架构和 Ollama 优先的设计使其成为自托管 AI 界面的参考实现；为其 RAG 和多模态功能做贡献杠杆效应极高。
- **[NVIDIA/warp](https://github.com/NVIDIA/warp)** — Python 生态下的 GPU 加速仿真与机器人框架。虽然 star 增速不大，但它代表了可微仿真与 ML 训练的交汇点——随着行业推进用于 Agent 训练的物理世界建模，这个方向正在获得关注。
- **[langgenius/dify](https://github.com/langgenius/dify)** — 以协作式可视化编辑器、多模型支持、云端/自托管部署能力弥合了从原型到生产的鸿沟。163k stars 与强劲的近期活跃度使其成为团队将 LLM 应用投产的最快路径，无需自建编排层。

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*
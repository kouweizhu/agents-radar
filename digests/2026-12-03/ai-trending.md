# AI 开源趋势日报 2026-12-03

> 数据来源: GitHub Trending + GitHub Search API | 生成时间: 2026-12-02 17:47 UTC

---

<think>The user wants me to translate the entire AI Open Source Trends Report into Simplified Chinese, following the rules provided. Let me translate it carefully, maintaining the Markdown structure, tables, formatting, and using natural technical Chinese.

Let me go through this section by section.
</think>


# AI 开源趋势报告 — 2026-12-03

## 第一步 — 筛选与去重

将今日 GitHub trending 列表（16 个仓库）与 AI 主题搜索结果（82 个仓库）交叉比对，排除重复项并提取真正的 AI/ML 项目。非 AI 项目已排除：`nginx`、`AFFiNE`、`Ghost-Downloader-3`、`app-store-compliance`、`diagram-design`。

---

## 第二步 — 分类

### 🔧 AI 基础设施

| 项目 | 语言 | Stars（总计 / 今日新增）| 简介 |
| :--- | :--- | ---: | :--- |
| [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | TypeScript | 215,128 (+842) | 知识基础设施，将 AI 智能体与实时网络及结构化知识库相连；弥合了无状态 LLM 与实时可抓取数据之间的鸿沟。 |
| [openvinotoolkit/openvino](https://github.com/openvinotoolkit/openvino) | C++ | — (+157) | 英特尔开源工具包，用于在 CPU、GPU 和边缘设备上优化和部署 AI 推理；是实现生产环境 LLM 服务免受供应商锁定影响的关键组件。 |
| [ollama/ollama](https://github.com/ollama/ollama) | Go | 188,870 | 本地 LLM 推理运行时，已成长为自托管模型的事实标准（Kimi、GLM、MiniMax、DeepSeek、Qwen、Gemma）；无需云端依赖即可实现零配置本地 AI。 |
| [browser-use/browser-use](https://github.com/browser-use/browser-use) | Python | 122,574 | 开源浏览器智能体基础设施，让 LLM 能够自主导航并与网页交互；是大规模智能体化网页自动化领域的基础组件。 |
| [langchain-ai/langchain](https://github.com/langchain-ai/langchain) | Python | 150,301 | 智能体工程平台，提供链、工具、记忆和 RAG 的可组合原语；仍是 LLM 应用开发领域占主导地位的 Python 框架。 |

---

### 🤖 AI 智能体 / 工作流

| 项目 | 语言 | Stars（总计 / 今日新增）| 简介 |
| :--- | :--- | ---: | :--- |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | Python | 267,738 | 一个与你共同成长的智能体 — 生态系统中星标数最高的 AI 智能体仓库，承载了"智能体即伙伴"的理念，具备长时记忆和自我改进循环。 |
| [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything) | Python | — (+578) | "让所有软件都具备智能体原生能力" — 一个将任意 CLI 工具封装为 MCP 兼容智能体技能的框架，大幅扩展了 AI 智能体的调用范围。 |
| [obra/superpowers](https://github.com/obra/superpowers) | Shell | — (+975) | 智能体技能框架及软件开发方法论；今日星标增速最强（+975 ★），表明社区强烈渴望比即兴提示工程更结构化的智能体工作流。 |
| [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills) | TypeScript | — (+399) | 遵循开放 Agent Skills 标准的智能体技能库，兼容 Antigravity、Gemini CLI、Claude Code 和 Cursor；预示着跨平台技能可移植性正成为业界关注的新焦点。 |
| [CopilotKit/CopilotKit](https://github.com/CopilotKit/CopilotKit) | TypeScript | 39,094 | 前端智能体和生成式 UI 技术栈，包含 AG-UI 协议；将 LLM 智能体与生产级 React/Angular/Slack 应用连接起来。 |
| [langgenius/dify](https://github.com/langgenius/dify) | Python | 162,298 | 智能体化 RAG 管道和 LLM 编排的可视化工作流构建器，支持云端、VPC 或私有化部署；让非工程师也能编排生产级 AI 工作流。 |
| [Significant-Gravitas/AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) | Python | 188,252 | 定义了智能体这一赛道的开创性自主智能体项目；如今正走向成熟，为每个人提供易于上手的 AI 工具以供构建。 |

---

### 📦 AI 应用

| 项目 | 语言 | Stars（总计 / 今日新增）| 简介 |
| :--- | :--- | ---: | :--- |
| [zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip) | Python | — (+793) | OpusClip 的开源替代方案 — 本地优先的 AI 视频剪辑工具，支持自动生成字幕、封面及多平台文案（抖音、小红书、TikTok、YouTube Shorts）；今日星标增速位居榜首。 |
| [cursor/plugins](https://github.com/cursor/plugins) | TypeScript | — (+232) | Cursor IDE 官方插件规范及插件集合；预示着插件生态正成为 AI 编程助手差异化竞争的新战场。 |
| [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | Python | — (+691) | AI 智能体技能，可综合 Reddit、X、YouTube、HN、Polymarket 及全网信息生成有据可查的摘要；代表了"智能体即研究员"这一用例正在快速普及。 |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | JavaScript | 86,135 | 开源 AI 求职智能体，可根据简历评估岗位匹配度、生成 ATS 友好简历和求职信，并追踪申请进度；一款高实用价值的垂直领域 AI 智能体，拥有 86k Stars。 |
| [hugohe3/ppt-master](https://github.com/hugohe3/ppt-master) | Python | 81,977 | AI 驱动 PowerPoint 生成器，支持原生形状、过渡动画、动效及图表，可根据任意文档或主题生成演示文稿；将文档理解与企业生产力工具打通。 |
| [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) | Python | 147,259 | 输入主题或关键词即可自动生成高清短视频的 AI 工具，结合视觉工作流；是多模态 LLM 管道用于内容创作的生产级范例。 |
| [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | Python | — (+1,593) | Claude Code 漏洞挖掘与红队技能包 — 包含 85 项技能、16 条斜杠命令、681 种跨 24 类的漏洞模式；今日星标增量第一（+1,593 ★）。 |
| [open-webui/open-webui](https://github.com/open-webui/open-webui) | Svelte | 160,068 | 面向 Ollama、OpenAI API 等多种后端的用户友好型 AI 界面；目前星标数最高的开源 ChatGPT 前端替代品，社区生态活跃。 |

---

### 🧠 大语言模型 / 训练

| 项目 | 语言 | Stars（总计 / 今日新增）| 简介 |
| :--- | :--- | ---: | :--- |
| [jingyaogong/minimind](https://github.com/jingyaogong/minimind) | Python | 74,734 (+557) | 2 小时从零训练一个 64M 参数 LLM — 民主化里程碑，证明无需超算基础设施也能进行有意义的模型训练。 |
| [open-compass/opencompass](https://github.com/open-compass/opencompass) | Python | 7,664 | LLM 评测平台，覆盖 100 余个数据集，横跨知识、推理、编程、科学和安全维度，评测 OpenAI、Anthropic、Gemini、Qwen、GLM、DeepSeek 等模型。 |
| [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch) | Jupyter Notebook | 109,457 | 从零实现类 ChatGPT LLM 的权威教程，用 PyTorch 从头构建；为开发者社区架起理论与实践之间的桥梁。 |
| [0xPlaygrounds/rig](https://github.com/0xPlaygrounds/rig) | Rust | 9,358 | 用 Rust 构建模块化、可扩展的 LLM 应用 — 表明在 Python 占主导的技术栈之外，社区对内存安全、高性能 LLM 基础设施的兴趣日益增长。 |
| [skyzh/tiny-llm](https://github.com/skyzh/tiny-llm) | Python | 5,830 | 在 Apple Silicon 上学习 LLM 推理系统 — 一个面向系统工程师的小型 vLLM + Qwen 实现，旨在揭开生产推理的神秘面纱。 |

---

### 🔍 RAG / 知识管理

| 项目 | 语言 | Stars（总计 / 今日新增）| 简介 |
| :--- | :--- | ---: | :--- |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | Python | 156,202 | 通过确定性 AST 解析将代码库、文档、SQL 结构、PDF 转化为可查询知识图谱；让代码智能 RAG 摆脱向量数据库的依赖。 |
| [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | Go | 95,062 | 面向智能体的 RAG 引擎，现已演化为上下文基础设施；支持深度文档理解，适用于企业级检索场景。 |
| [run-llama/llama_index](https://github.com/run-llama/llama_index) | Python | 53,110 | AI 文档处理平台 — Python 中仅次于 LangChain 的第二大构建生产级 RAG 管道的框架，提供结构化索引能力。 |
| [mem0ai/mem0](https://github.com/mem0ai/mem0) | Python | 69,942 | AI 智能体的记忆层 — 即插即用的持久化上下文基础设施；直击当前智能体可靠性受限的核心问题——长时记忆。 |
| [meilisearch/meilisearch](https://github.com/meilisearch/meilisearch) | Rust | 60,087 | 极速搜索引擎，支持 AI 驱动的混合（关键词 + 语义）搜索；越来越多地被用作专用向量数据库的轻量级替代方案。 |
| [milvus-io/milvus](https://github.com/milvus-io/milvus) | Go | 46,793 | 云原生、高性能向量数据库，支持大规模 ANN 检索；是大规模 RAG 部署的成熟基础设施支柱。 |
| [StarTrail-org/LEANN](https://github.com/StarTrail-org/LEANN) | Python | 13,851 | MLsys 2026 最佳论文奖 — "RAG on Everything"，在快速、准确、100% 隐私保护的个人设备 RAG 上实现了 97% 存储节省；随着边缘 AI 部署规模扩大，这是一项值得关注的突破。 |
| [topoteretes/cognee](https://github.com/topoteretes/cognee) | Python | 33,803 | 开源 AI 记忆平台，利用小模型实现免费的持久化长时记忆；用小模型解决记忆召回问题，无需在每次回忆时消耗昂贵的 LLM 调用。 |
| [volcengine/OpenViking](https://github.com/volcengine/OpenViking) | Python | 43,145 | 自演进上下文数据库，统一了智能体记忆、知识 RAG 和技能；弥合了静态向量检索与动态智能体状态管理之间的鸿沟。 |

---

## 第三步 — 趋势信号分析

**智能体化框架正在爆发。** 今日数据显示了一个不容置疑的信号：按星标增速排名，前四名中有三个是智能体相关项目 — Claude-BugHunter（+1,593）、superpowers（+975）和 last30days-skill（+691）— 全部在最近 24 小时内发布。社区正快速从"LLM 即聊天机器人"迈向"LLM 即自主智能体"，并配备结构化技能、记忆和工具调用能力。

**技能与 MCP 正在成为新的插件标准。** 多个技能框架（stitch-skills、superpowers、last30days-skill、Claude-BugHunter）在同一天的 trending 列表中涌现，表明 Agent Skills 开放标准和 Model Context Protocol（MCP）正在凝聚成一个真正的生态系统。跨 Claude Code、Cursor、Codex、Gemini CLI 和 Antigravity 的兼容性，预示着技能可移植性正成为一等公民。

**面向智能体的基础设施（而非仅 LLM）正在走向成熟。** Firecrawl、OpenViking、cognee 和 mem0ai 都聚焦于同一核心问题：智能体如何获取实时、结构化、持久化的知识？这个"智能体原生知识栈"正是社区当前竞相填补的空缺层。

**Rust 在 AI 基础设施领域持续发力。** `rig`（Rust 版 LLM 应用）和 `meilisearch` / `qdrant`（Rust 版向量搜索）都指向一个趋势：在 Python 占主导的技术栈之外，社区正转向内存安全、高性能的 AI 基础设施，以满足生产级可靠性需求。

**模型训练的民主化是一个持续的主题。** Minimind（2 小时训练 64M LLM）和 LLMs-from-scratch（109k Stars）表明，社区不仅关注模型消费，也高度重视低门槛的模型训练和理解能力。

---

## 第四步 — 社区热点

- 🔥 **[elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter)** — 今日增速最快的仓库；预示着 AI 驱动的安全红队挖掘漏洞能力正深度集成到编程智能体中，这是一次重大转向。
- 🔥 **[obra/superpowers](https://github.com/obra/superpowers)** — 智能体技能框架，单日斩获 +975 Stars；值得关注其在定义下一代结构化软件开发方法论方面的潜力。
- 🔥 **[zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip)** — AI 视频剪辑是一个突破性的垂直用例；793 星的单日增速反映了创作者经济对本地化、无订阅 AI 工具的巨大需求。
- 💡 **[HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything)** — 让每个 CLI 工具都具备智能体原生能力是一个低投入、高产出的策略；如果 MCP 采用加速，这有望成为基础设施级标配工具。
- 💡 **[StarTrail-org/LEANN](https://github.com/StarTrail-org/LEANN)** — MLsys 2026 最佳论文；个人设备 RAG 节省 97% 存储空间是一项突破，随着边缘 AI 部署规模扩大，值得持续跟踪。

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*
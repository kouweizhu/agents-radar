# AI 开源趋势日报 2026-12-23

> 数据来源: GitHub Trending + GitHub Search API | 生成时间: 2026-12-23 02:50 UTC

---

<think>The user wants me to translate an English technical report about AI Open Source Trends into Simplified Chinese. Let me go through the content carefully and translate it while following the rules:

1. Output ONLY the translation - no preamble, no explanation, no markdown fences
2. Preserve the Markdown structure exactly: headings, tables, lists, blockquotes, bold/italic, horizontal rules, emoji
3. Keep URLs, link targets, code spans, code blocks, numbers, dates verbatim
4. Keep project names, repository slugs, usernames, version tags, file paths and API/config identifiers in their original form
5. Use natural technical Chinese, the register of a Chinese developer newsletter

Let me translate section by section:

**Title and date:**
"AI Open Source Trends Report" → "AI 开源趋势报告"
"Date: 2025-12-23" → "日期：2025-12-23"
"Data Sources: GitHub Trending + AI Topic Search" → "数据来源：GitHub Trending + AI 主题搜索"

**Section 1: Today's Highlights**

"The open-source AI ecosystem is experiencing a notable surge in **computer-use agents and agent skill marketplaces**." → "开源 AI 生态正在经历一场显著的爆发：**计算机操控型 Agent 和 Agent 技能市场**成为核心驱动力。"

Let me continue translating all sections carefully.

Key terms to translate consistently:
- AI → AI（保持不变，AI 在中文技术社区已是标准用语）
- agent / AI agent → Agent（保持英文，在中文技术社区已是标准）
- LLM → LLM（保持英文）
- RAG → RAG（保持英文）
- computer-use agent → 计算机操控型 Agent
- skill marketplace / skill composability → 技能市场 / 技能可组合性


- trending → 热门
- stars → Star（保持英文，GitHub 用语）
- coding agent → 编程 Agent
- inference → 推理/推理服务
- model hub → 模型库
- pretrained checkpoint → 预训练检查点
- vector store / vector database → 向量数据库
- knowledge graph → 知识图谱
- AST parsing → AST 解析
- hallucination → 幻觉
- production → 生产环境/生产级
- infrastructure → 基础设施
- distributed file system → 分布式文件系统
- training workload → 训练负载
- inference workload → 推理负载
- storage bottleneck → 存储瓶颈
- agent loop → Agent 循环
- TUI → TUI（终端用户界面，保持英文）
- CLI → CLI（命令行界面，保持英文）
- harness → 框架/测试框架
- toolchain → 工具链
- embedding model → 向量模型/嵌入模型
- ANN search → ANN 搜索（近似最近邻搜索）
- full-text search → 全文搜索
- hybrid search → 混合搜索
- retrieval → 检索
- agentic RAG → Agent 驱动的 RAG
- multimodal → 多模态
- text-to-video → 文生视频/文字转视频
- face swap → 换脸
- deepfake → 深度伪造
- web scraping → 网页抓取
- knowledge extraction → 知识抽取
- evaluation platform → 评测平台
- foundation model → 基座模型/基础模型
- world model → 世界模型
- reproducibility → 可复现性
- benchmark → 基准测试
- dataset → 数据集
- ATS-friendly → ATS 友好（简历筛选系统）
- CV → 简历/CV
- parametric human model → 参数化人体模型
- perception stack → 感知系统

Now I'll translate the entire document with these consistent terms.
</think>


# AI 开源趋势报告

**日期：** 2025-12-23 | **数据来源：** GitHub Trending + AI 主题搜索

---

## 1. 今日要点

开源 AI 生态正在经历一场显著的爆发：**计算机操控型 Agent 和 Agent 技能市场**成为核心驱动力。NVIDIA 的 NOCA（今日 2,518★）标志着企业对桌面自动化 Agent 的大力投入，而技能合集的大量涌现——sickn33/agentic-awesome-skills（828★）、google/skills（117★）、MengTo/Skills（920★）——表明**技能可组合性**正在成为一等公民的设计模式。Google Research 的 GNM（今日 2,312★）引入了用于感知系统的参数化人体模型，这是文本 AI 之外的一个新兴前沿领域。DeepSeek 的 3FS 持续强劲表现（今日 568★）凸显了 AI 原生存储基础设施日益受到重视，而 Deep-Live-Cam（今日 417★）则表明实时视频操控工具对开发者依然极具吸引力，尽管存在伦理争议。

---

## 2. 各分类热门项目

### 🔧 AI 基础设施

| 项目 | 语言 | Star 数（总计 / 今日） | 简介 |
| :--- | :--- | ---: | :--- |
| [ollama/ollama](https://github.com/ollama/ollama) | Go | 191,099 | 自托管 LLM 推理引擎，支持 100+ 模型，包括 DeepSeek、Qwen、Gemma。本地模型部署的事实标准，CLI 简洁易用。 |
| [huggingface/transformers](https://github.com/huggingface/transformers) | Python | 170,172 | 文本、视觉、音频和多模态机器学习的权威模型库。提供数千个预训练检查点的 SOTA 推理和训练能力。 |
| [deepseek-ai/3FS](https://github.com/deepseek-ai/3FS) | C++ | 0（+568 今日） | 为 AI 训练和推理工作负载打造的高性能分布式文件系统，解决大规模场景下的存储瓶颈问题。 |
| [earendil-works/pi](https://github.com/earendil-works/pi) | TypeScript | 0（+321 今日） | 统一 LLM API 封装器，内置 Agent 循环、TUI 和编程 Agent CLI——轻量级的 Rust/TypeScript 方案，对标更重量级的 Agent 框架。 |
| [1jehuang/jcode](https://github.com/1jehuang/jcode) | Rust | 0（+338 今日） | 用 Rust 编写的高性能编程 Agent 框架，针对重度多 Agent 开发工作流优化，内置记忆和安全原语。 |

### 🤖 AI Agent / 工作流

| 项目 | 语言 | Star 数（总计 / 今日） | 简介 |
| :--- | :--- | ---: | :--- |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | Python | 275,528 | 不断成长的 Agent 系统，支持技能扩展、记忆和安全特性。以"与你共同成长的 Agent"理念著称，具备生产级可用性。 |
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | Python | 123,011 | 赋予 AI Agent "眼睛"来浏览 Twitter、Reddit、YouTube、GitHub、Bilibili、小红书的 Web 感知 Agent——无需 API 费用。 |
| [langgenius/dify](https://github.com/langgenius/dify) | Python | 163,560 | Agent 驱动的 RAG 流程和 AI 应用可视化编排平台；支持云端、VPC 或私有化部署，适用于团队级生产交付。 |
| [CopilotKit/CopilotKit](https://github.com/CopilotKit/CopilotKit) | TypeScript | 39,383 | 前端 AI Agent 和生成式 UI 技术栈，基于 AG-UI 协议——支持 React、Angular 和移动端集成，方便在应用中嵌入 AI。 |
| [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | Python | 42,491（+838 今日） | 融合多源市场数据、实时新闻、决策看板和自动化通知的个人交易 Agent——零成本实现。 |
| [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) | Python | 0（+828 今日） | 3,913+ 可复用的 AI Agent 技能，覆盖 Claude Code、Codex、Cursor 和 Gemini CLI，支持本地目录发现和 Agent 自主选择。 |
| [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | Go | 63 | 阿里大规模验证的确定性 + LLM 混合 Agent 代码审查工具——精确的逐行注释，内置安全规则集（NPE、XSS、SQL 注入）。 |

### 📦 AI 应用

| 项目 | 语言 | Star 数（总计 / 今日） | 简介 |
| :--- | :--- | ---: | :--- |
| [NVIDIA/NOCA](https://github.com/NVIDIA/NOCA) | Python | 0（+2,518 今日） | NVIDIA 开源的计算机操控型 Agent，支持桌面、浏览器和终端工作流，在隔离的目标机器上运行——企业级 Agent 布局的强烈信号。 |
| [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) | Python | 150,370 | 从主题/关键词自动生成高清短视频的 AI 工作流——打通了内容创作与 LLM 自动化的完整链路。 |
| [hacksider/Deep-Live-Cam](https://github.com/hacksider/Deep-Live-Cam) | Python | 0（+417 今日） | 单图实时换脸和一键视频深度伪造——证明了面向开发者的易用实时视频操控已经触手可及。 |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | JavaScript | 90,122 | 开源 AI 求职 Agent，根据简历评分岗位、生成 ATS 友好简历，并在 Claude Code 中追踪求职进度。 |
| [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | TypeScript | 223,157 | AI 原生网页抓取和知识抽取基础设施——为 Agent 连接实时网络和结构化知识库。 |

### 🧠 LLM / 训练

| 项目 | 语言 | Star 数（总计 / 今日） | 简介 |
| :--- | :--- | ---: | :--- |
| [jingyaogong/minimind](https://github.com/jingyaogong/minimind) | Python | 77,718 | 2 小时从零训练你自己的 64M LLM——理解 LLM 架构和训练流程的最快路径。 |
| [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch) | Jupyter Notebook | 110,398 | 从零实现类 ChatGPT LLM 的 PyTorch 逐步指南——理解 Transformer 语言模型的权威学习资源。 |
| [galilai-group/stable-pretraining](https://github.com/galilai-group/stable-pretraining) | Python | 413 | 轻量、可扩展的基座模型和世界模型预训练库——解决大规模训练的可复现性难题。 |
| [open-compass/opencompass](https://github.com/open-compass/opencompass) | Python | 7,712 | 全面的 LLM 评测平台，支持 100+ 数据集和来自 OpenAI、Anthropic、DeepSeek、Qwen 等的模型。 |

### 🔍 RAG / 知识管理

| 项目 | 语言 | Star 数（总计 / 今日） | 简介 |
| :--- | :--- | ---: | :--- |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | Python | 164,052 | 将代码库、文档、SQL schema 和 PDF 转化为可查询知识图谱——通过确定性 AST 解析实现，无需向量数据库。 |
| [open-webui/open-webui](https://github.com/open-webui/open-webui) | Svelte | 161,777 | 易用的 AI 界面，支持 Ollama 和 OpenAI API——私有化本地 AI 部署的热门选择。 |
| [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | Go | 95,806 | Agent 原生的 RAG 引擎，现已演进为上下文基础设施——支持复杂文档理解与多跳推理。 |
| [milvus-io/milvus](https://github.com/milvus-io/milvus) | Go | 46,934 | 云原生的向量数据库，支持生产级规模 ANN 搜索——RAG 系统的底层基础设施。 |
| [meilisearch/meilisearch](https://github.com/meilisearch/meilisearch) | Rust | 60,292 | 极速搜索引擎，支持 AI 驱动的混合搜索——打通了传统全文检索和向量检索的边界，部署对开发者极为友好。 |
| [StarTrail-org/LEANN](https://github.com/StarTrail-org/LEANN) | Python | 13,878 | [MLsys2026 最佳论文] 万物皆可 RAG，存储节省 97% 的同时保持快速、准确、100% 私有本地执行。 |

---

## 3. 趋势信号分析

**计算机操控型 Agent 已率先突围，成为当前最核心的主题。** NVIDIA NOCA 以爆炸性的 2,518★ 首日成绩登场，是今日榜单上最强的单日信号，表明行业正在从聊天界面迈向完整的桌面自动化。这与 OpenAI 的 Computer Use API 和 Anthropic 的 Claude Agent 能力方向一致——开源社区正在奋力让这些能力民主化。

**"技能市场"模式正在成型。** sickn33/agentic-awesome-skills（3,913+ 技能）、google/skills、MengTo/Skills 等技能合集的涌现，说明行业正在从单体 Agent 向可组合技能系统转型。开发者正在构建可复用、可发现的技能库，供 Agent 选择和串联——这类似于 npm 当年如何革新了 JavaScript 开发。

**Rust 驱动的 Agent 工具链正在积蓄势能。** 1jehuang/jcode、meilisearch、lancedb 等项目表明 Rust 正在被采用于性能关键的 AI 基础设施（Agent 框架、向量数据库、搜索引擎）。这反映出社区正从 Python 主导的原型阶段走向生产级工具的成熟。

**AI 原生工作负载专用基础设施正在萌芽。** DeepSeek 的 3FS 分布式文件系统解决了一个真实瓶颈：传统存储并非为 AI 的顺序读、频繁 checkpoint 的工作模式而设计。可以预见，随着模型规模进一步扩大，更多专用 AI 基础设施（编译器、网络、存储）将相继涌现。

---

## 4. 社区关注热点

- **[NVIDIA/NOCA](https://github.com/NVIDIA/NOCA)** — 首个企业级开源计算机操控型 Agent；关注其生态扩展和企业采纳路径。
- **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** — 技能可组合性正在成为 Agent 架构的主流范式；在此贡献技能可即时触达数千名 Agent 用户。
- **[StarTrail-org/LEANN](https://github.com/StarTrail-org/LEANN)** — RAG 存储节省 97% 是一个突破性指标；若论文（MLsys2026 最佳论文）经得住验证，预计将快速集成进生产流水线。
- **[earendil-works/pi](https://github.com/earendil-works/pi) + [1jehuang/jcode](https://github.com/1jehuang/jcode)** — Rust 驱动的 Agent 工具链预示着向生产级、内存安全的框架演进；该赛道的先行者将塑造新兴标准。
- **[Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify)** — 知识图谱替代向量数据库是 RAG 领域的一个引人注目的方案；确定性 AST 解析消除了对向量模型的依赖，从根本上降低幻觉风险。

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*
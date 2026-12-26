# AI 开源趋势日报 2026-12-26

> 数据来源: GitHub Trending + GitHub Search API | 生成时间: 2026-12-26 02:35 UTC

---

<think>The user wants me to translate this English technical report into Simplified Chinese. Let me carefully translate it while preserving all the Markdown structure, tables, formatting, and keeping all technical identifiers, URLs, etc. as-is.

Let me go through this section by section.
</think>


# AI 开源趋势报告

**日期：** 2025年12月26日
**数据来源：** GitHub Trending + AI Topic Search（80个仓库去重）

---

## 一、今日精选

今日 AI 开源生态正迎来一波显著的 **Agent 基础设施** 热潮，让 AI 能够控制外部工具和系统的项目正在快速崛起。**dsh-Go**（今日新增 2,375 stars）尤为突出——这是一个面向移动端的 Agent 框架，支持 DeepSeek/Claude Code 在手机上本地运行，同时可远程控制电脑，是一个很有吸引力的边缘计算叙事。**t3code**（今日新增 1,281 stars）则满足了跨设备统一 AI CLI 控制的需求，反映了 Ambient AI（环境 AI）访问的趋势。在应用层面，**UI/UX 生成工具** 和 **垂直领域 AI 解决方案**（股票分析、视频生成、设计）持续吸引大量开发者关注，而 **RAG 基础设施** 领域仍保持稳健增长，LangChain、LlamaIndex 等成熟项目与知识图谱、Token 压缩等新方案并存。

---

## 二、各分类重点项目

### 🔧 AI 基础设施

| 项目 | 语言 | Stars（总计 / 今日新增） | 简介 |
| :--- | :--- | ---: | :--- |
| [mlflow/mlflow](https://github.com/mlflow/mlflow) | Python | 0 (+69) | 面向 Agent、LLM 和 ML 模型的开源 AI 工程平台。MLflow 帮助团队对生产级 AI 应用进行调试、评估、监控和成本优化，同时管控模型与数据的访问权限。 |
| [BerriAI/litellm](https://github.com/BerriAI/litellm) | Python | 0 (+271) | 最快、最轻量的 AI 网关，Rust 内核 + Python SDK。以 OpenAI 格式调用 100+ LLM API，支持 Bedrock、Azure、OpenAI、Anthropic 等平台，具备成本追踪、Guardrails、负载均衡和日志功能。 |
| [pydantic/monty](https://github.com/pydantic/monty) | Rust | 0 (+294) | 使用 Rust 编写的安全 Python 沙箱，用于执行 AI 生成的代码。为 Agent 工具调用场景提供关键的安全执行环境。 |
| [thesysdev/openui](https://github.com/thesysdev/openui) | TypeScript | 0 (+354) | 生成式 UI 的开放标准，实现由 AI 模型输出驱动的动态用户界面构建。 |
| [google-gemini/demolab](https://github.com/google-gemini/demolab) | JavaScript | 0 (+870) | 用于构建和复现 Gemini 模型演示的技能、提示词和脚本。Gemini 能力的官方参考实现。 |
| [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | Go | 0 (+469) | 生产验证的混合代码审查工具，将确定性流水线与 LLM Agent 结合，提供跨多语言规则集（NPE、线程安全、XSS、SQL 注入）的精确行级注释。 |

### 🤖 AI Agent / 工作流

| 项目 | 语言 | Stars（总计 / 今日新增） | 简介 |
| :--- | :--- | ---: | :--- |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | Python | 276,256 | 随你成长的 Agent——一个能随用户需求演进、随时间积累能力的自适应 Agent 框架。 |
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | Python | 123,662 | 让 AI Agent 拥有"眼睛"看遍整个互联网。读取和搜索 Twitter、Reddit、YouTube、GitHub、Bilibili、小红书——零 API 费用的 CLI 接口。 |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | JavaScript | 90,659 | 开源 AI 求职 Agent，根据简历对岗位评分 1-5、生成 ATS 友好的定制化简历，并跟踪申请进度。在 Claude Code、Codex 本地运行。 |
| [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | Python | 87,624 |排名第一的 Agent 化社交搜索引擎，跨 Reddit、X、YouTube、TikTok、HN、Polymarket 等 15+ 信息源研究话题。 |
| [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) | Dart | 77,829 (+2,375) | DeepSeek Harness，让 Claude Code 和 Codex Agent 进入移动端——本地运行于手机，可远程控制电脑。 |
| [HKUDS/nanobot](https://github.com/HKUDS/nanobot) | Python | 51,004 | 轻量级开源个人 Agent，自动化日常任务。 |
| [CopilotKit/CopilotKit](https://github.com/CopilotKit/CopilotKit) | TypeScript | 39,409 | 面向 Agent 和生成式 UI 的前端技术栈，支持 React、Angular、Mobile、Slack 等。AG-UI 协议发起方。 |
| [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | TypeScript | 0 (+1,281) | 从任意设备或手机控制 Claude Code、Codex 及更多的最佳方案——跨设备统一 AI CLI 管理。 |
| [kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer) | Python | 0 (+1,504) | 将任意网站逆向工程为类型化 API 客户端。支持 Claude Code、Codex、Cursor 和 OpenCode。 |

### 📦 AI 应用

| 项目 | 语言 | Stars（总计 / 今日新增） | 简介 |
| :--- | :--- | ---: | :--- |
| [Thysrael/Horizon](https://github.com/Thysrael/Horizon) | Python | 0 (+950) | 你的专属 AI 新闻雷达，生成中英文每日简报——规模化个性化信息整合。 |
| [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | Python | 78,750 | LLM 驱动的多市场股票分析系统，集成多源市场数据、实时新闻、决策看板和自动通知，支持零成本定时运行。 |
| [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) | Python | 150,854 | 输入主题或关键词即可生成 HD 短视频的自动化 AI 工作流——利用 LLM 实现内容自动化生产。 |
| [hugohe3/ppt-master](https://github.com/hugohe3/ppt-master) | Python | 86,902 | AI 将文档或主题转化为原生 PowerPoint 演示文稿，支持形状、切换动画、数据图表和根据演讲备注生成的配音旁白。 |
| [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | Python | 43,745 | 你的个人交易 Agent——用于金融市场操作的自主 AI。 |
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | Python | 0 (+1,962) | 提供跨多平台专业 UI/UX 设计智能的 AI 技能。 |

### 🧠 LLM / 训练

| 项目 | 语言 | Stars（总计 / 今日新增） | 简介 |
| :--- | :--- | ---: | :--- |
| [huggingface/transformers](https://github.com/huggingface/transformers) | Python | 170,296 | 最先进 ML 模型的定义框架，覆盖文本、视觉、语音和多模态——同时支持推理和训练。 |
| [ollama/ollama](https://github.com/ollama/ollama) | Go | 191,413 | 本地运行 Llama、Mistral、Gemma、DeepSeek、Qwen 等模型。本地推理领域的主导平台。 |
| [open-compass/opencompass](https://github.com/open-compass/opencompass) | Python | 7,721 | LLM 评测平台，支持 100+ 数据集，覆盖知识、推理、编程、科学、语言、长上下文和安全等领域，兼容主流模型厂商。 |
| [0xPlaygrounds/rig](https://github.com/0xPlaygrounds/rig) | Rust | 9,551 | 使用 Rust 构建模块化、可扩展的 LLM 应用——用系统级语言打造高性能 AI 应用。 |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | JavaScript | 328,983 | Agent 性能优化系统，集成技能、本能、记忆、安全和"研究优先"开发模式，适用于 Claude Code、Codex 等。 |

### 🔍 RAG / 知识管理

| 项目 | 语言 | Stars（总计 / 今日新增） | 简介 |
| :--- | :--- | ---: | :--- |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | Python | 164,990 | 将任何包含文档、SQL schema、配置文件和 PDF 的代码库转化为可查询的知识图谱，使用本地确定性 AST 解析——无需向量数据库。 |
| [open-webui/open-webui](https://github.com/open-webui/open-webui) | Svelte | 162,096 | 友好的 AI 界面，支持 Ollama、OpenAI API 等——首选自托管 AI 界面方案。 |
| [langchain-ai/langchain](https://github.com/langchain-ai/langchain) | Python | 151,191 | Agent 工程平台，提供构建 LLM 应用的抽象层，包括工具、记忆和检索能力。 |
| [Shubhamsaboo/awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps) | Python | 149,373 | 100+ AI Agent、Agent 技能和 RAG 应用——全部免费开源。生产级模式全覆盖的精选合集。 |
| [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | Go | 95,898 | 原生 Agent 友好的 RAG 引擎，已成长为上下文基础设施——企业级生产验证。 |
| [unclecode/crawl4ai](https://github.com/unclecode/crawl4ai) | Python | 89,430 | 面向 AI Agent 的 Apache-2.0 网页爬虫——完全开源可自托管，并提供免费云端额度。 |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | Python | 82,594 | 在 LLM 之前压缩工具输出、日志、文件和 RAG 片段——编码 Agent 减少 20% Token，金融场景减少 60-95%。 |
| [LibreChat-AI/LibreChat](https://github.com/LibreChat-AI/LibreChat) | TypeScript | 48,605 | 统一接入 OpenAI、Claude、Gemini、DeepSeek、本地模型，支持 Agent、MCP、技能、代码解释器、语音和图像生成。 |
| [milvus-io/milvus](https://github.com/milvus-io/milvus) | Go | 46,955 | 高性能、云原生的向量数据库，专为可扩展向量 ANN 检索而构建——企业级检索基础设施。 |
| [langchain-ai/langgraph](https://github.com/langchain-ai/langgraph) | Python | 46,806 | 用 LangGraph 构建弹性 Agent——复杂 Agent 工作流的持久化、多角色应用框架。 |

---

## 三、趋势信号分析

今日热榜揭示了 AI 开源生态中三种明显的发展模式：

**Agent 便携化与边缘部署：** **dsh-Go**（2,375 stars）和 **t3code**（1,281 stars）的巨大热度表明，开发者对"让 AI Agent 突破桌面限制"的需求正在爆发。"Agent 在口袋里运行，同时控制你的电脑"这一叙事引发了强烈共鸣，可能受到近期移动端 AI 硬件发布和本地模型能力（DeepSeek、Ollama 本地 LLMs）成熟的推动。

**Agent 驱动的工具调用：** **reverse-api-engineer**（1,504 stars）和 **open-code-review**（469 stars）等项目反映了市场对 Agent 外部交互能力日益增长的需求——与网站、API、开发工具的深度交互。这与 MCP（Model Context Protocol）生态的扩张方向一致，预示着 2026 年 Agent 将从"花式聊天机器人"进化为真正的生产力倍增器。

**垂直 AI 应用走向成熟：** 领域专用工具表现强劲——**daily_stock_analysis**（78K stars）、**MoneyPrinterTurbo**（150K stars）、**Vibe-Trading**（43K stars）——说明开源生态已从通用 Demo 迈入生产级垂直解决方案阶段。这些项目将 LLM 用于金融工作流自动化、内容创作和专业化领域。

**基础设施持续整合：** RAG 和向量数据库项目保持稳健的巨大体量（LangChain 151K、Milvus 46K、Qdrant 36K），表明检索增强生成模式仍是生产 AI 系统的核心——尽管近期有"RAG 已死"的杂音。

---

## 四、社区关注热点

- **[dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) — 移动端 Agent 框架：** 单日新增 2,375 stars，是边缘 AI 叙事的典型代表。开发者应关注其与本地模型的集成方式，以及是否会开创 Ambient AI 访问的新范式。

- **[Graphify](https://github.com/Graphify-Labs/graphify) — 知识图谱 RAG：** 164K stars 且持续增长。从向量相似度转向结构化知识表示，正好解决了当前 RAG 的核心痛点（脆弱性、缺乏关联关系）。关注其生产部署最佳实践。

- **[ECC](https://github.com/affaan-m/ECC) — Agent 性能优化：** 328K stars 的体量，精准命中 Claude Code/Codex 效率痛点。其"研究优先"的开发方法论值得深入研究。

- **[Headroom](https://github.com/headroomlabs-ai/headroom) — Token 压缩：** 在 LLM 按 Token 收费的商业模式下，20-95% 的 Token 削减是一个极具吸引力的价值主张。Token 压缩有望成为 AI 管道中的标准中间层。

- **[OpenUI](https://github.com/thesysdev/openui) — 生成式 UI 标准：** 建立 AI 生成界面的开放标准，有望解决 AI 输出到用户体验之间的碎片化问题。关注主流 UI 框架的采纳情况。

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*
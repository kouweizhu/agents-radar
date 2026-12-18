# AI 开源趋势日报 2026-12-18

> 数据来源: GitHub Trending + GitHub Search API | 生成时间: 2026-12-18 01:41 UTC

---

<think>The user wants me to translate an English technical report into Simplified Chinese. Let me carefully translate this following all the rules provided:

1. Output ONLY the translation - no preamble, no explanation, no markdown fences
2. Preserve the Markdown structure exactly
3. Keep URLs, project names, slugs, etc. in original form
4. Use natural technical Chinese

Let me translate section by section:

**Title and Header:**
AI Open Source Trends Report
AI 开源趋势报告
Date: December 18, 2026 | Source: GitHub Trending + Topic Search
日期：2026年12月18日 | 数据来源：GitHub Trending + Topic Search

**Section 1: Today's Highlights**
The AI open-source ecosystem is experiencing a decisive shift from **model-centric to agent-centric tooling**. 
AI 开源生态正在经历一场从**模型中心化到智能体中心化**的工具链范式转变。

The most striking signal today is the simultaneous emergence of **agentic skills frameworks** across multiple vendors — OpenAI Plugins, Matt Pococ's personal `.agents` directory, Google Gemini Skills, and obra's Superpowers all surfaced on the same day, suggesting skills composition is becoming the de facto paradigm for agent engineering. 
今天最引人注目的信号是，多个厂商同时推出了**智能体技能框架**——OpenAI Plugins、Matt Pococ 的个人 `.agents` 目录、Google Gemini Skills 以及 obra 的 Superpowers 同日亮相，表明技能组合正在成为智能体工程的事实标准。

Meanwhile, autonomous agents continue their momentum: Decepticon (autonomous red-teaming) hit **+1,419 stars** in a single day, and Open-WebUI crossed **161K total stars**. 
与此同时，自主智能体继续保持强劲势头：Decepticon（自主红队工具）在单日获得 **+1,419 stars**，Open-WebUI 总星数突破 **161K**。

Now I'm translating the infrastructure and vector database sections, making sure to preserve the technical accuracy while adapting the language naturally into Chinese. 开发者不再只是在构建提示词——他们在构建**具备可组合技能、持久记忆和检索增强推理能力的智能体系统**。

现在看各个项目类别的数据，包括基础设施、智能体、工作流、AI应用、LLM训练和检索增强生成的具体项目列表和关键指标。

Looking at the top projects across different categories, I'm seeing ollama leading the infrastructure space with nearly 200 stars and significant growth, followed by transformer models and langchain for building language model applications, with langgenius' dify platform also gaining traction in the developer community. Now I'm looking at the top repositories in the AI agents and workflows category, with AutoGPT leading by a significant margin at nearly 189k stars, followed by several specialized frameworks for different use cases like skills management, development frameworks, and security-focused agents.

Continuing through the agent ecosystem, I see platforms like CopilotKit providing infrastructure for AI-powered UIs, Codewhale emerging as a Rust-based coding assistant with substantial community backing, and projects like Agent-Reach and career-ops that bring agents into practical applications like social media analysis and job searching. Now I'm looking at the top AI applications ranked by GitHub stars, with MoneyPrinterTurbo leading for video generation and openpilot as the only robotics-focused entry with today's growth metrics included. Looking at the performance metrics for these AI applications, I'm seeing some interesting patterns in how different tools are gaining traction—the coding assistant frameworks like oh-my-pi and Agent-Reach are showing strong community adoption, while specialized tools like DeepTutor and Vibe-Trading are also finding their niches with substantial user bases.

Now examining the language models and training frameworks, I'm noticing that the open-source model landscape is becoming more diverse, with minimind standing out for its accessibility—letting developers train a compact 64M parameter model in just two hours using consumer-grade hardware. Now I'm looking at the performance metrics for RAG and knowledge management systems, where ragflow is leading with nearly 96k stars, followed by various memory and caching solutions that are gaining significant traction in the AI ecosystem. I'm finishing up the stats list with LanceDB and LEANN, then moving into a broader analysis of today's AI trends. The key insight is that agentic skills frameworks are emerging as a distinct category, with multiple projects launching or gaining significant traction simultaneously—this signals a shift toward reusable, composable skills rather than isolated prompts, similar to how software evolved from scripts to packages.

Now I'm looking at the application layer, where autonomous agents specialized for specific domains like security, finance, and productivity are seeing remarkable adoption. Decepticon's red-teaming capabilities and Agent-Reach's social media intelligence both demonstrate how the community is rapidly moving agents from experimental demos into production workflows, confirming that vertical specialization is the dominant pattern driving applications in 2026.

For infrastructure, Ollama's dominance in local inference shows no signs of slowing, while the vector database ecosystem remains the most mature and competitive space, with established players like Qdrant, Weaviate, Milvus, and LanceDB maintaining strong communities, and emerging innovations like LEANN's 97% storage reduction from their MLSys2026 Best Paper introducing algorithmic advances that could reshape retrieval economics.

On the community side, Ollama has nearly 2,000 new stars today alone, reaching 190K total, making it a cost-effective and privacy-preserving alternative for developers building AI features without relying solely on API services. Agentic Skills Frameworks are emerging as a new interoperability layer, and early contributors shaping skill definitions and registries will have the opportunity to influence the next major abstraction in the AI stack. Decepticon's autonomous red-teaming capabilities are gaining significant traction with 1,419 new stars today, signaling a wave of AI-powered security tools that go beyond traditional static analysis.

I should monitor both offensive tools like Decepticon and defensive solutions like Headroom for token compression. Graphify's knowledge graph-based code understanding is achieving mainstream adoption with 162K stars, offering a fundamentally different approach from vector-based RAG by preserving relational structure—making it particularly powerful for code intelligence tasks and a strategic direction for AI-assisted developer tools. Headroom's token compression capabilities are emerging as a critical optimization layer for production AI systems, delivering 20-95% token reduction across different data types, which will become standard practice as context window costs remain a significant constraint.
</think>


AI 开源趋势报告
**日期：** 2026年12月18日 | **数据来源：** GitHub Trending + Topic Search

---

## 1. 今日要点

AI 开源生态正在经历一场从**模型中心化到智能体中心化**的工具链范式转变。今天最引人注目的信号是，多个厂商同时推出了**智能体技能框架**——OpenAI Plugins、Matt Pococ 的个人 `.agents` 目录、Google Gemini Skills 以及 obra 的 Superpowers 同日亮相，表明技能组合正在成为智能体工程的事实标准。与此同时，自主智能体继续保持强劲势头：Decepticon（自主红队工具）在单日获得 **+1,419 stars**，Open-WebUI 总星数突破 **161K**。在基础设施层，Ollama（今日 **+1,981**）持续主导本地推理赛道，而向量数据库依然是整个 AI 开源领域最具活力的基础设施赛道，Qdrant、Weaviate、Milvus 均保持着数万星量级的活跃社区。更大的趋势是：开发者不再只是在构建提示词——他们在构建**具备可组合技能、持久记忆和检索增强推理能力的智能体系统**。

---

## 2. 各类别 Top 项目

### 🔧 AI 基础设施

| 项目 | 语言 | Stars（总计 / 今日） | 概述 |
| :--- | :--- | ---: | :--- |
| [ollama/ollama](https://github.com/ollama/ollama) | Go | 190,533 (+1,981) | 领先的本地推理引擎，支持数十种开源模型（DeepSeek、Qwen、Gemma、MiniMax、Inkling 等）。其爆炸性的日增长表明，自托管 AI 正在成为开发者和企业的主流选择。 |
| [huggingface/transformers](https://github.com/huggingface/transformers) | Python | 169,981 | 覆盖文本、视觉、音频和多模态领域 SOTA 模型的标准模型定义库，兼顾客制推理和训练场景。始终是整个开源模型生态的底层抽象基石。 |
| [langchain-ai/langchain](https://github.com/langchain-ai/langchain) | Python | 150,921 | 智能体工程平台，提供链、工具、记忆和 RAG 的可组合原语。其广泛的采用印证了其作为 LLM 应用开发标准工具链的地位。 |
| [langgenius/dify](https://github.com/langgenius/dify) | Python | 163,249 | 面向智能体工作流和 RAG 管道构建的协作工作空间，支持丰富的模型和工具，可云端或私有化部署。其快速增长表明市场对无代码/低代码 AI 工作流平台需求强烈。 |
| [open-webui/open-webui](https://github.com/open-webui/open-webui) | Svelte | 161,376 | 面向 Ollama 和 OpenAI 兼容 API 的用户友好 Web 界面。总星数突破 161K，成为社区自托管 AI 的首选前端，奠定了本地优先 AI 技术栈的标准形态。 |
| [langchain4j/langchain4j](https://github.com/langchain4j/langchain4j) | Java | 13,522 | 为 Java/JVM 生态打造的 LLM 应用库，统一封装了 LLM 提供商和向量存储的 API，并原生支持 MCP 和工具调用。随着企业 Java 团队加速采用 AI，该项目影响力日增。 |
| [0xPlaygrounds/rig](https://github.com/0xPlaygrounds/rig) | Rust | 9,485 | 面向构建模块化、可扩展 LLM 应用的 Rust 框架。代表了用内存安全、高性能语言打造 AI 基础设施的 growing trend。 |
| [samchon/nestia](https://github.com/samchon/nestia) | TypeScript | 2,186 | NestJS 辅助工具与 AI 聊天机器人开发工具链的结合。桥接 TypeScript 企业后端与 LLM 集成——小众但增长可期。 |

### 🤖 AI 智能体 / 工作流

| 项目 | 语言 | Stars（总计 / 今日） | 概述 |
| :--- | :--- | ---: | :--- |
| [Significant-Gravitas/AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) | Python | 188,584 | 提供 AI 专家团队执行研究、内容创作、销售和运营任务，支持托管和自托管两种部署模式。作为自主智能体系统的参考实现持续保持高人气。 |
| [mattpocock/skills](https://github.com/mattpocock/skills) | Shell | 0 (+1,347 today) | 直接来自生产级 `.agents` 目录的真实工程师技能库——为 AI 编程智能体精选的可复用技能集合。今日增速最快的项目之一，释放出社区对技能组合模式的高度关注信号。 |
| [obra/superpowers](https://github.com/obra/superpowers) | Shell | 0 (+571 today) | 智能体技能框架及软件开发方法论——将可组合、可复用的智能体能力嵌入真实开发工作流的实践标准。今日放量增长，标志着技能范式正在从理论走向工程落地。 |
| [openai/plugins](https://github.com/openai/plugins) | JavaScript | 0 (+1,248 today) | OpenAI Plugins 生态官方仓库——定义了通过自定义工具和 API 扩展 AI 模型的协议。今日放量反映了开发者对插件/技能互操作性的强烈关注。 |
| [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills) | Python | 0 (+265 today) | Gemini API、SDK 及模型/智能体交互的技能库——Google 对标 OpenAI 插件生态的布局，印证了多厂商正围绕技能范式走向收敛。 |
| [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) | Python | 0 (+1,419 today) | 面向红队行动的自主演黑客智能体——今日单日星数增量最高的项目。释放出市场对 AI 驱动的安全工具和自主进攻性智能体的高度兴趣。 |
| [CopilotKit/CopilotKit](https://github.com/CopilotKit/CopilotKit) | TypeScript | 39,315 | 面向智能体和生成式 UI 的前端技术栈，覆盖 React、Angular、移动端和 Slack 集成。其 AG-UI Protocol 正成为智能体-前端通信的事实标准。 |
| [codewhale-hq/Codewhale](https://github.com/codewhale-hq/Codewhale) | Rust | 41,271 | 开源 Rust 编程智能体，支持终端、Web 和桌面环境，兼容任意模型，具备多智能体舰队、MCP 插件和 OS 沙箱能力。在 IDE 集成智能体领域值得关注的新锐力量。 |
| [can1357/oh-my-pi](https://github.com/can1357/oh-my-pi) | TypeScript | 41,335 | 深度集成 IDE 的编程智能体，源自 Stencil Labs——代表了超越简单自动补全的深度 IDE-智能体融合趋势。 |
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | Python | 121,735 | 赋予 AI 智能体"视觉"能力，浏览全网——通过单一 CLI 抓取和搜索 Twitter、Reddit、YouTube、GitHub、Bilibili 和小红书，无需任何 API 费用。面向智能体化网络研究的强力工具。 |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | JavaScript | 89,209 | 开源 AI 求职智能体，可根据简历评分岗位、生成 ATS 友好简历并追踪申请进度。智能体落地真实职业场景的典型案例。 |
| [shānraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) | HTML | 0 (+1,265 today) | 从氛围编程到智能体工程的 Claude Code 实战指南——今日最热门的 Trending 仓库之一，映照出开发者对掌握 AI 编程智能体的巨大热情。 |
| [TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents) | TypeScript | 126,599 | 面向金融研究的智能体化方案——用于金融分析和交易策略的多智能体系统。高星项目展示了智能体在金融垂直领域的高价值应用。 |
| [zhayujie/CowAgent](https://github.com/zhayujie/CowAgent) | Python | 48,395 | 开源个人 AI 助手，支持多智能体、多模型和多渠道，具备任务规划、工具/技能执行以及通过记忆和知识实现自我进化的能力。 |

### 📦 AI 应用

| 项目 | 语言 | Stars（总计 / 今日） | 概述 |
| :--- | :--- | ---: | :--- |
| [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) | Python | 149,586 | 输入话题或关键词即可自动生成高清短视频的 AI 工作流——基于开源模型和自动化构建的大众级消费 AI 应用。 |
| [commaai/openpilot](https://github.com/commaai/openpilot) | Python | 0 (+218 today) | 面向机器人的操作系统，可为 300+ 款支持车型升级驾驶辅助系统——开源生态中落地最扎实的机器人 AI 实体部署。 |
| [hugohe3/ppt-master](https://github.com/hugohe3/ppt-master) | Python | 85,341 | 将文档或主题自动转化为原生 PPT，内含图形、动画、图表和 AI 旁白。面向明确用户需求的高影响力垂直 AI 应用。 |
| [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | Python | 77,493 | LLM 驱动的多市场股票分析系统，提供实时新闻、决策仪表盘和自动化通知——智能体在金融科技领域的落地应用。 |
| [HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor) | Python | 68,044 | 基于深度推理的终身个性化教学系统——在教育领域运用高级 RAG 和智能体技术的优秀学术 AI 应用。 |
| [agentscope-ai/QwenPaw](https://github.com/agentscope-ai/QwenPaw) | Python | 38,478 | 可安装在本机或云端的个人 AI 助手，支持多聊天应用，能力易于扩展——用户友好的 AI 应用层。 |
| [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | Python | 40,197 | "Vibe-Trading：您的个人交易智能体"——面向金融交易决策的对话式智能体，印证了智能体化金融科技应用的热潮。 |
| [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) | Dart | 61,641 | 口袋中的 DeepSeek Harness——面向移动端优先的智能体框架，支持本地手机执行和远程电脑控制，展现了端侧 AI 应用的趋势。 |

### 🧠 大语言模型 / 训练

| 项目 | 语言 | Stars（总计 / 今日） | 概述 |
| :--- | :--- | ---: | :--- |
| [jingyaogong/minimind](https://github.com/jingyaogong/minimind) | Python | 77,340 | 2 小时从零训练你自己的 64M LLM——里程碑级教育项目，证明了资源高效的小型模型训练已对每一位开发者触手可及。 |
| [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch) | Jupyter Notebook | 110,130 | 用 PyTorch 从零逐步实现类 ChatGPT LLM——理解 Transformer 架构和 LLM 内部原理的权威教育资料。 |
| [open-compass/opencompass](https://github.com/open-compass/opencompass) | Python | 7,699 | 全面的大模型评测平台，支持知识、推理、编码、科学和安全等 100+ 数据集。在模型生态爆炸式增长的背景下，评测基础设施至关重要。 |
| [Eigenwise/atomic-agents](https://github.com/Eigenwise/atomic-agents) | Python | 6,365 | 原子化构建 AI 智能体——强调可组合、最小化智能体构建单元的框架，志在实现对 LLM 驱动系统的精准可控。 |
| [FonaTech/Project_Chronos](https://github.com/FonaTech/Project_Chronos) | Python | 208 | 通过前看预测和异步 DMA 预取实现零阻塞 MoE 推理，融合 MLA 和滑动窗口注意力，针对 SSD I/O 优化——前沿推理优化项目。 |
| [genieincodebottle/generative-ai](https://github.com/genieincodebottle/generative-ai) | Jupyter Notebook | 2,690 | 生成式 AI 全方位路线图与项目合集，包含面试和编码准备内容——社区高价值教育资源。 |
| [datamllab/OpenEBFM](https://github.com/datamllab/OpenEBFM) | Python | 653 | 能量基基础模型的训练与规模化开源代码——新兴基础模型范式下的专门化研究贡献。 |

### 🔍 RAG / 知识管理

| 项目 | 语言 | Stars（总计 / 今日） | 概述 |
| :--- | :--- | ---: | :--- |
| [qdrant/qdrant](https://github.com/qdrant/qdrant) | Rust | 36,075 | Rust 实现的高性能、大规模向量数据库和搜索引擎——开发最活跃的向量存储之一，其性能和云服务能力日益受到青睐。 |
| [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | Go | 95,647 | 面向智能体的 RAG 引擎，已演化为上下文基础设施——星数最高的 RAG 项目之一，表明行业正从基础检索向智能体感知型知识系统演进。 |
| [unclecode/crawl4ai](https://github.com/unclecode/crawl4ai) | Python | 89,123 | Apache-2.0 协议专为 AI 智能体打造的 Web 爬虫——向 RAG 管道和智能体工作流注入实时网络数据的最受欢迎开源工具。 |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | TypeScript | 123,253 | 为所有智能体提供跨会话持久上下文——记录智能体活动、AI 压缩、向未来会话注入相关上下文。今日记忆类目增速最快的项目之一。 |
| [mem0ai/mem0](https://github.com/mem0ai/mem0) | Python | 70,647 | AI 智能体的记忆层——为智能体和应用提供开箱即用的持久记忆基础设施。随着智能体从无状态走向跨会话有状态推理，该组件至关重要。 |
| [topoteretes/cognee](https://github.com/topoteretes/cognee) | Python | 34,058 | 开源智能体记忆 SDK，为 AI 智能体提供免费持久长期记忆——智能体记忆管理的零成本替代方案，颇具吸引力。 |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | Python | 82,235 | 在 LLM 接收前压缩工具输出、日志、文件和 RAG 分块——为编程智能体节省 20% token，JSON 场景节省 60–95%。RAG 重度系统的关键优化层。 |
| [datawhalechina/hello-agents](https://github.com/datawhalechina/hello-agents) | Python | 90,140 | 从零构建 AI 智能体的全面教程——面向中文开发者社区及更广泛群体的标志性教育资料。 |
| [bojieli/ai-agent-book](https://github.com/bojieli/ai-agent-book) | Python | 61,694 | 中文书籍《深度理解 AI 智能体》开源仓库——理论与工程实践相结合，反映了围绕智能体系统的教育内容日趋成熟。 |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | Python | 162,166 | 将代码库、文档、SQL schema、配置文件和 PDF 转化为可查询知识图谱——Claude Code、Cursor、Codex 和 Gemini CLI 的 `/graphify` 技能，基于确定性 AST 解析。知识管理领域星数最高的项目之一。 |
| [lancedb/lancedb](https://github.com/lancedb/lancedb) | Rust | 12,097 | 面向多模态 AI 的开发者友好嵌入式检索库——在嵌入式、零基础设施部署模式下融合向量搜索与结构化数据管理。 |
| [StarTrail-org/LEANN](https://github.com/StarTrail-org/LEANN) | Python | 13,876 | MLSys2026 最佳论文：在各类数据上实现 RAG，存储节省 97%，同时在个人设备上运行快速、准确且 100% 隐私保护的 RAG。高效检索增强生成领域的突破性成果。 |
| [VectifyAI/PageIndex](https://github.com/VectifyAI/PageIndex) | Python | 41,377 | 无向量的、基于推理的 RAG 文档索引——挑战"向量数据库不可或缺"这一假设的新思路，代表了 RAG 领域的创新方向。 |

---

## 3. 趋势信号分析

今日热榜最显著的信号是**智能体技能框架**作为新兴独立类别的同步崛起。三个项目——Matt Pococ 的 Skills、OpenAI Plugins 和 obra 的 Superpowers——同日发布或获得巨大关注，Google Gemini Skills 亦加入行列。这种汇聚并非偶然：它反映了社区已认识到，随着智能体数量激增，**复用的基本单位正从提示词转向可组合技能**——即指令、工具和行为的集合，可被共享、版本化并灵活组合。这与软件工程中从脚本到软件包的演进如出一辙，暗示 AI 栈之上正在形成新的互操作层。

在应用层，**面向专业领域的自主智能体**获得了惊人的关注度。用于红队行动的 Decepticon（+1,419 stars）、用于社交媒体情报的 Agent-Reach（121K stars）、用于求职辅助的 career-ops（89K stars）表明，社区正快速将智能体从 Demo 推向生产工作流。涉及的领域——安全、金融、效率、社交媒体——印证了 **垂直智能体专业化** 是 2026 年的主导应用模式。

在基础设施层，Ollama 持续领跑（今日 +1,981，190K stars）表明本地推理趋势丝毫未减。与此同时，向量数据库生态是最成熟、竞争最激烈的赛道，Qdrant、Weaviate、Milvus、LanceDB 均维持着活跃社区，而 LEANN（通过 MLSys2026 最佳论文实现 97% 存储节省）等新进者正引入算法革新，有望重塑检索经济模型。

---

## 4. 社区热点

- **[ollama/ollama](https://github.com/ollama/ollama)** — 本地推理的标准仍在加速。今日近 2,000 新星、总计 190K，任何构建 AI 功能的开发者都应将 Ollama 自托管视为 API 方案的性价比与隐私兼顾的替代路径，值得认真评估。

- **智能体技能框架（mattpocock/skills、obra/superpowers、openai/plugins、google-gemini/gemini-skills）** — 技能组合范式正在实时构建中。早期塑造技能定义、互操作标准和注册机制的贡献者将决定 AI 技术栈下一层抽象的形态。密切关注这一方向，并考虑发布自己的技能库。

- **[BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon)** — 自主红队智能体正获得巨大社区关注（今日 +1,419 stars）。这标志着超越静态分析的 AI 安全工具新浪潮。对安全 AI 感兴趣的开发者应同时关注进攻侧（Decepticon）和防守侧（Headroom 的 token 压缩）工具。

- **[Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify)（162K stars）** — 基于知识图谱的代码理解正走向主流。与向量 RAG 不同，图谱方法保留了关系结构，在代码智能任务上尤为强大。任何构建 AI 辅助开发者工具的人都应将此作为战略方向。

- **[headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom)（82K stars）** — 将 token 压缩作为一等公民是生产 AI 系统的关键洞察。在不同数据类型上实现 20–95% 的 token 缩减，将压缩层集成到 RAG 管道和智能体工具调用中，将随着上下文窗口成本持续高企而成为标准工程实践。

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*
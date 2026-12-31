# AI 开源趋势日报 2026-12-31

> 数据来源: GitHub Trending + GitHub Search API | 生成时间: 2026-12-31 02:59 UTC

---

<think>The user wants me to translate the English technical report into Simplified Chinese. Let me translate it carefully, maintaining the markdown structure, tables, and all formatting while using natural technical Chinese.
</think>


# AI 开源趋势报告
## 📅 2026-12-31 | GitHub Trending + AI 话题索引

---

## 1. 今日要闻

本期 GitHub Trending 最重要的信号是**"skills"类仓库的爆发式涌现**——面向 AI 编程 Agent 的结构化、可复用提示/工作流包。两位知名开发者（mattpocock/skills 和 obra/superpowers）的独立项目同时以每日 1,600–2,300+ 的 Stars 冲上 Trending，标志着社区正全面转向将 **Agent Skills Marketplace** 作为 Claude Code、Cursor、Codex 等工具之上的新用户体验层。与此同时，**自主 Agent 正在向垂直领域扩展**：BitterSecurity/Decepticon（红队/黑客攻防）、0x0funky/agent-sprite-forge（2D 游戏生成）和 NousResearch/hermes-agent（自我进化的个人 Agent）共同代表了一个趋势——Agentic AI 的能力边界已经从通用聊天扩展到了真正"做事"的层面。在基础设施侧，**Rust 在 AI 工具领域已不再是实验性语言**——impeccable（设计质量控制）及更广泛的 Rust LLM 技术栈正在迎来成熟期。最后，**多模态内容生成**（VoxCPM 语音克隆、MoneyPrinterTurbo 视频生成）继续主导应用层，其中 OpenBMB 的 tokenizer-free TTS 方案代表了重要的效率突破。

---

## 2. 分类热门项目

### 🔧 AI 基础设施

| 项目 | 语言 | Stars（总计 / 今日） | 概述 |
| :--- | :--- | ---: | :--- |
| [ollama/ollama](https://github.com/ollama/ollama) | Go | 191,991 (+495) | 本地模型运行时的绝对主导者，现已支持不断扩展的开源模型阵容（DeepSeek、Qwen、Gemma、MiniMax）。其每日 Stars 增速依然稳健，反映出开发者对本地部署 LLM 的需求持续不衰。 |
| [huggingface/transformers](https://github.com/huggingface/transformers) | Python | 170,540 | 覆盖文本、视觉、语音和多模态推理/训练的标杆模型定义框架；维护着全球最大的预训练权重库，是大多数研究管线的底层支柱。 |
| [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | TypeScript | 226,506 (+515) | 专为 Agent 构建的网页知识基础设施——抓取、提取并以结构化形式为 Agent 提供上下文内容。其配套的 Alexandria 库将其定位为 Agent 记忆层的"亚历山大图书馆"。 |
| [open-webui/open-webui](https://github.com/open-webui/open-webui) | Svelte | 162,550 | 开源本地 AI WebUI 的翘楚，API 兼容性极广（Ollama、OpenAI 等）。凭借长久的社区积累和庞大的用户基数，已成为本地 AI 的事实标准前端。 |
| [langchain-ai/langchain](https://github.com/langchain-ai/langchain) | Python | 151,377 | 定义了 LLM 应用工具层的 Agent 工程平台；尽管竞争激烈，仍是引用最广的框架，工具和集成覆盖极为全面。 |
| [langchain-ai/langgraph](https://github.com/langchain-ai/langgraph) | Python | 47,047 | 建构在 LangChain 之上的图结构编排层，为弹性的、有状态的多步骤 Agent 提供支撑——是 LangChain Agent 原语的生产级进化形态。 |
| [open-compass/opencompass](https://github.com/open-compass/opencompass) | Python | 7,735 | 全面的 LLM 评测平台，覆盖 100+ 数据集，涵盖知识、推理、安全和长上下文等维度——在不断扩张的开源模型生态（DeepSeek、Qwen、MiniMax、Gemma）中，评测工具的价值日益凸显。 |

### 🤖 AI Agent / 工作流

| 项目 | 语言 | Stars（总计 / 今日） | 概述 |
| :--- | :--- | ---: | :--- |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | Python | 278,286 (+776) | 随用户一同成长的自我进化个人 Agent——生态系统中 Stars 最高的纯 Agent 框架，表明海量开发者对"常驻型"AI 伴侣的强烈需求。 |
| [Significant-Gravitas/AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) | Python | 188,836 | 掀起 Agentic AI 浪潮的先驱性自主 Agent 项目；现已成为托管平台，提供自托管选项，覆盖研究、内容、销售和运营等多种 Agent 类型。 |
| [langgenius/dify](https://github.com/langgenius/dify) | Python | 164,010 | 协作式 Agent 工作流和 RAG 流水线构建平台——弥合了原型验证与生产部署之间的鸿沟，模型和工具支持极为丰富。 |
| [CopilotKit/CopilotKit](https://github.com/CopilotKit/CopilotKit) | TypeScript | 39,476 | 前端 Agent 与生成式 UI 开发栈，推动 AG-UI Protocol——这是一个关键的基础设施赌注，押注于将 AI 直接嵌入应用界面而非仅限对话范式。 |
| [cursor/plugins](https://github.com/cursor/plugins) | TypeScript | (+2,574) | Cursor（AI 原生 IDE）的官方插件规范与实现，为 AI 编程工具扩展的结构化和分发方式设立了标准。 |
| [mattpocock/skills](https://github.com/mattpocock/skills) | Shell | (+1,689) | 直接从开发者 `.agents` 目录提取的实战技能包——当前新兴"Agent Skills Marketplace"模式最直观的开源样本，对 Claude Code 用户有直接实用价值。 |
| [obra/superpowers](https://github.com/obra/superpowers) | Shell | (+541) | Agentic 技能框架，同时也是一种软件开发方法论——其将 AI 技能视为系统性工程实践而非简单提示词的观点值得关注。 |
| [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) | Python | (+2,052) | 自主红队黑客 Agent——最明确的信号表明 Agentic AI 正在被应用于进攻性安全领域，对安全研究工具和 AI 安全评测都有深远影响。 |
| [0x0funky/agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge) | Python | (+2,326) | 将自然语言请求转化为可玩的 2D 浏览器游戏（含角色、地图和动画）——本期 Trending 中最具视觉冲击力的端到端 Agentic 内容生成演示。 |
| [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | Go | 97,263 (+635) | Agent 原生的 RAG 引擎，现已演化为通用上下文基础设施；其"数据库优先"的 Agent 上下文管理理念，代表了长时记忆领域的成熟思路。 |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | JavaScript | 332,301 | 整个数据集中 Stars 最高的项目——面向 Claude Code、Codex、Cursor、OpenCode 的 Agent 性能系统，集成了技能、记忆和安全原语，社区认可度惊人。 |
| [can1357/oh-my-pi](https://github.com/can1357/oh-my-pi) | TypeScript | 42,267 | 将 IDE 内嵌其中的编程 Agent，由 Stencil Labs 构建——其将 Agent 推理与代码编辑器状态紧密耦合的做法，在 Copilot 和完全自主编程之间开辟了一个独特的中间地带。 |

### 📦 AI 应用

| 项目 | 语言 | Stars（总计 / 今日） | 概述 |
| :--- | :--- | ---: | :--- |
| [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) | Python | 151,532 | 从主题或关键词自动生成高清短视频——数据集中 Stars 最高的 AI 应用，反映了市场对 LLM 驱动内容规模化自动化的强烈需求。 |
| [OpenBMB/VoxCPM](https://github.com/OpenBMB/VoxCPM) | Python | (+495) | 无 Tokenizer 的多语言 TTS，支持创意语音设计和零样本克隆——一项重要的技术创新，消除了语音合成中的文本 Tokenization 瓶颈，实现了真正的多语言语音生成。 |
| [siyuan-note/siyuan](https://github.com/siyuan-note/siyuan) | TypeScript | 47,915 | 隐私优先、可自托管的知识工作空间，支持人与 AI Agent 协同创作——为数不多的、为人类与 AI 共同创作而设计的生产级笔记工具。 |
| [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | Python | 79,135 | 多市场 AI 股票分析，整合实时新闻、决策看板和自动通知——一套完整的 AI 投研工作流，可零成本定时执行。 |
| [hugohe3/ppt-master](https://github.com/hugohe3/ppt-master) | Python | 87,822 | 从文档或主题生成原生 PowerPoint 文件（含图表、动画和 AI 配音）——弥合了 LLM 推理与企业级生产力工具输出之间的鸿沟。 |
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | Python | 131,310 | 让 AI Agent 拥有"眼睛"，覆盖整个互联网——Twitter、Reddit、YouTube、GitHub、Bilibili、小红书——统一 CLI 访问，零 API 费用，直击 Agent Web 访问缺口。 |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | JavaScript | 91,813 | 开源 AI 求职 Agent，对数百万条职位进行 CV 匹配评分、生成定制简历并追踪申请进度——将 Agentic AI 应用到生产力领域最具野心的垂直方案之一。 |
| [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | Python | 45,013 | 来自港大数据科学团队的个人交易 Agent 框架——学术背景和结构化研究方法使其在 Agentic 量化领域独树一帜。 |
| [HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor) | Python | 70,062 | 利用 RAG 和 Agentic AI 实现终身个性化辅导——在教育领域的应用，以系统性方法实现规模化自适应学习，令人眼前一亮。 |

### 🧠 大语言模型 / 训练

| 项目 | 语言 | Stars（总计 / 今日） | 概述 |
| :--- | :--- | ---: | :--- |
| [huggingface/transformers](https://github.com/huggingface/transformers) | Python | 170,540 | 已在基础设施类列出——横跨所有模态的最先进模型推理和微调库，托管着全球最大的开源模型权重集合。 |
| [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch) | Jupyter Notebook | 110,801 | 从零实现 ChatGPT 级别 LLM 的权威教学资源（PyTorch 版）——其持续高 Stars 增速反映出市场对深入理解 Transformer 架构的旺盛需求。 |
| [open-compass/opencompass](https://github.com/open-compass/opencompass) | Python | 7,735 | LLM 评测平台，支持 100+ 数据集，覆盖推理、安全和长上下文维度——随着开源模型版图（DeepSeek、Qwen、MiniMax、Gemma）持续扩张，评测工具已成必备基础设施。 |
| [0xPlaygrounds/rig](https://github.com/0xPlaygrounds/rig) | Rust | 9,580 | 用 Rust 构建模块化、可扩展的 LLM 应用——最重要的 Rust 原生 LLM 框架，标志着对性能敏感的 AI 基础设施正越来越多地采用内存安全的系统级语言。 |
| [acon96/home-llm](https://github.com/acon96/home-llm) | Python | 1,527 | 将本地 LLM 集成到 Home Assistant 实现智能家居控制——一个虽小众但正在增长的用例，实现完全本地化的 LLM 推理，数据永不离开家居环境。 |
| [stable-pretraining](https://github.com/galilai-group/stable-pretraining) | Python | 441 | 预训练基础模型和世界模型的最简可靠库——随着社区从微调走向全量预训练训练领域特定模型，这一工具的相关性正在提升。 |

### 🔍 RAG / 知识管理

| 项目 | 语言 | Stars（总计 / 今日） | 概述 |
| :--- | :--- | ---: | :--- |
| [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | Go | 97,263 (+635) | Agent 原生 RAG 引擎，已演化为通用上下文基础设施——其从纯 RAG 到"上下文基础设施"的自我定位转变，最清晰地揭示了行业共识：瓶颈已不在检索质量，而在于**上下文管理的经济学**。 |
| [unclecode/crawl4ai](https://github.com/unclecode/crawl4ai) | Python | 89,614 | 专为 AI/Agent 消费设计的 AI 原生网页爬虫——结构化提取，无 HTML 噪音，提供托管 API 和 Apache-2.0 自主部署两种模式。 |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | Python | 82,828 | Token 压缩代理，可在答案质量不损失的前提下将 LLM 上下文量缩减 20–95%——随着上下文窗口成本始终是 Agentic 系统的主要瓶颈，这一基础设施组件的重要性与日俱增。 |
| [mem0ai/mem0](https://github.com/mem0ai/mem0) | Python | 71,194 | AI Agent 的记忆层——持久化、可压缩的生产级记忆基础设施，已成为 Agent 跨会话保持长期上下文的实际标准。 |
| [run-llama/llama_index](https://github.com/run-llama/llama_index) | Python | 53,417 | AI 文档处理平台——最早的 RAG 框架，现已深度集成到 Agent 生态，凭借持续不断的社区贡献保持着强大的生命力。 |
| [milvus-io/milvus](https://github.com/milvus-io/milvus) | Go | 46,972 | 云原生、高性能向量数据库，支持大规模近似最近邻检索——向量存储的生产级标准，支撑着大多数企业级 RAG 部署。 |
| [topoteretes/cognee](https://github.com/topoteretes/cognee) | Python | 34,333 | Agent 的 AI 记忆基础设施——mem0 的替代方案，采用图结构组织记忆的方式，在 Agentic AI 社区中赢得了越来越多关注。 |
| [meilisearch/meilisearch](https://github.com/meilisearch/meilisearch) | Rust | 60,378 | 闪电般快速的搜索引擎，支持 AI 驱动的混合搜索——越来越多地被用作向量数据库的补充，在 RAG 管线中实现结构化检索+语义检索的混合方案。 |
| [VectifyAI/PageIndex](https://github.com/VectifyAI/PageIndex) | Python | 41,446 | 无向量的、基于推理的 RAG，依赖文档结构而非嵌入向量——一种技术上有鲜明特色的方案，避免了嵌入模型的成本和质量退化，尤其适合结构化文档场景。 |

---

## 3. 趋势信号分析

**本期报告的核心趋势：Agent Skills 框架的商品化已全面到来。** 在单日 Trending 数据中，三个独立开发的"skills"仓库（mattpocock/skills、obra/superpowers、coreyhaines31/marketingskills）同步涌现，表明社区已就一个共享架构模式达成共识：编码领域专业知识的结构化提示包。这与 VS Code 插件生态走过的路如出一辙——只是这一次发生在极短的时间内。

**Rust 在 AI 基础设施领域已跨越实验阶段。** impeccable（设计词汇工具，Rust）、rig——模块化 LLM 应用（Rust）和 meilisearch（Rust）共同证明，系统级语言的 AI 工具不再是极客玩物。这意味着：Token 压缩代理、推理服务器和数据库引擎等性能敏感组件，将随着生态的成熟越来越多地采用 Rust 编写。

**自主 Agent 正在向高风险垂直领域分化。** Decepticon（红队黑客）、agent-sprite-forge（游戏生成）和 VoxCPM（语音克隆）在同一天的热榜上同时出现绝非偶然——这反映出一个阶段性的质变：Agentic AI 正从通用辅助转向**领域专用自动化**。这与早期 Web 框架的演化路径如出一辙：先是通用框架，最终催生大量垂直解决方案。

**RAG 到上下文基础设施的过渡已在市场认知中完成。** RAGFlow 自述为"上下文基础设施"而非 RAG 引擎，加上 mem0、cognee 等记忆层和 headroom 等 Token 压缩工具的同步崛起，揭示了一个共识：**瓶颈已不再是检索质量，而是上下文管理的经济性。** 在上下文成本上做优化的项目正在获得不成比例的关注。

---

## 4. 社区热点追踪

- **[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)** — 生态系统中 Stars 最高的 Agent（278k ⭐），采用自我进化设计理念。其记忆和技能积累架构代表了目前最成熟的"与你共同成长"的 Agent 开源实现，值得持续关注。

- **[affaan-m/ECC](https://github.com/affaan-m/ECC)** — 以 332k Stars 位列整个数据集之冠。其多 Agent 框架（Claude Code、Codex、Cursor、OpenCode）的思路使其成为社区产出的最接近统一 Agent 操作标准的存在。

- **[cursor/plugins](https://github.com/cursor/plugins)**（今日 +2,574） — 增长最快的 AI IDE 的官方插件规范。它定义了工具和技能在 Agent 环境中应有的封装方式——密切关注其演进，将有助于预判 2026–2027 年的工具链标准走向。

- **[firecrawl/firecrawl](https://github.com/firecrawl/firecrawl)** + **[unclecode/crawl4ai](https://github.com/unclecode/crawl4ai)** — 两款面向 Agent 的网页爬取工具均在各自类别的第一梯队。两者共同构成了新兴的"AI Web 访问技术栈"：Firecrawl 作为结构化知识层，Crawl4AI 作为原始提取层。所有构建 Agentic 工作流的工程团队至少需要其中之一。

- **[0xPlaygrounds/rig](https://github.com/0xPlaygrounds/rig)**（Rust） — 生产级、内存安全的 LLM 应用框架。鉴于 Rust 在 AI 基础设施中的采纳正在加速（impeccable、meilisearch、qdrant），rig 有望成为 Rust 世界的 LangChain——密切跟踪其生态增长。

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*
# AI 开源趋势日报 2026-12-04

> 数据来源: GitHub Trending + GitHub Search API | 生成时间: 2026-12-03 21:44 UTC

---

<think>The user wants me to translate this English technical report into Simplified Chinese. I need to:

1. Translate all the text content while keeping technical terminology consistent
2. Preserve all Markdown structure exactly (headings, tables, lists, etc.)
3. Keep URLs, code, numbers, dates, project names as-is
4. Use natural technical Chinese register
5. Output ONLY the translation, no preamble or explanation

Let me translate section by section:

Title: AI Open Source Trends Report → AI 开源趋势报告
Date: December 4, 2026 → 2026年12月4日
Data Source: GitHub Trending + AI Topic Search → 数据来源：GitHub Trending + AI主题搜索

Section 1: Today's Highlights
The AI open-source ecosystem is experiencing a surge of activity around **coding agent tooling and skills frameworks**. The most significant movement today is in AI-powered development utilities—BugHunter (+1,418 stars) demonstrates growing interest in AI security red-teaming, while skills-based frameworks like `superpowers` and `stitch-skills` are rapidly gaining traction as developers standardize how AI agents extend their capabilities. Lightweight LLM training is also capturing attention, with `minimind` showing that training a functional 64M model in 2 hours is now accessible to individual developers. Meanwhile, vertical AI applications (video clipping, social search, compliance automation) are proliferating, indicating the ecosystem is maturing beyond foundational infrastructure toward production-ready solutions.

Let me translate this:

AI 开源生态系统正在经历一场围绕 **AI 编程工具和技能框架** 的热潮。今天最显著的变化在于 AI 驱动的开发工具——BugHunter (+1,418 stars) 表明市场对 AI 安全红队测试的兴趣日益增长，而 `superpowers` 和 `stitch-skills` 等基于技能的框架正迅速获得关注，开发者们正在标准化 AI 智能体如何扩展其能力。轻量级 LLM 训练同样引人注目，`minimind` 证明了现在个人开发者也能在 2 小时内训练出一个可用的 64M 模型。与此同时，垂直领域的 AI 应用（视频剪辑、社交搜索、合规自动化）正在蓬勃发展，表明生态系统正在从基础设

施层面向生产就绪的解决方案成熟演进。

现在翻译表格内容。对于基础设施类别，`firecrawl/firecrawl` 是一个 TypeScript 项目，拥有 216,184 的总星数和今天新增的星星数，作为一个知识基础设施工具，它连接 AI agents 与网络，提供确定性内容提取功能。

该项目已获得 216K 星，成为 agent 原生网页抓取的标准工具。`ollama/ollama` 是用 Go 语言编写的本地 LLM 运行时，支持 Inkling、Kimi、GLM、MiniMax、DeepSeek 和 Qwen 等多种模型，拥有 189,012 颗星，是本地模型部署的领先选择。

Intel 的工具包用于优化和部署跨硬件的 AI 推理，随着边缘 AI 部署的加速越来越重要。Open WebUI 是一个用 Svelte 构建的用户友好 AI 界面，支持 Ollama 和 OpenAI API，拥有 160K 星，继续作为自托管 AI 的首选界面层。

Transformers 是 Hugging Face 的模型定义框架，支持文本、视觉、音频和多模态的先进机器学习，拥有 169K 星，是生态系统的基础。Rig 是用 Rust 构建的模块化可扩展 LLM 应用框架，以 9.3K 星的速度快速增长，成为系统级 AI 基础设施中的新兴力量。

LangChain 是 Python 平台的代理工程框架，拥有 150K 星，继续作为构建 LLM 驱动应用和代理的主导框架。AutoGPT 是 Python 的 AI 代理系统，用于研究、内容、销售和运营，拥有 188K 星，持续定义着自主代理的标准。

Browser-use 是一个开源 Python 框架，为 AI 代理提供网络交互能力，拥有 122K 星。Superpowers 是 Shell 项目，今天获得 906 颗星，是一个代理技能框架和软件开发方法论，作为代理工作流程的结构化方法正在快速获得关注。CLI-Anything 是 Python 项目，今天获得 588 颗星，通过提供通用 CLI 接口使所有软件都具备代理原生特性。

CopilotKit 是 TypeScript 项目，拥有 39,123 颗星，是代理和生成式 UI 的前端技术栈，包含 AG-UI 协议，以 39K 颗星在代理能力和 Web 应用之间架起桥梁。Stitch-skills 是 TypeScript 项目，今天获得 493 颗星，是 Stitch MCP 服务器的代理技能库，与 Claude Code、Cursor 和 Gemini CLI 兼容。

AI 应用的收入数据中，MoneyPrinterTurbo 是 Python 项目，拥有 147,443 颗星，通过 AI 工作流自动化从主题生成高清短视频，以 147K 颗星成为领先的 AI 视频生成工具。Autoclip 也是 Python 项目，今天获得 702 颗星，是开源 AI 视频剪辑工具，支持 MCP 服务器，采用本地优先设计且无需订阅。

Graphify 是 Python 项目，拥有 156,669 颗星，通过将代码库、文档和模式转化为可查询的知识图谱，正在改变代理理解代码的方式。Last30days-skill 同样获得 687 颗星，是一个代理社交搜索引擎，覆盖 Reddit、X、YouTube 等多个平台。

在收入排名中，Daily_stock_analysis 是一个多市场股票分析工具，拥有 75,838 颗星，通过实时新闻和自动化通知提供 LLM 驱动的分析服务。PPT-master 则专注于文档转换，能够将文档转化为原生 PowerPoint 幻灯片，支持图表、动画和音频旁白。

AFFiNE 作为隐私优先的知识库平台，让人类和 AI 代理能够协作开发，目前拥有 47,524 颗星，今天又获得 448 颗星，呈现出稳定的增长态势。在语言模型领域，LLMs-from-scratch 提供了完整的实现指南，用 PyTorch 从零开始构建类似 ChatGPT 的语言模型。

minimind 展示了个人开发者也能在 2 小时内训练出可用的 64M 模型，大大降低了语言模型训练的门槛。Opencompass 则是一个评估平台，支持超过 100 个数据集和来自多个供应商的模型。

Tiny-llm 项目专注于 Apple Silicon 上的推理学习，用 Python 构建了一个精简的 vLLM 加 Qwen 组合。Generative-ai 则提供全面的生成式 AI 资源，包括学习路线、项目实践和面试准备指南。

Llama_index 是 Python 平台上的文档处理工具，拥有 53K 星，是构建 RAG 流程的核心基础设施。Ragflow 进一步演进为上下文基础设施，达到了 95K 星，成为生产级 RAG 解决方案的领先选择。PaddleOCR 则是一个 OCR 工具包，支持 100 多种语言，能够将 PDF 和图像内容转换为大语言模型可处理的格式。

Crawl4ai 是 Apache 许可的网页爬虫，专为 AI 代理设计，支持自托管，在 88K 星的项目中成为 RAG 数据采集的重要工具。Meilisearch 是 Rust 构建的高速搜索引擎，具备 AI 驱动的混合搜索能力，拥有 60K 星。Milvus 是面向云原生的高性能向量数据库，用于可扩展的近似最近邻搜索。

Qdrant 同样采用 Rust 构建，在 35K 星的项目中以其速度和可扩展性著称。Cognee 是 Python 的开源 AI 记忆平台，通过小型模型为代理提供持久化长期记忆能力，解决了当前代理架构中的关键限制。

AI 开源生态正在经历围绕编程代理工具和技能框架的爆发期。BugHunter 的出现表明开发者对 AI 安全红队测试的兴趣日益浓厚，而技能框架的快速流行反映出整个社区正在标准化智能体能力的扩展方式。轻量级 LLM 训练也值得关注，`minimind` 证明了个人开发者现在也能在有限资源下训练功能完整的模型。

同时，视频剪辑、社交搜索、合规自动化等垂直应用正在快速涌现，说明生态系统正从基础设施建设向生产级解决方案成熟演进。

新的技术栈正在形成。MCP 与代理技能库的结合代表了一个重要的架构方向，来自 Google Labs 的 stitch-skills 推动了跨代理兼容性的标准化，而 cognae 通过小型模型为代理提供持久化的上下文管理，开创了超越向量检索的结构化记忆方法。

LLM 生态正在演变。minimind 和 tiny-llm 等项目体现了民主化趋势，降低了训练门槛；OpenVINO 的崛起则反映出企业正在从实验阶段转向生产部署，对高效推理的重视。autoclip、last30days-skill、daily_stock_analysis 等垂直应用的强劲表现表明生态系统已成功跨越基础设施阶段，进入价值创造的应用层，开发者正基于成熟框架进行构建。

现在需要关注obra/superpowers项目——这个代理技能框架今天获得了906颗星，代表了一种构建AI辅助开发工作流的新方法论，其基于Shell的实现方式对DevOps团队特别友好。google-labs-code/stitch-skills则代表了行业对互操作代理工具的标准化方向，Google通过支持Claude Code、Cursor和Gemini CLI等跨平台兼容性来推动这一进程。Graphify-Labs/graphify项目在AST方法上的代码理解能力可能成为AI代码分析工具的新标准，其知识图谱方法超越传统向量检索的限制。

topoteretes/cognee作为新兴的代理记忆平台采用小型模型处理长期上下文，解决了当前代理架构中的关键瓶颈。jingyaogong/minimind展示了在消费级硬件上实现有意义的LLM训练只需数小时，这对开发者和研究者都具有重要价值。
</think>


# AI 开源趋势报告
**日期：** 2026年12月4日 | **数据来源：** GitHub Trending + AI 主题搜索

---

## 1. 今日要点

AI 开源生态系统正在经历一场围绕 **AI 编程工具和技能框架** 的热潮。今天最显著的变化在于 AI 驱动的开发工具——BugHunter (+1,418 stars) 表明市场对 AI 安全红队测试的兴趣日益增长，而 `superpowers` 和 `stitch-skills` 等基于技能的框架正迅速获得关注，开发者们正在标准化 AI 智能体如何扩展其能力。轻量级 LLM 训练同样引人注目，`minimind` 证明了现在个人开发者也能在 2 小时内训练出一个可用的 64M 模型。同时，垂直领域的 AI 应用（视频剪辑、社交搜索、合规自动化）正在蓬勃发展，表明生态系统正在从基础设施建设层面向生产就绪的解决方案成熟演进。

---

## 2. 各分类热门项目

### 🔧 AI 基础设施

| 项目 | 语言 | Stars（总计 / 今日） | 简介 |
| :--- | :--- | ---: | :--- |
| [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | TypeScript | 216,184 | 连接 AI 智能体与网络的知识基础设施，通过确定性内容提取实现网络数据的可靠获取。目前已达 216K stars，已成为智能体原生网页抓取的事实标准。 |
| [ollama/ollama](https://github.com/ollama/ollama) | Go | 189,012 | 本地 LLM 运行时，支持 Inkling、Kimi、GLM、MiniMax、DeepSeek 和 Qwen 等模型。189K stars 的项目继续主导本地模型部署领域。 |
| [openvinotoolkit/openvino](https://github.com/openvinotoolkit/openvino) | C++ | — | 英特尔推出的工具包，用于跨硬件优化和部署 AI 推理。随着边缘 AI 部署加速，其重要性日益凸显。 |
| [open-webui/open-webui](https://github.com/open-webui/open-webui) | Svelte | 160,160 | 用户友好的 AI 界面，支持 Ollama 和 OpenAI API。160K stars，持续作为自托管 AI 的首选界面层。 |
| [huggingface/transformers](https://github.com/huggingface/transformers) | Python | 169,585 | 涵盖文本、视觉、音频和多模态领域 SOTA ML 的模型定义框架。169K stars，生态系统的基础底座。 |
| [0xPlaygrounds/rig](https://github.com/0xPlaygrounds/rig) | Rust | 9,375 | 用 Rust 构建模块化、可扩展 LLM 应用的框架。以 9.3K stars 成为系统级 AI 基础设施领域的新星。 |

### 🤖 AI 智能体 / 工作流

| 项目 | 语言 | Stars（总计 / 今日） | 简介 |
| :--- | :--- | ---: | :--- |
| [langchain-ai/langchain](https://github.com/langchain-ai/langchain) | Python | 150,355 | 智能体工程平台，150K stars。仍然是构建 LLM 驱动应用和智能体的首选框架。 |
| [Significant-Gravitas/AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) | Python | 188,270 | 面向研究、内容创作、销售和运营的 AI 智能体系统，188K stars。持续定义自主智能体的发展方向。 |
| [obra/superpowers](https://github.com/obra/superpowers) | Shell | (+906 今日) | 智能体技能框架及软件开发方法论。作为一种结构化的智能体工作流方法，正在快速获得关注。 |
| [browser-use/browser-use](https://github.com/browser-use/browser-use) | Python | 122,694 | 开源浏览器智能体基础设施，122K stars。使 AI 智能体能够程序化地与 Web 界面交互。 |
| [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything) | Python | (+588 今日) | 通过提供通用 CLI 接口，使所有软件都具备智能体原生能力。作为关键互操作性工具正在崛起。 |
| [CopilotKit/CopilotKit](https://github.com/CopilotKit/CopilotKit) | TypeScript | 39,123 | 面向智能体和生成式 UI 的前端技术栈，包含 AG-UI 协议。39K stars，搭建智能体能力与 Web 应用的桥梁。 |
| [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills) | TypeScript | (+493 今日) | Stitch MCP 服务器的智能体技能库，兼容 Claude Code、Cursor 和 Gemini CLI。 |

### 📦 AI 应用

| 项目 | 语言 | Stars（总计 / 今日） | 简介 |
| :--- | :--- | ---: | :--- |
| [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) | Python | 147,443 | 通过 AI 工作流自动化，从主题一键生成高清短视频。147K stars，AI 视频生成领域的领军工具。 |
| [zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip) | Python | (+702 今日) | 开源 AI 视频剪辑工具（OpusClip 替代方案），支持 MCP 服务器。本地优先设计，无需订阅。 |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | Python | 156,669 | 将代码库、文档和模式转化为可查询的知识图谱。156K stars，持续增长中，正在改变智能体理解代码的方式。 |
| [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | Python | (+687 今日) | 智能体社交搜索引擎，覆盖 Reddit、X、YouTube、TikTok、HN、Polymarket 等 15+ 平台。 |
| [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | Python | 75,838 | 基于 LLM 的多市场股票分析，支持实时新闻和自动化通知。75K stars，表现稳健。 |
| [hugohe3/ppt-master](https://github.com/hugohe3/ppt-master) | Python | 82,196 | AI 将文档一键转换为原生 PowerPoint 幻灯片，支持图表、动画和语音旁白。82K stars。 |
| [toeverything/AFFiNE](https://github.com/toeverything/AFFiNE) | TypeScript | 47,524 (+448 今日) | 隐私优先的知识库，支持人类与 AI 智能体协同工作。47K stars，增长稳健。 |

### 🧠 大语言模型 / 训练

| 项目 | 语言 | Stars（总计 / 今日） | 简介 |
| :--- | :--- | ---: | :--- |
| [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch) | Jupyter Notebook | 109,508 | 一步步用 PyTorch 从零实现类 ChatGPT LLM。109K stars，LLM 内部原理的权威学习资源。 |
| [jingyaogong/minimind](https://github.com/jingyaogong/minimind) | Python | (+512 今日) | 仅需 2 小时即可从零训练自己的 64M LLM。用极低算力需求实现 LLM 训练的民主化。 |
| [open-compass/opencompass](https://github.com/open-compass/opencompass) | Python | 7,668 | LLM 评测平台，支持 OpenAI、Anthropic、Qwen、DeepSeek 等 100+ 数据集和模型。 |
| [skyzh/tiny-llm](https://github.com/skyzh/tiny-llm) | Python | 5,835 | 在 Apple Silicon 上学习 LLM 推理，构建精简版 vLLM + Qwen。5.8K stars，面向系统的 LLM 教育项目。 |
| [genieincodebottle/generative-ai](https://github.com/genieincodebottle/generative-ai) | Jupyter Notebook | 2,681 | 生成式 AI 全方位资源汇总，含路线图、项目实践和面试准备指南。 |

### 🔍 RAG / 知识管理

| 项目 | 语言 | Stars（总计 / 今日） | 简介 |
| :--- | :--- | ---: | :--- |
| [run-llama/llama_index](https://github.com/run-llama/llama_index) | Python | 53,127 | AI 文档处理平台，53K stars。构建 RAG 流程的核心基础设施。 |
| [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | Go | 95,113 | 智能体原生的 RAG 引擎，已演进为上下文基础设施。95K stars，生产级 RAG 解决方案的领军者。 |
| [PaddlePaddle/PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) | Python | 93,712 | 连接 PDF/图片与 LLM 的 OCR 工具包，支持 100+ 语言。93K stars，文档智能化的重要工具。 |
| [unclecode/crawl4ai](https://github.com/unclecode/crawl4ai) | Python | 88,450 | Apache 许可的 AI 智能体网页爬虫，支持自托管。88K stars，RAG 数据采集的关键工具。 |
| [meilisearch/meilisearch](https://github.com/meilisearch/meilisearch) | Rust | 60,101 | 极速搜索引擎，具备 AI 驱动的混合搜索能力，60K stars。 |
| [milvus-io/milvus](https://github.com/milvus-io/milvus) | Go | 46,802 | 高性能、云原生的向量数据库，支持可扩展 ANN 检索，46K stars，企业级检索基础设施。 |
| [qdrant/qdrant](https://github.com/qdrant/qdrant) | Rust | 35,875 | 面向下一代 AI 的高性能向量数据库，35K stars，以极速和可扩展性著称。 |
| [topoteretes/cognee](https://github.com/topoteretes/cognee) | Python | 33,828 | 开源 AI 记忆平台，使用小模型为智能体提供持久化长期记忆能力。 |

---

## 3. 趋势信号分析

**今日社区最热的话题是 AI 智能体技能框架和开发工具。** `superpowers`、`stitch-skills` 和 `CLI-Anything` 等项目表明，开发者正在从构建单个智能体转向创建标准化、可组合的技能系统，使其能够在不同智能体平台间共享和复用。这种技能优先的方法借鉴了传统软件平台的插件生态模式，预示着我们将进入一个智能体互操作的新时代。

**新兴技术栈正在形成：** MCP（Model Context Protocol，模型上下文协议）服务器与智能体技能库的结合代表了一个重要的架构方向。`stitch-skills` 来自 Google Labs，明确瞄准跨智能体兼容性，而 `cognee` 则引入了使用小模型进行持久化智能体上下文管理的 AI 记忆平台概念——这超越了基于向量的检索方法，走向结构化的记忆管理。

**LLM 生态动态：** `minimind`（2 小时训练 64M 模型）和 `tiny-llm` 表明模型训练正在走向民主化。同时，`openvinotoolkit/openvino` 出现在今日 trending 中，暗示随着企业从实验阶段转向生产部署，高效推理部署正受到越来越多的重视。

垂直应用表现出色（`autoclip`、`last30days-skill`、`daily_stock_analysis`），表明生态系统已成功从基础设施建设过渡到价值创造阶段，开发者越来越多地在成熟框架基础上构建应用，而非从头造轮子。

---

## 4. 社区热点关注

- **[obra/superpowers](https://github.com/obra/superpowers)** — 重点关注：这款智能体技能框架（今日 +906 stars）代表了一种构建 AI 辅助开发工作流的新方法论。其基于 Shell 的实现方式对于 DevOps 集成团队特别友好。

- **[google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills)** — Google 入局智能体技能标准化，支持跨平台兼容（Claude Code、Cursor、 Gemini CLI），释放出行业向互操作智能体工具收敛的信号。

- **[Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify)** — 156K stars 并持续增长。该项目基于 AST 的代码理解方法有望成为 AI 代码分析工具的事实标准，其知识图谱方法超越了向量检索，走向语义图谱表示。

- **[topoteretes/cognee](https://github.com/topoteretes/cognee)** — 面向智能体的新兴记忆平台，使用小模型处理长期上下文。这解决了当前智能体架构的一个关键瓶颈，强烈建议构建生产级智能体系统的开发者关注。

- **[jingyaogong/minimind](https://github.com/jingyaogong/minimind)** — 证明了在消费级硬件上，用数小时完成有意义的 LLM 训练现已触手可及。对社区的教育意义和实用价值均不容小觑。

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*
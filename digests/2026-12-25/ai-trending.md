# AI 开源趋势日报 2026-12-25

> 数据来源: GitHub Trending + GitHub Search API | 生成时间: 2026-12-25 02:44 UTC

---

<think>The user wants me to translate the English technical report into Simplified Chinese. Let me carefully translate it while following all the rules:

1. Output ONLY the translation, no preamble, no explanation, no markdown fences
2. Preserve the Markdown structure exactly
3. Keep URLs, project names, repository slugs, numbers, dates verbatim
4. Use natural technical Chinese register

Let me translate section by section.
</think>


# AI 开源趋势报告 — 2026-12-25

---

## 1. 今日要闻

今日 AI 开源生态正在被一波**智能体技能与工具包**热潮重塑——NVIDIA NOCA（今日 1,669⭐）和 Stably Orca（今日 3,035⭐）等项目竞相登上热榜。本轮周期的核心叙事是**计算机操控型智能体（computer-use agents）**——能够自主操控桌面、浏览器和终端的系统——这标志着业界已从"与 AI 对话"迈向"让 AI 替你干活"。与此同时，**AI 网关与多提供商代理层**（如 litellm）的激增反映出开发者对统一调用 100+ 大模型 API 的成熟需求。最后，一波显著的**Rust 语言驱动的 AI 基础设施**（沙盒、向量数据库、AI 网关）正在涌现，暗示高性能 AI 工具正迁移至 Rust，以在不牺牲开发体验的前提下获得内存安全与速度优势。

---

## 2. 各分类重点项目

### 🔧 AI 基础设施

| 项目 | 语言 | Stars（总计 / 今日） | 简介 |
| :--- | :--- | ---: | :--- |
| [BerriAI/litellm](https://github.com/BerriAI/litellm) | Python | 0 (+75) | 核心采用 Rust 编写、Python SDK 封装的 AI 网关，可路由至 100+ 大模型提供商（OpenAI、Anthropic、Azure、Bedrock、vLLM、Nvidia NIM），内置成本追踪、安全防护和负载均衡。其 Rust 重写核心标志着这款被广泛部署的路由层正在向性能优先方向转型。 |
| [anthropics/sandbox-runtime](https://github.com/anthropics/anthropics/sandbox-runtime) | TypeScript | 0 (+435) | 面向 AI 智能体的轻量级操作系统级沙盒，在不使用容器的情况下强制执行文件系统与网络限制。是智能体管道中安全执行不受信任代码的关键基础设施。 |
| [pydantic/monty](https://github.com/pydantic/monty) | Rust | 0 (+118) | Rust 编写的安全 Python 沙盒，用于运行 AI 生成的代码，为 AI 执行这一公认高风险的场景带来了内存安全的隔离方案。 |
| [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | TypeScript | 223,769 | 为 AI 智能体量身打造的网页抓取与知识提取基础设施，以规模化方式将实时网络数据接入智能体。 |
| [ollama/ollama](https://github.com/ollama/ollama) | Go | 191,303 | 本地大模型推理的事实标准运行时，现已支持不断扩充的模型库，包括 DeepSeek、Qwen、Gemma 和 Inkling，让本地部署大模型更加顺畅。 |
| [open-compass/opencompass](https://github.com/open-compass/opencompass) | Python | 7,718 | 全方位大模型评测平台，涵盖 100+ 模型在知识、推理、编程、安全等维度的基准测试——对生产流水线上的模型选型至关重要。 |
| [meilisearch/meilisearch](https://github.com/meilisearch/meilisearch) | Rust | 60,319 | 极速搜索 API，支持 AI 驱动的混合（语义 + 关键词）搜索，正越来越多地被用作轻量级向量检索层。 |

### 🤖 AI 智能体 / 工作流

| 项目 | 语言 | Stars（总计 / 今日） | 简介 |
| :--- | :--- | ---: | :--- |
| [stablyai/orca](https://github.com/stablyai/orca) | TypeScript | 0 (+3,035) | 在桌面、移动和远程运行时上同时运行多个 AI 机器人（Claude Code、Grok、Agy、Codex）的舰队编排工具——今日 Stars 增速最高的单项目，反映出对多智能体舰队编排的爆炸性需求。 |
| [NVIDIA/NOCA](https://github.com/NVIDIA/NOCA) | Python | 0 (+1,669) | NVIDIA 开源的计算机操控型智能体及 CLI，支持在隔离的目标机器上实现自主桌面、浏览器和终端工作流。GPU 巨头正投资于操作系统级智能体控制，这一信号意义强烈。 |
| [kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer) | Python | 0 (+986) | 将任意网站逆向工程为类型化 API 客户端，可供 Claude Code、Codex、Cursor 和 OpenCode 使用——一项大幅拓展智能体工具访问能力的强力技能。 |
| [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | TypeScript | 0 (+1,051) | 统一远程控制层，可从任意设备操控 Claude Code、Codex 等 AI CLI——一款"远程智能体控制面板"，契合跨设备智能体控制趋势。 |
| [earendil-works/pi](https://github.com/earendil-works/pi) | TypeScript | 0 (+422) | 统一 LLM API + 智能体循环引擎 + TUI + CLI 编程智能体工具包——面向希望构建自定义智能体循环而不想背负重型框架负担的开发者的轻量替代方案。 |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | Python | 276,005 | 能够随时间积累并自主进化的智能体；Stars 数量最高的智能体项目，印证了社区对具有记忆和持续学习能力的智能体的强烈需求。 |
| [CopilotKit/CopilotKit](https://github.com/CopilotKit/CopilotKit) | TypeScript | 39,401 | 面向智能体与生成式 UI 的前端技术栈，支持 React、Angular、移动端和 Slack 集成，并内置 AG-UI 协议——是智能体逻辑与终端用户应用之间的桥梁。 |
| [browser-use/browser-use](https://github.com/browser-use/browser-use) | Python | 124,291 | 面向 AI 智能体的隐形浏览器基础设施，在 bot 检测基准上实现 90.5% 的绕过率——是规模化网络自动化智能体的关键使能组件。 |

### 📦 AI 应用

| 项目 | 语言 | Stars（总计 / 今日） | 简介 |
| :--- | :--- | ---: | :--- |
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | Python | 0 (+1,251) | 面向跨平台专业 UI/UX 构建的 AI 设计智能技能——针对设计师与开发者之间鸿沟的垂直智能体技能。 |
| [hacksider/Deep-Live-Cam](https://github.com/hacksider/Deep-Live-Cam) | Python | 0 (+450) | 只需一张图片即可实时换脸和一键视频深度伪造；展示了开源生成式媒体能力的快速提升，同时也引发伦理层面的讨论。 |
| [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | Go | 0 (+444) | 阿里巴巴久经验证的混合代码评审工具，将确定性静态分析流水线与 LLM 智能体评注相结合，覆盖 NPE、线程安全、XSS、SQL 注入等规则。 |
| [fastrepl/anarlog](https://github.com/fastrepl/anarlog) | Rust | 0 (+373) | 本地优先的 AI 会议笔记应用，依赖设备端 SQLite 和 BYOK 模型——直接对标 Granola，以隐私为核心卖点的开源竞品。 |
| [Thysrael/Horizon](https://github.com/Thysrael/Horizon) | Python | 0 (+361) | AI 驱动的个人新闻雷达，生成双语每日简报——轻量级个人 AI 效率工具的一个典型案例，正在获得更多关注。 |
| [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) | Python | 150,720 | 基于主题/关键词自动生成高清短视频的 AI 工作流编排工具——经过社区验证的高实用性内容创作智能体。 |
| [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | Python | 43,464 | 个人交易智能体，整合市场数据、新闻分析到自动化决策仪表盘——智能体化金融研究工具的代表性案例。 |

### 🧠 大模型 / 训练

| 项目 | 语言 | Stars（总计 / 今日） | 简介 |
| :--- | :--- | ---: | :--- |
| [huggingface/transformers](https://github.com/huggingface/transformers) | Python | 170,250 | 覆盖文本、视觉、音频、多模态领域 SOTA 模型的标准模型定义框架——开源模型部署的基石。 |
| [tensorflow/tensorflow](https://github.com/tensorflow/tensorflow) | C++ | 200,259 | Google 成熟的开源机器学习框架，生产部署广泛；尽管研究领域已转向 PyTorch，但仍稳居开源 ML 仓库 Stars 榜前十。 |
| [pytorch/pytorch](https://github.com/pytorch/pytorch) | Python | 106,332 | 动态图神经网络框架，支持 GPU 加速——开源 AI 研究领域占主导地位的训练与推理框架。 |
| [galilai-group/stable-pretraining](https://github.com/galilai-group/stable-pretraining) | Python | 415 | 面向基础模型与世界模型预训练的轻量可扩展库——随着团队对预训练流程可复现性的需求增长，这一细分领域正在壮大。 |
| [Li-Jinsong/DAEDAL](https://github.com/Li-Jinsong/DAEDAL) | Python | 175 | ICLR 2026 论文，针对 Diffusion LLM 的免训练变长去噪方法——Diffusion 与语言建模交叉领域的新兴研究方向。 |

### 🔍 RAG / 知识管理

| 项目 | 语言 | Stars（总计 / 今日） | 简介 |
| :--- | :--- | ---: | :--- |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | Python | 164,704 | 将代码库、文档、SQL schema 和 PDF 转化为可查询知识图谱，通过确定性 AST 解析实现——基于图而非向量的 RAG 替代方案。 |
| [open-webui/open-webui](https://github.com/open-webui/open-webui) | Svelte | 161,990 | 支持 Ollama、OpenAI API 和本地模型的 AI 对话界面——自托管 AI 最受欢迎的开源前端，Stars 高达 162K。 |
| [langchain-ai/langchain](https://github.com/langchain-ai/langchain) | Python | 151,159 | 智能体工程平台；尽管面临社区疲劳，但其庞大的 Stars 基数和生态广度使其仍是 LLM 应用开发的核心枢纽。 |
| [langchain-ai/langgraph](https://github.com/langchain-ai/langgraph) | Python | 46,760 | 构建具备韧性的有状态多智能体工作流——LangChain 生态中面向生产级智能体流水线的推荐路径。 |
| [Shubhamsaboo/awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps) | Python | 149,289 | 精选 100+ AI 智能体与 RAG 应用合集——AI 应用领域 Stars 最高的 awesome 列表，是开发者发现和学习的重要资源。 |
| [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | Go | 95,864 | 原生面向智能体的 RAG 引擎，已演进为上下文基础设施；企业级规模实战验证，具备深度文档理解能力。 |
| [milvus-io/milvus](https://github.com/milvus-io/milvus) | Go | 46,949 | 高性能云原生向量数据库，支持大规模 ANN 检索——大规模语义检索场景的生产级选择。 |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | TypeScript | 124,056 | 为 Claude Code、Codex、Gemini 等智能体实现跨会话的持久化上下文压缩——将碎片化交互转化为长期智能体记忆。 |
| [StarTrail-org/LEANN](https://github.com/StarTrail-org/LEANN) | Python | 13,882 | MLSys 2026 最佳论文奖，通过学习到的密集-稀疏表示实现 RAG 存储节省 97%——设备端私有 RAG 效率突破性进展。 |
| [qdrant/qdrant](https://github.com/qdrant/qdrant) | Rust | 36,182 | 高性能 Rust 向量数据库与搜索引擎，为下一代 AI 应用提供向量检索支持，同时提供云服务——对标纯云端向量服务的性能优化替代方案。 |

---

## 3. 趋势信号分析

今日热榜最强烈的信号是**计算机操控型智能体浪潮**——能够自主操控操作系统、浏览器和终端的工具，而非仅仅回应对话。NVIDIA NOCA、stablyai/orca 和 browser-use 都印证了这一趋势：智能体不再是对话伙伴，而是数字劳动者。这与自 Anthropic 发布 Computer Use 以来行业轨迹的快速商品化一脉相承。

第二个明确信号是**智能体技能生态系统的涌现**（google/skills、anthropics/skills、reverse-api-engineer、ui-ux-pro-max-skill）。社区正在向"技能即插件"模式收敛，智能体通过模块化技能扩展能力——这是 MCP（Model Context Protocol）生态圈的开源版本，昭示着围绕智能体可扩展性的工具之战正在加剧。

第三，**Rust 在 AI 基础设施中的采用正在提速**。litellm（Rust 核心）、meilisearch、qdrant、monty、anarlog 等项目都表明，高性能 AI 组件——网关、数据库、沙盒——正越来越多地使用 Rust 重写。这不仅是语言趋势，更代表着 AI 基础设施正迈向生产级可靠性。

最后，**多提供商抽象层**（litellm）和**多智能体舰队编排**（orca）都指向一个成熟的生态系统：开发者期望无缝访问异构 AI 后端——这是一个清晰信号，表明"LLM 可移植性"问题正在开源层面得到解决，以防止供应商锁定在未来固化。

---

## 4. 社区关注热点

- **[stablyai/orca](https://github.com/stablyai/orca)** — 今日单日表现最抢眼（3,035⭐），表明跨桌面/移动/远程的多智能体舰队管理是社区首要需求。其舰队编排模式值得持续关注。

- **[NVIDIA/NOCA](https://github.com/NVIDIA/NOCA)** — NVIDIA 入局开源智能体操作系统控制领域，验证了 computer-use 作为战略赛道的价值。其 CLI 优先设计和隔离执行模型为安全至上的智能体框架树立了标杆。

- **[qdrant/qdrant](https://github.com/qdrant/qdrant)** + **[StarTrail-org/LEANN](https://github.com/StarTrail-org/LEANN)** — 基于 Rust 的向量基础设施与存储高效 RAG 算法（节省 97% 存储）的交汇点，指向一个关键工程战场：让大规模设备端私有 RAG 在经济上切实可行。

- **[CopilotKit/CopilotKit](https://github.com/CopilotKit/CopilotKit)** — AG-UI 协议与生成式 UI 技术栈是强大的智能体后端与精致终端用户体验之间缺失的一环；构建 AI 产品的开发者应尽早集成。

- **[Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify)** — 基于知识图谱的 RAG（非简单向量分块）正在获得实质性关注；其 164K Stars 表明社区已准备好从朴素的 embedding 检索迈向结构化、可解释的知识表示。

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*
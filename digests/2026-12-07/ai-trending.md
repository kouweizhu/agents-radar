# AI 开源趋势日报 2026-12-07

> 数据来源: GitHub Trending + GitHub Search API | 生成时间: 2026-12-07 03:45 UTC

---

<think>The user wants me to translate the entire English technical report into Simplified Chinese. Let me translate it carefully, maintaining all formatting, tables, and technical terminology.

Let me go through it section by section:

1. Title and header
2. Step 1 — Filtering
3. Step 2 — Categorized Project Tables (4 categories with tables)
4. Step 3 — Trend Signal Analysis
5. Step 4 — Community Hot Spots

I need to:
- Use natural technical Chinese
- Preserve all formatting exactly
- Keep URLs, project names, slugs, etc. as-is
- Maintain emoji
- Use proper Chinese punctuation (，。：；？！""『』etc.)


- Translate the content into natural Simplified Chinese technical writing
</think>


# AI 开源趋势报告 — 2026-12-07

## 第一步 — 筛选

在今日 GitHub Trending 榜单的 12 个仓库中，**8 个与 AI 相关**予以保留。排除：`bitcoin/bitcoin`（加密货币）、`ArnasDon/wacrm`（WhatsApp CRM，无 AI 成分）。在 81 个带有 topic 标签的仓库中，**79 个与 AI 相关**（排除 2 个：`thedaviddias/Front-End-Checklist` 为通用前端检查清单；`mikahama/uralicNLP` 以 FST/NLP 为主，无 LLM 聚焦）。

---

## 第二步 — 分类项目表格

### 🔧 AI 基础设施

| 项目 | 语言 | Stars（总计 / 今日）| 简介 |
| :--- | :--- | ---: | :--- |
| [ollama/ollama](https://github.com/ollama/ollama) | Go | 189,403 | 本地模型运行时的绝对主导者，现已支持 MiniMax、DeepSeek、Qwen 和 Inkling 等主流模型以外的新成员。广泛的硬件支持和一行命令启动使其成为开源 AI 的默认推理层。 |
| [huggingface/transformers](https://github.com/huggingface/transformers) | Python | 169,710 | 业界权威模型定义库，覆盖文本、视觉、音频和多模态任务的最先进模型。既是推理也是训练流水线的基础设施。 |
| [pytorch/pytorch](https://github.com/pytorch/pytorch) | Python | 106,032 | GPU 加速的动态神经网络框架；其生态主导了研究与生产训练工作负载。 |
| [langchain-ai/langchain](https://github.com/langchain-ai/langchain) | Python | 150,458 | 面向 Agent 工程的技术平台，提供 Chain、Tool 和 Memory 的抽象层。尽管竞争加剧，它仍是构建 LLM 应用时被引用最多的框架。 |
| [pytorch/pytorch](https://github.com/pytorch/pytorch) | Python | 106,032 | GPU 加速的动态神经网络框架；其生态主导了研究与生产训练工作负载。 |
| [tensorflow/tensorflow](https://github.com/tensorflow/tensorflow) | C++ | 201,450 | Google 成熟的开源机器学习框架；在整个 AI/ML 生态中拥有最高 star 数，支撑着大规模生产级部署。 |
| [langgenius/dify](https://github.com/langgenius/dify) | Python | 162,546 | 面向 RAG 管道和 Agent 工作流构建的低代码平台，模型和工具支持丰富；弥合了从原型到生产的差距，适用于没有专职 MLOps 的团队。 |
| [open-webui/open-webui](https://github.com/open-webui/open-webui) | Svelte | 160,392 | Ollama 和 OpenAI 兼容 API 的最流行开源 WebUI；提供精致的自托管界面，已成为本地 AI 对话的事实标准前端。 |
| [keras-team/keras](https://github.com/keras-team/keras) | Python | 64,464 | 专注开发者体验的高级深度学习 API；集成 TensorFlow、JAX 和 PyTorch 后端，降低模型实验的门槛。 |
| [CopilotKit/CopilotKit](https://github.com/CopilotKit/CopilotKit) | TypeScript | 39,159 | 面向 Agent 和生成式 UI 的前端技术栈；内置 AG-UI Protocol，是将 AI 驱动的界面嵌入 React、Angular 和移动端应用的参考实现。 |
| [Browser-use/browser-use](https://github.com/browser-use/browser-use) | Python | 122,917 | 开源浏览器 Agent 基础设施，使 LLM 能够控制网页浏览器；是构建自主网页导航 Agent 的关键原语层。 |
| [openui](https://github.com/thesysdev/openui) | TypeScript | 1,056 今日 | 面向生成式 UI 的新兴开放标准，定义 AI 模型如何生成和交互结构化 UI 组件——有望成为关键互操作层。 |
| [unslothai/unsloth](https://github.com/unslothai/unsloth) | Python | 476 今日 | 本地 UI，支持运行和训练 LLMs 及扩散模型，支持 GGUF、MLX、Qwen4、DeepSeek-V4.1、MiniMax-H3、Gemma 4 和 FLUX；将无 GPU 微调的能力民主化。 |
| [Strata](https://github.com/Niko1221/Strata) | C++ | 1,170 今日 | 一键式 AI 推理引擎，支持 Intel、AMD、Nvidia 和 Apple Silicon；目标是在任何消费级硬件上以最低门槛运行大模型。 |
| [basalt](https://github.com/jesdga95/basalt) | C++ | 304 今日 | 为 NVIDIA Blackwell 架构专门优化的本地推理引擎；标志了面向最新一代 GPU 的早期优化工作正在展开。 |
| [omlx](https://github.com/jundot/omlx) | Python | 306 今日 | LLM 推理服务器，支持持续批处理和 SSD 缓存，通过 macOS 菜单栏管理；面向希望获得原生、低延迟本地Serving 能力的 Apple Silicon 开发者。 |
| [infisical](https://github.com/Infisical/infisical) | TypeScript | 702 今日 | 密钥和证书管理平台，明确扩展至 AI Agents；反映了随着 Agent 部署规模扩大，对安全凭证处理日益增长的需求。 |
| [chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | TypeScript | 405 今日 | Chrome DevTools 作为 MCP Server 集成到编码 Agent 中；直接增强 Agent 的调试和浏览器自动化能力。 |

---

### 🤖 AI Agent / 工作流

| 项目 | 语言 | Stars（总计 / 今日）| 简介 |
| :--- | :--- | ---: | :--- |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | Python | 268,798 | 生态中 star 最高的 Agent 项目；定位为随用户一同成长的 Agent，暗示自适应记忆和能力扩展机制。 |
| [Significant-Gravitas/AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) | Python | 188,318 | 开创性的全自主 Agent 框架；现已提供面向研究、内容、销售和运营的 AI 专家团队，支持托管和自托管两种模式。 |
| [HKUDS/nanobot](https://github.com/HKUDS/nanobot) | Python | 50,592 | 轻量级开源个人 Agent，定位为低门槛的个人用户入门方案；强调可移植性和易用性。 |
| [zhayujie/CowAgent](https://github.com/zhayujie/CowAgent) | Python | 48,263 | 多 Agent、多模型、多渠道助手，支持通过记忆自我进化；一行命令安装和可扩展技能系统使其成为个人自动化的高性价比方案。 |
| [siyuan-note/siyuan](https://github.com/siyuan-note/siyuan) | TypeScript | 47,573 | 隐私优先、自托管的知识工作空间，人与 AI Agent 协同工作；双焦点（人类生产力 + Agent 工具）使其独树一帜。 |
| [Codewhale](https://github.com/codewhale-hq/Codewhale) | Rust | 41,217 | 面向终端、Web 和桌面的 Rust 编码 Agent，支持多 Agent 集群、MCP 插件和 OS 沙箱；Rust 的采用表明了面向性能的 Agent 架构设计思路。 |
| [oh-my-pi](https://github.com/can1357/oh-my-pi) | TypeScript | 40,647 | 深度集成 IDE 体验的编码 Agent，由 Stencil Labs 构建；IDE 优先的方案填补了当前许多 Agent 框架在工具链上的短板。 |
| [icm-architect](https://github.com/RinDig/icm-architect) | Python | 2,723 今日 | 将流程、想法或问题设计为结构化 ICM 工作空间（基于文件夹的 Agent 架构）的 Agent 技能；今日 trending 榜排名第一的新增 AI 项目，表明市场对 Agent 架构工具的强烈需求。 |
| [Decepticon](https://github.com/BitterSecurity/Decepticon) | Python | 73 今日 | 自主红队渗透测试 Agent；细分但正在增长的安全 Agent 品类，自动化渗透测试工作流。 |
| [ECC](https://github.com/affaan-m/ECC) | JavaScript | 317,780 | 面向 Claude Code、Codex、Opencode 和 Cursor 的 Agent 性能优化系统：增加技能、本能、记忆和安全层；在 Agent 类别中拥有最高的 star 数。 |
| [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | TypeScript | 217,639 | 知识基础设施，连接 Agent 与互联网及结构化 Alexandria 知识库；充当自主 Agent 的信息检索后端。 |
| [caveman](https://github.com/JuliusBrussee/caveman) | Go | 125,279 | 面向编码 Agent 的 Token 优化代理：压缩工具输出和工具响应，同时保留所有原始数据；在 Agent Token 成本不断上升的背景下，这一效率层至关重要。 |
| [Shubhamsaboo/awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps) | Python | 147,094 | 精选 100+ AI Agent、Agent 技能和 RAG 应用合集；是社区发现 Agentic 应用模式的主要入口。 |

---

### 📦 AI 应用

| 项目 | 语言 | Stars（总计 / 今日）| 简介 |
| :--- | :--- | ---: | :--- |
| [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) | Python | 148,065 | 从主题或关键词自动生成高清短视频的 AI 工具；是 LLM + 多模态管道规模化内容创作的典型案例。 |
| [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | Python | 39,762 | 整合实时市场数据和 AI 决策的个人交易 Agent；最活跃的开源金融 Agent 项目之一。 |
| [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | Python | 76,457 | LLM 驱动的多市场股票分析，整合实时新闻、决策看板和自动通知；以零成本定时任务方式运行。 |
| [TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents) | TypeScript | 125,642 | 将自主 Agent 工作流引入量化投资的 Agentic 金融研究框架；弥合了 LLM Agent 与生产级交易系统之间的鸿沟。 |
| [microsoft/qlib](https://github.com/microsoft/qlib) | Python | 50,900 | 微软面向量化投资的 AI 平台，支持监督学习、市场建模和强化学习；现已集成 RD-Agent 实现自动化研发。 |
| [hugohe3/ppt-master](https://github.com/hugohe3/ppt-master) | Python | 82,807 | AI 从文档或主题生成原生 PowerPoint 演示文稿，包含图表、动画和 AI 配音；瞄准庞大的企业生产力市场。 |
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | Python | 117,688 | AI Agent，通过单一 CLI 零成本访问 Twitter、Reddit、YouTube、GitHub、Bilibili 和小红书；值得注意的社交媒体情报工具。 |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | JavaScript | 86,897 | AI 求职 Agent，依据简历评分岗位、定制简历并追踪申请进度；展示了 Agentic 工作流如何替代多个手动 HR 流程。 |
| [CherryHQ/cherry-studio](https://github.com/CherryHQ/cherry-studio) | TypeScript | 54,188 | 统一 AI 工作空间，整合模型、Agent 和生产力工具；定位为管理多种 AI 交互的消费级中枢。 |

---

### 🧠 LLM / 训练

| 项目 | 语言 | Stars（总计 / 今日）| 简介 |
| :--- | :--- | ---: | :--- |
| [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch) | Jupyter Notebook | 109,647 | 从零用 PyTorch 构建类 ChatGPT LLM 的权威教程；是工程师学习 Transformer 架构内部原理的首选参考资料。 |
| [rohitg00/ai-engineering-from-scratch](https://github.com/rohitg00/ai-engineering-from-scratch) | Python | 81,836 | 从零学习端到端 AI 工程的完整课程；弥合了 ML 理论与生产部署技能之间的鸿沟。 |
| [microsoft/AI-For-Beginners](https://github.com/microsoft/AI-For-Beginners) | Jupyter Notebook | 71,632 | 微软 12 周 AI 课程，从基础到现代技术；作为入门级资源保持强劲的社区活跃度。 |
| [open-compass/opencompass](https://github.com/open-compass/opencompass) | Python | 7,676 | LLM 评测平台，基准测试 100+ 模型（Qwen、GLM、DeepSeek、GPT、Claude、Gemini），覆盖知识、推理、编程和安全数据集。 |
| [skyzh/tiny-llm](https://github.com/skyzh/tiny-llm) | Python | 5,838 | 系统视角教程，构建类 vLLM 的最小推理栈，在 Apple Silicon 上运行 Qwen；面向希望理解推理内部机制的系统工程师。 |
| [Project_Chronos](https://github.com/FonaTech/Project_Chronos) | Python | 209 | 通过前瞻预测和异步 DMA 预取实现零阻塞的 MoE 推理；早期研究阶段的硬件感知混合专家优化方案。 |

---

### 🔍 RAG / 知识

| 项目 | 语言 | Stars（总计 / 今日）| 简介 |
| :--- | :--- | ---: | :--- |
| [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | Go | 95,251 | 面向 Agent 的 RAG 引擎，已演化为上下文基础设施；处理深度文档理解以支撑检索增强工作流。 |
| [run-llama/llama_index](https://github.com/run-llama/llama_index) | Python | 53,175 | 构建知识增强 LLM 应用的主流文档处理和 RAG 框架；大多数生产级 RAG 栈的核心依赖。 |
| [milvus-io/milvus](https://github.com/milvus-io/milvus) | Go | 46,820 | 云原生高性能向量数据库，支持大规模 ANN 检索；是大规模生产级向量检索的参考实现。 |
| [mem0ai/mem0](https://github.com/mem0ai/mem0) | Python | 70,141 | AI Agent 的记忆基础设施层；提供持久化、生产级上下文管理，使 Agent 跨会话保留信息。 |
| [topoteretes/cognee](https://github.com/topoteretes/cognee) | Python | 33,870 | 开源 AI 记忆平台，使用小模型实现持久长期 Agent 记忆；减少 Agentic 应用对大上下文窗口的依赖。 |
| [lancedb/lancedb](https://github.com/lancedb/lancedb) | Rust | 12,049 | 面向多模态 AI 的嵌入式检索库；为开发者提供无需独立数据库服务的嵌入式向量搜索能力。 |
| [paradedb/paradedb](https://github.com/paradedb/paradedb) | Rust | 9,593 | PostgreSQL 扩展，通过 pg_search 提供全文和向量检索能力，基于现有关系数据；为已在使用 PostgreSQL 的团队降低了迁移门槛。 |
| [Headroom](https://github.com/headroomlabs-ai/headroom) | Python | 81,648 | 面向工具输出、日志和 RAG 分块的 Token 压缩代理——编码 Agent 减少 20% Token，JSON 减少 60–95%；直接解决 Agentic RAG 的成本和延迟挑战。 |
| [OpenViking](https://github.com/volcengine/OpenViking) | Python | 43,279 | 自进化上下文数据库，统一 Agent 记忆、知识 RAG 和技能；代表了记忆与检索向单一系统融合的趋势。 |
| [LEANN](https://github.com/StarTrail-org/LEANN) | Python | 13,854 | MLsys 2026 最佳论文奖获得者，在个人设备上实现 RAG 存储节省 97% 且保持准确性和隐私；具有直接实践影响的重大研究突破。 |

---

## 第三步 — 趋势信号分析

今日数据呈现三个显著信号。

**第一，Agent 基础设施正在分叉为两个层级。** 一边是高 star 的老牌框架（AutoGPT、LangChain、Ollama），持续聚拢社区信任。另一边是新兴专用原语层——`caveman` 做 Token 压缩、`Headroom` 优化 RAG 分块、`chrome-devtools-mcp` 服务 Agent 调试、`icm-architect` 提供 Agent 架构脚手架。生态正从单体式 Agent 框架走向可组合的专用微基础设施。

**第二，硬件专属推理优化正在加速。** 今日 trending 仓库中有三个（`Strata`、`basalt`、`omlx`）分别针对不同硬件基座——消费级跨供应商、NVIDIA Blackwell 和 Apple Silicon。这标志着开源推理正在走出"一款引擎适配所有"的阶段，步入因地制宜的专项优化浪潮，驱动力来自在本地运行 LLM 的硅多样性。

**第三，生成式 UI 标准正在获得结构性支撑。** `openui` 作为生成式 UI 开放标准的出现，结合已落地的 `CopilotKit` AG-UI Protocol，表明社区正在收敛到 AI 模型到前端渲染的协议层面——这是之前规范不足但随着 Agent 产出动态用户内容而变得关键的一个接口。

今日热榜没有直接关联特定 LLM 发布，但 `unsloth` 和 `omlx` 同时出现 `DeepSeek-V4.1` 和 `MiniMax-H3` 支持，说明这两个中国模型家族正在进入西方开源工具生态的核心位置。

---

## 第四步 — 社区热点

- **[RinDig/icm-architect](https://github.com/RinDig/icm-architect)** — 今日新增 AI 项目 trending 榜首（单日 2,723 stars）。以文件夹结构作为 Agent 架构的抽象是一种优雅的设计，可能成为复杂 Agent 项目组织方式的标准。建议开发者密切关注。

- **[StarTrail-org/LEANN](https://github.com/StarTrail-org/LEANN)** — MLsys 2026 最佳论文，RAG 存储节省 97%。若其声明在大规模场景下成立，这是设备端 AI 的里程碑式效率突破；值得对任何隐私敏感的 RAG 部署进行评估。

- **[unslothai/unsloth](https://github.com/unslothai/unsloth)** — 本地微调 UI 正在快速获得关注；`MiniMax-H3` 和 `DeepSeek-V4.1` 与主流模型并列出现，表明这些较新的中国模型家族正在成为西方开源工具生态中的一等公民。

- **[headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom)** — 面向 Agent 工具输出和 RAG 分块的 Token 压缩是降低推理成本和延迟的直接有效手段。鉴于行业面临的 Token 效率压力，这一方案值得进行广泛采用测试。

- **[thesysdev/openui](https://github.com/thesysdev/openui) + [CopilotKit/CopilotKit](https://github.com/CopilotKit/CopilotKit)** — 开放标准（`openui`）与参考实现（`CopilotKit` 的 AG-UI Protocol）的组合，是通往可互操作生成式 UI 最可信的路径。构建 Agentic 应用的团队应在格局固化前与这些新兴标准对齐。

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*
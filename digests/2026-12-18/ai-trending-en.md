# AI Open Source Trends 2026-12-18

> Sources: GitHub Trending + GitHub Search API | Generated: 2026-12-18 01:41 UTC

---

<think>Let me analyze this data carefully and create a structured AI Open Source Trends Report.

First, let me filter the AI-related projects from the data:

**From Today's Trending (11 repos):**
1. openai/plugins - AI (OpenAI Plugins)
2. mattpocock/skills - AI (Agent skills framework)
3. shanraisshan/claude-code-best-practice - AI (Claude Code practices)
4. google-gemini/gemini-skills - AI (Gemini API skills)
5. danieldaeschle/rusty-teams - NOT AI (Teams client)
6. gofiber/fiber - NOT AI (Go web framework)


7. commaai/openpilot - AI (Robotics/Autonomous driving)
8. aquasecurity/trivy - NOT AI (Security scanning)
9. Zaneris/passenger - NOT AI (IDE)
10. BitterSecurity/Decepticon - AI (Hacking agent)
11. obra/superpowers - AI (Agentic skills framework)

I'm continuing through the topic search results, identifying AI-related projects like Anything LLM and Meilisearch alongside non-AI infrastructure tools like Fiber and Trivy. The list appears to be cut off mid-entry at the last item.

Continuing with more vector database and AI infrastructure projects including LlamaIndex, Milvus, OpenViking, PageIndex, and Qdrant, all focused on retrieval and database capabilities. Continuing through the list of repositories, I'm seeing more AI agent frameworks and workflow tools alongside the foundational models and libraries—everything from Hermes and Firecrawl to LangChain and Dify, representing the broader ecosystem of applications built around these core capabilities. Continuing through the list of AI agent and agent framework projects, covering applications like job searching and stock analysis, as well as development tools for agents and coding assistants across different programming languages and platforms. Now I'm organizing these into functional categories—starting with infrastructure tools that handle model deployment and framework support, then moving into agent frameworks that enable autonomous task execution and workflow automation. I'm continuing through the list of popular projects, noting their star counts and whether they appear in today's trending data. The infrastructure category is shaping up to be substantial with tools spanning model training, deployment, and development frameworks. Continuing through the list, I'm seeing more RAG and knowledge-focused projects like Crawl4AI for web scraping to feed into AI systems, along with various memory and context management solutions, plus some application-specific tools like DeepTutor for personalized learning and LibreChat as a broader AI interface platform. Now I'm organizing these projects by category and preparing to present them in a structured format. Continuing through the top projects in AI infrastructure and agents, I'm noting the significant engagement metrics for frameworks like LangChain and platforms like Ollama that are driving adoption in the developer community. Now I'm looking at the top projects across knowledge and training, with vector databases and language models commanding massive adoption—Qdrant, RAGFlow, and Crawl4ai leading the knowledge category, while transformers and LLMs-from-scratch represent foundational resources for model development and training workflows. Now I'm looking at the performance metrics across these different repositories—Ollama showing strong engagement with nearly 2,000 new stars, while the skills repositories from Matt Pococ and Shanraisshan are also gaining significant traction with over 1,200 new stars each, though the numbers for some entries like ECC are still being tallied.

What stands out is the emergence of agentic skills frameworks as a distinct pattern—essentially reusable capability modules that AI agents can leverage—appearing independently across multiple vendors like OpenAI, Matt Pococ, Google, and obra, which suggests this is becoming a standardized architectural approach. There's also a concentration of AI-native IDE solutions and security-focused agents like Decepticon, indicating the ecosystem is maturing across different use cases. Looking at the infrastructure layer, Ollama's momentum shows no signs of slowing as the standard for local model deployment, while vector databases continue their dominance as critical infrastructure for retrieval-augmented generation.

Now I'm compiling the star counts and today's growth metrics to finalize the report.
</think>


# AI Open Source Trends Report
**Date:** December 18, 2026 | **Source:** GitHub Trending + Topic Search

---

## 1. Today's Highlights

The AI open-source ecosystem is experiencing a decisive shift from **model-centric to agent-centric tooling**. The most striking signal today is the simultaneous emergence of **agentic skills frameworks** across multiple vendors — OpenAI Plugins, Matt Pococ's personal `.agents` directory, Google Gemini Skills, and obra's Superpowers all surfaced on the same day, suggesting skills composition is becoming the de facto paradigm for agent engineering. Meanwhile, autonomous agents continue their momentum: Decepticon (autonomous red-teaming) hit **+1,419 stars** in a single day, and Open-WebUI crossed **161K total stars**. On the infrastructure layer, Ollama (**+1,981 today**) continues to dominate local inference, while the vector database category remains the most consistently active sector in the entire AI open-source landscape, with Qdrant, Weaviate, and Milvus all maintaining tens of thousands of stars. The broader trend: developers are no longer just building prompts — they are building **agentic systems with composable skills, persistent memory, and retrieval-augmented reasoning**.

---

## 2. Top Projects by Category

### 🔧 AI Infrastructure

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [ollama/ollama](https://github.com/ollama/ollama) | Go | 190,533 (+1,981) | The leading local inference engine supporting dozens of open models (DeepSeek, Qwen, Gemma, MiniMax, Inkling). Its explosive daily growth signals that self-hosted AI is becoming mainstream for developers and enterprises alike. |
| [huggingface/transformers](https://github.com/huggingface/transformers) | Python | 169,981 | The definitive model-definition library for state-of-the-art models across text, vision, audio, and multimodal — both for inference and training. Remains the foundational abstraction layer for the entire open-model ecosystem. |
| [langchain-ai/langchain](https://github.com/langchain-ai/langchain) | Python | 150,921 | The agent engineering platform providing composable primitives for chains, tools, memory, and RAG. Its continued mass adoption reflects the standard toolchain for LLM application development. |
| [langgenius/dify](https://github.com/langgenius/dify) | Python | 163,249 | A collaborative workspace for building agentic workflows and RAG pipelines with rich model and tool support, deployable on cloud or self-hosted. Its rapid growth indicates strong demand for no-code/low-code AI workflow platforms. |
| [open-webui/open-webui](https://github.com/open-webui/open-webui) | Svelte | 161,376 | A user-friendly web interface for Ollama and OpenAI-compatible APIs. Crossed 161K stars as the community's preferred front-end for self-hosted AI, cementing the local-first AI stack. |
| [langchain4j/langchain4j](https://github.com/langchain4j/langchain4j) | Java | 13,522 | An idiomatic Java/JVM library for LLM-powered applications with unified APIs over LLM providers and vector stores, plus native MCP and tool-calling support. Growing relevance as enterprise Java shops adopt AI. |
| [0xPlaygrounds/rig](https://github.com/0xPlaygrounds/rig) | Rust | 9,485 | A Rust framework for building modular and scalable LLM applications. Represents the growing trend of memory-safe, high-performance AI infrastructure in Rust. |
| [samchon/nestia](https://github.com/samchon/nestia) | TypeScript | 2,186 | NestJS helper combined with AI chatbot development tooling. Bridges TypeScript enterprise backends with LLM integration, a niche but growing intersection. |

### 🤖 AI Agents / Workflows

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [Significant-Gravitas/AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) | Python | 188,584 | Provides a team of AI experts for research, content, sales, and operations with both managed and self-hosted deployment options. Remains the reference implementation for autonomous agent systems. |
| [mattpocock/skills](https://github.com/mattpocock/skills) | Shell | 0 (+1,347 today) | Real engineer skills drawn directly from a production `.agents` directory — a curated, reusable skill library for AI coding agents. One of today's fastest-rising repos, signaling strong community interest in skills composition patterns. |
| [obra/superpowers](https://github.com/obra/superpowers) | Shell | 0 (+571 today) | An agentic skills framework and software development methodology — directly codifies the emerging standard of composable, reusable agent capabilities for real-world development workflows. |
| [openai/plugins](https://github.com/openai/plugins) | JavaScript | 0 (+1,248 today) | The official OpenAI Plugins ecosystem repository — establishes the protocol for extending AI models with custom tools and APIs. Today's spike reflects renewed developer attention to plugin/skills interoperability. |
| [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills) | Python | 0 (+265 today) | Skills library for the Gemini API, SDK, and model/agent interactions — Google's parallel to the OpenAI plugin ecosystem, demonstrating multi-vendor convergence on the skills paradigm. |
| [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) | Python | 0 (+1,419 today) | An autonomous hacking agent for red team operations — the highest single-day star gain today. Signals growing interest in AI-powered security tooling and autonomous offensive agents. |
| [CopilotKit/CopilotKit](https://github.com/CopilotKit/CopilotKit) | TypeScript | 39,315 | The frontend stack for agents and generative UI, powering React, Angular, mobile, and Slack integrations. Its AG-UI Protocol is emerging as a standard for agent-frontend communication. |
| [codewhale-hq/Codewhale](https://github.com/codewhale-hq/Codewhale) | Rust | 41,271 | An open-source Rust coding agent for terminal, web, and desktop with any model, multi-agent fleets, MCP & plugins, and OS sandboxing. A notable entrant in the IDE-integrated agent space. |
| [can1357/oh-my-pi](https://github.com/can1357/oh-my-pi) | TypeScript | 41,335 | A coding agent with the IDE wired in, built by Stencil Labs — exemplifies the trend of deep IDE-agent integration beyond simple autocomplete. |
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | Python | 121,735 | Gives AI agents eyes to see the entire internet — scraping and searching Twitter, Reddit, YouTube, GitHub, Bilibili, and Xiaohongshu via a single CLI with zero API fees. A powerful tool for agentic web research. |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | JavaScript | 89,209 | An open-source AI job search agent that scores jobs against your CV, generates ATS-friendly resumes, and tracks applications. A concrete example of agents automating real-world professional workflows. |
| [shānraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) | HTML | 0 (+1,265 today) | A practical guide from vibe coding to agentic engineering using Claude Code — one of today's top trending repos, reflecting the massive developer interest in mastering AI coding agents. |
| [TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents) | TypeScript | 126,599 | Towards agentic finance research — a multi-agent system for financial analysis and trading strategy. A high-star project demonstrating agent applications in high-value vertical domains. |
| [zhayujie/CowAgent](https://github.com/zhayujie/CowAgent) | Python | 48,395 | An open-source personal AI assistant with multi-agent, multi-model, and multi-channel support that plans tasks, runs tools and skills, and self-evolves with memory and knowledge. |

### 📦 AI Applications

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) | Python | 149,586 | Generates HD short videos from a topic or keyword using an automated AI workflow — a mass-appeal consumer AI app built entirely on open-source models and automation. |
| [commaai/openpilot](https://github.com/commaai/openpilot) | Python | 0 (+218 today) | An operating system for robotics that upgrades driver assistance systems on 300+ supported vehicles — the most concrete real-world robotics AI deployment in the open-source ecosystem. |
| [hugohe3/ppt-master](https://github.com/hugohe3/ppt-master) | Python | 85,341 | Transforms documents or topics into native PowerPoint decks with shapes, animations, charts, and AI narration. A high-impact vertical AI application with clear consumer utility. |
| [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | Python | 77,493 | An LLM-powered multi-market stock analysis system with real-time news, decision dashboards, and automated notifications — a practical agent application in fintech. |
| [HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor) | Python | 68,044 | A lifelong personalized tutoring system powered by deep reasoning — a notable academic AI application demonstrating advanced RAG and agent techniques in education. |
| [agentscope-ai/QwenPaw](https://github.com/agentscope-ai/QwenPaw) | Python | 38,478 | A personal AI assistant installable on your own machine or cloud, supporting multiple chat apps with easily extensible capabilities — a user-friendly AI application layer. |
| [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | Python | 40,197 | "Vibe-Trading: Your Personal Trading Agent" — a conversational agent for financial trading decisions, reflecting the growing wave of agentic fintech applications. |
| [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) | Dart | 61,641 | DeepSeek Harness in your pocket — a mobile-first agent framework enabling local phone execution and remote computer control, showcasing the edge AI application trend. |

### 🧠 LLMs / Training

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [jingyaogong/minimind](https://github.com/jingyaogong/minimind) | Python | 77,340 | Train your own 64M LLM from scratch in 2 hours — a landmark educational project demonstrating that accessible, resource-efficient model training is now within reach for any developer. |
| [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch) | Jupyter Notebook | 110,130 | Step-by-step implementation of a ChatGPT-like LLM in PyTorch from scratch — the definitive educational resource for understanding transformer architecture and LLM internals. |
| [open-compass/opencompass](https://github.com/open-compass/opencompass) | Python | 7,699 | A comprehensive LLM evaluation platform supporting 100+ datasets across knowledge, reasoning, coding, science, and safety. Critical infrastructure for model benchmarking as the ecosystem proliferates. |
| [Eigenwise/atomic-agents](https://github.com/Eigenwise/atomic-agents) | Python | 6,365 | Building AI agents atomically — a framework emphasizing composable, minimal agent building blocks for precise, controllable LLM-powered systems. |
| [FonaTech/Project_Chronos](https://github.com/FonaTech/Project_Chronos) | Python | 208 | Zero-stall MoE inference via lookahead prediction and async DMA prefetching, optimized for SSD I/O with hybrid MLA and sliding window attention — a bleeding-edge inference optimization project. |
| [genieincodebottle/generative-ai](https://github.com/genieincodebottle/generative-ai) | Jupyter Notebook | 2,690 | A comprehensive roadmap and project collection for generative AI including interview and coding preparation — a high-value educational resource for the community. |
| [datamllab/OpenEBFM](https://github.com/datamllab/OpenEBFM) | Python | 653 | Open-source code for training and scaling energy-based foundation models — a specialized research contribution in an emerging foundation model paradigm. |

### 🔍 RAG / Knowledge

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [qdrant/qdrant](https://github.com/qdrant/qdrant) | Rust | 36,075 | A high-performance, massive-scale vector database and search engine built in Rust — one of the most actively developed vector stores, increasingly favored for its performance and cloud offering. |
| [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | Go | 95,647 | An agent-native RAG engine that evolved into context infrastructure — one of the highest-starred RAG projects, demonstrating the industry's pivot from basic retrieval to agent-aware knowledge systems. |
| [unclecode/crawl4ai](https://github.com/unclecode/crawl4ai) | Python | 89,123 | An Apache-2.0 web crawler purpose-built for AI agents — the most popular open-source tool for feeding live web data into RAG pipelines and agentic workflows. |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | TypeScript | 123,253 | Persistent context across sessions for every agent — captures agent activity, compresses with AI, and injects relevant context into future sessions. One of the highest-growth projects in the memory category. |
| [mem0ai/mem0](https://github.com/mem0ai/mem0) | Python | 70,647 | The memory layer for AI agents — drop-in persistent memory infrastructure for agents and apps. A critical component as agents move from stateless to stateful reasoning across sessions. |
| [topoteretes/cognee](https://github.com/topoteretes/cognee) | Python | 34,058 | An open-source agent memory SDK providing persistent long-term memory for AI agents for free — a compelling zero-cost alternative for agentic memory management. |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | Python | 82,235 | Compresses tool outputs, logs, files, and RAG chunks before they reach the LLM — achieving 20% fewer tokens for coding agents and 60–95% fewer for JSON with identical answers. A high-impact optimization layer for RAG-heavy systems. |
| [datawhalechina/hello-agents](https://github.com/datawhalechina/hello-agents) | Python | 90,140 | A comprehensive tutorial on building AI agents from scratch — a landmark educational resource for the Chinese-speaking developer community and beyond. |
| [bojieli/ai-agent-book](https://github.com/bojieli/ai-agent-book) | Python | 61,694 | The open-source repository for the Chinese book "Deeply Understanding AI Agents" — combining theory and engineering practice, reflecting the maturing educational content around agent systems. |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | Python | 162,166 | Turns codebases, docs, SQL schemas, configs, and PDFs into queryable knowledge graphs — a `/graphify` skill for Claude Code, Cursor, Codex, and Gemini CLI with deterministic AST parsing. One of the most starred projects in the knowledge management space. |
| [lancedb/lancedb](https://github.com/lancedb/lancedb) | Rust | 12,097 | A developer-friendly embedded retrieval library for multimodal AI — combining vector search with structured data management in an embedded, zero-infrastructure deployment model. |
| [StarTrail-org/LEANN](https://github.com/StarTrail-org/LEANN) | Python | 13,876 | MLSys2026 Best Paper: RAG on Everything with 97% storage savings while running fast, accurate, and 100% private RAG on personal devices. A breakthrough in efficient retrieval-augmented generation. |
| [VectifyAI/PageIndex](https://github.com/VectifyAI/PageIndex) | Python | 41,377 | Document index for vectorless, reasoning-based RAG — a novel approach that challenges the assumption that vector databases are always necessary, representing an emerging RAG innovation direction. |

---

## 3. Trend Signal Analysis

The single most significant signal from today's hot list is the **simultaneous emergence of agentic skills frameworks** as a new, distinct category. Three projects — Matt Pococ's Skills, OpenAI Plugins, and obra's Superpowers — all launched or gained massive traction today, alongside Google Gemini Skills. This convergence is not coincidental: it reflects the community's recognition that as agents proliferate, **the unit of reuse shifts from prompts to composable skills** — collections of instructions, tools, and behaviors that can be shared, versioned, and combined. This mirrors the evolution from scripts to packages in software engineering, and it signals that a new interoperability layer is forming above the model API.

On the application layer, **autonomous agents for specialized domains** are gaining extraordinary traction. Decepticon (+1,419 stars) for red-teaming, Agent-Reach (121K stars) for social media intelligence, and career-ops (89K stars) for job searching demonstrate that the community is rapidly moving agents from demos into production workflows. The variety of domains — security, finance, productivity, social media — confirms that **vertical agent specialization** is the dominant application pattern for 2026.

In infrastructure, Ollama's continued dominance (+1,981 today, 190K stars) shows no slowdown in the local inference trend. Meanwhile, the vector database ecosystem remains the most mature and competitive segment, with Qdrant, Weaviate, Milvus, and LanceDB all maintaining strong communities — and newcomers like LEANN (97% storage savings via MLSys2026 Best Paper) introducing algorithmic innovations that could reshape retrieval economics.

---

## 4. Community Hot Spots

- **[ollama/ollama](https://github.com/ollama/ollama)** — The local inference standard is not slowing down. With nearly 2,000 new stars today and 190K total, any developer building AI features should consider self-hosting with Ollama as a cost-effective, privacy-preserving alternative to API-only approaches.

- **Agentic Skills Frameworks (mattpocock/skills, obra/superpowers, openai/plugins, google-gemini/gemini-skills)** — The skills composition paradigm is forming in real time. Early contributors who shape skill definitions, interoperability standards, and registries will define the next abstraction layer of the AI stack. Watch this space closely and consider publishing your own skill libraries.

- **[BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon)** — Autonomous red-teaming agents are gaining massive community traction (+1,419 stars today). This signals a new wave of AI-powered security tooling that goes beyond static analysis, and developers interested in security AI should monitor both offensive (Decepticon) and defensive (Headroom for token compression) tooling.

- **[Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) (162K stars)** — Knowledge graph-based code understanding is achieving mainstream adoption. Unlike vector-based RAG, graph-based approaches preserve relational structure and are particularly powerful for code intelligence tasks. This is a strategic direction for anyone building AI-assisted developer tools.

- **[headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom)** (82K stars) — Token compression as a first-class concern is a critical insight for production AI systems. With 20–95% token reduction depending on data type, integrating compression layers into RAG pipelines and agent tool calls will become standard practice as context window costs remain significant.

---
*This digest is auto-generated by [agents-radar](https://github.com/kouweizhu/agents-radar).*
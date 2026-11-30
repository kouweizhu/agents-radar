# AI Open Source Trends 2026-11-30

> Sources: GitHub Trending + GitHub Search API | Generated: 2026-11-30 03:40 UTC

---

<think>Let me analyze this data carefully to create a structured AI Open Source Trends Report.

First, let me filter for AI/ML related projects:

**Trending List (16 repos) - AI related:**
1. elementalsouls/Claude-BugHunter - AI red-team/bug hunting skill bundle
2. obra/superpowers - Agentic skills framework
3. HKUDS/CLI-Anything - Making software agent-native
4. jingyaogong/minimind - Train 64M LLM in 2 hours
5. cursor/plugins - Cursor plugin specification
6. firecrawl/firecrawl - Knowledge infrastructure for agents
7. openvinotoolkit/openvino - AI inference optimization/deployment
8. cathrynlavery/diagram-design - Editorial diagrams for AI coding agents
9. mvanhorn/last30days-skill - AI agent skill for research
10. google-labs-code/stitch-skills - Agent Skills library for Stitch MCP
11. Tracer-Cloud/opensre - Open-source agent for CI/CD reliability
12. zhouxiaoka/autoclip - AI video clipping tool

**Non-AI (excluded):**
- nginx/nginx - Web server
- toeverything/AFFiNE - Knowledge base (partially AI but more general)
- mjmirza/app-store-compliance - Compliance checklist
- XiaoYouChR/Ghost-Downloader-3 - Downloader tool

**Topic Search (80 repos) - Already filtered for AI topics:**

Let me categorize them:

**🔧 AI Infrastructure:**
- firecrawl/firecrawl - Knowledge infrastructure
- open-webui/open-webui - AI interface
- langchain-ai/langchain - Agent engineering platform
- langchain-ai/langgraph - Build resilient agents
- run-llama/llama_index - Document processing platform
- CopilotKit/CopilotKit - Frontend stack for agents
- open-compass/opencompass - LLM evaluation platform


- openvinotoolkit/openvino - AI inference toolkit

**🤖 AI Agents / Workflows:**
- NousResearch/hermes-agent - Agent that grows
- Panniantong/Agent-Reach - AI agent with internet access
- career-ops-hq/career-ops - AI job search agent
- hugohe3/ppt-master - AI PowerPoint generator
- HKUDS/nanobot - Lightweight personal agent
- zhayujie/CowAgent - Personal AI assistant
- siyuan-note/siyuan - Knowledge workspace with AI
- codewhale-hq/Codewhale - Rust coding agent
- can1357/oh-my-pi - Coding agent
- HKUDS/Vibe-Trading - Trading agent
- agentscope-ai/QwenPaw - Personal AI assistant
- ccch1mneyyy/dsh-Go - DeepSeek Harness

**📦 AI Applications:**
- Shubhamsaboo/awesome-llm-apps - 100+ AI Apps
- mjmirza/app-store-compliance - Compliance (some AI)
- ZhuLinsen/daily_stock_analysis - Stock analysis system
- openbb-org/openbb - Open data platform
- harry0703/MoneyPrinterTurbo - Video generation
- TauricResearch/TradingAgents - Finance research
- browser-use/browser-use - Browser agent
- paperclipai/paperclip - Manage agents
- zhouxiaoka/autoclip - AI video clipping
- elementalsouls/Claude-BugHunter - Red-team/bug hunting

**🧠 LLMs / Training:**
- jingyaogong/minimind - 64M LLM training
- 0xPlaygrounds/rig - Rust LLM applications
- skyzh/tiny-llm - Tiny LLM inference
- genieincodebottle/generative-ai - Resources
- acon96/home-llm - Home Assistant LLM
- llm-jp/awesome-japanese-llm - Japanese LLMs
- Mirrowel/LLM-API-Key-Proxy - LLM gateway
- FonaTech/Project_Chronos - MoE inference
- tensorflow/tensorflow - ML framework
- huggingface/transformers - Model framework
- rasbt/LLMs-from-scratch - ChatGPT-like LLM
- pytorch/pytorch - Tensors/neural networks
- ultralytics/ultralytics - YOLO models
- roboflow/supervision - Computer vision tools

**🔍 RAG / Knowledge:**
- open-webui/open-webui - User-friendly AI Interface
- Graphify-Labs/graphify - Codebase to knowledge graph
- langchain-ai/langchain - Agent engineering
- Shubhamsaboo/awesome-llm-apps - AI Apps
- thedotmack/claude-mem - Persistent context
- infiniflow/ragflow - RAG engine
- headroomlabs-ai/headroom - Compress tool outputs
- mem0ai/mem0 - Memory for AI agents
- Mintplex-Labs/anything-llm - Local-first agent
- HKUDS/DeepTutor - Personalized tutoring
- bojieli/ai-agent-book - AI Agent book
- CherryHQ/cherry-studio - AI workspace
- milvus-io/milvus - Vector database
- meilisearch/meilisearch - Search engine
- volcengine/OpenViking - Context database
- VectifyAI/PageIndex - Document indexing
- qdrant/qdrant - Vector database
- topoteretes/cognee - Memory platform
- weaviate/weaviate - Vector database
- alibaba/zvec - Lightweight vector DB
- StarTrail-org/LEANN - Storage-efficient RAG
- neuml/txtai - Semantic search
- langchain4j/langchain4j - Java LLM library
- zilliztech/claude-context - Code search
- lancedb/lancedb - Embedded retrieval

Now organizing the most compelling projects across categories. Infrastructure tools like Firecrawl and Open-WebUI stand out, while agent frameworks such as Hermes-Agent and Agent-Reach are gaining traction. Application-layer projects like browser-use and stock analysis tools show practical utility, and training infrastructure like MiniMind are driving accessibility.

For knowledge management, RAGFlow, Milvus, and Qdrant form the backbone of retrieval systems, with emerging vector databases like Zilliztech's Claude Context expanding what's possible. I should prioritize projects demonstrating both technical merit and real-world adoption, focusing on those with strong community engagement and proven scalability.
</think>


# AI Open Source Trends Report
**Date:** 2026-11-30 | **Source:** GitHub Trending + AI Topic Search

---

## 1. Today's Highlights

The AI open-source ecosystem is experiencing a decisive shift toward **agent-native tooling** and **context infrastructure**. Today's trending list is dominated by projects that extend AI coding agents (Claude Code, Cursor, Codex) with specialized skill bundles—BugHunter (red-team patterns), Superpowers (agentic development methodology), and Stitch-Skills (MCP-compatible agent skills library). The emergence of agent skills as a first-class abstraction signals a maturation beyond raw LLM API calls toward reusable, composable AI workflows. Simultaneously, lightweight training tools like **MiniMind** (64M parameters in 2 hours) are democratizing model experimentation, while RAG and vector database projects continue accumulating massive star counts—Milvus (46.7K ⭐), Qdrant (35.8K ⭐), and RAGFlow (94.9K ⭐)—indicating production-grade retrieval systems remain a critical infrastructure need.

---

## 2. Top Projects by Category

### 🔧 AI Infrastructure

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | TypeScript | 213,077 | Knowledge infrastructure API unifying 550+ data providers for search, scraping, and agentic data access. A foundational layer for any production AI system requiring real-time web data. |
| [ollama/ollama](https://github.com/ollama/ollama) | Go | 188,553 | Local LLM runtime enabling instant deployment of Inkling, Kimi, GLM, MiniMax, DeepSeek, Qwen, Gemma models. The de facto standard for local AI inference. |
| [open-compass/opencompass](https://github.com/open-compass/opencompass) | Python | 7,655 | Comprehensive LLM evaluation platform supporting 100+ datasets across reasoning, coding, safety, and long-context. Critical for benchmarking frontier models. |
| [openvinotoolkit/openvino](https://github.com/openvinotoolkit/openvino) | C++ | — | Intel's toolkit for optimizing and deploying AI inference across CPU, GPU, and edge devices. Essential for production model deployment at scale. |
| [CopilotKit/CopilotKit](https://github.com/CopilotKit/CopilotKit) | TypeScript | 39,054 | The frontend stack for AI agents and generative UI, powering React/Angular/Mobile integrations. Makers of the AG-UI Protocol for agent-frontend communication. |

---

### 🤖 AI Agents / Workflows

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | Python | 267,044 | A self-improving agent that adapts and grows with usage. The highest-starred agent project, representing the community's vision of agentic AI. |
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | Python | 115,950 | Gives AI agents vision across the entire internet—Twitter, Reddit, YouTube, GitHub, Bilibili, Xiaohongshu—via a single CLI with zero API fees. |
| [browser-use/browser-use](https://github.com/browser-use/browser-use) | Python | 122,367 | Open-source browser agent infrastructure enabling LLMs to interact with web interfaces. Bridges the gap between agent reasoning and real-world web tasks. |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | JavaScript | 85,562 | An AI job search agent that scores positions against your CV, generates ATS-friendly resumes, and tracks applications. Runs locally in Codex/Claude Code. |
| [obra/superpowers](https://github.com/obra/superpowers) | Shell | 826 (+826) | Agentic skills framework and software development methodology. A trending methodology for building AI-augmented development workflows from scratch. |
| [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills) | TypeScript | 332 (+332) | Library of Agent Skills for the Stitch MCP server, compatible with Antigravity, Gemini CLI, Claude Code, and Cursor. Google's bet on skill standardization. |

---

### 📦 AI Applications

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | Python | 1,221 (+1,221) | Claude Code skill bundle for bug hunting and red-team work: 85 skills, 16 slash commands, 681 vulnerability patterns across 24 classes. Explosive debut. |
| [zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip) | Python | 557 (+557) | Open-source OpusClip alternative for AI video clipping—auto-generates short clips, subtitles, covers, and platform-ready copy for TikTok/YouTube Shorts. |
| [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | Python | 75,383 | LLM-powered multi-market stock analysis with real-time news, decision dashboards, and automated notifications. Cost-free scheduled runs for retail traders. |
| [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) | Python | 146,615 | Generates HD short videos from topics/keywords using AI workflows. 146K stars reflect massive demand for automated video content creation. |
| [paperclipai/paperclip](https://github.com/paperclipai/paperclip) | TypeScript | 118,236 | Open-source platform for managing AI agents in workplace settings. Emerging as the standard for team-based AI agent orchestration. |

---

### 🧠 LLMs / Training

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [jingyaogong/minimind](https://github.com/jingyaogong/minimind) | Python | 73,096 / 353 (+353) | Train a 64M parameter LLM from scratch in 2 hours. A landmark educational project making LLM training accessible to any developer with consumer hardware. |
| [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch) | Jupyter Notebook | 109,304 | Step-by-step implementation of a ChatGPT-like LLM in PyTorch. The definitive learning resource for understanding transformer architectures. |
| [huggingface/transformers](https://github.com/huggingface/transformers) | Python | 169,397 | The model-definition framework for state-of-the-art ML in text, vision, audio, and multimodal. The foundational library of the open-source AI ecosystem. |
| [pytorch/pytorch](https://github.com/pytorch/pytorch) | Python | 105,756 | Tensors and dynamic neural networks with GPU acceleration. The dominant deep learning framework powering most AI research and production systems. |
| [acon96/home-llm](https://github.com/acon96/home-llm) | Python | 1,506 | Home Assistant integration for controlling smart homes via local LLMs. Privacy-first approach to embedding AI into IoT ecosystems. |

---

### 🔍 RAG / Knowledge

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | Go | 94,912 | Agent-native RAG engine that evolved into context infrastructure. Deep document understanding with 94K stars makes it the community's top RAG platform. |
| [milvus-io/milvus](https://github.com/milvus-io/milvus) | Go | 46,756 | High-performance, cloud-native vector database for scalable ANN search. The production standard for embedding storage at enterprise scale. |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | Python | 155,059 | Transforms codebases, docs, SQL schemas, and PDFs into queryable knowledge graphs with deterministic AST parsing. No vector store required. |
| [mem0ai/mem0](https://github.com/mem0ai/mem0) | Python | 69,643 | The memory layer for AI agents—persistent context that compresses and re-injects relevant history. Critical for long-running agentic workflows. |
| [qdrant/qdrant](https://github.com/qdrant/qdrant) | Rust | 35,765 | Lightning-fast vector database and search engine for the next generation of AI. Rust-based for performance; available as cloud service. |
| [topoteretes/cognee](https://github.com/topoteretes/cognee) | Python | 33,725 | Open-source AI memory platform giving agents persistent long-term memory using small models for free. Lightweight alternative to heavy RAG pipelines. |
| [StarTrail-org/LEANN](https://github.com/StarTrail-org/LEANN) | Python | 13,846 | **MLsys2026 Best Paper** winner—97% storage savings for RAG with fast, accurate, 100% private execution on personal devices. Emerging research breakthrough. |

---

## 3. Trend Signal Analysis

Today's data reveals **three converging megatrends** reshaping the AI open-source landscape:

**1. Agent Skills as a First-Class Abstraction.** The proliferation of "skill bundle" projects—Claude-BugHunter (85 skills), Superpowers (framework), Stitch-Skills (MCP standard), and Last30Days-Skill (research synthesis)—signals that the community is standardizing **reusable agent capabilities** rather than building one-off prompts. This mirrors the evolution of software libraries: agents now have a package ecosystem. Google's involvement via Stitch-Skills and Cursor's formal plugin specification suggest major players are racing to define the skill/plugin standard.

**2. Context Infrastructure is the New Bottleneck.** RAGFlow (94.9K ⭐), Graphify's knowledge graphs (155K ⭐), and memory platforms like Mem0 (69.6K ⭐) and Cognee (33.7K ⭐) are exploding because LLMs alone are insufficient. The real challenge is **long-horizon agentic memory**—storing, compressing, and retrieving context across sessions. The LEANN paper's 97% storage savings for on-device RAG hints at a coming wave of privacy-first, local-context AI applications.

**3. Democratization of Model Training.** MiniMind's "train a 64M LLM in 2 hours" (73K ⭐, +353 today) and the TinyLLaMA movement indicate that model training complexity is rapidly dropping. Combined with Ollama's local runtime dominance (188.5K ⭐), the infrastructure for **on-premise, fine-tuned, task-specific models** is maturing—this enables enterprises to own their intelligence rather than rent API access.

---

## 4. Community Hot Spots

- **[hermes-agent](https://github.com/NousResearch/hermes-agent) (267K ⭐)** — The highest-starred agent project; watch how NousResearch evolves self-improving agent architectures in 2027.

- **[firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) (213K ⭐, +655 today)** — Knowledge infrastructure is the most underrated category. Firecrawl's unified API for 550+ data providers is becoming the data layer for agentic applications.

- **[browser-use](https://github.com/browser-use/browser-use) (122K ⭐)** — Web interaction remains a critical unsolved problem. Browser-use is the leading open solution for giving agents real browser capabilities.

- **[StarTrail-org/LEANN](https://github.com/StarTrail-org/LEANN) (13.8K ⭐)** — MLsys2026 Best Paper. The 97% storage savings for on-device RAG could enable a new generation of privacy-preserving, offline-capable AI applications.

- **[Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) (155K ⭐)** — Knowledge graphs are overtaking vector search as the preferred RAG paradigm for codebases. Deterministic AST parsing without vector stores represents a fundamental architectural shift.

- **Agent Skills Ecosystem (Superpowers, Stitch-Skills, Claude-BugHunter)** — Skills are the new npm packages for AI agents. Early movers in skill development and standardization will shape the next wave of agent tooling.

---
*This digest is auto-generated by [agents-radar](https://github.com/kouweizhu/agents-radar).*
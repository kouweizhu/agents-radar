# AI Open Source Trends 2026-12-26

> Sources: GitHub Trending + GitHub Search API | Generated: 2026-12-26 02:35 UTC

---

<think>Let me analyze this GitHub AI-related trending repository data and create a structured report.

First, I need to filter AI-relevant projects from the data:

**From Today's Trending (15 repos):**
1. Horizon - AI-powered news radar ✅
2. dsh-Go - Agent framework for DeepSeek/Claude Code ✅
3. demolab - Gemini model demos ✅
4. open-code-review - LLM-based code review ✅
5. mlflow - AI engineering platform ✅
6. ui-ux-pro-max-skill - AI design skill ✅
7. reverse-api-engineer - AI agent tool ✅
8. echo-dot-assist - Home Assistant, NOT AI ❌
9. dsh-TUI - TUI plugin, not primary AI ❌
10. monty - Python sandbox in Rust ✅ (AI-related)
11. arman-vpn-client - VPN, NOT AI ❌
12. openui - Generative UI standard ✅
13. litellm - AI Gateway ✅
14. agent-sprite-forge - AI game art ✅
15. t3code - Claude Code control ✅

**From AI Topic Search (80 repos):**
These are already tagged as AI-related, so I just need to pick the most relevant and high-impact ones.

Let me categorize:

**🔧 AI Infrastructure:**
- mlflow
- litellm
- monty (secure sandbox)
- openui (generative UI standard)
- demolab
- open-code-review

**🤖 AI Agents / Workflows:**
- dsh-Go
- reverse-api-engineer
- t3code
- Hermes agent
- Agent-Reach
- career-ops
- last30days-skill
- nanobot
- CowAgent
- freefall


- oh-my-pi
- Codewhale
- CopilotKit

**📦 AI Applications:**
- Horizon (news radar)
- ui-ux-pro-max-skill (design)
- agent-sprite-forge (game art)
- ppt-master
- daily_stock_analysis
- Vibe-Trading
- MoneyPrinterTurbo
- TradingAgents
- DeepTutor
- paperclip (agent management)

**🧠 LLMs / Training:**
- transformers
- ollama
- AutoGPT
- prompts.chat
- langgenius/dify
- caveman
- open-compass
- atomic-agents
- rig (Rust LLM)
- genieincodebottle/generative-ai

**🔍 RAG / Knowledge:**
- graphify
- open-webui
- langchain
- awesome-llm-apps
- claude-mem
- ragflow
- crawl4ai
- headroom
- anything-llm
- DeepTutor
- llama_index
- LibreChat
- milvus
- langgraph
- PageIndex
- meilisearch
- OpenViking
- qdrant
-ognee
- weaviate
- zvec
- txtai
- LEANN
- langchain4j
- lancedb
- paradedb
- ECC

Now I'll organize the top projects across different categories.

AI Infrastructure includes mlflow as an open-source platform for managing the complete ML lifecycle with agent and LLM support, plus litellm for an AI gateway that consolidates 100+ LLM APIs under a unified format with cost tracking and load balancing capabilities.

RAG and Knowledge systems feature graphify for transforming codebases into queryable knowledge graphs using AST parsing, open-webui as a user-friendly interface supporting multiple AI providers, langchain as the comprehensive agent engineering framework, awesome-llm-apps with 100+ ready-to-use AI applications and skills, and ragflow which functions as an agent-native database supporting retrieval-augmented generation workflows.

AI agents and autonomous systems represent another major category with hermes-agent positioned as an adaptive agent framework, and agent-reach providing internet-scale browsing capabilities through a CLI interface without API costs. , Claude, Gemini, DeepSeek, and various local models with support for agents, MCP integration, and voice capabilities.

AI applications span diverse domains including news aggregation through Horizon's bilingual briefings, stock analysis with multi-source data and automated notifications, video generation via MoneyPrinterTurbo's workflow automation, presentation creation through ppt-master's native PowerPoint features, trading automation with Vibe-Trading, and productivity enhancement via ui-ux-pro-max-skill's cross-platform design capabilities.

LLM and training infrastructure includes transformers as the foundational library for state-of-the-art models across text, vision, audio, and multimodal tasks, along with ollama for local model deployment.
</think>


# AI Open Source Trends Report

**Date:** December 26, 2026  
**Data Sources:** GitHub Trending + AI Topic Search (80 repos deduplicated)

---

## 1. Today's Highlights

The AI open-source ecosystem is experiencing a notable surge in **agentic infrastructure**, with projects enabling AI to control external tools and systems gaining explosive traction. **dsh-Go** (2,375 stars today) stands out as a mobile-first agent harness allowing DeepSeek/Claude Code to run locally on phones while remotely controlling computers—a compelling edge computing narrative. **t3code** (1,281 stars) addresses the growing need for unified AI CLI control across devices, reflecting the trend toward ambient AI access. On the application layer, **UI/UX generation tools** and **vertical AI solutions** (stock analysis, video generation, design) continue to attract significant developer interest, while the **RAG infrastructure** space remains healthy with mature projects like LangChain and LlamaIndex maintaining strong momentum alongside newer approaches like knowledge graphs and token compression.

---

## 2. Top Projects by Category

### 🔧 AI Infrastructure

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [mlflow/mlflow](https://github.com/mlflow/mlflow) | Python | 0 (+69) | The open source AI engineering platform for agents, LLMs, and ML models. MLflow enables teams to debug, evaluate, monitor, and optimize production-quality AI applications while controlling costs and managing access to models and data. |
| [BerriAI/litellm](https://github.com/BerriAI/litellm) | Python | 0 (+271) | The fastest, lightest AI Gateway with Rust core and Python SDK. Call 100+ LLM APIs in OpenAI format with cost tracking, guardrails, load balancing, and logging across Bedrock, Azure, OpenAI, Anthropic, and more. |
| [pydantic/monty](https://github.com/pydantic/monty) | Rust | 0 (+294) | A secure Python sandbox written in Rust for executing AI-generated code. Provides safe execution environment critical for agent tool use scenarios. |
| [thesysdev/openui](https://github.com/thesysdev/openui) | TypeScript | 0 (+354) | The Open Standard for Generative UI, enabling dynamic user interface construction driven by AI model outputs. |
| [google-gemini/demolab](https://github.com/google-gemini/demolab) | JavaScript | 0 (+870) | Skills, prompts, and scripts used to build and reproduce Gemini model demos. Official reference implementation for Gemini capabilities. |
| [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | Go | 0 (+469) | Battle-tested hybrid code review tool combining deterministic pipelines with LLM agents for precise line-level comments across multi-language rulesets (NPE, thread-safety, XSS, SQL injection). |

### 🤖 AI Agents / Workflows

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | Python | 276,256 | The agent that grows with you—an adaptive agent framework designed to evolve with user needs and accumulate capabilities over time. |
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | Python | 123,662 | Gives AI agents eyes to see the entire internet. Read & search Twitter, Reddit, YouTube, GitHub, Bilibili, XiaoHongShu—zero API fees CLI interface. |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | JavaScript | 90,659 | Open-source AI job search agent scoring jobs 1-5 against CVs, tailoring ATS-friendly resumes, and tracking applications. Runs locally in Claude Code, Codex. |
| [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | Python | 87,624 | The #1 agentic social search engine researching topics across Reddit, X, YouTube, TikTok, HN, Polymarket & 15+ sources. |
| [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) | Dart | 77,829 (+2,375) | DeepSeek Harness bringing Claude Code and Codex agents to mobile—runs locally on phone, can remote-control computers. |
| [HKUDS/nanobot](https://github.com/HKUDS/nanobot) | Python | 51,004 | Your lightweight open-source personal agent for everyday task automation. |
| [CopilotKit/CopilotKit](https://github.com/CopilotKit/CopilotKit) | TypeScript | 39,409 | The Frontend Stack for Agents & Generative UI supporting React, Angular, Mobile, Slack, and more. Makers of the AG-UI Protocol. |
| [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | TypeScript | 0 (+1,281) | The best way to control Claude Code, Codex and more from any computer or phone—unified cross-device AI CLI management. |
| [kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer) | Python | 0 (+1,504) | Reverse engineer any website into a typed API client. Works with Claude Code, Codex, Cursor and OpenCode. |

### 📦 AI Applications

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [Thysrael/Horizon](https://github.com/Thysrael/Horizon) | Python | 0 (+950) | Your own AI-powered news radar generating daily briefings in English & Chinese—personalized information synthesis at scale. |
| [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | Python | 78,750 | LLM-powered multi-market stock analysis system with multi-source market data, real-time news, decision dashboard, and automated notifications supporting zero-cost scheduled runs. |
| [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) | Python | 150,854 | Generate HD short videos from a topic or keyword with automated AI workflow—leveraging LLMs for content automation. |
| [hugohe3/ppt-master](https://github.com/hugohe3/ppt-master) | Python | 86,902 | AI turns documents or topics into native PowerPoint decks with shapes, transitions, animations, data-backed charts, and audio narration from speaker notes. |
| [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | Python | 43,745 | Your Personal Trading Agent—autonomous AI for financial market operations. |
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | Python | 0 (+1,962) | AI skill providing design intelligence for building professional UI/UX across multiple platforms. |

### 🧠 LLMs / Training

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [huggingface/transformers](https://github.com/huggingface/transformers) | Python | 170,296 | The model-definition framework for state-of-the-art ML models in text, vision, audio, and multimodal—for both inference and training. |
| [ollama/ollama](https://github.com/ollama/ollama) | Go | 191,413 | Get up and running with Llama, Mistral, Gemma, DeepSeek, Qwen, and other models locally. The dominant local inference platform. |
| [open-compass/opencompass](https://github.com/open-compass/opencompass) | Python | 7,721 | LLM evaluation platform supporting 100+ datasets covering knowledge, reasoning, coding, science, language, long-context, and safety across major model providers. |
| [0xPlaygrounds/rig](https://github.com/0xPlaygrounds/rig) | Rust | 9,551 | Build modular and scalable LLM Applications in Rust—a systems-language approach to high-performance AI applications. |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | JavaScript | 328,983 | The agent harness performance optimization system with skills, instincts, memory, security, and research-first development for Claude Code, Codex, and beyond. |

### 🔍 RAG / Knowledge

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | Python | 164,990 | Turn any codebase with docs, SQL schemas, configs, and PDFs into a queryable knowledge graph using local deterministic AST parsing—no vector store required. |
| [open-webui/open-webui](https://github.com/open-webui/open-webui) | Svelte | 162,096 | User-friendly AI Interface supporting Ollama, OpenAI API, and more—the go-to self-hosted AI interface. |
| [langchain-ai/langchain](https://github.com/langchain-ai/langchain) | Python | 151,191 | The agent engineering platform providing abstractions for building LLM applications with tools, memory, and retrieval. |
| [Shubhamsaboo/awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps) | Python | 149,373 | 100+ AI Agents, Agent Skills and RAG Apps—all free and open source. Comprehensive curated collection of production-ready patterns. |
| [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | Go | 95,898 | Agent-native RAG engine grown into context infrastructure—battle-tested at enterprise scale. |
| [unclecode/crawl4ai](https://github.com/unclecode/crawl4ai) | Python | 89,430 | Apache-2.0 web crawler designed for AI agents—fully open source with self-hosting capability and free cloud credits. |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | Python | 82,594 | Compress tool outputs, logs, files, and RAG chunks before reaching LLM—20% fewer tokens for coding agents, 60-95% fewer for JSON. |
| [LibreChat-AI/LibreChat](https://github.com/LibreChat-AI/LibreChat) | TypeScript | 48,605 | Unified access to OpenAI, Claude, Gemini, DeepSeek, local models with Agents, MCP, Skills, Code Interpreter, Voice & Image Generation. |
| [milvus-io/milvus](https://github.com/milvus-io/milvus) | Go | 46,955 | High-performance, cloud-native vector database built for scalable vector ANN search—enterprise-grade retrieval infrastructure. |
| [langchain-ai/langgraph](https://github.com/langchain-ai/langgraph) | Python | 46,806 | Build resilient agents with LangGraph—stateful, multi-actor applications for complex agentic workflows. |

---

## 3. Trend Signal Analysis

Today's hot list reveals three distinct momentum patterns in the AI open-source ecosystem:

**Agent Portability & Edge Deployment:** The massive traction for **dsh-Go** (2,375 stars) and **t3code** (1,281 stars) signals a new wave of interest in making AI agents accessible beyond the desktop. The narrative of "agents in your pocket controlling your computer" resonates strongly, likely influenced by recent mobile AI hardware announcements and the maturation of on-device model capabilities (DeepSeek, local LLMs via Ollama).

**Agent-Enabled Tool Use:** Projects like **reverse-api-engineer** (1,504 stars) and **open-code-review** (469 stars) demonstrate growing demand for agents that can interact with external systems—websites, APIs, development tools. This aligns with the MCP (Model Context Protocol) ecosystem expansion and suggests 2026 will see agents becoming genuine productivity multipliers rather than novelty chatbots.

**Vertical AI Application Maturation:** The strong performance of domain-specific tools—**daily_stock_analysis** (78K stars), **MoneyPrinterTurbo** (150K stars), **Vibe-Trading** (43K stars)—indicates the ecosystem has moved beyond generic demos into production-grade vertical solutions. These projects leverage LLMs for workflow automation in finance, content creation, and specialized domains.

**Infrastructure Consolidation:** RAG and vector database projects maintain steady, massive stars (LangChain 151K, Milvus 46K, Qdrant 36K) indicating the retrieval-augmented generation pattern remains central to production AI systems despite some "RAG is dead" discourse.

---

## 4. Community Hot Spots

- **[dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) — Mobile Agent Harness:** With 2,375 stars in a single day, this project exemplifies the edge AI narrative. Developers should watch how it integrates with on-device models and whether it establishes a new pattern for ambient AI access.

- **[Graphify](https://github.com/Graphify-Labs/graphify) — Knowledge Graph RAG:** 164K stars and climbing. Moving beyond vector similarity to structured knowledge representation addresses key RAG limitations (brittleness, lack of relationships). Watch for production deployment patterns.

- **[ECC](https://github.com/affaan-m/ECC) — Agent Performance Optimization:** At 328K stars, this agent harness optimization system addresses a real pain point: making Claude Code/Codex more efficient. The "research-first development" approach is worth studying.

- **[Headroom](https://github.com/headroomlabs-ai/headroom) — Token Compression:** With LLMs priced per token, 20-95% token reduction is a compelling value proposition. This could become a standard layer in AI pipelines.

- **[OpenUI](https://github.com/thesysdev/openui) — Generative UI Standard:** Establishing an open standard for AI-generated interfaces could solve fragmentation in how AI outputs translate to user experiences. Watch adoption by major UI frameworks.

---

---
*This digest is auto-generated by [agents-radar](https://github.com/kouweizhu/agents-radar).*
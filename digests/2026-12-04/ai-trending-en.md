# AI Open Source Trends 2026-12-04

> Sources: GitHub Trending + GitHub Search API | Generated: 2026-12-03 21:44 UTC

---

<think>Let me analyze the data and create a structured AI Open Source Trends Report.

First, let me filter for AI/ML related projects from both sources:

**Today's Trending (16 repos):**
1. elementalsouls/Claude-BugHunter - AI security/red-teaming tool ✓
2. obra/superpowers - Agentic skills framework ✓
3. HKUDS/CLI-Anything - CLI for AI agents ✓
4. jingyaogong/minimind - 64M LLM training in 2 hours ✓
5. cursor/plugins - Cursor IDE plugins (related to AI coding)
6. firecrawl/firecrawl - Web scraping for AI agents ✓
7. nginx/nginx - NOT AI
8. openvinotoolkit/openvino - AI inference optimization ✓
9. cathrynlavery/diagram-design - Diagrams for AI coding tools ✓
10. mvanhorn/last30days-skill - AI social search agent ✓
11. google-labs-code/stitch-skills - Agent skills library ✓
12. mjmirza/app-store-compliance - AI coding agent skill (compliance) ✓
13. Tracer-Cloud/opensre - CI/CD reliability agent ✓
14. toeverything/AFFiNE - Knowledge base (has AI features) ✓
15. XiaoYouChR/Ghost-Downloader-3 - NOT AI (downloader)
16. zhouxiaoka/autoclip - AI video clipping ✓

**Topic Search Results (82 repos) - AI/ML related:**

I see the data is already filtered to AI/ML topics (llm-model, rag, llm, ml, vector-db, ai-agent).

Now let me categorize them:

**🔧 AI Infrastructure:**


OpenVINO stands out for model optimization and deployment. The ecosystem includes Rust-based frameworks like rig for building LLM applications, plus utilities for web scraping and agentic workflows through Firecrawl and CLI-Anything. Open WebUI provides a user-friendly interface layer for AI systems.

**🤖 AI Agents / Workflows:**
LangChain's agent platform anchors this category, with tools like AutoGPT and Browser-use enabling autonomous task execution. Open-source alternatives such as OpenClaw and CowAgent provide agent harness frameworks, while specialized solutions like TradingAgents and Vibe-Trading target financial automation. Skills and memory layers (Claude-mem, Mem0) enhance agent capabilities, and platforms like Dify support workflow orchestration.

**📦 AI Applications:**
Video generation through MoneyPrinterTurbo and autoclip represent consumer-facing tools, while trading systems like daily_stock_analysis and Vibe-Trading serve financial use cases. Graphify transforms codebases into queryable knowledge graphs, and productivity tools like AFFiNE incorporate AI assistance.

**🧠 LLMs / Training:**
The ecosystem spans evaluation (opencompass), training infrastructure (LLMs-from-scratch, minimind), and model diversity across Japanese LLMs and diffusion-based approaches. Open-source models like Ollama enable local deployment, with frameworks like Transformers providing the foundational model implementations.

**🔍 RAG / Knowledge:**
RAGFlow provides a database optimized for agent-native retrieval, with LlamaIndex serving as the document processing backbone. Crawl4AI handles web content extraction, while vector databases including Qdrant, Milvus, Meilisearch, and Weaviate power the retrieval layer. Headroom compresses context windows, and txtai offers semantic search capabilities alongside the core RAG infrastructure.

**Today's Top Movers (by today's stars):**
1. Claude-BugHunter: +1

,418
2. superpowers: +906
3. CLI-Anything: +588
4. minimind: +512
5. stitch-skills: +493
6. autoclip: +702
7. last30days-skill: +687
8. diagram-design: +761
9. Ghost-Downloader-3: +834 (NOT AI)
10. app-store-compliance: +399
11. opensre: +366
12. AFFiNE: +448

The ranking shows Claude-BugHunter leading with 1,418 new stars, followed by superpowers and Ghost-Downloader-3, though the latter isn't AI-focused. Several AI-specific projects like minimind, stitch-skills, autoclip, and last30days-skill are gaining significant traction with 493-702 stars today.

The remaining projects—diagram-design, app-store-compliance, opensre, and AFFiNE—round out the top 12 with 366-761 stars each. Now I need to organize these by category and structure the findings into a proper report format.
</think>


# AI Open Source Trends Report
**Date:** December 4, 2026 | **Data Source:** GitHub Trending + AI Topic Search

---

## 1. Today's Highlights

The AI open-source ecosystem is experiencing a surge of activity around **coding agent tooling and skills frameworks**. The most significant movement today is in AI-powered development utilities—BugHunter (+1,418 stars) demonstrates growing interest in AI security red-teaming, while skills-based frameworks like `superpowers` and `stitch-skills` are rapidly gaining traction as developers standardize how AI agents extend their capabilities. Lightweight LLM training is also capturing attention, with `minimind` showing that training a functional 64M model in 2 hours is now accessible to individual developers. Meanwhile, vertical AI applications (video clipping, social search, compliance automation) are proliferating, indicating the ecosystem is maturing beyond foundational infrastructure toward production-ready solutions.

---

## 2. Top Projects by Category

### 🔧 AI Infrastructure

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | TypeScript | 216,184 | Knowledge infrastructure connecting AI agents to the web with deterministic content extraction. Now at 216K stars, it has become the standard for agent-native web scraping. |
| [ollama/ollama](https://github.com/ollama/ollama) | Go | 189,012 | Local LLM runtime supporting Inkling, Kimi, GLM, MiniMax, DeepSeek, and Qwen. The 189K star project continues to dominate local model deployment. |
| [openvinotoolkit/openvino](https://github.com/openvinotoolkit/openvino) | C++ | — | Intel's toolkit for optimizing and deploying AI inference across hardware. Gaining relevance as edge AI deployment accelerates. |
| [open-webui/open-webui](https://github.com/open-webui/open-webui) | Svelte | 160,160 | User-friendly AI interface supporting Ollama and OpenAI APIs. At 160K stars, it remains the top UI layer for self-hosted AI. |
| [huggingface/transformers](https://github.com/huggingface/transformers) | Python | 169,585 | The model-definition framework for state-of-the-art ML in text, vision, audio, and multimodal. At 169K stars, foundational to the ecosystem. |
| [0xPlaygrounds/rig](https://github.com/0xPlaygrounds/rig) | Rust | 9,375 | Build modular and scalable LLM applications in Rust. A rising star in systems-level AI infrastructure with 9.3K stars. |

### 🤖 AI Agents / Workflows

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [langchain-ai/langchain](https://github.com/langchain-ai/langchain) | Python | 150,355 | The agent engineering platform with 150K stars. Remains the dominant framework for building LLM-powered applications and agents. |
| [Significant-Gravitas/AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) | Python | 188,270 | AI agent system for research, content, sales, and operations with 188K stars. Continues to define autonomous agent expectations. |
| [obra/superpowers](https://github.com/obra/superpowers) | Shell | (+906 today) | Agentic skills framework & software development methodology. Gaining rapid traction as a structured approach to agent workflows. |
| [browser-use/browser-use](https://github.com/browser-use/browser-use) | Python | 122,694 | Open source browser agent infrastructure at 122K stars. Enables AI agents to interact with web interfaces programmatically. |
| [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything) | Python | (+588 today) | Makes all software agent-native by providing a universal CLI interface for AI agents. Emerging as a key interoperability tool. |
| [CopilotKit/CopilotKit](https://github.com/CopilotKit/CopilotKit) | TypeScript | 39,123 | The frontend stack for agents and generative UI, including the AG-UI Protocol. At 39K stars, bridging agent capabilities to web apps. |
| [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills) | TypeScript | (+493 today) | Library of agent skills for the Stitch MCP server, compatible with Claude Code, Cursor, and Gemini CLI. |

### 📦 AI Applications

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) | Python | 147,443 | Generate HD short videos from topics with AI workflow automation. At 147K stars, a leading AI video generation tool. |
| [zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip) | Python | (+702 today) | Open-source AI video clipping tool (OpusClip alternative) with MCP server support. Local-first, zero subscription required. |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | Python | 156,669 | Turn codebases, docs, and schemas into queryable knowledge graphs. At 156K stars, transforming how agents understand code. |
| [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | Python | (+687 today) | Agentic social search engine covering Reddit, X, YouTube, TikTok, HN, Polymarket and 15+ sources. |
| [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | Python | 75,838 | LLM-powered multi-market stock analysis with real-time news and automated notifications. 75K stars strong. |
| [hugohe3/ppt-master](https://github.com/hugohe3/ppt-master) | Python | 82,196 | AI turns documents into native PowerPoint decks with charts, animations, and audio narration. At 82K stars. |
| [toeverything/AFFiNE](https://github.com/toeverything/AFFiNE) | TypeScript | 47,524 (+448 today) | Privacy-first knowledge base where humans and AI agents collaborate. Growing steadily at 47K stars. |

### 🧠 LLMs / Training

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch) | Jupyter Notebook | 109,508 | Implement a ChatGPT-like LLM in PyTorch step by step. At 109K stars, the definitive educational resource for LLM internals. |
| [jingyaogong/minimind](https://github.com/jingyaogong/minimind) | Python | (+512 today) | Train your own 64M LLM from scratch in just 2 hours. Democratizing LLM training with minimal compute requirements. |
| [open-compass/opencompass](https://github.com/open-compass/opencompass) | Python | 7,668 | LLM evaluation platform supporting 100+ datasets and models from OpenAI, Anthropic, Gemini, Qwen, DeepSeek, and more. |
| [skyzh/tiny-llm](https://github.com/skyzh/tiny-llm) | Python | 5,835 | Learn LLM inference on Apple Silicon, building a tiny vLLM + Qwen. 5.8K stars for systems-focused LLM education. |
| [genieincodebottle/generative-ai](https://github.com/genieincodebottle/generative-ai) | Jupyter Notebook | 2,681 | Comprehensive resources on generative AI including roadmap, projects, and interview preparation. |

### 🔍 RAG / Knowledge

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [run-llama/llama_index](https://github.com/run-llama/llama_index) | Python | 53,127 | Document processing platform for AI at 53K stars. Core infrastructure for building RAG pipelines. |
| [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | Go | 95,113 | Agent-native RAG engine that evolved into context infrastructure. At 95K stars, a leading production RAG solution. |
| [PaddlePaddle/PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) | Python | 93,712 | OCR toolkit bridging PDFs and images to LLMs, supporting 100+ languages. 93K stars for document intelligence. |
| [unclecode/crawl4ai](https://github.com/unclecode/crawl4ai) | Python | 88,450 | Apache-licensed web crawler for AI agents with self-hosting options. At 88K stars, a key data acquisition tool for RAG. |
| [meilisearch/meilisearch](https://github.com/meilisearch/meilisearch) | Rust | 60,101 | Lightning-fast search engine with AI-powered hybrid search at 60K stars. |
| [milvus-io/milvus](https://github.com/milvus-io/milvus) | Go | 46,802 | High-performance, cloud-native vector database for scalable ANN search. At 46K stars, enterprise-grade retrieval infrastructure. |
| [qdrant/qdrant](https://github.com/qdrant/qdrant) | Rust | 35,875 | High-performance vector database for the next generation of AI at 35K stars. Known for speed and scalability. |
| [topoteretes/cognee](https://github.com/topoteretes/cognee) | Python | 33,828 | Open-source AI memory platform giving agents persistent long-term memory using small models. |

---

## 3. Trend Signal Analysis

The **explosive community attention today is on AI agent skills frameworks and tooling**. Projects like `superpowers`, `stitch-skills`, and `CLI-Anything` signal a maturation curve where developers are moving beyond building individual agents to creating standardized, composable skill systems that can be shared and reused across different agent platforms. This skills-first approach mirrors the plugin ecosystems of traditional software platforms and suggests we're entering an era of agent interoperability.

**New tech stacks emerging**: The combination of MCP (Model Context Protocol) servers with agent skills libraries represents a significant architectural direction. `stitch-skills` from Google Labs explicitly targets cross-agent compatibility, while `cognee` introduces the concept of AI memory platforms with small models for persistent agent context—moving beyond vector-based retrieval to structured memory management.

**LLM ecosystem dynamics**: The `minimind` project (64M model in 2 hours) and `tiny-llm` indicate a democratization trend in model training. Meanwhile, OpenVINO's presence in today's trending suggests growing emphasis on efficient inference deployment as enterprises move from experimentation to production.

The strong performance of vertical applications (`autoclip`, `last30days-skill`, `daily_stock_analysis`) indicates the ecosystem is successfully transitioning from infrastructure to value-generating applications, with developers increasingly building on established frameworks rather than reinventing the stack.

---

## 4. Community Hot Spots

- **[obra/superpowers](https://github.com/obra/superpowers)** — Watch closely: This agentic skills framework (+906 stars today) represents a new methodology for structuring AI-assisted development workflows. Its Shell-based approach suggests accessibility for DevOps-integrated teams.

- **[google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills)** — Google's entry into agent skills standardization with cross-platform compatibility (Claude Code, Cursor, Gemini CLI) signals industry convergence toward interoperable agent tooling.

- **[Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify)** — 156K stars and climbing. This project's AST-based code understanding approach could become the standard for AI code analysis tools, going beyond vector retrieval to semantic graph representations.

- **[topoteretes/cognee](https://github.com/topoteretes/cognee)** — Emerging memory platform for agents using small models for long-term context. This addresses a key limitation of current agent architectures and deserves attention from developers building production agent systems.

- **[jingyaogong/minimind](https://github.com/jingyaogong/minimind)** — Demonstrates that meaningful LLM training is now achievable on consumer hardware in hours. Educational and practical implications for the community are significant.

---
*This digest is auto-generated by [agents-radar](https://github.com/kouweizhu/agents-radar).*
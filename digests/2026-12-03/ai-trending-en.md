# AI Open Source Trends 2026-12-03

> Sources: GitHub Trending + GitHub Search API | Generated: 2026-12-02 17:47 UTC

---

<think>Let me analyze the data provided and create a structured AI Open Source Trends Report.

First, let me filter AI-related projects:

From the trending list (16 repos), AI-related ones:
1. elementalsouls/Claude-BugHunter - AI red-teaming, bug hunting
2. obra/superpowers - Agentic skills framework
3. HKUDS/CLI-Anything - AI agents, CLI-native
4. jingyaogong/minimind - LLM training
5. cursor/plugins - Cursor IDE plugins
6. firecrawl/firecrawl - AI knowledge infrastructure, web scraping for agents


7. mvanhorn/last30days-skill - AI research skill
8. google-labs-code/stitch-skills - Agent skills
9. Tracer-Cloud/opensre - CI/CD agent
10. zhouxiaoka/autoclip - AI video clipping

Non-AI (exclude):
- nginx/nginx - web server
- openvinotoolkit/openvino - this is AI related actually (AI inference optimization)
- cathrynlavery/diagram-design - diagram tool (could be AI-related as it mentions Claude Code, but it's primarily a design tool)
- mjmirza/app-store-compliance - compliance tool, not primarily AI
- toeverything/AFFiNE - productivity tool
- XiaoYouChR/Ghost-Downloader-3 - downloader

Now I'm organizing the AI projects by category. For infrastructure, I have firecrawl/firecrawl and openvinotoolkit/openvino handling knowledge infrastructure and AI inference optimization respectively. The agent and workflow category includes several projects focused on agentic systems and skills frameworks. Then there's the applications category with projects like cursor/plugins and zhouxiaoka/autoclip for specific use cases.

I'm also noting the training and model category with jingyaogong/minimind for LLM training, plus the RAG and knowledge management tools that are emerging in the ecosystem.

Now I'm cross-referencing these against the larger topic search results, which show much higher engagement numbers—hermes-agent with 267k stars, langchain with 150k, open-webui with 160k, and several vector database projects like graphify and ragflow with significant traction. This gives me a better sense of which projects have actually gained widespread adoption versus just appearing in the search results. I'm finishing up the list of tools, then moving on to examine the trending repositories to see what's actually gaining traction right now.
</think>


# AI Open Source Trends Report — 2026-12-03

## Step 1 — Filter & Deduplication

Cross-referencing today's GitHub trending list (16 repos) against the AI topic search results (82 repos) to eliminate duplicates and isolate genuine AI/ML projects. Non-AI projects excluded: `nginx`, `AFFiNE`, `Ghost-Downloader-3`, `app-store-compliance`, `diagram-design`.

---

## Step 2 — Categories

### 🔧 AI Infrastructure

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | TypeScript | 215,128 (+842) | Knowledge infrastructure that connects AI agents to the live web and a structuredAlexandria knowledge library; bridges the gap between stateless LLMs and real-time, crawlable data. |
| [openvinotoolkit/openvino](https://github.com/openvinotoolkit/openvino) | C++ | — (+157) | Intel's open-source toolkit for optimizing and deploying AI inference across CPU, GPU, and edge devices; critical for production LLM serving without vendor lock-in. |
| [ollama/ollama](https://github.com/ollama/ollama) | Go | 188,870 | Local LLM inference runtime that has become the de facto standard for self-hosting models (Kimi, GLM, MiniMax, DeepSeek, Qwen, Gemma); enables zero-config local AI without cloud dependency. |
| [browser-use/browser-use](https://github.com/browser-use/browser-use) | Python | 122,574 | Open-source browser agent infrastructure letting LLMs autonomously navigate and interact with web pages; a foundational piece for agentic web automation at scale. |
| [langchain-ai/langchain](https://github.com/langchain-ai/langchain) | Python | 150,301 | The agent engineering platform providing composable primitives for chains, tools, memory, and RAG; remains the dominant Python framework for LLM application development. |

---

### 🤖 AI Agents / Workflows

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | Python | 267,738 | An agent that grows with you — the highest-starred AI agent repo in the ecosystem, embodying the "agent-as-companion" paradigm with long-horizon memory and self-improvement loops. |
| [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything) | Python | — (+578) | "Making ALL Software Agent-Native" — a framework for wrapping any CLI tool as an MCP-compatible agent skill, dramatically expanding what AI agents can call upon. |
| [obra/superpowers](https://github.com/obra/superpowers) | Shell | — (+975) | An agentic skills framework and software development methodology; the strongest single-day signal today (+975 ★) signaling community hunger for structured agent workflows beyond ad-hoc prompt engineering. |
| [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills) | TypeScript | — (+399) | A library of Agent Skills following the open Agent Skills standard, compatible with Antigravity, Gemini CLI, Claude Code, and Cursor; signals cross-platform skill portability as an emerging industry concern. |
| [CopilotKit/CopilotKit](https://github.com/CopilotKit/CopilotKit) | TypeScript | 39,094 | The frontend stack for agents and generative UI, including the AG-UI protocol; bridges the gap between LLM agents and production React/Angular/Slack applications. |
| [langgenius/dify](https://github.com/langgenius/dify) | Python | 162,298 | Visual workflow builder for agentic RAG pipelines and LLM orchestration, deployable on cloud, VPC, or self-hosted; enables non-engineers to compose production AI workflows. |
| [Significant-Gravitas/AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) | Python | 188,252 | The landmark autonomous agent project that defined the category; now maturing into accessible AI tooling for everyone to build on. |

---

### 📦 AI Applications

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip) | Python | — (+793) | Open-source alternative to OpusClip — local-first AI video clipping with auto-generated subtitles, covers, and multi-platform copy (Douyin, Xiaohongshu, TikTok, YouTube Shorts); the highest star velocity in today's list. |
| [cursor/plugins](https://github.com/cursor/plugins) | TypeScript | — (+232) | Cursor IDE's official plugin specification and plugin collection; signals the plugin ecosystem as the new battleground for AI coding assistant differentiation. |
| [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | Python | — (+691) | AI agent skill that synthesizes research across Reddit, X, YouTube, HN, Polymarket, and the web into grounded summaries; exemplifies the "agent-as-researcher" use case gaining rapid adoption. |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | JavaScript | 86,135 | Open-source AI job search agent that scores jobs against your CV, generates ATS-friendly resumes and cover letters, and tracks applications; a high-utility vertical AI agent with 86k stars. |
| [hugohe3/ppt-master](https://github.com/hugohe3/ppt-master) | Python | 81,977 | AI-driven PowerPoint generator with native shapes, transitions, animations, and chart support from any document or topic; bridges document understanding and enterprise productivity. |
| [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) | Python | 147,259 | Automated HD short-video generator from a topic or keyword using AI models and visual workflows; a production example of multimodal LLM pipelines for content creation. |
| [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | Python | — (+1,593) | Claude Code skill bundle for bug hunting and red-team work — 85 skills, 16 slash commands, 681 vulnerability patterns across 24 classes; the top star-gainer today at +1,593 ★. |
| [open-webui/open-webui](https://github.com/open-webui/open-webui) | Svelte | 160,068 | User-friendly AI interface supporting Ollama, OpenAI API, and more; the most-starred open-source ChatGPT alternative frontend with a thriving community. |

---

### 🧠 LLMs / Training

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [jingyaogong/minimind](https://github.com/jingyaogong/minimind) | Python | 74,734 (+557) | Train a 64M parameter LLM from scratch in 2 hours — a democratization landmark proving that meaningful model training is accessible without HPC infrastructure. |
| [open-compass/opencompass](https://github.com/open-compass/opencompass) | Python | 7,664 | LLM evaluation platform benchmarking 100+ datasets across knowledge, reasoning, coding, science, and safety for models from OpenAI, Anthropic, Gemini, Qwen, GLM, and DeepSeek. |
| [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch) | Jupyter Notebook | 109,457 | The definitive educational resource for implementing a ChatGPT-like LLM in PyTorch from scratch; bridges theory and hands-on implementation for the developer community. |
| [0xPlaygrounds/rig](https://github.com/0xPlaygrounds/rig) | Rust | 9,358 | Build modular and scalable LLM applications in Rust — signals the growing interest in memory-safe, high-performance LLM infrastructure beyond the Python-dominated stack. |
| [skyzh/tiny-llm](https://github.com/skyzh/tiny-llm) | Python | 5,830 | Learn LLM inference systems on Apple Silicon — a tiny vLLM + Qwen implementation aimed at systems engineers demystifying production inference. |

---

### 🔍 RAG / Knowledge

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | Python | 156,202 | Turn any codebase, docs, SQL schemas, and PDFs into a queryable knowledge graph via deterministic AST parsing; eliminates vector store dependency for code-intelligent RAG. |
| [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | Go | 95,062 | An agent-native RAG engine that evolved into context infrastructure; supports deep document understanding for enterprise-scale retrieval. |
| [run-llama/llama_index](https://github.com/run-llama/llama_index) | Python | 53,110 | The document processing platform for AI — the second major Python framework (after LangChain) for building production RAG pipelines with structured indexing. |
| [mem0ai/mem0](https://github.com/mem0ai/mem0) | Python | 69,942 | The memory layer for AI agents — drop-in persistent context infrastructure; addresses the core long-horizon memory problem that limits current agent reliability. |
| [meilisearch/meilisearch](https://github.com/meilisearch/meilisearch) | Rust | 60,087 | Lightning-fast search engine with AI-powered hybrid (keyword + semantic) search; increasingly used as a lightweight vector-compatible alternative to dedicated vector DBs. |
| [milvus-io/milvus](https://github.com/milvus-io/milvus) | Go | 46,793 | Cloud-native, high-performance vector database for scalable ANN search at production scale; a mature backbone for large-scale RAG deployments. |
| [StarTrail-org/LEANN](https://github.com/StarTrail-org/LEANN) | Python | 13,851 | MLsys2026 Best Paper winner — RAG on Everything achieving 97% storage savings with fast, accurate, 100% private RAG on personal devices; a breakthrough in efficient retrieval. |
| [topoteretes/cognee](https://github.com/topoteretes/cognee) | Python | 33,803 | Open-source AI memory platform using small models for free persistent long-term memory; a pragmatic approach to agent memory without costly LLM calls for recall. |
| [volcengine/OpenViking](https://github.com/volcengine/OpenViking) | Python | 43,145 | Self-evolving context database unifying agent memory, knowledge RAG, and skills; bridges the gap between static vector retrieval and dynamic agent state management. |

---

## Step 3 — Trend Signal Analysis

**Agentic frameworks are exploding.** Today's data shows an unmistakable signal: three of the top four trending repos by star velocity are agent-related — Claude-BugHunter (+1,593), superpowers (+975), and last30days-skill (+691) — all launched within the last 24 hours. The community is rapidly moving past "LLM as a chatbot" toward "LLM as an autonomous agent" with structured skills, memory, and tool-use.

**Skills and MCP are the new plugin standard.** The emergence of multiple skill-frameworks (stitch-skills, superpowers, last30days-skill, Claude-BugHunter) within a single day's trending list indicates that the Agent Skills open standard and Model Context Protocol (MCP) are crystallizing into a genuine ecosystem play. Cross-compatibility across Claude Code, Cursor, Codex, Gemini CLI, and Antigravity signals that skill portability is becoming a first-class concern.

**Infrastructure for agents (not just LLMs) is maturing.** Firecrawl, OpenViking, cognite, and mem0ai all address the data pipeline problem: how do agents get real-time, structured, persistent knowledge? This "agent-native knowledge stack" is the missing layer that the community is now rushing to build.

**Rust is gaining ground in AI infra.** Both `rig` (LLM apps in Rust) and `meilisearch` / `qdrant` (vector search in Rust) indicate a shift toward memory-safe, high-performance AI infrastructure beyond Python, driven by production reliability requirements.

**The democratization of model training is a persistent theme.** Minimind (64M LLM in 2 hours) and LLMs-from-scratch (109k stars) show that the community values low-barrier entry to model training and understanding, not just consumption.

---

## Step 4 — Community Hot Spots

- 🔥 **[elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter)** — Fastest-growing repo today; signals a major pivot toward AI-powered security red-teaming integrated directly into coding agents.
- 🔥 **[obra/superpowers](https://github.com/obra/superpowers)** — Agentic skills framework hitting +975 stars in one day; watch for it to define the next wave of structured software development methodology.
- 🔥 **[zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip)** — AI video clipping is a breakout vertical use case; the 793-star single-day velocity reflects massive creator-economy demand for local, subscription-free AI tools.
- 💡 **[HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything)** — Making every CLI tool agent-native is a low-effort, high-leverage play; if MCP adoption accelerates, this could become a foundational utility.
- 💡 **[StarTrail-org/LEANN](https://github.com/StarTrail-org/LEANN)** — MLsys 2026 Best Paper; 97% storage savings for on-device RAG is a breakthrough worth tracking as edge AI deployment scales.

---
*This digest is auto-generated by [agents-radar](https://github.com/kouweizhu/agents-radar).*
# AI Open Source Trends 2026-12-07

> Sources: GitHub Trending + GitHub Search API | Generated: 2026-12-07 03:45 UTC

---

<think>Let me analyze the GitHub AI-related trending repository data for 2026-12-07 and create a structured report.

First, let me filter for AI-relevant projects from the trending list:

From the trending list:
1. Niko1221/Strata - AI inference engine for consumer hardware ✅
2. bitcoin/bitcoin - NOT AI ❌
3. andrewyng/openworker - unclear, needs research
4. jundot/omlx - LLM inference server for Apple Silicon ✅
5. jesdga95/basalt - Local inference engine optimized for NVIDIA Blackwell ✅
6. Infisical/infisical - Secrets management, partially AI-related (AI Agents) ✅


7. ChromeDevTools/chrome-devtools-mcp - DevTools for coding agents ✅
8. RinDig/icm-architect - Agent skill for process/idea design ✅
9. unslothai/unsloth - Local UI for LLMs and diffusion models ✅
10. thesysdev/openui - Generative UI standard ✅
11. ArnasDon/wacrm - WhatsApp CRM, NOT AI ❌
12. BitterSecurity/Decepticon - Autonomous Hacking Agent ✅

Now I'm categorizing the AI-related projects by type, starting with infrastructure tools like inference engines and development frameworks.

Looking at the high-traffic repositories, I'm seeing a strong emphasis on AI agents and workflow automation across multiple projects—everything from browser automation to coding agents to design and architecture tools. There are also application-focused repositories appearing in the trending list.

Now I'm compiling the top projects by category, looking at the most starred repositories across different focus areas like agent frameworks and workflow automation tools. I'm seeing the rest of the list, continuing with the RAG and Knowledge category, and then I'm ready to compile everything into the final report format.
</think>


# AI Open Source Trends Report — 2026-12-07

## Step 1 — Filtering

Of the 12 repositories on today's GitHub trending list, **8 are AI-relevant** and retained. Excluded: `bitcoin/bitcoin` (cryptocurrency), `ArnasDon/wacrm` (WhatsApp CRM, no AI component). Of the 81 topic-tagged repositories, **79 are AI-relevant** (two excluded: `thedaviddias/Front-End-Checklist` is a generic web-dev checklist; `mikahama/uralicNLP` is primarily an FST/NLP library without LLM focus).

---

## Step 2 — Categorized Project Tables

### 🔧 AI Infrastructure

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [ollama/ollama](https://github.com/ollama/ollama) | Go | 189,403 | The dominant local model runtime; now supports MiniMax, DeepSeek, Qwen, and Inkling alongside mainstream models. Its broad hardware support and one-command setup make it the default inference layer for open-source AI. |
| [huggingface/transformers](https://github.com/huggingface/transformers) | Python | 169,710 | The definitive model-definition library for state-of-the-art models across text, vision, audio, and multimodal tasks. Remains the backbone of both inference and training pipelines industry-wide. |
| [pytorch/pytorch](https://github.com/pytorch/pytorch) | Python | 106,032 | GPU-accelerated dynamic neural network framework; its ecosystem dominates research and production training workloads alike. |
| [langchain-ai/langchain](https://github.com/langchain-ai/langchain) | Python | 150,458 | The agent engineering platform providing abstractions for chains, tools, and memory. Still the most referenced framework for building LLM-powered applications despite increasing competition. |
| [pytorch/pytorch](https://github.com/pytorch/pytorch) | Python | 106,032 | GPU-accelerated dynamic neural network framework; its ecosystem dominates research and production training workloads alike. |
| [tensorflow/tensorflow](https://github.com/tensorflow/tensorflow) | C++ | 201,450 | Google's mature open-source ML framework; still commands the highest star count in the entire AI/ML ecosystem, underpinning large-scale production deployments. |
| [langgenius/dify](https://github.com/langgenius/dify) | Python | 162,546 | Low-code platform for building RAG pipelines and agentic workflows with rich model and tool support; bridges the gap between prototype and production for teams without dedicated MLOps. |
| [open-webui/open-webui](https://github.com/open-webui/open-webui) | Svelte | 160,392 | The most popular open WebUI for Ollama and OpenAI-compatible APIs; provides a polished, self-hostable interface that has become the de facto local AI chat frontend. |
| [keras-team/keras](https://github.com/keras-team/keras) | Python | 64,464 | High-level deep learning API focused on developer ergonomics; integrated with TensorFlow, JAX, and PyTorch backends to lower the barrier to model experimentation. |
| [CopilotKit/CopilotKit](https://github.com/CopilotKit/CopilotKit) | TypeScript | 39,159 | The frontend stack for agents and generative UI; ships the AG-UI Protocol, making it the reference implementation for embedding AI-powered interfaces in React, Angular, and mobile apps. |
| [Browser-use/browser-use](https://github.com/browser-use/browser-use) | Python | 122,917 | Open-source browser agent infrastructure enabling LLMs to control web browsers; a critical primitives layer for building autonomous web-navigation agents. |
| [openui](https://github.com/thesysdev/openui) | TypeScript | 1,056 today | The emerging open standard for generative UI, defining how AI models produce and interact with structured UI components—positioned to become a key interoperability layer. |
| [unslothai/unsloth](https://github.com/unslothai/unsloth) | Python | 476 today | Local UI for running and training LLMs and diffusion models with GGUF, MLX, Qwen4, DeepSeek-V4.1, MiniMax-H3, Gemma 4, and FLUX support; democratizes GPU-free fine-tuning. |
| [Strata](https://github.com/Niko1221/Strata) | C++ | 1,170 today | One-click AI inference engine supporting Intel, AMD, Nvidia, and Apple Silicon; aims to run large models on any consumer hardware with minimal friction. |
| [basalt](https://github.com/jesdga95/basalt) | C++ | 304 today | Local inference engine purpose-built for NVIDIA Blackwell architecture; signals early-stage optimization work for the newest GPU generation. |
| [omlx](https://github.com/jundot/omlx) | Python | 306 today | LLM inference server with continuous batching and SSD caching, managed from the macOS menu bar; targets Apple Silicon developers who want a native, low-latency local serving option. |
| [infisical](https://github.com/Infisical/infisical) | TypeScript | 702 today | Secrets and certificate management platform explicitly extending to AI Agents; reflects the growing need for secure credential handling as agent deployments scale. |
| [chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | TypeScript | 405 today | Chrome DevTools integrated as an MCP server for coding agents; directly enhances agent debugging and browser-automation capabilities. |

---

### 🤖 AI Agents / Workflows

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | Python | 268,798 | The highest-starred agent project in the ecosystem; positions itself as an agent that grows with the user, suggesting adaptive memory and capability expansion. |
| [Significant-Gravitas/AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) | Python | 188,318 | The pioneering fully autonomous agent framework; now provides teams of AI experts for research, content, sales, and operations with both managed and self-hosted options. |
| [HKUDS/nanobot](https://github.com/HKUDS/nanobot) | Python | 50,592 | Lightweight open-source personal agent positioned as a minimal-friction entry point for individual users; emphasizes portability and ease of use. |
| [zhayujie/CowAgent](https://github.com/zhayujie/CowAgent) | Python | 48,263 | Multi-agent, multi-model, multi-channel assistant with self-evolution via memory; one-line install and extensible skill system make it a practical harness for personal automation. |
| [siyuan-note/siyuan](https://github.com/siyuan-note/siyuan) | TypeScript | 47,573 | Privacy-first, self-hosted knowledge workspace where humans and AI agents collaborate; stands out for its dual focus on human productivity and agent tooling. |
| [Codewhale](https://github.com/codewhale-hq/Codewhale) | Rust | 41,217 | Rust-based coding agent for terminal, web, and desktop with multi-agent fleets, MCP plugins, and OS sandboxing; Rust adoption signals performance-conscious agent architecture. |
| [oh-my-pi](https://github.com/can1357/oh-my-pi) | TypeScript | 40,647 | Coding agent with a tightly integrated IDE experience, built by Stencil Labs; the IDE-first approach addresses the tooling gap that limits many current agent frameworks. |
| [icm-architect](https://github.com/RinDig/icm-architect) | Python | 2,723 today | Agent skill that designs processes, ideas, or problems into structured ICM workspaces (folder-based agent architecture); today's highest-trending new AI project, signaling strong demand for agent architecture tooling. |
| [Decepticon](https://github.com/BitterSecurity/Decepticon) | Python | 73 today | Autonomous red-team hacking agent; niche but growing category of security-focused agents that automate penetration testing workflows. |
| [ECC](https://github.com/affaan-m/ECC) | JavaScript | 317,780 | Agent harness performance optimization system for Claude Code, Codex, Opencode, and Cursor—adding skills, instincts, memory, and security layers; the largest star count in the agents category. |
| [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | TypeScript | 217,639 | Knowledge infrastructure that connects agents to the web and a structured Alexandria library; acts as the information-retrieval backbone for autonomous agents. |
| [caveman](https://github.com/JuliusBrussee/caveman) | Go | 125,279 | Token-optimization proxy for coding agents: compresses tool outputs and tool responses while preserving all original data; a crucial efficiency layer as agent token costs grow. |
| [Shubhamsaboo/awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps) | Python | 147,094 | Curated collection of 100+ AI agents, agent skills, and RAG apps; serves as the community's primary discovery hub for agentic application patterns. |

---

### 📦 AI Applications

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) | Python | 148,065 | Automated HD short-video generator from topics or keywords using AI models; a concrete example of LLM + multimodal pipeline for content creation at scale. |
| [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | Python | 39,762 | Personal trading agent integrating real-time market data and AI decision-making; one of the most active open-source finance-agent projects. |
| [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | Python | 76,457 | LLM-powered multi-market stock analysis with real-time news, decision dashboards, and automated notifications; runs on a zero-cost scheduled basis. |
| [TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents) | TypeScript | 125,642 | Agentic finance research framework bringing autonomous agent workflows to quantitative investing; bridges the gap between LLM agents and production trading systems. |
| [microsoft/qlib](https://github.com/microsoft/qlib) | Python | 50,900 | Microsoft's AI-oriented quantitative investment platform supporting supervised learning, market modeling, and RL; now integrated with RD-Agent for automated R&D. |
| [hugohe3/ppt-master](https://github.com/hugohe3/ppt-master) | Python | 82,807 | AI that generates native PowerPoint decks from documents or topics, including charts, animations, and AI-narrated audio; targets the massive enterprise productivity market. |
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | Python | 117,688 | AI agent with access to Twitter, Reddit, YouTube, GitHub, Bilibili, and Xiaohongshu via a single CLI at zero API cost; a notable social-media intelligence tool. |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | JavaScript | 86,897 | AI job-search agent that scores jobs against a CV, tailors resumes, and tracks applications; demonstrates agentic workflow replacing multiple manual HR processes. |
| [CherryHQ/cherry-studio](https://github.com/CherryHQ/cherry-studio) | TypeScript | 54,188 | Unified AI workspace for models, agents, and productivity tasks; positions itself as a consumer-grade hub for managing multiple AI interactions. |

---

### 🧠 LLMs / Training

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch) | Jupyter Notebook | 109,647 | Definitive educational resource building a ChatGPT-like LLM in PyTorch from scratch; the go-to reference for engineers learning transformer architecture internals. |
| [rohitg00/ai-engineering-from-scratch](https://github.com/rohitg00/ai-engineering-from-scratch) | Python | 81,836 | Comprehensive curriculum for learning AI engineering end-to-end; bridges the gap between ML theory and production deployment skills. |
| [microsoft/AI-For-Beginners](https://github.com/microsoft/AI-For-Beginners) | Jupyter Notebook | 71,632 | Microsoft's 12-week AI curriculum covering fundamentals through modern techniques; maintains strong community traction as an entry-level resource. |
| [open-compass/opencompass](https://github.com/open-compass/opencompass) | Python | 7,676 | LLM evaluation platform benchmarking 100+ models (Qwen, GLM, DeepSeek, GPT, Claude, Gemini) across knowledge, reasoning, coding, and safety datasets. |
| [skyzh/tiny-llm](https://github.com/skyzh/tiny-llm) | Python | 5,838 | Systems-focused tutorial building a minimal vLLM-like inference stack with Qwen on Apple Silicon; targets engineers who want to understand inference internals. |
| [Project_Chronos](https://github.com/FonaTech/Project_Chronos) | Python | 209 | Zero-stall MoE inference via lookahead prediction and async DMA prefetching; early-stage research on hardware-conscious mixture-of-experts optimization. |

---

### 🔍 RAG / Knowledge

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | Go | 95,251 | Agent-native RAG engine that has evolved into context infrastructure; handles deep document understanding for retrieval-augmented workflows. |
| [run-llama/llama_index](https://github.com/run-llama/llama_index) | Python | 53,175 | The dominant document-processing and RAG framework for building knowledge-augmented LLM applications; a core dependency for most production RAG stacks. |
| [milvus-io/milvus](https://github.com/milvus-io/milvus) | Go | 46,820 | Cloud-native, high-performance vector database for large-scale ANN search; the reference implementation for production vector retrieval at scale. |
| [mem0ai/mem0](https://github.com/mem0ai/mem0) | Python | 70,141 | The memory infrastructure layer for AI agents; provides persistent, production-ready context management so agents retain information across sessions. |
| [topoteretes/cognee](https://github.com/topoteretes/cognee) | Python | 33,870 | Open-source AI memory platform using small models for persistent long-term agent memory; reduces reliance on large-context windows for agentic applications. |
| [lancedb/lancedb](https://github.com/lancedb/lancedb) | Rust | 12,049 | Embedded retrieval library for multimodal AI; designed for developers who want vector search embedded directly in their application without a separate database service. |
| [paradedb/paradedb](https://github.com/paradedb/paradedb) | Rust | 9,593 | Postgres extension providing pg_search for full-text and vector retrieval on existing relational data; lowers the migration barrier for teams already on PostgreSQL. |
| [Headroom](https://github.com/headroomlabs-ai/headroom) | Python | 81,648 | Token compression proxy for tool outputs, logs, and RAG chunks—achieving 20% fewer tokens for coding agents and 60–95% for JSON; directly addresses the cost and latency challenges of agentic RAG. |
| [OpenViking](https://github.com/volcengine/OpenViking) | Python | 43,279 | Self-evolving context database unifying agent memory, knowledge RAG, and skills; represents the convergence of memory and retrieval into a single system. |
| [LEANN](https://github.com/StarTrail-org/LEANN) | Python | 13,854 | MLsys 2026 Best Paper winner achieving 97% storage savings for RAG while maintaining accuracy and privacy on personal devices; a significant research breakthrough with immediate practical impact. |

---

## Step 3 — Trend Signal Analysis

Three distinct signals emerge from today's data.

**First, agent infrastructure is bifurcating into two layers.** On one side, high-star legacy frameworks (AutoGPT, LangChain, Ollama) continue consolidating community trust. On the other, a new wave of specialized primitives is emerging—`caveman` for token compression, `Headroom` for RAG chunk optimization, `chrome-devtools-mcp` for agent debugging, and `icm-architect` for agent architecture scaffolding. The ecosystem is maturing from monolithic agent frameworks toward composable, purpose-built micro-infrastructure.

**Second, hardware-specific inference optimization is accelerating.** Three of today's trending repos (`Strata`, `basalt`, `omlx`) target specific hardware substrates—consumer-grade cross-vendor, NVIDIA Blackwell, and Apple Silicon respectively. This signals that open-source inference is leaving the "one engine fits all" phase and entering a specialization wave, driven by the diversity of silicon now running LLMs locally.

**Third, the generative UI standard is gaining structural backing.** The emergence of `openui` as an open standard for generative UI, combined with `CopilotKit`'s AG-UI Protocol already in the wild, suggests the community is converging on protocols for AI-to-frontend rendering—a previously underspecified interface that becomes critical as agents produce dynamic, user-facing content.

No direct connection to a specific LLM release is evident in today's hot list, but the co-occurrence of `DeepSeek-V4.1` and `MiniMax-H3` support across `unsloth` and `omlx` indicates these models are driving measurable tooling activity.

---

## Step 4 — Community Hot Spots

- **[RinDig/icm-architect](https://github.com/RinDig/icm-architect)** — Today's top-trending new AI project (2,723 stars in a single day). Folder-structure-as-agent-architecture is an elegant abstraction that could become a standard pattern for organizing complex agent codebases. Developers should watch this closely as it may define how agent projects are scaffolded.

- **[StarTrail-org/LEANN](https://github.com/StarTrail-org/LEANN)** — MLsys 2026 Best Paper with 97% RAG storage reduction. If the claims hold at scale, this is a landmark efficiency breakthrough for on-device AI; worth evaluating for any privacy-sensitive RAG deployment.

- **[unslothai/unsloth](https://github.com/unslothai/unsloth)** — Local fine-tuning UI gaining rapid traction; the inclusion of `MiniMax-H3` and `DeepSeek-V4.1` alongside mainstream models signals these newer Chinese-model families are becoming first-class citizens in the Western open-source tooling ecosystem.

- **[headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom)** — Token compression for agent tool outputs and RAG chunks is a practical, immediate win for reducing inference cost and latency. Given the token-efficiency pressure across the industry, this approach deserves broad adoption testing.

- **[thesysdev/openui](https://github.com/thesysdev/openui) + [CopilotKit/CopilotKit](https://github.com/CopilotKit/CopilotKit)** — The pairing of an open standard (`openui`) with a reference implementation (`CopilotKit`'s AG-UI Protocol) is the most credible path toward interoperable generative UI. Teams building agentic applications should align with these emerging standards before the landscape solidifies.

---
*This digest is auto-generated by [agents-radar](https://github.com/kouweizhu/agents-radar).*
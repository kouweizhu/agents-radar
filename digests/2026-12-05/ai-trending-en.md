# AI Open Source Trends 2026-12-05

> Sources: GitHub Trending + GitHub Search API | Generated: 2026-12-05 03:47 UTC

---

<think>Let me analyze the data provided and create a structured AI Open Source Trends Report.

First, let me filter the AI-related projects from both data sources:

**From Today's Trending (11 repos):**
1. `mattpocock/skills` - Shell tool for engineers - NOT AI
2. `bitcoin/bitcoin` - NOT AI
3. `thesysdev/openui` - Generative UI standard - AI-related (UI generation with AI)
4. `andrewyng/openworker` - unclear, likely AI-related
5. `Universidade-Livre/ciencia-da-computacao` - CS education - NOT AI
6. `ravindu644/Droidspaces-OSS` - Container runtime - NOT AI


7. `BitterSecurity/Decepticon` - Autonomous Hacking Agent - AI-related
8. `Infisical/infisical` - Secrets management for AI agents - AI-adjacent
9. `cursor/plugins` - Cursor IDE plugins - AI-adjacent
10. `ChromeDevTools/chrome-devtools-mcp` - Chrome DevTools for coding agents - AI-adjacent
11. `TauricResearch/TradingAgents` - AI trading agent - AI-related

Now I'm going through the AI Topic Search results, which includes several Python projects like NousResearch/hermes-agent and Panniantong/Agent-Reach that are clearly AI-focused, along with others that appear to be domain-specific applications using AI agents. Looking through more repositories focused on AI agents and assistants across different programming languages, with some featuring specialized capabilities like agent orchestration, multi-model support, and IDE integration. Continuing through the list, I'm seeing more AI infrastructure and tooling projects—vector databases like Milvus and Qdrant, open-source frameworks like LlamaIndex and txtai, and libraries for building LLM applications in various languages including Java and Rust. Finishing up the library list with langchain and then moving into the larger projects—video generation tools, browser automation for AI agents, and a bunch of resources covering AI agents and RAG applications including knowledge graph generation, document parsing, web crawling, and memory systems. Continuing through the list, I see more specialized projects focused on LLM evaluation, inference optimization, and benchmarking, along with some security-focused tools and resources for working with LLMs in specific domains like finance and robotics.

Now I'm organizing everything into the main categories—starting with AI infrastructure, which covers the foundational tools and platforms like TensorFlow, PyTorch, Transformers, and the various agent frameworks and runtimes that let developers build and deploy AI systems. I'm also noting some borderline cases like OpenUI and browser-use that blur the line between infrastructure and applications.

For AI Agents and Workflows, I'm seeing a strong emphasis on agent orchestration and automation—the Hermes agent system, various trading agents, autonomous tools like AutoGPT and browser-use, plus specialized frameworks for coding assistance and job searching. RAG and Knowledge systems are another major category with vector databases like Milvus and Qdrant leading the space, alongside tools like LlamaIndex for retrieval and platforms like RAGFlow that combine multiple capabilities. The application layer is starting to emerge with projects like MoneyPrinterTurbo for video generation and Stockfish for chess. I'm noticing a few other projects that don't fit neatly into these categories—Chrome DevTools integration, Cursor plugins, and OpenUI all seem like supporting infrastructure for AI agents rather than core components. I should probably note these as secondary additions to the infrastructure section.

Now I'm filtering out the repositories that aren't directly AI-related and organizing what remains by category to prepare the final report. Continuing through the remaining projects in the list, I'm seeing more Python repositories focused on AI agent frameworks, coding assistants, and specialized tools like stock analysis and education platforms, along with a few TypeScript entries for IDE integration and workflow management tools. Continuing through the remaining projects in the vector database and retrieval space, looking at some newer entries like ParadeDB and Databend that are gaining traction, along with some specialized libraries for memory management and search functionality. Looking at the rest of the repository list, I'm seeing more specialized AI applications—trading agents, coding tools, browser automation, and various productivity apps that integrate AI capabilities like video generation and document processing. Continuing through the list, I'm seeing more specialized AI tools like DeepTutor for education, crawler frameworks, memory systems, and productivity platforms, along with various agent and LLM-related repositories. I notice there are also some tools like tiny-llm and opencompass focused on model training and evaluation, though some entries appear incomplete.

Looking at the trending repositories now—there are some interesting ones like OpenUI for generative UI, Decepticon for autonomous hacking, and several agent-focused tools like Infisical's secrets management and Chrome DevTools integration. I need to organize these by category and pick the most significant projects to highlight in the report. I'm continuing through the top projects, noting that many are TypeScript-based tools for agent integration—Chrome DevTools, Cursor plugins, and various agent frameworks. Some projects like openworker don't have clear documentation, so I'm being cautious about categorizing them without more information. I'm noting the metadata format for stars includes the daily growth, like hermes-agent showing 268,393 total with an unspecified daily increase. I'm seeing that today's new stars are listed separately in the data, so I need to match the trending repositories with their actual daily counts rather than pulling from the topic search numbers. For the non-trending projects, I'll just use the total stars without a daily figure.

Now I'm ready to compile the final report with this structure in mind. Now I'm compiling the specific projects for the AI Applications category, pulling together repositories that represent practical implementations like video generation, browser automation, and specialized AI assistants across different domains.
</think>


# AI Open Source Trends Report — 2026-12-05

## 1. Today's Highlights

The AI open-source ecosystem today shows a decisive shift toward **agent-native tooling and vertical applications**. The single most striking signal is the surge of coding agents built around the MCP (Model Context Protocol) — the `ChromeDevTools/chrome-devtools-mcp` (+158 ★ today) and `cursor/plugins` (+279 ★ today) both target agent-to-IDE integration, signaling that MCP is rapidly becoming the de-facto standard for tool-augmented agents. `OpenUI` from The Sys Dev Foundation (+231 ★) proposes an open standard for **generative UI**, a nascent but high-impact direction where LLMs produce component trees instead of raw HTML. On the offensive security side, `BitterSecurity/Decepticon` (+28 ★) is an autonomous red-team agent, a reminder that AI agents are being actively weaponized. Meanwhile, **Finance AI** continues to attract massive community interest — `TauricResearch/TradingAgents` appears on both the trending list (+215 ★) and the topic search (125,204 total ★), alongside the dedicated `HKUDS/Vibe-Trading` project.

---

## 2. Top Projects by Category

### 🔧 AI Infrastructure

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [open-webui/open-webui](https://github.com/open-webui/open-webui) | Svelte | 160,253 | A user-friendly web UI for Ollama and OpenAI-compatible endpoints, now a reference front-end for self-hosted LLM deployments. Its massive star count reflects the community's demand for local AI access without vendor lock-in. |
| [ollama/ollama](https://github.com/ollama/ollama) | Go | 189,142 | The standard local model runtime supporting dozens of open-weight models (DeepSeek, Qwen, Gemma, etc.) with a single CLI. Remains the backbone of the local LLM movement with consistent, high-velocity development. |
| [langchain-ai/langchain](https://github.com/langchain-ai/langchain) | Python | 150,397 | The agent engineering platform providing composable primitives for chains, tools, and memory. Despite ecosystem fragmentation, it remains the most referenced scaffold for LLM application development. |
| [langgenius/dify](https://github.com/langgenius/dify) | Python | 162,433 | A visual workflow studio for building RAG pipelines and agentic applications, deployable on cloud or self-hosted. Bridges the gap between prototype and production for teams without dedicated MLOps. |
| [CopilotKit/CopilotKit](https://github.com/CopilotKit/CopilotKit) | TypeScript | 39,137 | The frontend stack for agents and generative UI, including the AG-UI Protocol. Provides React/Angular/Slack integrations that let developers embed AI copilots directly into existing products. |
| [browser-use/browser-use](https://github.com/browser-use/browser-use) | Python | 122,767 | Open-source infrastructure for deploying LLM agents that autonomously control a web browser. Enables end-to-end automation of multi-step web tasks — a critical primitive for agentic workflows. |
| [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | TypeScript | — (158 today) | A Chrome DevTools MCP server that exposes browser inspection capabilities directly to coding agents. Represents the growing MCP ecosystem where IDE and debugging tools are exposed as agent tools. |
| [cursor/plugins](https://github.com/cursor/plugins) | TypeScript | — (279 today) | Cursor's official plugin specification and reference implementations. Signals that AI-augmented IDEs are becoming extensible platforms, not just standalone products. |

### 🤖 AI Agents / Workflows

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | Python | 268,393 | An adaptive agent that grows with user interaction, built by the Nous Research team. Its top-star position underscores the community's appetite for agents that learn and persist across sessions. |
| [TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents) | TypeScript | 125,204 (+215 today) | A research-grade framework for agentic finance — autonomous agents that gather market data, run analyses, and generate trading signals. Bridges the gap between academic AI research and quant finance workflows. |
| [Significant-Gravitas/AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) | Python | 188,279 | The pioneering autonomous agent project that sparked the agent wave; now mature with team-based expert agents for research, content, and operations. Continues to dominate both stars and mindshare. |
| [Codewhale-hq/Codewhale](https://github.com/codewhale-hq/Codewhale) | Rust | 41,211 | An open-source Rust-based coding agent with multi-agent fleets, MCP/plugin support, and OS sandboxing. Its Rust implementation targets performance-critical agent workloads where Python overhead is unacceptable. |
| [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | Python | 39,637 | A personal trading agent framework from HKU's Data Science lab, emphasizing ease of setup for retail traders who want LLM-driven market intelligence. |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | JavaScript | 86,520 | An AI job-search agent that scores positions against the user's CV, generates ATS-optimized resumes, and tracks applications — a practical vertical agent solving a real-world pain point. |
| [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) | Python | — (28 today) | An autonomous red-team hacking agent for offensive security operations. Its emergence on the trending list signals that agent autonomy is being actively applied to security research beyond defensive tooling. |

### 📦 AI Applications

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) | Python | 147,578 | Generates HD short videos from a topic or keyword using automated LLM workflows. Demonstrates the commercial viability of AI-generated multimedia content for marketing and social media use cases. |
| [PaddlePaddle/PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) | Python | 93,803 | A production-ready OCR toolkit that converts PDFs and images to structured LLM-ready data across 100+ languages. Essential infrastructure for document-intensive AI pipelines. |
| [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | TypeScript | 216,901 | Web crawling and extraction infrastructure purpose-built for AI agents, with a hosted cloud tier and self-hostable Apache-2.0 crawler. The "Alexandria" knowledge library differentiates it from generic scrapers. |
| [Shubhamsaboo/awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps) | Python | 146,900 | A curated collection of 100+ open-source AI agent and RAG applications — the most comprehensive reference for builders seeking starting points or architectural patterns. |
| [HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor) | Python | 65,624 | A lifelong personalized tutoring agent using LLMs for adaptive learning. Represents the growing class of AI education applications that go beyond static courseware. |
| [thesysdev/openui](https://github.com/thesysdev/openui) | TypeScript | — (231 today) | An open standard for generative UI where LLMs produce structured component trees rather than HTML strings. This is a nascent but potentially disruptive direction for AI-native frontend development. |

### 🧠 LLMs / Training

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [huggingface/transformers](https://github.com/huggingface/transformers) | Python | 169,629 | The canonical model-definition framework for state-of-the-art models across text, vision, audio, and multimodal tasks. Remains the foundation of the open-source ML ecosystem. |
| [tensorflow/tensorflow](https://github.com/tensorflow/tensorflow) | C++ | 201,372 | Google's open-source ML framework serving the broadest range of deployment targets, from mobile to cloud. Still the framework of record for enterprise production deployments. |
| [pytorch/pytorch](https://github.com/pytorch/pytorch) | Python | 105,971 | Meta's dynamic neural network framework with GPU acceleration — the dominant choice for research prototyping and an increasing share of production workloads. |
| [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch) | Jupyter Notebook | 109,564 | A landmark educational resource that walks through building a ChatGPT-class LLM in PyTorch from scratch. The most-starred AI learning resource on GitHub, reflecting massive developer demand to understand transformer internals. |
| [open-compass/opencompass](https://github.com/open-compass/opencompass) | Python | 7,675 | A comprehensive LLM evaluation platform benchmarking 100+ models (OpenAI, Anthropic, DeepSeek, Qwen, etc.) across knowledge, reasoning, coding, and safety datasets. Critical for the community's ability to compare model advances objectively. |
| [skyzh/tiny-llm](https://github.com/skyzh/tiny-llm) | Python | 5,835 | A tutorial project building a minimal vLLM-like inference system for Apple Silicon using Qwen. Targets systems engineers who want to understand LLM inference internals without the complexity of production-grade frameworks. |

### 🔍 RAG / Knowledge

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [run-llama/llama_index](https://github.com/run-llama/llama_index) | Python | 53,137 | The dominant document processing and retrieval-augmented generation framework for building LLM applications over private data. Its plugin ecosystem covers every major vector store and LLM API. |
| [milvus-io/milvus](https://github.com/milvus-io/milvus) | Go | 46,810 | The high-performance, cloud-native vector database built for scalable approximate nearest-neighbor search at production scale. Supports billions of vectors with horizontal scaling. |
| [qdrant/qdrant](https://github.com/qdrant/qdrant) | Rust | 35,886 | A Rust-based vector database and search engine optimized for the next generation of AI, available as a managed cloud service. Known for its filtering capabilities and speed on dense embedding workloads. |
| [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | Go | 95,175 | An agent-native RAG engine that has evolved into context infrastructure for AI applications. Its "deep-doc" understanding approach goes beyond chunk-level retrieval to capture document semantics. |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | Python | 157,141 | Transforms codebases, docs, SQL schemas, and PDFs into queryable knowledge graphs — replacing vector retrieval with structured graph traversal for richer, deterministic context. |
| [mem0ai/mem0](https://github.com/mem0ai/mem0) | Python | 70,067 | The memory layer for AI agents — persistent, production-ready context that survives across sessions. Designed as a drop-in infrastructure component for any agent framework. |
| [topoteretes/cognee](https://github.com/topoteretes/cognee) | Python | 33,842 | An open-source memory platform for agents using small models to compress and persist long-term memory at zero cost. Targets the growing need for agents that accumulate knowledge without expensive context windows. |
| [paradedb/paradedb](https://github.com/paradedb/paradedb) | Rust | 9,590 | A Postgres extension providing full-text and vector search alongside structured data — enabling teams to add RAG capabilities without a separate vector database infrastructure. |

---

## 3. Trend Signal Analysis

**Coding agents and MCP adoption are the dominant signal today.** The simultaneous appearance of `ChromeDevTools/chrome-devtools-mcp`, `cursor/plugins`, and the broader MCP ecosystem projects indicates that the Model Context Protocol has crossed the chasm from niche experiment to mainstream standard. Developers are now building MCP servers as the default way to expose tools, data sources, and IDE capabilities to LLM agents — the same pattern that made REST APIs ubiquitous for web services.

**Generative UI is emerging as a discrete category.** `OpenUI` (+231 ★ today) and the CopilotKit/AG-UI work represent a fundamental shift: instead of LLMs generating HTML or React code, they produce structured component trees that render natively. This could solve the reliability and styling problems that have plagued LLM-generated frontends, and it positions AI UI as a first-class engineering concern rather than a hack.

**Finance AI agents are attracting disproportionate community attention.** `TradingAgents` (trending +215 ★, 125k total), `Vibe-Trading` (39k), and the broader quant-AI cluster (Qlib, OpenBB, stock analysis projects) form a coherent ecosystem. This reflects both the high commercial value of alpha generation and the availability of reliable market data APIs that make experimental trading agents tractable.

**Memory and context infrastructure is maturing.** The `mem0`, `cognee`, `claude-mem`, and knowledge graph projects (`Graphify`, `OpenViking`) collectively signal that the community recognizes persistent, structured memory as essential for useful agents — not an afterthought. This is a healthy architectural evolution from one-shot LLM calls.

---

## 4. Community Hot Spots

- **[ollama/ollama](https://github.com/ollama/ollama)** — The local LLM runtime is the foundation for most agent experiments. With support for DeepSeek, Qwen, and dozens of other models, it is the lowest-friction path from prompt to running model. Watch for its upcoming model management and quantization features.

- **[CopilotKit/CopilotKit](https://github.com/CopilotKit/CopilotKit) + [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp)** — MCP is the integration layer that will determine whether agents are toys or tools. These two repos represent the two poles of the MCP ecosystem (frontend UI and browser debugging), and the patterns they establish will propagate across all agent tooling.

- **[Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify)** — Knowledge graphs over codebases are a compelling alternative to vector RAG because they preserve deterministic, relational context. As agents are applied to larger engineering tasks, graph-based retrieval will become increasingly competitive with embedding-based approaches.

- **[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)** — At 268k stars, this is the highest-starred AI agent on GitHub. Its adaptive, growing architecture signals a shift from static prompt-and-respond agents toward systems that accumulate capability over time — a direction the broader agent ecosystem will likely follow.

- **[paradedb/paradedb](https://github.com/paradedb/paradedb)** — Embedding vector search into Postgres eliminates an entire infrastructure dependency for teams already running relational data. If performance benchmarks continue to improve, this could displace standalone vector databases for the majority of mid-scale RAG workloads.

---
*This digest is auto-generated by [agents-radar](https://github.com/kouweizhu/agents-radar).*
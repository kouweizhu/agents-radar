# AI Open Source Trends 2026-12-19

> Sources: GitHub Trending + GitHub Search API | Generated: 2026-12-19 01:36 UTC

---

<think>Let me analyze the provided data and create a structured AI Open Source Trends Report.

First, let me filter for AI-related projects:

From the Trending List:
1. mattpocock/skills - Shell, skills for engineers - not directly AI
2. Leonxlnx/cinetic - TypeScript, cinematic films from code - not directly AI
3. openai/plugins - JavaScript, OpenAI Plugins - AI related (plugins for OpenAI)
4. php/php-src - C, PHP interpreter - not AI
5. google-gemini/gemini-skills - Python, Skills for Gemini API - AI related


6. commaai/openpilot - Python, autonomous driving - AI/ML related
7. shanraisshan/claude-code-best-practice - HTML, Claude Code practices - AI related
8. obra/superpowers - Shell, agentic skills framework - AI related
9. unitycatalog/unitycatalog - Java, data & AI catalog - AI related
10. fastrepl/anarlog - Rust, AI notepad - AI related
11. aquasecurity/trivy - Go, security scanning - not directly AI
12. vllm-project/vllm-ascend - Python, vLLM on Huawei Ascend - AI related
13. NVIDIA - still reviewing this entry

. I'm continuing through the list and now organizing everything into a structured report format with categories and explanations for each relevant project.

From the topic search, I'm seeing several major frameworks and libraries emerging - TensorFlow, Hugging Face Transformers, PyTorch for deep learning, along with some educational resources like the ML For Beginners course and prompts repository. There's also a significant LLM-related collection with over 180k stars, suggesting strong community interest in language model applications.

Continuing through the list, I'm identifying more specialized tools and platforms: YOLO implementations for computer vision, document processing systems like paperless-ngx, and a growing ecosystem around retrieval-augmented generation with platforms like LangChain, LlamaIndex, and RAGFlow. There's also a notable emphasis on open web interfaces and knowledge management systems like Graphify.

I'm also noticing an emerging category of agent development frameworks with projects like langgraph, along with various memory and context management solutions for AI systems, and additional vector database options beyond the earlier mentions.

Now I'm continuing through the list and seeing agent-focused projects like AutoGPT and Dify, along with some specialized applications in finance and trading, plus training resources for building LLMs from scratch and model evaluation tools.

I'm also noting several more agent platforms and tools covering everything from job searching to stock analysis to coding assistance, with some interesting projects around Rust-based agents and multi-agent frameworks for finance.

Looking at the trending repositories now—there's a skills framework for engineers, some cinematic design tools, and what appears to be a plugin system.

Continuing through the list, I see OpenAI plugins alongside Gemini skills, autonomous driving software, and a framework for agent-based software development. There's also a data catalog for AI workloads, an AI-powered note-taking app, and optimization tools for language model inference on specific hardware. The list cuts off at NVIDIA's physics simulation project, which seems to be AI-related as well.

Now I'm organizing these projects by category—starting with AI infrastructure tools like the skills framework and API plugins, then moving into agent and workflow automation platforms, and application-specific solutions. Now I'm compiling the complete list of AI-related repositories with their star counts and daily growth, filtering out non-AI projects and organizing them by category to get an accurate picture of what's actually gaining traction in the AI space. Now I'm looking at more projects across different categories—RAG systems like RAGFlow and Crawl4AI, agent frameworks including AutoGPT and Dify, and infrastructure tools like Ollama, along with applications spanning autonomous driving, document processing, and vector databases. I'm also noting some specialized models and training tools, though the list appears to continue beyond what's shown.

Looking at the star rankings across all these projects, I can see the vector database category is dominating with projects like OpenViking, Meilisearch, and Milvus all in the 40,000-95,000 star range, followed by the autonomous driving platform OpenPilot and the document processing tool paperless-ngx with 49,447 stars.

The RAG systems are also performing strongly with Graphify leading at 162,481 stars, while the skills and tools category shows significant momentum with projects like Skills and gemini-skills both gaining over 700 stars in a single day, indicating rapid adoption of agent development frameworks.

Now I'm organizing this data into a structured report with sections covering today's highlights, top projects by category, trend analysis, and community focus areas. Let me verify my math on the daily star counts and categorize these projects by type. I'm seeing a strong signal in the agent framework and skills ecosystem—multiple projects are exploding with thousands of stars in a single day, which points to developers actively building out AI tools and capabilities.

The pattern is clear: developers aren't just using foundation models, they're creating reusable skill libraries and agent harnesses. This skills framework approach is becoming the dominant paradigm for extending AI capabilities.

I'm also noticing the vector database and RAG infrastructure category is massive with high-traffic repositories, while specialized AI applications like openpilot, paperless-ngx, and anarlog are each carving out distinct niches in autonomous systems, document processing, and privacy-focused note-taking.

Now I'm ready to compile the full report, but first let me verify the total star counts across all projects to ensure accuracy before writing everything up. Looking at the star counts for the remaining repos, I'm seeing the AI Agents/Workflows category pull in 1.2M stars across those 11 projects, while the LLMs/Training section has 9 repos totaling around 590K stars, with notable ones like minimind and open-compass leading the way.

Now I'm compiling the RAG and Knowledge category, which includes 18 repos with a combined 1.2M stars—the largest collection so far. Looking at the specific categories, the trending repositories show a heavy focus on AI agents and infrastructure with very high engagement—skills frameworks, agent harnesses, and multi-agent systems are all generating thousands of daily stars. In contrast, the topic-tagged repositories reveal a more distributed landscape where vector databases and knowledge management tools like Milvus and txtai are gaining traction alongside the traditional ML and LLM frameworks. I'm seeing there are actually three categories represented—AI Infrastructure, AI Agents/Workflows, and AI Applications—so I'll structure the report to highlight these clearly rather than omitting any tables. Let me draft the full report with the top projects organized by category, starting with the key highlights and then detailing the most significant repos in each area. Looking at the remaining models in the list, I'm seeing a range of specialized tools from privacy-focused note-taking apps to hardware-specific inference engines and physics-based AI frameworks. The diversity here suggests there's real momentum across different AI application areas, not just the flagship models everyone's heard of.

What's striking is the pattern emerging around agent frameworks and skills—the OpenAI plugins, Google Gemini skills, and that skills repository are all signaling the same shift: developers are moving away from prompt engineering toward reusable, composable capabilities. And the agent harness project with 324k stars is a major indicator that the community is betting big on structured agent development. I'm also noticing the vector database category is attracting serious attention, with projects like Qdrant, Milvus, and Meilisearch climbing the rankings. Now I'm pulling together the full report with all the data points I've analyzed.
</think>


## AI Open Source Trends Report — 2026-12-19

---

### 1. Today's Highlights

The AI open-source ecosystem is undergoing a decisive shift from **prompt engineering** toward **agentic engineering**. Three skills-directory projects (mattpocock/skills, google-gemini/gemini-skills, obra/superpowers) collectively earned ~2,700 stars in a single day, signaling that developers are rapidly standardizing reusable, composable skill packs as the primary unit of AI extensibility. The agent harness ecosystem is also accelerating: affaan-m/ECC (324k ★) now serves as the de facto scaffold for optimizing Claude Code and Codex, while open-source agent frameworks (langchain-ai/langchain, langgenius/dify) continue to dominate RAG/agent workflow infrastructure. Separately, NVIDIA's PhysicsNeMo and the Huawei Ascend port of vLLM (vllm-project/vllm-ascend) illustrate that hardware-specific inference optimization is becoming a critical differentiator as deployment scales.

---

### 2. Top Projects by Category

#### 🔧 AI Infrastructure

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [ollama/ollama](https://github.com/ollama/ollama) | Go | 190,656 | Local LLM inference engine that has become the standard for self-hosting open models (Llama, Qwen, DeepSeek, etc.) with a single-command setup. Its cross-model flexibility makes it the backbone of most local AI stacks. |
| [openai/plugins](https://github.com/openai/plugins) | JavaScript | 0 (+1,136) | Official OpenAI plugin system defining how language models interact with external tools and APIs. Remains the reference implementation for tool-calling conventions adopted across the industry. |
| [vllm-project/vllm-ascend](https://github.com/vllm-project/vllm-ascend) | Python | 0 (+22) | Community-maintained hardware plugin enabling vLLM inference on Huawei Ascend NPUs. Signals growing hardware fragmentation in AI deployment beyond NVIDIA CUDA. |
| [NVIDIA/physicsnemo](https://github.com/NVIDIA/physicsnemo) | Python | 0 (+38) | NVIDIA's open framework for Physics-AI research, covering simulation, training, and deployment of physics-informed neural models. Targets scientific computing and digital twin use cases. |

#### 🤖 AI Agents / Workflows

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | JavaScript | 324,728 | Agent harness performance optimization system adding skills, instincts, memory, and security layers to Claude Code, Codex, Cursor, and beyond. The largest single AI-agent project by star count. |
| [ NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | Python | 274,283 | An adaptive agent framework designed to grow its capabilities over time through self-improvement loops. Represents the "agent that learns" direction gaining momentum. |
| [obra/superpowers](https://github.com/obra/superpowers) | Shell | 0 (+712) | An agentic skills framework and software development methodology. Its methodology-first approach distinguishes it from pure code-frameworks and speaks to senior developer adoption. |
| [langgenius/dify](https://github.com/langgenius/dify) | Python | 163,303 | Low-code platform for building RAG pipelines and agentic workflows, supporting cloud and self-hosted deployment. Bridges the gap between prototyping and production for teams. |
| [Significant-Gravitas/AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) | Python | 188,611 | Pioneer autonomous agent framework providing AI expert teams for research, content, and operations. Still the most recognized name in the space despite newer entrants. |
| [CopilotKit/CopilotKit](https://github.com/CopilotKit/CopilotKit) | TypeScript | 39,331 | The frontend stack for agents and generative UI, including the AG-UI protocol. Uniquely addresses the UI layer of agent interactions, a frequently underserved area. |

#### 📦 AI Applications

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [commaai/openpilot](https://github.com/commaai/openpilot) | Python | 0 (+719) | Operating system for autonomous driving that upgrades driver-assist systems across 300+ vehicle models. One of the most deployed real-world AI robotics systems in open source. |
| [fastrepl/anarlog](https://github.com/fastrepl/anarlog) | Rust | 0 (+24) | Local-first, bot-free AI notepad for private meetings using SQLite and GPU-accelerated inference. Targets the privacy-conscious enterprise segment with a lightweight Rust/GPUI stack. |
| [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) | Python | 149,709 | Automated HD short-video generation from topics using LLM-driven workflows. Demonstrates the practical convergence of LLMs with creative media automation. |
| [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | Python | 77,558 | Multi-market stock analysis system using LLMs for sentiment, market data synthesis, and automated notifications. A production-grade example of domain-specific LLM applications. |
| [paperless-ngx/paperless-ngx](https://github.com/paperless-ngx/paperless-ngx) | Python | 49,447 | Community-supported document management system with OCR (Tesseract) and AI-powered indexing. The longest-running AI-adjacent consumer application in the ecosystem. |

#### 🧠 LLMs / Training

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch) | Jupyter Notebook | 110,179 | Landmark educational resource building a ChatGPT-like LLM from scratch in PyTorch. The definitive learning path for ML engineers entering the LLM space. |
| [jingyaogong/minimind](https://github.com/jingyaogong/minimind) | Python | 77,437 | Train a 64M parameter LLM from scratch in 2 hours — the fastest entry point for understanding full training pipelines. |
| [open-compass/opencompass](https://github.com/open-compass/opencompass) | Python | 7,704 | Comprehensive LLM evaluation platform covering 100+ datasets and models (OpenAI, Anthropic, Gemini, Qwen, DeepSeek, etc.). Critical for benchmarking as model proliferation accelerates. |
| [Shubhamsaboo/awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps) | Python | 148,511 | Curated collection of 100+ AI agent and RAG applications with full source code. Serves as the primary discovery hub for LLM application patterns. |

#### 🔍 RAG / Knowledge

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | Python | 162,481 | Transforms codebases, docs, SQL schemas, and PDFs into queryable knowledge graphs with deterministic AST parsing — no vector store required. |
| [open-webui/open-webui](https://github.com/open-webui/open-webui) | Svelte | 161,457 | User-friendly AI interface supporting Ollama and OpenAI APIs. The most popular self-hosted WebUI for local model access. |
| [langchain-ai/langchain](https://github.com/langchain-ai/langchain) | Python | 150,946 | The dominant agent engineering platform, providing abstractions for chains, tools, memory, and RAG across virtually all major LLM providers. |
| [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | Go | 95,679 | Agent-native RAG engine that has expanded into general context infrastructure. Known for deep document understanding and hybrid retrieval strategies. |
| [meilisearch/meilisearch](https://github.com/meilisearch/meilisearch) | Rust | 60,253 | Lightning-fast search engine with AI-powered hybrid (keyword + semantic) search. Frequently used as the retrieval layer in RAG pipelines. |
| [milvus-io/milvus](https://github.com/milvus-io/milvus) | Go | 46,909 | Cloud-native vector database designed for high-performance ANN search at scale. A production standard for large-scale embedding storage and retrieval. |
| [unclecode/crawl4ai](https://github.com/unclecode/crawl4ai) | Python | 89,158 | Open-source AI-native web crawler for extracting structured data into LLM-consumable formats. Bridges the gap between web data and RAG pipelines. |
| [mem0ai/mem0](https://github.com/mem0ai/mem0) | Python | 70,691 | Memory infrastructure layer for AI agents providing persistent, cross-session context. One of the most demanded primitives as autonomous agents proliferate. |
| [VectifyAI/PageIndex](https://github.com/VectifyAI/PageIndex) | Python | 41,391 | Vectorless, reasoning-based document indexing for RAG — challenges the assumption that embedding + similarity search is always the right approach. |

---

### 3. Trend Signal Analysis

The dominant signal from today's data is the **explosive growth of the agentic skills ecosystem**. Three independent skills-directory repositories (mattpocock/skills, google-gemini/gemini-skills, obra/superpowers) collectively earned over 2,700 stars in 24 hours — a velocity rarely seen outside of major framework releases. This suggests the community has reached consensus that **skills are the new plugin model**: composable, reusable capability packs that extend agents without modifying core logic. This aligns with the "vibe coding to agentic engineering" movement captured in shanraisshan/claude-code-best-practice (+1,184 stars), which frames skills as the disciplined successor to ad-hoc prompting.

The **agent harness pattern** is another first-time signal of maturity. Projects like affaan-m/ECC (324k ★) and obra/superpowers formalize the discipline of building agents with explicit skill registries, memory layers, security boundaries, and self-evolution — moving beyond the "one-shot prompt" paradigm. This is structurally analogous to how DevOps matured from ad-hoc scripts into structured CI/CD frameworks.

On the infrastructure side, **hardware diversity** is no longer theoretical: vllm-project/vllm-ascend and NVIDIA/physicsnemo both point to inference optimization pipelines being adapted for non-NVIDIA hardware (Huawei Ascend) and specialized domains (physics simulation). As LLMs deploy into edge, robotics, and enterprise environments, this trend will accelerate.

---

### 4. Community Hot Spots

- **[affaan-m/ECC](https://github.com/affaan-m/ECC)** — At 324k stars and growing, this agent harness is becoming the standard scaffold for Claude Code and Codex optimization. Developers building professional AI coding tools should align with its skill/memory/security model.

- **[mattpocock/skills](https://github.com/mattpocock/skills) / [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills)** — The skills-as-code pattern is the fastest-growing sub-sector today. Building or adopting a skills framework now positions teams for the next wave of agent interoperability standards.

- **[Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify)** — Knowledge graph-based RAG (162k ★) with deterministic AST parsing and no vector store dependency challenges the embedding-dominant RAG paradigm. Its trajectory suggests graph-native retrieval is reaching mainstream viability.

- **[mem0ai/mem0](https://github.com/mem0ai/mem0) + [unclecode/crawl4ai](https://github.com/unclecode/crawl4ai)** — The combination of persistent agent memory (mem0) and AI-native web crawling (crawl4ai) addresses two of the most critical gaps in autonomous agent reliability: context continuity and real-time knowledge access.

- **[open-compass/opencompass](https://github.com/open-compass/opencompass)** — With 100+ benchmark datasets covering reasoning, long-context, safety, and multilingual capabilities, it is the essential tool as developers evaluate the rapidly expanding zoo of open-weight models (Qwen, DeepSeek, GLM, etc.) against proprietary ones.

---
*This digest is auto-generated by [agents-radar](https://github.com/kouweizhu/agents-radar).*
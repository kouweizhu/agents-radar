# AI Open Source Trends 2026-12-23

> Sources: GitHub Trending + GitHub Search API | Generated: 2026-12-23 02:50 UTC

---

<think>Let me analyze the data and create a structured AI Open Source Trends Report.

First, let me filter the AI-related projects from the trending list:

From the trending list (21 repos), let me identify AI-related projects:

1. NVIDIA/NOCA - AI agent for computer use ✅
2. google/GNM - parametric human models ✅
3. deepseek-ai/3FS - distributed file system for AI training ✅
4. kalil0321/reverse-api-engineer - AI tool for reverse engineering APIs ✅
5. google/skills - Agent skills for Google products ✅
6. sickn33/agentic-awesome-skills - 3913+ AI agent skills ✅
7. HKUDS/Vibe-Trading - Trading agent ✅
8. NVIDIA/garak - LLM vulnerability scanner ✅
9. google-research/harness2 - (unclear, needs checking)
10. alibaba/open-code-review - AI code review ✅
11. openhackai/OpenHack - Pentest harness (likely AI-related) ✅
12. MengTo/Skills - Agent skills for designers ✅
13. 1jehuang/jcode - Rust coding agent ✅
14. twbs/bootstrap - NOT AI ❌
15. nextlevelbuilder/ui-ux-pro-max-skill - AI design skill ✅
16. fastrepl/anarlog - Local AI notepad ✅
17. earendil-works/pi - AI agent toolkit ✅
18. Jakubantalik/transitions.dev - UI motion agent ✅
19. vitejs/vite - NOT AI ❌


20. Leonxlnx/cinetic - Motion design from code ✅
21. hacksider/Deep-Live-Cam - Face swap/deepfake ✅

For the AI topic search, I have a comprehensive list covering multiple categories: RAG systems like Graphify-Labs/graphify and open-webui/open-webui, agent frameworks including NousResearch/hermes-agent, model training tools like jingyaogong/minimind, and vector databases such as milvus-io/milvus. The collection spans infrastructure, agent development, and specialized AI applications across different domains.

Additional notable projects include langchain-ai/langchain as an agent engineering platform, firecrawl/firecrawl for knowledge retrieval, ollama/ollama for model inference, browser-use/browser-use for web automation, and tensorflow/tensorflow as a foundational ML framework. The categorization maps these into five primary areas: AI infrastructure (NOCA, 3FS, garak, open-code-review, skills collections, jcode, pi), AI agents and workflows (Vibe-Trading, agentic-awesome-skills, reverse-api-engineer, OpenHack, cinetic), and continuing into application-specific and model-focused categories.

The most significant developments today center on NVIDIA's NOCA platform with 2,518 stars, Google's parametric human models (GNM) gaining 2,312 stars, and DeepSeek's 3FS distributed file system with 568 stars—all representing substantial community adoption within a single day.
</think>


# AI Open Source Trends Report

**Date:** 2025-12-23 | **Data Sources:** GitHub Trending + AI Topic Search

---

## 1. Today's Highlights

The open-source AI ecosystem is experiencing a notable surge in **computer-use agents and agent skill marketplaces**. NVIDIA's NOCA (2,518★ today) signals major enterprise investment in desktop automation agents, while the proliferation of agent skill collections—sickn33/agentic-awesome-skills (828★), google/skills (117★), MengTo/Skills (920★)—indicates a shift toward skill composability as a first-class pattern. Google Research's GNM (2,312★ today) introduces parametric human models for perception stacks, an emerging frontier beyond text-based AI. The continued strong performance of DeepSeek's 3FS (568★ today) highlights infrastructure for AI-native storage as a growing priority, while Deep-Live-Cam (417★ today) shows real-time video manipulation tools remain highly compelling to developers despite ethical concerns.

---

## 2. Top Projects by Category

### 🔧 AI Infrastructure

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [ollama/ollama](https://github.com/ollama/ollama) | Go | 191,099 | Self-hosted LLM inference engine supporting 100+ models including DeepSeek, Qwen, Gemma. The de facto standard for local model deployment with simple CLI. |
| [huggingface/transformers](https://github.com/huggingface/transformers) | Python | 170,172 | Definitive model hub for text, vision, audio, and multimodal ML. Enables state-of-the-art inference and training across thousands of pretrained checkpoints. |
| [deepseek-ai/3FS](https://github.com/deepseek-ai/3FS) | C++ | 0 (+568 today) | High-performance distributed file system purpose-built for AI training and inference workloads, addressing storage bottlenecks at scale. |
| [earendil-works/pi](https://github.com/earendil-works/pi) | TypeScript | 0 (+321 today) | Unified LLM API wrapper with agent loop, TUI, and coding agent CLI—a lightweight Rust/TypeScript alternative to heavier agent harnesses. |
| [1jehuang/jcode](https://github.com/1jehuang/jcode) | Rust | 0 (+338 today) | High-performance coding agent harness written in Rust, optimized for heavy multi-agent development workflows with memory and security primitives. |

### 🤖 AI Agents / Workflows

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | Python | 275,528 | Growing agentic system with skill extensibility, memory, and security. Popular for its "agent that grows with you" philosophy and production readiness. |
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | Python | 123,011 | Web-aware agent giving AI agents "eyes" to browse Twitter, Reddit, YouTube, GitHub, Bilibili, XiaoHongShu—zero API fees required. |
| [langgenius/dify](https://github.com/langgenius/dify) | Python | 163,560 | Visual workflow builder for agentic RAG pipelines and AI applications; supports cloud, VPC, or self-hosted deployment for teams shipping to production. |
| [CopilotKit/CopilotKit](https://github.com/CopilotKit/CopilotKit) | TypeScript | 39,383 | Frontend stack for agents and generative UI with AG-UI protocol—enables React, Angular, and mobile integration for embedding AI in apps. |
| [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | Python | 42,491 (+838 today) | Personal trading agent combining multi-source market data, real-time news, decision dashboards, and automated notifications at zero cost. |
| [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) | Python | 0 (+828 today) | 3,913+ reusable AI agent skills for Claude Code, Codex, Cursor, and Gemini CLI with local catalog discovery and agent-owned selection. |
| [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | Go | 63 | Hybrid deterministic + LLM agent code review tool battle-tested at Alibaba scale—precise line-level comments with built-in security rulesets (NPE, XSS, SQL injection). |

### 📦 AI Applications

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [NVIDIA/NOCA](https://github.com/NVIDIA/NOCA) | Python | 0 (+2,518 today) | NVIDIA's open computer-use agent for desktop, browser, and terminal workflows on isolated target machines—strong signal of enterprise agent ambitions. |
| [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) | Python | 150,370 | Automated HD short video generation from topics/keywords using AI workflows—bridges content creation and LLM automation. |
| [hacksider/Deep-Live-Cam](https://github.com/hacksider/Deep-Live-Cam) | Python | 0 (+417 today) | Real-time face swap and one-click video deepfake from a single image—demonstrates accessible real-time video manipulation for developers. |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | JavaScript | 90,122 | Open-source AI job search agent scoring roles against CVs, generating ATS-friendly resumes, and tracking applications within Claude Code. |
| [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | TypeScript | 223,157 | AI-native web scraping and knowledge extraction infrastructure—connects agents to the live web and structured knowledge bases. |

### 🧠 LLMs / Training

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [jingyaogong/minimind](https://github.com/jingyaogong/minimind) | Python | 77,718 | Train your own 64M LLM from scratch in 2 hours—the fastest path to understanding LLM architecture and training pipelines. |
| [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch) | Jupyter Notebook | 110,398 | Step-by-step PyTorch implementation of a ChatGPT-like LLM—definitive educational resource for understanding transformer-based language models. |
| [galilai-group/stable-pretraining](https://github.com/galilai-group/stable-pretraining) | Python | 413 | Minimal, scalable library for pretraining foundation and world models—addresses reproducibility challenges in large-scale training. |
| [open-compass/opencompass](https://github.com/open-compass/opencompass) | Python | 7,712 | Comprehensive LLM evaluation platform supporting 100+ datasets and models from OpenAI, Anthropic, DeepSeek, Qwen, and more. |

### 🔍 RAG / Knowledge

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | Python | 164,052 | Turn codebases, docs, SQL schemas, and PDFs into queryable knowledge graphs via deterministic AST parsing—no vector store required. |
| [open-webui/open-webui](https://github.com/open-webui/open-webui) | Svelte | 161,777 | User-friendly AI interface with Ollama and OpenAI API support—popular for self-hosted local AI deployment. |
| [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | Go | 95,806 | Agent-native RAG engine that evolved into context infrastructure—supports complex document understanding and multi-hop reasoning. |
| [milvus-io/milvus](https://github.com/milvus-io/milvus) | Go | 46,934 | Cloud-native vector database for scalable ANN search at production scale—foundational infrastructure for RAG systems. |
| [meilisearch/meilisearch](https://github.com/meilisearch/meilisearch) | Rust | 60,292 | Lightning-fast search engine with AI-powered hybrid search—bridges traditional full-text and vector retrieval for developer-friendly deployment. |
| [StarTrail-org/LEANN](https://github.com/StarTrail-org/LEANN) | Python | 13,878 | [MLsys2026 Best Paper] RAG on Everything with 97% storage savings while maintaining fast, accurate, 100% private local execution. |

---

## 3. Trend Signal Analysis

**Computer-use agents are breaking out as the dominant theme.** NVIDIA NOCA's explosive 2,518★ debut is the strongest single-day signal on today's list, indicating the industry is moving beyond chat interfaces toward full desktop automation. This aligns with OpenAI's Computer Use API and Anthropic's Claude agent capabilities—open-source is racing to democratize these capabilities.

**The "skill marketplace" pattern is crystallizing.** Collections like sickn33/agentic-awesome-skills (3,913+ skills), google/skills, and MengTo/Skills suggest a shift from monolithic agents to composable skill systems. Developers are building reusable, discoverable skill libraries that agents can select and chain—similar to how npm revolutionized JavaScript development.

**Rust-based agent tooling is gaining serious momentum.** Projects like 1jehuang/jcode, meilisearch, and lancedb show Rust being adopted for performance-critical AI infrastructure (harnesses, vector DBs, search). This reflects a maturation beyond Python-dominated prototyping toward production-grade tooling.

**Infrastructure for AI-native workloads is emerging.** DeepSeek's 3FS distributed file system addresses a real bottleneck: traditional storage wasn't designed for AI's sequential-read, checkpoint-heavy workloads. Expect more specialized AI infrastructure (compilers, networking, storage) to emerge as models scale.

---

## 4. Community Hot Spots

- **[NVIDIA/NOCA](https://github.com/NVIDIA/NOCA)** — First major enterprise-grade open-source computer-use agent; monitor for ecosystem extensions and enterprise adoption patterns.
- **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** — Skill composability is becoming the dominant agent architecture; contributing skills here reaches thousands of agent users immediately.
- **[StarTrail-org/LEANN](https://github.com/StarTrail-org/LEANN)** — 97% storage savings for RAG is a breakthrough metric; if the paper (MLsys2026 Best Paper) holds up, expect rapid integration into production pipelines.
- **[earendil-works/pi](https://github.com/earendil-works/pi) + [1jehuang/jcode](https://github.com/1jehuang/jcode)** — Rust-based agent tooling signals a shift toward production-grade, memory-safe harnesses; early movers in this stack will shape emerging standards.
- **[Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify)** — Knowledge graphs over vector stores is a compelling RAG alternative; deterministic AST parsing eliminates embedding model dependency and hallucination risk.

---
*This digest is auto-generated by [agents-radar](https://github.com/kouweizhu/agents-radar).*
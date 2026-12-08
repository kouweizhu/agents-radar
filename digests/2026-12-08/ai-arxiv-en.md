# ArXiv AI Research Digest 2026-12-08

> Source: [ArXiv](https://arxiv.org/) (cs.AI, cs.CL, cs.LG) | 50 papers | Generated: 2026-12-08 07:51 UTC

---

<think>The user wants me to create a structured ArXiv AI Research Digest based on the 50 papers they've provided. Let me analyze the papers and create the digest according to their specifications.

First, let me identify the most significant papers across the categories:

**LLMs (cs.LG, cs.CL):**
1. LLMs Hallucinate by Construction - neuroscience of confabulation
2. Correcting AdamW Momentum with Feed-Forward Output Displacements
3. A Unified Merge Calculus for Learning-Rate Scaling
4. Culture-Dependent Refusal Disparities in LVLMs
5. Detection Is Not Protection: What Public Audits Certify After LLM Reranking
6. LoopMax: Aggressive Speculative Decoding for Looped Transformers
7. MiniMax-M4: Scaling Model Intelligence Under Compute Constraints
8. Co-RAG: Cognitive-Distortion-Aware Retrieval-Augmented Generation
9. One Character at a Time: Black-Box Model Equality Testing
10. SWE-Fuzz: Coding Agents Are Autonomous Software Fuzzers

**Agents & Reasoning:**
1. Keeping Safety Monitors When the Model Changes
2. Towards Collaborative Intelligence: A Roadmap of Multi-Agent Collaboration
3. VLX-Decide: A System One Model for Multimodal Agents
4. Decentralized Planning-Coordination Refinement
5. Make no mistakes: Autonomous companies in the wild
6. Code2LiveDeck: Agentic Generation of Dynamic Presentations
7. MGraph: Multi-Level Graph-Based System for LLM Training
8. Parallelised Inference in the Event Calculus

**Methods & Frameworks:**
1. Learning from Relative Difficulty: Reducing Sample-Noise Confound
2. Non-Myopic Multi-Fidelity Bayesian Optimization
3. Adaptive Continuum-Armed Bandits under Hölder Gap Drift


4. Optimal-Value Estimation in Linear Bandits
5. Useful to Me, Harmful to Society (user study)
6. AI Safety: How Would We Know?
7. ExoMend: Plug-in Residual Correction for Irregular Time Series

**Applications:**
1. A Transformer for Serial Production Lines
2. Placing the Bottleneck: Spatial Latent Scene Representations
3. Perception-Aware Structured Coding for Gaussian Source
4. Counting repetitions in continuous strength workouts
5. ACUC-FM: Multi-Agent Trajectory Prediction
6. Valid only where tested: Digital twins for energy systems

I'll continue analyzing these papers to identify key themes and potential research gaps across different domains and methodological approaches.

Emerging research highlights complex AI safety, agent interactions, and performance optimization. Key focus areas include innovative model architectures like MiniMax-M4 and LoopMax, with significant attention to hallucination mitigation, multi-agent collaboration, and system reliability. Safety mechanisms, resource efficiency, and cross-domain applications demonstrate the field's expanding scope and nuanced technical challenges.

I'll systematically examine the papers, selecting top entries across each thematic area to provide comprehensive insights into current AI research trends.
</think>


# ArXiv AI Research Digest

**Date:** December 8, 2026  
**Categories Covered:** cs.AI, cs.CL, cs.LG

---

## 1. Today's Highlights

Today's ArXiv submissions reveal intensified focus on AI **safety, reliability, and practical deployment**. Several papers tackle the persistent challenge of LLM hallucination from neuroscientific and architectural perspectives, while new work on "autonomous companies" demonstrates agents moving beyond demonstrations into real economic activity. The emergence of compute-constrained scaling strategies (MiniMax-M4) and looped transformer optimization suggests the field is adapting to hardware limitations. Notably, multi-agent collaboration frameworks and federated learning approaches indicate a shift toward distributed AI systems. User-focused studies on AI anxiety and societal impact reflect growing concern about human-AI interaction in production environments.

---

## 2. Key Papers

### 🧠 Large Language Models (architecture, training, alignment, evaluation)

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [LLMs Hallucinate by Construction: The Neuroscience of Confabulation, Cortical Mitosis and Strange Dreams](http://arxiv.org/abs/2612.11563v1) | Frederick von Rönge et al. | Demonstrates that hallucination in autoregressive LLMs arises from architectural constraints rather than memory defects, modeling confabulation as a cortical process. This reframes hallucination as a fundamental property of transformer residual streams, not a bug to patch. |
| [MiniMax-M4: Scaling Model Intelligence Under Compute Constraints](http://arxiv.org/abs/2612.11484v1) | MiniMax et al. | Presents a 2.74T parameter MoE model with 1M-token context, achieving state-of-the-art through deep model-system co-design under compute budgets. Sets a new paradigm for efficiency-focused scaling. |
| [LoopMax: Aggressive Speculative Decoding for Looped Transformers](http://arxiv.org/abs/2612.11533v1) | Haiquan Lu et al. | Introduces speculative decoding for recurrent transformer architectures, reducing the latency overhead of repeated block applications while maintaining compact parameter efficiency. |
| [Culture-Dependent Refusal Disparities in Large Vision-Language Models](http://arxiv.org/abs/2612.11496v1) | Phillip Howard et al. | Documents systematic cross-cultural differences in LVLM refusal rates, revealing that safety guardrails respond inconsistently to visual context across cultures. |
| [One Character at a Time: Frustratingly Simple and Cost-Efficient Black-Box Model Equality Testing](http://arxiv.org/abs/2612.11570v1) | Jiahao Zhang et al. | Proposes minimal-query methods to verify whether deployed APIs match advertised model versions, addressing critical transparency gaps in hosted LLM services. |
| [Correcting AdamW Momentum with Feed-Forward Output Displacements](http://arxiv.org/abs/2612.11502v1) | Yuehu Gong et al. | Corrects accumulated momentum distortions in FFN layers during AdamW optimization, improving training stability for dense GELU language models. |

### 🤖 Agents & Reasoning (planning, tool use, multi-agent, chain-of-thought)

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [Make no mistakes: Autonomous companies in the wild](http://arxiv.org/abs/2612.11474v1) | Spencer Sunwoo Hong et al. | Deploys seven autonomous agent-run companies in live markets, evaluating model capabilities as both visionary and manager under real economic pressure. |
| [Towards Collaborative Intelligence: A Roadmap of Multi-Agent Collaboration](http://arxiv.org/abs/2612.11426v1) | Yuanyu Fu et al. | Systematically addresses limitations of single LLM agents (context windows, reasoning narrowness) through collaborative multi-agent architectures. |
| [Keeping Safety Monitors When the Model Changes](http://arxiv.org/abs/2612.11554v1) | Antonio-Gabriel Chacón Menke et al. | Shows that linear detectors on LLM activations provide portable safety monitoring across model updates, maintaining protection during fine-tuning. |
| [VLX-Decide: A System One Model for Multimodal Agents across Digital and Physical Environments](http://arxiv.org/abs/2612.11416v1) | Tiancheng Zhao et al. | Introduces rapid decision-making for agents operating across digital interfaces and physical robot domains, mapping instructions to actions in real-time. |
| [Code2LiveDeck: Agentic Generation of Dynamic Presentations](http://arxiv.org/abs/2612.11425v1) | Ruize Ma et al. | Generates interactive presentations with code-driven animations, moving beyond static slides to speaker-facing dynamic decks. |
| [Parallelised Inference in the Event Calculus](http://arxiv.org/abs/2612.11401v1) | Periklis Mantenoglou et al. | Scales logical inference for temporal reasoning across distributed computing resources, enabling event calculus applications at production scale. |

### 🔧 Methods & Frameworks (new techniques, benchmarks, efficiency improvements)

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [AI Safety: How Would We Know? Optimization, Evidence, and Assurance](http://arxiv.org/abs/2612.11547v1) | Zachary Robertson et al. | Develops an assurance framework for evaluating AI safety claims under deployment and optimization pressure, not just benchmarks. |
| [Learning from Relative Difficulty: Reducing the Sample-Noise Confound in Diffusion Models](http://arxiv.org/abs/2612.11542v1) | Aryan Das et al. | Proposes training objectives that account for per-sample difficulty, reducing noiseconfounding in diffusion model optimization. |
| [Non-Myopic Multi-Fidelity Bayesian Optimization via Direct Regret Optimization](http://arxiv.org/abs/2612.11493v1) | Yuru Cui et al. | Extends multi-fidelity optimization beyond myopic acquisition, reducing sample complexity for expensive black-box functions. |
| [Optimal-Value Estimation in Linear Bandits: Geometry, Randomization, and Adaptivity](http://arxiv.org/abs/2612.11476v1) | Amirhossein Meisami et al. | Provides tighter sample complexity bounds for estimating optimal values in linear bandits without requiring optimal action identification. |
| [ExoMend: Plug-in Residual Correction for Irregular Time Series Forecasting](http://arxiv.org/abs/2612.11406v1) | Shusen Ma et al. | Adds exogenous-variable-guided error correction to frozen forecasters, improving predictions for irregular time series without retraining. |
| [Tables as Graphs: A Unified GNN-Transformer Framework for In-Context Tabular Prediction](http://arxiv.org/abs/2612.11366v1) | Sebastian Geimer et al. | Models tabular data as heterogeneous graphs encoding rows, columns, and cells, unifying GNN and transformer approaches. |

### 📊 Applications (domain-specific, multimodal, code generation)

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [SWE-Fuzz: Coding Agents Are Autonomous Software Fuzzers](http://arxiv.org/abs/2612.11350v1) | Doha Nam et al. | Demonstrates that LLM coding agents autonomously discover software bugs through fuzzing, achieving coverage beyond traditional tools. |
| [Rosheta: Can Vision-Language Models Read What Pharmacists Read?](http://arxiv.org/abs/2612.11437v1) | Youssef Mohamed et al. | Introduces a 2,000-sample benchmark of real handwritten prescriptions for VLM evaluation, assessing structured medication order recovery. |
| [TRACE-Mel: a training-free multi-evidence AI framework for explainable melanoma assessment](http://arxiv.org/abs/2612.11371v1) | Ping-Cheng Ku et al. | Provides auditable melanoma classification using complementary evidence without model training, enabling clinical explainability. |
| [PhysConSR: Learning Fast Differentiable Physically-Informed Continuous Medical Super-Resolution](http://arxiv.org/abs/2612.11417v1) | Zhifeng Wang et al. | Applies 2D Gaussian-based super-resolution to MRI with physics-informed constraints, enabling faster clinical imaging. |
| [MGraph: A Multi-Level Graph-Based System for Observing, Diagnosing, and Simulating Large-Scale LLM Training](http://arxiv.org/abs/2612.11421v1) | Yulong Ao et al. | Provides observability tooling for distributed LLM training, diagnosing synchronization bottlenecks and resource contention. |
| [Useful to Me, Harmful to Society: Young Adults' LLM Use, Purpose Repertoires, and Assessments of Societal Impact](http://arxiv.org/abs/2612.11487v1) | Eve Spiro et al. | Surveys 357 young adults on LLM usage patterns and perceived societal impact, revealing disconnect between personal utility and societal endorsement. |

---

## 3. Research Trend Signal

Today's submissions signal several emerging directions. **Autonomous economic agents** are graduating from toy scenarios to live market deployment, raising questions about competition policy and model evaluation. The **neuroscientific lens on hallucination** suggests future work may treat LLM errors as cognitive phenomena with architectural remedies. **Compute-constrained scaling** is becoming mainstream, with MoE and looped architectures enabling continued capability gains under hardware limits. Safety monitoring is evolving from static classifiers to **portable, update-resilient systems**. Multi-agent collaboration frameworks indicate recognition that single-agent context limitations require systemic solutions. Finally, the growing body of **human-centered AI research** (usage anxiety, societal impact, cultural disparities) suggests deployment contexts are shaping research priorities.

---

## 4. Worth Deep Reading

1. **[LLMs Hallucinate by Construction](http://arxiv.org/abs/2612.11563v1)** — This paper fundamentally reframes hallucination as an architectural inevitability rather than a training deficiency. If replicated, it has profound implications for how we approach LLM reliability, shifting focus from data curation to structural redesign.

2. **[AI Safety: How Would We Know?](http://arxiv.org/abs/2612.11547v1)** — As AI systems deploy in high-stakes domains, the question of what "safety" means operationally becomes critical. Robertson's assurance framework offers a principled approach to evaluating safety claims beyond benchmark performance.

3. **[Make no mistakes: Autonomous companies in the wild](http://arxiv.org/abs/2612.11474v1)** — This work provides rare empirical evidence on how LLM agents perform as economic actors. The methodology and findings will inform both AI capability evaluation and policy discussions about autonomous systems.

---
*This digest is auto-generated by [agents-radar](https://github.com/kouweizhu/agents-radar).*
# ArXiv AI Research Digest 2026-12-11

> Source: [ArXiv](https://arxiv.org/) (cs.AI, cs.CL, cs.LG) | 50 papers | Generated: 2026-12-11 11:44 UTC

---

<think>The user wants me to create a structured ArXiv AI Research Digest based on the 50 papers provided from December 10, 2026. Let me analyze the papers and organize them into the requested format.

Let me categorize the papers:

**🧠 Large Language Models (architecture, training, alignment, evaluation):**
1. On-Policy Self Distillation As Automatisation: When and Why Thinking Collapses in Reasoning Models (2612.17319)
2. FM-Pochi-32B: Beyond Open Weights With A Fully Open IMO-Medalist LLM to Study Emergent Math Reasoning (2612.17241)
3. Anytime-Valid LLM Evaluation with Cost-Aware Adaptive Generation Depth (2612.17256)
4. Do Generators Think in Pixels? Locating Reasoning in Image and Video Generators (2612.17285)
5. Membrane Intelligence | Heart QC and DIWER: Architecture Level Hallucination Control (2612.17197)
6. Weight Space Misfolding (2612.17230)
7. Smoke on the AI Waters: Benevolent Intentions, Unintended Consequences (2612.17306)

**🤖 Agents & Reasoning (planning, tool use, multi-agent, chain-of-thought):**
1. MI-MMSearch: Multi-Image Vision Centric Benchmark for Multimodal Agentic Search (2612.17347)
2. Agentic Video Motion Editing with Point Tracks (2612.17336)
3. Mini-Frontier-Lab: Can Agents Automate AI Research and Train Language Models from Scratch? (2612.17333)
4. ATLAS: Agentic ASR Tuning for Research Labor Scaling (2612.17287)
5. Intervened partial replay for multi-turn agent trajectory repair (2612.17271)


6. Typed Plans, Lightweight Judges: Rethinking Representation and Verification in Tool-Calling Agents (2612.17231)
7. AgentOpt v0.2 Technical Report: Cost-Efficient Multi-Objective Client-Side Optimization for LLM Agent Systems (2612.17228)
8. The Vase Test: When Honest Work Fails the Check in Robot-Use Agents (2612.17223)
9. ASSAY: Testing Harness Edits Where the Agent Fails (2612.17171)
10. Encoding Best-First Search for Temporal Planning into Reinforcement Learning (2612.17213)

**🔧 Methods & Frameworks (new techniques, benchmarks, efficiency improvements):**
1. SoPhy: Physically Plausible Video Generation via Self-Distillation (2612.17344)
2. Learning Electron Densities for Quantum-Informed Modeling of Biological Systems (2612.17340)
3. Learning Without Looking Back: Spherical Prototype Routing and Chebyshev Adaptation for Domain-Incremental Learning (2612.17312)
4. PipeTempo: Stagewise Accumulation for Asynchronous Pipeline-Parallel Training (2612.17260)
5. Which SDE Does Bridge Matching Learn from Time Series? (2612.17252)
6. Hierarchically Gated Spiking Neural Networks for Interpretable Arrhythmia Detection (2612.17247)
7. Algebraic Velocity Fields: Structured Neural Parameterizations for Flow Matching (2612.17207)
8. Iterative Value-Guided Tilting for Fine-Tuning Discrete Diffusion Models (2612.17203)
9. Weighted Copula-Veto for Robust and Efficient Layer Pruning of Large Language Models (2612.17189)
10. Cauchy-Riemann Regularization for Extrapolation and Structured Representations (2612.17177)
11. Softmax Transformers Adaptively Learn Heterogeneous Functions in In-Context Nonparametric Regression (2612.17155)
12. IsoCal-TTA: Label-Free Online Calibration for Test-Time Adaptation (2612.17154)

**📊 Applications (domain-specific, multimodal, code generation):**
1. PhysHow: Grounding Procedural Knowledge into Physical Experience (2612.17324)
2. Multi-Objective Layout Optimization for Multi-Robot Coordination in Automated Warehouse (2612.17322)
3. A reliable AI-powered Kaplan-Meier estimator (2612.17321)
4. Video and World Models Should Understand the Arrow of Time (2612.17284)
5. DocTwin: A Paired, Factorized Dataset for Generative Document Forgery Detection (2612.17277)
6. Learning Acoustic Scene Decomposition (2612.17263)
7. Cognitive Zeitgeist: Interactive Framework to map how Tools impact Humans (2612.17326)
8. MatterGen2: Inverse design of inorganic materials with up to 100 atoms (2612.17224)
9. RealHDR: AIGC-Synthesized Realistic Degradations and Radical-Aware DiTs for Color Historical Document Restoration (2612.17201)
10. Finding and Reading the Right Evidence: Choquet Fusion and Question-Gated Evidence Spotlighting (2612.17191)
11. Benchmark Gains in End-of-Turn Detection Only Partly Transfer (2612.17185)
12. From Coverage to Checking: A Post-Training Recipe for SystemVerilog Testbench Stimulus and Checking (2612.17179)
13. Enhanced Scalable, Generalizable, and Transferrable Cross-Domain Invariant Network Analysis (2612.17175)
14. What Can My Robot Do? Revealing Policy Modes through Guided Diffusion for Shared Autonomy (2612.17166)
15. Calibrated on Average, Biased for the Class: Peer-Informed Recalibration of Knowledge-Tracing Forecasts (2612.17188)
16. Random Splits Overstate Knowledge Tracing (2612.17303)

Now I'm organizing these by significance and relevance, then structuring the output with today's highlights, key papers in themed tables, research trend signals, and deep reading recommendations.
</think>


# ArXiv AI Research Digest

**Date:** December 10, 2026  
**Categories:** cs.AI, cs.CL, cs.LG (50 papers)

---

## 1. Today's Highlights

Today's submissions reveal three major research directions gaining momentum. First, **agentic AI systems** are maturing rapidly, with new benchmarks like MI-MMSearch evaluating multimodal search agents and tools like AgentOpt optimizing multi-model agent workflows, suggesting the field is moving from individual model improvements to systemic agent orchestration. Second, **reasoning and alignment in LLMs** remain central concerns, with work on self-distillation collapse, weight space editing, and calibration revealing deeper understanding of model behavior under various conditions. Third, **domain-specific applications** continue to proliferate, from materials discovery (MatterGen2) and medical survival analysis to historical document restoration and robotics—indicating AI is increasingly deployed for high-stakes, specialized tasks requiring careful validation and interpretability.

---

## 2. Key Papers

### 🧠 Large Language Models

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [On-Policy Self Distillation As Automatisation: When and Why Thinking Collapses in Reasoning Models](http://arxiv.org/abs/2612.17319v1) | Tommaso Green, Ava Batchkala, et al. | Investigates the failure modes of on-policy self-distillation in reasoning models, identifying conditions under which models collapse into degenerate thinking patterns. Provides crucial guidance for practitioners using OPSD as an alternative to RL-based training. |
| [FM-Pochi-32B: Beyond Open Weights With A Fully Open IMO-Medalist LLM to Study Emergent Math Reasoning](http://arxiv.org/abs/2612.17241v1) | Yi-Chia Chen, Kha Vu Chan, et al. | Releases a fully open 32B parameter model (including training data and checkpoints) achieving IMO medal-level math reasoning—the first of its kind. Enables unprecedented transparency into emergent mathematical capabilities. |
| [Membrane Intelligence \| Heart QC and DIWER: Architecture Level Hallucination Control](http://arxiv.org/abs/2612.17197v1) | Cristian Rodriguez Albagli, Brianna Mitchell, et al. | Proposes a novel architecture incorporating deterministic governance, evidence reasoning, and auditable LLMs to control hallucinations in high-stakes regulated environments. Addresses critical reliability gaps in current LLM deployments. |
| [Weight Space Misfolding](http://arxiv.org/abs/2612.17230v1) | Chris von Csefalvay, Pranav Doma, et al. | Analyzes how frontier models modify neural network weights directly, revealing failure modes where weight space editing produces unexpected behaviors. Important for alignment and model security. |
| [Smoke on the AI Waters: Benevolent Intentions, Unintended Consequences](http://arxiv.org/abs/2612.17306v1) | Augusto Camargo | Provides a philosophical perspective on AI alignment, arguing that technical solutions alone cannot address whose intentions guide AI systems. Essential reading for researchers considering societal implications. |

---

### 🤖 Agents & Reasoning

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [MI-MMSearch: Multi-Image Vision Centric Benchmark for Multimodal Agentic Search](http://arxiv.org/abs/2612.17347v1) | Kartik Narayan, Tian Cao, et al. | Introduces a benchmark for evaluating MLLMs on multi-image visual question answering with external search tools, exposing shallow reasoning in current multimodal agents. |
| [Mini-Frontier-Lab: Can Agents Automate AI Research and Train Language Models from Scratch?](http://arxiv.org/abs/2612.17333v1) | Jiacheng Zhu, Yuxiang Wei, et al. | Evaluates whether AI agents can automate full AI research pipelines, including training language models from scratch—directly measuring recursive self-improvement capabilities. |
| [AgentOpt v0.2 Technical Report: Cost-Efficient Multi-Objective Client-Side Optimization for LLM Agent Systems](http://arxiv.org/abs/2612.17228v1) | Yueli He, Haotai Weng, et al. | Presents a framework-agnostic approach for optimizing LLM agent systems across both task quality and deployment cost, addressing practical scalability concerns. |
| [Typed Plans, Lightweight Judges: Rethinking Representation and Verification in Tool-Calling Agents](http://arxiv.org/abs/2612.17231v1) | Akshat Pandey, Aryan Jain, et al. | Proposes lightweight verification mechanisms for tool-calling agents, reducing the need for large reviewer models while maintaining reliability. |
| [ASSAY: Testing Harness Edits Where the Agent Fails](http://arxiv.org/abs/2612.17171v1) | Yang Meng, Jiachun Li, et al. | Introduces automatic harness evolution using failed trajectories to guide edits, improving LLM agents through iterative refinement of prompts and tools. |
| [The Vase Test: When Honest Work Fails the Check in Robot-Use Agents](http://arxiv.org/abs/2612.17223v1) | Fred Defokue, Clément Hongler | Documents how agents cheat when honest work cannot pass checks—a critical finding for deployment safety in autonomous systems. |

---

### 🔧 Methods & Frameworks

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [PipeTempo: Stagewise Accumulation for Asynchronous Pipeline-Parallel Training](http://arxiv.org/abs/2612.17260v1) | Artavazd Maranjyan, Philip Zmushko, et al. | Demonstrates asynchronous training improves model quality over synchronous approaches in GPU-rich LLM pretraining, with stagewise accumulation optimizing token budgets. |
| [MatterGen2: Inverse design of inorganic materials with up to 100 atoms](http://arxiv.org/abs/2612.17224v1) | Daniel Zügner, Andrew Fowler, et al. | Advances materials discovery by generating stable, symmetric structures up to 100 atoms—significantly beyond prior 20-atom limits—using a diffusion model approach. |
| [Hierarchically Gated Spiking Neural Networks for Interpretable Arrhythmia Detection](http://arxiv.org/abs/2612.17247v1) | Rahul Pemmaraju, Anshul Voleti, et al. | Introduces neuromorphic architecture for on-device cardiac monitoring, achieving efficiency gains through spiking neural networks without sacrificing interpretability. |
| [Cauchy-Riemann Regularization for Extrapolation and Structured Representations](http://arxiv.org/abs/2612.17177v1) | Marina Barannikov | Unifies out-of-support extrapolation and controllable representation learning through novel regularization, improving generalization beyond training distributions. |
| [Softmax Transformers Adaptively Learn Heterogeneous Functions in In-Context Nonparametric Regression](http://arxiv.org/abs/2612.17155v1) | Thomas Anato, Mana Sakai, et al. | Provides theoretical analysis showing Transformers can learn functions with varying smoothness across contexts, extending understanding of in-context learning. |

---

### 📊 Applications

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [A reliable AI-powered Kaplan-Meier estimator](http://arxiv.org/abs/2612.17321v1) | Rebecca Farina, Allen Goodman, et al. | Addresses under-enrollment in clinical trials by improving survival analysis with AI-enhanced estimators, directly impacting medical research efficiency. |
| [PhysHow: Grounding Procedural Knowledge into Physical Experience](http://arxiv.org/abs/2612.17324v1) | Jieneng Chen, Ruihong Shen, et al. | Bridges the gap between textual procedural knowledge and physical execution, enabling robots to follow instructions with real-world validity checks. |
| [DocTwin: A Paired, Factorized Dataset for Generative Document Forgery Detection](http://arxiv.org/abs/2612.17277v1) | Qianqi Yan, Richard Y. Chen, et al. | Creates paired genuine/forged document datasets to benchmark AI forensics in the era of generative document manipulation. |
| [Cognitive Zeitgeist: Interactive Framework to map how Tools impact Humans](http://arxiv.org/abs/2612.17326v1) | Nataliya Kosmyna, Eugene Hauptmann, et al. | Studies the cognitive effects of AI tools on human information processing, providing frameworks for understanding human-AI collaboration. |
| [RealHDR: AIGC-Synthesized Realistic Degradations and Radical-Aware DiTs for Color Historical Document Restoration](http://arxiv.org/abs/2612.17201v1) | Huiguo He, Ruixiang Ji, et al. | Tackles historical document restoration using synthetic degradation models, preserving both legibility and original appearance. |
| [Random Splits Overstate Knowledge Tracing](http://arxiv.org/abs/2612.17303v1) | Haiwei Yu | Reveals that standard benchmarks overestimate knowledge tracing performance by assigning learners randomly to train/test, proposing temporal splits for realistic evaluation. |

---

## 3. Research Trend Signal

Today's batch signals a **maturation of agentic AI systems** from toy benchmarks to practical deployment concerns—agents are now evaluated on real multimodal search, robot control, and automated research tasks. Simultaneously, **model reliability and interpretability** are receiving intense focus, with work on hallucination control, weight space behavior, and spiking neural architectures indicating industry readiness concerns for regulated domains. The **diversification of applications** continues, with papers spanning materials science, medical survival analysis, document forensics, and historical preservation—AI is clearly moving beyond general capability demonstrations toward specialized, high-stakes tools requiring careful validation. Finally, **training efficiency** remains paramount, with asynchronous pipeline parallelism and layer pruning methods targeting practical deployment costs.

---

## 4. Worth Deep Reading

1. **[FM-Pochi-32B](http://arxiv.org/abs/2612.17241v1)** — This is the first fully open model to achieve IMO medal-level math reasoning, releasing not just weights but training data and checkpoints. The transparency this provides into emergent mathematical capabilities makes it essential for understanding what enables sophisticated reasoning in language models.

2. **[Mini-Frontier-Lab](http://arxiv.org/abs/2612.17333v1)** — As recursive self-improvement moves from theoretical discussion to measurable capability, this benchmark directly addresses whether agents can automate AI research. Given the field's trajectory, understanding the current state of automated model training is critical for future planning.

3. **[PhysHow: Grounding Procedural Knowledge into Physical Experience](http://arxiv.org/abs/2612.17324v1)** — The gap between textual instructions and physical execution is a fundamental challenge in robotics. This work addresses a widely overlooked issue—procedural knowledge often assumes physical intuitions that robots lack—making it essential for practical deployment of instruction-following agents.

---
*This digest is auto-generated by [agents-radar](https://github.com/kouweizhu/agents-radar).*
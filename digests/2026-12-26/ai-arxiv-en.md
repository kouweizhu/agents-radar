# ArXiv AI Research Digest 2026-12-26

> Source: [ArXiv](https://arxiv.org/) (cs.AI, cs.CL, cs.LG) | 50 papers | Generated: 2026-12-26 02:35 UTC

---

<think>The user wants me to create a structured ArXiv AI Research Digest based on the 50 papers listed. Let me analyze these papers and organize them according to the requested format.

Let me categorize the papers by theme:

**🧠 Large Language Models (architecture, training, alignment, evaluation):**
1. WorldShop - scene editing for world models
4. Strongly Language-Centric Causal World Models
8. Auditing LLM-as-a-Judge Biases
23. NumericBridge - numerical discrepancies
27. A Progressively Compensated Linear Indexer for Sparse Attention
35. Beyond target-score optimization - safety-gated recursive self-improvement
42. Beyond Full Rank: Jacobian Volume Inversion in Gaussianized JEPAs
47. DuetQ - Low-Bit Post-Training Quantization
48. Drift Is Easy, Parsing Is Hard - Code-Switching
49. Do LLM Reviewers Favor LLM-Rewritten Papers?

**🤖 Agents & Reasoning (planning, tool use, multi-agent, chain-of-thought):**
2. WAM Beats VLA on Most Tasks
3. RSIBench - AI agents improving harnesses
6. Ramulus - Multi-Agent System for Research
14. Memory in the Last Place - Coding Agents
17. Cross-Carrier Composition Attacks
20. RSI-Galaxy - Evolve and Internalize Harness
26. Patch-Conditioned Regression Recovery
28. Budgeted Policy Leases and Safe Abstention
33. Leveraging Generative Uncertainty Modeling for Distributionally Robust Offline RL
36. 3DGameAgentBench - Evaluating Coding Agents
40. Self-Evolving Agentic Verification of Driving VLAs

**🔧 Methods & Frameworks (new techniques, benchmarks, efficiency improvements):**
5. RUA-R1 - Scaling RL across heterogeneous simulators


7. Looped Weight-Space Programming
10. At the Edge of Medical Understanding - Benchmark
12. Optimal Last-Iterate Rates for SGD
13. Finite Groups Periodic Automorphism Towers (math but with cs.AI)
15. Distance based feature selection for miRNA
16. Improved Analysis of SVGD
18. Waterproof River - AI Tutor
19. CoreCalc - Core Sequent Calculus Tool
22. CDLM-Solver - Continuous Diffusion Language Models
24. CADFlow - Evaluating Multimodal Agents
30. cinnamon - Python Library for Configuration
31. Fisher-

Informed Neural Operators for PDE-Constrained Inversion
32. MurdokuBench - Interactive Multimodal Reasoning
34. A Polynomial-Time Proportional and Committee-Monotone Rule
37. HyLin - Hybrid Attention for Long-Context VLMs
41. Semantically-guided Dynamic Metric Learning
43. SocietyFold - Social World Model
44. Bandwidth Overshoot in Quantum Feature Maps
46. Reversing the Matthew Split in KV Retention
50. Parrot - Pareto-Guided Search for Compositional Perturbation Testing

**📊 Applications (domain-specific, multimodal, code generation):**
9. MO-GEPA - Reflective Text Evolution
11. Learning to Trade Efficiently with Financial World Models
21. DemenCare - Dementia Caregiver Support
25. eCREAM-medCorpus-v1.1 - Clinical notes dataset
29. Scalable Deterministic and Agentic Investigation of FAERS
38. RL4BEM - Building Energy Management
39. Audit Starvation - Budget-Constrained Oversight

I'm organizing these by relevance and impact, identifying the most significant contributions across theoretical advances, practical tools, and domain-specific applications. The list spans optimization theory, medical AI, finance, and multi-agent systems, with particular emphasis on robustness and efficiency improvements.
</think>


# ArXiv AI Research Digest

**Date:** December 26, 2026 | **Categories:** cs.AI, cs.CL, cs.LG

---

## 1. Today's Highlights

Today's submissions reveal a significant push toward **agentic AI systems with self-improvement capabilities**, with multiple papers addressing recursive self-improvement (RSI) harnesses and safety-gated evolution. The community is also tackling **long-context efficiency** through novel attention mechanisms and KV-cache management, responding to the growing deployment of vision-language models in professional workflows. Notably, there's increased focus on **evaluating AI in safety-critical domains**—clinical decision-making, pharmacovigilance, and driving—highlighting the transition from benchmark research to real-world validation frameworks. The emergence of **multi-agent research systems** suggests a shift toward collaborative AI that can sustain long-term investigation cycles.

---

## 2. Key Papers

### 🧠 Large Language Models

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [DuetQ: Jointly Optimizing Codebooks and Assignments for Low-Bit Post-Training Quantization](http://arxiv.org/abs/2612.41241v1) | Zhexuan Gu et al. | Proposes joint optimization of quantization codebooks and assignments to preserve LLM quality at extremely low bit widths, addressing the tradeoff between compression and model fidelity. This directly impacts deployment costs for resource-constrained environments. |
| [Reversing the Matthew Split in KV Retention](http://arxiv.org/abs/2612.41245v1) | GuoLi Wu, Zeyi Wen | Identifies a bipolar quality distribution in KV-cache eviction and proposes methods to balance retention across content, preventing degradation of some queries while over-serving others. Critical for long-context serving efficiency. |
| [Do LLM Reviewers Favor LLM-Rewritten Papers?](http://arxiv.org/abs/2612.41229v1) | Jie Ying | Investigates potential bias where LLM-assisted manuscripts may receive preferential treatment from LLM reviewers, raising fairness concerns in academic peer review. Essential for understanding systemic impacts of LLM adoption in scholarly workflows. |
| [Drift Is Easy, Parsing Is Hard: Diagnosing and Fixing Instruction Following Under Code-Switching](http://arxiv.org/abs/2612.41238v1) | Ramnath Kumar, Cho-Jui Hsieh | Introduces CS-IF benchmark revealing systematic failures of instruction-following models under bilingual code-switching, with diagnostic tools to isolate parsing vs. semantic drift causes. |
| [Beyond Full Rank: Jacobian Volume Inversion in Gaussianized JEPAs](http://arxiv.org/abs/2612.41268v1) | Recep Kerem Çelik, Can Göloğlu | Links Jacobian volume changes in Gaussianized joint-embedding predictive architectures (JEPAs) to data density estimation, enabling more principled training objectives for self-supervised models. |

### 🤖 Agents & Reasoning

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [RSI-Galaxy: Evolve, Scale and Internalize Harness for General Agents](http://arxiv.org/abs/2612.41368v1) | Yingxin Li et al. | Addresses the critical role of agent harnesses (prompts, planning, tools, memory) in long-horizon task execution through systematic evolution and internalization into model weights. Provides a framework for building more reliable general-purpose agents. |
| [RSIBench: Can AI Agents Improve Their Own Harnesses?](http://arxiv.org/abs/2612.41450v1) | Yuxuan Zhang et al. | Explores recursive self-improvement via harness evolution, treating the agent scaffolding as a tunable component that can be optimized through feedback loops. Validates near-term feasibility of RSI in practical agent deployments. |
| [Ramulus: A Multi-Agent System for Sustained Research, from First Idea to Closure](http://arxiv.org/abs/2612.41435v1) | Guanlin Mo et al. | Introduces a multi-agent architecture designed for multi-year research lifecycles, with specialized agents covering hypothesis generation, partial result accumulation, and research closure. |
| [Cross-Carrier Composition Attacks: A Novel Attack Surface in Pluggable LLM Agent Harnesses](http://arxiv.org/abs/2612.41397v1) | Muchan Deng et al. | Reveals security vulnerabilities arising from composing third-party components (skills, memory, tools) across different carriers in LLM agent frameworks, with cross-carrier attack vectors that bypass single-carrier defenses. |
| [WAM Beats VLA on Most Tasks in a Controlled Comparison](http://arxiv.org/abs/2612.41454v1) | Ying Wu et al. | Provides controlled comparison between Vision-Language-Action models and World Action Models, isolating the impact of architecture choices rather than pretrained backbones or training data confounds. |
| [Self-Evolving Agentic Verification of Driving VLAs via Action-Level Prior Corrections](http://arxiv.org/abs/2612.41273v1) | Jiho Choi et al. | Proposes budgeted agentic verification for driving policies that adaptively selects experiments across sessions, reducing the cost of closed-loop simulation for behavioral validation. |

### 🔧 Methods & Frameworks

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [Looped Weight-Space Programming: LLM-Written Transformers for Long Algorithmic Reasoning](http://arxiv.org/abs/2612.41432v1) | Abdelrahman Elsayed et al. | Enables LLMs to write algorithms directly into transformer weights via looped blocks, separating algorithm explanation from execution and improving performance on long-horizon reasoning tasks. |
| [HyLin: Modality-Aware Hybrid Attention for Efficient Long-Context Vision-Language Models](http://arxiv.org/abs/2612.41283v1) | Xuerui Qiu et al. | Introduces hybrid attention mechanisms that adapt across modalities and layers for ultra-long sequence VLMs, reducing quadratic attention costs while preserving multimodal understanding. |
| [A Progressively Compensated Linear Indexer for Sparse Attention](http://arxiv.org/abs/2612.41318v1) | Gramsci Li et al. | Exploits differences between index heads (selecting candidate keys) and attention heads (scoring) to improve sparse attention efficiency through progressive linear scanning. |
| [NumericBridge: Mitigating Numerical Discrepancies in Existing GPU and NPU Stacks at Scale](http://arxiv.org/abs/2612.41334v1) | Xinyuan Xie et al. | Addresses cross-hardware deployment challenges where LLM predictions diverge between GPU and NPU stacks, providing tooling for diagnosis and discrepancy resolution. |
| [MurdokuBench: Interactive Multimodal Reasoning with Verifiable Solutions](http://arxiv.org/abs/2612.41301v1) | Kefei Yan et al. | Benchmarks agents on logic puzzles presented in both visual floor plans and text descriptions, requiring cross-modal consistency and verifiable solution generation. |
| [Parrot: Pareto-Guided Search for Compositional Perturbation Testing of Deep Learning Systems](http://arxiv.org/abs/2612.41227v1) | Arooj Arif et al. | Addresses combinatorial explosion in robustness testing by guiding search toward perturbation configurations that expose model weaknesses without severe distribution distortion. |

### 📊 Applications

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [At the Edge of Medical Understanding: Benchmark for Prediction and Insight Generation on Anomalous Cases](http://arxiv.org/abs/2612.41423v1) | Mika Littor et al. | Leverages clinical case reports of anomalous patients to evaluate AI systems' ability to detect unusual cases and anticipate severity, moving beyond typical-case benchmarks. |
| [Scalable Deterministic and Agentic Investigation of FAERS Pharmacovigilance Safety Signals in Hematologic Cancers](http://arxiv.org/abs/2612.41316v1) | Hossein Sholehrasa et al. | Combines deterministic signal detection with agentic investigation for FDA adverse event data, reducing the manual burden of evaluating thousands of drug-event associations in hematologic oncology. |
| [DemenCare: Caregiver-Centric Metrics and Pilot Evaluation for Informal Dementia Caregiver Support](http://arxiv.org/abs/2612.41344v1) | Tyler Morris et al. | Shifts LLM evaluation in healthcare from clinical correctness to practical support quality for informal dementia caregivers, introducing caregiver-centric assessment metrics. |
| [SocietyFold: Adaptive Multi-Scale Simulation with a Social World Model](http://arxiv.org/abs/2612.41259v1) | Yuqi Chen et al. | Demonstrates that accurate social simulation does not require reasoning about every individual, introducing adaptive multi-scale modeling that balances individual-level predictions with collective outcomes. |
| [Learning to Trade Efficiently with Financial World Models](http://arxiv.org/abs/2612.41421v1) | Humzah Merchant et al. | Investigates whether learning to predict market dynamics outperforms direct policy learning under fixed compute, providing insights for financial decision-making under uncertainty. |
| [eCREAM-medCorpus-v1.1, a freely accessible dataset of 9.3 million clinical notes](http://arxiv.org/abs/2612.41323v1) | Pietro Ferrazzi et al. | Releases a large-scale de-identified dataset of emergency department clinical notes from Italian hospitals, addressing data access barriers in clinical NLP research. |

---

## 3. Research Trend Signal

Today's submissions reveal several converging research vectors. **Self-improvement and RSI frameworks** are maturing beyond theoretical proposals—papers like RSI-Galaxy and RSIBench provide concrete mechanisms for evolving agent harnesses, suggesting the field is approaching practical recursive optimization. The **long-context VLMs** theme shows intense activity in efficiency (HyLin, PCLI, Matthew Split reversal), indicating that inference costs are now a primary deployment bottleneck. **Multi-agent research systems** (Ramulus, SocietyFold) suggest a shift toward AI that can sustain human-like research timelines, potentially accelerating scientific discovery. Finally, **domain-specific agent evaluation** (MurdokuBench, CADFlow, 3DGameAgentBench) reflects growing demand for reliable task completion in professional settings, moving beyond generic benchmarks toward workflows requiring verifiable correctness.

---

## 4. Worth Deep Reading

1. [**RSI-Galaxy: Evolve, Scale and Internalize Harness for General Agents**](http://arxiv.org/abs/2612.41368v1) — This paper provides a comprehensive framework for what may become the standard approach to agent reliability engineering. Given the centrality of harnesses to real-world agent performance, understanding this systematic treatment of harness evolution and internalization is essential for anyone building production AI systems.

2. [**Looped Weight-Space Programming: LLM-Written Transformers for Long Algorithmic Reasoning**](http://arxiv.org/abs/2612.41432v1) — This work offers a novel paradigm for separating algorithmic knowledge from execution, potentially addressing the well-known LLM reasoning limitations. The approach of embedding algorithms into weights rather than prompting represents a fundamentally different design space worth exploring.

3. [**Cross-Carrier Composition Attacks: A Novel Attack Surface in Pluggable LLM Agent Harnesses**](http://arxiv.org/abs/2612.41397v1) — As modular agent frameworks proliferate, understanding cross-carrier security vulnerabilities becomes critical. This paper identifies attack surfaces that will likely grow in importance as agent ecosystems expand.

---

---
*This digest is auto-generated by [agents-radar](https://github.com/kouweizhu/agents-radar).*
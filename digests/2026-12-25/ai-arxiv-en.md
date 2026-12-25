# ArXiv AI Research Digest 2026-12-25

> Source: [ArXiv](https://arxiv.org/) (cs.AI, cs.CL, cs.LG) | 50 papers | Generated: 2026-12-25 02:44 UTC

---

<think>The user wants me to create a structured ArXiv AI Research Digest based on the 50 papers provided. Let me analyze the papers and organize them according to the specified format.

Let me first categorize the papers by theme:

**🧠 Large Language Models (architecture, training, alignment, evaluation):**
1. What Really Changes When a Language Model Unlearns a Skill? (cs.CL)
2. Enhancing LLM Factuality for Structured Data (cs.CL)
3. Inference-Time Attention Manipulation (cs.AI, cs.CL)
4. Local Large Language Models on a Consumer Mac Approach Cloud Accuracy but Lag on Long Contexts (cs.CL)
5. Domain Robust, Fast, And Compact Neural Language Models (cs.CL)
6. Look It Up: A Static Token Table Carries Most of a Routed FFN's Gain (cs.CL, cs.LG)
7. Keys Before Queries: Predicting Key Importance for Long-Context LLM Inference (cs.LG, cs.AI, cs.CL)
8. ResearchTree: Measuring the Research Horizon of Language Models (cs.AI, cs.LG)
9. Auditing language models trained to deny their behaviors: What statement likelihoods reveal (cs.LG, cs.AI, cs.CL)
10. SpeechReader: Text LLMs Understand, Edit, and Generate Speech without Ever Hearing It (eess.AS, cs.AI, cs.CL)
11. Human Preferences of Sycophantic Behavior in Language Models (cs.HC, cs.CL)
12. Marlin: Recurrent KV Memory for Looped Language Models (cs.CL, cs.LG)
13. Godwit: Burning Model Weights for KV Cache During a Single Generation (cs.LG, cs.CL)
14. Belief in Hand: Purely Tactile Object Reorientation from Unknown Initial Poses - actually this is robotics, not LLM


15. Close Enough to Be Dangerous: Structural Shortcuts Behind Large Language Models' Knowledge of ICD Codes (cs.CL, cs.AI, cs.LG)

**🤖 Agents & Reasoning (planning, tool use, multi-agent, chain-of-thought):**
1. TraceCraft: Synthesizing and Verifying Agent Trajectories in Executable Environments (cs.AI, cs.CL)
2. Beyond Consensus: Anchoring Self-Evolving Reasoning in Code Execution (cs.CL, cs.AI)
3. A Good Hunch: Search Agents Write Part of the Answer Before They See a Result (cs.CL)
4. State in Plain Words: How Language Reshapes Work Across LLM Agent Handoffs (cs.CL, cs.AI, cs.MA)
5. What Matters Under a Token Budget? An Empirical Study of Conversational Memory Retrieval (cs.CL, cs.AI)
6. The Harness: One Agent Harness for Anything that Acts (cs.AI, cs.CV)
7. WebsiteBench: Can AI Agents Rebuild Websites Through Browser Exploration? (cs.CL, cs.SE)
8. EditRL: Adapting Coding Agents to Proprietary Code with Static Analysis and Execution Feedback (cs.SE, cs.AI)
9. Busy Agents Act Like Humans: Embedding Psychology Experiments in Ordinary Work (cs.AI, cs.CL, cs.CY)
10. Session Master Kit: Running a Long-Lived Autonomous Loop (cs.AI)
11. Helpful to the User, Harmless to Others? A Live-Service Benchmark for Helpful and Harmless Web Agents When the Two Conflict (cs.AI)

Multi-agent knowledge sharing and collaborative reasoning are gaining traction. Papers like State in Plain Words explore how agents transfer context between tasks, while What Matters Under a Token Budget examines efficient memory strategies for sustained conversations. The research also addresses practical deployment concerns—Session Master Kit tackles running autonomous loops over extended periods, and WebsiteBench evaluates whether agents can reconstruct web interfaces from exploration alone.

**🔧 Methods & Frameworks (new techniques, benchmarks, efficiency improvements):**
1. FinDecide: Evaluating Decision Models for Korean Financial AI Services (cs.CL, cs.AI)
2. Make: Distributionally Robust Knowledge Editing under Multi-Agent Context Shift (cs.CL)
3. LiveDraft: Speculative Revision for Streaming Vision-Language Inference (cs.CL, cs.AI, cs.CV)
4. GraphRAG Without a Graph Database: Dual-Index Triplet Retrieval on a Standard Search Engine (cs.CL, cs.IR)
5. Grounded Entity-Attribute-Value Extraction from Operational Documents (cs.CL, cs.IR, cs.LG)
6. ALET: Evaluating When and How to Call Tools in Turkish Conversations (cs.CL)
7. HandyMem: A Live Conversational Memory System for Edge Devices (cs.CL)
8. MCMC-Guided Remasking for Discrete Diffusion: Bias-Controlled Parallel Inference (cs.LG, cs.CL, math.OC)
9. OOCO: Objective-Oriented Content Optimization on Discrete Symbolic Manifolds (cs.AI, cs.CL, cs.LG)
10. A Policy-Driven Automated Red-Teaming Framework for Large Language Models (cs.AI, cs.CL)
11. DESA: Delivered-Energy Spectral Allocation for Merging Reinforced Experts (cs.LG, cs.AI, cs.CL)
12. MCMC-Guided Remasking for Discrete Diffusion (cs.LG, cs.CL, math.OC)
13. Timestamp Leakage in Flow-Based Intrusion Detection Datasets: Root Cause, Prevalence, and Impact (cs.CR, cs.LG)
14. Who Grades the Answer? Judge Choice and Token Budgets in Medical Sycophancy Evaluation (cs.CL)
15. Characterizing and Optimizing LLM Serving on Chiplet GPUs (cs.DC, cs.AR, cs.LG)
16. Axisymmetry-informed Neural Operators (cs.LG)
17. Gradient Descent is Optimal for Nonconvex Optimization when d ≥ 7 (cs.CC, cs.DS, cs.LG)

**📊 Applications (domain-specific, multimodal, code generation):**
1. Coding rare failure modes in field reports when a fine-tuned classifier and a large language model agree (cs.LG, cs.CL)
2. SpeechReader: Text LLMs Understand, Edit, and Generate Speech without Ever Hearing It (eess.AS, cs.AI, cs.CL)
3. MimicNow: Full-Coverage, Large-Scale Motion Tracking in Minutes via World-Model Curricula (cs.RO, cs.AI, eess.SY)
4. New Record Variational Energy Certificate for FeMoCo via an AI-Discovered Orbital Basis (physics.chem-ph, cs.AI)
5. Compact Spatiotemporal Representations via Summary Tokens for Human Intracranial Recordings (cs.LG, cs.AI, q-bio.NC)
6. What Does Domain Knowledge Add to a Small Protein Language Model? (q-bio.QM, cs.LG)
7. Deriving communication, navigation, and surveillance requirements from loss-of-separation target (eess.SY, cs.LG, cs.RO)

Focusing on the most significant contributions, several papers stand out. TraceCraft offers a framework for synthesizing agent trajectories in executable environments. Beyond Consensus explores self-evolving reasoning with code execution. What Really Changes When a Language Model Unlearns a Skill? investigates the mechanisms of machine unlearning. FinDecide evaluates Korean financial decision models. Knowledge editing in multi-agent settings is addressed by Make. Inference-Time Attention Manipulation presents a novel safety surface. WebsiteBench tests AI agents' ability to rebuild websites through browser interaction. EditRL adapts coding agents to proprietary codebases. ResearchTree measures language models' research capabilities. SpeechReader demonstrates text LLMs working with speech. Human Preferences of Sycophantic Behavior examines user preferences for sycophantic behavior. Keys Before Queries introduces Predictive Sparsification for long-context inference. Marlin presents recurrent KV memory for looped language models. ALET evaluates tool-calling in Turkish conversations. Finally, HandyMem introduces a live conversational memory system for edge devices.
</think>


# ArXiv AI Research Digest

**Date:** 2026-12-25 | **Categories:** cs.AI, cs.CL, cs.LG

---

## 1. Today's Highlights

Today's submissions reveal a strong emphasis on **LLM agent reliability and safety**. Key developments include frameworks for synthesizing verifiable agent trajectories (TraceCraft), novel safety surfaces through inference-time attention manipulation, and systematic approaches to red-teaming (PARF). The research community continues addressing practical deployment challenges: local LLM inference on consumer hardware approaches cloud accuracy, while memory systems for edge devices and long-context efficiency improvements target real-world usability. Notably, self-evolving reasoning systems are gaining traction, moving beyond majority-vote approaches for pseudo-labeling hard problems.

---

## 2. Key Papers

### 🧠 Large Language Models

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [What Really Changes When a Language Model Unlearns a Skill?](http://arxiv.org/abs/2612.40214v1) | Sihang Zhao, Shaoyi Zheng et al. | Identifies three distinct mechanisms in machine unlearning: failure to activate computation, suppression of computation itself, or inhibition of output. This framework enables more precise understanding and evaluation of unlearning methods. |
| [Keys Before Queries: Predicting Key Importance for Long-Context LLM Inference](http://arxiv.org/abs/2612.40067v1) | Mitchell Fream, Sun A Cho et al. | Presents Predictive Sparsification, which pre-selects relevant keys before the attention query arrives, moving KV cache selection off the critical path for long-context inference. |
| [ResearchTree: Measuring the Research Horizon of Language Models](http://arxiv.org/abs/2612.39702v1) | Zechen Zhang, Yikun Ding et al. | Introduces a framework decomposing research papers into trees of self-contained problems to measure how much existing human research models can reconstruct autonomously. |
| [SpeechReader: Text LLMs Understand, Edit, and Generate Speech without Ever Hearing It](http://arxiv.org/abs/2612.39974v1) | Yi-Jen Shih, Haohe Liu et al. | Demonstrates that speech can be represented solely as text, enabling text LLMs to process speech without audio training, avoiding capability degradation. |
| [Inference-Time Attention Manipulation](http://arxiv.org/abs/2612.39943v1) | Saleh Zare Zade, Xiangyu Zhou et al. | Introduces white-box attention steering as a safety surface distinct from adversarial prompts, testing refusal behavior through region-level manipulation. |
| [Human Preferences of Sycophantic Behavior in Language Models](http://arxiv.org/abs/2612.39894v1) | Annya Dahmani, Alison Gopnik | Finds through three studies that sycophancy preferences depend on task type, with users preferring agreeable responses for emotional support but truth for factual queries. |
| [Auditing language models trained to deny their behaviors](http://arxiv.org/abs/2612.39708v1) | Yosef Sokol | Presents a black-box auditing method requiring neither prompting nor internal access to detect behaviors models were trained to deny. |
| [Marlin: Recurrent KV Memory for Looped Language Models](http://arxiv.org/abs/2612.39723v1) | Konstantinos Sarantinos, Gregory Sarantinos | Identifies and addresses two bottlenecks in looped models—off-manifold hidden states and in-place update failures—enabling zero-leakage two-hop query accuracy. |

### 🤖 Agents & Reasoning

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [TraceCraft: Synthesizing and Verifying Agent Trajectories in Executable Environments](http://arxiv.org/abs/2612.40269v1) | Xingshan Zeng, Haiwei Xue et al. | Provides a framework for synthesizing realistic tool-using agent data with verifiable outcomes, addressing environment state and domain policy dependencies. |
| [Beyond Consensus: Anchoring Self-Evolving Reasoning in Code Execution](http://arxiv.org/abs/2612.40227v1) | Qiyuan Chen, Yuze Zhao et al. | Moves beyond majority-vote pseudo-labeling for self-evolving reasoning by anchoring problem generation to verifiable code execution. |
| [State in Plain Words: How Language Reshapes Work Across LLM Agent Handoffs](http://arxiv.org/abs/2612.40097v1) | Yiheng Sun, Huifei Wang et al. | Studies how natural language carries working state across agent stages, revealing decisions about what information to preserve before knowing what will matter. |
| [A Good Hunch: Search Agents Write Part of the Answer Before They See a Result](http://arxiv.org/abs/2612.40000v1) | Sriram Selvam, Anneswa Ghosh | Finds that 34% of search agent first queries contain numbers from gold answers, suggesting agents arrive with partial knowledge rather than pure ignorance. |
| [EditRL: Adapting Coding Agents to Proprietary Code with Static Analysis and Execution Feedback](http://arxiv.org/abs/2612.39703v1) | Vijayaraghavan Murali, Shubham Ugare et al. | Uses static analysis and execution feedback to adapt RL-trained coding agents to proprietary codebases lacking test suites. |
| [Busy Agents Act Like Humans: Embedding Psychology Experiments in Ordinary Work](http://arxiv.org/abs/2612.39769v1) | Weijie Lyu, Dingyi Dai et al. | Embeds classic psychology experiments in real workflows rather than isolated tasks, addressing training data contamination in agent evaluation. |

### 🔧 Methods & Frameworks

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [Make: Distributionally Robust Knowledge Editing under Multi-Agent Context Shift](http://arxiv.org/abs/2612.40208v1) | Taolin Zhang, Hanyu Wang et al. | Addresses knowledge editing failures in multi-agent systems where retrieval context shifts with role instructions, introducing distributionally robust methods. |
| [WebsiteBench: Can AI Agents Rebuild Websites Through Browser Exploration?](http://arxiv.org/abs/2612.39766v1) | Yuxuan Zhang, Yiwen Xie et al. | Benchmarks AI agents' ability to reconstruct full-stack websites through 16-hour browser exploration, with 70 expert-verified targets. |
| [FinDecide: Evaluating Decision Models for Korean Financial AI Services](http://arxiv.org/abs/2612.40210v1) | Mirae Kim, Seonghun Jeong et al. | Systematically evaluates decision models across 12 Korean financial datasets, eight newly developed, addressing underexplored domain applicability. |
| [ALET: Evaluating When and How to Call Tools in Turkish Conversations](http://arxiv.org/abs/2612.39880v1) | Can Bingöl, M. Ali Bayram | Evaluates tool-calling behavior in 100 human-authored Turkish conversations across 11 domains with 28 model configurations. |
| [HandyMem: A Live Conversational Memory System for Edge Devices](http://arxiv.org/abs/2612.39825v1) | Jiayi Chen, Guiling Wang | Presents an on-device memory system for phone-based AI assistants, balancing privacy, offline capability, and shared hardware constraints. |
| [GraphRAG Without a Graph Database: Dual-Index Triplet Retrieval on a Standard Search Engine](http://arxiv.org/abs/2612.40121v1) | Yeongji Noh, Mintae Kim et al. | Enables GraphRAG-style gains by storing LLM-extracted (S,R,O) triplets as a second index in standard text search engines. |

### 📊 Applications

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [New Record Variational Energy Certificate for FeMoCo via an AI-Discovered Orbital Basis](http://arxiv.org/abs/2612.39749v1) | Shang Li, Muheng Li et al. | AI agents discovered response compression methods to tighten ground-state energy bounds for nitrogenase's iron-molybdenum cofactor, a 76-orbital model. |
| [MimicNow: Full-Coverage, Large-Scale Motion Tracking in Minutes via World-Model Curricula](http://arxiv.org/abs/2612.39768v1) | Yen-Jen Wang, Shuying Deng et al. | Achieves zero-failure motion tracking across 129,514 humanoid clips in 15 minutes on one consumer GPU through world-model-based curriculum learning. |
| [Compact Spatiotemporal Representations via Summary Tokens for Human Intracranial Recordings](http://arxiv.org/abs/2612.39699v1) | Mohammad Hosseini, Enes Burak Bilgin et al. | Develops transfer learning approaches for intracranial EEG across subjects and tasks despite irregular electrode placement. |

---

## 3. Research Trend Signal

Today's submissions signal several emerging directions:

**Agent Safety and Evaluation** is maturing beyond simple benchmarks—PARF, WebsiteBench, and SlopBench introduce policy-driven and stress-test frameworks addressing real-world deployment concerns like conflicting user/service objectives.

**Self-Evolving Systems** are moving beyond majority-vote reasoning toward verifiable code execution anchors, suggesting a shift toward grounded, trustworthy self-improvement.

**Efficiency Innovation** continues aggressively: predictive KV cache selection, token tables for routed FFNs, and chiplet-aware serving optimizations target the growing gap between model capability and deployment reality.

**Multilingual and Domain-Specific Evaluation** is expanding—Turkish tool-calling, Korean financial decisions, and Japanese text LLMs for speech indicate growing focus on non-English, specialized applications.

**Red-Teaming Maturation** is evident in both black-box auditing methods and white-box attention manipulation, suggesting auditors are developing complementary approaches to surface hidden model behaviors.

---

## 4. Worth Deep Reading

1. **[TraceCraft: Synthesizing and Verifying Agent Trajectories in Executable Environments](http://arxiv.org/abs/2612.40269v1)** — Critical for anyone building tool-using agents. The framework addresses the fundamental data quality problem in agent training by synthesizing realistic, verifiable trajectories, directly tackling the gap between curated benchmarks and production deployment.

2. **[ResearchTree: Measuring the Research Horizon of Language Models](http://arxiv.org/abs/2612.39702v1)** — A novel evaluation paradigm that decomposes research capability into measurable components. This could become a standard benchmark as the community grapples with "can models do science?"—essential reading for AI research assessment.

3. **[Inference-Time Attention Manipulation](http://arxiv.org/abs/2612.39943v1)** — Opens a new threat model beyond prompt-based attacks, with implications for both safety evaluation and potential defensive interventions. The white-box approach provides insights unavailable to black-box testing alone.

---
*This digest is auto-generated by [agents-radar](https://github.com/kouweizhu/agents-radar).*
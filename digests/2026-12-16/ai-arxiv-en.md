# ArXiv AI Research Digest 2026-12-16

> Source: [ArXiv](https://arxiv.org/) (cs.AI, cs.CL, cs.LG) | 50 papers | Generated: 2026-12-15 16:11 UTC

---

<think>The user wants me to generate a structured ArXiv AI Research Digest based on the 50 papers provided. Let me analyze the papers and organize them according to the requested format.

Let me categorize the papers:

**🧠 Large Language Models (architecture, training, alignment, evaluation):**
1. Silent Completion: What Language Models Do with Unstated Physical Premises (cs.CL, cs.AI)
2. The Metacognitive Anatomy of Multi-Turn Failures in LLMs (cs.CL, cs.AI)
3. BigRabbit: Concurrent Local MoE Serving with Dynamic Right-Sized Batching (cs.AI, cs.MA, cs.OS)
4. Code-Switching Ability Emerges From Bilingual Pre-Training (cs.CL)
5. Interpretability (Propositional and Mechanistic) Needs Behavior (cs.AI)
6. LLM Inference as a Learning Rule: Neural Weight Adaptation from Scalar Feedback (cs.AI, cs.CL)
7. Recognition Without Refusal: Latent-Gated Safety Repair for Romanized Hindi and Hinglish in Tiny Aya (cs.CL)
8. LLM Code Judging Declines Less Than Code Writing in Low-Resource Programming Languages (cs.CL)
9. Would You Notice? How Users Respond When a Large Language Model Assistant Is Silently Updated (cs.HC, cs.AI, cs.CL)
10. Neural Learnability and Verifier Information Efficiency of Substructural Logic Under Zero-Code Pretraining Priors (cs.LG, cs.CL)

**🤖 Agents & Reasoning (planning, tool use, multi-agent, chain-of-thought):**
1. AtomHarness: Atomic-Level Harnessing for Efficient Agentic Robots (cs.RO, cs.AI, cs.CL)


2. Just-in-Time Worlds: An Agentic World Model That Grows Where You Go (cs.CV, cs.AI)
3. Bayesian-RUA: Posterior-Guided Epistemic Control Across Robot-Use Agents (cs.RO, cs.LG)
4. KV-Cheese: Proactive Learned KV Eviction for Long-Horizon Agents (cs.CL)
5. ActiveTool Discovery and Retrieval for LLM Agents: From Relevance to Execution (cs.CL)
6. ConstructionBench: How Does Collaborative Visual Construction Scale? (cs.AI, cs.CV)

I'll analyze these agent-related papers, focusing on their innovative approaches to multi-modal reasoning, adaptive world models, and autonomous decision-making strategies. The papers explore advanced techniques in robot control, tool discovery, and collaborative multi-agent systems.

The research highlights emerging trends in AI that emphasize adaptability, efficiency, and sophisticated reasoning across different computational domains. Key themes include dynamic model serving, autonomous improvement mechanisms, and intelligent system design that pushes the boundaries of traditional machine learning approaches.

Specific investigations focus on understanding model behavior, ensuring safe deployment, and developing novel techniques for model optimization. Researchers are exploring nuanced challenges like model updating, safety considerations, and adaptive learning strategies that can enhance AI system performance and reliability.

The research spans multiple critical areas including multi-agent systems, world modeling, and optimization frameworks, with a strong emphasis on developing intelligent, flexible computational approaches that can dynamically adapt to complex environments and task requirements. I see research exploring multi-task learning with parameter-efficient fine-tuning methods, focusing on understanding forgetting and shared parameter drift. The work investigates how different tasks interact during model adaptation, particularly examining how shared parameters can inadvertently modify predictions across different tasks. Additionally, investigations into model routing and scaling reveal nuanced insights about model performance across parameter sizes, with routing strategies showing interesting characteristics in the 0.27B to 4.3B parameter range.

The research also delves into weak modular function guarantees, analyzing how different components can work together under specific mathematical constraints. Interestingly, the work suggests that code-switching abilities emerge naturally during bilingual pre-training, highlighting an emergent property of multilingual model development. Interpretability research emphasizes the critical need for behavioral context when understanding model decision-making processes.

Innovative approaches like weight-space programming are emerging, with researchers developing specialized toolkits to enhance model understanding and manipulation. Molecular editing techniques using mode-aware reward optimization represent another frontier in adaptive machine learning, demonstrating the field's push towards more nuanced, context-specific computational strategies.

The research continues to explore diverse domains, from cognitive science-inspired optimization methods to quantum-enhanced scientific discovery, showing the breadth of current computational intelligence investigations. I'll focus on the key observations about today's AI research highlights. The papers reveal emerging trends in multi-agent systems, world modeling, and intelligent agent development. Researchers are pushing boundaries by creating adaptive, context-aware systems that can dynamically adjust to complex environments.

The research demonstrates significant advances in agent architecture, including collaborative problem-solving, autonomous model development, and intelligent tool use. Notably, there's a strong emphasis on making AI systems more flexible, efficient, and capable of real-world interaction through sophisticated planning and learning mechanisms.

Key themes include developing AI agents that can seamlessly collaborate, adapt to new scenarios, and leverage advanced techniques like reinforcement learning and large language models to enhance their decision-making and interaction capabilities.
</think>


# ArXiv AI Research Digest

## 1. Today's Highlights

Today's submissions showcase a strong emphasis on **autonomous agents and world models**, with multiple papers advancing just-in-time environment generation, tool-augmented reasoning, and multi-agent collaboration. The field is also grappling with practical deployment challenges—KV cache compression, MoE serving, and safety alignment for low-resource languages all received dedicated attention. Notably, the intersection of LLMs with scientific discovery (quantum telescopes, protein inverse folding, PDEs) continues to mature, suggesting AI is becoming a genuine co-scientist rather than a mere tool. The metacognition and multi-turn failure analysis papers signal growing interest in understanding LLM limitations at a mechanistic level, which will inform next-generation conversational AI.

---

## 2. Key Papers

### 🧠 Large Language Models

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [The Metacognitive Anatomy of Multi-Turn Failures in LLMs](http://arxiv.org/abs/2612.22939v1) | Gabrielle Kaili-May Liu, Ben Bogin et al. | Diagnoses multi-turn failures (context loss, self-contradiction) as metacognitive deficiencies in LLMs, offering a framework to understand and mitigate conversational breakdown. |
| [Code-Switching Ability Emerges From Bilingual Pre-Training](http://arxiv.org/abs/2612.22901v1) | Dries Rooryck, Sara Kangaslahti et al. | Demonstrates that code-switching capability arises from bilingual pre-training despite mixed-language text being rare in training data, revealing emergent multilingual processing. |
| [Interpretability (Propositional and Mechanistic) Needs Behavior](http://arxiv.org/abs/2612.22864v1) | Daniel C. Friedman, Eamon Duede | Argues that current mechanistic interpretability fails without behavioral grounding, proposing behavior-first evaluation of internal representations. |
| [LLM Code Judging Declines Less Than Code Writing in Low-Resource Programming Languages](http://arxiv.org/abs/2612.22722v1) | Aayush Neupane, Janak Sharma | Finds that LLM code judgment abilities degrade less severely than code generation in low-resource languages, with implications for AI-assisted programming tools. |
| [Silent Completion: What Language Models Do with Unstated Physical Premises](http://arxiv.org/abs/2612.22952v1) | Arkan Kautsar, Shibo Jin | Examines how LLMs silently fill unstated physical idealizations (e.g., frictionless surfaces), revealing hidden reasoning conventions. |
| [Neural Learnability and Verifier Information Efficiency of Substructural Logic](http://arxiv.org/abs/2612.22881v1) | Kunjian Wang | Analyzes whether transformers acquire substructural logic invariants (linearity, affinity) under controlled zero-code pretraining. |

### 🤖 Agents & Reasoning

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [Just-in-Time Worlds: An Agentic World Model That Grows Where You Go](http://arxiv.org/abs/2612.22951v1) | Canyu Zhao, Xunzhi Xiang et al. | Proposes world models that dynamically generate new regions before user arrival, responding to interactions and evolving beyond current view. |
| [AtomHarness: Atomic-Level Harnessing for Efficient Agentic Robots](http://arxiv.org/abs/2612.22959v1) | Wenrui Bao, Anh Dao et al. | Enables robust robot manipulation by integrating LLM agents with frozen vision-language-action models as analytic primitives. |
| [ActiveTool Discovery and Retrieval for LLM Agents](http://arxiv.org/abs/2612.22756v1) | Mohammad Asadolahi, Amirfarhad Farhadi et al. | Frames tool discovery as an acquisition-control problem, separating capability relevance from execution feasibility. |
| [KV-Cheese: Proactive Learned KV Eviction for Long-Horizon Agents](http://arxiv.org/abs/2612.22802v1) | Wenhui Sun, Ming Zhao et al. | Learns proactive KV eviction policies to prevent prefix-cache thrashing in long-horizon tool-using agents. |
| [Bayesian-RUA: Posterior-Guided Epistemic Control Across Robot-Use Agents](http://arxiv.org/abs/2612.22791v1) | Xiaojun Wu, Cehao Yang et al. | Handles sensor noise and calibration drift in robot-use agents via posterior-guided epistemic control rather than point estimates. |
| [ConstructionBench: How Does Collaborative Visual Construction Scale?](http://arxiv.org/abs/2612.22831v1) | Jasin Cekinmez, Addison J. Wu et al. | Benchmarks multi-agent collaboration on jigsaw puzzles and 3D assembly tasks to assess scaling of coordination abilities. |

### 🔧 Methods & Frameworks

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [From Zero to Evolved: Autonomous Model Development for Self-Improvement with Zevo](http://arxiv.org/abs/2612.22933v1) | Haoyan Yang, Sai Akhil Kogilathota et al. | Introduces a self-improving multi-agent system that automates language model development through continuous feedback loops. |
| [Provenance Tracing for World Models: Was This Agent Trained in My World Model?](http://arxiv.org/abs/2612.22953v1) | Bihe Zhao, Xun Wang et al. | Proposes DreamPrint to verify whether deployed agents originated from a specific world model, enabling IP protection. |
| [BigRabbit: Concurrent Local MoE Serving with Dynamic Right-Sized Batching](http://arxiv.org/abs/2612.22935v1) | Nengneng Yu, Peiqing Chen et al. | Optimizes MoE serving on consumer GPUs by managing expert cache against request state via dynamic batching. |
| [DEFECT: Query-Calibrated Mixed-Precision KV Cache Compression](http://arxiv.org/abs/2612.22714v1) | Hongyu Su, Kun Quan et al. | Applies query-calibrated precision allocation to KV cache, reducing memory for long-context LLM serving. |
| [Coda: Efficient Long-Context LLM Serving via Lossless KV Cache Offloading](http://arxiv.org/abs/2612.22688v1) | Yikang Yue, Yuqi Xue et al. | Achieves lossless KV cache offloading through optimized host-GPU interconnect bandwidth utilization. |
| [Private Adapters Can Forget Without Changing](http://arxiv.org/abs/2612.22920v1) | Wanying Duo, Linkai Peng et al. | Identifies "shared drift" where frozen adapters' predictions change due to shared parameter updates, with repair strategies. |
| [Weight-Space Programming Needs a Standard Library](http://arxiv.org/abs/2612.22773v1) | Chandrahas Aroori, Kirah Sapong | Releases wsp_toolkit providing primitives across five static-algebra families for forward-pass-free weight modifications. |
| [Closing the Horizon Gaps in Sample-Efficient Offline Reinforcement Learning](http://arxiv.org/abs/2612.22753v1) | Sarina Xi, Tengyang Xie | Settles sample complexity dependence on horizon for offline RL with function approximation under polynomial assumptions. |
| [Strategic Oscillation, Adaptive Memory, and Variable Neighborhood Search](http://arxiv.org/abs/2612.22803v1) | Fred Glover, Gary Kochenberger et al. | Integrates strategic oscillation and adaptive memory with VNS for AI-integrated optimization. |
| [Runtime Monitoring of Robot Behavior with Model-Checked Differentiable Ternary Logic Networks](http://arxiv.org/abs/2612.22822v1) | Sai Sandeep Damera, Ryan Matheu et al. | Embeds STL monitoring into differentiable logic networks for runtime safety verification of learned policies. |

### 📊 Applications

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [Operator Language Model: a world model of PDEs with the precision of numerical solvers](http://arxiv.org/abs/2612.22806v1) | Juan Diego Toscano, Qile Jiang et al. | Frames PDE solving as a language modeling task, combining physical laws, sparse measurements, and solution examples. |
| [Automated discovery of quantum-enhanced telescopes](http://arxiv.org/abs/2612.22914v1) | Sören Arlt, Mario Krenn et al. | Uses AI to discover quantum-assisted protocols for long-baseline interferometry beyond classical limits. |
| [Inverse Folding with Assignment Flow Matching](http://arxiv.org/abs/2612.22708v1) | François Rozet, David Narganes-Carlon et al. | Introduces InverseFlow, a message-passing network for one-shot inverse protein folding via flow matching. |
| [FLEX-Edit: Constraint-Adaptive Molecular Editing with Mode-Aware Reward Optimization](http://arxiv.org/abs/2612.22775v1) | Jinwei Zhang, Mengdi Yu et al. | Balances property optimization with structural preservation in molecular editing via mode-aware rewards. |
| [Automated discovery of quantum-enhanced telescopes](http://arxiv.org/abs/2612.22914v1) | Sören Arlt, Mario Krenn et al. | Demonstrates AI-driven discovery of quantum protocols for optical interferometry resolution enhancement. |
| [PreferTripPlan: Benchmarking Preference-Aware Planning with LLMs](http://arxiv.org/abs/2612.22794v1) | Md Imbesat Hassan Rizvi, Subhabrata Dutta et al. | Introduces a benchmark for evaluating LLM planners' ability to honor structured user preferences. |
| [A file-level catalog of cells and test conditions for leakage-aware ML on battery data](http://arxiv.org/abs/2612.22685v1) | Emanuele Nicoletti, Fabrizio Pittorino et al. | Documents "twin" cells across train/test splits in public battery datasets to prevent unintended leakage. |

---

## 3. Research Trend Signal

Today's submissions reveal three emerging vectors. First, **agentic world modeling** is maturing beyond static simulation: papers like Just-in-Time Worlds and Provenance Tracing indicate a shift toward dynamically generated, verifiable, and rights-protected virtual environments for agent training. Second, **LLM deployment efficiency** is entering a new phase with learned eviction (KV-Cheese), mixed-precision compression (DEFECT), and lossless offloading (Coda) all targeting the same bottleneck from different angles—expect convergence toward unified memory management frameworks. Third, **safety and alignment are expanding to multilingual and non-English contexts** (Romanized Hindi/Hinglish safety repair, Bribri MT annotations), signaling that the field recognizes alignment gaps beyond high-resource languages. The strong showing of collaborative multi-agent work (ConstructionBench, Zevo) suggests "AI teams" are becoming a first-class research object.

---

## 4. Worth Deep Reading

1. [**From Zero to Evolved: Autonomous Model Development for Self-Improvement with Zevo**](http://arxiv.org/abs/2612.22933v1) — This work attempts full automation of language model development pipelines, representing a potential inflection point in how foundation models are created. The multi-agent feedback architecture and empirical gains merit careful examination.

2. [**The Metacognitive Anatomy of Multi-Turn Failures in LLMs**](http://arxiv.org/abs/2612.22939v1) — Multi-turn conversation failures are the primary pain point in real-world LLM deployment. This paper's metacognitive framing offers a principled diagnostic lens that could reshape how we evaluate and improve conversational AI.

3. [**Operator Language Model: a world model of PDEs with the precision of numerical solvers**](http://arxiv.org/abs/2612.22806v1) — This represents a bold attempt to unify neural networks with numerical simulation rigor. If scalable, it could transform scientific computing and physics-informed AI.

---
*This digest is auto-generated by [agents-radar](https://github.com/kouweizhu/agents-radar).*
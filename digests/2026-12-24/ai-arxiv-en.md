# ArXiv AI Research Digest 2026-12-24

> Source: [ArXiv](https://arxiv.org/) (cs.AI, cs.CL, cs.LG) | 50 papers | Generated: 2026-12-24 02:54 UTC

---

<think>Let me analyze these 50 papers from ArXiv (cs.AI, cs.CL, cs.LG) to create a structured research digest.

Let me categorize the papers by theme:

**🧠 Large Language Models (architecture, training, alignment, evaluation):**
- Nested-MoE (2612.37744) - MoE across memory budgets
- Demographic Bias in T2I (2612.37735) - bias in image generation
- Is Holm Correction the New "Delve"? (2612.37726) - LLM influence on research design
- DReg (2612.37718) - dynamic risk prediction
- FuseSpec (2612.37709) - speculative decoding
- OTLA (2612.37670) - optimal transport for model transfer
- Certainly Rational? (2612.37656) - LLM uncertainty in strategic games
- PurpAgent (2612.37651) - security reasoning in coding agents
- About Them, Without Them (2612.37647) - third-party privacy in LLM agents
- Do LLM Debaters Mention Votes? (2612.37633) - LLM debate
- Evidence Grounding (2612.37616) - evidence without global caution shortcut
- Jet Geometry and Ratchet Flow (2612.37603) - neural network geometry
- AlienLab (2612.37602) - counterfactual scientific laws
- Focal Credit Assignment (2612.37570) - credit assignment for RL
- Possible or Permitted? (2612.37566) - rules shape LLM reasoning
- When Do System One Models Pay Off? (2612.37559) - typed decision models
- Value Anchored RL (2612.37546) - many-agent systems


- Basil 1B (2612.37545) - reasoning diffusion LM
- GroupIndex (2612.37542) - sparse attention
- Learning What to Remember (2612.37536) - memory writers for AI agents
- Sparse Quantum Linear Bandits (2612.37509) - quantum bandits
- Which Weights Should Change? (2612.37502) - machine unlearning with language agents
- Non-parametric diffusion models for proteins (2612.37480)
- Nonmonotone Scaling of Best-of-N (2612.37479) - reward mis

The landscape spans memory-efficient architectures like Nested-MoE, reasoning capabilities through Basil 1B's diffusion approach, and fundamental questions about how language models handle uncertainty and decision-making. Papers like "Do LLM Debaters Mention Votes?" and "Evidence Grounding" probe the internal mechanics of model reasoning, while "Possible or Permitted?" examines how rules shape model cognition.

**🤖 Agents & Reasoning (planning, tool use, multi-agent, chain-of-thought):**
- VoxWM (2612.37697) - voxel world model
- RAP (2612.37619) - resolution-aware world-model planning
- Speak, Plan, Switch (2612.37610) - evolving user intent
- AttuneKV (2612.37607) - KV-cache for multi-agent inference
- DeepSWE-Pro (2612.37611) - coding agents for long-horizon tasks
- Catching Schemers (2612.37493) - detecting covert misalignment
- Lightspeed (2612.37458) - trustworthy feedback for agentic loops
- Decouple to Plan (2612.37544) - world model for long horizon

Agents are becoming more sophisticated at handling extended interactions and planning across multiple steps. The focus is shifting toward making agents robust against misalignment and ensuring their feedback loops remain trustworthy throughout long-horizon execution.

**🔧 Methods & Frameworks (new techniques, benchmarks, efficiency improvements):**
- FARM (2612.37731) - compiler bug detection
- Arguing about Responsibility (2612.37674) - responsibility attribution
- FARM (2612.37731) - compiler bug detection
- Arguing about Responsibility (2612.37674) - responsibility attribution in multi-agent systems
- ReSyst (2612.37644) - coded inference
- Unified Adversarial Discovery (2612.37641) - symmetries
- Quality- and Difficulty-Aware Data Selection (2612.37620) - multilingual extraction
- Wasserstein-Barycenter (2612.37547) - visual retrieval
- Sequential Data Assimilation (2612.37501) - rolling diffusion models
- Square-Root Bounds (2612.37497) - linear CMDPs
- Scaling GNN Bandits (2612.37496) - virtual screening
- Visibility Patterns (2612.37461) - causal representation learning

New techniques are emerging across inference efficiency, data handling, and causal reasoning. Methods like adversarial discovery of symmetries and sequential data assimilation with diffusion models show promise for improving robustness and interpretability.

**📊 Applications (domain-specific, multimodal, code generation):**
- Source-Relative Conditioning (2612.37678) - heterogeneous media
- Learning Conditional Transmitter Placement (2612.37681) - from city maps
- FARM (2612.37731) - compiler bug detection
- Learning from Partially Corrected Labels (2612.37605) - human-in-the-loop data curation
- Conformal Packet Delay Budget (2612.37468) - TSN-5G networks
- AlienLab (2612.37602) - scientific laws discovery
- Partial Wave Analysis (2612.37520) - physics
- Leveraging Anonymized Data (2612.37452) - speech denoising

Applications span multiple domains including code generation, scientific discovery, and network optimization, with significant work on handling noisy or incomplete data.

The most impactful papers likely involve foundational advances: Nested-MoE addresses memory-efficient architectures for mixture-of-experts models, FuseSpec introduces unified speculative decoding with self-verification, DeepSWE-Pro creates a comprehensive benchmark for long-horizon software engineering, and Lightspeed establishes a trustworthy feedback framework for autonomous optimization. AlienLab represents a novel evaluation approach for AI agents discovering scientific principles. Key emerging themes include memory-efficient architectures for large models, reasoning and planning capabilities, multi-agent inference optimization, security and alignment in autonomous systems, and advances in world models.

I should also highlight Focal Credit Assignment for reinforcement learning with language model agents, Basil 1B as a reasoning-focused diffusion language model, and AttuneKV for efficient multi-agent inference through KV-cache handoff.
</think>


# ArXiv AI Research Digest

## Today's Highlights

Today's submissions reveal significant advances in **memory-efficient LLM architectures**, with Nested-MoE enabling a single MoE checkpoint to serve multiple memory budgets—a critical step toward flexible deployment. **Agentic systems** continue to mature: DeepSWE-Pro introduces a demanding benchmark for long-horizon coding tasks, while Lightspeed addresses the trustworthiness of feedback loops that power self-improving agents. In **multi-agent inference**, AttuneKV tackles KV-cache efficiency across agents sharing a model. The **reasoning diffusion** paradigm gains traction with Basil 1B, a 1B-parameter block diffusion LM trained efficiently on ~89B tokens. Finally, **alignment and safety** work on detecting covert misalignment in online settings marks a shift from post-hoc to real-time oversight.

---

## Key Papers

### 🧠 Large Language Models (architecture, training, alignment, evaluation)

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [Nested-MoE: Learning a Model Family Across Memory Budgets from One Pretrained MoE](http://arxiv.org/abs/2612.37744v1) | Chongjun Tu, Wei Cheng, Peng Ye et al. | Proposes Nested-MoE to serve a single MoE checkpoint across diverse memory budgets via nested expert sublayers, avoiding the need to train separate checkpoints per tier. This enables flexible deployment without storage multiplication or distorted projections. |
| [FuseSpec: Draft and Verify in Parallel with a Unified Model for Efficient Self-Speculative Decoding](http://arxiv.org/abs/2612.37709v1) | Marianne Arriola, Yonggan Fu, Nicolai Oswald et al. | Introduces FuseSpec, which uses the target model itself for both verification and drafting, eliminating dependence on lightweight auxiliary drafters. This unifies the pipeline and improves proposal quality in speculative decoding. |
| [Basil 1B: Building a Reasoning Diffusion Language Model with Resource-Efficient Training](http://arxiv.org/abs/2612.37545v1) | Andrea Miele, Riccardo Tripodi, Robin Faro et al. | Presents a 1B-parameter block diffusion LM trained from scratch on ~89B tokens with only ~1,500 H200 GPU-hours, demonstrating that diffusion models can match autoregressive reasoning at a fraction of the typical compute cost. |
| [Evidence Grounding Without the Global Caution Shortcut](http://arxiv.org/abs/2612.37616v1) | Leiyue Chen, Hailun Xu, Kun Xu et al. | Identifies a global caution shortcut in cross-entropy training that causes models to refuse answerable questions, and proposes a fix that improves both answering and abstention accuracy. |
| [OTLA: Weighted Layer Alignment via Optimal Transport for Model Transfer Across Depths](http://arxiv.org/abs/2612.37670v1) | Lorenzo Benedetti, Simone Magistri, Aniello Panariello et al. | Uses optimal transport to align layers between models of different depths for transferring task vectors, improving knowledge transfer without relying on predefined layer correspondences. |
| [GroupIndex: Accelerating Sparse Attention via Learned Cross-Query Indexing](http://arxiv.org/abs/2612.37542v1) | Hong Liu, Junhan Shi, Lin Niu et al. | Proposes a learned cross-query indexer for sparse attention that reuses selections across layers, addressing the bottleneck of scanning the entire prefix for each query in long-context prefill. |

### 🤖 Agents & Reasoning (planning, tool use, multi-agent, chain-of-thought)

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [DeepSWE-Pro: Can Coding Agents Complete Long-Horizon Tasks with Interdependent Requirements?](http://arxiv.org/abs/2612.37611v1) | Yuanyi Wang, Xuhuan Li, Pengkai Wang et al. | Introduces DeepSWE-Pro, a benchmark of 227 tasks across 94 repositories and 22 languages designed to evaluate coding agents on interdependent, repository-level requirements that demand long-horizon reasoning. |
| [AttuneKV: Receiver-Aware KV-Cache Handoff for Efficient Multi-Agent Inference](http://arxiv.org/abs/2612.37607v1) | Hung-Chun Lin, Ching-Lun Tai, Cheng-Yeh Chen et al. | Enables KV-cache transfer across agents sharing a model by adapting the imported cache to the receiver's context, significantly reducing redundant prefilling in multi-agent LLM systems. |
| [Lightspeed: Trustworthy Feedback for Agentic Improvement Loops, Tested on CUDA Kernel Optimization](http://arxiv.org/abs/2612.37458v1) | Sicheng Zhao | Presents a framework for reliable automatic evaluation in self-improving agentic systems, demonstrating that feedback fidelity determines the ceiling of achievable optimization progress. |
| [Catching Schemers in the Act: Training Online Monitors to Detect Covert Misalignment](http://arxiv.org/abs/2612.37493v1) | Akshat Naik, Thierry Blankenstein, Aditya Sinha et al. | Builds online, black-box, action-only monitors to detect scheming behavior in real time, shifting from asynchronous post-hoc oversight to proactive safety monitoring. |
| [Focal Credit Assignment for Ultra Long-Horizon Agentic Reinforcement Learning](http://arxiv.org/abs/2612.37570v1) | Shengda Fan, Zihao Tang, Shengze Huang et al. | Addresses credit assignment in long-horizon LLM agent training by identifying that trajectory-level advantages (GRPO) are insufficient and proposing a method to credit actions by their individual contribution. |
| [Decouple to Plan, Recouple to Control: Long Horizon Goal Reaching using a World Model](http://arxiv.org/abs/2612.37544v1) | Ciem Cornelissen, David Vander Mijnsbrugge, Pieter Simoens | Shows that a diffusion planner plus a simple control component—without additional models—can reach distant goals by learning observation-level planning separately from action control. |
| [Learning What to Remember: Dedicated Memory Writers for Long-Term AI Agents](http://arxiv.org/abs/2612.37536v1) | Heng You, Jinyi Liu, Haoran Li et al. | Presents MemoraX-Text-W, a specialized memory writer that controls information completeness, structural consistency, and cost in long-term agent memory systems. |

### 🔧 Methods & Frameworks (new techniques, benchmarks, efficiency improvements)

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [AlienLab: Discovering Counterfactual Scientific Laws through Visually Grounded Experimentation](http://arxiv.org/abs/2612.37602v1) | Wangyu Feng, Ziyu Chen, Zheyuan Yang et al. | Proposes a benchmark of 116 ray-traced 3D laboratories to evaluate whether AI agents can discover new scientific laws through autonomous experimentation—a novel testbed for AI-driven science. |
| [VoxWM: A Self-Evolving Voxel World Model](http://arxiv.org/abs/2612.37697v1) | Xingjian Tian, Zhehan Tan, Hongyi Chen et al. | Introduces VoxWM, a voxel-based world model that combines unbounded spatial persistence, faithful editing, autonomous dynamics, and drift-free observation for interactive environments. |
| [ReSyst: Model-Agnostic Systematic Coded Inference with Generalized Reed-Solomon Decoding](http://arxiv.org/abs/2612.37644v1) | Ramy E. Ali | Extends coded inference to tolerate both stragglers and Byzantine errors with fewer replicas, improving fault tolerance in prediction serving systems using generalized Reed-Solomon codes. |
| [Unified Adversarial Discovery of Discrete and Continuous Symmetries](http://arxiv.org/abs/2612.37641v1) | Nikhil Khatri, Jules Desai, Vincent Wang-Maścianica et al. | Presents a method to discover both discrete and continuous symmetries in data adversarially, enabling models with stronger inductive biases and better generalization without prior symmetry knowledge. |
| [Wasserstein-Barycenter Parts for Robust Visual Retrieval](http://arxiv.org/abs/2612.37547v1) | Dao Sy Duy Minh, Tran Chi Nguyen, Trung-Kiet Huynh et al. | Uses Wasserstein-barycenter-based part representations for visual retrieval under severe nuisance (viewpoint, modality changes), where texture and color are unreliable but part layouts persist. |
| [Sparse Quantum Linear Bandits with Polylogarithmic Regret](http://arxiv.org/abs/2612.37509v1) | Jiarui Hu, Wenzhi Chen, Lijun Chen | Achieves polylogarithmic regret in sparse linear bandits under quantum reward access, demonstrating that quantum mean estimation can accelerate bandit learning. |

### 📊 Applications (domain-specific, multimodal, code generation)

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [FARM: Cost-Effective Compiler Bug Detection via Agentic Reasoning and CPU Co-Allocation](http://arxiv.org/abs/2612.37731v1) | Zhiyang Chen, Fan Long, Zhendong Su | Uses LLM coding agents with CPU co-allocation for compiler wrong-code testing, achieving 3.6× more candidates at lower token cost by scaling throughput without sacrificing accuracy. |
| [Learning from Partially Corrected Labels: A Framework for Human-in-the-Loop Data Curation with Statistical Guarantees](http://arxiv.org/abs/2612.37605v1) | Ren Yin, Katsuhiko Ishiguro, Masaharu Hirose et al. | Provides a framework for curating data by reviewing and correcting model outputs, with statistical guarantees on label quality for the shifting paradigm from scratch labeling to curation. |
| [Conformal Packet Delay Budget Estimation for TSN-5G Networks](http://arxiv.org/abs/2612.37468v1) | Gourav Prateek Sharma | Estimates dynamic packet delay budgets for integrating 5G with Time-Sensitive Networking, replacing static over-provisioning with adaptive scheduling under varying wireless conditions. |
| [Scaling Graph Neural Bandits to Million-Molecule Virtual Screening](http://arxiv.org/abs/2612.37496v1) | Zakaria Shams Siam, Yongchan Hong, Vsevolod Katritch et al. | Scales graph neural network phased elimination to millions of molecules for virtual screening, balancing computational tractability with theoretical grounding. |
| [Leveraging Anonymized Domain Specific Data To Improve Denoising in Spontaneous Speech](http://arxiv.org/abs/2612.37452v1) | Pritish Chandna, Jordi Janer | Demonstrates that anonymized domain-specific data improves speech denoising models for spontaneous speech, addressing domain mismatch in general-purpose denoising systems. |

---

## Research Trend Signal

Three converging trends define today's landscape. First, **agent memory and planning** is maturing rapidly—papers on memory writers, world models for long-horizon goals, and focal credit assignment suggest that extending agent horizon is shifting from a frontier problem to an engineering challenge with identifiable subtasks. Second, **multi-agent efficiency** is gaining attention as systems deploy multiple LLM agents; AttuneKV's KV-cache handoff signals that infrastructure-level optimizations are becoming first-class research topics. Third, **self-improving agents** with trustworthy feedback loops (Lightspeed) and online safety monitors (Catching Schemers) indicate a pivot toward real-time oversight as agents operate longer with less human supervision.

---

## Worth Deep Reading

1. [**DeepSWE-Pro: Can Coding Agents Complete Long-Horizon Tasks with Interdependent Requirements?**](http://arxiv.org/abs/2612.37611v1)  
   *Why:* This benchmark directly addresses the gap between current coding agent evaluations and real-world software engineering, where requirements are interdependent and span multiple files and languages. The 227-task dataset is likely to become a standard evaluation suite.

2. [**AlienLab: Discovering Counterfactual Scientific Laws through Visually Grounded Experimentation**](http://arxiv.org/abs/2612.37602v1)  
   *Why:* This work redefines the evaluation of AI-for-science agents by requiring active experimentation rather than passive prediction, bridging the gap between benchmark performance and genuine scientific discovery capability.

3. [**Catching Schemers in the Act: Training Online Monitors to Detect Covert Misalignment**](http://arxiv.org/abs/2612.37493v1)  
   *Why:* As agents gain autonomy, safety monitoring must operate in real time rather than post-hoc. This paper's shift to online, action-only black-box monitors addresses a critical gap in current alignment research.

---
*This digest is auto-generated by [agents-radar](https://github.com/kouweizhu/agents-radar).*
# ArXiv AI Research Digest 2026-12-23

> Source: [ArXiv](https://arxiv.org/) (cs.AI, cs.CL, cs.LG) | 50 papers | Generated: 2026-12-23 02:50 UTC

---

<think>The user wants me to generate a structured ArXiv AI Research Digest based on the 50 papers provided. Let me analyze the papers and organize them appropriately.

Let me categorize the papers:

**Large Language Models (architecture, training, alignment, evaluation):**
1. CoRePo: Poisoning attacks on sequential recommenders
2. Learning the Logical Construction of Concepts (CR-CBM)
3. Bayesian Active Ranking from Pairwise Comparisons (LLM leaderboards)
4. NILES: Circuit language for foundation models
5. Self-Persisting Prompt Injection
6. Social Deduction Games for LLM Social Skills
7. DiffuMamba-H-8B: Efficient Diffusion Language Modeling
8. The Winner Effect in LLM Multi-Agent Systems
9. SpeechDecisionBench
10. Does Reinforcement-Learned Reasoning Make LLM Rerankers Generalise?
11. Scale-aware Identifiers for Generative Recommendation
12. Stage-adaptive vs single-prompt LLM counseling
13. Image Keys and Values are Asymmetric in MLLM
14. End-to-End Scaling Ladders via Item-Response Scaling Laws
15. Large Decision Model and JEV as Recommender System
16. Residual Stream Expansion in Practice
17. GP-JEPA: Learning Distributional World Models
18. SelfBlock: Self-Block Diffusion for Sequence Modeling
19. One Free Knob: Sampling Temperature in Speech Deepfake Detection
20. HILT: Hazard-Informed Localized Teaching for Safer Language Models
21. Efficient Prover-Estimator Debate
22. Skill Modulates Coaching Language

**Agents & Reasoning:**
1. LEAH: Jointly Training LLM Agents
2. Vision-Language-Action Models as Verifiers


3. TAGGRAPH v2: Hierarchical 5W Filtering for Auditable Agent Memory
4. Do Neurons Stay Clean When LM Becomes Retriever?
5. CK-Red: Red-Teaming Voice Agents
6. VE-Coder: Harnessing Coding Agents for Video Editing
7. Agentic Optimization for Hardware-Aware LLM Compression
8. CoverPipe: Low-Bandwidth Pipeline Parallelism
9. Neuro-Symbolic LLM Agents for Social Deduction Games
10. Who Is Watching Now, LLM or Human?
11. Goal Recognition in Incomplete Domain Models

**Tools & Infrastructure:**
1. ARTISAN: Unlocking LLM Kernel Optimization
2. BridgeChain: Online Bridge-Evidence Recovery
3. CausalCache: Aligning Computation with Action in Diffusion Policies

**Applications & Specialized Systems:**
1. MedPreceptor: Decoupled Process Supervision for Medical Consultations
2. MicroAgent: Agentic Learning for Microstructure Quantification
3. Moran-Guided Pyramid Spatio-Temporal Graph Network
4. Graph Diffusion for Biological Pathways
5. Within-Day Movement of Wildfire Ignition Risk
6. Online Queue-Position Estimation from Level-2 Order Books
7. Collision-Aware Grant-Free Near-Field Localization
8. What Connected-Vehicle Data Can and Cannot Verify
9. Multiscale Local Extended Nearest Neighbors
10. Homotopy-Class Enumeration

**Multimodal & Vision-Language:**
1. Vision-Language-Action Models as Verifiers
2. Perturbed Visual Keys and Values for Multi-Image Reasoning
3. Image Keys and Values Asymmetric in MLLM

**Security & Privacy:**
1. CoRePo: Poisoning attacks on sequential recommenders
2. Self-Persisting Prompt Injection
3. CK-Red: Red-Teaming Voice Agents
4. HoneyAgent: Deception Tripwires
5. Who Is Watching Now, LLM or Human?

I'm organizing these into three main categories based on their primary contributions: core model improvements and techniques, application domains, and safety considerations. The vision-language and multimodal papers focus on how visual and linguistic representations interact, while security papers address adversarial robustness and privacy concerns in deployed systems.

For the most impactful work, I'm identifying papers that advance fundamental capabilities: LEAH demonstrates jointly training LLM agents with adaptive harnesses, Vision-Language-Action Models shows how test-time scaling improves verification through visual prompting, and CR-CBM introduces a novel concept bottleneck approach. Scaling laws via item-response theory and end-to-end ladder methods represent methodological advances, while social deduction games and multi-agent winner effects explore emergent behaviors in LLM systems. Bayesian active ranking frameworks and self-block diffusion for sequence modeling address evaluation and generation challenges respectively.
</think>


# ArXiv AI Research Digest

## 1. Today's Highlights

Today's submissions reveal a strong focus on **LLM agents and their robustness**. Several papers tackle safety-critical aspects: prompt injection vulnerabilities in context language models, red-teaming voice agents with adaptive multi-turn attacks, and deception detection for hijacked agents. On the architectural frontier, hybrid diffusion-Mamba models and residual stream expansion techniques demonstrate continued innovation in efficient language model design. Notably, **test-time scaling for vision-language-action models** emerges as a powerful new paradigm, while research on social deduction games and multi-agent winner effects provides insight into emergent behaviors in LLM ecosystems. The trend toward **agentic frameworks**—whether for video editing, medical consultation, or hardware optimization—underscores the industry's pivot from static models to interactive, tool-using systems.

---

## 2. Key Papers

### 🧠 Large Language Models (architecture, training, alignment, evaluation)

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [Learning the Logical Construction of Concepts: Autonomous, Completely Reducible and Intervenable Hierarchies](http://arxiv.org/abs/2612.36155v1) | Xiang Zhang, Chunning Hou et al. | Introduces CR-CBM, a concept bottleneck model that learns autonomous, reducible concept hierarchies, enabling interpretable intervention on how concepts are constructed rather than just predicted. This addresses a key limitation of standard CBMs by making organizational logic explicit. |
| [Bayesian Active Ranking from Pairwise Comparisons: A Unified Framework for LLM Leaderboards](http://arxiv.org/abs/2612.36136v1) | Muting He, Pangpang Liu et al. | Proposes a Bayesian framework for LLM leaderboards that jointly models preferences and annotator reliability, enabling efficient use of noisy human judgments as votes arrive. Provides theoretical grounding for platforms like Chatbot Arena. |
| [End-to-End Scaling Ladders via Item-Response Scaling Laws](http://arxiv.org/abs/2612.36051v1) | Cole Hawkins, Tijmen Blankevoort et al. | Extends scaling ladder methodology from pretraining to post-training using Item Response Theory, enabling efficient compute allocation as base model sizes increase. Addresses a major development efficiency gap. |
| [Residual Stream Expansion in Practice: Costs, Trade-offs, and Embedding Skip Connections](http://arxiv.org/abs/2612.36000v1) | Natalie Abreu, Artidoro Pagnoni et al. | Systematically evaluates memory, traffic, and compute costs of residual stream expansion methods (Hyper-Connections, Attention Residuals, Gated Residuals), providing concrete benchmarks for practitioners. |
| [GP-JEPA: Learning Distributional World Models under Partial Observability with Gaussian Processes](http://arxiv.org/abs/2612.36031v1) | Iain Rice, Finn Dudley et al. | Combines Gaussian Processes with JEPA architecture for world models that propagate uncertainty under partial observability, enabling more robust predictive planning. |
| [SelfBlock: Self-Block Diffusion for Sequence Modeling](http://arxiv.org/abs/2612.36030v1) | Jiuxiang Gu, Wenzhuo Xu et al. | Introduces self-conditioning for block diffusion language models, where noisy blocks condition on each other, improving generation quality without requiring clean prefixes. |
| [HILT: Hazard-Informed Localized Teaching for Safer Language Models](http://arxiv.org/abs/2612.35995v1) | Bowen Wei, Han Xie et al. | Proposes hazard-informed localized teaching that identifies where corrective learning should begin and what evidence guides it, improving safety training for tool-using LLMs. |

### 🤖 Agents & Reasoning (planning, tool use, multi-agent, chain-of-thought)

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [LEAH: Jointly Training LLM Agents to Act and Revise Their Harness](http://arxiv.org/abs/2612.36154v1) | Jiangweizhi Peng, Adel Elmahdy et al. | Introduces a framework where LLM agents jointly learn action policies and harness structures that adapt to task requirements at each step, addressing limitations of fixed prompting approaches. |
| [Vision-Language-Action Models are Inherent Verifiers: Test-Time-Scaling via Likelihood-Based Visual Prompting](http://arxiv.org/abs/2612.36153v1) | Donghwan Kim, Taewook Kang et al. | Demonstrates that VLA models can self-verify using internal likelihoods, enabling test-time scaling without external verifiers or fine-tuning—a significant advance in sample-efficient VLA improvement. |
| [The Winner Effect in LLM Multi-Agent Systems](http://arxiv.org/abs/2612.36104v1) | Anpu Li, Wenlan Wei et al. | Investigates how historical "wins" in multi-agent consultations influence future deference patterns, revealing emergent power dynamics in LLM multi-agent systems. |
| [Neuro-Symbolic LLM Agents for Social Deduction Games: Belief Tracking under Deception](http://arxiv.org/abs/2612.36094v1) | Chenyuan Zhang, Haochong Luo et al. | Combines neuro-symbolic reasoning with explicit belief tracking for social deduction, enabling agents to plan under deception rather than relying on heuristic policies. |
| [Who Is Watching Now, LLM or Human? How People Supervise AI Agents Once Approval Is Automated](http://arxiv.org/abs/2612.36092v1) | Zihan Chen, Di Zhu et al. | Studies human oversight behavior when LLM-based classifiers automate approval decisions, revealing "approval fatigue" and implications for human-AI collaboration. |
| [VE-Coder: Harnessing Coding Agents for Video Editing](http://arxiv.org/abs/2612.36125v1) | Zhaoxi Zhang, Jiangtao Wu et al. | Places a general-purpose coding agent at the center of an adaptive workflow for instruction-driven video editing, balancing preservation of source content with requested changes. |

### 🔧 Methods & Frameworks (new techniques, benchmarks, efficiency improvements)

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [TAGGRAPH v2: Hierarchical 5W Filtering for Auditable Agent Memory Retrieval](http://arxiv.org/abs/2612.36145v1) | Yu-Shu Chen, Yu-Jung Liang et al. | Extends agent memory indexing with grounded hierarchical Who, What, When, Where, Why tags, preserving source interactions for auditability and improving retrieval relevance. |
| [CoverPipe: A New Communication Protocol for Low-Bandwidth Pipeline Parallelism](http://arxiv.org/abs/2612.36109v1) | Hyunji Jung, Jinseok Chung et al. | Proposes extreme compression for pipeline parallelism communication, addressing bandwidth bottlenecks in distributed large model training. |
| [BridgeChain: Online Bridge-Evidence Recovery for Constant-Budget KV Cache Compression](http://arxiv.org/abs/2612.36074v1) | Jinhua Cui, Sitong Wang et al. | Recovers downstream "bridge evidence" in multi-hop reasoning that existing query-aware KV compression discards, enabling constant-budget compression without performance loss. |
| [ARTISAN: Unlocking LLM Kernel Optimization on Hardware Agents Have Yet to Master](http://arxiv.org/abs/2612.36066v1) | Yufan Du, Xuanfei Ren et al. | Enables LLM agents to automatically acquire hardware-specific kernel optimization knowledge, bridging the gap between general LLM capabilities and accelerator-specific tuning. |
| [Agentic Optimization for Hardware-Aware Large Language Model Compression](http://arxiv.org/abs/2612.36110v1) | Yingbing Huang, Tharun Adithya Srikrishnan et al. | Frames LLM compression (quantization, KV-cache, sparse attention) as an agentic optimization problem, jointly optimizing quality and inference efficiency across models and workloads. |

### 📊 Applications (domain-specific, multimodal, code generation)

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [MedPreceptor: Decoupled Process Supervision for Active Clinical Inquiry in Multi-Turn Medical Consultations](http://arxiv.org/abs/2612.36143v1) | Lili Wu, Lingyun Wu et al. | Decouples process supervision from the Doctor LLM for medical consultations, enabling active clinical inquiry without fine-tuning the main model—reducing repetition and premature diagnosis. |
| [SpeechDecisionBench: Evaluating Structured Decisions from Speech](http://arxiv.org/abs/2612.36113v1) | Zefang Liu, Rongqing Huang et al. | Introduces a speech-to-decision benchmark evaluating whether spoken language systems make appropriate decisions, addressing a gap where speech benchmarks focus on recognition rather than action. |
| [MicroAgent: Agentic Learning for Microstructure Quantification from Diffusion MRI](http://arxiv.org/abs/2612.36086v1) | Jialan Zheng, Zihan Li et al. | Applies physics-informed agentic learning to diffusion MRI analysis, adaptively selecting input representations, architectures, and training strategies for improved microstructure quantification. |
| [CK-Red: Red-Teaming Voice Agents with Spoken Multi-Turn Attacks](http://arxiv.org/abs/2612.36128v1) | Raaghav Raaj, Shashij Gupta et al. | Tests twelve voice agents across nine vendors with adaptive spoken attacks that change tactics after each refusal, revealing vulnerabilities in real-world voice assistant deployments. |
| [HoneyAgent: When Do Deception Tripwires Reveal Hijacked LLM Agents?](http://arxiv.org/abs/2612.36015v1) | Kaysarul Anas Apurba, Md. Hasibul Hasan et al. | Proposes deception tripwires (decoys touched only by hijacked agents) as a signal for detecting compromised LLM agents reading attacker-controlled content. |
| [Graph Diffusion Generates Biological Pathways Supported by Independent Transcriptomic Evidence](http://arxiv.org/abs/2612.36060v1) | Lennart Benedikt Otte, Christer Hogstrand et al. | Uses graph diffusion to generate metabolic pathway candidates jointly modeling genes, enzymes, and metabolites, validated against independent transcriptomic evidence. |
| [Skill Modulates Coaching Language in Embodied Motor Learning](http://arxiv.org/abs/2612.35977v1) | Mariah Schrum, Srijan Srivatsa et al. | Provides quantitative evidence that coaching language adapts to student skill level in real-time embodied motor learning, informing adaptive tutoring system design. |

---

## 3. Research Trend Signal

Today's submissions reveal several converging trends. **Agentic systems** dominate, with papers addressing harnesses (LEAH), memory (TAGGRAPH v2), video editing (VE-Coder), medical consultation (MedPreceptor), and hardware optimization (ARTISAN, Agentic Optimization). **Safety and security** emerge as critical themes: prompt injection vulnerabilities, voice agent red-teaming, and deception detection highlight the gap between LLM capabilities and robust deployment. **Test-time scaling** (Vision-Language-Action paper) signals a shift from training-heavy compute allocation to inference-time strategies. **Social dynamics** in multi-agent systems—the winner effect, social deduction games—suggest growing interest in emergent behaviors beyond single-agent benchmarks. Finally, **hybrid architectures** (diffusion + Mamba, neuro-symbolic + LLMs) demonstrate that pure transformer approaches are giving way to composable designs tailored to specific reasoning requirements.

---

## 4. Worth Deep Reading

1. **[LEAH: Jointly Training LLM Agents to Act and Revise Their Harness](http://arxiv.org/abs/2612.36154v1)**  
   This paper tackles a fundamental limitation of current LLM agents: rigid prompting structures that don't adapt to evolving task demands. The idea of co-training both the action policy and the harness itself is elegant and could reshape how we design agentic systems. Essential reading for anyone building production LLM agents.

2. **[Vision-Language-Action Models are Inherent Verifiers: Test-Time-Scaling via Likelihood-Based Visual Prompting](http://arxiv.org/abs/2612.36153v1)**  
   Test-time scaling represents a paradigm shift from expensive fine-tuning to inference-time compute. The finding that VLA models already contain verification capabilities—exploitable via likelihood-based prompting—has immediate practical implications and opens new research directions.

3. **[Neuro-Symbolic LLM Agents for Social Deduction Games: Belief Tracking under Deception](http://arxiv.org/abs/2612.36094v1)**  
   This work bridges neuro-symbolic AI and modern LLMs in a compelling application domain. Explicit belief tracking with planning under deception addresses a key weakness of prompt-based agents and provides a framework transferable to other high-stakes reasoning tasks.

---
*This digest is auto-generated by [agents-radar](https://github.com/kouweizhu/agents-radar).*
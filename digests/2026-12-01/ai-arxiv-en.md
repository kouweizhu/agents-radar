# ArXiv AI Research Digest 2026-12-01

> Source: [ArXiv](https://arxiv.org/) (cs.AI, cs.CL, cs.LG) | 50 papers | Generated: 2026-12-01 11:08 UTC

---

<think>The user wants me to generate a structured ArXiv AI Research Digest based on the 50 papers provided. Let me analyze the papers and organize them according to the requested format.

First, let me identify the key papers and themes:

**Theme 1: Large Language Models (architecture, training, alignment, evaluation)**
- Millie 2: Streaming 177B model on phones
- Train Once, Transfer Where? Better Alignment Does Not Mean Better Probe Transfer
- Prefix-LM: Prefix-Invariant Transformers for Width-Adaptive Progressive Inference
- ConceptBasis
- NoLBERT Calls It (financial forecasting)
- Can Small Language Models Be Fine-Tuned to Reliably Reason about Cardinal Directions?
- LLMs Leak Secrets Through Unrelated Outputs
- Are AI Watermarks Valid?
- Optimal Learning of Logical Semantics from Data
- Echo4DMesh (though this is more CV)

**Theme 2: Agents & Reasoning (planning, tool use, multi-agent, chain-of-thought)**
- EnvOpt: Closed-Loop Environment Optimization for Agent Post-Training
- Seen Is Set in Stone: Do LLM Agents Know When Not to Look?
- MExAS: Measuring Exhaustive Agentic Search
- T-Lens: Explainable Tool-Call Withholding Beyond Uncertainty
- The second half of harness design: from agents to Bots
- A Self-Hosted, Time-Budgeted Agent for Lean Proof Refactoring
- Reciprocal World Models: Mutual Refinement of Planning and Imagination

**Theme 3: Methods & Frameworks (new techniques, benchmarks, efficiency improvements)**
- SelfGuard: Self-Supervised Deviation Modeling for Multi-Modal Jailbreak Detection
- When and Why Muon Wins: A Complexity-Theoretic Separation from SGD
- FlowSplat: Global Gaussian Allocation for Sparse-View Reconstruction


- Scaling Mixture-of-Experts Image Generators
- Fast to Start, Slow to Finish: Revisiting Position-Independent Caching for Reasoning Models
- Scaling Up Nonlinear Constraint Enforcement in Neural Networks
- Tensor network structured neural networks
- Debiasing Sketched Ridge Regression
- In Search of Machine Normativity
- FLAME: Federated Laplace-Aligned Mixture of Experts

**Theme 4: Applications (domain-specific, multimodal, code generation)**
- RoboPSer: Reliable and Diverse Robotic Pen Spinning
- Perception Before Simulation: Sketch-Based Generation of Multibody Simulation
- Shrink by the Tail, Cap by the Mean: Per-Crop Dosing for Few-Shot Denoiser Adaptation
- Dahlia: An MLLM-Based Metric for Fine-Grained Text-Audio Alignment
- FormalGen: Agentic formalization and verification of physical mechanisms
- Priced, not passed: accounting agents
- ASAP: Arbitrary-Step Safe Planning
- Terrain-Grounded Imagination
- Nothing Is Harder Than Nothing: Absence Conventions in Stateful Tool Use
- Navigation Code World Model
- Echo4DMesh: Temporally Consistent 4D Cardiac Mesh Reconstruction
- ABD-TDA:Attention-Based Deep and Topological Feature Fusion
- From Knowing to Judging Temporal Relations in Video LLM-as-a-Judge
- Which Configuration Can Do the Job? Certified Capability Prediction for Modular Robots
- Taking Autoencoder Communications to Link Layer
- Hodge Spectral Concentration in Simplicial Complex Neural Networks
- The Emergence of Action Spaces in Reinforcement Learning
- Computational Complexity of Data-Driven Configuration
- QFrBLiMa: Quebec French Benchmark
- Intrinsic timescale placement shapes temporal computation
- Sampler Replay: Train The Sampler Not The Trainer
- Security Fix Dynamics
- Estimating the agent actions that no log recorded

Now identifying the most significant papers across all categories. Millie 2 demonstrates a 177B parameter model achieving million-token context on mobile devices, while Muon optimization presents a theoretical framework for understanding when this approach outperforms standard stochastic gradient descent. SelfGuard offers a self-supervised approach to detecting jailbreak attempts across multiple modalities. EnvOpt addresses the challenge of maintaining coherent agent-environment interactions during post-training phases. FormalGen represents a shift toward agentic formalization and verification of physical systems. Echo4DMesh introduces temporally consistent cardiac mesh reconstruction from sparse echocardiographic data. The FLAME framework applies federated learning with Laplace-aligned mixture-of-experts to enable personalized fine-tuning of large language models. Reciprocal World Models advance the integration of planning with imaginative capabilities.

Additional notable work includes SelfGuard's self-supervised deviation detection for identifying multi-modal jailbreak attacks, Millie 2's demonstration of streaming a 177B parameter language model across million-token contexts on mobile hardware, and research on LLMs leaking sensitive information through unintended output channels. Efficient optimization methods like Muon and position-independent caching show promise for improving model performance and inference speed. The emergence of action spaces and federated mixture-of-experts approaches represent significant methodological advances in reinforcement learning and distributed model training respectively.

Further developments include agentic formalization and verification of physical systems through FormalGen, federated learning with FLAME for personalized model adaptation, and exploration of agent design patterns from task-oriented agents to more autonomous bots. Methods for managing tool invocation, measuring agent capabilities, and analyzing computational complexity of configuration selection round out the framework-level innovations. Medical imaging applications like cardiac mesh reconstruction and histopathological cancer classification demonstrate practical impact in healthcare domains.
</think>


# ArXiv AI Research Digest

**Date:** 2026-12-01 | **Categories:** cs.AI, cs.CL, cs.LG

---

## 1. Today's Highlights

Today's ArXiv submissions reveal strong momentum in three interconnected directions. First, **mobile AI deployment** reaches a milestone with Millie 2 demonstrating a 177B parameter model running at million-token context on phones—pushing the boundary of what edge devices can handle. Second, **security and trust** remains paramount: SelfGuard addresses multi-modal jailbreak detection, while new work on LLM secret leakage and watermarking validity exposes vulnerabilities in privacy defenses. Third, **agent architecture** is evolving beyond task-specific agents toward persistent Bots that accumulate experience and collaborate across workflows—a shift with significant implications for human-AI interaction patterns.

---

## 2. Key Papers

### 🧠 Large Language Models

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [Millie 2: Streaming a 177-Billion-Parameter Language Model on Phones at Million-Token Context](http://arxiv.org/abs/2611.41874v1) | Ben Krause et al. | Demonstrates a 177B parameter LLM with million-token context running on iPhone 18 Pro at 9.9–14.1 tokens/s, enabling unprecedented mobile capability. This work bridges the gap between cloud-only large models and edge deployment, with implications for privacy-sensitive applications. |
| [When and Why Muon Wins: A Complexity-Theoretic Separation from SGD](http://arxiv.org/abs/2611.41906v1) | Hongyi Tao et al. | Provides theoretical justification for Muon optimizer's empirical success over SGD in LLM pretraining under specific complexity conditions. Establishes a principled foundation for choosing optimizers beyond empirical benchmarks. |
| [LLMs Leak Secrets Through Unrelated Outputs](http://arxiv.org/abs/2611.41785v1) | Kayshav Bhardwaj et al. | Reveals that confidential context influences token probability distributions on unrequested tasks, creating inference-time statistical channels for privacy leakage. Exposes fundamental assumptions in LLM privacy defenses as insufficient. |
| [Are AI Watermarks Valid?](http://arxiv.org/abs/2611.41706v1) | Nghi Dao et al. | Systematically evaluates watermarking schemes and finds they frequently fail to achieve advertised false-positive rate controls. Provides rigorous testing framework and exposes gaps between theoretical guarantees and practical performance. |
| [Train Once, Transfer Where? Better Alignment Does Not Mean Better Probe Transfer](http://arxiv.org/abs/2611.41870v1) | Engin Deniz Alpman et al. | Demonstrates that linear probes trained on one LLM often fail to transfer to others, challenging assumptions about universal representations across model families. Findings suggest alignment quality does not guarantee probe portability. |

### 🤖 Agents & Reasoning

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [EnvOpt: Closed-Loop Environment Optimization for Agent Post-Training](http://arxiv.org/abs/2611.41901v1) | Zisu Huang et al. | Introduces data-centric recursive self-improvement for tool-using agents via executable environment optimization. Addresses the challenge of maintaining coherent data loops when agents evolve through interaction. |
| [The second half of harness design: from agents to Bots](http://arxiv.org/abs/2611.41723v1) | Zehua Zeng et al. | Proposes shifting from task-oriented agents to persistent Bots capable of accumulating experience, adjusting goals, and building long-term human collaborations. Articulates architectural implications for next-generation AI systems. |
| [A Self-Hosted, Time-Budgeted Agent for Lean Proof Refactoring with an Open-Weight Model](http://arxiv.org/abs/2611.41820v1) | Ke Zhang et al. | Describes an open-weight LLM agent for formal theorem proving and proof refactoring in Lean 4, applicable without proof-specific prompting. Demonstrates practical automated formal verification using general-purpose models. |
| [Seen Is Set in Stone: Do LLM Agents Know When Not to Look?](http://arxiv.org/abs/2611.41883v1) | Donghua Zhang et al. | Tests whether agents recognize when observation fails, using a time-travel testbed where reading records persists but options may disappear. Exposes limitations in agent awareness of information reliability. |

### 🔧 Methods & Frameworks

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [SelfGuard: Self-Supervised Deviation Modeling for Multi-Modal Jailbreak Detection](http://arxiv.org/abs/2611.41910v1) | Chenchen Jing et al. | Proposes self-supervised detection of cross-modal jailbreak attacks on MLLMs using deviation modeling from normal behavior patterns. Addresses scarcity of harmful training data through novel self-supervised approach. |
| [Fast to Start, Slow to Finish: Revisiting Position-Independent Caching for Reasoning Models](http://arxiv.org/abs/2611.41720v1) | Shuxiao Xie et al. | Introduces position-independent caching (PIC) that enables KV cache reuse across varying chunk orders, cutting first-token latency significantly for reasoning models with common prompt structures. |
| [FLAME: Federated Laplace-Aligned Mixture of Experts for Personalized LLM Fine-Tuning](http://arxiv.org/abs/2611.41732v1) | Haotian Xiang et al. | Combines federated learning with mixture-of-experts and Laplace-aligned uncertainty estimation for personalized LLM adaptation under data heterogeneity. Addresses both performance and reliability in privacy-preserving fine-tuning. |
| [Prefix-LM: Prefix-Invariant Transformers for Width-Adaptive Progressive Inference](http://arxiv.org/abs/2611.41819v1) | Riccardo Zaccone et al. | Enables variable compute allocation during autoregressive generation based on token difficulty, improving efficiency without sacrificing quality. Represents progress toward adaptive inference in production LLMs. |
| [Scaling Mixture-of-Experts Image Generators with Better Representations](http://arxiv.org/abs/2611.41781v1) | Junchen Liu et al. | Adapts sparse MoE architectures from language to visual generation, where token-level expert routing traditionally fails. Proposes better representation schemes enabling efficient scaling of image generators. |

### 📊 Applications

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [FormalGen: Agentic formalization and verification of physical mechanisms for compositional design](http://arxiv.org/abs/2611.41809v1) | Lee Marom et al. | Enables AI-driven formal mathematical reasoning in physical sciences, composing and verifying representations of physical reality. Extends AI reasoning paradigms from open-ended to formal domains. |
| [Echo4DMesh: Temporally Consistent 4D Cardiac Mesh Reconstruction from Sparse Echocardiography](http://arxiv.org/abs/2611.41753v1) | Yanan Liu et al. | Couples patient-specific geometry estimation with temporally consistent mesh generation from sparse echo data using conditional SDFs and shape priors. Advances cardiac imaging for diagnosis and planning. |
| [Perception Before Simulation: Sketch-Based Generation of Multibody Simulation Code With Vision Language Models](http://arxiv.org/abs/2611.41871v1) | Tobias Möltner et al. | Uses VLMs to generate multibody simulation models from mechanical sketches rather than verbose text, reducing description complexity and errors in complex system modeling. |
| [Dahlia: An MLLM-Based Metric for Fine-Grained Text-Audio Alignment in Text-to-Audio Generation](http://arxiv.org/abs/2611.41822v1) | Shuitsu Koyama et al. | Introduces MLLM-based evaluation metric for fine-grained semantic alignment in text-to-audio generation, addressing limitations of embedding-similarity approaches like CLAPScore. |

---

## 3. Research Trend Signal

Today's submissions signal several emerging directions. **Edge intelligence** is accelerating with mobile LLM deployment now reaching 177B parameters—a trajectory suggesting cloud-optional AI within reach. **Agent persistence** marks a conceptual shift: moving from stateless task executors to Bots with memory, goal adaptation, and cross-task relationships fundamentally changes deployment architectures. **Security research** is maturing beyond attack taxonomies toward systematic evaluation—watermark validity testing and secret leakage quantification establish rigor benchmarks for defenses. **Multi-modal reasoning** increasingly addresses cross-modal jailbreaks and sketch-to-simulation generation, reflecting real-world deployment complexity. Finally, **formal AI** emerges as a distinct direction with FormalGen applying agentic reasoning to mathematical verification of physical systems—a promising bridge between neural and symbolic approaches.

---

## 4. Worth Deep Reading

1. **[Millie 2: Streaming a 177-Billion-Parameter Language Model on Phones at Million-Token Context](http://arxiv.org/abs/2611.41874v1)** — This work represents a watershed moment for edge AI. Understanding the compression, attention, and memory management techniques that enable 177B parameters on 12GB RAM will inform future mobile deployment strategies and reshape assumptions about where AI can operate.

2. **[LLMs Leak Secrets Through Unrelated Outputs](http://arxiv.org/abs/2611.41785v1)** — This paper exposes a fundamental vulnerability in LLM privacy assumptions that extends beyond obvious content repetition. The statistical channel analysis provides both theoretical insight and practical implications for any deployment involving sensitive context.

3. **[FormalGen: Agentic formalization and verification of physical mechanisms for compositional design](http://arxiv.org/abs/2611.41809v1)** — The transition from open-ended to formal reasoning in AI mirrors a broader maturation trajectory. This work demonstrates how agentic AI can contribute to scientific discovery by constructing and verifying physical representations—a direction with significant long-term implications.

---
*This digest is auto-generated by [agents-radar](https://github.com/kouweizhu/agents-radar).*
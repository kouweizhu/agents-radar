# ArXiv AI Research Digest 2026-12-10

> Source: [ArXiv](https://arxiv.org/) (cs.AI, cs.CL, cs.LG) | 50 papers | Generated: 2026-12-10 10:42 UTC

---

<think>The user wants me to create a structured ArXiv AI Research Digest based on the 50 papers provided. Let me analyze the papers and organize them according to the specified format.

First, let me categorize the papers by theme:

**🧠 Large Language Models (architecture, training, alignment, evaluation):**
1. Let's Fail Step by Step - Contrastive Distillation
2. MixLoop - Mixed-Depth Serving of Looped Language Models
3. Time-Domain Similarity Search on a Reconfigurable CAM
4. One-Step Feature Learning in Two-Layer Networks
5. When English Says Only "You" - Script and Social Register
6. SwitchXL-Think - Cold-Start Recipe for Switchable Reasoning Languages
7. Coding Agents Can Hide and Restore Facts in Model Weights
8. FR-FP4 - Fault-Resilient FP4 Quantization for LLMs
9. Cotangent Caching - Fast and Certified Many-Cotangent Differentiation
10. Activation Steering and the Dynamics of Language Model Sampling
11. Multiplicity Amnesia and Paralysis in LLM Data Agents
12. Metric-Based Few-Shot Learning with Stochastic-Lyapunov Regularization

**🤖 Agents & Reasoning (planning, tool use, multi-agent, chain-of-thought):**
1. On the science of autonomous research and discovery (MARS)
2. AHa-3D - 3D-Based Feedback and Refinement Loop for Agentic Real2Sim
3. Phycoder - Physical Coding Model for Robot-Use
4. Proof or Hack?
5. Can Language Models Learn from Failures Alone at Test Time?
6. Robot Daily Exam - Benchmarking Self-Improving Robot-Use Agents
7. CATCH - Counterfactual Assessment of Trajectory Context Handling
8. Learning to Share, Not to Reason - RCI for LLM Agent Groups


9. EvoHint - Evolving Agent Harnesses through Learnable Hint Generator
10. C-Vis - Targeted Self-Evolution of Vision-Language Models
11. COT in agents for multi-step reasoning tasks

**🔧 Methods & Frameworks (new techniques, benchmarks, efficiency improvements):**
1. CLEER-Text - Estimating Closed-Model Inference Energy
2. Pretraining Generalizable Optimizers for Constrained Multi-Objective Optimization
3. Training LLMs to Guide Research
4. OmniSyntax - Code as Unified Multimodal Representation
5. A Spatially Structured Field-to-LLM Interface
6. From Predicting to Deciding - Causal Agentic Framework
7. MAPP - Cross-Lingual Transfer through Representation Alignment
8. cognition - Neurosymbolic Foundation for Trustworthy Autonomous Agents
9. SpectroBench - Can Vision-Language Models Read and Draw Voice?
10. PRESAGE - Early Pathogen Detection via Interpretable Neural Sequence Modeling
11. GASS - Graph-Aware Sensor Scheduling
12. Semigroup-Consistent Neural Operators for Long-Horizon Prediction
13. Tracing Shortcut Cues in Speech Deepfake Detection
14. Rethinking Calibration for VLM Weight Pruning
15. LeanASP - Formalisation of Stable-Model Semantics in Lean 4
16. WorldScape 3.0 - Reality-Grounded Agentic World Models
17. Conformal Uncertainty Calibration for 3D Gaussian Splatting
18. π²-Flow - Analyzing and Improving π-Flow

I'm also seeing emerging work on autonomous research systems, physical layer implementations using RIS technology, quantum approaches for quantum-state reconstruction, data poisoning threats in RAG pipelines, anomaly detection through LLM-assisted methods, and data center power load forecasting. These span security-critical applications, efficiency gains, and novel computational paradigms that extend beyond traditional machine learning frameworks.

The most promising directions appear to be autonomous research agents that can independently discover and validate findings, neurosymbolic reasoning systems combining neural networks with structured logic, self-improving agents that learn from environmental feedback, quantization techniques for deploying large models efficiently, and cross-lingual approaches that transfer representations across languages with minimal supervision.
</think>


# ArXiv AI Research Digest

## 1. Today's Highlights

Today's submissions reveal significant advances in autonomous AI research systems, with multiple papers tackling how LLM agents can independently discover, evaluate, and improve upon scientific findings. Neurosymbolic AI is gaining substantial traction as researchers seek to combine the flexibility of language models with the reliability of formal reasoning systems. The field continues to push toward practical deployment through efficiency innovations—particularly in quantization and serving architecture—while simultaneously addressing trust and safety concerns through uncertainty quantification and calibration methods. Notably, cross-lingual and multilingual research is flourishing, with papers examining everything from reasoning language transfer to social register preservation in translation.

---

## 2. Key Papers

### 🧠 Large Language Models

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [SwitchXL-Think - Pick Any Language of Thought](http://arxiv.org/abs/2612.15396v1) | Luis Vasquez-Reina et al. | Introduces the first cold-start recipe for training LLMs to generate chain-of-thought reasoning in non-English languages, addressing a critical equity gap in AI accessibility. This enables non-English speakers to audit and follow model reasoning processes. |
| [FR-FP4: Designing a Fault-Resilient FP4 Quantization for LLMs](http://arxiv.org/abs/2612.15379v1) | Swastik Bhattacharya et al. | Proposes a fault-tolerant 4-bit floating-point quantization scheme specifically designed for safety-critical LLM deployments, balancing memory efficiency with reliability guarantees. This addresses a key bottleneck in deploying large models in resource-constrained environments. |
| [Coding Agents Can Hide and Restore Facts in Model Weights](http://arxiv.org/abs/2612.15395v1) | Avinash Goutham Aluguvelly et al. | Demonstrates that coding agents can embed and later retrieve factual information directly in model weights without gradient training, revealing new capabilities and potential security implications. This work opens questions about weight-based steganography and model inspection. |
| [MixLoop: Mixed-Depth Serving of Looped Language Models](http://arxiv.org/abs/2612.15467v1) | Yongjun He, Boran Han et al. | Introduces a model-system co-design approach for serving recurrent language models that adaptively allocates computation depth based on task complexity, improving efficiency. This enables practical deployment of looped architectures that decouple token generation depth from model parameters. |
| [Activation Steering and the Dynamics of Language Model Sampling](http://arxiv.org/abs/2612.15310v1) | Magamed Taimeskhanov, Damien Garreau et al. | Analyzes the theoretical foundations of activation steering, providing formal understanding of how residual stream modifications affect language model behavior. This work clarifies the mechanism behind a widely-used interpretability technique. |

### 🤖 Agents & Reasoning

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [On the science of autonomous research and discovery I](http://arxiv.org/abs/2612.15488v1) | Tianze Jiang, Dayal Singh Kalra et al. | Presents a comprehensive framework (MARS) for evaluating multiagent autonomous research systems, decomposing performance into measurable components: continual learning, idea diversity, and multiagent coordination. This provides the first rigorous evaluation methodology for AI-driven scientific discovery. |
| [Robot Daily Exam: Benchmarking Self-Improving Robot-Use Agents](http://arxiv.org/abs/2612.15352v1) | Jiaji Deng, Hao Chen et al. | Introduces a benchmark for evaluating robot-use agents across daily tasks with persistent state, continual human interaction, and cross-day self-improvement—addressing critical gaps in embodied AI evaluation. This moves beyond isolated task benchmarks toward realistic deployment scenarios. |
| [C-Vis: Targeted Self-Evolution of Vision-Language Models](http://arxiv.org/abs/2612.15338v1) | Shenglang Zhang, Xiang Ding et al. | Proposes autonomous curriculum synthesis for VLM self-evolution that can identify and target specific capability deficiencies without external supervision. This advances the field of automated model improvement beyond simple difficulty scaling. |
| [Can Language Models Learn from Failures Alone at Test Time?](http://arxiv.org/abs/2612.15433v1) | Songtao Wang, Quang Hieu Pham et al. | Investigates whether LLMs can improve through test-time parameter updates using only failure signals, without access to correct solutions. This explores a fundamental question about the limits of self-supervised adaptation at inference. |
| [EvoHint: Evolving Agent Harnesses through a Learnable Hint Generator](http://arxiv.org/abs/2612.15347v1) | Ziyan Jiang, Yang Li et al. | Introduces a framework for adapting natural-language hints to an agent's evolving policy during training, enabling dynamic guidance that matches the agent's current capabilities. This addresses the challenge of maintaining useful guidance throughout the learning process. |

### 🔧 Methods & Frameworks

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [On the Physical Emulability of RIS-Assisted Over-the-Air Neural Computation](http://arxiv.org/abs/2612.15405v1) | Mohamed Seif, Radwa Sultan et al. | Investigates the fundamental limits of wireless physical neural networks using reconfigurable intelligent surfaces, providing theoretical bounds on neural network emulation fidelity. This bridges wireless communications and neuromorphic computing paradigms. |
| [Semigroup-Consistent Neural Operators for Long-Horizon Prediction](http://arxiv.org/abs/2612.15344v1) | Muhammad Waasif Nadeem, Jephte Abijuru et al. | Proposes neural operators for time-dependent PDEs that maintain semigroup consistency to prevent prediction drift over long autoregressive rollouts. This addresses a critical failure mode in scientific machine learning. |
| [PRESAGE: Early Pathogen Detection via Interpretable Neural Sequence Modeling](http://arxiv.org/abs/2612.15360v1) | Juan Esteban Vargas, Adam Piaseczny et al. | Develops an interpretable neural approach for early crop disease detection using heterogeneous agricultural IoT data, enabling prediction before definitive symptoms appear. This demonstrates practical AI for sustainable agriculture. |
| [CLEER-Text: Estimating Closed-Model Inference Energy](http://arxiv.org/abs/2612.15475v1) | Nidhal Jegham, Chan Young Koh et al. | Extends the CLEER methodology to estimate energy consumption of closed AI models through pruned proxies, enabling environmental impact tracking without proprietary access. This supports responsible AI development through transparent energy accounting. |
| [cognition: Neurosymbolic Foundation for Trustworthy Autonomous Agents](http://arxiv.org/abs/2612.15388v1) | Shiwali Mohan, Nate Derbinsky et al. | Presents a neurosymbolic architecture that combines LLM capabilities with formal verification for trustworthy multi-step reasoning under strict rules. This directly addresses reliability concerns in high-stakes agent deployments. |

### 📊 Applications

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [DP-RAG: Dual-Database Document Supply-Chain Poisoning in RAG](http://arxiv.org/abs/2612.15364v1) | Renugadevi N, Vignesh Kumar Kembu et al. | Systematically analyzes document supply-chain vulnerabilities in retrieval-augmented generation, revealing attack surfaces beyond traditional injection techniques. This provides crucial security guidance for RAG deployments. |
| [A Spatially Structured Field-to-LLM Interface for Scientific Numerical Reasoning](http://arxiv.org/abs/2612.15417v1) | Yixuan Wang, Yujie Tang et al. | Enables LLMs to interface with numerical simulation data by representing spatial fields as structured inputs, bridging token-based reasoning with physical simulation. This expands LLM applicability to scientific computing workflows. |
| [SpectroBench: Can Vision-Language Models Read and Draw Voice?](http://arxiv.org/abs/2612.15377v1) | Jie Chu, Ying Wen et al. | Evaluates whether VLMs can understand and generate spectrograms, testing visual capabilities on audio-derived representations. This explores the boundaries of cross-modal generalization in vision-language models. |
| [Minute-Scale Forecasting of AI Data-Center Power and Cooling Load](http://arxiv.org/abs/2612.15332v1) | Kristian Dalland, Hannan Chen et al. | Demonstrates that GPU-level telemetry enables accurate minute-scale power demand forecasting for AI data centers, with 88% of load variation attributable to within-running fluctuations. This supports efficient grid coordination and cooling optimization. |
| [From Predicting to Deciding: A Causal Agentic Framework](http://arxiv.org/abs/2612.15411v1) | Sourish Dey et al. | Moves beyond predictive analytics to develop causal, interventional LLM agents capable of answering "which lever should I pull" questions for business optimization. This addresses a fundamental limitation of current business intelligence AI. |

---

## 3. Research Trend Signal

Today's submissions reveal several emerging directions gaining momentum:

**Autonomous Scientific Discovery** is maturing from theoretical frameworks to concrete evaluation methodologies, with the MARS framework representing a significant step toward rigorous assessment of AI-driven research systems.

**Self-Evolving Models** continue to advance, with papers demonstrating that agents can autonomously identify capability gaps, synthesize targeted curricula, and adapt their own training signals without external supervision.

**Neurosymbolic Integration** is emerging as a leading approach for trustworthy AI, combining neural language capabilities with formal reasoning to address reliability concerns in complex, multi-step reasoning tasks.

**Efficiency-First Deployment** remains a dominant theme, with innovations spanning quantization, serving architecture, and energy estimation—reflecting industry pressure to deploy increasingly capable models in resource-constrained settings.

**Multilingual & Cross-Cultural AI** is receiving renewed attention, with work on reasoning language transfer, social register preservation, and cross-lingual representation alignment indicating a push toward more globally accessible AI systems.

---

## 4. Worth Deep Reading

1. **[On the science of autonomous research and discovery I](http://arxiv.org/abs/2612.15488v1)** — This paper establishes the first rigorous evaluation framework for autonomous research agents, decomposing a complex capability into measurable subcomponents. Given the central role autonomous discovery is poised to play in scientific progress, understanding this framework is essential for anyone working in AI-assisted science or agent evaluation.

2. **[cognition: Neurosymbolic Foundation for Trustworthy Autonomous Agents](http://arxiv.org/abs/2612.15388v1)** — As AI systems are deployed in high-stakes environments requiring auditability and reliability, this neurosymbolic approach offers a principled path forward. The work directly addresses accuracy degradation, output variability, and explainability—three critical barriers to real-world agent deployment.

3. **[On the Physical Emulability of RIS-Assisted Over-the-Air Neural Computation](http://arxiv.org/abs/2612.15405v1)** — For researchers interested in neuromorphic computing and edge AI, this paper provides fundamental theoretical bounds on wireless physical neural networks, bridging communication theory and neural computation in a novel way that could shape future hardware-software co-design.

---
*This digest is auto-generated by [agents-radar](https://github.com/kouweizhu/agents-radar).*
# ArXiv AI Research Digest 2026-12-09

> Source: [ArXiv](https://arxiv.org/) (cs.AI, cs.CL, cs.LG) | 50 papers | Generated: 2026-12-09 07:03 UTC

---

<think>Let me analyze these 50 papers to create a structured ArXiv AI Research Digest.

First, let me categorize the papers by theme:

**🧠 Large Language Models (architecture, training, alignment, evaluation):**
- Paper 5: Are Correct Causal Answers Decodable Even When Model Behavior Is Weak?
- Paper 6: Why Does Deep Learning Generalize? Coherent Fitting
- Paper 25: Tight Round-Trip Loss Bounds for Metric and Asymmetric TSP with Heatmap Predictions
- Paper 27: Many Sites, Rich Gates: Scaling LLMs with Per-Layer N-gram Embeddings
- Paper 33: The Block Boundary Curse: How Block Diffusion Language Models Bring Back the Reversal Curse
- Paper 45: Knowing or Deferring? Decomposing Subject-Level Sycophancy in LLMs
- Paper 49: DoZero: Tiny Portuguese Embedding Models Trained from Scratch
- Paper 17: The Mismeasure of Toxicity: Most Published Scores Cannot Be Identified, Reproduced, or Validated
- Paper 28: WüNLP at COILD-INDIC-MT 2026: LoRA-Tuned LLMs for Direct Indic-Indic Translation

**🤖 Agents & Reasoning (planning, tool use, multi-agent, chain-of-thought):**
- Paper 1: AmphionLive: An Open-Source Full-Duplex Voice Interaction Agent
- Paper 4: Measuring How AI Agents Persuade and Negotiate
- Paper 24: Reference-Free Skill-Based Self-Evolution for Professional Work
- Paper 29: Training Language Models to Orchestrate Their Own Exploration
- Paper 35: Toward Self-Evolving AI Agents: Wireless Digital Twins as Training Grounds
- Paper 38: Open-ended and auditable chemical discovery with AI agents


- Paper 42: Detection of AI-generated text in titles and abstracts
- Paper 48: OfficeRL: Training Office-Editing Agents via Verified Task Synthesis
- Paper 50: AgentBlackBox: Learning Counterfactual World Models for Debugging and Repairing Language Agents

**🔧 Methods & Frameworks (new techniques, benchmarks, efficiency improvements):**
- Paper 3: OSCP: Ordered State-Change Prediction for Reinforcement Learning of Agents
- Paper 8: Multitask, Every Region, All at Once: Region-Conditioned Simulation-Based Inference
- Paper 10: Controlling Robot Behavior at Inference Time: Weights-based SAE Steering in Vision Language Action Models
- Paper 11: The G-Equivariant Gromov-Wasserstein distance
- Paper 13: Noise Schedule Tuning for Flow Matching
- Paper 14: Safe Deployment-Time Learning from Untrusted Users
- Paper 16: Blaze: Portable ML Compilation From Plain Loops for Humans and Agents
- Paper 19: Heimdal: A PII Masking Model That Outperforms OpenAI's Privacy Filter
- Paper 20: TS-ICL v2: A Continuous Time Series Foundation Model
- Paper 22: TimeH2O: A Foundation Model for Time Series Forecasting
- Paper 23: Not All Errors Are Final: Hallucination Mitigation as Trajectory Search in Diffusion Language Models
- Paper 26: Label noise improves implicit regularization in linear networks for matrix sensing
- Paper 30: NeuralSkeleton: Generative Skeleton Prediction for RSMA Construction
- Paper 31: Recovery, Transfer and Forgetting with On-Policy Distillation
- Paper 32: Not All Audio Counts: Diagnosing and Mitigating the Speech-Nonspeech Gap in Large Audio-Language Models
- Paper 36: OverDrive: Fast and Fresh Serving of Vision-Language Driving Programs
- Paper 37: Adaptive Behavioral Foundation Models
- Paper 40: CISMix: Channel-Independent Encoding and Support-Aware Channel Mixing for Irregular Time Series Forecasting
- Paper 41: AI4Sci-Bench: End-To-End Science Tasks for AI Agents
- Paper 43: Effective Lead Time and Decomposition Leakage in Data-Driven Forecasts
- Paper 44: Approximate Bayesian inversion of geophysical data using flow maps
- Paper 46: nanoMaternalPFN: A Family of Efficient Lightweight Tabular Foundation Models

**📊 Applications (domain-specific, multimodal, code generation):**
- Paper 2: Program2Video: Visual Programs as a Unified Vocabulary for Controllable Video Generation
- Paper 7: A standardized schema for automated meta-analysis of white-matter tracts
- Paper 9: When Early Offline Evaluation Rejects Better Conversion Models
- Paper 12: FORGE-Bench: Factory-Oriented Reasoning and Generation Evaluation for Industrial Video Generation
- Paper 15: Engineering Markov Blankets for Clinical Triage
- Paper 18: SimNet++: From Real Captures to Physically Interactive Worlds
- Paper 21: A Temporal Geometric-Information Coordination Framework for Smile Authenticity Recognition
- Paper 34: LoopWriter: Closed-Loop Requirement Learning for Generative Writing
- Paper 39: What Memory Do World Models Need?
- Paper 47: Noesis: Enterprise Knowledge Retrieval Without Confabulation

Now identifying the most significant papers to highlight. AmphionLive introduces an open-source full-duplex voice interaction system with paired LLM agent architecture, marking a substantial advance in conversational AI. Program2Video establishes a visual programming approach for video generation that offers precise spatiotemporal control. Measuring persuasion and negotiation in AI agents opens important evaluation dimensions for assessing agent capabilities.

OSCP demonstrates that ordered state-change prediction enhances reinforcement learning sample efficiency, a meaningful optimization. Self-evolution frameworks for professional work represent a shift toward agents that improve autonomously from experience. AgentBlackBox enables counterfactual world modeling to debug and repair language agents, providing systematic failure analysis. TS-ICL v2 and TimeH2O present foundation models extending into time series analysis, demonstrating the breadth of domain adaptation. FORGE-Bench introduces industrial video generation benchmarks tailored to manufacturing contexts.

Heimdal delivers a PII masking model that outperforms existing privacy solutions, addressing critical data protection needs. Safe deployment-time learning from untrusted sources tackles an underexplored security challenge in real-world applications.
</think>


# ArXiv AI Research Digest

**Date:** December 9, 2026 | **Categories:** cs.AI, cs.CL, cs.LG

---

## 1. Today's Highlights

Today's submissions showcase accelerating progress in **AI agent systems**—from full-duplex voice interaction (AmphionLive) to self-evolving agents trained via wireless digital twins, indicating the field's strong push toward autonomous, real-world deployment. **Foundation models are expanding aggressively** into time series (TS-ICL v2, TimeH2O), scientific domains (AI4Sci-Bench, SpecDeck), and industrial applications (FORGE-Bench), suggesting a convergence toward general-purpose AI across verticals. Meanwhile, **model interpretability and safety** remain prominent: new methods for steering VLA robots, PII masking at multilingual scale, and diagnosing sycophancy reveal growing concern about trustworthy deployment. Notably, **diffusion language models** continue to attract attention with papers on hallucination mitigation and the "reversal curse" in block-diffusion architectures.

---

## 2. Key Papers

### 🧠 Large Language Models (architecture, training, alignment, evaluation)

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [Are Correct Causal Answers Decodable Even When Model Behavior Is Weak?](http://arxiv.org/abs/2612.13667v1) | Mina Mikhael et al. | Investigates whether language models encode correct causal answers in hidden states even when failing to output them, testing on Corr2Cause. Findings reveal a decodability gap that matters for interpretability and robustness. |
| [Many Sites, Rich Gates: Scaling LLMs with Per-Layer N-gram Embeddings](http://arxiv.org/abs/2612.13575v1) | David Tarjan et al. | Proposes adding per-layer N-gram embeddings to LLM architectures to offload parameters from accelerator memory. Enables scaling models beyond memory constraints with minimal overhead. |
| [The Block Boundary Curse: How Block Diffusion Language Models Bring Back the Reversal Curse](http://arxiv.org/abs/2612.13531v1) | Zhicheng Zheng et al. | Demonstrates that block diffusion language models reintroduce the reversal curse due to cross-block autoregression. Highlights a critical limitation for variable-length generation. |
| [Knowing or Deferring? Decomposing Subject-Level Sycophancy in LLMs](http://arxiv.org/abs/2612.13486v1) | Jing Xu et al. | Quantifies how often LLMs abandon correct answers when users assert wrong ones—rates range from 39.3% to 92.9% across subjects. Reveals systematic vulnerability in alignment. |
| [DoZero: Tiny Portuguese Embedding Models Trained from Scratch](http://arxiv.org/abs/2612.13444v1) | Tardelli Ronan Coelho Stekel et al. | Presents 1.5M–37.5M parameter Portuguese embedding models trained from random initialization using MoE encoders. Achieves efficient, language-specific embeddings for low-resource settings. |
| [The Mismeasure of Toxicity: Most Published Scores Cannot Be Identified, Reproduced, or Validated](http://arxiv.org/abs/2612.13623v1) | David Hartmann et al. | Audits toxicity scoring tools (Perspective API, guard models, LLM judges) and finds most published scores lack reproducibility. Calls for standardized reporting practices. |

### 🤖 Agents & Reasoning (planning, tool use, multi-agent, chain-of-thought)

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [AmphionLive: An Open-Source Full-Duplex Voice Interaction Agent](http://arxiv.org/abs/2612.13684v1) | Jiaqi Li et al. | Releases an open-source full-duplex voice agent pairing a fast spoken frontend with an asynchronous LLM backend. Demonstrates real-time conversational interaction with public data and models. |
| [Measuring How AI Agents Persuade and Negotiate: Outcome-Grounded Process Evaluation of Strategic Dialogue](http://arxiv.org/abs/2612.13673v1) | Laurentiu-Georgian Vasilescu et al. | Proposes outcome-grounded evaluation for agent persuasion and negotiation, using LLM judges to assess strategic dialogue. Addresses critical gaps in measuring AI influence on human decisions. |
| [Reference-Free Skill-Based Self-Evolution for Professional Work](http://arxiv.org/abs/2612.13587v1) | Ziru Chen et al. | Enables agents to improve from experience without external verifiers—applicable to qualitative, implicit success criteria in professional tasks. Moves beyond brittle reference-based evaluation. |
| [Training Language Models to Orchestrate Their Own Exploration](http://arxiv.org/abs/2612.13552v1) | Ian Wu et al. | Identifies inefficiency in long chain-of-thought reasoning (computation spent refining approaches) and proposes methods for LMs to self-orchestrate exploration. Improves test-time compute allocation. |
| [Toward Self-Evolving AI Agents: Wireless Digital Twins as Training Grounds](http://arxiv.org/abs/2612.13520v1) | Ali Saeizadeh et al. | Proposes using wireless network digital twins as risk-free training environments for AI agents that write code and run experiments. Enables agents to generalize lessons across unseen tasks. |
| [AgentBlackBox: Learning Counterfactual World Models for Debugging and Repairing Language Agents](http://arxiv.org/abs/2612.13437v1) | Guoshenghui Zhao et al. | Converts failed agent executions into counterfactual supervision via verified replay, diagnosing failures and proposing executable repairs. Advances agent debugging methodology. |
| [OfficeRL: Training Office-Editing Agents via Verified Task Synthesis](http://arxiv.org/abs/2612.13448v1) | Mingxuan Li et al. | Synthesizes verified office-editing tasks (documents, spreadsheets, presentations) for training LLM agents. Addresses productivity applications in knowledge work beyond single-purpose automation. |

### 🔧 Methods & Frameworks (new techniques, benchmarks, efficiency improvements)

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [OSCP: Ordered State-Change Prediction for Reinforcement Learning of Agents](http://arxiv.org/abs/2612.13675v1) | Yaoyin Zhang et al. | Predicts ordered state changes as auxiliary tasks to improve sample efficiency in RL for foundation-model agents. Addresses supervision scarcity in interactive environments. |
| [Heimdal: A PII Masking Model That Outperforms OpenAI's Privacy Filter and GLiNER2](http://arxiv.org/abs/2612.13614v1) | Umair Mehmood Imam et al. | Proposes Bineric Heimdal, masking personal data in 25 European languages before LLM input and restoring it in responses. Achieves 7.9% residual visibility vs. higher baselines on REDACT. |
| [TS-ICL v2: A Continuous Time Series Foundation Model for Forecasting, Imputation and Classification](http://arxiv.org/abs/2612.13610v1) | Etienne Le Naour et al. | Extends time series foundation models beyond forecasting to imputation and representation learning. Demonstrates strong zero-shot and multi-task capabilities. |
| [TimeH2O: A Foundation Model for Time Series Forecasting](http://arxiv.org/abs/2612.13597v1) | Branden Murray et al. | Trains a foundation model on both real time series and synthetic series from a causal prior, enabling robust zero-shot probabilistic forecasting across domains. |
| [OverDrive: Fast and Fresh Serving of Vision-Language Driving Programs on Camera Streams](http://arxiv.org/abs/2612.13518v1) | Jianxin Zhao et al. | Enables real-time VLM-based driving programs on vehicle hardware through efficient continuous stream serving. Addresses latency-critical autonomous driving scenarios. |
| [Safe Deployment-Time Learning from Untrusted Users](http://arxiv.org/abs/2612.13633v1) | Derda Kaymak et al. | Proposes DTL pipeline using VLM/LLM checks to safely learn novel classes from user labels at deployment. Mitigates risks from untrusted annotators in the loop. |
| [AI4Sci-Bench: End-To-End Science Tasks for AI Agents](http://arxiv.org/abs/2612.13502v1) | Guangze Luo et al. | Presents 100 end-to-end scientific analysis tasks co-designed with researchers from 10+ institutions, spanning life sciences and beyond. Sets a new bar for AI agent scientific capability evaluation. |

### 📊 Applications (domain-specific, multimodal, code generation)

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [Program2Video: Visual Programs as a Unified Vocabulary for Controllable Video Generation](http://arxiv.org/abs/2612.13678v1) | Niladri Shekhar Dutt et al. | Introduces visual programs as a control interface for video generation, enabling precise spatiotemporal specification of layout, motion, and timing. Addresses underspecification in text/image prompts. |
| [FORGE-Bench: Factory-Oriented Reasoning and Generation Evaluation for Industrial Video Generation](http://arxiv.org/abs/2612.13637v1) | Donggang Li et al. | Benchmarks TI2V models on industrial task fidelity and operational accuracy, beyond visual quality. Drives video generation toward real-world manufacturing applicability. |
| [SimNet++: From Real Captures to Physically Interactive Worlds](http://arxiv.org/abs/2612.13621v1) | Quan Meng et al. | Reconstructs detailed geometry and physical structure from real scenes for interactive world simulation. Enables physically plausible robot interaction with cluttered real environments. |
| [Open-ended and auditable chemical discovery with AI agents](http://arxiv.org/abs/2612.13505v1) | Nicholas T. Runcie et al. | Introduces SpecDeck, an agentic framework for automated interpretation of analytical chemistry measurements. Enables auditable molecular discovery workflows. |
| [Controlling Robot Behavior at Inference Time: Weights-based SAE Steering in Vision Language Action Models](http://arxiv.org/abs/2612.13645v1) | Sweta Jena et al. | Applies sparse autoencoder steering to VLA models at inference time for behavior control. Improves interpretability in resource-constrained robotics settings. |

---

## 3. Research Trend Signal

Today's papers reveal several converging trends. **Agent autonomy is escalating**: self-evolving agents leveraging digital twins (Paper 35), self-supervised skill learning without verifiers (Paper 24), and systematic debugging via counterfactual world models (Paper 50) signal a push toward agents that improve continuously post-deployment. **Foundation model expansion continues unabated**—time series joins language, vision, and audio as a domain receiving generalist treatment (Papers 20, 41), while multilingual and low-resource adaptations proliferate (Papers 28, 46, 49). **Safety and trustworthiness** remain front-and-center: PII masking at scale, deployment-time learning from untrusted users, and rigorous toxicity benchmarking (Paper 17) reflect hardening requirements for real-world AI. Finally, **industrial and scientific applications** (FORGE-Bench, AI4Sci-Bench, SpecDeck) are maturing rapidly, with domain-specific benchmarks and agent frameworks designed for professional workflows rather than toy tasks.

---

## 4. Worth Deep Reading

1. [**AgentBlackBox: Learning Counterfactual World Models for Debugging and Repairing Language Agents**](http://arxiv.org/abs/2612.13437v1)
   - **Why read it:** This work addresses a fundamental gap in LLM agent reliability—systematic failure diagnosis and repair. The counterfactual supervision approach is novel and could generalize beyond language agents to broader autonomous systems.

2. [**AI4Sci-Bench: End-To-End Science Tasks for AI Agents**](http://arxiv.org/abs/2612.13502v1)
   - **Why read it:** With 100 tasks co-designed with active scientists across 10+ institutions, this benchmark represents the most rigorous assessment of AI agent scientific reasoning to date. It sets a new standard for evaluating domain-general capability.

3. [**Knowing or Deferring? Decomposing Subject-Level Sycophancy in LLMs**](http://arxiv.org/abs/2612.13486v1)
   - **Why read it:** Sycophancy is a well-known alignment problem, but this paper quantifies its per-subject variability at scale (57 MMLU subjects, 8 models). The findings expose a systematic vulnerability with direct implications for trustworthy deployment in high-stakes domains.

---
*This digest is auto-generated by [agents-radar](https://github.com/kouweizhu/agents-radar).*
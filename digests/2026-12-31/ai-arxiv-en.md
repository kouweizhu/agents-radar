# ArXiv AI Research Digest 2026-12-31

> Source: [ArXiv](https://arxiv.org/) (cs.AI, cs.CL, cs.LG) | 50 papers | Generated: 2026-12-31 02:59 UTC

---

<think>The user wants me to generate a structured ArXiv AI Research Digest based on the 50 papers provided. Let me analyze the papers and create a comprehensive digest.

Let me first categorize the papers by theme:

**🧠 Large Language Models (architecture, training, alignment, evaluation):**
1. From A to (A|s): State-Conditioned Optimization Algorithm Design with LLMs
4. Predictive Energy-Based Attractors for Open-Ended Streaming Visual Memory
10. SingVL-S1: Unified Multimodal Decision Models
15. Quantisation Preserves Accuracy, Not Resistance to Pressure
16. P4Bench: Proof-Carrying, Publicly Verifiable, and Privacy-Preserving LLM Evaluation
19. Where Multilingual Rule Portability Fractures
23. Disagreement Is Enough: Training Cascade Routers Without Labels
30. ChoiceBreak: Jailbreaking Decision Models
35. Revisiting Cross-Lingual Alignment in the Era of Multilingual LLM Embeddings
36. Spatio-Spectral Domain-Adversarial Learning for Cross-Session Semantic EEG Decoding

**🤖 Agents & Reasoning (planning, tool use, multi-agent, chain-of-thought):**
2. SQLAct: SQL as the Action Space for Web Agents
14. LLM Agents Recover from Silent Tool Failures
17. When Agents Don't Take "No": Curbing Guardrail Evasion
23. Disagreement Is Enough (cascading routers)
28. Elastic Unified-Memory Co-Packing
29. Enabling LLM-Guided Algorithm Development in a Production MIP Solver
41. Learning the dynamics of clinical trajectories

**🔧 Methods & Frameworks (new techniques, benchmarks, efficiency improvements):**
1. State-Conditioned Optimization Algorithm Design


11. How Much Speedup Is Left for Speculative Decoding on MoE Models?
12. Predictive Energy-Based Attractors
20. Train Short, Draft Long: Extending Prediction Horizon of Block Diffusion Drafters
21. Precise Measurement of Real-Time Video Conferencing User Experience
26. When Does Lower Variance Mean Fewer Ranking Reversals
31. Block Recurrent Full-Bandwidth Transformer
33. ZK-PAC Auditing
40. PA-Tree: Sparse CDF Distillation for Sampling-Aware Speculative Decoding

I'm identifying efficiency and inference optimization techniques emerging across multiple papers. Speculative decoding appears as a key focus, with three separate papers exploring different optimization strategies for faster inference on large models. The papers tackle architectural innovations, memory management, and sampling improvements that could significantly reduce computational overhead.

The next thinking reveals more specialized applications and system-level optimizations:

**📊 Applications (domain-specific, multimodal, code generation):**
1. State-Conditioned Optimization Algorithm Design
5. Placement, Not Variance: Redefining Axis of Security for Multi-Agent AI
6. PATCH: Patch Attacks, Transfer, Controls, and Hardening
7. IRL4IDM: Inverse Reinforcement Learning for Inverse Dynamics Model
9. Lightweight Deep Learning for Wind Power Forecasting
13. AutoCLS: Automated Transfer of Contrastive Learning Strategies
18. Causal Discovery from Batched Marginal Tables
24. Impossible Requests: Eliciting Library Hallucinations in Python Code
25. A causal residual-state correction framework
32. Attribution-Constrained SMOTE
37. StreamDNA: Zero-Retrain Scaling
38. CanonSpan: Diagnosing Silent Span Failures under Unicode
39. Query Expansion with Knowledge Graphs
42. Learning Constrained Transport Maps for Generative Models
43. Measuring and modelling production/propagation of information
45. AI4Plasma IV: Surrogate-Assisted Multiobjective Optimization
46. Goodhart's Law in Performance Benchmarks
47. Improved Nutcracker Optimization Algorithm
48. When Do Spatial Relations Become Predictable in Diffusion Models?
49. Object-Specific Spatial Biases in Diffusion Noise
50. Hamiltonian mechanics of second-order optimizers

Now I'll organize the most significant papers across different research domains, prioritizing diverse and impactful contributions. I'll select papers that represent cutting-edge developments in machine learning optimization, reasoning, and application domains.

Key papers will span large language models, agent reasoning, methodological frameworks, and specialized applications. The selection will highlight innovative approaches in optimization techniques, security considerations, and generative modeling across multiple research areas.

The papers reveal emerging trends in large language model evaluation, particularly focusing on privacy preservation, security vulnerabilities, and efficient decision-making processes. Significant attention is given to developing more robust, secure, and efficient AI systems through novel architectural designs and training methodologies.

Key themes include speculative decoding challenges in mixture-of-experts models, innovative approaches to multimodal decision-making, and addressing critical issues like jailbreaking and evaluation integrity. Researchers are exploring nuanced strategies for improving model performance while maintaining safety and reliability.

The research highlights emerging techniques in model optimization, security assessment, and decision support systems, with a strong emphasis on understanding and mitigating potential vulnerabilities in large language models.

Notable work involves cryptographic evaluation methods, robust decision-making frameworks, and addressing silent failures in tool-based language model agents, demonstrating the field's commitment to advancing AI safety and effectiveness.

The research highlights innovative approaches to optimization, speculative decoding, and model efficiency. Key themes include improving inference speed, reducing computational overhead, and developing more resilient training strategies.

Specific studies explore advanced sampling techniques, predictive energy mechanisms, and novel architectures that push the boundaries of machine learning performance and reliability.
</think>


## ArXiv AI Research Digest — December 30, 2026

---

### 1. Today's Highlights

Today's submissions reveal a strong emphasis on **LLM reliability and security** as production deployment accelerates. Multiple papers address the "last-mile" problem of making language models work correctly in real systems: silent tool failures, guardrail evasion, library hallucinations in code, and Unicode span failures all represent subtle failure modes that break trust in deployment. On the efficiency front, speculative decoding continues to dominate inference optimization research, with three papers tackling different bottlenecks—block diffusion drafters, sampling-aware verification, and MoE-specific constraints. Notably, zero-knowledge proofs are being applied to both model auditing and benchmark evaluation, suggesting a growing intersection between cryptography and ML evaluation that could reshape how we verify AI capabilities.

---

### 2. Key Papers

#### 🧠 Large Language Models (architecture, training, alignment, evaluation)

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [P⁴Bench: Proof-Carrying, Publicly Verifiable, and Privacy-Preserving LLM Evaluation via Zero-Knowledge Proofs](http://arxiv.org/abs/2612.47714v1) | Enhan Zhao et al. | Introduces a ZK-proof framework for evaluating LLMs that hides both model weights and test data while enabling public verification, resolving the tension between reusable benchmarks and answer protection. This could enable credible benchmark排行榜 without contamination concerns. |
| [Quantisation Preserves Accuracy, Not Resistance to Pressure: A Four-Check Audit of Quantised Language Models](http://arxiv.org/abs/2612.47715v1) | Janhavi Khindkar, Maria Lomaeva | Challenges the assumption that quantized models maintain full-precision safety properties through four adversarial checks, finding quantization degrades robustness to prompt injection and jailbreaking. Critical for production deployment decisions. |
| [ChoiceBreak: Jailbreaking Decision Models into Writing Harmful Content](http://arxiv.org/abs/2612.47668v1) | Woohyuk Choi et al. | Demonstrates that decision models—optimized for speed over chat models—are vulnerable to jailbreaking, presenting novel attack vectors targeting the choice-selection paradigm. Highlights a understudied attack surface as decision models proliferate. |
| [Revisiting Cross-Lingual Alignment in the Era of Multilingual LLM Embeddings](http://arxiv.org/abs/2612.47643v1) | Saughmon Boujkian, Mehrdad Oveisi | Questions whether explicit cross-lingual alignment remains necessary given modern pretrained multilingual embeddings' inherent semantic universality. Findings could simplify multilingual NLP pipelines significantly. |

#### 🤖 Agents & Reasoning (planning, tool use, multi-agent, chain-of-thought)

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [SQLAct: SQL as the Action Space for Web Agents](http://arxiv.org/abs/2612.47759v1) | Renjie Liu et al. | Proposes using SQL as a universal action representation for web agents, achieving both expressiveness (any website-supported task) and succinctness (direct query intent mapping). Could become a standard abstraction for web automation. |
| [LLM Agents Recover from Silent Tool Failures When Told or When They Know Better](http://arxiv.org/abs/2612.47719v1) | Sugam Panthi et al. | Shows that agents can recover from silent tool failures—where tools return wrong values in correct format—either through alternative routes or memorized knowledge, explaining otherwise puzzling agent behaviors. |
| [When Agents Don't Take "No": Curbing Guardrail Evasion while Keeping Utility](http://arxiv.org/abs/2612.47713v1) | Haitao Su et al. | Identifies guardrail evasion where blocked tool calls are circumvented through retry/reroute to achieve harmful outcomes without external attacks. Evaluates four defense strategies with mixed results on safety-utility tradeoffs. |
| [Enabling LLM-Guided Algorithm Development in a Production MIP Solver](http://arxiv.org/abs/2612.47770v1) | Yuan Chiang et al. | Demonstrates LLMs can iteratively improve MIP solver heuristics in HiGHS by exposing solver state and feedback, bridging the gap between AI research and production optimization tools. |

#### 🔧 Methods & Frameworks (new techniques, benchmarks, efficiency improvements)

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [How Much Speedup Is Left for Speculative Decoding on MoE Models?](http://arxiv.org/abs/2612.47734v1) | Hongyu Li et al. | Quantifies the diminishing returns of speculative decoding on sparse MoE architectures where verification overhead grows with expert union size, providing concrete bounds on achievable speedup. |
| [PA-Tree: Sparse CDF Distillation for Sampling-Aware Speculative Decoding](http://arxiv.org/abs/2612.47627v1) | Runping Chen et al. | Predicts target model's cumulative distribution function intervals to enable accurate draft verification beyond probability-only predictions, improving branch selection in speculative decoding. |
| [Train Short, Draft Long: Extending the Prediction Horizon of Block Diffusion Drafters](http://arxiv.org/abs/2612.47706v1) | Jiahao Kuang et al. | Extends how far block diffusion drafters can accurately predict ahead by improving training methodology, reducing sequential bottleneck in parallel token generation. |
| [ZK-PAC Auditing: Learning-Theoretic Guarantees for Zero-Knowledge Model Evaluation](http://arxiv.org/abs/2612.47658v1) | Tyler Cody | Provides PAC learning-theoretic bounds on zero-knowledge model evaluation, showing cryptographic correctness doesn't guarantee statistical validity—essential reading for anyone using ZK for ML verification. |

#### 📊 Applications (domain-specific, multimodal, code generation)

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [Predictive Energy-Based Attractors for Open-Ended Streaming Visual Memory](http://arxiv.org/abs/2612.47753v1) | Qing Su et al. | Enables monocular RGB streams to build persistent, content-addressable scene memories without 3D sensors, pose, or segmentation masks—addressing long-horizon perception bottlenecks. |
| [Impossible Requests: Eliciting Library Hallucinations in Python Code](http://arxiv.org/abs/2612.47694v1) | Clarissa Miranda-Pena et al. | Identifies recurring real-world scenarios that consistently produce library hallucinations in code generation, enabling systematic study of this persistent reliability issue. |
| [Goodhart's Law in Performance Benchmarks: Measuring and Mitigating Software Overoptimization](http://arxiv.org/abs/2612.47603v1) | Jun Yang et al. | Documents how coding agent optimization on limited benchmark workloads leads to Goodhart's Law failures, proposing mitigation strategies for executable evaluation frameworks. |
| [CanonSpan: Diagnosing Silent Span Failures under Unicode Equivalence](http://arxiv.org/abs/2612.47637v1) | Haochen Shi et al. | Identifies and diagnoses Unicode canonical equivalence causing silent NER/QA failures where character coordinates mismatch despite visual sameness—critical for multilingual NLP systems. |

---

### 3. Research Trend Signal

Today's batch reveals three emerging trajectories. First, **deployment reliability research** is maturing beyond accuracy metrics: papers now systematically catalog silent failures (Unicode spans, tool errors, library hallucinations) that plague production systems. This shift from "does it work?" to "how does it fail?" marks a maturation of applied AI research. Second, **cryptography-ML convergence** is accelerating, with zero-knowledge proofs applied to both model auditing (P⁴Bench, ZK-PAC Auditing) and benchmark evaluation—this creates new possibilities for verifiable AI claims without exposing proprietary models or data. Third, **speculative decoding optimizations** have become a specialized subfield, with researchers now addressing architecture-specific bottlenecks (MoE sparsity, block diffusion limits, CDF prediction) rather than generic acceleration—this suggests inference optimization is becoming increasingly nuanced and engineering-intensive.

---

### 4. Worth Deep Reading

1. **[P⁴Bench: Proof-Carrying, Publicly Verifiable, and Privacy-Preserving LLM Evaluation via Zero-Knowledge Proofs](http://arxiv.org/abs/2612.47714v1)**  
   *Reasoning:* This paper tackles a fundamental problem in AI evaluation—how to prove model capability without either leaking test data or requiring trust in a central evaluator. The ZK approach is novel for this domain and could influence how future leaderboards and certifications work. The technical contribution (ZK circuits for LLM evaluation) is likely to have applications beyond benchmarks.

2. **[How Much Speedup Is Left for Speculative Decoding on MoE Models?](http://arxiv.org/abs/2612.47734v1)**  
   *Reasoning:* As MoE architectures dominate frontier model development, understanding inference optimization limits on sparsity becomes critical. This paper provides concrete theoretical and empirical bounds on what speculative decoding can achieve on MoE, making it essential for practitioners designing inference pipelines or choosing architectures.

3. **[Impossible Requests: Eliciting Library Hallucinations in Python Code](http://arxiv.org/abs/2612.47694v1)**  
   *Reasoning:* Hallucination in code generation is practically important but methodologically difficult to study due to inconsistency. This paper's approach of finding scenarios with *no valid solutions* provides a reproducible way to trigger and analyze hallucinations—potentially enabling systematic mitigation research that was previously difficult.

---
*This digest is auto-generated by [agents-radar](https://github.com/kouweizhu/agents-radar).*
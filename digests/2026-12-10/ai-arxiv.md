# ArXiv AI 研究日报 2026-12-10

> 数据来源: [ArXiv](https://arxiv.org/) (cs.AI, cs.CL, cs.LG) | 共 50 篇论文 | 生成时间: 2026-12-10 10:42 UTC

---

<think>The user wants me to translate the ArXiv AI Research Digest from English into Simplified Chinese. Let me carefully translate this while maintaining the structure, formatting, and technical terminology.

Key points to remember:
- Output ONLY the translation, no preamble or explanation
- Preserve Markdown structure exactly (headings, tables, lists, etc.)
- Keep URLs, project names, code identifiers in original form
- Use natural technical Chinese register

Let me translate section by section:

Title: "ArXiv AI Research Digest" - this is a proper title, might keep it in English or translate as "ArXiv AI 研究摘要"

Let me go through it carefully:

---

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
| [Coding Agents Can Hide and Restore Facts in Model Weights](http://arxiv.org/abs/2612.15395v1) | Avinash Goutham Aluguvelly et al. | Investigates how coding agents can conceal and retrieve factual information within model weights through strategic mechanisms that bypass traditional gradient updates. This reveals novel capabilities around weight-based information encoding and potential inspection challenges. |

| [MixLoop: Mixed-Depth Serving of Looped Language Models](http://arxiv.org/abs/2612.15467v1) | Yongjun He, Boran Han et al. | Proposes a joint optimization approach combining model architecture and serving infrastructure to dynamically adjust computational depth based on task demands, enhancing throughput without sacrificing quality. This enables practical deployment of looped architectures that decouple token generation depth from model parameters. |
| [Activation Steering and the Dynamics of Language Model Sampling](http://arxiv.org/abs/2612.15310v1) | Magamed Taimeskhanov, Damien Gar

. This work provides theoretical grounding for activation steering—a technique for controlling model behavior through residual stream modifications—and formalizes its effects on language model behavior.

### 🤖 Agents & Reasoning

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [On the science of autonomous research and discovery I](http://arxiv.org/abs/2612.15488v1) | Tianze Jiang, Dayal Singh Kalra et al. | Introduces MARS, a framework for evaluating multiagent autonomous research systems by breaking down performance into measurable dimensions: continual learning, idea diversity, and multiagent coordination. This provides the first rigorous evaluation methodology for AI-driven scientific discovery. |
| [Robot Daily Exam: Benchmarking Self-Improving Robot-Use Agents](http://arxiv.org/abs/2612.15352v1) | Jiaji Deng, Hao Chen et al. | Evaluates robot-use agents on daily tasks requiring persistent state management, ongoing human interaction, and adaptation across sessions—filling a crucial gap in embodied AI assessment. |
| [C-Vis: Targeted Self-Evolution of Vision-Language Models](http://arxiv.org/abs/2612.15338v1) | Shenglang Zhang, Xiang Ding et al. | Enables VLMs to autonomously identify and address specific capability gaps through self-generated learning curricula, moving beyond simple difficulty scaling. |
| [Can Language Models Learn from Failures Alone at Test Time?](http://arxiv.org/abs/2612.15433v1) | Songtao Wang, Quang Hieu Pham et al. | Examines whether LLMs can improve through parameter updates using only failure signals without access to correct solutions. This investigates the boundaries of self-supervised adaptation during inference. |
| [EvoHint: Evolving Agent Harnesses through a Learnable Hint Generator](http://arxiv.org/abs/2612.15347v1) | Ziyan Jiang, Yang Li et al. | Develops a framework for adapting natural-language guidance to an agent's evolving policy during training, enabling dynamic hints that track the agent's capability development. |

### 🔧 Methods & Frameworks

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [On the Physical Emulability of RIS-Assisted Over-the-Air Neural Computation](http://arxiv.org/abs/2612.15405v1) | Mohamed Seif, Radwa Sultan et al. | Establishes theoretical constraints on wireless physical neural networks using reconfigurable intelligent surfaces, connecting neuromorphic computing with communication theory through hardware-software co-design principles. |
| [Semigroup-Consistent Neural Operators for Long-Horizon Prediction](http://arxiv.org/abs/2612.15344v1) | Muhammad Waasif Nadeem, Jephte Abijuru et al. | Introduces neural operators for time-dependent PDEs that maintain semigroup properties to prevent error accumulation in long autoregressive prediction sequences. This resolves a critical failure mode in scientific machine learning applications. |
| [PRESAGE: Early Pathogen Detection via Interpretable Neural Sequence Modeling](http://arxiv.org/abs/2612.15360v1) | Juan Esteban Vargas, Adam Piaseczny et al. | Applies interpretable neural methods to heterogeneous agricultural IoT sensor data for early crop disease detection before symptoms manifest. This demonstrates practical AI applications in sustainable farming. |
| [CLEER-Text: Estimating Closed-Model Inference Energy](http://arxiv.org/abs/2612.15475v1) | Nidhal Jegham, Chan Young Koh et al. | Extends the CLEER framework to estimate energy consumption of proprietary AI models using pruned approximations, enabling energy tracking without requiring access to model internals. |
| [cognition: Neurosymbolic Foundation for Trustworthy Autonomous Agents](http://arxiv.org/abs/2612.15388v1) | Shiwali Mohan, Nate Derbinsky et al. | Presents a neurosymbolic architecture integrating LLM capabilities with formal verification to ensure reliable multi-step reasoning under hard constraints. |

### 📊 Applications

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [DP-RAG: Dual-Database Document Supply-Chain Poisoning in RAG](http://arxiv.org/abs/2612.15364v1) | Renugadevi N, Vignesh Kumar Kembu et al. | Examines document supply-chain vulnerabilities in retrieval-augmented generation systems, identifying attack surfaces beyond traditional injection methods and providing security recommendations for RAG deployments. |
| [A Spatially Structured Field-to-LLM Interface for Scientific Numerical Reasoning](http://arxiv.org/abs/2612.15417v1) | Yixuan Wang, Yujie Tang et al. | Enables LLMs to process numerical simulation data by representing spatial fields as structured inputs, bridging the gap between token-based reasoning and physical simulation workflows. |
| [SpectroBench: Can Vision-Language Models Read and Draw Voice?](http://arxiv.org/abs/2612.15377v1) | Jie Chu, Ying Wen et al. | Tests whether VLMs can interpret and generate spectrograms by evaluating visual understanding on audio-derived representations. |
| [Minute-Scale Forecasting of AI Data-Center Power and Cooling Load](http://arxiv.org/abs/2612.15332v1) | Kristian Dalland, Hannan Chen et al. | Demonstrates that GPU-level telemetry enables accurate minute-scale power demand forecasting for AI data centers, with 88% of load variation attributable to within-running fluctuations. This supports efficient grid coordination and cooling optimization. |
| [From Predicting to Deciding: A Causal Agentic Framework](http://arxiv.org/abs/2612.15411v1) | Sourish Dey et al. | Transitions from predictive analytics to causal, interventional LLM agents capable of determining "which lever should I pull" for business optimization, overcoming a fundamental constraint of current business intelligence systems. |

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

# ArXiv AI 研究摘要

## 1. 今日要点

今日投稿揭示了自主 AI 研究系统的重大进展，多篇论文探讨了 LLM 智能体如何独立发现、评估和改进科学成果。神经符号 AI 正获得强劲势头，研究者寻求将语言模型的灵活性与形式化推理系统的可靠性相结合。该领域继续通过效率创新推动实际部署——特别是在量化和服务架构方面——同时通过不确定性量化和校准方法解决信任与安全问题。值得注意的是，跨语言和 multilingual 研究正在蓬勃发展，论文涉及从推理语言迁移到翻译中的社会语域保留等各个方面。

---

## 2. 关键论文

### 🧠 大语言模型

| 论文 | 作者 | 摘要 |
| :--- | :--- | :--- |
| [SwitchXL-Think - Pick Any Language of Thought](http://arxiv.org/abs/2612.15396v1) | Luis Vasquez-Reina et al. | 提出了首个冷启动方案，用于训练 LLM 在非英语语言中生成思维链推理，解决了 AI 可访问性中的一个关键公平性问题。这使得非英语使用者能够审查和跟踪模型的推理过程。 |
| [FR-FP4: Designing a Fault-Resilient FP4 Quantization for LLMs](http://arxiv.org/abs/2612.15379v1) | Swastik Bhattacharya et al. | 提出了一种专为安全关键 LLM 部署设计的容错 4 位浮点量化方案，在内存效率与可靠性保证之间取得平衡。这解决了在资源受限环境中部署大模型的关键瓶颈。 |
| [Coding Agents Can Hide and Restore Facts in Model Weights](http://arxiv.org/abs/2612.15395v1) | Avinash Goutham Aluguvelly et al. | 展示了编码智能体如何在没有梯度训练的情况下在模型权重中嵌入并恢复事实信息，揭示了新能力与潜在安全隐患。这项工作为基于权重的隐写术和模型检查开辟了新的可能性。 |
| [MixLoop: Mixed-Depth Serving of Looped Language Models](http://arxiv.org/abs/2612.15467v1) | Yongjun He, Boran Han et al. | 介绍了用于服务循环语言模型的模型-系统协同设计方法，可根据任务复杂度自适应分配计算深度，提高了推理效率。这使得解耦令牌生成深度与模型参数的循环架构的实际部署成为可能。 |
| [Activation Steering and the Dynamics of Language Model Sampling](http://arxiv.org/abs/2612.15310v1) | Magamed Taimeskhanov, Damien Gar

eau et al. | 提供了激活定向的理论基础，形式化理解了残差流修改如何影响语言模型行为。这项工作阐明了一种广泛使用的可解释性技术背后的机制。 |

### 🤖 智能体与推理

| 论文 | 作者 | 摘要 |
| :--- | :--- | :--- |
| [On the science of autonomous research and discovery I](http://arxiv.org/abs/2612.15488v1) | Tianze Jiang, Dayal Singh Kalra et al. | 提出了一个用于评估多智能体自主研究系统的综合框架（MARS），将性能分解为可衡量的组成部分：持续学习、创意多样性和多智能体协调。这为 AI 驱动的科学发现提供了首个严格的评估方法。 |
| [Robot Daily Exam: Benchmarking Self-Improving Robot-Use Agents](http://arxiv.org/abs/2612.15352v1) | Jiaji Deng, Hao Chen et al. | 提出了一个用于评估机器人在日常任务中的智能体性能的基准，涵盖具身 AI 的关键评估缺口。这项研究推进了孤立任务基准测试向现实部署场景的转变。 |
| [C-Vis: Targeted Self-Evolution of Vision-Language Models](http://arxiv.org/abs/2612.15338v1) | Shenglang Zhang, Xiang Ding et al. | 提出了用于 VLM 自我进化的自主课程合成，可以自主识别和针对特定能力缺陷，无需外部监督。这推进了模型自动改进领域超越了简单的难度扩展。 |
| [Can Language Models Learn from Failures Alone at Test Time?](http://arxiv.org/abs/2612.15433v1) | Songtao Wang, Quang Hieu Pham et al. | 研究了 LLM 是否可以仅使用失败信号进行测试时参数更新来改进，而不访问正确解决方案。这探讨了推理时自监督适应的基本限制。 |
| [EvoHint: Evolving Agent Harnesses through a Learnable Hint Generator](http://arxiv.org/abs/2612.15347v1) | Ziyan Jiang, Yang Li et al. | 提出了一个用于在训练过程中调整自然语言提示以适应智能体进化策略的框架，实现与智能体当前能力相匹配的动态指导。这解决了在整个学习过程中保持有用指导的挑战。 |

### 🔧 方法与框架

| 论文 | 作者 | 摘要 |
| :--- | :--- | :--- |
| [On the Physical Emulability of RIS-Assisted Over-the-Air Neural Computation](http://arxiv.org/abs/2612.15405v1) | Mohamed Seif, Radwa Sultan et al. | 研究了使用可重构智能表面进行无线物理神经计算的基本极限，为神经网络的物理层实现提供了理论界限。这项工作为未来的硬件-软件协同设计奠定了基础。 |
| [Semigroup-Consistent Neural Operators for Long-Horizon Prediction](http://arxiv.org/abs/2612.15344v1) | Muhammad Waasif Nadeem, Jephte Abijuru et al. | 提出了用于时变偏微分方程的神经算子，通过保持半群一致性来防止长期自回归rollouts中的预测漂移。这解决了科学机器学习中的一个关键失效模式。 |
| [PRESAGE: Early Pathogen Detection via Interpretable Neural Sequence Modeling](http://arxiv.org/abs/2612.15360v1) | Juan Esteban Vargas, Adam Piaseczny et al. | 开发了一种使用异构农业物联网数据进行早期作物病害检测的可解释神经方法，能够在明确症状出现之前进行预测。这展示了可持续农业的实践性 AI 应用。 |
| [CLEER-Text: Estimating Closed-Model Inference Energy](http://arxiv.org/abs/2612.15475v1) | Nidhal Jegham, Chan Young Koh et al. | 将 CLEER 方法扩展到通过剪枝代理估计封闭 AI 模型的推理能耗，支持通过透明的能源核算实现负责任的 AI 开发。 |
| [cognition: Neurosymbolic Foundation for Trustworthy Autonomous Agents](http://arxiv.org/abs/2612.15388v1) | Shiwali Mohan, Nate Derbinsky et al. | 提出了一种神经符号架构，将 LLM 能力与形式化验证相结合，用于在严格规则下的可靠多步推理。这直接解决了对高风险智能体部署的可靠性问题。 |

### 📊 应用

| 论文 | 作者 | 摘要 |
| :--- | :--- | :--- |
| [DP-RAG: Dual-Database Document Supply-Chain Poisoning in RAG](http://arxiv.org/abs/2612.15364v1) | Renugadevi N, Vignesh Kumar Kembu et al. | 系统分析了 RAG 中文档供应链的漏洞，揭示了传统注入技术之外的

攻击面。这为 RAG 部署提供了关键的安全指导。 |
| [A Spatially Structured Field-to-LLM Interface for Scientific Numerical Reasoning](http://arxiv.org/abs/2612.15417v1) | Yixuan Wang, Yujie Tang et al. | 通过将空间场表示为结构化输入，使 LLM 能够与数值模拟数据进行交互，弥合了基于令牌的推理与物理模拟之间的鸿沟。这扩展了 LLM 在科学计算工作流中的适用性。 |
| [SpectroBench: Can Vision-Language Models Read and Draw Voice?](http://arxiv.org/abs/2612.15377v1) | J ie Chu, Ying Wen et al. | 评估 VLMs 是否能够理解和生成频谱图，在音频衍生表示上测试视觉能力。这探索了视觉-语言模型中跨模态泛化的边界。 |
| [Minute-Scale Forecasting of AI Data-Center Power and Cooling Load](http://arxiv.org/abs/2612.15332v1) | Kristian Dalland, Hannan Chen et al. | 证明了 GPU 级别遥测技术能够实现 AI 数据中心分钟级电力需求预测，其中 88% 的负载变化可归因于运行内波动。这支持高效的电网协调和冷却优化。 |
| [From Predicting to Deciding: A Causal Agentic Framework](http://arxiv.org/abs/2612.15411v1) | S ourish Dey et al. | 超越预测分析，开发了能够回答"我应该拉动哪个杠杆"问题的因果干预式 LLM 智能体，用于业务优化。这解决了当前商业智能 AI 的一个基本限制。 |

---

## 3. 研究趋势信号

今日投稿揭示了几个正在获得动力的新兴方向：

**自主科学发现**正在从理论框架发展到具体的评估方法，MARS 框架代表了 AI 驱动研究系统严格评估的重要一步。

**自我进化模型**继续取得进展，论文表明智能体可以自主识别能力差距、合成针对性课程，并在没有外部监督的情况下调整自己的训练信号。

**神经符号集成**正在成为可信赖 AI 的领先方法，将神经语言能力与形式化推理相结合，解决复杂多步推理中的可靠性问题。

**效率优先部署**仍然是主导主题，涵盖量化、服务架构和能源估计的创新——反映了行业在资源受限环境中部署越来越强大模型的持续压力。

**多语言与跨文化 AI**正在获得新的关注，关于推理语言迁移、社会语域保留和跨语言表示对齐的工作表明，AI 系统正在向更易全球访问的方向发展。

---

## 4. 值得深度阅读

1. **[On the science of autonomous research and discovery I](http://arxiv.org/abs/2612.15488v1)** — 这篇论文建立了首个自主研究智能体的严格评估框架，将复杂能力分解为可衡量的子组件。鉴于自主发现将在科学进步中发挥的核心作用，理解这一框架对于任何从事 AI 辅助科学或智能体评估的人都至关重要。

2. **[cognition: Neurosymbolic Foundation for Trustworthy Autonomous Agents](http://arxiv.org/abs/2612.15388v1)** — 随着 AI 系统被部署在需要可审计性和可靠性的高风险环境中，这种神经符号方法提供了一条原则性的前进道路。该工作直接解决了准确度下降、输出变异性和可解释性——这是现实世界智能体部署的三个关键障碍。

3. **[On the Physical Emulability of RIS-Assisted Over-the-Air Neural Computation](http://arxiv.org/abs/2612.15405v1)** — 对于对神经形态计算和边缘 AI 感兴趣的研究人员，这篇论文提供了关于无线物理神经网络的基本理论界限，以一种可能塑造未来硬件-软件协同设计的创新方式连接了通信理论和神经计算。</think>



---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*
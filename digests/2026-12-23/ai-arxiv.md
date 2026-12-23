# ArXiv AI 研究日报 2026-12-23

> 数据来源: [ArXiv](https://arxiv.org/) (cs.AI, cs.CL, cs.LG) | 共 50 篇论文 | 生成时间: 2026-12-23 02:50 UTC

---

<think>The user wants me to translate this ArXiv AI Research Digest from English into Simplified Chinese. I need to:

1. Output ONLY the translation - no preamble, no explanation, no markdown fences around the whole output
2. Preserve the Markdown structure exactly
3. Keep URLs, link targets, numbers, dates verbatim
4. Keep project names, repository slugs, etc. in original form
5. Use natural technical Chinese, like a Chinese developer newsletter

Let me translate section by section, maintaining the structure and using appropriate Chinese technical terminology.

Key terms to translate:
- "AI Research Digest" - AI研究摘要
- "Highlights" - 亮点速递
- "Key Papers" - 重点论文
- "Research Trend Signal" - 研究趋势信号
- "Worth Deep Reading" - 深度阅读推荐
- "Large Language Models" - 大语言模型
- "Agents & Reasoning" - 智能体与推理
- "Methods & Frameworks" - 方法与框架
- "Applications" - 应用

Let me translate this carefully while maintaining the technical register.
</think>


# ArXiv AI 研究摘要

## 1. 今日亮点

今日投稿集中呈现了**LLM 智能体的鲁棒性**这一核心主题。多篇论文从安全关键角度切入：上下文语言模型中的提示注入漏洞、语音智能体的红队攻防演练，以及劫持智能体的欺骗检测。在架构前沿，混合 Diffusion-Mamba 模型与残差流扩展技术持续推动高效语言模型的设计创新。值得注意的是，**视觉-语言-动作模型的测试时扩展**成为新的强效范式，而社交推理游戏与多智能体"赢家效应"研究则揭示了 LLM 生态系统中的涌现行为。从静态模型向交互式工具调用系统的转型趋势明显，**智能体化框架**——无论用于视频编辑、医疗咨询还是硬件优化——都标志着行业的重要转向。

---

## 2. 重点论文

### 🧠 大语言模型（架构、训练、对齐、评测）

| 论文 | 作者 | 摘要 |
| :--- | :--- | :--- |
| [Learning the Logical Construction of Concepts: Autonomous, Completely Reducible and Intervenable Hierarchies](http://arxiv.org/abs/2612.36155v1) | Xiang Zhang, Chunning Hou et al. | 提出 CR-CBM，一种概念瓶颈模型，可学习自主化、可约化的概念层级，使得对概念构建方式的干预变得可解释，而非仅停留在概念预测层面。这解决了标准 CBM 的核心局限——将组织逻辑显式化。 |
| [Bayesian Active Ranking from Pairwise Comparisons: A Unified Framework for LLM Leaderboards](http://arxiv.org/abs/2612.36136v1) | Muting He, Pangpang Liu et al. | 提出基于贝叶斯框架的 LLM 排行榜，联合建模偏好与标注者可信度，在人类评判以投票形式逐步到达时实现高效利用。为 Chatbot Arena 等平台提供了理论支撑。 |
| [End-to-End Scaling Ladders via Item-Response Scaling Laws](http://arxiv.org/abs/2612.36051v1) | Cole Hawkins, Tijmen Blankevoort et al. | 将 Scaling Ladder 方法论从预训练扩展到后训练阶段，采用项目反应理论（Item Response Theory），使基础模型规模增大时的计算资源分配更加高效。解决了开发效率领域的重大缺口。 |
| [Residual Stream Expansion in Practice: Costs, Trade-offs, and Embedding Skip Connections](http://arxiv.org/abs/2612.36000v1) | Natalie Abreu, Artidoro Pagnoni et al. | 系统评估残差流扩展方法（Hyper-Connections、Attention Residuals、Gated Residuals）的内存、通信和计算成本，为从业者提供具体基准参考。 |
| [GP-JEPA: Learning Distributional World Models under Partial Observability with Gaussian Processes](http://arxiv.org/abs/2612.36031v1) | Iain Rice, Finn Dudley et al. | 将高斯过程与 JEPA 架构结合，构建在部分可观测条件下的世界模型，通过不确定性传播实现更鲁棒的预测规划。 |
| [SelfBlock: Self-Block Diffusion for Sequence Modeling](http://arxiv.org/abs/2612.36030v1) | Jiuxiang Gu, Wenzhuo Xu et al. | 引入区块扩散语言模型的自条件机制——噪声区块之间相互条件化，在无需干净前缀的情况下提升生成质量。 |
| [HILT: Hazard-Informed Localized Teaching for Safer Language Models](http://arxiv.org/abs/2612.35995v1) | Bowen Wei, Han Xie et al. | 提出危险感知的局部教学法，识别纠错学习的起点及指导证据来源，提升工具调用 LLM 的安全训练效果。 |

### 🤖 智能体与推理（规划、工具调用、多智能体、思维链）

| 论文 | 作者 | 摘要 |
| :--- | :--- | :--- |
| [LEAH: Jointly Training LLM Agents to Act and Revise Their Harness](http://arxiv.org/abs/2612.36154v1) | Jiangweizhi Peng, Adel Elmahdy et al. | 提出 LLM 智能体联合学习动作策略与 Harness 结构的框架，Harness 可在每一步根据任务需求自适应调整，解决了固定提示方法的局限性。 |
| [Vision-Language-Action Models are Inherent Verifiers: Test-Time-Scaling via Likelihood-Based Visual Prompting](http://arxiv.org/abs/2612.36153v1) | Donghwan Kim, Taewook Kang et al. | 证明 VLA 模型可利用内部似然度进行自验证，无需外部验证器或微调即可实现测试时扩展——这在样本效率方面意义重大。 |
| [The Winner Effect in LLM Multi-Agent Systems](http://arxiv.org/abs/2612.36104v1) | Anpu Li, Wenlan Wei et al. | 研究多智能体会话中历史"胜利"如何影响后续的服从模式，揭示 LLM 多智能体系统中涌现的权力动态。 |
| [Neuro-Symbolic LLM Agents for Social Deduction Games: Belief Tracking under Deception](http://arxiv.org/abs/2612.36094v1) | Chenyuan Zhang, Haochong Luo et al. | 将神经符号推理与显式信念追踪结合用于社交推理，使智能体能在欺骗环境下进行规划，而非依赖启发式策略。 |
| [Who Is Watching Now, LLM or Human? How People Supervise AI Agents Once Approval Is Automated](http://arxiv.org/abs/2612.36092v1) | Zihan Chen, Di Zhu et al. | 研究当 LLM 分类器自动化审批决策时的人类监督行为，揭示"审批疲劳"现象及其对人机协作的影响。 |
| [VE-Coder: Harnessing Coding Agents for Video Editing](http://arxiv.org/abs/2612.36125v1) | Zhaoxi Zhang, Jiangtao Wu et al. | 将通用编码智能体置于指令驱动视频编辑的自适应工作流核心，平衡源内容的保留与请求变更的执行。 |

### 🔧 方法与框架（新技术、基准测试、效率优化）

| 论文 | 作者 | 摘要 |
| :--- | :--- | :--- |
| [TAGGRAPH v2: Hierarchical 5W Filtering for Auditable Agent Memory Retrieval](http://arxiv.org/abs/2612.36145v1) | Yu-Shu Chen, Yu-Jung Liang et al. | 通过可溯源的层级化 Who、What、When、Where、Why 标签扩展智能体记忆索引，保留来源交互记录以供审计，同时提升检索相关性。 |
| [CoverPipe: A New Communication Protocol for Low-Bandwidth Pipeline Parallelism](http://arxiv.org/abs/2612.36109v1) | Hyunji Jung, Jinseok Chung et al. | 提出流水线并行通信的极致压缩方案，解决分布式大模型训练中的带宽瓶颈问题。 |
| [BridgeChain: Online Bridge-Evidence Recovery for Constant-Budget KV Cache Compression](http://arxiv.org/abs/2612.36074v1) | Jinhua Cui, Sitong Wang et al. | 恢复多跳推理中被现有查询感知 KV 压缩丢弃的下游"桥接证据"，实现恒定预算压缩而无性能损失。 |
| [ARTISAN: Unlocking LLM Kernel Optimization on Hardware Agents Have Yet to Master](http://arxiv.org/abs/2612.36066v1) | Yufan Du, Xuanfei Ren et al. | 使 LLM 智能体能够自动获取硬件特定的 kernel 优化知识，弥合通用 LLM 能力与加速器定制调优之间的差距。 |
| [Agentic Optimization for Hardware-Aware Large Language Model Compression](http://arxiv.org/abs/2612.36110v1) | Yingbing Huang, Tharun Adithya Srikrishnan et al. | 将 LLM 压缩（量化、KV-cache、稀疏注意力）框架为智能体优化问题，跨模型与工作负载联合优化质量与推理效率。 |

### 📊 应用（垂直领域、多模态、代码生成）

| 论文 | 作者 | 摘要 |
| :--- | :--- | :--- |
| [MedPreceptor: Decoupled Process Supervision for Active Clinical Inquiry in Multi-Turn Medical Consultations](http://arxiv.org/abs/2612.36143v1) | Lili Wu, Lingyun Wu et al. | 将过程监督从 Doctor LLM 解耦，用于医疗咨询中的主动临床询问，无需微调主模型即可减少重复提问与过早诊断。 |
| [SpeechDecisionBench: Evaluating Structured Decisions from Speech](http://arxiv.org/abs/2612.36113v1) | Zefang Liu, Rongqing Huang et al. | 引入语音到决策的基准评测，评估口语系统是否能做出恰当决策，填补了现有语音基准聚焦识别而非决策的空白。 |
| [MicroAgent: Agentic Learning for Microstructure Quantification from Diffusion MRI](http://arxiv.org/abs/2612.36086v1) | Jialan Zheng, Zihan Li et al. | 将物理信息智能体学习应用于扩散 MRI 分析，自适应选择输入表征、架构与训练策略，提升微观结构量化效果。 |
| [CK-Red: Red-Teaming Voice Agents with Spoken Multi-Turn Attacks](http://arxiv.org/abs/2612.36128v1) | Raaghav Raaj, Shashij Gupta et al. | 使用自适应口语多轮攻击对九家厂商的十二个语音智能体进行测试，每次拒绝后切换策略，揭示现实语音助手部署中的漏洞。 |
| [HoneyAgent: When Do Deception Tripwires Reveal Hijacked LLM Agents?](http://arxiv.org/abs/2612.36015v1) | Kaysarul Anas Apra, Md. Hasibul Hasan et al. | 提出欺骗绊索（decoys，仅被劫持智能体触发的诱饵）作为检测读取攻击者控制内容的被入侵 LLM 智能体的信号。 |
| [Graph Diffusion Generates Biological Pathways Supported by Independent Transcriptomic Evidence](http://arxiv.org/abs/2612.36060v1) | Lennart Benedikt Otte, Christer Hogstrand et al. | 使用图扩散生成代谢通路候选，联合建模基因、酶与代谢物，并通过独立的转录组证据进行验证。 |
| [Skill Modulates Coaching Language in Embodied Motor Learning](http://arxiv.org/abs/2612.35977v1) | Mariah Schrum, Srijan Srivatsa et al. | 为具身运动学习中教练语言随学员技能水平实时适配提供了定量证据，为自适应辅导系统设计提供参考。 |

---

## 3. 研究趋势信号

今日投稿揭示多个汇聚趋势。**智能体化系统**占据主导，涵盖 Harness（LEAH）、记忆（TAGGRAPH v2）、视频编辑（VE-Coder）、医疗咨询（MedPreceptor）及硬件优化（ARTISAN、Agentic Optimization）。**安全与隐私**成为关键主题：提示注入漏洞、语音智能体红队攻防、欺骗检测凸显了 LLM 能力与鲁棒部署之间的差距。**测试时扩展**（视觉-语言-动作论文）标志着从训练密集型计算分配向推理时策略的范式转变。**多智能体社交动态**——赢家效应、社交推理游戏——表明研究兴趣正从单智能体基准扩展到涌现行为。最后，**混合架构**（扩散 + Mamba、神经符号 + LLM）表明纯 Transformer 方案正在让位于针对特定推理需求定制的可组合设计。

---

## 4. 深度阅读推荐

1. **[LEAH: Jointly Training LLM Agents to Act and Revise Their Harness](http://arxiv.org/abs/2612.36154v1)**  
   本文针对当前 LLM 智能体的根本局限——刚性提示结构无法适应变化的任务需求——提出了优雅的解决方案：联合训练动作策略与 Harness 结构本身。这一思路有望重塑生产级智能体系统的设计方式，是所有智能体开发者的必读之作。

2. **[Vision-Language-Action Models are Inherent Verifiers: Test-Time-Scaling via Likelihood-Based Visual Prompting](http://arxiv.org/abs/2612.36153v1)**  
   测试时扩展代表了从昂贵的微调向推理时计算的范式转变。发现 VLA 模型本身已包含可利用的验证能力——通过似然度提示激活——具有直接的实践意义，并开辟了新的研究方向。

3. **[Neuro-Symbolic LLM Agents for Social Deduction Games: Belief Tracking under Deception](http://arxiv.org/abs/2612.36094v1)**  
   这项工作在令人信服的应用场景中桥接了神经符号 AI 与现代 LLM。欺骗环境下的显式信念追踪与规划解决了基于提示的智能体的关键弱点，其框架可迁移至其他高风险推理任务。

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*
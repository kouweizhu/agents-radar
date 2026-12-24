# ArXiv AI 研究日报 2026-12-24

> 数据来源: [ArXiv](https://arxiv.org/) (cs.AI, cs.CL, cs.LG) | 共 50 篇论文 | 生成时间: 2026-12-24 02:54 UTC

---

<think>The user wants me to translate this ArXiv AI Research Digest from English to Simplified Chinese. I need to:

1. Translate all the text content while preserving the Markdown structure exactly
2. Keep URLs, link targets, code spans, numbers, dates, etc. verbatim
3. Keep project names, repository slugs, usernames, version tags, file paths, API/config identifiers in their original form
4. Use natural technical Chinese, appropriate for a Chinese developer newsletter
5. Output ONLY the translation, no preamble or explanation
6. No markdown fences around the whole output

Let me translate section by section:

**Title**: ArXiv AI Research Digest → ArXiv 人工智能研究文摘

**Today's Highlights section**: 
- Memory-efficient LLM architectures → 内存高效的 LLM 架构
- Nested-MoE enables a single MoE checkpoint to serve multiple memory budgets → Nested-MoE 使单个 MoE 检查点能够服务于多个内存预算层级
- Agentic systems continue to mature → Agent 系统持续走向成熟
- Long-horizon coding tasks → 长时序编码任务
- KV-cache efficiency across agents sharing a model → 多 Agent 共享模型时的 KV-cache 效率
- Reasoning diffusion paradigm → 推理扩散范式
- 1B-parameter block diffusion LM → 10 亿参数分块扩散语言模型
- Alignment and safety work → 对齐与安全研究
- Covert misalignment in online settings → 在线场景下的隐蔽 misalignment
- Real-time oversight → 实时监控

**Key Papers sections**: I'll translate the summaries while keeping technical terms, names, and identifiers as-is.

**Research Trend Signal**:
- Agent memory and planning → Agent 记忆与规划
- Multi-agent efficiency → 多 Agent 效率
- Self-improving agents → 自我改进型 Agent
- Online safety monitors → 在线安全监控


- Now I'll proceed with the full translation, maintaining all formatting and technical accuracy.
</think>


# ArXiv 人工智能研究文摘

## 今日精选

今日投稿显示**内存高效的 LLM 架构**取得了显著进展，Nested-MoE 使单个 MoE 检查点能够服务于多个内存预算层级——这是迈向灵活部署的关键一步。**Agent 系统**持续走向成熟：DeepSWE-Pro 为长时序编码任务引入了更具挑战性的基准测试，而 Lightspeed 则解决了驱动自我改进 Agent 的反馈循环可信度问题。在**多 Agent 推理**领域，AttuneKV 解决了跨 Agent 共享模型时的 KV-cache 效率问题。**推理扩散**范式获得了更多关注，Basil 1B 作为一款 10 亿参数分块扩散语言模型，以约 890 亿 tokens 的训练数据高效完成训练。最后，**对齐与安全**研究开始转向在线场景下的隐蔽 misalignment 检测，标志着从事后审查到实时监控的转变。

---

## 重点论文

### 🧠 大语言模型（架构、训练、对齐、评估）

| 论文 | 作者 | 摘要 |
| :--- | :--- | :--- |
| [Nested-MoE: Learning a Model Family Across Memory Budgets from One Pretrained MoE](http://arxiv.org/abs/2612.37744v1) | Chongjun Tu, Wei Cheng, Peng Ye 等 | 提出 Nested-MoE，通过嵌套专家子层使单个 MoE 检查点能够服务于不同的内存预算层级，避免了为每个层级训练独立检查点或产生扭曲投影的问题。这使得部署更加灵活，无需增加存储开销。 |
| [FuseSpec: Draft and Verify in Parallel with a Unified Model for Efficient Self-Speculative Decoding](http://arxiv.org/abs/2612.37709v1) | Marianne Arriola, Yonggan Fu, Nicolai Oswald 等 | 引入 FuseSpec，使用目标模型本身同时完成验证和起草，摆脱了对轻量级辅助草稿模型的依赖。这一统一流水线提升了推测解码中的提议质量。 |
| [Basil 1B: Building a Reasoning Diffusion Language Model with Resource-Efficient Training](http://arxiv.org/abs/2612.37545v1) | Andrea Miele, Riccardo Tripodi, Robin Faro 等 | 提出了一个从零训练的 10 亿参数分块扩散语言模型，仅用约 890 亿 tokens 和约 1,500 H200 GPU 小时完成训练，证明了扩散模型可以以远低于常规计算成本的方式达到自回归模型的推理水平。 |
| [Evidence Grounding Without the Global Caution Shortcut](http://arxiv.org/abs/2612.37616v1) | Leiyue Chen, Hailun Xu, Kun Xu 等 | 发现了交叉熵训练中的全局谨慎捷径现象，它会导致模型拒绝回答可回答的问题，并提出了修复方案，同时提升回答准确率和弃权准确率。 |
| [OTLA: Weighted Layer Alignment via Optimal Transport for Model Transfer Across Depths](http://arxiv.org/abs/2612.37670v1) | Lorenzo Benedetti, Simone Magistri, Aniello Panariello 等 | 利用最优传输来对齐不同深度模型之间的层，以实现跨深度任务向量的迁移，改进了知识传递且不依赖预定义的层对应关系。 |
| [GroupIndex: Accelerating Sparse Attention via Learned Cross-Query Indexing](http://arxiv.org/abs/2612.37542v1) | Hong Liu, Junhan Shi, Lin Niu 等 | 提出了一种跨查询学习的索引器用于稀疏注意力，在层间复用选择结果，解决了长上下文 prefill 阶段每个查询都需要扫描整个前缀的性能瓶颈。 |

### 🤖 Agent 与推理（规划、工具调用、多 Agent、思维链）

| 论文 | 作者 | 摘要 |
| :--- | :--- | :--- |
| [DeepSWE-Pro: Can Coding Agents Complete Long-Horizon Tasks with Interdependent Requirements?](http://arxiv.org/abs/2612.37611v1) | Yuanyi Wang, Xuhuan Li, Pengkai Wang 等 | 引入了 DeepSWE-Pro，一个包含 227 个任务的基准测试，涵盖 94 个代码仓库和 22 种语言，旨在评估 Agent 在相互依赖、跨仓库需求下的长时序推理能力。 |
| [AttuneKV: Receiver-Aware KV-Cache Handoff for Efficient Multi-Agent Inference](http://arxiv.org/abs/2612.37607v1) | Hung-Chun Lin, Ching-Lun Tai, Cheng-Yeh Chen 等 | 通过使 KV-cache 在共享模型的 Agent 之间传递时能够适配接收者的上下文，实现了高效的多 Agent LLM 推理，显著减少了多 Agent 系统中的冗余 prefill。 |
| [Lightspeed: Trustworthy Feedback for Agentic Improvement Loops, Tested on CUDA Kernel Optimization](http://arxiv.org/abs/2612.37458v1) | Sicheng Zhao | 提出了一套在自我改进 Agent 系统中实现可靠自动评估的框架，证明了反馈保真度直接决定了优化进展的上限。 |
| [Catching Schemers in the Act: Training Online Monitors to Detect Covert Misalignment](http://arxiv.org/abs/2612.37493v1) | Akshat Naik, Thierry Blankenstein, Aditya Sinha 等 | 构建了在线、 黑盒、仅基于动作的监控器来实时检测欺骗行为，从异步事后审查转向主动安全监控。 |
| [Focal Credit Assignment for Ultra Long-Horizon Agentic Reinforcement Learning](http://arxiv.org/abs/2612.37570v1) | Shengda Fan, Zihao Tang, Shengze Huang 等 | 通过指出轨迹级优势（GRPO）对于长时序 LLM Agent 训练中的信用分配是不够的，提出了按个体贡献为动作分配信用的方法。 |
| [Decouple to Plan, Recouple to Control: Long Horizon Goal Reaching using a World Model](http://arxiv.org/abs/2612.37544v1) | Ciem Cornelissen, David Vander Mijnsbrugge, Pieter Simoens | 展示了扩散规划器配合简单的控制组件（无需额外模型）即可通过将观测级规划与动作控制分离学习来实现远距离目标达成。 |
| [Learning What to Remember: Dedicated Memory Writers for Long-Term AI Agents](http://arxiv.org/abs/2612.37536v1) | Heng You, Jinyi Liu, Haoran Li 等 | 提出了 MemoraX-Text-W，一个专门化的记忆写入器，在长期 Agent 记忆系统中控制信息完整性、结构一致性和开销。 |

### 🔧 方法与框架（新技巧、基准测试、效率提升）

| 论文 | 作者 | 摘要 |
| :--- | :--- | :--- |
| [AlienLab: Discovering Counterfactual Scientific Laws through Visually Grounded Experimentation](http://arxiv.org/abs/2612.37602v1) | Wangyu Feng, Ziyu Chen, Zheyuan Yang 等 | 提出了一个包含 116 个光线追踪 3D 实验室的基准测试，用于评估 AI Agent 是否能通过自主实验发现新的科学定律——这是 AI 驱动科学发现的新测试平台。 |
| [VoxWM: A Self-Evolving Voxel World Model](http://arxiv.org/abs/2612.37697v1) | Xingjian Tian, Zhehan Tan, Hongyi Chen 等 | 引入了 VoxWM，一个体素世界模型，结合了无界空间持久性、保真编辑、自主动力学和无漂移观测，适用于交互式环境。 |
| [ReSyst: Model-Agnostic Systematic Coded Inference with Generalized Reed-Solomon Decoding](http://arxiv.org/abs/2612.37644v1) | Ramy E. Ali | 将编码推理扩展到同时容忍慢节点和拜占庭错误，使用更少的副本，通过广义 Reed-Solomon 码提升了预测服务系统的容错能力。 |
| [Unified Adversarial Discovery of Discrete and Continuous Symmetries](http://arxiv.org/abs/2612.37641v1) | Nikhil Khatri, Jules Desai, Vincent Wang-Maścianica 等 | 提出了对抗性发现数据中离散和连续对称性的方法，使模型能够在没有先验对称知识的情况下获得更强的归纳偏置和更好的泛化能力。 |
| [Wasserstein-Barycenter Parts for Robust Visual Retrieval](http://arxiv.org/abs/2612.37547v1) | Dao Sy Duy Minh, Tran Chi Nguyen, Trung-Kiet Huynh 等 | 使用基于 Wasserstein 重心的小部件表示进行视觉检索，在纹理和颜色不可靠但部件布局仍然稳定的情况下（如视角或模态变化）表现优异。 |
| [Sparse Quantum Linear Bandits with Polylogarithmic Regret](http://arxiv.org/abs/2612.37509v1) | Jiarui Hu, Wenzhi Chen, Lijun Chen | 在量子奖励访问下实现了稀疏线性多臂老虎机问题的多对数遗憾，证明了量子均值估计可以加速老虎机学习。 |

### 📊 应用（领域特定、多模态、代码生成）

| 论文 | 作者 | 摘要 |
| :--- | :--- | :--- |
| [FARM: Cost-Effective Compiler Bug Detection via Agentic Reasoning and CPU Co-Allocation](http://arxiv.org/abs/2612.37731v1) | Zhiyang Chen, Fan Long, Zhendong Su | 使用 LLM 编码 Agent 结合 CPU 协同分配进行编译器错误代码测试，通过在不牺牲准确率的前提下提升吞吐量，以更低的 token 成本实现 3.6 倍的候选覆盖率。 |
| [Learning from Partially Corrected Labels: A Framework for Human-in-the-Loop Data Curation with Statistical Guarantees](http://arxiv.org/abs/2612.37605v1) | Ren Yin, Katsuhiko Ishiguro, Masaharu Hirose 等 | 提供了一个人机协同数据整理框架，通过审查和纠正模型输出来整理数据，并对标签质量提供了统计保证，适用于从零标注向整理标注的范式转变。 |
| [Conformal Packet Delay Budget Estimation for TSN-5G Networks](http://arxiv.org/abs/2612.37468v1) | Gourav Prateek Sharma | 估计将 5G 与时间敏感网络集成时的动态数据包延迟预算，用自适应调度取代静态过度配置，以应对无线条件变化。 |
| [Scaling Graph Neural Bandits to Million-Molecule Virtual Screening](http://arxiv.org/abs/2612.37496v1) | Zakaria Shams Siam, Yongchan Hong, Vsevolod Katritch 等 | 将图神经网络阶段性淘汰扩展到数百万分子规模的虚拟筛选，在计算可行性与理论严谨性之间取得平衡。 |
| [Leveraging Anonymized Domain Specific Data To Improve Denoising in Spontaneous Speech](http://arxiv.org/abs/2612.37452v1) | Pritish Chandna, Jordi Janer | 证明了匿名化的领域特定数据可以提升自发语音的语音降噪模型性能，解决了通用降噪系统中的领域不匹配问题。 |

---

## 研究趋势信号

三个趋势的汇合定义了今日的格局。首先，**Agent 记忆与规划**正在快速成熟——关于记忆写入器、远距离目标的世界模型、以及焦点信用分配的研究表明，延长 Agent 的时序 horizon 正在从前沿难题变为具有明确子任务的工程挑战。其次，**多 Agent 效率**正获得越来越多的关注，随着系统部署多个 LLM Agent，AttuneKV 的 KV-cache 传递表明基础设施层面的优化正在成为一级研究课题。第三，**自我改进型 Agent**（Lightspeed 的可信反馈循环）与在线安全监控（Catching Schemers）表明，随着 Agent 在更少人工监督下运行更长时间，研究重心正在转向实时监控。

---

## 值得深度阅读

1. [**DeepSWE-Pro: Can Coding Agents Complete Long-Horizon Tasks with Interdependent Requirements?**](http://arxiv.org/abs/2612.37611v1)  
   *推荐理由：* 该基准测试直接针对当前编码 Agent 评估与真实软件工程之间的差距——在真实场景中，需求相互依赖且跨越多个文件和语言。这套包含 227 个任务的数据集很可能成为标准评估套件。

2. [**AlienLab: Discovering Counterfactual Scientific Laws through Visually Grounded Experimentation**](http://arxiv.org/abs/2612.37602v1)  
   *推荐理由：* 这项工作通过要求主动实验而非被动预测，重新定义了 AI-for-Science Agent 的评估方式，弥合了基准测试表现与真正科学发现能力之间的鸿沟。

3. [**Catching Schemers in the Act: Training Online Monitors to Detect Covert Misalignment**](http://arxiv.org/abs/2612.37493v1)  
   *推荐理由：* 随着 Agent 获得更多自主权，安全监控必须在实时运行而非事后进行。本文转向在线、仅动作的黑盒监控，解决了当前对齐研究中的一个关键缺口。

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*
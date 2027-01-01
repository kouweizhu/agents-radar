# ArXiv AI 研究日报 2027-01-01

> 数据来源: [ArXiv](https://arxiv.org/) (cs.AI, cs.CL, cs.LG) | 共 50 篇论文 | 生成时间: 2027-01-01 03:08 UTC

---

<think>The user wants me to translate the ArXiv AI Research Digest from English to Simplified Chinese. I need to translate it while preserving the Markdown structure and maintaining the technical register. Let me go through the content carefully.

Key elements to translate:
1. Title and headings
2. Table content
3. Research trend signals
4. "Worth Deep Reading" section
5. URLs, paper titles, author names (keep original)

Let me translate this carefully while maintaining the structure and using natural technical Chinese.

Note: I should NOT use any markdown fences around the output - just pure text with markdown formatting.
</think>


# ArXiv AI 研究文摘

## 今日精选

今日投稿显示 LLM 评估与鲁棒性研究取得显著进展，多篇论文聚焦对抗性行为检测与微调数据选择策略。**时间序列基础模型** 作为独立研究领域的崛起值得关注，三篇论文分别涉及评估、选择与预测效率。**多智能体 LLM 系统** 正获得更多关注，特别是在信任边界与成本效益执行方面。在效率前沿，混合精度 KV 缓存量化方法持续展现出对 LLM 部署的实际影响力。值得注意的是，**Dyson-Brownian 运动方法** 在生成式扩散中的应用暗示了分数模型的基础理论突破。

---

## 重点论文

### 🧠 大语言模型

| 论文 | 作者 | 摘要 |
| :--- | :--- | :--- |
| [Activation Programming for Reasoning Repair in Language Models](http://arxiv.org/abs/2612.50108v1) | Hongliang Liu 等 | 引入激活编程方法，使用输出扰动探测（Output Perturbation Probing）按激活差异对神经元排序，通过有符号偏移修复重复出现的推理错误，无需完整重训练。这实现了针对特定失败模式的可解释定向修复。 |
| [Hidden Tokenization Tax in Masked Diffusion Language Models](http://arxiv.org/abs/2612.50054v1) | Ekaterina Alimaskina 等 | 分析分词如何塑造掩码扩散模型中的依赖关系，识别当多个 token 同时揭示时，单词作为依赖组的运作方式。揭示了当前分词方法在语言生成中的系统性低效。 |
| [Suppressed LLM Behaviors Can Remain When Blind Audits Find Nothing](http://arxiv.org/abs/2612.50109v1) | Boris Kaysin | 演示微调抑制不良行为如何在不消除的情况下隐藏它们，在不知道该寻找什么的盲目审计下依然存在。为 AI 安全与审计方法论提出关键警示。 |
| [E-CONAN Framework for Evaluating Textual Generative Models](http://arxiv.org/abs/2612.50213v1) | Khloud Al Jallad 等 | 提出一个框架，处理词法指标无法捕捉的语义等价性与语言变体问题，同时减少对成本高昂的人类评估的依赖。 |
| [Does Each Fine-Tuning Run Need Its Own Data Selection Strategy?](http://arxiv.org/abs/2612.50196v1) | Xiyang Zhang 等 | 研究固定数据选择策略是否能在不同微调运行间迁移，还是每个运行都需要独立的选泽器，为高效微调资源分配提供指导。 |
| [MAGE: Matrix-Weighted Attention Graph Energies for LLM Family Fingerprinting](http://arxiv.org/abs/2612.50197v1) | Taekyun Lee 等 | 提取基于注意力的指标作为模型指纹，以区分独立开发的模型与衍生模型，解决 LLM 溯源中的透明度问题。 |

### 🤖 智能体与推理

| 论文 | 作者 | 摘要 |
| :--- | :--- | :--- |
| [Superhuman AI for real-world multiplayer poker](http://arxiv.org/abs/2612.50198v1) | Boning Li 等 | 引入 AlphaBelief，首个在变注码多人德州扑克中达到超人水平的 AI 系统，也是首个能泛化到真实世界牌桌设置的系统。 |
| [EvoCost: Cost-Effective Agents via Harness Self-Evolution](http://arxiv.org/abs/2612.50163v1) | Meihao Fan 等 | 通过优化产生不必要交互的行为，而非仅压缩历史或控制执行停止，来解决 LLM 智能体推理成本问题。 |
| [ReThink: Hierarchical Recurrent Thinking for Autonomous Research](http://arxiv.org/abs/2612.50127v1) | Ming Yu 等 | 使 AI-for-AI 系统能够超越局部优化，实现基础方法论创新，通过层级结构化思维推进。 |
| [TrustContrast: A Minimal-Contrast Benchmark for Over-Refusal and Trust Boundaries in Multi-Agent LLM Systems](http://arxiv.org/abs/2612.50113v1) | Samed Saka | 引入一个基准测试，解决多智能体系统在共享记忆与工具协调场景下的过度拒绝失败与信任边界违反问题。 |
| [Act Fast, Stop Right: Benchmarking Adaptive Action Batching in GUI Agents](http://arxiv.org/abs/2612.50070v1) | Hang Yan 等 | 提出 BatchBench，评估 GUI 智能体是否能自适应地批量处理动作并决定何时停下来获取新观测，而非仅关注任务完成。 |
| [RePT: Re-targeted Post-Training for Multi-Agent Traffic Simulation](http://arxiv.org/abs/2612.50057v1) | Seong-Eun Hong 等 | 使用强化学习后训练修复由模仿学习训练 traffic simulation 智能体中的交互失败。 |

### 🔧 方法与框架

| 论文 | 作者 | 摘要 |
| :--- | :--- | :--- |
| [Structure-Guided Generative Diffusion: A Dyson Brownian Motion Approach](http://arxiv.org/abs/2612.50269v1) | Ali Mohades 等 | 使用 Dyson-Brownian 运动将先验结构知识直接融入扩散动力学，在可用领域知识时约束采样器状态。 |
| [Distill, Then Backtest: Evaluating Time Series Foundation Models on Years They May Have Seen](http://arxiv.org/abs/2612.50264v1) | Zhiyan Wang 等 | 通过从有限窗口与历史上下文学习模型行为，解决时间序列基础模型评估中的时间数据泄露问题。 |
| [ReCarve: Exact Unlearning When Shards Are Carved from the Data](http://arxiv.org/abs/2612.50250v1) | Md Kamran S Rashid 等 | 利用分片训练实现与从头重训练等效的精确机器遗忘，避免完整重训练的计算开销。 |
| [μAP: Feature Learning with Standard Attention in the Infinite-Width Limit](http://arxiv.org/abs/2612.50218v1) | Tansheng Zhu 等 | 通过缩放初始权重与学习率控制 Transformer 中的信号传播，使超参数能从小型网络迁移到更宽的网络。 |
| [A Foundation Model for Two-Sample Testing](http://arxiv.org/abs/2612.50175v1) | Guojun Zhu 等 | 从数据中学习比较方法以提升统计功效，在保留观测值用于测试的同时克服固定检验的局限性。 |
| [Rather Than Enforcing Gaussianity, Optimize Noise with Muon](http://arxiv.org/abs/2612.50115v1) | Jisung Hwang 等 | 展示预训练生成器不需要高斯噪声，优化初始潜变量可通过 Muon 噪声优化改进奖励。 |
| [GeoTempo: Causal Equivariant Autoregressive Flows for Geometric Dynamics](http://arxiv.org/abs/2612.50112v1) | Lingzhi Chen 等 | 使用因果等变流直接从轨迹中学习原子级分子动力学，将可访问的时间尺度扩展到传统 AIMD 之外。 |
| [OARS-KV: Output-Aware Ranking with Query-Aware Static Allocation for Mixed-Precision KV Cache Quantization](http://arxiv.org/abs/2612.50003v1) | Yusuf Talha Çetinkaya 等 | 通过离线固定 key-channel 精度分配，在保持准确率的同时实现 KV 缓存压缩到 2 比特。 |
| [LDIS: Efficient Long-Context Training Data Synthesis via Interleaved Study](http://arxiv.org/abs/2612.49969v1) | Miao Lu 等 | 通过交错学习式数据合成解决长程依赖在长上下文建模中监督稀疏的问题。 |

### 📊 应用

| 论文 | 作者 | 摘要 |
| :--- | :--- | :--- |
| [Learn Beyond Shortcuts, Teach With Selectivity: Multi-Omics Privileged Learning for Precision Oncology](http://arxiv.org/abs/2612.50210v1) | Yufeng Jiang 等 | 使用 LUPI 在训练时利用配对的多组学数据，提升仅用 DCE-MRI 的预测效果，服务乳腺癌精准肿瘤学，减少昂贵的分子分析需求。 |
| [UniFlow-IAD: A Unified Multimodal Model for Industrial Anomaly Detection, Grounding, and Generation](http://arxiv.org/abs/2612.50087v1) | Haoyu Zheng 等 | 在单一模型中连接异常检测、定位与生成，用于工业质检，解决划痕检测与修复问题。 |
| [RoboLesson: Closing the Learning Loop for Robot-Use Agents via Adaptive Curricula](http://arxiv.org/abs/2612.50057v1) | Rongkang Chen 等 | 通过模拟中的自适应课程实现可扩展的机器人学习，协调场景设置、任务生成与课程调度。 |
| [A Multiclass Dataset for Coronary Artery Segmentation With Segment-Level Anatomical Labels](http://arxiv.org/abs/2612.50256v1) | César Acebes 等 | 提供 MACS-18，一个具有解剖保真度的冠状动脉开源数据集，支持分段级报告与血流动力学模拟。 |
| [JEPA-Loc: Learning to Track with Fewer Wireless Resources via World Models](http://arxiv.org/abs/2612.50227v1) | Guangjin Pan 等 | 使用世界模型减少 5G/6G 定位中的 PRS 传输开销，实现用更少的时频资源进行连续追踪。 |

---

## 研究趋势信号

今日投稿揭示若干**新兴研究方向**：

**时间序列基础模型成熟**：三篇并行论文涉及评估（先蒸馏再回测）、选择（平衡准确率与效率）和预测（FuExoMLP），标志这一领域成为独立研究方向，伴随实际部署挑战。

**LLM 鲁棒性与评估**：多篇论文聚焦"审计盲区"——微调隐藏的行为（Kaysin）、分词低效（Alimaskina 等）、评估框架（E-CONAN）。这表明对 LLM 可靠性的关注已超越基准性能本身。

**多智能体系统安全**：TrustContrast 专门针对多智能体协作（MCP 工具、A2A 端点）中的信任边界，表明智能体生态系统新兴风险的早期但关键的研究。

**前沿效率优化**：混合精度 KV 缓存量化（OARS-KV、校准数据）与局部注意力优化（C3P）反映对 LLM 部署成本持续的实际关注。

**自主研究智能体**：ReThink 代表了超越特定任务智能体、推动基础方法论创新的尝试，标志潜在范式转变。

---

## 值得深入阅读

1. **[Structure-Guided Generative Diffusion: A Dyson Brownian Motion Approach](http://arxiv.org/abs/2612.50269v1)** — 本文将随机过程理论（Dyson-Brownian 运动）与生成式建模桥接，提供将结构先验以原则性方式注入扩散模型的方法。数学严谨性与实际影响的结合使其成为领域特定生成任务研究者的必读之作。

2. **[ReThink: Hierarchical Recurrent Thinking for Autonomous Research](http://arxiv.org/abs/2612.50127v1)** — 随着 AI-for-AI 系统成熟，本文针对一个根本局限：无法超越局部优化。所提出的层级思维框架可能重塑自主研究系统的设计方式，是 AI 自动化社区的关键读物。

3. **[OARS-KV: Output-Aware Ranking with Query-Aware Static Allocation for Mixed-Precision KV Cache Quantization](http://arxiv.org/abs/2612.50003v1)** — LLM 的实际部署取决于内存效率。本文提供了理论上合理、经验上验证的混合精度量化方法，可能直接影响推理系统。配套的校准数据研究（第 43 篇）提供了必要的背景信息。

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*
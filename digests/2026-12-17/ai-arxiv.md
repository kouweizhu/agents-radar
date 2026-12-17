# ArXiv AI 研究日报 2026-12-17

> 数据来源: [ArXiv](https://arxiv.org/) (cs.AI, cs.CL, cs.LG) | 共 50 篇论文 | 生成时间: 2026-12-17 02:44 UTC

---

<think>The user wants me to translate this ArXiv AI Research Digest from English to Simplified Chinese. I need to:
1. Output ONLY the translation, no preamble or explanation
2. Preserve the Markdown structure exactly
3. Keep URLs, technical terms, code references, etc. in their original form
4. Use natural technical Chinese register

Let me translate section by section:

Title: ArXiv AI Research Digest - December 17, 2026
This becomes: ArXiv AI 研究文摘 - 2026年12月17日

Then the highlights, key papers (tables), trend signal, and worth deep reading sections.

Let me carefully translate while maintaining the technical Chinese register and preserving all formatting.
</think>


# ArXiv AI 研究文摘

## 2026年12月17日

---

## 1. 今日要闻

今天的投稿揭示了一个显著趋势：**高效、专精的 AI 系统正在成为主流**。小型语言模型（仅数亿参数）已被证明能够胜任胸部 CT 报告生成任务，挑战了"领域任务必须用大模型"的假设。安全领域取得进展，**Tcell** 提出梯度对齐方法，用于防御有害微调攻击——随着微调即服务（fine-tuning-as-a-service）的普及，这一安全问题愈发关键。**Agent 研究**日趋成熟，出现了递归自我改进框架（NavRSI）和自主进化 Agent，这些 Agent 无需依赖显式自我诊断即可从失败中学习。值得注意的是，世界模型已展现出对物理规律的涌现式理解，这引发了对 AI 科学家在模拟环境中生成假说的可能性的思考。记忆系统暴露了**上下文相关指代**的持续挑战——系统会将不同说话者使用的相同关系词（如"我妈妈"）混淆。

---

## 2. 重点论文

### 🧠 大语言模型（架构、训练、对齐、评估）

| 论文 | 作者 | 摘要 |
| :--- | :--- | :--- |
| [Tcell: Mitigating Harmful Fine-tuning for Large Language Models via Gradient Alignment](http://arxiv.org/abs/2612.25747v1) | T. Huang, V. Shejwalkar, O. Chang et al. | 提出梯度对齐方法来防御针对大语言模型的有害微调攻击，解决了微调即服务平台普及带来的关键安全漏洞。 |
| [Smaller, Cheaper, Faster: Small Language Models Are Competent Chest CT Report Generators](http://arxiv.org/abs/2612.25678v1) | M. Chaudhary, R. Anirudh, J.J. Thiagarajan et al. | 证明数亿参数级别的语言模型在胸部 CT 报告生成任务上可与 42 亿参数模型相媲美，揭示了医学应用中哪些效率权衡是可接受的。 |
| [Numeral Base Determines the Fourier Features of Language Models](http://arxiv.org/abs/2612.25743v1) | A. Yıldırım, P. Lutz, A. Geiger | 揭示了在十进制数字上训练的语言模型会发展出与数字进制匹配的傅里叶特征（周期为 10、5、10/3 等），为数值表示提供了理论支撑。 |
| [Beyond Gaussian and Dirichlet β-VAEs: Critical Thresholds for the Local Stability of Posterior Collapse](http://arxiv.org/abs/2612.25602v1) | D. Doutsas, B. Figliuzzi | 将后验坍缩理论从高斯 VAE 扩展到更广泛的分布，建立了潜在表示何时变得无信息量的临界 β 阈值。 |
| [A Theory of the Effect of Overparameterization on the Loss of Plasticity in Continual Learning](http://arxiv.org/abs/2612.25645v1) | H.T. Kim, M. Ghasemi | 理论分析了过参数化网络在持续学习中丧失可塑性的原因，对终身学习系统具有指导意义。 |
| [Disagree to Deploy: Discordance Retrieval for Sparse Evaluation of LLMs](http://arxiv.org/abs/2612.25779v1) | Y. Li, J. Xie, Y. Zhang et al. | 识别并纠正稀疏 LLM 评估中的偏差——这种偏差会低估强大的新模型——通过从公开排行榜记录而非完整基准中学习。 |

### 🤖 Agent 与推理（规划、工具调用、多 Agent、思维链）

| 论文 | 作者 | 摘要 |
| :--- | :--- | :--- |
| [PinPatch: Self-Evolving Agent Procedures that Learn from Failure without Self-Diagnosis](http://arxiv.org/abs/2612.25716v1) | J. Zhao, H. Wang, Q. Zha et al. | 使小型 LLM 能够从任务失败中学习，通过使用从演示中诱导出的可执行程序，而非依赖口头化的自我诊断。 |
| [NavRSI: Navigating Multi-Objective Recursive Self-Improvement of Agent Harnesses](http://arxiv.org/abs/2612.25663v1) | C. Liu, Z. Liu, Y. Guo et al. | 解决了在 Agent 适配器（harness）递归自我改进中平衡多个目标的挑战，无需进行权重更新。 |
| [Apriel Agent Preview: Efficient Post-Training for Enterprise Agents](http://arxiv.org/abs/2612.25636v1) | S. Radhakrishna, E. Esakkiraja, M. Hashemi et al. | 提出一种高效的 Agent 后训练方案（约 12,500 GPU 小时），从 260 亿参数基座模型出发，兼顾领域性能与通用能力。 |
| [AgentOrdeal: A Reproducible Benchmark for Security Evaluation of Autonomous AI Agents](http://arxiv.org/abs/2612.25601v1) | S. Garg, A. Sagtani | 引入了一种规范优先的 Agent 安全评估基准，能够在不同工具版本和目标下进行可复现的比较。 |
| [My Mom Is Not Your Mom: Measuring False Merges of Context-Dependent Reference in Agent Memory](http://arxiv.org/abs/2612.25673v1) | A. Rahbar | 揭示了一个关键失效模式：记忆系统会将不同说话者使用的相同关系词（如"我妈妈"）混淆，涉及 50,791 个评估场景。 |

### 🔧 方法与框架（新技术、基准、效率优化）

| 论文 | 作者 | 摘要 |
| :--- | :--- | :--- |
| [OVERTONE: Decoupling Block-Diffusion Proposals from Evolving Autoregressive Backbones](http://arxiv.org/abs/2612.25785v1) | F. Wei, C. Wang, L. Liu | 引入了一个区块扩散提议流，向冻结的 AR 模型增加 <0.3% 的参数，实现灵活的每轮 token 数权衡而无需重写骨干网络。 |
| [Learned Rotations for Low-Bandwidth Pipeline-Parallel GRPO](http://arxiv.org/abs/2612.25732v1) | P. Janson, E. Belilovsky | 通过学习的通信高效模型并行旋转，使大型 LLM 能够在低带宽网络上进行协作强化学习训练。 |
| [Length-Sensitive Sample Compression for Finite VC Classes](http://arxiv.org/abs/2612.25726v1) | J. Zhou, R. Hao, C. Lin | 构建了一种确定性样本压缩方案，适用于所有样本长度，发送无序子集且无需附带信息。 |
| [Quorum: A Multi-Reference Benchmark for Egocentric Video Captioning](http://arxiv.org/abs/2612.25726v1) | D. Zhao, J. Chen, Z. Li et al. | 通过多参考标注解决第一人称视频描述中事件边界的歧义问题，对机器人策略训练至关重要。 |
| [In search of a definition of importance: Do attributions capture it?](http://arxiv.org/abs/2612.25620v1) | A. Marcu, J. Hare, A. Catulli et al. | 系统性地检验归因方法究竟捕获了什么，通过显式建模其隐含的"重要性"定义来实现。 |

### 📊 应用（领域专精、多模态、代码生成）

| 论文 | 作者 | 摘要 |
| :--- | :--- | :--- |
| [HistoRefiner: Environment Reasoning on Cross-Patch Tissue Structures for Histopathology Segmentation Refinement](http://arxiv.org/abs/2612.25778v1) | Y. Cao, B. Wang, Y. Cao et al. | 通过对组织结构的上下文推理解决病理图像分割中的类别混淆和跨切片不一致问题。 |
| [Web-VLA: Pretraining Generalist Vision-Language-Action Models on In-the-Wild Internet Videos](http://arxiv.org/abs/2612.25745v1) | F. Jiang, Y. Wang, Y. Wang et al. | 利用开放的互联网视频预训练 VLA 模型，克服了机器人数据源在规模和多样性上的局限。 |
| [ECG-CAST: Pretraining an ECG Foundation Model on Machine-Generated Interpretations](http://arxiv.org/abs/2612.25692v1) | N. Hadidi, M. Yuan, J.C. Kao et al. | 证明常规机器生成的 ECG 解读可有效监督 ECG 基础模型的预训练，采用 S4 架构处理 709,587 条 MIMIC-IV-ECG 记录。 |
| [What does it cost an AI reviewer to find a bug?](http://arxiv.org/abs/2612.25690v1) | T.K. Sharma | 量化了 AI 代码审查员在评论限制下发现 bug 所需的推理代价，测试了 7 个模型在 230 个 Pull Request 上的表现。 |
| [MITE: Mutual Information Tracking with Event Cameras](http://arxiv.org/abs/2612.25667v1) | D. Dirnfeld, X. Xie, E. Learned-Miller | 提出了事件相机跟踪互信息的低复杂度方法，实现高速、低带宽视觉以支持 SLAM 和导航。 |
| [Frozen RNA Foundation Models Already Generalize: On-Policy Iterative Refinement with Vizsla](http://arxiv.org/abs/2612.25654v1) | Q. Zhou | 表明一个解码器可以在不更新权重的情况下从冻结的 RNA 模型中提取可迁移的折叠模式，实现对新蛋白质家族的泛化。 |

---

## 3. 研究趋势信号

今天的论文集释放了若干前沿方向的信号。**效率优先的设计**正在加速：小型 LLM 胜任医学影像任务（Chaudhary et al.）以及 OVERTONE 等技术（开销 <0.3%）表明，业界已成熟到可以针对实际约束而非单纯追求能力上限进行优化。**Agent 安全**正成为独立研究领域，AgentOrdeal 等基准的出现标志着从随意评估向标准化威胁模型演进。**世界模型**论文（Cao et al.）关于涌现物理的理解暗示了新前沿：用 AI 科学家在模拟环境中作为假说生成器。**记忆与指代**成为痛点——上下文相关指代失效（Rahbar）表明当前系统在说话者相对指向上存在困难，这是语言理解的基础性问题。最终，**无需权重更新的自我改进 Agent**（NavRSI、PinPatch）预示了一种新范式：Agent 能力提升来自适配器优化而非重训练。

---

## 4. 值得深度阅读

1. **[PinPatch: Self-Evolving Agent Procedures that Learn from Failure without Self-Diagnosis](http://arxiv.org/abs/2612.25716v1)** — 这篇论文解决了一个实际瓶颈：小型 LLM 在口头化自我诊断上表现糟糕，但仍需从失败中学习。使用演示诱导的可执行程序这一方案优雅而直接，适用于在长周期任务中部署能力有限但可靠的模型。

2. **[ECG-CAST: Pretraining an ECG Foundation Model on Machine-Generated Interpretations](http://arxiv.org/abs/2612.25692v1)** — 这是一个利用大规模机器生成标签（709K 条记录）构建基础模型的罕见案例，具有明确的医学应用前景。S4 架构选择和比较方法论为其他医学影像领域提供了可借鉴的模板。

3. **[AgentOrdeal: A Reproducible Benchmark for Security Evaluation of Autonomous AI Agents](http://arxiv.org/abs/2612.25601v1)** — 随着 Agent 部署加速，安全评估变得至关重要。这种规范优先的方法（在实现之前定义基准）解决了该领域长期存在的可复现性问题，其威胁模型分类值得所有构建 Agent 系统的人研读。

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*
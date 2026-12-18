# ArXiv AI 研究日报 2026-12-18

> 数据来源: [ArXiv](https://arxiv.org/) (cs.AI, cs.CL, cs.LG) | 共 50 篇论文 | 生成时间: 2026-12-18 01:41 UTC

---

<think>The user wants me to translate an English technical report (an ArXiv AI Research Digest) into Simplified Chinese. Let me carefully translate this following the rules:

1. Output ONLY the translation. No preamble, no explanation, no markdown fences.
2. Preserve the Markdown structure exactly: headings, tables, lists, blockquotes, bold/italic, horizontal rules, emoji.
3. Keep URLs, link targets, code spans, code blocks, numbers and dates verbatim.
4. Keep project names, repository slugs, usernames, version tags, file paths and API/config identifiers in their original form — do not translate them.
5. Use natural technical Chinese, the register of a Chinese developer newsletter — not a literal word-for-word rendering.

Let me translate section by section.

---

## ArXiv AI Research Digest — December 18, 2026

**Today's Highlights** section...

Actually let me do the whole thing carefully.

---

## ArXiv AI Research Digest — 2026年12月18日

---

### 1. 今日要闻

12月18日的投稿显示，**AI安全与自我改进评估**领域正获得强劲动力，研究人员正在紧急评估前沿AI系统是否可以被信任参与自身开发过程。**智能体记忆与规划**前沿正在快速推进——多篇论文探索了用于机器人操作的关节记忆、延迟任务规格指定以及多轮交互式心理咨询，表明智能体正变得更加时间延伸性和自适应性。**多模态推理**依然是活跃领域，视觉网页智能体、脑部MRI分析和抽象视觉推理的新基准推动视觉语言模型超越静态图像理解的范畴。在**方法论层面**，数据泄漏下的共形预测和快速权重外部记忆解决了LLM部署中的根本性限制。最后，用于**科学发现**的AI（宇宙学波函数、月球轨道确定）表明，AI作为语言任务之外的研究工具正获得越来越多的信心。

---

### 2. 关键论文

#### 🧠 大语言模型

| 论文 | 作者 | 摘要 |
| :--- | :--- | :--- |
| [通过扰动权重对语言模型进行采样](http://arxiv.org/abs/2612.27227v1) | Akshat Gupta, Alexander Lu, et al. | 提出通过扰动模型权重而非token来逆转标准采样范式，实际上是在权重空间中进行采样。

该方法为语言模型探索开辟了新的维度，可能实现对生成特性的精细控制。 |
| [鲁莽的自我改进：测量AI是否可以信任参与AI开发](http://arxiv.org/abs/2612.27214v1) | Mantas Mazeika, Addison J. Wu, et al. | 系统性地评估AI系统是否可以被信任在AI研发中做出关键决策，应对递归式自我改进的风险。对关注前沿AI安全的人士来说是必读之作。 |
| [语言模型校准数据泄漏下的共形预测](http://arxiv.org/abs/2612.27189v1) | Renjitha Kulavil, Hari Prasad | 量化了微调过程中的暴露如何损害共形预测的覆盖保证。研究揭示了校准泄漏是一个现实问题，需要在LLM中部署不确定性量化之前进行缓解。 |
| [快速权重外部记忆](http://arxiv.org/abs/2612.27029v1) | Samuel Yuan, Hongning Wang, et al. | 通过快速权重编程为预训练语言模型增加外部神经记忆，实现持续学习而不会灾难性遗忘。这为LLM的终身学习提供了一条可行路径。 |
| [对象侧表征工程：大型语言模型中的社会表征](http://arxiv.org/abs/2612.27167v1) | Jiaxing Wu, Wenqi Zhang, et al. | 研究LLM如何内在地表征社会对象，以及这些表征如何影响多智能体行为。为审计多智能体AI系统中的社会安全性提供了新的视角。 |
| [为什么JEPA和LeJEPA会在每个全局最优处失败](http://arxiv.org/abs/2612.26987v1) | Tianhao Chen | 证明了数学上的不可能性：预测性表示学习目标无法同时在输入预测和表示预测任务上实现高精度。这个基本结果挑战了JEPA风格架构的基础。 |

#### 🤖 智能体与推理

| 论文 | 作者 | 摘要 |
| :--- | :--- | :--- |
| [MolmoWeb2：通过强化学习推进开放视觉网页智能体](http://arxiv.org/abs/2612.27067v1) | Peter Sushko, Guang Yang, et al. | 提供首个完全详尽的开源视觉网页智能体强化学习训练配方，大大缩小了与专有系统的差距。从业者终于有了一份可复现的蓝图。 |
| [从行动到观察：用于视觉-语言操作的演化关节记忆](http://arxiv.org/abs/2612.27082v1) | Yifeng Liu, Yuzhen Chen, et al. | 使机器人能够通过交互构建和更新关节对象的运动学知识，并将其保留用于下游规划。将机器人操作从纯视觉外观中解放出来。 |
| [CARI：面向连贯多步视觉推理的链感知递归归纳](http://arxiv.org/abs/2612.27114v1) | Chengtai Li, Huiwen Chen, et al. | 引入CAVR基准，要求跨视觉推理链进行相互依赖的规则传播，超越了单步模式匹配。为抽象视觉推理设置了更高的评估标准。 |
| [CyberMaze：自动为AI智能体制作多主机CTF场景](http://arxiv.org/abs/2612.27096v1) | Giovanni Dettori, Matteo Boffa, et al. | 自动生成多主机渗透测试挑战，评估LLM智能体如何结合探索与利用。解决了网络安全智能体基准测试中的关键空白。 |
| [Lyncia-o1：通过交互式强化学习学习多轮心理咨询](http://arxiv.org/abs/2612.27068v1) | Shihao Xu, Weiling Chen, et al. | 通过交互式RL训练AI心理咨询师，观察客户对干预的反应跨轮变化，超越了模仿学习单个回复。开创了对话AI中的时序信用分配。 |

#### 🔧 方法与框架

| 论文 | 作者 | 摘要 |
| :--- | :--- | :--- |
| [噪声潜在语义很重要：将VAE的重建-可扩散性边界推向极限](http://arxiv.org/abs/2612.27231v1) | Shilong Zhang, Shoufa Chen, et al. | 表明在VAE中故意保留噪声潜在变量可以缓解多模态合成的重建-可扩散性困境。挑战了更干净的潜在变量总是产生更好扩散模型的假设。 |
| [DeFormer：超越四轨的音乐源分离潜在方法](http://arxiv.org/abs/2612.27220v1) | Or Tal, Yossi Adi | 使用潜在分解将音乐源分离扩展到标准四轨约定之外，支持灵活且任意的轨配置。通过扩展轨集合展示了可扩展性。 |
| [HPC调度中作业持续时间预测的调度器感知评估](http://arxiv.org/abs/2612.27045v1) | Davide Leone, Andrea Borghesi, et al. | 提出作业持续时间预测的调度器感知评估方法，揭示ML的精度提升可能不会转化为调度改进。对HPC从业者是必读之作。 |
| [ExpertFetch：LLM中的预测性预取与确定性缓存](http://arxiv.org/abs/2612.27039v1) | Abhishek Tyagi, Bharadwaj Veeravalli, et al. | 通过预测专家权重负载并在执行前预取到片上缓存来解决MoE推理瓶颈。为稀疏混合专家模型展示了显著的加速效果。 |

#### 📊 应用

| 论文 | 作者 | 摘要 |
| :--- | :--- | :--- |
| [BrainTRACE v2：在多疾病、纵向脑部MRI上对VLM和工具使用智能体进行基准测试](http://arxiv.org/abs/2612.27086v1) | Qizhen Lan, Hang Zhang, et al. | 引入纵向、多疾病的脑部MRI基准，要求综合患者多次就诊的发现——比静态切片质量保证更接近放射科医生工作流程。 |
| [通过科学发现开发AI研究系统：以宇宙学波函数为实验室](http://arxiv.org/abs/2612.27063v1) | Jiajie Mei | 使用宇宙学波函数问题来研究AI研究系统如何追求开放式科学问题。展示了AI可以有意义地参与缺乏预定义成功标准的问题。 |
| [角度测量月球轨道确定的生成式框架](http://arxiv.org/abs/2612.27035v1) | Walther Litteri, Massimiliano Vasile | 将月球轨道确定框架为条件密度估计与生成模型，能够为空间态势感知提供不确定性量化。 |
| [电路板的单元测试：为AI硬件设计闭合反馈循环](http://arxiv.org/abs/2612.27211v1) | Ruirong Huang, Zhe Ou, et al. | 提出PCBUnit，一种测试框架，根据组件数据手册限制验证AI生成的电路板设计。将数周的调试周期缩短为即时反馈。 |

---

### 3. 研究趋势信号

今日投稿中有三个新兴方向值得关注。首要的是**智能体时间延伸性**——多篇论文探讨了智能体如何在跨越秒级（机器人操作）、多轮（心理咨询）或任务级（CTF场景）的交互中保留和更新知识。这表明评估正从单轮智能体评估转向长时域自主性基准测试。其次，**LLM的不确定性量化**正获得重新关注，数据泄漏下的共形预测与传统基于困惑度的评估并列，成为在高风险场景部署LLM前的必要安全检查。第三，**科学AI作为一流应用**正在成熟：宇宙学和轨道力学方面的论文展示了AI参与真正科学推理问题的能力，这些问题中真实标签不确定且失败模式具有物理意义。这些趋势共同指向更加时间感知、认识诚实且能够为人类知识生成做出贡献而非仅做总结的AI系统。

---

### 4. 值得深度阅读

1. **[鲁莽的自我改进：测量AI是否可以信任参与AI开发](http://arxiv.org/abs/2612.27214v1)** — 鉴于AI安全讨论的紧迫性，这篇论文为测量AI系统是否可以被信任在开发流程中做出关键决策提供了首个系统性实证框架。其方法论可能成为未来AI治理研究的参考基准。

2. **[为什么JEPA和LeJEPA会在每个全局最优处失败](http://arxiv.org/abs/2612.26987v1)** — 一篇罕见的数学不可能性结果，直接挑战了一个主要架构范式。理解其构造可以阐明预测性表示学习中的基本张力，并应影响学界对SSL目标的思考方式。

3. **[MolmoWeb2：通过强化学习推进开放视觉网页智能体](http://arxiv.org/abs/2612.27067v1)** — 竞争性开源视觉网页智能体的完整训练配方一直是文献中缺失的一环。这篇论文填补了这一空白，提供了社区数月来一直在请求的可复现细节。</think>



---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*
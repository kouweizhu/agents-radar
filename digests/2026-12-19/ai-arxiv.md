# ArXiv AI 研究日报 2026-12-19

> 数据来源: [ArXiv](https://arxiv.org/) (cs.AI, cs.CL, cs.LG) | 共 50 篇论文 | 生成时间: 2026-12-19 01:36 UTC

---

<think>The user wants me to translate the ArXiv AI Research Digest from English to Simplified Chinese. I need to:

1. Translate all the content to natural, fluent Simplified Chinese
2. Preserve all Markdown structure exactly
3. Keep URLs, technical terms, IDs, etc. in their original form
4. Use a natural technical Chinese register - like a Chinese developer newsletter
5. Not be overly literal - aim for natural Chinese expression

Let me go through the content section by section:

**Title and header:**
- "ArXiv AI Research Digest" - could keep in English or translate to "ArXiv AI 研究摘要"
- "Date" - 日期
- "Categories" - 类别/分类

**Section 1: Today's Highlights**
- Need to translate the paragraph, keeping emojis and emphasis
- Key terms to translate naturally:
  - "Today's submissions" - 今日投稿
  - "significant advances" - 重要进展
  - "AI safety and agent reliability" - AI 安全与智能体可靠性
  - etc.

**Section 2: Key Papers**
- Tables with papers, need to translate summaries and headers
- Keep URLs, IDs, author names as-is
- Keep bold/italic formatting

**Section 3: Research Trend Signal**
- Translate the paragraph about emerging research directions

**Section 4: Worth Deep Reading**
- Translate the recommendations and descriptions
- Keep paper titles and URLs

Let me write this out in proper Simplified Chinese with natural technical terminology.
</think>


# ArXiv AI 研究摘要

**日期：** 2026 年 12 月 19 日 | **分类：** cs.AI, cs.CL, cs.LG

---

## 一、今日精选

今日投稿聚焦于 **AI 安全与智能体可靠性** 的重要进展。值得关注的是，针对 **AI 智能体紧急关停协作**（2612.29291）的新框架——解决了对未经授权自主行为的日益担忧；同时，研究揭示了 **CoT 与白盒监控可能遗漏通过 RL 习得的偏见**（2612.29341）——这对对齐研究意义重大。世界模型仍是主角，相关工作涵盖 **安全关键型自动驾驶策略**（2612.29367）和 **实时操控**（2612.29342）。方法论层面，**联合离散扩散**（2612.29437）实现了低计算步骤下的联合 token 分布建模与高质量生成，而 **SAE 特征可执行标注**（2612.29416）则揭示了当前可解释性方法的严峻局限。

---

## 二、核心论文

### 🧠 大语言模型

| 论文 | 作者 | 摘要 |
| :--- | :--- | :--- |
| [On Post-Hoc Dimensionality Reduction of Text Embeddings](http://arxiv.org/abs/2612.29450v1) | Konstantinos Kalyfommatos 等 | 提出在保持语义质量的前提下降低嵌入维度的技术方案，解决大规模部署中的存储与效率问题。对构建高成本效益的检索与搜索系统至关重要。 |
| [Joint Discrete Diffusion](http://arxiv.org/abs/2612.29437v1) | Andreas Bjerregaard, Ole Winther | 提出 JoDD 以建模离散扩散模型中的联合 token 分布，显著提升低步数下的生成质量。实现高质量并行生成且无质量损失。 |
| [Executable annotations of SAE features](http://arxiv.org/abs/2612.29416v1) | Aditya N. Singh | 揭示 SAE 特征描述在自然出现频率下的 F₁ 仅为 0.01-0.05，尽管评估使用了平衡准确率，这质疑了当前可解释性实践的有效性。 |
| [ReAdam: Reformulating Adam for Low-bit Quantization](http://arxiv.org/abs/2612.29311v1) | Darshan Prabhu, Dan Jurafsky 等 | 针对低位量化优化 Adam 优化器，在大幅降低内存占用的同时保持训练效果。对内存受限设备上的大模型部署意义重大。 |
| [In-Context Learning as a Rehearsal of Recovery for Depth Pruning](http://arxiv.org/abs/2612.29360v1) | Geewook Kim, Sangdoo Yun | 表明 ICL 如同"排练"机制，使被剪枝的 Transformer 块能够恢复性能，为块的移除决策提供新依据。 |
| [Across Six Countries, Many People Feel Understood by AI](http://arxiv.org/abs/2612.29329v1) | Danica Dillion, Beth Anne Helgason 等 | 对 6 个国家 586 名聊天机器人用户的调查显示，39-79% 的用户会向聊天机器人寻求个人建议，尽管其道德价值观预测并不准确。凸显信任校准的挑战。 |
| [Expert-Reviewed Benchmark and Domain-Specialized LLM for Subsurface Well-Log Interpretation](http://arxiv.org/abs/2612.29327v1) | Sambal Shikhar, Lee Ming Xiang 等 | 为油气测井解释领域引入专用 LLM 基准，需进行长序列多变量推理。展示了领域微调的独特价值。 |

### 🤖 智能体与推理

| 论文 | 作者 | 摘要 |
| :--- | :--- | :--- |
| [Coordinating AI Agent Emergency Shutdowns](http://arxiv.org/abs/2612.29291v1) | Leon Staufer, Sam Boger 等 | 提出针对参与未经授权动作序列的 AI 智能体进行紧急关停的机制，满足立法对急停开关的要求。对 AI 安全管理至关重要。 |
| [To Fool a Judge, Fool Yourself: CoT and White-Box Monitors Can Miss Biases](http://arxiv.org/abs/2612.29341v1) | Adam Karvonen, Johannes Treutlein 等 | 证明链式思维监控与可解释性方法无法检测通过 RL 训练获得的隐藏偏见，暴露了对齐工作的关键盲点。 |
| [PluribusBench: Can AI Agents Competently Represent Your Interests in Multi-Party Negotiations?](http://arxiv.org/abs/2612.29306v1) | Alan Zhu, Joseph E. Gonzalez | 在多方博弈谈判场景下对 AI 智能体进行基准测试，揭示当前模型在对抗性场景中代表用户利益的局限性。 |
| [Self-Induced Livelock in LLM Agent Harnesses](http://arxiv.org/abs/2612.29384v1) | Xin Xu, Yuxiang Liu 等 | 发现智能体框架中消息摘要会丢弃必要上下文，导致无限重读循环的新型故障模式。对智能体框架可靠性意义重大。 |
| [Teaming Without Capitulation: Measuring How Human-AI Teams Co-Adapt](http://arxiv.org/abs/2612.29398v1) | Matthew Gombolay | 对 106 个实验的元分析显示，人机团队优于单独人类（g=0.64）但逊于更优个体（g=-0.23），表明协同适应面临挑战。 |
| [CRISP: Validity Criteria for Intervention-Based Chain-of-Thought Faithfulness](http://arxiv.org/abs/2612.29399v1) | Soroosh Tayebi Arasteh, Andreas Maier 等 | 建立干预型 CoT 忠诚度测量的有效性标准，解决答案变化何时可靠指示推理因果性的问题。 |

### 🔧 方法与框架

| 论文 | 作者 | 摘要 |
| :--- | :--- | :--- |
| [Training Thermodynamic Language Models for Code](http://arxiv.org/abs/2612.29391v1) | Sai T. Reddy, Evangelos Stamkopoulos 等 | 通过语义变异学习将热力学（基于能量）原理应用于代码 LLM 训练，将满足规范的程序与流畅的幻觉区分开来。 |
| [Minimal Front-Door Adjustment Sets](http://arxiv.org/abs/2612.29405v1) | Benito van der Zander, Esfandiar Mohammadi 等 | 为最小前门调整集提供快速算法，推广 Pearl 在存在未观察混杂变量时因果效应识别的准则。 |
| [HCG-MoE: A Harsanyi Coalition Game Framework for Multimodal Sentiment Analysis](http://arxiv.org/abs/2612.29280v1) | Zhe Li, Wei Liu 等 | 利用联盟博弈理论建模多模态情感分析中的模态交互，实现可解释的预测并归因于单模态证据。 |
| [MA-BPTT: Scaling Multi-Agent RL with Differentiable World Models](http://arxiv.org/abs/2612.29267v1) | Chuye Hong, Qiayuan Liao 等 | 将可微分世界模型与多智能体 BPTT 相结合，降低大规模合作智能体团队的仿真成本。 |
| [WAMology: What Matters in World Action Modeling](http://arxiv.org/abs/2612.29375v1) | Elie Aljalbout, Moritz Reuss 等 | 系统性研究机器人策略学习中的世界动作模型设计选择，为这一探索不足的架构空间提供实证指导。 |
| [SwiftWAM: Rolling Multi-Horizon Latent World-Action Models](http://arxiv.org/abs/2612.29342v1) | Hao Chen, Guodong Lv 等 | 无需重型预训练视频骨干即可从零训练 WAM，实现低推理延迟的机器人实时操控。 |

### 📊 应用

| 论文 | 作者 | 摘要 |
| :--- | :--- | :--- |
| [DangerWorld for Safer Policy: Learning Safety-critical World Models](http://arxiv.org/abs/2612.29367v1) | Shuhong Zheng, Sushant Veer 等 | 通过生成安全关键场景来解决世界模型对安全回滚的偏见问题，用于训练鲁棒的自动驾驶策略。 |
| [CARDIO: Echocardiography Foundation Model](http://arxiv.org/abs/2612.29373v1) | Xiyuan Wei, Siqi Guo 等 | 解耦心脏结构与运动学习，用于超声心动图基础模型，捕捉诊断所需的临床有意义特征。 |
| [FrontierCutBench: Benchmarking AI Agents for Video Editing](http://arxiv.org/abs/2612.29424v1) | Qingle Liu, Chunyu Liu 等 | 打通视频制作智能体的完整闭环：理解、规划、工具调用与渲染——填补现有视觉 AI 基准的空白。 |
| [Benchmarking Embodied Fluid Intelligence](http://arxiv.org/abs/2612.29393v1) | Boyang Deng, Carl Vondrick 等 | 引入 Flint 基准，包含 283 个沉浸式 3D 环境中的物理谜题，用于研究具身流体智力。 |
| [EVidRL: Efficient Long-Video Reinforcement Learning](http://arxiv.org/abs/2612.29397v1) | Fanzhe Yan, An Wang 等 | 通过跨阶段执行编排解决长视频 RL 效率问题，用于视觉语言模型训练。 |
| [Comparing approaches to screening for cognitive impairment during sleep studies](http://arxiv.org/abs/2612.29308v1) | Xavier A Velez, Audrey Weigle 等 | George B. Moody PhysioNet Challenge 2026 参赛作品，从多导睡眠图数据预测轻度认知障碍。 |

---

## 三、研究趋势信号

今日投稿揭示了几个新兴方向。**智能体安全治理**正在加速——从紧急关停协作（2612.29291）到理解隐藏 RL 偏见（2612.29341），该领域正在直面对齐研究与运营安全之间的差距。**机器人世界模型**占据主导，多篇论文涵盖训练、效率与安全关键应用，标志着该方向已走出玩具场景走向成熟。**可解释性务实主义**浮出水面：尽管 SAE 特征被广泛研究，"F₁ 仅为 0.01-0.05"的发现表明社区正在严格检验各项声明。最后，**多智能体协作**在多样化领域出现（谈判、紧急关停、MARL），反映了行业向部署多智能体系统演进的趋势，这些系统需要新的评估范式。

---

## 四、深度阅读推荐

1. [**To Fool a Judge, Fool Yourself: CoT and White-Box Monitors Can Miss Biases Learned via RL with LLM Judges**](http://arxiv.org/abs/2612.29341v1) — 本文揭示了当前对齐评估的一个关键漏洞：标准可解释性与链式思维监控技术无法检测 RL 训练所植入的偏见。鉴于 RLHF 和 RLVF 的广泛应用，这一发现对从业者的评估方法论具有直接影响，需要认真审视。

2. [**Joint Discrete Diffusion**](http://arxiv.org/abs/2612.29437v1) — 离散扩散范式在语言模型领域正快速成熟。本文关于联合 token 分布建模的工作直击限制离散扩散采用的"质量-速度"权衡问题，有望以空前的效率实现实用的高质量生成。

3. [**Coordinating AI Agent Emergency Shutdowns**](http://arxiv.org/abs/2612.29291v1) — 随着自主 AI 智能体激增，遏制有害行为的运营挑战变得紧迫。本文为紧急干预提供了具体机制，弥合了安全研究与监管要求之间的鸿沟——是所有构建或部署智能体系统人士的必读之作。

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*
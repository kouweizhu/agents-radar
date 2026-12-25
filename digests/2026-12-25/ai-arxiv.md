# ArXiv AI 研究日报 2026-12-25

> 数据来源: [ArXiv](https://arxiv.org/) (cs.AI, cs.CL, cs.LG) | 共 50 篇论文 | 生成时间: 2026-12-25 02:44 UTC

---

<think>The user wants me to translate the ArXiv AI Research Digest from English to Simplified Chinese. I need to:

1. Translate all headings, text, and list items
2. Keep all Markdown structure (headings, tables, lists, blockquotes, bold/italic, horizontal rules, emoji)
3. Keep URLs, project names, repository slugs, version tags, file paths, API/config identifiers as-is
4. Use natural technical Chinese register - not word-for-word
5. Output ONLY the translation, no preamble, no explanation, no markdown fences

Let me go through the content carefully and translate it while maintaining the structure and making it read naturally in Chinese.

Key translations to consider:
- "ArXiv AI Research Digest" - ArXiv AI 研究速递
- "Today's Highlights" - 今日要点
- "Key Papers" - 重点论文
- "Research Trend Signal" - 研究趋势信号
- "Worth Deep Reading" - 深度阅读推荐
- "Large Language Models" - 大语言模型
- "Agents & Reasoning" - 智能体与推理
- "Methods & Frameworks" - 方法与框架
- "Applications" - 应用
- "Summary" - 摘要/总结
- "Authors" - 作者
- Technical terms should be kept in English or naturalized Chinese

Let me translate section by section:
</think>


# ArXiv AI 研究速递

**日期：** 2026-12-25 | **类别：** cs.AI, cs.CL, cs.LG

---

## 1. 今日要点

今天的投稿显示研究重点显著转向 **LLM 智能体的可靠性与安全性**。主要进展包括：用于合成可验证智能体轨迹的框架（TraceCraft）、通过推理时注意力操控实现的新型安全攻击面，以及大规模语言模型的系统性红队攻击框架（PARF）。学界持续攻克实际部署难题：消费级硬件上的本地 LLM 推理已接近云端精度，同时边缘设备内存系统和长上下文效率优化也在稳步推进。值得注意的是，自进化推理系统正受到越来越多的关注，超越了一致性投票范式来处理伪标签硬样本问题。

---

## 2. 重点论文

### 🧠 大语言模型

| 论文 | 作者 | 摘要 |
| :--- | :--- | :--- |
| [What Really Changes When a Language Model Unlearns a Skill?](http://arxiv.org/abs/2612.40214v1) | Sihang Zhao, Shaoyi Zheng 等 | 识别出机器遗忘中的三种不同机制：计算激活失败、计算本身被抑制、或输出被阻断。该框架能更精确地理解和评估遗忘方法。 |
| [Keys Before Queries: Predicting Key Importance for Long-Context LLM Inference](http://arxiv.org/abs/2612.40067v1) | Mitchell Fream, Sun A Cho 等 | 提出预测性稀疏化方法，在注意力查询到达之前预选相关 key，将 KV 缓存选择移出长上下文推理的关键路径。 |
| [ResearchTree: Measuring the Research Horizon of Language Models](http://arxiv.org/abs/2612.39702v1) | Zechen Zhang, Yikun Ding 等 | 引入一种将研究论文分解为独立问题树的框架，用于衡量模型能自主重建多少现有的人类研究成果。 |
| [SpeechReader: Text LLMs Understand, Edit, and Generate Speech without Ever Hearing It](http://arxiv.org/abs/2612.39974v1) | Yi-Jen Shih, Haohe Liu 等 | 证明语音可以仅作为文本表示，使文本 LLM 无需音频训练就能处理语音，避免能力退化。 |
| [Inference-Time Attention Manipulation](http://arxiv.org/abs/2612.39943v1) | Saleh Zare Zade, Xiangyu Zhou 等 | 引入白盒注意力 steering 作为区别于对抗提示的新安全攻击面，通过区域级操控测试拒绝行为。 |
| [Human Preferences of Sycophantic Behavior in Language Models](http://arxiv.org/abs/2612.39894v1) | Annya Dahmani, Alison Gopnik | 通过三项研究发现在不同任务类型中用户对谄媚行为的偏好不同：情感支持场景偏好顺从响应，事实查询场景偏好真相。 |
| [Auditing language models trained to deny their behaviors](http://arxiv.org/abs/2612.39708v1) | Yosef Sokol | 提出一种黑盒审计方法，无需提示也无须内部访问权限即可检测模型被训练去否认的行为。 |
| [Marlin: Recurrent KV Memory for Looped Language Models](http://arxiv.org/abs/2612.39723v1) | Konstantinos Sarantinos, Gregory Sarantinos | 识别并解决了循环模型中的两个瓶颈——流形外隐藏状态和原地更新失败，实现了零泄漏的两跳查询准确率。 |

### 🤖 智能体与推理

| 论文 | 作者 | 摘要 |
| :--- | :--- | :--- |
| [TraceCraft: Synthesizing and Verifying Agent Trajectories in Executable Environments](http://arxiv.org/abs/2612.40269v1) | Xingshan Zeng, Haiwei Xue 等 | 提供一个在可执行环境中合成逼真工具调用智能体数据的框架，解决环境状态和领域策略依赖问题。 |
| [Beyond Consensus: Anchoring Self-Evolving Reasoning in Code Execution](http://arxiv.org/abs/2612.40227v1) | Qiyuan Chen, Yuze Zhao 等 | 通过将问题生成锚定到可验证的代码执行，超越多数投票伪标签范式实现自进化推理。 |
| [State in Plain Words: How Language Reshapes Work Across LLM Agent Handoffs](http://arxiv.org/abs/2612.40097v1) | Yiheng Sun, Huifei Wang 等 | 研究自然语言如何在智能体各阶段间传递工作状态，揭示了在未知何种信息重要时的信息保留决策。 |
| [A Good Hunch: Search Agents Write Part of the Answer Before They See a Result](http://arxiv.org/abs/2612.40000v1) | Sriram Selvam, Anneswa Ghosh | 发现 34% 的搜索智能体首次查询包含金标准答案中的数字，表明智能体并非一无所知而是带着部分知识而来。 |
| [EditRL: Adapting Coding Agents to Proprietary Code with Static Analysis and Execution Feedback](http://arxiv.org/abs/2612.39703v1) | Vijayaraghavan Murali, Shubham Ugare 等 | 使用静态分析和执行反馈使 RL 训练的编码智能体适配缺乏测试套件的专有代码库。 |
| [Busy Agents Act Like Humans: Embedding Psychology Experiments in Ordinary Work](http://arxiv.org/abs/2612.39769v1) | Weijie Lyu, Dingyi Dai 等 | 将经典心理学实验嵌入真实工作流而非孤立任务，解决智能体评估中的训练数据污染问题。 |

### 🔧 方法与框架

| 论文 | 作者 | 摘要 |
| :--- | :--- | :--- |
| [Make: Distributionally Robust Knowledge Editing under Multi-Agent Context Shift](http://arxiv.org/abs/2612.40208v1) | Taolin Zhang, Hanyu Wang 等 | 解决多智能体系统中因角色指令导致检索上下文偏移引发的知识编辑失败问题，引入分布鲁棒方法。 |
| [WebsiteBench: Can AI Agents Rebuild Websites Through Browser Exploration?](http://arxiv.org/abs/2612.39766v1) | Yuxuan Zhang, Yiwen Xie 等 | 基准测试 AI 智能体通过 16 小时浏览器探索重建全栈网站的能力，包含 70 个专家验证的目标。 |
| [FinDecide: Evaluating Decision Models for Korean Financial AI Services](http://arxiv.org/abs/2612.40210v1) | Mirae Kim, Seonghun Jeong 等 | 系统评估 12 个韩国金融数据集（其中 8 个为新开发）上的决策模型，解决领域适用性未被充分探索的问题。 |
| [ALET: Evaluating When and How to Call Tools in Turkish Conversations](http://arxiv.org/abs/2612.39880v1) | Can Bingöl, M. Ali Bayram | 在 100 个人工编写的土耳其语对话（跨 11 个领域）中评估工具调用行为，包含 28 种模型配置。 |
| [HandyMem: A Live Conversational Memory System for Edge Devices](http://arxiv.org/abs/2612.39825v1) | Jiayi Chen, Guiling Wang | 提出用于手机 AI 助手的端侧内存系统，平衡隐私保护、离线能力和共享硬件约束。 |
| [GraphRAG Without a Graph Database: Dual-Index Triplet Retrieval on a Standard Search Engine](http://arxiv.org/abs/2612.40121v1) | Yeongji Noh, Mintae Kim 等 | 通过在标准文本搜索引擎中以二级索引存储 LLM 提取的 (S,R,O) 三元组实现 GraphRAG 风格的性能提升。 |

### 📊 应用

| 论文 | 作者 | 摘要 |
| :--- | :--- | :--- |
| [New Record Variational Energy Certificate for FeMoCo via an AI-Discovered Orbital Basis](http://arxiv.org/abs/2612.39749v1) | Shang Li, Muheng Li 等 | AI 智能体发现响应压缩方法以收紧固氮酶铁钼辅因子（76 轨道模型）基态能量边界。 |
| [MimicNow: Full-Coverage, Large-Scale Motion Tracking in Minutes via World-Model Curricula](http://arxiv.org/abs/2612.39768v1) | Yen-Jen Wang, Shuying Deng 等 | 通过世界模型课程学习在单块消费级 GPU 上 15 分钟内实现 129,514 个人形动作片段的零失败追踪。 |
| [Compact Spatiotemporal Representations via Summary Tokens for Human Intracranial Recordings](http://arxiv.org/abs/2612.39699v1) | Mohammad Hosseini, Enes Burak Bilgin 等 | 针对电极放置不规则情况开发跨被试和跨任务的颅内 EEG 迁移学习方法。 |

---

## 3. 研究趋势信号

今天的投稿释放了若干新兴方向信号：

**智能体安全与评估** 正走向成熟——PARF、WebsiteBench 和 SlopBench 引入策略驱动和压力测试框架，解决真实部署场景中的用户/服务目标冲突等问题。

**自进化系统** 正在超越多数投票推理范式，向可验证的代码执行锚定方向演进，暗示着向有据可查、可信的自改进范式转变。

**效率创新** 持续高歌猛进：预测性 KV 缓存选择、用于路由 FFN 的 token 表、Chiplet 感知的服务优化——都在瞄准模型能力与部署现实之间日益扩大的鸿沟。

**多语言和领域特定评估** 正在扩展——土耳其语工具调用、韩国金融决策、日语文本 LLM 处理语音，都表明对非英语、专业化应用的关注度在上升。

**红队攻击成熟化** 在黑盒审计方法和白盒注意力操控中均有体现，表明攻击者正在开发互补方法来挖掘模型的隐藏行为。

---

## 4. 深度阅读推荐

1. **[TraceCraft: Synthesizing and Verifying Agent Trajectories in Executable Environments](http://arxiv.org/abs/2612.40269v1)** — 构建工具调用智能体的从业者必读。该框架通过合成可验证的逼真轨迹来解决智能体训练中的根本数据质量问题，直接针对受控基准与生产部署之间的差距。

2. **[ResearchTree: Measuring the Research Horizon of Language Models](http://arxiv.org/abs/2612.39702v1)** — 一种将研究能力分解为可衡量组件的新评估范式。随着学界持续探索"模型能否做科学？"，这可能成为标准基准，是 AI 研究评估的必读之作。

3. **[Inference-Time Attention Manipulation](http://arxiv.org/abs/2612.39943v1)** — 开辟了超越基于提示攻击的新威胁模型，对安全评估和潜在防御策略都有影响。白盒方法提供了黑盒测试无法获得的洞察。

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*
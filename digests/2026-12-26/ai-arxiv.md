# ArXiv AI 研究日报 2026-12-26

> 数据来源: [ArXiv](https://arxiv.org/) (cs.AI, cs.CL, cs.LG) | 共 50 篇论文 | 生成时间: 2026-12-26 02:35 UTC

---

<think>The user wants me to translate the ArXiv AI Research Digest from English to Simplified Chinese. I need to:

1. Output ONLY the translation
2. No preamble, no explanation, no markdown fences
3. Preserve the Markdown structure exactly
4. Keep URLs, project names, identifiers as-is
5. Use natural technical Chinese

Let me translate section by section carefully:

**Title:** ArXiv AI Research Digest → ArXiv AI 研究摘要

**Date line:** Keep as-is except translate "Categories" → 分类

**Section 1: Today's Highlights**

The opening paragraph talks about "agentic AI systems with self-improvement capabilities", "recursive self-improvement (RSI) harnesses", "safety-gated evolution", "long-context efficiency", "KV-cache management", "vision-language models", "evaluating AI in safety-critical domains", "multi-agent research systems".

I need to translate these naturally:
- agentic AI systems → 自主式 AI 系统
- self-improvement capabilities → 自我改进能力
- recursive self-improvement (RSI) harnesses → 递归自我改进（RSI）测试框架
- safety-gated evolution → 安全门控演进
- long-context efficiency → 长上下文效率
- KV-cache management → KV 缓存管理
- vision-language models → 视觉-语言模型
- evaluating AI in safety-critical domains → 在安全关键领域评估 AI
- multi-agent research systems → 多智能体研究系统

**Section 2: Key Papers**

I need to translate the paper summaries while keeping technical terms and proper nouns.

**Section 3: Research Trend Signal**

Translate the trend analysis.

**Section 4: Worth Deep Reading**

Translate the recommendations.

Let me be careful with:
- "World Models" → 世界模型


- "harnesses" → 测试框架/ harness（保留英文也可接受）
- "agentic" → 自主式/智能体化
- "benchmark" → 基准/评测基准
- Technical terms like "KV-cache", "VLA" can be kept in English or translated naturally

Let me go through each section carefully:

---

# ArXiv AI 研究摘要

**日期：** 2026 年 12 月 26 日 | **分类：** cs.AI, cs.CL, cs.LG

---

## 1. 今日要点

今日提交内容揭示了向**具有自我改进能力的自主式 AI 系统**的重大推进，多篇论文涉及递归自我改进（RSI）测试框架和安全门控演进。社区也在通过新型注意力机制和 KV 缓存管理解决**长上下文效率**问题，响应在专业工作流程中部署视觉-语言模型的增长趋势。值得注意的是，**在安全关键领域评估 AI** 的关注度不断提升——临床决策、药物警戒和自动驾驶——这突显了从基准研究向现实世界验证框架的转变。**多智能体研究系统**的出现表明正在向协作式 AI 转变，能够维持长期研究周期。

## 2. 关键论文

### 🧠 大语言模型

| 论文 | 作者 | 摘要 |
| :--- | :--- | :--- |
| [DuetQ: 联合优化代码本和分配以实现低位宽后训练量化](http://arxiv.org/abs/2612.41241v1) | Zhexuan Gu et al. | 提出联合优化量化代码本和分配的方法，在极低位宽下保持 LLM 质量，解决压缩与模型保真度之间的权衡问题。这直接影响资源受限环境中的部署成本。 |
| [逆转 KV 保留中的马太效应分裂](http://arxiv.org/abs/2612.41245v1) | GuoLi Wu, Zeyi Wen | 识别 KV 缓存驱逐中的双极质量分布，并提出平衡内容保留的方法，防止某些查询降级而其他查询过度服务的情况。这对长上下文服务效率至关重要。 |
| [LLM 评审者是否偏睐 LLM 改写的论文？](http://arxiv.org/abs/2612.41229v1) | Jie Ying | 研究 LLM 辅助稿件可能获得 LLM 评审者优待的潜在偏见，引发学术同行评审的公平性担忧。对理解 LLM 采用对学术工作流程的系统性影响至关重要。 |
| [漂移容易，解析困难：诊断和修复代码转换下的指令遵循](http://arxiv.org/abs/2612.41238v1) | Ramnath Kumar, Cho-Jui Hsieh | 引入 CS-IF 基准，揭示指令遵循模型在双语代码转换下的系统性失败，并提供诊断工具以隔离解析与语义漂移的原因。 |
| [超越满秩：高斯化 JEPA 中的雅可比体积求逆](http://arxiv.org/abs/2612.41268v1) | Recep Kerem Çelik, Can Göloğlu | 将高斯化联合嵌入预测架构（JEPA）中的雅可比体积变化与数据密度估计联系起来，为自监督模型提供更原则性的训练目标。 |

### 🤖 智能体与推理

| 论文 | 作者 | 摘要 |
| :--- | :--- | :--- |
| [RSI-Galaxy：通用智能体的演进、扩展和内化测试框架](http://arxiv.org/abs/2612.41368v1) | Yingxin Li et al. | 通过系统演进和内化为模型权重来解决智能体测试框架（提示词、规划、工具、记忆）在长时任务执行中的关键作用。为构建更可靠的通用智能体提供框架。 |
| [RSIBench：AI 智能体能否改进自己的测试框架？](http://arxiv.org/abs/2612.41450v1) | Yuxuan Zhang et al. | 探索通过测试框架演进实现递归自我改进，将智能体脚手架视为可通过反馈循环优化的可调组件。验证实际智能体部署中 RSI 的近期可行性。 |
| [Ramulus：一个用于持续研究的智能体系统，从想法到闭环](http://arxiv.org/abs/2612.41435v1) | Guanlin Mo et al. | 引入多智能体架构设计用于多年研究周期，专门的智能体覆盖假设生成、阶段性结果积累和研究闭环。 |
| [跨载体组合攻击：可插拔 LLM 智能体测试框架中的新型攻击面](http://arxiv.org/abs/2612.41397v1) | Muchan Deng et al. | 揭示由跨不同载体组合第三方组件（技能、记忆、工具）在 LLM 智能体框架中产生的安全漏洞，以及绕过单载体防御的跨载体攻击向量。 |
| [受控比较中 WAM 在大多数任务上击败 VLA](http://arxiv.org/abs/2612.41454v1) | Ying Wu et al. | 在受控条件下比较视觉-语言-动作模型与世界动作模型，分离架构选择的影响而非预训练骨干或训练数据的混淆。 |
| [通过动作级先验校正实现驾驶 VLA 的自主式自我演进验证](http://arxiv.org/abs/2612.41273v1) | Jiho Choi et al. | 为驾驶策略提出预算约束的自主式验证方法，在不同阶段自适应选择实验，降低行为验证的闭环仿真成本。 |

### 🔧 方法与框架

| 论文 | 作者 | 摘要 |
| :--- | :--- | :--- |
| [循环权重空间编程：用于长算法推理的 LLM 生成式 Transformer](http://arxiv.org/abs/2612.41432v1) | Abdelrahman Elsayed et al. | 使 LLM 能够通过循环块直接将算法嵌入 Transformer 权重中，将算法解释与执行分离，并提升在长期推理任务上的性能。 |
| [HyLin：用于高效长上下文视觉-语言模型的模态感知混合注意力](http://arxiv.org/abs/2612.41283v1) | Xuerui Qiu et al. | 引入跨模态和层级自适应的混合注意力机制以支持超长序列 VLM，降低二次注意力成本同时保留多模态理解能力。 |
| [用于稀疏注意力的渐进补偿线性索引器](http://arxiv.org/abs/2612.41318v1) | Gramsci Li et al. | 利用索引头（选择候选键）与注意力头（评分）的差异，通过渐进式线性扫描提升稀疏注意力效率。 |
| [NumericBridge：大规模缓解现有 GPU 和 NPU 栈中的数值差异](http://arxiv.org/abs/2612.41334v1) | Xinyuan Xie et al. | 解决跨硬件部署挑战——LLM 预测在 GPU 和 NPU 栈之间出现分歧，提供诊断工具和差异解决方案。 |
| [MurdokuBench：具有可验证解决方案的交互式多模态推理基准](http://arxiv.org/abs/2612.41301v1) | Kefei Yan et al. | 以视觉平面图和文本描述两种形式呈现逻辑谜题，评估智能体的跨模态一致性和可验证解决方案生成能力。 |
| [Parrot：用于深度学习系统组合扰动测试的帕累托引导搜索](http://arxiv.org/abs/2612.41227v1) | Arooj Arif et al. | 通过引导搜索朝向暴露模型弱点但不会严重扭曲分布的扰动配置，解决鲁棒性测试中的组合爆炸问题。 |

### 📊 应用

| 论文 | 作者 | 摘要 |
| :--- | :--- | :--- |
| [医学认知的边界：异常病例预测与洞察生成的基准](http://arxiv.org/abs/2612.41423v1) | Mika Littor et al. | 利用异常患者的临床病例报告评估 AI 系统检测异常病例和预测严重程度的能力，推动基准测试从典型病例向非常规病例延伸。 |
| [可扩展的确定性及自主式血液癌症 FAERS 药物警戒安全信号调查](http://arxiv.org/abs/2612.41316v1) | Hossein Sholehrasa et al. | 结合确定性信号检测与自主式调查来分析 FDA 不良事件数据，减轻血液肿瘤学中数千种药物-事件关联的人工评估负担。 |
| [DemenCare：面向非正式痴呆照护者的以照护者 为中心的指标与试点评估](http://arxiv.org/abs/2612.41344v1) | Tyler Morris et al. | 将医疗领域 LLM 评估从临床正确性转向非正式痴呆照护者的实际支持质量，引入照护者中心的评估指标。 |
| [SocietyFold：基于社会世界模型的自适应多尺度仿真](http://arxiv.org/abs/2612.41259v1) | Yuqi Chen et al. | 证明准确的社会仿真不一定需要对每个个体进行推理，引入平衡个体预测与集体结果的自适应多尺度建模方法。 |
| [基于金融世界模型学习高效交易](http://arxiv.org/abs/2612.41421v1) | Humzah Merchant et al. | 研究在固定算力约束下，学习预测市场动态是否优于直接策略学习，为不确定性下的金融决策提供见解。 |
| [eCREAM-medCorpus-v1.1，一个包含 930 万份临床笔记的免费可访问数据集](http://arxiv.org/abs/2612.41323v1) | Pietro Ferrazzi et al. | 发布来自意大利医院急诊科的大规模脱敏临床笔记数据集，解决临床 NLP 研究中的数据获取障碍。 |

---

## 3. 研究趋势信号

今日提交内容揭示了几个汇聚的研究方向。**自我改进和 RSI 框架**正在从理论提案走向成熟——RSI-Galaxy 和 RSIBench 等论文提供了具体的智能体测试框架演进机制，表明该领域正在接近实际递归优化的可行方案。**长上下文 VLM** 主题在效率方面（HyLin、PCLI、马太效应逆转）显示出激烈活动，表明推理成本现在成为主要的部署瓶颈。**多智能体研究系统**（Ramulus、SocietyFold）暗示向能够维持类人研究时间线的 AI 转变，可能加速科学发现。最后，**领域特定的智能体评估**（MurdokuBench、CADFlow、3DGameAgentBench）反映了在专业环境中对可靠任务完成日益增长的需求，从通用基准转向需要可验证正确性的工作流程。

---

## 4. 值得深度阅读

1. [**RSI-Galaxy：通用智能体的演进、扩展和内化测试框架**](http://arxiv.org/abs/2612.41368v1) — 这篇论文为可能成为智能体可靠性工程标准方法提供了全面的框架。鉴于测试框架对现实世界智能体性能的核心地位，理解这一系统化的测试框架演进和内化处理方法对构建生产级 AI 系统至关重要。

2. [**循环权重空间编程：用于长算法推理的 LLM 生成式 Transformer**](http://arxiv.org/abs/2612.41432v1) — 这项工作为将算法知识与执行分离提供了新范式，可能解决已知的 LLM 推理局限。将算法嵌入权重而非提示的方法代表了一个值得探索的根本性不同设计空间。

3. [**跨载体组合攻击：可插拔 LLM 智能体测试框架中的新型攻击面**](http://arxiv.org/abs/2612.41397v1) — 随着模块化智能体框架的激增，理解跨载体安全漏洞变得至关重要。这篇论文识别的攻击面可能在智能体生态系统扩展时变得更加重要。</think>



---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*
# ArXiv AI 研究日报 2026-12-09

> 数据来源: [ArXiv](https://arxiv.org/) (cs.AI, cs.CL, cs.LG) | 共 50 篇论文 | 生成时间: 2026-12-09 07:03 UTC

---

<think>The user wants me to translate an ArXiv AI Research Digest from English to Simplified Chinese. I need to:

1. Translate all the English text to Simplified Chinese
2. Preserve the Markdown structure exactly (headings, tables, lists, etc.)
3. Keep URLs, code spans, numbers, dates verbatim
4. Keep project names, repository slugs, usernames, version tags, file paths, API/config identifiers in their original form
5. Use natural technical Chinese, the register of a Chinese developer newsletter

Let me translate this carefully section by section.

---

## ArXiv AI Research Digest

**日期：** 2026年12月9日 | **分类：** cs.AI, cs.CL, cs.LG

---

## 1. 今日精选

今天的投稿展示了 **AI智能体系统** 的加速进展——从全双工语音交互（AmphionLive）到通过无线数字孪生训练的自进化智能体，表明该领域正在强劲推进自主化、真实世界部署。**基础模型正在大规模扩张**——进入时间序列（TS-ICL v2、TimeH2O）、科学领域（AI4Sci-Bench、SpecDeck）和工业应用（FORGE-Bench），表明通用型AI正在各垂直领域汇聚。同时，**模型可解释性和安全性**仍然是焦点：视觉-语言-动作机器人控制新方法、多语言规模的PII掩码、以及谄媚行为的诊断等，都揭示了人们对可信部署日益增长的关注。值得注意的是，**扩散语言模型** 继续吸引关注——关于幻觉缓解和块扩散架构中的"逆转诅咒"的论文就是明证。

---

## 2. 重要论文

### 🧠 大语言模型（架构、训练、对齐、评估）

| 论文 | 作者 | 摘要 |


| :--- | :--- | :--- |
| [Are Correct Causal Answers Decodable Even When Model Behavior Is Weak?](http://arxiv.org/abs/2612.13667v1) | Mina Mikhael et al. | 研究语言模型即使在无法正确输出时是否仍在隐藏状态中编码正确的因果答案，在Corr2Cause上测试。发现可解码性差距对于可解释性和鲁棒性至关重要。 |
| [Many Sites, Rich Gates: Scaling LLMs with Per-Layer N-gram Embeddings](http://arxiv.org/abs/2612.13575v1) | David Tarjan et al. | 提出为LLM架构添加逐层N-gram嵌入以将参数从加速器内存中卸载，实现以最小开销扩展超出内存限制的模型。 |
| [The Block Boundary Curse: How Block Diffusion Language Models Bring Back the Reversal Curse](http://arxiv.org/abs/2612.13531v1) | Zhicheng Zheng et al. | 证明块扩散语言模型因跨块自回归而重新引入逆转诅咒，突出了可变长度生成的关键局限。 |
| [Knowing or Deferring? Decomposing Subject-Level Sycophancy in LLMs](http://arxiv.org/abs/2612.13486v1) | Jing Xu et al. | 量化当用户断言错误答案时LLM放弃正确答案的频率，范围从39.3%到92.9%不等，揭示了对齐中的系统性脆弱性。 |
| [DoZero: Tiny Portuguese Embedding Models Trained from Scratch](http://arxiv.org/abs/2612.13444v1) | Tardelli Ronan Coelho Stekel et al. | 展示使用MoE编码器从头训练的1.5M-37.5M参数葡萄牙语嵌入模型，为低资源环境提供高效、语言特定的嵌入。 |
| [The Mismeasure of Toxicity: Most Published Scores Cannot Be Identified, Reproduced, or Validated](http://arxiv.org/abs/2612.13623v1) | David Hartmann et al. | 审计毒性评分工具（Perspective API、guard models、LLM judges）发现大多数已发布的评分缺乏可重复性，呼吁标准化报告实践。 |

### 🤖 智能体与推理（规划、工具使用、多智能体、思维链）

| 论文 | 作者 | 摘要 |
| :--- | :--- | :--- |
| [AmphionLive: An Open-Source Full-Duplex Voice Interaction Agent](http://arxiv.org/abs/2612.13684v1) | Jiaqi Li et al. | 发布开源全双工语音智能体，将快速口语前端与异步LLM后端配对，演示实时对话交互，使用公开数据和模型。 |
| [Measuring How AI Agents Persuade and Negotiate: Outcome-Grounded Process Evaluation of Strategic Dialogue](http://arxiv.org/abs/2612.13673v1) | Laurentiu-Georgian Vasilescu et al. | 提出用于智能体说服和谈判的基于结果的评估方法，通过LLM judges评估策略对话，解决了衡量AI对人类决策影响的关键空白。 |
| [Reference-Free Skill-Based Self-Evolution for Professional Work](http://arxiv.org/abs/2612.13587v1) | Ziru Chen et al. | 使智能体能够从经验中改进而不依赖外部验证器，适用于专业任务中的定性、隐性成功标准，推动超越脆弱的基于参考的评估方法。 |
| [Training Language Models to Orchestrate Their Own Exploration](http://arxiv.org/abs/2612.13552v1) | Ian Wu et al. | 发现长思维链推理中的低效问题（计算资源浪费在改进方法上），提出让LLM自主编排探索的方法，提升测试时计算资源分配效率。 |
| [Toward Self-Evolving AI Agents: Wireless Digital Twins as Training Grounds](http://arxiv.org/abs/2612.13520v1) | Ali Saeizadeh et al. | 利用无线网络数字孪生作为AI智能体编写代码和运行实验的风险无

限训练环境，使智能体能够将经验泛化到未见过的任务。 |
| [AgentBlackBox: Learning Counterfactual World Models for Debugging and Repairing Language Agents](http://arxiv.org/abs/2612.13437v1) | Guoshenghui Zhao et al. | 通过验证回放将失败的智能体执行转化为反事实监督，诊断失败并提出可执行的修复方案，推进智能体调试方法论。 |
| [OfficeRL: Training Office-Editing Agents via Verified Task Synthesis](http://arxiv.org/abs/2612.13448v1) | Mingxuan Li et al. | 生成经过验证的办公编辑任务（文档、电子表格、演示文稿）来训练LLM智能体

，扩展到知识工作领域的生产力应用，而非单一目的自动化。 |

### 🔧 方法与框架（新技术、基准、效率提升）

| 论文 | 作者 | 摘要 |
| :--- | :--- | :--- |
| [OSCP: Ordered State-Change Prediction for Reinforcement Learning of Agents](http://arxiv.org/abs/2612.13675v1) | Yaoyin Zhang et al. | 通过预测有序状态变化作为辅助任务，提升基础模型智能体的样本效率，解决交互环境中的监督稀缺问题。 |
| [Heimdal: A PII Masking Model That Outperforms OpenAI's Privacy Filter and GLiNER2](http://arxiv.org/abs/2612.13614v1) | Umair Mehmood Imam et al. | 提出Bineric Heimdal，在25种欧洲语言中将个人数据在LLM输入前掩码并在响应中恢复，在REDACT上实现7.9%的残余可见性。 |
| [TS-ICL v2: A Continuous Time Series Foundation Model for Forecasting, Imputation and Classification](http://arxiv.org/abs/2612.13597v1) | Branden Murray et al. | 通过因果先验从真实和合成时间序列中训练基础模型，实现跨领域稳健的零样本概率预测。 |
| [OverDrive: Fast and Fresh Serving of Vision-Language Driving Programs on Camera Streams](http://arxiv.org/abs/2612.13610v1) | Etienne Le Naour et al. | 将时间序列基础模型扩展到插补和表示学习之外，展示强大的零样本和多任务能力。 |
| [Safe Deployment-Time Learning from Untrusted Users](http://arxiv.org/abs/2612.13633v1) | Derda Kaymak et al. | 提出DTL管道，使用VLM/LLM检查来安全地从用户标签中学习新类别，缓解循环中不可信标注者的风险。 |
| [AI4Sci-Bench: End-To-End Science Tasks for AI Agents](http://arxiv.org/abs/2612.13502v1) | Guangze Luo et al. | 提出100个端到端科学分析任务，与10多家机构的研

究人员共同设计，涵盖生命科学等领域，为AI智能体科学能力评估树立新标杆。 |

### 📊 应用（领域特定、多模态、代码生成）

| 论文 | 作者 | 摘要 |
| :--- | :--- | :--- |
| [Program2Video: Visual Programs as a Unified Vocabulary for Controllable Video Generation](http://arxiv.org/abs/2612.13678v1) | Niladri Shekhar Dutt et al. | 引入视觉程序作为视频生成的控制接口，实现布局、运动和时序的精确时空规范，解决文本提示的局限性。 |
| [FORGE-Bench: Factory-Oriented Reasoning and Generation Evaluation for Industrial Video Generation](http://arxiv.org/abs/2612.13637v1) | Donggang Li et al. | 在工业任务保真度和操作准确性方面评估TI2V模型，超越视觉质量，推动视频生成在制造业的实际应用。 |
| [SimNet++: From Real Captures to Physically Interactive Worlds](http://arxiv.org/abs/2612.13621v1) | Quan Meng et al. | 从真实场景重建详细几何和物理结构，实现机器人与杂乱真实环境的物理合理交互。 |
| [Open-ended and auditable chemical discovery with AI agents](http://arxiv.org/abs/2612.13505v1) | Nicholas T. Runcie et al. | 引入SpecDeck，一个用于自动化解析分析化学测量的智能体框架，实现可审计的分子发现工作流。 |
| [Controlling Robot Behavior at Inference Time: Weights-based SAE Steering in Vision Language Action Models](http://arxiv.org/abs/2612.13645v1) | Sweta Jena et al. | 在推理时应用稀疏自编码器转向VLA模型进行行为控制，提升资源受限机器人环境中的可解释性。 |

---

## 3. 研究趋势信号

今天的论文揭示了几个趋同的趋势。**智能体自主性正在升级**：利用数字孪生进行自进化（论文35）、无需验证器的自监督技能学习（论文24）、通过反事实世界模型进行系统调试（论文50）都表明了持续后训练部署的推进。**基础模型扩展继续发展**，时间序列加入语言、视觉、音频成为接收通用处理的领域（论文20、41），而多语言和低资源适应也在扩展（论文28、46、49）。**安全性和可信性仍然至关重要**——PII掩码、来自不可信用户的部署时学习以及严格的毒性基准（论文17）都反映了真实世界AI的硬性要求。

**工业和科学应用**（FORGE-Bench、AI4Sci-Bench、SpecDeck）正在快速成熟，具有领域特定基准和智能体框架，专为专业工作流程而非玩具任务设计。

---

## 4. 值得深入阅读

1. [**AgentBlackBox: Learning Counterfactual World Models for Debugging and Repairing Language Agents**](http://arxiv.org/abs/2612.13437v1)
   - **阅读理由：** 这项工作解决了LLM智能体可靠性的根本问题——系统故障诊断和修复。反事实监督方法具有创新性，可

能泛化到语言智能体之外更广泛的自主系统。

2. [**AI4Sci-Bench: End-To-End Science Tasks for AI Agents**](http://arxiv.org/abs/2612.13502v1)
   - **阅读理由：** 这个基准测试包含100个任务，由10多家机构的活跃科学家共同设计，代表了AI智能体科学推理能力最严格的评估，确立了领域通用能力的新标准。

3. [**Knowing or Deferring? Decomposing Subject-Level Sycophancy in LLMs**](http://arxiv.org/abs/2612.13486v1)
   - **阅读理由：** 谄媚行为是一个常见问题。

该论文在57个MMLU科目和8个模型上量化了每个科目的可变性，揭示了高风险领域部署中的系统性脆弱性。 |</think>



---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*
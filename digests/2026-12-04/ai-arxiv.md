# ArXiv AI 研究日报 2026-12-04

> 数据来源: [ArXiv](https://arxiv.org/) (cs.AI, cs.CL, cs.LG) | 共 50 篇论文 | 生成时间: 2026-12-03 21:44 UTC

---

<think>The user wants me to translate the ArXiv AI Research Digest from English to Simplified Chinese. I need to:

1. Translate all the content while preserving the Markdown structure
2. Keep URLs, code spans, project names, etc. as-is
3. Use natural technical Chinese appropriate for a developer newsletter
4. Output ONLY the translation, no preamble or explanation

Let me carefully translate this document:

**Heading**: ArXiv AI Research Digest — December 4, 2026
- This is a newsletter digest title

**Section 1**: Today's Highlights
- Need to translate the summary paragraph about agent reasoning, curriculum learning, world models, efficiency, and evaluation

**Section 2**: Key Papers
- Translate all table content including paper titles, authors, and summaries
- Keep the category headings (🧠 🤖 🔧 📊)
- Keep the table structure

**Section 3**: Research Trend Signal
- Translate the emerging directions section

**Section 4**: Worth Deep Reading
- Translate the recommendations

Let me do this carefully, maintaining natural Chinese technical writing:

---

**ArXiv AI 每日文摘 — 2026年12月4日**

### 1. 今日亮点

Today's submissions → 今日投稿

reveal accelerating progress → 显示出加速进展

in agent reasoning and computer use → 在智能体推理和计算机操作方面

with multiple papers addressing → 多篇论文聚焦

the critical gap between plausible and grounded actions → 合理动作与有据动作之间的关键差距

The emergence of curriculum learning for LLM pretraining → LLM预训练的课程学习出现

signals a potential shift → 预示着潜在转变

from random training orders → 从随机训练顺序

while world models continue to mature → 而世界模型持续成熟

spanning video prediction, crash simulation, and video generation with motion-compensated codecs → 涵盖视频预测、碰撞仿真和运动补偿编解码视频生成


Efficiency innovations → 效率创新

dominate infrastructure work → 主导基础设施工作

including 65,000× latency reduction → 包括65000倍延迟降低

for log anomaly detection → 用于日志异常检测

and regulatory frameworks for speculative decoding → 以及推测解码的监管框架

Notably, several papers address evaluation and benchmarking gaps → 值得注意的是，多篇论文关注评估和基准测试的不足

LLM judges for financial QA → 用于金融问答的LLM评判模型

benchmarks for personal assistant agents → 个人助理性能评估标准

and methods to detect systematic defects in AI-generated code → 以及检测AI生成代码系统性缺陷的方法

I'll translate this section systematically, focusing on precise technical terminology and maintaining the original document's structure. I'll carefully map Chinese technical expressions to ensure accurate representation of the research landscape.

For the key papers section, I'll prepare to translate the categories and summaries, paying special attention to preserving the nuanced technical language around language models, agents, and machine learning techniques.

Large Language Models are emerging as critical research domains. Researchers like Animesh Jha are exploring curriculum learning strategies during pretraining, addressing historical inconsistencies in reinforcement learning and human learning approaches. Jekaterina Novikova's work examines financial QA evaluation, revealing that judge agreement metrics may not genuinely reflect model accuracy. Yihao Qiao and Sihao Hu focus on privacy mechanisms in linear attention memory, developing methods for selective record deletion. Hongbo Chen and Zihao Ren investigate neural network Lipschitz constants, which are crucial for understanding model robustness and generalization.

The research continues to highlight sophisticated techniques for improving language model reliability, evaluation, and interpretability. 神经形态计算研究探索计算完整性，展示生物启发的计算方法。自动驾驶领域的移动性预测研究正在开发先进的出行管理策略。神经信号建模通过脑电图基础模型推进神经科学人工智能发展。机器人感知研究聚焦物体持久性挑战，模仿人类理解物体稳定性的能力。

视觉推理技术正在革新视频世界建模，实现更动态、更精确的视觉理解。验证方法通过加性写入时间检查提高视觉准确性。领域适应策略正在开发，以增强人工智能模型的泛化能力。

航空事件提取研究正在开发生成性终端用户智能代理，提高信息处理效率。推理模型优化技术如StratEdit正在减少对强化学习的依赖，提高模型适应性。

神经正交回归探索高级函数逼近方法，推进机器学习的理论基础。机器人学习研究开发四足动物模拟器，探索运动和控制的复杂性。

医学成像领域通过多组公平分类和乳房X光检查人工智能分析，推动诊断技术的准确性。研究深入探讨复杂脚本识别和地下水问题分析，展现人工智能在专业领域的广泛应用潜力。

人工智能研究聚焦推理、效率和安全性。视觉语言模型和视觉记忆技术取得显著进展，引入运动补偿技术实现实时高性能处理。世界模型研究关注鲁棒性，通过适应性和进化方法提升空间推理能力。

新兴研究方向强调智能系统的可靠性、评估和适应机制。代理系统的可靠性、评估基础设施差距和效率优化成为关键探索领域。

这些创新研究正在推动人工智能技术向更智能、更高效的方向发展。
</think>


ArXiv AI 每日文摘 — 2026年12月4日

### 1. 今日亮点

今日投稿显示，**智能体推理与计算机操作**领域正加速推进，多篇论文聚焦于合理动作与有据动作之间的关键差距。**LLM预训练的课程学习**出现，预示着从随机训练顺序的潜在转变；**世界模型**持续成熟——涵盖视频预测、碰撞仿真和运动补偿编解码视频生成。**效率创新**主导基础设施工作，包括日志异常检测65000倍延迟降低，以及推测解码的监管框架。值得注意的是，多篇论文关注**评估与基准测试缺口**：用于金融问答的LLM评判模型、个人助理性能基准测试，以及检测AI生成代码系统性缺陷的方法。

---

### 2. 重点论文

#### 🧠 大语言模型（架构、训练、对齐、评估）

| 论文 | 作者 | 摘要 |
| :--- | :--- | :--- |
| [Generative Curriculum Learning](http://arxiv.org/abs/2612.04319v1) | Animesh Jha 等 | 系统性地实现并评估LLM预训练的课程学习策略，解决了该方法在强化学习和人类学习中虽具吸引力却难以一致的长期问题。 |
| [What the Judge Sees Decides What It Measures](http://arxiv.org/abs/2612.04322v1) | Jekaterina Novikova 等 | 在19,269道可验证金融问答项上评估LLM评判模型，发现评判一致性的信号可能无法反映真实准确率，质疑廉价评估方法的有效性。 |
| [Unwrite: Deleting Records from Linear Attention Memory without Replay](http://arxiv.org/abs/2612.04321v1) | Yihao Qiao, Sihao Hu | 实现线性注意力模型中的选择性记录删除，解决标准softmax注意力的KV删除失效时的隐私和纠错需求。 |
| [FLIP: Fast and Accurate Global Lipschitz Estimation](http://arxiv.org/abs/2612.04353v1) | Hongbo Chen, Zihao Ren | 同时实现神经网络Lipschitz常数估计的速度与紧致性，对鲁棒性、泛化边界和大规模训练稳定性至关重要。 |
| [StratEdit: Curing Overthinking via 0.3% Weight Edits Without RL](http://arxiv.org/abs/2612.04220v1) | Qihong Lin 等 | 证明最小权重编辑即可重塑链式思维推理节奏，消除昂贵的过度思考且无需强化学习。 |

#### 🤖 智能体与推理（规划、工具使用、多智能体、思维链）

| 论文 | 作者 | 摘要 |
| :--- | :--- | :--- |
| [Grounded Policy Learning for Computer Use Agents](http://arxiv.org/abs/2612.04357v1) | Hyunseo Yang 等 | 解决LLM智能体在屏幕上采取看似合理但与视觉证据脱节动作的"接地"问题，将模型输出与实际视觉信息对齐。 |
| [Inferring cognitive profiles with cognition-conditioned deep inverse planning](http://arxiv.org/abs/2612.04336v1) | Sounak Banerjee 等 | 通过逆规划从人类行为推断认知画像，使模型能更好地预测有限理性智能体解决复杂任务的方式。 |
| [What Survives Preregistered Testing in Multi-Agent Handoffs?](http://arxiv.org/abs/2612.04274v1) | Xiaobo Chen 等 | 测试哪些编排器和交接设计能防止通过子智能体检查但违反用户约束的合并计划。 |
| [Shell or Screen? Benchmarking Personal Assistant Agents](http://arxiv.org/abs/2612.04217v1) | Kangjia Zhao 等 | 引入共享计算机上运行的智能体基准测试，揭示依赖共同知识的请求因规格不完整而导致的失败模式。 |
| [Additive write-time verification corrects early-committed visual errors](http://arxiv.org/abs/2612.04227v1) | Chenxi He, Pietro Liò | 表明解码时的提交时机决定错误传播，写时验证可缓解依赖区间的损坏。 |

#### 🔧 方法与框架（新技术、基准测试、效率改进）

| 论文 | 作者 | 摘要 |
| :--- | :--- | :--- |
| [SpatialDarwin: Harness Evolution for Spatial Reasoning](http://arxiv.org/abs/2612.04338v1) | Shwetha Ram 等 | 进化生成改进VLM空间推理的harness，表明差距主要在于程序性而非感知性。 |
| [Synchro: Learning a Unified Video World Model](http://arxiv.org/abs/2612.04228v1) | Zun Wang 等 | 通过视图-时间自回归统一单人/多人及源视频世界建模，生成跨视角一致的视频片段。 |
| [Superlog Photon 1.0: Matching Frontier LLM Accuracy at 65,000× Lower Latency](http://arxiv.org/abs/2612.04258v1) | Arseniy Shishaev 等 | 在CPU上实现LLM级日志异常检测，极致延迟降低可在高容量流上实现实时部署。 |
| [CodecMem: Fast and Adaptive Visual Memory](http://arxiv.org/abs/2612.04174v1) | Liyuan Zhu 等 | 引入视频/世界模型运动补偿tubelet编解码，实现100+fps编码及自适应内存管理。 |
| [Locally Correct, Globally Wrong: Defects in Agent-Built Systems](http://arxiv.org/abs/2612.04234v1) | Ding Lin Lee 等 | 追溯95个通过测试但人类测试失败的人工智能智能体代码缺陷，识别智能体生成缺陷的系统性模式。 |

#### 📊 应用（领域专用、多模态、代码生成）

| 论文 | 作者 | 摘要 |
| :--- | :--- | :--- |
| [AfterMath: Predicting 3D World Motion from Human and Robot Actions](http://arxiv.org/abs/2612.04328v1) | Suyu Ye 等 | 从初始图像和点图预测动作对3D点轨迹的影响，通过动作条件预测推进物理智能。 |
| [PENNe: Enabling Quantum-Mechanical Accuracy at Biomolecular Scale](http://arxiv.org/abs/2612.04288v1) | Sebastian Dick 等 | 实现生物分子能量预测的量子力学精度，支持蛋白质折叠和药物结合的准确模拟。 |
| [Crashtral: A Foundation Model for Full-Vehicle Crash Simulation](http://arxiv.org/abs/2612.04257v1) | Benjamin Holzschuh 等 | 将整车碰撞仿真从小时/天级降至分钟级，推动车辆安全开发变革。 |
| [Anatomical Redundancy for Calibrating Mammography AI](http://arxiv.org/abs/2612.04196v1) | Parham Shafie 等 | 利用无标注的解剖冗余信号跨扫描仪和协议变化校准人工智能癌症风险预测，无需多年随访数据。 |
| [JeVLM: System 1.5 Made Easy for VLMs](http://arxiv.org/abs/2612.04177v1) | Shihua Zhang 等 | 探索单一VLM中的混合System 1/2运作，可能结合快速直觉判断与深思熟虑推理。 |
| [DoomShift: How Much Adaptation Do World Models Need Under Domain Shift?](http://arxiv.org/abs/2612.04225v1) | Rohan Nagabhirava 等 | 评估世界模型在分布偏移下的鲁棒性，揭示即使物理不变小幅视觉变化也会导致输出显著漂移。 |

---

### 3. 研究趋势信号

今日投稿揭示以下**新兴方向**：

**智能体可靠性体系**：多篇论文针对智能体（代码生成、交接、计算机操作）中"局部正确、全局错误"的失败模式。这标志着智能体研究从能力演示向系统性可靠性工程的成熟。

**世界模型扩散**：除机器人领域外，世界模型现已涵盖碰撞仿真、视频生成和日志异常检测——从预测模型扩展为跨领域的生成式仿真器。

**效率即差异化**：随着推理成本主导部署，聚焦65000倍延迟改善和内存压缩的论文表明，算法效率正成为与准确性同等重要的研究方向。

**评估基础设施缺口**：多篇论文揭示当前基准测试的不足——LLM评判模型测量的东西不明确、智能体在规格不完整时失败、缺陷逃过自动化测试。这预示着一波评估研究即将到来。

**课程学习复兴**：课程学习在LLM预训练中的失败（尽管在强化学习和人类学习中成功）表明，大规模有效序列训练数据的方式仍存在基本问题。

---

### 4. 值得深度阅读

1. **[Generative Curriculum Learning](http://arxiv.org/abs/2612.04319v1)** — 作者系统性地解决了课程学习为何在LLM中失败尽管在强化学习和人类学习中有效的问题。理解有效课程排序的边界条件可能解锁显著的预训练改进。

2. **[What Survives Preregistered Testing in Multi-Agent Handoffs?](http://arxiv.org/abs/2612.04274v1)** — 发现单独智能体检查通过但合并计划违反约束，揭示了编排中的根本性挑战。这对生产环境部署多智能体系统有直接影响。

3. **[DoomShift: How Much Adaptation Do World Models Need Under Domain Shift?](http://arxiv.org/abs/2612.04225v1)** — 发现世界模型在轻微视觉偏移下失败尽管物理不变，暴露了关键的泛化差距。该工作为定义世界模型部署成功的问题提供了诊断和评估框架。

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*
# ArXiv AI 研究日报 2026-12-01

> 数据来源: [ArXiv](https://arxiv.org/) (cs.AI, cs.CL, cs.LG) | 共 50 篇论文 | 生成时间: 2026-12-01 11:08 UTC

---

<think>The user wants me to translate this ArXiv AI Research Digest from English to Simplified Chinese. Let me translate it carefully while preserving all formatting, links, technical terms, and maintaining a natural Chinese technical newsletter register.

Let me go through section by section:

1. Title and header
2. Today's Highlights
3. Key Papers (tables)
4. Research Trend Signal
5. Worth Deep Reading

I need to:
- Keep all URLs intact
- Keep all technical terms, project names, etc. as-is
- Use natural Chinese technical register
- Preserve markdown structure exactly
- Maintain tables with proper formatting

Let me translate:
</think>


# ArXiv AI 研究速递

**日期：** 2026-12-01 | **分类：** cs.AI, cs.CL, cs.LG

---

## 1. 今日要点

今日 ArXiv 投稿揭示了三个相互关联方向的强劲发展势能。首先，**移动端 AI 部署** 迎来里程碑——Millie 2 展示了 177B 参数模型在手机上以百万 token 上下文运行——这突破了边缘设备的能力边界。其次，**安全与信任** 仍是重中之重：SelfGuard 应对多模态越狱检测，而关于 LLM 隐私泄露和水印有效性的新研究则暴露了隐私防线的漏洞。第三，**智能体架构** 正从任务型智能体向具备持续经验积累的 Bot 演进——这一转变对人机交互模式具有深远影响。

---

## 2. 重点论文

### 🧠 大语言模型

| 论文 | 作者 | 摘要 |
| :--- | :--- | :--- |
| [Millie 2: Streaming a 177-Billion-Parameter Language Model on Phones at Million-Token Context](http://arxiv.org/abs/2611.41874v1) | Ben Krause et al. | 展示了 177B 参数 LLM 在 iPhone 18 Pro 上以 9.9–14.1 tokens/s 的速度运行，支持百万 token 上下文。这项工作打破了大型模型仅限云端运行的传统，对隐私敏感型应用具有深远意义。 |
| [When and Why Muon Wins: A Complexity-Theoretic Separation from SGD](http://arxiv.org/abs/2611.41906v1) | Hongyi Tao et al. | 为 Muon 优化器在特定复杂度条件下超越 SGD 的实证成功提供了理论依据，建立了优化器选择的原理性框架。 |
| [LLMs Leak Secrets Through Unrelated Outputs](http://arxiv.org/abs/2611.41785v1) | Kayshav Bhardwaj et al. | 发现机密上下文会影响非相关任务的 token 概率分布，造成推理时统计隐私泄露通道。揭示了 LLM 隐私防御基本假设的不足。 |
| [Are AI Watermarks Valid?](http://arxiv.org/abs/2611.41706v1) | Nghi Dao et al. | 系统性评估水印方案，发现其频繁无法达到宣传的假阳性率控制。提供了严格的测试框架，揭露了理论保证与实际性能之间的鸿沟。 |
| [Train Once, Transfer Where? Better Alignment Does Not Mean Better Probe Transfer](http://arxiv.org/abs/2611.41870v1) | Engin Deniz Alpman et al. | 证明了在一个 LLM 上训练的线性探针往往无法迁移到其他模型，挑战了跨模型通用表征的假设。发现对齐质量不能保证探针的可迁移性。 |

### 🤖 智能体与推理

| 论文 | 作者 | 摘要 |
| :--- | :--- | :--- |
| [EnvOpt: Closed-Loop Environment Optimization for Agent Post-Training](http://arxiv.org/abs/2611.41901v1) | Zisu Huang et al. | 引入基于可执行环境优化的数据驱动递归自我改进方法，用于工具型智能体的后训练。解决了智能体通过交互进化时数据循环的一致性维护问题。 |
| [The second half of harness design: from agents to Bots](http://arxiv.org/abs/2611.41723v1) | Zehua Zeng et al. | 提出从任务型智能体向具备持续经验积累、目标自适应和长期人类协作能力的 Bot 转变。为下一代 AI 系统阐述了架构层面的影响。 |
| [A Self-Hosted, Time-Budgeted Agent for Lean Proof Refactoring with an Open-Weight Model](http://arxiv.org/abs/2611.41820v1) | Ke Zhang et al. | 描述了使用开放权重 LLM 进行 Lean 4 形式化定理证明和证明重构的智能体，无需专门的证明提示。展示了通用模型在自动化形式验证中的实际应用。 |
| [Seen Is Set in Stone: Do LLM Agents Know When Not to Look?](http://arxiv.org/abs/2611.41883v1) | Donghua Zhang et al. | 在时间穿越测试平台上检验智能体是否能识别观察失败——该平台中读取记录持续存在但选项可能消失。揭露了智能体对信息可靠性认知的局限性。 |

### 🔧 方法与框架

| 论文 | 作者 | 摘要 |
| :--- | :--- | :--- |
| [SelfGuard: Self-Supervised Deviation Modeling for Multi-Modal Jailbreak Detection](http://arxiv.org/abs/2611.41910v1) | Chenchen Jing et al. | 提出利用正常行为偏离建模进行多模态越狱攻击的自监督检测方法。通过创新的自监督方法解决了有害训练数据稀缺问题。 |
| [Fast to Start, Slow to Finish: Revisiting Position-Independent Caching for Reasoning Models](http://arxiv.org/abs/2611.41720v1) | Shuxiao Xie et al. | 引入位置无关缓存（PIC），支持跨不同分块顺序的 KV 缓存复用，显著降低推理模型在常见提示结构下的首 token 延迟。 |
| [FLAME: Federated Laplace-Aligned Mixture of Experts for Personalized LLM Fine-Tuning](http://arxiv.org/abs/2611.41732v1) | Haotian Xiang et al. | 将联邦学习与专家混合模型及拉普拉斯对齐的不确定性估计相结合，用于个性化 LLM 适配。在数据异构环境下兼顾性能与可靠性。 |
| [Prefix-LM: Prefix-Invariant Transformers for Width-Adaptive Progressive Inference](http://arxiv.org/abs/2611.41819v1) | Riccardo Zaccone et al. | 支持基于 token 难度的自回归生成中可变计算分配，在不牺牲质量的前提下提升效率。是生产级 LLM 自适应推理的重要进展。 |
| [Scaling Mixture-of-Experts Image Generators with Better Representations](http://arxiv.org/abs/2611.41781v1) | Junchen Liu et al. | 将稀疏 MoE 架构从语言领域适配到视觉生成，传统的 token 级专家路由在此失效。提出了更好的表征方案，使图像生成器得以高效扩展。 |

### 📊 应用

| 论文 | 作者 | 摘要 |
| :--- | :--- | :--- |
| [FormalGen: Agentic formalization and verification of physical mechanisms for compositional design](http://arxiv.org/abs/2611.41809v1) | Lee Marom et al. | 使 AI 能够对物理科学进行形式化数学推理，组合并验证物理现实的表征。将 AI 推理范式从开放式扩展到形式化领域。 |
| [Echo4DMesh: Temporally Consistent 4D Cardiac Mesh Reconstruction from Sparse Echocardiography](http://arxiv.org/abs/2611.41753v1) | Yanan Liu et al. | 利用条件 SDF 和形状先验，从稀疏回声数据耦合患者特异性几何估计与时序一致的网格生成。推进心脏影像在诊断和手术规划中的应用。 |
| [Perception Before Simulation: Sketch-Based Generation of Multibody Simulation Code With Vision Language Models](http://arxiv.org/abs/2611.41871v1) | Tobias Möltner et al. | 使用 VLM 从机械草图而非冗长文本生成多体仿真模型，降低了复杂系统建模的描述复杂度和错误率。 |
| [Dahlia: An MLLM-Based Metric for Fine-Grained Text-Audio Alignment in Text-to-Audio Generation](http://arxiv.org/abs/2611.41822v1) | Shuitsu Koyama et al. | 引入基于 MLLM 的评估指标，用于文本到音频生成中的细粒度语义对齐，解决了 CLAPScore 等嵌入相似度方法的局限性。 |

---

## 3. 研究趋势信号

今日投稿释放出若干新兴方向的信号。**边缘智能** 正在加速：移动端 LLM 部署已达到 177B 参数——这一轨迹表明云端可选的 AI 即将触手可及。**智能体持久化** 代表了概念上的转变：从无状态任务执行器到具备记忆、目标自适应和跨任务关联的 Bot，这从根本上改变了部署架构。**安全研究** 正走向成熟：从攻击分类学迈向系统性评估——水印有效性测试和隐私泄露量化建立了防御能力的严格基准。**多模态推理** 日益关注跨模态越狱和草图到仿真的生成，反映了真实部署场景的复杂性。最后，**形式化 AI** 作为独立方向崭露：FormalGen 将智能体推理应用于物理系统的数学验证——这是神经与符号方法融合的有前景桥梁。

---

## 4. 值得深入研读

1. **[Millie 2: Streaming a 177-Billion-Parameter Language Model on Phones at Million-Token Context](http://arxiv.org/abs/2611.41874v1)** — 这项工作代表了边缘 AI 的分水岭。理解使 177B 参数能在 12GB 内存上运行所需的压缩、注意力机制和内存管理技术，将为未来移动端部署策略提供参考，并重塑 AI 运行位置的既有认知。

2. **[LLMs Leak Secrets Through Unrelated Outputs](http://arxiv.org/abs/2611.41785v1)** — 这篇论文揭露了 LLM 隐私假设中一个根本性漏洞，其影响远超明显的内容重复。统计通道分析既提供了理论洞察，也对任何涉及敏感上下文的部署具有实际指导意义。

3. **[FormalGen: Agentic formalization and verification of physical mechanisms for compositional design](http://arxiv.org/abs/2611.41809v1)** — AI 从开放式推理向形式化推理的转变映射了一个更宏观的成熟轨迹。这项工作展示了智能体 AI 如何通过构建和验证物理表征来推动科学发现——这一方向具有深远的长期意义。

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*
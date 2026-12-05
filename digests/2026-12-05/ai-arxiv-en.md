# ArXiv AI Research Digest 2026-12-05

> Source: [ArXiv](https://arxiv.org/) (cs.AI, cs.CL, cs.LG) | 50 papers | Generated: 2026-12-05 03:47 UTC

---

<think>The user wants a structured ArXiv AI Research Digest in English based on 50 recent AI-related papers from ArXiv (cs.AI, cs.CL, cs.LG categories) dated 2026-12-05. I need to follow the exact format they specified:

1. Today's Highlights - 3-5 sentences on significant research directions
2. Key Papers - 8-15 papers organized by 4 themes, each with a Markdown table
3. Research Trend Signal - 100-200 words
4. Worth Deep Reading - 2-3 papers with reasoning

Let me analyze the papers and organize them by theme:

**🧠 Large Language Models:**
- Linear Representation Hypothesis (2612.06321)
- Learning to Learn Experiential Knowledge (2612.06319)
- Not Every Token Deserves Softmax (2612.06302)
- Take It with a Grain of Salt: Watermarking and UQ (2612.06243)
- Path Grammars (2612.06231)
- HeadStart: Speculative Decoding (2612.06227)
- Scaling Laws for End-to-End LeVJEPA Pretraining (2612.06223)
- On use and limitations of LLMs in historical scholarship (2612.06215)
- What a Full Patch Can Tell Us (2612.06206)
- Numerical Replay and Majority Voting (2612.06170)
- USC AIHub (2612.06141)
- MedLean (2612.06157) - more application
- Style or Signature? (2612.06172) - more application

**🤖 Agents & Reasoning:**
- Agentic Geometric Perception (2612.06322)
- FireAnt: Efficient on-device agentic phone control (2612.06285)
- Language to Co-Design (2612.06259)


- RoboLINE: Learning Interaction-Aware Navigation (2612.06297)
- Waiting for Gödel: Self-Improving Agents (2612.06167)

**🔧 Methods & Frameworks:**
- LiteCa: Memory-Efficient Feature Caching (2612.06318)
- Introspective Features for Failure Prediction (2612.06308)
- Low-entanglement tensor-network reservoir computing (2612.06309)
- Multi-circuit learning of differentiable noise model (2612.06305)
- MINDI: Missing Instance Dimension (2612.06304)
- What Extra Euler Steps Reveal About Residual Networks (2612.06303)
- Rescaling shapes geometry and dynamics (2612.06200)
- CADRoom3D (2612.06233)
- PLAIDEval (2612.06258)
- Rethinking Text Simplification Evaluation (2612.06254)
- GlimpseBC: Saccadic Visual Policies (2612.06251)
- Wind2Damage (2612.06178)
- A Mixed-Integer Optimization Approach (2612.06175)
- Class-Conditional Coverage from Label Proportions (2612.06183)
- Differentiable 3D Quantum Transport (2612.06186)
- NetHack+ (2612.06161)
- Preference-guided Pareto enhancement (2612.06155)
- Revisiting Machine Learning for Koopman Operator Methods (2612.06148)
- RAPID: Distill models in-domain (2612.06138)
- Fast Training, Faster Inference for Speech LLMs (2612.06192)
- GLANCE: Global-Local Alignment (2612.06225)
- DarijaEEG (2612.06184)
- Diffusion-Based View Synthesis (2612.06207)
- DDMD-V: Distilling Video Generator (2612.06298)
- SuGA: Surgical Gradient Alignment (2612.06289)

**📊 Applications:**
- Training Expressive Video Diffusion World Models (2612.06312)
- Sphere Encoders for One-Step T2I (2612.06311)
- Self-Reinforcing Creativity in Diffusion (2612.06302)
- Not All Tokens Are Worth Seeing (2612.06293)
- Dynamical systems theory of reward-modulated learning (2612.06281)
- Multi-View Representation Learning (2612.06239)
- Deviant Machines 2.0 (2612.06139)

From these papers, I'm identifying those with the most significant impact and novelty. The top candidates include the multi-circuit learning approach for noise models, the missing instance dimension analysis, the scaling laws for JEPA pretraining, and the mixed-integer optimization framework. These span fundamental theoretical contributions across different domains.

From an applied perspective, several papers stand out: the efficient on-device agentic phone control demonstrates practical deployment constraints, while the expressive video diffusion world models and agentic geometric perception show real-world applicability. The language-to-co-design work bridges simulation and robotics effectively.

The most compelling papers to highlight are those with clear methodological advances and practical relevance—particularly the ones addressing fundamental limitations in current approaches while offering solutions that could generalize across multiple domains. Looking at the key research directions emerging from these papers: there's significant work on efficient inference through techniques like speculative decoding and distillation, architectural innovations in representation learning through JEPA and tensor networks, agent systems that can handle long-horizon planning and self-improvement, and practical applications in robotics, video generation, and visual reasoning. The most notable contributions span memory-efficient caching for diffusion models, end-to-end scaling laws for predictive architectures, and systems for real-world agent deployment in autonomous phone control and robot navigation.

The critical papers to examine include the JEPA scaling analysis for understanding representation learning dynamics, the self-improving agents framework for recursive capability gains, and the FireAnt system for efficient on-device deployment. The missing instance dimension work in visual models and the language-to-robot-design integration also represent important methodological advances worth investigating in depth.
</think>


# ArXiv AI Research Digest

**December 5, 2026** | Categories: cs.AI, cs.CL, cs.LG

---

## 1. Today's Highlights

Today's submissions reveal strong momentum in **efficient inference and deployment** for foundation models—papers on speculative decoding, model distillation, and memory-efficient caching suggest the field is actively addressing the latency and compute barriers limiting real-world deployment. **Multi-agent and embodied AI** emerges as another focal point, with work on robotic world models, interaction-aware navigation, and on-device phone control demonstrating increasingly practical agent capabilities. The **JEPA paradigm** gains empirical grounding through systematic scaling law analysis, potentially offering a more sample-efficient alternative to traditional contrastive or autoregressive pretraining. Finally, **recursive self-improvement** in AI agents is explicitly studied for the first time, marking a cautious but necessary step toward understanding increasingly autonomous AI systems.

---

## 2. Key Papers

### 🧠 Large Language Models

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [Scaling Laws for End-to-End LeVJEPA Pretraining](http://arxiv.org/abs/2612.06223v1) | Andy Zeyi Liu, Haoran Sun, et al. | Presents the first systematic scaling study for JEPA pretraining, identifying compute- and data-efficient regimes that could shift paradigm preferences toward representation-space learning. |
| [Take It with a Grain of Salt: When Watermarking Undermines Uncertainty Quantification](http://arxiv.org/abs/2612.06243v1) | Mohit Singh Chauhan, Dylan Bouchard | Demonstrates that LLM watermarking schemes systematically distort token probability distributions, undermining confidence-based uncertainty quantification methods. |
| [HeadStart: Verifier-Guided Parallel Drafting for Speculative Decoding](http://arxiv.org/abs/2612.06227v1) | Disha Maheshwari, Yong Liu, et al. | Overlaps drafting and verification phases in speculative decoding via verifier guidance, reducing pipeline bubbles for faster LLM inference. |
| [On the use and limitations of large language models in historical scholarship](http://arxiv.org/abs/2612.06215v1) | Holle Meding, Aurel Daugs | Systematically addresses hallucinations, chrono-insensitivity, and epistemological risks of deploying LLMs in historical research workflows. |
| [Rethinking Text Simplification Evaluation as Preference Learning](http://arxiv.org/abs/2612.06254v1) | Michele Papucci, Felice Dell'Orletta, et al. | Reformulates text simplification metrics as preference learning rather than absolute rating prediction, improving alignment with human judgment. |

---

### 🤖 Agents & Reasoning

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [Agentic Geometric Perception](http://arxiv.org/abs/2612.06322v1) | Seokju Cho, Chan Hee Song, et al. | Explores dynamic tool composition and adaptive strategy in AI agents for 3D scene understanding, moving beyond fixed procedural perception pipelines. |
| [FireAnt: Efficient on-device agentic phone control](http://arxiv.org/abs/2612.06285v1) | Amir Jalalirad, Tribhuvanesh Orekondy, et al. | Optimizes the entire GUI-agent stack (not just policy) for on-device deployment, achieving practical phone automation within mobile compute constraints. |
| [Language to Co-Design (L2D): Towards Self Evolving Robots](http://arxiv.org/abs/2612.06259v1) | Kehlani Fay, Michael Tolley, et al. | Enables natural language specification of robot morphology and control, collapsing the iteration cycle between design and behavior. |
| [RoboLINE: Learning Interaction-Aware Navigation](http://arxiv.org/abs/2612.06297v1) | Mingfei Chen, Amrita Mazumdar, et al. | Derives social navigation and task-interrupt handling policies from egocentric human videos for humanoid robot deployment in human-centric environments. |
| [Waiting for Gödel: Do Self-Improving Agents Improve at Improving?](http://arxiv.org/abs/2612.06167v1) | Anja Surina, Thomas Foster, et al. | Provides first quantitative measurement of recursive self-improvement feedback strength in AI agents, a critical step toward understanding autonomous capability gains. |

---

### 🔧 Methods & Frameworks

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [MINDI: The Missing Instance Dimension in Visual Foundation Models](http://arxiv.org/abs/2612.06304v1) | Florent Chiaroni, Ola Ahmad | Identifies and addresses instance-level discrimination deficiency in dense visual features, enabling better individual object separation. |
| [Multi-circuit learning of a differentiable noise model](http://arxiv.org/abs/2612.06305v1) | Ryo Sakai, Yu Yamashiro | Learns device-wide quantum noise models end-to-end from diverse circuit statistics, enabling scalable quantum processor characterization. |
| [What Extra Euler Steps Reveal About Residual Networks](http://arxiv.org/abs/2612.06303v1) | Jaume Ivars Grimalt | Probes trained ResNets as ODE integrators by applying blocks multiple times at inference, revealing feature dynamics without retraining. |
| [CADRoom3D: One Image, Shared Geometry, Structured Rooms](http://arxiv.org/abs/2612.06233v1) | Can Gümeli, Weihang Li, et al. | Recovers CAD objects and room structure from single images using shared geometric features, enabling structured 3D scene reconstruction. |
| [GlimpseBC: Learning Saccadic Visual Policies](http://arxiv.org/abs/2612.06251v1) | Ijay Narang, Jia Deng | Learns where to look and what to imitate jointly under hard pixel constraints, mimicking foveal attention for efficient visual control. |
| [RAPID: How to distill models in-domain (fast)](http://arxiv.org/abs/2612.06138v1) | Felix B. Mueller, Jan F. Meier, et al. | Enables fast in-domain distillation of vision foundation models, reducing deployment costs while preserving task-relevant capabilities. |

---

### 📊 Applications

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [Training Expressive Video Diffusion World Models from Scratch in Under 50 GPU Hours](http://arxiv.org/abs/2612.06312v1) | Jerry Xiong, Ying Shen, et al. | Demonstrates practical training of expressive video diffusion world models under compute constraints, democratizing research in embodied simulation. |
| [Sphere Encoders for One-Step Text-to-Image Generation](http://arxiv.org/abs/2612.06311v1) | Ruchit Rawal, Menglin Jia, et al. | Extends sphere encoders for single-step image generation, offering an alternative to diffusion-based approaches with inherent speed advantages. |
| [Self-Reinforcing Creativity in Diffusion Generative Models](http://arxiv.org/abs/2612.06302v1) | Maya Vishnevsky, Shelly Golan, et al. | Fine-tuning method that enhances creative capacity of diffusion models beyond training data generalization, enabling novel and meaningful synthesis. |
| [Not All Tokens Are Worth Seeing: Background Tokens in Video Reasoning](http://arxiv.org/abs/2612.06293v1) | Saman Motamed, Minghao Chen, et al. | Demonstrates that foreground-focused tokenization improves video VQA, suggesting computational budget should prioritize moving objects over static backgrounds. |
| [Diffusion-Based View Synthesis Revisited](http://arxiv.org/abs/2612.06207v1) | Jian Zhang, Bangya Liu, et al. | Adapts pretrained video diffusion models for novel view synthesis without invasive conditioning, preserving model priors for 3D understanding. |
| [MedLean: Formal Medical Verification as Safety World Model](http://arxiv.org/abs/2612.06157v1) | Zhihao Tang, Chao Li, et al. | Integrates formal medical verification with MLLMs to create auditable safety-critical care plans, addressing opacity in clinical AI decision-making. |

---

## 3. Research Trend Signal

Today's batch signals several emerging trajectories. **Efficient agent deployment** is maturing beyond policy optimization to co-design system stacks—including GUI interfaces and interaction protocols—enabling practical autonomous systems on edge hardware. **Representation learning** is experiencing a shift: JEPA scaling laws suggest the community may be reconsidering autoregressive and contrastive pretraining in favor of predictive approaches in latent space, potentially offering better sample efficiency. **Recursive AI improvement** has moved from theoretical speculation to empirical measurement, indicating growing comfort studying safety-critical capability amplification. Finally, **domain-specific foundation models** (medical verification, robotics, quantum systems) continue to proliferate, with integration strategies—combining formal methods with neural approaches—that could define next-generation AI engineering patterns.

---

## 4. Worth Deep Reading

1. **[Scaling Laws for End-to-End LeVJEPA Pretraining](http://arxiv.org/abs/2612.06223v1)** — First systematic scaling study for JEPA provides essential empirical grounding for what could become the dominant self-supervised paradigm in vision and robotics. Understanding the compute-data tradeoff here will inform future model development.

2. **[Waiting for Gödel: Do Self-Improving Agents Improve at Improving?](http://arxiv.org/abs/2612.06167v1)** — As AI systems increasingly contribute to their own development, this paper provides the first rigorous attempt to quantify recursive improvement. The methodology and findings will likely become reference points for AI governance and capability forecasting.

3. **[FireAnt: Efficient on-device agentic phone control](http://arxiv.org/abs/2612.06285v1)** — Rather than treating deployment as an afterthought, this work redesigns the full agent-GUI system co-optimization problem. The approach of treating the environment as mutable is novel and may generalize to other embodied agent scenarios.

---

---
*This digest is auto-generated by [agents-radar](https://github.com/kouweizhu/agents-radar).*
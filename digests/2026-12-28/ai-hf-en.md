# Hugging Face Trending Models Weekly 2026-12-28

> Source: [Hugging Face Hub](https://huggingface.co/) | 30 models | Generated: 2026-12-28 02:20 UTC

---

<think>The user wants a structured Hugging Face Trending Models Digest in English. This is a straightforward formatting task based on the provided data. I need to:

1. Summarize the most notable trends in 3-5 sentences
2. Organize models into categories and render markdown tables
3. Write ecosystem signal analysis (100-200 words)
4. Recommend 2-3 models worth exploring

Let me categorize the models:

**🧠 Language Models (LLMs, chat models, instruction-tuned):**
- zai-org/GLM-5.4 (text-generation)
- FermionResearch/Neutrino-2 (text-generation, reasoning)
- nvidia/Nemotron-Labs-Cascade-3-30B-A3B (text-generation)
- TelegramMessenger/TinyASR (ASR - this is speech, not LLM)
- LoyalAI/loyal-6gb (text-generation)
- nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF (text-generation)
- nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16 (text-generation)
- Sauers/daughter-eim1 (text-generation)

**🎨 Multimodal & Generation (image, video, audio, text-to-X):**
- meta-models/Muse-Glimmer-1.5-30B (image-text-to-text)
- mistralai/NemoChonk-Nano-95B-A7B-Preview (image-text-to-text)
- Qwen/Qwen4-35B-A3B (image-text-to-text)
- deepseek-ai/DeepSeek-V4.1-Flash-1214 (image-text-to-text)
- inclusionAI/Ling-3.3-flash (image-text-to-text)
- tencent/Hy4.1-flash (image-text-to-text)


- Lightricks/LTX-2.5 (image-to-video)
- apple/FLiTo (image-to-3d)
- AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF (image-text-to-text)
- unsloth/Qwen4-35B-A3B-GGUF (image-text-to-text)
- facebook/ActionMeshV2 (image-to-3d)
- black-forest-labs/flux-3-image-klein-comfy (image-to-image)
- Zyphra/ZONOS3-Small (any-to-any, text-to-audio)
- ideogram-ai/Ideogram-4.6-dev-Comfy (image-to-image)
- DataifyResearch/Minimax-h3_Singularity_V3 (image-to-video)

Now I'll organize these by category and prepare the markdown tables for each section.

The specialized models include neuphonic's text-to-speech offering and Sauers' poetry-focused model. For the quantized and fine-tuned variants, ISTA-DASLab has released several GGUF versions: Muse-Glimmer-1.5-30B with GSQ and RCO quantization, unsloth's Muse-Glimmer-1.5-30B GGUF, AtomicChat's uncensored variant, ISTA-DASLab's NemoChonk and DeepSeek variants with GSQ and RCO quantization, and another Qwen4-35B GGUF version from ISTA-DASLab.

I'm noticing the downloads are presented without separators in the source data, so I'll preserve them as-is without adding formatting.
</think>


## Hugging Face Trending Models Digest

**Date: December 28, 2026**

---

### 1. Today's Highlights

The Qwen4 family dominates this week's trending charts, with the base **Qwen4-35B-A3B** earning nearly 12,000 likes and over 567K downloads. Video generation continues to surge, as evidenced by **Lightricks/LTX-2.5** (17,618 likes) and **DataifyResearch/Minimax-h3_Singularity_V3** pulling nearly 740K downloads. Community quantization efforts around Qwen4 and Muse-Glimmer are generating massive traction, with some GGUF variants exceeding 7-46 million downloads. The emergence of "uncensored" variants from AtomicChat signals growing demand for unfiltered language models in creative and research applications.

---

### 2. Trending Models

#### 🧠 Language Models (LLMs, chat models, instruction-tuned)

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) | Qwen | 11,987 | 567,520 | Qwen's latest MoE 35B model with 3B active parameters, offering strong multimodal capabilities and Apache-2.0 licensing. Trending for its exceptional performance-per-parameter ratio and widespread community adoption. |
| [deepseek-ai/DeepSeek-V4.1-Flash-1214](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214) | deepseek-ai | 5,332 | 235,891 | DeepSeek's optimized vision-language model with fast inference, supporting both text and image inputs. Gaining momentum for its cost-efficiency and strong reasoning capabilities. |
| [FermionResearch/Neutrino-2](https://huggingface.co/FermionResearch/Neutrino-2) | FermionResearch | 632 | 12,050 | A reasoning-focused model featuring looped architecture for extended thought processes. Notable for its specialized design in multi-step logical deduction tasks. |
| [nvidia/Nemotron-Labs-Cascade-3-30B-A3B](https://huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B) | nvidia | 1,232 | 22,136 | NVIDIA's enterprise-grade 30B MoE model optimized for conversational AI with multilingual support. |
| [LoyalAI/loyal-6gb](https://huggingface.co/LoyalAI/loyal-6gb) | LoyalAI | 1,144 | 535,811 | A quantized 6GB model featuring ternary weight representation for extreme efficiency. Popular for local deployment with tool-use capabilities. |

#### 🎨 Multimodal & Generation (image, video, audio, text-to-X)

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5) | Lightricks | 17,618 | 3,776,294 | Single-file diffusion model for image-to-video, text-to-video, and video-to-video generation. The week's top performer with industry-leading production quality. |
| [meta-models/Muse-Glimmer-1.5-30B](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B) | meta-models | 2,194 | 83,905 | Meta's vision-language model designed for creative conversational tasks involving images. Trending for its multimodal reasoning and open accessibility. |
| [black-forest-labs/flux-3-image-klein-comfy](https://huggingface.co/black-forest-labs/flux-3-image-klein-comfy) | black-forest-labs | 6,070 | 1,174,928 | Flux-3 variant optimized for ComfyUI workflows, excelling in image generation and editing. Popular among digital artists for its precision control. |
| [apple/FLiTo](https://huggingface.co/apple/FLiTo) | apple | 1,116 | 102,513 | Apple's image-to-3D model using Gaussian splatting and MLX optimization. Notable for on-device 3D asset generation from single images. |
| [ideogram-ai/Ideogram-4.6-dev-Comfy](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev-Comfy) | ideogram-ai | 1,903 | 613,972 | Ideogram's image-to-image model optimized for ComfyUI integration. Exceptional at text rendering within generated images. |
| [DataifyResearch/Minimax-h3_Singularity_V3](https://huggingface.co/DataifyResearch/Minimax-h3_Singularity_V3) | DataifyResearch | 507 | 739,053 | Minimax's video generation model supporting audio-video synthesis and reference-to-video capabilities. |
| [Zyphra/ZONOS3-Small](https://huggingface.co/Zyphra/ZONOS3-Small) | Zyphra | 277 | 91,850 | Any-to-any multimodal model with text-to-audio capabilities. Compact 3B parameter design for versatile on-device deployment. |
| [facebook/ActionMeshV2](https://huggingface.co/facebook/ActionMeshV2) | facebook | 381 | 2,868 | Meta's video-to-4D conversion model enabling animated 3D mesh generation from video input. |
| [neuphonic/neutts-mini-1](https://huggingface.co/neuphonic/neutts-mini-1) | neuphonic | 455 | 9,539 | Lightweight text-to-speech model with voice cloning and multilingual support, optimized for on-device inference. |

#### 🔧 Specialized Models (code, math, medical, embeddings)

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Sauers/daughter-eim1](https://huggingface.co/Sauers/daughter-eim1) | Sauers | 270 | 2,932 | A character-level poetry model designed for interpretability research. Unique for its granular token-level analysis of language generation. |
| [TelegramMessenger/TinyASR](https://huggingface.co/TelegramMessenger/TinyASR) | TelegramMessenger | 652 | 0 | An ultra-compact automatic speech recognition model targeting embedded applications. |

#### 📦 Fine-tunes & Quantizations (community fine-tunes, GGUF, AWQ)

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) | unsloth | 4,952 | 46,486,217 | Unsloth's highly optimized GGUF quant of Qwen4-35B with 46M+ downloads—the most downloaded model this week. |
| [AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF) | AtomicChat | 5,143 | 19,971,665 | Uncensored GGUF variant of Qwen4 removing content restrictions, popular for creative writing and research applications. |
| [ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF) | ISTA-DASLab | 2,883 | 7,684,527 | Advanced mixed-precision quantization using GSQ and RCO techniques for improved quality at low memory footprints. |
| [unsloth/Muse-Glimmer-1.5-30B-GGUF](https://huggingface.co/unsloth/Muse-Glimmer-1.5-30B-GGUF) | unsloth | 1,087 | 3,765,139 | Unsloth's GGUF conversion of Meta's Muse-Glimmer, making the 30B vision model accessible on consumer hardware. |
| [AtomicChat/Muse-Glimmer-1.5-30B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Muse-Glimmer-1.5-30B-Uncensored-GGUF) | AtomicChat | 1,254 | 4,688,284 | Uncensored vision-language GGUF variant with imatrix calibration for enhanced output quality. |
| [ISTA-DASLab/Muse-Glimmer-1.5-30B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Muse-Glimmer-1.5-30B-GSQ-RCO-GGUF) | ISTA-DASLab | 601 | 1,166,392 | GSQ/RCO quantized version of Muse-Glimmer with mixed-precision optimization for quality-efficiency balance. |
| [ISTA-DASLab/DeepSeek-V4.1-Flash-1214-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/DeepSeek-V4.1-Flash-1214-GSQ-RCO-GGUF) | ISTA-DASLab | 361 | 2,319,254 | Quantized DeepSeek vision-language model using advanced calibration techniques for reduced memory requirements. |
| [ISTA-DASLab/NemoChonk-Nano-95B-A7B-Preview-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/NemoChonk-Nano-95B-A7B-Preview-GSQ-RCO-GGUF) | ISTA-DASLab | 306 | 528,057 | Mistral's NemoChonk quantized for consumer GPU deployment while maintaining strong multilingual capabilities. |
| [nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF](https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF) | nvidia | 468 | 122,439 | NVIDIA's Llama.cpp optimized 4B parameter model for edge deployment and inference efficiency. |

---

### 3. Ecosystem Signal

This week's trending data reveals several decisive shifts in the model ecosystem. **Qwen4** has emerged as the dominant open-weight family, with three variants occupying top positions by downloads and five total entries spanning base, uncensored, and quantization forms. The massive download counts for GGUF variants (46M for unsloth, 19M for uncensored) underscore that quantization is no longer a niche activity—it's the primary consumption pattern for open models.

**Video generation** is experiencing a clear breakout moment. LTX-2.5's 17,618 likes represent the highest engagement of any model, while Minimax's singularity model demonstrates 739K downloads despite lower visibility. The convergence of image-to-video, video-to-video, and audio-video capabilities signals a maturation beyond image generation as the frontier of generative AI.

Community-driven "uncensored" variants are proliferating, particularly from AtomicChat, suggesting robust demand for unfiltered models despite licensing ambiguities. ISTA-DASLab's systematic quantization of top models using GSQ/RCO techniques indicates a growing sophistication in compression methods beyond standard GPTQ/AWQ approaches.

---

### 4. Worth Exploring

1. [**Lightricks/LTX-2.5**](https://huggingface.co/Lightricks/LTX-2.5) — The highest-engagement model this week, representing the current state-of-the-art in single-file diffusion video generation. Its versatility across image-to-video, text-to-video, and video-to-video tasks makes it essential for creative AI practitioners.

2. [**unsloth/Qwen4-35B-A3B-GGUF**](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) — With 46 million downloads, this is the definitive quantized version of one of the strongest open multimodal models. Unsloth's optimizations ensure near-lossless quality at dramatically reduced memory footprints, ideal for local deployment.

3. [**apple/FLiTo**](https://huggingface.co/apple/FLiTo) — Apple's Gaussian splatting approach to image-to-3D conversion represents a fundamentally different paradigm from mesh-based methods. Its MLX optimization makes it particularly valuable for researchers exploring efficient 3D asset generation on Apple Silicon.

---
*This digest is auto-generated by [agents-radar](https://github.com/kouweizhu/agents-radar).*
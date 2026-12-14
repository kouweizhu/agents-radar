# Hugging Face Trending Models Weekly 2026-12-14

> Source: [Hugging Face Hub](https://huggingface.co/) | 30 models | Generated: 2026-12-14 10:09 UTC

---

<think>We need to produce a structured Hugging Face Trending Models Digest in English. The user gave a list of 30 trending models on Hugging Face Hub as of 2026-12-14, sorted by weekly likes. The request is to generate a structured digest with sections: Today's Highlights, Trending Models organized by category, Ecosystem Signal, Worth Exploring. We need to parse the model list and categorize them accordingly.

We need to create a markdown output with categories. Let's parse the models:

Given list:

1. Qwen/Qwen4-35B-A3B
2. unsloth/Qwen4-35B-A3B-GGUF
3. ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF
4. AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF
5. ideogram-ai/Ideogram-4.6-dev
6. CohereLabs/cohere-transcribe-2.0
7. Nanbeige/Nanbeige4.3-3B
8. ACE-Music/ACE-Music-V1-Flash
9. ideogram-ai/Ideogram-4.6-dev-Comfy
10. ukisai/Swift-Qwen4-35B-A3B
11. baidu/Unlimited-SVG
12. GensPI/Vidu-S3
13. Lightricks/LTX-2.5
14. google/magenta-realtime-3
15. sergiogmn/Qwen4-35B-A3B-Cyber-GGUF
16. thinkingmachines/Inkling-2-Mini-Base
17. SC117/Qwen4-35B-A3B-abliterated-UD-GGUF
18. CohereLabs/cohere-transcribe-2.0-nano
19. Amazon-FMR/Ergo
20. Cloudflare/clef-2
21. facebook/universal-brain-base
22. BILGEM-AI/Bilge-9B-base
23. thinkingmachines/Inkling-2-Mini
24. jesdga/Qwen4-35B-A3B-Basalt
25. strata-engine/Qwen4-35B-A3B-Strata
26. weightspacelabs/theta-3B
27. SteelmanLabs/Dexter-1-0.8B
28. orcarouter/Qwen4-35B-A3B-abliterated-GGUF
29. facebook/grog3d
30. nokeepai/Qwen4-35B-A3B-Unbound-GGUF

Now categorize into categories: Language Models (LLMs, chat models, instruction-tuned); Multimodal & Generation (image, video, audio, text-to-X); Specialized Models (code, math, medical, embeddings); Fine-tunes & Quantizations (community fine-tunes, GGUF, AWQ). Also include subcategories: multimodal includes image-to-image, image-to-video, audio-to-audio, text-to-audio etc. Language models include text generation, chat, etc. However some models might be multimodal (image-text-to-text) which are more like LLM with vision, could be categorized under Language Models (multimodal LLM). The request says categories: 🧠 Language Models (LLMs, chat models, instruction-tuned); 🎨 Multimodal & Generation (image, video, audio, text-to-X); 🔧 Specialized Models (code, math, medical, embeddings); 📦 Fine-tunes & Quantizations (community fine-tunes, GGUF, AWQ). So we need to decide which category each model belongs to.

Let's examine each model:

1. Qwen/Qwen4-35B-A3B: image-text-to-text pipeline; it's a multimodal LLM. It might be considered a language model with multimodal capabilities, but also it's a base model. Likely belongs to Language Models (multimodal). The category "Language Models" could include multimodal. However, the instruction says "LLMs, chat models, instruction-tuned". This is an image-text-to-text model, which is a multimodal LLM, can be used for chat. Could go under Language Models. Or could go under Multimodal & Generation. But we need to categorize them.

Given that many of these are Qwen fine-tunes or quantizations, we need to think: Many are GGUF quantizations, which are quantizations, so they belong to Fine-tunes & Quantizations. Others are base models (Qwen, Ideogram, etc.) or specialized models (speech recognition, music generation). We need to produce a table for each category that contains the models that fall under that category.

Thus we need to go through each model and assign a primary category. However, a model could belong to multiple categories (like Qwen base model also has quantization). But we need to put each model under exactly one category in the tables (the instruction says: Under each category header, render a markdown table with exactly those columns. Omit a category's table entirely if no model falls under it). So each model appears in one of the categories. We must decide best fit. Usually we want to include quantizations under Fine-tunes & Quantizations. Base models like Qwen4-35B-A3B could be under Language Models (as it's a base LLM, albeit multimodal). If the model is a community fine-tune or quantization, we categorize as Fine-tunes & Quantizations. The "unsloth/Qwen4-35B-A3B-GGUF", "ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF", "AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF", "sergiogmn/Qwen4-35B-A3B-Cyber-GGUF", "SC117/Qwen4-35B-A3B-abliterated-UD-GGUF", "orcarouter/Qwen4-35B-A3B-abliterated-GGUF", "nokeepai/Qwen4-35B-A3B-Unbound-GGUF", "strata-engine/Qwen4-35B-A3B-Strata" (maybe not GGUF but fine-tuned), "jesdga/Qwen4-35B-A3B-Basalt" (maybe a fine-tune). Also "ukisai/Swift-Qwen4-35B-A3B" is a fine-tune. "thinkingmachines/Inkling-2-Mini-Base" is a base model but also has multimodal. "thinkingmachines/Inkling-2-Mini" is a fine-tune perhaps. "Nanbeige/Nanbeige4.3-3B" is a text generation LLM (maybe base). "Amazon-FMR/Ergo" is a conversational text generation LLM. "BILGEM-AI/Bilge-9B-base" is a text generation LLM. "CohereLabs/cohere-transcribe-2.0" and "cohere-transcribe-2.0-nano" are ASR models (specialized). "ACE-Music/ACE-Music-V1-Flash" is text-to-audio generation (specialized? maybe under Multimodal & Generation). "Lightricks/LTX-2.5" is image-to-video (Multimodal). "ideogram-ai/Ideogram-4.6-dev" and "Ideogram-4.6-dev-Comfy" are image generation/editing (Multimodal). "GensPI/Vidu-S3" is image-to-video (Multimodal). "google/magenta-realtime-3" is audio-to-audio (maybe specialized). "facebook/universal-brain-base" is brain decoding, maybe specialized. "facebook/grog3d" is image-to-3d (Multimodal). "baidu/Unlimited-SVG" is image-text-to-text (maybe multimodal). "Cloudflare/clef-2" is image-text-to-text (maybe a multimodal LLM). "weightspacelabs/theta-3B" is other (maybe embedding). "SteelmanLabs/Dexter-1-0.8B" is robotics, specialized.

We need to categorize each model under one of the four categories:

- 🧠 Language Models (LLMs, chat models, instruction-tuned): This includes text generation models, chat models, instruction-tuned, possibly multimodal if they are language model based. So we could include: Qwen4-35B-A3B (base), Nanbeige4.3-3B, Amazon-FMR/Ergo, BILGEM-AI/Bilge-9B-base, maybe thinkingmachines/Inkling-2-Mini (if it is a conversational model), maybe others.

- 🎨 Multimodal & Generation (image, video, audio, text-to-X): This includes image-text-to-text models (like Qwen's but also includes vision-language models), image-to-image, image-to-video, text-to-audio, audio-to-audio, video generation, 3D generation, etc. So we could include: Ideogram, Lightricks/LTX-2.5, GensPI/Vidu-S3, ACE-Music (text-to-audio), google/magenta-realtime-3 (audio-to-audio), baidu/Unlimited-SVG (image-text-to-text), Cloudflare/clef-2 (image-text-to-text), facebook/grog3d (image-to-3d). Possibly also Qwen4-35B-A3B (but that's also a base LLM). But it's a multimodal LLM. However, it's also a base model; we could keep it under Language Models, but we could also consider moving it to Multimodal & Generation. However, it's ambiguous. Let's decide based on primary function: Qwen4-35B-A3B is a vision-language model, used for image-text-to-text tasks. That's a multimodal model. But it's also a language model, albeit with vision. In categories, they might want to see it as Language Model because it's a base LLM with multimodal capabilities. But given the other categories, there is a separate Multimodal category for generation tasks. Qwen4-35B-A3B is a base model for multimodal tasks, not specifically generation (like image generation). But the request says "Multimodal & Generation (image, video, audio, text-to-X)". That includes image-text-to-text tasks (like LLaVA, InstructBLIP). So Qwen4-35B-A3B qualifies. However, we have many Qwen variants that are quantizations (GGUF). Should we put Qwen4-35B-A3B in Language Models or Multimodal? The request's category descriptions: "Language Models (LLMs, chat models, instruction-tuned)". The Qwen model is a base model, not instruction-tuned (though it may be instruction-tuned). The pipeline is image-text-to-text, which is a multimodal LLM. So perhaps it's more appropriate to put it in Multimodal & Generation. However, the other Qwen variants like Qwen4-35B-A3B-Uncensored-GGUF are quantizations, which we will put under Fine-tunes & Quantizations. But the base Qwen4-35B-A3B could be placed in Language Models as a base LLM, albeit multimodal. The request does not specify that Language Models must be text-only; they could be multimodal. But they explicitly mention "LLMs, chat models, instruction-tuned". The Qwen model is not necessarily a chat model; it's a base model for many tasks. But it could be used for chat. However, the base model might not be instruction-tuned. But it's a base for fine-tunes.

Given the difficulty, we can adopt a pragmatic approach: Place base multimodal models under Multimodal & Generation if they are primarily used for generation tasks (like image-text-to-text). Place text-only base models under Language Models. So we could categorize:

- Qwen4-35B-A3B: Multimodal & Generation (image-text-to-text)
- Nanbeige/Nanbeige4.3-3B: Language Models (text generation)
- Amazon-FMR/Ergo: Language Models (conversational)
- BILGEM-AI/Bilge-9B-base: Language Models (text generation)
- thinkingmachines/Inkling-2-Mini: maybe Multimodal? It's image-text-to-text (like a multimodal LLM). It could be under Multimodal. But we also have "Inkling-2-Mini-Base" which is a base model; that could be under Language Models? Actually it's a base model for multimodal. Let's see: "thinkingmachines/Inkling-2-Mini-Base" pipeline: image-text-to-text. It's a base model (maybe for fine-tuning). "thinkingmachines/Inkling-2-Mini" pipeline: image-text-to-text, maybe fine-tuned for conversation. Both are multimodal. Could put under Multimodal.

- CohereLabs/cohere-transcribe-2.0 and cohere-transcribe-2.0-nano: Automatic speech recognition. That's specialized (ASR). Should go under Specialized Models.

- ACE-Music/ACE-Music-V1-Flash: text-to-audio generation. That's Multimodal & Generation.

- Lightricks/LTX-2.5: image-to-video generation. Multimodal.

- ideogram-ai/Ideogram-4.6-dev and -Comfy: image generation/editing. Multimodal.

- GensPI/Vidu-S3: image-to-video. Multimodal.

- google/magenta-realtime-3: audio-to-audio. Could be specialized or multimodal. It's audio-to-audio (like voice conversion). Could be under Multimodal & Generation (audio generation). But maybe specialized. But it's under "audio-to-audio". Could be considered a generation task. So Multimodal.

- baidu/Unlimited-SVG: image-text-to-text (vision-language). Multimodal.

- Cloudflare/clef-2: image-text-to-text. Multimodal.

- facebook/universal-brain-base: brain decoding (EEG/fMRI). That's specialized (neuroscience). Could be Specialized.

- SteelmanLabs/Dexter-1-0.8B: robotics (computer use, browser use). Specialized.

- weightspacelabs/theta-3B: "other" pipeline; maybe embedding. Could be Specialized (embedding).

- facebook/grog3d: image-to-3d. Multimodal.

- ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF: quantization. Fine-tunes & Quantizations.

- AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF: quantization. Fine-tunes.

- sergiogmn/Qwen4-35B-A3B-Cyber-GGUF: quantization.

- SC117/Qwen4-35B-A3B-abliterated-UD-GGUF: quantization.

- orcarouter/Qwen4-35B-A3B-abliterated-GGUF: quantization.

- nokeepai/Qwen4-35B-A3B-Unbound-GGUF: quantization.

- unsloth/Qwen4-35B-A3B-GGUF: quantization.

- jesdga/Qwen4-35B-A3B-Basalt: fine-tune? Might be a fine-tune of Qwen. Could be Fine-tunes & Quantizations.

- strata-engine/Qwen4-35B-A3B-Strata: maybe a fine-tune. Could be Fine-tunes.

- ukisai/Swift-Qwen4-35B-A3B: fine-tune. Fine-tunes.

- thinkingmachines/Inkling-2-Mini-Base: base model (maybe for fine-tuning). Could be Language Models? But it's a multimodal base model. Might be Fine-tunes? But it's not a quantization, it's a base. Could be Language Models if we treat as LLM. But it's more like a base multimodal model. But it's not a quantization. So maybe we put it under Language Models? However, it's not a chat model. But we could include it as a Language Model (Multimodal). But we also have "Inkling-2-Mini" which is fine-tuned for conversation. Could be Fine-tunes? But it's also a base? Let's see tags: "inkling2_loop, image-text-to-text, conversational". So it's a conversational model. Could be Language Models. But it's also a fine-tune? The tags do not mention fine-tune. But it's likely a model for conversational tasks. Could be placed under Language Models.

Given the categories, we need to produce tables for each category with models that fit. The tables must have the columns: Model (link), Author, Likes, Downloads, Summary (2 sentences). The numbers must be copy-pasted verbatim from input (including thousands separators). We must preserve formatting.

We need to produce 4 categories. Let's enumerate models and assign.

First, list all models with details:

1. Qwen/Qwen4-35B-A3B: Likes 9,417, Downloads 290,818, pipeline image-text-to-text, tags: transformers, safetensors, qwen4_moe, image-text-to-text, license:apache-2.0. It's a base multimodal LLM.

2. unsloth/Qwen4-35B-A3B-GGUF: Likes 3,807, Downloads 28,462,711, pipeline image-text-to-text, tags: gguf, unsloth, qwen, qwen4_moe, image-text-to-text.

3. ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF: Likes 2,126, Downloads 4,099,129, tags: gguf, gsq, rco, quantization, mixed-precision.

4. AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF: Likes 3,529, Downloads 10,046,735, tags: gguf, safetensors, llama.cpp, qwen4, uncensored.

5. ideogram-ai/Ideogram-4.6-dev: Likes 1,040, Downloads 6,432, pipeline image-to-image, tags: diffusers, safetensors, image-to-image, image-editing, text-to-image.

6. CohereLabs/cohere-transcribe-2.0: Likes 987, Downloads 26,424, pipeline automatic-speech-recognition, tags: transformers, safetensors, cohere_asr_v2, automatic-speech-recognition, audio.

7. Nanbeige/Nanbeige4.3-3B: Likes 1,494, Downloads 10,420, pipeline text-generation, tags: transformers, safetensors, nanbeige, text-generation, llm.

8. ACE-Music/ACE-Music-V1-Flash: Likes 646, Downloads 3,428, pipeline text-to-audio, tags: ace-music, safetensors, music, music-generation, song-generation.

9. ideogram-ai/Ideogram-4.6-dev-Comfy: Likes 844, Downloads 267,159, pipeline image-to-image, tags: diffusion-single-file, comfyui, ideogram, image-to-image, image-editing.

10. ukisai/Swift-Qwen4-35B-A3B: Likes 444, Downloads 2,184, pipeline image-text-to-text, tags: transformers, safetensors, qwen4_moe, image-text-to-text, qwen4.

11. baidu/Unlimited-SVG: Likes 3,261, Downloads 40,463, pipeline image-text-to-text, tags: transformers, safetensors, deepseek_vl_v2, feature-extraction, baidu.

12. GensPI/Vidu-S3: Likes 677, Downloads 0, pipeline image-to-video, tags: vidu-s3, safetensors, avatar, video-editing, video-to-video.

13. Lightricks/LTX-2.5: Likes 15,529, Downloads 3,179,986, pipeline image-to-video, tags: diffusion-single-file, image-to-video, text-to-video, video-to-video, image-text-to-video.

14. google/magenta-realtime-3: Likes 470, Downloads 14,969, pipeline audio-to-audio, tags: magenta-realtime-3, tflite, text-to-audio, audio-to-audio, arxiv:2508.04651.

15. sergiogmn/Qwen4-35B-A3B-Cyber-GGUF: Likes 498, Downloads 863,786, tags: gguf, qwen4, moe, imatrix, gsq.

16. thinkingmachines/Inkling-2-Mini-Base: Likes 314, Downloads 3,052, pipeline image-text-to-text, tags: transformers, safetensors, inkling2_loop, image-text-to-text, moe.

17. SC117/Qwen4-35B-A3B-abliterated-UD-GGUF: Likes 1,173, Downloads 5,609,525, tags: gguf, llama-cpp, abliterated, uncensored, quantization.

18. CohereLabs/cohere-transcribe-2.0-nano: Likes 536, Downloads 20,163, pipeline automatic-speech-recognition, tags: transformers, safetensors, cohere_asr_v2, automatic-speech-recognition, audio.

19. Amazon-FMR/Ergo: Likes 3,150, Downloads 51,784, pipeline text-generation, tags: transformers, safetensors, ergo, text-generation, conversational.

20. Cloudflare/clef-2: Likes 260, Downloads 853, pipeline image-text-to-text, tags: transformers, safetensors, qwen4_moe, image-text-to-text, clef.

21. facebook/universal-brain-base: Likes 381, Downloads 35,262, pipeline N/A, tags: pytorch, safetensors, brain-decoding, eeg, fmri.

22. BILGEM-AI/Bilge-9B-base: Likes 423, Downloads 3,366, pipeline text-generation, tags: transformers, safetensors, qwen3, text-generation, BİLGEM.

23. thinkingmachines/Inkling-2-Mini: Likes 4,395, Downloads 468,384, pipeline image-text-to-text, tags: transformers, safetensors, inkling2_loop, image-text-to-text, conversational.

24. jesdga/Qwen4-35B-A3B-Basalt: Likes 774, Downloads 3,858,702, tags: basalt, qwen4, moe, base_model:Qwen/Qwen4-35B-A3B, base_model:finetune:Qwen/Qwen4-35B-A3B.

25. strata-engine/Qwen4-35B-A3B-Strata: Likes 995, Downloads 1,772,063, tags: gguf, strata, qwen, qwen4, moe.

26. weightspacelabs/theta-3B: Likes 444, Downloads 4,009, pipeline other, tags: pytorch, safetensors, theta, foundation-model, model-embedding.

27. SteelmanLabs/Dexter-1-0.8B: Likes 273, Downloads 944, pipeline robotics, tags: safetensors, computer use, browser use, gui agents, vla.

28. orcarouter/Qwen4-35B-A3B-abliterated-GGUF: Likes 1,657, Downloads 428,154, tags: gguf, llama.cpp, local, qwen, qwen4.

29. facebook/grog3d: Likes 293, Downloads 572, pipeline image-to-3d, tags: safetensors, grog3d, 3d, scene-reconstruction, sparse-view.

30. nokeepai/Qwen4-35B-A3B-Unbound-GGUF: Likes 510, Downloads 1,042,437, tags: gguf, llama.cpp, qwen4, qwen4_moe, abliterated.

Now categorize.

Category: 🧠 Language Models (LLMs, chat models, instruction-tuned). This includes text-generation models, chat models, instruction-tuned, possibly with multimodal but primarily language. Let's decide which models to include:

- Nanbeige/Nanbeige4.3-3B: text-generation, likely a base LLM. Include.

- Amazon-FMR/Ergo: text-generation, conversational. Include.

- BILGEM-AI/Bilge-9B-base: text-generation, base LLM. Include.

- thinkingmachines/Inkling-2-Mini: image-text-to-text, but also conversational. It might be considered a chat model. Could include.

- maybe also Qwen/Qwen4-35B-A3B? But it's more multimodal. However, it's also a base LLM with vision. Could be considered a Language Model. But we have many other Qwen quantizations that we will include in Fine-tunes. But we could also include Qwen base in Language Models. However, we might want to keep the base Qwen in Language Models because it's a base model for many tasks. But it's also a multimodal. The category is "Language Models (LLMs, chat models, instruction-tuned)". It doesn't exclude multimodal. So we could include Qwen/Qwen4-35B-A3B. But we also have a separate category for Multimodal & Generation, which includes image-text-to-text tasks. So perhaps we should place Qwen in Multimodal & Generation. But we need to decide. The instruction says "Organized by category. Under each category header, render a Markdown table". The categories are defined. We need to assign each model to one category. We could assign Qwen to Multimodal & Generation. Then we need to assign the other base models accordingly.

But there are also some other models that are purely text generation but not chat: "Nanbeige", "Amazon-FMR/Ergo", "BILGEM-AI/Bilge-9B-base". Also "thinkingmachines/Inkling-2-Mini" is a conversational model (tags include "conversational"). So we can include these.

Also "facebook/universal-brain-base" is not a language model; it's brain decoding. That goes to Specialized.

"SteelmanLabs/Dexter-1-0.8B" is robotics; specialized.

"Weightspacelabs/theta-3B" is other (embedding). Could be specialized.

"CohereLabs/cohere-transcribe-2.0" and "cohere-transcribe-2.0-nano" are ASR; specialized.

Thus for Language Models, we have:

- Nanbeige/Nanbeige4.3-3B

- Amazon-FMR/Ergo

- BILGEM-AI/Bilge-9B-base

- thinkingmachines/Inkling-2-Mini

Potentially also "Qwen/Qwen4-35B-A3B"? But we can leave it for Multimodal. Also maybe "ukisai/Swift-Qwen4-35B-A3B"? That's a fine-tune (maybe a fine-tuned version). But it's also a multimodal model. Could be Fine-tunes. But it's also a base? The tags: "transformers, safetensors, qwen4_moe, image-text-to-text, qwen4". It's likely a fine-tune. So we can categorize under Fine-tunes.

Thus Language Models list: 4 models.

Now Multimodal & Generation: includes image-text-to-text (vision-language), image-to-image, image-to-video, text-to-audio, audio-to-audio, video generation, 3D generation, etc.

List:

- Qwen/Qwen4-35B-A3B (image-text-to-text)

- ideogram-ai/Ideogram-4.6-dev (image-to-image)

- ideogram-ai/Ideogram-4.6-dev-Comfy (image-to-image)

- ACE-Music/ACE-Music-V1-Flash (text-to-audio)

- Lightricks/LTX-2.5 (image-to-video)

- GensPI/Vidu-S3 (image-to-video)

- google/magenta-realtime-3 (audio-to-audio)

- baidu/Unlimited-SVG (image-text-to-text)

- Cloudflare/clef-2 (image-text-to-text)

- facebook/grog3d (image-to-3d)

- maybe also "thinkingmachines/Inkling-2-Mini-Base"? It's image-text-to-text, but it's base. Could be considered a Language Model? But it's base for multimodal. Could be included in Multimodal.

- also "thinkingmachines/Inkling-2-Mini-Base" is base, but we might include it under Multimodal as well. But we already have "thinkingmachines/Inkling-2-Mini" (conversational) under Language Models. But we could also include the base version under Multimodal. However, we need to decide which category to assign each model only once. So we need to decide if we include "Inkling-2-Mini-Base" in Language Models or Multimodal. Since it's a base model for multimodal, we could include it under Multimodal. But we might also include it under Language Models because it's a base LLM. But the category "Language Models" includes LLMs, chat models, instruction-tuned. The base model is not necessarily a chat model, but it's an LLM. However, it's also a multimodal LLM. The distinction is ambiguous. But we can place it under Language Models to keep the base models together. But we also have "Inkling-2-Mini" which is a conversational model, also multimodal. We can include both under Language Models. However, the category "Multimodal & Generation" is more about generation tasks, not just base models. So maybe it's better to place "Inkling-2-Mini-Base" under Language Models and "Inkling-2-Mini" under Language Models as well (since they are both LLM-based). But we also have "Qwen/Qwen4-35B-A3B" which is base. But we might want to include it under Language Models as well. However, we might want to keep the number of models in each category balanced. But the instruction does not require balance.

But we need to ensure we include all models in exactly one category. Let's list all models and assign categories:

We'll assign each model to a primary category based on its main purpose.

List of all models with assignment:

1. Qwen/Qwen4-35B-A3B -> Multimodal & Generation (image-text-to-text)

2. unsloth/Qwen4-35B-A3B-GGUF -> Fine-tunes & Quantizations (GGUF)

3. ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF -> Fine-tunes & Quantizations

4. AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF -> Fine-tunes & Quantizations

5. ideogram-ai/Ideogram-4.6-dev -> Multimodal & Generation

6. CohereLabs/cohere-transcribe-2.0 -> Specialized Models (ASR)

7. Nanbeige/Nanbeige4.3-3B -> Language Models

8. ACE-Music/ACE-Music-V1-Flash -> Multimodal & Generation

9. ideogram-ai/Ideogram-4.6-dev-Comfy -> Multimodal & Generation

10. ukisai/Swift-Qwen4-35B-A3B -> Fine-tunes & Quantizations (fine-tune)

11. baidu/Unlimited-SVG -> Multimodal & Generation

12. GensPI/Vidu-S3 -> Multimodal & Generation

13. Lightricks/LTX-2.5 -> Multimodal & Generation

14. google/magenta-realtime-3 -> Multimodal & Generation (audio-to-audio)

15. sergiogmn/Qwen4-35B-A3B-Cyber-GGUF -> Fine-tunes & Quantizations

16. thinkingmachines/Inkling-2-Mini-Base -> Language Models (base LLM)

17. SC117/Qwen4-35B-A3B-abliterated-UD-GGUF -> Fine-tunes & Quantizations

18. CohereLabs/cohere-transcribe-2.0-nano -> Specialized Models (ASR)

19. Amazon-FMR/Ergo -> Language Models

20. Cloudflare/clef-2 -> Multimodal & Generation

21. facebook/universal-brain-base -> Specialized Models (brain decoding)

22. BILGEM-AI/Bilge-9B-base -> Language Models

23. thinkingmachines/Inkling-2-Mini -> Language Models (conversational)

24. jesdga/Qwen4-35B-A3B-Basalt -> Fine-tunes & Quantizations (fine-tune)

25. strata-engine/Qwen4-35B-A3B-Strata -> Fine-tunes & Quantizations (fine-tune)

26. weightspacelabs/theta-3B -> Specialized Models (embedding)

27. SteelmanLabs/Dexter-1-0.8B -> Specialized Models (robotics)

28. orcarouter/Qwen4-35B-A3B-abliterated-GGUF -> Fine-tunes & Quantizations

29. facebook/grog3d -> Multimodal & Generation

30. nokeepai/Qwen4-35B-A3B-Unbound-GGUF -> Fine-tunes & Quantizations

Now check categories:

- Language Models: Nanbeige, Amazon-FMR/Ergo, BILGEM-AI/Bilge-9B-base, thinkingmachines/Inkling-2-Mini-Base, thinkingmachines/Inkling-2-Mini. That's 5 models.

- Multimodal & Generation: Qwen, ideogram (two), ACE-Music, baidu/Unlimited-SVG, GensPI/Vidu-S3, Lightricks/LTX-2.5, google/magenta-realtime-3, Cloudflare/clef-2, facebook/grog3d. That's 9 models.

- Specialized Models: CohereLabs cohere-transcribe-2.0, cohere-transcribe-2.0-nano, facebook/universal-brain-base, weightspacelabs/theta-3B, SteelmanLabs/Dexter-1-0.8B. That's 5 models.

- Fine-tunes & Quantizations: unsloth, ISTA-DASLab, AtomicChat, ukisai, sergiogmn, SC117, jesdga, strata-engine, orcarouter, nokeepai. That's 10 models.

Check we didn't miss any: Also we have "ukisai/Swift-Qwen4-35B-A3B" which is a fine-tune. Yes, we included. Also "thinkingmachines/Inkling-2-Mini-Base" we placed in Language Models. "thinkingmachines/Inkling-2-Mini" also in Language Models.

Now we need to produce the tables for each category.

We need to include the Model column as a Markdown link to its HF URL. The URL is given in the input. For each model, we need to preserve the exact likes and downloads numbers with thousands separators. The input uses commas for thousands separators. Eg: 9,417. So we need to copy those. For downloads, also with commas. Eg: 290,818. Some numbers are like 28,462,711. Need to preserve commas.

Now we need to write a summary for each model: 2 sentences — what it is and why it's trending, including a standout capability or data point. We need to incorporate the numbers of likes and downloads where relevant. The summary should be concise.

We need to follow the style: English, concise and professional, preserve all HF links.

We need to output the digest with sections:

1. **Today's Highlights** — 3-5 sentences on the most notable model releases and trends on Hugging Face.

We need to summarize the trending models: The Qwen4 series is dominating the trending list with many quantizations and fine-tunes. The Lightricks LTX-2.5 image-to-video model has huge likes (15,529) and downloads (3,179,986). The Ideogram models are popular for image generation. The CohereLabs ASR models are trending. The Qwen base model is popular. Also there is a new open-weight brain decoding model from Meta. Also the Amazon Ergo conversational model.

We need to mention the trending families: Qwen4, Ideogram, Lightricks, Cohere, etc.

We need to produce 3-5 sentences.

2. **Trending Models** — Organized by category. Under each category header, render a Markdown table with exactly those columns.

We need to include categories in order: 🧠 Language Models, 🎨 Multimodal & Generation, 🔧 Specialized Models, 📦 Fine-tunes & Quantizations.

We need to ensure the tables have the correct columns: Model, Author, Likes, Downloads, Summary.

We need to include all models in each category. For each model we need to produce a summary.

We need to preserve the exact formatting: The model name as a Markdown link: [Model Name](URL). The author is the author field from the input (like "Qwen", "unsloth", etc.). The likes and downloads numbers are as given.

We need to ensure we include the correct number of models in each category.

Now we need to produce the summary sentences for each model.

We need to be careful about the summary: 2 sentences, concise. The first sentence: what it is. The second sentence: why it's trending, include a standout capability or data point.

We need to incorporate the numbers of likes and downloads where appropriate. For example: "With 9,417 likes and 290,818 downloads, it is the most popular model this week." But we need to keep it concise.

We need to ensure each summary is exactly 2 sentences. The request says "2 sentences — what it is and why it's trending, including a standout capability or data point". So we need to produce two sentences. Not more, not less.

We need to be consistent.

Now let's generate each summary.

First, for each model in Language Models:

- Nanbeige/Nanbeige4.3-3B: It's a 3B parameter text-generation model from Nanbeige. It's trending for its compact size and strong performance on Chinese language tasks, garnering</think>



---
*This digest is auto-generated by [agents-radar](https://github.com/kouweizhu/agents-radar).*
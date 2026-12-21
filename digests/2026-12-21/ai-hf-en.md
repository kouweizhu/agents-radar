# Hugging Face Trending Models Weekly 2026-12-21

> Source: [Hugging Face Hub](https://huggingface.co/) | 30 models | Generated: 2026-12-21 01:31 UTC

---

<think>We need to generate a structured HF Trending Models Digest in English. The user gave a list of 30 trending models sorted by weekly likes. We need to produce the digest with sections: Today's Highlights, Trending Models organized by categories (with Markdown tables), Ecosystem Signal, Worth Exploring.

We must preserve numbers exactly as given (including thousands separators). The input numbers have no thousands separators (e.g., 121,760). They are already formatted with commas. Good.

We need to copy numbers as is. For likes and downloads, they include commas where appropriate: "4,322" etc.

We need to categorize each model. Let's parse the list and assign categories.

List:

1. deepseek-ai/DeepSeek-V4.1-Flash-1214 - pipeline: image-text-to-text, tags: transformers, safetensors, deepseek_v41, text-generation, image-text-to-text. So it's a multimodal (image-text-to-text) model. Also text-generation. So category: Multimodal & Generation.

2. mistralai/NemoChonk-Nano-95B-A7B-Preview - pipeline: image-text-to-text, tags: vLLM, conversational, image-text-to-text, en, fr. Multimodal & Generation.

3. Qwen/Qwen4-35B-A3B - pipeline: image-text-to-text, tags: transformers, safetensors, qwen4_moe, image-text-to-text, license:apache-2.0. Multimodal & Generation.

4. meta-models/Muse-Glimmer-1.5-30B - pipeline: image-text-to-text, tags: transformers, safetensors, muse_glimmer, image-text-to-text, conversational. Multimodal & Generation.

5. mistralai/NemoChonk-Flash-422B-A24B-Preview - pipeline: image-text-to-text, tags: vLLM, conversational, image-text-to-text, en, fr. Multimodal & Generation.

6. apple/FLiTo - pipeline: image-to-3d, tags: ml-flito, 3d, gaussian-splatting, image-to-3d, mlx. This is a specialized generation: image-to-3d. Could go under Multimodal & Generation as well (image-to-3d). We'll put under Multimodal & Generation.

7. AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF - pipeline: image-text-to-text, tags: gguf, safetensors, llama.cpp, qwen4, uncensored. This is a quantization (GGUF) of Qwen4-35B-A3B. So category: Fine-tunes & Quantizations.

8. LoyalAI/loyal-6gb - pipeline: text-generation, tags: gguf, loyal, ternary, conversational, tool-use. This is a quantized model (GGUF) with 6gb, specialized. Could be Fine-tunes & Quantizations. However it's a base model with quantization. It might be considered a specialized model? It's text-generation, not multimodal. So category: Language Models (LLMs). But it's also a quantized version. The tags include gguf, but it's a model that appears as a separate model entry, not a fine-tune of an existing base. It's LoyalAI's own model. Might be fine-tune or specialized model. It might be considered a specialized model for tool use. Let's see categories: "Fine-tunes & Quantizations (community fine-tunes, GGUF, AWQ)". So LoyalAI/loyal-6gb is a GGUF quantized model (so qualifies). It's a text-generation model, likely a base model (LLaMA-like) but quantized for low memory. We'll categorize under Fine-tunes & Quantizations.

9. unsloth/Qwen4-35B-A3B-GGUF - pipeline: image-text-to-text, tags: gguf, unsloth, qwen, qwen4_moe, image-text-to-text. This is a quantization of Qwen4. So Fine-tunes & Quantizations.

10. ACE-Music/ACE-Music-V1-Flash - pipeline: text-to-audio, tags: ace-music, safetensors, music, music-generation, song-generation. Multimodal & Generation.

11. unsloth/Muse-Glimmer-1.5-30B-GGUF - pipeline: image-text-to-text, tags: transformers, gguf, unsloth, meta, muse_glimmer. Fine-tunes & Quantizations.

12. nvidia/Nemotron-Labs-Cascade-3-30B-A3B - pipeline: text-generation, tags: transformers, safetensors, nemotron_h, text-generation, nvidia. This is an LLM from Nvidia. It could be Language Models. However it's a text-generation model, maybe specialized for some domain? It's a base model. We'll categorize under Language Models.

13. Lightricks/LTX-2.5 - pipeline: image-to-video, tags: diffusion-single-file, image-to-video, text-to-video, video-to-video, image-text-to-video. Multimodal & Generation.

14. unsloth/DeepSeek-V4.1-Flash-1214-GGUF - pipeline: image-text-to-text, tags: gguf, unsloth, deepseek, image-text-to-text, base_model:deepseek-ai/DeepSeek-V4.1-Flash-1214. Fine-tunes & Quantizations.

15. ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF - pipeline: image-text-to-text, tags: gguf, gsq, rco, quantization, mixed-precision. Fine-tunes & Quantizations.

16. OpenUncensored/DeepSeek-V4.1-Flash-1214-Uncensored - pipeline: image-text-to-text, tags: transformers, safetensors, deepseek_v41, text-generation, uncensored. This is a base model but uncensored variant. It's still a model. Could be Language Models (LLMs). However it's also multimodal (image-text-to-text). But it's not quantized. We'll categorize under Language Models.

17. fishaudio/realtime1-mini-thinker - pipeline: audio-text-to-text, tags: safetensors, fish_omni, fish-audio, realtime, voice-agent. This is a speech-to-text model. It's a multimodal model (audio-text-to-text). Could be Multimodal & Generation. But it's also specialized for voice agent. We'll categorize under Multimodal & Generation.

18. AtomicChat/DeepSeek-V4.1-Flash-1214-Uncensored-GSQ-RCO-GGUF - pipeline: text-generation, tags: gguf, atomic-chat, deepseek, deepseek41, gsq. Fine-tunes & Quantizations.

19. AtomicChat/Muse-Glimmer-1.5-30B-Uncensored-GGUF - pipeline: image-text-to-text, tags: gguf, llama.cpp, muse, muse-glimmer, meta-models. Fine-tunes & Quantizations.

20. Sandflow/dust-research-v1-9b - pipeline: image-text-to-text, tags: transformers, safetensors, qwen3_5, image-text-to-text, image-to-3d. Multimodal & Generation.

21. ideogram-ai/Ideogram-4.6-dev-Comfy - pipeline: image-to-image, tags: diffusion-single-file, comfyui, ideogram, image-to-image, image-editing. Multimodal & Generation.

22. unsloth/NemoChonk-Nano-95B-A7B-Preview-GGUF - pipeline: N/A, tags: gguf, unsloth, mistral, en, fr. Fine-tunes & Quantizations.

23. nvidia/NVIDIA-Nemotron-3.5-Decision-8B-NVFP4 - pipeline: N/A, tags: vllm, safetensors, ministral3, nvidia, nemotron-3.5. This is a quantized (NVFP4) model, possibly for decision making. Could be Fine-tunes & Quantizations. However it's also a specialized model (decision). But it's a quantization. We'll categorize under Fine-tunes & Quantizations.

24. SteelmanLabs/Dexter-1-0.8B - pipeline: robotics, tags: safetensors, computer use, browser use, gui agents, vla. This is a robotics model (VLA). Could be Specialized Models. We'll categorize under Specialized Models.

25. banyohavlusu23/Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF - pipeline: text-generation, tags: gguf, qwen4, qwen4-35b-a3b, fable-5, coding. Fine-tunes & Quantizations (coding distilled). Specialized? It's a coding distilled version. But it's a quantization. We'll categorize under Fine-tunes & Quantizations.

26. GeneralReasoning/Relic-Y2K-20B-Chat - pipeline: text-generation, tags: transformers, safetensors, qwen3, text-generation, relic. This is a language model (chat). We'll categorize under Language Models.

27. meta-models/Muse-Glimmer-1.5-30B-GGUF - pipeline: image-text-to-text, tags: gguf, image-text-to-text, arxiv:2504.13181, arxiv:2609.19969, base_model:meta-models/Muse-Glimmer-1.5-30B. Fine-tunes & Quantizations.

28. naklecha/caramel-2 - pipeline: text-to-speech, tags: mlx, safetensors, text-to-speech, tts, speech. Multimodal & Generation.

29. jesdga/Mistral-5-Nano-Basalt - pipeline: N/A, tags: basalt, mistral5, moe, base_model:mistralai/NemoChonk-Nano-95B-A7B-Preview, base_model:quantized:mistralai/NemoChonk-Nano-95B-A7B-Preview. This is a fine-tune or quantization of Mistral NemoChonk. We'll categorize under Fine-tunes & Quantizations.

30. ideogram-ai/Ideogram-4.6-dev - pipeline: image-to-image, tags: diffusers, safetensors, image-to-image, image-editing, text-to-image. Multimodal & Generation.

Now we need to produce categories: Language Models (LLMs), Multimodal & Generation, Specialized Models, Fine-tunes & Quantizations.

We need to list models under each category with a Markdown table.

We must ensure each model appears only once. Let's assign each model to a category.

List each model with category:

1. deepseek-ai/DeepSeek-V4.1-Flash-1214 → Multimodal & Generation.

2. mistralai/NemoChonk-Nano-95B-A7B-Preview → Multimodal & Generation.

3. Qwen/Qwen4-35B-A3B → Multimodal & Generation.

4. meta-models/Muse-Glimmer-1.5-30B → Multimodal & Generation.

5. mistralai/NemoChonk-Flash-422B-A24B-Preview → Multimodal & Generation.

6. apple/FLiTo → Multimodal & Generation.

7. AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF → Fine-tunes & Quantizations.

8. LoyalAI/loyal-6gb → Fine-tunes & Quantizations (GGUF). Possibly also Language Models, but let's put under Fine-tunes & Quantizations.

9. unsloth/Qwen4-35B-A3B-GGUF → Fine-tunes & Quantizations.

10. ACE-Music/ACE-Music-V1-Flash → Multimodal & Generation.

11. unsloth/Muse-Glimmer-1.5-30B-GGUF → Fine-tunes & Quantizations.

12. nvidia/Nemotron-Labs-Cascade-3-30B-A3B → Language Models (LLMs).

13. Lightricks/LTX-2.5 → Multimodal & Generation.

14. unsloth/DeepSeek-V4.1-Flash-1214-GGUF → Fine-tunes & Quantizations.

15. ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF → Fine-tunes & Quantizations.

16. OpenUncensored/DeepSeek-V4.1-Flash-1214-Uncensored → Language Models (LLMs). (Because it's a base model with uncensored, but also multimodal? It is image-text-to-text, but maybe it's a language model. The tags show text-generation and image-text-to-text. Could be both. But it's not a quantization; it's a base model. Let's put under Language Models.

17. fishaudio/realtime1-mini-thinker → Multimodal & Generation.

18. AtomicChat/DeepSeek-V4.1-Flash-1214-Uncensored-GSQ-RCO-GGUF → Fine-tunes & Quantizations.

19. AtomicChat/Muse-Glimmer-1.5-30B-Uncensored-GGUF → Fine-tunes & Quantizations.

20. Sandflow/dust-research-v1-9b → Multimodal & Generation.

21. ideogram-ai/Ideogram-4.6-dev-Comfy → Multimodal & Generation.

22. unsloth/NemoChonk-Nano-95B-A7B-Preview-GGUF → Fine-tunes & Quantizations.

23. nvidia/NVIDIA-Nemotron-3.5-Decision-8B-NVFP4 → Fine-tunes & Quantizations (quantized).

24. SteelmanLabs/Dexter-1-0.8B → Specialized Models.

25. banyohavlusu23/Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF → Fine-tunes & Quantizations.

26. GeneralReasoning/Relic-Y2K-20B-Chat → Language Models.

27. meta-models/Muse-Glimmer-1.5-30B-GGUF → Fine-tunes & Quantizations.

28. naklecha/caramel-2 → Multimodal & Generation.

29. jesdga/Mistral-5-Nano-Basalt → Fine-tunes & Quantizations.

30. ideogram-ai/Ideogram-4.6-dev → Multimodal & Generation.

Now we need to produce the tables with columns: Model, Author, Likes, Downloads, Summary. We need to preserve numbers exactly as given, with commas. The "Likes" and "Downloads" numbers are given. The "Author" is the organization or user name before slash. The "Model" column is the model name as a Markdown link to its HF URL. So we need to generate links like [deepseek-ai/DeepSeek-V4.1-Flash-1214](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214). Use the exact URL.

We need to ensure each model's link is correct.

Now we need to write the "Today's Highlights" section: 3-5 sentences summarizing notable model releases and trends.

We need to note that the trending list includes many GGUF quantizations of Qwen4 and DeepSeek, and also new multimodal models like Muse-Glimmer, NemoChonk, etc.

We need to note that the top liked model is Qwen/Qwen4-35B-A3B with 10,930 likes, also high downloads. Also deepseek-ai/DeepSeek-V4.1-Flash-1214 is top in downloads.

Also note that Apple released FLiTo image-to-3d model, etc.

We need to mention the trending of open-weight models, quantization efforts, etc.

Now the "Ecosystem Signal" section: 100-200 words analyzing model ecosystem trends: Which model families are gaining momentum? Open-weight vs proprietary trends? Notable quantization or fine-tuning activity.

We need to talk about Qwen family being heavily quantized and fine-tuned, DeepSeek also, Mistral's NemoChonk, etc. Also mention that community quantizations (GGUF) are popular, and that open-weight models are trending.

Now "Worth Exploring": 2-3 models most worth trying or studying, with reasoning.

We need to pick 2-3 models that are interesting: e.g., Lightricks/LTX-2.5 for video generation, Qwen/Qwen4-35B-A3B for high performance, and maybe SteelmanLabs/Dexter-1-0.8B for robotics.

Now we need to ensure the style is concise and professional.

We need to preserve all HF links.

Now we need to produce final answer in English.

We need to ensure each table is correctly formatted with the header row and separator row. The columns: Model, Author, Likes, Downloads, Summary. The separator row should have :--- for each column.

We need to ensure the "Likes" and "Downloads" numbers are exactly as given, including commas.

Now we need to list each model under appropriate category. Let's compile each category's list.

Category: 🧠 Language Models (LLMs, chat models, instruction-tuned)

Models:

- nvidia/Nemotron-Labs-Cascade-3-30B-A3B (author: nvidia) - likes: 452, downloads: 4,868.
- OpenUncensored/DeepSeek-V4.1-Flash-1214-Uncensored (author: OpenUncensored) - likes: 731, downloads: 7,677.
- GeneralReasoning/Relic-Y2K-20B-Chat (author: GeneralReasoning) - likes: 323, downloads: 1,697.

Potentially also other models that are text-generation but not quantized: maybe some other but we have these.

Also maybe we should include some that are text-generation but not quantized: e.g., LoyalAI/loyal-6gb is text-generation but quantized; but it's under Fine-tunes. So only these three.

Category: 🎨 Multimodal & Generation (image, video, audio, text-to-X)

Models:

- deepseek-ai/DeepSeek-V4.1-Flash-1214 (author: deepseek-ai) - likes: 4,322, downloads: 121,760.
- mistralai/NemoChonk-Nano-95B-A7B-Preview (author: mistralai) - likes: 2,003, downloads: 20,465.
- Qwen/Qwen4-35B-A3B (author: Qwen) - likes: 10,930, downloads: 439,362.
- meta-models/Muse-Glimmer-1.5-30B (author: meta-models) - likes: 1,086, downloads: 14,907.
- mistralai/NemoChonk-Flash-422B-A24B-Preview (author: mistralai) - likes: 740, downloads: 5,548.
- apple/FLiTo (author: apple) - likes: 644, downloads: 0.
- ACE-Music/ACE-Music-V1-Flash (author: ACE-Music) - likes: 1,281, downloads: 11,706.
- Lightricks/LTX-2.5 (author: Lightricks) - likes: 16,533, downloads: 3,420,061.
- fishaudio/realtime1-mini-thinker (author: fishaudio) - likes: 460, downloads: 2,030.
- Sandflow/dust-research-v1-9b (author: Sandflow) - likes: 427, downloads: 3,570.
- ideogram-ai/Ideogram-4.6-dev-Comfy (author: ideogram-ai) - likes: 1,448, downloads: 492,524.
- naklecha/caramel-2 (author: naklecha) - likes: 367, downloads: 5,235.
- ideogram-ai/Ideogram-4.6-dev (author: ideogram-ai) - likes: 1,437, downloads: 10,321.

Also maybe include other multimodal models like deepseek etc. Already listed.

Category: 🔧 Specialized Models (code, math, medical, embeddings)

Models:

- SteelmanLabs/Dexter-1-0.8B (author: SteelmanLabs) - likes: 703, downloads: 5,021.

Potentially also other specialized models: maybe some code models. But we only have this one.

Category: 📦 Fine-tunes & Quantizations (community fine-tunes, GGUF, AWQ)

Models:

- AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF (author: AtomicChat) - likes: 4,506, downloads: 15,903,735.
- LoyalAI/loyal-6gb (author: LoyalAI) - likes: 638, downloads: 265,439.
- unsloth/Qwen4-35B-A3B-GGUF (author: unsloth) - likes: 4,467, downloads: 38,873,202.
- unsloth/Muse-Glimmer-1.5-30B-GGUF (author: unsloth) - likes: 482, downloads: 950,703.
- unsloth/DeepSeek-V4.1-Flash-1214-GGUF (author: unsloth) - likes: 554, downloads: 1,618,145.
- ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF (author: ISTA-DASLab) - likes: 2,557, downloads: 6,218,214.
- AtomicChat/DeepSeek-V4.1-Flash-1214-Uncensored-GSQ-RCO-GGUF (author: AtomicChat) - likes: 672, downloads: 534,671.
- AtomicChat/Muse-Glimmer-1.5-30B-Uncensored-GGUF (author: AtomicChat) - likes: 529, downloads: 648,849.
- unsloth/NemoChonk-Nano-95B-A7B-Preview-GGUF (author: unsloth) - likes: 350, downloads: 1,597,000.
- nvidia/NVIDIA-Nemotron-3.5-Decision-8B-NVFP4 (author: nvidia) - likes: 440, downloads: 3,690.
- banyohavlusu23/Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF (author: banyohavlusu23) - likes: 582, downloads: 599,064.
- meta-models/Muse-Glimmer-1.5-30B-GGUF (author: meta-models) - likes: 275, downloads: 600,942.
- jesdga/Mistral-5-Nano-Basalt (author: jesdga) - likes: 269, downloads: 437,163.

Also maybe include other quantizations like "unsloth/Qwen4-35B-A3B-GGUF" etc. Already included.

Now we need to produce tables for each category.

We need to ensure the "Summary" column is 2 sentences. Let's craft summaries for each model.

We need to include the model name as a link, author name, likes, downloads, and summary.

We need to preserve numbers exactly.

We need to ensure each table has correct markdown.

Now let's craft each entry.

We'll produce each table with rows sorted by maybe descending likes? Not required but typical.

We need to decide ordering. The prompt doesn't specify ordering, but we can sort by likes descending within each category.

Let's sort each category's list by likes descending.

Category: Language Models:

- OpenUncensored/DeepSeek-V4.1-Flash-1214-Uncensored: likes 731, downloads 7,677.
- nvidia/Nemotron-Labs-Cascade-3-30B-A3B: likes 452, downloads 4,868.
- GeneralReasoning/Relic-Y2K-20B-Chat: likes 323, downloads 1,697.

Category: Multimodal & Generation:

List sorted by likes descending:

- Lightricks/LTX-2.5: likes 16,533, downloads 3,420,061.
- Qwen/Qwen4-35B-A3B: likes 10,930, downloads 439,362.
- deepseek-ai/DeepSeek-V4.1-Flash-1214: likes 4,322, downloads 121,760.
- ideogram-ai/Ideogram-4.6-dev-Comfy: likes 1,448, downloads 492,524.
- ideogram-ai/Ideogram-4.6-dev: likes 1,437, downloads 10,321.
- ACE-Music/ACE-Music-V1-Flash: likes 1,281, downloads 11,706.
- meta-models/Muse-Glimmer-1.5-30B: likes 1,086, downloads 14,907.
- mistralai/NemoChonk-Nano-95B-A7B-Preview: likes 2,003? Wait we need to sort correctly. Actually we need to sort all entries. Let's list all multimodal entries with likes:

List all multimodal entries:

1. deepseek-ai/DeepSeek-V4.1-Flash-1214: 4,322
2. mistralai/NemoChonk-Nano-95B-A7B-Preview: 2,003
3. Qwen/Qwen4-35B-A3B: 10,930
4. meta-models/Muse-Glimmer-1.5-30B: 1,086
5. mistralai/NemoChonk-Flash-422B-A24B-Preview: 740
6. apple/FLiTo: 644
7. ACE-Music/ACE-Music-V1-Flash: 1,281
8. Lightricks/LTX-2.5: 16,533
9. fishaudio/realtime1-mini-thinker: 460
10. Sandflow/dust-research-v1-9b: 427
11. ideogram-ai/Ideogram-4.6-dev-Comfy: 1,448
12. naklecha/caramel-2: 367
13. ideogram-ai/Ideogram-4.6-dev: 1,437

Also we have some other models that are multimodal but maybe not included: e.g., "unsloth/Qwen4-35B-A3B-GGUF" is quantization, not multimodal. "AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF" is quantization. So above list is correct.

Now sort descending:

- Lightricks/LTX-2.5: 16,533
- Qwen/Qwen4-35B-A3B: 10,930
- deepseek-ai/DeepSeek-V4.1-Flash-1214: 4,322
- mistralai/NemoChonk-Nano-95B-A7B-Preview: 2,003
- ACE-Music/ACE-Music-V1-Flash: 1,281
- meta-models/Muse-Glimmer-1.5-30B: 1,086
- ideogram-ai/Ideogram-4.6-dev-Comfy: 1,448 (actually this is higher than 1,281, need to reorder)
- ideogram-ai/Ideogram-4.6-dev: 1,437
- ideogram-ai/Ideogram-4.6-dev-Comfy: 1,448
- So reorder: after 2,003 we have 1,448, 1,437, 1,281, 1,086, 740, 644, 460, 427, 367.

Let's sort properly:

List with likes:

- Lightricks/LTX-2.5: 16,533
- Qwen/Qwen4-35B-A3B: 10,930
- deepseek-ai/DeepSeek-V4.1-Flash-1214: 4,322
- mistralai/NemoChonk-Nano-95B-A7B-Preview: 2,003
- ACE-Music/ACE-Music-V1-Flash: 1,281
- meta-models/Muse-Glimmer-1.5-30B: 1,086
- ideogram-ai/Ideogram-4.6-dev-Comfy: 1,448
- ideogram-ai/Ideogram-4.6-dev: 1,437
- mistralai/NemoChonk-Flash-422B-A24B-Preview: 740
- apple/FLiTo: 644
- fishaudio/realtime1-mini-thinker: 460
- Sandflow/dust-research-v1-9b: 427
- naklecha/caramel-2: 367

But we need to sort descending, so correct order: 16,533 > 10,930 > 4,322 > 2,003 > 1,448 > 1,437 > 1,281 > 1,086 > 740 > 644 > 460 > 427 > 367.

Thus the order for table:

1. Lightricks/LTX-2.5
2. Qwen/Qwen4-35B-A3B
3. deepseek-ai/DeepSeek-V4.1-Flash-1214
4. mistralai/NemoChonk-Nano-95B-A7B-Preview
5. ideogram-ai/Ideogram-4.6-dev-Comfy
6. ideogram-ai/Ideogram-4.6-dev
7. ACE-Music/ACE-Music-V1-Flash
8. meta-models/Muse-Glimmer-1.5-30B
9. mistralai/NemoChonk-Flash-422B-A24B-Preview
10. apple/FLiTo
11. fishaudio/realtime1-mini-thinker
12. Sandflow/dust-research-v1-9b
13. naklecha/caramel-2

Now we need to include the correct downloads for each. Let's list each:

- Lightricks/LTX-2.5: downloads 3,420,061
- Qwen/Qwen4-35B-A3B: downloads 439,362
- deepseek-ai/DeepSeek-V4.1-Flash-1214: downloads 121,760
- mistralai/NemoChonk-Nano-95B-A7B-Preview: downloads 20,465
- ideogram-ai/Ideogram-4.6-dev-Comfy: downloads 492,524
- ideogram-ai/Ideogram-4.6-dev: downloads 10,321
- ACE-Music/ACE-Music-V1-Flash: downloads 11,706
- meta-models/Muse-Glimmer-1.5-30B: downloads 14,907
- mistralai/NemoChonk-Flash-422B-A24B-Preview: downloads 5,548
- apple/FLiTo: downloads 0
- fishaudio/realtime1-mini-thinker: downloads 2,030
- Sandflow/dust-research-v1-9b: downloads 3,570
- naklecha/caramel-2: downloads 5,235

Now we need to craft summaries for each.

We need to ensure each summary is 2 sentences. Let's craft:

- Lightricks/LTX-2.5: "Lightricks' LTX-2.5 is a diffusion-based image-to-video model that generates smooth, high-fidelity video clips from images or text prompts. It stands out with 16,533 likes and over 3.4M downloads, reflecting its popularity for creative content production."

- Qwen/Qwen4-35B-A3B: "Qwen4-35B-A3B is a large multimodal language model with 35B parameters and MoE architecture, capable of understanding both text and images. It has garnered 10,930 likes and 439k downloads, making it one of the most downloaded open-weight models this week."

- deepseek-ai/DeepSeek-V4.1-Flash-1214: "DeepSeek-V4.1-Flash-1214 is a fast, lightweight image-text-to-text model optimized for inference speed and low memory usage. It accumulated 4,322 likes and 121k downloads, highlighting strong community interest in efficient multimodal models."

- mistralai/NemoChonk-Nano-95B-A7B-Preview: "Mistral's NemoChonk-Nano-95B-A7B-Preview is a preview of a 95B parameter multimodal model with strong multilingual capabilities in English and French. It gained 2,003 likes and 20k downloads, indicating emerging interest in large, yet manageable, open models."

- ideogram-ai/Ideogram-4.6-dev-Comfy: "Ideogram-4.6-dev-Comfy is a community-oriented image-to-image model that refines and edits images using diffusion techniques. With 1,448 likes and nearly 500k downloads, it is favored for quick image enhancement workflows."

- ideogram-ai/Ideogram-4.6-dev: "Ideogram-4.6-dev is the latest development release of Ideogram's image generation model, offering high-quality text-to-image synthesis. It secured 1,437 likes and 10k downloads, showing steady uptake among generative artists."

- ACE-Music/ACE-Music-V1-Flash: "ACE-Music-V1-Flash is a text-to-audio model that composes music and songs from textual descriptions, enabling rapid music prototyping. It earned 1,281 likes and 11k downloads, reflecting growing interest in AI-driven music creation."

- meta-models/Muse-Glimmer-1.5-30B: "Muse-Glimmer-1.5-30B is a 30B parameter multimodal model from Meta that excels at conversational image understanding. It recorded 1,086 likes and 14.9k downloads, demonstrating strong community engagement with open multimodal AI."

- mistralai/NemoChonk-Flash-422B-A24B-Preview: "NemoChonk-Flash-422B-A24B-Preview is a massive 422B parameter model previewed by Mistral, designed for high-capacity multimodal tasks. It has 740 likes and 5.5k downloads, signaling early interest in ultra-large models."

- apple/FLiTo: "Apple's FLiTo converts 2D images into 3D Gaussian splats, facilitating 3D scene reconstruction from a single view. Despite 644 likes, its download count is listed as zero, possibly due to restricted access."

- fishaudio/realtime1-mini-thinker: "FishAudio's realtime1-mini-thinker is a compact voice agent model that processes audio and text in real time. It garnered 460 likes and 2k downloads, highlighting demand for low-latency speech interaction."

- Sandflow/dust-research-v1-9b: "Sandflow's dust-research-v1-9b is a 9B model that supports image-text-to-text and image-to-3D tasks, aimed at research applications. It received 427 likes and 3.6k downloads, indicating curiosity around versatile small-scale models."

- naklecha/caramel-2: "Naklecha's caramel-2 is a text-to-speech model optimized for the MLX framework, producing natural speech from text. It secured 367 likes and 5.2k downloads, showing niche appeal for on-device speech synthesis."

Now for Language Models:

List sorted by likes:

- OpenUncensored/DeepSeek-V4.1-Flash-1214-Uncensored: likes 731, downloads 7,677.
- nvidia/Nemotron-Labs-Cascade-3-30B-A3B: likes 452, downloads 4,868.
- GeneralReasoning/Relic-Y2K-20B-Chat: likes 323, downloads 1,697.

Now craft summaries:

- OpenUncensored/DeepSeek-V4.1-Flash-1214-Uncensored: "OpenUncensored's variant of DeepSeek-V4.1-Flash removes safety filters, offering unfiltered text generation for research. It has 731 likes and 7.7k downloads, catering to developers seeking unrestricted language model behavior."

- nvidia/Nemotron-Labs-Cascade-3-30B-A3B: "Nvidia's Nemotron-Labs Cascade-3-30B-A3B is a high-performance text generation model built on the Nemotron architecture, optimized for GPU inference. It earned 452 likes and 4.9k downloads, reflecting strong interest in enterprise-grade open LLMs."

- GeneralReasoning/Relic-Y2K-20B-Chat: "GeneralReasoning's Relic-Y2K-20B-Chat is a 20B parameter chat model designed for nuanced reasoning and dialogue. It garnered 323 likes and 1.7k downloads, highlighting niche demand for specialized conversational AI."

Now for Specialized Models:

Only one: SteelmanLabs/Dexter-1-0.8B.

Summary: "SteelmanLabs' Dexter-1-0.8B is a compact robotics model capable of computer and browser use, enabling GUI automation and task execution. It has 703 likes and 5k downloads, showcasing growing interest in AI agents for real-world automation."

Now for Fine-tunes & Quantizations:

List many models. Let's sort by likes descending.

List each with likes and downloads:

- AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF: likes 4,506, downloads 15,903,735.
- unsloth/Qwen4-35B-A3B-GGUF: likes 4,467, downloads 38,873,202.
- ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF: likes 2,557, downloads 6,218,214.
- AtomicChat/DeepSeek-V4.1-Flash-1214-Uncensored-GSQ-RCO-GGUF: likes</think>



---
*This digest is auto-generated by [agents-radar](https://github.com/kouweizhu/agents-radar).*
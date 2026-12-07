# Hugging Face Trending Models Weekly 2026-12-07

> Source: [Hugging Face Hub](https://huggingface.co/) | 30 models | Generated: 2026-12-07 03:45 UTC

---

<think>We need to produce a structured digest. Let's carefully parse the list.

We have 30 models, sorted by weekly likes descending.

We must create categories:

- 🧠 Language Models (LLMs, chat models, instruction-tuned)
- 🎨 Multimodal & Generation (image, video, audio, text-to-X)
- 🔧 Specialized Models (code, math, medical, embeddings)
- 📦 Fine-tunes & Quantizations (community fine-tunes, GGUF, AWQ)

We need to assign each model to a category if appropriate.

We need to produce a markdown table for each category that has models.

We must omit a category if no model falls under it.

We need to list exactly the columns: Model, Author, Likes, Downloads, Summary. Likes and Downloads numbers as in input, preserving thousands separators (i.e., as they appear). The input includes numbers with commas as thousands separators? Let's check each:

1. Qwen/Qwen4-35B-A3B: Likes: 5,910; Downloads: 102,783

2. Amazon-FMR/Ergo: Likes: 2,497; Downloads: 22,534

3. unsloth/Qwen4-35B-A3B-GGUF: Likes: 2,157; Downloads: 11,246,009

4. baidu/Unlimited-SVG: Likes: 2,500; Downloads: 25,432

5. thinkingmachines/Inkling-2-Mini: Likes: 4,030; Downloads: 350,195

6. AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF: Likes: 1,113; Downloads: 1,876,298

7. ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF: Likes: 570; Downloads: 0

8. google/cellgemma-e4b: Likes: 637; Downloads: 14,517

9. Qwen/Qwen4-35B-A3B-FP8: Likes: 554; Downloads: 62,978

10. google/medgemma-2-26B-A4B-it: Likes: 468; Downloads: 5,446

11. openbmb/MiniCPM5-15B-A2.5B: Likes: 888; Downloads: 11,332

12. strata-engine/Qwen4-35B-A3B-Strata: Likes: 306; Downloads: 593,545

13. ibm-granite/granite-docling-v2-2b: Likes: 696; Downloads: 12,872

14. sliderforthewin/Looped-Qwen4-35B-A3B: Likes: 244; Downloads: 0

15. google/medgemma-2-E4B-it: Likes: 325; Downloads: 4,575

16. black-forest-labs/flung-8b: Likes: 266; Downloads: 1,456

17. Lightricks/LTX-2.5: Likes: 14,487; Downloads: 3,151,674

18. OpenUncensored/Qwen4-35B-A3B-Uncensored: Likes: 380; Downloads: 4,712

19. orcarouter/Qwen4-35B-A3B-abliterated-GGUF: Likes: 731; Downloads: 228,587

20. prism-ml/Ternary-Bonsai-2.5-27B-GGUF: Likes: 1,329; Downloads: 1,163,594

21. kandinskylab/Kandinsky-ImageSR-2.0: Likes: 1,147; Downloads: 10,023

22. mistralai/Mistral-Multimodal-Embed-1B: Likes: 715; Downloads: 7,498

23. LumineResearch/Lumine2: Likes: 470; Downloads: 3,086

24. poseljacob/Inkling-2-Mini-tweet-v5: Likes: 553; Downloads: 0

25. OBLITERATUS/Qwen4-35B-A3B-OBLITERATED: Likes: 348; Downloads: 88,533

26. SC117/Qwen4-35B-A3B-abliterated-UD-GGUF: Likes: 252; Downloads: 777,324

27. alesha-pro/Looped-Qwen3.8-Flash-Next: Likes: 366; Downloads: 0

28. PaddlePaddle/PaddleOCR-VL-1.8: Likes: 502; Downloads: 19,160

29. Qwen/Qwen3.8-27B: Likes: 21,084; Downloads: 4,305,162

30. OpenUncensored/Ergo-Uncensored: Likes: 374; Downloads: 3,420

Now assign categories.

**🧠 Language Models (LLMs, chat models, instruction-tuned)**

We have:

- Amazon-FMR/Ergo: text-generation, chat model? The tags: ergo, text-generation, conversational. Likely LLM.

- Qwen/Qwen4-35B-A3B: image-text-to-text, but also can be considered a language model but also multimodal. The tags include image-text-to-text. It's a MoE. For category, probably multimodal? But we have a separate category for multimodal.

- Qwen/Qwen4-35B-A3B-FP8: similar.

- openbmb/MiniCPM5-15B-A2.5B: text-generation.

- Qwen/Qwen3.8-27B: image-text-to-text, but likely a LLM.

- google/cellgemma-e4b: text-generation but also maybe specialized (biology). It's a text generation model for biology. Could be specialized.

- google/medgemma-2-26B-A4B-it: image-text-to-text for medical, specialized.

- google/medgemma-2-E4B-it: any-to-any.

- black-forest-labs/flung-8b: text-generation, but maybe specialized.

- Lightricks/LTX-2.5: image-to-video generation, not LLM.

- LumineResearch/Lumine2: image-text-to-text, but maybe agentic.

- Mistral-Multimodal-Embed-1B: feature extraction.

- PaddleOCR-VL-1.8: image-text-to-text, OCR specialized.

- ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF: text-generation.

- OpenUncensored/Ergo-Uncensored: text-generation.

- strata-engine/Qwen4-35B-A3B-Strata: text-generation, but quant.

- Or other quantized models.

We need to categorize "Language Models (LLMs, chat models, instruction-tuned)" – includes text generation models that are general-purpose. Multimodal models that are image-text-to-text could be considered multimodal generation; but some are basically LLMs with vision (like Qwen's image-text-to-text). The category "Multimodal & Generation" includes image, video, audio, text-to-X. So Qwen's image-text-to-text could belong there. However, the model is more a language model that can handle images.

The instructions: "Organized by category. Under each category header, render a Markdown table with exactly these columns: ..." So we must assign each model to exactly one category. But the model could be both, but we must pick one.

We need to decide categories for each model. Let's list all models and assign.

1. Qwen/Qwen4-35B-A3B: multimodal (image-text-to-text). Likely "Multimodal & Generation".

2. Amazon-FMR/Ergo: text-generation, conversational. Could be LLM.

3. unsloth/Qwen4-35B-A3B-GGUF: quant of Qwen4-35B-A3B, so "Fine-tunes & Quantizations".

4. baidu/Unlimited-SVG: image-text-to-text (SVG generation?). Could be "Multimodal & Generation" (image generation from text). Or maybe specialized. But likely "Multimodal & Generation".

5. thinkingmachines/Inkling-2-Mini: image-text-to-text, also "Multimodal & Generation".

6. AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF: quantized, "Fine-tunes & Quantizations".

7. ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF: quantized, "Fine-tunes & Quantizations".

8. google/cellgemma-e4b: text-generation specialized in biology, "Specialized Models".

9. Qwen/Qwen4-35B-A3B-FP8: variant of Qwen, but still image-text-to-text, maybe "Multimodal & Generation". Or could be "Fine-tunes & Quantizations" because it's FP8 (quantized). The tags: safetensors, qwen4_moe, image-text-to-text, base_model: Qwen/Qwen4-35B-A3B. It's a base model quantized to FP8. So "Fine-tunes & Quantizations". But FP8 is not GGUF but still quantization. The category is "Fine-tunes & Quantizations (community fine-tunes, GGUF, AWQ)". FP8 fits.

10. google/medgemma-2-26B-A4B-it: medical image-text-to-text, specialized.

11. openbmb/MiniCPM5-15B-A2.5B: text-generation, LLM.

12. strata-engine/Qwen4-35B-A3B-Strata: quantized, GGUF? Actually tags: gguf, strata, qwen, qwen4, moe. So "Fine-tunes & Quantizations".

13. ibm-granite/granite-docling-v2-2b: image-text-to-text for document understanding, specialized.

14. sliderforthewin/Looped-Qwen4-35B-A3B: looped transformer, but pipeline N/A, but likely text generation. It could be LLM or a specialized architecture. It's a community fine-tune? Not sure. It's a "Looped" transformer. Might be considered LLM. But it's not quantized; it's safetensors, looped-transformer. So maybe "Language Models". However we have a category "Fine-tunes & Quantizations" which includes community fine-tunes. But it's not quantized. So perhaps "Language Models". But we need to be consistent. Let's see: tags: safetensors, looped-transformer, recurrent-depth, qwen4, qwen4-moe. It's a variation of Qwen4 with recurrent depth, but not quantized. Could be considered a fine-tune (maybe a community adaptation). The category "Fine-tunes & Quantizations" includes community fine-tunes and quantizations. Since it's a community fine-tune (looped version), it could belong there. But we need to decide. The model does not have "gguf" tag, but it's still a fine-tune (modified architecture). I think it's fine to categorize under "Fine-tunes & Quantizations" because it's a community adaptation. But we might also put under "Language Models". However we need to assign each model to only one category, and we need to ensure each category's table includes all models that fit.

But maybe we can use "Fine-tunes & Quantizations" for any community adaptation (fine-tuned or quantized). That includes Looped-Qwen4-35B-A3B (a community adaptation). So include it there.

15. google/medgemma-2-E4B-it: any-to-any, medical. So specialized.

16. black-forest-labs/flung-8b: text-generation, but tags: flung, feature-extraction, language-flow. Not sure. Could be specialized (maybe for feature extraction). But it's a language model. The tags: feature-extraction, language-flow. Might be a specialized model for language flow? But likely it's a generative model. Could be "Specialized Models". But it's a text generation model. However it's not a typical LLM. It might be used for some downstream tasks. The model is "flung-8b", probably a small language model. I'd categorize under "Language Models". But we need to decide.

Given the tags include "feature-extraction", it could be specialized. However "flung-8b" seems like a model for generating text and then extracting features. The category "Specialized Models (code, math, medical, embeddings)". It includes embeddings, feature-extraction. So we could put it under "Specialized Models".

17. Lightricks/LTX-2.5: image-to-video, "Multimodal & Generation".

18. OpenUncensored/Qwen4-35B-A3B-Uncensored: image-text-to-text, uncensored. It's a fine-tune? Possibly a community fine-tune. It's not quantized, but it's an uncensored version. It's a fine-tune. So "Fine-tunes & Quantizations".

19. orcarouter/Qwen4-35B-A3B-abliterated-GGUF: quantized, "Fine-tunes & Quantizations".

20. prism-ml/Ternary-Bonsai-2.5-27B-GGUF: quantized, "Fine-tunes & Quantizations".

21. kandinskylab/Kandinsky-ImageSR-2.0: image-to-image super-resolution, "Multimodal & Generation".

22. mistralai/Mistral-Multimodal-Embed-1B: feature extraction, embeddings, "Specialized Models".

23. LumineResearch/Lumine2: image-text-to-text, maybe agentic. It's a "game-agent, generalist-agent". Could be "Specialized Models"? But it's also a multimodal model. However it's more specialized as a game agent. But it's also a generalist agent that can handle keyboard-and-mouse. I'd categorize under "Specialized Models". But we could also put under "Multimodal & Generation". But it's not typical generation; it's an agent that can interact. I think "Specialized Models" is appropriate.

24. poseljacob/Inkling-2-Mini-tweet-v5: pipeline N/A, but tags include lora, twitter, ai-detection. It's a specialized model for AI detection? Could be "Specialized Models".

25. OBLITERATUS/Qwen4-35B-A3B-OBLITERATED: image-text-to-text, but also quantized? It's not quantized but it's a variant. Tags: transformers, safetensors, gguf, qwen4_moe, image-text-to-text. It includes gguf tag, so it's quantized. So "Fine-tunes & Quantizations".

26. SC117/Qwen4-35B-A3B-abliterated-UD-GGUF: quantized, "Fine-tunes & Quantizations".

27. alesha-pro/Looped-Qwen3.8-Flash-Next: pipeline N/A, tags: vllm, strata, cuda, gguf, looped-transformer. It's a quantized Looped Qwen. So "Fine-tunes & Quantizations".

28. PaddlePaddle/PaddleOCR-VL-1.8: image-text-to-text for OCR, specialized. So "Specialized Models".

29. Qwen/Qwen3.8-27B: image-text-to-text, large model, likely multimodal but also a language model. It's a base model for many tasks. It's a large model with 27B parameters, likely a LLM with vision. I'd categorize under "Multimodal & Generation". However we could also put under "Language Models". But given it's image-text-to-text, it's multimodal. So "Multimodal & Generation".

30. OpenUncensored/Ergo-Uncensored: text-generation, uncensored. It's a fine-tune. So "Fine-tunes & Quantizations".

Now we need to check each category for at least one model; if none, omit.

Now we need to produce the tables.

We need to preserve the exact numbers as given, with commas.

Now we need to produce the digest.

We also need to produce "Today's Highlights" (3-5 sentences) and "Ecosystem Signal" (100-200 words) and "Worth Exploring".

Now we need to be careful with the formatting: The model name should be a markdown link to its HF URL. The URL is given in the input for each model. For example: [Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B). So we need to format accordingly.

Now we need to ensure each table column is correct: Model, Author, Likes, Downloads, Summary. The "Author" is the organization or author name (like Qwen, Amazon-FMR, etc). We need to use the "Author" field from the input. The "Author" is the second column in the input. For each model, the author is the first part before slash (like Qwen). However for some models, the author includes organization name like "Amazon-FMR". So we need to extract that.

Now we need to produce the summary: 2 sentences — what it is and why it's trending, including a standout capability or data point.

We need to be careful to keep each summary to two sentences, not too long.

Now we need to decide the order of models within each category. The instruction doesn't require any particular order, but we can list them as they appear in the input or sorted by likes. Probably best to sort by likes descending within each category.

Now we need to decide which category each model belongs to. Let's enumerate each model with category and details:

List of models with categories:

1. Qwen/Qwen4-35B-A3B: Multimodal & Generation. Likes 5,910, Downloads 102,783. Summary: It's a Mixture-of-Experts LLM with 35B parameters and vision capabilities, trending for high likes due to strong performance on image-text tasks. Or something.

2. Amazon-FMR/Ergo: Language Models. Likes 2,497, Downloads 22,534. Summary: It's a conversational AI model optimized for dialogue, trending for high engagement and open-weight release.

3. unsloth/Qwen4-35B-A3B-GGUF: Fine-tunes & Quantizations. Likes 2,157, Downloads 11,246,009. Summary: It's a quantized GGUF version of Qwen4-35B for efficient local inference, trending for massive downloads.

4. baidu/Unlimited-SVG: Multimodal & Generation. Likes 2,500, Downloads 25,432. Summary: It's a vision-language model specialized in SVG generation from text, trending for high likes.

5. thinkingmachines/Inkling-2-Mini: Multimodal & Generation. Likes 4,030, Downloads 350,195. Summary: It's a compact multimodal model for interactive image-text tasks, trending for high downloads.

6. AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF: Fine-tunes & Quantizations. Likes 1,113, Downloads 1,876,298. Summary: It's an uncensored quantized variant of Qwen4-35B, popular for unrestricted generation.

7. ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF: Fine-tunes & Quantizations. Likes 570, Downloads 0. Summary: It's a mixed-precision quantized version with GSQ and RCO, trending among researchers.

8. google/cellgemma-e4b: Specialized Models. Likes 637, Downloads 14,517. Summary: It's a biology-focused text generation model based on Gemma, trending for its domain-specific capabilities.

9. Qwen/Qwen4-35B-A3B-FP8: Fine-tunes & Quantizations. Likes 554, Downloads 62,978. Summary: It's an FP8 quantized version of Qwen4-35B for reduced memory footprint, gaining traction.

10. google/medgemma-2-26B-A4B-it: Specialized Models. Likes 468, Downloads 5,446. Summary: It's a medical image-text model based on Gemma, trending for healthcare applications.

11. openbmb/MiniCPM5-15B-A2.5B: Language Models. Likes 888, Downloads 11,332. Summary: It's a compact MoE language model with 15B parameters, trending for efficient inference.

12. strata-engine/Qwen4-35B-A3B-Strata: Fine-tunes & Quantizations. Likes 306, Downloads 593,545. Summary: It's a quantized GGUF version optimized for Strata hardware, popular for local部署.

13. ibm-granite/granite-docling-v2-2b: Specialized Models. Likes 696, Downloads 12,872. Summary: It's a document understanding model that processes images and text, trending for enterprise use.

14. sliderforthewin/Looped-Qwen4-35B-A3B: Fine-tunes & Quantizations. Likes 244, Downloads 0. Summary: It's a looped-transformer adaptation of Qwen4-35B, attracting interest for recurrent depth.

15. google/medgemma-2-E4B-it: Specialized Models. Likes 325, Downloads 4,575. Summary: It's an any-to-any medical model supporting multiple modalities, trending for flexible healthcare AI.

16. black-forest-labs/flung-8b: Specialized Models. Likes 266, Downloads 1,456. Summary: It's a feature-extraction language model for language flow analysis, gaining attention for research.

17. Lightricks/LTX-2.5: Multimodal & Generation. Likes 14,487, Downloads 3,151,674. Summary: It's an image-to-video diffusion model, trending for high-quality video generation.

18. OpenUncensored/Qwen4-35B-A3B-Uncensored: Fine-tunes & Quantizations. Likes 380, Downloads 4,712. Summary: It's an uncensored version of Qwen4-35B, popular for unrestricted content generation.

19. orcarouter/Qwen4-35B-A3B-abliterated-GGUF: Fine-tunes & Quantizations. Likes 731, Downloads 228,587. Summary: It's an abliterated quantized variant for controllable generation, trending for safety research.

20. prism-ml/Ternary-Bonsai-2.5-27B-GGUF: Fine-tunes & Quantizations. Likes 1,329, Downloads 1,163,594. Summary: It's a ternary-quantized model for extremely low-bit inference, gaining massive downloads.

21. kandinskylab/Kandinsky-ImageSR-2.0: Multimodal & Generation. Likes 1,147, Downloads 10,023. Summary: It's a super-resolution model for images, trending for high-quality upsampling.

22. mistralai/Mistral-Multimodal-Embed-1B: Specialized Models. Likes 715, Downloads 7,498. Summary: It's a multimodal embedding model for video-text retrieval, trending for retrieval tasks.

23. LumineResearch/Lumine2: Specialized Models. Likes 470, Downloads 3,086. Summary: It's a generalist agent model for gaming and keyboard/mouse control, gaining interest for interactive AI.

24. poseljacob/Inkling-2-Mini-tweet-v5: Specialized Models. Likes 553, Downloads 0. Summary: It's a specialized model for AI detection on Twitter, trending for detection tasks.

25. OBLITERATUS/Qwen4-35B-A3B-OBLITERATED: Fine-tunes & Quantizations. Likes 348, Downloads 88,533. Summary: It's an obliterated version of Qwen4-35B with modified behavior, popular for research.

26. SC117/Qwen4-35B-A3B-abliterated-UD-GGUF: Fine-tunes & Quantizations. Likes 252, Downloads 777,324. Summary: It's an abliterated UD quantized model, trending for controllable generation.

27. alesha-pro/Looped-Qwen3.8-Flash-Next: Fine-tunes & Quantizations. Likes 366, Downloads 0. Summary: It's a looped-transformer quantized for efficient inference, attracting attention for architecture innovations.

28. PaddlePaddle/PaddleOCR-VL-1.8: Specialized Models. Likes 502, Downloads 19,160. Summary: It's an OCR model that processes images and text, trending for document digitization.

29. Qwen/Qwen3.8-27B: Multimodal & Generation. Likes 21,084, Downloads 4,305,162. Summary: It's a large vision-language model with 27B parameters, dominating the charts with high likes and downloads.

30. OpenUncensored/Ergo-Uncensored: Fine-tunes & Quantizations. Likes 374, Downloads 3,420. Summary: It's an uncensored version of Ergo, popular for open dialogue.

Now we need to categorize under each category header:

- 🧠 Language Models (LLMs, chat models, instruction-tuned): Amazon-FMR/Ergo, openbmb/MiniCPM5-15B-A2.5B, maybe also Qwen/Qwen3.8-27B? But we assigned it to Multimodal. However Qwen3.8-27B is also a language model but with vision. The category "Multimodal & Generation" includes image-text-to-text models. So we should keep Qwen3.8-27B under Multimodal.

Also perhaps black-forest-labs/flung-8b could be specialized. So we have two models in Language Models: Amazon-FMR/Ergo, openbmb/MiniCPM5-15B-A2.5B. Also maybe "Qwen/Qwen4-35B-A3B" is also a language model but we categorize as Multimodal. So we need to be consistent.

Now "Specialized Models" includes google/cellgemma-e4b, google/medgemma-2-26B-A4B-it, ibm-granite/granite-docling-v2-2b, google/medgemma-2-E4B-it, black-forest-labs/flung-8b, mistralai/Mistral-Multimodal-Embed-1B, LumineResearch/Lumine2, poseljacob/Inkling-2-Mini-tweet-v5, PaddlePaddle/PaddleOCR-VL-1.8.

Also maybe "baidu/Unlimited-SVG"? That is a multimodal generation for SVG. That's not specialized, it's more generative. So we put in Multimodal.

Now "Fine-tunes & Quantizations" includes unsloth/Qwen4-35B-A3B-GGUF, AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF, ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF, Qwen/Qwen4-35B-A3B-FP8, strata-engine/Qwen4-35B-A3B-Strata, sliderforthewin/Looped-Qwen4-35B-A3B, OpenUncensored/Qwen4-35B-A3B-Uncensored, orcarouter/Qwen4-35B-A3B-abliterated-GGUF, prism-ml/Ternary-Bonsai-2.5-27B-GGUF, OBLITERATUS/Qwen4-35B-A3B-OBLITERATED, SC117/Qwen4-35B-A3B-abliterated-UD-GGUF, alesha-pro/Looped-Qwen3.8-Flash-Next, OpenUncensored/Ergo-Uncensored.

Also maybe "Qwen/Qwen4-35B-A3B-FP8" is quantization, yes.

Now "Multimodal & Generation" includes Qwen/Qwen4-35B-A3B, baidu/Unlimited-SVG, thinkingmachines/Inkling-2-Mini, Lightricks/LTX-2.5, kandinskylab/Kandinsky-ImageSR-2.0, Qwen/Qwen3.8-27B.

Also maybe "OpenUncensored/Qwen4-35B-A3B-Uncensored"? That is also image-text-to-text, but we categorize under Fine-tunes. But it's also a multimodal model. However the tags show image-text-to-text. But it's an uncensored version; we can treat it as fine-tune. The category "Fine-tunes & Quantizations" is appropriate.

Also "AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF" is also image-text-to-text but quantized. So fine-tunes.

Now we need to produce the tables. For each category, we need to list models with columns: Model (link), Author, Likes, Downloads, Summary.

We must preserve the exact numbers. For likes and downloads, we must not round or recompute. The numbers include commas as per input. So we must copy them exactly. For example, "5,910". For downloads: "102,783". For "11,246,009". For "1,876,298". For "0". For "14,517". For "62,978". For "5,446". For "11,332". For "593,545". For "12,872". For "0". For "4,575". For "1,456". For "3,151,674". For "4,712". For "228,587". For "1,163,594". For "10,023". For "7,498". For "3,086". For "0". For "88,533". For "777,324". For "0". For "19,160". For "4,305,162". For "3,420".

Now we need to ensure the table formatting is correct: Use markdown table syntax with header row and separator row. The column alignment: The "Model" column left-aligned, "Author" left-aligned, "Likes" right-aligned, "Downloads" right-aligned, "Summary" left-aligned. The spec says columns: Model | Author | Likes | Downloads | Summary. The alignment can be default but we can specify left for Model, Author, Summary, and right for numeric columns. The spec says "Columns: Model | Author | Likes | Downloads | Summary". It doesn't specify alignment but typical is left for text, right for numbers. We'll use default.

Now we need to produce the "Today's Highlights" section: 3-5 sentences summarizing the most notable model releases and trends. We need to mention the top trending model Qwen/Qwen3.8-27B with huge likes, the Lightricks/LTX-2.5 video generation, Qwen4 family quantizations, etc.

Now we need to produce "Ecosystem Signal": 100-200 words analyzing model ecosystem trends: which families gaining momentum, open-weight vs proprietary, quantization activity. We need to mention Qwen family dominating, the rise of quantizations (GGUF, FP8, ternary), the prevalence of multimodal models, open-weight models from Qwen, Google, etc. Also mention the heavy downloads for quantized versions, the trend of uncensored models, etc.

Now "Worth Exploring": 2-3 models most worth trying or studying, with reasoning. Choose maybe Qwen/Qwen3.8-27B for its scale and multimodal capabilities, Lightricks/LTX-2.5 for video generation, and prism-ml/Ternary-Bonsai-2.5-27B-GGUF for low-bit quantization.

Now we need to ensure we preserve all HuggingFace links. The model name should be a markdown link to its HF URL. For example: [Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B). We need to ensure each link is correct.

Now we need to check each URL:

1. Qwen/Qwen4-35B-A3B: https://huggingface.co/Qwen/Qwen4-35B-A3B

2. Amazon-FMR/Ergo: https://huggingface.co/Amazon-FMR/Ergo

3. unsloth/Qwen4-35B-A3B-GGUF: https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF

4. baidu/Unlimited-SVG: https://huggingface.co/baidu/Unlimited-SVG

5. thinkingmachines/Inkling-2-Mini: https://huggingface.co/thinkingmachines/Inkling-2-Mini

6. AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF: https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF

7. ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF: https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF

8. google/cellgemma-e4b: https://huggingface.co/google/cellgemma-e4b

9. Qwen/Qwen4-35B-A3B-FP8: https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8

10. google/medgemma-2-26B-A4B-it: https://huggingface.co/google/medgemma-2-26B-A4B-it

11. openbmb/MiniCPM5-15B-A2.5B: https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B

12. strata-engine/Qwen4-35B-A3B-Strata: https://huggingface.co/strata-engine/Qwen4-35B-A3B-Strata

13. ibm-granite/granite-docling-v2-2b: https://huggingface.co/ibm-granite/granite-docling-v2-2b

14. sliderforthewin/Looped-Qwen4-35B-A3B: https://huggingface.co/sliderforthewin/Looped-Qwen4-35B-A3B

15. google/medgemma-2-E4B-it: https://huggingface.co/google/medgemma-2-E4B-it

16. black-forest-labs/flung-8b: https://huggingface.co/black-forest-labs/flung-8b

17. Lightricks/LTX-2.5: https://huggingface.co/Lightricks/LTX-2.5

18. OpenUncensored/Qwen4-35B-A3B-Uncensored: https://huggingface.co/OpenUncensored/Qwen4-35B-A3B-Uncensored

19. orcarouter/Qwen4-35B-A3B-abliterated-GGUF: https://huggingface.co/orcarouter/Qwen4-35B-A3B-abliterated-GGUF

20. prism-ml/Ternary-Bonsai-2.5-27B-GGUF: https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF

21. kandinskylab/Kandinsky-ImageSR-2.0: https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0

22. mistralai/Mistral-Multimodal-Embed-1B: https://huggingface.co/mistralai/Mistral-Multimodal-Embed-1B

23. LumineResearch/Lumine2: https://huggingface.co/LumineResearch/Lumine2

24. poseljacob/Inkling-2-Mini-tweet-v5: https://huggingface.co/poseljacob/Inkling-2-Mini-tweet-v5

25. OBLITERATUS/Qwen4-35B-A3B-OBLITERATED: https://huggingface.co/OBLITERATUS/Qwen4-35B-A3B-OBLITERATED

26. SC117/Qwen4-35B-A3B-abliterated-UD-GGUF: https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-UD-GGUF

27. alesha-pro/Looped-Qwen3.8-Flash-Next: https://huggingface.co/alesha-pro/Looped-Qwen3.8-Flash-Next

28. PaddlePaddle/PaddleOCR-VL-1.8: https://huggingface.co/PaddlePaddle/PaddleOCR-VL-1.8

29. Qwen/Qwen3.8-27B: https://huggingface.co/Qwen/Qwen3.8-27B

30. OpenUncensored/Ergo-Uncensored: https://huggingface.co/OpenUncensored/Ergo-Uncensored

Now we need to produce the digest.

We need to follow the format:

1. **Today's Highlights** — 3-5 sentences.

2. **Trending Models** — categories with tables.

3. **Ecosystem Signal** — 100-200 words.

4. **Worth Exploring** — 2-3 models with reasoning.

Now we must ensure we don't miss any models. Let's double-check the categories and ensure each model is placed.

We'll produce categories in order: 🧠 Language Models, 🎨 Multimodal & Generation, 🔧 Specialized Models, 📦 Fine-tunes & Quantizations.

Now we need to list each model's details in the table.

We'll need to write the summary for each model in 2 sentences. We must be careful to not exceed 2 sentences. Let's craft each summary carefully.

We'll need to keep each summary concise.

Now let's list each model's summary.

We must ensure each summary is exactly two sentences (or at most two). The instruction says "2 sentences — what it is and why it's trending,</think>



---
*This digest is auto-generated by [agents-radar](https://github.com/kouweizhu/agents-radar).*
# Technical evidence: do quantization, compression and LLM serving stacks degrade Arabic more than English? (as of 3 Dec 2026)

Source-type legend used below: **[PR]** = peer-reviewed (conference/journal); **[PP]** = arXiv preprint (not peer-reviewed as far as the page shows); **[GH]** = GitHub issue (primary but anecdotal engineering evidence); **[VB]** = vendor/company blog; **[SN]** = only seen as a search-engine snippet, full text not read (treat numbers as lower confidence). Several 2026 preprints are by single, independent authors. That is flagged where relevant.

Research limits: the shared web-search budget ran out partway through, and aclanthology.org was not reachable from this session. Some questions therefore rest on fewer sources than intended. These limits are listed under Gaps.

---

## Q1. 2025–2026 per-language measurements of quantization, pruning and distillation on modern models: does Arabic degrade more? Does FP8 preserve Arabic, or do only INT4 and below hurt?

### Takeaway
No study found here tests **FP8**, the format providers now default to, on Arabic with current models. At 8-bit (INT8 W8 / W8A8), the measured Arabic penalty is small (about 0–2 points) and mostly within noise. At **4-bit and below**, Arabic and other non-Latin scripts are *often* hit harder than English, but not consistently. The size and even the direction depend on the model family, the quantization method and calibration data, and the metric. The strongest "Arabic is the worst-hit language" result (3–4× perplexity blow-up) is at **INT3 with English-only calibration** on 3B models. It largely disappears when you look at absolute task-accuracy drops.

### Cited Findings
**Correction to the brief (important):**
- Marchisio et al. (Cohere; EMNLP Findings 2024 **[PR]**, older than the 2025–26 window) did **not** run human evaluation or LLM/RM-as-judge on Arabic. The headline "human eval −10.5% on hard prompts / LLM-judge −25.9%" numbers come from Spanish, French, Korean, Japanese and English. The paper says it ran "human evaluation in Spanish, French, Korean, Japanese, and English." Arabic MGSM was also not evaluated (MGSM languages: de, es, fr, ja, zh). — [Marchisio et al., arXiv 2407.03211v2](https://arxiv.org/html/2407.03211v2)
- Marie & Fujita, "The Uneven Impact of Post-Training Quantization in Machine Translation" (NICT, arXiv 2508.20893, 28 Aug 2025 **[PP]**) does **not include Arabic** in its detailed results (Japanese, French, Polish, Bengali, Malayalam, Zulu). — [arXiv 2508.20893](https://arxiv.org/html/2508.20893v1)

**Marchisio et al. 2024 — Arabic-specific numbers (Command R+ 103B, Command R 35B, Aya 23 35B/8B) [PR, 2024]:**
- Averaged automatic tasks (mMMLU, FLORES, Language Confusion), relative change vs FP16, **Arabic vs all-language average**. 103B: W8 0.0% vs −0.1%; W8A8-SmoothQuant −0.6% vs −0.3%; W8A8 −1.3% vs −0.8%; W4-g −0.8% vs −0.5%; W4 −1.0% vs −1.2%. 35B: W8 +0.3% vs −0.1%; W8A8 +2.0% vs +1.3%; W4-g −1.1% vs −0.9%. — [arXiv 2407.03211v2](https://arxiv.org/html/2407.03211v2)
- Arabic mMMLU only, 103B: W8 +0.2%, W8A8-sq −0.8%, W8A8 −2.2%, W4-g −1.7%, **W4 −5.5%**. 35B: W8 0.0%, W8A8 −0.2%, W4-g −1.9%. — [same](https://arxiv.org/html/2407.03211v2)
- Aya 23, Arabic: Belebele 35B W8 −2.0% / **W4 −6.5%**; 8B W8 −1.9% / **W4 −5.6%**. Okapi mMMLU 35B W4 −3.1%, 8B W4 −2.7%. FLORES en→ar 35B W4 −1.7%, 8B W4 −2.5%. — [same](https://arxiv.org/html/2407.03211v2)
- The paper notes W4 "benefits … Arabic on cross-lingual language confusion" (the effect goes the other way). — [same](https://arxiv.org/html/2407.03211v2)
- Note: Marchisio's "W8A8" is INT8 weights and activations, not FP8.

**"The Multilingual Quantization Tax" (Soualhi, single independent author, arXiv 2608.09941, 21 Jun 2026 [PP]):**
- Setup: Gemma 4 E2B-it / E4B-it and Qwen 3.5 2B / 4B. bitsandbytes **NF4** (calibration-free) vs bf16. Served through **vLLM v0.20.1** with lm-evaluation-harness v0.4.12. Thinking disabled. Eight languages. MMLU Pro X Lite (10-choice) and Global PIQA. — [arXiv 2608.09941](https://arxiv.org/pdf/2608.09941)
- MMLU Pro X Lite tax (absolute points), **Arabic vs English**: Gemma 4 E2B 0.7 vs 4.9; **Gemma 4 E4B 11.4 vs 4.3** (Arabic 48.6→37.2; English 65.5→61.2); Qwen 3.5 2B 7.5 vs 5.4; Qwen 3.5 4B 2.7 vs −0.2. Arabic was worse than English in 3 of 4 models and better in 1. — [same](https://arxiv.org/pdf/2608.09941)
- The author's interpretation is that fragility is "not a uniform penalty for non-Latin scripts, but a direct consequence of each architecture's distinct tokenizer vocabulary allocation and pre-training mixture." On native Global PIQA, Gemma's Arabic drop was only 1.0%. — [same](https://arxiv.org/pdf/2608.09941)
- Aggregate tax: Gemma 4.56% vs Qwen 5.30%. 2B models 5.76% vs 4B 4.10% (p = 0.036, paired t-test, N = 224 subtasks). — [same](https://arxiv.org/pdf/2608.09941)

**"Language-Conditional Dequantization" (Thomas, single author, Prathama International, arXiv 2608.11786, 12 Aug 2026 [PP]):**
- Setup: INT3 GPTQ (W3A16, g128) calibrated on 128 **English-only** C4 samples. Qwen2.5-3B and Llama-3.2-3B. INT4, INT8, FP8, AWQ, GGUF and FP4 were **not tested**. — [arXiv 2608.11786](https://arxiv.org/html/2608.11786)
- INT3/FP16 perplexity ratio: **Arabic 4.37× vs English 1.35×** (Qwen2.5-3B), the worst of 9 languages. Llama-3.2-3B: Arabic 3.65× vs English 1.39×. Arabic PPL rose from 7.99 to 34.91 (Qwen). — [same](https://arxiv.org/html/2608.11786)
- GlobalMMLU accuracy, FP16→INT3. Qwen: English 64.7→41.8 (−22.9), Arabic 48.7→28.0 (−20.7). Llama: English 55.5→39.9 (−15.6), Arabic 39.9→28.5 (−11.4). In absolute points Arabic lost *less* than English. The paper calls this a "perplexity–accuracy disconnect." — [same](https://arxiv.org/html/2608.11786)
- Stated cause: calibration–distribution mismatch, with the worst per-layer error in o_proj/down_proj. A per-language correction recovers 78.8% (Qwen) / 80.1% (Llama) of the Arabic perplexity gap but only 17–28% of the GlobalMMLU gap. — [same](https://arxiv.org/html/2608.11786)

**Arabic legal compression study (Biswas, Mikros [HBKU], Zaghouani [NU-Q], arXiv 2611.07988, 5 Nov 2026 [PP]):**
- Models: FANAR-9B, JAIS-8B, Qwen2.5-7B-Instruct, after CPT→SFT on Arabic legal data. bitsandbytes INT8, INT4-NF4 and INT4-FP4. ArabLegalEval MCQ (no context). — [arXiv 2611.07988](https://arxiv.org/html/2611.07988)
- BF16 / INT8 / NF4 / FP4 accuracy: FANAR 79.2 / 79.4 / 79.4 / 79.2; JAIS 75.8 / 75.8 / 77.4 / 74.2; **Qwen2.5-7B 79.8 / 77.8 / 77.8 / 76.6**. Overall range −3.2 to +1.6 points. With-context accuracy stayed at 97.4–99.2%. **No English comparison was run.** — [same](https://arxiv.org/html/2611.07988)
- Distillation hurts much more than quantization. Qwen2.5-7B teacher 78.2 → 3B student 66.6, 1.5B 63.2, 0.5B 36.4. JAIS teacher 76.4 → 590M 47.6. — [same](https://arxiv.org/html/2611.07988)

**Alshehhi, Sharshar, Guizani (MBZUAI, arXiv 2507.19699, 25 Jul 2025 [PP]) — older models:**
- Covers BLOOMZ, AceGPT, Jais-13B, LLaMA-2, XGLM and AraGPT2. "Reducing to 8-bit—and in most cases 4-bit—precision leads to a drop of less than 2% points in accuracy" on ArabicMMLU. Pruning to 40% sparsity costs AceGPT-13B about 8–11 points. — [arXiv 2507.19699](https://arxiv.org/pdf/2507.19699)
- Caveat: many baselines sit near chance (e.g., LLaMA-2-7B at 27.2% EnglishMMLU and 31.3% ArabicMMLU). In one notable case, **English** fell harder than Arabic: AceGPT-7B EnglishMMLU 36.72→23.53 at 4-bit vs ArabicMMLU 34.22→32.93. Weak evidence either way. — [same](https://arxiv.org/pdf/2507.19699)

**Vendor accuracy-recovery data (English-centric) [VB]:**
- Red Hat reports FP8/INT8 DeepSeek-R1-Distill models at "near-perfect" recovery and INT4 at 97%+ for ≥7B (1.5B ~94%). NVFP4 reaches ~99% recovery for 70B–235B and ~95–98% for 7B–14B. Long context: INT W4A16 at 128K drops to 85% (8B) / 88% (70B) recovery. **No multilingual or Arabic breakdown was found in these posts.** — [Red Hat DeepSeek-R1 quantized](https://developers.redhat.com/articles/2025/03/03/deployment-ready-reasoning-quantized-deepseek-r1-models); [Red Hat NVFP4](https://developers.redhat.com/articles/2026/02/04/accelerating-large-language-models-nvfp4-quantization); [Red Hat long-context](https://developers.redhat.com/articles/2024/02/03/how-well-do-quantized-models-handle-long-context-tasks); [Red Hat 500K evals (2024)](https://developers.redhat.com/articles/2024/10/17/we-ran-over-half-million-evaluations-quantized-llms) [SN for the numbers]
- Counter-evidence supplied in the brief (OpenRouter: quantization alone had little effect on tool calling; flex.ai: fp4 zero degradation over 2,100 tool calls; Artificial Analysis: 24/103 endpoints statistically below reference on English tasks) was **not re-verified** in this session.

**Confounded cross-lingual evidence:**
- A 2026 cross-lingual medical evaluation found Arabic accuracy "consistently lower" than English across nearly all models. However, its 70B models ran in 4-bit NF4, which confounds quantization with base-model language gaps. — [arXiv 2602.05374](https://arxiv.org/pdf/2602.05374) [SN]

### Inferences
- **FP8:** No direct Arabic evidence exists. The closest proxy is 8-bit INT8 (Marchisio W8/W8A8: Arabic 0 to −2.2% on mMMLU at 103B; Aya Belebele W8 about −2%). Arabic MMLU-style evals have small effective sample sizes, so an FP8 Arabic-specific gap, if any, is likely ≤1–2 points and hard to detect without large paired item sets. "FP8 preserves Arabic" is the reasonable *prior*, but it is **not demonstrated** for current models (Qwen3.5/3.6, Llama 4, Gemma 4, gpt-oss, DeepSeek V3/V4).
- **≤4-bit:** The evidence supports "non-Latin and lower-resource languages are *more variable* under ≤4-bit," not "Arabic always loses more." Model-specific blow-ups (Gemma 4 E4B: Arabic tax 2.65× English's) sit alongside cases where Arabic loses less (Gemma 4 E2B). The variance across model and method combinations is itself the product argument: a buyer cannot predict Arabic behaviour from English evals, so per-deployment testing has value. The flip side is that the effect is not a universal law the founder can cite.
- **Perplexity vs accuracy:** Arabic baselines often sit close to the random-chance floor on MCQ (e.g., Arabic GlobalMMLU INT3 ≈ 28% on a 25% floor). Absolute-accuracy drops are therefore compressed for Arabic, which can *hide* harm. Divergence and perplexity metrics show the gap more clearly (see Q6).
- **Arabic-centric models looked more robust** in the one study that compared them (FANAR/JAIS ±0–1.6 points vs Qwen2.5-7B −2.0 to −3.2 under bitsandbytes). This rests on a single study with unknown item counts. It is a hypothesis, not a finding.
- **Calibration language** matters a lot at 2–3 bits (LCD paper; Marie & Fujita +3.1 COMET at 2-bit) and little at 4-bit (≤0.2 COMET for Q4_K_M, per Marie & Fujita on Bengali). AWQ/GPTQ checkpoints on Hugging Face are typically calibrated on English data, so Arabic risk concentrates in low-bit community quants and English-calibrated GPTQ/AWQ.

### Gaps
- No paper found measuring **FP8 (E4M3) W8A8 or FP8 KV-cache** vs BF16 on Arabic for 2025–2026 models.
- No Arabic-specific data found for **NVFP4, MXFP4 (gpt-oss native), AWQ, or GGUF Q4_K_M** on current models. NVFP4 vendor data is English-only.
- No per-language results found for Llama 4, DeepSeek V3/R1/V4, gpt-oss, ALLaM or Falcon-H1-Arabic under quantization. Red Hat/Neural Magic multilingual evals were not located (the search budget ran out before a targeted search of model cards).
- Item counts and confidence intervals for Arabic in the 2026 preprints are mostly not reported, so several 2–3 point differences may be noise.

---

## Q2. Dialects and Arabic–English code-switching: does compression hurt dialectal Arabic or code-switched text more than MSA?

### Takeaway
**No study was found that isolates the quantization × dialect (or × code-switching) interaction on modern models.** The few data points are older or narrow, and they show small 4–5-bit losses (≈1%). There is good evidence that *full-precision* models are already much weaker on dialects than MSA. That makes "compression widens the dialect gap" plausible but **untested**, and it is the most open territory in the field.

### Cited Findings
- ArzEn-LLM (Egyptian Arabic–English code-switched translation/ASR, 2024 [published in Procedia CS; older]): Llama 3 quantized bf16→Q5 lost about 1.2% (English output) and 1% (Arabic output), with a 5.6 GB footprint. — [arXiv 2406.18120](https://arxiv.org/pdf/2406.18120); [ScienceDirect](https://www.sciencedirect.com/science/article/pii/S1877050924029855/pdf?md5=2b159fc1d8ffa3a44ed6e3e0b24c129c&pid=1-s2.0-S1877050924029855-main.pdf) [SN]
- Dialectal Arabic→MSA MT (2025): 4-bit quantization cut memory by 60% with "less than 1% performance loss." — [arXiv 2507.20301](https://arxiv.org/html/2507.20301v2) [SN]
- Alshehhi et al. (2025) state that their compression evaluation covered only MSA and academic text and "did not address dialectal differences or code-switching." — [arXiv 2507.19699](https://arxiv.org/pdf/2507.19699) [SN]
- ArabCulture-Dialogue (MBZUAI et al., arXiv 2605.00119, May 2026 [PP]) covers 13 dialects, 26 native annotators, and models including GPT-5, ALLaM-7B, Qwen3-8B, Gemma-2-9B and Hala-9B. It finds "consistent degradation in performance on dialectal dialogues compared to MSA," with smaller open models weakest. Some multilingual models produce valid MSA but fail to produce dialect at all (low ALDi). — [arXiv 2605.00119](https://arxiv.org/pdf/2605.00119)
- In the same paper, the GlotLID language-ID tool scored **0 accuracy on Gulf prompts** "even when the continuation is clearly colloquial and regionally plausible." Off-the-shelf language ID is not a usable dialect-adherence metric. — [arXiv 2605.00119](https://arxiv.org/pdf/2605.00119)
- A 2025 survey of code-switched Arabic NLP exists (state of the field). It was not read in full. — [arXiv 2501.13419](https://arxiv.org/pdf/2501.13419) [SN]
- The Multilingual Quantization Tax paper hypothesises that quantization "disrupts the outlier-dependent cross-lingual routing required to translate queries into English-centric reasoning cores." This is offered as a mechanism, not demonstrated for dialects. — [arXiv 2608.09941](https://arxiv.org/pdf/2608.09941)

### Inferences
- If the cross-lingual-routing hypothesis holds, dialects and Arabizi (Latin-script Arabic) are the most exposed: they are lower-resource than MSA and depend more on transfer. This is a testable prediction, not evidence.
- Measuring dialect *retention* under compression needs a dialectness metric (e.g., ALDi) plus native-speaker spot checks. GlotLID-style ID fails on Gulf.
- Code-switched prompts mix scripts and bidi runs, which also exercises the tokenizer, detokenizer and bidi failure modes in Q3/Q4. A product test set should include them even if model-level degradation turns out small.

### Gaps
- No 2025–2026 study found measuring Egyptian/Gulf/Levantine/Maghrebi vs MSA deltas under FP8/INT4/NVFP4 on current models.
- No study found on Arabizi or Arabic–English code-switching under quantization beyond ArzEn-LLM (2024, Q5, a single model).
- Levantine and Maghrebi had no compression-specific results at all.

---

## Q3. Tokenizer effects: Arabic fertility, and whether it amplifies quantization error, cost or long-context failures; diacritics, numerals, RTL/bidi, JSON escaping and Unicode normalization

### Takeaway
Arabic fertility on mainstream tokenizers is about **2.1–2.5 tokens/word**, vs about 1.2–1.9 for Arabic-specialised tokenizers. That means a real cost and context penalty of roughly 1.3–2× vs Arabic-optimised vocabularies (and more vs English). The claim that higher fertility *amplifies quantization error* is a **hypothesis** cited by the 2026 preprints, not a demonstrated mechanism. The most concrete, current tokenizer failure is a **serving-configuration bug**: Qwen3.5+ served with the wrong pre-tokenizer regex splits Unicode combining marks, which is the class Arabic harakat belong to.

### Cited Findings
- Community Arabic tokenizer leaderboard (Hugging Face, older model versions), fertility: Jais-13B ≈1.67, GPT-4o ≈2.12, Gemma (2B) ≈2.20, Llama 3 8B ≈2.37, Qwen1.5-7B ≈2.44, AceGPT-13B ≈5.46. — [HF arabic-tokenizers-leaderboard](https://huggingface.co/spaces/MohamedRashad/arabic-tokenizers-leaderboard/blame/dad693f766beb44c997f1d4131356c3ca07011c3/arabic_tokenizers_leaderboard.jsonl) [SN]
- AraToken (Dec 2025 [PP]): an Arabic-optimised tokenizer extension for **Qwen3** reaches 1.199 tokens/word, an 18% gain over its unnormalised baseline. Normalization (alef variants, diacritics) is part of the pipeline. — [arXiv 2512.18399](https://arxiv.org/html/2512.18399v1) [SN]
- R-BPE reduced Arabic subword fertility by an average of 24.4% across Llama 3.1 8B, Command R 35B and Qwen3 8B. — [ACL SRW 2026](https://aclanthology.org/2026.acl-srw.18.pdf) [SN; aclanthology not fetchable from this session]
- The Multilingual Quantization Tax paper attributes Qwen's Cyrillic collapse to subword over-fragmentation "compounding precision loss across artificially lengthened token sequences." It also states that sequence truncation was not a factor. This is an **explanatory hypothesis** from the paper, not an ablation. — [arXiv 2608.09941](https://arxiv.org/pdf/2608.09941)
- **vLLM #71520 (closed 3 Dec 2026) [GH]:** In the NVIDIA vLLM 26.09 container (vLLM 0.29.0, transformers 5.16.1), Qwen3.5/3.6/3.8 checkpoints declare `Qwen2Tokenizer`. That class applies Qwen2's `\p{L}+` regex instead of Qwen3.5's `[\p{L}\p{M}]+`, so **combining marks are split off and generations drop vowel/tone marks**.
  - Thai repro: one sentence tokenized to 29 vs 18 tokens; a full chat prompt to 633 tokens in vLLM vs 371 in llama.cpp.
  - Broken outputs: 11–16 of 40 per prompt set under vLLM, vs 0/160 in llama.cpp and 0/160 with a corrected tokenizer. This held for both BF16 and NVFP4.
  - The title names Arabic, but the body shows only Thai.
  - Closed as "not a vLLM bug": transformers ≥5.18 (NGC 26.11) fixes it, and older images need a `--tokenizer` override. — [vllm#71520](https://github.com/vllm-project/vllm/issues/71520)
- llama.cpp #27783 (open, Aug 2026) [GH, title only]: SIGSEGV in `unicode_regex_split_stl`. The o200k/GPT-4o pre-tokenizer regex recurses once per character, so a ~26,000-character unbroken run of one character class crashes the server. — [llama.cpp#27783](https://github.com/ggml-org/llama.cpp/issues/27783)
- llama.cpp #30894 (closed Oct 2026) [GH, title only]: Nemotron 3/3.5 GGUFs were tagged "pixtral" and got the wrong pre-tokenizer. — [llama.cpp#30894](https://github.com/ggml-org/llama.cpp/issues/30894)
- llama.cpp #21362 (closed Apr 2026) [GH, title only]: "webui doesn't support RTL text." — [llama.cpp#21362](https://github.com/ggml-org/llama.cpp/issues/21362)
- llama.cpp detokenizer history: commit #8039 made UTF-8 detokenization substitute U+FFFD for invalid bytes, and #11729 made the BPE tokenizer tolerate invalid UTF-8 input. A llama-cpp-python round-trip bug for multi-byte characters split across tokens has also been reported (CJK test case). — [llama.cpp #8039 mirror](https://cdn04132025.gitlink.org.cn/replica/llama.cpp/commit/213701b51a17175d0d326b566efc03f30ec7fbe6); [HF discussion](https://huggingface.co/bartowski/Meta-Llama-3-8B-Instruct-GGUF/discussions/9) [SN]

### Inferences
- Arabic harakat (fatha, damma, kasra, shadda, sukun, tanwin) are Unicode combining marks (general category Mn). This is general Unicode knowledge, not from a fetched source. Any serving stack whose pre-tokenizer uses `\p{L}+` without `\p{M}` will fragment *diacritized* Arabic (Quran, education, children's content, poetry, legal text) the way #71520 fragments Thai. **Diacritized Arabic is therefore a high-value conformance probe**, even though no Arabic-specific repro was found.
- Fertility affects **cost and latency** directly: per-token pricing and a slower effective words-per-second. A serving misconfiguration that inflates token counts (633 vs 371 in #71520) silently raises an Arabic customer's bill. That is a measurable, money-denominated finding a product could report.
- **Not verified here (general engineering knowledge):** default JSON serializers often escape non-ASCII as `\uXXXX`, which can multiply token counts in tool-call arguments and change what the model sees. Arabic-Indic digits (٠–٩) vs Western digits, tatweel (U+0640), and bidi controls (U+200F, U+202B…) are further edge cases. Treat these as test cases to try, not established failure modes.

### Gaps
- No study found directly testing whether higher Arabic fertility increases *quantization* error per word, or long-context failure under FP8 KV cache. The search budget ran out before a KV-cache-specific search.
- No source found on Arabic-specific JSON/tool-call escaping bugs, Unicode normalization (NFC/NFKC) differences across providers, or Arabic numeral handling in serving stacks.
- Current fertility numbers for Qwen3.5/3.6, Llama 4, Gemma 4, gpt-oss (o200k) and DeepSeek V3/V4 were not found in a single comparable table.

---

## Q4. Serving-stack bugs specific to non-English text (vLLM, SGLang, TGI, llama.cpp, TensorRT-LLM), speculative decoding and KV-cache effects

### Takeaway
There is **strong evidence that a class of serving bugs shows up mainly or only on non-Latin, multi-byte or combining-mark scripts**, and that English evals cannot see them. These include bad tokenizer class/regex selection, quantized-kernel scaling errors that surface as invalid UTF-8, streaming-detokenizer leaks and U+FFFD artifacts. However, **few documented cases name Arabic**. Most repros use Thai, Korean, CJK or emoji. Separately, speculative decoding is consistently *less effective* for non-English text. That is a latency and cost disparity, not a quality loss.

### Cited Findings
- GitHub REST issue search for "Arabic" (3 Dec 2026): vLLM 15 hits, llama.cpp 10, SGLang 2, TensorRT-LLM 2, TGI 1. Most are model-support requests or ASR, not Arabic output-quality bugs. — [GitHub search via API; e.g., vllm#71520](https://github.com/vllm-project/vllm/issues/71520)
- **vLLM #54150 (open/stale, Aug 2026) [GH]:** GLM-5.3-Flash served as **ModelOpt NVFP4** on SM120 (RTX PRO 6000 Blackwell; also reproduced on GB10 DGX Spark) emits **invalid UTF-8 byte tokens**: HTTP 200, normal throughput, nothing in the logs.
  - U+FFFD count over 6 Korean runs: 86 / 62 / 94 across three ModelOpt checkpoints vs **0 for the RedHatAI compressed-tensors NVFP4** of the same model.
  - Root cause: the fused-MoE marlin repack used only the gate (w1) global scale for the fused [gate; up] GEMM. 69.1% of expert pairs had mismatched scales (up-proj relative L2 error 0.2549 vs 0.0929 correct).
  - After a community patch, a 46-pass battery including Japanese, Chinese, **Arabic** and Tamil was clean. Arabic was not reported as affected before the fix.
  - Side finding: the flashinfer_cutlass/cutlass MoE backends collapsed into repeated tokens on SM120. — [vllm#54150](https://github.com/vllm-project/vllm/issues/54150)
- **vLLM #48853 (open, Jul 2026) [GH]:** `FastIncrementalDetokenizer` re-emits the **entire prompt text** in the first streamed delta when the prompt's token IDs end in an incomplete UTF-8 sequence.
  - Affects every release since #34217 (Feb 2026) and was reproduced on 0.29.0.
  - Named triggers: Thai, Burmese, CJK on English-centric vocabularies, and emoji. A trailing U+FFFD has also been seen with gpt-oss's o200k vocabulary. Arabic is not mentioned.
  - Fix PR #48854 is open. — [vllm#48853](https://github.com/vllm-project/vllm/issues/48853)
- **vLLM #71520** (wrong Qwen3.5+ pre-tokenizer in the NVIDIA container; combining marks dropped; Arabic in title): see Q3. — [vllm#71520](https://github.com/vllm-project/vllm/issues/71520)
- Other vLLM issues seen by title only [GH, bodies not read]:
  - #63667 (open, Oct 2026): incremental detokenization goes quadratic on malformed UTF-8 output and stalls the API server.
  - #63250 (open, Oct 2026): DeepSeek-V4.1-Flash returns U+FFFD for a 12-token prompt (v0.31/0.32, TP8+EP, 8×H20).
  - #67755 (closed, Nov 2026): Tekken Mistral tokenizers garble emoji and other multi-byte characters when special tokens are kept.
  - #59738 (open, Oct 2026): deepseek_r1 streaming reasoning deltas are not detokenized (byte-level BPE glyphs).
  - #54739 (open, Sep 2026): Qwen3.8-Flash-Next corrupts Thai orthography under vLLM but not llama.cpp.
  - #45704 (closed, Jun 2026): SimpleCPUOffloadConnector corrupts restored KV under load, causing garbled output.
  - [vllm#63667](https://github.com/vllm-project/vllm/issues/63667); [vllm#63250](https://github.com/vllm-project/vllm/issues/63250); [vllm#67755](https://github.com/vllm-project/vllm/issues/67755); [vllm#59738](https://github.com/vllm-project/vllm/issues/59738); [vllm#54739](https://github.com/vllm-project/vllm/issues/54739); [vllm#45704](https://github.com/vllm-project/vllm/issues/45704)
- SGLang #33397 (closed, Aug 2026) [GH, title only; matched an "Arabic" search]: DeepSeek-V4-Flash-0731 on 2×H200 showed progressive output corruption under concurrency (dsv4 + DP attention). — [sglang#33397](https://github.com/sgl-project/sglang/issues/33397)
- **TGI #1235 (2023, older) [GH]:** With an Arabic prompt and `max_new_tokens=256`, `/generate` returned `"generated_text": ""` because the final token ended mid-UTF-8 character. Setting 255 or 257 avoided it. The issue was closed "not planned" in Feb 2024, and the TGI repo was archived on 21 Mar 2026. — [TGI#1235](https://github.com/huggingface/text-generation-inference/issues/1235)
- NVIDIA forums [user reports]:
  - FP8 models on the official vLLM 25.09 container "consistently" produced garbled output while BF16 did not. — [NVIDIA forum](https://forums.developer.nvidia.com/t/fp8-series-models-hosting-with-the-official-2509-vllm-consistently-produces-garbled-output/351272)
  - Random CJK characters were spliced into English output at temperature > 0 with DeepSeek-V4-Flash, TP=2, on GB10. — [NVIDIA forum](https://forums.developer.nvidia.com/t/degenerate-logits-at-temperature-0-random-cjk-characters-spliced-into-english-output-vllm-deepseek-v4-flash-tp-2/384863)
  - Occasional mojibake with Qwen2.5-VL-72B on H20-3e. — [vLLM forum](https://discuss.vllm.ai/t/vllm-on-new-h20-3e-nvidia-has-occasional-abnormal-character-like-using-qwen-2-5-vl-72b/831)
- **Speculative decoding:**
  - Paudel et al. (Univ. Colorado, arXiv 2605.30580, May 2026 [PP]) used a Qwen3.5-9B verifier with a 0.8B drafter. Across 11 low-resource languages, baseline acceptance averaged **0.40** with **1.02×** speedup. Task-distilled drafters reached 0.60 / 1.28×. **Arabic was not tested.** — [arXiv 2605.30580](https://arxiv.org/html/2605.30580v1)
  - ADASPEC reports that EAGLE-2 and FR-Spec performance "drops significantly in non-English languages." — [ACL 2026 long.285](https://aclanthology.org/2026.acl-long.285.pdf) [SN]
  - "The Disparate Impacts of Speculative Decoding" finds that speedups diminish for under-fit, underrepresented tasks. — [arXiv 2510.02128](https://arxiv.org/html/2510.02128v1) [SN]

### Inferences
- **Multi-byte scripts act as a canary.** In byte-level BPE, a corrupted logit distribution in Korean, CJK or Arabic often yields *invalid UTF-8* (U+FFFD), which is cheaply detectable. The same corruption in English yields plausible-but-wrong words. An Arabic conformance suite would catch some kernel and scale bugs (as in #54150) before English quality evals do. That is a concrete, defensible product capability.
- The #54150 pattern ("same model, same nominal format, NVFP4, different checkpoint toolchain or GPU arch → different output integrity") shows that **format labels like 'FP8' or 'NVFP4' do not certify output fidelity**. The checkpoint producer, kernel backend and hardware all matter. This supports endpoint-level testing over format-level assurances.
- Most of these bugs are **not Arabic-specific**. They are script- and byte-level, and Arabic is rarely named. An honest pitch is "non-English / non-Latin integrity testing, with Arabic depth," not "Arabic is uniquely broken."
- Speculative decoding (theoretically lossless) means Arabic users likely get **less latency benefit** from providers' spec-decoding configs. That is a measurable SLA and cost disparity, not a quality one.

### Gaps
- No GitHub issue found with a confirmed, reproduced **Arabic-specific** output-quality bug in 2025–2026 vLLM, SGLang, TensorRT-LLM or llama.cpp. TGI #1235 is from 2023.
- Bodies of several issues were not read (titles only, as noted above).
- No evidence found on **FP8 KV-cache quantization effects on long Arabic contexts**. The search budget ran out before a targeted search.
- No published per-language speculative-decoding acceptance numbers for Arabic were found.
- Provider-side configurations (Fireworks, Together, Baseten, Groq, Cerebras) were not researched in this session. Their blogs were not fetched.

---

## Q5. Does LLM-as-judge work reliably for Arabic, or is human evaluation needed?

### Takeaway
Frontier-model judges (GPT-4o/GPT-5 class) show **moderate-to-good aggregate agreement** with humans on Arabic and dialects: MAD under 1 point on 1–5 scales, Pearson ~0.76 in one dataset. Reliability **varies by dialect, dimension and output quality**, and it is worst on *poorer* outputs, which are exactly the regime a degradation detector must judge. Marchisio's evidence that LLM judges and humans disagree on the *size* of quantization harm comes from non-Arabic languages. A credible product needs a native-speaker-calibrated judge, with periodic human audits, rather than judge-only scoring.

### Cited Findings
- ArabCulture-Dialogue (arXiv 2605.00119 [PP]): GPT-5 as judge vs human ratings on Moroccan, Egyptian, Lebanese and Emirati samples gives "MAD values remain mostly below 1" (adequacy/fluency, 1–5 scale). MAD was low for GPT-5 and ALLaM-7B outputs but "a bit higher for Qwen3-8B which generates worse translations." The authors conclude judges are "generally useful, yet, further investigations are needed to assess their reliability." — [arXiv 2605.00119](https://arxiv.org/pdf/2605.00119)
- Palm dataset (arXiv 2503.00151, 2025): human inter-rater ICC 0.67, and LLM-judge correctness vs human Pearson **0.76**. — [arXiv 2503.00151](https://arxiv.org/pdf/2503.00151) [SN]
- An AACL 2026 paper compared human annotators with six judges (five open-weight plus GPT-4.1) on Arabic, Bengali and Spanish. It reports that reliability varies by language and dimension and that prior work usually reports only task-level agreement. — [AACL 2026 long.249](https://aclanthology.org/2026.aacl-long.249.pdf) [SN; full text not reachable]
- A review of LLM-as-judge in multilingual and low-resource settings (arXiv 2607.02235, 2026) found Arabic evaluations where "no Arabic judgment is compared against a human or gold reference." — [arXiv 2607.02235](https://arxiv.org/pdf/2607.02235) [SN]
- A Tunisian Arabic benchmark chose GPT-4o as judge because of its high correlation with human ratings on dialect adherence. — [EMNLP 2025 main.1756](https://aclanthology.org/anthology-files/pdf/emnlp/2025.emnlp-main.1756.pdf) [SN]
- Marchisio et al. (2024) found automatic metrics "severely underestimate damage from quantization." The LLM and RM judges agreed W4/W4-g severely harmed the internal set, but results on Dolly were "less clear-cut." **No Arabic was included in these judge or human evals.** — [arXiv 2407.03211v2](https://arxiv.org/html/2407.03211v2)
- Language-ID tools are unreliable for dialect: GlotLID scored 0 on Gulf. — [arXiv 2605.00119](https://arxiv.org/pdf/2605.00119)

### Inferences
- For *paired* comparisons (quantized vs reference output on the same prompt), a pairwise-preference judge is likely more reliable than absolute 1–5 scoring. This is a standard practice, not verified for Arabic in the sources here.
- The cost model should assume a **human calibration set per dialect** (a few hundred double-annotated items), refreshed as judge models change. Judge-only reports would be easy for a skeptical buyer to dismiss.
- Distribution-level metrics (KL/JSD, flip rate; see Q6) need **no judge at all**. A product can lead with judge-free fidelity metrics and use judges and humans only to translate divergence into "user-visible harm."

### Gaps
- No study found measuring LLM-judge vs human agreement **specifically on quantized-vs-reference Arabic output pairs**, which is the product's core use case.
- No per-dialect kappa or Spearman numbers were extracted for Gulf, Levantine or Maghrebi beyond the MAD summary.

---

## Q6. What would a credible measurement methodology look like, and are there existing open-source multilingual endpoint-conformance tools?

### Takeaway
2026 work converges on three points. First, **top-1 accuracy is insufficient**. Second, divergence from the reference distribution (JSD/TVD/KL over the full vocabulary), **prediction-flip rate / correctness agreement**, and paired significance tests (McNemar) catch fidelity loss that accuracy hides. Third, perplexity can exaggerate cross-language gaps relative to task accuracy, so you need both. No dedicated open-source *multilingual endpoint-conformance* tool was found in this session. lm-evaluation-harness (with a vLLM backend) is the de facto harness.

### Cited Findings
- **"Accuracy is Not Enough" (Qamar et al., Fraunhofer IAIS / Bonn / Manitoba / UCF / Virginia Tech, arXiv 2609.07664v2, Sep 2026 [PP]):**
  - Computes Jensen-Shannon divergence and Total Variation Distance between full-vocabulary next-token distributions of BF16 vs quantized models. 120-run matrix, 5 base models, llama.cpp BF16 → Q8_0/Q6_K/Q4_K/Q4_0/Q2_K.
  - Example: Teuken-7B Q4_0 on PIQA lost only 0.2 points (68.9→68.7) yet showed **4.84% prediction flips and TVD 0.560**.
  - Llama-3.1-8B on MMLU: **Q4_K TVD 0.055 vs Q4_0 0.221** at similar accuracy.
  - Limitations: English-only, base models, llama.cpp only. AWQ, GPTQ and SmoothQuant were not compared. — [arXiv 2609.07664](https://arxiv.org/pdf/2609.07664)
- **"The Illusion of Equivalency" (Rababah et al., arXiv 2607.08734, Jul/Aug 2026 [PP]):** proposes "Correctness Agreement," i.e., how often base and quantized models are correct on the *same* inputs. Behaviour shifts even when accuracy and perplexity look similar, with a breakpoint at low bit-widths, and q/k projections are more sensitive than v/o. Multilingual coverage is not stated on the abstract page. — [arXiv 2607.08734](https://arxiv.org/abs/2607.08734)
- Prior work cited by Qamar et al. uses **flip rate + KL divergence** and **McNemar's test** for quantization degradation (Dutta et al. 2024; Rababah et al.). — [arXiv 2609.07664](https://arxiv.org/pdf/2609.07664)
- The LCD paper shows a **perplexity–accuracy disconnect** for Arabic: a 3.2× worse perplexity ratio than English, but no larger absolute MMLU drop. — [arXiv 2608.11786](https://arxiv.org/html/2608.11786)
- The Multilingual Quantization Tax paper used standard-error bounds (|Δ| < √(SE²base + SE²quant)) to show that apparent post-quantization "gains" are noise, and paired t-tests across 224 subtasks. — [arXiv 2608.09941](https://arxiv.org/pdf/2608.09941)
- The Multilingual Quantization Tax paper ran its evals through lm-evaluation-harness v0.4.12 with a vLLM v0.20.1 backend and native chat templates. — [arXiv 2608.09941](https://arxiv.org/pdf/2608.09941)
- The `inference-perf` benchmark project merged changes so random prompts don't end in a partial UTF-8 character, a workaround for the vLLM #48853 class of bug. — [vllm#48853](https://github.com/vllm-project/vllm/issues/48853)
- vLLM #54150 shows a cheap, judge-free integrity metric: U+FFFD count per N tokens on non-Latin prompts (86 vs 0 across 6 runs). — [vllm#54150](https://github.com/vllm-project/vllm/issues/54150)

### Inferences
**A credible 3-tier methodology:**
1. **Integrity / conformance (deterministic, cheap):**
   - Tokenizer round-trip and token-count parity vs the reference tokenizer, on diacritized Arabic, Arabic-Indic digits, bidi and ZWNJ, tatweel and code-switched text. This catches #71520-type bugs.
   - U+FFFD rate.
   - Streamed-vs-non-streamed output equality at temperature 0.
   - Chat-template diff.
   - Tool-call JSON validity with Arabic arguments.
2. **Distributional fidelity (judge-free):**
   - Per-token KL/JSD/TVD vs a BF16 reference on **parallel Arabic/English prompt sets** (same content in both languages, so the Arabic–English *difference-in-differences* is the headline number).
   - Top-1 agreement / flip rate, and greedy-generation exact-match length until first divergence.
   - Third-party APIs typically expose only top-k logprobs, not full-vocabulary distributions (an assumption, unverified here), so the KL would be a truncated approximation.
3. **Task and user-visible quality:**
   - Paired accuracy on Arabic benchmarks with McNemar tests and bootstrap CIs.
   - Pairwise LLM-judge with a per-dialect human calibration subset.

**Rough sample-size arithmetic (my own estimate, not from a source):**
- With ~6% discordant pairs, the SE of a paired accuracy difference is ≈ √(0.06/n). At n = 1,000 items that is ≈0.8 points (95% CI ≈ ±1.5 points).
- The Arabic-minus-English difference-in-differences then has SE ≈ 1.1 points, so ~1,000–2,000 parallel items per language per configuration are needed to resolve ~2–3 point Arabic-specific effects.
- This is far larger than most Arabic slices used in the papers above. That is likely why their 1–3 point Arabic deltas are ambiguous.

### Gaps
- No open-source **multilingual endpoint-conformance** tool was found (the search budget ran out before a dedicated search). From background knowledge, not verified this session: llama.cpp's perplexity tool supports KL-divergence vs a base model, and some model vendors have published provider-verification tools for tool-calling. Both should be checked before claiming a white space.
- Artificial Analysis's endpoint methodology (24/103 below reference, from the brief) was not re-checked for language coverage.

---

## Q7. Bottom line: strength of evidence for an Arabic-specific gap at (a) FP8, (b) INT8, (c) INT4 and below, (d) serving/config bugs; and open questions a 3-week experiment could resolve

### Takeaway
The evidence supports **"non-English, and especially non-Latin, output is less predictable under compression and serving, and English evals don't detect it."** It does **not** yet support **"current FP8 provider deployments measurably degrade Arabic more than English."** The founder's thesis is strongest on serving/configuration integrity and on ≤4-bit and community quants, and weakest at FP8. Because the question is unresolved at FP8, a 3-week experiment can close it cheaply.

### Cited Findings (summary ratings, each grounded in sources above)
- **(a) FP8 — Evidence: NONE / INSUFFICIENT.**
  - No Arabic FP8 study was found.
  - Nearest proxy (Marchisio W8A8 INT8, 2024): Arabic −1.3% vs −0.8% average (103B) and −2.2% on Arabic mMMLU.
  - Vendor FP8 recovery claims are English-only.
  - [Marchisio 2024](https://arxiv.org/html/2407.03211v2); [Red Hat](https://developers.redhat.com/articles/2025/03/03/deployment-ready-reasoning-quantized-deepseek-r1-models)
- **(b) INT8 — Evidence: WEAK, mostly against a meaningful gap.**
  - Marchisio W8: Arabic 0.0% / +0.3%.
  - Aya Belebele W8: −2.0% / −1.9% (a modest signal).
  - Arabic legal INT8: Qwen2.5-7B −2.0, FANAR +0.2, JAIS 0.0. No English baseline.
  - [Marchisio 2024](https://arxiv.org/html/2407.03211v2); [arXiv 2611.07988](https://arxiv.org/html/2611.07988)
- **(c) INT4 and below — Evidence: MODERATE that Arabic and non-Latin scripts are *more fragile on average and far more variable*. WEAK for a *consistent* Arabic-specific penalty in production 4-bit formats.**
  - NF4 tax: Arabic worse than English in 3 of 4 small models (e.g., Gemma 4 E4B 11.4 vs 4.3 points) but better in Gemma 4 E2B (0.7 vs 4.9).
  - Marchisio W4: Arabic mMMLU −5.5% (103B) and Belebele −5.6 to −6.5% (Aya), but aggregate W4 Arabic −1.0% vs −1.2% average.
  - INT3 English-calibrated GPTQ: Arabic perplexity degradation 2.6–3.2× English's, but no larger absolute accuracy loss.
  - No Arabic data found for NVFP4, MXFP4, AWQ or GGUF Q4_K_M on current models.
  - [arXiv 2608.09941](https://arxiv.org/pdf/2608.09941); [arXiv 2407.03211v2](https://arxiv.org/html/2407.03211v2); [arXiv 2608.11786](https://arxiv.org/html/2608.11786)
- **(d) Serving/config bugs — Evidence: STRONG that a non-Latin-specific failure class exists in current (2026) stacks and is invisible to English evals. WEAK on Arabic-specific incidence.**
  - Wrong pre-tokenizer dropping combining marks: 11–16/40 broken outputs in Thai, 1.7× prompt-token inflation, Arabic named in the title.
  - ModelOpt NVFP4 MoE scale bug producing invalid UTF-8 in Korean (86–94 U+FFFD vs 0).
  - Streaming detokenizer prompt leak.
  - Arabic-specific repros are rare (TGI 2023).
  - [vllm#71520](https://github.com/vllm-project/vllm/issues/71520); [vllm#54150](https://github.com/vllm-project/vllm/issues/54150); [vllm#48853](https://github.com/vllm-project/vllm/issues/48853); [TGI#1235](https://github.com/huggingface/text-generation-inference/issues/1235)
- **Distillation / small models — Evidence: STRONG that size reduction hurts Arabic a lot.** For example, Qwen2.5 Arabic legal MCQ falls 78.2 → 36.4 at 0.5B. No English comparison, so this is not proven Arabic-*specific*. — [arXiv 2611.07988](https://arxiv.org/html/2611.07988)
- **Speculative decoding — Evidence: MODERATE for a non-English *speed/cost* disparity** (acceptance 0.40, 1.02× speedup in low-resource languages). Arabic itself was untested. — [arXiv 2605.30580](https://arxiv.org/html/2605.30580v1)

### Inferences
**Evidence against the startup thesis, stated plainly:**
1. At FP8 and INT8 every Arabic number found is within about 2 points, and several are zero or positive.
2. Some studies show English degrading *as much as or more than* Arabic in absolute terms (LCD GlobalMMLU; Gemma 4 E2B; AceGPT-7B).
3. Most documented serving bugs are script-generic (Thai, Korean, CJK, emoji), not Arabic-specific.
4. The flashiest Arabic numbers come from settings production providers rarely use: INT3 English-calibrated GPTQ, bitsandbytes NF4, and 2–4B edge models.
5. Arabic-centric models (FANAR, JAIS) looked robust to 4-bit in the one study that compared them.

**Evidence for the thesis:**
1. Variance is high and model-specific, so English evals don't predict Arabic behaviour.
2. Distributional and flip metrics show hidden fidelity loss at "safe" accuracy.
3. Real 2026 serving and config bugs corrupt non-Latin text silently (HTTP 200, no logs).
4. Diacritized Arabic and dialects are untested territory.
5. Token inflation from misconfiguration is a direct cost harm.

**Positioning implication:** the defensible claim is "silent non-English integrity and fidelity failures exist and are detectable; we measure them for Arabic." The claim "Arabic is systematically degraded at FP8" is not defensible yet.

**Open questions a 3-week experiment could resolve:**
1. **FP8 vs BF16, Arabic vs English (difference-in-differences).** Use 3–4 current open models available both self-hosted and via providers (e.g., a Qwen3.5/3.6 MoE, a Llama 4 model, Gemma 4, gpt-oss with native MXFP4). Use ~1,000–2,000 parallel items per language. Report the KL/JSD/flip-rate gap and the paired-accuracy gap with McNemar and bootstrap CIs.
2. **Provider audit.** Take the same model across N third-party endpoints and the self-hosted BF16 reference. Is the share of endpoints statistically below reference higher for Arabic than for English (cf. the brief's Artificial Analysis 24/103 on English)?
3. **Format and toolchain spread.** Compare FP8 vs INT8 W8A8 vs AWQ/GPTQ INT4 vs NVFP4 (ModelOpt vs llm-compressor checkpoints) vs GGUF Q4_K_M on the same model, Arabic vs English. Does the checkpoint producer matter more than the format (per #54150)?
4. **Diacritized vs undiacritized MSA, and dialects** (Egyptian, Gulf, Levantine, Maghrebi via ALDi plus native spot checks), and **Arabic–English code-switching / Arabizi**. Does compression widen the dialect gap?
5. **Integrity probes.** Measure token-count parity vs the reference tokenizer, U+FFFD rate, streamed-vs-non-streamed equality, chat-template conformance, and Arabic in JSON tool-call arguments, across providers and engine versions (vLLM, SGLang, TensorRT-LLM, llama.cpp).
6. **Long context.** Run Arabic vs English 32K–128K retrieval/QA with FP8 KV cache on vs off.
7. **Judge calibration.** Collect 200–300 double-annotated (native speaker) quantized-vs-reference Arabic pairs per dialect group to measure LLM-judge agreement *on degraded outputs*. This sets the product's human-eval cost floor.
8. **Speculative decoding.** Measure Arabic vs English acceptance rate and tokens/sec on providers that enable it. This is a latency/cost SLA finding.

### Gaps
- None of the 2026 preprints relied on here appears to have been peer-reviewed yet. Two key ones (2608.09941, 2608.11786) are single-author.
- No independent replication of any Arabic-specific quantization result on 2026 production formats was found.
- Production provider configurations (which quantization, KV-cache dtype and spec-decoding settings each provider uses for each model) were not researched here.

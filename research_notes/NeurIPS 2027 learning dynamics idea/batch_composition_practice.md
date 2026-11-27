# Batch Composition and Data Ordering: What Practitioners Do, What It Changes in Learned Behavior, and Whether Higher-Order Co-occurrence Has Been Isolated (2023–2026)

*Method note: arxiv.org and alphaxiv.org were not reachable from this environment (DNS failure), so most findings come from search-engine extracts of abstracts, proceedings pages, HF/Qwen blogs and ACL Anthology pages. Numbers are the authors' own claims as reported in abstracts or snippets. I did not check them against full tables unless stated. Several 2026 items are single unreviewed preprints and are flagged as such.*

*Terminology used throughout:*
- **Additive loss:** L_batch = (1/B) Σ ℓ_i, with each ℓ_i depending only on example i (next-token CE without cross-document attention, SFT, DPO, plain classification). With an additive loss, batch composition affects learning only through the optimizer step: which gradients get averaged at the same parameter point, the noise structure, nonlinear optimizer transforms and normalization.
- **Coupled loss or forward pass:** the objective or the forward computation of example i depends on its batch- or context-mates. Examples are contrastive in-batch negatives, BatchNorm statistics, MoE load-balancing losses computed per micro-batch, token-count normalization across a batch, and packed sequences without cross-document masking.

---

## Q1. Practice: which batch- and sequence-construction choices practitioners actually make

### Takeaway
Frontier and open LLM pipelines treat composition mostly as an efficiency and hygiene problem. The main choices are: pack documents into fixed-length sequences (increasingly with intra-document attention masks); set domain mixtures as marginal sampling proportions (DoReMi, RegMix, Aioli); bucket by length for efficiency or as a curriculum; and shuffle globally. Two families of methods deliberately control within-batch or within-context composition, and both report capability changes:
- grouping related documents into one context (ICLM, SPLiCe, BM25Chunk);
- single-source or task-homogeneous batches, standard practice in contrastive embedding training and sometimes used in instruction tuning.

### Cited Findings
**Sequence packing and cross-document masking**
- Llama 3 changed one thing from Llama 2 at this level: it uses "an attention mask that prevents self-attention between different documents within the same sequence", alongside GQA with 8 KV heads. — [Llama 3 Herd of Models](https://arxiv.org/pdf/2407.21783)
- SmolLM3 (HF, 2025) uses intra-document masking, "similar to Llama 3", and says it "helps with faster and more stable long context training while maintaining short context performance". The repo version of the blog credits Zhao et al. 2024 for this choice. — [HF SmolLM3 blog](https://huggingface.co/blog/smollm3); [raw blog source](https://raw.githubusercontent.com/huggingface/blog/main/smollm3.md)
- OLMo 3: one 2026 secondary source says the main pretraining scripts use 8,192-token sequences with no intra-document masking flag, and only the long-context (65,536-token) scripts enable it. This is unverified against the OLMo code. — [arXiv 2608.09093 (secondary)](https://arxiv.org/pdf/2608.09093)
- Zhao et al. (ACL 2024), "Analysing the Impact of Sequence Composition on LM Pre-Training":
  - Standard causal masking over packed sequences lets tokens attend to "distracting information from previous documents".
  - Intra-document causal masking "significantly improv[es] performance" at about +4% runtime in their implementation.
  - BM25Chunk, which retrieves and packs related documents, gives +11.6% in-context learning, +9.8% knowledge memorisation and +7.2% context utilisation.
  - The authors note intra-document masking was "not commonly used in existing open-source pre-training frameworks".
  — [ACL Anthology 2024.acl-long.427](https://aclanthology.org/2024.acl-long.427); [arXiv 2402.13991](https://arxiv.org/abs/2402.13991)
- Best-fit Packing (Ding et al., ICML 2024, AWS):
  - Concatenate-then-chunk truncates documents, which "hinders the model from learning to compose logically coherent and factually consistent content".
  - Best-Fit-Decreasing bin packing of chunks adds only 0.0024–0.0028% more sequences and reduces closed-domain hallucination by up to 58.3%.
  - Tested on 7B–13B models, 2k–8k context, 22 tasks.
  — [PMLR v235 ding24f](https://proceedings.mlr.press/v235/ding24f.html)
- SkyLadder (2025) treats packing method, mask type (causal vs intra-document) and context-window length as interacting design decisions, and schedules the context window during pretraining. — [arXiv 2503.15450](https://www.arxiv.org/pdf/2503.15450)

**Grouping related documents into one context (within-context co-occurrence)**
- In-Context Pretraining (Shi et al., ICLR 2024 spotlight):
  - Builds a kNN document graph from retrieval embeddings and orders documents by a TSP-like traversal so each context holds related documents, each used once.
  - Reports +15% average on 8 reading-comprehension tasks, plus ICL +8%, faithfulness +16%, long-context reasoning +5% and retrieval augmentation +9%.
  - Models were 0.3–7B, trained on 300B CommonCrawl tokens.
  - Only the preprocessing order changes.
  — [arXiv 2310.10638](https://arxiv.org/abs/2310.10638); [ICLR 2024 poster](https://iclr.cc/virtual/2024/poster/18861)
- SPLiCe (Staniszewski et al., AAAI'25):
  - Retrieval (BM25, Contriever or repository structure) collates mutually relevant documents into one training context during long-context fine-tuning of OpenLLaMA 3B/7B and CodeLlama 13B.
  - Reports better long-context perplexity, ICL and retrieval, perfect needle-in-a-haystack accuracy, and reduced lost-in-the-middle effects.
  - The authors caveat that the data must be "reasonably curated".
  — [arXiv 2312.17296](https://arxiv.org/abs/2312.17296)

**Length bucketing and variable sequence length**
- Dataset Decomposition (Apple, NeurIPS 2024):
  - Buckets the corpus into fixed-length sequences, each drawn from documents of matching length, and trains on a variable-sequence-length curriculum. This avoids cross-document attention.
  - An 8k-context 1B model costs the same as a 2k baseline, with 3× (abstract v1) to "up to 6×" (v2) speedup. The two figures measure different things.
  — [arXiv 2405.13226](https://arxiv.org/abs/2405.13226); [Apple ML Research](https://machinelearning.apple.com/research/dataset-decomposition)
- Speech-token LMs (2026 preprint): first-epoch length grouping ("composition") reached 31.682 PPL vs 31.857 for epoch-wise shuffle. The gain was significant only for one tokenizer (Mimi) under batch-mean loss normalization, so the effect depends on the normalization choice. — [arXiv 2609.25890](https://arxiv.org/html/2609.25890v1)

**Batch-level data mixing (sets marginal proportions, not within-batch structure)**
- DoReMi (Xie et al., NeurIPS 2023):
  - Trains a 280M proxy with Group DRO on excess loss over a reference model to get domain weights, then trains an 8B model on them.
  - Reports +6.5pp average few-shot accuracy over default Pile weights and reaches baseline accuracy in 2.6× fewer steps.
  — [arXiv 2305.10429](https://arxiv.org/abs/2305.10429); [Stanford CRFM blog](https://crfm.stanford.edu/2023/09/14/doremi)
- RegMix (2024/25) fits a regressor over many small proxy runs with different mixtures. It reports beating human-chosen mixtures and matching DoReMi with about 10% of the compute. It is an offline group-level method. — [arXiv 2407.01492](https://arxiv.org/abs/2407.01492)
- Aioli (ICLR 2025):
  - Unifies existing mixing methods as "Linear Mixing Optimization" and argues their mixing-law parameters are set inaccurately.
  - Its online method re-estimates the parameters during training and beats stratified sampling on 6/6 datasets at 160M.
  — [ICLR 2025](https://iclr.cc/virtual/2025/34482); [arXiv 2411.05735](https://arxiv.org/html/2411.05735v2)

**Curriculum and ordering in LLM pretraining**
- Zhang et al. 2025 ("Beyond Random Sampling") trained over 200 models on up to 100B tokens:
  - Curriculum consistently sped up early and mid-training convergence and gave up to 3.5% lasting gains when used as a warmup.
  - Useful difficulty signals were compression ratio, lexical diversity and readability.
  - Gains held only for some metric × strategy combinations.
  — [arXiv 2506.11300](https://arxiv.org/abs/2506.11300)
- Elgaar & Amiri 2026 (Pythia 14M–410M, 300B tokens) argue curricula act mainly as a stability mechanism, preventing late-stage degradation rather than speeding early learning. They find gains scale-dependent and largest in capacity-constrained models, where random order gives higher gradient noise. — [arXiv 2601.21698](https://arxiv.org/html/2601.21698)

**Single-source / task-homogeneous batches**
- Embedding models:
  - GTE and InstructOR put only triplets from one dataset in a batch "to prevent shortcut learning". Ruri calls this task-homogeneous batching and notes it also reduces padding. — [Ruri](https://arxiv.org/pdf/2409.07737)
  - Arctic-Embed (Snowflake) uses "source stratification": each minibatch comes from a single source, as Nomic also does. It reports that single-source batches "can substantially improve overall model accuracy" and that retrieval gains depend more on sampling and negative mining than on data or batch scale. — [Arctic-Embed](https://arxiv.org/html/2405.05374v1)
- Linq-Embed-Mistral argues homogeneous batching limits each update to one task and risks forgetting. It uses one homogeneous epoch followed by about 20 steps of mixed-task batches. — [Linq-Embed-Mistral](https://arxiv.org/pdf/2412.03223)
- Instruction tuning:
  - CommonIT (EMNLP 2024) builds each mini-batch from one data group, giving "intra-batch data similarity" and randomness across batches. — [ACL Anthology 2024.emnlp-main.561](https://aclanthology.org/2024.emnlp-main.561.pdf)
  - A job-matching multi-task SFT paper found homogeneous batching beat heterogeneous batching. — [arXiv 2509.09690](https://arxiv.org/pdf/2509.09690)
  - Muppet (pre-finetuning) found heterogeneous, multi-dataset batches matter for multi-task learning. — [Muppet](https://arxiv.org/pdf/2101.11038)

**Distributed sharding and shuffling**
- Local-only shuffling across data-parallel workers often matches global shuffling. Plain local shuffling still trailed global by about 10 points top-1 on ImageNet-1K at scale. Partial-local shuffling, where workers exchange a fraction of their samples, closes the gap while each worker stores about 0.03% of the data. — [Nguyen et al., IPDPS'22](https://bgerofi.github.io/papers/tnguyen-IPDPS22.pdf)
- Theory: local shuffling matches global shuffling's rate for non-convex objectives but is worse for convex ones. — [arXiv 1709.10432](https://arxiv.org/pdf/1709.10432)

**Batch-coupled terms in standard LLM pipelines**
- MoE load balancing (Qwen, ACL 2025):
  - With a per-micro-batch load-balancing loss, a micro-batch holds so few sequences that the loss acts almost per sequence. A code-only micro-batch is still forced to spread tokens evenly over experts.
  - Computing the loss over the global batch improves perplexity and downstream results and "greatly improves domain specialization", at up to 42.8B total parameters and 400B tokens.
  - Adopted in Qwen3-MoE.
  — [arXiv 2501.11873](https://arxiv.org/abs/2501.11873); [Qwen blog](https://qwenlm.github.io/blog/global-load-balance)
- Loss normalization: the 2024 gradient-accumulation bug averaged per-micro-batch means instead of dividing by the token count of the whole accumulation step. HF and Unsloth switched to sum-reduction divided by `num_items_in_batch`. A 2026 paper says the mean-of-means bug persists in OpenRLHF, LLaMA-Factory and early verl, and affects almost every SFT step because response lengths vary. — [HF blog](https://huggingface.co/blog/gradient_accumulation); [Unsloth](https://unsloth.ai/blog/gradient); [arXiv 2604.23747](https://arxiv.org/pdf/2604.23747)
- GPT-NeoX/Pythia shuffles documents before packing, so a data seed changes "batch composition" (the PolyPythias authors' term) rather than only order. — [PolyPythias](https://arxiv.org/abs/2503.09543)

### Inferences
- In mainstream LLM practice, "composition" is controlled at three granularities:
  1. Within a context window: packing, masking, related-document grouping.
  2. Within a batch: mostly random, except mixing ratios, MoE balancing and normalization.
  3. Across time: curriculum, annealing and mid-training mixes.
  The best-documented capability effects (ICLM, BM25Chunk, SPLiCe, Best-fit) are at granularity 1. There they act through the forward pass: attention couples documents, so the loss is not additive across documents sharing a context.
- Domain mixing methods optimize marginal frequencies. They say nothing about whether documents from one domain should share a batch or be spread out. Aioli's baseline is "stratified sampling", i.e. mixed batches.
- Single-source batching in embedding training is motivated by the coupled contrastive loss: mixed-source batches yield easy negatives that can be separated by source and act as shortcuts. That mechanism is absent for additive LM losses. Whether homogeneous batches help for SFT is unsettled; the evidence is anecdotal and conflicting.
- Two practices make each example's effective weight depend on its batch-mates even under nominally additive losses: token-count normalization (a long sequence down-weights short sequences sharing its batch) and per-micro-batch MoE balancing. Both are concrete, LLM-relevant ways composition enters the objective.

### Gaps
- No primary source found on shard-level ordering or deduplication ordering in frontier reports (DeepSeek-V3, Kimi K2, Qwen3, OLMo 2/3). The OLMo 2 report search surfaced only stability content, nothing on data-loader order.
- Qwen's use of intra-document masking in dense pretraining is unconfirmed. The OLMo 3 masking claim rests on one secondary preprint.
- Data Mixing Laws (Ye et al., 2024) was not retrieved, so its claims are not included here.
- No controlled head-to-head study of homogeneous vs heterogeneous batches in LLM instruction tuning at fixed data and steps.

---

## Q2. Evidence that order and batch choices change learned capabilities, rules, memorization or generalization at fixed data

### Takeaway
At fixed data, data order alone produces large differences in out-of-distribution rule use (McCoy: 7%–77% on one HANS category) and in what is memorized or forgotten. It can be weaponized to install backdoors with clean data (Shumailov). Training schedule decides whether facts become extractable (Allen-Zhu & Li). Contrastive batch mining and batch selection change final quality at matched compute. In-distribution LM loss is largely stable across seeds (PolyPythias). The large effects show up in generalization, rule choice and memorization, not in training loss.

### Cited Findings
**Seed and data-order variance (foundations, 2020) and recent scale-up**
- McCoy, Min & Linzen (BlackboxNLP 2020):
  - 100 BERT fine-tunes on MNLI differed only in classifier init and data order.
  - MNLI dev accuracy ranged 83.6–84.8%, but one HANS category ranged from 7% to 77%.
  - The authors attribute this to local minima in the loss surface and suggest stronger inductive biases.
  — [ACL Anthology 2020.blackboxnlp-1.21](https://aclanthology.org/2020.blackboxnlp-1.21)
- Dodge et al. 2020 ran hundreds of BERT fine-tunes per GLUE task, varying only seeds. Weight init and data order contribute comparably to out-of-sample variance. Scores for 2,100 trials were released. — [arXiv 2002.06305](https://arxiv.org/abs/2002.06305)
- PolyPythias (ICLR 2025):
  - 45 new runs (10 seeds × 5 sizes, 14M–410M) with about 7k checkpoints.
  - The seed controls both init and batch composition.
  - Finds "highly consistent training dynamics" and largely stable language modeling, with identifiable outlier runs.
  - Released for memorization and data-order studies.
  — [arXiv 2503.09543](https://arxiv.org/abs/2503.09543); [EleutherAI blog](https://www.eleuther.ai/papers-blog/polypythias-stability-and-outliers-across-fifty-language-model-pre-training-runs)

**Ordering attacks (clean data, only order changed)**
- Shumailov et al. (NeurIPS 2021):
  - Batch-Order Poison and Batch-Order Backdoor attacks use only clean data and labels. One adversarially ordered epoch can slow learning or reset all progress.
  - On CIFAR-10 with VGG16, Batch-Order Backdoor reached 91%±13 trigger accuracy (whitebox) and 68%±19 (blackbox), vs 99% for a perturbed-data baseline.
  — [NeurIPS 2021 paper](https://proceedings.nips.cc/paper_files/paper/2021/file/959ab9a0695c467e7caf75431a872e5c-Paper.pdf); [arXiv 2104.09667](https://arxiv.org/abs/2104.09667)
- LLM fine-tuning poisoning (2025):
  - Attacks need a near-constant number of poison samples.
  - Poison spread uniformly through fine-tuning works best. Poison placed at the beginning is mostly ineffective.
  - Continued clean fine-tuning drives attack success rate to nearly 0.
  — [arXiv 2510.07192](https://arxiv.org/pdf/2510.07192)
- I found no dedicated LLM-pretraining ordering-attack paper for 2023–2026 (see Gaps).

**Order and memorization/forgetting (conflicting)**
- Leybzon & Kervadec (BlackboxNLP 2024): models memorize a higher share of data early in training. Few examples stay memorized throughout, and forgotten examples are re-memorized. — [ACL Anthology 2024.blackboxnlp-1.4](https://aclanthology.org/2024.blackboxnlp-1.4.pdf)
- FUT (Yang et al., 2025):
  - A retraining-free estimator of final parameters under arbitrary batch permutations, using Taylor expansion of Adam updates from one reference run.
  - Finds later batches are memorized more and earlier batches forgotten more.
  - Reported speedup over retraining up to 132.6× (secondary summary).
  — [arXiv 2505.22042](https://arxiv.org/html/2505.22042v1)
- Hubble (2025): when perturbation data is inserted only in the first quarter of training, the final model does not memorize it. — [arXiv 2510.19811](https://arxiv.org/pdf/2510.19811)
- Conflicting results:
  - Pythia (2023) concluded training order has little impact on memorization. — [Pythia](https://arxiv.org/pdf/2304.01373)
  - Tirumala et al. 2022 found the forgetting baseline insensitive to batch order and monotonically increasing with repetition frequency. — [Memorization Without Overfitting, arXiv 2205.10770](https://arxiv.org/pdf/2205.10770)
- Chang et al. (NeurIPS 2024), injecting fictional knowledge into 1B and 7B pretraining:
  - Forgetting follows a power law in steps.
  - Duplicated data speeds forgetting.
  - Larger batch sizes increase robustness to forgetting.
  - Deduplication improves robustness.
  — [NeurIPS 2024](https://papers.neurips.cc/paper_files/paper/2024/hash/6fdf57c71bc1f1ee29014b8dc52e723f-Abstract-Conference.html); [arXiv 2406.11813](https://arxiv.org/abs/2406.11813)

**Order and schedule change what is extractable or which rule is learned**
- Physics of LMs 3.1 (Allen-Zhu & Li, ICML 2024):
  - Knowledge is reliably extractable only if augmented during pretraining (paraphrase, sentence shuffling).
  - Mixed training on biographies plus QA from the start beats pretrain-then-finetune.
  - The 86.6% figure comes from an alphaXiv summary and is unverified.
  — [PMLR v235](https://proceedings.mlr.press/v235/allen-zhu24a.html); [arXiv 2309.14316](https://arxiv.org/abs/2309.14316)
- Commute Your Domains (2025, NeurIPS'24 workshop):
  - A Lie-bracket criterion on domain gradient fields: if the fields commuted, order would not matter.
  - When the bracket is nonzero, training on one domain and then the other can beat interleaving.
  - Validated on a toy problem and bilingual LLM pretraining.
  — [arXiv 2501.15556](https://arxiv.org/abs/2501.15556)
- The Order Is The Message (2026, single-author preprint, unverified):
  - On modular arithmetic with only ordering varied, structured and fixed-random orders reached 99.5% test accuracy vs 0.30% for IID reshuffling after 5,000 epochs.
  - The author claims the ordering-dependent component is about 85% of each epoch's cumulative gradient norm, via "Hessian-gradient entanglement between consecutive steps", and links ordering to learned Fourier features.
  — [arXiv 2603.25047](https://arxiv.org/abs/2603.25047)
- Dynamical Batching (2026 preprint):
  - Cycling class emphasis over time, with loss and optimizer unchanged, lets a capacity-limited MLP fit a three-arm spiral it cannot fit under uniform batches.
  - Transitions between class-specialized states are carried by a smaller, more persistent set of weights.
  — [arXiv 2610.26156](https://arxiv.org/pdf/2610.26156)
- Training in reverse / backward-SGD (Dherin et al., Google):
  - Replaying the same batches in reverse order improves stability and convergence.
  - Backward-SGD converges to a point, while forward SGD generally converges only to a distribution.
  — [Google Research](https://research.google/pubs/training-in-reverse-how-iteration-order-influences-convergence-and-stability-in-deep-learning/); [arXiv 2502.01557](https://arxiv.org/abs/2502.01557)

**Batch structure with coupled forward passes**
- BatchNorm and batch structure (2018): networks trained on structured, balanced batches learn "an association mechanism between the images in the batch through the shared means and variances of BN". — [arXiv 1802.07590](https://arxiv.org/pdf/1802.07590)
- MoCo's Shuffle-BN: intra-batch communication via BN "leaks information" so the model "cheats" the pretext task. Shuffling key-encoder batch order across GPUs fixes it. (MoCo arXiv 1911.05722; details via secondary sources.) — [ShuffleBN repo](https://github.com/TengdaHan/ShuffleBN); [EMAN paper](https://arxiv.org/pdf/2101.08482.pdf)
- Microscopy: drawing each batch from one experimental plate, combined with BN, improves generalization against batch effects. — [bioRxiv 2022.10.14.512286](https://www.biorxiv.org/content/10.1101/2022.10.14.512286.full.pdf)
- Batch augmentation (Hoffer et al., CVPR 2020) replicates instances within a batch under different augmentations and improves generalization at a fixed step budget. Fort et al. find accuracy rises with augmentation multiplicity at fixed unique images per batch. — [CVPR 2020](https://openaccess.thecvf.com/content_CVPR_2020/html/Hoffer_Augment_Your_Batch_Improving_Generalization_Through_Instance_Repetition_CVPR_2020_paper.html); [arXiv 2105.13343](https://arxiv.org/pdf/2105.13343v2)

**Contrastive batch composition (coupled loss)**
- B3 (NeurIPS 2025):
  - A teacher builds a sparse similarity graph, and community detection forms batches of mutual hard negatives.
  - Reports +1.3 (7B) and +2.9 (2B) on MMEB (36 tasks).
  - Beats prior SOTA at batch size 64, 4–16× smaller than others need.
  - +2.5 points over random batching at the same compute, and +0.7 over random batches with sampled hard negatives at half the compute.
  — [NeurIPS 2025](https://proceedings.neurips.cc/paper_files/paper/2025/hash/21aa6840fcaa0cc3a1d16bafede47a2f-Abstract-Conference.html); [arXiv 2505.11293](https://arxiv.org/abs/2505.11293)

**Batch selection and ordering for additive losses**
- RHO-LOSS (ICML 2022, foundation): selects points by training loss minus irreducible holdout loss. On Clothing-1M it trains in 18× fewer steps and reaches 2% higher final accuracy than uniform shuffling. — [PMLR v162](https://proceedings.mlr.press/v162/mindermann22a.html)
- DivBS (ICML 2024):
  - Sample-wise independent selection "sacrifices the diversity and induces the redundancy". DivBS instead scores the subset jointly by group-wise orthogonalized representativeness, with a greedy (1−1/e) approximation.
  - Reports under 0.5% accuracy drop with 70% fewer iterations.
  - Evaluated on classification, segmentation, retrieval and LM fine-tuning.
  — [PMLR v235 hong24c](https://proceedings.mlr.press/v235/hong24c.html)
- CoLM (ICLR 2025):
  - Mini-batch coresets matching large-batch gradients fail naively for LLMs because of imbalanced sources, Adam, and gradient dimensionality.
  - Fixes: keep all small-source examples, normalize gradients by a historical EMA for Adam, and use sparsified zeroth-order last-layer gradients.
  - Reports 2× memory reduction and beats 4× larger random mini-batches when LoRA fine-tuning Phi-2/3 and Zephyr on MathInstruct and SuperGLUE.
  — [ICLR 2025 poster](https://iclr.cc/virtual/2025/poster/29123); [arXiv 2407.19580](https://arxiv.org/abs/2407.19580)
- GraB (NeurIPS 2022, foundation) frames permutation SGD as herding and balances prefix sums of gradients online, with O(d) memory. CD-GraB (NeurIPS 2023) extends it to distributed training with linear speedup and "better generalization than distributed random reshuffling". The CD-GraB paper cites Cha et al. as showing GraB is theoretically the fastest permutation-based ordering. — [GraB arXiv 2205.10733](https://arxiv.org/abs/2205.10733); [CD-GraB NeurIPS 2023](https://papers.neurips.cc/paper_files/paper/2023/file/af9ac087ed9123957bb3a45dca56b9d4-Paper-Conference.pdf); [arXiv 2302.00845](https://arxiv.org/html/2302.00845v5); [GraB-sampler](https://arxiv.org/pdf/2309.16809)

### Inferences
- The strongest fixed-data effects are on which rule or heuristic generalizes OOD (McCoy), on which specific facts or sequences are memorized or forgotten (order position), and on extractability of knowledge (training schedule). PolyPythias' stability concerns aggregate LM loss and benchmarks. This gap is the best motivation for studying "what is learned" rather than loss.
- Seed studies (McCoy, Dodge, PolyPythias) confound init with order, and order with batch membership. None separates "which examples share a batch" from "when each example is seen".
- Memorization results conflict: Pythia and Tirumala find little order effect, while Leybzon, FUT and Hubble find recency and early-forgetting effects. The likely cause is differences in measurement, repetition count, and whether data was single-exposure. This is my inference.
- Most order effects with an explicit mechanism are temporal, about when an example is seen relative to others. Few concern membership, about who an example is averaged with in one step.

### Gaps
- No 2023–2026 paper found that reproduces McCoy-style variance at LLM-pretraining scale while separating init from data order. PolyPythias varies both jointly.
- No LLM-pretraining data-ordering attack paper found; only fine-tuning poison-placement analysis.
- The Order Is The Message, Dynamical Batching and the speech-token LM paper are single unreviewed 2026 preprints. Their effect sizes, especially 99.5% vs 0.30%, need independent replication.
- DPP mini-batch diversification (Zhang, Kjellström & Mandt, UAI 2017) was not retrieved, so its claims are not verified here.

---

## Q3. Has anyone isolated higher-order co-occurrence (which examples share a batch) while holding per-example exposure and pairwise co-occurrence fixed?

### Takeaway
I found no study, 2023–2026 or earlier, that holds per-example exposure counts and pairwise batch co-occurrence fixed while varying higher-order (triplet or larger) batch co-membership. The closest work controls weaker quantities:
- marginal exposure (Self-Similar Epochs; per-epoch shuffling designs);
- batch membership held fixed while order varies (the 2026 speech-token LM paper);
- temporal class composition (Dynamical Batching);
- set-level selection objectives (JEST, DivBS, coresets, DPPs) that change exposure counts as well as co-occurrence.
The question appears open.

### Cited Findings
- Self-Similar Epochs (Buchnik et al., ICML 2019, foundation):
  - Builds minibatches from co-occurring entity examples while keeping each example's marginal frequency proportional to its co-occurrence weight, matching the baseline marginals.
  - Co-batching related examples pulls their embeddings together, acting as implicit regularization from early training. The benefit grows with Jaccard similarity.
  - This is the clearest example where exposure is controlled and only batch arrangement varies. It does not control pairwise co-occurrence; the pairwise structure is the manipulated variable.
  — [arXiv 1803.05389](https://arxiv.org/pdf/1803.05389); [ICML supp.](http://proceedings.mlr.press/v97/buchnik19a/buchnik19a-supp.pdf)
- Speech-token LMs (2026 preprint): runs "controlled comparisons that hold batch membership fixed and change only presentation order". It separates the first-epoch length-grouping (membership) gain from the effect of short-batches-first ordering. — [arXiv 2609.25890](https://arxiv.org/html/2609.25890v1)
- Dynamical Batching (2026) varies the temporal pattern of class composition with loss and optimizer unchanged. It manipulates class-level composition over time, not example-level co-occurrence statistics. — [arXiv 2610.26156](https://arxiv.org/pdf/2610.26156)
- Curriculum and minibatch (2017, NMT) ensures each minibatch holds sentences similar in some aspect, but varies batch order too, so grouping is not isolated. — [arXiv 1707.09533](https://arxiv.org/pdf/1707.09533)
- GraB and herding choose permutations to balance prefix sums of per-example gradients. This is a statistic of order beyond pairwise, but the target is convergence rate, not learned content. — [GraB](https://arxiv.org/abs/2205.10733)
- Batch augmentation holds the number of unique images per batch fixed and varies within-batch repetition. That is a within-batch duplication design, not a co-occurrence design. — [arXiv 2105.13343](https://arxiv.org/pdf/2105.13343v2)
- A 2026 survey of "training memory" names two measurement gaps: attribution ambiguity, where several stateful components change at once, and a causal gap, where ablations rarely use explicit interventions such as resets or swaps. It proposes seed-paired function-space estimands and swapping order windows as perturbation primitives, plus order hashes for reporting. — [arXiv 2601.21624](https://arxiv.org/abs/2601.21624); companion process-tensor paper [arXiv 2601.16563](https://arxiv.org/abs/2601.16563)

### Inferences
- **A theoretical lens for why higher-order effects might be small or large (my derivation, not from a source):**
  - With an additive loss and plain SGD at small learning rate η, putting examples A and B in one step vs consecutive steps differs by a term of order η²·∇²ℓ_A·∇ℓ_B. This is the Hessian-gradient interaction both Commute Your Domains (Lie brackets) and The Order Is The Message ("Hessian-gradient entanglement") point to.
  - Triplet co-membership effects would enter at O(η³) for SGD.
  - So for memoryless SGD, pairwise co-occurrence should dominate the higher-order terms, and the higher-order effect is predicted to be small unless η is large (edge-of-stability) or the optimizer is nonlinear in the batch gradient (see Q4).
  - This gives a falsifiable prediction for a study that fixes exposure and pairwise co-occurrence.
- Combinatorial designs provide the needed control: balanced incomplete block designs (2-designs) fix pair counts λ, and 3-designs or resolvable designs can fix or vary triple counts. No ML paper using such designs for minibatch construction was found.
- In practice, higher-order composition is set implicitly and uncontrolled by packing (which documents share a context), by data-parallel sharding (local vs global shuffles), by micro-batch boundaries (MoE balancing loss, token normalization), and by gradient accumulation. A controlled study could reuse these knobs.

### Gaps
- No primary source found that explicitly names "higher-order co-occurrence" or "batch co-membership beyond pairwise" as a variable in learning-dynamics or LLM literature.
- No study found that measures pairwise batch co-occurrence statistics of standard shuffles, e.g. how often two given documents share a global batch across epochs, as a covariate of what is learned.

---

## Q4. Has anyone connected batch composition or order to optimizer type (Adam vs Muon vs Lion vs SGD)?

### Takeaway
Only partially. The most direct work is a June 2026 single-author preprint (Sweeney). It argues that optimizer memory (AdamW, momentum) makes shuffle order a first-order (O(η)) source of fine-tuning noise, vs second order (O(η²)) for memoryless SGD. CoLM shows Adam breaks naive gradient-matching batch selection, and an older result finds the shuffling-vs-sampling gap smaller for Adam. I found nothing on Muon or Lion and data order or batch composition. Muon is only studied for batch size and for tail-class learning.

### Cited Findings
- "Optimizer Memory Makes Shuffle Order a First-Order Source of Fine-Tuning Noise" (Sweeney, June 2026, preprint):
  - Fixed-clock optimizer memory makes equal-multiset order contrasts first order in η. Memoryless and clock-matched controls remain O(η²).
  - Reported order-variance slopes: 1.83 for AdamW, 2.00 for fixed-β momentum, 4.00 for SGD.
  - Fixed-clock AdamW order-orbit variance is "several orders of magnitude larger" than SGD.
  - Derives a closed-form AdamW order-variance floor with a frozen preconditioner. Recommends order-noise error bars and a seed-budget criterion, noting a single shuffle seed is reproducible but does not estimate order uncertainty.
  - The result is local to the measurement window; independent reshuffling can average out the effect across windows.
  — [arXiv 2606.29554](https://arxiv.org/abs/2606.29554)
- CoLM (ICLR 2025) lists Adam among three reasons gradient-matching mini-batch coresets fail for LLMs. Its fix normalizes gradients by a historical exponential average. — [ICLR 2025 poster](https://iclr.cc/virtual/2025/poster/29123); [arXiv 2407.19580](https://arxiv.org/pdf/2407.19580)
- Efficiency ordering of SGD: shuffling beats uniform sampling, but "the gap between shuffling methods and uniform sampling is small in NaSGD and ADAM". This is empirical; the proofs cover SGD only. — [arXiv 2209.07446](https://arxiv.org/pdf/2209.07446)
- Per-example gradients paper (2025) notes Adam's preconditioner scales with batch size differently from SGD's learning-rate rule. It treats the minibatch gradient as an average of per-example terms and does not study intra-batch interactions. — [arXiv 2510.00236](https://arxiv.org/pdf/2510.00236)
- FUT models Adam updates explicitly with Taylor expansion to predict permutation effects. This is a tool for optimizer-aware order analysis, but it is not compared across optimizers. — [arXiv 2505.22042](https://arxiv.org/html/2505.22042v1)
- Muon (batch size, not composition):
  - Muon retains data efficiency at large batch sizes beyond the critical batch size better than AdamW. — [arXiv 2505.02222](https://arxiv.org/pdf/2505.02222)
  - Muon outperforms Adam on tail (rare) classes in an associative-memory analysis, with more uniform convergence. This is a data-distribution × optimizer interaction, but about class frequency, not batch co-membership. — [arXiv 2509.26030](https://arxiv.org/html/2509.26030v2)
- Small-batch LM training (2025): vanilla SGD works at small batch sizes, and gradient accumulation is wasteful in that setting. This is relevant because accumulation changes effective composition per update. — [arXiv 2507.07101](https://arxiv.org/html/2507.07101v2)
- Backward-SGD is said to apply "to any gradient-based optimizer", but experiments are framed as a proof of concept. — [arXiv 2502.01557](https://arxiv.org/abs/2502.01557)

### Inferences
- **Mechanistic argument (my inference, not established in the literature):** for an additive loss, the batch gradient g_B = mean_i ∇ℓ_i is linear in membership. The optimizer's map from g_B to the update often is not:
  - **SGD:** the update is linear in g_B, so within-step composition matters only via the evaluation point, giving an O(η²) cross term.
  - **Adam/AdamW:** g_B enters the second moment v quadratically (g_B²) and the update is m/√v. Batch-mates change each other's effective per-coordinate step at O(η). Memory (β1, β2) propagates composition effects over about 1/(1−β) steps (cf. Sweeney).
  - **Lion/signSGD:** sign(·) of an interpolated momentum makes the update a highly nonlinear function of batch membership. Small changes in composition can flip coordinates.
  - **Muon:** orthogonalizing the (momentum) gradient matrix (≈UVᵀ of the SVD) means the update for a batch is not the sum of per-example updates. Batch-mates with aligned singular directions suppress each other's contribution relative to rare directions. This may relate to Muon's reported tail-class advantage.
  - Prediction: sensitivity to batch membership at fixed exposure should rank roughly SGD < momentum SGD < Adam < Lion/Muon. This is untested.
- Practice that changes the batch the optimizer sees, without changing the data, deserves study as a composition variable under different optimizers: gradient accumulation (micro- vs global batch), data-parallel sharding, and token normalization.

### Gaps
- No paper found on Muon, Lion, Shampoo or SOAP and data order, batch composition or memorization.
- No peer-reviewed cross-optimizer study of data-order or composition effects on learned capabilities. Sweeney 2026 measures fine-tuning noise, not capability or rule differences, and is unreviewed.

---

## Q5. What JEST and related joint-selection work imply: does batch-level selection matter beyond per-example scoring, and through what mechanism?

### Takeaway
Yes, but the clean evidence that joint selection beats independent per-example scoring comes from coupled contrastive losses. In JEST, sigmoid or softmax image-text losses make each example's loss depend on its batch-mates as negatives, so batch learnability is not a sum of per-example scores. For additive losses, set-level selection still helps (DivBS, CoLM, DPP-style diversity), but through a different mechanism: reducing redundancy among gradients that are averaged into one update. No non-contrastive LLM-pretraining analogue of JEST was found.

### Cited Findings
- JEST (Evans, Parthasarathy, Merzić, Hénaff; Google DeepMind; NeurIPS 2024 D&B track):
  - "Multimodal contrastive objectives expose the dependencies between data and thus naturally yield criteria for measuring the joint learnability of a batch."
  - Selects sub-batches from much larger super-batches using learnability scores (learner loss minus pretrained reference-model loss). The reference model steers selection toward a smaller curated distribution, framed as a new dimension for scaling laws.
  - Reports up to 13× fewer iterations and 10× less computation than SOTA.
  - Flexi-JEST cuts scoring overhead from 133% to 10% extra FLOPs.
  — [NeurIPS 2024 proceedings](https://proceedings.neurips.cc/paper_files/paper/2024/hash/ff8d608f6dcebec401df78ca76617e95-Abstract.html); [arXiv 2406.17711](https://arxiv.org/abs/2406.17711); [HF papers](https://huggingface.co/papers/2406.17711)
- JEST "significantly improv[es] on independent example selection using the same reference" (CLIPScore-style per-example scoring).
  - The batch contrastive loss decomposes into a sum of conditional terms, which allows iterative or blocked selection of chunks that accounts for intra-batch interactions.
  - The appendix ablation (A.5 NeurIPS / A.6 arXiv) finds JEST robust to the choice of contrastive loss: softmax training is also accelerated.
  - I could not retrieve the exact joint-vs-independent numbers.
  — [NeurIPS 2024 PDF](https://papers.nips.cc/paper_files/paper/2024/file/ff8d608f6dcebec401df78ca76617e95-Paper-Datasets_and_Benchmarks_Track.pdf)
- ACID/ACED (Udandarao et al., CVPR 2025) does online batch selection for distilling small students from a reference model. In the authors' own DataComp-1B re-implementation, ACID scores 65.8 vs JEST's 64.4 on a 27-task average, and beats RHO-LOSS by 3.2%. — [CVPR 2025](https://openaccess.thecvf.com/content/CVPR2025/html/Udandarao_Active_Data_Curation_Effectively_Distills_Large-Scale_Multimodal_Models_CVPR_2025_paper.html); [arXiv 2411.18674](https://arxiv.org/abs/2411.18674)
- DivBS (ICML 2024) shows set-level selection matters even for additive losses: independent sample-wise scoring "induces the redundancy". Its fix is a joint, submodular-style group objective. — [PMLR v235](https://proceedings.mlr.press/v235/hong24c.html)
- CoLM (ICLR 2025) selects mini-batch coresets whose gradient matches a larger batch's. This is a batch-level objective for additive-loss LLM fine-tuning, made to work with Adam and imbalanced sources. — [arXiv 2407.19580](https://arxiv.org/abs/2407.19580)
- B3 (NeurIPS 2025) shows the same coupled-loss logic for embedding models: which examples share a batch decides negative hardness, worth +2.5 MMEB points over random batching at the same compute. — [NeurIPS 2025](https://proceedings.neurips.cc/paper_files/paper/2025/hash/21aa6840fcaa0cc3a1d16bafede47a2f-Abstract-Conference.html)
- Arctic-Embed: single-source batches substantially improve accuracy, so composition matters for contrastive retrieval. — [Arctic-Embed](https://arxiv.org/html/2405.05374v1)

### Inferences
- **Three distinct mechanisms by which "who shares a batch" matters:**
  1. **Objective coupling**: contrastive negatives (JEST, B3, single-source batches), BN statistics (MoCo cheating, 2018 BN batch logic), MoE per-micro-batch balancing (Qwen), token-count normalization. Composition changes the function being minimized. Joint selection is necessary because example value is not separable.
  2. **Forward-pass coupling** via shared context: packing without document masks, ICLM, BM25Chunk, SPLiCe. This is composition of the context window rather than the batch, and it changes which conditional distributions are trained.
  3. **Update coupling under additive loss**: averaging, redundancy and diversity (DivBS, coresets, GraB), plus optimizer nonlinearity (Adam, sign, orthogonalization; see Q4). Here composition changes the trajectory, not the objective. Effects should be suppressed at small η for SGD and amplified by stateful or nonlinear optimizers.
- JEST therefore does not show that batch-level selection matters for additive LM losses beyond per-example scoring. Its key enabling fact, that the contrastive loss decomposes into conditional terms, has no direct analogue when ℓ_i is independent of batch-mates.
- For additive losses, what could matter at the batch level is gradient redundancy (DivBS, CoLM) and optimizer-mediated interactions. This would be the natural hypothesis space for an LLM analogue.
- Most JEST and batch-selection results are reported as compute and iteration savings or benchmark averages. They do not dissect which capabilities, rules or memorized items differ under joint vs independent selection at fixed data. That is an opening for a "what is learned" study.

### Gaps
- Exact JEST numbers for joint vs independent selection under softmax vs sigmoid, and its stated limitations section, could not be retrieved (arxiv.org blocked).
- No study of whether JEST-selected batches change what is learned (e.g. concept coverage, spurious features) as opposed to speed.
- Two targeted searches found no extension of JEST-style joint learnability to next-token LM pretraining or another non-contrastive loss; only the original JEST paper came back.

---

## Q6. Stated open problems and gaps (from sources), plus gaps identified in this survey

### Takeaway
Sources explicitly flag several open problems:
- curriculum gains are configuration- and scale-dependent;
- order criteria are local and do not yield algorithms (Commute Your Domains);
- order-effect attribution lacks causal interventions (training-memory survey);
- order noise is unquantified in fine-tuning comparisons (Sweeney);
- backward-SGD and other order methods remain proofs of concept;
- packing and masking trade-offs interact with context schedules (SkyLadder).
No source poses the higher-order batch co-occurrence question directly, and no source compares optimizers on composition effects for learned behavior.

### Cited Findings
- Curriculum learning gives consistent advantages only under certain difficulty-metric × strategy combinations. — [arXiv 2506.11300](https://arxiv.org/abs/2506.11300)
- Curriculum results for LLM pretraining are "mixed" and scale-dependent; the benefit may be stability rather than acceleration. — [arXiv 2601.21698](https://arxiv.org/html/2601.21698)
- The order-optimality criterion "does not explicitly convert into an algorithm" but can analyze existing trajectories. — [arXiv 2501.15556](https://arxiv.org/abs/2501.15556)
- Training-memory measurement lacks specificity, causality and statistical rigor. Ablations rarely use explicit resets or swaps of optimizer state, BN state or order windows. — [arXiv 2601.21624](https://arxiv.org/abs/2601.21624)
- A single shuffle seed makes comparisons reproducible but does not estimate the order component of uncertainty. — [arXiv 2606.29554](https://arxiv.org/abs/2606.29554)
- Backward-SGD is "computationally intensive", and engineering applications are deferred. — [arXiv 2502.01557](https://arxiv.org/abs/2502.01557)
- The Dynamical Batching authors stress that cyclic training does not universally improve networks. — [arXiv 2610.26156](https://arxiv.org/pdf/2610.26156)
- The speech-token composition gain depends on model and loss normalization. — [arXiv 2609.25890](https://arxiv.org/html/2609.25890v1)
- Global-batch MoE balancing trades off micro-batch balance and compute efficiency. — [Qwen blog](https://qwenlm.github.io/blog/global-load-balance)
- The mean-of-means normalization bug persists in several SFT/RL frameworks as of 2026. — [arXiv 2604.23747](https://arxiv.org/pdf/2604.23747)
- Partial-shuffling benefits may appear only at large worker counts. — [Per3s 2023 talk](https://per3s.github.io/material/Per3s_2023_Francois_Trahay.pdf)
- SPLiCe requires reasonably curated data. — [arXiv 2312.17296](https://arxiv.org/abs/2312.17296)
- Memorization-order conflict: Pythia finds little order effect, while Hubble, FUT and Leybzon find strong position effects. — [Pythia](https://arxiv.org/pdf/2304.01373); [Hubble](https://arxiv.org/pdf/2510.19811); [FUT](https://arxiv.org/html/2505.22042v1)

### Inferences
- **Open research gaps identified by this survey:**
  1. **Membership vs order vs exposure separation.** Almost no LLM-relevant work varies batch membership while fixing per-example exposure and order position. None also fixes pairwise co-occurrence. Combinatorial block designs would give the controls.
  2. **Optimizer × composition.** There is no controlled study of how SGD, Adam, Lion and Muon (or Shampoo/SOAP) differ in sensitivity of learned rules or memorization to batch membership. Theory suggests nonlinear and stateful optimizers turn O(η²) membership effects into O(η) effects (Sweeney's preprint is the first evidence for order).
  3. **"What is learned" metrics.** Batch-selection and packing work reports speed and benchmark averages. Few papers measure rule or heuristic choice (McCoy-style), per-fact memorization or extractability (Chang; Allen-Zhu & Li), or circuit-level differences (The Order Is The Message's Fourier features; Dynamical Batching's weight sets) as a function of composition.
  4. **Additive-loss analogue of JEST.** Is joint selection for next-token losses better than per-example learnability scoring, and is any gain explained by gradient redundancy, by optimizer nonlinearity, or by cross-document attention when masks are off?
  5. **Hidden couplings in standard practice.** These are uncontrolled sources of composition effects in nominally additive LLM training: token-count normalization, micro-batch MoE balancing, gradient-accumulation boundaries, data-parallel shard boundaries, and packing without masks. Their effect on capabilities, as opposed to loss, is largely unmeasured except for MoE specialization (Qwen) and masking (Zhao, Llama 3).
  6. **Scale transfer.** The vivid small-scale effects (modular arithmetic, spirals, HANS) and the stable large-scale aggregates (PolyPythias) have not been bridged. It is unknown at what scale or learning rate membership effects wash out.
- A small-scale controlled testbed could make the higher-order question tractable at NeurIPS scale: synthetic rule-learning or factual-recall tasks, with pair-balanced block designs varying triple co-membership, crossed with an optimizer sweep (SGD, Adam, Lion, Muon) and a learning-rate sweep. It would test whether effect size scales as η^k with k predicted by optimizer nonlinearity. This is my suggestion, not from a source.

### Gaps
- Could not access full texts on arxiv.org or alphaxiv.org, so "limitations" sections were not read directly. Stated open problems above come from abstracts and summaries.
- No source found that surveys batch composition (as opposed to batch size, data selection or curriculum) as a unified research topic for LLMs. The closest is the 2026 training-memory survey.
- No reliable information found on proprietary practice (Gemini, GPT, Claude) regarding batch construction beyond the public Llama 3, SmolLM3, Qwen and OLMo statements above.

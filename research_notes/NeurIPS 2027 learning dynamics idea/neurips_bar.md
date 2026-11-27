# The bar for a small-compute optimization / learning-dynamics / implicit-bias paper at NeurIPS (main track, oral/spotlight, awards), 2023–2026 evidence

**How this was researched (read first).** In this session only GitHub hosts could be reached. neurips.cc, openreview.net, arxiv.org, papercopilot.com, blog.iclr.cc and blog.icml.cc all failed DNS, and the shared web-search budget ran out partway through. So the evidence here comes from three places:
1. **Paper Copilot's paper lists** (`papercopilot/paperlists` on GitHub). These give status (Oral/Spotlight/Poster/Reject), per-reviewer scores, sub-scores, abstracts and affiliations for NeurIPS 2023–2026, ICLR 2023/2025/2026 and ICML 2023–2026. The ICLR 2024 file was not usable.
2. **A full dump of ICLR 2023/2025/2026 OpenReview reviews and meta-reviews** (`qhjqhj00/iclr-openreview-reviews`, fetched from the OpenReview public API on 2026-05-08). All review quotes below come from this dump, and each is cited to its OpenReview forum URL.
3. **Search-engine snippets** (taken before the budget ran out) and a community GitHub list of award winners.

NeurIPS reviews themselves could not be read: openreview.net was blocked, and NeurIPS only makes rejected papers public if the authors opt in. ICLR reviews therefore stand in for the reviewer pool, which overlaps heavily with NeurIPS's.

## Key Question 1: Which 2023–2026 papers in optimization, SGD/SDE theory, implicit bias, training dynamics and optimizer design won orals, spotlights or awards, and how much compute did they use?

### Takeaway
Awards and orals in this area come mostly from two kinds of paper:
- **Theory plus toy, or analysis of models others already trained.** These need little compute. Examples: *To Grok Grokking* (ICML 2026 Honorable Mention), *Why Diffusion Models Don't Memorize* (NeurIPS 2025 Best Paper), *Superposition Yields Robust Neural Scaling* (NeurIPS 2025 runner-up), saddle-to-saddle and implicit-bias spotlights.
- **Mechanism or tool papers on GPT-2-scale or sub-1B models.** Examples: *Polar Express* (ICLR 2026 Oral plus Honorable Mention, GPT-2 on 1–10B FineWeb tokens), *Learning Dynamics of LLM Finetuning* (ICLR 2025 Oral plus Outstanding Paper), *The Road Less Scheduled* (NeurIPS 2024 Oral), *Scaling Laws … Beyond Fixed Training Durations* (NeurIPS 2024 Spotlight).

Many well-known papers in the area were only posters: Central Flows, River Valley/WSD, Adam-mini, Self-Stabilization, SOAP, Critical Batch Size, Why Warmup and Why Transformers Need Adam. Getting an oral is noisy, and compute does not decide it.

### Cited Findings
**Award winners in or near the area**
- **NeurIPS 2025 Best Paper: *Why Diffusion Models Don't Memorize: The Role of Implicit Dynamical Regularization in Training*** (Bonnaire, Urfin, Biroli, Mézard; ENS/Bocconi). Scores 5/5/5/5 on the 1–6 scale; also an Oral.
  - Contribution: a new training-dynamics phenomenon. τ_mem grows linearly with n while τ_gen stays constant.
  - Compute: "standard U-Net architectures on realistic and synthetic datasets" plus a "random features model studied in the high-dimensional limit". This is modest academic compute. — [NeurIPS blog](https://blog.neurips.cc/2025/11/26/announcing-the-neurips-2025-best-paper-awards/); [OpenReview](https://openreview.net/forum?id=BSZqpqgqM0); scores and abstract from [Paper Copilot nips2025.json](https://github.com/papercopilot/paperlists)
- **NeurIPS 2025 Runner-up: *Superposition Yields Robust Neural Scaling*** (MIT; Oral; scores 4/5/5/6).
  - Built on "Anthropic's toy model", using weight decay to control superposition.
  - Then "confirmed that open-sourced LLMs operate in the strong superposition regime". This means analysing existing checkpoints rather than training large models. — [NeurIPS blog](https://blog.neurips.cc/2025/11/26/announcing-the-neurips-2025-best-paper-awards/); [OpenReview](https://openreview.net/forum?id=knPz7gtjPW)
- **ICLR 2026 Outstanding Paper Honorable Mention: *The Polar Express: Optimal Matrix Sign Methods and their Application to the Muon Algorithm*** (Oral; scores 6/8/8/10).
  - Contribution: a new optimizer subroutine with an optimality proof.
  - Compute: "GPT-2 model on one to ten billion tokens from the FineWeb dataset". — [GitHub award list](https://github.com/FeijiangHan/Top-Conference-Best-Papers); [ICLR blog](https://blog.iclr.cc/2026/04/23/announcing-the-iclr-2026-outstanding-papers/); [OpenReview](https://openreview.net/forum?id=yRtgZ1K8hO)
  - One reviewer, who gave it a 10, filed the GPT-2-only scope under "Also minor": "Experiments are only on GPT-2 with Muon. If Muon is effective, why not expand the scope…?" — [OpenReview](https://openreview.net/forum?id=yRtgZ1K8hO)
- **ICML 2026 Outstanding Paper Honorable Mention: *To Grok Grokking: Provable Grokking in Ridge Regression*** (Spotlight).
  - Pure theory: GD with weight decay on over-parameterized linear regression, with "the first rigorous quantitative bounds on the generalization delay".
  - Plus empirical checks on non-linear networks. Toy compute. — [ICML 2026 awards](https://blog.icml.cc/?p=1347); [OpenReview](https://openreview.net/forum?id=5nNNVY8NW4)
- **ICLR 2025 Outstanding Paper: *Learning Dynamics of LLM Finetuning*** (Ren & Sutherland; Oral; scores 6/8/8/10).
  - A decomposition framework based on the empirical NTK, plus the "squeezing effect" in DPO.
  - The AC's main stated weakness: "assumes fixed features with only classification layer changes". — [GitHub award list](https://github.com/FeijiangHan/Top-Conference-Best-Papers); [OpenReview](https://openreview.net/forum?id=tPNHOoZFl9)
- **ICML 2023 Outstanding Paper: *Learning-Rate-Free Learning by D-Adaptation*** (an optimizer-design paper). — [GitHub award list](https://github.com/FeijiangHan/Top-Conference-Best-Papers)
- **ICML 2024 Best Paper: *Information Complexity of Stochastic Convex Optimization: Applications to Generalization, Memorization, and Tracing*** (pure theory). — [GitHub award list](https://github.com/FeijiangHan/Top-Conference-Best-Papers)
- **ICLR 2024 Honorable Mentions** included two adjacent papers: *The mechanistic basis of data dependence and abrupt learning in an in-context classification task* (training dynamics on a toy setup) and *Approximating Nash Equilibria in Normal-Form Games via Stochastic Optimization*. — [GitHub award list](https://github.com/FeijiangHan/Top-Conference-Best-Papers)
- **No optimization or learning-dynamics paper won at NeurIPS 2023 or 2024.**
  - 2023: Privacy Auditing with One Training Run; Are Emergent Abilities a Mirage?; runners-up Data-Constrained Scaling and DPO.
  - 2024: VAR and STDE; runners-up Rho-1 and Autoguidance.
  - Also none among the ICLR 2026 Outstanding Papers (*Transformers are Inherently Succinct*, *LLMs Get Lost in Multi-Turn Conversation*) or the ICML 2025 Outstanding Papers. — [GitHub award list](https://github.com/FeijiangHan/Top-Conference-Best-Papers)

**Orals and spotlights**

Status and scores are from Paper Copilot. Compute is as described in the abstract or reviews.

| Paper (venue, status, scores) | Type of contribution | Compute evidence |
|---|---|---|
| The Road Less Scheduled (NeurIPS 2024 **Oral**, 5/7/8/10; Meta et al.) | New optimizer (schedule-free) plus new theory unifying schedules and iterate averaging | "convex problems to large-scale deep learning"; won the AlgoPerf 2024 self-tuning track ([OpenReview](https://openreview.net/forum?id=0XeNkkENuI)). Industry-scale breadth. |
| Scaling Laws and Compute-Optimal Training Beyond Fixed Training Durations (NeurIPS 2024 **Spotlight**, 5/8/9; EPFL/HF) | Measurement and methodology (constant LR plus cooldown, SWA) | Abstract stresses "significantly reduced compute"; model sizes are not in the abstract ([OpenReview](https://openreview.net/forum?id=Y13gSfTjGr)) |
| Heavy-Tailed Class Imbalance and Why Adam Outperforms GD on LMs (NeurIPS 2024 **Spotlight**, 7/7/7/8; UBC) | New mechanism plus continuous-time proof | Language transformers, CNNs and linear models ([OpenReview](https://openreview.net/forum?id=T56j6aV8Oc)). Small. |
| Get rich quick: exact solutions… (NeurIPS 2024 **Spotlight**, 6/7/7/8) | Exact solutions of a minimal model plus experiments | Toy and small networks ([OpenReview](https://openreview.net/forum?id=eNM94i7R3A)) |
| Stable Minima Cannot Overfit in Univariate ReLU Networks (NeurIPS 2024 **Spotlight**, 7.25 avg) | Theorem (large-step-size implicit bias) | Theory ([Paper Copilot](https://github.com/papercopilot/paperlists)) |
| Saddle-to-Saddle Dynamics in Diagonal Linear Networks (NeurIPS 2023 **Spotlight**, 5/6/7/7/8; EPFL) | Theorem with "numerical experiments" | Toy ([OpenReview](https://openreview.net/forum?id=iuqCXg1Gng)) |
| Implicit Bias of GD for Logistic Regression at the Edge of Stability (NeurIPS 2023 **Spotlight**) | Theorem | Simulations only ([OpenReview](https://openreview.net/forum?id=IT9mWLYNpQ)) |
| NeurIPS 2023 **Orals** also include *Abide by the law and follow the flow: conservation laws for gradient flows* and *Sharpness Minimization Algorithms Do Not Only Minimize Sharpness* | Theory and mechanism | Theory / small ([Paper Copilot](https://github.com/papercopilot/paperlists)) |
| In Search of Adam's Secret Sauce (NeurIPS 2025 **Oral**, 5/5/5/5; Orvieto & Gower) | Large empirical study plus a reinterpretation of β1=β2 | "training over 1,500 language models" ([OpenReview](https://openreview.net/forum?id=CH72XyZs4y)). Many small LMs; substantial total compute. |
| From Condensation to Rank Collapse: Two-Stage Analysis of Transformer Training Dynamics (NeurIPS 2025 **Oral**) | Theory of training dynamics | Theory-driven ([Paper Copilot](https://github.com/papercopilot/paperlists)) |
| Generalized Gradient Norm Clipping & Non-Euclidean (L0,L1)-Smoothness (NeurIPS 2025 **Oral**) | Optimization theory plus algorithm | ([Paper Copilot](https://github.com/papercopilot/paperlists)) |
| Implicit Bias of Spectral Descent and Muon on Multiclass Separable Data (NeurIPS 2025 **Spotlight**, 4/5/5/5; UBC) | Theorem (max-margin for p-norms and Muon) | Linear multiclass, theory ([OpenReview](https://openreview.net/forum?id=Zn2ajV1kTQ)) |
| Other NeurIPS 2025 spotlights in the area | Mixed theory and empirics | ([Paper Copilot](https://github.com/papercopilot/paperlists)) |

The other NeurIPS 2025 spotlights in the area were: Critical Batch Size Revisited; On the Surprising Effectiveness of Large Learning Rates under Standard Width Scaling; Purifying Shampoo; Variational Learning Finds Flatter Solutions at the EoS; Dimension-adapted Momentum Outscales SGD; Functional Scaling Laws in Kernel Regression: Loss Dynamics and LR Schedules; Is Grokking a Computational Glass Relaxation?

| Paper (venue, status, scores) | Type of contribution | Compute evidence |
|---|---|---|
| Scaling Collapse Reveals Universal Dynamics in Compute-Optimally Trained NNs (ICML 2025 **Oral**; NYU/GDM) | New phenomenon ("supercollapse") plus a simple SGD-noise model | Transformers on next-token prediction across scales ([OpenReview](https://openreview.net/forum?id=Fvq9ogLnLN)). Small-to-mid. |
| Schedule-free SGD is also effective for nonconvex optimization (ICML 2025 **Oral**) | Pure theory (online-to-nonconvex conversion) | None ([OpenReview](https://openreview.net/forum?id=etxseIT47b)) |
| Other ICML 2025 orals: Learning dynamics in linear RNNs; Strategy Coopetition Explains the Emergence and Transience of ICL; Emergence in non-neural models: grokking via AGOP; Implicit Regularization for Tubal Tensor Factorizations | Theory, toy or mechanism | Small ([Paper Copilot](https://github.com/papercopilot/paperlists)) |
| Learning Dynamics of LLM Finetuning (ICLR 2025 **Oral** plus Outstanding) | Framework plus phenomenon plus a fix | LLM fine-tuning (SFT/DPO); see Gaps on sizes ([OpenReview](https://openreview.net/forum?id=tPNHOoZFl9)) |
| ICLR 2025 orals with optimizer-flavoured titles that are not about training dynamics: Wide NNs w/ Weight Decay Provably Exhibit Neural Collapse (6/8/8/8/8); Exploring the Loss Landscape of Regularized NNs via Convex Duality (8×5); SVGD finite-particle rates (8×4) | Theorems | Theory ([Paper Copilot](https://github.com/papercopilot/paperlists)) |
| Polar Express (ICLR 2026 **Oral** plus HM) | Algorithm plus optimality proof | GPT-2, 1–10B FineWeb tokens |
| Why Low-Precision Transformer Training Fails: An Analysis on Flash Attention (ICLR 2026 **Oral**, 8/6/4/8) | Mechanism of a training instability plus a fix | A reviewer notes it was "validated only on GPT-2" ([OpenReview](https://openreview.net/forum?id=0jHyEKHDyx)) |
| Fast Escape, Slow Convergence: Learning Dynamics of Phase Retrieval under Power-Law Data (ICLR 2026 **Oral**, 4/6/6/6) | Theory (learning-theory primary area; abstract not checked) | Presumably toy ([dump](https://github.com/qhjqhj00/iclr-openreview-reviews); [OpenReview](https://openreview.net/forum?id=Ae4eZpkXBX)) |
| Scaling Laws and Spectra of Shallow NNs in the Feature Learning Regime (ICLR 2026 **Oral**, 6/6/8/8) | Theory (phase diagram) | Toy ([OpenReview](https://openreview.net/forum?id=Q3yLIIkt7z)) |
| WSM: Decay-Free LR Schedule via Checkpoint Merging (ICLR 2026 **Oral**, 2/6/10/10) | Method | LLM pre-training with benchmark gains (MATH, HumanEval, MMLU-Pro) ([OpenReview](https://openreview.net/forum?id=HhThhjKyfw)) |
| How LR Decay Wastes Your Best Data in Curriculum-Based LLM Pretraining (ICLR 2026 **Oral**, 6/6/6) | Phenomenon plus a fix | "1.5B-parameter models trained over 30B tokens" ([OpenReview](https://openreview.net/forum?id=T5wkZJqzkz)). Large. |
| Taming Momentum / LoRA-Pre (ICLR 2026 **Oral**, 6/6/6) | Memory-efficient optimizer | Llama 60M→1B pre-training plus 7–8B fine-tuning ([OpenReview](https://openreview.net/forum?id=9Q0dNBYeEY)) |
| To Grok Grokking (ICML 2026 **Spotlight** plus HM) | Theorem plus toy | Toy |
| Other ICML 2026 spotlights in the area | Theory and optimizers | ([Paper Copilot](https://github.com/papercopilot/paperlists)) |
| On the Nonlinearity of Learning Rate Scaling for LLM Training (NeurIPS 2026 **Spotlight**; Tsinghua) | Measurement study plus mechanism | "GPT-2-style models from 22M to 407M parameters trained on 5B to 100B tokens" ([OpenReview](https://openreview.net/forum?id=3fy5G5iNJf)) |
| How Can SignSGD Outperform SGD? A Functional Scaling Law Perspective (NeurIPS 2026 **Spotlight**; PKU) | Theory in "a toy but expressive setting" plus LM experiments | Toy plus small LMs ([OpenReview](https://openreview.net/forum?id=g7xKEe1njs)) |
| The Multiscale Single-Index Model (NeurIPS 2026 **Spotlight**; NYU) | Theory (SGD sample complexity) | None ([OpenReview](https://openreview.net/forum?id=VI6PExULcy)) |
| Two Speeds of Learning: Representation-Readout Decomposition of Grokking and Double Descent (NeurIPS 2026 **Spotlight**; Flatiron/Harvard/GDM) | Diagnostic and measurement tool | Many small tasks ([OpenReview](https://openreview.net/forum?id=Ie9GknsUHy)) |
| Other NeurIPS 2026 papers in the area | Optimizer and theory | ([Paper Copilot](https://github.com/papercopilot/paperlists)) |

- The other ICML 2026 spotlights in the area were: NorMuon; Delving into Muon and Beyond; Non-Euclidean Gradient Descent Operates at the Edge of Stability; Gradient Flow Through Diagram Expansions; Towards Understanding Adam Convergence on Highly Degenerate Polynomials; FlashOptim.
- The other NeurIPS 2026 papers in the area were: *Do We Need Asynchronous SGD? On the Near-Optimality of Synchronous Methods* (**Oral**); *AMUSE: Anytime Muon* (Spotlight); *Fast and slow gradient descent dynamics of logistic regression* (Spotlight).

**Well-known papers that were only posters, or were rejected first**

| Paper | Venue and outcome | Scores | Scale / note | Source |
|---|---|---|---|---|
| Understanding Optimization in Deep Learning with Central Flows (Cohen et al.) | ICLR 2025 **Poster** | 5/6/8/8/8 | | [OpenReview](https://openreview.net/forum?id=sIE2rI3ZPs) |
| Understanding WSD LRs: A River Valley Loss Landscape View | ICLR 2025 **Poster** | 3/5/6/6/10 | | [OpenReview](https://openreview.net/forum?id=m51BgoqvbP) |
| Adam-mini | ICLR 2025 **Poster** | 6/6/8/8 | 39M–13B | [OpenReview](https://openreview.net/forum?id=iBExhaU3Lc) |
| How Does Critical Batch Size Scale in Pre-training? | ICLR 2025 **Poster** | 6/6/6/8/8 | 85M–1.2B on C4 | [OpenReview](https://openreview.net/forum?id=JCiF03qnmi) |
| SOAP | ICLR 2025 **Poster** | 5/6/6/8 | 360M/660M | [OpenReview](https://openreview.net/forum?id=IDxZhXrpNf) |
| Straight to Zero (linear D2Z) | ICLR 2025 **Poster** | 5/6/8 | 610M | [OpenReview](https://openreview.net/forum?id=hrOlBgHsMI) |
| Deconstructing What Makes a Good Optimizer for Autoregressive LMs | ICLR 2025 **Poster** | 5/5/6/8 | | [OpenReview](https://openreview.net/forum?id=zfeso8ceqr) |
| Does SGD really happen in tiny subspaces? | ICLR 2025 **Poster** | 3/6/6/8 | | [OpenReview](https://openreview.net/forum?id=v6iLQBoIJw) |
| Why Warmup the Learning Rate? | NeurIPS 2024 **Poster** | 5/6/6/7/7 | | [OpenReview](https://openreview.net/forum?id=NVl4SAmz5c) |
| Why Transformers Need Adam: A Hessian Perspective | NeurIPS 2024 **Poster** | 5/6/6/7 | | [OpenReview](https://openreview.net/forum?id=X6rqEpbnj3) |
| Super Consistency of NN Landscapes and LR Transfer | NeurIPS 2024 **Poster** | 6/7/7/8 | | [OpenReview](https://openreview.net/forum?id=rgwhJ7INtZ) |
| Transformers learn through gradual rank increase | NeurIPS 2023 **Poster** | 4/6/6/6 | | [OpenReview](https://openreview.net/forum?id=qieeNlO3C7) |
| Symbolic Discovery of Optimization Algorithms (Lion) | NeurIPS 2023 **Poster** | 6×4 | | [Paper Copilot](https://github.com/papercopilot/paperlists) |
| Self-Stabilization: The Implicit Bias of GD at the Edge of Stability (Damian et al.) | ICLR 2023 **Poster** | | | [OpenReview](https://openreview.net/forum?id=nhKHA59gXz) |
| SGD with Large Step Sizes Learns Sparse Features | ICLR 2023 **Reject**, then ICML 2023 **Poster** | | | [ICLR forum](https://openreview.net/forum?id=ipRGZ91NvG4); [ICML forum](https://openreview.net/forum?id=DnTuz0ziwN) |
| Implicit Bias of AdamW: ℓ∞-Norm Constrained Optimization | ICML 2024 **Poster** | | | [Paper Copilot](https://github.com/papercopilot/paperlists) |
| Catapults in SGD | ICML 2024 **Poster** | | | [Paper Copilot](https://github.com/papercopilot/paperlists) |
| Edge of Stochastic Stability (EoSS) | Withdrawn from ICLR 2025, **rejected** at ICLR 2026, then NeurIPS 2026 **Poster** | 2/4/4/6 (ICLR 2026) | | [Paper Copilot](https://github.com/papercopilot/paperlists); [OpenReview](https://openreview.net/forum?id=hxcamgHPHe) |

- ICLR 2022 spotlight *What happens after SGD reaches zero loss* is outside the data window and was not checked.

**Rough scale tally for orals and spotlights**
- Keyword-matched learning-dynamics and optimizer titles were classified by abstract wording. This is a crude regex heuristic, so treat it as indicative only.
- NeurIPS 2024: 9 of 15 read as theory/toy, and none mention ≥1B scale.
- NeurIPS 2025: 9 of 23 read as theory/toy and 3 of 23 mention ≥1B.
- ICLR 2025: 8 of 18 theory/toy.
- ICLR 2026: 3 of 5 orals mention ≥1B models or tokens.
- NeurIPS 2026: 3 of 9 mention ≥1B. — computed from [Paper Copilot abstracts](https://github.com/papercopilot/paperlists)

**How rare each tier is**
- **NeurIPS main track**, (oral+spotlight) share of accepted papers (Paper Copilot; the 2026 list may be incomplete):

  | Year | Orals | Spotlights | Accepted | Share |
  |---|---|---|---|---|
  | 2023 | 67 | 378 | 3,218 | 13.8% |
  | 2024 | 61 | 326 | 4,038 | 9.6% |
  | 2025 | 77 | 683 | 5,275 | 14.4% |
  | 2026 | 85 | 213 | 5,681 | ≈5.2% |

  So far fewer NeurIPS 2026 papers got a spotlight. — [Paper Copilot](https://github.com/papercopilot/paperlists)
- **ICLR 2026** had no spotlight tier, only Oral (224) and Poster (5,127). — [Paper Copilot](https://github.com/papercopilot/paperlists)
- **ICML 2026** listing: 5,805 posters and 536 spotlights; no orals labelled in the data. — [Paper Copilot](https://github.com/papercopilot/paperlists)
- **ICLR 2026 award pool:** the committee looked at 20 AC-flagged and 17 very-high-score papers, then picked 2 Outstanding plus 1 Honorable Mention. — [ICLR blog (search snippet)](https://blog.iclr.cc/2026/04/23/announcing-the-iclr-2026-outstanding-papers/)
- **ICML 2026 award pool:** started from 53 candidates. — [ICML 2026 awards (search snippet)](https://blog.icml.cc/?p=1347)

### Inferences
- **The awards in this area that cost little compute were all theory-first.**
  - Examples: *To Grok Grokking*, *Why Diffusion Models Don't Memorize*, *Superposition*, *Information Complexity of SCO*.
  - What they share: a clean mechanism or theorem that resolves a widely discussed puzzle (grokking, memorization, scaling laws), plus experiments that confirm the prediction quantitatively.
- **The empirical awards and orals in optimizer design ran at GPT-2 to sub-1B scale but solved a problem practitioners have.**
  - Polar Express and Low-Precision/Flash-Attention: Muon's polar-decomposition subroutine, and a bf16 instability.
  - Road Less Scheduled and Scaling Beyond Fixed Durations: schedules that do not need the training length T in advance.
- **Many cited, now-canonical learning-dynamics papers were plain posters.** Examples: Central Flows, River Valley, Self-Stabilization, Why Warmup, Adam-mini. A solid poster is a realistic and valuable target. An oral needs high scores and luck: high variance is visible even among orals (WSM scored 2/6/10/10; Low-Precision scored 4/6/8/8).
- **Spotlights and orals were much scarcer at NeurIPS 2026 (≈5% vs ≈14%).** If this persists into 2027, plan for a poster and treat a spotlight as upside.

### Gaps
- Exact model and token counts for several papers are not in the abstracts and could not be checked against the PDFs, because arxiv and openreview were blocked: Road Less Scheduled, Scaling Beyond Fixed Durations, Learning Dynamics of LLM Finetuning, Adam's Secret Sauce, Scaling Collapse, D-Adaptation.
  - Unverified recollections: Scaling Beyond Fixed Durations used sub-1B (~33M–360M) LMs. Learning Dynamics of LLM Finetuning used Pythia/Qwen models of roughly 0.4–2.8B.
- ICLR 2024 statuses could not be checked because the Paper Copilot file was a stub. This covers e.g. *Small-scale proxies for large-scale Transformer training instabilities*, *Grokking as the transition from lazy to rich*, *Sophia*.
- ICLR 2022 (*What happens after SGD reaches zero loss*) is outside the data window.
- NeurIPS 2026 best papers had not been announced in any source found (as of 2026-11-26).
- The ICML 2026 orals list is not labelled in the Paper Copilot data.

## Key Question 2: Why do theory-plus-toy optimization papers get rejected, according to public OpenReview reviews?

### Takeaway
Across 1,122 ICLR 2026 and 797 ICLR 2025 decided submissions with optimization, learning-theory or learning-dynamics titles:
- **Complaints about scale ("toy", "small-scale", "realistic") appear in about half of all papers, accepted or rejected.** They are near-universal background noise rather than the deciding factor.
- **Three criticisms actually separate rejects from accepts:**
  - "limited novelty / incremental / well-known"
  - weak or unfair baselines and hyperparameter tuning
  - poor positioning against related work
- Theory-specific rejection triggers are informal or "≈" derivations, a gap between the gradient-flow or idealized analysis and practice, and "does this toy setting give new insight to the broader community?"

### Cited Findings
**How often each criticism theme appears**
- Method: regex over reviewers' "weaknesses" fields and AC meta-reviews. Subset: papers whose primary area is optimization or learning theory, or whose title has a learning-dynamics keyword. Columns give the share of papers where the theme appears. — computed from the [ICLR OpenReview dump](https://github.com/qhjqhj00/iclr-openreview-reviews)

  | Theme | ICLR 2025 meta (Rej / Acc) | ICLR 2025 any review (Rej / Acc) | ICLR 2026 meta (Rej / Acc) | ICLR 2026 any review (Rej / Acc) |
  |---|---|---|---|---|
  | Toy / small-scale / realism | 20% / 17% | 44% / 44% | 32% / 26% | 60% / 52% |
  | **Novelty / incremental** | **21% / 5%** | **32% / 15%** | **27% / 11%** | **41% / 27%** |
  | **Baselines / tuning fairness** | 18% / 11% | **38% / 26%** | 34% / 28% | **57% / 41%** |
  | **Related work / positioning** | 24% / 19% | **44% / 33%** | 24% / 25% | **50% / 38%** |
  | Strong / unrealistic assumptions | 6% / 4% | 10% / 11% | 8% / 7% | 16% / 10% |
  | Practical relevance / impact | 14% / 15% | 37% / 34% | 18% / 13% | 48% / 47% |
  | Rigor / informal theory | 15% / 13% | 25% / 20% | 20% / 20% | 36% / 32% |
  | Clarity / presentation | 43% / 37% | 72% / 63% | 45% / 41% | 65% / 59% |
  | Wants larger / billion-scale LLMs | 4% / 5% | 15% / 13% | 9% / 9% | 18% / 17% |
  | Seeds / error bars | 2% / 1% | 7% / 6% | 4% / 3% | 14% / 11% |
  | Wall-clock / overhead | 6% / 5% | 17% / 14% | 17% / 16% | 34% / 28% |

- **Sub-scores separate the tiers mainly on "contribution"** (ICLR 2025, same subset):

  | Tier | Contribution | Soundness | Presentation | Overall rating |
  |---|---|---|---|---|
  | Oral | 3.16 | 3.36 | 3.18 | 7.82 |
  | Spotlight | 2.94 | 3.12 | 3.04 | 7.35 |
  | Poster | 2.67 | 2.97 | 2.84 | 6.34 |
  | Reject | 2.27 | 2.59 | 2.54 | 4.85 |

  — computed from [Paper Copilot iclr2025.json](https://github.com/papercopilot/paperlists)
- The pattern is the same at NeurIPS 2025 (1–6 scale). Significance was oral 3.11, spotlight 2.88, poster 2.73, public rejects 2.48. Overall ratings were 4.92, 4.71, 4.34, 3.83. — [Paper Copilot nips2025.json](https://github.com/papercopilot/paperlists)

**Score bands**
- ICLR 2025, primary area "optimization": 521 submissions; 7 orals, 16 spotlights, 139 posters, 247 rejects, 109 withdrawn. Mean ratings: oral 7.8, spotlight 7.39, poster 6.36, reject 4.72. — [Paper Copilot](https://github.com/papercopilot/paperlists)
- ICLR 2025 "learning theory": acceptance was 38.6% of all submissions (46.8% excluding withdrawals); mean poster rating 6.37, reject 5.04. — [Paper Copilot](https://github.com/papercopilot/paperlists)
- ICLR 2026 (new even-number scale): "optimization" had 740 submissions and 25.8% acceptance; mean rating oral 6.25, poster 5.34, reject 3.94. "Learning theory" had 515 submissions and 36.5% acceptance. Overall ICLR 2026 acceptance was 5,351 of 19,814 (27.0%), down from 31.7% in 2025. — [Paper Copilot](https://github.com/papercopilot/paperlists)

**Excerpts from rejected or borderline theory-plus-toy papers (ICLR)**
- *SGD with Large Step Sizes Learns Sparse Features* (ICLR 2023, **rejected**; later accepted at ICML 2023):
  - "the title is too strong… The paper only showed that *empirically, a large learning rate leads to sparsity in certain restricted scenarios*."
  - "The examples are a little bit toy."
  - "neither the analysis is well-designed nor the claim is well-supported." — [OpenReview](https://openreview.net/forum?id=ipRGZ91NvG4)
- *Edge of Stochastic Stability* (ICLR 2026, **rejected** 2/4/4/6; later accepted as a NeurIPS 2026 poster). The meta-review lists:
  - "The theoretical analysis is not rigorous as the authors use ≈ in many places"
  - "The claim of edge-of-stability (EoS) phenomenon to SGD is not correct"
  - "It is not clear whether the proposed batch sharpness measure is of practical or theoretical interest"
  - "very similar to the terms in existing studies, which limits the novelty"
  - "Introduction and Background sections are too long". — [OpenReview](https://openreview.net/forum?id=hxcamgHPHe)
- *Adaptive Preconditioners Trigger Loss Spikes in Adam* (ICLR 2026, **rejected** 2/2/6/8; later accepted as an ICML 2026 poster). Experiments went up to about 187M parameters.
  - "The core condition for stability, η ≤ 2/λmax(H_t), is a well-known and fundamental result… relies on the assumption that the Hessian H_t remains constant and positive-definite."
  - "Missing experiments on real data. Only one of the experiments is done on real data." — [OpenReview](https://openreview.net/forum?id=dwx3rjWGju)
- *On the Convergence of Muon and Beyond* (ICLR 2026, **rejected**). The AC cites:
  - "(i) limited practical impact of the headline result because MVR2 requires two gradient evaluations per step"
  - "(ii) empirical evidence that remains narrow relative to the claims"
  - "(iii) theory–practice mismatch, since the theory assumes exact orthogonalization while implementations use approximations"
  - "(iv) … incremental novelty". — [OpenReview](https://openreview.net/forum?id=CPhda7grEo)
- *Provable Benefits of Sinusoidal Activation for Modular Addition* (ICLR 2026, **rejected**): "Reviewers questioned if the rigorous formalization in this specific toy setting provides sufficient new insight for the broader machine learning community." — [OpenReview](https://openreview.net/forum?id=T7yd7xEoC2)
- *Understanding Grokking: Insights from Neural Network Robustness* (ICLR 2025, **rejected** 3/5/5/5): "Limited Generality: The study is based on small-scale tasks and datasets, making it difficult to generalize findings to larger, more complex models or datasets." — [OpenReview](https://openreview.net/forum?id=IRjT0AmsDI)
- *Using SGD to Smooth Nonconvex Functions* (ICLR 2025, **rejected**): the findings "may offer limited novelty given existing knowledge about SGD." — [OpenReview](https://openreview.net/forum?id=vTRWu9zaWo)
- *Local Curvature Descent* (ICLR 2025, **rejected**): "contributions felt somewhat specialized and possibly incremental." — [OpenReview](https://openreview.net/forum?id=l9Q9GtNwkT)
- *Extending Stability Analysis to Adaptive Optimization Algorithms…* (ICLR 2025, **rejected**): "build incrementally on existing stability analyses of SGD." — [OpenReview](https://openreview.net/forum?id=9mOs2Bxd3Q)

**Excerpts from accepted papers that drew the same criticisms**
- *River Valley/WSD* (ICLR 2025 Poster). The AC accepted despite writing:
  - "The empirical results are on very small models and unlikely to generalize to real world settings. The assumptions that lead to the river valley phenomenon are not necessarily guaranteed on large models, and are not tested… it is unlikely that the contributions of this paper are practical."
  - A 3-rated review: "Results are demonstrated on very small models, with identical architectures, identical batch-sizes, and relatively small corresponding datasets."
  - Another review flagged typos and said the paper read like "an early draft". — [OpenReview](https://openreview.net/forum?id=m51BgoqvbP)
- *Central Flows* (ICLR 2025 Poster):
  - "several mathematical steps rely on informal reasoning… how to rigorously justify the time averaging step"
  - "this is not really a conference paper. Essential parts… are included in the 41-page appendix"
  - The AC asked the authors to "better integrate key derivations into the main text". — [OpenReview](https://openreview.net/forum?id=sIE2rI3ZPs)
- *Does SGD really happen in tiny subspaces?* (ICLR 2025 Poster):
  - A reviewer: "training is restricted to small subsets (e.g., 5,000 of 50,000 samples of CIFAR10) and primarily uses mean squared error loss".
  - The AC: "identifying this phenomenon and empirically verifying it are already significant contributions." — [OpenReview](https://openreview.net/forum?id=v6iLQBoIJw)
- *Saddle-to-Saddle Dynamics in Deep ReLU Networks* (ICLR 2026 Poster). The AC:
  - "main concerns centered on relevance and scope… whether the tiny-initialization 'plateau' regime is representative… whether results… under gradient flow meaningfully translate to discrete gradient descent"
  - "empirical support is limited, largely to a single MNIST setup". — [OpenReview](https://openreview.net/forum?id=B4zcoLvjw0)
- *Self-Stabilization* (ICLR 2023 Poster): "From the mathematical point of view, this paper is not strong. Assumption 4 intuitively implies self-stabilization". — [OpenReview](https://openreview.net/forum?id=nhKHA59gXz)
- *Deconstructing What Makes a Good Optimizer* (ICLR 2025 Poster): "does not introduce new algorithms or provide insights into why some evaluated algorithms work or fail; it is limited to an empirical comparison." — [OpenReview](https://openreview.net/forum?id=zfeso8ceqr)
- *WSM* (ICLR 2026 **Oral**, even with a 2-rated review): "limited novelty. The connection between LR schedules and weight averaging is well-known… the theoretical treatment in this paper is rather hand-wavy." — [OpenReview](https://openreview.net/forum?id=HhThhjKyfw)

**Resubmission outcomes**
- Of 226 rejected or withdrawn ICLR 2025 submissions with learning-dynamics or optimizer keywords, 18 reappeared under the identical title as accepted ICML 2025 or NeurIPS 2025 papers. One was an ICML 2025 Oral: *Emergence in non-neural models: grokking modular arithmetic via AGOP*, rejected at ICLR with 5/5/8.
- For ICLR 2026 the figure was 30 of 284 (ICML 2026 or NeurIPS 2026). This includes NorMuon (ICLR reject 4/4/4/6, then ICML 2026 **Spotlight**) and EoSS (then NeurIPS 2026 poster).
- Exact-title matching undercounts, because many papers are renamed. — computed from [Paper Copilot](https://github.com/papercopilot/paperlists)

### Inferences
- **Four rejection modes for a theory-plus-toy learning-dynamics paper, in rough order of how much they matter:**
  1. "Known or incremental". The mechanism is too close to existing EoS, implicit-bias or stability literature (e.g. Damian et al., Cohen et al., Wu et al.).
  2. Informal derivations presented as theorems, or a "generalizes EoS" claim that does not reduce correctly to the known special case.
  3. The toy setting does not plausibly carry over: gradient flow vs. GD, tiny initialization, MSE instead of cross-entropy, synthetic data only.
  4. Unclear presentation, or an appendix that is essential to the argument.
- **"Only toy experiments" alone rarely sinks a paper.** It appears just as often in accepted reviews. It becomes fatal when combined with (1) or (3).
- **Mitigations:**
  - Explicitly reduce to and recover known results; for EoSS, a reviewer showed the measure fails in the full-batch limit.
  - State theorem-level claims precisely.
  - Include at least one real-data, cross-entropy, discrete-step experiment that matches the theory's prediction quantitatively, not just qualitatively.
  - Write a substantive related-work section in the main text.
- **Expect noise.** Resubmission works often enough to plan for: ICLR → ICML/NeurIPS conversions of roughly 8–11% are visible even with exact-title matching. A paper with one strong champion can become an oral (WSM, Low-Precision).

### Gaps
- NeurIPS reviews themselves were not readable: openreview.net was blocked, and NeurIPS only exposes rejected papers that opt in. The analysis relies on ICLR reviews as a proxy.
- The theme percentages come from keyword regex, not manual coding, and are noisy. For example, "presentation" also matches neutral uses.

## Key Question 3: What experiment scale do 2025–2026 reviewers accept for claims about LLM training dynamics, and is a 6GB laptop GPU plus modest cloud credits enough?

### Takeaway
GPT-2-small (124M) to GPT-2-medium/large nanoGPT-style pre-training on FineWeb or OpenWebText is the de facto minimum that ICLR 2026 reviewers expect for claims about optimizers or LLM training dynamics. Some reviewers even suggest nanoGPT as "modest compute". Papers at that scale have won an oral and an honorable mention (Polar Express; Low-Precision/Flash-Attention).
- **Single-scale results get flagged even when the paper is accepted.** "single model/scale (NanoGPT 124M)" is a typical comment. A small scale sweep (about 3 sizes from roughly 20M to 400M), multiple seeds and tuned baselines matter more than going to 1B+.
- **Big compute does not guarantee acceptance.** NorMuon ran at 1.1B and 5.4B and was still rejected at ICLR 2026.
- **On the hardware:** a 6GB laptop GPU is enough for theory, toy work and ≤50M-parameter sweeps. Credible GPT-2-124M evidence needs cloud GPUs on the order of tens to low hundreds of A100/H100-hours (see Inferences).

### Cited Findings
**Comments from ICLR 2026 reviews on GPT-2/nanoGPT scale (accepted and rejected)**
- Error Feedback for Muon and Friends (**accepted**, poster): "Experiments are conducted on a single model/scale (NanoGPT 124M)." — [OpenReview](https://openreview.net/forum?id=rex7s82Iav)
- Why Low-Precision Transformer Training Fails (**Oral**): "The analysis and solution are validated only on GPT-2, leaving their effectiveness on larger models unverified." — [OpenReview](https://openreview.net/forum?id=0jHyEKHDyx)
- DNT (**accepted**): "the evaluation on GPT2-small is somewhat limited in scale and may not reflect the challenges of training modern large language models." — [OpenReview](https://openreview.net/forum?id=62pn18XmAg)
- Lions and Muons (**rejected** at ICLR 2026, then an ICML 2026 poster): "Both tasks (nanoGPT 117M parameters on Shakespeare, ResNet-18 on CIFAR-10) are small-scale." — [OpenReview](https://openreview.net/forum?id=dupltP2A1T)
- An Exploration of Non-Euclidean Gradient Descent: Muon and its Many Variants (**rejected**, then an ICML 2026 poster). The meta-review says:
  - "The experimental scope is narrow, limited to GPT-2 architectures and two datasets without testing on ViTs, ConvNets, or larger-scale LLMs (all the reviewers questioned this)"
  - "Mainstream baselines such as AdamW, Lion, Adan are missing, and compute-normalized comparisons with equal hyperparameter search budgets are not provided"
  - "Evaluation metrics are limited to validation loss". — [OpenReview](https://openreview.net/forum?id=un9AWl7llG)
- Uncritical tokens are 'critical' in pretraining (**rejected**): "All experiments use small GPT-2 models (125M) trained from scratch." — [OpenReview](https://openreview.net/forum?id=RILib7KSOs)
- Decoupling Sign and Magnitude in Optimization (**rejected**): "I realize it is difficult to obtain state-of-the-art optimizer results with limited compute, but even on relatively small models it might be feasible to present results against nanogpt speedrun, even if you benchmark using number of tokens seen rather than wall clock time." — [OpenReview](https://openreview.net/forum?id=RPly1hhiUG)
- Flatness-Aware SGLD (**rejected**): "the method should be tested on modern architectures such as small LLMs (e.g., NanoGPT)." — [OpenReview](https://openreview.net/forum?id=4tFOGcnGUd)
- Scaled Gradient Mean Subtraction (**rejected**): "pretraining a small GPT-2 like transformer on OpenWebText… would be a strong plus… I would be happy to raise my score". — [OpenReview](https://openreview.net/forum?id=UMH1bP9XhO)
- Double Descent Revisited (**rejected**), meta-review: "One reviewer suggested that extending the study to language models might be feasible with modest compute by using NanoGPT". — [OpenReview](https://openreview.net/forum?id=aHgG9Mps6A)
- Correction of Decoupled Weight Decay (**rejected**): "based on insufficient experimental evidence, i.e., they show a single run on ViT-S/16 on ImageNet and a Modded-NanoGPT run on Fineweb-edu-100B." This shows single runs are penalized. — [OpenReview](https://openreview.net/forum?id=XHXe1pGwzA)

**What accepted LLM-dynamics papers actually used**
- *River Valley/WSD* (ICLR 2025 poster): "very small models" (AC). A reviewer refers to GPT-2. — [OpenReview](https://openreview.net/forum?id=m51BgoqvbP)
- *Critical Batch Size* (ICLR 2025 poster): 85M–1.2B on C4. A reviewer still wrote: "limited to models up to 1.2B… may not fully capture scaling behaviors at larger scales… However, given the careful experimental design and clear theoretical analysis, I do not believe that these impact the validity". Another reviewer objected that weight decay was disabled. — [OpenReview](https://openreview.net/forum?id=JCiF03qnmi)
- *Polar Express* (Oral plus HM): GPT-2 on 1–10B FineWeb tokens. — [OpenReview](https://openreview.net/forum?id=yRtgZ1K8hO)
- *On the Nonlinearity of LR Scaling* (NeurIPS 2026 Spotlight): GPT-2-style 22M–407M on 5B–100B tokens. — [OpenReview](https://openreview.net/forum?id=3fy5G5iNJf)
- *How Can SignSGD Outperform SGD?* (NeurIPS 2026 Spotlight): toy linear regression with power-law spectra, plus "Language model experiments" used as a surrogate fit. — [OpenReview](https://openreview.net/forum?id=g7xKEe1njs)
- *Heavy-Tailed Class Imbalance* (NeurIPS 2024 Spotlight): language transformers, CNNs and linear models. — [OpenReview](https://openreview.net/forum?id=T56j6aV8Oc)

**Large compute is no guarantee**
- NorMuon (1.1B and 5.4B experiments) was rejected at ICLR 2026 for "No downstream task evaluations beyond validation loss", "Use of a single dataset per scale", "Lack of robustness and stability analyses with respect to hyperparameters", and "Limited algorithmic novelty and lack of new theoretical insight". It then became an ICML 2026 Spotlight. — [OpenReview ICLR](https://openreview.net/forum?id=7TeJXgr7L6); [Paper Copilot icml2026](https://github.com/papercopilot/paperlists)

### Inferences
- **Practical bar for 2026–2027 reviewers on an LLM training-dynamics claim:**
  - Decoder-only GPT-2-style models on FineWeb or OpenWebText.
  - At least 2–3 sizes (e.g. ~30M, ~124M, ~350M).
  - Tuned AdamW (and Muon, if relevant) baselines, with stated sweep budgets and weight decay on.
  - Multiple seeds on the key plots, and cross-entropy loss.
  - Ideally, a reproduction inside a known recipe (nanoGPT or modded-nanoGPT speedrun) so reviewers trust the baseline.
  - For theory-first papers the toy experiment is the core. One GPT-2 or Pythia-checkpoint "it shows up in practice" figure is usually enough to fend off "toy-only".
- **Where small compute helps:** using released checkpoints (e.g. Pythia, OLMo, open LLMs) for measurement-only papers, as *Superposition* did. This avoids pre-training costs entirely.
- **Rough compute check** (my arithmetic: FLOPs ≈ 6·N·D; throughput figures are assumptions, not measured):

  | Run | Approx. FLOPs | One H100 at ~100 TFLOP/s effective | 6GB laptop GPU at ~5–10 TFLOP/s effective |
  |---|---|---|---|
  | GPT-2-small (124M), 2.5B tokens | ≈1.9e18 | ≈5 h | ≈50–100 h |
  | GPT-2-small (124M), 10B tokens | ≈7.4e18 | ≈20 h | — |
  | 350M, 7B tokens | ≈1.5e19 | ≈40 h | — |

  - A credible 3-size, 3-seed sweep plus LR tuning therefore needs very roughly 100–500 H100-hours of cloud compute.
  - A 6GB laptop GPU realistically supports theory and toy work, ≤50M-parameter models, and Hessian or sharpness probes on small models. GPT-2-124M fits in 6GB with bf16 and small micro-batches, but one full run takes days.
  - Conclusion: the laptop alone is not enough for convincing LLM-scale evidence. The laptop plus a few hundred cloud GPU-hours is enough for a GPT-2-scale empirical section.

### Gaps
- No reviewer guideline or official statement sets a minimum scale. The evidence is the revealed preferences of individual reviewers.
- Current nanoGPT-speedrun records and cloud prices could not be checked on the web.
- NeurIPS-specific reviewer attitudes could not be read directly.

## Key Question 4: What distinguishes main-track accepts from workshop-level papers in this area?

### Takeaway
At ICLR 2025 and 2026, the gap between a poster and a reject in optimization and learning theory is about 1.5 rating points. It shows up most in "contribution" (2.67 vs 2.27) and "soundness" (2.97 vs 2.59). Main-track papers:
- name a crisp mechanism or theorem that explains a known puzzle and makes a checkable prediction;
- position it carefully against the closest prior work;
- test it on at least one realistic setting.

Workshop-level papers show a phenomenon without a mechanism, reproduce known effects, or stay in one toy setting with informal derivations. Many such papers sit in ICLR 2026 workshops; for example, Paper Copilot lists *To Use or not to Use Muon* and *TrasMuon* under Sci4DL 2026.

### Cited Findings
- Sub-score gaps (ICLR 2025, optimization/learning-theory/learning-dynamics subset): poster vs reject differ by contribution +0.40, soundness +0.38, presentation +0.30, rating +1.49. — [Paper Copilot](https://github.com/papercopilot/paperlists)
- Rejected learning-dynamics papers draw longer weakness sections than accepted ones: mean 208 words for rejects vs 164 for posters vs 140 for orals (ICLR 2025). — [Paper Copilot](https://github.com/papercopilot/paperlists)
- ICLR 2026 workshop venues (e.g. Sci4DL 2026, ICBINB, DeLTa) hosted Muon and optimizer-analysis papers, among them *To Use or not to Use Muon: How Simplicity Bias in Optimizers Matters* and *TrasMuon*. — [Paper Copilot iclr2026.json](https://github.com/papercopilot/paperlists)
- An AC accepted a phenomenon-plus-toy-theory paper on the grounds that "identifying this phenomenon and empirically verifying it are already significant contributions" (*tiny subspaces*). The phenomenon was surprising and contradicted a published claim. — [OpenReview](https://openreview.net/forum?id=v6iLQBoIJw)
- An AC rejected a toy-theory paper over whether "the rigorous formalization in this specific toy setting provides sufficient new insight for the broader machine learning community". — [OpenReview](https://openreview.net/forum?id=T7yd7xEoC2)

### Inferences
- **What lifts a paper from workshop to main track:**
  1. A claim that overturns or sharpens a widely held belief, e.g. "SGD happens in tiny subspaces" is spurious, or "EoS for SGD" is about batch sharpness.
  2. A quantitative prediction that the experiments confirm, not just qualitative "consistent with" plots.
  3. Explicit treatment of the closest prior work.
  4. At least one realistic-scale validation.
- **What lifts it further to spotlight or oral:** a unifying tool or theorem that others will reuse (e.g. central flows, decomposition frameworks, optimal polynomial iterations), or a direct practical payoff (e.g. a better Muon subroutine, schedule-free training).

### Gaps
- Workshop acceptance criteria were not systematically analyzed; workshop reviews are mostly not in the dump.

## Key Question 5: What will the NeurIPS 2027 timeline look like, and have the policies changed?

### Takeaway
NeurIPS 2026 used an abstract deadline of May 4, 2026 and a full-paper deadline of May 6, 2026 (AoE), with notification on Sep 24, 2026. If the pattern holds, NeurIPS 2027 abstracts will be due in early-to-mid May 2027 and full papers about 2–4 days later. No official 2027 call was found.

Changes observed in 2026:
- The Datasets & Benchmarks track was renamed "Evaluations & Datasets".
- The Position Paper track continued, on the same deadlines.
- A new NeurIPS 2026 Journal Track was announced on Oct 15, 2026.
- The spotlight share fell sharply.
- ICLR 2026, a neighbouring venue, desk-rejected far more papers (908 vs 70 in 2025).

### Cited Findings
- NeurIPS 2026 main track: "Abstract submission deadline: May 4, 2026 (AOE)", "Full paper submission deadline, including all supplementary materials: May 6, 2026 AOE", author notification Sep 24, 2026 (AoE). "All authors must have an OpenReview profile when submitting." — [NeurIPS 2026 CFP (search-engine summary; page not directly fetchable)](https://neurips.cc/Conferences/2026/CallForPapers); [NeurIPS 2026 Dates](https://neurips.cc/Conferences/2026/Dates)
- The Evaluations & Datasets track had the same May 4 / May 6 deadlines. The Position Paper track "also matches the main track". The Creative AI track was extended to Aug 10, 2026. — [E&D CFP](https://neurips.cc/Conferences/2026/CallForEvaluationsDatasets); [Position CFP](https://neurips.cc/Conferences/2026/CallForPositionPapers); [Creative AI CFP](https://groups.google.com/g/ML-news/c/Mm-g9eHdVOI)
- NeurIPS published a blog post titled "Announcing the NeurIPS 2026 Journal Track" (Oct 15, 2026); the contents were not readable. — [NeurIPS blog](https://blog.neurips.cc/2026/10/15/announcing-the-neurips-2026-journal-track/)
- NeurIPS published monthly newsletters in April and May 2026; the contents were not readable. — [April 2026](https://blog.neurips.cc/2026/04/22/neurips-newsletter-april-2026/); [May 2026](https://blog.neurips.cc/2026/05/29/neurips-newsletter-may-2026/)
- The NeurIPS 2026 Sejnowski-Hinton Award session is listed for Thu, Dec 10, 2026. NeurIPS 2025 awards were announced Nov 26, 2025. — [search summary](https://neurips.cc/virtual/2026/180677); [NeurIPS 2025 awards](https://blog.neurips.cc/2025/11/26/announcing-the-neurips-2025-best-paper-awards/)
- NeurIPS 2025 had a Position track with 9 orals, 31 posters and 55 public rejects; NeurIPS 2026 had 1 oral, 4 spotlights and 54 posters in it. — [Paper Copilot](https://github.com/papercopilot/paperlists)
- ICLR 2026 recorded 908 desk rejects and 5,210 withdrawals out of 19,814 submissions, vs 70 desk rejects in 2025. — [Paper Copilot](https://github.com/papercopilot/paperlists)
- ICML 2026 was held July 6–11, 2026 in Seoul. — [ICML 2026 awards (search snippet)](https://blog.icml.cc/?p=1347)

### Inferences
- **Planning for a NeurIPS 2027 main-track submission:**
  - Assume an abstract around May 3–12, 2027 and a full paper 2–4 days later.
  - Have the main experiments finished by about mid-April 2027.
  - The ICLR 2027 deadline (typically late September or early October 2026) has likely passed already.
  - ICML 2027 (deadline typically late January) is an earlier option.
  - ICLR 2027 or ICML 2027 workshops are a fallback or a way to get early feedback.
- **Policy watch items for 2027:**
  - Whether the much smaller spotlight tier stays.
  - Whether the Journal Track offers a route for long theory papers.
  - Any per-author submission caps, reciprocal-reviewing desk-reject rules or LLM-use rules.
  - Re-check the official 2027 call once it is posted.

### Gaps
- The full text of the NeurIPS 2026 CFP, the April/May 2026 newsletters and the Journal Track post could not be read; neurips.cc and blog.neurips.cc were blocked.
- Could not verify the NeurIPS 2026 LLM-use policy, reviewer-load rules, reciprocal-reviewing or desk-reject sanctions, submission caps, page limits, NeurIPS 2026 venue or location, or any NeurIPS 2027 announcement.
- Unverified recollections, from training data and not confirmed here:
  - NeurIPS 2025 deadlines were about May 11 (abstract) and May 15 (full paper), 2025.
  - NeurIPS 2025 had about 21.5k main-track submissions and about 24.5% acceptance.
  - NeurIPS 2025 required authors to serve as reviewers, with penalties for negligent reviewers.
  - NeurIPS 2025 allowed LLMs as author tools, while barring reviewers from putting submissions into non-private LLMs.
- The web-search budget for this session ran out. Further confirmation needs a follow-up search, or allowing neurips.cc, openreview.net and arxiv.org in the session's network settings.

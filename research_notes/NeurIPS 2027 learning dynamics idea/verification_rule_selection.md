# Candidate C1 novelty and scoop-risk check: does an optimizer-geometry theory of rule selection already exist?

Scope: Candidate C1 is a predictive theory, derived from optimizer norm geometry plus momentum, minibatch noise and LR schedule, of which training-consistent rule a transformer learns on ambiguous data. The geometries are ℓ2 for SGD/GD, ℓ∞ for sign descent/Adam, and spectral for Muon/Shampoo. The test tasks are McCoy-style question formation and tense reinflection, HANS-style heuristics, and spurious-correlation benchmarks.

Search date: 2026-11-27. Evidence base:

**arXiv full texts.** I downloaded the PDFs through arxiv.org/pdf, extracted the text with pdftotext, and read the intro, conclusion and limitations plus targeted passages. Papers checked this way: 2610.00403, 2611.19477, 2606.09658, 2610.02798, 2603.00742, 2610.16868, 2606.08388, 2602.16340, 2502.04664, 2505.24022, 2510.22980, 2510.23804, 2609.32270, 2509.26030, 2404.16367, 2305.18741, 2001.03632, 2412.04619, 2511.03547, 2610.30960 and 2602.09992. I downloaded the following but checked them only at abstract level, plus keyword counts over the body: 2610.20112, 2602.05725, 2603.26554, 2611.01929, 2602.11557, 2610.18294, 2606.30444, 2611.04465 and 2610.11309.

**arXiv API sweep.** Three sweeps with 125 query phrasings, restricted to submissions from 2024-01-01 to 2026-11-30. They returned about 1,150 unique records. Note that the API searches titles and abstracts only, not full text.

**OpenReview API sweep.**
- ICLR 2027 submissions: 40 search terms, 816 unique forums.
- ICLR 2026, NeurIPS 2026 and ICML 2026: 27 terms each.
- Cross-venue search: 17 terms.
- ACL ARR 2026 and COLM 2026: 4 terms each.

OpenReview `notes/search` is a fuzzy relevance search capped at the top 50 results per term, so it is not exhaustive. The `notes?invitation=...` listing and all OpenReview PDF downloads returned "ChallengeRequiredError" (403). **All ICLR 2027 submission content below is therefore abstract-only.**

**Blocked sources.** The blog maincodemax.github.io was blocked by the egress proxy (403). Semantic Scholar's API returned nothing.

---

## 1. What do the closest named prior papers establish, and what do they leave open? (full-text verification)

### Takeaway
None of the named papers studies rule selection on syntactic or heuristic tasks, and none gives a single geometry-to-rule predictor across SGD, sign/Adam and Muon. Each covers one piece:
- feature-learning order or rate (Muon learns in parallel, GD sequentially, sign GD depends on the basis);
- margins in a norm (ℓ2, ℓ∞, spectral, or Frobenius for practical Muon);
- the effect of noise (small batches restore Muon's simplicity bias);
- empirical "optimizer-dependent rule acquisition" in shallow MLPs.

Their claims about which optimizer is more shortcut- or spurious-prone conflict, and two of the papers say outright that the answer depends on the data.

### Cited Findings

**Ruan, F. Zhang, S. Wang, S. Zhang, "Muon Learns More Robust and Transferable Features than Adam" (arXiv 2606.09658, Jun 2026; Yale/NUS/CAS).** Full text.
- *Theory.* In a one-layer classification model with multi-component features (a shared block component plus a class-specific component), as m, n → ∞:
  - Theorem 5.2: at the first time each optimizer reaches loss ≤ ε, for every ε ∈ (0, log C), Muon has a strictly larger average margin than Adam. Muon also beats GD, except at exponentially small losses.
  - Theorem 5.3: Muon has a strictly higher effective rank of representations, under the same conditions.
- *Empirics.* ImageNet-C, a new FineWeb10B-C corruption benchmark, and transfer to downstream tasks, across CNNs, ViTs and causal transformers. The comparison uses a **matched-budget protocol, not matched loss** ("each optimizer's learning rate and scheduler are tuned independently").
- *Stated limitation:* only LLMs and vision classifiers.
- *What I checked:* the body has no spurious-correlation, shortcut, syntax or rule-selection experiments (keyword counts: "spurious" 0, "shortcut" 0).
- *Left open:* which of two competing rules is selected.
- [arXiv 2606.09658](https://arxiv.org/abs/2606.09658)

**X. Li, Q. Di, Y. Cao, Q. Gu, "Muon Learns Facts Better: Understanding the Role of Spectral Orthogonalization" (arXiv 2610.02798, Oct 2026; UCLA/HKU; ICLR 2027 submission 3eCpXmHlq3).** Full text.
- *Setup:* factual recall (subject, relation) → answer, using a single-head linear transformer with merged K-Q and O-V weights, analysed on an invariant manifold. Gradient flow (GF) stands in for GD, spectral GF for Muon, sign GF for Adam.
- *Learning-time ratio* (subject vs relation): Θ̃(√(S/R)) under GF versus Θ̃(1) under spectral GF.
- *Error decay:* 1/(T log T) under GF versus exp(−poly(T)) under spectral GF.
- *Equivariance:* GF and spectral GF are equivariant to orthogonal transforms of the token embeddings; sign GF is not. Depending on the embedding, sign GF can show no feature separation, a large separation phase, or a *reversed learning order*.
- *Schedule:* handled only through time reparameterization (Appendix A).
- *Stated limitations:* simple data model, linear attention on the invariant manifold, full gradients, continuous time.
- *Left open:* which rule ends up being used. The paper is about learning *order and speed* between two components that are both needed.
- [arXiv 2610.02798](https://arxiv.org/abs/2610.02798); [OpenReview 3eCpXmHlq3](https://openreview.net/forum?id=3eCpXmHlq3)

**Muon associative-memory papers.** Mostly abstract level, plus the conclusion of the first.
- *ICLR 2026:* S. Wang, F. Zhang, J. Li, C. Du, C. Du, T. Pang, Z. Yang, M. Hong, "Muon Outperforms Adam in Tail-End Associative Memory Learning" (arXiv 2509.26030; OpenReview twbMFL0DMp, ICLR.cc/2026/Conference).
  - Muon's advantage comes from the VO attention and FFN "associative memory" parameters.
  - Muon gives a more isotropic singular spectrum and learns tail classes better under heavy-tailed data.
  - The conclusion frames this as "balanced and effective learning of tail classes".
  - [arXiv 2509.26030](https://arxiv.org/abs/2509.26030); [OpenReview twbMFL0DMp](https://openreview.net/forum?id=twbMFL0DMp)
- *ICML 2026:* B. Li, K. Wang, H. Zhong, P. Lu, L. Wang, "Muon in Associative Memory Learning: Training Dynamics and Scaling Laws" (arXiv 2602.05725).
  - GD learns frequency components at imbalanced rates; Muon is faster and more uniform.
  - Exponential speedup in the noiseless case, and a better scaling law under power-law noise.
  - Muon acts as an implicit preconditioner. A coordinate-wise sign preconditioner can match it only under oracle conditions.
  - [arXiv 2602.05725](https://arxiv.org/abs/2602.05725); [OpenReview tn00ERVdgL](https://openreview.net/forum?id=tn00ERVdgL)
- *NeurIPS 2026:* J. Kim, E. Nichani, D. Wu, A. Bietti, J. D. Lee, "Sharp Capacity Scaling of Spectral Optimizers in Learning Associative Memory" (arXiv 2603.26554). Muon's storage capacity is much larger than SGD's, matches Newton's method, and saturates at a larger critical batch size.
  - [arXiv 2603.26554](https://arxiv.org/abs/2603.26554); [OpenReview oNlQTzdbf5](https://openreview.net/forum?id=oNlQTzdbf5)
- *Left open by all three:* capacity and speed across frequency classes, not which of several *competing consistent rules* is chosen.

**Dragutinović, Y. Zhang, Ranganath, "To Use or not to Use Muon: How Simplicity Bias in Optimizers Matters" (arXiv 2603.00742; NYU and Gatsby/UCL).** Full text.
- *Venue correction:* this is **not an ICLR 2026 main-track paper.** It is a Sci4DL 2026 workshop paper (ICLR 2026 workshop, OpenReview GsZtgQf3IM) and an ICLR 2027 submission (e0JZEibtrY). Earlier notes calling it "ICLR 2026" should be read as "ICLR 2026 workshop".
- *Theory:* simplified Muon on deep linear networks and on multi-head linear attention. Muon learns all features or heads *simultaneously*; GD learns them one by one, in order of strength.
- *Spurious MNIST pixel experiment:* SGD beats Muon at low spurious intensity, and the order reverses at high intensity. The authors write that "there is not a fixed optimizer better with spurious features; data properties also play a key role".
- *"Cycle task" (two-layer softmax transformer, next-token prediction over cyclic sequences with held-out skips):* SGD extrapolates to the unseen skip; Muon does not.
- *Curriculum:* data curriculum did not help Muon; a curriculum on the order of weight learning did (App. E.2).
- *Left open:* larger scale, language tasks, and any predictive rule-choice criterion.
- [arXiv 2603.00742](https://arxiv.org/abs/2603.00742); [OpenReview e0JZEibtrY](https://openreview.net/forum?id=e0JZEibtrY); [OpenReview GsZtgQf3IM](https://openreview.net/forum?id=GsZtgQf3IM)

**Jacobs & Burkholz, "From Parallel to Sequential: Small-Batch Noise Restores Simplicity Bias of Muon" (arXiv 2610.16868; CISPA).** Full text. Also at the NeurIPS 2026 OPT workshop (tCNXvqBCgv) and an ICLR 2027 submission (FK21WImMbT).
- *Mechanism:* when gradients are small relative to noise, E[msign(G+ξ)] ≈ c(σ)·G. This restores gradient-flow-like *sequential* learning.
- *Implicit regularizer:* derived for noisy spectral descent in deep linear models. In the diagonal restriction it is of L_{1+1/L} type at depth L, versus L1 for gradient flow.
- *Experiments:* matrix reconstruction, ViTs and LLMs; smaller batches give lower effective rank.
- *Authors' future work:* structured noise, nonlinear architectures, other matrix optimizers.
- [arXiv 2610.16868](https://arxiv.org/abs/2610.16868); [OpenReview FK21WImMbT](https://openreview.net/forum?id=FK21WImMbT); [OpenReview tCNXvqBCgv](https://openreview.net/forum?id=tCNXvqBCgv)

**"Where Muon's Advantage Lives" — Twelftree, Lemphers, Zeyu Zhang, Yue Yang.** MOSS@COLM 2026 (OpenReview j9bpNGbHDS); the extended version is ICLR 2027 submission AucrW2mO1S ("Same Features, Different Geometry: Localizing Muon's Advantage to the OV Circuit"). Abstract only: the blog was blocked and the OpenReview PDF was challenge-gated.
- On a 124M GPT-2-class model, top-k SAE feature agreement between Muon and AdamW (0.599) "meets the AdamW seed ceiling (0.594)".
- Muon is more seed-reproducible (0.618).
- Applying Muon only to W_V W_O recovers most of the loss gain. Applying it to W_Q W_Kᵀ raises stable rank but recovers neither the loss nor the reproducibility gain.
- *Implication:* at the SAE-feature level, the optimizer changed "how" features are stored more than "what" features are learned.
- [OpenReview j9bpNGbHDS](https://openreview.net/forum?id=j9bpNGbHDS); [OpenReview AucrW2mO1S](https://openreview.net/forum?id=AucrW2mO1S)

**Fan, Schmidt, Thrampoulidis, "Implicit Bias of Spectral Descent and Muon on Multiclass Separable Data" (arXiv 2502.04664; NeurIPS 2025 spotlight).** Full-text conclusion.
- Gives margin-convergence rates for normalized steepest descent (NSD) and normalized momentum descent (NMD) under entry-wise and Schatten-p norms. Spectral GD and Muon converge to the spectral max margin; sign descent to the max-norm margin; GD to the 2-norm margin. The analysis extends to Adam.
- The authors list as *future work* extending to nonlinear models and self-attention, and "identifying specific scenarios where margin maximization with respect to norms other than Frobenius leads to better generalization". In other words, which margin gives better generalization is explicitly left open.
- [arXiv 2502.04664](https://arxiv.org/abs/2502.04664)

**Gronich & Vardi, "The Implicit Bias of Adam and Muon on Smooth Homogeneous Neural Networks" (arXiv 2602.16340; ICML 2026).** Full-text conclusion.
- Under a decaying LR, momentum steepest descent (Muon, MomentumGD, Signum) is approximately steepest descent and is biased toward KKT points of the matching margin problem. Adam without ε goes to ℓ∞. Muon-Signum and Muon-Adam give hybrid norms.
- *Open:* non-smooth (ReLU) models need the strong trajectory assumption T3, and the result assumes directional convergence.
- [arXiv 2602.16340](https://arxiv.org/abs/2602.16340); [OpenReview DpIc1cpNKG](https://openreview.net/forum?id=DpIc1cpNKG)

**Gronich & Vardi follow-up, "Watch Your Step: Adam's Margin Maximization Bias Depends on the Learning Rate Schedule" (arXiv 2611.01929, Nov 2026).** Abstract level.
- For a schedule t^α with α > 1/L − 1/2, Adam has *no* trajectory-independent margin bias on deep linear networks. Instead it maximizes a trajectory-dependent weighted-ℓ2 margin.
- ℓ∞ bias appears only in an intermediate regime, conditionally.
- [arXiv 2611.01929](https://arxiv.org/abs/2611.01929)

**Wu, Mansouri, Zhu, "From Spectral to Frobenius: When Muon Loses Its Spectral Implicit Bias" (arXiv 2610.20112).** Abstract level.
- With finite Newton–Schulz (NS) iterations and a positive stabilizer, Muon selects the *Frobenius* max-margin direction. This holds for both EMA and Nesterov momentum.
- Some NS polynomials reach neither margin.
- Letting the NS iteration count grow logarithmically recovers the spectral bias.
- Separately, ICLR 2027 submission xlTp5bnQa2, "Implicit Bias of Muon with Finite Newton–Schulz Iterations", gives a margin bound with a "path-weighted distortion" term. Whether the two are the same work is unknown (the submission is anonymous).
- [arXiv 2610.20112](https://arxiv.org/abs/2610.20112); [OpenReview xlTp5bnQa2](https://openreview.net/forum?id=xlTp5bnQa2)

**Beneventano, Abdelmoneum, Poggio, "The Spectral Dynamics and Noise Geometry of Muon" (arXiv 2606.08388; MIT).** Full-text discussion. Its ICLR 2027 submission was withdrawn (dNTrWDpSWf).
- The polar update is the one-step entropy-maximizing bounded update.
- Muon's distinguished state is a *flat spectrum*, not nuclear-norm low rank.
- Muon beats AdamW in small NanoGPT, but "in a matched small-ViT control, the ranking reverses".
- *Limitation stated by the authors:* the theorems cover the projected self-polar flow, not literal Muon.
- [arXiv 2606.08388](https://arxiv.org/abs/2606.08388); [OpenReview dNTrWDpSWf](https://openreview.net/forum?id=dNTrWDpSWf)

**Vasudeva, Lee, Sharan, Soltanolkotabi, "The Rich and the Simple: On the Implicit Bias of Adam and SGD" (arXiv 2505.24022; NeurIPS 2025).** Full text.
- In two-layer ReLU nets on Gaussian clusters, GD gives a linear boundary with a suboptimal margin (simplicity bias). Adam gives a nonlinear boundary closer to Bayes-optimal.
- Adam has better worst-group accuracy on Waterbirds, CelebA, MultiNLI and CivilComments, plus Dominoes and Boolean features.
- Future work: other architectures.
- [arXiv 2505.24022](https://arxiv.org/abs/2505.24022)

**DePavia, Charisopoulos, Willett, "How do simple rotations affect the implicit bias of Adam?" (arXiv 2510.23804).**
- Even small rotations of the data can make Adam lose its richness bias and become worse than GD.
- An orthogonal reparameterization restores equivariance.
- This is effectively **a published version of C1's "rotation flips Adam but not SGD/Muon" causal test**, though not on rule-selection tasks.
- [arXiv 2510.23804](https://arxiv.org/abs/2510.23804)

**Vasudeva, Deora, Zhao, Sharan, Thrampoulidis, "How Muon's Spectral Design Benefits Generalization: A Study on Imbalanced Data" (arXiv 2510.22980; ICLR 2026, OpenReview YzjS4jcfmS).** Full text, relevant sections.
- SpecGD learns all principal components at equal rates, while GD learns dominant components first.
- The paper explicitly maps group imbalance onto spectral components: "spurious features (e.g., color) act as the dominant spectral component, while core features (e.g., digit shape) are less dominant."
- On Colored-MNIST and MNIST-CIFAR Dominoes (ResNet-34; SGD, Adam, Shampoo, Muon), "Muon learns core features faster" and has better worst-group accuracy.
- *This is the closest existing geometry-based prediction of core vs shortcut adoption*, but it is restricted to vision and imbalanced groups.
- [arXiv 2510.22980](https://arxiv.org/abs/2510.22980); [OpenReview YzjS4jcfmS](https://openreview.net/forum?id=YzjS4jcfmS)

**Implicit bias of Adam, sign or spectral methods in attention and transformers.**
- Vasudeva, Deora, Thrampoulidis, "Implicit Bias and Fast Convergence Rates for Self-attention" (arXiv 2402.05738): normalized GD and Polyak step for the key-query matrix converge toward the attention max-margin W_mm. Abstract level. [arXiv 2402.05738](https://arxiv.org/abs/2402.05738)
- B. Li et al., two-layer transformers with SignGD (arXiv 2410.04870): fast convergence but poor generalization on noisy data, and "Adam behaves similarly". [arXiv 2410.04870](https://arxiv.org/abs/2410.04870)
- Wu, Yang, Huang, S. Li, "Theoretical Analysis of Muon on Transformers for Next-Token Prediction" (arXiv 2611.04465): in the preprocessing phase the normalized spectral margin is optimal after every update; nonasymptotic margin-gap rates; a generalization guarantee for unseen contexts. Abstract level. [arXiv 2611.04465](https://arxiv.org/abs/2611.04465)
- ICLR 2027 submission Fpevb9ga4I, "Implicit Bias of Factorwise Spectral Optimization in Self-Attention": per-head Muon on separate K and Q factors selects the width-h margin given by the Ky Fan norm. Abstract only. [OpenReview Fpevb9ga4I](https://openreview.net/forum?id=Fpevb9ga4I)

**Zhang & Liu, "The Conflict Between Logic and Memory: Training Conditions for Optimizer-Dependent Rule Acquisition" (arXiv 2610.00403, Sep–Oct 2026).** Full text. This is the *closest by title*.
- *Setup:* a single-hidden-layer ReLU MLP (3124→256→2). It compares SGDM, Adam and Muon, and extends to 20 optimizer configurations.
- *Tasks:* composite synthetic tasks (distributed votes against a concentrated cue, staged higher-order targets with nuisance inputs, rare pairwise modes) and strict parity of orders 1–20.
- *Findings:*
  - Baseline rare-mode accuracy is SGDM 85.86, Adam 71.88, Muon 86.81.
  - In the vote task, Muon relies most on the cue: reflecting the cue flips 74.14% of its predictions, and its accuracy on cue-conflicting examples is 24.72%.
  - Muon's roughly 12-point rare-mode advantage over SGDM disappears when background connections are frozen.
  - On parity, the optimizers separate at orders 9–11. At order 10 the accuracies are 84.78/78.14/74.96 (SGDM/Adam/Muon).
- *Explicitly non-predictive:* "none of these update formulas assigns a fixed logical order to an optimizer". Cue dependence "does not define a fixed optimizer trait".
- *No transformers, no language tasks, no geometry-based prediction.*
- [arXiv 2610.00403](https://arxiv.org/abs/2610.00403)

**Sager, Grewe, Vilimelis Aceituno, Stadelmann, "Grokking Can Be Steered: Selecting Desirable Solutions By Choice Of Learning Rule" (arXiv 2611.19477, 14 Nov 2026; ICLR 2027 submission DUWf4gSPz7).** Full text.
- On modular addition, every learning rule that groks finds the *same* Fourier algorithm. What the learning rule changes is *circuit size*.
- Per-neuron normalization (Nero) gives distributed circuits. "Adam and seven others, including RMSProp, Muon, and Shampoo" keep small, concentrated circuits.
- Per-neuron credit equalization raises the effective neuron count from about 154 to 254 of 256.
- Concentrated circuits transfer about 2× faster to a recombination task.
- The appendix includes a transformer with a wide MLP.
- *Selects the implementation, not the rule.* [arXiv 2611.19477](https://arxiv.org/abs/2611.19477); [OpenReview DUWf4gSPz7](https://openreview.net/forum?id=DUWf4gSPz7)

**Hashimoto, Braun, Imaizumi, "Overfitting of Spectral Gradient Descent: How Matrix Geometry shapes Generalization and Implicit Bias" (arXiv 2609.32270; ICLR 2027 submission 5FZ44x5JAf).** Full-text discussion.
- Rank-one sample-specific "shortcuts" enable memorization.
- *Collapsed* shortcuts (a shared singular direction) favor SpecGD; *dispersed* shortcuts favor GD. "Reorganizing the same memorization features across singular directions can reverse the relative performance of GD and SpecGD."
- The authors suggest extending the dual analysis to SignGD.
- This is an **a priori, geometry-derived prediction of when spectral vs Euclidean descent memorizes** — a direct partial instance of C1 for memorization vs signal, in a linear matrix model.
- [arXiv 2609.32270](https://arxiv.org/abs/2609.32270); [OpenReview 5FZ44x5JAf](https://openreview.net/forum?id=5FZ44x5JAf)

### Inferences
- The "optimizer selects among training-consistent solutions" framing is well occupied. The ingredients C1 wanted to combine all appear in separate 2025–2026 papers:
  - ℓ2/ℓ∞/spectral margin limits (2502.04664, 2602.16340);
  - schedule dependence (2611.01929, 2609.33904);
  - noise dependence (2610.16868, 2602.11557, 2510.26303);
  - finite-NS dependence (2610.20112);
  - basis-rotation sensitivity of sign/Adam (2510.23804, 2610.02798, 2610.11309);
  - feature-rate equalization by Muon (2510.22980, 2603.00742).
- What is missing is (i) a mapping from these to *which discrete rule* wins on rule-ambiguous tasks, and (ii) any test on syntax or heuristic tasks.
- The literature disagrees on "Is Muon more or less shortcut-prone?":
  - *less* (2510.22980, 2606.09658);
  - *it depends on spurious strength* (2603.00742);
  - *most cue-dependent in one MLP task, not in another* (2610.00403);
  - *reverses with shortcut geometry* (2609.32270).
  A unifying predictor therefore has a real reconciling job to do, and three of these papers already point to "data geometry decides" as the answer.

### Gaps
- I could not read the full text of any ICLR 2027 submission: OpenReview PDFs were challenge-gated.
- The maincodemax.github.io blog was blocked (403). Its content is represented only by the MOSS@COLM/ICLR 2027 abstracts.
- For 2610.20112, 2602.05725, 2603.26554, 2611.01929, 2602.11557 and 2611.04465, my verification is abstract plus keyword-count level, not a full read of their theorems.

---

## 2. Has anyone compared SGD, Adam, sign descent and Muon (at matched loss) on hierarchical-vs-linear or HANS-style rule selection in transformers, or given and validated an a priori geometry-to-rule theory?

### Takeaway
I found no comparison across optimizers on question formation, tense reinflection, structural grokking, subject-verb agreement or HANS heuristics, in any venue or preprint, matched loss or otherwise. Every hierarchical-generalization paper I read in full fixes Adam/AdamW at lr 1e-4. The only optimizer signals in that literature are incidental remarks:
- McCoy et al. (2020) note that LR "can qualitatively affect generalization" and leave it for future work;
- DuSell & Cotterell (2025) report in a footnote that AdamW weakened hierarchical generalization.

A priori geometry-to-solution theories that are validated do exist, but only for other targets:
- GD-vs-Adam length generalization in attention (ICLR 2027 submission);
- GD-vs-SpecGD memorization reversal by shortcut geometry;
- GD max-margin causing shortcut use;
- Muon spectral balancing favoring core features.

### Cited Findings
- **Ahuja et al., "Learning Syntax Without Planting Trees" (TACL 2025).** Uses only "the Adam optimizer ... with a learning rate of 0.0001, following Murty et al. (2023a)" and batch size 8. Hierarchical generalization is attributed to the *training objective* (language modeling) and to a Bayesian simplicity account. Pruning shows that subnetworks for both generalizations co-exist. The optimizer is not varied. — [arXiv 2404.16367](https://arxiv.org/abs/2404.16367)
- **Murty, Sharma, Andreas, Manning, "Grokking of Hierarchical Structure in Vanilla Transformers" (ACL 2023).** Uses AdamW (β1 0.9, β2 0.999, ε 1e-7), lr ∈ {1e-4, 5e-5, 1e-5}. Finds an inverted-U in depth and cites weight norm and weight decay as important for grokking. Does not compare optimizers. — [arXiv 2305.18741](https://arxiv.org/abs/2305.18741)
- **McCoy, Frank, Linzen, "Does syntax need to grow on trees?" (TACL 2020).** "It also appears that the learning rate and hidden size can qualitatively affect generalization... we leave the characterization of their effects for future work." This acknowledgment that training hyperparameters affect rule choice has been unresolved since 2020. — [arXiv 2001.03632](https://arxiv.org/abs/2001.03632)
- **Qin et al., "Sometimes I am a Tree" (EMNLP 2025).** Question formation and tense inflection. Data complexity (center embedding) and diversity determine hierarchical vs linear rules, and intermediate regimes are unstable across seeds. Uses Adam with lr 1e-4 and linear decay only. The paper notes that "hyperparameters, architecture, and optimizer all shape model outcomes" but does not vary the optimizer. — [arXiv 2412.04619](https://arxiv.org/abs/2412.04619)
- **DuSell & Cotterell, "Bearing Syntactic Fruit with Stack-Augmented Neural Networks" (arXiv 2511.03547, v2 Jun 2026).** Footnote 4: "We found that using AdamW (Adam with weight decay) resulted in generally weaker, not stronger, hierarchical generalization." This is the only optimizer-dependence observation on McCoy-style tasks I found. It is incidental and not studied. — [arXiv 2511.03547](https://arxiv.org/abs/2511.03547)
- **Yamaguchi et al., "Once a Tree, Always a Tree?" (EMNLP 2026).** Cross-lingual poverty-of-stimulus. Uses fixed hyperparameters (lr 5e-4, cosine, weight decay 0.1); the optimizer is not varied. — [arXiv 2610.30960](https://arxiv.org/abs/2610.30960)
- **Yang et al., "A Unified Assessment of the Poverty of the Stimulus Argument" (2026).** Fixed lr 1e-4, linear schedule, weight decay 0.1. — [arXiv 2602.09992](https://arxiv.org/abs/2602.09992)
- **ICLR 2027 submission k7U6i2lQY9, "Implicit Bias of Optimizers Guides Length Generalization in Forgetting Attention"** (abstract only). *The closest a priori, validated optimizer-to-rule theory in attention I found.*
  - Setup: a key-value reassignment task in a two-layer attention model with a forget gate. The two competing solutions are a recency bias and correct latest-value retrieval.
  - GD with a 1/t schedule generalizes only up to two records beyond the training distance, and fails beyond that.
  - Adam (ε = 0 on scalars, positive on embeddings) guarantees a retrieval distance proportional to its cumulative LR.
  - "SGD inherits GD's cutoff with increasing batch sizes"; controlled experiments isolate ε.
  - [OpenReview k7U6i2lQY9](https://openreview.net/forum?id=k7U6i2lQY9)
- **Hashimoto, Braun, Imaizumi (arXiv 2609.32270).** Derives a priori, from shortcut geometry (collapsed vs dispersed), when SpecGD vs GD memorizes, and validates it numerically. — [arXiv 2609.32270](https://arxiv.org/abs/2609.32270)
- **Puli, Zhang, Wald, Ranganath, "Don't blame Dataset Shift! Shortcut Learning due to Gradients and Cross Entropy" (NeurIPS 2023).** In a linear perception task, default ERM's max-margin preference makes models depend on the shortcut even when the stable feature alone is perfect. Proposes uniform-margin losses (MARG-CTRL). This is the GD/ℓ2-only ancestor of a "margin geometry predicts shortcut" theory. Abstract level. — [arXiv 2308.12553](https://arxiv.org/abs/2308.12553)
- **"Implicit Regularization of SGD Reduces Shortcut Learning" (ICLR 2026, CPdAB7H8mU).** Large-LR, small-batch SGD reduces reliance on spurious features; GD "may even exacerbate shortcut reliance". Proved in linear models. This covers C1's "minibatch noise" sub-claim for SGD. Abstract level. — [OpenReview CPdAB7H8mU](https://openreview.net/forum?id=CPdAB7H8mU)
- **LaBonte & Muthukumar, "SGD Provably Prioritizes a Shortcut Spurious Feature in the XOR Model" (NeurIPS 2026).** SGD learns a linear spurious feature first and exponentially fast, and this inhibits learning the XOR signal. Covers SGD only. — [arXiv 2606.30444](https://arxiv.org/abs/2606.30444)
- **Matched-loss comparisons.**
  - 2606.09658 does matched-loss *theory*, but its empirics are matched-budget.
  - Zhang et al., "The Anatomy of Implicit Bias" (arXiv 2607.07156) proposes a "collapse–persistence analysis under matched training loss" for optimizer factors, on non-syntactic tasks (abstract).
  - Neither touches syntax.
  - [arXiv 2606.09658](https://arxiv.org/abs/2606.09658); [arXiv 2607.07156](https://arxiv.org/abs/2607.07156)
- **Wang, F. Zhang et al., "Why Muon Outperforms Adam: A Curvature Perspective" (arXiv 2606.04662).** Uses *Zipf-PCFG grammar data*, but only to study curvature (normalized directional sharpness), not which grammatical rule is learned. Abstract level. — [arXiv 2606.04662](https://arxiv.org/abs/2606.04662)

### Inferences
- The specific comparison C1 needs — SGD/sign/Adam/Muon on McCoy/Murty/Ahuja tasks and HANS-style heuristics, at matched training loss, with a pre-registered geometric prediction — **has not been published or submitted** in any venue the APIs cover. Confidence is moderate-high for arXiv and ICLR 2027 titles and abstracts, and lower for buried ablations (see Gaps).
- k7U6i2lQY9 shows that a reviewer-credible form of C1 already exists for one ambiguous-generalization target, length generalization in attention. C1 should cite it and distinguish itself: syntax and heuristics, Muon and spectral geometry, a general rule-cost criterion rather than one task-specific separation.
- The DuSell & Cotterell footnote and the McCoy 2020 remark are useful motivating evidence that optimizer and regularization settings do change hierarchical rule choice in practice.

### Gaps
- My sweeps search titles and abstracts (arXiv) or fuzzy top-50 relevance (OpenReview). A paper that varies the optimizer only as an appendix ablation on question formation would be missed. The DuSell footnote was found only through a full-text read.
- I did not search the ACL Anthology directly. I covered ACL ARR 2026 and COLM 2026 through OpenReview only; Semantic Scholar was unreachable.
- I could not check whether k7U6i2lQY9 includes Muon or sign descent beyond its abstract (PDF gated).

---

## 3. What does the systematic arXiv sweep (2024 – Nov 2026) find?

### Takeaway
125 phrasings returned about 1,150 unique records. Filtering for an optimizer term combined with a rule-selection term left about 90 relevant papers. **Zero** concern hierarchical-syntax or HANS-style rule selection under different optimizers. The nearest clusters are:
- (a) implicit bias of steepest descent and margins;
- (b) Muon feature-learning rates and simplicity bias;
- (c) shortcut and spurious-feature dynamics, usually for a single optimizer;
- (d) a few direct "the optimizer selects the solution" empirical papers on non-linguistic tasks.

### Cited Findings
Phrasings used included: optimizer + hierarchical generalization / syntactic generalization / inductive bias + syntax / shortcut learning / simplicity bias / spurious correlations / OOD / rule + ambiguous / grammar / compositional / length / systematic generalization / matched training loss / feature competition / underspecification; Muon + spurious / implicit bias / grokking / memorization / feature learning / associative memory / inductive bias / in-context learning / shortcut / out-of-distribution / reasoning; and exact phrases such as "question formation", "tense reinflection", "structural grokking", "poverty of the stimulus", "linear rule" + hierarchical, "subject-verb agreement", "sign descent", "spectral gradient descent" and "normalized steepest descent".

Results:
- Narrow syntax-by-optimizer queries returned nothing relevant. Examples:
  - `optimizer AND "syntactic generalization"` → 1 irrelevant hit;
  - `"tense reinflection"` → 0;
  - `optimizer AND heuristics AND HANS` → 1 irrelevant hit;
  - `"grammar induction" AND optimizer` → only Structural Optimization Ambiguity in neural grammar induction (2407.16181), which is about the objective, not the optimizer.
  - [arXiv 2407.16181](https://arxiv.org/abs/2407.16181)

Most relevant new arXiv items, beyond those in Q1–Q2:
- **Zhang & Liu, "When the Preconditioning Exponent Turns Negative" (arXiv 2609.30271).** On a four-environment task with stable, spurious and dense features, the Adam-like preconditioning exponent p that maximizes cross-environment accuracy falls linearly with log η. Lower p reduces the learned ratio of spurious to stable weights. — [arXiv 2609.30271](https://arxiv.org/abs/2609.30271)
- **Kim, Song, Yun, "From Geometry to Generalization: Why Row Normalization Can Beat Adam and Muon" (arXiv 2610.11309; ICLR 2027 K6YNRA19N4).** Row normalization provably beats full-batch Adam and exact-SVD Muon in population accuracy on Gaussian clouds, because Adam's coordinate-wise and Muon's spectral geometries "introduce nonvanishing distortions". Rotations change Adam's ranking. Abstract level. — [arXiv 2610.11309](https://arxiv.org/abs/2610.11309)
- **Baek, Song, Yun, "Implicit Bias of Per-sample Adam on Separable Data" (arXiv 2510.26303; ICLR 2026).** Incremental Adam can converge to the ℓ2 max margin, whereas Signum stays ℓ∞ for any batch size. — [arXiv 2510.26303](https://arxiv.org/abs/2510.26303)
- **J. Li, X. Tang, D. Zou, "The Implicit Bias of Steepest Descent with Mini-batch Stochastic Gradient" (arXiv 2602.11557; ICML 2026).** Characterizes how batch size, momentum and variance reduction shape the max-margin limit under entry-wise and Schatten-p norms. Batch-size-one steepest descent without momentum has "a fundamentally different bias". — [arXiv 2602.11557](https://arxiv.org/abs/2602.11557)
- **C. Fan & Szepesvári, "On the Two Faces of Adam in Separable Linear Classification" (arXiv 2609.33904; ICLR 2027 tic76oBPmy).** With small ε > 0, Adam first nearly maximizes the max-norm margin and reaches Euclidean-margin behaviour only much later. The paper connects this to grokking and reverse grokking. — [arXiv 2609.33904](https://arxiv.org/abs/2609.33904)
- **Habani, Refael, Lindenbaum, "Which Optimizer Leaks Most?" (arXiv 2610.18294).** The KKT fingerprints of SGD, Adam and Muon differ: Adam's ℓ∞ conditions encode only sign and argmax patterns. This is about privacy, but it is another "optimizer geometry → different solution" paper. — [arXiv 2610.18294](https://arxiv.org/abs/2610.18294)
- **Singh, Mishra, Raut, "Relative Positions Generalize, Absolute Positions Memorize" (arXiv 2607.18759).** An implicit-bias account of length generalization in attention, varying the positional encoding rather than the optimizer. — [arXiv 2607.18759](https://arxiv.org/abs/2607.18759)
- **Stupariu & Manolache, "How the Optimizer Shapes Learned Solutions in Equivariant Neural Networks" (arXiv 2605.27662).** Muon vs Adam on point-cloud and molecular tasks; Hessian and rank analysis. — [arXiv 2605.27662](https://arxiv.org/abs/2605.27662)
- **Y. Wang, "The Active Ingredient in Muon's Grokking" (arXiv 2607.20512).** Orthogonalization, not spectral-norm constraint, drives Muon's grokking speedup. Fewer NS steps make the grokked solution fragile. — [arXiv 2607.20512](https://arxiv.org/abs/2607.20512)
- **Gangavarapu et al., "Data Distribution as a Lever for Guiding Optimizers Toward Superior Generalization in LLMs" (arXiv 2602.00576).** SAM shows lower simplicity bias than GD in in-context linear regression with multi-head linear self-attention. — [arXiv 2602.00576](https://arxiv.org/abs/2602.00576)
- **Tsikouras et al., "SGD Selects Initialization-Dependent Representation" (arXiv 2611.30467; ICLR 2027 89FRXvSV2e).** — [arXiv 2611.30467](https://arxiv.org/abs/2611.30467)

### Inferences
- arXiv is crowded with "optimizer geometry → which margin / which features / which order" theory: at least 25 papers in 2025–2026. It has no paper on "optimizer geometry → which *syntactic or heuristic rule*". The vacancy is narrow but real.
- Three-plus independent groups now report that the rotation basis changes Adam's or sign descent's outcome (2510.23804, 2610.02798, 2610.11309). A rotation intervention is therefore no longer a novel contribution on its own; it is only new when applied to rule selection.

### Gaps
- The arXiv API cannot search full text. Papers mentioning an optimizer ablation only in their experiments sections are invisible to this sweep.

---

## 4. What does the OpenReview sweep find (ICLR 2027 submissions, plus 2026 venues)?

### Takeaway
ICLR 2027 has **at least 12 submissions adjacent to C1** (abstract-level check). None targets hierarchical syntax or HANS heuristics. The closest is k7U6i2lQY9, which proves a GD-vs-Adam separation on a rule-ambiguous length-generalization task in attention. ICLR, NeurIPS and ICML 2026 accepted papers add theory on margins, noise and imbalance, but nothing on syntactic rule choice.

### Cited Findings
ICLR 2027 submissions (40 terms, 816 unique forums; abstracts only). Closeness to C1: H = high, M = medium, L = low.

| ID | Title | Closeness | Why |
|---|---|---|---|
| k7U6i2lQY9 | Implicit Bias of Optimizers Guides Length Generalization in Forgetting Attention | **H** | Proves GD vs Adam select different rules in attention; schedule, batch size and ε matter |
| e0JZEibtrY | To Use or not to Use Muon: How Simplicity Bias in Optimizers Matters | **H** | Muon loses GD's sequential bias; spurious-feature reversal; transformer extrapolation |
| FK21WImMbT | From Parallel to Sequential: Small-Batch Noise Restores Simplicity Bias of Muon | **H** | Batch noise changes Muon's bias |
| 5FZ44x5JAf | Overfitting of Spectral Gradient Descent: How Matrix Geometry shapes Generalization and Implicit Bias | **H** | A priori geometry predicts when SpecGD vs GD memorizes the shortcut |
| 3eCpXmHlq3 | Muon Learns Facts Better | M-H | Learning order under GF, spectral GF and sign GF; sign GF depends on the embedding basis |
| DUWf4gSPz7 | Grokking Can Be Steered: Selecting Desirable Solutions By Choice Of Learning Rule | M | Learning rule selects circuit size, not algorithm |
| AucrW2mO1S | Same Features, Different Geometry: Localizing Muon's Advantage to the OV Circuit | M | SAE features are the same across optimizers at seed ceiling (counter-evidence) |
| K6YNRA19N4 | From Geometry to Generalization: Why Row Normalization Can Beat Adam and Muon | M | Optimizer geometry predicts population accuracy |
| tic76oBPmy | On the Two Faces of Adam in Separable Linear Classification | M | ε and schedule switch ℓ∞ to ℓ2 |
| xlTp5bnQa2 | Implicit Bias of Muon with Finite Newton–Schulz Iterations | M | Practical Muon's margin distortion |
| Fpevb9ga4I | Implicit Bias of Factorwise Spectral Optimization in Self-Attention | M | Per-head Muon's margin in attention (Ky Fan norm) |
| LToFvw3CBf | After the Fact: Coupled Updates Shape the Implicit Bias of Muon | L-M | Muon fluctuations induce an implicit regularizer on norm gains; LR decay removes excess loss |
| HdmpksqRLM | Pretraining Data Scale Reverses the Muon-AdamW Fine-Tuning Gap | L-M | Optimizer-dependent downstream behaviour |
| 6d49LBQlIk | The Best Optimizer Depends on Batch Size | L | Optimizer ranking changes with batch size (loss only) |
| kOhvo12183 (withdrawn) | Which Geometry on Which Layer? Measured Sign–Spectral Assignment | L | Layerwise geometry choice |
| 74JAuAWBVd | Same Error, Different Function: The Optimizer as an Implicit Prior in Financial Time Series | L-M | Same loss, different function across optimizers (finance; also arXiv 2603.02620) |
| tUD8ghTpuU | Implicit Bias of Gradient Descent under Feature-Mediated Spurious Correlations | L | GD only |
| hshka5GItM (withdrawn) | Training Recursive Language Models for Hierarchical Generalization | L | Hierarchical generalization via recursion, not optimizer |

Links: [k7U6i2lQY9](https://openreview.net/forum?id=k7U6i2lQY9); [e0JZEibtrY](https://openreview.net/forum?id=e0JZEibtrY); [FK21WImMbT](https://openreview.net/forum?id=FK21WImMbT); [5FZ44x5JAf](https://openreview.net/forum?id=5FZ44x5JAf); [3eCpXmHlq3](https://openreview.net/forum?id=3eCpXmHlq3); [DUWf4gSPz7](https://openreview.net/forum?id=DUWf4gSPz7); [AucrW2mO1S](https://openreview.net/forum?id=AucrW2mO1S); [K6YNRA19N4](https://openreview.net/forum?id=K6YNRA19N4); [tic76oBPmy](https://openreview.net/forum?id=tic76oBPmy); [xlTp5bnQa2](https://openreview.net/forum?id=xlTp5bnQa2); [Fpevb9ga4I](https://openreview.net/forum?id=Fpevb9ga4I); [LToFvw3CBf](https://openreview.net/forum?id=LToFvw3CBf); [HdmpksqRLM](https://openreview.net/forum?id=HdmpksqRLM); [6d49LBQlIk](https://openreview.net/forum?id=6d49LBQlIk); [kOhvo12183](https://openreview.net/forum?id=kOhvo12183); [74JAuAWBVd](https://openreview.net/forum?id=74JAuAWBVd); [tUD8ghTpuU](https://openreview.net/forum?id=tUD8ghTpuU); [hshka5GItM](https://openreview.net/forum?id=hshka5GItM)

2026 venues (accepted unless noted):
- *ICLR 2026:*
  - "Implicit Regularization of SGD Reduces Shortcut Learning" (CPdAB7H8mU);
  - "How Muon's Spectral Design Benefits Generalization" (YzjS4jcfmS);
  - "Muon Outperforms Adam in Tail-End Associative Memory Learning" (twbMFL0DMp);
  - "Implicit Bias of Per-sample Adam" (LJdAdCo3BN);
  - "Optimizer Choice Matters For The Emergence of Neural Collapse" (9EPYWJrib1);
  - "Long-tailed Learning with Muon" (go388T3QjQ), rejected.
  - [CPdAB7H8mU](https://openreview.net/forum?id=CPdAB7H8mU); [9EPYWJrib1](https://openreview.net/forum?id=9EPYWJrib1); [LJdAdCo3BN](https://openreview.net/forum?id=LJdAdCo3BN)
- *NeurIPS 2026:*
  - "SGD Provably Prioritizes a Shortcut Spurious Feature in the XOR Model" (ObLhQCyrtH);
  - "Sharp Capacity Scaling of Spectral Optimizers" (oNlQTzdbf5);
  - "Phases of Muon: When Muon Eclipses SignSGD" (iXZjCLrCHW): Muon fails to resolve small eigenmodes at small effective batch B(1+β)/(1−β); momentum and finite NS act like a ridge.
  - [iXZjCLrCHW](https://openreview.net/forum?id=iXZjCLrCHW); [ObLhQCyrtH](https://openreview.net/forum?id=ObLhQCyrtH)
- *ICML 2026:*
  - Gronich & Vardi (DpIc1cpNKG);
  - J. Li, Tang, Zou on mini-batch steepest descent (OT9cxeWbEO);
  - Muon associative memory (tn00ERVdgL);
  - "OLion: Approaching the Hadamard Ideal by Intersecting Spectral and ℓ∞ Implicit Biases" (fG4nXq9Ytm).
  - [OT9cxeWbEO](https://openreview.net/forum?id=OT9cxeWbEO); [fG4nXq9Ytm](https://openreview.net/forum?id=fG4nXq9Ytm)
- *Workshops:*
  - Sci4DL @ ICLR 2026: Dragutinović et al. (GsZtgQf3IM);
  - OPT @ NeurIPS 2026: Jacobs & Burkholz (tCNXvqBCgv);
  - MOSS @ COLM 2026: "Where Muon's Advantage Lives" (j9bpNGbHDS).
  - [GsZtgQf3IM](https://openreview.net/forum?id=GsZtgQf3IM); [tCNXvqBCgv](https://openreview.net/forum?id=tCNXvqBCgv); [j9bpNGbHDS](https://openreview.net/forum?id=j9bpNGbHDS)
- *ACL ARR 2026 and COLM 2026 searches* ("optimizer hierarchical generalization", "Muon syntactic generalization", "Adam SGD inductive bias syntax transformer", "optimizer heuristics HANS") returned no optimizer × syntax paper.

### Inferences
- In ICLR 2027 alone, at least four submissions share C1's thesis ("optimizer geometry decides which solution"): k7U6i2lQY9, e0JZEibtrY, 5FZ44x5JAf and FK21WImMbT. They become citable prior art once decisions or deanonymized arXiv versions appear, before NeurIPS 2027 submission. Any C1 paper will be reviewed against them.
- The ICLR 2027 decisions (expected around late January 2027) and camera-ready versions could add syntax experiments. The Dragutinović and Jacobs papers in particular have shown willingness to add transformer experiments between versions. **Re-check in February 2027.**

### Gaps
- OpenReview submission bodies, reviews and author identities were not inspectable (challenge-gated PDFs; anonymous submissions).
- `notes/search` is fuzzy and returns only the top 50 per term, so recall is bounded.

---

## 5. Final verdict: is the C1 gap open, partially closed or closed? What sub-claim remains defensible, and how crowded is the field?

### Takeaway
**Partially closed.** Three things are taken:
- the general thesis that optimizer geometry, plus noise, schedule and ε, selects among training-consistent solutions;
- most of its theoretical ingredients;
- at least one validated a priori optimizer-to-rule theory (GD vs Adam on length generalization in attention; ICLR 2027 submission).

The **defensible open sub-claim** is the following: a single, *a priori* "rule cost in the optimizer's geometry" criterion that predicts *which discrete rule* SGD, Adam/sign and Muon/Shampoo adopt, with noise, momentum, ε, finite NS and schedule as modifiers; that reconciles the conflicting toy results on shortcuts and spurious features; and that is pre-registered and validated at matched training loss on **hierarchical-vs-linear syntax tasks (question formation, tense reinflection, structural grokking) and HANS-style heuristics in transformers**. I found nothing in that slot. The neighbourhood is crowded (about 8 active groups, several with 3–5-paper series), so scoop risk is **medium-high**, and the window probably closes within 1–2 conference cycles.

### Cited Findings
Evidence for "partially closed":
- An a priori optimizer separation on a rule-ambiguous attention task exists: [OpenReview k7U6i2lQY9](https://openreview.net/forum?id=k7U6i2lQY9).
- Geometry predicts reversal of spectral-vs-Euclidean memorization: [arXiv 2609.32270](https://arxiv.org/abs/2609.32270).
- Spectral balancing predicts that Muon learns the core feature before the spurious one: [arXiv 2510.22980](https://arxiv.org/abs/2510.22980).
- ℓ2-margin preference explains GD's shortcut use: [arXiv 2308.12553](https://arxiv.org/abs/2308.12553).
- Noise and schedule modifiers are published:
  - small batches restore Muon's sequential bias ([arXiv 2610.16868](https://arxiv.org/abs/2610.16868));
  - the bias of per-sample Adam changes, while Signum's does not ([arXiv 2510.26303](https://arxiv.org/abs/2510.26303));
  - batch size and momentum effects on steepest descent ([arXiv 2602.11557](https://arxiv.org/abs/2602.11557));
  - Adam's bias depends on the schedule ([arXiv 2611.01929](https://arxiv.org/abs/2611.01929));
  - ε moves Adam from ℓ∞ to ℓ2 ([arXiv 2609.33904](https://arxiv.org/abs/2609.33904));
  - finite NS moves Muon from spectral to Frobenius ([arXiv 2610.20112](https://arxiv.org/abs/2610.20112)).
- Rotation sensitivity of Adam and sign descent is published: [arXiv 2510.23804](https://arxiv.org/abs/2510.23804); [arXiv 2610.02798](https://arxiv.org/abs/2610.02798); [arXiv 2610.11309](https://arxiv.org/abs/2610.11309).

Evidence the syntax/heuristic slot is open:
- Every hierarchical-generalization study I read fixes Adam or AdamW: [arXiv 2404.16367](https://arxiv.org/abs/2404.16367); [arXiv 2305.18741](https://arxiv.org/abs/2305.18741); [arXiv 2412.04619](https://arxiv.org/abs/2412.04619); [arXiv 2610.30960](https://arxiv.org/abs/2610.30960).
- The open question was flagged in 2020: [arXiv 2001.03632](https://arxiv.org/abs/2001.03632).
- An AdamW effect was seen but not studied: [arXiv 2511.03547](https://arxiv.org/abs/2511.03547).
- The only "optimizer-dependent rule acquisition" paper is MLP-only, explicitly non-predictive, and finds no fixed optimizer trait: [arXiv 2610.00403](https://arxiv.org/abs/2610.00403).

Counter-evidence a C1 paper must handle:
- Muon and AdamW learn the same SAE features at seed ceiling on GPT-2-124M: [OpenReview j9bpNGbHDS](https://openreview.net/forum?id=j9bpNGbHDS).
- The learning rule changed circuit size but not the algorithm on modular addition: [arXiv 2611.19477](https://arxiv.org/abs/2611.19477).
- Both suggest that in many settings the optimizer changes *how* a rule is implemented, not *which* rule — so effect sizes on syntax could be null.

Groups with paper series (scoop sources):
1. **Thrampoulidis (UBC) / Vasudeva, Sharan (USC) / Soltanolkotabi.** Self-attention implicit bias, spectral-descent margins, Adam vs SGD richness, Muon on imbalanced data: [2402.05738](https://arxiv.org/abs/2402.05738), [2502.04664](https://arxiv.org/abs/2502.04664), [2505.24022](https://arxiv.org/abs/2505.24022), [2510.22980](https://arxiv.org/abs/2510.22980). This is the group most capable of writing C1 quickly: it has theory, spurious benchmarks and transformer experience.
2. **Vardi (Weizmann) with Gronich, Tsilivis, Kempe.** "Flavors of margin" [2410.22069](https://arxiv.org/abs/2410.22069), [2602.16340](https://arxiv.org/abs/2602.16340), [2611.01929](https://arxiv.org/abs/2611.01929).
3. **Ranganath (NYU) with Dragutinović, Yedi Zhang (Gatsby), Puli.** Shortcut via max margin [2308.12553](https://arxiv.org/abs/2308.12553) and Muon simplicity bias [2603.00742](https://arxiv.org/abs/2603.00742), which is under active revision for ICLR 2027.
4. **Fengzhuo Zhang / Shuche Wang (Yale/NUS) with Zhuoran Yang, Mingyi Hong.** [2509.26030](https://arxiv.org/abs/2509.26030), [2606.04662](https://arxiv.org/abs/2606.04662) (which already uses PCFG data), [2606.09658](https://arxiv.org/abs/2606.09658).
5. **Burkholz / Jacobs (CISPA).** [2610.16868](https://arxiv.org/abs/2610.16868), [2603.02064](https://arxiv.org/abs/2603.02064), [2610.23571](https://arxiv.org/abs/2610.23571).
6. **Gongyue Zhang & Honghai Liu.** Five 2026 preprints on optimizer-dependent learned functions: [2607.07156](https://arxiv.org/abs/2607.07156), [2609.30271](https://arxiv.org/abs/2609.30271), [2610.00403](https://arxiv.org/abs/2610.00403), plus 2607.22927 and 2608.02991 (titles only).
7. **Chulhee Yun (KAIST).** [2510.26303](https://arxiv.org/abs/2510.26303), [2610.11309](https://arxiv.org/abs/2610.11309).
8. **Gu (UCLA) and Bietti/Lee/Nichani (factual recall).** [2610.02798](https://arxiv.org/abs/2610.02798), [2603.26554](https://arxiv.org/abs/2603.26554).

On the linguistics side (Murty/Manning, Ahuja/Tsvetkov, Saphra/Qin, McCoy/Linzen, DuSell/Cotterell, Kuribayashi), none has varied the optimizer. Any of them could add an optimizer sweep cheaply.

### Inferences
**What to claim (defensible):**
1. The first controlled study, at *matched training loss*, of SGD vs Signum/Adam vs Muon (exact and practical NS) on question formation, tense reinflection and structural-grokking tasks, plus a HANS-style heuristic task, in small transformers.
2. An a priori predictor of the winning rule. For example:
   - in the dynamical regime, compare each candidate rule's gradient signal in the optimizer's *dual* norm (Frobenius / ℓ1 / nuclear);
   - in the asymptotic regime, compare each rule's normalized margin in the primal norm;
   - write the predictor down *before* running the experiments.
3. Show it reconciles the conflicting results: 2603.00742's spurious-intensity reversal, 2609.32270's shortcut-geometry reversal, 2510.22980's core-first result, and 2610.00403's task-dependent cue reliance.
4. Show that the modifiers move rule choice in the predicted direction: batch noise, ε, schedule (WSD decay phase), NS steps and momentum.

**What not to claim as novel:**
- "Optimizers select different solutions" in general;
- the rotation-sensitivity test for Adam or sign descent on its own;
- "Muon learns features in parallel";
- "noise restores Muon's simplicity bias";
- "Adam's ℓ∞ bias depends on schedule or ε";
- "practical Muon is Frobenius-biased".

**Biggest technical risk** (my inference): the optimizer effect on syntactic rule choice may be small next to data effects (Qin et al. show strong data dependence and seed instability) and may act through implementation rather than rule (j9bpNGbHDS, 2611.19477). A pilot should first measure the optimizer effect size against seed variance on the Murty/Ahuja setups.

**Timing:** if k7U6i2lQY9 and 5FZ44x5JAf are accepted at ICLR 2027, their arXiv versions will define the reviewer baseline. A NeurIPS 2027 submission (around May 2027) must cite and distinguish them.

### Gaps
- I cannot rule out unindexed or in-progress work: industry reports, ACL 2027 submissions under anonymity, or appendix-only optimizer ablations in hierarchical-generalization papers.
- I did not read the full texts of the ICLR 2027 submissions, so it is unverified whether, for example, k7U6i2lQY9 or e0JZEibtrY added language or syntax experiments in their appendices.
- I did not verify whether ICLR 2027 xlTp5bnQa2 is the same paper as arXiv 2610.20112, or whether AucrW2mO1S has the same authors as the MOSS paper j9bpNGbHDS (the abstracts are near-identical in wording).

# Theory frontier (2024–2026) for sign-type and orthogonalized optimizers: implicit bias and the role of minibatch gradient-noise structure

How these notes were made, and how much to trust them. arxiv.org, alphaxiv.org and proceedings.iclr.cc could not be fetched from this environment (DNS blocked). The shared WebSearch budget also ran out after about 30 queries. Nearly everything below therefore comes from search-engine summaries of abstracts and HTML or PDF excerpts, not from reading full papers. Labels used throughout:
- **(snippet)**: wording taken from a search excerpt of the primary source.
- **(secondary)**: from a third-party summary page.
- **(background; link not opened)**: a well-known paper cited from prior knowledge, with an arXiv link built from its ID; it was not re-checked in this session.
- **Inference**: my own reasoning. It is never presented as a published result.

Check every claim against the full text before relying on it in a paper.

---

## Q1. What do the core 2024–2026 papers establish about implicit bias and limiting dynamics of sign-type and orthogonalized optimizers with minibatches?

### Takeaway
Two things are now established:
- **Full-batch endpoints.** The full-batch implicit-bias geometry is essentially solved for linear and multiclass separable classification:
  - sign descent, Signum and Adam reach the ℓ∞ (max-norm) max-margin solution;
  - spectral descent and Muon reach the spectral-norm max-margin solution;
  - Lion and Muon with weight decay solve ℓ∞- and spectral-norm-constrained problems.
- **Minibatch frontier (2025–2026).** The frontier has moved to minibatch effects. Without momentum, small-batch or per-sample sign and steepest descent converge to a different, data-dependent bias. Momentum, large batches or variance reduction restore the full-batch geometry (Li–Tang–Zou 2026; Baek–Song–Yun, ICLR 2026).

What is missing: every analysis I found parameterizes the deviation by batch size, batching scheme or dataset, never by the moments of the noise distribution. The SDE line (Compagnoni et al.) writes the SignSGD drift as E[sign(g)] = 1 − 2P(g < 0), which implicitly depends on the full per-coordinate marginal. In practice, though, those papers instantiate it only for Gaussian, Student-t or explicitly symmetric noise.

### Cited Findings

**A. Minibatch implicit bias (the closest prior art)**
- **Li, Tang, Zou, "The Implicit Bias of Steepest Descent with Mini-batch Stochastic Gradient" (arXiv 2602.11557, Feb 2026).**
  - It studies mini-batch stochastic steepest descent for multi-class classification under general entry-wise and Schatten-p norms. It characterizes how batch size, momentum and variance reduction shape the limiting max-margin behavior and the convergence rates — [arXiv HTML v1](https://arxiv.org/html/2602.11557v1).
  - The requester says it appeared at ICML 2026. I could not confirm the venue.
- Li–Tang–Zou, by regime:
  - **No momentum:** the full-batch implicit bias is recovered *only in the large-batch regime* — [arXiv HTML v1](https://arxiv.org/html/2602.11557v1).
  - **With momentum:** small-batch training converges to an *approximate* max-margin solution, but more slowly (a "batch–momentum trade-off") — [alphaXiv author page](https://www.alphaxiv.org/@jichu-li) (secondary).
  - **Variance reduction:** recovers the *exact* full-batch bias for any batch size, with or without momentum, again more slowly — [arXiv HTML v2](https://arxiv.org/html/2602.11557v2) (snippet); [alphaXiv](https://www.alphaxiv.org/@jichu-li).
  - **Batch size 1, no momentum:** a concrete data example converges to a *fundamentally different* implicit bias. The authors suggest that a unified theory may not cover small batches — [arXiv HTML v1](https://arxiv.org/html/2602.11557v1) (snippet).
  - The limiting direction is expressed through a "Stochastic Sign Bias Matrix" — [arXiv HTML v2](https://arxiv.org/html/2602.11557v2) (search summary). I could not retrieve its formal definition; see Gaps.
- **Baek, Song, Yun, "Implicit Bias of Per-sample Adam on Separable Data: Departure from the Full-batch Regime" (ICLR 2026; arXiv 2510.26303).** Setting: incremental (one-sample-per-step) Adam on logistic regression with separable data.
  - It can depart from full-batch Adam's ℓ∞ bias. The authors construct datasets on which incremental Adam provably converges to the **ℓ2**-max-margin classifier.
  - For general datasets, a proxy algorithm captures the β2 → 1 limit. Its direction is given by a data-dependent dual fixed-point formulation.
  - Signum converges to the ℓ∞-max-margin classifier for any batch size, provided β is close enough to 1.
  - Summary: "the implicit bias of Adam crucially depends on both the batching scheme and the dataset, while Signum remains invariant."
  - Sources: [ICLR 2026 poster](https://www.iclr.cc/virtual/2026/poster/10010047); [arXiv abs](https://arxiv.org/abs/2510.26303).
- Workshop version of Baek et al.: Inc-Signum with β = 0 and batch size 1, i.e. per-sample SignSGD, has iterates that converge in direction to **a sum of sign vectors of the data** — [OPT 2025 workshop PDF](https://opt-ml.org/papers/2025/paper114.pdf) (snippet).
- Follow-up, title only: "On the Two Faces of Adam in Separable Linear Classification" (arXiv 2609.33904) — [arXiv PDF](https://arxiv.org/pdf/2609.33904).

**B. Full-batch endpoint geometry (sign, Adam, Lion, Muon, steepest descent)**
- **Zhang, Zou, Cao, "The Implicit Bias of Adam on Separable Data" (NeurIPS 2024).**
  - Adam converges toward the maximum-ℓ∞-margin linear classifier. This distinguishes it from (S)GD with or without momentum, whose bias is toward ℓ2-margin.
  - Normalized ℓ∞-margins converge both with and without ε.
  - Sources: [NeurIPS 2024](https://proceedings.neurips.cc/paper_files/paper/2024/hash/2ac79356a03fe5e9250e5e77ebc76e6e-Abstract.html); [arXiv](https://arxiv.org/abs/2406.10650).
- **Xie & Li (ICML 2024), AdamW.** According to Zhang et al.'s related work, it studies AdamW's implicit bias without the stability constant and does not cover Adam (λ = 0) — [Zhang et al.](https://arxiv.org/abs/2406.10650). Title: "Implicit Bias of AdamW: ℓ∞ Norm Constrained Optimization" — [arXiv 2404.04454](https://arxiv.org/abs/2404.04454) (background; link not opened).
- **Fan, Schmidt, Thrampoulidis, "Implicit Bias of Spectral Descent and Muon on Multiclass Separable Data" (NeurIPS 2025; arXiv 2502.04664; v1 was titled "Implicit Bias of SignGD and Adam on Multiclass Separable Data").**
  - It gives the first complete characterization for p-norm normalized steepest descent and momentum steepest descent, in multiclass linear classification with cross-entropy.
  - These methods converge to max-margin solutions in the p-norm of the classifier matrix. Spectral descent and Muon reach the spectral-norm max-margin solution.
  - The max-norm case extends to preconditioning, which gives the result for Adam (max-norm max-margin).
  - The setting is deterministic (full-batch).
  - Sources: [arXiv abs](https://arxiv.org/abs/2502.04664); [NeurIPS 2025 poster](https://neurips.cc/virtual/2025/poster/117324); [v1 PDF](https://arxiv.org/pdf/2502.04664v1).
- **Wu, Mansouri, Zhu, "From Spectral to Frobenius: When Muon Loses Its Spectral Implicit Bias" (arXiv 2610.20112).** Implementation choices in practical Muon make it select the Frobenius max-margin direction rather than the spectral one, in linear separable classification. The spectral bias comes back when the number of Newton–Schulz iterations grows logarithmically over training — [arXiv PDF](https://arxiv.org/pdf/2610.20112).
- **arXiv 2602.16340.** For smooth homogeneous models under a decaying learning rate, Muon is biased toward margin maximization in a norm built from the spectral norms of the weight matrices — [arXiv PDF](https://www.arxiv.org/pdf/2602.16340).
- **Lion: Chen, Liu, Liang, Liu, "Lion Secretly Solves Constrained Optimization: As Lyapunov Predicts" (ICLR 2024).**
  - Lion minimizes the loss subject to ‖x‖∞ ≤ 1/λ, where λ is the weight decay. The proof uses a new Lyapunov function.
  - The Lion-K family replaces sign by the subgradient of a convex K.
  - Sources: [HF paper page](https://huggingface.co/papers/2310.05898); [ICLR 2024](https://proceedings.iclr.cc/paper_files/paper/2024/hash/986e0caad271b59417287737416d8594-Abstract-Conference.html).
- **Muon as Lion-K: Chen, Li, Liu, "Muon Optimizes Under Spectral Norm Constraints" (arXiv 2506.15054).**
  - Muon is Lion-K with K equal to the nuclear norm. Lion-K is modeled by a small-step ODE with a momentum variable.
  - Muon with weight decay therefore solves a problem constrained in spectral norm (maximum singular value).
  - This is a deterministic ODE analysis, not an SDE.
  - Sources: [arXiv PDF](https://arxiv.org/pdf/2506.15054); [UT Austin page](https://www.cs.utexas.edu/~lqiang/lionk/html/intro.html).
- **"Lions and Muons: Optimization via Stochastic Frank-Wolfe" (arXiv 2506.04192).** Lion is exactly stochastic Frank–Wolfe under an ℓ∞ constraint, and Muon with weight decay is stochastic Frank–Wolfe under a spectral-norm constraint. The noise assumption is bounded variance; a later version treats heavy tails — [arXiv HTML](https://arxiv.org/html/2506.04192).
- Other 2026 matrix-geometry implicit-bias preprints (titles only, contents not checked):
  - [2609.32270, "Overfitting of Spectral Gradient Descent: How Matrix Geometry shapes Generalization and Implicit Bias"](https://arxiv.org/pdf/2609.32270)
  - [2603.22824, "Towards The Implicit Bias on Multiclass Separable Data under Norm Constraints"](https://arxiv.org/html/2603.22824)
  - [2602.18997, "Implicit Bias and Convergence of Matrix Stochastic Mirror Descent"](https://arxiv.org/pdf/2602.18997)
  - [2605.26977, "Convergence of Spectral Descent for Non-smooth Optimization"](https://arxiv.org/html/2605.26977v1)
  - [2606.15702, "Schattor", a Schatten-p family that interpolates between SGD (p = 2) and signSGD (p = ∞)](https://arxiv.org/pdf/2606.15702)
- Foundations (background; links not opened):
  - Gunasekar et al. 2018, steepest-descent implicit bias in terms of optimization geometry — [arXiv 1802.08246](https://arxiv.org/abs/1802.08246).
  - Scion / norm-constrained LMOs (Pethick et al. 2025) — [arXiv 2502.07529](https://arxiv.org/abs/2502.07529).
  - SOAP (Vyas et al. 2024) — [arXiv 2409.11321](https://arxiv.org/abs/2409.11321).

**C. SDE and small-learning-rate limiting dynamics**
- **Compagnoni, Liu, Islamov, Proske, Orvieto, Lucchi, "Adaptive Methods through the Lens of SDEs: Theoretical Insights on the Role of Noise" (ICLR 2025; arXiv 2411.15958).**
  - It derives new SDEs for SignSGD, RMSprop(W) and Adam(W).
  - It contrasts SignSGD with SGD on convergence speed, stationary distribution and robustness to heavy-tailed noise.
  - For AdamW and RMSpropW, "the role of noise is much more complex."
  - The SDEs are validated with Euler–Maruyama on MLPs, CNNs, ResNets and Transformers.
  - Sources: [ICLR 2025 proceedings](https://proceedings.iclr.cc/paper_files/paper/2025/hash/ee2e09b7a7b520bb348c0f1d5de0069d-Abstract-Conference.html); [OpenReview PDF](https://openreview.net/pdf/39b2e0d41c931e15c019f9290095985af4cdca7b.pdf).
- Form of the SignSGD SDE:
  - It is a weak order-1 approximation. In the Gaussian case the drift is an error function of the (preconditioned) gradient over √2, and the diffusion is I − erf² — [pith.science summary](https://pith.science/paper/2411.15958) (secondary, not verified).
  - Student-t noise is covered, and the SDE still has a unique solution — [arXiv HTML v2](https://arxiv.org/html/2411.15958v2) (snippet).
  - A summary reports that infinite-variance Student noise changes a "Phase-3" drift constant by only about 10% relative to the Gaussian case — [pith.science](https://pith.science/paper/2411.15958) (secondary).
- **General-noise drift.**
  - The distributed-sign follow-up "Unbiased and Sign Compression in Distributed Learning: Comparing Noise Resilience via SDEs" (arXiv 2502.17009) writes the drift as **1 − 2P(noisy gradient < 0)**, assuming a smooth, bounded noise density, and rewrites it through the noise CDF — [arXiv PDF](https://arxiv.org/pdf/2502.17009) (snippet).
  - "On the Interaction of Batch Noise, Adaptivity, and Compression, under (L0,L1)-Smoothness: An SDE Approach" (arXiv 2506.00181; Compagnoni, Islamov, Proske, Lucchi, Orvieto, Gorbunov) defines the drift through F(x) − 1/2 **for coordinatewise symmetric noise** with an absolutely continuous density — [arXiv HTML](https://arxiv.org/html/2506.00181) (snippet).
  - 2506.00181 also finds that DSignSGD stays robust "even under large and heavy-tailed noise" — [arXiv abs](https://arxiv.org/abs/2506.00181). A Norwegian research repository lists it as ICML 2026 (PMLR) — [NVA](https://nva.sikt.no/registration/01a0e340ff33-970dd23c-55b3-4704-a188-d31767e4ae2b).
- **"Adaptive Methods Are Preferable in High Privacy Settings: An SDE Perspective" (ICLR 2026).** DP-SignSGD converges at a speed linear in ε, with an O(1/ε) trade-off, and dominates in high-privacy or large-batch-noise regimes — [ICLR 2026](https://proceedings.iclr.cc/paper_files/paper/2026/hash/8cac7857c9412423eb11c16847c827f4-Abstract-Conference.html).
- **Malladi, Lyu, Panigrahi, Arora, "On the SDEs and Scaling Rules for Adaptive Gradient Algorithms" (NeurIPS 2022).**
  - Its SDEs are provable first-order weak approximations of RMSprop and Adam, and they yield the square-root batch-size scaling rule (Definitions 5.1–5.2, Theorem 5.3) — [NeurIPS 2022 PDF](https://proceedings.neurips.cc/paper_files/paper/2022/file/32ac710102f0620d0f28d5d05a44fe08-Paper-Conference.pdf).
  - The noise scale is modeled as σ ∝ 1/√B — [Semantic Scholar](https://www.semanticscholar.org/paper/On-the-SDEs-and-Scaling-Rules-for-Adaptive-Gradient-Malladi-Lyu/00a836a546fae1e7afaa6c51c4d4829f2060575c) (snippet).
  - I recall that the exact hyperparameter scaling ties 1 − β to η² and ε to η, in a regime where noise dominates. This is not verified; see Gaps.
- **Li, Wen, Lyu, "Adam Reduces a Unique Form of Sharpness: Theoretical Insights Near the Minimizer Manifold" (NeurIPS 2025; arXiv 2511.02773).**
  - It derives a slow SDE for Adam near the minimizer manifold over an O(η⁻²) timescale.
  - Under label noise, SGD minimizes tr(H) while Adam minimizes **tr(Diag(H)^{1/2})**.
  - The framework extends to RMSProp, Adam-mini, Adalayer and **Shampoo** — [arXiv abs](https://arxiv.org/abs/2511.02773).
  - The sharpness measure is ⟨∇²L, Σ⋄⟩, preconditioned by S(t) — [Moonlight review](https://www.themoonlight.io/review/adam-reduces-a-unique-form-of-sharpness-theoretical-insights-near-the-minimizer-manifold) (secondary).
  - The regularizer "is also able to capture the implicit bias induced by general forms of gradient noise", and momentum does not affect it — [arXiv HTML](https://arxiv.org/html/2511.02773) (snippet).
- **Xiao, Marshall, Agarwala, Paquette, "Exact risk curves of signSGD in High-Dimensions" (ICML 2025; arXiv 2411.12135).**
  - A deterministic ODE gives the high-dimensional limit. It quantifies four effects: effective learning rate, noise compression, diagonal preconditioning and gradient-noise reshaping.
  - signSGD tracks a homogenized signHSGD — [ICML 2025](https://icml.cc/virtual/2025/poster/45544); [arXiv PDF](https://arxiv.org/pdf/2411.12135).
  - The excerpts suggest that the noise distribution matters for the noise-compression effect, and that some distributions produce a risk floor — [arXiv PDF](https://arxiv.org/pdf/2411.12135) (snippet; exact statement not verified).
- Scaling-law follow-ups on SignSGD vs SGD:
  - "Scaling Laws of SignSGD in Linear Regression": noise reshaping can make SignSGD's compute-optimal slope steeper in noise-dominated regimes — [arXiv 2603.02069](https://arxiv.org/html/2603.02069).
  - "When and How SignSGD Outperforms SGD: A Functional Scaling Law Perspective": an advantage only in some regimes — [arXiv 2611.16560](https://arxiv.org/pdf/2611.16560).
  - "Phases of Muon: When Muon Eclipses SignSGD" — [arXiv 2605.09552](https://arxiv.org/pdf/2605.09552) (title only).

**D. Noise robustness, heavy tails, and the symmetry assumption**
- **Yu, Tao, Wan, Luo, Zhang, "Sign-Based Optimizers Are Effective Under Heavy-Tailed Noise" (NeurIPS 2026 poster; arXiv 2602.07425).**
  - It proves sharp rates for SignSGD and Lion under generalized smoothness, with a generalized heavy-tailed noise condition in which the noise level may grow with the gradient norm.
  - It gives the first analysis of Muon and Muonlight under heavy-tailed noise.
  - In nanoGPT-on-C4 experiments, Lion and Muon clearly beat normalized SGD.
  - Sources: [NeurIPS 2026](https://neurips.cc/virtual/2026/poster/149007); [arXiv PDF](https://arxiv.org/pdf/2602.07425).
- **"Sign Operator for Coping with Heavy-Tailed Noise … under (L0,L1)-Smoothness" (arXiv 2502.07923).** It gives high-probability bounds for minibatch SignSGD under bounded p-th-moment noise, without the tuning that clipping needs — [arXiv PDF](https://arxiv.org/pdf/2502.07923).
- **Armacki, Yu, Kar, "Large Deviation Upper Bounds and Improved MSE Rates of Nonlinear SGD: Heavy-Tailed Noise and Power of Symmetry" (SIAM J. Optim.; arXiv 2410.15637).**
  - It covers nonlinear SGD in general (sign, clipping, etc.).
  - It assumes **a symmetric noise density** that is positive near zero and may have unbounded moments — [DOI](https://doi.org/10.1137/24m1704154).
  - Companion paper: "Sharp High-Probability Rates for Nonlinear SGD under Heavy-Tailed Noise via Symmetrization" (arXiv 2507.09093). It reaches Õ(t^{-1/2}) with exponential tail decay — [arXiv HTML](https://arxiv.org/html/2507.09093). Whether its "symmetrization" is algorithmic or only a proof device was not verified.
- **"When and Why SignSGD Outperforms SGD: A Theoretical Study Based on ℓ1-norm Lower Bounds" (arXiv 2605.06615; Nanjing University).**
  - Setting: ℓ∞-smoothness, a separable noise model, and ℓ1-norm stationarity.
  - SignSGD can be up to d times better than SGD when the noise is concentrated on a few coordinates, as measured by φ(σ) ∈ [1/d, 1]. The paper gives matching bounds for Muon.
  - Here "skewed" means noise variance is unevenly spread across coordinates. It does **not** mean third-moment skewness.
  - Source: [arXiv HTML](https://arxiv.org/html/2605.06615v1).
- **Yu, Pan, Liu, Zhang (UIUC), "StoSignSGD: Unbiased Structural Stochasticity Fixes SignSGD" (arXiv 2604.15416, Apr 2026).**
  - Sign compression is biased, and SignSGD can diverge on simple convex non-smooth problems.
  - StoSignSGD injects structural stochasticity into the sign operator so that the update is unbiased.
  - It reports 1.44–2.14× speedups in FP8 pretraining. This is a preprint and not replicated.
  - Source: [arXiv abs](https://arxiv.org/abs/2604.15416).

**E. Older foundations, noted as such**
- **Bernstein et al. (ICML 2018), signSGD.** The key condition holds, for example, "when the noise of the gradient estimate for each coordinate is unimodal and symmetric about its true value" — [PMLR](https://proceedings.mlr.press/v80/bernstein18a/bernstein18a.pdf) (snippet).
- **Safaryan & Richtárik (ICML 2021), "Stochastic Sign Descent Methods".** Its sufficient conditions on success probability use the variance σ_i² **and the third central moment ν_i³** of each coordinate ĝ_i. Experiments show convergence under multimodal and skewed distributions — [PMLR](https://proceedings.mlr.press/v139/safaryan21a/safaryan21a.pdf); [arXiv HTML](https://arxiv.org/html/1905.12938v6).
- **Chen et al. (NeurIPS 2020), "Distributed Training with Heterogeneous Data: Bridging Median- and Mean-Based Algorithms".** It is treated in Q2.
- **Karimireddy et al. (2019), "Error Feedback Fixes SignSGD".** It gives counterexamples in which biased sign compression fails to converge, and error feedback as the fix — [arXiv 1901.09847](https://arxiv.org/abs/1901.09847) (background; link not opened).
- **Kunstner et al. (ICLR 2023), "Noise is not the main factor behind the gap between SGD and Adam on transformers, but sign descent might be".** The Adam–SGD gap persists with full batches, and sign descent with momentum at large batch behaves like Adam — [arXiv 2304.13960](https://arxiv.org/abs/2304.13960) (background; link not opened). A related 2025 paper: "Is your batch size the problem? Revisiting the Adam-SGD gap in language modeling" — [arXiv 2506.12543](https://arxiv.org/pdf/2506.12543) (title only).
- **SGD foundations: under SGD, mean and covariance suffice to first order.**
  - Li, Tai, E, stochastic modified equations. The order-1 weak SME uses only the mean and covariance — [arXiv 1511.06251](https://arxiv.org/abs/1511.06251) (background).
  - Li, Malladi, Arora (NeurIPS 2021), "On the validity of modeling SGD with SDEs" — [arXiv 2102.12470](https://arxiv.org/abs/2102.12470) (background).
  - Smith et al. (ICLR 2021), an implicit regularizer built from the noise covariance — [arXiv 2101.12176](https://arxiv.org/abs/2101.12176) (background).
  - Li, Wang, Arora (ICLR 2022), "What happens after SGD reaches zero loss?". The slow SDE on the manifold depends on Σ — [arXiv 2110.06914](https://arxiv.org/abs/2110.06914) (background).
  - Wu et al. (ICML 2020), "On the Noisy Gradient Descent that Generalizes as SGD". Minibatch noise is written as (gradient matrix) × (sampling noise), and choosing the sampling noise sets the noise class — [PMLR](https://proceedings.mlr.press/v119/wu20c/wu20c.pdf). From background knowledge, not re-verified: different noise classes with the same covariance gave SGD-like generalization.

### Inferences
- **What the 2026 minibatch results jointly imply.** Per-sample, momentum-free sign descent learns a direction that depends on the *distribution of per-example sign patterns*. For logistic loss, the per-example gradient sign is −sign(y_i x_i) whatever the loss value, which is why Baek et al. get "a sum of sign vectors of the data." That direction is not a function of the gradient covariance. So an O(1), non-covariance-determined bias is already *implicit* in published work, but only at batch size 1 and only as a dataset-level statement. Nobody isolates *which* distributional feature (odd moments) is responsible.
- **What the SDE literature already contains.** The general SignSGD drift E[sign(g_j)] = 1 − 2P(g_j < 0) depends on each coordinate's *marginal* CDF at 0. For non-symmetric noise, the median shift ≈ −κ3/(6σ²) (Edgeworth) creates an O(1) drift difference even as η → 0. The papers I could see, however, restrict to Gaussian, Student-t or explicitly symmetric noise (2506.00181; Armacki et al.). So odd moments are *assumed away* rather than studied.
- **Only coordinate marginals matter for coordinatewise sign.** In the requester's construction, E[s1 s2 s3] changes those marginals because each coordinate of G is a multilinear (here linear) form in the s's. Muon (polar factor) and normalized SGD, by contrast, depend on the joint distribution.
- **"Coordinate-wise nonlinearity" is the wrong dividing line.** Any non-affine map φ applied to a *single* minibatch gradient has an η → 0 drift E[φ(gbar + ξ)] that in general depends on more than two moments. This includes normalization, the polar factor and clipping. For smooth φ the odd-moment term is ≈ (1/6)∇³φ(gbar)[κ3]. For g/‖g‖ this is suppressed by about κ3/‖gbar‖³ when the full-batch gradient dominates the noise. That would explain why normalized SGD showed no measurable split without the effect being exactly zero. Sign is non-smooth and acts coordinate by coordinate, where many |gbar_j| ≲ σ_j, so it is maximally sensitive.

### Gaps
- I could not retrieve the formal definition of Li–Tang–Zou's "Stochastic Sign Bias Matrix". In particular, I do not know whether it is E_batch[sign(minibatch gradient)] evaluated at the limiting direction, or a function of covariance-only quantities. This decides how close it comes to Claim 1. Read Sections 3–5 of arXiv 2602.11557 v2 (the html/pdf).
- I could not verify Malladi et al.'s exact noise and hyperparameter scaling assumptions, or whether the Compagnoni ICLR 2025 main theorem is stated for general (possibly asymmetric) noise or only for Gaussian and Student-t.
- I could not confirm the conclusions or future-work sections of Fan et al. (NeurIPS 2025) or Compagnoni et al. (ICLR 2025).
- I found no paper on the implicit bias of Shampoo or SOAP with minibatches, apart from the inclusion of Shampoo in Li–Wen–Lyu's slow-SDE framework.

---

## Q2. Is there any paper (2019–2026) showing that the implicit bias or learned function of sign-type optimizers depends on noise skewness, odd moments, or batch composition at fixed batch size?

### Takeaway
No paper I found holds batch size and gradient-noise covariance fixed and shows that odd moments or skewness change the implicit bias or learned function of a sign-type or orthogonalized optimizer. The closest results fall into three groups:
- **Convergence or fixed-point statements:** median vs mean (Chen et al. 2020), third central moments in success-probability bounds (Safaryan & Richtárik 2021), and the symmetry assumptions in Bernstein et al. 2018 and Armacki et al.
- **An implicit-bias result for a different algorithm:** asymmetric α-stable noise induces an implicit bias in SGD with Gaussian noise injection (Camuto et al. 2021).
- **Batching-scheme effects:** batch size 1 vs full batch (Baek et al. 2026; Li–Tang–Zou 2026).

Search coverage was limited by the blocked fetches and the exhausted search budget, so treat this as "none found", not as "none exists".

### Cited Findings
- **Chen et al. (NeurIPS 2020), "Distributed Training with Heterogeneous Data: Bridging Median- and Mean-Based Algorithms."**
  - It frames signSGD as a median-based algorithm: with majority vote, the update follows the sign of the coordinate-wise median of worker gradients.
  - Convergence arguments rely on the noise around the median being roughly unimodal and symmetric; under that symmetry the bias acts like a smaller effective learning rate. "Bounding asymmetricity is tricky."
  - Without noise, signSGD gets "stuck at some point where the gradient is a constant."
  - Adding controlled noise bridges median and mean. Too little noise "is unable to shrink the gap between median and mean."
  - Sources: [NeurIPS 2020 PDF](https://proceedings.neurips.cc/paper_files/paper/2020/file/f629ed9325990b10543ab5946c1362fb-Paper.pdf); [arXiv 1906.01736](https://arxiv.org/pdf/1906.01736).
  - This concerns stationary points of the distributed objective and heterogeneity across workers. It is not about the implicit bias of the learned function.
- **Safaryan & Richtárik (ICML 2021).** The success-probability conditions involve the third central moment ν_i³ of each stochastic-gradient coordinate, and experiments include skewed and multimodal noise — [arXiv HTML](https://arxiv.org/html/1905.12938v6). This is a convergence result, not an implicit-bias result.
- **Camuto, Wang, Zhu, Gürbüzbalaban, Holmes, Şimşekli, "Asymmetric Heavy Tails and Implicit Bias in Gaussian Noise Injections" (ICML 2021, PMLR 139:1249–1260).**
  - Gaussian noise injection induces *asymmetric* heavy-tailed noise in SGD updates, modeled by a Langevin-like SDE driven by asymmetric α-stable noise.
  - The authors prove that this induces an "implicit bias" whose strength varies with tail heaviness and *the level of asymmetry*. Empirically, the bias degrades performance.
  - Sources: [PMLR](https://proceedings.mlr.press/v139/camuto21a.html); [arXiv PDF](https://arxiv.org/pdf/2102.07006).
  - This is the closest published "skewness changes the implicit bias" result. But it is for SGD with GNI, and heavy tails (α < 2) break the covariance description even for SGD.
- **Baek, Song, Yun (ICLR 2026).** Adam's implicit bias depends on the batching scheme and the dataset, while Signum with β → 1 is invariant — [ICLR 2026](https://www.iclr.cc/virtual/2026/poster/10010047). Per-sample SignSGD's direction is a sum of the data's sign vectors — [OPT 2025](https://opt-ml.org/papers/2025/paper114.pdf). This varies the batching scheme, not the noise moments at fixed batch size.
- **Li, Tang, Zou (2026).** Batch-size-1 steepest descent without momentum converges to a different bias — [arXiv HTML v1](https://arxiv.org/html/2602.11557v1). This depends on batch size; dependence on composition at fixed b was not seen in the snippets.
- **Xiao et al. (ICML 2025).** signSGD's noise-compression effect depends on the noise distribution, and some distributions produce a risk floor — [arXiv PDF](https://arxiv.org/pdf/2411.12135) (snippet). This concerns risk curves in linear regression, not implicit bias.
- **Shumailov et al., "Manipulating SGD with Data Ordering Attacks."** Changing only the order and batching of the data, without changing the data, can manipulate the trained model — [arXiv 2104.09667](https://arxiv.org/pdf/2104.09667). This is evidence that batch composition matters in practice at finite η. The requester's samplers are a principled, controlled version of this.
- **Robust optimization with heavy-tailed noise via medoid mini-batch gradient sampling (arXiv 2605.07634).** The title indicates estimators that change the minibatch statistic used — [arXiv HTML](https://arxiv.org/html/2605.07634). Contents not checked.
- A non-academic summary page states that "when noise is asymmetric, the median is no longer a proxy for the mean" for sign-type estimators — [Lacuna direction page](https://lacuna.tiptreesystems.com/direction/robust-optimization-under-asymmetric-heavy-tailed-noise/txn_e0bbf02394f74a2e84e723d51995d1eb) (commentary only).

### Inferences
- The space between "noise symmetry is a convenient assumption for sign-method convergence" (2018–2025) and "small-batch, momentum-free sign descent has a data-dependent implicit bias" (2026) is, as far as I could find, unoccupied. Nobody has connected the two, i.e. shown that the *odd-moment part* of the minibatch noise is what shifts the implicit bias. The requester's matched-even-moment sampler pair is the natural controlled experiment for this, and I found no instance of it.
- Heavy-tailed class imbalance in language modeling (Kunstner et al. 2024, "Heavy-Tailed Class Imbalance and Why Adam Outperforms Gradient Descent on Language Models", [arXiv 2402.19449](https://arxiv.org/abs/2402.19449), background; link not opened) suggests that per-example gradient distributions in real LLM training are strongly skewed, because rare tokens produce rare large gradients. This is a plausible real-world source of odd-moment structure. It is an inference and was not verified as measured skewness.

### Gaps
- I found no empirical study that measures third-order or odd-moment structure of real minibatch gradient noise in deep nets and relates it to sign or orthogonalized optimizer outcomes. The search turned up none; Safaryan & Richtárik is the closest.
- I could not run the planned additional phrasings: "Rademacher symmetrization signSGD", "skewness Adam implicit regularization", "batch composition Lion" and "odd moments gradient noise SDE". The search budget ran out.

---

## Q3. Novelty verdicts on the four candidate claims

### Takeaway
| Claim | Verdict |
|---|---|
| 1. Covariance sufficiency for SGD only, not for sign methods | **Partially anticipated.** The SGD half is standard. The sign half is mathematically implicit in the SignSGD SDE drift 1 − 2P(g < 0) and in median-vs-mean work. The sufficiency framing, the isolation of odd moments, and the learned-function and implicit-bias consequences appear new. |
| 2. Averaging before the nonlinearity restores near-sufficiency | **Largely or partially anticipated** as an endpoint statement (Baek et al. 2026; Li–Tang–Zou 2026). New only if stated as a quantitative moment-suppression law. |
| 3. Pseudorandomness bridge | **Appears novel.** No prior work found that links bounded-independence fooling to data loaders and optimizers. |
| 4. Reflection/symmetrization intervention | **Partially anticipated as a technique** (noise-class surgery, antithetic sampling, symmetric-noise injection). **Appears novel as a diagnostic** of odd-moment dependence. |

### Cited Findings

**Claim 1: "Loss plus gradient-noise covariance" is sufficient for SGD's learned function to O(η²) but not for sign-type optimizers, whose small-η limit depends at O(1) on the full minibatch gradient distribution, including odd moments.**
- *SGD half (known; foundations).*
  - The order-1 SME and the SDE-validity results depend only on mean and covariance — [Li–Tai–E](https://arxiv.org/abs/1511.06251); [Li–Malladi–Arora 2021](https://arxiv.org/abs/2102.12470) (background).
  - Covariance-based implicit regularizers — [Smith et al. 2021](https://arxiv.org/abs/2101.12176); [Li–Wang–Arora 2022](https://arxiv.org/abs/2110.06914) (background).
  - Noise-class replacement framework — [Wu et al. ICML 2020](https://proceedings.mlr.press/v119/wu20c/wu20c.pdf).
- *Sign half: closest anticipations.*
  - The general-noise drift is 1 − 2P(noisy gradient < 0), via the noise CDF — [2502.17009](https://arxiv.org/pdf/2502.17009). Its SignSGD SDE parent paper is [Compagnoni et al. ICLR 2025](https://openreview.net/pdf/39b2e0d41c931e15c019f9290095985af4cdca7b.pdf).
  - Median vs mean — [Chen et al. 2020](https://proceedings.neurips.cc/paper_files/paper/2020/file/f629ed9325990b10543ab5946c1362fb-Paper.pdf).
  - Third central moment in sign success probability — [Safaryan & Richtárik 2021](https://arxiv.org/html/1905.12938v6).
  - Per-sample SignSGD learns a direction equal to a sum of the data's sign vectors — [Baek et al. OPT 2025](https://opt-ml.org/papers/2025/paper114.pdf).
  - Batch-size-1 bias differs from full batch — [Li–Tang–Zou 2026](https://arxiv.org/html/2602.11557v1).
- *How these differ from Claim 1.*
  - None frames the question as sufficiency of (loss, Σ).
  - None constructs samplers whose noise matches in all even moments.
  - None shows a learned-function (held-out prediction) split that stays O(1) as η → 0.
  - The SDE papers specialize to Gaussian, Student-t or *symmetric* noise — [2506.00181](https://arxiv.org/html/2506.00181).

**Claim 2: Momentum or averaging before the nonlinearity restores near-sufficiency of low moments.**
- Signum with β close to 1 reaches ℓ∞-max-margin for any batch size, while Adam's bias depends on the batching scheme and the dataset — [Baek et al. ICLR 2026](https://www.iclr.cc/virtual/2026/poster/10010047).
- Momentum lets small-batch steepest descent reach an approximate max-margin solution (batch–momentum trade-off), and variance reduction gives exact recovery — [Li–Tang–Zou](https://www.alphaxiv.org/@jichu-li).
- With long averaging windows for adaptive statistics, the SDEs and slow SDEs are covariance-only — [Malladi et al. 2022](https://proceedings.neurips.cc/paper_files/paper/2022/file/32ac710102f0620d0f28d5d05a44fe08-Paper-Conference.pdf); [Li–Wen–Lyu 2025](https://arxiv.org/abs/2511.02773).
- Convergence-side precedents: error feedback fixes sign bias — [Karimireddy et al. 2019](https://arxiv.org/abs/1901.09847) (background); momentum helps normalized SGD — [Cutkosky & Mehta 2020](https://arxiv.org/abs/2002.03305) (background; link not opened).
- *How these differ from Claim 2.* They state recovery of the full-batch max-margin direction, or convergence. They do not give a moment-resolved suppression law, or a design rule phrased as "where the nonlinearity sits relative to averaging."

**Claim 3: k-wise independent loaders fool SGD to O(η^k) but fool sign descent only to Õ(k^{-1/2}).**
- **DGJSV, "Bounded Independence Fools Halfspaces" (FOCS 2009; SIAM J. Comput. 2010).**
  - k-wise independence ε-fools every halfspace once k = O(ε⁻² log²(1/ε)).
  - This is tight up to log(1/ε) factors and matches a lower bound of Benjamini, Gurel-Gurevich and Peled (2007).
  - The method combines approximation theory with Servedio's structural results on halfspaces.
  - Sources: [Columbia page](https://www.cs.columbia.edu/%7Erocco/papers/focs09.html); [ECCC TR09-016](https://eccc.weizmann.ac.il/report/2009/016/download); [Edinburgh record](https://www.research.ed.ac.uk/en/publications/bounded-independence-fools-halfspaces-2/); [final PDF](https://www.cs.columbia.edu/%7Erocco/Public/bifh-final.pdf).
- A search for k-wise independent or bounded-independence sampling in SGD or data ordering found nothing relevant.
- Nearest themes:
  - Random-reshuffling theory — [Gürbüzbalaban et al. 1510.08560](https://arxiv.org/pdf/1510.08560); [Safran–Shamir 1908.00045](https://arxiv.org/pdf/1908.00045).
  - Data-ordering attacks — [Shumailov et al. 2104.09667](https://arxiv.org/pdf/2104.09667).

**Claim 4: Reflect the minibatch noise (G → 2·gbar − G) or symmetrize it (random sign flip of G − gbar) to measure dependence on odd moments.**
- Noise-class surgery for SGD: minibatch noise = (gradient matrix) × (sampling noise), with the sampling noise swapped out — [Wu et al. 2020](https://proceedings.mlr.press/v119/wu20c/wu20c.pdf).
- Antithetic minibatches: negatively correlated pairs keep the gradient unbiased and reduce variance, but finding pairs needs pairwise gradient inner products — [Liu et al. 1810.03124](https://arxiv.org/html/1810.03124).
- Adding symmetric noise to bridge median and mean for signSGD — [Chen et al. 2020](https://arxiv.org/pdf/1906.01736).
- Making the sign operator unbiased by injected stochasticity — [StoSignSGD 2026](https://arxiv.org/abs/2604.15416).
- "Symmetrization" for nonlinear SGD under heavy tails — [Armacki et al. 2507.09093](https://arxiv.org/html/2507.09093). The mechanism was not verified; this is the **highest-priority check** for Claim 4.
- Separating the explicit and implicit effects of asymmetric noise — [Camuto et al. 2021](https://proceedings.mlr.press/v139/camuto21a.html).
- *How these differ from Claim 4.* None (that I found) reflects the *realized* minibatch noise about the full-batch gradient so that all even moments are preserved exactly and only the odd ones flip. None uses that as a *measurement* of a trained model's dependence on odd moments for sign or orthogonalized optimizers.

### Inferences

**Claim 1: what a defensible version needs**
- A theorem stated about the *learned function or implicit bias*, not just the drift. For example: in separable linear or diagonal-network classification, two samplers with matched Σ, differing only in κ3, give different limiting directions under signSGD and the same direction under SGD up to O(η).
- A reviewer will say "E[sign(X)] obviously depends on the median" and cite Compagnoni et al. and Chen et al.
- Replace "coordinate-wise nonlinear" with "non-affine in a single minibatch gradient, weighted by the non-smoothness at the noise scale." This avoids an easy counterexample: normalized SGD also has odd-moment dependence in principle, just a small one.
- The O(η²) SGD statement holds at a fixed horizon t = ηT: per-step third-moment discrepancy η³ times T = t/η steps. On the minimizer manifold over η⁻² steps, the leading drift is Σ-only (Li–Wang–Arora). Third moments enter at O(η) relative order there. Both follow from standard weak-expansion arguments.

**Claim 2: a falsifiable prediction (my derivation, not from any paper)**
- At fixed β with η → 0, an EMA m = Σ w_k g_{t−k} of i.i.d. noise has standardized r-th cumulant Σw_k^r / (Σw_k²)^{r/2} × that of the single-step noise.
- For w_k = (1 − β)β^k, skewness is therefore suppressed by about (2^{3/2}/3)·√(1 − β) ≈ 0.94√(1 − β). In general the r-th cumulant is suppressed by about (1 − β)^{(r−2)/2}.
- Prediction: Signum and Lion keep a **non-zero, η-independent floor** in the odd-moment split. It is smaller by roughly √(1 − β) (about 0.3 at β = 0.9), and further reduced by coordinate saturation, because averaging shrinks σ_m relative to |gbar_j|.
- The requester's observation that Lion and Adam splits shrink with η may therefore be finite-η effects masking a small floor. It is worth testing at smaller η with more seeds.
- The design rule ("nonlinearity after averaging, with suppression ∝ effective window^{-(r−2)/2}") is new only in this quantitative, moment-resolved form.

**Claim 3: the Fourier structure behind the 1.6/√n**
- Let n sign bits be uniform subject to one parity constraint. For any f: {±1}ⁿ → ℝ, E_even[f] − E_odd[f] = 2·f̂([n]), twice the top Fourier coefficient.
- For the equal-weight halfspace (majority), f̂([n]) = ± C(n−1, (n−1)/2)/2^{n−1} ≈ √(2/(πn)). So 2f̂ ≈ 1.596/√n, which matches the requester's "≈ 1.6/√n" exactly.
- For generic (random-weight) halfspaces the top coefficient is exponentially small, which matches the requester's "exponential decay for random contrasts."
- So DGJSV's Õ(k^{-1/2}) is the *worst-case envelope*, attained by majority-like (regular, equal-weight) contrasts. This is the same structure as the Benjamini et al. lower bound.
- A strong paper would characterize the per-step "force" by the low-order Fourier tail or the regularity of the per-coordinate LTF, with DGJSV as the uniform bound.

**Claim 3: caveats**
- The SGD O(η^k) side is a straightforward moment-matching weak-Taylor argument.
- Practical loaders are not k-wise-independent constructions. The bridge becomes relevant if tied to samplers people actually use: without-replacement, stratified or class-balanced batching, sequence packing, deduplicated shards.
- Muon's polar factor is not a halfspace, so other fooling results would be needed (e.g. for polynomial threshold functions or functions of halfspaces). That is background knowledge, not checked here.
- With momentum, the sign is applied to a halfspace over many steps' bits, and each step's bits carry weight (1 − β)β^k. This links Claims 2 and 3 through halfspace regularity.

**Claim 4: practical issues**
- gbar must be exact (full batch) or estimated with a large batch B′. Estimation adds noise of order b/B′ relative variance, and that noise is itself symmetric.
- Reflection preserves the *joint* even moments of the realized minibatch vector. Coordinate-wise flips would not.
- A reviewer may see this as a natural ablation rather than a contribution. Its value is in what it reveals on real nets, i.e. how big the odd-moment dependence is for signSGD, Lion and Muon at realistic β.

### Gaps
- I could not confirm whether Armacki et al. 2507.09093 proposes an *algorithmic* symmetrization of stochastic gradients, for example differencing two samples. If it does, it directly anticipates the "random sign flip of G − gbar" idea as an algorithm, though not as a diagnostic.
- Not checked, because the search budget ran out:
  - Is the O(η^k) claim for k-wise independent sampling stated anywhere in the random-reshuffling or derandomized-SGD literature, or in "quasi-Monte Carlo SGD" work?
  - Has anyone used the Fourier spectrum of the sign map (O'Donnell-style analysis) for signSGD?
- Whether the Li–Tang–Zou "Stochastic Sign Bias Matrix" is an expectation of signs of minibatch gradients, which would make it a direct object for Claims 1 and 3, remains unknown.

---

## Q4. Which open problems do these authors state explicitly?

### Takeaway
The explicitly stated open directions are:
- a unified theory for small or batch-size-1 implicit bias (Li–Tang–Zou);
- a general characterization of mini-batch Adam beyond the β2 → 1 proxy (Baek et al.);
- the gap between idealized and practical Muon (Wu–Mansouri–Zhu);
- the more complex role of noise with decoupled weight decay (Compagnoni et al.);
- the weak link between implicit-bias results and generalization (Vasudeva et al.).

None of these names noise-distribution shape (odd moments) as an open problem.

### Cited Findings
- **Li–Tang–Zou.** Batch size 1 without momentum converges to a fundamentally different bias, "which suggests a unified theory may not cover small batches." Momentum and variance reduction recover the bias only at slower rates — [arXiv HTML v1](https://arxiv.org/html/2602.11557v1); [alphaXiv](https://www.alphaxiv.org/@jichu-li).
- **Baek et al.** General datasets are handled only through a proxy for the β2 → 1 limit. Mini-batch Adam shows data-dependent behavior and "a richer implicit bias", and Adam's bias depends on both the batching scheme and the dataset — [arXiv abs](https://arxiv.org/abs/2510.26303); [ICLR 2026](https://www.iclr.cc/virtual/2026/poster/10010047).
- **Wu–Mansouri–Zhu.** Practical Muon (finite Newton–Schulz iterations) drifts to the Frobenius bias, and the spectral bias needs iterations growing logarithmically over training — [arXiv 2610.20112](https://arxiv.org/pdf/2610.20112).
- **Compagnoni et al.** For AdamW and RMSpropW "the role of noise is much more complex" — [ICLR 2025](https://proceedings.iclr.cc/paper_files/paper/2025/hash/ee2e09b7a7b520bb348c0f1d5de0069d-Abstract-Conference.html).
- **Muon on homogeneous models.** The analysis assumes a decaying learning rate, so the constant-step regime is open — [arXiv 2602.16340](https://www.arxiv.org/pdf/2602.16340).
- **Generalization caveat.** A search summary attributes to Vasudeva et al. (arXiv 2510.22980) the remark that implicit-bias results "provide no direct guarantees about generalization performance" — [arXiv 2510.22980](https://arxiv.org/pdf/2510.22980v3). The related paper is "The Rich and the Simple: On the Implicit Bias of Adam and SGD" — [OpenReview PDF](https://openreview.net/pdf/a7ed7295e0892d9a95e6a3bc4a66c97d3b3e855a.pdf). The attribution of 2510.22980 to Vasudeva et al. is not verified.
- **Xiao et al.** For some noise distributions signSGD hits a risk floor — [arXiv 2411.12135](https://arxiv.org/pdf/2411.12135) (snippet).
- **StoSignSGD.** Plain SignSGD diverges on simple convex non-smooth objectives, and the authors pose unbiased sign conversion as a general framework — [arXiv 2604.15416](https://arxiv.org/abs/2604.15416).

### Inferences
Open problems implied by the literature (my synthesis):
1. Characterize the implicit bias of momentum-free or short-window sign, orthogonalized and normalized optimizers as a functional of the *minibatch noise law*, not of batch size alone.
2. Find the analogous odd-moment or matrix-skewness object for Muon and Scion: the polar factor of gbar + Ξ.
3. Give quantitative residual bias as a function of β and batch size, since Baek et al. and Li–Tang–Zou prove only the limits β → 1 or "approximate."
4. Measure real minibatch odd-moment structure in LLMs, for example from rare-token gradients.
5. Determine which practical sampler structures (without-replacement, stratified, packed) change sign-optimizer outcomes at O(1).

### Gaps
- I could not access the future-work sections of Fan et al. (NeurIPS 2025), Compagnoni et al. (ICLR 2025), Li–Wen–Lyu (NeurIPS 2025) or Yu et al. (NeurIPS 2026).

---

## Q5. Which research groups are most active here (scoop risk and potential collaborators)?

### Takeaway
The highest scoop risk on minibatch implicit bias of sign and steepest descent comes from:
- Difan Zou's group at HKU (with Yuan Cao);
- Chulhee Yun's group at KAIST;
- the Thrampoulidis/Schmidt line at UBC.

The highest risk on SDE noise models comes from the Compagnoni–Orvieto–Lucchi collaboration. Lijun Zhang's group (Nanjing) and Tong Zhang's group (UIUC) are very active on sign methods under heavy tails and unbiased signs. For the pseudorandomness angle, the natural collaborators are in TCS (the DGJSV authors), and I found no ML group working on it.

### Cited Findings
- **HKU (Difan Zou; Jichu Li, Xuan Tang; Yuan Cao, Chenyang Zhang).** Mini-batch steepest-descent implicit bias (2026) — [arXiv](https://arxiv.org/html/2602.11557v2). Adam ℓ∞ implicit bias (NeurIPS 2024) — [NeurIPS](https://proceedings.neurips.cc/paper_files/paper/2024/hash/2ac79356a03fe5e9250e5e77ebc76e6e-Abstract.html).
- **KAIST (Chulhee Yun; Beomhan Baek, Minhak Song).** Per-sample Adam and Signum implicit bias (ICLR 2026) — [ICLR](https://www.iclr.cc/virtual/2026/poster/10010047).
- **UBC (Christos Thrampoulidis, Mark Schmidt; Chen Fan).** Spectral descent and Muon implicit bias (NeurIPS 2025) — [arXiv](https://arxiv.org/abs/2502.04664).
- **Basel / ELLIS Tübingen / Oslo / MBZUAI (Enea Monzio Compagnoni, Aurelien Lucchi, Antonio Orvieto, Rustem Islamov, Frank Proske, Eduard Gorbunov).** SDEs for SignSGD, Adam, distributed sign and DP — [ICLR 2025](https://proceedings.iclr.cc/paper_files/paper/2025/hash/ee2e09b7a7b520bb348c0f1d5de0069d-Abstract-Conference.html); [2506.00181](https://arxiv.org/abs/2506.00181); [ICLR 2026 DP](https://proceedings.iclr.cc/paper_files/paper/2026/hash/8cac7857c9412423eb11c16847c827f4-Abstract-Conference.html). Orvieto is also on the Adam–SGD batch-size gap paper — [2506.12543](https://arxiv.org/pdf/2506.12543) (authorship from background knowledge).
- **Tsinghua (Kaifeng Lyu; Xinghan Li, Haodong Wen).** Adam, RMSProp and Shampoo slow SDE near the manifold (NeurIPS 2025) — [arXiv](https://arxiv.org/abs/2511.02773).
- **Princeton / TTIC (Sanjeev Arora, Sadhika Malladi, Zhiyuan Li).** Adaptive-method SDEs — [NeurIPS 2022](https://proceedings.neurips.cc/paper_files/paper/2022/file/32ac710102f0620d0f28d5d05a44fe08-Paper-Conference.pdf). AdamW ℓ∞ (Xie & Li) — [arXiv 2404.04454](https://arxiv.org/abs/2404.04454) (background).
- **UT Austin (Qiang Liu; Lizhang Chen).** Lion and Muon as constrained optimizers — [Lion](https://huggingface.co/papers/2310.05898); [Muon](https://arxiv.org/pdf/2506.15054).
- **Nanjing University (Lijun Zhang, Luo Luo, Yuanyu Wan; Dingzhi Yu, Hongyi Tao)** and **UIUC (Tong Zhang; Rui Pan, Yuxing Liu)**. Heavy-tailed sign methods — [NeurIPS 2026](https://neurips.cc/virtual/2026/poster/149007). StoSignSGD — [arXiv](https://arxiv.org/abs/2604.15416). The ℓ1 lower-bound SignSGD vs SGD paper is from Nanjing — [arXiv](https://arxiv.org/html/2605.06615v1).
- **McGill / Google DeepMind (Elliot Paquette, Atish Agarwala; Ke Liang Xiao, Noah Marshall).** High-dimensional exact dynamics of signSGD, and "Phases of Muon" — [ICML 2025](https://icml.cc/virtual/2025/poster/45544); [publications](https://elliotpaquette.github.io/publications.html).
- **CMU / Novi Sad (Soummya Kar, Aleksandar Armacki, Shuhua Yu; Dragana Bajović, Dušan Jakovetić from background knowledge).** Nonlinear SGD under symmetric heavy-tailed noise — [SIAM J. Optim.](https://doi.org/10.1137/24m1704154); [2507.09093](https://arxiv.org/html/2507.09093).
- **INRIA / Rutgers / Oxford (Umut Şimşekli, Mert Gürbüzbalaban, Chris Holmes, Alexander Camuto).** Asymmetric heavy-tailed noise and implicit bias — [ICML 2021](https://proceedings.mlr.press/v139/camuto21a.html).
- **Other names in the cited papers:**
  - KAUST (Peter Richtárik, Mher Safaryan) on stochastic sign descent theory — [PMLR](https://proceedings.mlr.press/v139/safaryan21a/safaryan21a.pdf).
  - UMN (Mingyi Hong) and CMU (Steven Wu) on median vs mean — [NeurIPS 2020](https://proceedings.neurips.cc/paper_files/paper/2020/file/f629ed9325990b10543ab5946c1362fb-Paper.pdf). Author list from background knowledge.
  - Muon bias-loss authors (Wu, Mansouri, Zhu) — [arXiv](https://arxiv.org/pdf/2610.20112).
- **Pseudorandomness side (TCS).** Ilias Diakonikolas, Parikshit Gopalan, Ragesh Jaiswal, Rocco Servedio (Columbia), Emanuele Viola (Northeastern) — [Columbia](https://www.cs.columbia.edu/%7Erocco/papers/focs09.html); [Northeastern PDF](https://khoury.northeastern.edu/~viola/papers/bifh-final.pdf).

### Inferences
- **Scoop risk on Claims 1 and 2: high.** Both Zou's group and Yun's group are explicitly studying how small-batch, momentum-free sign and Adam bias departs from full batch, and each is one step from asking "which property of the minibatch distribution drives this?" A NeurIPS 2027 submission (deadline about May 2027) should lead with what they are least likely to produce:
  - the matched-even-moment construction and odd-moment theory;
  - the pseudorandomness and Fourier characterization (Claim 3);
  - the reflection diagnostic on real nets (Claim 4).
- **Scoop risk on Claim 3: low**, because there is no ML–TCS overlap in the results. The main risk is a reviewer judging it a curiosity unless it is tied to real samplers.
- **Possible collaborators and supervisors:**
  - Orvieto or Lucchi (SDE noise models);
  - Lyu (slow SDEs);
  - Thrampoulidis or Schmidt (steepest-descent geometry);
  - Paquette (exact high-dimensional dynamics, where a skewed noise model could give closed-form split predictions);
  - Servedio, Diakonikolas or Gopalan (pseudorandomness).

### Gaps
- Some affiliations and author lists are from background knowledge and were not re-verified: Chen et al. 2020's authors, Armacki's co-authors, and Orvieto's authorship on 2506.12543.
- I could not check which of these groups have 2026–2027 OpenReview submissions under review on these exact topics. OpenReview listing searches were not possible.

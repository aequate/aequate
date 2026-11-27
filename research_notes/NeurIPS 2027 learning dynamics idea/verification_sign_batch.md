# Novelty and Scoop-Risk Check: Candidate A+B (sign/orthogonalized optimizers, odd moments, batch composition)

Method note: I downloaded and read the full arXiv PDFs (pdftotext) for every paper marked "full text". The arXiv API and the OpenReview search API both worked. OpenReview PDFs and single-note pages returned a "Challenge verification required" 403, so every OpenReview-only paper (ICLR 2027 submissions, the ICML 2026 k-wise shuffle paper) is judged **from the abstract alone**. Each such case is flagged. Search date: 2026-11-27.

Claims being checked (short labels used below):
- **C1:** For sign-type, coordinatewise-nonlinear or orthogonalized optimizers, the small-η limit depends on odd moments of the gradient noise, so loss plus covariance is not a sufficient statistic. For SGD, higher moments only enter at O(η²).
- **C2:** Which examples share a batch (higher-order co-occurrence) changes the solution at O(1), even with exposure, pairwise co-occurrence and covariance held fixed. Reflected samplers give different solutions.
- **C3:** Momentum or averaging placed before the nonlinearity suppresses the effect, via a quantitative moment-suppression law.
- **C4:** k-wise independent loaders fool SGD to O(η^k) but sign descent only to about k^{-1/2} (DGJSV, "bounded independence fools halfspaces").
- **C5:** A diagnostic that reflects or symmetrizes minibatch noise about the full-batch gradient (G → 2ḡ − G).

---

## Q1. What do the closest papers (a)–(g), plus newly found neighbours, prove and leave open relative to C1–C5? (full text)

### Takeaway
None of the seven named papers proves or measures an odd-moment (skewness) effect.
- (a), (e) and (g) are variance-only or Gaussian.
- (f) writes a fully general SignSGD drift but only instantiates it for Gaussian and Student-t noise.
- (b) and (c) vary batch size, batching scheme and momentum, never which examples share a batch.
- (d) gets an O(η) effect from optimizer memory ("fixed clock") acting on **order**, not from the nonlinearity acting on **composition**.

The gap is real but visible to others. One ICML 2026 paper from the Compagnoni–Orvieto–Lucchi group explicitly lists "asymmetric noise distributions" as future work. An ICLR 2027 submission (Jacobs & Burkholz) uses noise symmetry precisely to kill the term that C1 is about.

### Cited Findings

**(a) "Denoise First, Orthogonalize Later" (Xianliang Li, Zihan Zhang, Weiyang Liu, Han Bao; arXiv 2606.03899 v3; NeurIPS 2026). Full text.**
- Venue is confirmed by the PDF footer "40th Conference on Neural Information Processing Systems (NeurIPS 2026)" and by OpenReview 4ZeLyC7o3w. — [arXiv](https://arxiv.org/abs/2606.03899); [OpenReview](https://openreview.net/forum?id=4ZeLyC7o3w)
- **Noise model (Assumption 1).** G_t = G_sig_t + Ξ_t. The perturbation is a "bounded variance mean-zero orthogonal sequence": E[Ξ_t] = 0, E‖Ξ_t‖_F² ≤ η, and E⟨Ξ_{t1}, Ξ_{t2}⟩ = 0. Only first and second moments are constrained. The authors say this "cover[s] time-dependent noise and finite-variance heavy-tailed noise". — [arXiv](https://arxiv.org/abs/2606.03899)
- **Theorem 1.** Momentum opens a spectral gap whose tail singular values decay as (2T − 1)^{-1/4}, with T = 1/(1 − β). The authors note this floor "uses only the second-moment bound of Assumption 1(b)". — [arXiv](https://arxiv.org/abs/2606.03899)
- **Theorem 2.** Pre-polar (O(M_t), standard Muon) dominates Post-polar (momentum of O(G_t)) and Polar-only in expected signal alignment E⟨·, G_sig⟩ / ⟨O(G_sig), G_sig⟩. This holds "for every choice of fixed (G_sig, {Ξ_t}) such that the law of Ξ_t is absolutely continuous". The bounds are stated through the variance bound η only. — [arXiv](https://arxiv.org/abs/2606.03899)
- **Theorem 3.** Quantitative separation (Polar-only alignment vanishes as m → ∞), proved only under the rank-1 spiked **Gaussian** model (Assumption 5, i.i.d. N(0, σ²) entries). — [arXiv](https://arxiv.org/abs/2606.03899)
- **Limitations, verbatim.** "Theorem 3 is proved under the rank-1 spiked Gaussian model. Extending it to general rank-r coherent signals or to non-Gaussian perturbations would require sharper concentration tools for the polar factor." The other listed open item is time-varying momentum schedules. — [arXiv](https://arxiv.org/abs/2606.03899)
- **What it does not do.** It has no implicit-bias or solution-selection result and no small-η or SDE limit. It never discusses how batches are formed. Minibatch noise is assumed to satisfy Assumption 1(b) "provided that the sampling is independently conditional on the past". It studies alignment and variance, not the bias E[O(G)] − O(E[G]) induced by odd moments. — [arXiv](https://arxiv.org/abs/2606.03899)
- **Verdict against the earlier snippet.** The claim that it "leaves non-Gaussian noise to future work" is confirmed. That future work is about concentration for Theorem 3, not about skewness.

**(b) Li, Tang, Zou, "The Implicit Bias of Steepest Descent with Mini-batch Stochastic Gradient" (arXiv 2602.11557 v2; ICML 2026, OpenReview OT9cxeWbEO). Full text, v1 and v2.**
- **Sampling scheme.** Random reshuffling only: "At each epoch, the training set is uniformly randomly partitioned into m disjoint mini-batches of size b." Batch formation is not otherwise varied. — [arXiv](https://arxiv.org/abs/2602.11557); [OpenReview](https://openreview.net/forum?id=OT9cxeWbEO)
- **Theorem 4.1 (no momentum).** The large-batch condition ρ = γ − 4(n/b − 1)R > 0 can hold only when b = n. So "without momentum, worst-case convergence and successful classification can be guaranteed only in the full-batch-gradient regime". — [arXiv](https://arxiv.org/abs/2602.11557)
- **Proposition 4.2.** Random-reshuffling SignSGD with n = 2, b = 1 never strictly classifies both points, for any step size. — [arXiv](https://arxiv.org/abs/2602.11557)
- **Theorem 4.4 (momentum).** Small-batch convergence to an approximate max-margin solution needs b = Ω(n((1 − β1)R/γ)^{1/3}), giving a batch–momentum trade-off. The mechanism is that "temporal gradient accumulation exploits the epoch-wise zero-sum structure of Random Reshuffling to cancel stochastic fluctuations". The authors criticize Baek et al. for using "a fixed mini-batch partition that is cycled deterministically". — [arXiv](https://arxiv.org/abs/2602.11557)
- **Theorem 4.7 (variance reduction).** Recovers the exact full-batch bias for any b. — [arXiv](https://arxiv.org/abs/2602.11557)
- **The "Stochastic Sign Bias Matrix"** is defined in Appendix H.2 (Definition 4.9 in the main text, "Bias Directions"). It is W̄_sign := Σ_i v_i sign(x_i)^T, with v_i[c] = +1 if c = y_i and −1 otherwise. It applies only to **batch size 1** SignSGD on a constructed "orthogonal scale-skewed" dataset x_i = α_i e_{y_i}. Theorem H.2 / 4.10 shows W_t/‖W_t‖ → W̄_sign/‖W̄_sign‖. The authors note the update direction "depends only on the data sample i and is independent of the weights", and the limit "depends only on the class labels and their frequencies". It is a sum of per-example sign patterns, not a covariance functional. — [arXiv](https://arxiv.org/abs/2602.11557)
- **Batch composition at b > 1 never enters.** Results depend on b, β and VR. The only per-sample object is at b = 1, where composition is trivial and only label frequencies (exposure) matter. Stated limitations: linear models only; no characterization beyond the counterexample outside the full-batch regime; a constructed dataset at b = 1. — [arXiv](https://arxiv.org/abs/2602.11557)

**(c) "Baek et al." = Baek, Song, Yun, "Implicit Bias of Per-sample Adam on Separable Data: Departure from the Full-batch Regime" (arXiv 2510.26303 v3; ICLR 2026, per the PDF header). Full text.** No other Baek 2026 sign/steepest-descent paper turned up on arXiv. This is the paper the earlier note meant.
- **Theorem 5.1.** Inc-Signum with momentum β ∈ (1 − ε, 1) reaches the ℓ∞-max-margin direction "for arbitrary mini-batch sizes", with ε = min(δ, γ∞/2) / (2D · (N/b)(N/b − 1)) when b < N. — [arXiv](https://arxiv.org/abs/2510.26303)
- **Batching scheme (Algorithm 4).** Deterministic contiguous cyclic batches B_t = {(t·b + i) mod N}. — [arXiv](https://arxiv.org/abs/2510.26303)
- **Lemma G.2 (EMA misalignment).** ‖m_t − ∇L(w_t)‖_1 ≤ (1 − β) D (N/b)(N/b − 1) + C1 η_t + C2 β^t G(w_t). The authors call β ≈ 1 "intrinsic to the mini-batch setting"; Figure 10 shows smaller b needs β closer to 1. — [arXiv](https://arxiv.org/abs/2510.26303)
- **β = 0, b = 1 remark.** SignSGD converges in direction to Σ_i sign(x_i), "neither the ℓ2- nor the ℓ∞-max-margin solution". — [arXiv](https://arxiv.org/abs/2510.26303)
- **Adam results.** Inc-Adam's bias "crucially depends on both the batching scheme and the dataset". The general case is handled through an AdamProxy in the β2 → 1 limit. A "key limitation of our analysis is that it assumes β2 → 1 and a batch size of 1"; formal batch-size dependence is left for future research. — [arXiv](https://arxiv.org/abs/2510.26303)

**(d) Sweeney, "Optimizer Memory Makes Shuffle Order a First-Order Source of Fine-Tuning Noise" (arXiv 2606.29554 v1, 28 Jun 2026; single author, Sideplane.ai; no venue). Full text.**
- **Proposition 1.** For a "regular" (memoryless) optimizer, reordering an equal multiset gives O(η²), the commutator η²[X_B, X_A]. — [arXiv](https://arxiv.org/abs/2606.29554)
- **Theorem 1 (lifted-state clock theorem).** When the optimizer state advances on the step clock (fixed β, de-bias counters), the equal-multiset contrast is ηΛ + O(η²). The limit is a fixed window of K steps with η → 0. "Matching the memory clock to τ = ηk restores the regular exponent." This is therefore **not** the SDE-scaled limit. — [arXiv](https://arxiv.org/abs/2606.29554)
- **Lion and Muon are not covered by the theorem:** "Sign-based Lion and orthogonalized Muon are nonsmooth, so we treat them as empirical fixed-clock comparisons." Mean-contrast exponents: Lion p ≈ 1.07–1.09, AdamW 0.91, SGD ≈ 2. Lion's variance slope (2.87) is "inconclusive"; Muon's variance slope is 1.56. — [arXiv](https://arxiv.org/abs/2606.29554)
- **Scope.** The object is the order of "domains"/blocks in a window, not batch membership. The paper does not treat sign nonlinearity acting on the batch mean, odd moments or composition. Its result "is local to the measurement window — independent reshuffling can average the channel across windows". — [arXiv](https://arxiv.org/abs/2606.29554)
- Related work it cites that is worth checking: Shaw & Whalley 2025 (symmetric minibatching with momentum lowers bias order from O(h²) to O(h⁴)); Cattaneo & Shigida 2025; Sevetlidis & Pavlidis 2026 (optimizer-memory order sensitivity); LeDoux 2026 ("The Order Is The Message"). — [arXiv](https://arxiv.org/abs/2606.29554)

**(e) Tao, Yu, Zhang, "When and Why SignSGD Outperforms SGD: A Theoretical Study Based on ℓ1-norm Lower Bounds" (arXiv 2605.06615 v2; NeurIPS 2026, OpenReview Up1I1hhYE6). Full text.**
- **Noise model.** A separable noise model with per-coordinate variances σ_i² (Assumption 2a). — [arXiv](https://arxiv.org/abs/2605.06615)
- **"Skew" means variance concentration across coordinates, not distributional skewness.** χ(σ) = d‖σ‖₂²/‖σ‖₁² ∈ [1, d]; "χ(σ) ≈ d corresponds to highly skewed noise acting on only a few coordinates". — [arXiv](https://arxiv.org/abs/2605.06615)
- **Measurement (Section 6.3, Appendix E.2).** Only per-coordinate standard deviation σ̂_i from K frozen-checkpoint minibatch gradients, Eq. (39). nanoGPT and LLaMA show "stronger coordinate-wise variance heterogeneity" than ResNet-20. No third moment is measured. — [arXiv](https://arxiv.org/abs/2605.06615); [OpenReview](https://openreview.net/forum?id=Up1I1hhYE6)

**(f) Compagnoni, Liu, Islamov, Proske, Orvieto, Lucchi, "Adaptive Methods through the Lens of SDEs" (arXiv 2411.15958; ICLR 2025, OpenReview ww3CLRhF1v). Full text.**
- **Batches.** "i.i.d. random variables uniformly distributed on {1,…,N}" (with replacement). The noise satisfies ∇f_γ = ∇f + Z with E[Z] = 0. Z must have a "bounded and smooth probability density" (strictly positive, C⁸, integrable derivatives). **There is no symmetry assumption in the general theorem.** — [arXiv](https://arxiv.org/abs/2411.15958); [OpenReview](https://openreview.net/forum?id=ww3CLRhF1v)
- **Theorem 3.2 / C.16 (SignSGD, order-1 weak approximation).** dX = −(1 − 2P(∇f_γ(X) < 0)) dt + √η Σ̄^{1/2} dW, i.e. drift 2F_Z(−∇f) − 1 (Lemma C.8). The drift therefore depends on the full marginal CDF. — [arXiv](https://arxiv.org/abs/2411.15958)
- **Every explicit instantiation is symmetric.** Corollary 3.3 is Gaussian (Erf drift); Lemma 3.10 is Student-t; Section C.5 ("Alternative Noise Assumptions") is still Gaussian with a Ziyin-style covariance. No skewed example and no discussion of odd moments. — [arXiv](https://arxiv.org/abs/2411.15958)
- **Adam/RMSprop SDE.** Uses ρ2 = O(1) with β2 = 1 − ηρ2 (β2 → 1 as η → 0), so V_t tracks (∇f)² + diag(Σ), which is covariance only. Fixed ("short") β2 is not covered. — [arXiv](https://arxiv.org/abs/2411.15958)
- **Technical point for C2.** The density assumption is violated by exact finite-dataset minibatch sampling, which is discrete. An exact-sampler claim must handle a discontinuous P(·< 0). — [arXiv](https://arxiv.org/abs/2411.15958)

**(g) Xie, "Muon Under Gradient Noise and the Limits of Orthogonalization Near Optima" (arXiv 2609.32861 v1, 26 Sep 2026; single author, UC Irvine; no venue found). Full text.**
- **Noise model (Eq. 4).** G_k = Y + σ_g Z_k with i.i.d. N(0, 1) entries. Theorem 4.1 allows any nondegenerate Gaussian covariance. — [arXiv](https://arxiv.org/abs/2609.32861)
- **Results.**
  - Proposition 3.1: Gaussian smoothing makes E[P(Y + σZ)] ≈ (c/σ)Y, i.e. a scaled gradient step in the mean.
  - Theorem 4.1: a Bussgang–Stein decomposition into a response-matched linear part plus an uncorrelated nonlinear residual.
  - Section 5: a Hermite expansion in which degree-ℓ components decorrelate as β^{ℓ|h|}. Momentum therefore "suppresses the residual's accumulated covariance relative to the linear part, but never eliminates it"; for scalars the excess ratio drops from R0 = 1.57 to R_{0.9} ≈ 1.09.
  - [arXiv](https://arxiv.org/abs/2609.32861)
- **Discussion, verbatim.** "The response theorem assumes a Gaussian input law, and the temporal theorem a stationary buffer driven by independent Gaussian innovations." Section 7.4 notes "Real gradient noise is anisotropic, non-Gaussian, and has a nonzero mean" but only measures the covariance residual. An odd-moment-induced **mean** bias is not analysed. Because of Gaussianity, the mean is linear by construction. — [arXiv](https://arxiv.org/abs/2609.32861)

**Newly found neighbours (full text unless noted)**
- **Compagnoni, Islamov, Proske, Lucchi, Orvieto, Gorbunov (arXiv 2506.00181; ICML 2026, OpenReview Pmsc4yytlf).**
  - Assumption: "we always assume that at each x … Z_i(x) is absolutely continuous and has a coordinate-wise symmetric distribution."
  - Drift: Ξ(x) = F(x) − 1/2 "for any coordinate-wise symmetric noise".
  - Future work, verbatim: "Extending the results to heterogeneous settings — where clients may have different tail indices, variance structures, or asymmetric noise distributions — is an important direction for future work."
  - [arXiv](https://arxiv.org/abs/2506.00181); [OpenReview](https://openreview.net/forum?id=Pmsc4yytlf)
- **Jacobs & Burkholz (CISPA), "From Parallel to Sequential: Small-Batch Noise Restores Simplicity Bias of Muon" (arXiv 2610.16868; ICLR 2027 submission FK21WImMbT; OPT 2026 workshop version tCNXvqBCgv).**
  - Small-batch noise changes what Muon learns (sequential rather than parallel feature learning) through stochastic smoothing of the spectral operator.
  - Lemma 4.5 assumes a **symmetric** noise law and expands E[Sign(a + ξ)] = 2f(0)a + f''(0)a³/3 + o(a³), "by symmetry … f'(0) = 0". Under asymmetry, the constant 1 − 2F(0) and the f'(0)a² term are exactly C1's leading terms; the paper assumes them away.
  - [arXiv](https://arxiv.org/abs/2610.16868); [OpenReview](https://openreview.net/forum?id=FK21WImMbT)
- **Roulet & Agarwala, "Per-example gradients: a new frontier…" (arXiv 2510.00236; ICML 2026, OpenReview YB6U1yWcGy).**
  - Compares SignEMA = sign∘EMA∘avg, SignSGD = EMA∘sign∘avg and MicroSignSGD = EMA∘avg∘sign. Finds "the optimal placement of the sign operation in the gradient processing chain is crucial".
  - Appendix C: "SNR_sign(X) is sensitive to the details of tails, and imbalance like discrepancy between the median and mean". The analysis then assumes the median is at 0 and the mean is 0, and recommends applying sign "after as much averaging as possible".
  - This is SNR/variance reasoning with no odd-moment bias law.
  - [arXiv](https://arxiv.org/abs/2510.00236); [OpenReview](https://openreview.net/forum?id=YB6U1yWcGy)
- **Xiao, Marshall, Agarwala, Paquette, "Exact Risk Curves of signSGD in High-Dimensions" (arXiv 2411.12135; venue not verified).**
  - One-pass linear regression with Gaussian data. "The distribution of the label noise has a nontrivial impact"; it enters through the compression function φ (e.g. φ = 2/π for no noise, 2√2x/(π√(2x + v²)) for Gaussian), so the risk ODE depends on the label-noise law beyond its variance.
  - Data are symmetric Gaussian and odd moments are not isolated.
  - [arXiv](https://arxiv.org/abs/2411.12135)
- **Cattaneo & Shigida, "The Effect of Mini-Batch Noise on the Implicit Bias of Adam" (arXiv 2602.01642, Feb 2026).**
  - Uses fixed β1, β2 and without-replacement sampling, "agnostic to its distribution".
  - The expansion is truncated at O(d³) ("terms of order at least p in (derivatives of) noise"). Only covariance terms MBN1–MBN5 are kept, interpreted in the "gradient-dominated" regime where sign ∂_iL_0 ≈ sign ∂_iL.
  - Third-order noise terms are explicitly dropped.
  - [arXiv](https://arxiv.org/abs/2602.01642)
- **Malladi, Lyu, Panigrahi, Arora (arXiv 2205.10287, 2022).**
  - The SDE theory for adaptive methods requires a "Low Skewness Condition" (|E z^{⊗3}| ≤ K3/σ).
  - Quote: "higher order moments of the gradient noise have non-negligible effects on training that the Itô SDE cannot capture."
  - This is the standard baseline that C1's SGD contrast rests on.
  - [arXiv](https://arxiv.org/abs/2205.10287)
- **Wang, Li, Wang, Wang, Wang, Wu, "When and How SignSGD Outperforms SGD: A Functional Scaling Law Perspective" (arXiv 2611.16560; NeurIPS 2026, OpenReview g7xKEe1njs).**
  - "Gradient noise smooths the sign operator, inducing an effective preconditioned SGD."
  - Appendix C.5's "extension to non-Gaussian gradient noise" yields a **symmetric** Gaussian scale mixture at zero error.
  - [arXiv](https://arxiv.org/abs/2611.16560)
- **"When and How Does Muon Precondition? The Role of Structured Gradient Noise" (arXiv 2610.31728; ICLR 2027 submission oFobMG1OKo).**
  - Minibatch task counts B_q ~ Multinomial(B, p). "A batch containing only the frequent task leaves the rare-task Muon margin unchanged but can decrease the corresponding SignSGD margin."
  - Uses "isotropic covariance closure". Notes the momentum identity B_eff = B(1 + β)/(1 − β) "is not a distributional identity".
  - Composition enters only as i.i.d. multinomial counts, with no control of exposure or co-occurrence.
  - [arXiv](https://arxiv.org/abs/2610.31728); [OpenReview](https://openreview.net/forum?id=oFobMG1OKo)

### Inferences
- Across all papers, C1's object ("odd moments enter the leading-order drift of sign-type/orthogonalized optimizers, unlike SGD") falls into the exact hole the literature leaves: symmetric, Gaussian or variance-only assumptions everywhere. The general SignSGD drift 1 − 2P(·< 0) (f) and the label-noise φ dependence (Xiao et al.) mean a reviewer can say "the drift depends on the CDF; this is known". The contribution must be framed as:
  1. isolating skewness as the leading correction;
  2. proving the SGD/sign contrast in order of η;
  3. covering Lion, Muon and short-β2 RMSprop, none of which have an asymmetric-noise SDE;
  4. measuring it in real training.
- In the papers that analyse the batch-size-1 limit, the limiting direction is already a non-covariance functional of the data: Σ_i v_i sign(x_i)^T (Li–Tang–Zou) and Σ_i sign(x_i) (Baek et al.). That supports C2's mechanism, but nobody moves from batch size to composition at fixed b.
- (d) and C2 use different mechanisms. Sweeney's O(η) comes from fixed-clock memory and vanishes under clock matching. C2's O(1) effect comes from the nonlinearity acting on the batch mean, which survives the SDE-scaled limit. The paper should state this contrast explicitly, because reviewers will cite Sweeney.

### Gaps
- I could not open OpenReview PDFs (403 challenge). Claims about ICLR 2027 submissions (oFobMG1OKo apart from its arXiv twin, FK21WImMbT apart from its arXiv twin, LtIqPtdjgv, QMYme05gF5, Yw9XeOvdCC, jAdZT9Oi6d) rest on abstracts or arXiv twins.
- I did not verify a peer-reviewed venue for Xiao et al. 2411.12135, Sweeney 2606.29554 or Xie 2609.32861.

---

## Q2. Systematic arXiv API sweep (2024 – Nov 2026): every hit that touches a claim

### Takeaway
About 200 phrase queries were run through export.arxiv.org, restricted to cs.LG where useful. Zero hits matched any of: signSGD skewness, "odd moments" or "third moment" with sign descent, "beyond covariance" SGD noise, non-Gaussian noise with implicit bias, batch composition with implicit bias, batch co-occurrence, k-wise or pairwise independent SGD, pseudorandom data loader, derandomized SGD, antithetic SGD, reflected minibatch, Lion SDE, or Muon SDE (plus many paraphrases). The hits that touch claims are adjacent, not overlapping. They are listed below by claim.

### Cited Findings
**Touching C1 (noise law beyond covariance for sign/spectral methods)**
- 2411.15958 (Compagnoni et al., ICLR 2025): general CDF drift, Gaussian and Student-t instances. — [arXiv](https://arxiv.org/abs/2411.15958)
- 2506.00181 (ICML 2026): coordinatewise symmetric noise assumed; asymmetry listed as future work. — [arXiv](https://arxiv.org/abs/2506.00181)
- 2502.17009 (Compagnoni et al., AISTATS 2025, DSignSGD SDEs). — [arXiv](https://arxiv.org/abs/2502.17009)
- 2603.03226 (DP-SignSGD SDE). — [arXiv](https://arxiv.org/abs/2603.03226)
- 2411.12135 (signSGD risk depends on the label-noise law through φ). — [arXiv](https://arxiv.org/abs/2411.12135)
- 2603.02069 (Kim, Song, Yun, signSGD scaling laws with a "noise-reshaping effect"; abstract only). — [arXiv](https://arxiv.org/abs/2603.02069)
- 2611.16560 (functional scaling law: noise-smoothed sign; symmetric extension only). — [arXiv](https://arxiv.org/abs/2611.16560)
- 2610.16868 (Muon smoothing; symmetric noise in Lemma 4.5). — [arXiv](https://arxiv.org/abs/2610.16868)
- 2609.32861 (Muon under Gaussian noise; Hermite expansion). — [arXiv](https://arxiv.org/abs/2609.32861)
- 2510.00236 (sign placement; SNR depends on median–mean imbalance). — [arXiv](https://arxiv.org/abs/2510.00236)
- 2602.07425 (Yu, Tao, Wan, Luo, Zhang: SignSGD, Lion and Muon under a generalized heavy-tailed condition; convergence rates; abstract only). — [arXiv](https://arxiv.org/abs/2602.07425)
- 2604.25550 ("Enhancing SignSGD": small-batch rate "under unimodal symmetric gradient noise"; abstract only). — [arXiv](https://arxiv.org/abs/2604.25550)
- 2507.12091 (sign momentum without the "unimodal symmetric" assumption; rates only; abstract only). — [arXiv](https://arxiv.org/abs/2507.12091)
- 2602.03001 (non-Euclidean gradient noise scales for sign and spectral descent; variance-based; abstract only). — [arXiv](https://arxiv.org/abs/2602.03001)
- 2610.08975 (Dang, Wen, Malladi, "The Best Optimizer Depends on Batch Size"; noisy quadratic model; abstract only). — [arXiv](https://arxiv.org/abs/2610.08975)
- 2602.01642 (Cattaneo & Shigida: Adam minibatch-noise implicit bias, truncated at second order). — [arXiv](https://arxiv.org/abs/2602.01642)
- 2205.10287 (Malladi et al.: low-skewness condition). — [arXiv](https://arxiv.org/abs/2205.10287)

**Touching C2 (composition/order effects for nonlinear or stateful optimizers)**
- 2606.29554 (Sweeney: order, fixed-clock memory). — [arXiv](https://arxiv.org/abs/2606.29554)
- 2602.11557 (Li–Tang–Zou): batch size and random reshuffling. — [arXiv](https://arxiv.org/abs/2602.11557)
- 2510.26303 (Baek et al.): batching scheme and cyclic partition. — [arXiv](https://arxiv.org/abs/2510.26303)
- 2610.31728: multinomial task counts and Muon/SignSGD margins. — [arXiv](https://arxiv.org/abs/2610.31728)
- 2608.24593 (Guo, "Delayed Optimizer-State Transport…": AdamW state × near-future minibatch interaction; abstract only). — [arXiv](https://arxiv.org/abs/2608.24593)
- 2608.19762 ("Finite-Horizon Input–Output Dynamics of Minibatch Perturbations in AdamW"; abstract only). — [arXiv](https://arxiv.org/abs/2608.19762)
- 2601.16563 and 2601.21624 (Sevetlidis & Pavlidis: training memory and order-window swaps; back-flow "amplif[ied] under higher momentum, larger batch overlap"; abstract only). — [arXiv 2601.16563](https://arxiv.org/abs/2601.16563); [arXiv 2601.21624](https://arxiv.org/abs/2601.21624)
- 2603.25047 (LeDoux, "The Order Is The Message": ordering alone changes grokking on modular arithmetic; abstract only). — [arXiv](https://arxiv.org/abs/2603.25047)
- 2611.18124 (Muon O(ε^{-3}) under shuffling; convergence only; abstract only). — [arXiv](https://arxiv.org/abs/2611.18124)

**Touching C3 (averaging before the nonlinearity)**
- 2606.03899 (Denoise First). — [arXiv](https://arxiv.org/abs/2606.03899)
- 2609.32861 (Hermite decorrelation β^{ℓ|h|}). — [arXiv](https://arxiv.org/abs/2609.32861)
- 2510.00236 (sign placement). — [arXiv](https://arxiv.org/abs/2510.00236)
- 2510.26303, Lemma G.2: (1 − β) misalignment bound. — [arXiv](https://arxiv.org/abs/2510.26303)
- 2602.11557, Theorem 4.4: batch–momentum trade-off. — [arXiv](https://arxiv.org/abs/2602.11557)
- 2607.29674 (sign placement around the Muon LMO under compression; deterministic counterexamples; not noise moments). — [arXiv](https://arxiv.org/abs/2607.29674)

**Touching C4 (pseudorandom / k-wise loaders)**
- No arXiv hit. The only k-wise-independence-for-shuffling paper is OpenReview-only (Q3).
- "Bounded independence" queries returned only unrelated TCS and PDE papers.

**Touching C5 (reflection / symmetrization)**
- 2604.00260 (Nguyen, Phan, Kalagnanam, "Learning to Shuffle: Block Reshuffling and Reversal Schemes"): "paired reversal symmetrizes the epoch map and cancels the leading order-dependent second-order term, reducing order sensitivity from quadratic to cubic in the step size". This reverses **order** for SGD, not noise about ḡ. ICLR 2027 submission etTfKprStE, withdrawn. — [arXiv](https://arxiv.org/abs/2604.00260)
- No arXiv hit for "temporal antithesis", "reflected minibatch", "superbatch" (in the optimizer sense) or "antithetic SGD".

### Inferences
- The arXiv record contains no direct scoop for C1–C5. The densest adjacent cluster (2026) is "noise smoothing of sign/polar maps", which is Gaussian or symmetric, plus "optimizer memory × data order", which is order-based.
- The thin results for "Lion SDE" (the queries only matched "Lions" in McKean–Vlasov math papers) suggest no Lion SDE paper exists. That is an opening for C1, though it is also an absence-of-evidence argument.

### Gaps
- The arXiv API phrase search is literal. Papers using unusual vocabulary (for example "sampling asymmetry" or "median drift") could be missed. I did not run Google Scholar or Semantic Scholar sweeps.

---

## Q3. OpenReview sweep (ICLR 2027 submissions; NeurIPS 2026 / ICML 2026)

### Takeaway
I ran 47 terms against the ICLR.cc/2027/Conference group (640 unique forums) and 28 terms against the NeurIPS 2026 and ICML 2026 groups (686 forums). No ICLR 2027 submission claims C1, C2 or C4. Three ICLR 2027 submissions and one ICML 2026 paper are close enough to cite and to watch.
- **QMYme05gF5, "Anticorrelating Minibatch Noise Accelerates Adam"**: the closest to C5's reflection operator.
- **oHxq8g8Wy1 (ICML 2026), "The benefits of full data shuffle… k-wise independence…"**: the SGD-side foil for C4.
- **FK21WImMbT and oFobMG1OKo**: noise or batch counts change what Muon or SignSGD learn, under symmetric or covariance assumptions.

### Cited Findings
**ICLR 2027 submissions (abstract only unless an arXiv twin is noted)**
- **QMYme05gF5, "Anticorrelating Minibatch Noise Accelerates Adam".**
  - Abstract: "We introduce temporal antithesis, which makes consecutive residuals anticorrelated while preserving the minibatch one-step gradient's mean and covariance… Because exact antithesis requires the full-dataset gradient, we propose superbatch constructions… We further observe the same early acceleration… beyond Adam with SGD and Muon."
  - This is very likely the reflection ξ → −ξ about ḡ, applied **temporally** to accelerate training rather than as an odd-moment diagnostic. It does not mention odd moments, implicit bias or the final solution.
  - **Highest scoop risk for C5's construction, and a direct foil for C2's "reflected samplers".**
  - [OpenReview](https://openreview.net/forum?id=QMYme05gF5)
- **Yw9XeOvdCC, "Same-Sample Coupling Makes Adam Less Sensitive to Data Order".**
  - Measures "training-order dispersion". Decoupling Adam's m and v inputs raises order variance 2.4–3.4×. "A first-order covariance analysis" is "accurate when gradient fluctuations are small"; Pythia lies outside that regime.
  - Order, not composition. Indirect evidence that second-order analyses miss real Adam behaviour.
  - [OpenReview](https://openreview.net/forum?id=Yw9XeOvdCC)
- **jAdZT9Oi6d, "Finite-Horizon Input–Output Dynamics of Minibatch Perturbations in AdamW"** (arXiv twin 2608.19762): a linearized response operator for single-update perturbations. — [OpenReview](https://openreview.net/forum?id=jAdZT9Oi6d)
- **LtIqPtdjgv, "When Muon Becomes Gradient Descent: Finite-Time Flows and Noise Smoothing Near the Optimum".** "The correct continuous model is an Itô SDE whose drift is the noise-smoothed polar map Ψ(W) = E[msign(∇F(W) + ξ)] … For Gaussian noise …". This is a general-law drift instantiated as Gaussian, the same pattern as (f). — [OpenReview](https://openreview.net/forum?id=LtIqPtdjgv)
- **FK21WImMbT, "From Parallel to Sequential: Small-Batch Noise Restores Simplicity Bias of Muon"** (arXiv twin 2610.16868, full text read). Noise changes Muon's learned solution path at O(1); assumes symmetric noise. — [OpenReview](https://openreview.net/forum?id=FK21WImMbT)
- **oFobMG1OKo, "When and How Does Muon Precondition?"** (arXiv twin 2610.31728, full text skimmed). Multinomial batch task counts; covariance closure. — [OpenReview](https://openreview.net/forum?id=oFobMG1OKo)
- **0wbtTu8UOg, "Stability and Generalization of Noisy signSGD: From Sign Discontinuity to Gaussian Smoothing"** (withdrawn): Gaussian-smoothed sign for generalization bounds. — [OpenReview](https://openreview.net/forum?id=0wbtTu8UOg)
- **etTfKprStE, "Learning to Shuffle"** (withdrawn; arXiv 2604.00260): paired order reversal for SGD. — [OpenReview](https://openreview.net/forum?id=etTfKprStE)
- **rhBuYmIB3u, "Convergence of Muon under Random Reshuffling"**: "the proof tracks the momentum buffer before orthogonalization, where sampling noise cancels over each pass". Convergence only. — [OpenReview](https://openreview.net/forum?id=rhBuYmIB3u)
- Other sign/Muon ICLR 2027 submissions found, with no overlap with C1–C5:
  - SaFnheCUjW (SignGD under heavy-tailed class imbalance; arXiv 2512.00763);
  - XAq1JoPU2D (cross-entropy gap for sign descent);
  - jP49Vd751N (relativistic sign optimizers);
  - x69B4FgAMi (MultiNormStep);
  - Z7Lh1u62F7 ("Illusion of Speed", Muon spectral flattening with asymmetric label corruption);
  - e0JZEibtrY (Muon loses simplicity bias);
  - bIagCbDBwu (steepest descent on nonseparable multiclass data).
  - [OpenReview SaFnheCUjW](https://openreview.net/forum?id=SaFnheCUjW); [OpenReview Z7Lh1u62F7](https://openreview.net/forum?id=Z7Lh1u62F7); [OpenReview e0JZEibtrY](https://openreview.net/forum?id=e0JZEibtrY)

**NeurIPS 2026 / ICML 2026 (accepted)**
- **oHxq8g8Wy1 (ICML 2026), "The benefits of full data shuffle, now with optimal I/O cost: k-wise independence and matrix transposition to the rescue"** (Afshani, Chowdhury, Goswami, Schou, Silvestri, Tognon). Abstract only; no arXiv version found.
  - "we show that the shuffling algorithm can generate 2-wise independent permutations… extend to k-wise independence with a small error… These results allow us to reach the same expected theoretical convergence as RandomShuffle while achieving optimal linear I/O cost."
  - This is the practice C4 targets. The paper argues that low-order (2-wise / k-wise) independence suffices for **SGD**, and it does not treat sign-type optimizers.
  - [OpenReview](https://openreview.net/forum?id=oHxq8g8Wy1)
- Venue confirmations: Denoise First (NeurIPS 2026, 4ZeLyC7o3w); Tao–Yu–Zhang (NeurIPS 2026, Up1I1hhYE6); FSL SignSGD (NeurIPS 2026, g7xKEe1njs); Li–Tang–Zou (ICML 2026, OT9cxeWbEO); Roulet–Agarwala (ICML 2026, YB6U1yWcGy); Compagnoni et al. (L0, L1) (ICML 2026, Pmsc4yytlf). — [OpenReview 4ZeLyC7o3w](https://openreview.net/forum?id=4ZeLyC7o3w); [OpenReview OT9cxeWbEO](https://openreview.net/forum?id=OT9cxeWbEO)
- Other 2026 accepted papers seen, not overlapping:
  - "Phases of Muon: When Muon Eclipses SignSGD" (NeurIPS 2026; B_eff = B(1 + β)/(1 − β) sensitivity in high-dimensional least squares);
  - "Free Heavy-Tailed Lunch for Muon" (NeurIPS 2026);
  - "The Implicit Bias of Adam and Muon on Smooth Homogeneous Neural Networks" (ICML 2026);
  - "Minibatch selection … Partition Matroid Constrained Gradient Matching" (ICML 2026; composition chosen for gradient matching, not optimizer nonlinearity).
  - [OpenReview iXZjCLrCHW](https://openreview.net/forum?id=iXZjCLrCHW); [OpenReview Rl7YAiRT04](https://openreview.net/forum?id=Rl7YAiRT04)

### Inferences
- **QMYme05gF5 is the item to read in full as soon as the PDF is reachable.** If its exact antithesis is G_{t+1} = 2ḡ − G_t, then:
  - (i) C5's operator is already in an ICLR 2027 submission, and C5 must be positioned as a *diagnostic of odd-moment dependence of the final solution*, not as a new operator;
  - (ii) their own experiments alternate the sign of the noise skewness every step, which C1 predicts matters for Adam, Muon and Lion. That gives a natural "our theory explains part of their effect" hook, and a risk that they add a skewness section in revision.
- oHxq8g8Wy1 strengthens the motivation for C4. A peer-reviewed ICML 2026 paper is promoting 2-wise / k-wise permutations because they preserve SGD's guarantees, which is exactly the assumption C4 says fails for sign descent.
- None of the ICLR 2027 submissions holds exposure and pairwise co-occurrence fixed while varying higher-order co-occurrence.

### Gaps
- Submissions are still under review; withdrawals and revisions can change content. Full texts of QMYme05gF5, Yw9XeOvdCC, LtIqPtdjgv and oHxq8g8Wy1 were not read (challenge-blocked).
- OpenReview full-text search ranks loosely (counts like 3790 or 5985 reflect term-OR matching). I inspected the top 25 per term only.

---

## Q4. Final verdict per claim

### Takeaway
- **C1:** partially anticipated (general-law drift known; the odd-moment statement and SGD contrast not made; asymmetric noise flagged as future work by one group).
- **C2:** novel.
- **C3:** partially anticipated qualitatively; the quantitative odd-moment suppression law is novel.
- **C4:** novel, with an ICML 2026 SGD-side foil.
- **C5:** the diagnostic is novel; the reflection *operator* is likely already in an ICLR 2027 submission (abstract-level evidence).

No claim is published or submitted in the form stated.

### Cited Findings
- **C1, PARTIALLY ANTICIPATED (no scoop of the precise claim).**
  - Already known: the SignSGD SDE drift is 1 − 2P(∇f_γ < 0), a function of the full marginal law. — [Compagnoni et al. ICLR 2025](https://arxiv.org/abs/2411.15958)
  - Already known: the noise law matters beyond variance for signSGD risk curves. — [Xiao et al.](https://arxiv.org/abs/2411.12135)
  - Already known: the median–mean gap affects sign SNR. — [Roulet & Agarwala ICML 2026](https://arxiv.org/abs/2510.00236)
  - Already known: higher moments are "non-negligible… that the Itô SDE cannot capture" when skewness is large. — [Malladi et al.](https://arxiv.org/abs/2205.10287)
  - Not done: every 2025–2026 instantiation assumes Gaussian, Student-t or coordinatewise-symmetric noise. — [2506.00181](https://arxiv.org/abs/2506.00181); [2610.16868](https://arxiv.org/abs/2610.16868); [2609.32861](https://arxiv.org/abs/2609.32861); [2611.16560](https://arxiv.org/abs/2611.16560)
  - Not done: Tao–Yu–Zhang's "skewed" noise is variance concentration only. — [2605.06615](https://arxiv.org/abs/2605.06615)
  - Not done: Adam SDEs take β2 → 1 (covariance only), and the fixed-β Adam expansion truncates at second order in noise. — [2411.15958](https://arxiv.org/abs/2411.15958); [2602.01642](https://arxiv.org/abs/2602.01642)
  - Explicitly open: "asymmetric noise distributions" are named as future work. — [2506.00181](https://arxiv.org/abs/2506.00181)
- **C2, NOVEL.**
  - Closest results vary batch size, batching scheme or momentum (Li–Tang–Zou; Baek et al.), order via fixed-clock memory (Sweeney), multinomial task counts under covariance closure (2610.31728), or order dispersion (Yw9XeOvdCC). — [2602.11557](https://arxiv.org/abs/2602.11557); [2510.26303](https://arxiv.org/abs/2510.26303); [2606.29554](https://arxiv.org/abs/2606.29554); [2610.31728](https://arxiv.org/abs/2610.31728); [OpenReview Yw9XeOvdCC](https://openreview.net/forum?id=Yw9XeOvdCC)
  - No paper fixes exposure and pairwise co-occurrence and varies higher-order co-occurrence. None compares exact reflected samplers.
- **C3, PARTIALLY ANTICIPATED (qualitative ordering known; the moment law is new).**
  - Pre-polar momentum is provably better, with a variance-only (2T − 1)^{-1/4} rate. — [Denoise First](https://arxiv.org/abs/2606.03899)
  - Under Gaussian noise, momentum suppresses higher Hermite components (decorrelation β^{ℓ|h|}) of the residual covariance. — [Xie](https://arxiv.org/abs/2609.32861)
  - Placing the sign after averaging is empirically best (SNR argument). — [Roulet & Agarwala](https://arxiv.org/abs/2510.00236)
  - β → 1 restores the full-batch bias, with a (1 − β)(N/b)(N/b − 1) misalignment bound or b = Ω(n((1 − β)R/γ)^{1/3}). — [Baek et al.](https://arxiv.org/abs/2510.26303); [Li–Tang–Zou](https://arxiv.org/abs/2602.11557)
  - None states how the buffer's standardized odd cumulants shrink, or the resulting drift-bias law.
- **C4, NOVEL.**
  - No ML paper links bounded independence and halfspace fooling (DGJSV) to optimizers.
  - The ICML 2026 paper oHxq8g8Wy1 uses 2-wise / k-wise independent permutations and claims SGD convergence matches RandomShuffle (abstract only). That is the natural foil; it says nothing about sign descent. — [OpenReview oHxq8g8Wy1](https://openreview.net/forum?id=oHxq8g8Wy1)
- **C5, DIAGNOSTIC NOVEL; OPERATOR LIKELY ANTICIPATED (abstract evidence).**
  - "Temporal antithesis… preserving the minibatch one-step gradient's mean and covariance… exact antithesis requires the full-dataset gradient" (ICLR 2027 submission QMYme05gF5) is used for acceleration, not for odd-moment attribution. — [OpenReview QMYme05gF5](https://openreview.net/forum?id=QMYme05gF5)
  - Order reversal ("paired reversal") exists for SGD. — [2604.00260](https://arxiv.org/abs/2604.00260)

### Inferences
- **Overall scoop risk is moderate for C1 and C3, low for C2 and C4, and moderate to high for C5's operator.** The most likely groups to close the C1 gap soon:
  - the Compagnoni / Orvieto / Lucchi / Islamov collaboration, which has already flagged asymmetric noise;
  - Jacobs & Burkholz (CISPA), who are one Taylor term away;
  - Xie (UCI), whose Gaussian Hermite framework extends naturally to Edgeworth / non-Gaussian corrections;
  - the authors of QMYme05gF5, who already reflect noise about ḡ.
- **Positioning advice that follows from the evidence:**
  1. Lead with C2 and C4. They are the cleanest novelty, and C1 supplies the mechanism.
  2. Explicitly contrast with Sweeney (memory and order, O(η), vanishes under clock matching) and with Li–Tang–Zou and Baek (batch size and β).
  3. Present C5 as "reflection as an attribution diagnostic for odd moments of the final solution", citing QMYme05gF5 as a concurrent use of the operator for speed.
  4. Handle the discrete-sampling issue (f's density assumption fails for exact finite-dataset samplers) head-on, because C2's exact-sampler claims depend on it.

### Gaps
- Final confirmation for C5 requires reading QMYme05gF5's full text (blocked) to see whether the antithetic partner is exactly 2ḡ − G_t and whether any odd-moment discussion appears.
- For C4 I could not read oHxq8g8Wy1's theorems, for example whether "same expected convergence" is stated for constant-step SGD to all orders or only at the rate level.
- I did not check closed venues outside arXiv and OpenReview (JMLR, TMLR, COLT 2026 proceedings). A COLT or TMLR paper on asymmetric-noise sign SDEs would not appear in these sweeps.

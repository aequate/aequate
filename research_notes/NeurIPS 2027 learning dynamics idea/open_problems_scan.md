# Open Problems in Learning Dynamics / Optimization for Deep Learning (late 2026) — candidate anchors for a small-scale NeurIPS 2027 paper

Scan date: 2026-11-26. Scope: 2024–2026 work on optimizer-dependent solutions, LR schedules, HP transfer, EoS/central flows, grokking, plasticity, feature-learning order, memorization, TDA, interpretability-relevant training dynamics.

**Method caveat (read first):** arxiv.org, export.arxiv.org and alphaxiv.org did not resolve in this session (DNS blocked), and the shared web-search budget ran out after ~45 searches. So almost every finding below comes from search-engine summaries of abstracts, HTML excerpts, and venue pages, not full-text reads. Where the "stated limitation" is given, it is a paraphrase from those excerpts unless marked as a quote. Numeric results should be checked against the PDFs before you rely on them in a paper. Scores in the ranking are my own subjective judgments.

---

## Q0. Overall ranking: which directions have large, defensible gaps that suit small-scale experiments plus theory?

### Takeaway
Optimizer-dependent learned solutions are still the strongest anchor. By late 2026 there are many toy-model results on how Adam, Muon and SGD differ, and they contradict each other. Nobody has a theory that predicts which rule or feature an optimizer will pick on ambiguous data, and nobody has tested such a theory on transformers on the canonical ambiguous-generalization tasks. The Muon-specific EoS, grokking and HP-transfer topics became very crowded in 2026, so they carry high scoop risk.

### Cited Findings
- 2026 position paper (ICML 2026): a science of AI "must move beyond post hoc fixes and study the training dynamics that produce model behavior". It names concrete open problems in mech interp, fairness, memorization and simplicity bias. Biderman, Khan, Mireshghallah, Arnett, Barez, Saphra — [PMLR v306](https://proceedings.mlr.press/v306/biderman26a.html); [ICML oral](https://icml.cc/virtual/2026/oral/71043). An author's social thread frames progress as being able to "predict outcomes from early training signals" and then "intervene to correct trajectories" (aggregator report of the thread, not the paper text).
- HiLD 2026 (ICML 2026, "the Science of Scaling") lists these topics: the effect of optimizers, hyperparameters and batch size on scaling exponents; feature learning in scaling regimes; high-dimensional limits of SGD; mean-field limits; Hessian spectra and edge of stability — [HiLD site](https://sites.google.com/view/hidimlearning); [ICML workshop page](https://icml.cc/virtual/2026/workshop/54077).
- At a fixed, well-tuned AdamW baseline, matrix-based optimizers (Muon, SOAP) give about 1.4x speedup at 0.1B params, falling to about 1.1x at 1.2B. Loss curves of different optimizers "may cross multiple times" during LR decay, so intermediate checkpoints mislead — Wen, Hall, Ma, Liang, ICLR 2026 [poster](https://iclr.cc/virtual/2026/poster/10011758); [arXiv 2509.02046](https://arxiv.org/abs/2509.02046).
- A follow-up attributes the shrinking speedups to constant decoupled weight decay and reports a 20–30% token-equivalent speedup for "Muon Hyperball" up to 1.2B — [arXiv 2606.16899](https://arxiv.org/pdf/2606.16899).

### Inferences
- Since Muon's speed advantage over AdamW shrinks at scale ([2509.02046](https://arxiv.org/abs/2509.02046)), the more durable scientific question is *what* each optimizer learns, not how fast. Small-scale controlled studies of what gets learned are cheap and scale-appropriate. That suits a single 6GB GPU.
- Ranking. Score = impact × novelty × feasibility ÷ scoop risk, each scored 1–5. Feasibility means at ≤150M params on an RTX 4050 plus some cloud. These are subjective judgments.

| Rank | Candidate | I | N | F | Scoop | Score |
|---|---|---|---|---|---|---|
| 1 | C1 Theory of which rule an optimizer selects on ambiguous data (norm geometry → rule) | 5 | 4 | 5 | 3 | 33 |
| 2 | C2 Schedule × optimizer: does the decay phase change *what* is learned (implicit-bias switching)? | 4 | 4 | 5 | 2.5 | 32 |
| 3 | C3 Optimizer control of in-context-learning / induction-head emergence and transience | 4 | 4 | 5 | 2.5 | 32 |
| 4 | C4 Order of feature acquisition under sign/Adam/Muon (saddle-to-saddle beyond GD) | 4 | 4 | 5 | 3 | 27 |
| 5 | C5 Optimizer-dependent knowledge capacity (bits/param) and verbatim memorization | 4 | 4 | 4 | 2.5 | 26 |
| 6 | C6 Optimizer-induced privileged basis → SAE features / circuits / outliers at matched loss | 4 | 4 | 4 | 3 | 21 |
| 7 | C7 Plasticity under spectral optimizers (rank preservation vs NS error) | 3 | 3 | 5 | 3 | 15 |
| 8 | C8 Decisive test between LR-decay theories (river-valley vs noise/EMA), Adam vs Muon | 4 | 3 | 4 | 4 | 12 |
| 9 | C9 Predictive theory of massive-activation birth as a function of optimizer/ε/β2/WD | 3.5 | 3 | 4 | 3.5 | 12 |
| 10 | C10 Optimizer "basin identity" and pretrain/finetune optimizer mismatch | 3 | 3 | 4 | 3 | 12 |
| 11 | C11 Optimizer-aware (Muon-aware) training-data attribution | 3 | 3 | 4 | 3.5 | 10 |
| 12 | C12 Central flows for Muon / sign methods with momentum | 3.5 | 2.5 | 4 | 4.5 | 8 |
| 13 | C13 Mechanism of Muon's grokking speedup and post-grok collapse | 3 | 2 | 5 | 4.5 | 7 |
| 14 | C14 Weight-decay / batch-size transfer for Muon (beyond LR μP) | 4 | 3 | 2 | 5 | 5 |

- C1–C4 fit together into one paper: "the optimizer's geometry and the LR schedule determine which solution is selected, when it emerges, and in what order".

### Gaps
- Because of the blocked fetches, I could not confirm the exact limitation and future-work text for most 2026 papers. Venue acceptance is confirmed only where a venue page appeared (neurips.cc / iclr.cc / icml.cc / PMLR).
- I could not search OpenReview for ICLR 2027 submissions (deadline around late Sept/Oct 2026). Some gaps below may already be addressed in anonymous ICLR 2027 submissions. Check OpenReview before committing.

---

## C1. Can we predict which rule (hierarchical vs linear, shortcut vs core, which circuit) an optimizer selects from ambiguous data, from its norm geometry?

### Takeaway
Open question: given data consistent with two or more rules, can the steepest-descent geometry of the optimizer predict which rule it adopts, and does that prediction hold in transformers on hierarchical-generalization tasks? Geometries: ℓ2 for SGD, ℓ∞/sign for Adam, spectral for Muon. As of late 2026, results on which optimizer is more shortcut-prone contradict each other across toy settings. No one has varied the optimizer on the canonical ambiguous-syntax tasks.

### Cited Findings
- **Muon gives up GD's simplicity bias.** Theory on simplified Muon in deep linear nets and linear attention: Muon "gains speed by avoiding saddle points, at the expense of the simplicity bias of gradient descent". It "learns heads all together, rather than one-by-one". Experiments: Muon "struggles to uncover common underlying structure across tasks", "may be prone to fitting spurious features", and SGD can beat Muon as spurious-feature intensity grows. Authors' framing: "faster optimization is rarely a free lunch". Dragutinović, Yedi Zhang, Ranganath (NYU/UCL), SciForDL workshop 2026 — [arXiv 2603.00742](https://arxiv.org/html/2603.00742). *Left open:* theory only for simplified Muon on linear models; no transformer or language task; no predictive account of *which* rule.
- **Adam is *less* simplicity-biased than SGD.** For two-layer ReLU nets on Gaussian binary classification (population-gradient analysis), GD gives a linear boundary with a suboptimal margin. Adam learns richer features and a nonlinear boundary closer to Bayes-optimal, and does better on spurious-correlation datasets. Authors caution they "are not claiming Adam is always better". Vasudeva, Lee, Sharan, Soltanolkotabi, NeurIPS 2025 — [poster](https://neurips.cc/virtual/2025/poster/117522); [PDF](https://papers.neurips.cc/paper_files/paper/2025/file/ec9b2a6ad5444caeff75efaa6176b3e4-Paper-Conference.pdf). *Left open:* Gaussian data, two-layer nets, no Muon.
- **Muon features are *more* robust and transferable.** Ruan, F. Zhang, S. Wang, S. Zhang report this across CNNs, ViTs and causal transformers, linking it to larger logit margins and higher effective rank (proved in a multi-component classification model). Preprint, June 2026 — [arXiv 2606.09658](https://arxiv.org/html/2606.09658v1). This conflicts in tone with 2603.00742's claim that Muon is spurious-prone.
- **Optimizer-dependent rule acquisition in shallow MLPs.** On synthetic tasks with controlled interaction order and nuisance inputs, all of SGD, Adam and Muon reach 100% peak test accuracy at order 2. At order 3, peak accuracy is SGD 96.25%, Adam 50.87%, Muon 76.82%. Gongyue Zhang & Honghai Liu, preprint Oct 2026 — [arXiv 2610.00403](https://arxiv.org/html/2610.00403). A companion SSRN paper finds that changing bias alone erases Adam's 26.82-point advantage over SGDM in one encoding pair — [SSRN](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7702338). *Left open:* single-hidden-layer MLPs only.
- **Learning rule changes circuit size, not the algorithm.** On modular addition, every learning rule that groks learns the same Fourier algorithm, but circuit concentration differs. Distributed circuits are more robust to neuron deletion; concentrated ones prune further and adapt about 2x faster. Sager, Grewe, Vilimelis Aceituno, Stadelmann, Nov 2026 — [arXiv 2611.19477](https://arxiv.org/abs/2611.19477). *Left open:* a task with genuinely competing algorithms, where the optimizer could change the rule itself.
- **Hierarchical generalization with ambiguous data.** Transformers trained on ambiguous data learn multiple rules, encoded as subnetworks that "continue to co-exist throughout training". The *training objective* determines hierarchical generalization. Experiments use Adam. Ahuja et al., TACL 2025 — [TACL](https://direct.mit.edu/tacl/article/doi/10.1162/tacl_a_00733/127877); [arXiv 2404.16367](https://arxiv.org/html/2404.16367v1). A data-centric follow-up finds that ambiguous right-branching-dominated data prevents learning the hierarchical rule — [Qin et al., arXiv 2412.04619](https://arxiv.org/html/2412.04619v3). Structural grokking shows an inverted-U in depth — [Murty et al., ACL 2023](https://aclanthology.org/2023.acl-short.38). My search found no 2025–2026 follow-up that varies the optimizer on these tasks.
- **Theory hooks for norm geometry.** Muon is biased toward margin maximization under a norm built from layer spectral norms; Adam is biased toward the ℓ∞ margin. Gronich & Vardi, Feb 2026 — [arXiv 2602.16340](https://arxiv.org/html/2602.16340). Adam's ℓ∞-margin result on separable linear data — [Zhang et al. 2406.10650](https://arxiv.org/pdf/2406.10650). Muon with decoupled WD implicitly solves a spectral-norm-constrained problem — [Chen, Li, Liu, NeurIPS 2025](https://neurips.cc/virtual/2025/124312).
- Initialization scale decides whether transformers fit composite functions by inference or memorization — [Zhang et al. 2405.05409](https://arxiv.org/html/2405.05409v5); [complexity control 2501.08537](https://ar5iv.labs.arxiv.org/html/2501.08537). Initialization is a known lever, so the optimizer is a natural next lever.

### Inferences
- **Why now:** Muon is now a default in production LLMs (Kimi/Moonshot, Essential AI). If it changes which rule is learned, that matters for reasoning and robustness. The field has at least four conflicting toy-model claims (2603.00742, 2505.24022, 2606.09658, 2610.00403) and no unifying predictive theory. A paper that reconciles them with one principle ("each optimizer picks the rule cheapest in its dual norm") would be high-impact.
- **Active groups (scoop risk medium):** Ranganath (NYU) with Yedi Zhang (UCL/Saxe line); Soltanolkotabi (USC); the Shuche Wang / Fengzhuo Zhang collaboration; Vardi (implicit-bias theory); Saphra / Alvarez-Melis line (hierarchical generalization data dependence); Grewe / Stadelmann. None has published optimizer × hierarchical-syntax, as far as I could find.
- **Smallest decisive experiment:**
  1. **Two-rule synthetic with computable norm costs.** Build a task where rule A has a low ℓ∞-cost implementation (dense, sign-like) and rule B a low spectral/nuclear-cost one (low-rank). Train 2–4-layer transformers or MLPs (<5M params) with SGD-m, Adam (vary ε), Signum/Lion, Muon and SOAP over ≥10 seeds. Report the fraction adopting each rule at matched train loss.
  2. **Causal rotation test:** apply a random orthogonal rotation to the input basis. Adam is rotation-sensitive ([Xie et al. 2410.19964](https://arxiv.org/html/2410.19964v2)); Muon and SGD are rotation-equivariant. Theory predicts Adam's chosen rule flips while SGD's and Muon's do not. That is cheap and decisive.
  3. **Transfer test:** run McCoy-style question formation and tense reinflection (the Murty/Ahuja setups, ~10–30M-param transformers) across optimizers with LR/WD sweeps. Measure hierarchical-generalization accuracy over long training (structural-grokking curves). All of this fits on a 6GB GPU; each run is minutes to a few hours.

### Gaps
- I could not check whether Murty/Ahuja-style setups have been rerun with Muon in an ICLR 2027 submission.
- I could not verify the full-text theorem conditions of 2602.16340 (smoothness and homogeneity assumptions) or the Shuche Wang/Fengzhuo Zhang group's affiliations.
- I found no direct Muon-vs-Adam result on Waterbirds or Colored-MNIST-style spurious benchmarks. My last search on this was blocked by the budget, so that gap is unconfirmed.

---

## C2. Does the LR schedule (especially the WSD decay phase) change *which* solution an adaptive optimizer converges to, and not just its loss?

### Takeaway
Open question: in transformers, does annealing switch Adam's or Muon's implicit bias, and so change the learned rule, feature geometry or downstream adaptability? New theory (Nov 2026) shows Adam's margin bias depends on the schedule, but only for homogeneous or separable models. Nobody has measured the switch in transformers.

### Cited Findings
- "Watch Your Step: Adam's Margin Maximization Bias Depends on the Learning Rate Schedule" — Nov 2026 preprint, title-level claim that the bias depends on the schedule. It also argues that conclusions transferred from sign descent to Adam need justification for the regime at hand — [arXiv 2611.01929](https://arxiv.org/pdf/2611.01929).
- Removing Adam's ε gives max-norm (ℓ∞)-margin maximization, whereas ε>0 "ultimately leads to Euclidean-margin maximization", and the paper studies how the schedule drives this evolution — ["On the Two Faces of Adam", arXiv 2609.33904](https://arxiv.org/pdf/2609.33904).
- Adam without ε has an ℓ∞-margin bias "under a decaying learning rate regime"; Muon has a spectral-norm margin bias — [Gronich & Vardi 2602.16340](https://arxiv.org/html/2602.16340v1).
- Decay-based schedules lead to sharper minima, and pretraining without decay (WSO) "preserves flatter minima that support adaptability", which improves SFT — [Yano et al., ICLR 2026, arXiv 2603.16127](https://arxiv.org/html/2603.16127v1).
- For Muon, without momentum it moves fast along the river early but "can converge much more slowly near the river bottom than gradient descent" because orthogonalization discards residual scale. The authors suggest switching to GD-like refinement in the final phase — [Shen et al., NeurIPS 2026, arXiv 2606.21514](https://neurips.cc/virtual/2026/poster/155813).
- Optimizer loss curves cross multiple times during decay — [Wen et al. 2509.02046](https://arxiv.org/abs/2509.02046).

### Inferences
- **Why now:** WSD is the default schedule for LLM pretraining, and "anneal-then-SFT" practices depend on what the decay does to representations. Theory has just shown that schedule and ε set the implicit bias (Sept–Nov 2026), so the experimental test in deep transformers is unclaimed but will be an obvious next step for those authors. That makes it time-sensitive.
- **Mechanistic prediction (mine):** in the decay phase, Adam's step sizes shrink until ε is comparable to √v. Adam then behaves more like preconditioned SGD, so its bias should drift from ℓ∞ toward ℓ2. Muon's update stays norm-normalized regardless of LR, so its bias should *not* switch. This is testable on the C1 two-rule tasks.
- **Smallest decisive experiment:** on the C1 synthetic and question-formation tasks, compare constant LR, cosine, and WSD with decay starting at several points, crossed with Adam ε ∈ {1e-8, 1e-6, 1e-4} and Muon. Measure rule adoption and a margin-geometry metric (normalized ℓ2, ℓ∞ and spectral margins) before and after decay. Scoop risk: the 2611.01929 and 2609.33904 authors (identities not confirmed in my searches).
- C2 is best packaged as a section of the C1 paper ("geometry *and* schedule select the rule").

### Gaps
- Authors and full theorems of 2611.01929 and 2609.33904 were not visible in search results.

---

## C3. Does the optimizer control when, whether, and for how long in-context learning (induction heads) emerges?

### Takeaway
Open question: do Muon and SOAP change the timing, abruptness and transience of induction-head and ICL emergence relative to Adam, given that Muon removes stage-wise head learning and accelerates associative-memory (in-weights) learning? A dedicated search found no study connecting Muon to induction-head formation.

### Cited Findings
- Induction-head emergence time follows a bound quadratic in context length, derived under gradient flow (no optimizer specificity) — [arXiv 2511.01033](https://arxiv.org/pdf/2511.01033).
- Data properties shift the ICL phase-change timing, and multiple induction heads form and contribute additively — [Singh et al. 2404.07129](https://arxiv.org/pdf/2404.07129).
- For a two-layer attention-only transformer on in-context associative recall, a conservation law ties the layers together. Initialization sets the time to circuit emergence, with saddle-to-saddle dynamics in the vanishing-init limit — [NeurIPS 2026 poster](https://neurips.cc/virtual/2026/poster/150555).
- Muon "learns heads all together, rather than one-by-one" — [2603.00742](https://arxiv.org/html/2603.00742).
- Muon's advantage is localized to associative-memory components (V/O attention weights and FFNs). It learns tail classes in a balanced way regardless of embeddings, whereas Adam's errors depend on embedding structure — [Wang et al., ICLR 2026, arXiv 2509.26030](https://iclr.cc/virtual/2026/poster/10006936).
- Search result: "I found no sources that study Muon specifically in relation to induction heads" (single targeted search; [ICL & induction heads search context](https://arxiv.org/pdf/2209.11895)).

### Inferences
- **Why now:** ICL emergence is the canonical "emergence" phenomenon. If the optimizer can remove or shift the plateau, that directly addresses the Biderman et al. call to "predict outcomes from early training signals" ([PMLR](https://proceedings.mlr.press/v306/biderman26a.html)). It is also fully small-scale: attention-only 2-layer models with fewer than 5M params.
- **Hypotheses:** (a) Muon shortens or removes the ICL plateau because it does not learn stage-wise. (b) Muon's faster in-weights associative memorization speeds ICL *transience*, i.e. in-weights learning overtaking ICL, on bursty data.
- **Smallest decisive experiment:** 2-layer attention-only and small full transformers on (i) synthetic induction / associative recall and (ii) bursty Omniglot-style ICL-vs-IWL sequences. Use Adam, AdamW, SGD-m, Muon (hidden matrices) and SOAP with LR sweeps and ≥5 seeds. Measure plateau length, prefix-matching and copying scores, and the ICL→IWL handover time. Optionally derive the Muon analogue of the conservation law in the NeurIPS 2026 associative-recall paper.
- **Scoop risk:** medium-low. Saxe/Gatsby, Singh/Chan lines and the associative-recall-theory authors are nearby but have not published an optimizer comparison that I could find.

### Gaps
- The "transient ICL" literature (Singh et al. 2023, "Strategy coopetition" 2025) is relevant but was not verified in this session, because searches ran out.
- Absence of a Muon/induction-head paper rests on one search, so confidence is moderate.

---

## C4. Does the optimizer change the *order* in which features or skills are acquired (saddle-to-saddle dynamics beyond gradient descent)?

### Takeaway
Open question: is there an Alternating-Gradient-Flow-style theory for sign/Adam and spectral/Muon that predicts the *sequence* in which features (Fourier frequencies, principal components, sparse-parity bits) are learned, as opposed to only how fast saddles are escaped? Existing theory covers GD ordering, and sign-descent *escape speed* only.

### Cited Findings
- AGF alternates plateau and drop steps and converges to gradient flow for diagonal linear networks as init vanishes. It unifies linear-transformer analyses (features = principal components) and predicts the order of Fourier-feature emergence in modular arithmetic — [Kunin et al., arXiv 2506.06489](https://arxiv.org/html/2506.06489v4).
- Zhang, Saxe, Latham argue saddle-to-saddle dynamics give a universal stage-like simplicity bias across fully-connected, convolutional and attention networks, under GD — [arXiv 2512.20607](https://arxiv.org/pdf/2512.20607).
- Steeper descent (closer to sign descent) escapes saddles faster and supports feature learning at small LR in deep diagonal reparameterizations. Decoupled WD stabilizes feature learning via new balance equations — [Jacobs, Zhou, Burkholz, ICLR 2026](https://iclr.cc/virtual/2026/poster/10008875). Search conclusion: "I did not find a source that states how sign descent changes the sequence of feature emergence."
- Muon avoids saddles and learns all components at equal rate — [2603.00742](https://arxiv.org/html/2603.00742). "Equal-rate updates recover exactly low-rank targets but lose their edge as the spectral tail grows" — [Singh, arXiv 2608.05136](https://huggingface.co/papers/2608.05136).
- SAM produces a distinct "minor first, major last" stagewise ordering, not a small-init effect — [arXiv 2603.08290](https://arxiv.org/pdf/2603.08290).

### Inferences
- **Why now:** curriculum and emergence predictions ("which skill appears first") are a stated goal of the learning-dynamics agenda. AGF made GD ordering predictive in 2025, and extending it to the optimizers actually used in practice is the obvious gap.
- **Prediction (mine):** under ℓ∞/sign geometry, ordering should depend on the coordinate-sparsity or alignment of each feature's gradient, not only its singular value, so it becomes basis-dependent. Under spectral geometry, ordering collapses to near-simultaneous for matrix-shaped features. Both are testable.
- **Smallest decisive experiment:** modular addition (Fourier frequency order), k-sparse parity, matrix sensing with a power-law spectrum, and in-context linear regression with linear transformers. Derive AGF-like predictions for sign descent and orthogonalized descent and compare predicted vs observed acquisition order for Adam, Signum, Muon and SGD. Models under 1M params; laptop-scale. Rotation of the input basis again serves as a causal check for Adam.
- **Scoop risk:** medium. Kunin/Ganguli line, Saxe/Gatsby, Burkholz (CISPA), and Ranganath/Yedi Zhang could all extend to adaptive optimizers.

### Gaps
- Could not read the full text of Jacobs et al. to confirm it has no ordering result.

---

## C5. Does the optimizer change knowledge capacity (bits/parameter) and verbatim memorization of rare data?

### Takeaway
Open question: under Muon or SOAP vs AdamW, how many bits of factual knowledge per parameter does a transformer store, and does Muon's tail-favoring update raise verbatim memorization and extractability of rare sequences? Theory on toy associative memories suggests Muon has larger capacity. The canonical bits/param measurement has only been done with AdamW, and I found no direct Muon-vs-Adam test of verbatim or canary memorization.

### Cited Findings
- About 2 bits/param of knowledge at 1000 exposures (about 1 bit/param when undertrained at 100 exposures), measured with GPT-2 trained by AdamW on synthetic biographies — [Allen-Zhu & Li, Physics of LMs 3.3](https://huggingface.co/papers/2404.05405.md).
- In a linear associative-memory proxy for factual recall, Muon's storage capacity "significantly exceeds that of SGD, and even matches Newton's method", with a faster initial recovery rate. It is especially effective for heavy-tailed fact distributions. Juno Kim et al. (UC Berkeley), ICML 2026 — [arXiv 2603.26554](https://arxiv.org/pdf/2603.26554); [ICML](https://icml.cc/virtual/2026/72296). *Left open:* toy linear model only; no transformer bits/param measurement.
- Muon beats Adam on tail classes in heavy-tailed associative memory; theory in a one-layer model — [Wang et al., ICLR 2026](https://arxiv.org/pdf/2509.26030). Follow-up on Muon associative-memory scaling laws — [arXiv 2602.05725](https://arxiv.org/pdf/2602.05725).
- In finetuning, Muon reaches higher memorization accuracy on corrupted labels and starts memorizing them earlier, while doing worse on clean data than AdamW/SGD. The authors suggest "Muon may memorize rather than learn general patterns" — [Liu, Wang, Zhang, arXiv 2605.06654](https://arxiv.org/html/2605.06654).
- Muon has near-linear hard-rank scaling on rare-token (TAIL) representations (β=1.02) vs AdamW β=0.44, at matched perplexity — [Jha & Reagen (NYU), arXiv 2605.21803](https://arxiv.org/abs/2605.21803); [project page](https://optimizer-scaling-laws.github.io/).
- Verbatim memorization length falls as batch size grows, and memorization peaks about 25–100 steps after a sequence is seen, which the authors link to optimizer momentum — [Huang et al. 2407.17817](https://arxiv.org/pdf/2407.17817).
- Background: GD is slow on low-frequency classes while sign descent is not (heavy-tailed class imbalance) — [NeurIPS 2024 paper (Kunstner et al., with Bietti)](https://proceedings.neurips.cc/paper_files/paper/2024/file/350e718ff74062b4bac2c6ffd9e1ac66-Paper-Conference.pdf).

### Inferences
- **Why now:** Muon is entering production pretraining. If it raises per-parameter fact capacity, that is a headline "physics of LMs" result. If it raises extractable memorization, that has privacy and copyright implications. Both are measurable with small models, since capacity is a per-parameter quantity.
- **Smallest decisive experiment:** replicate the bioS capacity protocol with 1–30M-param GPT-2s under AdamW, Muon (hidden matrices; AdamW for embeddings/head), SOAP and Signum, at 100 and 1000 exposures. Report the capacity ratio (bits/param) and frequency-stratified recall. Add a canary-insertion exposure metric (inserted at a range of frequencies) to measure verbatim extractability. Rough compute, my own arithmetic (6·N·D at about 10–15 TFLOP/s on an RTX 4050): a 10M model on 5B tokens is about 7 GPU-hours. The 100-exposure regime is 10x cheaper.
- **Scoop risk:** medium. The Wang/Zhang group, Juno Kim's group and the Allen-Zhu line are adjacent, but the bits/param × optimizer measurement looks unclaimed.

### Gaps
- No search result confirms or refutes a Muon bits/param study inside ICLR 2027 submissions.

---

## C6. Does the optimizer create the privileged basis, and does it change SAE features, circuits and outliers at matched loss?

### Takeaway
Open question: at matched validation loss, do models trained with AdamW, Muon, SOAP or sign methods have different neuron-basis alignment, SAE dictionaries, circuit identity and activation outliers, and is the privileged basis *caused* by the optimizer's coordinate-wise normalization? The evidence is suggestive but mostly informal or confounded with architecture.

### Cited Findings
- Anthropic's privileged-basis note provisionally concluded that Adam's per-dimension normalizers are to blame — [Transformer Circuits 2023](https://transformer-circuits.pub/2023/privileged-basis/). An informal ~12M-param test found SGD-trained models have excess kurtosis near 0 vs above 100 for Adam (blog, not peer-reviewed) — [LessWrong](https://www.lesswrong.com/posts/yrhu6MeFddnGRSLtQ/adam-optimizer-causes-privileged-basis-in-transformer-lm).
- Outlier features arise from large diagonal adaptive LRs interacting with Pre-Norm — [He et al. 2405.19279](https://arxiv.org/pdf/2405.19279). OrthoAdam removes outlier activations without performance loss — [arXiv 2410.17174](https://arxiv.org/pdf/2410.17174).
- "Substituting Adam with Muon optimizer alone provides insufficient mitigation of activation outliers." Near-zero kurtosis requires Muon plus single-scale RMSNorm plus a learnable embedding projection — [Outlier-Safe Pre-Training, ACL 2025](https://aclanthology.org/2025.acl-long.618.pdf). Muon models have lower activation kurtosis than Adam models, but kurtosis is "a contributing but not exhaustive predictor" of quantization robustness — [arXiv 2601.09865](https://arxiv.org/html/2601.09865).
- Adam/RMSProp are not gauge-equivariant, whereas GD, "shared-scalar" Adam, Muon and Shampoo are. "Basis choice is therefore not a tuning detail but a decision about which interpolant the optimizer selects." Single-author preprint, Aug 2026 — [arXiv 2608.05136](https://huggingface.co/papers/2608.05136). Adam's performance worsens under input-wise, layer-wise and global rotations — [Xie et al. 2410.19964](https://arxiv.org/html/2410.19964v2).
- Matched loss does not mean matched representations: AdamW matches Dion/Muon in perplexity but has very different spectral geometry (hard–soft asymmetry 0.37 vs about 0.14) — [Jha & Reagen 2605.21803](https://arxiv.org/abs/2605.21803).
- An unreviewed small-scale repo reports cross-optimizer SAE feature agreement (0.599) roughly equal to the AdamW seed-to-seed ceiling (0.594), with Muon–Muon agreement higher (0.618) and established by step 500 — [muon-feature-study](https://github.com/maincodeMax/muon-feature-study). Search conclusion: "I found nothing on whether Muon versus Adam changes which circuits or features a model learns, beyond the repo above."
- Attention-head identity is unstable across seeds even with the same architecture and data — [arXiv 2602.16740](https://arxiv.org/html/2602.16740v1).

### Inferences
- **Why now:** interpretability methods (SAEs, neuron analysis, circuit discovery) implicitly assume Adam-trained models. If Muon models lack a privileged basis, neuron-level interpretability tools may transfer badly. This is a "the optimizer is a hidden confound in interp" result, with high relevance to the mech-interp community.
- **Smallest decisive experiment:** 20–60M GPT-2-style models on FineWeb-edu or TinyStories to matched val loss with AdamW, Muon, SOAP, Signum/Lion (and SGD-m if trainable), 3 seeds each. Metrics: per-layer kurtosis and max activation, SAE MSE-vs-L0 frontier at fixed dictionary size, cross-optimizer feature matching normalized by the seed-to-seed ceiling, and sparse-probing neuron alignment for known features. **Causal test:** run Adam in a randomly rotated parameterization (W = R·W′, Adam on W′). The privileged basis should rotate with R if the optimizer causes it. Muon should be invariant.
- **Scoop risk:** medium. The interp community can do this quickly; Jha & Reagen (NYU) and the OSP authors are adjacent.

### Gaps
- Could not verify the muon-feature-study methodology. Could not find a peer-reviewed Muon-vs-Adam SAE comparison.

---

## C7. Do spectral or orthogonalized optimizers prevent or worsen loss of plasticity?

### Takeaway
Open question: Muon's updates preserve rank, which should counter the rank collapse linked to plasticity loss. But approximate Newton–Schulz orthogonalization may inject anisotropy that erodes plasticity. Which effect dominates, and why? The 2026 evidence points both ways.

### Cited Findings
- Standard deep-learning methods gradually lose plasticity in continual learning until they learn no better than a shallow network — [Dohare et al., Nature 2024](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC11338828/).
- Newton–Schulz numerical error increases anisotropy and causes plasticity loss; "a Muon baseline is not able to achieve the same performance as Muon with SingularClip" — [arXiv 2608.18319](https://arxiv.org/pdf/2608.18319).
- The orthogonal update structure gives "a strict theoretical bound on catastrophic forgetting" — [arXiv 2608.27518](https://arxiv.org/pdf/2608.27518). Muon-based orthogonal continual fine-tuning — [arXiv 2605.08949](https://arxiv.org/html/2605.08949).
- Dynamical isometry is a key mechanism for preserving plasticity (ICML 2026) — [arXiv 2606.09762](https://arxiv.org/html/2606.09762).
- A unified view of attribution, forgetting and plasticity notes that a fixed-preconditioner approximation misses Adam's moment history dependence — [arXiv 2609.33620](https://arxiv.org/pdf/2609.33620).

### Inferences
- **Smallest decisive experiment:** Dohare-style permuted-MNIST, shuffled-label CIFAR and slowly-changing regression with SGD, Adam, Muon (NS-5), Muon with exact SVD-based orthogonalization, and Muon with SingularClip. Track effective rank, dormant units and weight norm. The exact-SVD control separates "orthogonalization helps" from "NS error hurts". Very cheap.
- Impact is moderate unless tied to a theory, e.g. via the C4 ordering theory.
- **Scoop risk:** medium (SingularClip authors, the Dohare/Sutton line).

### Gaps
- Peer-review status of these 2026 preprints is unknown.

---

## C8. Which mechanism explains the LR-decay drop (river-valley vs gradient-noise/EMA vs other), and why does it differ between Adam and Muon?

### Takeaway
Open question: there are several phenomenological schedule laws and competing mechanistic stories, but no decisive experiment discriminates between them. There is also no theory of why the optimal decay differs across optimizers. The topic is crowded, so a winning paper here needs a clean falsification design.

### Cited Findings
- River-valley: the stable phase oscillates across sharp hillsides while progressing along the river, and decay damps the oscillation to reveal progress. The landscape is *conjectured*, shown to emerge in a bigram toy — [Wen et al., ICLR 2025, arXiv 2410.05192](https://arxiv.org/pdf/2410.05192). One search summary attributed this paper to "Hu et al." (likely confused with MiniCPM, which introduced WSD). The ICLR page and other results say Wen et al. — [ICLR 2025](https://iclr.cc/virtual/2025/poster/28484).
- Phenomenological laws: L(s) = L0 + A·S1^(−α) − C·S2 (area under LR and annealing area) — [Tissue et al., NeurIPS 2025](https://papers.nips.cc/paper_files/paper/2025/file/830b1abc6d2da85f23d41169fa44d185-Paper-Conference.pdf). Multi-power law — [arXiv 2503.12811](https://arxiv.org/pdf/2503.12811). Functional scaling law used to derive optimal schedules — [arXiv 2602.06797](https://arxiv.org/pdf/2602.06797). Random-feature theory of optimal schedules — [arXiv 2602.04774](https://arxiv.org/html/2602.04774v1). Annealing-ratio transfer — [arXiv 2512.13705](https://arxiv.org/html/2512.13705).
- Noise/EMA account: decay-to-zero helps because compute-efficient training has a long gradient-noise-dominated phase, and AdamW weights are an implicit weighted average of updates — [Bergsma et al., arXiv 2502.15938](https://arxiv.org/html/2502.15938v2).
- Other accounts: Mpemba-point optimal plateau LR — [arXiv 2507.04206](https://arxiv.org/pdf/2507.04206). Momentum's acceleration in the river valley comes from the larger admissible LR, not momentum per se — [arXiv 2609.30957](https://arxiv.org/html/2609.30957). Schedule-free AdamW as implicit averaging in the river valley — [arXiv 2507.09846](https://arxiv.org/html/2507.09846v4). SF-AdamW diverges at large batch — [arXiv 2605.19095](https://arxiv.org/html/2605.19095). SF needs WD at the fast iterate — [arXiv 2605.23061](https://arxiv.org/html/2605.23061v1). Nonconvex SF rates — [arXiv 2607.09167](https://arxiv.org/abs/2607.09167).
- Muon converges slowly near the river bottom, and a GD-like final phase is suggested — [arXiv 2606.21514](https://neurips.cc/virtual/2026/poster/155813).
- Counterpoint: for discrete diffusion LMs, annealing adds a roughly constant ~2.45% and does not shift optimal hyperparameters — [arXiv 2512.10858](https://arxiv.org/pdf/2512.10858).
- Synthesis from search: "I did not find a source that gives a unified, proven explanation" ([search context, 2603.16127](https://arxiv.org/html/2603.16127v1)).

### Inferences
- **Smallest decisive experiment:** at 30–125M (cloud for sweeps), produce the anneal drop four ways at fixed tokens: (a) LR decay; (b) batch-size ramp at constant LR, matched noise temperature (√ scaling for Adam); (c) weight EMA/averaging at constant LR; (d) LR decay restricted to top-Hessian ("hill") directions vs the complement. River-valley predicts (d)-hill reproduces the drop. The noise account predicts (b) and (c) do. Repeat for Muon, whose norm-normalized steps should break the batch/LR equivalence. A 50M model on 1B tokens is about 7 GPU-hours on the laptop (my estimate).
- **Scoop risk:** high. Groups include the Wen/Ma/Liang/Lyu line, Tsinghua (Tissue et al.), Cerebras, the schedule-free team (Defazio/Meta), and the FSL authors.

### Gaps
- Likely-relevant 2025 work on batch-size ramp vs LR decay equivalence (e.g. "Seesaw") was not verified, because searches ran out. Check before claiming novelty for (b).

---

## C9. Can we predict when and where massive activations and attention sinks are born as a function of optimizer, ε, β2 and weight decay?

### Takeaway
Open question: a balance-law theory (preconditioned growth vs weight decay) has just been proposed for AdamW, but survivor selection is unresolved and no one has derived or tested the law for Muon or SGD. Architectural explanations compete.

### Cited Findings
- Weight decay causally controls the turnover of activation scale. Peak timing shifts roughly log-linearly with λ and peak magnitude scales about λ^(−1/2) under AdamW. Preconditioning keeps the large-channel cohort in place against decay. "The mechanism of survivor selection remains unresolved." McClendon, Gallego-Feliciano, Saravanos, Oct 2026 — [arXiv 2610.00423](https://arxiv.org/pdf/2610.00423).
- Massive activations persist even when a protected decode-only channel is added (160M, 290M) — [arXiv 2606.20743](https://arxiv.org/pdf/2606.20743). Massive activations are governed by design and predictable before training — [arXiv 2508.03616](https://arxiv.org/pdf/2508.03616). Read-blindness explanation — [arXiv 2609.35630](https://arxiv.org/pdf/2609.35630). Anatomy of massive activations and sinks (ICML 2026) — [poster](https://icml.cc/virtual/2026/poster/63610). Survey: adaptive optimizers "identified as a primary source of activation outliers" — [arXiv 2604.10098](https://arxiv.org/pdf/2604.10098). Original phenomenon — [Sun et al. 2402.17762](https://arxiv.org/pdf/2402.17762).
- Muon alone does not remove outliers — [OSP, ACL 2025](https://aclanthology.org/2025.acl-long.618.pdf).

### Inferences
- **Smallest decisive experiment:** 20–125M models sweeping optimizer (AdamW, Muon-hidden plus AdamW-embeddings, all-Muon, SGD-m), β2, ε and λ. Test whether the λ^(−1/2) law and peak timing hold and how Muon's fixed-norm updates change them. Can be merged into C6.
- **Scoop risk:** medium-high (several 2026 groups).

### Gaps
- Could not verify whether 2610.00423 already includes Muon runs.

---

## C10. Do different optimizers land in different "basins", and does that create a pretraining-to-finetuning optimizer mismatch?

### Takeaway
Open question: AdamW and Muon solutions are provably disconnected in small-width two-layer nets, but GPT-2 cross-optimizer paths look smooth. Finetuning-mismatch papers disagree on whether it matters. No mechanistic account links basin identity, spectra and outliers to forgetting.

### Cited Findings
- For two-layer ReLU nets, same-optimizer solutions are connected at large width. At small width, AdamW and Muon reach disconnected zero-loss components separated by a provable barrier. GPT-2 cross-optimizer paths "traverse a smooth transition". Pilanci lab (Stanford), NeurIPS 2026 — [poster](https://neurips.cc/virtual/2026/poster/156024).
- Finetuning with the pretraining optimizer forgets less (Llama-2-7B; also Muon-pretrained models) — [Liu, Wang, Zhang 2605.06654](https://arxiv.org/html/2605.06654). Conflicting result: 1.2B Llama-3 models with mixed AdamW/Muon schedules show "little evidence of a meaningful optimizer mismatch penalty"; matching reduces forgetting but does not improve final benchmarks. Zhao, Wertheimer, Sharma, Panda, Liang (MIT / MIT-IBM), NeurIPS 2026 — [poster](https://neurips.cc/virtual/2026/172331).
- Muon fine-tuning of Adam-pretrained models is attributed to implicit-bias mismatch; LoRA-Muon stable rank is about 6–7 vs 3–5 for Adam — [arXiv 2605.10468](https://arxiv.org/pdf/2605.10468).
- Muon spectral view of task interference and merging — [arXiv 2608.27518](https://arxiv.org/pdf/2608.27518).

### Inferences
- **Smallest decisive experiment:** 30M GPT-2s from the same init and data order with AdamW vs Muon. Measure linear and permutation-aligned interpolation barriers and the spectral, outlier and kurtosis differences. Then cross-finetune (2×2) and regress forgetting on those properties.
- Moderate impact; mostly a reconciliation paper.

### Gaps
- None beyond the general full-text caveat.

---

## C11. How should training-data attribution account for the optimizer, especially Muon's nonlinear orthogonalization?

### Takeaway
Open question: influence and TDA methods assume SGD. Adam-aware fixes exist, but no attribution method handles Muon's Newton–Schulz map. It is also unknown whether the same example's influence ranks are stable across optimizers, which bears on interpretability of attribution itself.

### Cited Findings
- Existing trajectory-based TDA "derive their attribution under the assumption of SGD, even for models trained with the modern de facto optimizer AdamW"; the paper proposes AdamW-influence — [arXiv 2605.18814](https://arxiv.org/html/2605.18814v1).
- SGD-based proxies diverge from true contributions under Adam (Pearson R about 0.11); the paper proposes Adam-aware in-run Data Shapley — [arXiv 2602.00329](https://arxiv.org/pdf/2602.00329).
- Optimizer-dependent data selection: [OptiSelect, arXiv 2610.03432](https://arxiv.org/pdf/2610.03432). [OPUS, arXiv 2602.05400](https://arxiv.org/html/2602.05400) gives AdamW and Muon approximations of the optimizer-induced effective update.
- A fixed preconditioner misses Adam's moment history — [arXiv 2609.33620](https://arxiv.org/pdf/2609.33620). The Adam formula needs the optimizer state at the step the example was used — [dattri-LLM, arXiv 2609.38767](https://arxiv.org/pdf/2609.38767).

### Inferences
- **Smallest decisive experiment:** CIFAR-ResNet-small and a 10M LM trained with AdamW vs Muon. Get ground truth via linear datamodeling score (about 50–100 retrains on subsets, which small models allow). Compare TracIn, LESS-style, Adam-aware and a Muon-aware (linearized-NS) estimator. Report cross-optimizer influence rank correlation.
- **Scoop risk:** medium-high (OPUS authors, the dattri group, 2605.18814 authors).

### Gaps
- Could not confirm whether OPUS already evaluates Muon-aware *attribution*, as opposed to selection.

---

## C12. What is the central flow of Muon (with momentum and finite Newton–Schulz) and of sign methods, and does it predict implicit regularization?

### Takeaway
Open question: central and rod flows now cover GD, RMSProp, heavy-ball, NAdam and Adam, and EoS has been extended to non-Euclidean descent including momentum-free Muon. A central flow for *practical* Muon (momentum plus finite NS) or Lion/Signum, and its implicit-regularization consequences, still looks open. The area is crowded, though.

### Cited Findings
- Central flows model the time-averaged trajectory of GD, scalar RMSProp and RMSProp at EoS — [Cohen et al., arXiv 2410.24206](https://arxiv.org/pdf/2410.24206); [central flows site](https://centralflows.github.io/part3/); [Damian slides 2026](https://elliit.se/wp-content/uploads/2026/05/AlexandruDamian.pdf).
- Rod flow extends to heavy-ball, Nesterov and NAdam — [arXiv 2605.06821](https://arxiv.org/html/2605.06821v1). Unifying central/rod flow and the "edge coupling", extended to Adam — [arXiv 2611.08358](https://arxiv.org/html/2611.08358).
- EoS for non-Euclidean GD, including Muon without momentum, via generalized sharpness — [ICML 2026](https://icml.cc/virtual/2026/poster/61486).
- Practical Muon has two local stability edges, set by the NS-map derivative and stored momentum — [NeurIPS 2026](https://neurips.cc/virtual/2026/179633). Muon operates beyond the classical adaptive EoS — [arXiv 2610.24305](https://arxiv.org/pdf/2610.24305). "Split edge" in LLM pretraining (evidence from one 130M run) — [arXiv 2609.34915](https://www.alphaxiv.org/abs/2609.34915). Standard Muon LR puts a volatile head at EoS (SAMuon) — [arXiv 2608.25990](https://arxiv.org/pdf/2608.25990).
- No result was found on Lion or sign-descent self-stabilization specifically.

### Inferences
- At least five Muon-EoS papers in Sept–Nov 2026, so scoop risk is very high. The remaining hook is to link a Muon/Signum central flow to *which solution* is selected, which connects to C1/C2.

### Gaps
- Could not verify whether 2611.08358 covers Muon or Lion.

---

## C13. Why does orthogonalization accelerate grokking, and why do Muon-grokked solutions later collapse?

### Takeaway
Open question: a theory linking norm-bounded orthogonalized updates plus weight decay to the memorization→generalization delay and to post-grok collapse. The phenomenon is now well documented (2025–2026), but the theory is missing. Novelty for a 2027 paper is limited.

### Cited Findings
- Muon cut the mean grokking epoch from 153.09 to 102.89 across 7 tasks — [Tveit, Remseth, Skogvold, arXiv 2504.16041](https://arxiv.org/pdf/2504.16041).
- Orthogonalization is "the active ingredient". Spectral-only scaling is no faster than AdamW. NS=1 is fastest but least stable. With WD the solution drifts off the grokked manifold and re-collapses. The paper also critiques the ≥0.95-val-accuracy metric — [arXiv 2607.20512](https://arxiv.org/pdf/2607.20512).
- All 9 Muon configs on (a+b) mod 113 grok then collapse, localized to the representation–readout interface. Freezing embeddings and readout prevents it, and Fourier support is unchanged across collapse — [Janati et al., arXiv 2608.07436](https://huggingface.co/papers/2608.07436).
- Related: late "anti-grokking" — [arXiv 2602.02859](https://arxiv.org/html/2602.02859); two speeds of learning (representation vs readout) — [arXiv 2605.27078](https://arxiv.org/html/2605.27078); grokking as structural inference, where WD-decoupled optimizers (AdamW, Muon, Lion) are norm-contractive — [arXiv 2605.15787](https://arxiv.org/html/2605.15787); flat loss, evolving features — [arXiv 2610.22593](https://arxiv.org/pdf/2610.22593); learning-rule steering of circuits — [arXiv 2611.19477](https://arxiv.org/abs/2611.19477).

### Inferences
- Use modular arithmetic only as a testbed inside C1/C4, not as the paper's anchor.

### Gaps
- None beyond the general caveat.

---

## C14. How should weight decay, batch size and token horizon transfer for Muon/Scion (beyond LR μP)?

### Takeaway
Open question: LR transfer across width and depth for spectral optimizers is largely solved in 2025–2026. Weight-decay/timescale transfer and critical-batch-size scaling for Muon are not settled. But the area is dominated by groups with large compute, and decisive results need width ladders.

### Cited Findings
- Spectral condition for μP under joint width–depth scaling gives stable LR transfer for Muon variants — [arXiv 2603.00541](https://arxiv.org/html/2603.00541v2); [code](https://github.com/ML-GSAI/Width-Depth-muP). "Complete Scion" claims depth-wise transfer via CompleteP desiderata — [arXiv 2611.15291](https://arxiv.org/html/2611.15291v1). μP improves transfer for Muon, Shampoo and SOAP, but finite-width deviations make the optimum drift; blocking and spectral normalization mitigate this — [arXiv 2512.05620](https://arxiv.org/html/2512.05620v1). Keeping spectral conditions satisfied throughout training — [arXiv 2601.01306](https://arxiv.org/pdf/2601.01306).
- AdamW as an EMA with timescale τ = 1/(ηλ); the optimal τ_epoch is stable across scale, so the optimal λ scales as 1/dataset size — [Wang & Aitchison, ICML 2025](https://proceedings.mlr.press/v267/wang25b.html); [Power Lines, arXiv 2505.13738](https://arxiv.org/pdf/2505.13738). Search found no Muon equivalent.
- Muon critical-batch-size lower bound is qualitative; its inputs are hard to observe — [Sato & Naganuma, arXiv 2507.01598](https://arxiv.org/html/2507.01598v5). Muon retains data efficiency past AdamW's critical batch — [Essential AI, arXiv 2505.02222](https://arxiv.org/pdf/2505.02222); [arXiv 2607.20548](https://arxiv.org/pdf/2607.20548). Two candidate Muon batch-scaling rules, neither wins in both settings — [arXiv 2610.08975](https://arxiv.org/pdf/2610.08975). Weight decay identified as the culprit for shrinking speedups — [Hyperball, arXiv 2606.16899](https://arxiv.org/pdf/2606.16899).

### Inferences
- Not recommended as the anchor for a single-laptop project (compute and scoop). A small theoretical contribution (an EMA-timescale analogue for norm-bounded updates) could fit inside C9 or C10.

### Gaps
- Groups such as Kimi/Moonshot, Essential AI, Marin/Stanford, EPFL (Scion), Microsoft (Dion) and Renmin ML-GSAI are inferred as active from paper listings. Affiliations were not all confirmed in search results.

---

## Cross-cutting recommendation and caveats

### Takeaway
The best-defended small-scale NeurIPS 2027 anchor combines C1, C2 and C4: "Optimizer geometry and LR schedule determine which rule a network learns, and in what order". It has a norm-geometry theory with a cheap causal test (basis rotation flips Adam's choice but not Muon's or SGD's), plus transfer to hierarchical-generalization and ICL tasks (C3). C5 (knowledge capacity under Muon) is the best standalone empirical alternative.

### Cited Findings
- The four mutually inconsistent 2025–2026 claims about optimizer simplicity bias and robustness form the motivating puzzle — [2603.00742](https://arxiv.org/html/2603.00742), [2505.24022](https://neurips.cc/virtual/2025/poster/117522), [2606.09658](https://arxiv.org/html/2606.09658v1), [2610.00403](https://arxiv.org/html/2610.00403).
- The norm-geometry implicit-bias toolkit (ℓ∞ for Adam, spectral for Muon, schedule dependence) — [2602.16340](https://arxiv.org/html/2602.16340), [2611.01929](https://arxiv.org/pdf/2611.01929), [2609.33904](https://arxiv.org/pdf/2609.33904), [2608.05136](https://huggingface.co/papers/2608.05136).

### Inferences
- Practical note: Muon keeps one momentum buffer per matrix vs Adam's two moment buffers, so it fits slightly better in 6GB VRAM. The usual practice of Muon for hidden matrices and AdamW for embeddings, head and gains should be reported explicitly, because it confounds "Muon vs Adam" comparisons.
- To defend against "matched loss" critiques, compare at matched validation loss *and* matched tokens, with LR sweeps per optimizer. Wen et al. show weak baselines inflated many claimed optimizer effects ([2509.02046](https://arxiv.org/abs/2509.02046)).

### Gaps
- An OpenReview ICLR 2027 check is required before committing to any direction; I could not search it.
- The web-search budget was exhausted before targeted "is this already closed?" searches for: Muon × hierarchical generalization (McCoy tasks), Muon × spurious-correlation benchmarks, Muon × bits/param, and Muon × transient ICL. Each was checked by at most one broader search, so the "open" verdicts carry moderate confidence.

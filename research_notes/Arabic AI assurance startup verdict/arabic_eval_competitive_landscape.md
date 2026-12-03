# Competitive Landscape: Arabic LLM Evaluation, Arabic AI Assurance and Deployment Testing in MENA (as of Dec 2026)

Research note scope and limits (read first):
- Research date: 2026-12-03. About 40 search/fetch calls. The shared web-search budget ran out partway through, so some named players in the brief could not be checked (listed under Gaps).
- Many primary hosts could not be fetched from this session (not on the network allowlist): crfm.stanford.edu, huggingface.co, labs.scale.com, ai.gov.eg, wam.ae, middleeastainews.com, slator.com, aiastrolabe.com, arabicagenticai.pages.dev. Facts about those pages come from search-result snippets, not from reading the full page. These are marked "(snippet)". arxiv.org and github.com pages were fetched directly.
- Vendor-claimed numbers are marked "(vendor claim)".

## Q1. Which companies sell Arabic LLM evaluation, benchmarking, red-teaming, safety testing or AI assurance?

### Takeaway
No company found sells what the founder proposes: checking Arabic quality across quantization, serving, or a third-party provider against a full-precision reference, with diagnosis of which layer broke it. The paid Arabic eval market today is in four groups:
- Model-level benchmark publishers that use benchmarks as marketing: Arabic.AI with Stanford HELM, aiXplain, SILMA, Inception/G42.
- Human-labour Arabic eval and red-team vendors: Bayanat Labs, Scale, Toloka, Appen, OneForma.
- Security-focused AI red-team and cyber firms: Open Innovation AI, ITSEC, RedHunt, Cisco.
- Governance and certification incumbents: the Big Four and SGS.

The best-funded adjacent player is Arabic.AI (Tarjama). It raised a $15M Series A, took a strategic investment from HUMAIN in 2026, and co-built the HELM Arabic benchmarks with Stanford.

### Cited Findings

**Arabic.AI (formerly or alongside Tarjama), Dubai: model vendor and benchmark co-owner**
- Tarjama raised a $15M Series A led by Global Ventures. Wamda Capital, TA Ventures, Phaze Capital, Golden Gate Ventures and Endeavor Catalyst also took part. The money is for the Arabic.AI platform built on its Pronoia V2 LLM. The company claims Pronoia beats GPT-4o and DeepSeek-V3 on Arabic (vendor claim; reported in 2025). — [Zawya](https://www.zawya.com/en/press-release/companies-news/tarjama-raises-15mln-to-scale-arabicai-for-enterprise-use-in-mena-xccz92xl); [Wamda](https://www.wamda.com/index.php/en/2025/05/wamda-capital-joins-tarjama-15-million-series-a)
- In September 2026 Arabic.AI received an undisclosed strategic investment from HUMAIN, the PIF-owned Saudi AI company. The two are partnering on Arabic and multilingual enterprise AI. — [Wamda, Sep 2026](https://www.wamda.com/en/2026/09/arabicai-secures-strategic-investment-humain); [MENA Startup Digest](https://menastartupdigest.com/arabic-ai-secures-undisclosed-strategic-investment-from-humain/)
- Tarjama signed a non-binding MoU with Qualcomm at LEAP 2026. It covers exploring running selected Arabic AI models on Qualcomm's AI infrastructure. — [search snippet of Qualcomm/Tarjama announcement surfaced via a LinkedIn page; weak source, verify](https://ae.linkedin.com/in/charleschebli)
- Arabic.AI worked with Stanford CRFM to build "the first holistic benchmark for evaluating Arabic LLMs." This is HELM Arabic, posted Dec 2025. — [HELM Arabic post (snippet)](https://crfm.stanford.edu/2025/12/18/helm-arabic.html); [Arab News roundup (snippet)](https://www.arabnews.com/node/2631333/business-economy)
- HELM Arabic Enterprise was posted on 26 May 2026. Arabic.AI LLM-X had the highest mean score (0.826) on enterprise tasks such as finance and legal. Arabic.AI's own research page says LLM-X ranked first of 41 models with a mean of 91.9% on the main HELM Arabic table. The enterprise suite covers Arabic content creation, financial reasoning and UAE-law questions (vendor claim and snippet). — [Stanford CRFM HELM Arabic Enterprise (snippet)](https://crfm.stanford.edu/2026/05/26/helm-arabic-enterprise.html); [HELM Arabic leaderboard (snippet)](https://crfm.stanford.edu/helm/arabic/latest/); [Arabic.AI research page, Arabic (snippet)](https://arabic.ai/ar/research/)

**aiXplain: published Arabic LLM benchmark reports**
- aiXplain published Arabic LLM benchmark reports in April 2025 (v1.3, 9 models), May 2025 (v2.1) and June 2025 (v3.2, 12 models, 11 tasks).
  - Method: black-box testing scored with ROUGE-L, BLEU and an LLM judge (Gemini 2.5 Flash).
  - Access: the full PDFs are gated to subscribers.
  - Later work: its Arabic work moved toward speech, with a March 2026 dialectal speech report. It also cites its involvement in BALSAM.
  - No 2026 LLM-text report was found. — [aiXplain Arabic LLM benchmark page](https://aixplain.com/arabic-llm-benchmark-report); [June 2025 PDF](https://aixplain.com/wp-content/uploads/2025/07/aiXplain-Arabic-Benchmark-Report-June-2025.pdf); [April 2025 PDF](https://aixplain.com/wp-content/uploads/2025/04/aiXplain-Arabic-Benchmark-Report-April-2025-v1.3.pdf)

**SILMA AI: Arabic model vendor that also runs a leaderboard and an eval tool**
- SILMA runs the Arabic Broad Benchmark and Leaderboard (ABB/ABL/ABBL). It has 470 human-validated questions sampled from 64 Arabic datasets across 22 categories, scored by a GPT-4.1 judge. Two details matter for the founder: the tool "can be run on Hugging Face models or custom APIs", and it handles thinking models. Its long-context coverage is tiny: 4 questions (0.85%). — [HF blog: ABBL (snippet)](https://huggingface.co/blog/silma-ai/arabic-llm-leaderboard); [dataset (snippet)](https://huggingface.co/datasets/silma-ai/arabic-broad-benchmark)
- SILMA's Arabic site describes ABL as giving performance analytics, speed comparisons and contamination detection. — [silma.ai/arabic (snippet)](https://silma.ai/arabic)

**Bayanat Labs, Riyadh: closest services-firm overlap**
- Bayanat Labs describes itself as a Riyadh-based Arabic AI data company. It markets "Arabic LLM Evaluation Services" and "Arabic Red Teaming: LLM safety tests in Dialect & Arabizi" for chatbots and agents across KSA, UAE, Qatar, Egypt and MENA. It claims vetted native speakers across 25+ Arabic varieties (vendor claim; GoodFirms profile). — [Bayanat Arabic LLM evaluation](https://www.bayanatlabs.com/services/arabic-llm-evaluation); [Bayanat Arabic red teaming](https://www.bayanatlabs.com/services/arabic-red-teaming); [GoodFirms](https://www.goodfirms.co/company/bayanat-labs)
- No Bayanat benchmark, leaderboard entry or publication was found. — same search as above

**AI Astrolabe: Arabic safety red-teaming research, possibly also a service**
- AI Astrolabe published the Arabic Safety Index (ASAS): 801 human-curated prompts, 8 safety categories, 8 attack strategies, with ideal answers in MSA. It red-teamed seven models, including GPT-4o, Claude 3.7 Sonnet (68% safety score), ALLaM, Fanar and Jais 30B. The HF leaderboard space showed a "Runtime error" status. — [MELT workshop paper PDF](https://melt-workshop.github.io/assets/pdf/26_Redteaming_Leading_Arabic_L.pdf); [HF Space ASAS (snippet)](https://huggingface.co/spaces/aiastrolabe/ASAS/blame/main/app.py); [AI Astrolabe research page (snippet)](https://aiastrolabe.com/research)

**Inception / G42 / Core42, Abu Dhabi**
- Inception, with MBZUAI and Hugging Face, launched the AraGen leaderboard in Dec 2024. It has since added an Arabic Instruction-Following (Arabic IFEval) leaderboard and HindiGen. See Q2. — [HF blog AraGen (snippet)](https://huggingface.co/blog/leaderboard-3c3h-aragen); [HF blog AraGen + IFEval (snippet)](https://huggingface.co/blog/leaderboard-3c3h-aragen-ifeval)
- Jais 2 is an open-weight Arabic LLM from Inception, Cerebras and MBZUAI's Institute of Foundation Models. Reported size is 70B. It "includes a safety-first framework backed by instruction-tuning, evaluation protocols and continuous user feedback." — [WAM](https://www.wam.ae/en/article/bn4kwsw-inception-cerebras-mbzuai-release-jais); [MBZUAI news](https://mbzuai.ac.ae/news/inception-cerebras-and-mbzuai-release-jais-2-the-next-generation-of-the-worlds-leading-arabic-open-weight-llm/); [Jais 2 paper](https://arxiv.org/pdf/2608.13580)
- Inception's enterprise product InceptionClaw includes a "sovereign readiness assessment" for organisations evaluating general-purpose assistants. This was the only evaluation-like commercial offering found for G42. No dedicated Core42/Inception "model assurance" product was found. — [Middle East AI News (snippet)](https://www.middleeastainews.com/p/inception-launches-inception-claw)
- Stack description from an interview: Khazna (data centres), then Core42 (GPU-as-a-service), then Inception (models and products). — [Intelligent CIO](https://www.intelligentcio.com/me/2025/10/23/inside-the-grid-inceptions-ashish-koshy-on-building-useful-ai/)

**HUMAIN (PIF, Saudi Arabia): builds its own evals**
- HUMAIN Chat runs on ALLaM 34B. HUMAIN lists AraEval, an Arabic multi-task evaluation suite at EMNLP 2025 whose authors come from HUMAIN, SDAIA and King Saud University, under a benchmark heading. — [HUMAIN site](https://www.humain.ai/en/humain-iq); [AraEval paper (EMNLP 2025)](https://aclanthology.org/anthology-files/pdf/emnlp/2025.emnlp-main.1679.pdf)
- HUMAIN also publishes LC-Eval, a bilingual Arabic/English long-context benchmark covering 4K to 128K+ tokens (dataset humain-ai/LC-Eval). — [LC-Eval arXiv](https://arxiv.org/html/2510.16783v1); [ACL Findings EMNLP 2025](https://aclanthology.org/2025.findings-emnlp.1057)
- ALLaM 34B is a closed service. An independent researcher in Riyadh had to evaluate it "at the UI level" through HUMAIN Chat: 115 outputs, three LLM judges, dialect fidelity 4.21/5 against 4.92 for generation. This shows outsiders cannot test the served endpoint directly. — [arXiv 2508.17378](https://arxiv.org/abs/2508.17378v1)

**Global data and eval labour vendors with Arabic offerings**
- Scale AI publishes an Arabic leaderboard. Its taxonomy covers MSA comprehension and regional variation, focused on Egyptian and Gulf dialects. Egyptian is weighted most because most of its evaluators are Egyptian. It uses side-by-side Likert scoring. — [Scale Arabic leaderboard (snippet)](https://scale.com/leaderboard/arabic); [Scale Labs (snippet)](https://labs.scale.com/leaderboard/arabic)
- Toloka released JEEM, a multimodal benchmark for four under-represented Arabic dialects, scored by native speakers. — [Toloka blog](https://toloka.ai/blog/introducing-jeem-a-new-benchmark-for-evaluating-low-resource-arabic-dialects/)
- Appen sells a managed multilingual LLM-as-a-Judge service with "locale-specific" judging. It cites gaps of up to 24.3% between high- and low-resource languages. Arabic coverage was not confirmed from the page. — [Appen whitepaper](https://www.appen.com/whitepapers/multilingual-llmaaj-managed-service); [Slator (snippet)](https://slator.com/appen-multilingual-ai-evaluation/)
- Several firms are hiring Arabic speakers for red-team or eval work, which shows the human-labour market exists: OneForma ("Project Harbor Red Teaming"), Corpshore AI ("Arabic AI Red-Team Analyst") and AuraOne ("Bilingual Arabic STEM expert, AI safety"). — [OneForma](https://www.oneforma.com/jobs/harbor-red-teaming-juno/); [freehire/Corpshore](https://freehire.me/jobs/arabic-ai-red-team-analyst-corpshore-ai-sb2xssib); [AuraOne](https://auraone.ai/public/ai-labs/jobs/bilingual-arabic-stem-expert-phd-ai-safety-aoj-0a4575087b53fa8f37)
- AI Taggers (aitaggers.com.au) sells Arabic dialect safety and red-team annotation. It claims MSA-trained safety classifiers miss 40-60% of dialect toxic content, with no study cited (vendor claim, unsupported). — [AI Taggers](https://aitaggers.com.au/blog/red-teaming-arabic-llms)

**Security-first AI red-teaming firms in the region (not Arabic-language quality)**
- Open Innovation AI (UAE) supplies the orchestration and automated-testing software ("OI AI Security", with Cisco AI Defense) for the UAE National AI Test and Validation Lab. See Q4. — [Open Innovation AI press release](https://openinnovation.ai/?p=8212); [Zawya](https://www.zawya.com/en/press-release/companies-news/uae-cyber-security-council-cisco-and-open-innovation-ai-establish-national-ai-test-and-validation-lab-c1pp8stz)
- ITSEC (UAE) sells AI/LLM security testing and red teaming aligned to NIST AI RMF and the EU AI Act. RedHunt (Dubai) is a general offensive-security firm that offers AI red teaming in the UAE and MENA. — [ITSEC](https://itsecnow.com/solutions/ai-security-testing); [RedHunt](https://redhunt.io/)

**Big Four and TIC (testing, inspection, certification) incumbents**
- PwC launched an AI-systems assurance suite in the UK. No Gulf rollout was confirmed. EY, Deloitte and KPMG are reported to be building AI assurance services. — [Consultancy.uk PwC](https://www.consultancy.uk/news/41075/pwc-to-provide-assurance-for-ai-systems-to-clients); [Consultancy.uk Big Four](https://www.consultancy.uk/news/40424/big-four-weighing-up-new-ai-audit-offerings)
- PwC Middle East was the exclusive AI and data partner of LEAP 2026 in Riyadh and frames this as "trusted AI." — [PwC ME press release](https://www.pwc.com/m1/en/media-centre/2026/pwc-middle-east-leap-2026.html)
- Deloitte has published AI-governance research with SDAIA (KSA) and the Qatar Financial Centre (secondary source). — [TFSF Ventures blog](https://www.tfsfventures.com/blog/cross-gulf-expansion-for-ai-companies-licensing-from-uae-into-saudi-and-qatar)
- SGS sells AI governance technical services, an "AI assurance gap analysis" and ISO/IEC 42001 certification on its Egypt site. This is a governance and management-system audit, not model-output testing. — [SGS Egypt AI assurance gap analysis](https://www.sgs.com/en-eg/services/ai-assurance-gap-analysis); [SGS Egypt ISO 42001](https://www.sgs.com/en-eg/services/iso-iec-42001-certification-artificial-intelligence-ai-management-system)
- Credibility risk: GPTZero flagged citations in a PwC "Citizen Pulse" framework that claimed government use in Saudi Arabia without public evidence. PwC ME said it was updating citations. — [Oxford Centre summary](https://oxfordcentre.uk/resources/news/big-four-firms-deloitte-kpmg-ey-and-pwc-face-ai-research-scrutiny/)

**Adjacent MENA startups (possible customers or partners, not competitors)**
- Nanovate (Cairo) builds Arabic-native voice and chat agents. Its pre-seed was reported as $1M (Oct 2025) and as $2M; the sources conflict. — [Wamda](https://www.wamda.com/2025/10/arabic-ai-startup-nanovate-secures-2-million-pre-seed-scale-gcc); [Middle East AI News (snippet)](https://www.middleeastainews.com/p/egyptian-ai-startup-nanovate-funding)
- Governata (Saudi Arabia) raised a $4M seed for an "Arabic-first, AI-ready data governance platform." — [FWDstart](https://www.fwdstart.me/p/governata-raises-4m-seed-to-build-saudi-arabia-s-first-arabic-first-ai-ready-data-governance-platfor)
- Arato.ai (Tel Aviv, founded 2024) is a black-box agent-simulation testing platform. None of its pages mention Arabic. — [CB Insights](https://www.cbinsights.com/company/aratoai); [Dealroom](https://app.dealroom.co/companies/aratoai)
- Content and newsletter players test models in Arabic informally. Values-studies.com runs a monthly Arabic and Islamic-content model lab. arabroot.io compared Jais, ALLaM and Fanar on 50 questions. — [values-studies.com](https://values-studies.com/); [arabroot.io](https://arabroot.io/articles/%D8%A7%D9%84%D9%86%D9%85%D8%A7%D8%B0%D8%AC-%D8%A7%D9%84%D8%B9%D8%B1%D8%A8%D9%8A%D8%A9-jais-allam-fanar-%D9%82%D9%8A%D8%A7%D8%B3-%D8%B9%D9%84%D9%89-%D8%A7%D8%B3%D8%A6%D9%84%D8%AA%D9%83/)

### Inferences
- Every commercial Arabic eval offering found is model-centric: it asks "which model is best in Arabic?" None is deployment-centric: "did this served copy of model X keep its Arabic?" The founder's wedge (reference-vs-served diffing plus layer diagnosis) appears unclaimed commercially as of Dec 2026.
- Arabic.AI is the most dangerous adjacent incumbent. It co-owns the most credible third-party Arabic benchmark (HELM Arabic, with Stanford), has HUMAIN money and distribution, and already talks about running models on Qualcomm hardware, where quantization is unavoidable. It could add "HELM Arabic for your endpoint" cheaply. But it is also a model vendor, so a conflict of interest limits it as a neutral assurer. That neutrality gap is an opening for an independent party.
- Bayanat Labs is the closest services competitor for "Arabic eval for enterprises in KSA." It appears to be human-annotation-led and has no visible technical serving or quantization expertise.
- SILMA's open eval tool can already be pointed at "custom APIs." A buyer could run it against a quantized endpoint and a reference endpoint themselves, so it is a free partial substitute. It does not attribute differences to a layer, and it has very little long-context or tool-call coverage.
- Scale, Toloka, Appen and OneForma sell Arabic human judgment to labs. They are more likely suppliers of human-graded gold sets, or eventual acquirers, than direct competitors for continuous automated endpoint checks.

### Gaps
- These players from the brief could not be checked because the search budget ran out: Lucidya, Mozn, Maqsam, Intelmatix, WideBot, Arabot, Camb.ai, Naseej, Surge AI, Turing (its Arabic offering), Patronus AI and Galileo (multilingual or Arabic support). Treat them as unverified. From general knowledge they are mostly Arabic AI application or product companies, so likely potential customers rather than eval sellers, but this is not confirmed by sources here.
- Big Four in the Gulf: no firm-specific Saudi or UAE "AI model testing" service page was found. It is unknown whether any of them test Arabic output quality rather than governance.
- Bayanat Labs: founding date, funding and named clients not found.
- AI Astrolabe: legal entity, location, funding and whether it sells services are unknown (site unreachable).
- The amount of HUMAIN's investment in Arabic.AI is undisclosed.

## Q2. Which Arabic benchmarks and leaderboards exist, who runs them, and do any test deployments or endpoints rather than models?

### Takeaway
There are now many Arabic benchmarks. They cover general knowledge, generative quality, culture, dialects, safety, tool-calling, long-context, medical, legal and national-civic use. Every one found evaluates models (usually full-precision weights, or a single vendor API) and ranks them. None compares a quantized or third-party-served deployment against its own reference. Two benchmarks come closest: SILMA's ABL can target custom APIs, and SalamahBench evaluates models "under multiple safeguard configurations," which is still not serving or quantization. Several 2026 papers say MSA benchmarks are saturating and that dialect, cultural, tool-calling and diacritic stress tests are where models separate.

### Cited Findings

**General and aggregate leaderboards**
- **Open Arabic LLM Leaderboard (OALL).**
  - Launched May 2024 by the community group 2A2I with TII (which supplied compute) and Hugging Face.
  - v2 (Feb 2025) dropped translated tasks in favour of native ones: ArabicMMLU, AL-RAGE, AraTrust, MadinahQA, plus native AlGhafa subsets.
  - No 2026 update was found; the most recent OALL results-repo commits seen were from July 2024.
  - A third-party mirror shows scores imported as of May 2026 (snippet).
  - [HF blog OALL v2 (snippet)](https://huggingface.co/blog/leaderboard-arabic-v2); [TII launch page](https://www.tii.ae/node/3080); [benchmarklist mirror (snippet)](https://benchmarklist.com/benchmarks/open_arabic_llm_leaderboard/)
- **AraGen (Inception with MBZUAI and HF), launched Dec 2024.**
  - Uses the 3C3H metric (correctness, completeness, conciseness, helpfulness, honesty, harmlessness) with an LLM judge.
  - Runs three-month blind cycles: data and code stay private, then are released.
  - The current version is AraGen-v3, with an Arabic IFEval leaderboard added. It covers chat models only and points base models to OALL.
  - [HF blog (snippet)](https://huggingface.co/blog/leaderboard-3c3h-aragen); [HF blog AraGen + IFEval (snippet)](https://huggingface.co/blog/leaderboard-3c3h-aragen-ifeval); [ENN Arabic coverage](https://enn.ae/%D8%A5%D9%86%D8%B3%D8%A8%D8%B4%D9%86-%D9%88%D8%AC%D8%A7%D9%85%D8%B9%D8%A9-%D9%85%D8%AD%D9%85%D8%AF-%D8%A8%D9%86-%D8%B2%D8%A7%D9%8A%D8%AF-%D9%84%D9%84%D8%B0%D9%83%D8%A7%D8%A1-%D8%A7%D9%84%D8%A7%D8%B5/)
- **BALSAM.**
  - Published at ArabicNLP 2025: 78 tasks in 14 categories, 52K examples (37K test, 15K dev), blind test sets, and an integrated leaderboard.
  - Reports that LLM-as-judge correlates with humans while BLEU, ROUGE and BERTScore do not.
  - An HF blog attributes the "Balsam Index" (Sept 2024) to SDAIA and the King Salman Global Academy for Arabic Language. The paper's abstract does not name SDAIA (single secondary attribution).
  - A 2026 paper criticises it as only about 50% native-Arabic content, with no quality validation.
  - [arXiv 2507.22603](https://arxiv.org/html/2507.22603v1); [ACL Anthology](https://preview.aclanthology.org/fix-8040/2025.arabicnlp-main.21); [QIMMA paper](https://arxiv.org/pdf/2604.03395)
- **HELM Arabic and HELM Arabic Enterprise (Stanford CRFM with Arabic.AI).**
  - Dec 2025 and May 2026. Reproducible and transparent.
  - Top scores are Arabic.AI's own model (see Q1).
  - [HELM Arabic (snippet)](https://crfm.stanford.edu/2025/12/18/helm-arabic.html); [HELM Arabic Enterprise (snippet)](https://crfm.stanford.edu/2026/05/26/helm-arabic-enterprise.html)
- **QIMMA (arXiv 2604.03395, 3 Apr 2026).**
  - A "quality-assured Arabic LLM leaderboard." It screens existing Arabic benchmarks for defects using LLM plus human review.
  - Over 52K samples, mostly native Arabic. Built on LightEval and EvalPlus. Releases per-sample inference outputs.
  - The abstract does not mention quantization or providers.
  - Authors include Hakim Hacid and Basma El Amel Boussaha. Affiliations are not shown on the abstract page.
  - [arXiv abstract](https://arxiv.org/abs/2604.03395)
- **Survey "Evaluating Arabic LLMs: A Survey of Benchmarks, Methods, and Gaps" (Oct 2025, same author group as QIMMA).**
  - Catalogues 40+ benchmarks.
  - Gaps it names: limited temporal evaluation, insufficient multi-turn assessment, cultural misalignment from translation.
  - Nothing about deployed, quantized or served models.
  - [arXiv 2510.13430](https://arxiv.org/abs/2510.13430)
- **SILMA ABL**: 470 questions, can target custom APIs (see Q1). [HF blog (snippet)](https://huggingface.co/blog/silma-ai/arabic-llm-leaderboard)
- **Scale AI Arabic leaderboard**: human side-by-side, Egyptian and Gulf focus (see Q1). [Scale (snippet)](https://scale.com/leaderboard/arabic)
- **aiXplain Arabic Benchmark Reports**: 2025, gated (see Q1). [aiXplain](https://aixplain.com/arabic-llm-benchmark-report)
- **AraEval (HUMAIN, SDAIA, KSU; EMNLP 2025)**: Arabic multi-task evaluation suite. [ACL Anthology PDF](https://aclanthology.org/anthology-files/pdf/emnlp/2025.emnlp-main.1679.pdf)

**Culture and dialect**
- **ArabicMMLU (MBZUAI, 2024)** uses school-exam questions from across the Arab world. **ArabCulture (MBZUAI, 2025)** has 3,482 MSA questions over 13 countries and 54 topics; 31 models were tested. Both come from Fajri Koto's group. — [MBZUAI ArabCulture news](https://mbzuai.ac.ae/news/measuring-cultural-commonsense-in-the-arabic-speaking-world-with-a-new-benchmark/); [arXiv 2502.12788](https://arxiv.org/html/2502.12788v1)
- **ArabCulture-Dialogue / "Cultural Benchmarking of LLMs in Standard and Dialectal Arabic Dialogues" (ACL 2026)** has multi-turn dialogues across 13 countries, curated by 26 native speakers. It found consistent degradation from MSA to dialect, worst for smaller open-weight models. — [ACL 2026 PDF](https://aclanthology.org/2026.acl-long.963.pdf); [arXiv 2605.00119](https://arxiv.org/html/2605.00119v1); [Gulf News](https://gulfnews.com/uae/uae-researchers-develop-first-benchmark-for-ai-across-13-arab-dialects-1.500642569)
- **DialectalArabicMMLU (LREC 2026)** is co-authored by Nizar Habash (NYU Abu Dhabi). — [LREC 2026](https://preview.aclanthology.org/ingest-lrec/2026.lrec-main.251/); [arXiv 2510.27543](https://arxiv.org/html/2510.27543v1)
- **AraDiCE** is a dialect and cultural benchmark. It found Jais and AceGPT beat multilingual models on dialect tasks, but large gaps remain. — [arXiv 2409.11404](https://arxiv.org/html/2409.11404v3)
- **AL-QASIDA** measures LLM quality in dialectal Arabic. — [arXiv 2412.04193](https://arxiv.org/html/2412.04193v1)
- **"Some Dialects Are More Equal Than Others" (Sep 2026)** found MMLU performance degrades on non-prestige dialect features. — [arXiv 2609.23955](https://arxiv.org/abs/2609.23955v1)
- **"Benchmarking Arabic Dialects for Math Problems" (2026).** — [arXiv 2610.28607](https://arxiv.org/pdf/2610.28607)
- **Mizan (Sep 2026)** is a national benchmark for Iraqi Arabic and the Iraqi civic context.
  - Built by authors from the University of Misan, Missan Oil Co., the National Team for the Iraqi LLM and the Prime Minister's Office.
  - 340 items on six axes, including official-document field extraction.
  - In a pilot of 27 systems, "the MSA track saturates while the Iraqi track discriminates."
  - [arXiv 2609.13980](https://arxiv.org/pdf/2609.13980)
- **Toloka JEEM** covers multimodal tasks in four dialects. — [Toloka](https://toloka.ai/blog/introducing-jeem-a-new-benchmark-for-evaluating-low-resource-arabic-dialects/)

**Safety and trust**
- **AraTrust (COLING 2025)** is a multiple-choice trustworthiness benchmark. It is part of OALL v2. — [ACL Anthology](https://preview.aclanthology.org/setup/2025.coling-main.579)
- **SalamahBench (arXiv 2603.04410; v1 3 Feb 2026, v3 29 Sep 2026).**
  - 8,270 human-verified harmful prompts in MLCommons hazard categories.
  - Each prompt is given in MSA plus Egyptian, Syrian, Saudi, Lebanese and Moroccan, for 49,620 paired items.
  - Evaluated Fanar 2, ALLaM 2 and Karnak 1 "under multiple safeguard configurations."
  - Finds that aggregate scores hide category-level dialect divergence.
  - No quantization or endpoint testing.
  - [arXiv abs](https://arxiv.org/abs/2603.04410)
- **ASAS (AI Astrolabe)**: 801 prompts (see Q1). [MELT paper](https://melt-workshop.github.io/assets/pdf/26_Redteaming_Leading_Arabic_L.pdf)
- **MBZUAI Arabic safety dataset**: 5,799 questions scored from government and opposition viewpoints (NAACL). — [MBZUAI](https://mbzuai.ac.ae/?p=23684); [arXiv 2410.17040](https://arxiv.org/html/2410.17040v2)
- **"Toward Dialect-Aware Safety Evaluation for Arabic LLMs" (TrustNLP 2026).** — [ACL Anthology](https://aclanthology.org/2026.trustnlp-main.37/)

**Tool-calling and agentic**
- **"Arabic Prompts with English Tools: A Benchmark" (arXiv 2601.05101, Jan 2026; LLMs4All at IEEE BigData 2025).**
  - Claims to be "the first dedicated benchmark" for Arabic tool-calling and agentic ability. It adapts BFCL to Arabic.
  - Finds that "tool-calling accuracy drops by an average of 5-10%" when users write in Arabic, whether tool descriptions are Arabic or English.
  - Authors include Konstantin Kubrak, Ahmed El-Moselhy, Hassan Ismail Fawaz and Faisal Alsaby. Affiliations are not on the abstract page.
  - No mention of quantization or providers.
  - [arXiv abs](https://arxiv.org/abs/2601.05101)
- **ArabFuncBench (HF dataset; paper "under review")** is a natively built Arabic function-calling benchmark. Its metrics are tool-selection accuracy, Language Compliance Rate (whether argument values stay in Arabic) and argument-F1. — [HF dataset (snippet)](https://huggingface.co/datasets/lsadouk1111/ArabFuncBench)
- **"Tool Calling for Arabic LLMs: Data Strategies and Instruction Tuning"** (training study on Fanar). **AISA-AR-FunctionCall** is a 270M FunctionGemma-based model release. — [arXiv 2509.20957](https://arxiv.org/html/2509.20957v1); [arXiv 2603.16901](https://arxiv.org/html/2603.16901v1)

**Long-context**
- **LC-Eval (HUMAIN, Findings EMNLP 2025)** is bilingual English/Arabic, 4K to 128K+ tokens. Tasks: multi-document QA, bilingual QA, claim verification, MCQ. GPT-4o struggled on some tasks. — [arXiv 2510.16783](https://arxiv.org/html/2510.16783v1)
- **Falcon-H1-Arabic (TII, Jan 2026)** extended context to 128K (3B) and 256K (7B, 34B). — [HF blog TII (snippet)](https://huggingface.co/blog/tiiuae/falcon-h1-arabic)

**Domain**
- **MedArabiQ (NYU Abu Dhabi, 2025)**: 7 Arabic medical tasks, about 700 samples. **MedAraBench (arXiv 2602.01714, 2026)**: large-scale Arabic medical QA. — [arXiv 2505.03427](https://arxiv.org/html/2505.03427v2); [arXiv 2602.01714](https://arxiv.org/html/2602.01714v1)
- **ArabLegalEval** uses Saudi Ministry of Justice and Board of Experts documents. **MizanQA** is Moroccan legal QA (Bahaj and Ghogho). — [arXiv 2602.01714 related work](https://arxiv.org/pdf/2602.01714); [ACL Anthology Adil Bahaj](https://aclanthology.org/people/adil-bahaj)
- **Embeddings: ArabicMTEB / Swan (UBC with Invertible AI).** — [arXiv 2411.01192](https://arxiv.org/html/2411.01192v2)
- **Generation: Dolphin (UBC)**: 13 NLG tasks, 40 datasets, 50 test splits. **Octopus** is a toolkit. — [arXiv 2305.14989](https://arxiv.org/abs/2305.14989v2); [arXiv 2310.16127](https://arxiv.org/pdf/2310.16127)

**Evidence that serving and compression hurts Arabic, the raw material for the founder's pitch**
- Cohere's "How Does Quantization Affect Multilingual LLMs?" (Findings EMNLP 2024) covered 10 languages including Arabic. Automatic metrics "severely underestimate" quantization damage, and non-English MGSM was very sensitive to W8A8 and W4-g on a 35B model. — [ACL Anthology](https://aclanthology.org/2024.findings-emnlp.935.pdf); [arXiv 2407.03211](https://arxiv.org/pdf/2407.03211)
- "Towards Inclusive NLP" (arXiv 2507.19699) says compressed Arabic models, especially at 4-bit, show more hallucination and weaker factual recall than English. This is a secondhand claim citing its own reference [24]. — [arXiv 2507.19699](https://arxiv.org/html/2507.19699)
- The h9-tec "LLM Inference Handbook Vol. 2: Production Failure Modes" (GitHub, CC-BY/MIT, about 10 stars, single commit) treats Arabic as "first-class." It is a secondary compilation, not peer-reviewed. Figures it reports:
  - Quantization: 3-bit GPTQ with English calibration on Qwen2.5-3B gave a perplexity ratio of 4.37x on Arabic against 1.35x on English, and GlobalMMLU-Ar fell from 48.7 to 28.0. 4-bit NF4 on Gemma 4 E4B cost 11.4 points in Arabic against 4.3 in English. Its advice: "never ship a quantized checkpoint on Arabic traffic without Arabic KLD and Arabic human review." It notes there are no public Q4-vs-FP16 ArabicMMLU numbers for Jais, ALLaM or Fanar.
  - JSON escaping: `json.dumps(ensure_ascii=True)` inflates Arabic tokens 3.7x to 19.3x depending on tokenizer (ALLaM 19.3x, Falcon-H1 17.0x). This hits tool results and MCP responses.
  - Unicode normalization: NFC normalization changes 55% of diacritized lines and breaks prefix caches.
  - Streaming: Qwen emits partial-UTF-8 tokens on about 2-2.6% of diacritized output.
  - Its Appendix B script B.4 tests streaming truncation "against a live endpoint." This is the only endpoint-level Arabic check found anywhere.
  - [GitHub h9-tec/LLM-Inference-Handbook-Vol2](https://github.com/h9-tec/LLM-Inference-Handbook-Vol2)
- Diacritics hurt accuracy, per EACL 2026 figures cited in the same handbook: Llama 3.1 ArabicMMLU 56.2 to 42.5, Jais AraTrust 78.7 to 56.5. — [GitHub handbook (citing EACL 2026)](https://github.com/h9-tec/LLM-Inference-Handbook-Vol2)

### Inferences
- The benchmark layer is crowded and well-funded by sovereign labs: TII, Inception/MBZUAI, HUMAIN/SDAIA, QCRI and Stanford-plus-Arabic.AI. Building "yet another Arabic leaderboard" would be a losing move. These benchmarks are instead the free test content a conformance product would run. A paid product's value is the harness: same prompts, same decoding, reference vs. served, statistical tests, layer attribution. Licensing (blind sets like AraGen and BALSAM cannot be reused) and judge-cost are real issues.
- The strongest public evidence for the pitch is (a) Cohere's finding that automatic metrics understate multilingual quantization damage and (b) the handbook's Arabic-specific numbers. Peer-reviewed, Arabic-specific Q4-vs-FP16 results for Jais, ALLaM, Fanar or Karnak appear not to exist. Publishing them would give the founder credibility.
- Dialect-shift findings (SalamahBench, ArabCulture-Dialogue, Mizan, the non-prestige dialect paper) suggest a conformance suite should report per-dialect deltas rather than one Arabic score. Aggregates hide failures.

### Gaps
- Could not confirm whether OALL, AraGen or BALSAM were updated or deprecated in H2 2026 (HF unreachable; no 2026 OALL announcement found).
- ALARB (Arabic legal benchmark named in the brief) did not appear in any search result. Unconfirmed.
- Affiliations of QIMMA, the Arabic BFCL paper and SalamahBench authors could not be confirmed (abstract pages omit them). QIMMA's author list overlaps with TII Falcon researchers, but that is unverified here.
- No dedicated 2026 Arabic long-document benchmark was found beyond LC-Eval and SILMA's 4-question long-context category (absence of evidence from one search, not proof).
- Scale's Arabic leaderboard launch date and current top models are unknown (page unreachable).
- The "Fanar-Sadiq" benchmark on QCRI's HF org was named in a snippet but its content is unknown. — [QCRI HF (snippet)](https://huggingface.co/QCRI)

## Q3. Which academic groups are active in Arabic NLP evaluation, and are there spinouts?

### Takeaway
Arabic LLM evaluation research is concentrated in a few places:
- MBZUAI: Fajri Koto's group and the Institute of Foundation Models.
- NYU Abu Dhabi: Nizar Habash and the CAMeL Lab.
- QCRI/HBKU, Qatar: Fanar.
- TII, Abu Dhabi: Falcon, OALL compute, likely QIMMA.
- UBC: Muhammad Abdul-Mageed, linked to Invertible AI.
- HUMAIN/SDAIA/KSU in Riyadh.
- Newer national efforts: Egypt's Karnak and Iraq's Mizan team.

None was found working on quantization or serving conformance for Arabic. Invertible AI (UBC-linked) is the only plausible company spinout seen, and its business is unconfirmed.

### Cited Findings
- **MBZUAI**: ArabicMMLU, ArabCulture and ArabCulture-Dialogue (Koto's group). It is a co-builder of Jais 2 via its Institute of Foundation Models and a co-launcher of AraGen. — [MBZUAI ArabCulture](https://mbzuai.ac.ae/news/measuring-cultural-commonsense-in-the-arabic-speaking-world-with-a-new-benchmark/); [MBZUAI Jais 2](https://mbzuai.ac.ae/news/inception-cerebras-and-mbzuai-release-jais-2-the-next-generation-of-the-worlds-leading-arabic-open-weight-llm/)
- **NYU Abu Dhabi**: Nizar Habash co-authored DialectalArabicMMLU (LREC 2026). MedArabiQ (2025) is also NYUAD work. — [LREC 2026](https://preview.aclanthology.org/ingest-lrec/2026.lrec-main.251/); [MedArabiQ](https://arxiv.org/html/2505.03427v2)
- **QCRI / Hamad Bin Khalifa University (Qatar)**: Fanar 2.0 (Mar 2026) was "built and operated at QCRI … with no dependency on external AI providers." It reports +7.3 on ArabicMMLU over Fanar 1.0. QCRI's HF org hosts open benchmarks including Fanar-Sadiq. — [arXiv 2603.16397](https://arxiv.org/pdf/2603.16397); [Fanar 1 paper](https://alt.qcri.org/~ndurrani/pubs/fanar.pdf); [QCRI HF (snippet)](https://huggingface.co/QCRI)
- **TII (Abu Dhabi)**: supplied OALL compute, released Falcon-H1-Arabic (Jan 2026), and wrote the Arabic eval survey and QIMMA (overlapping authors, see Q2). — [TII OALL page](https://www.tii.ae/node/3080); [Falcon-H1-Arabic blog (snippet)](https://huggingface.co/blog/tiiuae/falcon-h1-arabic)
- **UBC Deep Learning & NLP group (Abdul-Mageed)**: Dolphin, Octopus, Peacock, Swan/ArabicMTEB. Later papers list a dual affiliation "UBC, Invertible AI." The Peacock repo is headed "The University of British Columbia, Invertible AI." — [arXiv 2411.01192](https://arxiv.org/html/2411.01192v2); [GitHub UBC-NLP/peacock](https://github.com/UBC-NLP/peacock)
- **HUMAIN / SDAIA / King Saud University**: AraEval (EMNLP 2025), LC-Eval. — [AraEval](https://aclanthology.org/anthology-files/pdf/emnlp/2025.emnlp-main.1679.pdf); [LC-Eval](https://arxiv.org/html/2510.16783v1)
- **Iraq**: the Mizan authors are affiliated with the University of Misan and the PM's Office National Team for the Iraqi LLM. — [arXiv 2609.13980](https://arxiv.org/pdf/2609.13980)
- **Saudi "Tahakom"** published an end-to-end Arabic LLM recipe paper, another sovereign or state-linked model builder. — [arXiv 2510.13481](https://arxiv.org/pdf/2510.13481)
- **Arabic NLP venues**: ArabicNLP 2026 accepted a paper on "Optimizing Inference Cost for Arabic–English Mathematical Reasoning in LLMs." This is inference cost, not conformance, but it shows inference-side Arabic work is starting to appear. — [ACL Anthology](https://aclanthology.org/2026.arabicnlp-main.13/)

### Inferences
- Academia supplies the content of Arabic evaluation (benchmarks, dialect sets) and is a natural partner. Collaborating on a "quantization and serving robustness" track (for example, a shared task at ArabicNLP 2027) would be a cheap way for the founder to gain credibility and set the de facto standard before an incumbent does.
- The overlap with TII and the QIMMA authors (quality-assured leaderboard, per-sample outputs released) makes that group the most likely academic team to add "same model, different precision or provider" comparisons. That would be partner-or-competitor territory.

### Gaps
- Could not search KAUST, AUC, Cairo University, Nile University or the CAMeL Lab's own 2026 publication lists (budget exhausted).
- Invertible AI: founding date, funding and product are unknown.
- No evidence was found of an eval-focused spinout from MBZUAI, NYUAD or QCRI. This was not exhaustively checked.

## Q4. Do government or standards bodies in the region run or mandate AI testing labs, certifications, benchmarks or sandboxes?

### Takeaway
Yes, and the trend is accelerating in 2026, but it is security- and governance-led, not Arabic-language-quality-led.
- **UAE**: a National AI Test and Validation Lab has been operating since May 2026. It issues a national certification mark and is run under the Cyber Security Council with Cisco and Open Innovation AI. Its six assessment areas do not include Arabic linguistic fidelity.
- **Egypt**: its March 2026 governance framework reportedly gives ITIDA the TEVV role and the power to accredit private audit firms. That is the single most relevant formal channel for a Cairo-based founder.
- **Saudi Arabia**: SDAIA's draft Responsible AI Policy (consultation Apr 2026, per secondary sources) includes a regulatory sandbox for testing and certification.
- **Abu Dhabi DoH**: requires pre-deployment validation of healthcare AI against benchmarks.

### Cited Findings

**UAE**
- On 4 May 2026 the UAE Cyber Security Council, Cisco and Open Innovation AI announced the National AI Test and Validation Lab.
  - Purpose: "test, validate, and certify AI models, agents, and applications."
  - Six assessment areas: model security, threat defence, data integrity, supply-chain security, agent autonomy and regulatory compliance.
  - Standards: UAE cybersecurity mandates, ISO 42001, MITRE ATLAS, NIST AI RMF and OWASP.
  - Passing systems receive a "national certification mark."
  - Cisco supplies NVIDIA-GPU infrastructure. Open Innovation AI supplies orchestration and automated testing (OI AI Security with Cisco AI Defense).
  - It expects to scale to "tens of thousands of AI agents annually."
  - [Zawya](https://www.zawya.com/en/press-release/companies-news/uae-cyber-security-council-cisco-and-open-innovation-ai-establish-national-ai-test-and-validation-lab-c1pp8stz); [WAM (snippet)](https://www.wam.ae/en/article/c01kgfl-uae-cyber-security-council-cisco-open-innovation); [TechAfrica News](https://techafricanews.com/2026/05/05/uae-launches-national-ai-test-and-validation-lab-for-secure-ai-deployment/); [Inc Arabia](https://en.incarabia.com/uae-cyber-security-council-unveils-first-national-lab-to-certify-ai-models-and-agents-851620.html); [Open Innovation AI](https://openinnovation.ai/?p=8212); [WAM Arabic (snippet)](https://www.wam.ae/ar/article/3c0fmdz1-الأمن-السيبراني-وسيسكو-وأوبن-إنوفيشن-إيه-يطلقون)
- Commentary describes the lab as turning agentic AI into "a certification market" (blog, opinion). — [AiRK blog, Aug 2026](https://airk.ae/blog/2026-08-08-uae-ai-test-validation-certification-market)
- TDRA is supporting the ITU "AI for Good Sandbox" in the UAE for developing, testing and evaluating AI solutions against international standards. A kick-off and capacity-building week was scheduled for 19-22 Oct 2026. — [TDRA press release 2026](https://tdra.gov.ae/en/media/press-release/2026/ai-for-good); [ITU AI for Good event](https://aiforgood.itu.int/event/from-connectivity-to-intelligence-uae-capacity-building-week/)
- Secondary legal blogs say a new UAE "Artificial Intelligence and Data Authority" was approved on 14 June 2026. It would consolidate the AI Office, TDRA's digital-government sector and the UAE Data Office. Another blog describes a "UAE AI Act" with an AI regulatory sandbox. These conflict and are unverified. — [Ahli Law (secondary)](https://ahlilaw.com/blog/ai-regulation-uae-laws-authorities.html); [AI Law Guide (secondary)](https://ailawguide.org/blog/uae-artificial-intelligence-regulations-explained-2026-guide-3840828626886645338); [digitaldubai.ai (doubtful)](https://www.digitaldubai.ai/dubai-updates/dubai-ai-act-2026-comprehensive-guide)
- **Abu Dhabi DoH**: its Responsible AI Standard (law-firm guide dates it to 2025) says, at 3.1.3.1.1: "AI models shall undergo rigorous validation against established performance benchmarks before deployment." Cybersecurity falls under ADHICS. The 2018 DoH AI policy required "certification by recognised international agencies … and auditable validation." In Oct 2026 DoH published an AI Clinician Framework for research inside a "living lab." — [DoH standard PDF](https://www.doh.gov.ae/-/media/B84FF5DD027846699C51F36C439A580F.ashx); [IBA](https://www.ibanet.org/ai-healthcare-regulation-uae); [Al Tamimi 2018](https://www.tamimi.com/news/new-policy-on-artificial-intelligence-in-healthcare-issued-by-the-department-of-health-abu-dhabi); [WAM AI Clinician Framework](https://www.wam.ae/en/article/17hh7ki-doh-publishes-clinician-framework-guide)
- The UAE Central Bank's 2024 AI guidelines for financial services cover governance, explainability and human oversight (secondary, Medium analysis). — [Medium](https://medium.com/agentic-ai-systems-and-the-future-ahead/eys-100-000-agent-ambition-kpmg-s-trust-first-pwc-s-scale-first-three-governance-philosophies-63c1593a8ea0)

**Saudi Arabia**
- SDAIA's instruments are the AI Ethics Principles (2023), Generative AI Guidelines (2024) and an AI Adoption Framework, all non-binding. SDAIA itself has been ISO 42001 certified since July 2024. — [Modulos ME compliance guide](https://www.modulos.ai/middle-east-ai-regulations/)
- Secondary sources say SDAIA opened consultation on a draft Responsible AI Policy in April 2026. It has four risk tiers and includes a regulatory sandbox for controlled testing and certification. They also mention a National AI Risk Management Framework (SDAIA-P145) and AI service-provider accreditation via the National Data Governance Platform. None of this was verified against sdaia.gov.sa. — [Allainews](https://allainews.net/saudi-arabia-ai-regulation/); [Complyan](https://complyan.com/sdaia-and-ai-governance-in-saudi-arabia-building-responsible-ai-at-national-scale/); [Genesis Human Experience](https://genesishumanexperience.com/2026/09/29/the-fine-print/)
- SDAIA, through HUMAIN-, SDAIA- and KSU-authored AraEval, and the King Salman Global Academy (Balsam Index) are both associated with Arabic benchmarking (see Q2). — [AraEval](https://aclanthology.org/anthology-files/pdf/emnlp/2025.emnlp-main.1679.pdf); [HF OALL v2 blog (snippet)](https://huggingface.co/blog/leaderboard-arabic-v2)

**Egypt**
- Egypt launched Karnak, its national sovereign LLM, in Feb 2026 at Ai Everything MEA, hosted by MCIT and ITIDA. Apps include an Arabic-language and history tutor and a legal assistant. — [ITIDA press release](https://itida.gov.eg/English/PressReleases/Pages/egypt-national-ai-karnak-llm-launch-Ai-Everything-MEA-2026.aspx)
- ITIDA's CEO said Karnak is the highest-ranked Arabic LLM in the 30-80B range (claim). An analysis says the release gives claims without enough technical evidence to verify them independently. — [Fast Company ME](https://fastcompanyme.com/technology/can-egypt-emerge-as-a-regional-ai-hub-and-what-will-it-take-to-scale/); [The Pundit, May 2026](https://thepundit.org/2026/05/06/the-new-arab-llm-race-sovereign-ai-and-the-limits-of-gulf-egyptian-ambition/)
- The "Guide to Egypt's National AI Governance Framework" (National Council for AI, March 2026) reportedly assigns ITIDA responsibility for technical evaluation, verification and validation (TEVV) and for accrediting private audit firms. ECRAI under MCIT operationalizes the framework. Egypt's National Generative AI Guidelines cover pre- and post-deployment testing, including safety, misuse and red-teaming. Both come from search snippets; the PDFs on ai.gov.eg could not be fetched. — [Governance framework guide PDF (snippet)](https://ai.gov.eg/SynchedFiles/ar/Resources/Guide%20to%20Egypt%E2%80%99s%20National%20AI%20Governance%20Framework.pdf); [GenAI guidelines PDF (snippet)](https://ai.gov.eg/SynchedFiles/ar/Resources/EGYPT%20National%20Guidlines%20for%20Generative%20AI.pdf)
- SalamahBench already evaluates Karnak 1 alongside Fanar 2 and ALLaM 2. — [arXiv 2603.04410](https://arxiv.org/abs/2603.04410)

**Qatar and Iraq**
- Qatar's Fanar is built and operated in-house at QCRI/HBKU (see Q3). No Qatar NCSA or MCIT AI testing or certification program was found. — [arXiv 2603.16397](https://arxiv.org/pdf/2603.16397)
- Iraq is building a national LLM, with a PM's Office team behind the Mizan benchmark. — [arXiv 2609.13980](https://arxiv.org/pdf/2609.13980)

### Inferences
- The UAE lab is the biggest potential blocker and channel. If certification there becomes expected for government or critical-sector deployments, Arabic fidelity could be added as a seventh area. Open Innovation AI, which builds the automated testing software, would be the natural builder of that, ahead of an outside startup. The founder should approach it as a partner or supplier ("Arabic conformance module for the national lab") rather than compete with it.
- Egypt's TEVV and accredited-audit-firm model is the most direct opening for a Cairo-based company. Becoming one of the first ITIDA-accredited technical auditors, or supplying Arabic test tooling to them, turns a regulator into a distribution channel. It also helps tie Karnak's claims to verifiable evidence. This depends on the framework text, which was not fetched; verify it.
- Healthcare (DoH's pre-deployment validation requirement) is a regulated vertical where "the served model still meets the validated benchmark" is a compliance need. But clinical validation goes well beyond language conformance.

### Gaps
- Could not verify whether the UAE lab's certification is mandatory for any sector, its pricing, or whether it tests Arabic language at all. The press materials found do not mention Arabic.
- Could not fetch Egypt's framework PDFs to confirm the exact TEVV and accreditation wording or timelines.
- SDAIA's draft policy text was not read from a primary source.
- Dubai DHA, Qatar MCIT/NCSA, Saudi CST, Saudi Ministry of Health and SFDA AI-device rules were not checked (budget exhausted).

## Q5. Has anyone launched "provider/endpoint verification for Arabic" or "multilingual endpoint accuracy"?

### Takeaway
No such product or study was found in English or Arabic searches. General provider-auditing research exists: Model Equality Testing (31 endpoints, 9 providers) and DiFR (Llama 3.1 8B providers against bf16). Generic multilingual LLM-as-judge services exist (Appen), as do generic endpoint test tools with a multilingual category (Trooper.AI). The only Arabic endpoint-level test artifact found is a script in an open-source handbook (h9-tec, B.4 streaming-truncation test). As of the searches run, the "Arabic Endpoint Accuracy" niche looks unclaimed. It is also easy to copy for Artificial Analysis or OpenRouter, both of which the brief notes already run English-only endpoint checks.

### Cited Findings
- "Model Equality Testing: Which Model Is This API Serving?" ran statistical tests on 31 commercial endpoints serving Llama models across nine providers. Some were "further from the reference weights than if the provider had substituted an entirely different language model." It is not Arabic-specific. — [arXiv 2410.20247](https://arxiv.org/pdf/2410.20247)
- DiFR audited public Llama 3.1 8B providers against local bf16 references. It notes divergence can come from degraded inference (heavy quantization) or from benign spec differences such as tokenizers or chat templates. That is exactly the layer-attribution problem the founder wants to solve. Not Arabic-specific. — [arXiv 2511.20621](https://arxiv.org/pdf/2511.20621)
- Trooper.AI offers a free browser-based benchmark of 25 parallel tests against any OpenAI-compatible endpoint, including a multilingual category. Results are "indicative, not absolute." — [Trooper.AI](https://www.trooper.ai/llm-quality-benchmark)
- MELT (stair-lab) is an open-source multilingual evaluation toolkit that supports several deployment types. — [GitHub stair-lab/melt](https://github.com/stair-lab/villm-eval)
- Appen's managed multilingual LLM-as-a-Judge service uses locale-specific judging; see Q1. — [Appen](https://www.appen.com/whitepapers/multilingual-llmaaj-managed-service)
- h9-tec handbook script B.4 sends diacritized prompts with odd `max_tokens` values to a live OpenAI-compatible endpoint and flags U+FFFD or prompt leakage. Its Part V has no provider endpoint audit. — [GitHub h9-tec handbook](https://github.com/h9-tec/LLM-Inference-Handbook-Vol2)
- Arabic-language searches (for example اختبار نماذج الذكاء الاصطناعي باللغة العربية تقييم) returned only model leaderboards (AraGen, HELM Arabic, SILMA ABL), an Arabic newsletter and blog comparisons. No endpoint or provider verification offering appeared. — [ENN on AraGen](https://enn.ae/%D8%A5%D9%86%D8%B3%D8%A8%D8%B4%D9%86-%D9%88%D8%AC%D8%A7%D9%85%D8%B9%D8%A9-%D9%85%D8%AD%D9%85%D8%AF-%D8%A8%D9%86-%D8%B2%D8%A7%D9%8A%D8%AF-%D9%84%D9%84%D8%B0%D9%83%D8%A7%D8%A1-%D8%A7%D9%84%D8%A7%D8%B5/); [Arabic.AI research](https://arabic.ai/ar/research/); [silma.ai/arabic](https://silma.ai/arabic)
- Qualcomm AI Hub lists G42 as a model maker, and Tarjama has an MoU to run Arabic models on Qualcomm infrastructure. Arabic models are being prepared for compressed, on-device or edge serving, which is a natural place for conformance checks. — [Qualcomm AI Hub G42 page](https://aihub.qualcomm.com/model-makers/g42); [Qualcomm/Tarjama MoU (snippet)](https://ae.linkedin.com/in/charleschebli)

### Inferences
- The gap is real but thin. The hard parts are already published: statistical equality tests and inference-verification methods. A well-resourced player could add Arabic in weeks: Artificial Analysis by adding Arabic sets to its Endpoint Accuracy Index, OpenRouter via Exacto, or Arabic.AI/Stanford via a HELM "endpoint mode."
- The founder's defensible edge is not the idea of checking endpoints. It is native-speaker-built dialect, code-switch and Arabic-tool-call gold sets; layer diagnosis (tokenizer, chat template, Unicode normalization, JSON escaping, quantization calibration, KV-cache or speculative decoding); and regional regulatory positioning (Egypt TEVV, UAE lab, DoH).
- The handbook's failure modes (JSON escaping inflating Arabic tool-call tokens up to 19x, NFC breaking caches, partial-UTF-8 streaming, English-calibrated quantization) are a ready-made diagnostic taxonomy. They map directly onto "which layer broke it."

### Gaps
- Could not check whether Artificial Analysis, OpenRouter, Moonshot or the listed monitoring tools (TrackLLM, ModelWatch, Correctover, Folkbench) have added Arabic since Nov 2026 (search budget exhausted).
- LinkedIn and press-release sweeps for "multilingual endpoint accuracy" were limited to one English and one Arabic query. A small stealth player could have been missed.
- The author of the h9-tec handbook could not be identified. It could be a future competitor or collaborator.

## Q6. Threat assessment per overlapping player

### Takeaway
No direct competitor was found for Arabic deployment and endpoint conformance. The main threats are fast-follow risk from well-funded adjacent players and capture of the "certification" frame by government-backed labs:
- Arabic.AI with Stanford HELM
- Artificial Analysis and OpenRouter (out of region)
- Open Innovation AI via the UAE national lab
- TII/QIMMA or Inception/AraGen adding an endpoint mode

Most of the region's sovereign model builders are natural customers or design partners, because they ship quantized and provider-served versions without public Arabic conformance evidence: HUMAIN/ALLaM, G42/Jais, TII/Falcon-Arabic, QCRI/Fanar, ITIDA/Karnak, Iraq.

### Cited Findings
- Sovereign Arabic models in 2026 include Jais 2 (Inception, Cerebras, MBZUAI), ALLaM 34B (HUMAIN), Falcon-H1-Arabic (TII), Fanar 2.0 (QCRI) and Karnak (Egypt/ITIDA). Iraq's national LLM is in progress. — [WAM Jais 2](https://www.wam.ae/en/article/bn4kwsw-inception-cerebras-mbzuai-release-jais); [HUMAIN](https://www.humain.ai/en/humain-iq); [TII Falcon-H1-Arabic (snippet)](https://huggingface.co/blog/tiiuae/falcon-h1-arabic); [arXiv Fanar 2.0](https://arxiv.org/pdf/2603.16397); [ITIDA Karnak](https://itida.gov.eg/English/PressReleases/Pages/egypt-national-ai-karnak-llm-launch-Ai-Everything-MEA-2026.aspx); [Mizan](https://arxiv.org/pdf/2609.13980)
- No public Q4-vs-FP16 ArabicMMLU numbers exist for Jais, ALLaM or Fanar, per a 2026 compilation. — [GitHub h9-tec handbook](https://github.com/h9-tec/LLM-Inference-Handbook-Vol2)
- Karnak's ranking claims lack independently verifiable technical evidence. — [The Pundit](https://thepundit.org/2026/05/06/the-new-arab-llm-race-sovereign-ai-and-the-limits-of-gulf-egyptian-ambition/)

### Inferences
Threat matrix (judgment based on the findings above; funding figures only where sourced):

| Player | What they do (Arabic eval relevance) | Funding / backing | Overlap with "Arabic deployment conformance" | Threat classification |
|---|---|---|---|---|
| Arabic.AI (Tarjama), Dubai | Arabic LLM vendor; co-built HELM Arabic and HELM Arabic Enterprise with Stanford; tops its own benchmark | $15M Series A (Global Ventures lead); undisclosed HUMAIN strategic investment (Sep 2026) | Medium: owns benchmark infrastructure, could add endpoint mode; conflicted as a model vendor | Fast-follow competitor; also a potential customer (Qualcomm edge deployments) and acquirer |
| Open Innovation AI + Cisco (UAE National AI Test & Validation Lab) | Automated AI security and agent testing; national certification mark | Government-backed (Cyber Security Council); Cisco | Medium-low now (security, not language); high if Arabic fidelity is added | Potential blocker or channel; best approached as partner or supplier |
| Artificial Analysis / OpenRouter (out of region) | English-only endpoint accuracy (per brief) | VC-backed (not researched here) | High if they add Arabic sets | Most likely fast follower; possible acquirer or data partner |
| SILMA AI | Arabic models; ABL leaderboard and tool runnable on custom APIs | Not found | Medium-low: free partial substitute, no layer diagnosis | Partner (content) or minor competitor |
| Bayanat Labs, Riyadh | Arabic LLM eval and dialect/Arabizi red-teaming services (human) | Not found | Medium-low: model-level, services-led | Competitor for KSA enterprise eval budgets; potential partner for human gold labels |
| Inception / G42 / Core42 | AraGen and Arabic IFEval leaderboards; Jais 2; InceptionClaw readiness assessment | G42 (sovereign-scale) | Low-medium | Customer (Jais quantized or served variants); possible acquirer |
| TII (Falcon, OALL compute, QIMMA authors) | Leaderboards and quality-assured eval; Falcon-H1-Arabic | Abu Dhabi government | Low-medium; most likely academic group to add precision or provider comparisons | Partner or customer |
| HUMAIN (PIF) | ALLaM; AraEval; LC-Eval; invests in Arabic.AI | PIF | Low as competitor | Customer or acquirer; strategic for KSA access |
| QCRI / Fanar | Sovereign model; open benchmarks | Qatar Foundation / HBKU | Low | Customer or partner |
| ITIDA / Egypt MCIT (Karnak; TEVV and audit-firm accreditation) | Regulator plus model owner | Government | Low as competitor | Accreditation channel and anchor customer; most relevant for a Cairo founder |
| Abu Dhabi DoH | Pre-deployment validation mandate for health AI | Government | Indirect | Demand driver; regulated vertical |
| SDAIA (draft RAI policy, sandbox) | Governance, sandbox, benchmarks via partners | Government | Indirect | Possible gatekeeper; sandbox participation route |
| Scale AI / Toloka / Appen / OneForma | Human Arabic eval and leaderboards; multilingual LLM judge | Large global vendors | Low (human, model-level) | Suppliers or acquirers |
| aiXplain | Gated Arabic LLM benchmark reports (2025), now speech | Not found | Low | Minor competitor in "benchmark reports" |
| AI Astrolabe; AI Taggers; ITSEC; RedHunt | Arabic safety red-teaming (ASAS); dialect safety annotation; AI security testing | Not found | Low (safety, not fidelity) | Adjacent; possible partners for a safety module |
| Big Four (PwC ME, Deloitte, EY, KPMG); SGS | Governance and ISO 42001 assurance; PwC exclusive AI partner LEAP 2026 | Incumbents | Low technically; high on owning the client relationship | Channel or reseller; or blocker by bundling |
| UBC/Invertible AI, MBZUAI, NYUAD CAMeL, QCRI academics | Benchmarks and dialect datasets | Academic | Low | Partners (content, credibility, shared tasks) |
| h9-tec handbook author (unknown) | Arabic serving failure-mode taxonomy plus scripts | Unknown | Medium on know-how | Potential collaborator or competitor; identify |

- Overall: the idea occupies an empty commercial niche, but a narrow and easily copied one. The defensible assets are (1) Arabic gold sets for dialects, code-switching, tool calls and long documents, built by native speakers; (2) layer-attribution diagnostics; (3) a regulatory foothold (Egypt TEVV accreditation, UAE lab supplier, DoH). Speed to publish credible Arabic Q4-vs-FP16 and provider-diff results on Jais, ALLaM, Fanar and Karnak would likely matter more than product breadth.

### Gaps
- Funding for SILMA, Bayanat Labs, AI Astrolabe, aiXplain (recent), Open Innovation AI and Invertible AI was not found in this research pass.
- Whether any sovereign model builder already runs internal quantization and serving conformance before distributing compressed variants could not be determined from public sources.
- Customer willingness to pay (enterprise buyers in KSA, UAE and Egypt) was outside the scope of sources found.

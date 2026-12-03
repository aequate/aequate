# Gulf and Egypt: buyers, deployments, regulation, and procurement for Arabic AI assurance (as of December 2026)

Method note: these notes come from 36 web searches in extended mode, run on 2026-12-03. Two attempts to fetch primary regulator documents failed because the hosts were outside the session's allowed network: the CBUAE rulebook (rulebook.centralbank.ae) and the Abu Dhabi DoH standard (doh.gov.ae). After that the shared web-search budget ran out, so several sub-questions could not be closed; they are listed under Gaps. Many results came from secondary trackers and vendor blogs. Source quality is tagged inline: [primary] = government or company; [law firm]; [press]; [secondary] = tracker, consultancy or vendor blog. Treat [secondary] items as leads, not facts.

## 1. Who deploys LLMs for Arabic speakers at scale, and on what infrastructure (self-hosted, open-weight, quantized, own inference clouds)?

### Takeaway
Arabic LLM deployment at national scale is concentrated in a few state-backed players. The main ones are HUMAIN (Saudi Arabia), G42 with OpenAI (UAE), QCRI's Fanar (Qatar), Egypt's AIC/ITIDA with Karnak, and stc. Nearly all of them self-host on in-country inference stacks, often on non-Nvidia accelerators (Groq LPUs, SambaNova), and several serve open-weight models (gpt-oss, Llama 405B, ALLaM-7B, Fanar-2-27B, Falcon-H1 Arabic). In principle that is the exact setting where serving a model can drift from its full-precision reference. However, no public incident specifically about quantization or serving-stack degradation of Arabic quality was found. The only quality complaints found are anecdotal user complaints about HUMAIN Chat.

### Cited Findings
**Saudi Arabia: HUMAIN (PIF-owned) and SDAIA**
- HUMAIN was launched as a PIF company in May 2025 — [Wikipedia: Humain](https://en.wikipedia.org/wiki/Humain).
- HUMAIN Chat, built on the ALLaM model, launched on 25 August 2025 at the Arab AI Forum — [Tanmeya](https://www.tanmeya.com.sa/article/saudi-launches-arabic-first-humain-chat-powered-by-allam-at-the-arab-ai-forum). [secondary]
- ALLaM 34B is the flagship. It is served only through HUMAIN Chat (chat.humain.ai), with no public API and no released weights. A smaller ALLaM 7B Instruct preview has open weights on Hugging Face under a research license, and ALLaM variants are on IBM watsonx and Azure AI Foundry — [lmmarketcap ALLaM report](https://lmmarketcap.com/reports/allam). [secondary]
- A HUMAIN page says ALLaM 34B is "fully hosted and operated in Saudi Arabia" — [HUMAIN IQ page](https://www.ishgfesfe.humain.ai/en/humain-iq/). [primary, though the URL uses an unusual subdomain]
- Provenance is contested. One analysis says the 34B model was developed by SDAIA rather than HUMAIN and derives from Meta's Llama-2. This is unverified — [lmmarketcap](https://lmmarketcap.com/reports/allam); [oai.sa](https://oai.sa/blog/saudi-ai-2026). [secondary]
- HUMAIN has a newer multimodal model, HUMAIN M3, in limited preview. Its Arabic benchmark claims come from the vendor and have not been independently verified — [WaveSpeed review](https://wavespeed.ai/blog/ai-models/humain-m3-review/). [secondary]
- Secondary analyses report that in August 2026 HUMAIN announced a partnership or intent to bring ALLaM to Microsoft Foundry and the Microsoft 365 Copilot ecosystem, and that HUMAIN has model partnerships including Cohere — [vision2030.ai: HUMAIN model deals](https://vision2030.ai/analysis/humain-ai-model-partnerships/). [secondary; the search summary did not make clear which page made the Microsoft claim]
- HUMAIN plans a unified platform that orchestrates enterprise access to multiple frontier models — [Arab Founders](https://arabfounders.net/en/humain-ai-orchestration-platform-frontier-models/). [secondary]
- **Inference stack (Groq):**
  - Groq was named an official inference provider for HUMAIN in May 2025 — [Semafor](https://www.semafor.com/article/05/13/2025/saudis-new-ai-firm-picks-us-chipmaker-groq-for-inference). [press]
  - Groq secured $1.5bn from Saudi Arabia, and a Groq executive said the Dammam site does inference only, "no training whatsoever" — [DCD](https://www.datacenterdynamics.com/en/news/groq-secures-15bn-from-saudi-arabia-to-expand-ai-inference-infrastructure-in-the-region/). [press]
  - IDC describes it as Groq's largest EMEA inference deployment — [IDC](https://my.idc.com/getdoc.jsp?containerId=META53348725&pageType=PRINTFRIENDLY).
  - A Groq reseller page says the Dammam facility powers HUMAIN's inference services, including HUMAIN One, and served OpenAI's open-weight gpt-oss models locally "on day one" — [Al-Jammaz Groq vendor page](https://www.al-jammaz.com/vendors/groq). [promotional]
- **HUMAIN ONE:**
  - Announced on 4 May 2026 as an enterprise generative-AI "operating system" for building and governing agents — [vision2030.ai](https://vision2030.ai/analysis/humain-one-aws-saudi-ai-operating-system/). [secondary]
  - Reportedly available on AWS Marketplace. HUMAIN revenue is described as "largely pre-operational," with an early SAR 1.88bn design-and-build contract — [akta.pro profile](https://akta.pro/company-profiles/0003rdb/humain). [secondary]
- **Data centers:**
  - HUMAIN broke ground on two 100 MW sites in Riyadh and Dammam, with first capacity targeted for Q2 2026 — [DCD](https://www.datacenterdynamics.com/en/news/humain-breaks-ground-two-data-centers-with-first-facilities-expected-to-go-live-in-q2-2026/).
  - A September 2026 tracker still lists both sites as under construction, with no published operational milestone — [vision2030.ai status](https://vision2030.ai/analysis/humain-data-centers-riyadh-dammam-status/). [secondary]
- **AWS and xAI:**
  - AWS and HUMAIN plan an "AI Zone" in Riyadh with up to 150,000 accelerators (NVIDIA GB300 and Trainium) — [BusinessWire](https://www.businesswire.com/news/home/20251119637708/en/Tanuja).
  - At LEAP 2026 the plan was restated as up to 50 MW in the first AI Zone by 2028. An xAI–HUMAIN facility was announced at 50 MW scaling to 500 MW, with no timeline — [Startup Fortune](https://startupfortune.com/saudi-arabia-pledges-over-15-billion-in-ai-deals-at-leap-2026-in-riyadh/). [secondary]
- **stc:** In February 2025, stc Group (via stc.AI) launched an "LLM sovereign cloud" on SambaNova hardware. It runs Llama 3.1 405B, offers "stc Enterprise GPT," and lets sovereign entities fine-tune on private data — [Developing Telecoms](https://developingtelecoms.com/telecom-technology/telecom-cloud-virtualization/18013-saudi-llm-sovereign-cloud-platform-launched-by-stc-group.html); [TechAfrica News](https://techafricanews.com/2025/02/18/stc-group-unveils-saudi-arabias-first-sovereign-ai-cloud-for-enterprise-innovation/). [press; 2025, so older]

**UAE: G42, OpenAI, Stargate UAE, TII**
- OpenAI's May 2025 "OpenAI for Countries" deal with the UAE made the UAE the first country to "enable ChatGPT nationwide." It also launched a 1 GW Stargate UAE cluster in Abu Dhabi, with 200 MW expected live in 2026 — [OpenAI: Introducing Stargate UAE](https://openai.com/index/introducing-stargate-uae/). [primary]
- A fact-check says "nationwide access" did not mean free ChatGPT Plus for residents — [News24](https://news24online.com/tech/will-chatgpt-subscription-be-free-for-all-uae-residents-following-the-deal-with-openai-all-you-need-to-know-about-fact-check-partnership/572953/). [press]
- In February 2026, OpenAI was in talks with G42 to build a UAE-specific ChatGPT tuned for local language and speech restrictions, aimed at government use — [Semafor](https://www.semafor.com/article/02/06/2026/openai-in-talks-with-abu-dhabis-g42-to-create-specialized-chatgpt-version-for-uae). [press]
- **Stargate UAE status:**
  - A 29 November 2026 explainer says it has seen no official statement confirming the first 200 MW phase is operating — [The UAE Daily](https://theuaedaily.com/2026/11/29/stargate-uae-abu-dhabi-ai-campus-explained/). [secondary]
  - G42 builds the cluster, Khazna leads construction, and OpenAI and Oracle operate it — [vlsi.kr](https://www.vlsi.kr/en/stargate-uae-datacenter-en/). [secondary]
- Core42 (G42) also leases 20 MW in Minneapolis, which is separate from Stargate UAE — [The Next Web](https://thenextweb.com/news/core42-g42-minneapolis-data-center-office-conversion-uae). [press]
- TII's Falcon-H1 Arabic launched on 5 January 2026, using a hybrid Mamba-Transformer architecture. The 7B version reportedly averages 71.47% on the Open Arabic LLM Leaderboard — [PromptQuorum](https://www.promptquorum.com/local-llms/best-arabic-local-llms-2026). [secondary]

**Qatar: QCRI Fanar and QIA's Qai**
- Fanar is developed at QCRI (part of HBKU) and sponsored by MCIT. QCRI pitches it as running in a "fully closed ecosystem" for agencies handling sensitive data — [QCRI Fanar page](https://qcai.qcri.org/research/ai-foundations-systems/fanar-genai-platform). [primary]
- Fanar 2.0 is described as a 27B national generative AI stack, "designed and operated entirely at QCRI" with no outside AI providers — [arXiv 2603.16397](https://arxiv.org/abs/2603.16397); [Middle East AI News](https://www.middleeastainews.com/p/qatar-announces-fanar-20-arabic-ai). [primary/press]
- Fanar-2-27B-Instruct was released openly under Apache 2.0 around March 2026 — [PromptQuorum](https://www.promptquorum.com/local-llms/best-arabic-local-llms-2026). [secondary]
- In late November 2026, QCRI framed Fanar as a base for healthcare AI that talks to patients in their dialects. This was stated as a possibility, not a confirmed rollout — [The Peninsula](https://thepeninsulaqatar.com/article/29/11/2026/qfs-wish-2026-puts-qatar-at-centre-of-global-conversation-on-healthier-and-longer-lives). [press]
- QIA's AI company Qai and Brookfield announced a $20bn AI-infrastructure joint venture on 9 December 2025. Qai's mandate is to develop and operate AI infrastructure and systems in Qatar and abroad — [Brookfield SEC exhibit](https://www.sec.gov/Archives/edgar/data/1937926/000117184325007824/exh_991.htm); [DCD](https://www.datacenterdynamics.com/en/news/qatar-launches-ai-infrastructure-investment-venture-following-ai-company-launch/). [primary/press]

**Egypt: Karnak**
- Karnak, described as Egypt's first sovereign LLM, launched on 11 February 2026. It was built by the Applied Innovation Center (an MCIT affiliate) and ITIDA, launched alongside the "Sia" AI tutor, and claimed to rank first among Arabic LLMs in the 30–40B category. The ranking is a government claim — [Fix the AI Gap](https://fixtheaigap.com/research/education/2026-02-11-egypt-karnak-sia-sovereign-ai-tutor/); [MCIT news](https://mcit.gov.eg/en/Media_Center/Latest_News/News/117415). [primary/secondary]
- A pilot of the Karnak Chat assistant was announced on 23 August 2026. It handles Modern Standard Arabic and Egyptian colloquial, "can run on local data centers when required," and has a free version on Hugging Face — [AIC news](https://www.aic.gov.eg/news/43/); [WAYA](https://waya.media/egypt-launches-karnak-chat-to-advance-arabic-generative-ai-and-digital-sovereignty/). [primary/press]
- In September 2026, Vodafone Business and Cassava launched what they call "Egypt's first national AI factory," which gives Egyptian organisations access to NVIDIA infrastructure — [Sierra Leone Telegraph](https://www.thesierraleonetelegraph.com/egypt-launches-first-national-artificial-intelligence-ai-factory/); [iAfrica](https://iafrica.com/vodafone-egypt-and-cassava-launch-egypts-first-ai-factory-as-cairo-courts-multiple-infrastructure-partners/). [press]

**Arabic quality incidents and complaints**
- App Store and Play Store reviews of HUMAIN Chat report inaccurate or incomplete answers, repetition, refusals ("I am an AI model, I cannot answer you"), slowness, and awkward Arabic UI phrasing — [Apple App Store reviews](https://apps.apple.com/us/app/humain-chat/id6747641024?see-all=reviews). [user reviews]
- An opinion piece says HUMAIN Chat gave vague or irrelevant answers on sensitive topics, while noting that no independent audit of its refusal behaviour has been published — [MENA Unleashed](https://menaunleashed.com/p/saudis-humain-chat-symptom-of-a-multi). [opinion]
- A small study found ChatGPT outperformed HUMAIN Chat on several "Islamic awareness" dimensions — [ResearchGate: AIBIA framework](https://www.researchgate.net/publication/394926421_Benchmarking_Islamic_Awareness_HUMAINChat_ChatGPT_and_the_AIBIA_Framework). [academic, small]

**Who already runs Arabic evaluation (potential competitors or partners)**
- SDAIA and the King Salman Global Academy for Arabic Language run BALSAM, an Arabic LLM benchmark platform with 78 tasks, blind test sets and a leaderboard — [arXiv 2507.22603](https://arxiv.org/html/2507.22603). [academic/primary]
- A 2026 paper (QIMMA) criticises BALSAM: only about 50% of its content is native Arabic and it lacks quality validation — [arXiv 2604.03395](https://arxiv.org/pdf/2604.03395). [academic]
- A survey catalogues the many existing Arabic benchmarks and their gaps — [arXiv 2510.13430](https://arxiv.org/html/2510.13430v2). [academic]

### Inferences
- The deployment pattern suits a "conformance versus reference" product in principle. National models are served on in-country, non-Nvidia inference hardware (Groq LPUs at HUMAIN, SambaNova at stc), open-weight models are served by local providers (gpt-oss on Groq, Llama 405B at stc), and data-residency pressure (see section 3) pushes more inference in-country. Each of these creates a gap between the lab's reference model and what users actually get.
- The biggest sovereign players (HUMAIN/SDAIA, QCRI, TII/G42, AIC) have their own research and evaluation teams, and in SDAIA's case a national Arabic benchmark (BALSAM). They are more likely to build evaluation in-house or partner with academia than to buy from a young foreign vendor. A more plausible buyer set is second-tier deployers that consume these models: banks, government-service platforms, hospitals and telco enterprise arms. Those buyers need independent evidence that "our hosted ALLaM, Fanar, Jais or gpt-oss endpoint is as good in Arabic as the reference."
- The lack of public Arabic-degradation incidents cuts both ways. There is no headline "pain event" to sell against, but problems may also simply be unmeasured. HUMAIN Chat user complaints show Arabic quality is a visible issue, but they cannot be attributed to quantization or the serving stack.

### Gaps
- Whether HUMAIN, stc, G42/Core42 or others serve quantized weights (INT8/FP8/INT4) for Arabic models in production was not found, and neither were any published accuracy deltas.
- Not covered for lack of search budget: Inception/Jais status in 2026, K2 Think, Microsoft–G42 Azure deployments, e& and Ooredoo AI offerings, Aramco Digital, NEOM, Beyon (Bahrain), and Omantel.
- The claimed Stargate UAE "first phase live February 2026" appeared only in a low-reliability source. A November 2026 source says operation has not been officially confirmed.
- A BIS export authorization for G42/Core42 reportedly expires on 6 April 2027. This comes from a single unverified source and is not included as fact.

## 2. Enterprise and government buyers: what AI assistants have banks, telcos, government services, and healthcare launched, and on which models?

### Takeaway
Gulf banks and governments are deploying AI assistants heavily: Abu Dhabi's TAMM handles more than 800–1,100 services, and SNB has an RM copilot. But the underlying models are rarely disclosed, and most visible deployments are built with hyperscaler or Big Tech partners such as Microsoft. Banks are wary of sending customer data to external models, which favours private or sovereign hosting. Egyptian banks are behind in AI maturity.

### Cited Findings
- **TAMM (Abu Dhabi):**
  - TAMM 3.0 (GITEX 2024) put an AI assistant at the centre of the platform, with Arabic and English chat and voice, reportedly covering about 800 services at launch — [DGE Abu Dhabi](https://www.dge.gov.ae/en/news/dge-abu-dhabi-launches-tamm-3); [Gulf News](https://gulfnews.com/uae/ai-assistant-launched-for-800-government-services-in-abu-dhabi-1.104414076). [primary/press]
  - At GITEX 2025, "AutoGov" was added: the assistant completes transactions proactively. Later figures cite more than 1,100 public and private services — [DGE: world's first AI public servant](https://www.dge.gov.ae/en/news/2025-gitex-tamm-4). [primary]
  - Microsoft published a feature on TAMM's AI, which implies a Microsoft/Azure partnership, but the underlying model was not confirmed in results — [Microsoft Source EMEA](https://news.microsoft.com/source/emea/features/tamm-app-abu-dhabi-government-services/). [primary vendor]
  - Abu Dhabi's stated goal is to be the world's first "AI-native government" by 2027 — [Apolitical case study](https://apolitical.co/en/navigator/case-studies/tamm-abu-dhabis-ai-assistant-for-completing-government-services-through-a-single-app). [secondary]
- **UAE government:** the planned UAE-tuned ChatGPT from G42 and OpenAI is aimed at government use — [Semafor](https://www.semafor.com/article/02/06/2026/openai-in-talks-with-abu-dhabis-g42-to-create-specialized-chatgpt-version-for-uae). [press]
- **Gulf banks:**
  - Al Rajhi, QNB and NBK use AI "to varying degrees," without product or model details. The article highlights that banks treat low-risk experiments differently from uses involving customer data — [Euronews, 24 June 2026](https://www.euronews.com/2026/06/24/gulf-banks-want-ai-but-can-they-keep-control-of-customer-data). [press]
  - SNB unveiled "SNB VisionDesk," a generative-AI assistant for relationship managers — reported in [Global Finance](https://gfmag.com/features/gcc-banking-artificial-intelligence-boom/). [press; attribution among the search results not fully certain]
  - A vendor blog claims Emirates NBD, FAB and Mashreq have deployed generative AI bank-wide with Microsoft and Mastercard. This is unverified — [Elchai Group](https://www.elchaigroup.com/blog/ai-in-banking-gcc). [secondary]
  - Dell and NVIDIA are targeting "sovereign AI" for Gulf banking (November 2026) — [The Global Economics](https://www.theglobaleconomics.com/2026/11/17/gulfs-ai-banking/). [secondary]
- **Egyptian banks:**
  - Evident's June 2026 AI Index for Middle East and African banks puts Banque Misr and National Bank of Egypt in the bottom half, citing large unbanked customer bases — [Evident](https://evidentinsights.com/bankingbrief/new-top-ai-banks-in-the-middle-east-africa).
  - NBE's AI team builds ML models and multi-step agents (cash forecasting, document verification) — [The Digital Banker, July 2026](https://thedigitalbanker.com/spotlight-nbe-embeds-ai-across-its-business-lines/).
  - An older (about 2024) NBE–Mastercard agreement covered generative-AI "digital employees" — [International Banker](https://internationalbanker.com/banking/egypt-is-on-the-cusp-of-a-digital-banking-boom/). [press; older]
- **Egypt government:** a legal and regulatory assistant powered by Karnak, for citizens and SMEs, was announced in February 2026 — per search results citing [Fix the AI Gap](https://fixtheaigap.com/research/education/2026-02-11-egypt-karnak-sia-sovereign-ai-tutor/). [secondary]

### Inferences
- The most reachable enterprise buyers are probably regulated Gulf banks (UAE, Qatar) and government-service platforms that run Arabic-facing assistants on hosted or sovereign models. Their incentives are internal model-risk management and regulator expectations (section 3) rather than a legal mandate.
- Because model choice is rarely disclosed and is often bundled through Microsoft, OpenAI, G42 or HUMAIN, the "audit the local inference endpoint against the reference" pitch only fits buyers who actually self-host or use a local inference provider. Buyers consuming Azure OpenAI or ChatGPT Enterprise would need a different pitch, such as Arabic quality regression after model or version changes.
- Egyptian banks' lower AI maturity suggests a small near-term market for Arabic LLM assurance in Egypt.

### Gaps
- No search results on: Al Rajhi, QNB, FAB or Emirates NBD assistant names and models; Tawakkalna, Absher or DubaiNow generative AI; Digital Egypt; or healthcare deployments at SEHA, M42, Saudi MOH or Cleveland Clinic Abu Dhabi. Search budget ran out before these could be targeted.
- No evidence was found on CIB or Banque Misr generative AI chatbots, or on consumer Arabic assistants from Vodafone Egypt, Orange Egypt, e& Egypt or WE.

## 3. Regulation and standards: what requires or encourages AI testing, evaluation, or third-party assurance? (Binding vs voluntary)

### Takeaway
As of December 2026, none of Saudi Arabia, the UAE (federal or Dubai), Qatar or Egypt has an enacted, comprehensive AI law. No regulation found explicitly requires Arabic-language performance testing of LLMs, and none generally mandates third-party AI audits. The closest things to binding testing obligations are sectoral or free-zone rules:
- Abu Dhabi DoH's Responsible AI Standard (healthcare): pre-deployment validation, continuous monitoring, and conformity assessment for high-risk systems.
- DIFC Data Protection Regulation 10: certification of autonomous systems used for high-risk processing, plus a 2026 move to recognise accreditation and certification schemes, possibly enacted.
- Qatar Central Bank's 2024 AI Guideline: risk classification, prior approval for some systems, separate train/validation/test data, and bias checks.
- CBUAE's February 2026 AI guidance note: formally non-binding but supervisory, with vendor audit rights.

Saudi Arabia's draft Responsible AI Policy (consulted April–May 2026) and Egypt's draft AI law (before Parliament) would tighten things but are not in force. ISO/IEC 42001 is spreading through government entities, but no law requires it.

### Cited Findings
**Saudi Arabia**
- **No AI-specific law:** SDAIA's regulations page lists no AI-specific law as of October 2026 — [oai.sa](https://oai.sa/blog/saudi-ai-2026). [secondary]
- **AI Hub Law draft:** issued for consultation in April 2025, but it did not set out an AI regulatory framework and has not been enacted — [CMS AI regulation scanner](https://cms.law/en/int/expert-guides/ai-regulation-scanner/kingdom-of-saudi-arabia). [law firm]
- **Draft Responsible AI Policy (draft, not binding):**
  - Published for consultation on Istitlaa on 3 April 2026; consultation closed 3 May 2026 — [Digital Policy Alert: performance monitoring](https://digitalpolicyalert.org/event/39093-saudi-data-and-artificial-intelligence-authority-closes-consultation-on-draft-responsible-ai-policy-including-performance-monitoring-requirement); [Digital Policy Alert: design requirement](https://digitalpolicyalert.org/event/39048-saudi-data-and-artificial-intelligence-authority-closes-consultation-on-draft-responsible-ai-policy).
  - It includes a performance-monitoring requirement, privacy, transparency and safety by design, and content-moderation provisions, and reportedly a four-level risk tiering (critical, high, limited, low).
  - Al Tamimi notes it would affect all sectors only if issued as a binding policy — [Al Tamimi](https://www.tamimi.com/law_update_articles/ksas-new-ai-adoption-framework-what-you-need-to-know/). [law firm]
- **AI Adoption Framework (2025; guidance):** SDAIA document — [SDAIA AI Adoption Framework PDF](https://sdaia.gov.sa/en/SDAIA/about/Files/AIAdoptionFramework.pdf). A secondary summary says it recommends safety testing, stress and edge-case scenarios, and red-teaming for high-risk AI — [Al Tamimi](https://www.tamimi.com/law_update_articles/ksas-new-ai-adoption-framework-what-you-need-to-know/). [primary/law firm]
- **AI Ethics Principles (voluntary but tiered):** SDAIA document — [SDAIA AI Ethics Principles PDF](https://sdaia.gov.sa/en/SDAIA/about/Documents/ai-principles.pdf). A secondary summary says the risk tier decides whether compliance is "recommended," "required with applicable controls," or "prohibited" — [Ting Saudi](https://www.tingsaudi.com/blog/pre-deployment-review-sdaia-ai-ethics). [primary/secondary]
- **National AI Risk Management Framework (advisory):** described as advisory guidance (SDAIA-P145 v1.0) published April 2026, with a 4×4 likelihood × impact matrix and no penalties — [Modulos](https://docs.modulos.ai/frameworks/saudi-ai-risk-management/index); [CyberArrow](https://www.cyberarrow.io/blog/sdaia-national-ai-risk-management-framework-a-complete-guide/). Another tracker dates a national AI risk-management framework to July 2026 — [Agoujgal](https://agoujgal.com/tracker/saudi-arabia-banking). The date conflict is unresolved. [secondary]
- **SAMA (banking):**
  - No standalone, sector-specific SAMA AI instrument binding on banks was identified. Banks map AI use to existing SAMA and NCA cybersecurity and data controls — [Agoujgal](https://agoujgal.com/tracker/saudi-arabia-banking); [Wattlecorp](https://www.wattlecorp.com/ai-security-risks-in-saudi-banking-sama/). [secondary]
  - SAMA cyber obligations reach banks through SAMA Circular 43045328 (in force since 2021), per the same tracker. [secondary]
- **PDPL draft amendments (draft):**
  - SDAIA published amendments to the PDPL Implementing Regulation on 6 October 2026; consultation closed 5 November 2026 — [Bird & Bird](https://www.twobirds.com/en/insights/2026/japan/saudi-arabia-sdaia-returns-with-a-revised-draft-of-changes-to-the-data-protection-regulations); [Reed Smith](https://www.reedsmith.com/our-insights/blogs/viewpoints/102o5at/sdaia-consults-on-extensive-amendments-to-the-saudi-pdpl-implementing-regulation/). [law firm]
  - The draft's Article 23(2) says controllers "shall store Personal Data within the Kingdom," while still allowing transfers under the PDPL. Controllers that transfer data abroad would have to register with SDAIA (same sources).
  - A guide says use of emerging technologies would become a standalone trigger for an impact assessment — [Webify](https://www.webify.ai/news/saudi-pdpl-data-residency-draft-ai). [secondary]
  - For AI, prompts, outputs, embeddings and logs all count as personal-data copies — [oai.sa data residency](https://oai.sa/blog/data-residency-in-saudi-arabia). [secondary]
- **ISO/IEC 42001:**
  - SASO was reported in March 2026 as the first Saudi organisation to get ISO/IEC 42001 certification from BSI — [BSI press release](https://www.bsigroup.com/en-US/insights-and-media/media-center/press-releases/2026/march/saso-leads-the-way-with-iso-42001-certification/). [primary]
  - SDAIA separately claims it was among the world's first ISO 42001 certificate holders in June 2024 — as reported in search results via [Management Systems World](https://managementsystems.world/news-article/saso-first-in-saudi-arabia-to-secure-iso-42001-ai-management-certification). [secondary; conflicting "first" claims]
  - SGS offers ISO 42001 certification in KSA — [SGS Saudi](https://www.sgs.com/en-sa/services/iso-iec-42001-certification-artificial-intelligence-ai-management-system). [primary]

**UAE (federal, emirate, free zones, sectoral)**
- **No comprehensive federal AI law:** as of October 2026 none had been found. Commercial sites describe a "Dubai AI Act" effective March 2026, but a careful guide found no Dubai law titled an AI Act on official sources as of October 2026 — [OB Gulf](https://obgulf.com/insights/uae-ai-law-business-guide). [secondary]
  - The "Dubai AI Act" claims come from a site at digitaldubai.ai, which does not appear to be the official Digital Dubai domain. Treat as unreliable — [digitaldubai.ai](https://www.digitaldubai.ai/dubai-updates/dubai-ai-act-2026-comprehensive-guide).
- **Artificial Intelligence and Data Authority (new federal body, not a law):**
  - Approved on 14 June 2026 as "the single national body responsible for data, artificial intelligence and digital government," reporting to the Cabinet and chaired by Omar Sultan Al Olama — [UAE Media Office](https://mediaoffice.ae/en/news/2026/june/14-06/mohammed-bin-rashid-approves-establishing-artificial-intelligence-and-data-authority); [The National](https://www.thenationalnews.com/news/uae/2026/06/14/uae-unveils-ai-and-data-authority-to-create-faster-and-smarter-government/). [primary/press]
  - It merges the AI Office, TDRA's Digital Government Sector and the UAE Data Office — [Morgan Lewis](https://www.morganlewis.com/pubs/2026/06/uae-establishes-federal-authority-for-artificial-intelligence-and-data). [law firm]
  - One source says no establishing instrument had been published as of 22 September 2026 — [Lexnova](https://lexnova-uae.com/legal-guides/ai-and-the-law-in-the-uae). [secondary]
- **Dubai (soft law plus procurement):**
  - Dubai's AI Policy for Government Entities binds partners, suppliers and contractors on government AI systems to its principles through their contracts. The Dubai AI Seal is a credibility certification for AI companies, not a law — [Lexnova](https://lexnova-uae.com/legal-guides/ai-and-the-law-in-the-uae); [OB Gulf](https://obgulf.com/insights/ai-government-smart-cities-uae). [secondary]
  - Overview tracker — [Bird & Bird UAE tracker](https://www.twobirds.com/en/capabilities/artificial-intelligence/ai-legal-services/ai-regulatory-horizon-tracker/uae). [law firm]
- **CBUAE AI/ML Guidance Note (supervisory guidance):**
  - Issued in February 2026. The rulebook date reads 11/2/2026, while press coverage says 23 February — [CBUAE Rulebook](https://rulebook.centralbank.ae/en/rulebook/guidance-note-consumer-protection-and-responsible-adoption-and-use-artificial-intelligence); [Gulf News](https://gulfnews.com/business/banking/uae-central-bank-issues-new-rules-on-ai-use-to-protect-banking-customers-1.500452382); [Asian Banker](https://www.theasianbanker.com/press-releases/cbuae-issues-guidance-note-to-protect-consumers-and-ensure-responsible-use-of-ai-in-the-financial-sector). [primary/press]
  - It asks licensed financial institutions to adopt a documented, proportionate AI/ML governance framework, and says vendor contracts should include "access to relevant information, audit rights and compliance with CBUAE requirements" (official text, quoted via search summary).
  - Hadef Partners: "not legally binding but clearly signals the direction of supervisory expectations" — [Hadef](https://hadefpartners.com/news-insights/insights/ai-in-banking-finance-in-the-uae-2026-legal-regulatory-considerations/). [law firm]
  - Counter-view: the standards it points to, such as the 2022 Model Management Standards, are binding on covered institutions — [Agoujgal](https://agoujgal.com/insights/cbuae-ai-guidance-note-analysis). [secondary]
  - Secondary sources claim bias testing and quarterly AI inventories, but these were not confirmed in the official text — [GoTrust](https://www.gotrust.tech/blog/inside-the-uaes-ai-playbook-what-cbuaes-2026-guidance-means-for-institutions); [mlai.ae](https://mlai.ae/cbuae-ai-guidance-2026-uae-banks/). [secondary]
- **DIFC Data Protection Regulation 10 (binding within DIFC):**
  - The current rule reportedly requires, for certain high-risk processing, that the system be certified under the Commissioner's framework and that an Autonomous Systems Officer be appointed — [SecureSlate](https://getsecureslate.com/blog/difc-regulation-10-ai). [secondary]
  - A June–July 2026 consultation proposed adding safety as an express design concept, developing the ASO framework, and an express mechanism for recognising accreditation and certification frameworks — [Hadef Partners](https://hadefpartners.com/news-insights/insights/ai-and-data-privacy-proposed-changes-to-the-difc-data-protection-regulations/); [Arabian Post](https://thearabianpost.com/difc-moves-to-tighten-ai-data-rules/). [law firm/press]
  - Enactment status conflicts:
    - Enacted: one tracker says DIFC enacted the amendments, adding Regulation 11 on recognition of AI accreditation and certification schemes, effective about 15 August 2026, with the date flagged as an estimate — [Arakan](https://www.arakan.ae/regulatory-updates/difc-2026-007-difc-enacts-amended-data-protection-regulations-ai-and-autonomous-systems).
    - Still pending: another source says the amendments were still pending after consultation closed on 18 July 2026 — [Obiter Dictum](https://obiterdictum1.substack.com/p/no-we-have-reg-10).
- **Abu Dhabi Department of Health (binding on DoH-licensed healthcare entities):**
  - The 2018 AI policy (v0.9) expects AI tools to be certified by recognised international bodies and to have auditable validation statements — [DoH AI Policy PDF](https://www.doh.gov.ae/-/media/E9C1470A575146B18015DEBE57E47F8D.ashx). [primary; older]
  - The Responsible AI Standard (October 2025, DoH/ST/DDGO/RAI/V1/2025) is described by secondary sources as the current binding framework. Reported requirements: human-in-the-loop or on-the-loop oversight, validation against benchmarks before deployment, continuous monitoring after it (§3.4.1), data quality for training, validation and test sets (§3.2.3), residual-risk classification, a ban on very-high-risk systems, and conformity assessments for high-risk systems — [DoH Responsible AI Standard PDF](https://www.doh.gov.ae/-/media/Feature/Resources/Standards/2025/Responsible-AI-Standard-V1.ashx); [Atlas Fractional](https://atlasfractional.com/blog/ai-officer-healthcare-uae). [primary, not read in full because the fetch was blocked; details via search summary]
  - An AI Clinician Framework (October 2026) covers AI systems doing tasks that would otherwise need a licensed clinician. Competence is assessed per clinical activity, and specific evidence thresholds are left to later policies — [DoH news](https://www.doh.gov.ae/en/news/doh-publishes-ai-clinician-framework-to-guide-responsible-research-into-ai-clinician-systems); [HealthTechAsia](https://healthtechasia.co/abu-dhabi-publishes-framework-for-ai-systems-performing-clinical-activities/). [primary/press]
- **Ministry of Justice (law firms):** ten guiding principles say AI-generated legal work must be reviewed and verified by humans — [Arabian Current](https://arabiancurrent.com/articles/uae-law-firms-ai-guiding-principles-human-review). [press]
- **ISO/IEC 42001 in the UAE:**
  - The Ministry of Interior became the first federal and security entity certified, on 23 May 2026 — [Arabian Business](https://www.arabianbusiness.com/business/technology/uae-first-ministry-42001-certificate). [press]
  - No UAE law requiring 42001 was found when checked on 18 November 2026 — [Birbal AI](https://birbalai.com/guides/iso-42001-ai-governance-uae). [secondary]
  - Claims that it is "commercially mandatory" for selling to GCC financial institutions come from low-quality sources — [InfoSec4TC](https://www.infosec4tc.com/iso-42001-fortune-500-vendor-demand-uae-q4-2026/). [secondary]

**Qatar**
- The QCB Artificial Intelligence Guideline (4 September 2024) is reported to require:
  - board and senior-management accountability, a periodically reviewed AI strategy, an AI register and risk classification;
  - QCB approval before launching new AI systems or materially changing them, and before high-risk purchase or outsourcing deals (scope unclear across sources);
  - separate training, validation and test datasets, bias checks, and data-quality controls;
  - human ability to intervene in or shut down high-risk systems;
  - customer disclosure of AI use.
  Sources — [BABL AI](https://babl.ai/qatar-central-bank-issues-landmark-guidelines-for-ethical-ai-use-in-the-financial-sector/); [regulations.ai](https://regulations.ai/regulations/RAI-QA-NA-QCBAIXX-2024); [EveryAILaw](https://everyailaw.com/regulation/qa-qcb-ai-guideline/). [secondary; primary QCB text not retrieved]

**Egypt**
- **Draft AI law:** reportedly before Parliament (October 2026). It is described as risk-based and EU AI Act-inspired, possibly four-tier, with mandatory human oversight for high-risk AI. The full text and exact stage are unverified, and no vote has been reported — [Wansom, 21 October 2026](https://www.wansom.ai/briefly/news/egypt-s-draft-ai-law-is-before-parliament-the-bigger-question-is-who-will-control-the-risks-and-the-opportunities-2026-10-21); [Legal 500 Egypt AI guide 2026](https://www.legal500.com/guides/chapter/egypt-artificial-intelligence/); [TechScoop](https://techscoop.io/regtech-compliance/egypt-regulates-ai-without-an-ai-law). [secondary/law-firm guide]
- **Binding law today:** the Personal Data Protection Law (Law 151/2020), with full enforcement expected by October 2026 — [Wansom Africa report, October 2026](https://www.wansom.ai/briefly/reports/africa-ai-data-protection-regulation-report-october-2026-2026-10-22). [secondary]
- **National AI Strategy, 2nd edition (2025–2030; policy):** launched January 2025 by the National Council for AI, with six pillars. Targets for 2030: ICT at 7.7% of GDP, 30,000 AI professionals and 250+ AI companies. Its governance pillar calls for an AI law and a Centre for Responsible AI — [OECD.AI](https://oecd.ai/en/dashboards/policy-initiatives/egypt-national-artificial-intelligence-strategy); [TechAfrica News](https://techafricanews.com/2025/09/04/egypt-aims-for-ai-leadership-in-the-middle-east-and-africa-with-new-national-strategy/); [Digwatch](https://dig.watch/resource/egypts-national-ai-strategy-second-edition-2025-2030). [primary-adjacent]
- **Voluntary instruments:** the Egyptian Charter for Responsible AI (2023), the National Generative AI Guidelines, and the National Guidelines for Trustworthy and Responsible AI — [OECD.AI GenAI guidelines](https://oecd.ai/en/dashboards/policy-initiatives/egypts-national-generative-ai-guidelines); [MCIT AI page](https://mcit.gov.eg/en/Artificial_Intelligence). [primary-adjacent]
- **AI security:** MCIT frames AI security as a pillar of digital sovereignty (June 2026) — [Middle East Observer](https://meobserver.news/technology/2026/06/10/mcit-ai-security-emerges-as-pillar-of-egypts-digital-sovereignty-strategy/). [press]

**Kuwait, Bahrain, Oman (brief; all [secondary] trackers, unverified)**
- **Bahrain:** a 38-article AI bill, endorsed by the Shura Council in April 2024 with penalties including fines for discriminatory systems, was not enacted as of July 2026. A May 2025 AI policy binds only government entities — [VerifyWise](https://verifywise.ai/blog/ai-regulation-middle-east); [Modulos](https://www.modulos.ai/middle-east-ai-regulations/).
- **Oman:** Royal Decree 50/2026 (30 April 2026) created an AI special zone in Muscat. Data-law amendments on automated processing either await promulgation or took effect 7 September 2026 under Royal Decree 68/2026; sources conflict. The National AI Programme is advisory — [Keypoint AIFl@sh 07](https://keypoint.com/aiflsh-07-august-2026/); [VerifyWise](https://verifywise.ai/blog/ai-regulation-middle-east).
- **Kuwait:**
  - No general data protection law; CITRA Decision 26/2024 covers licensed ICT providers.
  - CITRA reportedly announced an AI governance framework in February 2026.
  - On 11 August 2026 the Ministry of Health published a guide on LLMs in healthcare, requiring human review of outputs and restricting identifiable patient data in unapproved tools — [Keypoint AIFl@sh 07](https://keypoint.com/aiflsh-07-august-2026/); [VerifyWise](https://verifywise.ai/blog/ai-regulation-middle-east).
- **GCC-wide:** a unified GCC AI regulation is seen as unlikely before 2030 — [Modulos](https://www.modulos.ai/middle-east-ai-regulations/).

### Inferences
- **No regulatory forcing function for Arabic conformance testing as such.** No law reviewed requires Arabic-language performance evaluation or independent third-party audits of LLM deployments. The pitch has to rest on risk management and procurement differentiation rather than compliance-driven demand, except in a few pockets.
- **Pockets where testing is effectively required or strongly expected:**
  - Abu Dhabi healthcare under the DoH standard: pre-deployment validation, monitoring, and conformity assessment for high-risk systems.
  - DIFC entities using autonomous systems for high-risk processing: certification, and possible recognition of third-party schemes under Regulation 11. If Regulation 11 is enacted, an accredited Arabic-conformance scheme could become a recognised certification route; worth verifying with the DIFC Commissioner.
  - Qatar banks under QCB: testing data, bias checks, and prior approval.
  - UAE banks under CBUAE guidance: supervisory expectations, and vendor audit rights that create a contractual hook for independent evaluation.
- **Watch items for 2027:**
  - Saudi Arabia's draft Responsible AI Policy has a performance-monitoring requirement and risk tiers. If issued as binding, it would be the strongest forcing function in the region's largest market.
  - The Saudi PDPL in-Kingdom storage draft would push more inference onto local providers, which supports the "local endpoint vs reference" use case.
  - Egypt's draft AI law.
- **ISO/IEC 42001 is the de facto credential:** government entities such as SASO, SDAIA and the UAE Ministry of Interior are certifying. A small vendor could position its continuous Arabic checks as evidence supporting a client's 42001 controls (monitoring and performance evaluation) rather than as a standalone mandate.

### Gaps
- The primary texts of the CBUAE guidance note, DoH Responsible AI Standard, QCB AI Guideline and Saudi draft Responsible AI Policy could not be read (fetch blocked or not retrieved). Exact obligations, such as who performs the "conformity assessment" (self or third-party), whether Arabic or local-population validation is explicit, and bias-testing frequency, are unconfirmed.
- An unverified claim of a UAE "Federal Decree-Law No. X of 2026" regulating AI in legal practice, including documented pre-deployment evaluation, appeared in one result. It could not be verified and should be treated as likely false.
- Not retrieved: SDAIA's Generative AI Guidelines (2024), NCA AI-specific controls, Saudi MoH AI rules, DHA (Dubai) healthcare AI rules, Qatar MCIT AI guidelines or any Qatari AI law draft, Central Bank of Egypt AI or fintech guidance (none surfaced), ADGM AI rules, the Abu Dhabi government AI policy, and the UAE AI Charter text.
- No list of ISO 42001 certification bodies accredited in the region (beyond BSI and SGS activity) was compiled.

## 4. Procurement realities: local entity, registration, local content, sales cycles, integrators, and Big Four

### Takeaway
Selling to the Saudi government still effectively requires local presence or a local partner. The Regional HQ (RHQ) rule restricts contracts with foreign firms lacking a Saudi regional HQ, though February 2026 introduced an exemption mechanism requested by the government entity through Etimad. Enterprise cycles are reported at 6–18 months, committee-driven and relationship-heavy, and practitioners consistently route government and large-enterprise deals through local system integrators. Big Four firms sell "trusted AI" advisory in the Gulf, but no Gulf-specific AI assurance product from them was confirmed.

### Cited Findings
- **RHQ rule and 2026 exemptions:**
  - Since early 2024, Saudi government bodies have generally been barred from contracting with foreign companies whose regional HQ is outside Saudi Arabia.
  - In February 2026, the Local Content and Government Procurement Authority (LCGPA) created an exemption process. Government entities request exemptions for specific projects, groups of projects or defined periods through Etimad, before issuing the tender or starting direct contracting — [Saudi Gazette](https://saudigazette.com.sa/article/659065/saudi-arabia/saudi-arabia-permits-exemptions-to-enable-government-contracting-with-international-companies-lacking-regional-headquarters); [Lexis Middle East](https://www.lexismiddleeast.com/news/2026-02-20_23/en); [Middle East Briefing](https://www.middleeastbriefing.com/news/saudi-arabia-refines-rhq-procurement-rule/). [press/primary-adjacent]
  - One source says the RHQ rule does not apply below SAR 1 million and lists exemptions where no qualified RHQ bidder exists or a non-RHQ bid is materially cheaper. This is single-source and unverified — [NextBid SA](https://nextbidsa.com/en/blog/rhq-rule-foreign-bidders-saudi-tenders-2026). [secondary]
  - Analysts still see long-term advantage in setting up an RHQ for sustained public-sector work — [Orbitax](https://orbitax.com/news/country/article/Saudi-Arabia-Introduces-Exempt-61304). [secondary]
- **Sales cycles:**
  - Large Saudi enterprise deals take 6–18 months, about 1.5–2x US equivalents; above roughly $250K, a Saudi entity or strong local partner becomes "increasingly necessary" — [Maven LB: Selling SaaS in MENA 2026](https://www.mavenlb.com/blog/selling-saas-in-mena); [Grey Radius](https://greyradius.com/industries/enterprise-saas/gulf-b2b-saas-enterprise-entry.html); [23HubLab](https://23hublab.com/saas-growth-challenges-in-egypt-vs-saudi-arabia-vs-uae/). [secondary, written by market-entry service sellers]
  - CIO and CISO decisions at Aramco, ADNOC and Gulf telcos require sustained C-suite engagement (same sources). [secondary]
- **System integrators and partners:** Gulf SIs with existing enterprise relationships resell and implement SaaS for banks, telcos and the public sector. One agency anecdote describes a SaaS firm winning two government contracts worth over $4M within six months via a Riyadh security integrator — [Aviaan](https://aviaanaccounting.com/saas-channel-partner-search-services-in-ksa/); [Rasēd partner program](https://rased.ai/partner-program). [secondary/marketing]
- **Compliance gates in sales:** NCA certification and SAMA rules shape sales into Saudi banks and government (same sources). [secondary]
- **Big Four:**
  - PwC launched "Assurance for AI" in the UK, not the Gulf, and had already offered responsible-AI testing and validation advisory — [Consultancy.uk](https://www.consultancy.uk/news/41075/pwc-to-provide-assurance-for-ai-systems-to-clients). [press]
  - PwC Middle East was the "Exclusive AI and Data Partner" at LEAP 2026 in Riyadh — [PwC Middle East](https://www.pwc.com/m1/en/media-centre/2026/pwc-middle-east-leap-2026.html). [primary]
  - Deloitte Middle East frames AI around governance and risk and signed an IBM agreement at GITEX 2025 covering KSA, UAE, Kuwait and Qatar — [Deloitte ME press](https://www.deloitte.com/middle-east/en/about/press-room/ibm-and-deloitte-announce-plans-at-gitex-2025.html); [Deloitte 2026 AI predictions](https://www.deloitte.com/middle-east/en/services/consulting/perspectives/2026-ai-predictions-shaping-the-middle-east.html). [primary]

### Inferences
- **A Cairo startup is unlikely to sell directly to Saudi government entities** at meaningful contract sizes. The realistic routes are:
  1. subcontracting under an RHQ-holding SI or Big Four firm that owns the client relationship and the Etimad registration;
  2. selling to private-sector buyers (banks, telcos, healthcare groups), where RHQ does not apply but local-partner expectations and NCA/SAMA vendor due diligence still do;
  3. small pilots under any sub-threshold or exemption route, if confirmed.
- **The UAE is likely easier for a small foreign vendor.** No RHQ-equivalent federal rule surfaced in this research, and free zones (DIFC, ADGM) offer licensing paths. This is unverified here.
- **Big Four firms are both a channel and a competitor.** They sell "trusted AI" governance but likely lack deep Arabic linguistic evaluation tooling. A white-label or subcontract model, with the startup supplying the Arabic test harness, could fit their assurance engagements.

### Gaps
- Not retrieved for lack of search budget:
  - Saudi MISA licence requirements and costs for a foreign service company;
  - Etimad vendor registration steps for foreigners;
  - LCGPA local-content scoring and price preferences for software and services;
  - iktva (Aramco) local-content requirements;
  - UAE federal and emirate vendor registration;
  - specifics on stc solutions, Elm, Thiqah, Injazat, Presight and Beyon as partners.
- No primary data on typical contract values for AI evaluation work in the region.

## 5. Budget signals: AI spending forecasts and tenders mentioning AI evaluation/testing/assurance

### Takeaway
Saudi Arabia and the UAE posted the world's fastest year-over-year growth in AI infrastructure spending in Q1 2026, per IDC, driven by sovereign AI and hyperscaler deals. Older IDC forecasts put Middle East and Africa or META AI spending at only about $6–7bn for 2026, so most money is going to infrastructure rather than software or services. No public tender explicitly for AI evaluation, testing or assurance was found.

### Cited Findings
- **Latest IDC data:** global AI infrastructure spending was $89.7bn in Q1 2026 (up 33% year over year), with the 2026 forecast raised to $497bn. The Middle East, "particularly Saudi Arabia and the UAE," again posted the strongest growth globally, attributed to government-backed sovereign AI programmes and hyperscaler deals — [IDC blog](https://www.idc.com/resource-center/blog/ai-infrastructure-spending-holds-near-90-billion-in-q1-2026-as-arm-overtakes-x86-in-accelerated-servers-2026-forecast-raised-to-497-billion/). [primary]
- **Older IDC forecasts (superseded or older):**
  - Middle East and Africa AI spending: $6.4bn by 2026 at a 29.7% CAGR — [Gate of AI](https://gateofai.com/uae-and-saudi-arabia-lead-ai-spending-growth-in-the-middle-east/).
  - META region: $7.2bn in 2026 at a 37% CAGR — [Communications Today](https://www.communicationstoday.co.in/ai-spending-in-meta-region-to-hit-7-2-billion-by-2026/).
  [secondary; older]
- **LEAP 2026 (Riyadh):** over $15bn in AI deals pledged — [Startup Fortune](https://startupfortune.com/saudi-arabia-pledges-over-15-billion-in-ai-deals-at-leap-2026-in-riyadh/). [secondary]
- **Qatar:** the Qai–Brookfield JV is $20bn — [QNA](https://qna.org.qa/en/news/news-details?id=brookfield-qatars-qai-forge-usd20-billion-strategic-partnership-to-bolster-ai-infrastructure&date=9%2F12%2F2025). [primary]

### Inferences
- Budgets are huge but concentrated in compute and data centres controlled by a handful of state-linked entities. Assurance spending, if any, would be a thin slice, probably bundled into SI or Big Four programmes or into the platform operators' own quality assurance.

### Gaps
- No country-level 2026 AI spending forecasts for KSA, UAE or Egypt from IDC, PwC or McKinsey were retrieved. One secondary claim, attributed to IDC, of $1.44bn Saudi AI spend in 2025 rising to $6.4bn by 2030 could not be verified.
- No Etimad, UAE or Egyptian tender mentioning AI evaluation, testing, red-teaming or assurance was found. Search budget ran out before this could be checked directly.

## 6. Egypt specifically: government Arabic LLM projects, banks, telcos, and willingness to pay

### Takeaway
Egypt's state is building its own Arabic LLM stack: Karnak (AIC with ITIDA), with Karnak Chat in pilot since August 2026, Egyptian-dialect support and local hosting. It is also adding local GPU capacity through the Vodafone–Cassava "AI factory." Regulation remains voluntary pending a draft AI law. Major banks are mid-to-low on AI maturity, and no telco generative-AI consumer assistants were found. Egypt looks like a better place to build credibility and data (for example, Egyptian-dialect conformance suites) than a near-term revenue market.

### Cited Findings
- **Karnak:** launched on 11 February 2026 by AIC and ITIDA. Karnak Chat entered pilot on 23 August 2026 with MSA and Egyptian colloquial support, can run in local data centres, and has a free Hugging Face version — [AIC](https://www.aic.gov.eg/news/43/); [WAYA](https://waya.media/egypt-launches-karnak-chat-to-advance-arabic-generative-ai-and-digital-sovereignty/); [Fix the AI Gap](https://fixtheaigap.com/research/education/2026-02-11-egypt-karnak-sia-sovereign-ai-tutor/). [primary/press]
- **Karnak's benchmark claim:** "first among Arabic LLMs in 30–40B" is government-reported and has not been independently verified (same sources).
- **Vodafone–Cassava AI factory:** launched September 2026, giving Egyptian organisations access to NVIDIA infrastructure — [iAfrica](https://iafrica.com/vodafone-egypt-and-cassava-launch-egypts-first-ai-factory-as-cairo-courts-multiple-infrastructure-partners/). [press]
- **Banks:** Banque Misr and NBE sit in the bottom half of Evident's June 2026 Middle East and Africa AI Index — [Evident](https://evidentinsights.com/bankingbrief/new-top-ai-banks-in-the-middle-east-africa). NBE runs ML models and agents — [The Digital Banker](https://thedigitalbanker.com/spotlight-nbe-embeds-ai-across-its-business-lines/).
- **Strategy targets:** 250+ AI companies and 30,000 AI professionals by 2030; an AI law and a Centre for Responsible AI are planned — [TechAfrica News](https://techafricanews.com/2025/09/04/egypt-aims-for-ai-leadership-in-the-middle-east-and-africa-with-new-national-strategy/).

### Inferences
- **Possible partner rather than buyer:** AIC/ITIDA. Karnak's claimed benchmark leadership and its "runs on local data centers" deployment mode create a natural need for independent, Egyptian-dialect-aware conformance evidence (for example, a locally hosted Karnak versus the reference). A government-linked research partner may want this for credibility but has limited budget.
- **Weak willingness to pay:** this inference rests on low bank AI maturity and the absence of binding AI rules. Local pricing would likely need to be far below Gulf pricing. This is an inference; no pricing data was found.

### Gaps
- Not found:
  - CBE AI or fintech guidance relevant to AI testing;
  - any ITIDA procurement or tenders for AI evaluation;
  - Orange Egypt, e& Egypt or WE generative AI products;
  - CIB or Banque Misr assistants;
  - Egyptian AI market-size or spending forecasts;
  - Enterprise (Egypt) or Wamda coverage of local AI budgets.
- Whether Egypt's PDPL executive regulations or the draft AI law include testing or audit obligations is unknown, because the text was not available.

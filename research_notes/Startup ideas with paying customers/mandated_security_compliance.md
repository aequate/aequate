# Mandated Security and Software-Compliance Markets (EU CRA, PQC/CBOM, AI/ML Supply Chain): spend, competitors, and wedges for a solo technical founder selling online from Cairo (as of December 2026)

Research method note: 19 web searches were run before the shared search budget ran out. Every WebFetch attempt failed because the session cannot reach the hosts (cyberresilienceact.eu, cms.law, linuxfoundation.org, digital-strategy.ec.europa.eu, anchore.com and fossa.com are all outside the allowed network domains). So most findings below come from search-result summaries of the cited pages, not full-text reads. Primary-source verification is weaker than usual, and each section says where. Items marked "(prior knowledge, not re-verified)" come from background knowledge (cutoff mid-2026) and should be checked before use.

---

## Q1. EU Cyber Resilience Act: obligations, timeline, who must comply, penalties, standards status

### Takeaway
CRA spending is now legally compelled. Reporting of actively exploited vulnerabilities and severe incidents has been live since 11 September 2026 through ENISA's Single Reporting Platform (SRP), and full application, including essential requirements, SBOM and vulnerability-handling duties, starts 11 December 2027. However, harmonised standards are still arriving (two EN 40000 parts were published in November 2026 and none is cited in the Official Journal yet). Manufacturers therefore face hard deadlines without a settled "presumption of conformity" path. That gap pushes buyers toward tools and evidence generators.

### Cited Findings
**Timeline and reporting**
- ENISA launched the CRA Single Reporting Platform on 11 September 2026. Mandatory notifications must go through the SRP from that date. The main product-security requirements apply from 11 December 2027. — [ENISA](https://www.enisa.europa.eu/news/the-cra-single-reporting-platform-is-launched); [Eversheds Sutherland](https://www.eversheds-sutherland.com/en/united-kingdom/insights/cyber-resilience-act-september-2026)
- Reporting covers actively exploited vulnerabilities and severe incidents affecting products with digital elements (Article 14). The structure is staged: a 24-hour early warning, a 72-hour notification, then a final report (14 days for vulnerabilities, 1 month for incidents, per secondary sources). — [Eversheds Sutherland](https://www.eversheds-sutherland.com/en/united-kingdom/insights/cyber-resilience-act-september-2026); [Travers Smith](https://www.traverssmith.com/knowledge/knowledge-container/the-eu-cyber-resilience-acts-vulnerability-and-incident-reporting-requirements-are-now-live/); [Stacker/syndicated, 9 Nov 2026: "24-hour clock"](https://stacker.com/stories/international/eu-cyber-resilience-act-puts-product-makers-24-hour-clock)
- Notifications submitted through the SRP are routed automatically to the relevant national CSIRT and ENISA. Only SRP submissions count as meeting the statutory obligation. — [Ireland NCSC CRA page](https://ncsc.gov.ie/cra/); [ENISA SRP FAQ](https://www.enisa.europa.eu/topics/product-security/single-reporting-platform-srp/frequently-asked-questions)
- The Commission published CRA guidance on 27 July 2026. — [Commission CRA reporting page](https://digital-strategy.ec.europa.eu/en/policies/cra-reporting) (via search summary)
- Vendors are already marketing directly against the live reporting deadline, including Black Duck, Checkmarx and ManageEngine. — [Black Duck CRA reporting page](https://www.blackduck.com/solutions/eu-cyber-resilience-act-compliance/cra-vulnerability-reporting-requirements.html); [Checkmarx](https://checkmarx.com/zero-post/the-cyber-resilience-acts-new-reporting-obligations-are-active-what-you-should-know.md); [ManageEngine](https://www.manageengine.com/it-operations-management/cxo-focus/insights/eu-cyber-resilience-act-reporting.html)
- BleepingComputer frames the operational problem as "what shipped and when did you know". This is a provenance and evidence question, and it maps to SBOM and build-provenance data. — [BleepingComputer](https://www.bleepingcomputer.com/news/security/the-eu-cras-real-question-what-shipped-and-when-did-you-know/amp/)

**Who must comply**
- The CRA covers manufacturers of products with digital elements, plus importers and distributors. Open-source software stewards have a lighter regime under Article 24: a cybersecurity policy and cooperation with market surveillance authorities. Per the Commission, stewards "are not subject to administrative fines". — [Commission CRA open-source page](https://digital-strategy.ec.europa.eu/en/policies/cra-open-source) (via search summary); [BCLP briefing](https://www.bclplaw.com/print/v2/content/1572352/the-cyber-resilience-acts-obligations-for-open-source-software.pdf)
- Non-monetised free and open-source software falls outside the CRA. — [JD Supra / law-firm briefing](https://www.jdsupra.com/legalnews/the-eu-cyber-resilience-act-s-2268449/)
- Steward reporting duties: one law-firm source says stewards must report actively exploited vulnerabilities, and another says steward reporting applies only from 11 December 2027. ENISA's FAQ says steward obligations apply "once applicable". The sources conflict on timing and on whether fines attach. — [BCLP](https://www.bclplaw.com/print/v2/content/1572352/the-cyber-resilience-acts-obligations-for-open-source-software.pdf); [ENISA FAQ](https://www.enisa.europa.eu/topics/product-security/single-reporting-platform-srp/frequently-asked-questions)

**Penalties**
- Reporting-obligation breaches can draw fines of up to 2.5% of total worldwide annual turnover for undertakings. — [JD Supra law-firm briefing](https://www.jdsupra.com/legalnews/the-eu-cyber-resilience-act-s-2268449/)
- From the regulation text (Article 64; prior knowledge, EUR-Lex not fetched in this session): non-compliance with essential requirements and with Articles 13/14 carries up to EUR 15M or 2.5% of worldwide turnover, whichever is higher. Other obligations carry up to EUR 10M or 2%, and supplying incorrect information carries up to EUR 5M or 1%. Microenterprises and small enterprises are not fined for missing the 24-hour early-warning deadline, and stewards are not fined. — [Regulation (EU) 2024/2847 on EUR-Lex](https://eur-lex.europa.eu/eli/reg/2024/2847/oj). The search summaries confirmed the 2.5% figure and the micro/small 24h exemption "as a secondary reading" but not the EUR 15M cap, so the cap needs checking.

**Harmonised standards status (as of ~18 Nov 2026)**
- No CRA harmonised standard is cited in the Official Journal yet, so no presumption of conformity is available under Article 27. — [cyberresilienceact.eu (independent guide; secondary)](https://www.cyberresilienceact.eu/news/commission-extends-cra-standardisation-deadlines-10-november-2026.html)
- CEN ratified EN 40000-1-1 (vocabulary) and EN 40000-1-2 (principles, risk management, lifecycle) on 2 November 2026 and published them as ENs on 18 November 2026. Publication alone does not mean OJ citation. — [same source](https://www.cyberresilienceact.eu/news/commission-extends-cra-standardisation-deadlines-10-november-2026.html)
- Under the extended deadlines, the horizontal vulnerability-handling standard (EN 40000-1-3) is due 30 November 2026, product-specific (Type C) standards are due 31 January 2027, and EN 40000-1-4 (generic security requirements) is due 30 October 2027. The Commission amended the standardisation request, and the ESOs' objection window runs to about 10 December 2026. — [cyberresilienceact.eu](https://www.cyberresilienceact.eu/news/commission-extends-cra-standardisation-deadlines-10-november-2026.html); [CRA standardisation deadlines pushed back](https://www.cyberresilienceact.eu/news/cra-standardisation-deadlines-pushed-back-two-months.html); [CEN-CENELEC newsletter](https://www.cencenelec.eu/news-events/news/2026/newsletter/ots-70-cra-events/)

### Inferences
- The reporting clock (24h/72h/14d) is already running for products on the market. Every manufacturer selling in the EU therefore needs fast answers to two questions: "are we affected by CVE-X in product version Y?" and "what exactly shipped?" That is a recurring operational pain, not a one-off documentation exercise, and it favours subscription tooling.
- The late harmonised standards (vulnerability-handling EN due late November 2026, product-specific standards in 2027) leave about 12 months before 11 December 2027 in which manufacturers must build evidence against moving targets. Tools that map evidence to EN 40000-1-x clauses as they are cited could differentiate.
- The steward regime (no fines, limited duties) means open-source stewards are a weak paying segment. They are more useful as a distribution channel (free tier, credibility).

### Gaps
- The exact Article 64 fine amounts and the micro/small-enterprise exemption wording were not re-verified from EUR-Lex in this session (fetch blocked).
- I could not confirm the status of the implementing regulation defining "important" and "critical" product categories (Class I/II), or what share of products falls in the self-assessment default category. A commonly cited "~90% default category" figure was not verified.
- No official count of affected manufacturers or EU SMBs was found.

---

## Q2. CRA tool market: vendors, funding, pricing, demand evidence, underserved segments

### Takeaway
The CRA/SBOM market is crowded at both ends. Enterprise SCA and firmware-security vendors (Black Duck, Snyk, Sonatype, Anchore, FOSSA, Finite State, ONEKEY, NetRise, Cybeats, Manifest) sell sales-led, mostly to mid-market and enterprise. Small CRA-specific SaaS (CRA-Ready, CRA Evidence, Hoctave CRA Manager, CRACI) sell cheap, documentation-centric plans, as low as $49–99/month. The clearest unmet need in the evidence is SBOM completeness and quality (ENISA: 62% cite completeness as the top challenge) plus low awareness among small manufacturers. That points to embedded/IoT SMB manufacturers that need accurate SBOMs and defensible vulnerability triage (VEX) at SMB prices.

### Cited Findings
**Demand and buyer-readiness evidence**
- Linux Foundation 2026 CRA Awareness and Readiness Report (June 2026): 66% of respondents had little or no familiarity with the CRA, up from 62% in 2025. Unfamiliarity was 72% in the US and Canada, and 41% of those familiar with the CRA had not determined whether it applies to them. — [Linux Foundation blog](https://www.linuxfoundation.org/blog/the-cra-readiness-reality-what-changed-and-what-didnt-between-2025-and-2026); [2026 report PDF](https://www.linuxfoundation.org/hubfs/Research%20Reports/lfr_2026_cra_awareness_report_060826.pdf?hsLang=en); [2025 report](https://www.linuxfoundation.org/blog/unaware-and-uncertain-is-the-open-source-community-prepared-for-the-new-regulatory-reality-of-the-cyber-resilience-act)
- "Just 32% of manufacturers produce SBOMs for all products" (Infosecurity Magazine's coverage of the LF survey; which report year the figure comes from is unclear). — [Infosecurity Magazine](https://infosecurity-magazine.com/news/open-source-unaware-cyber)
- ENISA "SBOM Adoption State of Play 2026" (June 2026): the CRA acts as an accelerator for SBOM adoption. The top obstacles are reaching high SBOM completeness (62%), SBOM data quality (37%), and lack of internal skills or dedicated staff (28%). — [ENISA PDF](https://www.enisa.europa.eu/sites/default/files/2026-06/SBOM%20Adoption%20State%20of%20Play%202026.pdf)
- The EU-funded SECURE project offered SMEs up to EUR 30,000 per project at 50% co-financing for CRA preparation. The first open call ran from 28 January to late March 2026 and is now closed. This is subsidised demand that implies EU SMEs are spending on CRA readiness. — [Belgium CCB](https://ccb.belgium.be/news/secure-1st-open-call-launching-28-january-offering-support-smes-preparing-cyber-resilience-act); [SCHUTZWERK SECURE4SME](https://www.schutzwerk.com/en/blog/secure4sme/); [Nemko](https://digital.nemko.com/news/cyber-resilience-act-funding-for-smes)
- The Commission runs a dedicated CRA page for micro, small and medium enterprises. — [Commission CRA MSMEs](https://digital-strategy.ec.europa.eu/en/policies/cra-msmes)

**CRA-specific startups (2025–2026)**
- CRACI (Helsinki, founded 2025) raised a EUR 1.4M pre-seed in May 2026 led by Lifeline Ventures, with First Fellow Partners and Wave Ventures. It integrates into CI/CD to track components, monitor vulnerabilities and generate CRA documentation for software manufacturers. — [tech.eu](https://tech.eu/2026/05/19/craci-raises-eur14m-for-eu-cybersecurity-compliance-platform); [Tech Funding News](https://techfundingnews.com/craci-cyber-resilience-act-compliance/)
- CRA-Ready lists a "Compliance Starter" tier at $49/month flat and "Compliance Pro" at $99/month, which adds automated SBOM generation and vulnerability monitoring for 3 repositories. It targets small SaaS companies (Capterra listing, possibly vendor-supplied). — [Capterra CRA-Ready](https://www.capterra.com/p/10045966/CRA-Ready/)
- Hoctave CRA Manager prices by number of products or portfolio size, with no public figures. — [GetApp CRA Manager](https://www.getapp.com/all-software/a/cra-manager/); [Software Advice](https://www.softwareadvice.com.au/software/694915/CRA-Manager)
- CRA Evidence sells on AWS Marketplace as a 25-product lifecycle-support bundle with unlimited vulnerability-disclosure intake (price not shown). It also runs a standards tracker. — [AWS Marketplace](https://aws.amazon.com/marketplace/pp/prodview-gyxmox4nnchuk); [G2 CRA Evidence](https://www.g2.com/products/cra-evidence/reviews)
- Fraunhofer SIT published a 2026 whitepaper on startups in this space (content not read). — [Fraunhofer SIT PDF](https://www.sit.fraunhofer.de/fileadmin/dokumente/studien_und_technical_reports/2026-Folschweiller-Whitepaper-Startups.pdf)

**Firmware/embedded and SBOM-management vendors (funding)**
- Finite State raised a $27M Series C on 10 November 2026, led by funds managed by The O.H.I.O. It analyses compiled firmware and binaries in finished devices without needing source code, and the money goes to international expansion and "more autonomous capabilities". An earlier $20M round was led by Energy Impact Partners (dated 3/2024 by CB Insights). — [CSO Online](https://www.csoonline.com/article/4247149/finite-state-raises-27-million-to-help-device-makers-fight-vulnpocalypse-with-ai-powered-product-security.html); [SecurityWeek](https://securityweek.com/finite-state-raises-27-million-to-secure-software-and-firmware-in-connected-devices); [SecurityWeek, earlier $20M](https://www.securityweek.com/finite-state-raises-20-million-to-grow-software-supply-chain-security-business/)
- NetRise (XIoT/firmware SBOM; supports SPDX and CycloneDX) raised $8M in April 2023 (older data). A later $10M Series A reportedly brought its total to $24.8M (date unclear, ~April 2025). — [SecurityWeek](https://www.securityweek.com/netrise-adds-8-million-in-funding-to-grow-xiot-security-platform/); [SiliconANGLE (via search summary)](https://siliconangle.com/?p=692935)
- ONEKEY (automated security and compliance analysis for industrial, manufacturing and IoT firmware): the only funding data found was an unverified CB Insights profile (~$1.39M over four rounds), which is likely incomplete. — [CB Insights](https://www.cbinsights.com/company/onekey/financials)
- Manifest (SBOM management) raised a $6M seed in May 2023 (First Round) and a $15M Series A (~April 2025), for a total of about $23M. — [Axios 2023](https://www.axios.com/2023/05/18/manifest-government-contracts-cyber-software); [SecurityWeek](https://securityweek.com/manifest-raises-15-million-for-sbom-management-platform)
- Cybeats (SBOM Studio) has conflicting funding totals ($24.7M vs $2.23M) across trackers. — [CB Insights](https://www.cbinsights.com/company/cybeats)
- Interlynk: no funding data found. It provides SBOM generation for BIOTRONIK's FDA cybersecurity requirements (a medical-device niche). — [24x7 Magazine](https://24x7mag.com/tag/software-bill-of-materials)
- Vigilant Ops raised $2M for SBOM management (date not captured). — [SecurityWeek](https://www.securityweek.com/vigilant-ops-raises-2-million-for-sbom-management-platform/amp/)

**Incumbent SCA pricing**
- Snyk's official pricing: Team $25/month per contributing developer (third parties say a minimum of 5 developers, up to 10), Ignite $1,260/year per contributing developer, Enterprise by custom quote. — [Snyk pricing](https://snyk.io/pricing/); [Checkmarx on Snyk pricing](https://checkmarx.com/learn/snyk/snyk-pricing-free-vs-paid-plans-tco-and-what-users-have-to-say/)
- Anchore Enterprise is sales-led with no public pricing; AWS Marketplace pricing depends on contract terms. — [rfp.wiki comparison](https://www.rfp.wiki/it-security/application-security-testing/software-supply-chain-security/socket/anchore); [AWS Marketplace](https://aws.amazon.com/marketplace/pp/prodview-ilkug4gdyavdq)
- FOSSA does not publish pricing on G2. One source says it prices per project per month via a calculator. — [G2 FOSSA pricing](https://www.g2.com/products/fossa/pricing)

### Inferences
- **Price anchors.** Self-serve SMB CRA tooling sits around $49–$99/month at the bottom (CRA-Ready) and Snyk Team at about $125+/month for 5 developers. Firmware and enterprise platforms (Finite State, ONEKEY, Black Duck, Anchore) are sales-led with undisclosed pricing, typically five to six figures per year (prior knowledge, not verified). That leaves a pricing gap of roughly EUR 150–1,000 per month per product family for SMB device makers who need more than a documentation template but cannot buy a sales-led platform.
- **Underserved segments, best to worst for this founder:**
  1. EU SMB embedded/IoT manufacturers (C/C++/Rust firmware, Yocto/Zephyr/RTOS builds). ENISA's completeness and quality problem is worst where package-manager metadata is missing. Finite State, ONEKEY and NetRise attack this from the binary side, sales-led and mostly at larger accounts.
  2. Mid-market software manufacturers drowning in CVE noise under the 24-hour clock. These buyers need evidence-backed "not affected" (VEX) decisions.
  3. Open-source stewards. They have duties but no fines and low budgets, so they suit a free tier or distribution channel better than a revenue segment.
- **Demand signal quality.** Strong. A live legal deadline, EU co-funding for SME preparation, VC money into CRA-specific startups (CRACI) and into firmware security (Finite State's Series C in November 2026), and low awareness (66%), which means a large late-buyer wave before December 2027.
- **Competitive risk.** High. Both ends are populated, and incumbents will bundle CRA reports into existing SCA. A solo founder must win on a narrow technical capability, not on "CRA compliance platform" breadth.

### Gaps
- No verified per-product price for ONEKEY, Finite State, Cybeats, NetRise, Anchore, FOSSA, Black Duck or Sonatype. Pricing pages could not be fetched.
- No 2026 revenue figures were found for any CRA/SBOM vendor (Snyk, Black Duck and Sonatype revenue not searched due to budget).
- Not established: whether later SECURE calls (beyond call 1) are open for 2026–2027, or the total SECURE budget.
- No direct survey of what EU SMB manufacturers are actually paying for CRA preparation (consulting vs tooling split).

---

## Q3. PQC migration: mandates and timelines

### Takeaway
PQC is now a dated mandate in the US and EU. In the US, EO 14412 (22 June 2026) and OMB M-26-15 require federal high-value systems to use PQC key establishment by 31 December 2030 and signatures by 31 December 2031, and a FAR rule is to extend the requirement to covered contractors by 2030. NIST IR 8547 (final, late October 2026) deprecates RSA/ECC including P-256 after 2030 and disallows them after 2035. CNSA 2.0 gates new National Security System (NSS) acquisitions from 1 January 2027. The EU roadmap requires member states to start by end-2026 and finish critical infrastructure by end-2030. Every plan starts with a cryptographic inventory.

### Cited Findings
**United States**
- EO 14412, "Securing the Nation Against Advanced Cryptographic Attacks", was signed 22 June 2026 and published in the Federal Register on 25 June 2026. Agencies must designate a PQC migration lead within 30 days. Within 90 days OMB issues guidance requiring each agency to review its inventory of high-value assets and high-impact systems and move them to PQC for key establishment by 31 December 2030 and digital signatures by 31 December 2031. — [EO 14412 PDF](https://www.whitehouse.gov/wp-content/uploads/2026/06/eo-14412.pdf); [Federal Register](https://www.federalregister.gov/documents/2026/06/25/2026-12909/securing-the-nation-against-advanced-cryptographic-attacks); [Forrester](https://www.forrester.com/blogs/new-executive-order-makes-pqc-migration-a-multiyear-operational-program-for-federal-security-leaders/)
- The FAR Council has 180 days to propose a rule giving "covered contractors" until 31 December 2030 to meet NIST FIPS, including the PQC algorithms. — [Forrester](https://www.forrester.com/blogs/new-executive-order-makes-pqc-migration-a-multiyear-operational-program-for-federal-security-leaders/)
- OMB M-26-15, "Execution of the Migration to Post-Quantum Cryptography" (24 June 2026), excludes national security systems, tells agencies to prioritise critical IT and plan migration, and points to CISA's product-category list of PQC-capable technologies. — [M-26-15 PDF](https://www.whitehouse.gov/wp-content/uploads/2026/06/M-26-15-Execution-of-the-Migration-to-Post-Quantum-Cryptography.pdf); [DigiCert](https://www.digicert.com/blog/what-the-federal-pqc-mandate-means-for-you)
- The Hacker News is sceptical that 2030/2031 will translate into real procurement pressure until OMB's 90-day guidance and the FAR rule land. — [The Hacker News](https://thehackernews.com/2026/06/trump-order-sets-2030-deadline-for.html)
- NIST IR 8547, final, reportedly published 27 October 2026: quantum-vulnerable public-key algorithms are deprecated after 2030 and disallowed after 2035. The final version also deprecates RSA-3072, P-256, P-384 and Ed25519 after 2030, whereas the 2024 draft let them run to 2035. "Deprecated" means usable with risk acceptance; "disallowed" means not usable. — [CSA research note](https://labs.cloudsecurityalliance.org/research/csa-research-note-nist-ir8547-pqc-transition-20261030-csa-st/); [Encryption Consulting](https://www.encryptionconsulting.com/nist-ir-8547-final-pqc-transition/); [PostQuantum.com](https://postquantum.com/security-pqc/nist-ir-8547-final/). Some pages still call it a draft, so check the NIST CSRC page.
- CNSA 2.0: from 1 January 2027, CNSSP 15 requires new NSS acquisitions to be CNSA 2.0 compliant unless otherwise noted (NSA FAQ v2.1, Dec 2024). Software and firmware signing was "support and prefer" by 2025 and must be exclusive by 2030. Sources conflict on whether ML-DSA or only LMS/XMSS is allowed for firmware signing. — [PostQuantum.com 2027 gate](https://postquantum.com/cnsa-2-0/2027-procurement-gate/); [SafeLogic](https://www.safelogic.com/blog/cnsa-2.0-and-the-2027-inflection-point); [NSA FAQ v2.1 summary](https://postquantum.com/security-pqc/nsa-cnsa-2-0-faq-v2-1-update/)
- Earlier US policy (prior knowledge, not re-verified): NSM-10 (May 2022) and OMB M-23-02 (November 2022) required agencies to submit annual inventories of quantum-vulnerable cryptographic systems. These made crypto inventory the first deliverable.

**European Union**
- The EU Coordinated Implementation Roadmap for the Transition to PQC (June 2025, adopted by member states with Commission support) sets three milestones. Member states should start transitioning by end-2026. Critical infrastructure should move to PQC as soon as possible and no later than end-2030. Medium-risk and as many low-risk systems as feasible should migrate by 2035. — [Commission press](https://digital-strategy.ec.europa.eu/en/news/eu-reinforces-its-cybersecurity-post-quantum-cryptography); [Roadmap library page](https://digital-strategy.ec.europa.eu/en/library/coordinated-implementation-roadmap-transition-post-quantum-cryptography); [ANSSI co-publication](https://cyber.gouv.fr/en/publications/jointly-led-international-publications/roadmap-for-the-transition-to-pqc/)
- The NIS Cooperation Group is preparing a second PQC deliverable (content and date unknown). A CEPS task force criticises the roadmap for leaving initiative to individual member states. — [Commission PQC page](https://digital-strategy.ec.europa.eu/en/policies/post-quantum-cryptography); [CEPS comments](https://cdn.ceps.eu/2025/10/Task-FORCE-Comments-on-the-NIS-CG-Roadmap-on-PQC-Transition_FINAL.pdf)
- Link to the CRA (regulation text, prior knowledge; EUR-Lex not fetched): CRA Annex I requires protecting confidentiality, for example by encrypting data at rest and in transit using "state of the art mechanisms". After NIST IR 8547's 2030 deprecation, manufacturers will need evidence about which cryptography their products use. — [Regulation (EU) 2024/2847](https://eur-lex.europa.eu/eli/reg/2024/2847/oj)

**United Kingdom**
- UK NCSC guidance (March 2025; prior knowledge, not re-verified because the search budget ran out): by 2028 define migration goals, complete discovery and assessment and plan; by 2031 complete highest-priority migrations; by 2035 complete migration.

### Inferences
- Across the US, EU and UK, discovery and cryptographic inventory is the mandated first step (EO 14412 inventory review, EU "start by 2026", UK "discovery by 2028"). That makes inventory the earliest-budgeted PQC line item.
- The directly mandated buyers are governments, critical infrastructure and US federal contractors, not general SMBs. For EU SMB device makers, PQC pressure arrives indirectly through the CRA "state of the art" requirement, customer procurement questionnaires, and product lifetimes that extend past 2030. Products shipped in 2027 with 10-year support will cross NIST's 2030 deprecation line.

### Gaps
- UK NCSC timelines were not re-verified this session.
- Whether OMB's 90-day follow-on guidance (due about September 2026) and the FAR proposed rule (due about December 2026) have been issued was not confirmed.
- The NSA CNSA 2.0 FAQ was not read directly, so the firmware-signing algorithm rules remain contested.

---

## Q4. PQC vendors and CBOM: is crypto-inventory/CBOM from code and binaries a paid category, and is there room for a developer-first static-analysis tool?

### Takeaway
Cryptographic discovery and inventory is a proven paid category at enterprise and government level. Evidence: SandboxAQ's multi-billion valuation and a five-year Department of War deal for AQtive Guard; Keyfactor's 2025 acquisitions of InfoSec Global and CipherInsights; 2026 seed rounds for QIZ Security ($17M) and Q.security ($11.5M). But CBOM-from-source is being commoditised fast. IBM's CBOMkit is free and now under the Linux Foundation, and JFrog, Mondoo, OPSWAT and Sonar ship CBOM features. Little room is left for a standalone developer-first CBOM tool. There is room for a deeper analyser that targets C/C++/Rust/embedded and binaries (crypto misuse, parameter and key-size checks, PQC-readiness and CNSA/NIST IR 8547 gap reports) sold as a module of a CRA product or to embedded vendors.

### Cited Findings
**Vendors and funding**
- SandboxAQ raised more than $300M at a $5.3B valuation in December 2024 and a reported Series E at $5.75B in April 2025, with total funding above $950M. Aggregators list a 2026 Series F of $500M at about $9.8B, but these figures are unverified and dated inconsistently (21 May vs 18 June 2026). — [SecurityWeek](https://www.securityweek.com/sandboxaq-raises-300-million-at-5-3-billion-valuation/); [Securities.io](https://www.securities.io/buy-sandboxaq/); [DefiLlama (aggregator)](https://defillama.com/pre-ipo/sandbox-aq); [Public.com (aggregator)](https://public.com/company/sandboxaq-sanq)
- AQtive Guard provides a real-time inventory of cryptographic and "digital trust" infrastructure. SandboxAQ secured a five-year agreement with the Department of War CIO to deploy AQtive Guard for cryptographic discovery (about December 2025). The product is FedRAMP Ready (December 2025) and holds SOC 2 Type I and ISO 27001. Customers include large financial institutions, telcos and government agencies, and Accenture is a deployment partner. — [S&P Global](https://www.spglobal.com/market-intelligence/en/news-insights/articles/2026/2/quantitative-ai-company-s-us-defense-deal-highlights-evolving-cybersecurity-97460811); [SiliconANGLE Dec 2025](https://siliconangle.com/?p=723450); [TSG Invest](https://tsginvest.com/sandboxaq/)
- Keyfactor acquired InfoSec Global (cryptographic posture management: discovery, inventory, remediation down to algorithms and libraries) and CipherInsights (a passive network sensor from Quantum Xchange) on 13 May 2025. — [Keyfactor press release](https://www.keyfactor.com/press-releases/keyfactor-acquires-infosec-global-and-cipherinsights/); [The Quantum Insider](https://thequantuminsider.com/2025/05/14/keyfactor-acquires-infosec-global-and-cipherinsights-for-quantum-safe-security-expansion/)
- QIZ Security (Israel) raised a $17M seed led by Bessemer in July 2026 for cryptographic posture and PQC management: continuous discovery, inventory, remediation, governance. — [SiliconANGLE](https://siliconangle.com/2026/07/09/qiz-security-raises-17m-seed-round-post-quantum-readiness-platform/); [Bessemer](https://www.bvp.com/news/backing-qiz-security-cryptographic-posture-management-for-the-post-quantum-era)
- Q.security (New York; founded 2026 by the team behind Unbound Security, acquired by Coinbase in 2021) launched with $11.5M in November 2026. It maps business structure and applications alongside cryptographic inventory, from discovery to migration completion. — [Channel Insider](https://www.channelinsider.com/news-and-trends/qsecurity-launch-post-quantum-cryptography/); [Ynet](https://www.ynetnews.com/business/article/rk2vncbkqx)
- Project Eleven raised a $20M Series A, bringing its total to $26M (date not captured). — [SecurityWeek](https://www.securityweek.com/project-eleven-raises-20-million-for-post-quantum-security/)
- PQShield raised $37M in June 2024 (older data; PQC IP and implementations rather than inventory). — [TechCrunch](https://techcrunch.com/2024/06/20/pqshield-secures-37m-more-for-quantum-resistant-cryptography)

**CBOM standard and tooling (commoditisation evidence)**
- CycloneDX v1.6 (April 2024) introduced the Cryptographic Bill of Materials (CBOM), developed by IBM Research. CycloneDX is also Ecma standard ECMA-424. — [OWASP CycloneDX v1.6](https://owasp.org/blog/2024/04/09/CycloneDX-v1.6-Released.html); [CycloneDX CBOM guide](https://cyclonedx.org/guides/OWASP_CycloneDX-Authoritative-Guide-to-CBOM-en.pdf); [Sonar explainer](https://www.sonarsource.com/resources/library/what-is-a-cbom/)
- IBM open-sourced CBOMkit (generation, visualisation, analysis, storage). Its Hyperion source scanner finds crypto calls in Git repositories, and a GitHub Action exists. IBM donated it to the Linux Foundation's Post-Quantum Cryptography Alliance. — [IBM Research CBOMkit](https://researcher.ibm.com/blog/quantum-safe-cbomkit); [IBM donation to LF](https://researcher.ibm.com/blog/cryptographic-cbom-linux-foundation)
- Commercial CBOM generation already ships in Mondoo xgrep (CycloneDX 1.6 CBOM from code), OPSWAT MetaDefender (scans source for crypto API calls and imports), JFrog (CBOM export) and ReversingLabs Spectra Assure. — [Mondoo docs](https://mondoo.com/docs/xgrep/code-scanning/cbom); [OPSWAT docs](https://www.opswat.com/docs/mdcore/v5.24.1/software-bill-of-materials/cbom); [JFrog docs](https://docs.jfrog.com/security/docs/cbom-export); [ReversingLabs](https://www.reversinglabs.com/blog/what-a-cbom-is)

### Inferences
- **Is CBOM a paid category?** Yes, at enterprise and government level, inside "cryptographic posture management" platforms (SandboxAQ, Keyfactor/InfoSec Global, QIZ, Q.security), which are sold top-down, sales-led and with compliance certifications (FedRAMP, SOC 2, ISO 27001). As a standalone developer tool it is weak: a free Linux Foundation tool (CBOMkit) plus bundled features in JFrog, Mondoo and OPSWAT set the price of basic source-level CBOM close to zero.
- **Room for a developer-first static tool?** Only if it is deeper than API-call grep:
  - C/C++/Rust and embedded crypto libraries (mbedTLS, wolfSSL, OpenSSL, RustCrypto/ring)
  - dataflow-based parameter recovery (key sizes, curves, modes, IV reuse, hardcoded keys)
  - binary/firmware detection
  - output mapped to NIST IR 8547 deprecation dates, CNSA 2.0 and CRA "state of the art" evidence
  Done well, this turns an inventory into an actionable migration and compliance report. CipherCut, the founder's static checker for CKKS scale/layout contracts, is directly relevant experience: a static checker for cryptographic-program contracts.
- **US federal and CNSA 2.0 buyers** are effectively closed to a young Egypt-based vendor (FedRAMP, US-person and supply-chain-origin scrutiny). EU embedded manufacturers and Gulf/EMEA enterprises are more reachable.
- **Timing.** SMB willingness to pay for PQC specifically is likely low until customer questionnaires or 2030 deadlines bite. Bundling crypto inventory into CRA evidence (a deadline in 2027) converts a "nice to have" into a "must have now".

### Gaps
- No public pricing for AQtive Guard, Keyfactor AgileSec, QIZ, Q.security or IBM Quantum Safe. I could not search for or fetch it.
- Not researched for lack of budget: QuSecure, Qrypt, CryptoNext, IBM Quantum Safe Explorer/Guardium Quantum Safe, Venafi/CyberArk PQC funding and pricing.
- No market-size figure for crypto inventory or PQC migration tooling was found from a credible source.
- Not confirmed whether CBOM is demanded explicitly in any procurement rule (EO 14412 or OMB) as a format, rather than inventory generally.

---

## Q5. AI/ML model supply-chain security: market, standards, unmet paid demand

### Takeaway
AI supply-chain security is a well-funded enterprise category. Palo Alto bought Protect AI (est. $500–700M, announced April 2025) and folded model scanning into Prisma AIRS, and HiddenLayer raised a $100M Series B in September 2026 with a Model Scanner and AIBOM in its supply-chain module. But it is sold sales-led to enterprise CISOs, model scanning for malicious serialisation is commoditising, and AI-BOM has no mandated format yet. Paid demand for "verify that this quantized or converted model matches its claimed source" was not evidenced. It is a plausible feature and credibility project, not a proven budget line.

### Cited Findings
- Palo Alto Networks announced its intent to acquire Protect AI in late April 2025, without disclosing terms. Jefferies and Globes estimated about $650–700M, while GeekWire and Yahoo said about $500M+. Protect AI had been valued at $400M in August 2024 (Series B). Its model scanning (model tampering, malicious scripts, deserialisation attacks) feeds Prisma AIRS. — [SecurityWeek](https://www.securityweek.com/palo-alto-networks-to-acquire-ai-security-firm-protect-ai/); [Palo Alto press release](https://www.paloaltonetworks.com/company/press/2025/palo-alto-networks-announces-intent-to-acquire-protect-ai--a-game-changing-security-for-ai-company); [Network World](https://www.networkworld.com/article/3973615/palo-alto-networks-to-buy-protect-ai-strengthen-ai-security-platform.html)
- HiddenLayer raised a $100M Series B on 2 September 2026, led by Delta-v Capital with Ten Eleven, Morgan Stanley, M12 and Booz Allen Ventures, for a total of about $155M+. The funds target agentic runtime security. Its "AI Supply Chain Security" analyses model files for malware, vulnerabilities and tampering and includes a Model Scanner plus AIBOM. — [TechCrunch](https://techcrunch.com/2026/09/02/hiddenlayer-nabs-100m-as-enterprises-rush-to-secure-their-ai-deployments/); [SecurityWeek](https://www.securityweek.com/hiddenlayer-raises-100-million-for-ai-runtime-security/); [The Bridge (JP)](https://thebridge.jp/2026/09/hiddenlayer-series-b-100m-ai-security)
- Huskeys raised $27M for AI security at the same time (September 2026). — [SiliconANGLE](https://siliconangle.com/2026/09/02/hiddenlayer-raises-100m-and-huskeys-27m-for-ai-security/)
- Dealroom frames well-funded AI-security startups as both competitors and acquisition targets (analysis, not a deal). — [Dealroom](https://dealroom.co/news/148450-hiddenlayer-raises-100m-series-b-a-top-tier-round-for-us-ai-security/)
- **AI-BOM standards.** CycloneDX has supported ML-BOM since v1.5 (June 2023), and SPDX 3.0 has an AI profile. Practitioners use CycloneDX for tooling and SPDX for compliance posture. I found no 2026 rule mandating a specific AI-BOM format. — [CycloneDX AI/ML-BOM guide](https://cyclonedx.org/guides/OWASP_CycloneDX-Authoritative-Guide-to-AI-ML-BOM-en.pdf); [Safeguard blog](https://safeguard.sh/resources/blog/ai-bill-of-materials-ml-bom-standards-2026); [arXiv: building an open AIBOM standard](https://arxiv.org/html/2510.07070v1)
- A NIST presentation (19 May 2026) on the BOM ecosystem shows tiers in which "high-impact AI" requires a BOM ("BOM mandatory" at the critical tier) and SPDX 3.0 AI-profile mappings "in flight". It is a slide deck, not rule text. — [NIST CSRC presentation](https://csrc.nist.gov/csrc/media/Presentations/2026/the-evolving-bom-ecosystem/20260519-Crossley-BOM-Ecosystem.pdf)
- A Japanese trade article reports G7-led AIBOM standardisation and EU AI Act high-risk obligations moving to December 2027 and August 2028 under a 2026 "Digital Omnibus" (unverified). The FDA does not prescribe an AIBOM for medical devices. — [MONOist](https://monoist.itmedia.co.jp/mn/articles/2609/11/news021_2.html); [Blue Goat Cyber](https://bluegoatcyber.com/guides/aibom-medical-devices)
- Vendors argue that procurement teams will start asking for AIBOMs. This is vendor opinion. — [Kognitos](https://www.kognitos.com/blog/ai-bill-of-materials-aibom-procurement-guide/index.html.md); [Orca Security](https://orca.security/resources/blog/ai-bom/)
- Background (prior knowledge, not re-verified because the search budget ran out):
  - Protect AI's ModelScan is open source.
  - Protect AI (2024) and JFrog (2025) partnered with Hugging Face to scan public models for free.
  - Researchers have repeatedly published picklescan bypasses (for example ReversingLabs' "nullifAI", February 2025).
  - OpenSSF released a Sigstore-based model-signing specification (v1.0, 2025).
  - Cisco acquired Robust Intelligence (2024).
  - JFrog acquired Qwak (2024) to form JFrog ML.

### Inferences
- **Proven spend** exists for enterprise AI-security platforms (M&A at hundreds of millions, a $100M Series B), but the buyer is an enterprise CISO or AI-platform team and the motion is sales-led, which is hard for a solo founder in Cairo.
- **Basic model scanning** (pickle/deserialisation malware) is commoditised. Free scanning on Hugging Face, open-source ModelScan/picklescan and bundling into Palo Alto, JFrog and HiddenLayer leave little paid room.
- **Unmet but unproven: semantic integrity of model artifacts.** For example, proving or bounding that an int8/GGUF/ONNX/TFLite conversion is equivalent (or within tolerance) to the claimed source model, with minimal counterexamples where it is not, and emitting this as a signed attestation inside a CycloneDX ML-BOM. No vendor offering or buyer demand for this was found (see Gaps). It matches TensorWitness exactly, so it is the founder's strongest technical edge but the weakest demand evidence.
- **Overlap with the CRA.** Edge-AI device makers ship quantized models inside products with digital elements, and so are within CRA scope. Model-artifact integrity evidence could be sold as a CRA technical-file add-on for these makers, which converts the AI-integrity idea into a mandated-spend context.

### Gaps
- No search was possible on JFrog, Hugging Face or ModelScan specifics, on 2025–2026 malicious-model incident counts, or on OpenSSF model signing (search budget exhausted).
- No evidence found of buyers paying for quantization or conversion integrity verification. This is a demand-validation gap and should be tested with customer interviews.
- No public pricing found for HiddenLayer, Prisma AIRS (Protect AI) or JFrog ML security.

---

## Q6. Cross-market: typical ACV, buyer persona, self-serve vs sales-led, trust barriers for a young foreign vendor

### Takeaway
CRA tooling for SMBs is the only one of the three markets where self-serve, online-sold, low-ACV products already exist and are funded ($49–99/month CRA SaaS, Snyk Team at $25/developer/month, CRACI's pre-seed). PQC posture management and AI-security platforms are enterprise, sales-led and certification-heavy (FedRAMP, SOC 2, ISO 27001), which raises the barrier for a Cairo-based solo founder.

### Cited Findings
- **Self-serve price points.** CRA-Ready: $49 and $99 per month. Snyk Team: $25/developer/month (5-developer minimum per third parties). Snyk Ignite: $1,260/developer/year. — [Capterra CRA-Ready](https://www.capterra.com/p/10045966/CRA-Ready/); [Snyk pricing](https://snyk.io/pricing/)
- **Sales-led signals.** Anchore Enterprise has no public pricing, FOSSA lists no pricing on G2, and CRA Manager and CRA Evidence price by product-portfolio bundles. — [rfp.wiki](https://www.rfp.wiki/it-security/application-security-testing/software-supply-chain-security/socket/anchore); [G2 FOSSA](https://www.g2.com/products/fossa/pricing); [GetApp CRA Manager](https://www.getapp.com/all-software/a/cra-manager/); [AWS Marketplace CRA Evidence](https://aws.amazon.com/marketplace/pp/prodview-gyxmox4nnchuk)
- **Trust bar for PQC/government.** SandboxAQ's AQtive Guard carries FedRAMP Ready, SOC 2 Type I and ISO 27001 and sells to the Department of War, banks and telcos. — [TSG Invest](https://tsginvest.com/sandboxaq/); [SiliconANGLE](https://siliconangle.com/?p=723450)
- **CNSA 2.0 trust bar.** Per secondary sources, the NSA FAQ requires NSS code signers to use CMVP-validated hardware. — [PostQuantum.com](https://postquantum.com/security-pqc/nsa-cnsa-2-0-faq-v2-1-update/)
- **SMB constraint.** ENISA's survey cites lack of internal skills or staff (28%), so SMB buyers need turnkey output, not a platform to operate. — [ENISA SBOM 2026](https://www.enisa.europa.eu/sites/default/files/2026-06/SBOM%20Adoption%20State%20of%20Play%202026.pdf)

### Inferences
**Buyer personas (inferred):**
- CRA SMB: head of engineering, product security lead or CTO at an EU device or software maker with 10–250 staff. Often German, Nordic or Benelux. Driven by the 2027 deadline and customer questionnaires.
- CRA mid-market: PSIRT lead or product-security manager.
- PQC: CISO, crypto/PKI team, or federal program office.
- AI supply chain: CISO or ML platform lead at an enterprise.

**Typical ACV (inferred; not verified):**
- CRA SMB self-serve: about $600–$12k per year.
- CRA mid-market and firmware platforms: about $20k–$150k per year, sales-led.
- PQC posture management: six figures, enterprise.
- AI-security platforms: six figures, enterprise.

**Trust tactics that fit a foreign solo vendor (inferences):**
- A local-first CLI or CI action, so no source or firmware leaves the customer.
- An open-source core for auditability.
- Machine-readable standard outputs (CycloneDX/SPDX, CSAF/OpenVEX) to avoid lock-in fears.
- Later, an EU legal entity or EU reseller.
- SOC 2 only once mid-market deals demand it.

**Payments from Egypt:** merchant-of-record or Stripe-Atlas-type setups are likely needed (not researched here).

### Gaps
- No verified ACV data for any vendor in the three markets.
- Payment and incorporation logistics for Egypt-based SaaS sellers not researched (out of scope or budget).

---

## Q7. Ranked wedges for this founder: (proven spend) × (founder edge) × (sellable online from Cairo) × (low capital)

### Takeaway
Best bet: a CRA vulnerability-handling tool for EU SMB embedded/IoT manufacturers built on static-analysis evidence. Mandated spend is the strongest (live 24-hour reporting, December 2027 full application), it sells self-serve, and the founder's static-analysis and provenance skills differentiate against generic SBOM tools. Second: a deep crypto-inventory/CBOM analyser for C/C++/Rust/firmware, sold as a CRA plus PQC-readiness module. Third, and only as a feature or credibility play: model-artifact integrity attestation (quantization and conversion equivalence) in an AI-BOM, aimed at edge-AI device makers under the CRA.

### Cited Findings
Evidence underpinning the ranking is summarised from Q1–Q6:
- **Live CRA reporting duty since 11 September 2026; full application 11 December 2027.** — [ENISA](https://www.enisa.europa.eu/news/the-cra-single-reporting-platform-is-launched)
- **SBOM completeness (62%) and data quality (37%)** are the top SBOM problems. — [ENISA SBOM 2026](https://www.enisa.europa.eu/sites/default/files/2026-06/SBOM%20Adoption%20State%20of%20Play%202026.pdf)
- **66% of LF survey respondents are unfamiliar with the CRA.** — [Linux Foundation](https://www.linuxfoundation.org/blog/the-cra-readiness-reality-what-changed-and-what-didnt-between-2025-and-2026)
- **CRA SaaS sells online at $49–99/month; CRACI raised a EUR 1.4M pre-seed.** — [Capterra](https://www.capterra.com/p/10045966/CRA-Ready/); [tech.eu](https://tech.eu/2026/05/19/craci-raises-eur14m-for-eu-cybersecurity-compliance-platform)
- **Firmware security is funded** (Finite State $27M Series C, November 2026). — [CSO Online](https://www.csoonline.com/article/4247149/finite-state-raises-27-million-to-help-device-makers-fight-vulnpocalypse-with-ai-powered-product-security.html)
- **Crypto inventory is funded at enterprise level, and basic CBOM is commoditised.** — [Bessemer/QIZ](https://www.bvp.com/news/backing-qiz-security-cryptographic-posture-management-for-the-post-quantum-era); [IBM CBOMkit to LF](https://researcher.ibm.com/blog/cryptographic-cbom-linux-foundation); [JFrog CBOM export](https://docs.jfrog.com/security/docs/cbom-export)
- **AI-security enterprise M&A and funding is real; no mandated AI-BOM format exists.** — [SecurityWeek/Protect AI](https://www.securityweek.com/palo-alto-networks-to-acquire-ai-security-firm-protect-ai/); [TechCrunch/HiddenLayer](https://techcrunch.com/2026/09/02/hiddenlayer-nabs-100m-as-enterprises-rush-to-secure-their-ai-deployments/); [Safeguard](https://safeguard.sh/resources/blog/ai-bill-of-materials-ml-bom-standards-2026)

### Inferences
Scores below are judgement calls (1–5) built on the cited evidence; they are not measured data.

| Rank | Wedge | Proven spend | Founder edge | Sell online from Cairo | Low capital | Notes |
|---|---|---|---|---|---|---|
| 1 | **"Proof-backed VEX for firmware": CRA vulnerability triage and reporting for EU SMB embedded/IoT makers.** Build-integrated SBOM for C/C++/Rust (CMake, Yocto, Zephyr, Cargo) → CVE match → function- and config-level reachability evidence → CSAF/OpenVEX/CycloneDX VEX "not_affected" with a justification trail → pre-filled ENISA SRP 24h/72h/14d drafts and a CRA technical-file vulnerability-handling section. | 5 (legal deadline live; EU co-funding; VC-backed competitors) | 4 (static analysis, SMT/Z3, provenance pipelines; CipherCut and TensorWitness show analyser-building skill) | 4 (CLI/GitHub Action, self-serve, English-first with DE later) | 5 (software only; local-first, so no heavy infrastructure) | Competition is high (CRACI, CRA-Ready, CRA Evidence, Finite State, ONEKEY, NetRise, Snyk). Win narrowly: C/C++ firmware completeness plus evidence-quality VEX, where generic SCA reachability is weaker (inference). Indicative price EUR 150–600/month per product line; free tier for OSS stewards as distribution. |
| 2 | **Crypto inventory and PQC readiness for embedded/C/C++/Rust, as a CRA "state of the art crypto" evidence module.** Dataflow-based detection of algorithms, key sizes, curves, modes, hardcoded keys and misuse in source and binaries → CycloneDX 1.6 CBOM → gap report against NIST IR 8547 (2030/2035), CNSA 2.0 and the EU roadmap. | 3 (mandated for US federal, contractors and EU critical infrastructure; SMB willingness to pay is weaker until 2030; basic CBOM is free via CBOMkit) | 5 (CipherCut = static checker for cryptographic-program contracts; information-security coursework; Z3) | 3 (developer-first works, but big PQC budgets sit in sales-led enterprise and government, largely closed to a foreign solo vendor) | 5 | Best as an upsell module to wedge 1, not standalone, to avoid head-on competition with free CBOMkit and with JFrog, Mondoo and OPSWAT bundles and the funded posture platforms (SandboxAQ, Keyfactor, QIZ, Q.security). |
| 3 | **Model-artifact integrity attestation for edge-AI products.** Verify that quantized or converted models (int8/GGUF/ONNX/TFLite) match the claimed source within declared tolerance, with minimal counterexamples. Emit signed attestation plus CycloneDX ML-BOM, positioned as CRA technical-file evidence for devices shipping models. | 2 (AI-security spend is enterprise and platform-bundled; no evidence of paid demand for conversion-integrity checks; no mandated AI-BOM format) | 5 (TensorWitness proves int8 kernel equivalence with minimal counterexamples) | 3 | 4 | Treat as a differentiating feature of wedge 1 for edge-AI device makers, or as an open-source credibility project. Validate demand before building a business on it. |

Not recommended as primary wedges (inferred):
- **A generic "CRA compliance platform" or documentation generator.** It is crowded and cheap ($49–99/month), with weak founder edge.
- **Standalone source-level CBOM for SMBs.** It is commoditised by a free Linux Foundation tool.
- **Selling PQC to US federal or NSS buyers.** Certification and origin barriers are too high.
- **Paid tooling for open-source stewards.** They face no fines and have low budgets.

**Go-to-market notes (inferences):**
- Sell into the reporting-clock pain now (live since September 2026) and the 11 December 2027 deadline, with a quiet period of about 12 months before the late-buyer rush.
- Partner with EU CRA consultants and test or notified-body ecosystems who need a tool to hand to SMB clients.
- Publish free, high-quality outputs (an open-source CLI, sample VEX and CBOM reports for popular embedded stacks) to earn trust from Cairo without travel.

### Gaps
- No direct customer-interview or survey evidence that EU SMB device makers will pay specifically for reachability-backed VEX. This needs validation, for example 15–20 discovery calls with EU IoT/embedded firms.
- Not checked: how well existing reachability tools (Snyk, Endor Labs, Semgrep, Socket, Oligo) or firmware tools (Finite State, ONEKEY, NetRise) handle C/C++/Rust firmware specifically. The claim that they are weaker there is an inference, not a cited fact.
- The founder's ability to invoice EU customers from Egypt (merchant of record, VAT handling) was not researched.

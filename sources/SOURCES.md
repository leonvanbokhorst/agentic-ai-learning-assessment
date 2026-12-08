# Source records and evidence base

This file records the sources behind the research brief: what was read, where, in what form, with what access status, and with what evidential weight. It is an evidence base, not a bibliography. It distinguishes:

- **read** — full or substantial text acquired in this session (via `source_read`, repository PDF, or a public API);
- **record** — bibliographic record and abstract verified via Crossref, Europe PMC, DOAJ, Semantic Scholar or the publisher, but full text not read;
- **cited** — foundational work cited from established knowledge, not re-verified in this session.

Access boundaries (Cloudflare challenges, paywalls) are recorded, not worked around. Where a claim depends on an item that was only read at abstract level, the brief says so.

Last updated: 2026-12-08. Compiled by the Lead from the bibliographic verification pass (`sources/verification.md`), the Researcher and Adversarial memos, and the Lead's own checks.

---

## 1. Mission anchors (the eight initial items)

| ID | Citation | Venue / DOI | Access | Evidential status | Verification note |
|----|----------|-------------|--------|-------------------|-------------------|
| S1 | Shen, J. H., & Tamkin, A. (2026). *How AI Impacts Skill Formation*. | arXiv:2601.20245v3 (23 Nov 2026) | read (full HTML, v1 and v3) | emerging — single RCT, n=52, lab task, professionals | **Preprint, not peer-reviewed.** v1 reported a 17% reduction; v3 (23 Nov 2026) corrects to **15.4%** (4.15 of 27 points). The 4.15-point difference and d=0.738 are unchanged; v1's percentage was an arithmetic error. Intervention is a **conversational assistant**, not an agent; authors note a chat interface is a lower bound for offloading relative to agentic tools. |
| S2 | Bastani, H., Bastani, O., Sungu, A., Ge, H., Kabakcı, Ö., & Mariman, R. (2025). Generative AI without guardrails can harm learning: Evidence from high school mathematics. | PNAS 122(26):e2422633122 | read (full text via PMC12232635) | emerging — large field RCT, one country, one subject | **Correction exists**: PNAS 122(34):e2518204122 (20 Aug 2025), **affiliation only**; no coefficient changed. Practice gains +48% (Base) / +127% (Tutor); unassisted exam for Base **−0.054** on a control mean of 0.321 (≈0.2 SD; the "17%" is a relative framing); Tutor −0.004 (n.s.). Population is **high-school mathematics in Turkey**, not higher IT education. |
| S3 | Bassner, P., Lenk-Ostendorf, B., Beinstingel, R., Wasner, T., & Krusche, S. (2026). Less stress, better scores, same learning: The dissociation of performance and learning in AI-supported programming education. | CAEAI 10:100537 | **read (full text PDF, TUM mediaTUM)** | emerging — RCT, analysed n=275 of 452 (39.2% excluded), one CS1 course, 90-minute exercise | Full text at `mediatum.ub.tum.de/doc/1860410/document.pdf` (the first verification pass wrongly called it metadata-only; erratum recorded). Exercise scores **71.84 / 57.50 / 29.85%** (ChatGPT / Iris / no-AI; n=88/91/96), η²g=.179; **no** pre–post knowledge difference (gains 0.83/0.71/0.85; time×group p=.773) and **no** code-comprehension advantage (p=.136). "Same learning" is a **null result, not equivalence**. The 275 is the analysed sample after excluding 177 of 452 across 35 sessions and 19 tutors; retention is 60.8%. |
| S4 | Li, C., Abdul Hanid, M. F., & Zhang, M. (2026). Beyond the tool: a systematic realist synthesis of cognitive agency in human–GenAI interaction in higher education. | IJETHE 23:64 | read (full text, Springer OA) | established review; *causal* claims weak | **Headline is an evidence gap, not an effect**: 49/93 studies report no learner behaviour toward AI output; 69/93 report no learning measure independent of AI assistance; 4/93 report both. Operational construct is **cognitive allocation**, not "agency". The search's Boolean exclusion removed much computing/engineering education — a material scope limit for an IT-focused mission. |
| S5 | Sadowski, B. M., & Oliveira, M. (2026). Protecting assessment validity in AI-augmented higher education: a governance framework for responsible integration. | Assessment in Education 33(6):638–652 | read (abstract via Semantic Scholar) | exploratory — single case, small non-randomised pilots | Unscaffolded chatbot: no exam difference (d=0.08); DRIVE process assessment: interaction-quality ↔ essay score r=.54; n=35/116 and n=70 (1,450 prompts), survey n=19. Authors state **"Findings are exploratory."** EU AI Act framing. |
| S6 | Bearman, M., Tai, J., Dawson, P., Boud, D., & Ajjawi, R. (2024). Developing evaluative judgement for a time of generative artificial intelligence. | A&EHE 49(6):893–905 | read (full text PDF, UTS repository) | theoretical — conceptual paper, no data | Three foci: judging AI outputs, judging AI processes, AI assessing student judgements. Unit is the individual learner's judgement; does not address agentic systems that produce their own process documentation. |
| S7 | Fein, B., Fraser, G., & Herbold, S. (2026). AI-Driven Software Development: A New Course Concept and Assessment Model for the Era of Large Language Models. | ICSE-SEET 2026, pp. 386–396. DOI 10.1145/3786580.3786962 | read (full text, author CC BY PDF) | emerging — course experience report, n=68, master's level, no control | Grading on **final code + development process (issues/VCS) + reflective report**. 68 students, University of Passau. Of 1,286 pull requests, 1,193 had no comments; 54% implemented no system tests. Defensible as a **design specification**, not as evidence that the design improves learning. |
| S8 | Kane, M. T. (2013). Validating the Interpretations and Uses of Test Scores. | JEM 50(1):1–73 | record (abstract only; body paywalled) | established theory | Citation exact. It is a **measurement-theory paper about test scores** with no AI content; its use in this brief is a **transfer that must be argued**, not a finding it can cite. |

---

## 2. Counter-evidence, heterogeneity and competing claims

| ID | Citation | Design / key numbers | Evidential status | Note |
|----|----------|----------------------|-------------------|------|
| C1 | Kestin, G., Miller, K., Klales, A., Milbourne, T., & Ponti, G. (2025). AI tutoring outperforms in-class active learning. *Scientific Reports* 15:17458. DOI 10.1038/s41598-025-97652-6 | Crossover RCT, Harvard PS2 physics, 194 of 233 eligible, two lessons; post-test median 4.5 vs 3.5; ES 0.63 (quantile 0.73–1.3 SD); 49 vs 60 min | emerging | Tutor is the **medium** of instruction, not an assistant. The 60-minute in-class comparator is **assumed, not measured**; the AI arm was self-paced at home, so modality, setting and pacing are bundled. Immediate post-test; ceiling effects; one course. |
| C2 | De Simone, M., et al. (2025). *World Bank Policy Research Working Paper 11125*. DOI 10.1596/1813-9450-11125 | Student-level RCT, 9 Nigerian schools, 6 weeks; ITT 0.31 SD (SE 0.068); third-term exam not limited to programme content **0.206 SD raw, 0.134 SD after the paper's own inverse-probability-weighting correction** | emerging — **not peer-reviewed** (World Bank working paper; ERIC peer-review flag false) | Differential attrition real (64.2% vs 50.2% completion). The 0.206 figure should not be quoted without the 0.134 correction. Short exposure; low-resource setting. |
| C3 | Wu, et al. (2026). *Humanities and Social Sciences Communications* 13:684. DOI 10.1057/s41599-026-07019-z | Meta-analysis, 35 studies, 4,193 participants, 134 effects; g=0.670 (95% CI 0.495–0.844); 3/35 negative; I²=91.4% | emerging | Figures confirmed exactly. Heterogeneity extreme; the cited critical-thinking g=1.008 and "nearly all immediate post-tests" were not independently reached in verification and should be treated as unverified. Not evidence of durable learning. |
| C4 | Mo, et al. (2026). *CAEAI* 10:100536. DOI 10.1016/j.caeai.2025.100536 | Meta-analysis, 66 studies, 129 effects; Hedges' g=1.14 (SE 0.185) for ChatGPT on undergraduate "learning outcomes" | emerging — **unverified** (ScienceDirect 403; no open record) | Outcome coding not inspected; the g is implausible as a durable-learning estimate against a ≈0.10 SD education-RCT benchmark. Cite with the access caveat. |
| C5 | Bergh, et al. (2026). arXiv:2609.21194 | n=55 undergraduates; coding 89% vs 69%; recall in the region of 40% vs 52% (figures differ slightly across memos); self-attributed code 45% vs 81%; gap not widening at 48 h | emerging (preprint) | The attribution finding — students claim less of the code as their own — is directly relevant and under-discussed. |
| C6 | Dell'Acqua, F., et al. (2023/2026). *Organization Science* 37(2). DOI 10.1287/orsc.2025.21838 (preprint SSRN 4573321) | Pre-registered field experiment, 758 BCG knowledge workers; +12.2% tasks, 25.1% faster, higher quality inside the frontier; 19% less likely correct outside | emerging | "Jagged frontier": complementary judgement, not tool access, determines benefit. |
| C7 | Otis, N., Clarke, R., Delecourt, S., Holtz, D., & Koning, R. (2024). *SSRN 4671369* | Field experiment, Kenyan entrepreneurs; null average effect; low baseline performers ≈0.25 SD worse than high performers | emerging | Contradicts the simple "AI helps novices most" story. |
| C8 | Vaccaro, M., Almaatouq, A., & Malone, T. (2024). *Nature Human Behaviour*. | 106 experiments, 370 effect sizes; human–AI combinations worse than the better of human or AI alone, g=−0.23 (95% CI −0.39 to −0.07) | emerging (mostly pre-LLM) | Bounds the assumption that the dyad is the competent unit. |
| C9 | Deslauriers, L., et al. (2019). *PNAS* 116(39):19251–19257. | Active-learning physics students learned more but felt they learned less | established | Felt-versus-actual learning; supports the self-report failure. |
| C10 | Soderstrom, N. C., & Bjork, R. A. (2015). *Perspectives on Psychological Science* 10(2):176–199. | Review; performance is an unreliable index of learning; manipulations can affect them in opposite directions | established | The dissociation is **generic**, not AI-specific. |
| C11 | Weber-Wulff, D., et al. (2023). *International Journal for Educational Integrity*. DOI 10.1007/s40979-023-00146-z | 12 tools plus Turnitin/PlagiarismCheck; "neither accurate nor reliable"; biased toward human-written; obfuscation worsens | established (for the tools tested) | Detection cannot carry attribution. |
| C12 | Liang, W., et al. (2023). *Patterns* 4(7):100779. | GPT detectors substantially over-flag non-native English writers | established | Equity threat concentrated on specific populations. |
| C13 | Kahl, (2026). *Discover Artificial Intelligence* 6:1187. DOI 10.1007/s44163-026-01675-5 | Conceptual; "category inflation" in attributing agency to systems that do not author their own standards | theoretical | Useful corrective to "agentic" vocabulary; the residual human contribution is **standards authorship**. |
| C14 | Brynjolfsson, E., Li, D., & Raymond, L. (2025). Generative AI at Work. *QJE*. DOI 10.1093/qje/qjae044 | 5,172 customer-support agents; +15% issues/hour; less-experienced agents benefit most; some quality decline for experienced agents | emerging | Performance, not learning; abstract-level here. |

---

## 3. Foundational and theoretical works

| ID | Citation | Use in brief |
|----|----------|--------------|
| T1 | Hutchins, E. (1995). *Cognition in the Wild*. MIT Press. | Distributed cognition; the unit of analysis. |
| T2 | Clark, A., & Chalmers, D. (1998). The Extended Mind. *Analysis* 58(1):7–19. | Offloading as constitutive of cognition. |
| T3 | Risko, E. F., & Gilbert, S. J. (2016). Cognitive Offloading. *TiCS* 20(9):676–688. | Demand-type criterion: offloading extraneous vs germane demand. |
| T4 | Bjork, E. L., & Bjork, R. A. (2011). Making things hard on yourself, but in a good way. | Desirable difficulties. |
| T5 | Bainbridge, L. (1983). Ironies of automation. *Automatica* 19(6):775–779. | The supervision paradox; skill atrophy. |
| T6 | Parasuraman, R., & Riley, V. (1997). Humans and Automation. *Human Factors* 39(2):230–253. | Automation use, misuse, disuse, abuse. |
| T7 | Parasuraman, R., Sheridan, T., & Wickens, C. (2000). A model for types and levels of human interaction with automation. *IEEE SMC-A* 30(3):286–297. | Automation as a continuum across four function classes. |
| T8 | Santoni de Sio, F., & van den Hoven, J. (2018). Meaningful human control over autonomous systems. *Frontiers in Robotics and AI* 5:15. | Tracking and tracing conditions. |
| T9 | Sadler, D. R. (1989). Formative assessment and the design of instructional systems. *Instructional Science* 18:119–144. | Evaluative judgement; standards as tacit. |
| T10 | Messick, S. (1989). Validity. In *Educational Measurement* (3rd ed.). | Construct underrepresentation and irrelevant variance. |
| T11 | Mislevy, R. J., et al. (2004). *A Brief Introduction to Evidence-Centered Design*. CSE Report 632. | The student model and evidence model presume one agent. |
| T12 | Schön, D. A. (1983). *The Reflective Practitioner*. | Professional judgement; reflection-in-action. |
| T13 | Eraut, M. (1994). *Developing Professional Knowledge and Competence*. | Tacit professional knowledge. |
| T14 | Autor, D., Levy, F., & Murnane, R. (2003). The Skill Content of Recent Technological Change. *QJE* 118(4):1279–1333. | Task framework. |
| T15 | Acemoglu, D., & Restrepo, P. (2019). Automation and New Tasks. *JEP* 33(2):3–30. | Displacement, reinstatement, productivity. |
| T16 | Spence, M. (1973). Job Market Signaling. *QJE* 87(3):355–374. | Signalling account of credentials. |
| T17 | Deming, D. (2022). Four Facts about Human Capital. *JEP* 36(3):75–102. | Higher-order skills increasingly valuable; production technology poorly understood. |
| T18 | Eloundou, T., et al. (2024). GPTs are GPTs. *Science* 384(6702):1306–1308. | Exposure measurement. |
| T19 | Kane, M. T. (2006). Content-related validity evidence in test development. In Downing & Haladyna (Eds.), *Handbook of Test Development*. | The attribution premise within the interpretive argument. |
| T20 | Tai, J., Ajjawi, R., Boud, D., Dawson, P., & Panadero, E. (2018). Developing evaluative judgement. *Higher Education* 76(3):467–481. | Evaluative judgement definition. |

---

## 4. Corrections and version notes

1. **Shen & Tamkin v1 → v3.** The headline percentage changed from 17% to 15.4% because v1 contained an arithmetic error; the underlying 4.15/27-point difference and d=0.738 are unchanged. Any citation of "17%" for this study is superseded.
2. **Bastani et al. correction** (PNAS 122(34):e2518204122, 20 Aug 2025) is an **affiliation correction only**; no result changed. The −0.054 coefficient and the "17% relative" framing stand.
3. **Bassner et al.** full text is available at TUM mediaTUM; the first verification pass incorrectly reported metadata-only. The Researcher's figures were checked against the PDF and are accurate.
4. **Li et al.** "cognitive agency" in the mission title is not the paper's operational construct (cognitive allocation); the headline is an evidence gap, and the corpus under-represents computing/engineering.
5. **Kane 2013** is measurement theory about test scores; its application to AI-augmented artefacts is a transfer, not a finding.
6. **Bassner et al.** analysed sample is 275 of 452 (177 excluded, 39.2%); "N=275" is an analysed sample, not a population.
7. **De Simone et al.** is a World Bank working paper, not peer-reviewed; the paper's own IPW correction reduces the third-term exam effect from 0.206 to 0.134 SD.
8. **Kestin et al.** bundles modality, setting and pacing (self-paced AI at home vs assumed 60-minute in-class class); the headline effect should not be read as an isolated "AI" effect.
9. **Mo et al.** g=1.14 could not be verified against the full text (publisher blocked); it is reported as the authors' claim, not as a verified result.

## 5. Access boundaries encountered

Cloudflare challenges or cookie walls (HTTP 403/203, no extractable text) were encountered at `pnas.org`, `sciencedirect.com`, `tandfonline.com`, `dl.acm.org`, `onlinelibrary.wiley.com`, `pubmed.ncbi.nlm.nih.gov`, `europepmc.org` (HTML), `research.tue.nl` and `aeaweb.org`. These were recorded as access boundaries; open-access copies, Europe PMC, Crossref, DOAJ and Semantic Scholar were used where available. No challenge was solved or replayed.

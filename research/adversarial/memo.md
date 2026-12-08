# Adversarial memo: the organising question is sound; its premises are not

**Role:** Adversarial Researcher (independent). **Date:** 8 December 2026.
Independent search and reading of primary sources; I did not read other agents' drafts.

---

## 1. The challenge, stated compactly

The mission asks whether individual competence can be validly attributed when performance is distributed across a human–AI system. That is a good question. The brief around it rests on four premises the evidence does not support:

1. that there is a body of evidence showing AI *harms* learning (there is a body showing *unscaffolded delegation* harms measured retention under one narrow design, and a larger body showing measured gains);
2. that "individual competence" is a determinate quantity assessment either captures or misses (it is, first, an institutional stipulation);
3. that the interesting variance is at the level of assessment design (the best-evidenced moderator is whether the learner *processes* the output — a pedagogy and workflow variable);
4. that agentic systems are the relevant object (essentially no empirical study in this literature uses one).

My judgement: the literature does not show AI degrades competence. It shows that AI is an extremely effective **performance** technology and that the field's instruments are performance instruments. The honest headline is not "students learn less" but "we can no longer tell, and we never really could" — a weaker claim that points at different interventions.

---

## 2. The counterevidence is stronger than the anchor set implies

| Study | Design (verified) | Key numbers |
|---|---|---|
| [Kestin et al. 2025, *Sci Rep* 15:17458](https://doi.org/10.1038/s41598-025-97652-6) | Crossover RCT, Harvard PS2 physics, 194 of 233 eligible, two lessons; tests written by a team separate from lesson design, from learning objectives | Post-test median 4.5 vs 3.5; gain "over double"; ES 0.63 (regression), 0.73–1.3 SD (quantile, ceiling effect); 49 vs 60 min on task |
| [De Simone et al. 2025, World Bank PRWP 11125](https://doi.org/10.1596/1813-9450-11125) | Student-level RCT, 9 Nigerian schools, 6 weeks, twice-weekly after-school Copilot (GPT-4) tutoring; pencil-and-paper test, randomised item order | ITT 0.31 SD (SE 0.068); IRT 0.263; English 0.238; **third-term exam not limited to programme content 0.206 SD** (SE 0.067) |
| [Wu et al. 2026, *HSSC* 13:684](https://doi.org/10.1057/s41599-026-07019-z) | Meta-analysis, 35 experimental/quasi-experimental studies, 4,193 participants, 134 effects | g = 0.670 (95% CI 0.495–0.844); **only 3/35 negative**; I² = 91.4% |
| [Dell'Acqua et al. 2026, *Org. Sci.* 37(2)](https://doi.org/10.1287/orsc.2025.21838) | Pre-registered field experiment, 758 BCG knowledge workers, 18 in-frontier tasks + 1 outside | +12.2% tasks, 25.1% faster, higher quality inside; **19% less likely to be correct** outside |
| [Bassner et al. 2025, *CAEAI* 10:100537](https://doi.org/10.1016/j.caeai.2025.100537) | Three-arm RCT, TUM CS1, N = 275, 90-minute exercise | Both AI arms beat control on exercise scores; **neither** improved pre–post knowledge or code comprehension; both reported *lower germane load* |

**The anchor set is skewed.** Of the eight anchors, only Bastani and Bassner are peer-reviewed RCTs; Shen & Tamkin is an arXiv preprint (v3, Nov 2026) with Anthropic-affiliated authors; Fein et al. is a course description with no comparison group; Sadowski & Oliveira is "exploratory" by its own authors' word. The strongest RCT in the area (Kestin) is absent, as are the Nigeria RCT and the meta-analysis. Anchor selection sets the prior, and this one sets it toward harm.

**The harm result is regime-specific — and the anchors themselves show it.** Bastani's arithmetic, usually reported as "17% below control": control exam mean 0.321 (SD 0.277), GPT Base −0.054 (SE 0.022), i.e. **≈0.2 SD**, measured in the same 90-minute session minutes after practice, in one Turkish high school, classroom-level randomisation. (The PNAS correction, 122(34):e2518204122, is affiliation-only — a production error in one author's affiliation — and does not alter any coefficient; verified via Europe PMC PMC12403119.) The GPT Tutor arm was indistinguishable from control (−0.004). Where the tutor was the *medium* and difficulty preserved (Kestin), the sign reverses. In Shen & Tamkin's own data three of six usage patterns preserved learning. In Bergh et al.'s CS experiment the deficit is present immediately and does **not** widen over 48 hours — reduced encoding, not accelerated forgetting.

**The moderator that survives all four designs is not "AI present/absent" but whether the learner processes the output.** That is a usage-pattern finding, and it is the only one with convergent support.

The anchor set also understates professional evidence: Dell'Acqua finds large in-frontier gains and a real decrement outside it; Brynjolfsson et al. (2025, *QJE*, 5,172 agents) report +15% issues/hour with "evidence that AI assistance facilitates worker learning", while the most experienced agents saw small quality declines. Both measure performance, not learning — but they rule out generalising from novices on novel libraries to professionals on familiar work.

---

## 3. The dissociation is a property of practice, not a discovery about AI

The brief treats the performance–learning dissociation as the phenomenon to explain. Soderstrom & Bjork ([2015, *PPS* 10:176–199](https://doi.org/10.1177/1745691615569000)) show it is a general, bidirectional property of practice: "learning can occur even when no discernible changes in performance are observed", and "improvements in performance can fail to yield significant learning — and, in fact, that certain manipulations can have opposite effects on learning and performance."

This reframes Bastani entirely. It is an instance of the desirable-difficulties literature, and the correct comparator is not "AI vs no AI" but "AI-assisted practice vs other high-performance/low-retention manipulations" — massed practice, answer-giving feedback, worked examples. Under that comparison AI is an efficient difficulty-remover, and the pattern is exactly what theory predicts. It also predicts where the effect vanishes: Kestin (difficulty preserved by design), Bassner's hint tutor, three of Shen & Tamkin's six patterns.

**But the same scepticism must be applied symmetrically, which is where the mission is most exposed.** Wu et al.'s g = 0.670 is not credible as a learning effect: it includes critical thinking at g = 1.008 and problem-solving at 0.933 over interventions mostly lasting weeks, with I² = 91.4%, 3/35 negative, and outcomes that are nearly all immediate post-tests on researcher-made instruments. For calibration, De Simone et al. cite a **median 0.10 SD** across RCTs in low- and middle-income education (0.14 reading). An effect six times the field median with I² above 90% describes measurement practice, not ChatGPT.

Consequence: **neither literature can be imported as evidence about durable competence.** What is established is that AI raises measured performance; what is emerging is that removing the tool sometimes leaves measured performance slightly below control. Only the second fact is informative, and it rests on ≈0.2 SD, one site, one session, one correction notice.

---

## 4. The most serious alternative explanation: our instruments measure performance, and always did

Not novelty, selection or publication bias — construct invalidity of the outcome measure, fatal to both narratives at once.

An unaided post-test after aided practice measures a *counterfactual* system: the person with a component removed. On an extended-mind reading, removing the external component drops behavioural competence "just as it would if we removed part of its brain". The measure is informative about a counterfactual, not about competence in the system that will do the work. It is not useless — counterfactual competence is what a grade, licence or hiring decision may want to certify — but the inference from "post-test gap" to "learning deficit" needs an argument nobody supplies.

Kane makes this decisive for the brief's wording: "it is the proposed score interpretations and uses that are validated and not the test or the test scores" ([2013, *JEM* 50:1](https://doi.org/10.1111/jedm.12000)). "Are existing approaches to assessment still valid?" is therefore not well-formed. The well-formed versions specify *which inference, for which use, at what ambition*. A low-ambition inference ("this person can produce work of this quality with the tools of the trade") is probably defensible and probably what employers want. A high-ambition inference ("unaided") is now unsupported and may be worthless. The brief collapses the two, and the collapse is what makes this look like a crisis.

Bergh et al. (2026, arXiv:2609.21194; 55 undergraduates) add a datum that matters for a different reason: ChatGPT-assisted students scored 89% vs 69% on coding but **attributed only 45% of the submitted code to themselves, versus 81%**. Students' own attribution of authorship moved. Whatever one concludes about recall, the attribution relation the mission wants to assess is being reorganised from the inside — and no rubric design addresses that.

---

## 5. Alternative theoretical positions the brief does not weigh

**(a) Offloading as constitutive.** Risko & Gilbert ([2016, *TiCS*](https://discovery.ucl.ac.uk/id/eprint/1508770/1/gilbert_TiCS_OFFLOADING_RPS.pdf)) define cognitive offloading as altering a task's processing requirements to reduce demand, and document benefits across perception, memory, arithmetic and spatial reasoning. They supply the criterion the mission needs: "any benefit of offloading will be contingent on the fact that the demand being offloaded is unnecessary with respect to the learning goal" — the intrinsic/extraneous distinction. Offloading *germane* demand is maladaptive; offloading *extraneous* demand is good. This is a better theory of the AI case than "delegation is bad", and Bassner's finding that both AI arms reported reduced **germane** load is exactly the predicted mechanism.

They also supply the cost side, which is not mnemonic. Memory impairment appears when information is expected to be saved — but so does *metacognitive inflation*: after searching, people believe they know more than they do and predict better unaided performance. For an assessment mission this is the more dangerous finding, because it corrupts self-report and evaluative judgement — the constructs Bearman et al. propose to build assessment on.

**(b) The supervision paradox is 43 years old and structural.** Bainbridge ([1983, *Automatica* 19:775](https://fermatslibrary.com/p/028c7a80)): "the more advanced a control system is, so the more crucial may be the contribution of the human operator"; "physical skills deteriorate when they are not used"; automated systems are "riding on their skills, which later generations of operators cannot be expected to have"; and of the human asked to validate a system that outperforms them, "the human monitor has been given an impossible task." Parasuraman & Riley ([1997](https://doi.org/10.1518/001872097778543886)) name the failure "automation abuse… without due regard for the consequences for human performance", which "tends to define the operator's roles as by-products of the automation". Bansal et al. ([CHI 2021](https://arxiv.org/abs/2006.14779)) show the mechanism: explanations *increased acceptance regardless of correctness* and did not produce complementary team performance.

This predicts harm where the AI-learning literature does not look: experienced practitioners supervising systems whose errors they can no longer detect. It also relocates responsibility from the learner to the architecture — a direct challenge to a mission framed around individual competence.

**(c) Human capital versus signalling.** Deming ([2022, *JEP* 36(3)](https://doi.org/10.1257/jep.36.3.75)) finds human capital explains at least one-third of within-country earnings variation, and that "higher-order skills such as problem-solving and teamwork are increasingly valuable, and **the technology for producing these skills is not well understood**." That fourth fact is a direct hit: if we cannot produce the competences that matter, the assessment problem is downstream of an unsolved production problem, and the brief's implicit chain (assess → certify → value) has a broken link. A signalling account (theoretical; I did not read Spence or Caplan at source) severs it differently: if credentials largely signal, AI's effect on artefact production damages the *signal's* credibility, not the *competence's* value — and proctoring, process evidence and oral defence are then signal repair, not learning improvement. The brief does not consider that reading, and it is available.

**(d) The wrong unit.** If the unit is the learner–GenAI system, individual attribution is not an inference from system performance but a stipulation institutions require. Bansal measures complementary *team* performance; Li et al. explicitly locate their unit "in the learner–GenAI system". Both point the same way: the mission's question is not empirical at the level it is posed. It becomes empirical once an attribution *regime* is stipulated — and then the question is which regime is defensible, which is normative and institutional, not psychometric.

---

## 6. Five direct challenges to the mission's premises

**(i) Individual attribution is an institutional requirement, not an epistemic discovery.** Universities must issue individual grades; employers assign individual responsibility; professions license individuals. No finding about distributed cognition relaxes that. The research question should therefore be: *given that attribution must be individual, which attribution claims are defensible and which must be abandoned?* That is answerable. "Can competence be validly attributed" is not.

**(ii) Assessment is probably the wrong locus.** Artefact-generatability was always assessment's weak link — ghost-writing, essay mills, purchased tutoring. AI changes the *price* of artefact production, not the *logic* of the inference. The crisis is a cost shock to an inference that was always fragile. If so, the interesting question is mechanism-design and verification-cost: what is the cheapest evidence separating a person who can do X from one who can procure X? Note too that the brief's proposed remedy — process evidence — is itself generative (AI can produce logs, reflections, quality evaluations, as the brief concedes). Process-based assessment inherits the same vulnerability with an arms race dynamic, plus surveillance cost and inequity. **I regard the brief's implicit optimism about process evidence as its least defensible methodological commitment.**

**(iii) The economic framing is a choice, and its central premise is unsettled.** "Which individually acquired competencies remain valuable" presupposes a market arbiter and a knowable future task distribution; neither is available. Deming says we do not know how to produce the higher-order skills becoming more valuable; the human-capital/signalling dispute is unresolved; nobody can specify the 2035 task distribution that would fix the answer. Alternative purposes for IT education — epistemic, civic, developmental — appear nowhere in the brief. The economic frame may be right; it is not argued for.

**(iv) "Agentic" is operational autonomy with a normative tail.** Kahl ([2026, *Discover AI* 6:1187](https://doi.org/10.1007/s44163-026-01675-5)) documents "category inflation": planning, tool use, persistence and reduced prompting are real engineering properties but do not show the system authors the standards it is evaluated against. His warning is the mission's problem: "the principal danger lies in attributing agency where continuity, authorship, and responsibility are structurally absent." For assessment this yields a sharp reformulation: if agentic systems execute workflows under externally specified standards, the human's residual contribution is **standards authorship** — deciding and revising what counts as good. That is exactly the competence the mission cares about and exactly what process traces cannot evidence, because a trace of compliance is indistinguishable from a trace of judgement.

**(v) The evidence base cannot carry the strong conclusion.** Li et al.'s realist synthesis is the best available audit and is devastating in a direction the brief under-reads. Of 93 studies: 6 randomised; 49 report no learner behaviour toward AI output; 69 report no AI-independent learning measure; 4 report both. But two facts matter more here. First, **no learner-, task- or assessment-level moderator showed an interpretable corpus-level association with substitution** — assessment regime is illustrated in a single study, with 82 of 93 studies formative. The hypothesis that assessment design determines extension versus substitution has, at corpus level, no support. Second, the corpus is 67% generic/education/arts and the authors' own Boolean exclusion of engineering and medical terms "removed learner-level studies, chiefly in computing and engineering courses". **For a mission about master's-level IT education, the evidence base is close to empty.** Bergh et al., found late in my search, is a partial exception: 55 undergraduates, one session, preprint.

---

## 7. Reflexive note

The brief asks what can legitimately be inferred about the human contributor's competence from the artefact and its provenance. Put more strongly: the question has no determinate answer — not because provenance is thin, but because the counterfactual is unbounded. "How competent is this person without AI" is answerable only relative to a stipulated task distribution and tool set; that is a stipulation, not a measurement. Provenance addresses a different problem (attribution of *authorship*).

A note on my own position: four of the most relevant sources were blocked (see log below), so the shape of this memo reflects what an agent without institutional library access could reach. That is a real limit of any "independent" adversarial view produced this way — and the same limit will afflict the final brief's evidence base.

---

## Claims and confidence

| Claim | Status | Key sources | What would change my mind |
|---|---|---|---|
| Structured, pedagogy-preserving AI tutoring can raise *unaided* post-test performance relative to in-class active learning | **Emerging** | Kestin 2025 (n=194, ES 0.63–1.3) | Replication outside Harvard physics; a delayed post-test showing decay |
| AI tutoring raises measured learning in low-resource field settings, with some transfer to untaught content | **Emerging** | De Simone 2025 (0.31 SD; third-term exam 0.206 SD) | Evidence the 0.206 is test-practice artefact; correction for 64% vs 50% completion |
| Unscaffolded generative assistance during practice, with an unaided outcome minutes later, depresses measured performance | **Emerging** | Bastani 2025 (≈0.2 SD, one school, corrected); Bergh 2026 (41% vs 53% recall, 48 h) | A multi-site, difficulty-matched, ≥1-month delayed far-transfer RCT upgrades this to established; a failed replication removes it |
| The performance–learning dissociation is a general property of practice, not specific to AI | **Established** | Soderstrom & Bjork 2015 | Nothing plausible; large, old literature |
| The pooled "AI improves learning" effect (g≈0.67) is not a credible estimate of durable learning | **Emerging** | Wu 2026 (I²=91.4%; critical thinking g=1.008; 3/35 negative); 0.10 SD benchmark via De Simone 2025 | A pre-registered meta-analysis restricted to delayed, AI-independent, far-transfer outcomes |
| Usage pattern (whether the learner processes output) is the best-supported moderator | **Emerging** | Shen & Tamkin 2026 (3/6 patterns); Bastani GPT Tutor arm; Bassner hint tutor; Li 2026 (9 extension vs 1 substitution of 21 codable) | Corpus-level moderator evidence; Li 2026 reports none |
| Assessment regime (formative vs summative, product vs process) determines substitution | **Speculative** | Li 2026 (one summative study; no corpus-level association) | A multi-site study varying assessment regime within course and discipline |
| Agentic systems show the same or larger effects than conversational ones | **Speculative** | Shen & Tamkin (authors' own extrapolation); no empirical study located | Any study using an actual agentic system with an AI-independent outcome |
| Offloading is constitutive of cognition when the offloaded demand is extraneous | **Theoretical** | Clark & Chalmers 1998; Risko & Gilbert 2016; Bassner (germane load lower in both AI arms) | Evidence that load-type cannot be operationalised in real tasks |
| The supervision paradox, not learning deficit, is the dominant risk of delegation | **Theoretical** | Bainbridge 1983; Parasuraman & Riley 1997; Bansal 2021 | Field data on expert error-detection under varying automation reliability |
| Individual competence attribution is institutionally required, so the useful question is which attributions are defensible | **Theoretical** | Kane 2013; Li 2026 (system as unit); Bansal 2021 (team as unit) | An institutional context not requiring individual attribution |
| "Agentic" denotes operational autonomy, not agency; the term carries category-inflation risk | **Theoretical** | Kahl 2026 | A system that authors and revises its own evaluative standards |

---

## Source access log (all attempts, 8 December 2026)

| Source | URL / DOI | Status | What I read |
|---|---|---|---|
| Kestin 2025 | doi:10.1038/s41598-025-97652-6 | 200, full text | Full article incl. Methods, limitations, footnotes |
| De Simone 2025 | doi:10.1596/1813-9450-11125 / files.eric.ed.gov/fulltext/ED676624.pdf | 200 (PDF, 51 pp.) | Methods, randomisation, attrition, Tables 2–3 |
| Bastani 2025 | Europe PMC PMC12232635 (fullTextXML) | 200 | Design, Table 1 coefficients, results, discussion |
| Bastani correction | doi:10.1073/pnas.2518204122 / PMC12403119 (fullTextXML) | 200 | Correction text: affiliation-only, no coefficient change |
| Shen & Tamkin 2026 | arXiv:2601.20245v3 (HTML) | 200 | Methods, pilots, main results, qualitative typology |
| Bassner 2025 | doi:10.1016/j.caeai.2025.100537 | Abstract only (OpenAlex) | Structured abstract (methods + results) |
| Li 2026 | doi:10.1186/s41239-026-00644-3 | 200, partial | Intro, theory, full Methods, Results (≈40k of 82k chars) |
| Wu 2026 | doi:10.1057/s41599-026-07019-z | 200, partial | Abstract, Methods, results tables, bias/heterogeneity |
| Dell'Acqua 2026 | doi:10.1287/orsc.2025.21838 | **403 Cloudflare** (cf-ray a66ae567fda066bc-AMS) | Abstract only, via OpenAlex |
| Dell'Acqua working paper | SSRN 4573321 | **403 Cloudflare** (cf-ray a66ae079cd1b2d36-AMS) | Nothing |
| Brynjolfsson 2025 | doi:10.1093/qje/qjae044 | Abstract only (OpenAlex) | Abstract |
| Soderstrom & Bjork 2015 | PMID 25910388 (Europe PMC) | Abstract only | Abstract; key quotations |
| Risko & Gilbert 2016 | discovery.ucl.ac.uk/id/eprint/1508770 | 200, PDF | ≈30k of 70k chars |
| Clark & Chalmers 1998 | consc.net/papers/extended.html | 200 | ≈25k of 40k chars |
| Bainbridge 1983 | fermatslibrary.com/p/028c7a80 | 200, partial | ≈12k of 39k chars incl. all quoted passages |
| Parasuraman & Riley 1997 | doi:10.1518/001872097778543886 | Abstract only | Abstract |
| Bansal 2021 | arXiv:2006.14779 | 200 | Abstract |
| Deming 2022 | doi:10.1257/jep.36.3.75 | **403 Cloudflare** (cf-ray a66ae3421a349fd5-AMS) on AEA PDF | Abstract via OpenAlex |
| Kane 2013 | doi:10.1111/jedm.12000 | Abstract only | Abstract (eight enumerated points) |
| Kahl 2026 | doi:10.1007/s44163-026-01675-5 | 200, partial | ≈18k chars: §§1–3 |
| Bergh 2026 | arXiv:2609.21194 | 200 | Abstract |
| "Illusion of Improvement" (LLM help tool) | ieeexplore.ieee.org/document/11635908 | 200, **boilerplate only** | Nothing usable |
| World Bank landing page | documents.worldbank.org/…/099548105192529324 | 200, JS-rendered, no content | — (worked around via ERIC) |
| VoxDev commentary | voxdev.org/topic/education/how-ai-tutors-improved-learning-nigeria | **403 Cloudflare** (cf-ray a66ae0d27c3bd8cc-AMS) | Nothing |
| Crossref API | api.crossref.org | Intermittent 429 | Used OpenAlex instead |
| Semantic Scholar API | api.semanticscholar.org | 429 | Not used |

---

## What I could not establish

1. ~~What the PNAS correction to Bastani changed.~~ **Resolved after first draft.** The correction (122(34):e2518204122, 20 Aug 2025) is affiliation-only: "due to a production error, the affiliation for Osbert Bastani appeared incorrectly"; "the online version has been corrected." No coefficient, specification or figure is amended (read via Europe PMC PMC12403119). The −0.054 estimate stands as published. I record this because I had earlier flagged the correction as a live threat; it is not one. Separately, the 17% (Bastani) and 15.4% (Shen & Tamkin) figures are not in conflict: they are different studies, different denominators, and Shen & Tamkin's v1→v3 revision was a numerical correction of their own.
2. **Whether the Nigeria RCT's 14-point differential attrition** (422/657 treatment vs 337/671 control) is addressed by bounding or correction. I read the sample description, not any attrition analysis. Completers-only ITT is a live threat to 0.31 SD.
3. **The methods behind Brynjolfsson's "facilitates worker learning".** The only field evidence of positive on-the-job learning I found, and I have it at abstract level only. It could be the most important favourable datum in the area, or a weak proxy.
4. **Any empirical study using an agentic (planning, tool-using, low-prompting) system with an AI-independent learning outcome.** None located. Shen & Tamkin's expectation of larger harms in agentic settings is their speculation. The brief's "assisting → executing" transition is currently theory only.
5. **Any study of master's-level IT/professional populations with a delayed, AI-independent, far-transfer outcome.** Bergh (undergraduates, 48 h, preprint) is closest. Absence is not proof of absence, but Li et al.'s corpus exclusion of computing/engineering means such work is not even indexed.
6. **Whether the effect-size instability in Shen & Tamkin is benign.** Pilot: d = 1.7 on the quiz, d = 1.11 on speed. Main: d = 0.738, no speed effect. The authors pre-registered d = 0.85 as "half the pilot"; a second halving would be indistinguishable from zero. I could not tell whether the difference reflects design changes (five tasks → two, added syntax hints) or regression to the mean.
7. **Whether "germane load" carries the weight I place on it.** Bassner reports reduced germane load via validated self-report. If self-reported germane load does not track schema construction, my §5(a) mechanism weakens.
8. **Any corpus-level evidence that assessment regime moderates substitution.** Li et al. report none (82/93 formative, one summative). This is the largest gap between the mission's proposed leverage point and its evidence.

# Attributing competence to a person in a human–AI system: a conditional account

**Organising question (issue #1):** Can individual competence be validly attributed when performance is distributed across a human–AI system — and does the answer change as the system moves from assisting to executing the work?

**Status.** Synthesis of two independent trajectories (`research/researcher/`, `research/adversarial/`), reconciled where reconciliation is warranted, left in conflict where it is not. Evidence cut-off 8 December 2026. Labels: **established** (converging independent evidence), **emerging** (some evidence, narrow or contested), **theoretical** (argued, not measured), **speculative** (beyond the evidence).

---

## 1. Thesis

Individual competence can still be validly attributed under AI assistance — but not by reading an artefact, and not by accumulating process documentation. It can be attributed where the assessment **stipulates a counterfactual and manufactures an occasion to observe it**: an observation of the person under conditions the system did not produce.

Attribution has not become impossible; the relation between documentation and warrant has changed. As systems absorb more of the workflow, the evidence available to assessors grows — logs, traces, decision records, reflections — while its evidential value falls, because provenance produced by the same causal process as the work is a second output of that process, not an independent observation of the person **[theoretical]**. Documentation rises; warrant declines. That crossing is what makes assisting-to-executing a change in kind for assessment, and why "assess the process" fails where it is most needed.

What survives is a different object. Under execution the residual human contribution relocates from production to **standards authorship**: deciding, and revising, what counts as good **[theoretical]** — the construct with the strongest claim to economic durability here and the weakest to measurability.

---

## 2. The question, reformulated

Competence is not a determinate quantity assessment captures or misses; it is fixed by stipulation — which tasks, under which tool conditions, to what standard. Kane: "it is the proposed score interpretations and uses that are validated and not the test or the test scores", and "more-ambitious claims require more support than less-ambitious claims" (2013, abstract) **[established, as measurement theory]**. "Are existing assessment approaches still valid?" is therefore ill-formed.

The second consequence is institutional. Individual attribution is not an epistemic discovery but a requirement: universities issue individual grades, employers assign responsibility, professions license individuals **[theoretical]**. No finding about distributed cognition relaxes it. The question worth asking is:

> Given that attribution must be individual, which stipulated counterfactuals are defensible for which uses, at what ambition — and which must be abandoned?

That is answerable, and it explains the apparent disagreement between the trajectories: the problem is conceptual at stipulation and empirical at whether a stipulated occasion discriminates.

---

## 3. What the evidence establishes, and what it does not

**Assistance raises measured performance [established].** Bastani et al. (2025) randomised ~1,000 students across ~50 Turkish high-school classes: unrestricted assistance scored 0.137 above control on assisted practice (48% over a control mean of 0.284), the guarded tutor 0.361 (127%). Bassner et al. (2026) found the same in a TUM CS1 course (N = 275): 71.84%, 57.50% and 29.85% on exercise scores, η²g = .179; Bergh et al. (2026) report 89% versus 69% on coding in 55 undergraduates **[emerging — preprint]**. This is the most secure claim in the area, and it is about performance.

**The gains do not become capability — but the deficit is smaller and narrower than usually reported [emerging].** Bastani et al.: the unrestricted arm scored 0.054 *below* control on an unassisted, incentivised exam (SE 0.022, control mean 0.321, SD 0.277) — roughly 0.2 SD — while the guarded tutor was indistinguishable from control. Bassner et al.: pre–post gains of 0.83, 0.71 and 0.85, group × time p = .773, no comprehension difference (p = .136). Shen and Tamkin (2026): a 27-point comprehension check fell 4.15 points (15.4%, d = 0.738) with no speed-up, in 52 professional programmers learning an unfamiliar library.

Two corrections must travel with this. The magnitude is ≈0.2 SD, not "17% below control": 17% of a low control mean is a small absolute difference, and the relative figure is rhetorically misleading. And the scope is **one design family** — unscaffolded assistance, short exposure, unfamiliar material, outcome measured minutes later with the tool removed. Kestin et al. (2025; crossover RCT, n = 194, Harvard physics), where the tutor is the *medium* rather than an assistant, sits outside it and reverses the sign (median 4.5 versus 3.5; up to 1.3 SD by quantile, with ceiling effects) **[emerging]**. De Simone et al. (2025; 9 Nigerian schools, 6 weeks, ITT 0.31 SD, 0.206 SD on a transfer exam) agrees, with 14-point attrition still live **[emerging]**. Three of Shen and Tamkin's six interaction patterns scored at or above 65% while using AI **[emerging — clusters of two to seven]**. The defensible statement: assistance does not produce capability, and *one way of deploying it* produces a small, short-lived deficit.

**The positive literature is not a counterweight [emerging].** Wu et al. (2026; 35 studies) report g = 0.670 with I² = 91.4% and 3 of 35 negative; Mo et al. (2026; 66 studies) report g = 1.14. Against the 0.10 SD median De Simone et al. supply for education RCTs in low- and middle-income settings, these describe measurement practice. An effect six to eleven times the field median, with heterogeneity above 90%, is not an estimate of durable learning.

**Where the evidence stops [established, as an absence].** Li et al.'s synthesis of 93 studies found 49/93 reporting no learner behaviour toward AI output, 69/93 no learning measure independent of AI assistance, 4/93 both. Three gaps matter. There is **no agentic evidence**: no study uses a system that plans and executes multi-step workflows with an AI-independent outcome. There is **near-empty IT coverage**: the review's Boolean exclusion of engineering terms "removed learner-level studies, chiefly in computing and engineering courses". And there is **no corpus-level moderator**: "no learner-, task-, or assessment-level moderator showed an interpretable corpus-level association with substitution", so the hypothesis that assessment design determines extension versus substitution has no corpus-level support. The one review of agentic deployment (Research Square preprint, unrefereed) finds evidence "strongest for bounded artifact quality and weakest for durable learning" **[emerging]**.

One provenance correction. The Researcher reports reading Bassner et al. "in full via the TUM repository copy". I retrieved that record (`mediatum.ub.tum.de/1860410`, HTTP 200): metadata whose "Volltext / DOI" field points to the blocked publisher DOI, with no article body. Every Bassner figure here is therefore abstract-level; all of them appear in the abstract, so the argument holds, but the provenance claim is not reproducible.

## 4. Competing explanations

**Difficulty removal [established].** Performance and learning are dissociable in general (Soderstrom & Bjork, 2015); manipulations that inflate performance routinely depress retention. AI is then an efficient difficulty-remover and Bastani et al. an instance of the desirable-difficulties literature — which predicts where the effect vanishes: where difficulty is preserved by design.

**Offloading as constitutive [theoretical].** Risko and Gilbert (2016): "any benefit of offloading will be contingent on the fact that the demand being offloaded is unnecessary with respect to the learning goal." Offloading extraneous demand is good; germane, not. That both AI arms in Bassner et al. reported reduced *germane* as well as extraneous load is the predicted mechanism, though it rests on self-report.

**Attribution failure as a difference in kind [theoretical, with emerging support].** The original disagreement resolved into a distinction both trajectories now hold: the *dissociation* is generic, but the *attribution failure* is specific to generative AI, because the causal path from person to artefact can run wholly outside the person. Massed practice inflates performance while the learner still produces it; a delegated workflow does not.

**The instruments were always performance instruments [theoretical].** The corollary is "we can no longer tell, and we never really could". That proves too much: every assessment strips the person — no notes, no compiler, no colleague — so if stripping invalidated measurement, competence was never measurable. The question is never whether to strip but which stripping represents the target domain.

## 5. Validity and the counterfactual

Kane treats validation as the evaluation of an interpretive argument from performance to score, score to generalisation, generalisation to attribute, attribute to decision (scoring, generalisation, extrapolation, implication). His rule does the work: "evidence for a particular assumption supports a claim for validity if and only if the interpretive argument includes that assumption" (2006, pp. 135–136).

Applied to "this person is competent", the argument needs an assumption rarely written down: **that the performance was caused by the person's own cognitive activity** **[theoretical]**. Conventionally it is so secure as to be invisible — the treatment of cheating is the tell, classified as construct-irrelevant variance, score variance "not from knowledge of the underlying construct" (Impara & Foster, p. 92). Undetected co-production is that failure generalised from exception to default.

The trajectories' most important reconciliation concerns this premise. The Researcher called it unstated; the Adversarial objected that it is *stipulated* — written into assessment's genre conventions, where closed-book means no book and unseen means unseen — so AI breaks the convention rather than exposing a hidden premise. It then conceded the larger point: for a capability claim, the unaided probe "is not a confound to be controlled; it is the thing being asserted" (rebuttal §1). Both are right about different things. **The probe is the referent of the claim; the stipulation is how a genre names which probe it means.** The failure is one of specification, with a known repair shape, not a discovery that invalidates assessment.

On Kane's chain the consequences are uneven. **Scoring** survives: a co-produced artefact can be graded reliably. **Generalisation** survives but changes referent — the score now generalises to performance-with-this-tool. **Extrapolation** fails for an unaided-capability target, because the causal path from attribute to score runs through the model. **Response-process** evidence is structurally unavailable: the relevant process is partly inside a system not inspectable by the assessor. And evidence-centred design presumes one agent generating observable behaviour (Mislevy et al., 2004), so an ensemble claim substituted for an individual claim substitutes the object rather than rescuing the inference.

## 6. Process evidence: traces and probes

The intuitive repair is to assess the process; the strongest result in either trajectory is that this fails structurally rather than technically.

A provenance record produced by the same system that produced the work is a second output of the same causal process **[theoretical]**: more logging converges on more of the same. Process assessment has been validated only against other co-produced measures — Sadowski and Oliveira's DRIVE pilot reports interaction-quality scores correlating with essay scores at r = .54, a relation between two things the dyad produced, and calls its findings exploratory **[emerging — single case, abstract only]**. Detection is no alternative: detectors are "neither accurate nor reliable" (Weber-Wulff et al., 2023) and are biased toward classifying text as human-written, with higher false-positive rates for non-native English writers (Liang et al., 2023) **[established]** — so a provenance regime concentrates its error on identifiable populations.

Two adversarial additions sharpen this. **Strategic production**: a student can perform reflection for a rubric with no AI involved, and once the trace *is* the assessment, the trace becomes a target. And the **dilemma**: any trace rich enough to evidence judgement is instruction-followable by an agent asked to produce it; any trace not instruction-followable is too thin to evidence judgement.

What survives is not a trace but an *occasion* — synchronous, observed, not obviously scaleable. The load-bearing distinction is between a **trace** and a **probe** **[theoretical]**. A trace is generated by the same causal process as the artefact. A probe is generated by a manipulation the system did not author, and its content is the person's sensitivity to a perturbation: whether they revise a standard when a case is underdetermined, resist an output subtly wrong in a way their standard should catch, and can say why a defensible alternative was rejected. The Adversarial's critique, in its defensible form, becomes: *no artefact or trace can evidence judgement without a designed perturbation* — a claim both trajectories hold, and one falsifiable by building a counterexample.

Not established: that any such probe works. No study validates a process measure against an AI-absent criterion, and none shows engineered occasions transfer — that seeded error-detection predicts real oversight performance. The objection belongs in the brief as a design risk: a programme built on "generate your own counterfactual" may find its error-detection task measured error-detection-task performance **[speculative]**.

## 7. Judgement, supervision and standards authorship

**Evaluative judgement** — "the capability to make decisions about the quality of work of oneself and others" (Tai et al., 2018) — is the best-developed candidate. Bearman et al. (2024) argue it becomes more central, not less: "AI has widened the gap between our capability to produce work, and our capability to evaluate the quality of that work" — while cautioning that "we should not assume that because the act of using generative AI exercises evaluative judgement, students are developing good evaluative judgement" **[theoretical]**. No validated instrument exists in this base, and its assessment has the co-production problem one level up: a judgement about an AI output can itself be produced by an AI.

**Supervision** is what the automation literature predicts. Parasuraman, Sheridan and Wickens (2000) establish that automation spans four function classes at a continuum of levels and "does not merely supplant but changes human activity"; Santoni de Sio and van den Hoven (2018) require tracking and tracing. The Researcher's framing met an objection that holds: supervision survives **normatively**, not **evidentially** **[theoretical]**. Its evidential occasions are removed by the technology — supervision is displayed only when the system errs, errors are rare and silent — and Shen and Tamkin show the mechanism from the other side, the control group learning because it met and resolved errors while assisted participants "encountered few or no errors".

**Standards authorship** follows from taking operational autonomy seriously. Kahl (2026) documents "category inflation" in *agentic*: planning, tool use and persistence are engineering properties that do not show a system authors the standards it is evaluated against, and "the principal danger lies in attributing agency where continuity, authorship, and responsibility are structurally absent" **[theoretical]**. If executing systems work to externally specified standards, the human contribution is deciding and revising the standard — more specific than supervision, and closer to what the organising question is about.

It is also the least evidencable: a trace of compliance is indistinguishable from a trace of judgement *as a trace*, which is why §6's probe is the only route left. Bainbridge's warning cuts against optimism — of the human asked to validate a system that outperforms them, "the human monitor has been given an impossible task", and automated systems are "riding on their skills, which later generations of operators cannot be expected to have" **[theoretical, 43 years old]**. It is the right object and an unvalidated one, and the two facts connect: right because residual contribution is where the human remains; unvalidated because residual contributions are what co-produced evidence cannot isolate.

## 8. The economic question (issue #12)

The mission asks which individually acquired competencies remain valuable, who determines that, on what grounds. From this base, no claim at the granularity the question invites is supportable; three conditional claims are. What exists is thin and mostly about performance. Dell'Acqua et al. (2026; 758 consultants) found +12.2% tasks completed, 25.1% faster and higher quality *inside* the model's competence frontier, and 19% less likely to be correct *outside* it **[emerging — abstract only]**. Brynjolfsson et al. (2025; 5,172 agents) report +15% issues resolved per hour with "evidence that AI assistance facilitates worker learning", alongside small quality declines for the most experienced **[emerging — abstract only; the methods behind the learning claim were not inspected, and it is the only positive on-the-job learning datum found]**. Vaccaro et al. (2024; 106 experiments) find human–AI combinations performing worse than the better of human or AI alone (g = −0.23), with losses in decision tasks and gains in content creation **[emerging — mostly pre-LLM]**. Deming (2022) finds human capital explains at least a third of within-country earnings variation and that higher-order skills are increasingly valuable, with the qualification that "the technology for producing these skills is not well understood" **[established, economics; abstract only]**.

*Competencies whose value lies in judging quality rather than producing volume plausibly retain value — on argument, not wage evidence* **[theoretical]**: if production is cheap and evaluation is not, the binding constraint moves to evaluation (Bearman et al.), and the residual role under specified standards is authorship of them (Kahl). There is no wage, hiring or job-posting evidence in this base at IT-occupation granularity. The normative assumption is that employers will pay for judgement — exactly what a signalling account denies: if credentials largely signal, AI damages the signal's credibility rather than the competence's value, and proctoring becomes signal repair rather than learning improvement **[theoretical — Spence not read at source]**.

*Verification competence — knowing where the system's competence ends — is the best-evidenced candidate, evidenced as a failure mode rather than as a competence* **[emerging]**: Dell'Acqua's jagged frontier, Fein et al.'s documented agent pathologies (rewrite loops, deprecated APIs, plausible-but-broken test skeletons) and Vaccaro's decision-task losses establish that the errors are real and ordinary in IT work. None establishes that anyone can be trained to detect them, or that detection transfers. And *no specific technical content can be assigned a value trajectory from this evidence* **[established, as an absence]**: task-level exposure is not skill devaluation, exposure measures (Eloundou et al., 2024 — record only) measure exposure rather than price, and the displacement and reinstatement literature predicts both directions at once.

Two normative assumptions in the question should be surfaced, not adopted: the economic frame presupposes a market arbiter with knowable demand, and that curriculum *should* track labour demand. The Adversarial's challenge is right and should not be quietly absorbed — alternative purposes, epistemic, civic and developmental, are absent from the mission. My view is that the frame is not optional, since graduates bear the opportunity cost, but that it should enter as one input rather than as the criterion.

One convergence: under execution the economically defensible competence and the assessable competence are the same construct — standards authorship. Encouraging in one respect, alarming in another: both rationales rest on a construct with no validated instrument and with evidential occasions the technology removes.

## 9. Implications for master's IT education

The best-supported moderator across every design in the base is not AI presence but **whether the learner processes the output**: Bastani's guarded tutor, Bassner's hint tutor, three of Shen and Tamkin's six patterns and Kestin's constrained design converge on it **[emerging]**. That is a pedagogy and workflow variable, and it relocates the intervention upstream of assessment — the Adversarial's sharpest contribution, conceded by the Researcher as the most actionable finding in the base.

Defensible assessments are those that generate their own counterfactual — bounded tool use with a withheld-tool probe, artefact defence under adversarial questioning, error-detection tasks seeded with plausible failures, longitudinal work in which the person's contribution is observable because the system's is limited **[theoretical — a hypothesis, not a finding]**. Each manufactures an occasion rather than hoping to observe one. Each is also costlier per student, more intrusive, exposed to strategic production, and unvalidated against a criterion.

Ambition should be matched to use, and stated **[established, as measurement principle]**. A low-ambition claim ("this person can produce work of this quality with the tools of the trade") is probably defensible and probably what employers want. A high-ambition claim ("unaided") is unsupported for co-produced work and may be worthless in a domain that no longer contains the unaided task. Grades that do not state which claim they support are the actual validity failure — not the presence of AI.

Programme-level claims about agentic systems should be withheld **[established, as an absence]**: there is no learning-outcome evidence for executing systems, the IT-specific corpus is close to empty, and the one review of agentic deployment finds authentic deployments "mostly short, single-site, and weakly connected to tested oversight arrangements".

## 10. Open questions and a research agenda

**Variance decomposition.** What proportion of performance variance under genuine execution is attributable to the person, against tool condition and task? A generalisability-theory study across a person × tool-condition × task design would estimate it; none exists, and it converts §12's dispute into an empirical one.

**Probe transfer.** Does performance on an engineered occasion — seeded error-detection, standards revision under underdetermination — predict real oversight performance? The cheapest decisive study available, and the constructive programme rests on it.

**Discrimination per unit cost.** Which verification mechanism buys most discrimination between a person who can do X and one who can procure X, at what cost to students, with what error distribution across populations? This reframes the problem as mechanism design, which generates comparative predictions where a validity audit terminates in "unvalidated".

**Calibration drift.** Does assessors' confidence in co-produced process evidence rise faster than its predictive validity, and does the gap widen with autonomy? The inversion thesis predicts it, and it is measurable from existing institutional data.

**IT-specific replication.** Any adequately powered, delayed (≥1 month), AI-independent, far-transfer study in higher-education IT. Li et al.'s corpus exclusion means such work is not even indexed: the gap is not that the studies are weak but that they are absent.

## 11. Reflexive note (issue #16)

This document is itself co-produced: a human owner set the mission and epistemic rules, a Researcher and an Adversarial Researcher produced opposing trajectories, a Synthesist reconciled them, all running through an agentic research system. What can be inferred about the human contributor?

Provenance supports claims about **process**, and they are checkable: sources are recorded with access status, contradictions were deliberately sought, a correction notice was retrieved and checked, and an access claim was falsified on re-inspection (§3). That is a real and inspectable achievement. It does not support a claim about the owner's **capability**, because the counterfactual was not run: the same person producing this without the system is not an available observation.

What the record does show is **standards authorship**: the owner specified what counted as good — evidence-labelled claims, preserved disagreement, no forced consensus, no promotional framing — and the adversarial role was a designed perturbation, an engineered occasion in the sense of §6. That the perturbation produced eleven substantive changes to claims, scope or wording (see `change-log.md`) is weak evidence that the prescription is implementable, and weak for three reasons: n = 1; no criterion measure exists; and the perturbation was designed by the system it was meant to test. Provenance here addresses *authorship attribution*, a different problem from *competence attribution*. The separate methodological account develops the division of labour and verification record; this section is not a case study in favour of the method.

## 12. What remains contested

**Contested but resolvable: the weight of the negative findings [emerging, disputed].** The Researcher holds that an immediate post-test *without* the tool is strictly more informative about the person than one *with* it, however narrow its scope, so the negatives are not weaker in kind than the positives. The Adversarial holds that the harm evidence is one design family that must not be reported as a general finding. Both are right about different things — instrument informativeness versus external validity — and neither rebuts the other.

**Contested, not resolvable by evidence alone: the economic frame [theoretical, normative].** Whether IT education should be justified primarily by labour-market value is normative, and the evidence base contains almost no value evidence. The frame should be adopted explicitly and defended, not assumed.

**Genuinely unresolved: threshold or continuum [theoretical vs speculative, no evidence either way].** This bears directly on the second half of the organising question. In its best form the Researcher's position is that under execution the counterfactual does not merely become harder to run but ceases to be constructible, because "the same person doing the same task without the system" is no longer a task the domain contains — so the assessable object changes in kind, from production to oversight, and what can be validated is a different claim. In its best form the Adversarial's position is that the automation literature establishes a *continuum* of levels, that a continuum yields a declining fraction rather than a threshold, and that assessment has always probed tasks no longer extant in practice — long division by hand, essays without a spell-checker — so the failure under execution is one of **relevance**, not **validity**, and the measurable quantity is the person's share of score variance.

The Researcher moved most of the way in response, conceding that the change is qualitative relative to a target of unaided capability and not at all relative to a target of capability-in-the-workflow. That narrows the dispute: what remains is whether, given a stipulated unaided-capability construct, there is a point at which the probe is unconstructible or merely increasingly irrelevant and low-variance. **Neither side has evidence, and the dispute is not currently empirical**: no variance decomposition exists, the automation literature supports the continuum reading structurally, and the construct-relative argument supports the threshold reading stipulatively. What would settle it is a study estimating the person component of variance under execution — materially non-zero and stable across tool conditions would falsify the threshold claim; approaching zero would mean a different object must be assessed.

The practical stakes are asymmetric. The threshold reading yields "redesign assessment around manufactured counterfactuals"; the continuum reading yields "estimate the variance share, report it honestly, then decide what ambition the number supports". The second is more defensible and less inspiring, and a brief adopting the first without the second will be understood to claim more than the evidence supports.

## Claims and confidence

| # | Claim | Status | Key sources | What would change it |
|---|---|---|---|---|
| 1 | Unconstrained assistance substantially raises measured task performance | **Established** | Bastani 2025; Bassner 2026; Bergh 2026 | Pre-registered multi-site trial with null performance effects |
| 2 | Unassisted performance after assisted practice runs ≈0.2 SD below control in short-exposure designs | **Emerging** | Bastani 2025 (−0.054, SD 0.277); Shen & Tamkin 2026 (d = 0.738) | Difficulty-matched, ≥1-month delayed far-transfer study showing no deficit — or one that widens |
| 3 | AI does not raise measured capability where capability is tested | **Emerging** | Bassner 2026 (p = .773); Shen & Tamkin 2026 | Delayed, AI-independent transfer test showing preserved gains |
| 4 | The deficit is specific to one design family | **Emerging** | Kestin 2025 (sign reverses); De Simone 2025 (0.31 SD); Shen & Tamkin (3/6 patterns) | Family-independent deficit across difficulty-preserving designs |
| 5 | Performance and learning are dissociable in general | **Established** | Soderstrom & Bjork 2015; Deslauriers 2019 | Nothing plausible |
| 6 | The attribution failure is AI-specific in kind, though the dissociation is generic | **Theoretical** | Researcher §4; Adversarial rebuttal §2 | Co-production shown to leave the person's causal contribution intact |
| 7 | Pooled "AI improves learning" effects (g 0.67–1.14) are not credible durable-learning estimates | **Emerging** | Wu 2026 (I² = 91.4%); Mo 2026; De Simone 2025 base rate | Meta-analysis restricted to delayed, AI-independent, far-transfer outcomes |
| 8 | Every competence attribution contains a counterfactual warrant fixed by genre stipulation | **Theoretical** | Kane 2013; Kane 2006, pp. 135–136; Messick 1989 | Validation study supplying the warrant empirically for a co-produced task |
| 9 | Provenance from the same process is not independent evidence about the person | **Theoretical** | Liang 2023; Weber-Wulff 2023; Sadowski & Oliveira 2026 (r = .54) | Process measure predicting AI-absent capability with equitably distributed error |
| 10 | Whether the learner processes the output is the best-supported moderator | **Emerging** | Bastani 2025; Bassner 2026; Shen & Tamkin 2026; Kestin 2025 | Corpus-level moderator evidence — Li 2026 reports none |
| 11 | Assessment regime determines extension versus substitution | **Speculative** | Li 2026 (no corpus-level association) | Multi-site study varying regime within course and discipline |
| 12 | Supervision survives normatively, not evidentially; the residual contribution is standards authorship | **Theoretical** | Bainbridge 1983; Parasuraman et al. 2000; Kahl 2026 | Validated oversight measure; standards scored reliably from perturbation tasks |
| 13 | Judgement and standards authorship are the economically durable competencies | **Theoretical** | Bearman 2024; Kahl 2026; Deming 2022; Dell'Acqua 2026; Vaccaro 2024 | Wage or hiring evidence at IT-occupation granularity, either way |
| 14 | No learning-outcome evidence exists for executing systems; IT evidence near-absent | **Established (as absence)** | Li 2026 (4/93; corpus excludes computing); agentic review preprint | Any adequately powered study with an AI-independent outcome |
| 15 | The person's share of variance declines continuously with autonomy rather than crossing a threshold | **Theoretical, contested** | Adversarial rebuttal §1; Parasuraman et al. 2000 | The variance decomposition of §10 |
| 16 | Under execution the counterfactual probe becomes unconstructible | **Speculative, contested** | Researcher §7; conceded as construct-relative in response §1 | Same study, showing a non-zero and stable person component |

---

## Bibliography

**[read]** = full or substantial text acquired; **[abstract]** = publisher/index abstract only; **[record]** = bibliographic verification without text.

**Validity and measurement**

- American Educational Research Association, APA & NCME (2014). *Standards for Educational and Psychological Testing*. [quoted via Folger et al., 2024, **[read]**]
- Kane, M. T. (2006). Content-related validity evidence in test development. In Downing & Haladyna (Eds.), *Handbook of Test Development*. **[read]**
- Kane, M. T. (2013). Validating the interpretations and uses of test scores. *Journal of Educational Measurement*, 50(1), 1–73. **[abstract]**
- Messick, S. (1989). Validity. In R. L. Linn (Ed.), *Educational Measurement* (3rd ed.). [secondary, **[read]**]
- Mislevy, R. J., Almond, R. G., & Lukas, J. F. (2004). *A brief introduction to evidence-centered design* (CSE Report 632). CRESST. **[read]**

**Learning, performance and AI assistance**

- Bastani, H., Bastani, O., Sungu, A., Ge, H., Kabakcı, Ö., & Mariman, R. (2025). Generative AI without guardrails can harm learning: Evidence from high school mathematics. *PNAS*, 122(26), e2422633122. **[read]**; correction 122(34), e2518204122, affiliation only **[read]**
- Bassner, P., Lenk-Ostendorf, B., Beinstingel, R., Wasner, T., & Krusche, S. (2026). Less stress, better scores, same learning. *Computers and Education: Artificial Intelligence*, 10, 100537. **[abstract]**
- Bergh, et al. (2026). arXiv:2609.21194. **[abstract — preprint]**
- De Simone, M., et al. (2025). *World Bank Policy Research Working Paper 11125*. **[read]**
- Deslauriers, L., McCarty, L. S., Miller, K., Callaghan, K., & Kestin, G. (2019). Measuring actual learning versus feeling of learning. *PNAS*, 116(39), 19251–19257. **[read]**
- Kestin, G., Miller, K., Klales, A., Milbourne, T., & Ponti, G. (2025). AI tutoring outperforms in-class active learning. *Scientific Reports*, 15, 17458. **[read]**
- Li, C., Abdul Hanid, M. F., & Zhang, M. (2026). Beyond the tool: A systematic realist synthesis of cognitive agency in human–GenAI interaction in higher education. *IJETHE*, 23, 64. **[read, partial]**
- Mo, et al. (2026). *Computers and Education: Artificial Intelligence*, 10, 100536. **[abstract]**
- Shen, J. H., & Tamkin, A. (2026). *How AI impacts skill formation* (arXiv:2601.20245v3). **[read; v1 and v3 compared]**
- Soderstrom, N. C., & Bjork, R. A. (2015). Learning versus performance. *Perspectives on Psychological Science*, 10(2), 176–199. **[abstract]**
- Wu, et al. (2026). *Humanities and Social Sciences Communications*, 13, 684. **[read, partial]**

**Process evidence, judgement and assessment design**

- Bearman, M., Tai, J., Dawson, P., Boud, D., & Ajjawi, R. (2024). Developing evaluative judgement for a time of generative AI. *Assessment & Evaluation in Higher Education*, 49(6), 893–905. **[read]**
- Fein, B., Fraser, G., & Herbold, S. (2026). AI-driven software development: A new course concept and assessment model. *ICSE-SEET '26*, 386–396. **[read]**
- Liang, W., Yuksekgonul, M., Mao, Y., Wu, E., & Zou, J. (2023). GPT detectors are biased against non-native English writers. *Patterns*, 4(7), 100779. **[read]**
- Sadowski, B. M., & Oliveira, M. (2026). Protecting assessment validity in AI-augmented higher education. *Assessment in Education*, 33(6), 638–652. **[abstract]**
- Tai, J., Ajjawi, R., Boud, D., Dawson, P., & Panadero, E. (2018). Developing evaluative judgement. *Higher Education*, 76(3), 467–481. **[abstract]**
- Weber-Wulff, D., et al. (2023). Testing of detection tools for AI-generated text. *International Journal for Educational Integrity*, 19, 25. **[abstract]**

**Cognition, automation and agency**

- Bainbridge, L. (1983). Ironies of automation. *Automatica*, 19(6), 775–779. **[read, partial]**
- Kahl (2026). Category inflation in "agentic AI". *Discover AI*, 6, 1187. **[read, partial]**
- Parasuraman, R., Sheridan, T. B., & Wickens, C. D. (2000). A model for types and levels of human interaction with automation. *IEEE TSMC-A*, 30(3), 286–297. **[abstract]**
- Risko, E. F., & Gilbert, S. J. (2016). Cognitive offloading. *Trends in Cognitive Sciences*, 20(9), 676–688. **[read, partial]**
- Santoni de Sio, F., & van den Hoven, J. (2018). Meaningful human control over autonomous systems. *Frontiers in Robotics and AI*, 5, 15. **[read]**

**Economic and professional value**

- Brynjolfsson, E., Li, D., & Raymond, L. R. (2025). Generative AI at work. *Quarterly Journal of Economics*. **[abstract]**
- Dell'Acqua, F., et al. (2026). Navigating the jagged technological frontier. *Organization Science*, 37(2). **[abstract]**
- Deming, D. J. (2022). Four facts about human capital. *Journal of Economic Perspectives*, 36(3), 75–102. **[abstract]**
- Eloundou, T., Manning, S., Mishkin, P., & Rock, D. (2024). GPTs are GPTs. *Science*, 384(6702), 1306–1308. **[record]**
- Otis, N., Clarke, R., Delecourt, S., Holtz, D., & Koning, R. (2024). The uneven impact of generative AI on entrepreneurial performance. SSRN 4671369. **[abstract]**
- Spence, M. (1973). Job market signaling. *Quarterly Journal of Economics*, 87(3), 355–374. **[cited — not read at source]**
- Vaccaro, M., Almaatouq, A., & Malone, T. (2024). When combinations of humans and AI are useful. *Nature Human Behaviour*. **[abstract]**

**Unpublished**

- Integrative review of agentic AI in higher education. Research Square preprint 10.21203/rs.3.rs-11020094/v1. **[read, partial — not peer-reviewed]**

# Attributing competence in a human–AI system

### What can still be inferred, on what terms, and what changes when the system stops assisting

*Research brief for academic colleagues in higher IT education, with particular relevance to master's level. Evidence cut-off: 8 December 2026.*

---

## Executive summary

The question that organises this brief is not whether AI helps or harms learning. It is whether, and on what terms, a claim about an individual's competence can still be warranted when the performance behind it is produced jointly by that person and an AI system — and what changes when the system stops assisting and starts executing.

The brief argues three things.

**First, the evidence does not support the strong claims on either side.** What is well established is that AI assistance substantially raises measured task performance. What is emerging is that one specific design family — unscaffolded assistance, short exposure, unfamiliar material, and an outcome measured minutes later with the tool removed — can produce a deficit in unassisted performance. The magnitude is not homogeneous: about 0.2 standard deviations in Bastani's field experiment, and a larger lab effect (d = 0.738) in Shen and Tamkin's unfamiliar-library task. That is a real finding, but it is narrow, and it does not generalise into "AI harms learning". Nor does the positive literature rescue the opposite claim: as Li et al.'s audit shows, most studies in the field measure outcomes with the tool present, which confounds assistance with capability, and the pooled effects aggregate those measures. They cannot be read as evidence of durable learning.

**Second, the literature looks contradictory because its instruments measure performance, and performance and learning have always been dissociable.** Generative AI does not create that dissociation; it exploits it. The difference in kind is not that AI makes performance a worse index of learning — it always was — but that the causal path from a person's competence to the artefact can now run wholly outside the person. That is what turns an old measurement problem into an attribution problem.

**Third, the productive response is neither to abandon assessment nor to accumulate process documentation, but to make the counterfactual explicit.** Every competence claim already contains a warrant that the performance was caused by the person's own cognitive activity. Assessment genres stipulate that warrant through conventions — closed-book, unseen, timed — and those conventions do not name the class of thing now doing the work. The repair is to redraft the stipulation: state which counterfactual the claim depends on, manufacture an occasion to observe it, and match the ambition of the claim to the use it serves. Process evidence does not solve this, because a trace produced by the same system that produced the work is a second output of the same causal process. What survives is not a trace but a probe — an observation under conditions the system did not author.

For master's IT education the implication is uncomfortable but specific. The most consistent moderator across the available designs — though no single study isolates it — is not whether AI is present but whether the learner processes the output. That relocates the intervention upstream of assessment. The assessments that remain defensible are those that generate their own counterfactual; each is costlier, more intrusive, and unvalidated against a criterion. The economic case for judgement and verification is plausible but rests on argument rather than wage evidence; the economic value of standards authorship is not established. And no study located in this review provides learning-outcome evidence for executing systems, so programme-level claims about agentic AI should be withheld. Whether that is still an answer to the organising question or a substitution for it is the question the brief leaves open.

---

## 1. The question, and why the obvious version is ill-formed

The mission asks whether existing approaches to assessment remain valid when AI can generate not only artefacts but process documentation, reflective accounts and quality evaluations. The question is the right one, but its usual formulation — "are existing assessment approaches still valid?" — is not. Validity is not a property that a test or a practice possesses; it is a property of an interpretation and a use. Kane's argument-based account is explicit: "it is the proposed score interpretations and uses that are validated and not the test or the test scores", and "more-ambitious claims require more support than less-ambitious claims" (Kane, 2013). A grade that supports "this person can produce work of this quality with the tools of the trade" is making a different claim, and needs different evidence, from a grade that supports "this person can do it unaided".

There is a second reason the question needs reformulating. Competence is not a determinate quantity that assessment either captures or misses. It is fixed by stipulation: which tasks, under which tool conditions, to what standard. The stipulation is usually implicit in a genre — closed-book means no book, unseen means unseen, timed means timed — and the genre, not the psychometric model, is where the counterfactual is named. The premise is not hidden; it is stipulated by convention. Generative AI has broken the convention: the conventional exclusions (no book, no notes, no calculator) do not name the class of thing now doing the work.

The third reason is institutional. Individual attribution is not an epistemic discovery but a requirement. Universities issue individual grades; employers assign individual responsibility; professions license individuals. No finding about distributed cognition relaxes that requirement. The useful question is therefore not whether competence can be attributed to a person in a distributed system, but:

> **Given that attribution must be individual, which stipulated counterfactuals are defensible for which uses, at what ambition — and which must be abandoned?**

That question is answerable, and it explains why the debate so often talks past itself. The problem is conceptual at the point of stipulation and empirical at the point of whether a stipulated occasion discriminates. It is not a single validity crisis.

---

## 2. What the evidence shows

Claims in this section carry their status in the appendix table. In the prose, **established** means converging independent evidence; **emerging** means some evidence that is narrow or contested; **theoretical** means argued rather than measured; **speculative** means beyond the evidence.

### 2.1 Performance gains are robust

The most secure finding in the area is that assistance raises measured performance. Bastani et al. (2025) randomised nearly a thousand high-school students across roughly fifty classes in Turkey, at classroom level. On assisted practice problems, the unrestricted chatbot arm scored 0.137 above control — a 48 per cent relative gain over a control mean of 0.284 — and the guarded tutor arm 0.361, or 127 per cent. Bassner et al. (2026) found the same in a TUM introductory programming course: exercise scores of 71.8, 57.5 and 29.9 per cent for unrestricted ChatGPT, a hint-based tutor and a no-AI control respectively, with a large group effect (η²g = .179). Bergh et al. (2026) found assisted students scoring 89 versus 69 per cent on coding. Whatever else is contested, the performance effect is not.

### 2.2 The deficit is real, narrow, and design-specific

The finding that travels as "AI harms learning" is narrower than its reputation. In Bastani et al., when access was withdrawn, the unrestricted arm scored 0.054 *below* control on an unassisted, incentivised exam (SE 0.022) — against a control mean of 0.321 and a standard deviation of 0.277, roughly 0.2 SD. The guarded tutor arm was statistically indistinguishable from control (−0.004). The widely quoted "17 per cent" is a relative framing of a small absolute difference; it should be reported with the SD.

In Bassner et al., the analysed sample was 275 of 452 participants — 177 excluded (39.2 per cent), 60.8 per cent retention, across 35 sessions and 19 tutors — and the authors state that the direction of the resulting bias is not determinable from the paper. Exercise scores were 71.8, 57.5 and 29.9 per cent, but pre–post knowledge gains were 0.83, 0.71 and 0.85 across the three arms, with a non-significant group × time interaction (p = .773), and code comprehension did not differ (p = .136). This is a null result, not an equivalence result: a non-significant difference in an attrition-affected, single-session sample is evidence that no difference was *detected*, not evidence that capability was unaffected. All three arms learned; the finding is the absence of an AI increment over conventional resources. The authors' conclusion is precise: generative AI "acted primarily as a performance aid rather than a learning enhancer".

In Shen and Tamkin's randomised experiment, 52 professional programmers learning an unfamiliar Python library lost 4.15 points on a 27-point comprehension check (15.4 per cent, d = 0.738, p = .010) with no significant speed-up. (Version 1 of that preprint reported 17 per cent; version 3 corrects an arithmetic error to 15.4 per cent. Early citations of 17 per cent quote a superseded figure.)

The scope condition matters more than the point estimate. The negative studies share one design family: unscaffolded or lightly scaffolded assistance, short exposure, unfamiliar material, and an outcome measured with the tool removed. Kestin et al. (2025), a crossover RCT with 194 students in Harvard physics, sits outside that family: the tutor was the *medium* of instruction rather than an assistant, and students learned more than twice as much, by the authors' summary. But the contrast is bundled — the AI arm worked asynchronously at home, self-paced, with pre-recorded introductions, against a scheduled in-person class whose 60-minute duration is assumed rather than measured — and the outcome is an immediate post-test. The authors' regression estimate is 0.63 (which they describe as an underestimate because of ceiling effects), with quantile estimates up to 1.3 SD. De Simone et al. (2025) found a similar direction in nine Nigerian schools: an intention-to-treat effect of 0.31 SD, and 0.206 SD on a third-term exam not limited to programme content. That second figure falls to 0.134 SD (SE 0.059) after the paper's own inverse-probability-weighting correction for differential attrition (64.2 versus 50.2 per cent completion), and the paper is a World Bank working paper, not a peer-reviewed article. Shen and Tamkin's own data carry the heterogeneity: three of six observed interaction patterns scored at or above 65 per cent while using AI, and those patterns involved asking the model to explain rather than to produce.

One further datum belongs here, because it bears directly on attribution rather than performance. Bergh et al. (2026), with 55 analysed participants (59 recruited), found assisted students scored higher on coding (89 versus 69 per cent) but recalled less (in the region of 40 versus 52 per cent) and — the finding that matters most for this brief — attributed only 45 per cent of the submitted code to themselves, against 81 per cent unassisted. The recall gap was present immediately and did not widen significantly over 48 hours, which is a fact about encoding, not about forgetting. It is also the only direct measurement of the attribution relation in the evidence base, and it suggests that the relation is being reorganised from the inside.

The perception data close one route out. Students in Bastani's unrestricted arm did not perceive that they had learned less; guarded-tutor students perceived that they had performed better when they had not; Deslauriers et al. found that active-learning students learned more but felt they had learned less; and offloading is associated with inflated beliefs about one's own knowledge. Neither students' estimates of learning nor their sense of how well they performed are usable evidence of it. An assessment regime that ends in "the student says they learned" is invalid however much provenance surrounds it.

The defensible statement is therefore narrower than either headline. Structured, pedagogy-preserving tutoring can produce AI-independent gains (Kestin; De Simone, with caveats). *One way of deploying assistance*, measured one way, produces a deficit in unassisted performance — about 0.2 SD in Bastani's field experiment, and a larger lab effect (d = 0.738) in Shen and Tamkin's unfamiliar-library task; the family's magnitude is not homogeneous. And a well-scaffolded tutor can raise performance without a detectable learning increment over conventional resources (Bassner). "Assistance does not produce capability" is too strong; "assistance does not reliably produce capability, and one deployment pattern depresses a narrow unassisted outcome" is what the evidence supports.

### 2.3 The positive literature is not a counterweight

It is tempting to answer the negative findings with the meta-analytic literature, and equally tempting to dismiss that literature by its effect sizes. Neither move survives inspection. Wu et al. (2026), pooling 35 studies and 134 effects, report g = 0.670 with I² = 91.4 per cent and only 3 of 35 negative. Mo et al. (2026), pooling 66 studies, report g = 1.14 — a figure reported second-hand, because the full text could not be accessed, and therefore cited as the authors' claim rather than as a verified result.

The reason these pooled effects cannot adjudicate the question is not that they are too large to believe. It is that they aggregate outcomes measured with the tool present, across heterogeneous instruments, and a pooled estimate of that kind measures a different quantity from a single tool-absent comprehension check. The same caution applies to the anchors: Shen and Tamkin's d = 0.738 is also large by field standards, and it is a single pre-registered lab effect on an AI-absent quiz, not a pooled estimate of learning. Magnitude alone cannot rank these literatures; design features can — whether the outcome is tool-absent, delayed, transfer-oriented, and free of differential attrition. Judged by those features, the relevant finding is Li et al.'s audit: of 93 studies, 69 reported no learning measure independent of AI assistance, and only 4 reported both processing evidence and such a measure. That is a statement about what the field measures, not about how large its effects are.

This is not scepticism for its own sake, and it is not symmetric in its consequences. An immediate post-test *without* the tool is strictly more informative about the person than one *with* it, even when its scope is narrow. That is the reason the negative findings carry weight despite their size, and the reason the pooled positives cannot be imported as evidence of capability. But it does not license the inference that the negative family is a general finding: Kestin and De Simone are also tool-absent, and they point the other way.

### 2.4 Where the evidence stops

Three absences bound the argument.

There is **no learning-outcome evidence for agentic systems in this base**. No study located here uses a system that plans and executes multi-step workflows with an outcome measured independently of the system. The one review of agentic deployment located (a Research Square preprint, not peer-reviewed) finds the evidence "strongest for bounded artifact quality and weakest for durable learning", and describes authentic deployments as "mostly short, single-site, and weakly connected to tested oversight arrangements". The assist-to-execute transition, which is the mission's central concern, is currently an extrapolation.

**IT-specific coverage is near-empty in this base.** Li et al.'s search excluded engineering and medical terms; the authors disclose that the exclusion removed learner-level studies, "chiefly in computing and engineering courses", and that a re-run without the clause retrieved 82 further records that were not assessed at full text. The work exists and is indexed; it has not been synthesised, and it is not assessable here. Fein et al.'s course report is a design specification, not an outcome study; Bassner et al. is one 90-minute session in one course; Shen and Tamkin is a lab task with professional programmers. The evidence that would license generalisation to IT programmes is absent from the synthesis, not from the world.

There is **no corpus-level moderator**. Li et al. report that "no learner-, task-, or assessment-level moderator showed an interpretable corpus-level association with substitution". The hypothesis that assessment design determines whether AI extends or substitutes for learning has, at corpus level, no support. It is illustrated in single studies and asserted everywhere.

### 2.5 The autonomy constraint

The mission insists — rightly — that conversational assistants, coding assistants and autonomous agents are not interchangeable interventions. The evidence base bears this out by omission. Almost everything reviewed here involves a chat-based or completion-style assistant over minutes to weeks. Shen and Tamkin note that their chat interface "should be a lower bound for cognitive offloading since agentic AI coding tools would require even less human participation" — but that is their expectation, not a finding. Any claim that agentic systems produce larger effects is currently speculation. The categories must be kept separate in the argument, and the agentic category must be marked empty.

---

## 3. Why the evidence looks contradictory

Three explanations compete, and they are not mutually exclusive.

**Difficulty removal.** Performance and learning are dissociable in general. Soderstrom and Bjork's review states it directly: what we observe is performance, "which is often an unreliable index of whether the relatively long-term changes that constitute learning have taken place". Deslauriers et al. (2019) showed the affective version: students in active-learning classes learned more but felt they had learned less. The generic dissociation is established; the application to AI is inference. On that inference, AI is an efficient difficulty-remover, and Bastani et al. is an instance of the desirable-difficulties literature rather than a novel cognitive threat. The reading predicts where the effect should vanish — where difficulty is preserved by design — and here the evidence is mixed: Bassner's hint tutor and three of Shen and Tamkin's patterns fit, but Kestin's tutor arguably reduces difficulty by giving feedback on demand while raising learning, which the account does not predict. Difficulty removal is a good explanation of the negative family, not a complete theory of the positive one.

**Offloading as constitutive.** Risko and Gilbert (2016) define cognitive offloading as altering a task's processing requirements to reduce demand, and they supply the criterion the debate needs: "any benefit of offloading will be contingent on the fact that the demand being offloaded is unnecessary with respect to the learning goal." Offloading extraneous demand is good; offloading germane demand is not. That both AI arms in Bassner et al. reported reduced *germane* as well as extraneous load is the predicted mechanism, though it rests on self-report. The extended-mind tradition goes further: if cognition is partly constituted by external resources (Clark & Chalmers, 1998; Hutchins, 1995), removing the resource removes part of the system, not a contaminant. That tradition is a corrective to alarmism, but it proves too much for assessment, because every assessment strips the person of something — notes, compiler, colleague. The question is never whether to strip, but which stripping represents the target domain.

**Attribution failure as a difference in kind.** Here the two research trajectories in this mini-base converged after disagreeing. The *dissociation* is generic and old. The *attribution failure* is specific to generative AI, because the causal path from person to artefact can run wholly outside the person. Under massed practice the learner still produces the inflated performance; under delegation the path is severed. That is a difference in kind, not degree — but the empirical magnitudes are currently indistinguishable from ordinary difficulty-removal, so the case for AI-specificity rests on structure plus one arm of one study.

The honest conclusion from this section is negative: neither "AI harms learning" nor "AI improves learning" is supportable from the current evidence. What is supportable is that assistance raises performance, that one design family depresses a narrow unassisted outcome, and that the field cannot yet distinguish extension from substitution at corpus level.

---

## 4. Validity and the counterfactual

Kane's interpretive argument runs from performance to score (scoring), from score to a universe of similar tasks (generalisation), from that universe to the target attribute (extrapolation), and from the attribute to a decision (implication). The four-link formulation is the standard elaboration of Kane's argument; the 2013 article's body was not accessible here, so the chain is attributed to the framework as standardly stated, not quoted from the paper. Applied to "this person is competent", the chain requires an assumption that is rarely written down: **that the performance was caused by the person's own cognitive activity**. Conventionally the assumption is so secure as to be invisible. The treatment of cheating is the tell: it is classified as construct-irrelevant variance — score variance that does not come from the construct the test is meant to measure. Undetected co-production is that failure generalised from exception to default.

The consequences along the chain are uneven.

- **Scoring survives.** A co-produced artefact can be graded reliably.
- **Generalisation survives but changes referent.** The universe now contains the assistant, so the score generalises to performance-with-this-tool, not to capability.
- **Extrapolation fails** for an unaided-capability target, because the causal path from attribute to score runs through the model. This is the load-bearing failure.
- **Response-process evidence is structurally unavailable.** The relevant process is partly inside a system whose weights and search are not inspectable by the assessor, and increasingly not by the user.

The unit-of-analysis problem cuts deeper than measurement. Evidence-centred design presumes one agent generating observable behaviour (Mislevy et al., 2004). If competence is a property of a person-in-context, the honest object of assessment is the ensemble — but an ensemble claim is not a validation of the individual claim; it is a substitution of a different object.

The most important reconciliation in this brief concerns the status of this premise. One trajectory called it an unstated premise exposed by AI; the other objected that it is *stipulated* — written into assessment's genre conventions — so AI breaks the convention rather than exposing a hidden premise. The second formulation is the better one, with a qualification: the premise is named by the genre, but the naming is conventional rather than argued, and the convention does not name the class of thing now doing the work. **The probe is the referent of the claim; the stipulation is how a genre names which probe it means.** The failure is one of specification, with a known repair shape, not a discovery that invalidates assessment. That is why the brief's recommendations are specific rather than pessimistic.

This also disposes of the mission's four evidence types. **Evidence of successful task completion** is now the weakest of the four, because it is the one the artefact supplies directly and the one co-production most easily manufactures. **Evidence of individual learning** is dissociable from completion and, in the negative designs, negatively related at the point of measurement. **Evidence of effective human–AI collaboration** is real but measures the dyad, not the person; collaboration quality can be high while individual capability is static. **Evidence of independent professional judgement** is the strongest in principle and the least observable in practice, because judgement is displayed when the system errs, and errors are rare and silent. The four are not interchangeable, and only the last is plausibly a claim about a person that survives delegation. §6 adds a fifth candidate that is not an evidence type at all: **accountability** — a relation between an actor and a forum, not a kind of evidence about competence. It is a different kind of claim, about responsibility rather than capability, and it should not be folded into the four.

---

## 5. Process, provenance and reflection: traces versus probes

The intuitive repair is to assess the process: logs, decision traces, chat transcripts, reflective accounts. The most important result in this literature is that the repair fails structurally rather than technically.

A provenance record produced by the same system that produced the work is a second output of the same causal process. More logging converges on more of the same. Process assessment has been validated only against other co-produced measures: Sadowski and Oliveira's exploratory single-case study reports that a process-focused "DRIVE" assessment's interaction-quality scores correlated with essay scores at r = .54, separating "collaborative partnership from passive delegation" — but a correlation between an interaction rubric and an essay score is a relation between two things the dyad produced. It is not evidence that either tracks the person. No study in this base validates a process measure against what the person can do without the system.

Detection is no alternative. Weber-Wulff et al. (2023) tested twelve tools plus two commercial systems and concluded that available detectors are "neither accurate nor reliable", with a main bias toward classifying output as human-written and with performance degraded by obfuscation. Liang et al. (2023) found substantially higher false-positive rates for non-native English writers. A provenance regime built on detection inherits that error structure and concentrates it on identifiable populations.

Two further objections sharpen the point. **Strategic production**: a student can perform reflection for a rubric with no AI involved at all, and once the trace *is* the assessment, the trace becomes a target. **The dilemma**: any trace rich enough to evidence judgement is instruction-followable by an agent asked to produce it; any trace not instruction-followable is too thin to evidence judgement.

What survives is not a trace but an *occasion*. The load-bearing distinction is between a **trace** and a **probe**. A trace is generated by the same causal process as the artefact. A probe is generated by a manipulation the system did not author, and its content is the person's sensitivity to a perturbation: whether they revise a standard when a case is underdetermined, resist an output subtly wrong in a way their standard should catch, and can say why a defensible alternative was rejected. The defensible form of the sceptical objection is therefore not "process traces cannot evidence judgement" but "no artefact or trace can evidence judgement without a designed perturbation" — a claim that is falsifiable by building a counterexample.

It is important not to overclaim the constructive half. No study shows that an engineered probe *transfers* — that seeded error-detection predicts real oversight performance, or that artefact defence predicts professional judgement. A programme built on "generate your own counterfactual" may discover that its error-detection task measured error-detection-task performance. That is a design risk, not a refutation, and it belongs in the brief as such.

---

## 6. What survives as a target: judgement, supervision, and accountability

Three developed candidates and two thinner ones remain, in descending order of development and ascending order of security.

**Evaluative judgement** — "the capability to make decisions about the quality of work of oneself and others" (Tai et al., 2018) — is the best-developed. Bearman et al. (2024) argue that it becomes more central, not less: "AI has widened the gap between our capability to produce work, and our capability to evaluate the quality of that work." They propose three foci: judging AI outputs, judging AI processes, and AI assessing student judgements. They also supply the caution their proposal needs: "we should not assume that because the act of using generative AI exercises evaluative judgement, students are developing good evaluative judgement." No validated instrument exists in this base, and the construct has the co-production problem one level up — a judgement about an AI output can itself be produced by an AI.

**Supervision** is what the automation literature predicts. Parasuraman, Sheridan and Wickens (2000) establish that automation spans four function classes at a continuum of levels and changes human activity rather than merely supplanting it; Santoni de Sio and van den Hoven (2018) require tracking and tracing for meaningful human control. But supervision survives **normatively**, not **evidentially**. Its evidential occasions are removed by the technology: supervision is displayed only when the system errs, errors are rare and silent, and Shen and Tamkin show the mechanism from the other side — the control group learned because it met and resolved errors, while assisted participants "encountered few or no errors". Bainbridge's 1983 warning is structural, not incidental: of the human asked to validate a system that outperforms them, "the human monitor has been given an impossible task", and automated systems are "riding on their skills, which later generations of operators cannot be expected to have".

**Standards authorship** follows from taking operational autonomy seriously. Kahl (2026) documents "category inflation" in the term *agentic*: planning, tool use and persistence are engineering properties, and they do not show that a system authors the standards against which it is evaluated. "The principal danger lies in attributing agency where continuity, authorship, and responsibility are structurally absent." If executing systems work to externally specified standards, the human contribution appears to lie in setting and revising those standards. That inference needs care, because five things are often run together: **authorship** of a standard (the standard is what it is partly because of this agent's commitments); **evaluation** of a standard (judging whether it is met or good); **decision authority** (standing to bind others); **authorisation** (the act conferring authority or permitting an act); and **accountability** (being answerable to a forum). None entails another. A person can authorise a machine-drafted standard without authoring it, hold authority without the capacity to exercise it well, and be accountable for what they could not control.

Once separated, the claim that standards authorship is the residual human competence weakens sharply. Standards authorship is itself co-producible: the standard can be drafted by the system, and the human's endorsement may form inside the dialogue that produced it, so the counterfactual — would this standard exist without the system? — is not merely unrun but hard to order. Provenance shows sequence, not ownership. And the brief's own co-production argument applies one level up: the standard is an output of the same causal process. The regress does not terminate in an epistemic criterion; it terminates in conferred authority, in first-personal endorsement, or (on a dialectical reading) in the survival of criticism — and that last is a terminus of inquiry, not of warrant. What survives for a third party is not authorship but accountability: a relation between an actor and a forum, which a model cannot enter. That is the strongest attribution claim available, and it yields standing, not capability.

Two thinner candidates remain, both untested. The first is **discriminating judgement under challenge** — accepting or rejecting a draft with stated grounds, at identified points. The repository contains no attributable instance of the owner's discrimination: the documented acts are instructions inside the co-drafted mission, and the one correction was made by the verification layer. The construct is therefore a research question, not a finding, and it would need a designed perturbation to evidence it. The second is the **processing** criterion the brief already uses for learners — whether the person processed the standard rather than accepting it. Both are behaviours, not proven competences; both are subject to strategic production; neither has been validated.

The three candidates are connected by a single uncomfortable fact. Standards authorship is the right *locus* because residual contribution is where the human remains; it is unvalidated because residual contributions are exactly what co-produced evidence cannot isolate — and the same failure now applies to the standard itself. The right target is subject to the same measurement failure as everything it governs.

It is worth naming what this prescription is not. Artefact defence under questioning is a viva; seeded error-detection is a species of performance assessment; longitudinal observation is a portfolio. These genres have long literatures on reliability, rater variance, cost per candidate and bias against particular student populations — and that literature should temper any enthusiasm for the probe. What is new here is not the invention of an occasion but the argument that the occasion must be designed to carry the specific counterfactual a claim depends on, and that a co-produced trace cannot. The viva is not a solution because it exists; it is a solution only if it is designed to discriminate the claim being made, and its known costs are paid deliberately.

---

## 7. The economic question: which competencies retain value?

The mission asks which individually acquired competencies remain economically valuable when intellectual and technical work can be delegated, who determines their value, and on what grounds. From this evidence base, no claim at the granularity the question invites is supportable. Three conditional claims are.

**What the evidence shows.** Dell'Acqua et al. (2023/2026), in a pre-registered field experiment with 758 BCG consultants, found that AI improved performance on tasks inside the model's competence frontier — 12.2 per cent more tasks, 25.1 per cent faster, higher quality — and made consultants 19 per cent *less* likely to be correct on a task outside it. The "jagged frontier" is the best available demonstration that complementary judgement, not tool access, determines benefit. Brynjolfsson et al. (2025) report a 15 per cent increase in issues resolved per hour across 5,172 customer-support agents, with the largest gains for less-experienced agents and small quality declines for the most experienced. Otis et al. (2024), with Kenyan entrepreneurs, found a null average effect: low baseline performers did worse than high baseline performers by roughly 0.25 SD. The two field results disagree about whether AI compresses or widens skill gaps, and the disagreement is unresolved. Vaccaro et al. (2024), across 106 experiments, found human–AI combinations performing worse than the better of human or AI alone (g = −0.23), with losses concentrated in decision tasks and gains in content creation. Deming (2022) finds that human capital explains at least a third of within-country earnings variation, that higher-order skills are increasingly valuable, and — the qualification that matters here — that "the technology for producing these skills is not well understood".

**Three conditional claims.** First, competencies whose value lies in judging quality rather than producing volume plausibly retain value — on argument, not wage evidence. If production is cheap and evaluation is not, the binding constraint moves to evaluation. But if what employers purchase under execution is the *authority* to set acceptance criteria, that is conferred by role, not produced by a capability; a premium for discriminating judgement is a separate empirical question, and there is no wage, hiring or job-posting evidence for it in this base at IT-occupation granularity. The normative assumption is that employers will pay for judgement — exactly what a signalling account denies.

Second, **verification competence — knowing where the system's competence ends — is the best-evidenced candidate**, and it is evidenced as a failure mode rather than as a competence. Dell'Acqua's frontier, Fein et al.'s documented agent pathologies (rewrite loops, deprecated APIs, plausible-but-broken test skeletons) and Vaccaro's decision-task losses establish that the errors are real and ordinary in IT work. None establishes that anyone can be trained to detect them, or that detection transfers.

Third, **no specific technical content can be assigned a value trajectory from this evidence**. Task-level exposure is not skill devaluation; exposure measures (Eloundou et al., 2024) measure exposure rather than price; and the displacement-and-reinstatement literature predicts both directions at once. A curriculum that drops a topic because it is "AI-exposed" is making a bet the evidence does not underwrite.

**Who determines value.** The question is partly empirical and partly normative, and the two should not be run together. Employers determine value through task demand and hiring; professional bodies through standards and accreditation; markets through wages; universities through credentials; students through demand. Agentic AI redistributes authority among them: employers can test capability with the tools in place, professional standards may lag the technology, and the credential's credibility is exposed if production can be delegated. On the normative side, the economic frame presupposes a market arbiter with knowable demand, and that curriculum *should* track labour demand. A signalling account (Spence, 1973) severs the link differently: if credentials largely signal, AI damages the signal's credibility rather than the competence's value, and proctoring, process evidence and oral defence become signal repair rather than learning improvement. Alternative purposes for IT education — epistemic, civic, developmental — are absent from the mission and should be surfaced rather than quietly absorbed. The frame is not optional, because graduates bear the opportunity cost, but that establishes that they have a stake, not that labour-market value should be the criterion. It should enter as one input, and the argument for it should be made rather than assumed.

There is no convergence to state. If the residual is a standing (authority, accountability) rather than a capability, then the economically defensible role and the assessable competence come apart: the role is conferred, the competence is unmeasured. That is a weaker conclusion than the brief originally drew, and it is the one the evidence supports.

---

## 8. Implications for master's IT education

**The most consistent moderator across the available designs — though no single study isolates it — is not AI presence but whether the learner processes the output.** Bastani's guarded tutor, Bassner's hint tutor and three of Shen and Tamkin's six patterns point the same way; Kestin's design is consistent with it but bundles modality, setting and pacing, so it cannot isolate the mechanism. That is a pedagogy and workflow variable, and it relocates the intervention upstream of assessment. The practical form is not "ban the tool" but "design the task so that the tool cannot supply the processing": ask for explanation, require the student to evaluate the model's output, seed errors, and withhold the tool at the point where capability is claimed. If the residual under execution is a standing and a disposition to refuse rather than a capability, this is the disposition education can aim at; whether it transfers is the untested question in §10.

**Defensible assessments are those that generate their own counterfactual.** Four forms follow from the analysis: bounded tool use with a withheld-tool probe; artefact defence under adversarial questioning; error-detection tasks seeded with plausible failures; and longitudinal work in which the person's contribution is observable because the system's is deliberately limited. Each manufactures an occasion rather than hoping to observe one. Each is also costlier per student, more intrusive, exposed to strategic production, and unvalidated against a criterion. None should be adopted as though its validity were established; they should be adopted as designs whose validity is being tested.

**Ambition should be matched to use, and stated.** A low-ambition claim — "this person can produce work of this quality with the tools of the trade" — is probably defensible and probably what employers want. A high-ambition claim — "unaided" — is unsupported for co-produced work and may be worthless in a domain that no longer contains the unaided task. Grades that do not state which claim they support are the actual validity failure, not the presence of AI. This is the most immediately actionable recommendation in the brief, and it requires no new technology.

**Programme-level claims about agentic systems should be withheld.** There is no learning-outcome evidence for executing systems, the IT-specific corpus is close to empty, and the one review of agentic deployment finds authentic deployments short, single-site and weakly connected to tested oversight. A programme that redesigned its assessment for agents in 2026 did so on theory. That is not a reason not to experiment; it is a reason not to claim. The same caution applies to claims that a programme produces standards authors: the construct is not yet measurable, and this brief's own record is a counterexample to inferring it from provenance.

**Equity and cost belong in the design, not the appendix.** Probe-based assessment consumes student time, surveils, and — if it leans on detection or provenance — concentrates error on non-native writers and atypical working styles. The cheapest defensible design is not necessarily the most equitable one, and the difference should be measured rather than assumed.

---

## 9. What remains contested

Several disagreements are genuine, and one is only partly settled.

**Threshold versus continuum under execution.** One position holds that under execution the counterfactual does not merely become harder to run but ceases to be constructible, because "the same person doing the same task without the system" is no longer a task the domain contains; the assessable object therefore changes in kind, from production to oversight. The other holds that the automation literature establishes a continuum of levels, that a continuum yields a declining fraction rather than a threshold, and that assessment has always probed tasks no longer extant in practice — long division by hand, essays without a spell-checker. On that reading the failure is one of **relevance**, not **validity**, and the measurable quantity is the person's share of score variance.

Neither side has evidence, and the dispute does not reduce to one measurable question. A variance decomposition would address the first part — the person's share of performance — but not the second, which is a claim about whether the unaided task still exists in the domain. The variance study can show a non-zero person component; it cannot show that the domain contains the task. The honest position is that the dispute has two parts, one measurable and one conceptual, and that the measurable part has not been measured.

**The weight of the negative findings.** The brief takes the position that a tool-absent post-test is more informative about the person than a tool-present one, while treating the negative family as one design rather than a general finding. That combination is defensible but not forced; a reader who weights external validity above instrument informativeness would read the same evidence differently.

**The economic frame.** Whether IT education should be justified primarily by labour-market value is normative, and the evidence base contains almost no value evidence. The frame should be adopted explicitly and defended, not assumed.

**Competence, standing, or capacity-in-dialogue.** The brief's earlier drafts treated standards authorship as a residual competence. The co-drafting of this mission's own standards shows that authorship is itself distributed, so that claim is withdrawn. What remains is a three-way question: is the residual a competence (unmeasured), a standing conferred by institutional authority (not a capability), or a capacity displayed only in dialogue with the system (untested)? The capacity question is empirical — does challenge performance transfer? — while the standing question is conceptual. Whether a conferred construct can be an educational target at all is not settled here.

**The terminus.** The regress of attribution has no agreed stopping point. One reading stops it in conferred authority (a decision); another in first-personal endorsement (unobservable to an assessor); another in the survival of criticism (a terminus of inquiry, not of warrant). This brief's own challenge set was endogenous, so the dialectical terminus did not actually operate here. Which terminus, if any, is legitimate remains open.

**Co-drafting and authorship (partially settled).** The strong claim that co-drafting defeats authorship as such is too strong: on that principle supervision, peer review and teaching would all fail. The ordering claim survives in narrower form — a standard elicited and timestamped before generative dialogue would have been attributable. That is a forgone counterfactual, and a forgone counterfactual is no more evidence for the residual capacity than against it.

**Answer or substitution.** The most important question the brief now raises about itself is whether its answer to the organising question is still an answer or has become a substitution. It began by asking whether individual competence can be validly attributed. It now says: under assistance, yes, with a stipulated counterfactual; under execution, what can be attributed is a standing, not a competence. That is a narrower and more honest answer, but it is not the same question. Whether the substitution is acceptable is for the reader and the research owner, not for the brief.

---

## 10. Open questions and a research agenda

Five questions follow directly, in descending order of how much the argument depends on them.

1. **Variance decomposition.** What proportion of performance variance under genuine execution is attributable to the person, against tool condition and task? Generalisability theory is the established method for such decompositions; what does not exist is a study with tool condition as a facet. Such a study would address the variance-share half of the threshold dispute, not the domain-relevance half.

2. **Probe transfer.** Does performance on an engineered occasion — seeded error-detection, standards revision under underdetermination — predict real oversight performance? This is the cheapest decisive study available, and the constructive programme rests on it. The same design would test the one candidate residual the record suggests but cannot evidence: **discriminating judgement under challenge** — accepting or rejecting a draft with stated grounds. The relevant distinction is between rejections whose grounds are independently checkable and rejections whose grounds are normative; only the first passes the brief's trace/probe test, and the record contains neither for the owner.

3. **Discrimination per unit cost.** Which verification mechanism buys most discrimination between a person who can do X and one who can procure X, at what cost to students, with what error distribution across populations? This reframes the problem as mechanism design, which generates comparative predictions where a validity audit terminates in "unvalidated".

4. **Calibration drift.** Does assessors' confidence in co-produced process evidence rise faster than its predictive validity, and does the gap widen with autonomy? The inversion thesis predicts it, and it is measurable from existing institutional data.

5. **IT-specific replication.** Any adequately powered, delayed (≥1 month), AI-independent, far-transfer study in higher-education IT. Li et al.'s corpus exclusion removed computing and engineering records that were retrieved but not assessed; the gap is not that the studies are weak but that they have not been synthesised.

---

## 11. Reflexive note

This brief is itself a co-produced artefact. The mission was drafted in dialogue with an external conversational AI (GPT-6.2); the human owner challenged, redirected and authorised it. A Researcher and an Adversarial Researcher produced opposing trajectories; a Synthesist reconciled them; a separately instantiated, system-specified Observer reviewed the result; all of it ran through an agentic research system. What can be inferred about the human contributor?

Provenance supports claims about **process**, and they are checkable: sources are recorded with access status, contradictions were deliberately sought, a correction notice was retrieved and checked, and a first-pass access claim was corrected on re-inspection when the Bassner full text was found at the repository's document path after an initial report said it was metadata-only. It does not support a claim about the owner's **capability**, because the counterfactual was not run: the same person producing this without the system is not an available observation.

Nor does it support a claim of **standards authorship**, which was the brief's earlier formulation. The co-drafting of the mission is a counterexample to it: the standards were themselves co-produced, so the residual construct faces the same attribution problem one level up. What the record shows is **authorisation and accountability** — the owner authorised a drafted mission and its constraints and is answerable for the result — and these are claims about a role, not about a capability. The new provenance fact is testimonial: the dialogue is not in the repository, and the co-drafting cannot be checked from the record. The separate methodological account develops the division of labour and the verification record; this section is not a case study in favour of the method.

---

## 12. Conclusion

The claim that agentic AI makes competence unassessable is too strong, and so is the claim that assessment can continue unchanged. What agentic AI does is expose a gap that has always existed: between performance and the inference drawn from it. The artefact is a weaker competence signal than assessment assumed, and the process record is a weaker one than the repair hopes. What survives is a stricter account of what may be claimed, and of who is answerable for it: a competence claim is warranted where the performance is counterfactually dependent on the person, where the person can exercise control and correction, and where understanding transfers beyond the system's support. Assessment should be redesigned around those conditions — stating its counterfactuals, manufacturing its occasions, and matching its ambition to its use — rather than around the artefact or the narrative. But the brief no longer claims that a competence survives delegation. Under assistance, the claim is implementable with a stipulated counterfactual. Under execution, what can be attributed is a standing that is conferred and a capacity whose transfer is untested. That is a weaker conclusion than the brief began with, and it is the one the analysis supports.

---

## Appendix: Claims and confidence

Labels: **established** (converging independent evidence), **emerging** (some evidence, narrow or contested), **theoretical** (argued, not measured), **speculative** (beyond the evidence). A fuller register is in [`../claims.md`](../claims.md).

| Claim | Status | Key sources | What would change it |
|---|---|---|---|
| Assistance raises measured task performance | Established (direction) | Bastani 2025; Bassner 2026; Kestin 2025; Bergh 2026 (preprint, consistent) | A multi-site trial with null performance effects |
| Unassisted performance after unscaffolded short-exposure practice can fall below control | Emerging | Bastani 2025 (≈0.2 SD); Shen & Tamkin 2026 (d = 0.738) | A delayed, difficulty-matched far-transfer study |
| A scaffolded tutor can raise performance without a detectable learning increment | Emerging | Bassner 2026 | An equivalence-tested, adequately powered replication |
| Structured tutoring can produce AI-independent gains | Emerging | Kestin 2025; De Simone 2025 (0.134 SD after IPW) | Replication outside the original settings |
| Performance and learning are dissociable in general | Established | Soderstrom & Bjork 2015; Deslauriers 2019 | Nothing plausible |
| The attribution failure is AI-specific in kind | Theoretical | Researcher §4; Adversarial rebuttal §2 | Evidence that co-production leaves the causal path intact |
| A counterfactual warrant is fixed by assessment-genre stipulation | Theoretical | Kane 2006; Kane 2013 | A validation study supplying the warrant empirically |
| Provenance from the same process is not independent evidence about the person | Theoretical | Sadowski & Oliveira 2026; Liang 2023; Weber-Wulff 2023 | A process measure predicting AI-absent capability |
| Whether the learner processes the output is the most consistent moderator | Emerging | Bastani 2025; Bassner 2026; Shen & Tamkin 2026 | A corpus-level moderator analysis |
| Assessment regime determines extension versus substitution | Speculative | Li et al. 2026 (no corpus-level association) | A multi-site study varying regime |
| Supervision survives normatively, not evidentially; accountability (standing) survives co-production, not standards authorship | Theoretical | Bainbridge 1983; Parasuraman et al. 2000; Kahl 2026; Bovens 2007 | A validated oversight or accountability measure |
| Standards authorship of content is not attributable on this record | Established (this record) | The §5 tests applied one level up; the mission's co-drafting | A pre-dialogue timestamped standard matching the final text |
| Discriminating judgement under challenge is a candidate residual, untested | Theoretical | This record; Kane 2006 | A designed challenge study showing transfer |
| Judgement and verification are the economically durable candidates | Theoretical | Bearman 2024; Deming 2022; Dell'Acqua 2026; Vaccaro 2024 | Wage or hiring evidence at IT-occupation granularity |
| No learning-outcome evidence for executing systems exists in this base | Established as absence | Li et al. 2026; agentic review preprint | Any adequately powered study with an AI-independent outcome |
| Students' estimates of learning are not usable evidence of it | Established | Bastani 2025; Deslauriers 2019; Risko & Gilbert 2016 | Calibration studies showing self-report tracks AI-absent performance |

---

## Bibliography

*Access status: **[read]** = full or substantial text acquired; **[abstract]** = publisher/index abstract; **[record]** = bibliographic verification without text; **[cited]** = foundational work not re-verified in this session.*

**Validity and measurement**

- Kane, M. T. (2006). Content-related validity evidence in test development. In Downing & Haladyna (Eds.), *Handbook of Test Development*. **[read]**
- Kane, M. T. (2013). Validating the interpretations and uses of test scores. *Journal of Educational Measurement*, 50(1), 1–73. **[abstract]**
- Messick, S. (1989). Validity. In R. L. Linn (Ed.), *Educational Measurement* (3rd ed.). **[cited]**
- Mislevy, R. J., Almond, R. G., & Lukas, J. F. (2004). *A brief introduction to evidence-centered design* (CSE Report 632). CRESST. **[read]**

**Learning, performance and AI assistance**

- Bastani, H., Bastani, O., Sungu, A., Ge, H., Kabakcı, Ö., & Mariman, R. (2025). Generative AI without guardrails can harm learning: Evidence from high school mathematics. *PNAS*, 122(26), e2422633122. **[read]**; correction 122(34), e2518204122, affiliation only **[read]**
- Bassner, P., Lenk-Ostendorf, B., Beinstingel, R., Wasner, T., & Krusche, S. (2026). Less stress, better scores, same learning: The dissociation of performance and learning in AI-supported programming education. *Computers and Education: Artificial Intelligence*, 10, 100537. **[read]**
- Bergh, C., Tag, B., Vassar, A., & Renzella, J. (2026). *Your programming students' cognition with ChatGPT: Higher performance, lower retention, and reduced ownership* (arXiv:2609.21194v1). **[abstract — preprint]**
- De Simone, M., et al. (2025). *World Bank Policy Research Working Paper 11125*. **[read — not peer-reviewed]**
- Deslauriers, L., McCarty, L. S., Miller, K., Callaghan, K., & Kestin, G. (2019). Measuring actual learning versus feeling of learning. *PNAS*, 116(39), 19251–19257. **[read]**
- Kestin, G., Miller, K., Klales, A., Milbourne, T., & Ponti, G. (2025). AI tutoring outperforms in-class active learning. *Scientific Reports*, 15, 17458. **[read]**
- Li, C., Abdul Hanid, M. F., & Zhang, M. (2026). Beyond the tool: A systematic realist synthesis of cognitive agency in human–GenAI interaction in higher education. *International Journal of Educational Technology in Higher Education*, 23, 64. **[read]**
- Mo, F., Huang, J., Yang, Y., Özen, Z., Maeda, Y., & Olenchak, F. R. (2026). Undergraduate students' learning outcomes with ChatGPT: A meta-analytic study. *Computers and Education: Artificial Intelligence*, 10, 100536. **[record — abstract not retrieved; not verified]**
- Shen, J. H., & Tamkin, A. (2026). *How AI impacts skill formation* (arXiv:2601.20245v3). **[read; v1 and v3 compared]**
- Soderstrom, N. C., & Bjork, R. A. (2015). Learning versus performance: An integrative review. *Perspectives on Psychological Science*, 10(2), 176–199. **[abstract]**
- Wu, X., Zhu, P., Zhang, J., Yin, M., & Wang, Y. (2026). ChatGPT's impact on student learning outcomes: A meta-analysis of 35 experimental studies. *Humanities and Social Sciences Communications*, 13, 684. **[read]**

**Process evidence, judgement and assessment design**

- Bearman, M., Tai, J., Dawson, P., Boud, D., & Ajjawi, R. (2024). Developing evaluative judgement for a time of generative AI. *Assessment & Evaluation in Higher Education*, 49(6), 893–905. **[read]**
- Fein, B., Fraser, G., & Herbold, S. (2026). AI-driven software development: A new course concept and assessment model. *ICSE-SEET '26*, 386–396. **[read]**
- Liang, W., Yuksekgonul, M., Mao, Y., Wu, E., & Zou, J. (2023). GPT detectors are biased against non-native English writers. *Patterns*, 4(7), 100779. **[read]**
- Sadowski, B. M., & Oliveira, M. (2026). Protecting assessment validity in AI-augmented higher education. *Assessment in Education*, 33(6), 638–652. **[abstract]**
- Tai, J., Ajjawi, R., Boud, D., Dawson, P., & Panadero, E. (2018). Developing evaluative judgement. *Higher Education*, 76(3), 467–481. **[abstract]**
- Weber-Wulff, D., et al. (2023). Testing of detection tools for AI-generated text. *International Journal for Educational Integrity*, 19, 25. **[abstract]**

**Cognition, automation and agency**

- Bainbridge, L. (1983). Ironies of automation. *Automatica*, 19(6), 775–779. **[read, partial]**
- Clark, A., & Chalmers, D. (1998). The extended mind. *Analysis*, 58(1), 7–19. **[cited]**
- Hutchins, E. (1995). *Cognition in the Wild*. MIT Press. **[cited]**
- Kahl, P. (2026). How continuity distinguishes autonomy from agency in agentic AI. *Discover Artificial Intelligence*, 6, 1187. **[read, partial]**
- Parasuraman, R., Sheridan, T. B., & Wickens, C. D. (2000). A model for types and levels of human interaction with automation. *IEEE Transactions on Systems, Man, and Cybernetics A*, 30(3), 286–297. **[abstract]**
- Risko, E. F., & Gilbert, S. J. (2016). Cognitive offloading. *Trends in Cognitive Sciences*, 20(9), 676–688. **[read, partial]**
- Santoni de Sio, F., & van den Hoven, J. (2018). Meaningful human control over autonomous systems. *Frontiers in Robotics and AI*, 5, 15. **[read]**

**Responsibility and accountability**

- Bovens, M. (2007). Analysing and assessing accountability: A conceptual framework. *European Law Journal*, 13(4), 447–468. **[abstract]**
- Thompson, D. F. (1980). Moral responsibility of public officials: The problem of many hands. *American Political Science Review*, 74(4), 905–916. **[cited via the research trajectory; not read at source]**

**Economic and professional value**

- Brynjolfsson, E., Li, D., & Raymond, L. R. (2025). Generative AI at work. *Quarterly Journal of Economics*. **[abstract]**
- Dell'Acqua, F., et al. (2023/2026). Navigating the jagged technological frontier. *Organization Science*, 37(2). **[abstract]**
- Deming, D. J. (2022). Four facts about human capital. *Journal of Economic Perspectives*, 36(3), 75–102. **[abstract]**
- Eloundou, T., Manning, S., Mishkin, P., & Rock, D. (2024). GPTs are GPTs. *Science*, 384(6702), 1306–1308. **[record]**
- Otis, N., Clarke, R., Delecourt, S., Holtz, D., & Koning, R. (2024). The uneven impact of generative AI on entrepreneurial performance. SSRN 4671369. **[abstract]**
- Spence, M. (1973). Job market signaling. *Quarterly Journal of Economics*, 87(3), 355–374. **[cited]**
- Vaccaro, M., Almaatouq, A., & Malone, T. (2024). When combinations of humans and AI are useful. *Nature Human Behaviour*. **[abstract]**

**Unpublished**

- Unattributed integrative review of agentic AI in higher education. Research Square preprint 10.21203/rs.3.rs-11020094/v1. **[read, partial — not peer-reviewed; cited as a secondary characterisation, not as evidence; author and title not established]**

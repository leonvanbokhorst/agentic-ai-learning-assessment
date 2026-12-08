# Reflexive methodological account

### How this research was produced, what the record supports, and what it cannot

This is a separate account of the production of `brief/research-brief.md`, required by the mission. It is not a case study in favour of the method. It records the division of labour, the decisions, the errors, the corrections, and the limits of what the resulting record can establish.

---

## 1. The production system

The work was produced by a human owner and a set of agents with distinct epistemic roles, coordinated by a Lead agent.

**The human owner** commissioned and authorised the mission, which was drafted in dialogue with an external conversational AI (GPT-6.2). The AI drafted the mission text, proposed the initial literature and contributed to the organising question and several epistemic constraints; the owner challenged, redirected and authorised them. The owner selected the organising question (#1) and the supporting questions (#5, #12, #16), and selected the multi-agent architecture — Researcher, Adversarial Researcher, Synthesist, Observer — from options presented in dialogue, with responsibilities then elaborated and instructions drafted by the AI. The owner did not draft the brief or adjudicate its claims. The owner's contribution is concentrated at the front — problem, authorisation, selection among drafts — and at the point of authorisation.

**The Lead agent** decomposed the mission into a landscape of seventeen candidate questions (issues #1–#17), wrote the shared framing for the research agents, conducted source acquisition and verification, wrote the final brief, integrated the reviews, and maintains the evidence base. The Lead is also the agent making the claims in this account, which is a conflict of interest that the reader should discount accordingly.

**The Researcher** produced an evidence-grounded account organised around a counterfactual-probe thesis: a competence claim warrants an observation of what the person can do when the system's contribution is withheld, and that warrant becomes harder to satisfy as systems absorb more of the workflow.

**The Adversarial Researcher** conducted an independent investigation of counterevidence, competing explanations and the mission's premises. It was instructed not to review the Researcher's draft, and its first memo was produced without seeing it. Its central challenge was that the mission's frame — individual competence attribution — may be an institutional stipulation rather than a measurable quantity, and that the evidence base is skewed toward harm by anchor selection.

**The Synthesist** read both trajectories and both replies, reconciled where reconciliation was warranted, preserved the threshold-versus-continuum disagreement, and produced the argument that the final brief develops.

**The Observer** reviewed the synthesis separately, though the review brief was specified inside the same production system. It produced nineteen findings, three of them critical, and further passes reviewed the revised brief.

**The Verifier** conducted two bibliographic passes over the mission's initial literature and the sources added by the research trajectories.

---

## 2. What the human contributed, and what the agents contributed

The division of labour is real but asymmetric. The human contributed the problem, authorised the standards and the architecture, and discriminated between drafts; the standards themselves, and much of the detailed instruction, were drafted in dialogue with GPT-6.2. The agents did the searching, reading, drafting and checking. In a conventional research project the same division would be called supervision plus research assistance; here the assistance extended to drafting the argument and conducting the adversarial critique.

Three contributions are the human's in the sense that they would not have taken this form without the owner's interventions, though none is solely authored. First, the **question**: the framing of the problem as one of attribution rather than tool use is not derivable from the literature, and it determined what counted as relevant evidence; the AI contributed to its formulation, and the final form was not derivable from the owner's input alone. Second, the **epistemic rules**: the requirement to label evidence status, preserve disagreement and avoid promotional framing constrained the agents' output; the rules were drafted in dialogue and authorised by the owner. Third, the **architecture**: the owner proposed the multi-agent structure, whose responsibilities were elaborated in dialogue; the decision to require an adversarial trajectory and a separate review is the clearest human contribution, though it was exercised as selection among presented options.

Acceptance is weakly attributable — it can be passive — while rejection is strongly attributable, because it requires an alternative. The record's evidence of authorship, such as it is, sits in the rejections, and those rejections are reported rather than documented in the repository.

The agents' contributions are equally distinct. The literature search, the source reading, the identification of counterevidence, the reconciliation of the two trajectories and the drafting were done by the agents. The human did not read the sources or write the prose. Any claim that the human "produced" the brief in the sense of having generated its content would be false.

---

## 3. Source discovery and verification

The eight initial sources were verified against primary texts where accessible. The verification pass found:

- **Shen and Tamkin's** headline percentage had changed between preprint versions, from 17 per cent (v1) to 15.4 per cent (v3), because v1 contained an arithmetic error. The effect size and point difference were unchanged, but early citations of 17 per cent quote a superseded figure.
- **Bastani et al.** carries a correction notice, but it is an affiliation correction only; no coefficient changed.
- **Bassner et al.**'s "same learning" is a null result, not an equivalence result, and the analysed sample is 275 of 452.
- **Li et al.**'s "cognitive agency" is not its operational construct, and its headline is an evidence gap rather than an effect.
- **Fein et al.** is a course-design experience report, not a controlled outcome study.
- **Kane (2013)** is measurement theory about test scores; its application to AI-augmented artefacts is a transfer that must be argued.

The trajectories added counterevidence the initial list did not contain: Kestin et al., De Simone et al., Wu et al., Mo et al., Bergh et al., Dell'Acqua et al., Otis et al. and Vaccaro et al. Verification of these found further corrections: De Simone's transfer estimate falls from 0.206 to 0.134 SD after the paper's own attrition correction, and the paper is not peer-reviewed; Kestin's contrast bundles modality, setting and pacing; Mo et al.'s effect size could not be verified against the full text.

The most instructive episode concerns **Bassner et al.** The first verification pass reported that the TUM repository record hosted no full text, so every Bassner figure was abstract-level. The Lead checked the record directly and found the published PDF at the repository's document path; the figures were confirmed verbatim. The verifier confirmed the erratum. The synthesis, however, had reproduced the first-pass error and built a paragraph on it; the Observer caught the contradiction with the repository's own record; the brief was corrected, and the error is recorded in `research/synthesis/ERRATA.md`.

That sequence matters for this account. It shows the process correcting itself, but only after three passes, and it shows that a verification layer can itself introduce an error that a later layer must catch. It is a better illustration of fallibility than of reliability.

---

## 4. Research decisions and intellectual delegation

The Lead made the initial decomposition — seventeen questions across validity, learning science, assessment design, economics, the agentic shift and reflexivity — and the human selected the organising question and the supporting roles. That division is itself a delegation of judgement: the landscape determined the space of evidence the agents would search.

The exchange between the Researcher and the Adversarial produced specific, documented changes. Six are worth recording.

1. The Researcher's claim of an **established learning deficit** was downgraded to an established finding about *unassisted performance*, because the step to "learning" requires a stipulation about the target domain that the evidence does not supply.
2. The **magnitude** was reframed from "17 per cent below control" to approximately 0.2 SD, single-site, single-session.
3. The **counterfactual probe** was reframed from an unstated premise exposed by AI to the referent of the claim, named by assessment genre conventions — a specification failure with a known repair shape, not a validity catastrophe.
4. The **attribution failure** was separated from the generic performance–learning dissociation: the dissociation is old, but the causal path running wholly outside the person is specific to generative AI.
5. **Supervision** was restated as a normative obligation whose evidential occasions the technology removes, rather than a construct that survives outright; **standards authorship** was proposed as the more specific residual (later withdrawn; see §7A).
6. The **moderator** — whether the learner processes the output — was promoted from a mechanism footnote to the most consistent finding in the base, while remaining unisolated by any single study.

The Synthesist's own addition was to preserve the threshold-versus-continuum dispute rather than resolve it, and to state that the two readings generate different prescriptions: redesign assessment around manufactured counterfactuals, or estimate the person's share of variance and report it honestly. That preservation is a decision not to force consensus, and it is recorded as such.

---

## 5. Separate review and revision

The Observer's first review found three critical problems: the false Bassner provenance claim, an asymmetrically applied magnitude benchmark, and a conclusion ("assistance does not produce capability") refuted by its own supporting studies. It also found the threshold claim asserted in the thesis while graded speculative in the evidence table, the De Simone correction softened, Kestin used for opposite purposes, and the Bergh attribution datum omitted.

The brief was revised in response: the base-rate adjudication was replaced with a design-feature comparison; the "does not produce capability" claim was withdrawn; the Bassner sample facts, the De Simone correction, the Kestin bundling and the Bergh ownership result were added; the threshold claim was made conditional and the settlement condition split into a measurable and a conceptual part; the bibliography was repaired. The errata file records the corrections to the intermediate synthesis.

The second Observer pass checked the revised brief. Its findings are recorded in `observer/review-02.md`, and the brief's final state reflects them. The important point for this account is structural: the review was separately instantiated, though briefed from inside the same production system; it was adversarial in the ordinary sense of looking for error rather than confirmation, and it changed the deliverable. Whether it changed it enough is a judgement the reader can make against the record.

---

## 6. What the record supports

The record supports **process claims**, and they are checkable. Sources are recorded with access status; contradictions were deliberately sought; corrections were made and recorded; the disagreement between the two trajectories is preserved rather than averaged away; the Observer's criticisms are documented alongside the revisions. These are claims about how the artefact was produced, and a reader can inspect them against `sources/`, `research/` and `observer/`.

The record supports claims about **authorisation and accountability**, not about standards authorship. The standards were co-drafted with an external AI; the documented acts in the repository — the preserved-disagreement instruction, the refusal of promotional framing — are instructions *inside* the co-drafted mission, not evidence of the owner's independent discrimination. The one correction in the record (the Bassner access claim) was made by the Verifier, the Lead and the Observer, not the owner. As evidence of the owner's standards authorship, the record contains nothing. What it contains is the owner's authorisation of a co-produced standard and the owner's accountability for the result. Those are real, checkable claims about a process, and they are different from a claim about authorship. The identification of standards authorship as the residual competence is withdrawn.

The new provenance fact — the GPT-6.2 dialogue — is **testimonial**. The dialogue is not in the repository; the co-drafting is disclosed by the owner and accepted here on that basis, and it cannot be checked from the record.

---

## 7. What the record does not support

The record does **not** support a claim about the human's **competence**, and the reason is the argument of the brief itself. A competence claim requires a counterfactual: an observation of what the person can do when the system's contribution is withheld. That counterfactual was not run. The same person producing this brief without the system is not an available observation, and no amount of provenance supplies it.

Three further limits compound the point.

First, **n = 1**. One run of one brief cannot establish the method's validity or the owner's capability. The change log records that the exchange moved the estimate of what is known downward and the estimate of what is specifiable upward; that is a description of one episode, not a finding.

Second, **the perturbation was designed by the system it tested**. The adversarial role, the Observer's brief and the evidence rules were all specified within the same production system. A critic outside that system might have found different errors, or missed these.

Third, **provenance addresses authorship, not capability**. The record can show who wrote what, which claims were revised and why. It cannot show that the owner could have produced the argument unaided. The two are different inferences, and the brief's §5 argues that the second cannot be reduced to the first.

Fourth, **the standards were co-produced**. The residual's own counterfactual is forgone: the mission's standards were drafted in dialogue with GPT-6.2, and the owner's endorsement formed inside that dialogue. The endogeneity noted above applies one level up, and it means the one construct proposed as the residual is subject to the same problem as the work it governs.

---

## 7A. The standards-authorship counterexample

The account above was revised after an external review disclosed that the mission and its epistemic constraints were developed in dialogue with an external conversational AI (GPT-6.2). The AI drafted the mission, proposed the initial literature and contributed to the organising question and several constraints; the owner challenged, redirected and authorised. The account had attributed standards authorship to the owner. That attribution is not supported.

The challenge was investigated by the Adversarial Researcher, answered by the Researcher, synthesised, and reviewed by the Observer. Four things were established. First, authorship of the standard's content is not attributable on this record: the brief's own counterfactual, provenance and co-production tests fail one level up. Second, the five concepts — authorship, evaluation, decision authority, authorisation, accountability — do not entail one another; the brief had conflated authorship with authorisation and with decision authority. Third, the regress of attribution has no agreed epistemic terminus; it stops in conferred authority, in first-personal endorsement, or in a dialectical survival of criticism that is a terminus of inquiry rather than of warrant. Fourth, what survives for a third party is accountability — a relation between an actor and a forum — which yields standing, not capability.

The disagreement is preserved. The Adversarial holds that only standing survives; the Researcher holds that a narrower dialogic capacity — discriminating judgement under challenge — survives, and that co-drafting does not defeat authorship as such (it would defeat supervision, peer review and teaching). The synthesis treats the capacity as a research question, not a finding, because the record contains no attributable instance of the owner's discrimination and no designed perturbation. Whether a conferred standing can be an educational target at all is unresolved. The counterexample is an illustration of the brief's critical claim and a counterexample to its constructive claim as stated; it is not a refutation of the research programme, whose target has been re-specified, with the question of whether that is a revision or a substitution left open.

---

## 8. Could even maximal provenance be sufficient?

No — not by itself, and the reason is conceptual rather than practical.

Provenance records the **actual** causal chain: prompts, sources, decisions, revisions. A competence claim is about a **counterfactual** chain: what the person could do under conditions the system did not produce. The actual chain can be documented exhaustively and still leave the counterfactual unobserved. The inference from one to the other requires a stipulation about the target task and tool conditions, and a theory linking the observed process to the claimed capability. Neither is supplied by the record.

It is tempting to think that a sufficiently detailed provenance record — one showing the human rejecting a claim, demanding a source, revising a conclusion — would license the inference. It would not, for the same reason that a process record in student assessment does not: the record shows that a judgement was made, not that the person could make it under other conditions, and the record is itself produced within the system being assessed. The most it can show is that the human **authorised** the standards; the claim that the human **exercised discriminating judgement at documented points** is not supported, because the documented points are instructions inside the co-drafted mission and the record contains no independent instance. Authorisation and accountability are real contributions, but they are claims about a role, not about a capability.

What would be needed is an **independent criterion**: an observation under conditions the system did not author, with a stipulated target and a measure that transfers. That is precisely the probe the brief recommends for student assessment, and it is unavailable for this artefact. The reflexive case is the general case in miniature, and it does not have a special exemption.

---

## 9. Remaining uncertainties and limitations

- **Access.** Three of the eight initial sources were not read in full (Bassner was subsequently retrieved; Sadowski and Oliveira and Kane were not), and several counter-evidence sources were abstract-only. The evidence base is therefore shaped by what was reachable, not by what is relevant.
- **Coverage.** The IT-specific literature is thin. Li et al.'s corpus excludes computing and engineering. The brief's claims about master's IT education are therefore partly extrapolations from other populations.
- **The evidence itself.** The empirical base is small, short-exposure, instrument-contested and heterogeneous. The brief marks this repeatedly; the marking is not a substitute for better evidence.
- **Independence.** The Researcher, Adversarial and Synthesist shared a framing document written by the Lead, and the Observer reviewed the synthesis rather than every source. The independence of the critique is real but bounded.
- **The human's reasoning.** The record contains the human's instructions, not the reasoning behind them. Why the owner chose this question, these rules and this architecture is not observable from the transcript, and this account does not speculate.
- **Testimony.** The GPT-6.2 dialogue is not in the repository. The co-drafting is disclosed by the owner and accepted here as testimony; it cannot be checked from the record.
- **The residual construct.** The account cannot establish whether the residual under execution is a competence, a standing, or a capacity-in-dialogue. The record contains no attributable instance of the owner's discrimination and no designed perturbation.
- **Selection of what to record.** This account and the change log record the decisions that were noticed and written down. Decisions not noticed are not in the record, and their absence is not evidence that they did not occur.

---

## 10. Conclusion

The record shows a disciplined, fallible, self-correcting process. It shows that a separately instantiated adversarial trajectory and a separately instantiated, system-specified review changed the findings, and that the process caught at least one error that its own verification layer had introduced. It does not show that the human owner is competent, that the method is superior, or that the brief's conclusions are true. It shows what can legitimately be inferred — process, authorisation, accountability, and the limits of inference — and it shows why the last of these is the most important.

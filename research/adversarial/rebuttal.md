# Rebuttal: the counterfactual probe is right about the right target, and wrong about the boundary

**Adversarial Researcher, 8 December 2026.** Responds to `research/researcher/memo.md`. My own memo stands as written, with one factual correction recorded below.

**Correction first.** My memo implied the PNAS correction to Bastani et al. might bear on the coefficients. It does not. The notice reads: "due to a production error, the affiliation for Osbert Bastani appeared incorrectly… The online version has been corrected" (PNAS 122(34):e2518204122; verified at Europe PMC PMC12403119). No coefficient, specification or figure is amended, and the −0.054 estimate stands as published. The 17% figure (Bastani, relative reduction against a control mean of 0.321) and the 15.4% figure (Shen & Tamkin, 4.15 of 27 points) are unrelated numbers from unrelated studies; the v1→v3 revision was Shen & Tamkin's own numerical correction. I have amended both the relevant sentence and item 1 of "What I could not establish" in my memo.

---

## 1. The counterfactual probe: where it survives me, and where it overclaims

**It survives my critique, and I was aiming at the wrong target.** My construct-invalidity argument was that an unaided post-test after aided practice measures a counterfactual system, so a post-test gap is not a learning deficit. That is correct about the claim "AI degrades learning" and incorrect about the claim "this person is competent". If the inference under validation is *this person can do X*, the counterfactual is not an artefact of the measurement — it is the referent of the claim. The probe is not a confound to be controlled; it is the thing being asserted. On Kane's chain, the probe simply *is* the extrapolation inference, named. The Researcher's contribution is to name it; my error was to treat it as a bias in the instrument. Concede this without qualification: on the question the mission actually asks, the counterfactual framing is better than mine.

**Overclaim one: the probe is not unstated — it is stipulated.** The Researcher says the attribution premise is "almost never written down". It is written down everywhere, in the genre conventions of assessment: closed-book means no book, take-home means book allowed, seen paper means seen. What is true is narrower and more useful: the probe is fixed by *convention rather than argument*, and AI breaks the convention because the conventional exclusions (no book, no notes, no calculator) do not name the class of thing now doing the work. That is a specification failure in the genre, not an unstated premise in the validity argument. The difference is not pedantic: a specification failure is repairable by *stipulation* — redraft the genre, name the tool boundary, check it is enforceable — with no new evidence about learning at all. The Researcher's framing makes the situation sound like a discovery that invalidates practice; mine makes it a redrafting problem with a known solution shape. The practical recommendations diverge accordingly, and theirs are more pessimistic than the evidence requires.

**Overclaim two: the assistance→execution break is a continuum presented as a threshold.** "Under execution the probe ceases to be constructible" is the load-bearing qualitative claim, and it is asserted rather than derived. Two problems. Analytically, the Researcher cites Parasuraman, Sheridan and Wickens — whose central contribution is that automation is a *continuum* of levels across four function classes. A continuum does not generate a point at which constructibility ceases; it generates a declining fraction. Empirically, assessment already routinely probes tasks that no longer exist in practice: long division by hand, essays written without a spell-checker, code written without an IDE. Constructibility was never the issue. *Relevance* is. Validity failure and relevance failure are different failures with different remedies — change the inference versus change the construct — and §7 runs them together. What actually follows from the automation literature is not "the assessable object changes" but "the assessable object becomes decreasingly relevant unless the construct is redefined".

**The constructive repair: the probe does not collapse, it fractions.** What changes under execution is the share of score variance attributable to the person. That is a measurable quantity — a generalisability-theory decomposition across person × tool-condition × task would estimate it directly, and no study in this literature does anything of the kind. Proposing it dissolves the qualitative/quantitative dispute into an empirical one: not "can competence be attributed" but "what proportion of variance does the person account for, under which stipulated tool conditions". That is a question a doctoral student could actually answer, which the current formulation is not.

**Overclaim three: supervision is selected, not derived — and the selection contradicts Bainbridge.** Why supervision rather than specification, verification, tool selection, or accountability? Kahl's argument (which I raised) is that under externally specified standards the residual human contribution is *standards authorship* — deciding and revising what counts as good. That is not supervision: supervision presumes a standard against which the system's output can be checked, whereas authorship is where the standard comes from. The Researcher imports the automation literature's *role* without importing its *conclusion*: Bainbridge's point is that the supervisory role is structurally impossible, not merely under-evidenced ("the human monitor has been given an impossible task"). Substituting supervision for production may therefore be substituting one unassessable construct for another.

---

## 2. The dissociation: we agree on status; the disagreement is about scope

The Researcher's claim 4 ("dissociable in principle, not just under AI — Established") is my position too. The apparent conflict is that two distinct claims are being run together under one heading:

- **(i) The dissociation** — performance is an unreliable index of durable learning — is *generic*. Soderstrom & Bjork, and Deslauriers et al.'s felt-versus-actual-learning result, which the Researcher uses well and I under-used.
- **(ii) The attribution failure** — the artefact carries no warrant for a claim about the person — is *AI-specific*, because with generative AI the causal path from attribute to artefact can run wholly outside the person, whereas under massed practice the learner still produces the inflated performance.

I understated (ii), and the Researcher is right that it is a difference in kind rather than degree. But I retain the empirical half: the *magnitudes* are indistinguishable from ordinary difficulty-removal (≈0.2 SD in Bastani), so the case for AI-specificity currently rests on one arm of one study, not on the corpus. What is established is the conceptual structure; what is emerging is that AI instances are worse than other instances.

I also retain an objection to "under unconstrained assistance they are negatively related". That is a functional claim from a single-session comparison. Bergh et al.'s data (recall 39% vs 52% at 48 hours, with *no* significant widening of the gap between immediate and delayed test) indicate a one-off encoding difference, not a relation that compounds with use. "Negatively related" should be "lower at the point of measurement, with no evidence yet of divergence over time".

---

## 3. Supervision: compatible if restated as an obligation rather than a capability

Claim 11 says supervision both "survives the assist→execute shift" and has "its evidential occasions removed by the technology". Both cannot hold in the same sense of *survive*. Distinguish **normative survival** (we are obliged to certify it) from **evidential survival** (we can). The Researcher has the first; §7.2 concedes they lack the second ("oversight is mostly unevidenced"). Restated as an obligation, I accept the claim and think it is the most useful sentence in their memo — it tells a programme what it must do rather than what it may hope.

And the two positions converge on the same prescription. Manufacturing evidential occasions — seeded failures, adversarial defence, deliberately limited tooling — is structurally the same move as manufacturing a counterfactual. Both say: stop trying to *observe* the construct in ordinary work, and *engineer* the occasion instead. That synthesis is worth keeping in the brief.

What I retain is the objection at the point of application. Engineered occasions are *proxies*, and their transfer is unmeasured: no study shows that seeded error-detection predicts real oversight performance. So §7's "the defensible assessments are those that can generate their own counterfactual" states a hypothesis in the grammar of a conclusion. That is where overclaim does the most damage, because a programme will build an assessment regime on that sentence and discover only later that its error-detection task measured error-detection-task performance.

---

## 4. Process and provenance: the Researcher concedes more than I did, and not quite enough

Their §5 is better than my §5 on three counts, and I withdraw the corresponding passages: the *constitutive* argument (a provenance record produced by the same system is a second output of the same causal process, so more logging does not converge on validity); the detector-bias and equity point; and the cost/observer-dependence point (51 frame-by-frame screen recordings is a research instrument, not an assessment instrument). My version of this was a slogan — "process evidence is generatable" — where theirs is an argument.

Two things are still missing. First, their proposed residue — "a trace that the model cannot generate" — presupposes that the set is non-empty and useful. The dilemma: any trace rich enough to evidence judgement is instruction-followable by an agent asked to produce it; any trace not instruction-followable is too thin to evidence judgement. What survives is not a trace but an *occasion*: synchronous, human-observed, unscaleable. The process-evidence programme's success condition may therefore be the exact thing it was invented to avoid.

Second, they cover *co-production* (a fidelity problem) but not *strategic production* (an incentive problem). A student can perform reflection for a rubric with no AI involved at all. Once the trace is the assessment, the trace becomes a target. That failure mode is older than generative AI, it is not fixed by authenticity mechanisms, and it interacts badly with the engineered-occasion prescription in §3 above.

---

## 5. The gap that matters most for the brief

The Researcher's "established" claims 1–3 rest on three studies — Bastani, Bassner, Shen & Tamkin — which share one design family: unscaffolded or lightly scaffolded assistance, short exposure, outcome measured with the tool removed. That family reliably produces the pattern. Kestin et al. (Sci Rep 2025, n = 194, crossover, ES 0.63–1.3 SD, tutor as *medium* rather than assistant) sits outside the family and reverses the sign; so does the Nigeria RCT (0.31 SD, and 0.206 SD on a terminal exam not limited to programme content); so does the 35-study meta-analysis. Kestin is absent from the Researcher's memo entirely, and the other two are not in it.

This matters because claim 2's scope condition — "short-exposure, unfamiliar material" — is presented as a boundary on an established effect. With Kestin in view, it is better read as the boundary of *the only design family that produces the effect*. A brief that reports the first reading will be understood to say the evidence shows AI harms learning. The second reading says the evidence shows that one specific way of deploying AI, measured one specific way, produces a small deficit — which is true and much less quotable.

I also note in passing that my base-rate calibration (pooled g of 0.67–1.14 against a 0.10 SD benchmark from LMIC education RCTs, with I² ≈ 91%) adjudicates the meta-analysis contradiction the Researcher had to leave open as unadjudicable. The implausibility does not depend on inspecting outcome coding.

---

## Three claims I now concede

1. **The counterfactual probe is the referent of a competence claim, not a measurement artefact.** My construct-invalidity argument defeats "AI degrades learning"; it does not defeat the probe as a validity requirement. The Researcher's framing is better than mine on the mission's actual question.
2. **The attribution failure is AI-specific in kind, even though the dissociation is generic.** The fact that the causal path can run wholly outside the person is a difference from massed practice, not a degree of it, and I understated it.
3. **Process/provenance evidence is weaker than assessment practice assumes for a structural reason, not a technical one** — co-production is constitutive. Their argument is better than my assertion, and my "arms race" framing was a weaker version of it.

## Three claims I retain

1. **The assistance→execution boundary is a continuum, and the qualitative claim is unsupported.** "The probe ceases to be constructible" should be "the person's share of score variance declines", which is measurable and which nobody has measured.
2. **Supervision survives normatively, not evidentially** — and engineered error-detection is an unvalidated proxy. The Researcher's practical recommendations state this as settled.
3. **The "harm" evidence base is one design family, and the brief must not report it as a general finding.** Kestin, Nigeria and the meta-analytic distribution belong in the evidence base, with Kestin's caveats (immediate post-test, bundled self-pacing and video, ceiling effects).

## One thing the Researcher got right that I missed

The probe is what the claim asserts. I spent my memo arguing that the unaided post-test measures the wrong thing; the Researcher showed that for a competence claim it measures *the* thing, and that the real question is which counterfactual the assessment genre has stipulated. That reframing is more useful than my critique, and it converts an apparently philosophical impasse into an ordinary construct-definition task.

## One thing I got right that the Researcher missed

The base-rate calibration. Effect sizes of g ≈ 0.67–1.14 for "learning outcomes" over weeks, with I² ≈ 91% and critical-thinking estimates near g = 1.0, are implausible against the 0.10 SD median for education RCTs (the benchmark De Simone et al. supply). That adjudicates the Mo et al. versus RCT contradiction the Researcher explicitly left open — and it adjudicates it against the meta-analytic literature without needing its outcome coding.

## What would change my mind

A variance-decomposition or generalisability study estimating the person, tool-condition and task components of performance under genuine execution would defeat my "the probe fractions rather than survives" position — if the person component turns out materially non-zero, attribution under execution is an empirical question rather than a conceptual collapse. Second: a pre-registered, multi-site, difficulty-matched, ≥1-month delayed far-transfer study in higher-ed IT showing a deficit that *widens* over time would defeat my reading of the Bergh result as a one-off encoding difference. Third, and cheapest: a study showing that seeded error-detection performance predicts real oversight performance would remove my objection to the Researcher's practical recommendations, which is currently the part of their memo most likely to be acted upon.

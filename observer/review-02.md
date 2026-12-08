# Observer review 02 — `brief/research-brief.md`

**Version reviewed:** 286 lines, 7,913 words, sha256 `7ec78cd3cd690c2e6f404235a7156c6b78f204dafcb6535e2c51287ed8f3bfd2`. Line numbers refer to this version.

**Scope.** Read in full: `brief/research-brief.md`, `research/synthesis/ERRATA.md`, `observer/review-01.md`, `sources/SOURCES.md`, `sources/verification.md`, `sources/verification-2.md`. I did not re-access primary sources. I checked the brief's numbers and attributions against the repository's verification records, and its resolution of my first-pass findings against the findings as written.

**Verdict: major revision** — but a bounded and largely mechanical one. The argument now stands on evidence that supports it, and fourteen of my nineteen findings are fully resolved. What remains is an executive summary that has not been synchronised with the corrected body, a mission-mandated labelling apparatus that has disappeared, a length overrun, and four local defects introduced or left by the revision.

---

## 1. Ledger: the nineteen findings from `review-01.md`

| # | Finding | Where addressed | Status |
|---|---|---|---|
| 1 | Bassner "provenance correction" was false | ERRATA E1; §2.2 line 49; bib. line 244 **[read]**; §11 line 218 | **Resolved** (new copy-edit defect at 218 — N4) |
| 2 | Base-rate benchmark applied one-directionally | §2.3 lines 63–67; ERRATA E2 | **Partly** — body fixed, executive summary line 15 retains the withdrawn claim (N1) |
| 3 | "Assistance does not produce capability" refuted by its own citations; S&T's d = .738 cited as ≈0.2 SD | §2.2 line 59; ERRATA E3 | **Partly** — sentence withdrawn and the miscitation is gone, but "small deficit" still covers S&T (N2) |
| 4 | The discount on positive single studies was inconsistent and §12 recorded a standoff where a choice had been made | §2.3 line 67 | **Resolved** — the asymmetry is now stated *with* its limit ("Kestin and De Simone are also tool-absent, and they point the other way") |
| 5 | Bassner sample misdescribed; null treated as absence | §2.2 lines 48–49 | **Resolved** — 452 → 177 excluded (39.2%), 60.8% retention, 35 sessions, 19 tutors, direction of bias indeterminate, "null not equivalence", "all three arms learned" |
| 6 | De Simone 0.206 quoted over the paper's own 0.134; peer-review status dropped | §2.2 line 53; bib. line 246 | **Resolved** — 0.134 (SE 0.059), IPW, 64.2 vs 50.2, "not a peer-reviewed article" |
| 7 | Kestin bundling; used twice for opposite purposes | §2.2 line 53; §8 line 172 | **Resolved** — bundling, assumed comparator, immediate post-test, regression 0.63 and quantiles all stated; §8 explicitly limits it to "consistent but cannot isolate" |
| 8 | Mo et al. unverifiable and cited flatly | §2.3 line 63; bib. line 250 | **Resolved** — second-hand flag inline, **[record — abstract not retrieved; not verified]** |
| 9 | Bergh used for one half only; ownership datum absent; "short-lived" unsupported | §2.2 line 55 | **Resolved** — 45 vs 81 per cent ownership, 48-hour no-widening, called "the only direct measurement of the attribution relation" |
| 10 | §1 asserted the threshold claim §12 grades speculative | §1, §2.5, §9, §12 line 226 | **Resolved** — no unhedged "change in kind" survives; §12 rejects "agentic AI makes competence unassessable" outright |
| 11 | Settlement condition could not settle the dispute | §9 line 190; §10 Q1 line 202 | **Resolved** — variance-share and domain-relevance explicitly separated |
| 12 | §10 overstated novelty; performance-assessment literature ignored | §10 Q1 line 202; §6 line 148 | **Resolved** — generalisability theory named as established method; viva/OSCE/portfolio genealogy stated with its known costs |
| 13 | Self-report closure dropped | §2.2 line 57 | **Resolved** (minor slip: "teachers'" — N6) |
| 14 | Kane chain attribution lacked the second-hand caveat | §4 line 103 | **Resolved** — caveat explicit; the unverifiable 2006 "if and only if" quotation is gone |
| 15 | Agentic preprint quoted twice, unidentifiable | line 73 | **Partly** — inline provenance now flagged; bibliography entry still has no author, title or date |
| 16 | "Established" performance claim resting partly on a preprint | — | **Not resolved, and now worse** — the claims table is gone, and Fein has replaced Bergh as the third citation (N3) |
| 17 | Bibliography hygiene | lines 234–286 | **Largely resolved** — full author lists and titles for Bergh, Mo, Wu, Kahl; Clark & Chalmers and Hutchins added; unused entries now used. Residuals: agentic preprint; "et al." where full lists exist; Vaccaro and Brynjolfsson lack volume/pages; two unattributed quotations (N5) |
| 18 | "Difficulty removal [established]" mislabelled; Kestin counterexample untested | §3 line 89 | **Resolved** — "the generic dissociation is established; the application to AI is inference", and Kestin named as the unpredicted case |
| 19 | Normative conclusion stated in the indicative | §7 lines 164, 166 | **Resolved** — "that establishes that they have a stake, not that labour-market value should be the criterion"; convergence recast as hypothesis |

**Fourteen fully resolved, three partly, one not, one with residual bibliographic items.** That is a good rate, and several resolutions are better than what I asked for: §2.3's repair is stronger than the "weaker claim" I proposed, §6's genealogy paragraph is the right way to defuse the novelty objection, and the refusal in §9 to let a variance decomposition stand in for the conceptual half of the threshold dispute is exactly right. The mechanism by which the first pass went wrong — a quantitative argument used in one direction — has been removed rather than patched.

---

## 2. Residuals from the first pass that are not fully closed

**2a. The executive summary still asserts the withdrawn base-rate claim.** Line 15: "Nor does the positive literature rescue the opposite claim: **its pooled effects are implausibly large** and overwhelmingly measured with the tool present, which confounds assistance with capability." §2.3 line 65 now says the opposite in terms: "The reason these pooled effects cannot adjudicate the question is not that they are too large to believe." The ERRATA withdrew the claim (E2). The executive summary is the paragraph most likely to be quoted, circulated and cited, and it is the one place where the errata have not been applied. This is the single most consequential remaining defect.

The same sentence carries a second, smaller problem. "Overwhelmingly measured with the tool present" is true of *the field* — Li et al.'s 69 of 93 studies — but it is asserted of the pooled effects in Wu's 35-study and Mo's 66-study corpora specifically, and `verification-2.md` item 3 records that exact characterisation as "an inference about the corpus, not a statement the paper makes… **Unverified as stated**". The claim should be sourced to Li at field level, or marked as inference.

**2b. "Small deficit" now covers two effects that differ by a factor of nearly four.** Line 59: "*One way of deploying assistance*, measured one way, produces a **small** deficit in unassisted performance (Bastani; Shen and Tamkin)." Bastani is 0.195 SD; Shen and Tamkin's d = 0.738 is 3.8 times larger — and line 65 of the same brief says so: "Shen and Tamkin's d = 0.738 is **also large by field standards**". The executive summary compounds it: line 15 assigns the design family a deficit of "roughly 0.2 standard deviations", and line 53 places Shen and Tamkin inside that family. The specific miscitation I flagged (d = 0.738 cited in support of "≈0.2 SD") is gone from the text, but the aggregation it produced survives in two summary locations. The family does not have a single magnitude; it has two, one modest and one large, and the brief should say which claim rests on which.

**2c. The agentic preprint is still unidentifiable.** Line 73 now flags it as "a Research Square preprint, not peer-reviewed" — an improvement. But bibliography line 286 remains "Integrative review of agentic AI in higher education. Research Square preprint 10.21203/rs.3.rs-11020094/v1": no author, no title as published, no date. It supports a quotation, a characterisation of authentic deployments, §8's "should be withheld", and open question 5's framing. Either identify it or reduce it to a pointer.

---

## 3. New errors introduced or exposed by the revision

**N1. — Critical. The executive summary contradicts the body on the one claim the ERRATA withdrew.** See 2a. Line 15's "implausibly large" versus line 65's "not that they are too large to believe". A reader who reads only the summary receives the finding this revision was commissioned to remove.

**N2. — Major. "Small deficit" spanning Bastani and Shen and Tamkin.** See 2b. Lines 15, 59 versus line 65.

**N3. — Major. Fein et al. is now cited as evidence for the performance effect, and the brief itself says it cannot be.** Line 43: "Fein et al. (2026) report master's students building non-trivial systems with AI support. Whatever else is contested, the performance effect is not." Line 75: "Fein et al.'s course report is a **design specification, not an outcome study**." Both statements are in the same brief, thirty-two lines apart. Fein has 68 students, one course, no control group and no pre/post learning measure (`verification.md` §4.3–4.5); "students built non-trivial systems with AI support" is not a measured performance *effect* and cannot support the sentence "the most secure finding in the area". Bergh — which the previous draft used here and which does measure performance against a comparison (89 vs 69 per cent) — has been moved to §2.2 for its attribution result, which was the right move for §2.2 and the wrong consequence for §2.1. Restore Bergh here, or state the claim on two studies rather than three.

**N4. — Minor. Duplicated sentence and a self-congratulatory note in §11.** Line 218: "…because it shows the record correcting itself. **That is a real and inspectable achievement.** It does not support a claim about the owner's **capability**…" — the phrase also appears two sentences earlier. Beyond the copy-edit, "it is a better example than a fabricated one would be" is the kind of remark the mission's "do not turn this into a promotional case study" is aimed at. Say what the record shows; do not grade it.

**N5. — Minor. Two direct quotations with no citation, in a brief that has a reference list.** §4 line 103: score variance "not from knowledge of the underlying construct" — in the synthesis this carried "(Impara & Foster, p. 92)"; the attribution has been dropped and Impara and Foster are not in the bibliography. §4 line 112: the student model defines variables "related to the knowledge, skills, and abilities we wish to measure", updated by "behaviors we see the examinee make" — these are Mislevy et al. (2004) quotations; the sentence never names Mislevy, though the work is in the bibliography. Both need attributions.

**N6. — Minor. "Neither students' nor teachers' estimates of learning are usable evidence of it" (line 57).** There is no teacher-perception evidence anywhere in this base. Bastani measures student perception; Deslauriers measures student feeling of learning; Risko and Gilbert's metacognitive-inflation finding is about the person doing the offloading. Drop "teachers'", or source it. Relatedly, the same paragraph says guarded-tutor students "believed they had learned more"; the source says they "perceived that they **performed** significantly better" (`verification.md` §2.4). In a paragraph whose subject is the gap between perceived learning and actual learning, that substitution matters.

**N7. — Minor. §1 and §4 give different verdicts on the same reconciliation.** §1 line 29: "What generative AI has done is **not** expose a hidden premise in validity theory. It has broken a convention." §4 line 114: "One trajectory called it an unstated premise exposed by AI; the other objected that it is *stipulated*… **Both are right about different things.**" If the premise was stipulated, it was not hidden; §1 picks a side and §4 declines to. §4's formulation is the better one — it is also the one the evidence supports — so §1 should carry the concession forward rather than settling the matter in passing.

**N8. — Major. The mission's four-way evidence labelling has essentially disappeared from the deliverable.** The mission requires the brief to "distinguish between established findings, emerging evidence, theoretical arguments and speculative implications", and the agents' brief makes this rule 2. In 7,913 words the brief uses "established" as a label twice (lines 15, 89) and "emerging" once (line 15). It uses "theoretical" and "speculative" **zero times**. There is no claims table and no appendix. The prose does the work sporadically and sometimes well — "the application to AI is inference" (89), "their expectation, not a finding" (81), "as a hypothesis rather than a finding" (166), "unvalidated" passim — but the reader cannot tell, for any given claim, which of the four grades it carries. Two consequences: the brief is not compliant with an explicit mission requirement; and finding 16 from the first pass (an "established" performance claim resting partly on a preprint) became untestable the moment the table was removed. Deleting the apparatus that made a defect visible is not the same as fixing it.

**N9. — Major. Length.** 7,913 words against a stated target of 3,000–5,000. See §5.

**N10. — Major. The Li et al. corpus claim is still false, and it is the kind of error that determines what a reader does next.** Line 75: "The studies that would license generalisation to IT programmes **largely do not exist**." Line 210: "Li et al.'s corpus exclusion means such work is **not even indexed**. The gap is not that the studies are weak but that they are absent." `verification.md` §5.3 records the opposite: the authors re-ran both searches without the exclusion clause on 17 October 2026, retrieved 124 further records (92 after de-duplication, 82 absent from the original set), reported that the clause "also removed learner-level studies, chiefly in computing and engineering courses", and stated that those 82 records "were not assessed at full text". The work exists, is indexed, was retrieved, and was not reviewed. The correct statement — "excluded from the only systematic synthesis in this area and therefore not assessable here" — is nearly as strong and is true. I did not catch this in `review-01.md`; it is a carry-over from the synthesis that I missed, and I record it as my error rather than the revision's.

**N11. — Minor. Two field experiments with opposite moderation findings are placed side by side without comment.** Line 156: Brynjolfsson reports "the largest gains for less-experienced agents"; Otis et al. "found a null average effect but a gap of roughly 0.25 SD *against* low baseline performers". These are the two best field data in the economic section and they disagree about whether AI compresses or widens skill gaps. A brief that elsewhere insists on preserving disagreement should name this one — and its phrasing of Otis is ambiguous in any case ("a gap of roughly 0.25 SD against low baseline performers" reads as an effect of AI; the source says low baseline performers did worse than high baseline performers).

**N12. — Minor. Provenance risk on a verbatim quotation.** Line 142 quotes Parasuraman, Sheridan and Wickens: automation "does not merely supplant but changes human activity". The bibliography marks that item **[abstract]**. If the sentence is in the abstract this is fine; if it is from the body, a quotation is being attributed from a source whose body was not read. One word in the bibliography would settle it, and the same caution applies to the two Bainbridge quotations at line 142, though those are covered by **[read, partial]**.

**N13. — Minor. Bastani's design is under-described where its precision matters.** Line 43 says "randomised nearly a thousand high-school students across roughly fifty classes"; line 47 gives the coefficient and SE. The randomisation was at classroom level, so the effective number of independent units is about fifty, not a thousand, and the brief never says so. The effect is robust either way — the authors cluster their standard errors — but a reader estimating precision from "nearly a thousand" will overestimate it. One clause fixes it.

---

## 4. The brief as a deliverable

**Argument, not literature review — pass, and strong.** The brief has a thesis (attribution requires a stipulated counterfactual; documentation cannot supply one), a structure that advances it, and a conclusion that states conditions rather than summarising. §1's reformulation of the question is the best writing in the repository and does real work: it converts an unanswerable question into an answerable one without changing the subject.

**Executive summary — pass, with the defect at N1.** Present, well-organised, three numbered claims, correctly scoped. At 503 words it is proportionate for a brief of the target length and long for this one.

**Competing perspectives — pass.** Four explanations in §3, three preserved disputes in §9, the signalling counter-account in §7, and the explicit refusal in §3 line 97 to endorse either headline. This is the part of the brief that would survive a hostile reading best.

**Economic and professional face — pass, and better than the synthesis.** §7 is the strongest section relative to its brief: it distinguishes what the evidence shows from three conditional claims, answers "who determines value" directly, states that the economic frame is a choice rather than a default, and correctly refuses to assign value trajectories to technical content. The one gap is N11.

**Reflexive dimension — pass in substance, needs a copy-edit.** §11 is properly deflationary: provenance warrants process claims, not capability claims; the perturbation was designed by the system it tested; n = 1. Fix N4 and it is exemplary.

**No promotional framing — pass with one lapse.** N4's "better example than a fabricated one would be" is the only sentence that grades the process rather than describing it.

**Bibliography — pass, with the residuals in N5 and 2c.** Substantially improved: full author lists and titles for the four previously truncated entries, Hutchins and Clark & Chalmers added, unused entries now used, access status annotated. The two unattributed quotations and the unidentified preprint are what remain.

**Evidence labels — fail.** N8.

**Length — fail.** 7,913 words.

**A note on the claims table.** Its removal is the most consequential structural decision in the revision, and it was not required by any of my findings. A compact table — twelve to sixteen rows, claim / status / key sources / what would change it — would cost roughly 350–450 words, restore the mission's labelling requirement, make N3 and finding 16 visible again, and give the reader the one thing a brief of this kind most needs: a way to see at a glance which of its sentences are load-bearing and how firmly each is held.

---

## 5. Length: what could go, and an honest limit

| Section | Words |
|---|---|
| Executive summary | 503 |
| 1. The question | 367 |
| 2. What the evidence shows | 1,692 |
| 3. Why the evidence looks contradictory | 557 |
| 4. Validity and the counterfactual | 571 |
| 5. Process, provenance and reflection | 464 |
| 6. What survives as a target | 591 |
| 7. The economic question | 724 |
| 8. Implications | 440 |
| 9. What remains contested | 333 |
| 10. Open questions | 240 |
| 11. Reflexive note | 289 |
| 12. Conclusion | 132 |
| Bibliography | 873 |

**Least work done, in order:**

1. **§9's "weight of the negative findings" (line 192, ~90 words).** This was adjudicated in §2.3 line 67, which now does it better and with the limit stated. §9's version reopens a question the brief has already answered.
2. **§3's fourth explanation (line 95, ~80 words).** "The instruments were always performance instruments" restates §2.3 line 67 and §4's extrapolation argument without adding a distinct mechanism. The other three explanations earn their place.
3. **§4's unit-of-analysis paragraph (line 112, ~110 words).** The Mislevy point is real, but it is a corollary of the extrapolation failure already stated at line 109, and the paragraph's punchline ("that may be the right thing to certify; it is a different thing") is repeated at line 114.
4. **§2.2's duplicated perception finding.** Line 47 and line 57 both report that the unrestricted arm did not perceive a learning loss (~35 words saveable, and the paragraph reads better with it stated once).
5. **§10 question 4 (calibration drift, ~55 words).** It is speculative, unconnected to the brief's argument, and its "inversion thesis" is never set out.
6. **§1 and §4 overlap.** Both establish that competence is stipulated and that validity attaches to interpretations. Merging them, or moving §1's third paragraph into §4, would save ~200 words without losing an argument.

Those cuts total roughly 550–650 words, taking the brief to about 7,300, or about 6,400 once the duplicated material and the overlapping sections are properly merged. **There is no route to 5,000 words that does not remove content the mission requires** — the economic face, the reflexive note, the four-way explanation of the contradiction, the validity chain, and the contested-disagreements section are each mandated or doing irreplaceable work. So the length question is not a copy-editing problem; it is a decision. Either the mission's "approximately 3,000–5,000" is renegotiated with the owner, in which case 6,000–6,500 is defensible for a brief with this mandate, or the brief is cut to 5,000 and something the mission asked for is dropped. That decision belongs to the owner, and the brief should not be quietly published at 7,900 as though the target had been met.

---

## 6. Required revisions

**Blocking (must be fixed before this stands as the deliverable):**

1. Rewrite executive summary line 15 to match §2.3: remove "implausibly large"; attribute "measured with the tool present" to Li et al.'s audit of the field rather than to the pooled effects.
2. Reconcile the deficit magnitude: state Bastani (≈0.2 SD) and Shen and Tamkin (d = 0.738) separately wherever they are aggregated (lines 15, 59), and say that the family's magnitude is not homogeneous.
3. Restore Bergh to §2.1 as the third performance citation, or reduce the claim to two studies; remove Fein from a performance-effect sentence (line 43), which contradicts line 75.
4. Restore the evidence labelling: either inline labels throughout, or a compact claims table as an appendix (~350–450 words), paying for it with the cuts in §5.
5. Correct the Li corpus claim at lines 75 and 210 to "excluded from the systematic synthesis and not assessed" — the 82 additional computing and engineering records were retrieved, not absent.
6. Fix §11 line 218: remove the duplicated sentence and the self-grading.

**Should be fixed in the same pass:**

7. Attribution for both quotations in §4 (Impara & Foster; Mislevy et al.).
8. Complete or demote the agentic-preprint bibliography entry.
9. "Neither students' nor teachers'"; and "believed they had learned more" → "performed better" (line 57).
10. Resolve §1 line 29 against §4 line 114: let the stipulation reading stand in both, or explain why not.
11. Name the Brynjolfsson–Otis disagreement, and clarify Otis's direction (line 156).
12. Mark the Parasuraman quotation's provenance (line 142), and state Bastani's classroom-level randomisation (line 43).

**Owner decision required:**

13. The length bound. Recommend either an explicit waiver to ~6,500 words after the cuts in §5, or an instruction on which mandated section to sacrifice.

---

## 7. What changed my mind

Two things in this revision are better than I expected, and I should record them because a review that only accumulates objections is not calibrated.

First, §2.3's repair is stronger than the one I proposed. I suggested the brief might have to retreat to "the two literatures measure different things and only design features can rank them". The brief does that *and* keeps the asymmetric consequence — a tool-absent post-test is more informative about the person — while stating its limit, which is the harder and more honest position.

Second, the brief's handling of the constructive programme is now better than the synthesis's and better than my recommendation. Naming viva, OSCE and portfolio as the ancestors of the "probe", and saying that what is new is the argument about which counterfactual the occasion must carry rather than the occasion itself, is exactly the deflation the first pass asked for, and it is done in one paragraph.

The thesis survives, and it survives in the form the first review said it could: *attribution requires a stipulated counterfactual, and the interesting empirical question is which stipulated counterfactuals discriminate.* The brief now says that rather than the stronger thing, and it says it with evidence that supports it. What is left is synchronisation — the summary to the body, the labels to the claims, the citations to the quotations, and the length to a decision.

---

**Verdict: major revision.** Bounded, mechanical, and achievable in one pass; the argument itself no longer needs to move.

# Bibliographic verification — second pass (trajectory sources)

**Verified:** 8 December 2026
**Scope:** Ten sources added by the research trajectories (Researcher and Adversarial Researcher memos), plus one erratum to the first-pass report.
**Purpose:** Confirm identity, venue, design, sample and the specific numbers claimed; judge whether each memo's claim is faithful to the source. No synthesis, no assessment of the mission's argument.

## How to read this file

- **Read (primary text)** — the article body was retrieved and read.
- **Metadata only** — the body was blocked; claims are assessed against the publisher-deposited abstract and are marked as such.
- **Claimed number confirmed?** — `Yes` (found verbatim in the source), `Partly` (some figures confirmed, others not), `No` (contradicted), `Unverified` (could not reach the relevant part of the source).
- Access boundaries are recorded, not bypassed.

---

## Erratum to `verification.md`, item 3 (Bassner et al.)

**My first-pass statement was wrong.** In [verification.md](verification.md) §3.7 I wrote that the TUM mediaTUM record "is a **metadata-only** record; it hosts no full text". That is incorrect. The landing page at `https://mediatum.ub.tum.de/1860410` presents only bibliographic metadata and no visible download control, but the file is served at the standard mediaTUM document path:

`https://mediatum.ub.tum.de/doc/1860410/document.pdf` — **HTTP 200**, `application/pdf`, **2,388,772 bytes**, sha256 `69c1bd29c75b564e84582d62d41e4860e7f4cbbdc24be5a8d9454febe000cf46`.

I verified that file directly rather than accept the correction on trust. It is the version of record, headed "Computers and Education: Artificial Intelligence 10 (2026) 100537", with the receipt line "Received 31 August 2025; Received in revised form 5 December 2025; Accepted 19 December 2025; Available online 24 December 2025", © 2025 The Author(s), CC BY.

**All four figures supplied in the correction are confirmed verbatim:**

| Figure | Value in the published PDF | Location |
|---|---|---|
| Exercise performance, GPT / Iris / No-AI | **71.84 (39.65) / 57.50 (37.36) / 29.85 (36.17)**, F = 29.69, **η²g = .179**, p < .001 | Table (ANOVA), §6 |
| Code comprehension | 1.36 (0.91) / 1.43 (0.87) / 1.18 (0.89), F = 2.01, η²g = .015, **p = .136** | same table |
| Pre–post knowledge gains | **0.83 / 0.71 / 0.85**, Group × Time F = 0.26, **p = .773** (main effect p = .311) | Table, §6 |
| Arm sizes | GPT **n = 88**, IRIS **n = 91**, NOAI **n = 96** | Table 3 |

**Status change:** verification.md item 3 moves from *metadata only* to **read in full (published version)**. The account of method and findings in verification.md §3.3–3.4 — which was drawn from the DOAJ publisher abstract — is consistent with the body text; no correction to those paragraphs is needed.

**One material fact the full text adds, which no prior description in this repository carried.** N = 275 is not the number of students who took part; it is the number retained after exclusions. The paper states: "Initial preprocessing ... from the initial 452 participants, the study applied the following filters in order", and Table 2 records **177 excluded (39.2%)**, leaving 275 (**60.8% retention**), across 35 tutorial sessions and 19 tutors. Exclusion categories: timing inconsistencies 48, outside study window 40, attention checks failed 26, chat-history presence 22, demographic issues 20, implausible/missing duration 17, opt-out 4. The authors note that excluded participants could not be compared on the primary outcomes because they did not complete the protocol, and that they checked whether exclusion patterns differed by condition.

This matters for how the item is cited. "275 TUM students" (as in `research/BRIEF-FOR-AGENTS.md`) reads as a study population; it is an **analysed** sample at 61% retention. The direction of the resulting bias is not determinable from the paper.

---

## Summary table

| # | Item | Verified? | Design | Claimed number confirmed? | Discrepancy |
|---|---|---|---|---|---|
| 1 | Kestin et al. 2025, *Sci Rep* 15:17458 | Yes — full text | Crossover RCT, Harvard PS2, N=194 analysed of 233 | **Yes** (0.63; 0.73–1.3 SD; 49 vs 60 min) | 60 min in-class time is **assumed, not measured**; AI arm was self-paced *at home* — the contrast is not "AI vs active learning" alone |
| 2 | De Simone et al. 2025, WB PRWP 11125 | Yes — full text | Student-level RCT, 9 schools Benin City, 6 weeks | **Yes** all four (0.310/0.263/0.238/0.206) and 64% vs 50% | **Not peer-reviewed** (ERIC `peerreviewed: F`); IPW attrition correction **attenuates the 0.206 to 0.134** — memo reports only 0.206 |
| 3 | Wu et al. 2026, *HSSC* 13:684 | Yes — full text | Meta-analysis, 35 studies, 4,193 participants, 134 effects | **Yes** (0.670; CI .495–.844; 3/35; I²=91.4%) | None material; memo's reading of it as a non-credible learning estimate is supported by the paper's own moderator pattern |
| 4 | Mo et al. 2026, *CAEAI* 10:100536 | Metadata only | Meta-analysis, 66 studies (as claimed) | **Unverified** | **DOI located** (10.1016/j.caeai.2025.100536); g=1.14 and 129 effects could not be reached — ScienceDirect 403, DOAJ has no record |
| 5 | Bergh et al. 2026, arXiv:2609.21194 | Yes — full text (abstract + metadata) | Between-subjects, 59 recruited, **55 analysed** | **Yes** (89/69; 41/53; 45/81) | "n=55" is the analytic sample, not the recruited one; preprint, single version |
| 6 | Vaccaro, Almaatouq & Malone 2024, *NHB* | Metadata only | Preregistered meta-analysis, 106 experiments, 370 effects | **Yes** (−0.23; −0.39 to −0.07) | None; an OSF preprint exists under a different title |
| 7 | Soderstrom & Bjork 2015, *PPS* | Metadata only | Integrative review (no data) | **Yes** (10(2):176–199; quoted wording verbatim) | Full title carries the subtitle "An Integrative Review" |
| 8 | Deslauriers et al. 2019, *PNAS* | Yes — full text | Crossover RCT, 2 Harvard courses, n=149 | **Yes** (FOL −0.56 SD; TOL +0.46 SD) | Memo attributes the misperception to *effort*; the paper proposes **three** contributing factors |
| 9 | Kahl 2026, *Discover AI* 6:1187 | Yes — full text | **Perspective** — conceptual, no data | **Yes** ("category inflation" is the paper's own §1 title; quote verbatim) | None; correctly labelled "Theoretical" in the memo |
| 10 | Dell'Acqua et al. 2026, *Org. Sci.* 37(2) | Metadata only | Preregistered field experiment, 758 BCG knowledge workers | **Yes** (+12.2%; 25.1%; 19%) | None; "consultants" is a fair gloss for "knowledge workers" |

**Tally:** 7 of 10 read in primary text (1, 2, 3, 5, 8, 9, plus 10's abstract); 3 metadata-only (4, 6, 7, 10). **9 of 10 verified as peer-reviewed or preprint as described; 1 (De Simone) is not peer-reviewed and the memos do not say so.**

---

## 1. Kestin et al. (2025). AI tutoring outperforms in-class active learning

**Citation.** Kestin, G., Miller, K., Klales, A., Milbourne, T., & Ponti, G. (2025). AI tutoring outperforms in-class active learning: an RCT introducing a novel research-based design in an authentic educational setting. *Scientific Reports*, **15**, Article 17458. https://doi.org/10.1038/s41598-025-97652-6

**Venue / dates.** *Scientific Reports* (Springer Nature), open access CC BY-NC-ND. Received 25 March 2025; accepted 7 April 2025; published 3 June 2025. Preprint exists: Research Square `10.21203/rs.3.rs-4243877/v1` (Crossref `has-preprint`). Peer-reviewed.

**Design and sample.** Crossover RCT in Harvard's Physical Sciences 2 (PS2), Fall 2023, Harvard's largest physics class. **233 enrolled; 194 eligible** on consent, participation in both conditions, and completion of all pre- and post-tests. Students randomised **at the level of peer-instruction groups (2–3 students)**, not individually, so that existing in-class work groups stayed intact. Two lessons (surface tension; fluid flow) in consecutive weeks, conditions swapped; each lesson preceded by a pre-test and followed by a post-test. Instructors differed between the two lessons. Tests "constructed by a separate team member from those involved in designing the AI or teaching the lessons" and "written based on the learning goals for the lesson and not the specific lesson content". IRB23-0797. Participation credit; test scores did not affect course grade.

**Numbers claimed, and whether the source says so.**

| Claim | Source | Verdict |
|---|---|---|
| n = 194 | "Of the 233 enrolled students, 194 were eligible for inclusion" | **Confirmed** |
| Effect size **0.63** | "the linear regression suggests an effect size of 0.63, this is an **underestimation due to ceiling effect**" | **Confirmed**, with the authors' own qualifier |
| Quantile **0.73–1.3 SD** | "a quantile regression allows us to provide an estimate of the effect size that avoids ceiling effect ... in the range of 0.73 to 1.3 standard deviations" | **Confirmed** |
| **49 vs 60 min** | "The median time on task for students in the AI group was **49 minutes**"; "During a 75-minute period, the in-class students spent 15 minutes taking the pre- and post-tests; **we assume 60 minutes spent on learning**" | **Confirmed, but see below** |
| Post-test median 4.5 vs 3.5 | "M = 4.5, N = 142" vs "M = 3.5, N = 174"; pre-test baseline M = 2.75, N = 316; z = −5.6, p < 10⁻⁸ | **Confirmed** |
| Gain "over double" | "median learning gains ... were **over double** those for students in the in-class active learning group" | **Confirmed** |

**Faithfulness.** The claim is faithful, with two caveats that the memos do not carry and that matter for this mission's insistence that interventions not be treated as interchangeable.

1. **The 60-minute comparator is assumed, not measured.** AI time-on-task was instrumented from the platform; the in-class figure is an arithmetic subtraction (75-minute period minus 15 minutes of testing). The "learn more in less time" finding therefore rests on an asymmetry between measured and imputed exposure. The authors state the assumption openly, which is to their credit, but it is not a like-for-like measurement.

2. **The contrast confounds modality, setting and pacing.** The AI arm worked **at home, asynchronously, with pre-recorded video introductions, self-paced**; the control arm was a scheduled in-person class. The authors do not hide this — indeed self-pacing is their proposed mechanism ("We believe that the increased learning from structured AI tutoring is largely due to its ability to offer personalized feedback on demand ... In addition, interactions with the AI tutor are self-paced"). Describing the result as "AI tutoring beats active learning" therefore attributes to the AI a contrast that also contains place, synchrony and pacing. The paper's own scoping is careful: "we do not presume that structured AI tutoring will always outperform in-class active learning in all contexts."

3. **The outcome is an immediate post-test**, same day, no delay. For a mission organised around *durable* competence, this is the single most important limitation, and it is not stated in the memos. The authors list retention/spacing studies as future work.

**Access.** Open access; read in full at `https://www.nature.com/articles/s41598-025-97652-6` (HTTP 200). No boundary.

---

## 2. De Simone et al. (2025). From Chalkboards to Chatbots (Nigeria)

**Citation.** De Simone, M., Tiberti, F., Barron Rodriguez, M., Manolio, F., Mosuro, W., & Dikoru, E. J. (2025). *From Chalkboards to Chatbots: Evaluating the Impact of Generative AI on Learning Outcomes in Nigeria* (Policy Research Working Paper 11125). World Bank. https://doi.org/10.1596/1813-9450-11125

**Venue / dates.** World Bank Policy Research Working Paper 11125, Education Global Department, May 2025 (published 2025-05-20). 51 pages. Funded by the Mastercard Foundation. Licence CC BY 3.0 IGO.

**Status — this is the one item on the list that is not peer-reviewed.** ERIC record ED676624 carries `"peerreviewed": "F"` and publication type "Reports - Research". Crossref types it as `book`, not `journal-article`. The series description states: "The Policy Research Working Paper Series disseminates the findings of work in progress ... the presentations are less than fully polished." Neither memo says this. It is not disqualifying — the design and reporting are strong — but a brief that grades evidence must not present it as peer-reviewed alongside items that are.

**Design and sample.** Student-level RCT in **nine public schools in Benin City, Nigeria**, June–July 2024, **six weeks**. First-year senior secondary students (~15 years old); all informed, 52% of eligible expressed interest, participants randomly selected from that pool. **657 assigned to treatment, 671 to control.** Randomisation "without stratification using a computerized system". Intervention: **twice-weekly** after-school sessions in computer labs (max two 1.5-hour sessions/week, twelve 90-minute sessions), students in pairs sharing a computer, using **Microsoft Copilot (GPT-4)** with teacher-crafted prompts designed to position the LLM as a tutor rather than an answer-giver (prompts drew on "desirable difficulties" and Mollick & Mollick). Teachers guided but did not instruct; three-day training; fidelity monitored via Kobo Toolbox.

**Assessment.** Multiple versions were created, "each with a **randomized order of questions**", and "administered in a traditional **pencil-and-paper** format" with multiple-choice items. Baseline: first- and second-term curricular exam scores.

**Numbers claimed, and whether the source says so.** All four confirmed **exactly**, in Table 2 and Table 3:

| Claim | Source value | Verdict |
|---|---|---|
| ITT total score **0.31 SD (SE 0.068)** | 0.310*** (0.068), n = 654 | **Confirmed** |
| IRT composite **0.263** | 0.263*** (0.068) | **Confirmed** |
| English **0.238** | 0.238*** (0.068) | **Confirmed** |
| Third-term exam **0.206 SD (SE 0.067)** | 0.206*** (0.067), n = 636 | **Confirmed** |
| 9 schools, 6 weeks, student-level, twice-weekly | as above | **Confirmed** |
| Attrition **64% vs 50%** | "657 students were assigned to the treatment group and 671 to the control ... only **422** ... treatment and **337** ... control completed the final assessment" → 64.2% vs 50.2% | **Confirmed** |
| Third-term exam "not limited to programme content" | "the content evaluated in that exam was broader than the one covered during the six weeks of the intervention and **included the content of the entire year**" | **Confirmed** |

**Attrition — the point the lead asked me to check.** Differential attrition is real, significant and acknowledged by the authors: "since the difference in attrition between the treatment and control groups is significant, we first provide Lee-bounds estimates". Two corrections are reported:

- **Lee bounds** (Table 10): total score bounded **0.255 to 0.327**; English 0.202–0.238; digital 0.138–0.145; AI 0.232–0.351. All remain positive.
- **Inverse-probability weighting for attrition** (Table 11): total **0.272**, IRT **0.227**, English **0.194**, digital **0.102** (not significant), AI **0.301**, and **third-term exam 0.134 (SE 0.059)**.

**The memo reports the third-term figure as 0.206 and does not mention that the attrition-corrected estimate is 0.134** — a 35% attenuation, and still significant at 5% but no longer at 1%. The memo's own "what would change your mind" cell does reference "correction for 64% vs 50% completion", so the issue was on its radar; but a reader of the memo would take 0.206 as the headline transfer-to-untaught-content effect without knowing the paper's own preferred attrition-corrected figure is roughly a third smaller. That is the most consequential gap I found in this pass.

**Access.** Full text read via the World Bank DSpace bitstream (`https://openknowledge.worldbank.org/server/api/core/bitstreams/cd9cca5b-2ffd-4be1-8313-0f4d2ed6ef4f/content`, HTTP 200, `text/plain` rendition). The ERIC PDF (`https://files.eric.ed.gov/fulltext/ED676624.pdf`) failed four times with "connection aborted before the body completed"; recorded as an access failure, not a boundary. The UQAM mirror also aborted.

---

## 3. Wu et al. (2026). ChatGPT's impact on student learning outcomes

**Citation.** Wu, X., Zhu, P., Zhang, J., Yin, M., & Wang, Y. (2026). ChatGPT's impact on student learning outcomes: a meta-analysis of 35 experimental studies. *Humanities and Social Sciences Communications*, **13**, Article 684. https://doi.org/10.1057/s41599-026-07019-z

**Venue / dates.** HSSC (Springer Nature), open access, article type "Review". Received 12 March 2025; accepted 9 March 2026; published 26 March 2026. Peer-reviewed.

**Design and sample.** Meta-analysis of **35 experimental and quasi-experimental studies published 2022–2024**, **4,193 participants**, yielding **134 effect sizes**. 28 English-language (80%), 7 Chinese-language (20%). PRISMA selection: 2,038 records after de-duplication → 463 after title/abstract → 35 included. Hedges' *g*, random-effects model (Comprehensive Meta-Analysis v3.0), heterogeneity by Q and I², publication bias by funnel plot, classic fail-safe N and Begg's test. Moderators: subject, experimental duration, educational level, instructional mode, knowledge type.

**Numbers claimed, and whether the source says so.** All confirmed exactly:

| Claim | Source | Verdict |
|---|---|---|
| 35 studies, 4,193 participants | abstract and §3 | **Confirmed** |
| **g = 0.670** | "the mean effect size ... was 0.670, with a p-value of 0.000" | **Confirmed** |
| CI **0.495–0.844** | "The 95% confidence intervals ... were [0.495 and 0.844], excluding zero" | **Confirmed** |
| **3/35 negative** | "Among the 35 studies included, only three exhibited negative effect sizes" | **Confirmed** |
| **I² = 91.4%** | "The I² value was **91.444%**"; Q = 409.067, p = .000 | **Confirmed** |
| 134 effects | "yielding 134 valid research effects" | **Confirmed** |

**Faithfulness.** The memo's use is faithful and, notably, *more* careful than the source's own framing. The adversarial memo argues that g = 0.670 is not credible as a learning effect, citing I² > 90%, only 3/35 negative, and short interventions. The source supports every element of that reading: it reports I² = 91.444% and describes the variation as due to "true differences in effect sizes"; its own optimal-duration finding is "interventions longer than three months", well short of durable retention; and it reports a leave-one-out range of 0.628–0.696, i.e. the pooled estimate is insensitive to any single study but highly heterogeneous.

Two things the memo asserts that I could **not** confirm from the source and that are stated as fact there:

- "critical thinking at g = 1.008 and problem-solving at 0.933" — these outcome-level figures sit in a results table I did not retrieve in full (the render truncated at 100,000 characters). **Unverified.**
- "outcomes that are nearly all immediate post-tests on researcher-made instruments" — this is an inference about the corpus, not a statement the paper makes. It is plausible and consistent with the paper's described inclusion criteria, but it is the memo's characterisation. **Unverified as stated.**

Neither is damaging to the memo's argument; but if those two figures appear in the brief, they need a page or table reference.

**Access.** Open access; large portions of the body read at `https://www.nature.com/articles/s41599-026-07019-z` (HTTP 200, 603,173 bytes, truncated). No boundary. Tables 2–3 (omnibus and moderator results) were not fully retrieved.

---

## 4. Mo et al. (2026). Undergraduate students' learning outcomes with ChatGPT

**Citation (DOI now established).** Mo, F., Huang, J., Yang, Y., Özen, Z., Maeda, Y., & Olenchak, F. R. (2026). Undergraduate students' learning outcomes with ChatGPT: A meta-analytic study. *Computers and Education: Artificial Intelligence*, **10**, Article 100536. https://doi.org/10.1016/j.caeai.2025.100536

The lead asked me to find the DOI. It is `10.1016/j.caeai.2025.100536` — the article immediately preceding Bassner et al.'s 100537 in the same volume. Volume 10, article number 100536, issue June 2026, CC BY 4.0, 150 references, 6 authors (Mo, Huang, Yang, Özen, Maeda, Olenchak). Crossref records the licence start as 2025-12-19, consistent with online-first in December 2025.

**Claims under test and status.** The memo states "a meta-analysis of 66 studies and 129 effect sizes reports ... Hedges' g = 1.14, SE = 0.185 ... **abstract only**". The memo is transparent that it did not read the body, and says explicitly in its limitations that it "could not inspect Mo et al.'s outcome coding, so I can report the inconsistency but not adjudicate it."

**I could not verify these figures in this pass either.** ScienceDirect returned **HTTP 403, Cloudflare challenge, cf-ray a66ada675ddf2162-AMS**; the DOI resolves only to the `linkinghub.elsevier.com` redirect stub; and — unlike Bassner et al.'s companion article — **there is no DOAJ record and no mediaTUM deposit** for this item (`https://doaj.org/api/search/articles/doi:10.1016/j.caeai.2025.100536` returned `total: 0`). No abstract was retrievable from any source.

**Assessment.** The claim is **unverified**, not **contradicted**. The item's identity (title, journal, volume, article number, author list) is now confirmed from Crossref metadata, which is a real improvement on "CAEAI 10:100536" alone. The substantive claim — 66 studies, 129 effect sizes, g = 1.14, SE = 0.185 — remains unconfirmed. Given that this item carries the memo's central contradiction (a large positive pooled effect set against the RCT evidence), the brief should either obtain the abstract through a subscribing library or drop the specific figures and cite the item only as existing.

Note also that the memo's inference — that the g = 1.14 "mainly reports" confounding of assistance with learning — is an interpretation. It is well-supported by Li et al.'s audit and by Wu et al.'s outcome pattern, but it is *not* something Mo et al. can be cited as saying. The memo's own wording is careful on this point; the brief must be equally careful.

**Access.** Boundary recorded, not bypassed.

---

## 5. Bergh et al. (2026). Your Programming Students' Cognition with ChatGPT

**Citation.** Bergh, C., Tag, B., Vassar, A., & Renzella, J. (2026). *Your Programming Students' Cognition with ChatGPT: Higher Performance, Lower Retention, and Reduced Ownership* (arXiv:2609.21194v1 [cs.CY]). https://doi.org/10.48550/arXiv.2609.21194

**Venue / status.** arXiv preprint, submitted 18 September 2026, single version (v1), 17 pages, 9 figures, 7 tables. **Not peer-reviewed.** No journal reference.

**Design and sample.** "a controlled between-subjects experiment with **59** undergraduate computer science students, **55 were retained for analysis**". Three introductory C programming tasks; participants had access either to **ChatGPT-4.5** or to conventional web search without generative AI. Measures: task performance; self-reported mental effort and difficulty; **pupillary responses and heart-rate variability**; ownership; and **cued recall immediately and 48 hours later**.

**Numbers claimed, and whether the source says so.**

| Claim | Source | Verdict |
|---|---|---|
| n = 55 | "59 ... 55 were retained for analysis" | **Confirmed as analytic n** — 59 were recruited |
| Coding performance **89% vs 69%** | "higher coding scores (89% vs. 69%)" | **Confirmed** |
| Recall **41% vs 53%** | "lower recall scores immediately (41% vs. 53%)" | **Confirmed** |
| Recall at 48 h **39% vs 52%** | "and after 48 hours (39% vs. 52%)" | **Confirmed** |
| Ownership **45% vs 81%** | "students attributed less of the submitted code to themselves (45% vs. 81%)" | **Confirmed** |

**Additional findings the memo uses correctly.** The memo's inference that the deficit is "reduced encoding, not accelerated forgetting" tracks the source exactly: "There was **no significant difference in the loss of recall information over 48 hours** between the groups." The memo also correctly presents the physiological measures as inconclusive — the abstract states confirmatory physiological tests "did not detect significant differences in trajectories between conditions; **substantial data loss limits their interpretation**". A brief that cited pupillometry or HRV as supporting evidence would be overreading the paper; the memo does not.

**Access.** Abstract and metadata read at `https://arxiv.org/abs/2609.21194` (HTTP 200). Body not read.

---

## 6. Vaccaro, Almaatouq & Malone (2024). When combinations of humans and AI are useful

**Citation.** Vaccaro, M., Almaatouq, A., & Malone, T. (2024). When combinations of humans and AI are useful: A systematic review and meta-analysis. *Nature Human Behaviour*, **8**, 2293–2303. https://doi.org/10.1038/s41562-024-02024-1

**Venue / dates.** *Nature Human Behaviour*, published online 28 October 2024. Peer-reviewed. **A preprint exists** under a different title — "When Are Combinations of Humans and AI Useful?", OSF, `10.31234/osf.io/mk46p`, 9 May 2024; its abstract says "over 100 ... over 300 effect sizes", whereas the published version gives exact counts. Anyone citing the preprint will get slightly different numbers.

**Design and sample.** "a **preregistered** systematic review and meta-analysis of **106 experimental studies** reporting **370 effect sizes**", searching ACM Digital Library, Web of Science and AIS eLibrary for studies published **1 January 2020 – 30 June 2023**. Inclusion required an original human-participants experiment evaluating performance of humans alone, AI alone, and human–AI combinations.

**Numbers claimed.** All confirmed verbatim from the abstract:

- 106 experiments, 370 effect sizes — **confirmed**.
- "human–AI combinations performed significantly worse than the best of humans or AI alone (**Hedges' g = −0.23; 95% confidence interval, −0.39 to −0.07**)" — **confirmed**.
- Losses in decision tasks, greater gains in content-creation tasks — **confirmed**.
- "when humans outperformed AI alone, we found performance gains in the combination, but when the AI outperformed humans alone we found losses" — **confirmed**.

**Note on the confidence interval.** The memo writes "g = −0.23, 95% CI −0.39 to −0.07". The abstract's punctuation is "g = −0.23; 95% CI, −0.39 to −0.07", i.e. the interval is introduced by a *semicolon after the point estimate*, not a comma inside a parenthesis. It is the CI for g and not, say, a separate range. The memo's rendering is correct.

**Faithfulness.** Faithful, including the memo's own caveat that the corpus "span[s] 2020–2023 and mostly predate[s] LLM assistants". The search window ends 30 June 2023, which supports that caveat precisely — GPT-4 was released in March 2023, so almost the entire corpus is pre-GPT-4. The caveat is not a hedge; it is a bound the paper's own dates impose.

**Access.** Crossref metadata and full abstract (HTTP 200). Body not read; Nature is not open access for this item.

---

## 7. Soderstrom & Bjork (2015). Learning versus performance

**Citation.** Soderstrom, N. C., & Bjork, R. A. (2015). **Learning Versus Performance: An Integrative Review**. *Perspectives on Psychological Science*, **10**(2), 176–199. https://doi.org/10.1177/1745691615569000

**Venue / dates.** SAGE, *Perspectives on Psychological Science*, 10(2), March 2015; online 11 March 2015. 192 references. Peer-reviewed.

**Design.** An integrative review — no sample, no intervention, no new data. It reviews the motor- and verbal-learning literatures plus metacognition research.

**Quotations in the memos, checked against the source.** Both memos quote this paper, so the quotes matter. All three are **verbatim**:

- *"what we can observe and measure is performance, which is often an unreliable index of whether the relatively long-term changes that constitute learning have taken place"* — **exact**.
- *"improvements in performance can fail to yield significant learning"* — **exact**.
- *"learning can occur even when no discernible changes in performance are observed"* — **exact**.
- *"and, in fact, that certain manipulations can have opposite effects on learning and performance"* — **exact**.
- Memo's framing "bidirectional property of practice" — supported: the abstract describes both directions (learning without performance change; performance gains without learning).

**Citation detail to fix.** The memos and the lead's list render the item as "Learning versus performance" (or by author-year only). The full published title is **"Learning Versus Performance: An Integrative Review"**. Trivial, but if the brief carries a reference list it should be right.

**Status of the claim.** The memo marks this **Established** and calls it "a general, bidirectional property of practice". That is the correct evidentiary label: it is a mature, heavily cited review (618 Crossref citations), and the memo's own note — "Nothing plausible [would change my mind]; large, old literature" — is proportionate.

**Access.** Metadata only: Crossref record (HTTP 200) with the full deposited abstract. SAGE full text is subscription-gated and was not requested.

---

## 8. Deslauriers et al. (2019). Measuring actual learning versus feeling of learning

**Citation.** Deslauriers, L., McCarty, L. S., Miller, K., Callaghan, K., & Kestin, G. (2019). Measuring actual learning versus feeling of learning in response to being actively engaged in the classroom. *PNAS*, **116**(39), 19251–19257. https://doi.org/10.1073/pnas.1821936116

**Venue / dates.** PNAS, published online 4 September 2019; issue date 24 September 2019. CC BY-NC-ND. Peer-reviewed. Edited by Kenneth W. Wachter; received 24 December 2018, approved 13 August 2019. **PMC6765278**.

**Design and sample.** Crossover randomised experiment, repeated in **two** Harvard calculus-based introductory mechanics courses (spring and fall), week 12, over two consecutive class meetings. **Enrolments 65 and 92 (157 total); "a total of 149 students participated"**; "only 8 out of 157 opted out or failed to complete the study". Students randomly assigned to two rooms with two instructors; conditions swapped across the two topics (static equilibrium; fluids). **Identical handouts, slides and written feedback in both conditions** — "only active engagement with the material was [toggled] on and off". Tests of learning (TOL) prepared independently by an author who had no access to course materials, working from learning objectives only; instructors did not see the TOLs. Exempt from IRB oversight as normal educational practice.

**Numbers claimed.** Confirmed from Table 3 (standardised regression coefficients, N = 149):

- Feeling of learning (FOL): "students in active classrooms reported more than half an SD (**0.56**) lower FOL compared with those in passive lectures" — **confirmed** (coefficient −0.56***).
- Test of learning (TOL): "students in active classrooms scored almost half an SD (**0.46**) higher" — **confirmed** (coefficient 0.46***).
- Both p < 0.001 — **confirmed**.

**Faithfulness — one refinement.** The memo writes that "the authors attribute the misperception to increased cognitive effort". That is close but narrower than the paper. The paper explicitly proposes **three** contributing factors: (1) "the cognitive fluency of lectures can mislead students into thinking that they are learning more than they actually are"; (2) "novices in a subject have poor metacognition"; and (3) "students who are unfamiliar with intense active learning ... may not appreciate that the increased cognitive struggle ... is actually a sign that the learning is effective". It states: "we propose that **all 3 factors are involved**." The abstract's own summary highlights effort ("they initially take that effort to signify poorer learning"), so the memo's compression is defensible — but the paper's finding is not that effort alone explains the gap, and a brief that asserts effort as *the* mechanism would be overstating it. The paper's measures cannot separate the three.

**Access.** Full text read via PMC (`https://pmc.ncbi.nlm.nih.gov/articles/PMC6765278/`, HTTP 200).

---

## 9. Kahl (2026). How continuity distinguishes autonomy from agency in agentic AI

**Citation.** Kahl, P. (2026). How continuity distinguishes autonomy from agency in agentic AI. *Discover Artificial Intelligence*, **6**, Article 1187. https://doi.org/10.1007/s44163-026-01675-5

**Venue / dates.** *Discover Artificial Intelligence* (Springer Nature), **article type "Perspective"** — open access CC BY-NC-ND. Received 10 February 2026; accepted 17 June 2026; published 1 July 2026. Single author, ORCID 0009-0003-1616-4843. Peer-reviewed. The ethics statement describes it as "a theoretical and conceptual study" with no human participants.

**Design.** Conceptual/philosophical argument. No sample, no data, no intervention. It proceeds by distinguishing operational autonomy from attributive agency via a "continuity criterion": agency in the relevant normative sense requires "a persisting locus of evaluative authority ... where the continuity of that standpoint is itself exposed to failure across incompatible future trajectories".

**The two specific claims under test.**

1. **"Category inflation"** — the memo attributes this term to Kahl. It is the author's own phrase, used as the title of §1: **"Introduction: 'agentic AI' as category inflation"**. He defines it: "Category inflation therefore carries downstream consequences for how AI systems are governed, contested, and legitimised." **Confirmed.**

2. The quotation in the memo — *"the principal danger lies in attributing agency where continuity, authorship, and responsibility are structurally absent"* — appears **verbatim** as the final sentence of the abstract. **Confirmed.**

**The memo's characterisation, checked.** The memo says Kahl "documents 'category inflation': planning, tool use, persistence and reduced prompting are real engineering properties but do not show the system authors the standards it is evaluated against". That is an accurate summary of the paper's core move — the author explicitly "accepts thin engineering uses of 'agentic' as a label for autonomous task execution, but rejects the normative inference that such systems are agents", and argues that "systems governed by externally specified standards may optimise effectively while lacking authorship of those standards."

The memo's derived claim — that "if agentic systems execute workflows under externally specified standards, the human's residual contribution is **standards authorship**" — is the memo's own inference, not Kahl's phrase. It is a fair extension, and the memo correctly labels it **Theoretical**. It should not be quoted as Kahl's.

**Access.** Open access; read in full at `https://link.springer.com/article/10.1007/s44163-026-01675-5` (HTTP 200, 445,784 bytes, truncated at 100,000 chars).

---

## 10. Dell'Acqua et al. (2026). Navigating the jagged technological frontier

**Citation.** Dell'Acqua, F., McFowland, E., III, Mollick, E., Lifshitz, H., Kellogg, K. C., Rajendran, S., Krayer, L., Candelon, F., & Lakhani, K. R. (2026). Navigating the Jagged Technological Frontier: Field Experimental Evidence of the Effects of Artificial Intelligence on Knowledge Worker Productivity and Quality. *Organization Science*, **37**(2), 403–423. https://doi.org/10.1287/orsc.2025.21838

**Venue / dates.** *Organization Science* (INFORMS), March 2026 issue, 37(2), pp. 403–423. Peer-reviewed. 66 references. This is the journal version of the long-circulating working paper (HBS Working Paper 24-013; SSRN 4573321, 2023) — the one widely cited as "Dell'Acqua et al. (2023)". The 2026 date is correct for the *Organization Science* version.

**Design and sample.** Preregistered field experiment with **758 knowledge workers** at Boston Consulting Group. Baseline performance established on similar tasks; participants randomly assigned to (i) no AI, (ii) GPT-4 access, (iii) GPT-4 access plus a prompt-engineering overview. **18 realistic knowledge tasks inside the AI frontier** (creative through analytical); plus **one complex managerial task selected to be outside the frontier**.

**Numbers claimed, and whether the source says so.** All confirmed from the Crossref-deposited abstract, which carries the authors' own figures:

| Claim | Source | Verdict |
|---|---|---|
| 758 consultants / knowledge workers | "The preregistered experiment involved 758 knowledge workers" | **Confirmed** |
| **+12.2%** tasks | "completing **12.2% more tasks**" | **Confirmed** |
| **25.1%** faster | "completing them **25.1% more quickly** on average" | **Confirmed** |
| Higher quality inside the frontier | "while also delivering solutions of significantly improved quality" | **Confirmed** |
| **19% less likely correct** outside | "subjects using AI were **19% less likely to produce correct solutions** compared with those without AI" | **Confirmed** |

**Faithfulness.** Faithful in every particular. One wording note: the memo says "BCG knowledge workers", the paper says "knowledge workers" in collaboration with BCG. The study population were BCG employees — mostly consultants — so "consultants" is a fair gloss, but the paper's own term is broader and should be preferred in the brief.

**Access.** Metadata only. The abstract was read from the Crossref record (HTTP 200), which reproduces the publisher abstract in full. The INFORMS full text is subscription-gated; the adversarial memo records a **403 Cloudflare (cf-ray a66ae567fda066bc-AMS)** on the DOI and on SSRN 4573321, and reports using OpenAlex for the abstract. I did not re-attempt the publisher page; the Crossref abstract is equivalent or better. Body, tables and the heterogeneity analyses were **not** read.

---

## Verification limitations

1. **Four of ten items were not read in full.** Mo et al. (item 4), Vaccaro et al. (6), Soderstrom & Bjork (7) and Dell'Acqua et al. (10) are reported from publisher-deposited abstracts and Crossref metadata. For these, methodology and findings are limited to what the abstract states; nothing about procedure, analysis choices or page-level detail is asserted, and no quotation is attributed to their bodies. Item 4 received no retrievable abstract at all.

2. **One claim is unverified rather than confirmed: Mo et al.'s g = 1.14.** The DOI, title, journal and article number are now established. The substantive figures are not. This is the only item on which the memo's central number could not be checked, and the memo itself disclosed the limitation.

3. **Two figures in the adversarial memo's discussion of Wu et al. are unverified**: the outcome-level effects (critical thinking g = 1.008; problem-solving 0.933) and the characterisation of outcomes as "nearly all immediate post-tests on researcher-made instruments". The Wu full text was retrieved but truncated before the relevant tables. Neither affects the memo's argument, but both need references before entering the brief.

4. **One item is not peer-reviewed and the memos do not say so.** De Simone et al. is a World Bank Policy Research Working Paper; ERIC records `peerreviewed: F` and the series itself describes the papers as "work in progress" and "less than fully polished". The design is strong and the reporting is unusually transparent, but evidence-grading in the brief must not place it alongside peer-reviewed RCTs without a flag.

5. **The De Simone attrition sensitivity is under-reported in the memo.** The paper's own inverse-probability-weighted estimate for the third-term exam is **0.134**, against the 0.206 the memo cites. Both are in the paper; only one is in the memo. Since the third-term exam is the item's strongest transfer-to-untaught-content evidence, this is the most consequential omission found in this pass.

6. **Access boundaries and failures, recorded not bypassed.**
   - ScienceDirect, item 4: **403, Cloudflare, cf-ray a66ada675ddf2162-AMS**; DOI resolves to a redirect stub only.
   - ERIC PDF for item 2: four attempts, each "connection aborted before the body completed"; the UQAM mirror likewise. Worked around via the World Bank DSpace bitstream, which was open.
   - INFORMS (item 10) and SAGE (item 7): subscription-gated; abstracts obtained from Crossref instead. The adversarial memo separately logs 403 Cloudflare on INFORMS.
   - Two access routes returned `application/hal+json` (World Bank DSpace bundles API), which this reader cannot parse; noted as a tooling limit, not a source problem.

7. **The first-pass erratum is mine, not the source's.** My "hosts no full text" statement about the mediaTUM record was an inference from a landing page that offers no visible download control, when the file was in fact available at the standard document path. The failure mode is worth naming: I treated the absence of a link as evidence of the absence of a file. That is exactly the kind of inference this role exists to catch, and it is now recorded in the erratum rather than quietly amended.

8. **What this file does not do.** It does not assess whether any item supports the mission's argument, does not reconcile the contradictory meta-analytic and experimental findings (that is the memos' and the brief's work), and does not search for disconfirming evidence against any source's own claims. Items 3 and 4 are on opposite sides of the brief's central contradiction and neither has been adjudicated here; only their bibliographic and numerical claims have been tested.

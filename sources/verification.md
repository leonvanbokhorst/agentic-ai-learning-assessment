# Bibliographic verification — initial literature

**Verified:** 8 December 2026
**Scope:** The eight items listed under "Initial literature" in [`brief/README.md`](../brief/README.md).
**Purpose:** Establish identity, version, method, findings and access status. No synthesis, no assessment of the mission's argument.

## How to read this file

Each item records what was **actually read**, and distinguishes it from what was only obtained as publisher or index metadata.

- **Read (primary text)** — the article body was retrieved and read, in whole or in substantial part.
- **Metadata only** — the article body was blocked. Findings and method are reported from the publisher-deposited abstract (Crossref, DOAJ, Semantic Scholar, ERIC) and are marked as such. No page numbers, quotations or details from the body are inferred.

Access boundaries were recorded rather than bypassed. Where a publisher blocked retrieval, an open-access copy was sought from a repository or an author/institutional page; where none was found, the item is marked **metadata only**.

---

## Summary table

| # | Item | Verified? | Peer-reviewed? | Access status | Key discrepancy |
|---|---|---|---|---|---|
| 1 | Shen & Tamkin (2026), *How AI Impacts Skill Formation* | Yes — full text (v3 and v1) | **No — arXiv preprint** | Open (arXiv HTML/PDF) | Headline effect changed between versions: **17% (v1) → 15.4% (v3)**; "V3: Corrected numerical issues". Population is professional programmers, not students. |
| 2 | Bastani et al. (2025), PNAS | Yes — full text (PMC VOR) | Yes (PNAS) | Publisher page 403 (Cloudflare); read via PMC | Title in mission **omits subtitle** "Evidence from high school mathematics"; a **correction** exists (affiliation only); earlier SSRN preprint had a different title. |
| 3 | Bassner et al. (2026), *CAEAI* | Partly — publisher abstract only | Yes (Elsevier, DOAJ) | ScienceDirect **403 (Cloudflare)**; no OA body copy located | Title truncated (subtitle omitted). "Same learning" = a **null result on conceptual learning**, while performance rose sharply. |
| 4 | Fein, Fraser & Herbold (2026), ICSE-SEET | Yes — full text (author PDF) | Yes (ACM conference) | ACM DL partly gated; read CC BY author copy | It is a **course-design / experience report** (n=68, one course), not a controlled learning-outcome study. |
| 5 | Li et al. (2026), *IJETHE* | Yes — full text (Springer OA) | Yes (Springer) | Open (CC BY) | "Cognitive agency" in the mission ≠ the paper's operational construct ("cognitive allocation"); headline finding is an **evidence gap**, not an effect. |
| 6 | Bearman et al. (2024), *A&EHE* | Yes — full text (UTS OA PDF) | Yes (T&F) | Open access copy read | It is a **conceptual paper** — no data, no sample, no intervention. |
| 7 | Sadowski & Oliveira (2026), *AiE* | Partly — publisher abstract only | Yes (T&F) | Taylor & Francis **403 (Cloudflare)**; no OA body copy located | Title truncated (subtitle omitted); explicitly **exploratory single-case study**. |
| 8 | Kane (2013), *JEM* | Partly — abstract only | Yes (ERIC peer-review flag) | Wiley **403 (Cloudflare)** | Citation is exact, but it is a **measurement-theory** paper about test scores with no AI content. |

**Tally:** 7 of 8 peer-reviewed; 1 of 8 a preprint (item 1). Primary text read for 5 of 8; metadata only for 3 of 8.

---

## 1. Shen & Tamkin (2026). How AI Impacts Skill Formation

### 1.1 Citation

Shen, J. H., & Tamkin, A. (2026). *How AI Impacts Skill Formation* (arXiv:2601.20245v3 [cs.CY]). arXiv. https://doi.org/10.48550/arXiv.2601.20245

- Authors: Judy Hanwen Shen, Alex Tamkin (both Anthropic; Shen's note: "Work done as a part of the Anthropic Fellows Program").
- Subjects: cs.CY (primary); cs.AI; cs.HC.
- No journal reference, no volume, no pages, no article number.

### 1.2 Version and date

| Version | Submitted (UTC) | Notes |
|---|---|---|
| v1 | 28 Jan 2026, 04:40:43 | Original |
| v2 | 1 Feb 2026, 05:05:10 | No abstract change |
| v3 | 23 Nov 2026, 03:10:15 | Comment field: **"V3: Corrected numerical issues"** |

Licence: CC BY-NC-ND 4.0. No retraction.

**A substantive numerical correction between v1 and v3 — this is the single most important version fact about this item.** The abstract text is identical across v1 and v3, so the correction is only visible in the body:

- **v1** (Introduction, "Our Results"): "resulted in a reduction in the evaluation score by **17%** or two grade points (Cohen's d = 0.738, p = 0.010)"
- **v3** (same passage): "resulted in a reduction in the evaluation score by **15.4%** or two grade points (Cohen's d = 0.738, p = 0.010)"
- Both versions report "a **4.15 point difference** between the means of the treatment and control groups. For a 27-point quiz, this translates into a … score difference or 2 grade points."

4.15 / 27 = 15.4%. The underlying point difference and the effect size are unchanged; **v1's stated percentage was an arithmetic error**, corrected in v3. Anyone who cited "17%" from v1 is quoting a superseded figure. The abstract's headline claims ("impairs conceptual understanding, code reading, and debugging abilities, without delivering significant efficiency gains") are unaffected.

### 1.3 Methodology

- **Design:** between-subjects randomised experiment ("We use a between-subjects randomized experiment to test for the effects of using AI in the coding skill formation process"), preceded by pilot studies. Pre-registered at https://osf.io/pk6a5, with the grading rubric submitted at pre-registration.
- **Setting/sample:** online interview platform; **n = 52** in the main study, **26 treatment / 26 control**. Participants self-reported >1 year Python experience, coding at least weekly, having tried AI coding assistance at least a few times, and **no prior use of the Trio library**.
- **Task:** learning the Python **Trio** asynchronous-concurrency library. Warm-up task (no AI, no async concepts) to calibrate Python familiarity; then two Trio tasks (a per-second timer; a record-retrieval function with error handling), **maximum 35 minutes**.
- **Intervention:** treatment participants were prompted to use an in-interface AI assistant, **GPT-4o**, "prompted to be an intelligent coding assistant", with access to the participant's current code and able to produce full correct code for both tasks.
- **Outcome measures:** a 14-question, 27-point comprehension check covering 7 Trio concepts, using debugging, code-reading and conceptual items; code-writing items deliberately excluded. **All participants took the comprehension check without AI.** Five quiz versions were tested in pilots using item response theory; a grading rubric was pre-registered. A pre-registered conservative effect size of d = 0.85 is stated.
- **Process data:** screen recordings (51/52 participants uploaded) annotated for task start, AI interaction, AI query, web search, paste, code copying, error, interface error, completion, submission; qualitative coding of six AI interaction patterns.
- **Analysis:** comparison of quiz means; effect size and p-value reported; robustness with warm-up time as covariate (d = 0.725, p = 0.016). Ethics: "reviewed and approved by internal reviewers at Anthropic."

### 1.4 Key findings (authors' terms)

- "using AI assistance to complete tasks that involve this new library resulted in a reduction in the evaluation score by 15.4% or two grade points (Cohen's d = 0.738, p = 0.010)".
- "we did not find a statistically significant acceleration in completion time with AI assistance".
- "Participants who fully delegated coding tasks showed some productivity improvements, but at the cost of learning the library."
- "We identify six distinct AI interaction patterns, three of which involve cognitive engagement and preserve learning outcomes even when participants receive AI assistance."
- "the biggest difference in test scores is between the debugging questions."
- "AI-enhanced productivity is not a shortcut to competence".
- The fully-delegating subgroup "finished much faster than the control group (19.5 minutes vs 23 minutes), but this group only accounted for around 20% of the participants in the treatment group."

### 1.5 Status

**Preprint. Not peer-reviewed.** No journal publication is recorded on arXiv as of 8 December 2026.

### 1.6 Discrepancy with the mission's one-line description

The mission lists this as "*How AI Impacts Skill Formation*" — the title is exact. The discrepancies are in what the entry does not say:

1. **The mission presents eight items as "starting points" without distinguishing preprint from published work.** This is the only preprint on the list, and it is also the item whose headline number changed after first posting.
2. **The population is not students.** Participants were "professional or freelance programmers" recruited through an online interview platform, learning a library in a one-hour session. The authors flag both limitations ("Participant Realism": "there was not the same incentive to learn the library as if it were required for their actual job"; "Task Length": "Ideally, skill formation takes place over months to years"). Any inference from this study to master's-level IT education is an analogy across populations, not a finding.
3. **The intervention is a conversational assistant, not an agentic system.** The paper itself notes the task "focuses on a single task using a chat-based interface", which "should be a lower bound for cognitive offloading since agentic AI coding tools would require even less human participation".

### 1.7 Access

Open. Read in full: abstract page (v1, v3) and the v3 HTML render, plus the v1 HTML render for the version comparison. No access boundary encountered.

---

## 2. Bastani et al. (2025). Generative AI without guardrails can harm learning

### 2.1 Citation

Bastani, H., Bastani, O., Sungu, A., Ge, H., Kabakcı, Ö., & Mariman, R. (2025). Generative AI without guardrails can harm learning: Evidence from high school mathematics. *Proceedings of the National Academy of Sciences*, **122**(26), e2422633122. https://doi.org/10.1073/pnas.2422633122

### 2.2 Version and date

- Received 2024-11-03; accepted 2025-05-05; **published online 2025-06-25**; issue date 2025-07-01.
- Licence CC BY-NC-ND 4.0.
- Editors: "Edited by Emma Brunskill, Stanford University … by Editorial Board Member Mark Granovetter." PNAS Direct Submission.
- **Correction exists.** PNAS 2025-08-20, **122**(34), e2518204122, "Correction for Bastani et al., …". The correction states: "The authors note that, **due to a production error, the affiliation for Osbert Bastani appeared incorrectly**. … The online version has been corrected." **This is an affiliation correction only — it does not touch any result, number, table or interpretation.** The PMC copy of the article carries the banner "This article has been corrected."
- **Preprint lineage:** an earlier SSRN posting, DOI 10.2139/ssrn.4895486, registered 2024-07-18, subtype `preprint`, is titled **"Generative AI Can Harm Learning"** — a different title from the published version. The published title adds the guardrails clause and the "Evidence from high school mathematics" subtitle.

### 2.3 Methodology

- **Design:** pre-registered randomised controlled trial (https://aspredicted.org/4DL_Q3J), randomised at the **classroom** level. IRB: University of Pennsylvania #853745, exempt under 45 CFR 46.104 category 1.
- **Setting/sample:** "a large high school in Turkey during the Fall semester of the 2023–2024 academic year"; "four 90-min sessions for about fifty 9th, 10th, and 11th-grade classes, comprising nearly 1,000 students"; each grade's sessions covered "about 15% of the math curriculum". Main analysis sample **2,848 student-session observations**; honours-designated classrooms excluded from the main sample (they are not randomly populated).
- **Structure of each session:** (1) teacher review of a previously covered topic; (2) assisted practice period — **this is where randomisation applies**; (3) unassisted closed-book, closed-laptop exam, with each exam problem paired to a conceptually similar practice problem. Parts 1 and 3 identical across arms. Both practice and exam scores counted toward students' final grades (incentive compatibility). Answers submitted on paper in all arms.
- **Intervention (three arms):**
  - **Control** — business as usual, course books and notes, no devices.
  - **GPT Base** — GPT-4 chat interface mimicking ChatGPT, prompted to act as a tutor.
  - **GPT Tutor** — same interface, prompt with guardrails: hold back the full solution, give escalating hints; **the prompt includes the correct solution plus teacher-supplied common mistakes and feedback**, to suppress hallucination.
- **Outcome measures:** normalised grade in [0,1] on practice problems and on the unassisted exam; independently graded against a teacher-designed rubric, with graders balanced across arms and grade–session pairs; student perception survey (ordered probit); NLP clustering of student messages; GPT error-rate audit (57 practice problems × 10 queries each).
- **Analysis:** intention-to-treat OLS with session, grader, grade-level and teacher fixed effects, previous GPA covariate, standard errors clustered at classroom level; problem-level specification as robustness; heterogeneity on pre-registered moderators (prior GPA, private tutoring, self-study hours); Hirschman–Hirschman index for grade dispersion; absenteeism check.

### 2.4 Key findings (authors' terms)

- Practice performance: "**48% improvement in grades for GPT Base and 127% for GPT Tutor**". Regression coefficients 0.137 and 0.361 against a control mean of 0.284.
- Unassisted exam: "when access is subsequently taken away, students actually perform worse than those who never had access (**17% reduction in grades for GPT Base**)". Coefficient −0.054 on a control mean of 0.321. GPT Tutor coefficient −0.004, "statistically indistinguishable" from control: "this negative effect is essentially eradicated in the GPT Tutor arm, though we still do not observe a positive effect."
- "Without guardrails, students attempt to use GPT-4 as a 'crutch' during practice problem sessions, and subsequently perform worse on their own."
- Mechanism, stated in the authors' own terms: "students are simply copying answers from GPT Base". GPT Base "gives a correct answer only 51% of the time on average; it makes logical errors 42% of the time and arithmetic errors 8% of the time" — yet GPT Base's logical errors do **not** carry over to paired exam problems, which the authors read as evidence against a "misled by errors" explanation and for the crutch explanation.
- Perception: "students in the GPT Base arm performed significantly worse in the final exam, they did not perceive that they learned less or performed worse"; GPT Tutor students "perceived that they performed significantly better" despite no exam gain.
- Dispersion: both GPT arms reduced grade dispersion in practice, with "no significant treatment effect on performance in the unassisted exam" — i.e. the "skill gap" narrowing "does not persist when access to generative AI is removed".

### 2.5 Status

**Peer-reviewed** journal article (PNAS), with a published correction (non-substantive).

### 2.6 Discrepancy with the mission's one-line description

1. **The mission's title is truncated.** The published title is "Generative AI without guardrails can harm learning: **Evidence from high school mathematics**". The omitted subtitle carries the setting, and the setting is the point: this is **high-school mathematics**, in Turkey, in 2023–24, with **GPT-4**. It is not higher education and not IT.
2. The mission's entry gives no indication that a **correction** exists. It is minor, but a verification pass should record it.
3. The framing "without guardrails can harm learning" is accurate to the paper's own claim. The authors themselves scope it: "our study focuses on two generative AI tutors for a single topic (mathematics) deployed in a single high school in Turkey", deployment in "Fall 2023, when generative AI was still very new", and "we focus on short-term outcomes".

### 2.7 Access

**Access boundary encountered.** `https://doi.org/10.1073/pnas.2422633122` → `https://pnas.org/doi/10.1073/pnas.2422633122`, **HTTP 403, Cloudflare challenge, cf-ray a66ad9e1ad848e1e-AMS**. `https://www.pnas.org/doi/10.1073/pnas.2518204122` (correction) → **403, cf-ray a66adb21f8c87d58-AMS**. `https://europepmc.org/articles/PMC12403119` → **403, cf-ray a66adb8cf93ef2bb-AMS**. Not bypassed.

Full text obtained from **PMC12232635** (`https://pmc.ncbi.nlm.nih.gov/articles/PMC12232635/`, HTTP 200, version of record), and the correction text from **PMC12403119** (HTTP 200).

---

## 3. Bassner et al. (2026). Less stress, better scores, same learning

### 3.1 Citation

Bassner, P., Lenk-Ostendorf, B., Beinstingel, R., Wasner, T., & Krusche, S. (2026). Less stress, better scores, same learning: The dissociation of performance and learning in AI-supported programming education. *Computers and Education: Artificial Intelligence*, **10**, 100537. https://doi.org/10.1016/j.caeai.2025.100537

- All five authors: Technical University of Munich, Boltzmannstr. 3, 85748 Garching.
- Volume 10, article number 100537 (article-number journal; no page range).
- Note the DOI embeds "2025" while the article year is 2026 — normal for Elsevier; the citation year **2026** is correct.

### 3.2 Version and date

- Crossref: created 2025-12-24; CC BY licence start 2025-12-19; `published-print` 2026-06; issue "C" (special/continuous).
- DOAJ: year **2026**, month 06.
- mediaTUM (TUM institutional record): "Publikationsdatum: 01.06.2026".
- **Gold open access, CC BY 4.0**; journal is DOAJ-listed and fully OA. No retraction or correction recorded.

### 3.3 Methodology — **from the publisher-deposited abstract only; article body not read**

- **Design:** "A three-arm randomized controlled trial".
- **Setting/sample:** "an introductory programming (CS1) course at TUM (**N=275**)"; participants completed "a **90-minute exercise on concurrency**, implementing a parallel sum with threading".
- **Arms:** (1) **Iris**, "a scaffolded tutor providing calibrated hints while withholding full solutions"; (2) **ChatGPT**, "unrestricted assistance that can provide complete solutions"; (3) **no-AI control using traditional web resources**.
- **Outcome measures:** "Pre- and post-knowledge tests and a code comprehension task measured learning, while **auto-graded test coverage** measured performance. Validated scales captured intrinsic, germane, and extraneous cognitive load, frustration, and intrinsic motivation."
- Also examined: "students' perceptions".

### 3.4 Key findings (authors' terms, from the abstract)

- "Both AI groups achieved substantially higher exercise scores than the control group, with distinct distributions: ChatGPT users clustered at high scores, control participants at low scores, and Iris users spread across the full range."
- "Despite these performance gains, **neither AI condition produced greater pre–post knowledge gains or code-comprehension advantages**."
- "Both AI groups reported lower frustration and reduced extraneous and germane load than the control group, while intrinsic load did not differ. **Only Iris increased intrinsic motivation.**"
- "Students rated ChatGPT as easier to use and more helpful."
- "In this setting, generative AI acted primarily as a **performance aid rather than a learning enhancer**. Scaffolded, hint-first design preserved motivational benefits, whereas AI providing unrestricted solutions encouraged a '**comfort trap**' where students' preferences misaligned with pedagogical effectiveness."
- "These findings motivate scaffolded AI integration and assessment designs resilient to environments where performance no longer reliably tracks understanding."

A TUM Center for Educational Technologies summary (dated 30 January 2026) independently reports the same three-arm design, N=275, and the same substantive result, describing the mechanism as: "the feeling of smoother progress by having immediate access to solutions only hides weaker engagement with core concepts and less learning."

### 3.5 Status

**Peer-reviewed** journal article (Elsevier; DOAJ-indexed; gold OA).

### 3.6 Discrepancy with the mission's one-line description

1. **Title truncated.** Published title adds ": The dissociation of performance and learning in AI-supported programming education". The subtitle names the actual thesis — a *dissociation* — which the short form "Less stress, better scores, same learning" flattens into a memorable triplet.
2. **"Same learning" is a null result, not an equivalence finding.** The abstract reports *no* pre–post knowledge gain and *no* code-comprehension advantage for either AI arm. A reader of the one-line title alone could take "same learning" as evidence of preserved learning; the authors' own conclusion is that GenAI "acted primarily as a performance aid rather than a learning enhancer". Equivalence is not established (no equivalence test is reported in the abstract).
3. **Scope:** one CS1 course at one university, one 90-minute concurrency exercise, self-selected course enrolment. The intervention is a conversational assistant (ChatGPT) and a scaffolded hint tutor — **not** an agentic system.

### 3.7 Access

**Access boundary encountered, article body not obtained.**

- `https://doi.org/10.1016/j.caeai.2025.100537` → `https://linkinghub.elsevier.com/retrieve/pii/S2666920X25001778` (HTTP 200, but the body is a redirect stub: 2,739 bytes, extracted text "Redirecting").
- `https://www.sciencedirect.com/science/article/pii/S2666920X25001778` → **HTTP 403, Cloudflare challenge, cf-ray a66ada675ddf2162-AMS**. Not bypassed.
- The TUM repository record `https://mediatum.ub.tum.de/1860410` (HTTP 200) is a **metadata-only** record; it hosts no full text and points to the DOI.
- Findings above are therefore from the **DOAJ publisher-deposited abstract** (`https://doaj.org/api/search/articles/doi:10.1016/j.caeai.2025.100537`, HTTP 200) plus the TUM institutional summary. Both are clearly secondary to the article body. **No quotations from the article body, and no page/article-section references, should be attributed to this item on the basis of this file.**

---

## 4. Fein, Fraser & Herbold (2026). AI-Driven Software Development

### 4.1 Citation

Fein, B., Fraser, G., & Herbold, S. (2026). AI-Driven Software Development: A New Course Concept and Assessment Model for the Era of Large Language Models. In *Proceedings of the 2026 IEEE/ACM 48th International Conference on Software Engineering (ICSE-SEET '26)*, April 12–18, 2026, Rio de Janeiro, Brazil (pp. 386–396). ACM. https://doi.org/10.1145/3786580.3786962

- All three authors: University of Passau, Germany.
- 11 pages; ACM ISBN 979-8-4007-2423-7/2026/04; licence CC BY 4.0.
- Funding: DFG project FR 2955/5-1 ("Types4Strings").

### 4.2 Version and date

- Crossref `published-print` 2026-04-12 (proceedings date); `published-online` 2026-07-13; publication-history assertion "Published 2026-07-13".
- Open access CC BY 4.0 (ACM). No preprint version, correction or retraction identified.

### 4.3 Methodology

- **Design:** course design + first implementation, reported as an experience/case account with mixed survey and artefact data. Not a controlled study.
- **Setting/sample:** University of Passau, **summer semester 2025**, **68 students**, described by the authors as "at master's level". The course was run in two parallel instances because of demand.
- **Course structure:** Phase 1 — six interactive 90-minute lectures, each pairing a software-development phase (requirements engineering, prototyping, coding, unit and integration testing, system testing, quality process/CI) with a class of AI tool (web chat, IDE plugins, agentic CLI tools such as aider, API access to self-hosted models via a local Ollama instance). Each lecture first establishes the non-AI method, then demonstrates the AI-supported approach including failure modes. Weekly assignment: a Todo-notes app (JVM server + database + browser UI). Phase 2 — students independently build a larger system over two iterations, with **requirements changed halfway** to force maintenance/evolution work.
- **Assessment model (the paper's core contribution):** grade combines (a) final code, (b) **the development process as exposed by issue management and version control**, and (c) a **written reflective report** in which students justify design choices, describe which AI tools they used, and reflect on where those tools helped and where they did not.
- **Data:** end-of-course survey (Likert, 1–5); grading records; Git/GitHub artefacts (commits, pull requests, review comments); static-analysis warnings; thematic analysis of student reports.

### 4.4 Key findings (authors' terms)

- "In our first implementation of this course with 68 students they not only successfully built non-trivial software systems with ai support—our grading scheme also reveals deeper reflections on when and how to effectively use ai tools".
- Unit testing: high perceived output quality ("60.0%"), but "the students less frequently learned new methods they can now apply even without ai support (45.0%)"; "the slight majority (32 of 63 students) did not reach a coverage goal of at least 80% for both components", while "22 students managed to cover the required 90% of the code to achieve a full score".
- System testing was "clearly the most difficult part": "More than half of the students (54.0%) opted to not implement such tests at all"; only "12 students implemented a full end-to-end test suite". 70.0% still said AI support helped, but "Only 37.5% stated that using the ai increased the quality."
- Code review: "Of the 1 286 pull requests made from all students, 1 193 had no comments"; AI tools "clearly perceived the least helpful" for reviewing.
- Failure modes students documented: LLMs generating plausible-but-broken test skeletons, wrong UI element identifiers, deprecated APIs (e.g. pre-2022 Spring Boot security config), version-incompatible imports, and **rewrite-loops** where the agent repeatedly deleted and re-added similar attempts.
- Institutional constraint: rapid tool churn — "between the Tuesday and Friday sessions of the lecture, a new update was released with exactly this missing feature" — which is why the course teaches transferable concepts rather than specific tools.

### 4.5 Status

**Peer-reviewed** conference paper (ICSE-SEET '26, ACM).

### 4.6 Discrepancy with the mission's one-line description

The mission's title is **exact**. The discrepancy is categorical rather than textual: the entry reads like a study of an assessment model's effects, whereas it is a **course-design paper reporting one implementation** (n=68, one institution, one semester, no control group, no pre/post learning measure). Its evidence for "the grading scheme reveals deeper reflections" is thematic analysis of student reports and survey descriptives — the authors do not claim an effect on learning. Treating this item as evidence that process-and-reflection-based assessment *works* would overread it; its defensible contribution is a concrete, fully specified assessment design plus documented implementation problems.

### 4.7 Access

ACM Digital Library page was not retrievable as an open full text (search results annotate it "Several features on this page require Premium Access"); the DOI-resolved Crossref record and the CC BY **author-hosted PDF at the University of Passau** were used: `https://staff.fim.uni-passau.de/~fein/publications/2026_icse-seet_ai-driven-software-development.pdf` (HTTP 200, `application/pdf`, pdftotext extraction, 727,511 bytes). The PDF carries the ACM reference-format block and copyright line, i.e. it is the published version.

---

## 5. Li et al. (2026). Beyond the tool

### 5.1 Citation

Li, C., Abdul Hanid, M. F., & Zhang, M. (2026). Beyond the tool: a systematic realist synthesis of cognitive agency in human-GenAI interaction in higher education. *International Journal of Educational Technology in Higher Education*, **23**, Article 64. https://doi.org/10.1186/s41239-026-00644-3

- Affiliations: Universiti Teknologi Malaysia (Li, Abdul Hanid); Shanghai Municipal Institute for Lifelong Education, East China Normal University (Zhang).
- Article type labelled "**Review**" on the publisher page.

### 5.2 Version and date

- Received 2026-04-02; accepted 2026-11-12; **first online 2026-11-18**; "Version of record: 18 November 2026".
- Volume 23, article number 64 (2026); continuous publication.
- CC BY 4.0; open access. No correction or retraction.
- Note: at the verification date (8 December 2026) this item had been in the public record for **20 days**.

### 5.3 Methodology

- **Design:** systematic review using **realist synthesis**; CIMO heuristic (Context–Intervention–Mechanism–Outcome); reported under **PRISMA 2020** within a configurative synthesis logic.
- **Search:** Scopus and Web of Science Core Collection; January 2021 – December 2025; **last run 26 January 2026** (289 records: Scopus 175, WoS 114). A Boolean NOT clause excluded medical/clinical/healthcare/nursing/engineering terms.
- **Selection:** deduplication removed 82; temporal check removed 21 (186 remaining); title/abstract screening by two authors independently (94.1% agreement, κ = 0.81); 41 excluded (population/context 10, teacher-facing 16, non-learning 8, ineligible publication type 7); 145 sought, 11 unavailable, 134 full-text assessed; 41 excluded; **93 included**.
- **Quality appraisal:** Mixed Methods Appraisal Tool (MMAT), two independent appraisers (89.2% criterion-level agreement, κ = 0.76), three disagreements to an independent third reviewer. **All 93 retained** (no summary-score threshold). Sensitivity: restricting to the 73 studies scoring 4–5 "changed each main proportion by at most 5.6% points".
- **Program theory:** an *a priori* theory crossing **type of work offloaded** (extraneous vs germane, from cognitive load theory) with **processing of AI output** (heuristic acceptance vs analytical scrutiny, from dual-process theory) — the "Cognitive Allocation Matrix".
- **Coding:** 15 constructs in four modules; **manifest coding** (reported evidence only) as primary analysis, **latent coding** (design-based inference) as sensitivity analysis. Two coding rounds with a third coder; final κ: 0.76 manifest offloading type, 0.81 manifest processing, 0.81 quadrant assignment, 0.62 final pathway.
- **Comparator sensitivity audit:** 24 studies had AI-independent learning measures; applying a stricter "no-GenAI comparison or pre-test" requirement retained 22 (14 positive, 6 null/mixed, 2 negative); excluding two borderline studies "changes no manifest or latent pathway assignment".
- **Self-audit of the search strategy (unusual and worth noting):** the authors re-ran both searches **without** the exclusion clause on 2026-10-17, retrieving 124 further records (92 after deduplication), 82 absent from the original set; they report that the clause "also removed learner-level studies, chiefly in computing and engineering courses", and that those 82 records "were not assessed at full text".

### 5.4 Key findings (authors' terms)

- "Of the 93 studies, **49 reported no learner behavior toward AI output, 69 reported no learning measure independent of AI assistance**, and four reported processing evidence together with such a measure."
- "Under manifest coding, 21 studies were located on both axes; all four configurations occurred, two in a single study each, and the nine Cognitive Extension studies reported peripheral uses with analytical scrutiny."
- "Group differences or part-sample outcomes were documented in 30 studies; one further study reported stage differences, but **no learner-, task-, or assessment-level moderator showed an interpretable corpus-level association with substitution**."
- "This evidence profile identifies the process and AI-independent learning measures needed to distinguish cognitive extension from cognitive substitution."
- "The review restates the Heterogeneous Pathways of Distributed Agency (HPDA) Model as seven testable propositions and specifies the process-tracing and AI-independent outcome designs needed to test them."
- Pathway proportions under manifest coding (from the MMAT sensitivity passage): single-configuration assignment 22.6%, Path A (Cognitive Substitution) 17.8%, Path B (Cognitive Extension) 56.2% (versus 20.5 / 17.8 / 56.2 across all 93).

### 5.5 Status

**Peer-reviewed** journal article (Springer, open access), review type.

### 5.6 Discrepancy with the mission's one-line description

The mission's title is **exact**. Three substantive points of mismatch in the framing:

1. **"Cognitive agency" is not the paper's operational construct.** The review operationalises **cognitive allocation** — "the distribution of cognitive work between learner and GenAI within the learner–AI system" — as offloading type × processing type. "Psychological agency" is reserved for downstream self-regulatory and motivational outcomes. A reader who takes the title at face value will expect a synthesis of agency-as-self-direction and instead get an audit of where cognitive work physically went.
2. **The headline result is a gap, not an effect.** The most quotable findings are about what the literature *fails to measure* (69 of 93 studies had no AI-independent learning measure). This is a methodological finding about the field, and is not evidence either for or against AI harming learning. It is easy to misread as substantive evidence in either direction.
3. **The corpus is deliberately restricted** — mechanism-oriented search terms, peer-reviewed English-language work 2021–2025, with a NOT clause that removed much computing and engineering education (the authors disclose 82 further records retrieved without the clause were not assessed at full text). For a mission centred on **IT** education, this is a material scope limit that the title conceals.

### 5.7 Access

Open access. Read in full via Springer Nature Link (`https://link.springer.com/article/10.1186/s41239-026-00644-3`, HTTP 200, 556,599 bytes, html-to-text). No access boundary.

---

## 6. Bearman et al. (2024). Developing evaluative judgement for a time of generative artificial intelligence

### 6.1 Citation

Bearman, M., Tai, J., Dawson, P., Boud, D., & Ajjawi, R. (2024). Developing evaluative judgement for a time of generative artificial intelligence. *Assessment & Evaluation in Higher Education*, **49**(6), 893–905. https://doi.org/10.1080/02602938.2024.2335321

- CRADLE, Deakin University (all five); Boud also UTS and Middlesex University.

### 6.2 Version and date

- **Published online 2024-04-10**; print issue 2024-08-17; 49(6), 893–905.
- Open access under **CC BY-NC-ND 4.0** ("© 2024 The Author(s). Published by Informa UK Limited"). The repository copy states the terms "allow the posting of the Accepted Manuscript in a repository by the author(s) or with their consent"; the PDF retrieved is the publisher-formatted published version.
- No correction or retraction.

### 6.3 Methodology

**None in the empirical sense.** The article self-describes: "In this conceptual paper, we describe the intersection between evaluative judgement and generative AI with a view to articulating how assessment practices can help students learn to work productively with generative AI." No sample, no setting, no intervention, no outcome measures, no analysis. It draws on secondary survey figures (e.g. BestColleges surveys of US college students, a HEPI survey of UK students) as context, but generates no data.

Its argumentative structure is three "points of intersection":
1. developing evaluative judgement **of generative AI outputs**;
2. developing evaluative judgement **of generative AI processes** (including prompt quality and when *not* to use the tool, on ethical grounds);
3. **generative AI assessment of student evaluative judgements**.

Table 1 (spanning several pages) maps existing assessment pedagogies — self-assessment, peer assessment, feedback, rubrics, exemplars — onto these three foci.

### 6.4 Key findings (authors' terms)

- "There is an urgent need to develop students' evaluative judgement – the capability to judge the quality of work of self and others – in recognition of this new reality."
- "The relationship between evaluative judgement and generative AI is more than just the application of human judgement to machine outputs."
- "We have a collective responsibility, as educators and learners, to ensure that humans do not relinquish their roles as arbiters of quality."
- "AI has widened the gap between our capability to produce work, and our capability to evaluate the quality of that work. It is easier than ever to produce something that has the superficial appearance of quality—but knowing if it is good enough for any given purpose requires expertise."
- "We propose three foci" (as above); "These approaches circumvent and interrupt students' uncritical usage of generative AI."
- Caution the authors themselves raise: "we should not assume that because the act of using generative AI exercises evaluative judgement, students are developing good evaluative judgement."

### 6.5 Status

**Peer-reviewed** journal article (Taylor & Francis).

### 6.6 Discrepancy with the mission's one-line description

The mission's title is **exact**. The mismatch is one of evidentiary kind: it sits in a list that a reader will naturally take as an evidence base, but it contains **no evidence about learning, assessment or AI use** — it is a normative/conceptual proposal. Its claim is about what assessment *should* cultivate, defended by argument, not by data. It is entirely legitimate as a theoretical anchor; it is not a source for any empirical proposition, and its citation counts (365 per Crossref) reflect influence, not evidential weight.

A second, smaller point: the paper's unit is the **individual learner's judgement capability**, and it does not address agentic systems that produce their own process documentation — a gap relative to the mission's stated interest in autonomous agents.

### 6.7 Access

Open access copy read: `https://opus.lib.uts.edu.au/bitstream/10453/179196/2/Developing%20evaluative%20judgement%20for%20a%20time%20of%20generative%20artificial%20intelligence.pdf` (HTTP 200, `application/pdf`, 1,533,317 bytes, pdftotext). This is the publisher PDF with the T&F cover sheet. The `tandfonline.com` DOI page was not used.

---

## 7. Sadowski & Oliveira (2026). Protecting assessment validity in AI-augmented higher education

### 7.1 Citation

Sadowski, B. M., & Oliveira, M. (2026). Protecting assessment validity in AI-augmented higher education: a governance framework for responsible integration. *Assessment in Education: Principles, Policy & Practice*, **33**(6), 638–652. https://doi.org/10.1080/0969594X.2026.2736625

- Both authors: Eindhoven University of Technology, The Netherlands. (The TU/e research portal lists Oliveira under a "**Former** affiliation: Postdoc, Human Technology Interaction".)

### 7.2 Version and date

- Received 2026-02-18; accepted 2026-09-15; **published online 2026-09-23**; print issue 2026-11-02; 33(6), 638–652.
- CC BY 4.0 (Crossref licence record and Semantic Scholar `openAccessPdf.license = CCBY`).
- No correction or retraction recorded.

### 7.3 Methodology — **from the publisher-deposited abstract only; article body not read**

- **Design:** "A qualitative single-case study of a departmental Task Force (October 2024–April 2025)".
- **Two pilots compared:**
  1. "unscaffolded retrieval-augmented chatbot access (**n = 35 of 116 enrolled**)";
  2. "process-focused assessment using the **DRIVE framework** (**n = 70 students; 1,450 prompts**)".
- **Data:** "Chatlogs, student surveys (**n = 19**), instructor evaluations, and governance documents were analysed using a **unified validity framework**".
- **Normative framing:** "aligned with the **EU AI Act** and the European Commission's Ethics Guidelines for Trustworthy AI".

### 7.4 Key findings (authors' terms, from the abstract)

- "An **efficiency paradox** emerged: unscaffolded access produced high satisfaction but no exam-performance difference (**d = 0.08**), whereas DRIVE interaction-quality scores correlated with essay scores (**r = 0.54**), separating collaborative partnership from passive delegation."
- "Validity protection requires ethical review of pilots, process visibility, validated rubrics, faculty development, and equity-impact analysis."
- "**Findings are exploratory.**"
- Opening premise: "Generative AI makes student outputs ambiguous indicators of learning."

### 7.5 Status

**Peer-reviewed** journal article (Taylor & Francis; Crossref records a peer-review statement assertion).

### 7.6 Discrepancy with the mission's one-line description

1. **Title truncated.** Published title adds ": a governance framework for responsible integration". The mission's short form names the problem ("protecting assessment validity"); the subtitle names the deliverable (a governance framework).
2. **The paper is exploratory and single-case**, and says so. The quantitative figures in the abstract (d = 0.08; r = 0.54) come from small, non-randomised pilots (n = 35 of 116; n = 70; survey n = 19) within one department's task force over seven months. They are descriptive indicators, not effect estimates, and the mission's list gives no signal that this is the weakest-evidenced of the three empirical items.
3. The framework is oriented to **European regulatory context** (EU AI Act, EC Ethics Guidelines) — directly relevant to a European master's programme, but a scope fact the title does not carry.

### 7.7 Access

**Access boundary encountered, article body not obtained.**

- `https://www.tandfonline.com/doi/full/10.1080/0969594X.2026.2736625` → **HTTP 403, Cloudflare challenge, cf-ray a66adb7c6b716613-AMS**. Not bypassed.
- `https://research.tue.nl/en/publications/?search=Protecting+assessment+validity+in+AI-augmented+higher+education` → **HTTP 403, Cloudflare challenge, cf-ray a66adf5b18edbdf3-AMS**.
- Semantic Scholar reports an OA PDF at `tandfonline.com/doi/pdf/…?needAccess=true` (status HYBRID, licence CCBY) — i.e. the same blocked host.
- Findings are from the **publisher-deposited abstract** retrieved via the Semantic Scholar Graph API (HTTP 200). **No body quotations, page numbers or section references should be attributed to this item from this file.**

---

## 8. Kane (2013). Validating the Interpretations and Uses of Test Scores

### 8.1 Citation

Kane, M. T. (2013). Validating the Interpretations and Uses of Test Scores. *Journal of Educational Measurement*, **50**(1), 1–73. https://doi.org/10.1111/jedm.12000

- Author affiliation: Educational Testing Service.
- 73 pages; 172 references (Crossref); cited 1,850 times per Crossref.
- Title as cited in the mission is **exact**, including the plural "Interpretations and Uses".

### 8.2 Version and date

- Published online 2013-03-14; print March 2013, 50(1). Crossref licence note: "vor", delay 13 days.
- No correction or retraction recorded.

### 8.3 Methodology — **from the abstract only; article body not read**

Conceptual and methodological, not empirical: no sample, no data collection, no intervention. ERIC classifies the publication type as "**Reports - Evaluative**" and flags it peer-reviewed. The abstract describes the paper as "outlining the argument-based approach to validation" and states that it "makes eight general points".

The argument as the abstract states it: "the claims based on the test scores be outlined as an argument that specifies the inferences and supporting assumptions needed to get from test responses to score-based interpretations and uses. Validation then can be thought of as an evaluation of the coherence and completeness of this interpretation/use argument and of the plausibility of its inferences and assumptions."

*(The specific named inferences of Kane's framework are not described in the abstract and are therefore not reported here — I did not read the body.)*

### 8.4 Key findings (authors' terms — the eight points, abridged from the abstract)

1. "it is the proposed score interpretations and uses that are validated and not the test or the test scores."
2. "the validity of a proposed interpretation or use depends on how well the evidence supports the claims being made."
3. "more-ambitious claims require more support than less-ambitious claims."
4. "more-ambitious claims (e.g., construct interpretations) tend to be more useful than less-ambitious claims, but they are also harder to validate."
5. "interpretations and uses can change over time in response to new needs and new understandings leading to changes in the evidence needed for validation."
6. "the evaluation of score uses requires an evaluation of the consequences of the proposed uses; negative consequences can render a score use unacceptable."
7. "the rejection of a score use does not necessarily invalidate a prior, underlying score interpretation."
8. "the validation of the score interpretation on which a score use is based does not validate the score use."

### 8.5 Status

**Peer-reviewed.** ERIC record EJ996447 carries `"peerreviewed": "T"`; publication types "Journal Articles", "Reports - Evaluative".

### 8.6 Discrepancy with the mission's one-line description

The citation is **exactly right** — the only item on the list for which no bibliographic correction of any kind is needed. The mismatch is in use, not in fact:

1. **This is a measurement-theory paper about test scores.** It predates generative AI by a decade and says nothing about AI, artefacts, or process evidence. Whatever work it does for the mission is **transferred**, not reported. That transfer is defensible (points 1, 6, 7 and 8 read naturally against AI-augmented assessment), but it is an argument the mission must make explicitly rather than a finding it can cite.
2. **Its object — "test scores" — is narrower than the mission's object.** The mission asks about attributing competence from artefacts, process documentation, reflective accounts and quality evaluations. Kane's framework is built for responses → scores → interpretations → uses. Mapping portfolio or process evidence onto that chain is nontrivial, and the paper does not do it.
3. Its presence on a list of otherwise recent AI-education work is best read as **the theoretical spine** of the list, not as one of its empirical items.

### 8.7 Access

**Access boundary encountered, article body not obtained.**

- `https://onlinelibrary.wiley.com/doi/10.1111/jedm.12000` → **HTTP 403, Cloudflare challenge, cf-ray a66adf0af9fe7a4b-AMS**. Not bypassed.
- `https://eric.ed.gov/?id=EJ996447` → connection reset (ECONNRESET); the ERIC REST API (`https://api.ies.ed.gov/eric/?search=id:EJ996447`) returned HTTP 200 and supplied the abstract and peer-review flag.
- Semantic Scholar Graph API reports `openAccessPdf.status = "CLOSED"` and notes the abstract was "elided by the publisher".
- Abstract text was obtained twice and identically: from the Crossref record (publisher-deposited, HTTP 200) and from ERIC (HTTP 200). **No body quotations or page references should be attributed to this item from this file.**

---

## Verification limitations

1. **Three of eight items were not read in full.** Items 3 (Bassner et al.), 7 (Sadowski & Oliveira) and 8 (Kane) are reported from publisher-deposited abstracts (DOAJ, Semantic Scholar, Crossref) and, for item 8, an ERIC record. For these three, *methodology* and *findings* are limited to what the abstract states. Nothing about sample composition, procedure, analysis choices, limitations sections, or page-level detail is reported for them, and no quotation in this file is attributed to their bodies. Where a claim in the mission's brief depends on detail from those bodies — for example the exact instrument used by Bassner et al., or the named inferences in Kane's framework — that detail is **unverified** here and must be checked against the full text before use.

2. **Access boundaries were recorded, not circumvented.** Cloudflare challenges returned HTTP 403 at `pnas.org`, `sciencedirect.com`, `tandfonline.com`, `onlinelibrary.wiley.com`, `europepmc.org` and `research.tue.nl/publications`. Ray IDs are recorded per item. These are access boundaries; a verified agent could in principle be allow-listed by the site owners. No challenge was solved, replayed or bypassed, and no paywall was worked around by other means.

3. **Publisher-deposited abstracts are author-written but not independently checked.** An abstract can overstate, omit, or drift from the body. Where an abstract figure is quoted in this file, it is quoted as the authors' claim, not as a verified result.

4. **Two items rely on repository or institutional copies rather than the DOI landing page.** Item 4 was read from the author-hosted CC BY PDF at the University of Passau; item 6 from the UTS institutional repository. Both carry publisher typesetting and appear to be the versions of record, but I did not byte-compare them against the ACM/T&F files.

5. **Version history was only fully traceable for items 1 and 2.** Item 1 has three arXiv versions with a documented numerical correction, and both v1 and v3 were read. Item 2 has a published correction (affiliation only) and a differently-titled SSRN preprint. For items 3–8 no version history beyond the published record was found; absence of a correction in Crossref/DOI metadata is evidence of absence only as far as those registries are complete.

6. **One "peer-reviewed" judgement rests on a single third-party flag.** Item 8's peer-review status is taken from ERIC's `peerreviewed` field; the Wiley record itself was unreachable. This is weak but not empty evidence.

7. **Freshness.** Item 5 entered the public record on 18 November 2026, twenty days before this verification, and item 7 on 23 September 2026. Neither has had time to attract published commentary, replication attempts or correction. Claims resting on them should be treated as provisional for reasons of recency, independent of their quality.

8. **What this file does not do.** It does not assess whether any item supports the mission's research direction, does not rank or select items, does not check citation accuracy in any downstream draft, and does not search for contradictory evidence beyond what each source reports about itself. Items 2 and 3 are the two that speak most directly to each other (both find performance gains without learning gains, in different populations and with different tool designs); whether they corroborate or merely rhyme is an interpretive question outside this file's remit.

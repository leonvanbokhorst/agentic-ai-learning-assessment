# Errata and revision record — synthesis and change log

This file records corrections made after `observer/review-01.md`. It preserves the reviewed version of `synthesis.md` (sha256 `7b4145f7…`) as the object of review and states what was wrong, so the record does not silently improve itself.

## E1. The Bassner "provenance correction" was false (Observer finding 1)

`synthesis.md` §3 stated that the Bassner et al. full text was unreproducible and that every Bassner figure was therefore abstract-level. That is wrong. The published PDF is served at `https://mediatum.ub.tum.de/doc/1860410/document.pdf` (HTTP 200, application/pdf, 2,388,772 bytes), and the four figures used — 71.84/57.50/29.85, η²g=.179, code-comprehension p=.136, pre–post gains 0.83/0.71/0.85 with time×group p=.773 — were confirmed verbatim against it. The first verification pass inferred "no full text" from a landing page with no visible download link; `sources/verification-2.md` records the erratum. The Researcher's provenance claim was vindicated, not refuted.

`change-log.md` §12 repeats the error; the corrected record is: Bassner et al. is full-text read, the analysed sample is 275 of 452 (177 excluded, 39.2%, 60.8% retention), and the direction of the resulting bias is not determinable from the paper.

## E2. The base-rate adjudication is withdrawn (Observer finding 2)

The claim that pooled effects of g = 0.67–1.14 are "implausible" against a 0.10 SD benchmark, and that this adjudicates the meta-analysis-versus-RCT contradiction, is withdrawn. The benchmark is drawn from a different instrument class and population; applied consistently it would also discredit the anchor studies, including Shen and Tamkin's d = 0.738, which is larger than the pooled estimate it was used to reject. Magnitude alone cannot rank these literatures. The defensible claim is the weaker one: the pooled effects aggregate tool-present measures across heterogeneous instruments, and only design features — tool-absent outcome, delay, transfer, attrition — can rank the studies. Mo et al.'s g = 1.14 was reported second-hand and could not be verified; it is cited as the authors' claim.

## E3. "Assistance does not produce capability" is withdrawn (Observer finding 3)

The sentence was refuted by its own supporting studies: Kestin, De Simone and three of Shen and Tamkin's patterns are cases in which assistance produced AI-independent gains. The corrected statement is: assistance does not *reliably* produce capability; one deployment pattern depresses a narrow unassisted outcome; and a well-scaffolded tutor can raise performance without a detectable learning increment over conventional resources.

## E4. Scope corrections

- De Simone's third-term estimate is 0.134 SD (SE 0.059) after the paper's own IPW correction, not 0.206; the paper is not peer-reviewed.
- Kestin bundles modality, setting and pacing; its 60-minute comparator is assumed, not measured; the regression estimate is 0.63, with quantiles up to 1.3 SD.
- Bassner's p = .773 and p = .136 are null results ("no detected effect"), not equivalence results.
- Bergh's ownership result (45 versus 81 per cent self-attributed code) and the 48-hour no-widening result belong in the attribution argument.
- The threshold-versus-continuum dispute has two parts: a variance-share question (measurable, unmeasured) and a domain-relevance question (not measurable by the same study).

The final brief (`brief/research-brief.md`) incorporates these corrections. The synthesis and change log are retained as the reviewed record; where they conflict with this file, this file and the brief govern.

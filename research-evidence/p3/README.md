# Proposition 3 — Integrated Privacy-Aware and Explainable Framework

**Doctoral thesis:** Behaviour-Driven Detection and Investigation of Credential Misuse in Multi-Cloud Environments  
**Research artefact:** Cloud Forensics Intelligence Platform (CFIP)  
**Evidence package:** December 2026  
**Historical P3 evidence cut-off:** 12 December 2026  
**Supplementary evidence reviewed:** 14 December 2026

[Return to the research evidence index](../README.md) · [Main CFIP repository](../../README.md)

## 1. Purpose and scope

This directory provides supplementary research evidence associated with Proposition 3, covering integrated investigative intelligence, privacy-aware governance, explainability, human investigative authority and continuing decision validity. The documents support the interpretation of the research findings within the evaluation conditions and methodological boundaries described in the doctoral thesis.

## 2. Proposition 3 evidence index

| Evidence document | Research focus |
|---|---|
| [Historical Requirement Matrix — PROP03D](./P3_Historical_Requirement_Matrix_PROP03D.md) | Historical record of the 39 evaluated requirements, preserving the supplied requirement-level evidence. |
| [Integrated Architecture and Decision Validity Framework (DVF)](./P3_Integrated_Architecture_and_DVF.md) | Integrated architecture and continuing decision validity. |
| [Consolidated Local SLM and Local RAG Follow-up — 13–14 December 2026](./SLM_Followup_2026-12-14.md) | Supplementary implementation verification, native replays, verifier corrections, Local RAG and workload assessment. |
| [External GPT-5.5 Assessment and Citation Audit](./External_AI_and_Citation_Audit.md) | External AI assessment and citation-related evidence. |
| [Local RAG and Forecasting](./Local_RAG_and_Forecasting.md) | Retrieval-augmented generation and forecasting evidence. |

## 3. Consolidated supplementary evaluation — 13–14 December 2026

The follow-up extends the evidence for bounded theoretical and architectural feasibility without changing the historical PROP-03D assessment. The configured local model was `mistralai/Mistral-7B-Instruct-v0.2`, with GGUF Q4_K_M identified in the retained lineage. The findings below are based on synthetic fixtures, authored reference checks and regression runs, rather than independent analyst adjudication.

### 3.1 Implementation and evidence-governed assistance

| Capability | Retained supplementary evidence |
|---|---|
| Routing and response provenance | Explicit counts and eligible field-copy requests can use deterministic processing; interpretive questions reach Mistral. Grounded comparisons require a substantive model-authored conclusion with evidence citations. Model-authored content, deterministic output and application-verified information gaps are distinguished. |
| Context and counterevidence | Token preflight reserves answer space and protects priority records. Evidence IDs and omissions are recorded. Comparisons are withheld for analyst review when identified priority evidence cannot be included; cited conflicting outcomes are checked when the records reach the model. |
| Claim verification and uncertainty | Supported wording variants and record-specific missing fields are checked against cited records. Correct partial observations can be retained alongside verified gaps; absent requested fields can support abstention. Omitted recorded values remain incomplete. |
| Local model reuse | Authorised sequential requests can reuse the resident model within a backend process; loading, generation and queue timings are measured separately where instrumented. |
| Local RAG | The configured local SLM generates answers over retrieved passages; cited quotes are checked and source file and snapshot recorded, with line ranges for indexes rebuilt with the current chunk layout. |

### 3.2 Native development replay

| Synthetic request | Observed outcome | Request time |
|---|---|---:|
| Scoped record count | Deterministic count of 10 matching `ReadRecord` entries among 11 eligible records before shortlisting. | 12 ms |
| Three-record comparison, cold | Accepted Mistral conclusion that outcomes differed, citing all three records. | 185.6 s |
| Conflicting records, resident | Accepted Mistral conclusion that outcomes differed, citing both records. | 75.1 s |
| Missing host and authorisation | Model abstention; both information gaps verified. | 46.2 s |
| Withdrawn record | Record excluded and answer withheld before inference. | 3 ms |

Native prompt token counts matched preflight counts of 384 and 416 for the two comparisons, with 224 answer tokens reserved for each. The second comparison reused the loaded model.

### 3.3 Supplementary replay and partial-answer correction

The supplementary run comprised four new synthetic scenarios and one exact request repeat. Two executions of the same partial-answer scenario initially produced the correct operation and identified the missing host but were rejected by the verifier because of missing-value wording.

| Condition | Initial outcome and time | Subsequent disposition |
|---|---|---|
| Cold partial answer | False refusal; 121.0 s | Live recheck accepted the recorded operation and verified host gap; 85.7 s. |
| Conflicting recorded outcomes | Accepted model-authored comparison citing both records; 117.7 s | Initial run only. |
| Priority evidence exceeds shortlist limit | Withheld before inference and flagged for analyst review; 5 ms | Initial run only. |
| Resident partial answer (exact repeat) | False refusal; 47.9 s | Live recheck accepted the recorded operation and verified host gap; 18.5 s. |
| Missing host and authorisation | Abstention with both gaps verified; 23.9 s | Initial run only. |

The initial false refusals were two of three answerable request executions, both arising from one repeated scenario. The corrected verifier accepted both saved partial-answer generations offline and both subsequent live rechecks. The two live rechecks met illustrative targets of 120 seconds cold and 30 seconds resident; they do not establish general latency performance. In particular, the 117.7-second resident comparison exceeded the illustrative resident target.

### 3.4 Grounded investigative accuracy and workload pilot

A separate three-request live pilot exposed two additional verifier defects: punctuation after recorded outcomes and a `Field:` prefix on valid missing-field labels. The live pilot passed one of three reference checks, with one false refusal among two answerable requests. After correction, all three saved outputs passed offline verification: the partial answer and comparison were accepted, and the abstention was verified. These offline rechecks isolate verifier changes and are not three new live model successes. Negative regression cases also checked an incorrect outcome and a gap label for a field that actually exists.

The pilot used a 2,048-token context, 128-token batch, four CPU threads and 192-token answer budget. A cold request was followed by two concurrent requests within one backend process.

| Request | Model state | Total service time | Inference queue | Model load | Generation |
|---|---|---:|---:|---:|---:|
| Recorded operation and missing host | Cold | 146.8 s | 0.0 s | 34.5 s | 109.4 s |
| Conflicting recorded outcomes | Resident, concurrent | 104.0 s | 0.0 s | 0.0 s | 103.9 s |
| Missing host and authorisation | Resident, concurrent | 151.1 s | 104.0 s | 0.0 s | 45.9 s |

All three requests exceeded the illustrative timing targets. Resident nearest-rank p95 was 151.1 seconds (N = 2), equal to the slower observation. Generation dominated the cold request; inference queueing accounted for about 104 seconds of the slower resident request. These service-level observations do not establish representative authenticated endpoint latency, concurrency capacity or timeout rates.

### 3.5 Local RAG evidence

In a separate synthetic fixture, Chroma with controlled embeddings retrieved an archive procedure. Mistral answered that the quartz manifest reconciles archive records before export; CFIP verified the cited quote at `archive.md`, line 3. The cold request took 77.7 seconds. This exercises a local retrieval-to-answer path with a verifiable quote on one fixture; it does not establish general retrieval relevance or independent semantic claim support across repositories.

### 3.6 Regression verification

| Recorded run | Passed | Skipped | Qualification |
|---|---:|---:|---|
| Full offline backend | 886 | 2 | Eight warnings recorded. |
| Focused backend | 97 | 2 | Authenticated case chat, safety gateway, model loading, Local RAG and SLM verification. |
| 14 December targeted backend | 93 | 2 | Later partial-answer changes; result reproduced for the consolidation. |
| Subsequent targeted backend | 95 | 2 | After further verifier and timing changes. |

Frontend TypeScript checking passed. The suites overlap and represent separate code checkpoints; their counts must not be summed as unique tests. Regression passes support functional verification within the tested scope, not independent model accuracy or production readiness.

### 3.7 Consolidated research interpretation

- **Locally hosted generative intelligence:** Two development comparisons and one supplementary conflicting-outcomes comparison produced accepted model-authored conclusions. Two live rechecks of the same partial question were accepted following verifier correction. This supports bounded feasibility for the evaluated comparisons and preservation of correct observations alongside verified gaps.
- **Evidence-governed investigative assistance:** The replays and regressions exercised scope checks, pre-inference withholding, counterevidence verification, record-specific gaps, supported partial answers and abstention under the tested conditions.
- **Integrated architectural feasibility:** Regression verification and the separate Local RAG fixture support selected functional pathways of the integrated architecture, including source-quote verification. These findings support the theoretical study within its evaluated scope.
- **Predictable response times:** The two live partial-answer rechecks met illustrative targets, but the workload pilot missed all three targets. Timing evidence identifies generation and contention as relevant development considerations rather than demonstrating predictable analyst response times.

The remaining future evaluations include independent analyst adjudication of fresh local-model claims and citations, a matched deterministic comparison on a fresh cohort, predeclared representative workload and latency evaluation, and broader Local RAG retrieval and answer quality assessment. Future scoring should distinguish supported full and partial answers, appropriate abstentions, correct review decisions and false refusals. These directions are not prerequisites for the present theoretical study.

**Supporting record:** [Consolidated SLM and Local RAG follow-up](./SLM_Followup_2026-12-14.md). The 14 December file is the consolidated reference. If the separate 13 December file is retained, preserve its original content and identify it as a prior version; do not count it as an additional independent study. Raw prompts, source code and restricted run artefacts are not linked from this curated index.

## 4. Evidence interpretation and evaluation boundaries

- The historical PROP-03D matrix preserves the original 39-requirement record with an evidence cut-off of 12 December 2026. Supplementary development and follow-up evaluations do not replace historical outcomes or retrospectively modify the original evaluation criteria.
- The external GPT-5.5 assessment and local SLM evaluation are distinct studies. Their respective denominators, evaluation conditions and evidence boundaries must be retained; their results should not be pooled or treated as interchangeable.
- Citation resolution and evidential support should be distinguished. The evidence index makes no claim that independent semantic adjudication has been established.
- CFIP is evaluated as a research artefact supporting the present theoretical study. Production readiness and operational deployment are outside the scope of the doctoral evaluation.
- Deferred evaluations identify future research directions and are not prerequisites for the present theoretical study.

## 5. Related research documentation

| Document | Relevance |
|---|---|
| [Consolidated Technical Validation and Evidence Traceability](../technical/CFIP_Consolidated_Technical_Validation_and_Evidence_Traceability.docx) | Consolidated technical evaluation and evidence pathways. |
| [EDII Theoretical and Architectural Foundations](../theoretical/CFIP_EDII_Theoretical_and_Architectural_Foundations.docx) | Theoretical foundations of Evidence-Dependent Investigative Intelligence (EDII). |
| [Practitioner Research and Mixed-Method Evidence](../practitioner/CFIP_Practitioner_Research_and_Mixed_Method_Evidence.docx) | Practitioner research and mixed-method context. |
| [Dataset Inventory and Provenance — Academic Report](../datasets/CFIP_Dataset_Inventory_and_Provenance.docx) | Dataset characteristics, provenance and methodological boundaries. |
| [Dataset Inventory and Provenance — Structured Evidence](../datasets/CFIP_Dataset_Inventory_and_Provenance.xlsx) | Structured aggregate dataset evidence. |
| [Privacy, Governance and Explainability](../governance/Privacy_Governance_and_Explainability.docx) | Evidential governance, confidentiality, explainability and human authority. |
| [Deferred Evaluation Register](../future-research/Deferred_Evaluation_Register.docx) | Future research directions and proposed evaluation methods. |

## 6. Evidence traceability and confidentiality

- [Evidence Traceability Index](../traceability/README.md)
- [Evidence Register](../traceability/Evidence_Register.csv)
- [SHA-256 Integrity Manifest](../traceability/SHA256SUMS.txt)

Checksums support verification of file integrity against the recorded manifest; they do not independently establish the semantic accuracy or completeness of research findings. Access to restricted underlying evidence remains subject to applicable research ethics, confidentiality and disclosure requirements.

---

[Return to the research evidence index](../README.md)

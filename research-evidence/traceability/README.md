# CFIP — Evidence Traceability and Release Preparation

**Doctoral thesis:** Behaviour-Driven Detection and Investigation of Credential Misuse in Multi-Cloud Environments  
**Research artefact:** Cloud Forensics Intelligence Platform (CFIP)  
**Evidence package:** December 2026  
**Historical Proposition 3 evidence cut-off:** 12 December 2026  
**Supplementary P3 evidence reviewed:** 14 December 2026

[Research evidence index](../README.md) · [Main CFIP repository](../../README.md)

## 1. Evidence register

The [Evidence Register](./Evidence_Register.csv) identifies the included supplementary reports and structured aggregate evidence, the associated thesis sections, reported original artefact references and interpretation boundaries. Included-document paths are relative to `research-evidence/`. Original artefact references identify reported sources; they are not proof that the sources are included, accessible or independently verified. Original commit identifiers remain `NOT VERIFIED` until reconciled against retained source records. No original Git identifiers have been invented.

The register includes the dataset Word report and Excel workbook, the governance and deferred-evaluation Word documents, and the consolidated technical report. It preserves the historical 39-requirement P3 record and distinguishes the 13–14 December local SLM and Local RAG follow-up from that historical assessment. Multiple register entries may refer to the same report, fixture or evaluation. They must not be counted as independent studies.

## 2. Interpretation and version boundaries

Historical findings and acceptance criteria are preserved. Supplementary development results, native model executions, offline verification of saved outputs, and overlapping regression runs are separately identified. The 14 December workload pilot and verifier recheck do not establish independent semantic accuracy or operational response-time guarantees. Local SLM and external GPT-5.5 assessments have distinct evidence bases and denominators. Deferred evaluations are future research directions, not prerequisites for the present theoretical study.

Relevant resources: [Proposition 3 index](../p3/README.md), [consolidated SLM and Local RAG follow-up](../p3/SLM_Followup_2026-12-14.md), [technical validation](../technical/CFIP_Consolidated_Technical_Validation_and_Evidence_Traceability.docx), and [deferred evaluation register](../future-research/Deferred_Evaluation_Register.docx).

The consolidated 14 December follow-up is the current reference. If the separate 13 December report is retained, treat it as a prior version, not another independent evaluation.

## 3. Package integrity

The [SHA-256 manifest](./SHA256SUMS.txt) records hashes of the approved files within `research-evidence/`, using paths relative to the repository root. The manifest excludes itself and the main repository README. Hashes should be regenerated after the final approved evidence files are committed, using the committed file bytes to avoid Windows line-ending conversion discrepancies. Package hashes identify deposited file contents; they are distinct from original artefact fingerprints and do not establish semantic validity, source provenance or completeness of evaluation evidence.

On a compatible shell, from the repository root, `sha256sum -c research-evidence/traceability/SHA256SUMS.txt` checks the deposited files when checkout bytes match the committed bytes. For repositories with line-ending conversion, verify directly against committed Git blobs or an unmodified repository archive instead.

## 4. Confidentiality and release control

Only approved, disclosure-reviewed evidence should be deposited. The original repository, underlying logs and original artefacts have not been independently verified for this register. Before release, reconcile the register against the final approved documents (including the practitioner counts and the technical report's coverage of the latest follow-up), confirm original identifiers where available, review file metadata, and verify consent, licensing and examiner access. Restricted records remain in controlled research storage. Do not commit sensitive materials, even temporarily.

After the final evidence commit and checksum verification, create an approved private release or tag, such as `thesis-evidence-2026-12-14`, and cite the actual stable tagged README or commit-specific URL in the dissertation. The suggested tag is not represented as already created. Subsequent corrections should be documented through version history rather than silently replacing historical outcomes.

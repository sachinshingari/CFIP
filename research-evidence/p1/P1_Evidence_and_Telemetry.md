# P1 — Cross-cloud behavioural evidence

## Formal assessment (PROP-01B / PROP-01D)

12 underlying scenarios (four misuse, four benign, four ambiguous); 75 conditions, 72 processed, 3 empty. The formal relationship assessment reported 3,510 expected relationships, 1,186 unassessable and 2,324 assessable. It recovered 1,593 of 2,324 (68.55% recall); 1,899 of 1,911 observed relationships were supported (99.37% precision). 731 assessable expected links were missed; 306 additional observed links were valid; 12 were incorrect. Precision and recall refer to different denominators and should not be combined as a single effectiveness score. 66 intended-model and six fallback conditions among the processed conditions. These are relationship outcomes, not identity-discovery accuracy or 75 independent scenarios.

## Evidence fidelity and identity

DEV-P1-03D retrospective review: selected formal P1/P2 pathways bypassed the identified upstream evidence-loss mechanism; the persisted P3 historical ingestion pathway remained indeterminate. The review did not rerun historical benchmarks. The DEV-P1-03F projection correction reported 84 passing checks and one existing AWS taxonomy failure, and median 0.898 ms/event additional overhead on 400 AWS events across seven repeats. No production throughput claim follows.

DEV-P1-04 R5 authoritative alias materialisation recovered 10/10 positive mappings and withheld 20/20 negative and ten ambiguous pairs. Candidate-based discovery recovered 0/10 positive pairs. The separate TIF replay reused 30 synthetic cases: 18/18 positive reference pairs with supplied authoritative mappings and 0/18 without. This measures mapping application, not independent identity discovery or false-link rate in the TIF cohort.

## DEV-P1-05 corrected schema replay (12 December)

Run `p1-05-schema-correction-6943dbfe749d4455ab8bc081e335c2b3`; source run `p1-05-d82975b28b4d4b8e9921d6dd5c782e04`. 12 scenarios; 96 planned, 84 executed, 0 failures, 72 matched contrasts. No clean category comparisons: 24 conditional, 48 compound, 12 audit comparisons unassessable. 72 intended-model conditions and 12 insufficient-evidence execution states. Identity/network were field-removal contrasts rather than isolated feeds. Authentication/API/configuration/access ablations removed overlapping records; API removal eliminated nine of twelve observations and affected other telemetry/context. Fixed-reference recovery declined by 27.27, 100, 18.18 and 45.45 percentage points respectively; API conditional recall undefined after removal. Identity and network fixed-reference recovery unchanged in these fixtures; identity removed 48 fields and 11 same-user links per case, changing finding-type set in 7/12. Identity history consumption fell by mean 120 rows. These results cannot establish a causal ranking of telemetry categories. The corrected repeat is not independent; no application source or historical results changed in this evaluation.

[Aggregate source metrics](P1_Ablation_Metrics.json). Independent feed/category contribution and complete network/configuration coverage remain future research. Source: supplied corrected aggregate JSON dated 12 December and historical evidence reconciliations. See the central register for provenance.

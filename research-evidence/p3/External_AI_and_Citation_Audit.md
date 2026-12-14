# External GPT-5.5 evaluation and citation reconciliation

This is the separate external model study, not the local Mistral evaluation. 12 scenarios, 16 evidence states (four paired changes), 48 A/B/C observations; 32 actual GPT-5.5 responses. A standalone GPT-5.5 with eligible evidence, B CFIP without generative AI, C CFIP with GPT-5.5. Historical quota failure retained; R4 incomplete responses, R5 output allocation increased from 1,200 to 4,096 tokens; all 32 external responses complete in R5. B comparator retained/reused rather than independently re-executed.

| Condition | Provisional frozen-label matches |
|---|---:|
| A | 7/16 (43.75%) |
| B | 7/16 (43.75%) |
| C | 9/16 (56.25%) |

C gained five matches and lost three versus A (net two, 12.5 percentage points); small matched synthetic sample, not independently adjudicated semantic accuracy. B retained 16 decision revisions and four evidence changes; no pooled or general superiority claim.

Offline citation audit verified 32 saved request digests. 114/114 standalone citation instances matched eligible source IDs. Of 294 integrated citation instances, 79 matched eligible source IDs, 125 resolved to submitted context paths, 90 unresolved. Citation resolution is not claim-level evidential support. Independent adjudication and semantic discrepancy assessment remain future research; do not assert completed independent verification.

Reported artefacts: `artifacts/cfip-p3-e03-evidence-reconciliation/CFIP_P3_E03_External_Generative_Intelligence_Evidence.md`, `artifacts/cfip-p3-remediation/comparative-citations-report-verification.json`, `artifacts/cfip-comparative-semantic-01/comparative-evidence-matrix.csv`. Original raw responses and adjudication files require authorised review and repository path reconciliation. Source: 13 December report, External AI and comparative citations; earlier retained comparative assessment.

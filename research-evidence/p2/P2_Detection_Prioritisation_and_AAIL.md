# P2 — Behaviour-driven analysis, prioritisation and AAIL

## Formal PROP-02D-02-R1

30 scenarios, 24 decisive (12 misuse, 12 benign), six ambiguous; four matched conditions, 120 observations. All four alert conditions TP12/TN0/FP12/FN0. Combined history and behavioural suspicion TP2/TN12/FP0/FN10; other conditions TP0/TN12/FP0/FN12. Conventional alerts covered the cases designed to be beyond-rule; no claim that all designed cases were actually missed. Native ranking not available in that formal evaluation; intended model 24/30 and fallback 6/30 in relevant conditions. Contextual verification, baseline/history coupling and provider completeness constrained interpretation. No original result is retrospectively replaced.

## DEV-P2-08 supplementary Holdout-03 (12 December)

75 cases, six conditions, 450 matched executions; 30 misuse (16 evidence-sufficient, 14 insufficient), 30 benign, 15 ambiguous. Condition A context only, B conventional + context, C Isolation Forest + context, D history + temporal + context, E combined behaviour + context, F integrated. F used intended model for all 75. B and F conventional coverage: 15/30 misuse, all 15 rule-covered and no beyond-rule case; no benign or ambiguous finding. Other conditions disabled conventional detection (not zero coverage evidence).

| Condition | Supported suspicion TP/TN/FP/FN (60 decisive) | Misuse AUROC |
|---|---|---:|
| A | 0/44/0/16 | 0.8833 |
| B | 8/44/0/8 | 0.9417 |
| C | 0/44/0/16 | 0.8833 |
| D | 16/44/0/0 | 0.9383 |
| E | 16/44/0/0 | 0.9394 |
| F | 16/44/0/0 | 0.9478 |

Against all stipulated misuse (not evidence-sufficient reference), F TP16/TN30/FP0/FN14, precision 100%, recall 53.33%, F1 69.57%, balanced accuracy 76.67%; B TP8/TN30/FP0/FN22. 15/15 ambiguous cases abstained and required review. F review TP37/TN23/FP0/FN0 in 60 decisive cases. F top-3, top-6 and top-10 precision all 1.0; B/D/E also reached 1.0 on those cutoffs, subject to reported ties. AUROC difference F–B 0.0061; no statistically established superiority. Input risk alone AUROC 0.5. F event-statistical TP126/FP462/TN123/FN9, demonstrating event-level false positives despite case-qualified results. The exact beyond-rule overlap of the eight additional supported suspicions is not established; H-027 is a documented beyond-rule example. Holdout-03 does not replace earlier adverse run-02 findings (14 unsupported suspicions and 0/15 ambiguous abstentions in integrated configuration). No pooling or independence claim.

[Aggregate Holdout-03 metrics](P2_Holdout03_Metrics.json).

## AAIL and governed memory (DEV-AAIL-03 run-05)

60 cases and 180 matched A/B/C service runs; 38 decisive (20 misuse, 18 benign), 22 ambiguous. Each condition TP17/TN18/FP0/FN3 and 22 abstentions. Exact expected memory matches 130/168 (77.38%); observer additions increased review recommendations from 35 to 50 and reduced legitimate recognition from 15/18 to 0/18 in compared configurations. No matched detection gain. This supports selected retrieval/uncertainty mechanisms and exposes materiality and workload trade-offs. Later DEV-AAIL-04 materiality checks are focused development evidence.

Future study should use independent relevance labels, matched verified rule-missed positives, native event/finding ranking and actual analyst review effort. Distinguish case ranking, event classification, credential suspicion and review recommendation.

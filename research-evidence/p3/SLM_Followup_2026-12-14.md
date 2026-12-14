# Local SLM and Local RAG — 14 December 2026 consolidation

**Source:** supplied `Pasted text(20261214-112921).txt`, CFIP P3 consolidated SLM and Local RAG follow-up, reviewed 14 December 2026. Historical P3 cut-off remains 12 December 2026. This document supplements the [13 December follow-up](SLM_Followup_2026-12-13.md); no historical results are replaced. No new evaluation has been run to prepare this documentation.

## Verification and provenance extension

The configured model remains Mistral-7B-Instruct-v0.2, GGUF Q4_K_M. Counts and eligible field-copy requests can use deterministic computation; interpretative questions use model-authored conclusions with citations. The verifier now recognises record-specific gaps expressed inline or omitted where absence can be established from the cited record. Missing recorded values required by the question count as incomplete. Identified priority evidence exceeding the shortlist or context budget triggers pre-inference review. For conflicting records included in inference, recorded outcomes and conclusion citations are verified. Local RAG checks cited quotes against retrieved passages and returns file/snapshot and precise lines for rebuilt indexes. This is bounded verification, not exhaustive evidence discovery or semantic correctness.

## Retained development and 13 December results

The development replay comprised five fixtures, three actual invocations: scoped count 10 matching ReadRecord entries among 11 eligible records (12 ms, deterministic); three-record comparison (185.6 s cold); two-record conflicting-outcomes comparison (75.1 s resident); missing host/authorisation abstention (46.2 s); withdrawn-record pre-inference withholding (3 ms). Both comparison conclusions were model-authored and accepted after verification refinement. Prompt preflight/native counts 384 and 416, 224 answer tokens reserved.

The subsequent four-scenario/five-request assessment and two live partial-answer rechecks are preserved in the 13 December report. Two of three answerable request executions initially incurred false refusals, both from the same repeated scenario. After the correction, two live rechecks of that one scenario passed (85.7 s cold, 18.5 s resident). These are not independent cases. The initial resident comparison took 117.7 s; shorter repeat timing is not representative of every resident request. Local RAG retains one cited synthetic answer, quote verified at line 3, 77.7 s cold; general retrieval and semantic quality remain open.

## 14 December workload pilot and offline verifier recheck

Three authored synthetic requests were tested using 2,048-token context, batch 128, four CPU threads, 192-token answer budget. A cold partial request preceded two concurrent resident-model requests within one backend process. All three native outputs were schema-valid; one of three live case checks passed. One of two answerable requests incurred a false refusal. The comparison's trailing commas and the missing-field `Field:` prefix exposed two formatting-sensitive verifier defects. The corrected verifier accepts these variants only where recorded values and evidence gaps support them. Negative regressions check a wrong outcome and a prefixed gap for an existing field.

All three saved native outputs passed the corrected offline verification: partial answer, comparison and abstention. This is a replay of the original outputs against the original evidence and reference checks, not a fresh model run or independent semantic adjudication.

| Request | Model state | Total (s) | Queue (s) | Load (s) | Generation (s) |
|---|---|---:|---:|---:|---:|
| Recorded operation and missing host | Cold | 146.8 | 0.0 | 34.5 | 109.4 |
| Conflicting recorded outcomes | Resident, concurrent | 104.0 | 0.0 | 0.0 | 103.9 |
| Missing host and authorisation | Resident, concurrent | 151.1 | 104.0 | 0.0 | 45.9 |

All three missed the illustrative 120 s cold/30 s resident thresholds. Resident nearest-rank p95 = 151.1 s for two observations only, i.e. the slower request. Approximately 104 seconds of the third request was inference-lock queueing. These measurements are service-level, single-process and workload-specific; no operational SLA, representative endpoint p95, or timeout rate is established. Exact-repeat timing is a distinct workload.

## Regression lineage

- 886 full offline backend passes, two skips, eight warnings (prior checkpoint).
- 97 subsequent focused passes, two skips (13 December).
- 93 targeted passes, two skips (14 December partial-answer extension, reproduced for consolidation).
- 95 targeted passes, two skips (following workload verifier and timing changes).
- Frontend TypeScript checking passed as reported.

Counts are different, overlapping runs; never add them or represent the 95-run as a full-suite rerun.

## Interpretation and deferred work

The evidence supports bounded feasibility of locally generated comparison, preservation of verified partial facts, appropriate abstention and evidence-governed verification. It establishes neither general grounded accuracy nor predictable analyst response times. Retain fresh independently adjudicated claim/citation assessment, a matched deterministic comparator, and representative cold/resident/concurrent authenticated-endpoint evaluation with agreed latency/timeout targets as further research. Measure supported claims/citations, false refusals among answerable requests, valid partial answers, abstentions and review outcomes separately. Assess queue, load, generation, verification and total time without sacrificing evidence coverage. General RAG retrieval/answer quality remains deferred.

## Reported original artefacts (not independently verified)

In `artifacts/cfip-p3-remediation/`: `slm-accuracy-latency-workload-check.json`, `slm-accuracy-latency-workload-verifier-recheck.json`, `slm-followup-fixtures.json`, `slm-followup-reference.json`, `slm-followup-results.json`, `slm-followup-partial-recheck.json`, `local-slm-claim-verification.json`, `local-rag-claim-verification.json`. These are reported source locations in the supplied report, not included originals or verified Git commits. No raw prompts, source code, credentials or participant records reproduced.

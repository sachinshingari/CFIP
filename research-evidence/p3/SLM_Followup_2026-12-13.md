# Local SLM — historical and 13 December follow-up

Model configured as `mistralai/Mistral-7B-Instruct-v0.2` GGUF Q4_K_M in retained lineage. This is separate from the GPT-5.5 comparison. Model weights and training lineage not independently verified. No source code, raw prompts or credentials reproduced.

## Historical record (retain)

- Earlier integrated extraction: three expected event/provider/resource tuples for a single case, recorded coverage/grounding 1.0; narrow extraction only.
- R5 12 invocations, zero accepted substantive answers, nine false refusals on answerable questions. R6D six invalid JSON responses in six calls. The 128-case hardening artefact contains six recorded results, five invocations, not 128 executions.
- Five-case earlier relevance replay: three model invocations, two ID echoes with CFIP-derived facts/comparisons and one abstention. No substantive model-authored conclusion. Later deterministic replay: four no-inference cases 8–14 ms, one model abstention 736.835 s (491.688 loading, 245.109 generation), five fixture expectations passed. Do not call 5/5 model accuracy.

## Development replay: model-authored conclusions

Five fixtures, three actual model calls. Both answerable comparison questions produced accepted model-written conclusions after comma-separated field-label verification correction: one cited all three records; one cited both conflicting outcomes. The application computed scoped count, model abstained on missing host/authorisation, withdrawn request stopped before inference. Native prompt lengths 384/416, 224-token reserved answer budget. Cold comparison 185.6 s including 25.2 s loading; warm 75.1 s. The application exposes claim/response origin and separately identifies verified fields added by application processing. Unassessable wording is distinct from unsupported fields or contradicted comparisons.

Authenticated case chat applies shared evidence eligibility and cutoffs, excludes withdrawn graph endpoints, and rejects invalid cutoff. Explicit abstention has ungrounded status and zero grounding score, and pre-inference refusal retains specific reason. Separate RAG synthetic answer 77.7 s; verified quote at line 3. Full 886 pass/2 skip/8 warnings, offline in-memory; frontend TypeScript passed.

## Counterevidence coverage and held-out checks (13 December)

When the shortlist omits identified priority evidence or required records plus answer budget exceed model context, the interpretive comparison is withheld before inference for analyst review. Evidence limit and eligibility filters remain. If identified conflicting records are submitted, verifier requires reported outcomes and citations to those records. These are bounded checks over authorised evidence identified by current relationship/outcome rules, not exhaustive counterevidence discovery.

Four new authored synthetic scenarios with predeclared references, one exact repeat: five requests, four actual model invocations. Independent analyst adjudication not performed.

| Request | Initial outcome | Latency |
|---|---|---:|
| Recorded operation / absent host, cold | Correct operation and missing host generated; verifier falsely rejected "not available" | 121.0 s |
| Conflicting outcomes, resident | Both outcomes and both citations accepted | 117.7 s |
| Relevant evidence exceeds shortlist | Pre-inference withholding, analyst review | 5 ms |
| Exact repeat partial question, warm | Same substantive answer; same false rejection | 47.9 s |
| Missing host and authorisation | Model abstained; both gaps verified | 23.9 s |

All four native generated outputs schema valid. Cold load 27.4 s. Three of four exceeded illustrative 120 s cold / 30 s warm targets (not agreed service targets).

Verifier correction recognises "not available" only when cited evidence independently establishes absence of field. Both saved responses accepted after correction; this is verifier replay, not new inference. Fresh Mistral recheck: two partial answers accepted with cited operation and verified missing host, cold 85.7 s, warm 18.5 s; both within illustrative targets on that recheck. Earlier warm 117.7 s shows variability. Do not pool the recheck with the original held-out cohort or claim general 100% accuracy.

97 focused backend regression checks passed, two skipped; authenticated case chat, safety gateway, model loading, Local RAG and SLM verification. Frontend TypeScript passed. This is a separate focused suite from 886 full backend tests before the final correction.

## Source locations reported by supplied evidence

Under the original `artifacts/cfip-p3-remediation/` tree: `local-slm-claim-verification.json`, `local-rag-claim-verification.json`, `slm-followup-fixtures.json`, `slm-followup-reference.json`, `slm-followup-results.json`, `slm-followup-partial-recheck.json`. These are reported original artefact paths, not files included or independently verified here. Source report supplied 13 December 2026 (Pasted text(20261213-134527).txt, sections Model-authored explanations, Counterevidence coverage, Held-out synthetic checks and latency).

## Interpretation

The follow-up supports bounded feasibility of substantive model-authored comparison, counterevidence-aware withholding, appropriate abstention and verified partial answers. It does not establish independent semantic accuracy, field reliability, latency service levels, training lineage, exhaustive counterevidence recovery or general RAG answer quality. Preserve historical failures and report the correction separately.

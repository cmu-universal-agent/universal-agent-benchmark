# WS5 Exclusion Policy — Lanfang

Status: **Initial exclusions documented; v2.0 formal rows scored — triage on demand**
Owner: Lanfang Hai
Prepared: 2026-08-18

Give Mickey **summary counts only**. Do not commit raw JSONL or ledger excerpts.

---

## Permanent exclusions (never enter v2.0 failure analysis)

| Source | Reason | Approx. scale |
|---|---|---|
| `prelim-tech-smoke-20260717-*` | `technical_smoke_only`; pre-v2.0 engineering smoke | 42 calls |
| All v1.x candidate readiness attempts | Excluded by `formal_benchmark_protocol_v2.0.md` | See private freeze record |
| Readiness preflights under preflight-only experiment ID | Not controlled-pilot results | 24 logical runs |
| Stress-test variants | Out of formal delivery scope | N/A |
| Public synthetic `RETAIL-E5-001` | Not formal case `E5-001` | N/A |

The excluded v1.x engineering evidence remains recoverable in repository
history and is not part of the final delivery tree.

---

## Conditional exclusions (apply per row or comparison when triaging v2.0)

| Condition | Lanfang action |
|---|---|
| Wrong `experiment_id` vs v2.0 freeze | Mark ineligible; do not analyze |
| Attempt 2 without infrastructure eligibility review | Mark ineligible |
| E5 framework sweep invalidated (>5% final-attempt errors) | Exclude framework from strong comparative claims |
| Chloe QA flag on row | Exclude until resolved |
| Preflight or list-only discovery run | Exclude |

---

## v2.0 controlled-pilot rows

Formal scoring complete for 228/228 controlled-pilot logical runs on the pinned
formal experiment ID. Populate per-row eligibility during case-study selection;
do not commit raw ledger excerpts.

| Case / logical run | Framework | Repeat | Attempt | Eligible | Notes |
|---|---|---:|---:|---:|---|
| See F1–F6 in `failure_taxonomy_adjudication_summary.md` | | | | Y/N per row | Adjudicated candidates only |

**Target pool for WS5 case studies:** eligible rows from the 228 controlled-pilot
logical runs. An invalidated E5 sweep is excluded from framework-level comparative
rates, but its non-error rows may remain clearly labeled individual failure
examples. Other rows marked ineligible above do not enter case-study analysis.

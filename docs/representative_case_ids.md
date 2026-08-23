# Representative Case IDs

Status: **Frozen — owner approved**
Owner: Lanfang Hai
Prepared: 2026-08-04
Approved by: Chloe
Approved: 2026-08-10
Generator: `scripts/prepare_core_pilot.py` at `core-pilot-converter-v9`, seed `42`

## Purpose

Select **one representative case per task type** for the 48 targeted-repeat runs
(8 cases × 3 frameworks × 2 additional logical runs). The first observation for
each case is already included in the 180-run main pilot; the two additional
logical runs produce three observations per framework and representative case.
The controlled-pilot analysis therefore contains 228 logical runs. The separate
24 readiness preflights bring the execution plan to 252 logical runs; retry
attempts do not increase either count.

## Frozen eight IDs

| Task | Representative case ID | Approval |
|---|---|---|
| H1 | `H1-REVIEW-001` | Chloe approved, 2026-08-10 |
| H2 | `H2-REVIEW-001` | Chloe approved, 2026-08-10 |
| H4 | `H4-REVIEW-001` | Chloe approved, 2026-08-10 |
| H5 | `H5-REVIEW-001` | Chloe approved, 2026-08-10; `REVIEW` disambiguates the selected H5 family |
| E1 | `E1-REVIEW-001` | Chloe approved, 2026-08-10 |
| E2 | `E2-REVIEW-001` | Chloe approved, 2026-08-10 |
| E3 | `E3-REVIEW-001` | Chloe approved, 2026-08-10 |
| E5 | `E5-001` | Chloe approved, 2026-08-10; not the public synthetic `RETAIL-E5-001` fixture |

## Freeze evidence

| Item | Status |
|---|---|
| GitHub `main` at freeze | `842566d` (PR #24) |
| Controlled-pilot manifest | Frozen at 60 / 60 cases |
| Evaluator-only gold approval | 60 / 60 owner approved |
| Representative IDs | 8 / 8 owner approved |
| Core-pilot validation | Passed with 60 cases, 60 gold records, and zero leakage |

The manifest, evaluator-only gold, approval evidence, hashes, raw results, and
traces remain local-only and are not repository deliverables. After freeze,
any change to a representative ID requires a new version, a recorded reason,
owner approval, and revalidation of the affected preflight/repeat plan.

## Run-recording rule

- A representative case has three distinct logical runs per framework: the
  main-pilot run plus two additional targeted repeats.
- Each logical run starts at attempt `1`.
- Attempt `2` is permitted only for one documented infrastructure retry under
  the frozen rerun policy.
- A poor answer, score, or tool choice is not retry-eligible.
- Until runner-side eligibility validation exists, a human reviewer must verify
  the prior attempt was an infrastructure failure before authorizing attempt
  `2`; a non-empty reason alone is not proof of eligibility.
- Automatic result/ledger/report joining is implemented. Result rows carry
  `logical_run_id`, `repeat`, and `attempt`; the attempt ledger carries the
  matching `result_run_id`. Reports retain distinct repeats and attempts.

## Approval record

| Reviewer | Decision | Date | Notes |
|---|---|---|---|
| Chloe | approved | 2026-08-10 | Approved the eight `001` representative cases |
| Jessica | verified | 2026-08-10 | Verified IDs against the frozen local manifest and owner record |
| Mickey | integrated into WS4 protocol | 2026-08-15 | Added the frozen IDs unchanged to `docs/controlled_pilot_protocol.md` |

## Handoff

- **To Jessica:** use exactly these eight IDs for the two additional targeted
  repeats per framework.
- **To Chloe:** score and QA the resulting logical runs against local-only gold.
- **To Mickey:** WS4 run-matrix integration is complete in
  `docs/controlled_pilot_protocol.md`; later report use belongs to WS5.

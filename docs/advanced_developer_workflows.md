# Advanced developer workflows

These commands support local development, compatibility checks, and public
smoke fixtures. They do not reproduce the frozen formal pilot or create formal
benchmark evidence.

## Environment setup

Create one isolated environment per framework:

| Platform | Command |
|---|---|
| macOS / Linux | `./scripts/setup_envs.sh` |
| Windows PowerShell | `.\scripts\setup_envs.ps1` |

The scripts install the pinned requirements under
`frameworks/<framework>/requirements.txt` into `.venv-openai`,
`.venv-langgraph`, and `.venv-crewai`.

## Public dataset utilities

The preparation scripts cache public source data under the gitignored `data/`
directory. Existing generated task files are preserved unless `--overwrite`
is supplied.

```bash
python scripts/prepare_medical_tasks.py --cache-only
python scripts/prepare_ecommerce_tasks.py --cache-only
```

Useful flags:

| Flag | Meaning |
|---|---|
| `--overwrite` | Replace generated `task_*.json` files |
| `--refresh` | Download the source cache again |
| `--seed 42` | Use deterministic sampling |

For a local eight-task review-input reconstruction:

```bash
.venv-openai/bin/python scripts/validate_core_dataset_caches.py
.venv-openai/bin/python scripts/prepare_core_pilot.py --per-task 8 --overwrite
.venv-openai/bin/python scripts/validate_core_pilot.py --expected-per-task 8
.venv-openai/bin/python scripts/run_benchmark.py \
  --task data/generated/core_pilot/cases --list-only
```

This produces local review data under `data/generated/core_pilot/`. It does
not replace the frozen private manifest or evaluator-only gold.

## Benchmark runner

`scripts/run_benchmark.py` accepts a single task JSON file or a directory of
task files.

| Flag | Default | Meaning |
|---|---|---|
| `--task` | `verticals/smoke_test/task_001.json` | Task file or directory |
| `--model` | `.env` | Model override for this invocation |
| `--experiment-id` | generated UUID | Groups the runs in one session |
| `--repeats` | `1` | Number of logical repeats per task/framework pair |
| `--repeat` | off | Run one exact positive repeat number |
| `--framework` | all | Run all frameworks or one selected framework |
| `--timeout-seconds` | `300` | Per-attempt framework timeout |
| `--rerun-reason` | off | Required for an eligible retry |
| `--list-only` | off | Print case metadata without API calls or writes |

Examples:

```bash
python scripts/run_benchmark.py
python scripts/run_benchmark.py --task verticals/medical_diagnostic/
python scripts/run_benchmark.py --task verticals/ecommerce_trend_research/
python scripts/run_benchmark.py \
  --task verticals/smoke_test/task_001.json --repeats 3
```

Formal reruns are limited to documented infrastructure failures. A completed
low score, invalid output, or evaluator failure remains part of the frozen
record.

## Framework and tool smoke checks

Run each framework adapter with its built-in public smoke task:

| Platform | Command |
|---|---|
| macOS / Linux | `./scripts/run_smoke_tests.sh` |
| Windows PowerShell | `.\scripts\run_smoke_tests.ps1` |

The compatibility pipeline runs the smoke case, the two public content
verticals, and the developer reports:

```bash
./scripts/run_all.sh
```

Tool-contract checks simulate success and failure without changing the formal
pilot:

```bash
python scripts/test_tool_success.py --framework openai_agents_sdk
python scripts/test_tool_failure.py --framework openai_agents_sdk
```

`--framework` accepts `openai_agents_sdk`, `langgraph`, or `crewai`.

## Developer reports

These scripts read existing local JSONL and make no API calls:

| Script | Output |
|---|---|
| `scripts/report_hallucination_risk.py` | Hallucination-risk tables on stdout |
| `scripts/report_medical_safety.py` | Medical-safety checks on stdout |
| `scripts/generate_suitability_matrix.py` | `results/framework_suitability_matrix.md` |
| `scripts/check_result_fields.py` | `results/framework_field_availability.md` |

The reports describe developer smoke runs. They are separate from the formal
r10 report and may be empty or stale when no matching local JSONL exists.
Structural `ok` counts do not imply task accuracy; read the score and failure
columns separately.

## Custom tasks

Add a legacy task under a vertical directory or create a Benchmark Case Schema
v1.0 file with `schema_version: "1.0"`. Validate it before running:

```bash
python scripts/validate_tasks.py --task verticals/your_vertical/
python scripts/run_benchmark.py \
  --task verticals/your_vertical/task_001.json
```

Legacy tasks use their `prompt` field directly. The v1.0 loader renders
`input` into a prompt and carries `allowed_tools` to each framework adapter.
Ground truth stays outside agent-visible case files.

## Controlled model sessions

Use one experiment ID and one model across all frameworks:

```bash
python scripts/run_benchmark.py \
  --task verticals/medical_diagnostic/ \
  --model gpt-4o-mini \
  --experiment-id exp-20260721-med
```

Do not combine report rows from different models unless the analysis filters
by `model_name`.

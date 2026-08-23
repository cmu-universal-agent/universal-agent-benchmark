# Universal Agent Benchmark

[![CI](https://github.com/cmu-universal-agent/universal-agent-benchmark/actions/workflows/ci.yml/badge.svg)](https://github.com/cmu-universal-agent/universal-agent-benchmark/actions/workflows/ci.yml)

Universal Agent Benchmark compares LangGraph, CrewAI, and OpenAI Agents SDK
under one controlled protocol across eight healthcare, ecommerce, and retail
task families. The benchmark holds the model, agent-visible cases, generation
settings, run policy, result contract, and task-specific evaluation fixed.

## Delivery status

The completed controlled pilot is protocol `pilot-60-v2.0`, revision r10,
executed at commit `f58baa77c7474ac2830113efa13ecc3abd63a2db`.

- 24/24 readiness preflights completed before result execution.
- 180/180 main runs and 48/48 targeted repeats completed: 228 formal result
  logical runs and 229 attempts after one eligible infrastructure retry.
- Scoring, data QA, H5 aggregation, and C1–C6 claims review are complete. C4
  retains a non-blocking phrasing reservation.
- Report and dashboard reconciliation are complete.
- Public aggregate release remains pending explicit owner authorization.

Formal cases, evaluator-only gold, raw outputs, traces, run identifiers, and
hashes remain private. The repository contains implementation, schemas,
sanitized fixtures, reproducibility documentation, and privacy-reviewed
aggregate documentation.

## Benchmark at a glance

| Dimension | Controlled pilot |
|---|---|
| Frameworks | OpenAI Agents SDK, LangGraph, CrewAI |
| Task families | H1 answer/evidence/safety; H2 urgency/escalation; H4 extraction; H5 boundary/refusal; E1 trend; E2 recommendation; E3 policy; E5 stateful retail tools |
| Cases | 60 frozen cases: 8 each for H1/H2/H4/H5/E1/E2/E3 and 4 for E5 |
| Execution | 24 readiness preflights + 180 main logical runs + 48 targeted repeats |
| Evaluation | Deterministic content scoring; H5 human criterion annotation and deterministic aggregation; E5 response-contract and final-state replay |
| Reproducibility | Three isolated Python 3.12 environments, append-only attempts, exact-repeat selection, 300-second timeout |
| Publication boundary | Privacy-reviewed aggregate documentation only; raw execution evidence remains local |

## How it works

All frameworks use the shared adapter and runner infrastructure:

```text
agent-visible case
  -> shared loader and task routing
  -> isolated framework subprocess
  -> normalized AgentRunResult and append-only attempt ledger
  -> task-specific evaluator or local E5 replay
  -> privacy-reviewed report and dashboard input
```

| Tasks | Evaluation |
|---|---|
| H1, H2, H4, E1, E2, E3 | Deterministic task-specific content scoring |
| H5 | Human criterion annotation followed by `h5-scoring-rule-v1` aggregation |
| E5 | Response-contract checks and authoritative local final-state replay |

E5 uses the canonical 16-tool retail contract. Formal runs use the pinned
private `TauRetailEnv`; public tests use the synthetic `RetailEnv`. Framework
wrappers emit the same normalized result plus trace and final-state contract through their
native tool layers.

## Five-minute smoke test

Requirements:

- Python 3.10–3.13. The pinned CrewAI 1.15.1 requires Python `<3.14`.
- Network access for installation and model calls.
- An OpenAI-compatible API key and model configuration in `.env`.

| Step | macOS / Linux | Windows |
|---|---|---|
| Clone | `git clone https://github.com/cmu-universal-agent/universal-agent-benchmark.git && cd universal-agent-benchmark` | Same command in PowerShell |
| Configure | `cp .env.example .env` | `Copy-Item .env.example .env` |
| Create environments | `./scripts/setup_envs.sh` | `.\scripts\setup_envs.ps1` |
| Run one case | `python3 scripts/run_benchmark.py` | `py -3 scripts\run_benchmark.py` |

The default task is `verticals/smoke_test/task_001.json`. A successful run
prints a summary and appends one row per framework to the gitignored
`results/metrics/smoke_test_results.jsonl` file.

This smoke test may make paid model calls. It validates the public fixture and
does not reproduce the frozen formal pilot.

## Offline validation and CI

The following checks make no API calls:

```bash
python scripts/validate_tasks.py
python scripts/validate_adapter_contracts.py
python scripts/validate_shared_tool_contracts.py
python scripts/validate_dataset_specs.py
python scripts/validate_contract_fixtures.py
```

GitHub Actions installs each framework from its pinned requirements in an
isolated Python 3.12 job. CI runs the shared offline suite, framework wrapper
tests, CrewAI integration tests, dependency checks, and public contract
validators. CI does not require provider credentials or private evaluation
data.

## Interactive controlled-pilot dashboard

Generate the public-safe placeholder:

```bash
python scripts/generate_pilot_dashboard.py
```

Render a result-bearing local dashboard from matching, allowlisted inputs:

```bash
python scripts/generate_pilot_dashboard.py \
  --aggregate path/to/privacy-reviewed-aggregate.json \
  --freeze-confirmation path/to/matching-freeze-confirmation.json
```

The generated `results/pilot_dashboard.html` is gitignored. It uses vertical
and task filters with framework and metric controls, displays task-specific
frozen scores, and includes a Framework Suitability Matrix. A targeted-repeat table compares
three observations per framework for one representative case from each task.
Process and schema status remain separate from latency and cost.

Non-E5 primary scores use the frozen evaluator mean. E5 uses final-state pass
rate, and invalid sweeps are excluded from cross-framework comparison. The
dashboard does not create a composite score or overall winner. A valid local
render is not authorized for public release until the owner grants that
separate permission.

## Project layout

| Path | Responsibility |
|---|---|
| `adapter/` | Shared loading/execution; result contract; evaluators; validation; JSONL writer |
| `frameworks/` | OpenAI Agents SDK, LangGraph, and CrewAI wrappers |
| `verticals/` | Public developer fixtures and the synthetic retail environment |
| `schemas/` | Benchmark case, output, tool-call, run-log, and retail evidence schemas |
| `scripts/` | Environment setup and benchmark orchestration; validation; reports; dashboard generation |
| `tests/` | Unit tests, wrapper evidence tests, and schema fixtures |
| `docs/` | Formal protocol/report; methodology; findings/limitations; developer references |
| `results/` | Committed public reports; `results/metrics/` is gitignored |
| `evaluator_data/` | Evaluator-only templates that are never passed to agents |
| `mappings/`, `splits/`, `tools/` | Label mappings, split manifests, and tool registry material |

## Documentation

Start with these files:

1. [Formal benchmark protocol](docs/formal_benchmark_protocol_v2.0.md): frozen
   scope, execution rules, privacy boundary, and rerun policy.
2. [Experiment report](docs/experiment_report_skeleton.md): execution and
   scoring status plus the approved claims boundary.
3. [WS5 delivery package](docs/ws5/README.md): findings, limitations,
   exclusions, and publication boundary.
4. [Representative cases](docs/representative_case_ids.md): approved IDs and
   targeted-repeat arithmetic.
5. [Methodology and limitations](docs/ws3_methodology_and_limitations.md):
   retail methodology, validation evidence, and exclusions.
6. [Core-pilot data preparation](docs/core_pilot_data_preparation.md): local
   review-input reconstruction.
7. [Advanced developer workflows](docs/advanced_developer_workflows.md):
   dataset utilities, runner options, smoke tools, and report scripts.

## Contribution and privacy rules

Use `main` as the integration base and check GitHub before branching. Before
opening a PR:

- run the smallest relevant offline tests and `git diff --check`;
- do not commit `.env`, `.venv-*`, dataset caches, `results/metrics/`, or
  evaluator-only gold;
- label developer smoke output as technical validation rather than benchmark
  results;
- keep raw cases and execution artifacts outside Git, including credentials.

Official repository:
<https://github.com/cmu-universal-agent/universal-agent-benchmark>

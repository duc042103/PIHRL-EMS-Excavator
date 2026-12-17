# Cloud research workflow and manuscript handoff

## Status
This repository contains a **prepared workflow**, not a deployed Codex Cloud environment or rented GPU. Creating this file does not start training.

## Suggested architecture
1. Research Experiment Engineer: interpret idea, inspect code, plan hypotheses, evaluation metrics, baselines, ablations, and scenarios.
2. Codex Cloud: make code changes on a feature branch; run CPU tests and a short smoke experiment. Use the existing GitHub repository as source of truth.
3. Approved GPU provider: execute heavy PyTorch/Isaac Sim workloads only after validating hardware, CUDA, drivers, simulator version, access, costs and budget. Run via versioned container or submitted batch job with checkpoint/log persistence.
4. GitHub (source, small metadata) and approved artifact storage (large datasets, raw traces, checkpoints): store outputs by immutable study/run ID.
5. Scientific Manuscript Editor: independently validate evidence from the handoff. It must not treat a generated result as verified merely because it was produced by an AI agent.

## Codex Cloud environment configuration
- Repository: duc042103/PIHRL-EMS-Excavator
- Default branch: master. Make tasks on a new feature branch; never overwrite approved branches.
- Python: use a version compatible with actual subproject requirements. The repository's PIRL_README.md recommends Python 3.9+ and PyTorch, NumPy, SciPy, Matplotlib.
- Environment setup: inspect requirements and import compatibility before pinning. Avoid unbounded package upgrades.
- Initial checks: python -m compileall -q PIRL PIRL_excavator PIRL_excavator_ps ; python -m unittest discover -s tests -v (only once tests exist).
- Start with a short CPU pilot, not a full benchmark sweep. Record exact commands, run IDs and logs.
- Important scientific caution: the current repository's README covers *PIRL*, which is not sufficient evidence that it matches the *PIHRL hierarchical D3QN/SAC* formulation in the manuscript. Perform an explicit paper-to-code alignment audit first.

## GPU cloud provisioning gate
Before creating a paid workload, record provider, instance, GPU model/VRAM, expected wall time, per-hour pricing, maximum approved spend, CUDA/driver/toolkit compatibility, storage, shutdown policy and artifact retention. Obtain user approval for cost and run. A Codex Cloud coding sandbox must never be described as a guaranteed GPU cluster.

## Required reproducible handoff
Each completed study should create a versioned folder:
```text
handoff/<study_id>/
  manifest.yaml
  README.md
  configs/
  raw/
  metrics/per_run.csv
  metrics/summary.csv
  figures/
  logs/
  experiment_report.md
  claims.csv
```
The manifest should record schema_version, project_id, study_id, source_commit, study_type (simulation/real/mixed), experiment_status (provisional/verified), environment, methods, scenario_ids, random_seeds, parameter_files, summary_files, metric_definitions, known_exclusions and limitations. Metrics need explicit formula/unit/direction and raw trace provenance.

`per_run.csv`: run_id,method,scenario_id,seed,metric,value,unit

`summary.csv`: method,scenario_id,metric,n,mean,std,unit

`claims.csv`: claim_id,claim_text,evidence_metric,source_files,baseline,figure_or_table,status

Use Verified/Provisional/Missing in claim status, and document missing experiments instead of filling zeros. Store figures together with regeneration scripts. Large run assets may be kept in an approved object store and referenced immutably; do not put bulky private traces in a public GitHub repository.

## Experiment sequence
Research idea -> protocol review -> model/code audit -> unit tests -> CPU smoke test -> small pilot -> baseline and ablation implementation -> user-approved GPU execution -> results validation -> scientific handoff -> separate manuscript review.

## Pilot task for Codex
"Audit the existing PIHRL-EMS-Excavator code and determine whether it matches the latest manuscript's D3QN high-level and SAC low-level hierarchical architecture. Read all relevant source files, write a gap matrix, propose a runnable development plan, execute only inexpensive local CPU tests, and do not invent results or modify approved physics without review. Package the eventual experiment outputs using docs/RESEARCH_AGENT_CLOUD.md."

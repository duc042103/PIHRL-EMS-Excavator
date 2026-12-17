# Three-Agent Research Workflow (keyword -> evidence -> manuscript)

This file defines a durable *handoff protocol*. It does not start a background agent, Codex Cloud environment, GPU service, or manuscript writer. Existing code/results are unchanged.

## Responsibilities
1. **Research Direction Architect** (RDA): Receive keywords; verify scientific sources; critically review closest papers and current SOTA; rank candidate directions. Require the user to choose a direction. Only then formalize the method with diagrams, equations and a testable protocol.
2. **Research Experiment Engineer** (REE): Accept a versioned, approved design; audit feasibility and paper-to-code alignment; implement tests, simulations, baselines, ablations and user-authorized cloud runs. Save raw measurements, configuration and traceable metrics.
3. **Scientific Manuscript Editor** (SME): Independently check the evidence, describe results accurately and draft manuscript sections. Perform technical validation and skeptical review. Never invent experimental values or references.

## Human-approved gates
- G0: User keywords -> RDA literature review and candidate proposals.
- G1: User explicitly approves a candidate -> RDA prepares equations, editable system/algorithm figures, method_spec and experiment_protocol.
- G2: User approves the technical specification -> RDA saves a versioned approved design for REE, with approval provenance.
- G3: User approves cloud budget/provider and final protocol -> REE submits eligible experiments and persists checkpoints/logs. A code sandbox is not automatically a GPU training service.
- G4: REE produces validated, versioned data package -> SME independently checks metrics, figures and assertions and writes manuscript.
- G5: User reviews and approves changes or submission.

## Shared repository paths
Design input to REE:
```text
research_design/<project_id>/<proposal_id>/<revision>/
  approval.json
  proposal.json
  research_summary.md
  literature.csv
  references.bib
  method_spec.md
  mathematical_model.tex
  experiment_protocol.json
  acceptance_tests.md
  figures/*.svg
  handoff_to_coding.md
```

REE's output to SME (see docs/RESEARCH_AGENT_CLOUD.md):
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

All datasets and claims must have run IDs, seed/config/version, exact calculation and provenance. Use an access-controlled artifact store with stable identifiers for large files rather than committing sensitive/raw data or model weights to public repositories. Figures must have regeneration scripts. The manuscript agent should reject untraceable findings.

## Trigger semantics (not yet automated)
A new approved-design PR or folder is a **handoff artifact**, not an automatically dispatched task. A new validated-results folder is not a manuscript update until the writer is invoked or an authorized actual workflow trigger is connected. Configure separate triggers/runner credentials only when available and approved. Avoid secrets in source files.

## PIHRL-specific first task
Do **not** equate the repository's existing PIRL implementations with the latest manuscript PIHRL hierarchical high-level D3QN / low-level SAC. Audit exact methodology alignment and frozen assumptions before implementing or training new work.

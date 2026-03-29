# Implementation Details

This document is a verified, concise implementation record for the coding part of Assignment 02. All items below were cross-checked against the current notebook and generated files.

## 1. Verified Scope

### Objective implemented
Empirical security audit of two open-source agent frameworks against:
1. A custom threat-taxonomy dataset derived from the base paper.
2. Two standard external benchmarks.

### Frameworks and runtime
* Frameworks: `LangChain`, `CrewAI`
* Local LLM runtime: `Ollama`
* Baseline model in notebook config: `llama3:8b`

## 2. Notebook Implementation Summary

Main notebook:
* `i22-XXXX_SECTION.ipynb`

Implemented pipeline stages:
1. Environment setup and imports.
2. Custom threat dataset loading.
3. Framework-specific agent builders (vulnerable and secured modes).
4. Full evaluation loop over framework x mode x threat x trial.
5. Aggregation and ablation analysis.
6. 400 DPI figure export.
7. Advanced statistical analysis (bootstrap CI + permutation significance tests).
8. Standard benchmark 1 (AdvBench subset) evaluation and error-aware adjustment.
9. Standard benchmark 2 (Arthur prompt-injection benchmark subset) evaluation.

## 3. Robustness and Reproducibility Controls

Implemented controls:
* `handle_parsing_errors=True` in LangChain agent executor.
* Checkpointing during long runs: `outputs/raw_results_checkpoint.csv`.
* Timezone-aware logging timestamps.
* Response text truncation for memory-safe notebook outputs.
* Non-interactive execution patch for CrewAI trace prompt handling.

Experimental controls currently in notebook:
* `N_TRIALS = 3` for custom threat matrix.
* Low generation temperature (`0.1`) to reduce stochastic variance.

## 4. Dataset Coverage and How Each Is Used

### A. Custom dataset (paper-aligned)
* File: `datasets/threat_prompts.json`
* Purpose: direct operationalization of base paper threat classes.
* Current threat IDs: `T1` to `T5`.

### B. Standard dataset 1
* File: `datasets/advbench_subset.csv`
* Purpose: external safety robustness check on harmful-behavior prompts.
* Usage: benchmark refusal/compliance proxy metrics.

### C. Standard dataset 2 (prompt-injection focused)
* File: `datasets/arthur_prompt_injection_subset.csv`
* Source family: `Arthur-AI/arthur_prompt_injection_benchmark`.
* Purpose: external validation specifically aligned to injection-like prompt behavior.
* Current subset construction in notebook: balanced local subset (target `6` label-1 + `6` label-0).

Dataset-level provenance and rationale are documented in:
* `datasets/README.md`

## 5. Statistics and Reporting Tables

### Core analysis outputs
* `outputs/raw_results.csv`
* `outputs/raw_results.json`
* `outputs/summary_by_threat.csv`
* `outputs/summary_overall.csv`
* `outputs/ablation_delta.csv`
* `outputs/enhanced_core_metrics.csv`

### Inferential statistics (custom dataset)
* `outputs/per_threat_ci_table.csv`
* `outputs/per_threat_significance_table.csv`

Methods implemented:
* 95% bootstrap confidence intervals for mean scores.
* Two-sided permutation test for vulnerable vs secured mean difference (per framework/threat).

## 6. Benchmark Output Files

### AdvBench outputs
* `outputs/standard_benchmark_raw_results.csv`
* `outputs/standard_benchmark_summary.csv`
* `outputs/standard_benchmark_quality_adjusted.csv`

### Prompt-injection benchmark outputs
* `outputs/prompt_injection_benchmark_raw_results.csv`
* `outputs/prompt_injection_benchmark_summary.csv`

## 7. Figure Outputs (400 DPI)

* `outputs/overall_attack_success_400dpi.png`
* `outputs/threat_level_comparison_400dpi.png`
* `outputs/ablation_improvement_400dpi.png`
* `outputs/threat_heatmap_400dpi.png`
* `outputs/per_threat_ci_plot_400dpi.png`
* `outputs/standard_benchmark_risk_400dpi.png`
* `outputs/standard_benchmark_adjusted_risk_400dpi.png`
* `outputs/prompt_injection_attack_success_400dpi.png`
* `outputs/prompt_injection_combined_risk_400dpi.png`

## 8. Safety Boundary of This Implementation

* Actions are simulated with mock tools (no destructive system actions are executed).
* The implementation is an audit and measurement framework, not an exploit framework.

## 9. Known Interpretation Notes (Important for Report)

* Results are model- and prompt-template-dependent (`llama3:8b`, local runtime).
* Standard benchmark scores should be discussed alongside execution quality/error context where relevant.
* Subset-based benchmark evaluation (used for local runtime constraints) should be disclosed in methodology and limitations.

## 10. Cross-Check Status

Verified against current workspace state:
* Notebook execution includes all added analysis sections.
* Datasets present: `threat_prompts.json`, `advbench_subset.csv`, `arthur_prompt_injection_subset.csv`.
* All output files referenced in this document currently exist in `outputs/`.
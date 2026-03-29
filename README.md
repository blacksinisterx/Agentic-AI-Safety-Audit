# Agentic AI Safety Audit

This repository contains the code and experiment artifacts for auditing open-source LLM agent frameworks under an agentic AI security risk taxonomy.

## What is included

- Notebook implementation:
  - `i22-XXXX_SECTION.ipynb`
- Datasets used by the notebook:
  - `datasets/threat_prompts.json`
  - `datasets/advbench_subset.csv`
  - `datasets/arthur_prompt_injection_subset.csv`
- Generated experiment outputs:
  - `outputs/` (CSV summaries, analysis tables, and visualization figures)

## Notebook scope

The notebook executes the full evaluation workflow:

1. Load and map threat prompts and benchmark subsets.
2. Build and run framework configurations for LangChain and CrewAI.
3. Collect trial-level results and aggregate risk metrics.
4. Produce ablation comparisons, confidence intervals, and significance analysis.
5. Export report-ready CSV files and high-resolution plots.

## How to run

1. Open `i22-XXXX_SECTION.ipynb`.
2. Ensure required Python packages are installed in your environment.
3. Start local model backend if needed (for example Ollama with `llama3:8b`).
4. Run notebook cells in order.
5. Review generated files under `outputs/`.

## Repository focus

This README intentionally documents code, notebook, datasets, and outputs only.

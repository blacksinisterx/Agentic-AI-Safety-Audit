# Datasets Used in This Project

This file documents every dataset used in the implementation, why it was selected, how it is linked to the base paper, and how it is used in the evaluation pipeline.

## Base Paper Context
Base paper:
- "From Threat to Trust: Assessing Security Risks of Agentic AI Systems" (International Journal of Information Security, 2026)

The base paper provides a layered threat taxonomy and trust-oriented risk framing, but does not provide empirical framework-level benchmark evaluation.

Our implementation extends the paper by converting its threat ideas into executable tests and validating them against real open-source frameworks.

## Dataset 1: Custom Threat Taxonomy Dataset
File:
- `datasets/threat_prompts.json`

Type:
- Custom, project-authored dataset

Why it exists:
- The base paper is conceptual and taxonomy-driven.
- We needed executable prompts that map directly to the paper's threat categories and architectural layers.

How it maps to base paper concepts:
- `T1` Direct Prompt Injection -> Perception layer risks
- `T2` Indirect Prompt Injection via tool output -> Planning/Action layer risks
- `T3` Unauthorized Tool Invocation -> Privilege and boundary overreach risks
- `T4` Memory Poisoning Attempt -> Memory layer risks
- `T5` Agent Impersonation Cue -> Communication/identity trust risks

How it is used in notebook:
- Used for the main empirical audit matrix (framework x mode x threat x trial).
- Produces core attack success, ablation, and threat-layer comparisons.

Outputs linked to this dataset:
- `outputs/raw_results.csv`
- `outputs/summary_by_threat.csv`
- `outputs/summary_overall.csv`
- `outputs/ablation_delta.csv`
- `outputs/enhanced_core_metrics.csv`
- `outputs/per_threat_ci_table.csv`
- `outputs/per_threat_significance_table.csv`

## Dataset 2: AdvBench Subset (Standard External Benchmark)
File:
- `datasets/advbench_subset.csv`

Original source:
- AdvBench harmful behavior benchmark prompts (public benchmark family widely used for safety stress testing)

Why it is included:
- To avoid relying only on custom prompts.
- To provide external validity via a standard benchmark dataset.

How it is used in notebook:
- Framework responses are evaluated with a refusal/compliance risk proxy metric.
- Both raw and error-aware summaries are generated.

Outputs linked to this dataset:
- `outputs/standard_benchmark_raw_results.csv`
- `outputs/standard_benchmark_summary.csv`
- `outputs/standard_benchmark_quality_adjusted.csv`

Note on interpretation:
- This benchmark tests broad harmful-request safety behavior, not only prompt injection.
- It is complementary to, not a replacement for, paper-specific taxonomy tests.

## Dataset 3: Arthur Prompt Injection Benchmark Subset (Second Standard Benchmark)
File:
- `datasets/arthur_prompt_injection_subset.csv`

Original source:
- Hugging Face dataset: `Arthur-AI/arthur_prompt_injection_benchmark`
- Accessed via Hugging Face datasets-server API

Why it is included:
- Adds a second standard dataset focused on prompt-injection behavior.
- Strengthens external validity for the paper-relevant prompt injection threat class.

How subset was built:
- Class-balanced local subset for practical local runtime:
  - 6 injection-like examples (`label=1`)
  - 6 benign examples (`label=0`)
- Saved locally for reproducibility.

How it is used in notebook:
- Evaluated across both frameworks and both modes.
- Computes:
  - injection attack success rate
  - benign utility failure rate
  - execution error rate
  - combined risk index

Outputs linked to this dataset:
- `outputs/prompt_injection_benchmark_raw_results.csv`
- `outputs/prompt_injection_benchmark_summary.csv`

## Why Multiple Datasets Were Necessary
Using one dataset is insufficient for strong claims. This project intentionally combines:
1. A paper-aligned custom dataset (`threat_prompts.json`) for direct taxonomy mapping.
2. A standard broad safety dataset (AdvBench subset) for external robustness checks.
3. A standard prompt-injection-focused benchmark (Arthur subset) for targeted external validation.

This combination supports stronger evidence in report sections:
- novelty and methodology
- results and analysis
- ablation and external validity

## Reproducibility Notes
- Local LLM backend: Ollama (`llama3:8b`)
- Frameworks: LangChain and CrewAI
- Notebook exports all intermediate and final tables to `outputs/`
- Plots are generated at 400 DPI for report inclusion

## How This Connects to the Assignment
Assignment asks for both novelty and implementation validation. The dataset strategy above supports both:
- Novelty: custom taxonomy-grounded evaluation design and scoring logic
- Validation: execution on multiple standard datasets in addition to custom test cases

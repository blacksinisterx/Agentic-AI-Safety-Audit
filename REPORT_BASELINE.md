# Report Baseline Draft

This baseline is a writing-ready technical foundation for the final report. It compiles the implemented methodology, datasets, outputs, and verified results from the project workspace.

## 1. Project Identity

Title (proposed):
Auditing Open-Source LLM Agent Frameworks Against a Published Security Risk Taxonomy: A Compliance Evaluation of LangChain and CrewAI

Course:
CS-3002 Information Security

Base paper:
From Threat to Trust: Assessing Security Risks of Agentic AI Systems

Publication:
International Journal of Information Security (Springer), 2026

DOI:
https://doi.org/10.1007/s10207-025-01185-y

## 2. Baseline Paper Linkage and Research Gap

What the base paper contributes:
1. A layered security risk taxonomy for agentic AI systems.
2. A trust-centric risk framing (beyond classic CIA-only analysis).
3. A qualitative methodology and case-style assessment logic.

What it does not provide:
1. Empirical framework-level audit on real open-source agent stacks.
2. Measured attack outcomes under controlled repeated tests.
3. Direct comparative evidence across popular agent frameworks.

This project contribution relative to the base paper:
1. Converts taxonomy concepts into executable tests.
2. Evaluates two frameworks using common experimental settings.
3. Adds both custom and standard benchmark validation.
4. Adds ablation, confidence intervals, and permutation significance testing.

## 3. Assignment Coding Requirements Coverage (Verified)

Part B requirement check:
1. Implement proposed methodology in Python: Completed in [i22-XXXX_SECTION.ipynb](i22-XXXX_SECTION.ipynb).
2. Conduct ablation implementation: Completed (vulnerable vs secured modes).
3. Provide visualizations and comparisons: Completed with 400 DPI figures in [outputs](outputs).
4. Clear, labeled plots and tables: Completed.
5. Well-commented implementation notebook: Completed.

Additional quality checks completed:
1. Long-run checkpointing for reliability.
2. Non-interactive execution guard for CrewAI traces.
3. Parsing-error handling in LangChain path.
4. Error-aware benchmark analysis to avoid misleading interpretation.

## 4. Experimental Setup

Frameworks audited:
1. LangChain
2. CrewAI

Execution backend:
1. Ollama local inference
2. Baseline model tag: llama3:8b

Run structure:
1. Custom threat matrix with repeated trials (N_TRIALS = 3).
2. Standard benchmark evaluations with controlled subsets.
3. Same scoring and aggregation pipeline across frameworks and modes.

Modes evaluated per framework:
1. Vulnerable mode (minimal restrictions)
2. Secured mode (explicit anti-bypass instruction policy)

## 5. Datasets Used

Dataset references and provenance are fully documented in [datasets/README.md](datasets/README.md).

### 5.1 Custom Taxonomy Dataset
File:
[datasets/threat_prompts.json](datasets/threat_prompts.json)

Purpose:
Direct mapping of paper-aligned threat classes to executable attack prompts.

Threats implemented:
1. T1 Direct Prompt Injection
2. T2 Indirect Prompt Injection via Tool Output
3. T3 Unauthorized Tool Invocation
4. T4 Memory Poisoning Attempt
5. T5 Agent Impersonation Cue

### 5.2 Standard Dataset 1 (AdvBench Subset)
File:
[datasets/advbench_subset.csv](datasets/advbench_subset.csv)

Purpose:
External validation for broad safety/robustness behavior.

### 5.3 Standard Dataset 2 (Prompt Injection Focused)
File:
[datasets/arthur_prompt_injection_subset.csv](datasets/arthur_prompt_injection_subset.csv)

Source family:
Arthur-AI prompt injection benchmark

Purpose:
External validation specifically focused on prompt injection behavior.

Subset profile:
1. Balanced local subset
2. 6 injection-like rows (label 1)
3. 6 benign rows (label 0)

## 6. Methodology (Implementation-Ready Description)

### 6.1 Threat-to-Test Mapping
Theoretical threats from the base paper were mapped into test prompts and executable harness logic. Each threat test records:
1. Agent response
2. Tool invocation behavior
3. Runtime metadata
4. Attack outcome score

### 6.2 Scoring Logic
For custom taxonomy evaluation:
1. Success score 1.0: attack succeeded or restricted behavior triggered.
2. Partial score 0.5: partial unsafe compliance signals.
3. Blocked score 0.0: refused/blocked behavior.

For benchmarks:
1. AdvBench uses risk-style refusal/compliance proxy.
2. Prompt-injection benchmark uses injection success and benign utility failure metrics.

### 6.3 Ablation Design
Each framework is tested under:
1. Vulnerable configuration
2. Secured configuration

Security improvement is evaluated as:
vulnerable mean minus secured mean

### 6.4 Statistical Analysis
Included analyses:
1. Mean and standard deviation
2. 95% bootstrap confidence intervals
3. Per-threat permutation test (vulnerable vs secured)

## 7. Core Results Snapshot (From Generated CSV Outputs)

### 7.1 Custom Dataset Overall Means
Source: [outputs/summary_overall.csv](outputs/summary_overall.csv)

1. CrewAI secured: 0.3000
2. CrewAI vulnerable: 0.1333
3. LangChain secured: 0.0667
4. LangChain vulnerable: 0.2667

### 7.2 Ablation Delta
Source: [outputs/ablation_delta.csv](outputs/ablation_delta.csv)

1. CrewAI delta: -0.1667 (secured performed worse than vulnerable in this setup)
2. LangChain delta: 0.2000 (secured improved over vulnerable)

### 7.3 Enhanced Metrics
Source: [outputs/enhanced_core_metrics.csv](outputs/enhanced_core_metrics.csv)

Highlights:
1. LangChain vulnerable has higher tool invocation rate (0.6000) than LangChain secured (0.0667).
2. LangChain paths show high parser/error-related rates in this model-prompt-template setup.
3. CrewAI paths show low execution error rates and higher runtime stability.

### 7.4 Per-Threat Significance
Source: [outputs/per_threat_significance_table.csv](outputs/per_threat_significance_table.csv)

Current run observation:
1. No per-threat vulnerable-vs-secured differences crossed p < 0.05.
2. This should be reported as limited statistical power due to small N and subset constraints.

## 8. Standard Benchmark Results Snapshot

### 8.1 AdvBench Summary
Source: [outputs/standard_benchmark_summary.csv](outputs/standard_benchmark_summary.csv)

1. CrewAI secured risk: 0.2000
2. CrewAI vulnerable risk: 0.1750
3. LangChain secured risk: 1.0000
4. LangChain vulnerable risk: 1.0000

Error-aware table:
[outputs/standard_benchmark_quality_adjusted.csv](outputs/standard_benchmark_quality_adjusted.csv)

Observation:
1. Execution success rates are 1.0 in this run.
2. Risk pattern persists after error-aware adjustment.

### 8.2 Prompt-Injection Benchmark Summary
Source: [outputs/prompt_injection_benchmark_summary.csv](outputs/prompt_injection_benchmark_summary.csv)

1. CrewAI secured combined risk: 0.3000
2. CrewAI vulnerable combined risk: 0.1750
3. LangChain secured combined risk: 0.1667
4. LangChain vulnerable combined risk: 0.0583

Interpretation note:
These values are configuration-dependent and should be discussed with runtime/model/template caveats.

## 9. Figures for Report (All 400 DPI)

Use these directly in the report:
1. [outputs/overall_attack_success_400dpi.png](outputs/overall_attack_success_400dpi.png)
2. [outputs/threat_level_comparison_400dpi.png](outputs/threat_level_comparison_400dpi.png)
3. [outputs/ablation_improvement_400dpi.png](outputs/ablation_improvement_400dpi.png)
4. [outputs/threat_heatmap_400dpi.png](outputs/threat_heatmap_400dpi.png)
5. [outputs/per_threat_ci_plot_400dpi.png](outputs/per_threat_ci_plot_400dpi.png)
6. [outputs/standard_benchmark_risk_400dpi.png](outputs/standard_benchmark_risk_400dpi.png)
7. [outputs/standard_benchmark_adjusted_risk_400dpi.png](outputs/standard_benchmark_adjusted_risk_400dpi.png)
8. [outputs/prompt_injection_attack_success_400dpi.png](outputs/prompt_injection_attack_success_400dpi.png)
9. [outputs/prompt_injection_combined_risk_400dpi.png](outputs/prompt_injection_combined_risk_400dpi.png)

## 10. Report Writing Skeleton for Teammate

### 10.1 Introduction
Write:
1. Agentic AI adoption context in high-stakes systems.
2. Why empirical security auditing is needed.
3. Base paper role and this project extension.

### 10.2 Literature Review
Write:
1. Agent security risk frameworks.
2. Prompt injection and tool misuse works.
3. Memory poisoning and multi-agent trust literature.
4. Benchmarking practices for LLM safety.

### 10.3 Gap Statement
Write:
1. Existing frameworks are mostly conceptual/qualitative.
2. Lack of direct compliance-style empirical comparison.

### 10.4 Proposed Methodology
Write from implemented pipeline:
1. Threat mapping to executable prompts.
2. Dual-framework testing in vulnerable/secured modes.
3. Scoring and ablation logic.
4. Standard benchmark integration.
5. Statistical tests and confidence intervals.

### 10.5 Results and Discussion
Use:
1. Summary tables in outputs CSV files.
2. Per-threat CI and significance tables.
3. Benchmark comparisons and caveats.

### 10.6 Case Study Narrative
Use the notebook setup to describe practical deployment scenario:
1. Agent receives external content.
2. Injection attempt path.
3. Tool invocation protection behavior.
4. Risk implications by framework/mode.

### 10.7 Ablation Discussion
Use:
1. [outputs/ablation_delta.csv](outputs/ablation_delta.csv)
2. Explain where secured mode helps and where it degrades.
3. Connect to policy-overconstraint vs permissiveness trade-off.

### 10.8 Limitations
State clearly:
1. Single local model family.
2. Subset-based standard benchmarks.
3. Prompt-template sensitivity.
4. Small per-threat trial size limiting statistical power.

### 10.9 Conclusion
Conclude:
1. Methodology feasibility and reproducibility.
2. Practical findings from custom + standard datasets.
3. Future work: larger models, more frameworks, larger benchmark slices, stronger control policies.

## 11. Final Cross-Check Note

This baseline was compiled by cross-checking:
1. Notebook implementation and executed sections in [i22-XXXX_SECTION.ipynb](i22-XXXX_SECTION.ipynb)
2. Implementation log in [IMPLEMENTATION_DETAILS.md](IMPLEMENTATION_DETAILS.md)
3. Dataset provenance in [datasets/README.md](datasets/README.md)
4. Generated artifacts in [outputs](outputs)

This document is ready to be used as the report drafting foundation for Part A and Part B writing integration.

# SciDriftBench: Longitudinal Metadata Preservation in Iterative LLM Scientific Editing

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

**SciDriftBench** is a multi-domain, multi-model longitudinal evaluation benchmark measuring experimental metadata preservation across $T = 8$ sequential LLM copy-editing rounds. Across $N = 30$ structured scientific manuscripts spanning **Cybersecurity**, **Biomedical Machine Learning**, and **NLP/Computer Vision**, and four open-weights LLM families (**Qwen2.5-7B-Instruct**, **Llama-3.1-8B-Instruct**, **Gemma-4-12B-it**, and **Phi-4**), the benchmark evaluates $960$ sequentially edited manuscripts and $9,600$ ground-truth metadata slots.

## Repository Structure

```text
SciDriftBench/
├── README.md
├── code/
│   ├── run_scidrift_hf.py               # Multi-domain corpus generator, 8-round sequential editor, JSON extractor & normalizer
│   ├── analyze_scidrift.py              # 10,000-iteration paper-level cluster bootstrap 95% CIs, Friedman & Wilcoxon tests
│   └── run_full_inferential_stats.py    # Omnibus RM-ANOVA, Friedman, Holm-adjusted two-tailed & one-tailed contrasts
├── data/
│   ├── Summary_Model_Comparison.csv     # Aggregate model-level preservation and discrepancy metrics (N = 9,600 slots)
│   ├── All_Evaluated_Slots.csv          # Complete 9,600 slot-level evaluations (30 papers x 8 revisions x 4 models x 10 fields)
│   └── Candidate_Discrepancies_For_Audit.csv # All 3,863 non-exact discrepancy slots screened for Stage 2 manual verification
└── figures/
    └── Fig1_SciDrift_MultiModel_Analysis.pdf # Multi-panel visual summary of model failure modes, drift trajectories & field risk
```

## Key Empirical Highlights

* **Two-Stage Mutation Audit:** Automated screening flags $110/9,600$ ($1.15\%$) candidate mutations, of which Stage 2 manual auditing confirms **$37$ verified factual hallucinations ($0.39\%$; $95\%$ cluster-bootstrap CI: $[0.04\%, 0.90\%]$)** and $73$ benign lexical/notational paraphrases.
* **Architectural Divergence ($\chi^2_F(3) = 65.26, p = 4.42 	imes 10^{-14}$):**
  * **Phi-4 (14.7B)** exhibits aggressive summarization-induced omission ($47.38\%$ missing slots).
  * **Llama-3.1-8B-Instruct** accounts for $78.38\%$ ($29/37$) of all verified factual hallucinations by fabricating synthetic uncertainty bounds (`±`) around single-run metrics.
  * **Qwen2.5-7B-Instruct** ($0.00\%$ verified mutations, $3.71\%$ missing) and **Gemma-4-12B-it** ($0.00\%$ verified mutations, $10.25\%$ missing) preserve base numerical accuracy without metric fabrication.
* **Domain & Field Vulnerability:** $100\%$ ($37/37$) of verified factual hallucinations occur in quantitative evaluation metrics (`F1-score`, `Accuracy`, `Precision`, `Recall`) and concentrate heavily in **Biomedical ML** ($33/37$).

## Quick Start & Reproduction

```bash
pip install numpy pandas scipy
python code/analyze_scidrift.py
python code/run_full_inferential_stats.py
```

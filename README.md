# Lab: Marketing Channel ROI Comparison
### Statistical Analysis of the Criteo Attribution Dataset

---

## Overview

This lab applies rigorous statistical analysis to 33,628 rows from the [Criteo Attribution Dataset](https://huggingface.co/datasets/criteo/criteo-attribution-dataset) — the top 20 campaigns by volume, grouped into 7 tiers — to compare campaign performance and produce a data-backed $500K budget allocation recommendation.

---

## Key Findings

- **Mid_Volume** achieves the highest conversion rate (11.08%) but the lowest revenue per conversion (0.034 units) — a clear volume vs. value tradeoff
- **Niche_A and Niche_B** deliver the highest revenue per converting customer (~0.20 units) despite lower conversion rates
- 18/21 revenue differences and 15/21 conversion rate differences survived FDR correction
- Multiple comparisons correction barely changed conclusions — effects were too large to be noise
- Niche_C (39 converters) is underpowered for revenue analysis — treat with caution

---

## How to Run

### 1. Install dependencies
```bash
pip install numpy pandas scipy matplotlib seaborn datasets
```

### 2. Run notebooks in order

| Step | Notebook | Description |
|------|----------|-------------|
| 1 | `data_exploration.ipynb` | Load from HuggingFace, explore structure, calculate metrics |
| 2 | `statistical_analysis.ipynb` | Pairwise tests + multiple corrections + effect sizes |
| 3 | `power_analysis.ipynb` | Power curves, CIs, budget table, executive memo |

### 3. Dataset loading

Stream directly from HuggingFace — no login or API key required:
```python
from datasets import load_dataset
ds = load_dataset('criteo/criteo-attribution-dataset', split='train', streaming=True)
```

The dataset has no channel column. We use the top 20 campaigns grouped into 7 volume tiers as channel proxies.

---

## Deliverables

| File | Description |
|------|-------------|
| `data_exploration.ipynb` | Part 1 — loading, EDA, metric calculation |
| `statistical_analysis.ipynb` | Parts 2–3 — t-tests, Fisher's exact, Bonferroni, FDR |
| `power_analysis.ipynb` | Parts 4–5 — power curves, CIs, budget table, memo |
| `executive_memo.md` | Executive memo with findings and caveats |
| `reflection.md` | Personal reflections on the analysis |
| `marketing_data.csv` | Cleaned 33,628-row dataset |
| `channel_summary.csv` | Aggregated metrics per channel |
| `ttest_results.csv` | 21 pairwise revenue t-test results |
| `fisher_results.csv` | 21 pairwise conversion Fisher's exact results |
| `channel_metrics.png` | 4-panel performance overview |
| `revenue_distributions.png` | Revenue histograms per channel |
| `pvalue_heatmaps.png` | P-value heatmaps before/after FDR correction |
| `effect_sizes.png` | Cohen's d effect size dot plot |
| `confidence_intervals.png` | Forest plot of 95% CIs |

---

## Assumptions & Notes

- **No real channel labels:** Campaign tiers are volume-based proxies. Mid_Volume, Top_Tier etc. are not true marketing channel classifications.
- **Normalized units:** Revenue and cost are in Criteo's anonymized units — not real currency. Only relative comparisons between channels are meaningful.
- **Attribution model:** Last-touch attribution. Upper-funnel campaigns may be systematically undervalued.
- **Significance threshold:** α = 0.05 throughout, two-tailed tests for all comparisons.
- **Converter counts:** Revenue t-tests use converting rows only. Niche_C (n=39) and Niche_B (n=63) are underpowered for small/medium revenue effects.
# Executive Memo: Marketing Channel ROI Analysis

**To:** Chief Marketing Officer  
**From:** Marketing Analytics Team  
**Date:** March 17, 2026  
**Re:** Q-1 Channel Performance Analysis & $500K Budget Allocation Recommendation

---

## Executive Summary

Statistical analysis of 33,628 customer touchpoints across 7 campaign groups from the Criteo
Attribution Dataset reveals significant differences in both conversion rates and revenue-per-conversion.
Mid_Volume campaigns demonstrate the highest conversion efficiency (11.08%), while Niche_A and
Niche_B deliver the highest revenue per converting customer. No single channel dominates both
metrics simultaneously — a volume vs. value tradeoff is the central finding of this analysis.

---

## Key Findings

### Conversion Rate Performance
- **Mid_Volume** achieved the highest conversion rate (11.08%, CI: [10.21%, 12.03%]) —
  nearly double Top_Tier (5.80%) and 3-4x the Niche channels
- **Niche_C** showed the lowest conversion rate (2.44%, CI: [1.79%, 3.32%])
- 15 out of 21 pairwise conversion rate differences were statistically significant after
  Benjamini-Hochberg FDR correction (21 tests, α=0.05)
- The bottom cluster (High_Volume, Lower_Mid, Niche_A, Niche_B) are statistically
  indistinguishable from each other on conversion rate

### Revenue per Conversion
- **Niche_A** (0.2166 units, CI: [0.2010, 0.2336]) and **Niche_B** (0.2016 units,
  CI: [0.1907, 0.2130]) deliver the highest revenue per converting customer
- **Mid_Volume** ranks last on revenue per conversion (0.0338 units, CI: [0.0302, 0.0375])
  despite leading on conversion rate — confirming a volume vs. value tradeoff
- 18 out of 21 pairwise revenue differences survived FDR correction (Welch's t-test)
- Effect sizes are large (Cohen's d > 0.8) for most pairs, confirming practical significance

### Statistical Power
- Total observations per channel (1,599–12,680) are adequate for all comparisons
- Converter counts tell a more nuanced story: Niche_C (n=39) and Niche_B (n=63) converters
  are only adequate for detecting large revenue effects (d ≥ 0.8)
- Non-significant results for Niche_A vs Niche_B may reflect insufficient converter counts
  rather than true equivalence

---

## Budget Allocation Recommendation

| Channel     | Conv Rate | ROAS   | CPA    | Recommended Budget | % of Total |
|-------------|-----------|--------|--------|--------------------|------------|
| Mid_Volume  | 11.08%    | 169.6x | 0.0042 | $94,000            | 18.8%      |
| High_Volume | 4.31%     | 748.5x | 0.0076 | $87,700            | 17.5%      |
| Top_Tier    | 5.80%     | 605.4x | 0.0025 | $82,300            | 16.5%      |
| Lower_Mid   | 3.93%     | 838.2x | 0.0055 | $77,400            | 15.5%      |
| Niche_B     | 3.81%     | 838.7x | 0.0068 | $69,300            | 13.9%      |
| Niche_A     | 3.63%     | 709.3x | 0.0095 | $46,200            | 9.2%       |
| Niche_C     | 2.44%     | 747.7x | 0.0077 | $43,100            | 8.6%       |

**Note on methodology:** Budget weights combine conversion rate (70%) and ROAS (30%).
ROAS figures are in Criteo normalized units and are not interpretable as real return multiples.
Conversion rate is the primary driver of this allocation.

**Alternative value-based interpretation:** If revenue per conversion is prioritized,
Niche_A and Niche_B warrant higher allocation — their customers generate ~6x more revenue
per conversion than Mid_Volume customers.

---

## Statistical Caveats

1. **Dataset limitations:** Analysis is based on the Criteo Attribution Dataset (HuggingFace),
   using the top 20 campaigns grouped into 7 tiers by volume. This covers 33,628 of 100,000
   streamed rows. Campaign grouping is based on volume rank, not campaign type or channel.

2. **No true channel labels:** The Criteo dataset does not include channel type (display, search,
   email etc.). Campaign tiers (Mid_Volume, Top_Tier etc.) are volume-based proxies, not
   true marketing channel classifications.

3. **Normalized units:** Revenue and cost figures are in Criteo's anonymized units.
   Absolute values are not interpretable as currency — only relative comparisons are meaningful.

4. **Multiple comparisons correction applied:** All 21 pairwise tests corrected using
   Benjamini-Hochberg FDR (α=0.05). Bonferroni correction produced consistent conclusions
   for all strongly significant results.

5. **Statistical vs. practical significance:** Cohen's d exceeds 0.8 (large) for most pairs.
   Both statistical and practical significance are confirmed for the key findings.

6. **Converter sample sizes:** Niche_C (39 converters) and Niche_B (63 converters) have
   limited power for revenue comparisons. Findings for these channels should be treated
   with caution until more conversion data is collected.

7. **Attribution model:** Last-touch attribution is assumed. A Shapley-value or data-driven
   attribution model would more accurately reflect each campaign's true contribution.

---

## Recommended Next Steps

1. **Investigate Mid_Volume's high conversion rate** — understand what targeting or creative
   drives 11% conversion before scaling budget
2. **Test Niche_A and Niche_B at higher spend** — high revenue per conversion suggests
   these audiences have strong purchase intent; test whether conversion rate holds at scale
3. **Collect more conversions for Niche_C** — currently underpowered for revenue analysis;
   need minimum 63 converters for medium-effect detection
4. **Obtain real channel labels** from Criteo or internal systems to replace volume-tier proxies
5. **Re-analyze quarterly** — campaign performance mix shifts with seasonality and bid changes

---
*Analysis conducted with Python (scipy, pandas). All statistical tests and corrections
documented in the accompanying notebooks: data_exploration.ipynb, statistical_analysis.ipynb,
power_analysis.ipynb.*
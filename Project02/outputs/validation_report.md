# MarketLane assignment validation

| Requirement and rubric component | Section | Evidence | Status |
|---|---|---|---|
| Business framing (15 rubric marks) | 1 | Exact five headings, decision and prediction question, KPIs, service decomposition, two rules and one model, capacity and costs | Pass |
| Data inspection and journey (15) | 2, 4, 5 | Ten-table inventory, field-level null and date audit, key and consistency checks, line arithmetic, session duplicate validation, six EDA plots, buyer transitions, cross-month fulfilment and source-verified journey | Pass |
| ER diagram | 2 | Publication ER diagram documents the ten tables, join keys and cardinalities | Pass |
| Grain, targets and eligible base (15) | 3, 8, 11 | Five illustrative rows, July window, strict registration eligibility, exactly 18 months, zero outcomes, three labels and independent monthly source reconciliation | Pass |
| Existing process and rule baseline (10) | 6, 7 | Attempts vs unique customers, coverage, mix, strictly prior issues, comparable follow-up window, cost, capacity, operational gap and frozen scoring rules | Pass |
| Hypotheses, cohorts and statistics (20) | 7, 10 | Eight hypotheses, distributions and all three outcomes for all candidates, chi-square and rank test with effect sizes, selection decisions and inference limitations | Pass |
| Feature engineering and leakage checks (15) | 9, 10 | Fourteen historical features, explicit timestamp and lookback rules, missing history treatment, five cutoff invariance checks and manual source calculations | Pass |
| Chronological modelling and evaluation (10) | 11 | Development-only preprocessing, full-rank check, VIF, converged Newton MLE, conventional and clustered inference, equation, ROC and overall/monthly metrics, calibration and two purchase benchmarks | Pass |
| Capacity-constrained comparison | 7, 11 | Identical service pool, up to 900 distinct customers per month, equal slots and costs, precision and lift | Pass |
| Deliverables and offline scope | Final section | Executed notebook based on starter, feature CSV, dictionary CSV and concise business summary. Original notebook and sources retained | Pass |

Training and holdout groups were assigned by order placement month using retrospectively complete labels. This follows the requested offline split. A simulation of a model actually fitted at October 1 would need to account for any September labels still maturing at that date. Prior-outreach comparisons are observational, the data are synthetic, and the holdout spans three months. The cutoff invariance checks cover a representative month with affected records. No numerical marks are assigned here.

## Execution evidence

All 18 code cells executed sequentially in a fresh Jupyter kernel, with two embedded chart outputs and no cell errors or warnings. Export checks confirmed 79,470 unique customer-months, including 63,870 training rows and 15,600 holdout rows, and 14 dictionary entries with six selected features. All five cutoff-invariance assertions and the manual source checks passed.

## Public repository packaging

The raw CSVs, full customer-month export and institutional assignment documents are excluded because public redistribution terms could not be verified. Authorized users can reproduce the exports with the local data pack. The repository copy of the notebook routes generated files to outputs/.

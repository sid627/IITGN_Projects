# MarketLane — Customer Purchase Prediction & Service Recovery

**232 more non-buyers identified at the same estimated outreach cost.** Across October–December 2025, ranking by model-estimated risk within the service-issue pool raised targeting precision from **63.5% to 72.1%**.

[Executed notebook](starter_notebook_completed.ipynb) · [Business summary](outputs/business_summary.md) · [Feature dictionary](outputs/feature_dictionary.csv) · [Validation report](outputs/validation_report.md) · [ER diagram](outputs/er_diagram.png)

## Business problem

MarketLane can make up to 900 service-recovery attempts per month at INR 300 per attempt. The project estimates the probability that a customer already registered at the start of the month will place an order that is eventually delivered. The proposed ranking uses non-purchase risk to prioritize outreach among customers with a documented service issue.

## Data and exploratory analysis

The synthetic course dataset contains 5,200 customers and ten linked tables covering accounts, orders, merchandise, delivery, support, feedback, app sessions and outreach. Source activity spans January 2024 through December 2025, with some later fulfilment events. The notebook checks key integrity, basket totals, missingness and duplicate ingestion before exploring purchase activity, late deliveries, outreach workload and a customer journey. It removed 372 exact duplicate sessions. In November–December 2024, 684 December buyers who skipped November had purchased before November.

## Modelling and validation

- **Customer-month grain.** 79,470 eligible customer-months across 18 prediction months. The binary target reflects at least one eventual delivery among orders placed in the prediction month. Order count and merchandise value were used as descriptive outcomes.
- **Point-in-time features.** Fourteen historical features cover purchasing, delivery, support, feedback, app activity and outreach. Availability timestamps enforce month-start cutoffs. For example, purchase status enters history after finalization, and a ticket resolved after the cutoff is still open at that cutoff. Five cutoff-invariance checks passed.
- **Hypothesis tests.** Development-only cohorts and a September 2025 snapshot tested purchase associations with known order counts (chi-square, Cramér’s V 0.118) and prior spend (Mann–Whitney U, rank-biserial 0.121). Both effect sizes were modest.
- **Logistic regression.** Statsmodels fitted an unregularized maximum likelihood model with Newton’s method using July 2024–September 2025. Six historical features and a missing-history indicator entered the fit. October–December 2025 formed the chronological holdout.

## Holdout results and recommendation

The model reached **0.650 ROC-AUC** versus **0.565** for prior order count. Brier score was **0.230**, compared with **0.247** for a constant development-rate forecast.

| October–December 2025 | Service rules | ML-assisted | Change |
|---|---:|---:|---:|
| Outreach slots | 2,700 | 2,700 | 0 |
| Actual non-buyers identified | 1,714 | 1,946 | **+232 (+13.5%)** |
| Targeting precision | 63.5% | 72.1% | **+8.6 percentage points** |
| Estimated cost | INR 810,000 | INR 810,000 | INR 0 |

The ML-assisted approach identified more non-buyers in each holdout month. Test the ranking against the service rules in a controlled outreach experiment before replacing them. Measure incremental fulfilled purchases and net value under the same capacity and cost assumptions.

The holdout covers only three months of synthetic data. Model discrimination was modest, and observed purchase rates exceeded the mean forecast in every holdout probability band. The offline gain measures non-buyer identification. Incremental sales, causal uplift and outreach ROI require experimental evidence.

## Reproduce the analysis

Python 3.11 was used with pandas, NumPy, Matplotlib, SciPy, Statsmodels, scikit-learn and Jupyter. Public redistribution terms for the raw CSVs, full derived dataset and course documents could not be verified. Authorized users can obtain the course pack from their instructor or course portal and follow the placement instructions in [data](data/README.md) and [docs](docs/README.md).

From `Project02/`, use an active Python 3.11 environment:

```shell
python -m pip install -r requirements.txt
python -c "import nbformat; from nbclient import NotebookClient; p='starter_notebook_completed.ipynb'; n=nbformat.read(p, as_version=4); NotebookClient(n, timeout=240, kernel_name='python3').execute(); nbformat.write(n, p)"
```

The notebook uses relative paths. It reads the authorized CSVs from `data/` and regenerates the full customer-month dataset, feature dictionary and business summary in `outputs/`. The public notebook already includes the executed tables, figures and final business recommendation.

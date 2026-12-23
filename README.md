# NHS A&E performance through winter

How did emergency departments cope between October 2025 and March 2026? Across **121 providers** reporting Type 1 activity in all six months, four-hour performance fell to **57.0% in January** and recovered to **63.9% in March**.

[National dashboard](reports/National-overview.png) · [Trust dashboard](reports/Trust-drill-down.png) · [SQL results](reports/sql_answers.md) · [Automated checks](https://github.com/auwalmusa/nhs-ae-performance-analysis/actions/workflows/verify.yml)

## What changed in January?

The providers recorded 71,517 waits of at least 12 hours from the decision to admit. December recorded 50,789 and February 54,649. Type 1 attendances were similar in December and January. The two measures cover different stages of care. Monthly totals alone cannot establish the cause of the increase in long waits.

![Power BI overview showing national and regional winter performance](reports/National-overview.png)

### Trust comparison

Use the trust view to compare the change from October to January with the recovery from January to March. The [SQL results](reports/sql_answers.md) show the monthly figures and percentage point changes for each trust in the ranking.

![Power BI view of individual providers and winter performance rankings](reports/Trust-drill-down.png)

The repository includes these two Power BI screenshots. The Python and SQL commands below rebuild the underlying analysis. The editable Power BI file is separate.

## Reproduce the analysis

Use Python 3.12 in a clean environment. Start in the repository root.

```shell
python -m pip install -r requirements.txt
python -m pytest -q
python run_pipeline.py
python run_analysis.py
```

| Step | What to check |
| --- | --- |
| [Cleaning and derivation tests](tests/test_pipeline.py) | Eight tests cover exclusions, period parsing, performance and trend eligibility. |
| [Pipeline](run_pipeline.py) | Six aggregate rows are excluded from 1,190 input rows, leaving [1,184 provider records](data/clean/ae_monthly_clean.csv). See the [validation report](data/clean/validation_report.txt). |
| [DuckDB queries](sql/analysis_questions.sql) | Five questions produce the [results tables](reports/sql_answers.md). Providers tied on deterioration may appear in either order. |

## Data and definitions

NHS England publishes the [monthly provider files](https://www.england.nhs.uk/statistics/statistical-work-areas/ae-waiting-times-and-activity/) under the Open Government Licence. The [raw files](data/raw) are included. The [analysis plan](BUSINESS_PROBLEM.md) explains the population, exclusions and definitions.

For a new reporting period, record the source files and revisions, rerun the checks and compare the provider population before updating the charts.

Auwal Musa, PhD · [Analytics portfolio](https://auwalmusa.github.io/) · [LinkedIn](https://www.linkedin.com/in/auwal-musa/)

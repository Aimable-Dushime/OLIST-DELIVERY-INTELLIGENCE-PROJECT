# Olist Delivery Intelligence
### Delivery performance, customer experience and operational priorities
**Aimable DUSHIME** · [GitHub](https://github.com/Aimable-Dushime) · [LinkedIn](https://www.linkedin.com/in/aimabledushime)

![Executive dashboard](reports/figures/dashboard_exec.png)

## View the project
- **Dashboard:** Download and open [Olist_Dashboard.html](dashboard/Olist_Dashboard.html) in a browser. It works offline, with three views, purchase-year filters, plotted-value tooltips and expandable state/review tables.
- **Finished report:** [Six-page analysis and recommendations](reports/Analysis_Report.pdf).
- **Notebook:** [Executed Python/SQL analysis with results and comments](notebooks/Olist_Analysis.ipynb).
- **Prepared datasets:** [Cleaned CSV files](data/processed).

GitHub displays source HTML, not the rendered dashboard. For a live portfolio page, enable **Settings → Pages → Deploy from a branch → main / root**. The supplied `index.html` is self-contained. GitHub will provide the site address after deployment.

## Business problem
Where should an e-commerce operations team investigate delays first, and what does the customer-review evidence suggest? This project follows delay volume, reliability, sales mix and the quality of the underlying data before proposing an operational pilot.

## Verified results
| Measure | Result |
|---|---:|
| Orders | 99,441 |
| Eligible delivered orders | 96,470 |
| Late orders | 6,534 |
| Late rate | 6.77% |
| Delivered merchandise value | BRL 13,221,498.11 |
| Low-review share: late / on time | 62.42% / 9.27% |
| Temporal-test ROC-AUC | 0.691 |
| Top-decile risk lift | 1.65× |

Late means actual delivery **calendar date** is after the promised date. Only known, valid delivered outcomes enter that denominator. Low reviews are scores 1–2, among reviewed eligible deliveries using the latest review per order. Merchandise excludes freight and is not net revenue or profit.

## Analysis and recommendations
- Prioritize **absolute delay workload** alongside rate; destination-state comparisons use explicit denominators.
- The review gap is a customer-experience warning, **not proof of causality**.
- Investigate seller/item/route mix before attributing a delay to geography.
- Test a limited communication intervention against randomized controls; measure satisfaction, response rates and contact costs.
- Keep missing dates and payment reconciliation exceptions visible instead of forcing values to match.
- Use the model as a modest experimental ranking baseline, not production-ready automatic alerts. Calibration, drift, selection bias and label maturity need further work.

## Dashboard views
### Delivery & reviews
![Delivery dashboard](reports/figures/dashboard_delivery.png)
### Quality & priorities
![Quality dashboard](reports/figures/dashboard_quality.png)

The working dashboard is a browser-based HTML/CSS report. It is not a Power BI screenshot or PBIX. Power Query, DAX, a theme and a native-report build guide are included separately in `powerbi/`; those materials have not been executed in Power BI Desktop.

## Workflow
1. Download and hash the nine original Kaggle CSV files.
2. Normalize types/text and profile missing values; remove exact duplicates.
3. Use SQL window functions and explicit table grains to clean reviews/items/payments.
4. Aggregate item and payment facts separately; avoid join multiplication.
5. Validate keys, foreign links, date labels and item-to-order monetary reconciliation.
6. Analyze operational and review outcomes; train a chronological logistic baseline.
7. Generate the dashboard, result tables, report and portfolio previews.

## Reproduce
Python 3.11+; use a virtual environment. `requirements-tested.txt` records the exact versions used for the delivered baseline; `requirements.txt` provides compatible ranges.
```bash
pip install -r requirements-tested.txt
python src/download_data.py
python src/pipeline.py
python src/train_model.py
python src/build_dashboard.py
python -m pytest -q
```
The package already includes prepared CSVs and results; no download is required to view the dashboard or report. If Kaggle's public endpoint is blocked, download manually and extract the nine CSVs into `data/raw/`.

`src/build_dashboard.py` rebuilds the browser dashboard and the print-ready HTML report. Open `reports/Analysis_Report.html` in a browser and print to PDF, with backgrounds enabled and A4 paper, to update the PDF. The delivered PDF has already been generated and checked.

Four automated data/model tests pass. The dashboard has been checked across **all 12 view/year combinations**, desktop/mobile layouts and expandable state tables. Detailed results are in `reports/dashboard_verification.json`.

## Files
```text
index.html       GitHub Pages dashboard
 dashboard/      Offline dashboard file
 reports/        Finished PDF, charts, result tables and audit evidence
 notebooks/      Executed analysis, outputs and interpretation
 data/processed/ Cleaned relational tables and analytical facts
 src/ + sql/     Reproducible Python and SQL pipeline
 tests/          Grain, totals, dates, foreign-link and model checks
 powerbi/        Optional native Power BI build materials
 social/         LinkedIn post drafts
 docs/           Concise technical notes and publishing guide
```
Raw CSVs and the rebuildable SQLite database are excluded to keep the repository lightweight. The largest prepared CSV is approximately 32.5 MB, so use local Git rather than browser uploads for the complete repository.

## Source and limitations
[**Brazilian E-Commerce Public Dataset by Olist — Kaggle**](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce). Historical Brazilian marketplace records, primarily 2016–2018. License: **CC BY-NC-SA 4.0**; retain attribution and noncommercial/share-alike conditions. See [LICENSE](LICENSE).

Purchase-year filters are cohort filters; edge months and unresolved outcomes may be incomplete. Reviews are selectively observed. No costs, commissions, treatment outcomes, realized savings or profit are supplied. The ML split follows purchase date and is not a fully point-in-time, matured-label backtest. This is a self-directed portfolio analysis, not an Olist client engagement or production deployment.

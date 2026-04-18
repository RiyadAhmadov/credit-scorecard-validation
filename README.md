# Credit Scorecard Model Validation Framework

A production-ready, end-to-end model validation report built with **Quarto** and **Python**.  
Covers all major validation dimensions required by regulatory and internal risk frameworks (Basel II/III, SR 11-7).

> **All code runs on synthetic data out of the box.** No real customer records are included.  
> Plug in your own dataset by following the instructions in [Getting Started](#getting-started).

---

## Live Demo

> Render the report locally (see below) — a fully interactive HTML output is produced.

---

## Validation Methods Covered

| # | Method | What it measures |
|---|--------|-----------------|
| 1 | **ROC AUC** | Overall & time-based discrimination power |
| 2 | **Gini Coefficient** | Rank-ordering ability (2×AUC − 1) |
| 3 | **KS Statistic** | Maximum separation between good/bad distributions |
| 4 | **Decile Analysis** | Bad-rate monotonicity across score bands |
| 5 | **Calibration** | Alignment of predicted vs actual default rates |
| 6 | **PSI** | Population Stability Index — score drift detection |
| 7 | **Score Band Distribution** | Score concentration & shift over time |
| 8 | **Vintage Analysis** | Cohort-based bad-rate evolution |
| 9 | **Lift & Cumulative Gains** | Business value of model ranking |
| 10 | **Scorecard Points** | Log-odds scaling & trend analysis |

All metrics are computed **overall**, **monthly**, and **quarterly**, with fully interactive Plotly charts.

---

## Project Structure

```
credit-scorecard-validation/
│
├── model_validation_portfolio.qmd   # Main Quarto report
├── data/
│   └── .gitkeep                     # Put your data here (git-ignored)
├── README.md
└── .gitignore
```

---

## Getting Started

### 1. Prerequisites

```bash
# Python 3.9+
pip install pandas numpy plotly scikit-learn openpyxl

# Quarto CLI — https://quarto.org/docs/get-started/
```

### 2. Clone & render

```bash
git clone https://github.com/<your-username>/credit-scorecard-validation.git
cd credit-scorecard-validation

quarto render model_validation_portfolio.qmd
```

The output `model_validation_portfolio.html` will open in your browser.

### 3. Use your own data

In the `dataset-import` chunk, replace the synthetic generator with your file:

```python
# Replace this block ↓
check_info = pd.read_excel("data/your_data.xlsx")
```

Your DataFrame must contain these columns:

| Column | Type | Description |
|--------|------|-------------|
| `score_at_loan_time` | `float` | Model score / PD probability (0–1) |
| `loan_delay_hist` | `int` | Default label (1 = bad, 0 = good) |
| `score_date` | `datetime` | Date the score was generated |
| `createtime` | `datetime` | Loan origination date |
| `CustomerId` | `int/str` | Unique customer ID |
| `IdentityNumber` | `str` | Unique identity key (for deduplication) |

For PSI, also provide an OOT reference file in the `psi-setup` chunk:

```python
md = pd.read_csv("data/oot_reference.csv")
# Must contain a 'model_score' column
```

---

## Key Features

- **Zero dependencies on proprietary data** — synthetic generator built in
- **Fully interactive charts** — Plotly with dropdowns, sliders, animations
- **Single-file HTML output** — `embed-resources: true`, easy to share or host on GitHub Pages
- **Consistent design system** — shared color palette, `base_layout()` helper, KPI cards
- **Regulatory-aligned structure** — follows SR 11-7 / Basel validation dimensions

---

## Extending the Report

The framework is modular — each section is an independent chunk.  
Common extensions:

- **Champion/Challenger comparison** — add a second score column and run all metrics in parallel
- **Feature-level stability** — add PSI per input variable
- **Threshold optimisation** — extend Section 2.4 with cost-matrix analysis
- **Automated alerts** — wrap KPI calculations in threshold checks that render coloured callouts

---

## Tech Stack

| Tool | Purpose |
|------|---------|
| [Quarto](https://quarto.org) | Reproducible report framework |
| [Plotly](https://plotly.com/python/) | Interactive visualisations |
| [scikit-learn](https://scikit-learn.org) | ROC, calibration metrics |
| [pandas / numpy](https://pandas.pydata.org) | Data wrangling |

---

## License

MIT — free to use, adapt, and redistribute with attribution.

---

## Author

Built as a portfolio project demonstrating production-grade model risk management practices.  
Feel free to open an issue or PR if you find a bug or want to contribute a new validation method.

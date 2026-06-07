# Café Business Analysis

An exploratory data analysis (EDA) of point-of-sale transaction data from a real
multi-location café business. The project covers the full workflow — consolidating
raw data, cleaning and validating it, engineering features, and analysing the
business across revenue, transactions, discounts, daily activity, service types,
staff, and payment methods — and closes with a consolidated set of findings and
recommendations.

> **A note on the data**
> The dataset is **not included** in this repository for privacy reasons. All
> names and identifiers in the original data were anonymised, and the raw files
> are intentionally kept out of the repo. The notebook is therefore meant to be
> **read with its saved outputs** rather than re-run.

## Viewing the notebook

The notebook renders directly on GitHub with all of its figures. If GitHub is slow
to render it (the file is large), open it through nbviewer instead:

`https://nbviewer.org/github/<your-username>/<repo-name>/blob/main/cafe_business_analysis.ipynb`

## What's inside

- **Data preparation** — merging four per-location sources, column-by-column cleaning,
  consistency checks (uniqueness, monetary precision, an accounting identity), and
  fuzzy de-duplication of staff names.
- **Revenue analysis** — cumulative revenue and milestones, monthly/weekly/daily
  trends, weekday-vs-weekend effects, and cross-location revenue correlation.
- **Transaction-level analysis** — the distribution and concentration of spending,
  and how it contributes to total revenue.
- **Discount analysis** — discount rates and an inference-based estimation of the
  discount types present in the data.
- **Daily activity, service types, staff, and payments** — operational patterns by
  time of day and location, plus a cashier-activity view of staff.
- **Conclusion** — an executive summary with consolidated recommendations and open
  questions.

## Tech stack

Python · pandas · NumPy · Matplotlib · RapidFuzz · Jupyter

## Running it yourself (optional, requires the data)

```bash
# with conda
conda env create -f environment.yml
conda activate cafe-analysis

# or with pip
pip install -r requirements.txt
```

The notebook expects the raw per-location CSVs under `data/` and writes figure
exports to `plots/`. Both folders are git-ignored.

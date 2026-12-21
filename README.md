# Agriculture Crop Production Prediction in India 🌾

Data cleaning and preparation project for Indian crop production data,
built during the Upskill internship with Unicoverage Technologies. The
notebook loads five CSV datasets covering production, area, yield, costs,
agricultural indices, and crop varieties; cleans each one; and produces a
merged, analysis-ready dataset.

## What's in this repo

- `notebooks/Agri_Analysis.ipynb` — the analysis notebook (cleaning,
  merging, and feature engineering; see below).
- `data/` — the five source CSVs plus the generated `cleaned_data.csv`.
- `requirements.txt` — Python dependencies.

## Datasets

All datasets are included in `data/`:

| File | Contents |
| --- | --- |
| `datafile.csv` | Agricultural indices (2004–2012) |
| `datafile (1).csv` | Costs and yields by crop/state |
| `datafile (2).csv` | Production, yield, and area (2006–2011) |
| `datafile (3).csv` | Crop varieties and recommended zones |
| `produce.csv` | Production by crop/state (2005–2014) |
| `cleaned_data.csv` | Output of the notebook: costs merged with crop varieties |

## What the notebook does

1. **Loads** the five source CSVs with pandas.
2. **Cleans each dataset**, including:
   - Replacing `'NA'` placeholders with proper missing values.
   - Transposing `produce.csv` so years are rows and crops are columns,
     then converting values to numeric.
   - Melting `datafile (2).csv` to long format and pivoting it back into
     separate Production, Area, and Yield columns per crop/year.
   - Melting `datafile.csv` into Crop / Year / Index rows.
   - Standardizing column names and crop names (e.g. `ARHAR` →
     `Pigeon Pea`, `GRAM` → `Chickpea`) so datasets can be joined.
3. **Handles missing values** — drops merged rows missing yield, drops
   sparse production rows, and fills missing variety/zone fields.
4. **Detects outliers** — box plot of Production, then clips Production
   at the 99th percentile.
5. **Feature engineering** — calculated yield (`Production / Area`),
   foodgrain production growth rate, fiscal-to-calendar year
   standardization, and average yield per crop.
6. **Merges and saves** — left-joins costs with crop varieties on `Crop`
   and writes the result to `data/cleaned_data.csv`, then re-reads it to
   verify structure and dtypes.

## Setup

```bash
git clone https://github.com/shadinmc/Agri-Crop-Prediction-India.git
cd Agri-Crop-Prediction-India
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
pip install jupyter         # not in requirements.txt
jupyter notebook notebooks/Agri_Analysis.ipynb
```

Run the notebook from the `notebooks/` directory — it loads data via
relative paths (`../data/...`) and writes `../data/cleaned_data.csv`.

## Tools

Python, pandas, NumPy, Matplotlib, Seaborn, scikit-learn, statsmodels
(see `requirements.txt`).

## Status and next steps

- The committed notebook covers data cleaning, merging, and feature
  engineering. `LinearRegression` (scikit-learn) and `ARIMA`
  (statsmodels) are imported but modeling/forecasting cells are not yet
  included; `xgboost` is listed in `requirements.txt` but not used.
- Planned: exploratory analysis with documented insights, then
  production forecasting (e.g. Linear Regression / ARIMA) with
  evaluation metrics reported from actual runs.

## License

MIT — see [LICENSE](LICENSE).

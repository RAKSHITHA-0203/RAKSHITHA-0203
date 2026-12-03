# Zomato Bengaluru Restaurant Rating Analysis

A reproducible, modular exploratory data analysis (EDA) project for studying
Bengaluru restaurant ratings, customer engagement, cuisine preferences, pricing,
and location-level patterns.

> **Dataset status:** The source data is not included or downloaded. No dataset
> statistics, charts, or business findings have been generated yet. Supply an
> authorized local CSV to run the analysis.

## Business problem

Restaurant operators and analysts may want to understand how customer ratings,
votes, listed prices, cuisines, locations, and service options vary across
restaurant records. This project provides a transparent workflow for exploring
those patterns in a dated Bengaluru dataset. It describes associations only;
it does not establish that one factor causes another.

## Objectives

- Inspect the supplied dataset's records, columns, data types, missing values,
  and duplicate records.
- Clean ratings, costs, votes, and text values without turning invalid or
  missing values into invented data.
- Compare ratings and engagement across locations, cuisines, cost ranges, and
  available service options.
- Generate clear PNG visualizations from the cleaned local data.
- Keep data loading, cleaning, analysis, and plotting reusable and testable.

## Dataset source and limitations

The suggested source is Kaggle's
[Zomato Bangalore Restaurants dataset](https://www.kaggle.com/datasets/himanshupoddar/zomato-bangalore-restaurants)
by Himanshu Poddar. The dataset description says its data reflects Zomato as of
15 March 2019. It is historical and is **not live Zomato data**. Kaggle access
may require an account.

The Kaggle page identifies the data files as © the original authors and says
that the underlying data is owned by Zomato Media Pvt. Ltd.; it does not offer a
permissive dataset license. Review applicable terms and permissions before
downloading or using the data. The project does not scrape Zomato, redistribute
the CSV, or claim rights to the data. See [data/README.md](data/README.md) for
local setup details. Raw CSV and archive files are excluded from Git.

### Expected input

Put an authorized CSV at `data/zomato.csv`. The scripts normalize column names
and adapt to available fields; they do not assume every optional field exists.
Known examples include `name`, `rate`/`rating`, `votes`,
`approx_cost(for two people)`, `location`, `listed_in(city)`, `cuisines`,
`online_order`, and `book_table`. Rating analysis requires a usable `rate` or
`rating` column. Other analyses are skipped when the relevant fields or usable
observations are absent.

## Tools

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Jupyter Notebook

## Project structure

```text
zomato_rating_analysis/
├── data/
│   └── README.md
├── notebooks/
│   └── restaurant_rating_analysis.ipynb
├── visualizations/
│   └── .gitkeep
├── src/
│   ├── __init__.py
│   ├── data_loading.py
│   ├── data_cleaning.py
│   ├── exploratory_analysis.py
│   └── visualization.py
├── tests/
│   ├── test_data_cleaning.py
│   └── test_exploratory_analysis.py
├── main.py
├── requirements.txt
├── .gitignore
└── README.md
```

## Cleaning methodology

- Normalize column names to lowercase `snake_case`; retain recognizable
  meanings such as `rate` → `rating` and the two-person cost field →
  `cost_for_two`.
- Trim surrounding whitespace, convert blank text to missing values, and
  standardize location/cuisine case for grouping.
- Remove exact duplicate rows and report how many were removed. If a `name`
  column is present, rows missing a name are excluded and counted; no other
  broad row deletion is performed.
- Parse ratings from numeric values and strings such as `4.2/5`. Values such
  as `NEW`, `-`, blanks, and `Not rated` remain missing. When a denominator is
  present, the most common explicit denominator defines the rating scale;
  inconsistent denominators are normalized to that scale and reported.
  Without an explicit denominator, the maximum observed non-negative rating
  is only an observed-scale estimate, not proof of the source's intended scale.
  Values outside the selected scale become missing.
- Parse one cost amount from currency-formatted text; ranges or ambiguous
  values remain missing. Negative costs and negative votes become missing;
  missing costs/votes are not imputed.
- Normalize yes/no values for online ordering and table booking, while keeping
  unknown categories visible rather than forcing them into either group.

The cleaning report records row removals, remaining missing values, inferred
rating scale, and rating-scale exceptions.

## Analysis

When a compatible dataset is supplied, the scripts calculate:

- Record counts, unique restaurant names and locations where available,
  missingness, data types, and duplicate counts.
- Rating distribution and summary statistics, plus rating categories defined
  relative to the selected scale: `<40%`, `40–<60%`, `60–<80%`, `80–<90%`,
  and `>=90%`.
- Top-rated restaurant **records** with at least 100 votes. This is a practical
  minimum-engagement filter to avoid elevating records with very few votes; it
  is not a statistical guarantee of reliability.
- Location and cuisine rating tables requiring at least 10 records with valid
  ratings per group. Multi-cuisine rows are split into individual cuisines for
  those comparisons; tables also distinguish total records from rated records.
- Cost distribution and comparisons across dataset-specific cost quartiles.
- Vote/rating association and highest-vote records. Correlation is descriptive,
  can be affected by skew and missingness, and does not imply causation.
- Online-order and table-booking group comparisons, only when those columns
  exist. Group sizes are included in analysis tables.

## Visualizations

The runner saves high-resolution PNGs in `visualizations/` when the required
data is available: rating histogram and category counts; top-rated records;
average ratings by location and cuisine; common cuisines; cost distribution and
cost-category ratings; votes versus ratings; online-order and table-booking
rating comparisons; and a numeric correlation heatmap. Charts are skipped
rather than emitted empty when the needed data is unavailable.

## Actual key findings

**Not available yet.** The workspace contained no dataset, so no numerical
analysis was executed. This README intentionally makes no claims about which
locations, cuisines, or service types perform best. Once data is supplied,
`main.py` prints computed summaries and data-backed observations; the notebook
shows the same reusable analysis results.

## Setup and run (Windows)

From the project directory:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

Place the authorized CSV at `data\zomato.csv`, then run:

```powershell
python main.py
```

To pass a different input path:

```powershell
python main.py --input "C:\path\to\authorized_restaurant_data.csv"
```

To run the notebook:

```powershell
jupyter notebook notebooks\restaurant_rating_analysis.ipynb
```

The notebook expects to be launched with this project as the current working
directory. It calls the same loading, cleaning, analysis, and visualization
functions used by the command-line runner.

Run the focused checks with:

```powershell
python -m unittest discover -s tests
```

## Limitations

- The suggested dataset is historical (March 2019); current restaurant
  offerings and customer preferences may differ.
- Dataset access and use are subject to the source platform and rights holder;
  this project does not grant data rights.
- Ratings and vote counts may have selection, reporting, and popularity biases.
- The 100-vote and 10-valid-rating cutoffs are practical filters, not guarantees of
  representativeness or statistical significance.
- Cost quartiles are relative to the supplied data and do not represent fixed
  market-wide price bands.
- Observational comparisons and correlations do not prove causation.
- A location/name in a dataset is a restaurant record, not necessarily a
  unique restaurant business or brand.

## Future improvements

- Add a data dictionary and source-specific quality checks after an authorized
  dataset version has been selected.
- Add confidence intervals and sensitivity analysis for group thresholds.
- Explore temporal comparisons if compatible, licensed snapshots become
  available.
- Add a dashboard or geographic mapping when appropriate coordinates and usage
  rights are available.

## Author

**Rakshitha A J** — Data Analytics, AI/ML

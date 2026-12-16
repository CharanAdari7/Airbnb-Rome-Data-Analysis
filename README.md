# Airbnb Data Analysis – Rome

An exploratory data analysis (EDA) project examining Airbnb listings in Rome, Italy. The project covers data cleaning, missing-value analysis, outlier investigation, feature engineering, descriptive statistics, visualisation, neighbourhood comparisons, availability patterns, and host-market concentration.

## Project overview

The original dataset contains **292,802 listings across seven cities**. This project filters the dataset to Rome and analyses **37,652 listings** across **15 neighbourhoods**.

### Objectives

- Inspect and clean the Rome subset while preserving useful records.
- Investigate missing values and statistical outliers.
- Create useful analytical features.
- Compare prices, room types, availability, and minimum-night requirements.
- Explore geographic and neighbourhood-level listing patterns.
- Examine host distribution and listing concentration.

## Dataset

The source file used in the notebook is `airbnb_top_cities.csv`.

The original dataset includes listings from:

| City | Listings |
|---|---:|
| London | 96,871 |
| Paris | 81,853 |
| Rome | 37,652 |
| Bangkok | 28,806 |
| Barcelona | 19,410 |
| Sydney | 17,730 |
| Amsterdam | 10,480 |
| **Total** | **292,802** |

The analysis focuses on Rome only.

> The dataset's price currency was not independently verified. Price values are therefore described as **dataset units**, not euros or another currency.

## Tools and libraries

- Python
- Google Colab / Jupyter Notebook
- pandas
- NumPy
- Matplotlib
- Seaborn

## Methodology

1. **Load and inspect data** – read the source CSV, inspect columns, data types, and city distribution.
2. **Filter Rome listings** – create a separate Rome DataFrame.
3. **Assess data quality** – examine missing values and duplicate rows/listing IDs.
4. **Clean data** – remove the fully missing `neighbourhood_group` column, fill missing host names with `Unknown`, fill missing `reviews_per_month` with zero where the listing has no reviews, and fill missing license values with `Not Provided`.
5. **Investigate outliers** – use the interquartile range (IQR) method on price, minimum nights, number of reviews, and reviews per month. Potential outliers were flagged and investigated rather than automatically deleted.
6. **Engineer features** – calculate estimated minimum booking cost, availability percentage, review presence, and host listing category.
7. **Explore and visualise** – analyse room type, prices, neighbourhoods, availability, minimum nights, correlations, geographic coordinates, and host concentration.
8. **Validate and export** – check row/column counts, duplicates, and remaining missing values, then export the cleaned Rome dataset.

## Data-cleaning decisions

The final analytical dataset contains **37,652 rows and 27 columns**.

| Field | Missing values | Treatment |
|---|---:|---|
| `price` | 4,088 | Retained as missing; listings were not discarded or assigned invented prices. |
| `last_review` | 5,397 | Retained as missing; all these listings had zero reviews, so no review date was fabricated. |
| `license` | 3,063 originally | Filled with `Not Provided`. |
| `host_name` | 8 originally | Filled with `Unknown`. |
| `reviews_per_month` | 5,397 originally | Filled with zero for listings with no reviews. |
| `neighbourhood_group` | 37,652 | Dropped because it was entirely missing in the Rome subset. |

There were **zero exact duplicate rows** and **zero duplicate listing IDs** in the Rome subset.

### Outlier handling

IQR-based flags were added for:

- `price_outlier`
- `minimum_nights_outlier`
- `number_of_reviews_outlier`
- `reviews_per_month_outlier`

Potential outliers were retained in the dataset because extreme values are not automatically data errors. They were investigated and flagged so that later analysis can treat them carefully.

## Feature engineering

Four analytical columns were added:

- `estimated_minimum_booking_cost` = `price × minimum_nights`
- `availability_percentage` = `availability_365 ÷ 365 × 100`
- `has_reviews` = whether `number_of_reviews` is greater than zero
- `host_listing_category` = host grouped by number of listings (single, 2–5, 6–10, or more than 10)

`estimated_minimum_booking_cost` remains missing when `price` is missing. It is a derived estimate, not a confirmed amount paid by a guest.

## Key findings

### Room-type mix

| Room type | Listings | Share |
|---|---:|---:|
| Entire home/apt | 28,294 | 75.15% |
| Private room | 8,887 | 23.60% |
| Hotel room | 370 | 0.98% |
| Shared room | 101 | 0.27% |

Entire homes account for about three-quarters of listings.

### Price patterns

Among listings with a valid price (33,564):

- Mean price: **197.33 dataset units**
- Median price: **133 dataset units**
- 75th percentile: **195.25 dataset units**
- 95th percentile: **426 dataset units**

The distribution is strongly right-skewed, so the median is generally more representative of a typical listing than the mean.

Median prices by room type:

| Room type | Median price (dataset units) |
|---|---:|
| Entire home/apt | 141 |
| Hotel room | 139 |
| Private room | 105 |
| Shared room | 45 |

### Neighbourhood patterns

- `I Centro Storico` contains **18,563 listings**, or **49.30%** of all Rome listings.
- It has the highest neighbourhood median price: **173 dataset units**.
- `VI Roma delle Torri` has the lowest neighbourhood median price: **74 dataset units**.
- The top five neighbourhoods by listing count contain approximately **77.38%** of listings.

### Reviews and availability

- Listings with reviews: **32,255 (85.67%)**.
- Listings without reviews: **5,397 (14.33%)**.
- Mean availability: **216.34 days**.
- Median availability: **249 days**.
- Listings available all 365 days: **709 (1.88%)**.

### Correlation

The strongest correlation in the selected numerical-variable heatmap was between `number_of_reviews` and `reviews_per_month` (**0.564**, moderate positive). Price and availability had a correlation of **0.026**, indicating almost no linear relationship in this dataset. Correlation does not imply causation.

### Host concentration

There are **20,523 unique hosts** managing 37,652 listings.

| Host category | Hosts | Listings |
|---|---:|---:|
| Single listing | 15,167 | 15,167 |
| 2–5 listings | 4,552 | 12,495 |
| 6–10 listings | 528 | 3,815 |
| More than 10 listings | 276 | 6,175 |

The top 20 hosts together manage approximately **4.20%** of Rome listings. Pareto analysis found that 3,527 hosts (17.19% of hosts) account for 50% of listings.

## Repository structure

Suggested GitHub repository layout:

```text
airbnb-rome-data-analysis/
├── Airbnb_Rome_Data_Analysis.ipynb
├── Rome_Airbnb_Cleaned_Dataset.csv
├── README.md
└── requirements.txt
```

The original source dataset (`airbnb_top_cities.csv`) is not included here. Add it separately only if you have permission to redistribute it. Otherwise, explain how to obtain the source dataset.

## Run the notebook

1. Open `Airbnb_Rome_Data_Analysis.ipynb` in Google Colab or Jupyter Notebook.
2. Obtain the source file `airbnb_top_cities.csv`.
3. Upload the CSV to the notebook runtime, or update the file path in the loading cell.
4. Run the notebook cells in order.
5. The final cleaned dataset is exported as `Rome_Airbnb_Cleaned_Dataset.csv`.

## Requirements

A minimal `requirements.txt` can contain:

```text
pandas
numpy
matplotlib
seaborn
jupyter
```

Google Colab already provides many of these libraries.

## Limitations

- The analysis is observational and describes the supplied dataset; it does not establish causal relationships.
- The dataset's price currency and precise price basis were not independently verified.
- Availability is the dataset's `availability_365` field and should not be interpreted as confirmed real-time availability.
- Missing prices were retained, so price analyses use only listings with valid prices.
- Outlier flags identify statistical extremes, not necessarily incorrect records.
- Small room-type/neighbourhood groups can produce unstable summary statistics.

## Final validation

The final exported Rome dataset was validated with:

- **37,652 rows**
- **27 columns**
- **0 duplicate rows**
- **0 duplicate listing IDs**
- Remaining missing values limited to `price`, `last_review`, and the derived `estimated_minimum_booking_cost`, as described above.

---

*Project completed as an exploratory data analysis of Airbnb listings in Rome.*
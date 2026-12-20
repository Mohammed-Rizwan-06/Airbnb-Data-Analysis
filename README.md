<div align="center">

# 🏙️ Airbnb NYC Listings — Exploratory Data Analysis

**End-to-end data cleaning, statistical profiling and visual storytelling on 100K+ Airbnb listings in New York City.**

![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Wrangling-150458?logo=pandas&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-Visualization-4C72B0)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

[📓 Notebook](Airbnb_DataScience_Project.ipynb) · [📘 Full Documentation](docs/DOCUMENTATION.pdf) · [📊 Visuals](visuals/)

</div>

---

## 📌 Table of Contents
1. [Project Overview](#-project-overview)
2. [Business Questions](#-business-questions)
3. [Dataset](#-dataset)
4. [Tech Stack](#-tech-stack)
5. [Data Cleaning Workflow](#-data-cleaning-workflow)
6. [Key Findings & Visual Insights](#-key-findings--visual-insights)
7. [Data Quality Observations](#-data-quality-observations)
8. [Recommendations](#-recommendations)
9. [Limitations & Next Steps](#-limitations--next-steps)
10. [Repository Structure](#-repository-structure)
11. [How to Run](#-how-to-run)
12. [Author](#-author)

---

## 🎯 Project Overview

Short-term rental platforms generate large, messy, real-world data. This project takes a raw Airbnb dataset of **102,599 NYC listings across 26 columns** and turns it into a clean, analysis-ready table, then answers five core business questions about **pricing, supply, geography and guest activity** using descriptive statistics and visual analytics.

**What this project demonstrates**

| Skill | Evidence in this project |
|---|---|
| Data cleaning | Type conversion, currency parsing, targeted imputation, de-duplication, column pruning |
| Data profiling | Missing-value audit, descriptive statistics (mean / median / std), outlier and anomaly detection |
| Exploratory analysis | Univariate and bivariate analysis across price, room type, borough and time |
| Visualization | Histogram + KDE, count plots, box plots, time-series line chart (Seaborn / Matplotlib) |
| Analytical judgement | Documented data-quality risks, honest limitations, and concrete next steps |

---

## ❓ Business Questions

1. What is the **distribution of listing prices**?
2. How are **room types** distributed?
3. How are listings distributed across **neighbourhood groups (boroughs)**?
4. What is the **relationship between price and room type**?
5. How does **review activity change over time**?

---

## 🗂️ Dataset

| Attribute | Detail |
|---|---|
| File | `data/airbnb_dataset.csv` |
| Raw size | 102,599 rows × 26 columns (~36 MB) |
| After cleaning | **101,410 rows × 24 columns** |
| Geography | New York City (Manhattan, Brooklyn, Queens, Bronx, Staten Island) |
| Granularity | One row per listing |

**Column groups**

- **Listing:** `id`, `NAME`, `room type`, `Construction year`, `instant_bookable`, `cancellation_policy`
- **Host:** `host id`, `host name`, `host_identity_verified`, `calculated host listings count`
- **Location:** `neighbourhood group`, `neighbourhood`, `lat`, `long`, `country`, `country code`
- **Pricing:** `price`, `service fee`, `minimum nights`
- **Activity:** `number of reviews`, `last review`, `reviews per month`, `review rate number`, `availability 365`
- **Dropped (unusable):** `house_rules` (51% missing, free text), `license` (>99.9% missing)

> 📎 Full data dictionary: [docs/DOCUMENTATION.pdf](docs/DOCUMENTATION.pdf) (Section 3)

---

## 🛠️ Tech Stack

`Python` · `Pandas` · `NumPy` · `Seaborn` · `Matplotlib` · `Jupyter Notebook`

---

## 🧹 Data Cleaning Workflow

| # | Step | Action | Impact |
|---|---|---|---|
| 1 | **Date parsing** | Converted `last review` from text to `datetime` (`errors='coerce'`) | Enables time-series analysis |
| 2 | **Missing values** | `last review` → filled with the earliest date in the data; `reviews per month` → `0` | 15,893 / 15,879 gaps handled (listings with no reviews) |
| 3 | **Incomplete records** | Dropped rows missing `NAME` or `host name` | 648 rows removed |
| 4 | **Column pruning** | Dropped `house_rules` and `license` | 26 → 24 columns |
| 5 | **Currency parsing** | Stripped `$` and `,` from `price` and `service fee`, cast to `float` | Numeric price analysis possible |
| 6 | **De-duplication** | `drop_duplicates()` | 541 duplicate listings removed |
| — | **Result** | | **102,599 → 101,410 rows (−1.2%)** |

---

## 📊 Key Findings & Visual Insights

### 1️⃣ Distribution of Listing Prices
![Price Distribution](visuals/01_price_distribution.png)

- Prices range from **$50 to $1,200**; **mean ≈ $625, median = $625** (std ≈ $332).
- Mean and median coincide and skewness is ≈ 0 — the distribution is **flat / near-uniform across the whole range**, not right-skewed as typically seen in organic Airbnb data.
- The middle 50% of listings are priced between **$340 and $913**.

### 2️⃣ Room Type Distribution
![Room Type Distribution](visuals/02_room_type_distribution.png)

- **Entire home/apt (52.4%)** and **Private room (45.3%)** make up **97.7%** of supply.
- Shared rooms (2.2%) and hotel rooms (0.1%) are niche segments.

### 3️⃣ Listings by Neighbourhood Group
![Neighbourhood Distribution](visuals/03_neighbourhood_distribution.png)

- **Manhattan (42.7%)** and **Brooklyn (40.8%)** account for **~83.5%** of all listings.
- Queens holds 13.0%; the Bronx (2.6%) and Staten Island (0.9%) are under-supplied.
- Top neighbourhoods by volume: **Bedford-Stuyvesant** (7,847), **Williamsburg** (7,678), **Harlem** (5,395), **Bushwick** (4,928), **Hell's Kitchen** (3,922).

### 4️⃣ Price vs. Room Type
![Price by Room Type](visuals/04_price_by_room_type.png)

| Room type | Listings | Mean price | Median price |
|---|---:|---:|---:|
| Entire home/apt | 53,002 | $625 | $625 |
| Private room | 45,866 | $625 | $623 |
| Shared room | 2,188 | $635 | $651 |
| Hotel room | 115 | $666 | $643 |

- Price distributions are **virtually identical across room types** — a shared room is not priced lower than an entire apartment in this data.
- Hotel rooms show the highest average, but with only 115 listings the difference is not reliable.

### 5️⃣ Review Activity Over Time
![Reviews Over Time](visuals/05_reviews_over_time.png)

- Listing activity (by month of last review) climbs steadily from 2015 and **peaks in June 2019 (21,266 listings)**, followed by a sharp drop in 2020 and a smaller resurgence in **Jan–Feb 2022**.
- ⚠️ The **July-2012 spike (15,719 listings) is an artifact of the imputation step**, not real activity — it is the placeholder date assigned to listings with no reviews. See [Data Quality Observations](#-data-quality-observations).

---

## 🔍 Data Quality Observations

A good analysis reports what is wrong with the data, not just what it shows. The audit surfaced the following issues:

| Issue | Detail | Suggested treatment |
|---|---|---|
| **Imputed review dates** | ~15.7K listings carry the dataset's minimum date (2012-07-11) as a placeholder | Keep a `has_reviews` flag and exclude placeholders from time-series charts |
| **Future-dated reviews** | 4 records dated Aug-2024, Jun-2025, Jun-2040, Jun-2058 | Treat as entry errors; set to null |
| **Invalid `minimum nights`** | Ranges from **−1,223 to 5,645** | Filter to a valid range (e.g. 1–365) |
| **Invalid `availability 365`** | Ranges from **−10 to 3,677** | Constrain to 0–365 |
| **Typos in categories** | `brookln`, `manhatan` in `neighbourhood group` (1 row each) | Standardise labels |
| **Duplicate listings** | 541 duplicate IDs removed | Done in the notebook |
| **Near-uniform pricing** | Flat price distribution, price independent of room type or borough | Validate data provenance before drawing commercial conclusions |
| **Service fee** | Consistently ≈ 20% of price (19.2%–20.8%) | Derived field — redundant for modelling |

---

## 💡 Recommendations

*Framed as analyst recommendations based on this dataset's observed patterns:*

1. **Validate pricing data before pricing decisions.** Price does not vary by room type or borough here, which contradicts normal market behaviour. Confirm the data source before using it for dynamic-pricing models.
2. **Target supply gaps.** The Bronx and Staten Island together hold ~3.5% of listings, indicating room for host acquisition outside the two dominant boroughs.
3. **Focus on core inventory.** With ~98% of supply in entire homes and private rooms, product and marketing efforts should prioritise these two segments.
4. **Fix data capture.** Enforce validation rules (non-negative nights, date ≤ today, standardised borough names) at ingestion.
5. **Re-engagement campaign.** Activity fell sharply after 2019 — worth analysing which listings have gone dormant.

---

## ⚠️ Limitations & Next Steps

**Limitations**
- Analysis is descriptive; it does not establish causation.
- Review activity is measured through `last review` (listings per month), not total review counts.
- Outliers in `minimum nights` and `availability 365` were profiled but not yet removed.

**Planned improvements**
- [ ] Remove/cap invalid values and re-run the time-series with imputation flagged
- [ ] Borough-level price comparison, correlation heatmap and geo-map using `lat` / `long`
- [ ] Host analysis (verified vs. unverified, multi-listing hosts)
- [ ] Cancellation policy and instant-book impact on review rates
- [ ] Interactive dashboard (Power BI / Tableau / Streamlit)
- [ ] Predictive model for price or review rate

---

## 📁 Repository Structure

```
airbnb-nyc-eda/
├── Airbnb_DataScience_Project.ipynb   # Main analysis notebook
├── data/
│   └── airbnb_dataset.csv             # Raw dataset
├── visuals/                           # Exported charts used in this README
│   ├── 01_price_distribution.png
│   ├── 02_room_type_distribution.png
│   ├── 03_neighbourhood_distribution.png
│   ├── 04_price_by_room_type.png
│   └── 05_reviews_over_time.png
├── docs/
│   └── DOCUMENTATION.pdf            # Detailed project documentation
├── requirements.txt
├── LICENSE
└── README.md
```

---

## 🚀 How to Run

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/airbnb-nyc-eda.git
cd airbnb-nyc-eda

# 2. (Optional) create a virtual environment
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Launch the notebook
jupyter notebook Airbnb_DataScience_Project.ipynb
```

> **Note:** the notebook reads the dataset with `pd.read_csv("airbnb dataset.csv")`. After moving the file into `data/`, update that line to `pd.read_csv("data/airbnb_dataset.csv")`.

---

## 👤 Author

**Mohd Rizwan**
Aspiring Data Analyst · Hyderabad, India

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mohammedrizwan-ai/)

If you found this project useful, please ⭐ the repository. Feedback and suggestions are welcome!

---

<div align="center">Licensed under the <a href="LICENSE">MIT License</a></div>

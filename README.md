# EDA-Netflix-Movies-shows
An exploratory data analysis (EDA) of the Netflix Movies and TV Shows dataset (`netflix_titles.csv`) built using Python, Pandas, NumPy, Matplotlib, and Seaborn. This project explores Netflix's catalog composition, release-year growth, top producing countries, maturity rating patterns across regions, and director concentration.

---

## Dataset Overview

- **Source:** Netflix Movies and TV Shows dataset (`netflix_titles.csv`, Kaggle; covers titles released up to 2021)
- **Raw Shape:** `8,807` rows × `11` columns (with `show_id` set as the index)
- **Cleaned Shape:** `8,790` rows × `11` columns
- **Columns:** `type`, `title`, `director`, `cast`, `country`, `date_added`, `release_year`, `rating`, `duration`, `listed_in`, `description`

---

## Tech Stack

- **Language:** Python 3
- **Libraries:** NumPy, Pandas, Matplotlib, Seaborn
- **Environment:** Google Colab

---

## Data Cleaning & Preparation

- Dropped only the `17` rows missing essential metadata (`rating`, `duration`, or `date_added`) instead of applying a blanket `dropna()`, retaining ~99.8% of the dataset (`8,790` rows).
- Imputed missing values in `cast`, `director`, and `country` with `'Unknown'` to preserve valid records for catalog-level analysis.
- Verified that `description` has `0` missing entries after cleaning.

---

## What Was Explored

1. **Movies vs. TV Shows Split** — Overall catalog breakdown using bar charts.
2. **Release Year Trends** — Full timeline of titles by release year and a focused view of the top 20 peak release years (`2002–2021`).
3. **Movies vs. TV Shows (Last 10 Years)** — Multi-series comparison from `2012` to `2021` using Seaborn scatter plots and grouped bar charts (handling `MultiIndex` resets and `countplot` vs. `barplot` aggregation).
4. **Top Countries Over Time** — Faceted `sns.relplot()` line charts (`sharey=False`) tracking the top 10 countries across Movies and TV Shows (`2012–2021`), plus a grouped bar comparison of the top 5 countries during the 5 highest-output years (`2016–2020`).
5. **Maturity Ratings by Country & Type** — Side-by-side comparison of `rating` distributions across the top 5 countries, split by Movies and TV Shows.
6. **Director Frequency Check** — Evaluated whether a small set of directors from the US or India accounted for a large share of the catalog.

---

## Key Insights

- **Movies dominate the catalog:** There are **6,126 Movies (69.7%)** and **2,664 TV Shows (30.3%)** in the cleaned dataset.
- **Sharp surge after 2012, peaking before 2021:** Title volume grew rapidly through the mid-2010s, with the 20 highest-output years all falling between `2002` and `2021`.
- **US leads volume, with diverging Movie vs. TV trends:**
  - Across the top 5 countries (`2016–2020`), the **United States** leads with ~335–355 titles per year, followed by **India** (~75–105 titles/year), then the **United Kingdom**, **Japan**, and **South Korea**.
  - On the faceted 2012–2021 curves, US **Movies** peaked around ~285 in `2017` before declining toward ~50 in `2021`, while US **TV Shows** climbed steadily to ~160 in `2020`.
  - **India** ranks clearly #2 for Movies (peaking near ~100 in `2017`) while contributing far fewer TV Shows.
- **Regional rating differences:**
  - Among **Movies**, the **US** skews heavily toward **`TV-MA`** (~495), roughly triple `R` (~165) and `TV-14` (~155), whereas **India** skews toward **`TV-14`** (~205) over `TV-MA` (~125).
  - Among **TV Shows**, US entries are also led by **`TV-MA`** (~250) and **`TV-14`** (~115), while **Japan** and **South Korea** cluster closely across both ratings (~35–47 each).
- **Highly fragmented director pool:** Before splitting multi-country entries, there are **749 unique `country` strings** (with **2,809 titles** tied to the top single-country entry, the United States). Director concentration is very low, with high variety across the catalog rather than reliance on a handful of recurring filmmakers.

---

## Important Note / Limitation

- The country-level charts above currently filter on exact `country` column strings, meaning multi-country co-productions (e.g., `"United States, India"`) are treated separately from single-country credits.

---

## Repository Structure

```text
Exploratory-Data-Analysis-of-Netflix-Movies-and-TV-shows/
├── Project_1:EDA of Netflix movies and TV shows.ipynb
└── README.md
```

---

## How to Run

1. Clone this repository:
   ```bash
   git clone [https://github.com/daramsathvika/Exploratory-Data-Analysis-of-Netflix-Movies-and-TV-shows.git](https://github.com/daramsathvika/Exploratory-Data-Analysis-of-Netflix-Movies-and-TV-shows.git)
   ```
2. Download `netflix_titles.csv` from Kaggle's *Netflix Movies and TV Shows* dataset.
3. Open `Project_1:EDA of Netflix movies and TV shows.ipynb` in **Google Colab** or **Jupyter Notebook**, update the file path in `pd.read_csv(...)` to point to your local/Drive copy of `netflix_titles.csv`, and run the cells top to bottom.

---

## Next Steps / Planned Enhancements

- Split and explode comma-separated `country` strings so co-productions are credited to each individual country.
- Split and analyze top genres from `listed_in` and plot normalized Country × Genre heatmaps.
- Replace the categorical Rating vs. Country line plot with a side-by-side `sns.heatmap()` using `pd.crosstab()`.
- Explore `duration` distributions (movie runtimes in minutes via `histplot`/`kdeplot`/`boxplot` and TV show season counts).
- Parse `date_added` to examine monthly/yearly addition seasonality and the lag between `release_year` and Netflix addition date.

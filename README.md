# Netflix Catalog Analysis & Tableau Dashboard

## Overview
This project focuses on inspecting, cleaning, engineering features from, and exploring the Netflix titles dataset (`netflix_titles.csv`) to prepare an analysis-ready dataset for interactive Tableau dashboarding. The dataset covers **8,807** titles across **Movies** and **TV Shows**, capturing metadata such as release year, date added, ratings, genres, countries, cast, directors, and duration.

Using Python in a virtual environment (`venv`, Python 3.12.10), the workflow audits data quality, resolves formatting and column-placement anomalies, engineers analytical features, explores catalog trends, and exports a clean CSV (`cleaned/netflix_cleaned.csv`) with **8,807** rows and **29** columns for Tableau.

## Technologies Used
- **Python (3.12.10)**: Core programming language for data processing and exploratory analysis in Jupyter Notebook (`netflix.ipynb`).
- **Pandas**: For loading, inspecting, cleaning, transforming, aggregating, and exporting tabular data.
- **NumPy**: For numerical operations, conditional logic (`np.where`), and handling missing values (`np.nan`).
- **Tableau**: For building visualizations and an interactive dashboard from the exported dataset.

## Steps Involved

### 1. Initial Dataset Inspection
- Loaded `netflix_titles.csv` and verified the dataset shape (**8,807** rows × **12** columns).
- Inspected column names, non-null counts, and data types (`1` `int64` column and `11` `object` columns).
- Reviewed summary statistics for `release_year` (`1925` to `2021`, mean `2014.18`, median `2017.0`).

### 2. Categorical Analysis & Missing-Value Investigation
- Calculated missing value counts and percentages across all columns (`director`: `29.91%`, `country`: `9.44%`, `cast`: `9.37%`, `date_added`: `0.11%`, `rating`: `0.05%`, `duration`: `0.03%`).
- Verified there were **0** duplicate rows and **0** duplicate `show_id` values.
- Examined top frequency distributions for `type`, `rating`, and `country` (including missing values).

### 3. Data Cleaning
- Removed duplicate rows and duplicate `show_id` records.
- Trimmed leading/trailing whitespace on `title` and `date_added`, removed leading commas in `country`, and standardized comma-separated formatting in `cast`, `listed_in`, and `director`.
- Identified **3** rows where movie runtimes (`min`) appeared in `rating` while `duration` was missing, and moved those values into `duration`.
- Created binary missingness indicators (`director_missing`, `cast_missing`, `country_missing`) prior to imputation.
- Filled missing values in `director`, `cast`, `country`, `rating`, and `duration` with `'Unknown'`, while leaving the **10** missing `date_added` records as missing values.

### 4. Feature Engineering & Data Types
- Parsed `date_added` (`%B %d, %Y`) into datetime and extracted `year_added`, `month_added`, `day_of_week_added`, and `years_to_add` (noting **14** rows with negative `years_to_add`).
- Split `duration` into `duration_value`, `duration_minutes` (for movies), and `num_seasons` (for TV shows).
- Created analytical columns: `primary_country`, `primary_genre`, `genre_count`, `cast_count`, `is_movie`, `decade_release`, and `rating_group` (`Adult`, `Teen`, `Family`, `Kids`, `Unknown`).
- Converted `release_year` to `int` and `type` and `rating` to `category`.

### 5. Exploratory Data Analysis (EDA)
- Compared catalog volume by content type: **6,131** Movies and **2,676** TV Shows.
- Exploded comma-separated `listed_in` and `country` fields to inspect top genres (led by *International Movies*, *Dramas*, and *Comedies*) and top countries excluding `'Unknown'` (led by the *United States*, *India*, and *United Kingdom*).
- Analyzed yearly trends for `release_year` and `year_added` across Movies and TV Shows.
- Reviewed distributions for `rating` and `rating_group`, movie runtimes in minutes (mean **99.56** min, median **98.0** min, including **170** movies under **40** minutes), and TV show season counts (**1** to **17** seasons).

### 6. Export Cleaned Dataset
- Exported the processed dataset to `cleaned/netflix_cleaned.csv` (**8,807** rows × **29** columns) with dates formatted as `%Y-%m-%d`.
- Ran validation checks confirming shape, column names, `'Unknown'` rating count (**7** rows), blank `date_added` count (**10** rows), and **0** blank `primary_country` values.

### 7. Tableau Dashboard Development
- Connected `cleaned/netflix_cleaned.csv` to Tableau and built an interactive dashboard exploring content types, genres, countries, release/addition trends, ratings, and duration/seasons.
- **Interactive Dashboard:** [View on Tableau Public](https://public.tableau.com/shared/PD7JWM3QG?:display_count=n&:origin=viz_share_link)

![Netflix Tableau Dashboard](images/netflix_dashboard.png)

# Music-Mental-Health-Analysis
# Music & Mental Health Survey — Exploratory Data Analysis

## Project Overview
This project explores the relationship between music listening habits, demographic factors, and self-reported mental health outcomes using the **Music & Mental Health (MxMH) Survey Results** dataset.

The goal of the analysis is to clean and validate the survey data, uncover behavioral patterns across age groups and streaming platforms, and critically test whether daily listening duration is meaningfully associated with mental health indicators.

### Core Research Questions
1. How do daily listening hours relate to self-reported mental health scores (Anxiety, Depression, Insomnia, and OCD)?
2. Do respondents who report that music improves their mental state actually listen to more music per day, and does this hold across age groups and without extreme outliers?
3. How do favorite music genres and primary streaming service preferences vary across demographics?
4. What data quality issues (missing values, duplicates, and impossible entries) exist in the raw survey data, and how should they be handled?

## Dataset Description
- **Source:** Kaggle — [Music & Mental Health Survey Results (`catherinerasgaitis/mxmh-survey-results`)](https://www.kaggle.com/datasets/catherinerasgaitis/mxmh-survey-results)
- **File:** `mxmh_survey_results.csv`
- **Dimensions:** **736 observations (rows)** and **33 variables (columns)**

### Key Variables
| Variable | Type | Description |
| --- | --- | --- |
| `Timestamp` | Object (datetime string) | Date and time when the survey was submitted |
| `Age` | Numeric (`float64`) | Respondent's age in years (range: 10–89) |
| `Primary streaming service` | Categorical | Main platform used to stream music (e.g., Spotify, YouTube Music, Apple Music, Pandora) |
| `Hours per day` | Numeric (`float64`) | Self-reported hours spent listening to music daily (range: 0–24) |
| `While working` | Categorical | Whether the respondent listens to music while working or studying |
| `Instrumentalist` / `Composer` | Categorical | Whether the respondent plays an instrument or composes music |
| `Fav genre` | Categorical | Respondent's favorite music genre (16 unique genres) |
| `Exploratory` / `Foreign languages` | Categorical | Whether the respondent explores new genres or listens to foreign-language music |
| `BPM` | Numeric (`float64`) | Preferred tempo in Beats Per Minute |
| `Frequency [Genre]` | Ordinal categorical (16 cols) | Listening frequency (`Never`, `Rarely`, `Sometimes`, `Very frequently`) across 16 genres |
| `Anxiety`, `Depression`, `Insomnia`, `OCD` | Numeric (`float64`) | Self-reported mental health severity scores on a 0–10 scale |
| `Music effects` | Categorical | Perceived effect of music on mental state (`Improve`, `No effect`, `Worsen`) |
| `Permissions` | Categorical | Consent confirmation (`I understand.`) — no analytical value |

## Tools and Libraries
- **Language:** Python 3
- **Environment:** Google Colab (Jupyter Notebook)
- **Libraries:**
  - `kagglehub` — programmatic dataset download from Kaggle
  - `os` — file path discovery
  - `pandas` — data loading, cleaning, aggregation, and statistical summaries
  - `numpy` — numerical operations and outlier filtering
  - `matplotlib` — data visualization
  - `seaborn` — statistical plots (histograms, boxplots, bar plots, regression plots, and correlation heatmaps)

## Analysis
The notebook (`Untitled2.ipynb`) follows a structured exploratory data analysis (EDA) workflow:

1. **Initial Exploration & Schema Checks:** Inspected dataset dimensions, data types, first/last rows, unique value counts, and descriptive statistics.
2. **Missing Value & Duplicate Audits:** Quantified missingness (notably `BPM` at 14.54%, `Music effects` at 1.09%, and minor gaps in 6 other columns), checked whether missing `BPM` values cluster by age group or streaming service, and checked for exact duplicate rows (0 found) and duplicate `Timestamp` values (1 pair with differing answers).
3. **Data Cleaning & Outlier Detection:**
   - Replaced physically impossible `BPM` values (`< 40` or `> 250`, including `0`, `4`, `8`, `624`, and `999,999,999`) with `NaN`, yielding a clean distribution (`n = 621`, mean = 123.76, median = 120.0, range = 40–220 BPM).
   - Compared three outlier detection methods on `Hours per day`: **IQR (`1.5 × IQR`)** flagged 40 observations, **Z-score (`|Z| > 3`)** flagged 10 observations, and **MAD (modified Z-score > 3)** flagged 72 observations.
4. **Statistical Verification from Scratch:** Manually implemented mean, population variance, and population standard deviation for `Age` using Python loops and verified exact agreement with Pandas calculations (`N = 735`, mean = `25.206803`, variance = `145.124580`, std = `12.046766`).
5. **Univariate, Bivariate & Correlation Analysis:** Examined distributions for `Age Group`, `Hours per day`, `Music effects`, `Fav genre`, and `Primary streaming service`; computed **Pearson** and **Spearman** correlation coefficients and a full correlation matrix heatmap across numerical variables.
6. **Hypothesis Challenge & Sensitivity Analysis:** Tested the initial hypothesis that longer listening time drives perceived mental health improvement by (a) removing extreme/passive listeners (`> 8 hours/day`) and (b) segmenting respondents into `25 and under` vs. `Over 25`.

## Key Findings
1. **Most respondents report positive music effects regardless of listening duration:** Out of 728 valid responses, **74.45% (542)** report that music improves their mental state, **23.21% (169)** report no effect, and **2.34% (17)** report that it worsens their state. While the raw mean listening time is slightly higher for the `Improve` group (`3.66` hrs/day) than `No effect` (`3.45` hrs/day) and `Worsen` (`2.76` hrs/day), medians remain close (`3.0` vs. `2.0` vs. `2.0` hrs/day).
2. **Listening duration does not strongly drive mental health scores—and subgroup patterns reverse with age:** Correlations between `Hours per day` and mental health scores are very weak (`Anxiety`: Pearson `r = 0.05`, Spearman `ρ = 0.09`; `Depression`: `0.11`; `OCD`: `0.12`; `Insomnia`: `0.14`). In contrast, the mental health indicators correlate moderately with one another (e.g., `Anxiety` vs. `Depression`: `r = 0.52`). After excluding extreme listeners (`> 8` hrs/day), group means narrow (`Improve`: `3.15`, `No effect`: `2.80`, `Worsen`: `2.19` hrs/day). Moreover, among respondents **over 25**, those reporting `No effect` actually listen *more* on average (`3.73` hrs/day) than those reporting `Improve` (`3.16` hrs/day), refuting the simple hypothesis that more listening consistently yields greater improvement.
3. **Clear generational divide in streaming platform preference:** `Spotify` dominates overall with **62.23%** of respondents (458 users) and skews young (**median age: 20.0**, mean: `22.70`), followed by `YouTube Music` (12.77%, median age: `22.0`). By contrast, `Pandora` (1.49%, 11 users) serves a much older audience (**median age: 60.0**, mean: `50.18`). Among favorite genres, `Rock` (25.54%), `Pop` (15.49%), and `Metal` (11.96%) are the most popular.

### Visual Summary
[images/correlation_matrix.png]

> *Note: Replace the image path above with the filename/path of the exported chart(s) saved from the notebook (e.g., `images/correlation_matrix.png`).*

## How to Run
1. **Open the Notebook in Google Colab:**
   - Go to [Google Colab](https://colab.research.google.com/).
   - Click **File → Upload notebook** and select `Untitled2.ipynb` (or open it directly from GitHub via **File → Open notebook → GitHub**).
2. **Install Required Libraries (if not pre-installed):**
   Most libraries (`pandas`, `numpy`, `matplotlib`, `seaborn`) are pre-installed in Google Colab. If `kagglehub` is missing, run the following in a cell before importing:
   ```python
   !pip install kagglehub
   ```
3. **Download / Load the Dataset:**
   - The notebook downloads the dataset automatically from Kaggle using:
     ```python
     import kagglehub
     path = kagglehub.dataset_download("catherinerasgaitis/mxmh-survey-results")
     ```
   - *Alternative (manual upload):* Download `mxmh_survey_results.csv` from Kaggle, upload it to the Colab Files panel, and update `file_path` in Cell 2 to `'mxmh_survey_results.csv'`.
4. **Run the Analysis:**
   - Select **Runtime → Run all** to execute all cells in order.

## Limitations
- **Sample & Selection Bias:** The survey heavily over-represents young adults (`10–29` years old account for 575 of 735 respondents) and Spotify users (`62.23%`). Findings for older cohorts (e.g., `Pandora` with only 11 users, or `70+` with 7 respondents) should be interpreted cautiously.
- **Self-Reported & Cross-Sectional Data:** Mental health scores (`Anxiety`, `Depression`, `Insomnia`, `OCD`), listening hours, and `Music effects` are self-reported at a single point in time, which introduces subjective bias and makes it impossible to establish **causality** (correlation does not imply causation).
- **No Distinction Between Active and Passive Listening:** Values up to 24 hours per day likely reflect background streaming (e.g., while sleeping or working), which cannot be cleanly separated from focused, active music listening using the current columns.
- **Missing & Corrupted Entries:** `BPM` contains 14.54% missing values (peaking at 35% in the `60–69` age group) alongside physically impossible entries that had to be removed prior to analysis.

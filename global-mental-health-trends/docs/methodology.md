## Methodology

This document describes the **metric choices**, **growth calculations**, and **aggregation logic** used in the project *Global Trends in Mental Health Disorders (1990–Recent)*.

The focus is on providing a transparent, reproducible, and cautious framework for analyzing **global, modeled prevalence rates** of mental health disorders over time.

---

## 1. Data Model and Metric Choices

### 1.1 Base Dataset Structure

The analysis assumes a GBD / IHME-style dataset with at least the following columns:

- `year`: Calendar year of the estimate (e.g., 1990–2023).
- `disorder`: Mental health disorder or category (e.g., *Depressive disorders*, *Anxiety disorders*).
- `measure`: Type of quantity measured (e.g., `"Prevalence"`, `"Incidence"`, `"DALYs"`).
- `metric`: Scale / unit of the measure (e.g., `"Rate per 100,000"` vs `"Number"`).
- `location`: Geographic unit (e.g., `"Global"`, region, country).
- `value`: Numerical estimate corresponding to (`year`, `disorder`, `measure`, `metric`, `location`).

The first two notebooks (`01` and `02`) enforce and validate this schema.

### 1.2 Primary Metric: Prevalence Rate per 100,000

- **Primary focus**: The project uses **prevalence rate per 100,000 population** as the main outcome.
- **Filtering logic** (in `02_data_cleaning_standardization.ipynb`):
  - Keep rows where:
    - `measure == "Prevalence"` (or case-insensitive equivalent).
    - `metric` corresponds to a **rate per 100k** (e.g., `"Rate"`, `"Rate per 100,000"`; see code comments for exact checks).
    - `location` corresponds to the **global aggregate** (e.g., `"Global"`), ensuring the analysis is truly global.
- **Rationale**:
  - Rates per 100,000 are often more comparable over time and between locations than raw counts.
  - Focusing on prevalence (rather than incidence, DALYs, etc.) aligns with the goal of describing the **burden of living with mental disorders** at population level.

### 1.3 Global Scope

All downstream analyses (`03`–`05`) operate exclusively on:

- `location = "Global"` (single location after filtering).
- `measure = "Prevalence"`.
- `metric` = rate per 100,000.

This keeps the project focused and avoids mixing subnational or country-level data with global aggregates.

---

## 2. Data Cleaning and Standardization

Data cleaning is implemented in `02_data_cleaning_standardization.ipynb` and includes:

### 2.1 Column Standardization

- Column names are:
  - Lower-cased.
  - Stripped of leading/trailing whitespace.
  - Normalized to a consistent set: `year`, `disorder`, `measure`, `metric`, `location`, `value`.
- Any additional columns are preserved as-is but are not used in the core analysis.

### 2.2 Type Enforcement

- `year` is cast to integer (with invalid or missing values handled explicitly).
- `value` is cast to float.
- `disorder`, `measure`, `metric`, and `location` are treated as string/categorical fields.

Rows with missing or invalid `year` or `value` are **dropped** with:

- A logged count of how many rows were affected.
- Sanity checks to ensure the remaining data still spans the intended time range.

### 2.3 Handling Missing Values

The cleaning notebook:

- Inspects missingness by column.
- Drops rows with missing `year` or `value`, since they cannot be used in time-series calculations.
- Retains rows with missing less-critical fields only if it does not compromise key dimensions (disorder, measure, metric, location).

All decisions are documented in markdown cells next to the code.

---

## 3. Aggregation Logic

### 3.1 Global Total Prevalence by Year

In `03_long_term_trend_analysis.ipynb`, the project computes a **global total prevalence rate by year** by:

- Grouping by `year`.
- Summing `value` across all disorders within each year:

\\[
\text{total\_rate\_year} = \sum_{\text{disorder}} \text{value}_{\text{year, disorder}}
\\]

> **Important non-additivity note**: Because individuals can have multiple disorders, this sum **does not represent** the prevalence of “any mental disorder” and can exceed 100,000 per 100,000 population. It is best interpreted as the **sum of disorder-specific modeled prevalence rates**, not a direct estimate of unique individuals affected.

This total is used to:

- Describe high-level trends.
- Compute growth metrics.
- Decompose changes by disorder.

### 3.2 Disorder-Level Time Series

For disorder-specific analyses, the data is:

- Grouped by `year` and `disorder`.
- Summed or averaged (typically summed, but because we are working with rates and a single location, sum and mean are equivalent when there is one row per combination).

This yields a panel of:

- `year`
- `disorder`
- `value` (prevalence rate per 100k)

which is used in:

- Trend comparisons across disorders.
- Composition and share-of-growth analyses.

---

## 4. Growth Calculations

### 4.1 Year-over-Year (YoY) Growth

Given a time series of annual values \\(v_t\\) (e.g., global total rate in year \\(t\\)), the **YoY growth rate** is defined as:

\\[
\text{YoY}_{t} =
\begin{cases}
\dfrac{v_t}{v_{t-1}} - 1, & \text{if } t > t_{\min} \text{ and } v_{t-1} \neq 0 \\
\text{NaN}, & \text{otherwise}
\end{cases}
\\]

In code (pandas):

```python
total["yoy_growth"] = total["value"].pct_change()
```

- **Interpretation**: A YoY growth of `0.03` corresponds to a **3% increase** relative to the previous year.
- **Missing values**: The first year has no previous year and is therefore set to `NaN`.

### 4.2 Compound Annual Growth Rate (CAGR)

For a value \\(v_{t_0}\\) at the **start year** \\(t_0\\) and \\(v_{t_1}\\) at the **end year** \\(t_1\\), the **CAGR** is:

\\[
\text{CAGR} =
\left(\dfrac{v_{t_1}}{v_{t_0}}\right)^{\tfrac{1}{t_1 - t_0}} - 1
\\]

In this project:

- **Global CAGR**:
  - \\(t_0 = 1990\\), \\(t_1 = 2019\\) (pre-COVID horizon).
  - Uses the global total prevalence rate in those years.
- **Disorder-level CAGR**:
  - Computed per `disorder` using its 1990 and 2019 values (or its first and last available pre-2020 values, with explicit checks and warnings for missing years).

In code, for a generic series:

```python
start_year, end_year = 1990, 2019
v0 = series.loc[start_year]
v1 = series.loc[end_year]
years = end_year - start_year
cagr = (v1 / v0) ** (1 / years) - 1
```

> **Caution**: CAGR assumes a smooth, exponential-like growth path between two endpoints and does not capture intra-period volatility.

### 4.3 Average YoY Growth (Pre vs Post)

In `05_covid_impact_analysis.ipynb`, the project computes:

- **Average YoY growth in the pre-COVID period** (1990–2019).
- **Average YoY growth in the post-COVID period** (2020–latest).

This is typically implemented as:

```python
pre = total.loc[total["year"].between(1990, 2019), "yoy_growth"].dropna()
post = total.loc[total["year"] >= 2020, "yoy_growth"].dropna()

avg_pre_yoy = pre.mean()
avg_post_yoy = post.mean()
```

These averages are **descriptive only** and are accompanied by strong interpretive caveats.

---

## 5. Composition and Share-of-Growth

### 5.1 Composition Shares (1990, 2010, Latest)

For selected years \\(Y = \{1990, 2010, t_{\max}\}\\), the project computes **composition shares** by disorder:

\\[
\text{share}_{\text{disorder}, y} =
\dfrac{v_{\text{disorder}, y}}{\sum_{d} v_{d, y}}
\\]

Where:

- \\(v_{\text{disorder}, y}\\) is the prevalence rate per 100k for a given disorder in year \\(y\\).
- The denominator is the **sum of prevalence rates across all disorders** in year \\(y\\).

These shares are used to:

- Create **stacked area charts** over time.
- Compare how the relative importance of each disorder has changed across decades.

> **Non-additivity note**: Because the denominator is a sum of disorder-specific rates (which may overlap at the individual level), these shares represent a decomposition of the **modeled sum of rates**, not a partitioning of unique individuals.

### 5.2 Share-of-Growth (1990–2019)

To understand which disorders drive changes in the global total between 1990 and 2019, the project computes **share-of-growth**:

1. Compute the change for each disorder:

\\[
\Delta v_{\text{disorder}} = v_{\text{disorder}, 2019} - v_{\text{disorder}, 1990}
\\]

2. Compute the change in the aggregated total:

\\[
\Delta V = \sum_{d} v_{d, 2019} - \sum_{d} v_{d, 1990}
\\]

3. Define the share-of-growth for each disorder as:

\\[
\text{share\_of\_growth}_{\text{disorder}} = \dfrac{\Delta v_{\text{disorder}}}{\Delta V}
\\]

In code:

```python
delta_disorder = v_2019_by_disorder - v_1990_by_disorder
delta_total = delta_disorder.sum()
share_of_growth = delta_disorder / delta_total
```

> **Interpretation**: A share-of-growth of `0.25` for a disorder implies that it accounts for **25% of the change** in the sum of disorder-specific rates between 1990 and 2019.
>
> **Caution**: Because of overlapping disorders at the individual level, this is a **decomposition of modeled rates**, not a decomposition of a unique-person burden.

---

## 6. Pre vs Post COVID Analysis and Welch’s t-test

### 6.1 Period Definitions

- **Pre-COVID period**: 1990–2019.
- **Post-COVID period**: 2020–latest available year.

These ranges are applied to:

- Global total prevalence rate series.
- Derived metrics like YoY growth.

### 6.2 Summary Comparisons

The analysis computes, for each period:

- **Mean global prevalence rate**:

```python
pre_level = total.loc[total["year"].between(1990, 2019), "value"].mean()
post_level = total.loc[total["year"] >= 2020, "value"].mean()
```

- **Average YoY growth** (as described above).

These are presented in descriptive tables and plots with explicit warnings that:

- The number of post-2020 observations is small.
- Many confounding factors may affect both measurement and true underlying trends.

### 6.3 Welch’s t-test

To provide a simple inferential check, the project uses **Welch’s t-test** to compare pre vs post annual prevalence rates:

- Let \\(X\\) be the vector of annual global prevalence rates for 1990–2019.
- Let \\(Y\\) be the vector for 2020–latest.
- Compute:
  - Sample means \\(\bar{X}, \bar{Y}\\).
  - Sample variances \\(s_X^2, s_Y^2\\).
  - Sample sizes \\(n_X, n_Y\\).

The Welch t-statistic:

\\[
t = \dfrac{\bar{X} - \bar{Y}}{\sqrt{\dfrac{s_X^2}{n_X} + \dfrac{s_Y^2}{n_Y}}}
\\]

with degrees of freedom approximated via the Welch–Satterthwaite equation. In code, this is implemented using `scipy.stats.ttest_ind` with `equal_var=False`:

```python
from scipy import stats

pre = total.loc[total["year"].between(1990, 2019), "value"].dropna()
post = total.loc[total["year"] >= 2020, "value"].dropna()

ttest_res = stats.ttest_ind(pre, post, equal_var=False)
```

The output includes:

- `statistic`: The t-statistic.
- `pvalue`: Two-sided p-value.

> **Interpretation caveats**:
>
> - The test treats annual values as if they were **independent**, which is not strictly true for time series data.
> - The **small sample size** in the post-2020 period limits the reliability of any inference.
> - Even if the test suggests a statistically significant difference, this does **not imply causality** or attribute changes specifically to COVID-19.

---

## 7. Visualization Standards and Exports

Across all analysis notebooks:

- **Style**:
  - Neutral, accessible color palettes (e.g., `seaborn` defaults with modifications).
  - Legible titles, axis labels, and legends.
  - Avoidance of clutter (e.g., limited number of disorders per chart).
- **Exports**:
  - Figures are exported using `matplotlib`’s `savefig` into `../reports/figures/` (relative to the notebook directory).
  - Filenames are descriptive (e.g., `global_total_prevalence_trend.png`, `composition_stacked_area.png`, `share_of_growth_bar.png`).
- **Narrative**:
  - Each plot is followed by a markdown cell summarizing **what the plot shows**, **how to read it**, and any relevant **interpretive cautions**.

---

## 8. Reproducibility and Modifiability

- All transformations from raw to cleaned data are scripted in `02_data_cleaning_standardization.ipynb`.
- Analysis notebooks (`03`–`05`) depend **only** on the cleaned CSV and can be rerun with new data vintages without changing the logic.
- Key parameters (e.g., pre/post year cutoffs, figure paths, top-N disorders to plot) are defined as variables at the top of notebooks so they can be easily adjusted.
- Users are encouraged to:
  - Update the **README** with concrete, data-driven findings after running the analysis.
  - Adapt the methodology if working with different but compatible datasets (e.g., adding age or sex stratifications).


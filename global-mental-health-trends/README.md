## Global Trends in Mental Health Disorders (1990–Recent)

This repository contains an end-to-end analytical project on **global trends in mental health disorders from 1990 to the most recent available year**, using an IHME / Global Burden of Disease (GBD)-style dataset. The focus is on **descriptive epidemiology**: tracking modeled prevalence rates over time, understanding which disorders drive aggregate changes, and describing shifts around the COVID-19 period.

The project is designed as a **portfolio-quality, recruiter-friendly** example of analytics and analytics engineering work, with clear structure, careful documentation, and reproducible code.

---

## Key Questions

- **Long-term trends**: How have global modeled prevalence rates of mental health disorders evolved year by year since 1990?
- **Drivers of change**: Which disorders contribute most to overall growth in the global mental health burden?
- **Structural composition**: How has the composition of mental health disorders (e.g., depression, anxiety, substance use) changed between 1990, 2010, and the most recent year?
- **COVID-19 period comparison**: How do pre-COVID (1990–2019) and post-COVID (2020–latest) global prevalence levels compare descriptively?
- **Uncertainty and limitations**: What are the key modeling, reporting, and interpretation caveats when working with global mental health burden data?

---

## Data Source and Scope

- **Source**: Publicly available **Global Burden of Disease (GBD) / IHME-style** dataset for mental health disorders.
- **Structure**: A CSV file with at least the following columns:
  - `year`
  - `disorder`
  - `measure`
  - `metric`
  - `location`
  - `value`
- **Metric used**: **Prevalence rate per 100,000 population** as the primary metric (`measure = "Prevalence"`, `metric` capturing a rate per 100k).
- **Geographic scope**: **Global only** (rows where `location` corresponds to the global aggregate).
- **Time range**: 1990–latest available year (assumed to be at least 2021/2022 depending on the dataset release).

> **Note**: This repository assumes you have downloaded or can download a compatible GBD-style CSV. See the **Data Setup** section below.

---

## Methodology Summary

The analysis is implemented as a series of Jupyter notebooks:

- **`01_data_acquisition.ipynb`**
  - Documents the data source, scope, and time range.
  - Loads the raw CSV.
  - Inspects shape, columns, and dtypes.
  - Defines the **expected schema** but intentionally performs **no cleaning** and **no plotting**.

- **`02_data_cleaning_standardization.ipynb`**
  - Standardizes column names and enforces the expected schema.
  - Filters to **global**, **prevalence**, **rate-per-100k** rows.
  - Enforces appropriate data types (`year` as integer, `value` as float, etc.).
  - Handles missing values explicitly (e.g., dropping rows with missing `year` or `value` and documenting the impact).
  - Performs light sanity checks (e.g., uniqueness of location/measure/metric, time coverage).
  - Saves a cleaned, analysis-ready CSV for downstream notebooks.

- **`03_long_term_trend_analysis.ipynb`**
  - Aggregates to **global total prevalence rate by year** (noting non-additivity caveats).
  - Computes **year-over-year (YoY) growth rates**.
  - Calculates **compound annual growth rates (CAGR)** between 1990 and 2019 for the global aggregate and per disorder.
  - Ranks disorders by CAGR over 1990–2019.
  - Produces:
    - A global trend line chart.
    - Disorder-level trend comparison charts (e.g., top disorders).
  - Includes clear markdown insights under each visual.

- **`04_contribution_analysis.ipynb`**
  - Computes disorder-level prevalence over time.
  - Calculates **composition shares** for 1990, 2010, and the latest year (each disorder’s share of total modeled prevalence rate in that year).
  - Computes **share-of-growth** between 1990 and 2019 (how much each disorder contributes to the change in the global total rate), with explicit non-additivity cautions.
  - Produces:
    - A stacked area chart of composition over time.
    - A bar chart of share-of-growth by disorder.

- **`05_covid_impact_analysis.ipynb`**
  - Defines **pre-COVID** (1990–2019) and **post-COVID** (2020–latest) periods.
  - Compares **mean levels** and **average YoY growth** between the two periods.
  - Performs a single, simple **Welch’s t-test** comparing pre- vs post-COVID annual prevalence rates.
  - Produces:
    - A trend line with a 2020 marker.
    - A pre vs post comparison plot (e.g., bar chart of mean rates).
  - Contains strong, explicit warnings that **all results are descriptive and non-causal**.

All final plots are exported into `reports/figures/` with clean titles, labeled axes, and a neutral color palette.

---

## Key (Non-Causal) Findings – Conceptual Summary

Exact numerical values will depend on the specific GBD release and data vintage used. However, **typical patterns observed in global mental health burden data** often include:

- **Persistent high burden**: Modeled global prevalence rates for common mental disorders (especially **depressive disorders** and **anxiety disorders**) remain high and relatively stable or slowly increasing over decades.
- **Gradual growth in some categories**: Certain conditions (e.g., **anxiety disorders**, some **substance use** and **eating disorders**) may show higher long-run growth rates than others, contributing disproportionately to the overall increase in the modeled burden.
- **Shifting composition**: The relative shares of disorders can shift across decades, with some categories increasing their share of the global modeled prevalence rate while others decline or remain flat.
- **Post-2020 levels**: Many GBD-style series show **elevated modeled prevalence rates around and after 2020**, particularly for anxiety and depressive disorders. This project treats such differences **purely descriptively** and does **not** interpret them as causal effects of COVID-19 without additional evidence.

> These findings are **illustrative** and intended as a template; users should re-run the analysis on their chosen dataset and **update the README** with precise, data-driven statements.

---

## Limitations

- **Modeled data**: GBD-style datasets are **modeled estimates**, not direct counts. They integrate heterogeneous sources (surveys, administrative data, literature) and make strong assumptions.
- **Comparability over time**: Changes in diagnostic criteria, awareness, measurement methods, and modeling approaches can affect trends, especially over multiple decades.
- **Non-additivity**: Summing prevalence rates across disorders **does not yield the prevalence of “any mental disorder”**, due to comorbidities and overlapping diagnostic categories.
- **Reporting bias**: Under-reporting and differential access to diagnosis and care may lead to **systematic underestimation or mis-estimation** in certain regions or populations.
- **COVID-19 analyses**: Pre vs post 2020 comparisons are **observational and descriptive** only. They **cannot establish causality** with respect to the pandemic or any other factor.

These limitations are discussed in more depth in `docs/methodology.md` and `docs/ethics.md`.

---

## Repository Navigation

- **Project root**
  - `README.md`: High-level project overview, key questions, data description, methodology summary, key (non-causal) findings, limitations, and navigation help.
  - `requirements.txt`: Python dependencies required to run the notebooks.

- **`notebooks/`**
  - `01_data_acquisition.ipynb`: Load and inspect the raw data, define schema.
  - `02_data_cleaning_standardization.ipynb`: Standardize, filter, type-cast, and save cleaned data.
  - `03_long_term_trend_analysis.ipynb`: Global trend and CAGR analysis with visuals.
  - `04_contribution_analysis.ipynb`: Composition and share-of-growth analysis with visuals.
  - `05_covid_impact_analysis.ipynb`: Pre vs post 2020 descriptive comparison and Welch’s t-test.

- **`reports/`**
  - `figures/`: Exported image files from the analysis notebooks (e.g., `.png` charts used in reports or slide decks).

- **`docs/`**
  - `methodology.md`: Detailed documentation of metric choices, growth calculations, aggregation logic, and handling of missing data.
  - `ethics.md`: Discussion of modeled data limitations, reporting bias, and responsible interpretation of global mental health statistics.

---

## Data Setup

1. **Create a data folder**:

   ```bash
   mkdir -p data
   ```

2. **Download a compatible CSV**  
   Obtain an IHME / GBD-style CSV containing mental health disorder estimates with the columns:

   - `year`
   - `disorder`
   - `measure`
   - `metric`
   - `location`
   - `value`

   Save it as:

   ```text
   data/mental_health_global_raw.csv
   ```

3. **Update paths if needed**  
   If you use a different filename or directory structure, update the paths specified in:

   - `notebooks/01_data_acquisition.ipynb`
   - `notebooks/02_data_cleaning_standardization.ipynb`

---

## Environment and Installation

Create and activate a virtual environment (recommended), then install dependencies:

```bash
cd global-mental-health-trends

python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate

pip install -r requirements.txt
```

Launch Jupyter and run the notebooks in order:

```bash
jupyter notebook
```

Then execute:

1. `01_data_acquisition.ipynb`
2. `02_data_cleaning_standardization.ipynb`
3. `03_long_term_trend_analysis.ipynb`
4. `04_contribution_analysis.ipynb`
5. `05_covid_impact_analysis.ipynb`

---

## Reproducibility Notes

- All transformations from raw to cleaned data happen in **notebook 02** and are **fully scripted**.
- Later notebooks (`03`–`05`) depend **only** on the cleaned CSV, not on ad hoc manipulations.
- Plots are saved programmatically to `reports/figures/` using deterministic file names so they can be reused in reports or slide decks.
- Any assumptions (e.g., how to treat missing values, how to define pre vs post periods) are documented in markdown cells in the relevant notebooks and in `docs/methodology.md`.

---

## Ethical and Interpretive Guidance

Global mental health statistics—especially modeled, aggregate estimates—can be **misinterpreted or overstated**. This project:

- Emphasizes **trends and composition** rather than precise point estimates.
- Treats all observed differences (including post-2020 changes) as **associations, not causal effects**.
- Encourages careful, contextualized communication of findings, particularly in public or policy settings.

For a deeper discussion, see `docs/ethics.md`.


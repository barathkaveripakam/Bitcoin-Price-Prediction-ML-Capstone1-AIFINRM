# Bitcoin Price Prediction --- Task 1: Exploratory Data Analysis (EDA)

AI in Finance & Risk Management \| Capstone Project 1

## Objective

Forecast the next calendar day's Bitcoin closing price (USD) using information available at the end of the current day. Task 1 investigates data quality, distributions, relationships and suitability for regression; it does not train a model.

## Input and notebook

-   `bitcoin_price_hist.csv`: Date, Open, High, Low, Close, Volume, Market Cap.

-   `Task1_Bitcoin_Price_EDA.ipynb`. \## Execution environment

-   Python 3, Jupyter Notebook or VS Code with a Python kernel.

-   Windows project directory: `D:\Barath Course\AI in Finance & Risk Management\Capstone`.

-   File-based processing using pandas; no database required.

-   Run notebook cells in order. Resolve failed assertions before proceeding. Restart and run all when changing upstream processing. Record counts are reference results, not hardcoded acceptance thresholds.

``` bash
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook Task1_Bitcoin_Price_EDA.ipynb
```

## Activity workflow

  --------------------------------------------------------------------------------------------------------------------------------------------
  Activity                            Purpose and expected output
  ----------------------------------- --------------------------------------------------------------------------------------------------------
  EDA01                               Load source CSV; confirm successful ingestion.

  EDA02                               Inspect dimensions, types, sample records and descriptive statistics.

  EDA03                               Detect raw nulls and parsing anomalies; parse an analytical copy without modifying the source.

  EDA04                               Derive next-calendar-day actual Close; inspect target distribution and missing labels.

  EDA05                               Univariate histograms and box plots; identify skewness and potential extremes.

  EDA06                               IQR outlier diagnostics and financial business-rule checks.

  EDA07                               Correlation heatmap and multivariate relationships; distinguish association from forecasting accuracy.

  EDA08                               Consolidated findings and Task 2 recommendations in the streamlined local workflow.
  --------------------------------------------------------------------------------------------------------------------------------------------

Version note: the available notebook still contains EDA08 time-series/risk analysis and EDA09 findings. The later local plan removes the former and renumbers findings EDA08. Follow the numbering in your actual notebook.

## Reference findings

  Measure                                         Observed result
  ------------------------------------ --------------------------
  Daily records                                             1,556
  Source columns                                                7
  Date range                             28 Apr 2013--31 Jul 2017
  Raw nulls                                                     0
  Volume hyphen placeholders                         243 (15.62%)
  Valid next-day targets                                    1,555
  Close skewness                                            2.496
  Target skewness                                           2.496
  Close IQR outliers                                           97
  Financial business-rule violations                            0

## Decisions and business significance

-   Target is actual next-day Close, not a prediction. The last record has no known label. Use chronological alignment and check for calendar gaps.
-   Missing Volume is not evidence of zero trading. The later Task 2 decision imputes hyphens as zero while retaining a missingness indicator; the original Task 1 notebook recommends treating them as missing.
-   Retain valid market extremes rather than automatically deleting or capping IQR outliers.
-   Evaluate log1p transformations in Task 2 and compare their predictive benefit in Task 3. Reduced skewness does not guarantee lower prediction error.
-   High price-level correlation can reflect common trends; it does not establish future forecasting accuracy.

## Outputs and acceptance criteria

Outputs are notebook tables, plots, target analysis and recommendations; no mandatory intermediate CSV is needed for Task 2. Confirm date parsing, numeric conversion, unique dates, correct next-day labels, documented anomalies and unchanged raw source. Investigate any failed financial rules. Task 2 independently reloads the original CSV.

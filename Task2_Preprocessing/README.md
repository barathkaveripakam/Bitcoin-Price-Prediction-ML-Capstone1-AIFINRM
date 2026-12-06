# Bitcoin Price Prediction --- Task 2: Data Preprocessing

AI in Finance & Risk Management \| Capstone Project 1

## Objective

Convert historical Bitcoin records into validated model-ready feature configurations. Preserve original history, document missingness, prevent future leakage and enable fair feature experiments in Task 3.

## Input and notebook

-   `bitcoin_price_hist.csv` (Task 1 findings guide decisions; Task 1 kernel is not required).

-   `Task2_Bitcoin_Data_Preprocessing_Updated.ipynb`. \## Execution environment

-   Python 3, Jupyter Notebook or VS Code with a Python kernel.

-   Windows project directory: `D:\Barath Course\AI in Finance & Risk Management\Capstone`.

-   File-based processing using pandas; no database required.

-   Run notebook cells in order. Resolve failed assertions before proceeding. Restart and run all when changing upstream processing. Record counts are reference results, not hardcoded acceptance thresholds.

``` bash
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook Task2_Bitcoin_Data_Preprocessing_Updated.ipynb
```

## Activity workflow

  -----------------------------------------------------------------------------------------------------------------
  Activity                            Purpose / expected result
  ----------------------------------- -----------------------------------------------------------------------------
  DC01                                Load original CSV.

  DC02                                Parse dates and numeric strings.

  DC03                                Impute Volume hyphens as zero; retain Volume_Missing indicator.

  DC04                                Derive next-calendar-day actual Close and target date.

  DC05                                Validate duplicate dates and calendar continuity.

  DC06                                Validate OHLC and financial business rules.

  DC07                                Reproduce IQR diagnostics; retain valid extremes.

  DC08                                Reconcile cleaned records and target alignment.

  DC09                                Export cleaned snapshot.

  CE01                                Identify categorical variables.

  CE02                                Assess cardinality of calendar categories.

  CE03                                Determine encoding applicability.

  CE04                                Define fixed calendar encoding schema.

  FC01                                Derive weekday, month, quarter and weekend.

  CE05                                Apply one-hot encoding.

  CE06                                Validate encoding groups.

  CE07                                Summarize encoding decisions.

  FC02                                Create daily range and open-close changes.

  FC03                                Calculate daily percentage return.

  FC04                                Create Close lags 1/3/7 and Volume lag 1.

  FC05                                Calculate Close moving averages 7/14/30.

  FC06                                Calculate seven-day rolling price standard deviation and return volatility.

  FC07                                Measure training-period skewness.

  FC08                                Create log1p price, Volume, Market Cap and target alternatives.

  FC09                                Compare skewness and distributions.

  FC10                                Validate features and model eligibility.

  FC11                                Check leakage and chronological split boundaries.

  FC12                                Export master features, subsets, manifest and exclusion reports.
  -----------------------------------------------------------------------------------------------------------------

CE05--CE07 follow FC01 because calendar attributes must exist before encoding.

## Feature configurations

  ------------------------------------------------------------------------------------------------------------------
  Experiment                                                                        Predictors Target
  --------------------- ---------------------------------------------------------------------- ---------------------
  baseline                41: five raw price/market-cap predictors plus 36 engineered features Next Close USD

  log_features                             41: replace five raw predictors with log1p versions Next Close USD

  log_target                                                            41 baseline predictors log1p next Close

  observed_volume                                    43: baseline plus Volume and Volume_Lag_1 Next Close USD
  ------------------------------------------------------------------------------------------------------------------

Task 3 adds original_only (five raw predictors) and optional log_return. The master file contains more columns than any one model uses; the manifest defines approved feature lists.

## Data eligibility and decisions

-   243 original Volume placeholders are imputed as zero, not assumed to represent actual trading. Observed-volume experiments require observed current and previous-day Volume.
-   The 30-day moving average requires 29 warm-up observations. These remain in the master dataset but are not eligible for baseline training.
-   The final row has no known next-day label. Two boundary-crossing observations are conservatively excluded from model partitions.
-   Reference counts: master 1,556; baseline eligible 1,524 (1,058 train, 232 validation, 234 test); observed Volume eligible 1,309 (843/232/234). Derive actual counts from the current data and manifest.
-   Use chronological 70/15/15 partition policy, not random shuffling. No future target or future-derived input is permitted.
-   Log1p compresses scale and may reduce skewness; Task 3 tests whether it improves USD prediction errors. Inverse log-target predictions with expm1.

## Outputs --- Task2_Output_Final

  -------------------------------------------------------------------------------------------------------------------------------
  File                                    Purpose
  --------------------------------------- ---------------------------------------------------------------------------------------
  bitcoin_features_final.csv              Consolidated master input for Task 3

  tmp_feature_manifest.json               Feature lists, target definitions, split and eligibility metadata; required by Task 3

  tmp_bitcoin_cleaned.csv                 Cleaned snapshot

  tmp_skewness_comparison.csv             Transformation diagnostics

  tmp_bitcoin_model_baseline.csv          Eligible baseline subset

  tmp_bitcoin_model_log_features.csv      Eligible log-input subset

  tmp_bitcoin_model_log_target.csv        Eligible log-target subset

  tmp_bitcoin_model_observed_volume.csv   Eligible observed-volume subset

  tmp_data_eligibility_summary.csv        Eligibility counts

  tmp_feature_missing_summary.csv         Feature-level missingness

  tmp_data_eligibility_details.csv        Exclusion categories and reasons
  -------------------------------------------------------------------------------------------------------------------------------

## Acceptance criteria

All historical rows retained in master; source unchanged; valid dates and targets reconciled; one-hot groups validated; eligible X/y finite; no future labels in predictors; split boundaries respected; exclusion counts reconcile; master CSV and manifest generated. Keep the manifest even though its filename begins with tmp\_.

# Bitcoin Price Prediction --- Task 3: Model Building and Evaluation

AI in Finance & Risk Management \| Capstone Project 1

## Objective

Compare regression algorithms, feature configurations and limited hyperparameter alternatives to select a trained model for next-day Bitcoin closing price prediction. Evaluate the frozen model on unseen historical test data against Persistence.

## Input and notebook

-   `Task2_Output_Final/bitcoin_features_final.csv`.

-   `Task2_Output_Final/tmp_feature_manifest.json`.

-   `Task3_Bitcoin_Model_Building_Evaluation_Detailed.ipynb` (plus later local cell replacements discussed in the project). \## Execution environment

-   Python 3, Jupyter Notebook or VS Code with a Python kernel.

-   Windows project directory: `D:\Barath Course\AI in Finance & Risk Management\Capstone`.

-   File-based processing using pandas; no database required.

-   Run notebook cells in order. Resolve failed assertions before proceeding. Restart and run all when changing upstream processing. Record counts are reference results, not hardcoded acceptance thresholds.

``` bash
pip install pandas numpy matplotlib scikit-learn xgboost joblib jupyter
jupyter notebook Task3_Bitcoin_Model_Building_Evaluation_Detailed.ipynb
```

## Activity workflow

  --------------------------------------------------------------------------------------------------------------------
  Stage                   Activity                Purpose / expected result
  ----------------------- ----------------------- --------------------------------------------------------------------
  Preparation             MB01                    Load master and manifest; configure seed and optional log return.

  Preparation             MB02                    Reconstruct feature eligibility and exclusion audit.

  Preparation             MB03                    Build chronological partitions and common evaluation dates.

  Preparation             MB04                    Separate predictors X and target y; inspect variable lists.

  Preparation             MB05                    Define metrics and inverse target transformations.

  Preparation             MB06                    Configure algorithms, training and prediction audit functions.

  Baseline                MB07                    Persistence: next Close equals current Close; no training.

  Baseline                MB08                    Fit Linear Regression; predict validation; save baseline model.

  Baseline                MB09                    Reconcile and compare baseline predictions and metrics.

  Spot-check              MB10                    Decision Tree Regressor.

  Spot-check              MB11                    Random Forest Regressor (bagging).

  Spot-check              MB12                    XGBoost Regressor (gradient boosting).

  Spot-check              MB13                    Rank initial models by validation RMSE.

  CV                      MB14                    Set up three expanding chronological folds with gap=1.

  CV                      MB15                    Cross-validate four algorithms on training only; mean/std RMSE.

  Features                MB16                    Compare original-only and engineered baseline on matched dates.

  Features                MB17                    Evaluate log-input representation.

  Features                MB18                    Evaluate log-target and optional log-return representation.

  Features                MB19                    Compare observed Volume against matched-history baseline.

  Selection               MB20                    Rank configurations by validation RMSE then MAE; shortlist.

  Tuning                  MB21                    Evaluate parameter trials using mean training-fold CV RMSE.

  Selection               MB22                    Compare initial/tuned candidates on validation; freeze winner.

  Final                   MB23                    Evaluate frozen model and Persistence on common unseen test dates.

  Final                   MB24                    Visualize price tracking and comparative errors.

  Final                   MB25                    Analyze residuals and limitations.

  Final                   MB26                    Export fitted model, metadata, results and final summary.
  --------------------------------------------------------------------------------------------------------------------

## Models and feature experiments

Linear Regression is the simple trained baseline. Decision Tree captures nonlinear splits; Random Forest averages randomized trees (bagging); XGBoost adds trees sequentially (boosting). Logistic Regression is excluded because the target is continuous, not a class. LightGBM and SVR are outside the selected scope.

  Configuration                                            Predictors Training target
  ----------------------- ------------------------------------------- ------------------------------
  original_only              5 raw Open, High, Low, Close, Market Cap USD Close
  baseline                                        41 raw + engineered USD Close
  log_features              41, five raw predictors replaced by log1p USD Close
  log_target                                              41 baseline log1p Close
  observed_volume               43 baseline + observed Volume and lag USD Close
  log_return (optional)                                   41 baseline ln(next Close/current Close)

Log-target predictions use expm1; log-return predictions use current Close × exp(predicted return). Compare all errors in USD. The available notebook defaults ENABLE_LOG_RETURN=False. If enabled, restart and run all Task 3 cells. Original-only uses matched baseline training dates during comparison; observed-volume contribution is tested against a baseline trained on the same observed-volume history.

## Evaluation metrics and selection policy

  -------------------------------------------------------------------------------------------------------------------
  Metric                  Meaning                                                             Preference
  ----------------------- ------------------------------------------------------------------- -----------------------
  MAE                     Mean absolute USD error                                             Lower

  RMSE                    Root mean squared USD error; penalizes large errors                 Lower (primary)

  R²                      Fit relative to mean actual price                                   Higher

  MAPE                    Mean absolute percentage error                                      Lower

  Directional accuracy    Matching actual and predicted direction relative to current Close   Higher

  CV RMSE                 Mean RMSE across expanding training folds                           Lower

  CV RMSE std             Variation across fold RMSE values                                   Lower generally
  -------------------------------------------------------------------------------------------------------------------

CV RMSE selects tuning parameters; holdout validation RMSE (then MAE) selects the final candidate. Test RMSE is an independent final assessment, not a selection criterion. The saved notebook shortlists top three configurations; an alternative best-per-algorithm shortlist was proposed later, but its local adoption is unconfirmed. Persistence remains a benchmark, even if it beats all trained models.

## Reference results from the project

  ------------------------------------------------------------------------------------
  Initial baseline configuration       Validation RMSE (USD)        Mean CV RMSE (USD)
  -------------------------------- ------------------------- -------------------------
  Persistence                                        16.0300     Not evaluated in MB15

  Linear Regression                                  16.7187                   30.7988

  Random Forest                                      23.7507                   67.0223

  XGBoost                                            25.9644                   52.4897

  Decision Tree                                      35.5891                   79.9946
  ------------------------------------------------------------------------------------

The user's later MB26 output identifies Linear Regression / original_only / initial as the selected trained model, using five raw predictors. Feature engineering and log transformations were evaluated but were not selected for that run. This does not establish that the model beats Persistence. The user's final numerical test metrics and selected-configuration CV RMSE are not confirmed here; use the actual local JSON and CSV. The screenshot confirms 234 test records, target dates 10 Dec 2016--31 Jul 2017.

## Output files --- Task3_Output

Core outputs from the available notebook:

  -----------------------------------------------------------------------------------------------------
  File                                                            Purpose
  --------------------------------------------------------------- -------------------------------------
  bitcoin_model_final.joblib                                      Frozen fitted estimator

  model_summary_final.json                                        Model configuration and metadata

  test_metrics_final.csv                                          Held-out comparison metrics

  test_predictions_final.csv                                      Record-level final predictions

  tmp_linear_regression_baseline.joblib                           Trained baseline artifact

  tmp_cv_scores.csv                                               Fold-level CV metrics

  tmp_validation_ranking.csv                                      Configuration ranking

  tmp_tuning_trials.csv                                           Parameter trials and CV RMSE

  tmp_final_selection.csv                                         Initial/tuned validation comparison

  tmp_volume_comparison.csv                                       Matched-history Volume experiment

  tmp_eligibility_audit.csv / tmp_partition_counts.csv            Eligibility and partition audit

  tmp_eligibility_details.csv / tmp_feature_missing_details.csv   Exclusion and missingness details

  tmp\_\*\_predictions.csv                                        Record-level prediction audits
  -----------------------------------------------------------------------------------------------------

### Enhanced MB24 visualizations (latest replacement code)

  View                    PNG file
  ----------------------- --------------------------------------------
  Full price comparison   actual_vs_predicted_final.png
  First window            actual_vs_predicted_initial_zoom_final.png
  Middle window           actual_vs_predicted_middle_zoom_final.png
  Last window             actual_vs_predicted_zoom_final.png
  Scatter comparison      actual_vs_predicted_scatter_final.png
  Absolute error          prediction_error_comparison_final.png
  Cumulative MAE          cumulative_mae_comparison_final.png

The default detailed window is 15 records; all metrics use the full eligible test set. Supporting files: tmp_prediction_visualization_data.csv, prediction_comparison_summary_final.csv, prediction_visualization_metrics_final.csv, tmp_mb24_chart_verification.csv. Explicit IPython image display is used to avoid relying solely on plt.show().

### Enhanced MB23, MB25 and MB26 outputs

-   MB23: test_metric_comparison_final.png.
-   MB25: residuals_final.png, residual_diagnostics_final.png, residual_summary_final.csv, residual_details_final.csv, top_prediction_errors_final.csv. Residual = actual − predicted; positive means underprediction.
-   MB26: model_summary_diagram_final.png, model_configuration_final.csv, selected_features_final.csv, final_output_verification.csv. JSON stores structured metadata; the diagram is a separate PNG. The expanded MB26 verification list needs to include the newer MB24 charts if comprehensive verification is required.

These enhanced outputs describe the later replacement code, not verified files in the available saved notebook. Apply the relevant local replacements before expecting them.

## Acceptance criteria and future inference

-   Verify eligible predictors and targets, chronological boundaries and common evaluation dates; no leakage or test-driven tuning.
-   Reconcile record-level prediction errors to reported MAE/RMSE; confirm all expected chart files are nonempty.
-   Verify final joblib and metadata; load trusted joblib files only with compatible library versions. Supply features in the exact saved order and apply the documented inverse target transformation if required.
-   Report actual benchmark outcome, residual limitations, historical regime changes and missing external drivers. This is a historical research model, not validated for live trading.
-   When only changing MB24--MB26 presentation, retain the active kernel and existing MB23 predictions; no retraining is needed. If the kernel is restarted, recreate required state in order.

# Bitcoin-Price-Prediction-ML-Capstone1-AIFINRM
End-to-end Bitcoin price prediction using Machine Learning, covering exploratory data analysis, feature engineering, time-series cross-validation, model selection, hyperparameter tuning and persistence benchmark evaluation.
# Bitcoin Price Prediction Using Machine Learning

## Project Overview

An end-to-end Machine Learning project focused on predicting Bitcoin's next-day closing price using historical market data.

The project demonstrates practical applications of Artificial Intelligence, Data Analytics, Machine Learning and Financial Risk Management.

## Business Problem

Bitcoin price volatility creates uncertainty in financial valuation and risk monitoring. This project evaluates whether Machine Learning models can improve next-day price predictions compared with a simple persistence benchmark.

## Project Objectives

- Perform Exploratory Data Analysis (EDA).
- Identify data quality issues and missing values.
- Perform data cleaning and feature engineering.
- Evaluate multiple Machine Learning algorithms.
- Implement time-series cross-validation.
- Perform hyperparameter tuning and model selection.
- Evaluate prediction accuracy against a persistence benchmark.

## Project Implementation

| Task | Description |
|---|---|
| Task 1 | Exploratory Data Analysis |
| Task 2 | Data Preprocessing and Feature Engineering |
| Task 3 | Model Building and Evaluation |

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- XGBoost
- Joblib

## Machine Learning Algorithms

- Linear Regression
- Decision Tree Regression
- Random Forest Regression
- XGBoost Regression

## Dataset

- Source: Kaggle
- Dataset: bitcoin_price_hist.csv
- Historical period: April 2013 – July 2017
- Original records: 1,556
- Original variables: 7

Dataset redistribution is subject to the original dataset licence.

## Target Variable

Next-day Bitcoin closing price in USD.

## Final Selected Model

Linear Regression.

Selected independent variables:

- Open
- High
- Low
- Close
- Market Cap

## Model Performance

| Evaluation Metric | Linear Regression | Persistence |
|---|---:|---:|
| MAE (USD) | 52.85 | 49.83 |
| RMSE (USD) | 82.00 | 79.34 |
| R² | 0.9860 | 0.9869 |
| MAPE (%) | 3.17 | 2.92 |
| Directional Accuracy (%) | 38.03 | 0.43 |

## Key Findings

- Linear Regression was selected as the best-performing trained model.
- Original features performed better than the evaluated engineered feature configurations among trained candidates.
- The persistence benchmark achieved lower test price prediction errors.
- Increased model complexity does not necessarily improve prediction accuracy.
- Feature selection should be based on measurable performance.

## Execution Environment & Portability

The notebooks were developed and executed in a local Windows environment using Python and Jupyter Notebook.

The original input and output directory paths have been retained to preserve the project implementation and execution evidence.

Users intending to execute the notebooks in a different environment may need to configure the file paths and install the required Python dependencies.

This repository is primarily maintained as a professional project portfolio to demonstrate technical implementation, analytical capabilities, methodology and model evaluation.

For execution assistance, technical discussions, collaboration or source code usage permissions, please contact the author through GitHub.
## Dataset & Data Source

The historical Bitcoin price dataset used in this project was obtained from Kaggle.

- **Source:** Kaggle
- **Dataset file:** bitcoin_price_hist.csv
- **Historical period:** 28 April 2013 – 31 July 2017
- **Total records:** 1,556
- **Original variables:** 7
- **Data frequency:** Daily
- **Currency:** USD

### Dataset Attributes

| Attribute | Description |
|---|---|
| Date | Historical observation date |
| Open | Opening price |
| High | Highest price |
| Low | Lowest price |
| Close | Closing price |
| Volume | Trading volume |
| Market Cap | Market capitalization |

### Data Ownership & Attribution

The original dataset remains subject to its respective ownership and licensing terms. The author does not claim ownership of the original dataset.

The dataset has been used for educational, research and professional portfolio demonstration purposes.

The author's copyright notice applies to the author's own code, analytical implementation and documentation, not to third-party datasets or libraries.
## Disclaimer

This project is intended for educational, research and professional portfolio demonstration purposes. It does not constitute financial, investment or trading advice.

## Author

**Barath Kaveripakam**

Professional interests:

- Artificial Intelligence and Machine Learning
- Agentic AI
- Banking and Financial Services
- Business Data Analysis
- Data Management and Data Modelling

## Copyright and Usage Permissions

Copyright © 2026 Barath Kaveripakam. All rights reserved.

Prior written permission is required to reuse, modify, redistribute or commercially use the author's source code, except as permitted by applicable law or platform terms.

Refer to the LICENSE file for further details.

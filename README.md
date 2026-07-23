The study compares the predictive capacity of the Random Forest Regressor (RFR) against traditional Ridge Regression to estimate Non-Discretionary Accruals and detect Earnings Management (EM) anomalies within the highly volatile Information and Communication Technology (ICT) sector in the Americas.
By leveraging advanced data preprocessing (Winsorization, Median Imputation, Fixed Effects) and Machine Learning, this project provides a data-driven screening tool for isolating the discretionary portion of profits, offering auditors and investors a superior metric for assessing accounting risk.


📊 Dataset
Source: Refinitiv Eikon (Financial Statements: Balance Sheet, Income Statement, Cash Flow).
Sample: Unbalanced panel data of publicly traded, non-financial companies in the ICT sector (Americas).
Timeframe: 2012 – 2025 (14 years).
Observations: 6,776 valid firm-year observations (after initial filtering and cleaning).
File: REGRESSAO_FINAL_AJUSTADA_INTANGIVEIS.csv
Note: Ensure you update this link if your file is in a specific folder within the repo.

Key Variables in the Dataset:
OA_A: Operational Accruals (Dependent Variable, $Y$).
INV_A_Lag: Inverse of Total Assets ($1/A_{t-1}$).
DREV_AR_A_Lag: Adjusted Revenue Variation ($\Delta REV - \Delta AR$).
INT_A_Lag: Normalized Intangible Assets.
ROA_A_Lag: Return on Assets (Previous Year).
Mean_OA: Historical Average of Accruals (Company-specific control).
Year_Factor: Time Fixed Effects.


🛠️ Methodology & Code Structure: The empirical pipeline integrates Python (for data extraction/wrangling) and R (for advanced statistical modeling and machine learning implementation).

1. Data Wrangling (Python)
The initial processing of the raw Refinitiv data was conducted in Python to ensure temporal harmonization, numerical conversion, and the calculation of flow variables (Feature Engineering based on the Modified Jones Model).

2. Modeling & Validation (R / RStudio)
The core analysis, available in the main R script, utilizes the caret, ranger, and glmnet packages. The script performs:
Preprocessing: Median imputation and Winsorization (1st and 99th percentiles) to handle extreme outliers.
Model Training (5-fold Cross-Validation):
Baseline Model: Ridge Regression (optimized for multicollinearity).
ML Model: Random Forest Regressor (capturing non-linear dynamics).
Evaluation: Performance metrics calculation (RMSE, MAE, R²).
Anomaly Detection: Calculation of Discretionary Accruals ($DA = OA\_A - NDA\_Predicted$) to generate the final risk rankings.
Stratification: Analysis across four Total Asset quartiles (Small to Large Caps).

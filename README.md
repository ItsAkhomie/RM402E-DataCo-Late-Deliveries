# Why are DataCo's orders late? — RM402E Statistics & Data Analysis

Rennes School of Business · Group project · December 2026  
Team: Akash, Dennis, Ashley, Muktee, Pravallika, Rithish

## Question
Why are many DataCo deliveries late, and can delivery risk be flagged at checkout?

## Data
[DataCo Smart Supply Chain (Kaggle)](https://www.kaggle.com/datasets/shashwatwork/dataco-smart-supply-chain-for-big-data-analysis): 180,519 order lines, 53 original columns, 2015–January 2018. The team’s cleaned dataset contains 41 columns and no missing values. There are 65,752 distinct orders, of which 62,897 are non-canceled.

## Method
Cleaning → seven exploratory charts → normality and probabilities → Wilcoxon, Mann–Whitney and chi-square → delivery-promise simulation and quarterly trends → Logistic Regression and Random Forest → grouped cross-validation, ROC/AUC, threshold analysis and Gradient Boosting → recommendations.

## Key findings
- 54.83% of all order lines are flagged late; 57.31% of unique non-canceled orders are late. First Class is late for 100% of non-canceled orders and Second Class for 80%.
- The hypothetical change in promises reduces lateness from 57.31% to 31.64% for non-canceled orders. This is a scenario, not an observed intervention.
- Shipping mode is associated with lateness; the Mann–Whitney test finds insufficient evidence of a difference in total order-profit distributions (p = 0.342).
- Random Forest with all features achieves 71.62% accuracy versus a 54.84% majority baseline, ROC AUC 0.7673, and grouped five-fold mean accuracy 71.93%. Gradient Boosting reaches 71.61% accuracy, AUC 0.7671.
- Scheduled shipping days are the strongest feature. An alert threshold of 0.4 improves recall at the cost of precision. The model predicts a recorded flag, not guaranteed delivery success.

## How to run
1. Open [RM402E_DataCo_Final.ipynb](./RM402E_DataCo_Final.ipynb) in Google Colab (or Jupyter).
2. Put the team’s existing 41-column cleaned CSV in the shared Drive folder `/content/drive/MyDrive/RM402E_Project/`, ideally named `DataCo_clean.csv`. The supplied names `DataCo_Cleaned.csv` and `DataCo_Cleaned(1).csv` also work. Edit `PATH` in the setup cell if your Drive folder differs. Local files and Colab upload are supported.
3. Restart the runtime and run all. If the original raw CSV is provided instead, the notebook can reproduce the team’s cleaning steps; the raw file was not included in the tested handover.
4. Keep the dataset in Drive. Commit only notebooks and this README to GitHub. The full final notebook was executed on the supplied cleaned CSV; raw-to-clean checks and Google Drive/GitHub access require verification by the team.

## Notebooks
- `01_cleaning.ipynb` — cleaning
- `02_stats.ipynb` — Q1 and Q2
- `03_ml.ipynb` — Q3 and Q4
- `04_charts.ipynb` — exploratory charts
- `05_extras_rithish.ipynb` — E1 and E2
- `06_extras_akash.ipynb` — E3
- `RM402E_DataCo_Final.ipynb` — integrated submission

## Evaluation notes
The actual cleaned schema differs from the original brief. To avoid order-level leakage, model splits and cross-validation group by order ID. Post-delivery variables, identifiers and profit-related variables of uncertain availability are excluded. Both Random Forest variants use 100 trees and maximum depth 12, matching the E3 configuration. The final model comparison uses all order lines with a grouped 80/20 split; thresholds are assessed on separate validation orders. The reported metrics apply to this evaluation, not the brief’s illustrative 30,000-line sample.

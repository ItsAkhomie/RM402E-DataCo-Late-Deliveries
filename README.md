# Why are DataCo's orders late?

RM402E Statistics & Data Analysis · Rennes School of Business · December 2026

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ItsAkhomie/RM402E-DataCo-Late-Deliveries/blob/main/RM402E_DataCo_Final.ipynb)

57% of DataCo's delivered orders arrive late. We look at why, and whether a late order can be predicted when it is placed.

<p align="center"><img src="images/late_by_shipping_mode.png" width="520" alt="Share of late orders by shipping mode"></p>

## Key findings

- **The fast shipping modes promise too much.** First Class promises 1 day and always takes 2, so every First Class order is late. Second Class promises 2 days, takes 4, and is late 80% of the time.
- **Realistic promises would cut late orders from 57% to 32%**, without changing anything in the warehouse.
- **Lateness is the same in every market and doesn't affect profit** (Mann–Whitney p = 0.34).
- **Late orders can be predicted with 71–72% accuracy** (baseline 57%), mostly from the shipping mode and the promised delivery time.

<p align="center">
  <img src="images/promised_vs_real_days.png" width="48%" alt="Promised vs real shipping days">
  <img src="images/what_if_realistic_promises.png" width="48%" alt="Late orders today vs with realistic promises">
</p>

## Team

| Name | Contribution | LinkedIn |
|---|---|---|
| Rithish | Data cleaning, what-if simulation, trend | [Profile](https://www.linkedin.com/in/rithish-ragavendhra-muralidharan-972085367/) |
| Dennis | Probabilities and hypothesis tests | [Profile](https://www.linkedin.com/in/dennis-seyram-aglago-cofie-513570135/) |
| Muktee Tolani | Machine learning, recommendations, coordination | [Profile](https://www.linkedin.com/in/mukteetolani/) |
| Ashley | Exploratory charts | [Profile](https://www.linkedin.com/in/ashleytheresalopez/) |
| Pravallika | Exploratory charts, README | [Profile](https://www.linkedin.com/in/pravalika-gunnala) |
| Akash | Model evaluation, integration | [Profile](https://www.linkedin.com/in/akash-radhakrishna-pillai-60ab4a2a2?utm_source=share_via&utm_content=profile&utm_medium=member_ios) |

## Data

[DataCo Smart Supply Chain](https://www.kaggle.com/datasets/shashwatwork/dataco-smart-supply-chain-for-big-data-analysis) (Kaggle): 180,519 order lines, 65,752 orders, 2015 to January 2018. After cleaning, 41 columns and no missing values ([methodology](docs/data_cleaning_methodology.md), [data dictionary](docs/data_dictionary.csv)). Lateness is analysed on the 62,897 delivered orders. The dataset itself is not stored in this repo.

## Project

| Part | Method | Notebook |
|---|---|---|
| Cleaning | Missing values, duplicates, privacy, outliers | [01_cleaning](notebooks/01_cleaning.ipynb) |
| Q1 | Normality checks, normal vs real probabilities | [02_stats](notebooks/02_stats.ipynb) |
| Q2 | Wilcoxon, Mann–Whitney, chi-square | [02_stats](notebooks/02_stats.ipynb) |
| Charts | 7 exploratory charts | [04_charts](notebooks/04_charts.ipynb) |
| Extras | What-if simulation, quarterly trend | [05_extras_rithish](notebooks/05_extras_rithish.ipynb) |
| Q3 | Logistic Regression and Random Forest, overfitting check, top 10 factors | [03_ml](notebooks/03_ml.ipynb) |
| Extras | Cross-validation, ROC/AUC, thresholds, Gradient Boosting | [06_extras_akash](notebooks/06_extras_akash.ipynb) |
| Q4 | Recommendations | [Final notebook](RM402E_DataCo_Final.ipynb) |

[`RM402E_DataCo_Final.ipynb`](RM402E_DataCo_Final.ipynb) puts everything together. The `notebooks/` folder has each person's working notebook.

## How to run

Open the final notebook with the **Open in Colab** button, put `DataCo_Cleaned.csv` in your Google Drive, set `PATH` in the first code cell to that folder, and run all cells. To run locally: `pip install -r requirements.txt`.

# Titanic survival analysis | Elevate Labs Task 5

How did survival vary by passenger class and sex, and how were age and fare related to the outcome?

![Survival rates by class and sex](Visualizations/1_survival.png)

## Main findings

- 342 of 891 passengers survived (38.4%).
- Survival was 63.0% in first class, 47.3% in second and 24.2% in third.
- The largest female–male survival gap was in second class (76.4 percentage points).

## Reproduce the analysis

Open Titanic_EDA.ipynb in Jupyter with train.csv in the same directory. Install pandas, matplotlib and seaborn if needed, then run all cells. In Google Colab, upload the notebook and choose train.csv when prompted.

The notebook checks missing values and duplicates, summarizes the data and compares groups using six charts. All 891 passengers contribute to survival rates. Age plots use the 714 recorded ages. The results describe associations in the training sample and cannot establish causation.

## Files

- Titanic_EDA.ipynb contains Python code, output and observations.
- Titanic_EDA_Report.pdf summarizes the findings.
- Visualizations contains six PNG charts.
- train.csv comes from the [Kaggle Titanic competition](https://www.kaggle.com/competitions/titanic/data).

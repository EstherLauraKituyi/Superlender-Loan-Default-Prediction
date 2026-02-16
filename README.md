# SuperLender Loan Default Prediction

## Project Overview
This project was part of a Zindi challenge for SuperLender, a digital lending company. The goal was to build a model that predicts whether a loan will be "Good" or "Bad" based on two risk drivers: **Willingness to Pay** and **Ability to Pay**.

## The Achievement
* **Initial Rank:** 1842
* **Current Rank:** 351 (Significant improvement through feature engineering)

## Key Features Created
- **Age:** Extracted from birthdates to capture life-stage stability.
- **Interest Ratio:** Calculated to see the impact of high interest on default rates.
- **Loan History:** Aggregated previous loan data to assess "Willingness to pay."

## Insights
![Feature Importance](feature_importance.png)
The model identified that Age and Previous Loan History were the primary drivers for predicting repayment.

## Tech Stack
- Python (Pandas, Matplotlib, Seaborn)
- Scikit-Learn (Random Forest)

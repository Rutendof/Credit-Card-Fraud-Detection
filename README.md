<div align="center">

# Credit Card Fraud Detection

**Four classifiers compared on 568,630 card transactions, with a Flask form to try the model and a Power BI report.**

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-337AB7)
![Flask](https://img.shields.io/badge/Flask-000000?logo=flask&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?logo=powerbi&logoColor=black)

</div>

<table>
<tr>
<td width="50%"><img src="docs/class-distribution.png" alt="Bar chart: the dataset has equal numbers of normal and fraud transactions"><br><sub><b>The data is balanced.</b> Half the transactions are fraud, unlike real card traffic.</sub></td>
<td width="50%"><img src="docs/roc-curve.png" alt="ROC curve for logistic regression with AUC 0.999"><br><sub><b>ROC curve</b> for logistic regression (AUC 0.999 on this dataset).</sub></td>
</tr>
</table>

<div align="center">
<img src="docs/web-form.png" alt="The Flask web form used to try the model" width="640"><br><sub><b>The web form</b> for trying the model.</sub>
</div>

## Overview

| | |
|---|---|
| **Data** | 568,630 anonymised card transactions (features V1 to V28 and Amount, plus an id column) from the 2023 credit card fraud dataset |
| **Task** | Classify each transaction as normal or fraud |
| **Models** | Logistic regression, random forest, XGBoost, and an ensemble |
| **Evaluation** | 113,726-transaction test set, plus 5-fold stratified cross-validation (mean ROC-AUC 0.999) |
| **Serving** | Flask web form that returns a prediction for the features you enter |

> **How to read the scores.** This dataset is perfectly balanced, so the near-perfect results below are expected. They are **not** a claim about real-world performance, where fraud is rare and precision would fall sharply.

## Method

1. Explore the data: class balance, amounts, correlations.
2. Standardise `Amount`; split into train and test.
3. Apply SMOTE to the training data.
4. Train the four models, tune with GridSearchCV, and check stability with cross-validation.
5. Choose the logistic regression decision threshold by best F1 (0.70).
6. Save the model and serve it through Flask.

## Results on the test set (113,726 rows)

| Model | False positives | Missed frauds |
|---|---:|---:|
| Logistic regression (threshold 0.70) | 0 | 93 |
| Random forest | 2 | 26 |
| XGBoost | 7 | 23 |
| Ensemble | 18 | 35 |

Every model scores about 99.8% to 100% on precision and recall.

## Limitations

- Balanced data: real fraud is rare, so precision would fall at a realistic base rate.
- Features are anonymised, so the model cannot be explained in business terms.
- SMOTE is applied to data that is already balanced, which adds little.
- No time-based split: transactions from the same period appear in both train and test.

## Next steps

Re-run on the original highly imbalanced fraud dataset, evaluate with precision-recall curves, and choose the threshold by the cost of a missed fraud versus a false alarm.

## Run it

```bash
pip install flask numpy scikit-learn xgboost joblib imbalanced-learn pandas
# run the notebook once to train and save the model, then:
python app.py        # Flask form on http://localhost:5000
```

The trained model file and the dataset are not stored in this repository (the data is large); the notebook trains and saves the model.

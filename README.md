# Credit Card Fraud Detection

Comparing classifiers that flag fraudulent card transactions, with a small web form to try the model and a Power BI report.

## Data
568,630 anonymised card transactions (features V1 to V28 and Amount, plus an id column) from the 2023 credit card fraud dataset. **This dataset is balanced: half the transactions are fraud and half are not.** Real card traffic is the opposite (fraud is a tiny fraction of transactions), so the scores below should not be read as how these models would perform in production.

## What the notebook does
1. Explores the data (class balance, amounts, correlations).
2. Standardises `Amount` and splits train and test (test set: 113,726 transactions).
3. Applies SMOTE to the training data.
4. Trains logistic regression, random forest, XGBoost and an ensemble, tunes with GridSearchCV and checks stability with 5-fold stratified cross-validation (mean ROC-AUC 0.999).
5. Chooses a decision threshold for logistic regression by best F1 (0.70).
6. Saves the model and serves it through a Flask form.

## Results recorded in the notebook (test set, 113,726 rows)

| Model | False positives | Missed frauds (false negatives) |
|---|---|---|
| Logistic regression (threshold 0.70) | 0 | 93 |
| Random forest | 2 | 26 |
| XGBoost | 7 | 23 |
| Ensemble | 18 | 35 |

Every model scores about 99.8% to 100% on precision and recall. That is expected on a perfectly balanced, clean dataset and is **not** a claim about real-world performance.

## Limitations
- Balanced data; real fraud is rare, so precision would fall sharply at a realistic base rate.
- Features are anonymised, so the model cannot be explained in business terms.
- SMOTE is applied to data that is already balanced, which adds little.
- No time-based split; transactions from the same period appear in train and test.

## Next steps
Re-run on the original highly imbalanced fraud dataset, evaluate with precision-recall curves, and choose the threshold by the cost of a missed fraud versus a false alarm.

## Run it
```bash
pip install flask numpy scikit-learn xgboost joblib imbalanced-learn pandas
# run the notebook once to train and save the model, then:
python app.py        # Flask form on http://localhost:5000
```
The trained model file and the dataset are not stored in this repository (the data is large); the notebook trains and saves the model.

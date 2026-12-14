# Bank Marketing: Term Deposit Subscription

Predict whether a client will subscribe to a term deposit after a marketing call (imbalanced binary classification).

- **Notebook:** [`ML_Bank_Marketing_Project.ipynb`](ML_Bank_Marketing_Project.ipynb)
- **Dataset:** Bank Marketing Dataset (4,521 records, 16 features, target `y`). Save it as `bank.csv` (`;` separated) in this folder.
- **Algorithms:** Logistic Regression, KNN, Decision Tree, Random Forest, SVM

## Key challenge
The target is about 88% "no" vs 12% "yes", so Accuracy alone is misleading. Models are ranked by F1 and Recall of the "yes" class, plus ROC-AUC.

## Highlights
- Effect of `class_weight='balanced'` on Recall vs Precision trade-off
- SVM had the best test F1 and ROC-AUC. Logistic Regression had the highest Recall among tuned models.
- KNN fails on the minority class because it has no class weighting
- Overfitting reduced by limiting depth and raising `min_samples_leaf`

## Limitations
Only 104 positive cases in the test set, so differences between top models are small.

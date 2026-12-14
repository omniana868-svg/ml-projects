# Heart Disease Prediction

Predict the presence of heart disease from clinical features (binary classification).

- **Notebook:** [`ML_Heart_Disease_Project.ipynb`](ML_Heart_Disease_Project.ipynb)
- **Dataset:** Heart Failure Prediction Dataset (918 records, 11 features, target `HeartDisease`). Save it as `heart.csv` in this folder.
- **Algorithms:** Logistic Regression, KNN, Decision Tree, Random Forest, SVM

## Approach
- EDA, then imputation of invalid zero cholesterol values with the median
- One-hot encoding and scaling
- Hyperparameter tuning with GridSearchCV (5-fold CV), compared on one held-out test set
- Metrics: Accuracy, Precision, Recall, F1, ROC-AUC. Recall gets extra weight because a missed patient is the costlier error.
- Overfitting analysis with train-test gaps and validation curves

## Key predictors
`ST_Slope`, `Oldpeak`, `ExerciseAngina`, and `MaxHR` rank highest in the Random Forest importance plot.

## Limitations
Small dataset, single train/test split, median imputation may add bias, no external validation, limited hyperparameter grid.

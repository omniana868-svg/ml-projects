# Machine Learning Projects

A collection of three end-to-end machine learning notebooks covering classification, regression, clustering, and model evaluation with scikit-learn.

| Project | Task | Algorithms | Folder |
|---|---|---|---|
| Heart Disease Prediction | Binary classification | Logistic Regression, KNN, Decision Tree, Random Forest, SVM | [`heart-disease`](heart-disease) |
| Bank Marketing (Term Deposit) | Imbalanced binary classification | Logistic Regression, KNN, Decision Tree, Random Forest, SVM | [`bank-marketing`](bank-marketing) |
| Student Performance | Preprocessing, regression, clustering, classification | Linear Regression, K-Means, Random Forest, Logistic Regression | [`student-performance`](student-performance) |

## Getting started

```bash
git clone https://github.com/omniana868-svg/ml-projects.git
cd ml-projects
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook
```

Each notebook reads its dataset from its own folder. Download the CSV (links in each project's README) and place it next to the notebook before running.

## Workflow shared by the classification projects

1. Dataset selection and problem definition
2. Exploratory data analysis (EDA)
3. Preprocessing (imputation, encoding, scaling)
4. Model development
5. Model optimization (GridSearchCV with stratified 5-fold CV)
6. Model evaluation (Accuracy, Precision, Recall, F1, ROC-AUC, confusion matrices)
7. Results, discussion, and limitations

## Author

**Omnia**, Bachelor of AI Engineering, Delta University for Science and Technology.

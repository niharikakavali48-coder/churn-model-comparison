# Churn classification: model comparison and tuning

Logistic Regression, Random Forest, XGBoost and LightGBM tuned with GridSearchCV and stratified 5-fold cross-validation on the IBM Telco Customer Churn sample data.

Champion (best CV ROC-AUC): XGBoost, CV 0.850, test 0.846.
At a threshold of 0.344: precision 0.564, recall 0.733, F1 0.637.

## Run
    pip install -r requirements.txt
    jupyter notebook model_comparison.ipynb

`champion_model.joblib` holds the pipeline, threshold and model name. Load only trusted files.

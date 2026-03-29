
Fraud model with boosting tree models and RandomForest

Preprocessing — Date column decomposed into year, month, and day features. Categorical variables encoded with LabelEncoder, with encoders saved for deployment reuse.
Baseline Modeling — Five models benchmarked: XGBoost, LightGBM, CatBoost, CatBoost with native categorical features, and Random Forest. Each evaluated by Gini coefficient on train and test sets.
Optuna Optimization — Separate hyperparameter searches run for all four model families using 3-fold cross-validation. A gini gap column tracks overfitting across models.
Feature Selection — Feature importances extracted from the best XGBoost model. Nine features above the 0.01 threshold retained and validated with SHAP beeswarm plots.
Deployment — New data preprocessed through the same pipeline and scored with predict_proba. Transactions exceeding a 0.10 fraud probability threshold are flagged for review.


# RHEA Soil Nutrient Prediction Challenge

Challenge description

This challenge involves predicting soil nutrient concentrations for plots using field and satellite features. The goal is to construct relevant features (e.g., satellite-derived metrics, field measurements), train performant models (LightGBM, XGBoost, CatBoost, etc.), and provide a submission file containing predictions for the test set.

This repository contains data and notebooks for the RHEA Soil Nutrient Prediction challenge. It includes training and test data, feature-extraction notebooks, and example submission files.

Contents

- `Train.csv`, `Train_with_satellite_features.csv` - training data
- `TestSet.csv`, `Test_with_satellite_features.csv` - test data
- `data_dictionary.csv` - column descriptions
- `notebook.ipynb`, `feature_extraction_gee.ipynb` - exploratory and feature-extraction notebooks
- Example submissions: `submission.csv`, `submission_lgb.csv`, `submission_xgb.csv`, `submission_cat.csv`, `submission_blend.csv`, `SampleSubmission.csv`

# RHEA Soil Nutrient Prediction Challenge

Short description

This repository contains data and notebooks for the RHEA Soil Nutrient Prediction challenge. It includes training and test data, feature-extraction notebooks, and example submission files.

Contents

- `Train.csv`, `Train_with_satellite_features.csv` - training data
- `TestSet.csv`, `Test_with_satellite_features.csv` - test data
- `data_dictionary.csv` - column descriptions
- `notebook.ipynb`, `feature_extraction_gee.ipynb` - exploratory and feature-extraction notebooks
- Example submissions: `submission.csv`, `submission_lgb.csv`, `submission_xgb.csv`, `submission_cat.csv`, `submission_blend.csv`, `SampleSubmission.csv`

Quick start

1. Create and activate a Python virtual environment:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

2. Install common ML packages (create `requirements.txt` if you want reproducible installs):

```powershell
pip install numpy pandas scikit-learn lightgbm xgboost catboost jupyterlab geopandas rasterio
```

3. Open `notebook.ipynb` or `feature_extraction_gee.ipynb` in JupyterLab and run the cells to reproduce analysis and extract features.

4. Produce predictions and save a submission CSV matching the format in `SampleSubmission.csv`.

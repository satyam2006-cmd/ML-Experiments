# Marriage Relationship Longevity

## Notebook

`marriage-relationship-longevity.ipynb`

Explores relationship-longevity data and builds classification workflows using decision trees, support-vector machines, random forests, and XGBoost.

## Datasets

The notebook references `marriage_longevity_master.csv` and `data_dictionary.csv` from [this Kaggle dataset](https://www.kaggle.com/datasets/sergionefedov/marriage-longevity-what-makes-relationships-last). The dataset has been made private and could not be downloaded. Neither file is included; provide authorized local copies before running the notebook.

## Dependencies and run

The notebook uses pandas, NumPy, Matplotlib, Seaborn, and scikit-learn. It also imports XGBoost and PyTorch.

```bash
python -m pip install jupyter pandas numpy matplotlib seaborn scikit-learn xgboost torch
jupyter notebook marriage-relationship-longevity.ipynb
```

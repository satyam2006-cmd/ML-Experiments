# Diabetes Risk Prediction

## Notebook

`Diabetes Risk prediction (examining xai).ipynb`

Preprocesses patient-risk data and builds a classification workflow that includes missing-value handling, feature transformations, and SMOTE class balancing.

## Dataset

`diabetes_risk_prediction_dataset.csv` is included beside the notebook, and the notebook reads the local file. Source: [Kaggle dataset by mobeenfatimah](https://www.kaggle.com/datasets/mobeenfatimah/diabetes-risk-prediction-dataset-50k-patients), licensed CC BY-SA 4.0. Preserve attribution and share-alike terms when redistributing it.

## Dependencies and run

The notebook uses pandas, NumPy, Matplotlib, Seaborn, SciPy, scikit-learn, and imbalanced-learn.

```bash
python -m pip install jupyter pandas numpy matplotlib seaborn scipy scikit-learn imbalanced-learn
jupyter notebook "Diabetes Risk prediction (examining xai).ipynb"
```

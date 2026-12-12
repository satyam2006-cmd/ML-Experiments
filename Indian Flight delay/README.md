# Indian Flight Delay

## Notebook

`Indian Flight delay.ipynb`

Explores Indian flight-delay data and compares regression approaches, including ridge regression, random forests, and histogram-based gradient boosting.

## Dataset

`india_flight_delay_model_input.csv` is included beside the notebook, and the notebook reads the local file. It was downloaded from [Kaggle](https://www.kaggle.com/datasets/leofire123/indian-flight-delay-datasets) and is licensed CC0 (public domain).

## Dependencies and run

The notebook uses pandas, NumPy, Matplotlib, Seaborn, and scikit-learn. It also imports `ProfileReport` from `data_profiling`; install the package that provides this module in your environment.

```bash
python -m pip install jupyter pandas numpy matplotlib seaborn scikit-learn
jupyter notebook "Indian Flight delay.ipynb"
```

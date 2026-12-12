# COVID-19 Data Analysis

## Files

- `Covid_19_Project.ipynb` - COVID-19 data analysis, visualizations, and predictive modeling.
- `daily-new-confirmed-covid-19-deaths-per-million-people.csv` - dataset included with the notebook.

## Run

The notebook currently reads its CSV from `/content/`, a Google Colab path. For local use, change that path to `daily-new-confirmed-covid-19-deaths-per-million-people.csv` and launch Jupyter from this directory.

```bash
python -m pip install jupyter pandas numpy matplotlib seaborn scikit-learn
jupyter notebook Covid_19_Project.ipynb
```

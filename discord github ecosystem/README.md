# Discord and GitHub Ecosystem

## Notebook

`discord github ecosystem.ipynb`

Explores Discord/GitHub ecosystem data, including missing-value handling, visual analysis, and SQL-based queries.

## Dataset

`discord_ecosystem_2026.csv` is included beside the notebook, and the notebook reads the local file. It was downloaded from [Kaggle](https://www.kaggle.com/datasets/riyagarg0314/discord-github-ecosystem-2026) and is licensed CC0 (public domain).

## Dependencies and run

The notebook uses pandas, NumPy, Matplotlib, and Seaborn. SQLite support is included with Python.

```bash
python -m pip install jupyter pandas numpy matplotlib seaborn
jupyter notebook "discord github ecosystem.ipynb"
```

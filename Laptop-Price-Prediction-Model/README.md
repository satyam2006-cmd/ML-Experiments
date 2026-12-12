# Laptop Price Prediction Model

[Open the live Streamlit app](https://laptoppricepredictionmodel0.streamlit.app/).

## Files

- `Laptopproject.ipynb` - notebook for laptop-price modeling.
- `app.py` - Streamlit prediction interface.
- `laptop_price_prediction_model.pkl` and `le_*.pkl` - serialized model and encoder artifacts.
- `requirements.txt` - application dependencies.

The notebook expects `laptop_data.csv`, which is not included. It currently uses an absolute path; obtain the source dataset and update the path before running the notebook.

## Run the application

Install the requirements and start Streamlit from this directory:

```bash
python -m pip install -r requirements.txt
streamlit run app.py
```

Only load the included pickle artifacts from this trusted repository; pickle files can execute code when loaded.

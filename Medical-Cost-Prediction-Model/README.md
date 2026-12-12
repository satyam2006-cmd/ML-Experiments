# Medical Cost Prediction Model

[Open the live Streamlit app](https://medicalcostpredictionmodel.streamlit.app/).

## Files

- `medicalproject.ipynb` - medical-insurance cost analysis and regression notebook.
- `streamlit_app.py` - Streamlit prediction interface.
- `medical_cost_prediction_model.pkl` - serialized model artifact.
- `requirements.txt` - application dependencies.

The notebook expects `Medical cost.csv`, which is not included, and currently uses a Google Colab `/content/` path. Obtain the dataset from its source and update the path before running the notebook.

## Run the application

Install the requirements and launch the app from this directory:

```bash
python -m pip install -r requirements.txt
streamlit run streamlit_app.py
```

Only load the included pickle artifact from this trusted repository; pickle files can execute code when loaded.

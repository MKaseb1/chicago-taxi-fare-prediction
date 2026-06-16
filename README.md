# Chicago Taxi Fare Prediction

A notebook-based project for predicting Chicago taxi trip fares using BigQuery data, preprocessing, model training, and a Gradio prediction interface.

## Repository structure

- `notebooks/`
  - `01-work.ipynb` — exploratory analysis, data profiling, and preprocessing experimentation.
  - `02-final-version.ipynb` — final model training pipeline and Gradio prediction app.
- `requirements.txt` — Python dependencies for local setup.
- `.gitignore` — common Python and notebook ignores.
- `LICENSE` — MIT license.

## Setup

1. Clone the repository.
2. Create and activate a Python environment.
3. Install dependencies:

```bash
python -m pip install -r requirements.txt
```

## Notes

- The notebooks use Google BigQuery and Colab authentication (`google.colab.auth`).
- Update the BigQuery project ID in the notebook cells before running if needed.
- The final notebook saves model artifacts using `joblib`.

## Run

Open the notebook files in Jupyter or VS Code and execute the cells in order.

For a local environment without Colab, remove or adapt the `google.colab` authentication cells and ensure `google-cloud-bigquery` credentials are configured.

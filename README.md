# DL-MLFlow

Lightweight example showing how to train a small Keras model and track experiments with MLflow (Hyperopt used for hyperparameter search). The main artifact is `starter.ipynb`.

## Contents
- starter.ipynb — Jupyter notebook that:
  - loads the Wine Quality dataset,
  - splits data (train/validation/test),
  - builds a small Keras model with a Normalization layer,
  - uses Hyperopt to search `lr` and `momentum`,
  - logs params, metrics, and models to MLflow.

## Why not paste the notebook into README?
The notebook contains runnable code, outputs, and artifacts. A README should be a compact reference (what it does, how to run it). Keep the full notebook in the repo and link to it; do not paste its full contents into the README.

## Requirements
Recommended Python packages:
pip install mlflow tensorflow pandas numpy scikit-learn hyperopt jupyter

(Consider creating a requirements.txt or virtual environment.)

## Quickstart (Windows)
1. Start the MLflow UI (default local backend):
   mlflow ui --host 127.0.0.1 --port 5000

2. In the notebook adjust tracking URI if needed (default used in notebook):
   mlflow.set_tracking_uri("http://127.0.0.1:5000")
   mlflow.set_experiment("wine-quality")

3. Open and run the notebook:
   jupyter notebook starter.ipynb
   - Run cells in order. Ensure MLflow UI/server is running before starting experiments.

## Key parameters to change
- max_evals in the Hyperopt `fmin` call to control search budget.
- epochs in the `objective` / `train_model` call to control training length.
- tracking URI / backend store if you want a centralized MLflow server (e.g., sqlite, S3).

## What is logged to MLflow
- Parameters: hyperparameters (lr, momentum)
- Metrics: validation RMSE
- Models: Keras/TensorFlow model artifacts (logged with inferred signature)

## Troubleshooting
- If runs don't appear in the UI: confirm tracking URI and that MLflow UI is running.
- If model logging errors occur: check MLflow and TensorFlow compatibility versions.
- Use mlflow.end_run() only if you explicitly manage runs; the notebook uses context-managed runs.

## Suggestions
- Add requirements.txt with pinned versions.
- Save the best model separately and add an inference example cell.
- Configure a persistent artifact store for team use (S3, MinIO, or network storage).

License: choose a license for this repo as appropriate.
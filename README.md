# Asteroid Detection Using Machine Learning

An academic machine-learning project that explores asteroid data and predicts whether an asteroid is labelled **Hazardous** or **Not Hazardous** in the supplied dataset.

## Project contents

- `app.py` — Streamlit dashboard for dataset overview, model comparison, prediction, confusion matrix, classification report, and feature importance.
- `data/nasa.csv` — supplied NASA asteroid dataset.
- `notebooks/` — notebooks for data cleaning, exploratory analysis, and model training/evaluation.
- `docs/` — project documentation supplied with the project.
- `requirements.txt` — Python dependencies.

## Machine-learning methods

The project compares:
- Random Forest
- Decision Tree
- Logistic Regression

The notebooks and dashboard use a train/test split and report classification metrics such as accuracy, precision, recall, F1-score, and confusion matrix.

## Run the dashboard

1. Install Python.
2. Open a terminal in this project folder.
3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Start the Streamlit app:

   ```bash
   streamlit run app.py
   ```

## Notes

- The app reads the dataset from `data/nasa.csv`, so it does not depend on a personal computer file path.
- Predictions are based on the supplied dataset and trained model. This is an educational project, not an official NASA warning system or a substitute for expert orbital analysis.
- Review the notebooks before relying on reported model performance; results depend on the dataset, selected features, and train/test split.

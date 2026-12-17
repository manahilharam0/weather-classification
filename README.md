WEATHER CONDITION CLASSIFICATION USING MACHINE LEARNING

A data mining semester project that classifies weather conditions (the Summary column) from atmospheric measurements such as temperature, humidity, wind speed, visibility and pressure. The project covers the full pipeline: data cleaning, exploratory analysis, feature engineering, model training, evaluation and explainability (LIME and SHAP).

Course: Data Mining, BS(IT) 7th Semester, Spring 2025
University: University of Sargodha, Department of Computer Science and IT
Instructor: Ma'am Anam Naz


AUTHOR

Manahil Haram


DATASET

Source: Weather Dataset on Kaggle (license: CC0 1.0)
Link: https://www.kaggle.com/datasets/muthuj7/weather-dataset
File: weatherHistory.csv
Size: 96,453 hourly records, 12 columns
Target: Summary (multi-class weather condition)

Numeric columns: Temperature (C), Apparent Temperature (C), Humidity, Wind Speed (km/h), Wind Bearing (degrees), Visibility (km), Loud Cover, Pressure (millibars)
Categorical columns: Formatted Date, Precip Type, Daily Summary
Target column: Summary


PROJECT WORKFLOW

1. Data loading: read weatherHistory.csv (96,453 rows).
2. Data cleaning: 24 exact duplicate rows removed (96,429 rows remain). Missing values filled with the median (numeric) or mode (categorical). Precip Type had 517 missing values.
3. Exploratory data analysis: bar charts for categorical columns, histograms for numeric columns and a correlation heatmap.
4. Feature engineering: one-hot encoding for categorical columns with 8 or fewer values, label encoding for the rest.
5. Preprocessing: target label encoding, standard scaling of numeric features, 80/20 train/test split (random_state=42).
6. Modeling: Logistic Regression, Decision Tree, Random Forest and SVM (linear kernel).
7. Evaluation: accuracy, precision, recall, F1-score, confusion matrices and one-vs-rest ROC curves.
8. Explainability: LIME (single predictions) and SHAP (global feature importance).


RESULTS

Test set results from the notebook (19,286 samples):

Logistic Regression: Accuracy 0.551, Precision 0.534, Recall 0.551
Decision Tree: Accuracy 0.629, Precision 0.630, Recall 0.629
Random Forest: Accuracy 0.710, Precision 0.712, Recall 0.710 (best model)
SVM (linear): Accuracy 0.564, Precision 0.564, Recall 0.564

Precision and recall are weighted averages across classes.


REPOSITORY STRUCTURE

data/weatherHistory.csv
notebooks/PROJECT.ipynb
docs/project_Documentation.docx
README.md
requirements.txt
.gitignore


HOW TO RUN

Option 1: Google Colab
1. Open notebooks/PROJECT.ipynb in Google Colab (https://colab.research.google.com/).
2. Upload weatherHistory.csv to the Colab session (or use the Kaggle download cell with your own kaggle.json).
3. Run all cells in order.

Option 2: Locally
1. Clone the repository from GitHub.
2. Install the required libraries: pip install -r requirements.txt
3. Open the notebook: jupyter notebook notebooks/PROJECT.ipynb

Note: the notebook was written in Colab, so file paths start with /content/. When running locally, change them to relative paths such as data/weatherHistory.csv.


TECHNOLOGIES

Python, pandas, NumPy, scikit-learn, Matplotlib, Seaborn, XGBoost, LIME, SHAP, Jupyter / Google Colab


DOCUMENTATION

The full project report (methodology, figures and discussion) is in docs/project_Documentation.docx.


FUTURE WORK

- Add time-based features (hour, month, season) and lag features.
- Try gradient boosting models (XGBoost, LightGBM, CatBoost) and sequence models (LSTM, GRU).
- Handle class imbalance with SMOTE or class weights.
- Tune hyperparameters with GridSearchCV or RandomizedSearchCV.


LICENSE

This project was created for educational purposes as part of a university course. The dataset is released under CC0 1.0 by its original author on Kaggle.
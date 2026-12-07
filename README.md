# Telecom Customer Churn Analysis and Prediction

## Project Overview
This project analyses telecom customer churn and develops machine-learning models to identify customer profiles associated with churn. Python is used for data preparation, exploratory analysis, model training, evaluation and interpretation.

## Business Objective
Understand patterns associated with customer attrition and build a model that can help prioritise customers for retention outreach.

## Dataset
- **Source:** [UCI Machine Learning Repository — Iranian Churn Dataset](https://archive.ics.uci.edu/dataset/563/iranian+churn+dataset)
- **DOI:** https://doi.org/10.24432/C5JW3Z
- **License:** CC BY 4.0

The raw CSV is intentionally not included in this repository. Download it from UCI and place it at `Data/raw/Customer Churn.csv`.

## Methods
- Exploratory Data Analysis
- Duplicate and conflicting predictor-profile investigation
- Grouped train/test splitting
- Logistic Regression baseline
- Random Forest classification
- Threshold selection
- Permutation feature importance
- Brier score and calibration assessment

## Model Performance

| Metric | Conservative Random Forest |
|---|---:|
| ROC-AUC | 0.9756 |
| Average Precision | 0.8883 |
| Accuracy | 92% |
| Churn Precision | 70% |
| Churn Recall | 91% |
| Churn F1-score | 0.79 |
| Brier Score | 0.0744 |

At the selected threshold of 0.55, the model identified 91 of 100 churn cases in the held-out test set.

## Business Insights
Customer complaints were strongly associated with churn in this dataset. This is an observed association, not proof of causation.

The model is best used for risk ranking and prioritisation, not as a definitive prediction of an individual customer's behaviour.

## Limitations
- No unique customer identifier is supplied.
- Some identical predictor profiles have conflicting churn labels.
- Generalisation to other operators and time periods has not been established.
- Predictor availability and definitions require operational validation.
- No causal retention experiment is included.

## How to Run
1. Install Python 3.10 or newer.
2. Install dependencies using `pip install -r requirements.txt`.
3. Download the dataset from the official UCI source.
4. Place it in `Data/raw/Customer Churn.csv`.
5. 5. Launch Jupyter Notebook and open the notebook in the `Notebooks/` directory.

## Dataset Attribution
Iranian Churn Dataset, UCI Machine Learning Repository, https://doi.org/10.24432/C5JW3Z, licensed under CC BY 4.0.

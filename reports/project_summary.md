# Project summary

## Objective
Analyse telecom customer churn and develop a machine-learning model to help prioritise customers who may be at risk of leaving.

## Final model
Conservative Random Forest classifier.

## Held-out test performance
- ROC-AUC: 0.9756
- Average Precision: 0.8883
- Accuracy: 92%
- Churn precision: 70%
- Churn recall: 91%
- Churn F1-score: 0.79
- Brier score: 0.0744
- Classification threshold: 0.55

At the selected threshold, the model identified 91 of 100 churn cases in the held-out test set.

## Business interpretation
Customer complaints were strongly associated with churn in this dataset. This is an association, not a causal conclusion. Use the model for risk ranking and prioritisation, not as a definitive prediction of an individual customer's behaviour.

## Limitations
- No unique customer ID is supplied.
- Repeated predictor profiles with conflicting labels exist.
- Generalisation to other operators and time periods is not established.
- Predictor availability and definitions need operational validation.
- No causal retention experiment was conducted.

See the notebook for the complete analysis, methodology, evaluation and discussion.

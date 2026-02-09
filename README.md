# Stroke Prediction (Applied Machine Learning Project 2)

This project builds supervised classification models to predict stroke probability from a medical dataset.

## Goal
Compare the performance of:
- Logistic Regression
- Random Forest
- Support Vector Machine (SVM)

## Files
- `ML_Project-2.ipynb` (or your submitted notebook name) – Full workflow: preprocessing, training, evaluation, and predictions
- `P2_data_stroke_train.csv` – Training data
- `P2_data_stroke_test.csv` – Test data

## Approach
The notebook includes:
- Basic data exploration (missing values, datatypes, class balance)
- Preprocessing:
  - Missing value handling
  - Categorical encoding
  - Feature scaling for models that need it
  - Feature/interaction engineering (as shown in notebook)
- Model training + tuning (grid search)
- Evaluation with standard classification metrics

## Output
The notebook can generate a predictions file (`P2_predictions.csv`). This file is treated as a generated artifact and is not committed by default.

## Requirements
Typical Python ML stack:
- pandas, numpy
- scikit-learn
- matplotlib

## Notes
Educational project for CPSC 436/536 (Fall 2025).

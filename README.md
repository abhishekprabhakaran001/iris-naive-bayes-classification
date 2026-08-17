
# Iris Flower Classification using Naive Bayes

## Project Overview

This project uses Gaussian Naive Bayes to classify Iris flowers into three species.

## Dataset

Iris Dataset from Scikit-learn.

- Samples: 150
- Features: 4
- Classes: Setosa, Versicolor, Virginica

## Machine Learning Workflow

1. Load the Iris dataset
2. Explore the dataset
3. Check class distribution
4. Split the data into training and testing sets
5. Train Gaussian Naive Bayes
6. Make predictions
7. Evaluate the model
8. Tune hyperparameters using GridSearchCV
9. Save the trained model

## Model

Gaussian Naive Bayes

### Best Hyperparameter

- var_smoothing: 1e-09

## Results

- Best Cross-Validation Score: 95.83%
- Test Accuracy: 96.67%
- Correct Predictions: 29/30

## Evaluation

The model achieved:

- Setosa: Precision 100%, Recall 100%
- Versicolor: Precision 100%, Recall 90%
- Virginica: Precision 91%, Recall 100%

## Libraries

- Python
- NumPy
- Pandas
- Scikit-learn
- Joblib

## Saved Model

- naive_bayes_model.pkl

## Author

Abhishek M

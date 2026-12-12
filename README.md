# Fake News Detection with SHAP Analysis

A text classifier that labels news articles as real or fake, followed by an analysis of what the model actually relies on.

## Data
A Kaggle news dataset with two files (Fake.csv and True.csv), about 45,000 articles in total.

## Method
- Text cleaning and TF-IDF features (5,000 features)
- Logistic Regression, 80/20 train/test split
- SHAP to inspect which words drive the predictions

## Results
- First run: test accuracy 98.6%
- After removing source words ("reuters" and weekday names): test accuracy 97.3%
- The SHAP plot still shows words like "said", "republican" and "just", which point to writing style and topic.

![SHAP plot](shap_after.png)

Note: results come from a single train/test split.

## What I learned
High accuracy does not mean the model understands whether a story is true. It may learn style and topic instead.

# Movie Review Sentiment Analysis

A learning project that classifies movie reviews as positive or negative using classic machine learning.

## Dataset

- IMDb movie reviews
- 25,000 reviews

## Approach

Text was converted into numeric features in two ways, and a Logistic Regression model was trained and compared for each:

1. **Bag of Words**
2. **TF-IDF**

## Results

| Feature method | Model | Accuracy |
| --- | --- | --- |
| Bag of Words | Logistic Regression | 86.58% |
| TF-IDF | Logistic Regression | 88.70% |

TF-IDF performed better than Bag of Words in this comparison.

## Notebook

The full work is in `Movie_Sentiment_Analysis.ipynb`.

## Note

This is an AI-assisted learning project, built to practice text preprocessing, feature extraction, and model comparison.

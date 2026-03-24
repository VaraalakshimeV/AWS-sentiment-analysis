# Sentiment Analysis on Amazon Reviews using AWS

A simple NLP sentiment analysis project built on AWS to classify Amazon food reviews as Positive or Negative.

## AWS Services Used
- **Amazon S3** — Stored the dataset in a cloud bucket
- **Amazon SageMaker** — Built and trained the ML model in a Jupyter notebook instance

## Dataset
- Amazon Fine Food Reviews from Kaggle (568K reviews)
- Sampled 5,000 reviews for training

## Approach
- Text preprocessing (lowercase, remove HTML tags, punctuation, stopwords)
- TF-IDF vectorization (5,000 features)
- Logistic Regression with class weight balancing
- Binary classification: Positive vs Negative

## Results
- **Accuracy: 81%**
- Positive class: 84% precision, 82% recall
- Negative class: 77% precision, 80% recall

## Tech Stack
Python, Scikit-learn, Boto3, Pandas, Matplotlib, Seaborn

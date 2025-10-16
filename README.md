Fake News Detection using NLP
Project Overview

This project implements a Fake News Classification system using Natural Language Processing (NLP). The goal is to automatically detect whether a news article is real or fake based on its text content.

The system uses a machine learning pipeline including data preprocessing, TF-IDF vectorization, and classification using Logistic Regression.

Dataset

Source: CSV file containing news articles


label: Target variable (0 = Real, 1 = Fake)

The dataset can be extended with real datasets from Kaggle (e.g., Fake News Detection
).

Features

Text Preprocessing

Removal of HTML tags, URLs, special characters

Lowercasing

Stopwords removal

Tokenization

Vectorization

TF-IDF (Term Frequency–Inverse Document Frequency)

Model

Logistic Regression

Can be extended to Naive Bayes, SVM, LSTM, or BERT for better accuracy

Evaluation

Accuracy

Confusion Matrix

Precision, Recall, F1-Score

Visualization

Word clouds for fake vs real news

Distribution of article lengths

Confusion matrix heatmap

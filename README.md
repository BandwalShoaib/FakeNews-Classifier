# Fake vs Factual News Classification

## Overview
This project demonstrates **news classification** using advanced **Natural Language Processing (NLP)** techniques. The model classifies news articles as **Fake** or **Factual** based on textual content.

---

## Features / Work Done

### 1. Text Preprocessing
- Converted text to **lowercase**
- Removed **stopwords**
- Applied **regex cleaning**
- Performed **lemmatization** and **stemming**
- Tokenization of text

### 2. Linguistic Analysis
- **POS (Part-of-Speech) Tagging**: Identifies parts of speech like nouns, verbs, adjectives, etc.
- **NER (Named Entity Recognition) Tagging**: Extracts entities such as organizations, persons, and locations

### 3. Feature Extraction
- **Bag of Words (BOW)**
- **TF-IDF Vectorization**

### 4. Machine Learning Models
- **Logistic Regression (LR)**: Trained to classify news as Fake or Factual
- **Support Vector Machine (SVM)**: Alternative classifier for comparison

### 5. Model Evaluation
- Accuracy, precision, recall, and F1-score metrics
- Confusion matrix visualization

---

## Datasets
- A dataset containing labeled news articles (Fake or Factual)
- Preprocessed and vectorized for modeling

---
Usage

Open the Jupyter Notebook (FakeNews_Classification.ipynb) and run cells sequentially.

Steps include:

Loading and preprocessing the dataset

Applying NLP techniques

Vectorizing text (BOW or TF-IDF)

Training LR and SVM models

Evaluating model performance
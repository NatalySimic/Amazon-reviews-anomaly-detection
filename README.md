# Amazon Fine Food Reviews – Sentiment Analysis and Anomaly Detection

## Overview

This project focuses on sentiment analysis and anomaly detection using the Amazon Fine Food Reviews dataset. The objective is to identify inconsistencies between numerical ratings and textual review content, improve data quality, and evaluate machine learning models for sentiment classification.

The dataset contains more than 568,000 customer reviews collected from Amazon products between 1999 and 2012.

## Dataset

Source:

https://www.kaggle.com/datasets/snap/amazon-fine-food-reviews

Dataset characteristics:

* 568,454 reviews
* 256,059 users
* 74,258 products
* Ratings from 1 to 5 stars
* Review summaries and full review texts

## Project Goals

* Perform exploratory data analysis (EDA)
* Detect missing values and duplicate records
* Clean and preprocess textual data
* Identify rating–sentiment inconsistencies
* Extract meaningful NLP features
* Train and compare machine learning models
* Evaluate classification performance

## Data Preprocessing

The preprocessing pipeline includes:

* Missing value handling
* Duplicate removal
* Invalid record filtering
* Text normalization
* HTML tag removal
* Stopword removal
* Lowercasing
* Feature engineering

Additional engineered features:

* Helpfulness Ratio
* Text Length
* Word Count
* Caps Ratio
* Exclamation Count
* Sentiment Score (VADER)

## NLP Techniques

The project utilizes:

* VADER Sentiment Analysis
* TF-IDF Vectorization
* Unigrams and Bigrams
* Feature Fusion
* Feature Standardization

## Machine Learning Models

The following models were evaluated:

* Logistic Regression
* Linear Support Vector Machine (Linear SVC)
* XGBoost

## Technologies

* Python
* Google Colab
* Pandas
* NumPy
* Scikit-learn
* NLTK
* Matplotlib
* Seaborn
* XGBoost

## Results

The study demonstrates that combining textual features with engineered behavioral features improves sentiment classification and enables detection of anomalous reviews where textual sentiment contradicts the assigned rating.

# NLP Applications - Assignment 1: Sentiment Analysis

This repository contains the Semester 3 NLP Applications assignment for **PS1: E-Commerce Product Reviews**. The submitted work is organized as Jupyter notebooks and the original assignment brief.

## Repository contents

- `PS1_Group72_NLP_SentimentAnalysis_Assignment.ipynb` - the completed Group 72 assignment notebook.
- `Sentiment_Analysis_Assignment_Template.ipynb` - the reusable assignment template containing task instructions and placeholders.
- `PS1_ECommerce_Product_Reviews.docx` - the PS1 assignment brief, including objectives, grading requirements, and domain-specific details.

## Completed analysis

The completed notebook compares sentiment-analysis approaches for Amazon e-commerce reviews:

1. Text exploration and preprocessing with separate light and heavy cleaning pipelines
2. TF-IDF models using Multinomial Naive Bayes and Logistic Regression
3. A neural Embedding + Bidirectional LSTM classifier
4. Fine-tuned `distilbert-base-uncased` transformer
5. Zero-shot and few-shot prompting with `google/flan-t5-base`
6. Consolidated metrics, confusion matrices, comparison charts, domain stress tests, and deployment recommendations

The notebook uses the Hugging Face `amazon_polarity` dataset and applies a fixed random seed for reproducible sampling and train/test splitting. Dataset access and required NLP resources are fetched when the notebook is run.

## Getting started

Open either notebook in Jupyter Lab, Jupyter Notebook, Google Colab, or a compatible environment. Run `PS1_Group72_NLP_SentimentAnalysis_Assignment.ipynb` from the first cell to install the required packages and prepare the experiment.

The environment setup installs or uses packages including:

- Hugging Face `datasets` and `transformers`
- TensorFlow and PyTorch
- scikit-learn
- pandas, NumPy, Matplotlib, and Seaborn
- NLTK

Internet access is required because the notebook downloads the dataset, pretrained models, and NLTK resources.

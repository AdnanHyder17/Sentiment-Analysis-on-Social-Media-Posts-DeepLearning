# Sentiment Analysis on Social Media Posts with LSTM

A deep learning project that classifies social media posts into **Positive**, **Negative**, or **Neutral** sentiments using **LSTM** (Long Short-Term Memory) networks and **NLP** techniques.

## Overview

This project builds an end-to-end **sentiment analysis** pipeline that processes raw social media text and predicts sentiment with high accuracy. It leverages **TensorFlow/Keras** for model development and applies classic **Natural Language Processing** preprocessing steps to prepare the data for training.

## Key Features

- **Multi-class Sentiment Classification**: Predicts Positive, Negative, or Neutral sentiment
- **LSTM-based Architecture**: Fine-tuned deep learning model optimized for sequential text data
- **Robust NLP Preprocessing**: Tokenization, stemming, lemmatization, and word embeddings
- **Comprehensive Evaluation**: Accuracy, Precision, Recall, F1-score, and Confusion Matrix

## Tech Stack

| Category              | Tools / Libraries                  |
|-----------------------|------------------------------------|
| Deep Learning         | TensorFlow, Keras, LSTM            |
| NLP                   | NLTK / spaCy, Tokenization, Stemming, Lemmatization |
| Embeddings            | Word Embeddings (Word2Vec / GloVe / Embedding Layer) |
| Evaluation            | Accuracy, Precision, Recall, F1-score, Confusion Matrix |
| Language              | Python                             |

## Project Pipeline

1. **Data Collection & Cleaning**  
   Social media posts are cleaned (removal of URLs, mentions, special characters, etc.).

2. **Text Preprocessing**  
   - Tokenization  
   - Stemming / Lemmatization  
   - Stop-word removal  
   - Conversion to sequences & padding

3. **Word Embeddings**  
   Text is transformed into dense vector representations for the LSTM model.

4. **Model Training**  
   Fine-tuned **LSTM** network trained using **TensorFlow** for high-accuracy multi-class classification.

5. **Evaluation**  
   Model performance is measured using:
   - Accuracy
   - Precision
   - Recall
   - F1-score
   - Confusion Matrix

## Model Highlights

- Architecture: **LSTM** (suitable for sequential text data)
- Framework: **TensorFlow / Keras**
- Output: 3-class classification (Positive / Negative / Neutral)
- Focus: High accuracy through proper preprocessing and fine-tuning

## Resume

- Built a sentiment analysis model using NLP to classify text as positive, negative, or neutral.
- Fine-tuned deep learning model using TensorFlow for high-accuracy text classification.
- Preprocessed textual data using tokenization, stemming, lemmatization, and word embeddings.
- Evaluated model performance with accuracy, precision, recall, F1-score, and confusion matrix.

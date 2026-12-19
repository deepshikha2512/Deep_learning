# IMDB Movie Review Sentiment Analysis using SimpleRNN

## Project Overview

This project focuses on building a Recurrent Neural Network (RNN) model to perform sentiment analysis on IMDB movie reviews. The objective is to classify movie reviews into two sentiment categories: **Positive** and **Negative**.

A SimpleRNN architecture is implemented using TensorFlow and Keras to understand the sequential nature of textual data and identify sentiment patterns in movie reviews.

## Dataset

The project uses the IMDB Movie Reviews Dataset.

- **Total records:** 50,000
- **Features:**
  - `review`: Movie review text
  - `sentiment`: Sentiment label
- **Positive reviews:** 25,000
- **Negative reviews:** 25,000

The dataset is balanced, containing equal numbers of positive and negative reviews.

## Technologies and Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Regular Expressions (re)
- Scikit-learn
- TensorFlow
- Keras

## Project Workflow

### 1. Data Loading and Exploration

- Loaded the IMDB dataset using Pandas.
- Examined the dataset structure, columns and data types.
- Checked for missing values and duplicate records.
- Analyzed the distribution of positive and negative sentiments.

### 2. Text Preprocessing

Performed text cleaning to prepare movie reviews for the NLP model.

The following preprocessing steps were performed:

- Converted text into lowercase.
- Removed HTML tags.
- Removed URLs.
- Removed unwanted special characters.
- Preserved alphabets and apostrophes.
- Removed extra spaces and newline characters.

### 3. Sentiment Encoding

Converted categorical sentiment labels into numerical values.

| Sentiment | Encoding |
|---|---:|
| Negative | 0 |
| Positive | 1 |

### 4. Train-Test Split

Divided the dataset into training and testing sets.

- Training data: 80%
- Testing data: 20%

The training dataset was used to learn sentiment patterns, while the testing dataset was used to evaluate model performance.

### 5. Tokenization and Sequence Padding

Converted cleaned text into numerical sequences using the Keras Tokenizer.

- Vocabulary size: 10,000 words
- Out-of-vocabulary token: `<OOV>`
- Converted reviews into sequences of integers.
- Applied padding to ensure uniform sequence length.

### 6. Model Building

Implemented a SimpleRNN architecture using TensorFlow and Keras.

**Model Architecture:**

1. Embedding Layer – Converts integer-encoded words into dense vector representations.
2. SimpleRNN Layer – Learns sequential patterns and contextual information from text.
3. Dense Layer – Learns complex sentiment-related features using ReLU activation.
4. Dropout Layer – Reduces overfitting by randomly dropping neurons during training.
5. Output Layer – Uses Sigmoid activation to predict positive or negative sentiment.

**Architecture Configuration:**

| Layer | Configuration |
|---|---|
| Embedding | 10,000 vocabulary, 64 dimensions |
| SimpleRNN | 64 units |
| Dense | 64 units, ReLU |
| Dropout | 0.5 |
| Output | 1 unit, Sigmoid |

### 7. Model Compilation and Training

The model was compiled using:

- **Optimizer:** Adam
- **Loss Function:** Binary Crossentropy
- **Evaluation Metrics:** Accuracy, Precision, Recall and AUC

The model was trained using training data and validated to monitor its learning performance.

### 8. Model Evaluation

Evaluated the trained model using the following metrics:

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Confusion Matrix
- Classification Report

These metrics help assess the model's ability to correctly classify positive and negative movie reviews.

## Key Learnings

- Understanding text preprocessing techniques in NLP.
- Converting textual data into numerical sequences.
- Understanding word embeddings and sequence padding.
- Learning how recurrent neural networks process sequential data.
- Implementing SimpleRNN for binary sentiment classification.
- Understanding the role of activation functions, dropout and optimizers.
- Evaluating classification models using multiple performance metrics.

## Future Improvements

- Experiment with different embedding dimensions and sequence lengths.
- Implement Bidirectional RNN.
- Compare SimpleRNN, GRU and LSTM architectures.
- Experiment with different dropout rates and learning rates.
- Apply hyperparameter tuning to improve model performance.
- Compare performance using accuracy, precision, recall, F1-score and AUC.

## Conclusion

This project demonstrates the application of SimpleRNN for binary sentiment classification of IMDB movie reviews. It provides practical experience in NLP preprocessing, word embeddings, sequential modeling and deep learning-based text classification.

The project can be further extended by experimenting with GRU, LSTM and Bidirectional recurrent architectures to investigate improvements in sentiment classification performance.

---

**Project Domain:** Natural Language Processing (NLP) | Deep Learning | Sentiment Analysis

**Model:** Simple Recurrent Neural Network (SimpleRNN)

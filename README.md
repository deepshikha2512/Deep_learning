# LSTM-Based Sentiment Analysis

## Project Overview
This project focuses on building a Deep Learning model using Long Short-Term Memory (LSTM) networks to perform multi-class sentiment classification of text data. The model learns contextual relationships and sequential patterns in textual data to classify sentiments into three categories.

## Objectives
- Perform text preprocessing and cleaning using Python and Regular Expressions.
- Analyze sentiment distribution and handle class imbalance.
- Convert textual data into numerical sequences using tokenization.
- Apply sequence padding to ensure uniform input lengths.
- Build and train an LSTM-based neural network using TensorFlow and Keras.
- Evaluate model performance using classification metrics.

## Technologies & Libraries
- Python
- Pandas & NumPy
- Regular Expressions (re)
- Matplotlib & Seaborn
- Scikit-learn
- TensorFlow & Keras
- Natural Language Processing (NLP)

## Project Workflow

1. **Data Loading and Exploration:** Load the dataset, examine its structure, identify missing values, and analyze sentiment distribution.

2. **Text Preprocessing:** Handle missing values, convert text to lowercase, remove HTML tags and URLs, eliminate unwanted characters, and remove extra whitespaces.

3. **Class Imbalance Handling:** Analyze class distribution and apply appropriate techniques to address imbalance.

4. **Train-Test Split:** Divide the dataset into training and testing subsets.

5. **Tokenization and Padding:** Convert text into sequences of integers using the Keras Tokenizer and apply padding to maintain consistent sequence lengths.

6. **LSTM Model Development:** Build a Sequential neural network using an Embedding layer, LSTM layer, Dense layers, and Dropout for regularization. Use Softmax activation for three-class sentiment prediction.

7. **Model Evaluation:** Evaluate the model using accuracy, precision, recall, F1-score, and a classification report.

## Model Architecture

- Embedding Layer: Converts words into dense vector representations.
- LSTM Layer: Captures sequential dependencies and contextual information.
- Dense Layers: Learn complex patterns for classification.
- Dropout Layer: Helps reduce overfitting.
- Output Layer: Uses Softmax activation to predict probabilities across three sentiment classes.

## Key Learning Outcomes
- Understanding NLP text preprocessing techniques.
- Handling imbalanced datasets in text classification.
- Learning tokenization, sequence padding, and word embeddings.
- Implementing LSTM networks for multi-class classification.
- Evaluating Deep Learning models using classification metrics.

## Conclusion
Developed an LSTM-based sentiment classification model to identify sentiment categories from textual data, gaining practical experience in NLP preprocessing, sequence modeling, and Deep Learning.

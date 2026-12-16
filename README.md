# RNN and LSTM Based Next-Word Prediction and Text Generation

## Project Overview

This project focuses on Natural Language Processing (NLP) and Deep Learning using Recurrent Neural Networks (RNN) and Long Short-Term Memory (LSTM) networks.

The models learn sequential patterns from text data and use those patterns to predict the next word, generate words, and create sentences based on a given input sequence.

The project demonstrates how deep learning models can understand basic language patterns and generate text using previously learned sequences.

## Objectives

- Understand sequence learning in Natural Language Processing.
- Implement Simple RNN and LSTM models.
- Predict the next word from an input text sequence.
- Generate words using trained language models.
- Generate sentences based on a given seed text.
- Compare RNN and LSTM model performance.

## Features

- Text preprocessing and cleaning
- Tokenization and vocabulary creation
- Sequence generation and padding
- Next-word prediction
- Word generation
- Sentence generation
- RNN model implementation
- LSTM model implementation
- Training and validation performance evaluation

## Models Implemented

### 1. Recurrent Neural Network (RNN)

A Simple RNN is implemented to learn sequential relationships between words and predict the next word based on previous words.

### 2. Long Short-Term Memory (LSTM)

An LSTM network is implemented to learn sequential patterns and capture longer-term dependencies in text data.

## Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Pandas
- Matplotlib
- Google Colab

## Dataset

The project uses a text dataset containing English sentences for training and evaluating the models.

The dataset is preprocessed and converted into numerical sequences using tokenization. These sequences are then used to train the RNN and LSTM models.

## Project Workflow

1. Load the text dataset.
2. Clean and preprocess the text.
3. Tokenize the sentences.
4. Create input sequences and target words.
5. Apply padding to make sequences uniform.
6. Build RNN and LSTM models.
7. Train the models using the prepared data.
8. Evaluate training and validation performance.
9. Predict the next word from user input.
10. Generate words and complete sentences.

## Installation

Install the required libraries:

```bash
pip install tensorflow numpy pandas matplotlib
```

## How to Run

1. Clone or download this repository.
2. Open the Jupyter Notebook files in Google Colab or Jupyter Notebook.
3. Upload or load the dataset.
4. Run the preprocessing and model training cells.
5. Provide an input sequence to predict the next word.
6. Use the trained model for word and sentence generation.

## Applications

- Predictive text systems
- Text completion
- Basic language generation
- NLP learning and experimentation
- Sequence modelling

## Future Improvements

- Train on a larger and more diverse text corpus.
- Improve text generation quality.
- Experiment with different RNN and LSTM architectures.
- Compare models using validation metrics.
- Explore GRU and Transformer-based language models.

## Author

**Ritesh**

Created this project as part of my learning journey in Deep Learning and Natural Language Processing (NLP).



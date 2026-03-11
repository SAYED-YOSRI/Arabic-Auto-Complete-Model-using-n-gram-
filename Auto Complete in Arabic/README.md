# Arabic Autocomplete System 🇸🇦✍️

An Arabic Autocomplete System built using **N-gram Language Modeling (up
to Trigrams)** with a graphical interface using **Tkinter**.

This project preprocesses Arabic text, trains an N-gram probabilistic
model, evaluates it using Perplexity and Top-K Accuracy, and provides
real-time word suggestions through a GUI.

------------------------------------------------------------------------

## 📌 Project Overview

This system consists of four main parts:

1.  Arabic Text Preprocessing
2.  N-gram Model Training (Unigram, Bigram, Trigram)
3.  Model Evaluation
4.  Graphical User Interface (GUI)

------------------------------------------------------------------------

## 🧠 How It Works

### 1️⃣ Preprocessing

The `ArabicPreprocessor` class:

-   Removes Arabic diacritics (Tashkeel)
-   Removes punctuation
-   Removes non-Arabic characters
-   Normalizes whitespace
-   Tokenizes text
-   Splits text into valid sentences (minimum 3 tokens)

------------------------------------------------------------------------

### 2️⃣ N-Gram Language Model

The `NGramModel` class:

-   Trains:
    -   Unigram (1-gram)
    -   Bigram (2-gram)
    -   Trigram (3-gram)
-   Converts frequency counts into probabilities
-   Uses Backoff strategy:
    -   Trigram → Bigram → Unigram
-   Predicts top-K next word suggestions

------------------------------------------------------------------------

### 3️⃣ Model Evaluation

The `ModelEvaluator` class calculates:

-   ✅ Perplexity
-   ✅ Top-K Accuracy (k = 1, 3, 5, 10)

It also generates: - accuracy_evaluation.png (Accuracy Visualization)

------------------------------------------------------------------------

### 4️⃣ GUI Interface

Built using Tkinter:

-   Real-time word suggestions
-   5 suggestion buttons
-   Displays probability next to each suggestion
-   Shows model statistics (N value & vocabulary size)

------------------------------------------------------------------------

## 📂 Project Structure

project/ │ ├── main.py ├── arabic_ngram_model_full.pkl ├──
accuracy_evaluation.png └── README.md

------------------------------------------------------------------------

## 🛠 Requirements

Install required libraries:

pip install numpy matplotlib

Tkinter usually comes pre-installed with Python.

Python Version: Python 3.8+

------------------------------------------------------------------------

## ▶️ How To Run

1.  Update dataset path inside main(): data_file =
    r"YOUR_DATA_PATH_HERE"

2.  Run: python main.py

First run: - Processes dataset - Trains model - Evaluates performance -
Saves model

Next runs: - Loads saved model directly

------------------------------------------------------------------------

## 📊 Model Details

-   Model Type: N-gram Language Model
-   Maximum Order: Trigram (n=3)
-   Smoothing: Small probability floor (1e-10)
-   Backoff Strategy: Yes
-   Evaluation Split:
    -   80% Training
    -   20% Testing

------------------------------------------------------------------------

## 🎯 Features

✔ Arabic text cleaning\
✔ Probabilistic N-gram modeling\
✔ Backoff prediction\
✔ Perplexity evaluation\
✔ Accuracy visualization\
✔ Interactive GUI\
✔ Model persistence

------------------------------------------------------------------------

## 🚀 Future Improvements

-   Add Laplace smoothing
-   Add Kneser-Ney smoothing
-   Use larger Arabic datasets
-   Replace N-gram with LSTM / Transformer
-   Add character-level prediction
-   Improve GUI design
-   Deploy as web application

------------------------------------------------------------------------

## 👨‍💻 Author

Developed as an NLP Final Project\
Arabic Autocomplete System using N-gram Language Modeling.

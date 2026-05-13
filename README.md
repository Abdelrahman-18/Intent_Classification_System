# 🧠 SNIPS Intent Classification System

## 📌 Project Overview

Intent classification is a fundamental task in Natural Language Processing (NLP) and conversational AI systems.  
Before passing a user message to a chatbot or language model, it is important to first classify the user's intent to ensure the response system understands the goal of the request and generates accurate, context-aware replies.

This project builds an intelligent intent classification system using the **SNIPS dataset** and Machine Learning techniques to recognize user intents from natural language queries.

The system:

- Processes raw user text input
- Applies NLP preprocessing techniques
- Converts text into TF-IDF numerical representations
- Trains a multiclass classification model
- Predicts user intent in real time
- Deploys the model through an interactive Gradio interface
- Achieves **98.86% classification accuracy**

---

## 📋 Pipeline Summary

| Step | Description |
|------|-------------|
| 0 | Configuration → Define dataset paths and intent categories |
| 1 | Data Loading → Load and organize SNIPS dataset |
| 2 | Data Analysis → Visualize intent distribution and sentence lengths |
| 3 | Text Preprocessing → Cleaning, stopword removal, and lemmatization |
| 4 | Feature Extraction → TF-IDF vectorization with n-grams |
| 5 | Model Training → Multiclass Logistic Regression training |
| 6 | Evaluation → Accuracy, classification report, and confusion matrix |
| 7 | Model Saving → Export trained model and vectorizer |
| 8 | Web Deployment → Interactive Gradio prediction interface |

---

## 🧠 NLP Processing Pipeline

The project applies several Natural Language Processing techniques to improve text understanding and classification performance.

### Text Preprocessing

The preprocessing stage includes:

- Lowercasing text
- Removing punctuation and special characters
- Stopword removal using NLTK
- Word lemmatization using WordNetLemmatizer

These steps help normalize textual input and reduce noise before feature extraction.

---

## 🔍 Feature Extraction

The project uses **TF-IDF (Term Frequency–Inverse Document Frequency)** vectorization to convert text into numerical feature vectors.

### TF-IDF Configuration

- Unigrams + Bigrams (`ngram_range=(1,2)`)
- Maximum Features: `10,000`
- Sublinear TF Scaling enabled

This helps the model capture both individual words and phrase-level patterns within user queries.

---

## 🤖 Model Used

The final classification model is:

### Logistic Regression (Multinomial)

Configured with:

- `solver = lbfgs`
- `max_iter = 1000`
- `C = 5`
- `multi_class = multinomial`

The model was selected due to its strong performance on sparse NLP feature spaces generated from TF-IDF vectors.

---

## 🎯 Supported Intents

The classifier predicts the following intents from the SNIPS dataset:

- AddToPlaylist
- BookRestaurant
- GetWeather
- PlayMusic
- RateBook
- SearchCreativeWork
- SearchScreeningEvent

---

## 📊 Evaluation

Final evaluation is performed on a held-out test dataset using:

- Accuracy
- Classification Report
- Precision & Recall
- Confusion Matrix

<p align="center">
  <img width="665" height="432" alt="Image" src="https://github.com/user-attachments/assets/6d6df6e7-65bc-41df-963a-e1e84c186a0b" />
</p>

### Example Results

- Test Accuracy: **98.86%**
- Strong intent separation across all categories
- Minimal confusion between similar intents

The high accuracy demonstrates the effectiveness of combining TF-IDF vectorization with Logistic Regression for intent classification tasks.

---

## 🌐 Web Deployment

The trained model is deployed using **Gradio** for interactive real-time predictions.

### Web App Features

- Enter a user message
- Automatic preprocessing
- Real-time intent prediction
- Confidence score display
- Browser-based interactive interface

This allows the classifier to function as a practical frontend component for chatbots and conversational AI systems.

---

## 🖼️ Project Preview


<p align="center">
  <img width="1862" height="987" alt="Image" src="https://github.com/user-attachments/assets/bbc6ec48-1794-4aba-a7b6-30f296e073b0" />
</p>

---

## 📂 Project Structure

```bash
.
├── intent_classifier.ipynb
├── intent_classifier.pkl
├── vectorizer.pkl
├── dataset/
├── requirements.txt
└── README.md
```

---

## ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
cd YOUR_REPOSITORY
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

## ▶️ Run the Project

Run the notebook:

```bash
jupyter notebook intent_classifier.ipynb
```

Launch the Gradio interface:

```bash
python app.py
```

---

## 📈 Technologies Used

- Python
- Scikit-learn
- NLTK
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Gradio


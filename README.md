# 🧠 SNIPS Intent Classification System

<p align="left">
  <img src="https://img.shields.io/badge/Python-3.x-111827?style=flat-square&logo=python&logoColor=3776AB" alt="Python" />
  <img src="https://img.shields.io/badge/Scikit--Learn-TF--IDF_%2B_LogReg-111827?style=flat-square&logo=scikitlearn&logoColor=F7931E" alt="Scikit-Learn" />
  <img src="https://img.shields.io/badge/NLTK-NLP_Pipeline-111827?style=flat-square&logo=python&logoColor=38BDF8" alt="NLTK" />
  <img src="https://img.shields.io/badge/Gradio-Interactive_UI-111827?style=flat-square&logo=gradio&logoColor=F97316" alt="Gradio" />
  <img src="https://img.shields.io/badge/Accuracy-98.86%25-111827?style=flat-square" alt="Accuracy 98.86%" />
</p>

## 📌 Project Overview

Intent classification is a foundational component in Natural Language Processing (NLP) and conversational AI pipelines. Before passing a user query to an LLM or downstream agent, classifying user intent ensures low-latency routing and prevents tool-calling hallucinations.

This project implements an end-to-end **NLU Intent Classification Pipeline** trained on the **SNIPS benchmark dataset**, achieving **98.86% test accuracy** and providing an interactive **Gradio** web interface for real-time intent and confidence prediction.

The system:
- Cleans and normalizes raw natural language queries
- Applies NLTK stopword removal and WordNet lemmatization
- Extracts unigram and bigram TF-IDF representations (`10,000` features with sublinear scaling)
- Trains a tuned Multinomial Logistic Regression classifier
- Exports the trained pipeline (`intent_classifier.pkl`)
- Serves an interactive Gradio web interface directly from the workflow

---

## 📋 Pipeline Summary

| Step | Stage | Description |
| :--- | :--- | :--- |
| **0** | Configuration | Define dataset paths and the 7 SNIPS intent categories |
| **1** | Data Loading | Parse and structure the SNIPS benchmark dataset |
| **2** | Exploratory Data Analysis | Visualize intent class balance and query token distributions |
| **3** | Text Preprocessing | Lowercasing, regex punctuation removal, NLTK stopwords, and WordNet lemmatization |
| **4** | Feature Extraction | TF-IDF vectorization (`ngram_range=(1, 2)`, `max_features=10000`, `sublinear_tf=True`) |
| **5** | Model Training | Multinomial Logistic Regression (`solver='lbfgs'`, `C=5`, `max_iter=1000`) |
| **6** | Evaluation | Held-out test accuracy (**98.86%**), precision/recall report, and confusion matrix |
| **7** | Artifact Export | Serialize trained classifier pipeline to `intent_classifier.pkl` |
| **8** | Interactive Deployment | Launch Gradio web UI for real-time query testing and confidence visualization |

---

## 🎯 Supported SNIPS Intents

- `AddToPlaylist`
- `BookRestaurant`
- `GetWeather`
- `PlayMusic`
- `RateBook`
- `SearchCreativeWork`
- `SearchScreeningEvent`

---

## 📊 Evaluation & Results

Evaluated on the held-out test split:
- **Test Accuracy:** **98.86%**
- Strong diagonal separation across all 7 intent classes with minimal cross-intent confusion.

<p align="center">
  <img width="665" height="432" alt="Confusion Matrix" src="https://github.com/user-attachments/assets/6d6df6e7-65bc-41df-963a-e1e84c186a0b" />
</p>

---

## 🌐 Interactive Gradio Web Interface

The notebook launches an interactive **Gradio** prediction UI where users can type natural language requests and inspect the predicted intent alongside class confidence scores in real time:

<p align="center">
  <img width="1862" height="987" alt="Gradio Intent Classifier UI" src="https://github.com/user-attachments/assets/bbc6ec48-1794-4aba-a7b6-30f296e073b0" />
</p>

---

## 📂 Repository Structure

```text
Smart_Intent_Classifier/
├── intent_classifier.ipynb    # Full NLP pipeline, evaluation & Gradio app launcher
├── intent_classifier.pkl      # Serialized trained intent classification model
├── requirements.txt           # Python dependencies
└── README.md
```

---

## ⚙️ Installation & Usage

### 1. Clone the Repository

```bash
git clone https://github.com/Abdelrahman-18/Smart_Intent_Classifier.git
cd Smart_Intent_Classifier
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Run the Notebook & Launch Gradio UI

```bash
jupyter notebook intent_classifier.ipynb
```

Execute the notebook cells to run the preprocessing/training pipeline or load `intent_classifier.pkl` and launch the embedded Gradio web interface in your browser.

---

## 🛠️ Technologies Used

- **Python 3**
- **Scikit-Learn** (TF-IDF Vectorizer, Multinomial Logistic Regression)
- **NLTK** (Stopwords, WordNetLemmatizer)
- **Pandas & NumPy**
- **Matplotlib & Seaborn**
- **Gradio**

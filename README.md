# 🛡️ Veritas AI — Spam Detection Platform

> An AI-powered SMS spam detection system built with Python, Flask, and a modern HTML5/CSS3/JavaScript dashboard.

---

## 📌 Project Overview

**Veritas AI** is a machine learning web application that classifies text messages as **Spam** or **Ham (Safe)**. It uses a **Naive Bayes classifier** trained on the UCI SMS Spam Collection dataset and exposes predictions through a **Flask REST API** connected to a sleek real-time dashboard.

| Detail | Value |
|---|---|
| **Author** | Abdul Shakoor |
| **Email** | a.shakoor9744@gmail.om |
| **Model** | Multinomial Naive Bayes |
| **Accuracy** | 97.12% |
| **Dataset** | UCI SMS Spam Collection (5,572 messages) |
| **Backend** | Python 3.11 + Flask |
| **Frontend** | HTML5 + CSS3 + Vanilla JS + Chart.js |

---

## ⚙️ System Architecture

```
User Input (Message)
       ↓
Flask REST API (/predict)
       ↓
Text Preprocessing
  • Lowercase conversion
  • Symbol & punctuation removal
  • Stop-word filtering
       ↓
TF-IDF Vectorization
  • Converts text → numeric feature matrix
  • Vocabulary of 8,342 terms
       ↓
Naive Bayes Classifier
  • Calculates P(Spam | features)
  • Returns label + confidence score
       ↓
JSON Response → Dashboard UI
```

---

## 🗂️ Project Structure

```
spam_detector/
├── app.py                  # Flask server & API routes
├── model.py                # SpamDetectorModel class (load & predict)
├── preprocessing.py        # Text cleaning pipeline
├── train.py                # Model training script
├── requirements.txt        # Python dependencies
├── spam_model.pkl          # Trained Naive Bayes model (pre-built)
├── vectorizer.pkl          # Fitted TF-IDF vectorizer (pre-built)
├── Procfile                # For Render/Heroku deployment
├── templates/
│   └── index.html          # Main dashboard HTML
└── static/
    ├── style.css           # Dashboard styling
    └── script.js           # Frontend logic & Chart.js charts
```

---

## 🚀 Running Locally

### Prerequisites
- [uv](https://github.com/astral-sh/uv) (fast Python package manager) — or standard `pip`
- Python 3.11+

### Step 1 — Navigate to the project folder
```bash
cd spam_detector
```

### Step 2 — Create a virtual environment
```bash
uv venv --python 3.11
```

### Step 3 — Install dependencies
```bash
uv pip install -r requirements.txt
```

### Step 4 — Start the Flask server
```bash
.venv\Scripts\python.exe app.py
```

### Step 5 — Open in browser
```
http://localhost:5000
```

---

## 🌐 Dashboard Features

| Page | Description |
|---|---|
| **Dashboard** | Live stats, spam trend chart, pie chart, confidence distribution |
| **NLP Processing** | Step-by-step text preprocessing pipeline viewer |
| **TF-IDF Analysis** | Top keyword weights visualized as a bar chart |
| **Dataset Analytics** | Dataset statistics and distribution charts |
| **Model Details** | Naive Bayes model architecture and parameters |
| **Model Monitoring** | Latency sparkline and uptime metrics |
| **Prediction History** | Log of past analyzed messages |

---

## 🔌 API Reference

### `POST /predict`

Classifies a text message as Spam or Ham.

**Request Body (JSON):**
```json
{
  "message": "Congratulations! You've won a free prize. Click here now!"
}
```

**Response (JSON):**
```json
{
  "label": "Spam",
  "confidence": 0.97,
  "tfidf_scores": {
    "free": 0.42,
    "prize": 0.38,
    "click": 0.31
  },
  "steps": {
    "raw": "Congratulations! You've won a free prize. Click here now!",
    "lowercase": "congratulations! you've won a free prize. click here now!",
    "no_symbols": "congratulations youve won a free prize click here now",
    "no_stopwords": "congratulations won free prize click"
  }
}
```

---

## ☁️ Deployment (Render)

1. Push project to a **GitHub repository**
2. Go to [Render.com](https://render.com) → **New → Web Service**
3. Connect your GitHub repo
4. Configure:
   - **Runtime:** Python
   - **Build Command:** `pip install -r requirements.txt`
   - **Start Command:** `gunicorn app:app`
5. Click **Deploy**

---

## 🎓 Key Concepts

### Why Naive Bayes?
Naive Bayes is a probabilistic classifier based on Bayes' Theorem. It assumes all features (words) are independent — which works surprisingly well for text. It is fast, interpretable, and achieves near state-of-the-art performance on spam classification.

### What is TF-IDF?
**TF-IDF** (Term Frequency–Inverse Document Frequency) converts raw text into a numeric matrix. A word gets a **high score** if it appears frequently in one message but rarely across all messages — making it a strong signal for classification.

### What are the `.pkl` files?
Training takes time and compute. After training, the model state (`spam_model.pkl`) and the fitted vocabulary (`vectorizer.pkl`) are serialized with **Pickle** so the Flask server can load and serve them instantly without retraining.

---

## 📊 Model Performance

| Metric | Value |
|---|---|
| Accuracy | **97.12%** |
| Precision (Spam) | ~99% |
| Recall (Spam) | ~90% |
| Training Set | 4,457 messages |
| Test Set | 1,115 messages |
| Vocabulary Size | 8,342 terms |

---

## 📄 License

This project is for educational purposes.

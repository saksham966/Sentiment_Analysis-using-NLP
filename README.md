# 🧠 Sentiment Analysis using NLP

## 📌 Overview
This project builds a Sentiment Analysis model using Natural Language 
Processing (NLP) to classify text data (reviews/tweets) as 
**Positive**, **Negative**.

## 🚀 Features
- Text preprocessing (tokenization, stopword removal, lemmatization)
- Feature extraction using TF-IDF / Bag of Words
- Evaluation metrics: Accuracy, Precision, Recall, F1-Score
- Visualizations: Word Cloud, Confusion Matrix

## 🛠️ Tech Stack
- **Language:** Python
- **NLP:** NLTK, spaCy, TextBlob
- **ML:** Scikit-learn
- **Data:** Pandas, NumPy
- **Visualization:** Matplotlib, Seaborn

## 📂 Project Structure
├── dataset/          # Raw and processed data
├── notebooks/        # Jupyter notebooks
├── src/              # Source code
├── models/           # Saved models
├── requirements.txt  # Dependencies
└── README.md         # Project documentation

## ⚙️ Installation
```bash
git clone https://github.com/yourusername/sentiment-analysis.git
cd sentiment-analysis
pip install -r requirements.txt
```

## ▶️ Usage
```bash
python src/predict.py --text "This movie was amazing!"
```

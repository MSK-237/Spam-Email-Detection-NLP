# Spam Email Detection with NLP

## Project Overview

This project focuses on detecting spam emails using Natural Language Processing (NLP) and Machine Learning techniques. Email messages are transformed into numerical features using text vectorization methods and classified as Spam or Ham (Not Spam).

## Dataset Information

- Problem Type: Binary Classification
- Classes:
  - Spam
  - Ham (Not Spam)

## Data Analysis

The following exploratory data analysis (EDA) steps were performed:

- Dataset structure examination
- Missing value analysis
- Spam vs Ham distribution
- Message length analysis
- Word frequency analysis
- WordCloud visualization

## Text Preprocessing

The following preprocessing techniques were applied:

- Lowercase conversion
- Punctuation removal
- Stopword removal
- Text cleaning
- Tokenization

## Feature Engineering

Two vectorization techniques were evaluated:

### CountVectorizer
Converts text into word-frequency vectors.

### TF-IDF
Transforms text into weighted numerical features based on word importance.

## Machine Learning Model

### Logistic Regression

A Logistic Regression classifier was trained and selected as the final model.

## Results

| Model | Accuracy |
|---------|---------|
| Logistic Regression | ~98% |

The model achieved approximately 98% accuracy and demonstrated strong performance in spam email detection.

## Streamlit Application

A Streamlit web application was developed where users can enter email text and instantly receive a spam prediction.

Features:

- Email text input
- Automatic preprocessing
- Spam/Ham prediction
- Interactive interface

## Project Links

### Live Demo

🚀 [Launch Application](https://huggingface.co/spaces/MSK34/Spam-Email-Detection-NLP)

### Hugging Face Model

🤗 [View Model](https://huggingface.co/MSK34/spam-email-nlp-classifier)

### GitHub Repository

💻 [View Source Code](https://github.com/MSK-237/Spam-Email-Detection-NLP)

## Project Structure

```text
Spam-Email-Detection-NLP
│
├── src
│   ├── app.py
│   ├── spam_model.pkl
│   └── count_vectorizer.pkl
│
├── Spam Emails.ipynb
├── requirements.txt
├── README.md
└── LICENSE
```

## Libraries Used

- Pandas
- NumPy
- Scikit-Learn
- Streamlit
- Matplotlib
- Seaborn
- NeatText


## Conclusion

In this project, spam email detection was successfully implemented using NLP preprocessing techniques and Logistic Regression. Text vectorization methods such as CountVectorizer and TF-IDF were evaluated, and the final model achieved approximately 98% accuracy. The project was deployed using Streamlit and Hugging Face Spaces, enabling real-time spam prediction through a user-friendly interface.



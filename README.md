🐦 Twitter Sentiment Analysis
This project tackles a Natural Language Processing (NLP) problem—classifying tweets as hateful (racist/sexist) or not using text mining, machine learning, and data visualization techniques.

📌 Problem Statement
The goal is to detect hate speech in tweets. A tweet is labeled:

- 1 if it contains racist or sexist sentiment

- 0 otherwise

The task is to train models that can predict these labels on unseen tweets. The primary evaluation metric is F1-Score due to class imbalance.

📊 Project Workflow
1. Data Preprocessing

- Clean raw text by removing noise (punctuation, numbers, special characters, stopwords)
- Normalize case, remove duplicates, tokenize, and lemmatize words

2. Exploratory Data Analysis

- Most frequent words
- Word clouds by sentiment
- Hashtag and trend analysis

3. Feature Engineering

- Bag-of-Words (BoW)
- TF-IDF vectorization

4. Model Training

- Train multiple classifiers: Logistic Regression, Naive Bayes, SVM
- Evaluate using accuracy, precision, recall, and F1-score

📦 Tech Stack

- Languages: Python

- Libraries: Pandas, NumPy, Scikit-learn, NLTK, Matplotlib, Seaborn

- Models: Logistic Regression, SVM, Naive Bayes

📁 Project Structure

├── data/              # Dataset files
├── notebooks/         # Jupyter notebooks (EDA, modeling)
├── models/            # Saved models
├── src/               # Python scripts
├── README.md          # Project overview

🚀 How to Run

- Clone the repository

- Install dependencies:
pip install -r requirements.txt

- Run the Jupyter notebooks in order

🤝 Contributions
Open to collaboration and suggestions! Feel free to fork or raise an issue.

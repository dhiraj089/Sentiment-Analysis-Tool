# Sentiment Analysis Tool

A machine learning model that analyzes text and classifies it as **positive** 
or **negative** sentiment, trained on the NLTK Movie Reviews dataset.

## Overview
This project uses classic NLP techniques to build a sentiment classifier:
- Text cleaning and preprocessing (lowercasing, punctuation removal, stopword removal)
- TF-IDF vectorization to convert text into numerical features
- Logistic Regression for classification

## Dataset
- **Source**: NLTK's built-in `movie_reviews` corpus
- **Size**: 2,000 labeled movie reviews (1,000 positive, 1,000 negative)

## Tech Stack
- Python
- NLTK
- scikit-learn (TfidfVectorizer, LogisticRegression)
- Pandas, NumPy
- Matplotlib, Seaborn (for visualization)

## How It Works
1. Load and clean the movie review text
2. Convert text to TF-IDF feature vectors
3. Train a Logistic Regression classifier
4. Evaluate using accuracy score and confusion matrix
5. Test on custom user-input sentences

## Results
- Achieved ~85-88% accuracy on the test set
- Full evaluation metrics and confusion matrix included in the notebook

## How to Run
1. Open `sentiment_analysis.ipynb` in Google Colab
2. Run all cells in order
3. Try your own text in the final prediction cell

## Sample Output
Input: "This movie was absolutely fantastic, I loved every minute!"
Prediction: positive

Input: "Terrible plot, bad acting, total waste of time."
Prediction: negative

## Future Improvements
- Add a Flask web interface for live predictions
- Train on a larger dataset (e.g., IMDB 50K reviews)
- Experiment with deep learning models (LSTM, BERT)

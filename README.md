# Fake News Detection Using Machine Learning

## Project Overview

Fake News Detection is a machine learning project designed
to classify news articles as real or fake using Natural
Language Processing (NLP) and Logistic Regression.

The system processes textual data, extracts meaningful
features using TF-IDF vectorization, and predicts whether
a news article is genuine or fake.

## Objectives

- Detect fake and real news articles.
- Apply Natural Language Processing techniques.
- Perform text preprocessing and feature extraction.
- Train and evaluate a machine learning model.
- Predict the authenticity of user-provided news articles.

## Technologies Used

- Python
- Machine Learning
- Natural Language Processing (NLP)
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- TF-IDF Vectorization
- Logistic Regression
- Joblib
- Jupyter Notebook

## Project Workflow

1. Dataset collection
2. Data exploration and visualization
3. Text preprocessing
4. Training and testing data split
5. TF-IDF feature extraction
6. Logistic Regression model training
7. Model evaluation
8. Fake news prediction
9. Model and vectorizer saving

## Model Evaluation

The Logistic Regression model achieved a test accuracy
of 99.02% using TF-IDF feature extraction.

| Metric | Result |
|---|---:|
| Test Accuracy | 99.02% |
| Weighted Precision | 99% |
| Weighted Recall | 99% |
| Weighted F1-Score | 99% |
| Test Samples | 7,821 |
| Original Dataset Size | 44,898 |

The model was evaluated using accuracy, precision,
recall, F1-score, classification report, and
confusion matrix.

These results reflect performance on the selected
test dataset and do not guarantee accuracy on
unseen real-world misinformation.

## Dataset

This project uses the Fake and Real News Dataset
(ISOT) available on Kaggle.

### Dataset Details

| Category | Number of Articles |
|---|---:|
| Fake News | 23,481 |
| Real News | 21,417 |
| Total | 44,898 |

### Dataset Source

https://www.kaggle.com/datasets/clmentbisaillon/fake-and-real-news-dataset

### Dataset Verification

Both dataset files were verified against the Kaggle
download using SHA-256 checksums and confirmed
to be identical.

### Dataset Setup

1. Download the dataset from the Kaggle link.
2. Extract the downloaded ZIP file.
3. Create a folder named dataset.
4. Place Fake.csv and True.csv inside the dataset folder.

The dataset files are excluded from this repository
due to their large file sizes.
## Project Structure

    Fake-News-Detection/
    ├── dataset/
    ├── saved_model/
    │   ├── fake_news_model.pkl
    │   └── tfidf_vectorizer.pkl
    ├── Fake_News_Detection.ipynb
    ├── requirements.txt
    ├── README.md
    └── .gitignore

## Installation

Install the required Python libraries:

    pip install -r requirements.txt

## How to Run

1. Clone or download this repository.
2. Install the required dependencies.
3. Create the dataset folder if it does not exist.
4. Place Fake.csv and True.csv inside the dataset folder.
5. Open Fake_News_Detection.ipynb in Jupyter Notebook.
6. Execute the notebook cells sequentially.
7. Enter news text to obtain a prediction.

## Applications

- News article classification
- Misinformation detection research
- Digital media analysis
- Natural Language Processing applications

## Limitations

The model's predictions depend on its training data.
Predictions should not be treated as independent
verification of factual accuracy.

## Author

N.V.S.S. Vamsi Krishna

Computer Science Graduate | AI & Machine Learning |
Data Science

GitHub: https://github.com/Vamsi-Nidumolu
# Fake News Detection using Machine Learning

Classifies news articles as fake or real using TF-IDF features and three models:
Naive Bayes, Logistic Regression and Linear SVM.

## Dataset
"Fake and Real News Dataset" (Kaggle, by Clément Bisaillon): `Fake.csv` and `True.csv`.
Download both files from Kaggle before running.

## Run
Open `fake_news_detection.ipynb` in Google Colab, upload `Fake.csv` and `True.csv`, and run the cell.

## Limitations
The model learns writing style and topics from one dataset (mostly US political news).
It does not check facts, and may perform poorly on other sources, topics or languages.

## Results (test set, 7,766 articles)
| Model | Accuracy | F1 |
|---|---|---|
| Naive Bayes | 94.45% | 0.9484 |
| Logistic Regression | 98.16% | 0.9830 |
| Linear SVM | 98.71% | 0.9881 |

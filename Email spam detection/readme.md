# Email Spam Detection using Machine Learning

## Project Overview

This project uses Machine Learning to classify SMS messages as Spam or Ham (Not Spam). It uses Natural Language Processing (NLP) techniques and a Naive Bayes algorithm to identify unwanted messages.

## Objectives

- Load and explore the SMS dataset.
- Analyze message and label columns.
- Convert text messages into numerical features using TF-IDF.
- Split the dataset into training and testing sets.
- Train a Naive Bayes classification model.
- Predict whether messages are Spam or Ham.
- Evaluate the model using performance metrics.

## Technologies Used

- Python
- Pandas
- Scikit-learn
- Matplotlib
- Seaborn
- TF-IDF
- Naive Bayes Algorithm
- VS Code

## Dataset

**Dataset Name:** SMS Spam Collection Dataset

**Source:** Kaggle

[Download Dataset](https://www.kaggle.com/datasets/uciml/sms-spam-collection-dataset)

The dataset contains SMS messages classified into two categories:

- **Spam:** Unwanted or promotional messages.
- **Ham:** Normal or legitimate messages.

## Machine Learning Workflow

1. Load the SMS dataset.
2. Explore the dataset and understand its columns.
3. Preprocess the message labels.
4. Apply TF-IDF vectorization.
5. Split the dataset into training and testing data.
6. Train the Multinomial Naive Bayes model.
7. Predict Spam or Ham messages.
8. Evaluate model performance.

## Algorithm Used

**Multinomial Naive Bayes**

Naive Bayes is a supervised machine learning classification algorithm based on Bayes' theorem. It is commonly used for text classification tasks such as spam detection.

## Evaluation Metrics

The model is evaluated using:

- Accuracy
- Precision
- Recall
- Confusion Matrix
- Classification Report



## How to Run

**1. Install required libraries**

```bash
python -m pip install pandas scikit-learn matplotlib seaborn
```

**2. Run the Python file**

```bash
python spam_detection.py
```

**3. View the Results**

The program displays:
- Dataset information
- Training and testing details
- Model predictions
- Accuracy, precision and recall
- Confusion matrix visualization
- Custom message predictions

## Conclusion

This project demonstrates how Machine Learning and NLP techniques can be used to identify spam messages. The Naive Bayes algorithm classifies messages based on their text features extracted using TF-IDF.

## Author
AARTHY V

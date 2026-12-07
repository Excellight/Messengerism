MessageGuard AI

Development of an Intelligent SMS Spam Detection System Using Natural Language Processing and Machine Learning

Project Overview

MessageGuard AI is a machine-learning-based SMS spam detection system that uses Natural Language Processing (NLP) to classify text messages as either HAM (legitimate) or SPAM (unwanted or potentially fraudulent).

The system analyses message content and selected message features to identify patterns commonly associated with spam. It provides users with a simple interface for submitting messages and viewing classification results.

Problem Statement

SMS messages are still used to distribute unwanted advertisements, misleading offers, and potentially fraudulent messages. Identifying such messages manually can be difficult, especially when they resemble legitimate communication.

MessageGuard AI explores how NLP and machine learning can help automate the identification of SMS spam.

Project Objectives

- Develop an intelligent SMS spam classification system.
- Apply text preprocessing techniques to improve message representation.
- Extract textual features using TF-IDF.
- Train and compare multiple machine-learning algorithms.
- Evaluate model performance using classification metrics and confusion matrices.
- Build an interactive application for testing SMS messages.

Dataset

The project uses the SMS Spam Collection Dataset from the UCI Machine Learning Repository.

- Original dataset: 5,572 messages.
- Original HAM messages: 4,825.
- Original SPAM messages: 747.
- Duplicate messages removed: 403.
- Final dataset: 5,169 messages.
- Final HAM messages: 4,516.
- Final SPAM messages: 653.

Dataset source: https://archive.ics.uci.edu/dataset/228/sms+spam+collection

Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- NLTK
- Matplotlib
- Seaborn
- TF-IDF Vectorization
- Streamlit
- Joblib

Methodology

The project followed these major stages:

1. Data Collection: Obtained the SMS Spam Collection dataset from UCI.
2. Data Exploration: Examined message distribution, duplicates, missing values, and message characteristics.
3. Data Cleaning: Removed duplicate records and prepared the dataset for modelling.
4. Exploratory Data Analysis: Examined message lengths, word counts, and frequently occurring words across HAM and SPAM messages.
5. Text Preprocessing: Converted text to lowercase, replaced detected URLs and email addresses with placeholders, and normalized whitespace.
6. Feature Engineering: Extracted URL and email-related indicators, including URL count, email count, shortened URL indicators, and IP-address indicators.
7. Data Splitting: Divided the cleaned dataset into 80% training data and 20% testing data using stratified sampling.
8. Feature Extraction: Applied TF-IDF with unigram and bigram features, alongside selected numerical features.
9. Model Training: Trained and compared three machine-learning algorithms.
10. Model Evaluation: Evaluated the models using accuracy, spam precision, spam recall, F1-score, confusion matrices, and error analysis.
11. Model Deployment: Saved the selected model using Joblib and integrated it into a Streamlit application.

Machine Learning Models

The following algorithms were implemented and compared:

- Multinomial Naive Bayes
- Logistic Regression
- Linear Support Vector Machine (Linear SVM)

Model Evaluation Results

The models were evaluated on a test set containing 1,034 messages.

Model| Accuracy| Spam Precision| Spam Recall| Spam F1-Score
Linear SVM| 98.16%| 95.16%| 90.08%| 92.55%
Logistic Regression| 97.78%| 90.91%| 91.60%| 91.25%
Multinomial Naive Bayes| 96.23%| 100.00%| 70.23%| 82.51%

Selected Model

Linear Support Vector Machine (Linear SVM) was selected as the primary model because it achieved the highest overall accuracy, spam precision, and spam F1-score among the three models evaluated.

Although Logistic Regression achieved a slightly higher spam recall, Linear SVM provided a stronger overall balance between identifying spam and avoiding false alarms.

Application Features

- Text input for SMS messages.
- Optional sample messages for testing.
- Automated HAM or SPAM classification.
- Detection and display of URLs and email addresses found in submitted messages.
- Indicators for selected URL characteristics.
- Interactive Streamlit interface.

Model Performance and Limitations

The model achieved 98.16% accuracy on the held-out test set. However, performance on this dataset does not guarantee the same results on modern SMS messages.

The classifier learns statistical patterns from its training data and does not genuinely understand every message. It may produce false positives or miss spam messages.

Although the application identifies certain URL characteristics, it does not open links, check website reputation, or independently verify whether a URL is malicious. Therefore, MessageGuard AI should be treated as a spam-classification prototype rather than a complete fraud-detection or cybersecurity solution.

Future Improvements

- Integrate authorized email services for suspicious-message analysis.
- Introduce URL reputation and threat-intelligence checks.
- Explore screenshot-based message analysis using OCR.
- Develop a more advanced web interface and API.
- Evaluate the model using larger and more recent SMS datasets.
- Explore deep-learning approaches for improved text classification.

Conclusion

MessageGuard AI demonstrates the application of Natural Language Processing and supervised machine learning to SMS spam detection. Through data preprocessing, TF-IDF feature extraction, model comparison, and deployment, the project provides an interactive prototype for classifying SMS messages and identifying potentially unwanted communication.

Repository

GitHub: https://github.com/Excellight/Messengerism
Streamlit app: https://messengerism-7xwvzm5xjcraca5q9wor8y.streamlit.app/

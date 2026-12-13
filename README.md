Customer Support Ticket Classification using Machine Learning

Project Overview

This project develops a machine learning system to automatically classify customer support tickets into categories and assign priority levels (High, Medium, Low).

The goal is to help support teams understand customer issues and respond more efficiently.

Objectives

- Clean and preprocess customer support text.
- Convert text into numerical features using TF-IDF.
- Classify support tickets into categories.
- Assign priority levels using keyword-based rules.
- Evaluate model performance.

Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- NLTK
- Scikit-learn
- Matplotlib
- Seaborn

Dataset

Source: Hugging Face – Bitext Customer Support LLM Chatbot Training Dataset

The dataset contains customer instructions, categories, intents, and responses.

Project Workflow

1. Data collection
2. Data inspection and preprocessing
3. Text cleaning
4. TF-IDF feature extraction
5. Train-test splitting
6. Naive Bayes classification
7. Model evaluation
8. Priority assignment
9. Priority distribution visualization
10. New ticket testing
11. Confusion matrix visualization

Machine Learning Model

Multinomial Naive Bayes is used to predict the category of a customer support ticket.

Priority Classification

Priority levels are assigned using keyword-based rules:

- High: Urgent or critical issues.
- Medium: General problems, errors, or delays.
- Low: Other requests.

Note: Priority assignment uses rule-based logic, not a separately trained priority prediction model, because the dataset does not contain priority labels.

Results

The model is evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

Project Files

- "Support_Ticket_Classification.ipynb" – Complete implementation and analysis.
- "README.md" – Project documentation.

Conclusion

This project demonstrates how Natural Language Processing and Machine Learning can automate customer support ticket categorization and assist support teams with priority-based handling.

Internship

Machine Learning Internship – Future Interns

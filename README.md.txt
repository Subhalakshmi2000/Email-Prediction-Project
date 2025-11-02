Spam–Ham Email Classification

This project classifies emails as **Spam** or **Ham (Not Spam)** using Logistic Regression and CountVectorizer in Python.


Technologies Used:

* Python
* pandas
* scikit-learn
* matplotlib
* numpy

Dataset Information:

File Name: Email.csv
Separator: Tab (\t)

Columns:

1. label – “spam” or “ham”
2. text – Email content

Example:
spam    Congratulations! You won a lottery...
ham     Hey, are we meeting today?

Project Steps:

1. Load dataset using pandas
2. Convert text data into numeric features using CountVectorizer
3. Split the data into training and testing sets
4. Train the Logistic Regression model
5. Evaluate using accuracy, confusion matrix, and classification report
6. Plot actual vs predicted values using matplotlib


Sample Output:

Accuracy: 0.97
Confusion Matrix:
[[143   2]
[  3  67]]

 How to Run:

1. Install dependencies:
   pip install pandas scikit-learn matplotlib numpy

2. Run the Python file:
   python spam_ham.py


Description:

This project helps identify spam messages based on their text content.
It’s a simple demonstration of Natural Language Processing (NLP) and machine learning for text classification.

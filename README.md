# spam-text-classification-ml
# Spam Detection using Machine Learning (Naive Bayes & SVM)

##  Overview
This project implements a text classification system to detect spam messages using supervised machine learning algorithms. It applies Natural Language Processing (NLP) techniques and feature engineering to convert raw text into numerical data, followed by model training and evaluation.

The classification task predicts whether a message is:
- **Spam (1)**
- **Ham (0)**

##  Features
- Text preprocessing and cleaning
- Feature extraction using TF-IDF Vectorization
- Model training using:
  - Naive Bayes
  - Support Vector Machine (SVM)
- Model evaluation using accuracy score
- Comparison of multiple classification algorithms

##  Concepts Used
- Supervised Learning
- Naive Bayes (Probabilistic Classifier)
- Support Vector Machine (SVM)
- Feature Engineering
- TF-IDF (Term Frequency–Inverse Document Frequency)
- Text Vectorization

##  Workflow
1. Load dataset
2. Select relevant columns (labels and messages)
3. Convert labels (spam/ham) into numeric format
4. Transform text into numerical features using TF-IDF
5. Split dataset into training and testing sets
6. Train models (Naive Bayes & SVM)
7. Evaluate models using accuracy

##  Technologies Used
- Python
- Pandas
- Scikit-learn

##  Project Structure

├── spam.csv
├── text_classification.py
├── README.md


##  Results
- Successfully classified text messages as spam or ham.
- Naive Bayes performed efficiently with fast training.
- SVM provided strong performance on high-dimensional text data.
- TF-IDF helped in capturing important textual features.

##  How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/spam-text-classification-ml.git

Navigate to the project folder:

cd spam-text-classification-ml

Install dependencies:

pip install pandas scikit-learn

Run the script:

python text_classification.py

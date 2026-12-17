# Credit Card Fraud Detection Using Machine Learning

## Project Overview

Credit card fraud detection is an important application of Machine Learning in the financial industry.

The main objective of this project is to identify fraudulent credit card transactions using Machine Learning algorithms and compare their performance.

This project uses Python, Pandas, NumPy, Matplotlib, Seaborn, and Scikit-learn to perform data analysis, preprocessing, model training, and evaluation.

## Dataset Information

**Dataset:** Credit Card Fraud Detection

**Source:** [Kaggle Dataset](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)

- Total Transactions: 284,807
- Total Features: 30
- Target Column: `Class`
- Genuine Transactions: 284,315
- Fraudulent Transactions: 492

### Target Variable

- `0` – Genuine Transaction
- `1` – Fraudulent Transaction

The dataset is highly imbalanced because fraudulent transactions represent only a small percentage of all transactions.

**Note:** Download `creditcard.csv` from Kaggle and place it in your project folder. The dataset is not included in this repository.

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Imbalanced-learn (SMOTE)

## Project Workflow

### 1. Data Loading
- Imported the required Python libraries.
- Loaded the credit card transaction dataset using Pandas.
- Checked the dataset shape and column information.

### 2. Exploratory Data Analysis (EDA)
- Analyzed the dataset structure.
- Checked missing values and duplicate records.
- Analyzed genuine and fraudulent transactions.
- Visualized the class distribution.
- Explored transaction amounts and other features.

### 3. Data Preprocessing
- Handled duplicate records where necessary.
- Separated independent and dependent variables.
- Applied feature scaling to `Time` and `Amount`.
- Split the dataset into training and testing data.

### 4. Handling Imbalanced Data
- Identified the imbalance between genuine and fraudulent transactions.
- Applied SMOTE to the training data to handle class imbalance.

### 5. Model Building

Implemented and compared the following Machine Learning algorithms:

**Logistic Regression**
- Built a classification model.
- Evaluated its ability to identify fraudulent transactions.

**Random Forest Classifier**
- Trained an ensemble learning model.
- Evaluated its fraud detection performance.

**Isolation Forest**
- Implemented an unsupervised anomaly detection algorithm.
- Identified unusual transaction patterns.

### 6. Model Evaluation

Evaluated the models using:

- Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix

## Model Performance

The following results were obtained during model evaluation:

| Model | Accuracy | Precision | Recall | F1 Score |
|---|---:|---:|---:|---:|
| Logistic Regression | 97.52% | 5.61% | 87.37% | 10.55% |
| Random Forest | 99.95% | 92.11% | 73.68% | 81.87% |
| Isolation Forest | 96.07% | 3.28% | 78.95% | 6.30% |

### Best Performing Model

Random Forest achieved the highest F1 Score of **81.87%** among the three evaluated models.

It also achieved a precision of 92.11% and recall of 73.68%.

The best model depends on the business requirement. In fraud detection, recall is important because missing fraudulent transactions can cause financial losses.

## Key Learnings

- Practical experience with Exploratory Data Analysis.
- Understanding highly imbalanced datasets.
- Data preprocessing and feature scaling.
- Applying SMOTE for class imbalance.
- Implementing classification and anomaly detection algorithms.
- Evaluating models using classification metrics.
- Comparing Machine Learning model performance.

## How to Run This Project

### Step 1: Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2: Open the project folder

```bash
cd Credit_Card_Fraud_Detection
```

### Step 3: Install the required libraries

```bash
pip install -r requirements.txt
```

### Step 4: Download the dataset

Download `creditcard.csv` from Kaggle and place it inside the project folder.

### Step 5: Open Jupyter Notebook

```bash
jupyter notebook
```

### Step 6: Run the notebook

Open `Credit_Card_Fraud_Detection.ipynb` and execute the cells step by step.

## Author

**Data Analytics and Machine Learning Enthusiast**

## Project Status

Completed – Machine Learning model implementation and performance comparison.

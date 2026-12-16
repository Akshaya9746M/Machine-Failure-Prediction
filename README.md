
# Machine Failure Prediction Using Machine Learning

## Project Overview

This project predicts machine failure using the AI4I 2020 Predictive Maintenance Dataset.

Five different Machine Learning algorithms are implemented and their accuracy scores are compared to identify the best-performing algorithm.

## Dataset Information

- Dataset Name: AI4I 2020 Predictive Maintenance Dataset
- Total Rows: 10,000
- Total Columns: 14
- Target Column: Machine failure

### Target Values

- 0 - No Machine Failure
- 1 - Machine Failure

## Machine Learning Algorithms Used

1. K-Nearest Neighbors (KNN)
2. Support Vector Machine (SVM)
3. Multinomial Naive Bayes
4. Decision Tree
5. Random Forest

## Common Steps Followed

### 1. Import Libraries
Imported the required Python libraries:

- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

### 2. Load Dataset

Loaded the AI4I 2020 dataset using Pandas.

### 3. Data Exploration

- shape()
- head()
- tail()
- info()
- describe()

### 4. Data Cleaning

- Checked missing values.
- Removed unnecessary columns.
- Checked dataset information.

### 5. Data Visualization

- Bar Chart
- Count Plot
- Machine Failure Distribution

### 6. Data Encoding

Used LabelEncoder to convert categorical values into numerical values.

### 7. Feature Selection

Separated input features (X) and target variable (y).

### 8. Train-Test Split

Used train_test_split().

- Training Data: 70%
- Testing Data: 30%
- random_state = 42

### 9. Model Training

Trained five different Machine Learning algorithms using the training dataset.

### 10. Model Prediction

Used the trained models to predict machine failure.

### 11. Model Evaluation

Evaluated the models using:

- Accuracy Score
- Confusion Matrix
- Classification Report
- Precision
- Recall
- F1-Score

## Algorithm Accuracy Comparison

| Algorithm | Accuracy |
|---|---:|
| KNN | 97.93% |
| SVM | 96.93% |
| Naive Bayes | 64.90% |
| Decision Tree | 97.90% |
| Random Forest | 98.13% |

## Best Performing Algorithm

Random Forest achieved the highest accuracy of 98.13%.

## Algorithm-Specific Steps

- KNN: Applied StandardScaler before model training.
- SVM: Used Support Vector Classifier.
- Naive Bayes: Used MultinomialNB.
- Decision Tree: Used DecisionTreeClassifier.
- Random Forest: Used RandomForestClassifier with 100 estimators.

## Streamlit Application

Created a Streamlit application to compare the accuracy of all five algorithms.

### Streamlit Features

- Display all five algorithm accuracy scores.
- Accuracy comparison bar chart.
- Best algorithm identification.
- Confusion Matrix.
- Classification Report.

### Run Streamlit Application

Install required libraries:

```bash
pip install streamlit 
```

Run the application:

```bash
streamlit run machine_failure_streamlit.py
```

## Conclusion

Five Machine Learning algorithms were implemented to predict machine failure.

Among the five algorithms, Random Forest achieved the highest accuracy of 98.13%.

## 👩‍💻 Author
Akshaya

## 🚀 Clone Repository

To clone this repository, run the following command:

```bash
git clone https://github.com/Akshaya9746M/fraud-detection-analysis.git


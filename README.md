# Iris Flower Classification

## Project Overview

The Iris Flower Classification project is a Machine Learning application that classifies iris flowers into three different species based on their physical measurements.

The model is trained using the famous Iris dataset and predicts the species of a flower using the following features:

* Sepal Length
* Sepal Width
* Petal Length
* Petal Width

The possible output classes are:

* Setosa
* Versicolor
* Virginica

---

## Objective

The objective of this project is to build a Machine Learning model that can accurately classify iris flowers into their respective species using supervised learning techniques.

---

## Dataset

The dataset used in this project is the Iris Dataset available in Scikit-Learn.

Dataset Information:

* Total Samples: 150
* Features: 4
* Classes: 3

Features:

1. Sepal Length (cm)
2. Sepal Width (cm)
3. Petal Length (cm)
4. Petal Width (cm)

Target Classes:

* Setosa
* Versicolor
* Virginica

---

## Technologies Used

* Python
* NumPy
* Pandas
* Matplotlib
* Seaborn
* Scikit-Learn
* Jupyter Notebook

---

## Project Workflow

### 1. Data Loading

* Loaded the Iris dataset from Scikit-Learn.
* Converted the dataset into a Pandas DataFrame.

### 2. Data Exploration

* Checked dataset shape.
* Examined dataset information.
* Generated statistical summaries.
* Verified missing values.

### 3. Data Visualization

* Scatter Plot
* Pair Plot
* Correlation Heatmap

### 4. Data Preparation

* Split dataset into training and testing sets.
* Training Data: 80%
* Testing Data: 20%

### 5. Model Training

* Applied Logistic Regression algorithm.
* Trained the model using the training dataset.

### 6. Model Evaluation

* Accuracy Score
* Confusion Matrix
* Classification Report

### 7. Prediction

* Predicted species for test samples.
* Tested custom flower measurements.

---

## Model Used

### Logistic Regression

Logistic Regression is a supervised machine learning algorithm used for classification tasks. It predicts the probability of a sample belonging to a particular class.

---

## Results

### Accuracy Score

Accuracy Achieved: **100%**

### Confusion Matrix

The confusion matrix shows that all flower species were classified correctly.

### Classification Report

Performance Metrics:

* Precision: 1.00
* Recall: 1.00
* F1-Score: 1.00

---

## Sample Prediction

Input:

```python
[5.1, 3.5, 1.4, 0.2]
```

Output:

```text
Setosa
```

---

## Project Structure

```text
Iris_Flower_Classification/
│
├── iris_classification.ipynb
├── README.md
├── report.docx
└── screenshots/
```

---

## Conclusion

This project successfully demonstrates the implementation of a Machine Learning classification model using the Iris dataset. Logistic Regression achieved excellent performance with 100% accuracy on the testing dataset. The model can accurately classify iris flowers into Setosa, Versicolor, and Virginica species based on their measurements.

---

## Author

**Tanuku Ram Sai**

Machine Learning with Python Internship Project

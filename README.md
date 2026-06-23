# Breast Cancer Classification Using K-Nearest Neighbors

## Project Overview

This project applies the K-Nearest Neighbors (KNN) classification algorithm to predict whether a tumor is benign or malignant using the Breast Cancer Wisconsin dataset from Scikit-learn.

The analysis includes data exploration, preprocessing, feature scaling, hyperparameter tuning, model evaluation, and interpretation of classification results. The goal is to build a reliable pattern recognition model capable of accurately distinguishing between cancer classes.

---

## Project Objectives

* Load and explore the breast cancer dataset
* Examine the distribution of features and target classes
* Split the data into training and testing sets
* Standardize features using StandardScaler
* Build an initial KNN classifier
* Tune the value of k using cross-validation
* Identify the optimal number of neighbors
* Evaluate the model using multiple classification metrics
* Generate and interpret the confusion matrix
* Test predictions on new observations
* Provide practical recommendations based on the results

---

## Dataset Variables

The Breast Cancer Wisconsin dataset contains 30 numerical features extracted from digitized images of breast masses.

### Target Variable

| Value | Diagnosis |
|---------|-----------|
| 0 | Malignant |
| 1 | Benign |

### Features Include

- Mean Radius
- Mean Texture
- Mean Perimeter
- Mean Area
- Mean Smoothness
- Mean Compactness
- Mean Concavity
- Mean Concave Points
- Mean Symmetry
- Mean Fractal Dimension

and 20 additional derived measurements.

---

## Methodology

The project followed the steps below:

1. Data Loading and Inspection
2. Missing Value Analysis
3. Exploratory Data Analysis (EDA)
4. Train-Test Split
5. Feature Scaling using StandardScaler
6. Initial KNN Model Construction
7. Hyperparameter Tuning using Cross-Validation
8. Selection of the Optimal k Value
9. Final Model Training
10. Performance Evaluation
11. Confusion Matrix Analysis
12. Business Interpretation and Recommendations

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Jupyter Notebook

---

## Installation

Install the required libraries using:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

---

## Running the Project

### 1. Clone the repository

```bash
git clone <repository-url>
```

### 2. Navigate to the project folder

```bash
cd breast-cancer-knn-classification
```

### 3. Launch Jupyter Notebook

```bash
jupyter notebook
```

### 4. Open

```text
knn_classification.ipynb
```

### 5. Run all cells sequentially

---

## Model Performance

| Metric | Value |
|----------|-------|
| Accuracy | 98.25% |
| Precision | 97.30% |
| Recall | 100.00% |
| F1-Score | 98.63% |
| Best K | 3 |

---

## Confusion Matrix

```text
[[40  2]
 [ 0 72]]
```

Where:

- True Negatives = 40
- False Positives = 2
- False Negatives = 0
- True Positives = 72

---

## Key Findings

* Cross-validation identified **k = 3** as the optimal number of neighbors.
* The KNN classifier achieved an accuracy of **98.25%**, demonstrating excellent predictive performance.
* Precision reached **97.30%**, indicating very few false positive predictions.
* Recall achieved **100%**, meaning all malignant tumors were successfully detected.
* The F1-score of **98.63%** indicates an excellent balance between precision and recall.
* Feature scaling significantly improved model performance because KNN relies on distance calculations.
* The confusion matrix showed that no malignant cases were missed, which is especially important in medical diagnosis.

---

## Recommendations

Based on the findings, the following recommendations are proposed:

* Continue using feature scaling when implementing KNN models because distance-based algorithms are sensitive to variable magnitudes.
* Use k = 3 since cross-validation demonstrated that it provides the best predictive performance.
* Consider deploying the model as a decision-support system for assisting healthcare professionals.
* Compare KNN with other classification algorithms such as Logistic Regression, Random Forest, and Support Vector Machines.
* Validate the model on external datasets before real-world deployment.

---

## Repository Structure

```text
breast-cancer-knn-classification/
│
├── K-Nearest_Neighbor_analysis.ipynb
├── README.md 
└── requirements.txt
```

---

## Author

Godwill Morgan Lekwa

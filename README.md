# Semiconductor-Manufacturing-ML
Semiconductor Pass/Fail Prediction using Machine Learning
# 🏭 Semiconductor Manufacturing Pass/Fail Prediction

<p align="center">
  <b>Machine Learning Based Semiconductor Quality Prediction System</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-blue?logo=python">
  <img src="https://img.shields.io/badge/Machine-Learning-orange">
  <img src="https://img.shields.io/badge/Scikit--Learn-ML-yellow?logo=scikitlearn">
  <img src="https://img.shields.io/badge/Status-Completed-success">
</p>

---

## 📌 Project Overview

Semiconductor manufacturing requires accurate quality monitoring to
identify defective products and maintain production standards.

This project implements a Machine Learning-based prediction system
that analyzes manufacturing parameters and classifies semiconductor
products into two categories:

- PASS – Product meets the defined manufacturing conditions.
- FAIL – Product violates one or more predefined conditions.

Three Machine Learning algorithms are trained and compared to
identify the best-performing classification model.

## 🎯 Project Objectives

- Analyze semiconductor manufacturing parameters.
- Generate and preprocess manufacturing data.
- Develop Machine Learning classification models.
- Predict semiconductor manufacturing PASS/FAIL conditions.
- Compare model performance using accuracy.
- Visualize classification results using graphs and confusion matrices.

## 🛠️ Technologies Used

| Technology | Application |
|---|---|
| Python | Programming |
| NumPy | Numerical Computation |
| Pandas | Data Processing |
| Matplotlib | Data Visualization |
| Seaborn | Statistical Visualization |
| Scikit-learn | Machine Learning |
| Joblib | Model Saving |
| Jupyter Notebook | Development Environment |

## 📊 Dataset Description

The project uses a synthetically generated dataset containing
1,000 manufacturing samples.

### Input Parameters

| Parameter | Description |
|---|---|
| Temperature | Manufacturing temperature |
| Pressure | Manufacturing pressure |
| Humidity | Environmental humidity |
| Voltage | Operating voltage |
| Speed | Machine operating speed |

### Output Classification

| Class | Meaning |
|---|---|
| 0 | PASS |
| 1 | FAIL |

**Dataset Details:**
- Total Samples: 1,000
- Training Samples: 800
- Testing Samples: 200
- Input Features: 5
- Output Classes: 2

**Note:** The dataset is synthetically generated using NumPy.
The PASS/FAIL labels are assigned using predefined parameter
thresholds.

## 🤖 Machine Learning Algorithms

Three classification algorithms are implemented:

1. Random Forest Classifier
2. Decision Tree Classifier
3. Logistic Regression

The models are trained using the same training and testing datasets.
Their performance is evaluated using classification accuracy.

## ⚙️ Project Workflow

## ⚙️ Project Workflow

```mermaid
flowchart TD

    A([START]) --> B[Import Required Libraries]

    B --> C[Generate Semiconductor Dataset]

    C --> D[Define PASS / FAIL Conditions]

    D --> E[Data Preprocessing]

    E --> F[Train-Test Splitting]

    F --> G[Feature Scaling]

    G --> H[Machine Learning Model Training]

    H --> I[Random Forest]
    H --> J[Decision Tree]
    H --> K[Logistic Regression]

    I --> L[Model Evaluation]
    J --> L
    K --> L

    L --> M[Compare Model Accuracy]

    M --> N[Best Model Selection]

    N --> O[New Data Prediction]

    O --> P{Prediction Result}

    P --> Q[PASS]
    P --> R[FAIL]

    Q --> S([END])
    R --> S

    style A fill:#d4edda,stroke:#28a745,color:#000
    style S fill:#d4edda,stroke:#28a745,color:#000
    style P fill:#fff3cd,stroke:#ffc107,color:#000
    style Q fill:#d4edda,stroke:#28a745,color:#000
    style R fill:#f8d7da,stroke:#dc3545,color:#000

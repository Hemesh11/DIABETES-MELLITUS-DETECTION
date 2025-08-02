# Diabetes Mellitus Prediction Project

[![Python](https://img.shields.io/badge/Python-3.7%2B-blue.svg)](https://www.python.org/)
[![Scikit-learn](https://img.shields.io/badge/Scikit--learn-Latest-orange.svg)](https://scikit-learn.org/)
[![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange.svg)](https://tensorflow.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## 📖 Overview

This project implements a comprehensive machine learning solution for predicting diabetes mellitus using the Pima Indians Diabetes Dataset. The project includes extensive exploratory data analysis (EDA), data preprocessing, multiple machine learning models implementation, and deep neural network approaches to achieve accurate diabetes prediction.

## 🎯 Objectives

- **Primary Goal**: Develop robust machine learning models to predict diabetes onset in patients
- **Secondary Goals**:
  - Perform comprehensive exploratory data analysis
  - Compare multiple machine learning algorithms
  - Implement deep learning approaches
  - Evaluate model performance using various metrics
  - Provide insights into feature importance for diabetes prediction

## 📊 Dataset

The project uses the **Pima Indians Diabetes Database** which contains:
- **768 samples** with **9 features**
- **Target variable**: Outcome (0 = No diabetes, 1 = Diabetes)
- **Features**:
  - Pregnancies: Number of times pregnant
  - Glucose: Plasma glucose concentration
  - BloodPressure: Diastolic blood pressure (mm Hg)
  - SkinThickness: Triceps skin fold thickness (mm)
  - Insulin: 2-Hour serum insulin (mu U/ml)
  - BMI: Body mass index (weight in kg/(height in m)^2)
  - DiabetesPedigreeFunction: Diabetes pedigree function
  - Age: Age in years

### Dataset Statistics
- **No missing values** after preprocessing
- **500 non-diabetic cases** (65.1%)
- **268 diabetic cases** (34.9%)
- Zero values in some features were replaced with mean values

## 🔍 Methodology

### 1. Data Preprocessing
- **Data Cleaning**: Removed duplicates and handled missing values
- **Zero Value Treatment**: Replaced zero values in glucose, blood pressure, skin thickness, insulin, and BMI with respective mean values
- **Feature Scaling**: Applied StandardScaler for normalization
- **Train-Test Split**: 70% training, 30% testing

### 2. Exploratory Data Analysis (EDA)
- **Statistical Analysis**: Descriptive statistics and data distribution
- **Data Visualization**: 
  - Histograms for feature distributions
  - Correlation heatmaps
  - Box plots for outlier detection
  - Count plots for target variable distribution
- **Feature Analysis**: Correlation analysis between features and target variable

### 3. Machine Learning Models Implemented

#### Traditional Machine Learning Algorithms:
1. **Logistic Regression**
2. **K-Nearest Neighbors (KNN)**
3. **Naive Bayes (Gaussian)**
4. **Support Vector Machine (SVM)**
5. **Decision Tree Classifier**
6. **Random Forest Classifier**

#### Deep Learning Approach:
- **Deep Neural Network (DNN)** using TensorFlow
  - Multiple hidden layers with configurable units
  - Dropout regularization
  - Adam optimizer
  - Softmax activation

### 4. Model Evaluation Metrics
- **Accuracy Score**
- **Precision, Recall, F1-Score**
- **Confusion Matrix**
- **ROC-AUC Score**
- **ROC Curves**
- **Classification Reports**

## 📁 Project Structure

```
DIABETES MELLITUS PREDICTION/
├── README.md                                    # Project documentation
├── notebook8fcc1603b6.ipynb                    # Main analysis notebook (Traditional ML)
├── notebookb03f8c98fe.ipynb                   # Deep learning notebook (DNN)
├── research_papers/                            # Reference materials
│   ├── research_paper_1.pdf
│   ├── research_paper_2.pdf
│   ├── research_paper_3.pdf
│   ├── research_paper_4.pdf
│   └── research_paper_5.pdf
└── documentation/                              # Project documentation
    ├── 1 LITERATURE SURVEY - DIABETES DETECTION.pdf
    ├── 2 BASE PAPER IMPLEMENTATION AND PROPOSED WORK.pdf
    └── 3 PROPOSED WORK QUALITATIVE AND QUANTITATIVE.pdf
```

## 🛠️ Installation & Setup

### Prerequisites
```bash
Python 3.7+
Jupyter Notebook
```

### Required Libraries
```bash
pip install numpy pandas matplotlib seaborn scikit-learn tensorflow
```

### Additional Dependencies
```bash
pip install scikitplot warnings
```

## 🚀 Usage

### 1. Clone the Repository
```bash
git clone <repository-url>
cd "DIABETES MELLITUS PREDICTION"
```

### 2. Install Dependencies
```bash
pip install -r requirements.txt
```

### 3. Run the Analysis
```bash
# For traditional machine learning approaches
jupyter notebook notebook8fcc1603b6.ipynb

# For deep learning approach
jupyter notebook notebookb03f8c98fe.ipynb
```

## 📈 Results & Performance

### Model Performance Comparison
The project evaluates multiple algorithms and provides comprehensive performance metrics:

- **Best Performing Models**: Determined through cross-validation and multiple evaluation metrics
- **Feature Importance**: Analysis of which features contribute most to diabetes prediction
- **ROC Analysis**: Complete ROC curve analysis for all models
- **Confusion Matrix**: Detailed confusion matrices for each model

### Key Findings
- Glucose level is the most significant predictor
- BMI and age show strong correlation with diabetes outcome
- Deep neural networks show competitive performance with traditional ML models
- Model ensemble approaches provide improved prediction accuracy

## 🔬 Research & Documentation

The project includes comprehensive documentation:

1. **Literature Survey**: Review of existing diabetes detection methods
2. **Base Paper Implementation**: Implementation of established methodologies
3. **Proposed Work**: Novel approaches and improvements
4. **Qualitative & Quantitative Analysis**: Detailed performance evaluation

## 📊 Visualization Features

- **Interactive Plots**: Comprehensive visualization using matplotlib and seaborn
- **Model Comparison Charts**: Visual comparison of all model performances
- **Feature Distribution Analysis**: Detailed feature analysis plots
- **ROC Curve Visualization**: Complete ROC analysis for all models

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request


## 🔮 Future Work

- **Model Optimization**: Hyperparameter tuning for improved performance
- **Feature Engineering**: Additional feature creation and selection
- **Model Deployment**: Web application for real-time predictions
- **Extended Dataset**: Integration with larger, more diverse datasets
- **Ensemble Methods**: Advanced ensemble techniques implementation

---

## 📊 Quick Start Guide

### For Beginners:
1. Open `notebook8fcc1603b6.ipynb` for traditional ML approaches
2. Follow the step-by-step analysis
3. Run each cell sequentially
4. Observe results and model comparisons

### For Advanced Users:
1. Explore `notebookb03f8c98fe.ipynb` for deep learning implementation
2. Modify hyperparameters and architecture
3. Experiment with different preprocessing techniques
4. Compare results with traditional approaches

---

*This project demonstrates the application of machine learning and deep learning techniques for medical diagnosis prediction, contributing to the field of healthcare analytics and predictive medicine.*

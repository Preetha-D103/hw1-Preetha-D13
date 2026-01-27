[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/RXjrzloF)
[![Open in Visual Studio Code](https://classroom.github.com/assets/open-in-vscode-2e0aaae1b6195c2367325f4f02e2d04e9abb55f0b24a779b69b11b9e10269abc.svg)](https://classroom.github.com/online_ide?assignment_repo_id=22327939&assignment_repo_type=AssignmentRepo)
# Exploratory Data Analysis (EDA) of the Iris Dataset

## Course Details
- Course: MA5755 – Data Visualization  
- Institution: Indian Institute of Technology Madras (IIT Madras)  
- Assignment: Homework 1  
- Student: Preetha D  

---

## Aim of the Study

The primary aim of this assignment is to perform a comprehensive Exploratory Data Analysis (EDA) on the Iris dataset in order to:

- Understand the statistical properties of the dataset
- Analyze the distribution and variability of features
- Explore relationships between variables through visualization
- Interpret patterns and separability among classes (species)

EDA serves as a foundational step in data science and statistical modeling by providing insights into data structure before applying predictive models.

---

## Dataset Overview

The Iris dataset is a well-known multivariate dataset consisting of:

- 150 samples
- 4 continuous numerical features:
  - Sepal Length (cm)
  - Sepal Width (cm)
  - Petal Length (cm)
  - Petal Width (cm)
- 3 categorical classes:
  - Setosa
  - Versicolor
  - Virginica

The dataset was loaded using the `sklearn.datasets.load_iris` function and converted into a Pandas DataFrame for analysis.

---

## Repository Structure

hw1-Preetha-D13/
│

├── Assignment_1_EDA.ipynb # Jupyter Notebook containing analysis and visualizations

├── HW1_taskfile.pdf # Assignment problem statement

├── figs_results/ # Folder containing generated plots and figures

├── requirements.txt # List of Python dependencies

└── README.md # Project documentation


---

## Statistical and Analytical Methods Used

### 1. Data Inspection and Structure Analysis

- Examination of dataset dimensions using `shape`
- Inspection of data types and missing values using `info()`
- Preliminary exploration using `head()` and dataset description

---

### 2. Descriptive Statistical Analysis

For each numerical feature, the following statistics were computed:

- Mean:  
  Measures central tendency  
  \[
  \bar{x} = \frac{1}{n} \sum_{i=1}^{n} x_i
  \]

- Median:  
  Robust measure of central tendency

- Standard Deviation:  
  Measures dispersion  
  \[
  \sigma = \sqrt{\frac{1}{n}\sum_{i=1}^{n}(x_i - \bar{x})^2}
  \]

- Minimum and Maximum values
- Quartiles (Q1, Q2, Q3) and Interquartile Range (IQR)

These statistics were computed using Pandas and NumPy functions such as `describe()`.

---

### 3. Variability and Scale Analysis

- Comparison of variability across features using standard deviation and range
- Analysis of differences in measurement scales among features
- Identification of features with relatively higher dispersion (notably petal-related features)

---

### 4. Graphical Data Analysis (Visualization)

To understand the distribution and relationships among variables, the following visualizations were employed:

#### (a) Univariate Analysis
- Histograms to study feature distributions
- Boxplots to detect outliers and spread

#### (b) Bivariate Analysis
- Scatter plots to explore relationships between feature pairs
- Species-wise visualization using color coding

#### (c) Multivariate Insights
- Visual comparison of species separability using petal and sepal measurements

Visualization libraries:
- Matplotlib
- Seaborn

All generated figures were stored in the `figs_results/` directory.

---

### 5. Interpretative Analysis and Insights

Key observations from the analysis include:

- Petal length and petal width exhibit strong discriminative power among species.
- Setosa species is clearly separable from the other two species in the feature space.
- Sepal features show comparatively higher overlap among classes.
- Variability differs significantly across features, indicating heterogeneous dispersion.

These insights highlight the importance of petal-related features in classification tasks.

---

## Tools and Computational Environment

- Programming Language: Python  
- Libraries:
  - NumPy
  - Pandas
  - Matplotlib
  - Seaborn
  - Scikit-learn
- Development Environment:
  - Jupyter Notebook
  - Visual Studio Code (VS Code)

---

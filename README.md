# Machine Learning Journey 🚀

A hands-on journey towards becoming a Machine Learning Engineer.

This repository documents my daily learning, practical implementations, experiments, coding exercises, and projects as I progress from Python fundamentals to Machine Learning, Deep Learning, and Generative AI.

My focus is on understanding the mathematics behind algorithms, implementing concepts through code, analyzing model performance, and developing practical problem-solving skills.

---

## 🎯 Learning Objectives

- Build strong Python programming and problem-solving skills.
- Understand Mathematics, Statistics, and Probability for Machine Learning.
- Perform data cleaning, preprocessing, and Exploratory Data Analysis.
- Understand Feature Engineering and Feature Selection.
- Implement Machine Learning algorithms from scratch and using libraries.
- Understand model training, evaluation, and optimization.
- Explore Deep Learning and Generative AI.
- Develop end-to-end Machine Learning projects.

---

## 📚 Learning Roadmap

| Domain                   | Topics                                             |
| ------------------------ | -------------------------------------------------- |
| Python Programming       | Core Python, Data Structures, Functions, Modules   |
| Mathematics & Statistics | Linear Algebra, Probability, Statistics            |
| Data Analysis            | NumPy, Pandas, Data Cleaning, EDA                  |
| Data Preprocessing       | Missing Values, Outliers, Encoding, Scaling        |
| Feature Engineering      | Feature Selection, Transformation, Correlation     |
| Regression               | Simple, Multiple, Polynomial Regression            |
| Regularization           | Ridge, Lasso, Elastic Net                          |
| Model Evaluation         | MAE, MSE, RMSE, R² Score                           |
| Classification           | Logistic Regression, Decision Trees, Random Forest |
| Unsupervised Learning    | Clustering, Dimensionality Reduction               |
| Advanced ML              | Time Series, Ensemble Learning, XGBoost            |
| Deep Learning            | ANN, CNN, RNN, LSTM, GRU, YOLO                     |
| Generative AI            | LLMs, Prompt Engineering, RAG, MCP, AI Agents      |

---

# 📅 Daily Learning Progress

## Day 01 – Python Fundamentals & Data Processing

### Topics Covered

- Python data types and type conversion.
- String indexing, slicing, and splitting.
- Loops and conditional statements.
- List comprehension.
- Functional programming using `map()` and `lambda`.
- Lists, tuples, sets, and dictionaries.
- Nested data structures.
- Dictionary-based data lookup.
- Time complexity fundamentals.
- Performance benchmarking using `time`.
- Code profiling using `cProfile`.

### Practical Exercises

- Numerical data extraction and aggregation.
- Solving problems using loops, list comprehension, and map.
- String manipulation and data transformation.
- Dictionary lookup and nested data processing.

### Files

- `Day1.txt`
- `sample_question_1.ipynb`
- `sample_question_2.ipynb`
- `Task3.ipynb`
- `Task4.ipynb`
- `Task5.ipynb`
- `Task6.ipynb`

---

## Day 04 – Pandas, EDA & Linear Regression

### Topics Covered

**Pandas**

- Series and DataFrame.
- DataFrame creation and inspection.
- Data types and missing-value identification.
- Data cleaning and preprocessing concepts.

**Exploratory Data Analysis**

- Data distribution visualization.
- Pair plots.
- Scatter plots.
- Correlation analysis.
- Heatmaps using Seaborn.

**Feature Engineering**

- Understanding linear and non-linear relationships.
- Feature and target selection.
- Understanding correlation between variables.

**Linear Regression**

- Model creation and fitting.
- Training and prediction.
- Regression model evaluation.

### Practical Exercises

- Creating and inspecting Pandas DataFrames.
- Visualizing relationships between variables.
- Implementing Linear Regression.
- Exploring feature and target selection.
- Working with regression evaluation metrics.

### Files

- `Day4.txt`
- `Demo_day4.ipynb`
- `Demo2_Day4.ipynb`

---

## Day 05 – Multiple & Polynomial Regression, Regularization

### Topics Covered

**1. Multiple Linear Regression**

- Selecting independent variables (X) and dependent variable (Y).
- Understanding multiple input features.
- Model training and prediction.
- Training and testing performance.

**2. Polynomial Regression**

- Understanding non-linear relationships.
- Polynomial feature transformation.
- Using `PolynomialFeatures`.
- Comparing Linear and Polynomial Regression.

**3. Model Fitting**

- Underfitting.
- Best fit.
- Overfitting.
- Training score vs testing score.
- Train-test splitting using `train_test_split()`.

**4. Multicollinearity**

- Understanding multicollinearity.
- Variance Inflation Factor (VIF).
- Identifying relationships between independent features.

**5. Regularization Techniques**

- Ridge Regression (L2 regularization).
- Lasso Regression (L1 regularization).
- Elastic Net (combination of L1 and L2 regularization).
- Understanding regularization parameters.
- Comparing model coefficients.

**6. Model Comparison**

- Comparing Linear, Ridge, and Lasso coefficients.
- Visualizing coefficient differences.
- Evaluating training and testing scores.

### Practical Labs

| Notebook           | Implementation                                      |
| ------------------ | --------------------------------------------------- |
| `Lab-01.ipynb`     | Variance Inflation Factor (VIF)                     |
| `Lab-02.ipynb`     | Regression data visualization                       |
| `Lab-03.ipynb`     | Linear Regression, Ridge, Lasso and Elastic Net     |
| `Lab-04.ipynb`     | Advertising dataset EDA and model building          |
| Housing Case Study | Multiple Linear Regression and statistical analysis |

### Dataset

- `advertising_data.csv`

---

## Day 06 – Data Preprocessing & Feature Transformation

### Topics Covered

**1. Data Type Handling**

- Understanding data types using `df.info()`.
- Matching column data types with the data dictionary.
- Converting object columns into appropriate numerical types.
- Using `astype()` and `replace()`.

**2. Missing Value Handling**

- Detecting missing values using `isnull().sum()`.
- Calculating the percentage of missing values.
- Removing missing observations using `dropna()`.
- Mean imputation using `fillna()`.
- Understanding when to drop or impute missing values.

**3. Outlier Detection and Treatment**

- Understanding the Interquartile Range (IQR).
- Calculating Q1, Q3, and IQR.
- Identifying lower and upper bounds.
- Visualizing outliers using boxplots.
- Removing outliers.
- Replacing outliers with median values.

**4. Categorical Encoding**

- Converting categorical values into numerical representations.
- Encoding using `map()`.
- Encoding using `apply()`.
- One-Hot Encoding using `pd.get_dummies()`.

**5. Feature Scaling**

- Understanding the importance of data normalization.
- Min-Max Scaling.
- Standard Scaling.
- Using `MinMaxScaler`.
- Using `StandardScaler`.

**6. Feature Engineering**

- Deriving new features from existing columns.
- Converting columns into datetime format.
- Calculating experience from date-of-joining information.

**7. Additional Preprocessing Concepts**

- Removing duplicate records using `drop_duplicates()`.
- Understanding class distribution and class balancing.
- Introduction to dimensionality reduction.
- Understanding Principal Component Analysis (PCA).
- Correlation heatmaps.
- Pair plot visualization.

### Practical Implementation

| File                       | Description                                                                                                                                    |
| -------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| `data_preprocessing.ipynb` | Hands-on implementation of data cleaning, missing value treatment, outlier handling, categorical encoding, scaling, feature derivation and EDA |

### Libraries Used

- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

---

## Machine Learning – Classification & Ensemble Learning

This section focuses on classification models, decision tree optimization, and ensemble learning techniques using Scikit-learn.

### 1. Decision Tree Classification

**Dataset:** Breast Cancer Wisconsin Dataset

Topics and implementations:

- Loading and exploring the Breast Cancer dataset.
- Understanding features and target variables.
- Train-test splitting with stratification.
- Building a Decision Tree Classifier.
- Model training and prediction.
- Evaluating accuracy.
- Classification report and confusion matrix.
- Understanding tree depth and number of leaves.
- Hyperparameter tuning using GridSearchCV.
- Cross-validation with 5 folds.
- Comparing default and optimized decision tree models.
- Visualizing the optimized decision tree.

**Notebook:** `Lab01-DecisionTree-GridSearchCV.ipynb`

### 2. Voting Classifier

Implemented ensemble classification using multiple individual models.

Models used:

- Logistic Regression
- Random Forest Classifier
- Support Vector Machine (SVM)

Topics covered:

- Understanding ensemble voting.
- Hard Voting.
- Soft Voting.
- Comparing individual classifier performance with ensemble performance.
- Evaluating accuracy using `accuracy_score()`.

**Notebook:** `Lab02-VotingEnsemble.ipynb`

### 3. Bagging – Bootstrap Aggregating

Implemented Bagging Classification using Decision Trees.

Topics covered:

- Understanding Bootstrap Aggregating.
- Creating synthetic classification data using `make_moons()`.
- Using Decision Tree as the base estimator.
- Training multiple estimators.
- Bootstrap sampling.
- Understanding Out-of-Bag (OOB) evaluation.
- Evaluating test accuracy and OOB score.

**Notebook:** `Lab02-BaggingEnsemble.ipynb`

### 4. Boosting – AdaBoost

Implemented Adaptive Boosting for classification.

Topics covered:

- Understanding Boosting.
- Understanding weak learners.
- Using Decision Stumps as base estimators.
- Implementing `AdaBoostClassifier`.
- Exploring the number of estimators.
- Understanding learning rate.
- Evaluating classification accuracy.

**Notebook:** `Lab02-boosting.ipynb`

### 5. XGBoost

Initial setup and exploration of the XGBoost library.

Topics covered:

- Installing XGBoost.
- Importing the XGBoost library.
- Preparing the environment for gradient boosting experiments.

**Notebook:** `Lab03-XGBoost.ipynb`

_Model training, prediction, and evaluation with XGBoost are planned for a subsequent implementation._

### Libraries Used

- Scikit-learn
- XGBoost
- NumPy
- Pandas
- Matplotlib

---

## 🛠️ Technologies & Tools

| Category             | Technologies          |
| -------------------- | --------------------- |
| Programming          | Python                |
| Data Manipulation    | NumPy, Pandas         |
| Visualization        | Matplotlib, Seaborn   |
| Machine Learning     | Scikit-learn, XGBoost |
| Statistical Modeling | Statsmodels           |
| Notebook Environment | Jupyter Notebook      |
| Version Control      | Git, GitHub           |

---

## 📂 Repository Structure

```text
Machine-Learning-Journey/
│
├── README.md
│
├── Day-01/
│   ├── Day1.txt
│   ├── sample_question_1.ipynb
│   ├── sample_question_2.ipynb
│   ├── Task3.ipynb
│   ├── Task4.ipynb
│   ├── Task5.ipynb
│   └── Task6.ipynb
│
├── Day-04/
│   ├── Day4.txt
│   ├── Demo_day4.ipynb
│   └── Demo2_Day4.ipynb
│
├── Day-05/
│   ├── Day5.txt
│   ├── Lab-01.ipynb
│   ├── Lab-02.ipynb
│   ├── Lab-03.ipynb
│   ├── Lab-04.ipynb
│   └── Multiple-Linear-Regression-Housing-Case-Study.ipynb
│
├── Day06/
│   ├── data_preprocessing.ipynb
│   ├── Day6.txt
│   ├── LAB73.csv
│   ├── LAB74.csv
│   └── LAB75.csv
│
└── scikit-learn/
    ├── Lab01-DecisionTree-GridSearchCV.ipynb
    ├── Lab02-VotingEnsemble.ipynb
    ├── Lab02-BaggingEnsemble.ipynb
    ├── Lab02-boosting.ipynb
    └── Lab03-XGBoost.ipynb
```

_The structure above reflects the intended organization. Keep notebook and dataset names synchronized with the actual files in the repository._

---

## 📈 Learning Progress

- [x] Day 01 – Python Fundamentals & Data Processing
- [x] Day 04 – Pandas, EDA & Linear Regression
- [x] Day 05 – Multiple & Polynomial Regression, Regularization
- [x] Day 06 – Data Preprocessing & Feature Transformation
- [x] Decision Tree Classification and Hyperparameter Tuning
- [x] Ensemble Learning – Voting, Bagging and AdaBoost
- [ ] XGBoost Model Training and Evaluation
- [ ] Statistics and Probability
- [ ] Advanced Feature Engineering
- [ ] Unsupervised Learning
- [ ] Model Optimization
- [ ] Machine Learning Deployment
- [ ] Deep Learning
- [ ] Generative AI
- [ ] End-to-End Machine Learning Projects

---

## 💡 Learning Philosophy

My learning approach focuses on:

1. Understanding concepts and their underlying mathematics.
2. Implementing algorithms through practical coding.
3. Exploring different approaches to solving problems.
4. Analyzing model performance and evaluation metrics.
5. Identifying errors, debugging, and improving implementations.
6. Documenting progress through meaningful GitHub commits.

---

## 👨‍💻 About This Repository

This repository represents my continuous learning and practical development in Machine Learning and Artificial Intelligence.

It serves as a record of my technical growth, experiments, implementations, and projects.

**Learning consistently. Building practically. Growing towards Machine Learning Engineering.**

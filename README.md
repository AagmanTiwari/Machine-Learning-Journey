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
- Implement Machine Learning algorithms using Python libraries.
- Understand model training, evaluation, and optimization.
- Explore supervised and unsupervised learning techniques.
- Explore Deep Learning and Generative AI.
- Develop end-to-end Machine Learning projects.

---

## 📚 Learning Roadmap

| Domain                   | Topics                                                     |
| ------------------------ | ---------------------------------------------------------- |
| Python Programming       | Core Python, Data Structures, Functions, Modules           |
| Mathematics & Statistics | Linear Algebra, Probability, Statistics                    |
| Data Analysis            | NumPy, Pandas, Data Cleaning, EDA                          |
| Data Preprocessing       | Missing Values, Outliers, Encoding, Scaling                |
| Feature Engineering      | Feature Selection, Transformation, Correlation             |
| Regression               | Simple, Multiple, Polynomial Regression                    |
| Regularization           | Ridge, Lasso, Elastic Net                                  |
| Model Evaluation         | MAE, MSE, RMSE, R² Score                                   |
| Classification           | Logistic Regression, KNN, Decision Trees, QDA, LDA         |
| Ensemble Learning        | Voting, Bagging, Boosting, XGBoost                         |
| Unsupervised Learning    | K-Means, Hierarchical Clustering, Dimensionality Reduction |
| Association Rule Mining  | Apriori, Frequent Itemsets, Association Rules              |
| Advanced ML              | Model Optimization, Feature Engineering                    |
| Deep Learning            | ANN, CNN, RNN, LSTM, GRU, YOLO                             |
| Generative AI            | LLMs, Prompt Engineering, RAG, MCP, AI Agents              |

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
- Solving problems using loops, list comprehension, and `map()`.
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

| Notebook                                              | Implementation                                      |
| ----------------------------------------------------- | --------------------------------------------------- |
| `Lab-01.ipynb`                                        | Variance Inflation Factor (VIF)                     |
| `Lab-02.ipynb`                                        | Regression data visualization                       |
| `Lab-03.ipynb`                                        | Linear Regression, Ridge, Lasso and Elastic Net     |
| `Lab-04.ipynb`                                        | Advertising dataset EDA and model building          |
| `Multiple-Linear-Regression-Housing-Case-Study.ipynb` | Multiple Linear Regression and statistical analysis |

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

**3. Outlier Detection and Treatment**

- Understanding the Interquartile Range (IQR).
- Calculating Q1, Q3, and IQR.
- Identifying lower and upper bounds.
- Visualizing outliers using boxplots.
- Removing outliers.
- Replacing outliers with median values.

**4. Categorical Encoding**

- Encoding using `map()`.
- Encoding using `apply()`.
- One-Hot Encoding using `pd.get_dummies()`.

**5. Feature Scaling**

- Min-Max Scaling.
- Standard Scaling.
- Using `MinMaxScaler`.
- Using `StandardScaler`.

**6. Feature Engineering**

- Deriving new features from existing columns.
- Converting columns into datetime format.
- Calculating experience from date-of-joining information.

**7. Additional Preprocessing Concepts**

- Removing duplicate records.
- Understanding class distribution and class balancing.
- Introduction to Principal Component Analysis (PCA).
- Correlation heatmaps.
- Pair plot visualization.

### Practical Implementation

- `data_preprocessing.ipynb`

### Supporting Files

- `Day6.txt`
- `LAB73.csv`
- `LAB74.csv`
- `LAB75.csv`

### Libraries Used

- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

---

# Machine Learning – Classification & Ensemble Learning

## Day 08 – Decision Trees, Ensemble Learning & XGBoost

This section focuses on classification algorithms, decision tree optimization, ensemble techniques, and gradient boosting models.

### 1. Decision Tree Classification

**Dataset:** Breast Cancer Wisconsin Dataset

**Topics Covered**

- Loading and exploring the dataset.
- Feature and target selection.
- Train-test splitting with stratification.
- Building a Decision Tree Classifier.
- Model training and prediction.
- Evaluating accuracy.
- Classification report and confusion matrix.
- Understanding tree depth and number of leaves.
- Hyperparameter tuning using GridSearchCV.
- Cross-validation using 5 folds.
- Comparing default and optimized models.
- Visualizing the optimized decision tree.

**Notebook:** `Lab01-DecisionTree-GridSearchCV.ipynb`

### 2. Voting Classifier

Implemented ensemble classification by combining multiple individual classifiers.

**Models Used**

- Logistic Regression
- Random Forest Classifier
- Support Vector Machine (SVM)

**Topics Covered**

- Understanding ensemble learning.
- Hard Voting.
- Soft Voting.
- Combining predictions from multiple classifiers.
- Comparing individual model performance with ensemble performance.
- Evaluating classification accuracy.

**Observed Results**

- Hard Voting Accuracy: 86.4%
- Soft Voting Accuracy: 87.2%

**Notebook:** `Lab02-VotingEnsemble.ipynb`

### 3. Bagging – Bootstrap Aggregating

Implemented Bagging Classification using Decision Trees.

**Topics Covered**

- Understanding Bootstrap Aggregating.
- Generating synthetic classification data using `make_moons()`.
- Using Decision Tree as a base estimator.
- Training multiple estimators.
- Bootstrap sampling.
- Understanding Out-of-Bag (OOB) evaluation.
- Evaluating test accuracy and OOB score.

**Notebook:** `Lab02-BaggingEnsemble.ipynb`

### 4. Boosting – AdaBoost

Implemented Adaptive Boosting for classification.

**Topics Covered**

- Understanding Boosting.
- Understanding weak learners.
- Using Decision Stumps as base estimators.
- Implementing `AdaBoostClassifier`.
- Exploring the number of estimators.
- Understanding learning rate.
- Evaluating classification accuracy.

**Notebook:** `Lab02-boosting.ipynb`

### 5. XGBoost Regression

Implemented Extreme Gradient Boosting for a regression problem.

**Dataset:** Diabetes Dataset from Scikit-learn.

**Topics Covered**

- Understanding XGBoost Regression.
- Loading the Diabetes dataset.
- Feature and target separation.
- Train-test splitting.
- Building an `XGBRegressor`.
- Understanding `n_estimators`, `learning_rate`, and `max_depth`.
- Model training and prediction.
- Evaluating regression performance.

**Evaluation Metrics**

- Mean Squared Error (MSE).
- Root Mean Squared Error (RMSE).
- R² Score.

**Observed Results**

- MSE: 3089.28
- RMSE: 55.58
- R² Score: 0.417

**Notebook:** `Lab03-XGBoost.ipynb`

### 6. XGBoost Classification

Implemented Extreme Gradient Boosting for a classification problem.

**Dataset:** Breast Cancer Wisconsin Dataset.

**Topics Covered**

- Loading the Breast Cancer dataset.
- Feature and target separation.
- Stratified train-test splitting.
- Building an `XGBClassifier`.
- Understanding model hyperparameters.
- Model training and prediction.
- Evaluating classification performance.
- Classification report.

**Evaluation Metrics**

- Accuracy.
- Precision.
- Recall.
- F1-score.

**Observed Accuracy:** 94.74%

**Notebook:** `Lab03-XGBoostClassifier.ipynb`

### Day 08 Files

- `Lab01-DecisionTree-GridSearchCV.ipynb`
- `Lab02-VotingEnsemble.ipynb`
- `Lab02-BaggingEnsemble.ipynb`
- `Lab02-boosting.ipynb`
- `Lab03-XGBoost.ipynb`
- `Lab03-XGBoostClassifier.ipynb`

---

## Day 09 – KNN, LDA, QDA, Clustering & PCA

This section focuses on distance-based classification, discriminant analysis, unsupervised learning, and dimensionality reduction techniques.

### 1. K-Nearest Neighbors (KNN)

**Dataset:** Breast Cancer Wisconsin Dataset

**Topics Covered**

- Understanding the K-Nearest Neighbors algorithm.
- Feature and target selection.
- Removing unnecessary ID and unnamed columns.
- Train-test splitting.
- Feature scaling using `StandardScaler`.
- Training a KNN Classifier.
- Understanding the role of K.
- Comparing error rates for different K values.
- Evaluating model performance.
- Confusion matrix and classification report.

**Observed Accuracy:** 95.61%

**Notebook:** `Lab01-KNNClassifier.ipynb`

### 2. Linear Discriminant Analysis (LDA)

**Dataset:** T-shirt Size Dataset

**Topics Covered**

- Understanding Linear Discriminant Analysis.
- Working with height and weight features.
- Preparing training and testing data.
- Training an LDA model.
- Making predictions.
- Evaluating classification performance.

**Notebook:** `Lab02-LDA.ipynb`

### 3. Quadratic Discriminant Analysis (QDA)

**Dataset:** Iris Dataset

**Topics Covered**

- Understanding Quadratic Discriminant Analysis.
- Exploratory Data Analysis.
- Pair plot visualization.
- Feature and target separation.
- Stratified train-test splitting.
- Training a QDA classifier.
- Confusion matrix and classification report.
- Predicting the class of a new flower.

**Observed Accuracy:** 100% on the notebook's test split.

**Notebook:** `Lab02-QDA.ipynb`

### 4. K-Means Clustering

**Dataset:** Bank Marketing Dataset

**Topics Covered**

- Understanding unsupervised learning.
- Preparing numerical features.
- Feature scaling using `StandardScaler`.
- Understanding K-Means clustering.
- Finding the optimal number of clusters using the Elbow Method.
- Applying K-Means with 3 clusters.
- Dimensionality reduction using PCA for visualization.
- Cluster analysis.
- Comparing cluster distribution with the original target distribution.
- Evaluating clustering using the Silhouette Score.

**Observed Silhouette Score:** 0.4411

**Notebook:** `Lab03-KMeansClustering.ipynb`

### 5. Hierarchical Clustering

**Dataset:** Bank Marketing Dataset

**Topics Covered**

- Understanding hierarchical clustering.
- Preparing and scaling numerical features.
- Sampling data for clustering.
- Understanding Ward linkage.
- Creating and interpreting a dendrogram.
- Applying Agglomerative Clustering.
- Visualizing clusters using PCA.
- Evaluating clustering using the Silhouette Score.

**Observed Silhouette Score:** 0.3602

**Notebook:** `Lab04-HierarchicalClustering&Dendogram.ipynb`

### 6. Principal Component Analysis (PCA) with Linear Regression

**Dataset:** `newhousing.csv`

**Topics Covered**

- Understanding dimensionality reduction using PCA.
- Loading and exploring the housing dataset.
- Exploratory Data Analysis using histograms and correlation heatmaps.
- Separating independent features (X) and target variable (y).
- Train-test splitting.
- Feature scaling using `StandardScaler`.
- Applying PCA with 95% explained variance retention.
- Reducing 15 original features to 12 principal components.
- Building a Linear Regression model using PCA-transformed features.
- Making predictions and evaluating model performance.
- Comparing Linear Regression with and without PCA.

**Evaluation Metrics**

- Mean Absolute Error (MAE).
- Mean Squared Error (MSE).
- Root Mean Squared Error (RMSE).
- R² Score.

**Observed Results**

- PCA model R² Score: 0.6784
- Model without PCA R² Score: 0.6815
- Original Features: 15
- PCA Components: 12
- Explained Variance Retention: 95%

**Conclusion:** PCA reduced the feature dimensionality from 15 to 12 components while retaining 95% of the variance. However, the Linear Regression model without PCA achieved a slightly higher R² score in this experiment.

**Notebook:** `Lab05-PCA.ipynb`

### Day 09 Files

- `Lab01-KNNClassifier.ipynb`
- `Lab02-LDA.ipynb`
- `Lab02-QDA.ipynb`
- `Lab03-KMeansClustering.ipynb`
- `Lab04-HierarchicalClustering&Dendogram.ipynb`
- `Lab05-PCA.ipynb`

### Datasets

- `KNNAlgorithmDataset.csv`
- `LDA.csv`
- `iris.csv`
- `bankmarketing.csv`
- `newhousing.csv`

**Note:** The reported scores are results from the specific notebook experiments and test splits. They should not be interpreted as guaranteed performance on unseen datasets.

---

## Day 10 – Customer Segmentation & Association Rule Mining

This section focuses on customer segmentation and discovering purchasing patterns from transactional data using association rule mining.

### 1. RFM Analysis Using K-Means

**Dataset:** `Online+Retail(1).csv`

**Topics Covered**

- Understanding customer segmentation.
- Introduction to RFM analysis.
- Recency: measuring how recently a customer made a purchase.
- Frequency: measuring how frequently a customer makes purchases.
- Monetary: measuring how much a customer spends.
- Preparing customer-level RFM features.
- Applying K-Means clustering.
- Exploring customer segments.

**Notebook:** `Lab01-RFMAnalysisUsing-K-Means.ipynb`

### 2. Apriori Algorithm – Basic Implementation

**Data:** Sample transaction dataset created within the notebook.

**Topics Covered**

- Understanding the Market Basket Analysis problem.
- Preparing transaction data.
- Transaction encoding using `TransactionEncoder`.
- Generating frequent itemsets using the Apriori algorithm.
- Understanding minimum support.
- Generating association rules.
- Understanding support, confidence, and lift.
- Sorting association rules by lift.
- Visualizing association rules using a scatter plot.

**Notebook:** `Lab03-Apriori&AssociationRule Mining.ipynb`

### 3. Apriori – Bakery Transaction Analysis

**Dataset:** `Bakery.csv`

**Topics Covered**

- Loading and exploring transaction data using Pandas.
- Inspecting dataset shape, columns, data types, and missing values.
- Identifying unique transactions and items.
- Grouping items by transaction.
- Removing duplicate items within transactions.
- Transaction encoding using `TransactionEncoder`.
- Calculating individual item support.
- Generating frequent itemsets using Apriori.
- Sorting frequent itemsets by support.
- Generating association rules using confidence.
- Understanding support, confidence, and lift.
- Filtering strong association rules using confidence and lift thresholds.
- Visualizing frequent itemsets.
- Visualizing association rules based on lift.

**Notebook:** `Lab04-Apriori&Association.ipynb`

### Day 10 Files

- `Lab01-RFMAnalysisUsing-K-Means.ipynb`
- `Lab03-Apriori&AssociationRule Mining.ipynb`
- `Lab04-Apriori&Association.ipynb`
- `Online+Retail(1).csv`
- `Bakery.csv`
- `HousingData(1).csv`

**Note:** Day 10 is currently in progress. Additional practical notebooks and topics will be documented as they are added.

---

## 🛠️ Technologies & Tools

| Category                 | Technologies                     |
| ------------------------ | -------------------------------- |
| Programming              | Python                           |
| Data Manipulation        | NumPy, Pandas                    |
| Visualization            | Matplotlib, Seaborn              |
| Machine Learning         | Scikit-learn, XGBoost            |
| Statistical Modeling     | Statsmodels                      |
| Clustering               | K-Means, Hierarchical Clustering |
| Dimensionality Reduction | PCA                              |
| Association Rule Mining  | Apriori, mlxtend                 |
| Notebook Environment     | Jupyter Notebook                 |
| Version Control          | Git, GitHub                      |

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
├── Day08/
│   ├── Lab01-DecisionTree-GridSearchCV.ipynb
│   ├── Lab02-VotingEnsemble.ipynb
│   ├── Lab02-BaggingEnsemble.ipynb
│   ├── Lab02-boosting.ipynb
│   ├── Lab03-XGBoost.ipynb
│   └── Lab03-XGBoostClassifier.ipynb
│
├── Day09/
│   ├── Lab01-KNNClassifier.ipynb
│   ├── Lab02-LDA.ipynb
│   ├── Lab02-QDA.ipynb
│   ├── Lab03-KMeansClustering.ipynb
│   ├── Lab04-HierarchicalClustering&Dendogram.ipynb
│   ├── Lab05-PCA.ipynb
│   ├── KNNAlgorithmDataset.csv
│   ├── LDA.csv
│   ├── iris.csv
│   ├── bankmarketing.csv
│   └── newhousing.csv
│
└── Day10/
    ├── Lab01-RFMAnalysisUsing-K-Means.ipynb
    ├── Lab03-Apriori&AssociationRule Mining.ipynb
    ├── Lab04-Apriori&Association.ipynb
    ├── Online+Retail(1).csv
    ├── Bakery.csv
    └── HousingData(1).csv
```

---

## 📈 Learning Progress

- [x] Day 01 – Python Fundamentals & Data Processing
- [x] Day 04 – Pandas, EDA & Linear Regression
- [x] Day 05 – Multiple & Polynomial Regression, Regularization
- [x] Day 06 – Data Preprocessing & Feature Transformation
- [x] Day 08 – Decision Trees, Ensemble Learning & XGBoost
- [x] Day 09 – KNN, LDA, QDA, Clustering & PCA
- [ ] Day 10 – Customer Segmentation & Association Rule Mining (In Progress)
- [ ] Advanced Feature Engineering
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

## 👨‍💻 About Me

**Aagman Tiwari**

Computer Science Student | Aspiring Machine Learning Engineer

I am a Computer Science student specializing in Data Science, with a strong interest in Machine Learning, Artificial Intelligence, and Data Engineering.

I enjoy learning new technologies, solving programming problems, and implementing concepts through practical projects. I am continuously working on strengthening my Python, Data Science, and Machine Learning skills.

**Technical Interests**

- Python Programming
- Data Science and Analytics
- Machine Learning
- Artificial Intelligence
- Data Engineering

**Connect with me**

- **GitHub:** [AagmanTiwari](https://github.com/AagmanTiwari)
- **Machine Learning Journey:** [View Repository](https://github.com/AagmanTiwari/Machine-Learning-Journey)

---

**Learning consistently. Building practically. Growing towards Machine Learning Engineering.**

# Machine Learning Journey 🚀

A hands-on journey towards becoming a Machine Learning Engineer.

This repository documents my learning journey through Python, Statistics, Data Analysis, Machine Learning, Deep Learning, Computer Vision, and Generative AI.

The primary focus is on understanding concepts, implementing algorithms through practical coding, experimenting with different approaches, evaluating model performance, and building real-world applications.

---

## 🎯 Learning Objectives

- Build strong Python programming and problem-solving skills.
- Understand Mathematics, Statistics, and Probability for Machine Learning.
- Perform data cleaning, preprocessing, and Exploratory Data Analysis.
- Understand Feature Engineering and Feature Selection.
- Implement Machine Learning algorithms using Python.
- Understand model training, evaluation, and optimization.
- Explore supervised and unsupervised learning techniques.
- Learn ensemble learning and dimensionality reduction.
- Understand similarity measures and time-series analysis.
- Implement neural networks using NumPy, TensorFlow/Keras, and PyTorch.
- Explore image processing and computer vision.
- Understand Generative AI, NLP, Transformers, and LLMs.
- Learn LLM API integration and document summarization.
- Explore Retrieval-Augmented Generation and vector databases.
- Develop end-to-end Machine Learning and Generative AI projects.

---

## 📚 Learning Roadmap

| Domain | Topics |
|---|---|
| Python Programming | Core Python, Data Structures, Functions, Modules |
| Mathematics & Statistics | Linear Algebra, Probability, Statistics |
| Data Analysis | NumPy, Pandas, Data Cleaning, EDA |
| Data Preprocessing | Missing Values, Outliers, Encoding, Scaling |
| Feature Engineering | Feature Selection, Transformation, Correlation |
| Regression | Simple, Multiple, Polynomial Regression |
| Regularization | Ridge, Lasso, Elastic Net |
| Classification | KNN, Decision Trees, LDA, QDA |
| Ensemble Learning | Voting, Bagging, Boosting, XGBoost |
| Unsupervised Learning | K-Means, Hierarchical Clustering, PCA |
| Association Rule Mining | Apriori, Support, Confidence, Lift |
| Similarity Measures | Cosine Similarity |
| Time Series Analysis | Trend, Seasonality, Decomposition, Moving Average |
| Deep Learning | Perceptron, ANN, MLP, CNN, Backpropagation |
| Computer Vision | Image Processing, Grayscale Conversion |
| Generative AI | GANs, VAEs, Diffusion Models, LLMs |
| NLP | Tokenization, TF-IDF, Word2Vec, BERT |
| Transformers | Attention, Self-Attention, Multi-Head Attention |
| LLM Engineering | Fine-Tuning, LoRA, QLoRA, RAG |
| LLM Integration | REST APIs, Ollama, OpenRouter |
| Document AI | PDF Extraction, Summarization |
| Vector Search | Embeddings, Vector Databases, Semantic Search |
| Responsible AI | Hallucinations, Bias, Safety, Evaluation |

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
- Data cleaning and preprocessing.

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

| Notebook | Implementation |
|---|---|
| `Lab-01.ipynb` | Variance Inflation Factor (VIF) |
| `Lab-02.ipynb` | Regression data visualization |
| `Lab-03.ipynb` | Linear Regression, Ridge, Lasso and Elastic Net |
| `Lab-04.ipynb` | Advertising dataset EDA and model building |
| `Multiple-Linear-Regression-Housing-Case-Study.ipynb` | Multiple Linear Regression and statistical analysis |

---

## Day 06 – Data Preprocessing & Feature Transformation

### Topics Covered

**1. Data Type Handling**

- Understanding data types using `df.info()`.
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

---

# Machine Learning – Classification & Ensemble Learning

## Day 08 – Decision Trees, Ensemble Learning & XGBoost

### 1. Decision Tree Classification

**Dataset:** Breast Cancer Wisconsin Dataset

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

**Models Used**

- Logistic Regression.
- Random Forest Classifier.
- Support Vector Machine (SVM).

**Topics Covered**

- Understanding ensemble learning.
- Hard Voting.
- Soft Voting.
- Combining predictions from multiple classifiers.
- Comparing individual model performance with ensemble performance.
- Evaluating classification accuracy.

**Observed Results**

- Hard Voting Accuracy: 86.4%.
- Soft Voting Accuracy: 87.2%.

**Notebook:** `Lab02-VotingEnsemble.ipynb`

### 3. Bagging – Bootstrap Aggregating

- Understanding Bootstrap Aggregating.
- Generating synthetic classification data using `make_moons()`.
- Using Decision Tree as a base estimator.
- Training multiple estimators.
- Bootstrap sampling.
- Understanding Out-of-Bag (OOB) evaluation.
- Evaluating test accuracy and OOB score.

**Notebook:** `Lab02-BaggingEnsemble.ipynb`

### 4. Boosting – AdaBoost

- Understanding Boosting.
- Understanding weak learners.
- Using Decision Stumps as base estimators.
- Implementing `AdaBoostClassifier`.
- Exploring the number of estimators.
- Understanding learning rate.
- Evaluating classification accuracy.

**Notebook:** `Lab02-boosting.ipynb`

### 5. XGBoost Regression

**Dataset:** Diabetes Dataset from Scikit-learn.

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

- MSE: 3089.28.
- RMSE: 55.58.
- R² Score: 0.417.

**Notebook:** `Lab03-XGBoost.ipynb`

### 6. XGBoost Classification

**Dataset:** Breast Cancer Wisconsin Dataset.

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

**Observed Accuracy:** 94.74%.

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

### 1. K-Nearest Neighbors (KNN)

**Dataset:** Breast Cancer Wisconsin Dataset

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

**Observed Accuracy:** 95.61%.

**Notebook:** `Lab01-KNNClassifier.ipynb`

### 2. Linear Discriminant Analysis (LDA)

**Dataset:** T-shirt Size Dataset

- Understanding Linear Discriminant Analysis.
- Working with height and weight features.
- Preparing training and testing data.
- Training an LDA model.
- Making predictions.
- Evaluating classification performance.

**Notebook:** `Lab02-LDA.ipynb`

### 3. Quadratic Discriminant Analysis (QDA)

**Dataset:** Iris Dataset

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

**Observed Silhouette Score:** 0.4411.

**Notebook:** `Lab03-KMeansClustering.ipynb`

### 5. Hierarchical Clustering

**Dataset:** Bank Marketing Dataset

- Understanding hierarchical clustering.
- Preparing and scaling numerical features.
- Sampling data for clustering.
- Understanding Ward linkage.
- Creating and interpreting a dendrogram.
- Applying Agglomerative Clustering.
- Visualizing clusters using PCA.
- Evaluating clustering using the Silhouette Score.

**Observed Silhouette Score:** 0.3602.

**Notebook:** `Lab04-HierarchicalClustering&Dendogram.ipynb`

### 6. Principal Component Analysis (PCA) with Linear Regression

**Dataset:** `newhousing.csv`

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

- PCA model R² Score: 0.6784.
- Model without PCA R² Score: 0.6815.
- Original Features: 15.
- PCA Components: 12.
- Explained Variance Retention: 95%.

**Notebook:** `Lab05-PCA.ipynb`

### Day 09 Files

- `Lab01-KNNClassifier.ipynb`
- `Lab02-LDA.ipynb`
- `Lab02-QDA.ipynb`
- `Lab03-KMeansClustering.ipynb`
- `Lab04-HierarchicalClustering&Dendogram.ipynb`
- `Lab05-PCA.ipynb`

---

## Day 10 – RFM Analysis, Clustering & Association Rule Mining

### 1. RFM Analysis Using K-Means

**Dataset:** `Online+Retail(1).csv`

- Loading and exploring retail transaction data.
- Understanding Recency, Frequency, and Monetary (RFM) analysis.
- Preparing customer-level transaction data.
- Calculating Recency, Frequency, and Monetary values.
- Preparing RFM features for clustering.
- Applying K-Means clustering.
- Understanding customer segmentation.
- Interpreting customer groups based on RFM characteristics.

**Notebook:** `Lab01-RFMAnalysisUsing-K-Means.ipynb`

### 2. Apriori Algorithm & Association Rule Mining

**Dataset:** Sample transaction data created in the notebook.

- Understanding Association Rule Mining.
- Understanding the Apriori algorithm.
- Preparing transaction data.
- Encoding transactions using `TransactionEncoder`.
- Generating frequent itemsets using Apriori.
- Applying a minimum support threshold.
- Generating association rules.
- Understanding Support, Confidence, and Lift.
- Sorting association rules by Lift.
- Visualizing Support versus Confidence.

**Notebook:** `Lab03-Apriori&AssociationRule Mining.ipynb`

### 3. Association Rule Mining on Bakery Dataset

**Dataset:** `Bakery.csv`

- Loading and exploring bakery transaction data.
- Checking dataset shape, columns, data types, and missing values.
- Identifying unique transactions and items.
- Grouping items by transaction.
- Removing duplicate items within transactions.
- Encoding transaction data using `TransactionEncoder`.
- Calculating individual item support.
- Generating frequent itemsets using Apriori.
- Generating association rules using confidence thresholds.
- Extracting antecedents and consequents.
- Analyzing Support, Confidence, and Lift.
- Filtering strong association rules.
- Visualizing frequent itemsets and association rules.

**Strong Rule Filtering**

- Confidence >= 0.5.
- Lift > 1.

**Notebook:** `Lab04-Apriori&Association.ipynb`

### Day 10 Files

- `Lab01-RFMAnalysisUsing-K-Means.ipynb`
- `Lab03-Apriori&AssociationRule Mining.ipynb`
- `Lab04-Apriori&Association.ipynb`
- `Online+Retail(1).csv`
- `Bakery.csv`
- `HousingData(1).csv`

---

## Day 11 – Cosine Similarity & Time Series Analysis

### 1. Cosine Similarity

- Understanding vector similarity.
- Understanding the angle between two vectors.
- Calculating the dot product.
- Calculating vector magnitudes.
- Implementing Cosine Similarity using a user-defined Python function.
- Handling zero-magnitude vectors.
- Understanding similarity scores.

**Formula**

\[
\text{Cosine Similarity}(A,B)=
\frac{A\cdot B}{||A||\times||B||}
\]

**Notebook:** `Lab01-CosineSimilarity.ipynb`

### 2. Time Series Analysis

**Dataset:** `dataTimeSeries.csv`

- Understanding time-series data.
- Reading time-series data using Pandas.
- Converting date columns into datetime format.
- Converting temperature columns into numeric values.
- Handling invalid values using `errors="coerce"`.
- Setting dates as the DataFrame index.
- Detecting missing values.
- Handling missing observations using linear interpolation.
- Visualizing time-series data using Matplotlib.
- Seasonal decomposition using an additive model.
- Understanding trend, seasonal, and residual components.
- Calculating rolling averages.
- Identifying linear trends using Linear Regression.
- Evaluating trend estimation using the R² score.

**Notebook:** `Lab02-TimeSeriesAnalysis.ipynb`

### 3. Moving Average

- Understanding the Moving Average technique.
- Smoothing fluctuations in time-series observations.
- Implementing Moving Average manually using nested loops.
- Calculating averages for consecutive observations.
- Comparing different window sizes.
- Experimenting with window sizes of 3, 5, and 7.
- Understanding how window size affects smoothing.

**Notebook:** `Lab03-MovingAverage.ipynb`

### Day 11 Files

- `Lab01-CosineSimilarity.ipynb`
- `Lab02-TimeSeriesAnalysis.ipynb`
- `Lab03-MovingAverage.ipynb`
- `dataTimeSeries.csv`

---

# Deep Learning & Computer Vision

## Day 12 – Perceptron, Multi-Layer Perceptron & Image Processing

### 1. Single-Layer Perceptron (SLP) Using NumPy

**Dataset:** AND Logic Gate

- Understanding the Perceptron model.
- Understanding input features, weights, and bias.
- Initializing weights and bias.
- Calculating the weighted sum using the dot product.
- Understanding the step activation function.
- Calculating prediction errors.
- Updating weights and bias using the Perceptron learning rule.
- Understanding learning rate and epochs.
- Training the Perceptron model.
- Checking predictions after training.
- Understanding the limitations of a Single-Layer Perceptron.

**Notebook:** `Lab01-SLP.ipynb`

### 2. Multi-Layer Perceptron (MLP) Using NumPy

**Dataset:** XOR Logic Gate

- Understanding Artificial Neural Networks.
- Understanding input, hidden, and output layers.
- Understanding weights and biases in multiple layers.
- Implementing a hidden layer.
- Implementing an output layer.
- Understanding forward propagation.
- Matrix multiplication using NumPy.
- Applying activation functions.
- Generating predictions through multiple neural network layers.
- Understanding how hidden layers help model non-linear relationships.

**Notebook:** `Lab02-MLP.ipynb`

### 3. Multi-Layer Perceptron Using TensorFlow/Keras

**Dataset:** XOR Logic Gate

- Introduction to TensorFlow.
- Understanding Keras as a high-level Deep Learning API.
- Creating neural networks using `Sequential`.
- Defining layers using `Dense`.
- Specifying input dimensions using `Input`.
- Understanding ReLU activation.
- Understanding Sigmoid activation.
- Compiling a neural network model.
- Understanding the Adam optimizer.
- Understanding Binary Cross-Entropy loss.
- Training the neural network using `model.fit()`.
- Inspecting model architecture using `model.summary()`.
- Monitoring training loss.
- Generating predictions using `model.predict()`.
- Converting predicted probabilities into binary classes.
- Evaluating model performance using `model.evaluate()`.

**Model Architecture**

- Input Layer: 2 features.
- Hidden Layer: 8 neurons with ReLU activation.
- Output Layer: 1 neuron with Sigmoid activation.

**Notebook:** `Lab03-MLP-Tenserflow.ipynb`

### 4. Color Image to Grayscale Image Conversion

- Introduction to image processing.
- Reading images using OpenCV.
- Understanding image dimensions.
- Understanding image channels.
- Working with BGR and RGB color formats.
- Converting color images into grayscale.
- Understanding `cv2.cvtColor()`.
- Using `cv2.COLOR_BGR2GRAY`.
- Displaying images using Matplotlib.
- Saving processed images using `cv2.imwrite()`.

**Notebook:** `Lab04-ImageToGreyscaleImage.ipynb`

### Day 12 Files

- `Lab01-SLP.ipynb`
- `Lab02-MLP.ipynb`
- `Lab03-MLP-Tenserflow.ipynb`
- `Lab04-ImageToGreyscaleImage.ipynb`

---

## Day 13 – Convolutional Neural Network (CNN) Using PyTorch

This day focuses on implementing a Convolutional Neural Network using PyTorch for handwritten digit classification.

### 1. MNIST Handwritten Digit Classification Using CNN

**Dataset:** MNIST Handwritten Digits Dataset

**Objective:** Build a CNN that recognizes handwritten digits from 0 to 9.

### Topics Covered

**PyTorch Fundamentals**

- Introduction to PyTorch.
- Importing PyTorch and Torchvision.
- Understanding tensors.
- Selecting the computation device.
- Using CPU, CUDA GPU, and Apple MPS when available.

**Dataset Loading and Preprocessing**

- Loading MNIST using `torchvision.datasets.MNIST`.
- Downloading training and testing datasets.
- Converting images into tensors using `transforms.ToTensor()`.
- Understanding image dimensions and labels.
- Creating batches using `DataLoader`.
- Shuffling training data.
- Visualizing sample handwritten digit images.

**CNN Architecture**

- Understanding Convolutional Neural Networks.
- Understanding input and output channels.
- Implementing convolutional layers using `nn.Conv2d`.
- Applying ReLU activation.
- Reducing spatial dimensions using `nn.MaxPool2d`.
- Flattening feature maps using `torch.flatten()`.
- Implementing fully connected layers using `nn.Linear`.
- Applying Dropout using `nn.Dropout`.
- Understanding the output layer for 10-class classification.

**Model Architecture**

| Layer | Configuration |
|---|---|
| Input | 1 × 28 × 28 grayscale image |
| Convolution 1 | 1 input channel, 32 output channels, kernel size 3 |
| ReLU | Activation function |
| Max Pooling 1 | Kernel size 2, stride 2 |
| Convolution 2 | 32 input channels, 64 output channels, kernel size 3 |
| ReLU | Activation function |
| Max Pooling 2 | Kernel size 2, stride 2 |
| Flatten | 64 × 5 × 5 features |
| Fully Connected 1 | 1600 → 128 neurons |
| Dropout | Dropout probability 0.5 |
| Output Layer | 128 → 10 classes |

**Model Training**

- Defining a custom CNN class using `nn.Module`.
- Initializing model parameters.
- Understanding forward propagation.
- Defining the loss function using `nn.CrossEntropyLoss`.
- Optimizing model parameters using Adam.
- Understanding learning rate.
- Performing forward propagation.
- Calculating training loss.
- Performing backward propagation using `loss.backward()`.
- Updating weights using `optimizer.step()`.
- Resetting gradients using `optimizer.zero_grad()`.
- Training the model over multiple epochs.

**Model Evaluation**

- Switching to evaluation mode using `model.eval()`.
- Disabling gradient calculations using `torch.no_grad()`.
- Evaluating the model on the test dataset.
- Calculating test loss.
- Calculating test accuracy.
- Comparing predicted and actual labels.

**Visualization and Prediction**

- Plotting training loss.
- Plotting training accuracy.
- Predicting unseen handwritten digit images.
- Visualizing predicted and actual labels.

**Model Saving**

- Saving trained model parameters using `torch.save()`.
- Understanding the purpose of saving a model's `state_dict`.

### Practical Implementation

**Notebook:** `Lab01-pytorch.ipynb`

**Dataset:** MNIST

**Training Configuration**

- Batch Size: 64.
- Epochs: 5.
- Optimizer: Adam.
- Learning Rate: 0.001.
- Loss Function: Cross Entropy Loss.
- Number of Output Classes: 10.
- Dropout: 0.5.

### Libraries & Frameworks

- Python.
- PyTorch.
- Torchvision.
- NumPy.
- Matplotlib.

### Key Learning Outcomes

- Loaded and preprocessed the MNIST dataset using PyTorch.
- Understood tensor dimensions and batch processing.
- Built a CNN architecture using convolutional and pooling layers.
- Implemented forward and backward propagation.
- Trained a neural network using Adam optimization.
- Evaluated the model using unseen test data.
- Visualized training performance and digit predictions.
- Saved trained model parameters for future use.

---

## Day 14 – Generative AI Concepts & LLM Fundamentals

This day focuses on the foundations of Generative AI, Natural Language Processing, Transformer architecture, Large Language Models, and modern LLM application techniques.

### 1. Discriminative vs Generative Models

- Understanding discriminative modelling.
- Understanding generative modelling.
- Conditional probability: P(y|x).
- Understanding data distributions: P(x) and P(x,y).
- Difference between prediction and content generation.
- Real-world applications of both approaches.

**Applications**

- Spam classification.
- Fraud detection.
- Image classification.
- Text and image generation.
- Synthetic data generation.

### 2. Generative AI & Generative Modelling

- Introduction to Generative AI.
- Understanding generative modelling.
- Learning patterns and distributions from training data.
- Generating new content using prompts and conditioning.
- Introduction to generative model families:
  - Autoencoders.
  - Variational Autoencoders (VAE).
  - Generative Adversarial Networks (GAN).
  - Diffusion Models.
  - Transformer-based models.

**Applications**

- Text generation.
- Image generation.
- Audio and video generation.
- Code generation.
- Content creation.
- Synthetic data generation.

### 3. Natural Language Processing (NLP)

- Introduction to Natural Language Processing.
- Understanding how machines process human language.
- Evolution of NLP techniques.
- Bag of Words (BoW).
- TF-IDF.
- Co-occurrence Matrix.
- Word2Vec.
- Continuous Bag of Words (CBOW).
- Skip-gram.
- ELMo.
- Contextual word representations.
- Transformer-based NLP.

### 4. Text Preprocessing & Representation

**Text Preprocessing**

- Noise removal.
- Text normalization.
- Lowercasing.
- Tokenization.
- Vocabulary building.
- Text vectorization.

**Stemming and Lemmatization**

- Understanding stemming.
- Understanding lemmatization.
- Comparing stemming and lemmatization.

**Text Representation Techniques**

- One-Hot Encoding.
- Bag of Words.
- CountVectorizer.
- N-grams.
- TF-IDF.
- Word embeddings.
- Word2Vec.
- GloVe.

**TF-IDF Concepts**

- Term Frequency (TF).
- Inverse Document Frequency (IDF).
- Understanding document frequency.
- Importance of term weighting.

### 5. Transformer Architecture & Attention

- Introduction to Transformer architecture.
- Limitations of traditional sequence-processing approaches.
- Understanding self-attention.
- Understanding Query, Key, and Value (Q, K, V).
- Attention scores.
- Scaled Dot-Product Attention.
- Softmax in attention.
- Multi-Head Attention.
- Positional Encoding.
- Feed-Forward Neural Networks.
- Understanding relationships between tokens.
- Parallel processing during Transformer training.

**Attention Components**

- Query: What information is a token looking for?
- Key: What information does each token offer for matching?
- Value: What information is combined using attention weights?

### 6. BERT – Bidirectional Encoder Representations from Transformers

- Introduction to BERT.
- Understanding encoder-only Transformer architecture.
- Bidirectional contextual representations.
- Understanding contextual embeddings.
- Masked Language Modeling (MLM).
- Next Sentence Prediction (NSP).
- Understanding BERT's pretraining approach.
- Applications of BERT in NLP.

**Applications**

- Sentiment analysis.
- Text classification.
- Named Entity Recognition (NER).
- Question answering.
- Semantic understanding.

### 7. Large Language Models (LLMs)

- Introduction to Large Language Models.
- Understanding the relationship between Generative AI and LLMs.
- Transformer-based language models.
- Understanding tokens and tokenization.
- Understanding model parameters.
- Context windows.
- Next-token prediction.
- Autoregressive text generation.
- LLM capabilities and limitations.

**Applications**

- Chatbots.
- Question answering.
- Text summarization.
- Translation.
- Code generation.
- Content creation.

### 8. LLM Training, Fine-Tuning & Alignment

**Pretraining**

- Understanding the pretraining process.
- Learning general language patterns.
- Next-token prediction.
- Base language models.

**Supervised Fine-Tuning (SFT)**

- Instruction fine-tuning.
- Training using prompt-response pairs.
- Adapting pretrained models to follow instructions.

**Parameter-Efficient Fine-Tuning (PEFT)**

- Introduction to PEFT.
- Low-Rank Adaptation (LoRA).
- Quantized LoRA (QLoRA).
- Understanding efficient model adaptation.

**Model Alignment**

- Reinforcement Learning from Human Feedback (RLHF).
- Reward models.
- Direct Preference Optimization (DPO).
- Safety and alignment.
- Bias testing and monitoring.

### 9. Fine-Tuning vs Retrieval-Augmented Generation (RAG)

**Fine-Tuning**

- Understanding model adaptation.
- Updating model parameters.
- Task-specific training.
- Improving response style and behaviour.

**Retrieval-Augmented Generation**

- Introduction to RAG.
- Retrieving external information.
- Supplying retrieved context to an LLM.
- Grounding responses in external documents.
- Understanding document-based question answering.

**RAG Workflow**

1. Collect source documents.
2. Split documents into manageable chunks.
3. Generate embeddings.
4. Store embeddings and metadata.
5. Convert the user query into an embedding.
6. Retrieve relevant document chunks.
7. Supply retrieved context to the LLM.
8. Generate a context-grounded response.

### 10. Vector Databases & Semantic Search

- Understanding vectors and embeddings.
- Introduction to vector databases.
- Understanding semantic similarity.
- Similarity-based retrieval.
- Nearest-neighbour search.
- Document chunking.
- Embedding generation.
- Metadata storage.
- Vector indexing.
- Semantic search in RAG systems.

**Keyword Search vs Semantic Search**

- Keyword search relies on lexical matching.
- Semantic search retrieves information based on meaning.
- Understanding when to use each approach.
- Combining keyword search and semantic search.

### 11. LLM Limitations & Responsible AI

- Understanding hallucinations.
- Knowledge limitations and outdated information.
- Context window limitations.
- Computational requirements.
- Inconsistent responses.
- Reasoning limitations.
- Bias and stereotyping.
- Privacy and security considerations.
- Human validation and responsible AI practices.

**Risk Reduction Techniques**

- Grounding responses in trusted sources.
- Retrieval and source verification.
- Adversarial testing.
- Bias evaluation.
- Monitoring and auditing.
- Access control.
- Human review for high-impact decisions.

### 12. Encoder, Decoder & Transformer Variants

- Encoder-only architecture.
- Decoder-only architecture.
- Encoder-decoder architecture.
- Understanding bidirectional attention.
- Understanding causal attention.
- Understanding cross-attention.
- Autoregressive generation.
- Next-token prediction.
- Greedy decoding.
- Sampling.
- Temperature.
- Top-k and Top-p sampling.

**Architecture Examples**

| Architecture | Typical Applications |
|---|---|
| Encoder-only | Classification, sentiment analysis, NER |
| Decoder-only | Text generation, chatbots, code generation |
| Encoder-decoder | Translation, summarization, sequence-to-sequence tasks |

### 13. Generative AI Interview Preparation

Prepared interview-oriented explanations and comparisons for:

- Generative AI vs Discriminative AI.
- Machine Learning vs Deep Learning.
- Bag of Words vs TF-IDF.
- Stemming vs Lemmatization.
- Word2Vec vs BERT embeddings.
- BERT vs GPT-style models.
- Self-Attention vs Cross-Attention.
- Fine-Tuning vs RAG.
- Keyword Search vs Semantic Search.
- Vector databases and their role in RAG.
- LLM hallucinations.
- GPT-style autoregressive text generation.

### Study Material

**File:** `GenAI_Concepts_Interview_Study_Guide.pdf`

**Coverage:** Generative AI concepts, NLP, Transformers, attention mechanisms, LLMs, fine-tuning, RAG, vector databases, semantic search, and responsible AI.

### Key Learning Outcomes

- Understand the foundations of Generative AI.
- Explain NLP and text representation techniques.
- Understand Transformer architecture and attention mechanisms.
- Differentiate BERT, GPT-style models, and LLMs.
- Understand pretraining, fine-tuning, LoRA, QLoRA, RLHF, and DPO.
- Explain the RAG pipeline.
- Understand vector embeddings and semantic retrieval.
- Identify common LLM limitations and responsible AI practices.

### Day 14 Files

- `GenAI_Concepts_Interview_Study_Guide.pdf`

---

## Day 15 – Generative AI API Integration & PDF Summarization

This day focuses on connecting Python applications with Large Language Models using REST APIs, working with locally hosted models through Ollama, integrating cloud-based LLMs through OpenRouter, and building a PDF summarization workflow.

### 1. Connecting Python with a Local LLM Using Ollama

**Model:** Llama 3.2

**Topics Covered**

- Introduction to Ollama.
- Understanding locally hosted Large Language Models.
- Running LLMs on a local machine.
- Understanding REST APIs.
- Understanding HTTP requests and responses.
- Using Python's `requests` library.
- Sending POST requests to an LLM API endpoint.
- Understanding API URLs and endpoints.
- Creating request payloads using Python dictionaries.
- Passing model names and prompts.
- Understanding the `stream` parameter.
- Receiving responses in JSON format.
- Extracting generated text from API responses.
- Handling HTTP errors using `raise_for_status()`.

**Practical Workflow**

1. Import the `requests` library.
2. Define the local Ollama API endpoint.
3. Specify the Llama 3.2 model.
4. Prepare a prompt for the model.
5. Create the JSON request payload.
6. Send an HTTP POST request.
7. Receive the model response.
8. Parse the JSON response.
9. Extract and display the generated text.

**API Endpoint**

`http://localhost:11434/api/generate`

**Notebook:** `Lab01.ipynb`

### 2. PDF Summarization Using a Local LLM

**Libraries Used**

- `requests`
- `pypdf`

**Model:** Llama 3.2 through Ollama.

**Topics Covered**

- Understanding PDF text extraction.
- Reading PDF documents using `PdfReader`.
- Extracting text from individual PDF pages.
- Combining extracted text into a single string.
- Handling pages where text extraction returns no content.
- Limiting extracted text using character truncation.
- Creating prompts dynamically using f-strings.
- Sending document content to a locally hosted LLM.
- Generating concise summaries.
- Displaying the generated summary.
- Handling API errors.

**Practical Workflow**

1. Import `requests` and `PdfReader`.
2. Create a function to extract text from a PDF.
3. Accept the PDF filename from the user.
4. Read the PDF document.
5. Extract and combine text from all pages.
6. Limit the extracted text to a specified character count.
7. Construct a summarization prompt.
8. Send the prompt to the local Ollama API.
9. Receive the LLM-generated response.
10. Display the summary in five bullet points.

**API Endpoint**

`http://localhost:11434/api/generate`

**Notebook:** `Lab02-SummarizeaPDF.ipynb`

### 3. PDF Summarization Using OpenRouter

This practical extends the PDF summarization workflow by connecting to a cloud-based LLM API through OpenRouter.

**Topics Covered**

- Introduction to OpenRouter.
- Understanding cloud-based LLM API integration.
- Working with API authentication.
- Using environment variables to store API keys.
- Accessing environment variables using `os.getenv()`.
- Understanding HTTP authorization headers.
- Sending requests to the OpenRouter Chat Completions API.
- Understanding chat message structures.
- Passing user prompts through the `messages` parameter.
- Extracting generated content from JSON responses.
- Handling API errors using `raise_for_status()`.

**Practical Workflow**

1. Import `os`, `requests`, and `PdfReader`.
2. Retrieve the API key from the environment variable `OPENROUTER_API_KEY`.
3. Validate that the API key is available.
4. Accept the PDF filename from the user.
5. Extract text from the PDF.
6. Limit the extracted content to a specified character count.
7. Prepare the summarization prompt.
8. Configure the authorization and content-type headers.
9. Send a POST request to OpenRouter.
10. Receive the model response.
11. Extract the generated summary.
12. Display the summary in five concise bullet points.

**API Endpoint**

`https://openrouter.ai/api/v1/chat/completions`

**Model Configuration**

`openrouter/free`

**Notebook:** `Lab02-SummarizeaPDF.ipynb`

### 4. Local LLM vs Cloud-Based LLM API

| Parameter | Ollama | OpenRouter |
|---|---|---|
| Execution | Locally hosted model | Cloud-based API |
| Connectivity | Local server connection | Internet connection |
| Authentication | No cloud API key required for local access | API key required |
| Model Access | Models available through local Ollama installation | Models available through OpenRouter |
| Data Processing | Processed by the local model | Sent to the cloud API provider |
| Cost | Depends on local hardware and electricity | Depends on selected model and provider |
| Example | Llama 3.2 | `openrouter/free` |

### 5. Key Learning Outcomes

- Understand how Python applications communicate with LLMs.
- Understand REST API fundamentals.
- Send POST requests using the `requests` library.
- Work with JSON request payloads and responses.
- Connect to a locally hosted LLM using Ollama.
- Generate responses using Llama 3.2.
- Extract text from PDF documents using `pypdf`.
- Build a document summarization workflow.
- Integrate cloud-based LLM APIs through OpenRouter.
- Understand API authentication and environment variables.
- Compare local and cloud-based LLM integration approaches.

### Day 15 Files

- `Lab01.ipynb` – REST API integration with Ollama and Llama 3.2.
- `Lab02-SummarizeaPDF.ipynb` – PDF text extraction and summarization using Ollama and OpenRouter.

---

# 🛠️ Technologies & Tools

| Category | Technologies |
|---|---|
| Programming | Python |
| Data Manipulation | NumPy, Pandas |
| Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn, XGBoost |
| Statistical Modeling | Statsmodels |
| Association Rule Mining | Mlxtend, Apriori |
| Clustering | K-Means, Hierarchical Clustering |
| Dimensionality Reduction | PCA |
| Time Series Analysis | Pandas, Statsmodels |
| Deep Learning | TensorFlow, Keras, PyTorch |
| Neural Networks | Perceptron, MLP, CNN |
| Computer Vision | OpenCV |
| Dataset Handling | Torchvision |
| NLP | Text Processing, Word2Vec, BERT |
| Generative AI | LLMs, Transformers, RAG |
| LLM Techniques | Fine-Tuning, LoRA, QLoRA |
| LLM Integration | Ollama, OpenRouter |
| API Development/Integration | REST APIs, HTTP, JSON, Requests |
| Document Processing | pypdf |
| Vector Search | Embeddings, Vector Databases |
| Notebook Environment | Jupyter Notebook |
| Development Environment | VS Code |
| Version Control | Git, GitHub |

---

# 📂 Repository Structure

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
│   └── Lab05-PCA.ipynb
│
├── datasets/
│   ├── KNNAlgorithmDataset.csv
│   ├── LDA.csv
│   ├── iris.csv
│   ├── bankmarketing.csv
│   └── newhousing.csv
│
├── Day10/
│   ├── Lab01-RFMAnalysisUsing-K-Means.ipynb
│   ├── Lab03-Apriori&AssociationRule Mining.ipynb
│   ├── Lab04-Apriori&Association.ipynb
│   ├── Online+Retail(1).csv
│   ├── Bakery.csv
│   └── HousingData(1).csv
│
├── Day11/
│   ├── Lab01-CosineSimilarity.ipynb
│   ├── Lab02-TimeSeriesAnalysis.ipynb
│   ├── Lab03-MovingAverage.ipynb
│   └── dataTimeSeries.csv
│
├── Day12/
│   ├── Lab01-SLP.ipynb
│   ├── Lab02-MLP.ipynb
│   ├── Lab03-MLP-Tenserflow.ipynb
│   └── Lab04-ImageToGreyscaleImage.ipynb
│
├── Day13/
│   └── Lab01-pytorch.ipynb
│
├── Day14/
│   └── GenAI_Concepts_Interview_Study_Guide.pdf
│
└── Day15/
    ├── Lab01.ipynb
    └── Lab02-SummarizeaPDF.ipynb
```

---

# 📈 Learning Progress

- [x] Day 01 – Python Fundamentals & Data Processing
- [x] Day 04 – Pandas, EDA & Linear Regression
- [x] Day 05 – Multiple & Polynomial Regression, Regularization
- [x] Day 06 – Data Preprocessing & Feature Transformation
- [x] Day 08 – Decision Trees, Ensemble Learning & XGBoost
- [x] Day 09 – KNN, LDA, QDA, Clustering & PCA
- [x] Day 10 – RFM Analysis & Association Rule Mining
- [x] Day 11 – Cosine Similarity & Time Series Analysis
- [x] Day 12 – Perceptron, MLP & Image Processing
- [x] Day 13 – CNN Using PyTorch
- [x] Day 14 – Generative AI Concepts & LLM Fundamentals
- [x] Day 15 – LLM API Integration & PDF Summarization
- [ ] Advanced Neural Network Architectures
- [ ] CNN Image Classification Projects
- [ ] RNN, LSTM and GRU
- [ ] Advanced Feature Engineering
- [ ] Model Optimization
- [ ] Machine Learning Deployment
- [ ] Practical RAG Implementation
- [ ] Generative AI Projects
- [ ] End-to-End Machine Learning Projects

---

# 💡 Learning Philosophy

My learning approach focuses on:

1. Understanding concepts and their underlying mathematics.
2. Implementing algorithms through practical coding.
3. Exploring different approaches to solving problems.
4. Analyzing model performance and evaluation metrics.
5. Identifying errors, debugging, and improving implementations.
6. Documenting progress through meaningful GitHub commits.
7. Building practical projects to strengthen implementation skills.

---

# 👨‍💻 About Me

**Aagman Tiwari**

Computer Science student focused on Data Science, Machine Learning, and Artificial Intelligence.

### Technical Interests

- Python Programming
- SQL
- Data Analysis
- Machine Learning
- Statistical Modeling
- Data Science
- Deep Learning
- Computer Vision
- Generative AI
- Large Language Models

### Skills & Tools

- Python
- SQL
- NumPy and Pandas
- Matplotlib and Seaborn
- Scikit-learn
- XGBoost
- TensorFlow and Keras
- PyTorch
- OpenCV
- Git and GitHub
- Jupyter Notebook

**GitHub Repository:**  
[Machine Learning Journey](https://github.com/AagmanTiwari/Machine-Learning-Journey)

---

**Learning consistently. Building practically. Growing towards Machine Learning Engineering.**

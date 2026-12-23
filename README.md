# Online_Gaming_Engagement_DecisionTree
# 🎮 Online Gaming Player Engagement Prediction | Decision Tree Classifier

## 📌 Project Overview

This project focuses on predicting online gaming player engagement levels using machine learning. A Decision Tree Classifier is developed to classify players into three engagement categories: **High, Medium, and Low**, based on their demographics and gameplay behavior.

The objective is to understand player engagement patterns and help gaming platforms identify players with low engagement, improve player retention, and make data-driven decisions.

## 🎯 Problem Statement

Online gaming platforms aim to retain players and maintain their engagement. Understanding player behavior can help identify players who may be losing interest in a game.

This project uses a **Multiclass Classification** approach to predict player engagement levels based on various demographic and gameplay features.

**Target Variable:** `EngagementLevel`
- High
- Medium
- Low

## 📂 Dataset Description

The dataset contains player demographics and gameplay-related information.

Key features include:

| Feature | Description |
|---|---|
| Age | Player's age |
| Gender | Player's gender |
| Location | Player's geographical location |
| GameGenre | Preferred game genre |
| PlayTimeHours | Average gameplay hours |
| InGamePurchases | Whether the player makes in-game purchases |
| GameDifficulty | Selected game difficulty |
| SessionsPerWeek | Number of weekly gaming sessions |
| AvgSessionDurationMinutes | Average session duration |
| PlayerLevel | Current player level |
| AchievementsUnlocked | Number of achievements unlocked |
| EngagementLevel | Target variable |

`PlayerID` was excluded from model training because it is a unique identifier rather than a behavioral feature.

## 🛠️ Technologies & Libraries Used

- Python
- Jupyter Notebook
- Pandas – Data manipulation
- NumPy – Numerical operations
- Matplotlib & Seaborn – Data visualization
- Scikit-learn – Machine learning and model evaluation
- Joblib – Model serialization

## 🔍 Project Workflow

### 1. Data Loading & Understanding
- Loaded the dataset using Pandas.
- Examined dataset dimensions, columns, and data types.
- Analyzed descriptive statistics and target distribution.

### 2. Data Cleaning & Quality Checks
- Checked for missing values.
- Identified duplicate records.
- Removed the unnecessary PlayerID column.

### 3. Exploratory Data Analysis (EDA)
Performed:
- **Univariate Analysis:** Understanding individual feature distributions.
- **Bivariate Analysis:** Exploring relationships between features and engagement levels.
- **Multivariate Analysis:** Examining relationships among numerical variables using correlation analysis.

### 4. Feature Engineering & Preprocessing
- Separated independent variables (X) and dependent variable (y).
- Applied an 80:20 train-test split.
- Used stratified sampling to maintain class distribution.
- Applied One-Hot Encoding to categorical features.

### 5. Baseline Model
- Implemented a Decision Tree Classifier.
- Evaluated predictions using accuracy, confusion matrix, and classification report.

### 6. Feature Importance & Tree Visualization
- Identified important features influencing engagement predictions.
- Visualized the decision tree to understand its splitting rules.

### 7. Hyperparameter Tuning
Used **GridSearchCV with 5-fold cross-validation** to optimize:
- Criterion (Gini and Entropy)
- Maximum depth
- Minimum samples split
- Minimum samples leaf

### 8. Cost-Complexity Pruning
- Applied cost-complexity pruning using `ccp_alpha`.
- Evaluated different pruning values on a validation set.
- Selected the pruning value based on validation accuracy.
- Trained and evaluated the final pruned tree.

### 9. Model Comparison
Compared three models:
- Baseline Decision Tree
- Tuned Decision Tree
- Pruned Decision Tree

Evaluation metrics:
- Accuracy
- Macro F1-score
- Precision
- Recall

### 10. Model Pipeline & Saving
- Created an end-to-end Scikit-learn Pipeline using ColumnTransformer and OneHotEncoder.
- Integrated preprocessing with the Decision Tree model.
- Saved the trained pipeline using Joblib.
- Loaded the saved model and demonstrated prediction on a new player record.

## 📊 Model Evaluation

The models were evaluated using:

| Metric | Purpose |
|---|---|
| Accuracy | Measures overall prediction correctness |
| Precision | Measures how many predicted class labels are correct |
| Recall | Measures how many actual class instances are identified correctly |
| F1-score | Balances precision and recall |
| Macro F1-score | Evaluates performance equally across all engagement classes |
| Confusion Matrix | Shows correct and incorrect class predictions |

## 💡 Key Learnings

- Understanding player engagement through exploratory data analysis.
- Implementing multiclass classification using Decision Trees.
- Understanding feature importance and decision tree interpretability.
- Applying GridSearchCV for hyperparameter optimization.
- Understanding cost-complexity pruning to control model complexity.
- Comparing models using multiple evaluation metrics.
- Building and saving reusable machine learning pipelines.

## 🚀 Future Improvements

- Experiment with Random Forest and Gradient Boosting classifiers.
- Explore class-weight adjustments or resampling techniques if class imbalance is present.
- Apply SHAP for better model interpretability.
- Monitor model performance as player behavior changes over time.

## 📁 Project Structure

```text
Online-Gaming-Engagement-Prediction/
│
├── Project - Online Gaming Engagement DecisionTree.ipynb
├── online_gaming_behavior_dataset.csv
├── final_engagement_tree_pipeline.joblib
└── README.md
```


---

*This project was developed as part of my hands-on learning in Machine Learning and Data Science.*

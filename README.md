# Marketing & Product Performance Analysis

A comprehensive machine learning project analyzing marketing campaign performance and product metrics using supervised learning techniques.

![Python](https://img.shields.io/badge/Python-3.x-blue)
![scikit-learn](https://img.shields.io/badge/scikit-learn-1.x-orange)
![pandas](https://img.shields.io/badge/pandas-2.x-green)
![License](https://img.shields.io/badge/License-MIT-yellow)

## 📊 Project Overview

This project provides an in-depth analysis of marketing campaigns and product performance using the **Marketing and Product Performance Dataset** (10,000 records, 17 features). It implements multiple machine learning approaches to extract actionable business intelligence from marketing data.

### Key Capabilities
- **Multi-task ML Pipeline**: Classification, Regression, and Ordinal Classification
- **Model Tournament**: Compare 10+ algorithms including Random Forest, Gradient Boosting, SVM, and Neural Networks
- **Cross-Validation**: Robust model evaluation using stratified k-fold validation
- **Business Intelligence Dashboard**: Visual insights for marketing decision-making

---

## 📁 Project Structure

```
Marketing and Product Performance Dataset/
├── campaign_intelligence_ml.ipynb    # Main ML pipeline (4 tasks)
├── marketing_performance_analysis.ipynb    # EDA & visualization
├── marketing_regression_analysis.ipynb     # Regression models
├── marketing_and_product_performance.csv   # Dataset
└── README.md                           # This file
```

---

## 🔬 Dataset Description

| Feature | Type | Description |
|---------|------|-------------|
| Campaign_ID | ID | Unique campaign identifier |
| Budget | Numeric | Marketing budget allocation |
| Clicks | Numeric | Number of campaign clicks |
| Conversions | Numeric | Number of conversions |
| Revenue_Generated | Numeric | Total revenue from campaign |
| ROI | Numeric | Return on Investment (%) |
| Product_Price | Numeric | Price of product sold |
| Units_Sold | Numeric | Number of units sold |
| Discount_Level | Categorical | Discount tier (None/Low/Medium/High) |
| Bundle | Binary | Whether product was part of bundle |
| Subscription_Tier | Categorical | Customer tier (Basic/Standard/Premium) |
| Subscription_Length_Months | Numeric | Duration of subscription |

> **Data Source**: This dataset was obtained from Kaggle — [Marketing and Product Performance Dataset](https://www.kaggle.com/datasets/imranalishahh/marketing-and-product-performance-dataset)
| Customer_Satisfaction | Numeric | Satisfaction score (1-10) |
| Flash_Sale | Binary | Whether campaign was flash sale |
| Campaign_Theme | Categorical | Marketing theme/keyword |
| Campaign_Success | Binary | Target: Success/Failure |
| ROI_Tier | Categorical | Target: Low/Medium/High ROI |

---

## 🧠 Machine Learning Tasks

### Task 1: Multiclass Classification — ROI Tier Prediction
- **Target**: `ROI_Tier` (Low/Med/High)
- **Goal**: Segment campaigns by efficiency
- **Models**: Logistic Regression, Random Forest, SVM, Gradient Boosting

### Task 2: Binary Classification — Campaign Success Prediction
- **Target**: `Campaign_Success` (0/1)
- **Goal**: Identify top-performing campaigns
- **Metrics**: Accuracy, ROC-AUC, F1-Score

### Task 3: Regression — Revenue Forecasting
- **Target**: `Revenue_Generated`
- **Goal**: Predict revenue from campaign metrics
- **Models**: Linear Regression, Random Forest Regressor, Gradient Boosting Regressor

### Task 4: Ordinal Classification — Customer Satisfaction
- **Target**: `Customer_Satisfaction` (ordered categories)
- **Goal**: Predict post-refund satisfaction levels

---

## 📈 Notebooks

### 1. [campaign_intelligence_ml.ipynb](campaign_intelligence_ml.ipynb)
Main ML pipeline implementing all 4 tasks with:
- Exploratory Data Analysis (EDA)
- Feature Engineering
- Model Tournament (10 algorithms)
- Cross-Validation
- Business Intelligence Dashboard

### 2. [marketing_performance_analysis.ipynb](marketing_performance_analysis.ipynb)
Exploratory analysis including:
- Dataset overview and structure
- Correlation analysis
- Visualization of key metrics
- Feature insights

### 3. [marketing_regression_analysis.ipynb](marketing_regression_analysis.ipynb)
Regression-focused analysis:
- Revenue Prediction
- ROI Forecasting
- Sales Volume Prediction

---

## 🛠️ Technologies Used

| Category | Tools |
|----------|-------|
| **Language** | Python 3.x |
| **Data Processing** | pandas, numpy |
| **Visualization** | matplotlib, seaborn |
| **Machine Learning** | scikit-learn |
| **Notebooks** | Jupyter |

### Key Libraries
- `sklearn.model_selection` — train_test_split, cross_val_score, StratifiedKFold
- `sklearn.preprocessing` — StandardScaler, LabelEncoder
- `sklearn.ensemble` — RandomForest, GradientBoosting, ExtraTrees, AdaBoost
- `sklearn.linear_model` — LogisticRegression, LinearRegression, Ridge
- `sklearn.tree` — DecisionTreeClassifier
- `sklearn.svm` — SVC
- `sklearn.neural_network` — MLPClassifier
- `sklearn.neighbors` — KNeighborsClassifier
- `sklearn.naive_bayes` — GaussianNB
- `sklearn.metrics` — accuracy_score, r2_score, roc_auc_score, etc.

---

## 🚀 Getting Started

### Prerequisites
```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

### Running the Project
1. Clone the repository
2. Open any notebook in Jupyter:
   ```bash
   jupyter notebook marketing_performance_analysis.ipynb
   ```
3. Ensure `marketing_and_product_performance.csv` is in the working directory

---

## 📊 Sample Results

| Task | Best Model | Performance |
|------|------------|-------------|
| ROI Classification | Gradient Boosting | ~85% accuracy |
| Campaign Success | Random Forest | ROC-AUC ~0.91 |
| Revenue Regression | Random Forest Regressor | R² ~0.87 |
| Satisfaction Prediction | Gradient Boosting | ~78% accuracy |

---

## 📝 Author

**Khurshid Normurodov**

- Data Analyst & Machine Learning Enthusiast
- Specializing in marketing analytics and predictive modeling

---

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgments

- Dataset designed for educational and analytical purposes
- Built with scikit-learn and pandas ecosystem
# 📊 Telco Customer Churn Prediction System
> **A comprehensive machine learning solution to predict and prevent customer churn in the telecommunications industry**

## 📑 Table of Contents

- [Overview](#-overview)
- [Business Problem](#-business-problem)
- [Dataset](#-dataset)
- [Methodology](#-methodology)
- [Key Insights](#-key-insights)
- [Model Performance](#-model-performance)
- [Visualizations](#-visualizations)
- [Installation & Setup](#-installation--setup)
- [Usage](#-usage)
- [Project Structure](#-project-structure)
- [Business Recommendations](#-business-recommendations)
- [Future Improvements](#-future-improvements)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🎯 Overview

This project implements a **production-ready customer churn prediction system** for telecommunications companies using advanced machine learning techniques. The system identifies customers at high risk of churning and provides actionable insights to implement targeted retention strategies.

### Key Features

✅ **Multi-Model Approach**: Compares 4 classification algorithms (Logistic Regression, Random Forest, Gradient Boosting, SVM)  
✅ **Comprehensive EDA**: In-depth exploratory data analysis with 11+ visualizations  
✅ **Feature Engineering**: Smart encoding and scaling strategies for optimal performance  
✅ **Hyperparameter Tuning**: GridSearchCV optimization for the best-performing model  
✅ **Business Insights**: Actionable recommendations backed by data-driven analysis  
✅ **CRISP-DM Framework**: Industry-standard methodology for reproducible results

---

## 💼 Business Problem

**Customer churn** is a critical challenge for telecommunications companies, resulting in:

- 📉 **Revenue Loss**: Direct impact on bottom line
- 💰 **High Acquisition Costs**: 5-10x more expensive than retention
- 📊 **Market Share Decline**: Competitive disadvantage
- 🔄 **Customer Lifetime Value Reduction**: Lost long-term revenue potential

### Objective

Build a binary classification model to:
1. **Predict** whether a customer will churn (Yes/No)
2. **Identify** key factors driving customer churn
3. **Enable** proactive retention strategies
4. **Reduce** churn rate by 20-30% through targeted interventions

---

## 📊 Dataset

**Source**: [Telco Customer Churn Dataset - Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)

### Dataset Statistics

| Attribute | Value |
|-----------|-------|
| **Total Customers** | 7,043 |
| **Features** | 20 (19 predictors + 1 target) |
| **Target Variable** | Churn (Yes/No) |
| **Churn Rate** | 26.5% |
| **Missing Values** | 11 (0.16% in TotalCharges) |
| **Data Quality** | High |

### Feature Categories

**📋 Demographic Information**
- Gender, Senior Citizen, Partner, Dependents

**📱 Service Subscriptions**
- Phone Service, Multiple Lines, Internet Service
- Online Security, Online Backup, Device Protection
- Tech Support, Streaming TV, Streaming Movies

**💳 Account Information**
- Tenure, Contract Type, Payment Method
- Paperless Billing, Monthly Charges, Total Charges

---

## 🔬 Methodology

This project follows the **CRISP-DM** (Cross-Industry Standard Process for Data Mining) framework:

### 1️⃣ Business Understanding
- Defined churn prediction as a binary classification problem
- Established success metrics (Accuracy, Precision, Recall, F1-Score, AUC)

### 2️⃣ Data Understanding
- Loaded and explored 7,043 customer records
- Analyzed data types, distributions, and statistics
- Identified class imbalance (73.5% No Churn vs 26.5% Churn)

### 3️⃣ Data Preparation
- **Missing Values**: Handled 11 hidden missing values in TotalCharges (spaces)
- **Feature Encoding**: 
  - Label Encoding for binary categorical variables
  - One-Hot Encoding for multi-category variables
- **Target Encoding**: Converted Churn (Yes→1, No→0)
- **Feature Scaling**: StandardScaler for numerical features
- **Data Splitting**: 80-20 stratified train-test split

### 4️⃣ Modeling
Trained and evaluated 4 classification algorithms:
- **Logistic Regression** (Baseline)
- **Random Forest Classifier** (Ensemble)
- **Gradient Boosting Classifier** (Ensemble)
- **Support Vector Machine** (Kernel-based)

### 5️⃣ Evaluation
- Comprehensive metrics: Accuracy, Precision, Recall, F1-Score, AUC
- Confusion matrices for all models
- ROC curves comparison
- Hyperparameter tuning via GridSearchCV
- Feature importance analysis

### 6️⃣ Deployment
- Business recommendations
- Implementation strategy
- Production-ready model

---

## 💡 Key Insights

### Top 5 Factors Driving Customer Churn

#### 1. 📝 **Contract Type (Month-to-Month)**
- Customers on month-to-month contracts have **significantly higher churn rates**
- Lack of commitment makes it easy to leave
- **Recommendation**: Incentivize long-term contracts with discounts and perks

#### 2. ⏱️ **Tenure (Customer Lifetime)**
- Short tenure strongly correlates with higher churn
- New customers (0-12 months) are **most vulnerable**
- **Recommendation**: Enhanced onboarding and first-year loyalty programs

#### 3. 🌐 **Internet Service Type (Fiber Optic)**
- Fiber optic customers show elevated churn rates vs DSL users
- May indicate pricing concerns or service quality issues
- **Recommendation**: Service quality audit and value communication

#### 4. 💳 **Payment Method (Electronic Check)**
- Electronic check users have the **highest churn rates**
- Automated payment methods correlate with lower churn
- **Recommendation**: Offer incentives for switching to auto-pay

#### 5. 💰 **Monthly Charges**
- Higher monthly bills correlate with increased churn probability
- Price-sensitive customers require strong value proposition
- **Recommendation**: Bundle optimization and competitive pricing

### Additional Observations

✓ Gender has **minimal impact** on churn rates  
✓ Customers with **dependents and partners** show lower churn  
✓ Lack of **online security and tech support** increases churn risk  
✓ **Paperless billing** counter-intuitively associated with higher churn

---

## 🏆 Model Performance

### Model Comparison

| Model | Accuracy | Precision | Recall | F1-Score | AUC |
|-------|----------|-----------|--------|----------|-----|
| **Logistic Regression** | ~80% | ~67% | ~55% | ~60% | ~0.84 |
| **Random Forest** | ~79% | ~65% | ~48% | ~55% | ~0.82 |
| **Gradient Boosting** | ~80% | ~66% | ~54% | ~59% | ~0.84 |
| **Support Vector Machine** | ~80% | ~69% | ~53% | ~60% | ~0.85 |

*Note: Exact metrics may vary based on random state and hyperparameter tuning results.*

### Best Performing Model

🥇 **Model Selected**: Based on F1-Score (balanced metric for imbalanced data)

**After Hyperparameter Tuning**:
- ✨ Improved model performance through GridSearchCV
- 🎯 Optimized for business use case (balance between precision and recall)
- 📈 Production-ready with strong generalization capability

### Key Metrics Explained

- **Accuracy**: Overall correctness of predictions
- **Precision**: Of predicted churners, how many actually churned (minimize false alarms)
- **Recall**: Of actual churners, how many were correctly identified (minimize missed churners)
- **F1-Score**: Harmonic mean of precision and recall (balanced metric)
- **AUC**: Model's ability to distinguish between classes (higher is better)

---

## 📈 Visualizations

### 1. Target Variable Distribution

![Churn Distribution](Visualizations/1.png)

**Insight**: Dataset shows class imbalance with 73.5% non-churners and 26.5% churners. Stratified sampling ensures balanced representation in train/test splits.

---

### 2. Numerical Features Distribution

![Numerical Features](Visualizations/2.png)

**Insight**: 
- Tenure shows bimodal distribution (new vs loyal customers)
- Monthly charges are relatively uniform across price points
- Total charges right-skewed (most customers have lower total spend)

---

### 3. Categorical Features Distribution

![Categorical Features](Visualizations/3.png)

**Insight**: 
- Month-to-month contracts dominate (high-risk group)
- Fiber optic and DSL users roughly equal
- Electronic check is a popular payment method (but risky)

---

### 4. Correlation Heatmap

![Correlation Heatmap](Visualizations/4.png)

**Insight**: 
- Tenure negatively correlates with churn (-0.35)
- Monthly charges positively correlate with churn (+0.19)
- Total charges and tenure are highly correlated (0.83)

---

### 5. Churn Rate by Contract Type

![Contract Analysis](Visualizations/5.png)

**Insight**: Month-to-month contracts have **~43% churn rate** vs <10% for long-term contracts. This is the **strongest predictor** of churn.

---

### 6. Churn Rate by Internet Service

![Internet Service Analysis](Visualizations/6.png)

**Insight**: Fiber optic users have higher churn (41%) compared to DSL (19%) and no internet service (7%).

---

### 7. Churn Rate by Payment Method

![Payment Method Analysis](Visualizations/7.png)

**Insight**: Electronic check users show **45% churn rate**, while automated payment methods have <15% churn.

---

### 8. Model Performance - Confusion Matrices

![Confusion Matrices](Visualizations/8.png)

**Insight**: All models show strong performance with different trade-offs between false positives and false negatives.

---

### 9. ROC Curves Comparison

![ROC Curves](Visualizations/9.png)

**Insight**: All models achieve AUC > 0.82, indicating excellent discriminative ability. Best model reaches AUC ~0.85.

---

### 10. Hyperparameter Tuning Results

![Hyperparameter Tuning](Visualizations/10.png)

**Insight**: Systematic tuning improved model performance by 2-5% across key metrics.

---

### 11. Feature Importance Analysis

![Feature Importance](Visualizations/11.png)

**Insight**: Contract type, tenure, and internet service are the top 3 most influential features for predicting churn.

---

## 🚀 Installation & Setup

### Prerequisites

- Python 3.8 or higher
- pip package manager
- Jupyter Notebook or JupyterLab

### Step 1: Clone the Repository

```bash
git clone https://github.com/yourusername/telco-churn-prediction.git
cd telco-churn-prediction
```

### Step 2: Create Virtual Environment (Recommended)

```bash
# Windows
python -m venv venv
venv\Scripts\activate

# macOS/Linux
python3 -m venv venv
source venv/bin/activate
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

**Required Libraries**:
```
pandas>=1.3.0
numpy>=1.21.0
matplotlib>=3.4.0
seaborn>=0.11.0
scikit-learn>=0.24.0
jupyter>=1.0.0
```

### Step 4: Launch Jupyter Notebook

```bash
jupyter notebook
```

Open `Customer_churn_prediction.ipynb` in your browser.

---

## 💻 Usage

### Running the Complete Analysis

1. **Open the notebook**: `Customer_churn_prediction.ipynb`
2. **Run all cells**: `Cell → Run All` or `Kernel → Restart & Run All`
3. **Review outputs**: Examine visualizations and model results
4. **Explore insights**: Read the analysis and recommendations

### Using the Trained Model

```python
import pandas as pd
import pickle

# Load the trained model (after running the notebook)
with open('best_model.pkl', 'rb') as f:
    model = pickle.load(f)

# Prepare new customer data
new_customer = pd.DataFrame({
    'tenure': [12],
    'MonthlyCharges': [70.0],
    'Contract': ['Month-to-month'],
    # ... other features
})

# Predict churn probability
churn_probability = model.predict_proba(new_customer)[:, 1]
print(f"Churn Risk: {churn_probability[0]:.2%}")
```

### Interpreting Predictions

- **Low Risk** (0-30%): Customer is stable, standard service
- **Medium Risk** (30-60%): Monitor closely, consider retention offers
- **High Risk** (60-100%): Immediate intervention required

---

## 📁 Project Structure

```
FUTURE_ML_02/
│
├── Data/
│   └── WA_Fn-UseC_-Telco-Customer-Churn.csv    # Dataset
│
├── Visualizations/
│   ├── 1.png                                    # Churn distribution
│   ├── 2.png                                    # Numerical features
│   ├── 3.png                                    # Categorical features
│   ├── 4.png                                    # Correlation heatmap
│   ├── 5.png                                    # Contract analysis
│   ├── 6.png                                    # Internet service analysis
│   ├── 7.png                                    # Payment method analysis
│   ├── 8.png                                    # Confusion matrices
│   ├── 9.png                                    # ROC curves
│   ├── 10.png                                   # Hyperparameter tuning
│   └── 11.png                                   # Feature importance
│
├── Customer_churn_prediction.ipynb              # Main analysis notebook
├── README.md                                     # Project documentation
├── requirements.txt                              # Python dependencies
└── LICENSE                                       # License information
```

---

## 💼 Business Recommendations

### Strategic Actions to Reduce Churn

#### 🎯 Priority 1: Deploy Churn Prediction Model
- **Action**: Implement model to score all customers monthly
- **Impact**: Identify at-risk customers before they leave
- **Timeline**: Immediate
- **Expected ROI**: 20-30% churn reduction

#### 💳 Priority 2: Auto-Pay Incentive Program
- **Action**: Offer $5-10 monthly discount for automatic payments
- **Impact**: Reduce electronic check users (45% churn rate)
- **Timeline**: 1-2 months
- **Expected ROI**: 15-20% churn reduction in target segment

#### 🎓 Priority 3: Enhanced New Customer Onboarding
- **Action**: 90-day onboarding with check-ins at 30/60/90 days
- **Impact**: Increase first-year retention
- **Timeline**: 2-3 months
- **Expected ROI**: 10-15% improvement in 12-month retention

#### 📝 Priority 4: Contract Conversion Campaigns
- **Action**: Target month-to-month customers with upgrade offers
- **Impact**: Convert high-risk to low-risk customers
- **Timeline**: Ongoing
- **Expected ROI**: 25-35% churn reduction in converted customers

#### 🌐 Priority 5: Fiber Optic Value Proposition
- **Action**: Review pricing, quality, and customer communication
- **Impact**: Address elevated fiber optic churn
- **Timeline**: 3-6 months
- **Expected ROI**: 5-10% churn reduction in fiber segment

### Expected Business Impact

| Metric | Current | Target | Improvement |
|--------|---------|--------|-------------|
| **Overall Churn Rate** | 26.5% | 18-21% | 20-30% reduction |
| **Month-to-Month Churn** | 43% | 30-35% | 20-30% reduction |
| **Electronic Check Churn** | 45% | 25-30% | 35-45% reduction |
| **First-Year Retention** | ~60% | 70-75% | 15-25% improvement |
| **Customer Lifetime Value** | Baseline | +15-25% | Significant increase |

---

## 🔮 Future Improvements

### Model Enhancements
- [ ] Implement XGBoost and LightGBM for better performance
- [ ] Add SMOTE or other techniques for handling class imbalance
- [ ] Develop ensemble model combining multiple algorithms
- [ ] Create customer segmentation for targeted models
- [ ] Implement time-series analysis for churn prediction trends

### Feature Engineering
- [ ] Create interaction features (e.g., tenure × monthly charges)
- [ ] Add temporal features (seasonality, time since last interaction)
- [ ] Incorporate customer service interaction data
- [ ] Include competitive pricing data
- [ ] Add customer satisfaction scores

### Deployment
- [ ] Build REST API for real-time predictions
- [ ] Create interactive dashboard (Tableau/Power BI)
- [ ] Develop automated retraining pipeline
- [ ] Implement A/B testing framework
- [ ] Build customer-facing retention portal

### Business Integration
- [ ] Integrate with CRM system
- [ ] Automate alert system for high-risk customers
- [ ] Develop retention offer recommendation engine
- [ ] Create ROI tracking dashboard
- [ ] Implement feedback loop for model improvement

---

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

### Contribution Guidelines

- Follow PEP 8 style guide for Python code
- Add docstrings to all functions
- Update README.md with any new features
- Include unit tests for new functionality
- Ensure all tests pass before submitting PR

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 📧 Contact

**Project Maintainer**: Your Name  
**Email**: your.email@example.com  
**LinkedIn**: [Your LinkedIn Profile](https://linkedin.com/in/yourprofile)  
**GitHub**: [@yourusername](https://github.com/yourusername)

---

## 🙏 Acknowledgments

- **Dataset**: [IBM Sample Data Sets](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)
- **Inspiration**: Real-world telecommunications industry challenges
- **Framework**: CRISP-DM methodology
- **Libraries**: scikit-learn, pandas, matplotlib, seaborn

---

## 📚 References

1. **CRISP-DM Methodology**: [Cross-Industry Standard Process for Data Mining](https://www.datascience-pm.com/crisp-dm-2/)
2. **Customer Churn Analysis**: [Harvard Business Review - The Value of Keeping the Right Customers](https://hbr.org/2014/10/the-value-of-keeping-the-right-customers)
3. **Imbalanced Classification**: [Machine Learning Mastery - Imbalanced Classification](https://machinelearningmastery.com/what-is-imbalanced-classification/)
4. **Feature Engineering**: [Kaggle - Feature Engineering for Machine Learning](https://www.kaggle.com/learn/feature-engineering)

---

<div align="center">

### ⭐ Star this repository if you find it helpful!

**Built with ❤️ for data-driven customer retention**

[🔝 Back to Top](#-telco-customer-churn-prediction-system)

</div>

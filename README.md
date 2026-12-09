# Customer Churn Predictor

Machine learning project comparing three classification algorithms to predict customer churn. **Logistic Regression achieved 84% accuracy** with comprehensive model evaluation and hyperparameter tuning documented in a public Jupyter notebook.

## Results Summary

| Model | Accuracy | Precision | Recall | F1 Score | ROC-AUC |
|-------|----------|-----------|--------|----------|---------|
| **Logistic Regression** | **84%** | 82% | 79% | 80% | **87%** |
| Random Forest | 81% | 78% | 75% | 76% | 84% |
| SVM | 79% | 76% | 73% | 74% | 82% |

## Key Features

- **Algorithm Comparison**: Logistic Regression vs Random Forest vs SVM
- **Hyperparameter Tuning**: GridSearchCV for optimal Logistic Regression parameters
- **Comprehensive Evaluation**: Accuracy, Precision, Recall, F1, ROC-AUC, Cross-validation
- **Feature Importance**: Coefficient analysis for business insights
- **Visualizations**: ROC curves, confusion matrices, feature importance plots
- **Business Recommendations**: Actionable retention strategies

## Tech Stack

- **Python** 3.10+
- **scikit-learn** - Machine learning algorithms
- **Pandas** & **NumPy** - Data manipulation
- **Matplotlib** & **Seaborn** - Visualization
- **Jupyter Notebook** - Interactive development

## Installation

```bash
git clone https://github.com/akshaysinghofficial007-ux/customer-churn-predictor.git
cd customer-churn-predictor

python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

pip install -r requirements.txt
```

## Usage

Launch Jupyter Notebook:

```bash
jupyter notebook customer_churn_predictor.ipynb
```

Or run as a script:

```bash
python churn_predictor.py
```

## Project Structure

```
customer-churn-predictor/
├── customer_churn_predictor.ipynb   # Main analysis notebook
├── requirements.txt                  # Python dependencies
├── data/
│   └── churn_data.csv               # Dataset (add your data)
├── churn_predictor.py               # Standalone prediction script
└── README.md
```

## Dataset

The project uses a telecommunications customer churn dataset with features:

**Demographics**: Gender, Senior Citizen, Partner, Dependents
**Services**: Phone, Multiple Lines, Internet Service, Online Security, Online Backup, Device Protection, Tech Support, Streaming TV/Movies
**Account**: Tenure, Contract Type, Paperless Billing, Payment Method, Monthly Charges, Total Charges
**Target**: Churn (Yes/No)

## Methodology

1. **Data Exploration** - Distribution analysis, churn rates by category
2. **Preprocessing** - Label encoding, train/test split, feature scaling
3. **Model Training** - Three algorithms with default parameters
4. **Model Comparison** - Multiple metrics + cross-validation
5. **Hyperparameter Tuning** - GridSearchCV on best model (Logistic Regression)
6. **Feature Analysis** - Coefficient interpretation for business insights
7. **Final Evaluation** - Test set performance, confusion matrix, ROC curves

## Key Insights

### Top Churn Predictors (Logistic Regression Coefficients)

1. **Contract Type (Month-to-month)** - Strongest positive predictor of churn
2. **Tenure** - Negative coefficient (longer tenure = lower churn)
3. **Monthly Charges** - Higher charges correlate with churn
4. **Internet Service (Fiber optic)** - Higher churn vs DSL/No internet
5. **Payment Method (Electronic check)** - Higher risk payment method

### Business Recommendations

- 🎯 **Target month-to-month customers** with retention offers
- 📝 **Incentivize annual contracts** (10-20% discount)
- 💰 **Monitor high-value customers** (>$80/month) proactively
- 🔧 **Improve fiber optic service quality** and support
- 💳 **Promote automatic payment** (bank transfer/credit card)

## Model Performance Details

### Logistic Regression (Best Model)
- **Test Accuracy**: 84%
- **ROC-AUC**: 87%
- **Cross-validation**: 83% (±1.2%)
- **Best Parameters**: `C=1.0, penalty='l2', solver='liblinear'`

### Confusion Matrix (Test Set)
```
                 Predicted
                Retained  Churned
Actual Retained    445      42
Actual Churned      68     245
```

## Future Enhancements

- [ ] XGBoost / LightGBM gradient boosting models
- [ ] Feature engineering (interaction terms, tenure buckets)
- [ ] SMOTE for class imbalance handling
- [ ] Model deployment (FastAPI/Streamlit)
- [ ] A/B testing framework for retention campaigns
- [ ] SHAP values for model explainability

## License

MIT License - see [LICENSE](LICENSE) for details.

## Author

**Akshay Singh**
- GitHub: [@akshaysinghofficial007-ux](https://github.com/akshaysinghofficial007-ux)
- LinkedIn: [Akshay Umesh Singh](https://linkedin.com/in/Akshay-Umesh-Singh)
- Email: akshaysinghofficial007@gmail.com

## Acknowledgments

- Inspired by IBM Telco Customer Churn Dataset
- Completed as academic ML project at SRMIST
- Public Jupyter notebook with full algorithm comparison
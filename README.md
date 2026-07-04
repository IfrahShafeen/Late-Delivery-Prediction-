# 🚚 Late Delivery Prediction using Machine Learning

## 📌 Project Overview

Late deliveries can negatively impact customer satisfaction, increase operational costs, and reduce supply chain efficiency. This project develops a Machine Learning classification model to predict whether an order is likely to be delivered late based on order, customer, and shipping information.

In addition to comparing multiple machine learning models, this project includes a **model robustness analysis** to evaluate the model's dependence on dominant features and improve its interpretability for business use.

---

# 🎯 Business Problem

Businesses need to identify orders that are likely to be delivered late before shipment so they can:

- Improve logistics planning
- Reduce customer complaints
- Optimize shipping operations
- Improve supply chain efficiency
- Support proactive decision-making

The objective of this project is to predict whether an order has a **Late Delivery Risk**.

---

# 📊 Dataset

- **Dataset:** DataCo Supply Chain Dataset
- **Target Variable:** `Late_delivery_risk`

---

# 🛠️ Project Workflow

- Data Loading
- Data Cleaning
- Exploratory Data Analysis (EDA)
- Feature Engineering
- Feature Selection
- Data Preprocessing
- Train-Test Split
- Model Building
- Hyperparameter Tuning
- Model Evaluation
- Feature Importance Analysis
- Model Robustness Analysis
- Model Saving using Joblib
- Prediction on New Data

---

# ⚙️ Data Preprocessing

The following preprocessing steps were performed:

- Removed duplicate records
- Removed identifier columns
- Removed unnecessary columns
- Removed leakage columns
- Removed high-cardinality feature (`Customer Street`)
- Created new features:
  - Order Month
  - Order Day of Week
- One-Hot Encoding for categorical variables
- Standard Scaling for numerical variables
- Train-Test Split (80:20)

---

# 🤖 Machine Learning Models

The following classification models were implemented:

- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier

Hyperparameter tuning using **GridSearchCV** was performed for both the Decision Tree and Random Forest models.

---

# 📈 Model Comparison

| Model | Hyperparameter Tuning | Training Accuracy | Testing Accuracy |
|--------|----------------------|------------------:|-----------------:|
| Logistic Regression | No | **69.58%** | **69.65%** |
| Decision Tree | ✅ Yes (GridSearchCV) | **69.57%** | **69.74%** |
| Random Forest | ✅ Yes (GridSearchCV) | **69.35%** | **69.36%** |

---

# ✅ Final Model Selected

## Decision Tree Classifier (Hyperparameter Tuned)

### Why was this model selected?

The tuned Decision Tree was selected as the final model because:

- Achieved the highest testing accuracy among all evaluated models.
- Demonstrated balanced training and testing performance.
- Is easy to interpret and explain.
- Suitable for business decision-making.
- Provides meaningful feature importance for understanding delivery delays.

---

# 🔍 Model Robustness Analysis

During feature importance analysis, the initial Decision Tree relied heavily on the feature:

- **Days for shipment (scheduled)**

To evaluate whether the model depended too much on a single feature, an additional robustness experiment was performed.

### Changes Made

The following features were removed:

- `Days for shipment (scheduled)`
- `Customer Street`

The Decision Tree model was retrained and hyperparameter tuned again.

This experiment showed that the model maintained comparable predictive performance while relying on more meaningful operational features instead of a single dominant feature, resulting in a more robust and interpretable model.

---

# 📊 Feature Importance

After the robustness analysis, the most influential business features included:

- Shipping Mode
- Payment Type
- Order Country
- Order Region
- Order Item Discount
- Sales per Customer

These insights indicate that shipping methods and order characteristics play a significant role in predicting delivery delays.

---

# 💾 Model Saving

The final trained model and preprocessing pipeline were saved using **Joblib**.

Saved files:

- `late_delivery_model.pkl`
- `preprocessor.pkl`

These files allow predictions on new customer orders without retraining the model.

---

# 🔮 Prediction on New Data

The saved model was successfully loaded and used to predict whether a new customer order was likely to be delivered late.

Prediction workflow:

```
New Order
        ↓
Data Preprocessing
        ↓
Decision Tree Model
        ↓
Late Delivery Prediction
```

---

# 🧰 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Joblib
- Google Colab

---

# 📁 Project Structure

```
Late-Delivery-Prediction/
│
├── Late_Delivery_Prediction.ipynb
├── late_delivery_model.pkl
├── preprocessor.pkl
├── README.md
├── requirements.txt
└── images/
```

---

# 🚀 Future Improvements

Potential improvements include:

- Deploy the model using Flask or FastAPI.
- Build an interactive Streamlit dashboard.
- Compare additional machine learning algorithms such as XGBoost and LightGBM.
- Apply SHAP for model explainability.
- Enhance feature engineering with additional business variables.

---

# 📚 Skills Demonstrated

This project demonstrates practical experience in:

- Data Cleaning
- Exploratory Data Analysis (EDA)
- Feature Engineering
- Feature Selection
- One-Hot Encoding
- Feature Scaling
- Logistic Regression
- Decision Tree Classification
- Random Forest Classification
- Hyperparameter Tuning using GridSearchCV
- Model Evaluation
- Feature Importance Analysis
- Model Robustness Analysis
- Model Serialization using Joblib

---

# 📌 Conclusion

This project compared multiple machine learning classification models to predict late deliveries.

Although Logistic Regression, Decision Tree, and Random Forest all achieved similar performance, the hyperparameter-tuned Decision Tree achieved the highest testing accuracy while remaining interpretable.

To improve model robustness, an additional experiment was conducted by removing the dominant feature (`Days for shipment (scheduled)`) and the high-cardinality feature (`Customer Street`). The resulting model maintained comparable predictive performance while relying on more meaningful business features, making it better suited for practical business applications.

---


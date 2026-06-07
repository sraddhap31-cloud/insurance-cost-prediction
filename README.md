 # 🏥 Medical Insurance Cost Prediction

A Machine Learning project that predicts medical insurance
charges using Linear Regression.

## 📊 Dataset
- 1338 rows, 7 features
- Features: age, bmi, children, sex, smoker, region
- Target: insurance charges
- Source: [Medical Cost Personal Dataset](https://github.com/stedy/Machine-Learning-with-R-datasets)

## 🔧 Feature Engineering
Created `bmi_smoker` interaction feature (BMI × smoker)
which significantly improved model accuracy. Smokers with
high BMI pay dramatically more — a pattern simple Linear
Regression cannot capture without this engineered feature.

## 📈 Model Performance

| Metric   | Baseline Model | Improved Model |
|----------|---------------|----------------|
| R² Score | 0.76          | 0.81           |
| MAE      | ₹4191.71      | ₹3446.15       |
| RMSE     | ₹6086.17      | ₹5368.83       |

## 🛠️ Tech Stack
- Python
- Scikit-learn
- Pandas
- Matplotlib
- Joblib

## 🚀 How to Run
1. Clone the reposatory
   git clone https://github.com//insurance-prediction.git

2. Install dependencies
   pip install pandas scikit-learn matplotlib joblib

3. Open notebook
   jupyter notebook Linear_Regression.ipynb

## 💡 Key Learnings
- Linear Regression fundamentals
- Feature engineering (interaction terms)
- One Hot Encoding
- Model evaluation metrics (MAE, RMSE, R²)
- Model saving with joblib

## 🔮 Next Steps
- Try Ridge Regression to reduce overfitting
- Explore Random Forest for non-linear patterns
- Build a web app using Streamlit
 
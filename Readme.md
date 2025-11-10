# 🧠 Employee Burnout Risk Prediction and Workload Optimization using Machine Learning
### *Transforming HR analytics into actionable workforce intelligence*

---

## 📘 Overview
This project builds an **AI-powered system** that predicts employee burnout risk, explains key contributing factors, and provides actionable workload optimization strategies.  
It combines **machine learning**, **explainable AI (XAI)**, and **optimization algorithms** to help organizations maintain workforce health and productivity.

---

## 🚀 Project Objectives
✅ **Predictive Modeling:** Build ML models to detect burnout risk with high accuracy.  
✅ **Workload Analysis:** Assess employee workload distribution and balance.  
✅ **Explainable Insights:** Identify key burnout drivers using SHAP and feature importance.  
✅ **Optimization Engine:** Recommend data-driven workload redistribution strategies.  

---

## 🧩 Project Structure

| Phase | Description |
|--------|--------------|
| **Phase 1** | **Data Preprocessing & Baseline Models**<br>Handled missing data, normalized features, and trained Logistic Regression & Neural Network models. |
| **Phase 2** | **Advanced Models & Explainability**<br>Implemented LightGBM and Random Forest; applied SHAP for interpretability. |
| **Phase 3** | **Workload Redistribution & Business Strategy**<br>Developed a workload optimization engine and recommendation system for strategic actions. |

---

## 🧠 Technical Implementation

### 🔹 Data Preprocessing
- Cleaned missing values and dropped irrelevant fields  
- Normalized numerical columns using `StandardScaler`  
- Applied **SMOTE + RandomUnderSampler** for class balancing  
- Split dataset into **Train (70%)**, **Validation (15%)**, **Test (15%)**

### 🔹 Model Development
| Model | F1-Score | Key Features |
|--------|-----------|--------------|
| Logistic Regression | 0.9828 | Interpretable baseline |
| Neural Network | 0.9869 | Best predictive performance |
| LightGBM | 0.9797 | Balanced accuracy + interpretability |
| Random Forest | 0.9147 | Robust ensemble performance |

---

## 🔍 Interpretability & Insights
- **SHAP analysis** identified the top burnout drivers:
  - Work Hours Per Week  
  - Overtime Hours  
  - Projects Handled  
  - Employee Satisfaction Score
- Visualizations include:
  - Feature importance plots  
  - SHAP summary and dependence plots  
  - Department-wise burnout analysis  

---

## ⚙️ Workload Redistribution Engine
An intelligent module that:
- Identifies **overworked** and **underutilized** employees  
- Uses the **Hungarian Algorithm** for optimal workload transfer recommendations  
- Evaluates **skill compatibility** and **departmental matching**  
- Generates an **impact report** estimating productivity gain and burnout reduction  
- Visualizes workload and burnout correlations  

---

## 💼 Business Recommendation System
The **BusinessRecommendations** module converts insights into real-world strategies:
- 📍 **Immediate Actions:** Workload redistribution, time-off policies, department caps  
- 🧭 **Medium-Term Strategies:** Predictive monitoring dashboards, cross-training programs  
- 🌱 **Long-Term Initiatives:** Sustainable workload policies, AI-based forecasting  

---

## 📊 Key Outcomes

| Metric | Result |
|--------|---------|
| Employees Analyzed | 150 |
| High Burnout Risk | 22% (33 employees) |
| Most Critical Department | HR (31.2% high risk) |
| Recommended Production Model | LightGBM |

---

## 🖼️ Visual Insights
- **Burnout Risk Distribution:** Pie and bar charts  
- **Workload vs Burnout Correlation:** Scatter plots  
- **Department Analysis:** Dual-axis charts for workload & burnout  
- **Feature Importance Comparison:** Heatmaps across models  

---

## 🧪 How to Run

#### ▶️ Run the Notebook
``` 
Employee_Burnout_Rate.ipynb
```

## 📚 Technologies Used

- **Python** (Pandas, NumPy, Scikit-learn, LightGBM, TensorFlow)
- **Visualization:** Matplotlib, Seaborn
- **Optimization:** SciPy (Hungarian Algorithm)
- **Explainability:** SHAP
- **ML Pipeline Design:** Modular Python classes for easy scalability

## 🏁 Conclusion
This project demonstrates a complete AI lifecycle — from prediction to business action.  
It bridges the gap between machine learning insights and human resource management, enabling organizations to make data-driven, employee-focused decisions.# AI-Powered-Burnout-Prediction-and-Workforce-Optimization-Framework

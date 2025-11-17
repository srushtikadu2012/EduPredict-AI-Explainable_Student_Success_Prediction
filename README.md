
# EduPredict AI — Explainable Student Success Prediction

## **Project Overview**

EduPredict AI is an end-to-end machine learning system that predicts student success (pass/fail) based on behavioral, academic, and demographic features. It provides **interpretable insights** for each student using **SHAP explainability**, allowing educators and students to understand the key factors influencing performance.

---

## **Features**

* **End-to-End ML Pipeline:** Data preprocessing, model training, hyperparameter tuning, evaluation, and deployment.
* **Multiple Models:** Logistic Regression, RandomForest, XGBoost.
* **Explainable AI:** SHAP summary and waterfall plots for feature-level impact.
* **Student Reports:** Personalized reports with predicted probability, weak subjects, and improvement feedback.
* **Deployment Ready:** Model saved using `joblib` for future integration into dashboards or apps.

---

## **Technologies & Tools**

* Python 3.x
* Pandas, NumPy
* Scikit-learn, XGBoost
* Matplotlib, Seaborn
* SHAP (SHapley Additive Explanations)
* Jupyter/Colab Notebook

---

## **Installation**

Clone the repository:

```bash
git clone https://github.com/yourusername/edupredict-ai.git
cd edupredict-ai
```

Install required packages:

```bash
pip install -r requirements.txt
```

> **requirements.txt** should include:

```text
pandas
numpy
matplotlib
seaborn
scikit-learn
xgboost
shap
joblib
```

---

## **Usage**

1. Open the Colab notebook `EduPredict_AI.ipynb`.
2. Upload your dataset in CSV format.
3. Run all cells sequentially:

   * Data exploration & preprocessing
   * Model training & evaluation
   * Hyperparameter tuning
   * SHAP explainability visualizations
   * Generate student-level reports
4. Save and reuse the trained model (`edupredict_best_model.joblib`).

---

## **Example Student Report**

```python
student_report(0)
# Output:
# {
#   'StudentIndex': 0,
#   'Predicted': 'pass',
#   'PassProbability': 0.87,
#   'WeakSubject': 'math',
#   'Feedback': 'Focus on weak areas and practise regularly.'
# }
```

---


## **Project Impact**

* Helps educators **identify at-risk students** early.
* Provides **actionable insights** for student improvement.
* Demonstrates **modern ML practices** including explainable AI and hyperparameter tuning.

---


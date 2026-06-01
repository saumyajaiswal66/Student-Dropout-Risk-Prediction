# 🎓 Student Dropout Risk Prediction

## 📌 Problem Statement
Student dropout is a critical challenge in higher education institutions.
Early identification of at-risk students enables timely intervention —
saving both the student's future and the institution's resources.
This project builds a machine learning model to predict whether a student
will Graduate, remain Enrolled, or Drop Out based on academic, financial,
and demographic factors.

## 📊 Dataset
- **Source:** UCI Machine Learning Repository
- **Records:** 4,424 students | 40 features (36 original + 4 engineered)
- **Target Classes:** Graduate / Enrolled / Dropout
- **Missing Values:** None

## 🔍 Key Findings
- 📉 Scholarship holders have a **26.5% lower dropout rate**
- 📚 **2nd semester attendance ratio** is the single strongest 
  predictor of dropout (custom engineered feature)
- 💸 Students with both unpaid fees and debt are at **significantly 
  higher financial risk** of dropping out
- ⚠️ Students who fall behind in Semester 2 are the highest-risk group
  — early intervention at this stage is most impactful

## 🛠️ Tech Stack
Python | Pandas | NumPy | Scikit-learn | Matplotlib | Seaborn | SMOTE

## 🔧 Feature Engineering
Created 4 new features from domain knowledge:
| Feature | Description |
|---|---|
| `attendance_ratio_1st` | Units approved / units enrolled (Sem 1) |
| `attendance_ratio_2nd` | Units approved / units enrolled (Sem 2) — **#1 predictor** |
| `overall_performance` | Average grade across both semesters |
| `financial_risk` | Flag: unpaid tuition AND in debt |

## 📈 Model Results
| Model | Accuracy | ROC-AUC | CV Score |
|---|---|---|---|
| Logistic Regression | 72.5% | 0.892 | 74.2% |
| Random Forest | 76.6% | 0.903 | 84.6% |
| Gradient Boosting | 74.9% | 0.901 | 80.5% |
| **Tuned Random Forest** | **UPDATE** | **UPDATE** | **84.8%** |

✅ Best Model: Tuned Random Forest (GridSearchCV optimized)

## 💡 Business Impact
By scoring all students at the start of Semester 2, institutions can:
- Flag the **top 20% highest-risk students** for counselor outreach
- Allocate scholarship resources to financially at-risk students
- Reduce overall dropout rate through **proactive** intervention

## 🗂️ Project Structure
